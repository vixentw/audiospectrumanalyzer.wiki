The MSGEQ7 is a seven band graphic equalizer. It divides an audio signal into seven bands, 63Hz, 160Hz, 400Hz, 1kHz, 2.5kHz, 6.25kHz and 16kHz. The highest DC value of each band is multiplexed to the output of the chip. Its on chip clock oscillator frequency that tracks the center frequency of each band is set through an off chip capacitor and resistor.

The peak DC value is scanned by using the reset and strobe pins. Reset resets the multiplexor and reset low enables the strobe pin. For each strobe, a band is scanned, 63Hz through 16kHz and reset. 

