# 4 Software Development Plan

## 4.1 Plan Introduction
This software development plan provides the details of the planned development for Looking Glass. Looking Glass is a Maya plugin and mobile device application that allows you to use your device as a virtual camera capture system. It allows users to see and record physical camera movements in their own hands.

There are two primary reasons behind the development of Looking Glass. The first is the lack of an affordable virtual camera capture system for individuals and small companies. Looking Glass provides physical interaction for creating cinematic camera movements without the tangle of wires and motion-sensing cameras usually required. The second reason is to create a base of code for a mobile-driven, virtual camera capture system that can be open source and allow other developers to extend the functionality and device compatibility.

Looking Glass's development plan consists of two parts. The first part of development is building the Maya plugin server. The server provides fast communication with Maya over a local network socket connection. The second part will be the mobile device application. Deliverables for this project will include these two parts plus the mobile views and menus, video streaming, and deployment in install packages and to the app store.

<table cellpadding=10>
    <tr>
        <td align="justify"><strong>Item</strong></td>
        <td align="justify"><strong>Description</strong></td>
        <td align="justify"><strong>Delivery Week</strong></td>
    </tr>
    <tr>
        <td>Maya Server</td>
        <td>Threaded server supplying a multi-language</td>
        <td>Week 13</td>
    </tr>
    <tr>
        <td>Mobile Device</td>
        <td>Project Tango application that sends pose data</td>
        <td>Week 15</td>
    </tr>
    <tr>
        <td>Views and Menu</td>
        <td>Building of Android Camera View and Menu</td>
        <td>Week 16</td>
    </tr>
    <tr>
        <td>Final Release</td>
        <td>Completion and Delivery of Looking Glass</td>
        <td>Week 17</td>
    </tr>
</table>

### 4.1.1 Project Deliverables
* **Maya Server**
    - Completion by Week 13
    - Python server using Flask and flask-socketio
    - Deploys websocket server that uses remote procedure calls to call Maya methods
        * Remote Procedure Calls - these describe the different methods for the client to call, such as selecting a camera, or recording frames
    - Simple python client will be shipped with this server to show example use
* **Mobile Device Client**
    - Completion by Week 15
    - Project Tango Android application
    - Able to call remote methods (camera creation, selection, settings, recording) and be **minimally designed** (basic button controls and pose functionality)
* **Views and Menu**
    - Completion by Week 16
    - Includes improved views for camera with easily reachable buttons
    - Logo and planned design paradigm will be shipped with this release
    - Any needed improvements to server will be shipped with this release
* **Final Release**
    - Completion by Week 17
    - Final, polished release deployed as package installs on github
    - Includes any final changes to server, mobile client, and design

## 4.2 Project Resources
In this section, the necessary resources to complete Looking Glass will be discussed, including the necessary hardware requirements for servers, development, and for the end-user. It will also touch on the necessary software requirements for the Maya server and the mobile client application. Keep in mind these are minimum requirements for final delivery of the software, and can be subject to change as needs are determined during development.

### 4.2.1 Hardware Resources
#### 4.2.1.1 Maya Server
The host server computer requires a running version of Maya. The server will eventually work on all OS that run Maya, but for the first release will only be tested on a computer running OSX 10.7 and above.

**Maya Operating System Requirements**
  * Supported OS
    * Microsoft® Windows® 10 Professional, Windows® 8.1 Professional, and Windows® 7 (SP1) operating system
    * Apple® Mac OS® X 10.9.5 and 10.10.x operating system
    * Red Hat® Enterprise Linux® 6.5 WS operating system
    * CentOS 6.5 Linux operating system
  * 64-bit Intel® or AMD® multi-core processor
  * 4 GB of RAM (8GB recommended)
  * Refer to the [Maya Certified Hardware](https://knowledge.autodesk.com/search-result/caas/CloudHelp/cloudhelp/ENU/123112/files/maya-certified-hardware-html.html) page for a detailed list of recommended graphics cards
  * 4 GB of free disk space for install
  * Three-button mouse

#### 4.2.1.2 Mobile Device Application
The Looking Glass mobile device application will be developed for the Project Tango tablet. This tablet is currently only available as a development kit, but the technology will eventually be incorporated into other Android mobile devices. The reason for developing for Tango is it is the only application that will allow for accurate position tracking. Secondary to Project Tango, Looking Glass will also support iPad and iPhone devices with an iOS application.

[Project Tango Devolopment Kit](https://www.google.com/atap/project-tango/)

#### 4.2.1.3 End User Resources
Looking Glass users must have the same hardware as the developer. Looking Glass is intended for users of Autodesk Maya. The required hardware for running Looking Glass are a computer that supports and is running Autodesk Maya 2016 and a supported mobile device (listed below).

##### 4.2.1.3.1 Desktop
Looking Glass requires a desktop or laptop computer that supports and is running Autodesk Maya 2016. To see the System requirements for Autodesk Maya see [Hardware Resources - Maya Server](#4211-maya-server).

##### 4.2.1.3.1 Supported Mobile Devices
Looking Glass supports [Project Tango](https://www.google.com/atap/project-tango/) tablets, which are currently only available as a development kit. Looking Glass is also intended to support Apple mobile devices running iOS 9.0 or higher.

### 4.2.2 Software Resources
Software resources used in Looking Glass are defined in this section of the development plan. This section divides up software by stack components, with general software used in the final section.

#### 4.2.2.1 Maya Server
* Python 2.7.6 (the version that is internal to Maya)
* C++ 11 - Java-based graph database with a RESTful API for accessing data
* MEL - Maya scripting language
* Flask
* flack-socketio

#### 4.2.2.2 Mobile Device

Project Tango Application
* Android 4.4 Kitkat
* Android Studio
* Project Tango API Java library

iOS Application
* Xcode 7
* Swift
* socket.io-swift-client

#### 4.2.2.3 Miscellaneous
* Sublime Text - Primary Text Editor and IDE
* MayaSublime - package for sending python scripts to Maya console
* Git - version control
* GitHub - remote version control
* PivotalTracker - Task Tracking for Agile Development

## 4.3 Project Organization
As outlined above, this project will have three major deliverables, prior to final release. Project development will be organized in a similar fashion, with the second and third deliverable being reorganized into one big portion of the project:
1. Maya Server
2. Mobile Client Application

These two components make up the whole of Looking Glass, and are both essential to completion and release of this application.

### 4.3.1 Maya Server
The host server that is run as a Maya plugin supports the primary funcionality of this application. It is the base on which multiple mobile device clients can be developed from. Therefore, it will be the first piece that is developed. The server development in the following order:

1. Camera Pose(Translation, Rotation) implementation
2. Playback and recording control
3. Camera control - selection, creation, settings
4. Camera stream

### 4.3.2 Mobile Client Application
Towards the end of the server being implemented, the Tango application development will begin. The overlap will allow me to test functionality of the Maya server. While most of the processing is in the Maya server, the mobile device still includes some important calculation. Therefore, in order to prioritize the most important, the Tango application will be developed with the following:

1. Camera Pose data stream
2. Camera View - camera and playback controls
3. Menu View - connection, settings

## 4.4 Schedule
This section provides schedule information for Looking Glass.

### 4.4.1 GANTT Chart
[Project GANTT Chart](http://cbillingham.github.io/looking-glass/gantt)

### 4.4.2 Task/Resource Table
<table cellpadding=10>
    <tr>
        <td align="justify"><strong>Task</strong></td>
        <td align="justify"><strong>Resource</strong></td>
    </tr>
    <tr>
        <td>Initial Planning</td>
        <td>Sublime Text, Pivotal Tracker</td>
    </tr>
    <tr>
        <td>Dependency Research</td>
        <td>Github, Maya API, Sublime Text, Project Tango</td>
    </tr>
    <tr>
        <td>Server Planning</td>
        <td>Github, Maya API, Sublime Text</td>
    </tr>
    <tr>
        <td>Server Implementation</td>
        <td>Github, Maya API, Python, C++, Flask, flask-socketio, Sublime Text</td>
    </tr>
    <tr>
        <td>Mobile Application</td>
        <td>Java, Android Studio, Tango SDK Library</td>
    </tr>
    <tr>
        <td>Views</td>
        <td>Java, Android Studio</td>
    </tr>
    <tr>
        <td>Final Delivery</td>
        <td>Github</td>
    </tr>
</table>