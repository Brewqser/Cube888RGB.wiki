# Global variables

In Pl9823.h file there is section called "control variables". As it name says this part of code contains variables that can be change depends on program that you work on.
````
#define Xsize 1 // number of walls
#define Ysize 8 // height of a single wall
#define Zsize 8 // single wall length
#define numLetters 64 // number of all letters
#define tapeLength 10 // length of letters tape (how many letters)

static int pinTable[Xsize] = {0}; // table that conteins pin numbers for walls 
````
Names and coments are self explanatory.

# Initialization

This library only needs to initialize pins that will be used as output. You mast remaber that **all out pins must be on one port** (e,g portB or portE). Any other initializations depends on specific project.

# Show Function

"Main" Function of this library is function called "updateLeds". This function "generate" PWM wave with diffrent duty cycle for 0 and 1. This function was written specially for this project (using student`s methods). Most important is that the function should not be interrupted while executing. So all interupts should be disabled before loop 
````
__disable_irq();	// desable interrupts 
````
and also all interrupts should be enabled after execution.
````
__enable_irq();	        // enable interrupts
````

### Usage
````
updateLeds();
````

# Setting colors

### There are multilpe ways to set colors on a selected diode:

1. using "setColor" function.
````
setColor(1,1,1,0x230023);
````
2. using "setRGB" function.
````
setRGB(1,1,2,0,31,31);
````
3. using "setWhite" function.
````
setWhite(1,1,3);
````

### Ther are also functions to "clear" colors:

1. "clear" function;
````
clear(1,1,2);
````
2. "clearAll" function;
````
clearAll(); 
````

