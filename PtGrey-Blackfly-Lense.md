Lenses for Point Grey Mono USB3 camera BFLY-U3-23S6M-C 

## Optical Format (Sensor Size)
The camera has an unusual optical format of 1/1.2", and not many lenses for the format exist. Though a larger optical format may be used, but there will likely be a loss of resolution. For our purposes, we can viably consider the next size up, which is 1". It looks like some manufacturers (see SENKO lense below) have success in using their 2/3" lenses with the 1/1.2" format, but I'm wary of potential cropping.

### FOV
![](http://www.wecusurveillance.com/files/891125/uploaded/FOVchart.jpg)

Field of view (FOV) is determined by the lense focal length as well as the size of the particular dimension of the sensor. That is, for horizontal FOV, 
`HFOV = 2 * tan^-1(h/2f)`
where _f_ is the focal length and _h_ is the horizontal size of the sensor. See the resource link below for more technical details.

For our application, imagine that the camera is angled forward-down at some angle, and views the sea floor from a range of ~two feet. At 80deg angular FOV, the camera will see a width of sea floor of 1.68ft (and in front of itself), only slightly wider than the sub itself. At 1920 pixels wide, that means the image produced will represent each millimeter with almost 4 pixels! Pretty good. We could even have the sub move over the ground from a little higher up, but then we'd obtain less resolute picture details and would need to increase the lumen output from the lights (expensive in both power and pecuniary budgets). 

## Megapixel Resolution
With megapixel sensors, we need to ensure that the lense have a MP rating that meets or exceeds that of the sensor. A lense with a higher MP rating has optical components capable of projecting images onto the sensor at a resolution high enough for it.

## Candidates
* http://www.tamron-usa.com/IndOp/fixed_focal.php
  * f/1.8-2.0
  * 5MP
  * 12-25mm focal length
  * $$$ ?
  * Likely similar FOV to 12mm below
* :+1: https://www.thorlabs.com/thorproduct.cfm?partnumber=MVL8M1
  * 8mm focal length
  * f/1.4
  * $472
  * 81.5 HFOV
* ~~https://www.thorlabs.com/thorproduct.cfm?partnumber=MVL12M1~~
  * 12mm
  * f/1.4
  * $377
  * 57.8 HFOV
  * ! 1ft min object distance
* ~~http://www.rmaelectronics.com/senko-mfa1614-3m-2-3-16mm-f1-4-manual-iris-c-mount-lens-m27-x-0-5-filter-thread-3-megapixel-rated/~~
  * ~30 HFOV
  * $150 ($120 sale)
  * f/1.4
  * 12mm
* http://www.edmundoptics.com/imaging-lenses/fixed-focal-length-lenses/1-inch-format-fixed-focal-length-lenses/63243/
  * $650
  * 8mm
  * f/1.4-1.6
  * < 80 FOV (80 @ 1", likely 55deg @ 1/1.2")
  * 1" format
* ~~http://www.edmundoptics.com/imaging-lenses/fixed-focal-length-lenses/1-inch-format-fixed-focal-length-lenses/63244/~~
  * Like above, but even smaller FOV (likely < 30deg)

## Resources
* [Selecting a lense for your camera](https://www.ptgrey.com/tan/10694)
* [Camera sensor reference](http://www.sony-semicon.co.jp/products_en/IS/sensor0/img/product/cmos/IMX249LQJ_LLJ_Flyer.pdf)
* [Camera reference](https://www.ptgrey.com/blackfly-23-mp-mono-usb3-vision-sony-pregius-imx249)
* [Field of view](http://www.edmundoptics.com/resources/application-notes/imaging/understanding-focal-length-and-field-of-view/)