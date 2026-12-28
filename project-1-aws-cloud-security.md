# Project 1: End-to-End AWS Cloud Security Setup

## Objective

Deploy a small AWS cloud environment and apply multiple security controls to
protect it from common cloud security risks. The project demonstrates:

- Creation and secure configuration of an Amazon S3 bucket
- Uploading and protecting data using default encryption
- Creation of an IAM role following the principle of least privilege
- Launching an EC2 instance with the IAM role attached
- Configuring an EC2 Security Group, first with an intentionally broad rule,
  then hardening it to allow access only from a specific IP address
- Enabling AWS CloudTrail to record account activity
- Reviewing CloudTrail events for security auditing
- Running AWS Trusted Advisor checks to identify potential security and
  configuration risks
- Comparing the before-and-after security configurations

## Steps Performed

### Part A — Create an S3 Bucket

1. **Open Amazon S3** — Sign in to the AWS Management Console, search for S3,
   and select **Create bucket**.
2. **Configure the bucket** — Give the bucket a globally unique name, e.g.
   `cloud-security-project-<unique-number>`. Keep **Block all public access**
   enabled and leave the public-access warning acknowledgement unchanged.
3. **Create a test file** — e.g. `security-test.txt` containing a harmless
   string such as `AWS Cloud Security Project Test File`.
4. **Upload the file** to the bucket to demonstrate basic object storage.
5. **Enable encryption** — Go to *Properties → Default encryption* and enable
   server-side encryption with Amazon S3-managed keys (SSE-S3). This protects
   data at rest from being readable as plain data if the underlying storage
   is accessed improperly.

### Part B — IAM Role (Least Privilege)

6. **Open IAM → Roles → Create role.**
7. **Select trusted entity** — Choose *AWS service*, use case *EC2*, so an
   EC2 instance can assume the role.
8. **Apply least privilege** — Do not grant administrator access. Instead,
   grant only the permissions needed for the project:
   - `s3:ListBucket` → lets EC2 see objects in the specific bucket
   - `s3:GetObject` → lets EC2 download/read objects from that bucket

   The role explicitly **cannot** delete or upload objects, change bucket
   settings, manage IAM, manage EC2, or access unrelated AWS services. Name
   the role, e.g. `EC2CloudSecurityRole`.

### Part C — Launch EC2 and Attach the Role

9. **Launch an EC2 instance** — Search for EC2 → Launch instance. Give it a
   name such as `Cloud-Security-Test-EC2` and select a Free-Tier-eligible
   instance type.
10. **Attach the IAM role** — Under *Advanced details → IAM instance profile*,
    select `EC2CloudSecurityRole`. This lets applications on the instance
    obtain temporary AWS credentials via the role instead of requiring
    permanent access keys to be stored on the machine — a key security best
    practice.

### Part D — Security Group Hardening (Before/After)

11. **Create a Security Group** (e.g. `Cloud-Security-SG`) during EC2 creation.
    For demonstration purposes only, initially configure a deliberately broad
    inbound rule (`0.0.0.0/0` on the SSH port). This is the intentionally
    insecure **before** state and should not be left exposed longer than
    necessary.
12. **Find your public IP** using a trusted "what is my IP" service.
13. **Harden the rule** — Go to *EC2 → Security Groups → Cloud-Security-SG →
    Inbound rules → Edit inbound rules* and change the source from
    `0.0.0.0/0` to `YOUR_PUBLIC_IP/32` (AWS's **My IP** option can fill this
    in automatically).

### Part E — Logging and Auditing

14. **Enable CloudTrail** — Search for CloudTrail → Trails → Create a trail
    (e.g. `Cloud-Security-Audit-Trail`) to record management events.
15. **Generate and review CloudTrail activity** — Under *Event history*,
    filter for events related to S3, EC2, IAM, and Security Groups. Each
    event shows the event name, time, AWS service, identity, resource
    information, and source IP where applicable.
16. **Run AWS Trusted Advisor** — Review checks across security, fault
    tolerance, performance, cost optimization, and service limits.

## Before vs. After Security Configuration

| Security Area | Before | After |
|---|---|---|
| S3 Public Access | Default configuration | Block Public Access enabled |
| S3 Encryption | No default encryption | Default encryption (SSE-S3) enabled |
| IAM | No dedicated role | Least-privilege role created |
| EC2 | Instance without role | IAM role attached |
| Security Group | SSH open to `0.0.0.0/0` | SSH restricted to `YOUR_IP/32` |
| CloudTrail | Not configured | Logging enabled |
| Trusted Advisor | Not yet reviewed | Reviewed; findings documented |

## Observations

1. **S3** — The bucket was created, a test file uploaded, public access
   blocked, and default server-side encryption enabled.
2. **IAM** — A role was created for EC2 with only the permissions required
   for the intended S3 interaction, rather than unrestricted administrator
   permissions.
3. **EC2** — An instance was launched and the IAM role attached through an
   instance profile.
4. **Security Group** — The SSH rule was initially broad (reachable from any
   IPv4 address), representing a security risk; it was then hardened to
   `/32` scope for the authorized IP only.
5. **CloudTrail** — Recorded AWS management activity, allowing actions in the
   environment to be reviewed for auditing.
6. **Trusted Advisor** — Identified one security recommendation: MFA was not
   enabled on the root account, indicating the root account needs an
   additional authentication factor. Other checks, such as public EBS
   snapshots, were healthy (zero public snapshots detected).

## Result

The AWS cloud security environment was successfully created and hardened. An
S3 bucket was configured with blocked public access and default encryption.
An EC2 instance was launched with an IAM role following the principle of
least privilege. The EC2 Security Group was initially configured with a
broad inbound rule to demonstrate an insecure configuration, then hardened
by restricting access to a specific IP address. CloudTrail was enabled for
activity visibility, and Trusted Advisor identified a concrete,
actionable finding (root account MFA not enabled).

This project demonstrates how IAM, S3 security, Security Groups, CloudTrail,
and Trusted Advisor combine to reduce common cloud security risks.
