# System Overview
This system intends to classify and uniquely identify vehicles as they pass through the system.

The system is comprised of multiple wireless sensor nodes embedded in the pavement beneath the flow of traffic. As a vehicle passes over the sensors, they measure attributes of the vehicle and report them to the base station.

![The system consists of wireless sensors embedded in the pavement which communicate back to a base station.](img/deployment1.png "The system consists of wireless sensors embedded in the pavement which communicate back to a base station.")

# Firmware Development
To begin firmware development, you will need:
- Code Composer Studio: [available from Texas Instruments](http://www.ti.com/tool/CCSTUDIO)
+ MSP430 Compiler v17.6 (or later, 17.x versions)
 - can be installed during CCS installation process, or later via `Help` > `Install New Software` and search for the apropriate compiler
- TI-RTOS for the MSP430
- Some Git program (see [[Using Git|UsingGit]] for more information)

## Coding Conventions
Before you begin committing code, please read through the [[Coding Standards|CodingStandards]] to learn how the code should be written and formatted for better readability and consistency.

## Importing Code Composer Projects into a workspace
To import an existing project into your workspace, go to `File` > `Import` > `Code Composer Studio` > `Existing CCS/CCE Eclipse Projects` and navigate to the directory where your local copy resides.
> It is recommended that you link your project from your local repository's location. This grants you the ability to push commits and fetch changes directly to your CCS projects.

+ If a project fails to import due to a missing compiler definition, ensure you are attempting to import the project via the process described above.
 * If you still are experiencing issues with the compiler version, install the indicated compiler version using [the method described on TI's website](http://processors.wiki.ti.com/index.php/Compiler_Updates#Install_new_features).

## Building the Documentation
[Doxygen](http://www.stack.nl/~dimitri/doxygen/) is used to build the documentation for this project.

Doxygen can create documentation in the following formats:
* HTML
* LaTeX (can be converted into a PDF using other software)
* man pages
* RTF
* XML
* DocBook


Doxygen comments will often be either single-line comments (`///`) or multiline comments with an extra asterisk at the beginning (`/** ... */`), for example:

	/// <- a single line Doxygen comment

	below is a multiline, Doxygen comment
	/**  <- start of Doxygen comment block
	 *
	 ...
	 *
	 */ <- end of Doxygen comment block /*


Doxygen also has a set of [special commands](http://www.stack.nl/~dimitri/doxygen/manual/commands.html) that are used to denote important parts of the source code for documentation purposes.

Special commands have the form `@command` or `\command`, where 'command' is the
special command to use (e.g. `@author Tim Shuck` commands Doxygen to treat
'Tim Shuck' as the author for the documented code).

In addition to the information here, it may be beneficial for you to look at a [Doxygen tutorial](https://www.stack.nl/~dimitri/doxygen/manual/docblocks.html).

### Support Software
While optional, the following software can help you get up and running with documentation.

#### Eclox - a Doxygen Frontend for Eclipse
Eclipse (which Code Composer Studio is based on) offers a plugin called [eclox](https://marketplace.eclipse.org/content/eclox)
which can be used to run Doxygen from within Code Composer Studio.

##### Installing eclox within CCS
To install eclox from within Code Composer Studio:
1. Go to `Help`->`Eclipse Marketplace`
2. Search for 'eclox'
3. Select 'Install eclox'

#### Graphviz - Graph Visualization Software
[Graphviz](http://www.graphviz.org/) is open source graph visualization software
which Doxygen uses to generate dependancy figures and other graphics.

##### Installing Graphviz
Graphviz is open source software and may be downloaded from [their website](http://www.graphviz.org/Download.php).

## Firmware Designs
* Basic TX/RX firmware for transmitting raw sensor data from a transmitting node to a receiving node.
* [[Power Profiling firmware|PowerProfiling]]


## Miscellaneous Topics
* [[Using Git|UsingGit]]
* [[Decision Trees | DecisionTrees]]
* [[SPI|SPI]]
* [[CC430 Pin Mapping|CC430PinMapping]]
