1. ***How to change user passowrd***?
    - [changePassword](https://github.com/ROWAN-W/SummerProject/wiki/changePasswordGuide)
2. ***Why do the values of row and col print when changing the shell size?***
    - K8s java api does not support resizing the shell, so we use the linux command stty to resize the shell, since the front end uses xtermjs and websocket to implement the web shell. xtermjs prints all the information that goes through the socket. The user does not need to care.

3. ***Why did my deployment fail?***
     - The connection to K8s is broken
     - K8s cluster is malfunctioning
     - The resource already exists