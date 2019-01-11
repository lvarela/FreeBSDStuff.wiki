[https://www.geoghegan.ca/pfbadhost.html](https://www.geoghegan.ca/pfbadhost.html)

```
adduser _pfbadhost

vim /usr/local/etc/doas.conf

permit nopass _pfbadhost cmd cp args /tmp/pf-badhost.txt /etc/
permit nopass _pfbadhost cmd pfctl args -t pfbadhost -T replace -f /etc/pf-badhost.txt

wget https://www.geoghegan.ca/scripts/pf-badhost.sh
mv pf-badhost.sh /usr/local/bin/
chown root:wheel /usr/local/bin/pf-badhost.sh

su _pfbadhost
crontab -e
@midnight 		/bin/sh /usr/local/bin/pf-badhost.sh
exit
```

### pf.conf
```
table <pfbadhost> persist file "/etc/pf-badhost.txt"
block in quick on egress from <pfbadhost> to any
block out quick on egress from any to <pfbadhost>
```
### test
```
su _pfbadhost
sh /usr/local/bin/pf-badhost.sh
```
### reload pf
'pfctl -f /etc/pf.conf'


