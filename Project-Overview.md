## Overview
As part of the final project requirement, we are designing a camera-based motion detection system. On the server board, the video will be captured by a USB camera and streamed to the computing board using the GStreamer package over a socket connection. The computing board will then run the motion detection algorithm on the received video stream. When any motion is detected, using the MQTT protocol, the LED interfaced with the client board will be turned on.

## Target Build System
We plan to use Yocto as our target build system.

## Hardware Platform
We plan to use Raspberry Pi 3b+ as our Hardware Platform for this project. We plan to utilize 3 Raspberry Pi 3b+ boards borrowed from the University for the completion of the same.
[Raspberry Pi 3b+](https://static.raspberrypi.org/files/product-briefs/Raspberry-Pi-Model-Bplus-Product-Brief.pdf)

## Open Source Projects Used
[Gsteamer](https://gitlab.freedesktop.org/gstreamer/gstreamer)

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


## Source Code Organization
TBD: Modify the content below:

Buildroot or Yocto Repository will be hosted at [TBD]

ApplicationX code will be hosted in a repository at [TBD]

We request X additional repositories for applications Y and Z.

## Group Overview

### Team project members:
Khyati Satta (Email : khsa3466@colorado.edu)
Maanas Makam Dileep Kumar (Email : mama9908@colorado.edu)
Nihal Thirunakarasu (Email : nith7308@colorado.edu)

## Schedule Page
TBD: Include a link to the shared schedule wiki page below.
