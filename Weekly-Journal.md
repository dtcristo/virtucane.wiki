# Weekly Journal

Here is a journal of progress through the project. It includes a short summary of what has been done and discussed in meetings each week.

## Semester 1

### Week 1, 2/3/12
* Completed a [poster](http://dl.dropbox.com/u/132554/trvi_cristofaro_feb2012.pdf) for the initial work done in text recognition. For more info on this project, see [dtcristo/read_text](https://github.com/dtcristo/read_text).
* Working on report for Summer Research Program.
* Completing administrative tasks related to FYP.

### Week 2, 9/3/12
* Researching computer vision datasets. Looking for one with just numbers. If I can't find one, I will consider making my own.
* Found the paper [Reading Digits in Natural Images with Unsupervised Feature Learning](http://ufldl.stanford.edu/housenumbers/nips2011_housenumbers.pdf). This paper details a dataset of 600,000 digits. The data is from Google Street View House Numbers (SVHN). I plan to use this dataset to test the accuracy and robustness of my software.
* Found the paper [End-to-End Scene Text Recognition](http://vision.ucsd.edu/~kai/pubs/wang_iccv2011.pdf), which details a complete system for text recognition in natural scenes.
* Searching for other open source implementations of the stroke width transformation. In addition the the C++ implementation in a [ROS package](http://www.ros.org/wiki/read_text), I found another C++ implementation for a [Nokia N900](https://sites.google.com/site/roboticssaurav/strokewidthnokia).

### Week 3, 16/3/12
* Discovered some commercial products available that perform complex computer vision tasks with seamless user interaction.
	* [Word Lens](http://wordlens.com/) - A smartphone translation app that performs real-time text localisation, identification and translation.
	* [IQ Engines](http://www.iqengines.com/) - A commercial API for adding object recognition to Android and iOS apps.
* Decided to investigate **localising power points** in a room. This was one of the problems raised in the first meeting with Vision Australia.
	
### Week 4, 23/3/12
* Reading about general object recognition for use on power points. The [Viola-Jones](http://en.wikipedia.org/wiki/Viola%E2%80%93Jones_object_detection_framework) method (typically used for faces) is the first method investigated. This algorithm has been implemented in [OpenCV](http://opencv.itseez.com/trunk/modules/objdetect/doc/cascade_classification.html).
* Compiled [sample code](http://opencv.itseez.com/trunk/doc/tutorials/objdetect/cascade_classifier/cascade_classifier.html) using this method. This program works with a face detection xml file. Once we have trained the system to recognise power points, this code will also work for that.
* Started taking photos of power points for use in the classifier training.

### Week 5, 30/3/12
* Started researching **template matching** for power point detection. This would be faster than Viola-Jones and it would require less training. Will still proceed with Viola-Jones and compare the results.
* Meeting with Vision Australia.
	* Discussed the procedures of testing prototypes.

### Week 6, 6/4/12
* Implemented OpenCV's sample for [Template Matching](http://opencv.itseez.com/trunk/doc/tutorials/imgproc/histograms/template_matching/template_matching.html#template-matching). Discovered that this implementation is neither multiscale nor perspective invariant. This is not suitable for detecting power points in scene images. We seek a more comprehensive implementation.
* Looked into the prospect of using FAST corners to detect the power point port. Generally there are 6 corners detected for each port. If I develop an algorithm to search for this arrangement, this could detect the power point.

### Week 7, 20/4/12
* Continuing to investigate the template matching approach for power point detection. The following are procedures that I will attempt to try and improve matching:
	* **Multiscale matching** - Perform a few passes of OpenCV's template algorithm with a different sized template for each. Rescaling of the template can be done using [Image Pyramids](http://opencv.itseez.com/trunk/doc/tutorials/imgproc/pyramids/pyramids.html). Find which scale gives the best match and show that as a matched region. Also investigate how small the plug can be (in pixels) and still achieve accurate matching.
	* **Blurring the template** - This should allow for some variation of perspective for the input images.
	* **Gradient matching** - Using the Sobel operator to find gradient values in x and y, we can make a gradient template to compare to a gradient image.
	* **Multi stage process** - We can first use a less precise matching process to find *candidate regions* that may contain power points. For this process we could find areas of high contrast or detail. The set of candidate regions reduces the search space for the more precise matching process.
* Will test various matching techniques by using recorded video footage. Therefore I can compare the methods directly (with the same input).
* Will look into using some sort of visual tag on power points to assist with identification. This may be a bright coloured border around the power point.

### Week 8, 27/4/12
* Implemented a multiscale template matching program for power point detection. Works by using 6 different sized templates. Results are good.
* Attempting to load pre-recorded video into OpenCV instead of using the webcam feed. This is causing problems. I need to investigate the cause of these issues.
* Developed the [Requirements Analysis](https://github.com/dtcristo/virtucane/wiki/Requirements) for the project.

### Week 9, 4/5/12
* I will profile the performance of my template matching code to find any bottlenecks. I can then optimise these to increase the frame rate during matching. We predict that the frame rate will be approximately three times slower when running on an ARM chip compared to a modern laptop. Other ways to speed up code include turning on all optimisations by running in release mode.
* I need to investigate various computer vision metrics for measuring performance of both my text detection and power point detection. This will enable me to perform parameter sweeps (tweaking different variables) to produce numerical results and graphs. The graphs may be similar to a precision-recall curve. This analysis will also involve drawing use-case diagrams, to discover the range of situations in which detection is needed. Such as distance from wall, angle, etc.
* I will start to think about a hardware implementation, using a Gumstix and small vibration motors. I will draft plans for a possible hardware device, create sketches or 3D mockups and write up a list of parts I would need.

### Week 10, 11/5/12
* Started compiling images for a power point dataset. Setup a tripod and camera in the lab in front of a power point. Collected a series of photos at various distances, angles and orientations. These will be used to measure the limitations of the detection system. I will be able to find the maximum distance, angle etc that is able to be detected.
* Still need to take more photos, of power points "in the wild". Ie. not in laboratory conditions. For these test cases I will not measure the distance from the plug. These will be used for creating statistics on match performance. The paper "Performance Evaluation of Object Detection and Tracking Systems" contains a series of generic object detection metrics. These include things like detection rate, specificity and accuracy.
* I created a small application to tag images. This application takes a directory of .jpg images and displays them on the screen one at a time. I click the corners of the power point region to create a bounding box around the positive region. I then press spacebar to save these two points into a .txt file with the same filename as the image. This metadata can then be read back later providing a "ground truth".

### Week 11, 18/5/12
* Finished collecting images for my power point dataset. The remaining images are power points around my hose. They are not taken from measured distances. They are at positions a user will likely be in when using a system like this. Distance approx. 1-1.5m away from the plug.
* Tested template matching using the metrics described in the paper from last week. Using three templates at 25, 17 and 12 pixels each, a detection rate of 0.87 was achieved and a false alarm rate (FAR) of 0.26. This detection rate is good, but the FAR could be better. Also, with these settings, the system runs at 30fps, which is great.

### Week 12, 25/5/12
* Developed a [Design Specification](https://github.com/dtcristo/virtucane/wiki/Design-Specification) for the project.
* Continued to produce results for the presentation.
* Started to create slides for the presentation.

## Semester 2

### Week 1, 27/7/12
* Over the mid-year break I ordered some parts for the hardware component of the project. The parts list included.  
	* [Gumstix FireSTORM](https://www.gumstix.com/store/product_info.php?products_id=267) (with Wi-Fi, Bluetooth and DSP) ($219)
	* [Caspa VL camera](https://www.gumstix.com/store/product_info.php?products_id=260) (WVGA resolution) ($75). There are [HD cameras](http://www.e-consystems.com/5MP_camera_gstix.asp) available but they are a lot more bulky and may not fit within the device.
	* [Pinto-TH prototype board](https://www.gumstix.com/store/product_info.php?products_id=239) ($27.50)
	* Optional: [Summit board](https://www.gumstix.com/store/product_info.php?products_id=215) ($49). Summit board would be used for running software on the Gumstix in a desktop environment. Would help when setting it up and debugging problems. May not be entirely necessary as I could just SSH into the Gumstix over Wi-Fi instead.  
	* 10 x [Vibration motors](http://www.sparkfun.com/products/8449) (one spare) ($44.60)
* After the Gumstix arrived, I started experimenting with it. I have achieved success with the GPIO outputs. I still need to complete setup of the development environment on the Gumstix as well as getting the Caspa camera to work.

### Week 2, 3/8/12
* Connected all 9 vibration motors to ribbon cable and interfaced this to a breadboard (powered by AA's). Arranged the motors in a grid pattern on a cardboard cylinder. After testing this configuration, it has proven ineffective. An individual motor actuating cannot be specifically identified. A new configuration for the motors needs to be found.
* **TODO - Haptics**:
Experiment with different configurations of the vibration sensors (back of fingers, etc). This could include mounting the motors into a glove.
Attach a small protrusion (perhaps hot glue) to the vibration motor to increase the feeling on the skin.
Find the tactile resolution of human skin.
* **TODO - Gumstix**:
Working on getting the Caspa camera working with the Gumstix. This may require recompiling the kernel with the appropriate driver module included.

### Week 3, 10/8/12
* Taped vibration motors to my palm and performed a blind test. I was able to accurately identify which motor was actuated at any given time.
* Experimenting with different builds of Linux for the Gumstix platform. I settled with [Linaro ALIP](https://wiki.linaro.org/Platform/UserPlatforms/Heads/ALIP), a stripped down version of Ubuntu with the Xfce shell designed for ARM devices.
* Created an [issue tracker](https://github.com/dtcristo/virtucane/issues) within GitHub to track the TODO list for the project.
* Purchased a pair of cotton gloves to mount the vibration motors.
* Started research for a journal club presentation. The presentation will be an overview of wearable computers and haptic feedback devices with a focus on applications for the visually impaired. Here are some of the resources I have discovered:
	* [Wearable Assistive Devices for the Blind](http://www.robotica-up.org/PDF/Wearable4Blind.pdf)
	* [A ​2D Vibration Array as an Assistive Device for Visually Impaired](http://cl.ly/0S11010P3q3i)
	* [Silicon nanomembranes for fingertip electronics](Silicon nanomembranes for fingertip electronics)
	* Interaction Design Foundation's chapter on [Wearable Computing](http://www.interaction-design.org/encyclopedia/wearable_computing.html)
	
### Week 4, 17/8/12
* Crudely mountunted the vibration motors to a glove and experimented with various positions to provide maximum tactile feeling.
* Designed and tested a simple circuit to connect the GPIO of the Gumstix to the vibration motors. The circuit is designed around the BSP297 MOSFET.
* Installed OpenCV on the Linaro build for the Gumstix. Managed to get it compiled and running. The only issue I have now is that both the CaspaVL camera and a USB webcam will not work with OpenCV. I need to experiment with driver modules or potentially use a different build of Linux to get this working.
* Continued research for journal club presentation. Found the [EyeRing](http://fluid.media.mit.edu/people/suranga/current/eyering.html), a project by MIT Media Lab that is quite similar to mine.

### Week 5, 24/8/12
* Continued the literature review, research will use these references in both presentation this week and the final report.
* Completed slides for the journal club presentation.

### Week 6, 31/8/12
* Achieved operation of a USB webcam on the Gumstix. This involved recompiling the Linux kernel with the V4L2 driver enabled.
* The CaspaVL camera still doesn't work.

### Week 7, 7/9/12
* Testing OpenCV code previously written running on the Gumstix. It is quite slow. Need to improve performance.

### Week 8, 14/9/12
* Soldered legs onto the BSP297 MOSFETs.
* Created the interface circuit between the Gumstix GPIO and the vibration motors.
* Compiled libCVD and have it running on the Gumstix.
* Testing various GPIO pins on the Gumstix. Can only get six (6) of them to work.

### Week 9, 21/9/12
* Managed to get all 9 of the required GPIO pins working.
* Wrote a simple OpenCV program to detect a blue "blob" and send a signal to the appropriate vibration motor to actuate.