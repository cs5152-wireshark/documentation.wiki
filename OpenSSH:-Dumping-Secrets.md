## Installation

First obtain a patched version of OpenSSH [here](https://github.com/cs5152-wireshark/openssh-portable/tree/rockon999/add-newkeys-dump). Checkout the `rockon999/add-newkeys-dump` branch.

### Building

1. `./configure --prefix=/path/to/install/` (setups build)
2. `make` (builds)
3. `make install` (`sudo make install` may be necessary if you use a path you don't have access to)

## Configuration

In your `ssh_config` file (usually found in `/path/to/install/etc/ssh_config`) add the following line at the _root level_:

`LogLevel DEBUG3`

This will ensure openssh prints all relevant debugging information for Wireshark (or our current script).

## Running OpenSSH

To run the modified version of OpenSSH use the following base:

`./path/to/install/bin/ssh -E /path/to/your_debug_dump_file.txt`

And append your usual SSH options. You can choose any valid file path for `your_debug_dump_file.txt`.

If you open `/path/to/your_debug_dump_file.txt` after running the patched ssh you should see lots of debugging information similar to this:

```
debug1: Connection established.
debug1: identity file /home/$user/.ssh/id_rsa type 0
debug1: Local version string SSH-2.0-OpenSSH_8.0
debug1: Remote protocol version 2.0, remote software version OpenSSH_8.0
debug1: match: OpenSSH_8.0 pat OpenSSH* compat 0x04000000
debug2: fd 4 setting O_NONBLOCK
debug1: Authenticating to IP_ADDRESS as '$remote_user'
debug3: hostkeys_foreach: reading file "/home/$user/.ssh/known_hosts"
```


