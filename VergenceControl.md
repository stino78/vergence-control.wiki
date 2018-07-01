* **[<u>Overview and credits</u>][1]**
* **[<u>How to install</u>][2]**
* **[<u>Demo video</u>][13]**
* **[<u>Code explanation</u>][14]**
* **[<u>Binocular energy model</u>][3]**
* **[<u>Vergence control</u>][4]**
* **[<u>Control evaluation</u>][5]**


**Vergence Control**

The distributed representation of binocular disparity information can thus be exploited to derive an effective control of horizontal and vertical vergence movement using a local weighting of the complex cell responses. Since the meaningful information for vergence comes from the perifoveal part of the image only, we used the response from a spatial neighborhood around the fixation point. A good approzimation of the effectiva rea for vergence control in humans is a spatial neighborhood &Omega; defined by a Gaussian profile with a standard deviation of 1.5 degrees of visual field.

The Vergence Control can thus be combuted by:

![](https://sourceforge.net/p/robotics-vergence-control/wiki/VergenceControl/attachment/energy_bin_eq.png)
    

where *r<sub>c</sub><sup>ij</sup>* is the complex cell response at the orientation *i* and phase difference *j*.

The*w<sup>ij</sup>* are the weights derived to obtain a vergence response sensitive to the horizontal component of binocular disparity, and insensitive to its vertical component, and are obtained minimizing the following functional:

![](https://sourceforge.net/p/robotics-vergence-control/wiki/VergenceControl/attachment/minimization_eq.png)


**Energy Normalization**

A desired feature for a real-word system for vergence control concerns the capability of coping with changeable and unpredictable illumination conditions. The illuminationmay not be diffuse but coming from a single and bright source, thus providing dark shades and bright areas in the environment, the light source may move or change of intensity, the object itself may move and tilt with respect to the light source, thus drastically modifying the illumination. Moreover, significant differences might be present between the left and right images, due to imprecision of the two optics or different sensitivity of the sensors, which eventually affect binocular energy approaches. The robustness of the control against these issues has been obtained by implementing a normalization stage.

The response of each complex cell is then normalized by the response of the whole population, by:

![](https://sourceforge.net/p/robotics-vergence-control/wiki/VergenceControl/attachment/energy_normaliz_eq.png)

where the normalization term is computed as:

![](https://sourceforge.net/p/robotics-vergence-control/wiki/VergenceControl/attachment/energy_bin_eq.png)



For further details, read there papers:

[*Gibaldi, A., Vanegas, M., Canessa, A., & Sabatini, S. P. (2017). A portable bio-inspired architecture for efficient robotic vergence control. International Journal of Computer Vision, 121(2), 281-302.*][6]

[*Gibaldi, A., Chessa, M., Canessa, A., Sabatini, S. P., & Solari, F. (2010). A cortical model for binocular vergence control without explicit calculation of disparity. Neurocomputing, 73(7-9), 1065-1073.*][9]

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