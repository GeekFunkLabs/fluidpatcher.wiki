This repository includes several programs as Python scripts that implement a patch-based software synthesizer using FluidSynth. _Squishbox.py_ is designed to create a standalone sound module out of a Raspberry Pi with two buttons and a small LCD, the thing FluidPatcher was created for. MIDI keyboards/controllers can be plugged into the Pi's MIDI ports, and the buttons are used to change patches and modify settings. _Headlesspi.py_ does the same thing, but without added buttons or a screen - you instead switch patches by sending control change messages with the buttons on your controller. It's useful for trying out the software or building a sound module on the super-cheap. _Wxfluidpatcher.pyw_ is a desktop (GUI) program that should work on any platform (Windows, Linux, OS X) where Python 3 and FluidSynth can be installed. It's also useful for trying out the software or as a standalone software synth, but it can also connect to a Pi running _squishbox.py_ or _headlesspi.py_ and control it and manage patches and banks, acting as a more versatile/user-friendly patch editor/tester.

## wxFluidPatcher.py

These programs allow you to open a [bank file](Bank-Files) in an editor window, switch between patches in the bank using the keyboard, and play notes using an attached MIDI controller. You can make changes to the bank and "refresh" to re-read the bank file and hear the effect of your edits live. There is also functionality for opening a soundfont file and switching through its presets so you can play them on your controller to hear what they sound like before adding them to a patch.

### Setup

In the _patcherconf.yaml_ [config file](Config-Files), make sure to uncomment the section relevant to your platform (Linux, Windows, OS X). The locations of bank files and soundfonts are also stored in this file. FluidSynth must be [installed](https://github.com/FluidSynth/fluidsynth/wiki/Download) on your system, and its files must be in your system's path environment variable (i.e. _%PATH%_ on Windows) or in the same directory as FluidPatcher's scripts. [Python 3](https://www.python.org/) should also be installed. The simplest way to install the required python modules is to use `pip`, which is installed by default with most Python distributions. On Linux, pip can be installed by entering
```
sudo apt-get install python-pip
```
at the command line. To install required modules, enter
```
pip install oyaml wxpython mido python-rtmidi
```
On Windows, add `windows-curses` to the command line above for the text interface.

### Usage

Open a command prompt (i.e. Win+R and cmd on Windows) and type
```
python bankedit.py
```
If you have Python 2 and 3 both installed you may have to type `python3` on the command line above instead. In default Python installations, _.pyw_ files will be run as GUI applications as long as the correct Python interpreter is in your path, so double-clicking _wxfluidpatcher.pyw_ should work as well.

When you load a bank file, its contents will appear in the editor window. Changes you type into the bank will not take effect until you "Refresh" the bank. If you make some errors in formatting the bank file, the program will attempt to identifying them without applying the changes. Opening a soundfont directly will create a new window in which you can scroll through all the presets in the font and hear what they sound like by playing on channel 1 of your MIDI controller.

## SquishBox

The _squishbox.py_ script is written to run on a Raspberry Pi in an enclosure with two buttons and a 16x2 character LCD, creating an open source MIDI sound module. The _stompboxpi.py_ script provides functions to control the buttons and LCD. The buttons allow selecting of different patches and various functions such as loading/saving banks and patches, browsing soundfonts, etc.

A Raspberry Pi sound module was the motivation for writing FluidPatcher. The [SquishBox](http://geekfunklabs.com/hardware/squishbox/) is produced by [Geek Funk Labs](http://geekfunklabs.com/), where you can obtain an SD card image providing all the software for the Squishbox. To set up FluidPatcher manually on a Raspberry Pi, read on.

### Setup

If you're starting with a fresh image of Raspbian (which might be reasonable if the Pi is going to be inside a stompbox and used only for this purpose), it's recommended to use one of the "lite" versions from the [Raspberry Pi Foundation](https://www.raspberrypi.org/downloads/raspbian/). This images comes with minimal unnecessary software, giving you fast start times and plenty of disk space for extra soundfonts.

To begin, install necessary software on the Raspberry Pi. Give your system the latest updates by entering the following at a command prompt:
```
sudo apt-get update
sudo apt-get upgrade
```
Install fluidsynth, the python package installer, MIDI backend, and required python modules:
```
sudo apt-get install python3-pip python3-rtmidi fluidsynth git
sudo pip3 install oyaml mido python-rtmidi RPi.GPIO RPLCD
```
Obtain the fluidpatcher code and move it to your home directory by entering
```
git clone https://github.com/albedozero/fluidpatcher.git
cp -r fluidpatcher/* /home/pi
```
#### Compile Fluidynth (optional)

The version of FluidSynth available in the default repository (i.e. via `apt-get`) is only 1.6. This will work fine, but the latest version is well past 2.0 and includes bug fixes and nice features like portamento and automatically linking to your MIDI devices if you connect or swap them after starting the program. Fortunately, compiling it yourself on Raspberry Pi is fairly simple. Obtain the source code by entering
```
git clone https://github.com/FluidSynth/fluidsynth.git
```
This creates a _fluidsynth/_ directory in your current location with the code repository. In order to obtain the necessary compiling tools, edit the _/etc/apt/sources.list_ file and uncomment the line beginning with `deb-src`. Then, at the command prompt, type
```
sudo apt-get update
sudo apt-get build-dep fluidsynth --no-install-recommends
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
User=root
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