## Introduction

Welcome to the Tux64 development guide!  This will help those looking to do their own work on Tux64, whether you're hacking on the kernel for fun or are looking to contribute.

## Debugging in an emulator

It's recommended to use Ares with the N64 core for development, as it's an accurate emulator with support for development features, such as viewing memory, monitoring various I/O components, and most importantly - remote debugging via GDB.  It's open-source and cross-platform, and there's no wonderful features like adding a donation pop-up which blocks using the emulator for 30 seconds.  We will show how to attach GDB and debug as early as the first instruction of the boot process, complete with full symbolic debugging.