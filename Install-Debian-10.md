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

### Download and flash the Debian installer


### Installing Debian
Please note that files may deleted during the installation if Debian!

