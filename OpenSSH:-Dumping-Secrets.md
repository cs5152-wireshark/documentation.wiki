## Sample Key Dump

A sample key dump is available [here](https://github.com/cs5152-wireshark/documentation/blob/master/Key%20Dumps/ssh-decryption.txt).

## Installation

First obtain a patched version of OpenSSH [here](https://github.com/cs5152-wireshark/openssh-portable). Checkout the `wireshark` branch.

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

Most importantly you should see something approximately like this:

```
debug1: WSDUMP KEY_LEN_0 64 64
debug1: WSDUMP KEY_LEN_1 64 64
debug1: WSDUMP KEY_DUMP_0 0E69A8A4A7B81D1B87D205673C583055D9BBE06B9D5B89012E415A8022D3C903CBEA4EEB5A31360837D0426918BA307FDFA5FBEA82E813BCD531D46824FF24A7
debug1: WSDUMP KEY_DUMP_1 289A22B735A799E7C4CDFDA1A3CFD77E3B5148F6B427F9ED101763DDF7DD2C5D1CA5801E04C98451C8FD09A1A468C04C62010BA6A27CD93AD92BD6A9473EECEE
```

These are the dumped secrets necessary for Wireshark decryption.
