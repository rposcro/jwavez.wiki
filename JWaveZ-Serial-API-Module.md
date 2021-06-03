- [Introduction](#introduction)
- [Concepts](#concepts)
    + [Serial Port](#serial-port)
    + [RxTxRouter](#rxtxrouter)
    + [Flow Controller](#flow-controller)
    + [Handlers](#handlers)
    + [Interceptors](#interceptors)
- [Command Flows](#command-flows)
    + [Request - Response Flow](#request---response-flow)
    + [Request - Response - Callback Flow](#request---response---callback-flow)
    + [Unsolicited Callback Flow](#unsolicited-callback-flow)
    + [Network Management Flows](#network-management-flows)
- [Frame Data Model](#frame-data-model)
  * [Data Transmission](#data-transmission)
  * [Data Receiving](#data-receiving)
- [Controllers](#controllers)

## Introduction
Although JWaveZ Core Module abstracts the actual Z-Wave network layer, probably Serial API Module is the one where the documentation focus is most important when it comes to development of PC based controller applications. Serial communication is unavoidable channel between Java based application and Z-Wave network. This is where this document is mostly focused on.

It is recommended to get familiar with [[Z-Wave protocol guide|Getting-Familiar-with-Z-Wave]] before continuing further on this guide. Some concepts and terminologies referred in this document are explained there.

## Concepts
Some terms and ideas used for naming concepts and classes in the Serial API Module are introduced and explained in this section.

#### Serial Port
Abstracts hardware serial port where dongle device should be connected to, doubtful is that there is something different than USB port behind it. Covers _Data Link_ layer of the ZOSI model.

#### RxTxRouter
Implements Z-Wave Serial API communication protocol layer. Provides frame routing logic, ensures that every byte of request frame is sent by serial port, but also receives responses, confirmation and error frames. Router doesn't interfere in serial frame payload, along with flow controllers ensures _Gateway_ communication layer of the ZOSI model only in the part of frame transportation specification.

#### Flow Controller
Original Z-Wave Serial API protocol defines not only frame transportation specifics, but also possible frame exchange flows between controller application and dongle device. Depending on task specifics, different frame exchange flow (command flow) scenarios are possible, the most typical ones are described in a separate section of this document. JWaveZ Serial API Module provides various controller implementations to cover most important and key scenarios, they all aggregate an instance of RxTxRouter for lower level communication mean:
* `BasicSynchronousFlowController` simple blocking flow controller for single scenario runs.
* `GeneralAsynchronousFlowController` general purpose flow controller for running communication in backend, not only performs scenarios initiated from host application, but also listens and handles supported commands from network.
* `AddNodeToNetworkFlowController` specialised flow controller used for adding nodes into network mastered by related dongle device.
* `RemoveNodeFromNetworkFlowController` specialised flow controller used to remove nodes from network.
* `SetLearnModeFlowController` another specialised flow controller used to allow connected dongle to be added to another network.

#### Handlers
Upon receiving inbound frame from dongle, RxTxRouter recognises frame type to be response or callback frame but not attempt to interpret its content, just respectively calls provided response or callback handler. At the time of writing this document, handlers are registered as `Consumer<ViewBuffer>` instances. Flow controllers use this approach to ensure scenario flow correctness, and to enable application command processing to host systems.

#### Interceptors
If more sophisticated frame event handling is necessary, flow controllers or router can be given specialised interceptable handlers. they simply distribute received frame data to multiple registered interceptors.

Picture below presents the idea of frame data routing

[[images/flow-package-routing.svg]]

## Command Flows
Command flows should be considered as a group of related request, response and callback frames sent to and from dongle device. JWaveZ library assumes such scenarios are atomic, two simultaneous flows cannot be executed at the same time, and it is believed that original Z-Wave Serial API specification assumes the same. Depending on scenario purpose, flows can include different sets of frames, most typical scenarios types are presented in this section.

#### Request - Response Flow
This kind of flow is usually used for serial commands manipulating dongle state, configuration or behaviour. Sample action is MemoryGetId command to obtain registered nodes list from dongle. Request frame orders the nodes list and response frame returns expected information.

[[images/flow-req-res.svg]]

#### Request - Response - Callback Flow
This scenario covers situation when dongle does not have instant result information, it requires some additional operations to proceed with. Upon receiving request, dongle immediately returns response frame with information whether request is accepted or not, and only when requested action is completed, dongle sends subsequent callback frame with the operation result. 
Sample scenario like this is `SendData` serial command which does not refer to dongle's internal state or configuration, the actual action requested is to send embedded Z-Wave application command to a node on the network. Callback frame in this flow informs about delivery status whether it is successful or failed. Note! Some application commands are requests for node reports, but expected data is not received within the same flow. Reports are delivered as part of a separate Unsolicited Callback Flow described below. It is up to solution application to build higher level transaction as expected.

[[images/flow-req-res-cbk.svg]]

#### Unsolicited Callback Flow
Typical for scenarios where nodes on network send reports, alerts or event notifications to host application. Dongle uses `ApplcationCommandHandler` serial command to wrap incoming supported Z-Wave command and deliver it as unsolicited callback frame to host application.

[[images/flow-unsolicited-cbk.svg]]

#### Network Management Flows
Network management flows include operations like node inclusion to or exclusion from network.

[[images/flow-net-mgmt.svg]]

## Frame Data Model
As a prerequisite for further reading it's useful to understand frame data model and its mutation when package travels up and down the ZOSI communication model. For many different reasons including performance, memory consumption and eagerness for lightweight code base, JWaveZ provides capability for controllers code to deal with raw data structures as well as with a higher level form of class instances.
In very low level basics all the serial communication utilises well known java.io streams, meaning byte after byte is read or written. Therefore serial router code operates on frame data cached in byte arrays (byte[])

### Data Transmission
The picture below presents frame data mutation when a command is sent from application to dongle or to node on network

[[images/serial-api-data-mutation-tx.svg]]

The flow starts when host application prepares Z-Wave controlled command for sending, the core JWaveZ library offers handy command frame builders to hide details of their bytes representation (details will follow in next sections). Next, the controlled application command data is wrapped with serial API request instance, this one holds transmission information as well as frame raw data in a form of ByteBuffer structure. The ByteBuffer class is thought to be enhanced in the future to enable re-usage of underlying byte array. Serial request instance is further passed via flow controller to serial RxTx router logic. On the router level, raw data from the byte buffer are extracted and sent to serial port via `java.util.OutputStream`.

### Data Receiving
The picture below presents frame data mutation when frame is received from dongle, and is moved up the application structure

[[images/serial-api-data-mutation-rx.svg]]

`java.io.InputStream` is used on the lowest level of the serial port library. When frame is collected and received by router, it places it in a singleton ViewBuffer instance. For reasons mentioned earlier in the document, the buffer is to be understood as read only buffer. Depending on whether received frame is response or callback frame, the router calls corresponding handler action. It is up to application developers to decide about further buffer mutation, or to work on raw byte data. When interpretation is necessary, data in ViewBuffer is parsed, interpreted and converted into ZWaveResponse or ZWaveCallback instance on the flow controller level. Next steps up depend on frame type, if this is callback frame carrying Z-Wave supported application command from node to host application, than command payload is extracted from serial frame, parsed, and converted in one of ZWaveSupportedCommand instances.

## Controllers
Actual communication flow is executed by `RxTXRouter`, however for majority of cases it is enough to make use of easier controller approach. There are two controllers currently available:

**`com.rposcro.jwavez.serial.controllers.BasicSynchronousController`**
Dedicated for one time request scenarios, just to send request, await response/callback and quit. Callback and response handlers are not necessary for scenarios like this.

**`com.rposcro.jwavez.serial.controllers.GeneralAsynchronousController`**
Useful when continuous communication is needed, supports all request scenarios as well as handlers for unsolicited callback commands received. This controller is suitable for Java based z-wave controller applications run on PC hosts.