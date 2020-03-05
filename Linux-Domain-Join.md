To join the domain, I followed these steps via ssh:

1) issue the command and respond with y for sudo yum install realmd samba samba-common oddjob oddjob-mkhomedir sssd
2) issue the command realm join --user=zachary.moote-adm@zachary.local zachary.local
3) issue the command realm list
4) exit ssh
5) ssh into the domain account alice via the command ssh alice@zachary.local@web01-zachary