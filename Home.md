

# Overview
The purpose of this page is to describe the implementation of a simple Qt5 C++ Graphical User Interface (GUI) application deployed with Yocto based distribution on target hardware. The Yocto image used here is the Core-image-sato which is a graphical image that provides X-11 support that includes the OpenedHand Sato user experience for mobile devices.

# Qt framework
* Qt is a cross-platform framework that is usually used as a graphical toolkit and also for creating CLI applications. Qt has an impressive collection of modules such as QtCore, QTWidgets, QtNetwork, QtSQL, QtWebKit etc. which you can use in your project application.  
* We will be using qmake utility developed by qt for compiling our qt5 application. The qmake specification will be written in our qt5 project’s .pro files.   
Your qt5 project should have the following basic structure to be used with the qmake utlity –
   * main.cpp - The project's main C++ file containing the main function.The name of this file is a convention, not a requirement.
   * {yourclass}.h and {yourclass}.cpp - C++ class header and implementation files for a class that you derived from QObject (if needed). Expand and add classes according to your project application.
   * .pro file - contains specifications for Qmake


# Steps for implementation



# References
[Link 1](https://github.com/cu-ecen-aeld/final-project-chth2844/wiki/Project-Schedule)