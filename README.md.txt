# 🛡️ DNS Filtering with AWS Route 53 Resolver DNS Firewall

This project demonstrates how to create DNS Firewall rules in AWS Route 53 Resolver to block domains associated with malware, phishing, or botnet campaigns.

---

## 🎯 Objective
To prevent users and applications in a VPC from resolving known malicious domains, improving DNS-level network security.

---

## 🧰 Tools & Services Used
- **AWS EC2 (Free Tier Amazon Linux 2 Instance)**
- **AWS VPC**
- **AWS Route 53 Resolver DNS Firewall**
- **bind-utils** for DNS testing (`dig` command)

---

## ⚙️ Steps Followed
1. Created a new **VPC**.
2. Launched an **EC2 instance** (Amazon Linux 2, t2.micro, Free Tier).
3. Configured **Security Group** to allow SSH (port 22).
4. Created a **DNS Firewall rule group**.
5. Added rules to block known malicious domains.
6. Associated the rule group with the **VPC**.
7. Connected to the EC2 instance via **EC2 Instance Connect**.
8. Installed DNS utilities:
   ```bash
   sudo yum install -y bind-utils
9.tested with: 
	dig amazon.com  resloved
	dig malware.test blocked

