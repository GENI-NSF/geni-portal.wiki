# How to create a Jacks context

## Prepare a GENI VM
These instructions are for CentOS 7.

1. Allocate a Xen VM on Apt (Utah aggregate) using the "Centos 7.1 64-bit" image. Here is a sample RSpec:

    ```xml
    <rspec xmlns="http://www.geni.net/resources/rspec/3"
           xmlns:emulab="http://www.protogeni.net/resources/rspec/ext/emulab/1"
           xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
           xsi:schemaLocation="http://www.geni.net/resources/rspec/3 http://www.geni.net/resources/rspec/3/request.xsd"
           type="request">
      <node client_id="jacks"
            component_manager_id="urn:publicid:IDN+apt.emulab.net+authority+cm">
        <sliver_type name="default-vm">
          <disk_image name="urn:publicid:IDN+apt.emulab.net+image+emulab-ops:CENTOS71-64-STD"/>
          <emulab:xen cores="4" ram="4096"/>
        </sliver_type>
      </node>
    </rspec>
    ```

1. Update the VM as needed:

    ```
    sudo yum update -y
    sudo reboot
    ```

1. Install required packages:

    ```
    sudo yum install -y git mercurial python-lxml python-requests
    ```

    geni-lib requires a newer version of cryptography, so install that
    via pip:

    ```
    sudo yum install -y epel-release
    sudo yum install -y python-pip python-devel libffi-devel
    sudo pip install cryptography
    ```

## Install geni-lib

1. Clone the geni-lib repository

    ```
    hg clone https://bitbucket.org/barnstorm/geni-lib
    ```

1. Set PYTHONPATH in ~/.bashrc: Add the following line to the end of your .bashrc:

    ```
    cat >> ~/.bashrc << EOF
    export PYTHONPATH=~/geni-lib
    EOF
    ```

1. Source your ~/.bashrc to get that setting:

    ```
    source ~/.bashrc
    ```

## Install jacks-context

1. Clone the jacks-context repository

    ```
    git clone https://github.com/Jacks-GENI/jacks-context.git
    ```

## Configure jacks-context

1. Copy your portal certificate & key onto your VM in a location of your choosing
1. Create a config.py in jacks-context based on geni-lib/samples/example_config.py. See  [geni-lib configuration instructions](http://groups.geni.net/geni/wiki/HowTo/SetupGENILIB#Configuregeni-lib).

    ```
    cd jacks-context
    cp ../geni-lib/samples/example_config.py config.py
    ```

1. Edit config.py to update the following fields (the rest of the fields are not used by jacks-context):
  1. portal.cert - the location of your portal certificate
  1. portal.key - the location of your portal key, can be same file as certificate if using a combined file
  1. Remove the `default=True` argument from the `context.addUser` call

## Run portal.sh
The script `portal.sh` runs `make-portal-config` followed by `jacks-context.py`.

`make-portal-config` uses `portal-template.son` as input, and adds information to it from two sources:

1. A GENI Service Registry, typically from ch.geni.net (https://ch.geni.net:8444/SR)
1. The ExoGENI Image Repository (http://geni.renci.org:15080/registry/)

This results in the file `portal-config.son`. `jacks-context.py` uses this file as input to produce a context file, `jacks-context.json`, appropriate for the GENI portal.

A basic run of `portal.sh` looks like this:

```
./portal.sh
```

### Expected Output

The output should look like this:

```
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
Processing 46 advertisements
Processing complete
```
