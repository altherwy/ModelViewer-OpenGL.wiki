In here, I explain the required steps to run ModelViewer on Linux Ubuntu, Windows Subsystem for Linux (WSL) with Ubuntu distribution, and Mac OS.
## 1. Install Ubuntu (or WSL with Ubuntu distribution)
It doesn't have to be Ubuntu distribution, it could be any Debian-based distributions or even other flavors such as ArchLinux, however this guide is for Debian-based distributions.

To install Ubuntu you can follow any number of sources on the web. However, to install WSL, run the following command from your favorite Windows command line application:

`wsl --install // to install WSL`

Then install Ubuntu from Microsoft App store (https://www.microsoft.com/store/productId/9PN20MSR04DW).
## 2. Install freeGLUT
`sudo apt-get install -y freeglut3-dev // for Linux and WSL`


freeGLUT takes care of all the system-specific chores required for creating windows, initializing OpenGL contexts, and handling input events to allow for truly portable OpenGL programs.
## 3. Install Eigen
`sudo apt-get install libeigen3-dev`

Eigen is C++ template library for linear algebra 
## 4. Install make
`sudo apt install make`
## 5. Install GLEW
`sudo apt-get install libglew-dev`

GLEW provides efficient run-time mechanism 


    
 