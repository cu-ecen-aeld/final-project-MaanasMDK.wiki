## Overview
As part of the final project requirement, we are designing a camera-based motion detection system. On the server board, the video will be captured by a USB camera and streamed to the computing board using the GStreamer package over a socket connection. The computing board will then run the motion detection algorithm on the received video stream. When any motion is detected, using the MQTT protocol, the LED interfaced with the client board will be turned on. 

### Project Goals
1. Creating a distributable image using Yocto for hardware target.
2. Capturing video frames from the camera.
3. Using Gstreamer for video transmission.
4. Implementing motion detection algorithm using OpenCV.
5. Establishing a communication channel using MQTT.
6. Developing a GPIO driver for LED. 

### Goals and motivation
1. Learn about Gstreamer.
2. Learn about MQTT.
3. Understanding Yocto builds for hardware targets.
4. Learning how to integrate higher-level applications like image processing into hardware builds.

### Block diagram
![Blank diagram (4)](https://user-images.githubusercontent.com/89844896/230750059-4ae10372-7a54-469c-acc1-13707f97e7fa.png)

## Target Build System
We plan to use Yocto as our target build system.

## Hardware Platform
We plan to use Raspberry Pi 3b+ as our Hardware Platform for this project. We plan to utilize 3 Raspberry Pi 3b+ boards borrowed from the University for the completion of the same.
[Raspberry Pi 3b+](https://static.raspberrypi.org/files/product-briefs/Raspberry-Pi-Model-Bplus-Product-Brief.pdf)

## Open Source Projects Used
[Gsteamer](https://gitlab.freedesktop.org/gstreamer/gstreamer)

[OpenCV](https://opencv.org/)

[MQTT](https://mqtt.org/)

## Previously Discussed Content
1. Custom Linux image build using Yocto.
2. Socket Programming
3. Linux Device Driver

## New Content
1. Building custom Linux images for Raspberry Pi.
2. Gstreamer
3. Interfacing LED using GPIO.
4. Interfacing Camera module.

## Shared Material

[GStreamer](https://github.com/cu-ecen-aeld/final-project-ajsanthosh14/wiki/Project-Overview)

## Source Code Organization

Yocto Repository will be hosted at [MMDK](Link)

Application code will be hosted in a repository at [NT](Link)

Kernel modules will be hosted at [Khyati Satta](https://github.com/KhyatiSatta/final-project-KhyatiSatta)

## Group Overview

### Team project members:
Khyati Satta (Email : khsa3466@colorado.edu) 

* Camera interfacing
* Gstreamer setup

Maanas Makam Dileep Kumar (Email : mama9908@colorado.edu)

* Yocto setup on Raspberry Pi
* GPIO Driver development

Nihal Thirunakarasu (Email : nith7308@colorado.edu)

* OpenCV setup and application code
* MQTT setup and application code

## Schedule Page

[Project Schedule can be found here](https://github.com/users/KhyatiSatta/projects/5)
