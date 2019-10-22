## Dependencies
- [PyTorch](#pytorch)
- [Numpy](#numpy)
- [mvsfunc](#mvsfunc)
- (optional) [CUDA](#cuda) (NVIDIA GPU Support, optional but without this everything will be extremely slow)

#### PyTorch
Follow the instructions at [PyTorch's Getting Started page](https://pytorch.org/get-started/locally), if you aren't sure which options you should select, here's my advice:
- PyTorch Build: Latest Stable Build
- Package: Pip
- Language: Latest Python Version listed
- CUDA: Latest CUDA Version listed
Make sure the selected `Language` and `CUDA` matches your installed version. If you have a version of Python/CUDA that is newer than what is listed on the PyTorch page, it may fail to install, downgrade if necessary.

#### Numpy
This is automatically installed when installing VSGAN like advised to in [Installation](Installation). If for whatever reason you still need to install it, `pip3 install numpy`

#### Mvsfunc
Mvsfunc is typically installed by default.
In the case it isn't, on Windows you can do `vsrepo install mvsfunc` from within `bin` folder inside VapourSynth's installation directory. On Linux it is usually installed from your distro's package manager.

#### CUDA
There are far too many ways to install CUDA, many different ways on many different operating systems. Please [search](https://is.gd/Z4NpYy) how to do it, thank you!