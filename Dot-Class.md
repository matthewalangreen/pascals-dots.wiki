The Dot Class is ripped from the pages of [Daniel Shiffman's](GitHub.com/shiffman) amazing book [The Nature of Code](natureofcode.com), in Chapter 1.  Edits were made based on his notions of Particle Systems (chapter 4) and Autonomous Agents. Please read his work and buy a copy.

As Daniel has done an exceedingly excellent job explaining the rationale of each move, I'll attempt to only summarize the behavior the Dot class enables.


***

### Overview
Each Dot is given a number of attributes at instantiation:

##### PVector data
* location, velocity,acceleration,newLocation

##### Float data
* firstX,firstY,radius, lifespan,maxForce,maxSpeed,radiusChange,deathRate

##### Other data
* boolean growing
* int counter

