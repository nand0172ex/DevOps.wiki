
## 🔵 BASIC LEVEL (1–15)

***

### **Q1. Scenario:**

You need cheap, highly durable storage for application logs. Which AWS service will you use and why?

**Answer:**  
Amazon S3 best choice hai kyunki ye **11 9’s durability** provide karta hai aur virtually unlimited storage deta hai. Logs ke liye S3 sasta, scalable aur reliable hota hai. Lifecycle rules ke through old logs automatically **Glacier** me move ho sakte hain.

***

### **Q2. Scenario:**

A developer wants to store files up to 5 TB. Can S3 handle this?

**Answer:**  
Haan. S3 single object size **5 TB** tak allow karta hai. Agar object 100 MB se bada ho, to **Multipart Upload** use karna best practice hai for reliability and speed.

***

### **Q3. Scenario:**

A bucket data accidentally deleted ho gaya. How can you recover?

**Answer:**  
Agar **Versioning enabled** hai to deleted object ka older version restore ho sakta hai. Without versioning, data permanently lost hota hai. Isliye production buckets me **Versioning ON** rakhna must hai.

***

### **Q4. Scenario:**

User complains S3 upload is slow.

**Troubleshooting Answer:**

*   Check file size
*   Use **Multipart Upload**
*   Ensure same region upload
*   For long distance, use **Transfer Acceleration**

***

### **Q5. Scenario:**

Your app needs static content hosting.

**Answer:**  
S3 static website hosting use ho sakta hai, but **best practice** hai S3 ko **CloudFront ke behind** rakhna for SSL, caching, security aur low latency.

***

### **Q6. Scenario:**

Why S3 is globally available but region‑specific?

**Answer:**  
S3 buckets **region‑specific** hote hain but service globally accessible hoti hai. Ye data residency aur latency control ke liye important hai.

***

### **Q7. Scenario:**

How do you secure sensitive data in S3?

**Answer:**

*   Block Public Access ON
*   Encryption at rest (SSE‑KMS)
*   Encryption in transit (HTTPS)
*   Least privilege IAM policies

***

### **Q8. Scenario:**

Why did AWS recommend disabling ACLs?

**Answer:**  
ACLs complex aur error‑prone hote hain. AWS **Object Ownership – Bucket owner enforced** model recommend karta hai jisme ACL disabled hote hain aur security simpler hoti hai.

***

### **Q9. Scenario:**

Application in private subnet can’t access S3.

**Answer (Troubleshooting):**

*   NAT gateway missing OR
*   **S3 Gateway VPC Endpoint missing**

Best fix → **Gateway VPC Endpoint for S3**, no NAT required.

***

### **Q10. Scenario:**

You want to prevent accidental object overwrite.

**Answer:**  
Enable **Versioning**, jisse every update ka new version create hota rahe.

***

### **Q11. Scenario:**

How do you audit who accessed S3 objects?

**Answer:**

*   Enable **CloudTrail Data Events**
*   Enable **S3 Access Logs**  
    This helps in security audits.

***

### **Q12. Scenario:**

What happens if you delete a versioned bucket?

**Answer:**  
Bucket delete hone ke liye **all versions and delete markers** manually delete karne padte hain.

***

### **Q13. Scenario:**

Difference between bucket policy and IAM policy?

**Answer:**  
IAM policy user‑centric hoti hai, bucket policy resource‑centric hoti hai. S3 access control usually **bucket policy se jyada clear hota hai**.

***

### **Q14. Scenario:**

Which S3 storage class is cheapest?

**Answer:**  
**S3 Glacier Deep Archive**, but retrieval slow hota hai. Archival compliance data ke liye best.

***

### **Q15. Scenario:**

S3 durability vs availability?

**Answer:**  
Durability = data loss chance (\~0),  
Availability = access uptime.  
S3 durability zyada hoti hai than availability.

***

## 🟠 INTERMEDIATE LEVEL (16–35)

***

### **Q16. Scenario:**

Cost suddenly spike ho gaya S3 me.

**Troubleshooting Answer:**

*   Check storage class
*   Missing lifecycle rules
*   Multipart uploads incomplete  
    Solution → Lifecycle + AbortMultipartUpload

***

### **Q17. Scenario:**

Design log retention policy for 1 year.

**Answer:**

*   30 days: S3 Standard
*   90 days: S3 IA
*   365 days: Glacier  
    Lifecycle rules automate kar denge.

***

### **Q18. Scenario:**

Enable WORM (Write Once Read Many).

**Answer:**  
Use **S3 Object Lock** with Compliance mode. Ye legal aur financial data ke liye use hota hai.

***

### **Q19. Scenario:**

Website traffic global hai.

**Answer:**  
S3 + **CloudFront** + Route 53 latency routing → best solution.

***

### **Q20. Scenario:**

User gets 403 AccessDenied.

**Troubleshooting:**

*   Bucket public blocked
*   Missing policy
*   IAM permission missing
*   Not using correct VPC endpoint condition

***

### **Q21. Scenario:**

S3 objects encrypted but app can’t read.

**Answer:**  
Check **KMS key permissions**. IAM role ko `kms:Decrypt` allow nahi hai.

***

### **Q22. Scenario:**

Prevent uploads without encryption.

**Answer:**  
Bucket policy add karo:

```json
"Condition": { "StringNotEquals": { "s3:x-amz-server-side-encryption": "aws:kms" }}
```

***

### **Q23. Scenario:**

How to reduce S3 API calls cost?

**Answer:**

*   Increase object size
*   Use CloudFront caching
*   Avoid HEAD/GET excessive loops

***

### **Q24. Scenario:**

Can S3 be used as a database?

**Answer:**  
No. S3 object storage hai, not transactional DB. Analytics ke liye Athena use kar sakte ho.

***

### **Q25. Scenario:**

Need query a large CSV without downloading.

**Answer:**  
Use **S3 Select**, jo partial data return karta hai.

***

### **Q26. Scenario:**

How to stop public access across account?

**Answer:**  
Use **Account‑level Block Public Access**, ye sab buckets pe apply hota hai.

***

### **Q27. Scenario:**

Cross‑account access needed.

**Answer:**  
Bucket policy with trusted account + IAM role assume.

***

### **Q28. Scenario:**

Replication fails silently.

**Answer:**  
Check:

*   Versioning enabled (mandatory)
*   IAM replication role
*   KMS key permissions

***

### **Q29. Scenario:**

Large restore time from Glacier.

**Answer:**  
Expected behavior. Agar frequent access hota hai → **Glacier Instant Retrieval** or **S3 IA** choose karo.

***

### **Q30. Scenario:**

How to monitor S3 health?

**Answer:**  
CloudWatch metrics:

*   4xx / 5xx errors
*   Bytes downloaded/uploaded
*   Storage Lens

***

### **Q31. Scenario:**

Prevent delete of critical objects.

**Answer:**

*   Object Lock
*   MFA Delete
*   Restricted IAM delete permissions

***

### **Q32. Scenario:**

How to design S3 for multi‑tenant app?

**Answer:**  
Prefix‑based separation (`/tenantA/`), bucket policy conditions, or separate buckets per tenant.

***

### **Q33. Scenario:**

S3 request throttling issue?

**Answer:**  
Modern S3 auto‑scales. Issue usually app‑side retry logic or network issue hota hai.

***

### **Q34. Scenario:**

Need temporary access to upload files.

**Answer:**  
Use **Pre‑Signed URLs**, limited time & scope access.

***

### **Q35. Scenario:**

Lifecycle rule causing unexpected delete.

**Answer:**  
Check prefix filter, test in non‑prod first. Lifecycle rules **irreversible** hote hain.

***

## 🔴 ADVANCED / SRE LEVEL (36–50)

***

### **Q36. Scenario:**

Design S3 based DR strategy.

**Answer:**  
Enable **Cross‑Region Replication (CRR)** + Versioning + periodic restore drills.

***

### **Q37. Scenario:**

RPO < 15 minutes required.

**Answer:**  
Use **Replication Time Control (RTC)**.

***

### **Q38. Scenario:**

Security team wants exfiltration protection.

**Answer:**  
Bucket policy with:

*   `aws:SourceVpce`
*   `aws:PrincipalOrgID`
*   TLS enforcement

***

### **Q39. Scenario:**

How SREs reduce blast radius in S3?

**Answer:**

*   Multiple buckets
*   Separate accounts
*   SCP guardrails

***

### **Q40. Scenario:**

Design data lake on S3.

**Answer:**  
Raw → Processed → Curated zones  
Lifecycle + Glue + Athena architecture.

***

### **Q41. Scenario:**

Incident: sudden object delete.

**Answer:**  
Check CloudTrail Data Events → identify IAM role → roll back via versioning.

***

### **Q42. Scenario:**

Control access based on IP.

**Answer:**  
Bucket policy with `aws:SourceIp` or force CloudFront + WAF.

***

### **Q43. Scenario:**

Multi‑region low latency access.

**Answer:**  
S3 **Multi‑Region Access Points**.

***

### **Q44. Scenario:**

Need immutability + retention.

**Answer:**  
Object Lock + Compliance mode + retention policies.

***

### **Q45. Scenario:**

Prevent non‑TLS access.

**Answer:**  
Bucket policy deny if `aws:SecureTransport = false`.

***

### **Q46. Scenario:**

What breaks CRR most commonly?

**Answer:**

*   Missing versioning
*   KMS permissions
*   Different encryption settings

***

### **Q47. Scenario:**

How to measure S3 usage org‑wide?

**Answer:**  
S3 Storage Lens + Cost Explorer.

***

### **Q48. Scenario:**

How to audit public buckets continuously?

**Answer:**  
AWS Config + Access Analyzer + GuardDuty S3 alerts.

***

### **Q49. Scenario:**

S3 outage safety?

**Answer:**  
Multi‑region replication + cached data at CloudFront edge.

***

### **Q50. Final Interview One‑Liner**

**Answer:**  
**“Amazon S3 is not just storage — it’s the backbone of secure, durable, and cost‑optimized cloud data platforms when designed with lifecycle, security, and resiliency in mind.”**

***

