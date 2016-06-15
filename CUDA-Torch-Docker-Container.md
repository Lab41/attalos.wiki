## [Install NVIDIA Docker](https://github.com/NVIDIA/nvidia-docker) 

Install nvidia-docker and nvidia-docker-plugin

    wget -P /tmp https://github.com/NVIDIA/nvidia-docker/releases/download/v1.0.0-rc.2/nvidia-docker_1.0.0.rc.2-1_amd64.deb
    sudo dpkg -i /tmp/nvidia-docker*.deb && rm /tmp/nvidia-docker*.deb

Test nvidia-smi

    nvidia-docker run --rm nvidia/cuda nvidia-dmi

## [Get/use cuda-torch container](https://hub.docker.com/r/kaixhin/cuda-torch/) 

```bash
nvidia-docker run -it -v ~/:/work -p 8888:8888 kaixhin/cuda-torch #mounts a volume

#-OR-

#better yet, use mikel/cuda-torch:v2 which includes wget, lua modules: son and torch-rnn
nvidia-docker run -it -v ~/:/work -p 8888:8888 mikel/cuda-torch:v2 

jupyter notebook --ip="0.0.0.0" --no-browser #opens a Jupyter/iTorch notebook e.g. on 'localhost:8888'
```

_Assuming that worked, you can now do things like **[run DenseCap](https://github.com/Lab41/attalos/wiki/Run-DenseCap)**_