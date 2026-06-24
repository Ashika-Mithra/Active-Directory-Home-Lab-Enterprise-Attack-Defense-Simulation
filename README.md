# Active Directory Home Lab & Security Defense Lab

## 📖 Overview

This project demonstrates the deployment and security analysis of a Windows Active Directory environment in a virtualized lab. The objective is to gain hands-on experience with enterprise identity management, authentication mechanisms, user administration, attack simulation, and defensive monitoring.

The lab replicates a small corporate network consisting of a Domain Controller and multiple domain-joined Windows workstations. Security scenarios are performed to understand common Active Directory attack techniques and the corresponding detection and mitigation strategies used by security teams.

---

## 🎯 Objectives

- Deploy and configure Active Directory Domain Services (AD DS)
- Create and manage users, groups, and Organizational Units (OUs)
- Join Windows workstations to a domain environment
- Understand Kerberos and NTLM authentication workflows
- Simulate common Active Directory attack scenarios in a controlled environment
- Analyze Windows Security Logs and authentication events
- Implement defensive security controls and monitoring
- Develop practical SOC and Blue Team skills

---

## 🧰 Technologies Used

| Category | Technology |
|-----------|-----------|
| Virtualization | VirtualBox / VMware Workstation |
| Server OS | Windows Server 2019/2022 |
| Client OS | Windows 10 / Windows 11 |
| Directory Services | Active Directory Domain Services |
| Authentication | Kerberos, NTLM |
| DNS | Windows DNS Server |
| Monitoring | Event Viewer |
| Security Logging | Windows Security Logs |
| Optional Tools | Sysmon, Windows Admin Center |

---

## ⚙️ Implementation Steps

### Phase 1 – Environment Preparation

1. Install VirtualBox or VMware.
2. Create an isolated virtual network.
3. Deploy:
   -  Windows Server VM
   -  Windows Client VMs
4. Assign static IP addresses.

---

### Phase 2 – Active Directory Deployment

1. Install Active Directory Domain Services.
2. Promote the server to a Domain Controller.
3. Create a new domain.

Example:

```text
cyberlab.local
```

4. Configure DNS services.
5. Verify domain functionality.

---

### Phase 3 – User and Group Administration

Create:

- Organizational Units (OUs)
- Security Groups
- Domain Users

Example Structure:

```text
CyberLab
│
├── IT
├── HR
├── Finance
└── Domain Users
```

---

### Phase 4 – Domain Join Workstations

1. Configure client DNS settings.
2. Join systems to the domain.
3. Reboot clients.
4. Authenticate using domain accounts.

---

### Phase 5 – Group Policy Configuration

Configure:

- Password Policies
- Account Lockout Policies
- Login Restrictions
- Security Settings
- Audit Policies

---

### Phase 6 – Security Monitoring

Monitor:

- User logins
- Failed authentication attempts
- Account lockouts
- Privilege assignments
- Administrative activities

Using:

- Event Viewer
- Security Logs

---

## ⚔️ Active Directory Security Scenarios

The following scenarios were analyzed within the lab environment:

### Authentication Weakness Analysis

- Kerberos authentication review
- NTLM authentication behavior
- Service account security assessment

### Privilege Escalation Analysis

- Excessive permissions
- Misconfigured group memberships
- Administrative privilege review

### Account Security Review

- Weak password policy assessment
- Account lockout validation
- User access auditing

---

## 🛡️ Detection & Mitigation

### Detection Methods

- Security Event Log Monitoring
- Failed Login Tracking
- Administrative Activity Auditing
- Privileged Group Monitoring
- Authentication Event Analysis

### Mitigation Controls

- Strong password policies
- Multi-factor authentication
- Least privilege principle
- Restricted administrative access
- Regular user access reviews
- Security auditing and log retention

---

## 🧠 Security Concepts Demonstrated

- Active Directory Administration
- Domain Controller Management
- Identity and Access Management (IAM)
- Kerberos Authentication
- NTLM Authentication
- Group Policy Management
- Windows Security Logging
- Enterprise Access Control
- Security Monitoring
- Blue Team Operations

---

## 📚 Learning Outcomes

Through this project, I developed practical experience in:

- Deploying and managing Active Directory environments
- Configuring enterprise authentication services
- Administering users, groups, and policies
- Monitoring Windows security events
- Understanding identity-based attack techniques
- Implementing security controls and defensive measures
- Performing security-focused system administration

---
