# QR-Code

 * http://www.qrcode.com/en/index.html
 * https://en.wikipedia.org/wiki/QR_code
 * http://www.swisseduc.ch/informatik/theoretische_informatik/qr_codes/docs/qr_standard.pdf

## Sample QR code with "logo":
 * Original bogus sample url: http://supernova.eso.org/visitor/somefolder/8509384530
 * corresponding shorted url: http://goo.gl/MbGds5
 * Resulting QR code with "logo": ![Resulting sample QR code](http://www.mathematik.uni-kl.de/~motsak/files/qrcode.png)

 * other ideas for design QR codes: http://vecg.cs.ucl.ac.uk/Projects/SmartGeometry/halftone_QR/halftoneQR_sigga13.html (halftone QR codes)

# Integrated Scanner Units 

## Requirements:

* Reads QR-Code
* Fixed mount
* Internal Sensors, External- & Auto-Trigger
* Interface: RS-232 serial / USB HID Keyboard / USB COM
* lockable Label-Programming Mode!
* Lighting: visible red & green
* Beeper?

## Species:
* HONEYWELL Vuquest 3310g: https://www.honeywellaidc.com/en-US/Pages/Product.aspx?category=hands-free-barcode-scanner&cat=HSM&pid=Vuquest3310g
* Datalogic Gryphon (GFS4400+): http://www.datalogic.com/eng/products/automatic-data-capture/oem-products/gryphon-i-gfe4400-2d-pd-194.html
* Motorola DS457-SR (Zebra DS457-HD): http://pgrasc.org/wp-content/uploads/2013/06/DS457.pdf / https://www.zebra.com/us/en/products/scanners/fixed-mount-scanners/ds457.html
* Cognex DataMan: industrial & way too expensive!

# Software:

## Linux WebCam setup (V4L)

 * The Webcam HOWTO: http://www.tldp.org/HOWTO/Webcam-HOWTO/
 * https://wiki.archlinux.org/index.php/Webcam_setup
 * Linux UVC (USB Video Class Linux) driver and tools: http://www.ideasonboard.org/uvc/
 * Linux USB Video Class (UVC) kernel driver: https://www.kernel.org/doc/Documentation/video4linux/uvcvideo.txt
 * Video for Linux Two API Specification: http://www.linuxtv.org/downloads/legacy/video4linux/API/V4L2_API/spec/index.html
 * Apple Built-in iSight may require (only in case of Linux running directly on MBP):  http://bersace03.free.fr/ift/
 * Open Source Computer Vision Library: https://github.com/itseez/opencv
 * Video4Linux2 (UV4L) for RPi: 
http://blog.mafrog.info/lelectronique/raspberry-pi/installer-le-driver-video4linux2-uv4l/
 * VLC can capture & stream video: 
   * http://blog.raphinou.com/2007/08/building-webcam-recorder-with-vlc-ion.html 
   * http://xmodulo.com/live-stream-video-webcam-linux.html 
   * http://unix.stackexchange.com/questions/58526/trouble-getting-vlc-to-record-from-the-webcam-via-command-line
 * VLC can be controlled via Python: http://mih.voxindeserto.de/vlc_movieoverlays.html


## ZBar bar code reader

 * http://zbar.sourceforge.net/
 * https://pypi.python.org/pypi/zbar
 * Installing and using ZBar in Linux (Gentoo/Sabayon) to scan bar codes with your Webcam: https://fitzcarraldoblog.wordpress.com/2012/10/05/installing-and-using-zbar-in-linux-to-scan-bar-codes-with-your-webcam/
 * Scanning Barcodes / QR Codes with OpenCV using ZBar (on Windows): 
http://blog.ayoungprogrammer.com/2013/07/tutorial-scanning-barcodes-qr-codes.html
 * Real time QR Code / Bar code detection with webcam using OpenCV and ZBar: http://blog.ayoungprogrammer.com/2014/04/real-time-qr-code-bar-code-detection.html
 * Barcode and QR Code reader using OpenCV and ZBar: 
https://github.com/rportugal/opencv-zbar
 * detect a single QR code using OpenCV & Python & zbar: http://stackoverflow.com/q/28210912
 * QR-Code with OpenCV & zbar on RPi (in French): 
http://blog.mafrog.info/lelectronique/raspberry-pi/lecture-de-code-a-barre-et-qr-code-avec-opencv-et-zbar-sur-raspberry-pi/

## Zebra Crossing

* JavaScript QRCode reader for HTML5 enabled browser: https://github.com/LazarSoft/jsqrcode (Demo: http://webqr.com)
* ZXing ("Zebra Crossing"): https://github.com/zxing/zxing (in Java!)
* A quick and dirty Python wrapper for the ZXing: https://github.com/oostendo/python-zxing
* ZXing C++ Port: https://github.com/glassechidna/zxing-cpp
* Qt wrapper library for the ZXing decoding library: http://sourceforge.net/projects/qzxing/


# HW: (my cameras attached to Ubuntu 64 with VB GA / VB / MBP):

 * Apple Built-in iSight (MBP ~2007)
   * Product ID: 0x8502
   * Vendor  ID: 0x05ac  (Apple Inc.) 
 * Classic Silver (With 4 leds) 
   * Product ID: 0x300c
   * Vendor ID:	0x06f8
   * i managed to make use of it (on ArchLinux) as follows:
```
v4l2ucp # tweak camera settings
export LD_PRELOAD=/usr/lib/libv4l/v4l2convert.so
zbarcam --verbose=5 --raw # could detect and recognize my testing QR-Code
```



```
~$ dmesg
[   44.200213] Linux video capture interface: v2.00
[   47.056250] uvcvideo: Found UVC 1.00 device Built-in iSight (05ac:8502)
[   47.152378] input: Built-in iSight as /devices/pci0000:00/0000:00:0b.0/usb1/1-1/1-1:1.0/input/input7
[   47.160091] uvcvideo: Found UVC 1.00 device Classic Silver (06f8:300c)
[   47.228787] input: Classic Silver as /devices/pci0000:00/0000:00:0b.0/usb1/1-2/1-2:1.0/input/input8
[   47.228787] usbcore: registered new interface driver uvcvideo

~$ lsusb
Bus 001 Device 003: ID 06f8:300c Guillemot Corp. 
Bus 001 Device 002: ID 05ac:8502 Apple, Inc. Built-in iSight

~$ lsmod
uvcvideo               80885  0 
videobuf2_vmalloc      13216  1 uvcvideo
videobuf2_memops       13362  1 videobuf2_vmalloc
videobuf2_core         40664  1 uvcvideo
videodev              134688  2 uvcvideo,videobuf2_core
video                  19476  0 

~$ ls /dev /dev/v4l
crw-rw----+ 1 root video 81, 0 Aug 14 17:49 /dev/video0
crw-rw----+ 1 root video 81, 1 Aug 14 17:49 /dev/video1

/dev/v4l/by-id:
lrwxrwxrwx 1 root root 12 Aug 14 17:49 usb-Apple_Inc._Built-in_iSight_D06230E402E6E759__03.01_-video-index0 -> ../../video0
lrwxrwxrwx 1 root root 12 Aug 14 17:49 usb-Guillemot_Corporation_Classic_Silver-video-index0 -> ../../video1

/dev/v4l/by-path:
lrwxrwxrwx 1 root root 12 Aug 14 17:49 pci-0000:00:0b.0-usb-0:1:1.0-video-index0 -> ../../video0
lrwxrwxrwx 1 root root 12 Aug 14 17:49 pci-0000:00:0b.0-usb-0:2:1.0-video-index0 -> ../../video1
```

 * TODO: Raspberry Pi NOIR Camera Module / Raspberry Pi B
   * The Raspberry Pi Camera Module & V4L2 Drivers: http://www.ics.com/blog/raspberry-pi-camera-module
   * User Space V4L Driver (UV4L) on Raspbian: 
http://www.linux-projects.org/modules/sections/index.php?op=viewarticle&artid=14
   * Pi NoIR: https://www.raspberrypi.org/blog/whats-that-blue-thing-doing-here/
   * Using Zbarcam & scrot here is how to take a screenshot into a file named after the code detected by `zbar`:
```
zbarcam --raw --prescale=640x480 --nodisplay | xargs -n 1 -L 1 --no-run-if-empty -I '{}' scrot -cd 5 'SCROT_{}.png'
```
## Connection with Web Applications:
 * Web Application uses `WebSockets` (e.g. acts as a network client): http://www.mathematik.uni-kl.de/~motsak/files/web-test.html
 * QR-code provider server can be created with the use of `websockify` as follows:
   * with OpenBSD netcat: `websockify --wrap-mode=respawn 1234 -- bash -c 'zbarcam -q --raw --prescale=640x480 --nodisplay | netcat -q -1 -k -l 1234'`
   * NOTE: GNU netcat can also be used as follows: `| netcat -l -p 1234'`
   * NOTE: `zbarcam` may require the following prefix: `LD_PRELOAD=/usr/lib/libv4l/v4l2convert.so` (which may also depend on your system)
  


# Problems:
 * my cameras seem to work with problems under VB (&GA): 
only a few upper camera scan-lines appear when streaming video to display (mostly blank video is displayed). 
Anybody managed to make use of webcam under VB?
What to try: 

 1. attach webcam 
 1. setup filter for VB 
 1. install `guvcview` (or maybe `v4l-utils` / `v4l2ucp` / `qv4l2`)
 1. install zbar (i.e. `zbar-tools` under Ubuntu)
 1. reboot VM 
 1. check that webcam was recognized by V4L (as above)
 1. check what `guvcview`/`v4l2ucp`/`qv4l2`/`vlc` streams & displays (my problem: distorted & incomplete)
 1. `zbarcam` should also stream video & be able to scan most of codes (including QR Code) in runtime

It seems that VB USB still does not work (see https://www.virtualbox.org/ticket/242 https://www.virtualbox.org/ticket/13728):
```
Webcams will always have limited support as USB devices because when using the isochronous protocol, there are very strict timing constraints which can't be fulfilled in virtualized environments.
```
**But** recent VB (>= 4.3.30) running on a recent OS (e.g. OSX >= 10.7) can currently recognise _some_ webcams under `Devices/WebCameras` and properly work with them!

 * Raspberry Pi would freeze upon activating a camera module: RPi seems to need much more power when camera module is used - i switched from powering via a standard USB port to RPi native power adapter with 5V & 1.2A... and it works!

 * My experiments indicate that the environment / light conditions are important for reliable images delivery  of enough quality for QR-Code recognition. 
   * Lens with (auto)-focus? f/number? (RPi NoIR has to be extended: http://www.truetex.com/raspberrypi)
   * Lighting conditions? Sensor sensitivity & Lens thoughtput is to be considered. RPi NoIR may require IR Illumination at ~880 nm
   * waving tickets in front of a webcam will probably work unreliably... we may need some physical setup with fixed lighting & focus distance (e.g. some vertical dia-film-like shaft/box for tickets?)

 * NIR / low light environment:
   * Basics of IR Photography: http://www.ir-photo.net/ir_imaging.html
   * Near IR setup: http://wiki.nuigroup.com/Cameras
   * About IR filter in cameras: https://www.raspberrypi.org/blog/whats-that-blue-thing-doing-here/
   * About IR: http://infragram.org/