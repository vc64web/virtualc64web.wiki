## how to build and run it in a web browser 
* install [emsdk](https://emscripten.org/docs/getting_started/downloads.html) 
* clone this repository into a folder 
* cd into that folder
* optional: copy c64-roms (four .bin files) into subfolder roms (this is optional ... missing roms can be loaded into emulator while running it)
* `make` 
* `make main`
* `./start.sh`
* open your browser and head to http://localhost:8080/

_note_: start.sh starts an webserver with URL base path pointing to the folder where the build resides.


* `make clean`    cleans the build
* `make publish`  copies only those files which are needed by the browser to run into a separate PUBLISH_FOLDER. The PUBLISH_FOLDER is defined inside the Makefile.
