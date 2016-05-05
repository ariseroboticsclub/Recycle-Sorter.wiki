#Welcome to the Recycle-Sorter wiki!

## Goals for MUSEUM CHALLENGE:

### How to use Raspberry Pi Software (All on GitHub)
*Everything to do with CannyEdgeDetection and Contours is in the Experiments folder

*The script for making the camera take a picture is in the root (not in any folder)

*Have a look at opencv_image.py to find out how to take a picture with the picamera with code 

****If using Contours: make a new class for all the opencv stuff that contains:

*1. Image capture (in opencv_image.py use imwrite() to make the png file)*

*2. Convert picture to greyscale which creates a new image

*3. Make the contours on the new greyscale imagefile

*4. Try some algorithm, making drawing to match the contour and the shapes (different from below)

*5. Refer to problems with processing contours below 

### Layout - Software - Raspberry Pi
* (done) binary representation (black & white / grayscale) of cups/cans/bottles using OpenCV & PiCamera
    - used OpenCV black magic to create greyscale images (required for CannyEdgeDectection in OpenCV library)
* (done) [contours](http://opencv-python-tutroals.readthedocs.org/en/latest/py_tutorials/py_imgproc/py_contours/py_contours_begin/py_contours_begin.html#contours-getting-started) around binary image
    -were drawn after CannyEdgeDetection 
* use [match shape](http://opencv-python-tutroals.readthedocs.org/en/latest/py_tutorials/py_imgproc/py_contours/py_contours_more_functions/py_contours_more_functions.html) tutorial to compare our binary shape and new image taken by PiCamera
    -had an array of contours but comparing them will not work because each contour is a few pixels on some edge of the container

    -this means the whole contour you see in the blue line is not the contour. It is made of many contours. 
* Try out Haar Cascades
* check out sample code under /home/arise/arise/Recycle-Sorter/testing_opencv folder, examples are mostly from [OpenCV](http://opencv-python-tutroals.readthedocs.org/en/latest/index.html), use the opencv_image.py script to take image using PiCamera and save via OpenCV

## GitHub
Please push any code to GitHub in a semi-organized manner with a clean commit message describing what has changed

### Process for Pushing Code to GitHub
*assuming you have git setup on your machine* if not then find a tutorial/youtube video
*1. git status -- see what changes are made
*2. git add . -- add all files that have changed OR .filename to re-add the file that was changed
*3. git commit -m "message" -- commit changes locally with a message indicating the changes made
*4. git push origin master or git push -- this will push your changes to the GitHub repo
*5. have a coffee, because why not

Worst case scenario is to add files directly on GitHub to the repo

##Below notes are from Design Day (not relevant to Museum Challenge)
[Design Day (Completed)](https://engineering.uottawa.ca/design-day): Tuesday, March 29 | 11:30 a.m. to 2:30 p.m. SITE Atrium.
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