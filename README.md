<img width="2048" height="768" alt="image" src="https://github.com/user-attachments/assets/0d6dc9c4-2cf9-4856-a333-3085f65208bf" />

# SecureVault — Secure AWS Three-Tier Architecture

SecureVault is a security-focused secrets-management application deployed on AWS using Terraform. It allows users to securely store and retrieve sensitive information through two distinct protection mechanisms: **bcrypt hashing for user account passwords** and **Fernet encryption for user-saved vault secrets**.

Account passwords are stored as one-way hashes, while vault entries are encrypted before being stored in MySQL and decrypted only when requested by their authenticated owner.

The project combines this application with a hardened, highly available AWS three-tier architecture, demonstrating network segmentation, private application and database tiers, least-privilege IAM, container hardening, AWS Secrets Manager, encryption, threat detection, audit logging, and infrastructure monitoring.

The main focus is **AWS architecture, infrastructure security, and repeatable Infrastructure as Code deployment**.

## Architecture Diagram

![SecureVault Architecture](./docs/images/securevault-architecture.svg)

*SecureVault AWS architecture deployed across two Availability Zones.*

---

## Table of Contents

- [Architecture Overview](#architecture-overview)
- [Application Request Flow](#application-request-flow)
- [Network Architecture and Security Groups](#network-architecture-and-security-groups)
- [Application Security](#application-security)
- [Container Security](#container-security)
- [AWS Infrastructure](#aws-infrastructure)
- [Identity and Secrets Management](#identity-and-secrets-management)
- [Logging, Monitoring, and Threat Detection](#logging-monitoring-and-threat-detection)
- [Terraform and Remote State](#terraform-and-remote-state)
- [Prerequisites and Deployment](#prerequisites-and-deployment)
- [Validation](#validation)
- [Resources Created Manually](#resources-created-manually)
- [Destroying the Infrastructure](#destroying-the-infrastructure)
- [Planned Improvements](#planned-improvements)

---

## Architecture Overview

SecureVault uses a three-tier architecture deployed across two AWS Availability Zones. Public access, application processing, and database storage are separated into distinct network tiers.

### Main components

| Component | Purpose |
|---|---|
| Amazon VPC | Isolated network environment |
| Public and private subnets | Separate public access, application tiers, and database storage |
| Public and internal ALBs | Separate external access from internal application traffic |
| EC2 Auto Scaling Groups | Maintain and scale frontend and backend instances |
| Amazon RDS MySQL | Stores application data and encrypted vault entries |
| Amazon ECR | Stores frontend and backend container images |
| AWS Secrets Manager | Stores application keys and database credentials |
| Route 53 | Provides private DNS resolution |
| AWS WAF | Protects the public application endpoint |
| CloudWatch, CloudTrail, GuardDuty | Monitoring, audit logging, and threat detection |

### Availability and scaling

Frontend and backend run in separate Auto Scaling Groups.

| Setting | Frontend | Backend |
|---|---:|---:|
| Minimum instances | 2 | 2 |
| Desired instances | 2 | 2 |
| Maximum instances | 4 | 4 |
| Availability Zones | 2 | 2 |
| Scaling policy | CPU target tracking | CPU target tracking |
| CPU target | 50% | 50% |

Each tier starts with one instance in each Availability Zone. Auto Scaling adjusts capacity according to the configured CPU target.

The database uses an Amazon RDS Multi-AZ deployment. Its standby provides failover capability; it is not used as a normal read endpoint.

---

## Application Request Flow

1. A user accesses `https://vault.mostafa-medhat.online`.
2. The public ALB receives the HTTPS request.
3. AWS WAF evaluates the request against the configured web ACL rules.
4. The public ALB forwards traffic to the frontend instances.
5. Nginx serves the frontend and reverse-proxies API requests to the internal ALB.
6. The internal ALB distributes requests to backend instances.
7. The backend authenticates the user and processes the request.
8. The backend retrieves required application secrets using its EC2 IAM role and connects to RDS using TLS when database access is required.
9. The backend returns the appropriate response to the frontend.

The frontend does not connect directly to the database.

### Traffic encryption

| Connection | Protocol |
|---|---|
| User → Public ALB | HTTPS |
| Public ALB → Frontend | HTTP |
| Frontend → Internal ALB | HTTP |
| Internal ALB → Backend | HTTP |
| Backend → RDS | MySQL over TLS |

**Security limitation:** TLS is configured between the user and public ALB, and between the backend and RDS. Internal application traffic uses HTTP. Private networking and security groups restrict access but do not encrypt that traffic.

---

## Network Architecture and Security Groups

The VPC uses CIDR `10.0.0.0/16`, with eight `/24` subnets distributed across two Availability Zones.

| Subnet tier | AZ 1 | AZ 2 | Purpose |
|---|---|---|---|
| Public | Public subnet 1 | Public subnet 2 | Public ALB and NAT Gateway |
| Frontend | Frontend subnet 1 | Frontend subnet 2 | Frontend EC2 instances |
| Backend | Backend subnet 1 | Backend subnet 2 | Backend EC2 instances |
| Data | Data subnet 1 | Data subnet 2 | RDS database |

### Network access

| Source | Destination | Port | Purpose |
|---|---|---:|---|
| Internet | Public ALB | 443 | HTTPS application access |
| Public ALB | Frontend instances | 8080 | Frontend traffic |
| Frontend instances | Internal ALB | 80 | Backend API requests |
| Internal ALB | Backend instances | 5000 | Backend traffic |
| Backend instances | RDS | 3306 | MySQL over TLS |

Additional outbound rules allow required communication with AWS services and external resources through the configured network path.

Other network controls:

- Frontend and backend instances run in separate private subnets without public IP addresses.
- RDS runs in dedicated private data subnets and is not publicly accessible.
- The RDS security group allows MySQL traffic only from the backend security group.
- Security group ingress and egress rules are managed separately in Terraform.
- Private instances use NAT for required outbound internet access.
- Systems Manager Session Manager provides administrative access without exposing SSH to the internet.

### DNS configuration

**Public DNS:** `vault.mostafa-medhat.online` is managed through Namecheap and points to the public ALB using a CNAME record.

**Private DNS:** A Route 53 private hosted zone is configured for `vault.internal`. The frontend reaches the internal ALB using `backend.vault.internal`.

---

## Application Security

SecureVault uses different protection mechanisms depending on whether information needs to be recovered.

### Account passwords — bcrypt

- Passwords are hashed before being stored in MySQL; they are never stored in plaintext.
- bcrypt generates a unique random salt for each password.
- The application uses a work factor of 12.
- Authentication uses `bcrypt.checkpw()` to compare the submitted password with the stored hash.
- Password hashes are one-way and cannot be decrypted to recover the original password.

### Vault secrets — Fernet

Vault entries must be recoverable when requested by their authenticated owner. The application therefore uses symmetric encryption rather than one-way hashing.

The application uses Fernet from the Python `cryptography` library.

- Vault secrets are encrypted before being written to MySQL.
- The database stores ciphertext rather than the original secret.
- The backend retrieves the Fernet key from AWS Secrets Manager.
- The backend verifies that the authenticated user owns the requested record before decrypting it.
- Only after the ownership check does the backend return the decrypted secret.

Fernet provides authenticated symmetric encryption using AES-128-CBC and HMAC-SHA256.

**Important:** The encryption key is essential for recovering stored entries. If the key is permanently lost without a usable backup, the encrypted records cannot be recovered.

### Session security

Flask uses a separate secret key to sign session cookies.

| Key | Purpose |
|---|---|
| Fernet key | Encrypts and decrypts vault secrets |
| Flask session key | Signs Flask session cookies |

Both keys are stored securely and are not hardcoded into application source code.

---

## Container Security

The frontend and backend run in separate Docker containers. Both use hardened runtime configurations to reduce the attack surface.

### Frontend

The frontend uses Nginx and a multi-stage Docker build:

- The build stage uses the development variant of the Nginx image to render the Nginx configuration from a template.
- The final runtime stage uses the standard hardened DHI Nginx image.
- Build-time tools are excluded from the final runtime image.
- The final container runs as non-root user `65532`.
- It uses port `8080` and does not include a conventional shell or package manager.

### Backend

The backend uses a multi-stage Docker build with a Distroless runtime image. The final image contains the application and required runtime dependencies without unnecessary operating-system tools.

### Runtime hardening

Both containers use:

- Non-root execution.
- Read-only root filesystem.
- Restricted writable `/tmp` directory.
- All Linux capabilities dropped.
- Privilege escalation disabled.
- Memory and PID limits.

### Image security and logging

Amazon ECR stores frontend and backend images in separate repositories:

- `vault-frontend`
- `vault-backend`

The repositories use immutable image tags and Enhanced Scanning on push, backed by Amazon Inspector. Trivy is also used to scan container images for vulnerabilities. Findings must be reviewed and addressed based on severity and applicability.

Docker uses the `json-file` logging driver with rotation:

| Setting | Value |
|---|---:|
| Maximum log file size | 10 MB |
| Maximum number of files | 3 |

This limits local container log storage to approximately 30 MB per container.

---

## AWS Infrastructure

### Application Load Balancers

**Public ALB**

- Internet-facing, with an HTTPS listener on port `443`.
- Uses an ACM certificate and a TLS policy supporting TLS 1.2 and TLS 1.3.
- Forwards traffic to the frontend target group on port `8080`.
- Drops invalid HTTP header fields.
- Sends access logs to S3.

**Internal ALB**

- Internal-facing, with an HTTP listener on port `80`.
- Forwards traffic to the backend target group on port `5000`.
- Drops invalid HTTP header fields.
- Sends access logs to S3.

ALB access logs are stored in the manually provisioned `depi-alb-logs` S3 bucket, using separate prefixes: `public-alb` and `internal-alb`.

### AWS WAF

AWS WAF is associated with the public ALB. Its web ACL includes:

| Rule | Purpose |
|---|---|
| AWS Managed Common Rule Set | Common web application attack patterns |
| AWS Managed Known Bad Inputs | Known malicious request patterns |
| AWS Managed Amazon IP Reputation List | IP addresses associated with malicious activity |
| Rate-based rule | Excessive requests from a source IP |

The rate-based rule blocks a source IP exceeding **100 requests within 300 seconds**.

This provides general source-IP-based rate protection. It is not dedicated per-account or login-endpoint-specific rate limiting.

### EC2 and Auto Scaling

| Setting | Configuration |
|---|---|
| Minimum capacity | 2 instances per tier |
| Desired capacity | 2 instances per tier |
| Maximum capacity | 4 instances per tier |
| CPU target tracking | 50% |
| Instance warm-up | 300 seconds |
| Instance refresh | Rolling |

Launch templates configure:

- Private subnets and no public IP addresses.
- Encrypted GP3 root EBS volumes.
- IMDSv2 required.
- EC2 Detailed Monitoring.
- Separate IAM instance profiles for frontend and backend.

IMDSv2 hop limits:

| Tier | Hop limit |
|---|---:|
| Frontend | 1 |
| Backend | 2 |

The backend uses hop limit 2 because its application container needs to retrieve AWS credentials through the EC2 instance role.

Detailed Monitoring publishes EC2 metrics at one-minute intervals rather than the five-minute Basic Monitoring interval.

### Amazon RDS

| Setting | Configuration |
|---|---|
| Engine | MySQL 8.4 |
| Deployment | Multi-AZ |
| Public access | Disabled |
| Network | Private data subnets |
| Port | 3306 |
| Storage encryption | Enabled |
| Secure transport | Required |
| Automated backups | 1 day |

The RDS parameter group requires secure transport using `require_secure_transport = 1`.

The backend connects to RDS using TLS and verifies the database server certificate using the trusted RDS CA certificate.

RDS error and slow query logs are exported to CloudWatch Logs with 30-day retention. The slow query threshold is 2 seconds.

### Amazon S3

S3 supports:

- Terraform remote state.
- ALB access logs.
- CloudTrail logs.

The configured buckets use server-side encryption with Amazon S3-managed encryption keys (SSE-S3). The Terraform state bucket also uses versioning and native S3 state locking.

---

## Identity and Secrets Management

### IAM roles

SecureVault uses separate IAM roles for frontend and backend EC2 instances. This prevents the frontend tier from automatically receiving backend application-secret permissions.

Both roles include:

- `AmazonSSMManagedInstanceCore` for Systems Manager access.
- ECR permissions required to authenticate and pull container images.

ECR repository access is scoped to the appropriate repository. `ecr:GetAuthorizationToken` requires the `*` resource.

The backend role additionally allows access to:

- The application secret containing the Fernet and Flask session keys.
- The RDS-managed database credentials secret.

The frontend role cannot retrieve these secrets.

EC2 instances use IAM instance profiles and temporary credentials. No long-lived AWS access keys are stored in application source code, Docker images, or user data scripts.

### Secrets Manager

The application secret contains the Fernet encryption key and Flask session signing key. The backend retrieves it using its EC2 IAM role. Both backend instances use the same Fernet key so that entries encrypted by one instance can be decrypted by the other.

RDS manages its master database password through AWS Secrets Manager. The backend instance role has permission to retrieve the required database secret.

**Current limitation:** The application currently uses RDS master credentials for database access. A separate least-privilege MySQL application user is a planned improvement.

### Planned Fernet key rotation

Key rotation requires a migration strategy because existing vault entries are encrypted using the original key.

The planned approach uses `MultiFernet`:

1. Introduce a new Fernet key.
2. Configure `MultiFernet` with the new key first and the old key second.
3. Encrypt new entries using the new key.
4. Continue decrypting existing entries using either configured key.
5. Gradually re-encrypt existing database records using the new key.
6. Remove the old key only after confirming migration is complete.

`MultiFernet` does not automatically migrate database records; this requires an application-level migration process.

---

## Logging, Monitoring, and Threat Detection

### CloudWatch alarms

The project currently configures five CloudWatch alarms:

| Alarm | Metric | Period | Evaluation | Threshold |
|---|---|---:|---:|---|
| Public ALB unhealthy targets | `UnHealthyHostCount` | 60 sec | 1 | >= 1 |
| Internal ALB unhealthy targets | `UnHealthyHostCount` | 60 sec | 1 | >= 1 |
| Public ALB 5xx errors | `HTTPCode_ELB_5XX_Count` | 300 sec | 1 | >= 5 |
| RDS CPU utilization | `CPUUtilization` | 300 sec | 2 | >= 80% |
| RDS free storage | `FreeStorageSpace` | 300 sec | 2 | <= 2 GiB |

All five alarms use `notBreaching` for missing-data treatment.

The unhealthy-target alarms use one-minute periods. The other alarms use five-minute periods. Alarm settings do not guarantee an exact reaction time because metric publication and CloudWatch evaluation delays can affect state changes.

Frontend and backend Auto Scaling Groups use CPU target tracking at 50%. Auto Scaling manages the associated target-tracking alarms.

### Logs and threat detection

| Service | Configuration |
|---|---|
| CloudWatch Logs | RDS error and slow query logs, 30-day retention |
| ALB access logs | S3 storage |
| CloudTrail | Multi-Region trail, management read/write events, global service events, log file integrity validation |
| GuardDuty | Enabled for threat detection |
| Shield Standard | Automatically included with supported AWS services such as Elastic Load Balancing |

CloudTrail logs are stored in the manually provisioned `depi-cloudtrail` S3 bucket.

**Monitoring limitations:** CloudWatch Agent for EC2 memory and disk metrics, VPC Flow Logs, and SNS/email alarm notifications are not currently configured.

---

## Terraform and Remote State

The infrastructure is managed using Terraform and organized into reusable modules.

| Component | Version / Configuration |
|---|---|
| Terraform | 1.17.1 |
| AWS Provider | 6.71.0 |
| Random Provider | 3.9.1 |
| AWS Region | `us-east-2` |

The root configuration uses reusable modules for networking, security, compute, load balancing, databases, and supporting AWS services.

### Remote state

Terraform state is stored in the S3 bucket `depi-terraform-backend`.

The backend configuration uses:

- SSE-S3 encryption.
- S3 versioning.
- Native S3 state locking.

A lifecycle policy retains the 10 most recent noncurrent object versions and deletes older noncurrent versions after 30 days. It does not automatically expire the current state object.

---

## Prerequisites and Deployment

### Prerequisites

- AWS account with permissions to create the required infrastructure.
- AWS CLI installed and configured.
- Terraform 1.17.1.
- Docker and Git installed.
- Access to the required domain DNS settings.
- ACM certificate issued for `vault.mostafa-medhat.online` in the public ALB's AWS Region.
- Application source code and Docker build files.

**Cost consideration:** NAT Gateways, Application Load Balancers, EC2 instances, and Multi-AZ RDS can generate ongoing AWS charges. Review estimated costs before deployment.

### Deployment workflow

**1. Clone the repository**

```bash
git clone https://github.com/mostafamedhat1983/secure-aws-three-tier-architecture.git
cd secure-aws-three-tier-architecture
```

**2. Configure AWS credentials and verify the active identity**

```bash
aws configure
aws sts get-caller-identity
```

**3. Initialize Terraform**

Run from the Terraform root directory:

```bash
terraform init
```

**4. Review and deploy**

```bash
terraform plan
terraform apply
```

Review the plan before confirming deployment.

**5. Build and push container images**

Build the frontend and backend images using their respective Dockerfiles. Authenticate Docker to ECR:

```bash
aws ecr get-login-password --region us-east-2 | docker login --username AWS --password-stdin <AWS_ACCOUNT_ID>.dkr.ecr.us-east-2.amazonaws.com
```

Tag and push the images to their respective Terraform-managed repositories.

ECR tags are immutable, so use a new tag for each image release.

**6. Deploy application updates**

After pushing a new image, the relevant EC2 instances must be refreshed or replaced to run the updated image. Frontend and backend are deployed independently through their Auto Scaling Groups.

**7. Access the application**

`https://vault.mostafa-medhat.online`

---

## Validation

After deployment, verify the following:

- [ ] Public ALB accepts HTTPS on port 443 and uses the ACM certificate.
- [ ] Both ALBs forward traffic to their intended target groups and targets are healthy.
- [ ] Frontend/backend instances have no public IP addresses; RDS is not publicly accessible.
- [ ] Private DNS resolves `backend.vault.internal`.
- [ ] Frontend and backend use separate IAM roles; frontend cannot retrieve backend application secrets.
- [ ] EC2 instances use IMDSv2 and Session Manager works without public SSH exposure.
- [ ] Account passwords are stored as bcrypt hashes and vault secrets are encrypted before database storage.
- [ ] Record ownership is checked before vault secrets are decrypted.
- [ ] Backend-to-RDS connections use TLS and verify the RDS server certificate.
- [ ] Containers run as non-root with read-only root filesystems, dropped capabilities, and resource limits.
- [ ] ECR image scanning and immutable tags are enabled.
- [ ] CloudWatch alarms, ALB access logs, RDS logs, CloudTrail, GuardDuty, and WAF are configured.

---

## Resources Created Manually

Some supporting resources are provisioned outside Terraform.

| Resource | Purpose |
|---|---|
| `depi-alb-logs` S3 bucket | ALB access logs |
| `depi-cloudtrail` S3 bucket | CloudTrail logs |
| ACM certificate | HTTPS for the public ALB |
| Namecheap DNS record | Public application domain |

The ECR repositories are managed through Terraform. The manually created S3 buckets use SSE-S3 encryption and have the required service policies and permissions.

---

## Destroying the Infrastructure

To remove Terraform-managed infrastructure:

```bash
terraform destroy
```

Review the planned destruction before confirming.

**Important database warning:** The current RDS configuration uses `skip_final_snapshot = true`. Destroying the database does not create a final snapshot automatically, and database data can be permanently lost. Take any required backups first.

Resources created manually outside Terraform, including the supporting S3 buckets, ACM certificate, and Namecheap DNS record, may need to be managed separately.

---

## Planned Improvements

### Application security

- Implement safe Fernet key rotation using `MultiFernet` and a database migration process.
- Create a dedicated least-privilege MySQL application user.
- Review and improve CSRF protection.
- Review application session and database credential rotation.

### Infrastructure and monitoring

- Enable VPC Flow Logs.
- Deploy CloudWatch Agent for EC2 memory and disk metrics.
- Configure SNS or email notifications for CloudWatch alarms.
- Perform an RDS backup restoration test.
- Evaluate AWS Config, Security Hub, and VPC endpoints.

### CI/CD and testing

- Add GitHub Actions for Terraform formatting, validation, and infrastructure security checks.
- Integrate Trivy scanning into the image build workflow and add vulnerability deployment gates.
- Add application unit, integration, and end-to-end tests.
- Perform security, resilience, and performance testing.
- Test instance replacement, Availability Zone failures, database failover, and recovery.

### Load balancer

- Add HTTP-to-HTTPS redirection on the public ALB.
