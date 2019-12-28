# Global variables

# Initialization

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

