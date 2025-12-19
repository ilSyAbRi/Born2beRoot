# Born2beRoot

*This project has been created as part of the 42 curriculum by ilsyabri.*

## Description

Born2beRoot is a system administration project whose goal is to set up a secure and minimal Linux server by following strict rules.  
The project focuses on understanding how an operating system works at a low level, how security mechanisms are applied, and how services are configured and controlled.

The server is installed without any graphical interface and is hardened using encrypted partitions, strict user and password policies, firewall rules, and mandatory access control.  
The objective is not only to make the system work, but to **fully understand and justify every configuration choice**.

---

## Instructions

### Operating System and Virtualization
- Operating System: **Debian (latest stable version)**
- Virtualization software: **VirtualBox**
- No graphical interface (X.org / Wayland not installed)

### Installation and Setup Overview
1. Create a virtual machine using VirtualBox.
2. Install Debian (stable) with a minimal configuration.
3. Set up encrypted partitions using LVM.
4. Configure hostname as `ilsyabri42`.
5. Create users and groups:
   - Root user
   - User `ilsyabri`
   - Groups: `user42`, `sudo`
6. Configure SSH:
   - Port: 4242
   - Root login disabled
7. Configure firewall using UFW:
   - Only port 4242 allowed
   - Firewall enabled at startup
8. Enable and use AppArmor.
9. Apply a strong password policy.
10. Configure sudo with strict rules.
11. Create and schedule the `monitoring.sh` script using `cron`.

No compilation is required.  
Execution relies on system services and scheduled tasks.

---

## Project Description and Technical Choices

### Choice of Operating System: Debian vs Rocky Linux

**Debian (chosen)**
- Pros:
  - Very stable and well-tested
  - Large community and documentation
  - Simpler for beginners in system administration
- Cons:
  - Slower update cycle
  - Less enterprise-oriented than RHEL-based systems

**Rocky Linux**
- Pros:
  - Enterprise-grade system
  - Binary compatible with Red Hat Enterprise Linux
  - Strong SELinux integration
- Cons:
  - More complex configuration
  - Steeper learning curve

**Conclusion:**  
Debian was chosen for its stability, simplicity, and suitability for learning system administration fundamentals.

---

### Security Module: AppArmor vs SELinux

**AppArmor (Debian)**
- Path-based access control
- Easier to understand and configure
- Profiles are human-readable
- Enabled by default on Debian

**SELinux (Rocky Linux)**
- Label-based access control
- More powerful and granular
- More complex to configure and maintain

**Conclusion:**  
AppArmor was chosen because it provides strong security while remaining accessible and easier to manage for this project.

---

### Firewall: UFW vs firewalld

**UFW (Debian)**
- Simple and user-friendly
- Easy rule syntax
- Ideal for small servers

**firewalld (Rocky Linux)**
- Zone-based and dynamic
- Better suited for complex enterprise networks

**Conclusion:**  
UFW was chosen for its simplicity and clarity, reducing the risk of misconfiguration.

---

### Virtualization: VirtualBox vs UTM

**VirtualBox (chosen)**
- Cross-platform
- Mature and widely used
- Rich feature set

**UTM**
- Optimized for macOS and Apple Silicon
- Lightweight
- Less common in Linux server workflows

**Conclusion:**  
VirtualBox was selected due to its stability, compatibility, and common usage in Linux administration.

---

### Main Design Choices

- **Partitioning:** Encrypted partitions using LVM to protect data and allow flexible disk management.
- **Security policies:** Strong password rules, sudo restrictions, and mandatory access control.
- **User management:** No direct root access via SSH; administrative tasks performed via sudo.
- **Services installed:** SSH, UFW, AppArmor, cron.
- **Monitoring:** A Bash script (`monitoring.sh`) displays system metrics every 10 minutes at startup.

---

## Resources

### Documentation and References
- Debian Official Documentation
- Debian Wiki
- Linux man pages (`sudo`, `ssh`, `cron`, `ufw`, `lvm`)
- AppArmor Documentation
- VirtualBox Documentation
- 42 Born2beRoot subject

### Use of AI
AI was used as a learning and assistance tool for:
- Understanding system administration concepts
- Clarifying differences between technologies (Debian vs Rocky, AppArmor vs SELinux, etc.)
- Structuring explanations and documentation

All configurations and commands were manually executed and verified. AI was not used to automatically generate or apply system configurations.

---

## Final Note

Born2beRoot is a project about responsibility.  
Every rule exists for a reason, and every choice must be explainable.

If you can remove one configuration and predict precisely what breaks —  
then you truly understand the system.
