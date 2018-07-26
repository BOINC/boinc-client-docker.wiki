# Install the Docker
Check the [guide here](https://github.com/BOINC/boinc-client-docker/wiki/How-to-install-Docker-CE-on-Ubuntu-18.04).

# Install the NVIDIA driver
For more details check out the [NVIDIA Docker Docs](https://github.com/NVIDIA/nvidia-docker).

## Other guides:
* [Ubuntu Binary Driver How to](https://help.ubuntu.com/community/BinaryDriverHowto/Nvidia)
* [How to Install CUDA on Ubuntu 18.04](https://linoxide.com/linux-how-to/install-cuda-ubuntu/)

## Install and Activate the latest Driver
Currently the `nvidia-390` the latest driver. There may be a newer version for you.
```
sudo apt update && sudo apt upgrade -y && \
sudo apt purge nvidia* -y && \
sudo add-apt-repository -y ppa:graphics-drivers && \
sudo apt update && \
sudo apt-get install -y nvidia-390
```
**Restart the system**

## Test the NVIDIA driver
`nvidia-smi`

# Install NVIDIA Docker
```
curl -s -L https://nvidia.github.io/nvidia-docker/gpgkey | sudo apt-key add - && \
distribution=$(. /etc/os-release;echo $ID$VERSION_ID) && \
curl -s -L https://nvidia.github.io/nvidia-docker/$distribution/nvidia-docker.list | sudo tee /etc/apt/sources.list.d/nvidia-docker.list && \
sudo apt-get update && \
sudo apt-get install -y nvidia-docker2 && \
sudo pkill -SIGHUP dockerd
```
## Test the NVIDIA Docker
`sudo docker run --runtime=nvidia --rm nvidia/cuda:9.2-base-ubuntu18.04 nvidia-smi`