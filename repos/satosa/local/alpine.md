# `satosa:8.6.0-alpine3.24`

## Docker Metadata

- Image ID: `sha256:9d2fec8e5833d13c19b08ab72b29bbef1dbddbf2f134a9d884fa41df17e65383`
- Created: `2026-12-08T22:26:28.317995297Z`
- Virtual Size: ~ 164.84 Mb  
  (total size of all layers on-disk)
- Arch: `linux`/`amd64`
- Entrypoint: `["docker-entrypoint.sh"]`
- Command: `["gunicorn","-b0.0.0.0:8080","satosa.wsgi:app"]`
- Environment:
  - `PATH=/usr/local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin`
  - `LANG=C.UTF-8`
  - `PYTHON_VERSION=3.14.11`
  - `PYTHON_SHA256=700b6544c39dab58dcde2d9358e77a3408995aa1bf9fa6eb51105432fe4e6335`
  - `SATOSA_VERSION=8.6.0`

## `apk` (`.apk`-based packages)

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

### `apk` package: `libxml2`

```console
libxml2-2.13.9-r5 description:
XML parsing library, version 2

libxml2-2.13.9-r5 webpage:
https://gitlab.gnome.org/GNOME/libxml2

libxml2-2.13.9-r5 installed size:
1050 KiB

libxml2-2.13.9-r5 license:
MIT

```

### `apk` package: `libxml2-utils`

```console
libxml2-utils-2.13.9-r5 description:
XML utilities

libxml2-utils-2.13.9-r5 webpage:
https://gitlab.gnome.org/GNOME/libxml2

libxml2-utils-2.13.9-r5 installed size:
80 KiB

libxml2-utils-2.13.9-r5 license:
MIT

```

### `apk` package: `libxslt`

```console
libxslt-1.1.43-r4 description:
XML stylesheet transformation library

libxslt-1.1.43-r4 webpage:
http://xmlsoft.org/XSLT/

libxslt-1.1.43-r4 installed size:
305 KiB

libxslt-1.1.43-r4 license:
X11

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

### `apk` package: `sqlite-libs`

```console
sqlite-libs-3.54.1-r0 description:
C library that implements an SQL database engine (libraries)

sqlite-libs-3.54.1-r0 webpage:
https://www.sqlite.org/

sqlite-libs-3.54.1-r0 installed size:
1625 KiB

sqlite-libs-3.54.1-r0 license:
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

### `apk` package: `tzdata`

```console
tzdata-2026f-r0 description:
Timezone data

tzdata-2026f-r0 webpage:
https://www.iana.org/time-zones

tzdata-2026f-r0 installed size:
441 KiB

tzdata-2026f-r0 license:
Public-Domain

```

### `apk` package: `xmlsec`

```console
xmlsec-1.3.11-r0 description:
C based implementation for XML Signature Syntax and Processing and XML Encryption Syntax and Processing

xmlsec-1.3.11-r0 webpage:
https://github.com/lsh123/xmlsec/

xmlsec-1.3.11-r0 installed size:
1147 KiB

xmlsec-1.3.11-r0 license:
MIT

```

### `apk` package: `xz-libs`

```console
xz-libs-5.8.5-r0 description:
Library and CLI tools for XZ and LZMA compressed files (libraries)

xz-libs-5.8.5-r0 webpage:
https://tukaani.org/xz/

xz-libs-5.8.5-r0 installed size:
229 KiB

xz-libs-5.8.5-r0 license:
GPL-2.0-or-later AND 0BSD AND Public-Domain AND LGPL-2.1-or-later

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
