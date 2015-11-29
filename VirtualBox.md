

# VirtualBox Guest addition:

For whatever reason the guest addition CD simply does not work easily. So here is what I ended up doing.

1. Find the version of virtual box
1. Download appropriate guest addition ISO from this site. Mine was 5.0.10 so this is the site,
http://download.virtualbox.org/virtualbox/5.0.10/ VBoxGuestAdditions_5.0.10.iso   
1. Now you have to add this ISO to storage path. 
Setting -> Storage ->controller:Sata (add the ISO now)
1. Now go to the guest and mount this
   ```sudo mount /dev/sr0/ /media/cdrom```
1. Now it is time to install the gues addition. 
```
cd /media/cdrom
sudo ./VBoxLinuxAdditions.run
```
1. Now mount the Host filesystem. 
     Settings->shared Folders (add new) Name is xyz
1. Mount this
```
mkdir -p /mnt/xyz
sudo mount -t vboxsf -o UID=$UID,gid=$(id -g) yz /mnt/xyz
```
# Useful Links.
https://help.ubuntu.com/community/VirtualBox/SharedFolders
