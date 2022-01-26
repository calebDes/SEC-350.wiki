* go to  /etc/rsyslog.conf
* uncomment rules: "$ModLoad imudp", "UDPSeverRun 514", "ModLoad imtcp", "InputTCPServerRun 514"
* create file: /etc/rsyslog.d/sec350.conf and in this file put user.notice $172.16.50.5
useful information on the last input: 
_the line in sec350.conf means:
user=syslog facility
notice=syslog priority
@=UDP, @@ means TCP, so we are only going to send UDP
172.16.50.5=Remote Syslog Server_
