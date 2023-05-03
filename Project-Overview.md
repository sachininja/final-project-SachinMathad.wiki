# Overview
This project is to develop an Embedded linux Audio playback device that is controlled over BLE. The command sequence involves a client-server BLE design where the instructions are written from the GATT client to the server. An application on the server device parses these instructions and plays an appropriate wave file via a speaker interfaced over an I2S interface. The client and server devices are both Raspberry Pi 3B+. The client RPi has a UI to decide the instructions sent to the serve Raspberry Pi. Client is run on out-of-the-box Raspbian image. The Server RPi runs a deployable Embedded Linux image carefully curated to work as a Bluetooth-based audio playback device, built using Buildroot. 

## Block Diagram
![Block Diagram](https://user-images.githubusercontent.com/89759809/230816935-fb01f33f-a79f-462b-bd63-6b77824d9277.png)

## Software Architecture Diagram
![Arch Diagram](https://user-images.githubusercontent.com/89759809/230816967-8d9b8a2c-ddef-4fd1-8377-3d13e3120beb.png)

# Target Build System
In order to build the deployable Raspbian image, we intend to use Buildroot. 

# Hardware Platform
The hardware platform(s) we intend to use is the Raspberry Pi 3B+, for both Client and Server devices. In order to support with our chosen build platform, we intend to deploy Bluez V 5.63 and develop our custom application based on the bluetoothctl utility.   

We would ideally require 3 boards for development - One for I2S driver development and two for the Bluetooth Client-Server design. We currently have access to all three, but will re-evaluate our requirement with the beginning of the development process. 

# Open Source Projects Used
Here is a list of projects we are attempting to refer to, with the possibility of additions and deletions with time:
1. https://tewarid.github.io/2014/10/24/customize-buildroot-to-build-bluez-tools.html
2. https://tewarid.github.io/2014/10/29/bluetooth-on-raspberry-pi-with-buildroot.html
3.https://youtu.be/MxKzwvF_eBA
4. https://www.linuxfromscratch.org/blfs/view/svn/general/bluez.html
5. https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki/Enabling-Built-in-Bluetooth-Module-and-a-GATT-server-application-on-Raspberry-Pi-3-B-Plus
6. https://github.com/cu-ecen-aeld/final-project-Amey2904dash/wiki/Project-Overview
7. https://bytesnbits.co.uk/raspberry-pi-i2s-sound-output

# Previously Discussed Content
As of now, we do not intend to use any of the assignment content directly, with the possibility of referring to certain sections (Eg: Multi-threading, locking, IPC, Buildroot etc.). This page will be updated to reflect this as development progressions, and the sources will be credited in the code stack as well. 
EDIT: Previously discussed content referenced - Buildroot, Locking mechanisms, File Writing and Reading. 

# New Content
1. Bluez stack for Client-server communication model, and the Bluetooth driver provided by Bluez. 
2. I2S module for the Audio Codec connecting to the speaker. 
3. UI development. 
4. Deploying a Raspbian image using Buildroot. 

# Shared Material
The I2S portion of the project will be an extension of a Bare-metal implementation of the same on an STM32F4 device, which is Daanish Shariff's work for the Embedded System Design course. This project uses components (The Audio Codec and Speaker) purchased for the final project of the aforementioned course. 
In addition, the Bluetooth section will draw references from multiple sources including https://github.com/cu-ecen-aeld/final-project-Amey2904dash/wiki/Project-Overview and https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki/Enabling-Built-in-Bluetooth-Module-and-a-GATT-server-application-on-Raspberry-Pi-3-B-Plus. The other sources are listed above. 

# Source Code Organization

Buildroot Repository will be hosted at https://github.com/cu-ecen-aeld/final-project-sachininja.

Application code for Bluetooth and instruction parsing will be hosted in a repository at https://github.com/cu-ecen-aeld/final-project-suja8742.

We request 1 additional repository for the I2S application and driver hosted at Daanish Shariff's repository, if necessary. https://github.com/cu-ecen-aeld/final-project-dash6424

# Group Overview

## Team project members:
1. Daanish Shariff - Embedded Firmware Engineer
- I2S Driver to interface the Audio Codec with the Speaker and the Raspberry Pi 3B+
- Circuit setup for Codec and Speaker modules. 
- Buildroot Image to include I2S packages. 
- Script to automate the I2S module. 

2. Sachin Mathad - Embedded Firmware Engineer
- UI development on Client-side Raspberry Pi.
- Building a deployable image using Buildroot on the server-side Raspberry Pi. 
- Application development for the file sent from GATT client to GATT server that specifies the instruction to be performed by the server. 

3. Sudarshan Jagannathan - Embedded Firmware Engineer
- Bluetooth Driver and Application development for the client-server style connection and communication. 
- Server-side file parsing to decode instructions to be performed by the Speaker.  
- Buildroot support for BLE and the Bluez stack. 
- Automating bluetooth adapter setup on RootFS. 


# Schedule Page
https://github.com/users/sachininja/projects/1/views/1?groupedBy%5BcolumnId%5D=39014094
# Student Video Demos
* https://github.com/sachininja/final-project-SachinMathad/wiki/Daanish-Shariff's-Final-Project-Video