
# Connection

## Can we connect the GoPro to another wireless network?

## Multiple bridged wireless networks?
The GoPro creates its own network and wishes to be the primary network. What if we direct the [[GL MT300N]] router to connect to bridge the GoPro network? Then, in turn, we can bridge another router (the actual primary router, with internet connection) onto that same network. When the GoPro is not active, will the other two networks operate normally?

## Stream Attributes
<code>Input #0, mpegts, from 'udp://10.5.5.9:8554':</code>
  <code>Duration: N/A, start: 7.381333, bitrate: N/A</code>
  <code>Program 1</code>
    <code>Stream #0:1[0x1011]: Video: h264 (Main) ([27][0][0][0] / 0x001B), yuvj420p(pc, bt709), 432x240 [SAR 1:1 DAR 9:5], 29.97 tbr, 90k tbn, 59.94 tbc</code>
    <code>Stream #0:0[0x1100]: Audio: aac (LC), 48000 Hz, stereo, fltp, 118 kb/s</code>
    <code>Stream #0:2[0x200]: Unknown: none ([128][0][0][0] / 0x0080)</code>


# References
* http://answers.ros.org/question/96571/driver-for-hero3-camera/
* http://www.magewell.com/usb-capture-hdmi
* http://goprohero.readthedocs.io/en/latest/API/
* https://github.com/DenisCarriere/gopro
* https://github.com/Seanmatthews/goprohero3
* https://github.com/KonradIT/goprowifihack
* http://goprohero.readthedocs.io/en/latest/Wifi%20Research/
* https://www.yatko.com/live-streaming/gopro-live-streaming