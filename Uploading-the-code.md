This project is compiled using the arduino-cli with a [profile](https://blog.arduino.cc/2022/06/06/arduino-cli-0-23-makes-your-projects-future-proof-with-build-profiles/) that ensures the same dependency versions are used. It might be possible to use the Arduino IDE to upload the code; however, dependency versions might not be the same and could introduce breaking changes. Instead, I'm providing instructions to download a precompiled release and uploading it with avrdude. This method does require using the command line.

# Download the `hex` file from the releases
Find the latest [release](https://github.com/apmiller108/mixxx_midi_clock/releases). Under "Assets", find and download the `mixxx_midi_clock.ino.hex` file. This is what will be uploaded to the Arduino.

# Install avrdude
Follow the [instructions](https://github.com/avrdudes/avrdude?tab=readme-ov-file#documentation) for your system

# Find the port for the Arduino
Connect the Arduino with USB to your computer. Find which port it is using. 
1. Windows: you can find this in device manager. Find the Arduino Leonardo and make note of the `COM` port.
2. Linux: run `sudo dmesg -W | grep tty` and connect the Arduino to your computer. You should see something like `ttyACM0` show up. So, the port is `/dev/ttyACM0`.
3. Mac: WIP/Help Wanted.

# Upload the code
1. Open a shell prompt and navigate to the directory where the hex file was downloaded. 
2. Press the reset button on the Arudino. This will put it into bootloader mode for a few seconds.
3. While the Arudino is in bootloader mode, run the following command. Substitute the word `PORT` with the port found in the previous step.

```sh
avrdude -c avr109 -P PORT -b 57600 -p atmega32u4 -D -U flash:w:mixxx_midi_clock.ino.hex:i
```

It should look something like this:

![avrdude_2024-12-28_13-13](https://github.com/user-attachments/assets/d2dde5c1-4900-4037-b2ac-08de9161a1cd)


