
## 🔵 BASIC LEVEL (1–15)

***

 **Q1. (Definition + Purpose)**

Amazon CloudWatch is AWS’s native monitoring and observability service. What problem does CloudWatch solve?

**Answer (Hinglish):**  
CloudWatch AWS resources ka **visibility layer** hai. Ye metrics, logs, events aur alarms provide karta hai jisse hum system ki **health, performance, availability** monitor kar sakein. Without CloudWatch, troubleshooting blind hoti hai.

***

 **Q2. (Component: Metrics)**

What are CloudWatch Metrics and what type of data do they represent?

**Answer:**  
Metrics **time‑series numerical data** hota hai, jaise CPUUtilization, Memory usage, RequestCount. Ye monitoring ke liye fundamental signal hote hain.

***

 **Q3. (Scenario)**

EC2 instance slow ho raha hai. Which CloudWatch metric will you check first?

**Answer:**  
CPUUtilization, NetworkIn/Out, DiskReadOps. Ye **Golden Signals** (CPU, Latency, Traffic, Errors, Saturation) ka part hain.

***

 **Q4. (Observability Term)**

Difference between monitoring and observability in context of CloudWatch?

**Answer:**  
Monitoring = known issues detect karna (alarms)  
Observability = system ke internal behavior ko signals se understand karna (metrics + logs + traces)

***

 **Q5. (Component: CloudWatch Logs)**

What are CloudWatch Logs and how are they used?

**Answer:**  
Logs **text‑based events** hote hain jaise application logs, OS logs. Ye debugging, auditing aur root cause analysis me use hote hain.

***

 **Q6. (Scenario)**

Application throws 500 errors but metrics look normal.

**Answer (Troubleshooting):**  
Metrics high‑level hote hain. Root cause ke liye **CloudWatch Logs** check karna padega (exception stack trace).

***

 **Q7. (Component: Log Group)**

What is a Log Group?

**Answer:**  
Log Group logs ka container hota hai (application/service based). Retention aur access control log group level par hota hai.

***

 **Q8. (Component: Log Stream)**

What is a Log Stream?

**Answer:**  
Log stream ek single source ka log hota hai jaise EK EC2 instance ya Lambda invocation.

***

 **Q9. (Lifecycle)**

CloudWatch Logs lifecycle explain?

**Answer:**  
Logs ingested → stored → queried → retention applied → expired/deleted.  
Retention policy cost control ke liye critical hoti hai.

***

 **Q10. (Scenario)**

CloudWatch logs cost bahut zyada aa raha hai.

**Answer:**

*   Retention policy set nahi
*   High debug logging  
    Fix: retention reduce + filter logs.

***

 **Q11. (Component: CloudWatch Alarm)**

What is a CloudWatch Alarm?

**Answer:**  
Alarm metric threshold cross hone par **state change** karta hai aur action trigger karta hai (SNS, Auto Scaling).

***

 **Q12. (Scenario)**

High CPU fix automatically chahiye.

**Answer:**  
CloudWatch Alarm + Auto Scaling policy integrate karenge.

***

 **Q13. (Observability Concept)**

What is a threshold‑based alert?

**Answer:**  
Static threshold (CPU > 80%). Simple but noisy alerts generate kar sakta hai.

***

 **Q14. (Component: Namespace)**

What is a CloudWatch Namespace?

**Answer:**  
Namespace logically metrics ko group karta hai jaise `AWS/EC2`, `AWS/ELB`. Custom apps ke liye custom namespace.

***

 **Q15. (One‑liner)**

CloudWatch summary?

**Answer:**  
**“CloudWatch gives eyes and ears to your AWS infrastructure.”**

***

## 🟠 INTERMEDIATE LEVEL (16–35)

***

 **Q16. (Component: Custom Metrics)**

What are custom metrics and when needed?

**Answer:**  
Default metrics infra focused hoti hain. Business/app metrics (queue size, latency) ke liye custom metrics send karte hain.

***

 **Q17. (Scenario)**

Memory utilization not visible in EC2.

**Answer:**  
Memory default metric nahi hoti. **CloudWatch Agent** install karna padega.

***

 **Q18. (Component: CloudWatch Agent)**

What is CloudWatch Agent?

**Answer:**  
Agent OS‑level metrics, logs push karta hai jaise memory, disk, application logs.

***

 **Q19. (Troubleshooting)**

CloudWatch Agent not sending data.

**Answer:**  
Check IAM role, config file, region mismatch, agent status.

***

 **Q20. (Component: Metric Math)**

What is Metric Math?

**Answer:**  
Metric Math metrics combine/transform karne deta hai, jaise error rate = errors / requests.

***

 **Q21. (Scenario)**

Latency percentage calculate karni hai.

**Answer:**  
Metric Math use karke P95/P99 calculate kar sakte hain.

***

 **Q22. (Component: Anomaly Detection)**

What is CloudWatch Anomaly Detection?

**Answer:**  
ML based feature jo **dynamic baseline** banata hai aur abnormal behavior detect karta hai.

***

 **Q23. (Observability)**

Why anomaly detection is better than static threshold?

**Answer:**  
Static alerts noisy hote hain. Anomaly detection seasonal traffic patterns samajhta hai.

***

 **Q24. (Component: CloudWatch Dashboards)**

What are Dashboards used for?

**Answer:**  
Single view deliver karte hain metrics, alarms, trends for ops teams.

***

 **Q25. (Scenario)**

Management wants real‑time infra view.

**Answer:**  
CloudWatch Dashboard with key SLIs.

***

 **Q26. (Component: CloudWatch Logs Insights)**

What is Logs Insights?

**Answer:**  
SQL‑like language to query logs fast, jaise error count, top IPs.

***

 **Q27. (Scenario)**

Find top 5 failing APIs.

**Answer:**  
Logs Insights query on access logs.

***

 **Q28. (Component: Contributor Insights)**

What is Contributor Insights?

**Answer:**  
High‑cardinality analysis tool jo top contributors dikhata hai (IP, user, API).

***

 **Q29. (Scenario)**

Which user causing DB spikes?

**Answer:**  
Contributor Insights enable karenge.

***

 **Q30. (Lifecycle)**

Alarm lifecycle explain?

**Answer:**  
Create → OK → ALARM → Action → Resolve → Back to OK.

***

 **Q31. (Component: CloudWatch Events / EventBridge)**

What is CloudWatch Events?

**Answer:**  
State changes ko capture karta hai (EC2 stop, ASG scale). Now evolved into EventBridge.

***

 **Q32. (Scenario)**

Trigger Lambda on instance termination.

**Answer:**  
EventBridge rule.

***

 **Q33. (Observability)**

Difference between signal & symptom?

**Answer:**  
Signal = metric/log  
Symptom = alarm/event triggered.

***

 **Q34. (Cost Control)**

How to reduce CloudWatch cost?

**Answer:**  
Lower retention, avoid high‑resolution metrics, filter logs.

***

 **Q35. (Common Mistake)**

Most common CloudWatch mistake?

**Answer:**  
**Monitoring infra but ignoring application/business metrics.**

***

## 🔴 ADVANCED / SRE LEVEL (36–50)

***

 **Q36. (Component: Synthetics)**

What is CloudWatch Synthetics?

**Answer:**  
Canaries jo **user experience simulate** karte hain (login, API call). Uptime monitoring ke liye.

***

 **Q37. (Scenario)**

Monitor login flow end‑to‑end.

**Answer:**  
CloudWatch Synthetics Canary.

***

 **Q38. (Observability Pillar)**

How CloudWatch aligns with observability pillars?

**Answer:**

*   Metrics → performance
*   Logs → context
*   Events → changes
*   Traces (X‑Ray integration) → flow

***

 **Q39. (Incident)**

Outage hua but no alarm triggered.

**Answer:**  
Wrong thresholds, missing metrics, too high evaluation period.

***

 **Q40. (SLI/SLO)**

How CloudWatch supports SRE SLIs?

**Answer:**  
Latency, error rate, availability metrics support SLI tracking.

***

 **Q41. (Scenario)**

Too many alerts (alert fatigue).

**Answer:**  
Use composite alarms, anomaly detection, severity‑based alerts.

***

 **Q42. (Component: Composite Alarm)**

What is composite alarm?

**Answer:**  
Multiple alarms combine karke ek meaningful alert.

***

 **Q43. (Multi‑Account)**

How to centralize CloudWatch?

**Answer:**  
Cross‑account dashboards + centralized logging account.

***

 **Q44. (Security)**

How CloudWatch helps in security monitoring?

**Answer:**  
Log analysis, GuardDuty integration, suspicious activity alerts.

***

 **Q45. (CloudWatch vs Prometheus)**

Difference?

**Answer:**  
CloudWatch managed & AWS native  
Prometheus flexible but self‑managed.

***

 **Q46. (Incident Response)**

CloudWatch role in RCA?

**Answer:**  
Timeline reconstruction via logs, metrics & events correlation.

***

 **Q47. (Scaling)**

Auto‑scaling driven by which CloudWatch component?

**Answer:**  
Metrics + Alarms.

***

 **Q48. (Lifecycle)**

Observability lifecycle with CloudWatch?

**Answer:**  
Instrument → Collect → Visualize → Alert → Analyze → Improve.

***

 **Q49. (Enterprise Design)**

CloudWatch in regulated environments?

**Answer:**  
Retention, encryption, audit logs, least privilege IAM.

***

 **Q50. FINAL INTERVIEW STATEMENT**

**Answer:**  
**“CloudWatch is not just a monitoring tool, it is the foundation of observability that enables SREs to predict, detect, and resolve failures proactively.”**

***

