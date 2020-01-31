### OpenCV 4.0.1, Ubuntu 18.04.2

참고: https://webnautes.tistory.com/1186

e.g.) ~/virtualenvs/py3.6.8_cv 가상환경에 설치 시

`cmake -D CMAKE_BUILD_TYPE=RELEASE \`\
    `-D CMAKE_INSTALL_PREFIX=/usr/local \`\
    `-D WITH_TBB=OFF \`\
    `-D WITH_IPP=OFF \`\
    `-D WITH_1394=OFF \`\
    `-D BUILD_WITH_DEBUG_INFO=OFF \`\
    `-D BUILD_DOCS=OFF \`\
    `-D INSTALL_C_EXAMPLES=ON \`\
    `-D INSTALL_PYTHON_EXAMPLES=ON \`\
    `-D BUILD_EXAMPLES=OFF \`\
    `-D BUILD_TESTS=OFF \`\
    `-D BUILD_PERF_TESTS=OFF \`\
    `-D WITH_QT=OFF \`\
    `-D WITH_GTK=ON \`\
    `-D WITH_OPENGL=ON \`\
    `-D OPENCV_EXTRA_MODULES_PATH=../../opencv_contrib-4.0.1/modules \`\
    `-D PYTHON_EXECUTABLE=~/virtualenvs/py3.6.8_cv/bin/python \`\
    `-D PYTHON3_INCLUDE_DIR=~/virtualenvs/py3.6.8_cv/include/python3.6m/ \`\
    `-D WITH_V4L=ON  \`\
    `-D WITH_FFMPEG=ON \`\
    `-D WITH_XINE=ON \`\
    `-D BUILD_NEW_PYTHON_SUPPORT=ON ..`

#### cpu thread 개수 확인인

`nproc`

#### 설치

`make -j20 VERBOSE=1`\
`sudo make install`

#### 설치 확인

`source ~/virtualenvs/py3.6.8_cv/bin/activate`\
`python`

> import cv2\
> cv2.getBuildInformation()