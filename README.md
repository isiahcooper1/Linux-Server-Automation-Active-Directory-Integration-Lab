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
1. Deployed a Rocky Linux 9 Minimal VM in VirtualBox configured with two network adapters: a NAT adapter for external package repositories and an Internal Network adapter (`192.168.10.50`) pointed to internal DNS servers. <br />
<br />
<br />
2. Configured `NetworkManager` route metrics and disabled default gateways on the internal adapter to prevent asymmetric routing while resolving internal `corp.lab` domain records. <br />
<br />
<br />
3. Built and executed an Ansible playbook to install `realmd`, `sssd`, `adcli`, and `oddjob-mkhomedir`, joining the Linux host to the `corp.lab` domain. <br />
 <br>
<img src="https://github.com/user-attachments/assets/0b9d16fc-3fd9-43e4-bef4-8c6712bbc2d6" height="80%" width="80%" alt="Launch VMs"/>
<br />
<img src="https://github.com/user-attachments/assets/fa3e7094-189f-4cba-86b5-cb4d7fd75722" height="80%" width="80%" alt="Launch VMs"/>
<br />
<img src="https://github.com/user-attachments/assets/7996cb33-4f64-4caf-bb51-6dee39f8ea91" height="80%" width="80%" alt="Launch VMs"/>
<br />
<br />
4.Configured `sssd.conf` (`use_fully_qualified_names = False`) and `authselect` to allow Active Directory users (`jdoe`) to authenticate via SSH with automatic home directory creation. <br />
<br />
<br />
5. Created an Ansible maintenance playbook to run `dnf` system upgrades, compress `/etc` configuration backups into `/var/backups/lab_system_config/`, and schedule weekly execution via a root `cron` job. <br />
 <br>
<img src="https://github.com/user-attachments/assets/16e7fc50-0a02-4c5a-8a87-1a67ac6862a6" height="80%" width="80%" alt="Launch VMs"/>
<br />
<img src="https://github.com/user-attachments/assets/933782c7-9e26-42c1-a038-efd2b2a5a585" height="80%" width="80%" alt="Launch VMs"/>
<br />
<img src="https://github.com/user-attachments/assets/c27d16ca-8091-43cc-a9c4-010422af2835" height="80%" width="80%" alt="Launch VMs"/>
<br />
<br />
6. Automated the installation of Docker Engine via the CentOS/RHEL repository and deployed a privileged Netdata container (`port 19999`) to monitor real-time CPU, RAM, disk I/O, and dual-interface network telemetry from a domain workstation.
 <br>
<img src="https://github.com/user-attachments/assets/c2d1d766-5cf4-41c1-b9b6-bbefb8a9f90a" height="80%" width="80%" alt="Server Network"/>
<br />
<img src="https://github.com/user-attachments/assets/62836058-a27a-4d04-8ee6-04ecbf5ed31c" height="80%" width="80%" alt="Server Network"/>
<br />
<img src="https://github.com/user-attachments/assets/acd470d7-c6a4-4e2a-b426-19a3959e884a" height="80%" width="80%" alt="Server Network"/>
<br />
<br />
