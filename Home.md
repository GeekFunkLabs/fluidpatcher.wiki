# Welcome to the FluidPatcher wiki!

## About

FluidPatcher is a performance-oriented interface for [FluidSynth](http://www.fluidsynth.org/). It allows you to quickly switch between patches - groups of instrument/channel selections, router/effects settings, etc. that you prepare ahead of time, making FluidSynth into a viable performance instrument. Patches are stored in [bank files](Bank-Files) in a specialized [YAML](https://yaml.org/) format, so they are human-readable/-editable and usable in different implementations of FluidPatcher.

Several implementations are included in this repository:
* _squishbox.py_ turns a Raspberry Pi with an LCD and two buttons, implemented by _stompboxpi.py_, into a MIDI sound module
* _headlesspi.py_ is a stripped-down implementation designed to run on a Raspberry Pi without a keyboard, monitor, or any added hardware
* _wxfluidpatcher.py_ wraps a GUI around fluidpatcher using wxpython so that you can easily create, edit, and play patches. It can also connect to _squishbox.py_ or _headlesspi.py_ over a network to edit and manage patches there.

FluidPatcher is designed by [Geek Funk Labs](https://geekfunklabs.com).
