### Ubuntu 18.04.2

#### 0. Ubuntu Mate 설치

`sudo apt install -y ubuntu-mate-desktop`\
Check display manager: 1.gdm3  **2.lightdm**\
lightdm 선택

#### 1. xrdp 설치

`sudo apt install -y xrdp`\
`sudo sed -e 's/^new_cursors=true/new_cursors=false/g' -i /etc/xrdp/xrdp.ini`\
`sudo systemctl enable xrdp`\
`sudo systemctl restart xrdp`

#### 2. tigervnc, tigervnc-common 설치

`sudo apt install -y tigervnc-standalone-server`

#### 3. xrdp 설정

`XDG_DATA_DIRS=/usr/share/mate:/usr/share/mate:/usr/local/share`\
`XDG_DATA_DIRS=${XDG_DATA_DIRS}:/usr/share:/var/lib/snapd/desktop`\
`nano ~/.xsessionrc`

> export XDG_SESSION_DESKTOP=mate\
> export XDG_DATA_DIRS=/usr/share/mate:/usr/share/mate:/usr/local/share:/usr/share:/var/lib/snapd/desktop\
> export XDG_CONFIG_DIRS=/etc/xdg/xdg-mate:/etc/xdg

`nano ~/.xsession`

> unset DBUS_SESSION_BUS_ADDRESS\
> export GTK_IM_MODULE=fcitx\
> export QT_IM_MODULE=fcitx\
> export XMODIFIERS="@im=fcitx"\
> exec mate-session

#### 4. Xvnc를 디폴트로 설정 

`sudo nano /etc/xrdp/xrdp.ini`\
[Xorg] 위에 [Xvnc]를 배치
> [Xvnc]\
> name=Xvnc\
> lib=libvnc.so\
> username=ask\
> password=ask\
> ip=127.0.0.1\
> port=-1\
> #xserverbpp=24\
> #delay_ms=2000\
> [Xorg]\
> name=Xorg\
> lib=libxup.so\
> username=ask\
> password=ask\
> ip=127.0.0.1\
> port=-1\
> code=20

#### 5. xrdp 재시작

`sudo service xrdp restart`

#### 6. ~/.bashrc 에 추가

`nano ~/.bashrc`
> fcitx > /dev/null 2>&1

#### 7. 공유기 port-foward

IP: 192.168.0.XX\
external port: tcp/udp(1000X)\
internal port: tcp/udp(3389)

### Ubuntu 16.04

`sudo ufw allow 5900`\
`sudo ufw allow 5901`\
`vino-passwd`\
`vino-preferences`\
`sudo apt-get install xrdp`\
`sudo apt-get update `\
`sudo apt-get install mate-core mate-desktop-environment mate-notification-daemon`\
`sudo apt install mate-desktop-environment-extras`\
`sudo sed -i.bak '/fi/a #xrdp multiple users configuration \n mate-session \n' /etc/xrdp/startwm.sh`\
`service xrdp start`\
`sudo gedit /etc/xrdp/xrdp.ini`
> [globals]\
> port=3389

`sudo reboot`