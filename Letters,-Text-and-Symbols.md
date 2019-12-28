# Introduction

This section describes how to use texts and letters implemented in Pl9823 library. 

Showing text was implemented as a previously prepared tape with letters. Letters / Symbols have been hard coded to save memory and simplify subsequent modifications. 

All Letters are 8x5 (8 pixel height and 5 pixel wide) and **when you create tape, letters are spaces with 1 pixel**

Initially there are implemented numbers 0-9 and letters a-z and A-Z.

Creating text and adding new letters/symbols is relatively speaking simple and only requires knowledge of binary numbers.

# Control variables

Letters tape is implemented for 8x8 Led "Wall" (you can experiment with setting different tapes for different wall but basic version allows you to set only one tape).

### Recommended control variables
````
#define Ysize 8 // height of a single wall
#define Zsize 8 // single wall length

#define tapeLength 10 // length of letters tape (how many letters)
````
See [Control variables](https://github.com/Brewqser/Cube888RGB/wiki/Main-Features)

# Creating Text Tape

To create tape with letters you mast first initialize table with hard coded symbols.
````
initLetters();
````
Only then without any other errors you can create tape with choosen length (text can be shorter).
````
makeTape("I love ELE  ");
````
See that on the end of text there are 2-3 spaces. It healps create some delay between cycled text.

Finally you can send parts of that tape to LEDs with choosen color.
````
showTape(10,0x0000ff);
````

# Adding new letters/symbols