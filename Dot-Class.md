The Dot Class is ripped from the pages of [Daniel Shiffman's](GitHub.com/shiffman) amazing book [The Nature of Code](natureofcode.com), in Chapter 1.  Edits were made based on his notions of Particle Systems (chapter 4) and Autonomous Agents. Please read his work and buy a copy.

As Daniel has done an exceedingly excellent job explaining the rationale of each move, I'll attempt to only summarize the behavior the Dot class enables.


***

### Overview
Each Dot is given a number of attributes at instantiation. These are clearly named and control things like the Dot's initial location, current (and changing) location, its velocity, acceleration, radius and color (to name a few).  

The primary methods are:
* `pulse()`
* `setNewLocation(float x, float y)`
* `seek(PVector target)`
* `arrive(PVector target)`
* `display()`
* `isDead()`

They behave as you'd expect.  What's exciting the amount of varying behaviors that a swarm of dots creates as other dots begin to "die."  When dot 1 dies, it passes its location on the polar curve (the target) to the next dot leaving its location to be acquired by dot 3.  This passing of locations intensifies as dots begin to die in larger groups creating a chaotic spasm behavior on the tail of the polar graph.  This chaos is intensified by rapidly switching the polar curve targets.
