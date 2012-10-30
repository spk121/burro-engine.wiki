## API for the Burro Game Engine

The Burro Game Engine API is old-school, and rather like the programming interface used on Nintendo DS and Game Boy Advance.  It is, basically, one large C structure of type `engine_t` that contains the current sprite sheets, tile sheets, maps, sprite coordinates and rotations, sound samples, sound engine state, and controller states.

Think of them as registers: some of the C structure's elements are read-only.  Some are read-write.

The engine is connected to the game using callback functions.  The engine has a set of hooks for callback functions.  The engine will call the callbacks every frame or so to allow the game to update its state.  The game can then modify the big `engine_t`.

`engine_t` has seven sections
* Callback functions
* Global state flags
* Background layers
* Sprite objects
* Shared timers
* Audio 
* Keyboard and controller state

### Callback functions

The `engine_t` has a set of callback function pointers.  If they are not NULL, they will be called.  For each of the non-NULL callbacks, it should return TRUE if it changed the `engine_t` structure or FALSE if it did not.  
* `_Bool on_idle_callback(double delta_time_milliseconds)` is called by the VIDEO thread whenever the system is idle.  It is passed the number of milliseconds since it was last called.  Use this to update your game logic.  It is called one or more times before drawing a frame.  You can safely modify background and sprite data during this call. This function blocks the video rendering pipeline, so it needs to return quickly -- preferably within 8 milliseconds.
* `_Bool on_draw_complete(double delta_time_milliseconds)` is called by the VIDEO thread just after the screen is drawn.  It is called once per frame.  It is passed the number of milliseconds since it was last called.  Use this to update your FPS counters and other such things. You can safely modify background and sprite data during this call. This function blocks the video rendering pipeline, so it needs to return quickly -- preferably within 8 milliseconds.
* `_Bool on_timer_complete(int timer_ID)` is called by the TIMER thread whenever one of the game engine timers reaches zero.  This function does not block the video or audio pipelines and may occur during the drawing of a frame, so modifying the video or audio parameters mid-draw may create a glitchy frame.
* `_Bool on_sound_complete(int channel_ID, double delta_time_milliseconds)` is called by the AUDIO thread whenever one of the six sound channels has finished playing its current note or sample.

### Global State
* `_Bool blank` - when true, video consists only of the `bg_color`, which may be modified by `color_swap` and `brightness`
* `uint32_t bg_color` - a 32-bit colorval that is the bottom-most layer in the drawing model, beneath all backgrounds and sprites.  If `color_swap == TRUE` it is BGRA, otherwise it is RGBA.
* `double brightness` - a value between 0.0 and 1.0 that modifies all colors in the game.  Used for fade-in an fade-out effects.
* `_Bool color_swap` - if TRUE, all 32-bit color values are presumed to be encoded as BGRA.  If FALSE, they are RGBA.

### Background Layers
For each of the four background layers, there are the following properties
* `_Bool enable` - if TRUE, this layer is drawn.  If FALSE, this layer is not drawn and is transparent.
* `enum bg_mode_t mode` - basic mode of this layer, BG_MODE_MAP_AND_TILE, BG_MODE_INDEXED_BITMAP, BG_MODE_TRUE_COLOR_BITMAP
* `int priority` - the _z-level_ of this layer. Foreground is 0.  Background is 3.
* `int center_x, center_y` - the location of the center of this layer in screen coordinates
* `int center_i, center_j` - the row and column of the pixel that is the center of this layer in bitmap coordinates
* `double expansion` - the resizing factor of the background when drawn on the screen. 1.0 means one bitmap pixel is the same size as one screen pixel. 2.0 means one bitmap pixel takes up two screen pixels.
* `double rotation` - the rotation angle of the background around its center, in radians.

