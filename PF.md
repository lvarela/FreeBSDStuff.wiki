[[badhosts]]

### Example standard/cookie cutter /etc/pf.conf
```
ext_if = "vtnet0" 
tcp_in = "{443, 80, 22}" 
tcp_out = "{22, 8080:8089, 80, 443, 1433}" 

udp_out = "{67,68,53,161,162}" 
udp_in = "{67,68,161,162}" 

scrub in on $ext_if all fragment reassemble

antispoof quick for ($ext_if) inet

#if no ipv6 is needed
block return out quick inet6 all
block in quick inet6 all

pass out quick on $ext_if inet proto udp from $ext_if to port $udp_out
pass in quick on $ext_if inet proto udp from any to $ext_if port $udp_in

#ICMP
pass in quick on $ext_if inet proto icmp from any to $ext_if icmp-type echoreq
pass out quick on $ext_if inet proto icmp from $ext_if to any

pass in quick on $ext_if inet proto tcp from any to $ext_if port $tcp_in
pass out quick on $ext_if inet proto tcp from $ext_if to any port $tcp_out

block log all
```

###Prevent DoS and Minor DDoS, only use synproxy while attacked
```
table <badhosts> persist
block in quick from <badhosts>

pass in quick proto tcp from any to any port 80 synproxy state \
        (max-src-conn-rate 100/10, overload <badhosts> flush global)

pass in quick proto tcp from any to any port $tcp_services keep state \
        (max-src-conn-rate 100/10, overload <badhosts> flush global)
```


[[pf.conf jails example]]

**sshguard**
```
table <sshguard> persist
block in proto tcp from <sshguard>
```

**DShield Block List**
```
/usr/local/bin/wget -q -O - http://feeds.dshield.org/block.txt | egrep -v '#|Start' | awk '{print $1 "/24"}' | sed -n '4,50p;50p' > /etc/pf.blocklist.dshield && pfctl -f /etc/pf.conf
```




