## [Install NVIDIA Docker](https://github.com/NVIDIA/nvidia-docker) 

Install nvidia-docker and nvidia-docker-plugin

    wget -P /tmp https://github.com/NVIDIA/nvidia-docker/releases/download/v1.0.0-rc.2/nvidia-docker_1.0.0.rc.2-1_amd64.deb
    sudo dpkg -i /tmp/nvidia-docker*.deb && rm /tmp/nvidia-docker*.deb

Test nvidia-smi

    nvidia-docker run --rm nvidia/cuda nvidia-dmi

## [Get/use cuda-torch container](https://hub.docker.com/r/kaixhin/cuda-torch/) 

```bash
nvidia-docker run -it -v ~/:/work -p 8888:8888 kaixhin/cuda-torch #mounts a volume

#install some additional dependencies for DenseCap
luarocks install https://raw.githubusercontent.com/qassemoquab/stnbhwd/master/stnbhwd-scm-1.rockspec
luarocks install https://raw.githubusercontent.com/jcjohnson/torch-rnn/master/torch-rnn-scm-1.rockspec
```
-OR-
```bash
#better yet, use mikel/cuda-torch:v2 (on alienware) which includes wget, lua modules: stn and torch-rnn
nvidia-docker run -it -v ~/:/work -p 8888:8888 mikel/cuda-torch:v2 
```
Open a Jupyter/iTorch notebook

```bash
jupyter notebook --ip="0.0.0.0" --no-browser #this would open on 'localhost:8888'
```

_Assuming that worked, you can now do things like **[run DenseCap](https://github.com/Lab41/attalos/wiki/Run-DenseCap)**_