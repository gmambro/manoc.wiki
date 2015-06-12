Welcome to the Manoc wiki!

Manoc is a web-based network monitoring/reporting platform designed for moderate to large networks. 

Manoc collects:
* device status and connected hosts querying network devices via SNMP
* Ethernet/IP address pairings from ARP
* DHCP leases/reservations using a lightweight agent for ISC DHCPD based servers
* Windows AD logons using an agent for syslog-ng to trap snare generated syslog messages

Data is stored using a SQL database for scalability and speed. 
It's written in Perl using Catalyst, DBIx::Class, Moose and SNMP::Info

This is Manoc 2.1, our community release.