**set up time zone commands in administrative promt**
* w32tm /config /syncfromflags:manual /manualpeerlist:pool.ntp.org
* net stop w32time
* net start w32time
* w32tm /resync
* w32tm /query /source

**Active directory/DNS**
* add server roles and features active directory and DNS to management
* create the domain on mgmt and add a new admin group user
* in the DNS create reverse lookup ranges for the IP's and forward lookup zones for the systems in your network
* adjust the log server to be a part of your domain

**setting up side car**
* create an input in Graylog for your sidecar set it default
* create a side car in Graylog and keep the token this will be useful later
* wget https://github.com/Graylog2/collector-sidecar/releases/download/1.1.0/graylog_sidecar_installer_1.1.0-1.exe -o sidecar.exe
* ./sidecar.exe /S -SERVERURL=http://log01:9000/api -APITOKEN=token from earlier
* cd 'C:\Program Files\Graylog\sidecar\'
* ./graylog-sidecar.exe -service install
* ./graylog-sidecar.exe -service start
* then manage the sidecar and add the collector 
* make this the configuration:
fields_under_root: true
fields.collector_node_id: ${sidecar.nodeName}
fields.gl2_source_collector: ${sidecar.nodeId}

output.logstash:
   hosts: ["log01:5044"]
path:
  data: C:\Program Files\Graylog\sidecar\cache\winlogbeat\data
  logs: C:\Program Files\Graylog\sidecar\logs
tags:
 - windows
winlogbeat:
  event_logs:
   - name: Security
* start up the collector