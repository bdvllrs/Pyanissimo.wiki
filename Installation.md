# On Linux

It's quite easy:
- Make sure you install g++ or gcc install on your machine
- `pip install theano`
- clone the repository in your project folder

To use GPU, 
- install CUDA
- add a `.theanorc` file in your home directory with the following lines:

```
[global]
device=gpu0
floatX = float32
device.root=/opt/cuda
```

and adapt the `device.root` to your cuda installation path.

# On Windows

It is more complicated to install theano. You have two choices:
- either you use a Linux virtual machine and follow the previous step
- or if you have more time, you follow the next steps

To install on Windows:
- Make sure you have Python 3. installed (otherwise install it through [Anaconda](https://www.continuum.io/downloads) to get the dependencies theano needs right away.
- type in `conda install mingw libpython` in an administrator cmd
- then type in `pip install theano`
- install Visual Studio 2013 Community Edition (and not a greater version)
- install [CUDA Toolkit 7.5](https://developer.nvidia.com/cuda-75-downloads-archive)
- add to the `PATH` environment variable the path to VS's compiler (C:\Program Files (x86)\Microsoft Visual Studio 12.0\VC\bin)
- clone the repository to your project folder.

If you want to use GPU, add a new `THEANO_FLAGS` environment variable with the value `floatX=float32,device=gpu,nvcc.fastmath=True`.

(this is extracted from this [reddit post](https://www.reddit.com/r/MachineLearning/comments/3hkv2b/most_recent_way_to_install_theano_for_windows_10/)).
