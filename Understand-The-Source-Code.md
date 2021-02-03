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