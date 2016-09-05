Our toolchain setup script is written in POSIX shell script and requires a set of standard UNIX tools pre-installed in your environment. Thus it means you need to use some sort of virtual UNIX environment under your Windows host machine. The popular choices are [MSYS2](https://msys2.github.io/) and [Cygwin](https://www.cygwin.com/). Installing either one of them would be necessary to setup the toolchain.

# Cygwin

Since Cygwin doesn't bundle full featured package manager, you are better off to install a third party one ([apt-cyg](https://github.com/transcode-open/apt-cyg)) for convenience.