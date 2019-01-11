
### blacklistd.conf
```
doas vim /etc/blacklistd.conf

#set params for a port (custom ssh port?):

8080            stream  *       *               *       3       24h

```

### pf.conf
```
anchor "blacklistd/*" in on $ext_if
```
### rc.conf
```
blacklistd_enable="YES"
blacklistd_flags="-r"
```

`service blacklistd start`
