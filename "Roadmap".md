This is the sort-of "roadmap" describing our next steps. They are not necessarily ordered by priority.

## Binary distribution

- [x] Build and ship AppImages for Linux (xenial and newer)
  - [x] first set up a CI workflow for Travis running on xenial to retain compatibility with almost all newer distros
    - [x] rework the CMake installation stuff to automatically create an FHS-like layout (which is definitely cleaner than the current system)
    - [x] add the necessary bits to the code to support the new directory layout
  - [x] extend that to build AppImages
  - [x] integrate that then into https://github.com/redeclipse-legacy/release
- [ ] Build and ship Windows installers quickly
  - [x] first set up a CI workflow based on MinGW on Travis CI (we do not have native Windows machines available, and likely don't need any; Red Eclipse can be cross-compiled just fine)
  - [ ] then, extend this to build tarballs or maybe even NSIS based installers (the latter is not an urgent requirement)
  - [ ] integrate that then into https://github.com/redeclipse-legacy/release
- [ ] Build and ship macOS binaries (e.g., as `.dmg`, or maybe as a tarball for the beginning time)
  - [x] first set up a CI workflow using the native macOS integration in Travis CI
  - [ ] then, extend this to build a tarball or `.dmg`
  - [ ] integrate that then into https://github.com/redeclipse-legacy/release

## Distribution of data

We have to re-engineer how to distribute the game data. In the AppImage, for example, we can easily ship the data bundled with the executables, as we have binary delta updating available as a feature of AppImages, keeping the overhead of updates as low as possible. For macOS and Windows, there is an existing shell script based updater which suffers from very tight integration into GitHub and some CI service (requiring a very specific and fragile setup, unable to test locally).

It might make sense to avoid using `git` and anything GitHub/CI bound, as these are difficult to maintain. An alternative could be to simply put the data on an `rsync` server, and have clients use `rsync` and maybe even a small GUI to perform updates.

For the beginning, shipping the data as part of the installation should be fine, as we just remain compatible with 1.6.
