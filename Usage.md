* **[<u>Overview and credits</u>][1]**
* **[<u>How to install</u>][2]**
* **[<u>Demo video</u>][13]**
* **[<u>Code explanation</u>][14]**
* **[<u>Binocular energy model</u>][3]**
* **[<u>Vergence control</u>][4]**
* **[<u>Control evaluation</u>][5]**


[**Here you can find a demo video of the Vergence Control working on a stereo pair**](https://www.youtube.com/watch?v=k6yDMyht184). 
![](https://sourceforge.net/p/robotics-vergence-control/wiki/Usage/attachment/anaglyph.png)
- *DEMO 1 *shows the Vergence Control elaborating a 540 x 960 pixel image, 20 times in a for loop, and shows the computational time and the achieved FPS.
-* DEMO 2* elaborates a stereo image shown in anaglyph mode. The mouse is used to select the desired fixation point in the image, and the algorithm computes the required control to correctly verge at fixation. Vergence eye movements are simulated warping the stereo image, and the correct vergence is reached when the left and right images become equal at  fixation, i.e. when the anaglyph turns int gray scale.

The image used in this demo is taken from the [**GENUA PESTO Database**](https://sourceforge.net/projects/genua-pesto-usage-code/), which is a database of stereoscopic natural images rendered mimicking the posture of human eyes. 

[**Here you can find a demo video of the Vergence Control working on a real robot head**](https://www.youtube.com/watch?v=viO-SMzpHxo&t=4s) 
![](https://sourceforge.net/p/robotics-vergence-control/wiki/Usage/attachment/iCubVideo.png)

The video consists of different trials:
- Vergence on a planar surface
- Vergence on a 3D complex surface
- Vergence on a deformable surface
- Vergence in peripersonal space

The robot head used in these video is from the head of [iCub][12]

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
[13]: https://github.com/stino78/vergence-control/wiki/Usage/
[14]: https://github.com/stino78/vergence-control/wiki/Code%20explanation/