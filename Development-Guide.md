## Introduction

Welcome to the Tux64 development guide!  This will help those looking to do their own work on Tux64, whether you're hacking on the kernel for fun or are looking to contribute.

## Bootloader and kernel debugging in an emulator

It's recommended to use Ares with the N64 core for development, as it's an accurate emulator with support for development features, such as viewing memory, monitoring various I/O components, and most importantly - remote debugging via GDB.  It's open-source and cross-platform, and there's no wonderful features like adding a donation pop-up which blocks using the emulator for 30 seconds.  We will show how to attach GDB and debug as early as the first instruction of the boot process, complete with full symbolic debugging.

### Building GDB

I'm not going to go into much detail for this, as by now you should be familiar with compiling a cross-toolchain.  You need to build GDB with ```--host=${TUX64_TARGET_HOST}``` and ```--target=${TUX64_TARGET_N64_KERNEL}```.

### Building Ares

Building Ares is different to the rest of the guide because it uses CMake as its build system instead of GNU Autotools.  Make sure you enable the N64 core.  The final binary will be under ```(build directory)/desktop-ui/ares```.

### Configuring Ares for debugging

Before attempting to attach GDB, you should do the following:
   * Disable the recompiler and use the interpreter under Settings > Options > Force Interpreter
   * Enable GDB server under Settings > Debug > Enabled
   * Enable GDB IPv4 support under Settings > Debug > Use IPv4
   * Set on-focus-loss behavior to "Block input" under Settings > Drivers > When focus is lost
   * Launch the GDB server on boot under Settings > Boot Options > Launch Debugger