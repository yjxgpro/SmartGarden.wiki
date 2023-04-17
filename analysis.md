## Pan-tilt error analysis
###
The pest detection system in this project features a pan-tilt pest tracking mechanism. Two servos in the pan-tilt enable pitch and yaw movement to keep the fan pointing at the pest’s location. Since the coordinates passed to the servo drive are only 2-D, the calculated pitch and yaw angles are estimations based on a few assumptions of initial conditions. 

Since the depth coordinate of the pest is missing, it is assumed that all the pests will appear on a 2-D plane 30 cm away from the camera. This is also where the plant should be placed. However, this causes errors when the pest is not on the predefined plane.

<img src="https://user-images.githubusercontent.com/34979848/232618625-bc8990b8-4691-40cd-bbfd-4f4a92069fc3.png" alt="L298N" width="400" height="300"/>

###
As the diagram shows, the two red balls would have the same x and y coordinates in the camera’s image, but they have different z-coordinate and it is impossible to determine the actual position. If a pest appears on a plane further away from the predefined one, the pan-tilt would not be pointing to the exact spot. 

Assuming the distance between the camera and default plane is l, and the distance between the default and actual plane is d. Also, define that the offset angle of the pest w.r.t. the origin to be theta. The error epsilon is determined both by d and theta as epsilon = d*tan(theta). The plot on the left shows the variation of error w.r.t. the displacement d when the offset angle is kept at 30 degrees, and the one on the right shows the error changes w.r.t. the offset angle when the displacement is kept at 30 cm.

<img src="https://user-images.githubusercontent.com/34979848/232620347-4338ea96-6d7c-45bc-af27-e453d2b9e17d.png" alt="L298N" width="400" height="300"/>
<img src="https://user-images.githubusercontent.com/34979848/232620382-4c79c8f6-ff72-45db-a9a8-690c6326812c.png" alt="L298N" width="400" height="300"/>

###
The error grows linearly w.r.t. the displacement and non-linearly w.r.t. the offset angle.

### Unstable points on the servo
When the servos are commissioned individually, the servo trajectory is normal, but when integrated the servos have an abnormal shaking motion.
The analysis revealed that it could be related to the circuit connections. We have connected both the 5v and GND of the Raspberry Pi to the board and all the devices that need power are connected to it. Therefore there could be interference between the circuits and possibly insufficient power supply. So we connected the power supply for each module to the Raspberry Pi separately, which reduced the impact to some extent. However, the best solution would be to use a battery to power these devices individually, which would give the best results.
