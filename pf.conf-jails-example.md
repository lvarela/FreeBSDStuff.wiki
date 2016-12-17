```
ext_if = "vmx0" 
int_if = "lo1" 
jail_if = $int_if:network
jail_net = "10.0.0.0/29"
exaddr = "188.213.173.162"
tcp_in = "{443, 80, 22,2221}" 
tcp_out = "{22, 8080:8089, 80, 443, 1433}" 

udp_out = "{67,68,53,161,162}" 
udp_in = "{67,68,161,162}" 

scrub in on $ext_if all fragment reassemble

nat pass on $ext_if from $jail_net to any -> $ext_if 
table <sshguard> persist
block in proto tcp from <sshguard>

rdr on $ext_if proto tcp from any to $exaddr/32 port 2221 -> 10.0.0.2 port 22


pass out quick on $ext_if inet proto udp from $ext_if to port $udp_out
pass in quick on $ext_if inet proto udp from any to $ext_if port $udp_in

#ICMP
pass in quick on $ext_if inet proto icmp from any to $ext_if icmp-type echoreq
pass out quick on $ext_if inet proto icmp from $ext_if to any

pass in quick on $ext_if inet proto tcp from any to $ext_if port $tcp_in
pass out quick on $ext_if inet proto tcp from $ext_if to any port $tcp_out

block log all
```