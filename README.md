# music-visualizer

Woaaah this is really cule. Bassically, music is a bunch of audio(duh), and your ears are designed to blur it all together, especailly when coming out of a speaker. But music is not flat! It is a combination of thousands of different frequencies, which can be measured, and shown in ways other than just audio. T



The way I did this was by seperating the frequencies into buckets, and showing each bucket as a rectangle, with the height of the rectangle being dependent on the intensity of the frequencies in that band. Additionally the background pulses based off of the intensity of the base, with heavier base making the background lighter. 

The actual math behind how all this is computed is(at least to me) quite complicated, and uses calc ideas that I can't follow. Instead this just uses a pre built fourier transforamtion algorithm that is way faster than anything I could ever write.
