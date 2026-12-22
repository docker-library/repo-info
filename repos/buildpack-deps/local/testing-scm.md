# `buildpack-deps:forky-scm`

## Docker Metadata

- Image ID: `sha256:7215682c508d8a3f7ca74a76a3e15b6aa55f7a5f3a25b726c53ac4a8370dfc90`
- Created: `2026-12-19T03:26:12.124147732Z`
- Virtual Size: ~ 403.72 Mb  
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

### `dpkg` source package: `bzip2=1.0.8-7`

Binary Packages:

- `libbz2-1.0:amd64=1.0.8-7`

Licenses: (parsed from: `/usr/share/doc/libbz2-1.0/copyright`)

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

### `dpkg` source package: `curl=8.24.0~rc2-1`

Binary Packages:

- `curl=8.24.0~rc2-1`
- `libcurl3t64-gnutls:amd64=8.24.0~rc2-1`
- `libcurl4-gnutls:amd64=8.24.0~rc2-1`
- `libcurl4t64:amd64=8.24.0~rc2-1`

Licenses: (parsed from: `/usr/share/doc/curl/copyright`, `/usr/share/doc/libcurl3t64-gnutls/copyright`, `/usr/share/doc/libcurl4-gnutls/copyright`, `/usr/share/doc/libcurl4t64/copyright`)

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
$ apt-get source -qq --print-uris curl=8.24.0~rc2-1
'http://deb.debian.org/debian/pool/main/c/curl/curl_8.24.0%7erc2-1.dsc' curl_8.24.0~rc2-1.dsc 3601 SHA256:7321d91637b23cfd568b0c783f29d47a9a68f5199199b061e576b4871c3c2223
'http://deb.debian.org/debian/pool/main/c/curl/curl_8.24.0%7erc2.orig.tar.xz' curl_8.24.0~rc2.orig.tar.xz 3010400 SHA256:ac732bf80ed1b4c23d084778476caa12dd8945efb810e5dad9bcbd1443c143e3
'http://deb.debian.org/debian/pool/main/c/curl/curl_8.24.0%7erc2.orig.tar.xz.asc' curl_8.24.0~rc2.orig.tar.xz.asc 488 SHA256:a8d60c0ba4ed640c82d87f0287dfb7490ec062876bc653c0190082b1eb3e8539
'http://deb.debian.org/debian/pool/main/c/curl/curl_8.24.0%7erc2-1.debian.tar.xz' curl_8.24.0~rc2-1.debian.tar.xz 65616 SHA256:33275df05b9704ba3b0f5327532ad362982fe3715e81a4ac54acf6196fe93d69
```

Other potentially useful URLs:

- https://sources.debian.net/src/curl/8.24.0~rc2-1/ (for browsing the source)
- https://sources.debian.net/src/curl/8.24.0~rc2-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/curl/8.24.0~rc2-1/ (for access to the source package after it no longer exists in the archive)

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

Licenses: (parsed from: `/usr/share/doc/dpkg/copyright`)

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

### `dpkg` source package: `gcc-16=16.2.0-8`

Binary Packages:

- `gcc-16-base:amd64=16.2.0-8`
- `libgcc-s1:amd64=16.2.0-8`
- `libstdc++6:amd64=16.2.0-8`

Licenses: (parsed from: `/usr/share/doc/gcc-16-base/copyright`, `/usr/share/doc/libgcc-s1/copyright`, `/usr/share/doc/libstdc++6/copyright`)

- `Apache-2.0`
- `Artistic`
- `GFDL-1.2`
- `GPL`
- `GPL-3`
- `LGPL`

**WARNING:** unable to find source (`apt-get source` failed or returned no results)!  
This is *usually* due to a new package version being released and the old version being removed.

The source package *may* still be available for download from:

- http://snapshot.debian.org/package/gcc-16/16.2.0-8/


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

### `dpkg` source package: `git=1:2.53.0-1`

Binary Packages:

- `git=1:2.53.0-1`
- `git-man=1:2.53.0-1`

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
- `dlmalloc`
- `mingw-runtime`

Source:

```console
$ apt-get source -qq --print-uris git=1:2.53.0-1
'http://deb.debian.org/debian/pool/main/g/git/git_2.53.0-1.dsc' git_2.53.0-1.dsc 2641 SHA256:26a8143dec60feb7c32c2121c6a7ca9c95ad9f673b818e0977469632da6ac4e2
'http://deb.debian.org/debian/pool/main/g/git/git_2.53.0.orig.tar.xz' git_2.53.0.orig.tar.xz 7993096 SHA256:5818bd7d80b061bbbdfec8a433d609dc8818a05991f731ffc4a561e2ca18c653
'http://deb.debian.org/debian/pool/main/g/git/git_2.53.0-1.debian.tar.xz' git_2.53.0-1.debian.tar.xz 832236 SHA256:fa73e2990d9f4d24ade7fc1ac9ac838abd6070caf7d3a57a446dd6ad1f20e7a2
```

Other potentially useful URLs:

- https://sources.debian.net/src/git/1:2.53.0-1/ (for browsing the source)
- https://sources.debian.net/src/git/1:2.53.0-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/git/1:2.53.0-1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `glibc=2.43-9`

Binary Packages:

- `libc-bin=2.43-9`
- `libc-gconv-modules-extra:amd64=2.43-9`
- `libc6:amd64=2.43-9`

Licenses: (parsed from: `/usr/share/doc/libc-bin/copyright`, `/usr/share/doc/libc-gconv-modules-extra/copyright`, `/usr/share/doc/libc6/copyright`)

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
$ apt-get source -qq --print-uris glibc=2.43-9
'http://deb.debian.org/debian/pool/main/g/glibc/glibc_2.43-9.dsc' glibc_2.43-9.dsc 8571 SHA256:64ee092e0c5907aba925ea4894350d7ac6b2fe5897087e5e5e87d7d89ab39b30
'http://deb.debian.org/debian/pool/main/g/glibc/glibc_2.43.orig.tar.xz' glibc_2.43.orig.tar.xz 21553420 SHA256:b8f0d50a7d4255658efe1f608cacdc4be82bb3c009875626df5968cc64c58880
'http://deb.debian.org/debian/pool/main/g/glibc/glibc_2.43-9.debian.tar.xz' glibc_2.43-9.debian.tar.xz 532656 SHA256:3a167331006a62436ec2729d42aa389d179a1211eca600461792d5eabdc4f5de
```

Other potentially useful URLs:

- https://sources.debian.net/src/glibc/2.43-9/ (for browsing the source)
- https://sources.debian.net/src/glibc/2.43-9/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/glibc/2.43-9/ (for access to the source package after it no longer exists in the archive)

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

### `dpkg` source package: `liberror-perl=0.17031-1`

Binary Packages:

- `liberror-perl=0.17031-1`

Licenses: (parsed from: `/usr/share/doc/liberror-perl/copyright`)

- `Artistic`
- `GPL-1`
- `GPL-1+`
- `MIT/X11`

Source:

```console
$ apt-get source -qq --print-uris liberror-perl=0.17031-1
'http://deb.debian.org/debian/pool/main/libe/liberror-perl/liberror-perl_0.17031-1.dsc' liberror-perl_0.17031-1.dsc 2361 SHA256:23964edeb9c56f4c5ea1de1aa452ec00a231614875935c072e49dce24cd7f842
'http://deb.debian.org/debian/pool/main/libe/liberror-perl/liberror-perl_0.17031.orig.tar.gz' liberror-perl_0.17031.orig.tar.gz 33644 SHA256:0a85374cf9cbde5a5075f16e62246e5d36abde63ec08c5c5694f128f4546852f
'http://deb.debian.org/debian/pool/main/libe/liberror-perl/liberror-perl_0.17031-1.debian.tar.xz' liberror-perl_0.17031-1.debian.tar.xz 4708 SHA256:2f305712124131b11587d8af31665b428b4c521c6d913469ad095273305b2aa5
```

Other potentially useful URLs:

- https://sources.debian.net/src/liberror-perl/0.17031-1/ (for browsing the source)
- https://sources.debian.net/src/liberror-perl/0.17031-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/liberror-perl/0.17031-1/ (for access to the source package after it no longer exists in the archive)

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

### `dpkg` source package: `libzstd=1.6.0+dfsg-0.4`

Binary Packages:

- `libzstd1:amd64=1.6.0+dfsg-0.4`

Licenses: (parsed from: `/usr/share/doc/libzstd1/copyright`)

- `BSD-3-clause`
- `Expat`
- `GPL-2`
- `zlib`

Source:

```console
$ apt-get source -qq --print-uris libzstd=1.6.0+dfsg-0.4
'http://deb.debian.org/debian/pool/main/libz/libzstd/libzstd_1.6.0%2bdfsg-0.4.dsc' libzstd_1.6.0+dfsg-0.4.dsc 2442 SHA256:e2183a6eeee67c3b81e0c6a979ccb949890055c72ea5128a1761fc7eee0b2d5e
'http://deb.debian.org/debian/pool/main/libz/libzstd/libzstd_1.6.0%2bdfsg.orig.tar.xz' libzstd_1.6.0+dfsg.orig.tar.xz 1930696 SHA256:48a893bf7b1a2e216a1d6710604ffd447d1d5b7b857da50fd347f70f5d6cd204
'http://deb.debian.org/debian/pool/main/libz/libzstd/libzstd_1.6.0%2bdfsg-0.4.debian.tar.xz' libzstd_1.6.0+dfsg-0.4.debian.tar.xz 25224 SHA256:5ce61f764e1d4acfa6d324e8bc49c450c3e4755be73193ae593d944aa05e1cf9
```

Other potentially useful URLs:

- https://sources.debian.net/src/libzstd/1.6.0+dfsg-0.4/ (for browsing the source)
- https://sources.debian.net/src/libzstd/1.6.0+dfsg-0.4/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/libzstd/1.6.0+dfsg-0.4/ (for access to the source package after it no longer exists in the archive)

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

### `dpkg` source package: `ncurses=6.6+20260608-2`

Binary Packages:

- `libncursesw6:amd64=6.6+20260608-2`
- `libtinfo6:amd64=6.6+20260608-2`
- `ncurses-base=6.6+20260608-2`
- `ncurses-bin=6.6+20260608-2`

Licenses: (parsed from: `/usr/share/doc/libncursesw6/copyright`, `/usr/share/doc/libtinfo6/copyright`, `/usr/share/doc/ncurses-base/copyright`, `/usr/share/doc/ncurses-bin/copyright`)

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
- `libngtcp2-crypto-gnutls8:amd64=1.24.0-1`
- `libngtcp2-crypto-ossl0:amd64=1.24.0-1`

Licenses: (parsed from: `/usr/share/doc/libngtcp2-16/copyright`, `/usr/share/doc/libngtcp2-crypto-gnutls8/copyright`, `/usr/share/doc/libngtcp2-crypto-ossl0/copyright`)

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

### `dpkg` source package: `pcre2=10.49-1`

Binary Packages:

- `libpcre2-8-0:amd64=10.49-1`

Licenses: (parsed from: `/usr/share/doc/libpcre2-8-0/copyright`)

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

### `dpkg` source package: `procps=2:4.0.8-1`

Binary Packages:

- `libproc2-1:amd64=2:4.0.8-1`
- `procps=2:4.0.8-1`

Licenses: (parsed from: `/usr/share/doc/libproc2-1/copyright`, `/usr/share/doc/procps/copyright`)

- `GPL-2`
- `GPL-2.0+`
- `LGPL-2`
- `LGPL-2.0+`
- `LGPL-2.1`
- `LGPL-2.1+`

Source:

```console
$ apt-get source -qq --print-uris procps=2:4.0.8-1
'http://deb.debian.org/debian/pool/main/p/procps/procps_4.0.8-1.dsc' procps_4.0.8-1.dsc 2124 SHA256:d7e345e16fbdda4cc1d8fa145d81ca09dc9e5fe3d3d615e716a351db3746cf83
'http://deb.debian.org/debian/pool/main/p/procps/procps_4.0.8.orig.tar.xz' procps_4.0.8.orig.tar.xz 1636484 SHA256:1e557516b0f6e5272eb477df5520086958c72c127eae3e0c8d93084fa8a61933
'http://deb.debian.org/debian/pool/main/p/procps/procps_4.0.8-1.debian.tar.xz' procps_4.0.8-1.debian.tar.xz 30276 SHA256:08d7a22656e3f53abf2f1442f4f66f5ca41c59f36fb31d0c9fa426af51565ced
```

Other potentially useful URLs:

- https://sources.debian.net/src/procps/2:4.0.8-1/ (for browsing the source)
- https://sources.debian.net/src/procps/2:4.0.8-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/procps/2:4.0.8-1/ (for access to the source package after it no longer exists in the archive)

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

### `dpkg` source package: `python-zstandard=0.25.0-2`

Binary Packages:

- `python3-zstandard=0.25.0-2`

Licenses: (parsed from: `/usr/share/doc/python3-zstandard/copyright`)

- `BSD-3-Clause`
- `CC0-1.0`
- `Expat`
- `GPL-2`
- `GPL-2.0-only`

Source:

```console
$ apt-get source -qq --print-uris python-zstandard=0.25.0-2
'http://deb.debian.org/debian/pool/main/p/python-zstandard/python-zstandard_0.25.0-2.dsc' python-zstandard_0.25.0-2.dsc 3089 SHA256:997304801d91efa19175b7692d1dd09f3910fde3918687e122f8d578043a09d5
'http://deb.debian.org/debian/pool/main/p/python-zstandard/python-zstandard_0.25.0.orig.tar.gz' python-zstandard_0.25.0.orig.tar.gz 795455 SHA256:851846ffe25681f7936ab2fd89130acf62b214a77b8c54e4319824f3510ab395
'http://deb.debian.org/debian/pool/main/p/python-zstandard/python-zstandard_0.25.0-2.debian.tar.xz' python-zstandard_0.25.0-2.debian.tar.xz 9976 SHA256:86a08248a779e69aa80f2806be8e500b1cad2f010bfc593730ded53c3b0b2517
```

Other potentially useful URLs:

- https://sources.debian.net/src/python-zstandard/0.25.0-2/ (for browsing the source)
- https://sources.debian.net/src/python-zstandard/0.25.0-2/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/python-zstandard/0.25.0-2/ (for access to the source package after it no longer exists in the archive)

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

### `dpkg` source package: `python3.14=3.14.11-1`

Binary Packages:

- `libpython3.14-minimal:amd64=3.14.11-1`
- `libpython3.14-stdlib:amd64=3.14.11-1`
- `python3.14=3.14.11-1`
- `python3.14-minimal=3.14.11-1`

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
$ apt-get source -qq --print-uris python3.14=3.14.11-1
'http://deb.debian.org/debian/pool/main/p/python3.14/python3.14_3.14.11-1.dsc' python3.14_3.14.11-1.dsc 4096 SHA256:e59dc90cd55b148d7465653854e4434ac9810b8d9a2e911e24012b4a3d88e805
'http://deb.debian.org/debian/pool/main/p/python3.14/python3.14_3.14.11.orig.tar.xz' python3.14_3.14.11.orig.tar.xz 24249692 SHA256:700b6544c39dab58dcde2d9358e77a3408995aa1bf9fa6eb51105432fe4e6335
'http://deb.debian.org/debian/pool/main/p/python3.14/python3.14_3.14.11-1.debian.tar.xz' python3.14_3.14.11-1.debian.tar.xz 261268 SHA256:da3cf0086ed75d7595000d2c6db1bda005e1f6306fccec4f46d1f3ea36bfcfde
```

Other potentially useful URLs:

- https://sources.debian.net/src/python3.14/3.14.11-1/ (for browsing the source)
- https://sources.debian.net/src/python3.14/3.14.11-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/python3.14/3.14.11-1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `readline=8.3-5`

Binary Packages:

- `libreadline8t64:amd64=8.3-5`
- `readline-common=8.3-5`

Licenses: (parsed from: `/usr/share/doc/libreadline8t64/copyright`, `/usr/share/doc/readline-common/copyright`)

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


### `dpkg` source package: `sqlite3=3.54.1-2`

Binary Packages:

- `libsqlite3-0:amd64=3.54.1-2`

Licenses: (parsed from: `/usr/share/doc/libsqlite3-0/copyright`)

- `GPL-2`
- `GPL-2+`
- `public-domain`

Source:

```console
$ apt-get source -qq --print-uris sqlite3=3.54.1-2
'http://deb.debian.org/debian/pool/main/s/sqlite3/sqlite3_3.54.1-2.dsc' sqlite3_3.54.1-2.dsc 2648 SHA256:4112cab5cabf3892c5ad01bf0768e7784ea204afe2249e564d30d994979443ef
'http://deb.debian.org/debian/pool/main/s/sqlite3/sqlite3_3.54.1.orig-www.tar.xz' sqlite3_3.54.1.orig-www.tar.xz 6403124 SHA256:67906ee141109bebe43cdcf197892806397dabc79f5cd7f05f1278f47b0c5e25
'http://deb.debian.org/debian/pool/main/s/sqlite3/sqlite3_3.54.1.orig.tar.xz' sqlite3_3.54.1.orig.tar.xz 8871620 SHA256:faeff7682200b3dd58c8f0f229892a7271c73c1fdabc86e7315eb31eb7cb6e83
'http://deb.debian.org/debian/pool/main/s/sqlite3/sqlite3_3.54.1-2.debian.tar.xz' sqlite3_3.54.1-2.debian.tar.xz 32344 SHA256:ec8e9bb58db16bd661c6f44426855536831f3a004ac1aa8292d24db2ac504999
```

Other potentially useful URLs:

- https://sources.debian.net/src/sqlite3/3.54.1-2/ (for browsing the source)
- https://sources.debian.net/src/sqlite3/3.54.1-2/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/sqlite3/3.54.1-2/ (for access to the source package after it no longer exists in the archive)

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

### `dpkg` source package: `systemd=262.2-1`

Binary Packages:

- `libsystemd-shared:amd64=262.2-1`
- `libsystemd0:amd64=262.2-1`
- `libudev1:amd64=262.2-1`
- `systemd=262.2-1`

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
$ apt-get source -qq --print-uris systemd=262.2-1
'http://deb.debian.org/debian/pool/main/s/systemd/systemd_262.2-1.dsc' systemd_262.2-1.dsc 9260 SHA256:dbdf4c8a2592662c9505b0e0fa0364ed0391c0b0c3892098fbbf6b89212942c1
'http://deb.debian.org/debian/pool/main/s/systemd/systemd_262.2.orig.tar.gz' systemd_262.2.orig.tar.gz 19150313 SHA256:116432ee9dce9bfef4c7da7963c6de41899ab44197f2876ee99545707a5c7c1f
'http://deb.debian.org/debian/pool/main/s/systemd/systemd_262.2-1.debian.tar.xz' systemd_262.2-1.debian.tar.xz 190460 SHA256:035551c3588266eb9c14100d7086d7be428fdef393b88c015f4a0c4ec6eb20dc
```

Other potentially useful URLs:

- https://sources.debian.net/src/systemd/262.2-1/ (for browsing the source)
- https://sources.debian.net/src/systemd/262.2-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/systemd/262.2-1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `sysvinit=3.18-2`

Binary Packages:

- `sysvinit-utils=3.18-2`

Licenses: (parsed from: `/usr/share/doc/sysvinit-utils/copyright`)

- `GPL-2`
- `GPL-2.0`
- `GPL-2.0+`
- `LGPL-2.1`
- `LGPL-2.1+`

Source:

```console
$ apt-get source -qq --print-uris sysvinit=3.18-2
'http://deb.debian.org/debian/pool/main/s/sysvinit/sysvinit_3.18-2.dsc' sysvinit_3.18-2.dsc 2379 SHA256:d1f03ad259a7d54fd0db40ed146395c38ebc6d890c1a55df0d93b4e943eb45ac
'http://deb.debian.org/debian/pool/main/s/sysvinit/sysvinit_3.18.orig.tar.gz' sysvinit_3.18.orig.tar.gz 512421 SHA256:be9fdd55f2c1d1469a1f9d69e9d6abf47a2c0003df987b72605c653e92e5bb14
'http://deb.debian.org/debian/pool/main/s/sysvinit/sysvinit_3.18-2.debian.tar.xz' sysvinit_3.18-2.debian.tar.xz 123020 SHA256:da8692af83cb61b2af015cc8ad329b5635be8e822ff9bec18c8a38967e9b8c63
```

Other potentially useful URLs:

- https://sources.debian.net/src/sysvinit/3.18-2/ (for browsing the source)
- https://sources.debian.net/src/sysvinit/3.18-2/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/sysvinit/3.18-2/ (for access to the source package after it no longer exists in the archive)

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

### `dpkg` source package: `xz-utils=5.8.5-1`

Binary Packages:

- `liblzma5:amd64=5.8.5-1`

Licenses: (parsed from: `/usr/share/doc/liblzma5/copyright`)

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
$ apt-get source -qq --print-uris xz-utils=5.8.5-1
'http://deb.debian.org/debian/pool/main/x/xz-utils/xz-utils_5.8.5-1.dsc' xz-utils_5.8.5-1.dsc 2549 SHA256:906c5a23dedc8affc7ffa3a6fad827d3a7820ab18ccbfae6ed116cc5684fa8e0
'http://deb.debian.org/debian/pool/main/x/xz-utils/xz-utils_5.8.5.orig.tar.xz' xz-utils_5.8.5.orig.tar.xz 1677716 SHA256:753b33d20371fc0765e202763ef7771000b255fcb0b73951cf8c2baa86be47d2
'http://deb.debian.org/debian/pool/main/x/xz-utils/xz-utils_5.8.5.orig.tar.xz.asc' xz-utils_5.8.5.orig.tar.xz.asc 877 SHA256:f4090094e0c53111f13559044b724ea2d326aa60331518139bf1e6821caa09e4
'http://deb.debian.org/debian/pool/main/x/xz-utils/xz-utils_5.8.5-1.debian.tar.xz' xz-utils_5.8.5-1.debian.tar.xz 26692 SHA256:076daaf604a60b14bd7e1cd424ab326249d00eac46dae1798e0548ed50defccc
```

Other potentially useful URLs:

- https://sources.debian.net/src/xz-utils/5.8.5-1/ (for browsing the source)
- https://sources.debian.net/src/xz-utils/5.8.5-1/debian/copyright/ (for direct copyright/license information)
- http://snapshot.debian.org/package/xz-utils/5.8.5-1/ (for access to the source package after it no longer exists in the archive)

### `dpkg` source package: `zlib=1:1.3.dfsg+really1.3.2-4`

Binary Packages:

- `zlib1g:amd64=1:1.3.dfsg+really1.3.2-4`

Licenses: (parsed from: `/usr/share/doc/zlib1g/copyright`)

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
