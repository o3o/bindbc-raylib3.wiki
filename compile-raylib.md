First of all, clone full raylib repository:
```
$ cd ~/cc
$ git clone https://github.com/raysan5/raylib.git
```

Create a branch for desidered raylib version (see also [version](version)), for example
raylib official version 4.0.0

```
$ git checkout -b v4.0.0 4.0.0
$ git describe --tags
4.0.0
```
```
$ git log
commit 0851960397f02a477d80eda2239f90fae14dec64 (HEAD -> v4.0.0, tag: 4.0.0)
Author: Ray <raysan5@gmail.com>
Date:   Thu Nov 4 20:08:45 2021 +0100

```

Finally compile as shared library (see [raylib wiki](https://github.com/raysan5/raylib/wiki)) and install:

```
$ cd raylib/src
$ make RAYLIB_LIBTYPE=SHARED
$ sudo make install RAYLIB_LIBTYPE=SHARED
```
