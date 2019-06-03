# 방법1 /etc/rc.local 수정

>부팅할때 적용됨

## sh 파일작성

부팅때 실행할 스크립트 작성하고 권한 777. 예를들어 `/home/pi/auto.sh`

## rc.local 수정

`$ sudo  nano /etc/rc.local`

exit 0 위에 경로 적어줌. 예를 들어`/home/pi/auto.sh`

user 변경이 필요하다면 `su pi -c "/home/pi/auto.sh"`

# 방법2 /etc/profile 수정

>터미널접속해야 적용됨

$ sudo nano /etc/profile

맨마지막에 sh파일 경로 적어주기
