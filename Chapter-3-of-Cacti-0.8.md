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




http://104.154.21.78/cacti