## Z-Wave Network
Set of Z-Wave devices (nodes) configured to communicate within same domain, are considered to form a Z-Wave network. At the highest level, devices within network are categorised as slaves and controllers. First group includes sensors, buttons, switches, etc., while controllers are central point of each Z-Wave network holding information about other nodes, know how to route messages, keep network configuration, etc. Controllers may be complex devices integrated with user friendly interface like tablets, or so called **dongles’**, usually small USB devices acting as a gateway between Z-Wave network and host PC. 

Z-Wave as such is a radio based communication protocol between automation devices (nodes) in common network. Node devices communicate with each other using Z-Wave commands defined as part of the protocol specification. Communication commands between nodes (here in the library referred as core commands) should be explicitly distinguished from Serial API commands, these ones are designed to be exchanged between Z-Wave dongle device and host PC as described below. Dongle is controller device which JWaveZ library is dedicated for, necessary when automation controller functionality is provided by PC hosted application like OpenHAB or similiar.  	

## Z-Wave (Core) API vs Serial API
When reading less or more official documentation, or checking on some open source projects code, it can be often overlooked that Serial API command is something completely different than commands designed for nodes communication. In practice, Z-Wave network can exist without Serial API, integrated controllers together with paired slave devices can communicate over radio frequencies using core Z-Wave commands only (JWaveZ abstracts it in jwavez-core module). When it comes to involve self-developed or another 3rd paty PC application, it’s necessary to involve a kind of gateway between the application and Z-Wave network. The gateway takes form of dongle device mentioned before, and here is where Serial API becomes unavoidable, it defines communication on serial RxTx level. Serial API specifies frame structure exchanged between host PC and dongle. In particular serial data frame (SOF) carries serial commands from host to dongle or opposite direction. Some of the commands are actions to be executed on the dongle device itself, while others are used to wraps Z-Wave node commands to be passed from PC application to a node on network, or opposite direction. Similarly like lower level OSI stack protocols wrap other protocols of higher level.

Below is serial data frame with serial command involving dongle only
[[images/serial-api-sof-dongle.png]]

Next is serial data frame with ‘Send Data’ command wrapping a command to be delivered to a node on network
[[images/serial-api-sof-to-node.png]]

This serial data frame carries ‘Application Handler Update’ command wrapping a command incoming from a node on network
[[images/serial-api-sof-from-node.png]]


## Serial Communication
### Frames
This is beyond the scope of this document to describe serial API in deep details, however some basic information need to be introduced before usage examples are presented. 

Although not formally defined by z-wave standard, JWaveZ implementation adapts idea of 3 kinds of frames:
* **Request** Sent by scenario initiator (usually host PC application) to dongle device. May wrap instructions for dongle itself or commands to be delivered to other nodes on network.
* **Response** Frame which is always a response to prior request frame. Usually carries request execution status, often other useful information.
* **Callback** In some cases action requested takes time to complete, in such scenarios upon receiving request, receiver answers immediately with confirmation response, and only when operation is eventually completed, callback frame is sent to communication originator.

### Commands
Depending on action command requested there are some typical communication scenarios possible:
* Host sends request frame to dongle, dongle answers with response frame.
* Host sends request frame to dongle, dongle answers with response frame, but after requested action is executed, dongle comes back with a callback frame.
* Dongle sends request frame triggered by communication received from other nodes on network.
Serial JWaveZ library covers multiple but not all serial commands, check these packages to find more on supported commands:

`com.rposcro.jwavez.serial.frames.requests`
`com.rposcro.jwavez.serial.frames.responses`
`com.rposcro.jwavez.serial.frames.callbacks`

### Controllers
Actual communication flow is executed by `RxTXRouter`, however for majority of cases it is enough to make use of easier controller approach. There are two controllers currently available:

**`com.rposcro.jwavez.serial.controllers.BasicSynchronousController`**
Dedicated for one time request scenarios, just to send request, await response/callback and quit. Callback and response handlers are not necessary for scenarios like this.

**`com.rposcro.jwavez.serial.controllers.GeneralAsynchronousController`**
Useful when continuous communication is needed, supports all request scenarios as well as handlers for unsolicited callback commands received. This controller is suitable for Java based z-wave controller applications run on PC hosts.