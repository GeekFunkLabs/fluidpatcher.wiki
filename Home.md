# Welcome to the FluidPatcher wiki!

## About

FluidPatcher is a performance-oriented interface for [FluidSynth](http://www.fluidsynth.org/). It allows you to quickly switch between patches - groups of instrument/channel selections, router/effects settings, etc. that you prepare ahead of time, making FluidSynth into a viable performance instrument. Patches are stored in [bank files](Bank-Files) in a specialized [YAML](https://yaml.org/) format, so they are human-readable/-editable and usable in different implementations of FluidPatcher.

* _fluidwrap.py_ is a python wrapper around FluidSynth's C functions
* _patcher.py_ provides all the library functions for reading/selecting/saving/loading patches

Several implementations are included in this repository:
* _squishbox.py_ turns a Raspberry Pi with an LCD and two buttons, implemented by _stompboxpi.py_, into a MIDI sound module
* _wxfluidpatcher.py_ and _bankedit.py_ are GUI and text-based (respectively) editors that can be used to play and live-edit patches
* _headlesspi.py_ is a stripped-down implementation designed to run on a Raspberry Pi without a keyboard, monitor, or any added hardware

FluidPatcher is designed by [Geek Funk Labs](https://geekfunklabs.com).

## Contents

- [Bank Files](Bank-Files)
- [Config Files](Config-Files)
- [Scripts](Scripts)
  - [BankEdit](Scripts#bankedit-and-wxfluidpatcher)
  - [wxFluidPatcher](Scripts#bankedit-and-wxfluidpatcher)
  - [SquishBox](Scripts#squishbox)
    - [Setup](Scripts#setup-1)
      - [Building FluidSynth](Scripts#compile-fluidynth-optional)
      - [Audio Setup](Scripts#audio-setup)
      - [Running on Startup](Scripts#run-squishboxpy-on-startup)
- [API](Patcher-API)
  - [Example](Patcher-API#example)
  - [Public Functions](Patcher-API#public-functions)
  - [class Patcher](Patcher-API#class-patcher)
    - [Public Attributes](Patcher-API#public-attributes)
    - [Public Methods](Patcher-API#public-methods)
