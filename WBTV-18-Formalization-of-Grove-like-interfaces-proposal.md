## Introduction
This document defines an interface for connecting 
“client-like” devices(servos, lights, sensors, etc), to “master-like” devices, using a direct analog link, in a manner than is compatible with common electronic blocks. This interface is intended for point-to-point connections over distances under 3 meters.

## Connector

The connector is to have at minimum 3 pins, and should be polarized. Pin 0 should always be GND/0V, and pin 1 should always be +5v PWR. Pins 2-N should be referred to as SIG0-SIGn.

Pins are to be identified with pin 0 on the left when looking into the female housing with the polarizing element(tab, etc) facing up, or using the standard numbering scheme when the connector used has one.

Where a four-pin connector is used with a device requiring only one signal, SIG1 should be used to carry such.

Where the connector is polarized by means of a notch or groove on one side as opposed to by a device at the top, or bottom, pin 0 should be the pin farthest from said polarizing element.

Where a connector defines a numbering scheme, that numbering scheme is to be used.

Devices should be designed to avoid frequent disconnection and reconnection of pin-header like connectors. They should not be used as the normal charging connector.

Where a consumer-like device(A device that will typically be used without modification) is provided with a WBTV18 interface, that interface should use an RJ9 or RJ14 jack, or another connector rated for at least 500 connect-disconnect cycles.

Consumer-like devices with a WBTV18 connection to the outside world should withstand at minimum an 8kV HBM discharge to any signal pin, and should survive a direct connection of any pin to a minimum of -10 to +25V, in addition to the normal WBTV18 standards.
## Electrical
PWR is to be maintained at 0 to 5.5v, and no device may supply more than 1.5A or consume more than 

1A. Two devices both supplying power must not be damaged if connected together.

Devices must survive a direct short between any signal pin and any voltage between -2.5v and +5v. 

Devices must not output any voltage less than 0V or greater than 5.5v on any signal pin, exceptiing where current is limited to 0.1mA, in which case voltage may not exceed +-15V.

Devices that are powered via the interface may not output more than their supply voltage via either signal pin.

Devices should have reasonable protection against static discharge.

No more than three devices supplying power should be connected together.

Where I2C is used, pullup strength should be 10Kohms to 3.3v, and when using a four pin connector with I2C, SIG0 should be mapped to SDA, while SIG1 should be mapped to SCL.

Where full-duplex UART is used, the “client-like” device should receive on SIG0 and transmit on SIG1.

Where open-collector signalling of any sort is used, pullups should be 10K to 3.3v






