Pascal's Dots is designed to move a changing number of "Dots" about the screen by imbuing each with the ability to seek and acquire a target (x,y) on screen.  At instantiation each Dot is given attributes it needs to live, die and move to new target positions on screen.

Each dot is given a color, mixed from a palette of colors given at the outset.  Each Dot has a lifespan and once it fades form the screen it is removed from the ArrayList of Dots, allowing more memory to be allocated to future Dots.  

The program flow, like all Processing documents is divided into the setup() function and draw() loop.

The setup() function prepares the sounds to be triggered by the minim library, establishes the canvas size and frameRate.  It also creates and pre-allocates locations along a given polar curve that will serve as targets for each Dot object.

The draw() loop is a series of conditional statements that:
1. give dots a location to acquire
2. update dots location based on distance to target
3. redraw dots
4. Remove dead dots from ArrayList

 