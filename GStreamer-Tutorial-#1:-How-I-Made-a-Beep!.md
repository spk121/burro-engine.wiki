So, a while ago, I announced that I'd try to write a game, and that I'd be restricting myself to the Gnome SDK. The audio part of the Gnome SDK consists of GStreamer, PulseAudio and Canberra. To be fair, Canberra would probably have been the way to go if all I wanted was a beep, but, the long range goal is to make an audio engine rather like the Game Boy Advance or Nintendo DS, and Canberra isn't really built for that. 

So, step one for me -- my version of "hello world" -- is to create a PCM representation of a square wave and then play it.

So, after a few days reading up and hacking using GStreamer, I've suceeded in making a beep.  I'm the greatest coder in the world, ever.  Oh, you're not impressed?  Then I'd like to see you try.

## GStreamer Hates You

OK.  A slight exaggeration.  GStreamer is complicated because it is not an audio library, it is a multimedia framework designed to encode and decode every format under the sun, apply filters, mux, demux, encode, decode, recode.  It has an underlying framework that generic, extensible, and somewhat self-documenting.

To ask it to do something as trivial as playing a raw audio wave is almost beneath its dignity, and it lets you know that by requiring you to build an entire audio framework to do anything at all.

