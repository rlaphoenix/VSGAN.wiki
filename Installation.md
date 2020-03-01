# 1. Dependencies
*Dependencies must be installed before installing VSGAN*

- [PyTorch](#pytorch)
- [Numpy](#numpy)
- [mvsfunc](#mvsfunc)
- (optional) [CUDA](#cuda) (NVIDIA GPU Support, optional but without this everything will be extremely slow)

#### PyTorch
Follow the instructions at [PyTorch's Getting Started page](https://pytorch.org/get-started/locally), if you aren't sure which options you should select, here's my advice:
- PyTorch Build: Latest Stable Build
- Package: Pip
- Language: Latest Python Version listed
- CUDA: Latest CUDA Version listed (if you have CUDA installed; otherwise `None`)
Make sure the selected `Language` and `CUDA` matches your installed version. If you have a version of Python/CUDA that is newer than what is listed on the PyTorch page, it may fail to install, downgrade if necessary.

#### Numpy
This is automatically installed during Installation Step 1a (PIP via PyPI). If you installed it with another method, or it seems to be missing, run `pip3 install numpy` in terminal/cmd.

#### Mvsfunc
Mvsfunc is typically installed by default. In the case it isn't, on Windows you can do `vsrepo install mvsfunc` from within `bin` folder inside VapourSynth's installation directory. On Linux it is usually installed from your distro's package manager.

#### CUDA
*(optional) this isn't required but using CUDA will speed VSGAN up tremendously*  
There are far too many ways to install CUDA, many different ways on many different operating systems. Please [search (DuckDuckGo)](https://is.gd/Z4NpYy) how to do it, thank you!

# 2. Installation
*If you get an installation error, make sure ALL dependencies are installed prior to installing VSGAN*

## a. PIP via PyPI (recommended)
Run `pip3 install vsgan` in terminal/cmd
## b. PIP via Git and GitHub
*no auto-updates with this method*
```
pip install git+https://github.com/rlaPHOENiX/VSGAN@STABLE
```
## c. Local package installation via Git
*no auto-updates with this method*
```
git clone https://github.com/rlaPHOENiX/VSGAN.git
cd vsgan
pip install .
```
## d. Local package installation via Master zip
*no auto-updates with this method*
1. Download [https://github.com/rlaPHOENiX/VSGAN/archive/master.zip](https://github.com/rlaPHOENiX/VSGAN/archive/master.zip)
2. Extract it
3. From within the extracted folder, run `pip install .` in terminal/cmd

# Done
As long as you have all dependencies installed, follow [Usage](Usage) and you should be running in no-time!