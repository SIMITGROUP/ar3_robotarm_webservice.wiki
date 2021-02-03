If you wish to make some changes in this web service, you need to understand how it work.

# Files Structure
```
/-
 |-route.py # manage incoming traffic and map to specific function in function.py
 |-function.py #maintain logical operation, it won't directly access into physical device IO/variables to avoid break something
 |-images #no use at the moment
 |-program #no use at the moment, hope future web service allow user customise own movement routine, and store here
 |-tools/*.sh # store all the sh executable file for mac/linux users. It allow us auto QC, or become alternative training method to AR3
 |-include/-
           |- armparameters.py # keep all permanent parameter, like max/min degree, stepper motor limit, rest positions degree and etc
           |- calculation.py # i plan future linear movement will store all calculation inside here. to avoid messy in main programming file
           |- database.py # reserve future we store some runtime values into database, now this web service after quit some data just gone, like current travel track position (no encoder)
           |- Hardware.py # code using OOP, so capital file. The actual hardware execution control by here
           |- log.py # simple log function to console output. nothing much 
           |- setting.py # no use at the moment, may not need this
           |- values.py # i define some important run time variable here. It give default value, when program execute it all change in memory. However, it is good if you want to know the pattern of data
```


# Program New Web Service
All webservice we return in json data format. You need to ensure your output match the pattern to maintain consistency. 

**you shall make sure when you run your service, your hand standby at emergency stop button, so you can e-stop it to prevent break something**

1. Edit `route.py`, add something similar as below:
```
@app.route('/myaction/<jointname>')
def myaction(jointname):
    result = f.runMyAction(jointname)
    #do something you want
    return result  
```
2. Edit `function.py`, add `runMyAction`:
```
# add your function at bottom of code
def runMyAction(jointname):
    #do what you want to do, like
    rotateJoint("J1",0,"absolute")
    rotateJoint("J2",10,"move")
    moveTrack("t1", 20, "move"):
    # you can access hardware layer like below too
    hardware.goAllJointLimit([1,1,0,0,0,0])
    return log.getMsg("OK","Done")
```
3. quit and restart your flask, then you can try browse to `http://localhost:5000/myaction`