## BankEdit and wxFluidPatcher

These programs allow you to open a bank file in an editor window, switch between patches in the bank using the keyboard, and play notes using an attached MIDI controller. You can make changes to the bank and "refresh" to re-read the bank file and hear the effect of your edits live. There is also functionality for opening a soundfont file and switching through its presets so you can play them on your controller to hear what they sound like before adding them to a patch.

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

A Raspberry Pi sound module was the motivation for writing FluidPatcher. The [SquishBox](http://geekfunklabs.com/hardware/squishbox/)is produced by [Geek Funk Labs](http://geekfunklabs.com/), where you can obtain an SD card image providing all the software for the Squishbox. To set up FluidPatcher manually on a Raspberry Pi, read on.

### Setup


