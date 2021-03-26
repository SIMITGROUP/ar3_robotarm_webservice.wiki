# Introduction
Robot ARM is useless if we can't instruct it to repeat task according our requirement. There is 2 approach to program Robot ARM:
1. Call multiple restful api services sequentially remotely or locally, it is easy but can't perform complex algorithm. Below example using `bash`:
```
#!/bin/bash
curl http://127.0.0.1:5000//move_j/j1?degree=-20&movetype=move
curl http://127.0.0.1:5000//move_j/j2?degree=10&movetype=move
curl http://127.0.0.1:5000/servo/gripper1?degree=90
```
You can use php/java/javascript/python and etc to control the arm as long as you can reach the web service. However the response rely on every http request, and it is hard to perform dynamic movement according I/O detected by local sensors

2. More comprehensive approach which allow robot arm perform dynamic action is using build in routine. The routine stored as json file inside folder `routine`, in repository come with `routine/routines1.json`. You shall match file name and attribute `name` in json content (remove extension). Example:
```
{
  "name": "routine1",
  "description": "it keep repeat between 2 position and play the track and servo",
  "variables": {
    "@trackhomeposition@": 10,
    "@j4home@": 0,
    "@para1@": "data1",
    "$para2$": 2,
    "@runcount@": 0,
    "@runcounttxt@": "",
    "@parastring@": ""
  },
  "routines": {
      "main": [
         { "type": "math",  "varname":"@runcount@","formula": " @runcount@ + 1" },
         { "type": "appendstring", "varname": "@parastring@","formula" : ["para1 = ","@para1@",", para2 = ","$para2$"] },
         { "type": "appendstring", "@runcounttxt@": ["AR3 back to home ","@runcount@"," times"] },
         { "type":"movejoint", "movetype":"absolute", "values": {"j1": 0,  "j2": 0, "j3": 0, "j4": "@j4home@", "j5": 0, "j6": 0 } },
         { "type":"movejoint", "movetype":"move","values": {"j1": -10,  "j2": 0, "j3": 0, "j4": 0, "j5": 0, "j6": 0 } },
         { "type":"movejoint", "movetype":"move","values": {"j1": 10,  "j2": 0, "j3": 0, "j4": 0, "j5": 0, "j6": 0 } },
         { "type":"call","subroutines":["opengripper1","settrackhome"]}
      ],
      "opengripper1": [
          {"type":"moveservo", "movetype":"absolute","values":{ "servo1": 0 } },
          {"type":"moveservo", "movetype":"move","values":{ "servo1": 10 } },
          {"type":"moveservo", "movetype":"move","values":{ "servo1": -10 } }
      ],
      "settrackhome": [
          {"type":"movetrack", "movetype":"absolute","values":{ "t1": 0 } },
          {"type":"movetrack", "movetype":"move","values":{ "t1": 10 } },
          {"type":"movetrack", "movetype":"move","values":{ "t1": -10 } }
      ],
      "othersubroutine": [
          {"type":"movelinear", "values":{"x": 30,"y": 20,"z": 20 }},
          {"type":"io","pin": 30,"type": "read/write","pintype": "analog/digital","storein": "@para2@"},
          {"type": "if",  "@para2@=1": ["main"], "@para2@ != 1": ["settrackhome"]},
          {"type": "callroutine", "routines": { "routine1":{"@para1@": "my sample string from parent", "@j4home@": 20}}}
      ]
  }
}
```
Routine will execute subroutine `main`, in example above `main` call another subroutine `opengripper1`, `settrackhome`. `othersubroutine` will not execute, it just display as sample for your reference. Others is just straight forward and the example tell you what is happening 