These instructions cover connecting gamepads to the Linux operating system. These have been tested with Ubuntu, but the provided solutions should work for any distro that has a package manager or has access to the relevant solution.

In general, the [Archlinux Gamepad Wiki](https://wiki.archlinux.org/index.php/Gamepad) does a good job of documenting installation instructions. If those instructions don't work, try the ones below.

### Dualshock 4 (Playstation 4)

The `ds4drv` project is a great solution for connecting a DS4 to Linux. It requires Python and the usage of 'pip', Python's package manager. The installation instructions are well documented [in the repo](https://github.com/chrippa/ds4drv).

On certain versions of Ubuntu, a `Errno 22` error is thrown. [This thread](https://github.com/chrippa/ds4drv/issues/66#issuecomment-189875102) details a workaround.

### Dualshock 3 / Sixaxis (Playstation 3)

There are [community instructions](https://help.ubuntu.com/community/Sixaxis) for using Sixaxis and Dualshock 3 controllers with Linux, wired or through bluetooth.

### Xbox 360

`xboxdrv` is a package available for connecting Xbox 360 controllers to Linux. This tutorial is for PS3 controllers but it works with either. http://danielj.se/2013/04/26/how-to-get-your-playstation-3-dualshock-3-sixaxis-controller-to-work-on-linux/

### Gamecube

These instructions assume usage of the Official Wii-U Gamecube controller, other Gamecube (GC) controllers should work though.

`wii-u-gc-adapter` is a repo, found [here](https://github.com/ToadKing/wii-u-gc-adapter), written in C that allows Linux to connect to official GC controllers. The instructions aren't as explicit as they suggest so following the steps below exactly should get it working.

```

//Install libusb-dev if its not already installed
sudo apt-get install libusb-dev

//Clone down the repo
git clone git@github.com:ToadKing/wii-u-gc-adapter.git

//Navigate into the repo
cd wii-u-gc-adapter/

//Run the 'make' command
make

//Run the binary
sudo ./wii-u-gc-adapter

//Controller should be usable now! Test with 'evtest'
evtest
```

##### Giving access to the browser
By default, the root user is the only one allowed to access the device. Your current user needs access so the browser can read from the controller. Follow the instructions on this [Archlinux Wiki page](https://wiki.archlinux.org/index.php/Gamepad#Nintendo_Gamecube_Controller) to do that.

##### Disabling joystick controlling the mouse
Also by default, joysticks in Linux take control of the mouse. Disable this by following the instructions on these pages:
* [Disable Joystick From Controlling Mouse, Archlinux Wiki](https://wiki.archlinux.org/index.php/Gamepad#Disable_Joystick_From_Controlling_Mouse)
* [Stop joystick controlling mouse, Archlinux Forums](https://bbs.archlinux.org/viewtopic.php?id=119421)

Another helpful thread:
* http://ubuntuforums.org/showthread.php?t=2266808&p=13384066#post13384066