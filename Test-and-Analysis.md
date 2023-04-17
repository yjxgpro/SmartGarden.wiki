### Pest detect callback test
As the coordinates of the pests are detected and passed to the servos in the form of a callback function, it is necessary to use unit test to test whether the callback function is working properly.In unit testing, I set a requirement that if valid parameters are detected for at least 5 times within 10 seconds, the test is considered to pass.
<img width="430" alt="test" src="https://user-images.githubusercontent.com/76874113/232506461-022d717f-4694-4908-b175-5072e38c6b02.png">

## BH1750 light sensor i2C test


## Full Integration Test
In addition to unit testing, we also conducted full integration testing. We installed all the devices and put them into working mode, and we can see that each module is working normally. When the camera detects insects, the servo will immediately follow the captured coordinates and the fan will also start immediately to drive away the insects. In addition, the temperature and humidity sensors are also functioning normally. When soil dryness is detected, the water pump will immediately start to supply water to the soil.

