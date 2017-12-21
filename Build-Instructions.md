*Please modify this document if you hit any difficulties following it.*

# Prep

These instructions describe building and installing gputop to ~/local/gputop in your home directory and assume that your PATH and LD_LIBRARY_PATH environment variables are setup so you can run things from there once installed. If you don't already have your own way of managing separate install prefixes for projects then you can create a ~/local/bashrc file like:

    export PATH=~/local/bin:$PATH
    export LD_LIBRARY_PATH=~/local/lib:$LD_LIBRARY_PATH

and the instructions below then assume that this file has been evaluated in your current shell e.g. with:

    source ~/local/bashrc

Or

    . ~/local/bashrc

# Building The Driver:

The metrics gputop visualizes depend on a new drm 'i915 perf' kernel interface that's not yet upstream, so for now you need to follow these [i915-perf kernel build instructions](https://github.com/rib/linux/wiki/Build-Instructions) first.

**Note: So far the driver supports Haswell, Broadwell, Cherryview, Skylake and Kabylake.**

## libprotobuf

This is currently the only required external dependency gputop has and if you're lucky your distro's dev package is fine, but at least on Ubuntu 14.04 it's necessary to build libprotobuf from source:

    git clone https://github.com/google/protobuf
    ./autogen.sh
    ./configure --prefix=~/local
    make
    make install

# Building GPU Top

    git clone https://github.com/rib/gputop
    ./autogen.sh
    ./configure --prefix=~/local

See the summary output at the end to check what features are enabled for the build.

By default building the web ui is disabled, and since that depends on setting up the Emscripten toolchain first, notes for building the web ui are covered after these more basic build instructions. *Noteably though it works to use the web ui hosted at [http://gputop.github.io](http://gputop.github.io) with local targets, when you aren't building the web ui yourself*

By default the node.js tools, including a terminal based UI (`gputop-term`) and a tool for dumping metrics to a CSV file (`gputop-csv`) are enabled so long as the configure script finds node >= 6, node-gyp >=3 and npm installed. `--disable-node-clients` can explicitly disable these if you hit build issues with them for some reason.

Okay, build and install gputop:

    make install

# Running GPU Top

Running `gputop` without any options should result in a server listening on port 7890 by default.

Also check `gputop --help` in case there are new things not mentioned here.

Notably gputop is just a convenience for setting various environment variables before running some other command you are interested in profiling. Running `gputop [OPTIONS...] --dry-run` will show what's done under the hood and show how the equivalent environment can be setup if you need to run under gdb or valgrind.

Once the gputop server is running then there are a number of clients that can be used to connect and visualize the available metrics.

## Connecting The Web UI

Assuming the web ui hasn't been built so far it's still possible to connect to the gputop server using the UI hosted on github by browsing to [http://gputop.github.io?target=localhost](http://gputop.github.io?target=localhost).

If the web ui has been built then instead browse to [http://localhost:7890](http://localhost:7890)

## Terminal UI

There is a terminal based UI (early stages of development at time of writting) which can be run as:

    gputop-term

## CSV output

`gputop-csv` is a tool that can connect to the gputop server and log metrics in a CSV output format. For example run as:

    gputop-csv -m RenderBasic -c Timestamp,EuActive -f eu-active-log.csv

See `gputop-csv --help` for more details. Running `gputop-csv` without arguments tries to help you discover what metrics are available, or running like `gputop-csv -m list` and `gputop -m RenderBasic -c list` can explicitly query the available metric sets and counters.


# Building The Web UI

For gputop's web ui we're using Emscripten to handle compiling the generated C code we use for normalizing the counters into JavaScript and the Emscripten toolchain currently depends on a special branch of llvm (llvm-fastcomp) that needs to be built first.

**Note: Beware trying to use a distro 'emscripten' package to avoid needing to build llvm-fastcomp as described below. At least on Ubuntu their Emscripten packages haven't been usable in our experience.**

## LLVM Fastcomp backend

Note: this takes quite a while to build, though you should only need to do it once.

    git clone https://github.com/kripken/emscripten-fastcomp
    git clone https://github.com/kripken/emscripten-fastcomp-clang emscripten-fastcomp/tools/clang
    mkdir emscripten-fastcomp/build
    cd emscripten-fastcomp/build
    cmake .. -DCMAKE_INSTALL_PREFIX=~/local -DCMAKE_BUILD_TYPE=Release -DLLVM_TARGETS_TO_BUILD="X86;JSBackend" -DLLVM_INCLUDE_EXAMPLES=OFF -DLLVM_INCLUDE_TESTS=OFF -DCLANG_INCLUDE_TESTS=OFF
    make -j4
    make install

Add the following to ~/local/bashrc if you followed the Prep section instructions:

    export LLVM=~/local/bin

After building llvm-fastcomp, fetch emscripten itself:

## Emscripten

    git clone https://github.com/kripken/emscripten.git

If you followed the Prep section instructions add the following line to ~/local/bashrc:

    export PATH=~/local/bin:~/src/emscripten:$PATH

Check the Emscripten compiler runs with:

    emcc -v

## Re-building gputop

With the Emscripten toolchain set up then enabling building of the web ui can be done by passing `--enable-web-ui` when running the `./configure` script.
