# Coding Conventions
The following coding standards should be adhered to in order to promote readability and consistency of the code.

## General Conventions
> Magic numbers shall not be used in a conditional test of a while, for, or if statements.

**Example**
<div style="color:green;font-size:20px;font-weight: bold;">DO:</div>
```c
//
#define NUM_SAMPLES (8)
...
for (i = 0; i < NUM_SAMPLES; i++) {...}
...
if (pktCount > NUM_SAMPLES) {...}
```
<div style="color:red;font-size:20px;font-weight: bold;">DO NOT:</div>
```c
// a 'magic number' is used to determine the end of the loop.
for (i = 0; i < 8; i++) {...}
...
if (pktCount > 8) {...} // what does 8 mean?
```


## Naming Conventions
> All header (.h) and source (.c) files must not include whitespace in the file name.

> Any source file containing a main() function shall have the word 'main' in its filename.

### Variable Naming Conventions
> No variable shall have a name that is a keyword of C, C++, or any other well-known
extension of the C programming language.

> Each variable’s name shall be descriptive of its purpose.

> No variable name shall be shorter than 3 characters, excluding loop counters.

> No variable shall have a name that begins with an underscore.

> Integer Types representing 'effectively Boolean' information (e.g. 0 vs. non-zero)
will be prefaced with 'is' to denote the data is used as a flag.

**Example**
```c
// the variable name is descriptive of the information it contains
volatile uint8_t isDataReady = 0;
...
isDataReady = SpiSingleRead(STAUS_REG) & 0x80;
...
if (isDataReady)
{
	// process data
	...
}
```


> Underscores shall not be used to separate words in variable names.

> Variable names shall never have two consecutive upper-case letters.

**Examples**
<div style="color:green;font-size:20px;font-weight: bold;">DO:</div>
```c
uint8_t standardDeviationRatio = 0;
...
#define DEFAULT_OFFSET_X_VALUE (2)
...
initSpiReturnValue = InitSPI();
```
<div style="color:red;font-size:20px;font-weight: bold;">DO NOT:</div>
```c
uint8_t standardDeviationRatio = 0;
...
#define DEFAULT_OFFSET_X_VALUE (2)
...
initSpiReturnValue = InitSPI();
```


#### Variable Name Cases

Variable Type     | Description      | Example
-------------     | ---------------- | --------
local variable    | local variables shall begin with a lowercase character with subsequent words being capitalized.  | standardDeviationRatio
`const` variables | all upper-case letters with underscore to separate. | const uint8_t OFFSET_SAMPLE_COUNT = 5;
`#define` values  | all upper-case letters with underscore to separate. | #define DEFAULT_OFFSET_X_VALUE (2)


## Header File Conventions
Use the [header file template](HeaderFileTemplate.md) when defining new header files.

> Each header file shall contain a preprocessor guard against multiple inclusion, as shown in the example below.

**Example**
```c
#ifndef _SPI_H
#define _SPI_H
...
// code goes here
...
#endif /* _SPI_H */
```

## Source File Conventions
Use the [source file template](SourceFileTemplate.md) when defining new source files.

> Each source file shall be comprised of some or all of the following sections, in the order listed:
* file comment block
* `#include` statements
* data type, constant, and macro definitions
* private function prototypes
* public function bodies
* private function bodies


## Curly Braces
> Braces shall always surround the blocks of code (a.k.a., compound statements), following  `if`, `else`, `switch`, `case`, `while`, `do`, and `for` statements.

> Each left brace (`{`) shall appear by itself on the line below the start of the block it opens. The corresponding right brace (`}`) shall appear by itself in the same position the appropriate number of lines later in the file.


## Parentheses
> Unless it is a single identifier or constant, each operand of the logical `&&` and `||` operators shall be surrounded by parentheses.

**Example**
```c
if ((depth_in_cm > 0) && (depth_in_cm < MAX_DEPTH_IN_CM))
{
    depth_in_ft = convert_depth_to_ft(depth_in_cm);
}
return result;
```
## Special Keywords

### Using `volatile`
> The volatile keyword shall be used whenever appropriate.

Examples include:
* To declare a global variable accessible by any interrupt service routine
* To declare a global variable accessible by two or more tasks
* To declare a pointer to a memory-mapped I/O peripheral register set (e.g., timer_t volatile * const p_timer)
+ To declare a delay loop counter
	* this prevents the loop from being optimized away

### Using `const`
> The const keyword shall be used whenever appropriate.

### Using `char`
> Use of the keyword char shall be restricted to the declaration of and operations concerning strings.

Examples include:
* To declare variables that should not be changed after initialization
* To define call-by-reference function parameters that should not be modified (e.g. `char const * param`)
* To define fields in structs and unions that should not be modified (e.g., in a struct overlay for memory-mapped I/O peripheral registers)
* As a strongly typed alternative to #define for numerical constants

### Forbidden Keywords
The following is a list of forbidden keywords that should never appear in
any of the source code:

Keyword    | Reason
---------- | -------
`short`    | Compiler-specific data size; limits portability
`long`     | Compiler-specific data size; limits portability
`auto`     | Unnecessary historical feature of the C language
`register` | Modern compilers are able to perform the intended function better than humans can.
`goto`     | Can be abused (what can't in C!?) to produce spaghetti code.

## Integer Data Types
Integer data types should extend from the [`<stdint.h>`](https://en.wikibooks.org/wiki/C_Programming/stdint.h) types which denote type size information. This improves portability and reduces the number of errors created while assuming data sizes that may change with compiler specifications.
* this means `<stdint.h>` needs to be referenced by each of the header files.

> Use the fixed width data types in place of `char`, `short`, `int`, `long`, or `long long`


### `<stdint.h>` Data types to use
Specifier | Signing  | Bits | Bytes | Minimum Value              | Maximum Value
--------- | :------: | :--: | :---: | :------------------------: | :-------------------------:
int8_t    | Signed   | 8    |  1    | −128                       | 127
uint8_t   | Unsigned | 8    |  1    | 0                          | 255
int16_t   | Signed   | 16   |  2    | −32,768                     | 32,767
uint16_t  | Unsigned | 16   |  2    | 0                          | 65,535
int32_t   | Signed   | 32   |  4    | −2,147,483,648              | 2,147,483,647
uint32_t  | Unsigned | 32   |  4    | 0                          | 4,294,967,295
int64_t   | Signed   | 64   |  8    | −9,223,372,036,854,775,808 | 9,223,372,036,854,775,807
uint64_t  | Unsigned | 64   |  8    | 0                          | 18,446,744,073,709,551,615

**Example**
<div style="color:green;font-size:20px;font-weight: bold;">DO:</div>
```c
uint8_t variableName; // <- 8-bit unsigned variable
...
int32_t variable2; // <- 32-bit signed variable
```
<div style="color:red;font-size:20px;font-weight: bold;">DO NOT:</div>
```c
unsigned char variableName; // <- 8-bit unsigned variable
...
int variable2; // <- compiler-specific size signed variable
```

## Whitespace Rules
> Each of the keywords `if`, `else`, `while`, `for`, and `switch` shall always be followed by one space.

> Each of the assignment operators =, +=, -=, *=, /=, %=, &=, |=, ^=, ~=, and != shall always be preceded and followed by one space.

> Each of the binary operators +, -, *, /, %, <, <=, >, >=, ==, !=, <<, >>, &, |, ^, &&, and || shall always be preceded and followed by one space.

**Example**
<div style="color:green;font-size:20px;font-weight: bold;">DO:</div>
```c
CTRLREG = BIT0 + BIT2;
...
if ((index <= arrayCount) && (arrayCount > minimumCount)) {...}
```

<div style="color:red;font-size:20px;font-weight: bold;">DO NOT:</div>
```c
CTRLREG=BIT0+BIT2;
...
if ((index<=arrayCount)&&(arrayCount>minimumCount)) {...}
```

> The pointer operators * and & shall be written with a space on the operand side
when being declared, and without a space otherwise.

**Example**
<div style="color:green;font-size:20px;font-weight: bold;">DO:</div>
```c
uint8_t* dataPtr = &data;
...
data = *dataPtr;
```

<div style="color:red;font-size:20px;font-weight: bold;">DO NOT:</div>
```c
uint8_t * dataPtr = & data;
...
data = * dataPtr;
```

> Each comma separating function parameters shall always be followed by one space.

> Each semicolon shall follow the statement it terminates without a preceding space.

## Indentation Rules
> Within a switch statement, each case statement should be indented; the contents
of the case block should be indented once more within hte curly brackets.

**Example**
<div style="color:green;font-size:20px;font-weight: bold;">DO:</div>
```c
switch (err)
{
    case ERR_THE_FIRST:
	{
        ...
    	break;
	}
	case ERR_THE_SECOND:
	{
        ...
    	break;
	}
    default:
	{
        ...
    	break;
	}
}
```


## Documentation
Each module and function shall be commented in a manner suitable for automatic
documentation generation via [Doxygen](http://www.stack.nl/~dimitri/doxygen/).
