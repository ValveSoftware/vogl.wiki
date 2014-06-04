Since successfully building 32 bit Vogl binaries on a multilib Arch Linux system, I thought it might be helpful to others to write up a few notes here about some of the snags I hit...

This approach is an alternative to using a 32 bit chroot, e.g. built with the scripts in the [vogl_chroot](https://bitbucket.org/raddebugger/vogl_chroot/src/3b278d4a40d9?at=master) repo.

# Prerequisites
I won't cover the details of setting up a multilib system, except for a few pointers:
* [Arch Linux](https://wiki.archlinux.org/index.php/multilib)
* [Debian](https://wiki.debian.org/Multiarch/HOWTO)
* [Ubuntu](https://help.ubuntu.com/community/MultiArch)

Essentially, to start with you will need to install your distro's gcc-multilib package and all the 32 bit packages for vogl's dependencies, which on Arch can include packages like `lib32-mesa, lib32-mesa-libgl, lib32-intel-dri, lib32-qt4, lib32-sdl2` depending on the driver you want to use.

# Building libunwind
_This problem may only apply to Arch Linux so skip this if you use another distro and can install a 32 bit libunwind package._

One issue I hit was that vogl depends on libunwind and although there is an Arch AUR package for lib32-libunwind; due to the way it is configured it is missing the _Ux86_getcontext which implements unw_getcontext() used by vogl.


You can fetch the libunwind source from here to build it manually:

`git clone git://git.sv.gnu.org/libunwind.git`

I configured it as follows:

`./configure --host=i686-pc-linux-gnu --target=i686-pc-linux-gnu --enable-debug --enable-debug-frame CFLAGS="-g3 -O0 -m32" LDFLAGS="-m32"`

* _Note: it's important that libunwind's configure sees the host and target match otherwise it defines a REMOTE_ONLY automake conditional which means src/x86/getcontext-linux.S (which implements _Ux86_getcontext) won't be built and vogl depends on this._
* _Note: also beware you may hit dependency tracking issues with src/elf32.c if you your tree was previously configured for an x86_64 build (I was seeing unresolved symbol errors for _Uelf32_get_proc_name and explicitly touching src/elf32.c seemed to be enough to fix it for me)_

# Compiling Vogl

Currently Vogl's -DBUILD_X64=Off cmake option isn't quite enough for the build system to know how to build 32 bit binaries (at least it wasn't for me). To work around this I made a top level Toolchain-gcc-m32.cmake file as follows:

    set(CMAKE_SYSTEM_NAME Linux)
    set(CMAKE_C_COMPILER gcc)
    set(CMAKE_C_FLAGS -m32)
    set(CMAKE_CXX_COMPILER g++)
    set(CMAKE_CXX_FLAGS -m32)
    set(CMAKE_SYSTEM_LIBRARY_PATH /lib32 /usr/lib32 /usr/local/lib32)
    set(CMAKE_IGNORE_PATH /lib /usr/lib /usr/lib64 /usr/local/lib)
    set(CMAKE_FIND_ROOT_PATH_MODE_PROGRAM NEVER)
    set(CMAKE_FIND_ROOT_PATH_MODE_LIBRARY ONLY)
    set(CMAKE_FIND_ROOT_PATH_MODE_INCLUDE ONLY)

And then ran cmake and built like:

    mkdir -p vogl/vogl_build/bin/debug32 && cd $_
    cmake -DCMAKE_TOOLCHAIN_FILE=../../../Toolchain-gcc-m32.cmake -DCMAKE_BUILD_TYPE=Debug -DBUILD_X64=Off ../../..
    make -j 10

If you had to manually build libunwind then you may need to explicitly tell cmake where to find these with options such as:

`-DLIBUNWIND_LIBRARY=/path/to/libunwind/lib/libunwind.so -DLIBUNWIND_INCLUDE_DIR=/path/to/libunwind/include`

## Building against your own manually built libs (e.g. mesa or sdl2)

Currently Vogl's build scripts are geared towards building against system libraries and don't generally use pkg-config to locate libraries which you may be used to.

If you are building mesa manually for example then you may want to use this branch of Vogl for now, which updates the build scripts to use pkg-config to locate libGL, libGLU and SDL2 and allows the paths to be explicitly over-ridden as cached cmake variables:

[https://github.com/rib/vogl/tree/rib/linux-pkg-config-fixes](https://github.com/rib/vogl/tree/rib/linux-pkg-config-fixes)