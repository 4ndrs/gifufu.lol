# Gifufu

Drop a video into [Gifufu](https://gifufu.lol/), pick the part you want, and turn it into a GIF. You can set the start and end times and crop the frame before converting.

FFmpeg runs in your browser through WebAssembly, so your video stays on your device.

## Why I made it

The first time I tried running FFmpeg in the browser, it was painfully slow. I was working on another project and needed to convert videos into a format browsers could play. The WebAssembly version of FFmpeg took so much longer than the native one that I ended up moving the whole thing to a server.

I still wanted to build something with FFmpeg and WebAssembly, though. Then I thought of all the little WebMs I kept turning into GIFs by hand. Most were only a few seconds long. For clips that short, I could live with the wait. What I wanted was to drop in a file and forget about it.
