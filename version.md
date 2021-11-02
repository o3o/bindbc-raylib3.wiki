`raylib` evolves rapidly and Ramon often releases new untagged versions (development versions).

`bindbc-raylib` can use either stable versions (eg 3.0.0) or development versions.
Obviously it is necessary clone and compile correct version of raylib.

## Clone and compile stable version of raylib
See [compile raylib](compile-raylib).

## Clone and compile development version of raylib
Create a branch for desidered raylib version for example
raylib  version 3.7.0-567
```
$ git checkout -b v3.7.0-542  be361ed3
$ git describe --tags
3.7.0-542-gbe361ed3

$ git log
commit be361ed3dc42236507ffe74e307b7cc75ec65b02 (HEAD -> v3.7.0-542)
Author: Ray <raysan5@gmail.com>
Date:   Mon Nov 1 11:52:15 2021 +0100
```

## Available version

| bindbc version | raylib declared version | raylib git describe | raylib commit |
| ---            | ---                     | ---                 | ---           |
| 0.1.0          | 3.7.0                   | 3.7.0               | b6c8d343      |
| 0.2.0          | 4.0.0                   | 3.7.0-567-g13376de0 | 13376de0      |
