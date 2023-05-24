# Lem is the editor/IDE well-tuned for Common Lisp.

[![Build Status](https://travis-ci.org/cxxxr/lem.svg?branch=master)](https://travis-ci.org/cxxxr/lem)
[![Backers on Open Collective](https://opencollective.com/lem/backers/badge.svg)](#backers) [![Sponsors on Open Collective](https://opencollective.com/lem/sponsors/badge.svg)](#sponsors)

After installing lem, you can start developing in Common Lisp at once. 

You can skip over writing tidy settings or installing many plugins as you do on Emacs.

## Screenshot
![Terminal](https://github.com/cxxxr/lem/blob/master/screenshots/terminal.png)　　

## Requirement

The official installation requires:

- [roswell](https://github.com/roswell/roswell)
- ncurses

You can also use Docker: see https://github.com/40ants/lem-docker


## Platform
- Linux
- MacOS 10.13+ 
- [[Windows|Windows-Platform]]

## Installation

Find Lem 2.0 binaries on the [releases page](https://github.com/lem-project/lem/releases/tag/v2.0.0).

To install from sources, please install roswell at first.

[Roswell Installation Guide](https://github.com/roswell/roswell/wiki/Installation)

After that, please follow the steps bellow.

```
1. install lem by roswell
$ ros install cxxxr/lem

2. add the PATH in the initialization file(such as ~/.bashrc)
export PATH=$PATH:~/.roswell/bin
```

Without Roswell, you can pull Lem sources and execute `"(ql:quickload :lem-ncurses)"` then `"(lem:lem)"` to start Lem.

## Usage

```
$ lem <filename.lisp>
```

You can watch the screencast on Youtube.

[Screencast](https://youtu.be/YkSJ3p7Z9H0)

# SDL2 version (new in Lem 2.0)

See the Lem 2.0 releases to download binaries.

To install from sources, follow the instructions on the README here: https://github.com/lem-project/lem/blob/master/frontends/sdl2/README.md

# Electron version (Experiment)

Electron version is in the experimental stage.

If you try, please follow below steps.

```
$ node -v  # check if your nodejs is 8.9.3LTS+.
v8.9.3
$ npm -v
5.5.1
$ npm install -g cxxxr/lem   # install lem-electron
$ lem-electron               # Electron version will start
```

![Electron](https://github.com/cxxxr/lem/blob/master/screenshots/electron.png)　　

## Notes

- For Rasberry Pi users: You need to use CCL(Clozure Common Lisp).  
Please change the CL implementation to CCL as follow:
```
$ ros use ccl-bin
```

## Contributors

This project exists thanks to all the people who contribute. [[Contribute]](CONTRIBUTING.md).
<a href="graphs/contributors"><img src="https://opencollective.com/lem/contributors.svg?width=890" /></a>

# License
[MIT](https://github.com/cxxxr/lem/blob/master/LICENCE)
