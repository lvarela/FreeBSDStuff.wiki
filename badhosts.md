[https://www.geoghegan.ca/pfbadhost.html](https://www.geoghegan.ca/pfbadhost.html)

```
adduser _pfbadhost

vim /usr/local/etc/doas.conf

permit nopass _pfbadhost cmd cp args /tmp/pf-badhost.txt /etc/
permit nopass _pfbadhost cmd pfctl args -t pfbadhost -T replace -f /etc/pf-badhost.txt


```