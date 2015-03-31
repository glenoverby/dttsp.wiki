# Installation Instructions for sdr-shell-v4 branch.

Distribution Specific Instructions

## Fedora 14

*  Install prerequisite packages  

if fedora was installed from the live cd:
>sudo yum install subversion autoconf gcc gcc-c++

>	sudo yum install libtool qt-devel liblo-devel hamlib-devel
>	sudo yum install jack-audio-connection-kit-devel 
>	sudo yum install jack-audio-connection-kit-example-clients
>	sudo yum install qjackctl alsa-util

install depenencies for dttsp:  
>		sudo yum install fftw-devel gsl-devel

install dependencies for usbsoftrock:  
>		sudo yum install libusb1-devel ncurses-devel

* Run 'qmake-qt4' to build the Makefile, then 'make' to build sdr-shell.

* Add yourself to the audio and jackusers groups in /etc/group.

* Configure udev to set usbsoftrock permissions (see below)

## Ubuntu 10.10

* From a live CD installation of Ubuntu, Xubuntu or lubuntu, install

Packages needed to build dttsp:
>sudo apt-get install automake build-essential subversion 
>sudo apt-get install libfftw3-dev jackd2 libjack-jackd2-dev
>sudo apt-get install liblo-dev libgsl0-dev

When installing jack, answer 'yes' to the question about setting up
real-time priorities.

Packages needed to build usbsoftrock:
>sudo apt-get install libusb++-dev libncurses5-dev

Packages needed to build sdr-shell:
>sudo apt-get install qt4-qmake libqt4-dev 
>sudo apt-get install libhamlib++-dev pkg-config 

* Run 'qmake-qt4' to build the Makefile, then 'make' to build sdr-shell.

* Add yourself to the audio and video groups in /etc/group.

>sudo usermod -G audio -a <user>
>sudo usermod -G video -a <user>

* If you did not answer 'yes' to the jack installation question about
real-time priorities, you may reconfigure it for real-time priorities with:

>sudo dpkg-reconfigure -p high jackd

* Configure udev to set usbsoftrock permissions (see below)

## All Linux Systems

The following udev rules works well to allow the group softrock to use
usbsoftrock without root privileges. You can put it in /etc/udev/rules.d
and call it softrock.rules.

Fedora 9:
>	BUS=="usb", ACTION=="add", SSSYSFS{idVendor}=="16c0", SYSFS{idProduct}=="05dc",MODE="660", GROUP="softrock"

Fedora 12+, openSUSE 11+, Ubuntu 9.10+ needs 
>SUBSYSTEM=="usb", ACTION=="add", ATTR{idVendor}=="16c0",
>ATTR{idProduct}=="05dc", MODE="0660", GROUP="admin", SYMLINK="softrock"

the group "softrock" must exist in /etc/group, or substitute another group
name.

Use jack_metro, a metronome, to figure out which ports are your speakers, etc.

## OSX

Sdr-shell was once buildable for OSX, and may still be.
