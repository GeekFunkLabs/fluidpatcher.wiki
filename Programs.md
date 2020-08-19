This repository includes several programs as Python scripts that let you use FluidPatcher on different setups/platforms. 

_Squishbox.py_ runs on a Raspberry Pi with an added character LCD and a couple of buttons for switching patches and changing settings. _Headlesspi.py_ also runs on a Pi, but without a screen or buttons or any extra hardware - you instead switch patches by sending control change messages with the buttons on your controller. It's useful for trying out the software or building a sound module on the super-cheap.

_Wxfluidpatcher.pyw_ is a desktop (GUI) program that should work on any platform (Windows, Linux, OS X) where Python 3 and FluidSynth can be installed. It's also useful for trying out the software or as a standalone software synth, but it can also connect to a Pi running _squishbox.py_ or _headlesspi.py_ and control it and manage patches and banks, acting as a more versatile/user-friendly patch editor/tester.

## wxfluidpatcher.pyw

### Setup
Install [Python 3](https://python.org) if you don't already have it. The _pip_ utility is used to install additional needed Python packages. On systems with both Python 2 and 3 installed, you may need to specify `python3` and `pip3` in the commands below. FluidSynth must also be installed - you can follow these directions, or see the FluidSynth wiki on [building from source](https://github.com/FluidSynth/fluidsynth/wiki/BuildingWithCMake) for the latest version.

#### Windows
Download and install Python 3 from python.org - this includes _pip_. Enter the following at a command prompt (_Win+R_ and enter `cmd`) to install Python modules:
```
pip install oyaml wxpython mido python-rtmidi
```
Run the setup program in the [release](https://github.com/albedozero/fluidpatcher/releases) of FluidPatcher - this will include a recent build of FluidSynth.

#### Linux
```
sudo apt install git fluidsynth python3-pip python3-wxgtk4.0
sudo pip3 install oyaml mido python-rtmidi
git clone https://github.com/albedozero/fluidpatcher.git
cp -r fluidpatcher/* /home/pi
```
On a Raspberry Pi, add `sudo pip3 install RPLCD RPi.GPIO`.

#### Mac OS X
```
brew install fluidsynth git python3-pip
sudo pip3 install oyaml mido python-rtmidi wxpython
git clone https://github.com/albedozero/fluidpatcher.git
```

### Usage


These programs allow you to open a [bank file](Bank-Files) in an editor window, switch between patches in the bank using the keyboard, and play notes using an attached MIDI controller. You can make changes to the bank and "refresh" to re-read the bank file and hear the effect of your edits live. There is also functionality for opening a soundfont file and switching through its presets so you can play them on your controller to hear what they sound like before adding them to a patch.

Double click the *wxfluidpatcher.py* script or the FluidPatcher shortcut created by the installer. FluidSynth must be in your path or in the same directory as FluidPatcher. The *patcherconf.yaml* [config file](https://github.com/albedozero/fluidpatcher/wiki/Config-Files) contains system-wide settings.

Bank files are stored in the *SquishBox/banks* directory. The example bank file includes comments to help explain the format and highlight some of the capabilities of patches. Soundfonts are stored in *SquishBox/sf2*. A few sample fonts are provided, and many more can be found on the internet or created/edited/tweaked with software - such as the excellent [Polyphone](https://www.polyphone-soundfonts.com/). The included *ModWaves.sf2* soundfont demonstrates using modulators in a soundfont to expose FluidSynth's performance capabilities. In this case, control changes (CC) 70 and 74 are mapped to the filter's cutoff and resonance, allowing these to be controlled dynamically with FluidPatcher.

Open a command prompt (i.e. Win+R and cmd on Windows) and type
```
python bankedit.py
```
If you have Python 2 and 3 both installed you may have to type `python3` on the command line above instead. In default Python installations, _.pyw_ files will be run as GUI applications as long as the correct Python interpreter is in your path, so double-clicking _wxfluidpatcher.pyw_ should work as well.

When you load a bank file, its contents will appear in the editor window. Changes you type into the bank will not take effect until you "Refresh" the bank. If you make some errors in formatting the bank file, the program will attempt to identifying them without applying the changes. Opening a soundfont directly will create a new window in which you can scroll through all the presets in the font and hear what they sound like by playing on channel 1 of your MIDI controller.

## squishbox.py

### Setup

The [SquishBox](http://geekfunklabs.com/hardware/squishbox/) is designed by [Geek Funk Labs](http://geekfunklabs.com/), where you can obtain an SD card image providing all the software for the Squishbox. If you want to install the software on an existing system, read on.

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
#### Compile Fluidynth (optional)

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

### Usage

The _squishbox.py_ script is written to run on a Raspberry Pi in an enclosure with two buttons and a 16x2 character LCD, creating an open source MIDI sound module. The _stompboxpi.py_ script provides functions to control the buttons and LCD. The buttons allow selecting of different patches and various functions such as loading/saving banks and patches, browsing soundfonts, etc.

## headlesspi.py
This script, when it's set to run on startup, turns a Raspberry Pi into a standalone MIDI sound module. It's more minimalistic than the SquishBox, but doesn't require any extra hardware other than the Pi and a MIDI controller.

### Setup
Connect to your Pi via ssh or plug in a keyboard and monitor and type in the following commands to install the required software:
```
sudo apt install git fluidsynth python3-pip python3-wxgtk4.0
sudo pip3 install oyaml mido python-rtmidi RPLCD RPi.GPIO
git clone https://github.com/albedozero/fluidpatcher.git
cp -r fluidpatcher/* /home/pi
```

Edit the _headlesspi.py_ script and modify the values of _SELECT_CH_, _DEC_CC_, and _INC_CC_ to correspond to buttons on your MIDI controller - or reprogram two of the buttons on your controller to send momentary CC messages 27 and 28.

Finally, run `alsamixer` and make sure your volume is turned up. Now, unplug the monitor and keyboard (if using), connect your headphones and MIDI controller, and reboot!

---

If you want to use a USB sound card instead of the Raspberry Pi's headphone jack:

Edit _/boot/config.txt_ and comment (#) out the following line:
```
dtparam=audio=on
```

Edit _Squishbox/squishboxconf.yaml_ and add the following line under the `fluidsettings:` line:
```
  audio.alsa.device: hw:0
```

### Usage

The _rc.local_ script can be used to start _headlesspi.py_ on startup. This method may be deprecated, as it's a bit less reliable than [creating a systemd service](Programs#run-squishboxpy-on-startup), but it's a bit quicker to set up. Edit the file _/etc/rc.local_ as root (e.g. `sudo vi /etc/rc.local`) and add the following above the `exit 0` line:
```
sudo python3 /home/pi/headlesspi.py &
```

The script will start when the Pi is rebooted. The script will repeatedly blink the onboard LED of the Pi if an error occurs.
- 2 blinks = error in _SquishBox/squishboxconf.yaml_ configuration file
- 3 blinks = error in bank file

The script will load the `currentbank` file pointed to in the configuration file. Pressing the buttons on your controller assigned to _INC_CC_ and _DEC_CC_ will change the patch. You can run [_wxfluidpatcher.pyw_](Programs#wxfluidpatcherpyw) on a desktop machine to remotely connect to the Pi and add/edit patches.

