# Prerequisites

Following packages are required to compile kernel with Medusa:

* fakeroot
* build-essential
* kernel-package 
* git
* bison
* flex
* libncurses-dev
* libelf-dev

For Debian-based systems you can copy-paste the following command:

`sudo apt-get install fakeroot build-essential kernel-package git bison flex libncurses-dev libelf-dev`

# Compilation

Run the `build.sh` script.
If you aren't going to use the kernel debugger, compile it with the `--nogdb` flag:

`./build.sh --nogdb`
