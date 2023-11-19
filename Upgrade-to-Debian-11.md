### Disclaimer

Because all version above Debian 10 needs more space in flash memory to holds linux kernel, there are two ways to achieve it:  
1. Arnaud Mouiche [created a script](https://github.com/amouiche/qnap_mtd_resize_for_bullseye), which resizes partitions to accommodate newer kernels. But the rollback to original firmware needs manual work for writing the backed up flash partitions.
2. Upgrade the Debian OS with keeping old linux kernel.  

We decided to follow the second option.

### Pinning the kernel image
If you don't do it before for your own purpose, you need to "pin" the kernel image, via apt.  
The "pin" means that apt tries to resolve an access path for a specific package from a given repository and priority.  

First of all, you need to be a `root` via `su -`.  

If you don't have a preferences file in `/etc/apt` folder, you need to create it:  
  
```
touch /etc/apt/preferences
```  
  
After that, open your favorite text editor (nano, vim, vi, etc.), and edit that file, and add these lines at the end:
```
Package: linux-image-marvell  
Pin: release n=buster  
Pin-Priority: 900
```
  
If you issue the `apt-cache policy linux-image-marvell` command, you should see similar like this:
```
linux-image-marvell:
  Installed: 4.19+105+deb10u16
  Candidate: 4.19+105+deb10u16
  Version table:
 *** 4.19+105+deb10u16 900
        500 http://deb.debian.org/debian buster/main armel Packages
        100 /var/lib/dpkg/status
```

### Update and upgrade current system
After the pinning process, you need to update your current setup with following commands:  
```
apt-get update 
apt-get upgrade -y
apt-get dist-upgrade -y
apt-get autoremove
apt-get autoclean
```

If you installed new packages, please restart your system:  
```
reboot
```

After the restarting the system, verify your current environment, with this:
```
lsb_release -a
``` 

You should see the following output:  
```
No LSB modules are available.
Distributor ID:	Debian
Description:	Debian GNU/Linux 10 (buster)
Release:	10
Codename:	buster
```

### Update repository
In the next, you need to update the Debian repository settings from
```
deb http://deb.debian.org/debian/ buster main
deb-src http://deb.debian.org/debian/ buster main

deb http://security.debian.org/debian-security buster/updates main
deb-src http://security.debian.org/debian-security buster/updates main
```

to

```
deb http://deb.debian.org/debian/ buster main

deb http://deb.debian.org/debian/ bullseye main
deb-src http://deb.debian.org/debian/ bullseye main

deb http://security.debian.org/debian-security bullseye-security main
deb-src http://security.debian.org/debian-security bullseye-security main
```

with your favorite text editor.

The first line needed for the pinned `linux-kernel-marvell` package, but the others will uses the bullseye repository.