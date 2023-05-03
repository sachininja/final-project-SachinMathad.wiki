Audio playback over Bluetooth Control

# Overview
This project involves developing an Embedded Linux Audio playback device that is controlled over BLE. The command sequence involves a client-server BLE design where the instructions are written from the GATT client to the server. An application on the server device parses these instructions and plays an appropriate wave file via a speaker interfaced over an I2S interface.

# Contribution
* Enabled I2S hardware interface in master mode on Raspbian OS and verified audio playback over Inter-IC Sound (I2S) configured GPIO pins.
* Developed a sequencer script to continuously read audio_test.txt file and control audio commands based on the values as mentioned below: \
1 - Play audio \
2 - Previous song \
3 - Next song
4 - Stop audio
* Added config.txt as an overlay to enable support for the I2S protocol on RPI Hardware, load the device tree overlays for the HiFiBerry DAC and to operate I2S in memory-mapped mode.
* Added root overlay startup script to modprobe necessary i2s modules such as snd_soc_pcm5102a, snd_soc_rpi_simple_soundcard & snd_soc_bcm2835_i2s. And also to run the sequencer script by default in background process.
* Integrated I2S packages and overlays to enable I2S on a buildroot image of RPI.
* Verified audio playback over speaker to be working seamlessly by just powering on the RPI and updating the audio_test.txt file which will be controlled/updated by the bluetooth server.
* Documented all the buildroot changes required for Audio Playback over RPI.

# Video Outline
[demo link](https://drive.google.com/drive/folders/1McEs8ZCQ3ja1iMESZ5HYuPyl-AmB--8b?usp=sharing)

# Challenges
My most difficult challenge when implementing this project were:
* Could not get the audio to play on buildroot image because audio soundcard wasn't detected. This was because some kernel modules were missing compared to the functional Raspbian OS image.
* The i2s sequencer script was functional by manually running on buildroot but seemed not to work when I auto-flash using root overlays. This was because of small bugs while scripting, for instance, replaced the wave file and audio_test.txt references from relative path to absolute path.

# Lessons Learned
The most important topics I learned from this project were:
* I2S interfacing with a hardware CODEC (max98357a).
* Purpose of root overlays. Especially adding required modules to get I2S running.
* ALSA driver utility on buildroot.

# References
https://github.com/cu-ecen-aeld/final-project-sachininja/tree/i2s-buildroot --> Buildroot commit. \
https://github.com/cu-ecen-aeld/final-project-dash6424 --> i2s package for buildroot. \
https://bytesnbits.co.uk/raspberry-pi-i2s-sound-output/ --> Details related to i2s, required packages and drivers.

# Extra Credit - I2S Sound Buildroot Configuration
Updated extra credit content with latest changes: [link](https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki/I2S-Sound-Buildroot-Configuration)
