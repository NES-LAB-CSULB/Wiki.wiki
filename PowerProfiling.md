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
