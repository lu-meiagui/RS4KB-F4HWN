# UV-Fabric

A portable app creator for Linux and Windows built with GTK3 in C to create, simulate, and package overlay apps for the F4HWN firmware on Quansheng UV-K5 (8) v3 and UV-K1 radios.

This app is heavily inspired by: Scratch, Android Studio, GameMaker Studio 8.0, and MIT AI2 Companion.

## > **Status:** 
(02/01/2027) Alfa 1.0 Linux (not relased)

## Quick Install (Linux)

The easiest way is double-clicking **`UV-Fabric-install.desktop`**:


### Install without sudo
![Install without sudo](sinsudo.gif)

### Install with sudo
![Install with sudo](consudo.gif)

### Install by terminal

```bash
./install.sh --no-sudo    # Downloads the ARM compiler to tools/ inside this folder (no root required)
./install.sh --sudo       # Installs system packages using your distro's package manager
