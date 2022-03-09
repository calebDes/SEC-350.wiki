**Port forwarding**
* adjust the nat rules of fw01
* allow port 22(ssh) 
* set the inbound-interface
* Then set the translation address and port

**Passwordless log in through ssh**
* create ssh keys: ssh-keygen -t rsa
* copy the public key to other system: ssh-copy-id -i id_rsa.pub name@ip
* once this is done and the user has the public key they can enter through ssh without a password
* I had no issues with the invalid host but if it happens remove the host file

**Syslog Configuration**
* go into /etc/rsyslog.d and create file sec350.conf
* in that input: auth.authpriv.* @172.16.200.10:1514;RSYSlog_SyslogProtocol123Format
