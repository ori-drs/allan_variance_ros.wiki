Welcome to the allan_variance_ros wiki!

There are many sources of noise which affects IMUs. The Allan Variance plot is designed to help engineers estimate 5 different noise parameters for each axis of both the gyroscope and accelerometer. We primarily focus on only two: White Noise and Random Walk but

IMU noise parameter                                       | Variable | Note
----------------------------------------------------------|----------|-----------
quantization noise coefficient                            | Q              |
gyro angle random walk (rate white noise) coefficient | N  | Often referred to as Angle Random Walk (For Gyros) and sometimes Velocity Random Walk (For accelerometers.) This is because when white noise is integrated it results in a random walk.
gyro bias instability coefficient | B                      | This is often incorrectly used as the sigma for changing bias. The reason is either because of a mistake (the name is misleading) or because it is in fact a good approximation of the correct parameter and is easier to calculate. 
gyro rate random walk coefficient | K                      | This is the correct variable for the sigma of the randomly changing bias
gyro ramp coefficient | R                                  |


See also:

* [Units](https://github.com/ori-drs/allan_variance_ros/wiki/Units)
