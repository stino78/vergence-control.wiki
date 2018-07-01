* **[<u>Overview and credits</u>][1]**
* **[<u>How to install</u>][2]**
* **[<u>Demo video</u>][13]**
* **[<u>Code explanation</u>][14]**
* **[<u>Binocular energy model</u>][3]**
* **[<u>Vergence control</u>][4]**
* **[<u>Control evaluation</u>][5]**


**Control Evaluation**

In order to show the portability of the control, it was tested on three robotic heads with different kinematic characteristics: iCub, Searise and Koala.


The effectiveness has been evaluated using three different and complementary principles:
1. **accuracy and precision**
2. **operative range**
3. **robustness to real-world conditions**

![](https://sourceforge.net/p/robotics-vergence-control/wiki/Evaluation/attachment/robot_heads.png)


**Accuracy and Precision**
A vergence movement towards a frontoparallel surface was repeated 250 times. The target plane was at a fixed vergence distance of 8 degrees, and the binocular fixation point started at a random vergence distance between 4 and 12 degrees. The accuracy has been measured as the residual disparity at the end of the vergence movement, and displayed as mean with respect to the starting vergence position.

![](https://sourceforge.net/p/robotics-vergence-control/wiki/Evaluation/attachment/accuracy.png)


**Operative Range**

While exploring the environment, the robot agent needs to move the fixation point from close to far targets and viceversa in the peripersonal space and farther. 
Starting from a reference fixation distance of 8◦ of vergence, we moved a surface perpendicular to the gaze direction from far to close distances several times  keeping the fixation point steady. The range of effectiveness is defined by themaximum (farthest) and minimum (closest) distance from the fixation point where the control is able to produce the correct vergence movement.

The figure shows the range of effectiveness measured on the iCub stereo head.

![](https://sourceforge.net/p/robotics-vergence-control/wiki/Evaluation/attachment/vergence_range.png)


**Robustness to Real-World Conditions**

To quantitatively assess the performance of our approach under variations of external conditions, we can derive an approximation of the disparity-vergence curves associated to the control signal. To evaluate the robustness of the control to real-worls lighting conditions, the curve was then computed considering two conditions:
1. using different luminous powers (4400 and 6600 lm)
2. changing the interocular contrast between the left and the right images.

![](https://sourceforge.net/p/robotics-vergence-control/wiki/Evaluation/attachment/normalization.png)


[1]: https://github.com/stino78/vergence-control/wiki/Home/
[2]: https://github.com/stino78/vergence-control/wiki/Install
[3]: https://github.com/stino78/vergence-control/wiki/BinEnergy/
[4]: https://github.com/stino78/vergence-control/wiki/VergenceControl/
[5]: https://github.com/stino78/vergence-control/wiki/Evaluation/
[6]: https://link.springer.com/article/10.1007/s11263-016-0936-z
[7]: http://ieeexplore.ieee.org/abstract/document/6290812
[8]: http://ieeexplore.ieee.org/abstract/document/6100861
[9]: https://www.sciencedirect.com/science/article/pii/S0925231210000160
[10]: https://github.com/stino78/vergence-control/
[11]: https://opencv.org/releases.html
[12]: http://www.icub.org/
[13]: https://github.com/stino78/vergence-control/wiki/Demo/
[14]: https://github.com/stino78/vergence-control/wiki/Explanation/