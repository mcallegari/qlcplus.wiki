## Prepare the build system (MSYS2)

Download the MSYS2 64bit installer from here: https://msys2.github.io/

Follow the instructions of that page otherwise install it using all the defaults (in c:\msys64)<br>
First update the whole system from the **MSYS2 MSYS** shell. Repeat the command until there is nothing left to do (the shell may close itself during the first update, which is normal):

```shell
pacman -Syu
```

Then open the **MSYS2 CLANG64** shell and install the packages required to build QLC+, by typing:

```shell
# toolchain
pacman -S --needed mingw-w64-clang-x86_64-clang mingw-w64-clang-x86_64-llvm-tools \
                   mingw-w64-clang-x86_64-tools mingw-w64-clang-x86_64-cmake \
                   mingw-w64-clang-x86_64-ninja

# QLC+ dependencies
pacman -S --needed mingw-w64-clang-x86_64-libsndfile mingw-w64-clang-x86_64-lame \
                   mingw-w64-clang-x86_64-flac mingw-w64-clang-x86_64-libusb \
                   mingw-w64-clang-x86_64-python-lxml mingw-w64-clang-x86_64-nsis

# helpers (these are MSYS packages, not clang64 ones)
pacman -S --needed git wget unzip
```

A few notes on the package list:
* `mingw-w64-clang-x86_64-tools` provides `gendef.exe`, needed by the DMX USB step below.
* `mingw-w64-clang-x86_64-llvm-tools` provides `dlltool` and `windres`.
* `mingw-w64-clang-x86_64-libsndfile` pulls in `flac`, `lame`, `libogg`, `libvorbis`, `mpg123` and `opus`, which together cover every audio DLL that gets packaged.
* `cmake` already pulls in `ninja` and `pkgconf`, but listing them explicitly does no harm.
* Optionally install `mingw-w64-clang-x86_64-ccache` to speed up repeated builds.

**Note:** QLC+ on Windows is built with **Clang** in the MSYS2 CLANG64 environment. The older MINGW64 and UCRT64 environments (and their GCC toolchains) are no longer used.

## Install the Qt libraries

The latest Qt version can be downloaded via online installers here: https://download.qt.io/official_releases/online_installers/<br>
Make sure to select the latest Qt version for **LLVM-MinGW 64bit** and the following additional libraries:
* Qt Multimedia
* Qt Serial Port
* Qt Websockets
* Qt Image Formats
* Qt 3D (to build v5)

**Important:** it must be the **LLVM-MinGW** kit, *not* the MinGW (GCC) one. The MSYS2 CLANG64 environment links against **libc++**, while Qt's `mingw_64` build uses GCC's libstdc++. The two are not ABI compatible, so mixing them produces a pile of link errors mentioning `std::__1::` types, for example:

```
ld.lld: error: undefined symbol: __declspec(dllimport) QTimer::singleShot(std::__1::chrono::duration<...>, ...)
ld.lld: error: undefined symbol: __declspec(dllimport) __argc
```

`std::__1::` is libc++'s inline namespace, so if you see those, you picked the wrong Qt kit. The correct one installs into a directory named `llvm-mingw_64`.

## Acquire the QLC+ sources

These instructions suppose you have a folder called "projects" in C:. If it doesn't exist, create it and 'cd' into it.<br>

If you wish to get the latest released QLC+ version download the source tarball from here:<br>
[https://github.com/mcallegari/qlcplus/releases/latest/](https://github.com/mcallegari/qlcplus/releases/latest/)

If you wish to get the very latest bleeding edge (but only if your intention is to do development or are just curious), download the [GitHub client](https://windows.github.com/) or use the command line:

```shell
git clone https://github.com/mcallegari/qlcplus.git
```

This will create a directory called qlcplus which will contain the latest sources from GIT repository. After you have made the initial clone and later wish to keep living on the bleeding egde, you can just update the sources (instead of making a new clone every time):

```shell
cd /c/projects/qlcplus
git pull
```

### Debug or release mode

By default QLC+ is configured as a development build, which implies a Debug build. Please note that a debug version is bigger than a release one and might have worse performances.
If what you need is a production build, pass the build type on the CMake command line:

```shell
cmake -S . -B build -DCMAKE_PREFIX_PATH="$QTDIR/lib/cmake" -DCMAKE_BUILD_TYPE=Release
```

Alternatively, `-DDEVEL=OFF` marks the build as an official release (which also defaults the build type to Release, and drops the "GIT" marker from the version string).

## DMX USB Support

To compile the DMX USB plugin, you need to:

Download the latest SDK from [FTDI Driver page](http://www.ftdichip.com/Drivers/D2XX.htm).<br>
Extract the package contents for example to C:\projects\D2XXSDK<br>
Edit `plugins/dmxusb/src/CMakeLists.txt` to point to the directory you picked:

```cmake
set(FTD2XXDIR "C:/projects/D2XXSDK")
```

Since the SDK provided by ftdichip.com is not compatible with the MSYS2 system, it is necessary to manually create a compatible libftd2xx.a file that will be used at build time:

```shell
cd /c/projects/D2XXSDK/amd64
gendef.exe - ftd2xx64.dll > ftd2xx.def
dlltool -m i386:x86-64 -k -d ftd2xx.def -D ftd2xx64.dll -l libftd2xx.a
```

**Note:** in the CLANG64 environment `dlltool` is LLVM's `llvm-dlltool`, which does not accept binutils' long options (`--input-def`, `--dllname`, `--output-lib`). Use the short form shown above.

If you don't need the DMX USB plugin and would like to disable building it completely, edit `<QLC>/plugins/CMakeLists.txt` and put a hash (#) on the line that includes the plugin, like this:

```cmake
# add_subdirectory(dmxusb)
```

## Build QLC+

Now to compile QLC+ you first need to export a variable named `QTDIR` to link to the official Qt libraries:<br>
```shell
# adapt the path to where your Qt libraries are installed
export QTDIR=/c/projects/Qt/6.11.3/llvm-mingw_64
```

Then build QLC+ like this:

```shell
cd /c/projects/qlcplus
cmake -S . -B build -DCMAKE_PREFIX_PATH="$QTDIR/lib/cmake"
ninja -C build
ninja -C build install
```

To build QLC+ 5 (QML UI) instead, add `-Dqmlui=ON` to the `cmake` line. It is a good idea to use a separate build directory for it, so the two configurations don't overwrite each other:

```shell
cmake -S . -B build-qmlui -DCMAKE_PREFIX_PATH="$QTDIR/lib/cmake" -Dqmlui=ON
ninja -C build-qmlui
ninja -C build-qmlui install
```

It will install QLC+ and all the basic required DLLs in `C:\qlcplus`.
To complete the dependencies installation do this:

```shell
cd /c/qlcplus
$QTDIR/bin/windeployqt --no-compiler-runtime qlcplus.exe qlcplusengine.dll qlcplusui.dll qlcpluswebaccess.dll Plugins/dmxusb.dll
```

If you're building QLC+ 5.x do this:

```shell
$QTDIR/bin/windeployqt --no-compiler-runtime --qmldir /c/projects/qlcplus/qmlui/qml qlcplus5.exe qlcplusengine.dll Plugins/dmxusb.dll
```

**Why `--no-compiler-runtime`:** the C++ runtime (`libc++.dll` and `libunwind.dll`) is installed by `ninja install` from the MSYS2 CLANG64 toolchain, which is what QLC+ is built against. Qt's LLVM-MinGW kit bundles its own, older copies, and its `libc++.dll` does *not* export the unwind ABI. If `windeployqt` is allowed to overwrite the runtime with Qt's version, every executable fails to start with:

```
The procedure entry point _Unwind_Resume could not be located
in the dynamic link library C:\qlcplus\qlcplus5.exe
```
