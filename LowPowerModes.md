# CC430 Low Power Modes
The CC430 has several Low Power Modes (LPM), used to ensure lower power utilization throughout the device according to the selected LPM mode.

The low-power modes (LPM0 through LPM4) are configured with the CPUOFF, OSCOFF, SCG0, and SCG1 bits in the Status Register (SR).

## Low Power Modes
Below is an overview of the various low power modes of hte CC430, see Table 1-2 (rev. E) in the [CC430 Family Datasheet](http://www.ti.com/lit/pdf/slau259) for more information.

Mode                    | Description
----------------------- | ------------
Active Mode (AM)        | All clocks & CPU are active
Low-power Mode 0 (LPM0) | <ul><li>CPU: off</li><li>ACLK: on</li><li>SMCLK: optionally active (SMCLKOFF = 0).</li><li>MCLK: off</li><li>FLL: on</li></ul>
Low-power Mode 1 (LPM1) | <ul><li>CPU: off</li><li>ACLK: on</li><li>SMCLK: optionally active (SMCLKOFF = 0).</li><li>MCLK: off</li><li>FLL: off</li></ul>
Low-power Mode 2 (LPM2) | <ul><li>CPU: off</li><li>ACLK: on</li><li>SMCLK: off</li><li>DCOCLK: off</li><li>MCLK: off</li><li>FLL: off</li><li>DCO dc-generator: on</li></ul>
Low-power Mode 3 (LPM3) | <ul><li>CPU: off</li><li>ACLK: on</li><li>SMCLK: off</li><li>DCOCLK: off</li><li>MCLK: off</li><li>FLL: off</li><li>DCO dc-generator: off</li></ul>
Low-power Mode 4 (LPM4) | <ul><li>CPU: off</li><li>ACLK: off</li><li>SMCLK: off</li><li>DCOCLK: off</li><li>MCLK: off</li><li>FLL: off</li><li>DCO dc-generator: off</li></ul>

## CC430F5137 Wake Times
Below is a tbale of the times it will take for the CC430 to wake up from various operating conditions.

Paramter    | Description | Min | Typical | Max
----------- | :---------- | :-: | :-----: | :-:
t<sub>WAKE-UP-FAST</sub> | Wake up time from LPM2/3/4 to AM | - | - | 6us
t<sub>WAKE-UP-SLOW</sub> | Wake up time from LPM2/3/4 to AM | - | 150us | 165us
t<sub>WAKE-UP-RESET</sub> | Wake up time from RST or BOR event to AM | - | 2ms | 3ms

## Example Code
Go to sleep:
```c
// enter sleep (LPM3) with interrupts enabled
__bis_SR_register(LPM3_bits + GIE);
...
// enter sleep (LPM0) with interrupts enabled
__bis_SR_register(LPM0_bits + GIE);
```
Wake from sleep:
```c
// if you were asleep, wake up (by clearing the appropriate bits in the status register)
__bic_SR_register_on_exit(LPM4_bits);
__no_operation();
```

## LPMx.5 Low Power Modes
Do not attempt to use the LPMx.5 modes.

Why not?

* The erratasheets list PORT19, noting that the device may not wake up if an external trigger is presented to the processor too soon after sleep entry, causing the device to never wake up.
* The erratasheets list PMM8, noting that current consumption in LPM4.5 is unpredictable and the mode should not be used.
* All RAM and register contents are lost (though I/O pin states are locked upon LPMx.5 entry).

### But I *really*, **_really_** want to use LPM3.5...
Okay, but don't say I didn't warn you.

Wakeup from LPM3.5 is possible via a power sequence, a RST event, RTC event, or from specific I/O, but, remember, thanks to the PORT19 errata, these wakeup conditions cannot be triggered within ~1MCLK period or ~~you're~~ the microcontroller is never waking up again!

#### How to do it?
1. Set all I/Os to general purpose I/Os and configure as needed.
      * To wake the device from LPMx.5 using a pin interrupt, a general-purpose I/O port must be set up for interrupts.
	       * Not all devices include wakeup from LPMx.5 via I/O
		   * Not all inputs with interrupt capability offer wakeup from LPMx.5.
2. Enter LPMx.5 with LPMx.5 entry sequence, enable general interrupts for wake-up:
      * It is not possible to wakeup from LPMx.5 if its respective interrupt flag is already asserted.
	       * *Remember that PORT19 errata-thing from earlier?*
	  * It is recommended that the respective flag be cleared prior to entering LPMx.5.
	  * It is also recommended that GIE = 1 be set prior to entry into LPMx.5. Any pending flags in this case could then be serviced prior to LPMx.5 entry.
      * In Assembly:</br>`MOV.B #PMMPW_H, &PMMCTL0_H` ; Open PMM registers for write </br>`BIS.B #PMMREGOFF, &PMMCTL0_L` ; turn off regulator</br>`BIS #GIE+CPUOFF+OSCOFF+SCG1+SCG0,SR` ; Enter LPMx.5 when PMMREGOFF is set</br></br>In C:<br>`PMAPKEYID = 0x2D52;` // Get write-access to port mapping registers</br>`PMMCTL0 &= ~PMMREGOFF;` // turn off regulator</br>`__bis_SR_register(LPM4_bits + GIE);`
3. Upon entry into LPMx.5, LOCKLPM5 residing in PM5CTL0 of the PMM module is set automatically.
4. An LPMx.5 wakeup event (for example, an edge on a configured wakeup input pin) starts the BOR
entry sequence together with the regulator.
   * All peripheral registers are set to their default conditions
   * Upon exit from LPMx.5, the I/O pins remain locked while LOCKLPM5 remains set.
5. Once in active mode, the I/O configuration and I/O interrupt configuration (that was not retained during LPMx.5) should be restored to the values prior to entering LPMx.5
   * It is recommended to reconfigure the PxIES and PxIE to their previous settings to prevent a false port interrupt from occurring
   * The LOCKLPM5 bit can then be cleared
        * Any changes to the port configuration registers while LOCKLPM5 is set, have no effect on the I/O pins.
6. After enabling the I/O interrupts, the I/O interrupt that caused the wakeup can be serviced indicated by the PxIFG flags.
   * **The PxIFG flag cannot be cleared until the LOCKLPM5 bit has been cleared.**
