# Setup
I am using MDK-ARM IDE named "Keil v5" and OpenSDA. If you are using any other IDE I'm sure that you can handle its installation. Also you need Freedom KL46Z board (this library is created intentionally for this). After all you also need hundreds of Pl9823 LEDs to create "cube" or as in this project only one wall (I suggest starting with making a cube).

# Creating Project (Keli v5)

After installing the IDE, you should install packages such as:
* Freescale Kinetis KLxx Series Device Support and Examples version: 1.3.0
* Keil MDK-ARM Professional Middleware for ARM Cortex-M based devices version: 6.1.1
* CMSIS (Cortex Microcontroller Software Interface Standard) version: 4.1.1 

You can find this packages using [this](http://www.keil.com/dd2/Pack/) website.

### Then you can create new project
1. Click File->New uVision Project...
2. Choose location.
3. In Select Device for Target choose board you are using (in my case i choose NXP->KLxx Series->KL4x->MKL46Z256xxx4).
![](https://github.com/Brewqser/Cube888RGB/blob/master/images%20for%20wiki/Select_Device.png)
4. In Manage Run-Time Environment Select CMSIS->Core and Device->Startup.
![](https://github.com/Brewqser/Cube888RGB/blob/master/images%20for%20wiki/Manage%20RTE.png)
5. Change "Target 1" name to something more appropriate (e.g. "Leds")
6. Change "Source Group 1" name to "src".
7. In src create .c file named main and write in it code below then compile project.
````
#include "MKL46Z4.h"

int main (void) 
{

}
````
8. In Device->system_MKL46Z4.c(Startup) change line
````
#define CLOCK_SETUP     0
````
to 
````
#define CLOCK_SETUP     1
````
9. You are redy to go.

# Inastall and initialize library.

1. Download this repo.
2. From Cube888RGB/library copy PL9823.h and Pl9823.c files to your Project`s file.
3. Add PL9823.c to src file (PPM(on src file)->Add existing files and choose PL9823.c).
4. Include PL9823.h file in main.c.
5. In main function write "initPL9823();".

If everything compiles without errors and warnings then everything has been set correctly and you can start using this library.
