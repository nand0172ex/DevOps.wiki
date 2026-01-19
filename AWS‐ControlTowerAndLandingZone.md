# 🛡️ AWS Control Tower / Landing Zone — 40 Scenario‑Based Interview Q\&A

*(100+ Accounts | Security, Patch, Cost, Access, Ops Lifecycle)*

> **Legend:**  
> **CT** = Control Tower, **AFT** = Account Factory for Terraform, **SSM** = Systems Manager, **SCP** = Service Control Policy, **SRA** = Security Reference Architecture, **II Center** = IAM Identity Center (AWS SSO).

***

## 🔵 BASICS & FOUNDATIONS (1–8)

**Q1. What is an AWS Landing Zone vs Control Tower?**  
**Ans:** Landing Zone = multi‑account governance ka **baseline design**. **Control Tower** us design ka **managed implementation** deti hai—**guardrails, account vending, OU structure, centralized logs/security** ready‑made. Large orgs me quick, consistent start ke liye best.

**Q2. Why multi‑account instead of single account?**  
**Ans:** **Blast radius kam**, billing isolation, compliance separation, different lifecycles (prod vs dev). SaaS vendors ko alag accounts dene se **least privilege** aur audits easy.

**Q3. What’s a typical OU structure?**  
**Ans:** `Root` → **Security OU (Log Archive, Audit)**, **Infrastructure/Shared Services**, **Sandbox**, **Workloads: Dev/Test/Prod**. Isse **SCPs** aur compliance neatly apply hote hain.

**Q4. Control Tower guardrails kya hote hain?**  
**Ans:** **Preventive (SCP)** + **Detective (AWS Config Rules)**. Example: disallow public S3, require CloudTrail enabled, disallow root MFA off, block regions.

**Q5. Account Factory kya karta hai?**  
**Ans:** **Vending machine** for accounts—baseline config (tags, IAM roles, logging, network baselines) auto‑apply karta hai. **Terraform users** ke liye **AFT** enterprise‑grade hai.

**Q6. IAM Identity Center (SSO) role?**  
**Ans:** Centralized login + **permission sets** (Reader, PowerUser, Auditor). HR/IdP se auto‑provision possible. **No long‑lived keys**.

**Q7. CT ke sath kaun se core services hamesha on?**  
**Ans:** **Organizations + SCPs**, **CloudTrail** org‑wide, **AWS Config**, **Log Archive account**, **Audit account** delegated admins ke sath (GuardDuty, Security Hub, Macie).

**Q8. Drift detection in Control Tower?**  
**Ans:** Agar account baseline se hat jaye, **drift detect** hota hai. **Repair** button se remediations apply, ya AFT pipelines se enforce.

***

## 🟠 SECURITY & VULNERABILITY MANAGEMENT (9–18)

**Q9. How do you do org‑wide vulnerability scanning?**  
**Ans:** **Amazon Inspector** (delegated admin in Security/Audit account) → **EC2/ECR scanning** org‑wide. Findings **Security Hub** me aggregate—**CIS/NIST** controls ke sath.

**Q10. Internet‑exposed risks kaise detect karoge?**  
**Ans:** **GuardDuty** (threat intel), **Security Hub** (conformance packs), **Macie** (PII in S3), **VPC Reachability Analyzer**, **S3 Block Public Access** SCP + detective guardrails.

**Q11. ECR image vulnerabilities?**  
**Ans:** Inspector auto‑scans ECR pushes. Failing severity par **CodePipeline gate** + Jira/Slack alert. Dev OU me permissive, Prod OU me strict.

**Q12. Keys & secrets multi‑account?**  
**Ans:** **KMS multi‑account key strategy**, strict key policies; **Secrets Manager** cross‑account access via resource policies; rotation via Lambda. SCP: disallow `kms:DisableKey`/`kms:ScheduleKeyDeletion`.

**Q13. S3 public exposure prevention?**  
**Ans:** Account‑level **Block Public Access = ON**, SCP to deny `s3:PutBucketPublic*`, **Macie** to detect PII buckets, Security Hub rules for public buckets.

**Q14. Incident flow if GuardDuty finds crypto mining?**  
**Ans:** **Auto‑response**: EventBridge → SSM Automation doc: quarantine SG, tag “Compromised,” snapshot EBS, disable instance profile, notify SecOps. Forensics in separate account.

**Q15. Network egress control?**  
**Ans:** Central **egress VPC** + **GWLB** inline firewalls, **VPC endpoints** to S3/Dynamo (no NAT), SCP deny `ec2:CreateInternetGateway` in workloads.

**Q16. Account hardening for prod?**  
**Ans:** SCP deny risky APIs, **CloudTrail + CloudWatch alarms**, IAM **Access Analyzer** on, **Root user protected** (no keys, MFA), **Config conformance packs**.

**Q17. Data residency/regional control?**  
**Ans:** **SCP to deny disallowed regions**, **Control Tower region deny guardrail**, tagging for data classification + backups in allowed regions only.

**Q18. How do you prove compliance?**  
**Ans:** **Audit account** with **Security Hub score**, **Config conformance packs**, **Evidence via CloudTrail/Config/S3 access logs**, curated dashboards.

***

## 🟡 PATCH, OS & APP UPDATE MANAGEMENT (19–27)

**Q19. 100 accounts me patching kaise karoge?**  
**Ans:** **SSM Patch Manager** org‑wide using **Resource Data Sync**, **Change Calendar**, **Maintenance Windows**, **Patch Baselines** per OU (Dev permissive, Prod strict), drift reports to Security Hub.

**Q20. Private subnets patching without NAT?**  
**Ans:** **VPC Interface Endpoints for SSM/EC2Messages/SSM Messages + S3 Gateway Endpoint** (for repos). No internet egress required.

**Q21. Zero‑touch SSM onboarding for new accounts?**  
**Ans:** AFT/Account Factory bootstrap: SSM agent/role, instance profile, VPC endpoints, Patch baselines tag‑based targeting (`PatchGroup=Prod`).

**Q22. App‑level patch governance?**  
**Ans:** **AppConfig/Parameter Store** for config, **CodeDeploy** blue/green, **Change Manager** approvals (CAB), CloudWatch alarms rollback.

**Q23. Golden AMI pipeline?**  
**Ans:** **EC2 Image Builder** with Inspector scans → AMI promotion → enforce via **Launch Templates** + **SCP** to block `RunInstances` from non‑approved AMIs.

**Q24. Kubernetes patch strategy?**  
**Ans:** **EKS managed node groups** updates, **IRSA** for AWS access, cluster‑autoscaler safe rollout; **Inspector/ECR scanning** for images.

**Q25. Windows patching?**  
**Ans:** SSM Patch Manager + WSUS catalogs optional. Maintenance windows with phased waves; Always‑on **SSM Inventory**.

**Q26. Patch exceptions for fragile workloads?**  
**Ans:** Custom Patch Baseline + explicit maintenance window; **Exception register** in Audit account; time‑boxed approvals.

**Q27. Patch compliance dashboard?**  
**Ans:** SSM **Compliance** + **Security Hub** findings aggregated in **Audit**; OU‑wise compliance heatmap dashboards.

***

## 🟣 COST, BUDGETS & ACCESS (28–34)

**Q28. 100 accounts ka billing/cost governance?**  
**Ans:** **Consolidated Billing** + **Cost Categories** + **CUR (Cost & Usage Report)** to data lake, **Budgets & Alerts**, **Anomaly Detection**, chargeback via **Cost Allocation Tags** (enforced via Tag Policies).

**Q29. Team ko sirf apne cost dekhna hai?**  
**Ans:** **AWS Billing Console access deny by default**; **Cost Explorer ReadOnly** in their OU/account; **Athena/QuickSight** dashboards scoped by tags/accounts.

**Q30. Cost guardrails?**  
**Ans:** **Budgets with SNS/Slack**, **Anomaly Detection**, SCP to block high‑risk expensive services in Sandbox, lifecycle policies for S3/Logs.

**Q31. Central FinOps role?**  
**Ans:** **Billing account** me **Cost & Usage** analyst role; CUR pipelines; **Reserved Instances/Savings Plans** strategy org‑level.

**Q32. Tagging governance?**  
**Ans:** **Tag Policies** (Organizations) enforce keys like `CostCenter, Owner, Environment`. CI/CD me tag checks.

**Q33. Shadow IT prevention?**  
**Ans:** **Service Control Policies** to allow only approved services/regions in sensitive OUs; Access Analyzer for external sharing detection.

**Q34. Showback/Chargeback model?**  
**Ans:** **CUR + Cost Categories** → per BU/OU cost sharing (shared services split); monthly recharge reports to Finance.

***

## 🟤 ACCESS, IDENTITY & OPS (35–40)

**Q35. Access model across 100 accounts?**  
**Ans:** **IAM Identity Center (SSO)** + **Permission Sets** (Auditor, ReadOnly, PowerUser). **Break‑glass** role for emergencies (logged/MFA). No long‑lived IAM users.

**Q36. Cross‑account automation without keys?**  
**Ans:** **STS AssumeRole** with **resource‑based policies**; AFT pipelines deploy infra per account; EventBridge bus for events fan‑out.

**Q37. Central logging & detection?**  
**Ans:** Org CloudTrail + S3 in **Log Archive**; CloudWatch log ingestion (VPC Flow Logs, ALB, WAF); **Athena queries** for investigations.

**Q38. Account lifecycle (create → operate → decommission)?**  
**Ans:** **Request via AFT/Service Catalog** → baseline attach (SCP, Guardrails, SSM, logging) → operate with scorecards (Security Hub) → **decommission playbook** (snapshot, offboard roles, close account).

**Q39. Region enable/disable governance?**  
**Ans:** **SCP denies** for non‑approved regions; Control Tower **region deny guardrail**; exceptions via change request.

**Q40. What if Control Tower doesn’t support a special control?**  
**Ans:** Use **Customizations for Control Tower (CfCT)** or **AFT** to deploy **custom SCPs / Config Rules / Lambda remediations**.

***

## 🧭 Reference Multi‑Account Blueprint (Text Diagram)

    Root
    ├─ Security OU
    │   ├─ Log Archive (Org Trail S3, Access logs)
    │   └─ Audit (Delegated Admin: Security Hub, GuardDuty, Macie, Inspector)
    ├─ Infrastructure OU
    │   ├─ Shared Services (SSO/IdP, DNS, Transit, Central Egress)
    │   └─ Tooling (CI/CD, AFT, Monitoring)
    ├─ Workloads OU
    │   ├─ Dev
    │   ├─ Test
    │   └─ Prod
    └─ Sandbox OU

    Core:
    - Control Tower Guardrails (SCP + Config)
    - SSM (Patch, Inventory, Change Manager)
    - Centralized Logging & CUR
    - IAM Identity Center permission sets
    - Tag Policies & Backup Policies

***

## ✅ Rapid‑Fire Best Practices (Cheat Points)

*   **SSO + Permission Sets**, no IAM users; no long‑lived keys
*   **Preventive SCPs** + **Detective Config rules** + **Auto‑remediation**
*   **Inspector/GuardDuty/Security Hub** — delegated admin, org‑wide
*   **SSM Patch Manager** with VPC endpoints, no NAT
*   **CUR + Budgets + Anomaly Detection**; enforce **Tag Policies**
*   **AFT/CfCT** for infra baselines; **Drift detection** = on
*   **Golden AMIs** + approved launch templates; SCPs block non‑approved
*   **Log Archive** immutable; S3 Object Lock for critical logs
*   **Region & service allow‑lists** via SCPs (especially for Sandbox/Dev)

***