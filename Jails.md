### rc.conf
```
cloned_interfaces="lo1"
ifconfig_lo1="inet 10.0.0.1 netmask 255.255.255.0"
ifconfig_lo1_alias0="inet 10.0.0.2 255.255.255.255"
ifconfig_lo1_alias1="inet 10.0.0.3 255.255.255.255"
jail_enable="YES"  
jail_list="j1 j2 j3"  #start this jails on boot
```
### Start a jail
'''
jail -c j1
'''
### Enter a jail shell, 1 is the jail id [jls]
'''
jexec 1 /bin/tcsh
'''