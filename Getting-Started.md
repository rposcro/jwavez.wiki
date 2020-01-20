## Serial vs Core API
Z-wave protocol is radio communication protocol between automation devices (nodes) in a network. There are many different command classes like alarms, switch actions, scene activation, node associations, etc, JWaveZ Core API was created to support command exchange between dongle z-wave controller and other devices on a network.

On the market there are many different z-wave dedicated controllers, they may be offered as integrated tablet like devices controlling z-wave network with user friendly interfaces. For 3rd party controller applications run on PC (like broadly known openHAB), it is necessary to use a gateway to enable z-wave communication from/to PC host. Extension devices like this provide controller's functionality which is available for host applications, they are called **dongles**. Dongles usually look like pendrive and communicate with host PC using USB ports, this is where serial z-wave protocol is necessary. Despite the fact that there are certain similarities, there is clear distinction between serial and core z-wave APIs, first is used between host PC and dongle, while second when nodes in network communicate between each other. Serial API defines multiple commands, some of them are used to manipulate dongle device itself, and others to wrap z-wave core commands to be delivered to another device on the network.

## Serial API
### Introduction
This is beyond the scope of this document to describe serial API in deep details, however some basic information need to be introduced before usage examples are presented. Depending on action command requested there are some typical communication scenarios possible:
* Host sends request frame to dongle, dongle answers with response frame.
* Host sends request frame to dongle, dongle answers with response frame, but after requested action execution comes back with a callback frame.
* Dongle sends request frame triggered by communication received from other nodes on network.

Serial JWaveZ library covers multiple but not all serial commands, check these packages to find more on supported commands:
`com.rposcro.jwavez.serial.frames.requests`
`com.rposcro.jwavez.serial.frames.responses`
`com.rposcro.jwavez.serial.frames.callbacks`

### Controllers



 