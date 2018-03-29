## The "Project Burro" 2D Game Engine

**EVERYTHING HERE IS OBSOLETE, THIS PROJECT IS BEING PIVOTED TO A NEW IDEA**


**EVERYTHING HERE IS OBSOLETE, THIS PROJECT IS BEING PIVOTED TO A NEW IDEA**
**EVERYTHING HERE IS OBSOLETE, THIS PROJECT IS BEING PIVOTED TO A NEW IDEA**
**EVERYTHING HERE IS OBSOLETE, THIS PROJECT IS BEING PIVOTED TO A NEW IDEA**
**EVERYTHING HERE IS OBSOLETE, THIS PROJECT IS BEING PIVOTED TO A NEW IDEA**
**EVERYTHING HERE IS OBSOLETE, THIS PROJECT IS BEING PIVOTED TO A NEW IDEA**
**EVERYTHING HERE IS OBSOLETE, THIS PROJECT IS BEING PIVOTED TO A NEW IDEA**
**EVERYTHING HERE IS OBSOLETE, THIS PROJECT IS BEING PIVOTED TO A NEW IDEA**

### Devel Docs
* [Project Burro API](https://github.com/spk121/burro-engine/wiki/Burro-API)
* [Video Engine](https://github.com/spk121/burro-engine/wiki/Video-Engine)
* [Audio Engine](https://github.com/spk121/burro-engine/wiki/Audio-Engine)
* [Timing](https://github.com/spk121/burro-engine/wiki/Timing)

### Notes and Lessons Learned
* [GStreamer Tutorial #1: How I Made a Beep!](https://github.com/spk121/burro-engine/wiki/GStreamer-Tutorial-%231:-How-I-Made-a-Beep!)

***

## Introduction

The Project Burro 2D Game Engine will be a simple game engine written in C.  It intends to provide functionality simiar to that of the old Game Boy Advance.  It is intended to run on systems that provide the GNOME SDK, which includes most GNU/Linux systems, and possibly Microsoft Windows.

There is no need for another game engine, of course.  There are a bizillion perfectly acceptable game engines out there.  The purpose of this project is to learn a bit about the GNOME and GNU stack, and to try to help others find their way around the [Gnome SDK](http://developer.gnome.org/platform-overview/stable/).

## Intended Features
* 2D only
* Small screen size (320x240)
* No hardware graphics acceleration
* Four layers of map-and-tile backgrounds with rotation and scaling control
* ~100 sprite objects with rotation and scaling control
* Three square-wave tone generator channels
* One noise generator channel
* Two PCM audio channels
* Keyboard and XBOX controller input decoding

This is basically what a GBA or Nintendo DS provides.

## Philosophy
The only external dependencies will be libc, libdl, and the Gnome SDK.

It is always hard to decided the division of labor between the engine and the game.  In this case, most functionality will be the responsibility of the game.  The engine will restrict itself to only the video rendering, audio playback and controller input.  Everything else will be the responsibility of the game.



