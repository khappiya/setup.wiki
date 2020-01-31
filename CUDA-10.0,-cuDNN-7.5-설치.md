참고: https://greedywyatt.tistory.com/106

`sudo nano ~/.bashrc`

> export PATH=/usr/local/cuda-10.0/bin${PATH:+:${PATH}}\
> export LD_LIBRARY_PATH=/usr/local/cuda-10.0/lib64${LD_LIBRARY_PATH:+:${LD_LIBRARY_PATH}}