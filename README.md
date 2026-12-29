Orbis Explorer

An experimental native file explorer project for PlayStation 5.

Orbis Explorer is being developed in C using the Prospero SDK, with a web-based frontend built using HTML, CSS and JavaScript.

Project Status

Early Development — Experimental

Current progress:

- [x] Initial project structure.
- [x] Native ELF compilation.
- [x] Basic C application.
- [x] Initial web interface files.
- [ ] HTTP server implementation.
- [ ] Communication between PS5 and web interface.
- [ ] Filesystem browsing.
- [ ] File management.

Technologies

- C
- HTML5
- CSS3
- JavaScript
- Prospero SDK
- LLVM/Clang

Project Structure

Orbis-Explorer/
├── CMakeLists.txt
├── README.md
├── build.sh
├── linker.x
├── src/
│   └── main.c
├── web/
│   ├── app.js
│   ├── index.html
│   └── style.css
├── bin/
│   └── orbis_explorer.elf
└── build/

Building

Requirements:

- Prospero SDK
- Compatible LLVM/Clang toolchain
- Make

Compile the project:

make clean
make

The expected output is:

bin/orbis_explorer.elf

Running

The generated ELF is intended for a compatible PS5 homebrew environment.

The HTTP server is not yet implemented, so the web interface is not currently connected to the PS5 application.

Roadmap

- [ ] Native application initialization.
- [ ] HTTP server.
- [ ] Local network communication.
- [ ] Web interface integration.
- [ ] Directory navigation.
- [ ] File information.
- [ ] File management.

Disclaimer

Orbis Explorer is an independent experimental homebrew project and is not affiliated with Sony Interactive Entertainment.

License

To be determined.
