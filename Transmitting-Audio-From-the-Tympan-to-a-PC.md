The Tympan has the capability to work as a USB audio interface. Using the Teensy library, input and output objects can be used in the audio processing pipeline which can enable a PC to stream audio in and out of the system, while also simultaneously performing the other audio processing functionalities.

The Tympan library is yet to provide a wrapper class for this, so Teensy library objects have to be used, which can impose a few restrictions :
- The sampling rate of the audio to be transmitted should be 44117 Hz
- The audio block size should be 128
If these parameters aren't adhered to, it's likely that the output received in the PC will have distinctive clicks in it. These limitations (and odd behaviors) come with the Teensy audio library.
Another point to note is that since the F_32 wrapper for USB output isn't available yet, transmission can be done only in INT16 datatype. The audio data can be converted from FLOAT32 to INT16 using the AudioConvert_F32toI16 object. (Refer to the code in the footer)
The easiest way to test USB output is through Audacity. Here are the steps to be followed :
- On the Arduino IDE, make sure that the USB type (under the Tools menu) is selected to Serial + MIDI + Audio (you
primarily need only the Audio option, however, having the Serial option as well allows you to print/receive data on the serial monitor as well).
- Upload the code containing the USB output block to the Tympan.
- On Audacity, select Teensy MIDI/Audio: USB Audio as the recording source (the microphone in the toolbar)
- Also, change the sampling rate to 44100 Hz (bottom left corner of the window)
- You can now start recording audio using the Tympan as a USB soundcard!
The image below is the spectrogram plotted for the recorded audio on Audacity for real-time lowpass filtering with changeable
cutoffs. As you can see, the cutoff frequency has been swept from ~1000 Hz to ~8000 Hz and back to ~1000 Hz.
![image](uploads/0e148e88eaa6620b8ce6dbdfdf382ad2/image.png)

### Changing the Sampling Rate
For the I2S objects, the Tympan already provides for a convenient abstraction to tweak the audio block size and sampling rate via the audio_settings object. However, the same can't be done for USB transmission, as currently, only the Teensy object for the same can be used.
While the audio block size can't be changed (128), it's possible to change the sampling rate by making a few modifications to the Teensy library files. The limitation, however, is that these modifications only allow for a hardcoded sampling rate. Refer to this forum post [https://forum.pjrc.com/threads/42092-Audio-Sample-Rate-how-to-change-from-44100-Hz-(44117-65-Hz)-to-48000] for a deeper insight into this topic. The files mentioned below can be found in the /Documents/arduino-1.8.13/hardware/teensy/avr/cores/teensy3 directory (Linux)
1. In usb_audio.cpp: Change the value of *target*
in the usb_audio_transmit_callback() function. The default code sends 45 samples once every 10 frames, but usually
sending 44 samples. Done 1000 times per second, the net result turns out to be close to 44117 samples/sec. So, for a
sampling rate of 24000 Hz, *target* must be set as 24 (24 samples, 1000 times per second). Similarly, change this value
as per your sampling frequency requirements. So, you can comment out the piece of code shown below in the
usb_audio_transmit_callback() function, and replace it with your custom value.
```
if (++count < 9) {
 // TODO: dynamic adjust to match USB rate
    target = 44;
} else {
    count = 0;
    target = 45;
}
```
2. In usb_desc.h: Change the AUDIO_TX_SIZE macro to target*4
3. In usb_desc.c: Change the “44117” in this code to your sampling rate.
```
LSB(44117), MSB(44117), 0, // tSamFreq
```
4. In usb_dev.c: Change the “44117” in the below code to your sampling rate.
```
case 0x81A2: // GET_CUR (wValue=0, wIndex=interface, wLength=len)
if (setup.wLength >= 3) {
   reply_buffer[0] = 44117 & 255;
   reply_buffer[1] = 44117 >> 8;
   reply_buffer[2] = 0;
   datalen = 3;
   data = reply_buffer;
} else {
   endpoint0_stall();
   return;
}
break;
```

