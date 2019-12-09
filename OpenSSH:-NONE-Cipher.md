## Background
To test the Wireshark SSH Dissection without encryption, a server can be set up using a patched version of SSH that supports a NONE cipher.

## Installation

First obtain a patched version of OpenSSH [here](https://github.com/cs5152-wireshark/openssh-portable). Checkout the `none-cipher` branch. The patch allows OpenSSH support of the NONE cipher.

### Building
Going through the normal build process for OpenSSH is fine.

1. `./configure --prefix=/path/to/install/` (setups build)
2. `make` (builds)
3. `make install` (`sudo make install` may be necessary if you use a path you don't have access to)


## Running OpenSSH

To run the modified version of OpenSSH use the following flag:
-c NONE

This allows the server to run using the NONE cipher.


