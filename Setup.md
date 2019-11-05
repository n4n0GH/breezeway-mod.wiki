## Installation
Clone the repository to a directory of your choice:
```
git clone https://github.com/n4n0GH/breezeway-mod
```
Note: it is recommended to clone it somewhere where you can leave the built directory in case you want to uninstall the theme. If you accidentally deleted the directory, check below for how to uninstall manually.

### Dependencies

Installation is currently only provided from source. Before preceding with the actual install process, make sure you have the following dependencies installed:

#### Ubuntu / KDE Neon / Debian (probably)

1. cmake
2. g++ / clang
3. extra-cmake-modules
4. libkdecorations2-dev
5. libkf5guiaddons-dev
6. libkf5configwidgets-dev
7. libkf5windowsystem-dev
8. libkf5package-dev
9. libqt5x11extras5-dev
10. gettext
11. pkg-config (optional)

### Build & Install

Next create a subfolder called build, change directory to that subfolder, run `cmake` in that subfolder, `make` and `make install`:

```
mkdir build && cd build
cmake -DCMAKE_INSTALL_PREFIX=/usr ..
make
sudo make install
```

## Uninstall
In the build directory use the following command to remove the theme:
```
sudo make uninstall
```

If you don't have this directory anymore, you need to manually delete the following files and folders:
```
/usr/lib64/cmake/BreezewayMod/BreezewayConfig.cmake
/usr/lib64/cmake/BreezewayMod/BreezewayConfigVersion.cmake
/usr/lib64/qt/plugins/org.kde.kdecoration2/breezewaydecoration.so
/usr/share/kservices5/breezewaydecorationconfig.desktop
/usr/lib64/libbreezewaycommon5.so.5.16.5
/usr/lib64/libbreezewaycommon5.so.5
```