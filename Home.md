Welcome to the typhon wiki!

## Using dump.py

### Get our version of nixpkgs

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
