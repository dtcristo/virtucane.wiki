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

</table>
Refer to the [Page History](https://github.com/dtcristo/virtucane/wiki/Design/_history) for more details.

# 2. Introduction
The project is divided into two main sections: software implementations of various computer vision detection algorithms and a hardware device to provide haptic feedback to the visually impaired user. This documentation provides details about the decisions made which effect the design of the project. Where multiple choices for a solution arose, descriptions have been provided justifying the choice made.

<!---
# 3. Software specifications
This section details specifications related to the software portion of the project. This includes algorithms used 

## 3.1 Software libraries
The **OpenCV** computer vision library is used as the primary 

## 3.2 Programming language and IDE

## 3.3 Text localisation and OCR

## 3.4 Power point detection
-->

# 3. Hardware specifications
This section details the hardware to be used in the haptic feedback device. In summary, this will be a portable handheld device. It will have a camera mounted to provide visual input into the system. The device will feature an array of 9 vibration motors for feedback. The user grips the device with fingers covering the 9 vibration motors. When the camera detects the object it is looking for, the corresponding vibration motor will actuate depending on the position of the detected object in the frame. This will allow the visually impaired user to effectively locate the detected object using only haptic feedback.

The image below shows a mockup of what an initial prototype may look like. The Gumstix board, camera and power supply will be mounted inside a toilet paper roll. The grey circles around the surface show the small vibration motors.

![Mockup](http://f.cl.ly/items/2M052m0R3l2m2R360W0A/Screen%20Shot%202012-05-23%20at%204.30.56%20PM.png)

## 3.1 Gumstix Overo series computer-on-module (COM)
The main processing for the portable device will be an ARM based system. ARM CPUs are the leading processors in mobile devices such as smartphones. This is because they offer excellent performance with minimal power requirements. This is the perfect for a portable device requiring maximum computational power with minimal energy consumption.

There are many ARM based computers on the market. These include devices like the [Raspberry Pi](http://www.raspberrypi.org/), the [Arduino Due](http://arduino.cc/blog/2011/09/17/arduino-launches-new-products-in-maker-faire/) and the [BeagleBone](http://beagleboard.org/bone). The Raspberry Pi includes many IO ports that would not be required in the final device, this includes VGA and ethernet. Also, its size is quite restrictive. The Arduino Due on the other hand is underpowered, with a cpu running at only 96MHz. The BeagleBone is a good choice but the hardware is still quite large.

![Gumstix Overo](http://2.bp.blogspot.com/_Gz1rTrYvQY0/Sc0c0k_wQjI/AAAAAAAAAI4/yj5UxEndztw/s320/prd-overo1.jpg)

The final choice came down to the [Gumstix Overo](https://www.gumstix.com/store/index.php?cPath=33) series of computer-on-module (COM). These ARM boards have the same size as a stick of gum (hence the name). They measure just 17mm x 58mm. There are a number of models in the series with various features. Some of the higher end features (such as wifi) will not be required in this project so a cheaper model can be used instead. The [Overo WaterSTORM COM](https://www.gumstix.com/store/product_info.php?products_id=265) has appropriate specs for the project. It features an ARM Cortex-A8 processor running at 800MHz and includes 512MB of RAM, DaVinci Digital Video Processor and a POWER SGC Graphics Accelerator. These features will be useful for the many computer vision problems this device will be capable of solving.

## 3.2 Gumstix compatible Caspa VL camera

![Caspa VL](https://www.gumstix.com/store/images/PKG30009C.overview.jpg)

The chosen camera is the Gumstix [Caspa VL](https://www.gumstix.com/store/product_info.php?products_id=260) camera. This was chosen as it has full compatibility with the Overo series COM boards. This camera is also small enough to be embedded in a small portable device. The resolution of the camera is WVGA (753x480), this resolution is adequate for the computer vision tasks required. The non HD resolution also allows for faster processing, this is especially useful when running on modest ARM hardware like the Overo COM. There are two versions of the Caspa camera, the [full spectum](https://www.gumstix.com/store/product_info.php?products_id=254) (FS) and the visible light (VL) versions. Both models have the same camera sensor but feature different filters to block out various frequencies of light. The VL version was chosen as visible light is what is required.

## 3.3 Gumstix Pinto-TH prototyping board

![Pinto-TH](https://www.gumstix.com/store/images/PKG30011.overview.jpg)

To connect the Gumstix to the vibration motors, a prototyping board is required. The Overo series Gumstix connects to the prototyping board and gives access to IO pins. Here, the vibration motors will be soldered.

## 3.4 Sparkfun vibration motors

![Vibration motor](http://dlnmh9ip6v2uc.cloudfront.net/images/products/VibrationMotor-01-L_i_ma.jpg)

The tiny [Sparkfun vibration motors](http://www.sparkfun.com/products/8449) provide the vibration feedback to the user. These motors are small and cheap enough to have an array of nine. They draw a small amount of current, so can be driven directly from the Gumstix.

## 3.5 MicroSD card

![MicroSD](http://www.mrgadget.com.au/uploaded_images/kingston_1gb_sd_micro_memory_card-749240.gif)

The Gumstix COM requires a MicroSD card for the operating system and other software. 1GB should be adequate for this purpose.

## 3.6 Battery pack

![Battery holder](http://f.cl.ly/items/2H122P2w1G442Y2q3M39/BholdAA-4Cell-2x2%2520-%2520BH14AAW.jpeg)

The Gumstix can be powered by standard AA batteries. It is [recommended](http://docwiki.gumstix.org/index.php/Batteries) that 3 or 4 cells are used to power the device. 4 cells are used if they are rechargeable 1.2V NiMH.