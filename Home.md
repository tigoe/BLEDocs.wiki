# Introduction

This repository comes from a two-day working session in which we documented as much as we knew about Bluetooth LE now (June 2014). The participants were Tom Igoe, Don Coleman, Alasdair Allan, Sandeep Mistry, JB Kim, Guan Yang, Natasha Dzurny, Jeff Feddersen (videographer) and others. Our goal was to provide a good general overview of Bluetooth LE, and to explain a bit about how to make custom Bluetooth LE devices. The best place to start is the [An overview of Bluetooth LE](Introduction-to-Bluetooth-LE).

The intended audience for this is the casual programmer. We're assuming you've had an introduction to programming, most likely in something like [Arduino](http://www.arduino.cc),[Processing](http://www.processing.org),[PhoneGap](http://www.phonegap.com), or [node.js](http://www.nodejs.org). We assume you know basically what Bluetooth LE is, and that it's different from Bluetooth 2.0. We don't assume you're a professional programmer, and we'll do what we can to give you introductions to concepts you may not be familiar with as we go.

# Getting Started Guides
* [An overview of Bluetooth LE](Introduction-to-Bluetooth-LE)
* [Software and Hardware Guide](Software-and-Hardware)
* Adafruit's [Introduction to Bluetooth LE](https://learn.adafruit.com/introduction-to-bluetooth-low-energy/introduction)
* [Connection Characteristics](connection-characteristics)

# Video Explanations
Shot by Jeff with Tom and Don talking
* [Overview](https://vimeo.com/97924680)
* [Services](https://vimeo.com/97926772)
* [Devices](https://vimeo.com/97927252)
* [Monkeys](https://vimeo.com/97928714)

# To Do
* Getting Started page for each board/library
* Al: finish  and add overview of the different BLE boards and products
* Full walkthrough of creating a custom service in nRFGoStudio
* Installing BGScript and CC Debugger on Mac?
* Full walkthrough of doing same in BGScript
* Tackle the phoneGap Plugin
* Add hard limit numbers to connection characteristics



# List of Devices and Libraries
* [Getting Started with nRF Studio Go on OSX or Linux](Getting-Started-with-nRF-Studio-Go-on-OSX-and-Linux)
* Sandeep's [noble library](https://github.com/sandeepmistry/noble) for creating BLE central devices in node.js
* Sandeep's [bleno library](https://github.com/sandeepmistry/bleno) for creating BLE peripheral devices in node.js
* [nrf8001](http://www.nordicsemi.com/eng/Products/Bluetooth-R-low-energy/nRF8001) bluetooth chip
 * Boards
     * Adafruit's [nrf8001 board](https://www.adafruit.com/products/1697)
     * RedBearLab's [BLE Shield](http://redbearlab.com/bleshield/), [Blend](http://redbearlab.com/blend/), and [Blend Micro](http://redbearlab.com/blendmicro/)
     * [IMUduino BTLE](http://www.femtoduino.com/spex/imuduino-btle)
 * Libraries
     * [library for the Adafruit board](https://github.com/adafruit/Adafruit_nRF8001/)
     * [Guan's Arduino library](https://github.com/guanix/arduino-nrf8001) for the nrf8001
     * [Arduino BLEPeripheral](https://github.com/sandeepmistry/arduino-BLEPeripheral) custom BLE peripherals (without using nRFgo Studio)
 * Guides
   * [Getting Started guide](https://learn.adafruit.com/getting-started-with-the-nrf8001-bluefruit-le-breakout) for the Adafruit board
*  [HackManhattan's nrf51822 breakout board](http://dangerousprototypes.com/2013/05/19/hackmanhattans-nordic-nrf51822-breakout-board/)
* [Jeff Rowberg's breakout board](http://www.inmojo.com/store/jeff-rowberg/item/ble112-bluetooth-low-energy-breakout/) for the [BlueGiga BLE112 module](https://www.bluegiga.com/en-US/products/bluetooth-4.0-modules/ble112-bluetooth--smart-module/)
* RedBear [BLEMini](http://redbearlab.com/blemini/)
* [TI SensorTag](http://www.ti.com/ww/en/wireless_connectivity/sensortag/index.shtml?DCMP=PPC_Google_TI&k_clickid=4854425a-ed82-7149-1ab5-00006ef0a4a3)
 * Sandeep's [node.js library for sensorTag](https://github.com/sandeepmistry/node-sensortag)
* DeviceFactory [DF1](http://devicefactory.com/df1/)
* DeviceFactory [device catalog](https://github.com/devicefactory/share/blob/master/docs/ble_product_catalog.md)
* Guides for nRF Studio Go
* Guides for BGScript
 * http://tlfabian.blogspot.com/2013/05/programming-bluegiga-ble112-bluetooth.html
 * http://blog.bluetooth-smart.com/2012/09/16/programming-the-ble112-using-bgscript/
 * http://edisontus.blogspot.com/2014/01/getting-started-with-development.html
