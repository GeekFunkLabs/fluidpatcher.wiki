FluidPatcher's library functions and classes are contained in _patcher.py_. It contains some classes derived from `oyaml.YAMLObject` to make bank files more compact and readable, and uses _fluidwrap.py_ to interface with FluidSynth. Implementations of FluidPatcher can import this script to share the same functionality and bank file format. The "public" interface is accessed by creating an instance of a "Patcher" object.

### Example

```python
import patcher

cfgfile = 'patcherconf.yaml'
p = patcher.Patcher(cfgfile)
p.load_bank(p.cfg['currentbank'])

n = 0
while True:
    p.select_patch(n)
    print("Patch %d/%d: %s" % (n + 1, p.patches_count(), p.patch_name(n)))
    n = int(input("select patch: ")) - 1
```