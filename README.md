# SlicerExecutionModel — SystoleOS fork

This is **not** the official SlicerExecutionModel repository.  It is the [SystoleOS](https://github.com/SystoleOS/guix-systole) fork of [Slicer/SlicerExecutionModel](https://github.com/Slicer/SlicerExecutionModel), the command-line module framework of 3D Slicer.

SystoleOS packages SlicerExecutionModel in the [guix-systole](https://github.com/SystoleOS/guix-systole) Guix channel.  This fork is where the patches the channel applies are kept as git commits, on top of the exact upstream commit the package builds, so that they can be reviewed, rebased onto new upstream versions and contributed back upstream.

## Branches

| Branch | On top of (upstream) | guix-systole package | Vendored as |
|---|---|---|---|
| [`Systole-patches-5.12`](https://github.com/SystoleOS/SlicerExecutionModel/tree/Systole-patches-5.12) | `91b921bd59` | `slicerexecutionmodel-for-slicer-5.12` | `systole/systole/packages/patches/slicerexecutionmodel/ (0001, 0002, 0004)` |
| [`Systole-patches-5.10`](https://github.com/SystoleOS/SlicerExecutionModel/tree/Systole-patches-5.10) | `91b921bd59` | `slicerexecutionmodel` | `systole/systole/packages/patches/slicerexecutionmodel/ (0001-0003)` |
| [`Systole-patches-5.8`](https://github.com/SystoleOS/SlicerExecutionModel/tree/Systole-patches-5.8) | `91b921bd59` | `slicerexecutionmodel` | `systole/systole/packages/patches/slicerexecutionmodel/ (0001-0003)` |

Branches under `archive/` are superseded patch branches, kept for their history.  Other branches come from upstream.

## Changing a patch

guix-systole does not fetch from this fork: it vendors the patches.  A patch branch is always the upstream commit plus exactly the vendored patches, so to change one:

1. commit on (or rebase) the patch branch;
2. regenerate the vendored series from it, e.g. `git format-patch --zero-commit --no-signature -o <guix-systole>/<dir> <upstream-commit>..<branch>`;
3. build the package and send the change to guix-systole.

## Contributing

Changes that make sense for everyone belong upstream: open them against [Slicer/SlicerExecutionModel](https://github.com/Slicer/SlicerExecutionModel).  Issues with the SystoleOS packaging go to [guix-systole](https://github.com/SystoleOS/guix-systole/issues).
