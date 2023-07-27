First of all, clone full raylib repository:
```
$ cd ~/cc
$ git clone https://github.com/raysan5/raylib.git
```

Create a branch for desidered raylib version (see also [version](bindbc-raylib3-versioning)), for example
raylib official version 4.5.0

```
$ git checkout -b v4.5.0 4.5.0
$ git describe --tags
4.5.0
```

```
$ git log
commit fec96137e8d10ee6c88914fbe5e5429c13ee1dac (HEAD -> v4.5.0, tag: 4.5.0)
Author: ashn <60763262+ashn-dot-dev@users.noreply.github.com>
Date:   Sat Mar 18 12:37:04 2023 -0400

    Update Makefile comment to indicate arm64 as a supported Linux desktop platform (#2965)
```

Finally compile as shared library (see [raylib wiki](https://github.com/raysan5/raylib/wiki)) and install:

```
$ cd raylib/src
$ make RAYLIB_LIBTYPE=SHARED
$ sudo make install RAYLIB_LIBTYPE=SHARED
```
On [raspberry](https://github.com/raysan5/raylib/wiki/Working-on-Raspberry-Pi):
```
$ cd raylib/src
$ make RAYLIB_LIBTYPE=SHARED PLATFORM=PLATFORM_DRM
$ sudo make install RAYLIB_LIBTYPE=SHARED
```

