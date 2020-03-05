To install apache on web01-zachary I did the following:

1) used nano to change the PermitRootLogin to no in /etc/ssh/sshd_config 
2) used nmtui to set the appropriate IP configuration (10.0.5.4/24 for IPv4, 10.0.5.2 for Default Gateway, 10.0.5.6 for DNS Server, and zachary.local as the domain search)
3)Made sure the vSphere network adapter was set to SYS255-LAN-zachary.moote
4)used nmtui to set the hostname as web01-zachary
5)created a sudo user with these commands: useradd zachary, passwd zachary, usermod -aG wheel zachary
6) installed the httpd package with the command sudo yum install httpd
7) enabled and started the httpd service with the commands: systemctl start httpd, systemctl enable httpd
8) removed the welcome.conf file and replaced it with index.html located at /var/www/html/index.html
9) restarted httpd with systemctl restart httpd
10) installed php with sudo yum install php
11) created index.php and added the simple example script inside, with the file located at /var/www/html/index.php

To configure the firewall, I did the following:
1) sudo firewall-cmd --zone=public --permanent --add-port=80/tcp
2) sudo firewall-cmd --zone=public --permanent --add-port=443/tcp
3) sudo firewall-cmd --reload