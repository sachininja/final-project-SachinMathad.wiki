# Overview

This project involves developing an Embedded Linux Audio playback device, controlled over BLE. The command sequence involves a client-server BLE design where the instructions are written from the GATT client to the server. An application on the server device parses these instructions and plays an appropriate wave file via a speaker interfaced over an I2S interface.

# Contribution

- Developed the BLE GATT server device on build root to receive data from a GATT client, parse this data for an OpCode, and write the OpCode into a file that the I2S module reads. The OpCodes include Play, Stop, Next, and Previous song.  
- Included the packages required to build Bluetooth support on the deployable Buildroot image. Verified the working using the bluetoothctl utility of the Bluez stack, v 5.63
- Developed a Python script using the subprocess library to automate the connection process, and create a custom service and characteristic which receives data from the client. This data is parsed for the OpCode, which is then written into a file. 
- This file is accessed by two separate processes, the GATT server, and the I2S module. So the Python script also implements a File Mutex for locking the file while writing. 
- Also included an S97bluetooth adapter script in the RootFS overlay for the buildroot image to attach the Bluetooth chip on the RPi 3B+ over the HCI interface. 
- Built the buildroot image including all the packages required to run Bluetooth on the image, as well as the Python script automating this process. 

# Video Outline

- https://drive.google.com/file/d/1DWM0gndtpA67bt8wTYBV8udm_NhILpOO/view?usp=sharing

This Video outlines:
- Connecting to the Buildroot image running the GATT server script, and sending data to play, stop and change the song that's currently playing. 

# Challenges

The challenges I faced with this project were:
- Building an image on buildroot to include all the Bluetooth packages for the GATT server and GATT client. 
- Finding documentation used in the Bluez Repo to develop custom code. 

# Lessons Learned

- Learned to use D-Bus APIs to advertise and connect, both as a GATT server and client. 
- Python scripting to automate bluetoothctl. 
- Buildroot config for BLE. 
