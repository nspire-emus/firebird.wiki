## Prerequisites
* Firebird v0.20 or later
* GDB with ARM support
* Ndless 3.9.x or later

## Procedure
* Enable GDB on port 3333 (or use a different port in the GDB invocation as well)
* Start the emulation and install Ndless
* Connect GDB (```arm-none-eabi-gdb -ex "target :3333" program.elf```) and set breakpoints etc.
* Start the program from the document browser
* Debug

Note that most IDEs allow using the GDB protocol to debug programs.
I only tested Qt Creator with this, just select ```Debug``` -> ```Start Debugging``` -> ```Attach to Running Debug Server```
