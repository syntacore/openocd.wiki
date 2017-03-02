# Prerequisites
## Packages
You will need to install several packages to compile and run _OpenOCD_. Open a terminal window and type:
```
sudo apt-get install make libtool autoconf texinfo libusb-dev doxygen
```
# _OpenOCD_
## Clone _OpenOCD_
See http://elinux.org/Compiling_OpenOCD

Clone any available repository to working directory

`git clone -b syntacore_riscv32i --recursive https://github.com/syntacore/openocd.git openocd`

## Build OpenOCD
Go to working directory and create `Makefile`

```
./bootstrap
./configure --enable-maintainer-mode --disable-werror --enable-ftdi
```
Invoke the `make`
```
nice make -j
```
## Install _OpenOCD_
If build is successful, you can install `OpenOCD` and headers
```
sudo make install
```
To deinstall library and headers
```
sudo make uninstall
```
## OpenOCD run
Run `OpenOCD` as TCP server with selected configuration files.

For example _./tcl_ folder contains set of configuration files, using _jtagkey ftdi_ interface for _lpc2478_ board:
```
src/openocd -s ./tcl -f interface/ftdi/jtagkey.cfg -f target/lpc2478.cfg
```
After initialization _OpenOCD_ waiting for command from the network.
## _OpenOCD_ remote session
Run telnet application in other console:
```
telnet localhost 4444
```
Print `help` to show list of commands.
For example:
```
halt
arm reg
```
Enter the `shutdown` command to close remote _OpenOCD_ application.