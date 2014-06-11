# Introduction

There are a couple goals to this Doc-a-thon.

The first is to gather, or write, as much documentation as we can about the various Bluetooth LE devices we've collectively tried out or used regularly.

The second is to write some best practices on how to write an API for a Bluetooth LE device.

The intended audience for this is the casual programmer. We're assuming you've had an introduction to programming, most likely in something like [Arduino](http://www.arduino.cc),[Processing](http://www.processing.org),[PhoneGap](http://www.phonegap.com), or [node.js](http://www.nodejs.org). We assume you know basically what Bluetooth LE is, and that it's different from Bluetooth 2.0. We don't assume you're a professional programmer, and we'll do what we can to give you introductions to concepts you may not be familiar with as we go.

#To Do
* Write/find a good short overview of BLE vs BL2.0
* Getting Started page for each board/library
* Al: finish overview of the different BLE boards and products
* Full walkthrough of creating a custom service in nRFGoStudio
* Installing BGScript and CC Debugger on Mac?
* Full walkthrough of doing same in BGScript
* Tackle the phoneGap Plugin

* Sandeep: write a guide to getting NrfGoStudio working on the Mac

#Getting Started Guides
* [An overview of Bluetooth LE](Introduction-to-Bluetooth-LE)
* [Software and Hardware Guide](Software-and-Hardware)
* Adafruit's [Introduction to Bluetooth LE](https://learn.adafruit.com/introduction-to-bluetooth-low-energy/introduction)


#List of Devices and Libraries
* [Getting Started with nRF Studio Go on OSX or Linux](Getting-Started-with-nRF-Studio-Go-on-OSX-and-Linux)
* Sandeep's [noble library](https://github.com/sandeepmistry/noble) for creating BLE central devices in node.js
* Sandeep's [bleno library](https://github.com/sandeepmistry/bleno) for creating BLE peripheral devices in node.js
* nrf8001 bluetooth chip
 * Adafruit's [nrf8001 board](https://www.adafruit.com/products/1697) 
 * [library for the Adafruit board](https://github.com/adafruit/Adafruit_nRF8001/)
 * [Getting Started guide](https://learn.adafruit.com/getting-started-with-the-nrf8001-bluefruit-le-breakout) for the Adafruit board
 * [Guan's Arduino library](https://github.com/guanix/arduino-nrf8001) for the nrf8001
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

