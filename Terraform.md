
# 🌐 **Terraform – 50 Interview Questions (Descriptive Hinglish Answers)**

*Beginner‑Friendly + Perfect for Wiki Documentation*

***

## ## **1. What is Terraform?**

Terraform ek Infrastructure as Code (IaC) tool hai jo aapko cloud resources ko programmatically create, update aur destroy karne deta hai. Ye declarative HCL language use karta hai—matlab aap “desired state” likhte ho aur Terraform usse achieve kar deta hai.

***

## **2. What is Infrastructure as Code (IaC)?**

IaC ka matlab hai infra ko manual clicks se nahi, balki code se manage karein. Isse automation improve hota hai, repeatability badhti hai, aur infra version-control me aa jata hai.

***

## **3. What is a Terraform Provider?**

Provider ek plugin hota hai jo Terraform ko specific cloud/service ki API se connect karta hai—jaise AWS, Azure, GCP. Har resource provider ke through manage hota hai.

***

## **4. What is a Terraform Resource?**

Resource wo actual cloud component hota hai jo create hota hai—jaise EC2 instance, VPC, S3 bucket. Har resource ka ek block HCL me likha hota hai.

***

## **5. What are Data Sources in Terraform?**

Data source read-only information fetch karte hain. Agar aapko koi existing VPC, AMI, ya security group ka ID chahiye ho—data sources perfect hote hain.

***

## **6. What is Terraform State?**

State file (`terraform.tfstate`) Terraform ka memory bank hota hai. Isme stored hota hai ki kaunse resources ban chuke hain aur unka current configuration kya hai.

***

## **7. Why do we need a State file?**

State bina Terraform ko nahi pata hota ki cloud me kya bana hua hai. State diff calculate karta hai aur drift detect karta hai.

***

## **8. What is a Remote Backend?**

Backend batata hai state kaha store hogi. Remote backend (S3, Azure Blob) state ko centralized, secure, aur team‑friendly banata hai.

***

## **9. Why should we avoid storing state in Git?**

State me secrets ho sakte hain. Git me rakhne par leak risk hota hai. Best practice: **encrypted remote backend + locking**.

***

## **10. What is a Module in Terraform?**

Module code ka reusable package hota hai. Ek module ko multiple environments ya projects me use kiya ja sakta hai.

***

## **11. What is the Terraform Registry?**

Ye public library hai jahan thousands of free modules available hain—AWS VPC module, EC2 module, etc.

***

## **12. What does `terraform init` do?**

Project initialize karta hai, backend connect karta hai, provider plugins download karta hai.

***

## **13. What does `terraform plan` do?**

Plan batata hai ki apply ke baad kya changes aayenge—safe preview mode.

***

## **14. What does `terraform apply` do?**

Plan ko actual infrastructure me execute karta hai aur resources create/update/destroy karta hai.

***

## **15. What does `terraform destroy` do?**

Terraform ke banaye sab resources ko delete kar deta hai—use carefully.

***

## **16. What is the difference between Resource and Module?**

Resource single infra component hai; module multiple resources ka reusable group hai.

***

## **17. What is a Variable in Terraform?**

Variables se values dynamic banate hain—multiple environments ke liye easy customization.

***

## **18. What are Output Variables?**

Output me important values show hoti hain—jaise EC2 ka public IP, VPC ID—useful in CI pipelines.

***

## **19. What are Local Values (locals)?**

Repeated calculations ko ek jagah store karne ke liye locals use hote hain—code clean banata hai.

***

## **20. What is `terraform fmt`?**

Ye Terraform code ko standard formatting apply karta hai.

***

## **21. What is `terraform validate`?**

Syntax aur logical structure check karta hai bina cloud connect kiye.

***

## **22. What is `terraform refresh`?**

Cloud ki latest state ko state file ke sath sync karta hai.

***

## **23. What is Lifecycle Block?**

Lifecycle me aap special rules define kar sakte ho—ignoreChanges, create\_before\_destroy, prevent\_destroy.

***

## **24. What is `ignore_changes` used for?**

Terraform ko batata hai ki kuch fields me drift ignore kare—useful when value CICD sets.

***

## **25. What is `create_before_destroy`?**

Naya resource pehle create hoga phir purana destroy—zero downtime upgrades ke liye best.

***

## **26. What is `prevent_destroy`?**

Resource accidentally delete na ho iske liye safety lock.

***

## **27. What is a Workspace?**

Workspace se same code se multiple environments manage kar sakte hain—dev/test/prod alag state files.

***

## **28. What is Graph and DAG?**

Terraform dependency graph banata hai. DAG (Directed Acyclic Graph) resource order ensure karta hai.

***

## **29. What is Drift in Terraform?**

Agar resource cloud console se manually change ho jaye, wo drift hota hai. `plan` se detect hota hai.

***

## **30. What is a Tainted Resource?**

Tainted resource apply me force recreate hota hai.

***

## **31. How to taint a resource?**

`terraform taint aws_instance.web`

***

## **32. What is Terraform Import?**

Existing cloud resource ko Terraform state me lane ka process.

***

## **33. Difference between count & for\_each?**

*   **count:** index‑based
*   **for\_each:** key‑based, more stable, readable

***

## **34. What is a Provider Block?**

Provider configuration block hota hai jisme region, credentials, profile, etc. define karte hain.

***

## **35. What is Provisioner?**

Provisioner bootstrap tasks run karta hai—like remote-exec. Recommended only as last option.

***

## **36. Why provisioners are discouraged?**

Error‑prone hote hain; ACID behavior nahi hota. Better alternative: Ansible/Chef.

***

## **37. What is Sensitive Variable?**

Sensitive values console me hide hoti hain—logs me visible nahi hota.

***

## **38. What are Terraform Functions?**

Built-in string, list, map, numeric, and encoding functions for logic.

***

## **39. What is `.terraform` folder?**

Provider plugins aur backend configs store hote hain.

***

## **40. What is `.tfvars` file?**

Variable values ke liye specialized file—per environment compatibility.

***

## **41. Why use `.auto.tfvars`?**

Auto-loaded hota hai init/plan time pe; manual specify nahi karna padta.

***

## **42. What is `terraform console`?**

Expressions test karne ke liye interactive console.

***

## **43. How can we lock provider version?**

`required_providers` me version pin kar sakte ho.

***

## **44. What is provider versioning?**

Provider versions pin karne se unexpected updates avoid hote hain.

***

## **45. What is Terraform Cloud?**

Remote state, access control, policy-as-code, and remote execution provide karta hai.

***

## **46. What is Terraform Enterprise?**

Terraform Cloud ka advanced on-prem/enterprise version with audit logs.

***

## **47. What is Policy as Code (Sentinel)?**

Infra compliance rules code form me enforce karne ki system.

***

## **48. What is Remote Exec and Local Exec?**

*   **remote-exec:** remote server me commands run
*   **local-exec:** local Jenkins/CI machine pe commands run

***

## **49. What is `terraform show`?**

Readable format me state contents show karta hai.

***

## **50. What are Terraform Best Practices?**

*   Remote backend + locking
*   Reusable modules
*   No secrets in code
*   DRY structure
*   Version pinning
*   Dev/test/prod separate
*   Reviews + CI validation

***


