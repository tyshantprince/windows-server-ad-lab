01 — Windows Server Installation
Objective
Deploy Windows Server 2025 in a virtualized environment as the foundation for an enterprise Active Directory home lab.
Environment
Component	Configuration
Host OS	Windows 11 Home
Host processor	AMD
Host memory	16 GB
Available storage before setup	209 GB
Hypervisor	Oracle VirtualBox
Guest OS	Windows Server 2025 Evaluation
VM name	dctest
Server hostname	DC01
VM memory	4 GB
Virtual CPUs	2
Virtual disk	70 GB, dynamically allocated
VM resource allocations and hostname reflect the lab configuration used in the walkthrough; verify them against the running VM before publishing.
Implementation
1. Prepare the host
- Verified that hardware virtualization was enabled in Windows Task Manager.
- Installed Oracle VirtualBox.
- Downloaded Windows Server 2025 evaluation installation media from Microsoft.
2. Provision the virtual machine
Created a Windows Server VM using the Windows Server 2019 (64-bit) VirtualBox profile because the installed version did not list Windows Server 2025. The profile determines virtual hardware defaults, not the operating system installed from the ISO.

The lab configuration uses 4 GB of RAM, two virtual CPUs, a dynamically allocated virtual disk, and an initial NAT network adapter.
3. Install Windows Server
- Attached the Windows Server 2025 ISO as virtual optical media.
- Booted the VM from the installation media.
- Installed Windows Server with the graphical Desktop Experience environment.
- Configured the local Administrator account and accessed the server desktop.
4. Configure the server identity
The intended hostname is DC01, following a naming convention for domain controllers. The VirtualBox display name remains dctest.

PowerShell commands for renaming and verifying the server:
Rename-Computer -NewName "DC01" -Restart
hostname
Get-ComputerInfo | Select-Object CsName, WindowsProductName, OsVersion
Run the rename command only if the hostname is not already correct.
Troubleshooting
Incident: Installation media boot failure
Symptoms:
- The virtual machine failed to boot.
- UEFI reported Failed to load Boot0001.
Investigation: Boot order, ISO attachment, and EFI configuration were considered as possible causes.

Resolution: Downloaded a fresh Windows Server ISO and successfully started the installation using the replacement media.

Suspected root cause: An incomplete or corrupted initial ISO download. No checksum comparison was performed, so the precise cause remains unverified.

The replacement VM was named dctest after the original VM name could not be reused. Retained VM files are a possible explanation, but this was not confirmed.
Verification
Windows Server installation completed successfully, the graphical desktop was accessible, and PowerShell was available for network administration. The VM was shut down and subsequently restarted successfully.

The following commands can provide additional reproducible verification:
hostname
Get-ComputerInfo | Select-Object CsName, WindowsProductName, OsVersion
Get-NetIPConfiguration
Skills Demonstrated
- Virtual machine provisioning and operating system deployment
- Windows Server installation and initial configuration
- Virtualization and installation media troubleshooting
- Basic PowerShell administration
- Technical incident documentation
Status
Completed: Windows Server installation and initial access.

Next: Configure dedicated virtual networking and static IPv4 addressing before promoting the server to a domain controller.
References
- Oracle VirtualBox
- Windows Server 2025 Evaluation