FluidPatcher's library functions and classes are contained in _patcher.py_. It contains some classes derived from `oyaml.YAMLObject` to make bank files more compact and readable, and uses _fluidwrap.py_ to interface with FluidSynth. Implementations of FluidPatcher can import this script to share the same functionality and bank file format. The "public" interface is accessed by creating an instance of a "Patcher" object.

### Example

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

Converts a YAML document, including the additional formatting specifications defined by the _YAMLObject_-derived classes below, to a Python object. Wraps `oyaml.safe_load` so that dangerous embedded code will have no effect. Common public use is to verify formatting of a YAML document is correct.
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

### Public Methods

**write_config**(_self_)

If a config file was used to create the Patcher, write updated values/settings to it
- Parameters:
  - none
- Returns:
  - nothing

**load_bank**(_self, bank=""_)

Load a bank file, unload any unneeded soundfonts and load required ones, and apply any FluidSynth settings specified in the bank
- Parameters:
  - _bank_: bank file to load; if not provided, 'currentbank' from config file will be used
- Returns:
  - nothing

**save_bank**(_self, bankfile="", raw=""_)

Save the current bank to a file
- Parameters:
  - _bankfile_: bank file to save; if not provided, 'currentbank' from config file will be used
  - _raw_: full text of the YAML document to save; useful for preserving exact formatting/comments; text is checked for validity first
- Returns:
  - nothing

**load_soundfont**(_self, soundfont_)

Load a single soundfont (unloading others first to save memory), scan through all the presets in it and store them as a list of _name, bank, program_ tuples in the object's _sfpreset_ attribute
- Parameters:
  - _soundfont_: soundfont file to load
- Returns:
  - **True** if successful, **False** if loading fails or there are no presets

**select_sfpreset**(_self, presetnum_)

Select a preset from the loaded soundfont to play on MIDI channel 1 in FluidSynth
- Parameters:
  - _presetnum_: index of the preset
- Returns:
  - **False** if a bank is loaded instead of a single soundfont or selecting the preset fails, **True** otherwise

