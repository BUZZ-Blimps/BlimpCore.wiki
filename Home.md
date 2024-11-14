Welcome to the BlimpCore wiki!

## Summary
- CoreBlimp is code that we upload to hardware for the Catching Blimps for the most recent iteration.
- Also includes a test bench setup
- This is post getting rid of teensy
  

## Description
- We've moved away from using teensy, and now only use the orangePi. To use the hardware on the OrangePi, such as pwm, i2c, we use the WiringPi library. [wiringOP](https://github.com/orangepi-xunlong/wiringOP)
- Things to note, we need to grant permissions for non sudo users to access certain busses including the /dev/i2c-3 and /dev/mem. To access /dev/i2c-3 as non super user, follow instructions here: https://lexruee.ch/setting-i2c-permissions-for-non-root-users.html
- Also, i2c-3 is disabled by default on the opi, to enable it, follow the instructions here:https://github.com/Joshua-Riek/ubuntu-rockchip/issues/229 except replace i2c0-m1 with i2c3-m0.
- The WiringPi i2c class only has functions to return 8 or 16 bits, so we created a new method to allow for the number of bits you want to read less than 32. If other i2c-# are needed in the future, be sure to change it in the setup function.
- As of 06/26, there's no way to access /dev/mem without being super user, so to run the ros package, ensure you run sudo su before sourcing, building, and running.

## Running Catching Blimp Code
- ssh opi@opi# into two terminal windows
- In both windows: sudo su  
- In both windows: cd into ros_ws directory
- In both windows: source /opt/ros/humble/setup.sh
- In one window: colcon build --packages-select ros2_blimp
- In the other window: source install/setup.sh
- In the other window: ros2 run ros2_blimp blimp_auto
- Follow the instructions on Basestation to connect controller

