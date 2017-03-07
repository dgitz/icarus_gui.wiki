#Introduction
The ICARUS Diagnostics GUI is designed to provide Diagnostics information about the ICARUS System.  Additionally it has has some support for Remote Control.

The program is a Qt application that is designed to run on either a Linux laptop or an Android tablet.  All communication to the ICARUS system is through UDP Multicast traffic, hardcoded to: 239.255.43.21:45454 (send and receive).

The GUI is split into several Tabs:

#Diagnostics
This tab is the feature of this program.  It is split into 2 sections, a Message Viewer and a Device Status Tree.

#Resources
Not currently implemented.

#Remote Control
This tab is used to send Remote Control commands to the ICARUS System.  Due to the currently in-use Tablet not being able to support multi-touch, this tab will be superseded by the [DriverStation](https://github.com/dgitz/DriverStation/wiki).

#Arm
This tab consists o
