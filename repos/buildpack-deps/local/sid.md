# `buildpack-deps:sid`

## Docker Metadata

- Image ID: `sha256:ae9dbd382a9cec32120ce695eea05a85bf3b0bce2b08a041ee394e08d118a921`
- Created: `2026-12-19T04:15:15.767634879Z`
- Virtual Size: ~ 996.05 Mb  
  (total size of all layers on-disk)
- Arch: `linux`/`amd64`
- Command: `["bash"]`
- Environment:
  - `PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin`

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

### `dpkg` source package: `apr-util=1.6.6-1`

Binary Packages:

- `libaprutil1t64:amd64=1.6.6-1`

Licenses: (parsed from: `/usr/share/doc/libaprutil1t64/copyright`)

- `Apache-2`
- `Apache-2.0`
- `CC0-1.0`
- `FSFUL`
- `GPL-3+ with AutoConf exception`
- `RSA-MD4`
- `RSA-MD5`
- `beerware`
- `blowfish`
- `testmd4`

Source:

```console
$ apt-get source -qq --print-uris apr-util=1.6.6-1
'http://deb.debian.org/debian/pool/main/a/apr-util/apr-util_1.6.6-1.dsc' apr-util_1.6.6-1.dsc 2893 SHA256:dbbcf25bc4a32d66874cd0925b8ae1d0cf18e830930c66404c6c398bbfa2f26b
'http://deb.debian.org/debian/pool/main/a/apr-util/apr-util_1.6.6.orig.tar.bz2' apr-util_1.6.6.orig.tar.bz2 442523 SHA256:aa77dd25f036731b7246abbfbebe6cc813b42799b62c874bc82bd4e1f90f2918
'http://deb.debian.org/debian/pool/main/a/apr-util/apr-util_1.6.6.orig.tar.bz2.asc' apr-util_1.6.6.orig.tar.bz2.asc 898 SHA256:8c2241aa4b967835a427d590d57ff5086f1db435faf6b4ee76cbed36e7714db8
'http://deb.debian.org/debian/pool/main/a/apr-util/apr-util_1.6.6-1.debian.tar.xz' apr-util_1.6.6-1.debian.tar.xz 37256 SHA256:9582465c31ce41db549b8c2e67ba55b978f023c1fcc7217c7725a239df498a96
```

Other potentially useful URLs:

- https://sources.debian.net/src/apr-util/1.6.6-1/ (for browsing the source)
- https://sources.debian.net/src/apr-util/1.6.6-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/apr-util/1.6.6-1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `apr=1.7.6-3`

Binary Packages:

- `libapr1t64:amd64=1.7.6-3+b1`

Licenses: (parsed from: `/usr/share/doc/libapr1t64/copyright`)

- `Apache-2.0`

Source:

```console
$ apt-get source -qq --print-uris apr=1.7.6-3
'http://deb.debian.org/debian/pool/main/a/apr/apr_1.7.6-3.dsc' apr_1.7.6-3.dsc 2402 SHA256:8a2947b338a2247bc6b58146c57a8d3db3253cffb9a63b62360e164ea4c7a37d
'http://deb.debian.org/debian/pool/main/a/apr/apr_1.7.6.orig.tar.bz2' apr_1.7.6.orig.tar.bz2 899670 SHA256:49030d92d2575da735791b496dc322f3ce5cff9494779ba8cc28c7f46c5deb32
'http://deb.debian.org/debian/pool/main/a/apr/apr_1.7.6.orig.tar.bz2.asc' apr_1.7.6.orig.tar.bz2.asc 898 SHA256:24c2f1ab9c7b9cc9410f44ddd7a659316993685fd9c4f8c4b7bc67eb3e83e331
'http://deb.debian.org/debian/pool/main/a/apr/apr_1.7.6-3.debian.tar.xz' apr_1.7.6-3.debian.tar.xz 42384 SHA256:62e334f0ffc583a3328e28e5749249fdaa56f1ee31208f80b869757192901034
```

Other potentially useful URLs:

- https://sources.debian.net/src/apr/1.7.6-3/ (for browsing the source)
- https://sources.debian.net/src/apr/1.7.6-3/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/apr/1.7.6-3/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `apt=3.3.9`

Binary Packages:

- `apt=3.3.9`
- `libapt-pkg7.0:amd64=3.3.9`

Licenses: (parsed from: `/usr/share/doc/apt/copyright`, `/usr/share/doc/libapt-pkg7.0/copyright`)

- `BSD-3-clause`
- `Expat`
- `GPL-2`
- `GPL-2+`
- `curl`

Source:

```console
$ apt-get source -qq --print-uris apt=3.3.9
'http://deb.debian.org/debian/pool/main/a/apt/apt_3.3.9.dsc' apt_3.3.9.dsc 3176 SHA256:bac7d2774de6a2343d3f659d2b1bc666990dea4332ae3b2f39d2bd6e8b35ae62
'http://deb.debian.org/debian/pool/main/a/apt/apt_3.3.9.tar.xz' apt_3.3.9.tar.xz 2773744 SHA256:8fbdd4b548bbe036655661ba32ddb33387e510d11eb7b75846660489ecfe637e
```

Other potentially useful URLs:

- https://sources.debian.net/src/apt/3.3.9/ (for browsing the source)
- https://sources.debian.net/src/apt/3.3.9/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/apt/3.3.9/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `architecture-properties=0.2.6`

Binary Packages:

- `native-architecture=0.2.6`

Licenses: (parsed from: `/usr/share/doc/native-architecture/copyright`)

- `GPL-2`
- `GPL-2+`

Source:

```console
$ apt-get source -qq --print-uris architecture-properties=0.2.6
'http://deb.debian.org/debian/pool/main/a/architecture-properties/architecture-properties_0.2.6.dsc' architecture-properties_0.2.6.dsc 1803 SHA256:a20b7a40268b8e8cd904ad9c95568c91b7a3ff12612accbb90c8286fd44f11b3
'http://deb.debian.org/debian/pool/main/a/architecture-properties/architecture-properties_0.2.6.tar.xz' architecture-properties_0.2.6.tar.xz 5368 SHA256:cec5cbfc3516fb1d51174bc2d95bb69d2d2c726b25a5c05ab73593a3a5ee20a8
```

Other potentially useful URLs:

- https://sources.debian.net/src/architecture-properties/0.2.6/ (for browsing the source)
- https://sources.debian.net/src/architecture-properties/0.2.6/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/architecture-properties/0.2.6/ (for access to the source package after it no longer exists in the archive)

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

### `dpkg` source package: `audit=1:4.2.2-1`

Binary Packages:

- `libaudit-common=1:4.2.2-1`
- `libaudit1:amd64=1:4.2.2-1`

Licenses: (parsed from: `/usr/share/doc/libaudit-common/copyright`, `/usr/share/doc/libaudit1/copyright`)

- `GPL-2`
- `LGPL-2.1`

Source:

```console
$ apt-get source -qq --print-uris audit=1:4.2.2-1
'http://deb.debian.org/debian/pool/main/a/audit/audit_4.2.2-1.dsc' audit_4.2.2-1.dsc 2596 SHA256:2003c0c0dc743f5a8c3b461ad599ae673d52b93e312c037679f469df5400ff70
'http://deb.debian.org/debian/pool/main/a/audit/audit_4.2.2.orig.tar.gz' audit_4.2.2.orig.tar.gz 789359 SHA256:b9bd1f374fb9c1413a0f2e8638d7dfb1e4287963ad60edacabcd5dc084248554
'http://deb.debian.org/debian/pool/main/a/audit/audit_4.2.2-1.debian.tar.xz' audit_4.2.2-1.debian.tar.xz 25124 SHA256:3983fcafda43a40dd27f9d625fea79a73a742b6b8062b2d27c49b22c485956ab
```

Other potentially useful URLs:

- https://sources.debian.net/src/audit/1:4.2.2-1/ (for browsing the source)
- https://sources.debian.net/src/audit/1:4.2.2-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/audit/1:4.2.2-1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `autoconf=2.73-2`

Binary Packages:

- `autoconf=2.73-2`

Licenses: (parsed from: `/usr/share/doc/autoconf/copyright`)

- `GFDL-1.3`
- `GFDL-1.3+`
- `GPL-2`
- `GPL-2+`
- `GPL-2+ with Autoconf exception`
- `GPL-3`
- `GPL-3+`
- `GPL-3+ with Autoconf exception`
- `GPL-3+ with Texinfo exception`
- `MIT-X-Consortium`
- `no-modification`
- `other`
- `permissive`
- `permissive-long-disclaimer`
- `permissive-short-disclaimer`
- `permissive-without-disclaimer`
- `permissive-without-notices-or-disclaimer`

Source:

```console
$ apt-get source -qq --print-uris autoconf=2.73-2
'http://deb.debian.org/debian/pool/main/a/autoconf/autoconf_2.73-2.dsc' autoconf_2.73-2.dsc 2122 SHA256:d662619330ca9bd0afb28b244e5fbb4f41a9ae6b3d3819a11655157674ad8cc6
'http://deb.debian.org/debian/pool/main/a/autoconf/autoconf_2.73.orig.tar.xz' autoconf_2.73.orig.tar.xz 1417428 SHA256:9fd672b1c8425fac2fa67fa0477b990987268b90ff36d5f016dae57be0d6b52e
'http://deb.debian.org/debian/pool/main/a/autoconf/autoconf_2.73-2.debian.tar.xz' autoconf_2.73-2.debian.tar.xz 21036 SHA256:2b78b3a2368582aebfb35e8430f385377b68542b3aab15b8b3d52e4bf42c7644
```

Other potentially useful URLs:

- https://sources.debian.net/src/autoconf/2.73-2/ (for browsing the source)
- https://sources.debian.net/src/autoconf/2.73-2/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/autoconf/2.73-2/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `automake=1:1.19-3`

Binary Packages:

- `automake=1:1.19-3`

Licenses: (parsed from: `/usr/share/doc/automake/copyright`)

- `GFDL-1.3`
- `GFDL-NIV-1.3+`
- `GPL-2`
- `GPL-2+`
- `GPL-3`
- `GPL-3+`
- `permissive`

Source:

```console
$ apt-get source -qq --print-uris automake=1:1.19-3
'http://deb.debian.org/debian/pool/main/a/automake/automake_1.19-3.dsc' automake_1.19-3.dsc 2463 SHA256:26508ce7a0f7fc2827603fad553a3191af0de5ac49b7b2a683a6cde8d15805b2
'http://deb.debian.org/debian/pool/main/a/automake/automake_1.19.orig.tar.xz' automake_1.19.orig.tar.xz 1682600 SHA256:e3e2c2e3abf37898138db5b6c1d1dc35c9160c5978be7947d2c741705251d445
'http://deb.debian.org/debian/pool/main/a/automake/automake_1.19.orig.tar.xz.asc' automake_1.19.orig.tar.xz.asc 228 SHA256:2a0f55ae481093dc29f7410d243919b8d5675877f0147004e945cf84036d9577
'http://deb.debian.org/debian/pool/main/a/automake/automake_1.19-3.debian.tar.xz' automake_1.19-3.debian.tar.xz 28080 SHA256:3fd0ad036811fed436c7c12a2f5240ea752c4996837ba364885d5a64089ab4c9
```

Other potentially useful URLs:

- https://sources.debian.net/src/automake/1:1.19-3/ (for browsing the source)
- https://sources.debian.net/src/automake/1:1.19-3/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/automake/1:1.19-3/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `autotools-dev=20240727.1+nmu1`

Binary Packages:

- `autotools-dev=20240727.1+nmu1`

Licenses: (parsed from: `/usr/share/doc/autotools-dev/copyright`)

- `GPL-3`

Source:

```console
$ apt-get source -qq --print-uris autotools-dev=20240727.1+nmu1
'http://deb.debian.org/debian/pool/main/a/autotools-dev/autotools-dev_20240727.1%2bnmu1.dsc' autotools-dev_20240727.1+nmu1.dsc 1706 SHA256:703a3b7c09954419d0e72797843ec8492434932d49416f0d8b0df929eb5fdd56
'http://deb.debian.org/debian/pool/main/a/autotools-dev/autotools-dev_20240727.1%2bnmu1.tar.xz' autotools-dev_20240727.1+nmu1.tar.xz 99752 SHA256:7aca74cad91197e752dfc4b8d8d03b97bc1bdd0f7b1a6a2b646ba151ad3a1a85
```

Other potentially useful URLs:

- https://sources.debian.net/src/autotools-dev/20240727.1+nmu1/ (for browsing the source)
- https://sources.debian.net/src/autotools-dev/20240727.1+nmu1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/autotools-dev/20240727.1+nmu1/ (for access to the source package after it no longer exists in the archive)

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

### `dpkg` source package: `brotli=1.2.1-1`

Binary Packages:

- `libbrotli-dev:amd64=1.2.1-1`
- `libbrotli1:amd64=1.2.1-1`

Licenses: (parsed from: `/usr/share/doc/libbrotli-dev/copyright`, `/usr/share/doc/libbrotli1/copyright`)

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

- `curl=8.24.0-1`
- `libcurl4-gnutls:amd64=8.24.0-1`
- `libcurl4-openssl-dev:amd64=8.24.0-1`
- `libcurl4t64:amd64=8.24.0-1`

Licenses: (parsed from: `/usr/share/doc/curl/copyright`, `/usr/share/doc/libcurl4-gnutls/copyright`, `/usr/share/doc/libcurl4-openssl-dev/copyright`, `/usr/share/doc/libcurl4t64/copyright`)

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

### `dpkg` source package: `dav1d=1.5.5-1`

Binary Packages:

- `libdav1d7:amd64=1.5.5-1`

Licenses: (parsed from: `/usr/share/doc/libdav1d7/copyright`)

- `BSD-2-clause`
- `ISC`
- `public-domain`

Source:

```console
$ apt-get source -qq --print-uris dav1d=1.5.5-1
'http://deb.debian.org/debian/pool/main/d/dav1d/dav1d_1.5.5-1.dsc' dav1d_1.5.5-1.dsc 2290 SHA256:8654b01eabef9faf7c14cb755a05d1e5cd477e73a542e400cc0b9979c970b74b
'http://deb.debian.org/debian/pool/main/d/dav1d/dav1d_1.5.5.orig.tar.xz' dav1d_1.5.5.orig.tar.xz 1051484 SHA256:ca96b1d0ba3f01f55de7231d775892b64994ba061aaeeaaa4f662a390b3abf9e
'http://deb.debian.org/debian/pool/main/d/dav1d/dav1d_1.5.5.orig.tar.xz.asc' dav1d_1.5.5.orig.tar.xz.asc 195 SHA256:0ffaf154b2e61808041a7fd02790e063a5fb0a5bd22c703fbaaaa0f79d7e633d
'http://deb.debian.org/debian/pool/main/d/dav1d/dav1d_1.5.5-1.debian.tar.xz' dav1d_1.5.5-1.debian.tar.xz 8652 SHA256:5d5fc81fec0b59b0fa48f19904f5e944de2c758cb22e83086b65fa6a0abf3d89
```

Other potentially useful URLs:

- https://sources.debian.net/src/dav1d/1.5.5-1/ (for browsing the source)
- https://sources.debian.net/src/dav1d/1.5.5-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/dav1d/1.5.5-1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `db-defaults=5.3.4`

Binary Packages:

- `libdb-dev:amd64=5.3.4+b1`

Licenses: (parsed from: `/usr/share/doc/libdb-dev/copyright`)

- `GPL-3`
- `GPL-3+`

Source:

```console
$ apt-get source -qq --print-uris db-defaults=5.3.4
'http://deb.debian.org/debian/pool/main/d/db-defaults/db-defaults_5.3.4.dsc' db-defaults_5.3.4.dsc 1585 SHA256:0709e552cc31edcad465fc057bb04fcfd9f0467637125374bed81432fb922bef
'http://deb.debian.org/debian/pool/main/d/db-defaults/db-defaults_5.3.4.tar.xz' db-defaults_5.3.4.tar.xz 2600 SHA256:1774d9974b0afba1d8fc02186ed05e38287a97f94623b440b5e7606831e9c442
```

Other potentially useful URLs:

- https://sources.debian.net/src/db-defaults/5.3.4/ (for browsing the source)
- https://sources.debian.net/src/db-defaults/5.3.4/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/db-defaults/5.3.4/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `db5.3=5.3.28+dfsg2-12`

Binary Packages:

- `libdb5.3-dev=5.3.28+dfsg2-12`
- `libdb5.3t64:amd64=5.3.28+dfsg2-12`

Licenses: (parsed from: `/usr/share/doc/libdb5.3-dev/copyright`, `/usr/share/doc/libdb5.3t64/copyright`)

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

### `dpkg` source package: `djvulibre=3.5.30.1-3`

Binary Packages:

- `libdjvulibre-dev:amd64=3.5.30.1-3`
- `libdjvulibre-text=3.5.30.1-3`
- `libdjvulibre21:amd64=3.5.30.1-3`

Licenses: (parsed from: `/usr/share/doc/libdjvulibre-dev/copyright`, `/usr/share/doc/libdjvulibre-text/copyright`, `/usr/share/doc/libdjvulibre21/copyright`)

- `GPL-2`

Source:

```console
$ apt-get source -qq --print-uris djvulibre=3.5.30.1-3
'http://deb.debian.org/debian/pool/main/d/djvulibre/djvulibre_3.5.30.1-3.dsc' djvulibre_3.5.30.1-3.dsc 1797 SHA256:18eed4350a425b0166354ac7e9e1ed5a8d75a086a5baddf9ba11e0151dc2a712
'http://deb.debian.org/debian/pool/main/d/djvulibre/djvulibre_3.5.30.1.orig.tar.xz' djvulibre_3.5.30.1.orig.tar.xz 2959780 SHA256:e38eae20427fa7b17787482f1dd00e88b173913d59f5f8bc5175ee40a02872f2
'http://deb.debian.org/debian/pool/main/d/djvulibre/djvulibre_3.5.30.1-3.debian.tar.xz' djvulibre_3.5.30.1-3.debian.tar.xz 21536 SHA256:c710c2add645e31b61ea5db79a4e94e5ef984219dd046fa13dbc5367b8a5cef2
```

Other potentially useful URLs:

- https://sources.debian.net/src/djvulibre/3.5.30.1-3/ (for browsing the source)
- https://sources.debian.net/src/djvulibre/3.5.30.1-3/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/djvulibre/3.5.30.1-3/ (for access to the source package after it no longer exists in the archive)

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

- `comerr-dev:amd64=2.1-1.47.4-1+b3`
- `libcom-err2:amd64=1.47.4-1+b3`

Licenses: (parsed from: `/usr/share/doc/comerr-dev/copyright`, `/usr/share/doc/libcom-err2/copyright`)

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

### `dpkg` source package: `elfutils=0.197-2`

Binary Packages:

- `libelf1t64:amd64=0.197-2`

Licenses: (parsed from: `/usr/share/doc/libelf1t64/copyright`)

- `GFDL-1.3`
- `GFDL-NIV-1.3`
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
$ apt-get source -qq --print-uris elfutils=0.197-2
'http://deb.debian.org/debian/pool/main/e/elfutils/elfutils_0.197-2.dsc' elfutils_0.197-2.dsc 3416 SHA256:b5c3838060a1f942525a575ce2bd259cfccd5c3c0005301556a7d33da72a3496
'http://deb.debian.org/debian/pool/main/e/elfutils/elfutils_0.197.orig.tar.bz2' elfutils_0.197.orig.tar.bz2 12225442 SHA256:1fdf525f22dcf796d99a99ba3ea00a1f7b1ae5421bc62e8443a708920b99b904
'http://deb.debian.org/debian/pool/main/e/elfutils/elfutils_0.197-2.debian.tar.xz' elfutils_0.197-2.debian.tar.xz 47920 SHA256:3b58f3dfd76c2e67ff819affb7a573b20a009c4a79f70dab2e341129dd852fe1
```

Other potentially useful URLs:

- https://sources.debian.net/src/elfutils/0.197-2/ (for browsing the source)
- https://sources.debian.net/src/elfutils/0.197-2/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/elfutils/0.197-2/ (for access to the source package after it no longer exists in the archive)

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

### `dpkg` source package: `fftw3=3.3.11-1`

Binary Packages:

- `libfftw3-bin=3.3.11-1`
- `libfftw3-dev:amd64=3.3.11-1`
- `libfftw3-double3:amd64=3.3.11-1`
- `libfftw3-long3:amd64=3.3.11-1`
- `libfftw3-quad3:amd64=3.3.11-1`
- `libfftw3-single3:amd64=3.3.11-1`

Licenses: (parsed from: `/usr/share/doc/libfftw3-bin/copyright`, `/usr/share/doc/libfftw3-dev/copyright`, `/usr/share/doc/libfftw3-double3/copyright`, `/usr/share/doc/libfftw3-long3/copyright`, `/usr/share/doc/libfftw3-quad3/copyright`, `/usr/share/doc/libfftw3-single3/copyright`)

- `GPL-2`
- `GPL-2+`

Source:

```console
$ apt-get source -qq --print-uris fftw3=3.3.11-1
'http://deb.debian.org/debian/pool/main/f/fftw3/fftw3_3.3.11-1.dsc' fftw3_3.3.11-1.dsc 2409 SHA256:d1fc24fef015bd5acd4345bfa7c48f68bfd78df8b4bb2bc570f52422eaf91295
'http://deb.debian.org/debian/pool/main/f/fftw3/fftw3_3.3.11.orig.tar.gz' fftw3_3.3.11.orig.tar.gz 4310712 SHA256:5630c24cdeb33b131612f7eb4b1a9934234754f9f388ff8617458d0be6f239a1
'http://deb.debian.org/debian/pool/main/f/fftw3/fftw3_3.3.11-1.debian.tar.xz' fftw3_3.3.11-1.debian.tar.xz 14660 SHA256:0afc71be6651f920feeafeb2130f1ddfa328e4114650ac6d3cce9f0f120c9504
```

Other potentially useful URLs:

- https://sources.debian.net/src/fftw3/3.3.11-1/ (for browsing the source)
- https://sources.debian.net/src/fftw3/3.3.11-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/fftw3/3.3.11-1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `file=1:5.47-4`

Binary Packages:

- `file=1:5.47-4`
- `libmagic-mgc=1:5.47-4`
- `libmagic1t64:amd64=1:5.47-4`

Licenses: (parsed from: `/usr/share/doc/file/copyright`, `/usr/share/doc/libmagic-mgc/copyright`, `/usr/share/doc/libmagic1t64/copyright`)

- `BSD-2-Clause-alike`
- `BSD-2-Clause-netbsd`
- `BSD-2-Clause-regents`
- `MIT-Old-Style-with-legal-disclaimer-2`
- `public-domain`

Source:

```console
$ apt-get source -qq --print-uris file=1:5.47-4
'http://deb.debian.org/debian/pool/main/f/file/file_5.47-4.dsc' file_5.47-4.dsc 2268 SHA256:8634e2ee57371981be9af0248ac8faa2bdc2f60321599e46df4be37462d96de0
'http://deb.debian.org/debian/pool/main/f/file/file_5.47.orig.tar.gz' file_5.47.orig.tar.gz 2676776 SHA256:45672fec165cb4cc1358a2d76b5d57d22876dcb97ab169427ac385cbe1d5597a
'http://deb.debian.org/debian/pool/main/f/file/file_5.47.orig.tar.gz.asc' file_5.47.orig.tar.gz.asc 169 SHA256:f4ec68a33f05b43f2b6686ccf9d49bbf9d47e8dab42dffa381b11dc8c4cdd82c
'http://deb.debian.org/debian/pool/main/f/file/file_5.47-4.debian.tar.xz' file_5.47-4.debian.tar.xz 40072 SHA256:82f45e07e8fdf1bd17790001b888aec8efaf595e260c38d7a8b15ce20db9d463
```

Other potentially useful URLs:

- https://sources.debian.net/src/file/1:5.47-4/ (for browsing the source)
- https://sources.debian.net/src/file/1:5.47-4/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/file/1:5.47-4/ (for access to the source package after it no longer exists in the archive)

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

### `dpkg` source package: `fonts-dejavu=2.37-9`

Binary Packages:

- `fonts-dejavu-core=2.37-9`
- `fonts-dejavu-mono=2.37-9`

Licenses: (parsed from: `/usr/share/doc/fonts-dejavu-core/copyright`, `/usr/share/doc/fonts-dejavu-mono/copyright`)

- `GPL-2`
- `GPL-2+`
- `bitstream-vera`

Source:

```console
$ apt-get source -qq --print-uris fonts-dejavu=2.37-9
'http://deb.debian.org/debian/pool/main/f/fonts-dejavu/fonts-dejavu_2.37-9.dsc' fonts-dejavu_2.37-9.dsc 2531 SHA256:889ab22c66e9b75da6508e6fb68d58dc57d37fcbdd75000e23968eaee502c481
'http://deb.debian.org/debian/pool/main/f/fonts-dejavu/fonts-dejavu_2.37.orig.tar.bz2' fonts-dejavu_2.37.orig.tar.bz2 12050109 SHA256:4b21c5203f792343d5e90ab1cb0cf07e99887218abe3d83cd9a98cea9085e799
'http://deb.debian.org/debian/pool/main/f/fonts-dejavu/fonts-dejavu_2.37-9.debian.tar.xz' fonts-dejavu_2.37-9.debian.tar.xz 13340 SHA256:fb7874eec7de4c26491f91c8408c549108156d0bc8ed6b56e9428ced965d8a13
```

Other potentially useful URLs:

- https://sources.debian.net/src/fonts-dejavu/2.37-9/ (for browsing the source)
- https://sources.debian.net/src/fonts-dejavu/2.37-9/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/fonts-dejavu/2.37-9/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `freetype=2.15.0+dfsg-1`

Binary Packages:

- `libfreetype-dev:amd64=2.15.0+dfsg-1`
- `libfreetype6:amd64=2.15.0+dfsg-1`

Licenses: (parsed from: `/usr/share/doc/libfreetype-dev/copyright`, `/usr/share/doc/libfreetype6/copyright`)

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
- `libgcc-16-dev:amd64=16.2.0-9`
- `libstdc++-16-dev:amd64=16.2.0-9`

Licenses: (parsed from: `/usr/share/doc/cpp-16/copyright`, `/usr/share/doc/cpp-16-x86-64-linux-gnu/copyright`, `/usr/share/doc/g++-16/copyright`, `/usr/share/doc/g++-16-x86-64-linux-gnu/copyright`, `/usr/share/doc/gcc-16/copyright`, `/usr/share/doc/gcc-16-base/copyright`, `/usr/share/doc/gcc-16-x86-64-linux-gnu/copyright`, `/usr/share/doc/libgcc-16-dev/copyright`, `/usr/share/doc/libstdc++-16-dev/copyright`)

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
- `libgomp1:amd64=17-20261212-2`
- `libhwasan0:amd64=17-20261212-2`
- `libitm1:amd64=17-20261212-2`
- `liblsan0:amd64=17-20261212-2`
- `libquadmath0:amd64=17-20261212-2`
- `libstdc++6:amd64=17-20261212-2`
- `libtsan2:amd64=17-20261212-2`
- `libubsan1:amd64=17-20261212-2`

Licenses: (parsed from: `/usr/share/doc/gcc-17-base/copyright`, `/usr/share/doc/libasan8/copyright`, `/usr/share/doc/libatomic1/copyright`, `/usr/share/doc/libcc1-0/copyright`, `/usr/share/doc/libgcc-s1/copyright`, `/usr/share/doc/libgomp1/copyright`, `/usr/share/doc/libhwasan0/copyright`, `/usr/share/doc/libitm1/copyright`, `/usr/share/doc/liblsan0/copyright`, `/usr/share/doc/libquadmath0/copyright`, `/usr/share/doc/libstdc++6/copyright`, `/usr/share/doc/libtsan2/copyright`, `/usr/share/doc/libubsan1/copyright`)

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

Licenses: (parsed from: `/usr/share/doc/cpp/copyright`, `/usr/share/doc/cpp-x86-64-linux-gnu/copyright`, `/usr/share/doc/g++/copyright`, `/usr/share/doc/g++-x86-64-linux-gnu/copyright`, `/usr/share/doc/gcc/copyright`, `/usr/share/doc/gcc-x86-64-linux-gnu/copyright`)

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
- `libgdbm-dev:amd64=1.26-1+b2`
- `libgdbm6t64:amd64=1.26-1+b2`

Licenses: (parsed from: `/usr/share/doc/libgdbm-compat4t64/copyright`, `/usr/share/doc/libgdbm-dev/copyright`, `/usr/share/doc/libgdbm6t64/copyright`)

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

### `dpkg` source package: `git=1:2.55.0-1`

Binary Packages:

- `git=1:2.55.0-1`
- `git-man=1:2.55.0-1`

Licenses: (parsed from: `/usr/share/doc/git/copyright`, `/usr/share/doc/git-man/copyright`)

- `Apache-2.0`
- `Artistic`
- `Artistic-1`
- `BSD-3-clause`
- `Boost`
- `EDL-1.0`
- `Expat`
- `GPL`
- `GPL-1+`
- `GPL-2`
- `GPL-2+`
- `ISC`
- `LGPL-2`
- `LGPL-2+`
- `LGPL-2.1`
- `LGPL-2.1+`
- `mingw-runtime`

Source:

```console
$ apt-get source -qq --print-uris git=1:2.55.0-1
'http://deb.debian.org/debian/pool/main/g/git/git_2.55.0-1.dsc' git_2.55.0-1.dsc 2641 SHA256:b9f796b7a09b324da0f2a8a47870be883c015f3708243d4a5cec1da932259c10
'http://deb.debian.org/debian/pool/main/g/git/git_2.55.0.orig.tar.xz' git_2.55.0.orig.tar.xz 8177180 SHA256:457fdb04dc8728e007d4688695e6912e6f680727920f2a40bf11eacc17505357
'http://deb.debian.org/debian/pool/main/g/git/git_2.55.0-1.debian.tar.xz' git_2.55.0-1.debian.tar.xz 848288 SHA256:0cee41415105e92e8e359f636069ac49db2e7dba5f343cc01ed0f20b469f286e
```

Other potentially useful URLs:

- https://sources.debian.net/src/git/1:2.55.0-1/ (for browsing the source)
- https://sources.debian.net/src/git/1:2.55.0-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/git/1:2.55.0-1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `glib2.0=2.90.2-1`

Binary Packages:

- `girepository-tools:amd64=2.90.2-1`
- `libgio-2.0-dev:amd64=2.90.2-1`
- `libgio-2.0-dev-bin=2.90.2-1`
- `libgirepository-2.0-0:amd64=2.90.2-1`
- `libglib2.0-0t64:amd64=2.90.2-1`
- `libglib2.0-bin=2.90.2-1`
- `libglib2.0-data=2.90.2-1`
- `libglib2.0-dev:amd64=2.90.2-1`
- `libglib2.0-dev-bin=2.90.2-1`

Licenses: (parsed from: `/usr/share/doc/girepository-tools/copyright`, `/usr/share/doc/libgio-2.0-dev/copyright`, `/usr/share/doc/libgio-2.0-dev-bin/copyright`, `/usr/share/doc/libgirepository-2.0-0/copyright`, `/usr/share/doc/libglib2.0-0t64/copyright`, `/usr/share/doc/libglib2.0-bin/copyright`, `/usr/share/doc/libglib2.0-data/copyright`, `/usr/share/doc/libglib2.0-dev/copyright`, `/usr/share/doc/libglib2.0-dev-bin/copyright`)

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
- `libc6:amd64=2.44-6`
- `libc6-dev:amd64=2.44-6`

Licenses: (parsed from: `/usr/share/doc/libc-bin/copyright`, `/usr/share/doc/libc-dev-bin/copyright`, `/usr/share/doc/libc-gconv-modules-extra/copyright`, `/usr/share/doc/libc6/copyright`, `/usr/share/doc/libc6-dev/copyright`)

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

### `dpkg` source package: `gmp=2:6.3.0+dfsg-6`

Binary Packages:

- `libgmp-dev:amd64=2:6.3.0+dfsg-6`
- `libgmp10:amd64=2:6.3.0+dfsg-6`
- `libgmpxx4ldbl:amd64=2:6.3.0+dfsg-6`

Licenses: (parsed from: `/usr/share/doc/libgmp-dev/copyright`, `/usr/share/doc/libgmp10/copyright`, `/usr/share/doc/libgmpxx4ldbl/copyright`)

- `GPL-2`
- `GPL-2+`
- `GPL-3`
- `GPL-3+`
- `GPL-3+ with Bison exception`
- `LGPL-3`
- `LGPL-3+`

Source:

```console
$ apt-get source -qq --print-uris gmp=2:6.3.0+dfsg-6
'http://deb.debian.org/debian/pool/main/g/gmp/gmp_6.3.0%2bdfsg-6.dsc' gmp_6.3.0+dfsg-6.dsc 1885 SHA256:7947ba1c8af3f5a9a53ca732d6c3698b46113a16eacc0fec6019f51eafe03e74
'http://deb.debian.org/debian/pool/main/g/gmp/gmp_6.3.0%2bdfsg.orig.tar.xz' gmp_6.3.0+dfsg.orig.tar.xz 1870556 SHA256:bd2966e6d277f79328e894a5a9f3ba3fbf2ed2be81def5f48623e30c23fb1572
'http://deb.debian.org/debian/pool/main/g/gmp/gmp_6.3.0%2bdfsg-6.debian.tar.xz' gmp_6.3.0+dfsg-6.debian.tar.xz 20060 SHA256:7925443be6db2d786ee93a3dbe56725cb9138e7c329973407b20400b55faebdc
```

Other potentially useful URLs:

- https://sources.debian.net/src/gmp/2:6.3.0+dfsg-6/ (for browsing the source)
- https://sources.debian.net/src/gmp/2:6.3.0+dfsg-6/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/gmp/2:6.3.0+dfsg-6/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `gnupg2=2.4.9-9`

Binary Packages:

- `dirmngr=2.4.9-9`
- `gnupg=2.4.9-9`
- `gnupg-l10n=2.4.9-9`
- `gpg=2.4.9-9`
- `gpg-agent=2.4.9-9`
- `gpgconf=2.4.9-9`
- `gpgsm=2.4.9-9`

Licenses: (parsed from: `/usr/share/doc/dirmngr/copyright`, `/usr/share/doc/gnupg/copyright`, `/usr/share/doc/gnupg-l10n/copyright`, `/usr/share/doc/gpg/copyright`, `/usr/share/doc/gpg-agent/copyright`, `/usr/share/doc/gpgconf/copyright`, `/usr/share/doc/gpgsm/copyright`)

- `BSD-3-clause`
- `CC0-1.0`
- `Expat`
- `GPL-2+`
- `GPL-2.0`
- `GPL-3`
- `GPL-3+`
- `LGPL-2.1`
- `LGPL-2.1+`
- `LGPL-3`
- `LGPL-3+`
- `RFC-Reference`
- `TinySCHEME`
- `permissive`

Source:

```console
$ apt-get source -qq --print-uris gnupg2=2.4.9-9
'http://deb.debian.org/debian/pool/main/g/gnupg2/gnupg2_2.4.9-9.dsc' gnupg2_2.4.9-9.dsc 5475 SHA256:63933f5f23e0dbd02f7b56be85139e9b5fe0985b46d788f60582f44dbbd03f82
'http://deb.debian.org/debian/pool/main/g/gnupg2/gnupg2_2.4.9.orig.tar.bz2' gnupg2_2.4.9.orig.tar.bz2 8086407 SHA256:dd17ab2e9a04fd79d39d853f599cbc852062ddb9ab52a4ddeb4176fd8b302964
'http://deb.debian.org/debian/pool/main/g/gnupg2/gnupg2_2.4.9.orig.tar.bz2.asc' gnupg2_2.4.9.orig.tar.bz2.asc 265 SHA256:92e5f835c9d7d3b762e8bdc4ed05d705b19138b0097be3ed98eeedce356393e6
'http://deb.debian.org/debian/pool/main/g/gnupg2/gnupg2_2.4.9-9.debian.tar.xz' gnupg2_2.4.9-9.debian.tar.xz 110464 SHA256:73d7d5143031e134ca6ad31b3e531371a1fb8183d9c2b139f14f20f714b42ffb
```

Other potentially useful URLs:

- https://sources.debian.net/src/gnupg2/2.4.9-9/ (for browsing the source)
- https://sources.debian.net/src/gnupg2/2.4.9-9/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/gnupg2/2.4.9-9/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `gnutls28=3.8.14-2`

Binary Packages:

- `libgnutls-dane0t64:amd64=3.8.14-2`
- `libgnutls28-dev:amd64=3.8.14-2`
- `libgnutls30t64:amd64=3.8.14-2`

Licenses: (parsed from: `/usr/share/doc/libgnutls-dane0t64/copyright`, `/usr/share/doc/libgnutls28-dev/copyright`, `/usr/share/doc/libgnutls30t64/copyright`)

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

### `dpkg` source package: `hicolor-icon-theme=0.18-2`

Binary Packages:

- `hicolor-icon-theme=0.18-2`

Licenses: (parsed from: `/usr/share/doc/hicolor-icon-theme/copyright`)

- `GPL-2`
- `GPL-2+`

Source:

```console
$ apt-get source -qq --print-uris hicolor-icon-theme=0.18-2
'http://deb.debian.org/debian/pool/main/h/hicolor-icon-theme/hicolor-icon-theme_0.18-2.dsc' hicolor-icon-theme_0.18-2.dsc 2325 SHA256:8d8c91162fa2557d55ffd34f3df7f8c4946c9db641c206c64c1488df407445a6
'http://deb.debian.org/debian/pool/main/h/hicolor-icon-theme/hicolor-icon-theme_0.18.orig.tar.xz' hicolor-icon-theme_0.18.orig.tar.xz 29624 SHA256:db0e50a80aa3bf64bb45cbca5cf9f75efd9348cf2ac690b907435238c3cf81d7
'http://deb.debian.org/debian/pool/main/h/hicolor-icon-theme/hicolor-icon-theme_0.18.orig.tar.xz.asc' hicolor-icon-theme_0.18.orig.tar.xz.asc 833 SHA256:0fe29ecd5d445805e33b33d7ff35813eabab2100806c06dd002efd35b37fb855
'http://deb.debian.org/debian/pool/main/h/hicolor-icon-theme/hicolor-icon-theme_0.18-2.debian.tar.xz' hicolor-icon-theme_0.18-2.debian.tar.xz 9148 SHA256:749d43f2b8f67f301ce08ca29b5c8492e8eed12bbe2974c7db40ca4a0b834508
```

Other potentially useful URLs:

- https://sources.debian.net/src/hicolor-icon-theme/0.18-2/ (for browsing the source)
- https://sources.debian.net/src/hicolor-icon-theme/0.18-2/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/hicolor-icon-theme/0.18-2/ (for access to the source package after it no longer exists in the archive)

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

### `dpkg` source package: `imagemagick=8:7.1.2.36+dfsg1-2`

Binary Packages:

- `imagemagick=8:7.1.2.36+dfsg1-2`
- `imagemagick-7-common=8:7.1.2.36+dfsg1-2`
- `imagemagick-7.q16=8:7.1.2.36+dfsg1-2`
- `libmagickcore-7-arch-config:amd64=8:7.1.2.36+dfsg1-2`
- `libmagickcore-7-headers=8:7.1.2.36+dfsg1-2`
- `libmagickcore-7.q16-10:amd64=8:7.1.2.36+dfsg1-2`
- `libmagickcore-7.q16-10-extra:amd64=8:7.1.2.36+dfsg1-2`
- `libmagickcore-7.q16-dev:amd64=8:7.1.2.36+dfsg1-2`
- `libmagickcore-dev=8:7.1.2.36+dfsg1-2`
- `libmagickwand-7-headers=8:7.1.2.36+dfsg1-2`
- `libmagickwand-7.q16-10:amd64=8:7.1.2.36+dfsg1-2`
- `libmagickwand-7.q16-dev:amd64=8:7.1.2.36+dfsg1-2`
- `libmagickwand-dev=8:7.1.2.36+dfsg1-2`

Licenses: (parsed from: `/usr/share/doc/imagemagick/copyright`, `/usr/share/doc/imagemagick-7-common/copyright`, `/usr/share/doc/imagemagick-7.q16/copyright`, `/usr/share/doc/libmagickcore-7-arch-config/copyright`, `/usr/share/doc/libmagickcore-7-headers/copyright`, `/usr/share/doc/libmagickcore-7.q16-10/copyright`, `/usr/share/doc/libmagickcore-7.q16-10-extra/copyright`, `/usr/share/doc/libmagickcore-7.q16-dev/copyright`, `/usr/share/doc/libmagickcore-dev/copyright`, `/usr/share/doc/libmagickwand-7-headers/copyright`, `/usr/share/doc/libmagickwand-7.q16-10/copyright`, `/usr/share/doc/libmagickwand-7.q16-dev/copyright`, `/usr/share/doc/libmagickwand-dev/copyright`)

- `Artistic`
- `BSD-with-FSF-change-public-domain`
- `GNU-All-Permissive-License`
- `GPL-1`
- `GPL-2`
- `GPL-2+`
- `GPL-3`
- `GPL2+-with-Autoconf-Macros-exception`
- `GPL3+-with-Autoconf-Macros-exception`
- `GPL3+-with-Autoconf-Macros-exception-GNU`
- `ImageMagick`
- `ImageMagickLicensePartEZXML`
- `ImageMagickLicensePartFIG`
- `ImageMagickLicensePartGsview`
- `ImageMagickLicensePartOpenSSH`
- `ImageMagickPartGraphicsMagick`
- `ImageMagickPartlibjpeg`
- `ImageMagickPartlibsquish`
- `Imagemagick`
- `LGPL-3`
- `LGPL-3+`
- `Magick++`
- `Makefile-in`
- `Perllikelicence`
- `aclocal`

**WARNING:** unable to find source (`apt-get source` failed or returned no results)!  
This is *usually* due to a new package version being released and the old version being removed.

The source package *may* still be available for download from:

- http://snapshot.debian.org/package/imagemagick/8:7.1.2.36+dfsg1-2/


### `dpkg` source package: `imath=3.2.3-5.1`

Binary Packages:

- `libimath-3-2-30:amd64=3.2.3-5.1`
- `libimath-dev:amd64=3.2.3-5.1`

Licenses: (parsed from: `/usr/share/doc/libimath-3-2-30/copyright`, `/usr/share/doc/libimath-dev/copyright`)

- `BSD-3-Clause`

Source:

```console
$ apt-get source -qq --print-uris imath=3.2.3-5.1
'http://deb.debian.org/debian/pool/main/i/imath/imath_3.2.3-5.1.dsc' imath_3.2.3-5.1.dsc 2406 SHA256:54b570181aaec8134f20d052040baf3ad91eeb0f1f9e6e210347c136496bb66f
'http://deb.debian.org/debian/pool/main/i/imath/imath_3.2.3.orig.tar.gz' imath_3.2.3.orig.tar.gz 695800 SHA256:e10c12b3f21f45bf08e09d4215d9c7691368d747beebd840de0b6fefed2df9f8
'http://deb.debian.org/debian/pool/main/i/imath/imath_3.2.3-5.1.debian.tar.xz' imath_3.2.3-5.1.debian.tar.xz 8788 SHA256:3bc8a4473b7b8abfba385182fb7ae1ea55df11415e595a74a4d2e48a64804762
```

Other potentially useful URLs:

- https://sources.debian.net/src/imath/3.2.3-5.1/ (for browsing the source)
- https://sources.debian.net/src/imath/3.2.3-5.1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/imath/3.2.3-5.1/ (for access to the source package after it no longer exists in the archive)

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

- `libjbig-dev:amd64=2.1-6.1+b3`
- `libjbig0:amd64=2.1-6.1+b3`

Licenses: (parsed from: `/usr/share/doc/libjbig-dev/copyright`, `/usr/share/doc/libjbig0/copyright`)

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

### `dpkg` source package: `json-c=0.19+ds-1`

Binary Packages:

- `libjson-c5:amd64=0.19+ds-1`

Licenses: (parsed from: `/usr/share/doc/libjson-c5/copyright`)

- `Expat`

Source:

```console
$ apt-get source -qq --print-uris json-c=0.19+ds-1
'http://deb.debian.org/debian/pool/main/j/json-c/json-c_0.19%2bds-1.dsc' json-c_0.19+ds-1.dsc 2112 SHA256:9e463ffea9fc29db70e59d8b6e163886024edd8af3ffb1dc8be5561f5cedb71e
'http://deb.debian.org/debian/pool/main/j/json-c/json-c_0.19%2bds.orig.tar.gz' json-c_0.19+ds.orig.tar.gz 232754 SHA256:fb1f380930e9303e9e8c5e7adf6e3dfeb5873c9615b2914d7aa5ecf2364e53ff
'http://deb.debian.org/debian/pool/main/j/json-c/json-c_0.19%2bds-1.debian.tar.xz' json-c_0.19+ds-1.debian.tar.xz 9228 SHA256:97a41a6f0b2740960815b8b733b131652f753de4d89ca35c9605e1a916802d9d
```

Other potentially useful URLs:

- https://sources.debian.net/src/json-c/0.19+ds-1/ (for browsing the source)
- https://sources.debian.net/src/json-c/0.19+ds-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/json-c/0.19+ds-1/ (for access to the source package after it no longer exists in the archive)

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

- `krb5-multidev:amd64=1.22.3-1`
- `libgssapi-krb5-2:amd64=1.22.3-1`
- `libgssrpc4t64:amd64=1.22.3-1`
- `libk5crypto3:amd64=1.22.3-1`
- `libkadm5clnt-mit12:amd64=1.22.3-1`
- `libkadm5srv-mit12:amd64=1.22.3-1`
- `libkdb5-10t64:amd64=1.22.3-1`
- `libkrb5-3:amd64=1.22.3-1`
- `libkrb5-dev:amd64=1.22.3-1`
- `libkrb5support0:amd64=1.22.3-1`

Licenses: (parsed from: `/usr/share/doc/krb5-multidev/copyright`, `/usr/share/doc/libgssapi-krb5-2/copyright`, `/usr/share/doc/libgssrpc4t64/copyright`, `/usr/share/doc/libk5crypto3/copyright`, `/usr/share/doc/libkadm5clnt-mit12/copyright`, `/usr/share/doc/libkadm5srv-mit12/copyright`, `/usr/share/doc/libkdb5-10t64/copyright`, `/usr/share/doc/libkrb5-3/copyright`, `/usr/share/doc/libkrb5-dev/copyright`, `/usr/share/doc/libkrb5support0/copyright`)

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

### `dpkg` source package: `lcms2=2.19.1-1`

Binary Packages:

- `liblcms2-2:amd64=2.19.1-1`
- `liblcms2-dev:amd64=2.19.1-1`

Licenses: (parsed from: `/usr/share/doc/liblcms2-2/copyright`, `/usr/share/doc/liblcms2-dev/copyright`)

- `GPL-2`
- `GPL-2+`
- `GPL-3`
- `IJG`
- `MIT`

Source:

```console
$ apt-get source -qq --print-uris lcms2=2.19.1-1
'http://deb.debian.org/debian/pool/main/l/lcms2/lcms2_2.19.1-1.dsc' lcms2_2.19.1-1.dsc 2054 SHA256:22be0c2cdbe149282730f7e20f68bf862668052e7ed8bfbdf1eff27144e29bc1
'http://deb.debian.org/debian/pool/main/l/lcms2/lcms2_2.19.1.orig.tar.gz' lcms2_2.19.1.orig.tar.gz 5728743 SHA256:bfc54f7bab59fbc921012014a8032e4cba4abd46db47d46b76416a8c0b2815c8
'http://deb.debian.org/debian/pool/main/l/lcms2/lcms2_2.19.1-1.debian.tar.xz' lcms2_2.19.1-1.debian.tar.xz 11996 SHA256:7962456f14e98850331f227773dc5e63ad27b9595dbefbcbb6e6835da2b76aac
```

Other potentially useful URLs:

- https://sources.debian.net/src/lcms2/2.19.1-1/ (for browsing the source)
- https://sources.debian.net/src/lcms2/2.19.1-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/lcms2/2.19.1-1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `lerc=4.3.1+ds-1`

Binary Packages:

- `liblerc-dev:amd64=4.3.1+ds-1`
- `liblerc4:amd64=4.3.1+ds-1`

Licenses: (parsed from: `/usr/share/doc/liblerc-dev/copyright`, `/usr/share/doc/liblerc4/copyright`)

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

### `dpkg` source package: `libassuan=3.0.2-2`

Binary Packages:

- `libassuan9:amd64=3.0.2-2+b2`

Licenses: (parsed from: `/usr/share/doc/libassuan9/copyright`)

- `FSFULLR`
- `FSFULLRWD`
- `GPL-2`
- `GPL-2+ with Autoconf-data exception`
- `GPL-2+ with Libtool exception`
- `GPL-2.with.nonstandard.Autoconf-data.exception`
- `GPL-3`
- `GPL-3+`
- `GPL-3+ with Autoconf-2.0~Archive exception`
- `GPL-3+ with Autoconf-data exception`
- `LGPL-2.1`
- `LGPL-2.1+`
- `LGPL-3`
- `LGPL-3+`
- `X11`

Source:

```console
$ apt-get source -qq --print-uris libassuan=3.0.2-2
'http://deb.debian.org/debian/pool/main/liba/libassuan/libassuan_3.0.2-2.dsc' libassuan_3.0.2-2.dsc 2682 SHA256:4c6b68814cef421d1768628b401a62176c579dc8e1e3026348d7ec159943f0c7
'http://deb.debian.org/debian/pool/main/liba/libassuan/libassuan_3.0.2.orig.tar.bz2' libassuan_3.0.2.orig.tar.bz2 593917 SHA256:d2931cdad266e633510f9970e1a2f346055e351bb19f9b78912475b8074c36f6
'http://deb.debian.org/debian/pool/main/liba/libassuan/libassuan_3.0.2.orig.tar.bz2.asc' libassuan_3.0.2.orig.tar.bz2.asc 228 SHA256:3799b287fd7d48f750597bd9104621d2cbafd508de83303b1a5f5eef08f06072
'http://deb.debian.org/debian/pool/main/liba/libassuan/libassuan_3.0.2-2.debian.tar.xz' libassuan_3.0.2-2.debian.tar.xz 17536 SHA256:05566fa4ac35ad6af7214ce01beeaffcc2ce1c13d20daac4cf86949c5fad25fc
```

Other potentially useful URLs:

- https://sources.debian.net/src/libassuan/3.0.2-2/ (for browsing the source)
- https://sources.debian.net/src/libassuan/3.0.2-2/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/libassuan/3.0.2-2/ (for access to the source package after it no longer exists in the archive)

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

### `dpkg` source package: `libcbor=0.10.2-2.2`

Binary Packages:

- `libcbor0.10:amd64=0.10.2-2.2`

Licenses: (parsed from: `/usr/share/doc/libcbor0.10/copyright`)

- `Expat`

Source:

```console
$ apt-get source -qq --print-uris libcbor=0.10.2-2.2
'http://deb.debian.org/debian/pool/main/libc/libcbor/libcbor_0.10.2-2.2.dsc' libcbor_0.10.2-2.2.dsc 2249 SHA256:dd43f5fc33795b364e4bad5add55ac22277270980ff621ad1129bd8bbe64e1d9
'http://deb.debian.org/debian/pool/main/libc/libcbor/libcbor_0.10.2.orig.tar.gz' libcbor_0.10.2.orig.tar.gz 289450 SHA256:e75f712215d7b7e5c89ef322a09b701f7159f028b8b48978865725f00f79875b
'http://deb.debian.org/debian/pool/main/libc/libcbor/libcbor_0.10.2-2.2.debian.tar.xz' libcbor_0.10.2-2.2.debian.tar.xz 7200 SHA256:3a675f7854af22f551db2fef20ab134bc35aa0d864f1e20f89dc2f527b890d17
```

Other potentially useful URLs:

- https://sources.debian.net/src/libcbor/0.10.2-2.2/ (for browsing the source)
- https://sources.debian.net/src/libcbor/0.10.2-2.2/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/libcbor/0.10.2-2.2/ (for access to the source package after it no longer exists in the archive)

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

### `dpkg` source package: `libde265=1.1.3-1`

Binary Packages:

- `libde265-0:amd64=1.1.3-1+b1`

Licenses: (parsed from: `/usr/share/doc/libde265-0/copyright`)

- `BSD-4-clause-UC`
- `Expat`
- `LGPL-2.1+`
- `LGPL-3`
- `LGPL-3+`
- `other-1`
- `public-domain`

Source:

```console
$ apt-get source -qq --print-uris libde265=1.1.3-1
'http://deb.debian.org/debian/pool/main/libd/libde265/libde265_1.1.3-1.dsc' libde265_1.1.3-1.dsc 2246 SHA256:a6ab36513de3120214e7cda7b4ecdb3b5beb8f2cc79f65b7bd6e846298ff75ad
'http://deb.debian.org/debian/pool/main/libd/libde265/libde265_1.1.3.orig.tar.gz' libde265_1.1.3.orig.tar.gz 324452 SHA256:554228bd17788c99a7e63b37ab5634722190e6e2bf60c1dcb01cef328e133905
'http://deb.debian.org/debian/pool/main/libd/libde265/libde265_1.1.3-1.debian.tar.xz' libde265_1.1.3-1.debian.tar.xz 136432 SHA256:e6169ec338860a9e3ba0409263ef881ad99a8e0eabfcd6b18f066f1910c39f50
```

Other potentially useful URLs:

- https://sources.debian.net/src/libde265/1.1.3-1/ (for browsing the source)
- https://sources.debian.net/src/libde265/1.1.3-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/libde265/1.1.3-1/ (for access to the source package after it no longer exists in the archive)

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

### `dpkg` source package: `libedit=3.1-20260512-1`

Binary Packages:

- `libedit2:amd64=3.1-20260512-1`

Licenses: (parsed from: `/usr/share/doc/libedit2/copyright`)

- `BSD-3-clause`

Source:

```console
$ apt-get source -qq --print-uris libedit=3.1-20260512-1
'http://deb.debian.org/debian/pool/main/libe/libedit/libedit_3.1-20260512-1.dsc' libedit_3.1-20260512-1.dsc 2262 SHA256:81decfa94ffa80aa1d1acc71f0a41df827c94cff651326fd9cac328bfb3e26bf
'http://deb.debian.org/debian/pool/main/libe/libedit/libedit_3.1-20260512.orig.tar.gz' libedit_3.1-20260512.orig.tar.gz 550471 SHA256:432d5e7ea8b0116dd39f2eca7bc11d0eed77faa6b77ea526ace89907c23ea4a0
'http://deb.debian.org/debian/pool/main/libe/libedit/libedit_3.1-20260512-1.debian.tar.xz' libedit_3.1-20260512-1.debian.tar.xz 16728 SHA256:cec152c354e35e7634a19f6ee1e4a96f1ef063271677637011d23d6ab0aca512
```

Other potentially useful URLs:

- https://sources.debian.net/src/libedit/3.1-20260512-1/ (for browsing the source)
- https://sources.debian.net/src/libedit/3.1-20260512-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/libedit/3.1-20260512-1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `liberror-perl=0.17032-1`

Binary Packages:

- `liberror-perl=0.17032-1`

Licenses: (parsed from: `/usr/share/doc/liberror-perl/copyright`)

- `Artistic`
- `GPL-1`
- `GPL-1+`
- `MIT/X11`

Source:

```console
$ apt-get source -qq --print-uris liberror-perl=0.17032-1
'http://deb.debian.org/debian/pool/main/libe/liberror-perl/liberror-perl_0.17032-1.dsc' liberror-perl_0.17032-1.dsc 2361 SHA256:449e3e47a62025d4f0cbdb4af4a32dc07fe3194ae397e399fd823d7f01f9be5a
'http://deb.debian.org/debian/pool/main/libe/liberror-perl/liberror-perl_0.17032.orig.tar.gz' liberror-perl_0.17032.orig.tar.gz 34233 SHA256:66674dccea5d1eb58366112ccef2bcc2437b0210615968215c6f4de64c6b5871
'http://deb.debian.org/debian/pool/main/libe/liberror-perl/liberror-perl_0.17032-1.debian.tar.xz' liberror-perl_0.17032-1.debian.tar.xz 4904 SHA256:3f7733fc9b1b60ad46e9bcf668b076d5435993a1c010b18c201e5db695e28cf8
```

Other potentially useful URLs:

- https://sources.debian.net/src/liberror-perl/0.17032-1/ (for browsing the source)
- https://sources.debian.net/src/liberror-perl/0.17032-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/liberror-perl/0.17032-1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `libevent=2.1.13-stable-1`

Binary Packages:

- `libevent-2.1-7t64:amd64=2.1.13-stable-1`
- `libevent-core-2.1-7t64:amd64=2.1.13-stable-1`
- `libevent-dev=2.1.13-stable-1`
- `libevent-extra-2.1-7t64:amd64=2.1.13-stable-1`
- `libevent-openssl-2.1-7t64:amd64=2.1.13-stable-1`
- `libevent-pthreads-2.1-7t64:amd64=2.1.13-stable-1`

Licenses: (parsed from: `/usr/share/doc/libevent-2.1-7t64/copyright`, `/usr/share/doc/libevent-core-2.1-7t64/copyright`, `/usr/share/doc/libevent-dev/copyright`, `/usr/share/doc/libevent-extra-2.1-7t64/copyright`, `/usr/share/doc/libevent-openssl-2.1-7t64/copyright`, `/usr/share/doc/libevent-pthreads-2.1-7t64/copyright`)

- `BSD-2-clause`
- `BSD-3-clause`
- `BSL`
- `Expat`
- `FSFUL`
- `FSFULLR`
- `FSFULLR-No-Warranty`
- `GPL-2`
- `GPL-2+`
- `GPL-3`
- `GPL-3+`
- `ISC`
- `curl`

Source:

```console
$ apt-get source -qq --print-uris libevent=2.1.13-stable-1
'http://deb.debian.org/debian/pool/main/libe/libevent/libevent_2.1.13-stable-1.dsc' libevent_2.1.13-stable-1.dsc 2679 SHA256:88c565f54a45d5eb35b47d4e827ff8476467244b30987136fc6939673eaeffd1
'http://deb.debian.org/debian/pool/main/libe/libevent/libevent_2.1.13-stable.orig.tar.gz' libevent_2.1.13-stable.orig.tar.gz 1126525 SHA256:f7e9383b8c0baa81b687e5b5eecc01beefaf1b19b64151d95ed61647fe7a315c
'http://deb.debian.org/debian/pool/main/libe/libevent/libevent_2.1.13-stable.orig.tar.gz.asc' libevent_2.1.13-stable.orig.tar.gz.asc 833 SHA256:d875a6a702adbd0bb28e99e0add5cd9558514d4167068374a3d1676fa9fb31e0
'http://deb.debian.org/debian/pool/main/libe/libevent/libevent_2.1.13-stable-1.debian.tar.xz' libevent_2.1.13-stable-1.debian.tar.xz 18000 SHA256:791df04bdf33bcedbb5d383cc99691af414cbaa7a4022f0add49d358f47863cc
```

Other potentially useful URLs:

- https://sources.debian.net/src/libevent/2.1.13-stable-1/ (for browsing the source)
- https://sources.debian.net/src/libevent/2.1.13-stable-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/libevent/2.1.13-stable-1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `libexif=0.6.26-1`

Binary Packages:

- `libexif-dev:amd64=0.6.26-1`
- `libexif12:amd64=0.6.26-1`

Licenses: (parsed from: `/usr/share/doc/libexif-dev/copyright`, `/usr/share/doc/libexif12/copyright`)

- `BSD-3-Clause`
- `CC0-1.0`
- `FSFAP`
- `GPL-2`
- `GPL-2.0`
- `LGPL-2.0`
- `LGPL-2.0-or-later`
- `LGPL-2.1`
- `LGPL-2.1-or-later`
- `LicenseRef-Wrobel`
- `MIT`

Source:

```console
$ apt-get source -qq --print-uris libexif=0.6.26-1
'http://deb.debian.org/debian/pool/main/libe/libexif/libexif_0.6.26-1.dsc' libexif_0.6.26-1.dsc 2338 SHA256:bfd9da708ecb8e881f18578ec25e0debd0f003f76803f180ac9203b065aac773
'http://deb.debian.org/debian/pool/main/libe/libexif/libexif_0.6.26.orig.tar.gz' libexif_0.6.26.orig.tar.gz 1314752 SHA256:c759d7f2a3977dc1ab693b410745fd525ff1d9c4efdaa24b4ab4b013e4c9b84a
'http://deb.debian.org/debian/pool/main/libe/libexif/libexif_0.6.26-1.debian.tar.xz' libexif_0.6.26-1.debian.tar.xz 12528 SHA256:2a109e9b67fc8c28ea8c51305fae830260a05ef3ab9b026e81505dc706de993e
```

Other potentially useful URLs:

- https://sources.debian.net/src/libexif/0.6.26-1/ (for browsing the source)
- https://sources.debian.net/src/libexif/0.6.26-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/libexif/0.6.26-1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `libffi=3.8.3-2`

Binary Packages:

- `libffi-dev:amd64=3.8.3-2`
- `libffi8:amd64=3.8.3-2`

Licenses: (parsed from: `/usr/share/doc/libffi-dev/copyright`, `/usr/share/doc/libffi8/copyright`)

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

### `dpkg` source package: `libfido2=1.17.0-2`

Binary Packages:

- `libfido2-1:amd64=1.17.0-2`

Licenses: (parsed from: `/usr/share/doc/libfido2-1/copyright`)

- `BSD-2-clause`
- `ISC`
- `public-domain`

Source:

```console
$ apt-get source -qq --print-uris libfido2=1.17.0-2
'http://deb.debian.org/debian/pool/main/libf/libfido2/libfido2_1.17.0-2.dsc' libfido2_1.17.0-2.dsc 2716 SHA256:3f9cfd389d22ef82902bf7ab1d3c80ee731d6961deb09918479a585380401143
'http://deb.debian.org/debian/pool/main/libf/libfido2/libfido2_1.17.0.orig.tar.gz' libfido2_1.17.0.orig.tar.gz 714675 SHA256:c1012c8871d71b65872fd5ff1a9d6b0838a55683a03e85ba97479ce57129c736
'http://deb.debian.org/debian/pool/main/libf/libfido2/libfido2_1.17.0.orig.tar.gz.asc' libfido2_1.17.0.orig.tar.gz.asc 228 SHA256:7ae37a23c2152d5d0760e4a2518c1718da23c3c76f73124aead6a1a2fe00f4da
'http://deb.debian.org/debian/pool/main/libf/libfido2/libfido2_1.17.0-2.debian.tar.xz' libfido2_1.17.0-2.debian.tar.xz 68900 SHA256:9fd18b8c20a102da17f0770ad41356d1511e4239b9cd9f5be22b2aae60b845b1
```

Other potentially useful URLs:

- https://sources.debian.net/src/libfido2/1.17.0-2/ (for browsing the source)
- https://sources.debian.net/src/libfido2/1.17.0-2/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/libfido2/1.17.0-2/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `libgcrypt20=1.12.5-2`

Binary Packages:

- `libgcrypt20:amd64=1.12.5-2`

Licenses: (parsed from: `/usr/share/doc/libgcrypt20/copyright`)

- `GPL-2`
- `LGPL`

Source:

```console
$ apt-get source -qq --print-uris libgcrypt20=1.12.5-2
'http://deb.debian.org/debian/pool/main/libg/libgcrypt20/libgcrypt20_1.12.5-2.dsc' libgcrypt20_1.12.5-2.dsc 2962 SHA256:514540d6c1870181427ea0680a6c9ab8f1c6ade5aeba03aef84d74a02e324f52
'http://deb.debian.org/debian/pool/main/libg/libgcrypt20/libgcrypt20_1.12.5.orig.tar.bz2' libgcrypt20_1.12.5.orig.tar.bz2 4526999 SHA256:e44f3071bd66b6b06b7982af42bef28001984f7ea240f9fa74b575202686cbdd
'http://deb.debian.org/debian/pool/main/libg/libgcrypt20/libgcrypt20_1.12.5.orig.tar.bz2.asc' libgcrypt20_1.12.5.orig.tar.bz2.asc 464 SHA256:6ffdb665373f3164bd816c7e0ba3998ffb9ae7d8aa543743ac6afbca74f7a8fd
'http://deb.debian.org/debian/pool/main/libg/libgcrypt20/libgcrypt20_1.12.5-2.debian.tar.xz' libgcrypt20_1.12.5-2.debian.tar.xz 41180 SHA256:d76078c8199ccb96f8bd282820b33804d09047867df42f6f505722fcfa5c2cd5
```

Other potentially useful URLs:

- https://sources.debian.net/src/libgcrypt20/1.12.5-2/ (for browsing the source)
- https://sources.debian.net/src/libgcrypt20/1.12.5-2/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/libgcrypt20/1.12.5-2/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `libgpg-error=1.62-2`

Binary Packages:

- `libgpg-error0:amd64=1.62-2`

Licenses: (parsed from: `/usr/share/doc/libgpg-error0/copyright`)

- `BSD-3-clause`
- `GPL-3`
- `GPL-3+`
- `LGPL-2.1`
- `LGPL-2.1+`
- `g10-permissive`

Source:

```console
$ apt-get source -qq --print-uris libgpg-error=1.62-2
'http://deb.debian.org/debian/pool/main/libg/libgpg-error/libgpg-error_1.62-2.dsc' libgpg-error_1.62-2.dsc 2969 SHA256:da738afcc41b2c209ce2ec36be853809577e8295ba76cba1e55b35ea04ac4033
'http://deb.debian.org/debian/pool/main/libg/libgpg-error/libgpg-error_1.62.orig.tar.bz2' libgpg-error_1.62.orig.tar.bz2 1144881 SHA256:d83366a8b18ed79fcd8225bf5711bf7091edde40728b6a490b8ad0a7c012efd7
'http://deb.debian.org/debian/pool/main/libg/libgpg-error/libgpg-error_1.62.orig.tar.bz2.asc' libgpg-error_1.62.orig.tar.bz2.asc 265 SHA256:f4db50f2c391189ef8b4ba715800074b1f15fb362c29a79479a0af7787049cb4
'http://deb.debian.org/debian/pool/main/libg/libgpg-error/libgpg-error_1.62-2.debian.tar.xz' libgpg-error_1.62-2.debian.tar.xz 20204 SHA256:a1dc4c1d77ac2253ed203c767192a4590aeada5bb3f01eae09679084315dee16
```

Other potentially useful URLs:

- https://sources.debian.net/src/libgpg-error/1.62-2/ (for browsing the source)
- https://sources.debian.net/src/libgpg-error/1.62-2/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/libgpg-error/1.62-2/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `libheif=1.23.7-2`

Binary Packages:

- `libheif-plugin-dav1d:amd64=1.23.7-2+b1`
- `libheif-plugin-libde265:amd64=1.23.7-2+b1`
- `libheif1:amd64=1.23.7-2+b1`

Licenses: (parsed from: `/usr/share/doc/libheif-plugin-dav1d/copyright`, `/usr/share/doc/libheif-plugin-libde265/copyright`, `/usr/share/doc/libheif1/copyright`)

- `BSD-2-clause`
- `BSD-3-clause`
- `BSD-4-Clause-UC`
- `BSL-1.0`
- `Expat`
- `GPL-3`
- `GPL-3+`
- `LGPL-3`
- `LGPL-3+`

Source:

```console
$ apt-get source -qq --print-uris libheif=1.23.7-2
'http://deb.debian.org/debian/pool/main/libh/libheif/libheif_1.23.7-2.dsc' libheif_1.23.7-2.dsc 3725 SHA256:d12e4ba2360e47eddff3297df4562596629ea2443fcea7a3f01300f548a050dc
'http://deb.debian.org/debian/pool/main/libh/libheif/libheif_1.23.7.orig.tar.gz' libheif_1.23.7.orig.tar.gz 2439383 SHA256:f7483e818503ea6224c8863e4a56ac02c7089021a98472c811c12aa19faf2475
'http://deb.debian.org/debian/pool/main/libh/libheif/libheif_1.23.7-2.debian.tar.xz' libheif_1.23.7-2.debian.tar.xz 18264 SHA256:02fb621a7f60c952e2722054a766ace3cc386b62c55558f99f5ada36c147b11c
```

Other potentially useful URLs:

- https://sources.debian.net/src/libheif/1.23.7-2/ (for browsing the source)
- https://sources.debian.net/src/libheif/1.23.7-2/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/libheif/1.23.7-2/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `libice=2:1.1.1-1`

Binary Packages:

- `libice-dev:amd64=2:1.1.1-1+b2`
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
- `libidn2-dev:amd64=2.3.8-5`

Licenses: (parsed from: `/usr/share/doc/libidn2-0/copyright`, `/usr/share/doc/libidn2-dev/copyright`)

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

### `dpkg` source package: `libksba=1.9.2-2`

Binary Packages:

- `libksba8:amd64=1.9.2-2`

Licenses: (parsed from: `/usr/share/doc/libksba8/copyright`)

- `FSFUL`
- `GPL-3`
- `LGPL-2.1-or-later`

Source:

```console
$ apt-get source -qq --print-uris libksba=1.9.2-2
'http://deb.debian.org/debian/pool/main/libk/libksba/libksba_1.9.2-2.dsc' libksba_1.9.2-2.dsc 2548 SHA256:0ad148e924596848aa3b7429f03da375eb97be85b6fc3a0150893014c2a30e80
'http://deb.debian.org/debian/pool/main/libk/libksba/libksba_1.9.2.orig.tar.bz2' libksba_1.9.2.orig.tar.bz2 768283 SHA256:c7e7cf0fa8c556bcd80758bf2dc842bc023fd07461ea684789029db4252c1122
'http://deb.debian.org/debian/pool/main/libk/libksba/libksba_1.9.2.orig.tar.bz2.asc' libksba_1.9.2.orig.tar.bz2.asc 464 SHA256:c35f650af1f358e0332d325b6b58711e85246624c0372ad92c0ffec297ef5bcd
'http://deb.debian.org/debian/pool/main/libk/libksba/libksba_1.9.2-2.debian.tar.xz' libksba_1.9.2-2.debian.tar.xz 15636 SHA256:c417b68feef17493ce1d0181df1a84efd99fa2088fd99239c014cecb751f29bb
```

Other potentially useful URLs:

- https://sources.debian.net/src/libksba/1.9.2-2/ (for browsing the source)
- https://sources.debian.net/src/libksba/1.9.2-2/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/libksba/1.9.2-2/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `liblqr=0.4.2-2.2`

Binary Packages:

- `liblqr-1-0:amd64=0.4.2-2.2+b1`
- `liblqr-1-0-dev:amd64=0.4.2-2.2+b1`

Licenses: (parsed from: `/usr/share/doc/liblqr-1-0/copyright`, `/usr/share/doc/liblqr-1-0-dev/copyright`)

- `GPL-3`
- `GPLv3`
- `LGPL-3`

Source:

```console
$ apt-get source -qq --print-uris liblqr=0.4.2-2.2
'http://deb.debian.org/debian/pool/main/libl/liblqr/liblqr_0.4.2-2.2.dsc' liblqr_0.4.2-2.2.dsc 1953 SHA256:c56881b7708688812d7b6103e7b6103e9c2108d0e778c4e6f07ef713111549f9
'http://deb.debian.org/debian/pool/main/libl/liblqr/liblqr_0.4.2.orig.tar.gz' liblqr_0.4.2.orig.tar.gz 439884 SHA256:d4c22373432cca749e4326cd41fce365e6ff857c0bfd7a5302b8eb34b69f0336
'http://deb.debian.org/debian/pool/main/libl/liblqr/liblqr_0.4.2-2.2.debian.tar.xz' liblqr_0.4.2-2.2.debian.tar.xz 5788 SHA256:26525ba92ad5e37df54aac6ca14548ae9729b251c1525294ed388d47260d967a
```

Other potentially useful URLs:

- https://sources.debian.net/src/liblqr/0.4.2-2.2/ (for browsing the source)
- https://sources.debian.net/src/liblqr/0.4.2-2.2/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/liblqr/0.4.2-2.2/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `libmaxminddb=1.14.1-1`

Binary Packages:

- `libmaxminddb-dev:amd64=1.14.1-1`
- `libmaxminddb0:amd64=1.14.1-1`

Licenses: (parsed from: `/usr/share/doc/libmaxminddb-dev/copyright`, `/usr/share/doc/libmaxminddb0/copyright`)

- `Apache-2.0`
- `BSD-2-clause`
- `BSD-3-clause`
- `Expat`
- `LGPL-3`
- `LGPL-3.0+`

Source:

```console
$ apt-get source -qq --print-uris libmaxminddb=1.14.1-1
'http://deb.debian.org/debian/pool/main/libm/libmaxminddb/libmaxminddb_1.14.1-1.dsc' libmaxminddb_1.14.1-1.dsc 2235 SHA256:e62cffa6c85535b83b1693f7c63dce161aa611445d88cd50f0ac2b347e961dfa
'http://deb.debian.org/debian/pool/main/libm/libmaxminddb/libmaxminddb_1.14.1.orig.tar.gz' libmaxminddb_1.14.1.orig.tar.gz 455402 SHA256:38b7470af34faad901cb39f1554d2bca33cb21b05f321ac98b71a22d5e035e85
'http://deb.debian.org/debian/pool/main/libm/libmaxminddb/libmaxminddb_1.14.1-1.debian.tar.xz' libmaxminddb_1.14.1-1.debian.tar.xz 6920 SHA256:7048e68ae72d19ed3aeb901bda239619ec9623eda38f6354b0ab800e3fc42b14
```

Other potentially useful URLs:

- https://sources.debian.net/src/libmaxminddb/1.14.1-1/ (for browsing the source)
- https://sources.debian.net/src/libmaxminddb/1.14.1-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/libmaxminddb/1.14.1-1/ (for access to the source package after it no longer exists in the archive)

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

- `libpsl-dev:amd64=0.23.3-1`
- `libpsl5t64:amd64=0.23.3-1`

Licenses: (parsed from: `/usr/share/doc/libpsl-dev/copyright`, `/usr/share/doc/libpsl5t64/copyright`)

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

### `dpkg` source package: `libraw=0.22.3-2`

Binary Packages:

- `libraw25:amd64=0.22.3-2`

Licenses: (parsed from: `/usr/share/doc/libraw25/copyright`)

- `BSD-3-clause`
- `CC-BY-SA-3.0`
- `CDDL-1.0`
- `GPL-2`
- `GPL-2+`
- `GPL-3+ with Autoconf-2.0~Archive exception`
- `LGPL-2.1`

Source:

```console
$ apt-get source -qq --print-uris libraw=0.22.3-2
'http://deb.debian.org/debian/pool/main/libr/libraw/libraw_0.22.3-2.dsc' libraw_0.22.3-2.dsc 2215 SHA256:00ba30a0eb462c5cf75400300fd25ded8c0fa26399b349ab179d86d25905a2bc
'http://deb.debian.org/debian/pool/main/libr/libraw/libraw_0.22.3.orig.tar.gz' libraw_0.22.3.orig.tar.gz 612784 SHA256:fc6b94387df269bdfe4dff4a38740fe703fd8df0c3bae41e294f037cdb3ecd75
'http://deb.debian.org/debian/pool/main/libr/libraw/libraw_0.22.3-2.debian.tar.xz' libraw_0.22.3-2.debian.tar.xz 26164 SHA256:2230b5724058b3d620147081a1a93e36b34356165fd9b1c70945604beab16f0d
```

Other potentially useful URLs:

- https://sources.debian.net/src/libraw/0.22.3-2/ (for browsing the source)
- https://sources.debian.net/src/libraw/0.22.3-2/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/libraw/0.22.3-2/ (for access to the source package after it no longer exists in the archive)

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

### `dpkg` source package: `libselinux=3.12-1`

Binary Packages:

- `libselinux-dev:amd64=3.12-1`
- `libselinux1:amd64=3.12-1`

Licenses: (parsed from: `/usr/share/doc/libselinux-dev/copyright`, `/usr/share/doc/libselinux1/copyright`)

- `GPL-2`
- `public-domain`

Source:

```console
$ apt-get source -qq --print-uris libselinux=3.12-1
'http://deb.debian.org/debian/pool/main/libs/libselinux/libselinux_3.12-1.dsc' libselinux_3.12-1.dsc 2880 SHA256:3ea810592a96f4cb2cf22bccee352baf3104fe1ff0d4716eca2edb4cb1139be5
'http://deb.debian.org/debian/pool/main/libs/libselinux/libselinux_3.12.orig.tar.gz' libselinux_3.12.orig.tar.gz 249741 SHA256:ba3734aca752ddb6cd53cd9f666e7582ee2f55ba8163a09c2c493d0377ac1b49
'http://deb.debian.org/debian/pool/main/libs/libselinux/libselinux_3.12-1.debian.tar.xz' libselinux_3.12-1.debian.tar.xz 53080 SHA256:b9ee7a084c6ca0a56e6a1e8a61843385a8555ffffffb8ac31848efdf8e8a96fe
```

Other potentially useful URLs:

- https://sources.debian.net/src/libselinux/3.12-1/ (for browsing the source)
- https://sources.debian.net/src/libselinux/3.12-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/libselinux/3.12-1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `libsemanage=3.12-1`

Binary Packages:

- `libsemanage-common=3.12-1`
- `libsemanage2:amd64=3.12-1`

Licenses: (parsed from: `/usr/share/doc/libsemanage-common/copyright`, `/usr/share/doc/libsemanage2/copyright`)

- `GPL-2`
- `LGPL-2.1`
- `LGPL-2.1+`

Source:

```console
$ apt-get source -qq --print-uris libsemanage=3.12-1
'http://deb.debian.org/debian/pool/main/libs/libsemanage/libsemanage_3.12-1.dsc' libsemanage_3.12-1.dsc 2771 SHA256:fa46f24e030a2c8329cfec03c83e48aeb917fc7df315a0013b3e034f209aebbe
'http://deb.debian.org/debian/pool/main/libs/libsemanage/libsemanage_3.12.orig.tar.gz' libsemanage_3.12.orig.tar.gz 205181 SHA256:5cd2d16d0369d6b23f7fbcc6895ef74f7d5168d514f3e12394f9452140c8b8f9
'http://deb.debian.org/debian/pool/main/libs/libsemanage/libsemanage_3.12-1.debian.tar.xz' libsemanage_3.12-1.debian.tar.xz 38020 SHA256:3789ede20a976e9a0b220910f01b94a265d0e080329d2e22c357916c9456098a
```

Other potentially useful URLs:

- https://sources.debian.net/src/libsemanage/3.12-1/ (for browsing the source)
- https://sources.debian.net/src/libsemanage/3.12-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/libsemanage/3.12-1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `libsepol=3.12-1`

Binary Packages:

- `libsepol-dev:amd64=3.12-1`
- `libsepol2:amd64=3.12-1`

Licenses: (parsed from: `/usr/share/doc/libsepol-dev/copyright`, `/usr/share/doc/libsepol2/copyright`)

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

- `libsm-dev:amd64=2:1.2.6-1+b2`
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

- `libssh2-1-dev:amd64=1.11.1-6`
- `libssh2-1t64:amd64=1.11.1-6`

Licenses: (parsed from: `/usr/share/doc/libssh2-1-dev/copyright`, `/usr/share/doc/libssh2-1t64/copyright`)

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
- `libtasn1-6-dev:amd64=4.21.0-2+b1`

Licenses: (parsed from: `/usr/share/doc/libtasn1-6/copyright`, `/usr/share/doc/libtasn1-6-dev/copyright`)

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

### `dpkg` source package: `libtool=2.6.2-3`

Binary Packages:

- `libltdl-dev:amd64=2.6.2-3`
- `libltdl7:amd64=2.6.2-3`
- `libtool=2.6.2-3`

Licenses: (parsed from: `/usr/share/doc/libltdl-dev/copyright`, `/usr/share/doc/libltdl7/copyright`, `/usr/share/doc/libtool/copyright`)

- `GFDL-1.3`
- `GFDL-NIV-1.3+`
- `GPL-2`
- `GPL-2+`

Source:

```console
$ apt-get source -qq --print-uris libtool=2.6.2-3
'http://deb.debian.org/debian/pool/main/libt/libtool/libtool_2.6.2-3.dsc' libtool_2.6.2-3.dsc 2524 SHA256:4bc8bc7c24326d3dffb8ce58b26c0fbc13360100bb7a62075ba98c3d32eb2497
'http://deb.debian.org/debian/pool/main/libt/libtool/libtool_2.6.2.orig.tar.xz' libtool_2.6.2.orig.tar.xz 1107468 SHA256:24298b805b633bb8c5f25d0b6f7078c85039e690fc1990a273604e5136cf67b3
'http://deb.debian.org/debian/pool/main/libt/libtool/libtool_2.6.2.orig.tar.xz.asc' libtool_2.6.2.orig.tar.xz.asc 833 SHA256:abb5cfb4304df7b8a2c55a6fcd8a37b6c526816e452ace43e1cf43d4f1c3eac3
'http://deb.debian.org/debian/pool/main/libt/libtool/libtool_2.6.2-3.debian.tar.xz' libtool_2.6.2-3.debian.tar.xz 28272 SHA256:40636feb1d254c6db390f756e5fdea4512f7089674304141aab3ceec03291584
```

Other potentially useful URLs:

- https://sources.debian.net/src/libtool/2.6.2-3/ (for browsing the source)
- https://sources.debian.net/src/libtool/2.6.2-3/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/libtool/2.6.2-3/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `libunistring=1.4.2-1`

Binary Packages:

- `libunistring-dev:amd64=1.4.2-1`
- `libunistring5:amd64=1.4.2-1`

Licenses: (parsed from: `/usr/share/doc/libunistring-dev/copyright`, `/usr/share/doc/libunistring5/copyright`)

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

- `libsharpyuv-dev:amd64=1.6.0-0.1`
- `libsharpyuv0:amd64=1.6.0-0.1`
- `libwebp-dev:amd64=1.6.0-0.1`
- `libwebp7:amd64=1.6.0-0.1`
- `libwebpdecoder3:amd64=1.6.0-0.1`
- `libwebpdemux2:amd64=1.6.0-0.1`
- `libwebpmux3:amd64=1.6.0-0.1`

Licenses: (parsed from: `/usr/share/doc/libsharpyuv-dev/copyright`, `/usr/share/doc/libsharpyuv0/copyright`, `/usr/share/doc/libwebp-dev/copyright`, `/usr/share/doc/libwebp7/copyright`, `/usr/share/doc/libwebpdecoder3/copyright`, `/usr/share/doc/libwebpdemux2/copyright`, `/usr/share/doc/libwebpmux3/copyright`)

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

### `dpkg` source package: `libwmf=0.2.17-1`

Binary Packages:

- `libwmf-0.2-7:amd64=0.2.17-1`
- `libwmf-dev=0.2.17-1`
- `libwmflite-0.2-7:amd64=0.2.17-1`

Licenses: (parsed from: `/usr/share/doc/libwmf-0.2-7/copyright`, `/usr/share/doc/libwmf-dev/copyright`, `/usr/share/doc/libwmflite-0.2-7/copyright`)

- `AGPL-3 with Font exception`
- `AGPL-3.0`
- `GD`
- `ISC`
- `LGPL-2`
- `LGPL-2+`
- `public-domain`

Source:

```console
$ apt-get source -qq --print-uris libwmf=0.2.17-1
'http://deb.debian.org/debian/pool/main/libw/libwmf/libwmf_0.2.17-1.dsc' libwmf_0.2.17-1.dsc 2365 SHA256:09f6461f003180e0f1890aad7bcbf58c834f8e7d8cc63cb28b6694aa1f32a520
'http://deb.debian.org/debian/pool/main/libw/libwmf/libwmf_0.2.17.orig.tar.gz' libwmf_0.2.17.orig.tar.gz 2698410 SHA256:21e2d8be1d5d6ccea50947d49b5b2f5cd0eb53cf1b1100f4806cce0d2464ddab
'http://deb.debian.org/debian/pool/main/libw/libwmf/libwmf_0.2.17-1.debian.tar.xz' libwmf_0.2.17-1.debian.tar.xz 15332 SHA256:097fbe9e2a022e1c30a69cf2af41272f83921dcad06734670ec33d3133bb7b35
```

Other potentially useful URLs:

- https://sources.debian.net/src/libwmf/0.2.17-1/ (for browsing the source)
- https://sources.debian.net/src/libwmf/0.2.17-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/libwmf/0.2.17-1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `libx11=2:1.8.14-1`

Binary Packages:

- `libx11-6:amd64=2:1.8.14-1`
- `libx11-data=2:1.8.14-1`
- `libx11-dev:amd64=2:1.8.14-1`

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

- `libxau-dev:amd64=1:1.0.11-1+b2`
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
- `libxcb1-dev:amd64=1.17.0-2+b2`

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

- `libcrypt-dev:amd64=1:4.5.2+20251210-1`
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

- `libxdmcp-dev:amd64=1:1.1.5-2+b1`
- `libxdmcp6:amd64=1:1.1.5-2+b1`

Licenses: (parsed from: `/usr/share/doc/libxdmcp-dev/copyright`, `/usr/share/doc/libxdmcp6/copyright`)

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

- `libxext-dev:amd64=2:1.3.4-1+b4`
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

### `dpkg` source package: `libxml2=2.15.4+dfsg-1`

Binary Packages:

- `libxml2-16:amd64=2.15.4+dfsg-1+b1`
- `libxml2-dev:amd64=2.15.4+dfsg-1+b1`

Licenses: (parsed from: `/usr/share/doc/libxml2-16/copyright`, `/usr/share/doc/libxml2-dev/copyright`)

- `ISC`
- `MIT-1`

**WARNING:** unable to find source (`apt-get source` failed or returned no results)!  
This is *usually* due to a new package version being released and the old version being removed.

The source package *may* still be available for download from:

- http://snapshot.debian.org/package/libxml2/2.15.4+dfsg-1/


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

### `dpkg` source package: `libxslt=1.1.45-0.1`

Binary Packages:

- `libxslt1-dev:amd64=1.1.45-0.1`
- `libxslt1.1:amd64=1.1.45-0.1`

**WARNING:** unable to detect licenses! (package likely not compliant with DEP-5)  
If source is available (seen below), check the contents of `debian/copyright` within it.


Source:

```console
$ apt-get source -qq --print-uris libxslt=1.1.45-0.1
'http://deb.debian.org/debian/pool/main/libx/libxslt/libxslt_1.1.45-0.1.dsc' libxslt_1.1.45-0.1.dsc 2181 SHA256:1a986a081fa5e01fb0033a93395cf9617a9e589f84b8894a5f15a39a398c5f49
'http://deb.debian.org/debian/pool/main/libx/libxslt/libxslt_1.1.45.orig.tar.xz' libxslt_1.1.45.orig.tar.xz 1519992 SHA256:9acfe68419c4d06a45c550321b3212762d92f41465062ca4ea19e632ee5d216e
'http://deb.debian.org/debian/pool/main/libx/libxslt/libxslt_1.1.45-0.1.debian.tar.xz' libxslt_1.1.45-0.1.debian.tar.xz 26428 SHA256:89a7eb1d86dad60b429c75c640197d91add0dd45acd06db485769837eee8930e
```

Other potentially useful URLs:

- https://sources.debian.net/src/libxslt/1.1.45-0.1/ (for browsing the source)
- https://sources.debian.net/src/libxslt/1.1.45-0.1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/libxslt/1.1.45-0.1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `libxt=1:1.3.1-1`

Binary Packages:

- `libxt-dev:amd64=1:1.3.1-1`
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

### `dpkg` source package: `libyaml=0.2.7-1`

Binary Packages:

- `libyaml-0-2:amd64=0.2.7-1`
- `libyaml-dev:amd64=0.2.7-1`

Licenses: (parsed from: `/usr/share/doc/libyaml-0-2/copyright`, `/usr/share/doc/libyaml-dev/copyright`)

- `Expat`
- `permissive`

Source:

```console
$ apt-get source -qq --print-uris libyaml=0.2.7-1
'http://deb.debian.org/debian/pool/main/liby/libyaml/libyaml_0.2.7-1.dsc' libyaml_0.2.7-1.dsc 2040 SHA256:d14d53177e339f02261907e13c2fa448a9d26dec92c5bc76fce53946d86f7034
'http://deb.debian.org/debian/pool/main/liby/libyaml/libyaml_0.2.7.orig.tar.gz' libyaml_0.2.7.orig.tar.gz 121850 SHA256:7f76964485c67dc4e1537fdfd4ad5c8772bcef501c5451b617e43f831034994e
'http://deb.debian.org/debian/pool/main/liby/libyaml/libyaml_0.2.7-1.debian.tar.xz' libyaml_0.2.7-1.debian.tar.xz 5848 SHA256:2e810869a6117e5c115360af6731e1b4f43bc1005c8f7b4f022662362b76d297
```

Other potentially useful URLs:

- https://sources.debian.net/src/libyaml/0.2.7-1/ (for browsing the source)
- https://sources.debian.net/src/libyaml/0.2.7-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/libyaml/0.2.7-1/ (for access to the source package after it no longer exists in the archive)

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

### `dpkg` source package: `lz4=1.11.1-2`

Binary Packages:

- `liblz4-1:amd64=1.11.1-2`

Licenses: (parsed from: `/usr/share/doc/liblz4-1/copyright`)

- `BSD-2-clause`
- `CC0`
- `CC0-1.0`
- `GPL-2`
- `GPL-2+`
- `LPD-document`

Source:

```console
$ apt-get source -qq --print-uris lz4=1.11.1-2
'http://deb.debian.org/debian/pool/main/l/lz4/lz4_1.11.1-2.dsc' lz4_1.11.1-2.dsc 2065 SHA256:889553ebfbd93430d428637c719f7816c5cf10f1c46d76709ab72dd6f3d89a6b
'http://deb.debian.org/debian/pool/main/l/lz4/lz4_1.11.1.orig.tar.gz' lz4_1.11.1.orig.tar.gz 553363 SHA256:683fed08a844ad012196381e40badf80c0bbe4962959761416d41c9e67d77ec7
'http://deb.debian.org/debian/pool/main/l/lz4/lz4_1.11.1-2.debian.tar.xz' lz4_1.11.1-2.debian.tar.xz 13280 SHA256:4ce7aabcf2a00c6b893728c181a68d267ace218faaeb10e24fbff93fd78e6e1d
```

Other potentially useful URLs:

- https://sources.debian.net/src/lz4/1.11.1-2/ (for browsing the source)
- https://sources.debian.net/src/lz4/1.11.1-2/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/lz4/1.11.1-2/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `m4=1.4.21-1`

Binary Packages:

- `m4=1.4.21-1`

Licenses: (parsed from: `/usr/share/doc/m4/copyright`)

- `GFDL`
- `GPL`

Source:

```console
$ apt-get source -qq --print-uris m4=1.4.21-1
'http://deb.debian.org/debian/pool/main/m/m4/m4_1.4.21-1.dsc' m4_1.4.21-1.dsc 1783 SHA256:b2fcae1991d63b8cfd32f20937b0c2f956702e673b405f7c9fa46b8320b921ff
'http://deb.debian.org/debian/pool/main/m/m4/m4_1.4.21.orig.tar.xz' m4_1.4.21.orig.tar.xz 2080016 SHA256:f25c6ab51548a73a75558742fb031e0625d6485fe5f9155949d6486a2408ab66
'http://deb.debian.org/debian/pool/main/m/m4/m4_1.4.21.orig.tar.xz.asc' m4_1.4.21.orig.tar.xz.asc 488 SHA256:e8c5fb8a54f98c9f9504423ce99279a4e4365e30010a67e13e099a3e8242b8f2
'http://deb.debian.org/debian/pool/main/m/m4/m4_1.4.21-1.debian.tar.xz' m4_1.4.21-1.debian.tar.xz 17296 SHA256:000df03068f06b7a475b4c2652bbd73a54b5df371687567d19b8a3728de726cd
```

Other potentially useful URLs:

- https://sources.debian.net/src/m4/1.4.21-1/ (for browsing the source)
- https://sources.debian.net/src/m4/1.4.21-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/m4/1.4.21-1/ (for access to the source package after it no longer exists in the archive)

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

### `dpkg` source package: `mariadb=1:11.8.10+ds-2`

Binary Packages:

- `libmariadb-dev:amd64=1:11.8.10+ds-2`
- `libmariadb-dev-compat:amd64=1:11.8.10+ds-2`
- `libmariadb3:amd64=1:11.8.10+ds-2`
- `mariadb-common=1:11.8.10+ds-2`

Licenses: (parsed from: `/usr/share/doc/libmariadb-dev/copyright`, `/usr/share/doc/libmariadb-dev-compat/copyright`, `/usr/share/doc/libmariadb3/copyright`, `/usr/share/doc/mariadb-common/copyright`)

- `Artistic`
- `BSD-2-Clause`
- `BSD-2-clause`
- `BSD-3-Clause`
- `BSD-3-clause`
- `GPL-2`
- `GPL-2+`
- `GPL-2+-with-bison-exception`
- `GPL-3+-with-bison-exception`
- `LGPL-2`
- `LGPL-2+`
- `LGPL-2.1`
- `LGPL-2.1+`
- `SWsoft`
- `public-domain`
- `zlib/libpng`

Source:

```console
$ apt-get source -qq --print-uris mariadb=1:11.8.10+ds-2
'http://deb.debian.org/debian/pool/main/m/mariadb/mariadb_11.8.10%2bds-2.dsc' mariadb_11.8.10+ds-2.dsc 5351 SHA256:7fed8640159e945d6c144c77faf5e720be7d854238b400daa9a4e64b3f01d938
'http://deb.debian.org/debian/pool/main/m/mariadb/mariadb_11.8.10%2bds.orig.tar.xz' mariadb_11.8.10+ds.orig.tar.xz 42353460 SHA256:1eea13a37198cdcbf0965355c2a1deaad99128781a3a6d0b12de4286753a686f
'http://deb.debian.org/debian/pool/main/m/mariadb/mariadb_11.8.10%2bds-2.debian.tar.xz' mariadb_11.8.10+ds-2.debian.tar.xz 308652 SHA256:1a5fac1c18ad2c8c5414cca509c09eb14f087cae7321082aa68e9c2a4960c1c7
```

Other potentially useful URLs:

- https://sources.debian.net/src/mariadb/1:11.8.10+ds-2/ (for browsing the source)
- https://sources.debian.net/src/mariadb/1:11.8.10+ds-2/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/mariadb/1:11.8.10+ds-2/ (for access to the source package after it no longer exists in the archive)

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

### `dpkg` source package: `media-types=14.0.0`

Binary Packages:

- `media-types=14.0.0`

Licenses: (parsed from: `/usr/share/doc/media-types/copyright`)

- `ad-hoc`

Source:

```console
$ apt-get source -qq --print-uris media-types=14.0.0
'http://deb.debian.org/debian/pool/main/m/media-types/media-types_14.0.0.dsc' media-types_14.0.0.dsc 1917 SHA256:a81f910e05176114f966815e900fc6eed2b6c144ae3a234cb39e0c6b757a3ef2
'http://deb.debian.org/debian/pool/main/m/media-types/media-types_14.0.0.tar.xz' media-types_14.0.0.tar.xz 65204 SHA256:d5877ac8c1fa3661b3c9ace293ae154c844fad686786f085e954c014f7e73f4d
```

Other potentially useful URLs:

- https://sources.debian.net/src/media-types/14.0.0/ (for browsing the source)
- https://sources.debian.net/src/media-types/14.0.0/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/media-types/14.0.0/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `mercurial=7.2.6-2`

Binary Packages:

- `mercurial=7.2.6-2`
- `mercurial-common=7.2.6-2`

Licenses: (parsed from: `/usr/share/doc/mercurial/copyright`, `/usr/share/doc/mercurial-common/copyright`)

- `GPL-2`
- `GPL-2+`
- `LGPL-2.1`
- `LGPL-2.1+`

Source:

```console
$ apt-get source -qq --print-uris mercurial=7.2.6-2
'http://deb.debian.org/debian/pool/main/m/mercurial/mercurial_7.2.6-2.dsc' mercurial_7.2.6-2.dsc 2952 SHA256:abc930bcf47c4448ce983841b7baecc2d93a685be00dd7214af29ba9bb16cc60
'http://deb.debian.org/debian/pool/main/m/mercurial/mercurial_7.2.6.orig.tar.gz' mercurial_7.2.6.orig.tar.gz 9456543 SHA256:925cae0dda1a97406ef999e53c92a1d18ef375add42e2d35415bf48115a31799
'http://deb.debian.org/debian/pool/main/m/mercurial/mercurial_7.2.6.orig.tar.gz.asc' mercurial_7.2.6.orig.tar.gz.asc 659 SHA256:40e555cf27795d6403730cbc1b109f1b01d228f5e36c249e764e18316ba59ea4
'http://deb.debian.org/debian/pool/main/m/mercurial/mercurial_7.2.6-2.debian.tar.xz' mercurial_7.2.6-2.debian.tar.xz 57292 SHA256:d3d9c468f0b973670c52483f1cd291d270431ebedad9d8debce750e7a2207b2b
```

Other potentially useful URLs:

- https://sources.debian.net/src/mercurial/7.2.6-2/ (for browsing the source)
- https://sources.debian.net/src/mercurial/7.2.6-2/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/mercurial/7.2.6-2/ (for access to the source package after it no longer exists in the archive)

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

### `dpkg` source package: `mysql-defaults=1.1.1`

Binary Packages:

- `default-libmysqlclient-dev:amd64=1.1.1+b1`
- `mysql-common=5.8+1.1.1`

Licenses: (parsed from: `/usr/share/doc/default-libmysqlclient-dev/copyright`, `/usr/share/doc/mysql-common/copyright`)

- `GPL-2`
- `GPL-2+`

Source:

```console
$ apt-get source -qq --print-uris mysql-defaults=1.1.1
'http://deb.debian.org/debian/pool/main/m/mysql-defaults/mysql-defaults_1.1.1.dsc' mysql-defaults_1.1.1.dsc 2202 SHA256:4fd91907a56a2251e2e0dc0faa37c52299a2ae8d68e457cd250ac29d160090f1
'http://deb.debian.org/debian/pool/main/m/mysql-defaults/mysql-defaults_1.1.1.tar.xz' mysql-defaults_1.1.1.tar.xz 7460 SHA256:054d8da3bfd3419081a7ccb795ad614c235e8aa06674c5588cb88973467c1cdc
```

Other potentially useful URLs:

- https://sources.debian.net/src/mysql-defaults/1.1.1/ (for browsing the source)
- https://sources.debian.net/src/mysql-defaults/1.1.1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/mysql-defaults/1.1.1/ (for access to the source package after it no longer exists in the archive)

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

### `dpkg` source package: `netbase=6.6`

Binary Packages:

- `netbase=6.6`

Licenses: (parsed from: `/usr/share/doc/netbase/copyright`)

- `GPL-2`

Source:

```console
$ apt-get source -qq --print-uris netbase=6.6
'http://deb.debian.org/debian/pool/main/n/netbase/netbase_6.6.dsc' netbase_6.6.dsc 1785 SHA256:7b39b2de4d6b7e39b9c872dbdca4d166f5dafbde80e14809d5a8e4b98743d244
'http://deb.debian.org/debian/pool/main/n/netbase/netbase_6.6.tar.xz' netbase_6.6.tar.xz 32228 SHA256:31f7e8a37f3f07010e484f74bcbee503923b38d1a36c6a11326b804acc07224e
```

Other potentially useful URLs:

- https://sources.debian.net/src/netbase/6.6/ (for browsing the source)
- https://sources.debian.net/src/netbase/6.6/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/netbase/6.6/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `nettle=3.10.2-1`

Binary Packages:

- `libhogweed6t64:amd64=3.10.2-1+b1`
- `libnettle8t64:amd64=3.10.2-1+b1`
- `nettle-dev:amd64=3.10.2-1+b1`

Licenses: (parsed from: `/usr/share/doc/libhogweed6t64/copyright`, `/usr/share/doc/libnettle8t64/copyright`, `/usr/share/doc/nettle-dev/copyright`)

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
- `libnghttp2-dev:amd64=1.71.0-1`

Licenses: (parsed from: `/usr/share/doc/libnghttp2-14/copyright`, `/usr/share/doc/libnghttp2-dev/copyright`)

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
- `libnghttp3-dev:amd64=1.17.0-1`

Licenses: (parsed from: `/usr/share/doc/libnghttp3-9/copyright`, `/usr/share/doc/libnghttp3-dev/copyright`)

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
- `libngtcp2-crypto-gnutls8:amd64=1.24.0-1`
- `libngtcp2-crypto-ossl-dev:amd64=1.24.0-1`
- `libngtcp2-crypto-ossl0:amd64=1.24.0-1`
- `libngtcp2-dev:amd64=1.24.0-1`

Licenses: (parsed from: `/usr/share/doc/libngtcp2-16/copyright`, `/usr/share/doc/libngtcp2-crypto-gnutls8/copyright`, `/usr/share/doc/libngtcp2-crypto-ossl-dev/copyright`, `/usr/share/doc/libngtcp2-crypto-ossl0/copyright`, `/usr/share/doc/libngtcp2-dev/copyright`)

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

### `dpkg` source package: `npth=1.8-4`

Binary Packages:

- `libnpth0t64:amd64=1.8-4`

Licenses: (parsed from: `/usr/share/doc/libnpth0t64/copyright`)

- `LGPL-2.1`
- `LGPL-2.1+`

Source:

```console
$ apt-get source -qq --print-uris npth=1.8-4
'http://deb.debian.org/debian/pool/main/n/npth/npth_1.8-4.dsc' npth_1.8-4.dsc 2188 SHA256:9691e28c7bcdd7c9bd41e539f89936d084ebb710a8d4107d9a77dddb1684d565
'http://deb.debian.org/debian/pool/main/n/npth/npth_1.8.orig.tar.bz2' npth_1.8.orig.tar.bz2 317739 SHA256:8bd24b4f23a3065d6e5b26e98aba9ce783ea4fd781069c1b35d149694e90ca3e
'http://deb.debian.org/debian/pool/main/n/npth/npth_1.8.orig.tar.bz2.asc' npth_1.8.orig.tar.bz2.asc 390 SHA256:1a2bd2f85ad832d5166e616cbf336b072c6bdc20335146c5adccd3e2795a24bc
'http://deb.debian.org/debian/pool/main/n/npth/npth_1.8-4.debian.tar.xz' npth_1.8-4.debian.tar.xz 8936 SHA256:fe8e0bb63e3242f3ef8929d6ef13af820ae457de66e844d58ad7134a33353971
```

Other potentially useful URLs:

- https://sources.debian.net/src/npth/1.8-4/ (for browsing the source)
- https://sources.debian.net/src/npth/1.8-4/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/npth/1.8-4/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `openexr=3.4.16+ds-1`

Binary Packages:

- `libopenexr-3-4-33:amd64=3.4.16+ds-1+b1`
- `libopenexr-dev=3.4.16+ds-1+b1`

Licenses: (parsed from: `/usr/share/doc/libopenexr-3-4-33/copyright`, `/usr/share/doc/libopenexr-dev/copyright`)

- `BSD-3-clause`
- `openexr`

Source:

```console
$ apt-get source -qq --print-uris openexr=3.4.16+ds-1
'http://deb.debian.org/debian/pool/main/o/openexr/openexr_3.4.16%2bds-1.dsc' openexr_3.4.16+ds-1.dsc 2004 SHA256:a70938090585da5b1be57e1c5ec4fed8f1c2dc73f29e182e75f528e6b312a32a
'http://deb.debian.org/debian/pool/main/o/openexr/openexr_3.4.16%2bds.orig.tar.xz' openexr_3.4.16+ds.orig.tar.xz 20599088 SHA256:1ed724eb5bd0ea90fd4083ca2c4440e06d524a3af477dd295e54614ea0e63949
'http://deb.debian.org/debian/pool/main/o/openexr/openexr_3.4.16%2bds-1.debian.tar.xz' openexr_3.4.16+ds-1.debian.tar.xz 20996 SHA256:fbad76516a178251b0f4a78b08c9d50cafb0e16c808dff41c3ad813810af1a63
```

Other potentially useful URLs:

- https://sources.debian.net/src/openexr/3.4.16+ds-1/ (for browsing the source)
- https://sources.debian.net/src/openexr/3.4.16+ds-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/openexr/3.4.16+ds-1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `openjpeg2=2.5.4-1.1`

Binary Packages:

- `libopenjp2-7:amd64=2.5.4-1.1`
- `libopenjp2-7-dev:amd64=2.5.4-1.1`

Licenses: (parsed from: `/usr/share/doc/libopenjp2-7/copyright`, `/usr/share/doc/libopenjp2-7-dev/copyright`)

- `BSD-2`
- `BSD-3`
- `LIBPNG`
- `LIBTIFF`
- `LIBTIFF-GLARSON`
- `LIBTIFF-PIXAR`
- `MIT`
- `ZLIB`

Source:

```console
$ apt-get source -qq --print-uris openjpeg2=2.5.4-1.1
'http://deb.debian.org/debian/pool/main/o/openjpeg2/openjpeg2_2.5.4-1.1.dsc' openjpeg2_2.5.4-1.1.dsc 2606 SHA256:39545c11967f2a4468105a4074fa93810a57a445fafcc0180aa123676194b7ab
'http://deb.debian.org/debian/pool/main/o/openjpeg2/openjpeg2_2.5.4.orig.tar.xz' openjpeg2_2.5.4.orig.tar.xz 1395184 SHA256:6f6cf917e9587bc2df83aee5b51aa22dd56111640b3bad290b93443b6a4682b7
'http://deb.debian.org/debian/pool/main/o/openjpeg2/openjpeg2_2.5.4-1.1.debian.tar.xz' openjpeg2_2.5.4-1.1.debian.tar.xz 16116 SHA256:d01df7527cd2ed2a332284fa81d68af2783e9706d83f08dc90402b4fee3a71ed
```

Other potentially useful URLs:

- https://sources.debian.net/src/openjpeg2/2.5.4-1.1/ (for browsing the source)
- https://sources.debian.net/src/openjpeg2/2.5.4-1.1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/openjpeg2/2.5.4-1.1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `openjph=0.33.0-1`

Binary Packages:

- `libopenjph-dev:amd64=0.33.0-1`
- `libopenjph0.33:amd64=0.33.0-1`

Licenses: (parsed from: `/usr/share/doc/libopenjph-dev/copyright`, `/usr/share/doc/libopenjph0.33/copyright`)

- `BSD-2-clause`
- `Expat`

Source:

```console
$ apt-get source -qq --print-uris openjph=0.33.0-1
'http://deb.debian.org/debian/pool/main/o/openjph/openjph_0.33.0-1.dsc' openjph_0.33.0-1.dsc 2172 SHA256:29e0aa9f81f5db67a39ee6c1df1c2931945ade738d12fc2a91dc45fb8502fef1
'http://deb.debian.org/debian/pool/main/o/openjph/openjph_0.33.0.orig.tar.gz' openjph_0.33.0.orig.tar.gz 585050 SHA256:309d6683e9e92880381e03b8e0841f884923c721ae674d6630acc61d518b3a66
'http://deb.debian.org/debian/pool/main/o/openjph/openjph_0.33.0-1.debian.tar.xz' openjph_0.33.0-1.debian.tar.xz 6168 SHA256:4f4dff5b4757b7a471581555c2b2810194d1a4f30058d57d5c07c69457890529
```

Other potentially useful URLs:

- https://sources.debian.net/src/openjph/0.33.0-1/ (for browsing the source)
- https://sources.debian.net/src/openjph/0.33.0-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/openjph/0.33.0-1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `openldap=2.6.14+dfsg-2`

Binary Packages:

- `libldap-dev:amd64=2.6.14+dfsg-2+b1`
- `libldap2:amd64=2.6.14+dfsg-2+b1`

Licenses: (parsed from: `/usr/share/doc/libldap-dev/copyright`, `/usr/share/doc/libldap2/copyright`)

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

### `dpkg` source package: `openssh=1:10.6p2-1`

Binary Packages:

- `openssh-client=1:10.6p2-1`
- `openssh-common=1:10.6p2-1`

Licenses: (parsed from: `/usr/share/doc/openssh-client/copyright`, `/usr/share/doc/openssh-common/copyright`)

- `BSD-2-clause`
- `BSD-3-clause`
- `Expat`
- `Expat-with-advertising-restriction`
- `FSFULLR`
- `FSFULLRWD`
- `GPL-2`
- `GPL-2+`
- `ISC`
- `Krovetz-BSD-style`
- `Mazieres-BSD-style`
- `OpenSSH`
- `Powell-BSD-style`
- `X11`
- `curl`
- `public-domain`

Source:

```console
$ apt-get source -qq --print-uris openssh=1:10.6p2-1
'http://deb.debian.org/debian/pool/main/o/openssh/openssh_10.6p2-1.dsc' openssh_10.6p2-1.dsc 3388 SHA256:06bd15f83361804d3061732039b8117dfd53d209db2073356592d647b658fa49
'http://deb.debian.org/debian/pool/main/o/openssh/openssh_10.6p2.orig.tar.xz' openssh_10.6p2.orig.tar.xz 1654052 SHA256:20e8db19f30863121a539f469012711ba9333cbcbc3bf6b3fd493308d77a7d61
'http://deb.debian.org/debian/pool/main/o/openssh/openssh_10.6p2-1.debian.tar.xz' openssh_10.6p2-1.debian.tar.xz 189996 SHA256:81b5c5c9e17a1212b71427b4d8b0c0d49c0b6e91c9c1a18a3cf114585464faf8
```

Other potentially useful URLs:

- https://sources.debian.net/src/openssh/1:10.6p2-1/ (for browsing the source)
- https://sources.debian.net/src/openssh/1:10.6p2-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/openssh/1:10.6p2-1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `openssl=3.6.5-2`

Binary Packages:

- `libssl-dev:amd64=3.6.5-2`
- `libssl3t64:amd64=3.6.5-2`
- `openssl=3.6.5-2`
- `openssl-provider-legacy=3.6.5-2`

Licenses: (parsed from: `/usr/share/doc/libssl-dev/copyright`, `/usr/share/doc/libssl3t64/copyright`, `/usr/share/doc/openssl/copyright`, `/usr/share/doc/openssl-provider-legacy/copyright`)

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

- `libp11-kit-dev:amd64=0.26.6-2`
- `libp11-kit0:amd64=0.26.6-2`

Licenses: (parsed from: `/usr/share/doc/libp11-kit-dev/copyright`, `/usr/share/doc/libp11-kit0/copyright`)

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

### `dpkg` source package: `pinentry=1.3.3-3`

Binary Packages:

- `pinentry-curses=1.3.3-3`

Licenses: (parsed from: `/usr/share/doc/pinentry-curses/copyright`)

- `FSFULL`
- `FSFULLR`
- `FSFULLRWD`
- `GPL-2`
- `GPL-2+`
- `GPL-2+ with Autoconf-data exception`
- `GPL-3`
- `GPL-3+`
- `GPL-3+ with Autoconf-data exception`
- `LGPL-2`
- `LGPL-2+`
- `LGPL-3`
- `LGPL-3+`
- `QPL`
- `X11`

Source:

```console
$ apt-get source -qq --print-uris pinentry=1.3.3-3
'http://deb.debian.org/debian/pool/main/p/pinentry/pinentry_1.3.3-3.dsc' pinentry_1.3.3-3.dsc 2702 SHA256:94bccff4bd66997db0129981356270ed28fb9d6d7d82a7db0ad920fc3009c0df
'http://deb.debian.org/debian/pool/main/p/pinentry/pinentry_1.3.3.orig.tar.bz2' pinentry_1.3.3.orig.tar.bz2 620687 SHA256:c2970f16d6afb66ecddfca767d743936c86239bff936eed7fd7597a678414b63
'http://deb.debian.org/debian/pool/main/p/pinentry/pinentry_1.3.3.orig.tar.bz2.asc' pinentry_1.3.3.orig.tar.bz2.asc 265 SHA256:7380fd4b3ee73a8afa3eec0f14b1c25284f9be4351b4975eb5fb4cd1ec8a1fa1
'http://deb.debian.org/debian/pool/main/p/pinentry/pinentry_1.3.3-3.debian.tar.xz' pinentry_1.3.3-3.debian.tar.xz 22696 SHA256:aa250d189101f7dc5175ffbc1e4005a6c21834d09962b17506baa7416b81e9d1
```

Other potentially useful URLs:

- https://sources.debian.net/src/pinentry/1.3.3-3/ (for browsing the source)
- https://sources.debian.net/src/pinentry/1.3.3-3/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/pinentry/1.3.3-3/ (for access to the source package after it no longer exists in the archive)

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

### `dpkg` source package: `postgresql-19=19.0-2`

Binary Packages:

- `libpq-dev=19.0-2+b1`
- `libpq5:amd64=19.0-2+b1`

Licenses: (parsed from: `/usr/share/doc/libpq-dev/copyright`, `/usr/share/doc/libpq5/copyright`)

- `APACHE-2-LLVM-EXCEPTIONS`
- `Apache-2.0`
- `Artistic`
- `BSD-2-clause`
- `BSD-3-Clause`
- `BSD-3-clause`
- `BSL-1.0`
- `Custom-Unicode`
- `Custom-Whitley`
- `Custom-pg_dump`
- `Custom-regex`
- `GPL-1`
- `PostgreSQL`
- `Tcl`
- `double-metaphone`

Source:

```console
$ apt-get source -qq --print-uris postgresql-19=19.0-2
'http://deb.debian.org/debian/pool/main/p/postgresql-19/postgresql-19_19.0-2.dsc' postgresql-19_19.0-2.dsc 4934 SHA256:5471502796ef6663f18f05bf6842681fcd6a7796a4bba8915b05e4e385a1b748
'http://deb.debian.org/debian/pool/main/p/postgresql-19/postgresql-19_19.0.orig.tar.bz2' postgresql-19_19.0.orig.tar.bz2 23982241 SHA256:a89fd70efbad6a08c7dbed8d4872e3af30170d9e5ca9dc7906523be95b4e692d
'http://deb.debian.org/debian/pool/main/p/postgresql-19/postgresql-19_19.0-2.debian.tar.xz' postgresql-19_19.0-2.debian.tar.xz 25008 SHA256:6ca2a5fa83455628022ee0ad1d8f5d7bcd98e89ceec809aa88cbb52e378fe849
```

Other potentially useful URLs:

- https://sources.debian.net/src/postgresql-19/19.0-2/ (for browsing the source)
- https://sources.debian.net/src/postgresql-19/19.0-2/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/postgresql-19/19.0-2/ (for access to the source package after it no longer exists in the archive)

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

### `dpkg` source package: `python-cffi=2.1.1-2`

Binary Packages:

- `python3-cffi-backend:amd64=2.1.1-2`

Licenses: (parsed from: `/usr/share/doc/python3-cffi-backend/copyright`)

- `Expat`

Source:

```console
$ apt-get source -qq --print-uris python-cffi=2.1.1-2
'http://deb.debian.org/debian/pool/main/p/python-cffi/python-cffi_2.1.1-2.dsc' python-cffi_2.1.1-2.dsc 2519 SHA256:c77b616d1db727147cd2f727586170a2df7b7d3301e6348d6a95b238e89b9626
'http://deb.debian.org/debian/pool/main/p/python-cffi/python-cffi_2.1.1.orig.tar.gz' python-cffi_2.1.1.orig.tar.gz 530807 SHA256:dd31f52ea1086513bb9df30f8fcee9b8918323ae067a3d5b78bc826a000712be
'http://deb.debian.org/debian/pool/main/p/python-cffi/python-cffi_2.1.1-2.debian.tar.xz' python-cffi_2.1.1-2.debian.tar.xz 8796 SHA256:f87cb804fa30409f1d0b576c0d60170b09aeb6dd471cd27cfe8153d0ec87ad12
```

Other potentially useful URLs:

- https://sources.debian.net/src/python-cffi/2.1.1-2/ (for browsing the source)
- https://sources.debian.net/src/python-cffi/2.1.1-2/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/python-cffi/2.1.1-2/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `python-packaging=26.3-1`

Binary Packages:

- `python3-packaging=26.3-1`

Licenses: (parsed from: `/usr/share/doc/python3-packaging/copyright`)

- `Apache-2.0`
- `BSD-2-clause`
- `BSD-3-clause`
- `Expat`

Source:

```console
$ apt-get source -qq --print-uris python-packaging=26.3-1
'http://deb.debian.org/debian/pool/main/p/python-packaging/python-packaging_26.3-1.dsc' python-packaging_26.3-1.dsc 2636 SHA256:2ec4adc5d3fec85da4338ad9e400c114b4d78f622d681766485795ac4faa536d
'http://deb.debian.org/debian/pool/main/p/python-packaging/python-packaging_26.3.orig.tar.gz' python-packaging_26.3.orig.tar.gz 313412 SHA256:94edc256424af38762eb31306eed28beb9f0efc50a8837492c9d6fd6004aed79
'http://deb.debian.org/debian/pool/main/p/python-packaging/python-packaging_26.3-1.debian.tar.xz' python-packaging_26.3-1.debian.tar.xz 4708 SHA256:1dbfee41155e68730e7b921704c04e0b3f953066e945700eb558a401b036f05d
```

Other potentially useful URLs:

- https://sources.debian.net/src/python-packaging/26.3-1/ (for browsing the source)
- https://sources.debian.net/src/python-packaging/26.3-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/python-packaging/26.3-1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `python-zstandard=0.26.0-1`

Binary Packages:

- `python3-zstandard=0.26.0-1`

Licenses: (parsed from: `/usr/share/doc/python3-zstandard/copyright`)

- `BSD-3-Clause`
- `CC0-1.0`
- `Expat`
- `GPL-2`
- `GPL-2.0-only`

Source:

```console
$ apt-get source -qq --print-uris python-zstandard=0.26.0-1
'http://deb.debian.org/debian/pool/main/p/python-zstandard/python-zstandard_0.26.0-1.dsc' python-zstandard_0.26.0-1.dsc 3060 SHA256:9d982b554a97717d46f957c8477da4d256ad9274b90d7ef8abdfec151aa118cc
'http://deb.debian.org/debian/pool/main/p/python-zstandard/python-zstandard_0.26.0.orig.tar.gz' python-zstandard_0.26.0.orig.tar.gz 804960 SHA256:00302de13608d8b6c9fe6f7ce51d30607427804b6879d047f2e6394bf2482a3a
'http://deb.debian.org/debian/pool/main/p/python-zstandard/python-zstandard_0.26.0-1.debian.tar.xz' python-zstandard_0.26.0-1.debian.tar.xz 9108 SHA256:7a9ad12c3905be20cddc3b00e99f36a625f5b43ae2f65ac685355da2a353d371
```

Other potentially useful URLs:

- https://sources.debian.net/src/python-zstandard/0.26.0-1/ (for browsing the source)
- https://sources.debian.net/src/python-zstandard/0.26.0-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/python-zstandard/0.26.0-1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `python3-defaults=3.14.8-1`

Binary Packages:

- `libpython3-stdlib:amd64=3.14.8-1`
- `python3=3.14.8-1`
- `python3-minimal=3.14.8-1`

**WARNING:** unable to detect licenses! (package likely not compliant with DEP-5)  
If source is available (seen below), check the contents of `debian/copyright` within it.


Source:

```console
$ apt-get source -qq --print-uris python3-defaults=3.14.8-1
'http://deb.debian.org/debian/pool/main/p/python3-defaults/python3-defaults_3.14.8-1.dsc' python3-defaults_3.14.8-1.dsc 3078 SHA256:666f0df823c6baa90ef6f71fe1016ba94cad042836a2690a24ef1c307fe97e48
'http://deb.debian.org/debian/pool/main/p/python3-defaults/python3-defaults_3.14.8-1.tar.gz' python3-defaults_3.14.8-1.tar.gz 148244 SHA256:e82c0c11099edd32603a6ad2129a24ddc59072c292ed89505a204cfb770f6bf2
```

Other potentially useful URLs:

- https://sources.debian.net/src/python3-defaults/3.14.8-1/ (for browsing the source)
- https://sources.debian.net/src/python3-defaults/3.14.8-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/python3-defaults/3.14.8-1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `python3.14=3.14.11-2`

Binary Packages:

- `libpython3.14-minimal:amd64=3.14.11-2`
- `libpython3.14-stdlib:amd64=3.14.11-2`
- `python3.14=3.14.11-2`
- `python3.14-minimal=3.14.11-2`

Licenses: (parsed from: `/usr/share/doc/libpython3.14-minimal/copyright`, `/usr/share/doc/libpython3.14-stdlib/copyright`, `/usr/share/doc/python3.14/copyright`, `/usr/share/doc/python3.14-minimal/copyright`)

- `* Permission to use this software in any way is granted without`
- `By obtaining, using, and/or copying this software and/or its`
- `GPL-2`
- `Permission  is  hereby granted,  free  of charge,  to  any person`
- `Permission is hereby granted, free of charge, to any person obtaining`
- `Permission to use, copy, modify,`
- `Redistribution`
- `This software is provided 'as-is', without any express`
- `This software is provided as-is, without express`
- `binary forms, with`
- `distribute this software`
- `distribute this software and`
- `distribute this software for any`
- `implied`
- `its`
- `use in source`
- `without`

Source:

```console
$ apt-get source -qq --print-uris python3.14=3.14.11-2
'http://deb.debian.org/debian/pool/main/p/python3.14/python3.14_3.14.11-2.dsc' python3.14_3.14.11-2.dsc 4096 SHA256:96ec3cc381bc56a483cdd8f89417a548fd2678e235509d47c3da1a3726dde7c1
'http://deb.debian.org/debian/pool/main/p/python3.14/python3.14_3.14.11.orig.tar.xz' python3.14_3.14.11.orig.tar.xz 24249692 SHA256:700b6544c39dab58dcde2d9358e77a3408995aa1bf9fa6eb51105432fe4e6335
'http://deb.debian.org/debian/pool/main/p/python3.14/python3.14_3.14.11-2.debian.tar.xz' python3.14_3.14.11-2.debian.tar.xz 261608 SHA256:90500d1fc7d5b511c642aff7096795c1577439f238b3d5426a6bf18241464eba
```

Other potentially useful URLs:

- https://sources.debian.net/src/python3.14/3.14.11-2/ (for browsing the source)
- https://sources.debian.net/src/python3.14/3.14.11-2/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/python3.14/3.14.11-2/ (for access to the source package after it no longer exists in the archive)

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

### `dpkg` source package: `rtmpdump=2.6-1`

Binary Packages:

- `librtmp-dev:amd64=2.6-1`
- `librtmp1:amd64=2.6-1`

Licenses: (parsed from: `/usr/share/doc/librtmp-dev/copyright`, `/usr/share/doc/librtmp1/copyright`)

- `GPL-2`
- `GPL-2+`
- `LGPL-2.1`
- `LGPL-2.1+`

Source:

```console
$ apt-get source -qq --print-uris rtmpdump=2.6-1
'http://deb.debian.org/debian/pool/main/r/rtmpdump/rtmpdump_2.6-1.dsc' rtmpdump_2.6-1.dsc 1633 SHA256:a2b6a4c34fe9366640132f4fcbaeeecc4433ac5cfb2bc0da459a95129a41c2f1
'http://deb.debian.org/debian/pool/main/r/rtmpdump/rtmpdump_2.6.orig.tar.xz' rtmpdump_2.6.orig.tar.xz 103936 SHA256:f88e141ea3e126574dce24dca364f209560e13097fbba9c7f6b2f47a9a167646
'http://deb.debian.org/debian/pool/main/r/rtmpdump/rtmpdump_2.6-1.debian.tar.xz' rtmpdump_2.6-1.debian.tar.xz 7900 SHA256:9fb8a025013189c7c768770c928fa46c44072049b9e9aa2a38045806c9afa018
```

Other potentially useful URLs:

- https://sources.debian.net/src/rtmpdump/2.6-1/ (for browsing the source)
- https://sources.debian.net/src/rtmpdump/2.6-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/rtmpdump/2.6-1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `rust-sequoia-sq=1.4.1-2`

Binary Packages:

- `sq=1.4.1-2`

Licenses: (parsed from: `/usr/share/doc/sq/copyright`)

- `GPL-2`
- `GPL-2.0-or-later`
- `LGPL-2`
- `LGPL-2.0-or-later`

Source:

```console
$ apt-get source -qq --print-uris rust-sequoia-sq=1.4.1-2
'http://deb.debian.org/debian/pool/main/r/rust-sequoia-sq/rust-sequoia-sq_1.4.1-2.dsc' rust-sequoia-sq_1.4.1-2.dsc 4656 SHA256:f62e994ea800688606eca1c43b0889b706452b0f4518682da8ad8b805df52839
'http://deb.debian.org/debian/pool/main/r/rust-sequoia-sq/rust-sequoia-sq_1.4.1.orig.tar.gz' rust-sequoia-sq_1.4.1.orig.tar.gz 775414 SHA256:9cc6b15e217c21f0b7e3f4d9d32d3f71565d7a06f78fb22354f61b45ce988c91
'http://deb.debian.org/debian/pool/main/r/rust-sequoia-sq/rust-sequoia-sq_1.4.1-2.debian.tar.xz' rust-sequoia-sq_1.4.1-2.debian.tar.xz 6332 SHA256:2624b8ee086367cb6c5fdcfa6e4104bdea6fc4a3cd4edb054c7fd8e83475ffcd
```

Other potentially useful URLs:

- https://sources.debian.net/src/rust-sequoia-sq/1.4.1-2/ (for browsing the source)
- https://sources.debian.net/src/rust-sequoia-sq/1.4.1-2/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/rust-sequoia-sq/1.4.1-2/ (for access to the source package after it no longer exists in the archive)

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

### `dpkg` source package: `serf=1.3.10-4`

Binary Packages:

- `libserf-1-1:amd64=1.3.10-4`

Licenses: (parsed from: `/usr/share/doc/libserf-1-1/copyright`)

- `Apache`
- `Apache-2.0`
- `Zlib`

**WARNING:** unable to find source (`apt-get source` failed or returned no results)!  
This is *usually* due to a new package version being released and the old version being removed.

The source package *may* still be available for download from:

- http://snapshot.debian.org/package/serf/1.3.10-4/


### `dpkg` source package: `shadow=1:4.20.5-1`

Binary Packages:

- `login.defs=1:4.20.5-1`
- `passwd=1:4.20.5-1`

Licenses: (parsed from: `/usr/share/doc/login.defs/copyright`, `/usr/share/doc/passwd/copyright`)

- `BSD-3-clause`
- `GPL-1`
- `GPL-2`
- `GPL-2+`

Source:

```console
$ apt-get source -qq --print-uris shadow=1:4.20.5-1
'http://deb.debian.org/debian/pool/main/s/shadow/shadow_4.20.5-1.dsc' shadow_4.20.5-1.dsc 2252 SHA256:c94a7a887cd1316b971bbfcdd6964942a05a27bc5c9625f773c43c50a4157358
'http://deb.debian.org/debian/pool/main/s/shadow/shadow_4.20.5.orig.tar.xz' shadow_4.20.5.orig.tar.xz 2360228 SHA256:31bd734264278d49e6098282274a20f6bc2fe7224ccecd722a4d21cc45dc980b
'http://deb.debian.org/debian/pool/main/s/shadow/shadow_4.20.5.orig.tar.xz.asc' shadow_4.20.5.orig.tar.xz.asc 833 SHA256:0509f080b824e8d7b0013109f46f59a57bc0028f14ed3cbbe993646d8b879850
'http://deb.debian.org/debian/pool/main/s/shadow/shadow_4.20.5-1.debian.tar.xz' shadow_4.20.5-1.debian.tar.xz 172888 SHA256:3cb2968fa1a522b8ee9b8bf380186b57c837fdbc2df529d264dc0eaa6f7cbf28
```

Other potentially useful URLs:

- https://sources.debian.net/src/shadow/1:4.20.5-1/ (for browsing the source)
- https://sources.debian.net/src/shadow/1:4.20.5-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/shadow/1:4.20.5-1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `sqlite3=3.55.0-1`

Binary Packages:

- `libsqlite3-0:amd64=3.55.0-1`
- `libsqlite3-dev:amd64=3.55.0-1`

Licenses: (parsed from: `/usr/share/doc/libsqlite3-0/copyright`, `/usr/share/doc/libsqlite3-dev/copyright`)

- `GPL-2`
- `GPL-2+`
- `public-domain`

Source:

```console
$ apt-get source -qq --print-uris sqlite3=3.55.0-1
'http://deb.debian.org/debian/pool/main/s/sqlite3/sqlite3_3.55.0-1.dsc' sqlite3_3.55.0-1.dsc 2648 SHA256:520954ee964b427c3443e11b7f78053dd45589731672d94217b37f3f0199f4c4
'http://deb.debian.org/debian/pool/main/s/sqlite3/sqlite3_3.55.0.orig-www.tar.xz' sqlite3_3.55.0.orig-www.tar.xz 6423068 SHA256:5a39b6f439c3cc4ab0e850522c189e8d71825c5cd8436f650c66d3dadd3a483a
'http://deb.debian.org/debian/pool/main/s/sqlite3/sqlite3_3.55.0.orig.tar.xz' sqlite3_3.55.0.orig.tar.xz 9112588 SHA256:6d39ea6d031ff37fbc48a1bd3e589f046b745700db0b806b4cf04f2231179f00
'http://deb.debian.org/debian/pool/main/s/sqlite3/sqlite3_3.55.0-1.debian.tar.xz' sqlite3_3.55.0-1.debian.tar.xz 33096 SHA256:3e2dcb4472f49f0407e93cbfe2854972e5f8d261ac1923dfec18024388542e93
```

Other potentially useful URLs:

- https://sources.debian.net/src/sqlite3/3.55.0-1/ (for browsing the source)
- https://sources.debian.net/src/sqlite3/3.55.0-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/sqlite3/3.55.0-1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `subversion=1.15.0-3`

Binary Packages:

- `libsvn1:amd64=1.15.0-3`
- `subversion=1.15.0-3`

Licenses: (parsed from: `/usr/share/doc/libsvn1/copyright`, `/usr/share/doc/subversion/copyright`)

- `AFL-3`
- `Apache-2.0`
- `BSD-2-clause`
- `BSD-3-clause`
- `BoostAcMacros`
- `Expat`
- `GPL-2`
- `GPL-2+`
- `GPL-3`
- `GPL-3+`
- `Svnwrap`
- `Unicode`
- `Utfwidth`

Source:

```console
$ apt-get source -qq --print-uris subversion=1.15.0-3
'http://deb.debian.org/debian/pool/main/s/subversion/subversion_1.15.0-3.dsc' subversion_1.15.0-3.dsc 3757 SHA256:9dc72d0a44f85777d990e04b9f51de6126683f2828fec178a1ca6ba5a2df7c62
'http://deb.debian.org/debian/pool/main/s/subversion/subversion_1.15.0.orig.tar.xz' subversion_1.15.0.orig.tar.xz 6978700 SHA256:908a53516bef019b7509e127eafbd6e7a31c935644455deb55b9332885c4bd4f
'http://deb.debian.org/debian/pool/main/s/subversion/subversion_1.15.0-3.debian.tar.xz' subversion_1.15.0-3.debian.tar.xz 306024 SHA256:335afd6d6994bf77ff40a7730d13acdca1900e6f77651bc767a17ab4232e722d
```

Other potentially useful URLs:

- https://sources.debian.net/src/subversion/1.15.0-3/ (for browsing the source)
- https://sources.debian.net/src/subversion/1.15.0-3/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/subversion/1.15.0-3/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `sysprof=51.0-2`

Binary Packages:

- `libsysprof-capture-4-dev:amd64=51.0-2`

Licenses: (parsed from: `/usr/share/doc/libsysprof-capture-4-dev/copyright`)

- `BSD-2-Clause-Patent`
- `BSD-3-Clause`
- `GPL-2`
- `GPL-2.0+`
- `GPL-3`
- `GPL-3.0+`
- `LGPL-2`
- `LGPL-2.0+`
- `LGPL-3`
- `LGPL-3.0+`
- `public-domain`

Source:

```console
$ apt-get source -qq --print-uris sysprof=51.0-2
'http://deb.debian.org/debian/pool/main/s/sysprof/sysprof_51.0-2.dsc' sysprof_51.0-2.dsc 3766 SHA256:1252ac90c908e77023c3f9ab60df80c4839aeb1d454432a123a384eb92d78c08
'http://deb.debian.org/debian/pool/main/s/sysprof/sysprof_51.0.orig.tar.xz' sysprof_51.0.orig.tar.xz 1331800 SHA256:f2c8d9c5c8294ce3fdc8be7d9f4be56a72ed71522cb54987f1723a8cfd91637d
'http://deb.debian.org/debian/pool/main/s/sysprof/sysprof_51.0-2.debian.tar.xz' sysprof_51.0-2.debian.tar.xz 17084 SHA256:3878c4c86e911047c95d9dec9d04959b0d86d660ea094bbd7ecb5adbc8745e9e
```

Other potentially useful URLs:

- https://sources.debian.net/src/sysprof/51.0-2/ (for browsing the source)
- https://sources.debian.net/src/sysprof/51.0-2/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/sysprof/51.0-2/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `systemd=263-1`

Binary Packages:

- `libsystemd-shared:amd64=263-1`
- `libsystemd0:amd64=263-1`
- `libudev1:amd64=263-1`
- `systemd=263-1`

Licenses: (parsed from: `/usr/share/doc/libsystemd-shared/copyright`, `/usr/share/doc/libsystemd0/copyright`, `/usr/share/doc/libudev1/copyright`, `/usr/share/doc/systemd/copyright`)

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
$ apt-get source -qq --print-uris systemd=263-1
'http://deb.debian.org/debian/pool/main/s/systemd/systemd_263-1.dsc' systemd_263-1.dsc 9246 SHA256:a9b50ed030013639753119c081cf1558a4622b30e99e3e527c6b6c1afb3477df
'http://deb.debian.org/debian/pool/main/s/systemd/systemd_263.orig.tar.gz' systemd_263.orig.tar.gz 21140902 SHA256:0749f85aab882f95d0125077682276e4b3553af9e818ac10a8e16844f46c6851
'http://deb.debian.org/debian/pool/main/s/systemd/systemd_263-1.debian.tar.xz' systemd_263-1.debian.tar.xz 191540 SHA256:bd5ce7be1bcf6ea528df3b5aafd98440db7e10c7149595bc383a629647dba8f2
```

Other potentially useful URLs:

- https://sources.debian.net/src/systemd/263-1/ (for browsing the source)
- https://sources.debian.net/src/systemd/263-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/systemd/263-1/ (for access to the source package after it no longer exists in the archive)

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

### `dpkg` source package: `tiff=4.7.2-1`

Binary Packages:

- `libtiff-dev:amd64=4.7.2-1`
- `libtiff6:amd64=4.7.2-1`
- `libtiffxx6:amd64=4.7.2-1`

Licenses: (parsed from: `/usr/share/doc/libtiff-dev/copyright`, `/usr/share/doc/libtiff6/copyright`, `/usr/share/doc/libtiffxx6/copyright`)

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

### `dpkg` source package: `unbound=1.26.3-1`

Binary Packages:

- `libunbound8:amd64=1.26.3-1`

Licenses: (parsed from: `/usr/share/doc/libunbound8/copyright`)

- `BSD-2-VUT`
- `BSD-3-ADG`
- `BSD-3-CZ.NIC`
- `BSD-3-Farsight`
- `BSD-3-NLnetLabs`
- `BSD-3-NLnetLabs-Mekking`
- `BSD-3-Regents-DEC`
- `BSD-3-Todd-Miller`
- `BSD-3-VUT`
- `BSD-3-Viagénie`
- `BSD-3-WIDE`
- `GPL-3`
- `GPL-3+ with Bison exception`
- `ISC`
- `public-domain`

Source:

```console
$ apt-get source -qq --print-uris unbound=1.26.3-1
'http://deb.debian.org/debian/pool/main/u/unbound/unbound_1.26.3-1.dsc' unbound_1.26.3-1.dsc 3309 SHA256:a70c19407df0d262e8a80144009b46fa39c7505fa1de1f1d08a94defc7a47787
'http://deb.debian.org/debian/pool/main/u/unbound/unbound_1.26.3.orig.tar.gz' unbound_1.26.3.orig.tar.gz 6943431 SHA256:9a5d920d9bfbfda561a9e14fad286f3d76906d037c5a152c75c895539da5df04
'http://deb.debian.org/debian/pool/main/u/unbound/unbound_1.26.3.orig.tar.gz.asc' unbound_1.26.3.orig.tar.gz.asc 659 SHA256:9c6746066316bd5a8d6e886a749a33ee332c808edf6d6fa7e36d8596caff4b61
'http://deb.debian.org/debian/pool/main/u/unbound/unbound_1.26.3-1.debian.tar.xz' unbound_1.26.3-1.debian.tar.xz 32228 SHA256:4b44307c12debcf4621805b654426e05572a48b8f7804c6bb8b26b89dd381350
```

Other potentially useful URLs:

- https://sources.debian.net/src/unbound/1.26.3-1/ (for browsing the source)
- https://sources.debian.net/src/unbound/1.26.3-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/unbound/1.26.3-1/ (for access to the source package after it no longer exists in the archive)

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

### `dpkg` source package: `utf8proc=2.11.3-2`

Binary Packages:

- `libutf8proc3:amd64=2.11.3-2`

Licenses: (parsed from: `/usr/share/doc/libutf8proc3/copyright`)

- `Expat`
- `Unicode`

Source:

```console
$ apt-get source -qq --print-uris utf8proc=2.11.3-2
'http://deb.debian.org/debian/pool/main/u/utf8proc/utf8proc_2.11.3-2.dsc' utf8proc_2.11.3-2.dsc 2284 SHA256:efd80658e840f49fd9116fba26cd8c08abc56a8ba7bae50064ef4564cc98259d
'http://deb.debian.org/debian/pool/main/u/utf8proc/utf8proc_2.11.3.orig.tar.gz' utf8proc_2.11.3.orig.tar.gz 202535 SHA256:abfed50b6d4da51345713661370290f4f4747263ee73dc90356299dfc7990c78
'http://deb.debian.org/debian/pool/main/u/utf8proc/utf8proc_2.11.3-2.debian.tar.xz' utf8proc_2.11.3-2.debian.tar.xz 6212 SHA256:4415e39b2e482c0bf01f371dc10755352479499f161ac3da42f0a9ff0f96658b
```

Other potentially useful URLs:

- https://sources.debian.net/src/utf8proc/2.11.3-2/ (for browsing the source)
- https://sources.debian.net/src/utf8proc/2.11.3-2/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/utf8proc/2.11.3-2/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `util-linux=2.42.4-1`

Binary Packages:

- `bsdutils=1:2.42.4-1`
- `libblkid-dev:amd64=2.42.4-1`
- `libblkid1:amd64=2.42.4-1`
- `libmount-dev:amd64=2.42.4-1`
- `libmount1:amd64=2.42.4-1`
- `libsmartcols1:amd64=2.42.4-1`
- `libuuid1:amd64=2.42.4-1`
- `login=1:4.16.0-2+really2.42.4-1`
- `mount=2.42.4-1`
- `util-linux=2.42.4-1`
- `uuid-dev:amd64=2.42.4-1`

Licenses: (parsed from: `/usr/share/doc/bsdutils/copyright`, `/usr/share/doc/libblkid-dev/copyright`, `/usr/share/doc/libblkid1/copyright`, `/usr/share/doc/libmount-dev/copyright`, `/usr/share/doc/libmount1/copyright`, `/usr/share/doc/libsmartcols1/copyright`, `/usr/share/doc/libuuid1/copyright`, `/usr/share/doc/login/copyright`, `/usr/share/doc/mount/copyright`, `/usr/share/doc/util-linux/copyright`, `/usr/share/doc/uuid-dev/copyright`)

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

### `dpkg` source package: `xorg-sgml-doctools=1:1.12.1-1`

Binary Packages:

- `xorg-sgml-doctools=1:1.12.1-1`

Licenses: (parsed from: `/usr/share/doc/xorg-sgml-doctools/copyright`)

- `MIT`
- `Redhat`

Source:

```console
$ apt-get source -qq --print-uris xorg-sgml-doctools=1:1.12.1-1
'http://deb.debian.org/debian/pool/main/x/xorg-sgml-doctools/xorg-sgml-doctools_1.12.1-1.dsc' xorg-sgml-doctools_1.12.1-1.dsc 2372 SHA256:a1a10456002e9210ffe53ba6645eeb11a104e9e747016f6cf37274f1f7ac1c38
'http://deb.debian.org/debian/pool/main/x/xorg-sgml-doctools/xorg-sgml-doctools_1.12.1.orig.tar.xz' xorg-sgml-doctools_1.12.1.orig.tar.xz 107832 SHA256:0a5d54c0706b4e89d5acd4d455db3745ab4ad26be627cce015b90ad403b56d6f
'http://deb.debian.org/debian/pool/main/x/xorg-sgml-doctools/xorg-sgml-doctools_1.12.1.orig.tar.xz.asc' xorg-sgml-doctools_1.12.1.orig.tar.xz.asc 566 SHA256:7f957d24bd5496bdd6334be7740232aab8073b1de653901ca8439fcdaabf6db7
'http://deb.debian.org/debian/pool/main/x/xorg-sgml-doctools/xorg-sgml-doctools_1.12.1-1.debian.tar.xz' xorg-sgml-doctools_1.12.1-1.debian.tar.xz 7128 SHA256:b83018f1da93cbd00a9d4ae275e9063ce44b07dcc05b19f476ff8b3385eb5b58
```

Other potentially useful URLs:

- https://sources.debian.net/src/xorg-sgml-doctools/1:1.12.1-1/ (for browsing the source)
- https://sources.debian.net/src/xorg-sgml-doctools/1:1.12.1-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/xorg-sgml-doctools/1:1.12.1-1/ (for access to the source package after it no longer exists in the archive)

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

### `dpkg` source package: `xorgproto=2025.1-1`

Binary Packages:

- `x11proto-dev=2025.1-1`

Licenses: (parsed from: `/usr/share/doc/x11proto-dev/copyright`)

- `MIT`
- `SGI`

Source:

```console
$ apt-get source -qq --print-uris xorgproto=2025.1-1
'http://deb.debian.org/debian/pool/main/x/xorgproto/xorgproto_2025.1-1.dsc' xorgproto_2025.1-1.dsc 3336 SHA256:4cca414a1b9ba8d6e04c2ca8182b0157a0667de0387057e62dd847f57b7f1fd2
'http://deb.debian.org/debian/pool/main/x/xorgproto/xorgproto_2025.1.orig.tar.gz' xorgproto_2025.1.orig.tar.gz 1127613 SHA256:d6f89f65bafb8c9b735e0515882b8a1511e8e864dde5e9513e191629369f2256
'http://deb.debian.org/debian/pool/main/x/xorgproto/xorgproto_2025.1.orig.tar.gz.asc' xorgproto_2025.1.orig.tar.gz.asc 195 SHA256:4eabb8638b2c8f185b61317413276cc60a005d1d422f25b663b11bea7fd48a79
'http://deb.debian.org/debian/pool/main/x/xorgproto/xorgproto_2025.1-1.diff.gz' xorgproto_2025.1-1.diff.gz 25174 SHA256:02d5e529287954c172727ed83b79c2a8537c36ac520cd7f48fb0d4bd57a0186f
```

Other potentially useful URLs:

- https://sources.debian.net/src/xorgproto/2025.1-1/ (for browsing the source)
- https://sources.debian.net/src/xorgproto/2025.1-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/xorgproto/2025.1-1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `xtrans=1.6.0-1`

Binary Packages:

- `xtrans-dev=1.6.0-1`

**WARNING:** unable to detect licenses! (package likely not compliant with DEP-5)  
If source is available (seen below), check the contents of `debian/copyright` within it.


Source:

```console
$ apt-get source -qq --print-uris xtrans=1.6.0-1
'http://deb.debian.org/debian/pool/main/x/xtrans/xtrans_1.6.0-1.dsc' xtrans_1.6.0-1.dsc 1883 SHA256:c26282f771f03ad8ea4f88114dac3c66395ac1a98c21bd2b2d7f39a219cf09b3
'http://deb.debian.org/debian/pool/main/x/xtrans/xtrans_1.6.0.orig.tar.gz' xtrans_1.6.0.orig.tar.gz 239113 SHA256:936b74c60b19c317c3f3cb1b114575032528dbdaf428740483200ea874c2ca0a
'http://deb.debian.org/debian/pool/main/x/xtrans/xtrans_1.6.0-1.diff.gz' xtrans_1.6.0-1.diff.gz 18507 SHA256:7f87ca3d9e39d626bcc95bfef8d5038e45fa162560c16839ccf9a1f669e2716a
```

Other potentially useful URLs:

- https://sources.debian.net/src/xtrans/1.6.0-1/ (for browsing the source)
- https://sources.debian.net/src/xtrans/1.6.0-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/xtrans/1.6.0-1/ (for access to the source package after it no longer exists in the archive)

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
