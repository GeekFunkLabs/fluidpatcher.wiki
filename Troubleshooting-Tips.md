This document will help you to diagnose and deal with issues when running the _headlesspi.py_ and _squishbox.py_ scripts. These scripts are designed to be run on a Raspberry Pi without a monitor or keyboard attached, so they don't have ways to give you lots of information when an error occurs. The source of a problem is usually one of three things: your MIDI controller is not sending the right messages or the messages you think it is, you may have edited your bank file and created an error, or you might have encountered an actual bug. In any case, these tips should help you figure out what's going on.

## First Steps: Getting Information

If you're having problems, the first step is to get some information about what's causing the error. To do this, you need to log in to the Raspberry Pi remotely or plug in a monitor and keyboard so you can interact with it directly. You will then run the script from a command line to see what the error is.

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

- I can play notes, but I can't switch patches using the buttons on my controller.

- When I switch patches using the buttons on my controller, the Pi shuts down.

- As soon as I start up the program or load a bank, the Pi crashes.

### I can play notes, but I can't switch patches using the buttons on my controller.

### When I switch patches using the buttons on my controller, the Pi shuts down.

### As soon as I start up the program or load a bank, the Pi crashes.

