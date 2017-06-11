The Color Mixer Class takes a given color[] array and "mix amount" (more detail below) and returns a mixed value.  It works with the processing [lerpColor()](https://processing.org/reference/lerpColor_.html) function to mix colors and to keep track of an index in the input `color[]` array so that colors can output to achieve a smooth and satisfying mix.

### Example:

Given
* a `color[]` array with 3 or more colors (let's imagine our's is named `palette`), 
* 2. a "mix amount" (in code you'll see it as `delta` in the `mixColor(float delta)` function) 

The Color Mixer Class will return a color value that is a mix of the two current colors.  By default the colors will mix starting with 100% of `palette[0]` with a certain amount of `palette[1]` until there is 100% of `palette[1]`.  At this point, the color at `palette[1]` will be mixed with the color at `palette[2]` until there is now 100% of `palette[2]`.  This process continues until we reach 100% of the last color in the palette array.  At which point, Color Mixer Class begins to mix colors backward until 100% of the first color in the palette array is reached.

### Usage:
Experiment with using a different "mix amount" to achieve a more or less gradual mix of color.  