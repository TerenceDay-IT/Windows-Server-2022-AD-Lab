# Windows-Server-2022-AD-Lab
Active Directory Domain Services implementation, OU hierarchy design, and GPO security configuration.
# Windows Server 2022 & Active Directory Lab

## Project Overview
This project demonstrates the deployment and management of a Windows Server 2022 environment. The goal was to establish a secure domain infrastructure for a mock corporate environment.

## Technical Stack
* **Server:** Windows Server 2022 (DC-01)
* **Client:** Windows 11 Pro (Client-01)
* **Directory Services:** Active Directory (AD DS)
* **Policy Management:** Group Policy (GPO)
![Login Banner Success](Login_Banner_Lab.png)
![GPO Hierarchy](Final_Login_BannerGPO.png)
## Key Implementations
### 1. Security Compliance (Login Banners)

* **Challenge:** Ensuring all users are met with a legal warning before accessing the system.
* **Solution:** Authored a GPO under `Computer Configuration > Policies > Windows Settings > Security Settings > Local Policies > Security Options` to display a custom "Authorized Access Only" message.
* **Troubleshooting:** Utilized `gpresult` and `rsop.msc` to diagnose and resolve policy propagation issues on the Win 11 client.

## Lab Topology
- **Domain:** lab.local
- **OU Structure:** Company -> Workstations, Company -> Users
