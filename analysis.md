## Pan-tilt error analysis
###
The pest detection system in this project features a pan-tilt pest tracking mechanism. Two servos in the pan-tilt enable pitch and yaw movement to keep the fan pointing at the pest’s location. Since the coordinates passed to the servo drive are only 2-D, the calculated pitch and yaw angles are estimations based on a few assumptions of initial conditions. 

Since the depth coordinate of the pest is missing, it is assumed that all the pests will appear on a 2-D plane 30 cm away from the camera. This is also where the plant should be placed. However, this causes errors when the pest is not on the predefined plane.

![camera_error](https://user-images.githubusercontent.com/34979848/232618625-bc8990b8-4691-40cd-bbfd-4f4a92069fc3.png)

