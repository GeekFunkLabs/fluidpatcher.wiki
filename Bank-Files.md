Bank files store sets of patches. Patches contain a large variety of settings that are sent to Fluidsynth when the patch is selected. This includes soundfont, bank, and program settings for each MIDI channel, control change (CC) messages, MIDI Sysex messages or files, FluidSynth settings, and FluidSynth midi router commands. Bank files are stored in an extended YAML format, with some special stylings added for readability.

## Structure:
- `patches:`
  - Patch Name
    - instrument settings for any number of MIDI channels, given as `<channel #>: <soundfont file>:<bank>:<preset>`
    - `cc: ` followed by a list of control change messages specified as `<MIDI channel>\<CC number>=<value>`
    - `sysex: ` followed by a list of sysex messages. Each sysex message is itself a list where the first element is the port name, followed either by a list of bytes to send, or the name of a sysex dump file
    - `router_rules:` - a list of router rules that are set when the patch is selected, after the bank router rules
  - 2nd Patch Name
  - ...
- `router_rules:` - list of router rules to apply to all patches, before individual patch rules are set
- `fluidsettings:` - a list of FluidSynth settings that are passed when the bank is loaded, specified as `[name]: <value>` pairs

## Router Rules
      - `clear` - clears all previous router rules
      - `default` - sets default 1-1 routing for all channels and rule types
      - a list of `[key]: [value]` pairs, which can be one of the following:
        - `type` - where the value is *note*, *cc*, *prog*, *pbend*, *kpress*, or *cpress*
        - `chan` - where the value is either 