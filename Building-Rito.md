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



#### Build from sources

## Build

## Install

# Windows

## Dependencies

### POCO

#### Build from sources

#### vcpkg

## Build

## Install

