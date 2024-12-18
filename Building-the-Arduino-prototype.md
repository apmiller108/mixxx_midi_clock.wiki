![mixxx-midi-clock_0](https://github.com/user-attachments/assets/ea2e3c7b-adbc-4019-9bb0-fe0569306ea9)

These are the instructions for building a Mixxx MIDI Clock Arduino prototype. 
**Building this does not require any specialized knowledge of electronics**. There is no soldering involved. Components are placed onto a breadboard and wired using jumper cables. Headers on the Arduino board make it possible to connect wires without soldering. It might be helpful to watch a quick [introduction to breadboards](https://youtu.be/mE33WpRWrXs?si=rtnEu-G61RgG2xpU) before starting.

For the wiring in the pictures below, I'm trying to be consistent with my color coordinating, but I didn't have that many jumper wires. Generally, the colors are:
1. Red for 5 volt +
2. Black and Green for ground
3. Blue, Yellow, Orange and White for connections to the Arduino's digital pins.

# Components
![mixxx-midi-clock_1-components](https://github.com/user-attachments/assets/86524d32-d9a4-4896-8348-972e1a87f551)

These components are easy to find on the web, but I've included links to the ones that I used for this project.

1. An [Arduino Leonardo (with headers)](https://store-usa.arduino.cc/products/arduino-leonardo-with-headers)
2. A [breadboard](https://www.amazon.com/dp/B08115P2T4)
3. A [5 pin DIN socket](https://www.amazon.com/dp/B07NY6Z2N7)
4. A [rotary encoder](https://www.amazon.com/dp/B07T3672VK) with a built-in push button.
5. A [128x64 pixels OLED screen](https://www.amazon.com/gp/product/B0D2RMQQHR) (IC2 interface)
6. A bunch of [jumper wires](https://www.amazon.com/dp/B01ERP6WL4) of varying colors and lengths.
7. 3 [10k Ohm resistors](https://www.amazon.com/dp/B01ERP6WL4)
8. 5 [220 Ohm resistors](https://www.amazon.com/dp/B01ERP6WL4)
9. 2 [buttons](https://www.amazon.com/dp/B01ERP6WL4)
10. 4 [LEDs](https://www.amazon.com/dp/B01ERP6WL4) of any color
11. A [3 prong switch](https://www.sparkfun.com/products/102)

# Build Steps

It's worth becoming familiar with the Leonardo's [pinout](https://docs.arduino.cc/hardware/leonardo/) before proceeding.

## Place components onto the breadboard. 
![mixxx-midi-clock_2](https://github.com/user-attachments/assets/b034081a-6ec1-4fe0-8c6b-2713c40c12a0)

You can put them anywhere you want. They can be moved later. For the LEDs, I chose green to represent beat 1 and blue for the remaining 3. The important thing is that no component's pins share a column with another component. If this is your first time using a breadboard, there are many primers online. Spending a few minutes learning about breadboard first is worth it.

## Connect the power rails
![mixxx-midi-clock_3](https://github.com/user-attachments/assets/b97caa9a-1b6b-4860-8398-a5c63f39d088)

1. Connect the 5 volt power pin on the Arduino to the positive rail on the breadboard (red wire).
2. Connect the ground (`GND`) on the Arduino to the negative rail (black wire).

## Connect the 5 pin DIN socket
![mixxx-midi-clock_4](https://github.com/user-attachments/assets/6270097f-5b8a-4563-b836-28ec1ccc61c8)

This is the MIDI output jack.

1. Connect the socket's center pin (pin 2) to the ground rail (black wire)
2. Connect the pin to the immediate right of the center pin on the socket (pin 5) to digital pin 1 (tx) (blue wire)
3. Connect the pin to the immediate left of the center pin (pin 4) on the socket to the positive power rail. Place a 220 Ohm resistor on this connection (red wire)

See also https://learn.sparkfun.com/tutorials/midi-tutorial/hardware--electronic-implementation

## Connect the rotary encoder
![mixxx-midi-clock_5](https://github.com/user-attachments/assets/b8dd5b79-c004-40c2-8309-ed9f006dce92)

This component is used to temporarily speed up or slow down the clock in order to make small corrections to the beat alignment as needed (like a jog wheel on a deck). Generally, once the beat it matched the first time, there isn't a need to touch it again.

This component has 5 pins to connect: 

1. Connect the GND pin on the encoder to the breadboard's negative rail (black wire).
2. Connect the 5V supply pin on the encoder to the breadboard's positive rail (red wire).
3. Connect the SW (push button switch) pin on the encoder to digital pin 5 on the Leonardo (blue wire).
4. Connect the DT pin on the encoder to digital pin 9 on the Leonardo (blue wire).
5. Connect the CLK pin on the encoder to digital pin 8 on the Leonardo (white wire).

## Connect the stop button

![mixxx-midi-clock_6](https://github.com/user-attachments/assets/f90c967f-5f2e-4af0-8a83-f5e56365e8cf)

A button typically has two pins. The buttons in this prototype look like they have four pins. In actuality, the pins on the top and bottom left are connected; and the pins on the top and bottom right are connected. They are designed this way in order to fit nicely over the breadboard's center channel.

1. Connect one button pin to digital pin 4 (blue wire)
2. Connect the other button pin to the breadboard's positive rail (red sire)
3. Connect column that goes to pin 4 to a 10k ohm resistor. Connect the other end of the resistor to the breadboard's negative rail (green wire). This configuration is called a [pull down resistor](https://docs.arduino.cc/built-in-examples/digital/Button/).

## Connect the play/pause button
![mixxx-midi-clock_7](https://github.com/user-attachments/assets/be9306e4-0c08-4d3c-8120-3aeda7e5acac)

1. Connect one button pin to digital pin 7 (blue wire).
2. Connect the other button pin to the breadboard's positive rail (red wire).
3. Connect column that goes to pin 7 to a 10k ohm resistor. Connect the other end of the resistor to the breadboard's negative rail (green wire). This configuration is called a [pull down resistor](https://docs.arduino.cc/built-in-examples/digital/Button/).

## Connect the clock mode switch
![mixxx-midi-clock_8](https://github.com/user-attachments/assets/9044a11d-3214-47fd-8da6-c09c8db32516)

1. Connect the center pin on the switch to digital pin 6 on the Leonardo (blue wire).
2. Connect one side to the negative rail (green wire).
3. Connect the other side to the positive rail (red wire).

## Connect the OLED screen
![mixxx-midi-clock_9](https://github.com/user-attachments/assets/91be52b6-679b-4d18-9529-3a1eac7263e7)

1. Connect the GND pin on the OLED module to the negative rail (black wire).
2. Connect the VCC pin on the OLED module to the positive rail (red wire).
3. Connect the SCL pin to the OLED module to the SCL pin on the Leonardo (blue wire).
4. Connect the SDA pin on the OLED module to the SDA pin on the Leonardo (white wire).

Note that the Leonardo's SCL and SDA pins are the same as digital pins 2 and 3. They are broken out as SCL and SDA pins for convenience I guess; but this means that in this project, pins 2 and 3 appear unused even though they are in fact used via the SCL and SDA pins.

## Connect each of the LEDs
![mixxx-midi-clock_10](https://github.com/user-attachments/assets/64c4754c-6c6a-479f-9dcc-5403ce318866)
![mixxx-midi-clock_11](https://github.com/user-attachments/assets/1fbb8d3d-403e-4913-af4e-9fc1fb13b6d0)

You can choose any color LEDs for this project. What I have chosen is the following:

1. Beat one LED (green pictured)
2. Beat two LED
3. Beat three LED
4. Beat four LED

LEDs have a short leg. This is the cathode leg and it connects to the negative rail on the breadboard. The longer leg connects to the digital pins on the Leonardo via a 220 Ohm resistor: 

- Beat one LED connects to digital pin 13
- Beat two LED connects to digital pin 12
- Beat three LED connects to digital pin 11
- Beat four LED connects to digital pin 10

## Done
![mixxx-midi-clock_12](https://github.com/user-attachments/assets/b225ce9d-617b-45b1-8f70-8000480ae189)

Double check everything. Connect it to your computer's USB port and upload the code via the Arudino IDE and have fun!

Note that this build is prototype, but it will work just fine. If you like it, consider building a more permanent version with soldered components and a custom enclosure.
