# Timing of the Project Burro Game Engine

This explains how timing works in the game engine.

## GTK has no paint clock, yet

On a GBA or Nintendo DS, if you wanted to modify a background or sprite and make sure that it didn't cause a glitch or tear on the screen, you would wait for the VBlank, which is a signal from the hardware that it isn't current drawing to the screen.  You can also use the VBlank as a hard clock to time your events and processes.

GTK prefers the term _paint clock_ when referring to a model that triggers an event whenever a frame is going to be drawn on the screen.  And, for now, it doesn't have one.  A paint clock is in the works.

What GTK does have is _paint on idle_.  It draws to the screen when it isn't otherwise involved with unpacking window events.

## The Project Burro Timing Model

    +------+   window state change   +------------------------------------+
    | MAIN |------------------------>| state change callback              |
    | LOOP |                         | (handle maximization/minimization) |
    +------+                         +------------------------------------+
        |||
        |||  key/controller event    +----------------------------------+
        ||+------------------------->| control callback                 |
        ||                           | (handle key / controller events) |
        ||                           +----------------------------------+
        || 
        ||  timer event               +----------------+
        |+--------------------------->| timer callback |
        |                             |                |
        |                             +----------------+
        |
        |  idle           +----------------+
        +---------------->| idle callback  |
                          |                |
                          +----------------+
                             |                                        +----------------------+
                             +--------------------------------------->| grab drawing context |
                                (if time since last draw > 1/RATE)    |    and do paint      |
                                                                      +----------------------+