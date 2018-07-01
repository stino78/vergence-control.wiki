* **[<u>Overview and credits</u>][1]**
* **[<u>How to install</u>][2]**
* **[<u>Demo video</u>][13]**
* **[<u>Code explanation</u>][14]**
* **[<u>Binocular energy model</u>][3]**
* **[<u>Vergence control</u>][4]**
* **[<u>Control evaluation</u>][5]**


*Binocular Energy Model*
The released [<u>Vergence Control</u>][10] relies on a biologically-inspired architecture that exploits a population of cortical-like oriented binocular disparity detectors  for efficient vergence control. The disparity detectors are build on the well know BINOCULAR ENERGY MODEL, which provides a computational model of the response of disparity senstitive neurons of V1 area.

![](https://sourceforge.net/p/robotics-vergence-control/wiki/BinEnergy/attachment/BinEnModel.png)


The response of each disparity detectors is built as by the squared response of a quadrature pair of Gabor filters. The filter design specifications can be found [<u> in this paper</u>][15]

The sensitivity to binocular disparity of different orientations across the image plane and of different magnitude is obtained designing a population of disparity detectors. Such population is designed with filters distributed acorss 8 orientations and 7 phase differences.


![](https://sourceforge.net/p/robotics-vergence-control/wiki/BinEnergy/attachment/population.png)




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
[15]: https://www.sciencedirect.com/science/article/pii/S1077314210000731

