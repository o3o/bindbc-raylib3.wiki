First of all, clone full raylib repository:
```
$ cd ~/cc
$ git clone https://github.com/raysan5/raylib.git
```

Create a branch for desidered raylib version (see also [version](version), for example
raylib official version 3.7.0)

```
$ git clone -b v3.7.0 3.7.0
$ git describe --tags
3.7.0

$ git log
commit b6c8d343dca2ef19c23c50975328a028124cf3cb (HEAD -> v3.7.0, tag: 3.7.0)
Author: Ray <raysan5@gmail.com>
Date:   Mon Apr 26 18:00:33 2021 +0200

```

Finally compile as shared library (see [raylib wiki](https://github.com/raysan5/raylib/wiki)) and install:

```
$ cd raylib/src
$ make RAYLIB_LIBTYPE=SHARED
$ sudo make install RAYLIB_LIBTYPE=SHARED
```
