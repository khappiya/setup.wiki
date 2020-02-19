### Windows10, ubuntu18.04 기준

참고: https://topis.me/109#patc

#### 0. 윈도우에서 하드디스크 ntfs 포맷

#### 1. 리눅스에서 하드 디스크 확인

`sudo fdisk -l`

```
user@WS-TITAN-RTX:~$ sudo fdisk -l
[sudo] password for user: 
Disk /dev/loop0: 1008 KiB, 1032192 bytes, 2016 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes


Disk /dev/loop1: 14.8 MiB, 15462400 bytes, 30200 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes


Disk /dev/loop2: 956 KiB, 978944 bytes, 1912 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes


Disk /dev/loop3: 3.7 MiB, 3825664 bytes, 7472 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes


Disk /dev/loop4: 54.7 MiB, 57294848 bytes, 111904 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes


Disk /dev/loop5: 54.7 MiB, 57294848 bytes, 111904 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes


Disk /dev/loop6: 4 MiB, 4218880 bytes, 8240 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes


Disk /dev/loop7: 4.2 MiB, 4403200 bytes, 8600 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes


Disk /dev/sda: 3.7 TiB, 4000787030016 bytes, 7814037168 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 4096 bytes
I/O size (minimum/optimal): 4096 bytes / 4096 bytes
Disklabel type: gpt
Disk identifier: F3EA0DB2-186A-4AF3-AEEC-9CF30DDB6A82

Device     Start        End    Sectors  Size Type
/dev/sda1     34      32767      32734   16M Microsoft reserved
/dev/sda2  32768 7814033407 7814000640  3.7T Microsoft basic data

Partition 1 does not start on physical sector boundary.


Disk /dev/sdb: 1.9 TiB, 2048408248320 bytes, 4000797360 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disklabel type: gpt
Disk identifier: E05FEDC6-7C82-4AC1-ADAA-050B36A7C410

Device       Start        End    Sectors  Size Type
/dev/sdb1     2048    1050623    1048576  512M EFI System
/dev/sdb2  1050624 4000796671 3999746048  1.9T Linux filesystem


Disk /dev/sdc: 953.9 GiB, 1024209543168 bytes, 2000409264 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
Disklabel type: gpt
Disk identifier: 395C0B79-425D-45A0-935B-154063BB21E2

Device       Start        End    Sectors   Size Type
/dev/sdc1     2048    1085439    1083392   529M Windows recovery environment
/dev/sdc2  1085440    1290239     204800   100M EFI System
/dev/sdc3  1290240    1323007      32768    16M Microsoft reserved
/dev/sdc4  1323008 2000408575 1999085568 953.2G Microsoft basic data


Disk /dev/sdd: 9.1 TiB, 10000831348736 bytes, 19532873728 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 4096 bytes
I/O size (minimum/optimal): 4096 bytes / 4096 bytes
Disklabel type: gpt
Disk identifier: F78D1D8E-8526-E24F-9B05-219F591A1BE9

Device     Start         End     Sectors  Size Type
/dev/sdd1   2048 19532871679 19532869632  9.1T Microsoft basic data


Disk /dev/loop8: 156.7 MiB, 164290560 bytes, 320880 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes


Disk /dev/loop9: 3.7 MiB, 3825664 bytes, 7472 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes


Disk /dev/loop10: 44.9 MiB, 47063040 bytes, 91920 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes


Disk /dev/loop11: 44.2 MiB, 46325760 bytes, 90480 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes


Disk /dev/loop12: 91.3 MiB, 95748096 bytes, 187008 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes


Disk /dev/loop13: 14.8 MiB, 15462400 bytes, 30200 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes


Disk /dev/loop14: 89.1 MiB, 93417472 bytes, 182456 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes


Disk /dev/loop15: 160.2 MiB, 167931904 bytes, 327992 sectors
Units: sectors of 1 * 512 = 512 bytes
Sector size (logical/physical): 512 bytes / 512 bytes
I/O size (minimum/optimal): 512 bytes / 512 bytes
```

#### 2. ntfs-3g 패키지 설치

`sudo apt-get install ntfs-3g`

#### 3. ntfs로 포맷

`sudo mkfs.ntfs /dev/sdb1 -f`

```
user@WS-TITAN-RTX:~$ sudo mkfs.ntfs /dev/sda2 -f
Cluster size has been automatically set to 4096 bytes.
Creating NTFS volume structures.
mkntfs completed successfully. Have a nice day.
```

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