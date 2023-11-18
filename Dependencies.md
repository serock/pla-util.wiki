This page documents the package names of dependencies from various Linux distributions.

## Build Dependencies
The following table shows packages that provide the software used when building `pla-util`: 

| Software | Arch | Debian /<br />Raspbian /<br />Ubuntu | Fedora | Mageia<br />(64-bit) | Mageia<br />(32-bit) | openSUSE |
| --- | :---: | :---: | :---: | :---: | :---: | :---: |
| GNAT | `gcc-ada` | `gnat` | `gcc-gnat` | `gcc-gnat` | `gcc-gnat` | `gcc-ada` |
| GPRBuild | &ndash; | `gprbuild` | `gprbuild` | &ndash; | &ndash; | &ndash; |
| libpcap | `libpcap` | `libpcap-dev` | `libpcap-devel` | `lib64pcap-devel` | `libpcap-devel` | `libpcap-devel` |

## Run-Time Dependencies
The following table shows packages that provide the software needed to run `pla-util`:

| Software | Arch | Debian /<br />Raspbian /<br />Ubuntu | Fedora | Mageia<br />(64-bit) | Mageia<br />(32-bit) | openSUSE |
| --- | :---: |  :---: | :---: | :---: | :---: | :---: |
| libpcap | `libpcap` | `libpcap0.8` | `libpcap` | `lib64pcap1` | `libpcap1` | `libpcap1` |

## Other Dependencies
The following other packages may be needed:

* `bash-completion` &ndash; Needed for the `pla-util` Bash completion script
* `libcap-ng-utils` &ndash; Provides the `filecap` utility.