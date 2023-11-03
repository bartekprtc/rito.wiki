# Linux

Rito can be built on Linux with **gcc**.

## Dependencies

- **gcc** 13 (or above), due to `<format>` library being used
- **make** or **ninja** (whichever you prefer)
- **cmake** 3.25 (or above)
- **POCO** 1.14 (or above, although it'll probably work with any 1.* version)

### gcc

gcc is available as package on any major Linux distribution. You can install it with system package manager. 

Ubuntu/Debian:

``` bash
$ sudo apt install gcc
```

Arch/Manjaro:

``` bash
$ sudo pacman -S gcc
```

### make/ninja

Make or ninja is used to build Rito library. Either of these can be obtained via package manager.

Ubuntu/Debian:

``` bash
$ sudo apt install make
$ sudo apt install ninja-build
```

Arch/Manjaro:

``` bash
$ sudo pacman -S make
$ sudo pacman -S ninja
```

You can also get ninja from [ninja website](https://ninja-build.org/)

### cmake

Similarly to gcc, cmake should be available via package manager on any major Linux distribution.

Ubuntu/Debian:

``` bash
$ sudo apt install cmake
```

Arch/Manjaro:

``` bash
$ sudo pacman -S cmake
```

Alternatively, you can download either binary or source from [CMake website](https://cmake.org/download/#latest).

### POCO

[POCO](https://pocoproject.org/) is a collection of C++ libraries. Rito uses some components of POCO library:
- Foundation
- JSON
- Net
- NetSSL

#### System package (recommended)

It's easiest to get Poco as system package. For example:

Ubuntu/debian:

``` bash
$ sudo apt install libpoco-dev
```

Arch/Manjaro:

``` bash
$ sudo pacman -S poco
```

#### Use vcpkg

If you don't have POCO available as a system package, you can use [vcpkg](https://vcpkg.io/en/) to download and build POCO from sources. You can either install it yourself (for example by following [official guide](https://vcpkg.io/en/getting-started)), or you can [clone Rito with submodules](https://github.com/bartekprtc/rito/wiki/Cloning-Rito) (recursively) and use vcpkg submodule.

If you use vcpkg as submodule, below commands should download and install POCO with required components and its dependencies. Go to Rito directory and type:

``` bash
$ cd tools/vcpkg
$ ./bootstrap-vcpkg.sh
$ ./vcpkg install poco[netssl]
```

Be aware that building POCO with its dependencies from sources can take some time, depending on your machine!

#### Other ways

If you can't/don't want to use above solutions, you can go to [POCO website](https://pocoproject.org/download.html) and follow instructions there to either download binaries or build POCO from sources. Note that Rito requires Poco-NetSSL component, which depends on OpenSSL library!

## Build

### Generate build files

In order to build Rito, you have to generate build files. Basic command looks like this:

``` bash
$ cmake -S <source_dir> -B <build_dir>
```

**Generator**

You can specify build system generator with `-G` switch:
- `-G "Unix Makefiles"` for `make` (default)
- `-G Ninja` for `ninja`

**Build type**

You can specify build type (Debug, Release) by setting `CMAKE_BUILD_TYPE` variable:
- `-DCMAKE_BUILD_TYPE=Debug` for debug build
- `-DCMAKE_BUILD_TYPE=Release` for release build (default)

**Installation path**

You can specify installation prefix (where Rito will be installed after building `install` target) by setting `CMAKE_INSTALL_PREFIX` variable:
- `-DCMAKE_INSTALL_PREFIX=install` will set installation path to `./install`
- Not specifying `CMAKE_INSTALL_PREFIX` will use default system paths for libraries (for example /lib, /usr, /bin)

**If using vcpkg**

If you used vcpkg to get POCO, you have to specify vcpkg toolchain file by providing `CMAKE_TOOLCHAIN_FILE`:
- `"-DCMAKE_TOOLCHAIN_FILE=<path_to_vcpkg_toolchain>"`

specifically, if you used vcpkg as submodule, use this toolchain (assuming you run cmake from Rito directory):
- `"-DCMAKE_TOOLCHAIN_FILE=tools/vcpkg/scripts/buildsystems/vcpkg.make"`

If you installed vcpkg yourself, replace path to vcpkg with correct location.

**Library type**

You can specify type of library (shared (dynamic)/static) by setting `BUILD_SHARED_LIBS` variable:
- Use `-DBUILD_SHARED_LIBS=On` if you want shared build (default)
- Use `-DBUILD_SHARED_LIBS=Off` if you want static build

**Full command examples**

If you installed POCO via package manager, want default installation path, default generator, default build type (Release) and default library type (shared), you can simply do:

``` bash
$ cmake -S . -B build
```

But if you installed POCO with vcpkg, want to build with ninja, want debug configuration, want to build Rito as static library and install it locally, you can do:

``` bash
$ cmake -S . -B build "-DCMAKE_TOOLCHAIN_FILE=tools/vcpkg/scripts/buildsystems/vcpkg.cmake" -G Ninja -DCMAKE_BUILD_TYPE=Debug -DBUILD_SHARED_LIBS=Off -DCMAKE_INSTALL_PREFIX=build/install
```

### Build library

Once build files are generated, simply invoke build command:

``` bash
$ cmake --build build
```

or

``` bash
$ cd build
$ cmake --build .
```

## Install

Once library is built, you can install it with:

``` bash
$ cmake --build build -t install
```

or

``` bash
$ cd build
$ cmake --build . -t install
```

Remember that library will be installed to default location (/lib, /usr and /bin) if `CMAKE_PREFIX_PATH` was not specified during configuration process!

Note, that if you install Rito to default location, you might need to prefix install command with `sudo`!

***

# Windows

## Dependencies

### POCO

#### Build from sources

#### vcpkg

## Build

## Install

