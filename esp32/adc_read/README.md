ESP32-S3 ADC read, simulated in Wokwi: a potentiometer (SIG to GPIO 4, VCC to 3V3, GND to GND) is read with analogRead() and printed over Serial at 115200 baud every 200 ms.
Readings: 0 at the left end, 2050 in the middle, 4095 at the right end, matching the 12-bit range (0 to 4095). Not yet tested on real hardware.
