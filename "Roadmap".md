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
