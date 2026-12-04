# `joomla:6.2.2-php8.5-fpm-alpine-dev`

## Docker Metadata

- Image ID: `sha256:5dbdeb9b90b93e14026f8f05c292dd05618ba28b7cbac2cdf35a9bb060266ac6`
- Created: `2026-12-01T22:10:47.171056107Z`
- Virtual Size: ~ 718.87 Mb  
  (total size of all layers on-disk)
- Arch: `linux`/`amd64`
- Entrypoint: `["/entrypoint.sh"]`
- Command: `["php-fpm"]`
- Environment:
  - `PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin`
  - `PHPIZE_DEPS=autoconf 		dpkg-dev dpkg 		file 		g++ 		gcc 		libc-dev 		make 		pkgconf 		re2c`
  - `PHP_INI_DIR=/usr/local/etc/php`
  - `PHP_CFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64`
  - `PHP_CPPFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64`
  - `PHP_LDFLAGS=-Wl,-O1 -pie`
  - `GPG_KEYS=1198C0117593497A5EC5C199286AF1F9897469DC 49D9AF6BC72A80D6691719C8AA23F5BE9C7097D4 D95C03BC702BE9515344AE3374E44BC9067701A5`
  - `PHP_VERSION=8.5.13`
  - `PHP_URL=https://www.php.net/distributions/php-8.5.13.tar.xz`
  - `PHP_ASC_URL=https://www.php.net/distributions/php-8.5.13.tar.xz.asc`
  - `PHP_SHA256=607602acaf0c3061818e9916ec44a058e8b3d43959a83862b9cd3ec7bf5b785f`
  - `JOOMLA_INSTALLATION_DISABLE_LOCALHOST_CHECK=1`
  - `JOOMLA_VERSION=6.2.2`
  - `JOOMLA_SHA512=6067a45239ed5710e111f4f7955290e2ef89926a43dfebd84f6f24cfb07d0cc7087303f57d18162038c90e21e12eb5c27969741716e1db02c958dae041f2cf96`
  - `JOOMLA_XDEBUG_CLIENT_HOST=host.docker.internal`
  - `JOOMLA_XDEBUG_CLIENT_PORT=9003`
  - `XDEBUG_MODE=develop,debug`
- Labels:
  - `org.opencontainers.image.authors=Llewellyn van der Merwe <llewellyn.van-der-merwe@community.joomla.org> (@Llewellynvdm), Harald Leithner <harald.leithner@community.joomla.org> (@HLeithner)`

## `apk` (`.apk`-based packages)

### `apk` package: `acl-libs`

```console
acl-libs-2.3.2-r1 description:
Access control list utilities (libraries)

acl-libs-2.3.2-r1 webpage:
https://savannah.nongnu.org/projects/acl

acl-libs-2.3.2-r1 installed size:
33 KiB

acl-libs-2.3.2-r1 license:
LGPL-2.1-or-later AND GPL-2.0-or-later

```

### `apk` package: `ada-libs`

```console
ada-libs-4.0.0-r0 description:
WHATWG-compliant and fast URL parser written in modern C++ (libraries)

ada-libs-4.0.0-r0 webpage:
https://ada-url.github.io/ada

ada-libs-4.0.0-r0 installed size:
478 KiB

ada-libs-4.0.0-r0 license:
( Apache-2.0 OR MIT ) AND MPL-2.0

```

### `apk` package: `alpine-baselayout`

```console
alpine-baselayout-3.7.2-r1 description:
Alpine base dir structure and init scripts

alpine-baselayout-3.7.2-r1 webpage:
https://gitlab.alpinelinux.org/alpine/aports/-/tree/master/main/alpine-baselayout

alpine-baselayout-3.7.2-r1 installed size:
6552 B

alpine-baselayout-3.7.2-r1 license:
GPL-2.0-only

```

### `apk` package: `alpine-baselayout-data`

```console
alpine-baselayout-data-3.7.2-r1 description:
Alpine base dir structure and init scripts

alpine-baselayout-data-3.7.2-r1 webpage:
https://gitlab.alpinelinux.org/alpine/aports/-/tree/master/main/alpine-baselayout

alpine-baselayout-data-3.7.2-r1 installed size:
18 KiB

alpine-baselayout-data-3.7.2-r1 license:
GPL-2.0-only

```

### `apk` package: `alpine-keys`

```console
alpine-keys-2.6-r0 description:
Public keys for Alpine Linux packages

alpine-keys-2.6-r0 webpage:
https://alpinelinux.org

alpine-keys-2.6-r0 installed size:
12 KiB

alpine-keys-2.6-r0 license:
MIT

```

### `apk` package: `alpine-release`

```console
alpine-release-3.24.4-r0 description:
Alpine release data

alpine-release-3.24.4-r0 webpage:
https://alpinelinux.org

alpine-release-3.24.4-r0 installed size:
343 B

alpine-release-3.24.4-r0 license:
MIT

```

### `apk` package: `apk-tools`

```console
apk-tools-3.0.9-r0 description:
Alpine Package Keeper - package manager for alpine

apk-tools-3.0.9-r0 webpage:
https://gitlab.alpinelinux.org/alpine/apk-tools

apk-tools-3.0.9-r0 installed size:
112 KiB

apk-tools-3.0.9-r0 license:
GPL-2.0-only

```

### `apk` package: `argon2-libs`

```console
argon2-libs-20190702-r5 description:
The password hash Argon2, winner of PHC (libraries)

argon2-libs-20190702-r5 webpage:
https://github.com/P-H-C/phc-winner-argon2

argon2-libs-20190702-r5 installed size:
41 KiB

argon2-libs-20190702-r5 license:
Apache-2.0 OR CC0-1.0

```

### `apk` package: `avahi-libs`

```console
avahi-libs-0.9_rc4-r0 description:
Libraries for avahi run-time use

avahi-libs-0.9_rc4-r0 webpage:
https://www.avahi.org/

avahi-libs-0.9_rc4-r0 installed size:
104 KiB

avahi-libs-0.9_rc4-r0 license:
LGPL-2.1-or-later

```

### `apk` package: `bash`

```console
bash-5.3.9-r1 description:
The GNU Bourne Again shell

bash-5.3.9-r1 webpage:
https://www.gnu.org/software/bash/bash.html

bash-5.3.9-r1 installed size:
1344 KiB

bash-5.3.9-r1 license:
GPL-3.0-or-later

```

### `apk` package: `binutils`

```console
binutils-2.45.1-r1 description:
Tools necessary to build programs

binutils-2.45.1-r1 webpage:
https://www.gnu.org/software/binutils/

binutils-2.45.1-r1 installed size:
10 MiB

binutils-2.45.1-r1 license:
GPL-2.0-or-later AND LGPL-2.1-or-later AND BSD-3-Clause

```

### `apk` package: `brotli-libs`

```console
brotli-libs-1.2.1-r0 description:
Generic lossless compressor (libraries)

brotli-libs-1.2.1-r0 webpage:
https://github.com/google/brotli

brotli-libs-1.2.1-r0 installed size:
957 KiB

brotli-libs-1.2.1-r0 license:
MIT

```

### `apk` package: `busybox`

```console
busybox-1.37.0-r31 description:
Size optimized toolbox of many common UNIX utilities

busybox-1.37.0-r31 webpage:
https://busybox.net/

busybox-1.37.0-r31 installed size:
794 KiB

busybox-1.37.0-r31 license:
GPL-2.0-only

```

### `apk` package: `busybox-binsh`

```console
busybox-binsh-1.37.0-r31 description:
busybox ash /bin/sh

busybox-binsh-1.37.0-r31 webpage:
https://busybox.net/

busybox-binsh-1.37.0-r31 installed size:
1 B

busybox-binsh-1.37.0-r31 license:
GPL-2.0-only

```

### `apk` package: `c-ares`

```console
c-ares-1.34.9-r0 description:
Asynchronous DNS/names resolver library

c-ares-1.34.9-r0 webpage:
https://c-ares.org/

c-ares-1.34.9-r0 installed size:
241 KiB

c-ares-1.34.9-r0 license:
MIT

```

### `apk` package: `ca-certificates`

```console
ca-certificates-20261020-r0 description:
Common CA certificates PEM files from Mozilla

ca-certificates-20261020-r0 webpage:
https://www.mozilla.org/en-US/about/governance/policies/security-group/certs/

ca-certificates-20261020-r0 installed size:
207 KiB

ca-certificates-20261020-r0 license:
MPL-2.0 AND MIT

```

### `apk` package: `ca-certificates-bundle`

```console
ca-certificates-bundle-20261020-r0 description:
Pre generated bundle of Mozilla certificates

ca-certificates-bundle-20261020-r0 webpage:
https://www.mozilla.org/en-US/about/governance/policies/security-group/certs/

ca-certificates-bundle-20261020-r0 installed size:
174 KiB

ca-certificates-bundle-20261020-r0 license:
MPL-2.0 AND MIT

```

### `apk` package: `cups-libs`

```console
cups-libs-2.4.19-r1 description:
CUPS libraries

cups-libs-2.4.19-r1 webpage:
https://github.com/OpenPrinting/cups/

cups-libs-2.4.19-r1 installed size:
563 KiB

cups-libs-2.4.19-r1 license:
Apache-2.0

```

### `apk` package: `curl`

```console
curl-8.23.0-r0 description:
URL retrieval utility and library

curl-8.23.0-r0 webpage:
https://curl.se/

curl-8.23.0-r0 installed size:
278 KiB

curl-8.23.0-r0 license:
curl

```

### `apk` package: `dbus-libs`

```console
dbus-libs-1.16.2-r2 description:
D-BUS access libraries

dbus-libs-1.16.2-r2 webpage:
https://www.freedesktop.org/Software/dbus

dbus-libs-1.16.2-r2 installed size:
289 KiB

dbus-libs-1.16.2-r2 license:
AFL-2.1 OR GPL-2.0-or-later

```

### `apk` package: `fftw-double-libs`

```console
fftw-double-libs-3.3.11-r0 description:
Discrete Fourier transform (DFT) library

fftw-double-libs-3.3.11-r0 webpage:
http://www.fftw.org/

fftw-double-libs-3.3.11-r0 installed size:
2023 KiB

fftw-double-libs-3.3.11-r0 license:
GPL-2.0-or-later

```

### `apk` package: `fontconfig`

```console
fontconfig-2.17.1-r1 description:
Library for configuring and customizing font access

fontconfig-2.17.1-r1 webpage:
https://www.freedesktop.org/wiki/Software/fontconfig

fontconfig-2.17.1-r1 installed size:
518 KiB

fontconfig-2.17.1-r1 license:
MIT

```

### `apk` package: `freetype`

```console
freetype-2.14.3-r0 description:
TrueType font rendering library

freetype-2.14.3-r0 webpage:
https://www.freetype.org/

freetype-2.14.3-r0 installed size:
658 KiB

freetype-2.14.3-r0 license:
FTL OR GPL-2.0-or-later

```

### `apk` package: `fribidi`

```console
fribidi-1.0.16-r3 description:
Free Implementation of the Unicode Bidirectional Algorithm

fribidi-1.0.16-r3 webpage:
https://github.com/fribidi/fribidi

fribidi-1.0.16-r3 installed size:
144 KiB

fribidi-1.0.16-r3 license:
LGPL-2.1-or-later

```

### `apk` package: `g++`

```console
g++-15.2.0-r5 description:
GNU C++ standard library and compiler

g++-15.2.0-r5 webpage:
https://gcc.gnu.org

g++-15.2.0-r5 installed size:
45 MiB

g++-15.2.0-r5 license:
GPL-2.0-or-later AND LGPL-2.1-or-later

```

### `apk` package: `gcc`

```console
gcc-15.2.0-r5 description:
The GNU Compiler Collection

gcc-15.2.0-r5 webpage:
https://gcc.gnu.org

gcc-15.2.0-r5 installed size:
159 MiB

gcc-15.2.0-r5 license:
GPL-2.0-or-later AND LGPL-2.1-or-later

```

### `apk` package: `gdbm`

```console
gdbm-1.26-r0 description:
GNU dbm is a set of database routines that use extensible hashing

gdbm-1.26-r0 webpage:
https://www.gnu.org/software/gdbm/

gdbm-1.26-r0 installed size:
71 KiB

gdbm-1.26-r0 license:
GPL-3.0-or-later

```

### `apk` package: `ghostscript`

```console
ghostscript-10.08.0-r0 description:
Interpreter for the PostScript language and for PDF

ghostscript-10.08.0-r0 webpage:
https://ghostscript.com/

ghostscript-10.08.0-r0 installed size:
57 MiB

ghostscript-10.08.0-r0 license:
AGPL-3.0-or-later

```

### `apk` package: `git`

```console
git-2.54.1-r0 description:
Distributed version control system

git-2.54.1-r0 webpage:
https://www.git-scm.com/

git-2.54.1-r0 installed size:
6867 KiB

git-2.54.1-r0 license:
GPL-2.0-only

```

### `apk` package: `git-init-template`

```console
git-init-template-2.54.1-r0 description:
Git init template directory

git-init-template-2.54.1-r0 webpage:
https://www.git-scm.com/

git-init-template-2.54.1-r0 installed size:
21 KiB

git-init-template-2.54.1-r0 license:
GPL-2.0-only

```

### `apk` package: `glib`

```console
glib-2.88.4-r0 description:
Low-level core library that forms the basis for projects such as GTK and GNOME

glib-2.88.4-r0 webpage:
https://developer.gnome.org/glib/

glib-2.88.4-r0 installed size:
5258 KiB

glib-2.88.4-r0 license:
LGPL-2.1-or-later

```

### `apk` package: `gmp`

```console
gmp-6.3.0-r4 description:
free library for arbitrary precision arithmetic

gmp-6.3.0-r4 webpage:
https://gmplib.org/

gmp-6.3.0-r4 installed size:
413 KiB

gmp-6.3.0-r4 license:
LGPL-3.0-or-later OR GPL-2.0-or-later

```

### `apk` package: `gnu-libiconv-libs`

```console
gnu-libiconv-libs-1.18-r0 description:
GNU charset conversion library for libc which doesn't implement it (libraries)

gnu-libiconv-libs-1.18-r0 webpage:
https://www.gnu.org/software/libiconv

gnu-libiconv-libs-1.18-r0 installed size:
1063 KiB

gnu-libiconv-libs-1.18-r0 license:
LGPL-2.1-or-later

```

### `apk` package: `gnutls`

```console
gnutls-3.8.14-r0 description:
TLS protocol implementation

gnutls-3.8.14-r0 webpage:
https://www.gnutls.org/

gnutls-3.8.14-r0 installed size:
2020 KiB

gnutls-3.8.14-r0 license:
LGPL-2.1-or-later

```

### `apk` package: `graphite2`

```console
graphite2-1.3.14-r6 description:
reimplementation of the SIL Graphite text processing engine

graphite2-1.3.14-r6 webpage:
https://graphite.sil.org/

graphite2-1.3.14-r6 installed size:
117 KiB

graphite2-1.3.14-r6 license:
LGPL-2.1-or-later OR MPL-1.1

```

### `apk` package: `harfbuzz`

```console
harfbuzz-13.2.1-r0 description:
Text shaping library

harfbuzz-13.2.1-r0 webpage:
https://harfbuzz.github.io/

harfbuzz-13.2.1-r0 installed size:
1657 KiB

harfbuzz-13.2.1-r0 license:
MIT

```

### `apk` package: `icu-data-en`

```console
icu-data-en-78.1-r0 description:
Stripped down ICU data with only en_US/GB locale and no legacy charset converters

icu-data-en-78.1-r0 webpage:
https://icu.unicode.org/

icu-data-en-78.1-r0 installed size:
2951 KiB

icu-data-en-78.1-r0 license:
ICU

```

### `apk` package: `icu-libs`

```console
icu-libs-78.1-r0 description:
International Components for Unicode library (libraries)

icu-libs-78.1-r0 webpage:
https://icu.unicode.org/

icu-libs-78.1-r0 installed size:
4739 KiB

icu-libs-78.1-r0 license:
ICU

```

### `apk` package: `imagemagick`

```console
imagemagick-7.1.2.35-r0 description:
Collection of tools and libraries for many image formats

imagemagick-7.1.2.35-r0 webpage:
https://imagemagick.org/

imagemagick-7.1.2.35-r0 installed size:
3777 KiB

imagemagick-7.1.2.35-r0 license:
ImageMagick

```

### `apk` package: `imagemagick-jp2`

```console
imagemagick-jp2-7.1.2.35-r0 description:
Collection of tools and libraries for many image formats (JPEG2000 support modules)

imagemagick-jp2-7.1.2.35-r0 webpage:
https://imagemagick.org/

imagemagick-jp2-7.1.2.35-r0 installed size:
26 KiB

imagemagick-jp2-7.1.2.35-r0 license:
ImageMagick

```

### `apk` package: `imagemagick-jpeg`

```console
imagemagick-jpeg-7.1.2.35-r0 description:
Collection of tools and libraries for many image formats (JPEG support modules)

imagemagick-jpeg-7.1.2.35-r0 webpage:
https://imagemagick.org/

imagemagick-jpeg-7.1.2.35-r0 installed size:
62 KiB

imagemagick-jpeg-7.1.2.35-r0 license:
ImageMagick

```

### `apk` package: `imagemagick-libs`

```console
imagemagick-libs-7.1.2.35-r0 description:
Collection of tools and libraries for many image formats (libraries)

imagemagick-libs-7.1.2.35-r0 webpage:
https://imagemagick.org/

imagemagick-libs-7.1.2.35-r0 installed size:
4321 KiB

imagemagick-libs-7.1.2.35-r0 license:
ImageMagick

```

### `apk` package: `imagemagick-pdf`

```console
imagemagick-pdf-7.1.2.35-r0 description:
Collection of tools and libraries for many image formats (PDF support modules)

imagemagick-pdf-7.1.2.35-r0 webpage:
https://imagemagick.org/

imagemagick-pdf-7.1.2.35-r0 installed size:
133 KiB

imagemagick-pdf-7.1.2.35-r0 license:
ImageMagick

```

### `apk` package: `imagemagick-tiff`

```console
imagemagick-tiff-7.1.2.35-r0 description:
Collection of tools and libraries for many image formats (TIFF support modules)

imagemagick-tiff-7.1.2.35-r0 webpage:
https://imagemagick.org/

imagemagick-tiff-7.1.2.35-r0 installed size:
119 KiB

imagemagick-tiff-7.1.2.35-r0 license:
ImageMagick

```

### `apk` package: `imagemagick-webp`

```console
imagemagick-webp-7.1.2.35-r0 description:
Collection of tools and libraries for many image formats (WebP support modules)

imagemagick-webp-7.1.2.35-r0 webpage:
https://imagemagick.org/

imagemagick-webp-7.1.2.35-r0 installed size:
30 KiB

imagemagick-webp-7.1.2.35-r0 license:
ImageMagick

```

### `apk` package: `isl26`

```console
isl26-0.26-r2 description:
An Integer Set Library for the Polyhedral Model

isl26-0.26-r2 webpage:
http://isl.gforge.inria.fr/

isl26-0.26-r2 installed size:
2174 KiB

isl26-0.26-r2 license:
MIT

```

### `apk` package: `jansson`

```console
jansson-2.15.0-r0 description:
lightweight JSON library

jansson-2.15.0-r0 webpage:
http://www.digip.org/jansson/

jansson-2.15.0-r0 installed size:
85 KiB

jansson-2.15.0-r0 license:
MIT

```

### `apk` package: `jbig2dec`

```console
jbig2dec-0.20-r0 description:
JBIG2 image compression format decoder

jbig2dec-0.20-r0 webpage:
https://jbig2dec.com/

jbig2dec-0.20-r0 installed size:
127 KiB

jbig2dec-0.20-r0 license:
AGPL-3.0-or-later

```

### `apk` package: `jq`

```console
jq-1.8.2-r0 description:
A lightweight and flexible command-line JSON processor

jq-1.8.2-r0 webpage:
https://jqlang.github.io/jq/

jq-1.8.2-r0 installed size:
343 KiB

jq-1.8.2-r0 license:
MIT

```

### `apk` package: `lcms2`

```console
lcms2-2.19-r0 description:
Color Management Engine

lcms2-2.19-r0 webpage:
https://www.littlecms.com

lcms2-2.19-r0 installed size:
332 KiB

lcms2-2.19-r0 license:
MIT

```

### `apk` package: `less`

```console
less-702-r0 description:
File pager

less-702-r0 webpage:
https://www.greenwoodsoftware.com/less/

less-702-r0 installed size:
233 KiB

less-702-r0 license:
GPL-3.0-or-later OR BSD-2-Clause

```

### `apk` package: `libapk`

```console
libapk-3.0.9-r0 description:
Alpine Package Keeper - package manager for alpine

libapk-3.0.9-r0 webpage:
https://gitlab.alpinelinux.org/alpine/apk-tools

libapk-3.0.9-r0 installed size:
274 KiB

libapk-3.0.9-r0 license:
GPL-2.0-only

```

### `apk` package: `libatomic`

```console
libatomic-15.2.0-r5 description:
GCC Atomic library

libatomic-15.2.0-r5 webpage:
https://gcc.gnu.org

libatomic-15.2.0-r5 installed size:
29 KiB

libatomic-15.2.0-r5 license:
GPL-2.0-or-later AND LGPL-2.1-or-later

```

### `apk` package: `libblkid`

```console
libblkid-2.42.3-r1 description:
Block device identification library from util-linux

libblkid-2.42.3-r1 webpage:
https://git.kernel.org/cgit/utils/util-linux/util-linux.git

libblkid-2.42.3-r1 installed size:
198 KiB

libblkid-2.42.3-r1 license:
LGPL-2.1-or-later

```

### `apk` package: `libbsd`

```console
libbsd-0.12.2-r0 description:
commonly-used BSD functions not implemented by all libcs

libbsd-0.12.2-r0 webpage:
https://libbsd.freedesktop.org/

libbsd-0.12.2-r0 installed size:
62 KiB

libbsd-0.12.2-r0 license:
BSD-3-Clause

```

### `apk` package: `libbz2`

```console
libbz2-1.0.8-r6 description:
Shared library for bz2

libbz2-1.0.8-r6 webpage:
https://sourceware.org/bzip2/

libbz2-1.0.8-r6 installed size:
76 KiB

libbz2-1.0.8-r6 license:
bzip2-1.0.6

```

### `apk` package: `libcrypto3`

```console
libcrypto3-3.5.10-r0 description:
Crypto library from openssl

libcrypto3-3.5.10-r0 webpage:
https://www.openssl.org/

libcrypto3-3.5.10-r0 installed size:
5103 KiB

libcrypto3-3.5.10-r0 license:
Apache-2.0

```

### `apk` package: `libcurl`

```console
libcurl-8.23.0-r0 description:
The multiprotocol file transfer library

libcurl-8.23.0-r0 webpage:
https://curl.se/

libcurl-8.23.0-r0 installed size:
733 KiB

libcurl-8.23.0-r0 license:
curl

```

### `apk` package: `libeconf`

```console
libeconf-0.8.3-r0 description:
Enhanced Config File Parser

libeconf-0.8.3-r0 webpage:
https://github.com/openSUSE/libeconf

libeconf-0.8.3-r0 installed size:
64 KiB

libeconf-0.8.3-r0 license:
MIT

```

### `apk` package: `libedit`

```console
libedit-20260508.3.1-r1 description:
BSD line editing library

libedit-20260508.3.1-r1 webpage:
https://www.thrysoee.dk/editline

libedit-20260508.3.1-r1 installed size:
173 KiB

libedit-20260508.3.1-r1 license:
BSD-3-Clause

```

### `apk` package: `libexpat`

```console
libexpat-2.11.0-r0 description:
XML Parser library written in C (libraries)

libexpat-2.11.0-r0 webpage:
https://libexpat.github.io/

libexpat-2.11.0-r0 installed size:
145 KiB

libexpat-2.11.0-r0 license:
MIT

```

### `apk` package: `libffi`

```console
libffi-3.8.2-r0 description:
portable, high level programming interface to various calling conventions.

libffi-3.8.2-r0 webpage:
https://sourceware.org/libffi/

libffi-3.8.2-r0 installed size:
42 KiB

libffi-3.8.2-r0 license:
MIT

```

### `apk` package: `libgcc`

```console
libgcc-15.2.0-r5 description:
GNU C compiler runtime libraries

libgcc-15.2.0-r5 webpage:
https://gcc.gnu.org

libgcc-15.2.0-r5 installed size:
169 KiB

libgcc-15.2.0-r5 license:
GPL-2.0-or-later AND LGPL-2.1-or-later

```

### `apk` package: `libgcc-static`

```console
libgcc-static-15.2.0-r5 description:
GNU C compiler runtime libraries

libgcc-static-15.2.0-r5 webpage:
https://gcc.gnu.org

libgcc-static-15.2.0-r5 installed size:
3209 KiB

libgcc-static-15.2.0-r5 license:
GPL-2.0-or-later AND LGPL-2.1-or-later

```

### `apk` package: `libgomp`

```console
libgomp-15.2.0-r5 description:
GCC shared-memory parallel programming API library

libgomp-15.2.0-r5 webpage:
https://gcc.gnu.org

libgomp-15.2.0-r5 installed size:
330 KiB

libgomp-15.2.0-r5 license:
GPL-2.0-or-later AND LGPL-2.1-or-later

```

### `apk` package: `libice`

```console
libice-1.1.2-r0 description:
X11 Inter-Client Exchange library

libice-1.1.2-r0 webpage:
https://xorg.freedesktop.org/

libice-1.1.2-r0 installed size:
86 KiB

libice-1.1.2-r0 license:
X11

```

### `apk` package: `libidn2`

```console
libidn2-2.3.8-r0 description:
Encode/Decode library for internationalized domain names

libidn2-2.3.8-r0 webpage:
https://www.gnu.org/software/libidn#libidn2

libidn2-2.3.8-r0 installed size:
193 KiB

libidn2-2.3.8-r0 license:
GPL-2.0-or-later OR LGPL-3.0-or-later

```

### `apk` package: `libintl`

```console
libintl-1.0-r0 description:
GNU gettext runtime library

libintl-1.0-r0 webpage:
https://www.gnu.org/software/gettext/gettext.html

libintl-1.0-r0 installed size:
133 KiB

libintl-1.0-r0 license:
LGPL-2.1-or-later

```

### `apk` package: `libjpeg-turbo`

```console
libjpeg-turbo-3.1.3-r0 description:
Accelerated baseline JPEG compression and decompression library

libjpeg-turbo-3.1.3-r0 webpage:
https://libjpeg-turbo.org/

libjpeg-turbo-3.1.3-r0 installed size:
641 KiB

libjpeg-turbo-3.1.3-r0 license:
BSD-3-Clause AND IJG AND Zlib

```

### `apk` package: `libldap`

```console
libldap-2.6.15-r0 description:
OpenLDAP libraries

libldap-2.6.15-r0 webpage:
https://www.openldap.org/

libldap-2.6.15-r0 installed size:
365 KiB

libldap-2.6.15-r0 license:
OLDAP-2.8

```

### `apk` package: `libltdl`

```console
libltdl-2.6.0-r1 description:
Runtime libraries for GNU Libtool Dynamic Module Loader

libltdl-2.6.0-r1 webpage:
https://www.gnu.org/software/libtool/

libltdl-2.6.0-r1 installed size:
37 KiB

libltdl-2.6.0-r1 license:
LGPL-2.0-or-later AND GPL-2.0-or-later

```

### `apk` package: `libmd`

```console
libmd-1.2.0-r0 description:
Message Digest functions from BSD systems

libmd-1.2.0-r0 webpage:
https://www.hadrons.org/software/libmd/

libmd-1.2.0-r0 installed size:
61 KiB

libmd-1.2.0-r0 license:
BSD-3-Clause AND BSD-2-Clause AND ISC AND Beerware AND Public Domain

```

### `apk` package: `libmemcached-libs`

```console
libmemcached-libs-1.1.4-r1 description:
Client library and command line tools for memcached server (resurrected) (libraries)

libmemcached-libs-1.1.4-r1 webpage:
https://github.com/awesomized/libmemcached

libmemcached-libs-1.1.4-r1 installed size:
243 KiB

libmemcached-libs-1.1.4-r1 license:
BSD-3-Clause

```

### `apk` package: `libmount`

```console
libmount-2.42.3-r1 description:
Block device identification library from util-linux

libmount-2.42.3-r1 webpage:
https://git.kernel.org/cgit/utils/util-linux/util-linux.git

libmount-2.42.3-r1 installed size:
286 KiB

libmount-2.42.3-r1 license:
LGPL-2.1-or-later

```

### `apk` package: `libncursesw`

```console
libncursesw-6.6_p20260516-r0 description:
Console display library (libncursesw)

libncursesw-6.6_p20260516-r0 webpage:
https://invisible-island.net/ncurses/

libncursesw-6.6_p20260516-r0 installed size:
334 KiB

libncursesw-6.6_p20260516-r0 license:
X11

```

### `apk` package: `libpanelw`

```console
libpanelw-6.6_p20260516-r0 description:
Console display library (libpanelw)

libpanelw-6.6_p20260516-r0 webpage:
https://invisible-island.net/ncurses/

libpanelw-6.6_p20260516-r0 installed size:
17 KiB

libpanelw-6.6_p20260516-r0 license:
X11

```

### `apk` package: `libpng`

```console
libpng-1.6.59-r0 description:
Portable Network Graphics library

libpng-1.6.59-r0 webpage:
http://www.libpng.org

libpng-1.6.59-r0 installed size:
181 KiB

libpng-1.6.59-r0 license:
Libpng

```

### `apk` package: `libpq`

```console
libpq-18.7-r0 description:
PostgreSQL client library

libpq-18.7-r0 webpage:
https://www.postgresql.org/

libpq-18.7-r0 installed size:
350 KiB

libpq-18.7-r0 license:
PostgreSQL

```

### `apk` package: `libpsl`

```console
libpsl-0.21.5-r3 description:
C library for the Publix Suffix List

libpsl-0.21.5-r3 webpage:
https://rockdaboot.github.io/libpsl

libpsl-0.21.5-r3 installed size:
73 KiB

libpsl-0.21.5-r3 license:
MIT

```

### `apk` package: `libraqm`

```console
libraqm-0.10.2-r0 description:
A library that encapsulates the logic for complex text layout

libraqm-0.10.2-r0 webpage:
https://github.com/HOST-Oman/libraqm/

libraqm-0.10.2-r0 installed size:
21 KiB

libraqm-0.10.2-r0 license:
MIT

```

### `apk` package: `libsasl`

```console
libsasl-2.1.28-r9 description:
Cyrus Simple Authentication and Security Layer (SASL) library

libsasl-2.1.28-r9 webpage:
https://www.cyrusimap.org/sasl/

libsasl-2.1.28-r9 installed size:
163 KiB

libsasl-2.1.28-r9 license:
BSD-3-Clause-Attribution AND BSD-4-Clause

```

### `apk` package: `libsharpyuv`

```console
libsharpyuv-1.6.0-r0 description:
Libraries for working with WebP images (libsharpyuv library)

libsharpyuv-1.6.0-r0 webpage:
https://developers.google.com/speed/webp

libsharpyuv-1.6.0-r0 installed size:
25 KiB

libsharpyuv-1.6.0-r0 license:
BSD-3-Clause

```

### `apk` package: `libsm`

```console
libsm-1.2.6-r0 description:
X11 Session Management library

libsm-1.2.6-r0 webpage:
https://xorg.freedesktop.org/

libsm-1.2.6-r0 installed size:
33 KiB

libsm-1.2.6-r0 license:
MIT

```

### `apk` package: `libsodium`

```console
libsodium-1.0.22-r0 description:
P(ortable|ackageable) NaCl-based crypto library

libsodium-1.0.22-r0 webpage:
https://github.com/jedisct1/libsodium

libsodium-1.0.22-r0 installed size:
407 KiB

libsodium-1.0.22-r0 license:
ISC

```

### `apk` package: `libssl3`

```console
libssl3-3.5.10-r0 description:
SSL shared libraries

libssl3-3.5.10-r0 webpage:
https://www.openssl.org/

libssl3-3.5.10-r0 installed size:
831 KiB

libssl3-3.5.10-r0 license:
Apache-2.0

```

### `apk` package: `libstdc++`

```console
libstdc++-15.2.0-r5 description:
GNU C++ standard runtime library

libstdc++-15.2.0-r5 webpage:
https://gcc.gnu.org

libstdc++-15.2.0-r5 installed size:
2738 KiB

libstdc++-15.2.0-r5 license:
GPL-2.0-or-later AND LGPL-2.1-or-later

```

### `apk` package: `libstdc++-dev`

```console
libstdc++-dev-15.2.0-r5 description:
GNU C++ standard runtime library (development files)

libstdc++-dev-15.2.0-r5 webpage:
https://gcc.gnu.org

libstdc++-dev-15.2.0-r5 installed size:
21 MiB

libstdc++-dev-15.2.0-r5 license:
GPL-2.0-or-later AND LGPL-2.1-or-later

```

### `apk` package: `libtasn1`

```console
libtasn1-4.21.0-r0 description:
The ASN.1 library used in GNUTLS

libtasn1-4.21.0-r0 webpage:
https://www.gnu.org/software/gnutls/

libtasn1-4.21.0-r0 installed size:
65 KiB

libtasn1-4.21.0-r0 license:
LGPL-2.1-or-later

```

### `apk` package: `libunistring`

```console
libunistring-1.4.2-r0 description:
Library for manipulating Unicode strings and C strings

libunistring-1.4.2-r0 webpage:
https://www.gnu.org/software/libunistring/

libunistring-1.4.2-r0 installed size:
1877 KiB

libunistring-1.4.2-r0 license:
GPL-2.0-or-later OR LGPL-3.0-or-later

```

### `apk` package: `libuuid`

```console
libuuid-2.42.3-r1 description:
DCE compatible Universally Unique Identifier library

libuuid-2.42.3-r1 webpage:
https://git.kernel.org/cgit/utils/util-linux/util-linux.git

libuuid-2.42.3-r1 installed size:
29 KiB

libuuid-2.42.3-r1 license:
BSD-3-Clause

```

### `apk` package: `libwebp`

```console
libwebp-1.6.0-r0 description:
Libraries for working with WebP images

libwebp-1.6.0-r0 webpage:
https://developers.google.com/speed/webp

libwebp-1.6.0-r0 installed size:
545 KiB

libwebp-1.6.0-r0 license:
BSD-3-Clause

```

### `apk` package: `libwebpdemux`

```console
libwebpdemux-1.6.0-r0 description:
Libraries for working with WebP images (libwebpdemux library)

libwebpdemux-1.6.0-r0 webpage:
https://developers.google.com/speed/webp

libwebpdemux-1.6.0-r0 installed size:
21 KiB

libwebpdemux-1.6.0-r0 license:
BSD-3-Clause

```

### `apk` package: `libwebpmux`

```console
libwebpmux-1.6.0-r0 description:
Libraries for working with WebP images (libwebpmux library)

libwebpmux-1.6.0-r0 webpage:
https://developers.google.com/speed/webp

libwebpmux-1.6.0-r0 installed size:
45 KiB

libwebpmux-1.6.0-r0 license:
BSD-3-Clause

```

### `apk` package: `libx11`

```console
libx11-1.8.14-r0 description:
X11 client-side library

libx11-1.8.14-r0 webpage:
https://xorg.freedesktop.org/

libx11-1.8.14-r0 installed size:
2271 KiB

libx11-1.8.14-r0 license:
X11

```

### `apk` package: `libxau`

```console
libxau-1.0.12-r0 description:
X11 authorisation library

libxau-1.0.12-r0 webpage:
https://xorg.freedesktop.org/

libxau-1.0.12-r0 installed size:
13 KiB

libxau-1.0.12-r0 license:
MIT

```

### `apk` package: `libxcb`

```console
libxcb-1.17.0-r2 description:
X11 client-side library

libxcb-1.17.0-r2 webpage:
https://xcb.freedesktop.org/

libxcb-1.17.0-r2 installed size:
943 KiB

libxcb-1.17.0-r2 license:
MIT

```

### `apk` package: `libxdmcp`

```console
libxdmcp-1.1.5-r1 description:
X11 Display Manager Control Protocol library

libxdmcp-1.1.5-r1 webpage:
https://xorg.freedesktop.org/

libxdmcp-1.1.5-r1 installed size:
25 KiB

libxdmcp-1.1.5-r1 license:
MIT

```

### `apk` package: `libxext`

```console
libxext-1.3.7-r0 description:
X11 miscellaneous extensions library

libxext-1.3.7-r0 webpage:
https://xorg.freedesktop.org/

libxext-1.3.7-r0 installed size:
66 KiB

libxext-1.3.7-r0 license:
MIT

```

### `apk` package: `libxml2`

```console
libxml2-2.13.9-r2 description:
XML parsing library, version 2

libxml2-2.13.9-r2 webpage:
https://gitlab.gnome.org/GNOME/libxml2

libxml2-2.13.9-r2 installed size:
1046 KiB

libxml2-2.13.9-r2 license:
MIT

```

### `apk` package: `libxt`

```console
libxt-1.3.1-r0 description:
X11 toolkit intrinsics library

libxt-1.3.1-r0 webpage:
https://xorg.freedesktop.org/

libxt-1.3.1-r0 installed size:
347 KiB

libxt-1.3.1-r0 license:
MIT

```

### `apk` package: `libxxhash`

```console
libxxhash-0.8.3-r1 description:
Extremely fast non-cryptographic hash algorithm (libraries)

libxxhash-0.8.3-r1 webpage:
https://cyan4973.github.io/xxHash/

libxxhash-0.8.3-r1 installed size:
69 KiB

libxxhash-0.8.3-r1 license:
BSD-2-Clause

```

### `apk` package: `libzip`

```console
libzip-1.11.4-r2 description:
C library for manipulating zip archives

libzip-1.11.4-r2 webpage:
https://libzip.org/

libzip-1.11.4-r2 installed size:
102 KiB

libzip-1.11.4-r2 license:
BSD-3-Clause

```

### `apk` package: `lz4-libs`

```console
lz4-libs-1.10.0-r1 description:
LZ4 is lossless compression algorithm with fast decoder @ multiple GB/s per core. (libraries)

lz4-libs-1.10.0-r1 webpage:
https://github.com/lz4/lz4

lz4-libs-1.10.0-r1 installed size:
165 KiB

lz4-libs-1.10.0-r1 license:
BSD-2-Clause AND GPL-2.0-or-later

```

### `apk` package: `make`

```console
make-4.4.1-r4 description:
GNU make utility to maintain groups of programs

make-4.4.1-r4 webpage:
https://www.gnu.org/software/make

make-4.4.1-r4 installed size:
222 KiB

make-4.4.1-r4 license:
GPL-3.0-or-later

```

### `apk` package: `mpc1`

```console
mpc1-1.3.1-r1 description:
Multiprecision C library

mpc1-1.3.1-r1 webpage:
http://www.multiprecision.org/

mpc1-1.3.1-r1 installed size:
113 KiB

mpc1-1.3.1-r1 license:
LGPL-3.0-or-later

```

### `apk` package: `mpdecimal`

```console
mpdecimal-4.0.1-r0 description:
complete implementation of the General Decimal Arithmetic Specification

mpdecimal-4.0.1-r0 webpage:
https://www.bytereef.org/mpdecimal/index.html

mpdecimal-4.0.1-r0 installed size:
191 KiB

mpdecimal-4.0.1-r0 license:
BSD-2-Clause

```

### `apk` package: `mpfr4`

```console
mpfr4-4.2.2-r0 description:
multiple-precision floating-point library

mpfr4-4.2.2-r0 webpage:
https://www.mpfr.org/

mpfr4-4.2.2-r0 installed size:
661 KiB

mpfr4-4.2.2-r0 license:
LGPL-3.0-or-later

```

### `apk` package: `musl`

```console
musl-1.2.6-r3 description:
the musl c library (libc) implementation

musl-1.2.6-r3 webpage:
https://musl.libc.org/

musl-1.2.6-r3 installed size:
654 KiB

musl-1.2.6-r3 license:
MIT

```

### `apk` package: `musl-dev`

```console
musl-dev-1.2.6-r3 description:
the musl c library (libc) implementation (development files)

musl-dev-1.2.6-r3 webpage:
https://musl.libc.org/

musl-dev-1.2.6-r3 installed size:
9671 KiB

musl-dev-1.2.6-r3 license:
MIT

```

### `apk` package: `musl-utils`

```console
musl-utils-1.2.6-r3 description:
the musl c library (libc) implementation

musl-utils-1.2.6-r3 webpage:
https://musl.libc.org/

musl-utils-1.2.6-r3 installed size:
54 KiB

musl-utils-1.2.6-r3 license:
MIT AND BSD-2-Clause AND GPL-2.0-or-later

```

### `apk` package: `nano`

```console
nano-9.3-r0 description:
Enhanced clone of the Pico text editor

nano-9.3-r0 webpage:
https://www.nano-editor.org/

nano-9.3-r0 installed size:
308 KiB

nano-9.3-r0 license:
GPL-3.0-or-later

```

### `apk` package: `ncurses-terminfo-base`

```console
ncurses-terminfo-base-6.6_p20260516-r0 description:
Descriptions of common terminals

ncurses-terminfo-base-6.6_p20260516-r0 webpage:
https://invisible-island.net/ncurses/

ncurses-terminfo-base-6.6_p20260516-r0 installed size:
100 KiB

ncurses-terminfo-base-6.6_p20260516-r0 license:
X11

```

### `apk` package: `nettle`

```console
nettle-3.10.2-r0 description:
Low-level cryptographic library

nettle-3.10.2-r0 webpage:
https://www.lysator.liu.se/~nisse/nettle/

nettle-3.10.2-r0 installed size:
583 KiB

nettle-3.10.2-r0 license:
GPL-2.0-or-later OR LGPL-3.0-or-later

```

### `apk` package: `nghttp2-libs`

```console
nghttp2-libs-1.70.0-r0 description:
HTTP/2 C client, server and proxy (libraries)

nghttp2-libs-1.70.0-r0 webpage:
https://nghttp2.org

nghttp2-libs-1.70.0-r0 installed size:
129 KiB

nghttp2-libs-1.70.0-r0 license:
MIT

```

### `apk` package: `nodejs`

```console
nodejs-24.22.3-r0 description:
JavaScript runtime built on V8 engine - LTS version

nodejs-24.22.3-r0 webpage:
https://nodejs.org/

nodejs-24.22.3-r0 installed size:
49 MiB

nodejs-24.22.3-r0 license:
MIT

```

### `apk` package: `oniguruma`

```console
oniguruma-6.9.10-r0 description:
a regular expressions library

oniguruma-6.9.10-r0 webpage:
https://github.com/kkos/oniguruma

oniguruma-6.9.10-r0 installed size:
547 KiB

oniguruma-6.9.10-r0 license:
BSD-2-Clause

```

### `apk` package: `openjpeg`

```console
openjpeg-2.5.4-r2 description:
Open-source implementation of JPEG2000 image codec

openjpeg-2.5.4-r2 webpage:
https://www.openjpeg.org/

openjpeg-2.5.4-r2 installed size:
305 KiB

openjpeg-2.5.4-r2 license:
BSD-2-Clause

```

### `apk` package: `openssh-client-common`

```console
openssh-client-common-10.3_p1-r2 description:
OpenBSD's SSH client common files

openssh-client-common-10.3_p1-r2 webpage:
https://www.openssh.com/portable.html

openssh-client-common-10.3_p1-r2 installed size:
2226 KiB

openssh-client-common-10.3_p1-r2 license:
SSH-OpenSSH

```

### `apk` package: `openssh-client-default`

```console
openssh-client-default-10.3_p1-r2 description:
OpenBSD's SSH client

openssh-client-default-10.3_p1-r2 webpage:
https://www.openssh.com/portable.html

openssh-client-default-10.3_p1-r2 installed size:
722 KiB

openssh-client-default-10.3_p1-r2 license:
SSH-OpenSSH

```

### `apk` package: `openssh-keygen`

```console
openssh-keygen-10.3_p1-r2 description:
ssh helper program for generating keys

openssh-keygen-10.3_p1-r2 webpage:
https://www.openssh.com/portable.html

openssh-keygen-10.3_p1-r2 installed size:
358 KiB

openssh-keygen-10.3_p1-r2 license:
SSH-OpenSSH

```

### `apk` package: `openssl`

```console
openssl-3.5.10-r0 description:
Toolkit for Transport Layer Security (TLS)

openssl-3.5.10-r0 webpage:
https://www.openssl.org/

openssl-3.5.10-r0 installed size:
801 KiB

openssl-3.5.10-r0 license:
Apache-2.0

```

### `apk` package: `p11-kit`

```console
p11-kit-0.26.2-r0 description:
Library for loading and sharing PKCS#11 modules

p11-kit-0.26.2-r0 webpage:
https://p11-glue.freedesktop.org/

p11-kit-0.26.2-r0 installed size:
1549 KiB

p11-kit-0.26.2-r0 license:
BSD-3-Clause

```

### `apk` package: `patch`

```console
patch-2.8.1-r0 description:
Utility to apply diffs to files

patch-2.8.1-r0 webpage:
https://www.gnu.org/software/patch/patch.html

patch-2.8.1-r0 installed size:
126 KiB

patch-2.8.1-r0 license:
GPL-3.0-or-later

```

### `apk` package: `pcre2`

```console
pcre2-10.49-r0 description:
Perl-compatible regular expression library

pcre2-10.49-r0 webpage:
https://pcre.org/

pcre2-10.49-r0 installed size:
779 KiB

pcre2-10.49-r0 license:
BSD-3-Clause

```

### `apk` package: `popt`

```console
popt-1.19-r4 description:
commandline option parser

popt-1.19-r4 webpage:
https://github.com/rpm-software-management/popt

popt-1.19-r4 installed size:
42 KiB

popt-1.19-r4 license:
MIT

```

### `apk` package: `pyc`

```console
pyc-3.14.10-r2 description:
Meta package for pulling in all -pyc packages

pyc-3.14.10-r2 webpage:
https://www.python.org/

pyc-3.14.10-r2 installed size:
0 B

pyc-3.14.10-r2 license:
PSF-2.0

```

### `apk` package: `python3`

```console
python3-3.14.10-r2 description:
High-level scripting language

python3-3.14.10-r2 webpage:
https://www.python.org/

python3-3.14.10-r2 installed size:
22 MiB

python3-3.14.10-r2 license:
PSF-2.0

```

### `apk` package: `python3-ndbm`

```console
python3-ndbm-3.14.10-r3 description:
Python stdlib extension module _dbm (dbm.ndbm)

python3-ndbm-3.14.10-r3 webpage:
https://www.python.org/

python3-ndbm-3.14.10-r3 installed size:
18 KiB

python3-ndbm-3.14.10-r3 license:
PSF-2.0

```

### `apk` package: `python3-pyc`

```console
python3-pyc-3.14.10-r2 description:
High-level scripting language (install .pyc cache files)

python3-pyc-3.14.10-r2 webpage:
https://www.python.org/

python3-pyc-3.14.10-r2 installed size:
0 B

python3-pyc-3.14.10-r2 license:
PSF-2.0

```

### `apk` package: `python3-pycache-pyc0`

```console
python3-pycache-pyc0-3.14.10-r2 description:
High-level scripting language (.pyc pycache files)

python3-pycache-pyc0-3.14.10-r2 webpage:
https://www.python.org/

python3-pycache-pyc0-3.14.10-r2 installed size:
11 MiB

python3-pycache-pyc0-3.14.10-r2 license:
PSF-2.0

```

### `apk` package: `readline`

```console
readline-8.3.3-r1 description:
GNU readline library

readline-8.3.3-r1 webpage:
https://tiswww.cwru.edu/php/chet/readline/rltop.html

readline-8.3.3-r1 installed size:
292 KiB

readline-8.3.3-r1 license:
GPL-3.0-or-later

```

### `apk` package: `rsync`

```console
rsync-3.5.2-r1 description:
A file transfer program to keep remote files in sync

rsync-3.5.2-r1 webpage:
https://rsync.samba.org/

rsync-3.5.2-r1 installed size:
444 KiB

rsync-3.5.2-r1 license:
GPL-3.0-or-later

```

### `apk` package: `scanelf`

```console
scanelf-1.3.9-r1 description:
Scan ELF binaries for stuff

scanelf-1.3.9-r1 webpage:
https://wiki.gentoo.org/wiki/Hardened/PaX_Utilities

scanelf-1.3.9-r1 installed size:
65 KiB

scanelf-1.3.9-r1 license:
GPL-2.0-only

```

### `apk` package: `simdjson`

```console
simdjson-4.2.4-r0 description:
Parsing gigabytes of JSON per second

simdjson-4.2.4-r0 webpage:
https://simdjson.org/

simdjson-4.2.4-r0 installed size:
238 KiB

simdjson-4.2.4-r0 license:
Apache-2.0 OR MIT

```

### `apk` package: `simdutf`

```console
simdutf-9.0.0-r0 description:
Unicode validation and transcoding at billions of characters per second

simdutf-9.0.0-r0 webpage:
https://simdutf.github.io/simdutf/

simdutf-9.0.0-r0 installed size:
649 KiB

simdutf-9.0.0-r0 license:
Apache-2.0 OR MIT

```

### `apk` package: `sqlite-libs`

```console
sqlite-libs-3.53.4-r0 description:
C library that implements an SQL database engine (libraries)

sqlite-libs-3.53.4-r0 webpage:
https://www.sqlite.org/

sqlite-libs-3.53.4-r0 installed size:
1602 KiB

sqlite-libs-3.53.4-r0 license:
blessing

```

### `apk` package: `ssl_client`

```console
ssl_client-1.37.0-r31 description:
External ssl_client for busybox wget

ssl_client-1.37.0-r31 webpage:
https://busybox.net/

ssl_client-1.37.0-r31 installed size:
14 KiB

ssl_client-1.37.0-r31 license:
GPL-2.0-only

```

### `apk` package: `tar`

```console
tar-1.35-r5 description:
Utility used to store, backup, and transport files

tar-1.35-r5 webpage:
https://www.gnu.org/software/tar/

tar-1.35-r5 installed size:
399 KiB

tar-1.35-r5 license:
GPL-3.0-or-later

```

### `apk` package: `tiff`

```console
tiff-4.7.2-r0 description:
Support for the Tag Image File Format or TIFF

tiff-4.7.2-r0 webpage:
https://gitlab.com/libtiff/libtiff

tiff-4.7.2-r0 installed size:
461 KiB

tiff-4.7.2-r0 license:
libtiff

```

### `apk` package: `unzip`

```console
unzip-6.0-r16 description:
Extract PKZIP-compatible .zip files

unzip-6.0-r16 webpage:
http://www.info-zip.org/UnZip.html

unzip-6.0-r16 installed size:
244 KiB

unzip-6.0-r16 license:
custom

```

### `apk` package: `xz`

```console
xz-5.8.4-r0 description:
Library and CLI tools for XZ and LZMA compressed files

xz-5.8.4-r0 webpage:
https://tukaani.org/xz/

xz-5.8.4-r0 installed size:
162 KiB

xz-5.8.4-r0 license:
GPL-2.0-or-later AND 0BSD AND Public-Domain AND LGPL-2.1-or-later

```

### `apk` package: `xz-libs`

```console
xz-libs-5.8.4-r0 description:
Library and CLI tools for XZ and LZMA compressed files (libraries)

xz-libs-5.8.4-r0 webpage:
https://tukaani.org/xz/

xz-libs-5.8.4-r0 installed size:
221 KiB

xz-libs-5.8.4-r0 license:
GPL-2.0-or-later AND 0BSD AND Public-Domain AND LGPL-2.1-or-later

```

### `apk` package: `zip`

```console
zip-3.0-r13 description:
Creates PKZIP-compatible .zip files

zip-3.0-r13 webpage:
http://www.info-zip.org/pub/infozip/Zip.html

zip-3.0-r13 installed size:
372 KiB

zip-3.0-r13 license:
Info-ZIP

```

### `apk` package: `zlib`

```console
zlib-1.4-r0 description:
A compression/decompression Library

zlib-1.4-r0 webpage:
https://zlib.net/

zlib-1.4-r0 installed size:
105 KiB

zlib-1.4-r0 license:
Zlib

```

### `apk` package: `zstd-libs`

```console
zstd-libs-1.6.0-r1 description:
Zstandard - Fast real-time compression algorithm (libraries)

zstd-libs-1.6.0-r1 webpage:
https://facebook.github.io/zstd/

zstd-libs-1.6.0-r1 installed size:
649 KiB

zstd-libs-1.6.0-r1 license:
BSD-3-Clause OR GPL-2.0-or-later

```
