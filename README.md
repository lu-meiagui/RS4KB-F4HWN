# UV-Fabric

A portable app for Linux and Windows made in GTK3 to create, simulate, and package overlay apps for the F4HWN firmware on Quansheng UV-K5 / UV-K1 radios.


> **Status:** Alfa 1.0

<!-- Replace with your own captures placed in docs/media/ -->
![UV-Fabric Main Editor](docs/media/editor-blocks.png)
![Visual 128x64 Screen Designer](docs/media/screen-designer.gif)
![Simulator and Build Flow](docs/media/simulator-demo.gif)

---

## Requirements

- **GTK3:** `gtk3-devel` (Fedora) / `libgtk-3-dev` (Debian/Ubuntu)
- **WebKit2GTK** (optional, for the embedded simulator): `webkit2gtk4.1-devel` (Fedora) / `libwebkit2gtk-4.1-dev` (Debian/Ubuntu). Without it, the simulator opens in your browser using `python3`.
- **Tools:** `gcc`, `make`, `pkgconf`, `python3`, `curl`, and `git`
- **ARM Toolchain:** `arm-none-eabi-gcc` (Fedora: `arm-none-eabi-gcc-cs` >= 15.2.0 and `arm-none-eabi-newlib`)

## Quick Install (Linux)

The easiest way is double-clicking **`UV-Fabric-install.desktop`**

![Install without sudo](sinsudo.gif)

![Install with sudo](consudo.gif)

```bash
./install.sh --no-sudo    # Downloads the ARM compiler to tools/ inside this folder (no root required)
./install.sh --sudo       # Installs system packages using your distro's package manager
