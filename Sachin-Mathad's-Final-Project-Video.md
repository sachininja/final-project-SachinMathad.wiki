## Overview
This project involves developing an Embedded Linux Audio playback device that is controlled over BLE. The command sequence involves a client-server BLE design where the instructions are written from the GATT client to the server. An application on the server device parses these instructions and plays an appropriate wave file via a speaker interfaced over an I2S interface.

## Contribution

 - Setup initial Buildroot image for Raspberry Pi 3b.
 - Integrated I2S support for buildroot image by adding I2S packages.
 - Modified the boot config.txt to have i2s overlay. 
 - Built the Bluetooth client UI to with buttons for start, previous, stop, next.
 -  Set up the bluetoothctl to act as the client and connect to the server MAC address.
 - Set up the Raspbian OS based Bluetooth client to list, select attributes and send values based upon user selection. 
 - Integrated bluetooth connect script, UI script and invoked subprocess to send data upon button press.
 - Documented buildroot client setup on bluetoothctl. 

## Video Outline
- https://drive.google.com/file/d/1CZgNDiYbxiILfsJnrWuSLGWaUJwW3EHH/view?usp=share_link
- The music was recorded over a zoom call and is not clear due to zoom optimizing out music. But you can hear it play if you play after the play and next button is hit, a couple of seconds later when the audio stops being optimized out. 
## Challenges 

 - Integrating I2S support on buildroot with minimal community support was challenging. 
 - Obtaining the D-Bus handler for bluetooth client and using it to send values to attributes. 
 - Designing and integrating connection, UI and sending data into a single script and subsequent sub processing.

## Lessons Learned 

 - Learnt Bluetooth architecture, client and server setup on Linux.
 - Learnt D-Bus APIs and their significance in inter device communication.  

  
