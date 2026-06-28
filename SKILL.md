---
name: aws-managed-directory-sr-engineer
description: "Senior engineer skill for AWS Managed Microsoft Active Directory (AWS Managed AD). Load when designing, deploying, operating, troubleshooting, or hardening AWS Directory Service environments. Covers directory provisioning, trust relationships, schema extensions, multi-region replication, CloudWatch monitoring, log forwarding, GPO management, domain join automation, security hardening, incident response, and integration with AWS services (WorkSpaces, RDS, IAM Identity Center, SSO). Use when the user mentions AWS Managed AD, AWS Directory Service, domain controllers on AWS, LDAP on AWS, AD trusts in AWS, or hybrid identity with AWS."
metadata:
  author: Karthikeya Allada
  version: '1.0'
---

# AWS Managed Directory SR Engineer

## When to Use This Skill

Load this skill when the user needs expert guidance on:

- Architecting or provisioning AWS Managed Microsoft AD directories
- Configuring trust relationships between AWS Managed AD and on-premises or other AD forests
- Extending the directory schema (LDIF-based extensions)
- Setting up and managing multi-region replication (Enterprise Edition)
- Monitoring domain controller health and scaling with CloudWatch
- Forwarding security logs to CloudWatch Logs
- Integrating AWS Managed AD with AWS services (WorkSpaces, RDS, IAM Identity Center, SSO, EC2)
- Hardening directory security, GPO management, and delegated administration
- Troubleshooting directory issues, Netlogon, Kerberos, and replication failures
- Automating operations with PowerShell, AWS CLI, and the Directory Service API
- Disaster recovery and forest recovery procedures
- Compliance auditing (SOX, FedRAMP, ISO 27001) for directory environments

---

## Core Concepts

### Directory Type Selection

| Directory Type | Best For | User Limit |
|---|---|---|
| AWS Managed Microsoft AD (Standard) | Up to 5,000 users, basic AD workloads | ~5,000 |
| AWS Managed Microsoft AD (Enterprise) | 5,000+ users, multi-region, trusts, full AD feature set | Unlimited |
| AD Connector | Proxying existing on-premises AD to AWS | — |
| Simple AD | Low-cost, Samba 4-compatible, LDAP-aware apps | ≤ 5,000 |

**Key SR Engineer Rule:** Always recommend Enterprise Edition when the customer needs multi-region replication, forest-level trusts, or enterprise-scale workloads. Standard Edition does not support multi-region replication.

---

## Provisioning a Directory

### Pre-Provisioning Checklist

1. **VPC requirements**: At least two private subnets in separate Availability Zones. Confirm there is no CIDR overlap with on-premises networks that will be trusted.
2. **DHCP options set**: Create a DHCP options set pointing to the directory DNS servers; assign it to the VPC so instances resolve the domain automatically.
3. **Security group**: AWS auto-creates and manages the directory security group. Do NOT associate it with EC2 instances — AWS may modify it without notice.
4. **Credentials**: Note the Admin account ID (`Admin`) and password. This cannot be recovered if lost.
5. **Username restrictions**: Characters `!\"#$%&'()*+,/:;<=>?@[\\]^` `` ` `` `{|}~` and spaces are not allowed in usernames for AWS applications (WorkSpaces, WorkDocs, WorkMail, QuickSight). The `@` symbol is allowed only before a UPN suffix.

### Provisioning Steps (Console)

1. Open **AWS Directory Service** console → **Set up directory**.
2. Select directory type (Enterprise for production).
3. Provide directory DNS name, NetBIOS name, Admin password, and description.
4. Select VPC and two subnets in different AZs.
5. Review and create. AWS deploys two domain controllers across the selected AZs.

### Post-Provisioning Best Practices

- **Add domain controllers**: Deploy additional DCs beyond the default two for higher resiliency and scale-out performance. Use the **Scale domain controllers** option in the Directory Details page.
- **Enable SNS monitoring**: Set up Amazon SNS notifications to alert on directory status changes (Active → Impaired or Inoperable).
- **Enable CloudWatch log forwarding**: Forward security logs to CloudWatch Logs immediately after provisioning (see Monitoring section).
- **Conditional forwarder persistence**: When creating conditional forwarders, always enable "Store this conditional forwarder in Active Directory, replicate as follows." This ensures forwarder persistence across DC replacements.

---

## Trust Relationships

### Trust Setup Checklist

Before creating a trust:
- Trust type must match on both sides (Forest or External).
- Trust direction must be complementary: Outgoing on the trusting domain, Incoming on the trusted domain.
- Both FQDNs and NetBIOS names must be unique across forests/domains.
- Configure conditional forwarders on both sides before creating the trust.

### Configuring a Trust (Console)

**On-premises side:**
1. Open DNS Manager → Conditional Forwarders → New Conditional Forwarder.
2. Set DNS domain to the AWS Managed AD FQDN; enter the DNS IP addresses from the Directory Details page.
3. Enable "Store this conditional forwarder in Active Directory, replicate as follows: All DNS servers in this domain."

**AWS Managed AD side:**
1. Directory Service console → select Directory ID → **Networking & security** tab.
2. Trust relationships section → **Actions** → **Add trust relationship**.
3. Fill in: trust type, trusted domain FQDN, trust password, trust direction.
4. Enter the on-premises DNS server IP as the conditional forwarder.
5. If on-premises DNS uses public (non-RFC 1918) IPs, add IP routes under the **IP routing** section.
6. Choose **Add routes to the security group for this directory's VPC**.

**Verify:**
- Select the trust → **Actions** → **Verify trust relationship**.
- Check both directions (Outgoing and Incoming verifications).

### Trust Troubleshooting (Netlogon/CVE-2020-1472)

AWS Managed AD enforces secure Netlogon channel patching (CVE-2020-1472 mitigation). Symptoms include trust validation failures or device authentication rejections.

- Search CloudWatch Logs for **Event ID 5827** (device/workstation auth issues) or **Event ID 5828** (AD trust validation failures).
- Update non-compliant clients to use secure Netlogon channels.
- For legacy devices that cannot be updated, consult Microsoft's enforcement mode guidance.

---

## Schema Extensions

Schema extensions are permanent and irreversible. Approach with caution.

### Guidelines

- Use LDAP Data Interchange Format (LDIF) files to submit extensions.
- Only add new object classes and attributes — you cannot modify or delete existing core AD schema elements.
- Each new attribute or class requires a unique **AD Object Identifier (OID)**. Obtain OIDs from IANA or your organization's registered arc.
- Index only attributes that are used in frequent, important queries. Over-indexing wastes directory space and degrades performance on rapidly-changing indexed values.
- Schema extension operations can only be initiated from the **primary Region** in a multi-region setup.
- For Hybrid Edition: make schema extensions directly on self-managed AD; they replicate automatically to the AWS hybrid directory.

### Extension Process

1. Prepare a valid LDIF file with the new schema definitions.
2. Directory Service console → select Directory ID → **Schema** tab → **Upload LDIF file**.
3. Monitor the extension status in the console. Extensions are applied across all domain controllers.
4. Validate with LDAP browser or `ldifde` / `dsquery` tools.

---

## Multi-Region Replication

Only available on Enterprise Edition. The initial Region is the **primary Region**; additional regions are read-write replicas.

### Primary vs. Additional Regions

- Global operations (create AD trusts, update schema) can **only** be performed from the primary Region.
- Regional features (log forwarding, SNS monitoring, adding DCs) must be configured per-region by selecting the target region in the Multi-Region replication section.

### Adding a Region

1. Directory Details page → **Multi-Region replication** section → **Add Region**.
2. Select the target Region, VPC, and two subnets in separate AZs.
3. After the region is added, configure:
   - Additional domain controllers (optional but recommended).
   - SNS monitoring for the new region.
   - CloudWatch log forwarding for the new region.

### Multi-Region Operational Notes

- Replication is AD-native; it does not require manual data sync tooling.
- When viewing Directory Details, always select the specific region context before managing region-specific settings.

---

## Monitoring & Scaling

### CloudWatch Metrics to Track

| Metric Category | Metric Name | Why It Matters |
|---|---|---|
| Processor | % Processor Time | DC CPU saturation — triggers additional DC deployment |
| LogicalDisk | % Free Space | Directory database storage health |
| Memory | Committed Bytes in Use | Memory pressure on DCs |
| Database | I/O Database Reads Average Latency | AD database I/O performance |
| Network Interface | Current Bandwidth | Replication and client traffic |
| DNS | Recursive Queries/Sec | DNS load — indicator of client-to-DC ratio |

**Best Practice:** Create a separate CloudWatch dashboard per directory. Do not mix metrics from multiple directories in one dashboard.

### Scaling Decisions

- Monitor CPU and DNS query rates. When sustained CPU exceeds ~70% or DNS queries spike, add domain controllers.
- Use the Directory Service console → **Scale domain controllers** option.
- Do NOT place a load balancer in front of AWS Managed AD endpoints. AD uses its own DC locator algorithm (DNS SRV records) to find the most responsive DC. External load balancers can route to DCs that are starting up and not yet ready.

---

## Log Forwarding to CloudWatch

Enabling log forwarding sends domain controller security event logs to CloudWatch Logs.

### Console Method

1. Directory Details → **Networking & security** tab → **Log forwarding** → **Enable**.
2. Create a new CloudWatch log group or select an existing one (recommended prefix: `/aws/directoryservice/`).

### CLI Method

```bash
# Step 1: Create log group
aws logs create-log-group --log-group-name /aws/directoryservice/<directory-id>

# Step 2: Create IAM resource policy granting Directory Service write access
# Save policy JSON to DSPolicy.json first, then:
aws logs put-resource-policy \
  --policy-name DSLogPolicy \
  --policy-document file://DSPolicy.json

# Step 3: Create log subscription
aws ds create-log-subscription \
  --directory-id <directory-id> \
  --log-group-name /aws/directoryservice/<directory-id>
```

**DSPolicy.json example (wildcard method):**
```json
{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": {"Service": "ds.amazonaws.com"},
    "Action": ["logs:CreateLogStream", "logs:PutLogEvents"],
    "Resource": "arn:aws:logs:*:*:log-group:/aws/directoryservice/*"
  }]
}
```

---

## Security Hardening

### Critical Rules

- **Do not alter predefined OUs, users, or groups** created by AWS. These are managed by AWS and are required for directory operations. Altering them can render the directory inaccessible.
- **SMB version**: Only SMBv2 and newer are supported for SYSVOL/NETLOGON access. Update all SMBv1 clients immediately. Audit SMBv1 connections via the `Microsoft-Windows-SMBServer/Audit` event log on domain controllers.
- **Security group**: Do not open additional ports on the directory security group. Do not associate the directory security group with EC2 instances.
- **Selective authentication**: When creating forest trusts, enable selective authentication to restrict which users from the trusted forest can authenticate to AWS resources. Disable only when broad cross-forest access is required.

### Tiered Administration Model

Implement a tiered administration model to limit lateral movement risk:

- **Tier 0**: Domain Admins, Schema Admins, Enterprise Admins — strictly controlled, no internet access from these accounts.
- **Tier 1**: Server admins — manage member servers.
- **Tier 2**: Workstation/service account admins.

Use **delegated administration** via OU-level ACLs to grant least-privilege management to application teams without granting Domain Admin rights.

### GPO Management

- Always test GPO changes in a staging OU before applying to production.
- Use **Resultant Set of Policy (RSoP)** and `gpresult /r` to validate effective policy on EC2 instances.
- Back up GPOs before modification using `Backup-Gpo` PowerShell cmdlet.

### Compliance Logging Events to Monitor

| Event ID | Description |
|---|---|
| 4624 | Successful logon |
| 4625 | Failed logon |
| 4720 | User account created |
| 4728/4732/4756 | Member added to security group |
| 4740 | Account lockout |
| 5827 | Netlogon device auth rejection (CVE-2020-1472) |
| 5828 | Netlogon trust validation rejection |

---

## Domain Join Automation

### Automatic Domain Join (Preferred)

When launching EC2 instances (Windows), use the **Domain join directory** option during instance creation. Select the correct Directory Service directory — this eliminates manual domain join steps.

### Manual Domain Join

1. Ensure the EC2 instance has network connectivity to the directory DNS servers.
2. Configure the instance's DNS settings to point to the directory's DNS IP addresses.
3. Use `Add-Computer` (PowerShell) or the System Properties GUI to join the domain.
4. **Always snapshot/backup the instance before attempting a manual Linux domain join** — failed join procedures can render Linux instances unreachable.

### Linux Domain Join

Use AWS Systems Manager (SSM) State Manager with the `AWS-JoinDirectoryServiceDomain` document for automated, repeatable Linux domain joins.

---

## Integration with AWS Services

### RDS (SQL Server / MySQL / PostgreSQL)

- Enable Windows Authentication on RDS SQL Server by associating the RDS instance with the AWS Managed AD directory.
- The RDS instance creates a domain-joined computer account in the directory.
- Use IAM roles (`AmazonRDSDirectoryServiceAccess`) on the RDS instance.

### WorkSpaces

- WorkSpaces must be launched in the same VPC as the directory (or a VPC peered with it).
- Use the directory as the identity source. Username restrictions apply (no special characters).
- Enable MFA via RADIUS server integration for WorkSpaces authentication.

### IAM Identity Center (SSO)

- Connect AWS Managed AD as the identity source in IAM Identity Center.
- Sync groups and users from the directory. Use AD security groups to control AWS account and permission set assignments.
- Enable attribute-based access control (ABAC) using AD user attributes for fine-grained permission policies.

### Amazon EC2 / Seamless Domain Join

- Enable seamless domain join by specifying the directory in the EC2 launch configuration.
- Assign an IAM instance profile with `AmazonSSMManagedInstanceCore` and `ds:DescribeDirectories` permissions.

---

## Troubleshooting Playbook

### Directory Status: Impaired

1. Check SNS notification for the status change timestamp.
2. Review CloudWatch Logs for Event IDs 5827/5828 (Netlogon issues) or replication errors.
3. Check DC processor and memory metrics — sustained high CPU may indicate a hot-spotted DC.
4. If a DC is unresponsive, AWS automation may trigger replacement. Do not attempt to restart DCs manually — contact AWS Support.

### Password Reset Failure (400 Bad Request)

- Cause: Duplicate user logon names in the AWS Managed AD OU.
- Resolution: Identify and deduplicate objects with identical `sAMAccountName` or `userPrincipalName` attributes using ADUC or PowerShell (`Get-ADUser`).

### LDAP Query Performance

- Broad LDAP queries across tens of thousands of objects can cause CPU hot-spotting on a single DC.
- Use efficient, indexed attributes in search filters (`sAMAccountName`, `objectGUID`, `mail`).
- Avoid wildcard prefixes in LDAP filters (e.g., `*(cn=*smith)` scans all objects).
- If hot-spotting persists, add domain controllers to distribute load.

### Trust Validation Failures

1. Verify conditional forwarders are configured and replicating on both sides.
2. Confirm trust type and direction match.
3. Check firewall rules — required ports between VPC and on-premises: TCP/UDP 88 (Kerberos), TCP/UDP 389 (LDAP), TCP 636 (LDAPS), TCP/UDP 445 (SMB), TCP 3268 (Global Catalog), TCP/UDP 53 (DNS), TCP 49152-65535 (RPC ephemeral ports).
4. Search CloudWatch Logs for Event ID 5828.
5. Verify trust password matches on both sides.

### DC Locator / Application Connectivity

- Applications must use the Windows DC locator service or DDNS — never hardcode DC IP addresses.
- Hard-coded DC IPs cause: connectivity loss during DC patching/replacement, DC hot-spotting, and potential AWS automation flagging the directory as Impaired.

---

## Automation with PowerShell & AWS CLI

### Common PowerShell Operations

```powershell
# List all directories
Get-DSDirectory

# Get directory details
Get-DSDirectory -DirectoryId d-xxxxxxxxxx

# Add domain controller
Add-DSDomainController -DirectoryId d-xxxxxxxxxx -Password (ConvertTo-SecureString "Password" -AsPlainText -Force)

# Reset user password
Set-ADAccountPassword -Identity username -NewPassword (Read-Host -AsSecureString) -Reset

# Backup GPOs
Backup-Gpo -All -Path C:\GPOBackups

# Check replication health
repadmin /replsummary

# Audit SMBv1 connections
Get-WinEvent -LogName "Microsoft-Windows-SMBServer/Audit" | Where-Object {$_.Id -eq 3000}
```

### Common AWS CLI Operations

```bash
# Describe directories
aws ds describe-directories

# Create trust relationship
aws ds create-trust \
  --directory-id d-xxxxxxxxxx \
  --remote-domain-name corp.example.com \
  --trust-password <password> \
  --trust-direction Two-Way \
  --trust-type Forest \
  --conditional-forwarder-ip-addrs 10.0.1.10

# Add domain controller
aws ds add-domain-controller \
  --directory-id d-xxxxxxxxxx

# Enable log forwarding
aws ds create-log-subscription \
  --directory-id d-xxxxxxxxxx \
  --log-group-name /aws/directoryservice/d-xxxxxxxxxx

# Describe schema extensions
aws ds describe-schema-extensions \
  --directory-id d-xxxxxxxxxx
```

---

## Disaster Recovery

### Forest Recovery Procedure

1. Identify the scope of failure (single DC, entire directory, multi-region).
2. If a DC is unresponsive: AWS automation typically detects and replaces it. Monitor via SNS and CloudWatch. Contact AWS Support for manual DC restart.
3. For full directory restore: AWS manages domain controller recovery — file an AWS Support case. For self-managed AD linked via trust, follow standard AD forest recovery procedures.
4. Ensure conditional forwarders are persistent (AD-replicated) — this prevents DNS resolution failure after DC replacement.

### Pre-Disaster Preparation

- Enable SNS notifications on every directory in every region.
- Enable CloudWatch log forwarding and retain logs for at least 90 days (compliance).
- Document all trust relationships, schema extensions, and OU delegation ACLs.
- Maintain a PowerShell runbook for emergency user password resets and account unlock procedures.
- Test domain join automation quarterly.

---

## References

- [AWS Managed Microsoft AD Best Practices](https://docs.aws.amazon.com/directoryservice/latest/admin-guide/ms_ad_best_practices.html)
- [AWS Managed Microsoft AD Troubleshooting](https://docs.aws.amazon.com/directoryservice/latest/admin-guide/ms_ad_troubleshooting.html)
- [Schema Extensions](https://docs.aws.amazon.com/directoryservice/latest/admin-guide/ms_ad_schema_extensions.html)
- [Trust Relationships](https://docs.aws.amazon.com/directoryservice/latest/admin-guide/ms_ad_setup_trust.html)
- [Multi-Region Replication](https://docs.aws.amazon.com/directoryservice/latest/admin-guide/multi-region-add-region.html)
- [CloudWatch Monitoring for AWS Managed AD](https://docs.aws.amazon.com/directoryservice/latest/admin-guide/ms_ad_monitor_dc_performance.html)
- [Log Forwarding to CloudWatch Logs](https://docs.aws.amazon.com/directoryservice/latest/admin-guide/ms_ad_enable_log_forwarding.html)
- [AWS Directory Service Features](https://aws.amazon.com/directoryservice/features/)
- [Scaling Options for AWS Directory Service](https://aws.amazon.com/blogs/security/explore-scaling-options-for-aws-directory-service-for-microsoft-active-directory/)
