# 3 &nbsp; Requirements Document

## 3.1 Introduction
Maya Camera Capture is a Python and iOS application divided into two parts. The primary component is a Maya plugin that will run on a computer running Maya. The plugin will connect to Maya's interface and allow control over the Maya camera and rendering. The second component is an iOS front-end that connects to the Maya plugin over a network port. The

This document is divided amongst three different types of requirements: functional, performance and environment requirements. Section 1.2 contains the functional requirements of the app, and will cover mostly app functionality performed by the Maya plugin as well as functionality that the iOS app will provide the user. Section 1.3 will address the performance requirements of the connection over the network to provide users with a satisfactory result. Finally, Section 1.4 will address simple environment requirements so that development and deployment requirements are clearly defined for fellow developers interested in the project.

## 3.2 Functional Requirements
Most of the functional requirements for Maya Camera Capture are included with the graphical user interface the user interacts with on the iOS device. The idea is to make the design familiar to Maya users and to make the design mimic physical camera functionality. The plugin and iOS application will provide an easy way to select which Maya system to connect to over the network. I will start with the iOS user interface requirements broken into two parts, the menu and the camera view, and then proceed with the plugin requirements.

### 3.2.1 User Interface Menu
The menu of the user interface will provide an easy way to connect

## 3.3. Performance Requirements


## 3.4. Environment Requirements

### 3.4.1 Development Environment Requirements

### 3.4.2 Execution Environment Requirements

      Category           Requirement
      ----------------   -----------------
      Processor          Intel Pentium 4 or later
      Hard Drive Space   350 MB
      RAM                512 MB
      OS                 Win XP or later, 
                         OS X 10.6 or later,
                         Ubuntu 12.04+, 
                         Debian 7+, 
                         OpenSuSE 12.2+, 
                         Fedora Linux 17
                         
      
      Category           Requirement
      ----------------   -----------------
      Processor          Intel Processor
      OS                 OS X 10.7.4 or later