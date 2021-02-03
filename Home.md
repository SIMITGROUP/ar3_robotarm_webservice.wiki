Welcome to the ar3_robotarm_webservice wiki!
This project implemented restful api for all robot movement. You just need to call below api with suitable parameter the motor will move by itself.

Example of execution of `/help`, you can browse to `http://localhost:5000/help`, (if you changed your environment, the hostname and port may diff)



# Fetch info
---
This section move or read the robot arm in real time
Command | Description | Status
--- | --- | -- 
/help | provide some help in string | dummy
/info	| get list of available information (not actual value)  | only show 6 joints step and deg, and verify is there arduino and teensy connected
/info/arduino | get all pin data type, labels, and value | future
/info/arduino/__pin__ | get arduino pin __n__ value (pin label or pin no, refer setting section), either true/false, or number |  future
/info/raspberrypi | get all pin data type, labels, and value |  future
/inf/raspberrypi/__pin__ | if use raspberry pi, get pi pin __n__ value (pin label or pin no, refer setting section), some pin is true/false, some pin is number |  future

# Robot Calibration 
Command | Description | Status
--- | --- | -- 
/calibrate | help/guide on how to use this | dummy
/calibrate/all | calibrate all joint in ARCS, it work different with ARCS, use it shall standby your hand for Emergency Stop | yes
/calibrate/setrest | set current joint current position as rest position (useful when first run) | yes
/calibrate/j1 | calibrate all J1 only | yes
/calibrate/j2 | same as above with J2 | yes 
/calibrate/j3 | same as above with J3 | yes
/calibrate/j4 | same as above with J4 | yes
/calibrate/j5 | same as above with J5 | yes
/calibrate/j6 | same as above with J6 | yes
/calibratetrack/t1 | calibrate travel track t1, as official ARCS it only set track mm = 0 | yes (AR3 only support 1 track)
/movetorestposition | move arm into rest position | yes


# Move Motors
Command | Description | Status
--- | --- | -- 
/servo | provide list of available servo in system | dummy
/servo/__servoname__?value=__value__ | __servoname__  is servo label defined by variable `servosetting` in `include/armparameters.py`. __value__ either is integer 0-180, or string base on position name defined in the same file (example: open=90, close =165)  | yes and tried 1 servo only
/move_j | provide guide how to use this api | dummy
/move_j/j1?movetype=__type__&degree=__n__ | depends movetype = 'absolute/move', put J1 into __n__ or rorate __n__  degree | yes
/move_j/j2?movetype=__type__&degree=__n__ | same as above with J2 | yes
/move_j/j3?movetype=__type__&degree=__n__ | same as above with J3 | yes
/move_j/j4?movetype=__type__&degree=__n__ | same as above with J4 | yes
/move_j/j5?movetype=__type__&degree=__n__ | same as above with J5 | yes
/move_j/j6?movetype=__type__&degree=__n__ | same as above with J6 | yes
/movetrack | provide guidance move travel track into spefic mm | dummy
/movetrack/t1?mm=__n__&movetype=__type__ | move t1 to absolute __n__ mm or move __n__ mm depends movetype = absolute/move. t1 can change to others name in `arrparameters.py` | yes
/getposition | get whole arm position url format |
/setposition?j1=10&j2=10&j3=10&j4=10&j5=10&j6=10&t1=20&gripper1=20|put arm position as given argument, it is fast way to move multiple joint, change servo and travel track distance in time | 

# Linear Movement (Future)
I not yet plan how to do linear movement yet
Command | Description | Status
--- | --- | -- 
/move_l | provide guidance on how to use linear movement | 
/move_l/x?value=__n__ | linear move gripper into axis X in value __n__ mm | 
/move_l/y?value=__n__ | linear move gripper into axis Y in value __n__ mm | 
/move_l/z?value=__n__ | linear move gripper into axis Z in value __n__ mm | 
/move_l/w?value=__n__ | linear move gripper into axis W in value __n__ mm | 
/move_l/p?value=__n__ | linear move gripper into axis P in value __n__ mm | 
/move_l/r?value=__n__ | linear move gripper into axis R in value __n__ mm | 


# Setting Function (Future)
Here allow us store some setting so our program more user friendly. At the moment we don't provide setting in Teensy. We only allow access io pin at Arduino or Raspberry PI (If you use Pi instead of computer)
Command | Description | Status
| --- | --- | -- |
/setting | List available setting type | 
/setting/changepinlabel | show available type of board and pin to change | 
/setting/changepinlabel?device=arduino&pin=__pin__&label=__str__ | label arduino pin __n__ as label __str__. So that afterward we can give more user friendly name to assign value  | 
/setting/changepinlabel?device=raspberrypi&pin=__pin__&label=__str__ | same as above, for raspberry pi GPIO pin | 
/setting/changeservonol?device=arduino&pin=__pin__&servolabel=__servolabel__ | label arduino pin __n__ as servo no  __servolabel__. So that afterward we can give more user friendly name to assign value | 
/setting/changeservono?device=raspberrypi&pin=__pin__&servolabel=__servolabel__ | same as above, for raspberry pi GPIO pin. | 
