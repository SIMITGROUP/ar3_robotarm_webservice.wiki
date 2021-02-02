Welcome to the ar3_robotarm_webservice wiki!
This project implemented restful api for all robot movement. You just need to call below api with suitable parameter the motor will move by itself.

Example of execution of `/help`, you can browse to `http://localhost:5000/help`, (if you changed your environment, the hostname and port may diff)



# General Testing
---
This section move or read the robot arm in real time
Command | Description | Status
--- | --- | -- 
/help | provide some help in string | dummy
/info	| get list of available information (not actual value)  | only show 6 joints step and deg
/info/all | loop for all motor, digital io and return data |
/info/j1 | get J1 encoder value, and hardware configuration like motor type, current and etc | 
/info/j2 | same as above with J2 | 
/info/j3 | same as above with J3 | 
/info/j4 | same as above with J4 | 
/info/j5 | same as above with J5 | 
/info/j6 | same as above with J6 | 
/info/t1 | same as above with with travel rail (if in use) | 
/info/arduino | get all pin data type, labels, and value | 
/info/arduino/__pin__ | get arduino pin __n__ value (pin label or pin no, refer setting section), either true/false, or number | 
/info/raspberrypi | get all pin data type, labels, and value | 
/inf/raspberrypi/__pin__ | if use raspberry pi, get pi pin __n__ value (pin label or pin no, refer setting section), some pin is true/false, some pin is number | 
/servo | provide list of available servo in system | dummy
/servo/__servo__?degree=__degree__ | __servo__  is servo label defined in setting. if no degree provide will TRY return servo position, else will set servo position (within 0-180 degree). Servo position won't accurate cause we assume our servo motor no feedback pin  | only 1st servo work
/move_j | provide guide how to use this api | dummy
/move_j/j1?degree=__n__ | rotate J1 into __n__ degree | yes, but still allow over limit
/move_j/j2?degree=__n__ | same as above with J2 | yes, but still allow over limit
/move_j/j3?degree=__n__ | same as above with J3 | yes, but still allow over limit
/move_j/j4?degree=__n__ | same as above with J4 | yes, but still allow over limit
/move_j/j5?degree=__n__ | same as above with J5 | yes, but still allow over limit
/move_j/j6?degree=__n__ | same as above with J6 | yes, but still allow over limit
/move_j/t1?value=__n__  |  same as above with travel rail (it maybe not make sense and will remove it) |
/move_l | provide guidance on how to use linear movement | 
/move_l/x?value=__n__ | linear move gripper into axis X in value __n__ mm | 
/move_l/y?value=__n__ | linear move gripper into axis Y in value __n__ mm | 
/move_l/z?value=__n__ | linear move gripper into axis Z in value __n__ mm | 
/move_l/w?value=__n__ | linear move gripper into axis W in value __n__ mm | 
/move_l/p?value=__n__ | linear move gripper into axis P in value __n__ mm | 
/move_l/r?value=__n__ | linear move gripper into axis R in value __n__ mm | 
/movetrack | provide guidance move travel track into spefic mm | 
/movetrack/t1?value=__n__ | move T1 __n__ mm | 
/write | provide facilities to write io value into  arduino and raspberry pi | 
/write/arduino | provide guidance | 
/write/arduino/__pin__?value=__n__ |  write __n__ into  specifc __pin__ (Pin no or pin label, refer setting section) for arduino | 
/write/raspberrypi |  provide guidance | 
/write/raspberrypi/__pin__?value=__n__ |  write __n__ into  specifc __pin__ (Pin no or pin label,refer setting section) for raspberry pi | 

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
/calibrate/t1 | calibrate travel trail, however now ar3 no limit switch yet... | 
/movetorestposition | move arm into rest position | breaked, need fix



# Setting	
Here allow us store some setting so our program more user friendly. At the moment we don't provide setting in Teensy. We only allow access io pin at Arduino or Raspberry PI (If you use Pi instead of computer)
Command | Description | Status
| --- | --- | -- |
/setting | List available setting type | 
/setting/changepinlabel | show available type of board and pin to change | 
/setting/changepinlabel?device=arduino&pin=__pin__&label=__str__ | label arduino pin __n__ as label __str__. So that afterward we can give more user friendly name to assign value  | 
/setting/changepinlabel?device=raspberrypi&pin=__pin__&label=__str__ | same as above, for raspberry pi GPIO pin | 
/setting/changeservonol?device=arduino&pin=__pin__&servolabel=__servolabel__ | label arduino pin __n__ as servo no  __servolabel__. So that afterward we can give more user friendly name to assign value | 
/setting/changeservono?device=raspberrypi&pin=__pin__&servolabel=__servolabel__ | same as above, for raspberry pi GPIO pin. | 

# training section
Command | Description | Status
| --- | --- | -- |
/program | provide list of program name | 
/program/__name__ | use program __name__, it list current program steps | 
/program/__name__/run?row=<int> | run program name, start from which row, empty will follow default (line 1) | 
/program/__name__/add  | function to add step into program | 
/program/__name__/add/armposition?row=n | add current arm position into program, insert into row n. 0 =first, empty = last, return latest program list | 
/program/__name__/add/wait?value=<int>&row=n | hold how many second | 
/program/__name__/add/positionstring?str=<string>&row=n | add absolute arm position into program | 
/program/__name__/add/write/raspberrypi?pin=x&value=<int>&row=n | write signal into io pin | 
/program/__name__/add/write/arduino?pin=x&value=<int>&row=n | write signal into io pin | 
/program/__name__/delete?row=n | remove row n. 0 =first, empty = last, return latest program list


