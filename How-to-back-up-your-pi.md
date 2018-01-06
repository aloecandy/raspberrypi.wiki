# how to back up your pi

## resize the partition

`sudo gparted /dev/sdb`

두 번째 파티션 크기 변경. 한 200메가정도만 남은 공간 있도록.

## make a back up 

`sudo fdisk -l /dev/sdb`로 end섹터 확인

end섹터까지만 이미지 백업
`sudo dcfldd bs=512 count=endsector if=/dev/sdb of=backup.img`

## restore the image

write the image on your micro sd
```bash
sudo umount /dev/sdb1 /dev/sdb2
sudo dcfldd if=imagename.img of=/dev/sdb
sudo sync
```
이후 파티션 다시 리사이즈해줌
```bash
sudo gparted
```




http://www.aoakley.com/articles/2015-10-09-resizing-sd-images.php

http://deois.tistory.com/70