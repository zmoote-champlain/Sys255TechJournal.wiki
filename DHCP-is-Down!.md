In this lab our task was to add DHCP capabilities to the FS server, replacing the original DHCP server that, in this scenario, got stolen.

I'll be honest, I wasn't quite sure at first what I needed to do. But after some googling, I came across a website with clear instructions on how to setup DHCP on Windows Server Core installations - https://www.faqforge.com/windows/configure-dhcp-powershell/

Once I obtained the previous configuration asked of us in the original DHCP lab, lab 4, The steps were as follows:
 1) install the DHCP feature
 2) Add the DHCP scope
 3) Add the default gateway, dns server, subnet mask and dhcp ip range for clients
 4) restart the dhcp service

default gateway: 10.0.5.2, dns server: 10.0.5.6, ip range 10.0.5.100 10.0.5.150, subnet mask 255.255.255.0

Once this was done, I thought that was it. Turns out, back in AD02, there was post configuration that had to be run.
Finally, DHCP was all set up again, and the workstation could get internet access.

One other small hiccup, I installed the DHCP tools onto the FS itself, not realizing until later that it needed to be installed on the AD SERVER (I can't believe I overlooked this at first) in order to manage DHCP tools.  