## Z-Wave Network
Z-Wave network is formed of a set of devices (nodes) configured to communicate within same Z-Wave domain. At the highest level, devices within the network are categorised as slaves or controllers. Slave category include devices like sensors, buttons, switches, etc., while controllers are the central point of each Z-Wave network holding information about other nodes, know how to route messages, keep network configuration, etc. Controller may be a complex device integrated with user friendly interface like tablets, or so called **dongle**, usually small USB device acting as a gateway between Z-Wave network and host PC running controller application. 

Z-Wave as such is a radio based communication protocol between automation devices (nodes) in common network. Node on the network talk to each other using _Z-Wave application commands_ defined as part of the protocol's specification. JWaveZ library is dedicated for PC based solution applications using Java runtime environment and dongle hardware as a gateway to Z-Wave network. It doesn't provide rich controller functionality, just an integration layer which can be found useful for automation systems like OpenHAB or similar.

## Application and Transportation Layers
In order to systematise information included in this documentation, some basic terms and ideas need to be introduced at this point. Firstly, let's split all device communication into two logical layers, i.e. **Application Layer** and **Transportation Layer**. Application layer is where **Application Command** is considered, while transportation where wrapping **Transportation Commands** are processed.

[[images/z-wave-layers.svg]]

Like in well known OSI model, communication technically starts at the application level of sender's solution, next travels down to its transportation layer where it is wrapped in transportation command, then transported to same level of destination device where is interpreted and finally passed to its solution code.

## Serial API
Here, it has to be mentioned that when reading less or more official documentation, or checking on some open source code, it can be easily overlooked that Serial API (Transportation) is a different abstraction layer than actual Z-Wave application commands (Application), only the latter is the core communication mean for nodes on the network. 

In practice, Z-Wave network can exist without Serial API, integrated controllers with their paired slave devices can communicate over radio frequencies using Z-Wave application commands only. When it comes to introduce self-developed or another 3rd party PC application, it’s necessary to involve a kind of gateway between the host application and Z-Wave network. The gateway takes a form of dongle device mentioned before, and here is where Serial API becomes unavoidable, it defines serial RxTx communication layer.

A kind of OSI model variation can be used here to better illustrate the generic idea. The picture below presents _informal_ Z-Wave Open Systems Interconnections Model (ZOSI).

[[images/z-wave-zosi.svg]]

### Serial Frames
Z-Wave Serial API is based on four frame kinds i.e. _ACK_, _NAK_, _CAN_ and _SOF_. First three are control frames whose specifics are far beyond the scope of this document, only _SOF_ frame is the one to carry actual serial commands and payloads from host to dongle or opposite direction. Some of the serial commands are actions to be executed on the dongle device itself, while others are used to wrap application commands to be delivered to a node on network or to host application.

Below is visualisation of a SOF frame with a serial command carrying action instructions internal to dongle device only.

[[images/serial-api-sof-dongle.svg]]

Next picture is a SOF frame carrying ‘Send Data’ command, this one instructs dongle to deliver wrapped Z-Wave core command to a node on network

[[images/serial-api-sof-cmd-controlled.svg]]

Last example of a SOF frame carrying  of ‘Application Command Handler’ command from dongle to host application, it wraps Z-Wave core command from a node on network to controller application

[[images/serial-api-sof-cmd-supported.svg]]

## Serial Communication
### Frames
This is beyond the scope of this document to describe serial API in deep details, however some basic information need to be introduced before usage examples are presented. 

Although not formally defined by z-wave standard, JWaveZ implementation adapts idea of 3 kinds of frames:
* **Request** Sent by scenario initiator (usually host PC application) to dongle device. May wrap instructions for dongle itself or commands to be delivered to other nodes on network.
* **Response** Frame which is always a response to prior request frame. Usually carries request execution status, often other useful information.
* **Callback** In some cases action requested takes time to complete, in such scenarios upon receiving request, receiver answers immediately with confirmation response, and only when operation is eventually completed, callback frame is sent to communication originator.

### Serial API Commands
Note! *Serial API Command* is a concept different than *ZWave Command*, they are commands exchanged between application and dongle over serial communication.
Depending on action command requested there are some typical communication scenarios possible:
* Host sends request frame to dongle, dongle answers with response frame.
* Host sends request frame to dongle, dongle answers with response frame, but after requested action is executed, dongle comes back with a callback frame.
* Dongle sends request frame triggered by communication received from other nodes on network.
Serial JWaveZ library covers multiple but not all serial commands, check these packages to find out more on supported serial commands:

`com.rposcro.jwavez.serial.frames.requests`
`com.rposcro.jwavez.serial.frames.responses`
`com.rposcro.jwavez.serial.frames.callbacks`

## Application Communication
### Devices
Devices, aka nodes which make up a ZWave application infrastructure, communicate between each other using so called Application Commands, they are used for building node communication layer of ZWave infrastructure. There is variety of available functionalities served by devices, ZWave specification classifies them on three levels of device classes:
* Basic Device Class
* Generic Device Class
* Specific Device Class
Depending on class specification, there are obligatory commands and behaviours which have to be handled by a device. Some additional features may be served optionally. Each device class has its own 8-bit numeric code.

### Commands Classification
Application commands are classified by different criteria as described below:

#### Command Direction
Looking from a controller's perspective, there are:
* _Controlled Commands_, which are sent from controller to another node
* _Supported Commands_, which are delivered from a node on the network to the controller. Considering different communication scenarios, some supported commands are responses to requesting controlled commands, while others are sent upon an event detected by device on the network (for example scene activation command)

#### Command Class
Command Class classification describes functional area of a set of commands. For example it can be Configuration Command, Colour Switch Command, Binary Switch Command, etc. Each command class has its own 8-bit numeric code.

#### Command Type
Command Type introduces more granulity of classification to Command Classes, by itself it defines functional area of a command as well as its direction. For example, Binary Switch Command class version 1 specifies three command types: 
* Switch Read (controlled command)
* Switch Set (controller command)
* Switch Report (supported command)
