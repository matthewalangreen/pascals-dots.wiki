Welcome to the pascals-dots wiki!

The following pages lay out the classes defined to bring Pascal's Dots to life.  The primary functionality of the dots is almost totally ripped from the pages of Daniel Shiffman's wonderful [Nature of Code](http://natureofcode.com), in particular chapters 1, 4, and 6.  Please buy a couple copies like I did, its SO GOOD.  You should also check out his fun and frenetic YouTube channel- [The Coding Train](https://www.youtube.com/user/shiffman)

***

### overview
Pascal's Dots is designed to move a changing number of "Dots" about the screen by imbuing each with the ability to seek and acquire a target (x,y) on screen. At instantiation each Dot is given attributes it needs to live, die and move to new target positions on screen.

Each dot is given a color, mixed from a palette of colors given at the outset. Each Dot has a lifespan and once it fades form the screen it is removed from the ArrayList of Dots, allowing more memory to be allocated to future Dots.

The program flow, like all Processing documents is divided into the setup() function and draw() loop.

The setup() function prepares the sounds to be triggered by the minim library, establishes the canvas size and frameRate. It also creates and pre-allocates locations along a given polar curve that will serve as targets for each Dot object.

The draw() loop is a series of conditional statements that:

give dots a location to acquire
update dots location based on distance to target
redraw dots
Remove dead dots from ArrayList