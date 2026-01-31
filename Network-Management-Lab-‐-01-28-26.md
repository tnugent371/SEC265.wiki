### Corrections and notes

Lab itself mostly unproblematic.  Spent most of my time trying to fix my network to use 10.0.5.x instead of 192.168.1.x.  Ended up reverting to clean snapshots of mgmt01 and ad01 as presumeably their records were broken somewhere that I couldn't figure out.

Remember to set ipv4.dns-search property of linux based systems to name.local.

Rocky linux download tool is dnf instead of yum.  Needed packages: tcpdump (tcpdump), bind-utils (nslookup), net-snmp-utils net-snmp (snmp)

nslookup ip: reverse
nslookup name: forward

### 3 Terms

1. Simple Network Management Protocol (SNMP): An internet protocol for monitoring and managing devices and networks.  Largely used as the basis for other tools, rather than being one itself.
2. A Record: Maps an IPv4 Address to name.
3. AAAA Records: Same as A but for IPv6 Addresses instead, mapping them to a name.
