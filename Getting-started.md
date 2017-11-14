# Setup fanfaresimulator

Please open a GitHub issue if something goes wrong when setting up your machine.

## Choose a text editor

Use what you want. You can even choose `notepad.exe`, I don't care. Popular editors include:

* Atom/Sublime Text, if you want to Keep It Simple, Stupid
* Vim/~~Emacs~~, for power users
* Microsoft Visual Studio©, if you want to be a Professional™ (read this before though: https://twitter.com/drunkvs)

## Clone the repo

You can clone the repo using [GitHub Desktop](https://desktop.github.com/) or the CLI.

```shell
git clone git@github.com:fanfaresimulator/fanfaresimulator.git
```

## Install dependencies

### On Windows

You first need to install CMake, the build system we'll use.

Install the lastest stable version of `asio` from [[here|http://think-async.com/Asio/Download]]
(We need feedback for windows)

### On Linux

Install `cmake` and `make` from your package manager.

Install `asio-devel` from your package manager.

## Configure build

### On Windows

Open CMake GUI, choose the source folder, create a build folder inside the source folder, click _Configure_ and _Generate_. Import the `.sln` file in Visual Studio.

### On Linux

Otherwise, run this command from the repo's directory:

```shell
mkdir build
cd build
cmake ..
```

This creates a new directory `build/`. You only need to run this once.

# Run fanfaresimulator

Either use your IDE or run:

```shell
cd build # If youŕe not there already
make
./fanfaresimulator
```

For now, this should do nothing (not even a _Hello World_). We'll get there. Here be dragons.