# Pulse Secure - Temporary Notes

These notes will eventually make it into the README or a separate INSTALL file.

## Running
To launching the Pulse Secure GUI from the command line, use:
```sh
export PATH="/usr/local/pulse:${PATH}"
export LD_LIBRARY_PATH="/usr/local/pulse:${LD_LIBRARY_PATH}"
pulseUi
```

## Installation

### Installing on Debian

Before trying to install Pulse on Debian, make sure that 32-bit packages are found:
```sh
dpkg --add-architecture i386
apt update
```
and validate the correctness of the downloaded file:
```sh
$ md5sum pulse-5.3R2.i386.deb
a787628f87887b173bd7999aaefe0532  pulse-5.3R2.i386.deb
```

Then, run:
```sh
dpkg -i pulse-5.3R2.i386.deb
/usr/local/pulse/PulseClient.sh install_dependency_packages
dpkg -i pulse-5.3R2.i386.deb
```

All Pulse software and libraries are installed in `/usr/local/pulse/`;
```sh
$ cat /usr/local/pulse/version.txt
Version: 5.3R2
Build Number: 422
```
File checksums:
```r
md5sum /usr/local/pulse/*
md5sum: /usr/local/pulse/html: Is a directory
469339cd4657f30ae25e750b37d3ee25  /usr/local/pulse/libpulseui.so
04951d1ad6cf8755ba6cc6c8c8218a8f  /usr/local/pulse/libpulseui.so_centos_6
80326d084f663a819fc34ad7a019b2d2  /usr/local/pulse/libpulseui.so_centos_7
d79df1b639f7528689080de743117a35  /usr/local/pulse/postinstall.log
f1e13d9720aae0c034b09d0a4547555f  /usr/local/pulse/PulseClient.sh
a03ffbd199ddc62ed5a458b7821e559a  /usr/local/pulse/pulsediag
7b2a2f902fea218f73d479b05babe7b6  /usr/local/pulse/pulsesvc
012116af743dae9d119c5f99c71bc1c1  /usr/local/pulse/pulse.tgz
1c52b5112a408d28f96da26e7e21e2e6  /usr/local/pulse/pulseUi
1e1145d748139492bc953c405d4e3d0f  /usr/local/pulse/pulseUi_centos_6
646f2b02f992e9f3f9e7915552c7e65b  /usr/local/pulse/pulseUi_centos_7
262d13d3f5d5cee5686de36b8b05d2f6  /usr/local/pulse/pulseutil
a0c9489aaee4d7df935c7b7a8d90b6a9  /usr/local/pulse/README
8a4da1b467ecabcadc2c19a9e59c5913  /usr/local/pulse/version.txt
```

