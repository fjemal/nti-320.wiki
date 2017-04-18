Welcome to the nti-320 wiki!

This is the assignment from the nagios book
Read section 1.4.2 of the Nagios book and document how you would test a nagios plugin on a remote host.
Nagios uses two program packages to test a nagios plugin on a remote host, check_icmp and check_ping to test remote host using Ping, which sends ICMP echo request packet and waits for an ICMP echo response. 

Read all of Chapter 2 and outline how you would design your object/config files for a large site.  What components will you need?
Object Configuration Files and componets
hosts.cfg: Contain definitions of computers and other network devices to be monitored
hostgroups.cfg: Named groups of hosts
services.cfg: Important daemons providing specific network services
contacts.cfg:  List of users that need to be informated about events on the monitored hosts and devices.
contactgroups.cfg: Logical groupling of users (mini mailing lists)
timeperiods.cfg: Day and/or time ranges within a week, used to specify when checks are to be performed, notifications are to be sent, and the like
commands.cfg: Commands to be run for all purposes (host/service checking, notifications, event handling, and so on). Nagios provides two files containing many predefined commands: checkcommands.cfg and misccommands.cfg.

design
# /etc/nagios/mysite/hosts.cfg
define host{
 host_name		  linux01
 hostgroups		  linux-servers
 alias			  Linux File Server 
 address		  <ip address>
 check_command		  check-host-alive
 max_check_attempts	  3
 check_period		  localadmins
 notification_interval	  120 
 notification_period      24x7
 notification_options     d,u,r,f,s
 parents                  router  

define hostgroup{
 hostgroup_name	  linux-servers
 alias            Linxu Servers 
 hostgroup_members hostgroup1, hostgroup2	
}

define service{
 host_name		  linux01
 service_description		  ping
 check_command             check_ping!100.0,20%!500.0,60% 
 }

 
