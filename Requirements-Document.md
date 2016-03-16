# 3 &nbsp; Requirements Document

## 3.1 Introduction
Maya Camera Capture is a Python and iOS application divided into two parts. The primary component is a Maya plugin that runs on a computer running Maya. The plugin connects to Maya's interface and allows control over the Maya camera and rendering. The second component is an iOS front-end that connects to the Maya plugin over a network port. The system is depicted in the
top-level UML diagram which is shown below.

This document is divided amongst three different types of requirements: functional, performance and environment requirements. Section 1.2 contains the functional requirements of the app, and covers mostly app functionality performed by the Maya plugin as well as functionality that the iOS app provides the user. Section 1.3 addresses the performance requirements of the connection over the network to provide users with a satisfactory result. Finally, Section 1.4 addresses simple environment requirements so that development and deployment requirements are clearly defined for fellow developers interested in the project.

![](https://github.com/cbillingham/402/blob/master/images/MayaCam-UMLDiagram.png?raw=true)

## 3.2 Functional Requirements
The functional requirements for Maya Camera Capture are included with the graphical user interface with which the user interacts on the iOS device. The Intent is to keep the design familiar to Maya users and to mimic physical camera functionality in the design of menues and buttons. The plugin and iOS application will provide a simple connection for the Maya system to connect to over the network. The iOS user interface requirements broken into two parts, the menu and the camera view, and then proceed with the plugin requirements.

### 3.2.1 User Interface Menu
The menu of the user interface provides functionality to change all the settings for the application. It will be organized as the main screen for the application with a simple list view layout.

##### 3.2.1.1 The menu shall provide a beginning screen to see and select Maya systems running the plugin over the network.
##### 3.2.1.2 The menu shall provide a button to toggle position tracking.
##### 3.2.1.3 The menu shall provide a button to toggle rotational tracking.
##### 3.2.1.4 The menu shall provide a list of cameras in the current Maya session and the ability to select one.
This will allow the user to select one of the cameras.
##### 3.2.1.5 The menu shall provide a button to create a new camera.  
This will prompt the user to name the camera and then preselect that camera.

### 3.2.2 User Interface Camera View
The camera view is the primary view for the application and allows the user to see their current frame as well as navigate through the timeline, switching between playing the current camera position and recording a new one.

##### 3.2.2.1 The camera view shall display the current camera viewport in Maya.
##### 3.2.2.2 The camera view shall display the current selected camera title at the top.
##### 3.2.2.3 The camera view shall provide a video game joystick to move the position of the camera.
##### 3.2.2.4 The camera view shall provide a lock button to unlock the camera from its currently assigned position.
##### 3.2.2.5 The camera view shall provide a set button to set the current orientation for a single frame.
##### 3.2.2.6 The camera view shall provide a record button to begin recording camera capture.
##### 3.2.2.7 The camera view shall provide a play button to play through the current camera.
##### 3.2.2.8 The camera view shall display a timeline frame slider at the bottom of the view.
##### 3.2.2.9 The camera view shall provide a button on the slider that allows the user to easily shift through frames on the timeline.
##### 3.2.2.10 The camera view shall provide a button that will bring up the menu view.

### 3.2.3 Maya Plugin
The Maya plugin will be an easily installed package that starts automatically when the user decides to run Maya on the desktop machine. It will provide some settings for the user to adjust the functionality of the plugin.

##### 3.2.3.1 The plugin shall create a Camera Capture shelf with the plugin button on install.
##### 3.2.3.2 The plugin shall provide a switch to turn the auto-load on Maya startup on and off.
##### 3.2.3.3 The plugin shall stream the selected camera view as a h264 video steam over a local network socket.
This will allow the iOS piece to view the current camera view in real-time.

## 3.3. Performance Requirements
The performance requirements for this application are primarily on the speed at which commands and video stream are transmitted over the network. The speed has to be fast enough so the feedback from the commands registers on the stream to the device.

### 3.3.1 Video Stream Requirements
##### 3.3.1.1 The speed of the video render shall be faster than the frame rate, usually 24 frames per second.
##### 3.3.1.2 The speed of the video stream compression shall be 30 frames a second.
##### 3.3.1.3 The speed of the network video stream shall be fast enough to see immediate feedback within a single frame.

### 3.3.2 Maya Command Requirements
##### 3.3.2.1 The speed of the maya commands sent from the device shall be sub-frame rate, faster than 30 commands a second, and shall be seen within a single frame.
##### 3.3.2.2 If commands are stacked on top of each other at a rate faster than Maya recieves them, all commands shall get buffered and read in the order they are sent.
  - No commands will get dropped in the hold up.


## 3.4. Environment Requirements
There are two following environment requirements. The first is development requirements for developers that want to contribute to the project. The second is distribution requirements, the necessary requirements for using the application. Both environments are dependent on a system running Maya. It is also currently limited to iOS devices. Following both requirements is another section specifying specific application system requirements.

### 3.4.1 Development Environment Requirements
The requirements for development on this application include the following:

Maya Python Plugin
  - An OS running Autodesk Maya 2016 SP4
  - Python 2.7 (Maya currently still uses 2.7)

iOS Application
  - Apple Mac OS X 10.10.5 or later
  - Xcode 7.2.1

Additionally, it will be useful to have an iOS device to test device positional information while developing.

### 3.4.2 Execution Environment Requirements

To run the application a user will need the following requirements:
  - An OS running Autodesk Maya 2016 SP4
    - with Python 2.7 (Maya currently still uses 2.7)
  - An iOS device running iOS 8 or later
  - Access to a fast wireless network, or computer than can broadcast its own.

### 3.4.3 Program Specific System Requirements

Maya 2016 System Requirements
```
      Category           Requirement
      ----------------   -----------------
      Processor          64-bit Intel® or AMD® multi-core processor
      Hard Drive Space   4 GB of free disk space for install
      RAM                4 GB of RAM (8GB recommended)
      OS                 Windows® 10 Professional
                         Windows® 8.1 Professional
                         Windows® 7 (SP1) operating system
                         Apple® Mac OS® X 10.9.5 and 10.10.x operating system
                         Red Hat® Enterprise Linux® 6.5 WS operating system
                         CentOS 6.5 Linux operating system
```
Xcode 7.2.1       
```
      Category           Requirement
      ----------------   -----------------
      Processor          Intel Processor
      OS                 OS X 10.10.5 or later
```