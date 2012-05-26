# Weekly Journal

Here is a journal of progress through the project. It includes a short summary of what has been done and discussed in meetings each week.

## Week 1, 2/3/12
* Completed a [poster](http://dl.dropbox.com/u/132554/trvi_cristofaro_feb2012.pdf) for the initial work done in text recognition. For more info on this project, see [dtcristo/read_text](https://github.com/dtcristo/read_text).
* Working on report for Summer Research Program.
* Completing administrative tasks related to FYP.

## Week 2, 9/3/12
* Researching computer vision datasets. Looking for one with just numbers. If I can't find one, I will consider making my own.
* Found the paper [Reading Digits in Natural Images with Unsupervised Feature Learning](http://ufldl.stanford.edu/housenumbers/nips2011_housenumbers.pdf). This paper details a dataset of 600,000 digits. The data is from Google Street View House Numbers (SVHN). I plan to use this dataset to test the accuracy and robustness of my software.
* Found the paper [End-to-End Scene Text Recognition](http://vision.ucsd.edu/~kai/pubs/wang_iccv2011.pdf), which details a complete system for text recognition in natural scenes.
* Searching for other open source implementations of the stroke width transformation. In addition the the C++ implementation in a [ROS package](http://www.ros.org/wiki/read_text), I found another C++ implementation for a [Nokia N900](https://sites.google.com/site/roboticssaurav/strokewidthnokia).

## Week 3, 16/3/12
* Discovered some commercial products available that perform complex computer vision tasks with seamless user interaction.
	* [Word Lens](http://wordlens.com/) - A smartphone translation app that performs real-time text localisation, identification and translation.
	* [IQ Engines](http://www.iqengines.com/) - A commercial API for adding object recognition to Android and iOS apps.
* Decided to investigate **localising power points** in a room. This was one of the problems raised in the first meeting with Vision Australia.
	
## Week 4, 23/3/12
* Reading about general object recognition for use on power points. The [Viola-Jones](http://en.wikipedia.org/wiki/Viola%E2%80%93Jones_object_detection_framework) method (typically used for faces) is the first method investigated. This algorithm has been implemented in [OpenCV](http://opencv.itseez.com/trunk/modules/objdetect/doc/cascade_classification.html).
* Compiled [sample code](http://opencv.itseez.com/trunk/doc/tutorials/objdetect/cascade_classifier/cascade_classifier.html) using this method. This program works with a face detection xml file. Once we have trained the system to recognise power points, this code will also work for that.
* Started taking photos of power points for use in the classifier training.

## Week 5, 30/3/12
* Started researching **template matching** for power point detection. This would be faster than Viola-Jones and it would require less training. Will still proceed with Viola-Jones and compare the results.
* Meeting with Vision Australia.
	* Discussed the procedures of testing prototypes.

## Week 6, 6/4/12
* Implemented OpenCV's sample for [Template Matching](http://opencv.itseez.com/trunk/doc/tutorials/imgproc/histograms/template_matching/template_matching.html#template-matching). Discovered that this implementation is neither multiscale nor perspective invariant. This is not suitable for detecting power points in scene images. We seek a more comprehensive implementation.
* Looked into the prospect of using FAST corners to detect the power point port. Generally there are 6 corners detected for each port. If I develop an algorithm to search for this arrangement, this could detect the power point.

## Week 7, 20/4/12
* Continuing to investigate the template matching approach for power point detection. The following are procedures that I will attempt to try and improve matching:
	* **Multiscale matching** - Perform a few passes of OpenCV's template algorithm with a different sized template for each. Rescaling of the template can be done using [Image Pyramids](http://opencv.itseez.com/trunk/doc/tutorials/imgproc/pyramids/pyramids.html). Find which scale gives the best match and show that as a matched region. Also investigate how small the plug can be (in pixels) and still achieve accurate matching.
	* **Blurring the template** - This should allow for some variation of perspective for the input images.
	* **Gradient matching** - Using the Sobel operator to find gradient values in x and y, we can make a gradient template to compare to a gradient image.
	* **Multi stage process** - We can first use a less precise matching process to find *candidate regions* that may contain power points. For this process we could find areas of high contrast or detail. The set of candidate regions reduces the search space for the more precise matching process.
* Will test various matching techniques by using recorded video footage. Therefore I can compare the methods directly (with the same input).
* Will look into using some sort of visual tag on power points to assist with identification. This may be a bright coloured border around the power point.

## Week 8, 27/4/12
* Implemented a multiscale template matching program for power point detection. Works by using 6 different sized templates. Results are good.
* Attempting to load pre-recorded video into OpenCV instead of using the webcam feed. This is causing problems. I need to investigate the cause of these issues.
* Developed the [Requirements Analysis](https://github.com/dtcristo/virtucane/wiki/Requirements) for the project.

## Week 9, 4/5/12
* I will profile the performance of my template matching code to find any bottlenecks. I can then optimise these to increase the frame rate during matching. We predict that the frame rate will be approximately three times slower when running on an ARM chip compared to a modern laptop. Other ways to speed up code include turning on all optimisations by running in release mode.
* I need to investigate various computer vision metrics for measuring performance of both my text detection and power point detection. This will enable me to perform parameter sweeps (tweaking different variables) to produce numerical results and graphs. The graphs may be similar to a precision-recall curve. This analysis will also involve drawing use-case diagrams, to discover the range of situations in which detection is needed. Such as distance from wall, angle, etc.
* I will start to think about a hardware implementation, using a Gumstix and small vibration motors. I will draft plans for a possible hardware device, create sketches or 3D mockups and write up a list of parts I would need.

## Week 10, 11/5/12
* Started compiling images for a power point dataset. Setup a tripod and camera in the lab in front of a power point. Collected a series of photos at various distances, angles and orientations. These will be used to measure the limitations of the detection system. I will be able to find the maximum distance, angle etc that is able to be detected.
* Still need to take more photos, of power points "in the wild". Ie. not in laboratory conditions. For these test cases I will not measure the distance from the plug. These will be used for creating statistics on match performance. The paper "Performance Evaluation of Object Detection and Tracking Systems" contains a series of generic object detection metrics. These include things like detection rate, specificity and accuracy.
* I created a small application to tag images. This application takes a directory of .jpg images and displays them on the screen one at a time. I click the corners of the power point region to create a bounding box around the positive region. I then press spacebar to save these two points into a .txt file with the same filename as the image. This metadata can then be read back later providing a "ground truth".

## Week 11, 18/5/12
* Finished collecting images for my power point dataset. The remaining images are power points around my hose. They are not taken from measured distances. They are at positions a user will likely be in when using a system like this. Distance approx. 1-1.5m away from the plug.
* Tested template matching using the metrics described in the paper from last week. Using three templates at 25, 17 and 12 pixels each, a detection rate of 0.87 was achieved and a false alarm rate (FAR) of 0.26. This detection rate is good, but the FAR could be better. Also, with these settings, the system runs at 30fps, which is great.

## Week 12, 25/5/12
* Developed a [Design Specification](https://github.com/dtcristo/virtucane/wiki/Design-Specification) for the project.
* Continued to produce results for the presentation.
* Started to create slides for the presentation.
