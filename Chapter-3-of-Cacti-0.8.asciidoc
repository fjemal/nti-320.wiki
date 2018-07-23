1) What is SNMP? How is it used by Cacti?

SNMP (Simple Network Management Protocol).SNMP, or Simple Network Management Protocol,
 is widely used to communicate with and monitor network devices via IP Addresses
and used to gather data on what is going on within a device, such as load, hard disk states, bandwidth and so on.
The SNMP used by cacti, after the device installed and enabled the SNMP, cacti collects SNMP feeds from those devices
2. What Command would you use to see all SNMP oids server?

The command to use to see all SNMP oids on the server is snmpwalk. OIDs 

snmpwalk -c public <server.ip.address> -v2c | grep oid

for more information about snmpwalk visit the following website:
https://nsrc.org/workshops/ws-files/2011/sanog17/exercises/exercises-snmp-v1-v2c.html

3) Make graphs for an additional machine on your network after you install, enable and start SNMP on that machine.  Document your steps bellow.
To install SNMP tools, run the following command.

sudo yum -y install net-snmp net-snmp-utils
systemctl enable snmpd && systemctl start snmpd

  chkconfig snmpd on

   Copy snmp file and create a new one.
   mv /etc/snmp/snmpd.conf /etc/snmp/snmpd.conf.orig
   touch /etc/snmp/snmpd.conf
   Then edit an SNMP config to look like the following.

   vim /etc/snmp/snmpd.conf

   # A user 'myUser' is being defined with the community string 'myCommunity' and source network 10.138.0.0/24

   com2sec myUser 10.138.0.0/24 myCommunity

   # myUser is added into the group 'myGroup' and the permission of the group is defined

   group    myGroup    v1         myUser
   group    myGroup    v2c        myUser
   view all included .1
   access myGroup    ""    any    noauth     exact    all    all    none

#This is the output after I tested the SNPM

[root@cacti fadliebdra2012]# snmpwalk -c myCommunity 10.138.0.2 -v2c
SNMPv2-MIB::sysDescr.0 = STRING: Linux cacti 3.10.0-862.6.3.el7.x86_64 #1 SMP Tue Jun 26 16:32:21 UTC 2018 x86_64
SNMPv2-MIB::sysObjectID.0 = OID: NET-SNMP-MIB::netSnmpAgentOIDs.10
DISMAN-EVENT-MIB::sysUpTimeInstance = Timeticks: (162886) 0:27:08.86
SNMPv2-MIB::sysContact.0 = STRING: root@localhost
SNMPv2-MIB::sysName.0 = STRING: cacti
SNMPv2-MIB::sysLocation.0 = STRING: Unknown
SNMPv2-MIB::sysORLastChange.0 = Timeticks: (3) 0:00:00.03
SNMPv2-MIB::sysORID.1 = OID: SNMP-MPD-MIB::snmpMPDCompliance
SNMPv2-MIB::sysORID.2 = OID: SNMP-USER-BASED-SM-MIB::usmMIBCompliance
SNMPv2-MIB::sysORID.3 = OID: SNMP-FRAMEWORK-MIB::snmpFrameworkMIBCompliance
SNMPv2-MIB::sysORID.4 = OID: SNMPv2-MIB::snmpMIB
SNMPv2-MIB::sysORID.5 = OID: TCP-MIB::tcpMIB
SNMPv2-MIB::sysORID.6 = OID: IP-MIB::ip
SNMPv2-MIB::sysORID.7 = OID: UDP-MIB::udpMIB
SNMPv2-MIB::sysORID.8 = OID: SNMP-VIEW-BASED-ACM-MIB::vacmBasicGroup
SNMPv2-MIB::sysORID.9 = OID: SNMP-NOTIFICATION-MIB::snmpNotifyFullCompliance
SNMPv2-MIB::sysORID.10 = OID: NOTIFICATION-LOG-MIB::notificationLogMIB
SNMPv2-MIB::sysORDescr.1 = STRING: The MIB for Message Processing and Dispatching.
SNMPv2-MIB::sysORDescr.2 = STRING: The management information definitions for the SNMP User-based Security Model.
SNMPv2-MIB::sysORDescr.3 = STRING: The SNMP Management Architecture MIB.
SNMPv2-MIB::sysORDescr.4 = STRING: The MIB module for SNMPv2 entities
SNMPv2-MIB::sysORDescr.5 = STRING: The MIB module for managing TCP implementations
SNMPv2-MIB::sysORDescr.6 = STRING: The MIB module for managing IP and ICMP implementations
SNMPv2-MIB::sysORDescr.7 = STRING: The MIB module for managing UDP implementations
SNMPv2-MIB::sysORDescr.8 = STRING: View-based Access Control Model for SNMP.
SNMPv2-MIB::sysORDescr.9 = STRING: The MIB modules for managing SNMP Notification, plus filtering.
SNMPv2-MIB::sysORDescr.10 = STRING: The MIB module for logging SNMP Notifications.
SNMPv2-MIB::sysORUpTime.1 = Timeticks: (3) 0:00:00.03
SNMPv2-MIB::sysORUpTime.2 = Timeticks: (3) 0:00:00.03
SNMPv2-MIB::sysORUpTime.3 = Timeticks: (3) 0:00:00.03
SNMPv2-MIB::sysORUpTime.4 = Timeticks: (3) 0:00:00.03
SNMPv2-MIB::sysORUpTime.5 = Timeticks: (3) 0:00:00.03
