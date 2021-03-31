for more complex preconfiguration scenarios it turned out, that the hash separated `#key=value` pair notation was a bit limited. Especially when configuring collections or nested objects.  


JSON is now another great way to express preconfiguration in vc64web. What we can do more with it is described in [[preconfig of scripts and buttons|preconfig]]


basically we can express all previous settings as in the hash separated key value pair notation. Plus we can now define action buttons with action scripts ... even autorun scripts are possible that start background scripts which in turn can provide input/output data interaction of the emulated C64 with the internet.

example of an autorun script
https://dirkwhoffmann.github.io/virtualc64web/#{"openROMS":true,"buttons":[{"run":true,"script":"await%20wasm_ready_after_reset();action(`'helloworld'`)"}]}

