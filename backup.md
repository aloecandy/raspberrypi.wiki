# backup

## boot partition

sudo dcfldd if=/dev/sdb1 of=boot.img

## root filesystem

sudo fsarchiver savefs fs.fsa /dev/sdb2