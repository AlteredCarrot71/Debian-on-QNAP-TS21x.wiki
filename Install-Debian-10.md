### Disclaimer

This page is a description of installing Debian 10 into QNAP-TS21x device.  
This page is a nearly complete copy of [Martin Milchmayr's original page](http://www.cyrius.com/debian/kirkwood/qnap/ts-219/install/), the only purpose to republish it here is that to collect all of the required informations into one place.

### Before install
The best way to do it is that you make a backup from your existing data, and pull out your existing hard drive(s) from your NAS. For better performance, it is highly recommended that you put an SSD first, and a spinning drive with much higher capacity second.  
When you put an SSD into NAS, you need to initialize it with Qfinder Pro. It installs the QTS into the drive, and initialize the environment. After this, You don't need to install any applications from QNAP Store.  
Please setup any file sharing in QTS.

### Making backup of flash partitions
Login to your NAS with SSH, and issue the following commands:  
```
cd <your shared folder's full path>  
cat /dev/mtdblock0 > mtd0  
cat /dev/mtdblock1 > mtd1  
cat /dev/mtdblock2 > mtd2  
cat /dev/mtdblock3 > mtd3  
cat /dev/mtdblock4 > mtd4
cat /dev/mtdblock5 > mtd5
```
And finally backup this files with your desktop.

### Download and flash the Debian installer
Issue this commands to download the Debian installer and reboot the machine:
```mkdir /tmp/debian
cd /tmp/debian
busybox wget http://ftp.debian.org/debian/dists/buster/main/installer-armel/current/images/kirkwood/network-console/qnap/ts-21x/initrd
busybox wget http://ftp.debian.org/debian/dists/buster/main/installer-armel/current/images/kirkwood/network-console/qnap/ts-21x/kernel-6281
busybox wget http://ftp.debian.org/debian/dists/buster/main/installer-armel/current/images/kirkwood/network-console/qnap/ts-21x/kernel-6282
busybox wget http://ftp.debian.org/debian/dists/buster/main/installer-armel/current/images/kirkwood/network-console/qnap/ts-21x/flash-debian
busybox wget http://ftp.debian.org/debian/dists/buster/main/installer-armel/current/images/kirkwood/network-console/qnap/ts-21x/model
sh flash-debian
reboot
```
After the reboot, the Debian installer will start automatically.

### Installing Debian
Please note that files may be deleted during the installation of Debian!  
The Debian installer is the same, than what we're used to on desktops.  
Login into your NAS with SSH as user `installer` with the password `install`.  
The installation itself should be pretty standard and you can follow the [installation guide](http://www.debian.org/releases/buster/armel/).

