# Audacious-ProjectM
ProjectM (Milkdrop) visualizer plugin for Audacious.

## Backend selection behavior
- Audacious now shows a single ProjectM visualizer plugin entry.
- The plugin exposes both GTK3 and Qt6 widget backends in one module.
- Audacious selects the backend automatically based on the active UI toolkit (`get_gtk_widget()` for GTK UI, `get_qt_widget()` for Qt UI).

## Requirements
- [LibProjectM4](https://github.com/projectM-visualizer/projectm/releases/tag/v4.1.6)
- libaudacious-dev
- libgtk+-3.0-dev
- libepoxy-dev
- qt6-base-dev

## Build (Kubuntu/Ubuntu)

**1. Install dependencies**
```bash
sudo apt install audacious-dev build-essential cmake git meson ninja-build \
  libgl-dev libglm-dev libsdl2-dev libepoxy-dev libgtk-3-dev qt6-base-dev
```

**2. Build projectM 4** (Ubuntu only ships 3.x)
```bash
cd ~
git clone --recurse-submodules https://github.com/projectM-visualizer/projectm.git
cd projectm
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build -j"$(nproc)"
sudo cmake --install build
sudo ldconfig
pkg-config --modversion projectM-4    # must print 4.x
```

**3. Build and install the plugin**
```bash
cd ~/audacious-projectm
meson setup build
meson compile -C build
sudo meson install -C build
```

The installed module is `projectm` under `.../audacious/Visualization`.

**4. Symlink, only if needed**

Restart Audacious. If projectM is listed under Settings -> Plugins -> Visualization, skip this step. Otherwise check the system plugin folder:
```bash
ls /usr/lib/x86_64-linux-gnu/audacious/Visualization/ | grep -i projectm
```
If that prints nothing, create the link and restart Audacious:
```bash
sudo ln -s /usr/local/lib/x86_64-linux-gnu/audacious/Visualization/libprojectm.so \
  /usr/lib/x86_64-linux-gnu/audacious/Visualization/libprojectm.so
```

**5. Presets and enabling**

Put `.milk` preset files in `/usr/share/projectM/presets`. Enable projectM under Settings -> Plugins -> Visualization and play a song.
