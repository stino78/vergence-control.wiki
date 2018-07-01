* **[<u>Overview and credits</u>][1]**
* **[<u>How to install</u>][2]**
* **[<u>Demo video</u>][13]**
* **[<u>Code explanation</u>][14]**
* **[<u>Binocular energy model</u>][3]**
* **[<u>Vergence control</u>][4]**
* **[<u>Control evaluation</u>][5]**

[[download_button]]

#Install

Dependencies
* OpenCV >= 3.3.1
* CMake

##C/C++
The [<u>Vergence Control</u>][10] is developed as a class in C/C++, that uses image processing functions of [<u>Open CV 3.3.1</u>][11].

While in principle it is able to work in any OS that supports Open CV and any compiler, it has been tested with the following configurations:
1. Windows 10, Visual Studio 2012, Open CV 3.3.1
2. Windows 7, Visual Studio 2010, Open CV 3.1.0

###Import the class into a Visual Studio project
In order to have the  [<u>Vergence Control</u>][10] working in your project, you need the following.

*Pre-requisites*
Build or install [<u>Open CV 3.3.1</u>][11]. Any compatible version will be OK.

*Project configuration*
1. Create the environment variable OPENCV_DIR, containing the installation directory of Open CV
2. Copy vergCLASS.h and vergCLASS.cpp, and main.cpp in the folder of your project
3. Add them  in Header FIles and Source Files, respectively, in the Visual Studio console
4. Open the Project Properties and add:
     - C/C++  ->  General  ->  Additional Include Directories  ->  $(OPENCV_DIR)\..\..\include
     - Linker ->  Additional Library Directories  ->  $(OPENCV_DIR)\..\..\lib  
5. Compile the main and run the demo.

###Include the LIB into your project
We are developing the DLL and LIB of the  [<u>Vergence Control</u>][10] , for easy use, stay tuned!

###Work with iCub
We are developing the project to be used with YARP within the iCub Simulator, or with the real  [<u>iCub</u>][12], so stay tuned!

##Python
Your robot works in Python?
Stay tuned, we are working on porting the code into an EGG.



[1]: https://github.com/stino78/vergence-control/wiki/Home/
[2]: https://sourceforge.net/p/robotics-vergence-control/wiki/Install/
[3]: https://sourceforge.net/p/robotics-vergence-control/wiki/BinEnergy/
[4]: https://sourceforge.net/p/robotics-vergence-control/wiki/VergenceControl/
[5]: https://sourceforge.net/p/robotics-vergence-control/wiki/Evaluation/
[6]: https://link.springer.com/article/10.1007/s11263-016-0936-z
[7]: http://ieeexplore.ieee.org/abstract/document/6290812
[8]: http://ieeexplore.ieee.org/abstract/document/6100861
[9]: https://www.sciencedirect.com/science/article/pii/S0925231210000160
[10]: https://github.com/stino78/vergence-control/
[11]: https://opencv.org/releases.html
[12]: http://www.icub.org/
[13]: https://sourceforge.net/p/robotics-vergence-control/wiki/Usage/
[14]: https://sourceforge.net/p/robotics-vergence-control/wiki/Code%20explanation/

[[download_button]]
