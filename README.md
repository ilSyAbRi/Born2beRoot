*This project has been created as part of the 42 curriculum by ilsyabri*

# Description
Born2beRoot is a system administration project focused on understanding the installation, configuration, and security of a Linux system inside a virtual machine.  
The goal is to build a **minimal, secure, and maintainable Linux environment**, learning core concepts of OS structure, user and privilege management, disk organization, and network services.  

This project emphasizes **manual reasoning** behind every configuration choice rather than automation, allowing learners to fully understand the system.

---

# Instructions

Clone the repository:  
```bash
git clone <repository_url>
```

Then navigate to the project folder:  
```bash
cd Born2beRoot
```

Most work is done manually inside a Debian VM; no compilation is required.  
Start your VM (VirtualBox recommended) and apply configurations as described in project steps.  
Test SSH, firewall, and security policies.

---

# Resources
**References:**  
- [Debian Documentation](https://www.debian.org/doc/)  
- [Rocky Linux Documentation](https://rockylinux.org/docs/)  
- [AppArmor](https://wiki.ubuntu.com/AppArmor)  
- [SELinux](https://selinuxproject.org/page/Main_Page)  
- [UFW](https://help.ubuntu.com/community/UFW)  

**AI Usage:**  
- Drafting README content  
- Explaining concepts (partitions, security policies, comparisons)  
No AI was used for system configuration.

---

# Project Description

## Operating System Choice: Debian
Debian GNU/Linux was selected due to stability, minimal default services, and educational value.

**Pros:**  
- Stable and reliable  
- Large community and documentation  
- Minimal default services  

**Cons:**  
- Older software packages  
- Requires manual configuration  

## Main Design Choices

### Disk Partitioning
A partition is a **logical subdivision of a physical disk**, defining a bounded segment of storage.  
It allows structured separation of system areas without inherently defining usage or filesystem.

### Security Policies
- Mandatory Access Control: AppArmor  
- Strong password policy  
- Restricted root access  
- Hardened SSH

### User Management
- Non-root user for daily tasks  
- Admin tasks via `sudo`  
- Principle of least privilege applied

### Services
- Only essential services enabled (SSH, firewall)  
- Unnecessary services disabled

---

## Required Comparisons

### Debian vs Rocky Linux

| Aspect | Debian | Rocky Linux |
|--------|--------|-------------|
| Base | Community-driven | RHEL-compatible |
| Stability | Very high | Enterprise-grade |
| Updates | Conservative | Enterprise-controlled |
| Use case | Learning | Enterprise servers |

### AppArmor vs SELinux

| Aspect | AppArmor | SELinux |
|--------|----------|---------|
| Control type | Path-based | Label-based |
| Complexity | Simple | Complex |
| Flexibility | Moderate | Fine-grained |

### UFW vs firewalld

| Aspect | UFW | firewalld |
|--------|-----|-----------|
| Interface | Simple | Zone-based |
| Use case | Small servers | Enterprise |
| Learning curve | Easy | Steep |

### VirtualBox vs UTM

| Aspect | VirtualBox | UTM |
|--------|------------|-----|
| Platform | Cross-platform | macOS-focused |
| Architecture | x86 | ARM & emulation |
| Use case | General-purpose | Apple Silicon |

---

# Final Reflection
Born2beRoot demonstrates **intentional system design**:  
- Every boundary or restriction is deliberate  
- Security arises from **justified complexity**, not sheer power
