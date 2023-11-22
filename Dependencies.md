This page documents the package names of dependencies from various Linux distributions.

## Build Dependencies
The following table shows packages that provide the software used when building `pla-util`: 

| Distro | GNAT | GPRBuild | libpcap |
| --- | --- | --- | --- |
| Arch | `gcc-ada` | &ndash; | `libpcap` |
| Debian /<br />Raspbian /<br />Ubuntu | `gnat` | `gprbuild` | `libpcap-dev` |
| Fedora | `gcc-gnat` | `gprbuild` | `libpcap-devel` |
| Mageia (64-bit) | `gcc-gnat` | &ndash; | `lib64pcap-devel` |
| Mageia (32-bit) | `gcc-gnat` | &ndash; | `libpcap-devel` |
| openSUSE | `gcc-ada` | &ndash; | `libpcap-devel` |

## Run-Time Dependencies
The following table shows packages that provide the software needed to run `pla-util`:

| Distro | libpcap |
| --- | --- |
| Arch | `libpcap` |
| Debian /<br />Raspbian /<br />Ubuntu | `libpcap0.8` |
| Fedora | `libpcap` |
| Mageia (64-bit) | `lib64pcap1` |
| Mageia (32-bit) | `libpcap1` |
| openSUSE | `libpcap1` |

## Additional Dependencies
The following additional packages may be needed:

| Package | Reason |
| --- | --- |
| `bash-completion` | Needed for the `pla-util` Bash completion script. |
| `libcap-ng-utils` | Provides the `filecap` utility. |
| `make` | Simplifies building with `gnatmake`. |

## Example Commands
The following table shows example commands that install build dependencies:

| Distro | Command |
| --- | --- |
| Arch | `sudo pacman -S gcc-ada libpcap make` |
| Debian /<br />Ubuntu | `sudo apt install gprbuild gnat libpcap-dev make` |
| Fedora | `sudo dnf install gprbuild gcc-gnat libpcap-devel make` |
| Mageia (64-bit) | `sudo dnf install gcc-gnat lib64pcap-devel make` |
| Mageia (32-bit) | `sudo dnf install gcc-gnat libpcap-devel make` |
| openSUSE | `sudo zypper install gcc-ada libpcap-devel make` |
| Raspbian | `sudo apt install gprbuild gnat libpcap-dev` |
