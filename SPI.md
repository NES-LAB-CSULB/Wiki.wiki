# SPI
Serial Peripheral Interface (SPI) is the interface chosen for communication between the sensor and the CC430.

## Introduction
SPI is a sychronous serial communication interface wherein a single bus master controls the data transfer and bus access for all devices on the bus. SPI is a *de facto* standard and has, as such, much variability among names of signals and definitions. Care must be taken to ensure the communication protocol matches the datasheet interface, the most common definitions are used here.

![A single master, single slave SPI bus.](img/spi_single_slave.png "A single master, single slave SPI bus.")

Most SPI implementations use what is generally referred to as a 4-wire configuration:

Common Signal Name | Meaning              | Description
:----- | :------------------- | :----------
MOSI   | Master Out, Slave In | SPI master output, driven by master to slave
MISO   | Master In, Slave Out | SPI master input, driven by slave to master
SCLK/SCK/SPC   | Serial Clock         | SPI clock - everything is synchronous to this clock; drivem by the master
CS/SS     | Chip/Slave Select | Selects the active device(s) to respond to SPI operation; controlled by the master

SPI can largely be thought of as connecting two shift registers from physically separate devices using a common clock source.

![SPI can be viewed as multiple shift registers connected together and clocked by a single source.](img/spi_as_shift_register.png "SPI can be viewed as multiple shift registers connected together and clocked by a single source.")


### Clock Polarity and Phase
As SPI is a synchronous interface, all active devices on a bus must agree on which edge data will be transfered and on which edge data might be updated.

The **clock polarity** (CPOL) describes which state the clock line will idle (default state when no bus transaction is occuring) at.

Clock Polarity | Description
-------------- | -----------
CPOL = 0       | Clock will idle at logic 0; leading edge is a rising edge.
CPOL = 1       | Clock will idle at logic 1; leading edge is a falling edge.

The **clock phase** (CPHA) describes which edge will see the reading of data and which will clock data updates (one bit shift, updating output values).

Clock Phase | Description
-------------- | -----------
CPHA = 0       | Data is updated at the falling edge, and read after the rising edge.
CPHA = 1       | Data is updated at the rising edge, and read after the falling edge.


![Functional effects on a single SPI transaction when using various parameters for CPOL and CPHA.](img/spi_clock_polarity_and_phase.png "Functional effects on a single SPI transaction when using various parameters for CPOL and CPHA.")

### SPI Slave Devices
Slave devices (typically sensors) will often not label their data signals as MISO/MOSI, since the signals with respect to the slave device can never be the master. Most slave devices will have their SPI signals as follows:

SPI Slave Signal Name | Standard SPI Signal Name
--------------------- | ------------------------
SDO (Slave Data Out)  | MISO
SDI (Slave Data In)   | MOSI

## Differences with TI's SPI Definition
Texas Instruments (as a fairly unique stance) refers to the above interface as a 3-wire interface (they do not count the chip select signal), and refers to their own addition to the SPI standard allowing for multiple bus masters as a 4-wire interface (Slave Transmit Enable (STE) is used to signal that a slave would like master control of the bus).

Moreover, TI has taken to referring to MISO and MOSI as SOMI and SIMO, respectively. The acronym order doesn't change the functionality of the signal.

## Implementation
The implementation used for revision 3.0+ is as below:
![The Sensor Node implementation of the SPI interface between the CC430 and the on-board sensor.](img/cc430_spi.png "The Sensor Node implementation of the SPI interface between the CC430 and the on-board sensor.")

### Magnetometer (LIS3MDL)
The [LIS3MDL](http://www.st.com/en/mems-and-sensors/lis3mdl.html) (magnetometer) expects that the clock idles high and data is updated at the falling edges and read at the rising edges (CPOL=1 & CPHA=1).

The LIS3MDL adds an extra layer on top of basic SPI. The first byte written to the sensor is the 6-bit address with bit 6 representing a multiple/single byte transaction and bit 7 indicating a read/write operation. The following byte will contain the desired data as indicated in the first byte.

![LIS3MDL timing diagram for a single SPI transaction.](img/spi_timing_lis3mdl.png "LIS3MDL timing diagram for a single SPI transaction.")
