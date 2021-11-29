The units of the Allan Variance parameters are different depending on the research area and application. In robotics, we typically use different units from those specified by manufacturers in data-sheets. This can be confusing and often leads to mistakes in documentation and software available online. Here we try to provide an explanation of the units and their derivations.

Thanks to Martin Günther for doing much of the research.

### IEEE Standard 952-2020

Source: [IEEE Standard 952-2020](https://doi.org/10.1109/IEEESTD.2021.9353434) for Specifying and Testing Single-Axis Interferometric Fiber Optic Gyros (page 18f)

Allan variance component                                  | unit
----------------------------------------------------------|---------------------
gyro angle quantization noise coefficient, Q              | ", μrad
gyro angle random walk (rate white noise) coefficient, N  | °/√h, rad/√s
gyro bias instability coefficient, B                      | °/h, rad/s
gyro rate random walk coefficient, K                      | (°/h)/√h, (rad/s)/√h
gyro ramp coefficient, R                                  | (°/h)/h, (rad/s)/s

Unfortunately the IEEE standard is only concerned with gyroscopes, not accelerometers. However, if we substitute `rad/s` with `m/s²`, we get the following units for accelerometers:

Allan variance component                                                      | unit
------------------------------------------------------------------------------|-----------
accelerometer velocity quantization noise coefficient, Q                      | m/s
accelerometer velocity random walk (acceleration white noise) coefficient, N  | (m/s)/√s, (m/s)/√h
accelerometer bias instability coefficient, B                                 | m/s², m/h², mg (= [milli-g-force](https://en.wikipedia.org/wiki/G-force), not milligram)
accelerometer acceleration random walk coefficient, K                         | (m/s²)/√s, (m/s²)/√h
accelerometer ramp coefficient, R                                             | m/s³

These units are consistent with the following table from the [Kalibr wiki](https://github.com/ethz-asl/kalibr/wiki/IMU-Noise-Model#the-noise-model-parameters-in-kalibr):

Kalibr Parameter            | Kalibr Wiki Symbol                                              | Allan variance symbol                                              |  Units
--------------------------- | --------------------------------------------------------------- | ------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------
Gyroscope "white noise"     | <img src="https://latex.codecogs.com/svg.latex?{%5Csigma_g}">   | <img src="https://latex.codecogs.com/svg.image?N_g" title="N_g" /> | rad/s * (1/√Hz) = rad/√s
Accelerometer "white noise" | <img src="https://latex.codecogs.com/svg.latex?{%5Csigma_a}">   | <img src="https://latex.codecogs.com/svg.image?N_a" title="N_a" /> | m/s² * (1/√Hz) = (m/s)/√s
Gyroscope "random walk"     | <img src="https://latex.codecogs.com/svg.latex?{%5Csigma_b_g}"> | <img src="https://latex.codecogs.com/svg.image?K_g" title="K_g" /> | rad/s² * (1/√Hz) = (rad/s)/√s
Accelerometer "random walk" | <img src="https://latex.codecogs.com/svg.latex?{%5Csigma_b_a}"> | <img src="https://latex.codecogs.com/svg.image?K_a" title="K_a" /> | m/s³ * (1/√Hz) = (m/s²)/√s

