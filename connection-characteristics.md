### Connection Characteristics
 
As mentioned in the [introduction](Introduction-to-Bluetooth-LE), Bluetooth LE communications are made up of a series of short connections between radios rather than one long connection. This is what makes for power savings, because the radio is only on during these short bursts of communication. It's useful to understand the characteristics of this communication in order to maximize your energy savings.

![Simplified energy consumption chart of Bluetooth LE vs traditional serial-based radio](images/serial-vs-ble-connection.png)

*Simplified energy consumption chart of Bluetooth LE vs traditional serial-based radio. A typical serial radio is powered all the time when two devices are connected(top), but Bluetooth LE radios are powered only when data is being exchanged (bottom). This is how Bluetooth LE saves energy.*

When a peripheral tries to connect to (look for) a central, it will send out "connect" packets at regular intervals. Most BLE devices will not be connected most of the time, so the connection interval is an important determinant of battery life. In general, you can let this interval be longer than you might expect. You can switch from a very short connection interval  (a few milliseconds) to, say, a 1-second one with little consequence. For most applications a one-second lag on connection time is not a big deal.

### Scan Response 
Normally peripherals send advertising packets on a regular interval, and central devices scan for advertisements. When a central is aware of a peripheral, they connect to exchange data. However, there is anothey way to exchange data. A central device can send a **scan response** request which basically requests a second advertising packet from the peripheral. The payloads of advertising and scan responses are very small so it's not a good way to exchange lots of data, but it's a good way to 'broadcast' more data to multiple devices since it doubles the amount of data we can advertise.  You set your advertising interval, and if a central device requests the scan response the secondary advertisement packet will also be sent, but only on demand. Kevin Townsend offers this [illustration of the concept](https://learn.adafruit.com/assets/13825)

### Timing

There are no guarantees about the timing of when packets arrive when two devices are connected.  Since the central controls the timing, you can set some suggestions on the peripheral side, but it's up to the central device to decide if it wants to respect that request (assuming it even can).  That makes timing complicated when you need precise timing. In practice, Android/iOS are usually able to keep transactions to within the min connection interval of 7.5ms, but if the central device is busy with other tasks or peripherals it may not be able to guarantee a fixed rate 100% of the time.


### Security

It is easiest to use BLE without any security. BLE also defines various security schemes, that depend on what kind of user interface is connected to central or peripheral. For example, if the peripheral has a display that can display a pairing code, and the central has a way to enter that (this would be the case if central is a phone or computer), then a higher level of security can be achieved than if both central and peripheral have neither a display nor a keypad.

BLE security has already been broken. For sensitive applications, it is also possible to create a security layer on top of BLE, by encrypting or authenticating the actual value that is read or written to a characteristic.
