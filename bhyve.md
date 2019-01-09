
### vm-bhyve 
```
pkg ins vm-bhyve grub2-bhyve tmux bhyve-firmware
zfs create zroot/vm
vm init
vm switch create switch1
vm switch add switch1 re0
vm switch list

vim /zroot/vm/.config/system.conf
add line:   console="tmux"

cp /usr/local/share/examples/vm-bhyve/* /zroot/vm/.templates/
vm iso https://mirror.esc7.net/pub/OpenBSD/6.4/amd64/install64.iso
vm create -t openbsd obsd1
vim /zroot/vm/obsd1/obsd1.conf   (see example below)
vm -f install obsd1 install64.iso

```
### example obsd1.conf
```
loader="grub"
cpu=2
memory=2048M
network0_type="virtio-net"
network0_switch="switch1"
network0_mac="00:50:11:00:D6:10"
disk0_type="virtio-blk"
disk0_name="disk0.img"
grub_install0="kopenbsd -h com0 /6.4/amd64/bsd.rd"
grub_run0="kopenbsd -h com0 -r sd0a /bsd"
bhyve_options="-w"
uuid="ff0889cc-d416-1122-adc1-d43d7ef8fae1"
```



### example rc.conf (with hetzner networking, bhyve and jails in the same server)
```
ifconfig_re0="inet 192.168.1.20 netmask 255.255.255.192"
ifconfig_re0_alias0="inet 192.168.90.121 netmask 255.255.255.224 broadcast 192.168.90.127"
gateway_if="re0"
gateway_ip="192.168.1.1"
static_routes="gateway default"
route_gateway="-host $gateway_ip -interface $gateway_if"
route_default="default $gateway_ip"
ifconfig_re0_ipv6="inet6 accept_rtadv"
cloned_interfaces="lo1"
ipv4_addrs_lo1="192.168.0.1-20/29"
sshd_enable="YES"
ntpd_enable="YES"
powerd_enable="YES"
dumpdev="NO"
pf_enable="YES"
pf_rules="/etc/pf.conf"
zfs_enable="YES"
vm_enable="YES"
vm_dir="zfs:zroot/vm"
vm_list="obsd1"
jail_enable="YES"
jail_list="j1 j2"
```

### example pf.conf (for jails)
```
ext_if="re0"
int_if = "lo1"
external_addr="192.168.1.20"
internal_net="192.168.0.0/24"
jailnet = $int_if:network

#NAT
scrub in all
nat on $ext_if from $internal_net to any -> $external_addr

#j1
rdr on $ext_if proto tcp from any to $external_addr port 8080 -> 192.168.0.10 port 80
rdr on $ext_if proto tcp from any to $external_addr port 9122 -> 192.168.0.10 port 22

#j2
rdr on $ext_if proto tcp from any to $external_addr port 8081 -> 192.168.0.5 port 80
rdr on $ext_if proto tcp from any to $external_addr port 9123 -> 192.168.0.5 port 22

pass in all
pass out all

```