1.  What is Amazon EC2?  
    Answer:  
    Amazon EC2 (Elastic Compute Cloud) AWS ki service hai jo hume cloud mein virtual servers provide karti hai. In servers ko hum instances kehte hain, jinko hum on‑demand create, stop aur delete kar sakte hain bina physical server kharide.

***

2.  Why is EC2 called Elastic?  
    Answer:  
    Elastic isliye kaha jata hai kyunki EC2 easily scale ho jata hai. Load badhne par new instances add ho sakte hain aur load kam hone par instances remove ho sakte hain.

***

3.  What is an EC2 Instance?  
    Answer:  
    EC2 instance ek virtual machine hoti hai jisme OS, CPU, RAM, storage aur networking hota hai. Ye bilkul ek physical server jaise behave karti hai bas cloud mein hoti hai.

***

4.  What is Amazon Machine Image (AMI)?  
    Answer:  
    AMI ek template hota hai jisse EC2 instance launch hota hai. Isme OS, software, libraries aur configuration hoti hai. Same AMI se multiple identical instances bana sakte hain.

***

5.  Types of AMI?  
    Answer:  
    Amazon Linux AMI, Marketplace AMI, Custom AMI aur Community AMI. Production mein mostly Amazon Linux ya Custom AMI use hoti hai.

***

6.  What are EC2 instance types?  
    Answer:  
    Instance type batata hai ki instance mein kitna CPU, memory aur network capacity hogi. Jaise t3, m5, c5, r5, etc.

***

7.  Difference between t2 and c5 instance?  
    Answer:  
    t2/t3 general purpose hote hain low to medium workloads ke liye, jabki c5 compute optimized hote hain high CPU usage ke liye.

***

8.  What is EBS?  
    Answer:  
    EBS (Elastic Block Store) EC2 ke liye persistent storage hota hai. Instance delete ho jaye tab bhi EBS ka data safe reh sakta hai.

***

9.  Types of EBS volumes?  
    Answer:  
    gp3 (general), io2 (high IOPS), sc1 (cold), st1 (throughput). Database ke liye io2, normal workload ke liye gp3 use hota hai.

***

10. Difference between EBS and Instance Store?  
    Answer:  
    EBS persistent hota hai, instance store temporary hota hai. Instance reboot ya terminate par instance store ka data delete ho jata hai.

***

11. What is Security Group?  
    Answer:  
    Security Group ek virtual firewall hai jo EC2 instance ka inbound aur outbound traffic control karta hai. Ye stateful hota hai.

***

12. Security Group vs NACL?  
    Answer:  
    Security Group instance level par hota hai aur stateful hai, NACL subnet level par hota hai aur stateless hota hai.

***

13. What is Key Pair in EC2?  
    Answer:  
    Key pair SSH aur RDP access ke liye use hota hai. Public key AWS mein store hoti hai aur private key user ke paas rehti hai.

***

14. What happens if you lose EC2 private key?  
    Answer:  
    Normal way se login possible nahi hota. Recovery ke liye root EBS ko dusre instance pe attach karke key inject karni padti hai.

***

15. What is Elastic IP?  
    Answer:  
    Elastic IP ek static public IP hota hai jo instance restart hone par change nahi hota.

***

16. What is Auto Scaling Group (ASG)?  
    Answer:  
    ASG automatically EC2 instances ko scale karta hai load ke hisaab se. Ye instance failure par new instance bhi launch karta hai.

***

17. Why ASG is important?  
    Answer:  
    High availability, automatic scaling aur self‑healing ke liye ASG mandatory hota hai.

***

18. What is Desired, Min and Max in ASG?  
    Answer:  
    Desired batata hai currently kitne instances chahiye, Min minimum aur Max maximum limit batata hai.

***

19. What is Elastic Load Balancer (ELB)?  
    Answer:  
    ELB traffic ko multiple EC2 instances mein distribute karta hai taaki load evenly handle ho.

***

20. Types of ELB?  
    Answer:  
    ALB (Application), NLB (Network) aur CLB (Classic – old).

***

21. Difference between ALB and NLB?  
    Answer:  
    ALB Layer 7 par kaam karta hai HTTP/HTTPS ke liye, NLB Layer 4 par kaam karta hai TCP/UDP ke liye.

***

22. Why ALB is preferred for web apps?  
    Answer:  
    ALB path based routing, host based routing aur SSL termination support karta hai.

***

23. What is target group in ALB?  
    Answer:  
    Target group backend EC2 instances ka logical group hota hai jahan ALB traffic forward karta hai.

***

24. What is health check in ELB?  
    Answer:  
    Health check ensure karta hai ki sirf healthy EC2 instances ko traffic mile.

***

25. What happens if an EC2 instance becomes unhealthy?  
    Answer:  
    ALB traffic bhejna band kar deta hai aur ASG new instance launch karta hai.

***

26. Explain EC2 lifecycle.  
    Answer:  
    Pending → Running → Stopping → Stopped → Terminated.

***

27. What is IAM Role for EC2?  
    Answer:  
    IAM Role EC2 ko AWS services access karne deta hai bina access key store kiye.

***

28. Why IAM Role is better than access keys?  
    Answer:  
    Keys rotate automatically hoti hain, secure hota hai aur hardcoding ki zarurat nahi hoti.

***

29. What is placement group?  
    Answer:  
    Placement group decide karta hai EC2 instances physically kaise placed honge data center mein.

***

30. Types of placement group?  
    Answer:  
    Cluster, Spread aur Partition.

***

31. What is CloudWatch?  
    Answer:  
    CloudWatch monitoring service hai jo EC2 CPU, memory (custom), disk aur logs track karti hai.

***

32. Difference between basic and detailed monitoring?  
    Answer:  
    Basic 5 min interval hota hai, detailed 1 min interval hota hai.

***

33. What is EC2 metadata?  
    Answer:  
    EC2 metadata instance ke andar se information provide karta hai jaise instance ID, IP, role.

***

34. Metadata IP?  
    Answer:  
    169.254.169.254

***

35. What is stateless EC2 design?  
    Answer:  
    EC2 pe session ya data store nahi karna, balki external services jaise Redis, S3, RDS use karna.

***

36. Why stateless design is important?  
    Answer:  
    ASG scaling ke time data loss nahi hota aur high availability milti hai.

***

37. How do you deploy production app on EC2?  
    Answer:  
    ALB + ASG + Multi AZ + IAM Role + Monitoring ke saath.

***

38. What is Multi‑AZ deployment?  
    Answer:  
    EC2 instances multiple Availability Zones mein run hote hain taaki AZ failure ka impact na ho.

***

39. What happens if an AZ goes down?  
    Answer:  
    ALB traffic dusre AZ ke instances pe route kar deta hai.

***

40. How do you do zero downtime deployment?  
    Answer:  
    Rolling deployment, Blue‑Green deployment ya ASG based deployment ke through.

***

41. What is Blue‑Green deployment?  
    Answer:  
    Blue (old) aur Green (new) environment hota hai, traffic gradually new version pe shift hota hai.

***

42. What is rolling deployment?  
    Answer:  
    Step by step old instances replace hote hain new instances se.

***

43. What is Launch Template?  
    Answer:  
    Launch template EC2 configuration ko define karta hai jaise AMI, instance type, SG, role.

***

44. Difference between Launch Config and Launch Template?  
    Answer:  
    Launch config immutable hai, launch template versioned aur flexible hota hai.

***

45. How do you reduce EC2 cost?  
    Answer:  
    Right sizing, ASG, Reserved Instances, Spot Instances aur unused instances stop karke.

***

46. What are Spot Instances?  
    Answer:  
    Cheap instances jo excess AWS capacity pe milte hain but interrupt ho sakte hain.

***

47. When to use Spot Instances?  
    Answer:  
    Batch jobs, background workers, non‑critical workloads.

***

48. What is Reserved Instance?  
    Answer:  
    Long term commitment ke badle cheaper EC2 pricing.

***

49. Difference between stop and terminate?  
    Answer:  
    Stop mein instance wapas start ho sakta hai, terminate mein permanently delete ho jata hai.

***

50. What happens to EBS on terminate?  
    Answer:  
    Root volume default delete hota hai, additional volumes depend karte hain flag pe.

***

51. How do you secure EC2 in production?  
    Answer:  
    IAM Role, SG + NACL, no password login, patching, monitoring.

***

52. What is Bastion Host?  
    Answer:  
    Ek secure EC2 instance jisse private instances access kiye jaate hain.

***

53. How do you access private EC2?  
    Answer:  
    Using Bastion Host ya VPN.

***

54. What is VPC?  
    Answer:  
    VPC AWS ka private network hota hai jahan EC2 instances run karte hain.

***

55. Public vs Private subnet?  
    Answer:  
    Public subnet mein internet gateway hota hai, private mein direct internet access nahi hota.

***

56. What is NAT Gateway?  
    Answer:  
    Private EC2 ko outbound internet access provide karta hai.

***

57. What is an ENI?  
    Answer:  
    Elastic Network Interface EC2 ka network card hota hai.

***

58. Can EC2 have multiple ENI?  
    Answer:  
    Haan, especially advanced networking cases mein.

***

59. What is VPC Flow Log?  
    Answer:  
    Flow logs network traffic capture karte hain for monitoring and security.

***

60. How do you debug high CPU in EC2?  
    Answer:  
    CloudWatch check, process analysis, scaling, application optimization.

***

61. System status check vs Instance status check?  
    Answer:  
    System AWS side issues ke liye, Instance OS level issues ke liye.

***

62. What is EC2 hibernation?  
    Answer:  
    Instance RAM disk pe save ho jaati hai, resume fast hota hai.

***

63. Use case of hibernation?  
    Answer:  
    Long running jobs jahan startup cost zyada ho.

***

64. What is EC2 user data?  
    Answer:  
    Startup script jo instance launch ke time run hota hai.

***

65. Use case of user data?  
    Answer:  
    Application install, config automation.

***

66. What is golden AMI?  
    Answer:  
    Preconfigured, tested AMI jo production mein use hoti hai.

***

67. How do you patch EC2?  
    Answer:  
    Manual update, Automation, ya AMI refresh approach.

***

68. EC2 vs ECS?  
    Answer:  
    EC2 VM based, ECS container based orchestration.

***

69. EC2 vs EKS?  
    Answer:  
    EC2 manual, EKS Kubernetes managed.

***

70. EC2 vs Lambda?  
    Answer:  
    EC2 long running, Lambda short event based.

***

71. How do you log EC2 application logs?  
    Answer:  
    CloudWatch agent ya centralized logging.

***

72. What is ASG cooldown period?  
    Answer:  
    Time gap between scaling activities to avoid flapping.

***

73. What is target tracking scaling?  
    Answer:  
    ASG metric ko fixed value pe maintain karta hai.

***

74. What is step scaling?  
    Answer:  
    Load ke levels ke hisaab se step wise scaling.

***

75. What happens if ASG desired is 2 and instance crashes?  
    Answer:  
    ASG automatically new instance launch karega.

***

76. Can ASG scale across AZ?  
    Answer:  
    Haan, default behavior hai.

***

77. How do you handle secrets in EC2?  
    Answer:  
    AWS Secrets Manager ya SSM Parameter Store.

***

78. What is SSM Agent?  
    Answer:  
    Secure remote management ke liye EC2 agent.

***

79. How do you run commands without SSH?  
    Answer:  
    AWS SSM Run Command.

***

80. What is Immutable infrastructure?  
    Answer:  
    Patching ki jagah nayi AMI se instance replace karna.

***

81. Why immutable infra is better?  
    Answer:  
    Predictable, rollback easy, less configuration drift.

***

82. How do you rollback EC2 deployment?  
    Answer:  
    Old AMI + ASG rollback.

***

83. What is capacity planning in EC2?  
    Answer:  
    Load estimation ke basis pe instance sizing.

***

84. What is warm pool in ASG?  
    Answer:  
    Pre‑initialized instances for fast scaling.

***

85. How do you manage peak traffic events?  
    Answer:  
    ASG pre‑scaling, load testing, caching.

***

86. What happens during AZ outage?  
    Answer:  
    ASG launches instances in healthy AZ.

***

87. What is disaster recovery strategy for EC2?  
    Answer:  
    Multi‑AZ, backups, AMI replication.

***

88. How do you backup EC2?  
    Answer:  
    EBS snapshots + AMI.

***

89. What is snapshot?  
    Answer:  
    Point‑in‑time backup of EBS volume.

***

90. Snapshot vs AMI?  
    Answer:  
    Snapshot storage backup, AMI bootable image.

***

91. What is EC2 fleet?  
    Answer:  
    Multiple instance types/capacities manage karne ke liye.

***

92. What is interruption notice in spot?  
    Answer:  
    2 minute warning before spot termination.

***

93. How do you handle spot interruption?  
    Answer:  
    Graceful shutdown + ASG replacement.

***

94. How do you secure SSH access?  
    Answer:  
    Restricted IPs, Bastion, key rotation.

***

95. EC2 public IP change kab hota hai?  
    Answer:  
    Stop/start par change hota hai.

***

96. Private IP change hota hai?  
    Answer:  
    Nahi, normally same rehta hai.

***

97. What is host‑based routing?  
    Answer:  
    Hostname ke basis pe ALB routing karta hai.

***

98. What is path‑based routing?  
    Answer:  
    URL path ke basis pe requests route hoti hain.

***

99. How do you explain EC2 architecture in interview?  
    Answer:  
    ALB + ASG + EC2 + Multi‑AZ + Security + Monitoring.

***

100.    One‑line EC2 production summary?  
        Answer:  
        Users hit ALB which distributes traffic to auto‑scaled EC2 instances running across multiple AZs for high availability and fault tolerance.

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

