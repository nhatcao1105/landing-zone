---
title: AWS Landing Zone Best Practices
description: Comprehensive guidelines for implementing and maintaining AWS Landing Zones
type: guidance
version: 1.0
---

# AWS Landing Zone Implementation Guide

## 1. Multi-Account Architecture

### Account Structure
- **Management Account**: AWS Organizations, billing, consolidated logging
- **Security Account**: GuardDuty, Security Hub, centralized IAM audit
- **Logging Account**: CloudTrail, VPC Flow Logs, Config aggregation
- **Shared Services Account**: VPN, DNS, shared resources
- **Workload Accounts**: Application-specific accounts per environment/team

### Implementation
```
Organization Root
├── Security OU
│   ├── Security Account
│   └── Logging Account
├── Infrastructure OU
│   └── Shared Services Account
└── Workloads OU
    ├── Production OU
    ├── Staging OU
    └── Development OU
```

## 2. Identity & Access Management

### IAM Identity Center (Successor to AWS SSO)
- Enable IAM Identity Center in management account
- Federate with corporate directory (Active Directory, Okta, etc.)
- Use permission sets instead of inline policies
- Implement least privilege access

### Permission Sets Strategy
- **ReadOnly**: Audit and monitoring roles
- **Developer**: Development environment access
- **Administrator**: Limited to security team
- **Custom**: Application-specific permissions

### Best Practices
- Never use root account credentials
- Enable MFA for all users
- Rotate credentials every 90 days
- Use temporary credentials via STS

## 3. Network Architecture

### VPC Design
- **CIDR Strategy**: Use non-overlapping ranges (e.g., 10.0.0.0/8 for prod, 10.128.0.0/9 for dev)
- **Subnets**: Public (NAT), Private (applications), Database (isolated)
- **Availability Zones**: Minimum 2 AZs per region for HA

### Connectivity
- **Transit Gateway**: Central hub for inter-VPC and on-premises connectivity
- **VPN**: Encrypted connection to corporate network
- **Direct Connect**: Dedicated network connection for high-bandwidth workloads
- **VPC Endpoints**: Private access to AWS services without internet gateway

### Network Segmentation
- Use security groups for instance-level filtering
- Use NACLs for subnet-level filtering
- Implement network segmentation by workload type

## 4. Security Baseline

### Foundational Services
- **AWS Config**: Track resource compliance and changes
- **CloudTrail**: Audit all API calls (enable in all accounts)
- **GuardDuty**: Threat detection using ML
- **Security Hub**: Centralized security findings
- **AWS Systems Manager Session Manager**: Secure shell access without SSH keys

### Service Control Policies (SCPs)
- Enforce encryption at rest and in transit
- Restrict region usage
- Prevent public S3 bucket creation
- Require MFA for sensitive operations
- Deny root account usage

### Example SCP
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Deny",
      "Action": "*",
      "Resource": "*",
      "Condition": {
        "StringNotEquals": {
          "aws:RequestedRegion": ["us-east-1", "us-west-2"]
        }
      }
    }
  ]
}
```

## 5. Logging & Monitoring

### Centralized Logging
- CloudTrail logs → S3 in Logging Account
- VPC Flow Logs → CloudWatch Logs or S3
- Application logs → CloudWatch Logs
- Enable log file validation for CloudTrail

### Monitoring & Alerting
- CloudWatch dashboards for key metrics
- SNS topics for critical alerts
- EventBridge for automated responses
- CloudWatch Alarms for threshold violations

### Log Retention
- CloudTrail: 90 days minimum
- VPC Flow Logs: 30 days minimum
- Application logs: Based on compliance requirements

## 6. Governance & Compliance

### AWS Control Tower (Recommended)
- Automates landing zone setup
- Provides guardrails (preventive and detective)
- Manages organizational policies
- Simplifies multi-account governance

### Guardrails
**Preventive** (SCP-based):
- Disallow public S3 bucket creation
- Require encryption for EBS volumes
- Restrict IAM policy changes

**Detective** (Config-based):
- Monitor CloudTrail logging
- Verify MFA is enabled
- Check for exposed access keys

### Compliance Frameworks
- Map controls to regulatory requirements (SOC 2, PCI-DSS, HIPAA)
- Use AWS Compliance Manager for tracking
- Regular compliance audits (quarterly minimum)

## 7. Cost Management

### Cost Allocation
- Use cost allocation tags on all resources
- Implement tag governance policies
- Enable Cost Anomaly Detection

### Budget Controls
- Set up AWS Budgets for each account
- Use Reserved Instances for predictable workloads
- Implement Savings Plans for compute
- Regular cost optimization reviews

### Tagging Strategy
```
Mandatory Tags:
- Environment: prod, staging, dev
- Owner: team or individual
- CostCenter: billing code
- Application: application name
- CreatedDate: YYYY-MM-DD
```

## 8. Disaster Recovery & Business Continuity

### Backup Strategy
- Enable AWS Backup for critical resources
- Cross-region backup replication
- Regular restore testing (quarterly)
- Document RTO and RPO for each workload

### High Availability
- Multi-AZ deployments for production
- Auto Scaling for compute resources
- RDS Multi-AZ for databases
- CloudFront for content distribution

## 9. Deployment & Infrastructure as Code

### IaC Tools
- **CloudFormation**: AWS-native, good for simple deployments
- **Terraform**: Multi-cloud, better for complex architectures
- **AWS CDK**: Programmatic infrastructure definition

### Best Practices
- Version control all infrastructure code
- Implement code review process
- Use separate stacks for different environments
- Automate deployments via CI/CD pipelines

## 10. Operational Excellence

### Runbooks & Documentation
- Document all manual processes
- Create runbooks for common incidents
- Maintain architecture diagrams
- Keep disaster recovery procedures updated

### Change Management
- Implement change advisory board (CAB)
- Use AWS Systems Manager Change Calendar
- Plan changes during maintenance windows
- Have rollback procedures

### Incident Response
- Define incident severity levels
- Establish escalation procedures
- Conduct post-incident reviews
- Maintain incident logs

## 11. Implementation Roadmap

### Phase 1: Foundation (Weeks 1-4)

#### Step 1.1: Set up AWS Organizations
**Objective**: Enable AWS Organizations in management account

**Detailed Steps**:
1. Sign in to AWS Management Console with root account
2. Navigate to AWS Organizations service
3. Click "Create organization"
4. Select "All features" option
5. Confirm and create

**Expected Outcome**: Organization created with management account as root

**Screenshot Reference**: `docs/screenshots/phase1/01-create-organization.png`

---

#### Step 1.2: Create Organizational Units (OUs)
**Objective**: Structure accounts hierarchically

**Detailed Steps**:
1. In Organizations console, go to "AWS accounts"
2. Click "Organize accounts" → "Create new OU"
3. Create OUs in this order:
   - Security OU
   - Infrastructure OU
   - Workloads OU
4. Under Workloads OU, create:
   - Production OU
   - Staging OU
   - Development OU

**Expected Outcome**: OU hierarchy matches the structure in section 1

**Screenshot Reference**: `docs/screenshots/phase1/02-create-ous.png`

---

#### Step 1.3: Create Mandatory Accounts
**Objective**: Create Security, Logging, and Shared Services accounts

**Detailed Steps**:
1. In Organizations console, click "Add an AWS account"
2. Select "Create AWS account"
3. Create accounts with these details:
   - **Security Account**
     - Email: security@company.com
     - Account name: Security
     - Move to: Security OU
   - **Logging Account**
     - Email: logging@company.com
     - Account name: Logging
     - Move to: Security OU
   - **Shared Services Account**
     - Email: shared-services@company.com
     - Account name: Shared Services
     - Move to: Infrastructure OU

**Expected Outcome**: Three new accounts created and placed in correct OUs

**Screenshot Reference**: `docs/screenshots/phase1/03-create-accounts.png`

---

#### Step 1.4: Enable CloudTrail
**Objective**: Enable organization-wide CloudTrail logging

**Detailed Steps**:
1. Switch to Logging Account
2. Navigate to CloudTrail service
3. Click "Create trail"
4. Configure:
   - Trail name: `organization-trail`
   - S3 bucket: Create new bucket `org-cloudtrail-logs-<account-id>`
   - Enable log file validation: Yes
   - Enable CloudWatch Logs: Yes
5. Under "Events", select:
   - Management events: All
   - Data events: S3, Lambda
6. Create trail
7. Return to Management Account → CloudTrail
8. Enable organization trail

**Expected Outcome**: CloudTrail logging enabled across all accounts

**Screenshot Reference**: `docs/screenshots/phase1/04-enable-cloudtrail.png`

---

#### Step 1.5: Enable AWS Config
**Objective**: Track resource compliance and changes

**Detailed Steps**:
1. In Management Account, navigate to AWS Config
2. Click "Get started"
3. Configure:
   - Recorder name: `default`
   - S3 bucket: Create new `aws-config-bucket-<account-id>`
   - SNS topic: Create new `aws-config-topic`
4. Select all AWS resources to record
5. Click "Next" → "Confirm"
6. Repeat in Security and Logging accounts

**Expected Outcome**: AWS Config enabled in all three accounts

**Screenshot Reference**: `docs/screenshots/phase1/05-enable-config.png`

---

#### Step 1.6: Implement Basic SCPs
**Objective**: Enforce foundational security policies

**Detailed Steps**:
1. In Management Account, go to Organizations → Policies → Service Control Policies
2. Enable SCP
3. Create policy: "Restrict Regions"
   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Effect": "Deny",
         "Action": "*",
         "Resource": "*",
         "Condition": {
           "StringNotEquals": {
             "aws:RequestedRegion": ["us-east-1", "us-west-2"]
           }
         }
       }
     ]
   }
   ```
4. Attach to Workloads OU
5. Create policy: "Prevent Public S3"
   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Effect": "Deny",
         "Action": [
           "s3:PutAccountPublicAccessBlock",
           "s3:PutBucketPublicAccessBlock"
         ],
         "Resource": "*"
       }
     ]
   }
   ```
6. Attach to all OUs

**Expected Outcome**: SCPs enforced across organization

**Screenshot Reference**: `docs/screenshots/phase1/06-implement-scps.png`

---

### Phase 2: Security & Networking (Weeks 5-8)

#### Step 2.1: Deploy Transit Gateway
**Objective**: Create central hub for VPC connectivity

**Detailed Steps**:
1. In Shared Services Account, navigate to VPC → Transit Gateways
2. Click "Create transit gateway"
3. Configure:
   - Description: `organization-tgw`
   - Amazon side ASN: 64512
   - Enable DNS support: Yes
   - Enable VPN ECMP support: Yes
4. Create transit gateway
5. Wait for state to become "available"
6. Create Transit Gateway Route Table
7. Enable resource sharing via AWS RAM

**Expected Outcome**: Transit Gateway created and ready for attachments

**Screenshot Reference**: `docs/screenshots/phase2/01-deploy-tgw.png`

---

#### Step 2.2: Configure VPCs and Subnets
**Objective**: Create network infrastructure with proper segmentation

**Detailed Steps**:

**Production VPC** (in Production Account):
1. Navigate to VPC → Create VPC
2. Configure:
   - Name: `prod-vpc`
   - CIDR: `10.0.0.0/16`
3. Create subnets:
   - Public (AZ-a): `10.0.1.0/24`
   - Public (AZ-b): `10.0.2.0/24`
   - Private (AZ-a): `10.0.11.0/24`
   - Private (AZ-b): `10.0.12.0/24`
   - Database (AZ-a): `10.0.21.0/24`
   - Database (AZ-b): `10.0.22.0/24`
4. Create Internet Gateway and attach
5. Create NAT Gateways in public subnets
6. Configure route tables:
   - Public: Route to IGW
   - Private: Route to NAT
   - Database: No internet access

**Development VPC** (in Development Account):
1. Repeat above with CIDR: `10.128.0.0/17`

**Staging VPC** (in Staging Account):
1. Repeat above with CIDR: `10.192.0.0/18`

**Expected Outcome**: Three VPCs with proper subnet segmentation

**Screenshot Reference**: `docs/screenshots/phase2/02-configure-vpcs.png`

---

#### Step 2.3: Attach VPCs to Transit Gateway
**Objective**: Enable inter-VPC communication

**Detailed Steps**:
1. In each workload account, navigate to VPC → Transit Gateway Attachments
2. Click "Create transit gateway attachment"
3. Configure:
   - Transit Gateway ID: Select organization TGW
   - Attachment type: VPC
   - VPC ID: Select respective VPC
   - Subnets: Select private subnets
4. Create attachment
5. In Shared Services Account, accept attachment
6. Configure Transit Gateway Route Table to route between VPCs

**Expected Outcome**: All VPCs connected via Transit Gateway

**Screenshot Reference**: `docs/screenshots/phase2/03-attach-vpcs-tgw.png`

---

#### Step 2.4: Enable GuardDuty
**Objective**: Enable threat detection across organization

**Detailed Steps**:
1. In Security Account, navigate to GuardDuty
2. Click "Enable GuardDuty"
3. Go to Settings → Organization
4. Enable delegated administrator
5. Select Security Account as delegated admin
6. In Management Account, authorize Security Account
7. In Security Account, enable organization-wide GuardDuty

**Expected Outcome**: GuardDuty enabled in all accounts with centralized findings

**Screenshot Reference**: `docs/screenshots/phase2/04-enable-guardduty.png`

---

#### Step 2.5: Enable Security Hub
**Objective**: Centralize security findings

**Detailed Steps**:
1. In Security Account, navigate to Security Hub
2. Click "Enable Security Hub"
3. Select security standards:
   - AWS Foundational Security Best Practices
   - CIS AWS Foundations Benchmark
   - PCI DSS
4. Go to Settings → Organization
5. Enable delegated administrator
6. Select Security Account
7. In Management Account, authorize
8. In Security Account, enable organization-wide Security Hub

**Expected Outcome**: Security Hub aggregating findings from all accounts

**Screenshot Reference**: `docs/screenshots/phase2/05-enable-security-hub.png`

---

#### Step 2.6: Set up IAM Identity Center
**Objective**: Centralize user access management

**Detailed Steps**:
1. In Management Account, navigate to IAM Identity Center
2. Click "Enable IAM Identity Center"
3. Choose identity source: AWS Directory Service or External IdP
4. Create permission sets:
   - **ReadOnly**
     - Attach: ReadOnlyAccess policy
   - **Developer**
     - Attach: PowerUserAccess policy
   - **Administrator**
     - Attach: AdministratorAccess policy
5. Create users/groups
6. Assign users to accounts with permission sets
7. Configure MFA requirement

**Expected Outcome**: IAM Identity Center configured with permission sets

**Screenshot Reference**: `docs/screenshots/phase2/06-setup-iam-identity-center.png`

---

### Phase 3: Governance (Weeks 9-12)

#### Step 3.1: Implement Control Tower Guardrails
**Objective**: Automate governance and compliance

**Detailed Steps**:
1. In Management Account, navigate to AWS Control Tower
2. Click "Set up landing zone"
3. Configure:
   - Home region: us-east-1
   - Additional regions: us-west-2
4. Review and create
5. Wait for setup completion (30-60 minutes)
6. Enable guardrails:
   - Go to Guardrails
   - Enable preventive guardrails:
     - Disallow public S3 bucket creation
     - Require encryption for EBS volumes
   - Enable detective guardrails:
     - Monitor CloudTrail logging
     - Verify MFA is enabled

**Expected Outcome**: Control Tower landing zone with guardrails enabled

**Screenshot Reference**: `docs/screenshots/phase3/01-control-tower-setup.png`

---

#### Step 3.2: Deploy Centralized Logging
**Objective**: Aggregate logs from all accounts

**Detailed Steps**:
1. In Logging Account, create S3 bucket: `central-logs-<account-id>`
2. Enable versioning and MFA delete
3. Create bucket policy to allow cross-account logging
4. In each account, configure:
   - CloudTrail → Send logs to central S3
   - VPC Flow Logs → Send to CloudWatch Logs
   - Application logs → Send to CloudWatch Logs
5. In Logging Account, create CloudWatch Log Group: `/aws/organization/logs`
6. Create subscription filters to aggregate logs
7. Set up CloudWatch Alarms for critical events

**Expected Outcome**: Centralized logging infrastructure operational

**Screenshot Reference**: `docs/screenshots/phase3/02-centralized-logging.png`

---

#### Step 3.3: Set up Cost Allocation Tags
**Objective**: Enable cost tracking and allocation

**Detailed Steps**:
1. In Management Account, navigate to Billing → Cost Allocation Tags
2. Activate user-defined tags:
   - Environment
   - Owner
   - CostCenter
   - Application
   - CreatedDate
3. Create tagging policy in Organizations
4. Attach to all OUs
5. In each account, tag all resources:
   ```
   Environment: prod/staging/dev
   Owner: team-name
   CostCenter: CC-12345
   Application: app-name
   CreatedDate: YYYY-MM-DD
   ```
6. Enable Cost Anomaly Detection

**Expected Outcome**: Cost allocation tags active and resources tagged

**Screenshot Reference**: `docs/screenshots/phase3/03-cost-allocation-tags.png`

---

#### Step 3.4: Create Compliance Dashboards
**Objective**: Monitor compliance posture

**Detailed Steps**:
1. In Security Account, navigate to CloudWatch → Dashboards
2. Create dashboard: `Compliance-Dashboard`
3. Add widgets:
   - Security Hub findings by severity
   - GuardDuty findings by type
   - Config compliance status
   - CloudTrail API activity
   - IAM Identity Center active sessions
4. Set refresh interval to 5 minutes
5. Create SNS topic for critical alerts
6. Add CloudWatch Alarms for:
   - High severity findings
   - Failed compliance checks
   - Unauthorized API calls

**Expected Outcome**: Real-time compliance dashboard operational

**Screenshot Reference**: `docs/screenshots/phase3/04-compliance-dashboard.png`

---

### Phase 4: Optimization (Weeks 13+)

#### Step 4.1: Optimize Costs
**Objective**: Reduce cloud spending

**Detailed Steps**:
1. In Management Account, navigate to Cost Explorer
2. Analyze spending by:
   - Service
   - Account
   - Tag (Environment, Application)
3. Identify top 5 cost drivers
4. For compute workloads:
   - Purchase Reserved Instances (1-year or 3-year)
   - Implement Savings Plans
5. For storage:
   - Enable S3 Intelligent-Tiering
   - Archive old logs to Glacier
6. Set up AWS Budgets with alerts at 80% and 100%
7. Schedule monthly cost review meetings

**Expected Outcome**: Cost optimization plan implemented

**Screenshot Reference**: `docs/screenshots/phase4/01-cost-optimization.png`

---

#### Step 4.2: Refine Security Policies
**Objective**: Strengthen security posture

**Detailed Steps**:
1. Review Security Hub findings quarterly
2. Update SCPs based on findings:
   - Add region restrictions if needed
   - Enforce encryption policies
   - Restrict dangerous actions
3. Implement additional guardrails:
   - Require VPC endpoints for S3
   - Enforce encryption for RDS
   - Require IMDSv2 for EC2
4. Conduct security assessment
5. Remediate findings with MTTR < 30 days

**Expected Outcome**: Enhanced security policies deployed

**Screenshot Reference**: `docs/screenshots/phase4/02-security-refinement.png`

---

#### Step 4.3: Automate Operational Tasks
**Objective**: Reduce manual operations

**Detailed Steps**:
1. Create Lambda functions for:
   - Auto-remediation of non-compliant resources
   - Automated backup verification
   - Cost anomaly notifications
2. Use EventBridge to trigger automation:
   - On Config non-compliance
   - On Security Hub findings
   - On CloudTrail events
3. Create Systems Manager Automation documents for:
   - Incident response
   - Backup recovery
   - Patch management
4. Test automation in dev environment first

**Expected Outcome**: Automated operational workflows in place

**Screenshot Reference**: `docs/screenshots/phase4/03-automation.png`

---

#### Step 4.4: Conduct Security Assessments
**Objective**: Validate security controls

**Detailed Steps**:
1. Quarterly security assessment:
   - Review all SCPs
   - Audit IAM permissions
   - Check encryption status
   - Verify MFA enforcement
2. Annual penetration testing
3. Review and update incident response procedures
4. Conduct disaster recovery drill
5. Document findings and remediation plan
6. Track remediation progress

**Expected Outcome**: Security assessment completed with action items

**Screenshot Reference**: `docs/screenshots/phase4/04-security-assessment.png`

## 12. Key Metrics & KPIs

- **Security**: Mean time to detect (MTTD), mean time to remediate (MTTR)
- **Compliance**: Policy compliance rate, audit findings
- **Cost**: Cost per workload, savings rate
- **Availability**: Uptime percentage, RTO/RPO achievement
- **Operations**: Incident frequency, change success rate

## 13. Common Pitfalls to Avoid

- ❌ Using root account for daily operations
- ❌ Storing credentials in code or configuration files
- ❌ Skipping multi-AZ deployments for production
- ❌ Not implementing proper tagging strategy
- ❌ Ignoring CloudTrail and Config logs
- ❌ Creating overly permissive IAM policies
- ❌ Deploying without infrastructure as code
- ❌ Neglecting disaster recovery testing

## 14. References & Resources

- [AWS Landing Zone Documentation](https://docs.aws.amazon.com/controltower/latest/userguide/what-is-control-tower.html)
- [AWS Well-Architected Framework](https://aws.amazon.com/architecture/well-architected/)
- [AWS Security Best Practices](https://aws.amazon.com/security/best-practices/)
- [AWS Organizations User Guide](https://docs.aws.amazon.com/organizations/latest/userguide/)
