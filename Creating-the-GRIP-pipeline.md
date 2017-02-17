# Creating the GRIP pipeline

GRIP is well documented, with guides available from both FIRST and WPI:
* [[2017 FRC Control System / Vision Processing / GRIP / Introduction to GRIP |http://wpilib.screenstepslive.com/s/4485/m/24194/l/463566-introduction-to-grip]]
* [[2017 FRC Control System / Vision Processing / GRIP / Processing images from the 2017 FRC Game |http://wpilib.screenstepslive.com/s/4485/m/24194/l/683625-processing-images-from-the-2017-frc-game]]
* [[GRIP README.md|https://github.com/WPIRoboticsProjects/GRIP/blob/master/README.md]]
* [[GRIP source code on GitHub|https://github.com/WPIRoboticsProjects/GRIP/]] (The ultimate documentation)

To get started, experiment with a GRIP vision processing pipeline:
* Install GRIP on a desktop or laptop computer
* Download previously captured images to process with GRIP
  * [[2017 sample images |https://usfirst.collab.net/sf/frs/do/viewRelease/projects.wpilib/frs.sample_programs.2017_c_java_vision_sample]] from FIRST
* Use the GRIP documentation mentioned above to create an initial vision processing pipeline
* The last steps should be to find or filter contours

The next step is to test your pipeline with live input from a webcam:
* Complete the [[Intel Galileo setup]] steps
* Connect an ethernet cable between your laptop and the Galileo and power it up
* Attach a webcam to a USB port on the Galileo
* Mount a light ring or flashlight next to the webcam
* Log into the Galileo
* Start the video streaming server in the background
  * mjpg-streamer ... &
* On the laptop, switch your GRIP input to the video stream
  * Type: Network camera
  * URL: http://galileo.local:1181/?action=stream
* On the Galileo, adjust the webcam exposure until the target stands out but isn't washed out to a solid white
  * v4l2-ctl -L
  * v4l2-ctl -c ...
  * v4l2-ctl -c ... 156

When the pipeline is working correctly, export automatically-generated C++ source code:
* On the GRIP "Tools" menu, choose "?"

