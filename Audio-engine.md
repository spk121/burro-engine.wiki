# Audio Engine

The audio engine has three tone channels, one noise channel, and two PCM channels.

## Tone Channels

The tone channels play individual notes that are basic square waves.  There are a set of parameters that describe each note.

### The Envelope

The envelope of each note is a simple Attack Decay Sustain Release model.  There are six values that describe the envelope.  Consider the following drawing.

              /\  <- attack amplitude
            /    \
          /        \
        /            \-------------------\ <- sustain amplitude
      /                                    \
    /                                        \
    attack      decay       sustain       release

* attack duration
* decay duration
* sustain duration
* release duration
* attack amplitude
* sustain amplitude

In our model, we ask for a total duration and then derive the sustain duration as total - (attack + delay + release).

### The Tone Waveform

The tone waveform is a square wave, but, it can be modified by tweaking the 'duty' parameter.  Duty, by default, is 50%.  At 50%, you get a square wave.  For larger values the duration of the 'high' will increase and the 'low' will decrease, leading to a note that is both more distorted and quieter in volume.

    Duty 50%
    +------+      +------+      
    |      |      |      |
           |      |      |      |
           +------+      +------+

    Duty 57%
    +-------+     +-------+      
    |       |     |       |
            |     |       |     |
            +-----+       +-----+

    Duty 64%
    +--------+    +--------+      
    |        |    |        |
             |    |        |    |
             +----+        +----+

## The Noise Channel

With respect to pitch and envelop, the noise channel is identical to the tone channels.  The only difference is in the waveform.  The tone channels' waveform is square with each period having a high value and a low value: high-low.  In the noise channel, each period is randomly either high-low, low-high, low-low, or high-high.

## The PCM Channels

These channels just play 8-bit unsigned PCM data sampled at 44100 Hz.  Each channel has a maximum buffer of 23 seconds (which is 1 megabyte), so when trying to play a waveform of greater than 23 seconds, the Game will have to set up the `on_sound_complete` callback to the wave form segment by segment.

