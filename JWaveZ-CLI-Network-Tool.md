## Introduction
This is simple command line tool with basic instruments for checking and managing dongle devices, as well as other nodes on network. As for now only Linux and MacOS seem to be capable of using the tool's script.

## Download
The most recent version I zipped is 1.0.3, and can be downloaded by clicking here: [jwz.tar.gz](https://github.com/rposcro/jwavez/releases/download/v1.0.3/jwz.tar.gz)

## Installation
There is no actual installation process, when downloaded, simply untar package with command like:  

`tar -xf jwz.tar.gz`  

jwz directory will be extracted which contains:
* `jwavez-net-tools.jar`    tool binaries with dependencies
* `jwz`   regular run mode of the cli network tool 
* `jwzd`   same as `jwz` but runs the cli network tool in debug (verbose) mode

## Running
There is nothing special about running the tool, in order to learn its usage, simply type:

`jwz`

If you need options specific to any command available, type:

`jwz help <command>`

Sample command to learn dongle capabilities:

`jwz info -d /dev/cu.usbmodem1421`

## Command Usages
### Include new slave device
1. Connect dongle device into your laptop, find out what the device path is.
1. Order the device to start inclusion process (in example below dongle is `/dev/cu.usbmodem1421`, and timeout `60` seconds):  
`jwz inclusion -d /dev/cu.usbmodem1421 -t 60000`  
1. Activate inclusion on the slave device to be included.
1. Wait `jwz` to confirm success and display new node's details.

### 

