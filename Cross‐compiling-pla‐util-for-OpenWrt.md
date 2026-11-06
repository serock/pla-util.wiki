This article was written when OpenWrt 25.12.6 was the current stable release.

The OpenWrt toolchain includes the GCC compiler, which includes both a C and a C++ compiler but not the GNAT Ada compiler. The toolchain needs to be patched to enable the GNAT Ada compiler. GNAT itself needs to patched to work with musl libc, which is the C library used by OpenWrt.

Get the default version of the toolchain's GCC from [Config.version](https://github.com/openwrt/openwrt/blob/v25.12.6/toolchain/gcc/Config.version#L19).
For OpenWrt 25.12.6, the default version of GCC is 14.3.0.

To find patches for GNAT, find a Linux distribution that uses musl libc and provides a package for GNAT 14.
One such distribution is Alpine Linux.
Both Alpine Linux and OpenWrt 25.12.6 use the APK package manager and [Alpine official images](https://hub.docker.com/_/alpine) are available on Docker Hub.

[Alpine packages](https://pkgs.alpinelinux.org/packages) can be filtered to find an appropriate Alpine Linux release.
Filtering on the [v3.24 branch](https://pkgs.alpinelinux.org/packages?name=gcc*&branch=v3.24&repo=main&arch=x86_64&origin=&flagged=&maintainer=) shows a `gcc-gnat 15.2.0-r5` package, which is too new.
Filtering on the [v3.22 branch](https://pkgs.alpinelinux.org/packages?name=gcc*&branch=v3.22&repo=main&arch=x86_64&origin=&flagged=&maintainer=) shows a `gcc-gnat 14.2.0-r6` package, which is a match for GNAT 14.
So **Alpine Linux v3.22** is an appropriate release for obtaining GNAT 14 patches.

Clicking on [gcc-gnat](https://pkgs.alpinelinux.org/package/v3.22/main/x86_64/gcc-gnat) gets a link to the [Git repository](https://gitlab.alpinelinux.org/alpine/aports/-/tree/3.22-stable/main/gcc) that has the GCC patches.
The GCC patches are mirrored on [GitHub](https://github.com/alpinelinux/aports/tree/3.22-stable/main/gcc).
The following patches are the Ada or GNAT patches:

1. [0014-ada-fix-shared-linking.patch](https://github.com/alpinelinux/aports/blob/3.22-stable/main/gcc/0014-ada-fix-shared-linking.patch)
2. [0025-ada-libgnarl-compatibility-for-musl.patch](https://github.com/alpinelinux/aports/blob/3.22-stable/main/gcc/0025-ada-libgnarl-compatibility-for-musl.patch)
3. [0026-ada-musl-support-fixes.patch](https://github.com/alpinelinux/aports/blob/3.22-stable/main/gcc/0026-ada-musl-support-fixes.patch)
4. [0032-libgnat-time_t-is-always-64-bit-on-musl-libc.patch](https://github.com/alpinelinux/aports/blob/3.22-stable/main/gcc/0032-libgnat-time_t-is-always-64-bit-on-musl-libc.patch)

The first patch is not needed because static linking will be used for `libgnat` on OpenWrt for two reasons.
First, there is no `libgnat` package available for OpenWrt and, second, static linking uses less storage space.

The rest of this article is split into three parts.
The first part discusses how to create the required configuration and patches.
The second part discusses building the toolchain, which includes the cross-compiler.
The third part discusses using the cross-compiler to build `pla-util`.

# Part 1 - Configuration and Patches

Having installed Docker on Linux, run an Alpine 3.22 container: 

```
mkdir --parents ~/alpine
cd ~/alpine
systemctl is-active --quiet docker.service || systemctl start docker.service
docker container run --cidfile=container-id --interactive --tty --network=host alpine:3.22
```

Set up the build system [prerequisites](https://openwrt.org/docs/guide-developer/toolchain/install-buildsystem#alpine) in the container:

```
apk update

apk add argp-standalone bash bzip2 coreutils diffutils file findutils g++ \
  gawk gcc git grep gzip make musl-fts-dev musl-libintl musl-obstack-dev \
  ncurses-dev patch perl python3 quilt rsync tar unzip wget

adduser -g OpenWrt -s /bin/bash -D openwrt
su -l openwrt
```

Having switched to the unprivileged `openwrt` user, set up the source code and feeds:

```
git clone --branch v25.12.6 --depth 1 https://github.com/openwrt/openwrt.git source
cd source
./scripts/feeds update -a
./scripts/feeds install -a
```

Configure the build system using [Menuconfig](https://openwrt.org/docs/guide-developer/toolchain/use-buildsystem#menuconfig):

```
make menuconfig
```

1. Select the **Target System**, **Subtarget**, and **Target Profile**.
2. Select **Package the OpenWrt-based Toolchain**.
3. When exiting _Menuconfig_, be sure to save the configuration.

## The Diff File (or diffconfig)

Create a [Diff File](https://openwrt.org/docs/guide-developer/toolchain/use-buildsystem#diff_file):

```
./scripts/diffconfig.sh > ~/diffconfig
# Remove the first of two CONFIG_MOLD=y lines
sed --in-place '1,/CONFIG_MOLD/{/CONFIG_MOLD/d;}' ~/diffconfig
```

As an example, the Diff File for a NETGEAR XR500 is:

```
CONFIG_TARGET_ipq806x=y
CONFIG_TARGET_ipq806x_generic=y
CONFIG_TARGET_ipq806x_generic_DEVICE_netgear_xr500=y
CONFIG_MOLD=y
# CONFIG_USE_MOLD is not set
```

## The OpenWrt Patches

Create patches to enable the Ada compiler and disable the Linux kernel build:

```
sed --in-place \
  --expression='s|TARGET_LANGUAGES:="c,c++\$|TARGET_LANGUAGES:="c,c++,ada\$|' \
  --expression='s| --exclude=gcc/ada/\*\.ad\*||' \
  toolchain/gcc/common.mk
git diff --output=$HOME/openwrt-enable-gnat-ada-compiler.patch toolchain/gcc/common.mk

sed --in-place '/linux \\/d' target/Makefile
git diff --output=$HOME/openwrt-disable-linux-build.patch target/Makefile
```

## The GCC GNAT Patch

Create a single patch for the GCC GNAT Ada compiler:

```
cat << EOF > ~/.quiltrc
QUILT_DIFF_ARGS="--no-timestamps --no-index -p ab --color=auto"
QUILT_REFRESH_ARGS="--no-timestamps --no-index -p ab"
QUILT_SERIES_ARGS="--color=auto"
QUILT_PATCH_OPTS="--unified"
QUILT_DIFF_OPTS="-p"
EOF

make tools/sed/compile
make toolchain/gcc/initial/{clean,prepare} QUILT=1

cd ~
wget --quiet 'https://raw.githubusercontent.com/alpinelinux/aports/refs/heads/3.22-stable/main/gcc/0025-ada-libgnarl-compatibility-for-musl.patch'
wget --quiet 'https://raw.githubusercontent.com/alpinelinux/aports/refs/heads/3.22-stable/main/gcc/0026-ada-musl-support-fixes.patch'
wget --quiet 'https://raw.githubusercontent.com/alpinelinux/aports/refs/heads/3.22-stable/main/gcc/0032-libgnat-time_t-is-always-64-bit-on-musl-libc.patch'
cd -
export BUILD_DIR_TOOLCHAIN=$(ls -d build_dir/toolchain*)
cd $BUILD_DIR_TOOLCHAIN/gcc
quilt push -a
quilt new 995-gnat-musl-libc.patch
cat ~/0025-ada-libgnarl-compatibility-for-musl.patch \
    ~/0026-ada-musl-support-fixes.patch \
    ~/0032-libgnat-time_t-is-always-64-bit-on-musl-libc.patch | quilt fold
quilt refresh
cd -
rm ~/0*.patch
cp $BUILD_DIR_TOOLCHAIN/gcc/patches/995-gnat-musl-libc.patch ~/
exit
```

Exit the container:

```
exit
```

Having returned to the host, copy the configuration and patches from the container:

```
docker cp $(cat container-id):/home/openwrt/995-gnat-musl-libc.patch .
docker cp $(cat container-id):/home/openwrt/openwrt-enable-gnat-ada-compiler.patch .
docker cp $(cat container-id):/home/openwrt/openwrt-disable-linux-build.patch .
docker cp $(cat container-id):/home/openwrt/diffconfig .
```

Clean up the container and image:

```
docker container rm $(cat container-id)
rm container-id
docker image rm alpine:3.22
```

# Part 2 - Building the OpenWrt Toolchain on GitHub

Building the OpenWrt toolchain is a multi-step process that can take over an hour.
This part explains one way to use GitHub Actions to build the OpenWrt toolchain for targets like **ath79 generic** and **ipq806x generic**.

Create a GitHub repository for the OpenWrt Toolchain and add the patches and Diff files.
For an example, see the [openwrt-gnat-toolchain](https://github.com/serock/openwrt-gnat-toolchain) repository.
Note that there are two Diff files for different targets: `diffconfig-ath79-generic-wndr3800` and `diffconfig-ipq806x-generic-xr500`.

Create a GitHub Actions workflow file under `.github/workflows` for each target to build the toolchain.
For examples, see [build-ath79-generic.yml](https://github.com/serock/openwrt-gnat-toolchain/blob/main/.github/workflows/build-ath79-generic.yml)
and [build-ipq806x-generic.yml](https://github.com/serock/openwrt-gnat-toolchain/blob/main/.github/workflows/build-ipq806x-generic.yml);
there are not many differences between the two workflows:

```diff
diff build-ath79-generic.yml build-ipq806x-generic.yml
1c1
< name: build ath79 generic toolchain
---
> name: build ipq806x generic toolchain
70c70
<           su openwrt -c 'cp "$GITHUB_WORKSPACE/diffconfig-ath79-generic-wndr3800" .config
---
>           su openwrt -c 'cp "$GITHUB_WORKSPACE/diffconfig-ipq806x-generic-xr500" .config
92c92
<           path: /home/openwrt/source/bin/targets/ath79/generic/openwrt-toolchain-ath79-generic_gcc-${{ steps.gcc_version.outputs.GCC_VERSION }}_musl.Linux-x86_64.tar.zst
---
>           path: /home/openwrt/source/bin/targets/ipq806x/generic/openwrt-toolchain-ipq806x-generic_gcc-${{ steps.gcc_version.outputs.GCC_VERSION }}_musl_eabi.Linux-x86_64.tar.zst
```

However, in the last difference shown above, note that not only are the targets different, but also the **file name suffixes**:

`     _musl.Linux-x86_64.tar.zst` vs.\
`_musl_eabi.Linux-x86_64.tar.zst`

The correct file name can be found by going to the OpenWrt download page for the target and searching for "`toolchain`". For example,

* The OpenWrt [/releases/25.12.6/targets/ath79/generic/](https://downloads.openwrt.org/releases/25.12.6/targets/ath79/generic/) download page lists\
`openwrt-toolchain-25.12.6-ath79-generic_gcc-14.3.0_musl.Linux-x86_64.tar.zst`.
* The OpenWrt [/releases/25.12.6/targets/ipq806x/generic/](https://downloads.openwrt.org/releases/25.12.6/targets/ipq806x/generic/) download page lists\
`openwrt-toolchain-25.12.6-ipq806x-generic_gcc-14.3.0_musl_eabi.Linux-x86_64.tar.zst`.

