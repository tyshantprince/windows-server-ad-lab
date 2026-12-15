# 02 — Virtual Network Configuration

#### Objective

Configure a dedicated virtual network and static IPv4 addressing to support a Windows Server domain controller and future domain-joined workstations.
Initial Network Configuration
The server initially used VirtualBox's standard NAT mode. The following IPv4 settings were observed using Get-NetIPConfiguration:
Property	Observed value
Interface alias	Ethernet
Interface index	6
Virtual adapter	Intel(R) PRO/1000 MT Desktop Adapter
IPv4 address	10.0.2.15
IPv4 default gateway	10.0.2.2
Standard NAT provides outbound connectivity but does not provide direct communication between independently NAT-connected VMs by default. A shared NAT Network was selected to support communication between lab machines while retaining outbound internet access.
Network Design
Component	Configuration
Network name	CorpNetwork
VirtualBox network mode	NAT Network
IPv4 subnet	192.168.50.0/24
Subnet mask	255.255.255.0
Default gateway	192.168.50.1
VirtualBox DHCP	Disabled
Server static IP	192.168.50.10
Temporary preferred DNS	1.1.1.1
Temporary alternate DNS	8.8.8.8
Planned AD domain	corp.local
These settings reflect the lab walkthrough and reported successful configuration; exact post-change command output was not retained.
```mermaid
flowchart TD
    A[Internet] --> B[Windows 11 Home Host]
    B --> C[VirtualBox NAT Network: CorpNetwork]
    C --> D[DC01: Windows Server 2025]
    D --- E[192.168.50.10/24]
    C -.-> F[WS01: Future Windows Client]
    F -.- G[192.168.50.20/24 - Planned]
```
Implementation
1. Create the NAT Network
1. Shut down the server gracefully using Stop-Computer.
2. Open VirtualBox Network Manager and select NAT Networks.
3. Create CorpNetwork with the IPv4 prefix 192.168.50.0/24.
4. Disable VirtualBox DHCP to allow manual addressing and future Windows DHCP exercises.
5. Attach the server's first network adapter to CorpNetwork using NAT Network mode.
6. Start the virtual machine.
2. Configure static IPv4 addressing
Open Network Connections using ncpa.cpl, select Ethernet properties, and open Internet Protocol Version 4 (TCP/IPv4) properties.

Assign the server IP address, subnet mask, gateway, and temporary DNS resolvers listed in the network design table.

A static address ensures that future domain clients can consistently locate the domain controller and its DNS service.
3. Inspect and verify the configuration
Get-NetIPConfiguration
Get-NetIPAddress -AddressFamily IPv4
Get-DnsClientServerAddress -AddressFamily IPv4
Test gateway connectivity, external connectivity, and DNS resolution:
ping 192.168.50.1
ping 8.8.8.8
nslookup microsoft.com
An additional TCP connectivity test can help when ICMP traffic is blocked:
Test-NetConnection microsoft.com -Port 443
Verification Results
Check	Expected result
IPv4 configuration	Server uses 192.168.50.10/24
Default route	Gateway is 192.168.50.1
Gateway connectivity	Gateway reachable, subject to ICMP support
External connectivity	External destination reachable
DNS resolution	Public hostname resolves successfully
The configuration and connectivity checks were reported successful during the lab. Individual command outputs were not captured, and workstation-to-server communication has not yet been tested.
Troubleshooting Considerations
- An address in 169.254.0.0/16 can indicate that DHCP is unavailable and static addressing has not yet been configured.
- Confirm the VM is attached to the correct NAT Network if connectivity fails.
- Verify subnet mask, default gateway, and DNS settings separately to isolate network problems.
- A failed ping does not necessarily indicate a failed network connection; ICMP may be filtered.
Planned Active Directory DNS Configuration
The public DNS resolvers are temporary. After AD DS and DNS are configured, the domain controller will use its own DNS service, and domain clients will use 192.168.50.10 for DNS. External DNS resolution can be handled through DNS forwarding or root hints rather than configuring public resolvers directly on domain clients.

The future workstation and Windows DHCP service are planned, not deployed. Any future DHCP scope must exclude or reserve statically assigned infrastructure addresses.
Skills Demonstrated
- Virtual network configuration and NAT
- Static IPv4 addressing and subnetting
- Default gateway and DNS configuration
- Network diagnostics using PowerShell and Windows utilities
- Infrastructure design and documentation
Status
Completed: Virtual networking, static IP configuration, and reported connectivity verification.

Next: Complete AD DS installation, promote the server to a domain controller, and configure domain DNS.
References
- VirtualBox documentation
- Microsoft PowerShell documentation