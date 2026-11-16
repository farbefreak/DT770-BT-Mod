This modification adds Bluetooth, USB-C charging and Audio support to DT-770 Pro Headsets from Beyerdynamic.
======


A DIY hardware modification for Beyerdynamic headphones.

The assembly guide can be found in the documentation folder. (Including many pictures!)


![alt text](https://github.com/farbefreak/DT770-BT-Mod/blob/main/Documentation/images/HSfull.jpg "Headset full")


This project provides everything needed to build the modification yourself, including the PCB design, firmware configuration files, 3D-printable parts and a complete assembly guide.
The project is designed to be relatively easy to build. No specialized equipment is required, but basic soldering and mechanical skills are necessary.


![alt text](https://github.com/farbefreak/DT770-BT-Mod/blob/main/Documentation/images/HSside.jpg "Headset full")


This modification turns the DT-770 Pro into a fully featured Bluetooth headset, built around the BTM308 module (Qualcomm QCC3008). It supports SBC, AAC, aptX and aptX Low Latency, includes a microphone back channel, AVRCP controls. (Play/Pause/Vol+/Vol-/Fwrd/Back)

It works with two devices at the same time (multipoint). 
On power-up it reconnects to the two most recently used devices, and a second device can join at any time. If one device pauses and the other starts playing, the switch takes less than a second. Calls and microphone use (Windows, WhatsApp, Siri) always take priority over music.

A log Volume curve is used (−56 dB to 0 dB) making low as well as high volume listing enjoyable. 
After a pause the audio connection stays open for 30 seconds, so music resumes without delay. The battery level is reported in 1 % steps on iPhone, Android and Windows. The headphones switch off automatically after 15 minutes of silence with a connected device (5 minutes without a connection), but never during music, a call or USB. Prompts are either simple tones or spoken announcements, depending on the profile.

Connected to a PC via USB, the headphones act as a USB sound card and Bluetooth is switched off. When the PC goes to sleep or the cable is unplugged, Bluetooth comes back and reconnects. On a plain charger they only charge and Bluetooth stays on. 

A RGB LED shows the state: 
- connected (Green fading) 
- playing (Green fading fast) 
- waiting for pairing (Blue flashing)
- charging (red solid)
- full (Green solid)
- low battery (Red flashing)
- USB (Blue solid).

![alt text](https://github.com/farbefreak/DT770-BT-Mod/blob/main/Documentation/images/front.jpg "PCB")
![alt text](https://github.com/farbefreak/DT770-BT-Mod/blob/main/Documentation/images/back.jpg "PCB")


Have fun building!
If you need any assistance or have issue just send me an eMail [farbe.schwarz@gmx.de](mailto:farbe.schwarz@gmx.de) or leave a github issue.



## Why the full firmware is not included

The firmware is based on Qualcomm ADK The ADK source code is "Confidential and Proprietary" therefore i can't redistribute it, so neither the source code nor a finished firmware file can be published here.

## Minimal configuration

The repository includes a minimal configuration that works out of the box and provides almost all of the features above.
You only need this if you flash the Bluetooth modules yourself.

It sadly has some known issues:

- **No battery level.** The battery percentage is not shown on your phone or PC.
- **Delay after pause.** When you pause and resume, the music starts again after a 1s delay, because the audio connection is not kept open. (really annoying while skipping in videos)
- **Delay switching Multipoint.** Switching connected devices takes a while.
- **LED inconsistency** LED state display sometimes buggy because original firmware does not reset timers right.

## Limitations 
###### Regardless of firmware
Some limits come from the chip (QCC3008), the BTM308 module and the build itself, so no firmware change can fix them. Keep them in mind before building a set.

- **Microphone only in hands-free mode.** The mic works only over the Bluetooth hands-free profile (HFP), i.e. for calls and voice chat. While it is active, the headphones play at call quality: mono, 16 kHz (mSBC) or 8 kHz (CVSD). Music quality returns when the call ends.
- **No microphone over USB.** Over USB the headset is stereo headphones without a mic. A USB mic would only work in a mono 8/16 kHz voice mode; mic plus stereo playback at the same time is not possible on this chip.
- **USB or Bluetooth, not both.** While a PC has the headset connected over USB, Bluetooth is off. Hold Vol+ and Vol− for 2 s to switch back to Bluetooth while staying plugged in.
- **Two devices at a time.** Multipoint is limited to two connected devices.
- **Range.** The module's PCB antenna is small and sits inside the ear cup next to metal parts, so range is limited. A wire of about 60 mm soldered to the module's antenna feed and routed away from metal parts improves it noticeably.
- **Battery percentage is an estimate.** There is no fuel-gauge chip; the percentage is derived from the battery voltage and moves with load and temperature.
- **No updates over Bluetooth.** The flash is too small for an update over Bluetooth. Firmware and settings can only be written over the SPI debug header with a CSR USB-SPI programmer and the Windows tools from the Qualcomm ADK.

## Disclaimer

This project is an independent modification for Beyerdynamic headphones and is not affiliated with, endorsed by, or sponsored by Beyerdynamic
This project involves modification of electronic equipment. The author provides the hardware designs, firmware and documentation "AS IS", without warranty of any kind.
The author assumes no responsibility for damage to headphones, batteries, electronic components, personal property or persons resulting from the use, modification, manufacture or installation of this project.
Use and modification of the project is entirely at the your own risk.

## License

This project is available for personal and non-commercial use.
You are free to study, build and modify the project for your own personal use.
Commercial manufacture, sale or distribution of the project or derivatives is not permitted without explicit permission from the author.
