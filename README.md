# music-visualizer

Woaaah this is really cool. Basically, music is a bunch of audio (duh), and your ears are designed to blur it all together, especially when coming out of a speaker. But music is not flat! It is a combination of thousands of different frequencies, which can be measured, and shown in ways other than just audio.

The way I did this was by separating the frequencies into buckets, and showing each bucket as a rectangle, with the height of the rectangle being dependent on the intensity of the frequencies in that band. Additionally, the background pulses based off of the intensity of the bass, with heavier bass making the background lighter.

The actual math behind how all this is computed is (at least to me) quite complicated, and uses calc ideas that I can't follow. Instead, this just uses a pre-built Fourier transform algorithm that is way faster than anything I could ever write.

You can try it out for yourself with an example song that I made with Bosca Ceoil, and although it's not going to be the next big hit, I kinda like it :)

![Music visualizer showing white bars mirrored around the center on a dark gray background](https://cdn.hackclub.com/01a2a061-4bab-7f8b-b4d5-a050ef19d843/screenshot.png)
