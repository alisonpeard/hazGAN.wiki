# Running StyleGAN on the SoGE linux cluster
## Ideal scenario
```bash
# connect to the cluster
ssh abcd1234@linux.ouce.ox.ac.uk

# clone the repo
git clone git@github.com:NVlabs/stylegan2-ada-pytorch.git
cd stylegan2-ada-pytorch

# download training data from:
# https://drive.google.com/file/d/1S1fa1ws9hmrPf7-uhyr5VDA-8jZJKUCE/view?usp=sharing
wget --no-check-certificate 'https://docs.google.com/uc?export=download&id=1S1fa1ws9hmrPf7-uhyr5VDA-8jZJKUCE' -O 100-shot-pandas.zip

# move to a GPU node
sinfo # find an idle GPU node
srun -w ouce-cn17 --pty /bin/bash

# create YAML environment file
touch environment.yaml
vim environment.yaml # copy-paste YAML contents from below

# create and activate the environment
conda env create --file environment.yaml
conda activate styleGAN

# Test CUDA available
python -c "import torch;print(torch.cuda.is_available())" # False !

# Run code
python train.py --outdir=~/training-runs --data=~/100-shot-pandas.zip --gpus=1 --dry-run
python train.py --outdir=~/training-runs --data=~/100-shot-pandas.zip --gpus=1

# code runs without errors or warnings
```

## Python environment
**Requirements**:
> - Linux or Windows
> - 1-8 NVIDIA GPUs with ≥ 12GB memory
> - 64-bit Python 3.7
> - Pytorch 1.7.1
> - CUDA toolkit ≥ 11.0
> - `pip install click requests tqdm pyspng ninja imageio-ffmpeg==0.4.3` or Anaconda3 2020.11
> - The code relies heavily on custom PyTorch extensions compiled on the fly using NVCC.


## environment.yaml
```yaml
name: styleGAN
channels:
    - defaults
    - conda-forge
dependencies:
    - python=3.7
    - pip
    - pytorch=1.7.1
    - pip:
        - click
        - requests
        - tqdm
        - pyspng
        - ninja
        - psutil
        - Pillow
        - scipy
```

## Linux cluster specs
```bash
This Cluster runs Ubuntu 22.04 and is open to SoGE Researchers who
have attended a training workshop on the cluster.

Please note the new cluster is currently under test, be aware this
means there may be unexpected issues please report any problems to
itsupport@ouce.ox.ac.uk
```

```bash
$ nvcc --version
nvcc: NVIDIA (R) Cuda compiler driver
Copyright (c) 2005-2021 NVIDIA Corporation
Built on Thu_Nov_18_09:45:30_PST_2021
Cuda compilation tools, release 11.5, V11.5.119
Build cuda_11.5.r11.5/compiler.30672275_0
```

Extra steps to make sure script can find `cudnn`.
```bash
pip install --no-cache-dir --extra-index-url https://pypi.nvidia.com tensorrt-libs
cd ~/miniconda3/envs/stylegan-pytorch/lib/python3.7/site-packages/tensorrt_libs

ln -s libnvinfer.so.10 libnvinfer.so.8.6.1l
ln -s py libnvinfer_plugin.so.8.6.1

export LD_LIBRARY_PATH=/soge-home/users/spet5107/miniconda3/envs/stylgan-pytorch/lib:${LD_LIBRARY_PATH}

export LD_LIBRARY_PATH=/soge-home/users/spet5107/miniconda3/envs/stylgan-pytorch/lib/python3.12/site-packages/tensorrt_libs:${LD_LIBRARY_PATH}
```