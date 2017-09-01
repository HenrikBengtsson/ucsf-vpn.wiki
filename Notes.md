# Temporary Notes

These notes will eventually make it into the README or a separate INSTALL file.

## Pulse Secure

### Installing on Debian

Before trying to install Pulse on Debian, make sure that 32-bit packages are found:
```sh
dpkg --add-architecture i386
apt update
```
Then, run:
```sh
dpkg -i /tmp/Downloads/pulse-5.3R2.i386.deb
/usr/local/pulse/PulseClient.sh install_dependency_packages
dpkg -i /tmp/Downloads/pulse-5.3R2.i386.deb
```