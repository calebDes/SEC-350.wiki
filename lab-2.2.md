Graylog configuration: https://docs.graylog.org/docs/centos
* install Java: sudo yum install java-<version_number>-openjdk-headless.x86_64
* go to file: /etc/yum.repos.d/mongodb-org.repo and put this script inside it:
> [mongodb-org-4.2]
> name=MongoDB Repository
> baseurl=https://repo.mongodb.org/yum/redhat/$releasever/mongodb-org/4.2/x86_64/
> gpgcheck=1
> enabled=1
> gpgkey=https://www.mongodb.org/static/pgp/server-4.2.asc
* Install the latest release of MongoDB with: sudo yum install mongodb-org
* After implement these commands  
"sudo systemctl daemon-reload", "sudo systemctl enable mongod.service", "sudo systemctl start mongod.service", "sudo systemctl --type=service --state=active | grep mongod"
* install the Elastic GPG key with: rpm --import https://artifacts.elastic.co/GPG-KEY-elasticsearch 
* add the repository file "/etc/yum.repos.d/elasticsearch.repo" inside it put:
> [elasticsearch-7.x]
> name=Elasticsearch repository for 7.x packages
> baseurl=https://artifacts.elastic.co/packages/oss-7.x/yum
> gpgcheck=1
> gpgkey=https://artifacts.elastic.co/GPG-KEY-elasticsearch
> enabled=1
> autorefresh=1
> type=rpm-md
* followed by the installation of the latest release with: sudo yum install elasticsearch-oss
* next use this command:
> sudo tee -a /etc/elasticsearch/elasticsearch.yml > /dev/null <<EOT
> cluster.name: graylog
> action.auto_create_index: false
> EOT
* after this use these commands: "sudo systemctl daemon-reload", "sudo systemctl enable elasticsearch.service", "sudo systemctl restart elasticsearch.service", "sudo systemctl --type=service --state=active | grep elasticsearch"
* next these commands: "sudo rpm -Uvh https://packages.graylog2.org/repo/packages/graylog-4.2-repository_latest.rpm", 
"sudo yum install graylog-server graylog-enterprise-plugins graylog-integrations-plugins graylog-enterprise-integrations-plugins"
* go to:"/etc/graylog/server/server.conf" add "password_secret" and "root_password_sha2" password secret can be made by using a command in the configuration file 3 steps above the input
* root password sha can be found by command: "echo -n "Enter Password: " && head -1 </dev/stdin | tr -d '\n' | sha256sum | cut -d" " -f1"
* next these commands and it should be up: "sudo systemctl daemon-reload", "sudo systemctl enable graylog-server.service", "sudo systemctl start graylog-server.service", "sudo systemctl --type=service --state=active | grep graylog"