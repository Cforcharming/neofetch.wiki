This wiki page will guide you through getting neofetch working on your system.

The first and most universal way of installing neofetch is by downloading/cloning
the latest release and running the Makefile.

# Table of Contents

<!-- vim-markdown-toc GFM -->

* [Universal Install](#universal-install)
  * [Latest Release](#latest-release)
  * [Latest Git Master (Bleeding Edge)](#latest-git-master-bleeding-edge)
* [OS/Distro Packages](#osdistro-packages)
  * [Alpine Linux](#alpine-linux)
    * [Alpine Linux v3.8 and up](#alpine-linux-v38-and-up)
  * [Android (Termux)](#android-termux)
  * [Arch](#arch)
  * [BunsenLabs](#bunsenlabs)
  * [CRUX](#crux)
  * [Debian](#debian)
    * [Stretch / Sid (Unstable)](#stretch--sid-unstable)
  * [Fedora / RHEL / CentOS / Mageia / OpenMandriva](#fedora--rhel--centos--mageia--openmandriva)
  * [FreeBSD](#freebsd)
  * [Gentoo / Funtoo](#gentoo--funtoo)
  * [GoboLinux](#gobolinux)
  * [iOS/iPadOS](#iosipados)
  * [macOS (Homebrew)](#macos-homebrew)
  * [NixOS](#nixos)
  * [Slackware](#slackware)
  * [Solus](#solus)
  * [Ubuntu](#ubuntu)
    * [Ubuntu 17.04 and up](#ubuntu-1704-and-up)
    * [Ubuntu 16.10 and below](#ubuntu-1610-and-below)
  * [Void Linux](#void-linux)
  * [openSUSE](#openSUSE-Leap-or-Tumbleweed)
  * [Windows](#windows)

<!-- vim-markdown-toc -->

# Universal Install

## Latest Release

1. Download the latest release.
   - https://github.com/Cforcharming/neofetch/releases/latest
2. Run `make install` inside the script directory to install the script.
   - **MacOS**: `make PREFIX=/usr/local install`
   - **Haiku**: `make PREFIX=/boot/home/config/non-packaged install`
   - **OpenIndiana**: `gmake install`
   - **MinGW/MSys**: `make -i install`
   - **NOTE**: You may have to run this as root.

## Latest Git Master (Bleeding Edge)

1. Git clone the repo.
   - `git clone https://github.com/Cforcharming/neofetch`
2. Change working directory to `neofetch`.
   - `cd neofetch`
3. Install neofetch using the Makefile.
   - `make install`
   - **MacOS**: `make PREFIX=/usr/local install`
   - **Haiku**: `make PREFIX=/boot/home/config/non-packaged install`
   - **OpenIndiana**: `gmake install`
   - **MinGW/MSys**: `make -i install`
   - **NOTE**: You may have to run this as root.

**NOTE:** Neofetch can be uninstalled easily using `make uninstall`. This removes
all of files from your system.

**NOTE:** You can run neofetch from any folder on your system, all the makefile
does is move the files to a "sane" location. The Makefile is optional.

# 
