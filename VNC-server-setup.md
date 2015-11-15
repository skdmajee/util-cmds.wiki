Creates a quick vnc server running on ubuntu (virtual box environment).

Before you begin.
  * Make your interface routable for easy access 
       Set Bridged Adapter 
  * Install vncserver

Use the following xstartup
```
     #!/bin/bash  
     xrdb $HOME/.Xresources  
     startxfce4 &
```
Once this is setup create a small script as below. Notice that geometry here is optimized for my laptop.
For larger screen prefer to use 1600x1200 

```
    #!/bin/bash
    vncserver -kill :1
    vncserver -geometry 1440x900
```
