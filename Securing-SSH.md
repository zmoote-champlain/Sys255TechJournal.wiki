To secure SSH from being able to login via root, I had to edit the file /etc/ssh/sshd_config.

The edit was changing the line '#PermitRootLogin Yes' to 'PermitRootLogin no'.

After restarting the sshd service with the command 'service sshd restart', I logged out and closed out of PUTTY. 

I then reopened PUTTY and attempted to ssh via the root account. This did not succeed, and the logs in /var/log/secure via the command 'cat /var/log/secure | grep "not met" ' (without the single quotes) proved that. 