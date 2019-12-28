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
showTape(1,10,0x0000ff);
````

# Adding new letters/symbols

After while i want to change text "I love ELE" to "I :heart: ELE".

So hot to add new letter/symbol? In this example heart.

Let`s start:
1. Letter/Symbol must be 8x5.

![](https://github.com/Brewqser/Cube888RGB/blob/master/images%20for%20wiki/8x5%20letter.PNG)

2. Split the matrix into columns.
3. Columns to 8 bit numbers.
````
In the moust letf column is 0b00011000 then 0b00111100, 0b00011110, 0b00111100, 0b00011000.
Decimal : 24, 60, 30, 60, 24.
````
3. Add one to "numLetters" definition.

![](https://github.com/Brewqser/Cube888RGB/blob/master/images%20for%20wiki/numLetters%20definition.PNG)

![](https://github.com/Brewqser/Cube888RGB/blob/master/images%20for%20wiki/numLetters%20definition1.PNG)

4. In function "initLetters" add another letter definition.

![](https://github.com/Brewqser/Cube888RGB/blob/master/images%20for%20wiki/initLetter.PNG)

5. In "chartoletter" function add if statement that links unused char character to new letter.

![](https://github.com/Brewqser/Cube888RGB/blob/master/images%20for%20wiki/chartoletter.PNG)

6. Done

