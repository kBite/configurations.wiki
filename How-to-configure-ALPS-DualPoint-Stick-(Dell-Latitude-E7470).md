# How to configure ALPS DualPoint Stick (Dell Latitude E7470)

In this guide I will cover configuration of the ALPS DualPoint Stick which is used mostly by Dell notebooks.

There are some limitations to this guide: Suggested values are solely tested with **Dell Latitude E7470** running **Ubuntu 16.04** with **xf86-input-evdev** [[1](https://en.wikipedia.org/wiki/Evdev)]. Also I won't go into depth. I will mostly link to references so you can read them yourself and adjust your configuration accordingly.  

At first you have to check which input driver is installed. Ubuntu ships **xf86-input-evdev** as **xserver-xorg-input-evdev** and **xserver-xorg-input-evdev-hwe-16.04**.

    # dpkg -l | grep xserver-xorg-input-evdev
    ii  xserver-xorg-input-evdev-hwe-16.04         1:2.10.2-1ubu...

Next step is to get the DualPoint Stick's id:

    # xinput list
    ...
    ⎜   ↳ AlpsPS/2 ALPS DualPoint Stick           	id=13	[slave  pointer  (2)]
    ...

Now we can list it's values.

    # xinput list-props 13
    Device 'AlpsPS/2 ALPS DualPoint Stick':
        ...
        Device Accel Profile (266):	0
        Device Accel Constant Deceleration (267):	1.000000
        Device Accel Adaptive Deceleration (268):	1.000000
        Device Accel Velocity Scaling (269):	10.000000
        ...

These are the four values we will configure. Regarding their effect see [[2](https://www.x.org/wiki/Development/Documentation/PointerAcceleration/)]. In [[3](https://gist.github.com/kBite/d7cdab6adf3ce3e13b1250831372d26d)] I share a short bash script to set these values at runtime. It will come handy when you want to adjust the values to your own needs.

    # usage:        set_xinput_alps-e7470.sh [266] [267] [268] [269]
    # example: bash set_xinput_alps-e7470.sh 6     5     20    1

To make this configuration persistent we will create a new file:

    # vim /usr/share/X11/xorg.conf.d/12-evdev-trackpoint-speed.conf
    Section "InputClass"
        Identifier	"trackpoint tweaked catchall"
        MatchIsPointer	"true"
        MatchProduct	"DualPoint Stick"
        MatchDevicePath	"/dev/input/event*"
        Option	"AccelerationProfile"	"6"
        Option	"ConstantDeceleration"	"5"
        Option	"AdaptiveDeceleration"	"20
        Option	"VelocityScale"		"1"
        Option	"EmulateWheelInertia"	"40"
    EndSection

Last option additionally adjusts scrolling speed [[4](https://www.x.org/archive/X11R7.5/doc/man/man4/evdev.4.html)]. Just leave it out if you like current scrolling.

# Sources
* [1] https://en.wikipedia.org/wiki/Evdev
* [2] https://www.x.org/wiki/Development/Documentation/PointerAcceleration/
* [3] https://gist.github.com/kBite/d7cdab6adf3ce3e13b1250831372d26d
* [4] https://www.x.org/archive/X11R7.5/doc/man/man4/evdev.4.html

# Further Readings
* libinput
  * https://bugs.freedesktop.org/show_bug.cgi?id=91369