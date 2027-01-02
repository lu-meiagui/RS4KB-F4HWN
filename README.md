# UV-Fabric

A portable app for Linux and Windows made in GTK3 to create, simulate, and package overlay apps for the F4HWN firmware on Quansheng UV-K5 / UV-K1 radios.

## > **Status:** Alfa 1.0

---

## Quick Install (Linux)

The easiest way is double-clicking **`UV-Fabric-install.desktop`**

### Install without sudo
![Install without sudo](sinsudo.gif)

### Install with sudo
![Install with sudo](consudo.gif)

```bash
./install.sh --no-sudo    # Downloads the ARM compiler to tools/ inside this folder (no root required)
./install.sh --sudo       # Installs system packages using your distro's package manager
