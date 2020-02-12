## Serial vs Core API
Z-wave protocol is radio communication protocol between automation devices (nodes) in a network. There are many different command classes like alarms, switch actions, scene activation, node associations, etc, JWaveZ Core API was created to support command exchange between dongle z-wave controller and other devices on a network.

There are many different z-wave dedicated controllers on the market, most of them are offered as integrated tablet like devices controlling z-wave network with user friendly interfaces. This is enough for regular users not looking for self developed PC based applications. For those interested in 3rd party controller applications run on PC (like broadly known openHAB), it is necessary to use a gateway to enable z-wave communication from/to the PC host. Extension devices like this provide controller's functionality which is available for host applications, they are called **dongles**. Dongles usually look like pendrive and communicate with host PC using USB ports, this is where serial z-wave protocol is necessary. Despite the fact that there are certain similarities, there is clear distinction between serial and core z-wave APIs, first is used between host PC and dongle, while second when nodes in network communicate between each other. Serial API defines multiple commands, some of them are used to manipulate dongle device itself, and others to wrap z-wave core commands to be delivered to another device on the network.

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

### Serial API vs Actual Z-Wave Commands
When reading less or more official documentations, or some open source projects code, it can be overlooked that Serial API command is something completely different than Z-Wave Node Communication Command. In practice, Z-Wave network can exist without Serial API, integrated controllers together with paired device nodes can communicate over radio frequencies using core Z-Wave commands exclusively (JWaveZ abstracts it in jwavez-core module). When it comes to involve self-developed or another PC application, it requires a kind of gateway between the application and Z-Wave network, this is dongle device mentioned before, and here is where Serial API becomes unavoidable. It defines communication on serial RxTx level. Serial specification defines frame shapes only transported between host PC and dongle. Serial data frame (SOF) carries serial commands between host and dongle, and some of them wraps core Z-Wave commands to or from nodes on the network. It can be compared to well known OSI protocol stack.

Below is serial data frame with serial command involving dongle only
[[images/serial-api-sof-dongle.png]]

### Controllers
Actual communication flow is executed by `RxTXRouter`, however for majority of cases it is enough to make use of easier controller approach. There are two controllers currently available:

**`com.rposcro.jwavez.serial.controllers.BasicSynchronousController`**
Dedicated for one time request scenarios, just to send request, await response/callback and quit. Callback and response handlers are not necessary for scenarios like this.

**`com.rposcro.jwavez.serial.controllers.GeneralAsynchronousController`**
Useful when continuous communication is needed, supports all request scenarios as well as handlers for unsolicited callback commands received. This controller is suitable for Java based z-wave controller applications run on PC hosts.