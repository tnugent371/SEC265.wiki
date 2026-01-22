### Corrections and Notes

Lab mostly nonproblematic, even if long.  Take care to set the network devices properly.

Remember to fix the date and time of wks01 to match the rest of the AD.

If met with a Kerberos error on mgmt01, just swap to a domain account.

Active Directory Users and Computers can be installed as a part of AD Domain Services in Roles of Roles and Features.  Will need to be applied to DC.

Deliverable 5 command (With 192.168.1.x instead of the intended 10.0.5.x):
Get-DnsServerResourceRecord -zonename 1.168.192.in-addr.arpa -computername ad01-trevor -rrtype ptr



### 3 Terms

1. 

