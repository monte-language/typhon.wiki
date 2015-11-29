Welcome to the typhon wiki!

## Dumping AST files

The [dump.py](https://github.com/monte-language/typhon/blob/master/dump.py) utility dumps out AST files (*.mt, *.mast). It imports various bits of typhon which import from `rpython`. To satisfy this dependency, check out the pypy sources. The [vm.nix](https://github.com/monte-language/typhon/blob/master/nix/vm.nix) script shows the version of the pypy source to get (`5f8302b8bf9f` as of this writing):

```
typhon$ hg clone -r 5f8302b8bf9f https://bitbucket.org/pypy/pypy
```

### Get our version of nixpkgs??

From the [build inputs from a recent job](http://selina.inze.house:3000/build/879#tabs-buildinputs), we see the nixpkgs version is `81e47bc`. So:


```
$ git clone --depth 500 git://github.com/NixOS/nixpkgs.git
$ cd nixpkgs
nixpkgs$ git checkout 81e47bc
```

### Install pypy

```
nixpkgs$ nix-env -f . -i pypy
```
