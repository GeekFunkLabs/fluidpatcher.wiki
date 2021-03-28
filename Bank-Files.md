**Patches** are stored in **banks**, which are described in plain-text bank files. A patch consists of a batch of settings that are sent to Fluidsynth when the patch is selected. This includes soundfont, bank, and program settings for any number of MIDI channels, and can also include MIDI routing rules, effects settings, control change (CC) messages, MIDI Sysex messages or files, etc.

Bank files are formatted in [YAML](https://yaml.org/). Very briefly, YAML stores data, either as lists or as mappings (sets of `<key>: <value>` pairs). Lists and mappings can be nested within each other, and nesting level is indicated by indenting. List elements are placed on separate lines and preceded by a dash, or can be written in compact form as a comma-separated list enclosed in square brackets. Mappings can have their _key: value_ pairs on separate lines, or in a comma-separated list enclosed in curly braces.

## Structure

Example bank file (explanation below): 
```yaml
patches:
  FM Piano:
    1: FM Piano.sf2:000:000 
  Synth Bass and Piano:
    3: VintageDreamsWaves-v2.sf2:000:028
    4: FluidGM_R3.sf2:000:000
    router_rules:
    - {type: note, chan: 1-1=3-3, par1: C0-Bb4*1-12}
    - {type: note, chan: 1-1=4-4, par1: B4-G9*1+0}
    cc: [3/91=127, 3/93=127]
  Analog Synth:
    1: ModSynth.sf2:000:000
    router_rules:
    - clear
    - {type: note, par1: 0-127*1+0, par2: 0-127*0+127}
    - {type: cc}
    - {type: pbend}
    effects:
      - lib: /usr/lib/ladspa/delay.so
        audioports: mono
        controls:
        - {port: Delay, val: 0.3, link: 1/15, xfrm: 0-127=0-2.5}

router_rules:
- {type: note, chan: 1-16*1+0, par1: 0-127*1+0, par2: 0-127*1+0}
- {type: cc}
- {type: cc, chan: 1-1=2-16, par1: 7-7*1+0}
- {type: pbend}
- {type: kpress}
- {type: cpress}

cc: [3/91=80, 3/93=80]

fluidsettings:
  synth.reverb.level: 0.9
  synth.gain: 0.6

cclinks:
- {target: synth.reverb.room-size, link: 1/18, xfrm: 0-127=0-1}

init:
  cc: [3/7=80, 1/73=0, 1/74=0]
```

Individual patches are denoted by the names in the `patches` item. Patches can contain instrument settings for any number of MIDI channels, given as 

```    <channel #>: <soundfont file>:<bank>:<preset>```

MIDI channel numbers in bank files are numbered starting with channel 1, the way they are on virtually all synthesizers, controllers, DAWs, etc. This is in contrast to FluidSynth, which numbers channels beginning with 0. Patcher handles all of the translation between channel numbering schemes.

The keywords below are used to define various settings or messages to send, and can be used at bank-level (i.e. no indentation), within individual patches, or in an optional `init` item. When a patch is selected, bank-level keywords are applied first, then patch-level. Keywords in the `init` item are applied _once_, when the bank is first loaded.

- `router_rules` - a list of rules for how FluidSynth should route MIDI messages. Each rule is a mapping that must have a `type` key defining the type of MIDI message to route, and can also include the keys `chan`, `par1`, and `par2`, which describe how to route/transform the messages. These last three contain **router specifications** of the form `<min>-<max>*<mul>+<add>` or `<from_min>-<from_max>=<to_min>-<to_max>`. Scientific note names such as *C#4* or *Eb7* can be used instead of note numbers when desired. A routing key that isn't specified is assumed to be the default for that message e.g. `0-127*1+0`. A rule can also be `clear` - which clears all previous MIDI router rules, or `default` - which resets default routing rules for all MIDI message types.
  - `type`(required) - can be `note`, `cc`, `prog`, `pbend`, `kpress`, or `cpress`.
  - `chan` - which channels the rule applies to, and what channels to forward the messages to. If specified as `<min>-<max>*<mul>+<add>`, messages from channels in the _min-max_ range have their channel number multiplied by _mul_ and added to _add_ (`-` instead of `+` subtracts). If the _from-to_ form is used, _all_ channels in the _from_ range are routed to those in the _to_ range.
  - `par1` - routes the parameter number for that message type e.g. the note number or continuous controller number. If the _from-to_ form is used, numbers in the _from_ range are scaled proportionally to those in the _to_ range. The exception is CC messages, for which _all_ CC messages in the _from_ range are routed to those in the _to_ range.
  - `par2` - controls how the parameter values are modified e.g. the note velocity or continuous controller value.

- `fluidsettings` - a mapping of FluidSynth [settings](http://www.fluidsynth.org/api/fluidsettings.xml) to values.

- `cc` - a list of control change messages to send when the patch is selected, specified as `<MIDI channel>/<CC number>=<value>`

- `sysex` - a list of SYSEX messages to send. Each message is itself a list where the first element is the port name of the MIDI controller to send the message to, and the remaining elements are either a list of SYSEX bytes to send (as decimal or hex), or the name of a SYSEX file to dump to the specified port.

- `cclinks` - a list of mappings, each of which describes a way to control some parameter  using a CC message
  - `target` - the parameter to modify, e.g. the FluidSynth setting
  - `link` - the CC message used to change the parameter, specified as `<channel>/<CC number>`
  - `type` - the type of parameter being linked. Currently `fluidsetting` is the default (and only value allowed) in bank files.
  - `xfrm` - a router specification for translating from the CC value to the parameter value.
- `effects` - a list of [LADSPA](https://github.com/FluidSynth/fluidsynth/blob/master/doc/ladspa.md) effects to activate, along with settings. Still a beta feature - effects must be installed separately.
  - `lib`(required) - the path to the effect plugin file (_.dll_, _.so_, etc. depending on system)
  - `plugin` - the name of the plugin within the file, required if there's more than one
  - `audioports` - _stereo_, _mono_, or a list of the audio input and output ports in the plugin. _Stereo_ assumes `['Input L', 'Input R', 'Output L', 'Output R']`, and _mono_ assumes `['Input', 'Output']`. If the plugin author names their ports differently you can give them explicitly. Default is stereo.
  - `controls` - a list of mappings describing initial settings for effect parameters and/or CC messages with which to control them dynamically
    - `port`(required) - the name of the effect parameter
    - `val` - the initial value to set
    - `link` - a CC message that can be used to change the parameter, specified as `<channel>/<CC number>`
    - `xfrm` - a router specification for translating from the CC values to what the effect parameter expects

