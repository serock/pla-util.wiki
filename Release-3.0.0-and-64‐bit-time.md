Release 3.0.0 introduces a potential breaking change particularly for 32-bit platforms.
To avoid the [Year 2038 problem](https://en.wikipedia.org/wiki/Year_2038_problem), Linux distributions are using 64-bit time on both 64-bit and 32-bit platforms.
For example,

* Debian 13 (Trixie) transitioned to [64-bit time](https://www.debian.org/releases/trixie/release-notes/whats-new.en.html#bit-time-t-abi-transition) on all architectures, except for i386.
* OpenWrt uses _musl libc_, which uses [64-bit time](https://musl.libc.org/time64.html) on all architectures.

Before release 3.0.0, `pla-util` used Ada's `Interfaces.C.long` type for time; the size of that type could be either 32 bits or 64 bits depending on the platform. In release 3.0.0, `pla-util` uses Ada's `Interfaces.C.long_long` type for time; the size of that type is always 64 bits. Thus, `pla-util 3.0.0` or higher requires a platform that uses 64-bit time.

Those who are on a platform that uses 32-bit time should use `pla-util 2.1.x`.

