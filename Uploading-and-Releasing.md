# Uploading and Releasing

Users have to get the binaries somehow. We make binary packages for redhat and debian systems, and post them to Launchpad. This document explains how to do the building and uploading.

## Overview

1. Create source packages
1. Create 32/64-bit redhat and debian packages
1. Upload to Launchpad Brewtarget release page
1. Create special source packages for Ubuntu PPA
1. Upload those to "brewtarget-releases" Ubuntu PPA

For the purposes of this tutorial, I will assume that the brewtarget git repository is in `~/brewtarget` and that we are building the `2.1.0` version. Further, I assume we have the debian and redhat packaging repositories cloned to `~/debian-packaging` and `~/redhat-packaging`.

You will also need `gpg` to be set up with a set of keys to do signing. My public key has a fingerprint that ends with `414D03F7`. Whatever yours is, replace `${GPG_KEY}` with that value when you see it in this document.

First, we need to checkout the correct version of brewtarget and its packaging

    $ cd ~/brewtarget
    $ git checkout v2.1.0
    $ cd ~/debian-packaging
    $ git checkout v2.1.0
    $ cd ~/redhat-packaging
    $ git checkout v2.1.0

## Source Package

The source tarball is required not only to make all the binary packages and to release to developers who want the source. To make the source tarball,

    $ cd ~/brewtarget
    $ git archive --format=tar --prefix=brewtarget-2.1.0/ v2.1.0 | xz > ~/brewtarget_2.1.0.orig.tar.xz

Now, extract the source tarball to get `~/brewtarget-2.1.0/`

    $ tar -xJf ~/brewtarget_2.1.0.orig.tar.xz

## Debian Binaries

Put the debian packaging inside the working source directory, and build!

    $ cd ~/
    $ cp -r ~/debian-packaging/debian brewtarget-2.1.0/
    $ cd brewtarget-2.1.0/
    $ dpkg-buildpackage -k${GPG_KEY}

Now, you should have `~/brewtarget_2.1.0-1.debian.tar.xz`, `~/brewtarget_2.1.0-1_amd64.deb`, `~/brewtarget_2.1.0-1_amd64.changes`, and `~/brewtarget_2.1.0-1.dsc`. You can take the `.orig.tar.xz` and `.debian.tar.xz` to a 32-bit Debian VM and compile to get an `_i386.deb` package.

## Redhat Binaries

Put the source tarball where rpmbuild expects

    $ cp ~/brewtarget-2.1.0.orig.tar.xz ~/rpmbuild/SOURCES/

Build it. On 32-bit machines,

    $ rpmbuild --target=i686 -ba ~/redhat-packaging/brewtarget.spec

On 64-bit machines,

    $ rpmbuild -ba ~/redhat-packaging/brewtarget.spec

The output will be in `~/rpmbuild/RPMS/i686/brewtarget*.rpm` on 32-bit machines and `~/rpmbuild/RPMS/x86_64/brewtarget*.rpm` on 64-bit machines. The source RPM will be in `~/rpmbuild/SRPMS/brewtarget*.rpm`.

## Launchpad Upload

For each file to upload, sign it with

    $ gpg --armor --sign --detach-sig ${FILE}

where `${FILE}` is the file to upload. Launchpad will ask for the file as well as this signature when you upload.

Go to the Launchpad release page and upload

* `~/brewtarget_2.1.0.orig.tar.xz`
* `~/brewtarget_2.1.0-1.debian.tar.xz`
* `~/brewtarget_2.1.0-1.*.src.rpm`
* `~/brewtarget_2.1.0-1_i386.deb`
* `~/brewtarget_2.1.0-1_amd64.deb`
* `~/brewtarget_2.1.0-1.*.i686.rpm`
* `~/brewtarget_2.1.0-1.*.x86_64.rpm`

## Ubuntu PPA Source Packages

Refer to the [Launchpad PPA Uploading guide](https://help.launchpad.net/Packaging/PPA/Uploading). The brewtarget-releases PPA is a package repository that Ubuntu users can add to their apt sources to grab the newest version of brewtarget when they upgrade their packages.

First, install `dput` and modify `~/.dput.cf` to include the `brewtarget-releases` PPA.

    [brewtarget-releases]
    fqdn = ppa.launchpad.net
    method = ftp 
    incoming = ~brewtarget-devs/brewtarget-releases/ubuntu
    login = anonymous
    allow_unsigned_uploads = 0

Now create a special changelog for the PPA.

    $ cd ~/brewtarget-2.1.0/debian

In the `changelog`, change

    brewtarget (2.1.0-1) unstable; urgency=low

to

    brewtarget (2.1.0-1ppa1~trusty1) trusty; urgency=low

Then, build the "trusty" source package:

    $ cd ..
    $ debuild -S -k${GPG_KEY}

Upload with:

    $ dput brewtarget-releases *.trusty1_source.changes

The Launchpad PPA server will then build the source package for the Trusty Tahr distribution in i386 and amd64 variants. If successfully built, the packages will become available for users who have added the PPA in their `/etc/apt/sources.list` file, and their old brewtarget package will be replaced by the new version when they do a package upgrade.