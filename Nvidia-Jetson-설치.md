#### Tensorflow 설치

참고: https://docs.nvidia.com/deeplearning/frameworks/install-tf-jetson-platform/index.html

jetson xavier,nano tensorflow version\
tensorflow-gpu==1.13.1+nv19.3

#### PyTorch치 설치

참고: https://devtalk.nvidia.com/default/topic/1049071/jetson-nano/pytorch-for-jetson-nano/

#### Light head rcnn, jetson tx2 nvcc, gcc, g++, cmake compile error in ubuntu 18.04 with cuda 10.0

1.  jetson tx2 cudaCheckError() failed : too many resources requested for launch

`sudo nano psaligh_pooling_op_gpu.cu.cc`

> kThreadsPerBlock = 1024; -> 256;


2. nvcc error: 1 error detected in the compilation of "tmp/tmpxft_00007429_00000000-6_psalign_pooling_op_gpu.cu.cpp1.ii"

`sudo nano make.sh`

> -I /usr/local/ -DNDEBUG 추가

3. g++ error : tensorflow.python.framework.errors_impl.NotFoundError: /home/nvidia/lh_tx2/lib/lib_kernel/lib_psalign_pooling/psalign_pooling.so: undefined symbol: _ZN10tensorflow12OpDefBuilder4AttrESs

`sudo nano make.sh`

> -D_GLIBCXX_USE_CXX11_ABI=1 로 수정

4. SM Architecture
 
nano: sm_53\
xavier: sm_62

#### jetson nano scipy install

`sudo apt-get install libatlas-base-dev gfortran`
`sudo pip3 install scipy`

#### jetson nano matplotlib install

`sudo apt-get install python3-matplotlib`