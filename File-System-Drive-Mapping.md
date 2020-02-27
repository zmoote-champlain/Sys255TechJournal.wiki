Open Group Policy Manager
Create a new Group Policy object under the SYS255 OU named MapDriveS
Scope: Set the Security Filtering to be only Sales-Users (YOURNAME\Sales-Users) and Domain Computers
Delegation: Advanced -> Domain Computers (YOURNAME\Domain Computers) -> Apply group policy: Deny
Follow this path for what to apply:
   User Configuration
       Preferences
          Windows Settings 
             Drive Maps
Right-click on the window to the right once you have Drive Maps selected, -> New -> Mapped Drive

Enter this following configuration:
Action: Create
Label as: FS01 Sales Share
location: \\fs01-yourname.yourname.local\Sales
Drive Letter: Use: S
Tick the box labled Reconnect
Hide/Show this drive: Show this drive
Hide/Show all drives: Show all drives

From YOURNAME.LASTNAME-adm, open an elevated command prompt or powershell and run the command gpupdate /force

Login as alice on wks-assessment1-YOURNAME.LASTNAME. If you were already logged in, log out before logging in as alice.

verify that the policy was applied by running gpresult /r

Because alice is part of the Sales-Users group, the mapped drive should appear in the file explorer.