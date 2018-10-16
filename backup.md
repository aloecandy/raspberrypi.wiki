# backup & restore

## backup

### boot partition

check the end sector of /dev/sdb

`sudo fdisk -l /dev/sdb`

replace endsector to real value

`sudo dcfldd bs=512 count=endsector if=/dev/sdb of=boot.img`

### root filesystem

`sudo fsarchiver savefs rootfs.fsa /dev/sdb2`

## restore

### boot partition

`sudo dcfldd if=boot.img of=/dev/sdb`

`sudo sync`

### root filesystem

`sudo fsarchiver restfs rootfs.fsa id=0,dest=/dev/sdb2`

`sudo sync`