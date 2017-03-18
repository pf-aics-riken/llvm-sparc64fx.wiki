# Build Procedure

## Patch CLANG

Let clang accept new mcpu types.
The patch is in "lib/Target/Sparc" in llvm-sparc64fx.
It modifies a file "lib/Basic/Targets.cpp".

```
% cd cfe-3.9.1.src
% git apply ../clang-patch-cfe-3.9.1.src.txt
```

## Build LLVM

Building is as usual.

```
% cmake ...
% make -j 4
```