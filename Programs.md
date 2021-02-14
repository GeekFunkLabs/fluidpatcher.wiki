This repository includes several programs as Python scripts that let you use FluidPatcher on different setups/platforms. 

_Squishbox.py_ runs on a Raspberry Pi with an added character LCD and a couple of buttons for switching patches and changing settings. _Headlesspi.py_ also runs on a Pi, but without a screen or buttons or any extra hardware - you instead switch patches by sending control change messages with the buttons on your controller. It's useful for trying out the software or building a sound module on the super-cheap.

_Fluidpatcher.pyw_ is a desktop (GUI) program that should work on any platform (Windows, Linux, MacOS) where Python 3 and FluidSynth can be installed. It's also useful for trying out the software or as a standalone software synth, but it can also connect to a Pi running _squishbox.py_ or _headlesspi.py_ and control it and manage patches and banks, acting as a more versatile/user-friendly patch editor/tester.

## fluidpatcher.pyw

### Setup
Install [Python 3](https://python.org) if you don't already have it. The _pip_ utility is used to install additional needed Python packages. On systems with both Python 2 and 3 installed, you may need to specify `python3` and `pip3` in the commands below. FluidSynth must also be installed - you can follow these directions, or see the FluidSynth wiki on [building from source](https://github.com/FluidSynth/fluidsynth/wiki/BuildingWithCMake) for the latest version.

#### Windows
Download and install Python 3 from python.org - this includes _pip_. Enter the following at a command prompt (_Win+R_ and enter `cmd`) to install Python modules:
```
pip install oyaml wxpython mido python-rtmidi
```
Download the [latest build of FluidSynth](https://github.com/FluidSynth/fluidsynth/releases/latest) and put it in the same directory as FluidPatcher, or somewhere in your Windows _%PATH%_ variable. Get a copy of the _FluidGM_ soundfont and store it in the SquishBox/sf2 directory as `FluidGM_R3.sf2`.

#### Linux
```
sudo apt install git fluidsynth python3-pip python3-wxgtk4.0
sudo pip3 install oyaml mido python-rtmidi
git clone https://github.com/albedozero/fluidpatcher.git
cp -r fluidpatcher/* /home/pi
```
On a Raspberry Pi, add `sudo pip3 install RPLCD RPi.GPIO`.

#### MacOS
```
brew install fluidsynth git python3-pip
sudo pip3 install oyaml mido python-rtmidi wxpython
git clone https://github.com/albedozero/fluidpatcher.git
```

On Linux and MacOS, enter `ln -s /usr/share/sounds/sf2/FluidR3_GM.sf2 fluidpatcher/SquishBox/sf2/` to create a link to the installed _FluidGM_ soundfont that is used by the default bank.

### Usage

Double click the *fluidpatcher.py* script or the FluidPatcher shortcut created by the installer. The program has a text-editor-like interface, and loads the `currentbank` from the configuration file. Any attached MIDI controllers are detected and connected to FluidSynth. You can select patches using the toolbar buttons or drop-down menu. If you type changes into the bank, pressing the _Refresh_ button will parse your edits and reflect the changes in FluidSynth.

Banks can be loaded and saved from the _File_ menu. _Choose Preset_ opens a single soundfont file and lists all its presets so you can play them on channel 1 of your controller to hear what they sound like before adding them to a patch. _Remote Link_ allows you to connect to a Pi running _squishbox.py_ or _headlesspi.py_. Once connected, changing patches and loading/saving banks will all take place on the Pi, allowing you to create/edit patches using the user-friendly graphical interface.

## squishbox.py

### Setup

The [SquishBox](http://geekfunklabs.com/hardware/squishbox/) is designed by [Geek Funk Labs](http://geekfunklabs.com/), where you can obtain an SD card image providing all the software for the Squishbox. You can also find information on building/purchasing your own SquishBox. If you want to set up _squishbox.py_ on an existing system, read on.

To begin, install necessary software on the Raspberry Pi. Give your system the latest updates by entering the following at a command prompt:
```
sudo apt update
sudo apt upgrade
```
Install fluidsynth, the python package installer, MIDI backend, and required python modules:
```
sudo apt install python3-pip python3-rtmidi fluidsynth git
sudo pip3 install oyaml mido python-rtmidi RPi.GPIO RPLCD
```
Obtain the fluidpatcher code and move it to your home directory by entering
```
git clone https://github.com/albedozero/fluidpatcher.git
cp -r fluidpatcher/* /home/pi
```
#### Compile Fluidynth

The version of FluidSynth available in the default repository (i.e. via `apt`) is only 1.6. This will work fine, but the latest version is well past 2.0 and includes bug fixes and nice features like portamento and automatically linking to your MIDI devices if you connect or swap them after starting the program. Fortunately, compiling it yourself on Raspberry Pi is fairly simple. Obtain the source code by entering
```
git clone https://github.com/FluidSynth/fluidsynth.git
```
This creates a _fluidsynth/_ directory in your current location with the code repository. In order to obtain the necessary compiling tools, edit the _/etc/apt/sources.list_ file and uncomment the line beginning with `deb-src`. Then, at the command prompt, type
```
sudo apt update
sudo apt build-dep fluidsynth --no-install-recommends
```
Create a _build/_ directory in _fluidsynth/_ and enter it. Then, use CMake to automatically create an appropriate makefile for your system by typing
```
cmake ..
```
Finally, compile FluidSynth, install it to the proper location, and configure the fluidsynth shared object libraries with the following commands:
```
make
sudo make install
sudo ldconfig
```
#### Audio Setup

The onboard audio of the Raspberry Pi should work out of the box. You may need to make sure audio is being output to the headphone jack and not HDMI using the Raspberry Pi Configuration Tool, which you can access by typing `sudo raspi-config` at the command line then choosing "Audio" from the "Advanced Options" menu. The `alsamixer` program is useful for making sure the volume is not too low/muted. The `speaker-test` program will verify that your sound is working.

For improved sound quality, there are many inexpensive USB sound cards available, and most will advertise if they work with the Raspberry Pi. To use your USB sound card, edit the _/boot/config.txt_ file and comment out the line below to disable the onboard sound, then reboot.
```
#dtparam=audio=on
```

The best-sounding solution is to use a DAC (digital-analog converter) that connects directly to the Pi's I2S interface. Many examples can be found by searching online for "Raspberry Pi DAC". Once the DAC is connected to your Pi, most can be enabled by editing _/boot/config.txt_ and commenting out the first line and adding the second below. Follow the manufacturer's directions for specifics.
```
#dtparam=audio=on
dtoverlay=hifiberry-dac 
```
#### Real-Time Audio (optional)

The following tweaks may improve the responsiveness of FluidSynth on the Raspberry Pi, though to what degree hasn't been tested.
```
sudo usermod -a -G audio pi
```
Edit/create the file _/etc/security/limits.d/audio.conf_ and add:
```
@audio - rtprio 80
@audio - memlock unlimited
```

#### Run squishbox.py on startup
The preferred way to have _squishbox.py_ run at startup is to install it as a systemd service. Create the file _/etc/systemd/system/squishbox.service_ with the following contents:
```
[Unit]
Description=SquishBox
After=local-fs.target

[Service]
Type=simple
ExecStart=/home/pi/squishbox.py
User=pi
WorkingDirectory=/home/pi
Restart=on-failure

[Install]
WantedBy=multi-user.target
```
Then, at the command prompt, enter
```
sudo systemctl enable squishbox.service
```
Now _squishbox.py_ will be started when you next reboot.

### Usage

The _squishbox.py_ script is written to run on a Raspberry Pi in an enclosure with two buttons and a 16x2 character LCD, creating an open source MIDI sound module. The current patch is displayed on the LCD, and you can switch between patches by tapping the buttons. Holding the right button for ~2 seconds accesses a menu where you can add/rename patches, load/save banks, open a soundfont to browse through its sounds, and adjust effect settings. Holding the left button for ~2 seconds opens the options menu, for shutting down the SquishBox, changing wifi settings, reconnecting MIDI devices, and loading soundfonts from a USB stick.

## headlesspi.py
This script, when it's set to run on startup, turns a Raspberry Pi into a standalone MIDI sound module. It's more minimalistic than the SquishBox, but doesn't require any extra hardware other than the Pi and a MIDI controller.

### Setup
Connect to your Pi via ssh or plug in a keyboard and monitor and type in the following commands to install the required software:
```
sudo apt install git fluidsynth python3-pip python3-wxgtk4.0
sudo pip3 install oyaml mido python-rtmidi
git clone https://github.com/albedozero/fluidpatcher.git
cp -r fluidpatcher/* /home/pi
ln -s /usr/share/sounds/sf2/FluidR3_GM.sf2 fluidpatcher/SquishBox/sf2/
```

Edit the _headlesspi.py_ script and modify and/or uncomment the values at the top of the script to correspond to buttons/knobs on your controller. Run `alsamixer` and make sure your volume is turned up.

The _rc.local_ script can be used to start _headlesspi.py_ on startup. You could instead [create a systemd service](Programs#run-squishboxpy-on-startup), but this is a bit quicker to set up. Edit the file _/etc/rc.local_ as root (e.g. `sudo vi /etc/rc.local`) and add the following above the `exit 0` line:
```
python3 /home/pi/headlesspi.py &
```

### Usage

Plug in headphones and your MIDI controller and start up your Raspberry Pi. The red power LED is used for visual feedback. Once the program starts the LED will turn off. It will blink once when you switch patches, and will blink repeatedly if an error occurs.
- 2 blinks = error in config file
- 3 blinks = error in bank file
- 4 blinks = other error

The script will load the `currentbank` file pointed to in the configuration file. Pressing the buttons on your controller assigned to _INC_CC_ and _DEC_CC_ will change the patch. You can run [_fluidpatcher.pyw_](Programs#fluidpatcherpyw) on a desktop machine to remotely connect to the Pi and add/edit patches.

