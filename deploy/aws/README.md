# Run the lab on AWS EC2 (Singapore)

`lab-ec2.yaml` is a CloudFormation template that creates one always-on EC2
instance in `ap-southeast-1`, installs Docker and starts the lab on first boot.
The template rejects any other region.

**What is reachable from the internet:** only TCP **8443**, over HTTPS, and
only the path `POST /webhook/support-agent`. Every other path returns 404. The
n8n editor, the mocks and SSH are not exposed. You manage the instance through
AWS Systems Manager Session Manager.

**Where outbound traffic goes:** the instance sits in a private subnet with no
public address. Its default route points at a Gateway Load Balancer endpoint for
your **Zscaler Zero Trust Gateway**, so every connection it opens to the
internet (OS updates, Docker images, git, any API the agent calls) is inspected
and sent on by Zscaler. The VPC's internet gateway is used only by the inbound
load balancer.

## Network layout

```
                 internet
                    |
             internet gateway
                    |
  public subnet 10.42.1.0/24   (route 0.0.0.0/0 -> internet gateway)
     Network Load Balancer, Elastic IP, TCP 8443 from AllowedCidr
                    |
  private subnet 10.42.2.0/24  (route 0.0.0.0/0 -> Zero Trust Gateway endpoint)
     EC2 lab instance  ---- Session Manager endpoints (optional)
                    |
  endpoint subnet 10.42.3.0/28 (local routes only)
     Gateway Load Balancer endpoint -> Zscaler Zero Trust Gateway -> internet
```

### Why a load balancer in front

AWS route tables choose a path by destination only. If the instance kept its
own public IP and its default route pointed at the Zero Trust Gateway, a chat
request would come in through the internet gateway but the reply would leave
through Zscaler. That reply would be dropped, so chat would break.

With the Network Load Balancer, the caller's TCP connection ends up at the
load balancer and the load balancer tracks the reply, so chat requests and
replies always use the same path, while everything the instance starts itself
goes through Zscaler. The load balancer passes TLS through untouched (nginx on
the instance still holds the certificate) and keeps the caller's IP, so the
lab's per-client rate limit still works.

The alternatives were considered and not used:

- **Keep the instance public and split routes:** route only `AllowedCidr` to
  the internet gateway and everything else to Zscaler. It is cheaper, but it
  only works while `AllowedCidr` is narrow, and the traffic to those callers
  skips Zscaler.
- **No public inbound at all:** close 8443 and reach the lab through Zscaler
  Private Access. That needs a ZPA App Connector and is outside this template.

## What it creates

| Resource | Why |
| --- | --- |
| VPC, internet gateway, public, private and endpoint subnets with their route tables | Keeps the lab apart from your other workloads |
| Gateway Load Balancer endpoint (from `ZeroTrustGatewayServiceName`) | Carries all of the instance's outbound traffic to the Zero Trust Gateway |
| Network Load Balancer with an Elastic IP | The only public entry point: TCP 8443, passed through to the instance. The address is fixed |
| Security groups | Load balancer: inbound 8443 from `AllowedCidr` only. Instance: inbound 8443 from the load balancer only, outbound 80/443 (through Zscaler) |
| EC2 instance (Amazon Linux 2023, `t3.medium` by default) | Runs the lab in the private subnet. IMDSv2 is required and the 20 GB gp3 disk is encrypted |
| Session Manager endpoints (`ssm`, `ssmmessages`, `ec2messages`), optional | Keep admin access working even if the gateway inspects or blocks it. Turn off with `CreateSsmEndpoints=false` |
| IAM role (`AmazonSSMManagedInstanceCore` only) | Session Manager shell and port forwarding, no SSH keys |

On first boot, `bootstrap.sh` installs Docker, Compose and automatic security
updates. It then runs `setup.sh` to generate random keys, makes a self-signed
certificate for the load balancer's Elastic IP, and runs
`docker compose -f docker-compose.yml -f docker-compose.public.yml up -d --build`.
The containers restart on their own after a reboot.

**Rough cost:** about USD 45 a month for the `t3.medium`, the Elastic IP and a
20 GB disk, plus about USD 20 for the Network Load Balancer, about USD 10 for the
Gateway Load Balancer endpoint plus a small charge per GB, and about USD 30 for
the three Session Manager endpoints if you keep them. That is roughly USD 105 a
month always on, at Singapore on-demand prices, before any Zscaler charges.
Check the current AWS pricing pages.

## Before you deploy: Zero Trust Gateway

1. Get the **endpoint service name** of your Zero Trust Gateway in
   `ap-southeast-1` from the Zscaler admin portal. It looks like
   `com.amazonaws.vpce.ap-southeast-1.vpce-svc-0123456789abcdef0`.
2. Make sure Zscaler allows your AWS account to connect to it (the service's
   allowed principals), or will accept the endpoint request. Until the endpoint
   is accepted, the stack waits and then fails on `ZeroTrustGatewayEndpoint`.
3. Note which Availability Zones the service is offered in. Pass one of them as
   `AvailabilityZone` (for example `ap-southeast-1a`). Left empty, the template
   uses the region's first zone. To list them:

   ```sh
   aws ec2 describe-vpc-endpoint-services --region ap-southeast-1 \
     --service-names <service-name> \
     --query "ServiceDetails[0].AvailabilityZones"
   ```

4. **TLS inspection.** If the gateway decrypts HTTPS, the instance does not trust
   Zscaler's root certificate, so `dnf`, `git`, `curl` and Docker pulls will fail
   on first boot. Either exempt this workload, or at least `github.com`,
   `*.github.com`, `*.githubusercontent.com`, `*.docker.io`, `*.docker.com`,
   `amazonlinux-2-repos-*`/`al2023-repos-*` on `*.amazonaws.com`, and the npm and
   PyPI registries, from inspection; or add the Zscaler root CA to the image.
5. Allow outbound TCP 80 and 443 for the lab in your Zscaler policy.

## Deploy

You need the AWS CLI v2 with credentials that can create the resources above,
including IAM (hence `CAPABILITY_IAM`).

```sh
aws cloudformation deploy \
  --region ap-southeast-1 \
  --stack-name n8n-agent-lab \
  --template-file deploy/aws/lab-ec2.yaml \
  --capabilities CAPABILITY_IAM \
  --parameter-overrides RepoBranch=main AllowedCidr=0.0.0.0/0 \
    ZeroTrustGatewayServiceName=<service-name> AvailabilityZone=ap-southeast-1a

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

Call the webhook from anywhere in `AllowedCidr`. `<ElasticIp>` is the address
in the `WebhookUrl` output. `-k` is needed because the certificate is self-signed:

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
curl -s https://ip.zscaler.com | grep -i "zscaler"   # says you are going through Zscaler
curl -s https://checkip.amazonaws.com                # a Zscaler address, not the webhook IP
```

## Moving an existing stack to the Zero Trust Gateway

A stack created before this change has the instance in the public subnet with
its own Elastic IP. Updating it with the command under "Deploy" (with the new
parameters) does this:

- The instance is **replaced** in the private subnet and the lab is installed
  again, so the **portal key changes** and n8n data on the old instance is lost.
  Create the n8n owner account again afterwards.
- The webhook moves to a **new Elastic IP** on the load balancer, and the old
  address is released. Read the new `WebhookUrl` from the stack outputs.
- The Session Manager target changes to the new `InstanceId`.

## Update or remove

- **Pull new lab code:** in a Session Manager shell, run
  `cd /opt/lab && sudo git pull && sudo docker compose -f docker-compose.yml -f docker-compose.public.yml up -d --build`.
- **Rotate keys:** delete `/opt/lab/.env`, run `sudo ./setup.sh`, then run
  `sudo docker compose -f docker-compose.yml -f docker-compose.public.yml down -v`
  and `up -d` again. This wipes n8n data, because the credentials are re-imported with the new keys.
- **Tear down everything:**
  `aws cloudformation delete-stack --region ap-southeast-1 --stack-name n8n-agent-lab`.

## Security notes for an always-on public lab

- The portal key is the only thing protecting the webhook, because the demo
  session tokens are in this repository. Treat the key as a secret, rotate it if
  it leaks, and narrow `AllowedCidr` when you know who will call the lab.
- The webhook is rate-limited to 30 requests per minute per client IP, with a
  burst of 10, and bodies are capped at 16 KB.
- The certificate is self-signed. For a trusted certificate, point a domain at the
  load balancer's Elastic IP and replace `certs/lab.crt` and `certs/lab.key`, or
  change the load balancer listener to TLS with an ACM certificate.
- Inbound chat requests do not pass through Zscaler, only through the load
  balancer's security group and nginx. Only traffic the instance starts goes
  through the Zero Trust Gateway.
- The data is fake and the LLM is a mock, so nothing real is at risk. If you
  connect a real model or real data, review the "Not covered here" section of
  `docs/CONTROLS.md` first.
- Consider turning on VPC Flow Logs and CloudWatch alarms if the lab will stay
  up for a long time.
