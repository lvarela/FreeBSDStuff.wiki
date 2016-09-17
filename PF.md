```
ext_if = "vtnet0" 
tcp_in = "{443, 80, 22}" 
tcp_out = "{22, 8080:8089, 80, 443, 1433}" 

udp_out = "{67,68,53,161,162}" 
udp_in = "{67,68,161,162}" 

scrub in on $ext_if all fragment reassemble

pass out quick on $ext_if inet proto udp from $ext_if to port $udp_out
pass in quick on $ext_if inet proto udp from any to $ext_if port $udp_in

#ICMP
pass in quick on $ext_if inet proto icmp from any to $ext_if icmp-type echoreq
pass out quick on $ext_if inet proto icmp from $ext_if to any

pass in quick on $ext_if inet proto tcp from any to $ext_if port $tcp_in
pass out quick on $ext_if inet proto tcp from $ext_if to any port $tcp_out

block log all
```