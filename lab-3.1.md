* do: sudo nano etc/rsyslog.conf
* inside the file comment outline: 
> $ActionFileDefaultTemplate RSYSLOG_TraditionalFileFormat
* after restart rsyslog
* then: logger -t test whattimeisit
* next: sudo cat /var/log/syslog | grep whattimeisit
