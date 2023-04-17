## Pan-tilt error analysis
###
The pest detection system in this project features a pan-tilt pest tracking mechanism. Two servos in the pan-tilt enable pitch and yaw movement to keep the fan pointing at the pest’s location. Since the coordinates passed to the servo drive are only 2-D, the calculated pitch and yaw angles are estimations based on a few assumptions of initial conditions. 

Since the depth coordinate of the pest is missing, it is assumed that all the pests will appear on a 2-D plane 30 cm away from the camera. This is also where the plant should be placed. However, this causes errors when the pest is not on the predefined plane.

<img src="https://user-images.githubusercontent.com/34979848/232618625-bc8990b8-4691-40cd-bbfd-4f4a92069fc3.png" alt="L298N" width="600" height="400"/>

###
As the diagram shows, the two red balls would have the same x and y coordinates in the camera’s image, but they have different z-coordinate and it is impossible to determine the actual position. If a pest appears on a plane further away from the predefined one, the pan-tilt would not be pointing to the exact spot. 

Assuming the distance between the camera and default plane is l, and the distance between the default and actual plane is d. Also, define that the offset angle of the pest w.r.t. the origin to be theta. The error epsilon is determined both by d and theta as epsilon = d*tan(theta).
 


