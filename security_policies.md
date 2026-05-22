# Security Groups

## 1. Security Group Rule Behavior

Security groups do not support deny rules. They only support allow rules.

This means you explicitly allow the traffic you want, and everything else is automatically blocked. Security groups act like virtual firewalls that filter traffic going in and out of EC2 instances.

---

## 2. Default Inbound and Outbound Traffic Behavior

By default, all inbound traffic is blocked unless an allow rule is created.

By default, all outbound traffic is allowed if outbound rules are left unrestricted.

This setup helps protect EC2 instances by preventing unwanted incoming connections while still allowing the instance to communicate outward when needed.

---

## 3. How Security Groups Are Applied

Security groups are applied externally to EC2 instances. The instances themselves are not internally aware of the security groups.

A single security group can also be reused across multiple EC2 instances, which makes it easier to manage consistent firewall rules across systems.

---

# Core Port Mapping Table

| Port | Protocol | Purpose |
|------|------|------|
| 22 | SSH | Secure remote command line access to Linux servers |
| 21 | FTP | File Transfer Protocol used for transferring files |
| 80 | HTTP | Standard web traffic for websites |
| 443 | HTTPS | Secure encrypted web traffic |
| 3389 | RDP | Remote Desktop Protocol used for Windows remote access |