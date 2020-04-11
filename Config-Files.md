Config files are (optionally) used when FluidPatcher is started (i.e. when an implementation creates a Patcher instance). They can store the root location of banks and soundfonts, the current bank file to load, and an arbitrary set of settings to pass to FluidSynth. A full list of possible settings is at [fluidsynth.org/api/fluidsettings.xml](http://www.fluidsynth.org/api/fluidsettings.xml). Patcher updates `currentbank` in the specified config file when a new bank is loaded.

Config files are in standard [YAML](https://yaml.org/) format. Very briefly, YAML is a text file format that stores data as lists (sequences) or key-value pairs (mappings) that can also be nested. Keys and values are separated by a colon (`:`), list elements are on separate lines preceded by a `-`, and indentation indicates the nesting level.

The following `[key]: [value]` pairs are recognized:

```
soundfontdir: [root path where soundfonts are stored]
bankdir: [root path where bank files are stored
currentbank: [last bank loaded]
fluidsettings:
  [name1]: [value1]
  [name2]: [value2]
  ...
```

`