## Install sbcl and quicklisp
1) In shell:
```sh
sudo pkg install sbcl
```
2) Remove
```lisp
(load "/usr/local/etc/asdf-init.lisp")
```
from /usr/local/etc/sbclrc

3) Quicklisp installation is the same as on other systems.

## Install libasyncprocess
```sh
git clone https://github.com/lem-project/async-process.git
cd async-process/
sudo pkg install libtool gmake autotools
sh bootstrap
sudo cp .libs/libasyncprocess.so /usr/lib/
```

## Install esrap
```sh
cd ~/quicklisp/local-projects
git clone https://github.com/nikodemus/esrap.git
```

## Install lem
```sh
cd ~/quicklisp/local-projects
git clone https://github.com/lem-project/lem.git
```

## Usage
```lisp
(ql:quickload :lem)
(lem:main)