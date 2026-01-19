## 🔹 **FOUNDATION & CORE CONCEPTS (1–10)**

**Q1. What problem does AWS Route 53 solve?**

**Answer:**  
Route 53 ek **global DNS service** hai jo domain naam ko IP ya AWS resources me resolve karta hai. Saath hi saath ye **traffic management**, **high availability**, aur **failover** provide karta hai. Simple DNS se zyada, Route 53 ek intelligent routing engine hai.

***

**Q2. Why is AWS Route 53 considered highly available?**

**Answer:**  
Route 53 AWS ke **globally distributed DNS servers** use karta hai. DNS records multiple edge locations se serve hote hain, isliye agar ek location fail ho jaye tab bhi DNS resolve hota rehta hai.

***

**Q3. What does Route 53 actually mean?**

**Answer:**  
“53” DNS ka **port number (TCP/UDP 53)** hai. Route ka matlab routing DNS queries efficiently, isliye naam Route 53 pada.

***

**Q4. Is Route 53 regional or global?**

**Answer:**  
Route 53 ek **global service** hai, region‑specific nahi. Lekin ye regional resources jaise ALB, EC2, ho sakta hai unko point kare.

***

**Q5. Difference between Route 53 and traditional DNS?**

**Answer:**  
Traditional DNS sirf name resolution karta hai. Route 53 me **routing policies**, **health checks**, **failover**, aur **latency‑based decisions** hote hain — jo enterprise‑grade use cases ke liye required hote hain.

***

## 🔹 **HOSTED ZONES DEEP DIVE (11–18)**

 **Q6. What is a Hosted Zone in Route 53?**

**Answer:**  
Hosted Zone ek container hota hai jisme domain ke DNS records rehte hain. Ye define karta hai ki kaunsa domain kaise resolve hoga.

***

 **Q7. Public vs Private Hosted Zone?**

**Answer:**

*   **Public Hosted Zone:** Internet‑facing apps ke liye
*   **Private Hosted Zone:** Sirf VPC ke andar DNS resolution

Use case: `api.company.internal` for microservices.

***

**Q8. Can one private hosted zone attach to multiple VPCs?**

**Answer:**  
Haan, ek Private Hosted Zone ko **multiple VPCs (same ya different account)** ke sath associate kiya ja sakta hai.

***

 **Q9. Use case of Private Hosted Zone in real life?**

**Answer:**  
Microservices architecture me service discovery ke liye. Jaise:
`auth.service.internal` → internal ALB

***

 **Q10. What happens if a hosted zone is deleted?**

**Answer:**  
DNS records remove ho jaate hain aur domain resolution fail ho jayega. Live production me delete karna severe outage cause karta hai.

***

## 🔹 **DNS RECORD TYPES DEEP DIVE (11–20)**

 **Q11. Difference between A record and CNAME?**

**Answer:**

*   **A Record:** Domain → IP
*   **CNAME:** Domain → Another domain

Limitation: CNAME root domain pe allowed nahi hota.

***

 **Q12. What is an Alias record and why is it better?**

**Answer:**  
Alias AWS‑specific record hai jo AWS resources (ALB, CloudFront, S3) ko directly point karta hai.  
✅ Free  
✅ Root domain pe allowed  
✅ Auto‑updates on IP change

***

 **Q13. Alias vs CNAME – Interview answer?**

**Answer:**  
AWS resources ke liye **Alias preferred hai**, kyunki CNAME root domain pe kaam nahi karta aur paid DNS query hoti hai.

***

 **Q14. Why MX records are important?**

**Answer:**  
MX records email routing define karte hain. Galat MX record → emails bounce ho jate hain.

***

 **Q15. Use of TXT record in AWS?**

**Answer:**  
TXT records domain verification, SPF, DKIM aur AWS services (ACM) ke liye use hote hain.

***

 **Q16. What is TTL and why important?**

**Answer:**  
TTL batata hai DNS response kitni der cache hoga.  
Low TTL = fast failover  
High TTL = less DNS queries

***

 **Q17. What is NS record?**

**Answer:**  
NS record batata hai kaunsa name server domain ka authority hai. Ye delegation ke liye zaroori hota hai.

***

 **Q18. What happens if TTL is very high during deployment?**

**Answer:**  
DNS changes late reflect hote hain, jisse **blue‑green ya failover delay** hota hai.

***

## 🔹 **ROUTING POLICIES (INTERVIEW FAVORITE 🚀) (19–30)**

 **Q19. What is Simple Routing?**

**Answer:**  
Single endpoint ke liye basic routing. No health check support.

***

 **Q20. Weighted Routing – real scenario?**

**Answer:**  
Blue‑Green deployment:  
90% traffic → Old version  
10% traffic → New version

***

 **Q21. Latency‑Based Routing use case?**

**Answer:**  
Global application where users ko nearest AWS region se response dena ho.

***

 **Q22. Difference between Geolocation and Latency routing?**

**Answer:**

*   **Latency:** Network speed based
*   **Geolocation:** User country/continent based

***

 **Q23. Failover Routing kab use hota hai?**

**Answer:**  
Disaster Recovery ke liye. Primary endpoint fail hone par traffic automatically secondary pe shift ho jata hai.

***

 **Q24. Can Failover routing work without health checks?**

**Answer:**  
Nahi. Health checks mandatory hote hain.

***

 **Q25. Multi‑value answer routing kya hai?**

**Answer:**  
Multiple healthy IPs return karta hai. Simple load balancing + health check.

***

 **Q26. Can Route 53 replace load balancer?**

**Answer:**  
Nahi. Route 53 DNS‑level routing karta hai, L7/L4 load balancing nahi.

***

 **Q27. What is Geoproximity routing?**

**Answer:**  
Traffic ko geographic distance ke basis pe route karta hai aur bias value se fine‑tuning possible hoti hai.

***

 **Q28. Route 53 vs Anycast?**

**Answer:**  
Route 53 Anycast DNS network use karta hai, jisse queries nearest edge location pe jati hain.

***

 **Q29. Can multiple routing policies be combined?**

**Answer:**  
Directly nahi, but architecture design ke through achieve kiya ja sakta hai.

***

 **Q30. Best routing for zero‑downtime deployment?**

**Answer:**  
**Weighted routing + health checks**

***

## 🔹 **HEALTH CHECKS & FAILOVER (31–38)**

 **Q31. How do Route 53 health checks work?**

**Answer:**  
Route 53 endpoints ko regular interval me check karta hai (HTTP/HTTPS/TCP). Failure detect hone par routing decisions change ho jate hain.

***

 **Q32. Can health checks monitor private resources?**

**Answer:**  
Directly nahi. Workaround: CloudWatch Alarm based health checks.

***

 **Q33. Health check failure ka impact?**

**Answer:**  
Failing endpoint DNS responses se remove ho jata hai, traffic healthy endpoint pe shift ho jata hai.

***

 **Q34. DNS‑level failover vs ALB failover?**

**Answer:**  
DNS‑level failover slower hota hai (TTL dependent). ALB failover real‑time hota hai.

***

 **Q35. Can Route 53 health check multiple endpoints?**

**Answer:**  
Haan, har record ke sath separate health check attach ho sakta hai.

***

 **Q36. How fast is Route 53 failover?**

**Answer:**  
Typically **30–120 seconds**, TTL pe depend karta hai.

***

 **Q37. Can health checks be disabled?**

**Answer:**  
Haan, temporarily disable kar sakte ho during maintenance.

***

 **Q38. Best practice for production health checks?**

**Answer:**  
Meaningful application‑level endpoint (like `/health`) use karo, sirf `/` nahi.

***

## 🔹 **ADVANCED & SRE‑LEVEL QUESTIONS (39–55)**

 **Q39. Route 53 role in Disaster Recovery architecture?**

**Answer:**  
Primary‑secondary region switch DNS ke through hota hai — cheap & effective DR strategy.

***

 **Q40. Route 53 with CloudFront use case?**

**Answer:**  
Custom domain CloudFront ke sath attach karne ke liye Alias record ka use hota hai.

***

 **Q41. Route 53 with ALB best practice?**

**Answer:**  
Always **Alias record + health checks** use karein.

***

 **Q42. Can Route 53 be used internally only?**

**Answer:**  
Haan, Private Hosted Zone ke through.

***

 **Q43. How Route 53 helps in SRE principles?**

**Answer:**

*   Reliability → Failover
*   Scalability → Global DNS
*   Resilience → Multi‑region routing

***

 **Q44. Route 53 cost model?**

**Answer:**

*   Hosted zone charges
*   DNS queries  
    Alias records free hote hain.

***

 **Q45. Can Route 53 reduce NAT Gateway cost?**

**Answer:**  
Indirectly haan — VPC endpoints + private DNS use karke.

***

 **Q46. What happens if DNS cache is poisoned?**

**Answer:**  
Route 53 DNSSEC support karta hai jo domain spoofing prevent karta hai.

***

 **Q47. What is DNSSEC in Route 53?**

**Answer:**  
DNS responses ko digitally sign karta hai to ensure authenticity.

***

**Q48. Route 53 vs External DNS providers?**

**Answer:**  
Route 53 deep AWS integration, better automation and IAM control provide karta hai.

***

**Q49. Common Route 53 mistakes?**

**Answer:**

*   High TTL during deployment
*   Wrong routing policy
*   Missing health checks

***

**Q50. One‑line interview summary of Route 53?**

**Answer:**  
**“AWS Route 53 is not just DNS, it’s a global traffic control system for highly available applications.”**

