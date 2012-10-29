So, a while ago, I announced that I'd try to write a game, and that I'd be restricting myself to the Gnome SDK. The audio part of the Gnome SDK consists of GStreamer, PulseAudio and Canberra. To be fair, Canberra would probably have been the way to go if all I wanted was a beep, but, the long range goal is to make an audio engine rather like the Game Boy Advance or Nintendo DS, and Canberra isn't really built for that. 

So, step one for me -- my version of "hello world" -- is to create a PCM representation of a square wave and then play it.

So, after a few days reading up and hacking using GStreamer, I've suceeded in making a beep.  I'm the greatest coder in the world, ever.  Oh, you're not impressed?  Then I'd like to see you try.

## GStreamer Hates You

OK.  A slight exaggeration.  GStreamer is complicated because it is not an audio library, it is a multimedia framework designed to encode and decode every format under the sun, apply filters, mux, demux, encode, decode, recode.  It has an underlying framework that generic, extensible, and somewhat self-documenting.

To ask it to do something as trivial as playing a raw audio wave is almost beneath its dignity, and it lets you know that by requiring you to build an entire audio framework to do anything at all.

## GStreamer 101

Hopefully you've looked at GStreamer's tutorial docs.  The explain the basic construction of a GStreamer app.  In essence, to make GStreamer make some audio, you have to create a set of _elements_ and string them together in a _pipeline_.  Ideally, in the 'beep' case, you'd only have to use the minimum number of elements, which is two.

1. An element that takes the in-memory representation of a beep and convert it into a GStreamer audio source
2. An element that receives the GStreamer audio source and sends it to the speakers

It isn't always obvious what connections you can make in a pipeline.  To hook up one element to another, you need to make sure they have a data representation in common.  You can't send a JPEG to the speaker, and you can't send audio to the screen, for example.  Neighboring elements need to speak the same language.

Like any GStreamer pipeline, it is usually easiest to start at the end.  And in my case, the end for me is ALSA, the Advanced Linux Sound Architecture.  The ALSA library is the lowest level of the sound stack that any programmer would want to deal with.  It pushes sound to the Linux kernel and out through the sound card.  Most fairly recent Linux boxes with sound cards can be addressed using the ALSA API and library.  But I'm not coding ALSA at all.  I'm letting GStreamer deal with ALSA using its ALSA module.  But the important thing here is to see what data representations the ALSA element is expecting.

The **gst-inspect** command-line utility will list the pre-made elements available on your box.  On my box **gst-inspect** shows that I have a module called **alsa** that has an element called **alsasink**.  That's going to be the end of my pipeline.  It will ship my sound to the soundcard.

So, lets see what formats **alsa** is expecting.  I type `gst-inspect alsasink` to see what it can do.

    Pad Templates:
      SINK template: 'sink'
        Availability: Always
        Capabilities:
          audio/x-raw-int
                 endianness: { 1234, 4321 }
                     signed: { true, false }
                      width: 32
                      depth: 32
                       rate: [ 1, 2147483647 ]
                   channels: [ 1, 2147483647 ]
          audio/x-raw-int
                     signed: { true, false }
                      width: 8
                      depth: 8
                       rate: [ 1, 2147483647 ]
                   channels: [ 1, 2147483647 ]
          audio/x-iec958

(Lots of extra info was removed for brevity.)

The important thing to see here is that for data that the Alsa module receives (or _sinks_ in GStreamer parlance) has to be of type `audio/x-raw-int` or `audio/x-iec958`, and it can only be of certain rates and bits-per-sample. `audio/x-raw-int` is GStreamer's internal representation of raw audio, basically an integer array of uncompressed PCM data.

The other terms should be pretty obvious.  `signed: { true, false }` shows that the data can be packed as either signed or unsigned integers.  `width` is the number of bits used to store one sample.  `depth` is the number of bits that are actually significant, and is usually the same as `width`.  `rate` is the sampling rate of the data, so numbers between 8,000 and 50,000 would be expected.  `channels` is the number of channels that this data contains: 1 for mono, 2 for stereo, etc.

Sweet.  Now I need to create some `audio/x-raw-int` data to ship to the Alsa receiver.  This is actually harder than it sounds.

