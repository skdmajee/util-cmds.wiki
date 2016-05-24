This is place I intend to write down useful docker commands and install instruction that I seem to forget every so often. 

# Installation

Use 1.9.1 and beyond from now on. 
```
  curl -sSL https://test.docker.com|sh
```

# Commands

remove all unwanted and annoying none images.
'''
sudo docker rmi -f $(docker images | grep "<none>"|awk '{print $3}')
'''

Now lets say i want to remove all versions of busybox, which is a easier version of the above command.
'''
sudo docker rmi -f $(docker images | grep "busybox"|awk '{print $3}')
'''

