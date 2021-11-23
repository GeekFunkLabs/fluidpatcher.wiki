# Welcome to the FluidPatcher wiki!

FluidPatcher is a performance-oriented interface for [FluidSynth](http://www.fluidsynth.org/). It allows you to quickly switch between patches - groups of instrument/channel selections, router/effects settings, midi file players, sequencers, etc. that you prepare ahead of time, making FluidSynth into a powerful performance instrument.

To use FluidPatcher, create your own [bank files](https://github.com/albedozero/fluidpatcher/blob/master/patcher/file_formats.md#bank-files) or edit one of the included examples. Then, connect a MIDI controller/keyboard and run one of the included [programs](https://github.com/albedozero/fluidpatcher/blob/master/programs.md) to play patches from your bank file. You can also create your own custom implementation using the [API](https://github.com/albedozero/fluidpatcher/blob/master/patcher/README.md).

The scripts included with this software package are:
- [squishbox.py](https://github.com/albedozero/fluidpatcher/blob/master/programs.md#squishboxpy) - This code was designed for the SquishBox - an open-source, hackable Raspberry Pi-powered MIDI sound module in a stompbox with an LCD and two buttons.
- [headlesspi.py](https://github.com/albedozero/fluidpatcher/blob/master/programs.md#headlesspipy) - code for running FluidPatcher on a Pi with no screen, keyboard, or extras and allows you to change patches and banks using pads/knobs on your MIDI keyboard/controller
- [fluidpatcher.pyw](https://github.com/albedozero/fluidpatcher/blob/master/programs.md#fluidpatcherpyw) - a desktop version of FluidPatcher with a touch-capable UI that can be used for playing live, or as a convenient way to edit bank files