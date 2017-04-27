![](https://github.com/fjemal/nti-320/blob/master/Screenshot%20(105).png)

define command{
command_name	test_nrpe
command_line	$USER1$/check_nrpe -H $HOSTADDRESS$
}
define _service{
host_name	ldap-server
service_description NRPE
check_command test_nrpe
}
define servicedependency{
host_name 	ldap-server
service_description	NRPE
dependent_host_name     ldap-server
dependent_service_description	Network,Disks,Users,Load,Mem,Ldap_auth
notification_failure_criteria	c,u
execution_failure_criteria	n
}
define command{
command_name	test_nrpe
command_line	$USER1$/check_nrpe -H $HOSTADDRESS$
}
define _service{
host_name	django-server
service_description NRPE
check_command test_nrpe
}
define servicedependency{
host_name 	django
service_description	NRPE
dependent_host_name    django-server
dependent_service_description	Network,Disks,Users,Load,Mem,http
notification_failure_criteria	c,u
execution_failure_criteria	n
}
define command{
command_name	test_nrpe
command_line	$USER1$/check_nrpe -H $HOSTADDRESS$
}
define _service{
host_name	postgres-server
service_description NRPE
check_command test_nrpe
}
define servicedependency{
host_name 	poargres-server
service_description	NRPE
dependent_host_name     postgres-server
dependent_service_description	Network,Disks,Users,Load,Mem,pgsql,mysql
notification_failure_criteria	c,u
execution_failure_criteria	n