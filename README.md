<h1>Linux Server Automation & Active Directory Integration Lab</h1>

<h2>Description</h2>
This project documents the deployment and automation of a Rocky Linux 9 server integrated into an existing Windows Server 2022 Active Directory environment. 
<br>
<br>
The objective was to configure dual-homed networking, join a RHEL-based server to a Windows domain for centralized identity management, and use Ansible to automate system patching, backups, and containerized infrastructure monitoring.
<br>
This lab demonstrates cross-platform system administration skills including Linux server provisioning, SSSD/PAM authentication, Infrastructure as Code (IaC) with Ansible, and Docker container management.
<br>
<br>


<h2>Utilities Used</h2>

- <b>VirtualBox</b> 
- <b>Ansible (`ansible-core`)</b>
- <b>Active Directory / SSSD / Realmd</b>
- <b>Docker Engine</b>
- <b>Netdata</b>
- <b>Cron</b>
- <b>OpenSSH</b>

<h2>Environments Used </h2>

- <b>Rocky Linux 9</b>
- <b>Windows Server 2022 (Domain Controllers)</b>
- <b>Windows 11 (Domain-Joined Client)</b>
- <b>Dual Network Adapters (NAT for internet updates / Internal Network for isolated lab traffic)</b>
- <b>Static IPv4 configuration (192.168.10.50)</b>

<h2>Walk-through:</h2>
<br>
<p align="center">
1. VM Provisioning & Dual-Homed Networking:** Deployed a Rocky Linux 9 Minimal VM in VirtualBox configured with two network adapters: a NAT adapter for external package repositories and an Internal Network adapter (`192.168.10.50`) pointed to internal DNS servers. <br />
 <br>
<img src="" height="80%" width="80%" alt="Launch VMs"/>
<br />
<br />
2. Route Metric & DNS Optimization:** Configured `NetworkManager` route metrics and disabled default gateways on the internal adapter to prevent asymmetric routing while resolving internal `corp.lab` domain records. <br />
 <br>
<img src="" height="80%" width="80%" alt="Launch VMs"/>
<br />
<br />
3. Active Directory Domain Integration (Ansible Project 1):** Built and executed an Ansible playbook to install `realmd`, `sssd`, `adcli`, and `oddjob-mkhomedir`, joining the Linux host to the `corp.lab` domain. <br />
 <br>
<img src="" height="80%" width="80%" alt="Launch VMs"/>
<br />
<br />
4. Centralized SSH Authentication:** Configured `sssd.conf` (`use_fully_qualified_names = False`) and `authselect` to allow Active Directory users (`jdoe`) to authenticate via SSH with automatic home directory creation. <br />
 <br>
<img src="" height="80%" width="80%" alt="Launch VMs"/>
<br />
<br />
5. Automated Patching & Backups (Ansible Project 2):** Created an Ansible maintenance playbook to run `dnf` system upgrades, compress `/etc` configuration backups into `/var/backups/lab_system_config/`, and schedule weekly execution via a root `cron` job. <br />
 <br>
<img src="" height="80%" width="80%" alt="Server Network"/>
<br />
<br />
6. Containerized Monitoring Dashboard (Ansible Project 3):** Automated the installation of Docker Engine via the CentOS/RHEL repository and deployed a privileged Netdata container (`port 19999`) to monitor real-time CPU, RAM, disk I/O, and dual-interface network telemetry from a domain workstation.
 <br>
<img src="https://github.com/user-attachments/assets/4af0147a-6579-4aae-8361-41b00be8e099" height="80%" width="80%" alt="Server Network"/>
<br />
<br />
