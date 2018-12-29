    Author:	Toshihiro Kamiya
    Created:	2008/May/14
    Last-Modified:	2009/April/8
    Contact:	info@ccfinder.net
    Copyright:	2005-2009 ( C ) Toshihiro Kamiya. All rights reserved.

Prerequestie
Ubuntu 8.10

Use apt-get to install required libraries and change default Java VM if needed.

    $sudo apt-get install sun-java6-bin

    $sudo apt-get install libswt3.2-gtk-java

    $sudo apt-get install libboost-thread1.35.0

In order to check the default Java VM,

    $sudo update-alternatives --config java ( Select /usr/lib/jvm/java-6-sun/jre/bin/java, when two or more JavaVMs are installed. )

Install

    Make install directory (whose name may not include space or Japanese chars), and unzip ccfx-ubuntu-i386-XXXX.zip with unzip passward.

    $unzip ccfx-ubuntu-i386-XXXX.zip

    Put a license key file (licensedata.eml or licdata.bin) in the /bin of install directory. (License key file can be obtained from http://www.ccfinder.net/userregistration.html .)

Try to run /bin/gemx.bat, in order to invoke GemX, the GUI front end of CCFinderX.
images/ubuntuet.png
Uninstall

Remove the install directory.
