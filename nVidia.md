## Setups

| Distro         | Kernel           | Driver     | CUDA        | cuDNN      | PyTorch     | bumblebee + bbswitch | status      |
| -------------- | ---------------- | ---------- | ----------- | ---------- | ----------- | -------------------- | ----------  |
| mint    18.3   | 4.15.18          | 396.54     | 9.1         |            |             | yes                  | OK          |
| manjaro 19.0.2 | 5.4.28           | 430.64     | 10.1.243-2  | 7.6.5.32-4 |             | yes                  | OK          |
| manjaro 20.1.2 | 5.4.72           | 440.100    | 10.2.89-5   | 7.6.5.32-4 | 1.6.0       | no                   | OK (active) |

## Installation

- [CUDA + driver compatibility](https://docs.nvidia.com/deploy/cuda-compatibility/index.html#binary-compatibility__table-toolkit-driver)
- [cuDNN support](https://docs.nvidia.com/deeplearning/sdk/cudnn-support-matrix/index.html)

### Arch
- out-of-the-box: `sudo mhwd -a pci nonfree 0300`
- list available drivers: `sudo mhwd -l --pci`
- install specific driver: `sudo mhwd -i pci <driver>`
- install [CUDA](https://archive.archlinux.org/packages/c/cuda/) + [cuDNN](https://archive.archlinux.org/packages/c/cudnn/)
- verify cuDNN installation: `cat $(whereis cudnn.h | awk '{print $2}') | grep CUDNN_MAJOR -C 2`

### Debian
- driver: driver manager
- [CUDA](https://developer.nvidia.com/cuda-downloads): use runfile
- [cuDNN](http://docs.nvidia.com/deeplearning/sdk/cudnn-install/index.html#installlinux-tar)

## Old (debian)

- If there are problems with input, run `sudo apt install xserver-xorg-input-all`
- [Bumblebee on Ubuntu 16.04 LTS](https://lenovolinux.blogspot.com/2016/05/bumblebee-on-lenovo-t440p-nvidia-gt.html)
- [Install NVIDIA Driver and CUDA](https://gist.github.com/wangruohui/df039f0dc434d6486f5d4d098aa52d07)

```bash
# Adding ppa and installing bumblebee + nvidia-$1
sudo add-apt-repository ppa:graphics-drivers/ppa
sudo apt update
sudo apt-get remove xserver-xorg-video-nouveau
sudo apt install bumblebee bumblebee-nvidia
sudo apt install nvidia-modprobe nvidia-$1 libcuda1-$1

# Blacklisting to /etc/modprobe.d/bumblebee.conf
x="# <ver>\n"
x+="blacklist nvidia-<ver>\n"
x+="blacklist nvidia-<ver>-updates\n"
x+="blacklist nvidia-experimental-<ver>"
sudo echo -e $x | sed 's/<ver>/'"$1"'/g' >> /etc/modprobe.d/bumblebee.conf

# Writing bumblebee conf
sed 's/<ver>/'"$1"'/g' bumblebee.conf.skel > /etc/bumblebee/bumblebee.conf

# Updating alternatives
# choose mesa
sudo update-alternatives --config i386-linux-gnu_gl_conf
# choose mesa
sudo update-alternatives --config x86_64-linux-gnu_egl_conf
# choose nvidia-<ver>-prime
sudo update-alternatives --config x86_64-linux-gnu_gl_conf

# Writing grub conf
sed -i.orig 's/GRUB_CMDLINE_LINUX=""/GRUB_CMDLINE_LINUX="nogpumanager"/g' /etc/default/grub
sudo update-grub

# Reconfiguring bbswitch-dkms and nvidia-$1
sudo dpkg-reconfigure bbswitch-dkms
sudo dpkg-reconfigure nvidia-$1
```

```
# Configuration file for Bumblebee. Values should **not** be put between quotes

## Server options. Any change made in this section will need a server restart
# to take effect.
[bumblebeed]
# The secondary Xorg server DISPLAY number
VirtualDisplay=:8
# Should the unused Xorg server be kept running? Set this to true if waiting
# for X to be ready is too long and don't need power management at all.
KeepUnusedXServer=false
# The name of the Bumbleblee server group name (GID name)
ServerGroup=bumblebee
# Card power state at exit. Set to false if the card shoud be ON when Bumblebee
# server exits.
TurnCardOffAtExit=false
# The default behavior of '-f' option on optirun. If set to "true", '-f' will
# be ignored.
NoEcoModeOverride=false
# The Driver used by Bumblebee server. If this value is not set (or empty),
# auto-detection is performed. The available drivers are nvidia and nouveau
# (See also the driver-specific sections below)
Driver=nvidia
# Directory with a dummy config file to pass as a -configdir to secondary X
XorgConfDir=/etc/bumblebee/xorg.conf.d

## Client options. Will take effect on the next optirun executed.
[optirun]
# Acceleration/ rendering bridge, possible values are auto, virtualgl and
# primus.
Bridge=auto
# The method used for VirtualGL to transport frames between X servers.
# Possible values are proxy, jpeg, rgb, xv and yuv.
VGLTransport=proxy
# List of paths which are searched for the primus libGL.so.1 when using
# the primus bridge
PrimusLibraryPath=/usr/lib/x86_64-linux-gnu/primus:/usr/lib/i386-linux-gnu/primus
# Should the program run under optirun even if Bumblebee server or nvidia card
# is not available?
AllowFallbackToIGC=false


# Driver-specific settings are grouped under [driver-NAME]. The sections are
# parsed if the Driver setting in [bumblebeed] is set to NAME (or if auto-
# detection resolves to NAME).
# PMMethod: method to use for saving power by disabling the nvidia card, valid
# values are: auto - automatically detect which PM method to use
#         bbswitch - new in BB 3, recommended if available
#       switcheroo - vga_switcheroo method, use at your own risk
#             none - disable PM completely
# https://github.com/Bumblebee-Project/Bumblebee/wiki/Comparison-of-PM-methods

## Section with nvidia driver specific options, only parsed if Driver=nvidia
[driver-nvidia]
# Module name to load, defaults to Driver if empty or unset
KernelDriver=nvidia_<ver>
PMMethod=bbswitch
# colon-separated path to the nvidia libraries
LibraryPath=/usr/lib/nvidia-<ver>:/usr/lib32/nvidia-<ver>
# comma-separated path of the directory containing nvidia_drv.so and the
# default Xorg modules path
XorgModulePath=/usr/lib/nvidia-<ver>/xorg,/usr/lib/xorg/modules
XorgConfFile=/etc/bumblebee/xorg.conf.nvidia

## Section with nouveau driver specific options, only parsed if Driver=nouveau
[driver-nouveau]
KernelDriver=nouveau
PMMethod=bbswitch
XorgConfFile=/etc/bumblebee/xorg.conf.nouveau
```
