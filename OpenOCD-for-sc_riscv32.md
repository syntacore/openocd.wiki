# Prerequisites
## Packages
You will need to install several packages to compile and run _OpenOCD_. Open a terminal window and type:
```
sudo apt-get install make libtool autoconf texinfo libusb-dev doxygen
```
# _OpenOCD_
## Clone _OpenOCD_
Clone any available repository to working directory

~~~sh
git clone -b syntacore_riscv32i --recursive https://github.com/syntacore/openocd.git
~~~

## Build OpenOCD
See http://elinux.org/Compiling_OpenOCD

### Invoke `bootstrap` script
~~~sh
./bootstrap
~~~

### Configure build
~~~sh
./configure --enable-maintainer-mode --disable-werror --enable-ftdi
~~~

For other configuration options see
~~~sh
./configure --help
~~~

Also check configuration of `jimtcl`, especially list of `--with-ext=""`.

### Invoke the `make`

~~~sh
touch src/openocd.c && time nice make -j
~~~

Call of `touch src/openocd.c` updates `openocd` banner by git-based version and build timestamp:
~~~
$ src/openocd --version
Open On-Chip Debugger 0.10.0+dev-00920-g98813c7 (2017-08-22-18:02)
Licensed under GNU GPL v2
For bug reports, read
	http://openocd.org/doc/doxygen/bugs.html
~~~

## Install _OpenOCD_
If build is successful, you can install `OpenOCD` and headers

~~~sh
sudo make install
~~~
To deinstall library and headers

~~~sh
sudo make uninstall
~~~

## OpenOCD run
Run `OpenOCD` as TCP server with selected configuration files (even without install).

Use _sudo_ if policy for your USB device is not configured.

For example _./tcl_ folder contains set of configuration files, using _olimex-arm-usb-ocd_ interface for _syntacore_riscv32i_ 2 TAPs target:

~~~sh
sudo src/openocd -f tcl/interface/ftdi/olimex-arm-usb-ocd.cfg -f tcl/target/syntacore_riscv32i_2tap.cfg |& tee ocd.log
~~~
After initialization _OpenOCD_ waiting for command from the network.

## _OpenOCD_ remote session
Run telnet application in other console:

~~~sh
telnet localhost 4444
~~~

Print `help` to show list of commands.
For example:

~~~ tcl
# show targets (usually last configured target is current core)
targets

# set core #0 as current core (usually for multicore configuration all but #0 cores are in parking state)
targets sc_rv32i0.cpu

# halt core (debug mode state)
halt

# load some elf image to memory
load_image /home/tools32i/test/scr5-baremetal-example/build/scr-test.elf

# resume execution from elf start address
resume 0x200

# halt core (if you need to examine registers or memory)
halt

# shutdown openocd server
shutdown
~~~
