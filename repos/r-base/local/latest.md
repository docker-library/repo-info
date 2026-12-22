# `r-base:4.6.2`

## Docker Metadata

- Image ID: `sha256:66adb70a896137955519308a910210c44a7211ea372216f5794cfc95a7f3a7b9`
- Created: `2026-12-19T02:33:08.394284201Z`
- Virtual Size: ~ 988.18 Mb  
  (total size of all layers on-disk)
- Arch: `linux`/`amd64`
- Command: `["R"]`
- Environment:
  - `PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin`
  - `LC_ALL=en_US.UTF-8`
  - `LANG=en_US.UTF-8`
  - `R_BASE_VERSION=4.6.2`
- Labels:
  - `org.opencontainers.image.authors=Dirk Eddelbuettel <edd@debian.org>`
  - `org.opencontainers.image.licenses=GPL-2.0-or-later`
  - `org.opencontainers.image.source=https://github.com/rocker-org/rocker`
  - `org.opencontainers.image.vendor=Rocker Project`

## `dpkg` (`.deb`-based packages)

### `dpkg` source package: `acl=2.4.0-1`

Binary Packages:

- `libacl1:amd64=2.4.0-1`

Licenses: (parsed from: `/usr/share/doc/libacl1/copyright`)

- `GPL-2`
- `GPL-2+`
- `LGPL-2+`
- `LGPL-2.1`

Source:

```console
$ apt-get source -qq --print-uris acl=2.4.0-1
'http://deb.debian.org/debian/pool/main/a/acl/acl_2.4.0-1.dsc' acl_2.4.0-1.dsc 2624 SHA256:b987ebbeb3d498794bad29cd65301b77384978493d8765c94dba8bad8fa325b6
'http://deb.debian.org/debian/pool/main/a/acl/acl_2.4.0.orig.tar.xz' acl_2.4.0.orig.tar.xz 384828 SHA256:e661131456d2708a01c614a0f400e11d7d1bfaeb6f3e74b75bb980b72f0161a3
'http://deb.debian.org/debian/pool/main/a/acl/acl_2.4.0.orig.tar.xz.asc' acl_2.4.0.orig.tar.xz.asc 833 SHA256:5f4f0b9b78821764fe6b88e32aef6ec519628522c211c36706bcb78d6f3f036b
'http://deb.debian.org/debian/pool/main/a/acl/acl_2.4.0-1.debian.tar.xz' acl_2.4.0-1.debian.tar.xz 47932 SHA256:65931c2fb3e821bda67f8d8d72d77e99ac61502748dcdf38b6805fe89339085e
```

Other potentially useful URLs:

- https://sources.debian.net/src/acl/2.4.0-1/ (for browsing the source)
- https://sources.debian.net/src/acl/2.4.0-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/acl/2.4.0-1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `apt=3.3.7`

Binary Packages:

- `apt=3.3.7`
- `libapt-pkg7.0:amd64=3.3.7`

Licenses: (parsed from: `/usr/share/doc/apt/copyright`, `/usr/share/doc/libapt-pkg7.0/copyright`)

- `BSD-3-clause`
- `Expat`
- `GPL-2`
- `GPL-2+`
- `curl`

**WARNING:** unable to find source (`apt-get source` failed or returned no results)!  
This is *usually* due to a new package version being released and the old version being removed.

The source package *may* still be available for download from:

- http://snapshot.debian.org/package/apt/3.3.7/


### `dpkg` source package: `attr=1:2.6.0-1`

Binary Packages:

- `libattr1:amd64=1:2.6.0-1`

Licenses: (parsed from: `/usr/share/doc/libattr1/copyright`)

- `GPL-2`
- `GPL-2+`
- `LGPL-2+`
- `LGPL-2.1`

Source:

```console
$ apt-get source -qq --print-uris attr=1:2.6.0-1
'http://deb.debian.org/debian/pool/main/a/attr/attr_2.6.0-1.dsc' attr_2.6.0-1.dsc 2616 SHA256:201f355d744a87cfba8bbbcac317334ae4546ec53f37df75355fa67bf26e991b
'http://deb.debian.org/debian/pool/main/a/attr/attr_2.6.0.orig.tar.xz' attr_2.6.0.orig.tar.xz 343608 SHA256:6c8a2148a7b85043b68492bce43316b0e2e214fc4e628c7ede078e76e216330b
'http://deb.debian.org/debian/pool/main/a/attr/attr_2.6.0.orig.tar.xz.asc' attr_2.6.0.orig.tar.xz.asc 862 SHA256:2af9e7ab3f24f1b4c0ec753a788c6ba588460d80f1ef852df23e1dfa2575e0ec
'http://deb.debian.org/debian/pool/main/a/attr/attr_2.6.0-1.debian.tar.xz' attr_2.6.0-1.debian.tar.xz 56048 SHA256:b2a04e8170dbab934c5d43087deffeaa42168fdf3f31933ac28f62cb7995c6ab
```

Other potentially useful URLs:

- https://sources.debian.net/src/attr/1:2.6.0-1/ (for browsing the source)
- https://sources.debian.net/src/attr/1:2.6.0-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/attr/1:2.6.0-1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `audit=1:4.2.1-1.3`

Binary Packages:

- `libaudit-common=1:4.2.1-1.3`
- `libaudit1:amd64=1:4.2.1-1.3`

Licenses: (parsed from: `/usr/share/doc/libaudit-common/copyright`, `/usr/share/doc/libaudit1/copyright`)

- `GPL-2`
- `LGPL-2.1`

**WARNING:** unable to find source (`apt-get source` failed or returned no results)!  
This is *usually* due to a new package version being released and the old version being removed.

The source package *may* still be available for download from:

- http://snapshot.debian.org/package/audit/1:4.2.1-1.3/


### `dpkg` source package: `base-files=14.2`

Binary Packages:

- `base-files=14.2`

Licenses: (parsed from: `/usr/share/doc/base-files/copyright`)

- `GPL-2`
- `GPL-2+`
- `verbatim`

Source:

```console
$ apt-get source -qq --print-uris base-files=14.2
'http://deb.debian.org/debian/pool/main/b/base-files/base-files_14.2.dsc' base-files_14.2.dsc 1215 SHA256:e66dac428bfca466d6d62694f0b6436c6d7cf86c193acc9cc1bb0b59991f17c3
'http://deb.debian.org/debian/pool/main/b/base-files/base-files_14.2.tar.xz' base-files_14.2.tar.xz 83180 SHA256:3a4e17a419df523a5ad53d1593b70d242a2163058744aaa69fb505ba2a8fba2e
```

Other potentially useful URLs:

- https://sources.debian.net/src/base-files/14.2/ (for browsing the source)
- https://sources.debian.net/src/base-files/14.2/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/base-files/14.2/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `base-passwd=3.6.8`

Binary Packages:

- `base-passwd=3.6.8`

Licenses: (parsed from: `/usr/share/doc/base-passwd/copyright`)

- `GPL-2`
- `public-domain`

Source:

```console
$ apt-get source -qq --print-uris base-passwd=3.6.8
'http://deb.debian.org/debian/pool/main/b/base-passwd/base-passwd_3.6.8.dsc' base-passwd_3.6.8.dsc 2044 SHA256:e76e572d2653f2b8eda64c662f5b4310a978ef1fdd039410ace5f6355c3af7d6
'http://deb.debian.org/debian/pool/main/b/base-passwd/base-passwd_3.6.8.tar.xz' base-passwd_3.6.8.tar.xz 61840 SHA256:fab3d0e6e8b641e116bda9bd5f7a7ed24482384c1513f6a369b506327fbc8dde
```

Other potentially useful URLs:

- https://sources.debian.net/src/base-passwd/3.6.8/ (for browsing the source)
- https://sources.debian.net/src/base-passwd/3.6.8/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/base-passwd/3.6.8/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `bash=5.3-4`

Binary Packages:

- `bash=5.3-4+b1`

Licenses: (parsed from: `/usr/share/doc/bash/copyright`)

- `BSD-4-clause-UC`
- `GFDL-1.3`
- `GFDL-NIV-1.3`
- `GPL-2`
- `GPL-2+`
- `GPL-3`
- `GPL-3+`
- `GPL-3+ with Bison exception`
- `Latex2e`
- `MIT-like`
- `permissive`

Source:

```console
$ apt-get source -qq --print-uris bash=5.3-4
'http://deb.debian.org/debian/pool/main/b/bash/bash_5.3-4.dsc' bash_5.3-4.dsc 2141 SHA256:a91be13bcf3b46410ae2a3d83e2fe212578cd24a929ec6944c3c4b855b72b064
'http://deb.debian.org/debian/pool/main/b/bash/bash_5.3.orig.tar.xz' bash_5.3.orig.tar.xz 5571836 SHA256:a70de6bb41f5e192534a5a1836b1d7fad9a8d4818a6e1506d70f38441552c17a
'http://deb.debian.org/debian/pool/main/b/bash/bash_5.3-4.debian.tar.xz' bash_5.3-4.debian.tar.xz 93956 SHA256:b6919799a6a598beed477981d9c18bd84ef3e916c1a8b50f648bb1fff2f2ead6
```

Other potentially useful URLs:

- https://sources.debian.net/src/bash/5.3-4/ (for browsing the source)
- https://sources.debian.net/src/bash/5.3-4/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/bash/5.3-4/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `binutils=2.47.50.20261212-1`

Binary Packages:

- `binutils=2.47.50.20261212-1`
- `binutils-common:amd64=2.47.50.20261212-1`
- `binutils-x86-64-linux-gnu=2.47.50.20261212-1`
- `libbinutils:amd64=2.47.50.20261212-1`
- `libctf-nobfd0:amd64=2.47.50.20261212-1`
- `libctf0:amd64=2.47.50.20261212-1`
- `libgprofng0:amd64=2.47.50.20261212-1`
- `libsframe3:amd64=2.47.50.20261212-1`

Licenses: (parsed from: `/usr/share/doc/binutils/copyright`, `/usr/share/doc/binutils-common/copyright`, `/usr/share/doc/binutils-x86-64-linux-gnu/copyright`, `/usr/share/doc/libbinutils/copyright`, `/usr/share/doc/libctf-nobfd0/copyright`, `/usr/share/doc/libctf0/copyright`, `/usr/share/doc/libgprofng0/copyright`, `/usr/share/doc/libsframe3/copyright`)

- `GFDL`
- `GPL`
- `LGPL`

Source:

```console
$ apt-get source -qq --print-uris binutils=2.47.50.20261212-1
'http://deb.debian.org/debian/pool/main/b/binutils/binutils_2.47.50.20261212-1.dsc' binutils_2.47.50.20261212-1.dsc 11619 SHA256:273c68dddd324c3fd17bfc69668516d47a1a7a6015aeeb5a36d12d7512f6884c
'http://deb.debian.org/debian/pool/main/b/binutils/binutils_2.47.50.20261212.orig.tar.xz' binutils_2.47.50.20261212.orig.tar.xz 25193756 SHA256:af3a1e7cd2ea6a7835e24af39b7129ec539d21623408245766d235feb142d556
'http://deb.debian.org/debian/pool/main/b/binutils/binutils_2.47.50.20261212-1.debian.tar.xz' binutils_2.47.50.20261212-1.debian.tar.xz 124648 SHA256:c828aa4261b7abc57c5ce9ab3cee57d65c69a060a8f3ffaaa98fec34cd0d292a
```

Other potentially useful URLs:

- https://sources.debian.net/src/binutils/2.47.50.20261212-1/ (for browsing the source)
- https://sources.debian.net/src/binutils/2.47.50.20261212-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/binutils/2.47.50.20261212-1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `boot=1.3-32-1`

Binary Packages:

- `r-cran-boot=1.3-32-1`

Licenses: (parsed from: `/usr/share/doc/r-cran-boot/copyright`)

- `'unlimited distribution'`

Source:

```console
$ apt-get source -qq --print-uris boot=1.3-32-1
'http://deb.debian.org/debian/pool/main/b/boot/boot_1.3-32-1.dsc' boot_1.3-32-1.dsc 1802 SHA256:be6caffe2a0a4745ce179149003d99bd31be74a7fade6b4d8aac2ca4f31a3b2d
'http://deb.debian.org/debian/pool/main/b/boot/boot_1.3-32.orig.tar.gz' boot_1.3-32.orig.tar.gz 238282 SHA256:3a05aced6fea42a5c310c5c6ab7a2019f69f757f5e77c4961183977747136c97
'http://deb.debian.org/debian/pool/main/b/boot/boot_1.3-32-1.debian.tar.xz' boot_1.3-32-1.debian.tar.xz 5448 SHA256:0e255004401b69c47e584a29ded445eeb2526d0fb06e000c3fc67666b186db07
```

Other potentially useful URLs:

- https://sources.debian.net/src/boot/1.3-32-1/ (for browsing the source)
- https://sources.debian.net/src/boot/1.3-32-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/boot/1.3-32-1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `brotli=1.2.1-1`

Binary Packages:

- `libbrotli1:amd64=1.2.1-1`

Licenses: (parsed from: `/usr/share/doc/libbrotli1/copyright`)

- `MIT`

Source:

```console
$ apt-get source -qq --print-uris brotli=1.2.1-1
'http://deb.debian.org/debian/pool/main/b/brotli/brotli_1.2.1-1.dsc' brotli_1.2.1-1.dsc 2263 SHA256:e8c33986063e7fba2bc4d1558985d1110894ad875f4683b7f0e9c55689f5157e
'http://deb.debian.org/debian/pool/main/b/brotli/brotli_1.2.1.orig.tar.gz' brotli_1.2.1.orig.tar.gz 646632 SHA256:faa6efa5345f2a63076190f5f6e63454a881fa03696271775a30d59de7cd6e91
'http://deb.debian.org/debian/pool/main/b/brotli/brotli_1.2.1-1.debian.tar.xz' brotli_1.2.1-1.debian.tar.xz 6528 SHA256:147b2ea3d607fb202b02a3129881002f9746ab1e269200b47ecf640d5203a524
```

Other potentially useful URLs:

- https://sources.debian.net/src/brotli/1.2.1-1/ (for browsing the source)
- https://sources.debian.net/src/brotli/1.2.1-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/brotli/1.2.1-1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `build-essential=12.13`

Binary Packages:

- `build-essential=12.13`

Licenses: (parsed from: `/usr/share/doc/build-essential/copyright`)

- `GPL`

Source:

```console
$ apt-get source -qq --print-uris build-essential=12.13
'http://deb.debian.org/debian/pool/main/b/build-essential/build-essential_12.13.dsc' build-essential_12.13.dsc 2273 SHA256:c03534400a107e22ffda5337cef19e53b9d090bdc3f646fe4908c073a249a85a
'http://deb.debian.org/debian/pool/main/b/build-essential/build-essential_12.13.tar.xz' build-essential_12.13.tar.xz 55484 SHA256:a7789abdf930990dbdda019baddf549dea144585d08af4553f5f3c69b548d49c
```

Other potentially useful URLs:

- https://sources.debian.net/src/build-essential/12.13/ (for browsing the source)
- https://sources.debian.net/src/build-essential/12.13/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/build-essential/12.13/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `bzip2=1.0.8-7`

Binary Packages:

- `bzip2=1.0.8-7`
- `libbz2-1.0:amd64=1.0.8-7`
- `libbz2-dev:amd64=1.0.8-7`

Licenses: (parsed from: `/usr/share/doc/bzip2/copyright`, `/usr/share/doc/libbz2-1.0/copyright`, `/usr/share/doc/libbz2-dev/copyright`)

- `BSD-variant`
- `GPL-2`

Source:

```console
$ apt-get source -qq --print-uris bzip2=1.0.8-7
'http://deb.debian.org/debian/pool/main/b/bzip2/bzip2_1.0.8-7.dsc' bzip2_1.0.8-7.dsc 2181 SHA256:30d61f317f2a0d980cde71f114658729672d9a78a33dbc5f16cc37cd49e7d839
'http://deb.debian.org/debian/pool/main/b/bzip2/bzip2_1.0.8.orig.tar.gz' bzip2_1.0.8.orig.tar.gz 810029 SHA256:ab5a03176ee106d3f0fa90e381da478ddae405918153cca248e682cd0c4a2269
'http://deb.debian.org/debian/pool/main/b/bzip2/bzip2_1.0.8-7.debian.tar.bz2' bzip2_1.0.8-7.debian.tar.bz2 27757 SHA256:42ec8fcdb8e70268704b31dace78b31a390eb215417893cf28708788d62f91e1
```

Other potentially useful URLs:

- https://sources.debian.net/src/bzip2/1.0.8-7/ (for browsing the source)
- https://sources.debian.net/src/bzip2/1.0.8-7/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/bzip2/1.0.8-7/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `ca-certificates=20261130`

Binary Packages:

- `ca-certificates=20261130`

Licenses: (parsed from: `/usr/share/doc/ca-certificates/copyright`)

- `GPL-2`
- `GPL-2+`
- `MPL-2.0`

Source:

```console
$ apt-get source -qq --print-uris ca-certificates=20261130
'http://deb.debian.org/debian/pool/main/c/ca-certificates/ca-certificates_20261130.dsc' ca-certificates_20261130.dsc 1766 SHA256:d236161cb57c98632c2891c8688aed901c3c9e88a4c27c1c78d2a2ad33e1e9aa
'http://deb.debian.org/debian/pool/main/c/ca-certificates/ca-certificates_20261130.tar.xz' ca-certificates_20261130.tar.xz 270044 SHA256:d469c8dd18e7a86ea8eb2a6ec15b7febdcc7aaf97793dcb63b4ceecb3e9a6e20
```

Other potentially useful URLs:

- https://sources.debian.net/src/ca-certificates/20261130/ (for browsing the source)
- https://sources.debian.net/src/ca-certificates/20261130/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/ca-certificates/20261130/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `cairo=1.18.6-1`

Binary Packages:

- `libcairo2:amd64=1.18.6-1`

Licenses: (parsed from: `/usr/share/doc/libcairo2/copyright`)

- `LGPL-2.1`

Source:

```console
$ apt-get source -qq --print-uris cairo=1.18.6-1
'http://deb.debian.org/debian/pool/main/c/cairo/cairo_1.18.6-1.dsc' cairo_1.18.6-1.dsc 2799 SHA256:09b9080661301112b57ceedf62887395c2c4c33d8ff2a9baef236788d0d6deed
'http://deb.debian.org/debian/pool/main/c/cairo/cairo_1.18.6.orig.tar.xz' cairo_1.18.6.orig.tar.xz 32725456 SHA256:1c767308174337a74694da0f3ec069c271452163a1ef4540964c50c301f157d4
'http://deb.debian.org/debian/pool/main/c/cairo/cairo_1.18.6-1.debian.tar.xz' cairo_1.18.6-1.debian.tar.xz 34808 SHA256:f6a83b48bb920d0dd8e1f73ae9f57289d87bead837ca3a766467839e0638b07b
```

Other potentially useful URLs:

- https://sources.debian.net/src/cairo/1.18.6-1/ (for browsing the source)
- https://sources.debian.net/src/cairo/1.18.6-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/cairo/1.18.6-1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `cdebconf=0.284`

Binary Packages:

- `libdebconfclient0:amd64=0.284`

Licenses: (parsed from: `/usr/share/doc/libdebconfclient0/copyright`)

- `BSD-2-Clause`
- `BSD-2-clause`
- `GPL-2`
- `GPL-2+`

Source:

```console
$ apt-get source -qq --print-uris cdebconf=0.284
'http://deb.debian.org/debian/pool/main/c/cdebconf/cdebconf_0.284.dsc' cdebconf_0.284.dsc 2754 SHA256:2d485ad0d9e3560c695fcfe7d48d6fcef4136f775c94d6e6d4647f48c71a5114
'http://deb.debian.org/debian/pool/main/c/cdebconf/cdebconf_0.284.tar.xz' cdebconf_0.284.tar.xz 286880 SHA256:48a5eeeffff94ee642c9c89df550d743125b02199b6a48a60e5f220c16dbc2cc
```

Other potentially useful URLs:

- https://sources.debian.net/src/cdebconf/0.284/ (for browsing the source)
- https://sources.debian.net/src/cdebconf/0.284/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/cdebconf/0.284/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `cluster=2.1.8.3-1`

Binary Packages:

- `r-cran-cluster=2.1.8.3-1`

Licenses: (parsed from: `/usr/share/doc/r-cran-cluster/copyright`)

- `GPL-2`
- `GPL-2+`

Source:

```console
$ apt-get source -qq --print-uris cluster=2.1.8.3-1
'http://deb.debian.org/debian/pool/main/c/cluster/cluster_2.1.8.3-1.dsc' cluster_2.1.8.3-1.dsc 1845 SHA256:61380bb13adb9e5dd422ed9eab82bd71952f3a8ff67e9efcc10814d7568b1fea
'http://deb.debian.org/debian/pool/main/c/cluster/cluster_2.1.8.3.orig.tar.gz' cluster_2.1.8.3.orig.tar.gz 373042 SHA256:e240bebe2aa85f9d9f674cd7addc3dc9023f9e4c3f462eca94e582e22a5ce2e9
'http://deb.debian.org/debian/pool/main/c/cluster/cluster_2.1.8.3-1.debian.tar.xz' cluster_2.1.8.3-1.debian.tar.xz 4440 SHA256:f41647fcb8d245522422d219a5b3f82d6c76eb9c1a23edbeae8c796f9f9198bd
```

Other potentially useful URLs:

- https://sources.debian.net/src/cluster/2.1.8.3-1/ (for browsing the source)
- https://sources.debian.net/src/cluster/2.1.8.3-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/cluster/2.1.8.3-1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `codetools=0.2-20-1`

Binary Packages:

- `r-cran-codetools=0.2-20-1`

Licenses: (parsed from: `/usr/share/doc/r-cran-codetools/copyright`)

- `GPL-2`

Source:

```console
$ apt-get source -qq --print-uris codetools=0.2-20-1
'http://deb.debian.org/debian/pool/main/c/codetools/codetools_0.2-20-1.dsc' codetools_0.2-20-1.dsc 1859 SHA256:298e275af68522d839af2738a384e20c7d6f094d30483c06ba089025c70dd76e
'http://deb.debian.org/debian/pool/main/c/codetools/codetools_0.2-20.orig.tar.gz' codetools_0.2-20.orig.tar.gz 38683 SHA256:3be6f375ec178723ddfd559d1e8e85bfeee04a5fbaf9f53f2f844e1669fea863
'http://deb.debian.org/debian/pool/main/c/codetools/codetools_0.2-20-1.debian.tar.xz' codetools_0.2-20-1.debian.tar.xz 2916 SHA256:b244f4268d17492bde7834747e48f92657ad8adc5fc69aa12757d988744a4700
```

Other potentially useful URLs:

- https://sources.debian.net/src/codetools/0.2-20-1/ (for browsing the source)
- https://sources.debian.net/src/codetools/0.2-20-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/codetools/0.2-20-1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `coreutils=9.12-0.3`

Binary Packages:

- `coreutils=9.12-0.3`

Licenses: (parsed from: `/usr/share/doc/coreutils/copyright`)

- `BSD-4-clause-UC`
- `FSFULLR`
- `GFDL-1.3`
- `GFDL-NIV-1.3`
- `GPL-3`
- `GPL-3+`
- `ISC`

Source:

```console
$ apt-get source -qq --print-uris coreutils=9.12-0.3
'http://deb.debian.org/debian/pool/main/c/coreutils/coreutils_9.12-0.3.dsc' coreutils_9.12-0.3.dsc 1334 SHA256:fd78cf0700a2cc2637e75874c4791f0b393de0220779cb0ca1a6edb5819be2e8
'http://deb.debian.org/debian/pool/main/c/coreutils/coreutils_9.12.orig.tar.xz' coreutils_9.12.orig.tar.xz 6704996 SHA256:a480198559733e9b3da999e90543ac6f888a2caa544d8d664c5a1f17e528e210
'http://deb.debian.org/debian/pool/main/c/coreutils/coreutils_9.12-0.3.debian.tar.xz' coreutils_9.12-0.3.debian.tar.xz 24700 SHA256:ea542e19b43876749bac120a0fdc81d8e89a079441a4f6a72fd4b073cc842c11
```

Other potentially useful URLs:

- https://sources.debian.net/src/coreutils/9.12-0.3/ (for browsing the source)
- https://sources.debian.net/src/coreutils/9.12-0.3/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/coreutils/9.12-0.3/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `curl=8.24.0-1`

Binary Packages:

- `libcurl4t64:amd64=8.24.0-1`

Licenses: (parsed from: `/usr/share/doc/libcurl4t64/copyright`)

- `BSD-3-Clause`
- `FSFUL`
- `FSFULLR`
- `GPL-2`
- `GPL-2+ with Autoconf-data exception`
- `GPL-2+ with Libtool exception`
- `GPL-3+ with Autoconf-data exception`
- `ISC`
- `OLDAP-2.8`
- `X11`
- `curl`

Source:

```console
$ apt-get source -qq --print-uris curl=8.24.0-1
'http://deb.debian.org/debian/pool/main/c/curl/curl_8.24.0-1.dsc' curl_8.24.0-1.dsc 3524 SHA256:385d98a3d2bf5acc2412f6f3dfb47b6b0580891cf9df7b862cbeab52faa3f654
'http://deb.debian.org/debian/pool/main/c/curl/curl_8.24.0.orig.tar.gz' curl_8.24.0.orig.tar.gz 4534211 SHA256:879678355aba249bff88332d297dae28c606dbd435720faa52d166c2abf15ef4
'http://deb.debian.org/debian/pool/main/c/curl/curl_8.24.0.orig.tar.gz.asc' curl_8.24.0.orig.tar.gz.asc 488 SHA256:4ea7ca97fb13b041ba29feaa635584d4b44827075bb8849dd0bb91cd87f3fac1
'http://deb.debian.org/debian/pool/main/c/curl/curl_8.24.0-1.debian.tar.xz' curl_8.24.0-1.debian.tar.xz 65608 SHA256:f9f9c94af8e10821081b32dc2940243ecd0c25ec37d34bb62e34a2d01569ea20
```

Other potentially useful URLs:

- https://sources.debian.net/src/curl/8.24.0-1/ (for browsing the source)
- https://sources.debian.net/src/curl/8.24.0-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/curl/8.24.0-1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `cyrus-sasl2=2.1.28+dfsg1-13`

Binary Packages:

- `libsasl2-2:amd64=2.1.28+dfsg1-13`
- `libsasl2-modules-db:amd64=2.1.28+dfsg1-13`

Licenses: (parsed from: `/usr/share/doc/libsasl2-2/copyright`, `/usr/share/doc/libsasl2-modules-db/copyright`)

- `BSD-2-clause`
- `BSD-2.2-clause`
- `BSD-3-Clause-Attribution`
- `BSD-3-clause`
- `BSD-3-clause-JANET`
- `BSD-3-clause-PADL`
- `BSD-4-clause-UC`
- `FSFULLR`
- `GPL-3`
- `GPL-3+`
- `IBM-as-is`
- `MIT-CMU`
- `MIT-Export`
- `MIT-OpenVision`
- `OpenLDAP`
- `RSA-MD`

Source:

```console
$ apt-get source -qq --print-uris cyrus-sasl2=2.1.28+dfsg1-13
'http://deb.debian.org/debian/pool/main/c/cyrus-sasl2/cyrus-sasl2_2.1.28%2bdfsg1-13.dsc' cyrus-sasl2_2.1.28+dfsg1-13.dsc 3497 SHA256:7943ca321f278a798b371ff940c6a0892a504aab8ce288ee9564920d8c51f9b6
'http://deb.debian.org/debian/pool/main/c/cyrus-sasl2/cyrus-sasl2_2.1.28%2bdfsg1.orig.tar.xz' cyrus-sasl2_2.1.28+dfsg1.orig.tar.xz 794540 SHA256:e796a5d85d1a85e1b433d43504e467f9075c7ebc0b45730a3996cf11b1deada4
'http://deb.debian.org/debian/pool/main/c/cyrus-sasl2/cyrus-sasl2_2.1.28%2bdfsg1-13.debian.tar.xz' cyrus-sasl2_2.1.28+dfsg1-13.debian.tar.xz 107888 SHA256:197dc2cccaa498f6de2ea69f7ca568a54f5c1bec229d8603075bcc0642b40d07
```

Other potentially useful URLs:

- https://sources.debian.net/src/cyrus-sasl2/2.1.28+dfsg1-13/ (for browsing the source)
- https://sources.debian.net/src/cyrus-sasl2/2.1.28+dfsg1-13/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/cyrus-sasl2/2.1.28+dfsg1-13/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `dash=0.5.12-13`

Binary Packages:

- `dash=0.5.12-13`

Licenses: (parsed from: `/usr/share/doc/dash/copyright`)

- `BSD-3-Clause`
- `BSD-3-clause`
- `GPL-2`
- `GPL-2+`
- `public-domain`

Source:

```console
$ apt-get source -qq --print-uris dash=0.5.12-13
'http://deb.debian.org/debian/pool/main/d/dash/dash_0.5.12-13.dsc' dash_0.5.12-13.dsc 1462 SHA256:0c7c876500504d681d7e5f1d63fbc8408aeefa2c4c772777e182978a36c6fa6a
'http://deb.debian.org/debian/pool/main/d/dash/dash_0.5.12.orig.tar.gz' dash_0.5.12.orig.tar.gz 246054 SHA256:6a474ac46e8b0b32916c4c60df694c82058d3297d8b385b74508030ca4a8f28a
'http://deb.debian.org/debian/pool/main/d/dash/dash_0.5.12-13.debian.tar.xz' dash_0.5.12-13.debian.tar.xz 48192 SHA256:6d17b386e1d5f4fdb940837eecd8c85fb36d49b516cec8ee8c763f19eff5d18f
```

Other potentially useful URLs:

- https://sources.debian.net/src/dash/0.5.12-13/ (for browsing the source)
- https://sources.debian.net/src/dash/0.5.12-13/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/dash/0.5.12-13/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `db5.3=5.3.28+dfsg2-12`

Binary Packages:

- `libdb5.3t64:amd64=5.3.28+dfsg2-12`

Licenses: (parsed from: `/usr/share/doc/libdb5.3t64/copyright`)

- `Artistic`
- `BSD-3-clause`
- `BSD-3-clause-fjord`
- `GPL`
- `GPL-3`
- `MIT-old`
- `Ms-PL`
- `Sleepycat`
- `TCL-like`
- `X11`
- `zlib`

Source:

```console
$ apt-get source -qq --print-uris db5.3=5.3.28+dfsg2-12
'http://deb.debian.org/debian/pool/main/d/db5.3/db5.3_5.3.28%2bdfsg2-12.dsc' db5.3_5.3.28+dfsg2-12.dsc 2466 SHA256:6409d66094945360a739a7e564402721f40f527f0f102158fa933b6d5a18c795
'http://deb.debian.org/debian/pool/main/d/db5.3/db5.3_5.3.28%2bdfsg2.orig.tar.xz' db5.3_5.3.28+dfsg2.orig.tar.xz 21287688 SHA256:ad41b507415dec8316e828b2230242af2251d2c86eefa3c7aa9ef47c5239ef33
'http://deb.debian.org/debian/pool/main/d/db5.3/db5.3_5.3.28%2bdfsg2-12.debian.tar.xz' db5.3_5.3.28+dfsg2-12.debian.tar.xz 36544 SHA256:ced49fb5af63eeef6f4edd603903a8ec22e0a598b570eac99e97652c82e8c433
```

Other potentially useful URLs:

- https://sources.debian.net/src/db5.3/5.3.28+dfsg2-12/ (for browsing the source)
- https://sources.debian.net/src/db5.3/5.3.28+dfsg2-12/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/db5.3/5.3.28+dfsg2-12/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `debconf=1.5.92`

Binary Packages:

- `debconf=1.5.92`

Licenses: (parsed from: `/usr/share/doc/debconf/copyright`)

- `BSD-2-clause`

Source:

```console
$ apt-get source -qq --print-uris debconf=1.5.92
'http://deb.debian.org/debian/pool/main/d/debconf/debconf_1.5.92.dsc' debconf_1.5.92.dsc 2202 SHA256:612d1b51713fc95b205b5f222af036b1541b13734e1f183a3f37e637eda187a9
'http://deb.debian.org/debian/pool/main/d/debconf/debconf_1.5.92.tar.xz' debconf_1.5.92.tar.xz 610068 SHA256:72265cb0315c0cc58a0d5abf0c032ffac2d071c8ba05bf830f9e0e73ca8ab219
```

Other potentially useful URLs:

- https://sources.debian.net/src/debconf/1.5.92/ (for browsing the source)
- https://sources.debian.net/src/debconf/1.5.92/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/debconf/1.5.92/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `debian-archive-keyring=2025.1`

Binary Packages:

- `debian-archive-keyring=2025.1`

Licenses: (parsed from: `/usr/share/doc/debian-archive-keyring/copyright`)

- `GPL`

Source:

```console
$ apt-get source -qq --print-uris debian-archive-keyring=2025.1
'http://deb.debian.org/debian/pool/main/d/debian-archive-keyring/debian-archive-keyring_2025.1.dsc' debian-archive-keyring_2025.1.dsc 1267 SHA256:09604bd8d4562a1e942e5d1a19a6b82447cbdeb2e7c7f0df7c32a2503647ea47
'http://deb.debian.org/debian/pool/main/d/debian-archive-keyring/debian-archive-keyring_2025.1.tar.xz' debian-archive-keyring_2025.1.tar.xz 138248 SHA256:2d019c3fa19c42da4d37571e473c296286dad0214cb3bd5cafd99f04a8bf5471
```

Other potentially useful URLs:

- https://sources.debian.net/src/debian-archive-keyring/2025.1/ (for browsing the source)
- https://sources.debian.net/src/debian-archive-keyring/2025.1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/debian-archive-keyring/2025.1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `debianutils=5.24`

Binary Packages:

- `debianutils=5.24`

Licenses: (parsed from: `/usr/share/doc/debianutils/copyright`)

- `GPL-2`
- `GPL-2+`
- `SMAIL-GPL`
- `public-domain`

Source:

```console
$ apt-get source -qq --print-uris debianutils=5.24
'http://deb.debian.org/debian/pool/main/d/debianutils/debianutils_5.24.dsc' debianutils_5.24.dsc 1631 SHA256:ad439aa6c596e74d6a72fd76029543d2d58145bb6bb79036e8fa8be77f6f35a7
'http://deb.debian.org/debian/pool/main/d/debianutils/debianutils_5.24.tar.xz' debianutils_5.24.tar.xz 83012 SHA256:bf79c301ad48e82ddb09d8c0770f6d44294ee9529ae5e54164072f7bf5c57016
```

Other potentially useful URLs:

- https://sources.debian.net/src/debianutils/5.24/ (for browsing the source)
- https://sources.debian.net/src/debianutils/5.24/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/debianutils/5.24/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `diffutils=1:3.12-1`

Binary Packages:

- `diffutils=1:3.12-1`

Licenses: (parsed from: `/usr/share/doc/diffutils/copyright`)

- `FSFAP`
- `FSFULLR`
- `GFDL-1.3`
- `GFDL-NIV-1.3`
- `GPL-2`
- `GPL-2+`
- `GPL-3`
- `GPL-3+`
- `GPL-3+ with autoconf exception`
- `GPL-3+ with texinfo exception`
- `LGPL-2`
- `LGPL-2.0+`
- `LGPL-2.1`
- `LGPL-2.1+`
- `LGPL-3`
- `LGPL-3.0+`
- `X11`
- `public-domain`

Source:

```console
$ apt-get source -qq --print-uris diffutils=1:3.12-1
'http://deb.debian.org/debian/pool/main/d/diffutils/diffutils_3.12-1.dsc' diffutils_3.12-1.dsc 1875 SHA256:eb99be6cc60e71249bd119dfb66ada6a8c0fdd2e1bb8b1325f4801b813ad820c
'http://deb.debian.org/debian/pool/main/d/diffutils/diffutils_3.12.orig.tar.xz' diffutils_3.12.orig.tar.xz 1938800 SHA256:7c8b7f9fc8609141fdea9cece85249d308624391ff61dedaf528fcb337727dfd
'http://deb.debian.org/debian/pool/main/d/diffutils/diffutils_3.12.orig.tar.xz.asc' diffutils_3.12.orig.tar.xz.asc 833 SHA256:ad05b321b2f23441275af68072123a5907b05ad989335a9f1f6e3781cb0846a6
'http://deb.debian.org/debian/pool/main/d/diffutils/diffutils_3.12-1.debian.tar.xz' diffutils_3.12-1.debian.tar.xz 14752 SHA256:ffacb3eb9ad1a8cc90768e13e1d09da1b71cfab3cb99b1e0bd1f0ba26f89dd46
```

Other potentially useful URLs:

- https://sources.debian.net/src/diffutils/1:3.12-1/ (for browsing the source)
- https://sources.debian.net/src/diffutils/1:3.12-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/diffutils/1:3.12-1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `dpkg=1.23.12`

Binary Packages:

- `dpkg=1.23.12`
- `dpkg-dev=1.23.12`
- `libdpkg-perl=1.23.12`

Licenses: (parsed from: `/usr/share/doc/dpkg/copyright`, `/usr/share/doc/dpkg-dev/copyright`, `/usr/share/doc/libdpkg-perl/copyright`)

- `GPL-2`
- `GPL-2+`
- `public-domain-s-s-d`

Source:

```console
$ apt-get source -qq --print-uris dpkg=1.23.12
'http://deb.debian.org/debian/pool/main/d/dpkg/dpkg_1.23.12.dsc' dpkg_1.23.12.dsc 3510 SHA256:3b864baca694e1a4f0358ebc1e6923153579f4e6fd4e321ee1e6c9b7bfe1a14f
'http://deb.debian.org/debian/pool/main/d/dpkg/dpkg_1.23.12.tar.xz' dpkg_1.23.12.tar.xz 5889132 SHA256:829e7a454f61232b33372c1564b803ab16cfc98e08bd2ec1e2b94bdb1fb97502
```

Other potentially useful URLs:

- https://sources.debian.net/src/dpkg/1.23.12/ (for browsing the source)
- https://sources.debian.net/src/dpkg/1.23.12/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/dpkg/1.23.12/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `e2fsprogs=1.47.4-1`

Binary Packages:

- `libcom-err2:amd64=1.47.4-1+b3`

Licenses: (parsed from: `/usr/share/doc/libcom-err2/copyright`)

- `0BSD`
- `Apache-2`
- `Apache-2.0`
- `BSD-3-Clause`
- `BSD-3-Clause-Variant`
- `BSD-4-Clause-CMU`
- `Expat`
- `GPL`
- `GPL-2`
- `GPL-2+`
- `GPL-2+ with Texinfo exception`
- `ISC`
- `Kazlib`
- `LGPL-2`
- `Latex2e`
- `MIT-US-export`

Source:

```console
$ apt-get source -qq --print-uris e2fsprogs=1.47.4-1
'http://deb.debian.org/debian/pool/main/e/e2fsprogs/e2fsprogs_1.47.4-1.dsc' e2fsprogs_1.47.4-1.dsc 3138 SHA256:3101f69bfafa37124a9e2238107324e899ac7c88760b542fe416962ae4569c0c
'http://deb.debian.org/debian/pool/main/e/e2fsprogs/e2fsprogs_1.47.4.orig.tar.gz' e2fsprogs_1.47.4.orig.tar.gz 10106395 SHA256:2cec05f39c20ee621f14926195664e66e6017190ac8e4bbdb16d86082e43c5da
'http://deb.debian.org/debian/pool/main/e/e2fsprogs/e2fsprogs_1.47.4.orig.tar.gz.asc' e2fsprogs_1.47.4.orig.tar.gz.asc 488 SHA256:c5a4b6cbf8e57dd83d239b23f5e847ed32bedab005d90e3334889b0662383ac7
'http://deb.debian.org/debian/pool/main/e/e2fsprogs/e2fsprogs_1.47.4-1.debian.tar.xz' e2fsprogs_1.47.4-1.debian.tar.xz 94496 SHA256:a288244fa6d7e1bbe11526417772e0c41b494e78372bbe275bd86aa8fdd6776c
```

Other potentially useful URLs:

- https://sources.debian.net/src/e2fsprogs/1.47.4-1/ (for browsing the source)
- https://sources.debian.net/src/e2fsprogs/1.47.4-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/e2fsprogs/1.47.4-1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `ed=1.22.5-1`

Binary Packages:

- `ed=1.22.5-1`

Licenses: (parsed from: `/usr/share/doc/ed/copyright`)

- `BSD-2-Clause`
- `FCONF`
- `FDOC`
- `FLOG`
- `GFDL-1.3`
- `GFDL-NIV-1.3+`
- `GPL-2`
- `GPL-2+`
- `GPL-3`
- `GPL-3+`

Source:

```console
$ apt-get source -qq --print-uris ed=1.22.5-1
'http://deb.debian.org/debian/pool/main/e/ed/ed_1.22.5-1.dsc' ed_1.22.5-1.dsc 1832 SHA256:3c896ffee7997c7d94d15cb90d180639fb56faa78f9ad9c63ee7c9d84e6528ea
'http://deb.debian.org/debian/pool/main/e/ed/ed_1.22.5.orig.tar.gz' ed_1.22.5.orig.tar.gz 96893 SHA256:3e411ca3a799cccd90b185a2ad14c90a9d5d2899620e95277c2d4838a6394722
'http://deb.debian.org/debian/pool/main/e/ed/ed_1.22.5-1.debian.tar.xz' ed_1.22.5-1.debian.tar.xz 8760 SHA256:2bea5e158b5db3d97d4e596e2689ed5d423a820ab7ec1ffe502e53fcc65efd98
```

Other potentially useful URLs:

- https://sources.debian.net/src/ed/1.22.5-1/ (for browsing the source)
- https://sources.debian.net/src/ed/1.22.5-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/ed/1.22.5-1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `expat=2.11.0-2`

Binary Packages:

- `libexpat1:amd64=2.11.0-2`

Licenses: (parsed from: `/usr/share/doc/libexpat1/copyright`)

- `MIT`

Source:

```console
$ apt-get source -qq --print-uris expat=2.11.0-2
'http://deb.debian.org/debian/pool/main/e/expat/expat_2.11.0-2.dsc' expat_2.11.0-2.dsc 1977 SHA256:cbbbdbec639a88d42326901157cfb8e63f0ddf4ecb53a29fd9b294c34fa6a8a6
'http://deb.debian.org/debian/pool/main/e/expat/expat_2.11.0.orig.tar.gz' expat_2.11.0.orig.tar.gz 8519306 SHA256:4b85df712560046e50a272887c0d558ad0c58528dd49fd40cae3630993d4e813
'http://deb.debian.org/debian/pool/main/e/expat/expat_2.11.0-2.debian.tar.xz' expat_2.11.0-2.debian.tar.xz 15176 SHA256:977704c1bc582ad0aba847aa2c78afa50bb30e3f62172de3065798996ace6f67
```

Other potentially useful URLs:

- https://sources.debian.net/src/expat/2.11.0-2/ (for browsing the source)
- https://sources.debian.net/src/expat/2.11.0-2/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/expat/2.11.0-2/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `findutils=4.11.0-3`

Binary Packages:

- `findutils=4.11.0-3`

Licenses: (parsed from: `/usr/share/doc/findutils/copyright`)

- `BSD-3-clause`
- `FSFAP`
- `FSFULLR`
- `GFDL-1.3`
- `GFDL-NIV-1.3+`
- `GPL`
- `GPL with automake exception`
- `GPL-2`
- `GPL-2+`
- `GPL-2+ with Autoconf-data exception`
- `GPL-3`
- `GPL-3+`
- `GPL-3+ with Autoconf-data exception`
- `GPL-3+ with Bison-2.2 exception`
- `ISC`
- `LGPL`
- `LGPL-2`
- `LGPL-2+`
- `LGPL-2.1`
- `LGPL-2.1+`
- `LGPL-3`
- `LGPL-3+`
- `X11`
- `public-domain`

Source:

```console
$ apt-get source -qq --print-uris findutils=4.11.0-3
'http://deb.debian.org/debian/pool/main/f/findutils/findutils_4.11.0-3.dsc' findutils_4.11.0-3.dsc 2288 SHA256:85f700f9be6c9717117212fd676ffa48f62beaf4c07df3c6f8718b72685c4476
'http://deb.debian.org/debian/pool/main/f/findutils/findutils_4.11.0.orig.tar.xz' findutils_4.11.0.orig.tar.xz 2451424 SHA256:bfd19cb06cc71f3352d567e90284d8cdac02ac89774bbeadf0b533b0c11432fd
'http://deb.debian.org/debian/pool/main/f/findutils/findutils_4.11.0.orig.tar.xz.asc' findutils_4.11.0.orig.tar.xz.asc 833 SHA256:532caaa3173e1bd500db929cd7bc1c9a8769e4607d97a754d57c274fc00f7c5c
'http://deb.debian.org/debian/pool/main/f/findutils/findutils_4.11.0-3.debian.tar.xz' findutils_4.11.0-3.debian.tar.xz 36056 SHA256:64b84d1eb2bee00b20b210a96a78253987b055b290aafa6f9d7b2e7f1e5029c5
```

Other potentially useful URLs:

- https://sources.debian.net/src/findutils/4.11.0-3/ (for browsing the source)
- https://sources.debian.net/src/findutils/4.11.0-3/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/findutils/4.11.0-3/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `fontconfig=2.17.1-5`

Binary Packages:

- `fontconfig=2.17.1-5`
- `fontconfig-config=2.17.1-5`
- `libfontconfig1:amd64=2.17.1-5`

**WARNING:** unable to detect licenses! (package likely not compliant with DEP-5)  
If source is available (seen below), check the contents of `debian/copyright` within it.


Source:

```console
$ apt-get source -qq --print-uris fontconfig=2.17.1-5
'http://deb.debian.org/debian/pool/main/f/fontconfig/fontconfig_2.17.1-5.dsc' fontconfig_2.17.1-5.dsc 2680 SHA256:a450cf5d81cacdcc9172386c0906489c22017ecfc53c918548ae7e5ebce7d799
'http://deb.debian.org/debian/pool/main/f/fontconfig/fontconfig_2.17.1.orig.tar.gz' fontconfig_2.17.1.orig.tar.gz 622045 SHA256:f07504cef87f171ee1748352e2df9b9f125352f620fa0d03a9284306ea2c40a4
'http://deb.debian.org/debian/pool/main/f/fontconfig/fontconfig_2.17.1-5.debian.tar.xz' fontconfig_2.17.1-5.debian.tar.xz 59296 SHA256:7af5d559173a130b1e296c4f27fc7131e125854aa3fc4da655a2415189c51550
```

Other potentially useful URLs:

- https://sources.debian.net/src/fontconfig/2.17.1-5/ (for browsing the source)
- https://sources.debian.net/src/fontconfig/2.17.1-5/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/fontconfig/2.17.1-5/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `foreign=0.8.92-1`

Binary Packages:

- `r-cran-foreign=0.8.92-1`

Licenses: (parsed from: `/usr/share/doc/r-cran-foreign/copyright`)

- `GPL`
- `GPL `

Source:

```console
$ apt-get source -qq --print-uris foreign=0.8.92-1
'http://deb.debian.org/debian/pool/main/f/foreign/foreign_0.8.92-1.dsc' foreign_0.8.92-1.dsc 1838 SHA256:8894e94fe8e7adeb6183543f0e07b4794c2e4f9c7f08c795ba0202842cefa95d
'http://deb.debian.org/debian/pool/main/f/foreign/foreign_0.8.92.orig.tar.gz' foreign_0.8.92.orig.tar.gz 366466 SHA256:9f5742908755a90681766a68c5cd6a914b777edff7df04eda36615fc0f103cf8
'http://deb.debian.org/debian/pool/main/f/foreign/foreign_0.8.92-1.debian.tar.xz' foreign_0.8.92-1.debian.tar.xz 4472 SHA256:d9700e0298409b2da3d6bd662724353861dc21f4f999ae9c3ea513ddce3602b4
```

Other potentially useful URLs:

- https://sources.debian.net/src/foreign/0.8.92-1/ (for browsing the source)
- https://sources.debian.net/src/foreign/0.8.92-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/foreign/0.8.92-1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `freetype=2.15.0+dfsg-1`

Binary Packages:

- `libfreetype6:amd64=2.15.0+dfsg-1`

Licenses: (parsed from: `/usr/share/doc/libfreetype6/copyright`)

- `BSD-3-Clause`
- `BSL-1.0`
- `Expat`
- `FSFAP`
- `FTL`
- `GPL-2`
- `GPL-2+`
- `GPL-3`
- `GPL-3+`
- `MIT-Modern-Variant`
- `MIT-SMC`
- `OpenGroup-MIT`
- `Public-Domain`
- `Zlib`

Source:

```console
$ apt-get source -qq --print-uris freetype=2.15.0+dfsg-1
'http://deb.debian.org/debian/pool/main/f/freetype/freetype_2.15.0%2bdfsg-1.dsc' freetype_2.15.0+dfsg-1.dsc 4011 SHA256:bfe10ef1d1c1712755c40259f0b4f63b5a6650974a0b507993f843de21e16b95
'http://deb.debian.org/debian/pool/main/f/freetype/freetype_2.15.0%2bdfsg.orig-ft2demos.tar.xz' freetype_2.15.0+dfsg.orig-ft2demos.tar.xz 347800 SHA256:9b77c9ccf3965d2c5e65383c7c7fdb411d6239c402426f32f7411fade396c268
'http://deb.debian.org/debian/pool/main/f/freetype/freetype_2.15.0%2bdfsg.orig-ft2demos.tar.xz.asc' freetype_2.15.0+dfsg.orig-ft2demos.tar.xz.asc 833 SHA256:ed72b71c9accd362b074c91223f79a614b9d91d055ff8b570dc355ac8bd5921c
'http://deb.debian.org/debian/pool/main/f/freetype/freetype_2.15.0%2bdfsg.orig-ft2docs.tar.xz' freetype_2.15.0+dfsg.orig-ft2docs.tar.xz 2173764 SHA256:151b3f0a221b39775a0b2aa8e5893a60c4ef5ed7081371c5cce27250808bdff5
'http://deb.debian.org/debian/pool/main/f/freetype/freetype_2.15.0%2bdfsg.orig-ft2docs.tar.xz.asc' freetype_2.15.0+dfsg.orig-ft2docs.tar.xz.asc 833 SHA256:6ce8650ca7fdfc7025b0a26a37351e9267cf723ed869964d60e89aa7d7427155
'http://deb.debian.org/debian/pool/main/f/freetype/freetype_2.15.0%2bdfsg.orig.tar.xz' freetype_2.15.0+dfsg.orig.tar.xz 2279104 SHA256:b4c815e73fc805b805a8def81252486c9d785aa2248bba26f967000e64d14573
'http://deb.debian.org/debian/pool/main/f/freetype/freetype_2.15.0%2bdfsg-1.debian.tar.xz' freetype_2.15.0+dfsg-1.debian.tar.xz 44312 SHA256:3edf1fcd3df2cf2a3aead5a294052e98d82915d915da6c79afec37ae7280e9cb
```

Other potentially useful URLs:

- https://sources.debian.net/src/freetype/2.15.0+dfsg-1/ (for browsing the source)
- https://sources.debian.net/src/freetype/2.15.0+dfsg-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/freetype/2.15.0+dfsg-1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `fribidi=1.0.16-5`

Binary Packages:

- `libfribidi0:amd64=1.0.16-5+b1`

Licenses: (parsed from: `/usr/share/doc/libfribidi0/copyright`)

- `LGPL-2.1`
- `LGPL-2.1+`

Source:

```console
$ apt-get source -qq --print-uris fribidi=1.0.16-5
'http://deb.debian.org/debian/pool/main/f/fribidi/fribidi_1.0.16-5.dsc' fribidi_1.0.16-5.dsc 2014 SHA256:bc60303e25c24c017928a8e19766a0d10c7196ddeb419a646b0781d746cba918
'http://deb.debian.org/debian/pool/main/f/fribidi/fribidi_1.0.16.orig.tar.xz' fribidi_1.0.16.orig.tar.xz 1098260 SHA256:1b1cde5b235d40479e91be2f0e88a309e3214c8ab470ec8a2744d82a5a9ea05c
'http://deb.debian.org/debian/pool/main/f/fribidi/fribidi_1.0.16-5.debian.tar.xz' fribidi_1.0.16-5.debian.tar.xz 9052 SHA256:72209d3e970d4d10d2a2c691c9177d3bfeee59d75a45bacd6ec2f004513b0283
```

Other potentially useful URLs:

- https://sources.debian.net/src/fribidi/1.0.16-5/ (for browsing the source)
- https://sources.debian.net/src/fribidi/1.0.16-5/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/fribidi/1.0.16-5/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `gcc-16=16.2.0-9`

Binary Packages:

- `cpp-16=16.2.0-9`
- `cpp-16-x86-64-linux-gnu=16.2.0-9`
- `g++-16=16.2.0-9`
- `g++-16-x86-64-linux-gnu=16.2.0-9`
- `gcc-16=16.2.0-9`
- `gcc-16-base:amd64=16.2.0-9`
- `gcc-16-x86-64-linux-gnu=16.2.0-9`
- `gfortran-16=16.2.0-9`
- `gfortran-16-x86-64-linux-gnu=16.2.0-9`
- `libgcc-16-dev:amd64=16.2.0-9`
- `libgfortran-16-dev:amd64=16.2.0-9`
- `libstdc++-16-dev:amd64=16.2.0-9`

Licenses: (parsed from: `/usr/share/doc/cpp-16/copyright`, `/usr/share/doc/cpp-16-x86-64-linux-gnu/copyright`, `/usr/share/doc/g++-16/copyright`, `/usr/share/doc/g++-16-x86-64-linux-gnu/copyright`, `/usr/share/doc/gcc-16/copyright`, `/usr/share/doc/gcc-16-base/copyright`, `/usr/share/doc/gcc-16-x86-64-linux-gnu/copyright`, `/usr/share/doc/gfortran-16/copyright`, `/usr/share/doc/gfortran-16-x86-64-linux-gnu/copyright`, `/usr/share/doc/libgcc-16-dev/copyright`, `/usr/share/doc/libgfortran-16-dev/copyright`, `/usr/share/doc/libstdc++-16-dev/copyright`)

- `Apache-2.0`
- `Artistic`
- `GFDL-1.2`
- `GPL`
- `GPL-3`
- `LGPL`

Source:

```console
$ apt-get source -qq --print-uris gcc-16=16.2.0-9
'http://deb.debian.org/debian/pool/main/g/gcc-16/gcc-16_16.2.0-9.dsc' gcc-16_16.2.0-9.dsc 47283 SHA256:81dd2de5929ffb4da95da207c7b34dac5f6e624b381b55bda3a3400b6303eae1
'http://deb.debian.org/debian/pool/main/g/gcc-16/gcc-16_16.2.0.orig.tar.gz' gcc-16_16.2.0.orig.tar.gz 107365398 SHA256:1f12db4797c619339c7285ce109b35888cafad2487a388430e62f03b65e9ed64
'http://deb.debian.org/debian/pool/main/g/gcc-16/gcc-16_16.2.0-9.debian.tar.xz' gcc-16_16.2.0-9.debian.tar.xz 3955792 SHA256:5f59f89e120b6e14f1de50a42e1052c3a8c99d862e5ac7704a1e36fc03a950e9
```

Other potentially useful URLs:

- https://sources.debian.net/src/gcc-16/16.2.0-9/ (for browsing the source)
- https://sources.debian.net/src/gcc-16/16.2.0-9/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/gcc-16/16.2.0-9/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `gcc-17=17-20261212-2`

Binary Packages:

- `gcc-17-base:amd64=17-20261212-2`
- `libasan8:amd64=17-20261212-2`
- `libatomic1:amd64=17-20261212-2`
- `libcc1-0:amd64=17-20261212-2`
- `libgcc-s1:amd64=17-20261212-2`
- `libgfortran5:amd64=17-20261212-2`
- `libgomp1:amd64=17-20261212-2`
- `libhwasan0:amd64=17-20261212-2`
- `libitm1:amd64=17-20261212-2`
- `liblsan0:amd64=17-20261212-2`
- `libquadmath0:amd64=17-20261212-2`
- `libstdc++6:amd64=17-20261212-2`
- `libtsan2:amd64=17-20261212-2`
- `libubsan1:amd64=17-20261212-2`

Licenses: (parsed from: `/usr/share/doc/gcc-17-base/copyright`, `/usr/share/doc/libasan8/copyright`, `/usr/share/doc/libatomic1/copyright`, `/usr/share/doc/libcc1-0/copyright`, `/usr/share/doc/libgcc-s1/copyright`, `/usr/share/doc/libgfortran5/copyright`, `/usr/share/doc/libgomp1/copyright`, `/usr/share/doc/libhwasan0/copyright`, `/usr/share/doc/libitm1/copyright`, `/usr/share/doc/liblsan0/copyright`, `/usr/share/doc/libquadmath0/copyright`, `/usr/share/doc/libstdc++6/copyright`, `/usr/share/doc/libtsan2/copyright`, `/usr/share/doc/libubsan1/copyright`)

- `Apache-2.0`
- `Artistic`
- `GFDL-1.2`
- `GPL`
- `GPL-3`
- `LGPL`

Source:

```console
$ apt-get source -qq --print-uris gcc-17=17-20261212-2
'http://deb.debian.org/debian/pool/main/g/gcc-17/gcc-17_17-20261212-2.dsc' gcc-17_17-20261212-2.dsc 52620 SHA256:546bfcf1dfb27886c7f81fd5744f8d02a61bb1ba1f20b21ddd89c4011e0d950f
'http://deb.debian.org/debian/pool/main/g/gcc-17/gcc-17_17-20261212.orig.tar.gz' gcc-17_17-20261212.orig.tar.gz 104656582 SHA256:084e909d14b0cf64938eb0d4e93b1cc1fc5b60ec40d9b6e7863e9bc4d96f8bb8
'http://deb.debian.org/debian/pool/main/g/gcc-17/gcc-17_17-20261212-2.debian.tar.xz' gcc-17_17-20261212-2.debian.tar.xz 609628 SHA256:d0cdcbfde4f3cb7fb32f715bd32d6224a0c1b13a5bc9fb06e18b6d5a2faf109f
```

Other potentially useful URLs:

- https://sources.debian.net/src/gcc-17/17-20261212-2/ (for browsing the source)
- https://sources.debian.net/src/gcc-17/17-20261212-2/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/gcc-17/17-20261212-2/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `gcc-defaults=1.235`

Binary Packages:

- `cpp=4:16.2.0-2`
- `cpp-x86-64-linux-gnu=4:16.2.0-2`
- `g++=4:16.2.0-2`
- `g++-x86-64-linux-gnu=4:16.2.0-2`
- `gcc=4:16.2.0-2`
- `gcc-x86-64-linux-gnu=4:16.2.0-2`
- `gfortran=4:16.2.0-2`
- `gfortran-x86-64-linux-gnu=4:16.2.0-2`

Licenses: (parsed from: `/usr/share/doc/cpp/copyright`, `/usr/share/doc/cpp-x86-64-linux-gnu/copyright`, `/usr/share/doc/g++/copyright`, `/usr/share/doc/g++-x86-64-linux-gnu/copyright`, `/usr/share/doc/gcc/copyright`, `/usr/share/doc/gcc-x86-64-linux-gnu/copyright`, `/usr/share/doc/gfortran/copyright`, `/usr/share/doc/gfortran-x86-64-linux-gnu/copyright`)

- `GPL-2`

Source:

```console
$ apt-get source -qq --print-uris gcc-defaults=1.235
'http://deb.debian.org/debian/pool/main/g/gcc-defaults/gcc-defaults_1.235.dsc' gcc-defaults_1.235.dsc 37094 SHA256:831282065b23956691dd5b20fc5aadea386a2da3205bb21a91015ee2c223d83d
'http://deb.debian.org/debian/pool/main/g/gcc-defaults/gcc-defaults_1.235.tar.xz' gcc-defaults_1.235.tar.xz 55736 SHA256:863aecdcc2cf74a64b7daa0898d898061617914ec0c657e3639310bb010fdc6d
```

Other potentially useful URLs:

- https://sources.debian.net/src/gcc-defaults/1.235/ (for browsing the source)
- https://sources.debian.net/src/gcc-defaults/1.235/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/gcc-defaults/1.235/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `gdbm=1.26-1`

Binary Packages:

- `libgdbm-compat4t64:amd64=1.26-1+b2`
- `libgdbm6t64:amd64=1.26-1+b2`

Licenses: (parsed from: `/usr/share/doc/libgdbm-compat4t64/copyright`, `/usr/share/doc/libgdbm6t64/copyright`)

- `GFDL-NIV-1.3+`
- `GPL-2`
- `GPL-2+`
- `GPL-3`
- `GPL-3+`

Source:

```console
$ apt-get source -qq --print-uris gdbm=1.26-1
'http://deb.debian.org/debian/pool/main/g/gdbm/gdbm_1.26-1.dsc' gdbm_1.26-1.dsc 2234 SHA256:ba4b64d1275f986b40ca13e31ebef34e00e0c3227cfdc904fe4d84973af6a22b
'http://deb.debian.org/debian/pool/main/g/gdbm/gdbm_1.26.orig.tar.gz' gdbm_1.26.orig.tar.gz 1226591 SHA256:6a24504a14de4a744103dcb936be976df6fbe88ccff26065e54c1c47946f4a5e
'http://deb.debian.org/debian/pool/main/g/gdbm/gdbm_1.26-1.debian.tar.xz' gdbm_1.26-1.debian.tar.xz 16832 SHA256:3d358964671e794485be3b567751701061c5e46328ec303512ab26dfe246699d
```

Other potentially useful URLs:

- https://sources.debian.net/src/gdbm/1.26-1/ (for browsing the source)
- https://sources.debian.net/src/gdbm/1.26-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/gdbm/1.26-1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `glib2.0=2.90.2-1`

Binary Packages:

- `libglib2.0-0t64:amd64=2.90.2-1`

Licenses: (parsed from: `/usr/share/doc/libglib2.0-0t64/copyright`)

- `AFL-2.0`
- `Apache-2.0`
- `Apache-2.0 with LLVM exception`
- `CC-BY-SA-3.0`
- `CC0-1.0`
- `Expat`
- `FSFULLR`
- `GPL-2`
- `GPL-2+`
- `Iconv-PD`
- `Janik-permissive`
- `Kuchling-PD`
- `LGPL-2`
- `LGPL-2+`
- `LGPL-2.1`
- `LGPL-2.1+`
- `LGPL-3`
- `LGPL-3+`
- `MPL-1.1`
- `Mingw-PD`
- `Plumb-PD`
- `Unicode-DFS-2016`
- `bzip2-1.0.6`
- `cmph`
- `old-glib-tests`

Source:

```console
$ apt-get source -qq --print-uris glib2.0=2.90.2-1
'http://deb.debian.org/debian/pool/main/g/glib2.0/glib2.0_2.90.2-1.dsc' glib2.0_2.90.2-1.dsc 4923 SHA256:0389f107fc80b0662d0c9f776376bbc53f63b14847c1a60aa718ce9b6c78b792
'http://deb.debian.org/debian/pool/main/g/glib2.0/glib2.0_2.90.2.orig-unicode-data.tar.xz' glib2.0_2.90.2.orig-unicode-data.tar.xz 666552 SHA256:4b55352323696c72187f855981ed1f7d1594a53f257f7803a928749cab9f9f44
'http://deb.debian.org/debian/pool/main/g/glib2.0/glib2.0_2.90.2.orig.tar.xz' glib2.0_2.90.2.orig.tar.xz 5880164 SHA256:edf473b4f5ee70a31d2410622ee605dc4a2c8c46dbc0ec53c9abbaf3960232fd
'http://deb.debian.org/debian/pool/main/g/glib2.0/glib2.0_2.90.2-1.debian.tar.xz' glib2.0_2.90.2-1.debian.tar.xz 146328 SHA256:fd125aedc5f35e73029084900eeabd8b410c3a6348a3e978e13c7b8f5b976521
```

Other potentially useful URLs:

- https://sources.debian.net/src/glib2.0/2.90.2-1/ (for browsing the source)
- https://sources.debian.net/src/glib2.0/2.90.2-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/glib2.0/2.90.2-1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `glibc=2.44-6`

Binary Packages:

- `libc-bin=2.44-6`
- `libc-dev-bin=2.44-6`
- `libc-gconv-modules-extra:amd64=2.44-6`
- `libc-l10n=2.44-6`
- `libc6:amd64=2.44-6`
- `libc6-dev:amd64=2.44-6`
- `locales=2.44-6`

Licenses: (parsed from: `/usr/share/doc/libc-bin/copyright`, `/usr/share/doc/libc-dev-bin/copyright`, `/usr/share/doc/libc-gconv-modules-extra/copyright`, `/usr/share/doc/libc-l10n/copyright`, `/usr/share/doc/libc6/copyright`, `/usr/share/doc/libc6-dev/copyright`, `/usr/share/doc/locales/copyright`)

- `BSD-2-clause`
- `BSD-3-clause-Berkeley`
- `BSD-3-clause-Carnegie`
- `BSD-3-clause-Oracle`
- `BSD-3-clause-WIDE`
- `BSD-like-Spencer`
- `BSL-1.0`
- `CORE-MATH`
- `Carnegie`
- `DEC`
- `FSFAP`
- `GPL-2`
- `GPL-2+`
- `GPL-2+-with-link-exception`
- `GPL-3`
- `GPL-3+`
- `IBM`
- `ISC`
- `Inner-Net`
- `LGPL-2`
- `LGPL-2+`
- `LGPL-2.1`
- `LGPL-2.1+`
- `LGPL-2.1+-with-link-exception`
- `LGPL-3`
- `LGPL-3+`
- `MIT-like-Lord`
- `PCRE`
- `SunPro`
- `Unicode-DFS-2016`
- `Univ-Coimbra`
- `public-domain`

Source:

```console
$ apt-get source -qq --print-uris glibc=2.44-6
'http://deb.debian.org/debian/pool/main/g/glibc/glibc_2.44-6.dsc' glibc_2.44-6.dsc 8571 SHA256:7bedcccefcae3e8333edc5268029c738280275d3cf0bd70a02acce2045d8824e
'http://deb.debian.org/debian/pool/main/g/glibc/glibc_2.44.orig.tar.xz' glibc_2.44.orig.tar.xz 21820696 SHA256:8c2b75d3118d2bf15fe4687af9f25553588a28de3328393c89a40bba5dfc8a53
'http://deb.debian.org/debian/pool/main/g/glibc/glibc_2.44-6.debian.tar.xz' glibc_2.44-6.debian.tar.xz 468872 SHA256:eb3dfc5add1c06538312aa76f468555d3f7718cf552225828d136b7edd860d03
```

Other potentially useful URLs:

- https://sources.debian.net/src/glibc/2.44-6/ (for browsing the source)
- https://sources.debian.net/src/glibc/2.44-6/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/glibc/2.44-6/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `gmp=2:6.3.0+dfsg-5`

Binary Packages:

- `libgmp10:amd64=2:6.3.0+dfsg-5+b2`

Licenses: (parsed from: `/usr/share/doc/libgmp10/copyright`)

- `GPL-2`
- `GPL-2+`
- `GPL-3`
- `GPL-3+`
- `GPL-3+ with Bison exception`
- `LGPL-3`
- `LGPL-3+`

**WARNING:** unable to find source (`apt-get source` failed or returned no results)!  
This is *usually* due to a new package version being released and the old version being removed.

The source package *may* still be available for download from:

- http://snapshot.debian.org/package/gmp/2:6.3.0+dfsg-5/


### `dpkg` source package: `gnutls28=3.8.14-2`

Binary Packages:

- `libgnutls30t64:amd64=3.8.14-2`

Licenses: (parsed from: `/usr/share/doc/libgnutls30t64/copyright`)

- `Apache-2.0`
- `BSD-3-Clause`
- `CC0 license`
- `Expat`
- `FSFAP`
- `GFDL-1.3`
- `GPL`
- `GPL-3`
- `GPLv3+`
- `LGPL`
- `LGPL-3`
- `LGPLv2.1+`
- `LGPLv3+_or_GPLv2+`
- `MIT OR Unlicense`
- `The main library is licensed under GNU Lesser`

Source:

```console
$ apt-get source -qq --print-uris gnutls28=3.8.14-2
'http://deb.debian.org/debian/pool/main/g/gnutls28/gnutls28_3.8.14-2.dsc' gnutls28_3.8.14-2.dsc 3067 SHA256:eff35d475bfab181139641b8c37eec67a2d0c1e1d7a04667783bd339b516b6ef
'http://deb.debian.org/debian/pool/main/g/gnutls28/gnutls28_3.8.14.orig.tar.xz' gnutls28_3.8.14.orig.tar.xz 7375044 SHA256:7e2d258071f5db9620aa7ff34259331d004f7beafa3eb18560cfaf60acfbf02a
'http://deb.debian.org/debian/pool/main/g/gnutls28/gnutls28_3.8.14.orig.tar.xz.asc' gnutls28_3.8.14.orig.tar.xz.asc 833 SHA256:3db84a981fa66856128d285146d1cc674709735207567c9aaca339c554d5e9df
'http://deb.debian.org/debian/pool/main/g/gnutls28/gnutls28_3.8.14-2.debian.tar.xz' gnutls28_3.8.14-2.debian.tar.xz 174004 SHA256:2e1fc8d21f17775fb4b714079d5bd6b09abd1874b4523afbc1019a981ac23d25
```

Other potentially useful URLs:

- https://sources.debian.net/src/gnutls28/3.8.14-2/ (for browsing the source)
- https://sources.debian.net/src/gnutls28/3.8.14-2/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/gnutls28/3.8.14-2/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `graphite2=1.3.15-3`

Binary Packages:

- `libgraphite2-3:amd64=1.3.15-3`

Licenses: (parsed from: `/usr/share/doc/libgraphite2-3/copyright`)

- `Artistic`
- `GPL-1`
- `GPL-1+`
- `GPL-2`
- `GPL-2+`
- `LGPL-2.1`
- `LGPL-2.1+`
- `MPL-1.1`
- `custom-sil-open-font-license`
- `public-domain`

Source:

```console
$ apt-get source -qq --print-uris graphite2=1.3.15-3
'http://deb.debian.org/debian/pool/main/g/graphite2/graphite2_1.3.15-3.dsc' graphite2_1.3.15-3.dsc 2502 SHA256:50ace373ba13b244c273572ec05ddf773e03af44838503ab12f760adb7edc7a5
'http://deb.debian.org/debian/pool/main/g/graphite2/graphite2_1.3.15.orig.tar.gz' graphite2_1.3.15.orig.tar.gz 13698237 SHA256:ad47ac120d0fbd80dbc93669afd1074fbbf68af8d1bedf936cf1a433c170f565
'http://deb.debian.org/debian/pool/main/g/graphite2/graphite2_1.3.15-3.debian.tar.xz' graphite2_1.3.15-3.debian.tar.xz 15468 SHA256:48c0ee16bcc61a5a3c1d21ef779b9131206dde7decfa46055b9efb54695e2172
```

Other potentially useful URLs:

- https://sources.debian.net/src/graphite2/1.3.15-3/ (for browsing the source)
- https://sources.debian.net/src/graphite2/1.3.15-3/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/graphite2/1.3.15-3/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `grep=3.12-1`

Binary Packages:

- `grep=3.12-1`

Licenses: (parsed from: `/usr/share/doc/grep/copyright`)

- `BSD-3-clause`
- `FSFAP`
- `FSFUL`
- `FSFULLR`
- `FSFULLR and/or GPL and/or LGPL`
- `GFDL-1.3`
- `GFDL-1.3+`
- `GPL`
- `GPL-2`
- `GPL-2+`
- `GPL-3`
- `GPL-3+`
- `ISC`
- `LGPL`
- `LGPL-2`
- `LGPL-2+`
- `LGPL-2.1`
- `LGPL-2.1+`
- `LGPL-3`
- `LGPL-3+`
- `X11`
- `public-domain`

Source:

```console
$ apt-get source -qq --print-uris grep=3.12-1
'http://deb.debian.org/debian/pool/main/g/grep/grep_3.12-1.dsc' grep_3.12-1.dsc 1647 SHA256:ce35486482abc0591a00be0848c90a3f40ce14b62e501da637296d23bc4c29f4
'http://deb.debian.org/debian/pool/main/g/grep/grep_3.12.orig.tar.xz' grep_3.12.orig.tar.xz 1918448 SHA256:2649b27c0e90e632eadcd757be06c6e9a4f48d941de51e7c0f83ff76408a07b9
'http://deb.debian.org/debian/pool/main/g/grep/grep_3.12.orig.tar.xz.asc' grep_3.12.orig.tar.xz.asc 833 SHA256:62d4867d7cfff57a364b745866d798958a90286551fdf45d08df515fa8c79c25
'http://deb.debian.org/debian/pool/main/g/grep/grep_3.12-1.debian.tar.xz' grep_3.12-1.debian.tar.xz 24160 SHA256:5baef65e599c41285a0393c1c6845c03c9b29f14765447911a1871a50321fd42
```

Other potentially useful URLs:

- https://sources.debian.net/src/grep/3.12-1/ (for browsing the source)
- https://sources.debian.net/src/grep/3.12-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/grep/3.12-1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `gzip=1.14-1`

Binary Packages:

- `gzip=1.14-1`

Licenses: (parsed from: `/usr/share/doc/gzip/copyright`)

- `FSF-manpages`
- `GFDL-1.3`
- `GFDL-1.3+-no-invariant`
- `GPL-3`
- `GPL-3+`

Source:

```console
$ apt-get source -qq --print-uris gzip=1.14-1
'http://deb.debian.org/debian/pool/main/g/gzip/gzip_1.14-1.dsc' gzip_1.14-1.dsc 1908 SHA256:8c02e8f12a2f9f45db2fe4de1a65900f47311c2d1e49f839b00172d9c420ef03
'http://deb.debian.org/debian/pool/main/g/gzip/gzip_1.14.orig.tar.xz' gzip_1.14.orig.tar.xz 885748 SHA256:01a7b881bd220bfdf615f97b8718f80bdfd3f6add385b993dcf6efd14e8c0ac6
'http://deb.debian.org/debian/pool/main/g/gzip/gzip_1.14.orig.tar.xz.asc' gzip_1.14.orig.tar.xz.asc 833 SHA256:94634698bea42dad032a10fe66b8b38c4a2efacd36052410402c0c850faf1d1a
'http://deb.debian.org/debian/pool/main/g/gzip/gzip_1.14-1.debian.tar.xz' gzip_1.14-1.debian.tar.xz 22540 SHA256:f3e0edcb4092dbcf62ff0b7ac068fddb4ba7b644c55edf005b25415f9d9ce628
```

Other potentially useful URLs:

- https://sources.debian.net/src/gzip/1.14-1/ (for browsing the source)
- https://sources.debian.net/src/gzip/1.14-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/gzip/1.14-1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `harfbuzz=14.4.0+ds-1`

Binary Packages:

- `libharfbuzz0b:amd64=14.4.0+ds-1`

Licenses: (parsed from: `/usr/share/doc/libharfbuzz0b/copyright`)

- `Apache-2.0`
- `BSD-3-clause`
- `Bitstream-Vera`
- `CC0-1.0`
- `Expat`
- `GPL-2`
- `GPL-2+ with Font exception`
- `GPL-3`
- `GPL-3+`
- `HPND-sell-variant`
- `ISC`
- `MIT`
- `Monotype`
- `OFL-1.1`
- `SGI-OpenGL`
- `Unicode`

Source:

```console
$ apt-get source -qq --print-uris harfbuzz=14.4.0+ds-1
'http://deb.debian.org/debian/pool/main/h/harfbuzz/harfbuzz_14.4.0%2bds-1.dsc' harfbuzz_14.4.0+ds-1.dsc 3093 SHA256:8c274afb7501d45ea84f6ae57a818fe92a51ac5b53119b6956f7c9d4d1c7e417
'http://deb.debian.org/debian/pool/main/h/harfbuzz/harfbuzz_14.4.0%2bds.orig.tar.xz' harfbuzz_14.4.0+ds.orig.tar.xz 19732908 SHA256:3542659ee10c06c59e5de9209ba72d5453300a1c66b5afede2f21bc60ffc0735
'http://deb.debian.org/debian/pool/main/h/harfbuzz/harfbuzz_14.4.0%2bds-1.debian.tar.xz' harfbuzz_14.4.0+ds-1.debian.tar.xz 22628 SHA256:21328be3109a4744c3b777047b4aa0af688ee77852401e63fdfbab6395cbefc7
```

Other potentially useful URLs:

- https://sources.debian.net/src/harfbuzz/14.4.0+ds-1/ (for browsing the source)
- https://sources.debian.net/src/harfbuzz/14.4.0+ds-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/harfbuzz/14.4.0+ds-1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `hostname=3.25`

Binary Packages:

- `hostname=3.25`

Licenses: (parsed from: `/usr/share/doc/hostname/copyright`)

- `GPL-2`

Source:

```console
$ apt-get source -qq --print-uris hostname=3.25
'http://deb.debian.org/debian/pool/main/h/hostname/hostname_3.25.dsc' hostname_3.25.dsc 1519 SHA256:80aadf116c3423044be69a4cef8ba2766f412bd4d46a500aacb61f303c19c4ef
'http://deb.debian.org/debian/pool/main/h/hostname/hostname_3.25.tar.xz' hostname_3.25.tar.xz 12804 SHA256:5bb5d1be011158090157c9e7587ae5606c262a5020ecdc5caac6686b9910592e
```

Other potentially useful URLs:

- https://sources.debian.net/src/hostname/3.25/ (for browsing the source)
- https://sources.debian.net/src/hostname/3.25/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/hostname/3.25/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `icu=78.3-2`

Binary Packages:

- `icu-devtools=78.3-2`
- `libicu-dev:amd64=78.3-2`
- `libicu78:amd64=78.3-2`

Licenses: (parsed from: `/usr/share/doc/icu-devtools/copyright`, `/usr/share/doc/libicu-dev/copyright`, `/usr/share/doc/libicu78/copyright`)

- `GPL-3`
- `MIT`

Source:

```console
$ apt-get source -qq --print-uris icu=78.3-2
'http://deb.debian.org/debian/pool/main/i/icu/icu_78.3-2.dsc' icu_78.3-2.dsc 2236 SHA256:5f6008601b0b82bca0375c90b92e26806875a7851acae4896baba52918ee75e1
'http://deb.debian.org/debian/pool/main/i/icu/icu_78.3.orig.tar.gz' icu_78.3.orig.tar.gz 27977255 SHA256:3a2e7a47604ba702f345878308e6fefeca612ee895cf4a5f222e7955fabfe0c0
'http://deb.debian.org/debian/pool/main/i/icu/icu_78.3.orig.tar.gz.asc' icu_78.3.orig.tar.gz.asc 228 SHA256:a0ae1632af13549a5e8b934eaa4ffc972f32b4a58d0c5d15ba43d8c161551ebc
'http://deb.debian.org/debian/pool/main/i/icu/icu_78.3-2.debian.tar.xz' icu_78.3-2.debian.tar.xz 64904 SHA256:877a79360e0735d85042d87d4355cd4702428054fb197b7525b803af9b156016
```

Other potentially useful URLs:

- https://sources.debian.net/src/icu/78.3-2/ (for browsing the source)
- https://sources.debian.net/src/icu/78.3-2/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/icu/78.3-2/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `init-system-helpers=1.69+nmu3`

Binary Packages:

- `init-system-helpers=1.69+nmu3`

Licenses: (parsed from: `/usr/share/doc/init-system-helpers/copyright`)

- `BSD-3-clause`
- `GPL-2`
- `GPL-2+`

Source:

```console
$ apt-get source -qq --print-uris init-system-helpers=1.69+nmu3
'http://deb.debian.org/debian/pool/main/i/init-system-helpers/init-system-helpers_1.69%2bnmu3.dsc' init-system-helpers_1.69+nmu3.dsc 2384 SHA256:a7cfb9e60fa1967b9317f5fe594c57fbd87ed17274822648c95ab97084c5c519
'http://deb.debian.org/debian/pool/main/i/init-system-helpers/init-system-helpers_1.69%2bnmu3.tar.xz' init-system-helpers_1.69+nmu3.tar.xz 45820 SHA256:2f2e77959651aac19902681d67e2c740056de5df1193f776fe80a0ad78af42d3
```

Other potentially useful URLs:

- https://sources.debian.net/src/init-system-helpers/1.69+nmu3/ (for browsing the source)
- https://sources.debian.net/src/init-system-helpers/1.69+nmu3/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/init-system-helpers/1.69+nmu3/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `isl=0.28-1`

Binary Packages:

- `libisl23:amd64=0.28-1`

Licenses: (parsed from: `/usr/share/doc/libisl23/copyright`)

- `BSD-2-clause`
- `LGPL-2`
- `LGPL-2.1+`
- `MIT`

Source:

```console
$ apt-get source -qq --print-uris isl=0.28-1
'http://deb.debian.org/debian/pool/main/i/isl/isl_0.28-1.dsc' isl_0.28-1.dsc 1950 SHA256:2ab3a5daa2b983b96a034c8e335e070cbab289a0c3a35d8db900e9ad2ba4cd0d
'http://deb.debian.org/debian/pool/main/i/isl/isl_0.28.orig.tar.gz' isl_0.28.orig.tar.gz 2995959 SHA256:318549dd36989046da2b0feaea7fe5575c4448c28c0b97d3117403a88988e756
'http://deb.debian.org/debian/pool/main/i/isl/isl_0.28-1.debian.tar.xz' isl_0.28-1.debian.tar.xz 24880 SHA256:79182c7702d0c0716b2086fdd68421e860dc310b639ebc476b0a0fd68ae5e2ab
```

Other potentially useful URLs:

- https://sources.debian.net/src/isl/0.28-1/ (for browsing the source)
- https://sources.debian.net/src/isl/0.28-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/isl/0.28-1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `jansson=2.15.1-1`

Binary Packages:

- `libjansson4:amd64=2.15.1-1`

Licenses: (parsed from: `/usr/share/doc/libjansson4/copyright`)

- `Apache-2.0`
- `Expat`
- `ISC-like-dmgfp`
- `public-domain`

Source:

```console
$ apt-get source -qq --print-uris jansson=2.15.1-1
'http://deb.debian.org/debian/pool/main/j/jansson/jansson_2.15.1-1.dsc' jansson_2.15.1-1.dsc 2070 SHA256:5feb893a85efbdebaf96e8a4376510bafcc08b46e9bb7101dbc6e18fdcd839d6
'http://deb.debian.org/debian/pool/main/j/jansson/jansson_2.15.1.orig.tar.gz' jansson_2.15.1.orig.tar.gz 197522 SHA256:12ee844d80157043c099e6ec41e2f5f40516b2043ab8d2b3eca6594920714f49
'http://deb.debian.org/debian/pool/main/j/jansson/jansson_2.15.1-1.debian.tar.xz' jansson_2.15.1-1.debian.tar.xz 6712 SHA256:9d54b9950a7534ea37afc261cff2e807e89e91648653cf90f851d09b5a8808c0
```

Other potentially useful URLs:

- https://sources.debian.net/src/jansson/2.15.1-1/ (for browsing the source)
- https://sources.debian.net/src/jansson/2.15.1-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/jansson/2.15.1-1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `jbigkit=2.1-6.1`

Binary Packages:

- `libjbig0:amd64=2.1-6.1+b3`

Licenses: (parsed from: `/usr/share/doc/libjbig0/copyright`)

- `GPL-2`
- `GPL-2+`

Source:

```console
$ apt-get source -qq --print-uris jbigkit=2.1-6.1
'http://deb.debian.org/debian/pool/main/j/jbigkit/jbigkit_2.1-6.1.dsc' jbigkit_2.1-6.1.dsc 2089 SHA256:8dea586c47cb4b2436f77fd33ef4a702b9da936d74de8332a72a8ddbe8124e09
'http://deb.debian.org/debian/pool/main/j/jbigkit/jbigkit_2.1.orig.tar.gz' jbigkit_2.1.orig.tar.gz 438710 SHA256:de7106b6bfaf495d6865c7dd7ac6ca1381bd12e0d81405ea81e7f2167263d932
'http://deb.debian.org/debian/pool/main/j/jbigkit/jbigkit_2.1-6.1.debian.tar.xz' jbigkit_2.1-6.1.debian.tar.xz 9244 SHA256:c9ba99e84d18b1affdc97b26b625721ed06b41a92996d9b426b62c0dbe3868cd
```

Other potentially useful URLs:

- https://sources.debian.net/src/jbigkit/2.1-6.1/ (for browsing the source)
- https://sources.debian.net/src/jbigkit/2.1-6.1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/jbigkit/2.1-6.1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `kernsmooth=2.23-27-1`

Binary Packages:

- `r-cran-kernsmooth=2.23-27-1`

**WARNING:** unable to detect licenses! (package likely not compliant with DEP-5)  
If source is available (seen below), check the contents of `debian/copyright` within it.


Source:

```console
$ apt-get source -qq --print-uris kernsmooth=2.23-27-1
'http://deb.debian.org/debian/pool/main/k/kernsmooth/kernsmooth_2.23-27-1.dsc' kernsmooth_2.23-27-1.dsc 1891 SHA256:f97978177d7e7b3badef949fec39cdf7767f80da41e85d5713fbf48d5f4f7b92
'http://deb.debian.org/debian/pool/main/k/kernsmooth/kernsmooth_2.23-27.orig.tar.gz' kernsmooth_2.23-27.orig.tar.gz 27615 SHA256:d501066a63959bee97d1ce7c556cb90862b3261fa6fc1c3cf8e5b2cdea2cc70d
'http://deb.debian.org/debian/pool/main/k/kernsmooth/kernsmooth_2.23-27-1.debian.tar.xz' kernsmooth_2.23-27-1.debian.tar.xz 3528 SHA256:87ad57c8a8967a4316ce9a1f720cc390207dd4e608a6130b5a688877b5f691ed
```

Other potentially useful URLs:

- https://sources.debian.net/src/kernsmooth/2.23-27-1/ (for browsing the source)
- https://sources.debian.net/src/kernsmooth/2.23-27-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/kernsmooth/2.23-27-1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `keyutils=1.6.3-6`

Binary Packages:

- `libkeyutils1:amd64=1.6.3-6+b2`

Licenses: (parsed from: `/usr/share/doc/libkeyutils1/copyright`)

- `GPL-2`
- `GPL-2+`
- `LGPL-2`
- `LGPL-2+`

Source:

```console
$ apt-get source -qq --print-uris keyutils=1.6.3-6
'http://deb.debian.org/debian/pool/main/k/keyutils/keyutils_1.6.3-6.dsc' keyutils_1.6.3-6.dsc 2100 SHA256:e63869474c390d5d5bdee8492f7b2f4d6034ff10d8190da18593620c0f35fbf8
'http://deb.debian.org/debian/pool/main/k/keyutils/keyutils_1.6.3.orig.tar.gz' keyutils_1.6.3.orig.tar.gz 137022 SHA256:a61d5706136ae4c05bd48f86186bcfdbd88dd8bd5107e3e195c924cfc1b39bb4
'http://deb.debian.org/debian/pool/main/k/keyutils/keyutils_1.6.3-6.debian.tar.xz' keyutils_1.6.3-6.debian.tar.xz 16588 SHA256:6fc3c1217b8e92df9dff73e4919c45dff4ada5fd414ab57329af487f4476466a
```

Other potentially useful URLs:

- https://sources.debian.net/src/keyutils/1.6.3-6/ (for browsing the source)
- https://sources.debian.net/src/keyutils/1.6.3-6/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/keyutils/1.6.3-6/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `krb5=1.22.3-1`

Binary Packages:

- `libgssapi-krb5-2:amd64=1.22.3-1`
- `libk5crypto3:amd64=1.22.3-1`
- `libkrb5-3:amd64=1.22.3-1`
- `libkrb5support0:amd64=1.22.3-1`

Licenses: (parsed from: `/usr/share/doc/libgssapi-krb5-2/copyright`, `/usr/share/doc/libk5crypto3/copyright`, `/usr/share/doc/libkrb5-3/copyright`, `/usr/share/doc/libkrb5support0/copyright`)

- `GPL-2`

Source:

```console
$ apt-get source -qq --print-uris krb5=1.22.3-1
'http://deb.debian.org/debian/pool/main/k/krb5/krb5_1.22.3-1.dsc' krb5_1.22.3-1.dsc 3408 SHA256:1991e7daa0dba4dbc556f02973efe06e0ed213e7b130e7942a440abf606e60a3
'http://deb.debian.org/debian/pool/main/k/krb5/krb5_1.22.3.orig.tar.gz' krb5_1.22.3.orig.tar.gz 8758584 SHA256:fe90af8441ad9fa9b064b8e53077cefb782a96f8a68276b031dc54af1789ff0b
'http://deb.debian.org/debian/pool/main/k/krb5/krb5_1.22.3.orig.tar.gz.asc' krb5_1.22.3.orig.tar.gz.asc 833 SHA256:818d8e52d8602c6fb2a53b4d456fdb7caf217aab89f917a3a3d014610fcba193
'http://deb.debian.org/debian/pool/main/k/krb5/krb5_1.22.3-1.debian.tar.xz' krb5_1.22.3-1.debian.tar.xz 106740 SHA256:526d514379371d68e04788aa801e31cbecfeaf634366ed67072453dddbb94d24
```

Other potentially useful URLs:

- https://sources.debian.net/src/krb5/1.22.3-1/ (for browsing the source)
- https://sources.debian.net/src/krb5/1.22.3-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/krb5/1.22.3-1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `lapack=3.12.1-10`

Binary Packages:

- `libblas-dev:amd64=3.12.1-10`
- `libblas3:amd64=3.12.1-10`
- `liblapack-dev:amd64=3.12.1-10`
- `liblapack3:amd64=3.12.1-10`

Licenses: (parsed from: `/usr/share/doc/libblas-dev/copyright`, `/usr/share/doc/libblas3/copyright`, `/usr/share/doc/liblapack-dev/copyright`, `/usr/share/doc/liblapack3/copyright`)

- `BSD-3-clause`
- `BSD-3-clause-intel`

Source:

```console
$ apt-get source -qq --print-uris lapack=3.12.1-10
'http://deb.debian.org/debian/pool/main/l/lapack/lapack_3.12.1-10.dsc' lapack_3.12.1-10.dsc 3363 SHA256:cf098b8649734e229ff8c7824c3fce8a7b21be6fe7c26a9208c861643b6d4559
'http://deb.debian.org/debian/pool/main/l/lapack/lapack_3.12.1.orig.tar.gz' lapack_3.12.1.orig.tar.gz 8067087 SHA256:2ca6407a001a474d4d4d35f3a61550156050c48016d949f0da0529c0aa052422
'http://deb.debian.org/debian/pool/main/l/lapack/lapack_3.12.1-10.debian.tar.xz' lapack_3.12.1-10.debian.tar.xz 31376 SHA256:9402c79506a661d5a3c2c68d8848658605b6a54dcba34ad86dfd0c21da1329b8
```

Other potentially useful URLs:

- https://sources.debian.net/src/lapack/3.12.1-10/ (for browsing the source)
- https://sources.debian.net/src/lapack/3.12.1-10/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/lapack/3.12.1-10/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `lattice=0.23-1-1`

Binary Packages:

- `r-cran-lattice=0.23-1-1`

Licenses: (parsed from: `/usr/share/doc/r-cran-lattice/copyright`)

- `GPL`

Source:

```console
$ apt-get source -qq --print-uris lattice=0.23-1-1
'http://deb.debian.org/debian/pool/main/l/lattice/lattice_0.23-1-1.dsc' lattice_0.23-1-1.dsc 1838 SHA256:900a3dcbf0eb914fb158f0d90016ed39b9e024d875cb383740a21c1a02ba6f39
'http://deb.debian.org/debian/pool/main/l/lattice/lattice_0.23-1.orig.tar.gz' lattice_0.23-1.orig.tar.gz 682686 SHA256:34e9b2fc023582c4246959b543c331233c62118efd922bcc1ba72b4888adc590
'http://deb.debian.org/debian/pool/main/l/lattice/lattice_0.23-1-1.debian.tar.xz' lattice_0.23-1-1.debian.tar.xz 5440 SHA256:6bf768207e32978e7ce32b80519451445e5d2bc5a0d0afb16eeacd5924d35f97
```

Other potentially useful URLs:

- https://sources.debian.net/src/lattice/0.23-1-1/ (for browsing the source)
- https://sources.debian.net/src/lattice/0.23-1-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/lattice/0.23-1-1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `lerc=4.3.1+ds-1`

Binary Packages:

- `liblerc4:amd64=4.3.1+ds-1`

Licenses: (parsed from: `/usr/share/doc/liblerc4/copyright`)

- `Apache-2.0`

Source:

```console
$ apt-get source -qq --print-uris lerc=4.3.1+ds-1
'http://deb.debian.org/debian/pool/main/l/lerc/lerc_4.3.1%2bds-1.dsc' lerc_4.3.1+ds-1.dsc 2718 SHA256:7ea4580517cef40005397131f8522449762511ba44ceb6a65271f00e8a99b100
'http://deb.debian.org/debian/pool/main/l/lerc/lerc_4.3.1%2bds.orig.tar.xz' lerc_4.3.1+ds.orig.tar.xz 352516 SHA256:5a624f9ae15bd5c2b4f4ac41b73f0833659c8fe28e5242e75d815dd31d0193a5
'http://deb.debian.org/debian/pool/main/l/lerc/lerc_4.3.1%2bds-1.debian.tar.xz' lerc_4.3.1+ds-1.debian.tar.xz 7492 SHA256:7a85f4d637b4427b394b05b784e7eebc6f840aa97cdf2936a91920b48da63afd
```

Other potentially useful URLs:

- https://sources.debian.net/src/lerc/4.3.1+ds-1/ (for browsing the source)
- https://sources.debian.net/src/lerc/4.3.1+ds-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/lerc/4.3.1+ds-1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `less=710+really668-1`

Binary Packages:

- `less=710+really668-1`

Licenses: (parsed from: `/usr/share/doc/less/copyright`)

- `GPL-3`
- `GPL-3+`
- `Less`
- `Less,`
- `Spencer-86`
- `X11`
- `public-domain`

Source:

```console
$ apt-get source -qq --print-uris less=710+really668-1
'http://deb.debian.org/debian/pool/main/l/less/less_710%2breally668-1.dsc' less_710+really668-1.dsc 1989 SHA256:a67ca32b641d5afe1e7ae65e02ceba3c27ce9c7e64de6a37e5c164519544a973
'http://deb.debian.org/debian/pool/main/l/less/less_710%2breally668.orig.tar.gz' less_710+really668.orig.tar.gz 649770 SHA256:2819f55564d86d542abbecafd82ff61e819a3eec967faa36cd3e68f1596a44b8
'http://deb.debian.org/debian/pool/main/l/less/less_710%2breally668.orig.tar.gz.asc' less_710+really668.orig.tar.gz.asc 195 SHA256:5b24942fb8e4352fc22ddff6ccaa61eb978d590fb3eecd26591f5cca8965ab03
'http://deb.debian.org/debian/pool/main/l/less/less_710%2breally668-1.debian.tar.xz' less_710+really668-1.debian.tar.xz 22372 SHA256:70812168c9377d3a81b998c501b1397a988b17ad235310ef8827c04f2c9544d7
```

Other potentially useful URLs:

- https://sources.debian.net/src/less/710+really668-1/ (for browsing the source)
- https://sources.debian.net/src/less/710+really668-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/less/710+really668-1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `libbsd=0.12.2-3`

Binary Packages:

- `libbsd0:amd64=0.12.2-3`

Licenses: (parsed from: `/usr/share/doc/libbsd0/copyright`)

- `BSD-2-clause`
- `BSD-2-clause-NetBSD`
- `BSD-2-clause-author`
- `BSD-2-clause-verbatim`
- `BSD-3-clause`
- `BSD-3-clause-John-Birrell`
- `BSD-3-clause-Regents`
- `BSD-3-clause-author`
- `BSD-5-clause-Peter-Wemm`
- `Beerware`
- `Expat`
- `ISC`
- `ISC-Original`
- `public-domain`

Source:

```console
$ apt-get source -qq --print-uris libbsd=0.12.2-3
'http://deb.debian.org/debian/pool/main/libb/libbsd/libbsd_0.12.2-3.dsc' libbsd_0.12.2-3.dsc 2611 SHA256:bc309d6fc4da367c7d57d7467b1bcab6ba013f6b90d07b8552f5bd37d28d6cd5
'http://deb.debian.org/debian/pool/main/libb/libbsd/libbsd_0.12.2.orig.tar.xz' libbsd_0.12.2.orig.tar.xz 446032 SHA256:b88cc9163d0c652aaf39a99991d974ddba1c3a9711db8f1b5838af2a14731014
'http://deb.debian.org/debian/pool/main/libb/libbsd/libbsd_0.12.2.orig.tar.xz.asc' libbsd_0.12.2.orig.tar.xz.asc 833 SHA256:620dc92f158ebe0a650c0e92214a8121b927276895dc9a1dcaa38f627fa0fcb0
'http://deb.debian.org/debian/pool/main/libb/libbsd/libbsd_0.12.2-3.debian.tar.xz' libbsd_0.12.2-3.debian.tar.xz 18892 SHA256:1415cfb3023977137d01c4acf80a00f6504f21be0bb2412214eeeaae63b45d92
```

Other potentially useful URLs:

- https://sources.debian.net/src/libbsd/0.12.2-3/ (for browsing the source)
- https://sources.debian.net/src/libbsd/0.12.2-3/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/libbsd/0.12.2-3/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `libcap-ng=0.9.6-1`

Binary Packages:

- `libcap-ng0:amd64=0.9.6-1+b1`

Licenses: (parsed from: `/usr/share/doc/libcap-ng0/copyright`)

- `GPL-2`
- `GPL-2+`
- `GPL-3`
- `LGPL-2.1`
- `LGPL-2.1+`

Source:

```console
$ apt-get source -qq --print-uris libcap-ng=0.9.6-1
'http://deb.debian.org/debian/pool/main/libc/libcap-ng/libcap-ng_0.9.6-1.dsc' libcap-ng_0.9.6-1.dsc 1851 SHA256:7fcc605f1909881840cd4b8520ea7640e63ac4fe3861402259f257f00942f2c7
'http://deb.debian.org/debian/pool/main/libc/libcap-ng/libcap-ng_0.9.6.orig.tar.gz' libcap-ng_0.9.6.orig.tar.gz 186293 SHA256:63bb2e9c471b9b98514a7a86115d03aeb3d065c1666ca238f5f97156d09247c3
'http://deb.debian.org/debian/pool/main/libc/libcap-ng/libcap-ng_0.9.6-1.debian.tar.xz' libcap-ng_0.9.6-1.debian.tar.xz 7364 SHA256:03f11d6362cfdfabd296aa30d5ae2670813cb09d16fea556d8b76809e2ce86b8
```

Other potentially useful URLs:

- https://sources.debian.net/src/libcap-ng/0.9.6-1/ (for browsing the source)
- https://sources.debian.net/src/libcap-ng/0.9.6-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/libcap-ng/0.9.6-1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `libcap2=1:2.78-1`

Binary Packages:

- `libcap2:amd64=1:2.78-1+b2`

Licenses: (parsed from: `/usr/share/doc/libcap2/copyright`)

- `BSD-3-clause`
- `GPL-2`
- `GPL-2+`

Source:

```console
$ apt-get source -qq --print-uris libcap2=1:2.78-1
'http://deb.debian.org/debian/pool/main/libc/libcap2/libcap2_2.78-1.dsc' libcap2_2.78-1.dsc 2680 SHA256:6af4ea65ae633a77517d34052142a8aeafa4bbb81e82b1f1aea0868528890653
'http://deb.debian.org/debian/pool/main/libc/libcap2/libcap2_2.78.orig.tar.xz' libcap2_2.78.orig.tar.xz 201040 SHA256:0d621e562fd932ccf67b9660fb018e468a683d7b827541df27813228c996bb11
'http://deb.debian.org/debian/pool/main/libc/libcap2/libcap2_2.78.orig.tar.xz.asc' libcap2_2.78.orig.tar.xz.asc 833 SHA256:6d072d8a37ffa36856bc1cce70f3d21189c65b753cf8575f96d38c195fcd85ca
'http://deb.debian.org/debian/pool/main/libc/libcap2/libcap2_2.78-1.debian.tar.xz' libcap2_2.78-1.debian.tar.xz 20996 SHA256:598b0acae1d5caf1b12b2645f1ea886f405ad86127cda9cc2732eee5463e2a53
```

Other potentially useful URLs:

- https://sources.debian.net/src/libcap2/1:2.78-1/ (for browsing the source)
- https://sources.debian.net/src/libcap2/1:2.78-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/libcap2/1:2.78-1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `libdatrie=0.2.14-2`

Binary Packages:

- `libdatrie1:amd64=0.2.14-2`

Licenses: (parsed from: `/usr/share/doc/libdatrie1/copyright`)

- `GPL-2`
- `GPL-2+`
- `LGPL-2.1`
- `LGPL-2.1+`

Source:

```console
$ apt-get source -qq --print-uris libdatrie=0.2.14-2
'http://deb.debian.org/debian/pool/main/libd/libdatrie/libdatrie_0.2.14-2.dsc' libdatrie_0.2.14-2.dsc 2218 SHA256:de9e104f3e5c956159d92bfda0794316bd614d9e3e0ebdbd1e694b7dbb5a740a
'http://deb.debian.org/debian/pool/main/libd/libdatrie/libdatrie_0.2.14.orig.tar.xz' libdatrie_0.2.14.orig.tar.xz 325696 SHA256:f04095010518635b51c2313efa4f290b7db828d6273e39b2b8858f859dfe81d5
'http://deb.debian.org/debian/pool/main/libd/libdatrie/libdatrie_0.2.14-2.debian.tar.xz' libdatrie_0.2.14-2.debian.tar.xz 9884 SHA256:ba430b3c72d4f12299148d910159c4cc1b14c264b569c3654de15a5d69e917ef
```

Other potentially useful URLs:

- https://sources.debian.net/src/libdatrie/0.2.14-2/ (for browsing the source)
- https://sources.debian.net/src/libdatrie/0.2.14-2/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/libdatrie/0.2.14-2/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `libdeflate=1.25-1.1`

Binary Packages:

- `libdeflate-dev:amd64=1.25-1.1`
- `libdeflate0:amd64=1.25-1.1`

Licenses: (parsed from: `/usr/share/doc/libdeflate-dev/copyright`, `/usr/share/doc/libdeflate0/copyright`)

- `Expat`

Source:

```console
$ apt-get source -qq --print-uris libdeflate=1.25-1.1
'http://deb.debian.org/debian/pool/main/libd/libdeflate/libdeflate_1.25-1.1.dsc' libdeflate_1.25-1.1.dsc 1636 SHA256:261b71fd4ce895ee3d6eaa511f194f76bf5b5ca40fe318699d506a7d04da60b4
'http://deb.debian.org/debian/pool/main/libd/libdeflate/libdeflate_1.25.orig.tar.xz' libdeflate_1.25.orig.tar.xz 153076 SHA256:aff01dcf6ccfd2b4615bcfcf02ef34f52a7965018c0202110fb005eb6007fc33
'http://deb.debian.org/debian/pool/main/libd/libdeflate/libdeflate_1.25-1.1.debian.tar.xz' libdeflate_1.25-1.1.debian.tar.xz 6280 SHA256:8e347a3506fda49a0f93ffdebf498f9019d86f1266a4ab9c08660197a31acf5c
```

Other potentially useful URLs:

- https://sources.debian.net/src/libdeflate/1.25-1.1/ (for browsing the source)
- https://sources.debian.net/src/libdeflate/1.25-1.1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/libdeflate/1.25-1.1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `libffi=3.8.3-2`

Binary Packages:

- `libffi8:amd64=3.8.3-2`

Licenses: (parsed from: `/usr/share/doc/libffi8/copyright`)

- `Expat`
- `GPL`
- `GPL-2+`
- `GPL-3+`
- `LGPL-2.1+`
- `MPL-1.1`
- `public-domain`

Source:

```console
$ apt-get source -qq --print-uris libffi=3.8.3-2
'http://deb.debian.org/debian/pool/main/libf/libffi/libffi_3.8.3-2.dsc' libffi_3.8.3-2.dsc 2093 SHA256:124ae1b44d1e5d574111c10316830b66faf6b622a1391dc7dbe5c52d7a9564da
'http://deb.debian.org/debian/pool/main/libf/libffi/libffi_3.8.3.orig.tar.gz' libffi_3.8.3.orig.tar.gz 752853 SHA256:06eacd3a1ff757683b29985b2515e313a6aff09946f8ed56e07da77a2153943f
'http://deb.debian.org/debian/pool/main/libf/libffi/libffi_3.8.3-2.debian.tar.xz' libffi_3.8.3-2.debian.tar.xz 10868 SHA256:9127034948e78efc105d7134bea39061a5cd15001c2fefa372e83caf8556aead
```

Other potentially useful URLs:

- https://sources.debian.net/src/libffi/3.8.3-2/ (for browsing the source)
- https://sources.debian.net/src/libffi/3.8.3-2/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/libffi/3.8.3-2/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `libice=2:1.1.1-1`

Binary Packages:

- `libice6:amd64=2:1.1.1-1+b2`

**WARNING:** unable to detect licenses! (package likely not compliant with DEP-5)  
If source is available (seen below), check the contents of `debian/copyright` within it.


Source:

```console
$ apt-get source -qq --print-uris libice=2:1.1.1-1
'http://deb.debian.org/debian/pool/main/libi/libice/libice_1.1.1-1.dsc' libice_1.1.1-1.dsc 2021 SHA256:88722aa66d7f1807d1b0d3ae5bc62f8f06424dc5e970b1c73a0ea2fdf171f0b8
'http://deb.debian.org/debian/pool/main/libi/libice/libice_1.1.1.orig.tar.gz' libice_1.1.1.orig.tar.gz 489944 SHA256:04fbd34a11ba08b9df2e3cdb2055c2e3c1c51b3257f683d7fcf42dabcf8e1210
'http://deb.debian.org/debian/pool/main/libi/libice/libice_1.1.1-1.diff.gz' libice_1.1.1-1.diff.gz 7355 SHA256:8ce8ffaf775b0868e0633053fcd0755850938ddda9d977232e536a206c063d18
```

Other potentially useful URLs:

- https://sources.debian.net/src/libice/2:1.1.1-1/ (for browsing the source)
- https://sources.debian.net/src/libice/2:1.1.1-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/libice/2:1.1.1-1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `libidn2=2.3.8-5`

Binary Packages:

- `libidn2-0:amd64=2.3.8-5`

Licenses: (parsed from: `/usr/share/doc/libidn2-0/copyright`)

- `Expat`
- `FSFAP`
- `GPL-2`
- `GPL-2+`
- `GPL-3`
- `GPL-3+`
- `LGPL-2.1`
- `LGPL-2.1+`
- `LGPL-3`
- `LGPL-3+`
- `Unicode`

Source:

```console
$ apt-get source -qq --print-uris libidn2=2.3.8-5
'http://deb.debian.org/debian/pool/main/libi/libidn2/libidn2_2.3.8-5.dsc' libidn2_2.3.8-5.dsc 2814 SHA256:de4afc07cba8d236401fe67856f5b38c6a809a57e48bc122c1fefe7b8870c289
'http://deb.debian.org/debian/pool/main/libi/libidn2/libidn2_2.3.8.orig.tar.gz' libidn2_2.3.8.orig.tar.gz 718637 SHA256:bbad1678d35d28e2c62e6a2577083829461402d9e47b908791c55314a5cb5e04
'http://deb.debian.org/debian/pool/main/libi/libidn2/libidn2_2.3.8.orig.tar.gz.asc' libidn2_2.3.8.orig.tar.gz.asc 1223 SHA256:8995cab7db361d9d6989eab26d9b521c74236960a5d78250121c8d369b013bd8
'http://deb.debian.org/debian/pool/main/libi/libidn2/libidn2_2.3.8-5.debian.tar.xz' libidn2_2.3.8-5.debian.tar.xz 18168 SHA256:747f8c75e254d27f500134e732bf084020079700af9139faf81d0e182dee8718
```

Other potentially useful URLs:

- https://sources.debian.net/src/libidn2/2.3.8-5/ (for browsing the source)
- https://sources.debian.net/src/libidn2/2.3.8-5/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/libidn2/2.3.8-5/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `libjpeg-turbo=1:3.1.3-4`

Binary Packages:

- `libjpeg-dev:amd64=1:3.1.3-4`
- `libjpeg62-turbo:amd64=1:3.1.3-4`
- `libjpeg62-turbo-dev:amd64=1:3.1.3-4`

Licenses: (parsed from: `/usr/share/doc/libjpeg-dev/copyright`, `/usr/share/doc/libjpeg62-turbo/copyright`, `/usr/share/doc/libjpeg62-turbo-dev/copyright`)

- `BSD-3-clause`
- `BSD-BY-LC-NE`
- `Beerware`
- `Expat`
- `GPL-2`
- `GPL-3`
- `NTP`
- `Zlib`
- `public-domain`

Source:

```console
$ apt-get source -qq --print-uris libjpeg-turbo=1:3.1.3-4
'http://deb.debian.org/debian/pool/main/libj/libjpeg-turbo/libjpeg-turbo_3.1.3-4.dsc' libjpeg-turbo_3.1.3-4.dsc 2508 SHA256:f1c5c6f2e2f379a51c91dc456690c278e80d15081ab619c2c89255100d0cf54d
'http://deb.debian.org/debian/pool/main/libj/libjpeg-turbo/libjpeg-turbo_3.1.3.orig.tar.gz' libjpeg-turbo_3.1.3.orig.tar.gz 2516606 SHA256:3a13a5ba767dc8264bc40b185e41368a80d5d5f945944d1dbaa4b2fb0099f4e5
'http://deb.debian.org/debian/pool/main/libj/libjpeg-turbo/libjpeg-turbo_3.1.3-4.debian.tar.xz' libjpeg-turbo_3.1.3-4.debian.tar.xz 111372 SHA256:369fc469ad91071d1c125b00d01085a54c8fdd20dd5ee2f8a58d30e547f17d9c
```

Other potentially useful URLs:

- https://sources.debian.net/src/libjpeg-turbo/1:3.1.3-4/ (for browsing the source)
- https://sources.debian.net/src/libjpeg-turbo/1:3.1.3-4/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/libjpeg-turbo/1:3.1.3-4/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `libmd=1.3.0-1`

Binary Packages:

- `libmd0:amd64=1.3.0-1`

Licenses: (parsed from: `/usr/share/doc/libmd0/copyright`)

- `BSD-2-clause`
- `BSD-2-clause-NetBSD`
- `BSD-2-clause-contributors`
- `BSD-3-clause`
- `BSD-3-clause-Aaron-D-Gifford`
- `Beerware`
- `ISC`
- `public-domain-md4`
- `public-domain-md5`
- `public-domain-sha1`

Source:

```console
$ apt-get source -qq --print-uris libmd=1.3.0-1
'http://deb.debian.org/debian/pool/main/libm/libmd/libmd_1.3.0-1.dsc' libmd_1.3.0-1.dsc 2588 SHA256:64480045652e97c3064a27d5903ae6f0c3ac741ef38c00fa3fd88ede98436032
'http://deb.debian.org/debian/pool/main/libm/libmd/libmd_1.3.0.orig.tar.xz' libmd_1.3.0.orig.tar.xz 292952 SHA256:fc0f1eb6b6766470326f2c014693809190e67dba84274a6fbae9d4912d066706
'http://deb.debian.org/debian/pool/main/libm/libmd/libmd_1.3.0.orig.tar.xz.asc' libmd_1.3.0.orig.tar.xz.asc 931 SHA256:b6b3f40991ec85500b4294cabe58b971ff5b37b6adbe153cbd382e914b664065
'http://deb.debian.org/debian/pool/main/libm/libmd/libmd_1.3.0-1.debian.tar.xz' libmd_1.3.0-1.debian.tar.xz 8820 SHA256:df7818eeadffb5b0dc754b5da00970b9bd65988d19a6c9fd8b981f7a88251bb6
```

Other potentially useful URLs:

- https://sources.debian.net/src/libmd/1.3.0-1/ (for browsing the source)
- https://sources.debian.net/src/libmd/1.3.0-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/libmd/1.3.0-1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `libpaper=2.3.0-0.3`

Binary Packages:

- `libpaper-utils=2.3.0-0.3`
- `libpaper2:amd64=2.3.0-0.3`

Licenses: (parsed from: `/usr/share/doc/libpaper-utils/copyright`, `/usr/share/doc/libpaper2/copyright`)

- `Expat`
- `GPL-2`
- `GPL-2+`
- `GPL-3`
- `GPL-3+`
- `X11`
- `public-domain`

Source:

```console
$ apt-get source -qq --print-uris libpaper=2.3.0-0.3
'http://deb.debian.org/debian/pool/main/libp/libpaper/libpaper_2.3.0-0.3.dsc' libpaper_2.3.0-0.3.dsc 1874 SHA256:e8b10463f2f92b104f77c336f13fb6331a366e7c7bfd9165dc2e897d94240103
'http://deb.debian.org/debian/pool/main/libp/libpaper/libpaper_2.3.0.orig.tar.xz' libpaper_2.3.0.orig.tar.xz 552668 SHA256:3e58510a895033828e39e034c5e340ffca3c34532582e3b33a99eb8abd739e5a
'http://deb.debian.org/debian/pool/main/libp/libpaper/libpaper_2.3.0-0.3.debian.tar.xz' libpaper_2.3.0-0.3.debian.tar.xz 26896 SHA256:7cd5a2e25869f2473866650e2560807c9cb5d401a791230120c4b60566297435
```

Other potentially useful URLs:

- https://sources.debian.net/src/libpaper/2.3.0-0.3/ (for browsing the source)
- https://sources.debian.net/src/libpaper/2.3.0-0.3/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/libpaper/2.3.0-0.3/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `libpng1.6=1.6.59-1`

Binary Packages:

- `libpng-dev:amd64=1.6.59-1`
- `libpng16-16t64:amd64=1.6.59-1`

Licenses: (parsed from: `/usr/share/doc/libpng-dev/copyright`, `/usr/share/doc/libpng16-16t64/copyright`)

- `Apache-2.0`
- `BSD-3-clause`
- `BSD-like-with-advertising-clause`
- `GPL-2`
- `GPL-2+`
- `expat`
- `libpng`
- `libpng OR Apache-2.0 OR BSD-3-clause`

Source:

```console
$ apt-get source -qq --print-uris libpng1.6=1.6.59-1
'http://deb.debian.org/debian/pool/main/libp/libpng1.6/libpng1.6_1.6.59-1.dsc' libpng1.6_1.6.59-1.dsc 2557 SHA256:695ab8dc9c70b335ea3fb3c8d7e7f18b05d6a9d73090a05b97785e03198eb201
'http://deb.debian.org/debian/pool/main/libp/libpng1.6/libpng1.6_1.6.59.orig.tar.gz' libpng1.6_1.6.59.orig.tar.gz 1600400 SHA256:2540302a1844ad2b2b501977abecfa850f265f97b78f065a712ab4074a89f5b5
'http://deb.debian.org/debian/pool/main/libp/libpng1.6/libpng1.6_1.6.59-1.debian.tar.xz' libpng1.6_1.6.59-1.debian.tar.xz 33460 SHA256:172e2195395b2b82ad918aec4ff045b8abaa2e69f0872392333915458023b662
```

Other potentially useful URLs:

- https://sources.debian.net/src/libpng1.6/1.6.59-1/ (for browsing the source)
- https://sources.debian.net/src/libpng1.6/1.6.59-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/libpng1.6/1.6.59-1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `libpsl=0.23.3-1`

Binary Packages:

- `libpsl5t64:amd64=0.23.3-1`

Licenses: (parsed from: `/usr/share/doc/libpsl5t64/copyright`)

- `Chromium`
- `MIT`
- `gnulib`

Source:

```console
$ apt-get source -qq --print-uris libpsl=0.23.3-1
'http://deb.debian.org/debian/pool/main/libp/libpsl/libpsl_0.23.3-1.dsc' libpsl_0.23.3-1.dsc 2293 SHA256:11b11a329f84c8aa687b88e9d86d36bdb9ba4b92fcfa849323402660c84ab973
'http://deb.debian.org/debian/pool/main/libp/libpsl/libpsl_0.23.3.orig.tar.xz' libpsl_0.23.3.orig.tar.xz 2238444 SHA256:935ec0ddc484406d2eac3c6dd78a8768d9a0c4942606cdb9a169216a255febf2
'http://deb.debian.org/debian/pool/main/libp/libpsl/libpsl_0.23.3-1.debian.tar.xz' libpsl_0.23.3-1.debian.tar.xz 11440 SHA256:02659ce25355d29c1559da24f05dc5a96106dad6a6863c64de0bda3f68819214
```

Other potentially useful URLs:

- https://sources.debian.net/src/libpsl/0.23.3-1/ (for browsing the source)
- https://sources.debian.net/src/libpsl/0.23.3-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/libpsl/0.23.3-1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `libseccomp=2.6.2-2`

Binary Packages:

- `libseccomp2:amd64=2.6.2-2`

Licenses: (parsed from: `/usr/share/doc/libseccomp2/copyright`)

- `LGPL-2.1`

Source:

```console
$ apt-get source -qq --print-uris libseccomp=2.6.2-2
'http://deb.debian.org/debian/pool/main/libs/libseccomp/libseccomp_2.6.2-2.dsc' libseccomp_2.6.2-2.dsc 2721 SHA256:d8e34a88ec99a662cc68a51dd7449f9261a54a5c3c1dbc81500f5ff5319c21d6
'http://deb.debian.org/debian/pool/main/libs/libseccomp/libseccomp_2.6.2.orig.tar.gz' libseccomp_2.6.2.orig.tar.gz 660276 SHA256:6b845d352c6d7887d8d134c43d86850d40f5dcee11ad1675c18197ae4d869d42
'http://deb.debian.org/debian/pool/main/libs/libseccomp/libseccomp_2.6.2.orig.tar.gz.asc' libseccomp_2.6.2.orig.tar.gz.asc 833 SHA256:178e8177ce5ac4131473d8f329098e4eb212fa4bbee0bacd50e21fedf2df3c22
'http://deb.debian.org/debian/pool/main/libs/libseccomp/libseccomp_2.6.2-2.debian.tar.xz' libseccomp_2.6.2-2.debian.tar.xz 19272 SHA256:0b9f11c5abdb19bf96fb98f3537238ad5088e44e749a8424ceeb2792615478e6
```

Other potentially useful URLs:

- https://sources.debian.net/src/libseccomp/2.6.2-2/ (for browsing the source)
- https://sources.debian.net/src/libseccomp/2.6.2-2/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/libseccomp/2.6.2-2/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `libselinux=3.11-2.1`

Binary Packages:

- `libselinux1:amd64=3.11-2.1+b1`

Licenses: (parsed from: `/usr/share/doc/libselinux1/copyright`)

- `GPL-2`
- `public-domain`

Source:

```console
$ apt-get source -qq --print-uris libselinux=3.11-2.1
'http://deb.debian.org/debian/pool/main/libs/libselinux/libselinux_3.11-2.1.dsc' libselinux_3.11-2.1.dsc 3163 SHA256:3b7b20e97e30be4dcdf62e3ec660ebf827d25566b46a7141859637d71fe6a5e4
'http://deb.debian.org/debian/pool/main/libs/libselinux/libselinux_3.11.orig.tar.gz' libselinux_3.11.orig.tar.gz 208732 SHA256:73d419c6e20e874adaa4019372cbd097eecf4d276e13f27ec5e67d35c0bd203c
'http://deb.debian.org/debian/pool/main/libs/libselinux/libselinux_3.11.orig.tar.gz.asc' libselinux_3.11.orig.tar.gz.asc 833 SHA256:bf1cd41897dff67dbb20b5448677fee250faa2cefcbe5542d91f0f1d7ee266d5
'http://deb.debian.org/debian/pool/main/libs/libselinux/libselinux_3.11-2.1.debian.tar.xz' libselinux_3.11-2.1.debian.tar.xz 53136 SHA256:6cea82b4910e8088445932473efdbe7bf981211e7d71270498858a76ccfe3032
```

Other potentially useful URLs:

- https://sources.debian.net/src/libselinux/3.11-2.1/ (for browsing the source)
- https://sources.debian.net/src/libselinux/3.11-2.1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/libselinux/3.11-2.1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `libsemanage=3.11-1`

Binary Packages:

- `libsemanage-common=3.11-1`
- `libsemanage2:amd64=3.11-1+b2`

Licenses: (parsed from: `/usr/share/doc/libsemanage-common/copyright`, `/usr/share/doc/libsemanage2/copyright`)

- `GPL-2`
- `LGPL-2.1`
- `LGPL-2.1+`

Source:

```console
$ apt-get source -qq --print-uris libsemanage=3.11-1
'http://deb.debian.org/debian/pool/main/libs/libsemanage/libsemanage_3.11-1.dsc' libsemanage_3.11-1.dsc 2731 SHA256:b47fb8c6c5bab3e6f4c01a782f4a40c04bab72931141dd431320741438ebadcd
'http://deb.debian.org/debian/pool/main/libs/libsemanage/libsemanage_3.11.orig.tar.gz' libsemanage_3.11.orig.tar.gz 185656 SHA256:e76160286bbfb0821602c6c0c3220ebcf366ad3246d3b9d0a0fbefcd35e86043
'http://deb.debian.org/debian/pool/main/libs/libsemanage/libsemanage_3.11-1.debian.tar.xz' libsemanage_3.11-1.debian.tar.xz 38380 SHA256:a2c148af297e5a901c613bed16595210ea55ed0e81316404a609bc837679f034
```

Other potentially useful URLs:

- https://sources.debian.net/src/libsemanage/3.11-1/ (for browsing the source)
- https://sources.debian.net/src/libsemanage/3.11-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/libsemanage/3.11-1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `libsepol=3.12-1`

Binary Packages:

- `libsepol2:amd64=3.12-1`

Licenses: (parsed from: `/usr/share/doc/libsepol2/copyright`)

- `GPL-2`
- `GPL-2+`
- `LGPL-2.1`
- `LGPL-2.1+`
- `Zlib`

Source:

```console
$ apt-get source -qq --print-uris libsepol=3.12-1
'http://deb.debian.org/debian/pool/main/libs/libsepol/libsepol_3.12-1.dsc' libsepol_3.12-1.dsc 2139 SHA256:4f82beed0dad2e61392a55cd2c295c88548505d1509ca452e3e243a3fb807c78
'http://deb.debian.org/debian/pool/main/libs/libsepol/libsepol_3.12.orig.tar.gz' libsepol_3.12.orig.tar.gz 543486 SHA256:f9dfe54886e4ed171568ffda2a3592312191fa6c021aa50523c626fbc9e30c77
'http://deb.debian.org/debian/pool/main/libs/libsepol/libsepol_3.12-1.debian.tar.xz' libsepol_3.12-1.debian.tar.xz 21712 SHA256:a390ae16a1895773be9b83f574b768216c6f6ae4b78fc1a03d3fec4b5e8b0bb9
```

Other potentially useful URLs:

- https://sources.debian.net/src/libsepol/3.12-1/ (for browsing the source)
- https://sources.debian.net/src/libsepol/3.12-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/libsepol/3.12-1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `libsm=2:1.2.6-1`

Binary Packages:

- `libsm6:amd64=2:1.2.6-1+b2`

**WARNING:** unable to detect licenses! (package likely not compliant with DEP-5)  
If source is available (seen below), check the contents of `debian/copyright` within it.


Source:

```console
$ apt-get source -qq --print-uris libsm=2:1.2.6-1
'http://deb.debian.org/debian/pool/main/libs/libsm/libsm_1.2.6-1.dsc' libsm_1.2.6-1.dsc 2302 SHA256:d0ab34a54b145ea728242638b878d05f84bcb71feabf075c5e9510cc608aab93
'http://deb.debian.org/debian/pool/main/libs/libsm/libsm_1.2.6.orig.tar.gz' libsm_1.2.6.orig.tar.gz 467497 SHA256:166b4b50d606cdd83f1ddc61b5b9162600034f848b3e32ccbb0e63536b7d6cdd
'http://deb.debian.org/debian/pool/main/libs/libsm/libsm_1.2.6.orig.tar.gz.asc' libsm_1.2.6.orig.tar.gz.asc 833 SHA256:b5e59abae8a79ae9901e73178dacf5af9d7c3b91704fd86de85d305fd7a17a7f
'http://deb.debian.org/debian/pool/main/libs/libsm/libsm_1.2.6-1.diff.gz' libsm_1.2.6-1.diff.gz 13291 SHA256:7cc1d915c18fa6c34cc57c44ca844b62e99fba79b70c0941466d3747e15f2195
```

Other potentially useful URLs:

- https://sources.debian.net/src/libsm/2:1.2.6-1/ (for browsing the source)
- https://sources.debian.net/src/libsm/2:1.2.6-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/libsm/2:1.2.6-1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `libssh2=1.11.1-6`

Binary Packages:

- `libssh2-1t64:amd64=1.11.1-6`

Licenses: (parsed from: `/usr/share/doc/libssh2-1t64/copyright`)

- `BSD3`
- `ISC`

Source:

```console
$ apt-get source -qq --print-uris libssh2=1.11.1-6
'http://deb.debian.org/debian/pool/main/libs/libssh2/libssh2_1.11.1-6.dsc' libssh2_1.11.1-6.dsc 2329 SHA256:74a21ac2c6fd1ad234f8c9f7313649ceb7edd3e9ea8e35bcec9aa71f04e44d23
'http://deb.debian.org/debian/pool/main/libs/libssh2/libssh2_1.11.1.orig.tar.gz' libssh2_1.11.1.orig.tar.gz 1093012 SHA256:d9ec76cbe34db98eec3539fe2c899d26b0c837cb3eb466a56b0f109cabf658f7
'http://deb.debian.org/debian/pool/main/libs/libssh2/libssh2_1.11.1.orig.tar.gz.asc' libssh2_1.11.1.orig.tar.gz.asc 488 SHA256:f5618c9356a1d5a8059d6cf64015d86547f06b2b8b1f542fbbaf381a736c8075
'http://deb.debian.org/debian/pool/main/libs/libssh2/libssh2_1.11.1-6.debian.tar.xz' libssh2_1.11.1-6.debian.tar.xz 21116 SHA256:458237338c295ff7679bc76b00a82ae2c2501e647d107166f9e3fafbb6dd388a
```

Other potentially useful URLs:

- https://sources.debian.net/src/libssh2/1.11.1-6/ (for browsing the source)
- https://sources.debian.net/src/libssh2/1.11.1-6/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/libssh2/1.11.1-6/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `libtasn1-6=4.21.0-2`

Binary Packages:

- `libtasn1-6:amd64=4.21.0-2+b1`

Licenses: (parsed from: `/usr/share/doc/libtasn1-6/copyright`)

- `GFDL-1.3`
- `GPL-3`
- `LGPL`
- `LGPL-2.1`

Source:

```console
$ apt-get source -qq --print-uris libtasn1-6=4.21.0-2
'http://deb.debian.org/debian/pool/main/libt/libtasn1-6/libtasn1-6_4.21.0-2.dsc' libtasn1-6_4.21.0-2.dsc 2665 SHA256:781fb83a70d7e0357e6a70e54e11712b471ba11804e119d621682fc741376a4a
'http://deb.debian.org/debian/pool/main/libt/libtasn1-6/libtasn1-6_4.21.0.orig.tar.gz' libtasn1-6_4.21.0.orig.tar.gz 1816537 SHA256:1d8a444a223cc5464240777346e125de51d8e6abf0b8bac742ac84609167dc87
'http://deb.debian.org/debian/pool/main/libt/libtasn1-6/libtasn1-6_4.21.0.orig.tar.gz.asc' libtasn1-6_4.21.0.orig.tar.gz.asc 1223 SHA256:a81037649b953c9ecb2e8f8fa24cb5c79456fd9af31499d6b753fa6569656807
'http://deb.debian.org/debian/pool/main/libt/libtasn1-6/libtasn1-6_4.21.0-2.debian.tar.xz' libtasn1-6_4.21.0-2.debian.tar.xz 19408 SHA256:baeb1f6c25a1623e6b3834de85e2a69e81b82fdbd5bac9379fc5e699c83d9866
```

Other potentially useful URLs:

- https://sources.debian.net/src/libtasn1-6/4.21.0-2/ (for browsing the source)
- https://sources.debian.net/src/libtasn1-6/4.21.0-2/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/libtasn1-6/4.21.0-2/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `libtext-charwidth-perl=0.04-12`

Binary Packages:

- `libtext-charwidth-perl:amd64=0.04-12+b2`

Licenses: (parsed from: `/usr/share/doc/libtext-charwidth-perl/copyright`)

- `Artistic`
- `GPL-1+`

Source:

```console
$ apt-get source -qq --print-uris libtext-charwidth-perl=0.04-12
'http://deb.debian.org/debian/pool/main/libt/libtext-charwidth-perl/libtext-charwidth-perl_0.04-12.dsc' libtext-charwidth-perl_0.04-12.dsc 2445 SHA256:c22cf0bf84997839735a1b22e6481714c0cec221130a9acc1e013e481a2c3824
'http://deb.debian.org/debian/pool/main/libt/libtext-charwidth-perl/libtext-charwidth-perl_0.04.orig.tar.bz2' libtext-charwidth-perl_0.04.orig.tar.bz2 8327 SHA256:2990c13c3f4a5479d7dbc5a94b86c23798cf0dc7df54ffe54e065f072558b6ed
'http://deb.debian.org/debian/pool/main/libt/libtext-charwidth-perl/libtext-charwidth-perl_0.04-12.debian.tar.xz' libtext-charwidth-perl_0.04-12.debian.tar.xz 3092 SHA256:690117d55b5079c539581b5bb70642fcff5bb963b71a1dac592cf9c23313f1f9
```

Other potentially useful URLs:

- https://sources.debian.net/src/libtext-charwidth-perl/0.04-12/ (for browsing the source)
- https://sources.debian.net/src/libtext-charwidth-perl/0.04-12/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/libtext-charwidth-perl/0.04-12/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `libtext-wrapi18n-perl=0.06-11`

Binary Packages:

- `libtext-wrapi18n-perl=0.06-11`

Licenses: (parsed from: `/usr/share/doc/libtext-wrapi18n-perl/copyright`)

- `Artistic`
- `GPL-1`
- `GPL-1+`

Source:

```console
$ apt-get source -qq --print-uris libtext-wrapi18n-perl=0.06-11
'http://deb.debian.org/debian/pool/main/libt/libtext-wrapi18n-perl/libtext-wrapi18n-perl_0.06-11.dsc' libtext-wrapi18n-perl_0.06-11.dsc 2456 SHA256:87afa5dc3a1999bae99b60febfdb5e4b41d46394e49935aa9984c5481cb5c58b
'http://deb.debian.org/debian/pool/main/libt/libtext-wrapi18n-perl/libtext-wrapi18n-perl_0.06.orig.tar.gz' libtext-wrapi18n-perl_0.06.orig.tar.gz 3797 SHA256:432c2a801efe9f12d631124c1163439eac4c99449ba13d80133c45ecacc627f5
'http://deb.debian.org/debian/pool/main/libt/libtext-wrapi18n-perl/libtext-wrapi18n-perl_0.06-11.debian.tar.xz' libtext-wrapi18n-perl_0.06-11.debian.tar.xz 3556 SHA256:d2788432330a094a2f3c4b02aaa96758c017f107fbfc2eff9d4f1715172e5d28
```

Other potentially useful URLs:

- https://sources.debian.net/src/libtext-wrapi18n-perl/0.06-11/ (for browsing the source)
- https://sources.debian.net/src/libtext-wrapi18n-perl/0.06-11/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/libtext-wrapi18n-perl/0.06-11/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `libthai=0.1.30-3`

Binary Packages:

- `libthai-data=0.1.30-3`
- `libthai0:amd64=0.1.30-3`

Licenses: (parsed from: `/usr/share/doc/libthai-data/copyright`, `/usr/share/doc/libthai0/copyright`)

- `GPL-2`
- `GPL-2+`
- `LGPL-2.1`
- `LGPL-2.1+`

Source:

```console
$ apt-get source -qq --print-uris libthai=0.1.30-3
'http://deb.debian.org/debian/pool/main/libt/libthai/libthai_0.1.30-3.dsc' libthai_0.1.30-3.dsc 2302 SHA256:b3e64811e16d21317cd255e7053b8e830e9c68717931a5e5bba8a898c9df6d26
'http://deb.debian.org/debian/pool/main/libt/libthai/libthai_0.1.30.orig.tar.xz' libthai_0.1.30.orig.tar.xz 436044 SHA256:ddba8b53dfe584c3253766030218a88825488a51a7deef041d096e715af64bdd
'http://deb.debian.org/debian/pool/main/libt/libthai/libthai_0.1.30-3.debian.tar.xz' libthai_0.1.30-3.debian.tar.xz 12788 SHA256:5cacc3ace34d6f323efaefefd55a526dc07baea94dcb7b2fb041a9fc72663f01
```

Other potentially useful URLs:

- https://sources.debian.net/src/libthai/0.1.30-3/ (for browsing the source)
- https://sources.debian.net/src/libthai/0.1.30-3/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/libthai/0.1.30-3/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `libtirpc=1.3.7+ds-1`

Binary Packages:

- `libtirpc-common=1.3.7+ds-1`
- `libtirpc-dev:amd64=1.3.7+ds-1`
- `libtirpc3t64:amd64=1.3.7+ds-1`

Licenses: (parsed from: `/usr/share/doc/libtirpc-common/copyright`, `/usr/share/doc/libtirpc-dev/copyright`, `/usr/share/doc/libtirpc3t64/copyright`)

- `BSD-2-Clause`
- `BSD-3-Clause`
- `BSD-4-Clause`
- `GPL-2`
- `LGPL-2.1`
- `LGPL-2.1+`
- `PERMISSIVE`
- `__AUTO_PERMISSIVE__`

Source:

```console
$ apt-get source -qq --print-uris libtirpc=1.3.7+ds-1
'http://deb.debian.org/debian/pool/main/libt/libtirpc/libtirpc_1.3.7%2bds-1.dsc' libtirpc_1.3.7+ds-1.dsc 2132 SHA256:51a29099be19b8b0f785c99bc1ccd6f8b4d8f31d347bb67441225aa85356b2d2
'http://deb.debian.org/debian/pool/main/libt/libtirpc/libtirpc_1.3.7%2bds.orig.tar.gz' libtirpc_1.3.7+ds.orig.tar.gz 710137 SHA256:b39c62a4095eae3b7147ea63958b0ee6683fa56546424b959abbf7aa60b041f3
'http://deb.debian.org/debian/pool/main/libt/libtirpc/libtirpc_1.3.7%2bds-1.debian.tar.xz' libtirpc_1.3.7+ds-1.debian.tar.xz 14432 SHA256:caf0ee0d5496614568ea1a1ae51d2857b8c6d1d6615a29b362c86ce850cfd81f
```

Other potentially useful URLs:

- https://sources.debian.net/src/libtirpc/1.3.7+ds-1/ (for browsing the source)
- https://sources.debian.net/src/libtirpc/1.3.7+ds-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/libtirpc/1.3.7+ds-1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `libunistring=1.4.2-1`

Binary Packages:

- `libunistring5:amd64=1.4.2-1`

Licenses: (parsed from: `/usr/share/doc/libunistring5/copyright`)

- `BSD-3-clause`
- `FSFAP`
- `FSFUL`
- `FSFULLR`
- `GFDL-1.2+`
- `GFDL-1.3+`
- `GPL`
- `GPL-2`
- `GPL-2+`
- `GPL-2+ with Libtool exception`
- `GPL-2+,`
- `GPL-3`
- `GPL-3+`
- `ISC`
- `LGPL-2`
- `LGPL-2+`
- `LGPL-2.1`
- `LGPL-2.1+`
- `LGPL-3`
- `LGPL-3+`
- `Libtool-exception`
- `Unicode-DFS-2016`
- `X11`
- `bsd-3-clause`
- `gfdl-1.2+`
- `gfdl-1.3+`
- `isc`
- `public-domain`
- `unicode-dfs-2016`

Source:

```console
$ apt-get source -qq --print-uris libunistring=1.4.2-1
'http://deb.debian.org/debian/pool/main/libu/libunistring/libunistring_1.4.2-1.dsc' libunistring_1.4.2-1.dsc 2598 SHA256:23db4b46f7068c4100e7932280a18886d42b82577436b552a5f191e2b5fbe377
'http://deb.debian.org/debian/pool/main/libu/libunistring/libunistring_1.4.2.orig.tar.xz' libunistring_1.4.2.orig.tar.xz 2786084 SHA256:5b46e74377ed7409c5b75e7a96f95377b095623b689d8522620927964a41499c
'http://deb.debian.org/debian/pool/main/libu/libunistring/libunistring_1.4.2.orig.tar.xz.asc' libunistring_1.4.2.orig.tar.xz.asc 228 SHA256:45c91e28678c341a925a6b1237711d308249aef29db63d8df0376249ebf67d3b
'http://deb.debian.org/debian/pool/main/libu/libunistring/libunistring_1.4.2-1.debian.tar.xz' libunistring_1.4.2-1.debian.tar.xz 26820 SHA256:63a9396d129024ea6981d9de2dda4f9e5ef550c51a2be585271ce29b4da1325c
```

Other potentially useful URLs:

- https://sources.debian.net/src/libunistring/1.4.2-1/ (for browsing the source)
- https://sources.debian.net/src/libunistring/1.4.2-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/libunistring/1.4.2-1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `libwebp=1.6.0-0.1`

Binary Packages:

- `libsharpyuv0:amd64=1.6.0-0.1`
- `libwebp7:amd64=1.6.0-0.1`

Licenses: (parsed from: `/usr/share/doc/libsharpyuv0/copyright`, `/usr/share/doc/libwebp7/copyright`)

- `Apache-2.0`
- `BSD-3-Clause`

Source:

```console
$ apt-get source -qq --print-uris libwebp=1.6.0-0.1
'http://deb.debian.org/debian/pool/main/libw/libwebp/libwebp_1.6.0-0.1.dsc' libwebp_1.6.0-0.1.dsc 2865 SHA256:d8ee6905fbb6c44be12c13f47e7c48eb42be557c7e05e7ed466fb550615bb26d
'http://deb.debian.org/debian/pool/main/libw/libwebp/libwebp_1.6.0.orig.tar.gz' libwebp_1.6.0.orig.tar.gz 4296070 SHA256:e4ab7009bf0629fd11982d4c2aa83964cf244cffba7347ecd39019a9e38c4564
'http://deb.debian.org/debian/pool/main/libw/libwebp/libwebp_1.6.0.orig.tar.gz.asc' libwebp_1.6.0.orig.tar.gz.asc 833 SHA256:bf561cfc1609cdafa8be4029184b35e75affd155335cc2ce6c2438fbb546c074
'http://deb.debian.org/debian/pool/main/libw/libwebp/libwebp_1.6.0-0.1.debian.tar.xz' libwebp_1.6.0-0.1.debian.tar.xz 11168 SHA256:3148d1178cb1bd20a34f79bf856a1e975b0fabef58fbc457024adc9425701158
```

Other potentially useful URLs:

- https://sources.debian.net/src/libwebp/1.6.0-0.1/ (for browsing the source)
- https://sources.debian.net/src/libwebp/1.6.0-0.1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/libwebp/1.6.0-0.1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `libx11=2:1.8.14-1`

Binary Packages:

- `libx11-6:amd64=2:1.8.14-1`
- `libx11-data=2:1.8.14-1`

**WARNING:** unable to detect licenses! (package likely not compliant with DEP-5)  
If source is available (seen below), check the contents of `debian/copyright` within it.


Source:

```console
$ apt-get source -qq --print-uris libx11=2:1.8.14-1
'http://deb.debian.org/debian/pool/main/libx/libx11/libx11_1.8.14-1.dsc' libx11_1.8.14-1.dsc 2243 SHA256:caf77758cf76511d937b4f876d254f28ea05fd83a35f09fa09e597942094bbcc
'http://deb.debian.org/debian/pool/main/libx/libx11/libx11_1.8.14.orig.tar.gz' libx11_1.8.14.orig.tar.gz 3223041 SHA256:ebb8a58549ddde50aa2e742b3b256557f451053d173be8dbfc2e8ac078eee1d6
'http://deb.debian.org/debian/pool/main/libx/libx11/libx11_1.8.14-1.diff.gz' libx11_1.8.14-1.diff.gz 77209 SHA256:d8a820cabaceedcdf0d74318133eab8d3f4bc69d1f7b08f8a8af1eab94cb77c2
```

Other potentially useful URLs:

- https://sources.debian.net/src/libx11/2:1.8.14-1/ (for browsing the source)
- https://sources.debian.net/src/libx11/2:1.8.14-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/libx11/2:1.8.14-1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `libxau=1:1.0.11-1`

Binary Packages:

- `libxau6:amd64=1:1.0.11-1+b2`

**WARNING:** unable to detect licenses! (package likely not compliant with DEP-5)  
If source is available (seen below), check the contents of `debian/copyright` within it.


Source:

```console
$ apt-get source -qq --print-uris libxau=1:1.0.11-1
'http://deb.debian.org/debian/pool/main/libx/libxau/libxau_1.0.11-1.dsc' libxau_1.0.11-1.dsc 2213 SHA256:6058ab58b243ae2b175eee067b868f37b74cd4e8cc40b90607ce6d9ee99c50f9
'http://deb.debian.org/debian/pool/main/libx/libxau/libxau_1.0.11.orig.tar.gz' libxau_1.0.11.orig.tar.gz 404973 SHA256:3a321aaceb803577a4776a5efe78836eb095a9e44bbc7a465d29463e1a14f189
'http://deb.debian.org/debian/pool/main/libx/libxau/libxau_1.0.11.orig.tar.gz.asc' libxau_1.0.11.orig.tar.gz.asc 358 SHA256:72320a0c036cc2d36bebdd7d279c402620e2f3553f639581dfb23736803ce258
'http://deb.debian.org/debian/pool/main/libx/libxau/libxau_1.0.11-1.diff.gz' libxau_1.0.11-1.diff.gz 22671 SHA256:0af3f94102f73c585c48a6b17f54c92e154f6b560a061871d437bd720edd5314
```

Other potentially useful URLs:

- https://sources.debian.net/src/libxau/1:1.0.11-1/ (for browsing the source)
- https://sources.debian.net/src/libxau/1:1.0.11-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/libxau/1:1.0.11-1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `libxcb=1.17.0-2`

Binary Packages:

- `libxcb-render0:amd64=1.17.0-2+b2`
- `libxcb-shm0:amd64=1.17.0-2+b2`
- `libxcb1:amd64=1.17.0-2+b2`

**WARNING:** unable to detect licenses! (package likely not compliant with DEP-5)  
If source is available (seen below), check the contents of `debian/copyright` within it.


Source:

```console
$ apt-get source -qq --print-uris libxcb=1.17.0-2
'http://deb.debian.org/debian/pool/main/libx/libxcb/libxcb_1.17.0-2.dsc' libxcb_1.17.0-2.dsc 5318 SHA256:b2728d156f79d2e757e7378cfcefca52bd570739d2efffa87e1aaeaf4f21de3a
'http://deb.debian.org/debian/pool/main/libx/libxcb/libxcb_1.17.0.orig.tar.gz' libxcb_1.17.0.orig.tar.gz 661593 SHA256:2c69287424c9e2128cb47ffe92171e10417041ec2963bceafb65cb3fcf8f0b85
'http://deb.debian.org/debian/pool/main/libx/libxcb/libxcb_1.17.0-2.diff.gz' libxcb_1.17.0-2.diff.gz 28069 SHA256:c5b33b67a61d0d1c1b624bf88a8150f4be1ba9b46e855e38f03a8f73858af558
```

Other potentially useful URLs:

- https://sources.debian.net/src/libxcb/1.17.0-2/ (for browsing the source)
- https://sources.debian.net/src/libxcb/1.17.0-2/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/libxcb/1.17.0-2/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `libxcrypt=1:4.5.2+20251210-1`

Binary Packages:

- `libcrypt1:amd64=1:4.5.2+20251210-1`

**WARNING:** unable to detect licenses! (package likely not compliant with DEP-5)  
If source is available (seen below), check the contents of `debian/copyright` within it.


Source:

```console
$ apt-get source -qq --print-uris libxcrypt=1:4.5.2+20251210-1
'http://deb.debian.org/debian/pool/main/libx/libxcrypt/libxcrypt_4.5.2%2b20251210-1.dsc' libxcrypt_4.5.2+20251210-1.dsc 2503 SHA256:6a80ed8a689d07f4c65ccf66877390ce5ba7f0c090c173b68439963ac20f21d8
'http://deb.debian.org/debian/pool/main/libx/libxcrypt/libxcrypt_4.5.2%2b20251210.orig.tar.xz' libxcrypt_4.5.2+20251210.orig.tar.xz 433520 SHA256:86e09f99b5a55d922d9fbdd4107fbe8c9a9602022266b5f8bc5c50a86ff248d7
'http://deb.debian.org/debian/pool/main/libx/libxcrypt/libxcrypt_4.5.2%2b20251210-1.debian.tar.xz' libxcrypt_4.5.2+20251210-1.debian.tar.xz 8732 SHA256:d5616bbfadbbbbf04b2c53509a22d04dd56adc61fbcdb75cfc339c5e115b980e
```

Other potentially useful URLs:

- https://sources.debian.net/src/libxcrypt/1:4.5.2+20251210-1/ (for browsing the source)
- https://sources.debian.net/src/libxcrypt/1:4.5.2+20251210-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/libxcrypt/1:4.5.2+20251210-1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `libxdmcp=1:1.1.5-2`

Binary Packages:

- `libxdmcp6:amd64=1:1.1.5-2+b1`

Licenses: (parsed from: `/usr/share/doc/libxdmcp6/copyright`)

- `OpenGroup-MIT`

Source:

```console
$ apt-get source -qq --print-uris libxdmcp=1:1.1.5-2
'http://deb.debian.org/debian/pool/main/libx/libxdmcp/libxdmcp_1.1.5-2.dsc' libxdmcp_1.1.5-2.dsc 2269 SHA256:c69bdf96d80bdaa2759bf32131e6ec60a5d3e397963f3b13370789dfe8704cdc
'http://deb.debian.org/debian/pool/main/libx/libxdmcp/libxdmcp_1.1.5.orig.tar.gz' libxdmcp_1.1.5.orig.tar.gz 442597 SHA256:31a7abc4f129dcf6f27ae912c3eedcb94d25ad2e8f317f69df6eda0bc4e4f2f3
'http://deb.debian.org/debian/pool/main/libx/libxdmcp/libxdmcp_1.1.5.orig.tar.gz.asc' libxdmcp_1.1.5.orig.tar.gz.asc 833 SHA256:0c7666da02d66ab785584cd16a6f9324f0d949555734e70b3b1385e525c7860b
'http://deb.debian.org/debian/pool/main/libx/libxdmcp/libxdmcp_1.1.5-2.diff.gz' libxdmcp_1.1.5-2.diff.gz 10201 SHA256:c64245c976c5e54214c43936aa73a7186c417f549fb0d10ee396fe34d6115196
```

Other potentially useful URLs:

- https://sources.debian.net/src/libxdmcp/1:1.1.5-2/ (for browsing the source)
- https://sources.debian.net/src/libxdmcp/1:1.1.5-2/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/libxdmcp/1:1.1.5-2/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `libxext=2:1.3.4-1`

Binary Packages:

- `libxext6:amd64=2:1.3.4-1+b4`

**WARNING:** unable to detect licenses! (package likely not compliant with DEP-5)  
If source is available (seen below), check the contents of `debian/copyright` within it.


Source:

```console
$ apt-get source -qq --print-uris libxext=2:1.3.4-1
'http://deb.debian.org/debian/pool/main/libx/libxext/libxext_1.3.4-1.dsc' libxext_1.3.4-1.dsc 2118 SHA256:25024f57d955739c6b858822bf93ec3c71400b56fc0d666826f440e3661fd7c0
'http://deb.debian.org/debian/pool/main/libx/libxext/libxext_1.3.4.orig.tar.gz' libxext_1.3.4.orig.tar.gz 494434 SHA256:8ef0789f282826661ff40a8eef22430378516ac580167da35cc948be9041aac1
'http://deb.debian.org/debian/pool/main/libx/libxext/libxext_1.3.4-1.diff.gz' libxext_1.3.4-1.diff.gz 12509 SHA256:b975870d6a7b791ffbe2d57efdf6e20c250c5e76d12e45b04c8655f593bb8337
```

Other potentially useful URLs:

- https://sources.debian.net/src/libxext/2:1.3.4-1/ (for browsing the source)
- https://sources.debian.net/src/libxext/2:1.3.4-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/libxext/2:1.3.4-1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `libxmu=2:1.1.3-4`

Binary Packages:

- `libxmuu1:amd64=2:1.1.3-4+b1`

**WARNING:** unable to detect licenses! (package likely not compliant with DEP-5)  
If source is available (seen below), check the contents of `debian/copyright` within it.


Source:

```console
$ apt-get source -qq --print-uris libxmu=2:1.1.3-4
'http://deb.debian.org/debian/pool/main/libx/libxmu/libxmu_1.1.3-4.dsc' libxmu_1.1.3-4.dsc 2112 SHA256:3b7d461d87f3014f7df3f4f51470a2ddb8b77885aae9b8d5938a6623d93d813f
'http://deb.debian.org/debian/pool/main/libx/libxmu/libxmu_1.1.3.orig.tar.gz' libxmu_1.1.3.orig.tar.gz 497343 SHA256:5bd9d4ed1ceaac9ea023d86bf1c1632cd3b172dce4a193a72a94e1d9df87a62e
'http://deb.debian.org/debian/pool/main/libx/libxmu/libxmu_1.1.3-4.diff.gz' libxmu_1.1.3-4.diff.gz 11594 SHA256:abcb5c9c31498e3a1a62bd799c902615e7a3485bd4faf98a95b1f0bf2ad53deb
```

Other potentially useful URLs:

- https://sources.debian.net/src/libxmu/2:1.1.3-4/ (for browsing the source)
- https://sources.debian.net/src/libxmu/2:1.1.3-4/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/libxmu/2:1.1.3-4/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `libxrender=1:0.9.13-1`

Binary Packages:

- `libxrender1:amd64=1:0.9.13-1`

**WARNING:** unable to detect licenses! (package likely not compliant with DEP-5)  
If source is available (seen below), check the contents of `debian/copyright` within it.


Source:

```console
$ apt-get source -qq --print-uris libxrender=1:0.9.13-1
'http://deb.debian.org/debian/pool/main/libx/libxrender/libxrender_0.9.13-1.dsc' libxrender_0.9.13-1.dsc 2002 SHA256:d1e0fa2d03ac3402e449e73bdee3a75be391634ab3cb0e5a44dd69701b8fdf0a
'http://deb.debian.org/debian/pool/main/libx/libxrender/libxrender_0.9.13.orig.tar.gz' libxrender_0.9.13.orig.tar.gz 460608 SHA256:bf264b683d1e49ff9a6bc03af13baa430a556d943731a2b1ac2439dae4fea205
'http://deb.debian.org/debian/pool/main/libx/libxrender/libxrender_0.9.13-1.diff.gz' libxrender_0.9.13-1.diff.gz 26505 SHA256:8272e0d966bb7c7c9d8d0a0dd70e9258bded5833ea675b2783d5c698d9b4eb8d
```

Other potentially useful URLs:

- https://sources.debian.net/src/libxrender/1:0.9.13-1/ (for browsing the source)
- https://sources.debian.net/src/libxrender/1:0.9.13-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/libxrender/1:0.9.13-1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `libxss=1:1.2.3-1`

Binary Packages:

- `libxss1:amd64=1:1.2.3-1+b4`

**WARNING:** unable to detect licenses! (package likely not compliant with DEP-5)  
If source is available (seen below), check the contents of `debian/copyright` within it.


Source:

```console
$ apt-get source -qq --print-uris libxss=1:1.2.3-1
'http://deb.debian.org/debian/pool/main/libx/libxss/libxss_1.2.3-1.dsc' libxss_1.2.3-1.dsc 2203 SHA256:783dbcd49a0934d994693af676ee98734dad070ab2434a6afe831c2de0ecca1d
'http://deb.debian.org/debian/pool/main/libx/libxss/libxss_1.2.3.orig.tar.gz' libxss_1.2.3.orig.tar.gz 385215 SHA256:4f74e7e412144591d8e0616db27f433cfc9f45aae6669c6c4bb03e6bf9be809a
'http://deb.debian.org/debian/pool/main/libx/libxss/libxss_1.2.3.orig.tar.gz.asc' libxss_1.2.3.orig.tar.gz.asc 705 SHA256:4e900524d56c8e7263365267efa91bb3671110c9eb28ccab58f70e2188f0b91b
'http://deb.debian.org/debian/pool/main/libx/libxss/libxss_1.2.3-1.diff.gz' libxss_1.2.3-1.diff.gz 7145 SHA256:9d381b48f1377f27c506113e1f9b7d6ee286b856421f7f2b27017f01dccfef04
```

Other potentially useful URLs:

- https://sources.debian.net/src/libxss/1:1.2.3-1/ (for browsing the source)
- https://sources.debian.net/src/libxss/1:1.2.3-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/libxss/1:1.2.3-1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `libxt=1:1.3.1-1`

Binary Packages:

- `libxt6t64:amd64=1:1.3.1-1`

**WARNING:** unable to detect licenses! (package likely not compliant with DEP-5)  
If source is available (seen below), check the contents of `debian/copyright` within it.


Source:

```console
$ apt-get source -qq --print-uris libxt=1:1.3.1-1
'http://deb.debian.org/debian/pool/main/libx/libxt/libxt_1.3.1-1.dsc' libxt_1.3.1-1.dsc 2113 SHA256:118ce931c0a47f885a4ac791cd71b25ea4eb31d4446d3c011b7dca18e141ec3d
'http://deb.debian.org/debian/pool/main/libx/libxt/libxt_1.3.1.orig.tar.gz' libxt_1.3.1.orig.tar.gz 1042366 SHA256:cf2212189869adb94ffd58c7d9a545a369b83d2274930bfbe148da354030b355
'http://deb.debian.org/debian/pool/main/libx/libxt/libxt_1.3.1-1.diff.gz' libxt_1.3.1-1.diff.gz 84460 SHA256:f1ae900abc5cac3a679a3dd7554a9b4e2b1a3708e277a1145df0f885e3509cbb
```

Other potentially useful URLs:

- https://sources.debian.net/src/libxt/1:1.3.1-1/ (for browsing the source)
- https://sources.debian.net/src/libxt/1:1.3.1-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/libxt/1:1.3.1-1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `libzstd=1.6.0+dfsg-1`

Binary Packages:

- `libzstd-dev:amd64=1.6.0+dfsg-1`
- `libzstd1:amd64=1.6.0+dfsg-1`

Licenses: (parsed from: `/usr/share/doc/libzstd-dev/copyright`, `/usr/share/doc/libzstd1/copyright`)

- `BSD-3-clause`
- `Expat`
- `GPL-2`
- `zlib`

Source:

```console
$ apt-get source -qq --print-uris libzstd=1.6.0+dfsg-1
'http://deb.debian.org/debian/pool/main/libz/libzstd/libzstd_1.6.0%2bdfsg-1.dsc' libzstd_1.6.0+dfsg-1.dsc 2388 SHA256:4513faba77f3c0fa70b63b19a08ed1503c316520af54b5cfc7a57a32f92c4a25
'http://deb.debian.org/debian/pool/main/libz/libzstd/libzstd_1.6.0%2bdfsg.orig.tar.xz' libzstd_1.6.0+dfsg.orig.tar.xz 1930696 SHA256:48a893bf7b1a2e216a1d6710604ffd447d1d5b7b857da50fd347f70f5d6cd204
'http://deb.debian.org/debian/pool/main/libz/libzstd/libzstd_1.6.0%2bdfsg-1.debian.tar.xz' libzstd_1.6.0+dfsg-1.debian.tar.xz 27032 SHA256:ead284128db1a754c0932061b2ecbecde83596da010987282df0198626ba3ef6
```

Other potentially useful URLs:

- https://sources.debian.net/src/libzstd/1.6.0+dfsg-1/ (for browsing the source)
- https://sources.debian.net/src/libzstd/1.6.0+dfsg-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/libzstd/1.6.0+dfsg-1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `linux=7.3.9-1`

Binary Packages:

- `linux-libc-dev=7.3.9-1`

Licenses: (parsed from: `/usr/share/doc/linux-libc-dev/copyright`)

- `BSD-2-clause`
- `GPL-2`
- `GPL-2+`
- `GPL-2+-or-X11`
- `LGPL-2.1`
- `Unicode-data`
- `Xen-interface`

Source:

```console
$ apt-get source -qq --print-uris linux=7.3.9-1
'http://deb.debian.org/debian/pool/main/l/linux/linux_7.3.9-1.dsc' linux_7.3.9-1.dsc 193654 SHA256:72de861f1489428807da40915c58b09022cb8e0d3c7ce2ecd3522218e6a1bece
'http://deb.debian.org/debian/pool/main/l/linux/linux_7.3.9.orig.tar.xz' linux_7.3.9.orig.tar.xz 166035740 SHA256:785599c743d3b6b5a98d8bb84bc662eac2374535061e2c1fd8b609e4913c9c5d
'http://deb.debian.org/debian/pool/main/l/linux/linux_7.3.9-1.debian.tar.xz' linux_7.3.9-1.debian.tar.xz 1576168 SHA256:ed233943174ae5ff7e2df8004777b25e4cdd03919de680647240881365096228
```

Other potentially useful URLs:

- https://sources.debian.net/src/linux/7.3.9-1/ (for browsing the source)
- https://sources.debian.net/src/linux/7.3.9-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/linux/7.3.9-1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `littler=0.3.24-1`

Binary Packages:

- `littler=0.3.24-1`
- `r-cran-littler=0.3.24-1`

Licenses: (parsed from: `/usr/share/doc/littler/copyright`, `/usr/share/doc/r-cran-littler/copyright`)

- `GPL`

Source:

```console
$ apt-get source -qq --print-uris littler=0.3.24-1
'http://deb.debian.org/debian/pool/main/l/littler/littler_0.3.24-1.dsc' littler_0.3.24-1.dsc 1888 SHA256:761996fab30aea80d9e1c357ee18beef2c6b542aa70d4e5774140aafd38d1035
'http://deb.debian.org/debian/pool/main/l/littler/littler_0.3.24.orig.tar.gz' littler_0.3.24.orig.tar.gz 133769 SHA256:73d367b1d030c5c47b5aca63eec40a8dafb84e3e10c669d93c70ef2d6994d83d
'http://deb.debian.org/debian/pool/main/l/littler/littler_0.3.24-1.debian.tar.xz' littler_0.3.24-1.debian.tar.xz 5548 SHA256:d1a1e1b74a26c8c72209f6a4c5475e925dd9703f5b3f2f0563f0a7e14a1f46d6
```

Other potentially useful URLs:

- https://sources.debian.net/src/littler/0.3.24-1/ (for browsing the source)
- https://sources.debian.net/src/littler/0.3.24-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/littler/0.3.24-1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `lmdb=0.9.35-1`

Binary Packages:

- `liblmdb0:amd64=0.9.35-1`

Licenses: (parsed from: `/usr/share/doc/liblmdb0/copyright`)

- `OpenLDAP-2.8`

Source:

```console
$ apt-get source -qq --print-uris lmdb=0.9.35-1
'http://deb.debian.org/debian/pool/main/l/lmdb/lmdb_0.9.35-1.dsc' lmdb_0.9.35-1.dsc 2163 SHA256:cae8e8519323950d6a9fd50976d6309f45a3cc6ff7f820d4050b9b7ab944b546
'http://deb.debian.org/debian/pool/main/l/lmdb/lmdb_0.9.35.orig.tar.bz2' lmdb_0.9.35.orig.tar.bz2 121494 SHA256:98e28ab0a5c23fb2eb8ad12c12d7ad5fc5e4c3563f41d0b91e9420a075974d6f
'http://deb.debian.org/debian/pool/main/l/lmdb/lmdb_0.9.35-1.debian.tar.xz' lmdb_0.9.35-1.debian.tar.xz 6572 SHA256:ba0cb4988580510213d2a5b6c4e2ad67ed149985b8b9290f3ed6b2ebeabd6622
```

Other potentially useful URLs:

- https://sources.debian.net/src/lmdb/0.9.35-1/ (for browsing the source)
- https://sources.debian.net/src/lmdb/0.9.35-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/lmdb/0.9.35-1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `lz4=1.10.0-10`

Binary Packages:

- `liblz4-1:amd64=1.10.0-10`

Licenses: (parsed from: `/usr/share/doc/liblz4-1/copyright`)

- `BSD-2-clause`
- `GPL-2`
- `GPL-2+`

Source:

```console
$ apt-get source -qq --print-uris lz4=1.10.0-10
'http://deb.debian.org/debian/pool/main/l/lz4/lz4_1.10.0-10.dsc' lz4_1.10.0-10.dsc 2069 SHA256:eb4cf57b1d20a136ed9fc3f8284a8c676fe93ae96a914df55a5be1c463e28aa5
'http://deb.debian.org/debian/pool/main/l/lz4/lz4_1.10.0.orig.tar.gz' lz4_1.10.0.orig.tar.gz 387114 SHA256:537512904744b35e232912055ccf8ec66d768639ff3abe5788d90d792ec5f48b
'http://deb.debian.org/debian/pool/main/l/lz4/lz4_1.10.0-10.debian.tar.xz' lz4_1.10.0-10.debian.tar.xz 12760 SHA256:2a18bcb82ad51ba330f97eeffe88a27100cc24862e59ec03157d82aa47726518
```

Other potentially useful URLs:

- https://sources.debian.net/src/lz4/1.10.0-10/ (for browsing the source)
- https://sources.debian.net/src/lz4/1.10.0-10/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/lz4/1.10.0-10/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `make-dfsg=4.4.1-3`

Binary Packages:

- `make=4.4.1-3`

Licenses: (parsed from: `/usr/share/doc/make/copyright`)

- `GPL-3`
- `GPL-3+`

Source:

```console
$ apt-get source -qq --print-uris make-dfsg=4.4.1-3
'http://deb.debian.org/debian/pool/main/m/make-dfsg/make-dfsg_4.4.1-3.dsc' make-dfsg_4.4.1-3.dsc 1976 SHA256:731cf705bc0d727ddd3c34d717e176d8713efecea83902534502c888edb59c85
'http://deb.debian.org/debian/pool/main/m/make-dfsg/make-dfsg_4.4.1.orig.tar.xz' make-dfsg_4.4.1.orig.tar.xz 1125180 SHA256:3b16b00ea1079af9f8096bbc71ff7cc00c249fc6a862003da3c42308a0adb0fe
'http://deb.debian.org/debian/pool/main/m/make-dfsg/make-dfsg_4.4.1-3.debian.tar.xz' make-dfsg_4.4.1-3.debian.tar.xz 44236 SHA256:315b591ae5ead58c9f904c532d939c7658073e38ff93f7c1694db83683796511
```

Other potentially useful URLs:

- https://sources.debian.net/src/make-dfsg/4.4.1-3/ (for browsing the source)
- https://sources.debian.net/src/make-dfsg/4.4.1-3/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/make-dfsg/4.4.1-3/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `mawk=1.3.4.20260302-2`

Binary Packages:

- `mawk=1.3.4.20260302-2`

Licenses: (parsed from: `/usr/share/doc/mawk/copyright`)

- `CC-BY-3.0`
- `GPL-2`
- `GPL-2.0-only`
- `X11`

Source:

```console
$ apt-get source -qq --print-uris mawk=1.3.4.20260302-2
'http://deb.debian.org/debian/pool/main/m/mawk/mawk_1.3.4.20260302-2.dsc' mawk_1.3.4.20260302-2.dsc 3238 SHA256:252f8612857804aa5a9512011f07c40b0cb9b65509f570b97fb700875c0da2b4
'http://deb.debian.org/debian/pool/main/m/mawk/mawk_1.3.4.20260302.orig.tar.gz' mawk_1.3.4.20260302.orig.tar.gz 438318 SHA256:e2c08a77d0a84a01f9be454d1ca3872d4f103f9ada683d075198b0c6e965633d
'http://deb.debian.org/debian/pool/main/m/mawk/mawk_1.3.4.20260302.orig.tar.gz.asc' mawk_1.3.4.20260302.orig.tar.gz.asc 729 SHA256:19d493061dff7df253d698f866be24856028155f51abb037fdb4ad2872d611f5
'http://deb.debian.org/debian/pool/main/m/mawk/mawk_1.3.4.20260302-2.debian.tar.xz' mawk_1.3.4.20260302-2.debian.tar.xz 16192 SHA256:c5b10196751615bc3d3a6d411d29a6cf56557eb1933d2d7213d3c446052fddfd
```

Other potentially useful URLs:

- https://sources.debian.net/src/mawk/1.3.4.20260302-2/ (for browsing the source)
- https://sources.debian.net/src/mawk/1.3.4.20260302-2/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/mawk/1.3.4.20260302-2/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `mgcv=1.9-5-1`

Binary Packages:

- `r-cran-mgcv=1.9-5-1`

Licenses: (parsed from: `/usr/share/doc/r-cran-mgcv/copyright`)

- `GPL`

Source:

```console
$ apt-get source -qq --print-uris mgcv=1.9-5-1
'http://deb.debian.org/debian/pool/main/m/mgcv/mgcv_1.9-5-1.dsc' mgcv_1.9-5-1.dsc 1826 SHA256:769e6f015fc9192f437f62050739553005921b0794dbc2835ee50e03e8e46636
'http://deb.debian.org/debian/pool/main/m/mgcv/mgcv_1.9-5.orig.tar.gz' mgcv_1.9-5.orig.tar.gz 1191939 SHA256:d079c68e500708de4df79692e83493636004915dc6689cd7350e226291abd992
'http://deb.debian.org/debian/pool/main/m/mgcv/mgcv_1.9-5-1.debian.tar.xz' mgcv_1.9-5-1.debian.tar.xz 5620 SHA256:c549b81945919ba9fd2f0268dbdf50e61e693310c243ea0c9559362643fad235
```

Other potentially useful URLs:

- https://sources.debian.net/src/mgcv/1.9-5-1/ (for browsing the source)
- https://sources.debian.net/src/mgcv/1.9-5-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/mgcv/1.9-5-1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `mpclib3=1.3.1-3`

Binary Packages:

- `libmpc3:amd64=1.3.1-3`

Licenses: (parsed from: `/usr/share/doc/libmpc3/copyright`)

- `LGPL-3`

Source:

```console
$ apt-get source -qq --print-uris mpclib3=1.3.1-3
'http://deb.debian.org/debian/pool/main/m/mpclib3/mpclib3_1.3.1-3.dsc' mpclib3_1.3.1-3.dsc 2003 SHA256:9c97361ff164b9719ed368673a1a2d4da8fe13aadb1863e7c567f35f2b23db28
'http://deb.debian.org/debian/pool/main/m/mpclib3/mpclib3_1.3.1.orig.tar.gz' mpclib3_1.3.1.orig.tar.gz 773573 SHA256:ab642492f5cf882b74aa0cb730cd410a81edcdbec895183ce930e706c1c759b8
'http://deb.debian.org/debian/pool/main/m/mpclib3/mpclib3_1.3.1-3.debian.tar.xz' mpclib3_1.3.1-3.debian.tar.xz 4672 SHA256:4c837eaa8ff949992def5dc6fd78c9296287bad0ec1170c96584a84b3be14934
```

Other potentially useful URLs:

- https://sources.debian.net/src/mpclib3/1.3.1-3/ (for browsing the source)
- https://sources.debian.net/src/mpclib3/1.3.1-3/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/mpclib3/1.3.1-3/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `mpfr4=4.2.2-3`

Binary Packages:

- `libmpfr6:amd64=4.2.2-3`

Licenses: (parsed from: `/usr/share/doc/libmpfr6/copyright`)

- `GFDL-1.2`
- `LGPL-3`

Source:

```console
$ apt-get source -qq --print-uris mpfr4=4.2.2-3
'http://deb.debian.org/debian/pool/main/m/mpfr4/mpfr4_4.2.2-3.dsc' mpfr4_4.2.2-3.dsc 2081 SHA256:b240c6b8218b2409911bd29be2a5be9d18120df28f347c1b52d1b10daa280a2c
'http://deb.debian.org/debian/pool/main/m/mpfr4/mpfr4_4.2.2.orig.tar.xz' mpfr4_4.2.2.orig.tar.xz 1505596 SHA256:b67ba0383ef7e8a8563734e2e889ef5ec3c3b898a01d00fa0a6869ad81c6ce01
'http://deb.debian.org/debian/pool/main/m/mpfr4/mpfr4_4.2.2-3.debian.tar.xz' mpfr4_4.2.2-3.debian.tar.xz 12652 SHA256:b2f1c2a9203277ebdb741dd761e33a5d6c8b881da0084efa957b63d422efe52c
```

Other potentially useful URLs:

- https://sources.debian.net/src/mpfr4/4.2.2-3/ (for browsing the source)
- https://sources.debian.net/src/mpfr4/4.2.2-3/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/mpfr4/4.2.2-3/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `ncurses=6.6+20260608-2`

Binary Packages:

- `libncurses-dev:amd64=6.6+20260608-2`
- `libncurses6:amd64=6.6+20260608-2`
- `libncursesw6:amd64=6.6+20260608-2`
- `libtinfo6:amd64=6.6+20260608-2`
- `ncurses-base=6.6+20260608-2`
- `ncurses-bin=6.6+20260608-2`

Licenses: (parsed from: `/usr/share/doc/libncurses-dev/copyright`, `/usr/share/doc/libncurses6/copyright`, `/usr/share/doc/libncursesw6/copyright`, `/usr/share/doc/libtinfo6/copyright`, `/usr/share/doc/ncurses-base/copyright`, `/usr/share/doc/ncurses-bin/copyright`)

- `BSD-3-clause`
- `MIT/X11`
- `X11`

Source:

```console
$ apt-get source -qq --print-uris ncurses=6.6+20260608-2
'http://deb.debian.org/debian/pool/main/n/ncurses/ncurses_6.6%2b20260608-2.dsc' ncurses_6.6+20260608-2.dsc 4163 SHA256:d12b31c11fad1c5baf42e36d643edd72cecacec67c2d14e759da42a61759582a
'http://deb.debian.org/debian/pool/main/n/ncurses/ncurses_6.6%2b20260608.orig.tar.gz' ncurses_6.6+20260608.orig.tar.gz 3806095 SHA256:3b91eb714ba61b9ebfcfe09cf8e7c1c45cf2e8a6282f5887fb942db514ae93bd
'http://deb.debian.org/debian/pool/main/n/ncurses/ncurses_6.6%2b20260608.orig.tar.gz.asc' ncurses_6.6+20260608.orig.tar.gz.asc 729 SHA256:46de216bd447b5855b7df45d3da5a85f382aa1fea778180459049b2d6ee3c9b9
'http://deb.debian.org/debian/pool/main/n/ncurses/ncurses_6.6%2b20260608-2.debian.tar.xz' ncurses_6.6+20260608-2.debian.tar.xz 50996 SHA256:52a49c453121bd90d21edef53903beac9d9d8229e0ef4f49d3b0252e49932f4c
```

Other potentially useful URLs:

- https://sources.debian.net/src/ncurses/6.6+20260608-2/ (for browsing the source)
- https://sources.debian.net/src/ncurses/6.6+20260608-2/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/ncurses/6.6+20260608-2/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `nettle=3.10.2-1`

Binary Packages:

- `libhogweed6t64:amd64=3.10.2-1+b1`
- `libnettle8t64:amd64=3.10.2-1+b1`

Licenses: (parsed from: `/usr/share/doc/libhogweed6t64/copyright`, `/usr/share/doc/libnettle8t64/copyright`)

- `Expat`
- `GAP`
- `GPL`
- `GPL-2`
- `GPL-2+`
- `GPL-3+ with Autoconf exception`
- `LGPL`
- `LGPL-2`
- `LGPL-2+`
- `LGPL-3+`
- `public-domain`

Source:

```console
$ apt-get source -qq --print-uris nettle=3.10.2-1
'http://deb.debian.org/debian/pool/main/n/nettle/nettle_3.10.2-1.dsc' nettle_3.10.2-1.dsc 2297 SHA256:e2f713973191da5d021759173f2176c21abb5f9420df45cd93a8ff058d62493f
'http://deb.debian.org/debian/pool/main/n/nettle/nettle_3.10.2.orig.tar.gz' nettle_3.10.2.orig.tar.gz 2644644 SHA256:fe9ff51cb1f2abb5e65a6b8c10a92da0ab5ab6eaf26e7fc2b675c45f1fb519b5
'http://deb.debian.org/debian/pool/main/n/nettle/nettle_3.10.2.orig.tar.gz.asc' nettle_3.10.2.orig.tar.gz.asc 573 SHA256:3496de6ba5685733aaab2e4e611ea5860fdd76964c56c995f5a0b4c2ec5084ae
'http://deb.debian.org/debian/pool/main/n/nettle/nettle_3.10.2-1.debian.tar.xz' nettle_3.10.2-1.debian.tar.xz 25052 SHA256:6f5be658d8bfbc5ffd3c75bd15b8a40fd51c5dd4ae10519d7835be135944f0a7
```

Other potentially useful URLs:

- https://sources.debian.net/src/nettle/3.10.2-1/ (for browsing the source)
- https://sources.debian.net/src/nettle/3.10.2-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/nettle/3.10.2-1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `nghttp2=1.71.0-1`

Binary Packages:

- `libnghttp2-14:amd64=1.71.0-1`

Licenses: (parsed from: `/usr/share/doc/libnghttp2-14/copyright`)

- `BSD-2-clause`
- `Expat`
- `GPL-3`
- `GPL-3+ with autoconf exception`
- `MIT`
- `all-permissive`

Source:

```console
$ apt-get source -qq --print-uris nghttp2=1.71.0-1
'http://deb.debian.org/debian/pool/main/n/nghttp2/nghttp2_1.71.0-1.dsc' nghttp2_1.71.0-1.dsc 2734 SHA256:c01eccf3d94d692fa936fffbd31ed4bd25b6fd05e62ee547aa9a51d0eda787c7
'http://deb.debian.org/debian/pool/main/n/nghttp2/nghttp2_1.71.0.orig.tar.gz' nghttp2_1.71.0.orig.tar.gz 3092496 SHA256:0cdd35ecec77919b4b7b245f87fe8d2216e3d62da854eb0838c594ff058042fc
'http://deb.debian.org/debian/pool/main/n/nghttp2/nghttp2_1.71.0.orig.tar.gz.asc' nghttp2_1.71.0.orig.tar.gz.asc 833 SHA256:baaae289f1e91f8ab644aef4b34d52dd7e46dde155efb9927e16d1908163b00d
'http://deb.debian.org/debian/pool/main/n/nghttp2/nghttp2_1.71.0-1.debian.tar.xz' nghttp2_1.71.0-1.debian.tar.xz 15064 SHA256:2c2617d10b4e51ee804f4ac2dd4500bf00636793735a7e3010ce63e737c32b25
```

Other potentially useful URLs:

- https://sources.debian.net/src/nghttp2/1.71.0-1/ (for browsing the source)
- https://sources.debian.net/src/nghttp2/1.71.0-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/nghttp2/1.71.0-1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `nghttp3=1.17.0-1`

Binary Packages:

- `libnghttp3-9:amd64=1.17.0-1`

Licenses: (parsed from: `/usr/share/doc/libnghttp3-9/copyright`)

- `FSFAP`
- `FSFUL`
- `FSFULLR`
- `GPL-2`
- `GPL-2+ with Autoconf generic exception`
- `GPL-2+ with Libtool Exception`
- `GPL-3`
- `GPL-3+`
- `GPL-3+ with Autoconf generic exception`
- `MIT`

Source:

```console
$ apt-get source -qq --print-uris nghttp3=1.17.0-1
'http://deb.debian.org/debian/pool/main/n/nghttp3/nghttp3_1.17.0-1.dsc' nghttp3_1.17.0-1.dsc 1612 SHA256:1c8501bc0c6e172294c3182cb6108a5ac75b1f9b2dff7bd59cbfa2868472f781
'http://deb.debian.org/debian/pool/main/n/nghttp3/nghttp3_1.17.0.orig.tar.xz' nghttp3_1.17.0.orig.tar.xz 410916 SHA256:e8b798272b9282045cb83577dcf7bd7fcd22bb3a43aec0eb1a24f675b4cef0b8
'http://deb.debian.org/debian/pool/main/n/nghttp3/nghttp3_1.17.0.orig.tar.xz.asc' nghttp3_1.17.0.orig.tar.xz.asc 833 SHA256:37232c626d2c77ceffc8dfb02edc612635c7b73beb455f5f985e50bc52fe7aea
'http://deb.debian.org/debian/pool/main/n/nghttp3/nghttp3_1.17.0-1.debian.tar.xz' nghttp3_1.17.0-1.debian.tar.xz 8904 SHA256:436f5a40de284d76e8dbfe22e7cbd3fd9dafdfe1a6a404c9f37f7d197b64b3b0
```

Other potentially useful URLs:

- https://sources.debian.net/src/nghttp3/1.17.0-1/ (for browsing the source)
- https://sources.debian.net/src/nghttp3/1.17.0-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/nghttp3/1.17.0-1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `ngtcp2=1.24.0-1`

Binary Packages:

- `libngtcp2-16:amd64=1.24.0-1`
- `libngtcp2-crypto-ossl0:amd64=1.24.0-1`

Licenses: (parsed from: `/usr/share/doc/libngtcp2-16/copyright`, `/usr/share/doc/libngtcp2-crypto-ossl0/copyright`)

- `FSFAP`
- `FSFUL`
- `FSFULLR`
- `GPL-2`
- `GPL-2+ with Autoconf generic exception`
- `GPL-2+ with Libtool Exception`
- `GPL-3`
- `GPL-3+ with Autoconf Macro's Exception`
- `GPL-3+ with Autoconf generic exception`
- `ISC`
- `MIT`

Source:

```console
$ apt-get source -qq --print-uris ngtcp2=1.24.0-1
'http://deb.debian.org/debian/pool/main/n/ngtcp2/ngtcp2_1.24.0-1.dsc' ngtcp2_1.24.0-1.dsc 1994 SHA256:c56d5e581d72e38173b9be02d69bca295653dbd24d24020534ce8790e04aa50c
'http://deb.debian.org/debian/pool/main/n/ngtcp2/ngtcp2_1.24.0.orig.tar.xz' ngtcp2_1.24.0.orig.tar.xz 702424 SHA256:7fa5ec2be0f0cbed8bc4ec89c0787dfa9d8ce678f1ed9477c52f30eb1a591207
'http://deb.debian.org/debian/pool/main/n/ngtcp2/ngtcp2_1.24.0.orig.tar.xz.asc' ngtcp2_1.24.0.orig.tar.xz.asc 833 SHA256:b9a8a3812723380e6fe45f79998d6ababdd399702191be09bc80c641cc37d466
'http://deb.debian.org/debian/pool/main/n/ngtcp2/ngtcp2_1.24.0-1.debian.tar.xz' ngtcp2_1.24.0-1.debian.tar.xz 12028 SHA256:3cb0672f931ac47d2f043250fcba4656d6ef9a4a926042426356acb489888062
```

Other potentially useful URLs:

- https://sources.debian.net/src/ngtcp2/1.24.0-1/ (for browsing the source)
- https://sources.debian.net/src/ngtcp2/1.24.0-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/ngtcp2/1.24.0-1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `nlme=3.1.173-1`

Binary Packages:

- `r-cran-nlme=3.1.173-1`

Licenses: (parsed from: `/usr/share/doc/r-cran-nlme/copyright`)

- `GPL`
- `GPL `

Source:

```console
$ apt-get source -qq --print-uris nlme=3.1.173-1
'http://deb.debian.org/debian/pool/main/n/nlme/nlme_3.1.173-1.dsc' nlme_3.1.173-1.dsc 1840 SHA256:aba80da0bd8688ec8e667d8f4211653020b97876633e09139c322ef5080cd680
'http://deb.debian.org/debian/pool/main/n/nlme/nlme_3.1.173.orig.tar.gz' nlme_3.1.173.orig.tar.gz 866023 SHA256:e3f1c40f28c5344c21238360ceb5fdd006253c6e95e59d1a02a244f0fd0c7827
'http://deb.debian.org/debian/pool/main/n/nlme/nlme_3.1.173-1.debian.tar.xz' nlme_3.1.173-1.debian.tar.xz 7472 SHA256:03d9c204a295cc2b7ce3902ebd5d361362b96501cee7850a104843dc45490e59
```

Other potentially useful URLs:

- https://sources.debian.net/src/nlme/3.1.173-1/ (for browsing the source)
- https://sources.debian.net/src/nlme/3.1.173-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/nlme/3.1.173-1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `openblas=0.3.34+ds-2`

Binary Packages:

- `libopenblas0-pthread:amd64=0.3.34+ds-2`

Licenses: (parsed from: `/usr/share/doc/libopenblas0-pthread/copyright`)

- `Apache-2.0`
- `BSD-2-clause`
- `BSD-2-clause-openblas`
- `BSD-2-clause-texas`
- `BSD-3-clause`
- `BSD-3-clause-clear`
- `public-domain`

Source:

```console
$ apt-get source -qq --print-uris openblas=0.3.34+ds-2
'http://deb.debian.org/debian/pool/main/o/openblas/openblas_0.3.34%2bds-2.dsc' openblas_0.3.34+ds-2.dsc 4655 SHA256:051e46be01dcf50b8f482bec9783ccfe7fd231b6fac118bf22556f568865da02
'http://deb.debian.org/debian/pool/main/o/openblas/openblas_0.3.34%2bds.orig.tar.xz' openblas_0.3.34+ds.orig.tar.xz 2450976 SHA256:031220660e58d0afd3344a379e47ba68c6e082cb9c8a104755e8cf0af7d0da7d
'http://deb.debian.org/debian/pool/main/o/openblas/openblas_0.3.34%2bds-2.debian.tar.xz' openblas_0.3.34+ds-2.debian.tar.xz 26264 SHA256:6eb31735c9ba2e7b5eb68b7d2d9b03ab2863b26560f432f1930498c50cf43d89
```

Other potentially useful URLs:

- https://sources.debian.net/src/openblas/0.3.34+ds-2/ (for browsing the source)
- https://sources.debian.net/src/openblas/0.3.34+ds-2/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/openblas/0.3.34+ds-2/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `openldap=2.6.14+dfsg-2`

Binary Packages:

- `libldap2:amd64=2.6.14+dfsg-2+b1`

Licenses: (parsed from: `/usr/share/doc/libldap2/copyright`)

- `BSD-3-clause`
- `BSD-3-clause-California`
- `BSD-3-clause-variant`
- `BSD-4-clause-California`
- `Beerware`
- `Expat`
- `Expat-ISC`
- `Expat-UNM`
- `F5`
- `FSF-unlimited`
- `GPL-2`
- `GPL-2+`
- `GPL-2+ with Autoconf exception`
- `GPL-2+ with Libtool exception`
- `GPL-3`
- `GPL-3+`
- `GPL-3+ with Autoconf exception`
- `GPL-3+ with Libtool exception`
- `JCG`
- `MIT-XC`
- `NeoSoft-permissive`
- `OpenLDAP-2.8`
- `UMich`
- `public-domain`

Source:

```console
$ apt-get source -qq --print-uris openldap=2.6.14+dfsg-2
'http://deb.debian.org/debian/pool/main/o/openldap/openldap_2.6.14%2bdfsg-2.dsc' openldap_2.6.14+dfsg-2.dsc 3413 SHA256:3d110ed9ef9110c297e475f9b01f54c9703d375fd2767935717e72f2d241ac40
'http://deb.debian.org/debian/pool/main/o/openldap/openldap_2.6.14%2bdfsg.orig.tar.xz' openldap_2.6.14+dfsg.orig.tar.xz 3803392 SHA256:f8e1b8ed7343667b124ecf872bf9f1f38cf36da65f652d77d95ce6995f39a131
'http://deb.debian.org/debian/pool/main/o/openldap/openldap_2.6.14%2bdfsg-2.debian.tar.xz' openldap_2.6.14+dfsg-2.debian.tar.xz 175912 SHA256:b4c0a5f29516ffba66553f53b9b3fb62253a2b79c7f5dbcc44c5ec34303ae610
```

Other potentially useful URLs:

- https://sources.debian.net/src/openldap/2.6.14+dfsg-2/ (for browsing the source)
- https://sources.debian.net/src/openldap/2.6.14+dfsg-2/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/openldap/2.6.14+dfsg-2/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `openssl=3.6.5-2`

Binary Packages:

- `libssl3t64:amd64=3.6.5-2`
- `openssl=3.6.5-2`
- `openssl-provider-legacy=3.6.5-2`

Licenses: (parsed from: `/usr/share/doc/libssl3t64/copyright`, `/usr/share/doc/openssl/copyright`, `/usr/share/doc/openssl-provider-legacy/copyright`)

- `Apache-2.0`
- `Artistic`
- `GPL-1`
- `GPL-1+`

Source:

```console
$ apt-get source -qq --print-uris openssl=3.6.5-2
'http://deb.debian.org/debian/pool/main/o/openssl/openssl_3.6.5-2.dsc' openssl_3.6.5-2.dsc 2675 SHA256:4c75315319a56d14455a50f25c891675b1d0b559f8af02def00bba1fb6738ab6
'http://deb.debian.org/debian/pool/main/o/openssl/openssl_3.6.5.orig.tar.gz' openssl_3.6.5.orig.tar.gz 55078161 SHA256:a2157c2830efdec3788939b00c9b0638306d3f0bbb76dc4832ee503bb397df98
'http://deb.debian.org/debian/pool/main/o/openssl/openssl_3.6.5.orig.tar.gz.asc' openssl_3.6.5.orig.tar.gz.asc 931 SHA256:85b3e373c1e1f94f6f043a4774377d04e752549c33c0f84b9f417a78b90c2372
'http://deb.debian.org/debian/pool/main/o/openssl/openssl_3.6.5-2.debian.tar.xz' openssl_3.6.5-2.debian.tar.xz 68444 SHA256:33fa0da4b104fbfb953c95cf2bf6d99a535595a86b98de12202b53504eb45742
```

Other potentially useful URLs:

- https://sources.debian.net/src/openssl/3.6.5-2/ (for browsing the source)
- https://sources.debian.net/src/openssl/3.6.5-2/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/openssl/3.6.5-2/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `p11-kit=0.26.6-2`

Binary Packages:

- `libp11-kit0:amd64=0.26.6-2`

Licenses: (parsed from: `/usr/share/doc/libp11-kit0/copyright`)

- `Apache-2.0`
- `BSD-3-clause`
- `FSFAP`
- `FSFULLR`
- `GPL-2+ with Autoconf-data exception`
- `GPL-3+ with Autoconf-data exception`
- `ISC`
- `LGPL-2.1`
- `LGPL-2.1+`
- `UNKNOWN`
- `X11`
- `customFSFULLRWD`

Source:

```console
$ apt-get source -qq --print-uris p11-kit=0.26.6-2
'http://deb.debian.org/debian/pool/main/p/p11-kit/p11-kit_0.26.6-2.dsc' p11-kit_0.26.6-2.dsc 2541 SHA256:ed1a6a84a3648d1fab6683505ecc644897ea5d002d1321ef4156c8c665e879e0
'http://deb.debian.org/debian/pool/main/p/p11-kit/p11-kit_0.26.6.orig.tar.xz' p11-kit_0.26.6.orig.tar.xz 1150004 SHA256:5fda95dc89964af32dbd8e01b139c166717cf96c4fee3d601bcd60bdb23d23c6
'http://deb.debian.org/debian/pool/main/p/p11-kit/p11-kit_0.26.6.orig.tar.xz.asc' p11-kit_0.26.6.orig.tar.xz.asc 228 SHA256:fabf07dda83eb05b1bb576be05e3b6c4603a58003f1e6ff621ae6330a231f1da
'http://deb.debian.org/debian/pool/main/p/p11-kit/p11-kit_0.26.6-2.debian.tar.xz' p11-kit_0.26.6-2.debian.tar.xz 24760 SHA256:a5b07892fb0c939ebfcb499ea3e8377550b0fd10237f63108113ea7cd977a85e
```

Other potentially useful URLs:

- https://sources.debian.net/src/p11-kit/0.26.6-2/ (for browsing the source)
- https://sources.debian.net/src/p11-kit/0.26.6-2/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/p11-kit/0.26.6-2/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `pam=1.7.0-8`

Binary Packages:

- `libpam-modules:amd64=1.7.0-8`
- `libpam-modules-bin=1.7.0-8`
- `libpam-runtime=1.7.0-8`
- `libpam0g:amd64=1.7.0-8`

Licenses: (parsed from: `/usr/share/doc/libpam-modules/copyright`, `/usr/share/doc/libpam-modules-bin/copyright`, `/usr/share/doc/libpam-runtime/copyright`, `/usr/share/doc/libpam0g/copyright`)

- `BSD-3-clause`
- `BSD-tcp_wrappers`
- `Beerware`
- `GPL`
- `GPL-1`
- `GPL-2`
- `GPL-2+`
- `GPL-3`
- `GPL-3+ with Bison exception`
- `LGPL-2`
- `LGPL-2+`
- `public-domain`

Source:

```console
$ apt-get source -qq --print-uris pam=1.7.0-8
'http://deb.debian.org/debian/pool/main/p/pam/pam_1.7.0-8.dsc' pam_1.7.0-8.dsc 2282 SHA256:4bc591c59c32411cc73ac9c1b62278a2bc1a8e960333fefae46f9c8a0ce365a9
'http://deb.debian.org/debian/pool/main/p/pam/pam_1.7.0.orig.tar.xz' pam_1.7.0.orig.tar.xz 507824 SHA256:57dcd7a6b966ecd5bbd95e1d11173734691e16b68692fa59661cdae9b13b1697
'http://deb.debian.org/debian/pool/main/p/pam/pam_1.7.0.orig.tar.xz.asc' pam_1.7.0.orig.tar.xz.asc 801 SHA256:7a8ea18ec7d9dd1f8cbf9055c32128cbca8241aa63e9fea44d56ce6f0e15e441
'http://deb.debian.org/debian/pool/main/p/pam/pam_1.7.0-8.debian.tar.xz' pam_1.7.0-8.debian.tar.xz 144168 SHA256:646da1f17bec967f46ff1fae6890ed3b3b35fe4fb3342e17d9db9ebeb0b6c171
```

Other potentially useful URLs:

- https://sources.debian.net/src/pam/1.7.0-8/ (for browsing the source)
- https://sources.debian.net/src/pam/1.7.0-8/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/pam/1.7.0-8/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `pango1.0=1.58.3-1`

Binary Packages:

- `libpango-1.0-0:amd64=1.58.3-1`
- `libpangocairo-1.0-0:amd64=1.58.3-1`
- `libpangoft2-1.0-0:amd64=1.58.3-1`

Licenses: (parsed from: `/usr/share/doc/libpango-1.0-0/copyright`, `/usr/share/doc/libpangocairo-1.0-0/copyright`, `/usr/share/doc/libpangoft2-1.0-0/copyright`)

- `Apache-2`
- `Apache-2.0`
- `Bitstream-Vera`
- `Chromium-BSD-style`
- `Example`
- `ICU`
- `LGPL-2`
- `LGPL-2+`
- `LGPL-2.1`
- `LGPL-2.1+`
- `OFL-1.1`
- `TCL`
- `Unicode`

Source:

```console
$ apt-get source -qq --print-uris pango1.0=1.58.3-1
'http://deb.debian.org/debian/pool/main/p/pango1.0/pango1.0_1.58.3-1.dsc' pango1.0_1.58.3-1.dsc 3667 SHA256:eaffc69c17c8cc6a1232ba7ae211b1558673680f62d70b71f79d9b03c0102dac
'http://deb.debian.org/debian/pool/main/p/pango1.0/pango1.0_1.58.3.orig.tar.xz' pango1.0_1.58.3.orig.tar.xz 1920456 SHA256:bab2411e28bfa926997be9846761ca67f6eb333f57d3bd6ef27fc576f9a38aac
'http://deb.debian.org/debian/pool/main/p/pango1.0/pango1.0_1.58.3-1.debian.tar.xz' pango1.0_1.58.3-1.debian.tar.xz 44060 SHA256:5632f759f7ef8a52624dba8252bb687d0e33de499298e9d1b828944495b6d400
```

Other potentially useful URLs:

- https://sources.debian.net/src/pango1.0/1.58.3-1/ (for browsing the source)
- https://sources.debian.net/src/pango1.0/1.58.3-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/pango1.0/1.58.3-1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `patch=2.8.1-1`

Binary Packages:

- `patch=2.8.1-1`

Licenses: (parsed from: `/usr/share/doc/patch/copyright`)

- `GPL-3`
- `GPL-3+`

Source:

```console
$ apt-get source -qq --print-uris patch=2.8.1-1
'http://deb.debian.org/debian/pool/main/p/patch/patch_2.8.1-1.dsc' patch_2.8.1-1.dsc 1944 SHA256:09bf073fb35ecf53e3e6aca40446250e59d2839c642b03e9229cc53127c49e24
'http://deb.debian.org/debian/pool/main/p/patch/patch_2.8.1.orig.tar.xz' patch_2.8.1.orig.tar.xz 940364 SHA256:3240c7959c5347c8ed347e3c4201c0337bf4240d5cf09d68889e58eeaba30e17
'http://deb.debian.org/debian/pool/main/p/patch/patch_2.8.1.orig.tar.xz.asc' patch_2.8.1.orig.tar.xz.asc 833 SHA256:79a50400369ed5df1bd2624035b00be9da78386edea241b27491d224cb1b9ce4
'http://deb.debian.org/debian/pool/main/p/patch/patch_2.8.1-1.debian.tar.xz' patch_2.8.1-1.debian.tar.xz 11992 SHA256:98a2ab4634f6e6315bb2b586b12c037ff39a99cbd2818b0c6246a6e288f1b31e
```

Other potentially useful URLs:

- https://sources.debian.net/src/patch/2.8.1-1/ (for browsing the source)
- https://sources.debian.net/src/patch/2.8.1-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/patch/2.8.1-1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `pcre2=10.49-1`

Binary Packages:

- `libpcre2-16-0:amd64=10.49-1`
- `libpcre2-32-0:amd64=10.49-1`
- `libpcre2-8-0:amd64=10.49-1`
- `libpcre2-dev:amd64=10.49-1`
- `libpcre2-posix3:amd64=10.49-1`

Licenses: (parsed from: `/usr/share/doc/libpcre2-16-0/copyright`, `/usr/share/doc/libpcre2-32-0/copyright`, `/usr/share/doc/libpcre2-8-0/copyright`, `/usr/share/doc/libpcre2-dev/copyright`, `/usr/share/doc/libpcre2-posix3/copyright`)

- `BSD-2-clause`
- `BSD-3-clause`
- `BSD-3-clause-Cambridge with BINARY LIBRARY-LIKE PACKAGES exception`
- `X11`
- `public-domain`

Source:

```console
$ apt-get source -qq --print-uris pcre2=10.49-1
'http://deb.debian.org/debian/pool/main/p/pcre2/pcre2_10.49-1.dsc' pcre2_10.49-1.dsc 2329 SHA256:ee0e710c30253d2d3a5e4bc62cc89870a42c6c4dbf3d18e4f63f09b7969535f4
'http://deb.debian.org/debian/pool/main/p/pcre2/pcre2_10.49.orig.tar.gz' pcre2_10.49.orig.tar.gz 2880625 SHA256:929f0b20e62879252a15886b06c89f1edef61a363cbd5826fb041080a5e557ae
'http://deb.debian.org/debian/pool/main/p/pcre2/pcre2_10.49-1.diff.gz' pcre2_10.49-1.diff.gz 7926 SHA256:fc71349984d3559982c813d4e1d50d8c8399319bf4134450b7107270e80efcee
```

Other potentially useful URLs:

- https://sources.debian.net/src/pcre2/10.49-1/ (for browsing the source)
- https://sources.debian.net/src/pcre2/10.49-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/pcre2/10.49-1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `perl=5.44.0-3`

Binary Packages:

- `libperl5.44:amd64=5.44.0-3`
- `perl=5.44.0-3`
- `perl-base=5.44.0-3`
- `perl-modules-5.44=5.44.0-3`

Licenses: (parsed from: `/usr/share/doc/libperl5.44/copyright`, `/usr/share/doc/perl/copyright`, `/usr/share/doc/perl-base/copyright`, `/usr/share/doc/perl-modules-5.44/copyright`)

- `Artistic`
- `Artistic,`
- `Artistic-dist`
- `BSD-3-clause`
- `BSD-3-clause-GENERIC`
- `BSD-3-clause-with-weird-numbering`
- `BSD-4-clause-POWERDOG`
- `BZIP`
- `CC0-1.0`
- `DONT-CHANGE-THE-GPL`
- `DRAND48`
- `Expat`
- `FSFAP`
- `GPL-1`
- `GPL-1+`
- `GPL-2`
- `GPL-2+`
- `GPL-3+-WITH-BISON-EXCEPTION`
- `REGCOMP`
- `REGCOMP,`
- `SDBM-PUBLIC-DOMAIN`
- `TEXT-TABS`
- `Unicode`
- `ZLIB`

Source:

```console
$ apt-get source -qq --print-uris perl=5.44.0-3
'http://deb.debian.org/debian/pool/main/p/perl/perl_5.44.0-3.dsc' perl_5.44.0-3.dsc 2348 SHA256:df4fdacf23cea0addec16a37a0b89c0e062cc43776d3a0adf3423f17304964ad
'http://deb.debian.org/debian/pool/main/p/perl/perl_5.44.0.orig-regen-configure.tar.xz' perl_5.44.0.orig-regen-configure.tar.xz 422344 SHA256:82e0dcddac1dd15c4078c969628533f587a31f4e229824763cbd84ab4db628e1
'http://deb.debian.org/debian/pool/main/p/perl/perl_5.44.0.orig.tar.xz' perl_5.44.0.orig.tar.xz 14919940 SHA256:505cf43912e9480495c344c70260452e32aa2a73c546a026b3f100053b23ce91
'http://deb.debian.org/debian/pool/main/p/perl/perl_5.44.0-3.debian.tar.xz' perl_5.44.0-3.debian.tar.xz 166852 SHA256:7a528eb9cce10b08c98825aef8cda7b48a8f9c2f84d5117b804c351d0d4ce16d
```

Other potentially useful URLs:

- https://sources.debian.net/src/perl/5.44.0-3/ (for browsing the source)
- https://sources.debian.net/src/perl/5.44.0-3/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/perl/5.44.0-3/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `pixman=0.46.4-1`

Binary Packages:

- `libpixman-1-0:amd64=0.46.4-1+b2`

Licenses: (parsed from: `/usr/share/doc/libpixman-1-0/copyright`)

- `Expat`

Source:

```console
$ apt-get source -qq --print-uris pixman=0.46.4-1
'http://deb.debian.org/debian/pool/main/p/pixman/pixman_0.46.4-1.dsc' pixman_0.46.4-1.dsc 2019 SHA256:cb83e2f57bff31103db1d6248cacf07862cf060fcbd651b03bdd4cafb61df62c
'http://deb.debian.org/debian/pool/main/p/pixman/pixman_0.46.4.orig.tar.gz' pixman_0.46.4.orig.tar.gz 827198 SHA256:d09c44ebc3bd5bee7021c79f922fe8fb2fb57f7320f55e97ff9914d2346a591c
'http://deb.debian.org/debian/pool/main/p/pixman/pixman_0.46.4-1.diff.gz' pixman_0.46.4-1.diff.gz 9639 SHA256:6e642aa9ca3c9e36d66ac3680a7b63daa73991f8e04429be45841109ddd996b4
```

Other potentially useful URLs:

- https://sources.debian.net/src/pixman/0.46.4-1/ (for browsing the source)
- https://sources.debian.net/src/pixman/0.46.4-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/pixman/0.46.4-1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `pkgconf=2.5.1-4`

Binary Packages:

- `libpkgconf7:amd64=2.5.1-4`
- `pkgconf:amd64=2.5.1-4`
- `pkgconf-bin=2.5.1-4`

Licenses: (parsed from: `/usr/share/doc/libpkgconf7/copyright`, `/usr/share/doc/pkgconf/copyright`, `/usr/share/doc/pkgconf-bin/copyright`)

- `BSD-2`
- `BSD-4`
- `GPL-2`
- `GPL-2+`
- `ISC`
- `X11`

Source:

```console
$ apt-get source -qq --print-uris pkgconf=2.5.1-4
'http://deb.debian.org/debian/pool/main/p/pkgconf/pkgconf_2.5.1-4.dsc' pkgconf_2.5.1-4.dsc 1772 SHA256:8c5d2e4fed77764804cd20309bb9f8589bb39b52d215e3318e2e2c0dffd7982f
'http://deb.debian.org/debian/pool/main/p/pkgconf/pkgconf_2.5.1.orig.tar.xz' pkgconf_2.5.1.orig.tar.xz 328064 SHA256:cd05c9589b9f86ecf044c10a2269822bc9eb001eced2582cfffd658b0a50c243
'http://deb.debian.org/debian/pool/main/p/pkgconf/pkgconf_2.5.1-4.debian.tar.xz' pkgconf_2.5.1-4.debian.tar.xz 11116 SHA256:8bcd8fcbcfaceeb7ae2519247dfab0b4f422b56782b48060ec39085abc93eeef
```

Other potentially useful URLs:

- https://sources.debian.net/src/pkgconf/2.5.1-4/ (for browsing the source)
- https://sources.debian.net/src/pkgconf/2.5.1-4/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/pkgconf/2.5.1-4/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `procps=2:4.0.8-1.1`

Binary Packages:

- `libproc2-1:amd64=2:4.0.8-1.1`
- `procps=2:4.0.8-1.1`

Licenses: (parsed from: `/usr/share/doc/libproc2-1/copyright`, `/usr/share/doc/procps/copyright`)

- `GPL-2`
- `GPL-2.0+`
- `LGPL-2`
- `LGPL-2.0+`
- `LGPL-2.1`
- `LGPL-2.1+`

Source:

```console
$ apt-get source -qq --print-uris procps=2:4.0.8-1.1
'http://deb.debian.org/debian/pool/main/p/procps/procps_4.0.8-1.1.dsc' procps_4.0.8-1.1.dsc 2404 SHA256:41e55bd67524a2c81727e017967a6bb541cfd141c45c3004b881eca3d7c97edf
'http://deb.debian.org/debian/pool/main/p/procps/procps_4.0.8.orig.tar.xz' procps_4.0.8.orig.tar.xz 1636484 SHA256:1e557516b0f6e5272eb477df5520086958c72c127eae3e0c8d93084fa8a61933
'http://deb.debian.org/debian/pool/main/p/procps/procps_4.0.8-1.1.debian.tar.xz' procps_4.0.8-1.1.debian.tar.xz 30824 SHA256:796ab50201fee5862dc5dd2d001d4a1dbc19c8faa23aed2952a90e467477e098
```

Other potentially useful URLs:

- https://sources.debian.net/src/procps/2:4.0.8-1.1/ (for browsing the source)
- https://sources.debian.net/src/procps/2:4.0.8-1.1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/procps/2:4.0.8-1.1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `r-base=4.6.2-3`

Binary Packages:

- `r-base=4.6.2-3`
- `r-base-core=4.6.2-3`
- `r-base-dev=4.6.2-3`
- `r-recommended=4.6.2-3`

Licenses: (parsed from: `/usr/share/doc/r-base/copyright`, `/usr/share/doc/r-base-core/copyright`, `/usr/share/doc/r-base-dev/copyright`, `/usr/share/doc/r-recommended/copyright`)

- `Artistic`
- `GPL-2`
- `GPL-3`
- `LGPL-2`
- `LGPL-2.1`
- `LGPL-3`

Source:

```console
$ apt-get source -qq --print-uris r-base=4.6.2-3
'http://deb.debian.org/debian/pool/main/r/r-base/r-base_4.6.2-3.dsc' r-base_4.6.2-3.dsc 2848 SHA256:ea194b25b9b3132c1da22a5fe1aa8955924537d903dc1440f5e52d21bebd8e44
'http://deb.debian.org/debian/pool/main/r/r-base/r-base_4.6.2.orig.tar.xz' r-base_4.6.2.orig.tar.xz 29950564 SHA256:558d569edc9eeb96a104347495200c544df5fab3679c1410e4ad358044829644
'http://deb.debian.org/debian/pool/main/r/r-base/r-base_4.6.2-3.debian.tar.xz' r-base_4.6.2-3.debian.tar.xz 108020 SHA256:9bb1822cf7706a499cac623f72ac3edf1f989b32aa404577792cee5ab07286bc
```

Other potentially useful URLs:

- https://sources.debian.net/src/r-base/4.6.2-3/ (for browsing the source)
- https://sources.debian.net/src/r-base/4.6.2-3/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/r-base/4.6.2-3/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `r-cran-class=7.3-24-1`

Binary Packages:

- `r-cran-class=7.3-24-1`

Licenses: (parsed from: `/usr/share/doc/r-cran-class/copyright`)

- `GPL-2`
- `GPL-2 | GPL-3`

Source:

```console
$ apt-get source -qq --print-uris r-cran-class=7.3-24-1
'http://deb.debian.org/debian/pool/main/r/r-cran-class/r-cran-class_7.3-24-1.dsc' r-cran-class_7.3-24-1.dsc 1873 SHA256:d73073255e534da3155af7117b2dc9d282bc29ede8640bfb9c16cb462840894a
'http://deb.debian.org/debian/pool/main/r/r-cran-class/r-cran-class_7.3-24.orig.tar.gz' r-cran-class_7.3-24.orig.tar.gz 22115 SHA256:e8c66e57e3f4214ced6fff135a0d9b55f7bd7d6c947b219063de57b275c507e1
'http://deb.debian.org/debian/pool/main/r/r-cran-class/r-cran-class_7.3-24-1.debian.tar.xz' r-cran-class_7.3-24-1.debian.tar.xz 3344 SHA256:4f733eb08da819de9a9082bdb27a46ae3ef5cec3e1a3a14ba59991ad682b96e1
```

Other potentially useful URLs:

- https://sources.debian.net/src/r-cran-class/7.3-24-1/ (for browsing the source)
- https://sources.debian.net/src/r-cran-class/7.3-24-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/r-cran-class/7.3-24-1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `r-cran-docopt=0.7.2-1`

Binary Packages:

- `r-cran-docopt=0.7.2-1`

Licenses: (parsed from: `/usr/share/doc/r-cran-docopt/copyright`)

- `MIT`

Source:

```console
$ apt-get source -qq --print-uris r-cran-docopt=0.7.2-1
'http://deb.debian.org/debian/pool/main/r/r-cran-docopt/r-cran-docopt_0.7.2-1.dsc' r-cran-docopt_0.7.2-1.dsc 2142 SHA256:2f8d1a7b44361100ef65dc6749d47df13b6c54333907bf95b9148bfad758bcdc
'http://deb.debian.org/debian/pool/main/r/r-cran-docopt/r-cran-docopt_0.7.2.orig.tar.gz' r-cran-docopt_0.7.2.orig.tar.gz 29467 SHA256:783692117346074cc8860cc16f7e8b328b05fd040e5c206a869ee351e704e917
'http://deb.debian.org/debian/pool/main/r/r-cran-docopt/r-cran-docopt_0.7.2-1.debian.tar.xz' r-cran-docopt_0.7.2-1.debian.tar.xz 2604 SHA256:5b80dcbfc23e42562446c16d8da55f1f8450da12cd5f6f365b71ae81bbd018be
```

Other potentially useful URLs:

- https://sources.debian.net/src/r-cran-docopt/0.7.2-1/ (for browsing the source)
- https://sources.debian.net/src/r-cran-docopt/0.7.2-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/r-cran-docopt/0.7.2-1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `r-cran-mass=7.3-66-1`

Binary Packages:

- `r-cran-mass=7.3-66-1`

Licenses: (parsed from: `/usr/share/doc/r-cran-mass/copyright`)

- `GPL-2`
- `GPL-2 | GPL-3`

Source:

```console
$ apt-get source -qq --print-uris r-cran-mass=7.3-66-1
'http://deb.debian.org/debian/pool/main/r/r-cran-mass/r-cran-mass_7.3-66-1.dsc' r-cran-mass_7.3-66-1.dsc 1851 SHA256:bf2fe4818afcd9ef15cb77a27e7e6d1e5b822701fa4d7fe51402c78cd598ccb1
'http://deb.debian.org/debian/pool/main/r/r-cran-mass/r-cran-mass_7.3-66.orig.tar.gz' r-cran-mass_7.3-66.orig.tar.gz 510345 SHA256:59c619c70bfca653f1c74aef880e69405daefd0134e716a1862ecc5334b4e155
'http://deb.debian.org/debian/pool/main/r/r-cran-mass/r-cran-mass_7.3-66-1.debian.tar.xz' r-cran-mass_7.3-66-1.debian.tar.xz 6708 SHA256:6a0887758347679af97c98cd5963243a64ab3edada61ac525e20e9057de07e63
```

Other potentially useful URLs:

- https://sources.debian.net/src/r-cran-mass/7.3-66-1/ (for browsing the source)
- https://sources.debian.net/src/r-cran-mass/7.3-66-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/r-cran-mass/7.3-66-1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `r-cran-nnet=7.3-21-1`

Binary Packages:

- `r-cran-nnet=7.3-21-1`

Licenses: (parsed from: `/usr/share/doc/r-cran-nnet/copyright`)

- `GPL-2`
- `GPL-2 | GPL-3`

Source:

```console
$ apt-get source -qq --print-uris r-cran-nnet=7.3-21-1
'http://deb.debian.org/debian/pool/main/r/r-cran-nnet/r-cran-nnet_7.3-21-1.dsc' r-cran-nnet_7.3-21-1.dsc 1848 SHA256:3dfe0f6d6f6b0b6f45e59d9d55cc20cea55ee2174546c091dd6b666065bc32d3
'http://deb.debian.org/debian/pool/main/r/r-cran-nnet/r-cran-nnet_7.3-21.orig.tar.gz' r-cran-nnet_7.3-21.orig.tar.gz 31369 SHA256:c3914e2b8fd2cc2df7afb60cfa106070fc43cd5b60f877f3790303fc6513895b
'http://deb.debian.org/debian/pool/main/r/r-cran-nnet/r-cran-nnet_7.3-21-1.debian.tar.xz' r-cran-nnet_7.3-21-1.debian.tar.xz 3384 SHA256:16846c00116b48695e65943fa7b42e424ee30c1f892ab7362e6bda1da16bc1f0
```

Other potentially useful URLs:

- https://sources.debian.net/src/r-cran-nnet/7.3-21-1/ (for browsing the source)
- https://sources.debian.net/src/r-cran-nnet/7.3-21-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/r-cran-nnet/7.3-21-1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `r-cran-spatial=7.3-19-1`

Binary Packages:

- `r-cran-spatial=7.3-19-1`

Licenses: (parsed from: `/usr/share/doc/r-cran-spatial/copyright`)

- `GPL-2`
- `GPL-2 | GPL-3`

Source:

```console
$ apt-get source -qq --print-uris r-cran-spatial=7.3-19-1
'http://deb.debian.org/debian/pool/main/r/r-cran-spatial/r-cran-spatial_7.3-19-1.dsc' r-cran-spatial_7.3-19-1.dsc 1884 SHA256:68e07c0c571302ae7a25692e8a7db1abd442a798cab5005ea82e0c79ce46e704
'http://deb.debian.org/debian/pool/main/r/r-cran-spatial/r-cran-spatial_7.3-19.orig.tar.gz' r-cran-spatial_7.3-19.orig.tar.gz 47656 SHA256:6d9d26a64709d7da453ba3b31df8c9e9dbee64fd1b3097e45d1509ad26a9b9dc
'http://deb.debian.org/debian/pool/main/r/r-cran-spatial/r-cran-spatial_7.3-19-1.debian.tar.xz' r-cran-spatial_7.3-19-1.debian.tar.xz 3404 SHA256:3a5a9a446d755b2407517ff18d2b87cb325c1053be8ba668a784bd9baa41f54e
```

Other potentially useful URLs:

- https://sources.debian.net/src/r-cran-spatial/7.3-19-1/ (for browsing the source)
- https://sources.debian.net/src/r-cran-spatial/7.3-19-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/r-cran-spatial/7.3-19-1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `readline=8.3-5`

Binary Packages:

- `libreadline-dev:amd64=8.3-5`
- `libreadline8t64:amd64=8.3-5`
- `readline-common=8.3-5`

Licenses: (parsed from: `/usr/share/doc/libreadline-dev/copyright`, `/usr/share/doc/libreadline8t64/copyright`, `/usr/share/doc/readline-common/copyright`)

- `GFDL`
- `GFDL-NIV-1.3+`
- `GPL-2`
- `GPL-2+`
- `GPL-3`
- `GPL-3+`
- `ISC-no-attribution`

Source:

```console
$ apt-get source -qq --print-uris readline=8.3-5
'http://deb.debian.org/debian/pool/main/r/readline/readline_8.3-5.dsc' readline_8.3-5.dsc 2957 SHA256:421e5c86e5cd2355dcaea075f1cdc63f5c6308a5af89b9d6fbe52a2c41e90b83
'http://deb.debian.org/debian/pool/main/r/readline/readline_8.3.orig.tar.gz' readline_8.3.orig.tar.gz 3419642 SHA256:fe5383204467828cd495ee8d1d3c037a7eba1389c22bc6a041f627976f9061cc
'http://deb.debian.org/debian/pool/main/r/readline/readline_8.3-5.debian.tar.xz' readline_8.3-5.debian.tar.xz 30080 SHA256:ea8d7ffc1c9a6babd6e8c1754209118832700a177b6488f45423eac12fe56cbd
```

Other potentially useful URLs:

- https://sources.debian.net/src/readline/8.3-5/ (for browsing the source)
- https://sources.debian.net/src/readline/8.3-5/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/readline/8.3-5/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `rmatrix=1.7-8-1`

Binary Packages:

- `r-cran-matrix=1.7-8-1`

Licenses: (parsed from: `/usr/share/doc/r-cran-matrix/copyright`)

- `GPL-2`
- `GPL-2+`
- `LGPL-2.1`

Source:

```console
$ apt-get source -qq --print-uris rmatrix=1.7-8-1
'http://deb.debian.org/debian/pool/main/r/rmatrix/rmatrix_1.7-8-1.dsc' rmatrix_1.7-8-1.dsc 1860 SHA256:700e6493a12d2de45a5e59a5c647d2f457c34ba44f146de38df76581b309124a
'http://deb.debian.org/debian/pool/main/r/rmatrix/rmatrix_1.7-8.orig.tar.gz' rmatrix_1.7-8.orig.tar.gz 2544206 SHA256:82a17061f396b2bb624ac068a486567292ca9fc4a04b860f0ac319028e6fc8c4
'http://deb.debian.org/debian/pool/main/r/rmatrix/rmatrix_1.7-8-1.debian.tar.xz' rmatrix_1.7-8-1.debian.tar.xz 6192 SHA256:8be23bfdd48815753c23a393f21fdeda7dccdbf32edea3d0d0d2a115c4f09376
```

Other potentially useful URLs:

- https://sources.debian.net/src/rmatrix/1.7-8-1/ (for browsing the source)
- https://sources.debian.net/src/rmatrix/1.7-8-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/rmatrix/1.7-8-1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `rpart=4.1.27-1`

Binary Packages:

- `r-cran-rpart=4.1.27-1`

Licenses: (parsed from: `/usr/share/doc/r-cran-rpart/copyright`)

- `GPL-2`
- `GPL-2+ | license included below`

Source:

```console
$ apt-get source -qq --print-uris rpart=4.1.27-1
'http://deb.debian.org/debian/pool/main/r/rpart/rpart_4.1.27-1.dsc' rpart_4.1.27-1.dsc 1843 SHA256:369c402553cd2fb0f8bd8ef30efc5241707b23529f62977f88c56e334816ef94
'http://deb.debian.org/debian/pool/main/r/rpart/rpart_4.1.27.orig.tar.gz' rpart_4.1.27.orig.tar.gz 623943 SHA256:3183552d74f02749a70e2b989591c561ca0f7c146034f415748acc8480ca4050
'http://deb.debian.org/debian/pool/main/r/rpart/rpart_4.1.27-1.debian.tar.xz' rpart_4.1.27-1.debian.tar.xz 4476 SHA256:b57a3352e571e257f68aa0f8a369cfe08bf0a6db62404544e3e6bb3ed4bb3319
```

Other potentially useful URLs:

- https://sources.debian.net/src/rpart/4.1.27-1/ (for browsing the source)
- https://sources.debian.net/src/rpart/4.1.27-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/rpart/4.1.27-1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `rust-sequoia-sqv=1.5.0-1`

Binary Packages:

- `sqv=1.5.0-1`

Licenses: (parsed from: `/usr/share/doc/sqv/copyright`)

- `LGPL-2`
- `LGPL-2.0-or-later`

Source:

```console
$ apt-get source -qq --print-uris rust-sequoia-sqv=1.5.0-1
'http://deb.debian.org/debian/pool/main/r/rust-sequoia-sqv/rust-sequoia-sqv_1.5.0-1.dsc' rust-sequoia-sqv_1.5.0-1.dsc 2654 SHA256:8b39a83ae522f9cedc2512607657300a3a322342a680aedb891f7c1299951bc4
'http://deb.debian.org/debian/pool/main/r/rust-sequoia-sqv/rust-sequoia-sqv_1.5.0.orig.tar.gz' rust-sequoia-sqv_1.5.0.orig.tar.gz 363694 SHA256:d4eb1f22746894dd654a8fa50576200d047f0de0e1ae2a361d7ebe263d351bc8
'http://deb.debian.org/debian/pool/main/r/rust-sequoia-sqv/rust-sequoia-sqv_1.5.0-1.debian.tar.xz' rust-sequoia-sqv_1.5.0-1.debian.tar.xz 4176 SHA256:d7e40d43d7dad90a4865cb200498510eb7f5c175a2fba91dd444872d0cc4f2a1
```

Other potentially useful URLs:

- https://sources.debian.net/src/rust-sequoia-sqv/1.5.0-1/ (for browsing the source)
- https://sources.debian.net/src/rust-sequoia-sqv/1.5.0-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/rust-sequoia-sqv/1.5.0-1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `sed=4.9-3`

Binary Packages:

- `sed=4.9-3`

Licenses: (parsed from: `/usr/share/doc/sed/copyright`)

- `BSD-4-clause-UC`
- `BSL-1`
- `GFDL-1.3`
- `GFDL-NIV-1.3+`
- `GPL-3`
- `GPL-3+`
- `ISC`
- `X11`
- `pcre`

Source:

```console
$ apt-get source -qq --print-uris sed=4.9-3
'http://deb.debian.org/debian/pool/main/s/sed/sed_4.9-3.dsc' sed_4.9-3.dsc 1860 SHA256:2d12b031a4f677470645b7be2c37e73aa74dd3d09f4dd50d70194f95087a20dc
'http://deb.debian.org/debian/pool/main/s/sed/sed_4.9.orig.tar.xz' sed_4.9.orig.tar.xz 1397092 SHA256:6e226b732e1cd739464ad6862bd1a1aba42d7982922da7a53519631d24975181
'http://deb.debian.org/debian/pool/main/s/sed/sed_4.9-3.debian.tar.xz' sed_4.9-3.debian.tar.xz 63196 SHA256:1104b995e0b29019598a1ca7de729c21ed1eb9d670998131c4f597243fa0ebdb
```

Other potentially useful URLs:

- https://sources.debian.net/src/sed/4.9-3/ (for browsing the source)
- https://sources.debian.net/src/sed/4.9-3/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/sed/4.9-3/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `sensible-utils=0.0.26`

Binary Packages:

- `sensible-utils=0.0.26`

Licenses: (parsed from: `/usr/share/doc/sensible-utils/copyright`)

- `All-permissive`
- `GPL-2`
- `GPL-2+`
- `configure`
- `installsh`

Source:

```console
$ apt-get source -qq --print-uris sensible-utils=0.0.26
'http://deb.debian.org/debian/pool/main/s/sensible-utils/sensible-utils_0.0.26.dsc' sensible-utils_0.0.26.dsc 1706 SHA256:ca691944ce867871cdc216dd142d66315523773646740cd2801cab85da5bcec5
'http://deb.debian.org/debian/pool/main/s/sensible-utils/sensible-utils_0.0.26.tar.xz' sensible-utils_0.0.26.tar.xz 76736 SHA256:46adb7a12d32a9323b29711bc6470628fcc0f94f1748fe5bae4729df50531f68
```

Other potentially useful URLs:

- https://sources.debian.net/src/sensible-utils/0.0.26/ (for browsing the source)
- https://sources.debian.net/src/sensible-utils/0.0.26/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/sensible-utils/0.0.26/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `shadow=1:4.20.4-1`

Binary Packages:

- `login.defs=1:4.20.4-1`
- `passwd=1:4.20.4-1`

Licenses: (parsed from: `/usr/share/doc/login.defs/copyright`, `/usr/share/doc/passwd/copyright`)

- `BSD-3-clause`
- `GPL-1`
- `GPL-2`
- `GPL-2+`

**WARNING:** unable to find source (`apt-get source` failed or returned no results)!  
This is *usually* due to a new package version being released and the old version being removed.

The source package *may* still be available for download from:

- http://snapshot.debian.org/package/shadow/1:4.20.4-1/


### `dpkg` source package: `survival=3.8-13-1`

Binary Packages:

- `r-cran-survival=3.8-13-1`

Licenses: (parsed from: `/usr/share/doc/r-cran-survival/copyright`)

- `GPL-2`

Source:

```console
$ apt-get source -qq --print-uris survival=3.8-13-1
'http://deb.debian.org/debian/pool/main/s/survival/survival_3.8-13-1.dsc' survival_3.8-13-1.dsc 1868 SHA256:8bb9e6cf97ea36cb9e5902d99b55aa5441e8cb091b033c07cde35cbcfdb8400c
'http://deb.debian.org/debian/pool/main/s/survival/survival_3.8-13.orig.tar.gz' survival_3.8-13.orig.tar.gz 8460405 SHA256:c3a3781103abd8296bea42a7295852f2f4a5a1e10819ca5096ed01797ad040de
'http://deb.debian.org/debian/pool/main/s/survival/survival_3.8-13-1.debian.tar.xz' survival_3.8-13-1.debian.tar.xz 6456 SHA256:ffa25da7e6ae11c26004738494c3d0d936dc40f5f307651c4d3e79831c2e4d3e
```

Other potentially useful URLs:

- https://sources.debian.net/src/survival/3.8-13-1/ (for browsing the source)
- https://sources.debian.net/src/survival/3.8-13-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/survival/3.8-13-1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `systemd=262.2-1`

Binary Packages:

- `libsystemd0:amd64=262.2-1`
- `libudev1:amd64=262.2-1`

Licenses: (parsed from: `/usr/share/doc/libsystemd0/copyright`, `/usr/share/doc/libudev1/copyright`)

- `BSD-3-Clause`
- `CC0-1.0`
- `Expat`
- `GPL-2`
- `GPL-2 with Linux-syscall-note exception`
- `GPL-2+`
- `LGPL-2`
- `LGPL-2.0+`
- `LGPL-2.1`
- `LGPL-2.1+`
- `MIT-0`
- `Unlicense`
- `public-domain`

Source:

```console
$ apt-get source -qq --print-uris systemd=262.2-1
'http://deb.debian.org/debian/pool/main/s/systemd/systemd_262.2-1.dsc' systemd_262.2-1.dsc 9260 SHA256:dbdf4c8a2592662c9505b0e0fa0364ed0391c0b0c3892098fbbf6b89212942c1
'http://deb.debian.org/debian/pool/main/s/systemd/systemd_262.2.orig.tar.gz' systemd_262.2.orig.tar.gz 19150313 SHA256:116432ee9dce9bfef4c7da7963c6de41899ab44197f2876ee99545707a5c7c1f
'http://deb.debian.org/debian/pool/main/s/systemd/systemd_262.2-1.debian.tar.xz' systemd_262.2-1.debian.tar.xz 190460 SHA256:035551c3588266eb9c14100d7086d7be428fdef393b88c015f4a0c4ec6eb20dc
```

Other potentially useful URLs:

- https://sources.debian.net/src/systemd/262.2-1/ (for browsing the source)
- https://sources.debian.net/src/systemd/262.2-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/systemd/262.2-1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `sysvinit=3.18-2.1`

Binary Packages:

- `sysvinit-utils=3.18-2.1`

Licenses: (parsed from: `/usr/share/doc/sysvinit-utils/copyright`)

- `GPL-2`
- `GPL-2.0`
- `GPL-2.0+`
- `LGPL-2.1`
- `LGPL-2.1+`

Source:

```console
$ apt-get source -qq --print-uris sysvinit=3.18-2.1
'http://deb.debian.org/debian/pool/main/s/sysvinit/sysvinit_3.18-2.1.dsc' sysvinit_3.18-2.1.dsc 2412 SHA256:b70106fd33e1013165d731f302f1a7bafffcae396ed5c922ba128c86086d8b78
'http://deb.debian.org/debian/pool/main/s/sysvinit/sysvinit_3.18.orig.tar.gz' sysvinit_3.18.orig.tar.gz 512421 SHA256:be9fdd55f2c1d1469a1f9d69e9d6abf47a2c0003df987b72605c653e92e5bb14
'http://deb.debian.org/debian/pool/main/s/sysvinit/sysvinit_3.18-2.1.debian.tar.xz' sysvinit_3.18-2.1.debian.tar.xz 123084 SHA256:697190d7b13ac61321d1db603a1f3454b3353b86791e8c057210e01d337b26dd
```

Other potentially useful URLs:

- https://sources.debian.net/src/sysvinit/3.18-2.1/ (for browsing the source)
- https://sources.debian.net/src/sysvinit/3.18-2.1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/sysvinit/3.18-2.1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `tar=1.35+dfsg-7`

Binary Packages:

- `tar=1.35+dfsg-7`

Licenses: (parsed from: `/usr/share/doc/tar/copyright`)

- `GPL-2`
- `GPL-2+`
- `GPL-3`
- `GPL-3+`
- `GPL-3+ with Bison exception`
- `LGPL-2.1`
- `LGPL-2.1+`
- `LGPL-3`
- `LGPL-3+`

Source:

```console
$ apt-get source -qq --print-uris tar=1.35+dfsg-7
'http://deb.debian.org/debian/pool/main/t/tar/tar_1.35%2bdfsg-7.dsc' tar_1.35+dfsg-7.dsc 2122 SHA256:176a432a9c1e12c9510d48e351259322314899f24d1d38e2893980dc4309af1a
'http://deb.debian.org/debian/pool/main/t/tar/tar_1.35%2bdfsg.orig.tar.xz' tar_1.35+dfsg.orig.tar.xz 2111608 SHA256:9ae57e981c1e73c0eebc2b26c9b0c4497fe310ef1d516ea430efb5470b71f7a8
'http://deb.debian.org/debian/pool/main/t/tar/tar_1.35%2bdfsg-7.debian.tar.xz' tar_1.35+dfsg-7.debian.tar.xz 23664 SHA256:e845ab26529288840f28e25e7024db1850fad4cd82f0c946639e22b22ad476ff
```

Other potentially useful URLs:

- https://sources.debian.net/src/tar/1.35+dfsg-7/ (for browsing the source)
- https://sources.debian.net/src/tar/1.35+dfsg-7/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/tar/1.35+dfsg-7/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `tcl8.6=8.6.18+dfsg-2`

Binary Packages:

- `libtcl8.6:amd64=8.6.18+dfsg-2`

**WARNING:** unable to detect licenses! (package likely not compliant with DEP-5)  
If source is available (seen below), check the contents of `debian/copyright` within it.


Source:

```console
$ apt-get source -qq --print-uris tcl8.6=8.6.18+dfsg-2
'http://deb.debian.org/debian/pool/main/t/tcl8.6/tcl8.6_8.6.18%2bdfsg-2.dsc' tcl8.6_8.6.18+dfsg-2.dsc 2104 SHA256:4dc6d31045a88d2a5cdee1c7016fbf3cb493654dd7a52a4b39138be1f594ae38
'http://deb.debian.org/debian/pool/main/t/tcl8.6/tcl8.6_8.6.18%2bdfsg.orig.tar.gz' tcl8.6_8.6.18+dfsg.orig.tar.gz 7040989 SHA256:615a2c2e06d2931b4ff2b035d40d6fc51ba5b81f41ff15943c67d98e01edb201
'http://deb.debian.org/debian/pool/main/t/tcl8.6/tcl8.6_8.6.18%2bdfsg-2.debian.tar.xz' tcl8.6_8.6.18+dfsg-2.debian.tar.xz 14640 SHA256:3917011bf04029d32a71649ec3afe9f57c9224603a42e6fdbbc85b50260c84a6
```

Other potentially useful URLs:

- https://sources.debian.net/src/tcl8.6/8.6.18+dfsg-2/ (for browsing the source)
- https://sources.debian.net/src/tcl8.6/8.6.18+dfsg-2/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/tcl8.6/8.6.18+dfsg-2/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `tex-gyre=20180621-8`

Binary Packages:

- `fonts-texgyre=20180621-8`

Licenses: (parsed from: `/usr/share/doc/fonts-texgyre/copyright`)

- `Apache-2.0`
- `DejaVu-License`
- `GPL-2`
- `GPL-2+`
- `GUST-Font-License`

Source:

```console
$ apt-get source -qq --print-uris tex-gyre=20180621-8
'http://deb.debian.org/debian/pool/main/t/tex-gyre/tex-gyre_20180621-8.dsc' tex-gyre_20180621-8.dsc 1648 SHA256:aed17cae9a7e7316a1b5f368c69acd48a2c50583b680354fa5bb99920f20f001
'http://deb.debian.org/debian/pool/main/t/tex-gyre/tex-gyre_20180621.orig.tar.gz' tex-gyre_20180621.orig.tar.gz 24033627 SHA256:fe6b0f8ca6890d4a369f36c3b45bc30470069701a2f59042178ad5933fc9cdb8
'http://deb.debian.org/debian/pool/main/t/tex-gyre/tex-gyre_20180621-8.debian.tar.xz' tex-gyre_20180621-8.debian.tar.xz 12128 SHA256:157dfb985e3f62c6935909057c20b421ef66bc098154d333816ca9cee8dddd42
```

Other potentially useful URLs:

- https://sources.debian.net/src/tex-gyre/20180621-8/ (for browsing the source)
- https://sources.debian.net/src/tex-gyre/20180621-8/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/tex-gyre/20180621-8/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `tiff=4.7.2-1`

Binary Packages:

- `libtiff6:amd64=4.7.2-1`

Licenses: (parsed from: `/usr/share/doc/libtiff6/copyright`)

- `Hylafax`

Source:

```console
$ apt-get source -qq --print-uris tiff=4.7.2-1
'http://deb.debian.org/debian/pool/main/t/tiff/tiff_4.7.2-1.dsc' tiff_4.7.2-1.dsc 2262 SHA256:26ce045ca8ffdb562ff2978834f79f067a552e95276deba1dc686aaffd580ad3
'http://deb.debian.org/debian/pool/main/t/tiff/tiff_4.7.2.orig.tar.bz2' tiff_4.7.2.orig.tar.bz2 2250440 SHA256:c5086d8f7c5ba51ca98241f24a8bd1cb66218c399077aeccbf6a236cf3152acc
'http://deb.debian.org/debian/pool/main/t/tiff/tiff_4.7.2-1.debian.tar.xz' tiff_4.7.2-1.debian.tar.xz 22532 SHA256:7b71ad0b032022ec533171cad96c7823845d3c09254f1c073f03853801ca1c80
```

Other potentially useful URLs:

- https://sources.debian.net/src/tiff/4.7.2-1/ (for browsing the source)
- https://sources.debian.net/src/tiff/4.7.2-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/tiff/4.7.2-1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `tk8.6=8.6.18-3`

Binary Packages:

- `libtk8.6:amd64=8.6.18-3`

**WARNING:** unable to detect licenses! (package likely not compliant with DEP-5)  
If source is available (seen below), check the contents of `debian/copyright` within it.


Source:

```console
$ apt-get source -qq --print-uris tk8.6=8.6.18-3
'http://deb.debian.org/debian/pool/main/t/tk8.6/tk8.6_8.6.18-3.dsc' tk8.6_8.6.18-3.dsc 2134 SHA256:c75231d2a0e716d7db5d2adaa2b866c9b4d74d60bf5514c8dfd7337b5bbb3b47
'http://deb.debian.org/debian/pool/main/t/tk8.6/tk8.6_8.6.18.orig.tar.gz' tk8.6_8.6.18.orig.tar.gz 4600288 SHA256:95cd528a80f5e4bdb557af9b14a7197d6860793a3894e25e7c9fad2ed05d4c3c
'http://deb.debian.org/debian/pool/main/t/tk8.6/tk8.6_8.6.18-3.debian.tar.xz' tk8.6_8.6.18-3.debian.tar.xz 10976 SHA256:da96be0774981e5c5a901dd4a1da1d8f80ea86b9f297d23ac59a447afd908354
```

Other potentially useful URLs:

- https://sources.debian.net/src/tk8.6/8.6.18-3/ (for browsing the source)
- https://sources.debian.net/src/tk8.6/8.6.18-3/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/tk8.6/8.6.18-3/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `tzdata=2026f-1`

Binary Packages:

- `tzdata=2026f-1`

Licenses: (parsed from: `/usr/share/doc/tzdata/copyright`)

- `public-domain`

Source:

```console
$ apt-get source -qq --print-uris tzdata=2026f-1
'http://deb.debian.org/debian/pool/main/t/tzdata/tzdata_2026f-1.dsc' tzdata_2026f-1.dsc 2434 SHA256:bb94b5f5b3c4828d2a63f5fbba39eb974d78a866d3f02dbe1a236385911fdf18
'http://deb.debian.org/debian/pool/main/t/tzdata/tzdata_2026f.orig.tar.gz' tzdata_2026f.orig.tar.gz 483310 SHA256:01b4a91cec5167ed48c11e8ab78f2048cead78ce94b0cafcad0ae8c5a3044d3d
'http://deb.debian.org/debian/pool/main/t/tzdata/tzdata_2026f.orig.tar.gz.asc' tzdata_2026f.orig.tar.gz.asc 833 SHA256:21d673c017910cf47e392e2e8e23a855ed22456da16a9a26ae714bd1e723255d
'http://deb.debian.org/debian/pool/main/t/tzdata/tzdata_2026f-1.debian.tar.xz' tzdata_2026f-1.debian.tar.xz 130168 SHA256:e68cef9c59139d77e7703f2a45179e6491dc6e1ed1f5085188ad265a768fc251
```

Other potentially useful URLs:

- https://sources.debian.net/src/tzdata/2026f-1/ (for browsing the source)
- https://sources.debian.net/src/tzdata/2026f-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/tzdata/2026f-1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `ucf=3.0056`

Binary Packages:

- `ucf=3.0056`

Licenses: (parsed from: `/usr/share/doc/ucf/copyright`)

- `GPL-2`
- `GPL-2+`

Source:

```console
$ apt-get source -qq --print-uris ucf=3.0056
'http://deb.debian.org/debian/pool/main/u/ucf/ucf_3.0056.dsc' ucf_3.0056.dsc 1595 SHA256:376a11e617a67691ca373be166d3ecb8ba975ee0823c5620c579349b01cf8452
'http://deb.debian.org/debian/pool/main/u/ucf/ucf_3.0056.tar.xz' ucf_3.0056.tar.xz 81856 SHA256:872a87e72f8b3133ac8897a708e9533bc27df92586c3731d57ef4f4cdd50a07c
```

Other potentially useful URLs:

- https://sources.debian.net/src/ucf/3.0056/ (for browsing the source)
- https://sources.debian.net/src/ucf/3.0056/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/ucf/3.0056/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `unzip=6.0-32`

Binary Packages:

- `unzip=6.0-32`

**WARNING:** unable to detect licenses! (package likely not compliant with DEP-5)  
If source is available (seen below), check the contents of `debian/copyright` within it.


Source:

```console
$ apt-get source -qq --print-uris unzip=6.0-32
'http://deb.debian.org/debian/pool/main/u/unzip/unzip_6.0-32.dsc' unzip_6.0-32.dsc 1463 SHA256:2b72a6840459c06bf82fe5dcef45cc79eee8a955cf083f1487b1f1f34733d038
'http://deb.debian.org/debian/pool/main/u/unzip/unzip_6.0.orig.tar.gz' unzip_6.0.orig.tar.gz 1376845 SHA256:036d96991646d0449ed0aa952e4fbe21b476ce994abc276e49d30e686708bd37
'http://deb.debian.org/debian/pool/main/u/unzip/unzip_6.0-32.debian.tar.xz' unzip_6.0-32.debian.tar.xz 27728 SHA256:b84bd393d0ff68740a013b9f82d4538cefaa6f293ae2741c143d0feff2a136f4
```

Other potentially useful URLs:

- https://sources.debian.net/src/unzip/6.0-32/ (for browsing the source)
- https://sources.debian.net/src/unzip/6.0-32/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/unzip/6.0-32/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `util-linux=2.42.4-1`

Binary Packages:

- `bsdutils=1:2.42.4-1`
- `libblkid1:amd64=2.42.4-1`
- `libmount1:amd64=2.42.4-1`
- `libsmartcols1:amd64=2.42.4-1`
- `libuuid1:amd64=2.42.4-1`
- `login=1:4.16.0-2+really2.42.4-1`
- `mount=2.42.4-1`
- `util-linux=2.42.4-1`

Licenses: (parsed from: `/usr/share/doc/bsdutils/copyright`, `/usr/share/doc/libblkid1/copyright`, `/usr/share/doc/libmount1/copyright`, `/usr/share/doc/libsmartcols1/copyright`, `/usr/share/doc/libuuid1/copyright`, `/usr/share/doc/login/copyright`, `/usr/share/doc/mount/copyright`, `/usr/share/doc/util-linux/copyright`)

- `BSD-2-clause`
- `BSD-3-clause`
- `BSD-4-clause`
- `BSLA`
- `Expat`
- `GPL-2`
- `GPL-2+`
- `GPL-3`
- `GPL-3+`
- `ISC`
- `LGPL`
- `LGPL-2`
- `LGPL-2+`
- `LGPL-2.1`
- `LGPL-2.1+`
- `LGPL-3`
- `LGPL-3+`
- `public-domain`

Source:

```console
$ apt-get source -qq --print-uris util-linux=2.42.4-1
'http://deb.debian.org/debian/pool/main/u/util-linux/util-linux_2.42.4-1.dsc' util-linux_2.42.4-1.dsc 4719 SHA256:23501bc9fe62d130aaebc7d75eb9c3c8d0f7284075d1dae743a2889d15d8b692
'http://deb.debian.org/debian/pool/main/u/util-linux/util-linux_2.42.4.orig.tar.xz' util-linux_2.42.4.orig.tar.xz 10729748 SHA256:fbd62a100ab7bb8746ba0661255c3c48185b1e9021507c624da01fbc696330ec
'http://deb.debian.org/debian/pool/main/u/util-linux/util-linux_2.42.4-1.debian.tar.xz' util-linux_2.42.4-1.debian.tar.xz 102552 SHA256:a00f3ceaff58a4e2d1591c620ee5d7c8bcd435fd2cbd86db604d7b6c8e19b8c9
```

Other potentially useful URLs:

- https://sources.debian.net/src/util-linux/2.42.4-1/ (for browsing the source)
- https://sources.debian.net/src/util-linux/2.42.4-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/util-linux/2.42.4-1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `vim=2:9.2.0858-1`

Binary Packages:

- `vim-common=2:9.2.0858-1`
- `vim-tiny=2:9.2.0858-1+b1`

Licenses: (parsed from: `/usr/share/doc/vim-common/copyright`, `/usr/share/doc/vim-tiny/copyright`)

- `Apache`
- `Apache-2.0`
- `Artistic`
- `Artistic-1`
- `BSD-2-clause`
- `BSD-3-clause`
- `Compaq`
- `EDL-1`
- `Expat`
- `GPL-1`
- `GPL-1+`
- `GPL-2`
- `GPL-2+`
- `GPL-3`
- `GPL-3+`
- `HPND-sell`
- `ISC`
- `LGPL-2.1`
- `LGPL-2.1+`
- `OPL-1+`
- `UC`
- `Unlicense`
- `Vim`
- `Vim-Regexp`
- `X11`
- `XPM`
- `public-domain`

Source:

```console
$ apt-get source -qq --print-uris vim=2:9.2.0858-1
'http://deb.debian.org/debian/pool/main/v/vim/vim_9.2.0858-1.dsc' vim_9.2.0858-1.dsc 3194 SHA256:e033352db5074393d840118b1adcf10d3ebaf0b317b5788c5afa8cbf0257c89c
'http://deb.debian.org/debian/pool/main/v/vim/vim_9.2.0858.orig.tar.xz' vim_9.2.0858.orig.tar.xz 13370780 SHA256:6467695560a7a13dd2298584711f7d75623b2211f8ff7b663b16a492762791cf
'http://deb.debian.org/debian/pool/main/v/vim/vim_9.2.0858-1.debian.tar.xz' vim_9.2.0858-1.debian.tar.xz 163240 SHA256:04464987510e4dd7ff4c2c4b7103a5f46c0f5a2783216642ca8e7ac430e2278a
```

Other potentially useful URLs:

- https://sources.debian.net/src/vim/2:9.2.0858-1/ (for browsing the source)
- https://sources.debian.net/src/vim/2:9.2.0858-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/vim/2:9.2.0858-1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `wget=1.25.0-3`

Binary Packages:

- `wget=1.25.0-3`

Licenses: (parsed from: `/usr/share/doc/wget/copyright`)

- `GFDL-1.2`
- `GPL-3`

Source:

```console
$ apt-get source -qq --print-uris wget=1.25.0-3
'http://deb.debian.org/debian/pool/main/w/wget/wget_1.25.0-3.dsc' wget_1.25.0-3.dsc 2032 SHA256:d031f731bdae0a5a5ab77a56531b21557f6e3875c523cd50b633b35354b0e2c4
'http://deb.debian.org/debian/pool/main/w/wget/wget_1.25.0.orig.tar.gz' wget_1.25.0.orig.tar.gz 5263736 SHA256:766e48423e79359ea31e41db9e5c289675947a7fcf2efdcedb726ac9d0da3784
'http://deb.debian.org/debian/pool/main/w/wget/wget_1.25.0-3.debian.tar.xz' wget_1.25.0-3.debian.tar.xz 29248 SHA256:e06c0a278de51507b08080e2fd1ad2cb069b77c45ef8475fc3975d68b0105c73
```

Other potentially useful URLs:

- https://sources.debian.net/src/wget/1.25.0-3/ (for browsing the source)
- https://sources.debian.net/src/wget/1.25.0-3/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/wget/1.25.0-3/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `xauth=1:1.1.2-1.1`

Binary Packages:

- `xauth=1:1.1.2-1.1`

**WARNING:** unable to detect licenses! (package likely not compliant with DEP-5)  
If source is available (seen below), check the contents of `debian/copyright` within it.


Source:

```console
$ apt-get source -qq --print-uris xauth=1:1.1.2-1.1
'http://deb.debian.org/debian/pool/main/x/xauth/xauth_1.1.2-1.1.dsc' xauth_1.1.2-1.1.dsc 1828 SHA256:042ec790bd830c17bf1fe195d292f4eed29f0e095db1fb4e5156008ddda2ddd1
'http://deb.debian.org/debian/pool/main/x/xauth/xauth_1.1.2.orig.tar.gz' xauth_1.1.2.orig.tar.gz 214621 SHA256:84d27a1023d8da524c134f424b312e53cb96e08871f96868aa20316bfcbbc054
'http://deb.debian.org/debian/pool/main/x/xauth/xauth_1.1.2-1.1.diff.gz' xauth_1.1.2-1.1.diff.gz 18218 SHA256:763c20707faf0ba512294c83dcb2df4541e37eeb53eb596af608b0188de5243e
```

Other potentially useful URLs:

- https://sources.debian.net/src/xauth/1:1.1.2-1.1/ (for browsing the source)
- https://sources.debian.net/src/xauth/1:1.1.2-1.1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/xauth/1:1.1.2-1.1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `xdg-utils=1.2.1-2`

Binary Packages:

- `xdg-utils=1.2.1-2`

Licenses: (parsed from: `/usr/share/doc/xdg-utils/copyright`)

- `Expat`

Source:

```console
$ apt-get source -qq --print-uris xdg-utils=1.2.1-2
'http://deb.debian.org/debian/pool/main/x/xdg-utils/xdg-utils_1.2.1-2.dsc' xdg-utils_1.2.1-2.dsc 2137 SHA256:954ff8314f513926f03677d3ec830b8195eaf7714ba8d80d54547871049d6280
'http://deb.debian.org/debian/pool/main/x/xdg-utils/xdg-utils_1.2.1.orig.tar.gz' xdg-utils_1.2.1.orig.tar.gz 307637 SHA256:f6b648c064464c2636884c05746e80428110a576f8daacf46ef2e554dcfdae75
'http://deb.debian.org/debian/pool/main/x/xdg-utils/xdg-utils_1.2.1-2.debian.tar.xz' xdg-utils_1.2.1-2.debian.tar.xz 13612 SHA256:f288e1abb87d0b8a510776d55c5085e8f30ed6459f3f4a07dd9332a8d1162a98
```

Other potentially useful URLs:

- https://sources.debian.net/src/xdg-utils/1.2.1-2/ (for browsing the source)
- https://sources.debian.net/src/xdg-utils/1.2.1-2/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/xdg-utils/1.2.1-2/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `xft=2.3.6-1`

Binary Packages:

- `libxft2:amd64=2.3.6-1+b5`

**WARNING:** unable to detect licenses! (package likely not compliant with DEP-5)  
If source is available (seen below), check the contents of `debian/copyright` within it.


Source:

```console
$ apt-get source -qq --print-uris xft=2.3.6-1
'http://deb.debian.org/debian/pool/main/x/xft/xft_2.3.6-1.dsc' xft_2.3.6-1.dsc 2006 SHA256:252220495bd12fac30d8f1b1994916beaed9c5149138dcc62e230fee17339530
'http://deb.debian.org/debian/pool/main/x/xft/xft_2.3.6.orig.tar.gz' xft_2.3.6.orig.tar.gz 447498 SHA256:b7e59f69e0bbabe9438088775f7e5a7c16a572e58b11f9722519385d38192df5
'http://deb.debian.org/debian/pool/main/x/xft/xft_2.3.6-1.diff.gz' xft_2.3.6-1.diff.gz 17995 SHA256:9d4c64fc52626134a3f753df88fceaba0cb460bd9b56544f0e42178deca77019
```

Other potentially useful URLs:

- https://sources.debian.net/src/xft/2.3.6-1/ (for browsing the source)
- https://sources.debian.net/src/xft/2.3.6-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/xft/2.3.6-1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `xorg=1:7.7+26`

Binary Packages:

- `x11-common=1:7.7+26`

Licenses: (parsed from: `/usr/share/doc/x11-common/copyright`)

- `GPL`

Source:

```console
$ apt-get source -qq --print-uris xorg=1:7.7+26
'http://deb.debian.org/debian/pool/main/x/xorg/xorg_7.7%2b26.dsc' xorg_7.7+26.dsc 1970 SHA256:435390a010511b741e5c9e9a130baa1fc68f1b5c016ca1d2bb267bf71a59d6c8
'http://deb.debian.org/debian/pool/main/x/xorg/xorg_7.7%2b26.tar.xz' xorg_7.7+26.tar.xz 234356 SHA256:60b5827327f725d0a36965f7443f2c8c3488624b1cffa7127394c0cf0bcbd519
```

Other potentially useful URLs:

- https://sources.debian.net/src/xorg/1:7.7+26/ (for browsing the source)
- https://sources.debian.net/src/xorg/1:7.7+26/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/xorg/1:7.7+26/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `xxhash=0.8.3-2`

Binary Packages:

- `libxxhash0:amd64=0.8.3-2+b2`

Licenses: (parsed from: `/usr/share/doc/libxxhash0/copyright`)

- `BSD-2-clause`
- `GPL-2`
- `GPL-2+`

Source:

```console
$ apt-get source -qq --print-uris xxhash=0.8.3-2
'http://deb.debian.org/debian/pool/main/x/xxhash/xxhash_0.8.3-2.dsc' xxhash_0.8.3-2.dsc 1969 SHA256:9d1f7aaace7871fbdb8775d756c6eaca84e6ad5d8e9c6ac465b7e0adc06ff90c
'http://deb.debian.org/debian/pool/main/x/xxhash/xxhash_0.8.3.orig.tar.gz' xxhash_0.8.3.orig.tar.gz 1147630 SHA256:aae608dfe8213dfd05d909a57718ef82f30722c392344583d3f39050c7f29a80
'http://deb.debian.org/debian/pool/main/x/xxhash/xxhash_0.8.3-2.debian.tar.xz' xxhash_0.8.3-2.debian.tar.xz 5144 SHA256:13824bfb2b2367225dfe3090d0ae050614f1c470a47db7232a2e9d4b2b14ad31
```

Other potentially useful URLs:

- https://sources.debian.net/src/xxhash/0.8.3-2/ (for browsing the source)
- https://sources.debian.net/src/xxhash/0.8.3-2/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/xxhash/0.8.3-2/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `xz-utils=5.8.5-2`

Binary Packages:

- `liblzma-dev:amd64=5.8.5-2`
- `liblzma5:amd64=5.8.5-2`
- `xz-utils=5.8.5-2`

Licenses: (parsed from: `/usr/share/doc/liblzma-dev/copyright`, `/usr/share/doc/liblzma5/copyright`, `/usr/share/doc/xz-utils/copyright`)

- `0BSD`
- `FSFUL`
- `FSFULLR`
- `GPL-2`
- `GPL-2+`
- `GPL-3`
- `GPL-3.0-or-later-WITH-Autoconf-exception-macro`
- `LGPL-2.1`
- `LGPL-2.1+`
- `PD`
- `PD-debian`
- `none`
- `permissive-nowarranty`

Source:

```console
$ apt-get source -qq --print-uris xz-utils=5.8.5-2
'http://deb.debian.org/debian/pool/main/x/xz-utils/xz-utils_5.8.5-2.dsc' xz-utils_5.8.5-2.dsc 2454 SHA256:c4557d45c0801e75a108e508d6f5241a729387201f02097fbb3f58464f2fda35
'http://deb.debian.org/debian/pool/main/x/xz-utils/xz-utils_5.8.5.orig.tar.xz' xz-utils_5.8.5.orig.tar.xz 1677716 SHA256:753b33d20371fc0765e202763ef7771000b255fcb0b73951cf8c2baa86be47d2
'http://deb.debian.org/debian/pool/main/x/xz-utils/xz-utils_5.8.5-2.debian.tar.xz' xz-utils_5.8.5-2.debian.tar.xz 27448 SHA256:e355157c83489b466095946b02095dc7cad99c7be267f8efb07fe7b38825d491
```

Other potentially useful URLs:

- https://sources.debian.net/src/xz-utils/5.8.5-2/ (for browsing the source)
- https://sources.debian.net/src/xz-utils/5.8.5-2/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/xz-utils/5.8.5-2/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `zip=3.0-16`

Binary Packages:

- `zip=3.0-16`

**WARNING:** unable to detect licenses! (package likely not compliant with DEP-5)  
If source is available (seen below), check the contents of `debian/copyright` within it.


Source:

```console
$ apt-get source -qq --print-uris zip=3.0-16
'http://deb.debian.org/debian/pool/main/z/zip/zip_3.0-16.dsc' zip_3.0-16.dsc 1439 SHA256:3f7a651a5e38105d56c7c190c4c388308cbab0a5a2ae97a7804a2e9ae37aefe6
'http://deb.debian.org/debian/pool/main/z/zip/zip_3.0.orig.tar.gz' zip_3.0.orig.tar.gz 1118845 SHA256:f0e8bb1f9b7eb0b01285495a2699df3a4b766784c1765a8f1aeedf63c0806369
'http://deb.debian.org/debian/pool/main/z/zip/zip_3.0-16.debian.tar.xz' zip_3.0-16.debian.tar.xz 12512 SHA256:fa79a0226f00f487b290489f62e1cd7f4a338df529a1e413fea4d168b8eee8f7
```

Other potentially useful URLs:

- https://sources.debian.net/src/zip/3.0-16/ (for browsing the source)
- https://sources.debian.net/src/zip/3.0-16/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/zip/3.0-16/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `zlib=1:1.3.dfsg+really1.3.2-4`

Binary Packages:

- `zlib1g:amd64=1:1.3.dfsg+really1.3.2-4`
- `zlib1g-dev:amd64=1:1.3.dfsg+really1.3.2-4`

Licenses: (parsed from: `/usr/share/doc/zlib1g/copyright`, `/usr/share/doc/zlib1g-dev/copyright`)

- `Zlib`

Source:

```console
$ apt-get source -qq --print-uris zlib=1:1.3.dfsg+really1.3.2-4
'http://deb.debian.org/debian/pool/main/z/zlib/zlib_1.3.dfsg%2breally1.3.2-4.dsc' zlib_1.3.dfsg+really1.3.2-4.dsc 3931 SHA256:5735985df9244ebceb03e606342d3d0bf2fd76284f3ccc939a266b43b559a8e1
'http://deb.debian.org/debian/pool/main/z/zlib/zlib_1.3.dfsg%2breally1.3.2.orig.tar.gz' zlib_1.3.dfsg+really1.3.2.orig.tar.gz 1295859 SHA256:7b6903eb019983987b7112eccf90f1703f1c6c0e0cede36564bf611d19ca579d
'http://deb.debian.org/debian/pool/main/z/zlib/zlib_1.3.dfsg%2breally1.3.2-4.debian.tar.xz' zlib_1.3.dfsg+really1.3.2-4.debian.tar.xz 18988 SHA256:ee9db06d87b2d810b9edd8485b8b39433b18eb30d93f9e1d40fe8dbd40eda7a1
```

Other potentially useful URLs:

- https://sources.debian.net/src/zlib/1:1.3.dfsg+really1.3.2-4/ (for browsing the source)
- https://sources.debian.net/src/zlib/1:1.3.dfsg+really1.3.2-4/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/zlib/1:1.3.dfsg+really1.3.2-4/ (for access to the source package after it no longer exists in the archive)
