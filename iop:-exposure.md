# exposure

This module is used to tweak the exposure. It is directly linked to the histogram panel. If you
correct exposure graphically, using the histogram (see Section 3.3.8, “Histogram”), you automatically activate the exposure module. ~~The histogram simply acts as a view for the exposure module.~~

## Module Controls

mode
: Defines the mode of operation. Defaults to “manual”.

black
: Adjust the black level in both “manual” and “automatic” mode.

exposure
: Adjust the exposure correction [EV] (only available in “manual” mode). 

clipping threshold
: darktable can calculate correct black level and exposure values for your image based on the content of a rectangular area. The adjustment slider lets you define what percentage of bright values are to be clipped out in the calculation. Pressing the **TBC** icon starts the calculation and lets you draw a rectangular area of your choice using your mouse. This feature is only available in “manual” mode. 

percentile
: Defines a location in the histogram for automatic exposure correction. A percentile of 50% denotes a position in the histogram where 50% of pixel values are below and 50% of pixel values are above. **For more details see percentile** . Only available in “automatic” mode.

target level
:  Defines the target level for automatic exposure correction in terms of [EV] relative to the white point of the camera. The white point is camera specific and defines the highest lightness value that the camera sensor can detect. Only available in “automatic” mode.