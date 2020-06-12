# Yocto 2.1 for TPC71WN10PA

## Contents

- [Prerequisites](#Prerequisites)
  - [Host Setup](#host-setup)
- [Quick Start](#quick-start)
- [Build Package](#buld-package)

---

## Prerequisites

### Host Setup

- Build environment ([Yocto project supported distributions](https://www.yoctoproject.org/docs/current/ref-manual/ref-manual.html#detailed-supported-distros)): 
  - VirtualBox + Ubuntu 16.04 x86_64
    - Host packages for Ubuntu
      - **Essentials:** Packages needed to build an image on a headless system:
      ```
        $ sudo apt-get install gawk wget git-core diffstat unzip texinfo gcc-multilib \
        build-essential chrpath socat cpio python3 python3-pip python3-pexpect \
        xz-utils debianutils iputils-ping python3-git python3-jinja2 libegl1-mesa libsdl1.2-dev \
        pylint3 xterm
      ```
      - **Documentation:** Packages needed if you are going to build out the Yocto Project documentation manuals:
      ```
        $ sudo apt-get install make xsltproc docbook-utils fop dblatex xmlto                   
      ```


## Quick Start 

0. Host setup (ex: VirtualBox + Ubuntu 16.04 x86_64)

  ```
    $ sudo apt-update -y && apt-get install -y gawk wget git-core diffstat unzip texinfo gcc-multilib \
    build-essential chrpath socat cpio python3 python3-pip python3-pexpect \
    xz-utils debianutils iputils-ping python3-git python3-jinja2 libegl1-mesa libsdl1.2-dev \
    pylint3 xterm
    $ sudo apt-get install -y make xsltproc docbook-utils fop dblatex xmlto vim 
  ```

1. Fetch source from github. 

```
$ git clone -b project/tpc71wn10pa https://github.com/advantechralph/yocto.git
```

2. Configure working directory (sstate-cache, tmp, and downloads).  

```
$ YOCTO_WORK_DIR=/root/imx-linux-krogoth make prepare
```

3. Build Yocto QT5 image (fsl-image-qt5)

```
$ make buildqt5
```


## Build Pacage     

- [Gitub Link](https://github.com/advantechralph/yocto/tree/project/tpc71wn10pa)

### Package include: 

- Makefiles
  - Set up the Yocto directories(sstate-cache, tmp, and downloads). 
  - Rules to fetch repo and synchronize the Yocto meta layers source by manifest. 
  - Rules to create the Yocto images, ex: core-image-minimal, fsl-image-qt5 and etc. 

- BSP scripts
  - Script to write boot loader, kernel image and root file system to SD card.
  - Script to write images to eMMC. 

Build package file structure: 

```
  ├── build                              # Yocto project building folder
  ├── default.xml                        # xml manifest 
  ├── fsl-setup-release.sh
  ├── include                            # included makefiles
  ├── macro.mk                           # global parameters for makefile
  ├── Makefile                           # Makefile for make target
  ├── README-IMXBSP
  ├── setup-environment
  └── yocto.build.mk

```

After 'make prepare': 

```
  ├── build
  │   ├── bin                            # repo tool
  │   │   ├── docs
  │   │   ├── hooks
  │   │   ├── subcmds
  │   │   └── tests
  │   │       └── fixtures
  │   └── yocto                          # Yocto project folder
  │       ├── build.imx6dltpc71wn10pa    # Yocto build folder
  │       │   ├── cache
  │       │   ├── conf
  │       │   └── workdir 
  │       ├── sources                    # meta layers folder
  │       │   ├── base
  │       │   ├── meta-advantech
  │       │   ├── meta-browser
  │       │   ├── meta-fsl-arm
  │       │   ├── meta-fsl-arm-extra
  │       │   ├── meta-fsl-bsp-release
  │       │   ├── meta-fsl-demos
  │       │   ├── meta-openembedded
  │       │   ├── meta-qt5
  │       │   ├── meta-tpc71wn10pa
  │       │   └── poky
  │       └── tpc71wn10pa               # build package
  │           └── include
  ├── default.xml                   
  ├── fsl-setup-release.sh
  ├── include                       
  ├── macro.mk                      
  ├── Makefile                      
  ├── README-IMXBSP
  ├── setup-environment
  └── yocto.build.mk     
             
```

## Developing guide

If you don't want to use the 'make' to run 'bitbake' image build, you can follow the steps as below 
to run 'bitbake' and yocto project's tools by manual. 

**important**: please done for quick start 1 and 2. 

Set up environment variables
```
$ cd build/yocto
$ source setup-environment build.imx6dltpc71wn10pa
```

list versions

```
$ bitbake -s
```

Build core-image-minimal

```
$ bitbake core-image-minimal
```

Use devtool to modify u-boot

```
$ devtool modify u-boot-imx 
$ cd workspace/sources/u-boot-imx
```


