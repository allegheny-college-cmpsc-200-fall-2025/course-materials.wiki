## Toolchains

In order to execute programs written on a wide range of processor architectures, but intended for
the Raspberry Pi Pico (`RP2040`) architecture, we need to "cross-compile" our binaries. Completing
the setup allowing for this process is more-or-less complicated depending on a few factors, namely:

- your operating system
- your PC's processor architecture

The instructions below work on the vast majority of systems, though we'll need to tweak some approaches
for some.

### Common configuration

#### Isolating your installations

To isolate the impact of downloading tools which may replace others central to the function of your operating system, 
we need to install tools in a separate location. This ensures that you have a unique installation of the pieces of the 
"toolchain" dedicated to building and cross-compiling the binaries we need in a safe, "uncontaminated" way.

* in a memorable, accessible location, make a folder called `VSARM`

Use this folder for the remainder of our setup unless otherwise dictated.

#### Pico SDK

Using the `VSARM` folder, do the following:

We first need the Pico SDK (software development kit), package which gives us Pico platform-specific macros, functionality, and commands. Our work requires `1.5.1`, so you'll need to add an additional step after you've `clone`d the repository: resetting the repo's contents to a specific commit.

* `clone` the SDK repository using the following commands
```bash
git clone -b master --recurse-submodules https://github.com/raspberrypi/pico-sdk.git
cd pico-sdk
git reset --hard 6a7db34
```
* run the following command in your terminal, replacing the relevant parts with your paths:

```bash
echo 'export PICO_SDK_PATH="PATH_TO_YOUR_PICO_SDK"' >> YOUR_PROFILE_FILE
source YOUR_PROFILE_FILE
```

|Operating system |Likely profile file |
|:----------------|:-------------------|
|MacOS            |`~/.zshrc`          |
|Windows<sup>†</sup>         |`~/.bashrc`         |
|Unix             |`~/.bashrc`, `~/.bash_profile`, or `~/.profile` |

* reload the your profile file by _sourcing_ it: `source ~/.YOUR_PROFILE_FILE`
* to test if the value is set correctly, type `echo $PICO_SDK_PATH`
  * if set correctly, you should see the correct path to your SDK installation

<sup>†</sup> Windows users: after installing some OS-specific tools highlighted below (`MSYS2`), you'll have this file if you do not already.

### OS-specific instructions

* [Mac OSX](#mac-osx)
* [Windows](#windows)
* [*nixes](#nixes)

#### Mac OSX

> All of the installation commands listed below assume that your terminal session is `cd`'d to your `VSARM` folder.

Some tools that we need may already be installed by `brew`. If they are, your installation will update rather than reinstall.

If you do not have `Homebrew`, you should install it:
```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

##### `ARM` cross-compiler

The target architecture we're compiling for is the ARM (Advanced RISC Machine) architecture. Your PC is likely _not_ `ARM` architecture. 
To write programs on a non-`ARM` PC for use with `ARM` systems, we need to install a version of the `C` compiler that achieves this:

```bash
brew install --cask gcc-arm-embedded
```

##### `CMake`

`CMake` automates building and testing of `C` language family programs; it is not a build system itself, but generates build files 
for other systems based on configuration file makeup.

```bash
brew install cmake
```

##### Building `OpenOCD`

`OpenOCD` is an on-chip debugger, meaning that it can examine the contents of registers and stored and volatile memory in assemblies, `C` and other code. 
We need to _build_ this tool for your _host_ architecture (i.e. your computer).

* install dependencies
```bash
brew install libtool automake libusb wget pkg-config gcc texinfo
```
* `cd` to your `VSARM` folder and `clone` the `OpenOCD` repository:
```bash
git clone https://github.com/raspberrypi/openocd.git --branch master --depth=1
```
The following sequence will build the `OpenOCD` from source for your system. Execute these in order.
```bash
cd openocd
export PATH="/usr/local/opt/texinfo/bin:$PATH"
./bootstrap
./configure --disable-werror
make -j4
```
To test your installation, from the `openocd` folder, run:
```bash
src/openocd
```

Finally, create an environment variable pointing to your `OpenOCD` path:
```bash
echo 'export OPENOCD_PATH="PATH_TO_YOUR_OPENOCD"' >> YOUR_PROFILE_FILE
source YOUR_PROFILE_FILE
```

#### Windows

> All of the installation commands listed below assume that your terminal session is `cd`'d to your `VSARM` folder.

Using the `MSYS2` build platform simplifies a lot of what we need to do to install correct tooling. It looks _a lot like `git Bash`_, 
but offers us much more flexibility in downloading required packages.

##### `MSYS2`

* install `MSYS2` to your `VSARM` folder by downloading the installer [located here](https://www.msys2.org/#installation)
* when prompted for a directory into which to install `MSYS2`, navigate to and select your `VSARM` folder path

##### Create an `MSYS2` terminal session in `VSCode`

By default, your VSCode installation either launches a `cmd` window or `git Bash` window. We want _neither_ of these. To set up a new terminal type in `VSCode`:

* open the `VSCode` command palette by pressing `CTRL` + `SHIFT` + `P`
* type `settings JSON` to search for the option `Preferences: Open User Settings (JSON)`; click this option
* locate the setting labeled `terminal.integrated.profiles.windows` and add the following entry to the `JSON`:
```json
        "CMPSC 200": {
            "path": "C:\\WINDOWS\\system32\\cmd.exe",
            "icon": "terminal-bash",
            "args": [
                "/c",
                "c:\\VSARM\\msys\\msys2_shell.cmd -defterm -here -no-start -mingw64"
            ]
        },
```
* save and restart `VSCode`

In the above example, the terminal is called `CMPSC 200` to keep it separate. You can choose to name it whatever you'd like, as long as 
you recall that we need to locate and use this terminal to do much of our work.

###### Using `MSYS2` terminal

Most of the work we're going to do needs to be done using the `CMPSC 200` terminal. You can access the terminal by clicking the `+` icon next to your 
current terminal's name. The previous step created an entry for `CMPSC 200`. To open the correct terminal, locate the `CMPSC 200` entry in the list.

##### `MSYS2` packages

The `MSYS2` build system features a *nix-like package manager called `pacman`. This makes installing dependencies much easier than several alternative approaches. 

These commands will also install the `ARM` cross-compiler, `mingw` `C`-language components and other tools required for building our projects and necessary infrastructure.

Run the following `pacman` installs to download the toolchain and our dependencies:
```bash
pacman -Syu 
pacman -S mingw-w64-x86_64-arm-none-eabi-toolchain mingw-w64-x86_64-cmake mingw-w64-x86_64-toolchain git make \
libtool pkg-config autoconf automake texinfo mingw-w64-x86_64-libusb
```

##### Building OpenOCD

`OpenOCD` is an on-chip debugger, meaning that it can examine the contents of registers and stored and volatile memory in assemblies, `C` and other code. 
We need to _build_ this tool for your _host_ architecture (i.e. your computer).

* `cd` to your `VSARM` folder and `clone` the `OpenOCD` repository:
```bash
git clone https://github.com/raspberrypi/openocd.git --branch rp2040 --depth=1
```
The following sequence will build the `OpenOCD` from source for your system. Execute these in order.
```bash
cd openocd
./bootstrap
./configure --disable-werror
make -j4
```
To test your installation, from the `openocd` folder, run:
```bash
src/openocd.exe
```

Finally, create an environment variable pointing to your `OpenOCD` path:
```bash
echo 'export OPENOCD_PATH="PATH_TO_YOUR_OPENOCD"' >> YOUR_PROFILE_FILE
source YOUR_PROFILE_FILE
```

##### Edit your system's `PATH` variable

To propagate all of our changes to the operating system, we need to add the `MSYS2` tools to our global system path.

* open `Control Panel`
* search in the search bar at the upper right for "environment" (as pictured)

![image](https://github.com/allegheny-college-cmpsc-200-fall-2023/course-materials/assets/1552764/fd6a7fed-d188-47de-9bff-7d716ff566df)
* choose `Edit environment variables for your account`
* select `Path` and click `Edit`

![image](https://github.com/allegheny-college-cmpsc-200-fall-2023/course-materials/assets/1552764/82aadeee-5938-4b97-8b70-3b5d3a8bdc9d)

* in the listing of `Path` locations, add entries corresponding to the following binaries

![image](https://github.com/allegheny-college-cmpsc-200-fall-2023/course-materials/assets/1552764/5fd3533b-f22c-4d3f-ae2f-572a43b2fc92)

##### Additional Windows environment variables

Similar to adding locations to your `PATH` variable, you may need to create two _new_ environment variables to house `PICO_SDK_PATH` and `OPENOCD_PATH`. 
Without disclosing the whole reason for why this has to happen, suffice it to say that by installing a terminal that _simulates_ a *nix command line we're 
really creating a parallel universe somewhat ignorant of our actual system.

* open `Control Panel`
* search in the search bar at the upper right for "environment" (as pictured)

![image](https://github.com/allegheny-college-cmpsc-200-fall-2023/course-materials/assets/1552764/82aadeee-5938-4b97-8b70-3b5d3a8bdc9d)

At this window:

* click `New` and create an environment variable titled `PICO_SDK_PATH` which points to the location of your `pico-sdk` set above
* click `New` again and create an environment variable titled `OPENOCD_PATH` which points to the location of your `openocd` install

#### *nixes

This section assumes an Ubuntu or Debian host system.

##### `ARM` cross-compiler

The target architecture we're compiling for is the ARM (Advanced RISC Machine) architecture. Your PC is likely not ARM architecture. 
To write programs on a non-ARM PC for use with ARM systems, we need to install a version of the C compiler that achieves this:
```bash
sudo apt install gcc-arm-none-eabi
```

##### `cmake`

`CMake` automates building and testing of `C` language family programs; it is not a build system itself, but generates build files for 
other systems based on configuration file makeup.
```bash
sudo snap install cmake --classic
```

##### Building `OpenOCD`
`OpenOCD` is an on-chip debugger, meaning that it can examine the contents of registers and stored and volatile memory in assemblies, `C` and other code. 
We need to _build_ this tool for your _host_ architecture (i.e. your computer).

* install dependencies
```bash
sudo apt install automake autoconf build-essential texinfo libtool libftdi-dev libusb-1.0-0-dev pkg-config
```
* `cd` to your `VSARM` folder and `clone` the `OpenOCD` repository:
```bash
git clone https://github.com/raspberrypi/openocd.git --branch rp2040 --depth=1
```
The following sequence will build the `OpenOCD` from source for your system. Execute these in order.
```bash
cd openocd
./bootstrap
./configure
make -j4
sudo make install
```

Finally, create an environment variable pointing to your `OpenOCD` path:
```bash
echo 'export OPENOCD_PATH="PATH_TO_YOUR_OPENOCD"' >> YOUR_PROFILE_FILE
source YOUR_PROFILE_FILE
```

### Additional common configuration

#### IDE configuration

To use the tooling we're setting up, we need to modify `VSCode` configuration.

* if you have not downloaded and installed `VSCode`, [install `VSCode`](https://code.visualstudio.com/download)

##### Extensions

* in the `Extensions` menu, install the following tools:
* `CMake Tools` (the version authored by Microsoft)
* `Cortex-Debug` (authored by user `marus25`)
* `Serial Monitor` (authored by Microsoft)

##### `Settings.json`

* in `VSCode`, open the user settings file by typing:

|Operating System |Key combination |
|:----------------|:---------------|
|Windows, Unix    | `CTRL` + `SHIFT` + `P` |
|Mac              | `⌘` + `SHIFT` + `P`   |

* _without removing_ the `>` character, search for `settings.json`
* choose the `User` settings file

Replace the paths below with the appropriate paths to your various toolchain installs. This configuration is OS-specific and these 
values should be placed at the bottom of the file.

```json
    "cmake.additionalCompilerSearchDirs": [
        ""
    ],
    "cmake.cmakePath": "",
    "cortex-debug.openocdPath": "",
    "cortex-debug.gdbPath": "",
```
To find the appropriate paths, it may be helpful to use the `which` command to discover the locations of tools. Here is a table of the 
tools that the above settings reference. You may need to use the `which` command do to this, e.g.
```bash
which arm-none-eabi-gcc
```

|Setting |Type of value |
|:-------|:-------------|
|`cmake.additionalCompilerSearchDirs` | Path to folder holding the `arm-none-eabi-gcc` binary |
|`cmake.cmakePath` | Path to `cmake` executable |
|`cortex-debug.openocdPath`| Path to compiled `OpenOCD` binary |
|`cortex-debug.gdbPath`| Path to `gdb` or `gdb-multiarch` (`gdb-multiarch` preferred) |

###### Mac `M1`/`M2` note

If you have an `M1` or `M2` mac, see the following `gist`:

* [Apple M1 ARM GDB Build from Source with Python Support](https://gist.github.com/dluman/d121472beef219f456417ee0b7647840)

To use this script:

* make a `gdb` folder in your `VSARM` folder
* copy and paste the script into a new file called `build.sh`
* run the file from your terminal by typing `sh build.sh`
* follow the instructions in the comments at the top of the `build.sh` script file

Anywhere that you need to supply a value for `gdb`, use the path to the `gdb` folder just created.

For most users, the above script will work. However, there are some cases where we need to add an extra flag to the list of flags in the script. 
For users encountering a failing build due to a "prototype" error, add the `-Wno-strict-prototypes` flag to the list included in the comment at 
the top of the build script.

###### Windows note

Windows users will need to add a couple more paths to the above.
```json
    "mingw64.root": "",
    "msys2.root": "",
```
In addition, Windows users should note that any of the paths revealed in the `MSYS2` terminal are _partial paths_. To get the full path of a tool 
installed in `MSYS2`, append the path to your `MSYS2` install. For example, the instructor paths look like:
```bash
C:\\VSARM\\msys\\mingw64\\
```
The above two settings are _folder paths only_ and do not reference specific executables. For either, you're looking for:
* `mingw64.root`:`FOLDER_PATH_TO_MINGW64`
* `msys.root`:`FOLDER_PATH_TO_MSYS2_INSTALL`


