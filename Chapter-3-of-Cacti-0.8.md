1.SNMP (Simple Network Management Protocol).SNMP, or Simple Network Management Protocol,
 is widely used to communicate with and monitor network devices via IP Addresses
and used to gather data on what is going on within a device,such us load, hard disk states, bandwidth and so on.
The SNMP used by cacti, after the device installed and enabled the SNMP, cacti collects SNMP feeds from those devices

2.The command to use to see all SNMP oids is snmpwalk

yum -y install net-snmp net-snmp-utils

systemctl enable snmpd
systemctl start snmpd
chkconfig snmpd on

http://104.154.21.78/cacti