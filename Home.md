[[technical feature list write up |summary]]

### APIs provided by vc64web for extending its use
e.g. built in scripting API of vc64web or how extend or customize the emulator with game specific code fragments 
- [[simple hashtag preconfiguration|simple_preconfig]]
- [[preconfig with JSON notation|json_preconfig]]
- [[preconfig of scripts and buttons|preconfig]]
- [[scripting support for simple tasks|action_sequence_script]]
- [[scripting support for complex tasks like programming a game specific AI|javascript]]
- [[using direct start links|direct_start]]
- [[using the web player for embedding and controlling vc64web inside another webpage|vc64webplayer]]


### APIs used and consumed by vc64web

c64web uses Emscripten as development toolchain 
- [[short Emscripten Toolchain how to|Emscripten]]

external APIs that vc64web relies on
- for compiling C/C++ and the use of SDL2 we use Emscripten 
- for the C64 emulation we use this core https://github.com/dirkwhoffmann/virtualc64
- for ui design we use https://www.w3schools.com/bootstrap4/default.asp
- for code editing of scripts inside vc64web we use codemirror editor
- for the virtual joystick implementation we adapted this https://github.com/jeromeetienne/virtualjoystick.js