### Disclaimer

Because all version above Debian 10 needs more space in flash memory to hold linux kernel, there are two ways to achieve it:  
1. Arnaud Mouiche [created a script](https://github.com/amouiche/qnap_mtd_resize_for_bullseye), which resizes partitions to accommodate newer kernels. But the rollback to original firmware needs manual work.
2. Upgrade the Debian OS with keeping old linux kernel.  

We decided to follow the second option.

You need root privileges to walk through the whole upgrade process, so please check that you could use `su -` command.

IMPORTANT!  
You need a working Debian 10 environment. The upgrade process doesn't work from other OSes (for eg.: factory default QTS).

### Pinning the kernel image
If you haven't done it before for your own purposes, you need to "pin" the kernel image, via apt.  
The "pin" means that apt tries to resolve an access path for a specific package from a given repository and priority.  

If you don't have a preferences file in `/etc/apt` folder, you need to create it:  
  
```
touch /etc/apt/preferences
```  
  
After that, open the file with your favorite text editor (nano, vim, vi, etc.), and add these lines at the end:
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

### Update repositories
In the next, you need to update the Debian repository settings in the `/etc/apt/sources.list` from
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

The first line is needed for the pinned `linux-kernel-marvell` package, but the others will uses the bullseye repository.

### Upgrade to Debian 11

At this point, your system is ready for the upgrade. You should do it with the following commands:  
```
apt-get update
apt-get upgrade --without-new-pkgs -y
apt-get full-upgrade -y
reboot
```

After the reboot, verfiy the upgrade with
```
lsb_release -a
```

You should see the following output:
```
No LSB modules are available.
Distributor ID: Debian
Description:    Debian GNU/Linux 11 (bullseye)
Release:        11
Codename:       bullseye
```

And cheking the pinned package with `apt-cache policy linux-image-marvell`, you should see similar, like this:
```
linux-image-marvell:
  Installed: 4.19+105+deb10u16
  Candidate: 4.19+105+deb10u16
  Version table:
     5.10.197-1 500
        500 http://deb.debian.org/debian bullseye/main armel Packages
     5.10.191-1 500
        500 http://security.debian.org/debian-security bullseye-security/main armel Packages
 *** 4.19+105+deb10u16 900
        500 http://deb.debian.org/debian buster/main armel Packages
        100 /var/lib/dpkg/status
```

You're done :)