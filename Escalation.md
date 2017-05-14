    
![Escalation](https://github.com/fjemal/nti-320/blob/master/Screenshot%20(105).png)


****Network Escalation****
    ****Client Servers****

    Impact: users have problem accessing the servers, getting error message
    Priority: High
    SOC/NOC reproduces the issue (10 minutes) -> SE team: Infrastructure (10 - 20 minutes) -> SE team engages programmers, 

    and SOC/NOC calls/sends a text to get relevant teams on a conference call

   ** Centos Servers:**

    Impact:no connection,servers go down 
    Priority:High
    SOC/NOC reproduces the issue (10 minutes) -> SE team: Infrastructure (10 - 20 minutes) -> SE team engages programmers, 

    and SOC/NOC calls/sends a text to get relevant teams on a conference call

   ** Django Server:**

    Impact:HTTP,  apache go down, no connection
    Priority:High
    SOC/NOC reproduces the issue (10 minutes) -> SE team: Infrastructure (10 - 20 minutes) ->
    SE team engages programmers, and SOC/NOC calls/sends a text to get relevant teams on a conference call

**    Postgres Server:**

    Impact: Users and/or employees cannot access data on company websites 
    Priority: High
    SOC/NOC reproduces the issue (10 minutes) -> SE team: DBA's (10 - 20 minutes) -> 
    SE team engages programmers, and SOC/NOC calls/sends a text to get relevant teams on a conference call

   ** NFS SERVER**

    Impact: Network Attached Storage can't be accessed, bringing potential issues to both employees and customers
    Priority: High
    SOC/NOC reproduces the issue (10 minutes) -> SE team: Infrastructure, Network Engineering (10 - 20 minutes) -> 
    SE team engages vendors and SOC/NOC calls/sends a text to get relevant teams on a conference call

    **LDAP SERVER**

    Impact: Users cannot log into computers or company hosted websites
    Priority: High
    SOC/NOC reproduces the issue (10 minutes) -> SE team: mail and messaging (10 - 20 minutes) -> 
    SE team engages vendor and SOC/NOC gets other relevant teams out of bed to join a conference call

 **   Rsyslog **

    Impact:users get error message
    Priority:Medium
    SOC/NOC reproduces the issue (10 minutes) -> SE team: mail and messaging (10 - 20 minutes) -> 
    SE team engages vendor and SOC/NOC gets other relevant teams out of bed to join a conference call

