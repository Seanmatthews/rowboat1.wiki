## Why?
Since the primary purpose of the AUV is to dive down to the bottom, scout and take video in a local area, and then resurface, I am reimagining the INS. With an acoustic sensor array fitted to the AUV, and a locator beacon affixed to a floating device at the surface, the AUV could constantly correct its position relative to the locator beacon. 

Because we care more about the AUV finding its way back to us, moreso than a global position, we can use the acoustic sensor array in lieu of a DVL or FOG IMU. However, one drawback is that our logs will not contain GIS coordinates for identifying the location of video taken. We can easily overcome this obstacle by attaching a GPS to the floating locator beacon-bob mechanism.

## What
We want a molded hydrophone, perhaps around 37.5kHz.

## Sonar (for detecting bottom)
* http://www.maxbotix.com/Ultrasonic_Sensors/Outdoor_Sensors.htm
  * Particularly: http://www.maxbotix.com/Ultrasonic_Sensors/MB7092.htm

![](http://www.maxbotix.com/pictures/WR/WR%20Sensor%20Beam%20Patterns.gif)

## Pingers
- http://www.jwfishers.com/pingers.htm, prices on site
- http://rjeint.com/2013-05-30-13-52-35, contacted
- http://www.benthowave.com/products/BII-8060Beacon.html, contacted

## Hydrophones
- https://teledynebenthos.com/product/hydrophones/aq-25-broadband-hydrophone, $2000
- http://sensortech.ca/custom-hydrophones/
- http://www.benthowave.com/products/BII-7000omnihydrophones.html, ~$1000

## Resources
- https://en.wikipedia.org/wiki/Underwater_acoustic_positioning_system
- Locator beacon \'97 https://en.wikipedia.org/wiki/Underwater_locator_beacon
- https://forum.openrov.com/t/acoustic-modems-location-and-pingers/2007
- https://forum.openrov.com/t/acoustic-location-system/1295
- (waterproofing) https://youtu.be/Z3vIcjI8Lmc
