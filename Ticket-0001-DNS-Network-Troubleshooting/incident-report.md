Ticket 0001: Network Connectivity and DNS Troubleshooting

1. Project Overview

- Category: IT Support / Service Desk
- Environment: SysDesk simulated workstation
- Issue: Network connectivity and DNS resolution problems
- Ticket ID: 0001

2. Incident Description

A simulated user reported that websites were not loading and email was not connecting. The workstation displayed network connectivity issues, including an Unidentified Network / No Internet Access status.

3. Initial Investigation

I inspected the workstation's network configuration using:

ipconfig /all

Initial findings:

- IPv4 address: "169.254.x.x" (APIPA)
- DHCP: Enabled
- Autoconfiguration: Enabled
- DNS suffix: "northline.corp"

The APIPA address indicated that the workstation did not have a usable DHCP-assigned IPv4 address at the time of inspection.

4. Troubleshooting Performed

I refreshed the DHCP configuration using these commands:

ipconfig /release
ipconfig /renew

5. Updated Network Configuration

After renewing the configuration, I inspected the network settings again.

Updated values:

- IPv4 address: "10.20.14.88"
- Subnet mask: "255.255.255.0"
- Default gateway: "10.20.14.1"
- Preferred DNS: "10.20.14.10"
- Alternate DNS: "10.20.14.11"

The workstation received an updated IPv4 configuration.

6. DNS and VPN Verification

DNS lookup

I used:

nslookup google.com

The configured DNS server responded with the address "10.20.14.10". The lookup returned "10.24.14.50" for "google.com".

This confirmed that the DNS server responded to the query. The returned private IP address does not independently confirm public website connectivity.

VPN status

I inspected the VPN status in the SysDesk simulation. The interface displayed the VPN as Protected.

This was a status inspection, not an independent test of application connectivity.

7. Resolution and Ticket Closure

Corrective action: Refreshed the DHCP configuration using "ipconfig /release" and "ipconfig /renew".

Verification performed:

- Inspected the updated IPv4 configuration.
- Checked DNS server responsiveness using "nslookup".
- Inspected VPN status in the simulation.

Final ticket status: Resolved
Resolution code: Solved (Permanently)

The DHCP configuration was successfully refreshed, and the DNS server responded to the lookup. The ticket was closed as resolved within the simulation.

8. Technical Skills Demonstrated

- Windows command-line troubleshooting
- IPv4 configuration analysis
- DHCP release and renewal
- DNS lookup using "nslookup"
- VPN status inspection
- Service Desk incident documentation

9. Key Learning Outcomes

- Identified an APIPA address during initial network investigation.
- Learned how to refresh DHCP configuration.
- Compared initial and updated IPv4 settings.
- Interpreted DNS lookup results.
- Practised documenting troubleshooting steps and ticket closure.

10. Evidence

Supporting screenshots are stored in the "screenshots" folder.

Screenshot| Description
01| Initial network configuration
02a| DHCP release command
02b| DHCP renewal command
03| Updated network configuration
04| DNS lookup in SysDesk
05| VPN status
06| Ticket resolution screen
