## API for the Burro Game Engine

The Burro Game Engine API is old-school, and rather like the programming interface used on Nintendo DS and Game Boy Advance.  It is, basically, one large C structure of type `engine_t` that contains the current sprite sheets, tile sheets, maps, sprite coordinates and rotations, sound samples, sound engine state, and controller states.

Think of them as registers: some of the C structure's elements are read-only.  Some are read-write.

The engine is connected to the game using callback functions.  The engine has a set of hooks for callback functions.  The engine will call the callbacks every frame or so to allow the game to update its state.  The game can then modify the big `engine_t`.

`engine_t` has seven sections
* [Callback functions](#callback)
* [Global state flags](#state)
* [Background layers](#background)
* [Sprite objects](#sprite)
* [Shared timers](#timer)
* [Audio engine](#audio) 
* [Keyboard and controller state](#keyboard)

There are also a small list of [functions](#function).

### <a id="callback"></a>Callback functions

The `engine_t` has a set of callback function pointers.  If they are not NULL, they will be called.  For each of the non-NULL callbacks, it should return TRUE if it changed the `engine_t` structure or FALSE if it did not.  
* `_Bool on_idle(double delta_time_milliseconds)` - (Read/Write) When Game sets `on_idle` to a function pointer, Engine's video thread calls the function whenever the video system is idle.  Engine passes the number of milliseconds since it was last called.  Use this to update your game logic.  It is called one or more times before drawing a frame.  You can safely modify background and sprite data during this call. This function blocks the video rendering pipeline, so it needs to return quickly -- preferably within 8 milliseconds.  Default is NULL.
* `_Bool on_draw_complete(double delta_time_milliseconds)` - (Read/Write) When Game sets `on_draw_complete` to a function pointer, Engine's video thread calls the function just after the screen is drawn.  It is called once per frame.  It is passed the number of milliseconds since it was last called.  Use this to update your FPS counters and other such things. You can safely modify background and sprite data during this call. This function blocks the video rendering pipeline, so it needs to return quickly -- preferably within 8 milliseconds. Default is NULL.
* `_Bool on_timer_complete(int timer_ID)` - (Read/Write) When Game sets `on_timer_complete` to a function pointer, Engine's timer thread calls the function whenever one of the Engine's timers reaches zero.  This function does not block the video or audio pipelines and may occur during the drawing of a frame, so modifying the video or audio parameters mid-draw may create a glitchy frame.  Default is NULL.
* `_Bool on_sound_complete(int channel_ID, double delta_time_milliseconds)` (Read/Write) When Game sets `on_sound_complete` to a function pointer, Game's audio thread calls the function whenever one of the six sound channels has finished playing its current note or sample.  Default is NULL.

### <a id="state"></a>Global State
* `_Bool blank` - (Read/Write) If Game sets this TRUE, Engine's video consists only of the `bg_color`, which may be modified by `color_swap` and `brightness`. Default is FALSE.
* `uint32_t bg_color` - (Read/Write) A 32-bit colorval that is the bottom-most layer in the drawing model, beneath all backgrounds and sprites.  If `color_swap == TRUE` it is BGRA, otherwise it is RGBA.  Default is opaque black 0xff000000.
* `double brightness` - (Read/Write) A value between 0.0 and 1.0 that modifies all colors in the game.  Used for fade-in an fade-out effects.
* `_Bool color_swap` - (Read/Write) If TRUE, all 32-bit color values are presumed to be encoded as BGRA.  If FALSE, they are RGBA.

### <a id="background"></a>Background Layers
For each of the four background layers, there are the following properties
* `_Bool enable` - (Read/Write)  If TRUE, this background layer is drawn.  If FALSE, this layer is not drawn and is transparent.  Default is FALSE.
* `enum bg_mode_t mode` - (Read/Write) The basic mode of this layer, BG_MODE_UNKNOWN, BG_MODE_MAP_AND_TILE, BG_MODE_INDEXED_BITMAP, BG_MODE_TRUE_COLOR_BITMAP.  Default is BG_MODE_UNKNOWN.
* `int priority` - (Read/Write) The _z-level_ of this layer: an integer between 0 and 3 inclusive.  Zero indicates the foreground layer.  Three indicates the background layer.  Default is 3.
* `int center_x, center_y` - (Read/Write) The location of the hot-spot of this layer in screen coordinates.  Default is (0,0).
* `int center_i, center_j` - (Read/Write) The row and column of the pixel that is the hot-spot of this layer in bitmap coordinates.  Default is (0,0).
* `double expansion` - (Read/Write) The resizing factor of the background when drawn on the screen. 1.0 means one bitmap pixel is the same size as one screen pixel. 2.0 means one bitmap pixel takes up two screen pixels.  Must be greater than 0.0.  Default is 1.0.
* `double rotation` - the rotation angle of the background around its center, in radians.  Default is 1.0.

The background layer data depends on which of the three background modes is set: map-and-tile, indexed bitmap, or true color bitmap.

For map-and-tile backgrounds.
* `uint16_t map_height_in_tiles, map_width_in_tiles` - (Read/Write) Game sets this to size of the map.
* `uint16_t map[][]` - (Read/Write) An array of integers where each integer is the index of a tile that will appear in the background at that tile location.  Each value is 0 to 1023.
* `uint8_t tiles[][]` - (Read/Write) A bitmap stored as a 2D array of 8-bit values, where each 8-bit value is an index of a color in a color palette.  Tile #0 is the top-left square of the array.  Tile #1 is to the right of Tile #0. The next row begins with Tile #32.  The whole array is 32x32 tiles, where each tile is NxN pixels.
* `uint32_t palette[]` - (Read/Write) A 256 element array of 32-bit RGBA color values.

For indexed bitmap backgrounds
* `uint16_t height_in_pixels, width_in_pixels` - (Read/Write) Game sets this to the size of the background bitmap.
* `uint8_t bmp[][]` - (Read/Write) A bitmap stored as a 2D array of 8-bit values, where each 8-bit value is an index of a color in a color palette.
* `uint32_t palette[]` - (Read/Write) A 256 element array of 32-bit RGBA color values.

For true color bitmap backgrounds
* `uint16_t height_in_pixels, width_in_pixels` - (Read/Write) Game sets this to the size of the background bitmap.
* `uint32_t bmp[][]` - (Read/Write) A bitmap stored as a 2D array of 32-bit color values.

### <a id="callback"></a>Sprite Objects
For each of the 128 sprites, there are the following properties
* `_Bool enable` - (Read/Write) If Game sets this TRUE, this sprite will be drawn
* `int priority` - (Read/Write) The _z-level_ of this sprite: an integer between 0 and 3 inclusive.  Zero indicates the foreground layer.  Three indicates the background layer.  Default is 0.  If there is already a background at this z-level, the sprite is drawn over the background.  If two sprites overlap, sprite #0 is drawn on top of #1 is drawn on top of #2, etc.
* `int sprite_width, sprite_height` - (Read/Write) The size of the sprite's bitmap in pixels
* `int spritesheet_i, spritesheet_j` - (Read/Write) The location of the top-left corner of the sprite in the spritesheet bitmap that contains all the sprites.
* `int center_x, center_y` - (Read/Write) The location of the sprite's hotspot on the screen
* `int center_i, center_j` - (Read/Write) The location of the hotspot of the sprite on the sprite's bitmap. The location (0,0) is the top left corner of the sprite.
* `double expansion` - (Read/Write) The resizing factor of the sprite when drawn on the screen. 1.0 means one bitmap pixel is the same size as one screen pixel. 2.0 means one bitmap pixel takes up two screen pixels.  Must be greater than 0.0.  Default is 1.0.
* `double rotation` - (Read/Write) The rotation angle of the sprite about its hotspot, in radians.  Default is 1.0.

All 128 sprites share the same data store, which is an indexed bitmap sprite sheet.
* `uint16_t height_in_pixels, width_in_pixels` - (Read/Write) Game sets this to the size of the spritesheet bitmap.
* `uint8_t bmp[][]` - (Read/Write) A bitmap stored as a 2D array of 8-bit values, where each 8-bit value is an index of a color in a color palette.
* `uint32_t palette[]` - (Read/Write) A 256 element array of 32-bit RGBA color values.

## <a id="timer"></a>Timers

## <a id="audio"></a>Audio
There are six audio channels.  Three tone channels, one noise channel, and two PCM channels. 

See [Audio Engine](https://github.com/spk121/burro-engine/wiki/Audio-Engine) for more information.

### Tone

The three tone channels have the following properties
* `_Bool start_trigger` (Write Only) When Game sets the TRUE, on the next idle cycle, a waveform will be generated using this channels properties, and it will start playing on the channel.  Engine will set it FALSE once it has been handled.
* `_Bool end_trigger` (Write Only) When Game sets this TRUE, the tone playing on this channel will end. Engine will set it false once it has been handled.
* `_Bool playing` (Read Only)  Engine sets the true if a tone is being played on this channel.
* `double d_attack, d_decay, d_release, d_total` - (Read/Write) The attack, decay, sustain, and total durations of the envelope.
* `double a_attack, a_sustain` - (Read/Write) The attack and sustain amplitudes of the envelope.
* `double f_initial, f_attack, f_sustain, f_final` - (Read/Write) The initial, attack, sustain, and release frequencies of the wave form.
* `double duty` - (Read/Write) the ratio between duration of the high segment of the wave form to the total duration of the waveform.  0.0 to 1.0.  Default is 0.5.

### Noise

The noise channel has identical properties.

### PCM

The PCM channels have the following properties
* `_Bool start_trigger` - (Write Only) When Game sets the TRUE, on the next idle cycle, this waveform will start playing on the channel.  Engine will set it FALSE once it has been handled.
* `_Bool end_trigger` - (Write Only) When Game sets this TRUE, the waveform playing on this channel will end. Engine will set it false once it has been handled.
* `_Bool playing` - (Read Only)  Engine sets the true if a tone is being played on this channel.
* `uint8_t wav[]` - (Read/Write) The 44100Hz sampled unsigned 8-bit PCM data
* `int length` - (Read/Write) The length of the PCM data

## <a id="keyboard"></a>Keyboard and Controller State

## <a id="function"></a>Functions

* `void engine_initialize (int *argc, char ***argv, char *title)` - creates the GTK window and initializes the global `engine_t` structure `e`.
