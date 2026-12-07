# mathplot_template

![Windows 25 build test](https://github.com/sebsjames/mathplot_template/actions/workflows/windows-cmakevstudio-2025.yml/badge.svg)
![Mac OS homebrew clang build test](https://github.com/sebsjames/mathplot_template/actions/workflows/mac-cmakeninja-clang.yml/badge.svg)
![Ubuntu clang 20 build test](https://github.com/sebsjames/mathplot_template/actions/workflows/ubuntu-cmakeninja-clang20.yml/badge.svg)
![Ubuntu clang 22 build test](https://github.com/sebsjames/mathplot_template/actions/workflows/ubuntu-cmakeninja-clang22.yml/badge.svg)
![Ubuntu gcc 15 build test](https://github.com/sebsjames/mathplot_template/actions/workflows/ubuntu-cmakeninja-gcc15.yml/badge.svg)
![Ubuntu gcc 16 build test](https://github.com/sebsjames/mathplot_template/actions/workflows/ubuntu-cmakeninja-gcc16.yml/badge.svg)

This example project demonstrates how you can write and build a program that uses [mathplot](https://github.com/sebsjames/mathplot).

Really, this project is just one `CMakeLists.txt` file containing the commands required to use mathplot and a single target (prog1), which compiles the example program `prog1.cpp`.

To make your own program, you could either replace prog1.cpp with your own code, or incorporate the relevant parts of the CMakeLists.txt file into your own CMakeLists.txt in another project.

## Dependencies

### Debian/Ubuntu

If you are using Debian or Ubuntu, the following `apt` command installs the mathplot library dependencies.

```bash
sudo apt install freeglut3-dev libglu1-mesa-dev libxmu-dev \
                 libxi-dev libglfw3-dev libfreetype-dev
```

Your tool chain needs to include CMake (version 3.28.5+), Ninja (version 1.11+) and a [compatible compiler](https://github.com/sebsjames/mathplot#compatibility).
On Linux (and Mac), you can use Clang version 20 or newer, or GCC version 15.2 or newer.

Choose one of:
```bash
sudo apt install cmake git ninja-build clang-20 clang-tools-20
```
or
```bash
sudo apt install cmake git ninja-build gcc-15
```

### Arch Linux

On Arch Linux the following command should install dependencies:
```bash
sudo pacman -S vtk lapack blas freeglut glfw-wayland
# Plus install Clang 20+ or GCC 15.2+
```

### Fedora Linux

On Fedora Linux, the following command should install the required dependencies
```bash
sudo dnf install cmake libglvnd-devel mesa-libGL-devel glfw-devel freetype-devel
# Plus install Clang 20+ or GCC 15.2+
```

### Other Linux Distributions

If you know the equivalents for other Linux distributions please pull-request them so I can include them in the mathplot documentation.

### Mac

If you're building on a Mac, you can refer to the [Mac README](https://github.com/sebsjames/mathplot/blob/main/README.build.mac.md#installation-dependencies-for-mac) for help.
You only need to obtain and build [glfw3](https://github.com/sebsjames/mathplot/blob/main/README.build.mac.md#glfw3); OpenGL and Freetype should already be installed by default.

### Windows

You can compile with Visual Studio and CMake on Windows.
This uses vcpkg to install the library dependencies.
Follow the [Windows README](https://github.com/sebsjames/mathplot/blob/main/README.build.windows.md) on the mathplot site to install and setup.

## Building

To build and run the example:

```bash
# Clone this example
git clone git@github.com:sebsjames/mathplot_template # or your fork of it

# Bring in the two submodules - sebsjames/mathplot and sebsjames/maths
# Your project will need these submodules too. They don't HAVE to be
# submodules, you can just copy or symlink the two codebases if you
# prefer.

cd mathplot_template # or whatever you named your fork/copy
git submodule init
git submodule update

# Build prog1 in a 'build' directory
mkdir build
cd build
CC=clang-20 CXX=clang++-20 cmake .. -GNinja
ninja
./prog1 # You should see a window containing some graphs
```

If you're using Ubuntu 26.10+ then gcc-15 (or later) is the default compiler, so you can:

```bash
# clone and submodule as above then:
cd build
cmake .. -GNinja
ninja
./prog1
```

It looks like gcc-15 may be the default compiler in the next version of Debian, too.
