## About My Project
For my ETRO 296 project, I am putting together an audio analyzer that reads the highest values of seven different frequencies of an audio signal. Using those values I can display a different visual or animation to accompany the audio.

My project is meant for stationary entertainment purposes as a visual accompaniment to any audio system. For example, at home listening to music from an iPhone to a pair of speakers.

## MSGEQ7
The MSGEQ7 is a seven band graphic equalizer. It divides an audio signal into seven bands, 63Hz, 160Hz, 400Hz, 1kHz, 2.5kHz, 6.25kHz and 16kHz. The highest DC value of each band is multiplexed to the output of the chip. Its on chip clock oscillator frequency that tracks the center frequency of each band is set through an off chip capacitor and resistor.

The peak DC value is scanned by using the reset and strobe pins. Reset resets the multiplexor and reset low enables the strobe pin. For each strobe, a band is scanned, 63Hz through 16kHz then it resets and starts over from 63Hz.

## Individually Addressable RGB LED Strips
I will be using individually addressable RGB LED strips to show the DC value output of the MSGEQ7 visually. The more LEDs in the strip that light up, the higher the DC value. I have full control on how I want the LEDs to react. So that means I can have different animations and colors. I am limited only to my knowledge and understanding. 

## WS2812B
In each of the individual LED on the strip is a small chip called the WS2812B. It takes in a stream of data in a single input. It controls what the color of the pixel that you want. The first LED takes in the first 24 bits from the data stream, 8 bits for each color. After latching onto the first 24 bits, it reshapes the wave and amplifies the next stream of data. It sends it to the next WS2812B chip in the next LED and repeats the process till it reaches the last LED. Using Adafruit's NeoPixel library and its examples, I was able to understand how the LEDs work.

## Arduino
The Arduino ties everything together. With the Arduino I am able to program different types of animations. Animations such as out putting the DC value of each frequency onto each band. The higher the DC value, the more LEDs will light up.

