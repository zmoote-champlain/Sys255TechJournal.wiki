Create group: groupadd [group]

Add group members: usermod -aG [group] [user]

Adding rwx for directory (for owner): chmod +rwx /path/to/directory
Removing rwx for directory (for owner): chmod -rwx /path/to/directory

if you want to do the same for GROUP or OTHERS, just add 'g' or 'o' infront of the '+'.

Adjust owner and group for file/directory:
          change owner (for directory): chown [new owner] /path/to/directory
          change owner (for file): chown [new owner] /path/to/file[.extensiongoeshere]

          change group (directory): chgrp [new group] /path/to/directory
          change group (file): chgrp [new group] /path/to/file[.extensiongoeshere]