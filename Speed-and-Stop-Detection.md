# Speed and Stop Detection
Code for the speed/stop calculations can be found in the [`pi-stop-detection.py`](../blob/main/pi-stop-detection.py) and [`stop-detection.py`](../blob/main/stop-detection.py) files. A brief explanation is below:

Across the tracking history of the plate in question, the distance traveled (in pixels) can be calculated between the first frame and the last frame using the distance formula (Pythagorean theorem). Then, by dividing the number of frames by the frame rate of the camera, the elapsed time can be obtained. Finally, a pixel to meter ratio (already known/measured, based on the location at which the camera is pointed) can be used to calculate the speed in m/s of the vehicle. To adjust for American speed limits, the m/s speed can be converted to mph. 

From there, the `mph_treshold` parameter can be adjusted to properly account for speeds and full stops.