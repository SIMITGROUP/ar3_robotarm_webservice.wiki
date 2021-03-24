# Introduction
Robot ARM is useless if we can't instruct it to repeat task according our requirement. There is 2 approach to program Robot ARM:
1. Call multiple restful api services sequentially, it is easy but can't perform complex algorithm. Example of routines using `bash`:
```
#!/bin/bash
curl http://127.0.0.1:5000//move_j/j1?degree=-20&movetype=move
curl http://127.0.0.1:5000//move_j/j2?degree=10&movetype=move
curl http://127.0.0.1:5000/servo/gripper1?degree=90
```

2. Store movement instruction in json format:
```
{

}
```