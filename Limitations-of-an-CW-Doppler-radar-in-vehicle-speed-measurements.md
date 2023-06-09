# Cosine Effect

The cosine effect is due to the radar not measuring the direct velocity vector of the vehicle, but rather the cosine of the vector. The cosine angle is determined by the setup below,

![image](https://github.com/22569596/Skripsie/assets/88770560/96589b55-5ebf-44b9-98ee-de136cb0c488)

The velocity of the vehicle is affected by the following equation.

![image](https://github.com/22569596/Skripsie/assets/88770560/677a8983-cce1-43fd-a872-c2f54bdb4028)

The radar is not capable of correcting the cosine effect due to the radar not being able to measure the distance R, distance between radar and vehicle.  


# Accuracy and Acceleration Limits

The radar makes use of the DFT to measure the frequency of the sampled signal. Due to the mathematics behind the DFT there is a trade off between resolution in frequency and resolution of time. 

![image](https://github.com/22569596/Skripsie/assets/88770560/c0761fc0-8818-4f0c-ad77-574c83beb390)


# Object Identification 

The radar is incapable of determining which vehicle traveling in its measurable range is associated with which signal. It is quite possible for a smaller vehicle to mistaken for a larger vehicle further back from the radar.

![image](https://github.com/22569596/Skripsie/assets/88770560/ac61f6a2-5243-44cc-938b-93d1acea3579)


# Antenna Side Lobes 

The sidelobes formed by the radiation pattern of the radar makes it possible for the radar to pick up unintended vehicles/objects.

![image](https://github.com/22569596/Skripsie/assets/88770560/13b993d9-4260-4c03-9581-5416d57f11df)

# Multiple Path Reflection 

The transmitted signal can reflect almost entirely from metal objects, even more from flat metal surfaces. Care should be taken that not metal object is inside the measurable range of the radar.

![image](https://github.com/22569596/Skripsie/assets/88770560/cbbef6b2-c6f3-4dc1-8ca5-dd129a138691)


# Radar Receiver Saturations

A radar produces harmonics of the measured frequencies that can saturate the radar receiver if the signal is too strong. Usually created by bigger vehicles traveling nearby the radar. This will leave the radar momentarily blind to other vehicles.

![image](https://github.com/22569596/Skripsie/assets/88770560/103f3832-eaf1-4ae4-ae34-39e32ec75ea8)

