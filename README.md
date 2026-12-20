This app was created with Codex under the direction of Blakkguard.

This credit applies to the builder in this repository.

# Aseprite Linux Builder

Aseprite is a professional pixel art and animation tool. You can purchase it directly from the website for $19.99. This allows the develpers to continue to support Aseprite and continue to add new features. It comes with a Steam key.

- [Aseprite Official](https://www.aseprite.org/buy/)
- [Aseprite on Steam](https://store.steampowered.com/app/431730/Aseprite/)
- [Aseprite on itch.io](https://dacap.itch.io/aseprite)

These scripts let you build Aseprite from source on Linux for personal use, which is permitted under the Aseprite license. If you find it useful, please consider purchasing it to support the developers who made it.

Build Aseprite in a Podman container and run it from the build directory or install it system-wide. The build image uses Ubuntu 24.04 to provide consistent compiler and library versions across Linux hosts.

---

## Quick start

Install Git and Podman for your Linux system. From the checkout, build and start Aseprite:

```bash
git clone https://github.com/blakkguard/aseprite-linux-builder.git
cd aseprite-linux-builder
bash ./podman_build.sh
./aseprite-install/bin/aseprite
```

For a system-wide install, run `sudo bash ./move.sh` after building. This installs Aseprite under `/usr/local` and adds it to the application menu. The optional `bash ./install.sh` wrapper runs the build and system-wide install together. If Podman is missing, it attempts to install it using a package manager it recognizes.

### How It Works

```
install.sh        → optional wrapper for the build and system-wide install
  podman_build.sh → spins up a clean Ubuntu 24.04 container
    apt_deps.sh   → inside container: installs build tools, compiles libjpeg-turbo
    build.sh      → inside container: downloads Skia, clones and compiles Aseprite
  move.sh         → copies to /usr/local, creates app menu entry, cleans up
```

### Scripts

| Script | What it does |
|---|---|
| `install.sh` | Caches sudo, installs Podman, builds, and installs — all in sequence |
| `podman_build.sh` | Spins up the Ubuntu 24.04 container, runs the build, stages output locally |
| `apt_deps.sh` | Runs **inside the container** — installs build tools and compiles libjpeg-turbo |
| `build.sh` | Runs **inside the container** — downloads Skia, clones and compiles Aseprite |
| `move.sh` | Copies to `/usr/local`, creates app menu entry, cleans up all build artifacts |

### File Locations After Install (Linux)

| File | Location |
|---|---|
| Aseprite binary | `/usr/local/bin/aseprite` |
| Shared data | `/usr/local/share/aseprite/` |
| Icons | `/usr/local/share/aseprite/data/icons/` |
| Libraries | `/usr/local/lib/` |

---

## Why Building Aseprite From Source Is Hard

Aseprite uses Skia as its rendering backend — the same graphics library that powers Google Chrome. Skia is a massive codebase and on Linux most backends either fail to build or conflict with what your distro ships. Finding the right CMake flags took significant time to work out.

The second problem is libjpeg-turbo. Distros ship different versions, and Aseprite is particular about which one it links against. The solution is to build a known-good version inside the container before the Aseprite build starts.

Package names and library paths also vary between Linux distributions.

The Podman container solves all three on Linux — the build always happens inside a clean Ubuntu 24.04 environment regardless of what you're running on the host. On Windows, VS Build Tools 2022 provides the same known environment natively, so a container isn't needed.
