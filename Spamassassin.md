
* -i is the server's IP
* -A is the allowed IPs to connecto to it

```
spamd_enable="YES"  
spamd_flags="-i 192.168.1.2 -p 783 -A 192.168.1.5,192.168.1.34"

vim /usr/local/etc/mail/spamassassin/local.cf
```