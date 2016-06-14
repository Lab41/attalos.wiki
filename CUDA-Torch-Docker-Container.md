## Install NVIDIA Docker 
[https://github.com/NVIDIA/nvidia-docker]

Install nvidia-docker and nvidia-docker-plugin

    wget -P /tmp https://github.com/NVIDIA/nvidia-docker/releases/download/v1.0.0-rc.2/nvidia-docker_1.0.0.rc.2-1_amd64.deb
    sudo dpkg -i /tmp/nvidia-docker*.deb && rm /tmp/nvidia-docker*.deb

Test nvidia-smi

    nvidia-docker run --rm nvidia/cuda nvidia-dmi

## Get/use cuda-torch container 
[https://hub.docker.com/r/kaixhin/cuda-torch/]

Get

    docker pull kaixhin/cuda-torch

Use cuda-torch container

    nvidia-docker run -it kaixhin/cuda-torch.

Open a Jupyter/iTorch notebook (e.g. on 'localhost:8888'):

    nvidia-docker run -it -p 8888:8888 kaixhin/cuda-torch
    jupyter notebook --ip="0.0.0.0" --no-browser
