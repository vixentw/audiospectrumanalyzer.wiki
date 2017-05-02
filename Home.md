## About My Project
For my ETRO 296 project, I am putting together an audio analyzer that reads the highest values of seven different frequencies of an audio signal. Using those values I can display a different visual or animation to accompany the audio.

My project is meant for stationary entertainment purposes as a visual accompaniment to any audio system. For example, at home listening to music from an iPhone to a pair of speakers.


## MSGEQ7
The MSGEQ7 is a seven band graphic equalizer. It divides an audio signal into seven bands, 63Hz, 160Hz, 400Hz, 1kHz, 2.5kHz, 6.25kHz and 16kHz. The highest DC value of each band is multiplexed to the output of the chip. Its on chip clock oscillator frequency that tracks the center frequency of each band is set through an off chip capacitor and resistor.

The peak DC value is scanned by using the reset and strobe, pins 7 and 4 respectively. Reset resets the multiplexor and reset low enables the strobe pin. For each strobe, a band is scanned, 63Hz through 16kHz then it resets and starts over from 63Hz. By using an example code from a guide from the website “tronixstuff”, I was able to get the MSGEQ7 running and see values from an audio signal through the serial of an arduino.
### LINK TO MSGEQ7 CODE AND GUIDE: http://tronixstuff.com/2013/01/31/tutorial-arduino-and-the-msgeq7-spectrum-analyzer/

## Individually Addressable RGB LED Strips
I will be using individually addressable RGB LED strips to show the DC value output of the MSGEQ7 visually. The more LEDs in the strip that light up, the higher the DC value. I have full control on how I want the LEDs to react. So that means I can have different animations and colors. I am limited only to my knowledge and understanding. 

## WS2812B
In each of the individual LED on the strip is a small chip called the WS2812B. It takes in a stream of data in a single input. It controls what the color of the pixel that you want. The first LED takes in the first 24 bits from the data stream, 8 bits for each color. After latching onto the first 24 bits, it reshapes the wave and amplifies the stream of data for the next LED containing another WS2812B chip. It does this until it reaches the last LED. Using Adafruit's NeoPixel library and looking at its examples, made it easier to understand and program the LED strips. 
### LINK TO ADAFRUIT NEOPIXEL LIBRARY: https://github.com/adafruit/Adafruit_NeoPixel

## Arduino
The Arduino ties everything together. With the Arduino I am able to program different types of animations. Animations such as out putting the DC value of each frequency onto each band. The higher the DC value, the more LEDs will light up. In the end I used 30 LEDs for each band. At first there were lots of noise and the LEDs were moving up and down too quick especially if they were around the same value. So by averaging the DC values, essentially filtering it, I was able to get more constant values so the LEDs won’t look like it’s flickering when the frequency is maintained at a certain point.

After filtering the DC values, there was still noise. To get rid of the noise all I did was see how much LEDs were lit up without any audio. Add that amount of LEDs to the total LEDs of the strip in the code. So let’s say there was 3 LEDs of noise level, now instead of using 30 LEDs in the code, there are now 33 LEDs. Then I shift the 33 LEDs down 3. So there would be a negative 3 amount of LEDs plus the other 30. And since the negative 3 is already filled with noise, the audio will start from the zero point.

For one of my animations I had a top LED that would rise at the same speed as the rest of the LEDs, but fall at a slower rate. With that animation I was also able to change and mix the colors using potentiometers, one for each color. For my second animation I had the LEDs pulse from the center of each LED strip. Essentially like the first animation but LEDs rise and fall from a center point instead of just rising from the bottom. 
