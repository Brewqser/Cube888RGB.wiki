# Introduction 

Library allows to show pixel arts. You can create this without using pixelmator functions but it will be more comfortable. 
Pixel arts should be present on 1x8x8 "wall".

# Showing pixelart 

Before you start you should prepare 8x8 pixels grid with specyfied colors.

Then you need to create a table that looks like this (tip: create it in another file and attach it later).
````
int pixelart [8][8] = 
{
    {c11, c12, c13, c14, c15, c16, c17, c18},
    {c21, c22, c23, c24, c25, c26, c27, c28},
    {c31, c32, c33, c34, c35, c36, c37, c38},
    {c41, c42, c43, c44, c45, c46, c47, c48},
    {c51, c52, c53, c54, c55, c56, c57, c58},
    {c61, c62, c63, c64, c65, c66, c67, c68},
    {c71, c72, c73, c74, c75, c76, c77, c78},
    {c81, c82, c83, c84, c85, c86, c87, c88}
};
````
Where e.g c12 is 0x123132 and it is color for LED with y = 1, z = 2.
Then to update data table 
````
makePixelArt(1, pixelart, 8, 8);
````
After "updateLeds" function your pixelare should by visiable.


# Animation

When you create secound pixelart named "pixelart2" you can display first -> make delay -> display secound -> ....

That will create animation.