This is a draft API for an Arduino library for BLE. Current targets are:

* nRF8001 with nRFgo Studio and `services.h`
* nRF8001 configured directly from Arduino

# Examples

# Classes

## BLEPeripheral

## BLECharacteristic

# Implementation specific considerations

## nRF8001 with nRFgo Studio/services.h

We need to be passed the setup and pipe type data structures from services.h.

`services.h` can tell us the number of pipes (NUMBER_OF_PIPES) and the type of each pipe (SERVICES_PIPE_TYPE_MAPPING_CONTENT). This means that if we are given the SERVICES_PIPE_TYPE_MAPPING_CONTENT data structure, the user only needs to tell us which pipes belong to each services. This could be done with something like:

    BLECharacteristic characteristic(nrf);
    characteristic.addPipe(2);
    characteristic.addPipe(3);

This tells the library that pipes 2 and 3 belong to this characteristic, and the library can figure out what they do.