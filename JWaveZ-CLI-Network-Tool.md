## Introduction
This is simple command line tool with basic instruments for checking and managing dongle devices, as well as other nodes on network. As for now only Linux and MacOS seem to be capable of using the tool's script.

## Download
The most recent version I zipped is 1.0.3, and can be downloaded by clicking here: [jwz.tar.gz](https://github.com/rposcro/jwavez/releases/download/v1.0.3/jwz.tar.gz)

## Installation
There is no actual installation process, when downloaded, simply untar package with command like:  

`tar -xf jwz.tar.gz`  

jwz directory should contain:
* `jwavez-net-tools.jar`    tool binaries with dependencies
* `jwz`   regular run script of the cli network tool 
* `jwzd`   same as `jwz` but runs the cli network tool in debug (verbose) mode

## Running
To print usage page, simply type:

`jwz`

If you need a help on options specific to any command available, type:

`jwz help <command>`

Sample command to learn dongle capabilities:

`jwz info -d /dev/cu.usbmodem1421`

## Sample Useful Usages
### Include new slave device
1. Connect dongle device into your laptop, find out what the device path is.
1. Order your dongle to start inclusion process (dongle device used in this example is `/dev/cu.usbmodem1421`,  timeout `60` seconds):  
`jwz inclusion -d /dev/cu.usbmodem1421 -t 60000`  
1. Activate inclusion on your slave device, check users guide of the device for details, different devices and manufactures use different pairing activation actions. It may be dedicated button, power on/off sequence, etc.
1. Wait `jwz` to confirm success and to display new node's details.

### Include dongle as secondary SIS controller
This is a scenario when you want one chosen dongle to serve as primary SUC (static) controller. In such configuration SUC dongle serves as stationary interface for host based controller application, while secondary will be remote and used for network management like adding new nodes, checking network health, etc. Unlike primary, secondary dongle doesn't need to be active all the time, just when it is necessary. Secondary dongle inclusion is done by activating learn mode on it.
1. Connect both dongles in to your laptop and learn their system decive path. Let's say dongle dedicated to become a primary SUC is `/dev/cu.usbmodem1411`, and secondary one is `/dev/cu.usbmodem1421`.
1. Set up primary dongle as SUC:  
`jwz suc -d /dev/cu.usbmodem1411 -st`  
1. It's good to confirm success so:  
`jwz info -d /dev/cu.usbmodem1411`
1. Now it's time for adding secondary into primary's network. This, and the very next step have be executed without significant delay between them. First order primary to start inclusion:  
`jwz inclusion -d /dev/cu.usbmodem1411 -t 60000`  
1. And quickly request secondary to learn network:  
`jwz learn -d /dev/cu.usbmodem1421 -t 5000 -s`  
1. Check information on the secondary dongle:  
`jwz info -d /dev/cu.usbmodem1421`
1. Checkout points for secondary:
   * Network id must match SUC's network id
   * 'Is secondary' flag says `false`
   * SUC flag says `false`
   * SIS flag says `true`
   * SUC node id is `0x01`

### Reset dongle to factory defaults
**Note! Be careful with this**, think not twice, but even ten times before doing it! If you reset dongle used as the primary controller, your entire network will has to be reconfigured. On the other hand, it can be very useful command, when you learn or try different options at the very initial stage of your new network setup.  
Mandatory option `-iamsure` is enforced in order to limit possibility of accidental damage:  
`jwz purge -d /dev/cu.usbmodem1421 -iamsure`
