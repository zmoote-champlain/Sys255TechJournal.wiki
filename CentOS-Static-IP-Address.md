To set a static IP in CentOS, I used nmtui for simplicity.

1) run nmtui
2) activate a connection
3) change IPv4 from AUTOMATIC or DHCP to MANUAL
4) fill in the appropriate information (IPv4, DNS, Search Domain, etc).
5) accept changes
6) exit
7) login
8) check ifconfig for new configuration