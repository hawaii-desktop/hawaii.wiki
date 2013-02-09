## Introduction

Maui is made of two parts:

  * System image built with ostbuild and managed by OSTree.
  * Live media that allows you to boot a Maui system to test or install it on bare metal.

## Prerequisites

Maui base system is based on [Poky 8.0 (danny)](https://www.yoctoproject.org/download/yocto-project-13-poky-80), install the **Essential** packages as explained in the [Required Packages for the Host Development System](http://www.yoctoproject.org/docs/1.3/poky-ref-manual/poky-ref-manual.html#required-packages-for-the-host-development-system) section of the reference manual before proceding.

You can also read the [quick start](https://www.yoctoproject.org/docs/current/yocto-project-qs/yocto-project-qs.html) guide to learn more about Yocto.

Install also the following packages:

* autoconf
* automake
* python (2.x version, it must be the default python interpreter)
* fontconfig (for fc-cache)

You also need to build and install _linux-user-chroot_, _ostree_, _ostbuild_ and the manifest file, refer to the next sections for more information.

### Download and install linux-user-chroot

Install the following additional packages:

* libtool

Here's how you download and install _linux-user-chroot_:

```sh
mkdir -p ~/git
cd ~/git
git clone git://git.gnome.org/linux-user-chroot
cd linux-user-chroot
./autogen.sh --prefix=/usr --enable-newnet-helper
make
sudo make install
sudo chmod +s /usr/bin/linux-user-chroot{,-newnet}
```

### Download and install ostree

Install the following additional packages:

* zlib1g-dev
* libarchive-dev
* libattr1-dev
* libglib2.0-dev
* libsoup2.4-dev
* xsltproc
* gtk-doc-tools

Here's how you download and install _ostree_:

```sh
mkdir -p ~/git
cd ~/git
git clone git://git.gnome.org/ostree
cd ostree
git submodule init
git submodule update
./autogen.sh --prefix=/usr --with-libarchive --enable-documentation --enable-kernel-updates --enable-grub2-hook
make
sudo make install
sudo mkdir /ostree
gcc -static -o ostree-init src/switchroot/ostree-switch-root.c
sudo cp ostree-init /ostree
```

### Download and install the ostbuild tool

Checkout the _ostbuild_ repository.

If you don't have the commit privilege check it out with these commands:

```sh
mkdir -p ~/git
cd ~/git
git clone git://github.com/mauios/ostbuild.git
cd ostbuild
./autogen.sh --enable-maintainer-mode
make
sudo make install
```

Otherwise if you have the commit privilege:

```sh
mkdir -p ~/git
cd ~/git
git clone git@github.com:mauios/ostbuild.git
cd ostbuild
./autogen.sh --enable-maintainer-mode
make
sudo make install
```

### Download the manifest file

Checkout the _maui_ repository.

If you don't have the commit privilege check it out with these commands:

```sh
mkdir -p ~/git
cd ~/git
git clone -b maui-0.1 git://github.com/mauios/maui.git
```

Otherwise if you have the commit privilege:

```sh
mkdir -p ~/git
cd ~/git
git clone -b maui-0.1 git@github.com:mauios/maui.git
```

## Build the system image

### Prepare the environment

Create the directories that will contain source mirrors and build tools:

```sh
mkdir -p ~/ostreebuild/src/mirrors
mkdir -p ~/ostreebuild/build/tmp
```

Then edit _~/.config/ostbuild.cfg_ and make sure it contains the following lines:

```
[global]
mirrordir=~/ostreebuild/src/mirrors
workdir=~/ostreebuild/build
manifest=~/git/maui/manifest.json
```

Now set the default prefix:

```sh
ostbuild prefix maui-0.1
```

### Download all the components' source code

Now resolve all the components specified by the manifest file.
The command below will mirror all the upstream git repositories and will make a source snapshot JSON file.
This has to be repeated every time you want to fetch a new version of the components.

```sh
ostbuild resolve --fetch
```

The above command output is something like:

```
ostbuild: New source snapshot: /home/plfiorini/ostreebuild/build/snapshots/maui-0.1-src-snapshot-2012.1-596f8b01afda69f919254c0c93c57f04ea01cbf8cdc222aebfb6b9fa4d823990.json
```

The source snapshot file has this format:

```
<workdir>/snapshots/<manifest_name>-src-snapshot-<year>.<number>-<hash>.json
```

Where:

* <workdir> is the ''workdir'' you indicated in _~/.config/ostbuild.cfg_
* <manifest_name> is the manifest name without extension (ie _maui-0.1_ in this example)
* <year> is the current year
* <number> is a sequential number
* <hash> a sha1 hash of the source snapshot

Now build all the components:

```sh
ostbuild build
```