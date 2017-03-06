##Here are the steps to run the auv code from scratch.
1. SSH- 
        
        * Open a terminal(or multiple if you need).

        * run the command `$ ssh -X auviitk@varun.local`

        * enter the password.

        *(If error is prompted- try with a shorter LAN cable first and then repeat the above steps.)
2.Run `$ roscore`.
3. Arduino- 

        * To upload the code on arduino - open the sketchbook and select the "new_arduino" and upload it.
        
        * run the rosserial node `$rosrun rosserial_python serial_node.py /dev/arduino`.

        * Note that if you want to make any change in the arduino node, first close the rosserial node,
          then upload the updated arduino code, and then run the rosserial node again.
4. Thuster testing-
		
		* to run the forward/sideward/upward thrusters run the following commands-
		* First, make sure that the rosserial node is running.
		* Then run `rostopic pub /pwm/forward std_msgs/Int32 -- <pwm_value>`.
		* Similarly for sideward and upward replace forward with sideward or upward respectively in the above command.
		* To stop the thruster break from the command by pressing Ctrl+C and then run the above command with 0 pwm value.
5. Testing the Camera- 
		* 
6. Running Motion Library