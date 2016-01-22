# How to create a Jacks context

## Prepare a GENI VM
These instructions are for CentOS 7.

1. Allocate a Xen VM on Apt (Utah aggregate) using the "Centos 7.1 64-bit" image
2. Update the VM as needed:

    ```shell
    sudo yum install -y sudo
    sudo reboot
    ```

3. Install required packages:
    ```
    sudo yum install -y git mercurial m2crypto python-dateutil \
        python-lxml pyOpenSSL xmlsec1 xmlsec1-openssl
    ```

