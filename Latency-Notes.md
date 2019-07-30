Welcome to the griprunner-2019 wiki!

July 29, 2019
* Target = running digital stopwatch
* Microsoft Lifecam HD3000 Camera
* Beagle Bone - running opencv to produce the contours
* no network tables running
* Troy's laptop display refresh rate unknown.  Estimating at 5ms

from uncovering the camera to having processed contours (not using outline viewer)
* Trial 1 = 360 ms 
* improved our unveiling method (start out as minimally veiled as possible)
* Trial 2 = 310 ms
* Trial 3 = 370 ms
* Trial 4 = 430 ms
starting to suspect something might be "accumulating"
* hit enter on the ssh
* Trial 5 = 440 ms
why is it getting slower?
* added fflush after printf for each contour
* recompiled grip because had to redraw green rectangles
* Trial 6 = 260 ms
* Trial 7 = 200 ms
* Trial 8 = 310 ms
* Trial 9 = 290 ms
