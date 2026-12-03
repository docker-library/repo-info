# `ubuntu:27.04`

## Docker Metadata

- Image ID: `sha256:e0a858d7ce49e16bc76c3e91ff32aae4a33c27fbb51317306d7ab9299cbc12a1`
- Created: `1970-01-01T00:00:00Z`
- Virtual Size: ~ 97.27 Mb  
  (total size of all layers on-disk)
- Arch: `linux`/`amd64`
- Command: `["/bin/bash"]`
- Environment:
  - `PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin`
- Labels:
  - `org.opencontainers.image.created=2026-11-29T16:10:36.064010+00:00`
  - `org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.
`
  - `org.opencontainers.image.title=ubuntu`
  - `org.opencontainers.image.version=27.04`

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
'http://archive.ubuntu.com/ubuntu/pool/main/a/acl/acl_2.4.0-1.dsc' acl_2.4.0-1.dsc 2624 SHA512:47c6c1b6404d9b2af03a37fd9e22ababc022e81ac4bd2ca6f7b65e35bf04e01081325b4d6c27be15f93c97aa05f65a890267274aca9b00dd5d2f8633e99a49b7
'http://archive.ubuntu.com/ubuntu/pool/main/a/acl/acl_2.4.0.orig.tar.xz' acl_2.4.0.orig.tar.xz 384828 SHA512:d81737abe566310a1a9de207cbf204449bd55ce5b549c6613e5f474a6592e03fac7c80826ddce7543a954d32b99d8b5e25c5e3dcc5fab7b1b381627cc1240de6
'http://archive.ubuntu.com/ubuntu/pool/main/a/acl/acl_2.4.0.orig.tar.xz.asc' acl_2.4.0.orig.tar.xz.asc 833 SHA512:7275426d8e5f0b060ca0c4c9eaf9c5ac13fbdaf033d91d6baa9aa27b7949afb98df5b23247ef18ee81d0f9b82b57253f84d59dc3097e46075ea868bcaafffaf1
'http://archive.ubuntu.com/ubuntu/pool/main/a/acl/acl_2.4.0-1.debian.tar.xz' acl_2.4.0-1.debian.tar.xz 47932 SHA512:04d41d6836a998da81ff8e6045c19e4b93906659edde09a6ca548cbdfa30c3779a5981d67010abdbb151802785e733ea73614b724bb3f538d75b85c692f7c01d
```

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

Source:

```console
$ apt-get source -qq --print-uris apt=3.3.7
'http://archive.ubuntu.com/ubuntu/pool/main/a/apt/apt_3.3.7.dsc' apt_3.3.7.dsc 3151 SHA512:c69a9b588762653d84e7d7a91e0c1bf6ed7b98331cdf25a7f9db1f5a0354f6c70530b7908d57baf265481777c708e0786e4f8891c0652465cc2b5e5a9edd6865
'http://archive.ubuntu.com/ubuntu/pool/main/a/apt/apt_3.3.7.tar.xz' apt_3.3.7.tar.xz 2568596 SHA512:7fb3ca9b5a041f4414943d8c3813ae02c6397e7ee652c5debffad6fef56bc45c171b2b357d787b0163b6cf1f67b3d187bb4e007895364db60340def5e798d238
```

### `dpkg` source package: `audit=1:4.1.2-1ubuntu1`

Binary Packages:

- `libaudit-common=1:4.1.2-1ubuntu1`
- `libaudit1:amd64=1:4.1.2-1ubuntu1`

Licenses: (parsed from: `/usr/share/doc/libaudit-common/copyright`, `/usr/share/doc/libaudit1/copyright`)

- `GPL-2`
- `LGPL-2.1`

**WARNING:** unable to find source (`apt-get source` failed or returned no results)!  
This is *usually* due to a new package version being released and the old version being removed.


### `dpkg` source package: `base-files=14.2ubuntu4`

Binary Packages:

- `base-files=14.2ubuntu4`

Licenses: (parsed from: `/usr/share/doc/base-files/copyright`)

- `GPL-2`
- `GPL-2+`
- `verbatim`

Source:

```console
$ apt-get source -qq --print-uris base-files=14.2ubuntu4
'http://archive.ubuntu.com/ubuntu/pool/main/b/base-files/base-files_14.2ubuntu4.tar.xz' base-files_14.2ubuntu4.tar.xz 112596 SHA512:67dca98b0cbe01f4253d8dac431ad1e5b3653fd1f1d123194f79bfc0b2c4762cf1adeb65b750102689c4fd42a851d9a32397ce673a43b3d25c83962b22534c51
'http://archive.ubuntu.com/ubuntu/pool/main/b/base-files/base-files_14.2ubuntu4.dsc' base-files_14.2ubuntu4.dsc 1738 SHA512:4ab1a61719b2acf5ee28133e0e278e6b5ff6ee7b212e459f96067959508a7308b2b33e1fcdc140717ce8effed77bfeeb88263e2ea8550bf6dbf937e582864c52
```

### `dpkg` source package: `base-passwd=3.6.8`

Binary Packages:

- `base-passwd=3.6.8`

Licenses: (parsed from: `/usr/share/doc/base-passwd/copyright`)

- `GPL-2`
- `public-domain`

Source:

```console
$ apt-get source -qq --print-uris base-passwd=3.6.8
'http://archive.ubuntu.com/ubuntu/pool/main/b/base-passwd/base-passwd_3.6.8.dsc' base-passwd_3.6.8.dsc 2044 SHA512:cacd3929c178191cacd4b08f810e28a76987938db2efd2c3a9a990ad8400f75f69760c21fc9c6b370bd7f181a678ae52a01817776972475f75b6d855dc72afbc
'http://archive.ubuntu.com/ubuntu/pool/main/b/base-passwd/base-passwd_3.6.8.tar.xz' base-passwd_3.6.8.tar.xz 61840 SHA512:f8d58fa5fa7c4242793121f43220012b328d55796af69b2def61630de2a180bff3bc72e816a24d4ab96cc3dd98bb677b68f6d00f9ee54568189822959f8a475e
```

### `dpkg` source package: `bash=5.3-3ubuntu1`

Binary Packages:

- `bash=5.3-3ubuntu1`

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
$ apt-get source -qq --print-uris bash=5.3-3ubuntu1
'http://archive.ubuntu.com/ubuntu/pool/main/b/bash/bash_5.3.orig.tar.xz' bash_5.3.orig.tar.xz 5571836 SHA512:79a1800b6b579a1cc4247c67fc2aceed9a7197f2ea91a3528365297eee1b20a860af27d6d8cadc3c4a3c91a9f8ac9e04c34d7a5e80b605e1252adffedd26e932
'http://archive.ubuntu.com/ubuntu/pool/main/b/bash/bash_5.3-3ubuntu1.debian.tar.xz' bash_5.3-3ubuntu1.debian.tar.xz 99008 SHA512:3cc40029e6d351005ca1819a09de71a3ffc3b31045f5e03faaf389dc6200f323a8e67e5802f272c40fb3d8e1bf9debb62ef4874782e9136820366fbae5d9cc93
'http://archive.ubuntu.com/ubuntu/pool/main/b/bash/bash_5.3-3ubuntu1.dsc' bash_5.3-3ubuntu1.dsc 2246 SHA512:71f5f6d08cf747c2a0fd91c3e3b7c7df4af9d7b8b377a378e486af0df2b0cec1d0b1be42972a5dfa63b13e3e1102572871835e11aa21bb7cf47f33a0d0270e1c
```

### `dpkg` source package: `bzip2=1.0.8-6build2`

Binary Packages:

- `libbz2-1.0:amd64=1.0.8-6build2`

Licenses: (parsed from: `/usr/share/doc/libbz2-1.0/copyright`)

- `BSD-variant`
- `GPL-2`

Source:

```console
$ apt-get source -qq --print-uris bzip2=1.0.8-6build2
'http://archive.ubuntu.com/ubuntu/pool/main/b/bzip2/bzip2_1.0.8.orig.tar.gz' bzip2_1.0.8.orig.tar.gz 810029 SHA512:083f5e675d73f3233c7930ebe20425a533feedeaaa9d8cc86831312a6581cefbe6ed0d08d2fa89be81082f2a5abdabca8b3c080bf97218a1bd59dc118a30b9f3
'http://archive.ubuntu.com/ubuntu/pool/main/b/bzip2/bzip2_1.0.8-6build2.debian.tar.bz2' bzip2_1.0.8-6build2.debian.tar.bz2 27136 SHA512:a7efd355101eb9751a90ad9d0d068a105f5ead3d69faa85074c31bb2ca61e7892270d40c476167814942765e7401b137a580d3eea5f2b67e0f6fefd309eb3072
'http://archive.ubuntu.com/ubuntu/pool/main/b/bzip2/bzip2_1.0.8-6build2.dsc' bzip2_1.0.8-6build2.dsc 2205 SHA512:e8422344d455bce7894722f57089c62ca441fec37a69e33c6444b05eb141ad6ed74dc6a86dd8d637d98f31ac2111900a113c29d7062687a4c7db07bb53b9eb7c
```

### `dpkg` source package: `cdebconf=0.283ubuntu1`

Binary Packages:

- `libdebconfclient0:amd64=0.283ubuntu1`

Licenses: (parsed from: `/usr/share/doc/libdebconfclient0/copyright`)

- `BSD-2-Clause`
- `BSD-2-clause`
- `GPL-2`
- `GPL-2+`

Source:

```console
$ apt-get source -qq --print-uris cdebconf=0.283ubuntu1
'http://archive.ubuntu.com/ubuntu/pool/main/c/cdebconf/cdebconf_0.283ubuntu1.tar.xz' cdebconf_0.283ubuntu1.tar.xz 287632 SHA512:358dcd0c13375ab5374d8b7a14d96025533b47689c142da62efb7e67c5810dcdd412d7bb4e866714dc83dda32343bae61a9fec26bceab57685d97986d6213268
'http://archive.ubuntu.com/ubuntu/pool/main/c/cdebconf/cdebconf_0.283ubuntu1.dsc' cdebconf_0.283ubuntu1.dsc 3053 SHA512:370de65110b204786305a4482ea02d0f155bdc35b2a70e605eac2065be7312ec999f72b6349dd1bf3429a324d004c8b0370fd2a3ce3b47b94f11a045347ec069
```

### `dpkg` source package: `coreutils-from=2ubuntu1`

Binary Packages:

- `coreutils=9.10+2ubuntu1`
- `coreutils-from-uutils=2ubuntu1`

Licenses: (parsed from: `/usr/share/doc/coreutils/copyright`, `/usr/share/doc/coreutils-from-uutils/copyright`)

- `GPL-3`

Source:

```console
$ apt-get source -qq --print-uris coreutils-from=2ubuntu1
'http://archive.ubuntu.com/ubuntu/pool/main/c/coreutils-from/coreutils-from_2ubuntu1.tar.xz' coreutils-from_2ubuntu1.tar.xz 8172 SHA512:d7fd0aa504fa83eedd306bff5f02e1f518efcb5b2f02ad356c7eb5849658940ffc9cde2b6eb364af1c5c3751f3ce5480d9f955c3fb2e214b5fbdb7e796315df6
'http://archive.ubuntu.com/ubuntu/pool/main/c/coreutils-from/coreutils-from_2ubuntu1.dsc' coreutils-from_2ubuntu1.dsc 2137 SHA512:6b322157422b4adcfb54cf204d8e85f9af6b62258d38ffa6f0d2d341884d98d06de3e2e9a2e094042fcf3193d24c3945df67f9fb3119b8ab0ed5cd23d35da737
```

### `dpkg` source package: `dash=0.5.13.5-2ubuntu1`

Binary Packages:

- `dash=0.5.13.5-2ubuntu1`

Licenses: (parsed from: `/usr/share/doc/dash/copyright`)

- `BSD-3-Clause`
- `BSD-3-clause`
- `GPL-2`
- `GPL-2+`
- `public-domain`

Source:

```console
$ apt-get source -qq --print-uris dash=0.5.13.5-2ubuntu1
'http://archive.ubuntu.com/ubuntu/pool/main/d/dash/dash_0.5.13.5.orig.tar.gz' dash_0.5.13.5.orig.tar.gz 261540 SHA512:ae326c110713a9da6b7afb977ca6fd931793b03011f0a7aa2c42e873f116ed09448deea9ef5ca4515fe3afe24e210e0aaa580f7de89934edda9cf31ee44c94dd
'http://archive.ubuntu.com/ubuntu/pool/main/d/dash/dash_0.5.13.5-2ubuntu1.debian.tar.xz' dash_0.5.13.5-2ubuntu1.debian.tar.xz 43004 SHA512:8791151d122a574e48ce9f23baf0f439d7e0c6e19d2f61202d8e85b68af27544fd3acaeb7f939b71c080f702842b56243b605ba4286056be0dd06ebde5f458ae
'http://archive.ubuntu.com/ubuntu/pool/main/d/dash/dash_0.5.13.5-2ubuntu1.dsc' dash_0.5.13.5-2ubuntu1.dsc 2079 SHA512:165f532aac3670fc5343e89ef539e3cab58e78a8a3789125dfd934f167fcb34d49e3ca695106e78e39b9b8082fb87b4772fc3ddc15b14cdbf15c16e7ae11ccc0
```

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
'http://archive.ubuntu.com/ubuntu/pool/main/d/db5.3/db5.3_5.3.28%2bdfsg2-12.dsc' db5.3_5.3.28+dfsg2-12.dsc 2466 SHA512:a2988c57d4a378b47bcf3abe144bd9450ab6a93ee32dca1917ba80829c58a43e7ae5c678677ce8c5e7604914bf42d5a54eeb57ec83fb806291dc8e9ef7e764ec
'http://archive.ubuntu.com/ubuntu/pool/main/d/db5.3/db5.3_5.3.28%2bdfsg2.orig.tar.xz' db5.3_5.3.28+dfsg2.orig.tar.xz 21287688 SHA512:f9c9d042702ef3fcfdd4b4859583048f3396b161009dc24b6d3a2c53533d58214239fc80e2c42db17e9f092df44d531502737f3b368b956bff49ef057b6b51ef
'http://archive.ubuntu.com/ubuntu/pool/main/d/db5.3/db5.3_5.3.28%2bdfsg2-12.debian.tar.xz' db5.3_5.3.28+dfsg2-12.debian.tar.xz 36544 SHA512:71c5a96b99d606cab17805d8e58b0bc9a92b9782dbd26ec1fd4fb1dda5ba716527de86c373e08f35d000aea01926e21f91437b3e2df7721f11e35d6f52a523cd
```

### `dpkg` source package: `debconf=1.5.92`

Binary Packages:

- `debconf=1.5.92`

Licenses: (parsed from: `/usr/share/doc/debconf/copyright`)

- `BSD-2-clause`

Source:

```console
$ apt-get source -qq --print-uris debconf=1.5.92
'http://archive.ubuntu.com/ubuntu/pool/main/d/debconf/debconf_1.5.92.dsc' debconf_1.5.92.dsc 2202 SHA512:d476203835f48e83eab16254520708e4283388869743fdc90d3aafe3a20e5db0b6a2575f512ae5e99144ada6b0527638c7a118ed99843d16a8a610ffeac90377
'http://archive.ubuntu.com/ubuntu/pool/main/d/debconf/debconf_1.5.92.tar.xz' debconf_1.5.92.tar.xz 610068 SHA512:7813912769918b5fe52902a09dce6747f9a81cd3f3c6388323e29d33381f48902ec2cccdab6d6f8bc92b06996ba760141155e2ddb948ac06b757bb25a70d2e42
```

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
'http://archive.ubuntu.com/ubuntu/pool/main/d/debianutils/debianutils_5.24.dsc' debianutils_5.24.dsc 1631 SHA512:3b7ffd5bd9a4c526c03c01acb056d7bd9db25fd6264dc2fa43f859ec7e8c5daa1b93b2a6f993742cf92ad74ec725264fa0bd6bc4842187b3c203a085811f76c7
'http://archive.ubuntu.com/ubuntu/pool/main/d/debianutils/debianutils_5.24.tar.xz' debianutils_5.24.tar.xz 83012 SHA512:808d80aa706f616ab365acffdd8671410eb159656c69e54acfc4ffed209a873d0106635443612f2a25bde83cb4f036ed62f198fe605fb4d364189d3dd288ac88
```

### `dpkg` source package: `diffutils=1:3.12-1ubuntu2`

Binary Packages:

- `diffutils=1:3.12-1ubuntu2`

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
$ apt-get source -qq --print-uris diffutils=1:3.12-1ubuntu2
'http://archive.ubuntu.com/ubuntu/pool/main/d/diffutils/diffutils_3.12.orig.tar.xz' diffutils_3.12.orig.tar.xz 1938800 SHA512:10b17cf1dcdfa9ca0e5db91d62c4a079ebe9fd7eafa3aaebd4eb7e6206e4d753f348496622aa281e1bd7f7fcde65ce4a886dcc4acbb59332ef980f224197b4e4
'http://archive.ubuntu.com/ubuntu/pool/main/d/diffutils/diffutils_3.12.orig.tar.xz.asc' diffutils_3.12.orig.tar.xz.asc 833 SHA512:8eb59b40156741fbfcac947f29f76aa0eefb9c8f819206cab9474da0ffe0154c6aa8b38435eccdd82ceb8c3565a6c548e8d2a0f771f1e8e1af15635854ec9c62
'http://archive.ubuntu.com/ubuntu/pool/main/d/diffutils/diffutils_3.12-1ubuntu2.debian.tar.xz' diffutils_3.12-1ubuntu2.debian.tar.xz 16468 SHA512:31710ddf7a6b3796f242b7a37da6eadc0dab63ffcc0f61ce66c005d86bca20ad3ddf2ea7aed6da1f74e11dc4ad378be6810051438eb9be59c8b0e43181d657fb
'http://archive.ubuntu.com/ubuntu/pool/main/d/diffutils/diffutils_3.12-1ubuntu2.dsc' diffutils_3.12-1ubuntu2.dsc 2342 SHA512:731b5b46889b00ef059f40d3ee5b2544f97def1ba32ffcd64d1d77024c6fdcd1755985a244cfebcc483f129487eaf22f13d718a48a1dcb16951772a145405d4e
```

### `dpkg` source package: `dpkg=1.23.7ubuntu2`

Binary Packages:

- `dpkg=1.23.7ubuntu2`

Licenses: (parsed from: `/usr/share/doc/dpkg/copyright`)

- `GPL-2`
- `GPL-2+`
- `public-domain-s-s-d`

Source:

```console
$ apt-get source -qq --print-uris dpkg=1.23.7ubuntu2
'http://archive.ubuntu.com/ubuntu/pool/main/d/dpkg/dpkg_1.23.7ubuntu2.tar.xz' dpkg_1.23.7ubuntu2.tar.xz 5773144 SHA512:1a1ee32a2b45d20eab557982c6b9b1c3fcaae4758ae7577d245cbc7441b726cb4b64baa4b15f741702094d95a7cf5bf0a7524d3f467da191150ff3a07e99d3d2
'http://archive.ubuntu.com/ubuntu/pool/main/d/dpkg/dpkg_1.23.7ubuntu2.dsc' dpkg_1.23.7ubuntu2.dsc 3511 SHA512:ba238c4ae884dc7cf5a96eb50f8c635cd350c0923f02a022da2aa6274e4b94322dcbb1a506df844d8e49b5b943a2219945d9b87025482ebbc356d06d17116c1f
```

### `dpkg` source package: `e2fsprogs=1.47.4-1`

Binary Packages:

- `e2fsprogs=1.47.4-1`
- `libcom-err2:amd64=1.47.4-1`
- `libext2fs2t64:amd64=1.47.4-1`
- `libss2:amd64=1.47.4-1`
- `logsave=1.47.4-1`

Licenses: (parsed from: `/usr/share/doc/e2fsprogs/copyright`, `/usr/share/doc/libcom-err2/copyright`, `/usr/share/doc/libext2fs2t64/copyright`, `/usr/share/doc/libss2/copyright`, `/usr/share/doc/logsave/copyright`)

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
'http://archive.ubuntu.com/ubuntu/pool/main/e/e2fsprogs/e2fsprogs_1.47.4-1.dsc' e2fsprogs_1.47.4-1.dsc 3138 SHA512:a19b0722026efedaf4948196e75e9a3609d97ebd0b6a311bcbb5b8119183221d9097d022d92edaf193c94810cbea84d2433af855abe86c839449100271013fec
'http://archive.ubuntu.com/ubuntu/pool/main/e/e2fsprogs/e2fsprogs_1.47.4.orig.tar.gz' e2fsprogs_1.47.4.orig.tar.gz 10106395 SHA512:5b5eb0cecf3dfc3c749d326604cf0000c52123f02b30270e7437fa2c1ee6bac8495df9329179505af601da3d0c87fb494393ad9c10c41c9b8b998ce23a0781fa
'http://archive.ubuntu.com/ubuntu/pool/main/e/e2fsprogs/e2fsprogs_1.47.4.orig.tar.gz.asc' e2fsprogs_1.47.4.orig.tar.gz.asc 488 SHA512:32c28d05f828e64e8add443dad7eba660042eb8333a9079037a6c9eace6a9842ba0542711e9ff6f3fd866ce41b39b18e32345ece6d3f13ffc8e73a8247c6bc0b
'http://archive.ubuntu.com/ubuntu/pool/main/e/e2fsprogs/e2fsprogs_1.47.4-1.debian.tar.xz' e2fsprogs_1.47.4-1.debian.tar.xz 94496 SHA512:8c034e5c76849a3eb78c4c717672e2546111a89cfa4497e72584952373257ad4900758949f447e7bff73db9cecb26fa9ebf402d0c10760ebfc9e9ab0ecbbde73
```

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
'http://archive.ubuntu.com/ubuntu/pool/main/f/findutils/findutils_4.11.0-3.dsc' findutils_4.11.0-3.dsc 2288 SHA512:3d898a46154df94a71100a005802fa66047ef2b1cf729a435b57aa434013a0f36c8db6d2bc1c934a85dd6bd52e508c419788b9a5c3ed25c1a93c9304782e56a2
'http://archive.ubuntu.com/ubuntu/pool/main/f/findutils/findutils_4.11.0.orig.tar.xz' findutils_4.11.0.orig.tar.xz 2451424 SHA512:1b667c5363b599135ceabab6b4b5388dbee6de4e7fa301f5dfefc854473e442fbfe7dda93a28a70505c026987acd375d13169f76d18da49d29c1fb2e09c83fef
'http://archive.ubuntu.com/ubuntu/pool/main/f/findutils/findutils_4.11.0.orig.tar.xz.asc' findutils_4.11.0.orig.tar.xz.asc 833 SHA512:00847206d4656ce6aed297b675493d9cc7c052656aaca27feaccea432dc8274de1a39bb306b031209427c59e62497e7201f464df8fe32191f4cb711c929e46f4
'http://archive.ubuntu.com/ubuntu/pool/main/f/findutils/findutils_4.11.0-3.debian.tar.xz' findutils_4.11.0-3.debian.tar.xz 36056 SHA512:2be38e1bcb419515aa3a4c9a5ea752fbc3ec3b6c9a85dea73ababda2b62d040d091a40c31bbdef6563eec9dae698c1c8a04caa548af2400bb86ab9c203597af1
```

### `dpkg` source package: `gcc-16=16.2.0-4ubuntu1`

Binary Packages:

- `gcc-16-base:amd64=16.2.0-4ubuntu1`
- `libgcc-s1:amd64=16.2.0-4ubuntu1`
- `libstdc++6:amd64=16.2.0-4ubuntu1`

Licenses: (parsed from: `/usr/share/doc/gcc-16-base/copyright`, `/usr/share/doc/libgcc-s1/copyright`, `/usr/share/doc/libstdc++6/copyright`)

- `Apache-2.0`
- `Artistic`
- `GFDL-1.2`
- `GPL`
- `GPL-3`
- `LGPL`

Source:

```console
$ apt-get source -qq --print-uris gcc-16=16.2.0-4ubuntu1
'http://archive.ubuntu.com/ubuntu/pool/main/g/gcc-16/gcc-16_16.2.0.orig.tar.gz' gcc-16_16.2.0.orig.tar.gz 112184330 SHA512:6eb6fb95b7d08335b4036f20c8794b1c009d5f8e0f227c2f3503813b48e8512a13044c639d7c409072d8c49a294a0d21d420349ec69c168a85adcede9604c8e2
'http://archive.ubuntu.com/ubuntu/pool/main/g/gcc-16/gcc-16_16.2.0-4ubuntu1.debian.tar.xz' gcc-16_16.2.0-4ubuntu1.debian.tar.xz 2914388 SHA512:407c7abd9682bc2eb05ee029cbf4a0b33e5a5fe2eee28641cc5a31c6b85431e00293c911e4c72acc6e617117c9f6c1c3590af9ed8f58970b520e23df643fde5f
'http://archive.ubuntu.com/ubuntu/pool/main/g/gcc-16/gcc-16_16.2.0-4ubuntu1.dsc' gcc-16_16.2.0-4ubuntu1.dsc 52946 SHA512:bc373f7de1389ecaef96d44813c0e67eb1504874ef682af16953bb07302c6f6002e6d73bab254c03dda17f714786bc4b626184b79ee4ad09ca6a3de939d72d9b
```

### `dpkg` source package: `glibc=2.44-1ubuntu2`

Binary Packages:

- `libc-bin=2.44-1ubuntu2`
- `libc-gconv-modules-extra:amd64=2.44-1ubuntu2`
- `libc6:amd64=2.44-1ubuntu2`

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
- `GFDL-1.3`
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

**WARNING:** unable to find source (`apt-get source` failed or returned no results)!  
This is *usually* due to a new package version being released and the old version being removed.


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
'http://archive.ubuntu.com/ubuntu/pool/main/g/grep/grep_3.12-1.dsc' grep_3.12-1.dsc 1647 SHA512:267043711608634df53a28221afeacb510ebeb85c10bb69257f3860552704651852097f2c447c14728f1c0c4212bfdc42f9ad69cfd11faf4232d702da717fae6
'http://archive.ubuntu.com/ubuntu/pool/main/g/grep/grep_3.12.orig.tar.xz' grep_3.12.orig.tar.xz 1918448 SHA512:c54b4db5a8b9afe098c088decd94977746305284d716666a60bac82b4edc0fae4acf828970b5b6fc7d58ecd549f638e17e6958f33a71fedcc7d7415b9228b161
'http://archive.ubuntu.com/ubuntu/pool/main/g/grep/grep_3.12.orig.tar.xz.asc' grep_3.12.orig.tar.xz.asc 833 SHA512:333755fd9e5879436789a19e9593667d6fb96c2d1b876a1c391eb9cd75d10bb7fbc10215db9838280e6006790c818ef4583b1ae22318a833a5b69264ca15dbf1
'http://archive.ubuntu.com/ubuntu/pool/main/g/grep/grep_3.12-1.debian.tar.xz' grep_3.12-1.debian.tar.xz 24160 SHA512:b7e3aed1874a943a8fcef27e55040f64304c3ecd505b20e6dbec4ce9b5ec658de1b5434c21afe4f4cde31115cab5532ed728311b19c4ee99537697cd7ddb6ba0
```

### `dpkg` source package: `gzip=1.14-1~exp2ubuntu3`

Binary Packages:

- `gzip=1.14-1~exp2ubuntu3`

Licenses: (parsed from: `/usr/share/doc/gzip/copyright`)

- `FSF-manpages`
- `GFDL-1.3`
- `GFDL-1.3+-no-invariant`
- `GPL-3`
- `GPL-3+`

Source:

```console
$ apt-get source -qq --print-uris gzip=1.14-1~exp2ubuntu3
'http://archive.ubuntu.com/ubuntu/pool/main/g/gzip/gzip_1.14.orig.tar.xz' gzip_1.14.orig.tar.xz 885748 SHA512:82aef53188b3e69b51b7ddab5b8c44a11a5b73c0039b22a315a0c7d244694feab0146748add4265901eb1b4c0cee8a9eb69594995f098830d964091af97079c5
'http://archive.ubuntu.com/ubuntu/pool/main/g/gzip/gzip_1.14-1%7eexp2ubuntu3.debian.tar.xz' gzip_1.14-1~exp2ubuntu3.debian.tar.xz 23876 SHA512:b49413b2fda234a58f7a1fc615c3c2c962db5052271ef69dca6cbc8a06c2b1b55757d4c038b636a813b25645c0638559039a89ae54202b46f3b98e2ccff1ba18
'http://archive.ubuntu.com/ubuntu/pool/main/g/gzip/gzip_1.14-1%7eexp2ubuntu3.dsc' gzip_1.14-1~exp2ubuntu3.dsc 1953 SHA512:1d4b4dfa2133c2af4d4a8d3ad5f29883dc209bd708c8ae2636c350f7ef3bf1a7697c588e83d07a952208262eb7592c26a4085755189c1019248986b7e59b0dde
```

### `dpkg` source package: `hostname=3.25build1`

Binary Packages:

- `hostname=3.25build1`

Licenses: (parsed from: `/usr/share/doc/hostname/copyright`)

- `GPL-2`

Source:

```console
$ apt-get source -qq --print-uris hostname=3.25build1
'http://archive.ubuntu.com/ubuntu/pool/main/h/hostname/hostname_3.25build1.tar.xz' hostname_3.25build1.tar.xz 12896 SHA512:b99c6e870198c1be17e5a4e68cecfe40e1f28b1e43595ab960c79afdd94877f0e34903dbb33d845060fa76e9ed64298c250bd27a03446ba6e0b61d135ed97e11
'http://archive.ubuntu.com/ubuntu/pool/main/h/hostname/hostname_3.25build1.dsc' hostname_3.25build1.dsc 1543 SHA512:f9f180a2b477d4e3d5e08714d8978c961558f289086a0f221d0483d223fc9201512ba554c5e356102c438216ffaadcda6d21e9db9e644dce41652388878c454e
```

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
'http://archive.ubuntu.com/ubuntu/pool/main/i/init-system-helpers/init-system-helpers_1.69%2bnmu3.dsc' init-system-helpers_1.69+nmu3.dsc 2384 SHA512:15cdb9ade7d93f2faddd7938fb1e708ea01a5cf766bce6b5a53a1be231ff3d28952d7b52def0e335675bda82089a1f06fab6c3f80cf5984f0386f646631c2fb5
'http://archive.ubuntu.com/ubuntu/pool/main/i/init-system-helpers/init-system-helpers_1.69%2bnmu3.tar.xz' init-system-helpers_1.69+nmu3.tar.xz 45820 SHA512:854732349d0ab2b8378de07fb88e5b5b1df77765622a5c6e6064bc4a0d0922111acb9b9b1c58ce5d8e785b8fb673542cdb1e488442c7cc52f5f1a523be8f1d44
```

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
'http://archive.ubuntu.com/ubuntu/pool/main/libb/libbsd/libbsd_0.12.2-3.dsc' libbsd_0.12.2-3.dsc 2611 SHA512:99d82bddb68ba5fc52c9b139028cb42317c24d4ee9e20940521fbe4c86886c6216beb55158c9753f046479f7b75a4125653426006fc934fa21e5f479551f7a3a
'http://archive.ubuntu.com/ubuntu/pool/main/libb/libbsd/libbsd_0.12.2.orig.tar.xz' libbsd_0.12.2.orig.tar.xz 446032 SHA512:ce43e4f0486d5f00d4a8119ee863eaaa2f968cae4aa3d622976bb31ad601dfc565afacef7ebade5eba33fff1c329b5296c6387c008d1e1805d878431038f8b21
'http://archive.ubuntu.com/ubuntu/pool/main/libb/libbsd/libbsd_0.12.2.orig.tar.xz.asc' libbsd_0.12.2.orig.tar.xz.asc 833 SHA512:c2e56aa572ce50d6342c0e45622958eba40319e09d45dc3cff6296cb10eebc0c4154d6f758dd2470a1794251fc0273d05ac2d735698eae83183769df5f7d44c3
'http://archive.ubuntu.com/ubuntu/pool/main/libb/libbsd/libbsd_0.12.2-3.debian.tar.xz' libbsd_0.12.2-3.debian.tar.xz 18892 SHA512:6682b13906f0e87005321a42e5647bdca38bc88b84c6e10071aed3432d42aac16fd513137832a6ac9cb5266c01dfd9e62ca72a2ce1796401a316484b7f883651
```

### `dpkg` source package: `libcap-ng=0.9.6-1build1`

Binary Packages:

- `libcap-ng0:amd64=0.9.6-1build1`

Licenses: (parsed from: `/usr/share/doc/libcap-ng0/copyright`)

- `GPL-2`
- `GPL-2+`
- `GPL-3`
- `LGPL-2.1`
- `LGPL-2.1+`

Source:

```console
$ apt-get source -qq --print-uris libcap-ng=0.9.6-1build1
'http://archive.ubuntu.com/ubuntu/pool/main/libc/libcap-ng/libcap-ng_0.9.6.orig.tar.gz' libcap-ng_0.9.6.orig.tar.gz 186293 SHA512:f92cde4c1ffa36d422a8842a5aaeeec1f6db3dde4cfaa813ef9879baceff29a659132eb54c9824ce49aec089954fd070d39a27a4283d0a09b63d6614c29f36cb
'http://archive.ubuntu.com/ubuntu/pool/main/libc/libcap-ng/libcap-ng_0.9.6-1build1.debian.tar.xz' libcap-ng_0.9.6-1build1.debian.tar.xz 7436 SHA512:a5c20d74bca0b2a40fa028361caa55e9d16603e09cf55a85c8a05ecbfa3e48e0947cfa00d39c452c9e9b81144a8731c680b00dc42cba46baa936581e04e200fb
'http://archive.ubuntu.com/ubuntu/pool/main/libc/libcap-ng/libcap-ng_0.9.6-1build1.dsc' libcap-ng_0.9.6-1build1.dsc 2448 SHA512:50885c5130571d2a262ee181a3f7236ff60361e03ca012ce7d8a5966e55c9eb3f32d7b2d01748142d79da1f58c4ef0c2d350ed75e57166b58a771891cf2a9aaf
```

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
'http://archive.ubuntu.com/ubuntu/pool/main/libm/libmd/libmd_1.3.0-1.dsc' libmd_1.3.0-1.dsc 2588 SHA512:c67608494d5d3e8a4b541f0bf61237e5740a3d50552614b30e51bc29bdf356bb899d12a61cbb5c2b009ff823fe8d00f8bb40b3941d79da68f3a4acd8e6ce2965
'http://archive.ubuntu.com/ubuntu/pool/main/libm/libmd/libmd_1.3.0.orig.tar.xz' libmd_1.3.0.orig.tar.xz 292952 SHA512:bc09299855fe21030fd15fcbf3981105b7c2fd1bc84ad9737a54e593236509d2f5cbef97feb7ec59cd520fbb95793f78c627b120b65b48ba4967fce4a1b47d5a
'http://archive.ubuntu.com/ubuntu/pool/main/libm/libmd/libmd_1.3.0.orig.tar.xz.asc' libmd_1.3.0.orig.tar.xz.asc 931 SHA512:901a4c6c6eca381224599f259fe34c04901ae6d966addf66a1e9b27648a854754d5fbae302f4ba552cd80fc9ad6a97e66e7d5e1f366ee5626b6a3766b29b8660
'http://archive.ubuntu.com/ubuntu/pool/main/libm/libmd/libmd_1.3.0-1.debian.tar.xz' libmd_1.3.0-1.debian.tar.xz 8820 SHA512:47b91f814192358fbfd2e5ed2f074601f36a5a661129d4d9fe929227dd2bdccd44129ed3002a77a0b620ea84aa3dcc505737197827dccba9f648cb59697ba549
```

### `dpkg` source package: `libseccomp=2.6.1-1ubuntu2`

Binary Packages:

- `libseccomp2:amd64=2.6.1-1ubuntu2`

Licenses: (parsed from: `/usr/share/doc/libseccomp2/copyright`)

- `LGPL-2.1`

Source:

```console
$ apt-get source -qq --print-uris libseccomp=2.6.1-1ubuntu2
'http://archive.ubuntu.com/ubuntu/pool/main/libs/libseccomp/libseccomp_2.6.1.orig.tar.gz' libseccomp_2.6.1.orig.tar.gz 656231 SHA512:468404874ee013177f048611a4fefef87f4ee01b83d991f8bf9026c8fdb8506badd613e0355ad8222c5a7f51162b6829de6d72fc53222a56e0e123d5e85f73c4
'http://archive.ubuntu.com/ubuntu/pool/main/libs/libseccomp/libseccomp_2.6.1.orig.tar.gz.asc' libseccomp_2.6.1.orig.tar.gz.asc 833 SHA512:2ca5e1d4dac4d1394bd8518504ee9fa4febb269e3105270b7fe4091d4ae16b4a0003c8a64ef9b373d85728c2335ed826415cca1f55821a394fe6a7a7863ea60d
'http://archive.ubuntu.com/ubuntu/pool/main/libs/libseccomp/libseccomp_2.6.1-1ubuntu2.debian.tar.xz' libseccomp_2.6.1-1ubuntu2.debian.tar.xz 25716 SHA512:b588f97c0f58fcdde20e4852496e410aa00423ccff2ca5e152ae2e0fb824d305b901c263c8e2443e9f430b6929b811d53c1b14ae6546c7bc00f7049f50b7d611
'http://archive.ubuntu.com/ubuntu/pool/main/libs/libseccomp/libseccomp_2.6.1-1ubuntu2.dsc' libseccomp_2.6.1-1ubuntu2.dsc 2766 SHA512:1256819f2f474b21afd720b0ee351b92b00bd058410a81a8221f4643b51b36d3fa1e12ce2426335bcb4cd7ebfc9c5e206dffd32f23535943f9d53817cde902f6
```

### `dpkg` source package: `libselinux=3.11-2.1build1`

Binary Packages:

- `libselinux1:amd64=3.11-2.1build1`

Licenses: (parsed from: `/usr/share/doc/libselinux1/copyright`)

- `GPL-2`
- `public-domain`

Source:

```console
$ apt-get source -qq --print-uris libselinux=3.11-2.1build1
'http://archive.ubuntu.com/ubuntu/pool/main/libs/libselinux/libselinux_3.11.orig.tar.gz' libselinux_3.11.orig.tar.gz 208732 SHA512:49eb0b180b77b4b61505117ecd98ab9fdd79a36801b6d2216813ea370a02ba4f58a0f87a18e92a2d4eeffc11d9df67e4692d2d8f5d3ee77a2abd3f606196aaad
'http://archive.ubuntu.com/ubuntu/pool/main/libs/libselinux/libselinux_3.11.orig.tar.gz.asc' libselinux_3.11.orig.tar.gz.asc 833 SHA512:fa950a332a353dfbb7959b785956076d0547b6cf5387ecbaeeb11f8171a4fc3679772707364dee4bf8db76232eb2ea6a8f0280674a8351dcf98074892c3100de
'http://archive.ubuntu.com/ubuntu/pool/main/libs/libselinux/libselinux_3.11-2.1build1.debian.tar.xz' libselinux_3.11-2.1build1.debian.tar.xz 53196 SHA512:d1bc9d2681701f06d829d6f97718bd1e2b3472e7bf6f479f82d8c4f90bb5a57dc49367ce8508e7908b193c0bcb7e99b66563444a1fed38253d5381d7cfa91f7c
'http://archive.ubuntu.com/ubuntu/pool/main/libs/libselinux/libselinux_3.11-2.1build1.dsc' libselinux_3.11-2.1build1.dsc 3162 SHA512:322a8b2ed10570b164ca3ec10560cb41297332edb8b067d2ed4e4d653bb806eeab5efc5b26074f68d6b05f4dcffab85e90157eac941cf2d118089660536b21bf
```

### `dpkg` source package: `libsemanage=3.11-1build1`

Binary Packages:

- `libsemanage-common=3.11-1build1`
- `libsemanage2:amd64=3.11-1build1`

Licenses: (parsed from: `/usr/share/doc/libsemanage-common/copyright`, `/usr/share/doc/libsemanage2/copyright`)

- `GPL-2`
- `LGPL-2.1`
- `LGPL-2.1+`

Source:

```console
$ apt-get source -qq --print-uris libsemanage=3.11-1build1
'http://archive.ubuntu.com/ubuntu/pool/main/libs/libsemanage/libsemanage_3.11.orig.tar.gz' libsemanage_3.11.orig.tar.gz 185656 SHA512:cafcdac9ba9a65f7940929f3e36e7e35ece6ef5cb97723e459ba7fdaaf937708873cb1c273733830f7fc54679c4cf6ae0189322231748d318a6db2851db1d11a
'http://archive.ubuntu.com/ubuntu/pool/main/libs/libsemanage/libsemanage_3.11-1build1.debian.tar.xz' libsemanage_3.11-1build1.debian.tar.xz 38444 SHA512:98d4f9d3c1c892f5497c5562999782cd47cafaf26035a4f67eab88184e1f31241b83ec0fef49af461f92ae562d21f431480e22680ac69aff57ff557fb2b29ce0
'http://archive.ubuntu.com/ubuntu/pool/main/libs/libsemanage/libsemanage_3.11-1build1.dsc' libsemanage_3.11-1build1.dsc 2795 SHA512:a980ccea47a0a8a5cddedd8e4cecb71ddbadd476b6fc2d1b7e72d00290b110229725aa6660fb359b2df9e46b9537eae90038e3831c0b8e4860195f1819f27d4f
```

### `dpkg` source package: `libsepol=3.11-1`

Binary Packages:

- `libsepol2:amd64=3.11-1`

Licenses: (parsed from: `/usr/share/doc/libsepol2/copyright`)

- `GPL-2`
- `GPL-2+`
- `LGPL-2.1`
- `LGPL-2.1+`
- `Zlib`

Source:

```console
$ apt-get source -qq --print-uris libsepol=3.11-1
'http://archive.ubuntu.com/ubuntu/pool/main/libs/libsepol/libsepol_3.11-1.dsc' libsepol_3.11-1.dsc 2233 SHA512:18d980631a14635002d01d6dbf0800c29127159a892c1f2490fbc8784f95d6c28ad62b89e8aebda992d3b1cca32818fb80063f26228920a6352a2579be47b6a3
'http://archive.ubuntu.com/ubuntu/pool/main/libs/libsepol/libsepol_3.11.orig.tar.gz' libsepol_3.11.orig.tar.gz 533422 SHA512:38335292be8b8ce8b22bb2a0e481f92e2bbf532d9a2ee5319ada0b3fd294df487e5eba8041bac2a09ef7b048fee13ca0520c34cb3283fea1f95fcc5752f66b81
'http://archive.ubuntu.com/ubuntu/pool/main/libs/libsepol/libsepol_3.11.orig.tar.gz.asc' libsepol_3.11.orig.tar.gz.asc 833 SHA512:80f37aa5447be9ac3e8b08a2e83a1c805128df279c16b31340ab18790185802362323ed39f1ee4a2b489f94919c222605d1bb29c09ee801349e850877c01322a
'http://archive.ubuntu.com/ubuntu/pool/main/libs/libsepol/libsepol_3.11-1.debian.tar.xz' libsepol_3.11-1.debian.tar.xz 21648 SHA512:f80a841a225ddf2d85cfac409a21b81ad8095722414b6e7a9d4486e506f510f085ab0a50d8edf58bf79c23e4d9cc7e550209188e8dc79f465cd8be432d509bdc
```

### `dpkg` source package: `libxcrypt=1:4.5.2+20251210-1`

Binary Packages:

- `libcrypt1:amd64=1:4.5.2+20251210-1`

**WARNING:** unable to detect licenses! (package likely not compliant with DEP-5)  
If source is available (seen below), check the contents of `debian/copyright` within it.


Source:

```console
$ apt-get source -qq --print-uris libxcrypt=1:4.5.2+20251210-1
'http://archive.ubuntu.com/ubuntu/pool/main/libx/libxcrypt/libxcrypt_4.5.2%2b20251210-1.dsc' libxcrypt_4.5.2+20251210-1.dsc 2503 SHA512:f3e4899812164df0387dc9734e280082e2d736f283e2d4188e7f53460e9393ccbe09d1164bd9827e7718b96dd214777447216692432a408d37501b5d113ea35b
'http://archive.ubuntu.com/ubuntu/pool/main/libx/libxcrypt/libxcrypt_4.5.2%2b20251210.orig.tar.xz' libxcrypt_4.5.2+20251210.orig.tar.xz 433520 SHA512:ca004d214406cef4f17b49c338dc01341db0028be19dfa9329f837aa0c6728e298d29685d33991ed79c311d92846711b28530d8088ff4e0ab5661c52bedc7bac
'http://archive.ubuntu.com/ubuntu/pool/main/libx/libxcrypt/libxcrypt_4.5.2%2b20251210-1.debian.tar.xz' libxcrypt_4.5.2+20251210-1.debian.tar.xz 8732 SHA512:c6e9388ef7b138d6b73bb9468afd3add95ccf2c8716529c942bafe09b42ebe968502a46cc782dea8ceb53a5f331f88bbce441d265f4dac74c1e3258ad6825090
```

### `dpkg` source package: `libzstd=1.5.7+dfsg-4`

Binary Packages:

- `libzstd1:amd64=1.5.7+dfsg-4`

Licenses: (parsed from: `/usr/share/doc/libzstd1/copyright`)

- `BSD-3-clause`
- `Expat`
- `GPL-2`
- `zlib`

Source:

```console
$ apt-get source -qq --print-uris libzstd=1.5.7+dfsg-4
'http://archive.ubuntu.com/ubuntu/pool/main/libz/libzstd/libzstd_1.5.7%2bdfsg-4.dsc' libzstd_1.5.7+dfsg-4.dsc 2507 SHA512:b017f2d585378650db539582a69f742b9496667c803bb88b60003ecc2c5ba416ec063ff66e06c5531cc20d97887f224b111d53f6e4bc5bdc2f04adf4cd3d3182
'http://archive.ubuntu.com/ubuntu/pool/main/libz/libzstd/libzstd_1.5.7%2bdfsg.orig.tar.xz' libzstd_1.5.7+dfsg.orig.tar.xz 1834780 SHA512:74604a877f899df6a47e88b895334c0fe35af9d096d472f535e772b156bf61e5529833173ea766dbf5e58fc20ce40a2e47ff1cbed8ff7f2bbd506c6634ae5145
'http://archive.ubuntu.com/ubuntu/pool/main/libz/libzstd/libzstd_1.5.7%2bdfsg-4.debian.tar.xz' libzstd_1.5.7+dfsg-4.debian.tar.xz 22852 SHA512:8e28eee95924b8e9d080dfa29d7c93dddbc5ffa0a7351d8248de72995df3c617ff8a197239c86c066e1c1ba19076acc1af203e61e7252ae35d0bea78d040abcd
```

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
'http://archive.ubuntu.com/ubuntu/pool/main/l/lz4/lz4_1.10.0-10.dsc' lz4_1.10.0-10.dsc 2069 SHA512:6d517603c989e5fa59021424b696d5b40568d992ca954f937353b04e9060c8afd06d0ab1c5930df003570ada8fe3752bcfce9a1b8597b7bc50b216afaabdc30d
'http://archive.ubuntu.com/ubuntu/pool/main/l/lz4/lz4_1.10.0.orig.tar.gz' lz4_1.10.0.orig.tar.gz 387114 SHA512:8c4ceb217e6dc8e7e0beba99adc736aca8963867bcf9f970d621978ba11ce92855912f8b66138037a1d2ae171e8e17beb7be99281fea840106aa60373c455b28
'http://archive.ubuntu.com/ubuntu/pool/main/l/lz4/lz4_1.10.0-10.debian.tar.xz' lz4_1.10.0-10.debian.tar.xz 12760 SHA512:2cb99819b123f8dcf620a3e25aff63fdc5a261a5487afc6d583a581444a10b2d3be232f8432c2b7b945b8225a958e57e2c31186c53ec715d0f38c68effbed152
```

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
'http://archive.ubuntu.com/ubuntu/pool/main/m/mawk/mawk_1.3.4.20260302-2.dsc' mawk_1.3.4.20260302-2.dsc 3238 SHA512:1c918b54a5863e3b9e0e44666344bb6918cf7eca60ec813d16736d0ad4ea6c916185d82d326b9daf730e1e1419fc00782e5a690d276b156092ab251cf5c90c8b
'http://archive.ubuntu.com/ubuntu/pool/main/m/mawk/mawk_1.3.4.20260302.orig.tar.gz' mawk_1.3.4.20260302.orig.tar.gz 438318 SHA512:9ee6442d9475e895aef0f2f1b623c91c6e795561c2b4c25b9d9a42ce3aa5c1e622141f85a34a8012b6145b7509cdce2f7faefb3bb863267b6982543888a42370
'http://archive.ubuntu.com/ubuntu/pool/main/m/mawk/mawk_1.3.4.20260302.orig.tar.gz.asc' mawk_1.3.4.20260302.orig.tar.gz.asc 729 SHA512:df4e87f6fb3ee1f37d76f13ce6f7e08dbd4ec757271bef92b5fb27ba17a24cd3d19f89a013dc3f924c11a78278c1d4d2d3e5c1173540139097fc791775d03ace
'http://archive.ubuntu.com/ubuntu/pool/main/m/mawk/mawk_1.3.4.20260302-2.debian.tar.xz' mawk_1.3.4.20260302-2.debian.tar.xz 16192 SHA512:809570951713d98579507562f03a664402180576b2d8b5516b529efcf3bc38a89efad086c56cbdc9ec3c15c03eea638d5758129549ee88094646a300117d01c2
```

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
'http://archive.ubuntu.com/ubuntu/pool/main/n/ncurses/ncurses_6.6%2b20260608-2.dsc' ncurses_6.6+20260608-2.dsc 4163 SHA512:8025574188595a3187e2062a970b9a37e3ab17ca313d9ac7028536f3dedf4dd955455f471ff299355b2b4133e65ecaa05414d5b930f2c9ccfda8563057f3d870
'http://archive.ubuntu.com/ubuntu/pool/main/n/ncurses/ncurses_6.6%2b20260608.orig.tar.gz' ncurses_6.6+20260608.orig.tar.gz 3806095 SHA512:0731329aff788b050a1ad0803d82fab97564a5f663c368d2d9fa993329d61a3834bf05b9e833ce57293baf7eca4b0299dbd7293431503f0644861cb322ace248
'http://archive.ubuntu.com/ubuntu/pool/main/n/ncurses/ncurses_6.6%2b20260608.orig.tar.gz.asc' ncurses_6.6+20260608.orig.tar.gz.asc 729 SHA512:f3c00596d152b6232d6608da23070c56c25bdf34166eb56d6b05cf5a0e07897db5bc2dad8bfab3f182a43e9b29a1bf2063e320f659996a85ee2122fb6aef3944
'http://archive.ubuntu.com/ubuntu/pool/main/n/ncurses/ncurses_6.6%2b20260608-2.debian.tar.xz' ncurses_6.6+20260608-2.debian.tar.xz 50996 SHA512:12cb9d146014977e673adc86ba5adf365ccdbd31df585403a7d0d1ba4645d4b6be4300a6a3255992b11d64be3d21bbf21fa5606a853c50173def844b5e34b2a0
```

### `dpkg` source package: `openssl=4.0.3-1ubuntu1`

Binary Packages:

- `libssl4:amd64=4.0.3-1ubuntu1`
- `openssl-provider-legacy=4.0.3-1ubuntu1`

Licenses: (parsed from: `/usr/share/doc/libssl4/copyright`, `/usr/share/doc/openssl-provider-legacy/copyright`)

- `Apache-2.0`
- `Artistic`
- `GPL-1`
- `GPL-1+`

Source:

```console
$ apt-get source -qq --print-uris openssl=4.0.3-1ubuntu1
'http://archive.ubuntu.com/ubuntu/pool/main/o/openssl/openssl_4.0.3.orig.tar.gz' openssl_4.0.3.orig.tar.gz 55235667 SHA512:cc424e5f8470a47e2c7345e95516a6a0e2a5eee0fe4feef3de3d39b75071b1f42f4a2388d1c8926652bba4082108b7050ddc30b274543b62937c46bdcad3b3c0
'http://archive.ubuntu.com/ubuntu/pool/main/o/openssl/openssl_4.0.3.orig.tar.gz.asc' openssl_4.0.3.orig.tar.gz.asc 931 SHA512:ca9f618da22caeb58d8e93c7181371f3852f99e5ce0099030b1a4b6c9443c4ac36b23790d7a5bb9feca14dd39134da610685c4b6ce8ae5c51272311dc7775a40
'http://archive.ubuntu.com/ubuntu/pool/main/o/openssl/openssl_4.0.3-1ubuntu1.debian.tar.xz' openssl_4.0.3-1ubuntu1.debian.tar.xz 70728 SHA512:3f76e14c13a250a576b419f6462b8748aa068afc6ef2ef105adeb9c41b8049d44ae05933c70747628101e8583c7d8111bb7a4bcefa86fd6ed0106b59a0cb24f4
'http://archive.ubuntu.com/ubuntu/pool/main/o/openssl/openssl_4.0.3-1ubuntu1.dsc' openssl_4.0.3-1ubuntu1.dsc 2920 SHA512:48ce6682c7bba501bbdacb4596cf1802e79e71cf899bb8e9b16e2e89a5bf8ef28afe4f87ccee343301ccc7788a0cccae7844fedd90467d842bcedca0a5866ef6
```

### `dpkg` source package: `pam=1.7.0-8ubuntu1`

Binary Packages:

- `libpam-modules:amd64=1.7.0-8ubuntu1`
- `libpam-modules-bin=1.7.0-8ubuntu1`
- `libpam-runtime=1.7.0-8ubuntu1`
- `libpam0g:amd64=1.7.0-8ubuntu1`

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
$ apt-get source -qq --print-uris pam=1.7.0-8ubuntu1
'http://archive.ubuntu.com/ubuntu/pool/main/p/pam/pam_1.7.0.orig.tar.xz' pam_1.7.0.orig.tar.xz 507824 SHA512:ab5cadb0eb5e95e36146fdbbc77eef4e5e0f38aeee4e819b080a1316f69969c3c33e4a2daf3246ded4c2e58ce517d7f1acb0d8de02a4898ff753f4c3aeec51cf
'http://archive.ubuntu.com/ubuntu/pool/main/p/pam/pam_1.7.0.orig.tar.xz.asc' pam_1.7.0.orig.tar.xz.asc 801 SHA512:573bef1d63c0ce4efb5d1efd71a582f6ff679f2e278c326f66e142175cf67e42404453d41b92c5ce201b7d41db7b0617695f0d0972a812f0ab19553dec37192e
'http://archive.ubuntu.com/ubuntu/pool/main/p/pam/pam_1.7.0-8ubuntu1.debian.tar.xz' pam_1.7.0-8ubuntu1.debian.tar.xz 194688 SHA512:fc568a9b35218f100dec9a97a4d9fe443c850c3790fe266bbf01e492757c6b24d1d59cedc6f147758d7927be1e3fd784815ba0e900032d4e7e4f645e9e9b88c8
'http://archive.ubuntu.com/ubuntu/pool/main/p/pam/pam_1.7.0-8ubuntu1.dsc' pam_1.7.0-8ubuntu1.dsc 2885 SHA512:af704fa4ecb94992d837a90522a604480b2a1cd3dd2e6741dbcd987a4f6adf85be0464f495f7a397bfcde309180a1d623061f98d5e5b36582a5bb3a4105de14c
```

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
'http://archive.ubuntu.com/ubuntu/pool/main/p/pcre2/pcre2_10.49-1.dsc' pcre2_10.49-1.dsc 2329 SHA512:fe66463dbc95afb756ce1cde19f2baedce73bb51254b8072ea6252375cf0440073a46ad8ed312e2508aef92809d176425075525ffc68746f214c44f9e045e035
'http://archive.ubuntu.com/ubuntu/pool/main/p/pcre2/pcre2_10.49.orig.tar.gz' pcre2_10.49.orig.tar.gz 2880625 SHA512:6cfd9f824837078bea959ea89c1494950987892ec9b8546691b1aa94fde37c60429c4711c55f9a629c8a6a86bb6ebae738b3a0ebf6e42c70ab008ec6c394aca0
'http://archive.ubuntu.com/ubuntu/pool/main/p/pcre2/pcre2_10.49-1.diff.gz' pcre2_10.49-1.diff.gz 7926 SHA512:11d4634bda4fb680b4db9ded9f1f8307916e37c7a8bc01a3de443c8047ee6b93f57633fd571908ad795cc68ca534900dceb1f74f43cc2014b955da5b455d070e
```

### `dpkg` source package: `perl=5.44.0-3ubuntu1`

Binary Packages:

- `perl-base=5.44.0-3ubuntu1`

Licenses: (parsed from: `/usr/share/doc/perl-base/copyright`)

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
$ apt-get source -qq --print-uris perl=5.44.0-3ubuntu1
'http://archive.ubuntu.com/ubuntu/pool/main/p/perl/perl_5.44.0.orig-regen-configure.tar.xz' perl_5.44.0.orig-regen-configure.tar.xz 422344 SHA512:0308a66b00d89ae2e9f1a6fa727c615d207f9faaba72432a9db0b5f77801729a8240cc0a13a969e5c98e10a0ea0b44c029b25a062f3b8bca6339e0ece9f124a4
'http://archive.ubuntu.com/ubuntu/pool/main/p/perl/perl_5.44.0.orig.tar.xz' perl_5.44.0.orig.tar.xz 14919940 SHA512:734d00d00678add11544e8f483bf953e61ae391aa6a2bba61ec4e7727275e243cc411525d30e6a73f70ccc0603ebe85bc0c6dd69b0106a6162e21a4595d11075
'http://archive.ubuntu.com/ubuntu/pool/main/p/perl/perl_5.44.0-3ubuntu1.debian.tar.xz' perl_5.44.0-3ubuntu1.debian.tar.xz 168288 SHA512:a95b217bdbb4765005b88c80e4e8330737a4c1232f1980bbf30c3ae6db366353ccf02b7907aedcd2dadc10b5292ef3598ebfcd855a2a48eaec1867ebfb30f747
'http://archive.ubuntu.com/ubuntu/pool/main/p/perl/perl_5.44.0-3ubuntu1.dsc' perl_5.44.0-3ubuntu1.dsc 3015 SHA512:3b9c96d83fdbc8a40d7313dece90ccfdb37bd1b60d0868c93f287694a57921b9061900a74fc64fcef38e7a0f7d3f3163de3ad5fa31d37848dcd9e45ebf466c0d
```

### `dpkg` source package: `procps=2:4.0.7-1.1ubuntu1`

Binary Packages:

- `libproc2-1:amd64=2:4.0.7-1.1ubuntu1`
- `procps=2:4.0.7-1.1ubuntu1`

Licenses: (parsed from: `/usr/share/doc/libproc2-1/copyright`, `/usr/share/doc/procps/copyright`)

- `GPL-2`
- `GPL-2.0+`
- `LGPL-2`
- `LGPL-2.0+`
- `LGPL-2.1`
- `LGPL-2.1+`

Source:

```console
$ apt-get source -qq --print-uris procps=2:4.0.7-1.1ubuntu1
'http://archive.ubuntu.com/ubuntu/pool/main/p/procps/procps_4.0.7.orig.tar.xz' procps_4.0.7.orig.tar.xz 1585496 SHA512:dd3e07a4fac3c0c70302d223d6854e62a55aea3520fbc0b107d583578a94f0cf19b512c37cfdf825775c04554bb6b4ed5e1684f3b4e48ca3a7273e3527083fab
'http://archive.ubuntu.com/ubuntu/pool/main/p/procps/procps_4.0.7-1.1ubuntu1.debian.tar.xz' procps_4.0.7-1.1ubuntu1.debian.tar.xz 38080 SHA512:93692ff656e9370aef6eaf8c85163744770c51b2c3d7f1ed2125c1230646f3e9cb7a7551dd1ac1d3218e5b53c1cea53c7431fc1aa685dea148f6d9ebf658d04b
'http://archive.ubuntu.com/ubuntu/pool/main/p/procps/procps_4.0.7-1.1ubuntu1.dsc' procps_4.0.7-1.1ubuntu1.dsc 2255 SHA512:a1ef4edb7c6b7d4d1813fa5c004925dd57bca2472b211e9a3508dd4ed0d3bd411419c2c63ad248ceef3e77e9060ff69cc0844d96ad2ba175a3223a0a1b079da6
```

### `dpkg` source package: `rust-coreutils=0.12.0-1ubuntu2`

Binary Packages:

- `rust-coreutils=0.12.0-1ubuntu2`

Licenses: (parsed from: `/usr/share/doc/rust-coreutils/copyright`)

- `Apache-2.0`
- `CC-BY-4.0`
- `MIT`
- `permissive`

Source:

```console
$ apt-get source -qq --print-uris rust-coreutils=0.12.0-1ubuntu2
'http://archive.ubuntu.com/ubuntu/pool/main/r/rust-coreutils/rust-coreutils_0.12.0.orig-l10n.tar.gz' rust-coreutils_0.12.0.orig-l10n.tar.gz 781662 SHA512:b2d6723079c7492d16ab5b5aacc60b25c5c097592c8728e9499ce0712944d171d70ae495b9ea943a5e98ce0dc01de39b082a0e5e93a1b2b921d9b7c585659eba
'http://archive.ubuntu.com/ubuntu/pool/main/r/rust-coreutils/rust-coreutils_0.12.0.orig.tar.gz' rust-coreutils_0.12.0.orig.tar.gz 2911221 SHA512:535bbc0c25c057908e2738aca9ad7869f8795a166bcc9de0980b9ded09c64de580f0b079b4ee20ad930ba6bac8abeb9db1af10635161dbba54e5409361c70e4d
'http://archive.ubuntu.com/ubuntu/pool/main/r/rust-coreutils/rust-coreutils_0.12.0-1ubuntu2.debian.tar.xz' rust-coreutils_0.12.0-1ubuntu2.debian.tar.xz 34517888 SHA512:94715290a3843926d3d8fe817304d1ae64b96564bae8c233f35982bb699fe22faa34f1b3c4c9d3195f5eeb76b0765d6f059e317fd2ac5f90c66fdc317eeef434
'http://archive.ubuntu.com/ubuntu/pool/main/r/rust-coreutils/rust-coreutils_0.12.0-1ubuntu2.dsc' rust-coreutils_0.12.0-1ubuntu2.dsc 8798 SHA512:49bb4960903f2a5d8229c9a166f46b484786ea4de58cea1e009ca8eaeea1e4dddf572038659a127950cef20ea2cf0df8039ef29c0e12f98125251f6ee0a22378
```

### `dpkg` source package: `rust-sequoia-sqv=1.4.0-1ubuntu2`

Binary Packages:

- `sqv=1.4.0-1ubuntu2`

Licenses: (parsed from: `/usr/share/doc/sqv/copyright`)

- `LGPL-2`
- `LGPL-2.0-or-later`

Source:

```console
$ apt-get source -qq --print-uris rust-sequoia-sqv=1.4.0-1ubuntu2
'http://archive.ubuntu.com/ubuntu/pool/main/r/rust-sequoia-sqv/rust-sequoia-sqv_1.4.0.orig.tar.gz' rust-sequoia-sqv_1.4.0.orig.tar.gz 164331 SHA512:527e6428182d8ecc9d1fed110c73e1a34a915b119b3fefbdc6b2a1e1c0ec98497fc9b291df6dea2a82a2241bf206db0715bab05df7dddf8a794ffe4dc84ff083
'http://archive.ubuntu.com/ubuntu/pool/main/r/rust-sequoia-sqv/rust-sequoia-sqv_1.4.0-1ubuntu2.debian.tar.xz' rust-sequoia-sqv_1.4.0-1ubuntu2.debian.tar.xz 11380080 SHA512:ca5840989727e5f8174be4ab13b2b9f054e64c56c569c426bb9b8cb329bea4a8b47f7ca863a869e78e6702b6ab9888b9104098dce678630366b26a8cb2fd2608
'http://archive.ubuntu.com/ubuntu/pool/main/r/rust-sequoia-sqv/rust-sequoia-sqv_1.4.0-1ubuntu2.dsc' rust-sequoia-sqv_1.4.0-1ubuntu2.dsc 5483 SHA512:4a05bde8e939e72c6989073c89b0b1d92789471814b195e34bc9dd14b54f7ea5165a2219f7ad52c3a3d2bf4d0e343807f8f546661758f909734d358a40d36a3a
```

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
'http://archive.ubuntu.com/ubuntu/pool/main/s/sed/sed_4.9-3.dsc' sed_4.9-3.dsc 1860 SHA512:86d5624464b1208f04b08977a4d279f36041c5efc35658e403984cc81054e7065d780c4593e7faf83dd5cf7e19378293a1f530c3bd49ea9e589a7a7f027ebf6a
'http://archive.ubuntu.com/ubuntu/pool/main/s/sed/sed_4.9.orig.tar.xz' sed_4.9.orig.tar.xz 1397092 SHA512:36157a4b4a2430cf421b7bd07f1675d680d9f1616be96cf6ad6ee74a9ec0fe695f8d0b1e1f0b008bbb33cc7fcde5e1c456359bbbc63f8aebdd4fedc3982cf6dc
'http://archive.ubuntu.com/ubuntu/pool/main/s/sed/sed_4.9-3.debian.tar.xz' sed_4.9-3.debian.tar.xz 63196 SHA512:73474eb40ad4dce95378d529c1398ecc283d910e7e293edadec7259bf9668f9e7e8c8612010b0f07cd937c604eeb98d6edce26d16d150edc5b159786bf8e5ef3
```

### `dpkg` source package: `sensible-utils=0.0.26build1`

Binary Packages:

- `sensible-utils=0.0.26build1`

Licenses: (parsed from: `/usr/share/doc/sensible-utils/copyright`)

- `All-permissive`
- `GPL-2`
- `GPL-2+`
- `configure`
- `installsh`

Source:

```console
$ apt-get source -qq --print-uris sensible-utils=0.0.26build1
'http://archive.ubuntu.com/ubuntu/pool/main/s/sensible-utils/sensible-utils_0.0.26build1.tar.xz' sensible-utils_0.0.26build1.tar.xz 76808 SHA512:e07fb2499d79d7fb8d50e9fb6b3f8be0cfd71722fc3275159395e4aa6d13fd5f95034454b8a669aa6f59f6997c7ebf3410739afd0700f26796bcd85f8dece713
'http://archive.ubuntu.com/ubuntu/pool/main/s/sensible-utils/sensible-utils_0.0.26build1.dsc' sensible-utils_0.0.26build1.dsc 1730 SHA512:94ebf17d5aaa6c4ce36c6ebbe2dbce8d53d8724432a42971f6faf485ed1f7a855bbbeafbb0b9343227dbd34cfaaa3e0ed4cbe19d8f77eb3e7e43e7a2ab8893df
```

### `dpkg` source package: `shadow=1:4.20.3-1ubuntu1`

Binary Packages:

- `login.defs=1:4.20.3-1ubuntu1`
- `passwd=1:4.20.3-1ubuntu1`

Licenses: (parsed from: `/usr/share/doc/login.defs/copyright`, `/usr/share/doc/passwd/copyright`)

- `BSD-3-clause`
- `GPL-1`
- `GPL-2`
- `GPL-2+`

Source:

```console
$ apt-get source -qq --print-uris shadow=1:4.20.3-1ubuntu1
'http://archive.ubuntu.com/ubuntu/pool/main/s/shadow/shadow_4.20.3.orig.tar.xz' shadow_4.20.3.orig.tar.xz 2331188 SHA512:1ae3cf1e0a2538133f17a79f87728264adb44fed74527055dab172958d75a67714a2288ec641475163cb64434b0841a59d78e28c37b628e79d46ea48f68d5934
'http://archive.ubuntu.com/ubuntu/pool/main/s/shadow/shadow_4.20.3.orig.tar.xz.asc' shadow_4.20.3.orig.tar.xz.asc 833 SHA512:727dba3b5c142b94f5d16c90b6bbf141d193bf9cfe13753ff757015394e7413168be7475590c8966c24e23703782ec153d2d2b473e86e1f319c7c166d8b68b10
'http://archive.ubuntu.com/ubuntu/pool/main/s/shadow/shadow_4.20.3-1ubuntu1.debian.tar.xz' shadow_4.20.3-1ubuntu1.debian.tar.xz 187124 SHA512:6a8ae93ffd4d1ee80c20313456f9a3a696629fb9d6c11e34fa58d698dc10e82ba1cf7f29c848b4cbce60d72891a2383196e40d3ab1e625617242a24d4207098d
'http://archive.ubuntu.com/ubuntu/pool/main/s/shadow/shadow_4.20.3-1ubuntu1.dsc' shadow_4.20.3-1ubuntu1.dsc 3004 SHA512:3bc1091cf69b11213ad5e1de4b14a460ae4747e1dd2075eaca212b0967ea85785b476205495d6e8969b0ba9e7873126a018640d629b32f9b8af7d417c0cc0adf
```

### `dpkg` source package: `systemd=262.1-1ubuntu1`

Binary Packages:

- `libsystemd0:amd64=262.1-1ubuntu1`
- `libudev1:amd64=262.1-1ubuntu1`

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
$ apt-get source -qq --print-uris systemd=262.1-1ubuntu1
'http://archive.ubuntu.com/ubuntu/pool/main/s/systemd/systemd_262.1.orig.tar.gz' systemd_262.1.orig.tar.gz 19088198 SHA512:a4d696dc03d096b815b6780f910fab4e79e01b8414b26529a8585b437b27a50b10c1082e534f1cdcb8bbec330a2af0f98fdcacf189e75f64a157c8bbc4774976
'http://archive.ubuntu.com/ubuntu/pool/main/s/systemd/systemd_262.1-1ubuntu1.debian.tar.xz' systemd_262.1-1ubuntu1.debian.tar.xz 243640 SHA512:9f82dc4d4480adf13bc55e15ce6ab51b2365b7dfd26f1c6ec97a7885c8c9953272c8aa1302e7c22f4d8d855816bcdbaf4763c5ba4be89fbac801971babe4ec71
'http://archive.ubuntu.com/ubuntu/pool/main/s/systemd/systemd_262.1-1ubuntu1.dsc' systemd_262.1-1ubuntu1.dsc 9466 SHA512:662a6c7c9e50d62b8af4a0f438e6a6007ea9d969c1d218130c1ce549e7ec07a29a77837c8f7fb5c2143ab211cc159b8eee71f7562023a359e2ed32e4637c080e
```

### `dpkg` source package: `sysvinit=3.18-1ubuntu1`

Binary Packages:

- `sysvinit-utils=3.18-1ubuntu1`

Licenses: (parsed from: `/usr/share/doc/sysvinit-utils/copyright`)

- `GPL-2`
- `GPL-2.0`
- `GPL-2.0+`
- `LGPL-2.1`
- `LGPL-2.1+`

Source:

```console
$ apt-get source -qq --print-uris sysvinit=3.18-1ubuntu1
'http://archive.ubuntu.com/ubuntu/pool/main/s/sysvinit/sysvinit_3.18.orig.tar.gz' sysvinit_3.18.orig.tar.gz 512421 SHA512:3e8fa2a178341b019e956ec4d3e6fda53984675ef65db96ea166481fbe663cff49a47e0318849d57e38a30161f16480ae26c4f8b96e6c7076ade4413c3cba39a
'http://archive.ubuntu.com/ubuntu/pool/main/s/sysvinit/sysvinit_3.18-1ubuntu1.debian.tar.xz' sysvinit_3.18-1ubuntu1.debian.tar.xz 124500 SHA512:73502ac39c6c58877a427a9ae4b0d61612831d7d8d1f3ba73c2edb6a458fd5e3639889413e45130359d046516c4f62ecf739dba0ebe15022d85c0e84e48be870
'http://archive.ubuntu.com/ubuntu/pool/main/s/sysvinit/sysvinit_3.18-1ubuntu1.dsc' sysvinit_3.18-1ubuntu1.dsc 2486 SHA512:f4d0dc926af4152e179618cecc1bb647bad4ddcef69a7f5bfb0c80c156ac6506ce5c22e9abc187ed5f82b5f7d83d071cff1a79c7b0fa4850ad41b2a308d4b4c5
```

### `dpkg` source package: `tar=1.35+dfsg-7ubuntu1`

Binary Packages:

- `tar=1.35+dfsg-7ubuntu1`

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
$ apt-get source -qq --print-uris tar=1.35+dfsg-7ubuntu1
'http://archive.ubuntu.com/ubuntu/pool/main/t/tar/tar_1.35%2bdfsg.orig.tar.xz' tar_1.35+dfsg.orig.tar.xz 2111608 SHA512:3aea32b5c8de229131308420d8a7aa57f7fd1b376980456dd1aa66f97509572750c3833ab9cc2edc6fdea51f802033598c83a0d6e7f18680b1638996f0acaae7
'http://archive.ubuntu.com/ubuntu/pool/main/t/tar/tar_1.35%2bdfsg-7ubuntu1.debian.tar.xz' tar_1.35+dfsg-7ubuntu1.debian.tar.xz 54240 SHA512:5c85b8052ce36919af476ec2e85d41cfd961bacc20fa06bb32d1f61e1fc085a81cb9e98c22ec0b895e1e56307d1733e0f2fde7145242132cbd8da1993e19f8d9
'http://archive.ubuntu.com/ubuntu/pool/main/t/tar/tar_1.35%2bdfsg-7ubuntu1.dsc' tar_1.35+dfsg-7ubuntu1.dsc 2116 SHA512:82ecd922781d1e5d838269552736e2cb1aae3e1dbf6abdbc43f781251116ad4104ac45ae9f7781d185a059d455f61500c24221e77fcf9e7cb93d5f2f1786a108
```

### `dpkg` source package: `ubuntu-keyring=2026.08.18`

Binary Packages:

- `ubuntu-keyring=2026.08.18`

Licenses: (parsed from: `/usr/share/doc/ubuntu-keyring/copyright`)

- `GPL`

Source:

```console
$ apt-get source -qq --print-uris ubuntu-keyring=2026.08.18
'http://archive.ubuntu.com/ubuntu/pool/main/u/ubuntu-keyring/ubuntu-keyring_2026.08.18.tar.xz' ubuntu-keyring_2026.08.18.tar.xz 22700 SHA512:46c0050ff9bcea1fc11c538242b1c6ea197d1bb68ad9a6a084d1fb69ef73bea6059a34a4ce1ea66ee11340dad03514e31a77375c3a7bb1d09b8df4036c3690f9
'http://archive.ubuntu.com/ubuntu/pool/main/u/ubuntu-keyring/ubuntu-keyring_2026.08.18.dsc' ubuntu-keyring_2026.08.18.dsc 1719 SHA512:f3f30f59f89d9a543b8eee2352531dfbf186a907f0f2e2603ae586fe4b9ae69e4575bbddd19f631d811fd8278a4e565e83b38512ce773d82e1de9317a0428935
```

### `dpkg` source package: `util-linux=2.42.2-1ubuntu2`

Binary Packages:

- `bsdutils=1:2.42.2-1ubuntu2`
- `libblkid1:amd64=2.42.2-1ubuntu2`
- `libmount1:amd64=2.42.2-1ubuntu2`
- `libsmartcols1:amd64=2.42.2-1ubuntu2`
- `libuuid1:amd64=2.42.2-1ubuntu2`
- `login=1:4.16.0-2+really2.42.2-1ubuntu2`
- `mount=2.42.2-1ubuntu2`
- `util-linux=2.42.2-1ubuntu2`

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
$ apt-get source -qq --print-uris util-linux=2.42.2-1ubuntu2
'http://archive.ubuntu.com/ubuntu/pool/main/u/util-linux/util-linux_2.42.2.orig.tar.xz' util-linux_2.42.2.orig.tar.xz 10658220 SHA512:7415add0be2930654e322830808dde03ff6d511bd357f0679e6b6287a13ca79fe58ce4ac05edef86b76fb381b3a36ca2da9d3c31b5dc0a1d889c203156a57277
'http://archive.ubuntu.com/ubuntu/pool/main/u/util-linux/util-linux_2.42.2-1ubuntu2.debian.tar.xz' util-linux_2.42.2-1ubuntu2.debian.tar.xz 110976 SHA512:cac51232eecf2ad3d30bf6b64e0ac4b592c4dff5b4baf053c6d5e4828cc5cc3a2b5516962be723e256e66f6f687afa2e38b1c1785151231245c6db7c6abb90a4
'http://archive.ubuntu.com/ubuntu/pool/main/u/util-linux/util-linux_2.42.2-1ubuntu2.dsc' util-linux_2.42.2-1ubuntu2.dsc 5431 SHA512:0f2c7a77344a6da25873eb48d82851f58314056b2bd4894342782531b37984d010f57e0e08b7f74b05ab3db2fc6443c79a07db63dbc1e13b319f155b2de28502
```

### `dpkg` source package: `xxhash=0.8.3-2build1`

Binary Packages:

- `libxxhash0:amd64=0.8.3-2build1`

Licenses: (parsed from: `/usr/share/doc/libxxhash0/copyright`)

- `BSD-2-clause`
- `GPL-2`
- `GPL-2+`

Source:

```console
$ apt-get source -qq --print-uris xxhash=0.8.3-2build1
'http://archive.ubuntu.com/ubuntu/pool/main/x/xxhash/xxhash_0.8.3.orig.tar.gz' xxhash_0.8.3.orig.tar.gz 1147630 SHA512:8b5c8b9aad4e869f28310b12cc314037feda81d92f26c23eaecdb35dc65042ca2e65f2e9606033e62a31bcc737a9a950500ffcbdb8677d6ab20e820ea14f2b79
'http://archive.ubuntu.com/ubuntu/pool/main/x/xxhash/xxhash_0.8.3-2build1.debian.tar.xz' xxhash_0.8.3-2build1.debian.tar.xz 5224 SHA512:ac6d91fa86c5273eaf27200b3f57ee716e8d54d346bfd950f3d2bc76a716e5765ebf1d0d1380b2bddacafa445ca7209a8ee78e2e1351b201bbe6d5c934b98390
'http://archive.ubuntu.com/ubuntu/pool/main/x/xxhash/xxhash_0.8.3-2build1.dsc' xxhash_0.8.3-2build1.dsc 1968 SHA512:c0724343c725447e14dcb6478eeb56db152fa4bb8e86cdd4f2764eaee7acb9682b165c74ce8f177047305ef33249d110436865840118e703f740c58eec0115d6
```

### `dpkg` source package: `xz-utils=5.8.3-1ubuntu1`

Binary Packages:

- `liblzma5:amd64=5.8.3-1ubuntu1`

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
$ apt-get source -qq --print-uris xz-utils=5.8.3-1ubuntu1
'http://archive.ubuntu.com/ubuntu/pool/main/x/xz-utils/xz-utils_5.8.3.orig.tar.xz' xz-utils_5.8.3.orig.tar.xz 1548064 SHA512:c288f436b211031ca122e9169d85403d4ab8b0500a6542b2d9ba101587e04a4358ab5509f5d15cc7899f1ab3e0118567866ca0508f880007b4af802dedd7068d
'http://archive.ubuntu.com/ubuntu/pool/main/x/xz-utils/xz-utils_5.8.3-1ubuntu1.debian.tar.xz' xz-utils_5.8.3-1ubuntu1.debian.tar.xz 29728 SHA512:85e82cc6d9dd50dde06e88370669c5a11496eb42c8b6269183975526192874913e62aed96661b21fb621b853e27900d69ad4c39aa45f72a62207be77acd56b7b
'http://archive.ubuntu.com/ubuntu/pool/main/x/xz-utils/xz-utils_5.8.3-1ubuntu1.dsc' xz-utils_5.8.3-1ubuntu1.dsc 2646 SHA512:f1caf734189b91321cba966380396a3be8fd628dddddecd01adda44ff6b24868c666155ffd6f62ec91733db041508b4200f2b11ba6f6c4575fb0675ff93a876a
```

### `dpkg` source package: `zlib=1:1.3.dfsg+really1.3.2-3ubuntu1`

Binary Packages:

- `zlib1g:amd64=1:1.3.dfsg+really1.3.2-3ubuntu1`

Licenses: (parsed from: `/usr/share/doc/zlib1g/copyright`)

- `Zlib`

Source:

```console
$ apt-get source -qq --print-uris zlib=1:1.3.dfsg+really1.3.2-3ubuntu1
'http://archive.ubuntu.com/ubuntu/pool/main/z/zlib/zlib_1.3.dfsg%2breally1.3.2.orig.tar.gz' zlib_1.3.dfsg+really1.3.2.orig.tar.gz 1295859 SHA512:6e537c18904e5f7e7495666202c0d731b9374e6b6969fd2d5283801e9d90a177caf6bd28aa6d10162fa0bec0ed1bb05d87f8486326706bb62fec3d191151613e
'http://archive.ubuntu.com/ubuntu/pool/main/z/zlib/zlib_1.3.dfsg%2breally1.3.2-3ubuntu1.debian.tar.xz' zlib_1.3.dfsg+really1.3.2-3ubuntu1.debian.tar.xz 22392 SHA512:75195fb471f6c2e82f1ce93e51855b18689a67b28beeea797da59c5ecbbcec205b5f4c327a4b20e20a69e605e15e16c8baa57e231801907a72033c1fa7e1a1fe
'http://archive.ubuntu.com/ubuntu/pool/main/z/zlib/zlib_1.3.dfsg%2breally1.3.2-3ubuntu1.dsc' zlib_1.3.dfsg+really1.3.2-3ubuntu1.dsc 3375 SHA512:c1145b6e96baf43deb2a56c0e05c4e889ec794f6810ff3269da1cf9ab705ac000d2c0016ab3611a45378a756379f7796ec47b3a0d9941bb6934365f29f06ec70
```
