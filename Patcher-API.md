All the code necessary to create implementations of FluidPatcher is contained in the _patcher/_ directory of this repository. FluidPatcher's library functions and classes are contained in *patcher/__ init __.py*. Additional `oyaml.YAMLObject`-derived classes are created in *yamlext.py* to make bank files more compact and readable, and *fluidwrap/* is used to interface with FluidSynth. Implementations of FluidPatcher can import this `patcher` to share the same functionality and bank file format. The "public" interface is accessed by creating an instance of a "Patcher" object.

## Example

```python
import patcher

cfgfile = 'patcherconf.yaml'
p = patcher.Patcher(cfgfile)
p.load_bank()

n = 0
while True:
    p.select_patch(n)
    print("Patch %d/%d: %s" % (n + 1, p.patches_count(), p.patch_name(n)))
    n = int(input("select patch: ")) - 1
```
First, a Patcher instance is created with a [config file](Config-Files) as its argument, telling patcher where [bank files](Bank-Files) and soundfonts are stored, the name of the first bank file to load, and what settings to pass to FluidSynth on startup. This starts FluidSynth in a separate thread. When `load_bank` is called with no arguments, it loads the last bank used. The function `select_patch` will accept a number or the patch name. Most recent versions of FluidSynth will automatically connect to any attached MIDI input devices, so playing notes on an attached controller will make sounds according to the selected patch from the loaded bank file.

## Public Functions

**read_yaml**(_stream_)

Converts a YAML document, including the additional formatting specifications defined by _yamlext.py_, to a Python object. Wraps `oyaml.safe_load` so that dangerous embedded code will have no effect. Common intended use is to verify formatting of a YAML document is correct.
- Parameters:
  - _stream_: a string or file object
- Returns: a Python object (dict)

**write_yaml**(_data, stream=None_)

Convert a Python object to a YAML document. Wraps `oyaml.safe_dump`.
- Parameters:
  - _data_: the Python object to convert
  - _stream_: optional file object to which to write the YAML document
- Returns: the converted Python object as a YAML document

## class Patcher

**patcher.Patcher**(_cfgfile=""_)

A generic Python object that provides a portable public interface to all of FluidPatcher's functionality
- Parameters:
  - _cfgfile_: YAML-formatted file with settings for FluidPatcher/FluidSynth

### Public Attributes

- _sfdir_: directory where soundfonts are stored
- _bankdir_: directory where banks are stored
- _plugindir_ : path to effects plugins
- _cfg['currentbank']_: the filename of the last bank loaded
- _sfpresets_: a list of tuples of _name, bank, program_ values for all the presets in the loaded soundfont (see **load_soundfont**)


### Public Methods

**write_config**(_self_)

If a config file was used to create the Patcher, write updated values/settings to it
- Parameters:
  - none
- Returns: nothing

**load_bank**(_self, bank=""_)

Load a bank file and apply any FluidSynth settings specified in the bank
- Parameters:
  - _bank_: bank file to load; if not provided, 'currentbank' from config file will be used
- Returns: nothing

**save_bank**(_self, bankfile="", raw=""_)

Save the current bank to a file
- Parameters:
  - _bankfile_: bank file to save; if not provided, 'currentbank' from config file will be used
  - _raw_: full text of the YAML document to save; useful for preserving exact formatting/comments; text is checked for validity first
- Returns: nothing

**patch_name**(_self, patch_index_)

Get the name of a patch in the loaded bank by its index
- Parameters:
  - _patch_index_: index of the patch, optional
- Returns: the patch name, or a list of all patch names if index is not provided

**patch_index**(_self, patch_name_)

Get the index of a patch in the loaded bank
- Parameters:
  - _patch_name_: name of the patch
- Returns: the patch index

**patches_count**(_self_)

Get the total number of patches in the loaded bank
- Parameters:
  - none
- Returns: the number of patches

**select_patch**(_self, patch_)

Select a patch from the loaded bank by its name or index. Select soundfonts for specified channels, apply router settings, send CC/SYSEX messages, etc. It is selecting a patch that triggers loading of soundfonts, not loading the bank - if soundfonts required for the patch are missing, the bank is scanned, all required soundfonts are loaded, and unneeded ones are unloaded to save memory. This makes sense as the bank in memory may have been modified from the bank saved to file.
- Parameters:
  - _patch_: index of the patch as int, or patch name as a string
- Returns: a list of warnings if any

**add_patch**(_self, name, addlike=None_)

Create a new patch, possibly copying settings from an existing one
- Parameters:
  - _name_: a name for the new patch
  - _addlike_: index or name of an existing patch; if specified, copy CC/SYSEX messages and router settings into the new patch
- Returns: the name of the new patch

**delete_patch**(_self, patch_)

Delete a new patch and unload its soundfonts if no other patches need them
- Parameters:
  - _patch_: index or name of the patch to delete
- Returns: nothing

**update_patch**(_self, patch_)

Update the current patch with whatever soundfonts are currently selected on each channel in FluidSynth, and save any CC values (excluding those that shouldn't be user-modified) if they have been changed from their defaults
- Parameters:
  - _patch_: index or name of the patch to update
- Returns: nothing

**load_soundfont**(_self, soundfont_)

Load a single soundfont (unloading others first to save memory), scan through all the presets in it and store them as a list of _name, bank, program_ tuples in the object's _sfpreset_ attribute
- Parameters:
  - _soundfont_: soundfont file to load
- Returns: **True** if successful, **False** if loading fails or there are no presets

**select_sfpreset**(_self, presetnum_)

Select a preset from the loaded soundfont to play on MIDI channel 1 in FluidSynth
- Parameters:
  - _presetnum_: index of the preset
- Returns: **False** if a bank is loaded instead of a single soundfont or selecting the preset fails, **True** otherwise

**set_reverb**(_self, roomsize=None, damp=None, width=None, level=None_)

Set the parameters of FluidSynth's reverb unit
- Parameters:
  - _roomsize_: room size (i.e the reverb time) in the range [0 to 1.0]
  - _damping_: reverb damping in the range [0.0 to 1.0]
    - 0.0, no damping.
    - between 0.0 and 1.0, higher frequencies have less reverb time than lower frequencies.
    - when 1.0, all frequencies are damped even if room size is at maximum value.
  - _width_: width of the stereo effect [0.0 to 100.0]
    - 0.0, mono
    - 100.0, maximum separation of left and right signals
  - _level_: reverb level [0.0 to 1.0]
- Returns: nothing

**get_reverb**(_self, roomsize=None, damp=None, width=None, level=None_)

Get some or all of the current parameters of FluidSynth's reverb unit, see **get_reverb** for description of parameters.
- Parameters:
  - _roomsize_: if **True**, return the value of this parameter
  - _damping_: if **True**, return the value of this parameter
  - _width_: if **True**, return the value of this parameter
  - _level_: if **True**, return the value of this parameter
- Returns: a tuple containing the value(s) of any requested parameter(s)

**set_chorus**(_self, nr=None, level=None, speed=None, depth=None_)

Set the parameters of FluidSynth's chorus unit
- Parameters:
  -_nr_: number of delay lines/voices to use [0 to 99]
  -_level_: chorus level [0.0 to 10.0]
  -_speed_: modulation speed of the chorus effect in Hz [0.1 to 21.0]
  -_depth_: modulation depth in ms [0.3 to 5.0]
- Returns: nothing

**get_chorus**(_self, nr=None, level=None, speed=None, depth=None_)

Get some or all of the current parameters of FluidSynth's chorus unit, see **get_chorus** for description of parameters.
- Parameters:
  - _nr_: if **True**, return the value of this parameter
  - _level_: if **True**, return the value of this parameter
  - _speed_: if **True**, return the value of this parameter
  - _depth_: if **True**, return the value of this parameter
- Returns: a tuple containing the value(s) of any requested parameter(s)

**fluid_get**(_self, opt_)

Get the current value of a fluidsynth [setting](http://www.fluidsynth.org/api/fluidsettings.xml)
- Parameters:
  - _opt_: setting name
- Returns: the setting's current value as float, int, or str

**fluid_set**(_self, opt, val_)

Change a fluidsynth setting
- Parameters:
  - _opt_: setting name
  - _val_: new value to set
- Returns: nothing

**link_cc**(_self, target, link='', type='effect', xfrm=RouterSpec(0, 127, 1, 0), **kwargs_)

Create a link between a CC message and a non-Synth parameter such as an effect control or fluidsynth setting
- Parameters:
  - _target_: name of the parameter to modify
  - _link_: <channel>:<cc> to monitor for changes
  - _type_: the type of parameter being linked
  - _xfrm_:  how to translate from the 0-127 CC value to the parameter's value, either as a _RouterSpec_ object or a string of the form `"<min>-<max>*<mul>+<add>"`
  - _**kwargs_: _chan_ and _cc_ can be passed as keyword arguments instead of _link_

**poll_cc**(_self_)

Scan through the list of current CC links, see if any have changed, and modify the corresponding parameter(s); must be called in the event loop of your implementation for CC links to work
- Parameters:
  - none
- Returns: a dictionary of return values with the link target as key, for those that need it (i.e. patch change type)
