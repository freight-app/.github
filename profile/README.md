# Freight

Freight is a build and package toolchain for native software projects.

The project focuses on making C, C++, Fortran, assembly, CUDA, HIP, Objective-C,
Objective-C++, and mixed-language projects easier to build, document, debug, and
publish without hiding the underlying toolchains.

## Projects

- `freight` - the core build tool, CLI, language server, debug adapter, and docs UI.
- `freight-registry` - a self-hosted package registry for source and prebuilt packages.
- `cmake-lossless` - a lossless CMake parser used by migration tooling.
- `docify` - multi-language documentation extraction and rendering.
- `vcpkg-converter` - tools for migrating vcpkg packages into Freight metadata.

## What We Care About

- Explicit package manifests.
- Reproducible native builds.
- Workspace-aware editor tooling.
- Registry-backed source and prebuilt dependency distribution.
- Documentation that follows the code, not a separate publishing workflow.

## Getting Started

Install Freight, create a `freight.toml`, and build:

```sh
freight build
```

For development, start with the repository README and each crate's `TODO.md`.
