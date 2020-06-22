# Yocto 2.1 for TPC71WN10PA

## Contents

- [Prerequisites](#Prerequisites)
- [Quick Start](#quick-start)
- [Write image to SD Card](#write-image-to-sd-card)
- [Write image to eMMC on device](#write-image-to-emmc-on-device)
- [Build Package](#build-package)
- [Yocto Tools](#yocto-tools)

---

## Prerequisites

### Host Machine

  MacOS and Windows 10 install VirtualBox virtual machine and run Ubuntu 16.04 64-bit OS. Or run native
  Ubuntu 16.04 on x86 64-bit.  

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

The quick start example is based on Ubuntu 16.04 x86_64 on VirtualBox virtual machine. 
It includes the packages needed to install on Ubuntu 16.04 and fetch build package on 
Github. After done for prerequisites, make image by makefile script. 

  ### Host setup

  ```
    $ sudo apt-get update -y && apt-get install -y gawk wget git-core diffstat unzip texinfo gcc-multilib \
    build-essential chrpath socat cpio python3 python3-pip python3-pexpect \
    xz-utils debianutils iputils-ping python3-git python3-jinja2 libegl1-mesa libsdl1.2-dev \
    pylint3 xterm
    $ sudo apt-get install -y make xsltproc docbook-utils fop dblatex xmlto vim 
  ```

  ### Fetch source from github. 
  
  - config git: 

  ```
    $ git config --global user.name "<Your-Name>"
    $ git config --global user.email "<Your-Mail-Address>"
    $ git config --global core.editor vim
  ```  

  - clone source: 

  ```
    $ git clone -b project/tpc71wn10pa https://github.com/advantechralph/yocto.git
  ```

  ### Configure working directory (sstate-cache, tmp, and downloads).  

  ```
    $ YOCTO_WORK_DIR=/root/imx-linux-krogoth make prepare
  ```

  ### Build NXP (Freescale) Yocto QT5 image (fsl-image-qt5)

  ```
  $ make buildqt5
  ```

## Write image to SD Card

After you build fsl-image-qt5 image, you can run `make sdcardqt5` and follow the prompt 
to write image to write image to SD card. 

## Write image to eMMC on device

**Preparation:** Check if the TPC-71W gets IP address by DHCP and you can PING to it. The script will write image to eMMC by ssh connection. 

After you build fsl-image-qt5 image, you can run `make emmcqt5` and follow the prompt 
to write image to eMMC.

**Important:** Make sure device boot from SD card image and then run the command previous mentioned. 

## Build Package     

- [Package Gitub Link](https://github.com/advantechralph/yocto/tree/project/tpc71wn10pa)

- Package include: 

  - Makefiles
    - Set up the Yocto directories(sstate-cache, tmp, and downloads). 
    - Rules to fetch repo and synchronize the Yocto meta layers source by manifest. 
    - Rules to create the Yocto images, ex: core-image-minimal, fsl-image-qt5 and etc. 

  - BSP scripts
    - Script to write boot loader, kernel image and root file system to SD card.
    - Script to write images to eMMC. 

- Build package file structure:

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

- Package file structure after run 'make prepare':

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


## Yocto Tools

0. Done for "Host setup", "Fetch source from github", and "Configure working directory" sections in Quick Start. 

1. Set up environment variables
   ```
     $ cd build/yocto
     $ source setup-environment build.imx6dltpc71wn10pa
   ```

2. Bitbake
   
   - list versions

   ```
     $ bitbake -s
   ```

   - Build images

   ```
     $ bitbake fsl-image-qt5 
       or 
     $ bitbake core-image-minimal
   ```

3. devtool

   - Modify package source and create patches. 

     1. Create current source into workspace

        ```
          $ devtool modify u-boot-imx
          $ cd workspace/sources/u-boot-imx

          # Done some modification...
       
          $ cd -                         # back to build.imx6dltpc71wn10pa
          $ bitbake u-boot-imx           # test build for modification

        ```

     2. After modify source in `u-boot-imx`, run git add and commit for branch `devtool`. 

        ```
          $ git add .; git commit . -m "add some comment here..."; 
        ```
     3. Update recipe to layer foler. 
     
        ```
          $ yocto-layer create test 12                          # create a test layer

          New layer created in meta-test.

          Don't forget to add it to your BBLAYERS (for details see meta-test/README).

          $ devtool update-recipe -a meta-test u-boot-imx      # all patches will be located in meta-test
        ```


