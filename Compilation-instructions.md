# Prerequisites

## Debian 9

Following packages are required to compile kernel with Medusa:

* fakeroot
* build-essential
* kernel-package 
* git
* bison
* flex
* libncurses-dev
* libelf-dev
* rsync
* dwarves

For Debian 9 based systems you can copy-paste the following command:

`sudo apt install fakeroot build-essential kernel-package git bison flex libncurses-dev libelf-dev rsync dwarves`

## Debian 11

Following packages are required to compile kernel with Medusa:

* fakeroot
* build-essential
* git
* bison
* flex
* libncurses-dev
* libelf-dev
* bc
* _libssl-dev_
* rsync
* dwarves

For Debian 11 (bullseye) you can copy-paste the following command:

`sudo apt install fakeroot build-essential git bison flex libncurses-dev libelf-dev bc libssl-dev rsync dwarves`

# Compilation

Run the `build.sh` script.
If you aren't going to use the kernel debugger, compile it with the `--nogdb` flag:

`./build.sh --nogdb`

## Manual compilation

Use following commands:

```
make -j <N_CORES>
sudo make modules_install 
sudo make install
```
