# how to back up your pi

## resize the partition

`sudo gparted /dev/sdb`

두 번째 파티션 크기 변경. 한 200메가정도만 남은 공간 있도록.

## make a back up 

use dd to make a backup image

`dd bs=4M if=/dev/sdb of=backup.img`

## resize the image
이걸로 백업이 되긴 했지만 용량이 너무 큼. 줄여야함.

이미지

## restore the image

write the image on your micro sd
```bash
sudo umount /dev/sdb1 /dev/sdb2
sudo dcfldd if=imagename.img of=/dev/sdb
sudo sync
```
resize partition
```bash
sudo gparted
```




http://www.aoakley.com/articles/2015-10-09-resizing-sd-images.php

http://deois.tistory.com/70