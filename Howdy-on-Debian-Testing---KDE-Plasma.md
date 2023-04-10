# Explanation
This is what I do in my debian testing to set howdy work correctly and because in my distro it don't work "out of the box". 
Sorry for my english, I collect all the tips from the comment in section "issues" and hope it can be useful from other people.


***


## Disabling externally-managed-environment
It is necessary to disable the externally-managed-environment security option from your distro because I don't found other solution for install the required phython library's.

- remove file /usr/lib/python3.x/EXTERNALLY-MANAGED (or simply move it)

`sudo mv /usr/lib/python3.x/EXTERNALLY-MANAGED /usr/lib/python3.x/EXTERNALLY-MANAGED.backup`

now install the .deb package of the last version of howdy

`sudo dpkg -i howdy*.deb`  

## Fix the script (for debian testing)

into the file /lib/security/howdy/pam.py have to change just 2 lines and use small font:

import ConfigpParser --> import configparser (in line 10)

config = ConfigParser.ConfigParser() --> config = configparser.ConfigParser() (in line 13)

and now give the right permission

`sudo chmod +x /lib/security/howdy/pam.py `

continue with howdy config and howdy add.

## Workaround for Kde Plasma

get the permission for the login screen because it don't work and freeze without it

`sudo chmod +x /lib/security/howdy/recorders/`

`sudo chmod o+x /lib/security/howdy/dlib-data/`

Now I do this small changes in pam configuration because in my opinion is better to have the first access of your computer (in ex. after a reboot) only with password and not with my ugly face.

into the file /etc/pam.d/common-auth howdy add this line 

`auth   sufficient        pam_python.so /lib/security/howdy/pam.py`

just comment it #

`#auth   sufficient        pam_python.so /lib/security/howdy/pam.py`

now inside /etc/pam.d/sudo add this line (firts):

`auth   sufficient        pam_python.so /lib/security/howdy/pam.py`

now create a file /etc/pam.d/kde (it is for the login screen after hybernation or just after the lock screen)

`auth sufficient pam_python.so /lib/security/howdy/pam.py`

`auth    required        pam_succeed_if.so user != root quiet_success`

`auth    required        pam_permit.so`

`@include common-auth`


***
I hope this is the right way to configure howdy, please feel free to comment it and help me if I make some error.
Thanks and thanks to the howdy staff!! 