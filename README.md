# Internet Radio with band coding

A single HTML file that plays Swiss, Austrian, Bavarian and Italian radio stations from a popup menu.

It analyses the sum of the left and right channels and can play the signal rebuilt from that analysis:

- 168 bands, 24 per octave, C2 to B8
- 100 frames per second
- per band 8-bit logarithmic amplitude and 8-bit phase

Switch **Band coding** on to hear the reconstruction, off to hear the original.

## Use

Open `internetradio.html` in a browser. Playback was tested in headless Chrome.

Stream addresses belong to the broadcasters and may change. The Rai stations use the address of a redirect target, which is the most likely to stop working.
