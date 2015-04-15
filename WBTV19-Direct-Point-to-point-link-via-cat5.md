## Introduction
This document defines an interface for connecting devices in a point-to-point manner over distances on the order of ten meters, while ensuring that no damage will occur if devices are incorrectly connected.

This interface does not attempt to ensure that all compliant devices will be compatible in any useful manner, but only to prevent damage and provide consistency of cables, connectors, and pin assignments for simple point to point connections such as 0-10v sensors, indicator lights, etc.

As in WBTV18, the standard is intended to connect “master-like” devices to “client-like” devices, with identical meaning as in  WBTV18.

## Connector and Pinout
This interface is primarily intended to be used with category 5 cabling and common 8P8C(commonly known as RJ45) connectors. Pin numbering is to follow the typical cat5 numbering scheme(Pin 1 is on the left when looking into the male connector with the locking tab facing up)

This interface is not suggested to be used with RJ14 or RJ9 cables due to the common use of such with low voltages, and the higher allowed voltages of WBTV19. Instead WBTV18 is suggested for such connectors. 

When the interface is used with CAT5 cable, and Where not needed for some other purpose, pins 7 and 8 should always be used for 0v/GND, and pins 4 and 5 should be used for the primary power voltage.

All other CAT5 pins should be considered general purpose signal or power pins which may be used for any purpose subject to the electrical specifications.

When used with any other cabling, pin assignment is undefined.

## Electrical
A device may supply up to 600mA via the interface. Even when wires are combined as is suggested for power and ground, current may not exceed 600mA in parallel wire pairs due to the possibility of a single wire break.

Devices may supply power at any voltage up to 32VDC.

All devices must tolerate a direct short of any pin or combination of pins to any voltage between -15V and +35V for an indefinite period in any state.

All devices must withstand at minimum 10kV HBM applied to any pin.

Devices may apply any voltage of greater than 0V and less than 32VDC to any pin as long as current is limited to 600mA.

Devices may apply up to 15V of negative voltage to any pin so long as current is limited to10mA.

No device may supply a power supply that may be reversed or use alternating current on pins 7 and 8 or  4 and 5 of an 8P8 connector.

Two devices that both supply power must not be damaged or cause current in excess of 600mA if connected together. 