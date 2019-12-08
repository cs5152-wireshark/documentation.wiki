## Prerequisites

* A key file containing the session keys for an SSH session in the following format:

    ```
    debug1: WSDUMP KEY_LEN_0 64 64
    debug1: WSDUMP KEY_LEN_1 64 64
    debug1: WSDUMP KEY_DUMP_0 0E69A8A4A7B81D1B87D205673C583055D9BBE06B9D5B89012E415A8022D3C903CBEA4EEB5A31360837D0426918BA307FDFA5FBEA82E813BCD531D46824FF24A7
    debug1: WSDUMP KEY_DUMP_1 289A22B735A799E7C4CDFDA1A3CFD77E3B5148F6B427F9ED101763DDF7DD2C5D1CA5801E04C98451C8FD09A1A468C04C62010BA6A27CD93AD92BD6A9473EECEE
    ```

    `debug1: ` is irrelevant. Any phrase like `hotdogs: ` will work. Note that the space between `:` and `WSDUMP` is required.

* A patched version of Wireshark. Our current work lives [here](https://github.com/cs5152-wireshark/wireshark/pull/1).

## Setup

Currently, the easiest way to obtain the session keys for an SSH session is our patched version of OpenSSH.

You can find instructions on setup [here](./OpenSSH:-Dumping-Secrets).

## Decryption

Run Wireshark on an SSH as normal. You should now see an additional frame displaying decrypted data as well as some additional metadata.

A sample pcap is available [here](https://github.com/cs5152-wireshark/documentation/blob/master/Packet%20Captures/ssh-decryption.pcapng).


