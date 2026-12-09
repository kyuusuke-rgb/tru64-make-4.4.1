# GNU Make 4.4.1 for Tru64 UNIX/Alpha

Native port of GNU Make 4.4.1 for Tru64 UNIX V5.1B.

## Build Environment

- Platform: DEC Alpha EV56
- OS: Tru64 UNIX V5.1B + PK8
- Compiler: GCC 4.9.4
- Architecture: alphaev56-dec-osf5.1b

## Validation

- 1436 regression tests passed
- 133 test categories
- 0 failures
- Tested on physical Alpha hardware

## Portability

The portable binary statically links libintl and libiconv.
Only the Tru64 system libc.so is required at runtime.

Compatibility with other Alpha CPU generations has not yet
been independently verified.

## Packages

- Build tree archive
- Portable binary archive
- Tru64 compatibility patches

## Installation

Extract the portable archive and run bin/make.

The existing system make installation does not need to be replaced.

## License

GNU Make is licensed under GPL-3.0-or-later.
See NOTICE.md and licenses/ for additional information.
