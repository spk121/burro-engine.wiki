# The Video Engine

The visual model and metaphor for the Project Burro 2D game engine is quite similar to the 2D engine used by the Game Boy Advance or the Nintendo DS.  Basically you can have 4 backgrounds at one time as well as 128 sprites. 

## Standard 5-layer model

The video engine builds up the screen by drawing layers, starting at the back.  There are, in effect, 5 available layers.  There is a standard practice in how they are used.  The Engine doesn't have to be used this way, but, it is a good starting point for visualization.

Starting at the back
* Background color layer - at the very back is a monochromatic layer of a single color.  It will normally be completely covered by other things, but, it is there in case there is some screen real estate that doesn't covered.
* Layer 3: Sky box layer - above this is a drawing of the sky or a distant landscape.  This layer may be motionless or barely scroll as a result of the motion of the player.
* Layer 2: Parallax layer - above this is layer that is behind the player but not distant.  This layer will scroll slower than the foreground to give a 3D effect.
* Layer 1: Game layer - this is where the action happens
* Layer 0: Top layer - this is where controls, scores and other GUI elements are drawn

    +------------------+
    | BG Color         |
    |  +------------------+
    |  | Layer 3          |
    |  |  +------------------+
    |  |  | Layer 2          |
    |  |  |  +----------------
    +--|  |  |  Layer 1      
       |  |  |  +-------------
       +--|  |  |  Layer 0
          |  |  |


## Priorities aka z-levels

