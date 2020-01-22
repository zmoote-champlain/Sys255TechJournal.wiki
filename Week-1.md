# vSphere Remote Access
## To clarify how this was accessed, I was on Linux on my laptop and from within Linux, I accessed one of Champlain's view portal Windows 10 VM's and from within that VM was where I accessed vSphere.

### vSphere Remote Access Deliverable
### SYS255 Spring 2020
### Zachary Moote

### Deliverable 1.  Take a screenshot similar to the one below showing your virtual machines.  Make sure you can see the URL for viewportal as well as vcenter.cyber.local

![vSphere Remote Access](https://user-images.githubusercontent.com/55714414/72927231-ccf55000-3d23-11ea-98d7-925d0a9978be.PNG)

### SYS255-Lab01 Deliverables

### Zachary Moote

### Deliverable 1:  Screenshot showing a successful ping from fw01 to champlain.edu:  Select 8 to get a shell, and then execute the ping shown below.  Type exit to leave the command shell. (3 points)

![sys255-d1](https://user-images.githubusercontent.com/55714414/72927878-037f9a80-3d25-11ea-8787-f3f3ec4ebc16.PNG)

### Deliverable 2: On wks01, figure out how to invoke powershell and provide a screenshot similar to the one below showing the output of the following commands:  whoami, hostname, ping -n 1 google.com and ipconfig (2 points)

![sys255-d2](https://user-images.githubusercontent.com/55714414/72927879-037f9a80-3d25-11ea-98f8-fe4e2dab5ffc.PNG)

### Deliverable 3:  Take a screenshot showing successful navigation from wks01 to champlain.edu using chrome.  Make sure to get the Virtual Machine Name banner (2 points)

![sys255-d3](https://user-images.githubusercontent.com/55714414/72927880-037f9a80-3d25-11ea-932a-5fee3bbdaca9.PNG)

### Deliverable 4: On wks01, research how to use the tracert command against champlain.edu with a maximum of three hops.  This command should illustrate how packets are being routed from your private LAN to your WAN Provide a screenshot showing your tracert command and hops 1-3. (1 points)

### As with many commands, you can change certain properties by utilizing arguments, or args. In this case, setting the argument /h followed by the number of hops sets a custom hop count.

![sys255-d4](https://user-images.githubusercontent.com/55714414/72927881-037f9a80-3d25-11ea-9d35-6f39d3c84b2a.PNG)

### Deliverable 5:  Consider this lab.  What technical terms or steps were you unfamiliar with?  Provide at least 3 examples (1 point).

### I did not know that vSphere or our remote access virtual environments existed! vSphere allows you to create a virtual LAN and WANs through VMs that run a virtual firewall and a virtual client, where the firewall is running a Linux server and the client is Windows 10.