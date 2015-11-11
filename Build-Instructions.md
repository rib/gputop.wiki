We should be able to improve on this, but here's something a brain dump of how to build the drivers needed by GPU Top (these are still in development) and some other dependencies.

In terms of drivers, there are two modes in which GPU Top access Gen performance metrics.

1. System Wide Metrics

 In this mode GPU Top collects metrics directly from the kernel via an 'i915 perf' interface.

2. Single Context Metrics

 In this mode GPU Top collects metrics via Mesa, OpenGL using an extension called [GL_INTEL_performance_query](https://www.opengl.org/registry/specs/INTEL/performance_query.txt). Internally Mesa gets metrics through the same 'i915 perf' interface as for system wide metrics.

Building The Driver:

Checkout these Git repos:

https://github.com/rib/drm
https://github.com/rib/mesa
https://github.com/rib/linux




assuming installing things to a common prefix like
/home/$USER/local then create a bashrc file to setup environment variables like
PKG_CONFIG_PATH like LD_LIBRARY_PATH:

export PKG_CONFIG_PATH=/path/to/prefix/lib/pkgconfig:$PKG_CONFIG_PATH
export LD_LIBRARY_PATH=/path/to/prefix/lib:$LD_LIBRARY_PATH


For building drm:
./autogen.sh --prefix=/path/to/prefix
make install

For mesa:
./autogen.sh
./configure --prefix=/path/to/prefix --with-dri-drivers=i965
--with-dri-driverdir=/path/to/prefix/lib/dri --enable-gles2
--with-egl-platforms=drm,x11 --with-gallium-drivers= --disable-debug
make
make install

For the kernel:
make localmodconfig
(make localmodconfig will build a minimal kernel configuration that
includes support everything that your machine is currently uses, which
will minimize how long it takes to build the kernel - say yes for any
questions)

make menuconfig
->General setup
Change 'Local version - append to kernel release' to "-drm-intel"
Make sure to uncheck 'Automatically append version information to the
version string' if currently set

make -j8

Make an install.sh script:
#!/bin/sh

sudo make modules_install
sudo make install

chmod +x install.sh
./install.sh

(B.t.w here I'm assuming you are running a major distro like Ubuntu or
Fedora, otherwise 'make install' for the kernel won't be supported. I
can give pointers for ArchLinux instead if that's what you're using,
otherwise you may need to investigate manual instructions to ensure
the kernel is in the right place to boot, with an initrd and listed in
Grub.

Then typically if it's later necessary to fetch an updated kernel driver you'll
just need to run:
make
./install.sh


To be able to support the remote UI, we're using Emscripten to handle
counter normalization in the browser which depends on a special branch
of llvm that needs to be built...
(takes quite a while to build, but only need to do once)

git clone https://github.com/kripken/emscripten-fastcomp
git clone https://github.com/kripken/emscripten-fastcomp-clang
emscripten-fastcomp/tools/clang
mkdir emscripten-fastcomp/build
cd emscripten-fastcomp/build
cmake .. -DCMAKE_INSTALL_PREFIX=/path/to/prefix
-DCMAKE_BUILD_TYPE=Release -DLLVM_TARGETS_TO_BUILD="X86;JSBackend"
-DLLVM_INCLUDE_EXAMPLES=OFF -DLLVM_INCLUDE_TESTS=OFF
-DCLANG_INCLUDE_TESTS=OFF
make -j4
make install

After building llvm-fastcomp, fetch emscripten itself:

git clone https://github.com/kripken/emscripten.git
Add the path to this repo to the PATH environment variable
Set the LLVM environment variable to /path/to/prefix/bin

Check the Emscripten compiler runs with:
emcc -v


On Ubuntu you may find you need to also build libprotobuf from source,
for a more recent version:

git clone https://github.com/google/protobuf
./autogen.sh
./configure --prefix=/path/to/prefix
make
make install


Building gputop:

clone https://github.com/rib/gputop
(master wip/rib/i915-perf-properties)

./autogen.sh
./configure --prefix=/path/to/prefix
(See the message at the end of running ./configure and make sure it
shows "GL Intercept: yes" and "Web UI: yes")
make install


Then run like this:

For the text, terminal interface showing system-wide metrics:
gputop

For the text, terminal interface showing application specific GL metrics:
gputop glxgears

For the web ui pass --remote
then navigate to http://localhost:7890

For reference the 'gputop' program is only a launcher program that
sets certain environment variables before running a given program. If
you need to use a debugger with gputop it is sometimes better to avoid
running the gputop tool and instead set the environment variables
manually.

If you run gputop --help it shows what environment variables are set.

To run without the 'gputop' tool, for example:
GPUTOP_MODE=remote GPUTOP_GL_LIBRARY=/path/to/prefix/lib/libGL.so
LD_LIBRARY_PATH=/path/to/prefix/lib/wrappers:$LD_LIBRARY_PATH glxgears

