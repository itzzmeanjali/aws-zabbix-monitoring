# Zabbix Installation on Amazon Linux 2

## Step 1: Install Zabbix Repository
```bash
sudo rpm -Uvh https://repo.zabbix.com/zabbix/6.0/rhel/8/x86_64/zabbix-release-6.0-3.el8.noarch.rpm
sudo dnf clean all

#Install Zabbix Server, Frontend, and Agent
sudo dnf install zabbix-server-mysql zabbix-web-mysql zabbix-apache-conf zabbix-agent -y

#Setup Database
sudo yum install mariadb-server -y
sudo systemctl enable --now mariadb
mysql -u root -p
create database zabbix character set utf8mb4 collate utf8mb4_bin;
grant all privileges on zabbix.* to zabbix@localhost identified by 'zabbix';
quit;

#Import Schema
zcat /usr/share/doc/zabbix-server-mysql*/create.sql.gz | mysql -uzabbix -p zabbix


#Configure Zabbix Server

#Edit /etc/zabbix/zabbix_server.conf:

DBHost=localhost
DBName=zabbix
DBUser=zabbix
DBPassword=zabbix

#Start Services
sudo systemctl enable --now zabbix-server zabbix-agent httpd mariadb


#Access Frontend

#visit:

http://<EC2-Public-IP>/zabbix

