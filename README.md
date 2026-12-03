# Network Security Lab

Isolated virtual network practice with OPNsense, Kali Linux and a deliberately vulnerable training VM.

## Completed work
- Configured a host-only lab network and OPNsense LAN interface.
- Configured DHCP and accessed the firewall management interface over HTTPS.
- Tested local connectivity and inspected routing on Kali.
- Investigated a failed external HTTPS connection despite a configured default route.

## Diagnostic commands
On Kali Linux, `ip -4 -br addr` lists IPv4 interface addresses and `ip -4 route` displays routing entries. Use `ping -c 3 <lab-gateway>` to test gateway reachability.

## Lessons
A default route does not guarantee Internet access. Check interface state, gateway reachability, firewall rules, NAT and upstream connectivity separately.

## Safety
Keep vulnerable VMs isolated. Network addresses and infrastructure identifiers are omitted from this public summary.
