A ToDo list for documenting darkroom IOP modules.

A tentative template for documenting individual imageop modules is here: https://hackmd.io/o-luw7fkS6KV7c2E3cvlNQ

Most of the draft module sections do not currently have any tags added to them. It might be worth working up a list of tags to use before we start adding them. 

Also we should come up with some consistent guides for including images. Many of the remaining undocumented modules would benefit from images to help explain how they work.

_N.B. keep the case the same as the gui (most controls and module names are all lower-case)_

 - [ ] ashift (perspective correction)
 - [ ] atrous (contrast equalizer)
 - [x] basecurve (**draft** https://hackmd.io/j8nbNFVERGy2jZALbcFzfA)
 - [ ] basicadj _(no current documentation)_
 - [ ] bilat (local contrast)
 - [x] bilateral (denoise bilateral filter) (**draft** https://hackmd.io/NWySSvt1ToeqNgjqpEKmOw)
 - [x] bloom (**draft but uses some undefined words** https://hackmd.io/YoiZY9WcRd62tg2qXA8Bbg)
 - [x] borders (framing) (**draft** https://hackmd.io/E0d9YzEKSvuHV5Pk51ddRg)
 - [x] cacorrect (chromatic aberrations) (**draft** https://hackmd.io/DPyMvvOLTAiAAuEGiWYjeQ)
 - [ ] channelmixer
 - [ ] clipping (crop & rotate)
 - [x] colisa (contrast brightness saturation) (**draft** https://hackmd.io/KStyqr5TSGeNDlJRI8lSbA)
 - [x] colorbalance (**draft** - some rewording done and it's a useful writeup but really heavy going and could perhaps do with some slight de-geekifying https://hackmd.io/twPEZqr9TYKHu_VwmxJnNA)
 - [x] colorchecker (color look up table) (**draft** https://hackmd.io/T2s30pwFS_S86mg4lz7rXg)
 - [x] colorcontrast (**draft** https://hackmd.io/KEz-4VvdTQCYEMWbwOZP2g)
 - [x] colorcorrection (**draft** https://hackmd.io/te605ZFiQD-dE2Go_DE5_g)
 - [x] colorin (input color profile) (**draft needs some section links** https://hackmd.io/XiihDmAmT5uqryWLsJA83w)
 - [x] colorize (**draft** https://hackmd.io/WWGmMGA5Tb-VSv3o01a3IQ)
 - [x] colormapping (**draft** https://hackmd.io/FCRUnGTzRsaQdSCLHALeVw)
 - [x] colorout (output color profile) (**draft needs some section links** https://hackmd.io/dGSnffPeQ1mN_NnEQ_EwDA)
 - [x] colorreconstruction (**draft** https://hackmd.io/TGpMrO7gQgGq1WZfQo92Eg)
 - [ ] colorzones
 - [x] defringe (**draft** https://hackmd.io/UxvqVy2pTzGlXS7ODfH04w)
 - [x] demosaic (**draft** https://hackmd.io/fgM3Fju0R_WjdWedKb6lEg)
 - [ ] denoiseprofile
 - [ ] dither
 - [x] exposure (**draft** https://hackmd.io/VG7UoK2gRaGSr1-CrRz5DA)
 - [x] ~~filmic (deprecated)~~
 - [ ] filmicrgb
 - [x] flip (orientation) (**draft** https://hackmd.io/HTTnG5xARxyo0hF0gJLS2Q)
 - [x] globaltonemap (**draft** https://hackmd.io/JikArtF0RT6l_jziqzyJvw)
 - [x] graduatednd (**draft** https://hackmd.io/I3_bjdqdTrCf0pYQe_pQog)
 - [x] grain (**draft** https://hackmd.io/kEFwv9h9TZG9Pfi6yezZLg)
 - [x] hazeremoval (**draft** https://hackmd.io/zHU9g6RKTLGxLvjS4ifGNw)
 - [x] highlights (highlight reconstruction) (**draft** https://hackmd.io/UUQI4yKGS46EG3CNWwtzEg)
 - [x] highpass (**draft** https://hackmd.io/1GOlYdl3SqS3_7ZiObuCQA)
 - [x] hotpixels (**draft** https://hackmd.io/Vns8MQ-JT9WUSmtfi5xXbw)
 - [x] invert (**draft** https://hackmd.io/dBsjfwPISEK52xqOjBARPg)
 - [x] lens (**draft** https://hackmd.io/z_xGHJSXSJmeUZyHQKYs4A)
 - [x] levels (**draft** https://hackmd.io/hbtEfWO1S2iifw7vAAmnAg)
 - [ ] liquify
 - [x] lowlight (**draft** https://hackmd.io/1wdtHW3GTsis0nKWvaiXyQ)
 - [x] lowpass (**draft** https://hackmd.io/Qhz2GvSvTBKDws_AEsvaGg)
 - [x] lut3d (**draft** https://hackmd.io/BVootZPvQPe5ppC75sSRgw)
 - [x] ~~mask_manager (not strictly an iop - handle separately)~~
 - [x] monochrome (**draft but what does the highlights slider do?** https://hackmd.io/abHRojqkQd-IgZDP9L29mw)
 - [ ] negadoctor _(no current documentation)_
 - [x] nlmeans (denoise non-local means) (**draft** https://hackmd.io/4swjaj4_Tiy1wjI1p1v7XQ)
 - [x] profile_gamma (unbreak input profile) (**draft** https://hackmd.io/XXLOc2ewQ025rJhg-wdcpg)
 - [x] rawprepare (raw black/white point) (**draft** https://hackmd.io/aixMUpNwSxyA3jCUIc2-Zg)
 - [x] rawdenoise (**draft** https://hackmd.io/DPN49BfYQUme7qDX8a6EBQ)
 - [x] relight (fill light) (**draft** https://hackmd.io/66hL0eh7RjaE3EeCpQejPg)
 - [ ] retouch
 - [ ] rgbcurve _(no current documentation)_
 - [ ] rgblevels _(no current documentation)_
 - [x] rotatepixels (**draft** https://hackmd.io/0PqvU1ckQ8ihC_IVpMLhbA)
 - [x] scalepixels (**draft** https://hackmd.io/N2T5R0H_RS2MtDdKwCmvLg)
 - [x] shadhi (shadows & highlights) (**draft** https://hackmd.io/gKxresaURDinlSr3F4fOSQ)
 - [x] sharpen (**draft** https://hackmd.io/3rEf5HcZQnaV_nV4l4ktCw)
 - [x] soften (**draft** https://hackmd.io/sT7Gm8pGSyWOFdKctOvUcA)
 - [x] splittoning (**draft** https://hackmd.io/SUJjmKGnQqKLW-JGdsfzbA)
 - [ ] spots
 - [x] temperature (white balance) (**draft** https://hackmd.io/zhZ4qukbRbeYVcGA7jR8uA)
 - [ ] tonecurve
 - [ ] toneequal _(no current documentation)_
 - [x] tonemap (**draft** https://hackmd.io/rcBpEtejR1GzBHg6u3tb3Q)
 - [x] velvia (**draft but I've reversed some logic from the manual and it needs checking** https://hackmd.io/9y56PDaeQcyHuBrnpCf1zw)
 - [x] vibrance (**draft** https://hackmd.io/CygmlQ4JSuy8lRnBt0wEeg)
 - [x] vignette (**draft** https://hackmd.io/hF-XxXhURACrfdu5CoY-Kw)
 - [ ] watermark
 - [x] zonesystem (**draft** https://hackmd.io/mmUlm41GTGuAM56qjl5iqw)
