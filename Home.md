Welcome to the typhon wiki!

## How to dumping AST files?

The [dump.py](https://github.com/monte-language/typhon/blob/master/dump.py) utility dumps out AST files (*.mt, *.mast). It imports various bits of typhon which import from `rpython`.

*What's an easy way to satisfy this dependency?*

The [vm.nix](https://github.com/monte-language/typhon/blob/master/nix/vm.nix) script shows getting the pypy source (a specific version; `5f8302b8bf9f` as of this writing):

```
typhon$ hg clone -r 5f8302b8bf9f https://bitbucket.org/pypy/pypy
```

*But that doesn't seem to suffice.*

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

*That didn't work either*
