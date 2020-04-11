Config files are (optionally) used when FluidPatcher is started (i.e. when an implementation creates a Patcher instance). They can store the root location of banks and soundfonts, the current bank file to load, and an arbitrary set of settings to pass to FluidSynth. Patcher updates `currentbank` in the specified config file when a new bank is loaded.

Config files are in standard YAML format. The following `[key]: [value]` pairs are recognized:

* `soundfontdir` - root path where soundfonts are stored
* `bankdir` - root path where bank files are stored
* `currentbank` - last bank loaded
* `fluidsettings` - a mapping of `[name]: [value]` pairs of settings to pass to FluidSynth. Full list at http://www.fluidsynth.org/api/fluidsettings.xml

