# How to create a Jacks context

## Prepare a GENI VM
These instructions are for CentOS 7.

1. Allocate a Xen VM on Apt (Utah aggregate) using the "Centos 7.1 64-bit" image
1. Update the VM as needed:

    ```shell
    sudo yum install -y sudo
    sudo reboot
    ```

  1. Currently on CentOS 7 on APT after doing yum update we get this error trying to reboot:

      ```
      $ sudo reboot
      Error getting authority: Error initializing authority: Error calling StartServiceByName for org.freedesktop.PolicyKit1: GDBus.Error:org.freedesktop.DBus.Error.TimedOut: Activation of org.freedesktop.PolicyKit1 timed out (g-dbus-error-quark, 20)
      Failed to start reboot.target: Connection timed out
      Failed to open /dev/initctl: No such device or address
      Failed to talk to init daemon.
      ```

  1. The fix is to do the following:

      ```
      sudo yum reinstall polkit\* power

      sudo reboot
      ```

1. Install required packages:
    ```
    sudo yum install -y git mercurial m2crypto python-dateutil \
        python-lxml pyOpenSSL xmlsec1 xmlsec1-openssl
    ```

##Install geni-lib

1. Clone the geni-lib repository

    ```shell
    hg clone https://bitbucket.org/barnstorm/geni-lib
    ```

1. Set PYTHONPATH in ~/.bashrc: Add the following line to the end of your .bashrc:

    ```shell
    cat >> ~/.bashrc << EOF
    export PYTHONPATH=~/geni-lib
    EOF
    ```

1. Source your ~/.bashrc to get that setting:

    ```shell
    source ~/.bashrc
    ```

##Install jacks-context

1. Clone the jacks-context repository

    ```
    git clone https://github.com/Jacks-GENI/jacks-context.git
    ```

##Configure jacks-context

1. Copy your portal certificate & key onto your VM in a location of your choosing
1. Create a config.py in jacks-context based on geni-lib/samples/example_config.py. See  [geni-lib configuration instructions](http://groups.geni.net/geni/wiki/HowTo/SetupGENILIB#Configuregeni-lib).

    ```
    cd jacks-context
    cp ../geni-lib/samples/example_config.py config.py
    ```

1. Edit config.py to update the following fields (the rest of the fields are not used by jacks-context):
  1. portal.cert - the location of your portal certificate
  1. portal.key - the location of your portal key, can be same file as certificate if using a combined file

##Run portal.sh
The script `portal.sh` runs `make-portal-config` followed by `jacks-context.py`.

`make-portal-config` uses `portal-template.son` as input, and adds information to it from two sources:

1. A GENI Service Registry, typically from ch.geni.net (https://ch.geni.net:8444/SR)
1. The ExoGENI Image Repository (http://geni.renci.org:15080/registry/)

This results in the file `portal-config.son`. `jacks-context.py` uses this file as input to produce a context file, `jacks-context.json`, appropriate for the GENI portal.

A basic run of `portal.sh` looks like this:

```shell
./portal.sh
```

###Expected Output

The first time you ever run portal.sh you will see verbose output from omni, including raw rspecs.

After that, the output will look like this:

```shell
$ ./portal.sh
[clemson-og] Fetched Advertisement
[gpo-og] Fetched Advertisement
[eg-rci] Fetched Advertisement
[ig-sox] Fetched Advertisement
[eg-wvn] Fetched Advertisement
[ig-nps] Fetched Advertisement

<Lots more Fetched Advertisement messages>

[pg-utah] Fetched Advertisement
[pg-wall2] Fetched Advertisement
Processing 45 advertisements
Processing complete
```