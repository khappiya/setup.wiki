### Windows10, ubuntu18.04 기준

참고: https://topis.me/109#patc

#### 0. 윈도우에서 하드디스크 ntfs 포맷

#### 1. 리눅스에서 하드 디스크 확인

`sudo fdisk -l`

#### 2. ntfs-3g 패키지 설치

`sudo apt-get install ntfs-3g`

#### 3. ntfs로 포맷

`sudo mkfs.ntfs /dev/sdb1 -f`

#### 4. 하드디스크 마운트 목록 확인

`df -h /dev/sd*`

#### 5. 기존 마운트 해제

`sudo umount /media/user/00728D6939EE26A2`

#### 6. 신규 마운트 위치 생성

`sudo mkdir /mnt/hdd`\
`sudo chmod -R a+rw /mnt/hdd`

#### 7. 신규 마운트 설정 후 확인 (1회성 마운트)

`sudo mount -t ntfs /dev/sdc1 /mnt/hdd`

#### 8. 하드디스크 시스템 등록(영구 등록)을 위한 마운트 해제

`sudo umount /mnt/hdd`

#### 9. 하드디스크 uuid 확인

`ls -l /dev/disk/by-uuid`

#### 10. 하드디스크 시스템 등록

`sudo gedit /etc/fstab`

> \# HDD mount 시\
> UUID=00728D6939EE26A2  /mnt/hdd      ntfs    defaults      0       0\
> \# NAS mount 시 \
> //000.000.00.000/Sources /nas cifs username=foo,password=bar,gid=1000,defaults,vers=1.0 0 0

#### 11. 시스템 등록 적용

`sudo mount -a`