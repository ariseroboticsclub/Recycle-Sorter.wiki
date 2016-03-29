#Welcome to the Recycle-Sorter wiki!

DEADLINE for [Design Day](https://engineering.uottawa.ca/design-day): Tuesday, March 29 | 11:30 a.m. to 2:30 p.m. SITE Atrium.

We are almost there...just a little bit left!

http://blog.oscarliang.net/raspberry-pi-arduino-connected-i2c/


## Goals right now:

### Mechanical
* complete *scale* components for garbage bin
* account for electrical wiring, motor positioning, and armature movements/other moving parts

### Software - Raspberry Pi
* create binary representation (black & white / grayscale) of cups/cans/bottles using OpenCV & PiCamera
    - use GIMP (fast), Microsoft Paint (fastest) or python/OpenCV black magic (you want a challenge)
* draw [contours](http://opencv-python-tutroals.readthedocs.org/en/latest/py_tutorials/py_imgproc/py_contours/py_contours_begin/py_contours_begin.html#contours-getting-started) around binary image
* use [match shape](http://opencv-python-tutroals.readthedocs.org/en/latest/py_tutorials/py_imgproc/py_contours/py_contours_more_functions/py_contours_more_functions.html) tutorial to compare our binary shape and new image taken by PiCamera (you may have to do binary image processing on new PiCamera image)
* investigate other alternatives, if need be
* check out sample code under /home/arise/arise/Recycle-Sorter/testing_opencv folder, examples are mostly from [OpenCV](http://opencv-python-tutroals.readthedocs.org/en/latest/index.html), use the opencv_image.py script to take image using PiCamera and save via OpenCV
* to use the matplotlib graphing thingy, make sure you have installed these libraries: matplotlib, pyserial, vpython, drawnow
* to check which port the arduino is hooked up on the pi, open the arduino IDE
* to open the arduino IDE, use root instead of the normal way - sudo arduino
* then, change the usb port in the python code (matplotlibtest.py)
* after the arduino is running, run the python code that makes the graph - sudo python matplotlibtest.py
* here's how it works: the arduino is gonna send an array of three numbers separated by a comma (currently through serial but there's a problem with insufficient power supply on the arduino). the python code receives it and slice it up, remove the comma and retrieve those three values. those three values are what the graph is gonna be made of.
* possible solution: instead of usb serial, use i2c. but the code's gonna need a lot of changes.

### Electrical - Arduino
* integrate servos with push buttons; use 1 button to represent insertion of can, 1 button to represent insertion of glass, and so on...
* when button is pressed, specific combination of servos will move in specific direction
* integrate LCD to display messages like "Can was deposited!", "Glass was deposited", "plastic = 23, cans = 2, bottle = 54", or anything else that seems logical
* integrate LCD, servos and buttons all together, modularize code best as possible
* account for wire management when mounting to garbage can

## GitHub
Please push any code to GitHub in a semi-organized manner with a clean commit message describing what has changed

### Process for Pushing Code to GitHub
*assuming you have git setup on your machine* if not then find a tutorial/youtube video
1. git status -- see what changes are made
2. git add . -- add all files that have changed
3. git commit -m "message" -- commit changes locally with a message indicating the changes made
4. git push origin master or git push -- this will push your changes to the GitHub repo
5. have a coffee, because why not

Worst case scenario is to add files directly on GitHub to the repo