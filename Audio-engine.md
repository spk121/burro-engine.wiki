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

