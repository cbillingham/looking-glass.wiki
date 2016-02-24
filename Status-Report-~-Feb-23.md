## Status Report

**Cameron Billingham**  
**Project: Maya Camera Capture**  
**February 23, 2016**  

###Accomplishments
* Got Tango calibrated and running demos
* Tested Tango position tracking ability with Tango Explorer and Calibrator
* Set up gyroscope querying on iOS project
* Begin testing Maya commandport buffer with multiple commands

###Scheduled Tasks
* Build and run tests on commandport buffer to test latency over network
* Set up iOS app to display gyroscope and position information on application
* Set up Tango hello world project
* Connect device applications to commandport

###Problems/Concerns
* Exporting Maya camera view to video stream
  * Rendering OpenGL context to h264 stream
* Getting responses from commandport asynchronously