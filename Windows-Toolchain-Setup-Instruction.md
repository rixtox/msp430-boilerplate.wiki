Our toolchain setup script is written in POSIX shell script and requires a set of standard UNIX tools pre-installed in your environment. Thus it means you need to use some sort of virtual UNIX environment under your Windows host machine. The popular choices are [MSYS2](https://msys2.github.io/) and [Cygwin](https://www.cygwin.com/). Installing either one of them would be necessary to setup the toolchain.

# MSYS2

Follow [the official instruction](https://msys2.github.io/) to install MSYS2 and update bundled packages. Then inside a MSYS2 terminal in **Administrator** privilege, run the following

```bash
pacman -S tar curl unzip make git
git clone https://github.com/rixtox/msp430-boilerplate.git
cd msp430-boilerplate
./setup_toolchain.sh
```

# Cygwin

Since Cygwin doesn't bundle full featured package manager, you are better off to install a third party one ([apt-cyg](https://github.com/transcode-open/apt-cyg)) for convenience.

## Install apt-cyg Package Manager

First, use the official Cywgin installer to instal `lynx`. Then open a Cygwin terminal and run

```bash
lynx -source rawgit.com/transcode-open/apt-cyg/master/apt-cyg > apt-cyg
install apt-cyg /bin
```

Now you can use `apt-cyg` in a similar way to `apt-get`.

## Install UNIX Utilities

Now we can easily install the UNIX utilities through `apt-cyg install`.

```bash
apt-cyg install wget tar curl unzip make git
```

## Setup Toolchain

Now you are ready to setup the toolchain. Use a Cygwin terminal in **Administrator** privilege.

```bash
git clone https://github.com/rixtox/msp430-boilerplate.git
cd msp430-boilerplate
./setup_toolchain.sh
```

