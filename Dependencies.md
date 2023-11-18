This page documents the package names of dependencies from various Linux distributions.

## Build Dependencies
The following table shows packages that provide the software used when building `pla-util`: 

| Distro | GNAT | GPRBuild | libpcap |
| --- | :---: | :---: | :---: |
| Arch | `gcc-ada` | &ndash; | `libpcap` |
| Debian /<br />Raspbian /<br />Ubuntu | `gnat` | `gprbuild` | `libpcap-dev` |
| Fedora | `gcc-gnat` | `gprbuild` | `libpcap-devel` |
| Mageia (64-bit) | `gcc-gnat` | &ndash; | `lib64pcap-devel` |
| Mageia (32-bit) | `gcc-gnat` | &ndash; | `libpcap-devel` |
| openSUSE | `gcc-ada` | &ndash; | `libpcap-devel` |

## Run-Time Dependencies
The following table shows packages that provide the software needed to run `pla-util`:

| Distro | libpcap |
| --- | :---: |
| Arch | `libpcap` |
| Debian /<br />Raspbian /<br />Ubuntu | `libpcap0.8` |
| Fedora | `libpcap` |
| Mageia (64-bit) | `lib64pcap1` |
| Mageia (32-bit) | `libpcap1` |
| openSUSE | `libpcap1` |

## Other Dependencies
The following other packages may be needed:

* `bash-completion` &ndash; Needed for the `pla-util` Bash completion script
* `libcap-ng-utils` &ndash; Provides the `filecap` utility.

## Example Commands
The following table shows how to install build dependencies:

| Distro | Command |
| --- | --- |
| Arch | `sudo pacman -S gcc-ada libpcap` |
| Debian /<br />Raspbian /<br />Ubuntu | `sudo apt install gprbuild gnat libpcap-dev` |
| Fedora | `sudo dnf install gprbuild gcc-gnat libpcap-devel` |
| Mageia (64-bit) | `sudo dnf install gcc-gnat lib64pcap-devel` |
| Mageia (32-bit) | `sudo dnf install gcc-gnat libpcap-devel` |
| openSUSE | `sudo zypper install gcc-ada libpcap-devel` |