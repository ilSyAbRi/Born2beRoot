*This project has been created as part of the 42 curriculum by ilsyabri*

# Born2beRoot

## Project Description
Born2beRoot is a system administration project whose objective is to understand how a Linux operating system works at a fundamental level by installing and configuring it inside a virtual machine.

The project focuses on:
- Operating system installation
- Disk partitioning
- User and privilege management
- Security policies
- Network services and firewalls

The goal is to build a minimal, secure, and controlled system where every configuration choice is intentional and justified.

---

## OS Choice: Debian

Debian was selected as the operating system for this project.

### Pros
- High stability and reliability
- Very large documentation and community support
- Minimal default services, reducing attack surface
- Well-suited for learning Linux internals

### Cons
- Packages may not be the latest versions
- Less enterprise-focused compared to RHEL-based systems

Debian emphasizes stability and transparency over cutting-edge features, making it appropriate for a security-oriented educational project.

---

## Main Design Choices

### Disk Partitioning
The disk is manually partitioned to separate system components.

**Purpose**
- Limits damage in case of failure or compromise
- Improves system organization
- Enhances security by isolating critical directories

This design favors safety and maintainability over simplicity.

---

### Security Policies
Mandatory Access Control is implemented using AppArmor.

Additional security measures include:
- Strong password policies
- Restricted root access
- Secure SSH configuration

Security is approached as a layered system rather than a single mechanism.

---

### User Management
- A non-root user is created for daily usage
- Root login is restricted
- Sudo is used to perform administrative tasks

This follows the principle of least privilege: users receive only the permissions they need.

---

### Services
Only essential services are enabled:
- SSH for remote access
- Firewall for network control

Unnecessary services are intentionally disabled to minimize exposure.

---

## Required Comparisons

### Debian vs Rocky Linux

| Aspect | Debian | Rocky Linux |
|------|--------|-------------|
| Base | Community-driven | RHEL-compatible |
| Stability | Very high | Enterprise-grade |
| Updates | Conservative | Enterprise-controlled |
| Use case | Learning, general systems | Enterprise servers |

Debian prioritizes openness and flexibility, while Rocky Linux prioritizes enterprise consistency.

---

### AppArmor vs SELinux

| Aspect | AppArmor | SELinux |
|------|----------|---------|
| Policy model | Path-based | Label-based |
| Complexity | Simpler | More complex |
| Flexibility | Moderate | Very high |

AppArmor favors usability and readability, whereas SELinux provides deeper but more complex control.

---

### UFW vs firewalld

| Aspect | UFW | firewalld |
|------|-----|-----------|
| Interface | Simple rule-based | Zone-based |
| Target | Personal / small servers | Enterprise environments |
| Configuration | Static | Dynamic |

UFW is chosen for its clarity and simplicity, matching the project’s minimal philosophy.

---

### VirtualBox vs UTM

| Aspect | VirtualBox | UTM |
|------|------------|-----|
| Platform | Cross-platform | macOS-focused |
| Architecture | x86 virtualization | ARM & emulation |
| Usage | General-purpose VMs | Apple Silicon environments |

VirtualBox offers broad compatibility, while UTM is optimized for Apple hardware.

---

## Conclusion
Born2beRoot is an exercise in deliberate system design.
Every limitation increases control, every restriction increases clarity.

A secure system is not defined by how much it can do,
but by how well it resists what it should not do.
