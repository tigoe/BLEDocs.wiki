# Bluetooth Low Energy compared with Bluetooth Classic

Bluetooth 4.0 includes both traditional Bluetooth, now labeled “Bluetooth Classic”, and the new Bluetooth Low Energy (Bluetooth LE, or BLE). BLE is optimized for low power use at low data rates, and was designed to operate from simple lithium coin cell batteries.

If you’ve used other digital radios with a microcontroller, including older Bluetooth radios, you’re probably used to thinking about the radios as an asynchronous serial connection. Basically, you have a serial pipe connecting your microcontroller and the radio, and then your radio talks to a second radio, creating a wireless serial pipe between two computers.  Once the two computers are connected, the sending computer shoves bytes down the pipe at the receiver, and the receiver reads them, first in first out. That’s not how Bluetooth LE works.

[insert image here] 

<?xml version="1.0" encoding="utf-8"?>
<!-- Generator: Adobe Illustrator 16.0.0, SVG Export Plug-In . SVG Version: 6.00 Build 0)  -->
<!DOCTYPE svg PUBLIC "-//W3C//DTD SVG 1.1//EN" "http://www.w3.org/Graphics/SVG/1.1/DTD/svg11.dtd">
<svg version="1.1" id="Layer_1" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink" x="0px" y="0px"
	 width="420px" height="391px" viewBox="0 0 420 391" enable-background="new 0 0 420 391" xml:space="preserve">
<circle fill="#FFFFFF" stroke="#000000" stroke-miterlimit="10" cx="252.5" cy="136.333" r="13.333"/>
<line fill="none" stroke="#000000" stroke-miterlimit="10" x1="262.9" y1="127.531" x2="196.37" y2="61"/>
<line fill="none" stroke="#000000" stroke-miterlimit="10" x1="244.25" y1="146.804" x2="174.547" y2="77.333"/>
<path fill="none" stroke="#000000" stroke-miterlimit="10" d="M174.547,77.333c0-14,8.287-21.667,21.823-16.333"/>
<text transform="matrix(1 0 0 1 95.5 61.0005)" font-family="'MyriadPro-Regular'" font-size="12">data, data, data</text>
<text transform="matrix(1 0 0 1 148.5 239.2271)" font-family="'MyriadPro-Regular'" font-size="12">Service</text>
<text transform="matrix(0.7245 0.6893 -0.6893 0.7245 182.4995 71.9995)" font-family="'MyriadPro-Regular'" font-size="12">data, data, data</text>
<text transform="matrix(1 0 0 1 95.5 88.7964)" font-family="'MyriadPro-Regular'" font-size="12">Sender</text>
<text transform="matrix(1 0 0 1 21.5 20.2964)" font-family="'MyriadPro-Regular'" font-size="12">The serial radio model</text>
<text transform="matrix(1 0 0 1 21.5 208.7964)" font-family="'MyriadPro-Regular'" font-size="12">The Bluetooth LE radio model</text>
<text transform="matrix(1 0 0 1 71 295.8936)" font-family="'MyriadPro-Regular'" font-size="12">Sender</text>
<text transform="matrix(1 0 0 1 306 123.0005)" font-family="'MyriadPro-Regular'" font-size="12">Receiver</text>
<text transform="matrix(1 0 0 1 348 307.2954)" font-family="'MyriadPro-Regular'" font-size="12">Receiver</text>
<text transform="matrix(1 0 0 1 270.5 152.5)" font-family="'MyriadPro-Regular'" font-size="12">data, data, data</text>
<rect x="143.5" y="228.425" fill="none" stroke="#000000" stroke-miterlimit="10" width="159" height="108.969"/>
<g>
	<text transform="matrix(1 0 0 1 151 257.7271)" font-family="'MyriadPro-Regular'" font-size="12">Characteristic</text>
	<rect x="148.5" y="247.697" fill="none" stroke="#000000" stroke-miterlimit="10" width="72" height="12.696"/>
</g>
<g>
	<text transform="matrix(1 0 0 1 151 275.4771)" font-family="'MyriadPro-Regular'" font-size="12">Characteristic</text>
	<rect x="148.5" y="265.447" fill="none" stroke="#000000" stroke-miterlimit="10" width="72" height="12.696"/>
</g>
<g>
	<text transform="matrix(1 0 0 1 151 293.2271)" font-family="'MyriadPro-Regular'" font-size="12">Characteristic</text>
	<rect x="148.5" y="283.197" fill="none" stroke="#000000" stroke-miterlimit="10" width="72" height="12.696"/>
</g>
<g>
	<text transform="matrix(1 0 0 1 151 310.9771)" font-family="'MyriadPro-Regular'" font-size="12">Characteristic</text>
	<rect x="148.5" y="300.947" fill="none" stroke="#000000" stroke-miterlimit="10" width="72" height="12.696"/>
</g>
<g>
	<text transform="matrix(1 0 0 1 151 328.7271)" font-family="'MyriadPro-Regular'" font-size="12">Characteristic</text>
	<rect x="148.5" y="318.697" fill="none" stroke="#000000" stroke-miterlimit="10" width="72" height="12.696"/>
</g>
<g>
	<text transform="matrix(1 0 0 1 227.5 258.2271)" font-family="'MyriadPro-Regular'" font-size="12">Characteristic</text>
	<rect x="225" y="248.197" fill="none" stroke="#000000" stroke-miterlimit="10" width="72" height="12.696"/>
</g>
<g>
	<text transform="matrix(1 0 0 1 227.5 275.9771)" font-family="'MyriadPro-Regular'" font-size="12">Characteristic</text>
	<rect x="225" y="265.947" fill="none" stroke="#000000" stroke-miterlimit="10" width="72" height="12.696"/>
</g>
<g>
	<text transform="matrix(1 0 0 1 227.5 293.7271)" font-family="'MyriadPro-Regular'" font-size="12">Characteristic</text>
	<rect x="225" y="283.697" fill="none" stroke="#000000" stroke-miterlimit="10" width="72" height="12.696"/>
</g>
<g>
	<text transform="matrix(1 0 0 1 227.5 311.4771)" font-family="'MyriadPro-Regular'" font-size="12">Characteristic</text>
	<rect x="225" y="301.447" fill="none" stroke="#000000" stroke-miterlimit="10" width="72" height="12.696"/>
</g>
<g>
	<text transform="matrix(1 0 0 1 227.5 329.2271)" font-family="'MyriadPro-Regular'" font-size="12">Characteristic</text>
	<rect x="225" y="319.197" fill="none" stroke="#000000" stroke-miterlimit="10" width="72" height="12.696"/>
</g>
<g>
	<g>
		<line fill="none" stroke="#000000" stroke-miterlimit="10" x1="115.667" y1="288.952" x2="139.333" y2="264.669"/>
		<g>
			<polygon points="120.279,289.525 116.529,288.067 114.975,284.356 111.5,293.227 			"/>
		</g>
		<g>
			<polygon points="140.025,269.265 138.471,265.553 134.721,264.095 143.5,260.394 			"/>
		</g>
	</g>
</g>
<g>
	<g>
		<line fill="none" stroke="#000000" stroke-miterlimit="10" x1="307.432" y1="275.659" x2="341.526" y2="298.917"/>
		<g>
			<polygon points="307.665,280.301 308.452,276.355 311.838,274.183 302.5,272.295 			"/>
		</g>
		<g>
			<polygon points="337.119,300.393 340.506,298.22 341.293,294.274 346.458,302.28 			"/>
		</g>
	</g>
</g>
</svg>

[end of image]

Instead of a pipe, think Bluetooth LE as a bunch of boxes. The boxes are characteristics, and they are bundled in services.  If you’re the sender, you just put the latest data in each box and don’t worry about whether the receiver’s read them or not. If you’re the receiver, you pair with the sender, then read the boxes you want. If a given characteristic is readable and writable, then the sender and receiver can both change it. 

The key difference here is that Bluetooth LE data is exchanged asynchronously. You don’t wait for it to come down a pipe to you.  When you want it, you read it. If you’re sending data, you don’t bother to connect to a receiver, you just publish it and let receivers get it when they want it.

## So how do I know when to read a characteristic?

The Bluetooth LE specification includes a mechanism known as *notify* that lets you know when data’s changed. When you write a notify characteristic, the characteristic is automatically sent to the receiver, without the receiver explicitly issuing a “read” command. This is commonly used for streaming data such as accelerometer or other sensor readings. There’s a variation on this spec called *indicate* which works similarly, but in the indicate specification, the reader sends an acknowledgement of the pushed data.

## But I Really Want A Serial Port!

Sorry, Bluetooth LE doesn’t really include a serial port service. And once you get used to the publish and subscribe model, you probably won’t miss it. If you really have to make something like a serial port, you could do it by writing an interface that wraps a notify characteristic in a byte buffer to “look like” a serial port. But that’s more trouble than it’s worth.

Think about it this way: for most serial port applications, you either use a standard data packet that ends with a particular set of bytes (e.g. carriage return and newline), or you use a handshaking approach, in which the receiver sends a request for new data, then polls while the sender sends a single packet. Either way, you’re effectively creating what the Bluetooth LE specification gives you. So let go of your serial port and embrace the publish and subscribe model.

## Central and Peripheral devices

Bluetooth devices are divided into two groups, *central* devices and *peripheral* devices. Central devices are clients. They read and write data from peripheral devices. Peripheral devices are servers. They provide data from sensors as readable characteristics, and provide read/writable characteristics to control actuators like motors, lights, and so forth. 

A device can theoretically be both central and peripheral, though in practice it depends on the radio and the software API. For example, the Nordic nRF8001  radio only be  peripheral. The Nordic nRF51822 can be either central or peripheral. Apple’s iOS can be a central or peripheral at the same time, but Android devices as of 4.4 cannot be. 

## Services and characteristics
### Services, characteristics, UUID
A BLE peripheral will provide *services*, which in turn provide *characteristics*. You can define your own services, or use standard services.

[Examples of standard services](https://developer.bluetooth.org/gatt/services/Pages/ServicesHome.aspx) are Battery Service, Heart Rate Service and Current Time Service. The standard Heart Rate Service provide 3 characteristics: Heart Rate Measurement, Body Sensor Location and Heart Rate Control Point.

Below, we use another example of a custom service with two characteristics: Motor Control, and Potentiometer Reading. The Motor Control would be write-only (from the point of view of the central) and would be used to turn a motor on and off. Potentiometer Reading is used to send the analog reading of a potentiometer (perhaps attached to the motor) to the central.

Services are identified by unique numbers known as UUIDs. You know about UUIDs from other contexts. Standard services have a 16-bit UUID and custom services have a 128-bit UUID.

With an understanding that Bluetooth LE is made up of services and characteristics, you might think you can just define services and characteristics on the fly, and populate your characteristics with values. But you would be disappointed when you try to do it.  In fact, your ability to define services and characteristics depends on the radio you’re using and its firmware. Most radios on the market today have their services and characteristics set in the firmware of the radio, and can only be changed with the manufacturer’s preferred toolchain. You won’t be making up services and characteristics willy-nilly in Arduino, Processing, or JavaScript, for example. The radio you choose might depend on how configurable its services are. 

In order to write custom services and characteristics, you’ll need the toolchain to customize the firmware for the radio you’re working with. Below you’ll find a list of various radios and their toolchains. Note that some of them are Windows-only, and some require workarounds to work cross-platform.
### Service design patterns
Having too many services can fill the configuration memory of your BLE hardware and make it complicated to consume the service. There are different patterns of how to define services and characteristics. [Apple’s Notification Center Service (ANCS)](https://developer.apple.com/library/ios/documentation/CoreBluetooth/Reference/AppleNotificationCenterServiceSpecification/Introduction/Introduction.html) has a very small number of characteristics, but can also be hard to understand.

A characteristic value can be up to 20 bytes long.

If you have a lot of sensors connected to your peripheral, you might combine readings of multiple sensors in a single characteristic. Suppose that each sensor reading is one byte and you have 5 sensors. Then you could have a 5-byte characteristic, with each byte corresponding to the reading from a sensor.

If you have many different actuators that you want to control from the central, instead of a separate characteristic for each one, you might have a single characteristic, and write the number of the actuator to the characteristic to turn it on and off. For example, you might have two characteristics, “Actuator on” and “Actuator off”, and 20 actuators numbered 0 through 19. Then write the number of the actuator to “Actuator on” to turn it on, and to “Actuator off” to turn it off.

If the actuators are motors, the commands may not just be “on” and “off”, but a motor speed that will be fed into PWM (analogWrite on Arduino). A design pattern to implement this in a single characteristic would be to have two bytes, where the first byte is the motor’s number, and the second byte is the PWM speed (where 0 indicates that the motor should be turned off). Again, this would be overkill if you only have a single motor. In that case you could just have a single byte.

There are many application areas that have older standard data protocols that could fit in 20 bytes and could be implemented on top of Bluetooth LE. When designing a new service, it’s worthwhile to look to see what industry standard already exists for your application. For example, the DMX-512 standard or ACN standard for lighting; the MIDI standard for musical controllers, samplers and synths; and so forth.

### Read/write/notify/indicate
From the central’s point of view, there are 4 things it can do “to” a characteristic:
*Read*. Ask the peripheral to send back the current value of the characteristic. Often used for characteristics that don’t change very often, for example characteristics used for configuration, version numbers, etc.
*Write*. Modify the value of the characteristic. Often used for things that are like commands, for example telling the peripheral to turn a motor on or off.
*Indicate* and *Notify*. Ask the peripheral to continuously send updated values of the characteristic, without the central having to constantly ask for it.
The direction of “read” and “write” can get a little confusing when you look at things from the point of view of your Arduino connected to the peripheral, since one end’s read is the other end’s write. nRFgo Studio has helpful arrows indicating which direction data travels over the air:

Advertising and GAP
Advertising is how BLE devices let other devices know that they exist. Advertising packets can contain a device name, some other information, and also a list of the services it provides. iOS apps using Core Bluetooth will typically try to discover peripherals that advertise a certain service it is looking for, so that it will not have to sift through all the peripherals that might be in the area.

Advertising packets have a limited size. You will only be able to fit a single 128-bit service UUID in the packet. Make sure the device name is not too long, or you won’t even be able to fit that.

You can provide additional services that are not advertised. Central will learn about them through the connection/bonding process. Non-advertised services cannot be used to discover devices. Sometimes this is not an issue. You may have a custom device with a custom service, but in your app you may know that it also provides the Battery Service and other services.
###GATT

The Bluetooth LE protocol operates on multiple layers. GATT is the layer that defines services and characteristics and enables read/write/notify/indicate operations on them. In nRFgo Studio, GATT related things are defined in the tab “GATT Services”.

There are also lower layers of the specification, for example the L2CAP layer that handles connections. In most circumstances, you will not encounter BLE related acronyms other than GATT and GAP.
###Connection Characteristics
When a peripheral trying to connect to a master, it will send out “connect” packets at regular intervals. Most BLE devices will not be connected most of the time, so the connection interval is an important determinant of battery life. In general, you can let this interval be longer than you might expect. If you switch from a very short connection interval to, say, a 1-second one, the consequence would be that it will take the central up to 1 second to connect. For most applications this is not a big deal.

It is easiest to use BLE without any security. BLE also defines various security schemes, that depend on what kind of user interface is connected to central or peripheral. For example, if the peripheral has a display that can display a pairing code, and the central has a way to enter that (this would be the case if central is a phone or computer), then a higher level of security can be achieved than if both central and peripheral have neither a display nor a keypad.

BLE security has already been broken. For sensitive applications, it is also possible to create a security layer on top of BLE, by encrypting or authenticating the actual value that is read or written to a characteristic.
# Software

##Configuration Tools

In this section, we’re mainly discussing two toolchains, from Texas Instruments and from Nordic Semiconductor, the two largest vendors of Bluetooth LE chipsets at the moment.  One general caveat about the difference between the Nordic and TI toolchains: The Nordic toolchain stops you from doing things that break the BLE standards, but the TI toolchain doesn’t.
### nRFgo Studio
nRF8001 does not let you define services and characteristics directly from your Arduino code. Instead, they must be defined in nRFgo Studio, a Windows application (which can run on Mac with TK).

Use File -> New -> nRF8001 to start working on a new configuration.

Before creating your own custom services, you may want to try creating a configuration using standard services. First of all, in the “Device” dropdown at the top, choose the version of nRF8001 on your module. This will probably be DX/D, but it may be CX/C for older boards.

In the “GATT Services” tab, you can drag in service templates from the right-hand side. That will launch a wizard with a step for each characteristic in that service. In the Properties section, you will have a number of checkboxes, to indicate how that characteristic will be used. We have also ticked “Notify”, which is mandatory for Heart Rate Measurement, so we can stream heart rate data from peripheral to central.


### TI IAR and CC debugger

Texas Instruments offers BLE SoC called CC2540,CC2541. Windows-based IAR toolchain is used to link against proprietary radio library and build the user application projects. The blestack SDK can be downloaded from TI’s website, and the actual implementation of the BLE radio software comes in the form of precompiled library. This BLE library can only be linked using IAR, and already uses up ~50kBytes of flash. There are lots useful example projects that come with TI’s blestack download. Most user projects are derivatives of these examples. The software stack largely consists of 3 layers: 1) HAL : Hardware Abstraction Layer 2) OSAL : Operating System Abstraction Layer 3) User Application. The ble functions are exposed via GAP and GATT functions and users are responsible for calling proper initialization routines as well as implementing callbacks to customize behavior of the radio.

You can use evaluation version of IAR for 30 days, but once the free trial expires, it limits you to 32KBytes of flash programming which makes it impossible to work with TI blestack afterwards. Obviously, this is a crippling limitation for developers considering CC2540/1 based BLE product.

CC Debugger is the programmer kit - it is akin to avrispmk-2 for Arduino. The software that communicates with CC Debugger to flash CC2540 (in general CC-chips), is called SmartRF Studio (http://www.ti.com/tool/flash-programmer). Three IO pins are required to program CC2540/1. They are DD (data), DC (clock), RESET. In addition, the programmer requires GND and 3.0V Sense. You need to externally power the target device. 3.0V Sense port is used to detect the voltage level on the target device.

### TI SDCC
With an NDA and jumping through various hoops, it is feasible to setup gcc-based toolchain for CC2540. There isn’t any publicly available information about this setup.

### BlueGiga BG Script

## Hardware
### Types of boards
In general, you will see the following types of BLE boards:

*Just the radio*: These boards will typically have Nordic’s nRF8001 BLE chip, some radio circuitry, and a way to connect to your Arduino, sometimes including level shifting circuitry. It will have two pins for power (ground and 3.3V), and 5 or 6 additional pins that connect to your Arduino. Example: Adafruit’s Bluetooth LE board, Nordic’s nRF8001 development kit.

*Radio with microcontroller*: These boards will have a chip such as Nordic nRF51822 (ARM Cortex-M0 microcontroller) or TI CC2540 or CC2541 (8051 microcontroller). These are characterized by having a microcontroller built in that could run all your code, so you don’t even need an Arduino.

*Radio with microcontroller + more*: These boards have a radio with microcontroller that runs some firmware. These can often run either standalone or together with an external microcontroller. For example, Laird’s BL600 module has an nRF51822 and executes a special version of the BASIC programming language. You could either save and run your code, written in BASIC, directly on the module, or you could talk to it with an Arduino, and have the BASIC code sent from Arduino to BL600 over a UART serial connection. XBee is similar in that it can operate both standalone and connected to something else.

In the following, we will assume that you have a board that has just the radio.
#### SPI
The Serial Peripheral Interface, or SPI, is the way that nRF8001 and most other BLE modules connect to your Arduino. The basic pins are MOSI (data from Arduino to BLE), MISO (data from BLE to Arduino), SCK (clock). The two additional pins are REQN and RDYN. Sometimes you will also have access to RESET.

#### Texas Instruments CC254x
CC2540 was arguably the first BLE SoC on the market. They contain 8 bit 8051 core with bluetooth radio. It contains various useful peripherals, and supports upto 256kbytes of flash with 16kbytes of ram. There are two popular development kits available from TI that uses CC2540/1. 
1) http://www.ti.com/tool/cc2540keyfob-rd
2) http://www.ti.com/tool/cc2541dk-sensor
These development kits are useful to understand the concepts of BLE within the constraints of the devkit hardware. However, creating a customized firmware for these devices is challenging endeavor without IAR toolchain. 

#### Nordic nRF8001
Beware that the nRF8001 operates at voltages between 1.8V and 3.6V, and will not work properly with a regular Arduino. Adafruit’s Bluefruit board and their Bluetooth LE breakout board have the level shifters necessary to get the correct voltages.

#### Nordic nRF51822
Nordic’s System-On-Chip implementation. It contains ARM-M0 microcontroller with BLE radio in single chip. The operating voltage is 1.8V-3.6V, contains lots of peripherals with 256kBytes of programmable flash. Lots of new devices are moving towards this chip due to gcc toolchain.
