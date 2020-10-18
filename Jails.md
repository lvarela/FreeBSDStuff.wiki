### rc.conf
```
cloned_interfaces="lo1"
ifconfig_lo1="inet 10.0.0.1 netmask 255.255.255.0"
ifconfig_lo1_alias0="inet 10.0.0.2 255.255.255.255"
ifconfig_lo1_alias1="inet 10.0.0.3 255.255.255.255"
jail_enable="YES"  
jail_list="j1 j2 j3"  #start on boot
```
### Create ZFS pool
```
zfs create -o mountpoint=/usr/local/jails zroot/jails
#optional
zfs set compression=lz4 zroot/jails

#create the jail pool
zfs create zroot/jails/j1


```


### Create Jail
```
#get base ans uncompress to a jail named j1
fetch http://ftp.freebsd.org/pub/FreeBSD/releases/amd64/amd64/11.1-RELEASE/base.txz -o /tmp/base.txz
fetch http://ftp.freebsd.org/pub/FreeBSD/releases/amd64/amd64/11.1-RELEASE/lib32.txz -o /tmp/lib32.txz
fetch http://ftp.freebsd.org/pub/FreeBSD/releases/amd64/amd64/11.1-RELEASE/ports.txz -o /tmp/ports.txz
tar -xvf /tmp/base.txz -C /usr/local/jails/j1
tar -xvf /tmp/lib32.txz -C /usr/local/jails/j1
tar -xvf /tmp/ports.txz -C /usr/local/jails/j1

#update jail
env UNAME_r=11.1-RELEASE freebsd-update -b /usr/local/jails/j1 fetch install
env UNAME_r=11.1-RELEASE freebsd-update -b /usr/local/jails/j1 IDS
cp /etc/resolv.conf /usr/local/jails/j1/etc/
echo hostname=\"j1\" > /usr/local/jails/j1/etc/rc.conf
```

### /etc/jail.conf
```
exec.start = "/bin/sh /etc/rc";
exec.stop = "bin/sh /etc/rc.shurdown";
exec.clean;
mount.devfs;

j1 {
	host.hostname = "j1.domain.local";
	path = "/usr/local/jails/j1";
	interface = "lo1";
	ip4.addr = 10.0.0.1;
}
```
### Start a jail
`jail -c j1`
### Enter a jail shell
`jexec j1`

### Disable Sendmail in rc.conf
```
sendmail_enable="NO"
sendmail_submit_enable="NO"
sendmail_outbound_enable="NO"
sendmail_msp_queue_enable="NO"
```
