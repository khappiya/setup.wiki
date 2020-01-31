### lightdm 설치 (서버용 마더보드 사용 시)
```
sudo apt-get install lightdm
```
### Nvidia driver 설치
```
sudo add-apt-repository ppa:graphics-drivers/ppa
sudo apt-get update
sudo apt install nvidia-driver-430
sudo reboot
```
#### pip 설치
```
sudo apt-get install python3-pip python3-dev
sudo pip3 install -U pip
```
#### python-virtualenv 설치
```
sudo apt-get install python-virtualenv
sudo mkdir ~/virtualenvs
virtualenv --system-site-packages -p python3 ~/virtualenvs/py3.6.8
virtualenv --system-site-packages -p python2 ~/virtualenvs/py2.7.15
sudo gedit ~/.bashrc
```
> alias py3="source ~/virtualenvs/py3.6.8/bin/activate"\
> alias py2="source ~/virtualenvs/py2.7.15/bin/activate"
```
source ~/.bashrc
```
#### NAS 마운트
```
sudo apt-get install cifs-utils
sudo mkdir -p /nas
sudo mount -t cifs -o username=XXXX,vers=1.0,password=XXXX //XXX.XXX.XX.XXX/Sources /nas 
sudo gedit /etc/fstab
```

> //XXX.XXX.XX.XXX/Sources /nas cifs username=XXXX,password=XXXX,gid=1000,defaults,vers=1.0 0 0

```
sudo mount -a
```
#### CUDA 10.0, cuDNN 7.6 설치

참고: https://developer.nvidia.com/cuda-10.0-download-archive?target_os=Linux&target_arch=x86_64&target_distro=Ubuntu&target_version=1804&target_type=deblocal

참고: https://developer.nvidia.com/cudnn

```
sudo dpkg -i cuda-repo-ubuntu1804-10-0-local-10.0.130-410.48_1.0-1_amd64.deb
sudo apt-key add /var/cuda-repo-10-0-local-10.0.130-410.48/7fa2af80.pub`
sudo apt-get update
sudo apt-get install cuda
sudo dpkg -i libcudnn7_7.6.4.38-1+cuda10.0_amd64.deb
sudo dpkg -i libcudnn7-dev_7.6.4.38-1+cuda10.0_amd64.deb
sudo dpkg -i libcudnn7-doc_7.6.4.38-1+cuda10.0_amd64.deb
sudo gedit ~/.bashrc`
```

> export PATH=/usr/local/cuda-10.0/bin${PATH:+:${PATH}}\
> export LD_LIBRARY_PATH=/usr/local/cuda-10.0/lib64${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}\
> alias py3="source ~/virtualenvs/py3.6.8/bin/activate"\
> alias py2="source ~/virtualenvs/py2.7.15/bin/activate"

#### 라이브러리 설치
```
py3
```
```
pip install tensorflow-gpu
pip install torch torchvision
pip install opencv-python
pip install matplotlib
pip install scikit-image
pip install cython
pip install easydict
pip install tqdm
pip install zmq
pip install msgpack
pip install msgpack_numpy
pip install jupyter
pip install jupyterlab
sudo apt install git
sudo apt-get -y install ffmpeg
```
#### Remote desktop 설정
```
sudo apt install -y ubuntu-mate-desktop
sudo apt install -y xrdp
sudo sed -e 's/^new_cursors=true/new_cursors=false/g' -i /etc/xrdp/xrdp.ini
sudo systemctl enable xrdp
sudo systemctl restart xrdp
sudo apt install -y tigervnc-standalone-server
XDG_DATA_DIRS=/usr/share/mate:/usr/share/mate:/usr/local/share
XDG_DATA_DIRS=${XDG_DATA_DIRS}:/usr/share:/var/lib/snapd/desktop
cat <<EOF > ~/.xsessionrc
     export XDG_SESSION_DESKTOP=mate
     export XDG_DATA_DIRS=${XDG_DATA_DIRS}
     export XDG_CONFIG_DIRS=/etc/xdg/xdg-mate:/etc/xdg
     EOF
gedit ~/.xsession
```
> unset DBUS_SESSION_BUS_ADDRESS\
> export GTK_IM_MODULE=fcitx\
> export QT_IM_MODULE=fcitx\
> export XMODIFIERS="@im=fcitx"\
> exec mate-session

```
sudo gedit /etc/xrdp/xrdp.ini
```
[Xvnc] 를 [Xorg] 위에 배치
```
sudo service xrdp restart
sudo gedit ~/.bashrc
```
> fcitx > /dev/null 2>&1

#### port foward 설정

protocol: TCPUDP \
external port: 1000X\
internal port: 3389