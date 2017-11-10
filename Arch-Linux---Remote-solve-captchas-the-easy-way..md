On your workstation with some kind of Xwindows installed, do the following:
Install Monocle, Python, requirements and so on as described in the install guide for the server setup.
Install chromium on your workstation.

On your server with a working configuration:
In your config.py you find the "#MANAGER_ADDRESS = ('xx.xx.xx.xx', 6000)" and uncomment it. Change the Ip to your server ip address and then change the port to the desired port standard is 6000 and thats great. The xx are not in the standard config file i just got it from my own file and changed it to xx. 

On your workstation:
Connect to through some kind of filetranser client ftp/sftp or something and copy the config.py from server to your local install on the workstation.
now run python solve_captchas.py on your workstation and a pop up browser should start and start giving you captchas.