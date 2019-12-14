## Background
Our Wireshark patch currently supports SSH message dissection for unencrypted messages.

## Installation

First obtain a patched version of OpenSSH that supports unencrypted messages.  [This](./OpenSSH:-NONE-Cipher) page has setup instructions.

You'll also need a patched version of Wireshark. Our current work for SSH dissection is on [this](https://github.com/cs5152-wireshark/wireshark/tree/cs5152/ssh-dissection) branch.

## Running

Build Wireshark as normal and examine the Info tab for the dissected messages.



## Decryption
Currently, this path only attempts to dissect packets that have been sent with the `none` cipher. This means that decrypted packets sent using other ciphers will not be properly dissected. Future patches will integrate with the SSH Decryption patch in order to check if packets have been successfully decrypted regardless of the cipher used.
