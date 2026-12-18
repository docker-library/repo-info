# `buildpack-deps:tenacious`

## Docker Metadata

- Image ID: `sha256:5d131c231d2a7f2780595a7b3f05e22de4ca81c8b28291680fd6175560943971`
- Created: `2026-12-16T04:34:17.038956895Z`
- Virtual Size: ~ 847.32 Mb  
  (total size of all layers on-disk)
- Arch: `linux`/`amd64`
- Command: `["/bin/bash"]`
- Environment:
  - `PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin`
- Labels:
  - `org.opencontainers.image.created=2026-12-15T08:05:56.621457+00:00`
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

### `dpkg` source package: `aom=3.14.1-1`

Binary Packages:

- `libaom3:amd64=3.14.1-1`

Licenses: (parsed from: `/usr/share/doc/libaom3/copyright`)

- `BSD-2-Clause`
- `BSD-2-clause`
- `BSD-3-Clause`
- `BSD-3-clause`
- `Expat`
- `ISC`
- `public-domain-md5`

Source:

```console
$ apt-get source -qq --print-uris aom=3.14.1-1
'http://archive.ubuntu.com/ubuntu/pool/main/a/aom/aom_3.14.1-1.dsc' aom_3.14.1-1.dsc 2552 SHA512:e5ebb58470c5422d0bb9c1fedd3bdc61a1b4bef2101ba4a1ff93f801528020c121abad6a3aab194a1a160a9f985e0a047920684f4c8034b608163a70c65ce71d
'http://archive.ubuntu.com/ubuntu/pool/main/a/aom/aom_3.14.1.orig.tar.xz' aom_3.14.1.orig.tar.xz 4468480 SHA512:b64fcc59161f382d4c668bfd486fd33df2b7f3d8055625901b2202f115486f7cb78e95d4d2c085a0a6d82fabce68883cf171755bbede6af901a72ff3e195f8e2
'http://archive.ubuntu.com/ubuntu/pool/main/a/aom/aom_3.14.1-1.debian.tar.xz' aom_3.14.1-1.debian.tar.xz 20980 SHA512:c074f2249c43dce873deba4fc4f9dc56e4299cdda885e64c278bf181730c5dc9d8c297b65d7d085278f15ea1780b4fd84a8bd2c80e9ef47cd6dc5c8317d10939
```

### `dpkg` source package: `apr-util=1.6.4-2ubuntu1`

Binary Packages:

- `libaprutil1t64:amd64=1.6.4-2ubuntu1`

Licenses: (parsed from: `/usr/share/doc/libaprutil1t64/copyright`)

- `Apache-2.0`

Source:

```console
$ apt-get source -qq --print-uris apr-util=1.6.4-2ubuntu1
'http://archive.ubuntu.com/ubuntu/pool/main/a/apr-util/apr-util_1.6.4.orig.tar.bz2' apr-util_1.6.4.orig.tar.bz2 441511 SHA512:e3adaaa13c48a7394ed56f29b5543f247241487bb47fe4863bd097ba51a10bce650878b3554ceff7cd0af6ad1b09484b5c12c99bec1bb7679398a23179dd11ff
'http://archive.ubuntu.com/ubuntu/pool/main/a/apr-util/apr-util_1.6.4.orig.tar.bz2.asc' apr-util_1.6.4.orig.tar.bz2.asc 898 SHA512:3317c2e9279652cadce5e90b1fd1683115a45b93a057f434d37e7a2003ccaf561a97a030e962c4a6e2c183ee77106fb608477fe73ebadb274fc9d01c186a8786
'http://archive.ubuntu.com/ubuntu/pool/main/a/apr-util/apr-util_1.6.4-2ubuntu1.debian.tar.xz' apr-util_1.6.4-2ubuntu1.debian.tar.xz 41524 SHA512:d77578673c6e2e51392eeb059f4311911e97a51075b53c96e9d2437092302b47b22f4f171858a3a06181a96d8ce268b322cd4f5d52af5b72441c0c78c27f1cae
'http://archive.ubuntu.com/ubuntu/pool/main/a/apr-util/apr-util_1.6.4-2ubuntu1.dsc' apr-util_1.6.4-2ubuntu1.dsc 2900 SHA512:5fccb508c99d19d06a587397c8a6f05cee97e39b4468bdc1555a55144299bb9d98b74303b18bca4a2b1e7adc037b335420739ebf883e37af3113373dfb9dafb9
```

### `dpkg` source package: `apr=1.7.6-3`

Binary Packages:

- `libapr1t64:amd64=1.7.6-3`

Licenses: (parsed from: `/usr/share/doc/libapr1t64/copyright`)

- `Apache-2.0`

Source:

```console
$ apt-get source -qq --print-uris apr=1.7.6-3
'http://archive.ubuntu.com/ubuntu/pool/main/a/apr/apr_1.7.6-3.dsc' apr_1.7.6-3.dsc 2402 SHA512:4f8e25a2f05c2c0530e832f12b339ec0e44131f04e0d95008f345eba2bac88201e179a85fde6c2f1f86988fd16b2ded3d92bef4a471ef702ebabe8fa66b28cee
'http://archive.ubuntu.com/ubuntu/pool/main/a/apr/apr_1.7.6.orig.tar.bz2' apr_1.7.6.orig.tar.bz2 899670 SHA512:629b60680d1244641828019db903a1b199e8a19c8f27a5132b93faacb381ce561f88463345ab019258f1f1e8cfdf8aa986ac815153a8e7e04a22b3932f9fedd2
'http://archive.ubuntu.com/ubuntu/pool/main/a/apr/apr_1.7.6.orig.tar.bz2.asc' apr_1.7.6.orig.tar.bz2.asc 898 SHA512:e20000b14e94f164a37c90c122f6e7469f2b26f62792ced4573a0aebc80d0a53d864f14ecf62c6f30531e5ab42b987ce7faffec1d9207acddfaa21378550e282
'http://archive.ubuntu.com/ubuntu/pool/main/a/apr/apr_1.7.6-3.debian.tar.xz' apr_1.7.6-3.debian.tar.xz 42384 SHA512:64ea438a1601a4e0c91c9da54f91e4bf4237d5b7b426c2bddf9a925f8590fe431c3b63c8f7fe4c7724d2c4b65bd54c50c35670467fe5985d8ef971e1b25853d5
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

### `dpkg` source package: `architecture-properties=0.2.6build1`

Binary Packages:

- `native-architecture=0.2.6build1`

Licenses: (parsed from: `/usr/share/doc/native-architecture/copyright`)

- `GPL-2`
- `GPL-2+`

Source:

```console
$ apt-get source -qq --print-uris architecture-properties=0.2.6build1
'http://archive.ubuntu.com/ubuntu/pool/main/a/architecture-properties/architecture-properties_0.2.6build1.tar.xz' architecture-properties_0.2.6build1.tar.xz 5480 SHA512:f62b93a3167457a8c34346a77b4bda40722134f6986a1b7b62e4876261127afc8d4f52f0b9442153ed985f2926eeb5ba2248aa2db9890e96c58e1652a3a6a84e
'http://archive.ubuntu.com/ubuntu/pool/main/a/architecture-properties/architecture-properties_0.2.6build1.dsc' architecture-properties_0.2.6build1.dsc 2021 SHA512:0432d55556993abf40b2e8101737b5c34ba505014509ea25eafd20e6959808562bc8cd4bc04d83e230c6905bbeb0c7f9446f2061f2d77518091ffa3b3a9f7099
```

### `dpkg` source package: `audit=1:4.2.1-1.1.2ubuntu1`

Binary Packages:

- `libaudit-common=1:4.2.1-1.1.2ubuntu1`
- `libaudit1:amd64=1:4.2.1-1.1.2ubuntu1`

Licenses: (parsed from: `/usr/share/doc/libaudit-common/copyright`, `/usr/share/doc/libaudit1/copyright`)

- `GPL-2`
- `LGPL-2.1`

**WARNING:** unable to find source (`apt-get source` failed or returned no results)!  
This is *usually* due to a new package version being released and the old version being removed.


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
'http://archive.ubuntu.com/ubuntu/pool/main/a/autoconf/autoconf_2.73-2.dsc' autoconf_2.73-2.dsc 2122 SHA512:e4a6ce4309b0a452020cc75e874cf546c32a1d7c59a59a5bdee2c75bd1aa9c9caebe1dd467516f8a9e00d349bd5ef075711cfa67933c25096a164eb6d51fe66a
'http://archive.ubuntu.com/ubuntu/pool/main/a/autoconf/autoconf_2.73.orig.tar.xz' autoconf_2.73.orig.tar.xz 1417428 SHA512:be051d542f9bd93752eccbdc9b1f3cf1fa4069a153ef34edd5303bfdf162e24d56e33e70df1b978cebb8d1139a82417bb8299cfe6c38cff8613040a829cc624f
'http://archive.ubuntu.com/ubuntu/pool/main/a/autoconf/autoconf_2.73-2.debian.tar.xz' autoconf_2.73-2.debian.tar.xz 21036 SHA512:f3d90c1d7cc9ba97099cfdf213e7f30c109d3df97bb46aff20f3b8d83c9fcbad80ce92e589009e8b146b747df2f89c2067ad7d97cb8d58621fd267525c698b01
```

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
'http://archive.ubuntu.com/ubuntu/pool/main/a/automake/automake_1.19-3.dsc' automake_1.19-3.dsc 2463 SHA512:e7689c05f70375a871ed15abd8f5209c1d13718581c266cede9b335c241d00bf15ed6676a24ee307da6bc124dab6c6a2c8ba0379bd1d055b902ee7f4151fd842
'http://archive.ubuntu.com/ubuntu/pool/main/a/automake/automake_1.19.orig.tar.xz' automake_1.19.orig.tar.xz 1682600 SHA512:98b0ceb15a1009d72502346cd1f0ca3fbc6c161471d82e184a2cce4907c76a7368146805d3a31fa8990b833b53f662e02b72d00bf8a5d02c767abc238cca5fc3
'http://archive.ubuntu.com/ubuntu/pool/main/a/automake/automake_1.19.orig.tar.xz.asc' automake_1.19.orig.tar.xz.asc 228 SHA512:5caeeb468a02811403c4ea0fc08aef3d7a73b2e526cdb7720413156bd534a9db74f79b22e655a21f879694628facdd6457a7c89d4bd006d413e589b1663b387a
'http://archive.ubuntu.com/ubuntu/pool/main/a/automake/automake_1.19-3.debian.tar.xz' automake_1.19-3.debian.tar.xz 28080 SHA512:04a5f8294cc72ec61595471250913ffed67bdda52b2387e719af52a5d230a62703ce4affe669079715fa0c28080ff21009840921f49108561cd87ff06824234f
```

### `dpkg` source package: `autotools-dev=20240727.1+nmu1`

Binary Packages:

- `autotools-dev=20240727.1+nmu1`

Licenses: (parsed from: `/usr/share/doc/autotools-dev/copyright`)

- `GPL-3`

Source:

```console
$ apt-get source -qq --print-uris autotools-dev=20240727.1+nmu1
'http://archive.ubuntu.com/ubuntu/pool/main/a/autotools-dev/autotools-dev_20240727.1%2bnmu1.dsc' autotools-dev_20240727.1+nmu1.dsc 1706 SHA512:8cbe45df0c08044eca2c0622de4f9e31b2724de43d7373ad84f30250e9bfcf379a7b96a55f53842bade7f1fa6fedbc1247e95e1ae31b7482341b32e3270d5fd0
'http://archive.ubuntu.com/ubuntu/pool/main/a/autotools-dev/autotools-dev_20240727.1%2bnmu1.tar.xz' autotools-dev_20240727.1+nmu1.tar.xz 99752 SHA512:3f2eb7e5dd95943aee02eb91d4e3323ce775aa4be05a4eabb33b09e5f92caefb46de46a788309565d3b817f75198270c3909df5226e07b9ce6ce03ca0412962e
```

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

### `dpkg` source package: `binutils=2.47.50.20261204-2ubuntu1`

Binary Packages:

- `binutils=2.47.50.20261204-2ubuntu1`
- `binutils-common:amd64=2.47.50.20261204-2ubuntu1`
- `binutils-x86-64-linux-gnu=2.47.50.20261204-2ubuntu1`
- `libbinutils:amd64=2.47.50.20261204-2ubuntu1`
- `libctf-nobfd0:amd64=2.47.50.20261204-2ubuntu1`
- `libctf0:amd64=2.47.50.20261204-2ubuntu1`
- `libgprofng0:amd64=2.47.50.20261204-2ubuntu1`
- `libsframe3:amd64=2.47.50.20261204-2ubuntu1`

Licenses: (parsed from: `/usr/share/doc/binutils/copyright`, `/usr/share/doc/binutils-common/copyright`, `/usr/share/doc/binutils-x86-64-linux-gnu/copyright`, `/usr/share/doc/libbinutils/copyright`, `/usr/share/doc/libctf-nobfd0/copyright`, `/usr/share/doc/libctf0/copyright`, `/usr/share/doc/libgprofng0/copyright`, `/usr/share/doc/libsframe3/copyright`)

- `GFDL`
- `GPL`
- `LGPL`

Source:

```console
$ apt-get source -qq --print-uris binutils=2.47.50.20261204-2ubuntu1
'http://archive.ubuntu.com/ubuntu/pool/main/b/binutils/binutils_2.47.50.20261204.orig.tar.xz' binutils_2.47.50.20261204.orig.tar.xz 27922160 SHA512:d62986d0f6b3c30e353f240f1e122ebd19f8d8c1f87a67678c3a8860bada4817ae9df14465dd703ac8dea51b9299e47af7ee81b8fbe7544d316b631ba9514a71
'http://archive.ubuntu.com/ubuntu/pool/main/b/binutils/binutils_2.47.50.20261204-2ubuntu1.debian.tar.xz' binutils_2.47.50.20261204-2ubuntu1.debian.tar.xz 136600 SHA512:9b01f43d3b37e0327e110657e7fcbec75ba814182a310656b1a3f243eaa41e9043c07c1af0c91d80307f8364e35f7f690fb06c2c659cc84bcce591b181283e5c
'http://archive.ubuntu.com/ubuntu/pool/main/b/binutils/binutils_2.47.50.20261204-2ubuntu1.dsc' binutils_2.47.50.20261204-2ubuntu1.dsc 9117 SHA512:d88d507e449a41a91eadb83d29ce342f76c9de4ecbdc289c79ef059003e52609a4f4b4c638287e4db3134f06b1916b26f4fa733f8afdde79232e0f112fe33b2c
```

### `dpkg` source package: `brotli=1.2.1-1`

Binary Packages:

- `libbrotli-dev:amd64=1.2.1-1`
- `libbrotli1:amd64=1.2.1-1`

Licenses: (parsed from: `/usr/share/doc/libbrotli-dev/copyright`, `/usr/share/doc/libbrotli1/copyright`)

- `MIT`

Source:

```console
$ apt-get source -qq --print-uris brotli=1.2.1-1
'http://archive.ubuntu.com/ubuntu/pool/main/b/brotli/brotli_1.2.1-1.dsc' brotli_1.2.1-1.dsc 2263 SHA512:21158c502f4738c6a79660f7e8dfc9fbd94da65d18bbc69f2659914e782ae7c6f445f07939f0cfb34728bc4da99f1376e787695bb31856735776a7c9df03f0b4
'http://archive.ubuntu.com/ubuntu/pool/main/b/brotli/brotli_1.2.1.orig.tar.gz' brotli_1.2.1.orig.tar.gz 646632 SHA512:75402561dc1f383edf75c406477d07f55baf27d033a6c93db1ba5686fb4965e233d29e81016d07b107f685b942fbacde26405219b8a4fa26a2136934ade7f22a
'http://archive.ubuntu.com/ubuntu/pool/main/b/brotli/brotli_1.2.1-1.debian.tar.xz' brotli_1.2.1-1.debian.tar.xz 6528 SHA512:66922df6c522a8df83683693fd7ec39148889cbc07b1ff2cd5d7e7178eb956ad27f738f8bd72a29a7613c56a8edc375da654e25376e1bbc312ecfa06ac824874
```

### `dpkg` source package: `bzip2=1.0.8-6build2`

Binary Packages:

- `bzip2=1.0.8-6build2`
- `libbz2-1.0:amd64=1.0.8-6build2`
- `libbz2-dev:amd64=1.0.8-6build2`

Licenses: (parsed from: `/usr/share/doc/bzip2/copyright`, `/usr/share/doc/libbz2-1.0/copyright`, `/usr/share/doc/libbz2-dev/copyright`)

- `BSD-variant`
- `GPL-2`

**WARNING:** unable to find source (`apt-get source` failed or returned no results)!  
This is *usually* due to a new package version being released and the old version being removed.


### `dpkg` source package: `ca-certificates=20261130ubuntu1`

Binary Packages:

- `ca-certificates=20261130ubuntu1`

Licenses: (parsed from: `/usr/share/doc/ca-certificates/copyright`)

- `GPL-2`
- `GPL-2+`
- `MPL-2.0`

Source:

```console
$ apt-get source -qq --print-uris ca-certificates=20261130ubuntu1
'http://archive.ubuntu.com/ubuntu/pool/main/c/ca-certificates/ca-certificates_20261130ubuntu1.tar.xz' ca-certificates_20261130ubuntu1.tar.xz 266800 SHA512:5dd5e039985068b246b6dced4194a674abf56b400a7e6924a7837db7fc479b5b66842ddeffd76dd006a598d3a8f5381501447e07c04966fb9e9324247be21c11
'http://archive.ubuntu.com/ubuntu/pool/main/c/ca-certificates/ca-certificates_20261130ubuntu1.dsc' ca-certificates_20261130ubuntu1.dsc 1844 SHA512:6371deeec204d2bdab5fe2ee6268c083f33e3d54398aa650db27b59a8a44ae35ef5bad5775aeaa13b8e7ac996b1490c619c26a259822d11e021dc0606fa0e528
```

### `dpkg` source package: `cairo=1.18.6-1`

Binary Packages:

- `libcairo2:amd64=1.18.6-1`

Licenses: (parsed from: `/usr/share/doc/libcairo2/copyright`)

- `LGPL-2.1`

Source:

```console
$ apt-get source -qq --print-uris cairo=1.18.6-1
'http://archive.ubuntu.com/ubuntu/pool/main/c/cairo/cairo_1.18.6-1.dsc' cairo_1.18.6-1.dsc 2799 SHA512:247110ef794a03b5548476643f16980bda710129ed1fc006dc32a7a189ed689902523a1ec0d167881482566ac1edac4b577a325b418c237cc7ccbb05765a7330
'http://archive.ubuntu.com/ubuntu/pool/main/c/cairo/cairo_1.18.6.orig.tar.xz' cairo_1.18.6.orig.tar.xz 32725456 SHA512:a38bc075ef562a8cc027a3389490f970ed0af3d1c914cfafc91203f7fc8c9d2f6b44b0976d861655f346a2dc51d95a2abceb88e02d0e4999ecb19febf87c4ea6
'http://archive.ubuntu.com/ubuntu/pool/main/c/cairo/cairo_1.18.6-1.debian.tar.xz' cairo_1.18.6-1.debian.tar.xz 34808 SHA512:3bf84aedecf4d975438199d4d1faeb4eac22a4651c88773ae17226bc1d02e11839cdddab3fd99d160454512eede65620a6a05ec909d10ce64609adec8de0166a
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

### `dpkg` source package: `curl=8.23.0-1ubuntu2`

Binary Packages:

- `curl=8.23.0-1ubuntu2`
- `libcurl3t64-gnutls:amd64=8.23.0-1ubuntu2`
- `libcurl4-gnutls:amd64=8.23.0-1ubuntu2`
- `libcurl4-openssl-dev:amd64=8.23.0-1ubuntu2`
- `libcurl4t64:amd64=8.23.0-1ubuntu2`

Licenses: (parsed from: `/usr/share/doc/curl/copyright`, `/usr/share/doc/libcurl3t64-gnutls/copyright`, `/usr/share/doc/libcurl4-gnutls/copyright`, `/usr/share/doc/libcurl4-openssl-dev/copyright`, `/usr/share/doc/libcurl4t64/copyright`)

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
$ apt-get source -qq --print-uris curl=8.23.0-1ubuntu2
'http://archive.ubuntu.com/ubuntu/pool/main/c/curl/curl_8.23.0.orig.tar.gz' curl_8.23.0.orig.tar.gz 4465093 SHA512:e05a7728b24b6d3dffab3e8dd50031e36412132945c5997413f7dae2b2fa3854f07c0f2f28d8251536776f8f2df42ed221d32cce07bb72d28f24fafb8110166b
'http://archive.ubuntu.com/ubuntu/pool/main/c/curl/curl_8.23.0.orig.tar.gz.asc' curl_8.23.0.orig.tar.gz.asc 488 SHA512:eeb7dd380352d892fffd019efc289cba31b6fd047584fa86a5d979d401d6adae20dabb7d800063424564f1178639f65bd77263d921b115fd1c63eb4e980e777a
'http://archive.ubuntu.com/ubuntu/pool/main/c/curl/curl_8.23.0-1ubuntu2.debian.tar.xz' curl_8.23.0-1ubuntu2.debian.tar.xz 74980 SHA512:1a7af3564d0eefb630abda42f7e136152730ae08ece66f511c671eede6a5fec779a14196205c8fc83ecae4b932a2488358cf6e412c0bc196d62e90630ac6e20a
'http://archive.ubuntu.com/ubuntu/pool/main/c/curl/curl_8.23.0-1ubuntu2.dsc' curl_8.23.0-1ubuntu2.dsc 3567 SHA512:c99c32c475f721211586b8b1867beda0f567ba134b0088bf314dcd73a1e3de39394d9c378f68df7b431bcb23bba7d19de6558d383e65ca91578b8738aba91b51
```

### `dpkg` source package: `cyrus-sasl2=2.1.28+dfsg1-11ubuntu2`

Binary Packages:

- `libsasl2-2:amd64=2.1.28+dfsg1-11ubuntu2`
- `libsasl2-modules-db:amd64=2.1.28+dfsg1-11ubuntu2`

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
$ apt-get source -qq --print-uris cyrus-sasl2=2.1.28+dfsg1-11ubuntu2
'http://archive.ubuntu.com/ubuntu/pool/main/c/cyrus-sasl2/cyrus-sasl2_2.1.28%2bdfsg1.orig.tar.xz' cyrus-sasl2_2.1.28+dfsg1.orig.tar.xz 794540 SHA512:e94075d09b38a50138b782323de286deb7b15008064f07df4fa682e94367e829d9bfafef48d5478f730fef8fde536bcc6d54cab0452b76473a3c620b3dc18fa2
'http://archive.ubuntu.com/ubuntu/pool/main/c/cyrus-sasl2/cyrus-sasl2_2.1.28%2bdfsg1-11ubuntu2.debian.tar.xz' cyrus-sasl2_2.1.28+dfsg1-11ubuntu2.debian.tar.xz 103980 SHA512:f8edbf1411fe955e01c4872714ff633c9e48f39e398276cbf7e5405f94fcb45ea7d4b8a732350e88558a40e8ef951e4ef3e49957dcbe6ec3c25924ec8cf4cf17
'http://archive.ubuntu.com/ubuntu/pool/main/c/cyrus-sasl2/cyrus-sasl2_2.1.28%2bdfsg1-11ubuntu2.dsc' cyrus-sasl2_2.1.28+dfsg1-11ubuntu2.dsc 3584 SHA512:e42423f6dd837bd94f1c0eebfcb94aff7d5dae2eaf46e6efbbe47afedd7efb004257fc39e7a4849642daacd03eb833b6e72d6205d701e6857e6db3eff55403ee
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

### `dpkg` source package: `db-defaults=1:5.3.21ubuntu4`

Binary Packages:

- `libdb-dev:amd64=1:5.3.21ubuntu4`

Licenses: (parsed from: `/usr/share/doc/libdb-dev/copyright`)

- `GPL-3`
- `GPL-3+`

Source:

```console
$ apt-get source -qq --print-uris db-defaults=1:5.3.21ubuntu4
'http://archive.ubuntu.com/ubuntu/pool/main/d/db-defaults/db-defaults_5.3.21ubuntu4.tar.xz' db-defaults_5.3.21ubuntu4.tar.xz 2896 SHA512:6314f039a0cd290dc030fc62dbcda70154bf44e60b28e60a3843708aa6806037466c30da165b1c02ac3e371d0e8e1dc6470c1021457ab1e10ffd58014ebff800
'http://archive.ubuntu.com/ubuntu/pool/main/d/db-defaults/db-defaults_5.3.21ubuntu4.dsc' db-defaults_5.3.21ubuntu4.dsc 1619 SHA512:5bfc537d793b41008adef1d964f22d3517c66820d3b007984ad541e8a69235f3250c6f597922127b42ecef450579314f6c8055dbd04ccb509aeb662eb2158a21
```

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
'http://archive.ubuntu.com/ubuntu/pool/main/d/djvulibre/djvulibre_3.5.30.1-3.dsc' djvulibre_3.5.30.1-3.dsc 1797 SHA512:49fbae5484f64e73d8941f922c3a75bc55b4dbb9f56d28f228224570a7bda2daf0c1c9464bb7046b28830409342613f8b84b6d512a6cb457b1eb1349f38147f4
'http://archive.ubuntu.com/ubuntu/pool/main/d/djvulibre/djvulibre_3.5.30.1.orig.tar.xz' djvulibre_3.5.30.1.orig.tar.xz 2959780 SHA512:4383b464135527a617cf13d5676ab1ade27e6e7b26a8b130e0abf50baf76b751a1c01f9d21a7e26718a15d89754a2c9ae939ae9e5d71c53c4b97e8a81965bf64
'http://archive.ubuntu.com/ubuntu/pool/main/d/djvulibre/djvulibre_3.5.30.1-3.debian.tar.xz' djvulibre_3.5.30.1-3.debian.tar.xz 21536 SHA512:bdb50ee616eb22c0e1f1638dd1087469ca7b522af1c0bad8446058a41d92ac632362c97d6a32a5e37e57e54d849786a8479b8d12b701351c617754b2409a48fe
```

### `dpkg` source package: `dpkg=1.23.12ubuntu1`

Binary Packages:

- `dpkg=1.23.12ubuntu1`
- `dpkg-dev=1.23.12ubuntu1`
- `libdpkg-perl=1.23.12ubuntu1`

Licenses: (parsed from: `/usr/share/doc/dpkg/copyright`, `/usr/share/doc/dpkg-dev/copyright`, `/usr/share/doc/libdpkg-perl/copyright`)

- `GPL-2`
- `GPL-2+`
- `public-domain-s-s-d`

Source:

```console
$ apt-get source -qq --print-uris dpkg=1.23.12ubuntu1
'http://archive.ubuntu.com/ubuntu/pool/main/d/dpkg/dpkg_1.23.12ubuntu1.tar.xz' dpkg_1.23.12ubuntu1.tar.xz 5821128 SHA512:a6051079e3c57bc2394a5ee8b94ede2afb2f33fadd95d81318a17e273c75f5e489f736e72c7800c7eb50345523eb283cb669b500beee63f6e1eab69b54629bf1
'http://archive.ubuntu.com/ubuntu/pool/main/d/dpkg/dpkg_1.23.12ubuntu1.dsc' dpkg_1.23.12ubuntu1.dsc 3539 SHA512:dbc1c382cf7bb2f834ffc26ed5901377ad191d866c100b5f8e148a4fad3e8f14c19dae45b246c09268805b53f7de32cea53d891c032cf63e5cd89fb1002c7343
```

### `dpkg` source package: `e2fsprogs=1.47.4-1`

Binary Packages:

- `comerr-dev:amd64=2.1-1.47.4-1`
- `e2fsprogs=1.47.4-1`
- `libcom-err2:amd64=1.47.4-1`
- `libext2fs2t64:amd64=1.47.4-1`
- `libss2:amd64=1.47.4-1`
- `logsave=1.47.4-1`

Licenses: (parsed from: `/usr/share/doc/comerr-dev/copyright`, `/usr/share/doc/e2fsprogs/copyright`, `/usr/share/doc/libcom-err2/copyright`, `/usr/share/doc/libext2fs2t64/copyright`, `/usr/share/doc/libss2/copyright`, `/usr/share/doc/logsave/copyright`)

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

### `dpkg` source package: `elfutils=0.196-1`

Binary Packages:

- `libelf1t64:amd64=0.196-1`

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
$ apt-get source -qq --print-uris elfutils=0.196-1
'http://archive.ubuntu.com/ubuntu/pool/main/e/elfutils/elfutils_0.196-1.dsc' elfutils_0.196-1.dsc 3416 SHA512:966c81eaa01816fbb4b3cf11a6adc52206b0f97205987c135b77d5afe36428602eee79748894a941a0ea2c08dfb5f14091248e757e19ccaf95554b669a0be9e5
'http://archive.ubuntu.com/ubuntu/pool/main/e/elfutils/elfutils_0.196.orig.tar.bz2' elfutils_0.196.orig.tar.bz2 12165820 SHA512:02a5c1aaeefb6264dd43c52e78612864a51275becf781c309beb398267e1e12f166fd7190a0d09f16e386a5fd14116dc49d1efe5a59191d22df0f46c19a081f7
'http://archive.ubuntu.com/ubuntu/pool/main/e/elfutils/elfutils_0.196-1.debian.tar.xz' elfutils_0.196-1.debian.tar.xz 44188 SHA512:0987fdec3cb65d17cac49bbc26b4f0ad34887e9855eadbe69669153b5de62b5bd793be3393a7169911fca9b2f9d5fbb2ea3287d326a5ec2046e31a56e15d38a5
```

### `dpkg` source package: `expat=2.11.0-2`

Binary Packages:

- `libexpat1:amd64=2.11.0-2`

Licenses: (parsed from: `/usr/share/doc/libexpat1/copyright`)

- `MIT`

Source:

```console
$ apt-get source -qq --print-uris expat=2.11.0-2
'http://archive.ubuntu.com/ubuntu/pool/main/e/expat/expat_2.11.0-2.dsc' expat_2.11.0-2.dsc 1977 SHA512:6b83fb295fec87d7dfa7a5aeaa60fef04a2d593a2eed39ccc1e5ee098f9def7aac4192a3aeed32f48cee07f1fd97a661d916b2792e76d6f692d4eaace674dfef
'http://archive.ubuntu.com/ubuntu/pool/main/e/expat/expat_2.11.0.orig.tar.gz' expat_2.11.0.orig.tar.gz 8519306 SHA512:9cd22f4d3ecca14a13159b8da264b75333bca318d984224618ea5d71f8ccdce3ad5d849ec09ea4ba419f4b5d41bc21fb8ebb286b6cdec4364cfc76e435506895
'http://archive.ubuntu.com/ubuntu/pool/main/e/expat/expat_2.11.0-2.debian.tar.xz' expat_2.11.0-2.debian.tar.xz 15176 SHA512:5dcf2e0f11123b486c9497e489d0a575b2df9b3fe33be17dd2c6533f068b363832ae004247da8206647c152c35ee7fe4c435a4a60558d49f9f8105f9c7ad3c4c
```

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
'http://archive.ubuntu.com/ubuntu/pool/main/f/fftw3/fftw3_3.3.11-1.dsc' fftw3_3.3.11-1.dsc 2409 SHA512:edaf1301347889d6ce6592aa5367f6b743a2fc89c666470a43fc6f8d2cd8bbaff8a023ebe443fe932062e1076777296f092da612cfab7ece19cffc35c4e5bd40
'http://archive.ubuntu.com/ubuntu/pool/main/f/fftw3/fftw3_3.3.11.orig.tar.gz' fftw3_3.3.11.orig.tar.gz 4310712 SHA512:ca1bf80490dc6955a0ab49b1af05d6658c2ecc0968b3bde5b4af22271e47d30cd38f6f8347e8e6124091b6a17717447942bee95f94ca29574ba71c4d167af351
'http://archive.ubuntu.com/ubuntu/pool/main/f/fftw3/fftw3_3.3.11-1.debian.tar.xz' fftw3_3.3.11-1.debian.tar.xz 14660 SHA512:c0a6246e5e99f77eae7f2ce6f02af9ab74f83eaed8c308e1243e33454b5fd1fd6773f15b851722f57c4548de5f3cc0c857c7d00c416b7cc9eb9efe833350fe81
```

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
'http://archive.ubuntu.com/ubuntu/pool/main/f/file/file_5.47-4.dsc' file_5.47-4.dsc 2268 SHA512:dd4636844ba1892fa1bea86392d8989eba8df834dd57b11d285ced16989a72daf9f9cde93f8557a28c247122454cc30a27ea460f1b4ed278cb7361ff86a5d986
'http://archive.ubuntu.com/ubuntu/pool/main/f/file/file_5.47.orig.tar.gz' file_5.47.orig.tar.gz 2676776 SHA512:a19c1f2b584bcfa70d4a02545667a90ff9e069523a5fc7b84d79b2b32cb7e59b73c555943784a13d56fa6d4618e18a254fd6102187def1a4a7d936b41ae7ce31
'http://archive.ubuntu.com/ubuntu/pool/main/f/file/file_5.47.orig.tar.gz.asc' file_5.47.orig.tar.gz.asc 169 SHA512:e5e704b0f8fbbe945f7c7be2f5cc493bf51407acd5c4c0b5a4ec9335f2bbcc2be7ef04f1f143b9ee109ad425ed77a71cf8a97c7394737983013715b4f654a835
'http://archive.ubuntu.com/ubuntu/pool/main/f/file/file_5.47-4.debian.tar.xz' file_5.47-4.debian.tar.xz 40072 SHA512:705946c0aca5dcc941f13d4cc4e0bd43deda71ceff648ac65ba28e404bfe55dd3846b7ac8d2c742608de24c51843eee6a4dffbe609538e9ad6947a40135764f5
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

### `dpkg` source package: `fontconfig=2.17.1-5ubuntu1`

Binary Packages:

- `fontconfig=2.17.1-5ubuntu1`
- `fontconfig-config=2.17.1-5ubuntu1`
- `libfontconfig1:amd64=2.17.1-5ubuntu1`

**WARNING:** unable to detect licenses! (package likely not compliant with DEP-5)  
If source is available (seen below), check the contents of `debian/copyright` within it.


Source:

```console
$ apt-get source -qq --print-uris fontconfig=2.17.1-5ubuntu1
'http://archive.ubuntu.com/ubuntu/pool/main/f/fontconfig/fontconfig_2.17.1.orig.tar.gz' fontconfig_2.17.1.orig.tar.gz 622045 SHA512:2a2df9b28cbb4952db7b2dab28ac969435afa7d162b6f888169a3908a41b4134bb9710fc08984fb8a30c39314fb813e1598f002e1efa207b5d5b19d37bed9d3c
'http://archive.ubuntu.com/ubuntu/pool/main/f/fontconfig/fontconfig_2.17.1-5ubuntu1.debian.tar.xz' fontconfig_2.17.1-5ubuntu1.debian.tar.xz 33512 SHA512:457004b577b1e1892341ab55fd0f32447f21dd87e58d10820ce3f82e10188e7a564d70def3619872bc91f88abc918b7175a9dc31a585542b16d92a6e2d0f56eb
'http://archive.ubuntu.com/ubuntu/pool/main/f/fontconfig/fontconfig_2.17.1-5ubuntu1.dsc' fontconfig_2.17.1-5ubuntu1.dsc 2787 SHA512:612090a100cc99d3d6f0d02c567faeab16e8c9aeab9e0c35828297a458ac27241e724f97763c5684b02aa018f97e4332534228e154aa609419f599e8e64ee288
```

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
'http://archive.ubuntu.com/ubuntu/pool/main/f/fonts-dejavu/fonts-dejavu_2.37-9.dsc' fonts-dejavu_2.37-9.dsc 2531 SHA512:b7610502725487338a3c8912b41e2f6094586fbee420b4c328fe0012ba5a5472b3bb3fd7a52c77180fd93ca5778dd14d8948e39b2b547b922ddd746756c89b25
'http://archive.ubuntu.com/ubuntu/pool/main/f/fonts-dejavu/fonts-dejavu_2.37.orig.tar.bz2' fonts-dejavu_2.37.orig.tar.bz2 12050109 SHA512:e61fc8c675ef76edb49dd9a8caee62087280929bb8144b52aca2f8def30025c56246589ad8a6a806b9574e6876eedd16d57c70a6ce9c86817a2dfe39d8a2bb2b
'http://archive.ubuntu.com/ubuntu/pool/main/f/fonts-dejavu/fonts-dejavu_2.37-9.debian.tar.xz' fonts-dejavu_2.37-9.debian.tar.xz 13340 SHA512:7eb8b369d821fa0bec91af6da298fe186a416b238dfcf007c1bb2074cc40c6d2e121c335b595fcb137ec011fad1c9d768aedff303beacd5685722ad19043f25a
```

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
'http://archive.ubuntu.com/ubuntu/pool/main/f/freetype/freetype_2.15.0%2bdfsg-1.dsc' freetype_2.15.0+dfsg-1.dsc 4011 SHA512:ed8f65297b087a50b6a957ea70c2b8a15783dcf62334f90000c62c2088a7f6ccba1850fa06e78f5af8ec05c611d279ffbe81fa6e2a9edb768240c1549ef1e8c7
'http://archive.ubuntu.com/ubuntu/pool/main/f/freetype/freetype_2.15.0%2bdfsg.orig-ft2demos.tar.xz' freetype_2.15.0+dfsg.orig-ft2demos.tar.xz 347800 SHA512:fefc7b05f3cee6bf02cbd7e2d20fdcaea04e1effde5803a0c5f34884b1f11b4e0664e0dcdc85cf09f8e4c4d721ce8d02ff445b76648dede1eb3cf18b55b39567
'http://archive.ubuntu.com/ubuntu/pool/main/f/freetype/freetype_2.15.0%2bdfsg.orig-ft2demos.tar.xz.asc' freetype_2.15.0+dfsg.orig-ft2demos.tar.xz.asc 833 SHA512:402273dc8cbe333ff7ebb3811856b6af07ec15b1cfe5f4de891964c6d2d57abe947a7b5b0da7d90148b6f667a2acc642a3da70576fa18e14c003bd3db9af81ae
'http://archive.ubuntu.com/ubuntu/pool/main/f/freetype/freetype_2.15.0%2bdfsg.orig-ft2docs.tar.xz' freetype_2.15.0+dfsg.orig-ft2docs.tar.xz 2173764 SHA512:117c880e9b6e142ce626e00619b3e2944fffb4c9c9e3e32b81d236486ae7fd33cc7f2141cd7c8ea5ac980ddffe568da595bc045a42709d38636f7ace0ad76414
'http://archive.ubuntu.com/ubuntu/pool/main/f/freetype/freetype_2.15.0%2bdfsg.orig-ft2docs.tar.xz.asc' freetype_2.15.0+dfsg.orig-ft2docs.tar.xz.asc 833 SHA512:6d96996c8999f42761745fdc3767047804a3147d5908da7dbdc36b6c1ba694338565f9dfb7425cabbb85d81f2fd57fcdfd8fd19eb1b74499b436582aa15ceee3
'http://archive.ubuntu.com/ubuntu/pool/main/f/freetype/freetype_2.15.0%2bdfsg.orig.tar.xz' freetype_2.15.0+dfsg.orig.tar.xz 2279104 SHA512:353d1d08c9c9cab485ffd8448f6feebc4a285ebb8b4fcbb7ba0f819462bab33ee12d738411759ecd38791fe25301fe60e7519e92a5a9567adc2386c0bef481a7
'http://archive.ubuntu.com/ubuntu/pool/main/f/freetype/freetype_2.15.0%2bdfsg-1.debian.tar.xz' freetype_2.15.0+dfsg-1.debian.tar.xz 44312 SHA512:ffe41aa3d4d2ff285c04b7eab3be9543577d4a89a1ede5038cf17886d3c58dd3d95ee267484817e844783bc0ab3a0e4d8024ea22fcced1417ee0899e4feb023e
```

### `dpkg` source package: `fribidi=1.0.16-5`

Binary Packages:

- `libfribidi0:amd64=1.0.16-5`

Licenses: (parsed from: `/usr/share/doc/libfribidi0/copyright`)

- `LGPL-2.1`
- `LGPL-2.1+`

Source:

```console
$ apt-get source -qq --print-uris fribidi=1.0.16-5
'http://archive.ubuntu.com/ubuntu/pool/main/f/fribidi/fribidi_1.0.16-5.dsc' fribidi_1.0.16-5.dsc 2014 SHA512:1a2442a7a3a9366e50de61af99e22a9e083537ac769e874d2feb41c955dd4b1a3203d2415353c0f2b55aa1d816f1fd58a18a9c1cc216a982617ece221a66a50b
'http://archive.ubuntu.com/ubuntu/pool/main/f/fribidi/fribidi_1.0.16.orig.tar.xz' fribidi_1.0.16.orig.tar.xz 1098260 SHA512:e3a56f36155f6813e3609473639fc533de742309f561c463012dc90b412a1ac7694b765d92669b2cbfaee973ca0e92fa5e926e68a1a078921f26ef17d82ab651
'http://archive.ubuntu.com/ubuntu/pool/main/f/fribidi/fribidi_1.0.16-5.debian.tar.xz' fribidi_1.0.16-5.debian.tar.xz 9052 SHA512:de65575306f5f72a052e1276a06ed1dda56b192b3a8e141abc8730e3bc59a140b68134f09911ea665d838bb04d7a58d4a492472ba7cf4c967df9aa9748a1e3c6
```

### `dpkg` source package: `gcc-16=16.2.0-8ubuntu1`

Binary Packages:

- `cpp-16=16.2.0-8ubuntu1`
- `cpp-16-x86-64-linux-gnu=16.2.0-8ubuntu1`
- `g++-16=16.2.0-8ubuntu1`
- `g++-16-x86-64-linux-gnu=16.2.0-8ubuntu1`
- `gcc-16=16.2.0-8ubuntu1`
- `gcc-16-base:amd64=16.2.0-8ubuntu1`
- `gcc-16-x86-64-linux-gnu=16.2.0-8ubuntu1`
- `libasan8:amd64=16.2.0-8ubuntu1`
- `libatomic1:amd64=16.2.0-8ubuntu1`
- `libcc1-0:amd64=16.2.0-8ubuntu1`
- `libgcc-16-dev:amd64=16.2.0-8ubuntu1`
- `libgcc-s1:amd64=16.2.0-8ubuntu1`
- `libgomp1:amd64=16.2.0-8ubuntu1`
- `libhwasan0:amd64=16.2.0-8ubuntu1`
- `libitm1:amd64=16.2.0-8ubuntu1`
- `liblsan0:amd64=16.2.0-8ubuntu1`
- `libquadmath0:amd64=16.2.0-8ubuntu1`
- `libstdc++-16-dev:amd64=16.2.0-8ubuntu1`
- `libstdc++6:amd64=16.2.0-8ubuntu1`
- `libtsan2:amd64=16.2.0-8ubuntu1`
- `libubsan1:amd64=16.2.0-8ubuntu1`

Licenses: (parsed from: `/usr/share/doc/cpp-16/copyright`, `/usr/share/doc/cpp-16-x86-64-linux-gnu/copyright`, `/usr/share/doc/g++-16/copyright`, `/usr/share/doc/g++-16-x86-64-linux-gnu/copyright`, `/usr/share/doc/gcc-16/copyright`, `/usr/share/doc/gcc-16-base/copyright`, `/usr/share/doc/gcc-16-x86-64-linux-gnu/copyright`, `/usr/share/doc/libasan8/copyright`, `/usr/share/doc/libatomic1/copyright`, `/usr/share/doc/libcc1-0/copyright`, `/usr/share/doc/libgcc-16-dev/copyright`, `/usr/share/doc/libgcc-s1/copyright`, `/usr/share/doc/libgomp1/copyright`, `/usr/share/doc/libhwasan0/copyright`, `/usr/share/doc/libitm1/copyright`, `/usr/share/doc/liblsan0/copyright`, `/usr/share/doc/libquadmath0/copyright`, `/usr/share/doc/libstdc++-16-dev/copyright`, `/usr/share/doc/libstdc++6/copyright`, `/usr/share/doc/libtsan2/copyright`, `/usr/share/doc/libubsan1/copyright`)

- `Apache-2.0`
- `Artistic`
- `GFDL-1.2`
- `GPL`
- `GPL-3`
- `LGPL`

Source:

```console
$ apt-get source -qq --print-uris gcc-16=16.2.0-8ubuntu1
'http://archive.ubuntu.com/ubuntu/pool/main/g/gcc-16/gcc-16_16.2.0.orig.tar.gz' gcc-16_16.2.0.orig.tar.gz 112184330 SHA512:6eb6fb95b7d08335b4036f20c8794b1c009d5f8e0f227c2f3503813b48e8512a13044c639d7c409072d8c49a294a0d21d420349ec69c168a85adcede9604c8e2
'http://archive.ubuntu.com/ubuntu/pool/main/g/gcc-16/gcc-16_16.2.0-8ubuntu1.debian.tar.xz' gcc-16_16.2.0-8ubuntu1.debian.tar.xz 3961280 SHA512:b8702be9709d953f1225bb56e101208c52b0f83cf4dd5df77d4310935f2758f94e014cb5ea31e341d9744fa8cf638c2828561efec394286fe2a842cebdd689e3
'http://archive.ubuntu.com/ubuntu/pool/main/g/gcc-16/gcc-16_16.2.0-8ubuntu1.dsc' gcc-16_16.2.0-8ubuntu1.dsc 52982 SHA512:b1256fba62c73d4b8b1a007e1f69392af0a32f1348906e6bbc615a68ec70db2c3edfbf778e4a8214af45f11ef5d9f6b1ef9788d4967eec8ffdfd53d0978a7332
```

### `dpkg` source package: `gcc-defaults=1.234ubuntu1`

Binary Packages:

- `cpp=4:16.2.0-1ubuntu1`
- `cpp-x86-64-linux-gnu=4:16.2.0-1ubuntu1`
- `g++=4:16.2.0-1ubuntu1`
- `g++-x86-64-linux-gnu=4:16.2.0-1ubuntu1`
- `gcc=4:16.2.0-1ubuntu1`
- `gcc-x86-64-linux-gnu=4:16.2.0-1ubuntu1`

Licenses: (parsed from: `/usr/share/doc/cpp/copyright`, `/usr/share/doc/cpp-x86-64-linux-gnu/copyright`, `/usr/share/doc/g++/copyright`, `/usr/share/doc/g++-x86-64-linux-gnu/copyright`, `/usr/share/doc/gcc/copyright`, `/usr/share/doc/gcc-x86-64-linux-gnu/copyright`)

- `GPL-2`

Source:

```console
$ apt-get source -qq --print-uris gcc-defaults=1.234ubuntu1
'http://archive.ubuntu.com/ubuntu/pool/main/g/gcc-defaults/gcc-defaults_1.234ubuntu1.tar.xz' gcc-defaults_1.234ubuntu1.tar.xz 58472 SHA512:76e565a18bd014d3ecb11dba98cedc58084dab012ee40da1cafe51f509276305dd98571135ef45e03ec86f145c4fbf76fc127f794ab6770bab9b7833df38657d
'http://archive.ubuntu.com/ubuntu/pool/main/g/gcc-defaults/gcc-defaults_1.234ubuntu1.dsc' gcc-defaults_1.234ubuntu1.dsc 38542 SHA512:d3353f674ac045347f565d2229537434a522c7704cd6e2a7ec12bfdb3f32f9588667eb6c4201e95a1987c9853c29487e2951cb4a125bde4b823e93db581e2726
```

### `dpkg` source package: `gdbm=1.26-1build1`

Binary Packages:

- `libgdbm-compat4t64:amd64=1.26-1build1`
- `libgdbm-dev:amd64=1.26-1build1`
- `libgdbm6t64:amd64=1.26-1build1`

Licenses: (parsed from: `/usr/share/doc/libgdbm-compat4t64/copyright`, `/usr/share/doc/libgdbm-dev/copyright`, `/usr/share/doc/libgdbm6t64/copyright`)

- `GFDL-NIV-1.3+`
- `GPL-2`
- `GPL-2+`
- `GPL-3`
- `GPL-3+`

Source:

```console
$ apt-get source -qq --print-uris gdbm=1.26-1build1
'http://archive.ubuntu.com/ubuntu/pool/main/g/gdbm/gdbm_1.26.orig.tar.gz' gdbm_1.26.orig.tar.gz 1226591 SHA512:44aafe254f0950a8f5215d8f1337674f07b19f2a375f6eb19a7e39690028c80c3774b705c2b76b470ae74042b21f2ca77d02f6f57aa2ee50296db801220a3352
'http://archive.ubuntu.com/ubuntu/pool/main/g/gdbm/gdbm_1.26-1build1.debian.tar.xz' gdbm_1.26-1build1.debian.tar.xz 16896 SHA512:81c243f1e1d6fcf4c8abdcc6f1c294863021a9c6ce8ff360c45ecc18357a1e21b6b3d89e530f7ba8c0e40aa9d85eb05d819941593ab3baffb3087c06a574bdee
'http://archive.ubuntu.com/ubuntu/pool/main/g/gdbm/gdbm_1.26-1build1.dsc' gdbm_1.26-1build1.dsc 2258 SHA512:09891ef94fd16d1bd253657afd2a78811524a7b42a54ca50befa0500444c4c9c643aaa29ec9f6152265c35fc0cb8671fb2fd375b83291b50e78fc0509ea235a2
```

### `dpkg` source package: `git=1:2.55.0-1ubuntu1.1`

Binary Packages:

- `git=1:2.55.0-1ubuntu1.1`
- `git-man=1:2.55.0-1ubuntu1.1`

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
$ apt-get source -qq --print-uris git=1:2.55.0-1ubuntu1.1
'http://archive.ubuntu.com/ubuntu/pool/main/g/git/git_2.55.0.orig.tar.xz' git_2.55.0.orig.tar.xz 8177180 SHA512:73a53e5e79e9c357884512ad9fe5788ce48c33fd7ebb49f7c68f63c872beb5c5766f4fd1a9d9a2d8c89c192dc801ac7339422e9eec644ada56215fe9803af741
'http://archive.ubuntu.com/ubuntu/pool/main/g/git/git_2.55.0-1ubuntu1.1.debian.tar.xz' git_2.55.0-1ubuntu1.1.debian.tar.xz 853480 SHA512:f4786e7628e4b2420d23f02a6df4e36c213857b894afca9ba68abbf4ee6e44479d229e519eb2a1545161972c8f4bb6f5302bfdb35d0b0547168bc43de70fb47d
'http://archive.ubuntu.com/ubuntu/pool/main/g/git/git_2.55.0-1ubuntu1.1.dsc' git_2.55.0-1ubuntu1.1.dsc 2784 SHA512:fc1fb9296f0d749a05aa526d477b2f1c0c523f3b3aa81a798b0f82f95f3758df4a721a562d906ac791f02697242cf3e06c352f45d4008e93d1f171ea017f5dd7
```

### `dpkg` source package: `glib2.0=2.90.1-2`

Binary Packages:

- `girepository-tools:amd64=2.90.1-2`
- `libgio-2.0-dev:amd64=2.90.1-2`
- `libgio-2.0-dev-bin=2.90.1-2`
- `libgirepository-2.0-0:amd64=2.90.1-2`
- `libglib2.0-0t64:amd64=2.90.1-2`
- `libglib2.0-bin=2.90.1-2`
- `libglib2.0-data=2.90.1-2`
- `libglib2.0-dev:amd64=2.90.1-2`
- `libglib2.0-dev-bin=2.90.1-2`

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
$ apt-get source -qq --print-uris glib2.0=2.90.1-2
'http://archive.ubuntu.com/ubuntu/pool/main/g/glib2.0/glib2.0_2.90.1-2.dsc' glib2.0_2.90.1-2.dsc 4923 SHA512:a60f12a0c1a3719cc8f73407c4790ae2d5ffe1b60e7eb9d5d588dd5e61431b4adacfdf20565822a433b86d714a3b6d2a4264691f2ac16ba18079868578c56ff1
'http://archive.ubuntu.com/ubuntu/pool/main/g/glib2.0/glib2.0_2.90.1.orig-unicode-data.tar.xz' glib2.0_2.90.1.orig-unicode-data.tar.xz 666552 SHA512:32c5e2303868cd80b85f83e94e3f1418ea050fde2f892db0463a41040db2ff0e6db7b29b0af5d0a7bd355976765d1f23ad947230d8c46696a6fd249fc465de6c
'http://archive.ubuntu.com/ubuntu/pool/main/g/glib2.0/glib2.0_2.90.1.orig.tar.xz' glib2.0_2.90.1.orig.tar.xz 5871112 SHA512:d2d76deaad64e307034b09635c64a60537b0d625d1695b314bc33e9e3c9b20284270d2105333474eb1fbe5afcaa814d4c52ded3a1c2a46b4b2652f7b66a211c3
'http://archive.ubuntu.com/ubuntu/pool/main/g/glib2.0/glib2.0_2.90.1-2.debian.tar.xz' glib2.0_2.90.1-2.debian.tar.xz 144036 SHA512:1e9c661319ce94bdd9c9e38d30aca549ea7915b30acff262923fae6c1fd9a4c19755b965ee5e88335c243a833df122ea16f757cb2548b7d8dd5e7da3b1d826e5
```

### `dpkg` source package: `glibc=2.44-1ubuntu3`

Binary Packages:

- `libc-bin=2.44-1ubuntu3`
- `libc-dev-bin=2.44-1ubuntu3`
- `libc-gconv-modules-extra:amd64=2.44-1ubuntu3`
- `libc6:amd64=2.44-1ubuntu3`
- `libc6-dev:amd64=2.44-1ubuntu3`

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

Source:

```console
$ apt-get source -qq --print-uris glibc=2.44-1ubuntu3
'http://archive.ubuntu.com/ubuntu/pool/main/g/glibc/glibc_2.44.orig.tar.xz' glibc_2.44.orig.tar.xz 20620544 SHA512:963dc0275f7738653379909b64ee32e28f13cca77440f2cf9bd0ab82cb183f6cd1f7376d25cc5442de69b972713bd81bf0e38dbcca9b2a4d6649843e76fd50a5
'http://archive.ubuntu.com/ubuntu/pool/main/g/glibc/glibc_2.44.orig.tar.xz.asc' glibc_2.44.orig.tar.xz.asc 870 SHA512:e2034e369d2c233c9f9e155d6bc4b5e7472cace8a000253514a08b4dac3be6ed59cafe9aa6ceea2bdd07678291528c7937b358f43ab02a6f09422e7498837494
'http://archive.ubuntu.com/ubuntu/pool/main/g/glibc/glibc_2.44-1ubuntu3.debian.tar.xz' glibc_2.44-1ubuntu3.debian.tar.xz 482084 SHA512:d9b82c52d714b1929a58faeb7bf42722bfcf533ef27867fd37f4ae94b2af600aa7f582f08f3a9db67f112a80d8f25b6d7e8de5a1f627e4bc3365ec1411fc1830
'http://archive.ubuntu.com/ubuntu/pool/main/g/glibc/glibc_2.44-1ubuntu3.dsc' glibc_2.44-1ubuntu3.dsc 9066 SHA512:e445574885cb6c1b09b75eaabb7e9fe7f03150fe8cc6d3ae24910d7085bbc2a9202379115d8195bf1cdc518d940a7ab8758c186c5eb27f608afa167cd850f27a
```

### `dpkg` source package: `gmp=2:6.3.0+dfsg-5ubuntu2`

Binary Packages:

- `libgmp-dev:amd64=2:6.3.0+dfsg-5ubuntu2`
- `libgmp10:amd64=2:6.3.0+dfsg-5ubuntu2`
- `libgmpxx4ldbl:amd64=2:6.3.0+dfsg-5ubuntu2`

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
$ apt-get source -qq --print-uris gmp=2:6.3.0+dfsg-5ubuntu2
'http://archive.ubuntu.com/ubuntu/pool/main/g/gmp/gmp_6.3.0%2bdfsg.orig.tar.xz' gmp_6.3.0+dfsg.orig.tar.xz 1870556 SHA512:a422b29024464aeb26c69f64be1bc37407d74e0290f44f67fc040fe38b97f3eb7aa6ba8380722ef36cac39816d1c4f24b771159fb86d5979ef0791dcdef708bc
'http://archive.ubuntu.com/ubuntu/pool/main/g/gmp/gmp_6.3.0%2bdfsg-5ubuntu2.debian.tar.xz' gmp_6.3.0+dfsg-5ubuntu2.debian.tar.xz 40328 SHA512:3fb43e01cea284935bfd5b7334a5273b5b342561e651665010215e172a989b1840f0185cb1615c4e3bbba19c6ba1544d964de8b2cee32252ed3952644bb2efcb
'http://archive.ubuntu.com/ubuntu/pool/main/g/gmp/gmp_6.3.0%2bdfsg-5ubuntu2.dsc' gmp_6.3.0+dfsg-5ubuntu2.dsc 2337 SHA512:746af799ad3fe14fe718ac03bf66ac806307218e89c191b97357772276803ee5c6e4c8a85286e0574e097046f81c0ad2fdc41ef52d28a8c42b1ca6ef2e50ed8d
```

### `dpkg` source package: `gnupg2=2.4.9-4ubuntu3`

Binary Packages:

- `dirmngr=2.4.9-4ubuntu3`
- `gnupg=2.4.9-4ubuntu3`
- `gpg=2.4.9-4ubuntu3`
- `gpg-agent=2.4.9-4ubuntu3`
- `gpgconf=2.4.9-4ubuntu3`
- `gpgsm=2.4.9-4ubuntu3`

Licenses: (parsed from: `/usr/share/doc/dirmngr/copyright`, `/usr/share/doc/gnupg/copyright`, `/usr/share/doc/gpg/copyright`, `/usr/share/doc/gpg-agent/copyright`, `/usr/share/doc/gpgconf/copyright`, `/usr/share/doc/gpgsm/copyright`)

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
$ apt-get source -qq --print-uris gnupg2=2.4.9-4ubuntu3
'http://archive.ubuntu.com/ubuntu/pool/main/g/gnupg2/gnupg2_2.4.9.orig.tar.bz2' gnupg2_2.4.9.orig.tar.bz2 8086407 SHA512:4638016b390a0024fa0cbe14181c43a81991e4275043855397ef099b927985d175d32452fc15b06485623b9292662dd6da464b2e5def8b77b2e4e48a072ab521
'http://archive.ubuntu.com/ubuntu/pool/main/g/gnupg2/gnupg2_2.4.9-4ubuntu3.debian.tar.xz' gnupg2_2.4.9-4ubuntu3.debian.tar.xz 109628 SHA512:9222b408031dbdaafe9217ce8ddb8cf09f53aaebb7dfa079730b7761a13139dc540c821dbf7924d61e3ff0339b1a99699be3bbb8e14cefabc159d1baa98118b2
'http://archive.ubuntu.com/ubuntu/pool/main/g/gnupg2/gnupg2_2.4.9-4ubuntu3.dsc' gnupg2_2.4.9-4ubuntu3.dsc 4852 SHA512:67e831681d65b2112239e2d6dd81baf5c9e2c8b9bd65da0e47766763e5e3bbdd940ae530c99c2d684757f676d07c6b2e09dba62ceb5b0a91c4e67429830741a9
```

### `dpkg` source package: `gnutls28=3.8.13-1ubuntu1`

Binary Packages:

- `libgnutls-dane0t64:amd64=3.8.13-1ubuntu1`
- `libgnutls28-dev:amd64=3.8.13-1ubuntu1`
- `libgnutls30t64:amd64=3.8.13-1ubuntu1`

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
$ apt-get source -qq --print-uris gnutls28=3.8.13-1ubuntu1
'http://archive.ubuntu.com/ubuntu/pool/main/g/gnutls28/gnutls28_3.8.13.orig.tar.xz' gnutls28_3.8.13.orig.tar.xz 7275324 SHA512:71bf189a836fd18d58b9e995d4bfcecdb0aae6129dfd44247b98422b2f127dd868f9905d28fad2ca05afd919a0e6b3c8eebb6b95804067d3a8dab31ebdc72453
'http://archive.ubuntu.com/ubuntu/pool/main/g/gnutls28/gnutls28_3.8.13-1ubuntu1.debian.tar.xz' gnutls28_3.8.13-1ubuntu1.debian.tar.xz 178632 SHA512:d1747a97688e2fb22d74910296569f0ce20cf9cc62ee04113d21150b426bf7e13beaa2e3291846755694342205c3347d9be7e6e7cac38fd9415d3fa12ccbc69e
'http://archive.ubuntu.com/ubuntu/pool/main/g/gnutls28/gnutls28_3.8.13-1ubuntu1.dsc' gnutls28_3.8.13-1ubuntu1.dsc 3022 SHA512:844512437e4796ab1967a60aca01b1c7697b89a4369071471ef173d46da908038fb2aeb72d25e05da6d218b083e0698872d7317a94aba52de06d81abd275fbbe
```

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
'http://archive.ubuntu.com/ubuntu/pool/main/g/graphite2/graphite2_1.3.15-3.dsc' graphite2_1.3.15-3.dsc 2502 SHA512:3f4ec3fc6895a27646cb8092f0e19a749cd01d21f2ecf2646a7135035892c714f078c1a696a402147df1cdf57d4138b9bcd33c8b343d36bc40e284043a630219
'http://archive.ubuntu.com/ubuntu/pool/main/g/graphite2/graphite2_1.3.15.orig.tar.gz' graphite2_1.3.15.orig.tar.gz 13698237 SHA512:eb1f1772bfc4457d9aa68e99236b8cd6a01c7d93e97ac97f4d93d26db363bc785d71bb780dfdbced28e6e10d3e24eb281e0ff2b678bf57eca722a61f08020dfb
'http://archive.ubuntu.com/ubuntu/pool/main/g/graphite2/graphite2_1.3.15-3.debian.tar.xz' graphite2_1.3.15-3.debian.tar.xz 15468 SHA512:760420186a2cf1e1342dd443254ea965bb8e82e538c1d5cda91b3f071654c90750bcd90c4f02f68b128a9b087d211daf2b7257470eda703165f56781ca29cd3c
```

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

### `dpkg` source package: `gzip=1.14-1ubuntu1`

Binary Packages:

- `gzip=1.14-1ubuntu1`

Licenses: (parsed from: `/usr/share/doc/gzip/copyright`)

- `FSF-manpages`
- `GFDL-1.3`
- `GFDL-1.3+-no-invariant`
- `GPL-3`
- `GPL-3+`

Source:

```console
$ apt-get source -qq --print-uris gzip=1.14-1ubuntu1
'http://archive.ubuntu.com/ubuntu/pool/main/g/gzip/gzip_1.14.orig.tar.xz' gzip_1.14.orig.tar.xz 885748 SHA512:82aef53188b3e69b51b7ddab5b8c44a11a5b73c0039b22a315a0c7d244694feab0146748add4265901eb1b4c0cee8a9eb69594995f098830d964091af97079c5
'http://archive.ubuntu.com/ubuntu/pool/main/g/gzip/gzip_1.14-1ubuntu1.debian.tar.xz' gzip_1.14-1ubuntu1.debian.tar.xz 24836 SHA512:f43d926b023beb21e5d44d2387927c477a2385ae412df2217979257f541f50878c907e09958892d657f1ddc447dc68a480b3c625bb0d59adba42424ffe8b5469
'http://archive.ubuntu.com/ubuntu/pool/main/g/gzip/gzip_1.14-1ubuntu1.dsc' gzip_1.14-1ubuntu1.dsc 1933 SHA512:5b0bc15e0ba1dfebfcf1de94fe228549a50182bc67227995160872cdf305a2e0fe3c3755600f76e05cde1cea14fece03f9c78d9e72aaf9236d49d34659ac553c
```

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
'http://archive.ubuntu.com/ubuntu/pool/main/h/harfbuzz/harfbuzz_14.4.0%2bds-1.dsc' harfbuzz_14.4.0+ds-1.dsc 3093 SHA512:01d0b7203d777840b1c96026b0c33ef5b3412509e5ca347fc318e2ebaafe961aeb0bb813f84b3ed37f4fbf681eee89de5967d6dfca8b43c5079bb34cdc444873
'http://archive.ubuntu.com/ubuntu/pool/main/h/harfbuzz/harfbuzz_14.4.0%2bds.orig.tar.xz' harfbuzz_14.4.0+ds.orig.tar.xz 19732908 SHA512:c150f2b921c978451d9d5eedb5b5b03ee1aa4a07bb244c6ff9e6e67872a2233b7eebf2db9542ac4160ca27dae486911f1ce14af3457bcc4d48192648c5027275
'http://archive.ubuntu.com/ubuntu/pool/main/h/harfbuzz/harfbuzz_14.4.0%2bds-1.debian.tar.xz' harfbuzz_14.4.0+ds-1.debian.tar.xz 22628 SHA512:cc3b304024f51530756f11dc5b13d9cef41d735eeb45414852d38f8a823c24b3d649452698a10c10c47d0218bafd53da3e24f9e8ebc3dcf1f6bf55c512e8dc50
```

### `dpkg` source package: `hicolor-icon-theme=0.18-2build1`

Binary Packages:

- `hicolor-icon-theme=0.18-2build1`

Licenses: (parsed from: `/usr/share/doc/hicolor-icon-theme/copyright`)

- `GPL-2`
- `GPL-2+`

Source:

```console
$ apt-get source -qq --print-uris hicolor-icon-theme=0.18-2build1
'http://archive.ubuntu.com/ubuntu/pool/main/h/hicolor-icon-theme/hicolor-icon-theme_0.18.orig.tar.xz' hicolor-icon-theme_0.18.orig.tar.xz 29624 SHA512:07db44fb6bec797445740832fa2b3ba56f5f335834161a26a4e5f767a8c45c0885ef1189e887b56752bd20c4b1aac101c5d4a395df4177cd3817ee5105db0d37
'http://archive.ubuntu.com/ubuntu/pool/main/h/hicolor-icon-theme/hicolor-icon-theme_0.18.orig.tar.xz.asc' hicolor-icon-theme_0.18.orig.tar.xz.asc 833 SHA512:e00447c8918250978622a9465ac16181206deed977743d71faa068341f3aab4a1e98e70aed9f03e62806f2b3d8e1df20ff3b09332d0feda70d4532496154f0c2
'http://archive.ubuntu.com/ubuntu/pool/main/h/hicolor-icon-theme/hicolor-icon-theme_0.18-2build1.debian.tar.xz' hicolor-icon-theme_0.18-2build1.debian.tar.xz 9232 SHA512:640788eb0f80d3e67c707b4d2136e92c5a753af4920c03da4998bf442d99b5fa84897dd15bb88f4e99e8554ee81ada4820965265390c032823cc3ae85fdf1da9
'http://archive.ubuntu.com/ubuntu/pool/main/h/hicolor-icon-theme/hicolor-icon-theme_0.18-2build1.dsc' hicolor-icon-theme_0.18-2build1.dsc 2349 SHA512:2be146bc8fbf91d145f24532d63d3d91d48e9929269435390906a72a66d3b7ddfa225d93bcf05db51b6e90ca17296dae9b41874712ca7d4fe89dbba22dd29d01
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

### `dpkg` source package: `imagemagick=8:7.1.2.35+dfsg1-2build2`

Binary Packages:

- `imagemagick=8:7.1.2.35+dfsg1-2build2`
- `imagemagick-7-common=8:7.1.2.35+dfsg1-2build2`
- `imagemagick-7.q16=8:7.1.2.35+dfsg1-2build2`
- `libmagickcore-7-arch-config:amd64=8:7.1.2.35+dfsg1-2build2`
- `libmagickcore-7-headers=8:7.1.2.35+dfsg1-2build2`
- `libmagickcore-7.q16-10:amd64=8:7.1.2.35+dfsg1-2build2`
- `libmagickcore-7.q16-10-extra:amd64=8:7.1.2.35+dfsg1-2build2`
- `libmagickcore-7.q16-dev:amd64=8:7.1.2.35+dfsg1-2build2`
- `libmagickcore-dev=8:7.1.2.35+dfsg1-2build2`
- `libmagickwand-7-headers=8:7.1.2.35+dfsg1-2build2`
- `libmagickwand-7.q16-10:amd64=8:7.1.2.35+dfsg1-2build2`
- `libmagickwand-7.q16-dev:amd64=8:7.1.2.35+dfsg1-2build2`
- `libmagickwand-dev=8:7.1.2.35+dfsg1-2build2`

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

Source:

```console
$ apt-get source -qq --print-uris imagemagick=8:7.1.2.35+dfsg1-2build2
'http://archive.ubuntu.com/ubuntu/pool/universe/i/imagemagick/imagemagick_7.1.2.35%2bdfsg1.orig.tar.xz' imagemagick_7.1.2.35+dfsg1.orig.tar.xz 10266284 SHA512:73d07ba273afc6f99d06db558d12e057bfe7bee76fcbb7cca0b495b121e7667d966a1798f410e99134297251fd561eeb9aecc591ff819baa918340e5042572e5
'http://archive.ubuntu.com/ubuntu/pool/universe/i/imagemagick/imagemagick_7.1.2.35%2bdfsg1-2build2.debian.tar.xz' imagemagick_7.1.2.35+dfsg1-2build2.debian.tar.xz 295068 SHA512:1944dc411321fc805dfaa0bb04aa1b69d932fb0a078a1789f5577214fdcabcb7faa49f06b9ad392b7a4f12aad88a4ae5869f9cd3e97346edcab6a05f5167391d
'http://archive.ubuntu.com/ubuntu/pool/universe/i/imagemagick/imagemagick_7.1.2.35%2bdfsg1-2build2.dsc' imagemagick_7.1.2.35+dfsg1-2build2.dsc 5123 SHA512:0917e25e1a28606eddb1e102030246bd9a578bf5255fffe4f148d8dc456ad168859a66a7d161ffd411bd89e2e65aff35a6141ce15ac42fd7eba0e8f6285ca9c8
```

### `dpkg` source package: `imath=3.2.3-5ubuntu4`

Binary Packages:

- `libimath-3-2-30:amd64=3.2.3-5ubuntu4`
- `libimath-dev:amd64=3.2.3-5ubuntu4`

Licenses: (parsed from: `/usr/share/doc/libimath-3-2-30/copyright`, `/usr/share/doc/libimath-dev/copyright`)

- `BSD-3-Clause`

Source:

```console
$ apt-get source -qq --print-uris imath=3.2.3-5ubuntu4
'http://archive.ubuntu.com/ubuntu/pool/universe/i/imath/imath_3.2.3.orig.tar.gz' imath_3.2.3.orig.tar.gz 695800 SHA512:a89556f178de90e4b3d62b4d3b34f3d3eb6d511c24f70e2c066e15dac1bf0e89908c486d195b0bc2da00292aee800376f8a241b83253c33688dfd85a048a252f
'http://archive.ubuntu.com/ubuntu/pool/universe/i/imath/imath_3.2.3-5ubuntu4.debian.tar.xz' imath_3.2.3-5ubuntu4.debian.tar.xz 9604 SHA512:ca9640a2444b6e0ffac9d314760b74a66ecd703ffae6893da016d148a4e20e0e7434c2494556a28dd115019ad0f26b36e83d6006a15469ad594bc00773d7cbd9
'http://archive.ubuntu.com/ubuntu/pool/universe/i/imath/imath_3.2.3-5ubuntu4.dsc' imath_3.2.3-5ubuntu4.dsc 2518 SHA512:40e2f5ec765180177484debb4b0a3df392bee0c76cb5910805215e45d3d7ecc71b1657471148bd9ef50538f53723c793075b2f578ee92eb47a05dddffc1ad61f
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
'http://archive.ubuntu.com/ubuntu/pool/main/i/isl/isl_0.28-1.dsc' isl_0.28-1.dsc 1950 SHA512:e652b387a3a70981c1a47d1124b041b8b36dd6e2131d35add701cac1c82a619093771e18aae4893d53b848be42c9ba04f51ac35256c9541dc71df33b8a93f3bb
'http://archive.ubuntu.com/ubuntu/pool/main/i/isl/isl_0.28.orig.tar.gz' isl_0.28.orig.tar.gz 2995959 SHA512:deadcfa1b04172e11f6191bc88b0753a5d0c3b7354b4429143010274eb0cb7b5c3a10e2bf00056b6b2187e32a4dc6f6de6dad2633bc41be0bd761f2aeb96b2b1
'http://archive.ubuntu.com/ubuntu/pool/main/i/isl/isl_0.28-1.debian.tar.xz' isl_0.28-1.debian.tar.xz 24880 SHA512:e1328f37ef20c797f48b0d5d6e3520405553f5cfe8b8e40d13974d88bed25febe3c0e3c5ab22e1ebc7a09e68eff55c2ed4b572cc2918e8b9cebe4a2641535993
```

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
'http://archive.ubuntu.com/ubuntu/pool/main/j/jansson/jansson_2.15.1-1.dsc' jansson_2.15.1-1.dsc 2070 SHA512:149d0e67a69b475bbcbd546b011082001407ed2b29f3bbb85da356c1064ddf3ec1258811aa72c67957dc367ed4b6cff71cbf6ae6fae4bd397ec57f9733fc1b92
'http://archive.ubuntu.com/ubuntu/pool/main/j/jansson/jansson_2.15.1.orig.tar.gz' jansson_2.15.1.orig.tar.gz 197522 SHA512:4836c80f4bee23af3d15d4808199837cafdc1186b43902148cbc1252cbedfeb290fd7dc5841a3de25a7ced8605b5afcbe853ab1f422e07d194b54cd5fab30168
'http://archive.ubuntu.com/ubuntu/pool/main/j/jansson/jansson_2.15.1-1.debian.tar.xz' jansson_2.15.1-1.debian.tar.xz 6712 SHA512:6c4f0005d599a66b8e5c9cdf4a80496c677935dd1ca7f95fb3eece5861bbe55b8124d0effe1c8cde2bda22514d514da5274cb91d7732e347cbac3268e1894a2f
```

### `dpkg` source package: `jbigkit=2.1-6.1ubuntu3`

Binary Packages:

- `libjbig-dev:amd64=2.1-6.1ubuntu3`
- `libjbig0:amd64=2.1-6.1ubuntu3`

Licenses: (parsed from: `/usr/share/doc/libjbig-dev/copyright`, `/usr/share/doc/libjbig0/copyright`)

- `GPL-2`
- `GPL-2+`

Source:

```console
$ apt-get source -qq --print-uris jbigkit=2.1-6.1ubuntu3
'http://archive.ubuntu.com/ubuntu/pool/main/j/jbigkit/jbigkit_2.1.orig.tar.gz' jbigkit_2.1.orig.tar.gz 438710 SHA512:c4127480470ef90db1ef3bd2caa444df10b50ed8df0bc9997db7612cb48b49278baf44965028f1807a21028eb965d677e015466306b44683c4ec75a23e1922cf
'http://archive.ubuntu.com/ubuntu/pool/main/j/jbigkit/jbigkit_2.1-6.1ubuntu3.debian.tar.xz' jbigkit_2.1-6.1ubuntu3.debian.tar.xz 11240 SHA512:b7f74359529b23e83c075769e953f5348ecfc310d1a56af9b483303ef7f23c2e0ce6faffd1ec97674836ea110b742958d2108ed5b816952cdfab9e0d1e97ed74
'http://archive.ubuntu.com/ubuntu/pool/main/j/jbigkit/jbigkit_2.1-6.1ubuntu3.dsc' jbigkit_2.1-6.1ubuntu3.dsc 2170 SHA512:7d718da05ee327cb9b2aa866be99129b82f63249bc6125e206ab689763672951ceead170decb268565a320b8a8fa86abe5a27b916cbbbb9793c06582ad7c2c71
```

### `dpkg` source package: `keyutils=1.6.3-6ubuntu3`

Binary Packages:

- `libkeyutils1:amd64=1.6.3-6ubuntu3`

Licenses: (parsed from: `/usr/share/doc/libkeyutils1/copyright`)

- `GPL-2`
- `GPL-2+`
- `LGPL-2`
- `LGPL-2+`

Source:

```console
$ apt-get source -qq --print-uris keyutils=1.6.3-6ubuntu3
'http://archive.ubuntu.com/ubuntu/pool/main/k/keyutils/keyutils_1.6.3.orig.tar.gz' keyutils_1.6.3.orig.tar.gz 137022 SHA512:f65965b8566037078b8eeffa66c6fdbe121c8c2bea7fa5bce04cf7ba5ccc50d5b48e51f4a67ca91e4d5d9a12469e7e3eb3036c920ab25e3feba6e93b4c149cf9
'http://archive.ubuntu.com/ubuntu/pool/main/k/keyutils/keyutils_1.6.3-6ubuntu3.debian.tar.xz' keyutils_1.6.3-6ubuntu3.debian.tar.xz 17552 SHA512:8a6752c41e5646e5cc6754d9c9a068710eab9a5197f81094b5534dec56f39e0422ee7127310180ddb812921492e9fe3a3d47a66ec4c6540bd3ca6e2f4204976e
'http://archive.ubuntu.com/ubuntu/pool/main/k/keyutils/keyutils_1.6.3-6ubuntu3.dsc' keyutils_1.6.3-6ubuntu3.dsc 2186 SHA512:8fa833d4b7cb7f9c2fa66b8f5d8367c7dc2c0f006bdc8d142deee558cc72e2bc927b2d866273f4098799812baa7eb06bad6ad09214849acc8ca8346d18003dbb
```

### `dpkg` source package: `krb5=1.22.1-3ubuntu2`

Binary Packages:

- `krb5-multidev:amd64=1.22.1-3ubuntu2`
- `libgssapi-krb5-2:amd64=1.22.1-3ubuntu2`
- `libgssrpc4t64:amd64=1.22.1-3ubuntu2`
- `libk5crypto3:amd64=1.22.1-3ubuntu2`
- `libkadm5clnt-mit12:amd64=1.22.1-3ubuntu2`
- `libkadm5srv-mit12:amd64=1.22.1-3ubuntu2`
- `libkdb5-10t64:amd64=1.22.1-3ubuntu2`
- `libkrb5-3:amd64=1.22.1-3ubuntu2`
- `libkrb5-dev:amd64=1.22.1-3ubuntu2`
- `libkrb5support0:amd64=1.22.1-3ubuntu2`

Licenses: (parsed from: `/usr/share/doc/krb5-multidev/copyright`, `/usr/share/doc/libgssapi-krb5-2/copyright`, `/usr/share/doc/libgssrpc4t64/copyright`, `/usr/share/doc/libk5crypto3/copyright`, `/usr/share/doc/libkadm5clnt-mit12/copyright`, `/usr/share/doc/libkadm5srv-mit12/copyright`, `/usr/share/doc/libkdb5-10t64/copyright`, `/usr/share/doc/libkrb5-3/copyright`, `/usr/share/doc/libkrb5-dev/copyright`, `/usr/share/doc/libkrb5support0/copyright`)

- `GPL-2`

Source:

```console
$ apt-get source -qq --print-uris krb5=1.22.1-3ubuntu2
'http://archive.ubuntu.com/ubuntu/pool/main/k/krb5/krb5_1.22.1.orig.tar.gz' krb5_1.22.1.orig.tar.gz 8747101 SHA512:c33bfada5e0c035133436031d9818ad97b0ff08578691c832b743c55751a2cf9460501d3cc658ab79655ed7a0f9f4795ba94b363d6b616795d9bdca668825c52
'http://archive.ubuntu.com/ubuntu/pool/main/k/krb5/krb5_1.22.1-3ubuntu2.debian.tar.xz' krb5_1.22.1-3ubuntu2.debian.tar.xz 114884 SHA512:7c44737442bd21f64516f2212d7a20ec6a8008fc3631f0d30c2b4afe964f2b77b445cd86f383b3c31a5bd003c845faed9df605f7dd763af490d8bd7a4bbcb328
'http://archive.ubuntu.com/ubuntu/pool/main/k/krb5/krb5_1.22.1-3ubuntu2.dsc' krb5_1.22.1-3ubuntu2.dsc 3852 SHA512:b7b99290796f0aac007fab6f684079c764fb39b574ed99324eca6fbcd4be9134b3b03f2b7a3742e935a868a238d9cf45e9972588280ae78a6fa8600b4250f32d
```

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
'http://archive.ubuntu.com/ubuntu/pool/main/l/lcms2/lcms2_2.19.1-1.dsc' lcms2_2.19.1-1.dsc 2054 SHA512:ef3caf9d79f65657ec6777af135b337db0a39f8f9c0369238793c40c54109a1c8c1044717cd788a60039ff7c208df01d761fb747b9b6976f7442d9c288de676e
'http://archive.ubuntu.com/ubuntu/pool/main/l/lcms2/lcms2_2.19.1.orig.tar.gz' lcms2_2.19.1.orig.tar.gz 5728743 SHA512:0c476a0c2ed7a4eabd149767c6e6fb372090dfd582b93ae738c9bd3dda94a2fc1c0b7da4b400422a3bc3650c9b98c9956ba9181b29f9b7c57f08763e20b7c8ac
'http://archive.ubuntu.com/ubuntu/pool/main/l/lcms2/lcms2_2.19.1-1.debian.tar.xz' lcms2_2.19.1-1.debian.tar.xz 11996 SHA512:b257f465369c4acf014f815c569a2aaa88ea58d10154b5385e981234200eca829f4fa61026cb9ef6b3b2e544313fb0e30844aab462707ccacd90d62d333ef3e2
```

### `dpkg` source package: `lerc=4.3.1+ds-1`

Binary Packages:

- `liblerc-dev:amd64=4.3.1+ds-1`
- `liblerc4:amd64=4.3.1+ds-1`

Licenses: (parsed from: `/usr/share/doc/liblerc-dev/copyright`, `/usr/share/doc/liblerc4/copyright`)

- `Apache-2.0`

Source:

```console
$ apt-get source -qq --print-uris lerc=4.3.1+ds-1
'http://archive.ubuntu.com/ubuntu/pool/main/l/lerc/lerc_4.3.1%2bds-1.dsc' lerc_4.3.1+ds-1.dsc 2718 SHA512:872d8aa3bf64dd89841f7e527cd1bac753f2df62c50bd453045357a8c33576e955a30696695409365392687d6ff13de2e71759f44b9e38070a8b79a1223282f8
'http://archive.ubuntu.com/ubuntu/pool/main/l/lerc/lerc_4.3.1%2bds.orig.tar.xz' lerc_4.3.1+ds.orig.tar.xz 352516 SHA512:2eb12fd88629a2f4915a29fef807f9e56b99b6f5995e4f399b10caf547b542b2210a24477a367813486c7cd39d857b00a2e24d7191bf6af9764acbae62a768a1
'http://archive.ubuntu.com/ubuntu/pool/main/l/lerc/lerc_4.3.1%2bds-1.debian.tar.xz' lerc_4.3.1+ds-1.debian.tar.xz 7492 SHA512:f2a1e56a9a6e0ac7c112eacb2158f30ee4469ce98c88908d38edd5a234228321cc2770bb648b3326423a7149efb944a2e3e9c2256f594443d7dafb9454fd5032
```

### `dpkg` source package: `libassuan=3.0.2-2build1`

Binary Packages:

- `libassuan9:amd64=3.0.2-2build1`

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
$ apt-get source -qq --print-uris libassuan=3.0.2-2build1
'http://archive.ubuntu.com/ubuntu/pool/main/liba/libassuan/libassuan_3.0.2.orig.tar.bz2' libassuan_3.0.2.orig.tar.bz2 593917 SHA512:a591eda350ecbf4fe8568b5087f69830df31f36ec67e2a50672aacea9bee16020f374a0bface459aeac1897c048072415ab5962a97034ce6fa413100b2a427fb
'http://archive.ubuntu.com/ubuntu/pool/main/liba/libassuan/libassuan_3.0.2.orig.tar.bz2.asc' libassuan_3.0.2.orig.tar.bz2.asc 228 SHA512:56e0a8288e498bbba504fdaa84060ef6dd30c72efd691d6d0e39069113a394f2da407d83adfd14f7ae25b8e8531f8e9dee859b52471261653dc2ed5f44ef22dc
'http://archive.ubuntu.com/ubuntu/pool/main/liba/libassuan/libassuan_3.0.2-2build1.debian.tar.xz' libassuan_3.0.2-2build1.debian.tar.xz 17596 SHA512:b4fc08de67862598c8440001b427ef8ce30e9bfcd15d91788ba8dc962a87711b36cd25006feda8a32121a43da385d3df5a4b19b0c4bc96799446403aeb2b0dcb
'http://archive.ubuntu.com/ubuntu/pool/main/liba/libassuan/libassuan_3.0.2-2build1.dsc' libassuan_3.0.2-2build1.dsc 2705 SHA512:7efac2cb818028a1f44fa6239fcae17774bf52a772518cdb936e780491e1c63e99a8c684051a71673d7f4e040fe24ea945903f7621d9a5a40e543b57de9560b8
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

### `dpkg` source package: `libcbor=0.10.2-2.2ubuntu1`

Binary Packages:

- `libcbor0.10:amd64=0.10.2-2.2ubuntu1`

Licenses: (parsed from: `/usr/share/doc/libcbor0.10/copyright`)

- `Expat`

Source:

```console
$ apt-get source -qq --print-uris libcbor=0.10.2-2.2ubuntu1
'http://archive.ubuntu.com/ubuntu/pool/main/libc/libcbor/libcbor_0.10.2.orig.tar.gz' libcbor_0.10.2.orig.tar.gz 289450 SHA512:23c6177443778d4b4833ec7ed0d0e639a0d4863372e3a38d772fdce2673eae6d5cb2a31a2a021d1a699082ea53494977c907fd0e94149b97cb23a4b6d039228a
'http://archive.ubuntu.com/ubuntu/pool/main/libc/libcbor/libcbor_0.10.2-2.2ubuntu1.debian.tar.xz' libcbor_0.10.2-2.2ubuntu1.debian.tar.xz 8528 SHA512:9ccbeff7f43cd6e6a1f5ab108dfae241e8ce51349d18ae389975f376e6af017cc8da2002dde1bf75691490f0b2e6ce8339ea2af9e15d9553ff8a20661eddc180
'http://archive.ubuntu.com/ubuntu/pool/main/libc/libcbor/libcbor_0.10.2-2.2ubuntu1.dsc' libcbor_0.10.2-2.2ubuntu1.dsc 2331 SHA512:cd31bb871d2aebc0d553b283a17def5ba58e52ba24e08f3235aa73546ea267caa2ba354f8b9f3c332f15723fb7c0482a8e59ae57121c0b71ecc1ef7a72feb4a5
```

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
'http://archive.ubuntu.com/ubuntu/pool/main/libd/libdatrie/libdatrie_0.2.14-2.dsc' libdatrie_0.2.14-2.dsc 2218 SHA512:e531afcc28aff67d76f9937762a5751cefde0b16eb359928dc66d3f3d4f7a5ca8a35350471d41f6982e7d9aba951429e65527e25120d2600421ae12cc40f55f1
'http://archive.ubuntu.com/ubuntu/pool/main/libd/libdatrie/libdatrie_0.2.14.orig.tar.xz' libdatrie_0.2.14.orig.tar.xz 325696 SHA512:c5df387a1c9b5fae65eff69102651f4f054d873194d97faa8e329282353156fa4fb41a1ea771b24ade3f0ad2a548d85d7950a4aa6ed4e5c356bc504720e792d1
'http://archive.ubuntu.com/ubuntu/pool/main/libd/libdatrie/libdatrie_0.2.14-2.debian.tar.xz' libdatrie_0.2.14-2.debian.tar.xz 9884 SHA512:20e49b8f8c756add18947b835ef6a7b38b6f7403f3dba340d168a92cbba495ba844a94903758234b62870efa1866fdac8796e9e9cbb09209a1f5b82bf6c1116a
```

### `dpkg` source package: `libdeflate=1.25-1ubuntu1`

Binary Packages:

- `libdeflate-dev:amd64=1.25-1ubuntu1`
- `libdeflate0:amd64=1.25-1ubuntu1`

Licenses: (parsed from: `/usr/share/doc/libdeflate-dev/copyright`, `/usr/share/doc/libdeflate0/copyright`)

- `Expat`

Source:

```console
$ apt-get source -qq --print-uris libdeflate=1.25-1ubuntu1
'http://archive.ubuntu.com/ubuntu/pool/main/libd/libdeflate/libdeflate_1.25.orig.tar.xz' libdeflate_1.25.orig.tar.xz 153076 SHA512:80eb22d7036a0cae6d29fcb638da06d2a3568a7917e701ecab22d3b46e521686109bd17c12ce6696b4caf6eb1560f7bcb475135aa569a5720c849a5b040b0429
'http://archive.ubuntu.com/ubuntu/pool/main/libd/libdeflate/libdeflate_1.25-1ubuntu1.debian.tar.xz' libdeflate_1.25-1ubuntu1.debian.tar.xz 6256 SHA512:7f79899d97f3ddf4bf92157610e4b68183f5fbfb90eda6ad12445432314a53bad8b5826975a3f7fe6e15ba63cfe6e17c96eb7cd1bb147547667386e4182c9cd8
'http://archive.ubuntu.com/ubuntu/pool/main/libd/libdeflate/libdeflate_1.25-1ubuntu1.dsc' libdeflate_1.25-1ubuntu1.dsc 2340 SHA512:8f42ed701261e73b08efe034eec5ab66daf3ca73e860febb1ce000e4a946061556fbe93aa7d844942ca30fde8fe790217d46c99a433ee36d3a940a95b8e14c2c
```

### `dpkg` source package: `libedit=3.1-20260512-1`

Binary Packages:

- `libedit2:amd64=3.1-20260512-1`

Licenses: (parsed from: `/usr/share/doc/libedit2/copyright`)

- `BSD-3-clause`

Source:

```console
$ apt-get source -qq --print-uris libedit=3.1-20260512-1
'http://archive.ubuntu.com/ubuntu/pool/main/libe/libedit/libedit_3.1-20260512-1.dsc' libedit_3.1-20260512-1.dsc 2262 SHA512:811c72122cbbcc78e558def16795ce7e4c8722db354334829f111f16bcc47c10a201c38e6e863fa56300e2419cb4e1cf8944a6f0982d83b3a509c5de200275bd
'http://archive.ubuntu.com/ubuntu/pool/main/libe/libedit/libedit_3.1-20260512.orig.tar.gz' libedit_3.1-20260512.orig.tar.gz 550471 SHA512:8d6d04f4d50e7f30bf426b009454400d3ad9a840ddf075cc5eabd9a551f325f923c02d56d7b4535820a613ff01c5f77074b6df9e8e83a1f6bb4124dd87133623
'http://archive.ubuntu.com/ubuntu/pool/main/libe/libedit/libedit_3.1-20260512-1.debian.tar.xz' libedit_3.1-20260512-1.debian.tar.xz 16728 SHA512:84040ce8d02623d5af67990d16dae88dc9eb82a41bc204e9848b3b0cc8510f2e3fd6aa0fda3383557431d7e57ae68bda683e0ec2dd0184ce98c010bc28915845
```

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
'http://archive.ubuntu.com/ubuntu/pool/main/libe/liberror-perl/liberror-perl_0.17031-1.dsc' liberror-perl_0.17031-1.dsc 2361 SHA512:8bb992447768ffaaca0db15a7870acd9edc8524d336dcc44091866313c781e7f317c5e962d8dfb848cf7434f59f479e601a2bc6960ef55ba23186a61cc2617dc
'http://archive.ubuntu.com/ubuntu/pool/main/libe/liberror-perl/liberror-perl_0.17031.orig.tar.gz' liberror-perl_0.17031.orig.tar.gz 33644 SHA512:02db3ac45d099d182d1c3dfd83db64df4a582511128e1141315a052fdc5f2c626c883fc3c0567b6ed97c2fe5aa4a2a71b5086b3242c104589d3de938f3d70359
'http://archive.ubuntu.com/ubuntu/pool/main/libe/liberror-perl/liberror-perl_0.17031-1.debian.tar.xz' liberror-perl_0.17031-1.debian.tar.xz 4708 SHA512:ddbd7820977c3e43e937cb7c83b4ca2ab9014512968f7eb47b8ad5d94f1af2f43d3fb259bf6ec649225ebeb701d82206ac9df12073cc54ec3338479be1c6299f
```

### `dpkg` source package: `libevent=2.1.13-stable-1build1`

Binary Packages:

- `libevent-2.1-7t64:amd64=2.1.13-stable-1build1`
- `libevent-core-2.1-7t64:amd64=2.1.13-stable-1build1`
- `libevent-dev=2.1.13-stable-1build1`
- `libevent-extra-2.1-7t64:amd64=2.1.13-stable-1build1`
- `libevent-openssl-2.1-7t64:amd64=2.1.13-stable-1build1`
- `libevent-pthreads-2.1-7t64:amd64=2.1.13-stable-1build1`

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
$ apt-get source -qq --print-uris libevent=2.1.13-stable-1build1
'http://archive.ubuntu.com/ubuntu/pool/main/libe/libevent/libevent_2.1.13-stable.orig.tar.gz' libevent_2.1.13-stable.orig.tar.gz 1126525 SHA512:5c7a1b9f48087258f49653ecb4ce24d7015a9ef4015ad6ffa910a101d5bd37c657c26fc948eaae30c4abeb54d1cda33290878161bd73bb50e4e85f7dc667c36d
'http://archive.ubuntu.com/ubuntu/pool/main/libe/libevent/libevent_2.1.13-stable.orig.tar.gz.asc' libevent_2.1.13-stable.orig.tar.gz.asc 833 SHA512:c0ee29c3877f368e08c49b7bcee0fd7578249b8c4169a9342cb62e8e452339ccceb3c0b29934ab25dc76d03de27d4739f26348832c8ae9b29133c347c7c512e4
'http://archive.ubuntu.com/ubuntu/pool/main/libe/libevent/libevent_2.1.13-stable-1build1.debian.tar.xz' libevent_2.1.13-stable-1build1.debian.tar.xz 18056 SHA512:1da0946c9fd9a4a6e7c2cf43c498f9b631c7e17049cbf062e05f172a489477ccbf7a6e49ddbae520f03b12c66ef952bf51ea5ec6f304febdd915eb5768efabc4
'http://archive.ubuntu.com/ubuntu/pool/main/libe/libevent/libevent_2.1.13-stable-1build1.dsc' libevent_2.1.13-stable-1build1.dsc 2697 SHA512:8c301c841f4fee075b06c7eb72dd307ba93846003b443ef37b3c195a361067f6d6f101157df21642dd2df3c2d444d6257406af278108ce8da10f44c6147674ac
```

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
'http://archive.ubuntu.com/ubuntu/pool/main/libe/libexif/libexif_0.6.26-1.dsc' libexif_0.6.26-1.dsc 2338 SHA512:583a2c0dea0afcb6cec9ba5c1b747fb193aa3920d318d27cfa88d9cbfc6e07bd53c5ab9a623db07d832ddf0c866edc1d49797aa47a81c115ad2a3fd91036fb95
'http://archive.ubuntu.com/ubuntu/pool/main/libe/libexif/libexif_0.6.26.orig.tar.gz' libexif_0.6.26.orig.tar.gz 1314752 SHA512:5f91c7c8c6b398af1176d0cf73976cb69fadbe3f7ec3749d025324af6ceee9668068c912553e390046ff1bfe302d7d380bb6c9dac44d0bcece10083e7881f64d
'http://archive.ubuntu.com/ubuntu/pool/main/libe/libexif/libexif_0.6.26-1.debian.tar.xz' libexif_0.6.26-1.debian.tar.xz 12528 SHA512:3416dbc6d00fccab1280753c3b6c5f93c6b31695db232b381e39c35ddaaef4db78d53f99f657b68ff2d06172dce3c77aa85fc0c1621d460c773b2e99af64a03a
```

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
'http://archive.ubuntu.com/ubuntu/pool/main/libf/libffi/libffi_3.8.3-2.dsc' libffi_3.8.3-2.dsc 2093 SHA512:d62171f0e207dfd4f9e1bda2e4692c61cfc37db78b583534bce8f7f60981b99a4a3ed289f9e48f9a7968f33138d586c780509bc7fb6fc45d9ddffae9c18a13eb
'http://archive.ubuntu.com/ubuntu/pool/main/libf/libffi/libffi_3.8.3.orig.tar.gz' libffi_3.8.3.orig.tar.gz 752853 SHA512:46979366d46f734950247520604462b69088c106152dba5a608df920a17813b392516c66b38ef76352146b7dd9321797743a282369b82ff6a6bb61d67a4e65c1
'http://archive.ubuntu.com/ubuntu/pool/main/libf/libffi/libffi_3.8.3-2.debian.tar.xz' libffi_3.8.3-2.debian.tar.xz 10868 SHA512:c1e27e17b9713e5fda111bf157fa50a47f2fd4eb4e5d80e12561f0b66912e2650081bdd5c07d80a24ebad7c30d58fb51315e03e0bf96bbcec6320ebf422fc40d
```

### `dpkg` source package: `libfido2=1.17.0-2build1`

Binary Packages:

- `libfido2-1:amd64=1.17.0-2build1`

Licenses: (parsed from: `/usr/share/doc/libfido2-1/copyright`)

- `BSD-2-clause`
- `ISC`
- `public-domain`

Source:

```console
$ apt-get source -qq --print-uris libfido2=1.17.0-2build1
'http://archive.ubuntu.com/ubuntu/pool/main/libf/libfido2/libfido2_1.17.0.orig.tar.gz' libfido2_1.17.0.orig.tar.gz 714675 SHA512:42da7eac4baa6e0c193a2fc2b42d86cbab45c4c7a79220b523c0b4ddc547bbd12b86b3fbbadd7a961e930417ca3026873fb7f0e72903976ca5dc70b445910b79
'http://archive.ubuntu.com/ubuntu/pool/main/libf/libfido2/libfido2_1.17.0.orig.tar.gz.asc' libfido2_1.17.0.orig.tar.gz.asc 228 SHA512:c01cfb04cc731f52680da615e1b2fc2b8a4e68c1d57453f527ea46655ec8a89b2792c5a11eeb47c29d967a11f9604d38cd9711f6b02ada2b2da72b3845adf30a
'http://archive.ubuntu.com/ubuntu/pool/main/libf/libfido2/libfido2_1.17.0-2build1.debian.tar.xz' libfido2_1.17.0-2build1.debian.tar.xz 68936 SHA512:20246ac03ba474d30d43a6ff5c51ad42334affda49eb7c7d57ce9d2f63c22fad5b889956feb52cfc521a1e593231a91df4cbef4ea97940f5380f5874ba9a87f3
'http://archive.ubuntu.com/ubuntu/pool/main/libf/libfido2/libfido2_1.17.0-2build1.dsc' libfido2_1.17.0-2build1.dsc 2466 SHA512:3e9b8452e4b88fa3d5133f7cbce5b0479bb681a6a7c1b59727b10ce697d735b41fa7987e72a61573a4ce96fbe873653a60e8ad28a5d98408f11f71afb00d0b05
```

### `dpkg` source package: `libgcrypt20=1.12.2-1ubuntu2`

Binary Packages:

- `libgcrypt20:amd64=1.12.2-1ubuntu2`

Licenses: (parsed from: `/usr/share/doc/libgcrypt20/copyright`)

- `GPL-2`
- `LGPL`

Source:

```console
$ apt-get source -qq --print-uris libgcrypt20=1.12.2-1ubuntu2
'http://archive.ubuntu.com/ubuntu/pool/main/libg/libgcrypt20/libgcrypt20_1.12.2.orig.tar.bz2' libgcrypt20_1.12.2.orig.tar.bz2 4441855 SHA512:dc1a4a6c00a0d84d90c8d71f4bd121b968c80df74137d6e8867f1f4cc014a539efb5238c1a1429d7cb95e493a40718fc19252edc592ffe0f43057b372896591c
'http://archive.ubuntu.com/ubuntu/pool/main/libg/libgcrypt20/libgcrypt20_1.12.2.orig.tar.bz2.asc' libgcrypt20_1.12.2.orig.tar.bz2.asc 265 SHA512:717f8ecb74f1260212af87f64e0c2ecf854ac4747569959b034ba729e6978be09c4bcc063ae39775e3b1f31c666fb9c7e98117a7f1a8fbfb12a6fcdf38afae92
'http://archive.ubuntu.com/ubuntu/pool/main/libg/libgcrypt20/libgcrypt20_1.12.2-1ubuntu2.debian.tar.xz' libgcrypt20_1.12.2-1ubuntu2.debian.tar.xz 70984 SHA512:efb583f45a4ece5968ba14faea66d1aa5ed76cf063f04fa1ac12915a7835d65f450b8e368d09e56dabce363e76c4ef6ecade5c646f39e47b8e2bc7964450c934
'http://archive.ubuntu.com/ubuntu/pool/main/libg/libgcrypt20/libgcrypt20_1.12.2-1ubuntu2.dsc' libgcrypt20_1.12.2-1ubuntu2.dsc 3069 SHA512:1da2a620cdc68e28758f322018b892aaf7ed5f25a4f3df5c477227167676fdac5ac437ca3e252c083ba0bab714bdee4ba0aed76a4f814f777adf522b308d0676
```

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
'http://archive.ubuntu.com/ubuntu/pool/main/libg/libgpg-error/libgpg-error_1.62-2.dsc' libgpg-error_1.62-2.dsc 2969 SHA512:44fe86b89fdbda864cd93013db180b46667ba6ded198d0b2073ded79c5f6ed054b4da3dee5b222fafff9871bfd98fd152f0f722380fcac3f2721d67a0fef74d3
'http://archive.ubuntu.com/ubuntu/pool/main/libg/libgpg-error/libgpg-error_1.62.orig.tar.bz2' libgpg-error_1.62.orig.tar.bz2 1144881 SHA512:4af42ce0f63883cb3ce235562d9a360ed71528473ff2ae6efddffe61ee4cbb7954c55909b4b770243971b9e3eef8eed363fcd326320a929b6fc447baa61375e4
'http://archive.ubuntu.com/ubuntu/pool/main/libg/libgpg-error/libgpg-error_1.62.orig.tar.bz2.asc' libgpg-error_1.62.orig.tar.bz2.asc 265 SHA512:596adbc52863e6197f59c2ad5d2d5dcecac83035c8e42f6e0a4426edf1d89e6835e54975940feccd4979b3262d42b7533fc56f55be286c47b74a62f69b8fd924
'http://archive.ubuntu.com/ubuntu/pool/main/libg/libgpg-error/libgpg-error_1.62-2.debian.tar.xz' libgpg-error_1.62-2.debian.tar.xz 20204 SHA512:0f1dad9250d89c7836e834f8107e8038635a402a88f54f321d6ec758a12e47b8ab49465dbc33bb457cb93a42a89a0797bc92ec7f3ddd293ae04a2f429458e599
```

### `dpkg` source package: `libheif=1.23.7-2`

Binary Packages:

- `libheif-plugin-aomdec:amd64=1.23.7-2`
- `libheif1:amd64=1.23.7-2`

Licenses: (parsed from: `/usr/share/doc/libheif-plugin-aomdec/copyright`, `/usr/share/doc/libheif1/copyright`)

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
'http://archive.ubuntu.com/ubuntu/pool/main/libh/libheif/libheif_1.23.7-2.dsc' libheif_1.23.7-2.dsc 3725 SHA512:de594e47719b402b04fb0ce0ae42f88eeb77981ad512e9327a920352413a3f7c33c7411233a809ff55d78140fa0d60efe6bf7fd85a083d07e733a4667d7f94a1
'http://archive.ubuntu.com/ubuntu/pool/main/libh/libheif/libheif_1.23.7.orig.tar.gz' libheif_1.23.7.orig.tar.gz 2439383 SHA512:953f2a59a426de6e2baf717801ee6248eb0713e22e1ccb5213ebd5fa199b1100f443a4e69ee19ff1eb9796ce4e5620a44e8762c03060649214105330df6ee62d
'http://archive.ubuntu.com/ubuntu/pool/main/libh/libheif/libheif_1.23.7-2.debian.tar.xz' libheif_1.23.7-2.debian.tar.xz 18264 SHA512:c9a831ea603c370b78bf88668bfdff20173ffec8a272d188e24a382d8e200cab1fde8d4e2e97c6c837602f5e7dbee20a71d96591f2b6a28ab646e331d97cffb3
```

### `dpkg` source package: `libice=2:1.1.1-1build1`

Binary Packages:

- `libice-dev:amd64=2:1.1.1-1build1`
- `libice6:amd64=2:1.1.1-1build1`

**WARNING:** unable to detect licenses! (package likely not compliant with DEP-5)  
If source is available (seen below), check the contents of `debian/copyright` within it.


Source:

```console
$ apt-get source -qq --print-uris libice=2:1.1.1-1build1
'http://archive.ubuntu.com/ubuntu/pool/main/libi/libice/libice_1.1.1.orig.tar.gz' libice_1.1.1.orig.tar.gz 489944 SHA512:e39fc7f76c19c4edc3e520b7cef16f9f65c4723f4d3603f7e664c54a5fe8fdd756f9a8bb2dc3b0ccf6646a8d1d202cba1cfa220e160b32e233a37c2cc7d13f1d
'http://archive.ubuntu.com/ubuntu/pool/main/libi/libice/libice_1.1.1-1build1.diff.gz' libice_1.1.1-1build1.diff.gz 7407 SHA512:d23aff3f69b2f8435bdf6f960777c0cae9e006ffe561683011ead538eb5b2a1f6fe42ec9d7f91fe06ea822ac4b609f817d1006bed045688d2c30636057060347
'http://archive.ubuntu.com/ubuntu/pool/main/libi/libice/libice_1.1.1-1build1.dsc' libice_1.1.1-1build1.dsc 2016 SHA512:1ef7154cfc349ddc73424d9c552e8d9fa879ace62ba21049e102c973bfa8a041162ac4490783c9ca242da7b3b19ca24c7e48cff86ce97fe26f41e777e6527492
```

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
'http://archive.ubuntu.com/ubuntu/pool/main/libi/libidn2/libidn2_2.3.8-5.dsc' libidn2_2.3.8-5.dsc 2814 SHA512:ee11124020133e31fcaadb82cdc184a7b1073aef933080ecef44f261926c60fa590db4724d0ce070e5e1c430f43b5f7ec3b2dff8710252717ce57ea66ba80247
'http://archive.ubuntu.com/ubuntu/pool/main/libi/libidn2/libidn2_2.3.8.orig.tar.gz' libidn2_2.3.8.orig.tar.gz 718637 SHA512:e3f4ec5113f531d2b1827a11d7292318fdc49032c013b0076911b075b0e879428db9b45fe137aa37bf9c60e672b6883c035f9f45b2b42625031534965d518bc1
'http://archive.ubuntu.com/ubuntu/pool/main/libi/libidn2/libidn2_2.3.8.orig.tar.gz.asc' libidn2_2.3.8.orig.tar.gz.asc 1223 SHA512:f5c7f1676018b1cd362e250dd8ad59150c34b11ede9a21dbaf6f2e88fa943c881db6e59bf3e9180567379173cb21c4c893d835db99f4ed9e94bd80f84fb8ee2c
'http://archive.ubuntu.com/ubuntu/pool/main/libi/libidn2/libidn2_2.3.8-5.debian.tar.xz' libidn2_2.3.8-5.debian.tar.xz 18168 SHA512:7ebe11d184bb0c74bdb9666edd4f5bcd34b916ce55373ee677be29820f71f946ddfebb6bb6fcd782e66638a47f9550c396b3b7c4895f204d915958136de76513
```

### `dpkg` source package: `libjpeg-turbo=1:3.1.3-4ubuntu2`

Binary Packages:

- `libjpeg-dev:amd64=1:3.1.3-4ubuntu2`
- `libjpeg-turbo-dev:amd64=1:3.1.3-4ubuntu2`
- `libjpeg8:amd64=1:3.1.3-4ubuntu2`

Licenses: (parsed from: `/usr/share/doc/libjpeg-dev/copyright`, `/usr/share/doc/libjpeg-turbo-dev/copyright`, `/usr/share/doc/libjpeg8/copyright`)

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
$ apt-get source -qq --print-uris libjpeg-turbo=1:3.1.3-4ubuntu2
'http://archive.ubuntu.com/ubuntu/pool/main/libj/libjpeg-turbo/libjpeg-turbo_3.1.3.orig.tar.gz' libjpeg-turbo_3.1.3.orig.tar.gz 2516606 SHA512:d95bf0689fb2862ad5ea9e902b73724098d911d9c312aa69157bec9de77f32e4d5ac7dfa105d844110cc66dbdb0336056ba7f96781fcbc848b72fd0661604d50
'http://archive.ubuntu.com/ubuntu/pool/main/libj/libjpeg-turbo/libjpeg-turbo_3.1.3-4ubuntu2.debian.tar.xz' libjpeg-turbo_3.1.3-4ubuntu2.debian.tar.xz 111436 SHA512:023ef2de9f33425959f5ab2e66b3b38cb36b8c29f5fe86e51e71ab96f2f84d91db2db38ad0f3363dfae217661a79f040f3be0a5a5a9c0567f297869f3d29e350
'http://archive.ubuntu.com/ubuntu/pool/main/libj/libjpeg-turbo/libjpeg-turbo_3.1.3-4ubuntu2.dsc' libjpeg-turbo_3.1.3-4ubuntu2.dsc 2589 SHA512:fc96eece669d6d981a6691e6020c34e6a57bbfd58fe93bc4fafb0189e1810a9b79e976423eaf0a8573bf0f35d4590afdab4714215270001d53907971a9150245
```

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
'http://archive.ubuntu.com/ubuntu/pool/main/libk/libksba/libksba_1.9.2-2.dsc' libksba_1.9.2-2.dsc 2548 SHA512:29f9caceededb07eef776d82b7e7206175d8d68a6f834888fb5a650837e1fb79c01ad63edfd8c36df2a94b3e23dd1be8d1d5b0957bd36caec4164876df07f2f6
'http://archive.ubuntu.com/ubuntu/pool/main/libk/libksba/libksba_1.9.2.orig.tar.bz2' libksba_1.9.2.orig.tar.bz2 768283 SHA512:ecc9211d590993033bcefa92be0e7f85081de89b23b032f70cee0ba92439580c7a1df0d79af1de08e7fdad6e38965b15f210159e304d31f3c8b46efbbab75dfb
'http://archive.ubuntu.com/ubuntu/pool/main/libk/libksba/libksba_1.9.2.orig.tar.bz2.asc' libksba_1.9.2.orig.tar.bz2.asc 464 SHA512:002b79f5d5f606e5a4553b63c0f79f1971913f63f9a949b1c1f9ff1ba4b62def613ec2a9ec13a224354b83013c5b4ebf98389310d241ffdd3e27aa721ab7937e
'http://archive.ubuntu.com/ubuntu/pool/main/libk/libksba/libksba_1.9.2-2.debian.tar.xz' libksba_1.9.2-2.debian.tar.xz 15636 SHA512:5c677223f51570e9b63bd1d6de62f13282abf23b5bbd69d33ab2048ad4492128edb4fc942e4dde53a0d934c96eac8f188694a9dd2147252b4648c81b35791cf0
```

### `dpkg` source package: `liblqr=0.4.2-2.2`

Binary Packages:

- `liblqr-1-0:amd64=0.4.2-2.2`
- `liblqr-1-0-dev:amd64=0.4.2-2.2`

Licenses: (parsed from: `/usr/share/doc/liblqr-1-0/copyright`, `/usr/share/doc/liblqr-1-0-dev/copyright`)

- `GPL-3`
- `GPLv3`
- `LGPL-3`

Source:

```console
$ apt-get source -qq --print-uris liblqr=0.4.2-2.2
'http://archive.ubuntu.com/ubuntu/pool/universe/libl/liblqr/liblqr_0.4.2-2.2.dsc' liblqr_0.4.2-2.2.dsc 1953 SHA512:30fa17af4256ed8c49bd2a89750500c8c8ffcf52b15573b598dc880e94f7145ce3f501b96485d540d6f1971065c53b2d76fca22180176414c719b6651934661d
'http://archive.ubuntu.com/ubuntu/pool/universe/libl/liblqr/liblqr_0.4.2.orig.tar.gz' liblqr_0.4.2.orig.tar.gz 439884 SHA512:acfa5868c41ea145092711e84d6c9eb62cb725b3d7531917b0d91b7d4af2a9912b18a96edc2594a826f09dabe0a0a82936ceea7d1f31301a23d558b1450d2547
'http://archive.ubuntu.com/ubuntu/pool/universe/libl/liblqr/liblqr_0.4.2-2.2.debian.tar.xz' liblqr_0.4.2-2.2.debian.tar.xz 5788 SHA512:d3388db0d00e34b5d638772f9925571a954e5648ba5000355cde35e37dfd058a665f2944960b2b155c2083c0e417e4bd3baeaf293a6941160c506a9137e23985
```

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
'http://archive.ubuntu.com/ubuntu/pool/main/libm/libmaxminddb/libmaxminddb_1.14.1-1.dsc' libmaxminddb_1.14.1-1.dsc 2235 SHA512:e83a5bb47c4b2873f7791af3e425c555d8b92392673bcde04ffc2687a56b2fbe303f9f47c680971585db4b03b7fa0f7ee8f4809540e7ed538acccae3834dd068
'http://archive.ubuntu.com/ubuntu/pool/main/libm/libmaxminddb/libmaxminddb_1.14.1.orig.tar.gz' libmaxminddb_1.14.1.orig.tar.gz 455402 SHA512:7faee3894492c4ef2a3cff39fbdd2e9c950093940313d7f1a11e5e37008b86ab2e055877c38105a0d0682fd679166042047f2233ab47c10c6c31d7057dd312d4
'http://archive.ubuntu.com/ubuntu/pool/main/libm/libmaxminddb/libmaxminddb_1.14.1-1.debian.tar.xz' libmaxminddb_1.14.1-1.debian.tar.xz 6920 SHA512:be32bc00b06ba0834234364200fd9a5471eee5d39559a8afc0088576e2a95e7a6daed6e4291660530c78c65771faa2c518fdffaf4b2cf8ab9acb8cb73a58f8be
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
'http://archive.ubuntu.com/ubuntu/pool/main/libp/libpng1.6/libpng1.6_1.6.59-1.dsc' libpng1.6_1.6.59-1.dsc 2557 SHA512:484090ee4e78f40134051e63c8b4e2e796bf18f0fe8b0ecf2c08d145a700b31969b8a9ec797541bec6efadbff53ff9866eeebb11058e5582e265d0382600377d
'http://archive.ubuntu.com/ubuntu/pool/main/libp/libpng1.6/libpng1.6_1.6.59.orig.tar.gz' libpng1.6_1.6.59.orig.tar.gz 1600400 SHA512:2d753e764846a0a75a10f2a00c6f4ae23d2ae37237c69d59d5e619da3f143d59f4ea9ce29c1fb39435df1cef77877c83b042a2275934c353a6603061da2d2dd9
'http://archive.ubuntu.com/ubuntu/pool/main/libp/libpng1.6/libpng1.6_1.6.59-1.debian.tar.xz' libpng1.6_1.6.59-1.debian.tar.xz 33460 SHA512:9fe86f135862e03e43fc379e55cf2dd8f2e3060a9d7cc1d6ad1f15e5b85df9bf9f0cb0f0a560d81870bec3782ea1b223bd3521a80354b79e8f0b887c9771d8c8
```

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
'http://archive.ubuntu.com/ubuntu/pool/main/libp/libpsl/libpsl_0.23.3-1.dsc' libpsl_0.23.3-1.dsc 2293 SHA512:3eccfa0831f597f184fff01fafe03226fe1daff7234ddf7ff853f6035930bd2a3ed687b0aaae14cde98da706fe09358baa26f62542d47aabb0fe690eaed492ea
'http://archive.ubuntu.com/ubuntu/pool/main/libp/libpsl/libpsl_0.23.3.orig.tar.xz' libpsl_0.23.3.orig.tar.xz 2238444 SHA512:dfde12f6c9538ad8b58c0d0f365c8a015f214d3c3c9a93721b36ba359ba9b197d366530e812b3e6434222ee35e292a12e64c81832432fcf9104ca3dcb031c243
'http://archive.ubuntu.com/ubuntu/pool/main/libp/libpsl/libpsl_0.23.3-1.debian.tar.xz' libpsl_0.23.3-1.debian.tar.xz 11440 SHA512:d6765078fa570aedcdfd3014c2660f29ae43b55c11d92748951a13706dc4f30a818192f43ebf04be48278eaed684ffd70eb1665ff20ea87b3a1a2d1d2504904b
```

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
'http://archive.ubuntu.com/ubuntu/pool/main/libr/libraw/libraw_0.22.3-2.dsc' libraw_0.22.3-2.dsc 2215 SHA512:99eb859c233c72484b6d86c2a293e692ac2ea582d1a1bed95e49ea214af7748f4c6c8ca55b72ecbdf8cc54af91b2641354a7c61a1a9cef8d209f25c4b5080d65
'http://archive.ubuntu.com/ubuntu/pool/main/libr/libraw/libraw_0.22.3.orig.tar.gz' libraw_0.22.3.orig.tar.gz 612784 SHA512:f9421875201d0d25b51ac91a797dbf97841367e452fc50ac4f3a5265e245b22241bf4dd154d2f54ec15511c26287612e2965ec53c00d5660301039ea3fc0b9ee
'http://archive.ubuntu.com/ubuntu/pool/main/libr/libraw/libraw_0.22.3-2.debian.tar.xz' libraw_0.22.3-2.debian.tar.xz 26164 SHA512:72d940d9624dc037ef552e63054caaf1e2f773cda7850e1b320728e4a4482e2323fa46cd8157c629df6e21b7d4eb03e032796426b9202285825b0d71e7df06de
```

### `dpkg` source package: `libseccomp=2.6.2-2ubuntu1`

Binary Packages:

- `libseccomp2:amd64=2.6.2-2ubuntu1`

Licenses: (parsed from: `/usr/share/doc/libseccomp2/copyright`)

- `LGPL-2.1`

Source:

```console
$ apt-get source -qq --print-uris libseccomp=2.6.2-2ubuntu1
'http://archive.ubuntu.com/ubuntu/pool/main/libs/libseccomp/libseccomp_2.6.2.orig.tar.gz' libseccomp_2.6.2.orig.tar.gz 660276 SHA512:fffad60003ba2e098d0a3e7df6bf194eaf38fd597b0711c02c9c52e5263f680a1effbc34e11d9b200691b60784e911fc08c21f0b478f964cc185e8a1c86f9bd8
'http://archive.ubuntu.com/ubuntu/pool/main/libs/libseccomp/libseccomp_2.6.2.orig.tar.gz.asc' libseccomp_2.6.2.orig.tar.gz.asc 833 SHA512:8c3605beed114c3d45f0cab4a9877287c40e397d1b6b7e7e7f7dc95a92c5faab3d4080aecb317602d1eb8f671b34573ed42be893243aee83f63f6ad360ce9ff9
'http://archive.ubuntu.com/ubuntu/pool/main/libs/libseccomp/libseccomp_2.6.2-2ubuntu1.debian.tar.xz' libseccomp_2.6.2-2ubuntu1.debian.tar.xz 26348 SHA512:6dcea5c4ba09d514af89d52238f5ce478ce7b61212dfdd04dbf20a216d365896469e75c6f57a8d474e3b0168437f7303c8d7cf51cc7857e81e96993359eb29a8
'http://archive.ubuntu.com/ubuntu/pool/main/libs/libseccomp/libseccomp_2.6.2-2ubuntu1.dsc' libseccomp_2.6.2-2ubuntu1.dsc 2766 SHA512:0e30f303fd958483d4fdfb73814ba9ec9628915d9b49ed12c0066a9599ff7a2b7c688f4bd56371273cb0e12240b34073c1ceaf8ea33007ee58470368c1414381
```

### `dpkg` source package: `libselinux=3.11-2.1build1`

Binary Packages:

- `libselinux-dev:amd64=3.11-2.1build1`
- `libselinux1:amd64=3.11-2.1build1`

Licenses: (parsed from: `/usr/share/doc/libselinux-dev/copyright`, `/usr/share/doc/libselinux1/copyright`)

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
'http://archive.ubuntu.com/ubuntu/pool/main/libs/libsepol/libsepol_3.12-1.dsc' libsepol_3.12-1.dsc 2139 SHA512:c81d9f6940a77b31439cbc21aad481eb4281f75127594a7dca99a287822fa44f4a1a6d71e71b4c4674c13677040b8b37d970fa4c6eb654619b53e81a0223ae73
'http://archive.ubuntu.com/ubuntu/pool/main/libs/libsepol/libsepol_3.12.orig.tar.gz' libsepol_3.12.orig.tar.gz 543486 SHA512:4e020b22ab31246af37ea53e4e2deb7dc2ef53865f7da33c5ac59e5a6e3fc35e8e553f031d4224a835a62aae5c6f70b1fb71f3b6a1de95472be8f30078223119
'http://archive.ubuntu.com/ubuntu/pool/main/libs/libsepol/libsepol_3.12-1.debian.tar.xz' libsepol_3.12-1.debian.tar.xz 21712 SHA512:23e3600f8e23564acef6248755b19269c00626b6fc5e5be2113123bf61ac4a25533a08a621f6fedaf8e9655344a2fd6ff348959cbf8fbb79bc35b87571a0b297
```

### `dpkg` source package: `libsm=2:1.2.6-1build1`

Binary Packages:

- `libsm-dev:amd64=2:1.2.6-1build1`
- `libsm6:amd64=2:1.2.6-1build1`

**WARNING:** unable to detect licenses! (package likely not compliant with DEP-5)  
If source is available (seen below), check the contents of `debian/copyright` within it.


Source:

```console
$ apt-get source -qq --print-uris libsm=2:1.2.6-1build1
'http://archive.ubuntu.com/ubuntu/pool/main/libs/libsm/libsm_1.2.6.orig.tar.gz' libsm_1.2.6.orig.tar.gz 467497 SHA512:316df49f1573ace0bccbfcdf2b1d22c91ec7a1ceb5b320d142fd33cca81e0e0582a0256764aef594f9b31ac5f63d8823dc04c8a6113019ec54ee26eb9323ded4
'http://archive.ubuntu.com/ubuntu/pool/main/libs/libsm/libsm_1.2.6.orig.tar.gz.asc' libsm_1.2.6.orig.tar.gz.asc 833 SHA512:b7a617bc09cdc9e4298576f014932165f6b3cc2dd3f96d35db92f46b7f93260705b37f501fbdefb5810eb8f64f64d9260c39cc5ad7660d226b292804798711ee
'http://archive.ubuntu.com/ubuntu/pool/main/libs/libsm/libsm_1.2.6-1build1.diff.gz' libsm_1.2.6-1build1.diff.gz 13398 SHA512:91da35c944e1bac99cf78fa935fbf6618ce2d5738e9181a4423a279ea5ce26f8b9b98b81985f21ee6e803d424b49887ef3dd265396f2f9d2661531019f7833db
'http://archive.ubuntu.com/ubuntu/pool/main/libs/libsm/libsm_1.2.6-1build1.dsc' libsm_1.2.6-1build1.dsc 2326 SHA512:6f74042e720c5f5266682b71e586652599e0c14080732e37dd58c7bcb686723cbc1ce9230ace07f64b366a1e747cc34575843c5fa79f509fd569e8986234a597
```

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
'http://archive.ubuntu.com/ubuntu/pool/main/libs/libssh2/libssh2_1.11.1-6.dsc' libssh2_1.11.1-6.dsc 2329 SHA512:cd5f7839951bcf939392ae80593a5fe30e5e5679978b86b638992cc313528c735a659a617b4e5602f72eaba35fe47981ddee09b04b6f0a5aa7b7b02257dfc086
'http://archive.ubuntu.com/ubuntu/pool/main/libs/libssh2/libssh2_1.11.1.orig.tar.gz' libssh2_1.11.1.orig.tar.gz 1093012 SHA512:8703636fc28f0b12c8171712f3d605e0466a5bb9ba06e136c3203548fc3408ab07defd71dc801d7009a337e1e02fd60e8933a2a526d5ef0ce53153058d201233
'http://archive.ubuntu.com/ubuntu/pool/main/libs/libssh2/libssh2_1.11.1.orig.tar.gz.asc' libssh2_1.11.1.orig.tar.gz.asc 488 SHA512:83e600ddd676013932297c4f3d2cf2e65b5308f7700d818b34f30d760c7495180e6d8dae70579c8bea95ea2d7ccb12fc42641e545e11ec4b6630a0e6b350b282
'http://archive.ubuntu.com/ubuntu/pool/main/libs/libssh2/libssh2_1.11.1-6.debian.tar.xz' libssh2_1.11.1-6.debian.tar.xz 21116 SHA512:4a35e4a114b17256703f26b0ced024d2839c2e47c46ebc9d1f41086021792aa77f23172e92f4d261fd220f26923fe431a508df58fd48b999f64626abf4fbadae
```

### `dpkg` source package: `libtasn1-6=4.21.0-2`

Binary Packages:

- `libtasn1-6:amd64=4.21.0-2`
- `libtasn1-6-dev:amd64=4.21.0-2`

Licenses: (parsed from: `/usr/share/doc/libtasn1-6/copyright`, `/usr/share/doc/libtasn1-6-dev/copyright`)

- `GFDL-1.3`
- `GPL-3`
- `LGPL`
- `LGPL-2.1`

Source:

```console
$ apt-get source -qq --print-uris libtasn1-6=4.21.0-2
'http://archive.ubuntu.com/ubuntu/pool/main/libt/libtasn1-6/libtasn1-6_4.21.0-2.dsc' libtasn1-6_4.21.0-2.dsc 2665 SHA512:d83f16d2fbc66bb6bfa26f17efa2f910a9e5e4db86c6fde245782806c6a3819c1b7210d3375a6adc9615549d0f0ddee3e0935fabd39df14bd8a70e2608412ad2
'http://archive.ubuntu.com/ubuntu/pool/main/libt/libtasn1-6/libtasn1-6_4.21.0.orig.tar.gz' libtasn1-6_4.21.0.orig.tar.gz 1816537 SHA512:6a581c4c072b168bf29a0dec7e59a9329a798e392b7d1033791d0e3166a5d1164e2a7065373a84018d500a01563657900c318b1fd437c227c3174b754f9998d3
'http://archive.ubuntu.com/ubuntu/pool/main/libt/libtasn1-6/libtasn1-6_4.21.0.orig.tar.gz.asc' libtasn1-6_4.21.0.orig.tar.gz.asc 1223 SHA512:2347e04e9214b295fd20490a237ae394f02cb26950a07456364311437c23324728fa9547f83ceba2ba829a5473c004e129cf72a891e50a2f4f96f16ee37a0bb9
'http://archive.ubuntu.com/ubuntu/pool/main/libt/libtasn1-6/libtasn1-6_4.21.0-2.debian.tar.xz' libtasn1-6_4.21.0-2.debian.tar.xz 19408 SHA512:4350fffbed87dae2a7919bf02857f2094a03a5f64555c04c0ff78819ac3899139f0fc8028ee2ffc9750d8488f37f8db68e5eb8a0e9d4bd36369da681fa942a44
```

### `dpkg` source package: `libtext-charwidth-perl=0.04-12build2`

Binary Packages:

- `libtext-charwidth-perl:amd64=0.04-12build2`

Licenses: (parsed from: `/usr/share/doc/libtext-charwidth-perl/copyright`)

- `Artistic`
- `GPL-1+`

Source:

```console
$ apt-get source -qq --print-uris libtext-charwidth-perl=0.04-12build2
'http://archive.ubuntu.com/ubuntu/pool/main/libt/libtext-charwidth-perl/libtext-charwidth-perl_0.04.orig.tar.bz2' libtext-charwidth-perl_0.04.orig.tar.bz2 8327 SHA512:37e47e23557a14fac3d1471017a2a9b637fa2c8a0b11d3feedfa40a2f2fdf48dbb7f1d9d855f5e56733e3da09436fd7e73360b105aa24194f31aabd8e87dddb4
'http://archive.ubuntu.com/ubuntu/pool/main/libt/libtext-charwidth-perl/libtext-charwidth-perl_0.04-12build2.debian.tar.xz' libtext-charwidth-perl_0.04-12build2.debian.tar.xz 3196 SHA512:fdac00240be1a2c59e41f97504f0afe7b6cfb6921cd5fe79bd3540f1a319f9417e447e2037c1c20ea906d55ae7823d5f215c27301506cabc614dacd922595c43
'http://archive.ubuntu.com/ubuntu/pool/main/libt/libtext-charwidth-perl/libtext-charwidth-perl_0.04-12build2.dsc' libtext-charwidth-perl_0.04-12build2.dsc 2187 SHA512:9c086aa43abdc46a63edde24fcc1c81cfa77fb1f2e05754a83a5bc1efba769d883abc3350e192d55aef4a80ad404da899ee8dfc4cfc5a8b5e0d5af1ea3f98bf0
```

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
'http://archive.ubuntu.com/ubuntu/pool/main/libt/libtext-wrapi18n-perl/libtext-wrapi18n-perl_0.06-11.dsc' libtext-wrapi18n-perl_0.06-11.dsc 2456 SHA512:5f313488f0aae6c097b617e3030f681c483ccd27c0cfb0708a71faec33afd28d4f268350ef42b0732db58c254cac50ae4ea72490f4f3cf7f014106169f46277a
'http://archive.ubuntu.com/ubuntu/pool/main/libt/libtext-wrapi18n-perl/libtext-wrapi18n-perl_0.06.orig.tar.gz' libtext-wrapi18n-perl_0.06.orig.tar.gz 3797 SHA512:08b26bae38eea906ced417f88b494862e5485fe8d8ddf8bc69582b57d3d427393ba6bec9320e79541ccd7d63b20c6c7e5194ccd649cf79ef7caf9892c757ad96
'http://archive.ubuntu.com/ubuntu/pool/main/libt/libtext-wrapi18n-perl/libtext-wrapi18n-perl_0.06-11.debian.tar.xz' libtext-wrapi18n-perl_0.06-11.debian.tar.xz 3556 SHA512:4b9bfdf5aba74f5ae7b9044cc8d9923bfac3ede94272a174e9f4dc91e5002570fe54d9539b3c2079ca9170e84dc7984e62fced272b6886030be18e4c118ec2ca
```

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
'http://archive.ubuntu.com/ubuntu/pool/main/libt/libthai/libthai_0.1.30-3.dsc' libthai_0.1.30-3.dsc 2302 SHA512:4dc95059c48df47ff57a6f01d09db79689a7fdc607a01e70ccaa75c2555b1a1e4985a057be3232fd872d0f9fa4bc9bd7f0b8cab3d805a6d38c675600c8cada58
'http://archive.ubuntu.com/ubuntu/pool/main/libt/libthai/libthai_0.1.30.orig.tar.xz' libthai_0.1.30.orig.tar.xz 436044 SHA512:c84d575b6855d54b1ea1d9878a94153ba7807cc736f7bf01327d17a6444c6fd4b18deae2ab5a2612847892c9d94ed4ceb54fbf25244aa6eb88a3605260ad328e
'http://archive.ubuntu.com/ubuntu/pool/main/libt/libthai/libthai_0.1.30-3.debian.tar.xz' libthai_0.1.30-3.debian.tar.xz 12788 SHA512:6c24d5897a044cf9252753ddd52f9f3ee84dbcaff02513e59df68406c9677ca6ccf85c45049004a53295ce676abd42a2a218af7bdb138fa515beb728a547c6cb
```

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
'http://archive.ubuntu.com/ubuntu/pool/main/libt/libtool/libtool_2.6.2-3.dsc' libtool_2.6.2-3.dsc 2524 SHA512:9d2d68d110afc113d5a40935840ba9e208d54d43bd14132b14dd3a0d1f97bc68157fe560205d6c58d804f3b082ea5efecc435caa9bf60be91f57205e8cd57eaa
'http://archive.ubuntu.com/ubuntu/pool/main/libt/libtool/libtool_2.6.2.orig.tar.xz' libtool_2.6.2.orig.tar.xz 1107468 SHA512:a589d898da3de16280bfb31cabc7fb38393ddab6eaccab6ae8288a5f5856c4bbdd9bc23bac61efb6bbf319baeb48e523d64ea9120e2c2d304857d81bbab164ed
'http://archive.ubuntu.com/ubuntu/pool/main/libt/libtool/libtool_2.6.2.orig.tar.xz.asc' libtool_2.6.2.orig.tar.xz.asc 833 SHA512:9a7d70dd5a3316286e99e2b7b6db48fcafe33b783a023177df9c9796c6056700ff0cf563bcfe59eaaf196e61b29553e58b7def89086f08c9a205a5fa8478e2b2
'http://archive.ubuntu.com/ubuntu/pool/main/libt/libtool/libtool_2.6.2-3.debian.tar.xz' libtool_2.6.2-3.debian.tar.xz 28272 SHA512:ca738bcc0abbbd8d783e89467bd26db34f107a4dfc6830fd5a9136571ebb029ef329f5e4aaae168477d00e74b75bc842d174387a5abb9f1f54a5fce833e0740d
```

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
'http://archive.ubuntu.com/ubuntu/pool/main/libu/libunistring/libunistring_1.4.2-1.dsc' libunistring_1.4.2-1.dsc 2598 SHA512:dd752119aaf023de6f7dc015959be27019ab0a4c21e3773def9baa17c708f8d6fdd8918511a96908d074d6749580dd2d18d7b0a0bbb78ee48cbb5f93175e47fe
'http://archive.ubuntu.com/ubuntu/pool/main/libu/libunistring/libunistring_1.4.2.orig.tar.xz' libunistring_1.4.2.orig.tar.xz 2786084 SHA512:0215f7f40f426227eca5174140654a3fa43ac1520eeb212c2ba08043470f905687b2703afdda12e9635359a6187643900136b6bb11b422bd7567d17ca71b555f
'http://archive.ubuntu.com/ubuntu/pool/main/libu/libunistring/libunistring_1.4.2.orig.tar.xz.asc' libunistring_1.4.2.orig.tar.xz.asc 228 SHA512:cc74f2e6388c589955646a101dfd6773c4c3fba846595dbbc6c48ae3578921345a17545961f3c46487dc30e631888b5be39f775cb2ab4c2691bfb7f5d5379044
'http://archive.ubuntu.com/ubuntu/pool/main/libu/libunistring/libunistring_1.4.2-1.debian.tar.xz' libunistring_1.4.2-1.debian.tar.xz 26820 SHA512:5b17e5a9370cefb51df3eb7a5d7fd98334abb4874b0914b942f2fc47ba2f70d1c6f23161d6d915dfa478cb4e80eea36dcc0ebfd8d5b3cdc59f52d9f8ecd19f15
```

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
'http://archive.ubuntu.com/ubuntu/pool/main/libw/libwebp/libwebp_1.6.0-0.1.dsc' libwebp_1.6.0-0.1.dsc 2865 SHA512:e9d435727d46805f80496cdd8033e31752acccc9ba5d27390f282cd577b4e2deeb923f34c5bdfa0d2c040e6a8f5fd660a349d3fdc42bcfea1aaacbcb83428c5a
'http://archive.ubuntu.com/ubuntu/pool/main/libw/libwebp/libwebp_1.6.0.orig.tar.gz' libwebp_1.6.0.orig.tar.gz 4296070 SHA512:5c159d9760efcb92749092536daada22c0a73c20926c76097a5f0448ddbf874cf761324ca97925ca5f578b30477564b2b072b47667e504673797128b31cafcbf
'http://archive.ubuntu.com/ubuntu/pool/main/libw/libwebp/libwebp_1.6.0.orig.tar.gz.asc' libwebp_1.6.0.orig.tar.gz.asc 833 SHA512:1d97b7c12a6550b1f915b1e0cceeff5912a772e272a638e4ca3118e5f8393e471c4bb1f668ee8c88d9fabb016b75a4fd06517fc2db52fbd5d239c4db2dc35cde
'http://archive.ubuntu.com/ubuntu/pool/main/libw/libwebp/libwebp_1.6.0-0.1.debian.tar.xz' libwebp_1.6.0-0.1.debian.tar.xz 11168 SHA512:0ced6af272c94b459a6f598d547570ec5b72eeb87858ef0ab37025df53c6c25c66531b996b08dacfd73a820e87e1db057e25d99b1daff3d07428d0d6eb154192
```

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
'http://archive.ubuntu.com/ubuntu/pool/main/libw/libwmf/libwmf_0.2.17-1.dsc' libwmf_0.2.17-1.dsc 2365 SHA512:2265fc452561d4ea7f1214705248f3b8e4479638a4cde3753025b56a004ce9fac11ddb30033fccd888c3dc8e392ba4595ca6322f97298301cb3804057ff4c050
'http://archive.ubuntu.com/ubuntu/pool/main/libw/libwmf/libwmf_0.2.17.orig.tar.gz' libwmf_0.2.17.orig.tar.gz 2698410 SHA512:02e3ddfa7a72de13957b9d181048f62b33c58b99bbbb2a3955f8f5590b5910a16e5abee10c7784feb87bc8325927aa1d4f1dac87be3716d4d1e77cc5e90ee463
'http://archive.ubuntu.com/ubuntu/pool/main/libw/libwmf/libwmf_0.2.17-1.debian.tar.xz' libwmf_0.2.17-1.debian.tar.xz 15332 SHA512:8e352f2d76d08dfbdb83490f990ec9bb897a1255c8b6588e1834f21e7014298aa252669d6a9dc7a8d38eadbb20526a6840d084b4e131658916e282266bc15b38
```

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
'http://archive.ubuntu.com/ubuntu/pool/main/libx/libx11/libx11_1.8.14-1.dsc' libx11_1.8.14-1.dsc 2243 SHA512:f14b9e4a80b4def7298a9b35c115bf6ca3bf2a8aab3c4b187c89d64a02e1df957f2415ff2d5be2bd023fbf7239da4392e64cc014772b3823f91aaf6e10eff75e
'http://archive.ubuntu.com/ubuntu/pool/main/libx/libx11/libx11_1.8.14.orig.tar.gz' libx11_1.8.14.orig.tar.gz 3223041 SHA512:3c09aee8716a3ed44d8ab7afb4ed2daee84dd938b82f048550029ff728dd5f0077cfc74d5a37ff0e01d8e7ad1ae88e1e1a03579cedddc19e427194841f764860
'http://archive.ubuntu.com/ubuntu/pool/main/libx/libx11/libx11_1.8.14-1.diff.gz' libx11_1.8.14-1.diff.gz 77209 SHA512:2b0de3b1751b892ead3bccbaf33816af1ca15c42b5ac16f5ee828122577ba0de79558eb5d565e3c58e967edd38cab47ff23d76ef5df9f182d42cc6066108977c
```

### `dpkg` source package: `libxau=1:1.0.11-1build2`

Binary Packages:

- `libxau-dev:amd64=1:1.0.11-1build2`
- `libxau6:amd64=1:1.0.11-1build2`

**WARNING:** unable to detect licenses! (package likely not compliant with DEP-5)  
If source is available (seen below), check the contents of `debian/copyright` within it.


Source:

```console
$ apt-get source -qq --print-uris libxau=1:1.0.11-1build2
'http://archive.ubuntu.com/ubuntu/pool/main/libx/libxau/libxau_1.0.11.orig.tar.gz' libxau_1.0.11.orig.tar.gz 404973 SHA512:315625ae6657e817c09c83da53029488bd5140bc1048eef1072b12958457fdec6c41f79b190cf10885559d2e4c7d47110cd08369b438ca47749790c51edd8492
'http://archive.ubuntu.com/ubuntu/pool/main/libx/libxau/libxau_1.0.11.orig.tar.gz.asc' libxau_1.0.11.orig.tar.gz.asc 358 SHA512:97e4425f90e720800cf91f45cf3dcb92b88017cba0db6fa4e39978ad8871b7312a048f4b51622176488edfb5b620ba0d6f0ffd087f0b177f9abfe3d8854fab30
'http://archive.ubuntu.com/ubuntu/pool/main/libx/libxau/libxau_1.0.11-1build2.diff.gz' libxau_1.0.11-1build2.diff.gz 22840 SHA512:2084201315eabcc07672ee0d46ca89034f76e157aad0763b0bb01b10ee5fb2b52e6ed1c9f57d4dd7d037d6c45f9249ce93b8117a763617e83ee187965b8c84f7
'http://archive.ubuntu.com/ubuntu/pool/main/libx/libxau/libxau_1.0.11-1build2.dsc' libxau_1.0.11-1build2.dsc 2208 SHA512:29aadc79e789fb71f89c5335bd19b99311b1c9f63354ec8a67b4ed8155b01f34412a57cc3599b0d56eb5b436f6779af5c2186a28ab44a97fc0aa8b06e186b507
```

### `dpkg` source package: `libxcb=1.17.0-2ubuntu1`

Binary Packages:

- `libxcb-render0:amd64=1.17.0-2ubuntu1`
- `libxcb-shm0:amd64=1.17.0-2ubuntu1`
- `libxcb1:amd64=1.17.0-2ubuntu1`
- `libxcb1-dev:amd64=1.17.0-2ubuntu1`

**WARNING:** unable to detect licenses! (package likely not compliant with DEP-5)  
If source is available (seen below), check the contents of `debian/copyright` within it.


Source:

```console
$ apt-get source -qq --print-uris libxcb=1.17.0-2ubuntu1
'http://archive.ubuntu.com/ubuntu/pool/main/libx/libxcb/libxcb_1.17.0.orig.tar.gz' libxcb_1.17.0.orig.tar.gz 661593 SHA512:58624a33d39371a7ff58368ed5a09c1c31bea3abd040173db1d41018de4208bc52d2fb8cfd7382ff34d01b98d01a3e314a71a808533880564cd51cd96624a7bb
'http://archive.ubuntu.com/ubuntu/pool/main/libx/libxcb/libxcb_1.17.0-2ubuntu1.diff.gz' libxcb_1.17.0-2ubuntu1.diff.gz 28420 SHA512:fbb3b8d42de598e210c083e6655a7c7ae827ec16be508e2f45a6662f2fd7c23455b485501199b168ebb874a97211748fb3dffcd5193747ab5e0efe37f1803ce6
'http://archive.ubuntu.com/ubuntu/pool/main/libx/libxcb/libxcb_1.17.0-2ubuntu1.dsc' libxcb_1.17.0-2ubuntu1.dsc 5425 SHA512:827e6431f4bd4301b15d5a080abc5a2f83d603586b3305dafcad17f29b45d0d5ee22e145be20d8e38840b4e6a0501d2504d348abe8872d7be5d2035a4cc3804a
```

### `dpkg` source package: `libxcrypt=1:4.5.2+20251210-1`

Binary Packages:

- `libcrypt-dev:amd64=1:4.5.2+20251210-1`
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

### `dpkg` source package: `libxdmcp=1:1.1.5-2`

Binary Packages:

- `libxdmcp-dev:amd64=1:1.1.5-2`
- `libxdmcp6:amd64=1:1.1.5-2`

Licenses: (parsed from: `/usr/share/doc/libxdmcp-dev/copyright`, `/usr/share/doc/libxdmcp6/copyright`)

- `OpenGroup-MIT`

Source:

```console
$ apt-get source -qq --print-uris libxdmcp=1:1.1.5-2
'http://archive.ubuntu.com/ubuntu/pool/main/libx/libxdmcp/libxdmcp_1.1.5-2.dsc' libxdmcp_1.1.5-2.dsc 2269 SHA512:6e7ee900e8636a82589087d372ae48d11ca608307fd42a97d4354d11cdf73eced939b0bc4f11922b08996b005f12c68f7e63836920e61848bfce3eae74163d64
'http://archive.ubuntu.com/ubuntu/pool/main/libx/libxdmcp/libxdmcp_1.1.5.orig.tar.gz' libxdmcp_1.1.5.orig.tar.gz 442597 SHA512:400add8f47c28fe9cb80d6159a7268e7f5029d13a6219f3e07087455d99f807aa5b372242be9c14fbb7164b3c8180b8dc5edfeb620412bcbee246162f53c61d3
'http://archive.ubuntu.com/ubuntu/pool/main/libx/libxdmcp/libxdmcp_1.1.5.orig.tar.gz.asc' libxdmcp_1.1.5.orig.tar.gz.asc 833 SHA512:e44c62904e5680ede9c3188c2fcf8e453c09d5f89e2958be34196e6f1130177f2e7bbd324337b5ee1902817c09357be0144dd91c2b6fd4e943edebe532c5193c
'http://archive.ubuntu.com/ubuntu/pool/main/libx/libxdmcp/libxdmcp_1.1.5-2.diff.gz' libxdmcp_1.1.5-2.diff.gz 10201 SHA512:ee0b681b8333842665b248757caa26e765ca8dc687bff6bc4b52bc0e4374cfed0fd2596b6d4ec821c59137aa17196cd25b34a5c84a8a9fa187efba2362d6078b
```

### `dpkg` source package: `libxext=2:1.3.4-1build3`

Binary Packages:

- `libxext-dev:amd64=2:1.3.4-1build3`
- `libxext6:amd64=2:1.3.4-1build3`

**WARNING:** unable to detect licenses! (package likely not compliant with DEP-5)  
If source is available (seen below), check the contents of `debian/copyright` within it.


Source:

```console
$ apt-get source -qq --print-uris libxext=2:1.3.4-1build3
'http://archive.ubuntu.com/ubuntu/pool/main/libx/libxext/libxext_1.3.4.orig.tar.gz' libxext_1.3.4.orig.tar.gz 494434 SHA512:4eebd639fd57cb9b84a1e17e368f82fbf3d9f021eef5ad3fe31dd128500db57862a82c1e0d214d447cb7641b2be3fd7e949ee1196f2a482793c6628fb1e5cd70
'http://archive.ubuntu.com/ubuntu/pool/main/libx/libxext/libxext_1.3.4-1build3.diff.gz' libxext_1.3.4-1build3.diff.gz 12746 SHA512:4919396ef6da409a3941abd772f3bb6839897c96cde3c55b488d09332a2f08a9044d9fcaa1b34087f25acb4e4826d0a6b578d6aad67cdeb9f6347927a64c0fc7
'http://archive.ubuntu.com/ubuntu/pool/main/libx/libxext/libxext_1.3.4-1build3.dsc' libxext_1.3.4-1build3.dsc 2221 SHA512:43d31f2d3bf3e9935014f332d801e6940ae1e439a7d7a951112716688cb1a9602e2dab3a818b57ada0bd476ce4d4d00e7384665444799cddd9a41c068b8375ed
```

### `dpkg` source package: `libxml2=2.15.4+dfsg-1build1`

Binary Packages:

- `libxml2-16:amd64=2.15.4+dfsg-1build1`
- `libxml2-dev:amd64=2.15.4+dfsg-1build1`

Licenses: (parsed from: `/usr/share/doc/libxml2-16/copyright`, `/usr/share/doc/libxml2-dev/copyright`)

- `ISC`
- `MIT-1`

Source:

```console
$ apt-get source -qq --print-uris libxml2=2.15.4+dfsg-1build1
'http://archive.ubuntu.com/ubuntu/pool/main/libx/libxml2/libxml2_2.15.4%2bdfsg.orig.tar.xz' libxml2_2.15.4+dfsg.orig.tar.xz 2367580 SHA512:d9a715e7306017d10034c009bb16fdbc17e91287c4d57b56ae2796c6d9484e9b67bfdf1c01d494089fc27ad7b947bc404ac0e5d70b43ca1231b44c2d9e64f346
'http://archive.ubuntu.com/ubuntu/pool/main/libx/libxml2/libxml2_2.15.4%2bdfsg-1build1.debian.tar.xz' libxml2_2.15.4+dfsg-1build1.debian.tar.xz 36472 SHA512:ff0915cdd9c509922f5ba1e14d5b6e509ddd5d46329c304b969403ba64ae8c566e81b196fee3c1cd8176e1a2fbb1a601f7bd5a445fa476c0196ba93faab51f20
'http://archive.ubuntu.com/ubuntu/pool/main/libx/libxml2/libxml2_2.15.4%2bdfsg-1build1.dsc' libxml2_2.15.4+dfsg-1build1.dsc 3126 SHA512:39a2ed56d2c45bb3dec438d0dece665aa4e275b8dfed3bc8f11fadec881a7874548fcf3dc04e518964779620a21e78e73d0940e7f6bcaadae0d25b1d0635314f
```

### `dpkg` source package: `libxrender=1:0.9.13-1`

Binary Packages:

- `libxrender1:amd64=1:0.9.13-1`

**WARNING:** unable to detect licenses! (package likely not compliant with DEP-5)  
If source is available (seen below), check the contents of `debian/copyright` within it.


Source:

```console
$ apt-get source -qq --print-uris libxrender=1:0.9.13-1
'http://archive.ubuntu.com/ubuntu/pool/main/libx/libxrender/libxrender_0.9.13-1.dsc' libxrender_0.9.13-1.dsc 2002 SHA512:301da9cb73abd0e78a0f5c21835367e123aeea8e0077b81249dea8d5c02c89310a03e5b3962bb8bb392e11e834b210fe565bed77be4acd226153e465b32881db
'http://archive.ubuntu.com/ubuntu/pool/main/libx/libxrender/libxrender_0.9.13.orig.tar.gz' libxrender_0.9.13.orig.tar.gz 460608 SHA512:13a1e6632a7f67adbbc3d2ddf6cdee89d56889e41f102fc465fa85ce40a89136088811cfa84abeb906ac361dfe8c9df6358fbf276acc47b83405a88968a480f8
'http://archive.ubuntu.com/ubuntu/pool/main/libx/libxrender/libxrender_0.9.13-1.diff.gz' libxrender_0.9.13-1.diff.gz 26505 SHA512:4aec3b65b9daab1e5543de41b03ed7d60552003ae014643137c90f653adc95c8cfe8197259dcf9e569afd2b469627c3331de8a8ca8b42499f78b78838eef6d44
```

### `dpkg` source package: `libxslt=1.1.45-0.1`

Binary Packages:

- `libxslt1-dev:amd64=1.1.45-0.1`
- `libxslt1.1:amd64=1.1.45-0.1`

**WARNING:** unable to detect licenses! (package likely not compliant with DEP-5)  
If source is available (seen below), check the contents of `debian/copyright` within it.


Source:

```console
$ apt-get source -qq --print-uris libxslt=1.1.45-0.1
'http://archive.ubuntu.com/ubuntu/pool/main/libx/libxslt/libxslt_1.1.45-0.1.dsc' libxslt_1.1.45-0.1.dsc 2181 SHA512:bac9f532d885ef4101aaaf15ee0ce0cd166e5e6283ac5cb52173354e220b807e845b55927205ceeaec5ea68849a84fe0d2405b4e391738185a3ba4f950f9afdb
'http://archive.ubuntu.com/ubuntu/pool/main/libx/libxslt/libxslt_1.1.45.orig.tar.xz' libxslt_1.1.45.orig.tar.xz 1519992 SHA512:8f0608aad7250ccfe62808169d464a1641535b41a73b4fbbc1eeec9c9e785bbd8f4860d571eb567ee1e7abbd89ac3d707a5f3e3a9e836ecaf38155793ce47d78
'http://archive.ubuntu.com/ubuntu/pool/main/libx/libxslt/libxslt_1.1.45-0.1.debian.tar.xz' libxslt_1.1.45-0.1.debian.tar.xz 26428 SHA512:8390e67c46f90db424ef252cbe058bdc7bbadb5fdd7bece316f308f5c3130638e24fa63c5efd2d9a9849072bf784580efb14dce74eaa3c28d7552abceee8a53f
```

### `dpkg` source package: `libxt=1:1.2.1-1.3build1`

Binary Packages:

- `libxt-dev:amd64=1:1.2.1-1.3build1`
- `libxt6t64:amd64=1:1.2.1-1.3build1`

**WARNING:** unable to detect licenses! (package likely not compliant with DEP-5)  
If source is available (seen below), check the contents of `debian/copyright` within it.


Source:

```console
$ apt-get source -qq --print-uris libxt=1:1.2.1-1.3build1
'http://archive.ubuntu.com/ubuntu/pool/main/libx/libxt/libxt_1.2.1.orig.tar.gz' libxt_1.2.1.orig.tar.gz 1024473 SHA512:73c2fd8a6590ab5ee93cf646e4f41fb71d424961ecbf9bc13c68abdf539c63ab0c59a4d3b22195ba21859523f4cf0e937648424532794a1350a5891061096503
'http://archive.ubuntu.com/ubuntu/pool/main/libx/libxt/libxt_1.2.1.orig.tar.gz.asc' libxt_1.2.1.orig.tar.gz.asc 358 SHA512:135e01b8a79beac9530087dee1a5458c359b4f1ae8346e2502f72f4fc24be400477fda90944315c585e3416e80cb74d1a140d5dfec81e854a4996199a8b221dc
'http://archive.ubuntu.com/ubuntu/pool/main/libx/libxt/libxt_1.2.1-1.3build1.diff.gz' libxt_1.2.1-1.3build1.diff.gz 46528 SHA512:655250528961eed8992a9da2bc1e1f1476e876a68859680df1418bb9b758e5c7959b7be7b955aa3ee940a413ac723f2cd7cfaa5d633392e917e7931bf9b36eee
'http://archive.ubuntu.com/ubuntu/pool/main/libx/libxt/libxt_1.2.1-1.3build1.dsc' libxt_1.2.1-1.3build1.dsc 2383 SHA512:2622d3f65cce40bbd92c31ffdf36961be4a36c66428e35a6a4c66bdaa0713c1cbd210ed8fce5ba60fc4fb3cbe1d66f3e24379f749db75b591c30b080db4c1e56
```

### `dpkg` source package: `libyaml=0.2.5-2build3`

Binary Packages:

- `libyaml-0-2:amd64=0.2.5-2build3`
- `libyaml-dev:amd64=0.2.5-2build3`

Licenses: (parsed from: `/usr/share/doc/libyaml-0-2/copyright`, `/usr/share/doc/libyaml-dev/copyright`)

- `Expat`
- `permissive`

**WARNING:** unable to find source (`apt-get source` failed or returned no results)!  
This is *usually* due to a new package version being released and the old version being removed.


### `dpkg` source package: `libzstd=1.5.7+dfsg-4`

Binary Packages:

- `libzstd-dev:amd64=1.5.7+dfsg-4`
- `libzstd1:amd64=1.5.7+dfsg-4`

Licenses: (parsed from: `/usr/share/doc/libzstd-dev/copyright`, `/usr/share/doc/libzstd1/copyright`)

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

### `dpkg` source package: `linux=7.3.0-9.9`

Binary Packages:

- `linux-libc-dev:amd64=7.3.0-9.9`

Licenses: (parsed from: `/usr/share/doc/linux-libc-dev/copyright`)

- `GPL-2`

Source:

```console
$ apt-get source -qq --print-uris linux=7.3.0-9.9
'http://archive.ubuntu.com/ubuntu/pool/main/l/linux/linux_7.3.0-9.9.tar.gz' linux_7.3.0-9.9.tar.gz 273362426 SHA512:43ff2f4ab42890a235643c08bb65da7ba737caca82058bd367dc5dec0be10f06ee9fc4f23acb7a1e622ac1e3f20e7b5de88c38ec7271df4bd9bcf3ae7956a7c3
'http://archive.ubuntu.com/ubuntu/pool/main/l/linux/linux_7.3.0-9.9.dsc' linux_7.3.0-9.9.dsc 7588 SHA512:300eb6128b4c9cee45e134c030b8e3c59cdc0999943dac22af07fbb13ea80bfffc50feb8bd2cfef8799af10c8d4490016ed8240fc249dd18eb92bee33dcc126d
```

### `dpkg` source package: `lto-disabled-list=84`

Binary Packages:

- `lto-disabled-list=84`

Licenses: (parsed from: `/usr/share/doc/lto-disabled-list/copyright`)

- `GPL-2`
- `GPL-2+`

Source:

```console
$ apt-get source -qq --print-uris lto-disabled-list=84
'http://archive.ubuntu.com/ubuntu/pool/main/l/lto-disabled-list/lto-disabled-list_84.tar.xz' lto-disabled-list_84.tar.xz 14796 SHA512:c6503bffe547cb0d8a58df361074e95b66020dd6325ee094501e07cca49bec7516fdeed851b50ae110f06ac3af93c0b24254771a183b37c2cd961acfa480466d
'http://archive.ubuntu.com/ubuntu/pool/main/l/lto-disabled-list/lto-disabled-list_84.dsc' lto-disabled-list_84.dsc 1441 SHA512:6ef8aa5bffad47fed0572bda97b27539e621af96fb63a2a47ffe2043fa9a9ebefc756e79a55a6a84f811d11bf19d67f7097f4506af9c72ed8966e77cd6be3b50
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

### `dpkg` source package: `m4=1.4.21-1`

Binary Packages:

- `m4=1.4.21-1`

Licenses: (parsed from: `/usr/share/doc/m4/copyright`)

- `GFDL`
- `GPL`

Source:

```console
$ apt-get source -qq --print-uris m4=1.4.21-1
'http://archive.ubuntu.com/ubuntu/pool/main/m/m4/m4_1.4.21-1.dsc' m4_1.4.21-1.dsc 1783 SHA512:100cd6a459d97844e59b35ddc216fc320374bd838984e5e7e98783570953984186ceeb5a545534be76f5c515d8edc848a13b57cc68aa89552bf76819d2e178bf
'http://archive.ubuntu.com/ubuntu/pool/main/m/m4/m4_1.4.21.orig.tar.xz' m4_1.4.21.orig.tar.xz 2080016 SHA512:efe5ec212f6431129a79667f098b2efe2e824122112f73a675deccb9c0d8c9b0bc9e3bf50c9cd5c0b894dc0af1b3f02253e5e67893fb9548a6a9d3bed7c829f7
'http://archive.ubuntu.com/ubuntu/pool/main/m/m4/m4_1.4.21.orig.tar.xz.asc' m4_1.4.21.orig.tar.xz.asc 488 SHA512:033c1481a1629bcc6ae1cb3437630b00a6b04a4f1aecc26db33b475aff088d50aa7dd15f053cad5a7014ce1b197e8533b8fc5f8f555a952ddb334a9d6e1af059
'http://archive.ubuntu.com/ubuntu/pool/main/m/m4/m4_1.4.21-1.debian.tar.xz' m4_1.4.21-1.debian.tar.xz 17296 SHA512:c8bc8ad5377917aa65f8d5c6debd33a505612d9cef9199302d8b1c65b6b45e6952ff284dcc0122ca84437ea731be744c13fe5dc06950dacba1e3ad5a78ac01c7
```

### `dpkg` source package: `make-dfsg=4.4.1-3`

Binary Packages:

- `make=4.4.1-3`

Licenses: (parsed from: `/usr/share/doc/make/copyright`)

- `GPL-3`
- `GPL-3+`

Source:

```console
$ apt-get source -qq --print-uris make-dfsg=4.4.1-3
'http://archive.ubuntu.com/ubuntu/pool/main/m/make-dfsg/make-dfsg_4.4.1-3.dsc' make-dfsg_4.4.1-3.dsc 1976 SHA512:38bdcdebb057ef98a07a7de65a76f2f5780f70fad4dc99835fb0a6ab001c68c30e54d831f64247802885aaa06db3fd2ae3b58fe950bc0804510d5413511f90fd
'http://archive.ubuntu.com/ubuntu/pool/main/m/make-dfsg/make-dfsg_4.4.1.orig.tar.xz' make-dfsg_4.4.1.orig.tar.xz 1125180 SHA512:7efa533e7c85e0f394d2a9c422c1cf854f304871f0c692ff74eac18597fa53d1a79b41ba1c56b88d8c79f2e6dfb8c3c3ba8640af15756f455167d62e7ed7b04c
'http://archive.ubuntu.com/ubuntu/pool/main/m/make-dfsg/make-dfsg_4.4.1-3.debian.tar.xz' make-dfsg_4.4.1-3.debian.tar.xz 44236 SHA512:7236506f2d13ad33ca2eb3a078243eba2b707cc1a75f5a42252f0e1219e5dad708e37bcf0dcd3b1f5c3620e7c2e678b717a87533a7d715d6da9a12df15b758e2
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

### `dpkg` source package: `media-types=14.0.0build1`

Binary Packages:

- `media-types=14.0.0build1`

Licenses: (parsed from: `/usr/share/doc/media-types/copyright`)

- `ad-hoc`

Source:

```console
$ apt-get source -qq --print-uris media-types=14.0.0build1
'http://archive.ubuntu.com/ubuntu/pool/main/m/media-types/media-types_14.0.0build1.tar.xz' media-types_14.0.0build1.tar.xz 65280 SHA512:a4362a1aa1c07f9d3f514a8d5138de4d82cc4172fcad13ecb691a1ba38dbeaec9389838207f3ef80ded8346e4fccae31e0034e0613e6f81e9bbe1a5ae7faee04
'http://archive.ubuntu.com/ubuntu/pool/main/m/media-types/media-types_14.0.0build1.dsc' media-types_14.0.0build1.dsc 1671 SHA512:fda7b5f6767b4628e94319e891b6e8110572ac12b8d10f30a7aabaad1abddba4e468dc8830365b0058c9a44fb5917f5c8fc80eca4df9c13f445ec5ffbb999e29
```

### `dpkg` source package: `mercurial=7.2.4-2ubuntu1`

Binary Packages:

- `mercurial=7.2.4-2ubuntu1`
- `mercurial-common=7.2.4-2ubuntu1`

Licenses: (parsed from: `/usr/share/doc/mercurial/copyright`, `/usr/share/doc/mercurial-common/copyright`)

- `GPL-2`
- `GPL-2+`
- `LGPL-2.1`
- `LGPL-2.1+`

Source:

```console
$ apt-get source -qq --print-uris mercurial=7.2.4-2ubuntu1
'http://archive.ubuntu.com/ubuntu/pool/universe/m/mercurial/mercurial_7.2.4.orig.tar.gz' mercurial_7.2.4.orig.tar.gz 9304061 SHA512:3875fba0dc52a80ff3dfc299be14c9e5976f7e836829d43021d08d76fac6c3971b849ead54fc0fa3a28df7181fe5edfa41e50fb93acf10bbeb4b9ba8354c6434
'http://archive.ubuntu.com/ubuntu/pool/universe/m/mercurial/mercurial_7.2.4-2ubuntu1.debian.tar.xz' mercurial_7.2.4-2ubuntu1.debian.tar.xz 56768 SHA512:3fdda71428aae0bf5f0bece16be04662817b21c3379f6ac8995e1ee354c103343436836d202c6cec32962b28b9f643d51cb8f06fe0147d855d7b2dd2036bcd9f
'http://archive.ubuntu.com/ubuntu/pool/universe/m/mercurial/mercurial_7.2.4-2ubuntu1.dsc' mercurial_7.2.4-2ubuntu1.dsc 2470 SHA512:6c6c9e2cd2e76225b5d27460351b0f185e8d12efc4815a678a47e93620c1029a29717ea9b35f981d0490fac57e0d828c353fe0f116a3eff136a53652c321cf29
```

### `dpkg` source package: `mpclib3=1.3.1-3`

Binary Packages:

- `libmpc3:amd64=1.3.1-3`

Licenses: (parsed from: `/usr/share/doc/libmpc3/copyright`)

- `LGPL-3`

Source:

```console
$ apt-get source -qq --print-uris mpclib3=1.3.1-3
'http://archive.ubuntu.com/ubuntu/pool/main/m/mpclib3/mpclib3_1.3.1-3.dsc' mpclib3_1.3.1-3.dsc 2003 SHA512:561ed194930220d9a92b5d371a87d540582e3f7de26ee0227cb2edf9b9ae1f022d0f59d5cbaf4769dbd841dcba838951a57269cde7d81f762746425a15e4bdca
'http://archive.ubuntu.com/ubuntu/pool/main/m/mpclib3/mpclib3_1.3.1.orig.tar.gz' mpclib3_1.3.1.orig.tar.gz 773573 SHA512:4bab4ef6076f8c5dfdc99d810b51108ced61ea2942ba0c1c932d624360a5473df20d32b300fc76f2ba4aa2a97e1f275c9fd494a1ba9f07c4cb2ad7ceaeb1ae97
'http://archive.ubuntu.com/ubuntu/pool/main/m/mpclib3/mpclib3_1.3.1-3.debian.tar.xz' mpclib3_1.3.1-3.debian.tar.xz 4672 SHA512:4d14400df48308b3258d2f5df6879dffae0f969cc55ec9f8d4efd126b561dde431357c2f6b54e0fadbff02f917ad7038c15120dde13e4ec90b879d26605736d0
```

### `dpkg` source package: `mpfr4=4.2.2-3`

Binary Packages:

- `libmpfr6:amd64=4.2.2-3`

Licenses: (parsed from: `/usr/share/doc/libmpfr6/copyright`)

- `GFDL-1.2`
- `LGPL-3`

Source:

```console
$ apt-get source -qq --print-uris mpfr4=4.2.2-3
'http://archive.ubuntu.com/ubuntu/pool/main/m/mpfr4/mpfr4_4.2.2-3.dsc' mpfr4_4.2.2-3.dsc 2081 SHA512:c32081b29dfafe99ec2b9eec27e953772d456f1d913c900c6e604ddde553fbcec0908cb4349b66e79dcdc2f61dc9aa0b50f557809bdf061aaf1637d07f245271
'http://archive.ubuntu.com/ubuntu/pool/main/m/mpfr4/mpfr4_4.2.2.orig.tar.xz' mpfr4_4.2.2.orig.tar.xz 1505596 SHA512:eb9e7f51b5385fb349cc4fba3a45ffdf0dd53be6dfc74932dc01258158a10514667960c530c47dd9dfc5aa18be2bd94859d80499844c5713710581e6ac6259a9
'http://archive.ubuntu.com/ubuntu/pool/main/m/mpfr4/mpfr4_4.2.2-3.debian.tar.xz' mpfr4_4.2.2-3.debian.tar.xz 12652 SHA512:946f51555d13014ea9b80a57f2e9c7945e0877acbd1df599a8ec06a2852b4062b26660c5d5b6bb7ca7bb675343c9db3f5455c1a9ee5410903406f0b4addc17bd
```

### `dpkg` source package: `mysql-9.7=9.7.4.1-3ubuntu1`

Binary Packages:

- `libmysqlclient-dev=9.7.4.1-3ubuntu1`
- `libmysqlclient24:amd64=9.7.4.1-3ubuntu1`

Licenses: (parsed from: `/usr/share/doc/libmysqlclient-dev/copyright`, `/usr/share/doc/libmysqlclient24/copyright`)

- `Apache-2.0`
- `BSD-2-clause`
- `BSD-3-clause`
- `BSD-4-clause`
- `BSL-1.0`
- `Expat`
- `GPL-2`
- `ICU`
- `ISC`
- `LGPL-2`
- `LGPL-2.1`
- `LGPL-2.1+`
- `Zlib`
- `curl`
- `public-domain`

Source:

```console
$ apt-get source -qq --print-uris mysql-9.7=9.7.4.1-3ubuntu1
'http://archive.ubuntu.com/ubuntu/pool/main/m/mysql-9.7/mysql-9.7_9.7.4.1.orig.tar.gz' mysql-9.7_9.7.4.1.orig.tar.gz 429555138 SHA512:2801c6842e13cf9ecff04f9f213c259c122d429cb46701b62386133e888388736063af1c28cf67eac0e488532f35b4662e4d9ea13bb49112a884c19a53222c64
'http://archive.ubuntu.com/ubuntu/pool/main/m/mysql-9.7/mysql-9.7_9.7.4.1-3ubuntu1.debian.tar.xz' mysql-9.7_9.7.4.1-3ubuntu1.debian.tar.xz 144700 SHA512:b31982a82f103b904fd1538861e7e61bf55c7a1ea3cbb911baffdaf61a0ce52639cdf9dc0f671985d88fd441612083ef1f3c64b03ac3509500fa83eb585fbadc
'http://archive.ubuntu.com/ubuntu/pool/main/m/mysql-9.7/mysql-9.7_9.7.4.1-3ubuntu1.dsc' mysql-9.7_9.7.4.1-3ubuntu1.dsc 3487 SHA512:3719c568eccf0579694fd9c3c29619ac48ac329020f7fb202df8989928645de150d41e2c563de56526174bc4d1d7792d0d80f5c5a439b8d34ff7d3e905bde93b
```

### `dpkg` source package: `mysql-defaults=1.1.1ubuntu2`

Binary Packages:

- `default-libmysqlclient-dev:amd64=1.1.1ubuntu2`
- `mysql-common=5.8+1.1.1ubuntu2`

Licenses: (parsed from: `/usr/share/doc/default-libmysqlclient-dev/copyright`, `/usr/share/doc/mysql-common/copyright`)

- `GPL-2`
- `GPL-2+`

Source:

```console
$ apt-get source -qq --print-uris mysql-defaults=1.1.1ubuntu2
'http://archive.ubuntu.com/ubuntu/pool/main/m/mysql-defaults/mysql-defaults_1.1.1ubuntu2.tar.xz' mysql-defaults_1.1.1ubuntu2.tar.xz 7628 SHA512:288f877f8e15fb60be9d2748cfadb5153ef65b42072ea5a61456649e626f57da97f93e4d789003fabb27866af0a8559a99732fb9b48aee85a8b6a621b4373d4a
'http://archive.ubuntu.com/ubuntu/pool/main/m/mysql-defaults/mysql-defaults_1.1.1ubuntu2.dsc' mysql-defaults_1.1.1ubuntu2.dsc 2309 SHA512:527d0eacb21cc020ba22d589cb98c0599de44fe9db40ebbda73e02a081f0ff29dce6b07ca9524467469edad15f45923a4b78b6657f2aeb2975f650ca203e1a00
```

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
'http://archive.ubuntu.com/ubuntu/pool/main/n/ncurses/ncurses_6.6%2b20260608-2.dsc' ncurses_6.6+20260608-2.dsc 4163 SHA512:8025574188595a3187e2062a970b9a37e3ab17ca313d9ac7028536f3dedf4dd955455f471ff299355b2b4133e65ecaa05414d5b930f2c9ccfda8563057f3d870
'http://archive.ubuntu.com/ubuntu/pool/main/n/ncurses/ncurses_6.6%2b20260608.orig.tar.gz' ncurses_6.6+20260608.orig.tar.gz 3806095 SHA512:0731329aff788b050a1ad0803d82fab97564a5f663c368d2d9fa993329d61a3834bf05b9e833ce57293baf7eca4b0299dbd7293431503f0644861cb322ace248
'http://archive.ubuntu.com/ubuntu/pool/main/n/ncurses/ncurses_6.6%2b20260608.orig.tar.gz.asc' ncurses_6.6+20260608.orig.tar.gz.asc 729 SHA512:f3c00596d152b6232d6608da23070c56c25bdf34166eb56d6b05cf5a0e07897db5bc2dad8bfab3f182a43e9b29a1bf2063e320f659996a85ee2122fb6aef3944
'http://archive.ubuntu.com/ubuntu/pool/main/n/ncurses/ncurses_6.6%2b20260608-2.debian.tar.xz' ncurses_6.6+20260608-2.debian.tar.xz 50996 SHA512:12cb9d146014977e673adc86ba5adf365ccdbd31df585403a7d0d1ba4645d4b6be4300a6a3255992b11d64be3d21bbf21fa5606a853c50173def844b5e34b2a0
```

### `dpkg` source package: `netbase=6.6`

Binary Packages:

- `netbase=6.6`

Licenses: (parsed from: `/usr/share/doc/netbase/copyright`)

- `GPL-2`

Source:

```console
$ apt-get source -qq --print-uris netbase=6.6
'http://archive.ubuntu.com/ubuntu/pool/main/n/netbase/netbase_6.6.dsc' netbase_6.6.dsc 1785 SHA512:2ee696e5dc17cb1d734751fd3d8cbe9afea5bfc887eec8b999659c6608538e0f179068f290e50098c5d9e848858bac85884d8302054b7dd0d3eea4edabef9003
'http://archive.ubuntu.com/ubuntu/pool/main/n/netbase/netbase_6.6.tar.xz' netbase_6.6.tar.xz 32228 SHA512:eeb7824da721afb8d2c48deecbda729182f2cb2ab5b872c44064059cf890b64e2c904ce4d6e96263cc0fd9c0d1fa9fcece8d797ef8f6ad30579bdcb6b76ed246
```

### `dpkg` source package: `nettle=3.10.2-1`

Binary Packages:

- `libhogweed6t64:amd64=3.10.2-1`
- `libnettle8t64:amd64=3.10.2-1`
- `nettle-dev:amd64=3.10.2-1`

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
'http://archive.ubuntu.com/ubuntu/pool/main/n/nettle/nettle_3.10.2-1.dsc' nettle_3.10.2-1.dsc 2297 SHA512:2429234b8b6d02c98245acb4ff246213e77682d2618c45436fd44ffd2e7dd1052e07a0d92bf3143c2cd36bf8f846d3ef65c10f834f1914f93da66149d5c6ce4b
'http://archive.ubuntu.com/ubuntu/pool/main/n/nettle/nettle_3.10.2.orig.tar.gz' nettle_3.10.2.orig.tar.gz 2644644 SHA512:bf37ddd7dca8e78488da2a5286dcf16761d527d620572b42f2ad27bb8ee8c12999d92b0272e06f53766e7155a3f4a1ab7ad9c4b1c3caec47c031878b6b1772fb
'http://archive.ubuntu.com/ubuntu/pool/main/n/nettle/nettle_3.10.2.orig.tar.gz.asc' nettle_3.10.2.orig.tar.gz.asc 573 SHA512:a998bb2e565ef4e36d8783cb78d5cb74dc3cd499d7706f381a75210194bff93e9ccd9102f6f6eca5a061e1172aaf9970c9ea109670027fbda23f299e78ba6c55
'http://archive.ubuntu.com/ubuntu/pool/main/n/nettle/nettle_3.10.2-1.debian.tar.xz' nettle_3.10.2-1.debian.tar.xz 25052 SHA512:45739e3af9c2ec00a1f7b9c0998e87bcf0a0803dd1aa52c6eae1a536e637435800aafee5aed570c7b8e9515d2838a445f74c0e648a944417de9298561c90bdd6
```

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
'http://archive.ubuntu.com/ubuntu/pool/main/n/nghttp2/nghttp2_1.71.0-1.dsc' nghttp2_1.71.0-1.dsc 2734 SHA512:98c41d304bd5f7fad9b54b74d2baaf84e1afb6abceaf88e3d84d763629a28430127fd182ce5489901469f77bf33382f9f73df864ff2691a85708875e1d89fab4
'http://archive.ubuntu.com/ubuntu/pool/main/n/nghttp2/nghttp2_1.71.0.orig.tar.gz' nghttp2_1.71.0.orig.tar.gz 3092496 SHA512:9a4be64b801ba1e67b016704306256624bd5f6dfbff289406fe99eeaba21524338bd4f5ce32b14af990b3169f32e9fd9c8f5d131ee85a18d9498a5c9125c4d13
'http://archive.ubuntu.com/ubuntu/pool/main/n/nghttp2/nghttp2_1.71.0.orig.tar.gz.asc' nghttp2_1.71.0.orig.tar.gz.asc 833 SHA512:b78ed8c9d9708c1c315dd9072eb4f7138febe0d4e4d8a15b76f49682af3c5146ac33ba9e125f7366c4d247a91be85ea236ddad32927981d764801595d116227e
'http://archive.ubuntu.com/ubuntu/pool/main/n/nghttp2/nghttp2_1.71.0-1.debian.tar.xz' nghttp2_1.71.0-1.debian.tar.xz 15064 SHA512:b5a3911f9277ab77fa02217ade6a9e513625cde0fb72b9252eb3985f1a359ef24f063b0d4a0fc84602622fd96f54a845f8d7a487fc9c925273dd528c17910cfe
```

### `dpkg` source package: `npth=1.8-4`

Binary Packages:

- `libnpth0t64:amd64=1.8-4`

Licenses: (parsed from: `/usr/share/doc/libnpth0t64/copyright`)

- `LGPL-2.1`
- `LGPL-2.1+`

Source:

```console
$ apt-get source -qq --print-uris npth=1.8-4
'http://archive.ubuntu.com/ubuntu/pool/main/n/npth/npth_1.8-4.dsc' npth_1.8-4.dsc 2188 SHA512:a60d42049034cba8b201ccb5425a74422324cdaffb047f6f8a78b99b991dc4c43447c054982ab39be81f44ea29aee2c8fafc44ca4ee68ae9793901ed00f37f9d
'http://archive.ubuntu.com/ubuntu/pool/main/n/npth/npth_1.8.orig.tar.bz2' npth_1.8.orig.tar.bz2 317739 SHA512:34fdeea3d8a7a594d8fdbcc6d5d389b5c8e282e8e84c1491b1e51960c0fa007df6a1d62543f0107f0772f3215557d4b25c2a9c7067cb0ae2f8de7b4d63d09fb4
'http://archive.ubuntu.com/ubuntu/pool/main/n/npth/npth_1.8.orig.tar.bz2.asc' npth_1.8.orig.tar.bz2.asc 390 SHA512:2d2d26d2bde77997187792f724b89b6c1ba7ad845c0087d78d7bd2eef688136df8fa8ea02c5199c0a3ad602bf228af0fadf82ecd3ff4b9ed35c71d009bb2e1a5
'http://archive.ubuntu.com/ubuntu/pool/main/n/npth/npth_1.8-4.debian.tar.xz' npth_1.8-4.debian.tar.xz 8936 SHA512:19112d8ed13359aab9d0e9436e30249efcd7ae5d13f9f7744ba31c9c6862060f9cd6cb797b8a7cc4b1b6cd145f86fc0305c2157267090a9ff6a3324bd16cdc9d
```

### `dpkg` source package: `openexr=3.4.16+ds-1build1`

Binary Packages:

- `libopenexr-3-4-33:amd64=3.4.16+ds-1build1`
- `libopenexr-dev=3.4.16+ds-1build1`

Licenses: (parsed from: `/usr/share/doc/libopenexr-3-4-33/copyright`, `/usr/share/doc/libopenexr-dev/copyright`)

- `BSD-3-clause`
- `openexr`

Source:

```console
$ apt-get source -qq --print-uris openexr=3.4.16+ds-1build1
'http://archive.ubuntu.com/ubuntu/pool/universe/o/openexr/openexr_3.4.16%2bds.orig.tar.xz' openexr_3.4.16+ds.orig.tar.xz 20599088 SHA512:8f2ece7de5a10de383c7c0df9cfa5e1d3e8dc8fdca785f94a0049b766ee69ddf4788e6de912d2c876aa102a9205dd169e327274dcaf30a647ac2e19eecbf936f
'http://archive.ubuntu.com/ubuntu/pool/universe/o/openexr/openexr_3.4.16%2bds-1build1.debian.tar.xz' openexr_3.4.16+ds-1build1.debian.tar.xz 21052 SHA512:375083e3d36f01754f8548a83525214f097ac60377e7e5135855dfd960d4b6bfe6f7eac9339055158f4f9ff638d6e2fe31ffeee26fd66f15f2662838491086e0
'http://archive.ubuntu.com/ubuntu/pool/universe/o/openexr/openexr_3.4.16%2bds-1build1.dsc' openexr_3.4.16+ds-1build1.dsc 2349 SHA512:515548cae5de060bd4900e87ce63921af4ca457eb3c75cbf8ba35349c45c7ac39e06d46e0f468ff12e8ac20ebeb0b223c672f0f6c5b3ea5d468c828952d62ee6
```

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
'http://archive.ubuntu.com/ubuntu/pool/main/o/openjpeg2/openjpeg2_2.5.4-1.1.dsc' openjpeg2_2.5.4-1.1.dsc 2606 SHA512:3e68e4a899d0a1c5fbb233be51a2c319091246c9dacc4ee3c4f57129c13800aa9822d6684fc16028a24c915be8b40095fe581420287c9896049011192a4a21a5
'http://archive.ubuntu.com/ubuntu/pool/main/o/openjpeg2/openjpeg2_2.5.4.orig.tar.xz' openjpeg2_2.5.4.orig.tar.xz 1395184 SHA512:343594a672429833389e2826456dd9800bb0118618ec9e84ea10f3846736bb32b46baa95a702e69b84c93cff70ddc7fa1baec78ae6a801c01b9cc723f072233b
'http://archive.ubuntu.com/ubuntu/pool/main/o/openjpeg2/openjpeg2_2.5.4-1.1.debian.tar.xz' openjpeg2_2.5.4-1.1.debian.tar.xz 16116 SHA512:f524971892061ba23a62d80865b9d18048b85389565910e18f1788f3a07113c22622803a60445075e592a0aeb6a28a99c6a90b34eefbad0edcf169d2d03705fd
```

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
'http://archive.ubuntu.com/ubuntu/pool/universe/o/openjph/openjph_0.33.0-1.dsc' openjph_0.33.0-1.dsc 2172 SHA512:11221d4069b928e881d1538a0fdda8157a2754415b7dae6d31f35cfc22cee206948c0649b2b432fdf5dee78e2b9711b0f9380e966ccc93e353051b4b6e01bc70
'http://archive.ubuntu.com/ubuntu/pool/universe/o/openjph/openjph_0.33.0.orig.tar.gz' openjph_0.33.0.orig.tar.gz 585050 SHA512:a260411438bc18e0eae422006108f1cabe259f486a80cc76efdf47a6aaccf5b93a2a4061551aaa0674390c404ad46cbc2f17202d199f7e93fe1268260d2230bf
'http://archive.ubuntu.com/ubuntu/pool/universe/o/openjph/openjph_0.33.0-1.debian.tar.xz' openjph_0.33.0-1.debian.tar.xz 6168 SHA512:2045d4a9336561cdac8a98c617ab3bc6b2fdf5f9df786d7e38cc16a15bb88e5a71bf0c3e3b57b233c9b968a8023cd1b0b5c23aad4f973513e1dfceb7b2859833
```

### `dpkg` source package: `openldap=2.7.2+dfsg-0ubuntu1`

Binary Packages:

- `libldap-common=2.7.2+dfsg-0ubuntu1`
- `libldap-dev:amd64=2.7.2+dfsg-0ubuntu1`
- `libldap2:amd64=2.7.2+dfsg-0ubuntu1`

Licenses: (parsed from: `/usr/share/doc/libldap-common/copyright`, `/usr/share/doc/libldap-dev/copyright`, `/usr/share/doc/libldap2/copyright`)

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
$ apt-get source -qq --print-uris openldap=2.7.2+dfsg-0ubuntu1
'http://archive.ubuntu.com/ubuntu/pool/main/o/openldap/openldap_2.7.2%2bdfsg.orig.tar.xz' openldap_2.7.2+dfsg.orig.tar.xz 3781308 SHA512:4de0af09cbfdde046bcd17ac691e7d33d61ec172c1f58e9d80b09001f0b8d95d46265ed3cf9899b7fbcfe7c411fff0bca3c78016b22c0b170f7df6bd1657e0ea
'http://archive.ubuntu.com/ubuntu/pool/main/o/openldap/openldap_2.7.2%2bdfsg-0ubuntu1.debian.tar.xz' openldap_2.7.2+dfsg-0ubuntu1.debian.tar.xz 189556 SHA512:7b6b8faba606efc81f7e773c284b3578f0ed8175482dd7eb76a0b5aaf749f2f5ee36f610a328a681e941e88268213ca3fd4b9bfed0b15102bfb22f9df4b46027
'http://archive.ubuntu.com/ubuntu/pool/main/o/openldap/openldap_2.7.2%2bdfsg-0ubuntu1.dsc' openldap_2.7.2+dfsg-0ubuntu1.dsc 3393 SHA512:624ab913fe6b569c7543d5032ec6ff5e47dca2d649cd7812dda31e65ffb89b24c4a36d80f4e7a0dcb147cb94d16f431a88955ed60119ab91db871424c210be5b
```

### `dpkg` source package: `openssh=1:10.6p2-1ubuntu2`

Binary Packages:

- `openssh-client=1:10.6p2-1ubuntu2`
- `openssh-common=1:10.6p2-1ubuntu2`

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
$ apt-get source -qq --print-uris openssh=1:10.6p2-1ubuntu2
'http://archive.ubuntu.com/ubuntu/pool/main/o/openssh/openssh_10.6p2.orig.tar.xz' openssh_10.6p2.orig.tar.xz 1654052 SHA512:4836ac4563a7abf6ef2f00ad1a1a9346912a86756aea02693b43274dfa145b29f04ebd9ccd740526418449f8d246c5b2dc748a4ef7927eccadf41bbc21534246
'http://archive.ubuntu.com/ubuntu/pool/main/o/openssh/openssh_10.6p2-1ubuntu2.debian.tar.xz' openssh_10.6p2-1ubuntu2.debian.tar.xz 208080 SHA512:33effbb2f53aeed87135733263e31da7eae2a4e609acbfd9e5ed8d0ef53c2afda9f2e05b9a41e86227d2c580e3d5c9e2f8d557f802208d81bebf56dc481f8962
'http://archive.ubuntu.com/ubuntu/pool/main/o/openssh/openssh_10.6p2-1ubuntu2.dsc' openssh_10.6p2-1ubuntu2.dsc 2664 SHA512:b72ec4ddb5a9ab71d1b263979c6d76e1f1b67d481a99663294d93006c49b529a4e0fbe93157f9b9f6239dbd49b574782ccce1c74fa5dde9248d76d40a3529915
```

### `dpkg` source package: `openssl=4.0.3-1ubuntu1`

Binary Packages:

- `libssl-dev:amd64=4.0.3-1ubuntu1`
- `libssl4:amd64=4.0.3-1ubuntu1`
- `openssl=4.0.3-1ubuntu1`
- `openssl-provider-legacy=4.0.3-1ubuntu1`

Licenses: (parsed from: `/usr/share/doc/libssl-dev/copyright`, `/usr/share/doc/libssl4/copyright`, `/usr/share/doc/openssl/copyright`, `/usr/share/doc/openssl-provider-legacy/copyright`)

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
'http://archive.ubuntu.com/ubuntu/pool/main/p/p11-kit/p11-kit_0.26.6-2.dsc' p11-kit_0.26.6-2.dsc 2541 SHA512:4d1f1414ae44bb5aabbcb592f7748d19445cc28873cde5a772fcfbe57e63b32a71ca17558a921373b756a3a99a4d569e68612178ca079657bd328ad23f63e2f3
'http://archive.ubuntu.com/ubuntu/pool/main/p/p11-kit/p11-kit_0.26.6.orig.tar.xz' p11-kit_0.26.6.orig.tar.xz 1150004 SHA512:bba7e5fdb6ad9805bfecf813b1308e7723c6d611e889864bd374a91db1a7100e001aa29fc635fe2dbc90975d32bc067e09d5310fabab0b3972fc50b763533838
'http://archive.ubuntu.com/ubuntu/pool/main/p/p11-kit/p11-kit_0.26.6.orig.tar.xz.asc' p11-kit_0.26.6.orig.tar.xz.asc 228 SHA512:bca8b844a8cb78e69c9a5d311f01233a98d309e148fdf4b3de3314c6811b71f70937b9abf8da4ca6d3af5eaca5ec39fc0ded9c0186f63f2e30c161725a3a5f12
'http://archive.ubuntu.com/ubuntu/pool/main/p/p11-kit/p11-kit_0.26.6-2.debian.tar.xz' p11-kit_0.26.6-2.debian.tar.xz 24760 SHA512:ed52c3e391e3099e9f640a7975fb192996044af6e8bac4b9ec039bd6c8d79673728302163fd96d28485916d9a67f7756609e6ff7e28c3278e643436ba5073b32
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

### `dpkg` source package: `pango1.0=1.58.2-1`

Binary Packages:

- `libpango-1.0-0:amd64=1.58.2-1`
- `libpangocairo-1.0-0:amd64=1.58.2-1`
- `libpangoft2-1.0-0:amd64=1.58.2-1`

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
$ apt-get source -qq --print-uris pango1.0=1.58.2-1
'http://archive.ubuntu.com/ubuntu/pool/main/p/pango1.0/pango1.0_1.58.2-1.dsc' pango1.0_1.58.2-1.dsc 3667 SHA512:f738e0b093a8743ad9e5a616b535db8fe1ba0bcd1076b6a1a4b9d81ccfdc1448371b5b55d7f907a66ea128d41583d9c6ffe8055e7628b6f382e31e64fa440b48
'http://archive.ubuntu.com/ubuntu/pool/main/p/pango1.0/pango1.0_1.58.2.orig.tar.xz' pango1.0_1.58.2.orig.tar.xz 1918112 SHA512:19c88d07c547312bde647cb5d43c300d1750c5b21904c4c066c0ddba30fcfddc9cad463c40bddbe1df228eb33475ff5396ce9921df5347e8187fe3ede8d075a8
'http://archive.ubuntu.com/ubuntu/pool/main/p/pango1.0/pango1.0_1.58.2-1.debian.tar.xz' pango1.0_1.58.2-1.debian.tar.xz 44012 SHA512:f08aa2bb7b116dab8537340e0b61d83cb338115f91961d40670a21d48e7b90293255eef07d37fff4454ceb5873bae29069beaeb74583caa16a884fd8e041e003
```

### `dpkg` source package: `patch=2.8.1-1`

Binary Packages:

- `patch=2.8.1-1`

Licenses: (parsed from: `/usr/share/doc/patch/copyright`)

- `GPL-3`
- `GPL-3+`

Source:

```console
$ apt-get source -qq --print-uris patch=2.8.1-1
'http://archive.ubuntu.com/ubuntu/pool/main/p/patch/patch_2.8.1-1.dsc' patch_2.8.1-1.dsc 1944 SHA512:4ab1d7629feb98c87dcde5f05492fd71a0fdcc2cb23f3e9edc2920a8a1b3e2a1a9bff80de80aee83715af26db8589d82ce5796e5107f8d2ce81d0581e81abacc
'http://archive.ubuntu.com/ubuntu/pool/main/p/patch/patch_2.8.1.orig.tar.xz' patch_2.8.1.orig.tar.xz 940364 SHA512:344cad0f3a19a651c8f0188c89402018c65406b106adecdfec52df4359046ca5d86a70ce8d7943f8c41deed79918291b0a86bfa57dcec2c0aa2b4bbca6edc698
'http://archive.ubuntu.com/ubuntu/pool/main/p/patch/patch_2.8.1.orig.tar.xz.asc' patch_2.8.1.orig.tar.xz.asc 833 SHA512:efdb1cf725d345f89fd6685c0b418f23101f74fc040b86faee1635527eb3e29c17a4935e96b8075c7804fd32a71896b7ba30a1bfab135b19eec78c4c7b0a75c6
'http://archive.ubuntu.com/ubuntu/pool/main/p/patch/patch_2.8.1-1.debian.tar.xz' patch_2.8.1-1.debian.tar.xz 11992 SHA512:7a6fa8f2e26553c2bf410ee8f77f1902ae60a4feb7a2b6e705af0e0a873c7ff33a4f986e2aeb08dd66494f5488c2c73231c3f4d2ac4e46612f33a918e5918261
```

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
'http://archive.ubuntu.com/ubuntu/pool/main/p/pcre2/pcre2_10.49-1.dsc' pcre2_10.49-1.dsc 2329 SHA512:fe66463dbc95afb756ce1cde19f2baedce73bb51254b8072ea6252375cf0440073a46ad8ed312e2508aef92809d176425075525ffc68746f214c44f9e045e035
'http://archive.ubuntu.com/ubuntu/pool/main/p/pcre2/pcre2_10.49.orig.tar.gz' pcre2_10.49.orig.tar.gz 2880625 SHA512:6cfd9f824837078bea959ea89c1494950987892ec9b8546691b1aa94fde37c60429c4711c55f9a629c8a6a86bb6ebae738b3a0ebf6e42c70ab008ec6c394aca0
'http://archive.ubuntu.com/ubuntu/pool/main/p/pcre2/pcre2_10.49-1.diff.gz' pcre2_10.49-1.diff.gz 7926 SHA512:11d4634bda4fb680b4db9ded9f1f8307916e37c7a8bc01a3de443c8047ee6b93f57633fd571908ad795cc68ca534900dceb1f74f43cc2014b955da5b455d070e
```

### `dpkg` source package: `perl=5.44.0-3ubuntu1`

Binary Packages:

- `libperl5.44:amd64=5.44.0-3ubuntu1`
- `perl=5.44.0-3ubuntu1`
- `perl-base=5.44.0-3ubuntu1`
- `perl-modules-5.44=5.44.0-3ubuntu1`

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
$ apt-get source -qq --print-uris perl=5.44.0-3ubuntu1
'http://archive.ubuntu.com/ubuntu/pool/main/p/perl/perl_5.44.0.orig-regen-configure.tar.xz' perl_5.44.0.orig-regen-configure.tar.xz 422344 SHA512:0308a66b00d89ae2e9f1a6fa727c615d207f9faaba72432a9db0b5f77801729a8240cc0a13a969e5c98e10a0ea0b44c029b25a062f3b8bca6339e0ece9f124a4
'http://archive.ubuntu.com/ubuntu/pool/main/p/perl/perl_5.44.0.orig.tar.xz' perl_5.44.0.orig.tar.xz 14919940 SHA512:734d00d00678add11544e8f483bf953e61ae391aa6a2bba61ec4e7727275e243cc411525d30e6a73f70ccc0603ebe85bc0c6dd69b0106a6162e21a4595d11075
'http://archive.ubuntu.com/ubuntu/pool/main/p/perl/perl_5.44.0-3ubuntu1.debian.tar.xz' perl_5.44.0-3ubuntu1.debian.tar.xz 168288 SHA512:a95b217bdbb4765005b88c80e4e8330737a4c1232f1980bbf30c3ae6db366353ccf02b7907aedcd2dadc10b5292ef3598ebfcd855a2a48eaec1867ebfb30f747
'http://archive.ubuntu.com/ubuntu/pool/main/p/perl/perl_5.44.0-3ubuntu1.dsc' perl_5.44.0-3ubuntu1.dsc 3015 SHA512:3b9c96d83fdbc8a40d7313dece90ccfdb37bd1b60d0868c93f287694a57921b9061900a74fc64fcef38e7a0f7d3f3163de3ad5fa31d37848dcd9e45ebf466c0d
```

### `dpkg` source package: `pinentry=1.3.3-3ubuntu1`

Binary Packages:

- `pinentry-curses=1.3.3-3ubuntu1`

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
$ apt-get source -qq --print-uris pinentry=1.3.3-3ubuntu1
'http://archive.ubuntu.com/ubuntu/pool/main/p/pinentry/pinentry_1.3.3.orig.tar.bz2' pinentry_1.3.3.orig.tar.bz2 620687 SHA512:3562d6a83af01ab9c12fb3e4710e3233078296c1275a69c6ac5ebe7461e95404d6504c4fde82f501f861b3ae960b7d13052bcb359a62dfc078ade29e08b86735
'http://archive.ubuntu.com/ubuntu/pool/main/p/pinentry/pinentry_1.3.3-3ubuntu1.debian.tar.xz' pinentry_1.3.3-3ubuntu1.debian.tar.xz 23712 SHA512:4065127c90b5298752e85c43b7dda44167b553981b913996c24f82a8cc8ab0c3e76be00f8907d8b3a7ced63514d81ee852edc20af7971c1c8a381153fde86ac8
'http://archive.ubuntu.com/ubuntu/pool/main/p/pinentry/pinentry_1.3.3-3ubuntu1.dsc' pinentry_1.3.3-3ubuntu1.dsc 3181 SHA512:bf8e2ab26fdefb96cd04cddc4513cc94a80c8a1469769636aef977e01194a5d2844261fac2e0d89cdf1360ec0c44f6a5fca4e61bc4fa653052fa7cf7c427017b
```

### `dpkg` source package: `pixman=0.46.4-1`

Binary Packages:

- `libpixman-1-0:amd64=0.46.4-1`

Licenses: (parsed from: `/usr/share/doc/libpixman-1-0/copyright`)

- `Expat`

Source:

```console
$ apt-get source -qq --print-uris pixman=0.46.4-1
'http://archive.ubuntu.com/ubuntu/pool/main/p/pixman/pixman_0.46.4-1.dsc' pixman_0.46.4-1.dsc 2019 SHA512:9c059227bf84e62d4f6419406f7ea1c6b5e8a0a2dc9ace4c8ecbbc272b568ea9965c402508a7356747645bd98758fbd51488481fbd2151265e46eb20dd621fd7
'http://archive.ubuntu.com/ubuntu/pool/main/p/pixman/pixman_0.46.4.orig.tar.gz' pixman_0.46.4.orig.tar.gz 827198 SHA512:10ddb88b51f5456c440d77a7b4230600b099e818378a9b55f715bbe5ec3d9f1e9da2124d28a2bd3377f1ab20af87e0ec4fa9dadaa20a2f1f880dd2dc7f27ca6c
'http://archive.ubuntu.com/ubuntu/pool/main/p/pixman/pixman_0.46.4-1.diff.gz' pixman_0.46.4-1.diff.gz 9639 SHA512:df40dca4e3663782f5431f1dfb4087fa659003bdf0ba3daa7fc527acf9bff03dabdb37cc7498e0b920c318714f1c42c2791b6281af8f2b3fac21cfd8602d2eae
```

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
'http://archive.ubuntu.com/ubuntu/pool/main/p/pkgconf/pkgconf_2.5.1-4.dsc' pkgconf_2.5.1-4.dsc 1772 SHA512:679cb2e432f999848fd2a582687a72b6731bf8929037a5f7b4d9fcfb23159cd01a476314fba4099fc8f8979e7eab5660b97ec383edebee5783e664bbd26b1336
'http://archive.ubuntu.com/ubuntu/pool/main/p/pkgconf/pkgconf_2.5.1.orig.tar.xz' pkgconf_2.5.1.orig.tar.xz 328064 SHA512:e654c3a460e5f0f801e8ac43ad9086f397d1da0553186ff05f5f0e18ffdac99fb652fd9b6c0379db4bc8307699699d69bc66d13cc85a4a6b0cd36462f5948a1d
'http://archive.ubuntu.com/ubuntu/pool/main/p/pkgconf/pkgconf_2.5.1-4.debian.tar.xz' pkgconf_2.5.1-4.debian.tar.xz 11116 SHA512:34fe74306fa44a22a2a3a65220195bbee57c3827376c58123486f2b50ea6aae48aa9a5d93ed0623154d373cb6d2ec1f984a1a1eae2d0b2e9c9a7225671e71c10
```

### `dpkg` source package: `postgresql-18=18.7-1`

Binary Packages:

- `libpq-dev=18.7-1`
- `libpq5:amd64=18.7-1`

Licenses: (parsed from: `/usr/share/doc/libpq-dev/copyright`, `/usr/share/doc/libpq5/copyright`)

- `Artistic`
- `BSD-2-clause`
- `BSD-3-Clause`
- `BSD-3-clause`
- `Custom-Unicode`
- `Custom-pg_dump`
- `Custom-regex`
- `GPL-1`
- `PostgreSQL`
- `Tcl`
- `double-metaphone`
- `nagaysau-ishii`

Source:

```console
$ apt-get source -qq --print-uris postgresql-18=18.7-1
'http://archive.ubuntu.com/ubuntu/pool/main/p/postgresql-18/postgresql-18_18.7-1.dsc' postgresql-18_18.7-1.dsc 4947 SHA512:49966f20dbcace106633bb1d2cb336178ad8fb02c217b3cfaaa9528b3638c196586d8744ac3cd805389b87c837e5a0ddc0e4bd317abe5cc47e4e4bcaaa81ae80
'http://archive.ubuntu.com/ubuntu/pool/main/p/postgresql-18/postgresql-18_18.7.orig.tar.bz2' postgresql-18_18.7.orig.tar.bz2 23155657 SHA512:01222962db225e240f95da5857f591c023a4ae58c3080444bc5565f48de3bb7c7f89273ffd02ba829349891c103e031ca96fb147be0f3c3f8d1fdf67f6ada750
'http://archive.ubuntu.com/ubuntu/pool/main/p/postgresql-18/postgresql-18_18.7-1.debian.tar.xz' postgresql-18_18.7-1.debian.tar.xz 33204 SHA512:18f863488841a12e19d1808d4c0302ad5fb938fdd5718e14f94c77009bc80723ca6fd27d2dba9329a5f436c82870f2ee87c857e5df62cd461166a724d32a81cd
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

### `dpkg` source package: `python-packaging=26.2-2`

Binary Packages:

- `python3-packaging=26.2-2`

Licenses: (parsed from: `/usr/share/doc/python3-packaging/copyright`)

- `Apache-2.0`
- `BSD-2-clause`
- `BSD-3-clause`
- `Expat`

**WARNING:** unable to find source (`apt-get source` failed or returned no results)!  
This is *usually* due to a new package version being released and the old version being removed.

The source package *may* still be available for download from:

- http://snapshot.debian.org/package/python-packaging/26.2-2/


### `dpkg` source package: `python3-defaults=3.14.7-3`

Binary Packages:

- `libpython3-stdlib:amd64=3.14.7-3`
- `python3=3.14.7-3`
- `python3-minimal=3.14.7-3`

**WARNING:** unable to detect licenses! (package likely not compliant with DEP-5)  
If source is available (seen below), check the contents of `debian/copyright` within it.


Source:

```console
$ apt-get source -qq --print-uris python3-defaults=3.14.7-3
'http://archive.ubuntu.com/ubuntu/pool/main/p/python3-defaults/python3-defaults_3.14.7-3.dsc' python3-defaults_3.14.7-3.dsc 2476 SHA512:d0d1a2fb9294e0e51699efb633cfcd8c0a2619d3dc3be0756b954d54f3267fd93279735197c365ed856207fc1df94df4286d083b0bf90326da9330cebd3fb523
'http://archive.ubuntu.com/ubuntu/pool/main/p/python3-defaults/python3-defaults_3.14.7-3.tar.gz' python3-defaults_3.14.7-3.tar.gz 147799 SHA512:9e4b9db68338a1cc0fd9ed0aea27a5d7a8b99ae12e2e09ada6e7ff71033d7b21544a8a990fd639dca13a867102d67da939f36dbd7583a31354b958e90ef9f62e
```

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
'http://archive.ubuntu.com/ubuntu/pool/main/p/python3.14/python3.14_3.14.11-1.dsc' python3.14_3.14.11-1.dsc 4096 SHA512:0c7fe84937f3e91aff502d3e541020e02c56a349a21fd1664b73847c0cad3a9e139624af13d17eb9626147b9de04e431f8e4bde9569d0acbcef2037a78952bb8
'http://archive.ubuntu.com/ubuntu/pool/main/p/python3.14/python3.14_3.14.11.orig.tar.xz' python3.14_3.14.11.orig.tar.xz 24249692 SHA512:73312fae8029ac6c1717eac8cb56260810da3ac7820ef5f47df9feb0fba802b515e92a2fb313ba2c7aa7da44a55e7b783a88c9cb922dc1c5c92310b1264456e5
'http://archive.ubuntu.com/ubuntu/pool/main/p/python3.14/python3.14_3.14.11-1.debian.tar.xz' python3.14_3.14.11-1.debian.tar.xz 261268 SHA512:a7e3b7734ee08d51739576818ddc3b3d8ebbfed76547a8166981bc17d74859327f4ab82fb6af840fbaab398eb32b6e42a4727d20b07fb6bf8b1500909eafdb71
```

### `dpkg` source package: `readline=8.3-4`

Binary Packages:

- `libreadline-dev:amd64=8.3-4`
- `libreadline8t64:amd64=8.3-4`
- `readline-common=8.3-4`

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
$ apt-get source -qq --print-uris readline=8.3-4
'http://archive.ubuntu.com/ubuntu/pool/main/r/readline/readline_8.3-4.dsc' readline_8.3-4.dsc 2957 SHA512:e219a8f03f3e6997de23c9291441102267ef27703839a6c6d3511afe63004ed4a3fc3d878f5848427a3856075c5b0dfd6b3f06f547b8e8d534ac31588b03e9a4
'http://archive.ubuntu.com/ubuntu/pool/main/r/readline/readline_8.3.orig.tar.gz' readline_8.3.orig.tar.gz 3419642 SHA512:513002753dcf5db9213dbbb61d51217245f6a40d33b1dd45238e8062dfa8eef0c890b87a5548e11db959e842724fb572c4d3d7fb433773762a63c30efe808344
'http://archive.ubuntu.com/ubuntu/pool/main/r/readline/readline_8.3-4.debian.tar.xz' readline_8.3-4.debian.tar.xz 28644 SHA512:de3d049df477623a50dd423ecb6e7bc4eaa081c502b28aaefe4e5528c1a1997403a81a1f6afeec417b4c5358374c5bbfb08f0d0eda8f29ee2a73649a232fb4f0
```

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
'http://archive.ubuntu.com/ubuntu/pool/main/r/rtmpdump/rtmpdump_2.6-1.dsc' rtmpdump_2.6-1.dsc 1633 SHA512:a592c4bf7bbd56a03128d3c4e00554def6c57d88492d15d1fa7bf811e7dc5817efc0a8e8d6510a8249529b1fa6ca45e261b5f2c9e59ed4300bdaba19faa93ae5
'http://archive.ubuntu.com/ubuntu/pool/main/r/rtmpdump/rtmpdump_2.6.orig.tar.xz' rtmpdump_2.6.orig.tar.xz 103936 SHA512:d32016f9442a76c556c0e094004d7e98fd24b056e5368d64234de6c602e84c691c5fc8358e39c8be8897da9e80dbc59cdb7427876c92add2b03a6254e750dec5
'http://archive.ubuntu.com/ubuntu/pool/main/r/rtmpdump/rtmpdump_2.6-1.debian.tar.xz' rtmpdump_2.6-1.debian.tar.xz 7900 SHA512:2e98161a0f826c0b43f906bcd317085b859f80bce0278488e18f7938d20a9755c54d64950e70afb1ba0d1a085457fb95b62098c2abdf5f06d04c8478efe0c290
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

### `dpkg` source package: `rust-sequoia-sq=1.4.0-0ubuntu2`

Binary Packages:

- `sq=1.4.0-0ubuntu2`

Licenses: (parsed from: `/usr/share/doc/sq/copyright`)

- `GPL-2`
- `GPL-2.0-or-later`
- `LGPL-2`
- `LGPL-2.0-or-later`

Source:

```console
$ apt-get source -qq --print-uris rust-sequoia-sq=1.4.0-0ubuntu2
'http://archive.ubuntu.com/ubuntu/pool/main/r/rust-sequoia-sq/rust-sequoia-sq_1.4.0.orig.tar.gz' rust-sequoia-sq_1.4.0.orig.tar.gz 779216 SHA512:53a776ddd367e3d327770aff964f64010618a9ebc8380f57316fd65b3b76288bf8232ae4090d29b3bb57cc48092dfd932471dcef81b0672ba6e5ddbb060985f1
'http://archive.ubuntu.com/ubuntu/pool/main/r/rust-sequoia-sq/rust-sequoia-sq_1.4.0-0ubuntu2.debian.tar.xz' rust-sequoia-sq_1.4.0-0ubuntu2.debian.tar.xz 28673056 SHA512:4613dd71b0039bf74227b714fba72124f8d51bf4bafeb3a8e6dea0da7fc8245e2f960134805d6b30e7b227466dcb80f0543a3f672baf620345425a4b084f70cf
'http://archive.ubuntu.com/ubuntu/pool/main/r/rust-sequoia-sq/rust-sequoia-sq_1.4.0-0ubuntu2.dsc' rust-sequoia-sq_1.4.0-0ubuntu2.dsc 8640 SHA512:323bf3ceb9d5783e7b0ede8132ebdfeab23caf6826e239d9165e0931c4e88aa1d08af66d55b27664c20236e7c4a41a4438f6be9d905c1a69eaff5601ab7e21e8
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

### `dpkg` source package: `sqlite3=3.53.4-2`

Binary Packages:

- `libsqlite3-0:amd64=3.53.4-2`
- `libsqlite3-dev:amd64=3.53.4-2`

Licenses: (parsed from: `/usr/share/doc/libsqlite3-0/copyright`, `/usr/share/doc/libsqlite3-dev/copyright`)

- `GPL-2`
- `GPL-2+`
- `public-domain`

Source:

```console
$ apt-get source -qq --print-uris sqlite3=3.53.4-2
'http://archive.ubuntu.com/ubuntu/pool/main/s/sqlite3/sqlite3_3.53.4-2.dsc' sqlite3_3.53.4-2.dsc 2641 SHA512:0a3047a95c594a133d9de21460c313feaec472ead7ec7dca6f851e4473ceef677cbfb98f08b14ff0d181ab4346ead046c0dfbf69b028ad2e7ba6a0ba7b05f558
'http://archive.ubuntu.com/ubuntu/pool/main/s/sqlite3/sqlite3_3.53.4.orig-www.tar.xz' sqlite3_3.53.4.orig-www.tar.xz 6326460 SHA512:fe28932db7774866ae9a0171f93a861f6c8b776e3a249d87ee8fdcc7d1f955e7c3a2603f43b7d8edeebf2b66f50aedb8e5a5835eabb113257d5ff9dbb5bdc0f6
'http://archive.ubuntu.com/ubuntu/pool/main/s/sqlite3/sqlite3_3.53.4.orig.tar.xz' sqlite3_3.53.4.orig.tar.xz 8656972 SHA512:821b3d734d5f64a6242e47d54a7ceee49ecdab648ad770cf5cdf894ca602bceebe1a77ecf52fc9cdc9b73032e839d1f50b91dd1f2e3e09fdec5b2f272b05a008
'http://archive.ubuntu.com/ubuntu/pool/main/s/sqlite3/sqlite3_3.53.4-2.debian.tar.xz' sqlite3_3.53.4-2.debian.tar.xz 31864 SHA512:653ee8c6f07b9f85a8caa33fb168199cccea0131442135d4a7dc6c4478f2b68d16da3fa9798d3a92db7f8073aa3242bbeea88db124e3e54040697085acd2be72
```

### `dpkg` source package: `subversion=1.14.5-6build4`

Binary Packages:

- `libsvn1:amd64=1.14.5-6build4`
- `subversion=1.14.5-6build4`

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
$ apt-get source -qq --print-uris subversion=1.14.5-6build4
'http://archive.ubuntu.com/ubuntu/pool/universe/s/subversion/subversion_1.14.5.orig.tar.gz' subversion_1.14.5.orig.tar.gz 11645728 SHA512:a8e9f5bf9f32e4fa9a5873544c9228a392af0b4ec1126389a98cd8830c0644fc9d4b88bcb800c0e2c40bd58517cfaba23d79164c774d2cb3267a897c1d599634
'http://archive.ubuntu.com/ubuntu/pool/universe/s/subversion/subversion_1.14.5.orig.tar.gz.asc' subversion_1.14.5.orig.tar.gz.asc 2382 SHA512:b85c4d6e77194b5edff12e3e57c7d673226253048ddf3b622bb4dee6a8aed9153d3c69477876a7caae9eebe2ff5930e42993e34c8fc33d9fa65f9a57bc005d24
'http://archive.ubuntu.com/ubuntu/pool/universe/s/subversion/subversion_1.14.5-6build4.debian.tar.xz' subversion_1.14.5-6build4.debian.tar.xz 300776 SHA512:a11390b2796ea7f46afb62d292ca1b6633a85b756c9b961fcbec8d9583d3b711f72dc498188274da8d8089e9ed51c24d4c40f02588735932e8c85502c89cb216
'http://archive.ubuntu.com/ubuntu/pool/universe/s/subversion/subversion_1.14.5-6build4.dsc' subversion_1.14.5-6build4.dsc 3720 SHA512:1aa1b3e3b62421c3da0b297c39b77a4c7214d5d805d0d969a8ae47432563e8befe5e8fd36b2ce0f82a3a556cfeb62aeb67e2c45dfc8db7ad52521b46a9bd51df
```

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
'http://archive.ubuntu.com/ubuntu/pool/main/s/sysprof/sysprof_51.0-2.dsc' sysprof_51.0-2.dsc 3766 SHA512:dcfb97f6dc862b4b4ab25172d9527f1d4f384620217fad22e35d0b610c07dcc2d61502c7744ea49ac1981f50edd315d17fe57d1d6eff7d9693f1ff214bacaf39
'http://archive.ubuntu.com/ubuntu/pool/main/s/sysprof/sysprof_51.0.orig.tar.xz' sysprof_51.0.orig.tar.xz 1331800 SHA512:110840fa6a2f87a8eaa7424dc9d1fcd4cbc60345216dda856eeeeccec042e94d25e9c4587c083339a57d736f77f8e550d0a83eaceefbcac32750f98b4d19dc88
'http://archive.ubuntu.com/ubuntu/pool/main/s/sysprof/sysprof_51.0-2.debian.tar.xz' sysprof_51.0-2.debian.tar.xz 17084 SHA512:5b0af0ef709d07d19580a969757f85baef0b67a580e68376cfc6bf1960aea0a935e602c7669ec83e4e5eb8f6997e201d4885724094c7e231421a61bf7082e20f
```

### `dpkg` source package: `systemd=262.1-1ubuntu1`

Binary Packages:

- `libsystemd-shared:amd64=262.1-1ubuntu1`
- `libsystemd0:amd64=262.1-1ubuntu1`
- `libudev1:amd64=262.1-1ubuntu1`
- `systemd=262.1-1ubuntu1`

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

**WARNING:** unable to find source (`apt-get source` failed or returned no results)!  
This is *usually* due to a new package version being released and the old version being removed.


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

### `dpkg` source package: `tiff=4.7.2-1ubuntu1`

Binary Packages:

- `libtiff-dev:amd64=4.7.2-1ubuntu1`
- `libtiff6:amd64=4.7.2-1ubuntu1`
- `libtiffxx6:amd64=4.7.2-1ubuntu1`

Licenses: (parsed from: `/usr/share/doc/libtiff-dev/copyright`, `/usr/share/doc/libtiff6/copyright`, `/usr/share/doc/libtiffxx6/copyright`)

- `Hylafax`

Source:

```console
$ apt-get source -qq --print-uris tiff=4.7.2-1ubuntu1
'http://archive.ubuntu.com/ubuntu/pool/main/t/tiff/tiff_4.7.2.orig.tar.bz2' tiff_4.7.2.orig.tar.bz2 2250440 SHA512:bd8eba6f43ac1206cfb93350da1beb27f846855dc6d51421ff4115f1c521801b01fcf34e19a680072a8ef43cd46eee76c0ab20e84cef9bea615d125eed45bba6
'http://archive.ubuntu.com/ubuntu/pool/main/t/tiff/tiff_4.7.2-1ubuntu1.debian.tar.xz' tiff_4.7.2-1ubuntu1.debian.tar.xz 23160 SHA512:7501341b9fe81e0bfddd20ae0c6de3e1fa14e8d597046d6e37178bf49a3cb34406576048747bc0b254d92e9e0e79f49f027276e8aa343e124019c39e126cf954
'http://archive.ubuntu.com/ubuntu/pool/main/t/tiff/tiff_4.7.2-1ubuntu1.dsc' tiff_4.7.2-1ubuntu1.dsc 2375 SHA512:687e1d431289cacde577ead83124127d135a29c2d62839f69a38b4d075fee924c1d37fba371739cdc1ceaf0d228893cbf4a5f6beb43167a38c38568c9c9ed5f9
```

### `dpkg` source package: `tzdata=2026f-1ubuntu1`

Binary Packages:

- `tzdata=2026f-1ubuntu1`

Licenses: (parsed from: `/usr/share/doc/tzdata/copyright`)

- `ICU`
- `public-domain`

Source:

```console
$ apt-get source -qq --print-uris tzdata=2026f-1ubuntu1
'http://archive.ubuntu.com/ubuntu/pool/main/t/tzdata/tzdata_2026f.orig.tar.gz' tzdata_2026f.orig.tar.gz 483310 SHA512:26189803c8b3e903dcc467404e2feefb7d190cb1870249a23577ce31e9dcbf187e4704e0b45c8d1366d1c501bb5b53a2e80f8e2828b2163be15e532f6acab52d
'http://archive.ubuntu.com/ubuntu/pool/main/t/tzdata/tzdata_2026f.orig.tar.gz.asc' tzdata_2026f.orig.tar.gz.asc 833 SHA512:aed0040524675722dc7315f9afb6e091c68d54b396fbb553f22954a527d028f32f0a6e4ff12dd433cbf54ccbb29370be8a26ebd5aaa1b85361f7d2184b93b2a7
'http://archive.ubuntu.com/ubuntu/pool/main/t/tzdata/tzdata_2026f-1ubuntu1.debian.tar.xz' tzdata_2026f-1ubuntu1.debian.tar.xz 191700 SHA512:5b76d4154fd7be033da180e287ac169b175090bcf1d8bb16405baaf1235c081a17279c8c9fe38416704db915695465dfaa986433035a9efb23600026bf22cbc2
'http://archive.ubuntu.com/ubuntu/pool/main/t/tzdata/tzdata_2026f-1ubuntu1.dsc' tzdata_2026f-1ubuntu1.dsc 2680 SHA512:61b0569c3da47f9f9d2014c4874ba9736ef2f8ff7576d6901e2355c855fc3abaf486933239697d90752a36b962bfc341ebe02cf1aad4669f9b29dc5a6dac74dc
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

### `dpkg` source package: `ucf=3.0056`

Binary Packages:

- `ucf=3.0056`

Licenses: (parsed from: `/usr/share/doc/ucf/copyright`)

- `GPL-2`
- `GPL-2+`

Source:

```console
$ apt-get source -qq --print-uris ucf=3.0056
'http://archive.ubuntu.com/ubuntu/pool/main/u/ucf/ucf_3.0056.dsc' ucf_3.0056.dsc 1595 SHA512:ac1432b15c314049401c663887d1dcda90c1dd3d2bbb5188a808ed099212d25c861edecaae5ced2084cbf94c5e9f0d8fbf02e10df4271dc8847a467dd3a57a50
'http://archive.ubuntu.com/ubuntu/pool/main/u/ucf/ucf_3.0056.tar.xz' ucf_3.0056.tar.xz 81856 SHA512:7d1c21b329e31beb4df3ea588eb6a32ff4ecda186706e20f96f3857c866b865ae5ddef1f34b74681fff42df571b4572c364038a4832ff0a4feb1533c96183117
```

### `dpkg` source package: `unbound=1.25.1-1ubuntu5`

Binary Packages:

- `libunbound8:amd64=1.25.1-1ubuntu5`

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
$ apt-get source -qq --print-uris unbound=1.25.1-1ubuntu5
'http://archive.ubuntu.com/ubuntu/pool/main/u/unbound/unbound_1.25.1.orig.tar.gz' unbound_1.25.1.orig.tar.gz 6832247 SHA512:a536ff1d9b637e4ffa46ab498919ddf089b4498e65c748748c4920a6da52e1f5bacfbba9ac1dc47798d168e2ea64a7ae7ea2a581464d1fcabae241a6e38c8d13
'http://archive.ubuntu.com/ubuntu/pool/main/u/unbound/unbound_1.25.1-1ubuntu5.debian.tar.xz' unbound_1.25.1-1ubuntu5.debian.tar.xz 57844 SHA512:9513561278c8e41f196562f4e6a879849f56ddf961b65117ace0d943034c4caedca40b6959c78b52cca8fe6ceb464ce78baa513881b5080f3bc148e446df3228
'http://archive.ubuntu.com/ubuntu/pool/main/u/unbound/unbound_1.25.1-1ubuntu5.dsc' unbound_1.25.1-1ubuntu5.dsc 3215 SHA512:cff4d8be9e9fdb2184559b4eaa51e8c1b26fc1e02564422d8e2d6eaef25f8b77f8c651520af7ac84803a2fe4713ef02e8e2487ec696974acdd6c90e4988eaf5e
```

### `dpkg` source package: `unzip=6.0-31ubuntu1`

Binary Packages:

- `unzip=6.0-31ubuntu1`

**WARNING:** unable to detect licenses! (package likely not compliant with DEP-5)  
If source is available (seen below), check the contents of `debian/copyright` within it.


Source:

```console
$ apt-get source -qq --print-uris unzip=6.0-31ubuntu1
'http://archive.ubuntu.com/ubuntu/pool/main/u/unzip/unzip_6.0.orig.tar.gz' unzip_6.0.orig.tar.gz 1376845 SHA512:0694e403ebc57b37218e00ec1a406cae5cc9c5b52b6798e0d4590840b6cdbf9ddc0d9471f67af783e960f8fa2e620394d51384257dca23d06bcd90224a80ce5d
'http://archive.ubuntu.com/ubuntu/pool/main/u/unzip/unzip_6.0-31ubuntu1.debian.tar.xz' unzip_6.0-31ubuntu1.debian.tar.xz 49396 SHA512:b6d8531ea3be16339e6999d89f0669d35448800ad1e5f81678e09d6158c578bad2b439adf8554da518c98affc02cb5c3a1e10cc8ec476745776739b9183fd7ea
'http://archive.ubuntu.com/ubuntu/pool/main/u/unzip/unzip_6.0-31ubuntu1.dsc' unzip_6.0-31ubuntu1.dsc 1987 SHA512:23e5930b43a4c86e5e8ec5d290eb4c952e6e6f7f217dc2037834ca2198a6a732257adef8115f313172a68d1a4b6631d91c26888bc61f34618b6644576da06b55
```

### `dpkg` source package: `upki=1.0.0~beta.3+repack-0ubuntu2`

Binary Packages:

- `libupki-dev:amd64=1.0.0~beta.3+repack-0ubuntu2`
- `libupki-openssl-dev:amd64=1.0.0~beta.3+repack-0ubuntu2`
- `libupki-openssl1:amd64=1.0.0~beta.3+repack-0ubuntu2`
- `libupki1:amd64=1.0.0~beta.3+repack-0ubuntu2`

Licenses: (parsed from: `/usr/share/doc/libupki-dev/copyright`, `/usr/share/doc/libupki-openssl-dev/copyright`, `/usr/share/doc/libupki-openssl1/copyright`, `/usr/share/doc/libupki1/copyright`)

- `Apache-2`
- `Apache-2 with LLVM exception`
- `Apache-2.0`
- `BSD-2-clause`
- `BSD-2-clause-futures-channel`
- `BSD-3-clause`
- `BSD-3-clause-aws-lc-sys`
- `BSD-3-clause-minimal-lexical`
- `BSD-3-clause-num-bigint`
- `BSD-4-clause`
- `BSL-1.0`
- `CC0-1.0`
- `CDLA-Permissive-2.0`
- `Expat`
- `Expat,`
- `GPL-2`
- `GPL-2+`
- `ISC`
- `ISC,`
- `ISC-rustls-webpki`
- `MIT-0`
- `MPL-2`
- `MPL-2.0`
- `SunPro`
- `Unicode-3.0`
- `Unicode-DFS-2016`
- `Unlicense`
- `Zlib`
- `filtered`

Source:

```console
$ apt-get source -qq --print-uris upki=1.0.0~beta.3+repack-0ubuntu2
'http://archive.ubuntu.com/ubuntu/pool/main/u/upki/upki_1.0.0%7ebeta.3%2brepack.orig-rust-vendor.tar.xz' upki_1.0.0~beta.3+repack.orig-rust-vendor.tar.xz 18094320 SHA512:db871ca1f55513ef0c815e9d98094eaa1ffd4ea8c96ad2a23387cc33bf770e61255dc65c3c20117d665b8ea4f43cc62bb5a053697d6e908eb83d69ce3b589dcd
'http://archive.ubuntu.com/ubuntu/pool/main/u/upki/upki_1.0.0%7ebeta.3%2brepack.orig.tar.gz' upki_1.0.0~beta.3+repack.orig.tar.gz 511577 SHA512:ca497070ff1495523ecbf328f79d4c58d6e77ed7080acf5c7ccd2d49ca322d54fbbd53c0bb6dcff2cf7f082bb015969f959ba2841e1c779154f953beeec4c261
'http://archive.ubuntu.com/ubuntu/pool/main/u/upki/upki_1.0.0%7ebeta.3%2brepack-0ubuntu2.debian.tar.xz' upki_1.0.0~beta.3+repack-0ubuntu2.debian.tar.xz 47364 SHA512:e0019a5d7122dfb211a57dd51036efdaf8b36e79226438395ca678d1c819546171ddf105baffcd3695408f2a37c3fca06c1e4ab6d6fcff8d6cd07aba3d0ea4df
'http://archive.ubuntu.com/ubuntu/pool/main/u/upki/upki_1.0.0%7ebeta.3%2brepack-0ubuntu2.dsc' upki_1.0.0~beta.3+repack-0ubuntu2.dsc 7722 SHA512:c3a5aa0724ed70915510aa4157a94cdf97a1ac1644441b5ada9e93c880efad5c2403e79e6e11b1a1eeaaecc90ec59969a9d68fbbf43dea396344c7330559dac2
```

### `dpkg` source package: `utf8proc=2.11.3-2`

Binary Packages:

- `libutf8proc3:amd64=2.11.3-2`

Licenses: (parsed from: `/usr/share/doc/libutf8proc3/copyright`)

- `Expat`
- `Unicode`

Source:

```console
$ apt-get source -qq --print-uris utf8proc=2.11.3-2
'http://archive.ubuntu.com/ubuntu/pool/universe/u/utf8proc/utf8proc_2.11.3-2.dsc' utf8proc_2.11.3-2.dsc 2284 SHA512:28259a92a8e7f0192d480c8daa59c9883484afa7a32b9362e2ad06c62d9ebdfaf5b982d20ccf836edb86c21239e8016b758997e55314cb49563ccc357a08b1ec
'http://archive.ubuntu.com/ubuntu/pool/universe/u/utf8proc/utf8proc_2.11.3.orig.tar.gz' utf8proc_2.11.3.orig.tar.gz 202535 SHA512:148701fce506d076f03497b6d085f1993eff743debad4a2f6d3cbac91e19a5c22d9938245bdb460c1b22b51842c7416c42124db7416c684ee63d622490baac0e
'http://archive.ubuntu.com/ubuntu/pool/universe/u/utf8proc/utf8proc_2.11.3-2.debian.tar.xz' utf8proc_2.11.3-2.debian.tar.xz 6212 SHA512:b4f6608aadd0805ebe306f2591e8ca69366118da5fa34960c847a212c1cc27f2d2a832bcabeb48d4e1ba000a1067f16d8895c65d041645fa65795915931e8cc9
```

### `dpkg` source package: `util-linux=2.42.2-1ubuntu2`

Binary Packages:

- `bsdutils=1:2.42.2-1ubuntu2`
- `libblkid-dev:amd64=2.42.2-1ubuntu2`
- `libblkid1:amd64=2.42.2-1ubuntu2`
- `libmount-dev:amd64=2.42.2-1ubuntu2`
- `libmount1:amd64=2.42.2-1ubuntu2`
- `libsmartcols1:amd64=2.42.2-1ubuntu2`
- `libuuid1:amd64=2.42.2-1ubuntu2`
- `login=1:4.16.0-2+really2.42.2-1ubuntu2`
- `mount=2.42.2-1ubuntu2`
- `util-linux=2.42.2-1ubuntu2`
- `uuid-dev:amd64=2.42.2-1ubuntu2`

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
$ apt-get source -qq --print-uris util-linux=2.42.2-1ubuntu2
'http://archive.ubuntu.com/ubuntu/pool/main/u/util-linux/util-linux_2.42.2.orig.tar.xz' util-linux_2.42.2.orig.tar.xz 10658220 SHA512:7415add0be2930654e322830808dde03ff6d511bd357f0679e6b6287a13ca79fe58ce4ac05edef86b76fb381b3a36ca2da9d3c31b5dc0a1d889c203156a57277
'http://archive.ubuntu.com/ubuntu/pool/main/u/util-linux/util-linux_2.42.2-1ubuntu2.debian.tar.xz' util-linux_2.42.2-1ubuntu2.debian.tar.xz 110976 SHA512:cac51232eecf2ad3d30bf6b64e0ac4b592c4dff5b4baf053c6d5e4828cc5cc3a2b5516962be723e256e66f6f687afa2e38b1c1785151231245c6db7c6abb90a4
'http://archive.ubuntu.com/ubuntu/pool/main/u/util-linux/util-linux_2.42.2-1ubuntu2.dsc' util-linux_2.42.2-1ubuntu2.dsc 5431 SHA512:0f2c7a77344a6da25873eb48d82851f58314056b2bd4894342782531b37984d010f57e0e08b7f74b05ab3db2fc6443c79a07db63dbc1e13b319f155b2de28502
```

### `dpkg` source package: `wget=1.25.0-3ubuntu1`

Binary Packages:

- `wget=1.25.0-3ubuntu1`

Licenses: (parsed from: `/usr/share/doc/wget/copyright`)

- `GFDL-1.2`
- `GPL-3`

Source:

```console
$ apt-get source -qq --print-uris wget=1.25.0-3ubuntu1
'http://archive.ubuntu.com/ubuntu/pool/main/w/wget/wget_1.25.0.orig.tar.gz' wget_1.25.0.orig.tar.gz 5263736 SHA512:a7ce33c07a1a206a8574b6e9ea7cc5292315df0914edbcf05a014d35ae9e3d24699a46818b409b884ada57428cf30502f4bbb3767cae2c6934e4e7fb2d0c5036
'http://archive.ubuntu.com/ubuntu/pool/main/w/wget/wget_1.25.0-3ubuntu1.debian.tar.xz' wget_1.25.0-3ubuntu1.debian.tar.xz 37484 SHA512:e4dd6643244888f734b93af342622649de1e171d9b60214756e94b543b9921e7838bf8e690663c42b0f4c72d9bd817a8f14de5235cec1ef3ccc3768117532022
'http://archive.ubuntu.com/ubuntu/pool/main/w/wget/wget_1.25.0-3ubuntu1.dsc' wget_1.25.0-3ubuntu1.dsc 2139 SHA512:2b0a0e74be54b6585d15c90320dc1b01378678cce1f918ceceb8c0f8669defbc58a5c1df5d7d390fb312363e9b5372424183032d64b2f27335cc6c3c2575ff33
```

### `dpkg` source package: `xorg-sgml-doctools=1:1.12.1-1`

Binary Packages:

- `xorg-sgml-doctools=1:1.12.1-1`

Licenses: (parsed from: `/usr/share/doc/xorg-sgml-doctools/copyright`)

- `MIT`
- `Redhat`

Source:

```console
$ apt-get source -qq --print-uris xorg-sgml-doctools=1:1.12.1-1
'http://archive.ubuntu.com/ubuntu/pool/main/x/xorg-sgml-doctools/xorg-sgml-doctools_1.12.1-1.dsc' xorg-sgml-doctools_1.12.1-1.dsc 2372 SHA512:1c03e5a8b20f6c212c7bf9cd4d87114e02de951d8c39087720e8ad69e8dd1deb661f60845350a1dcadd7cf08f12ddf3f0b5070a4096fe1615ce641ed72696e8b
'http://archive.ubuntu.com/ubuntu/pool/main/x/xorg-sgml-doctools/xorg-sgml-doctools_1.12.1.orig.tar.xz' xorg-sgml-doctools_1.12.1.orig.tar.xz 107832 SHA512:82a202a97da4d705d70e3a1865c5cc47f1007d32a239513f52e6e63912ce0363fbeafabbec36ad008d3f7df15f03c27a4f004e9b1da93eed0f7e5b3f27f7c4cf
'http://archive.ubuntu.com/ubuntu/pool/main/x/xorg-sgml-doctools/xorg-sgml-doctools_1.12.1.orig.tar.xz.asc' xorg-sgml-doctools_1.12.1.orig.tar.xz.asc 566 SHA512:a203fa62742bce9fbb2c9a9a14afe17aa32db17d1994fd473e50785d76ca9068ecd2a86b754ca73836bb73019d40b804e33aa94306196a1803397bedc06bd3dc
'http://archive.ubuntu.com/ubuntu/pool/main/x/xorg-sgml-doctools/xorg-sgml-doctools_1.12.1-1.debian.tar.xz' xorg-sgml-doctools_1.12.1-1.debian.tar.xz 7128 SHA512:61589fd0a4a190247b29b9c964e495d4e39e882dac254e3c7e98a5ed3de9bbea608564720c4ef7cc10a738fe84f283f29a3b9e0ef351c42d65342234a22fd417
```

### `dpkg` source package: `xorg=1:7.7+26ubuntu2`

Binary Packages:

- `x11-common=1:7.7+26ubuntu2`

Licenses: (parsed from: `/usr/share/doc/x11-common/copyright`)

- `GPL`

Source:

```console
$ apt-get source -qq --print-uris xorg=1:7.7+26ubuntu2
'http://archive.ubuntu.com/ubuntu/pool/main/x/xorg/xorg_7.7%2b26ubuntu2.tar.xz' xorg_7.7+26ubuntu2.tar.xz 240972 SHA512:c9f4592734d487d8302081c7ea491884cceaae8dfa3231679ba62fc3f6a756cba35ae1ba3d1054e9b9665e22dd79350e11145c46a6f3596f48530f91c8b70930
'http://archive.ubuntu.com/ubuntu/pool/main/x/xorg/xorg_7.7%2b26ubuntu2.dsc' xorg_7.7+26ubuntu2.dsc 2047 SHA512:bff58f1faffde3cc4935a32bbd27eafd5973fb9a4943226d063718602390b8ebc6609b0e7bcc8e28385ad43de0565f377b1691f893cf1f91236cffd655e0ce2b
```

### `dpkg` source package: `xorgproto=2025.1-1`

Binary Packages:

- `x11proto-dev=2025.1-1`

Licenses: (parsed from: `/usr/share/doc/x11proto-dev/copyright`)

- `MIT`
- `SGI`

Source:

```console
$ apt-get source -qq --print-uris xorgproto=2025.1-1
'http://archive.ubuntu.com/ubuntu/pool/main/x/xorgproto/xorgproto_2025.1-1.dsc' xorgproto_2025.1-1.dsc 3336 SHA512:f22d44559d37fbb5b2f0a687550221aa12d9bb7debee0aacc1e6519ae95c221184aa6145b9d656f59b19c742ab4e7fa72eca99b9b52d65db250c567c645b52c5
'http://archive.ubuntu.com/ubuntu/pool/main/x/xorgproto/xorgproto_2025.1.orig.tar.gz' xorgproto_2025.1.orig.tar.gz 1127613 SHA512:053504c8fbaf952825c4c179e8de8c3502d816b961bc483b5d4f968a41a89802c71932d8073e7b3e4ffea61bf42596e98599c6ea5c750bb48ee5514916e7e387
'http://archive.ubuntu.com/ubuntu/pool/main/x/xorgproto/xorgproto_2025.1.orig.tar.gz.asc' xorgproto_2025.1.orig.tar.gz.asc 195 SHA512:a71137a374c5bf5786ad9a164c75fb9ae7b5910cb5bd059816721f05bac095bf1e9ae4b075e3d8097b1d95b49120e177fa92e4776f10224ff766217ff2fff591
'http://archive.ubuntu.com/ubuntu/pool/main/x/xorgproto/xorgproto_2025.1-1.diff.gz' xorgproto_2025.1-1.diff.gz 25174 SHA512:1d17a13e4659af704579de2368e952ce8c6bde6bf781335046935bf4d3f6c45de5e37cba4fa576ec02d7e139629b81f25324c0d5ba63c4d4e21e1a9e297c6a78
```

### `dpkg` source package: `xtrans=1.6.0-1build1`

Binary Packages:

- `xtrans-dev=1.6.0-1build1`

**WARNING:** unable to detect licenses! (package likely not compliant with DEP-5)  
If source is available (seen below), check the contents of `debian/copyright` within it.


Source:

```console
$ apt-get source -qq --print-uris xtrans=1.6.0-1build1
'http://archive.ubuntu.com/ubuntu/pool/main/x/xtrans/xtrans_1.6.0.orig.tar.gz' xtrans_1.6.0.orig.tar.gz 239113 SHA512:1165faf7e62ba3a1eb449867b7e626d21f4191a8980ab411ef4bae3875d60333739bb843559b9a1c7e01f7175e18fc9590cd340608d2939a7588989063cecb5f
'http://archive.ubuntu.com/ubuntu/pool/main/x/xtrans/xtrans_1.6.0-1build1.diff.gz' xtrans_1.6.0-1build1.diff.gz 18591 SHA512:0fa8aaa1ef714ea8695e9d1a8e2e5608935d2a8137927422286e395f598d78ef31cfd3eb75e1d38bd8a2f9901d18d0ca1b5d9a599cbcefdb93d2ea6cb4befd1b
'http://archive.ubuntu.com/ubuntu/pool/main/x/xtrans/xtrans_1.6.0-1build1.dsc' xtrans_1.6.0-1build1.dsc 1907 SHA512:bd554110effa9c5047fc48e219b4500ddda9aefcd6a9f62742a7af2a68e4bd20bba2e86de81aa846f8ad97c60f56cf6109a15fbfd71954ff1b24f04cd4fa0f02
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

- `liblzma-dev:amd64=5.8.3-1ubuntu1`
- `liblzma5:amd64=5.8.3-1ubuntu1`
- `xz-utils=5.8.3-1ubuntu1`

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
$ apt-get source -qq --print-uris xz-utils=5.8.3-1ubuntu1
'http://archive.ubuntu.com/ubuntu/pool/main/x/xz-utils/xz-utils_5.8.3.orig.tar.xz' xz-utils_5.8.3.orig.tar.xz 1548064 SHA512:c288f436b211031ca122e9169d85403d4ab8b0500a6542b2d9ba101587e04a4358ab5509f5d15cc7899f1ab3e0118567866ca0508f880007b4af802dedd7068d
'http://archive.ubuntu.com/ubuntu/pool/main/x/xz-utils/xz-utils_5.8.3-1ubuntu1.debian.tar.xz' xz-utils_5.8.3-1ubuntu1.debian.tar.xz 29728 SHA512:85e82cc6d9dd50dde06e88370669c5a11496eb42c8b6269183975526192874913e62aed96661b21fb621b853e27900d69ad4c39aa45f72a62207be77acd56b7b
'http://archive.ubuntu.com/ubuntu/pool/main/x/xz-utils/xz-utils_5.8.3-1ubuntu1.dsc' xz-utils_5.8.3-1ubuntu1.dsc 2646 SHA512:f1caf734189b91321cba966380396a3be8fd628dddddecd01adda44ff6b24868c666155ffd6f62ec91733db041508b4200f2b11ba6f6c4575fb0675ff93a876a
```

### `dpkg` source package: `zlib=1:1.3.dfsg+really1.3.2-3ubuntu2`

Binary Packages:

- `zlib1g:amd64=1:1.3.dfsg+really1.3.2-3ubuntu2`
- `zlib1g-dev:amd64=1:1.3.dfsg+really1.3.2-3ubuntu2`

Licenses: (parsed from: `/usr/share/doc/zlib1g/copyright`, `/usr/share/doc/zlib1g-dev/copyright`)

- `Zlib`

Source:

```console
$ apt-get source -qq --print-uris zlib=1:1.3.dfsg+really1.3.2-3ubuntu2
'http://archive.ubuntu.com/ubuntu/pool/main/z/zlib/zlib_1.3.dfsg%2breally1.3.2.orig.tar.gz' zlib_1.3.dfsg+really1.3.2.orig.tar.gz 1295859 SHA512:6e537c18904e5f7e7495666202c0d731b9374e6b6969fd2d5283801e9d90a177caf6bd28aa6d10162fa0bec0ed1bb05d87f8486326706bb62fec3d191151613e
'http://archive.ubuntu.com/ubuntu/pool/main/z/zlib/zlib_1.3.dfsg%2breally1.3.2-3ubuntu2.debian.tar.xz' zlib_1.3.dfsg+really1.3.2-3ubuntu2.debian.tar.xz 22844 SHA512:c0290685c05d61408be2bbc205c306460a199be30a22130e30c35f14264fe8964f46de990b681c3a73ef9b333c01646afa5a5a067889d268dbdecb8b4cde231e
'http://archive.ubuntu.com/ubuntu/pool/main/z/zlib/zlib_1.3.dfsg%2breally1.3.2-3ubuntu2.dsc' zlib_1.3.dfsg+really1.3.2-3ubuntu2.dsc 2770 SHA512:0bde0a267435fae6f5b4f1978056fb895178fc964f8258774ec0d93c8f9fe474c47f44975b857f6473b2f4a8e86308f42c1e92301c89220e7d10f47955a54083
```
