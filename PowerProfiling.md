# Power Profiling
In order to have an accurate estimate for the amount of time that the system can last on battery power, it is important to have information regarding power consumption of the system in various operating modes.

To this end, the system (v3.0+) incorporates a means to determine the power consumption of the sensor node as it performs various operations in various power modes.

![To perform power profiling, the Sensor Node is attached to the Node Analyzer, which monitors the power consumption of the Sensor Node.](img/power_profiling_overview.png "To perform power profiling, the Sensor Node is attached to the Node Analyzer, which monitors the power consumption of the Sensor Node.")

## Profiling Setup

![The power profiling setup consists of the Node Analyzer being connected to the Sensor Node while the Node Analyzer monitors power consumption and relays this information to the connected computer.](img/power_profiling_setup.png "The power profiling setup consists of the Node Analyzer being connected to the Sensor Node while the Node Analyzer monitors power consumption and relays this information to the connected computer.")

### Node Analyzer
The Node Analyzer contains: a variable voltage regulator whose output voltage is set by the Node Analyzer controller; a power monitor, used to measure the power consumption of the Sensor Node; and a UART-to-USB converter for communication with a computer.

![The Node Analyzer.](img/node_analyzer_block_diagram.png "The Node Analyzer.")

The Node Analyzer has been configured to be able to be flashed with the Arduino bootloader, allowing Arduino sketches to be used for firmware development.

#### Variable Voltage Regulator
The variable voltage regulator consists of an adjustable voltage regulator (AP7331) and a digital potentiometer (MCP4017) placed in its feedback path.

By varying the potentiometer's resistance, the output of the regulator can be varried between 0.8V and 3.2V.


![The Node Analyzer.](img/node_analyzer_variable_voltage_regulator.png "The Node Analyzer.")

The variable voltage regulator is attached to the I2C bus at address 0x40.

Writing to the digital potentiometer sets the output voltage according to the following equation:
> V<sub>out</sub>=0.4 \* (1 + ((100k * N / 127) + 100) / 14.3k)
* where N is the value written at the digital potentiometer's address

NOTE: The regulator output will clamp to ~0.8V if commanded below 0.8V.

The desired output voltage can be calculated using the following equation:
> N = ((25 \* V<sub>desired</sub> - 10) \* 14.3 - 1) * 0.127
* where V<sub>desired</sub> is the desired output voltage between 0.8V and 3.2V.

#### Power monitor
The power monitor IC (INA219) uses a shunt resistor to measure the voltage drop across a known resistance in order to calculate power consumption. The power monitor allows the Node Analyzer to continually measure the power utilization of the sensor node as it operates.


The power monitor (INA219) is attached to the I2C bus at address 0x2F (v3.0 Node Analyzers had a hardware issue that forced their address to be 0x2E).


#### UART-to-USB Interface
THe UART-to-USB interface uses a FT230X to convert the UART output of the ATMEGA328P into a virtual serial port that can be used by the Node Analyzer Companion Software (NACS), or any other appropriate software.

### Sensor Node

### Node Analyzer Companion Software (NACS)
The Node Analyzer Companion Software (NACS) is a Java program written to interface with the Node Analyzer in order to log and control the power profiling process.

NACS is responsible for storing the sampled power measurements while also controlling the overall profiling procedure.

![The Node Analyzer/NACS Interface.](img/nacs_interface.png "The Node Analyzer/NACS Interface.")


## Power Profiles
Below is a table of defined power profiles:

Profile ID | Objective                               | Description                                      | Profile Flow            | Notes
:--------- | :-------------------------------------- | :----------------------------------------------- | :---------------------- | :------------------------------------------------
10         | Get baseline consumtion metric for LPM3 | Sleep in LPM3 for 10 ms with radio in sleep      | Sleep in LPM3 for 10 ms | Ensure that Radio is in sleep mode and XT2OFF = 1
11         | Get baseline consumtion metric for LPM2 | Sleep in LPM2 for 10 ms with radio in sleep      | Sleep in LPM2 for 10 ms | Ensure that Radio is in sleep mode and XT2OFF = 1
12         | Get baseline consumtion metric for LPM1 | Sleep in LPM1 for 10 ms with radio in sleep      | Sleep in LPM1 for 10 ms | Ensure that Radio is in sleep mode and XT2OFF = 1
13         | Get baseline consumtion metric for LPM0 | Sleep in LPM0 for 10 ms with radio in sleep      | Sleep in LPM0 for 10 ms | Ensure that Radio is in sleep mode and XT2OFF = 1
14         | Get baseline for LPM3 and Radio IDLE    | Sleep in LPM3 for 10 ms with radio in IDLE mode  | Sleep in LPM3 for 10 ms | Ensure that Radio is in IDLE mode
15         | Get baseline for LPM2 and Radio IDLE    | Sleep in LPM2 for 10 ms with radio in IDLE mode | Sleep in LPM2 for 10 ms | Ensure that Radio is in IDLE mode
16         | Get baseline for LPM1 and Radio IDLE    | Sleep in LPM1 for 10 ms with radio in IDLE mode | Sleep in LPM1 for 10 ms | Ensure that Radio is in IDLE mode
17         | Get baseline for LPM0 and Radio IDLE    | Sleep in LPM0 for 10 ms with radio in IDLE mode | Sleep in LPM0 for 10 ms | Ensure that Radio is in IDLE mode
18         | Get baseline for LPM3 and Radio RX      | Sleep in LPM3 for 10 ms with radio in RX mode    | Sleep in LPM3 for 10 ms | Ensure that Radio is in RX mode, auto calibration on transition from RX/TX to IDLE (FS_AUTOCAL=2)
19         | Get baseline for LPM2 and Radio RX      | Sleep in LPM2 for 10 ms with radio in RX mode   | Sleep in LPM2 for 10 ms | Ensure that Radio is in RX mode, auto calibration on transition from RX/TX to IDLE (FS_AUTOCAL=2)
20         | Get baseline for LPM1 and Radio RX      | Sleep in LPM1 for 10 ms with radio in RX mode   | Sleep in LPM1 for 10 ms | Ensure that Radio is in RX mode, auto calibration on transition from RX/TX to IDLE (FS_AUTOCAL=2)
21         | Get baseline for LPM0 and Radio RX      | Sleep in LPM0 for 10 ms with radio in RX mode   | Sleep in LPM0 for 10 ms | Ensure that Radio is in RX mode, auto calibration on transition from RX/TX to IDLE (FS_AUTOCAL=2)
50         | Wake & transmit profile for 64 bytes    | Sleep in LPM3 for 1s, wake, transmit 64 bytes, sleep in LPM3 for 100ms |  1. Sleep in LP3 for 1 second<br/>2. Wake, transition to TX mode, and transmit 64 bytes over radio interface<br/>3. Return to sleep in LPM3 mode for 100ms.     |    Ensure that Radio is in RX mode, auto calibration on transition from RX/TX to IDLE (FS_AUTOCAL=2)
51         | Check WOR power Consumption             | Radio wakes every 125ms to listen for an incoming packet. The radio waits for up to 15.6ms for a packet and transitions to sleep if no packet is received.   |    1. Disable WOR (Set WORCTRL.ACLK_PD=1)<br/>2. Configure WOR timing<br/>3. Put radio into SLEEP mode<br/>4. Enable WOR interrupts (EVENT0=RFIFG14, EVENT1=RFIFG14)<br/>5. Enable WOR (WORCTRL.ACLK_PD=0)<br/>6. Processor sleep in LPM3 until WOR (EVENT0) interrupt<br/>7. Processor sends strobe SIDLE to wake the radio core<br/>8. Processor sleep in LPM3 until WOR (EVENT1) interrupt<br/>9. Processor exits sleep for 89us minimum (use a timer for this) to transition from IDLE to RX mode (See Section 25.2.4 for why)         |      See 25.3.3.7.3 in the CC430 User's Guide For how to configure WOR<br/><hr/>* WOR_RES=0<hr/>* EVENT0 Time: WOREVT1 = 0x10, WOREVT0 = 0x00<hr/>* RX Timeout: MCSM2.RX_TIME = 0 => 15.6ms
