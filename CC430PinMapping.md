# Pin Mapping in the CC430
The CC430 has great flexibility in terms of routing peripheral signals to physical pins.

> Note: The default port mapping configuration is shown in the device-specific datasheet.

See the Port Mapping Controller section (chapter 9, rev. E) in the [CC430 Family Datasheet](http://www.ti.com/lit/pdf/slau259) for more information.

Below is the simplified I/O circuitry for a mappable pin:

![The simplified circuitry for a port pin, Px.y.](img/cc430_simplified_pin_circuitry.png "The simplified circuitry for a port pin, Px.y.")

## Port Mapping
For each port pin, Px.y, with mapping functionality, an 8-bit mapping register, `PxMAPy`, is available. Writing a given value to this register will cause the indicated peripheral signal to be presented to the pin (secondary source selection must still be set appropriately). The peripheral signal mapping values can be found in the device-specific datasheet.

Setting this register to a certain value maps a module's signals to the respective port pin Px.y.

### Port Function selection
By default, all I/O pins are set to input and are sourced from the GPIO functionality. In order to select a peripheral signal to be routed to the pin, the corresponding `PxSEL` register bit must be set (PxSEL.y).

![The PxMAPy register maps values from the device-specific datasheet to route peripheral signals to the associated pin (Px.y).](img/cc430_pin_mappping.png "The PxMAPy register maps values from the device-specific datasheet to route peripheral signals to the associated pin (Px.y).")

### CC430F5137 Port Mapping

Port mapping for the CC430F5137 (see the device-specific datasheet, Table 9, rev. H, for more information):

VALUE | PxMAPy MNEMONIC
----- | --------------------
0     | PM_NONE
1     | PM_TA0CLK/PM_CBOUT0
2     | PM_CBOUT/1PM_TA1CLK
3     | PM_ACLK
4     | PM_MCLK
5     | PM_SMCLK
6     | PM_RTCCLK
7     | PM_ADC12CLK/PM_DMAE0
8     | PM_SVMOUT
9     | PM_TA0CCR0A
10    | PM_TA0CCR1A
11    | PM_TA0CCR2A
12    | PM_TA0CCR3A
13    | PM_TA0CCR4A
14    | PM_TA1CCR0A
15    | PM_TA1CCR1A
16    | PM_TA1CCR2A
17    | PM_UCA0RXD/PM_UCA0SOMI
18    | PM_UCA0TXD/PM_UCA0SIMO
19    | PM_UCA0CLK/PM_UCB0STE
20    | PM_UCB0SOMI/PM_UCB0SCL
21    | PM_UCB0SIMO/PM_UCB0SDA
22    | PM_UCB0CLK/PM_UCA0STE
23    | PM_RFGDO0
24    | PM_RFGDO1
25    | PM_RFGDO2
26    | Reserved

## Port Mapping Access
To prevent unintended changes to the port mapping, changes to the port mapping must first enter a password into the `PMAPKEYID` register.

Access is granted when the appropriate key (0x2D52) is written to this register and expires after 32 instructions (the count is reset after any access to the port mapping controller), or if an invalid key is written to the `PMAPKEYID` register.

## Example
Below is an example of how the port mapping process can be performed in C:
```c
...
// Get write-access to port mapping registers
PMAPKEYID = 0x2D52;

// PxMAPy defines which peripheral the pin is mapped to
// Map UCB0SOMI (SPI MISO) input to P1.2
P1MAP2 = PM_UCB0SOMI;

// Map UCB0SIMO (SPI MOSI) output to P1.3
P1MAP3 = PM_UCB0SIMO;

// Map UCB0CLK (SPI SCLK) output to P1.4
P1MAP4 = PM_UCB0CLK;

// Lock port mapping registers
PMAPKEYID = 0;

// Select bits 2, 3, and 4 to map the peripheral to the I/O pin
P1SEL |= BIT2 + BIT3 + BIT4;
...
```
