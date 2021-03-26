[[technical feature list write up |summary]]

### APIs provided by vc64web for extending its use
e.g. built in scripting API of vc64web or how extend or customize the emulator with game specific code fragments 
- [[simple preconfiguration|simple_preconfig]]
- [[preconfig of scripts and buttons|preconfig]]
- [[scripting support for simple tasks|action_sequence_script]]
- [[scripting support for complex tasks like programming a game specific AI|javascript]]


### development
devtools used to built vc64web
- [[Emscripten Cheat Sheet|Emscripten]]

APIs used by vc64web
- for compiling C/C++ and the use of SDL2 we use Emscripten 
- for the C64 emulation we use this core https://github.com/dirkwhoffmann/virtualc64
- for ui design we use https://www.w3schools.com/bootstrap4/default.asp
- for code editing of scripts inside vc64web we use codemirror editor
- for the virtual joystick implementation we adapted this https://github.com/jeromeetienne/virtualjoystick.js