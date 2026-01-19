- [[EC2]]
## BASIC EC2 (1–20)

Q1. What is Amazon EC2?  
Answer:  
Amazon EC2 ek AWS service hai jo cloud mein virtual servers provide karti hai jinko hum EC2 instances kehte hain. Inpe hum application deploy kar sakte hain bina physical server kharide.

***

Q2. Why do we use EC2?  
Answer:  
EC2 use karte hain kyunki ye scalable, flexible aur pay‑as‑you‑go model pe compute power deta hai. Load badhe toh scale kar sakte hain.

***

Q3. What is an EC2 instance?  
Answer:  
EC2 instance ek virtual machine hoti hai jo AWS data center mein run karti hai aur application host karti hai.

***

Q4. What is an AMI?  
Answer:  
AMI (Amazon Machine Image) ek template hota hai jisme OS, installed software aur configuration hoti hai jisse EC2 instance launch hota hai.

***

Q5. What are EC2 instance types?  
Answer:  
Instance types decide karte hain ki EC2 ko kitna CPU, RAM, storage aur network performance milegi.

***

Q6. What are common EC2 instance families?  
Answer:  
General Purpose (t3), Compute Optimized (c5), Memory Optimized (r5), Storage Optimized (i3).

***

Q7. What is Amazon Linux?  
Answer:  
Amazon Linux AWS ka optimized operating system hai jo EC2 ke liye best performance deta hai.

***

Q8. What is EBS in EC2?  
Answer:  
EBS (Elastic Block Store) EC2 instance ke liye persistent storage hai jisme data instance ke stop hone ke baad bhi safe rehta hai.

***

Q9. What is the root volume of EC2?  
Answer:  
Root volume OS disk hota hai jo instance launch hone pe attach hota hai, usually EBS hota hai.

***

Q10. Difference between stop and terminate EC2?  
Answer:  
Stop mein instance off hoti hai data safe rehta hai. Terminate mein instance permanently delete ho jati hai.

***

Q11. Can we change instance type after launch?  
Answer:  
Haan, instance stop karke instance type change kar sakte hain.

***

Q12. What is a key pair in EC2?  
Answer:  
Key pair SSH login ke liye use hoti hai jisse hum EC2 instance securely access karte hain.

***

Q13. What happens if key pair is lost?  
Answer:  
Direct login possible nahi hota, rescue via AMI ya snapshot use karte hain.

***

Q14. What is EC2 user data?  
Answer:  
User data startup script hota hai jo instance launch ke time automatically execute hota hai.

***

Q15. What is private IP and public IP?  
Answer:  
Private IP VPC ke andar communication ke liye hota hai, public IP internet access ke liye.

***

Q16. Does public IP change on restart?  
Answer:  
Haan, stop/start par public IP change hota hai (unless Elastic IP ho).

***

Q17. What is Elastic IP?  
Answer:  
Elastic IP static public IP hota hai jo instance ke restart ke baad bhi same rehta hai.

***

Q18. Is EC2 regional or global?  
Answer:  
EC2 regional service hai, har region mein alag instances hote hain.

***

Q19. What is EC2 metadata?  
Answer:  
EC2 metadata ek internal URL hota hai (169.254.169.254) jisse instance info milti hai.

***

Q20. What OS are supported by EC2?  
Answer:  
Amazon Linux, Ubuntu, RedHat, SUSE, Windows etc.

***

## SECURITY & NETWORKING (21–40)

Q21. What is a Security Group?  
Answer:  
Security Group ek virtual firewall hai jo EC2 inbound & outbound traffic control karta hai.

***

Q22. Are security groups stateful?  
Answer:  
Haan, security groups stateful hote hain.

***

Q23. What is NACL?  
Answer:  
Network ACL subnet level firewall hai jo allow aur deny dono rules support karta hai.

***

Q24. Difference between SG and NACL?  
Answer:  
SG instance level & stateful hota hai, NACL subnet level & stateless hota hai.

***

Q25. What SSH port is used in EC2?  
Answer:  
Port 22 Linux ke liye, Port 3389 Windows RDP ke liye.

***

Q26. How do you secure EC2 in production?  
Answer:  
Private subnet, no public IP, ALB + IAM role, limited SG rules, patching.

***

Q27. What is Bastion Host?  
Answer:  
Bastion host ek jump box hota hai jisse private EC2 instances access karte hain.

***

Q28. What is ENI?  
Answer:  
Elastic Network Interface EC2 ka network card hota hai jisme IPs aur SG attached hote hain.

***

Q29. Can one EC2 have multiple ENIs?  
Answer:  
Haan, advanced networking ke liye multiple ENIs possible hain.

***

Q30. What is VPC?  
Answer:  
VPC AWS ka logically isolated network hota hai jisme EC2 run karta hai.

***

Q31. What is a subnet?  
Answer:  
Subnet VPC ka chota network part hota hai jo AZ specific hota hai.

***

Q32. Public vs Private Subnet?  
Answer:  
Public subnet internet access allow karta hai, private subnet direct internet access allow nahi karta.

***

Q33. What is Internet Gateway?  
Answer:  
IGW VPC ko internet se connect karta hai.

***

Q34. What is NAT Gateway?  
Answer:  
Private EC2 ko internet access dene ke liye NAT Gateway use hota hai.

***

Q35. Can EC2 access S3 without internet?  
Answer:  
Haan, VPC Endpoint ke through.

***

Q36. What is IAM Role for EC2?  
Answer:  
IAM Role EC2 ko AWS services access karne deta hai bina access key store kiye.

***

Q37. Why IAM Role is better than credentials?  
Answer:  
Because secure, temporary, aur rotation auto hota hai.

***

Q38. How EC2 accesses AWS APIs?  
Answer:  
IAM Role → temporary credentials → AWS SDK.

***

Q39. What is least privilege principle?  
Answer:  
Jitni permission zaroori ho utni hi dena.

***

Q40. Can security group block outbound traffic?  
Answer:  
Haan, outbound rules restrict kar sakte hain.

***

## ASG & ELB (41–65)

Q41. What is an Auto Scaling Group?  
Answer:  
ASG EC2 instances ko automatically scale aur replace karta hai load ke basis pe.

***

Q42. Why Auto Scaling is important?  
Answer:  
High availability, fault tolerance aur cost optimization ke liye.

***

Q43. What is desired capacity in ASG?  
Answer:  
Desired number of running EC2 instances.

***

Q44. What is scaling policy?  
Answer:  
Rules jo decide karte hain kab scale in ya scale out hoga.

***

Q45. What metrics are used in ASG?  
Answer:  
CPU utilization, network, request count.

***

Q46. What happens if an EC2 in ASG crashes?  
Answer:  
ASG automatically naya instance launch karta hai.

***

Q47. What is Load Balancer?  
Answer:  
Load Balancer traffic ko multiple EC2 instances mein distribute karta hai.

***

Q48. Types of ELB?  
Answer:  
ALB, NLB, CLB.

***

Q49. Difference between ALB and NLB?  
Answer:  
ALB Layer 7 pe kaam karta hai, NLB Layer 4 pe.

***

Q50. Why ALB is preferred?  
Answer:  
Path based routing, SSL termination, better health checks.

***

Q51. What is health check in ALB?  
Answer:  
Backend EC2 healthy hai ya nahi ye check karta hai.

***

Q52. What happens if EC2 fails health check?  
Answer:  
ALB traffic stop kar deta hai aur ASG instance replace karta hai.

***

Q53. Can ASG work without ELB?  
Answer:  
Haan, but production mein recommended nahi.

***

Q54. How ASG and ELB work together?  
Answer:  
ELB traffic bhejta hai, ASG instances manage karta hai.

***

Q55. What is launch template?  
Answer:  
EC2 configuration template jo ASG use karta hai.

***

Q56. Can ASG span multiple AZs?  
Answer:  
Haan, high availability ke liye.

***

Q57. What is rolling deployment?  
Answer:  
Gradually old instances replace karke naya code deploy karna.

***

Q58. What is blue‑green deployment?  
Answer:  
Do environments bana ke zero downtime deployment.

***

Q59. Where do you store session in ASG architecture?  
Answer:  
Redis / ElastiCache, EC2 pe nahi.

***

Q60. Why EC2 should be stateless?  
Answer:  
Taaki ASG easily scale aur replace kar sake.

***

Q61. What is target group?  
Answer:  
ALB ka backend logical group jisme EC2 registered hote hain.

***

Q62. What protocol does ALB support?  
Answer:  
HTTP, HTTPS, WebSocket.

***

Q63. What is SSL termination?  
Answer:  
SSL decrypt ALB pe hota hai backend pe nahi.

***

Q64. Can one ALB handle multiple apps?  
Answer:  
Haan, path / host based routing se.

***

Q65. What if whole AZ goes down?  
Answer:  
ALB traffic dusri AZ ke EC2 pe redirect kar deta hai.

***

## COST, MONITORING & SRE (66–100)

Q66. What is CloudWatch?  
Answer:  
CloudWatch EC2 monitoring aur logging ke liye AWS service hai.

***

Q67. Difference between basic and detailed monitoring?  
Answer:  
Basic = 5 min, Detailed = 1 min metrics.

***

Q68. What logs are important?  
Answer:  
ALB logs, application logs, system logs.

***

Q69. What is EC2 right sizing?  
Answer:  
Correct instance size choose karke cost kam karna.

***

Q70. What are pricing models for EC2?  
Answer:  
On‑Demand, Reserved, Spot.

***

Q71. What is Spot Instance?  
Answer:  
Unused EC2 capacity cheap rate pe milta hai but interrupt ho sakta hai.

***

Q72. When to use Spot?  
Answer:  
Batch jobs, background processing.

***

Q73. What is Reserved Instance?  
Answer:  
Long term commit karke discount pana.

***

Q74. How to reduce EC2 cost?  
Answer:  
Auto scaling, right sizing, spot usage.

***

Q75. What is EC2 placement group?  
Answer:  
EC2 instances ko physical level pe kaise place karna.

***

Q76. Types of placement groups?  
Answer:  
Cluster, Spread, Partition.

***

Q77. What is high availability?  
Answer:  
Failure ke baad bhi service available rehna.

***

Q78. What is fault tolerance?  
Answer:  
System ka failure absorb karna without impact.

***

Q79. What happens when CPU is 100%?  
Answer:  
Check process, scale out, optimize app.

***

Q80. What is self‑healing in EC2?  
Answer:  
ASG ka automatically failed instance replace karna.

***

Q81. How do you do zero downtime deployment?  
Answer:  
ASG rolling updates + ALB deregistration.

***

Q82. What is DR strategy for EC2?  
Answer:  
Multi‑AZ, AMI backups, snapshots.

***

Q83. What is EC2 snapshot?  
Answer:  
EBS volume ka point‑in‑time backup.

***

Q84. Snapshot vs AMI?  
Answer:  
Snapshot = disk backup, AMI = bootable template.

***

Q85. What is infrastructure as code?  
Answer:  
Infra ko code se manage karna (CloudFormation/Terraform).

***

Q86. What metrics are important for SRE?  
Answer:  
Latency, error rate, availability.

***

Q87. What is SLIs and SLOs?  
Answer:  
SLI measured metric, SLO target value.

***

Q88. What happens if disk gets full?  
Answer:  
EBS extend karo ya cleanup.

***

Q89. Can EC2 be serverless?  
Answer:  
Nahi, EC2 server‑based hai.

***

Q90. EC2 vs ECS vs EKS?  
Answer:  
EC2 = VM, ECS = container managed, EKS = Kubernetes.

***

Q91. How do you backup EC2?  
Answer:  
AMI aur EBS snapshots.

***

Q92. What is graceful shutdown?  
Answer:  
Traffic stop hone ke baad instance terminate.

***

Q93. How do you migrate EC2 to another region?  
Answer:  
AMI copy + launch.

***

Q94. Can EC2 access RDS in private subnet?  
Answer:  
Haan, same VPC routing ke through.

***

Q95. What is horizontal scaling?  
Answer:  
More instances add karna.

***

Q96. What is vertical scaling?  
Answer:  
Instance size increase karna.

***

Q97. Which is better horizontal or vertical?  
Answer:  
Production mein horizontal best hota hai.

***

Q98. What is immutable infrastructure?  
Answer:  
Servers ko update nahi, replace karna.

***

Q99. How do you handle traffic spike?  
Answer:  
ALB + ASG + scaling policy.

***

Q100. Explain EC2 production architecture in short.  
Answer:  
Users → ALB → ASG → Stateless EC2 → DB, multi‑AZ, monitored, secure aur auto‑scalable.

