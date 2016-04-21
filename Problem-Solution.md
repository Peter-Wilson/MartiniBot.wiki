#Problem: 

The problem task that this robot was designed to solve is when a person want a drink or food but does not want or is not able to retrieve it themselves. Potentially, a solution to this problem could be used to deliver all manners of payloads. 

This problem, from the eyes (rangefinders) of a robotic solution, is locating and moving towards a specific and unknown point without having any prior knowledge of the surrounding area aside from some core assumptions. 

#Solution: 

The hardware on the robot itself includes an ultrasonic rangefinder, an XBee radio transceiver, 2 DC motors and wheels equipped with encoders, a Romeo arduino chip to control it all, and of course the appropriate amount of batteries to power it all. It utilizes the built in Motor controls of the Romeo to power the DC motors and has an AT tiny with the provided code to handle the distances from the encoders. These are all mounted on the robotics kit shell that was provided in the class. Since all the components wouldn't fit on the Romeo itself, we needed to add a couple other boards to host the extra items.

![Remote Schematic](https://github.com/Peter-Wilson/MartiniBot/blob/develop/Pictures/remote_schematic.png)
Remote Schematic

Similarly, the target remote is made of the same kind of ultrasonic rangefinder, the same kind of XBee radio transceiver, an AT mega arduino chip to control it, and a 9V battery as the power supply all contained within a clear plastic case to keep it together. The transmitter for the XBee radio as well as the Ultrasonic sensor need to be outside the box so special affordances was made in the arranging of the box so they would protrude out. The provided container had an opening at the top which we felt would be perfect for the ultrasonic sensor. That way, the controller could be handled like a remote, where the user could point the remote in the direction of the robot in an easy, comfortable way. Additionally, there was room at the bottom of the case with a small square opening. We used this to stick the antenna of the XBee radio so it was not contained in the case and could easily send information back and forth to the robot.

Our initial solution using this hardware was to use the 2 ultrasonic's on the devices to communicate with each other so that the robot could determine the distance to the target. Combining that and the distance traveled using the encoders, we could use trigonometry to determine the direction of the target. Once both the distance and direction were found, it was a simple matter of going to the target. Yet, since we're using ultrasonic's, we had to build our robot with the assumption that there would be no obstacles between it and a straight line to the target since the ultrasonic's could not read each other if there was one. 

The problem was then coordinating the ultrasonic's so that they triggered at the same time, at least roughly. That's where the XBees are used. The transceivers would be used to send a signal to notify the other of when to send/receive an ultrasonic pulse. The robot would send an activation signal to the remote and would then listen for a pulse from the remote. The XBees are also used to have the remote send the activation signal to the robot while it's in its idle state. 

However, we quickly discovered that even when using the XBees for timing, the ultrasonic's would still not determine an accurate distance between each other. Not only were the received readings inaccurate, but they were also erratic and inconsistent. Yet, we noticed that all the readings obtained using the 2 together were always less than the actual distance. With this, we rethought our solution. 

![robot schematic](https://github.com/Peter-Wilson/MartiniBot/blob/develop/Pictures/romeo_diagram.jpg)
Robot Schematic

The robot would spin so that it and its ultrasonic were facing a direction. Then, it would use the ultrasonic to take a number of readings in front of it to determine a baseline. Then, it sends a radio signal to the remote telling it to emit a series of non-stop pulses. The robot would then take another set of readings in the same direction and then send a stop radio signal to the remote. If the second set of readings had the same average of the first, the robot would rotate and try the next direction. But, if the robot was facing the target at the time of the second set of readings, the values and their average would be considerably smaller due to the interference given off by the target, which means that it's facing the target. 

Since the robot now has a general direction in which the target might be in and a rough approximation of the distance, all it needs to do is move forward. Because of the assumption of the unobstructed straight line, the robot can move forward with confidence. The robot will move half of the approximated distance, and if that movement/distance is small enough, the robot will know that it reached its target and will become idle to wait for its next target. Since the robot only receives a rough approximation of the direction, it may lose track of the target. When this happens, it simply begins its process of turning around until it locates the target again. 

Due to the Romeo's motor control ability to have a DC motor spin in reverse, it allows the robot to actually rotate on the spot rather than turn on a pivot. The encoders no longer become essential in our final solution, however they are still helpful in moving forward a calculated distance as well as controlling the turning angle of the robot. Neither of these parts are truly essential, but their use is recommended to solve other potential problems around the robot's movement (such as hitting a nearby wall while pivoting). 
