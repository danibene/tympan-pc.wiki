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