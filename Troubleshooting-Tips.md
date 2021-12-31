This document will help you to diagnose and deal with issues when running the _headlesspi.py_ and _squishbox.py_ scripts. These scripts are designed to be run on a Raspberry Pi without a monitor or keyboard attached, so they don't have ways to give you lots of information when an error occurs. The source of a problem is usually one of three things: your MIDI controller is not sending the right messages or the messages you think it is, you may have edited your bank file and created an error, or you might have encountered an actual bug. The [first steps](#first-steps-getting-information) below will help you figure out what might be causing your problem, and some [common issues](#common-issues) are listed further down. Feel free to ask for more help by posting an [issue](https://github.com/albedozero/fluidpatcher/issues) or emailing white2rnado@geekfunklabs.com.

## First Steps: Getting Information

### View Program Errors

If you're having problems, the first step is to get some information about what's causing the error. To do this, you need to [log in to the Raspberry Pi remotely](https://www.raspberrypi.com/documentation/computers/remote-access.html) or plug in a monitor and keyboard so you can interact with it directly. You will then run the script from a command line to see what the error is.

To disable the service that runs the _headlesspi.py_ or _squishbox.py_ script in the background, enter

```
sudo systemctl stop squishbox.service
```

Then, to run the script, enter

```
python3 headlesspi.py
```
or
```
python3 squishbox.py
```

The script will now run as it does on startup, but any errors will now be printed to the screen with a lot of additional useful information. You can press Control-C to quit the program at any time.

### Monitor MIDI Messages

Sometimes, it is also useful to see what MIDI messages your controller is actually sending. To do this, you first need to figure out what port your controller is assigned. To do this, enter the command
```
aconnect -i
```
You will see output similar to this:
```
client 0: 'System' [type=kernel]
    0 'Timer           '
    1 'Announce        '
client 14: 'Midi Through' [type=kernel]
    0 'Midi Through Port-0'
client 24: 'AKM322' [type=kernel,card=2]
    0 'AKM322 MIDI 1   '
```

Find your MIDI controller in this list and note its client number. Enter the command below, replacing `24` with the corresponding number of your controller.
```
aseqdump -p 24
```
Manipulating the keys/pads/knobs on your controller will cause MIDI messages to be output to the screen, such as those shown below.
```
Waiting for data. Press Ctrl+C to end.
Source  Event                  Ch  Data
 24:0   Control change          0, controller 21, value 127
 24:0   Control change          0, controller 21, value 0
 24:0   Control change          0, controller 22, value 127
 24:0   Control change          0, controller 22, value 0
 24:0   Control change          0, controller 24, value 127
 24:0   Control change          0, controller 24, value 0
 24:0   Note on                 0, note 48, velocity 127
 24:0   Note off                0, note 48, velocity 0
 24:0   Note on                 0, note 50, velocity 102
 24:0   Note off                0, note 50, velocity 0
```

## Common Issues

- [I can play notes, but I can't switch patches using the buttons on my controller.](#i-can-play-notes-but-i-cant-switch-patches-using-the-buttons-on-my-controller)

- [When I switch patches using the buttons on my controller, the Pi shuts down.](#when-i-switch-patches-using-the-buttons-on-my-controller-the-Pi-shuts-down)

- [As soon as I start up the program or load a bank, the Pi crashes.](#as-soon-as-i-start-up-the-program-or-load-a-bank-the-pi-crashes)

### I can play notes, but I can't switch patches using the buttons on my controller.

The channel and controller number sent by the pads on your controller must match the values set at the top of the [_headlesspi.py_](https://github.com/albedozero/fluidpatcher/blob/master/headlesspi.py) script. You can either edit the script and change the values to the ones your controller sends, or reprogram your controller using its included software or the method described in its user manual.

### When I switch patches using the buttons on my controller, the Pi shuts down.

The buttons on your controller should be programmed to send _momentary_ control change (CC) values. This means the controller sends a nonzero value when you press it, and a zero value when you release. Buttons/pads on a controller can usually be set to either _momentary_ or _toggle_ behavior. In the latter case the pad sends a nonzero value on the first press, nothing when released, and a zero value only when it is pressed a second time. Until the second press, the program is fooled into thinking you are holding the button down, which is the signal to shut down the Pi. There are also some controllers that never send the zero CC value for some/all buttons, even when they're set to _momentary_.

[Confirm](#monitor-midi-messages) what messages your controller is actually sending. You can reprogram your controller to send the appropriate messages or change the values at the top of the [_headlesspi.py_](https://github.com/albedozero/fluidpatcher/blob/master/headlesspi.py) script. One could also modify the `connect_controls()` function to use note messages instead of control changes, or edit the `listener()` function so that the `shutdowntimer` is never set.

### As soon as I start up the program or load a bank, the Pi crashes.

When creating/editing your own bank files, it's possible to create errors the program can't recover from. The _squishbox.py_ script will give information about the error on the LCD, and _headlesspi.py_ will output information to the command line. The information may not make the issue obvious, as it's not possible to catch every possible type of mistake in a bank file. Consult the [bank file format](https://github.com/albedozero/fluidpatcher/blob/master/patcher/file_formats.md) readme for help discovering the issue. It's also possible you have discovered a program bug. In either case, feel free to ask for more help by posting an [issue](https://github.com/albedozero/fluidpatcher/issues) or emailing white2rnado@geekfunklabs.com.