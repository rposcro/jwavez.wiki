## Introduction
Although JWaveZ Core Module abstracts the actual Z-Wave network layer, probably Serial API Module is the one where the documentation focus is most important when it comes to development of PC based controller applications. Serial communication is unavoidable channel between Java based application and Z-Wave network. This is where this document is mostly focused on.

It is recommended to get familiar with [[Z-Wave protocol guide|Getting-Familiar-with-Z-Wave]] before continuing further on this guide. Some concepts and terminologies referred in this document are explained there.

## Terminology
Some terms and ideas used for naming concepts and classes in the Serial API Module are introduced and explained in this section.

#### Serial Port
Abstracts hardware serial port where dongle device should be connected to, doubtful is that there is something different than USB port behind it. Covers _Data Link_ layer of the ZOSI model.

#### RxTxRouter
Implements Z-Wave Serial API communication protocol layer. Provides frame routing logic, ensures that every byte of request frame is sent by serial port, but also receives responses, confirmation and error frames. Router doesn't interfere in serial frame payload, along with flow controllers ensures _Gateway_ communication layer of the ZOSI model only in the part of frame transportation specification.

#### Flow Controller
Original Z-Wave Serial API protocol specifies not only frame transportation standard, but also possible frame exchange flows between controller application and dongle device. They require RxTxRoute instance to run base communication on. Depending on task specifics, different exchange flow scenarios are possible, the most typical ones are described in separate section. JWaveZ Serial API Module provides different controller implementations to cover most important and key scenarios:
* `BasicSynchronousFlowController` simple blocking flow controller for single scenario runs.
* `GeneralAsynchronousFlowController` general purpose flow controller for running communication in backend, not only performs scenarios initiated from host application, but also listens and handles supported commands from network.
* `AddNodeToNetworkFlowController` specialised flow controller used for adding nodes into network mastered by related dongle device.
* `RemoveNodeFromNetworkFlowController` specialised flow controller used to remove nodes from network.
* `SetLearnModeFlowController` another specialised flow controller used to allow connected dongle to be added to another network.

#### Handlers
Upon receiving inbound frame from dongle, RxTxRouter recognises frame type to be response or callback frame but not attempt to interpret its content, just respectively calls provided response or callback handler. At the time of writing this document, handlers are registered as `Consumer<ViewBuffer>` instances. Flow controllers use this approach to ensure scenario flow correctness, and to enable higher level command processing to host applications.

#### Interceptors
If more sophisticated frame event handling is necessary, flow controllers or router can be given specialised interceptable handlers. they simply distribute received frame data to multiple registered interceptors.

## Frame Data Model
As a prerequisite for further reading it's useful to understand frame data model and its mutation when package is passed and processed up- and down the communication stream. For many different reasons including performance, memory consumption and eagerness for lightweight code base, JWaveZ provides capability for controllers code to deal with raw data structures as well as with a higher level form of class instances.
In very low level basics all the serial communication utilises well known java.io streams, meaning byte after byte is read or written. Therefore serial router code operates on frame data cached in byte arrays (byte[])

### Data Transmission
The picture below presents frame data mutation when a command is sent from application to dongle or to node on network

[[images/serial-api-data-mutation-tx.svg]]

The flow starts when host application prepares Z-Wave controlled command for sending, the core JWaveZ library offers handy command frame builders to hide details of their bytes representation (details will follow in next sections). Next, the controlled command data is wrapped with serial API request instance, this one holds transmission information as well as frame raw data in a form of ByteBuffer structure. The ByteBuffer class is thought to be enhanced in the future to enable re-usage of underlying byte array. Serial request instance is further passed via flow controller to serial RxTx router logic. On the router level, raw data from the byte buffer are extracted and sent to serial port via OutputStream.

### Data Receiving
The picture below presents frame data mutation when frame is received from dongle, and is moved up the application structure

[[images/serial-api-data-mutation-rx.svg]]

java.io.InputStream is used on the lowest level of the serial port library. When frame is collected and received by router, it places it in a singleton ViewBuffer instance. For reasons mentioned earlier in the document, the buffer is to be understood as read only buffer. Depending on whether received frame is response or callback frame, the router calls corresponding handler action. It is up to application developers to decide about further buffer mutation or to work on raw byte data. When interpretation is necessary, data in ViewBuffer is parsed, interpreted and converted into ZWaveResponse or ZWaveCallback instance on the flow controller level. Next steps up depend on frame type, if this is callback frame carrying supported Z-Wave command from node to host application, than command payload is extracted from serial frame, parsed, and converted in one of ZWaveSupportedCommand.

## Controllers
Actual communication flow is executed by `RxTXRouter`, however for majority of cases it is enough to make use of easier controller approach. There are two controllers currently available:

**`com.rposcro.jwavez.serial.controllers.BasicSynchronousController`**
Dedicated for one time request scenarios, just to send request, await response/callback and quit. Callback and response handlers are not necessary for scenarios like this.

**`com.rposcro.jwavez.serial.controllers.GeneralAsynchronousController`**
Useful when continuous communication is needed, supports all request scenarios as well as handlers for unsolicited callback commands received. This controller is suitable for Java based z-wave controller applications run on PC hosts.