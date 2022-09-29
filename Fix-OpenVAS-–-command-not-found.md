Similar questions
~~~
bash: openvas-start: command not found
bash: openvas-setup: command not found
bash: openvas-feed-update: command not found
sudo apt install openvas can’t install
~~~

## The Issue
When executing

'sudo apt install openvas -y'
or
'sudo openvas-setup'
or
'sudo openvas-feed-update'
or
'sudo openvas-start'
...
We get bash: …..: command not found error

## The Fix
OpenVAS is changing the name, the new command gvm will replace all openvas commands.

Since Kali Rolling updated repository, we now should use gvm instead of openvas commands

So…
'sudo apt install gvm -y'
or
'sudo gvm-setup'
or
'sudo gvm-feed-update'
or
'sudo gvm-start'
...
Note: Greenbone Vulnerability Management (GVM), Open Vulnerability Assessment Scanner (OpenVAS)

Extend
As mentioned by Manuel Lopez in the comment, if the issue is caused by having postgresql version 12 instead of version 13 installed, change the version 13’s port back to the default should resolve the postgresql error.
~~~
Change the value of port= in /etc/postgresql/12/main/postgresql.conf to any other value
Change the value of port= in /etc/postgresql/13/main/postgresql.conf to 5432
~~~
Restart 
'postgresql service sudo systemctl restart postgresql' or 'service postgresql start'