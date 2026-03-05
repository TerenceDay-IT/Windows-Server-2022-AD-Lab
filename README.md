Windows Server 2022: Active Directory & Enterprise Lab
An end-to-end deployment of a Windows Server 2022 environment, focusing on Identity and Access Management (IAM), Group Policy Objects (GPOs), and Network Resource Automation.

🎯 Project Objective
The goal of this lab was to simulate a corporate environment by building a Domain Controller, managing user lifecycles, and automating network resource allocation to ensure 100% technical compliance for a distributed workforce.

🛠️ Technical Stack
Operating Systems: Windows Server 2022 (Domain Controller), Windows 11 Pro (Workstation)

Services: Active Directory Domain Services (AD DS), DNS, DHCP, Group Policy (GPMC)

Virtualization: Oracle VirtualBox / VMware

Documentation & QA: GitHub Issues, Technical Troubleshooting Logs

🚀 Lab Milestones
1. Active Directory Infrastructure
Promoted a Windows Server 2022 instance to a Domain Controller.

Designed a functional Organizational Unit (OU) hierarchy to separate Administrative accounts from standard Employee accounts (Tony.Tester, Jane.Doe).

Configured DNS to ensure seamless communication between the DC and Client workstations.

2. Automated Resource Allocation (Drive Mapping)
Established a centralized File Services repository (CompanyData) with granular NTFS permissions.

Implemented Group Policy Preferences (GPP) to automate the mapping of a persistent Z: Drive for all users in the 'Employees' OU.

Verified successful propagation across multiple user profiles to ensure data accessibility and parity.

3. Security & Policy Enforcement
Deployed a mandatory Legal Login Banner via GPO to ensure regulatory compliance across all domain-joined machines.

Utilized gpupdate /force and gpresult for QA verification of policy application.

🔍 Quality Assurance & Troubleshooting
During the deployment, several technical hurdles were identified and resolved:

Issue: Host-to-VM keyboard hooking prevented standard screen captures.

Resolution: Utilized a delayed-trigger capture strategy to document the internal VM state.

Issue: GPO Sync Latency.

Resolution: Performed root-cause analysis on DNS resolution and forced policy updates to verify real-time replication.

📈 Skills Demonstrated
System Administration: Active Directory management and GPO orchestration.

Network Engineering: Troubleshooting Layer 3 connectivity (ICMP/Ping) and DNS resolution.

Compliance: Implementing "Least Privilege" through NTFS and Sharing permissions.

QA Documentation: Tracking bugs and resolutions within a professional version-control environment.
