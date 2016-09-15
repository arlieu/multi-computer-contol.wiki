# Multi Computer Control

### Dependencies:
* contextlib
* getpass
* pexpect
* os
* shlex
* subprocess
* sys


## Summary
Controls multiple computers through ssh connections. User enters the number of machines they would like to connect to and enters the hostname, username, and password of those machines. For each machine connected to, the user has the option of enabling graphics. The user can then specify which machine they would like to control by entering command 'cusr' and then entering the number of the machine. By default, the first machine listed by the user is displayed. All connections stay open until the user enters '!' which will close all connections at once. Allows for easy control over multiple ssh connections without repetitive logging in and logging out. 