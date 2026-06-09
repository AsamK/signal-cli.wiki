In addition to the binary x86_64 builds for Linux/Windows/macOS on the [releases page](https://github.com/AsamK/signal-cli/releases) and the Linux x86_64 [OCI container images](https://github.com/AsamK/signal-cli/pkgs/container/signal-cli), there are some additional builds provided by the community.

## Standalone `signal-cli` binaries (for aarch64/arm64, x86_64/amd64 devices)
https://media.projektzentrisch.de/temp/signal-cli/
* Binaries `signal-cli*_ubuntu2004_{amd64,arm64}.gz` are built on Ubuntu "Focal Fossa" (20.04 LTS) and require glibc v2.30 or newer
* (Updated after local deployment; releases without feature changes/bugfixes affecting the binary are skipped.)

[https://media.projektzentrisch.de/temp/signal-cli/**tests**/](https://media.projektzentrisch.de/temp/signal-cli/tests/)
* Test builds based on `libsignal_jni.so` libraries that are cross-built against header files, libraries of previous, still supported Ubuntu LTS releases:
  * Binaries `signal-cli*_ubuntu2004_amd64-musl.gz` should work with musl v1.2.3 or newer (no glibc compatibility layer needed!)
  * Binaries `signal-cli*_ubuntu1804_{amd64,arm64}.gz` are compatible with Ubuntu "Bionic Beaver" (18.04 LTS) and require glibc v2.27 or newer
  * Binaries `signal-cli*_ubuntu1604_{amd64,arm64}.gz` are compatible with Ubuntu "Xenial Xerus" (16.04 LTS) and require glibc v2.18 or newer
* Test builds based on `libsignal_jni.so` libraries that are cross-built against header files, libraries of previous Ubuntu releases:
  * Binaries `signal-cli*_ubuntu1310_{amd64,arm64}.gz` require glibc v2.17 or newer _(GraalVM limitation)_

### Standalone `signal-cli-client` binaries
[https://media.projektzentrisch.de/temp/signal-cli/**tests**/](https://media.projektzentrisch.de/temp/signal-cli/tests/)
* Binaries `signal-cli-client*_linux_{amd64,arm64,armv7,i686,loong64,riscv64}-static.gz` are statically linked and come without dependencies
* Binaries `signal-cli-client*_windows_{amd64,arm64}-mingw_gnullvm.gz` require the Universal C Runtime (UCRT), available for Windows Vista or newer

## Docker
  A ready to use docker image (amd64 + arm64) can be found [here](https://gitlab.com/packaging/signal-cli/container_registry) ([Docs](https://packaging.gitlab.io/signal-cli/installation/docker/), [Repo](https://gitlab.com/packaging/signal-cli)).

## Linux packages

### Flathub
https://flathub.org/apps/org.asamk.SignalCli

### Arch Linux (AUR)
https://aur.archlinux.org/packages/signal-cli/

### Debian/Ubuntu [amd64, arm64]
https://packaging.gitlab.io/signal-cli/installation/standalone/ _(built using [Zig](https://codeberg.org/ziglang/zig), require glibc v2.17 or newer)_

### FreeBSD port
https://www.freshports.org/net-im/signal-cli

### Alpine aport
https://pkgs.alpinelinux.org/packages?name=signal-cli

### Fedora / Enterprise Linux (RPM)
Until included in Fedora or EPEL see here for more information: https://github.com/pbiering/signal-cli-rpm