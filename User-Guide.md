## Frame Data Mutation
As a prerequisite for further reading it's useful to understand frame data model and its mutation when package is passed and processed up- and down the communication stream. For many different reasons including performance, memory consumption and eagerness for lightweight code base, JWaveZ provides capability for controllers code to deal with raw data structures as well as with a higher level form of class instances.
In very low level basics all the serial communication utilises well known java.io streams, meaning byte after byte is read or written. Therefore serial router code operates on frame data cached in byte arrays (byte[])

### Data Transmission
The picture below presents frame data mutation when a command is sent from application to dongle or to node on network

[[images/serial-api-data-mutation-tx.svg]]

The flow starts when host application prepares Z-Wave controlled command for sending, the core JWaveZ library offers handy command frame builders to hide details of their bytes representation (details will follow in next sections). Next, the controlled command data is wrapped with serial API request instance, this one holds transmission information as well as frame raw data in a form of ByteBuffer structure. The ByteBuffer class is thought to be enhanced in the future to enable re-usage of underlying byte array. Serial request instance is further passed via flow controller to serial RxTx router logic. On the router level, raw data from the byte buffer are extracted and sent to serial port via OutputStream.

### Data Receiving
The picture below presents frame data mutation when a command data is received from dongle, and is moved up the application structure

[[images/serial-api-data-mutation-rx.svg]]


## Controllers
Actual communication flow is executed by `RxTXRouter`, however for majority of cases it is enough to make use of easier controller approach. There are two controllers currently available:

**`com.rposcro.jwavez.serial.controllers.BasicSynchronousController`**
Dedicated for one time request scenarios, just to send request, await response/callback and quit. Callback and response handlers are not necessary for scenarios like this.

**`com.rposcro.jwavez.serial.controllers.GeneralAsynchronousController`**
Useful when continuous communication is needed, supports all request scenarios as well as handlers for unsolicited callback commands received. This controller is suitable for Java based z-wave controller applications run on PC hosts.