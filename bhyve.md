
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
vim /zroot/vm/obsd1/obsd1.conf
vm -f install obsd1 install64.iso

```