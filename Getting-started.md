# Setup fanfaresimulator

Please open a GitHub issue if something goes wrong when setting up your machine.

## Clone the repo

You can clone the repo using [GitHub Desktop](https://desktop.github.com/) or the CLI.

```shell
git clone git@github.com:fanfaresimulator/fanfaresimulator.git
```

## Install dependencies

You first need to install [Meson](http://mesonbuild.com), the build system we'll use.

* Windows users: get the latest `.msi` installer here: https://github.com/mesonbuild/meson/releases
* macOS users: get it with [Homebrew](https://brew.sh/): `brew install meson`
* Linux users: get it from your package manager

## Configure build

If you are using an IDE, instructions may differ. For instance, to use the Professional Visual Studio© IDE: http://mesonbuild.com/Using-with-Visual-Studio.html

Otherwise, run this command from the repo's directory (on Windows with GitHub Desktop, you can use _Repository > Open in Command Prompt_):

```shell
meson build
```

This creates a new directory `build/`. You only need to run this once.

# Run fanfaresimulator

Either use your IDE or run:

```shell
ninja -C build
build/fanfaresimulator
```