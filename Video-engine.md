# The Video Engine

The visual model and metaphor for the Project Burro 2D game engine is quite similar to the 2D engine used by the Game Boy Advance or the Nintendo DS.  Basically you can have 4 backgrounds at one time as well as 128 sprites. 

## The 5-level model

The video engine builds up the screen by drawing layers, starting at the back.  There are, in effect, 5 available layers.  There is a standard practice in how they are used.  The Engine doesn't have to be used this way, but, it is a good starting point for visualization.

I use the term _priority_ or _z-level_ interchangeably in describing the layers.  _priority_ is the term that GBA uses.

Starting at the back
* Background color layer - at the very back is a monochromatic layer of a single color.  It will normally be completely covered by other things, but, it is there in case there is some screen real estate that doesn't covered.
* Z-Level 3: Sky box layer - above this is a drawing of the sky or a distant landscape.  This layer may be motionless or barely scroll as a result of the motion of the player.
* Z-Level 2: Parallax layer - above this is layer that is behind the player but not distant.  This layer will scroll slower than the foreground to give a 3D effect.
* Z-Level 1: Game layer - this is where the action happens
* Z-Level 0: Top layer - this is where controls, scores and other GUI elements are drawn
 
## Priorities and z-ordering

In the Project Burro engine, each layer can have both a background as well as sprites.  In a given z-level, any sprites are drawn on top of any backgrounds.

So, the z-levels are, from back to front
* Background color layer
* Priority 3 Backgrounds
* Priority 3 Sprites
* Priority 2 Backgrounds
* Priority 2 Sprites
* Priority 1 Backgrounds
* Priority 1 Sprites
* Priority 0 Backgrounds
* Priority 0 Sprites

If multiple sprites on the same z-level overlap, the lowest numbered sprite is on top.  There are 128 sprites.  If Sprite #0 and Sprite #1 have the same priority and they overlap, Sprite #0 will be drawn on top.

## Sprites

Each sprite has a hotspot.  The hotspot is a location on the sprite that is its rotational center.
When sprites are drawn on the screen, they can be stretched and rotated, and the hotspot is the origin of that expansion and/or rotation.

Usually the hotspot should be in the center of the sprite.

## Backgrounds

Backgrounds come in 3 types
* True-Color Bitmap - These take the most memory: 4 bytes per pixel
* Indexed Bitmap - These take an intermediate amount of memory: 1 byte per pixel
* Map and Tile - These take the least memory and can be many times larger than the screen

Like sprites, each background has a hotspot that is its rotational center.  When backgrounds are drawn on the screen, they can be stretched and rotated, and the hotspot is the origin of that expansion and rotation.

### True-Color Bitmap

An array of 32-bit RGBA values.  'Nuff said.

### Indexed Bitmap

An array of 8-bit color indices.  Each index references a 256-color palette of 32-bit RGBA values.

### Map and Tile

An array of 16-bit indices.  Each index references an 8 by 8 pixel tile in a spritesheet.

The spritesheet is a 32 by 32 tile (256 pixel by 256) indexed bitmap, where each element is an 8-bit color index.  Each index references a 256-color palette of 32-bit RGBA values.



