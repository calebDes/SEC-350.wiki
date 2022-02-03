* change vyos password: set system login user [username] authentication plaintext-password [password]
* How to turn on ssh and secure it with rsa: I used this website to help during the lab: https://linuxize.com/post/how-to-set-up-ssh-keys-on-ubuntu-20-04/
* how to log authpriv messages: go into /etc/rsyslog.d/sec350.conf, add line: authpriv.* @172.16.50.5
* use ssh through rw01 to copy and paste the rsyslog config file
* difficulties make sure 514 udp is allowed:
[root@log01-caleb log]# firewall-cmd --add-port 514/udp --permanent
success
[root@log01-caleb log]# firewall-cmd --reload
success
[root@log01-caleb log]# firewall-cmd --list-all

