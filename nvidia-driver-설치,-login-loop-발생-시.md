### Ubuntu 18.04.2 기준
#### 0. 업데이트

`sudo add-apt-repository ppa:graphics-drivers/ppa`

`sudo apt-get update`

#### 1. 설치 가능한 드라이버 리스트 확인

`ubuntu-drivers devices`

#### 2-1. 특정 버전 드라이버 설치

`sudo apt install nvidia-driver-430`

#### 2-2. 드라이버 자동 설치

`sudo ubuntu-drivers autoinstall `

#### 3. 재부팅

`sudo reboot`