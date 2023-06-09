The first part of the project is to fully understand how radars work.

# Basic Radar

A radar works by transmitter a signal through the air, the signal is then incident on a object and partially reflects from the objects. The reflected signal then propagates back to the radar where the radar measures the signal. This is illustrated below,

![image](https://github.com/22569596/Skripsie/assets/88770560/4f8415d9-1190-4372-aa4e-803250e7aa71)

# Radar Equation

The radar equation forms as a basis for designing and understanding a radar. Rmax is the max distance a radar can detect a object, Pt is the transmit power of the radar, Ae is the reflectivity of the object, sigma is the effective area of the object (depends on the object size and material), lambda is the radars transmitted signals wavelength and Smin is the minimum detectable signal level.

![image](https://github.com/22569596/Skripsie/assets/88770560/c1286475-d9e1-43c0-a694-63112798144e)

# CW Doppler Radar

Doppler radars are usually operated in either X-band or K-band, k-band is more sensitive and X-band requires larger antennas. For my project I went with a 10,25 Ghz transmitter that lies inside the X-band range. An CW Doppler radar works by transmitting a signal at a constant frequency, the radar then mixes the transmit frequency as well as the received frequency together. The spectrum of the two mixed signals is illustrated in the second figure below. The spectrum is then passed through a lowpass filter and amplified before it is able to be sampled.

![image](https://github.com/22569596/Skripsie/assets/88770560/b6303c66-ffe6-4595-b5a5-34da461feb87)

The spectrum of the mixed signals, illustrated below, shows that the frequencies fd, fo, fo+fd and 2fo+fd are obtained. Fo is the transmitted frequency, 10.25 Ghz and fo is the doppler frequency which contains the speed of the object.

![image](https://github.com/22569596/Skripsie/assets/88770560/616cfeaf-3088-4913-a345-883db7b15920)

The speed of the vehicle can be obtained from the following equation where frequency is the doppler frequency fd,

![image](https://github.com/22569596/Skripsie/assets/88770560/62cc6fcf-6ff7-48d8-9f0c-3d82e04329d6)

