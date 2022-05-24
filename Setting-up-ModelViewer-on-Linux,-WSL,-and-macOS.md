In here, I explain the required steps to run ModelViewer on Linux Ubuntu, Windows Subsystem for Linux (WSL) with Ubuntu distribution, and macOS.
## 1. Install Ubuntu (or WSL with Ubuntu distribution)
It doesn't have to be Ubuntu distribution, it could be any Debian-based distributions or even other flavors such as ArchLinux, however this guide is for Ubuntu distribution.

To install Ubuntu you can follow any number of sources on the web. However, to install WSL, run the following command from your favorite Windows command line application:

`wsl --install`

Then install Ubuntu from Microsoft App store (https://www.microsoft.com/store/productId/9PN20MSR04DW).
## 1.5. Install Homebrew (for macOS)
`/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)”`
  
Homebrew is a package manager for macOS similar to apt in Ubuntu. 
## 2. Install freeGLUT
`sudo apt-get install -y freeglut3-dev // for Linux and WSL`

`brew install freeglut // for macOS` 
   
freeGLUT takes care of all the system-specific chores required for creating windows, initializing OpenGL contexts, and handling input events to allow for truly portable OpenGL programs.
## 3. Install Eigen
`sudo apt-get install libeigen3-dev // for Linux and WSL` 
 
`brew install eigen // for macOS`  

Eigen is C++ template library for linear algebra.
## 4. Install build-essential (for Linux and WSL)
`sudo apt install build-essential`

build-essential contains packages required to create a Debian package (.deb) such as gcc and make. 
## 4.5 Install Xcode command line tools (for macOS)
`xcode-select --install`

Xcode command line tools provides tools and utility useful for development such as make.
## 5. Install GLEW
`sudo apt-get install libglew-dev // for Linux and WSL`

`brew install glew // for macOS`

GLEW provides efficient run-time mechanisms for determining which OpenGL extensions are supported on the target platform.
## 6. export MESA_GL_VERSION_OVERRIDE=4.5 (for Linux and WSL)
From MESA documentation, MESA_GL_VERSION_OVERRIDE changes the version of OpenGL. In my case, version 4.5 is the one working for me. You either export the command to the PATH each time you open the Terminal, or save it in the bash profile (or equivalent if you're not using bash) to elevate the need for exporting each time. If you didn't do that, you're most likely to encounter the following error  

    X Error of failed request:  GLXBadFBConfig
    Major opcode of failed request:  148 (GLX)    
    Minor opcode of failed request:  0 ()  
    Serial number of failed request:  39  
    Current serial number in output stream:  39

To figure out your version of OpenGL, I recommend you to install GLView (https://www.realtech-vr.com/home/glview) 
## 7. -Wno-deprecated-declarations (for macOS)
in the Makefile, the expression _-Wno-deprecated-declarations_ is added to the macOS flag to silence the warnings about deprecated OpenGL functions in the macOS. This is because Apple has stopped supporting and updating OpenGL since Mojave and iOS 12 in favour of their new 3D graphic libraries, _Metal_ (https://developer.apple.com/metal/).  

## 8. Build and Run the program 
Go to the program directory, specifically the _src_ folder, then run the following:  
`make modelviewer`  
then go back to the main folder and do the following to run the model  
`./modelviewer doc/<name.obj>  // for example, ./modelviewer doc/hand.obj`
 


    
 