# Design Specification

This page will contain the primary design specification for the project: **Assistive technology for the visually impaired**. If aspects of the design change, so will this document.

# 1. Document control
<table>
<tr>
<th>Version</th>
<th>Date</th>
<th>Modified By</th>
<th>Details</th>
</tr>
<tr>
<td>v1.0</td>
<td>15-5-2012</td>
<td>David Cristofaro</td>
<td>Initial version</td>
</tr>
<tr>
<td>v1.1</td>
<td>23-5-2012</td>
<td>David Cristofaro</td>
<td>Include Hardware specifications</td>
</tr>
<tr>
<td>v1.2</td>
<td>24-5-2012</td>
<td>David Cristofaro</td>
<td>Include Software specifications</td>
</tr>

</table>
Refer to the [Page History](https://github.com/dtcristo/virtucane/wiki/Design/_history) for more details.

# 2. Introduction
The project is divided into two main sections: software implementations of various computer vision detection algorithms and a hardware device to provide haptic feedback to the visually impaired user. This documentation provides details about the decisions made which effect the design of the project. Where multiple choices for a solution arose, descriptions have been provided justifying the choice made.

# 3. Software specifications
The software developed here has the primary purpose of assisting the visually impaired with everyday tasks. Initially two specific tasks have been considered. Text localisation/OCR as well as detecting static everyday objects such as power point sockets. This section details specifications related to the software implementations in this project. This includes algorithms used and details about software libraries used.

## 3.1 Software libraries
The [OpenCV](http://code.opencv.org/) computer vision library is used as the foundation for the implementations here. It provides commonly used functions for interacting with image data. It is a relatively high level library, in that it provides implementations of many complex object detection methods commonly used in computer vision. Other libraries like [libCVD](http://www.edwardrosten.com/cvd/) were considered however I have had previous experience with OpenCV, hence it was the obvious choice.

## 3.2 Programming language
The majority of the work here will be developed using C++. This was chosen as the language as it offers a high level of performance and is compatible on nearly any platform. In addition, the computer vision libraries like OpenCV and libCVD are primarily written for C++.

If software is to be developed for [Andriod](http://www.android.com/) smartphones, a combination of Java and C++ will be used. In Android, a Java layer is used to interface with the hardware and the user. Using the Java Native Interface (JNI), native C++ code can be embedded within an application using the [Android NDK](http://developer.android.com/sdk/ndk/index.html). This allows for maximum performance not offered by Java. It also allows C++ libraries to be utilised in an Android application.

## 3.3 Text localisation and OCR
A software system has been developed to read text in the environment. Examples include text on signs, numbers in elevators, etc. The detection process includes three main stages.

### 3.3.1 Stroke Width Transformation (SWT)
First, regions of an image that may contain text need to be identified. This is done using a method known as the Stroke Width Transformation (SWT). The method is detailed [here](http://research.microsoft.com/pubs/149305/1509.pdf). The implementation developed here is an extension of the work by Menglong Zhu's ROS package [read_text](http://www.ros.org/wiki/read_text).

### 3.3.2 Optical Character Recognition (OCR)
Once a candidate region of text has been found using the SWT, the text or numbers need to be decoded using optical character recognition. Numerous solutions exist for OCR. One of the more popular open source OCR libraries is [Tesseract](http://code.google.com/p/tesseract-ocr/). As it is relatively well supported and open source, it was chosen. Commercial OCR libraries exist and generally produce more accurate outputs. However, these libraries require a commercial licence. This may be explored in the future if more robust recognition is required.

### 3.3.3 Text to speech
To speak audible results of the text detection, text to speech technology is used. As with OCR, there are many text to speech libraries around. Since initial development has been on OS X, the Apple text to speech feature was used to speak the results. It is simple to incorporate into a design, requiring a single command line call. When the software is ported to other platforms (such as Linux), other text to speech libraries will need to be explored.

## 3.4 Power point detection
Finding power points in a room was a problem identified during a meeting with Vision Australia. Two major methods of solving this problem have been explored: using a [cascade classifier](http://opencv.itseez.com/modules/objdetect/doc/cascade_classification.html), and [template matching](http://opencv.itseez.com/modules/imgproc/doc/object_detection.html). This final choice was the template matching approach.

### 3.4.1 Cascade classifier
The cascade classifier approach is the same way most facial recognition algorithms work. A classifier is trained with a large dataset of training images. In this case the dataset is a series of power point plugs with various affine transformations and filters. The classifier is trained by comparing images to another set of background images (not containing the object to be detected). The classifier "learns" what the detected object looks like and can accurately detect it in a scene. The classifier has proven difficult to train, since the power point plug is a static object, the template matching method was developed instead.

### 3.4.2 Template matching
Template matching takes a template image and slides it over the current frame in the scene. For every pixel, a cross correlation is calculated and a match strength is stored for that pixel. After the template has been compared with every pixel in the frame, if the largest match strength is above a given threshold, a positive detection is recorded. This method will only work for detecting power points at a fixed distance (depending of the size of the template). To make the method "multi-scale", multiple templates of various sizes are used. This approach was chosen as it would be relatively robust and fast to implement. Performance would significantly reduce the more templates that are used. A number of methods to speed up processing have also been explored.

# 4. Hardware specifications
This section details the hardware to be used in the haptic feedback device. In summary, this will be a portable handheld device. It will have a camera mounted to provide visual input into the system. The device will feature an array of 9 vibration motors for feedback. The user grips the device with fingers covering the 9 vibration motors (as shown in Figure 2). When the camera detects the object it is looking for, the corresponding vibration motor will actuate depending on the position of the detected object in the frame. This will allow the visually impaired user to effectively locate the detected object using only haptic feedback.

The images below shows the top left motor actuation in the case where the the detected object appears in the top right portion of the camera's frame.

![Frame](http://f.cl.ly/items/31371v2g373O091z0a33/Frame.png)  
**Figure 4.1: A detected object appears in the top left section of a frame.**

![Hand with buzz](http://f.cl.ly/items/101R3R3c3u0K1Q433h3s/hand_buzz.png)  
**Figure 4.2: The top left vibration motor actuates in response to the detected object.**

The image below shows a mockup of what an initial prototype may look like. The Gumstix board, camera and power supply will be mounted inside a toilet paper roll. The grey circles around the surface show the small vibration motors. Eventually the casing may be constructed from a more permanent material, perhaps using mouldable plastic or fabricated with a 3D printer.

![Mockup](http://f.cl.ly/items/2M052m0R3l2m2R360W0A/Screen%20Shot%202012-05-23%20at%204.30.56%20PM.png)  
**Figure 4.3: A mockup of what the haptic feedback device may look like.**

## 4.1 Gumstix Overo series computer-on-module (COM)
The main processing for the portable device will be an ARM based system. ARM CPUs are the leading processors in mobile devices such as smartphones. This is because they offer excellent performance with minimal power requirements. This is the perfect for a portable device requiring maximum computational power with minimal energy consumption.

There are many ARM based computers on the market. These include devices like the [Raspberry Pi](http://www.raspberrypi.org/), the [Arduino Due](http://arduino.cc/blog/2011/09/17/arduino-launches-new-products-in-maker-faire/) and the [BeagleBone](http://beagleboard.org/bone). The Raspberry Pi includes many IO ports that would not be required in the final device, this includes VGA and ethernet. Also, its size is quite restrictive. The Arduino Due on the other hand is underpowered, with a cpu running at only 96MHz. The BeagleBone is a good choice but the hardware is still quite large.

![Gumstix Overo](http://2.bp.blogspot.com/_Gz1rTrYvQY0/Sc0c0k_wQjI/AAAAAAAAAI4/yj5UxEndztw/s320/prd-overo1.jpg)  
**Figure 4.4: Gumstix Overo Water STORM COM**

The final choice came down to the [Gumstix Overo](https://www.gumstix.com/store/index.php?cPath=33) series of computer-on-module (COM). These ARM boards have the same size as a stick of gum (hence the name). They measure just 17mm x 58mm. There are a number of models in the series with various features. Some of the higher end features (such as wifi) will not be required in this project so a cheaper model can be used instead. The [Overo WaterSTORM COM](https://www.gumstix.com/store/product_info.php?products_id=265) has appropriate specs for the project. It features an ARM Cortex-A8 processor running at 800MHz and includes 512MB of RAM, DaVinci Digital Video Processor and a POWER SGC Graphics Accelerator. These features will be useful for the many computer vision problems this device will be capable of solving.

## 4.2 Gumstix compatible Caspa VL camera

![Caspa VL](https://www.gumstix.com/store/images/PKG30009C.overview.jpg)  
**Figure 4.5: Gumstix Caspa VL camera**

The chosen camera is the Gumstix [Caspa VL](https://www.gumstix.com/store/product_info.php?products_id=260) camera. This was chosen as it has full compatibility with the Overo series COM boards. This camera is also small enough to be embedded in a small portable device. The resolution of the camera is WVGA (753x480), this resolution is adequate for the computer vision tasks required. The non HD resolution also allows for faster processing, this is especially useful when running on modest ARM hardware like the Overo COM. There are two versions of the Caspa camera, the [full spectum](https://www.gumstix.com/store/product_info.php?products_id=254) (FS) and the visible light (VL) versions. Both models have the same camera sensor but feature different filters to block out various frequencies of light. The VL version was chosen as visible light is what is required.

## 4.3 Gumstix Pinto-TH prototyping board

![Pinto-TH](https://www.gumstix.com/store/images/PKG30011.overview.jpg)  
**Figure 4.6: Gumstix Pinto-TH prototyping board**

To connect the Gumstix to the vibration motors, a prototyping board is required. The Overo series Gumstix connects to the prototyping board and gives access to IO pins. Here, the vibration motors will be soldered.

Another option is to use the [RoboVero](https://www.gumstix.com/store/product_info.php?products_id=262) board. This is similar to the Pinto-TH as it allows connections to IO pins. It also includes a gyroscope, accelerometer and magnetometer, providing extra functionality useful in other applications. This board is about four times larger than the Pinto-TH and may not be small enough to fit within the handheld device.

## 4.4 Sparkfun vibration motors

![Vibration motor](http://dlnmh9ip6v2uc.cloudfront.net/images/products/VibrationMotor-01-L_i_ma.jpg)  
**Figure 4.7: Sparkfun vibration motor (coin shows size comparison).**

The tiny [Sparkfun vibration motors](http://www.sparkfun.com/products/8449) provide the vibration feedback to the user. These motors are small and cheap enough to have an array of nine. They draw a small amount of current, so can be driven directly from the Gumstix.

## 4.5 MicroSD card

![MicroSD](http://www.mrgadget.com.au/uploaded_images/kingston_1gb_sd_micro_memory_card-749240.gif)  
**Figure 4.8: 1GB MicroSD card**

The Gumstix COM requires a MicroSD card for the operating system and other software. 1GB should be adequate for this purpose.

## 4.6 Battery pack

![Battery holder](http://f.cl.ly/items/2H122P2w1G442Y2q3M39/BholdAA-4Cell-2x2%2520-%2520BH14AAW.jpeg)  
**Figure 4.9: 4x AAA battery holder**

The Gumstix can be powered by standard AA batteries. It is [recommended](http://docwiki.gumstix.org/index.php/Batteries) that 3 or 4 cells are used to power the device. 4 cells are used if they are rechargeable 1.2V NiMH.