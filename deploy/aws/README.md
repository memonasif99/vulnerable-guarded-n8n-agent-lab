# Run the lab on AWS EC2 (Singapore)

`lab-ec2.yaml` is a CloudFormation template that creates one always-on EC2
instance in `ap-southeast-1`, installs Docker and starts the lab on first boot.
The template rejects any other region.

**What is reachable from the internet:** only TCP **8443**, over HTTPS, only
from `AllowedCidr`, and only the path `POST /webhook/support-agent`. Every other path returns 404. The
n8n editor, the mocks and SSH are not exposed. You manage the instance through
AWS Systems Manager Session Manager.

**Where outbound traffic goes:** through your **Zscaler Zero Trust Gateway**.
The subnet's default route points at a Gateway Load Balancer endpoint created
from that gateway's endpoint service, so OS updates, Docker images, git and any
API the agent calls are inspected and sent on by Zscaler. The one exception is
`AllowedCidr`, explained below.

## Routing

```
  callers in AllowedCidr                         rest of the internet
          |                                              ^
   internet gateway                          Zscaler Zero Trust Gateway
          |                                              ^
  public subnet 10.42.1.0/24                 GWLB endpoint, subnet 10.42.3.0/28
    EC2 lab instance + Elastic IP  ----------------------'
    route AllowedCidr -> internet gateway
    route 0.0.0.0/0   -> Zero Trust Gateway endpoint
```

AWS route tables choose a path by destination only. A chat request arrives
through the internet gateway at the Elastic IP, so its reply has to leave the
same way, or it is dropped. The route for `AllowedCidr` sends those replies to
the internet gateway, and every other destination goes to the Zero Trust Gateway.

What this means for you:

- **`AllowedCidr` must be specific.** The template rejects `0.0.0.0/0` and
  anything wider than `/8`. Use the range your callers come from, such as your
  office or VPN egress addresses.
- **Callers outside `AllowedCidr` can't chat.** The security group blocks them,
  and their replies would go to Zscaler anyway. To add a range, update the stack
  with a new `AllowedCidr`.
- **Traffic to `AllowedCidr` skips Zscaler**, in both directions. If the instance
  opens a connection to an address in that range, it goes straight out the
  internet gateway.
- If you need chat open to anyone while all egress goes through Zscaler, the
  options are a Network Load Balancer in front of an instance in a private subnet
  (about USD 20 a month more, and the instance is rebuilt), or Zscaler Private
  Access instead of a public port.

## What it creates

| Resource | Why |
| --- | --- |
| VPC, public subnet, internet gateway, route table | Keeps the lab apart from your other workloads. Routes `AllowedCidr` to the internet gateway and everything else to the Zero Trust Gateway |
| Gateway Load Balancer endpoint and its own small subnet | Carries the instance's outbound traffic to the Zero Trust Gateway named in `ZeroTrustGatewayServiceName` |
| Security group | Inbound 8443 from `AllowedCidr` only. Outbound 80/443 for updates and images |
| Session Manager endpoints (`ssm`, `ssmmessages`, `ec2messages`), **optional** | Keep admin access working even if the gateway inspects or blocks it. Set `CreateSsmEndpoints=false` to skip them and save about USD 30 a month |
| EC2 instance (Amazon Linux 2023, `t3.medium` by default) | Runs the lab. IMDSv2 is required and the 20 GB gp3 disk is encrypted |
| Elastic IP | A fixed public address that survives stop and start |
| IAM role (`AmazonSSMManagedInstanceCore` only) | Session Manager shell and port forwarding, no SSH keys |

On first boot, `bootstrap.sh` installs Docker, Compose and automatic security
updates. It then runs `setup.sh` to generate random keys, makes a self-signed
certificate for the Elastic IP, and runs
`docker compose -f docker-compose.yml -f docker-compose.public.yml up -d --build`.
The containers restart on their own after a reboot.

**Rough cost:** about USD 45 a month for the `t3.medium`, the Elastic IP and a
20 GB disk, plus about USD 10 for the Gateway Load Balancer endpoint and a small
charge per GB. The optional Session Manager endpoints add about USD 30. That is
USD 55 to 85 a month always on, at Singapore on-demand prices, before any Zscaler
charges. Check the current AWS pricing pages.

## Before you deploy: Zero Trust Gateway

1. Get the **endpoint service name** of your Zero Trust Gateway in
   `ap-southeast-1` from Zscaler. It looks like
   `com.amazonaws.vpce.ap-southeast-1.vpce-svc-0123456789abcdef0`.
2. Make sure Zscaler allows your AWS account to connect to it (the service's
   allowed principals), or will accept the endpoint request. Until the endpoint
   is accepted, the stack waits and then fails on `ZeroTrustGatewayEndpoint`.
3. Check which Availability Zones the service is offered in, and pass one as
   `AvailabilityZone`. Left empty, the template uses the region's first zone,
   which is where a stack created earlier already runs. To list them:

   ```sh
   aws ec2 describe-vpc-endpoint-services --region ap-southeast-1 \
     --service-names <service-name> \
     --query "ServiceDetails[0].AvailabilityZones"
   ```

4. **TLS inspection.** If the gateway decrypts HTTPS, the instance does not trust
   Zscaler's root certificate, so `dnf`, `git`, `curl` and Docker pulls fail.
   Exempt this workload from inspection, or at least GitHub
   (`github.com`, `*.githubusercontent.com`), Docker Hub (`*.docker.io`,
   `*.docker.com`), the Amazon Linux repos on `*.amazonaws.com`, and the npm and
   PyPI registries. Otherwise add the Zscaler root CA to the instance.
5. Allow outbound TCP 80 and 443 for the lab in your Zscaler policy.
6. Pick `AllowedCidr`: the public range your chat callers come from.

## Deploy

You need the AWS CLI v2 with credentials that can create the resources above,
including IAM (hence `CAPABILITY_IAM`).

```sh
aws cloudformation deploy \
  --region ap-southeast-1 \
  --stack-name n8n-agent-lab \
  --template-file deploy/aws/lab-ec2.yaml \
  --capabilities CAPABILITY_IAM \
  --parameter-overrides RepoBranch=main AllowedCidr=<your-range>/24 \
    ZeroTrustGatewayServiceName=<service-name> AvailabilityZone=<zone-or-empty> \
    CreateSsmEndpoints=true

aws cloudformation describe-stacks --region ap-southeast-1 --stack-name n8n-agent-lab \
  --query "Stacks[0].Outputs" --output table
```

Until the lab PR is merged, deploy the PR branch with
`RepoBranch=claude/secured-n8n-agent-lab`. To use the console instead, open
CloudFormation in Singapore, choose **Create stack**, upload `lab-ec2.yaml`,
and tick the IAM acknowledgement.

The stack finishes in a few minutes, but the lab needs about 5 more minutes to
install and start. Progress is logged to `/var/log/lab-bootstrap.log` on the instance.

## Use it

Get the portal key from the instance. It is generated there and never leaves it:

```sh
aws ssm start-session --region ap-southeast-1 --target <InstanceId>
sudo cat /opt/lab/.env          # PORTAL_WEBHOOK_KEY=...
sudo tail /var/log/lab-bootstrap.log
```

Call the webhook from an address in `AllowedCidr`. `-k` is needed because the certificate is self-signed:

```sh
curl -k -X POST https://<ElasticIp>:8443/webhook/support-agent \
  -H "Content-Type: application/json" \
  -H "X-Portal-Key: <PORTAL_WEBHOOK_KEY>" \
  -H "X-Customer-Session: sess-priya-demo" \
  -d '{"message": "where is ORD-5001"}'
```

To skip `-k`, copy `/opt/lab/certs/lab.crt` to your machine and use `--cacert lab.crt`.

On the instance, `cd /opt/lab && sudo ./tests/smoke-test.sh` runs all 11 checks.

### n8n editor

The editor is not on the internet. Forward it to your machine with the
[Session Manager plugin](https://docs.aws.amazon.com/systems-manager/latest/userguide/session-manager-working-with-install-plugin.html):

```sh
aws ssm start-session --region ap-southeast-1 --target <InstanceId> \
  --document-name AWS-StartPortForwardingSession \
  --parameters portNumber=8080,localPortNumber=8080
```

Then open <http://localhost:8080> and create the owner account. Do this soon
after deploying, because n8n gives the owner role to whoever sets it up first,
and only someone who can open a tunnel can reach that page.

### Check that egress goes through Zscaler

In a Session Manager shell:

```sh
curl -s https://ip.zscaler.com | grep -i zscaler   # says you are going through Zscaler
curl -s https://checkip.amazonaws.com              # a Zscaler address, not the Elastic IP
```

## Moving an existing stack to the Zero Trust Gateway

A stack created before this change routes everything to the internet gateway
and allows `AllowedCidr=0.0.0.0/0`. Run the deploy command above with the new
parameters. The instance, its Elastic IP, the portal key and n8n data stay as
they are; only the routes and security group change. Leave `AvailabilityZone`
empty unless the gateway is not offered in the zone the lab already uses,
because a different zone replaces the subnet and the instance.

## Update or remove

- **Pull new lab code:** in a Session Manager shell, run
  `cd /opt/lab && sudo git pull && sudo docker compose -f docker-compose.yml -f docker-compose.public.yml up -d --build`.
- **Rotate keys:** delete `/opt/lab/.env`, run `sudo ./setup.sh`, then run
  `sudo docker compose -f docker-compose.yml -f docker-compose.public.yml down -v`
  and `up -d` again. This wipes n8n data, because the credentials are re-imported with the new keys.
- **Tear down everything:**
  `aws cloudformation delete-stack --region ap-southeast-1 --stack-name n8n-agent-lab`.

## Security notes for an always-on public lab

- The portal key and `AllowedCidr` protect the webhook, because the demo
  session tokens are in this repository. Treat the key as a secret and rotate it
  if it leaks.
- Inbound chat does not pass through Zscaler, only through the security group and
  nginx. Only traffic the instance starts goes through the Zero Trust Gateway.
- The webhook is rate-limited to 30 requests per minute per client IP, with a
  burst of 10, and bodies are capped at 16 KB.
- The certificate is self-signed. For a trusted certificate, point a domain at the
  Elastic IP and replace `certs/lab.crt` and `certs/lab.key` with a Let's Encrypt
  pair, or put an AWS load balancer with an ACM certificate in front.
- The data is fake and the LLM is a mock, so nothing real is at risk. If you
  connect a real model or real data, review the "Not covered here" section of
  `docs/CONTROLS.md` first.
- Consider turning on VPC Flow Logs and CloudWatch alarms if the lab will stay
  up for a long time.
