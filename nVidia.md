## Setups

|     Distro     |      Kernel      |   Driver   |    CUDA    |    cuDNN   |   PyTorch   | bumblebee + bbswitch |   status   |
| -------------- | ---------------- | ---------- | -----------| ---------- | ----------- | -------------------- | ---------- |
| mint    18.3   | 4.15.18          | 396.54     | 9.1        |            |             |  yes                 |    OK      |
| manjaro 19.0.2 | 5.4.28           | 430.64     | 10.1.243-2 | 7.6.5.32-4 |             |  yes                 |    OK      |
| manjaro 20.1.1 | 5.4.67           | 440.100    | 10.2.89-5  | 7.6.5.32-4 | 1.6.0       |  no                  | OK (active)|
 
- [CUDA + driver compatibility](https://docs.nvidia.com/deploy/cuda-compatibility/index.html#binary-compatibility__table-toolkit-driver)
- [cuDNN support](https://docs.nvidia.com/deeplearning/sdk/cudnn-support-matrix/index.html)

## Installation

### Arch
- out-of-the-box: `sudo mhwd -a pci nonfree 0300`
- list available drivers: `sudo mhwd -l --pci`
- install specific driver: `sudo mhwd -i pci <driver>`
- install [CUDA](https://archive.archlinux.org/packages/c/cuda/) + [cuDNN](https://archive.archlinux.org/packages/c/cudnn/) from archive
- verify cuDNN installation: `cat $(whereis cudnn.h | awk '{print $2}') | grep CUDNN_MAJOR -C 2`

### Debian
- driver: driver manager
- [CUDA](https://developer.nvidia.com/cuda-downloads): use runfile
- [cuDNN](http://docs.nvidia.com/deeplearning/sdk/cudnn-install/index.html#installlinux-tar)