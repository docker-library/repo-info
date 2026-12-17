# `odoo:20.0-20261215`

## Docker Metadata

- Image ID: `sha256:44b1c5158943d61c44f71375a8606aa8867ca54d025289f5cff2eba3c1b654d5`
- Created: `2026-12-16T02:52:30.230540677Z`
- Virtual Size: ~ 2.4 Gb  
  (total size of all layers on-disk)
- Arch: `linux`/`amd64`
- Entrypoint: `["/entrypoint.sh"]`
- Command: `["odoo"]`
- Environment:
  - `PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin`
  - `LANG=en_US.UTF-8`
  - `ODOO_VERSION=20.0`
  - `ODOO_RC=/etc/odoo/odoo.conf`
- Labels:
  - `maintainer=Odoo S.A. <info@odoo.com>`
  - `org.opencontainers.image.version=24.04`

## `dpkg` (`.deb`-based packages)

### `dpkg` source package: `acl=2.3.2-1build1.1`

Binary Packages:

- `libacl1:amd64=2.3.2-1build1.1`

Licenses: (parsed from: `/usr/share/doc/libacl1/copyright`)

- `GPL-2`
- `GPL-2+`
- `LGPL-2+`
- `LGPL-2.1`

Source:

```console
$ apt-get source -qq --print-uris acl=2.3.2-1build1.1
'http://archive.ubuntu.com/ubuntu/pool/main/a/acl/acl_2.3.2.orig.tar.xz' acl_2.3.2.orig.tar.xz 371680 SHA512:c2d061dbfd28c00cecbc1ae614d67f3138202bf4d39b383f2df4c6a8b10b830f33acec620fb211f268478737dde4037d338a5823af445253cb088c48a135099b
'http://archive.ubuntu.com/ubuntu/pool/main/a/acl/acl_2.3.2.orig.tar.xz.asc' acl_2.3.2.orig.tar.xz.asc 833 SHA512:a425b385e3ce30e7146cf8b143ca269e3edd78af82a21dea76d10ea68215f9abcfb1ed8be24ce3b6dce24e6640df8d5d5f365a47399e37006a66c6a62a41fe41
'http://archive.ubuntu.com/ubuntu/pool/main/a/acl/acl_2.3.2-1build1.1.debian.tar.xz' acl_2.3.2-1build1.1.debian.tar.xz 23472 SHA512:02e1eadeccb773f30f67c40aaf9cef3401cd771870c7aa82e94bcfbdf3f885879abec23a79ad8103e559dcd02b5ab7b92633890040d2b4db1f984a2a4c4aa232
'http://archive.ubuntu.com/ubuntu/pool/main/a/acl/acl_2.3.2-1build1.1.dsc' acl_2.3.2-1build1.1.dsc 2616 SHA512:484c1b046c3d1fa9fc2837cb0612da89ea65fab4ed823ac41b0d7b3fc5deb12d1a30208e24ccc04ae9529a105ddd36d8ead48c22eb14df37f97b1d9e05dfb7bb
```

### `dpkg` source package: `acorn=8.8.1+ds+~cs25.17.7-2`

Binary Packages:

- `node-acorn=8.8.1+ds+~cs25.17.7-2`

Licenses: (parsed from: `/usr/share/doc/node-acorn/copyright`)

- `Apache-2.0`
- `BSD-2-clause`
- `Expat`

Source:

```console
$ apt-get source -qq --print-uris acorn=8.8.1+ds+~cs25.17.7-2
'http://archive.ubuntu.com/ubuntu/pool/universe/a/acorn/acorn_8.8.1%2bds%2b%7ecs25.17.7-2.dsc' acorn_8.8.1+ds+~cs25.17.7-2.dsc 6969 SHA512:6cdfcd6313ffa2facd3fa8abf39467f1eea5739c31c3db8f8cddfec9ce5a13572ad62a36e9e4cdc91d3506461a2a0f3b14ab1fe3689132c50c8cb252cd6969b3
'http://archive.ubuntu.com/ubuntu/pool/universe/a/acorn/acorn_8.8.1%2bds%2b%7ecs25.17.7.orig-acorn-import-assertions.tar.xz' acorn_8.8.1+ds+~cs25.17.7.orig-acorn-import-assertions.tar.xz 3668 SHA512:af24e9ad8d05ee641b036d230275890259087b6807a19bafcb2d7140bcd90a1cabd22362d9381436881c1f8a1a83410999f0131fe4db6870e5257b843647edc1
'http://archive.ubuntu.com/ubuntu/pool/universe/a/acorn/acorn_8.8.1%2bds%2b%7ecs25.17.7.orig-node-acorn-bigint.tar.xz' acorn_8.8.1+ds+~cs25.17.7.orig-node-acorn-bigint.tar.xz 5904 SHA512:f4bcf58aa2205faa32317ed02f73eb0b84c4c829013cc91c5a9b530734042489bfe64b4ffd3a2de32c7d74bb02f1a723eab643ef542f7a2477bdc89ab2cdd257
'http://archive.ubuntu.com/ubuntu/pool/universe/a/acorn/acorn_8.8.1%2bds%2b%7ecs25.17.7.orig-node-acorn-class-fields.tar.xz' acorn_8.8.1+ds+~cs25.17.7.orig-node-acorn-class-fields.tar.xz 6800 SHA512:19a170044251ef6806c20f767a629eda2562aa4d968eed18c3702921523793557191289e92c79abbac4194975706adfcadb2dcf552f75af68a15d9501c301a5f
'http://archive.ubuntu.com/ubuntu/pool/universe/a/acorn/acorn_8.8.1%2bds%2b%7ecs25.17.7.orig-node-acorn-dynamic-import.tar.xz' acorn_8.8.1+ds+~cs25.17.7.orig-node-acorn-dynamic-import.tar.xz 36408 SHA512:233e987e9eb48690fa4a5fa5f3d35c12b32459e8fce6f96b074638d6bb0e36cb4554098b6ef906a01b7c57eff84a435657fa0c26ab4af62820574a7621bd09e5
'http://archive.ubuntu.com/ubuntu/pool/universe/a/acorn/acorn_8.8.1%2bds%2b%7ecs25.17.7.orig-node-acorn-export-ns-from.tar.xz' acorn_8.8.1+ds+~cs25.17.7.orig-node-acorn-export-ns-from.tar.xz 5048 SHA512:b4231da333231091fedb57aded365b1b10dfee96d49394f14a7274c51157ce1d68856ab30338a05ed94af2e6f9f9621845fcd65cca1450133f630db3e8f07ccf
'http://archive.ubuntu.com/ubuntu/pool/universe/a/acorn/acorn_8.8.1%2bds%2b%7ecs25.17.7.orig-node-acorn-globals.tar.xz' acorn_8.8.1+ds+~cs25.17.7.orig-node-acorn-globals.tar.xz 6772 SHA512:b891023c779ea2aeef895266557d153b07d505a3df7c17913c13aa3f12f3398a9a4cab62a6fa26cdd2a7016561abd74fec127cbd9b0f40d7ae0a3b847c1eb22c
'http://archive.ubuntu.com/ubuntu/pool/universe/a/acorn/acorn_8.8.1%2bds%2b%7ecs25.17.7.orig-node-acorn-import-meta.tar.xz' acorn_8.8.1+ds+~cs25.17.7.orig-node-acorn-import-meta.tar.xz 5848 SHA512:2348c51c0a385a9666e5cd039df3fe9886819014af82bd1031ea89ef21b5ec44adbb5f2825f3678a040169a416cadc16313304332dca2033165770b704af3cd0
'http://archive.ubuntu.com/ubuntu/pool/universe/a/acorn/acorn_8.8.1%2bds%2b%7ecs25.17.7.orig-node-acorn-jsx.tar.xz' acorn_8.8.1+ds+~cs25.17.7.orig-node-acorn-jsx.tar.xz 9136 SHA512:27763898f440d47f905b44ffc6b5a4f95f3687dbc69f63223332fac8ea85794ede3cf8454d96ec57f70be6eb43f3b0862dd8f94b9a8627ab1d3f952d7dfedbc0
'http://archive.ubuntu.com/ubuntu/pool/universe/a/acorn/acorn_8.8.1%2bds%2b%7ecs25.17.7.orig-node-acorn-node.tar.xz' acorn_8.8.1+ds+~cs25.17.7.orig-node-acorn-node.tar.xz 5792 SHA512:7e616fbff5444861d61d4e3c34075d302628e2bd720cde4cceefb5604b869d03a9c5b6828779811ed70029063fd415618d9834c1eca037f4f7ec494cb00cde41
'http://archive.ubuntu.com/ubuntu/pool/universe/a/acorn/acorn_8.8.1%2bds%2b%7ecs25.17.7.orig-node-acorn-numeric-separator.tar.xz' acorn_8.8.1+ds+~cs25.17.7.orig-node-acorn-numeric-separator.tar.xz 7032 SHA512:c4e7234f6d2bb705fd1a0f07c17ee50ebed15ba4f182f88ffd954e6bebcf2eca40cac121a7162b12b05581fcf88fa522a7eec0a0da67a59384bc518530a7358a
'http://archive.ubuntu.com/ubuntu/pool/universe/a/acorn/acorn_8.8.1%2bds%2b%7ecs25.17.7.orig-node-acorn-private-class-elements.tar.xz' acorn_8.8.1+ds+~cs25.17.7.orig-node-acorn-private-class-elements.tar.xz 5588 SHA512:e0624f1a35a3bf478dac241ebe19325d2b586a5dde7da8cd3a31075d64310f8865202a800be744162094293a565e16333bcd0c13ecd93ed503d2f7b6c6e9c388
'http://archive.ubuntu.com/ubuntu/pool/universe/a/acorn/acorn_8.8.1%2bds%2b%7ecs25.17.7.orig-node-acorn-private-methods.tar.xz' acorn_8.8.1+ds+~cs25.17.7.orig-node-acorn-private-methods.tar.xz 6312 SHA512:c2ad0324d95a793e60bbe4e7a84fec8c3d1c941db62c4c0d7bf624e311a29b807077ab518730163caa6d3541c794dcddcb7269dfbfe77a48ee26824f950b87a6
'http://archive.ubuntu.com/ubuntu/pool/universe/a/acorn/acorn_8.8.1%2bds%2b%7ecs25.17.7.orig-node-acorn-static-class-features.tar.xz' acorn_8.8.1+ds+~cs25.17.7.orig-node-acorn-static-class-features.tar.xz 6800 SHA512:3b6469e7b96861951c6473270b988b44bc6f895e5cf40689bf07ebd63e5fbd78dae959a5e6604f9f13c7a65413038e9a05b6d681db5ffa462ed35477fa0e55f3
'http://archive.ubuntu.com/ubuntu/pool/universe/a/acorn/acorn_8.8.1%2bds%2b%7ecs25.17.7.orig.tar.xz' acorn_8.8.1+ds+~cs25.17.7.orig.tar.xz 148440 SHA512:ad77cdedaee1d7a3ffdeb869ae193df23b45a060491dc220b0c8370e060a7def21c7ba8c916048bcce646f92f7fb0c26e1de2465016bff1d8f0677b34d0ae3be
'http://archive.ubuntu.com/ubuntu/pool/universe/a/acorn/acorn_8.8.1%2bds%2b%7ecs25.17.7-2.debian.tar.xz' acorn_8.8.1+ds+~cs25.17.7-2.debian.tar.xz 16632 SHA512:3ae137490926d734770a8c902483efd6eabf6aa7bc1774cec1980110f235ebbc393ff814b67e6f38f28e12e1893dd878a3b7680a77fffea45855548f1adb023c
```

### `dpkg` source package: `adduser=3.137ubuntu1`

Binary Packages:

- `adduser=3.137ubuntu1`

Licenses: (parsed from: `/usr/share/doc/adduser/copyright`)

- `GPL-2`
- `GPL-2+`

Source:

```console
$ apt-get source -qq --print-uris adduser=3.137ubuntu1
'http://archive.ubuntu.com/ubuntu/pool/main/a/adduser/adduser_3.137ubuntu1.dsc' adduser_3.137ubuntu1.dsc 1862 SHA512:4e32edd8d12689bc8f6fb2b5280b0504bbd19bdd963cebb32a016d87fbeb837cbfb9c4c544b37943adf346d33137c684936591ccbf5c89856a91f2777f00ae49
'http://archive.ubuntu.com/ubuntu/pool/main/a/adduser/adduser_3.137ubuntu1.tar.xz' adduser_3.137ubuntu1.tar.xz 280408 SHA512:46979160ef2f6b85097958cd11e549ae48efa24e1719155fd90ae7b322c0adac087cac7d0a709cd084ee11557575b05dfde89a9d63bcfd80fb47779c41098d48
```

### `dpkg` source package: `apt=2.8.4ubuntu0.1`

Binary Packages:

- `apt=2.8.4ubuntu0.1`
- `libapt-pkg6.0t64:amd64=2.8.4ubuntu0.1`

Licenses: (parsed from: `/usr/share/doc/apt/copyright`, `/usr/share/doc/libapt-pkg6.0t64/copyright`)

- `BSD-3-clause`
- `Expat`
- `GPL-2`
- `GPL-2+`

Source:

```console
$ apt-get source -qq --print-uris apt=2.8.4ubuntu0.1
'http://archive.ubuntu.com/ubuntu/pool/main/a/apt/apt_2.8.4ubuntu0.1.tar.xz' apt_2.8.4ubuntu0.1.tar.xz 2355692 SHA512:0a6946d1e02ca0862da42bccb41ee5f69e265a5896e8b05130590cd9e79664486974bfcc23e923444f06ea86a1b28fa70b09f4a8a677611a1aebcea0041289f7
'http://archive.ubuntu.com/ubuntu/pool/main/a/apt/apt_2.8.4ubuntu0.1.dsc' apt_2.8.4ubuntu0.1.dsc 3017 SHA512:501f4e2627ff85a4886cf6ed870cc972d3470c2b73660a179f993dda9ad621529c3421394025f4749b6725f785a6b1119d58386c756cfa02aa483484b2028070
```

### `dpkg` source package: `asn1crypto=1.5.1-3`

Binary Packages:

- `python3-asn1crypto=1.5.1-3`

Licenses: (parsed from: `/usr/share/doc/python3-asn1crypto/copyright`)

- `Expat`

Source:

```console
$ apt-get source -qq --print-uris asn1crypto=1.5.1-3
'http://archive.ubuntu.com/ubuntu/pool/universe/a/asn1crypto/asn1crypto_1.5.1-3.dsc' asn1crypto_1.5.1-3.dsc 1812 SHA512:77b1c70516520016fd752840600d709f536314686963d39a009ba9af7698612d658c0e8ee2b00ca461267881dad8e0ff040e97b83789e44456d9c643c6ca9995
'http://archive.ubuntu.com/ubuntu/pool/universe/a/asn1crypto/asn1crypto_1.5.1.orig.tar.gz' asn1crypto_1.5.1.orig.tar.gz 121080 SHA512:6b75e77c29c90577e0a7fc85972a60d324c3450e4257918caa4307a997a5ce7abc5c7cefa0bbf693592f4dceb8bc5c87f8fe6df1185d0f2dca18511d9d747859
'http://archive.ubuntu.com/ubuntu/pool/universe/a/asn1crypto/asn1crypto_1.5.1-3.debian.tar.xz' asn1crypto_1.5.1-3.debian.tar.xz 2888 SHA512:e64e5baa006961a54565f2f27a08913c2ece1829568d5bae3783d0924035d769383402ae67b30a988b5be4fe8b2750b020fb2c8b0e58b8451bb1b24141384707
```

### `dpkg` source package: `attr=1:2.5.2-1ubuntu0.1`

Binary Packages:

- `libattr1:amd64=1:2.5.2-1ubuntu0.1`

Licenses: (parsed from: `/usr/share/doc/libattr1/copyright`)

- `GPL-2`
- `GPL-2+`
- `LGPL-2+`
- `LGPL-2.1`

Source:

```console
$ apt-get source -qq --print-uris attr=1:2.5.2-1ubuntu0.1
'http://archive.ubuntu.com/ubuntu/pool/main/a/attr/attr_2.5.2.orig.tar.xz' attr_2.5.2.orig.tar.xz 334180 SHA512:f587ea544effb7cfed63b3027bf14baba2c2dbe3a9b6c0c45fc559f7e8cb477b3e9a4a826eae30f929409468c50d11f3e7dc6d2500f41e1af8662a7e96a30ef3
'http://archive.ubuntu.com/ubuntu/pool/main/a/attr/attr_2.5.2.orig.tar.xz.asc' attr_2.5.2.orig.tar.xz.asc 833 SHA512:16362013313d055dec307bcf755a9846f5153a78309a499f8cac4ff57a2154de2bc8f3b1400e81dba7a0bf0c67aa02a5d464898ed6e4aa721b64ec95fd313968
'http://archive.ubuntu.com/ubuntu/pool/main/a/attr/attr_2.5.2-1ubuntu0.1.debian.tar.xz' attr_2.5.2-1ubuntu0.1.debian.tar.xz 39340 SHA512:c0f04d794d7d52614c587a9e639930efbfc7d661270279d980be01b112aba7601c3db4204b6dca3dc27c5b44bf7a724d923eef88319c5bf7d73e96b95804b5b4
'http://archive.ubuntu.com/ubuntu/pool/main/a/attr/attr_2.5.2-1ubuntu0.1.dsc' attr_2.5.2-1ubuntu0.1.dsc 2592 SHA512:97cbe8f3d60d4760fbf6e1813d0a8da07357368bd8377f19fa8b808e6fad761adde5b27c2108f5a7c34eaf13eef09682cd3cb2534e1e8620dad9f629bfe2a9fb
```

### `dpkg` source package: `audit=1:3.1.2-2.1ubuntu0.1`

Binary Packages:

- `libaudit-common=1:3.1.2-2.1ubuntu0.1`
- `libaudit1:amd64=1:3.1.2-2.1ubuntu0.1`

Licenses: (parsed from: `/usr/share/doc/libaudit-common/copyright`, `/usr/share/doc/libaudit1/copyright`)

- `GPL-1`
- `GPL-2`
- `LGPL-2.1`

Source:

```console
$ apt-get source -qq --print-uris audit=1:3.1.2-2.1ubuntu0.1
'http://archive.ubuntu.com/ubuntu/pool/main/a/audit/audit_3.1.2.orig.tar.gz' audit_3.1.2.orig.tar.gz 1219860 SHA512:a97003a294ed3671df01e2952688e7d5eef59a35f6891feb53e67c4c7eab9ae8c2d18de41a5b5b20e0ad7156fac93aec05f32f6bc5eea706b42b6f27f676446a
'http://archive.ubuntu.com/ubuntu/pool/main/a/audit/audit_3.1.2-2.1ubuntu0.1.debian.tar.xz' audit_3.1.2-2.1ubuntu0.1.debian.tar.xz 19524 SHA512:1c0f7246a1ce1916f801df70de17bd7df99313476cf5afdbce1859287874fc8b5245ad117848a28f6942e12a03360b51b4d242bb8243501455994c8449b86007
'http://archive.ubuntu.com/ubuntu/pool/main/a/audit/audit_3.1.2-2.1ubuntu0.1.dsc' audit_3.1.2-2.1ubuntu0.1.dsc 2902 SHA512:35e6be715483be88c4d36fb7db287948f25da0737abf87036036d18552eff4b69b4ce18962fbd43f062965aba1a1be4fd20ff4a59249fc5803790b321386bc4b
```

### `dpkg` source package: `base-files=13ubuntu10.5`

Binary Packages:

- `base-files=13ubuntu10.5`

Licenses: (parsed from: `/usr/share/doc/base-files/copyright`)

- `GPL`

Source:

```console
$ apt-get source -qq --print-uris base-files=13ubuntu10.5
'http://archive.ubuntu.com/ubuntu/pool/main/b/base-files/base-files_13ubuntu10.5.tar.xz' base-files_13ubuntu10.5.tar.xz 94204 SHA512:7d124fed72116c367991dc0dbbf4b686d7243668f0ea1b7e47c1d596bdb5936099b8fa7be92ab65479c8687774711af8a7e8a0da8136552af2ac70d79467210c
'http://archive.ubuntu.com/ubuntu/pool/main/b/base-files/base-files_13ubuntu10.5.dsc' base-files_13ubuntu10.5.dsc 1625 SHA512:378fbb7cc2bb06c59c46f1a60eb8d976cd5d16d6cafce555b98c8fd15e2800c0977f422b35c952d8d424311a5592f7606ccc595cb2f7ad1d84d69ef89ac7a064
```

### `dpkg` source package: `base-passwd=3.6.3build1`

Binary Packages:

- `base-passwd=3.6.3build1`

Licenses: (parsed from: `/usr/share/doc/base-passwd/copyright`)

- `GPL-2`
- `public-domain`

Source:

```console
$ apt-get source -qq --print-uris base-passwd=3.6.3build1
'http://archive.ubuntu.com/ubuntu/pool/main/b/base-passwd/base-passwd_3.6.3build1.dsc' base-passwd_3.6.3build1.dsc 1779 SHA512:b22ef01978e2b6aed82e54c28b7f06550cc0a41518f1561054148df9d3adb567e203b793e532924a9ae27201c5a2a31fef149f77217d06d8b12f8fce05e2f34d
'http://archive.ubuntu.com/ubuntu/pool/main/b/base-passwd/base-passwd_3.6.3build1.tar.xz' base-passwd_3.6.3build1.tar.xz 58252 SHA512:981b05acb6727b32fe343e761eeacee2a2061da3802999de7e10f95dfae3fdb0bd52b96001e13bf302f7be137ac6b85d6d36041ee29b9eb62f6fa21622a00ac9
```

### `dpkg` source package: `bash=5.2.21-2ubuntu4`

Binary Packages:

- `bash=5.2.21-2ubuntu4`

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
$ apt-get source -qq --print-uris bash=5.2.21-2ubuntu4
'http://archive.ubuntu.com/ubuntu/pool/main/b/bash/bash_5.2.21-2ubuntu4.dsc' bash_5.2.21-2ubuntu4.dsc 2437 SHA512:7e783b1a20b339b2c15070e1cf3419a10e94a17c9dda520025b6eeb07f285dcbe8455aa1647254fc422cb314dd1382ef97c65cab088793de699d4714f65eaa0d
'http://archive.ubuntu.com/ubuntu/pool/main/b/bash/bash_5.2.21.orig.tar.xz' bash_5.2.21.orig.tar.xz 5598816 SHA512:ccfd5201ebc32feb302db324868bec42a525a6b08176c77e16feb191fcd6ee4240182dcad783e6e3f010c6d33f356b2c628758f0387ef488ab8b3f932e54babb
'http://archive.ubuntu.com/ubuntu/pool/main/b/bash/bash_5.2.21-2ubuntu4.debian.tar.xz' bash_5.2.21-2ubuntu4.debian.tar.xz 94124 SHA512:cbe580880995984a6ceb6c980d2fa87bbb1ace85d834a147ce39eaf44692af654c2c537716a19c8ed21b20e8abad9240d3f3349cc51020aeba2cd6e490802725
```

### `dpkg` source package: `beautifulsoup4=4.12.3-1`

Binary Packages:

- `python3-bs4=4.12.3-1`

Licenses: (parsed from: `/usr/share/doc/python3-bs4/copyright`)

- `BSD-2-Clause`
- `BSD-2-clause`
- `Expat`
- `public-domain`

Source:

```console
$ apt-get source -qq --print-uris beautifulsoup4=4.12.3-1
'http://archive.ubuntu.com/ubuntu/pool/main/b/beautifulsoup4/beautifulsoup4_4.12.3-1.dsc' beautifulsoup4_4.12.3-1.dsc 1865 SHA512:962055e4e057aef2da1b992cbca79408504a7f472a8081436f2a17940d5e17e9971c7b2919ed1bf96e63c406027cb6f2673237b8376222cca068154e201abd38
'http://archive.ubuntu.com/ubuntu/pool/main/b/beautifulsoup4/beautifulsoup4_4.12.3.orig.tar.gz' beautifulsoup4_4.12.3.orig.tar.gz 581181 SHA512:b5b6cc9f64a97fa52b9a2ee1265aa215db476e705d3d79e49301de7e8d36c56c96924cb440eec0715f7ec75c5ddf4c1ade9d6cef7cdc9bf9e37125ac6eb50837
'http://archive.ubuntu.com/ubuntu/pool/main/b/beautifulsoup4/beautifulsoup4_4.12.3-1.debian.tar.xz' beautifulsoup4_4.12.3-1.debian.tar.xz 7948 SHA512:1bf6799644d09369641b8ab641325a8a44ca9ab8f5e3fc8a2085bbb8805ae70907e274d8d83d42e661508c7ede4cecff1e693ea65f67f193262eccb4108b2cb4
```

### `dpkg` source package: `brotli=1.1.0-2ubuntu0.1`

Binary Packages:

- `libbrotli1:amd64=1.1.0-2ubuntu0.1`

Licenses: (parsed from: `/usr/share/doc/libbrotli1/copyright`)

- `MIT`

Source:

```console
$ apt-get source -qq --print-uris brotli=1.1.0-2ubuntu0.1
'http://archive.ubuntu.com/ubuntu/pool/main/b/brotli/brotli_1.1.0.orig.tar.gz' brotli_1.1.0.orig.tar.gz 512036 SHA512:7a94f8b1ca1d3a411c6b5681bd2ed66183468f7b37a24741601d77ed4353577805de84c810dd26086d4afe6b11bfc4791db3ba7f6f9986bc7acbb8e9b43f488b
'http://archive.ubuntu.com/ubuntu/pool/main/b/brotli/brotli_1.1.0-2ubuntu0.1.debian.tar.xz' brotli_1.1.0-2ubuntu0.1.debian.tar.xz 7892 SHA512:08e6beffd48b4410fcb736359fdf5f6e0f229f89e74dbdf1d3e51a3c619a463b2836c88bb39a259aaad82908b4bf79c45c5dfd23c6c5839618d5bb8231be2fa1
'http://archive.ubuntu.com/ubuntu/pool/main/b/brotli/brotli_1.1.0-2ubuntu0.1.dsc' brotli_1.1.0-2ubuntu0.1.dsc 2376 SHA512:117d0358121568d0c87e31a40d6048584509cfc5b1977ede6da5f0e951576747891160d0393d55a16e1e27ee7810c11cd0b0d2e34b699e2cf6d4dabe5d98d4e9
```

### `dpkg` source package: `bzip2=1.0.8-5.1ubuntu0.1`

Binary Packages:

- `libbz2-1.0:amd64=1.0.8-5.1ubuntu0.1`

Licenses: (parsed from: `/usr/share/doc/libbz2-1.0/copyright`)

- `BSD-variant`
- `GPL-2`

Source:

```console
$ apt-get source -qq --print-uris bzip2=1.0.8-5.1ubuntu0.1
'http://archive.ubuntu.com/ubuntu/pool/main/b/bzip2/bzip2_1.0.8.orig.tar.gz' bzip2_1.0.8.orig.tar.gz 810029 SHA512:083f5e675d73f3233c7930ebe20425a533feedeaaa9d8cc86831312a6581cefbe6ed0d08d2fa89be81082f2a5abdabca8b3c080bf97218a1bd59dc118a30b9f3
'http://archive.ubuntu.com/ubuntu/pool/main/b/bzip2/bzip2_1.0.8-5.1ubuntu0.1.debian.tar.bz2' bzip2_1.0.8-5.1ubuntu0.1.debian.tar.bz2 27529 SHA512:2eb72eac90a8a50c8f13eeecfdfc4bdf39eabc3324134194581af732116193805bd966a70c718415788f86001f831855ea8dc82bfbfa1fb420f262158edae638
'http://archive.ubuntu.com/ubuntu/pool/main/b/bzip2/bzip2_1.0.8-5.1ubuntu0.1.dsc' bzip2_1.0.8-5.1ubuntu0.1.dsc 1699 SHA512:57315fd236033f29de1487130d86e61d373bbc33ea51d431b782bd0f5113b9ccf62f235fd284c13ba371d28954ed3edceea77ceb7c813931e817049ad25c5a34
```

### `dpkg` source package: `c-ares=1.27.0-1.0ubuntu1.1`

Binary Packages:

- `libcares2:amd64=1.27.0-1.0ubuntu1.1`

Licenses: (parsed from: `/usr/share/doc/libcares2/copyright`)

- `GPL`

Source:

```console
$ apt-get source -qq --print-uris c-ares=1.27.0-1.0ubuntu1.1
'http://archive.ubuntu.com/ubuntu/pool/main/c/c-ares/c-ares_1.27.0.orig.tar.gz' c-ares_1.27.0.orig.tar.gz 1301440 SHA512:d0bffeeabdc5f1d4cececd46bd495b8224a64eaaf6d2a91c5475517440effe0e096146a1ebf19ece07367198be576c61b11961d5e4c3f601c5c5529ce4fcb46a
'http://archive.ubuntu.com/ubuntu/pool/main/c/c-ares/c-ares_1.27.0.orig.tar.gz.asc' c-ares_1.27.0.orig.tar.gz.asc 488 SHA512:dbaa2e96035283e55c7a3c940255d9cc81d98961f59a10586cd666525a0fddf0e3ada01fd79133a278159f47c344bce70bcc4ad1b5df5c853273941b744357e4
'http://archive.ubuntu.com/ubuntu/pool/main/c/c-ares/c-ares_1.27.0-1.0ubuntu1.1.debian.tar.xz' c-ares_1.27.0-1.0ubuntu1.1.debian.tar.xz 14116 SHA512:872bf2c4c9b579572ebd541ce4dcb24df9e06f997bf66eaa4d22e1731133e3f23374c31f0c82290a641fa94966d1a5300907b9fc80f70e257dbbb91f3fd1f496
'http://archive.ubuntu.com/ubuntu/pool/main/c/c-ares/c-ares_1.27.0-1.0ubuntu1.1.dsc' c-ares_1.27.0-1.0ubuntu1.1.dsc 1683 SHA512:d996eaf1e0a2624c8841551b5942832a65803a4cf361f605bf2168efacf35f2079b0bd501042de42e6c74e832ba5214a660e92fea33bb68e89c2ad05b844740d
```

### `dpkg` source package: `ca-certificates=20261130ubuntu0.24.04.1`

Binary Packages:

- `ca-certificates=20261130ubuntu0.24.04.1`

Licenses: (parsed from: `/usr/share/doc/ca-certificates/copyright`)

- `GPL-2`
- `GPL-2+`
- `MPL-2.0`

Source:

```console
$ apt-get source -qq --print-uris ca-certificates=20261130ubuntu0.24.04.1
'http://archive.ubuntu.com/ubuntu/pool/main/c/ca-certificates/ca-certificates_20261130ubuntu0.24.04.1.tar.xz' ca-certificates_20261130ubuntu0.24.04.1.tar.xz 268256 SHA512:0ac9923b56bcaaf4de685504f07efb72ec9e26bd2329436a232a7be29fc2d550ddef970b9e429826fbe41fde266a951e49d88d4b284989443d1bf56faae25973
'http://archive.ubuntu.com/ubuntu/pool/main/c/ca-certificates/ca-certificates_20261130ubuntu0.24.04.1.dsc' ca-certificates_20261130ubuntu0.24.04.1.dsc 1876 SHA512:04fa9324de5c53929cf83e4a123667247f833e3922fc88ca8fc3dcc97deb5a1b008e4b2ce42ab6da834910014e103e528ed9bd50cca60077bf4e9ad69b1235de
```

### `dpkg` source package: `cached-property=1.5.2-1`

Binary Packages:

- `python3-cached-property=1.5.2-1`

Licenses: (parsed from: `/usr/share/doc/python3-cached-property/copyright`)

- `BSD-3-clause`

Source:

```console
$ apt-get source -qq --print-uris cached-property=1.5.2-1
'http://archive.ubuntu.com/ubuntu/pool/universe/c/cached-property/cached-property_1.5.2-1.dsc' cached-property_1.5.2-1.dsc 2166 SHA512:a04f2e8563a3ef7cfe846488aa49ee4c2f1636aa74cc7c94464b1091b2280cb86c4cbff69fe54fd30d291c4e059e067353f42442b4da02fe6163436029b07b2a
'http://archive.ubuntu.com/ubuntu/pool/universe/c/cached-property/cached-property_1.5.2.orig.tar.gz' cached-property_1.5.2.orig.tar.gz 12244 SHA512:626d98a8891a70d858269859cf4e49416464c836d073c1331c21033a4cd9e0e47dc89b53bf393375439992f4993972517dc3cdcbb2cc6f8286f282d3c973e600
'http://archive.ubuntu.com/ubuntu/pool/universe/c/cached-property/cached-property_1.5.2-1.debian.tar.xz' cached-property_1.5.2-1.debian.tar.xz 3780 SHA512:d945388b1120b49007b91655d1976adb544b4a66f79e7f6dee10ec8c8969b6310476f3a73533f981fc3bc7687bf995996d72683779e7a15cfdc5a21a6b38003c
```

### `dpkg` source package: `cairo=1.18.0-3build1`

Binary Packages:

- `libcairo2:amd64=1.18.0-3build1`

Licenses: (parsed from: `/usr/share/doc/libcairo2/copyright`)

- `LGPL-2.1`

Source:

```console
$ apt-get source -qq --print-uris cairo=1.18.0-3build1
'http://archive.ubuntu.com/ubuntu/pool/main/c/cairo/cairo_1.18.0-3build1.dsc' cairo_1.18.0-3build1.dsc 2780 SHA512:c128d3701258e805a082d0366f274087c02d978bc030acbb814023831d5844170d73a1a05dafcfee5dcdc70731e6b4e986784222edf9c1e3ff98f07343d47049
'http://archive.ubuntu.com/ubuntu/pool/main/c/cairo/cairo_1.18.0.orig.tar.xz' cairo_1.18.0.orig.tar.xz 33761148 SHA512:6366c7d5e3fd3e12df2edc43aa4ed4c3a517de2ef0b1b3b30dfa8b69a7cae1dd55765801228cec308d2e9792037d0704ae49d95b7b12c06f20df092fa0534e1c
'http://archive.ubuntu.com/ubuntu/pool/main/c/cairo/cairo_1.18.0-3build1.debian.tar.xz' cairo_1.18.0-3build1.debian.tar.xz 29880 SHA512:afedd81be380b7da33f60da05faf8f39b3dc84b6932c092410adf3f0bae9ef43eb60adec2cd67fa9ec119fc560e9f050fe1213dfd3c61a86d6bd13f83680b671
```

### `dpkg` source package: `cbor2=5.6.2-1build1`

Binary Packages:

- `python3-cbor2=5.6.2-1build1`

Licenses: (parsed from: `/usr/share/doc/python3-cbor2/copyright`)

- `Expat`

Source:

```console
$ apt-get source -qq --print-uris cbor2=5.6.2-1build1
'http://archive.ubuntu.com/ubuntu/pool/universe/c/cbor2/cbor2_5.6.2-1build1.dsc' cbor2_5.6.2-1build1.dsc 2338 SHA512:5a554054d6c58ab98410ebfe5adbf1cc7b8db1aefac668381a66e90ebed74598a3c21069db27540e0146aadf3898751cf01ea8e1e52ce8a16494964896e4c536
'http://archive.ubuntu.com/ubuntu/pool/universe/c/cbor2/cbor2_5.6.2.orig.tar.gz' cbor2_5.6.2.orig.tar.gz 95749 SHA512:4dcc6b8ae7e647cce6f9efc856e45930def168aa57601ba585c9ce25cbdb8d1cd6d2a39539102e609be28a5e63d4eb8fe8ab85eead11a771384c04f492988bd9
'http://archive.ubuntu.com/ubuntu/pool/universe/c/cbor2/cbor2_5.6.2-1build1.debian.tar.xz' cbor2_5.6.2-1build1.debian.tar.xz 3816 SHA512:5cea581ff87dc1f88548cd6ca1049599cec2b9e21ca4f88ae15eaf5c6c67f5c4dfe60517cd534e29d64238d3d11effae21f71d2653e4a2f43fa2936fa4040ddb
```

### `dpkg` source package: `cdebconf=0.271ubuntu3`

Binary Packages:

- `libdebconfclient0:amd64=0.271ubuntu3`

Licenses: (parsed from: `/usr/share/doc/libdebconfclient0/copyright`)

- `BSD-2-Clause`
- `BSD-2-clause`
- `GPL-2`
- `GPL-2+`

Source:

```console
$ apt-get source -qq --print-uris cdebconf=0.271ubuntu3
'http://archive.ubuntu.com/ubuntu/pool/main/c/cdebconf/cdebconf_0.271ubuntu3.dsc' cdebconf_0.271ubuntu3.dsc 2910 SHA512:1c3864532126b71702307dfa4385e844363dcb8faf3f30009073dc0ebf6167ed97dd225679c3f6fb9650c5c41be8f5309668f2e4fe2d8ba798bd2cfc9dd18f36
'http://archive.ubuntu.com/ubuntu/pool/main/c/cdebconf/cdebconf_0.271ubuntu3.tar.xz' cdebconf_0.271ubuntu3.tar.xz 285500 SHA512:f9a3204842db5e0f0e042c9df72dee17692422bc4c745bc0c332317ec87dc219e26eda94404c1d7b0a6d5d6c2105da0b9ebe615c4897f012883bc8222f9ac85d
```

### `dpkg` source package: `chardet=5.2.0+dfsg-1`

Binary Packages:

- `python3-chardet=5.2.0+dfsg-1`

Licenses: (parsed from: `/usr/share/doc/python3-chardet/copyright`)

- `LGPL-2.1`
- `LGPL-2.1+`
- `non-given-in-english`

Source:

```console
$ apt-get source -qq --print-uris chardet=5.2.0+dfsg-1
'http://archive.ubuntu.com/ubuntu/pool/main/c/chardet/chardet_5.2.0%2bdfsg-1.dsc' chardet_5.2.0+dfsg-1.dsc 2389 SHA512:37244b5c6f2c29cbc357f4bde8c8a6caf601a04ea9b014c0d22fcd652be91346252b2c068aa66f9ac9bd34388b8ae6abebf735dd01938bf5c9e9f6d3389c6aab
'http://archive.ubuntu.com/ubuntu/pool/main/c/chardet/chardet_5.2.0%2bdfsg.orig.tar.gz' chardet_5.2.0+dfsg.orig.tar.gz 2032963 SHA512:af7074cf6dbdb802e586c113a9907abd5a8efa08c3772f38d395ece6a9185c029c22f2c84dcf82a7ac5ef12336c536a944d1d417b0900e6524cb7043260d8434
'http://archive.ubuntu.com/ubuntu/pool/main/c/chardet/chardet_5.2.0%2bdfsg-1.debian.tar.xz' chardet_5.2.0+dfsg-1.debian.tar.xz 7396 SHA512:07009eb7c4440b626886478cf9d82430f942a1d4ba493ceadcad56efd82283d87823e6ffdc41b770fbed1c3ace18e385eded5ea3e150ce63c386ef0ea6d76619
```

### `dpkg` source package: `coreutils=9.4-3ubuntu6.3`

Binary Packages:

- `coreutils=9.4-3ubuntu6.3`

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
$ apt-get source -qq --print-uris coreutils=9.4-3ubuntu6.3
'http://archive.ubuntu.com/ubuntu/pool/main/c/coreutils/coreutils_9.4.orig.tar.xz' coreutils_9.4.orig.tar.xz 5979200 SHA512:7c55ee23b685a0462bbbd118b04d25278c902604a0dcf3bf4f8bf81faa0500dee5a7813cba6f586d676c98e520cafd420f16479619305e94ea6798d8437561f5
'http://archive.ubuntu.com/ubuntu/pool/main/c/coreutils/coreutils_9.4-3ubuntu6.3.debian.tar.xz' coreutils_9.4-3ubuntu6.3.debian.tar.xz 43156 SHA512:5de55aa7a29f4c45c29c8e96a48d86e03c4fe8e679f7e22c5da6e27510287f9dbc4448a85d305d29c2166c9304f3ef3b0d649d3004ab477efbd80f51cf1c5ad6
'http://archive.ubuntu.com/ubuntu/pool/main/c/coreutils/coreutils_9.4-3ubuntu6.3.dsc' coreutils_9.4-3ubuntu6.3.dsc 2030 SHA512:80505334592653a7ee541b5aa5d6bc400232a8cf2a01aa7407c5d94073b2b7210a86b9b133835ffa6d5c48050ea74db89d74234cad1ae83b1e98ba1d9ee87624
```

### `dpkg` source package: `curl=8.5.0-2ubuntu10.16`

Binary Packages:

- `curl=8.5.0-2ubuntu10.16`
- `libcurl4t64:amd64=8.5.0-2ubuntu10.16`

Licenses: (parsed from: `/usr/share/doc/curl/copyright`, `/usr/share/doc/libcurl4t64/copyright`)

- `BSD-3-Clause`
- `BSD-3-clause`
- `BSD-4-Clause-UC`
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
$ apt-get source -qq --print-uris curl=8.5.0-2ubuntu10.16
'http://archive.ubuntu.com/ubuntu/pool/main/c/curl/curl_8.5.0.orig.tar.gz' curl_8.5.0.orig.tar.gz 4372979 SHA512:1ff70e8fd5f233b373dea2a031d46698c03ed35f384c2eacbe9368f9daed65e91d7f45ade350c3ac3dd3d662c913b17cdc8702a0c23879b0c78fbd396fd0b926
'http://archive.ubuntu.com/ubuntu/pool/main/c/curl/curl_8.5.0-2ubuntu10.16.debian.tar.xz' curl_8.5.0-2ubuntu10.16.debian.tar.xz 97764 SHA512:30ee1b3baf22b2ebb630494d84126d0818d04172e0c7bc86c594a0f9dd30623cf9d1f6e90632ef02166d31910fffbebc9eee26709c5f9ff7d9bc5e58f32a21cb
'http://archive.ubuntu.com/ubuntu/pool/main/c/curl/curl_8.5.0-2ubuntu10.16.dsc' curl_8.5.0-2ubuntu10.16.dsc 3096 SHA512:fc4e683ec61bac0754ca947435a3b099d45577f7b8448095ed125e69146eba3275665b8dc73d05edcccb0e11b24f58ed491af2262f28eac50869cc778fa70f0b
```

### `dpkg` source package: `cyrus-sasl2=2.1.28+dfsg1-5ubuntu3.2`

Binary Packages:

- `libsasl2-2:amd64=2.1.28+dfsg1-5ubuntu3.2`
- `libsasl2-modules-db:amd64=2.1.28+dfsg1-5ubuntu3.2`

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
$ apt-get source -qq --print-uris cyrus-sasl2=2.1.28+dfsg1-5ubuntu3.2
'http://archive.ubuntu.com/ubuntu/pool/main/c/cyrus-sasl2/cyrus-sasl2_2.1.28%2bdfsg1.orig.tar.xz' cyrus-sasl2_2.1.28+dfsg1.orig.tar.xz 794540 SHA512:e94075d09b38a50138b782323de286deb7b15008064f07df4fa682e94367e829d9bfafef48d5478f730fef8fde536bcc6d54cab0452b76473a3c620b3dc18fa2
'http://archive.ubuntu.com/ubuntu/pool/main/c/cyrus-sasl2/cyrus-sasl2_2.1.28%2bdfsg1-5ubuntu3.2.debian.tar.xz' cyrus-sasl2_2.1.28+dfsg1-5ubuntu3.2.debian.tar.xz 98784 SHA512:ffb40af74ca2845cf8fd2d58b3203ab3532bc82cc813a4217aa536db867cf040237803ff0f0b94348d6d23a029048f2efb0b8716cc77c74dbba2f90ee7a79e5b
'http://archive.ubuntu.com/ubuntu/pool/main/c/cyrus-sasl2/cyrus-sasl2_2.1.28%2bdfsg1-5ubuntu3.2.dsc' cyrus-sasl2_2.1.28+dfsg1-5ubuntu3.2.dsc 3502 SHA512:ef913ddd15b94e45a561a5c12c092df227cd306af05e43e6294fbdc64f7cf26c0329f0e7b3406dbcd5292389d13a818761733b802326080469e0713d34e5a396
```

### `dpkg` source package: `dash=0.5.12-6ubuntu5`

Binary Packages:

- `dash=0.5.12-6ubuntu5`

Licenses: (parsed from: `/usr/share/doc/dash/copyright`)

- `BSD-3-Clause`
- `BSD-3-clause`
- `GPL-2`
- `GPL-2+`
- `public-domain`

Source:

```console
$ apt-get source -qq --print-uris dash=0.5.12-6ubuntu5
'http://archive.ubuntu.com/ubuntu/pool/main/d/dash/dash_0.5.12-6ubuntu5.dsc' dash_0.5.12-6ubuntu5.dsc 2124 SHA512:f29c60c6d01fdf8d5c12b2924fcb2ba7a9e27025976b3158900c3e33eba7100dfe3158a1efb641177527b672fff0e9b1659ace0711063decca17e4e6f3d6dada
'http://archive.ubuntu.com/ubuntu/pool/main/d/dash/dash_0.5.12.orig.tar.gz' dash_0.5.12.orig.tar.gz 246054 SHA512:13bd262be0089260cbd13530a9cf34690c0abeb2f1920eb5e61be7951b716f9f335b86279d425dbfae56cbd49231a8fdffdff70601a5177da3d543be6fc5eb17
'http://archive.ubuntu.com/ubuntu/pool/main/d/dash/dash_0.5.12-6ubuntu5.debian.tar.xz' dash_0.5.12-6ubuntu5.debian.tar.xz 39616 SHA512:2524c1aaf0cf2f86a5fa87de998c8324a247760b59c86ef1b02ef6af298648842b1b467d3f8c6beda31bed3cc0db17fa189f20aab8305503b67df4f0c25a23d1
```

### `dpkg` source package: `db5.3=5.3.28+dfsg2-7`

Binary Packages:

- `libdb5.3t64:amd64=5.3.28+dfsg2-7`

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
$ apt-get source -qq --print-uris db5.3=5.3.28+dfsg2-7
'http://archive.ubuntu.com/ubuntu/pool/main/d/db5.3/db5.3_5.3.28%2bdfsg2-7.dsc' db5.3_5.3.28+dfsg2-7.dsc 2374 SHA512:3877ed17196ea9d9bac87112b81461ba3bfa02fd5017043baf277728cc151bed2238a90f707464d0a4e24aab865bf5f6c0c6ee6d0eb5ec866efe4cea91f7b93c
'http://archive.ubuntu.com/ubuntu/pool/main/d/db5.3/db5.3_5.3.28%2bdfsg2.orig.tar.xz' db5.3_5.3.28+dfsg2.orig.tar.xz 21287688 SHA512:f9c9d042702ef3fcfdd4b4859583048f3396b161009dc24b6d3a2c53533d58214239fc80e2c42db17e9f092df44d531502737f3b368b956bff49ef057b6b51ef
'http://archive.ubuntu.com/ubuntu/pool/main/d/db5.3/db5.3_5.3.28%2bdfsg2-7.debian.tar.xz' db5.3_5.3.28+dfsg2-7.debian.tar.xz 35232 SHA512:9e91cdf98925d94c7f318e534474e208ce8796113867f290bcaf8ca9c3f35d309266a35e17eb5624246c5e0bf94e5893c203f5154d7d0ba50b13babf53339156
```

### `dpkg` source package: `debconf=1.5.86ubuntu1`

Binary Packages:

- `debconf=1.5.86ubuntu1`

Licenses: (parsed from: `/usr/share/doc/debconf/copyright`)

- `BSD-2-clause`

Source:

```console
$ apt-get source -qq --print-uris debconf=1.5.86ubuntu1
'http://archive.ubuntu.com/ubuntu/pool/main/d/debconf/debconf_1.5.86ubuntu1.dsc' debconf_1.5.86ubuntu1.dsc 2030 SHA512:d06dc6bfa5e60ddb38839b25437641dcbd06acabc59dfa46955db87bf47370b381906916bde881de51a8dc4beaf1be9c3288bb25292718e608077c755a491988
'http://archive.ubuntu.com/ubuntu/pool/main/d/debconf/debconf_1.5.86ubuntu1.tar.xz' debconf_1.5.86ubuntu1.tar.xz 574112 SHA512:e63b3d4241e8b347fcd71f7ae838e6b0c40123bea65298a9492ae6dabb24e54d31176c11a8b1870edb5a96ea346080d2f9ca8821cef74e73f20c03265aafd95d
```

### `dpkg` source package: `debianutils=5.17build1`

Binary Packages:

- `debianutils=5.17build1`

Licenses: (parsed from: `/usr/share/doc/debianutils/copyright`)

- `GPL-2`
- `GPL-2+`
- `SMAIL-GPL`
- `public-domain`

Source:

```console
$ apt-get source -qq --print-uris debianutils=5.17build1
'http://archive.ubuntu.com/ubuntu/pool/main/d/debianutils/debianutils_5.17build1.dsc' debianutils_5.17build1.dsc 1771 SHA512:4303221ace648a071b5de66dd570e334579cae327c5ad4f1bda10c957fca2f8f023f9ef6a0e1bf852ed378405a83106e85a76daf6fe9870b8f48655f1d15e8fe
'http://archive.ubuntu.com/ubuntu/pool/main/d/debianutils/debianutils_5.17build1.tar.xz' debianutils_5.17build1.tar.xz 80468 SHA512:a076c0457c2e8423ecbf2ea01c4ba029feb8eacadb5c2622422a22b24ed1d52b785fc7e651406b533e7f1e26466d6570a3719852885d5270ee058fde1d336742
```

### `dpkg` source package: `defusedxml=0.7.1-2`

Binary Packages:

- `python3-defusedxml=0.7.1-2`

Licenses: (parsed from: `/usr/share/doc/python3-defusedxml/copyright`)

- `Python`

Source:

```console
$ apt-get source -qq --print-uris defusedxml=0.7.1-2
'http://archive.ubuntu.com/ubuntu/pool/main/d/defusedxml/defusedxml_0.7.1-2.dsc' defusedxml_0.7.1-2.dsc 2111 SHA512:8aa8f926ab2c1cc762ceb030afb738558a988b0c842bb4b22bcfa9f3409f704e37eea66c8c465b9c7ffb9fcf8c8eef0e06f7f673ceb7ce95afe6070a9b97b8d3
'http://archive.ubuntu.com/ubuntu/pool/main/d/defusedxml/defusedxml_0.7.1.orig.tar.gz' defusedxml_0.7.1.orig.tar.gz 34709 SHA512:4f536794b814291520c7db27765014c57f415554cff569cddab596b33e1aa03799aae9448fdaf07417d1a9f4d8782aa827d1b68aac6881ffe5c2ca9b8a40d864
'http://archive.ubuntu.com/ubuntu/pool/main/d/defusedxml/defusedxml_0.7.1-2.debian.tar.xz' defusedxml_0.7.1-2.debian.tar.xz 4088 SHA512:67d86f812b5f76baef1596c604fc17bd24a03dddf45ad7522fcf74dadb8715163d3891bd1f3b3b1f3d00acb90af8098c1d6887a3bb573e9edb2af6d657e60ff2
```

### `dpkg` source package: `diffutils=1:3.10-1ubuntu0.1`

Binary Packages:

- `diffutils=1:3.10-1ubuntu0.1`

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
$ apt-get source -qq --print-uris diffutils=1:3.10-1ubuntu0.1
'http://archive.ubuntu.com/ubuntu/pool/main/d/diffutils/diffutils_3.10.orig.tar.xz' diffutils_3.10.orig.tar.xz 1624240 SHA512:219d2c815a120690c6589846271e43aee5c96c61a7ee4abbef97dfcdb3d6416652ed494b417de0ab6688c4322540d48be63b5e617beb6d20530b5d55d723ccbb
'http://archive.ubuntu.com/ubuntu/pool/main/d/diffutils/diffutils_3.10.orig.tar.xz.asc' diffutils_3.10.orig.tar.xz.asc 833 SHA512:91aa1fcfca224454e292540ea7813f4a0eb348f06a4374017326d524949775359fc833de597cc201c97f357eb6c675800828a6e3332572376f3554f1f2e1aca1
'http://archive.ubuntu.com/ubuntu/pool/main/d/diffutils/diffutils_3.10-1ubuntu0.1.debian.tar.xz' diffutils_3.10-1ubuntu0.1.debian.tar.xz 15332 SHA512:2002ca4846bff0c373671acfd1b48997d05dd02b71954ecd7f844e6c6f761c18ec4f1041f4c10c2f0896c49344adf2e705737fa9103c4a473cb4d26667bc77f7
'http://archive.ubuntu.com/ubuntu/pool/main/d/diffutils/diffutils_3.10-1ubuntu0.1.dsc' diffutils_3.10-1ubuntu0.1.dsc 2175 SHA512:19c41634a18b5a55bc9b10babb1797f2309746dd1072bde9ea29e0c89718397a103f772dc8b2be6d4671e3d5435a183588c92d4f0d4473328336f3cecca76ff6
```

### `dpkg` source package: `docopt=0.6.2-6`

Binary Packages:

- `python3-docopt=0.6.2-6`

Licenses: (parsed from: `/usr/share/doc/python3-docopt/copyright`)

- `GPL-3`
- `MIT/X11`

Source:

```console
$ apt-get source -qq --print-uris docopt=0.6.2-6
'http://archive.ubuntu.com/ubuntu/pool/universe/d/docopt/docopt_0.6.2-6.dsc' docopt_0.6.2-6.dsc 1962 SHA512:7d4e45c449f8fee40257b023e6940cdfdc3f65442a0a41b2bc21abfe994ad3941d133c1f223a6732e72aa08228a4f47197ea41215ec1a287c40b53fce52b3d4c
'http://archive.ubuntu.com/ubuntu/pool/universe/d/docopt/docopt_0.6.2.orig.tar.gz' docopt_0.6.2.orig.tar.gz 26345 SHA512:228661924329682786b143f414c9df911016963cdc91ae6eba833285144e71744df507321a476b51f779e3ea270af6dc4e50edb8b0ee99674c19acccaab57a03
'http://archive.ubuntu.com/ubuntu/pool/universe/d/docopt/docopt_0.6.2-6.debian.tar.xz' docopt_0.6.2-6.debian.tar.xz 4916 SHA512:583eda533efb2cbacd75805bf71ad377544bd86ef4967fc762043faf853464806eefc37b1254f13bf5090b90995eb6c57e836efb649d281e6ed0b792beec4386
```

### `dpkg` source package: `dpkg=1.22.6ubuntu6.6`

Binary Packages:

- `dpkg=1.22.6ubuntu6.6`

Licenses: (parsed from: `/usr/share/doc/dpkg/copyright`)

- `GPL-2`
- `GPL-2+`
- `public-domain-s-s-d`

Source:

```console
$ apt-get source -qq --print-uris dpkg=1.22.6ubuntu6.6
'http://archive.ubuntu.com/ubuntu/pool/main/d/dpkg/dpkg_1.22.6ubuntu6.6.tar.xz' dpkg_1.22.6ubuntu6.6.tar.xz 5548716 SHA512:e934e50a46a65b015982ad69dc4eca8bd514fbbd48aeeb5a84a66ab93c1e64b6d4d9429d08c2d8097ba0a3e96e27c205ab2142bb6e33659c96e32bdee477b6c3
'http://archive.ubuntu.com/ubuntu/pool/main/d/dpkg/dpkg_1.22.6ubuntu6.6.dsc' dpkg_1.22.6ubuntu6.6.dsc 3156 SHA512:99f857ee029f720f79414a3ae85d857d06f30f57ff6ce259710a33d1de2a02d9398e511af46b689d4b9819b4c3f76d877d50d8da961fb7b6b9ecae621d1c562c
```

### `dpkg` source package: `e2fsprogs=1.47.0-2.4~exp1ubuntu4.1`

Binary Packages:

- `e2fsprogs=1.47.0-2.4~exp1ubuntu4.1`
- `libcom-err2:amd64=1.47.0-2.4~exp1ubuntu4.1`
- `libext2fs2t64:amd64=1.47.0-2.4~exp1ubuntu4.1`
- `libss2:amd64=1.47.0-2.4~exp1ubuntu4.1`
- `logsave=1.47.0-2.4~exp1ubuntu4.1`

Licenses: (parsed from: `/usr/share/doc/e2fsprogs/copyright`, `/usr/share/doc/libcom-err2/copyright`, `/usr/share/doc/libext2fs2t64/copyright`, `/usr/share/doc/libss2/copyright`, `/usr/share/doc/logsave/copyright`)

- `Apache-2`
- `Apache-2.0`
- `BSD-3-Clause`
- `GPL`
- `GPL-2`
- `GPL-2+ with Texinfo exception`
- `ISC`
- `Kazlib`
- `LGPL-2`
- `Latex2e`
- `MIT-US-export`

Source:

```console
$ apt-get source -qq --print-uris e2fsprogs=1.47.0-2.4~exp1ubuntu4.1
'http://archive.ubuntu.com/ubuntu/pool/main/e/e2fsprogs/e2fsprogs_1.47.0.orig.tar.gz' e2fsprogs_1.47.0.orig.tar.gz 9637717 SHA512:4f03a469d03cb0f0656bd17c64d944606fb25e68002e3e42c278f3775fee6bf776cc2061ae378b5df4f167a5c33444490111fdcbb140e0320445706f9d048dd0
'http://archive.ubuntu.com/ubuntu/pool/main/e/e2fsprogs/e2fsprogs_1.47.0.orig.tar.gz.asc' e2fsprogs_1.47.0.orig.tar.gz.asc 488 SHA512:cd3652ec12f694f1c1f5bd4af4964bb32ad832ba8a06a48864d12a998dc514e9a950ebdb475707a3abb8360852a3469794f2327f097328c99233beef575df144
'http://archive.ubuntu.com/ubuntu/pool/main/e/e2fsprogs/e2fsprogs_1.47.0-2.4%7eexp1ubuntu4.1.debian.tar.xz' e2fsprogs_1.47.0-2.4~exp1ubuntu4.1.debian.tar.xz 90580 SHA512:c95606b9d20cdfeacedf1b7fb7185406562117a71afaae5e1c246f30a510ba46abe79e12221503e3809a8595caa967835f640990dd41921ca6ec5abbea20a371
'http://archive.ubuntu.com/ubuntu/pool/main/e/e2fsprogs/e2fsprogs_1.47.0-2.4%7eexp1ubuntu4.1.dsc' e2fsprogs_1.47.0-2.4~exp1ubuntu4.1.dsc 3294 SHA512:0b9616118928aee8c2893dd1d6444735fd2c1852975414fbfeccb8d94bd01c34b49111282d728f835d539a17b6642b1c20509b17367b0bafc1d417b2910621b0
```

### `dpkg` source package: `expat=2.6.1-2ubuntu0.9`

Binary Packages:

- `libexpat1:amd64=2.6.1-2ubuntu0.9`

Licenses: (parsed from: `/usr/share/doc/libexpat1/copyright`)

- `MIT`

Source:

```console
$ apt-get source -qq --print-uris expat=2.6.1-2ubuntu0.9
'http://archive.ubuntu.com/ubuntu/pool/main/e/expat/expat_2.6.1.orig.tar.gz' expat_2.6.1.orig.tar.gz 8414649 SHA512:cf6c64fc0ca55dd172ca8a6ca10d1fb2c915d0f941b0068f42cb90488022dea73e04119c49a1bd4ab9a5d425ddc132ae5f22260ff6d2e25204637a1169e7bd4f
'http://archive.ubuntu.com/ubuntu/pool/main/e/expat/expat_2.6.1-2ubuntu0.9.debian.tar.xz' expat_2.6.1-2ubuntu0.9.debian.tar.xz 99356 SHA512:a5bf52dba0fe5c8160a3fbc48c51cfbe939f979fdda9e864bdffed930e4e660216bac02b9895c2ada05908e0b56ec81d5287d88e9c20b89f28394efa1d9cd2f9
'http://archive.ubuntu.com/ubuntu/pool/main/e/expat/expat_2.6.1-2ubuntu0.9.dsc' expat_2.6.1-2ubuntu0.9.dsc 2079 SHA512:7eefabf693fcbdd42dda6f78dd96108ca560b39dfbb07a768dd50f56465a1b8aae417ddafa4a514aa821ebda917aed01a1ec1435af79d6d252afbc244b654329
```

### `dpkg` source package: `file=1:5.45-3build1`

Binary Packages:

- `libmagic-mgc=1:5.45-3build1`
- `libmagic1t64:amd64=1:5.45-3build1`

Licenses: (parsed from: `/usr/share/doc/libmagic-mgc/copyright`, `/usr/share/doc/libmagic1t64/copyright`)

- `BSD-2-Clause-alike`
- `BSD-2-Clause-netbsd`
- `BSD-2-Clause-regents`
- `MIT-Old-Style-with-legal-disclaimer-2`
- `public-domain`

Source:

```console
$ apt-get source -qq --print-uris file=1:5.45-3build1
'http://archive.ubuntu.com/ubuntu/pool/main/f/file/file_5.45-3build1.dsc' file_5.45-3build1.dsc 2408 SHA512:366c97f8faa11661879e0907bda25730f24dd6369455d60723790152a6d3e67b858ce99de82b095cae396d0621efff6dcd25ae11ce8e5e4af75006623ad85f19
'http://archive.ubuntu.com/ubuntu/pool/main/f/file/file_5.45.orig.tar.gz' file_5.45.orig.tar.gz 1246503 SHA512:12611a59ff766c22a55db4b4a9f80f95a0a2e916a1d8593612c6ead32c247102a8fdc23693c6bf81bda9b604d951a62c0051e91580b1b79e190a3504c0efc20a
'http://archive.ubuntu.com/ubuntu/pool/main/f/file/file_5.45.orig.tar.gz.asc' file_5.45.orig.tar.gz.asc 169 SHA512:4bda3c9b23e534e31d8726eae110e108c538c88ca4884666989da9bedc5dcfd9cfcb3754e68885ca5310db67bff151f9bf4f21913f7b5046f158a9ca38bc00a4
'http://archive.ubuntu.com/ubuntu/pool/main/f/file/file_5.45-3build1.debian.tar.xz' file_5.45-3build1.debian.tar.xz 35964 SHA512:292021c05c73e2ea593af147e6df690a73df6ebf5b10408760be48c161ed341d974145aed93161d09fcea6a7ce0348edfea8a4c0ece9fdf54e1c33e5d3673b86
```

### `dpkg` source package: `findutils=4.9.0-5build1`

Binary Packages:

- `findutils=4.9.0-5build1`

Licenses: (parsed from: `/usr/share/doc/findutils/copyright`)

- `BSD-3-clause`
- `BSD-3-clause and/or GPL-3+`
- `FSFAP`
- `FSFULLR`
- `GFDL-1.3`
- `GFDL-NIV-1.3+`
- `GPL with automake exception`
- `GPL-2`
- `GPL-2+`
- `GPL-2+ with Autoconf-data exception`
- `GPL-3`
- `GPL-3+`
- `GPL-3+ with Autoconf-data exception`
- `GPL-3+ with Bison-2.2 exception`
- `ISC`
- `ISC and/or LGPL-2.1+`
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
$ apt-get source -qq --print-uris findutils=4.9.0-5build1
'http://archive.ubuntu.com/ubuntu/pool/main/f/findutils/findutils_4.9.0-5build1.dsc' findutils_4.9.0-5build1.dsc 2404 SHA512:5cf7d85b815176d007607c61b6220ed1b9f921e1292b6ebe8603dcdc51c132040831b664c1da5a9e5c41afe350c7d9a6f6765b7f1404e36ed47aaa3735960680
'http://archive.ubuntu.com/ubuntu/pool/main/f/findutils/findutils_4.9.0.orig.tar.xz' findutils_4.9.0.orig.tar.xz 2046252 SHA512:ba4844f4403de0148ad14b46a3dbefd5a721f6257c864bf41a6789b11705408524751c627420b15a52af95564d8e5b52f0978474f640a62ab86a41d20cf14be9
'http://archive.ubuntu.com/ubuntu/pool/main/f/findutils/findutils_4.9.0.orig.tar.xz.asc' findutils_4.9.0.orig.tar.xz.asc 488 SHA512:b8e0b5471242912a20b9e468fa27b7f27339af5f7be8918173105262dee0152183bf4cf516844d348b206a694e028490d5d3b190f3aed8c698ba5444941f8dfc
'http://archive.ubuntu.com/ubuntu/pool/main/f/findutils/findutils_4.9.0-5build1.debian.tar.xz' findutils_4.9.0-5build1.debian.tar.xz 32864 SHA512:501c6e0100ac4a7b304700518c9d45c2f8a1f76bd5f12914c9b136e3b3d117115090177d5e6c863333982ca8ded70d188bbde2ff98d51c1d3c51ff247f5eb95b
```

### `dpkg` source package: `fontconfig=2.15.0-1.1ubuntu2`

Binary Packages:

- `fontconfig=2.15.0-1.1ubuntu2`
- `fontconfig-config=2.15.0-1.1ubuntu2`
- `libfontconfig1:amd64=2.15.0-1.1ubuntu2`

**WARNING:** unable to detect licenses! (package likely not compliant with DEP-5)  
If source is available (seen below), check the contents of `debian/copyright` within it.


Source:

```console
$ apt-get source -qq --print-uris fontconfig=2.15.0-1.1ubuntu2
'http://archive.ubuntu.com/ubuntu/pool/main/f/fontconfig/fontconfig_2.15.0-1.1ubuntu2.dsc' fontconfig_2.15.0-1.1ubuntu2.dsc 2817 SHA512:cd0eff27460c679b9d7db384bba94d4468f9cbf9d7bec41db6b12965f3d4ed48af35e73d3739d8ad8f5575bbc769379582e5e92e676dbe229260340f479c6d40
'http://archive.ubuntu.com/ubuntu/pool/main/f/fontconfig/fontconfig_2.15.0.orig.tar.xz' fontconfig_2.15.0.orig.tar.xz 1447820 SHA512:754cd5fffa198fc07a39cf7df683e9adfa7f54ab41fdff8c0eacc078fd35d3e01069ba343f2b045e0b40df88d9f1fc1ee0f7565799f9cb194a59cf95b64c4417
'http://archive.ubuntu.com/ubuntu/pool/main/f/fontconfig/fontconfig_2.15.0-1.1ubuntu2.debian.tar.xz' fontconfig_2.15.0-1.1ubuntu2.debian.tar.xz 30556 SHA512:a09fe533b6a684bc6e2bfc25eda89cad9f1020c3ba5738ff9799d770a3b6c09d6a12edfeeacffe38a73d8a3f28313e7108fa6f6acff70ba1eb346007f4bc73cb
```

### `dpkg` source package: `fonts-dejavu=2.37-8`

Binary Packages:

- `fonts-dejavu-core=2.37-8`
- `fonts-dejavu-mono=2.37-8`

Licenses: (parsed from: `/usr/share/doc/fonts-dejavu-core/copyright`, `/usr/share/doc/fonts-dejavu-mono/copyright`)

- `GPL-2`
- `GPL-2+`
- `bitstream-vera`

Source:

```console
$ apt-get source -qq --print-uris fonts-dejavu=2.37-8
'http://archive.ubuntu.com/ubuntu/pool/main/f/fonts-dejavu/fonts-dejavu_2.37-8.dsc' fonts-dejavu_2.37-8.dsc 2156 SHA512:c5632f8cf1fa690efc292e7ae8239265ac3a04e13423601d9a151b200ea36ae5242a0867428e3c7148c0cd5fa6b4ff3c368b53451f3234e20634f2fc6fe5c1fa
'http://archive.ubuntu.com/ubuntu/pool/main/f/fonts-dejavu/fonts-dejavu_2.37.orig.tar.bz2' fonts-dejavu_2.37.orig.tar.bz2 12050109 SHA512:e61fc8c675ef76edb49dd9a8caee62087280929bb8144b52aca2f8def30025c56246589ad8a6a806b9574e6876eedd16d57c70a6ce9c86817a2dfe39d8a2bb2b
'http://archive.ubuntu.com/ubuntu/pool/main/f/fonts-dejavu/fonts-dejavu_2.37-8.debian.tar.xz' fonts-dejavu_2.37-8.debian.tar.xz 13176 SHA512:7a19189a106a1243c64d43b050f87cba6f6c32d070f246aceb5ccc687401366825a31a653e45fa700e1593f7ed32340581988cfc1a489b5f8b705e80c2a891ee
```

### `dpkg` source package: `fonts-font-awesome=5.0.10+really4.7.0~dfsg-4.1`

Binary Packages:

- `fonts-font-awesome=5.0.10+really4.7.0~dfsg-4.1`

Licenses: (parsed from: `/usr/share/doc/fonts-font-awesome/copyright`)

- `Expat`
- `GPL-3`
- `GPL-3+`
- `OFL-1.1`

Source:

```console
$ apt-get source -qq --print-uris fonts-font-awesome=5.0.10+really4.7.0~dfsg-4.1
'http://archive.ubuntu.com/ubuntu/pool/main/f/fonts-font-awesome/fonts-font-awesome_5.0.10%2breally4.7.0%7edfsg-4.1.dsc' fonts-font-awesome_5.0.10+really4.7.0~dfsg-4.1.dsc 2322 SHA512:ddc4d0d9aee6c07212e3d791d37c723dd3abb6aecb5ce38fa4f23150c8a1201785e56b4363cb50e6eba8dfee01a68b91441f15d43371609977768b1db4d4d599
'http://archive.ubuntu.com/ubuntu/pool/main/f/fonts-font-awesome/fonts-font-awesome_5.0.10%2breally4.7.0%7edfsg.orig.tar.gz' fonts-font-awesome_5.0.10+really4.7.0~dfsg.orig.tar.gz 675665 SHA512:92a85741928f1e192c98b34d27ccee97c35810ed8eecff7fabd5dd7e7c8bef6e989ef47bc08de135b7baaa9d9f48c2d7d223b0b183f6cb0db18f2b1146a30b27
'http://archive.ubuntu.com/ubuntu/pool/main/f/fonts-font-awesome/fonts-font-awesome_5.0.10%2breally4.7.0%7edfsg-4.1.debian.tar.xz' fonts-font-awesome_5.0.10+really4.7.0~dfsg-4.1.debian.tar.xz 11068 SHA512:256ce9fc1ffa7246826f76fbf43e8e54df7533337c0ce6c0d08c9efa05cc4c8d731f1967651add793eb77b7877d26aa2fc80ac470f3966d9abe7db9f4c5dd405
```

### `dpkg` source package: `fonts-inconsolata=001.010-6build1`

Binary Packages:

- `fonts-inconsolata=001.010-6build1`

Licenses: (parsed from: `/usr/share/doc/fonts-inconsolata/copyright`)

- `Open Font License 1.0`
- `The packaging is released under the same license as the Font Software`

Source:

```console
$ apt-get source -qq --print-uris fonts-inconsolata=001.010-6build1
'http://archive.ubuntu.com/ubuntu/pool/universe/f/fonts-inconsolata/fonts-inconsolata_001.010-6build1.dsc' fonts-inconsolata_001.010-6build1.dsc 2183 SHA512:a62fdb71084acc94776b2fbb325c9dc787e04d878657436ea4c5905244546df1aeef3a74e3c3282f12624cb477465e6bb8538916f972d090257916f958018211
'http://archive.ubuntu.com/ubuntu/pool/universe/f/fonts-inconsolata/fonts-inconsolata_001.010.orig.tar.bz2' fonts-inconsolata_001.010.orig.tar.bz2 146357 SHA512:5fe71b028c5a22b6bced07ee7b237b2b420dc654d26d2b4582b4056ca5efeef256a401fa71e0706dc6d075ad23097678a2f3ab8ad543451ffebe364d45ffc8dd
'http://archive.ubuntu.com/ubuntu/pool/universe/f/fonts-inconsolata/fonts-inconsolata_001.010-6build1.debian.tar.xz' fonts-inconsolata_001.010-6build1.debian.tar.xz 5308 SHA512:c6b7e811e3d62e73877d093e914de20a3b3f816b18d8bd7aeca5db2738fdd88f8f94f3856017c3c4232092f57ecca8113487a59bc50639f070cc11e4ac5ac120
```

### `dpkg` source package: `fonts-noto-cjk=1:20230817+repack1-3`

Binary Packages:

- `fonts-noto-cjk=1:20230817+repack1-3`

Licenses: (parsed from: `/usr/share/doc/fonts-noto-cjk/copyright`)

- `GPL-3`
- `GPL-3+`
- `SIL-1.1`

Source:

```console
$ apt-get source -qq --print-uris fonts-noto-cjk=1:20230817+repack1-3
'http://archive.ubuntu.com/ubuntu/pool/main/f/fonts-noto-cjk/fonts-noto-cjk_20230817%2brepack1-3.dsc' fonts-noto-cjk_20230817+repack1-3.dsc 2142 SHA512:1f27a8592fc5bd7cfc5c17ec219eaa8b3ebb4eeb620e2e17b955dbee267b8b16f59537a0d0376572019c3ed9017b3c57c4f5d6b5c1f056c88f40088c1ec3092a
'http://archive.ubuntu.com/ubuntu/pool/main/f/fonts-noto-cjk/fonts-noto-cjk_20230817%2brepack1.orig.tar.xz' fonts-noto-cjk_20230817+repack1.orig.tar.xz 188294384 SHA512:2387edcdc9d7c731ca3885b5151e8a48668dda9768f165c959db8eb634b526a2d0e29a60692b74ce24a4080f42d2d70d24a1327050da9067e8025886f7dee26e
'http://archive.ubuntu.com/ubuntu/pool/main/f/fonts-noto-cjk/fonts-noto-cjk_20230817%2brepack1-3.debian.tar.xz' fonts-noto-cjk_20230817+repack1-3.debian.tar.xz 6460 SHA512:b9654cf063cbcb78df5ee546e43b5ebe1f634298bc7fa1d8823fab0f8aa0b35a509536f6adeff7aa76259100508202c45fe113c188db3ffe891f40d6e4ed1fbd
```

### `dpkg` source package: `fonts-roboto=2:0~20170802-3`

Binary Packages:

- `fonts-roboto-unhinted=2:0~20170802-3`

Licenses: (parsed from: `/usr/share/doc/fonts-roboto-unhinted/copyright`)

- `Apache-2.0`
- `GPL-2`
- `GPL-2+`
- `GPL-3`
- `GPL-3+`

Source:

```console
$ apt-get source -qq --print-uris fonts-roboto=2:0~20170802-3
'http://archive.ubuntu.com/ubuntu/pool/universe/f/fonts-roboto/fonts-roboto_0%7e20170802-3.dsc' fonts-roboto_0~20170802-3.dsc 2043 SHA512:77add66bb6218c0c6b8e9c9f4bc0d739c0745627248707d3ca1532b242c954e4dc6a289b43e73b012066459c7bdb38baac910b848a24af2106249f1b7992f6d5
'http://archive.ubuntu.com/ubuntu/pool/universe/f/fonts-roboto/fonts-roboto_0%7e20170802.orig.tar.xz' fonts-roboto_0~20170802.orig.tar.xz 5960112 SHA512:a61189628869acac05551617acc882ec950e9dd6236f51762a71144f74e89bb3861320640e41743d34973b2555ac6522fb58fc23dad3c23a2675e4ab44b9c2cb
'http://archive.ubuntu.com/ubuntu/pool/universe/f/fonts-roboto/fonts-roboto_0%7e20170802-3.debian.tar.xz' fonts-roboto_0~20170802-3.debian.tar.xz 20488 SHA512:084c73517868dc59378e56062f954dc5c267c2c68c59022a7675f1712da1b81e64c32d49f2e3f78a0059bb7c792739e6f448564d465cfc42e2077bacfca8b255
```

### `dpkg` source package: `fonts-urw-base35=20200910-8`

Binary Packages:

- `fonts-urw-base35=20200910-8`
- `gsfonts=2:20200910-8`

Licenses: (parsed from: `/usr/share/doc/fonts-urw-base35/copyright`, `/usr/share/doc/gsfonts/copyright`)

- `AGPL-3`
- `AGPL-3 with Font exception`
- `CC-BY-4.0`
- `GPL-2`
- `GPL-2+`

Source:

```console
$ apt-get source -qq --print-uris fonts-urw-base35=20200910-8
'http://archive.ubuntu.com/ubuntu/pool/main/f/fonts-urw-base35/fonts-urw-base35_20200910-8.dsc' fonts-urw-base35_20200910-8.dsc 2265 SHA512:ee7d77aa64158b2013ff70e93a33ca1e3af2b5fd4541db33c47b499c7f35e4ae22e8788168bde14740f9006e53c2afeed9389f1779884fb6996c440d5f3eff9a
'http://archive.ubuntu.com/ubuntu/pool/main/f/fonts-urw-base35/fonts-urw-base35_20200910.orig.tar.gz' fonts-urw-base35_20200910.orig.tar.gz 11190093 SHA512:71fb27baadf5abc4ff624cdede02038681acd5fffdc728a5b2e7808713b80cb2f2174f90a1862e69d390c4434c49d5167ab095100032fa3ba80b586eb8ae51d1
'http://archive.ubuntu.com/ubuntu/pool/main/f/fonts-urw-base35/fonts-urw-base35_20200910-8.debian.tar.xz' fonts-urw-base35_20200910-8.debian.tar.xz 24468 SHA512:28643dc6253ce35d5de688b4145bd94f6969c91a7e8afff65713b7913a5e57c4208c0c25a51d87cbe74b55b006478b1008b17d752480f3ca1bacdb28f9db469c
```

### `dpkg` source package: `freetype-py=2.4.0-1`

Binary Packages:

- `python3-freetype=2.4.0-1`

Licenses: (parsed from: `/usr/share/doc/python3-freetype/copyright`)

- `BSD-3-clause`
- `BSL-1.0`
- `Bitstream-Vera`
- `OFL-1.1`

Source:

```console
$ apt-get source -qq --print-uris freetype-py=2.4.0-1
'http://archive.ubuntu.com/ubuntu/pool/universe/f/freetype-py/freetype-py_2.4.0-1.dsc' freetype-py_2.4.0-1.dsc 1979 SHA512:ee5554eb9216b04584a428c66f59028b6f20bace6e4ed16e31e859a747840ef0328fa969fccac55c5557d11d3d6df6d578885d8c6b90282e31a36c725ef090d1
'http://archive.ubuntu.com/ubuntu/pool/universe/f/freetype-py/freetype-py_2.4.0.orig.tar.gz' freetype-py_2.4.0.orig.tar.gz 779927 SHA512:5bf2fcad31bd84a2d9711e09c4f2cf265990cea62b115e2139889174ddb26f1e753bde7bc4fa74d969551d6c6da673585c0a7e810807ce4004c7b700b3c4d110
'http://archive.ubuntu.com/ubuntu/pool/universe/f/freetype-py/freetype-py_2.4.0-1.debian.tar.xz' freetype-py_2.4.0-1.debian.tar.xz 5632 SHA512:5519205927962a3eddc8c1d26fd6ac038c6b426fad41e2f35a168ea874608db06b9e6412e3d8c67ee20e40d9133e4ef8ff6f7dbd4943a4b9efbad48bbdd7406d
```

### `dpkg` source package: `freetype=2.13.2+dfsg-1ubuntu0.2`

Binary Packages:

- `libfreetype6:amd64=2.13.2+dfsg-1ubuntu0.2`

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
$ apt-get source -qq --print-uris freetype=2.13.2+dfsg-1ubuntu0.2
'http://archive.ubuntu.com/ubuntu/pool/main/f/freetype/freetype_2.13.2%2bdfsg.orig-ft2demos.tar.xz' freetype_2.13.2+dfsg.orig-ft2demos.tar.xz 341140 SHA512:aa83ba4212ff7c4453b72f036136cb9b04cacf7d196388a3e4752613e000b3bb45a4dcf63d3d1d5b3d6ada10720304b532fb6e33ed6a5b399dcce45c27af9ade
'http://archive.ubuntu.com/ubuntu/pool/main/f/freetype/freetype_2.13.2%2bdfsg.orig-ft2demos.tar.xz.asc' freetype_2.13.2+dfsg.orig-ft2demos.tar.xz.asc 833 SHA512:07680e2919643cb1b964c311f1590fddd38f42189944b3e5e46a9c6a84688255749506f8a745d52255e3599e5136f3e8761d746a67cdcd6e565b8eaecb9fd792
'http://archive.ubuntu.com/ubuntu/pool/main/f/freetype/freetype_2.13.2%2bdfsg.orig-ft2docs.tar.xz' freetype_2.13.2+dfsg.orig-ft2docs.tar.xz 2173920 SHA512:ca3438dcf6f995af556d8db3cb3cfdcabb81ab5a7dd88464ff757e3e418b3219b0011857cde8a338372e30d8375486ac8e50914da2ea948dc874f70010bce60c
'http://archive.ubuntu.com/ubuntu/pool/main/f/freetype/freetype_2.13.2%2bdfsg.orig-ft2docs.tar.xz.asc' freetype_2.13.2+dfsg.orig-ft2docs.tar.xz.asc 833 SHA512:b346579fcc8f073e586135c72140c64bb3d5ca46201b879e3976b39a62a14f6668a5009d39b078e51d51a7301e346b4de6f7e9ee365f9b44146e67579aaf6500
'http://archive.ubuntu.com/ubuntu/pool/main/f/freetype/freetype_2.13.2%2bdfsg.orig.tar.xz' freetype_2.13.2+dfsg.orig.tar.xz 2220368 SHA512:8809693981ea7ef274d882245e3257305b65ad73e5ae36bb7e4ffc769a97b726d6bd07f1627dae456519e02e3eaa43269769d7ad363f49b9247d27d2c6f47d6d
'http://archive.ubuntu.com/ubuntu/pool/main/f/freetype/freetype_2.13.2%2bdfsg-1ubuntu0.2.debian.tar.xz' freetype_2.13.2+dfsg-1ubuntu0.2.debian.tar.xz 45236 SHA512:6e90e55079c159826d886db90d9b7818e2395e8d6a0a08635c20b39157545857006210cbac070447e1a1b62aebd953a304dbb528db321f863c3304755855ebd7
'http://archive.ubuntu.com/ubuntu/pool/main/f/freetype/freetype_2.13.2%2bdfsg-1ubuntu0.2.dsc' freetype_2.13.2+dfsg-1ubuntu0.2.dsc 3780 SHA512:3629e4901aef4aa3b6fcdfde2bc7d578739b607a7a9e0493b02224715c60ec690f85a23dbd4df8e95c977d38bdabc14575d1dd38ec6e147eb05e501ba4626832
```

### `dpkg` source package: `freezegun=1.2.1+actually1.2.1-1`

Binary Packages:

- `python3-freezegun=1.2.1+actually1.2.1-1`

Licenses: (parsed from: `/usr/share/doc/python3-freezegun/copyright`)

- `Apache-2.0`

Source:

```console
$ apt-get source -qq --print-uris freezegun=1.2.1+actually1.2.1-1
'http://archive.ubuntu.com/ubuntu/pool/universe/f/freezegun/freezegun_1.2.1%2bactually1.2.1-1.dsc' freezegun_1.2.1+actually1.2.1-1.dsc 2153 SHA512:73fb340b643321faa98eb7f2b319fdf5967415c882824621e1ea8a604149525ce69bfddd4ca1e075067c4ab114b53c161de7667a9e50e670d3f3364d759d1e95
'http://archive.ubuntu.com/ubuntu/pool/universe/f/freezegun/freezegun_1.2.1%2bactually1.2.1.orig.tar.gz' freezegun_1.2.1+actually1.2.1.orig.tar.gz 26901 SHA512:f2ce86fae755bfe403c4f3ac42e7343a022a143559a60134a01096c03b21ca81fd932665650b8f8c3fc142930c5827a571560f0ebd612d833d5370a1b5044aff
'http://archive.ubuntu.com/ubuntu/pool/universe/f/freezegun/freezegun_1.2.1%2bactually1.2.1-1.debian.tar.xz' freezegun_1.2.1+actually1.2.1-1.debian.tar.xz 2728 SHA512:28a10d8c0a70732b2423c5414f901c5f453c77293d3491cb6ce9d26d72b35a1c78c5d30591ae9622e1e6829fcfde136fc8e34a97b87bb317b18d02f9adae990d
```

### `dpkg` source package: `fribidi=1.0.13-3build1`

Binary Packages:

- `libfribidi0:amd64=1.0.13-3build1`

Licenses: (parsed from: `/usr/share/doc/libfribidi0/copyright`)

- `LGPL-2.1`
- `LGPL-2.1+`

Source:

```console
$ apt-get source -qq --print-uris fribidi=1.0.13-3build1
'http://archive.ubuntu.com/ubuntu/pool/main/f/fribidi/fribidi_1.0.13-3build1.dsc' fribidi_1.0.13-3build1.dsc 2439 SHA512:3f2dfad48107ebb7477654414f1f2818040a63bb017a865bf9ff6bb669c22c584e984bf90cc023abe4fec63933e779bc2cf89ca57d2c796bbd319329c5efdf15
'http://archive.ubuntu.com/ubuntu/pool/main/f/fribidi/fribidi_1.0.13.orig.tar.xz' fribidi_1.0.13.orig.tar.xz 1170100 SHA512:09357d842ff9e05b918f826e28e4a25ad996e17f73242ee9ce53fae9f37ec6c639f9cae4271577f6e0269f34265afc893858225c4a94610f0a6ee7580fb1fe07
'http://archive.ubuntu.com/ubuntu/pool/main/f/fribidi/fribidi_1.0.13-3build1.debian.tar.xz' fribidi_1.0.13-3build1.debian.tar.xz 8992 SHA512:a772c10d41ed7ae62ce042cf89563c64f26959b7bdcbe285d5dbc4b848ddf64005d658ac3cbdfa65d3327be6cf028bff87e5adfe025f78749b67f790316efa7b
```

### `dpkg` source package: `gcc-14=14.2.0-4ubuntu2~24.04.2`

Binary Packages:

- `gcc-14-base:amd64=14.2.0-4ubuntu2~24.04.2`
- `libgcc-s1:amd64=14.2.0-4ubuntu2~24.04.2`
- `libgomp1:amd64=14.2.0-4ubuntu2~24.04.2`
- `libstdc++6:amd64=14.2.0-4ubuntu2~24.04.2`

Licenses: (parsed from: `/usr/share/doc/gcc-14-base/copyright`, `/usr/share/doc/libgcc-s1/copyright`, `/usr/share/doc/libgomp1/copyright`, `/usr/share/doc/libstdc++6/copyright`)

- `Artistic`
- `GFDL-1.2`
- `GPL`
- `GPL-3`
- `LGPL`

Source:

```console
$ apt-get source -qq --print-uris gcc-14=14.2.0-4ubuntu2~24.04.2
'http://security.ubuntu.com/ubuntu/pool/main/g/gcc-14/gcc-14_14.2.0.orig.tar.gz' gcc-14_14.2.0.orig.tar.gz 97158172 SHA512:88621e344786a78d825110dbd46a9dc811ab0a3414bde97a700b0c90991020dc31dbba89cdbed24ef2875a63ae9c0adffdbc1064262e5270d80920c9964bfb21
'http://security.ubuntu.com/ubuntu/pool/main/g/gcc-14/gcc-14_14.2.0-4ubuntu2%7e24.04.2.debian.tar.xz' gcc-14_14.2.0-4ubuntu2~24.04.2.debian.tar.xz 1951192 SHA512:fab87738cfa5a4532b09006eb158d6826b0e56eecdac3b6095864801d51eeda465e85b82031f5848ac97ba9c01f48d012344768eb1eaa0d810ad940bcc4ffe95
'http://security.ubuntu.com/ubuntu/pool/main/g/gcc-14/gcc-14_14.2.0-4ubuntu2%7e24.04.2.dsc' gcc-14_14.2.0-4ubuntu2~24.04.2.dsc 46925 SHA512:0a69d2c1ca5d3f50166fc84be404ca5011dadb56af117db401911853974579f5ffb11c10ecdb3812131ec2e1b00bf0ba36248994474aaa2ba3a907eae5123f62
```

### `dpkg` source package: `gdbm=1.23-5.1build1`

Binary Packages:

- `libgdbm-compat4t64:amd64=1.23-5.1build1`
- `libgdbm6t64:amd64=1.23-5.1build1`

Licenses: (parsed from: `/usr/share/doc/libgdbm-compat4t64/copyright`, `/usr/share/doc/libgdbm6t64/copyright`)

- `GFDL-NIV-1.3+`
- `GPL-2`
- `GPL-2+`
- `GPL-3`
- `GPL-3+`

Source:

```console
$ apt-get source -qq --print-uris gdbm=1.23-5.1build1
'http://archive.ubuntu.com/ubuntu/pool/main/g/gdbm/gdbm_1.23-5.1build1.dsc' gdbm_1.23-5.1build1.dsc 2608 SHA512:306270e281aa258ed61084ecceb7e9543edecb2178ab4ed584f95df9fcf22572fe4517d59c1f4a3ed26793ea0c3b289ca24f290431cfd1994bc0a03621d8fb99
'http://archive.ubuntu.com/ubuntu/pool/main/g/gdbm/gdbm_1.23.orig.tar.gz' gdbm_1.23.orig.tar.gz 1115854 SHA512:918080cb0225b221c11eb7339634a95e00c526072395f7a3d46ccf42ef020dea7c4c5bec34aff2c4f16033e1fff6583252b7e978f68b8d7f8736b0e025838e10
'http://archive.ubuntu.com/ubuntu/pool/main/g/gdbm/gdbm_1.23.orig.tar.gz.asc' gdbm_1.23.orig.tar.gz.asc 181 SHA512:6653751c04584f10aa3325bd1cb5b9f7970a786dd2a99602ea620c11a86a9ba5c342aa52627bd06c03da822e9e1600dc034d9a8f42856a287fd67f6b9f161c71
'http://archive.ubuntu.com/ubuntu/pool/main/g/gdbm/gdbm_1.23-5.1build1.debian.tar.xz' gdbm_1.23-5.1build1.debian.tar.xz 18524 SHA512:93936a3cb86632d3ba4c2c4275e045749d04cd0ef3caf88fce52e2de46ac419ef75478f7ccb1b8d89de0f8c6835fe5231aa85884e2ba095950f3831e26947855
```

### `dpkg` source package: `glib2.0=2.80.0-6ubuntu3.10`

Binary Packages:

- `libglib2.0-0t64:amd64=2.80.0-6ubuntu3.10`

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
$ apt-get source -qq --print-uris glib2.0=2.80.0-6ubuntu3.10
'http://archive.ubuntu.com/ubuntu/pool/main/g/glib2.0/glib2.0_2.80.0.orig-unicode-data.tar.xz' glib2.0_2.80.0.orig-unicode-data.tar.xz 263364 SHA512:1d1c00d7416d90aac86d851fc2df94f2a97cb100a3b99f2ac28a0660deea64b994f56bbc7c05b6c7ef3b6c3a2cb18267ebc5d189abf58bd922321b509c86e2b6
'http://archive.ubuntu.com/ubuntu/pool/main/g/glib2.0/glib2.0_2.80.0.orig.tar.xz' glib2.0_2.80.0.orig.tar.xz 5510536 SHA512:1514d62aeb4c4a1a1048ae0f84f7db7f0dbf355772b2dadf6a34ec547045b163a5e28331b096e7616fe3c9c19bed98025a0202b05073f5d7ee901d0efaffe143
'http://archive.ubuntu.com/ubuntu/pool/main/g/glib2.0/glib2.0_2.80.0-6ubuntu3.10.debian.tar.xz' glib2.0_2.80.0-6ubuntu3.10.debian.tar.xz 178808 SHA512:c75e75f0bbb451356288abc09d9bd2d6a822938035c3e4324178e6d3bd1942e7100c85c09b1c81a84695d7624b56c33749f66cfe95e9e795e889d0316ba3b2a2
'http://archive.ubuntu.com/ubuntu/pool/main/g/glib2.0/glib2.0_2.80.0-6ubuntu3.10.dsc' glib2.0_2.80.0-6ubuntu3.10.dsc 4080 SHA512:95e6a37b24d48bc66070a8d8b29be544677ef43593ac8ca92dc8a77f1faa9d4fc6be957d7af1a8c15b381157290a441ccff7ccaabed217d0033985e2511c5922
```

### `dpkg` source package: `glibc=2.39-0ubuntu8.13`

Binary Packages:

- `libc-bin=2.39-0ubuntu8.13`
- `libc6:amd64=2.39-0ubuntu8.13`

Licenses: (parsed from: `/usr/share/doc/libc-bin/copyright`, `/usr/share/doc/libc6/copyright`)

- `GFDL-1.3`
- `GPL-2`
- `LGPL-2.1`

Source:

```console
$ apt-get source -qq --print-uris glibc=2.39-0ubuntu8.13
'http://archive.ubuntu.com/ubuntu/pool/main/g/glibc/glibc_2.39.orig.tar.xz' glibc_2.39.orig.tar.xz 18520988 SHA512:818f58172a52815b4338ea9f2a69ecaa3335492b9f8f64cbf8afb24c0d737982341968ecd79631cae3d3074ab0ae4bc6056fc4ba3ffe790849dc374835cd57e2
'http://archive.ubuntu.com/ubuntu/pool/main/g/glibc/glibc_2.39.orig.tar.xz.asc' glibc_2.39.orig.tar.xz.asc 833 SHA512:5c054af523bbf5c2453363c023eadd1a75b6a5ff55c739011030115d3b117dbfc7d80cc74fbf157ea74a8d24aa14ff560c675374f875ec5c1ed3030e26a5ee07
'http://archive.ubuntu.com/ubuntu/pool/main/g/glibc/glibc_2.39-0ubuntu8.13.debian.tar.xz' glibc_2.39-0ubuntu8.13.debian.tar.xz 518964 SHA512:06074bb3f746d58b529d7ae867f111111f637c6af72c41469d2197c803cab396609e21d85c3a116dc5aa502db35d92d9465113f68dcf74497d1121c635599485
'http://archive.ubuntu.com/ubuntu/pool/main/g/glibc/glibc_2.39-0ubuntu8.13.dsc' glibc_2.39-0ubuntu8.13.dsc 9391 SHA512:0a1097aeff67999c4c5c7d3d7725b9d3c8aa62b4c29895779c2c05793920c7ba8e3ea2502d786d9cc314efc02ff22fe24b295b556b37dcdc49acd137775208b4
```

### `dpkg` source package: `gmp=2:6.3.0+dfsg-2ubuntu6.1`

Binary Packages:

- `libgmp10:amd64=2:6.3.0+dfsg-2ubuntu6.1`

Licenses: (parsed from: `/usr/share/doc/libgmp10/copyright`)

- `GPL-2`
- `GPL-2+`
- `GPL-3`
- `GPL-3+`
- `GPL-3+ with Bison exception`
- `LGPL-3`
- `LGPL-3+`

Source:

```console
$ apt-get source -qq --print-uris gmp=2:6.3.0+dfsg-2ubuntu6.1
'http://archive.ubuntu.com/ubuntu/pool/main/g/gmp/gmp_6.3.0%2bdfsg.orig.tar.xz' gmp_6.3.0+dfsg.orig.tar.xz 1870556 SHA512:a422b29024464aeb26c69f64be1bc37407d74e0290f44f67fc040fe38b97f3eb7aa6ba8380722ef36cac39816d1c4f24b771159fb86d5979ef0791dcdef708bc
'http://archive.ubuntu.com/ubuntu/pool/main/g/gmp/gmp_6.3.0%2bdfsg-2ubuntu6.1.debian.tar.xz' gmp_6.3.0+dfsg-2ubuntu6.1.debian.tar.xz 38908 SHA512:6c64c2cacd9736f7bd88fe6364a2f6f7281d0f3031b602d3dbfed8b9035bc2f024462498dda0efdec4d3a411d15a80c6c8fa3283c149d3d0fb2f77665c470880
'http://archive.ubuntu.com/ubuntu/pool/main/g/gmp/gmp_6.3.0%2bdfsg-2ubuntu6.1.dsc' gmp_6.3.0+dfsg-2ubuntu6.1.dsc 2345 SHA512:e6e58b32456ebc4fcb86e1a82553030439ff5c26bbbf48d9a26bca5ebab4d0f81fb587f262a94f8e7158edb14b538bcf3f5bc0ed0bd32ea5b1d950820b286a88
```

### `dpkg` source package: `gnupg2=2.4.4-2ubuntu17.7`

Binary Packages:

- `dirmngr=2.4.4-2ubuntu17.7`
- `gnupg=2.4.4-2ubuntu17.7`
- `gnupg-utils=2.4.4-2ubuntu17.7`
- `gpg=2.4.4-2ubuntu17.7`
- `gpg-agent=2.4.4-2ubuntu17.7`
- `gpgconf=2.4.4-2ubuntu17.7`
- `gpgsm=2.4.4-2ubuntu17.7`
- `gpgv=2.4.4-2ubuntu17.7`
- `keyboxd=2.4.4-2ubuntu17.7`

Licenses: (parsed from: `/usr/share/doc/dirmngr/copyright`, `/usr/share/doc/gnupg/copyright`, `/usr/share/doc/gnupg-utils/copyright`, `/usr/share/doc/gpg/copyright`, `/usr/share/doc/gpg-agent/copyright`, `/usr/share/doc/gpgconf/copyright`, `/usr/share/doc/gpgsm/copyright`, `/usr/share/doc/gpgv/copyright`, `/usr/share/doc/keyboxd/copyright`)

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
$ apt-get source -qq --print-uris gnupg2=2.4.4-2ubuntu17.7
'http://archive.ubuntu.com/ubuntu/pool/main/g/gnupg2/gnupg2_2.4.4.orig.tar.bz2' gnupg2_2.4.4.orig.tar.bz2 7886036 SHA512:3d1a3b08d1ce2319d238d8be96591e418ede1dc0b4ede33a4cc2fe40e9c56d5bbc27b1984736d8a786e7f292ddbc836846a8bdb4bf89f064e953c37cb54b94ef
'http://archive.ubuntu.com/ubuntu/pool/main/g/gnupg2/gnupg2_2.4.4-2ubuntu17.7.debian.tar.xz' gnupg2_2.4.4-2ubuntu17.7.debian.tar.xz 99072 SHA512:925eb771aff12baae1f45daaacdd75d280a7be63ed0dacba01217ec5f07b70d8f0c562645e16d862deaeafa2b50c09fe88e1709c7c4e9208a453c2b47ebb84c3
'http://archive.ubuntu.com/ubuntu/pool/main/g/gnupg2/gnupg2_2.4.4-2ubuntu17.7.dsc' gnupg2_2.4.4-2ubuntu17.7.dsc 3749 SHA512:f6b05406530163296ead9ac0a904355dccb692994b07e61a81cd003b490e6c4f04020f1c8d59df48472fd53ef1be08a4a1a6b4d45c6bd080466c7878ca9d2575
```

### `dpkg` source package: `gnutls28=3.8.3-1.1ubuntu3.6`

Binary Packages:

- `libgnutls30t64:amd64=3.8.3-1.1ubuntu3.6`

Licenses: (parsed from: `/usr/share/doc/libgnutls30t64/copyright`)

- `Apache-2.0`
- `BSD-3-Clause`
- `CC0 license`
- `Expat`
- `GFDL-1.3`
- `GPL`
- `GPL-3`
- `GPLv3+`
- `LGPL`
- `LGPL-3`
- `LGPLv2.1+`
- `LGPLv3+_or_GPLv2+`
- `The main library is licensed under GNU Lesser`

Source:

```console
$ apt-get source -qq --print-uris gnutls28=3.8.3-1.1ubuntu3.6
'http://archive.ubuntu.com/ubuntu/pool/main/g/gnutls28/gnutls28_3.8.3.orig.tar.xz' gnutls28_3.8.3.orig.tar.xz 6463720 SHA512:74eddba01ce4c2ffdca781c85db3bb52c85f1db3c09813ee2b8ceea0608f92ca3912fd9266f55deb36a8ba4d01802895ca5d5d219e7d9caec45e1a8534e45a84
'http://archive.ubuntu.com/ubuntu/pool/main/g/gnutls28/gnutls28_3.8.3.orig.tar.xz.asc' gnutls28_3.8.3.orig.tar.xz.asc 854 SHA512:8a13a834b57172b9504313eeb7d733d2c3d72971dd8adaa837bbd9d73b12fe2a67f7d07fbbaf643a34ff95acaa82458a88ce4118152ede8ece9be5a089b693c8
'http://archive.ubuntu.com/ubuntu/pool/main/g/gnutls28/gnutls28_3.8.3-1.1ubuntu3.6.debian.tar.xz' gnutls28_3.8.3-1.1ubuntu3.6.debian.tar.xz 124984 SHA512:90e6613ac130915f66046526fb8043fece53aabc922f35aedcfd581df6d31824c3308685c0775683184e1af6d76216dd0790bfff842c224492e7273f1306b46e
'http://archive.ubuntu.com/ubuntu/pool/main/g/gnutls28/gnutls28_3.8.3-1.1ubuntu3.6.dsc' gnutls28_3.8.3-1.1ubuntu3.6.dsc 3397 SHA512:2a7f9a92718d972738e92345de4dd68da4ede8e3e5aba311626b6d1b3b53e9e5d8c8a470524b6fe76624141a77e5223208854e13cc96d4ba3d7a24cfdd1a4d59
```

### `dpkg` source package: `graphite2=1.3.14-2ubuntu0.24.04.1`

Binary Packages:

- `libgraphite2-3:amd64=1.3.14-2ubuntu0.24.04.1`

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
$ apt-get source -qq --print-uris graphite2=1.3.14-2ubuntu0.24.04.1
'http://archive.ubuntu.com/ubuntu/pool/main/g/graphite2/graphite2_1.3.14.orig.tar.gz' graphite2_1.3.14.orig.tar.gz 6629829 SHA512:49d127964d3f5c9403c7aecbfb5b18f32f25fe4919a81c49e0534e7123fe845423e16b0b8c8baaae21162b1150ab3e0f1c22c344e07d4364b6b8473c40a0822c
'http://archive.ubuntu.com/ubuntu/pool/main/g/graphite2/graphite2_1.3.14-2ubuntu0.24.04.1.debian.tar.xz' graphite2_1.3.14-2ubuntu0.24.04.1.debian.tar.xz 15004 SHA512:41252c18dc437a43235113c8d73b4b0d4e5ae5a79b5792b4e3031f5ff2b7e81f3c34aef69dac7717bd7918ec76608a375c32cafcbd9908e09ebfb65962fd9c9e
'http://archive.ubuntu.com/ubuntu/pool/main/g/graphite2/graphite2_1.3.14-2ubuntu0.24.04.1.dsc' graphite2_1.3.14-2ubuntu0.24.04.1.dsc 2682 SHA512:be50be00243d3dca61c2ba58e3f13ee38e6925fa04c1dd076dc4a16c30d480be992c3f02dfd5edea0ec3a38273896ef15cc5b1c880fdbca7ac1b803e3a04c35f
```

### `dpkg` source package: `grep=3.11-4build1`

Binary Packages:

- `grep=3.11-4build1`

Licenses: (parsed from: `/usr/share/doc/grep/copyright`)

- `GPL-3`
- `GPL-3+`

Source:

```console
$ apt-get source -qq --print-uris grep=3.11-4build1
'http://archive.ubuntu.com/ubuntu/pool/main/g/grep/grep_3.11-4build1.dsc' grep_3.11-4build1.dsc 2379 SHA512:5106f25775f36ba92fd7d73634d8c271fcea7dc9defef2f84d6080eb6a47dd0b1194272807267413807aa35d945c9bb66f076162d3eba539cc35eca5d255d2f9
'http://archive.ubuntu.com/ubuntu/pool/main/g/grep/grep_3.11.orig.tar.xz' grep_3.11.orig.tar.xz 1703776 SHA512:f254a1905a08c8173e12fbdd4fd8baed9a200217fba9d7641f0d78e4e002c1f2a621152d67027d9b25f0bb2430898f5233dc70909d8464fd13d7dd9298e65c42
'http://archive.ubuntu.com/ubuntu/pool/main/g/grep/grep_3.11.orig.tar.xz.asc' grep_3.11.orig.tar.xz.asc 833 SHA512:487aba063373ca0594c519991f19b2a6a33b3da0d74735c890f3828fd0880e7e6f64495d2c8f9efa5da53d1eb2d446609bab2399a4b89dcb4510a632e31ffb54
'http://archive.ubuntu.com/ubuntu/pool/main/g/grep/grep_3.11-4build1.debian.tar.xz' grep_3.11-4build1.debian.tar.xz 20584 SHA512:212c903c240071dda1d8e966991908730af26746558078262aa32b6b0683487cb510d9b9a2c40cafb31024e78e2c74d17eb5681e329aa142b0921b88cacef7eb
```

### `dpkg` source package: `gzip=1.12-1ubuntu3.2`

Binary Packages:

- `gzip=1.12-1ubuntu3.2`

Licenses: (parsed from: `/usr/share/doc/gzip/copyright`)

- `FSF-manpages`
- `GFDL-1.3+-no-invariant`
- `GFDL-3`
- `GPL-3`
- `GPL-3+`

Source:

```console
$ apt-get source -qq --print-uris gzip=1.12-1ubuntu3.2
'http://archive.ubuntu.com/ubuntu/pool/main/g/gzip/gzip_1.12.orig.tar.xz' gzip_1.12.orig.tar.xz 825548 SHA512:116326fe991828227de150336a0c016f4fe932dfbb728a16b4a84965256d9929574a4f5cfaf3cf6bb4154972ef0d110f26ab472c93e62ec9a5fd7a5d65abea24
'http://archive.ubuntu.com/ubuntu/pool/main/g/gzip/gzip_1.12-1ubuntu3.2.debian.tar.xz' gzip_1.12-1ubuntu3.2.debian.tar.xz 22820 SHA512:5a5281803f6712bbd4271c73420ed3d0447b591313505783bf98b6cf4ca6e13182fc95c071a62dbaea70f0d73d49aae4fa3460c765797afbab2ea80cff2b0ec4
'http://archive.ubuntu.com/ubuntu/pool/main/g/gzip/gzip_1.12-1ubuntu3.2.dsc' gzip_1.12-1ubuntu3.2.dsc 2042 SHA512:ae15e5cfb183c8f9dd68387dd31e05f68da556e1072ff2c18dd260e79e83d5ed5766e3197707a7ff34f1d7f60aae018dc3fbbc1cc3c3355346aa63faca6a8151
```

### `dpkg` source package: `harfbuzz=8.3.0-2ubuntu0.1`

Binary Packages:

- `libharfbuzz0b:amd64=8.3.0-2ubuntu0.1`

Licenses: (parsed from: `/usr/share/doc/libharfbuzz0b/copyright`)

- `Apache-2.0`
- `CC0-1.0`
- `Expat`
- `FSFAP`
- `FSFUL`
- `FSFULLR`
- `GPL-2`
- `GPL-2+ with AutoConf exception`
- `GPL-2+ with Font exception`
- `GPL-2+ with LibTool exception`
- `GPL-3`
- `GPL-3+`
- `GPL-3+ with AutoConf exception`
- `ISC`
- `LGPL-2.1`
- `LGPL-2.1+`
- `MIT`
- `Monotype`
- `OFL-1.1`
- `UFL-1.0`
- `Unicode`

Source:

```console
$ apt-get source -qq --print-uris harfbuzz=8.3.0-2ubuntu0.1
'http://archive.ubuntu.com/ubuntu/pool/main/h/harfbuzz/harfbuzz_8.3.0.orig.tar.xz' harfbuzz_8.3.0.orig.tar.xz 19002808 SHA512:6b8753c0b55d34a1a46a64466b9b0de8bc4748c42b29fa9463616a5f48db08ceb4a80cce416e10861778b98dc96d0638d9dd8d7204e404662154f419f3f61f21
'http://archive.ubuntu.com/ubuntu/pool/main/h/harfbuzz/harfbuzz_8.3.0-2ubuntu0.1.debian.tar.xz' harfbuzz_8.3.0-2ubuntu0.1.debian.tar.xz 20600 SHA512:050197761ced0fb915bf5d1a983742b20faf906184bc188658d14d982d2dbdd9c4c0c659acb85a6c5c8fd238802940fa49dcf2cf285385f9294c03d7007fffb8
'http://archive.ubuntu.com/ubuntu/pool/main/h/harfbuzz/harfbuzz_8.3.0-2ubuntu0.1.dsc' harfbuzz_8.3.0-2ubuntu0.1.dsc 3048 SHA512:6ea6f7c43dd514a54cd75471f5257a678c877291b4825cfac801dbf37fd9e6c2da0ca22a9ffae0431d80fd10dd04a285bf6f375e573eb24c141560f505e928b1
```

### `dpkg` source package: `hostname=3.23+nmu2ubuntu2`

Binary Packages:

- `hostname=3.23+nmu2ubuntu2`

Licenses: (parsed from: `/usr/share/doc/hostname/copyright`)

- `GPL-2`

Source:

```console
$ apt-get source -qq --print-uris hostname=3.23+nmu2ubuntu2
'http://archive.ubuntu.com/ubuntu/pool/main/h/hostname/hostname_3.23%2bnmu2ubuntu2.dsc' hostname_3.23+nmu2ubuntu2.dsc 1567 SHA512:a61538c601492aaba10aafc2b181f3db3f7f0ef768ce5fe4da1c4dece8655247627a77df89a7700938c665792cd134a46bfa8dd20ae59e7d0ccc199bd43b06a6
'http://archive.ubuntu.com/ubuntu/pool/main/h/hostname/hostname_3.23%2bnmu2ubuntu2.tar.xz' hostname_3.23+nmu2ubuntu2.tar.xz 13276 SHA512:ce7606f7bd3be9a2a2089955c1510244c8b5ef76d9e1978547870f2ff6e5fbb6cd12c040f38dc5473c46a2d77e7e7257da5787638cf5619adcced206c2c34419
```

### `dpkg` source package: `icu=74.2-1ubuntu3.3`

Binary Packages:

- `libicu74:amd64=74.2-1ubuntu3.3`

Licenses: (parsed from: `/usr/share/doc/libicu74/copyright`)

- `GPL-3`
- `MIT`

Source:

```console
$ apt-get source -qq --print-uris icu=74.2-1ubuntu3.3
'http://archive.ubuntu.com/ubuntu/pool/main/i/icu/icu_74.2.orig.tar.gz' icu_74.2.orig.tar.gz 26618071 SHA512:0cbe29122370ba03a8fb5b0f1494f598748044ad2aa4d66ba65fe98ebeb88da2d73d324ad6bfc44e004846e0ab5c9a34d1fdf3d6bdb3095c0d47e929b943e6db
'http://archive.ubuntu.com/ubuntu/pool/main/i/icu/icu_74.2.orig.tar.gz.asc' icu_74.2.orig.tar.gz.asc 659 SHA512:e961664f91a66afe898041fb42950f925854cfe7f5a287f691b90ad79c215a14300cdd1aad94a310aa2b1cdda3d850ab978d1fe2eadba5fd46f375f4bcefcd11
'http://archive.ubuntu.com/ubuntu/pool/main/i/icu/icu_74.2-1ubuntu3.3.debian.tar.xz' icu_74.2-1ubuntu3.3.debian.tar.xz 66372 SHA512:7774013ee43ee95f5a5be0ab0e427a53fea8b63569c499b1dd276cfc21d3888dfd39cc607f3fd60c97b1aa09111ca3da477dc509fd34e307585379f950f834f3
'http://archive.ubuntu.com/ubuntu/pool/main/i/icu/icu_74.2-1ubuntu3.3.dsc' icu_74.2-1ubuntu3.3.dsc 2351 SHA512:2569df664e000770352cbdc5a1aef0eba7df5609042fb4e87cab5dc4e4ff5bde2007e8aa4d9adc013384e3cdc698164222733873e19997acfc019df002228bb3
```

### `dpkg` source package: `init-system-helpers=1.66ubuntu1`

Binary Packages:

- `init-system-helpers=1.66ubuntu1`

Licenses: (parsed from: `/usr/share/doc/init-system-helpers/copyright`)

- `BSD-3-clause`
- `GPL-2`
- `GPL-2+`

Source:

```console
$ apt-get source -qq --print-uris init-system-helpers=1.66ubuntu1
'http://archive.ubuntu.com/ubuntu/pool/main/i/init-system-helpers/init-system-helpers_1.66ubuntu1.dsc' init-system-helpers_1.66ubuntu1.dsc 2353 SHA512:f6aafcef04d63b54d6ff273312ff2a9194345b8725bfbbaac69793a3d016cbda730f2de8de9862d8038c36ca0fba39b868d6d640701ccf8db417094816d0e9db
'http://archive.ubuntu.com/ubuntu/pool/main/i/init-system-helpers/init-system-helpers_1.66ubuntu1.tar.xz' init-system-helpers_1.66ubuntu1.tar.xz 45100 SHA512:222f73347b0ce9eb137c8ce5dc36e9fedbc8dc5ed3f1fde7fbf52258a5437d0a10d3d610ca1d1b206646bb92a5355d1061705440b2d22d9109b5de6d1cb92e98
```

### `dpkg` source package: `isodate=0.6.1-2`

Binary Packages:

- `python3-isodate=0.6.1-2`

Licenses: (parsed from: `/usr/share/doc/python3-isodate/copyright`)

- `BSD-3-clause`

Source:

```console
$ apt-get source -qq --print-uris isodate=0.6.1-2
'http://archive.ubuntu.com/ubuntu/pool/universe/i/isodate/isodate_0.6.1-2.dsc' isodate_0.6.1-2.dsc 2058 SHA512:1bb4468f6547775124be891491c024a9701c16569fbc296ddd72f331bf9bc79563ed2a822dd48c67972c6043088d2515cc558087e015be473906f639c0d68180
'http://archive.ubuntu.com/ubuntu/pool/universe/i/isodate/isodate_0.6.1.orig.tar.gz' isodate_0.6.1.orig.tar.gz 28443 SHA512:437e420ec7ee68dedded825f30d3289eeb0da526208443e5a8e50fe70f12309515e1285b21132d26e6d4c1683f90dfa1d401582042b5e4381fe7ab0e34af26b6
'http://archive.ubuntu.com/ubuntu/pool/universe/i/isodate/isodate_0.6.1-2.debian.tar.xz' isodate_0.6.1-2.debian.tar.xz 3648 SHA512:fe384d77327dbcfbb6f31f41bd69cb59f070a869fd072a8014cc9c39a7cb8ee3e7eadd26df38ac4de63e857b0ec3b8d2b913064c797a7f146f89d47be9fe158e
```

### `dpkg` source package: `jbigkit=2.1-6.1ubuntu2`

Binary Packages:

- `libjbig0:amd64=2.1-6.1ubuntu2`

Licenses: (parsed from: `/usr/share/doc/libjbig0/copyright`)

- `GPL-2`
- `GPL-2+`

Source:

```console
$ apt-get source -qq --print-uris jbigkit=2.1-6.1ubuntu2
'http://archive.ubuntu.com/ubuntu/pool/main/j/jbigkit/jbigkit_2.1-6.1ubuntu2.dsc' jbigkit_2.1-6.1ubuntu2.dsc 2199 SHA512:6c5e2f89ed58fd018e27fa73352952192a347c19f8c0a454a2c9e3f9ab90d06bc578f522b32d074100f5de44a8d9d62b3d096fbb7f5f01e2bd803b37a8104de3
'http://archive.ubuntu.com/ubuntu/pool/main/j/jbigkit/jbigkit_2.1.orig.tar.gz' jbigkit_2.1.orig.tar.gz 438710 SHA512:c4127480470ef90db1ef3bd2caa444df10b50ed8df0bc9997db7612cb48b49278baf44965028f1807a21028eb965d677e015466306b44683c4ec75a23e1922cf
'http://archive.ubuntu.com/ubuntu/pool/main/j/jbigkit/jbigkit_2.1-6.1ubuntu2.debian.tar.xz' jbigkit_2.1-6.1ubuntu2.debian.tar.xz 11172 SHA512:1ecf331f4e530f5f3105c57c2d7b366591f113220745f143b9335f3e383bf04dd963d61aecc4c8eb16ef4ecc74a2f5e2743779d95dcd8626dc6eaea8b2824c18
```

### `dpkg` source package: `jinja2=3.1.2-1ubuntu1.3`

Binary Packages:

- `python3-jinja2=3.1.2-1ubuntu1.3`

Licenses: (parsed from: `/usr/share/doc/python3-jinja2/copyright`)

- `GPL`

Source:

```console
$ apt-get source -qq --print-uris jinja2=3.1.2-1ubuntu1.3
'http://archive.ubuntu.com/ubuntu/pool/main/j/jinja2/jinja2_3.1.2.orig.tar.gz' jinja2_3.1.2.orig.tar.gz 268239 SHA512:5dfe122c1beef5305b34d25f22f96607bd3a6cba098b03091850ea36fefe62b645a7218d7584b35bea252393ac922c9bb3654a9e90f23bcfb273e811fcf2f2c1
'http://archive.ubuntu.com/ubuntu/pool/main/j/jinja2/jinja2_3.1.2-1ubuntu1.3.debian.tar.xz' jinja2_3.1.2-1ubuntu1.3.debian.tar.xz 15844 SHA512:23a12c0118cdab29c1940b2dd159e2c2517c47e136f46e91791ca0a082c6f5a86d41581492b8728e9191df70e7abea7aefeac69b1156df9c6ce3fa6ea4c9ab2a
'http://archive.ubuntu.com/ubuntu/pool/main/j/jinja2/jinja2_3.1.2-1ubuntu1.3.dsc' jinja2_3.1.2-1ubuntu1.3.dsc 2341 SHA512:726f998ce22f2338afd55635086f68b331ee074585b504fccfcc571576f3c7bb8bd4b7489939f37a32402c7db716d09734c38996e40a7f9d5276568d5a32cb5d
```

### `dpkg` source package: `keyutils=1.6.3-3build1`

Binary Packages:

- `libkeyutils1:amd64=1.6.3-3build1`

Licenses: (parsed from: `/usr/share/doc/libkeyutils1/copyright`)

- `GPL-2`
- `GPL-2+`
- `LGPL-2`
- `LGPL-2+`

Source:

```console
$ apt-get source -qq --print-uris keyutils=1.6.3-3build1
'http://archive.ubuntu.com/ubuntu/pool/main/k/keyutils/keyutils_1.6.3-3build1.dsc' keyutils_1.6.3-3build1.dsc 2211 SHA512:8a40b63e5c4ef4ae645ffdfc865ed91192a7dfc65c8271e59388e63d867b43ac0da90ca1f5e85682886e4561681b83f3bf8bc6a3d90f205dd0feea116f7a30b8
'http://archive.ubuntu.com/ubuntu/pool/main/k/keyutils/keyutils_1.6.3.orig.tar.gz' keyutils_1.6.3.orig.tar.gz 137022 SHA512:f65965b8566037078b8eeffa66c6fdbe121c8c2bea7fa5bce04cf7ba5ccc50d5b48e51f4a67ca91e4d5d9a12469e7e3eb3036c920ab25e3feba6e93b4c149cf9
'http://archive.ubuntu.com/ubuntu/pool/main/k/keyutils/keyutils_1.6.3-3build1.debian.tar.xz' keyutils_1.6.3-3build1.debian.tar.xz 13456 SHA512:ef729447f8f4adebdb986d115e227bd908b346e26115eb7a0385a084ad69f6772c914744d8c24928587247cd5fc329ed1305e9b006db276d0445b9614f20603f
```

### `dpkg` source package: `krb5=1.20.1-6ubuntu2.12`

Binary Packages:

- `libgssapi-krb5-2:amd64=1.20.1-6ubuntu2.12`
- `libk5crypto3:amd64=1.20.1-6ubuntu2.12`
- `libkrb5-3:amd64=1.20.1-6ubuntu2.12`
- `libkrb5support0:amd64=1.20.1-6ubuntu2.12`

Licenses: (parsed from: `/usr/share/doc/libgssapi-krb5-2/copyright`, `/usr/share/doc/libk5crypto3/copyright`, `/usr/share/doc/libkrb5-3/copyright`, `/usr/share/doc/libkrb5support0/copyright`)

- `GPL-2`

Source:

```console
$ apt-get source -qq --print-uris krb5=1.20.1-6ubuntu2.12
'http://archive.ubuntu.com/ubuntu/pool/main/k/krb5/krb5_1.20.1.orig.tar.gz' krb5_1.20.1.orig.tar.gz 8661660 SHA512:6f57479f13f107cd84f30de5c758eb6b9fc59171329c13e5da6073b806755f8d163eb7bd84767ea861ad6458ea0c9eeb00ee044d3bcad01ef136e9888564b6a2
'http://archive.ubuntu.com/ubuntu/pool/main/k/krb5/krb5_1.20.1-6ubuntu2.12.debian.tar.xz' krb5_1.20.1-6ubuntu2.12.debian.tar.xz 150340 SHA512:173191b5c74e00e0228579d3e9da839e280fb9cad86b977d9a3f9c7a1bf65e11c9ccf96e70e3dd60c2422bafe4c0c55689411da212830968b506430bf6a18f4c
'http://archive.ubuntu.com/ubuntu/pool/main/k/krb5/krb5_1.20.1-6ubuntu2.12.dsc' krb5_1.20.1-6ubuntu2.12.dsc 3846 SHA512:4b8710a8812d2aecefa0d8c7166dc82707fa5ec60d7c014201145e5388f1997087f6a71f0baadee5dcfd6647a133a03bb5a1d758754552ff3a307c3dbe533e26
```

### `dpkg` source package: `lcms2=2.14-2ubuntu0.1`

Binary Packages:

- `liblcms2-2:amd64=2.14-2ubuntu0.1`

Licenses: (parsed from: `/usr/share/doc/liblcms2-2/copyright`)

- `GPL-2`
- `GPL-2+`
- `GPL-3`
- `IJG`
- `MIT`

Source:

```console
$ apt-get source -qq --print-uris lcms2=2.14-2ubuntu0.1
'http://archive.ubuntu.com/ubuntu/pool/main/l/lcms2/lcms2_2.14.orig.tar.gz' lcms2_2.14.orig.tar.gz 7406694 SHA512:92fba0a457ea81590eba0b8d98b7b621da6a83e3857948585e0b524235954954f9ac1670cf6a19b457c0fce22a87899ea4c5810db1ff2acf7c6b6e0dc4b61a1b
'http://archive.ubuntu.com/ubuntu/pool/main/l/lcms2/lcms2_2.14-2ubuntu0.1.debian.tar.xz' lcms2_2.14-2ubuntu0.1.debian.tar.xz 12760 SHA512:d56bd933a8c054d3a43174c9fa148a8c6ff60dbdd39485b4a05bfca2ea69ca888c4fd15fb727e1fd52ad65340eb14f501cb173fe4c3ac83741d182a1c26d4c34
'http://archive.ubuntu.com/ubuntu/pool/main/l/lcms2/lcms2_2.14-2ubuntu0.1.dsc' lcms2_2.14-2ubuntu0.1.dsc 2059 SHA512:48cc08cd8988b4e1206f1d3ba5bad185e45df814816574778259357de39134b2f921d4f7c31a79ed9950b8dc4da17782a0577004a822fc5d254b8928d0a4ba7c
```

### `dpkg` source package: `lerc=4.0.0+ds-4ubuntu2`

Binary Packages:

- `liblerc4:amd64=4.0.0+ds-4ubuntu2`

Licenses: (parsed from: `/usr/share/doc/liblerc4/copyright`)

- `Apache-2.0`

Source:

```console
$ apt-get source -qq --print-uris lerc=4.0.0+ds-4ubuntu2
'http://archive.ubuntu.com/ubuntu/pool/main/l/lerc/lerc_4.0.0%2bds-4ubuntu2.dsc' lerc_4.0.0+ds-4ubuntu2.dsc 2733 SHA512:b9fcf936ebc688ac277f11bc4a1233460d4745269c69d26a71867fc92c06ad7540a81c9275c235b66a9623e7360b03db6a9e1ea7aa668aaa084cae22b174edfc
'http://archive.ubuntu.com/ubuntu/pool/main/l/lerc/lerc_4.0.0%2bds.orig.tar.xz' lerc_4.0.0+ds.orig.tar.xz 348140 SHA512:d5539360fa92f40319466fea73a66d0d03aedff886fb75985bfcaeeb77ef516b9fa24b8d83da09c114bf6090bbd68e64d9ac2649a19315895134fa86023478e1
'http://archive.ubuntu.com/ubuntu/pool/main/l/lerc/lerc_4.0.0%2bds-4ubuntu2.debian.tar.xz' lerc_4.0.0+ds-4ubuntu2.debian.tar.xz 7344 SHA512:61f8c1a0b20e3c3016a7787307325e0a56549ff13f88af815bbdfa5e24285e0a090c05ae51b9c9b068b917a64e808cd329c7204e81273169489ba0727e59d1c7
```

### `dpkg` source package: `less.js=3.13.0+dfsg-11`

Binary Packages:

- `node-less=3.13.0+dfsg-11`

Licenses: (parsed from: `/usr/share/doc/node-less/copyright`)

- `Apache-2.0`
- `Expat`
- `GPL-3`
- `GPL-3+`

Source:

```console
$ apt-get source -qq --print-uris less.js=3.13.0+dfsg-11
'http://archive.ubuntu.com/ubuntu/pool/universe/l/less.js/less.js_3.13.0%2bdfsg-11.dsc' less.js_3.13.0+dfsg-11.dsc 2694 SHA512:4167f108a5986b66082a1b8f76149ad246efebb73cae0850075875f3902bad8f52f03812bce073bf0e70717dbc71790a7a7cb4a1367163930ce0fcae343d21af
'http://archive.ubuntu.com/ubuntu/pool/universe/l/less.js/less.js_3.13.0%2bdfsg.orig-image-size.tar.xz' less.js_3.13.0+dfsg.orig-image-size.tar.xz 6580 SHA512:1975b3a200e834e7579b012ccafa9288bf26801185a9dcae28b49f78eddd9a3471ed6aaaddcc42771007340b8840a3402137ddf389743a8f2359f763773d969a
'http://archive.ubuntu.com/ubuntu/pool/universe/l/less.js/less.js_3.13.0%2bdfsg.orig.tar.xz' less.js_3.13.0+dfsg.orig.tar.xz 576576 SHA512:f6c11681c47a793b41736467b1861a2dc929ed6bdf6b6ffef1c9cdfc40eab2eec3dabdf46242f6a350d09f40f9b49735d5ddfa99c2c3f6dda26658846eb32936
'http://archive.ubuntu.com/ubuntu/pool/universe/l/less.js/less.js_3.13.0%2bdfsg-11.debian.tar.xz' less.js_3.13.0+dfsg-11.debian.tar.xz 12628 SHA512:3ecb5ca5d1b2a4a6b880b7e409a0086e8843c3b4ee5e21abc6bbd6013991b8d7868abcc7c79879605ec5273dbbf22b39b2097018e1cf3e60181d6bdd0bee1608
```

### `dpkg` source package: `libassuan=2.5.6-1build1`

Binary Packages:

- `libassuan0:amd64=2.5.6-1build1`

Licenses: (parsed from: `/usr/share/doc/libassuan0/copyright`)

- `GAP`
- `GAP~FSF`
- `GPL-2`
- `GPL-2+`
- `GPL-2+ with libtool exception`
- `GPL-3`
- `GPL-3+`
- `LGPL-2.1`
- `LGPL-2.1+`
- `LGPL-3`
- `LGPL-3+`

Source:

```console
$ apt-get source -qq --print-uris libassuan=2.5.6-1build1
'http://archive.ubuntu.com/ubuntu/pool/main/liba/libassuan/libassuan_2.5.6-1build1.dsc' libassuan_2.5.6-1build1.dsc 2734 SHA512:5a430eef8b98b19d7750ab96717a36749fd586533290ae3ab0129d4d7236f34c524e5fcdb7cc1105cf1fa16c64f604956ef36af0eb952cbf1308b61819364f57
'http://archive.ubuntu.com/ubuntu/pool/main/liba/libassuan/libassuan_2.5.6.orig.tar.bz2' libassuan_2.5.6.orig.tar.bz2 577012 SHA512:dcca942d222a2c226a7e34ba7988ee0c3c55bd6032166eb472caf2053db89aeeea7a40e93d8c2887c7ee73c5f838e8b0725e8cfb595accc1606646559362f7ee
'http://archive.ubuntu.com/ubuntu/pool/main/liba/libassuan/libassuan_2.5.6.orig.tar.bz2.asc' libassuan_2.5.6.orig.tar.bz2.asc 228 SHA512:aaa1222607320c260d7339a95cca6532947782520b07df3198a5a228129e0247b87f6f3b6fea17590147fbc7345ea36bfa8da45116d3d85c6fc2d4a3df0f629b
'http://archive.ubuntu.com/ubuntu/pool/main/liba/libassuan/libassuan_2.5.6-1build1.debian.tar.xz' libassuan_2.5.6-1build1.debian.tar.xz 14412 SHA512:a09775ff7ab780566ec1385cacb7dcd34b8b418f4472b5285b57d442ab21a4482fa720c43fdd81dda7e042300ff7ff97efa0bdb0ebdf7aa29d71b83ae3ee7b00
```

### `dpkg` source package: `libbsd=0.12.1-1build1.1`

Binary Packages:

- `libbsd0:amd64=0.12.1-1build1.1`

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
$ apt-get source -qq --print-uris libbsd=0.12.1-1build1.1
'http://archive.ubuntu.com/ubuntu/pool/main/libb/libbsd/libbsd_0.12.1.orig.tar.xz' libbsd_0.12.1.orig.tar.xz 444048 SHA512:c45c7861b63295c118f53ce868437ad73887b6764708d0a348b796f5abe2cefc9adbb0dd3be23f6348d6bf63a9920a13b7f90d065299cac5a05ce0376211073a
'http://archive.ubuntu.com/ubuntu/pool/main/libb/libbsd/libbsd_0.12.1.orig.tar.xz.asc' libbsd_0.12.1.orig.tar.xz.asc 833 SHA512:f6c545317b9fe06ce6cfd34e579a5959524ad40f2b25d13617888dd9b79cd5b483e7d24aead540a0bf30a71cd11cc7ca932f41ae60a797b0e881474de9f30543
'http://archive.ubuntu.com/ubuntu/pool/main/libb/libbsd/libbsd_0.12.1-1build1.1.debian.tar.xz' libbsd_0.12.1-1build1.1.debian.tar.xz 18732 SHA512:7c71721236a65058e265e1a47ae4c81aaeab16e3340c6bf734da85c61069150e817194e87087c6a6315c4e0dd0678acaca55fa60463fa1156ee811b5d963abfd
'http://archive.ubuntu.com/ubuntu/pool/main/libb/libbsd/libbsd_0.12.1-1build1.1.dsc' libbsd_0.12.1-1build1.1.dsc 2458 SHA512:2193901671b12cfde5d8c16e84603d49effd3dbc0f0161848df294cf2eeb4db2680e3c0a698e27d760e563e98bc68b738c7a92021a8e847fc211eca0083b136b
```

### `dpkg` source package: `libcap-ng=0.8.4-2build2`

Binary Packages:

- `libcap-ng0:amd64=0.8.4-2build2`

Licenses: (parsed from: `/usr/share/doc/libcap-ng0/copyright`)

- `GPL-2`
- `GPL-2+`
- `GPL-3`
- `LGPL-2.1`
- `LGPL-2.1+`

Source:

```console
$ apt-get source -qq --print-uris libcap-ng=0.8.4-2build2
'http://archive.ubuntu.com/ubuntu/pool/main/libc/libcap-ng/libcap-ng_0.8.4-2build2.dsc' libcap-ng_0.8.4-2build2.dsc 2351 SHA512:bbe5c806e1495dbdd84b80217db334517f792caff349575687e181371c81b2ab503bc120d73eb91bdd084d2a86bec16c852f800fec60ef3ae5c237776f5122f7
'http://archive.ubuntu.com/ubuntu/pool/main/libc/libcap-ng/libcap-ng_0.8.4.orig.tar.gz' libcap-ng_0.8.4.orig.tar.gz 59317 SHA512:3e640ba4bfa2d5b5d0eb463abca3b2c745b10e929571c0ec32eb068bdc41fd95e19f7131893a22ceebb4d1f1083d3d87d9a32f0808442d594ac5940791152acf
'http://archive.ubuntu.com/ubuntu/pool/main/libc/libcap-ng/libcap-ng_0.8.4-2build2.debian.tar.xz' libcap-ng_0.8.4-2build2.debian.tar.xz 7384 SHA512:c21cf4b7df670034773ab883e5149bc28606d11416a5f075c85106395a6d46ea529227e270f9342c910631059b8cf94a55dc5cfa5ec908a6f57d6a8c0a32277e
```

### `dpkg` source package: `libcap2=1:2.66-5ubuntu2.4`

Binary Packages:

- `libcap2:amd64=1:2.66-5ubuntu2.4`

Licenses: (parsed from: `/usr/share/doc/libcap2/copyright`)

- `BSD-3-clause`
- `GPL-2`
- `GPL-2+`

Source:

```console
$ apt-get source -qq --print-uris libcap2=1:2.66-5ubuntu2.4
'http://archive.ubuntu.com/ubuntu/pool/main/libc/libcap2/libcap2_2.66.orig.tar.xz' libcap2_2.66.orig.tar.xz 181592 SHA512:ac005b622f6e065f30ce282a5c87240e7b9da75366ee537aa4835bc501b44bc242c10a4ba4dc070e2415fc7f635d1c3c4e45fbeeaf962cf7973dda82bf6377f0
'http://archive.ubuntu.com/ubuntu/pool/main/libc/libcap2/libcap2_2.66-5ubuntu2.4.debian.tar.xz' libcap2_2.66-5ubuntu2.4.debian.tar.xz 24724 SHA512:d8e7c11b8457de7606d007d8e447c2569a43d937096153b95e7702c4adef8031b0adb89be6d534896c93cb2e9a469eafbd6681d02a5567c33ed35bd2f94b1762
'http://archive.ubuntu.com/ubuntu/pool/main/libc/libcap2/libcap2_2.66-5ubuntu2.4.dsc' libcap2_2.66-5ubuntu2.4.dsc 2319 SHA512:4792efe7caeecddd81aed675be95828fdc03140484303be3548b7f55f0ffcd2fe039c87b4b4cd0f5ef30222adb3bb1baedb8a38f6418b64bd9816f9a318d60c9
```

### `dpkg` source package: `libdeflate=1.19-1build1.1`

Binary Packages:

- `libdeflate0:amd64=1.19-1build1.1`

Licenses: (parsed from: `/usr/share/doc/libdeflate0/copyright`)

- `Expat`

Source:

```console
$ apt-get source -qq --print-uris libdeflate=1.19-1build1.1
'http://archive.ubuntu.com/ubuntu/pool/main/libd/libdeflate/libdeflate_1.19.orig.tar.gz' libdeflate_1.19.orig.tar.gz 187684 SHA512:fe57542a0d28ad61d70bef9b544bb6805f9f30930b16432712b3b1caab041f1f4e64315a4306a0635b96c2632239c5af0e45a3915581d0b89975729fc2e95613
'http://archive.ubuntu.com/ubuntu/pool/main/libd/libdeflate/libdeflate_1.19-1build1.1.debian.tar.xz' libdeflate_1.19-1build1.1.debian.tar.xz 5004 SHA512:1a5ea09ac798d5c426db489bbee748e18c05e2a3dfc38c1e6d3c59612b006b0f26ef2058a4ece36e693d458d5c631c79c653beb2ca074b57f7fda7d0e0fb7f45
'http://archive.ubuntu.com/ubuntu/pool/main/libd/libdeflate/libdeflate_1.19-1build1.1.dsc' libdeflate_1.19-1build1.1.dsc 2306 SHA512:aaa78d544ad00e43f6e425498c77690fd65f3441b88d9501cc2238532ed8414de7794be34bb7e1e37519d5be0c5f2d45c123b3694571271b2a8641d77f440482
```

### `dpkg` source package: `libev=1:4.33-2.1build1`

Binary Packages:

- `libev4t64:amd64=1:4.33-2.1build1`

Licenses: (parsed from: `/usr/share/doc/libev4t64/copyright`)

- `BSD-2-clause`
- `GPL-2`
- `GPL-2+`

Source:

```console
$ apt-get source -qq --print-uris libev=1:4.33-2.1build1
'http://archive.ubuntu.com/ubuntu/pool/universe/libe/libev/libev_4.33-2.1build1.dsc' libev_4.33-2.1build1.dsc 2139 SHA512:b9cf22f57d0df798aaf3fae19adf6d781218738f0b3112740d32616e093d4079ad808a610aeabf1cb8e8f4735314df016183946912d9d6e2ea09b16d5d299d9f
'http://archive.ubuntu.com/ubuntu/pool/universe/libe/libev/libev_4.33.orig.tar.gz' libev_4.33.orig.tar.gz 569527 SHA512:c662a65360115e0b2598e3e8824cf7b33360c43a96ac9233f6b6ea2873a10102551773cad0e89e738541e75af9fd4f3e3c11cd2f251c5703aa24f193128b896b
'http://archive.ubuntu.com/ubuntu/pool/universe/libe/libev/libev_4.33-2.1build1.debian.tar.xz' libev_4.33-2.1build1.debian.tar.xz 5512 SHA512:74431eaeca04c373f41fe0a79cbbbe360883e57bdce8a22feffafc016bc6f317ba8d9c5af6b3550d1768d9248684b06f35959cdcc11edf815e1d949d6ddb042d
```

### `dpkg` source package: `libffi=3.4.6-1build1`

Binary Packages:

- `libffi8:amd64=3.4.6-1build1`

Licenses: (parsed from: `/usr/share/doc/libffi8/copyright`)

- `Expat`
- `GPL`
- `GPL-2+`
- `GPL-3+`
- `LGPL-2.1+`
- `MPL-1.1`
- `X11`
- `public-domain`

Source:

```console
$ apt-get source -qq --print-uris libffi=3.4.6-1build1
'http://archive.ubuntu.com/ubuntu/pool/main/libf/libffi/libffi_3.4.6-1build1.dsc' libffi_3.4.6-1build1.dsc 2055 SHA512:21cc7b6880fac7c143e88a81c47e5144d38bea3fd66f71182d1408f56bfc6801d39481638e04c02bb29dfc2429e3d968b65591cf95d20cfeca6769684d3c86ac
'http://archive.ubuntu.com/ubuntu/pool/main/libf/libffi/libffi_3.4.6.orig.tar.gz' libffi_3.4.6.orig.tar.gz 598175 SHA512:cbacde8911aa6a9fae5c0a8d5959221a25bf8a3310c44a7f4ef755e6676f5226b9f2d1c6cfb36c117ebed10d379aa24b4b7516c3e0dca3bf73f9439057463eb8
'http://archive.ubuntu.com/ubuntu/pool/main/libf/libffi/libffi_3.4.6-1build1.debian.tar.xz' libffi_3.4.6-1build1.debian.tar.xz 10736 SHA512:432e6e7ddb9aecca508f982293112b2bf86f5da2d6d646437b10b2857dadaf2c8aecb1646d2e592c259df26a5240f69cc1411155cbad8c3d942748d6856e587c
```

### `dpkg` source package: `libfontenc=1:1.1.8-1build1`

Binary Packages:

- `libfontenc1:amd64=1:1.1.8-1build1`

**WARNING:** unable to detect licenses! (package likely not compliant with DEP-5)  
If source is available (seen below), check the contents of `debian/copyright` within it.


Source:

```console
$ apt-get source -qq --print-uris libfontenc=1:1.1.8-1build1
'http://archive.ubuntu.com/ubuntu/pool/main/libf/libfontenc/libfontenc_1.1.8-1build1.dsc' libfontenc_1.1.8-1build1.dsc 2428 SHA512:55be0d17d661739a2db3db64d2fe526852303702ad50bf3837a86c5a12edf1538f715be694dae2acee8d70e60c38d6e8c2966dfb22bcd56d713ca5d3d28e90e9
'http://archive.ubuntu.com/ubuntu/pool/main/libf/libfontenc/libfontenc_1.1.8.orig.tar.gz' libfontenc_1.1.8.orig.tar.gz 405168 SHA512:e19903d409601c2bb09acb1608ad9dc6d505eb34987469ac6a9b02cfba780e1b9b6ecb99a997db705a2764f9d7a499c4c5bf74f82b87efa99076c16a098454cf
'http://archive.ubuntu.com/ubuntu/pool/main/libf/libfontenc/libfontenc_1.1.8.orig.tar.gz.asc' libfontenc_1.1.8.orig.tar.gz.asc 833 SHA512:a894871e6ccf354332596a08321431a9aafaab1f1d069a8f031587be19f9a72ad52eeb347dad1ac815c3930a41da906001d510a73cda90a6e4e371c20d77ba28
'http://archive.ubuntu.com/ubuntu/pool/main/libf/libfontenc/libfontenc_1.1.8-1build1.diff.gz' libfontenc_1.1.8-1build1.diff.gz 12099 SHA512:4525f8eb933c1f13fef14885c93a9ab60305af9fea2987c6c42535b01dd97b63e926a826ac577b85d9018c02948b5ebcf6bb16a0c8f5bc14f59fff3db48c6f6f
```

### `dpkg` source package: `libgcrypt20=1.10.3-2ubuntu0.2`

Binary Packages:

- `libgcrypt20:amd64=1.10.3-2ubuntu0.2`

Licenses: (parsed from: `/usr/share/doc/libgcrypt20/copyright`)

- `GPL-2`
- `LGPL`

Source:

```console
$ apt-get source -qq --print-uris libgcrypt20=1.10.3-2ubuntu0.2
'http://archive.ubuntu.com/ubuntu/pool/main/libg/libgcrypt20/libgcrypt20_1.10.3.orig.tar.bz2' libgcrypt20_1.10.3.orig.tar.bz2 3783827 SHA512:8a8d4c61a6622d8481ceb9edc88ec43f58da32e316f79f8d4775325a48f8936aaa9eb355923b39e2c267b784e9c390600daeb62e0c94f00e30bbadb0d8c0865d
'http://archive.ubuntu.com/ubuntu/pool/main/libg/libgcrypt20/libgcrypt20_1.10.3.orig.tar.bz2.asc' libgcrypt20_1.10.3.orig.tar.bz2.asc 390 SHA512:9b176a7bca3b8521fe03c3f771a3d039c4e1da98f6ce61f6c1bbb485e5785ca58e191c4eb54d6c69a1ae79e82d786c22836bef96d30d7b9852b508f3b65fb15a
'http://archive.ubuntu.com/ubuntu/pool/main/libg/libgcrypt20/libgcrypt20_1.10.3-2ubuntu0.2.debian.tar.xz' libgcrypt20_1.10.3-2ubuntu0.2.debian.tar.xz 66364 SHA512:2958fdab5cffe840fd2a381869b440b118c3cd1ddcd5c9146f3fedf6c5c7d9ab2d774e3003284ca607ae167fb3eaa15c31389dddee03b2e257ed5cf05233d4c9
'http://archive.ubuntu.com/ubuntu/pool/main/libg/libgcrypt20/libgcrypt20_1.10.3-2ubuntu0.2.dsc' libgcrypt20_1.10.3-2ubuntu0.2.dsc 2914 SHA512:5cda08cc099cb35d39dc4417692d9933a5f374ced0748a8feb4b8587b1a6e4fe65a0e031c228b1e1a27f970fd90b439e7254335595a0675864687dc8510448e4
```

### `dpkg` source package: `libgpg-error=1.47-3build2.1`

Binary Packages:

- `libgpg-error0:amd64=1.47-3build2.1`

Licenses: (parsed from: `/usr/share/doc/libgpg-error0/copyright`)

- `BSD-3-clause`
- `GPL-3`
- `GPL-3+`
- `LGPL-2.1`
- `LGPL-2.1+`
- `g10-permissive`

Source:

```console
$ apt-get source -qq --print-uris libgpg-error=1.47-3build2.1
'http://archive.ubuntu.com/ubuntu/pool/main/libg/libgpg-error/libgpg-error_1.47.orig.tar.bz2' libgpg-error_1.47.orig.tar.bz2 1020862 SHA512:bbb4b15dae75856ee5b1253568674b56ad155524ae29a075cb5b0a7e74c4af685131775c3ea2226fff2f84ef80855e77aa661645d002b490a795c7ae57b66a30
'http://archive.ubuntu.com/ubuntu/pool/main/libg/libgpg-error/libgpg-error_1.47.orig.tar.bz2.asc' libgpg-error_1.47.orig.tar.bz2.asc 228 SHA512:babf3a17429aa7ad5d952099ea8d21bb5c9ba1bc74ea46f3027e0293449c32365208a05e141fa0bf033491320679b0b212f49919452f3dc63cce5d7f355d7195
'http://archive.ubuntu.com/ubuntu/pool/main/libg/libgpg-error/libgpg-error_1.47-3build2.1.debian.tar.xz' libgpg-error_1.47-3build2.1.debian.tar.xz 18776 SHA512:7e9c008e3d0501fe45d0f9b342d8a8bf88ef7995bba63b458aa419a4592606ad71f731c54287e6e32e6533c84420206f97f8e031a999df6d57a8fd45328f6f55
'http://archive.ubuntu.com/ubuntu/pool/main/libg/libgpg-error/libgpg-error_1.47-3build2.1.dsc' libgpg-error_1.47-3build2.1.dsc 3007 SHA512:4123fef7fe452ad802c1f3d38e63d9bfc0b97610a9b32359316a5cb1fc4d85e7842804360e341e0ad9e52d876c5a0a992a76d094a9c08831af829c6462bfa127
```

### `dpkg` source package: `libidn2=2.3.7-2build1.1`

Binary Packages:

- `libidn2-0:amd64=2.3.7-2build1.1`

Licenses: (parsed from: `/usr/share/doc/libidn2-0/copyright`)

- `GPL-2`
- `GPL-2+`
- `GPL-3`
- `GPL-3+`
- `LGPL-3`
- `LGPL-3+`
- `Unicode`

Source:

```console
$ apt-get source -qq --print-uris libidn2=2.3.7-2build1.1
'http://archive.ubuntu.com/ubuntu/pool/main/libi/libidn2/libidn2_2.3.7.orig.tar.gz' libidn2_2.3.7.orig.tar.gz 2155214 SHA512:eab5702bc0baed45492f8dde43a4d2ea3560ad80645e5f9e0cfa8d3b57bccd7fd782d04638e000ba07924a5d9f85e760095b55189188c4017b94705bef9b4a66
'http://archive.ubuntu.com/ubuntu/pool/main/libi/libidn2/libidn2_2.3.7.orig.tar.gz.asc' libidn2_2.3.7.orig.tar.gz.asc 228 SHA512:00e5f8c3b6b1aef9ee341db99b339217080a57dbe65fba56798d60ad4be971a9535d8ae27e1f243b18b9fc9e900ada6c452b040a6c8094d5e05d8a76d1d79c03
'http://archive.ubuntu.com/ubuntu/pool/main/libi/libidn2/libidn2_2.3.7-2build1.1.debian.tar.xz' libidn2_2.3.7-2build1.1.debian.tar.xz 16468 SHA512:5f8a3e69bcf2dfe58617153b4da23ea1fd9cf9c6aaf894045b8e8f6cb2ab0d8ce73df204fe165fd7ebad3dfda1ddfc1b1442ce5c99fa00d224e3924df64e133c
'http://archive.ubuntu.com/ubuntu/pool/main/libi/libidn2/libidn2_2.3.7-2build1.1.dsc' libidn2_2.3.7-2build1.1.dsc 2651 SHA512:5e382469d7280794c3eac36d0837cdf31bf2719e1dd6332d428da56de2960e7375558e65102359bb46af8c23724cf8d812a2900d36deb70d977e2069dc82db32
```

### `dpkg` source package: `libimagequant=2.18.0-1build1`

Binary Packages:

- `libimagequant0:amd64=2.18.0-1build1`

Licenses: (parsed from: `/usr/share/doc/libimagequant0/copyright`)

- `CC0`
- `GPL-3`
- `GPL-3.0+`
- `MIT`

Source:

```console
$ apt-get source -qq --print-uris libimagequant=2.18.0-1build1
'http://archive.ubuntu.com/ubuntu/pool/main/libi/libimagequant/libimagequant_2.18.0-1build1.dsc' libimagequant_2.18.0-1build1.dsc 2274 SHA512:5e1c11600836ba2ed541c00500181f31f2b53ffd85b5cf38fcc254972a3443eb3991ab843b5e576ac137025195d856d2d839303c13dc203dfd15de1217deb808
'http://archive.ubuntu.com/ubuntu/pool/main/libi/libimagequant/libimagequant_2.18.0.orig.tar.gz' libimagequant_2.18.0.orig.tar.gz 382092 SHA512:ff2d4c2b901108525f403567ed2cc81dcda6e3600c58661de6324abb191ec04d954987e23b9c4d0e02cbec64ab905d717e3a0e1aecc6e1399ecc6126e889a356
'http://archive.ubuntu.com/ubuntu/pool/main/libi/libimagequant/libimagequant_2.18.0-1build1.debian.tar.xz' libimagequant_2.18.0-1build1.debian.tar.xz 3648 SHA512:75fd00b7f5ddedfa422c9b6bc269b81b2adba87f3564580d327c350ee0374ebb9fab0a783b810dfe27adc628b3ec19ce3a28a4295052d00b4dc973d2d159f8bb
```

### `dpkg` source package: `libjpeg-turbo=2.1.5-2ubuntu2`

Binary Packages:

- `libjpeg-turbo8:amd64=2.1.5-2ubuntu2`

Licenses: (parsed from: `/usr/share/doc/libjpeg-turbo8/copyright`)

- `BSD-3-clause`
- `BSD-BY-LC-NE`
- `Expat`
- `NTP`
- `Zlib`

Source:

```console
$ apt-get source -qq --print-uris libjpeg-turbo=2.1.5-2ubuntu2
'http://archive.ubuntu.com/ubuntu/pool/main/libj/libjpeg-turbo/libjpeg-turbo_2.1.5-2ubuntu2.dsc' libjpeg-turbo_2.1.5-2ubuntu2.dsc 2535 SHA512:aaf83542c31e42beb369561f0eee167e6bbb117d535f145a82c029926ba8cbc66a4e2593a608375d63e5aa0fd5d3d0bfa0d4d638168918afd9a62959e3a38079
'http://archive.ubuntu.com/ubuntu/pool/main/libj/libjpeg-turbo/libjpeg-turbo_2.1.5.orig.tar.gz' libjpeg-turbo_2.1.5.orig.tar.gz 2264471 SHA512:20036303fbe5703a5742dc3778cc5deb2eb98d00a9852e7e80ba73c195bba011ec206c090589c482f1153f74505c3fe06d96af00f6beaa65a7fcf7ffaf626fc2
'http://archive.ubuntu.com/ubuntu/pool/main/libj/libjpeg-turbo/libjpeg-turbo_2.1.5-2ubuntu2.debian.tar.xz' libjpeg-turbo_2.1.5-2ubuntu2.debian.tar.xz 108492 SHA512:52a61609f8aa4397be2ff97f40fe8429543d82a1a0bd3bcdee43e79640a0342b537ce7a2d31268172760d9de75683a534609db9ce66874fb20eac3dcb9419038
```

### `dpkg` source package: `libjpeg8-empty=8c-2ubuntu11`

Binary Packages:

- `libjpeg8:amd64=8c-2ubuntu11`

Licenses: (parsed from: `/usr/share/doc/libjpeg8/copyright`)

- `LGPL-2.1`

Source:

```console
$ apt-get source -qq --print-uris libjpeg8-empty=8c-2ubuntu11
'http://archive.ubuntu.com/ubuntu/pool/main/libj/libjpeg8-empty/libjpeg8-empty_8c-2ubuntu11.dsc' libjpeg8-empty_8c-2ubuntu11.dsc 1579 SHA512:345994a54ea05e741e0e6d35f0a7fc39f45c3fc34a995e972ae6b2843baf0b2fcc0bf4726aa7bb86249e39f46a7e23a273d2430d0fcb9bb88f03c6e9d3c912aa
'http://archive.ubuntu.com/ubuntu/pool/main/libj/libjpeg8-empty/libjpeg8-empty_8c-2ubuntu11.tar.gz' libjpeg8-empty_8c-2ubuntu11.tar.gz 1959 SHA512:eb9cec5b6f3fa5e65950b72c14709d33e638b52a2bd2ac2f2297e0edb9e9e224e6da9bbe355e082026b92d980614e8fe40196e4a3ed7cdd560a65f03b138782b
```

### `dpkg` source package: `libksba=1.6.6-1build1`

Binary Packages:

- `libksba8:amd64=1.6.6-1build1`

Licenses: (parsed from: `/usr/share/doc/libksba8/copyright`)

- `FSFUL`
- `GPL-3`
- `LGPL-2.1-or-later`

Source:

```console
$ apt-get source -qq --print-uris libksba=1.6.6-1build1
'http://archive.ubuntu.com/ubuntu/pool/main/libk/libksba/libksba_1.6.6-1build1.dsc' libksba_1.6.6-1build1.dsc 2622 SHA512:9905b22e5b0cdce554951103b8fe95a259aca936f96e90380538f05065d3f1b27a7eee8f54f9372731413c245aa2506614baa8567cdba1a56850765dfb8572fd
'http://archive.ubuntu.com/ubuntu/pool/main/libk/libksba/libksba_1.6.6.orig.tar.bz2' libksba_1.6.6.orig.tar.bz2 708510 SHA512:3b30bef9452ae0c52b4a52e9145fbd6dc57cf7a2b59302e3af063db6b45384e8ed7af62604efd7939b9e0cb5931e946b15609888e9699fafe4acbb0cbf138087
'http://archive.ubuntu.com/ubuntu/pool/main/libk/libksba/libksba_1.6.6.orig.tar.bz2.asc' libksba_1.6.6.orig.tar.bz2.asc 228 SHA512:5bfd9441b3e46b24391c5d9360747c9eaabf9d645ceae27af241d4ed1f7e9cc0fb538dc6d8db757d444eefa8d45b2082fd055256160c59d97bf5121f05d750ef
'http://archive.ubuntu.com/ubuntu/pool/main/libk/libksba/libksba_1.6.6-1build1.debian.tar.xz' libksba_1.6.6-1build1.debian.tar.xz 14816 SHA512:12251deb546de2d2ba6dc2a7f8c01a22218579de7e9a16ae6ecf728e07404fc601bd85f43ce907c056dfdbe9c584887acef9f9a5a7090c75a3fb2c8d2e50d0c3
```

### `dpkg` source package: `libmaxminddb=1.9.1-1build1`

Binary Packages:

- `libmaxminddb0:amd64=1.9.1-1build1`

Licenses: (parsed from: `/usr/share/doc/libmaxminddb0/copyright`)

- `Apache-2.0`
- `BSD-2-clause`
- `BSD-3-clause`
- `BSD-4-clause`
- `CC-BY-SA-3.0`
- `GPL-2`
- `GPL-2+`

Source:

```console
$ apt-get source -qq --print-uris libmaxminddb=1.9.1-1build1
'http://archive.ubuntu.com/ubuntu/pool/main/libm/libmaxminddb/libmaxminddb_1.9.1-1build1.dsc' libmaxminddb_1.9.1-1build1.dsc 2454 SHA512:1a91edbd7ca9637e4b3acd1f13322934f079be91c727cc4f540adb1d7104df708f37b428b5f988e4dd05b475b94f78df12b565f0ccf8be958fe49a4819739462
'http://archive.ubuntu.com/ubuntu/pool/main/libm/libmaxminddb/libmaxminddb_1.9.1.orig.tar.gz' libmaxminddb_1.9.1.orig.tar.gz 243507 SHA512:bd3d0f65a80df52da39be77457dd68fc1bc64f2cf37c3ec0f24af97e6ff00fd0423969a9016cc7bd97dbb04dbdf3bd56597c88039b9d98526032ab845c070c2e
'http://archive.ubuntu.com/ubuntu/pool/main/libm/libmaxminddb/libmaxminddb_1.9.1-1build1.debian.tar.xz' libmaxminddb_1.9.1-1build1.debian.tar.xz 12604 SHA512:906cd6a42c21ed640527d8234de1264285c0e5c934b059b43d170059fba08c6846a39f0c53af7dd71105f96b503d0934626a9025e0aaf921263a4a9e6cb5c052
```

### `dpkg` source package: `libmd=1.1.0-2build1.1`

Binary Packages:

- `libmd0:amd64=1.1.0-2build1.1`

Licenses: (parsed from: `/usr/share/doc/libmd0/copyright`)

- `BSD-2-clause`
- `BSD-2-clause-NetBSD`
- `BSD-3-clause`
- `BSD-3-clause-Aaron-D-Gifford`
- `Beerware`
- `ISC`
- `public-domain-md4`
- `public-domain-md5`
- `public-domain-sha1`

Source:

```console
$ apt-get source -qq --print-uris libmd=1.1.0-2build1.1
'http://archive.ubuntu.com/ubuntu/pool/main/libm/libmd/libmd_1.1.0.orig.tar.xz' libmd_1.1.0.orig.tar.xz 271228 SHA512:5d0da3337038e474fae7377bbc646d17214e72dc848a7aadc157f49333ce7b5ac1456e45d13674bd410ea08477c6115fc4282fed6c8e6a0bf63537a418c0df96
'http://archive.ubuntu.com/ubuntu/pool/main/libm/libmd/libmd_1.1.0.orig.tar.xz.asc' libmd_1.1.0.orig.tar.xz.asc 833 SHA512:b0ff3baa7eedc205ee6f8b844859145fa6922c39e8f62f1e997851a65b2881649b438a37baa5800d140541da6f4dacc9f92a370f945d7461937b8cdedeca1cef
'http://archive.ubuntu.com/ubuntu/pool/main/libm/libmd/libmd_1.1.0-2build1.1.debian.tar.xz' libmd_1.1.0-2build1.1.debian.tar.xz 8448 SHA512:b013b32fbc71ca9195e4ce9b25f5440cf746e539d72090a0f50e226783ee4885050f8e245fe75fe76775c84d6dcaf6ce684cbd9dd89d09265fae3c9f27a885af
'http://archive.ubuntu.com/ubuntu/pool/main/libm/libmd/libmd_1.1.0-2build1.1.dsc' libmd_1.1.0-2build1.1.dsc 2391 SHA512:f8b23db30a025da74030294c8580158376e908df287cf62cd8d7901e600c015514080a48a069d141c86ab7d157a9dce220d1186a9d6d693fe6916ffa5747b289
```

### `dpkg` source package: `libpng1.6=1.6.43-5ubuntu0.7`

Binary Packages:

- `libpng16-16t64:amd64=1.6.43-5ubuntu0.7`

Licenses: (parsed from: `/usr/share/doc/libpng16-16t64/copyright`)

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
$ apt-get source -qq --print-uris libpng1.6=1.6.43-5ubuntu0.7
'http://archive.ubuntu.com/ubuntu/pool/main/libp/libpng1.6/libpng1.6_1.6.43.orig.tar.gz' libpng1.6_1.6.43.orig.tar.gz 1554715 SHA512:3bb2a7b73113be42b09c2116e6c6f5a7ddb4e2ab06e0b13e10b7314acdccc4bb624ff602e16140c0484f6cde80efa190296226be3da195c6926819f07c723c12
'http://archive.ubuntu.com/ubuntu/pool/main/libp/libpng1.6/libpng1.6_1.6.43-5ubuntu0.7.debian.tar.xz' libpng1.6_1.6.43-5ubuntu0.7.debian.tar.xz 51640 SHA512:fde7ec36a65067756f9ee26adb3fe99c2950b9585c31fc524683a16156c756fd29bf4a1ffe4f0eeb9b6a509fc0ea631b4ece28a72858dc7d0d4ecba6f3f9cf0b
'http://archive.ubuntu.com/ubuntu/pool/main/libp/libpng1.6/libpng1.6_1.6.43-5ubuntu0.7.dsc' libpng1.6_1.6.43-5ubuntu0.7.dsc 2421 SHA512:993239573c3034e79681131bb68c4f01d52477e3d0fceacdf532da882113c9a6edd1a58df5742ab1d9cdaf70452fb5ef22fc3eb9a6e367e35f4eec3ea6ca4dc2
```

### `dpkg` source package: `libpsl=0.21.2-1.1build1`

Binary Packages:

- `libpsl5t64:amd64=0.21.2-1.1build1`

Licenses: (parsed from: `/usr/share/doc/libpsl5t64/copyright`)

- `Chromium`
- `MIT`
- `gnulib`

Source:

```console
$ apt-get source -qq --print-uris libpsl=0.21.2-1.1build1
'http://archive.ubuntu.com/ubuntu/pool/main/libp/libpsl/libpsl_0.21.2-1.1build1.dsc' libpsl_0.21.2-1.1build1.dsc 2425 SHA512:f6036e1386802ab44ad0d65b81f4e81dd2ac084da738752f058d58f8d96074b2ab7b00e8275cdd73bedb18d5ae6ba1fc4b19fb95d4b61e58df5695225629ef7c
'http://archive.ubuntu.com/ubuntu/pool/main/libp/libpsl/libpsl_0.21.2.orig.tar.xz' libpsl_0.21.2.orig.tar.xz 1870352 SHA512:5308feee863b84705246ce303c093e0c9fecd948ab382fd7480e9ea1ca5f72de42fc2c8f70472a97603580a3fd1eb2b552b093d79756e9fe93effba9f25b6aa4
'http://archive.ubuntu.com/ubuntu/pool/main/libp/libpsl/libpsl_0.21.2-1.1build1.debian.tar.xz' libpsl_0.21.2-1.1build1.debian.tar.xz 12244 SHA512:316b41dc3611a45c0b7ab0ec7fc617d2c710f8e11d943daefa524fc92155b63e777504a11dbe1b8427e1ad6d15f98095c90cd115df71fb8f90449a461dc9cd3d
```

### `dpkg` source package: `libsass-python=0.22.0-1`

Binary Packages:

- `python3-libsass=0.22.0-1`

Licenses: (parsed from: `/usr/share/doc/python3-libsass/copyright`)

- `Expat`

Source:

```console
$ apt-get source -qq --print-uris libsass-python=0.22.0-1
'http://archive.ubuntu.com/ubuntu/pool/universe/libs/libsass-python/libsass-python_0.22.0-1.dsc' libsass-python_0.22.0-1.dsc 2193 SHA512:6f522c40bb2f0bdcee9f513b7f72db6f1e194b1ba935ac1b02a6fcbbb9debcd7782c6e8e0518b71cceda72fbf4277942cd39a8800958403e0df5b4706cd9ea1d
'http://archive.ubuntu.com/ubuntu/pool/universe/libs/libsass-python/libsass-python_0.22.0.orig.tar.gz' libsass-python_0.22.0.orig.tar.gz 55135 SHA512:13914b60fe19fc70d197a948a2bc83f7646e4acaa45caed6df68bf2eb10e0a7ef811cdbbcc7a4338f9c1433cba8e316146c20072dc4ff34f51e094ead1bfdcd7
'http://archive.ubuntu.com/ubuntu/pool/universe/libs/libsass-python/libsass-python_0.22.0-1.debian.tar.xz' libsass-python_0.22.0-1.debian.tar.xz 5132 SHA512:72aa9c6865e7d1733c367788633b5d3a7ffa2b7879538fd7ead9658f524de4c5d001f244738b7a16faef51a6f90a62486d563aca4557aaef4138d839ee1cf13d
```

### `dpkg` source package: `libsass=3.6.5+20231221-3`

Binary Packages:

- `libsass1:amd64=3.6.5+20231221-3`

Licenses: (parsed from: `/usr/share/doc/libsass1/copyright`)

- `BSL-1.0`
- `Expat`
- `FSFUL~Boost`
- `GPL-2`
- `GPL-2+ with Autoconf exception`
- `GPL-3`
- `GPL-3+`
- `public-domain`

Source:

```console
$ apt-get source -qq --print-uris libsass=3.6.5+20231221-3
'http://archive.ubuntu.com/ubuntu/pool/universe/libs/libsass/libsass_3.6.5%2b20231221-3.dsc' libsass_3.6.5+20231221-3.dsc 2179 SHA512:bbe741bcc346783c67d32c78b3874db6adaff8f5f8bdb4044029cda468215ab8421a159810e92b6bcb564886e6a48778991243f5635bf9a3cc1e31276e995e63
'http://archive.ubuntu.com/ubuntu/pool/universe/libs/libsass/libsass_3.6.5%2b20231221.orig.tar.xz' libsass_3.6.5+20231221.orig.tar.xz 266140 SHA512:c18184d1b0cda9da2480ce13c37b69c8797a649afac755cc7936e3ebaabb486cfd05a63f5feeb5fc165615d5653f129bbc0f41183ee473b0afd16b0730be1541
'http://archive.ubuntu.com/ubuntu/pool/universe/libs/libsass/libsass_3.6.5%2b20231221-3.debian.tar.xz' libsass_3.6.5+20231221-3.debian.tar.xz 28152 SHA512:3cf4934b301a921c77dbbd1a773f12098382d6ff006ef21e7a402a3ef8299a5109fc0274274f2e730f5d1ea9e0628141820d2541312fcb31e60fe44a37c3f078
```

### `dpkg` source package: `libseccomp=2.5.5-1ubuntu3.1`

Binary Packages:

- `libseccomp2:amd64=2.5.5-1ubuntu3.1`

Licenses: (parsed from: `/usr/share/doc/libseccomp2/copyright`)

- `LGPL-2.1`

Source:

```console
$ apt-get source -qq --print-uris libseccomp=2.5.5-1ubuntu3.1
'http://archive.ubuntu.com/ubuntu/pool/main/libs/libseccomp/libseccomp_2.5.5.orig.tar.gz' libseccomp_2.5.5.orig.tar.gz 642445 SHA512:f630e7a7e53a21b7ccb4d3e7b37616b89aeceba916677c8e3032830411d77a14c2d74dcf594cd193b1acc11f52595072e28316dc44300e54083d5d7b314a38da
'http://archive.ubuntu.com/ubuntu/pool/main/libs/libseccomp/libseccomp_2.5.5.orig.tar.gz.asc' libseccomp_2.5.5.orig.tar.gz.asc 833 SHA512:a32a7146598f9183179ad15603181d1066e806d01f7c5f215d5405ad8618c06a265d05fff3b4a6cc49c50a577d93d6b920e85f6a581786b3db7389f52a4638e2
'http://archive.ubuntu.com/ubuntu/pool/main/libs/libseccomp/libseccomp_2.5.5-1ubuntu3.1.debian.tar.xz' libseccomp_2.5.5-1ubuntu3.1.debian.tar.xz 24484 SHA512:89e68d82dd1985352e7ff0057fb1682c6b5beb0857c7329034d696bdc81e880f395309f065c23ff1f92ac7ad1a3c5ca46fe264309ce2be7dcbd0367d9e39cbde
'http://archive.ubuntu.com/ubuntu/pool/main/libs/libseccomp/libseccomp_2.5.5-1ubuntu3.1.dsc' libseccomp_2.5.5-1ubuntu3.1.dsc 2838 SHA512:bb64748ac6031e104c70a59a06e1b00ab4c516e3342b2bef50a7cd0dcf4fe3bfc316288da871994cfe39b42da968831efb20a8c51c3df74ab82983d9ecffdfc4
```

### `dpkg` source package: `libselinux=3.5-2ubuntu2.1`

Binary Packages:

- `libselinux1:amd64=3.5-2ubuntu2.1`

Licenses: (parsed from: `/usr/share/doc/libselinux1/copyright`)

- `GPL-2`
- `public-domain`

Source:

```console
$ apt-get source -qq --print-uris libselinux=3.5-2ubuntu2.1
'http://archive.ubuntu.com/ubuntu/pool/main/libs/libselinux/libselinux_3.5.orig.tar.gz' libselinux_3.5.orig.tar.gz 211453 SHA512:4e13261a5821018a5f3cdce676f180bb62e5bc225981ca8a498ece0d1c88d9ba8eaa0ce4099dd0849309a8a7c5a9a0953df841a9922f2c284e5a109e5d937ba7
'http://archive.ubuntu.com/ubuntu/pool/main/libs/libselinux/libselinux_3.5.orig.tar.gz.asc' libselinux_3.5.orig.tar.gz.asc 981 SHA512:ba486d29c92801a02f75213ef5bcc4a0c4a87afe9dfa797aa9bb495ded40f21e37b22d6ea114c0e480d669b090d1116e8b9cac9fa9ea29678d3647bc58d8bb29
'http://archive.ubuntu.com/ubuntu/pool/main/libs/libselinux/libselinux_3.5-2ubuntu2.1.debian.tar.xz' libselinux_3.5-2ubuntu2.1.debian.tar.xz 38112 SHA512:0e09406649d1a80e9c96b7791a2e4fbf6b5818b21d3ffa40dd2191c92be737cd506cd21ea375f25f2582e3a9bfc75d157816e33473b2ad676dcb3d346743e9a4
'http://archive.ubuntu.com/ubuntu/pool/main/libs/libselinux/libselinux_3.5-2ubuntu2.1.dsc' libselinux_3.5-2ubuntu2.1.dsc 3098 SHA512:bcf60f1ab7020ca57ad20b8b4dbd3d6c0b0f97a768c1c0c047c562a2b50ed8c73ffa13c002729ef7aba353768c03e72749d29fc9882982a531fda950b3a17de8
```

### `dpkg` source package: `libsemanage=3.5-1build5`

Binary Packages:

- `libsemanage-common=3.5-1build5`
- `libsemanage2:amd64=3.5-1build5`

Licenses: (parsed from: `/usr/share/doc/libsemanage-common/copyright`, `/usr/share/doc/libsemanage2/copyright`)

- `GPL-2`
- `LGPL-2.1`
- `LGPL-2.1+`

Source:

```console
$ apt-get source -qq --print-uris libsemanage=3.5-1build5
'http://archive.ubuntu.com/ubuntu/pool/main/libs/libsemanage/libsemanage_3.5-1build5.dsc' libsemanage_3.5-1build5.dsc 3105 SHA512:310dd2c109462b4f44ddaef331f6a72758efd42d31591daba762fc629e2915c6dc6a16fccbb933089a406aea65b886e3408e10b49e2471abbad37a30c260ed0d
'http://archive.ubuntu.com/ubuntu/pool/main/libs/libsemanage/libsemanage_3.5.orig.tar.gz' libsemanage_3.5.orig.tar.gz 185060 SHA512:959fbd0d6bc6849da6caa13dc41c3f8818cbbd29f04b5d2ac7246c4b395b4f370f113a04cc9cfcb52be2afebfa636013ac4ad4011384c58c7ce066a45cae2751
'http://archive.ubuntu.com/ubuntu/pool/main/libs/libsemanage/libsemanage_3.5.orig.tar.gz.asc' libsemanage_3.5.orig.tar.gz.asc 981 SHA512:c0a5ddb69c32ddefa26b3d1ec676bcc373e959dd8b4a7fcf6e1f74a3ca8e9af22af851ca66d3c43a704215ff79d27244e33d23038ef2f52ccc321aeb5f0c2790
'http://archive.ubuntu.com/ubuntu/pool/main/libs/libsemanage/libsemanage_3.5-1build5.debian.tar.xz' libsemanage_3.5-1build5.debian.tar.xz 30188 SHA512:13561dae7133d128bc5db3528e38be2e9469e35a4796e92f192af3c95c29abb3934542244777d0f0754cc1f652ea816334b7fc5fe94d637fb35bf76a399059cd
```

### `dpkg` source package: `libsepol=3.5-2build1`

Binary Packages:

- `libsepol2:amd64=3.5-2build1`

Licenses: (parsed from: `/usr/share/doc/libsepol2/copyright`)

- `GPL-2`
- `GPL-2+`
- `LGPL-2.1`
- `LGPL-2.1+`
- `Zlib`

Source:

```console
$ apt-get source -qq --print-uris libsepol=3.5-2build1
'http://archive.ubuntu.com/ubuntu/pool/main/libs/libsepol/libsepol_3.5-2build1.dsc' libsepol_3.5-2build1.dsc 2458 SHA512:d28b899278cfcb721f13e512142e2540c2ec064458d6d5bee607b3b313b260a2a19e5d5131fc7dcde6edfbf24d73eaede6597444770d6be31011d861a1d72676
'http://archive.ubuntu.com/ubuntu/pool/main/libs/libsepol/libsepol_3.5.orig.tar.gz' libsepol_3.5.orig.tar.gz 497522 SHA512:66f45a9f4951589855961955db686b006b4c0cddead6ac49ad238a0e4a34775905bd10fb8cf0c0ff2ab64f9b7d8366b97fcd5b19c382dec39971a2835cc765c8
'http://archive.ubuntu.com/ubuntu/pool/main/libs/libsepol/libsepol_3.5.orig.tar.gz.asc' libsepol_3.5.orig.tar.gz.asc 981 SHA512:5aa46c3a7a5d7fa0d4376766b9444cdea1b14f3ec61725950a24fcb5ba2caae271a415c613807d06e4d9b04b40cda1525c12c442eed8a7e60fb5e5beacdaba3b
'http://archive.ubuntu.com/ubuntu/pool/main/libs/libsepol/libsepol_3.5-2build1.debian.tar.xz' libsepol_3.5-2build1.debian.tar.xz 27716 SHA512:9b2b126368c5e4f80d80940f7611103745b1da92bec6319f43f64cc3f6a5e13bab25758bad645e973773a4aab74fa3600694061a8368ca2176252320c0d9ebf6
```

### `dpkg` source package: `libssh=0.10.6-2ubuntu0.6`

Binary Packages:

- `libssh-4:amd64=0.10.6-2ubuntu0.6`

Licenses: (parsed from: `/usr/share/doc/libssh-4/copyright`)

- `BSD-2-clause`
- `BSD-3-clause`
- `LGPL-2.1`
- `LGPL-2.1+~OpenSSL`
- `public-domain`

Source:

```console
$ apt-get source -qq --print-uris libssh=0.10.6-2ubuntu0.6
'http://archive.ubuntu.com/ubuntu/pool/main/libs/libssh/libssh_0.10.6.orig.tar.xz' libssh_0.10.6.orig.tar.xz 561036 SHA512:40c62d63c44e882999b71552c237d73fc7364313bd00b15a211a34aeff1b73693da441d2c8d4e40108d00fb7480ec7c5b6d472f9c0784b2359a179632ab0d6c1
'http://archive.ubuntu.com/ubuntu/pool/main/libs/libssh/libssh_0.10.6.orig.tar.xz.asc' libssh_0.10.6.orig.tar.xz.asc 833 SHA512:214d7920bebc80a8e6838c64ed06e070709a96fabfb4fff657b55f9588bc0e1612887fe887d23de73ad3540f3bb85288e62eb6a11ccd4bc80afbd44d34ba70d4
'http://archive.ubuntu.com/ubuntu/pool/main/libs/libssh/libssh_0.10.6-2ubuntu0.6.debian.tar.xz' libssh_0.10.6-2ubuntu0.6.debian.tar.xz 64572 SHA512:ae8a6689ee3e2fe06fa4ccd60621fcd910860595d28ef3190a306a041ab4df431f4e0bacfb4123b83f93f6ce2a33b266f31be7c8db6e9afe9f88c06d535364da
'http://archive.ubuntu.com/ubuntu/pool/main/libs/libssh/libssh_0.10.6-2ubuntu0.6.dsc' libssh_0.10.6-2ubuntu0.6.dsc 2894 SHA512:d662ec159168190788b6b2af5f6e892ffa09c571d2b5061eae26055d543c4a46d4bc8be5cfa0a5cf596bf6729f78cf43b9962178097c0f6f559f16673559260e
```

### `dpkg` source package: `libtasn1-6=4.19.0-3ubuntu0.24.04.2`

Binary Packages:

- `libtasn1-6:amd64=4.19.0-3ubuntu0.24.04.2`

Licenses: (parsed from: `/usr/share/doc/libtasn1-6/copyright`)

- `GFDL-1.3`
- `GPL-3`
- `LGPL`
- `LGPL-2.1`

Source:

```console
$ apt-get source -qq --print-uris libtasn1-6=4.19.0-3ubuntu0.24.04.2
'http://archive.ubuntu.com/ubuntu/pool/main/libt/libtasn1-6/libtasn1-6_4.19.0.orig.tar.gz' libtasn1-6_4.19.0.orig.tar.gz 1786576 SHA512:287f5eddfb5e21762d9f14d11997e56b953b980b2b03a97ed4cd6d37909bda1ed7d2cdff9da5d270a21d863ab7e54be6b85c05f1075ac5d8f0198997cf335ef4
'http://archive.ubuntu.com/ubuntu/pool/main/libt/libtasn1-6/libtasn1-6_4.19.0.orig.tar.gz.asc' libtasn1-6_4.19.0.orig.tar.gz.asc 228 SHA512:e0417625f8df22c6421914bf2d4f19d7f27260c24c04f50e59669681f326debe06ddef9dc5a2e20fda50feb30bbbf3f41597e64961257304ec2c407aa76d107e
'http://archive.ubuntu.com/ubuntu/pool/main/libt/libtasn1-6/libtasn1-6_4.19.0-3ubuntu0.24.04.2.debian.tar.xz' libtasn1-6_4.19.0-3ubuntu0.24.04.2.debian.tar.xz 25112 SHA512:b64b55ad6138f12b1191039c1db36cba1b6add98bab5c399b338517284b4091ede2ce7a2e71f46f97c50584fb670bc2dd295caab108973aed0552353c1cb3158
'http://archive.ubuntu.com/ubuntu/pool/main/libt/libtasn1-6/libtasn1-6_4.19.0-3ubuntu0.24.04.2.dsc' libtasn1-6_4.19.0-3ubuntu0.24.04.2.dsc 2801 SHA512:1f6d7b3a05b8f9b804d00fe726dbcd0ae0ed60d38483cecb45c8ddc6607a7cf11e1f7ea8e1001afc56b5c74be98893f063aa2dfd203df3f4c25fe211ca229692
```

### `dpkg` source package: `libunistring=1.1-2build1.1`

Binary Packages:

- `libunistring5:amd64=1.1-2build1.1`

Licenses: (parsed from: `/usr/share/doc/libunistring5/copyright`)

- `FreeSoftware`
- `GFDL-1.2`
- `GFDL-NIV-1.2+`
- `GPL-2`
- `GPL-2+`
- `GPL-2+ with distribution exception`
- `GPL-2+ with distribution exception, Expat`
- `GPL-3`
- `GPL-3+`
- `LGPL-3`
- `LGPL-3+`
- `X11`

Source:

```console
$ apt-get source -qq --print-uris libunistring=1.1-2build1.1
'http://archive.ubuntu.com/ubuntu/pool/main/libu/libunistring/libunistring_1.1.orig.tar.xz' libunistring_1.1.orig.tar.xz 2397676 SHA512:01a4267bbd301ea5c389b17ee918ae5b7d645da8b2c6c6f0f004ff2dead9f8e50cda2c6047358890a5fceadc8820ffc5154879193b9bb8970f3fb1fea1f411d6
'http://archive.ubuntu.com/ubuntu/pool/main/libu/libunistring/libunistring_1.1.orig.tar.xz.asc' libunistring_1.1.orig.tar.xz.asc 833 SHA512:f94912a52df8d7863de271315c8b5a7e1e0ab7aabb66273fcdb81c48aa0b23360b80fdb1df9f768aede47dd5a92a280868db41147139dfabecbc82511715db4d
'http://archive.ubuntu.com/ubuntu/pool/main/libu/libunistring/libunistring_1.1-2build1.1.debian.tar.xz' libunistring_1.1-2build1.1.debian.tar.xz 14188 SHA512:c8c03af60f056eeb8d5b16ca5e6df6029506266f383d1f5ca61be8ae6a64ad50a918b5c818db1f1d88fc9086169290df1e25749c9aacb0054ea308c1f92ecdb8
'http://archive.ubuntu.com/ubuntu/pool/main/libu/libunistring/libunistring_1.1-2build1.1.dsc' libunistring_1.1-2build1.1.dsc 2292 SHA512:94e0463201534ac0db023f29ffde1c63b479ead150a59a0bd27b9e0fc425976e3eb057657bf4f9e0c572816dc5219d8df9cb5ec872bc433d4166a888f8ab69c8
```

### `dpkg` source package: `libusb-1.0=2:1.0.27-1`

Binary Packages:

- `libusb-1.0-0:amd64=2:1.0.27-1`

Licenses: (parsed from: `/usr/share/doc/libusb-1.0-0/copyright`)

- `GPL-2`
- `LGPL-2.1`

Source:

```console
$ apt-get source -qq --print-uris libusb-1.0=2:1.0.27-1
'http://archive.ubuntu.com/ubuntu/pool/main/libu/libusb-1.0/libusb-1.0_1.0.27-1.dsc' libusb-1.0_1.0.27-1.dsc 2528 SHA512:2a8a2233507e2460f12b0a638ba1ae57296a21918144138c5570b46198f436a6bc2e52cf257acac3b6be96d7b1d65ea961a1c8150425c33e620938a53cf503f3
'http://archive.ubuntu.com/ubuntu/pool/main/libu/libusb-1.0/libusb-1.0_1.0.27.orig.tar.bz2' libusb-1.0_1.0.27.orig.tar.bz2 643680 SHA512:42abbbcf2564f86cc2f05826aeefa6beb03c9f89dc9fe05bdfa351caa3dbd07713ce193daadecf29557604dd3cbc770c8031a78e1ad0a8df3627c3f551d28ff0
'http://archive.ubuntu.com/ubuntu/pool/main/libu/libusb-1.0/libusb-1.0_1.0.27.orig.tar.bz2.asc' libusb-1.0_1.0.27.orig.tar.bz2.asc 833 SHA512:b7ba04e284a8c8296ab1ae69eec7a65f00771519d1d661b196caba65ef08666997fd34061217f415b6cdcc9dbd34935762c3c2fa8abc4328a60202d94000f682
'http://archive.ubuntu.com/ubuntu/pool/main/libu/libusb-1.0/libusb-1.0_1.0.27-1.debian.tar.xz' libusb-1.0_1.0.27-1.debian.tar.xz 17044 SHA512:39587740c6129f2425a83f5b91ae44095527bd0fd59834d5430c2f1262be1640144527c857d0144b9e26da8551070168f94e4355adfa23c9d96d7a6e721e10bc
```

### `dpkg` source package: `libuv1=1.48.0-1.1build1`

Binary Packages:

- `libuv1t64:amd64=1.48.0-1.1build1`

Licenses: (parsed from: `/usr/share/doc/libuv1t64/copyright`)

- `Apache-2.0`
- `BSD-2-clause`
- `CC-BY-4.0`
- `Expat`
- `GPL3+ with autoconf exception`
- `ISC`

Source:

```console
$ apt-get source -qq --print-uris libuv1=1.48.0-1.1build1
'http://archive.ubuntu.com/ubuntu/pool/main/libu/libuv1/libuv1_1.48.0-1.1build1.dsc' libuv1_1.48.0-1.1build1.dsc 2162 SHA512:26ed4600bb859e19932d85d2f741ec0fb1abb9b39abed0124921d58e4ed72c0642dea5215603f1eebf7f3aa52ce38bd646f089d16c2b6a5972fe9a2b270e1962
'http://archive.ubuntu.com/ubuntu/pool/main/libu/libuv1/libuv1_1.48.0.orig.tar.gz' libuv1_1.48.0.orig.tar.gz 1322696 SHA512:f6839357cfe85af38ec5bc5d75dcbfb36148d92aef0ad5fc581693294c00feada96e0de081f71d0747c7ae163818ac2d4c3d53d2503ef159b42ae524360802f9
'http://archive.ubuntu.com/ubuntu/pool/main/libu/libuv1/libuv1_1.48.0-1.1build1.debian.tar.xz' libuv1_1.48.0-1.1build1.debian.tar.xz 21672 SHA512:c2782b4deabbd647b58ff7e49266b8d23c0340ad6748fd6288743e9f4876ec9d4e38c636326ce0749491f5720c57c29e8e39a574c50113c39ac0a697380cc680
```

### `dpkg` source package: `libwebp=1.3.2-0.4build3`

Binary Packages:

- `libsharpyuv0:amd64=1.3.2-0.4build3`
- `libwebp7:amd64=1.3.2-0.4build3`
- `libwebpdemux2:amd64=1.3.2-0.4build3`
- `libwebpmux3:amd64=1.3.2-0.4build3`

Licenses: (parsed from: `/usr/share/doc/libsharpyuv0/copyright`, `/usr/share/doc/libwebp7/copyright`, `/usr/share/doc/libwebpdemux2/copyright`, `/usr/share/doc/libwebpmux3/copyright`)

- `Apache-2.0`
- `BSD-3-Clause`

Source:

```console
$ apt-get source -qq --print-uris libwebp=1.3.2-0.4build3
'http://archive.ubuntu.com/ubuntu/pool/main/libw/libwebp/libwebp_1.3.2-0.4build3.dsc' libwebp_1.3.2-0.4build3.dsc 2468 SHA512:6ff5c7d8eb701dbf23e729287e65b20c0d1140f2a7b0054d30e1fd51545796f1b4dda83e8e6ca62e44ee96f8ebb42d4a7521931526ecd5ff49d7cfa43e868843
'http://archive.ubuntu.com/ubuntu/pool/main/libw/libwebp/libwebp_1.3.2.orig.tar.gz' libwebp_1.3.2.orig.tar.gz 4162949 SHA512:2b624d2ecfbff6b4db2719e38f146722638ae262acd96327073a04451dd05fb27ef70c5681187821d251df728a6be7e89209c861c561a13bfb786495a830bc20
'http://archive.ubuntu.com/ubuntu/pool/main/libw/libwebp/libwebp_1.3.2-0.4build3.debian.tar.xz' libwebp_1.3.2-0.4build3.debian.tar.xz 15816 SHA512:67796f091daf95214880955c3c6a430b6622d525e2db65d52cc4072364a253fb0263e5faa0307cd50e59c62ed3dbfbc3ea234134d3ffac3967fb45da9c9546fd
```

### `dpkg` source package: `libx11=2:1.8.7-1ubuntu0.1`

Binary Packages:

- `libx11-6:amd64=2:1.8.7-1ubuntu0.1`
- `libx11-data=2:1.8.7-1ubuntu0.1`

**WARNING:** unable to detect licenses! (package likely not compliant with DEP-5)  
If source is available (seen below), check the contents of `debian/copyright` within it.


Source:

```console
$ apt-get source -qq --print-uris libx11=2:1.8.7-1ubuntu0.1
'http://archive.ubuntu.com/ubuntu/pool/main/libx/libx11/libx11_1.8.7.orig.tar.gz' libx11_1.8.7.orig.tar.gz 3185363 SHA512:67575740356aecc6a7a4898e92ff1007aa6a44ff506d80fe577c1bdc3d64a900edf545cf3e082e9f17c25f4afe28e724145d5e82ae428bdc44348d368d9451a6
'http://archive.ubuntu.com/ubuntu/pool/main/libx/libx11/libx11_1.8.7.orig.tar.gz.asc' libx11_1.8.7.orig.tar.gz.asc 833 SHA512:92c410ca14412092680bd511f9536fcf1eb1f32632c33fb833246f8c90bb6dcb8045b9e12cbffa0b6093bf91fe8897ba76d2abb4303a343b4b7deb3b586098b4
'http://archive.ubuntu.com/ubuntu/pool/main/libx/libx11/libx11_1.8.7-1ubuntu0.1.diff.gz' libx11_1.8.7-1ubuntu0.1.diff.gz 78671 SHA512:79912802828cfc48ffa5535c775948f59e71ba234e78749304439c6a3abd3b5be67d16971222c8a658237f6dbbd5bffeefd73045698e8c77a3fe4860a324057f
'http://archive.ubuntu.com/ubuntu/pool/main/libx/libx11/libx11_1.8.7-1ubuntu0.1.dsc' libx11_1.8.7-1ubuntu0.1.dsc 2287 SHA512:1e2f64a88718bd25deb362edf14b284b3004f731bde9bd69e2d4571175cf604b0b58be1d03ec3d967654cee596eecfad668bfd2cedb03ccd8df1807dc914ec51
```

### `dpkg` source package: `libxau=1:1.0.9-1build6`

Binary Packages:

- `libxau6:amd64=1:1.0.9-1build6`

**WARNING:** unable to detect licenses! (package likely not compliant with DEP-5)  
If source is available (seen below), check the contents of `debian/copyright` within it.


Source:

```console
$ apt-get source -qq --print-uris libxau=1:1.0.9-1build6
'http://archive.ubuntu.com/ubuntu/pool/main/libx/libxau/libxau_1.0.9-1build6.dsc' libxau_1.0.9-1build6.dsc 2315 SHA512:7cb47244c991544aed1268a831fbbd157713cbefb6252c8fe863522b6f1e3f1bd4dab892fbecdb253246c2fe34cd48a838b1139bdbc59e2cbd54cf1581af57df
'http://archive.ubuntu.com/ubuntu/pool/main/libx/libxau/libxau_1.0.9.orig.tar.gz' libxau_1.0.9.orig.tar.gz 394068 SHA512:3b22f34a4e35d17421189df8ce3f858b0914aef0cea0b12689dd8576f14eb811e39d6e32384251573daa7e3daba400deea98e7c0e29b4105138cf82195d7f875
'http://archive.ubuntu.com/ubuntu/pool/main/libx/libxau/libxau_1.0.9.orig.tar.gz.asc' libxau_1.0.9.orig.tar.gz.asc 801 SHA512:e59b2944591499d0c0291a8d80ad8ee2cb13ee00c32b0d26c6af12a2bb96c947d4d15924ef15b377b8d7640b75b50f9b8127ba53c582090b3f73b7bcf9e00b01
'http://archive.ubuntu.com/ubuntu/pool/main/libx/libxau/libxau_1.0.9-1build6.diff.gz' libxau_1.0.9-1build6.diff.gz 10712 SHA512:49c075d30bcadd86ea03acc160824d06f32c65c5cd71e6f08ba2aece7ef719980f595f54f106d0c4d8e3d35d00e922289516907e7ba56741065253879faeba03
```

### `dpkg` source package: `libxcb=1.15-1ubuntu2`

Binary Packages:

- `libxcb-render0:amd64=1.15-1ubuntu2`
- `libxcb-shm0:amd64=1.15-1ubuntu2`
- `libxcb1:amd64=1.15-1ubuntu2`

**WARNING:** unable to detect licenses! (package likely not compliant with DEP-5)  
If source is available (seen below), check the contents of `debian/copyright` within it.


Source:

```console
$ apt-get source -qq --print-uris libxcb=1.15-1ubuntu2
'http://archive.ubuntu.com/ubuntu/pool/main/libx/libxcb/libxcb_1.15-1ubuntu2.dsc' libxcb_1.15-1ubuntu2.dsc 5372 SHA512:6dc4a78314ca9afd78fbbdd5fd5d966819d72815815052e192b95c0a390cf15b5ac5551832072cbc2a9522e6022063c633883ccf0a537aeca894fc596da8b5fb
'http://archive.ubuntu.com/ubuntu/pool/main/libx/libxcb/libxcb_1.15.orig.tar.gz' libxcb_1.15.orig.tar.gz 650774 SHA512:4099899c37fdda62a9a0883863ee9e50b5072e8f396ba6f4594965d9f1743fb6ea991974a99974c6f39bac14ce9aad5669fa633ac1ad2390280d613cc66eb00e
'http://archive.ubuntu.com/ubuntu/pool/main/libx/libxcb/libxcb_1.15-1ubuntu2.diff.gz' libxcb_1.15-1ubuntu2.diff.gz 26975 SHA512:ad67cab4521b787432cd2b0387eb84131903c5d135e0f2bd7ddbc2cc9966da769692591c2c53372f558e74210d998e5d57f4674635461be577b29c177ee0825c
```

### `dpkg` source package: `libxcrypt=1:4.4.36-4build1`

Binary Packages:

- `libcrypt1:amd64=1:4.4.36-4build1`

**WARNING:** unable to detect licenses! (package likely not compliant with DEP-5)  
If source is available (seen below), check the contents of `debian/copyright` within it.


Source:

```console
$ apt-get source -qq --print-uris libxcrypt=1:4.4.36-4build1
'http://archive.ubuntu.com/ubuntu/pool/main/libx/libxcrypt/libxcrypt_4.4.36-4build1.dsc' libxcrypt_4.4.36-4build1.dsc 2300 SHA512:5e9c4a5c26299ac291eb755a9a386ddaac65d6af2e6b9cc37c2803101e1d8b257a83eb36c12f2955873ee99a0a95f61ad2a204e5e5a2c88d33f043a426121c32
'http://archive.ubuntu.com/ubuntu/pool/main/libx/libxcrypt/libxcrypt_4.4.36.orig.tar.xz' libxcrypt_4.4.36.orig.tar.xz 392732 SHA512:82839d70fc068a4d4d5e14488ea7599e2430091ace53640d639628330eff52a058ac589b6b5a39bc6c83166e68cbf9b9e2024e0371df1f949336f633f2a1726e
'http://archive.ubuntu.com/ubuntu/pool/main/libx/libxcrypt/libxcrypt_4.4.36-4build1.debian.tar.xz' libxcrypt_4.4.36-4build1.debian.tar.xz 8356 SHA512:d181e5637d40e322cf03d80dff03acb9982c0a07a73229d660d8b2fcd02f31783347c0b0208d2ebb077bdf44e87330b04a8cd10a4bc272dbb0feca7f1adfe013
```

### `dpkg` source package: `libxdmcp=1:1.1.3-0ubuntu6`

Binary Packages:

- `libxdmcp6:amd64=1:1.1.3-0ubuntu6`

**WARNING:** unable to detect licenses! (package likely not compliant with DEP-5)  
If source is available (seen below), check the contents of `debian/copyright` within it.


Source:

```console
$ apt-get source -qq --print-uris libxdmcp=1:1.1.3-0ubuntu6
'http://archive.ubuntu.com/ubuntu/pool/main/libx/libxdmcp/libxdmcp_1.1.3-0ubuntu6.dsc' libxdmcp_1.1.3-0ubuntu6.dsc 2252 SHA512:daa70b073691db6046dfb0900d5dac63daa213b96b8e019e132dafc12d0cd0c9167c9216d823191ddfbabf16e6290073229f3b6ba310c86234a13e05c3cbc28a
'http://archive.ubuntu.com/ubuntu/pool/main/libx/libxdmcp/libxdmcp_1.1.3.orig.tar.gz' libxdmcp_1.1.3.orig.tar.gz 429668 SHA512:edd05654ad9ea893e9e08269e25ea050d10eaf9f997a08494e24127d1ba0c896cd5338b4595b155c8cbf576e1d910b76e6ad7820fee62d74644f1f276551e2f2
'http://archive.ubuntu.com/ubuntu/pool/main/libx/libxdmcp/libxdmcp_1.1.3-0ubuntu6.diff.gz' libxdmcp_1.1.3-0ubuntu6.diff.gz 18400 SHA512:5b6effc30e3f6dba946dd95c73d3242210d99612aec3dc8df4fe986a42758e7d9c6ddc7a713375edb0c78a1875e64872ca9329c8d5be83984c66e8457c355c23
```

### `dpkg` source package: `libxext=2:1.3.4-1build2`

Binary Packages:

- `libxext6:amd64=2:1.3.4-1build2`

**WARNING:** unable to detect licenses! (package likely not compliant with DEP-5)  
If source is available (seen below), check the contents of `debian/copyright` within it.


Source:

```console
$ apt-get source -qq --print-uris libxext=2:1.3.4-1build2
'http://archive.ubuntu.com/ubuntu/pool/main/libx/libxext/libxext_1.3.4-1build2.dsc' libxext_1.3.4-1build2.dsc 2250 SHA512:6b9b001f4dd81843f12ca625bb90a8ea78dda531f80d6fc9c90c071b6cc925d94c53b2d20abc42d21df77904ff5ba059025ce426cf25838918040da71b1a6ea4
'http://archive.ubuntu.com/ubuntu/pool/main/libx/libxext/libxext_1.3.4.orig.tar.gz' libxext_1.3.4.orig.tar.gz 494434 SHA512:4eebd639fd57cb9b84a1e17e368f82fbf3d9f021eef5ad3fe31dd128500db57862a82c1e0d214d447cb7641b2be3fd7e949ee1196f2a482793c6628fb1e5cd70
'http://archive.ubuntu.com/ubuntu/pool/main/libx/libxext/libxext_1.3.4-1build2.diff.gz' libxext_1.3.4-1build2.diff.gz 12720 SHA512:6ec71960a93504538ef944620b0af7bb2ffdf21270ddaf1715dec4faf79d0d1ec1372a148e9acb64a014b2a761eadf01f0b83955dda7ff2fdf942b5998bd1b34
```

### `dpkg` source package: `libxml2=2.9.14+dfsg-1.3ubuntu3.10`

Binary Packages:

- `libxml2:amd64=2.9.14+dfsg-1.3ubuntu3.10`

Licenses: (parsed from: `/usr/share/doc/libxml2/copyright`)

- `ISC`
- `MIT-1`

Source:

```console
$ apt-get source -qq --print-uris libxml2=2.9.14+dfsg-1.3ubuntu3.10
'http://archive.ubuntu.com/ubuntu/pool/main/libx/libxml2/libxml2_2.9.14%2bdfsg.orig.tar.xz' libxml2_2.9.14+dfsg.orig.tar.xz 2351200 SHA512:1eacc9ac2cd8d38b8466659b3b9d84b94eb765c8f869d6cca0da131060bbc35c2b31c6148d59690547871a20cea339eac8fbe953b4fe37cf0900862f3fd9621b
'http://archive.ubuntu.com/ubuntu/pool/main/libx/libxml2/libxml2_2.9.14%2bdfsg-1.3ubuntu3.10.debian.tar.xz' libxml2_2.9.14+dfsg-1.3ubuntu3.10.debian.tar.xz 61552 SHA512:e6944e8ccf2407eaeafbe18e07bfafe98e8f2f6d1750c5dccc552a3ef17dafafd6a82ffaeb2d7a19be3e1b9f6ac8f79e1e76c881d2c7c374a5aa924fdf43cdc8
'http://archive.ubuntu.com/ubuntu/pool/main/libx/libxml2/libxml2_2.9.14%2bdfsg-1.3ubuntu3.10.dsc' libxml2_2.9.14+dfsg-1.3ubuntu3.10.dsc 3083 SHA512:6a1ae28ff39fd84d7a2ee657169be4d1145574b471630d251b783a01ab22ed1a43ded3be1081c1e3832f40b6564635e2b1a95d30db1d7872fe74fe45ce7b556d
```

### `dpkg` source package: `libxrender=1:0.9.10-1.1ubuntu0.1`

Binary Packages:

- `libxrender1:amd64=1:0.9.10-1.1ubuntu0.1`

**WARNING:** unable to detect licenses! (package likely not compliant with DEP-5)  
If source is available (seen below), check the contents of `debian/copyright` within it.


Source:

```console
$ apt-get source -qq --print-uris libxrender=1:0.9.10-1.1ubuntu0.1
'http://archive.ubuntu.com/ubuntu/pool/main/libx/libxrender/libxrender_0.9.10.orig.tar.gz' libxrender_0.9.10.orig.tar.gz 373717 SHA512:7768e62b500f468460f88f27bc1130170b204b478573d9e4406867e557b5638b7c1e21d88d51f9e774ce2344780a384e3c3be51421275d2ee880f9a978a3a232
'http://archive.ubuntu.com/ubuntu/pool/main/libx/libxrender/libxrender_0.9.10-1.1ubuntu0.1.diff.gz' libxrender_0.9.10-1.1ubuntu0.1.diff.gz 16029 SHA512:43b20551365e5f603f51e91442d705f817e6959b4b56817f507140267e9e6bb0a06fa55e0fcc923a9e9c3ed3eec37c5f988017a34622988043dd146d88c4b40a
'http://archive.ubuntu.com/ubuntu/pool/main/libx/libxrender/libxrender_0.9.10-1.1ubuntu0.1.dsc' libxrender_0.9.10-1.1ubuntu0.1.dsc 2216 SHA512:f2c70bc37b8373eee567316858cf90cfc29d466496eeb94e942cfbaa4a5b9625a048fc1eefddbf159c5bae94cd7a9c5114fc15dca5e18a61fc3c4c46a65d0f27
```

### `dpkg` source package: `libxslt=1.1.39-0exp1ubuntu0.24.04.3`

Binary Packages:

- `libxslt1.1:amd64=1.1.39-0exp1ubuntu0.24.04.3`

**WARNING:** unable to detect licenses! (package likely not compliant with DEP-5)  
If source is available (seen below), check the contents of `debian/copyright` within it.


Source:

```console
$ apt-get source -qq --print-uris libxslt=1.1.39-0exp1ubuntu0.24.04.3
'http://archive.ubuntu.com/ubuntu/pool/main/libx/libxslt/libxslt_1.1.39.orig.tar.xz' libxslt_1.1.39.orig.tar.xz 1578216 SHA512:c0c99dc63f8b2acb6cc3ad7ad684ffa2a427ee8d1740495cbf8a7c9b9c8679f96351b4b676c73ccc191014db4cb4ab42b9a0070f6295565f39dbc665c5c16f89
'http://archive.ubuntu.com/ubuntu/pool/main/libx/libxslt/libxslt_1.1.39-0exp1ubuntu0.24.04.3.debian.tar.xz' libxslt_1.1.39-0exp1ubuntu0.24.04.3.debian.tar.xz 24380 SHA512:e9ea90695741f2a81ccf3ca36c1ffd3806ce158242a77e29f0282bf4b124d5dcc0f8b60bd870c56d168a71f61f43b667720c37741a23dd9a4280b0c22063c69f
'http://archive.ubuntu.com/ubuntu/pool/main/libx/libxslt/libxslt_1.1.39-0exp1ubuntu0.24.04.3.dsc' libxslt_1.1.39-0exp1ubuntu0.24.04.3.dsc 2352 SHA512:7709b2e2900154e58c792fa288a99ab1b90863e7e02400e510507b78aeb7b1e0e302995146e247c371fe8311cfe42d4861e8d6c176b045dc118d65902dbf61ff
```

### `dpkg` source package: `libyaml=0.2.5-1build1`

Binary Packages:

- `libyaml-0-2:amd64=0.2.5-1build1`

Licenses: (parsed from: `/usr/share/doc/libyaml-0-2/copyright`)

- `Expat`
- `permissive`

Source:

```console
$ apt-get source -qq --print-uris libyaml=0.2.5-1build1
'http://archive.ubuntu.com/ubuntu/pool/main/liby/libyaml/libyaml_0.2.5-1build1.dsc' libyaml_0.2.5-1build1.dsc 2203 SHA512:872e28e7564a127ef6da7a47c401d2cd7a339d789b2e8fa6c514baad5fa986e96698661649e77fbfcdc31e38c1bea058fb1e004d7b2340854802bc90bfcae3f6
'http://archive.ubuntu.com/ubuntu/pool/main/liby/libyaml/libyaml_0.2.5.orig.tar.gz' libyaml_0.2.5.orig.tar.gz 85055 SHA512:a0f01e3fc616b65b18a4aa17692ee8ea1a84dc6387d1cf02ac7ef7ab7f46b9744c2aac0a047ff69d6c2da1d2a2d7b355c877da0db57e34d95cd4f37213ab6e7e
'http://archive.ubuntu.com/ubuntu/pool/main/liby/libyaml/libyaml_0.2.5-1build1.debian.tar.xz' libyaml_0.2.5-1build1.debian.tar.xz 5496 SHA512:d1b42bf0a1076d970298ca762a51f57c1ed76a2eac44d5385928709ce5876617f2629dab7841f8e1b6837264098cfc4c9c2aa214466f781b66077fa1979c809a
```

### `dpkg` source package: `libzstd=1.5.5+dfsg2-2ubuntu0.1`

Binary Packages:

- `libzstd1:amd64=1.5.5+dfsg2-2ubuntu0.1`

Licenses: (parsed from: `/usr/share/doc/libzstd1/copyright`)

- `BSD-3-clause`
- `Expat`
- `GPL-2`
- `zlib`

Source:

```console
$ apt-get source -qq --print-uris libzstd=1.5.5+dfsg2-2ubuntu0.1
'http://archive.ubuntu.com/ubuntu/pool/main/libz/libzstd/libzstd_1.5.5%2bdfsg2.orig.tar.xz' libzstd_1.5.5+dfsg2.orig.tar.xz 1784164 SHA512:0b24cf71636b36ae17f617f0a4a2e1253ba6a7bfcd8b6f4717cc59310e92d23bde0945f885fa80622d84961b85fa6ba74e3436ab1badc687e8a13ac428a71b8d
'http://archive.ubuntu.com/ubuntu/pool/main/libz/libzstd/libzstd_1.5.5%2bdfsg2-2ubuntu0.1.debian.tar.xz' libzstd_1.5.5+dfsg2-2ubuntu0.1.debian.tar.xz 22568 SHA512:7867b3b7552a46e0e683830af60fc51182421e67c65aded179ab6175474c39818c51a59d334e6a6cd162e82aecf2356c667d35810d6073e04b3cd6d95c0fd022
'http://archive.ubuntu.com/ubuntu/pool/main/libz/libzstd/libzstd_1.5.5%2bdfsg2-2ubuntu0.1.dsc' libzstd_1.5.5+dfsg2-2ubuntu0.1.dsc 2490 SHA512:5b3c8b731c91baf8e875f1ebcb46f68c043f0ed2d76812a49b9a072f3affaf34353772a83e57a5c8e1e219c05118a6e046a4af3700f7ef6e98250669ed276889
```

### `dpkg` source package: `lxml-html-clean=0.1.1-1`

Binary Packages:

- `python3-lxml-html-clean=0.1.1-1`

Licenses: (parsed from: `/usr/share/doc/python3-lxml-html-clean/copyright`)

- `GPL-2`
- `GPL-2+`

Source:

```console
$ apt-get source -qq --print-uris lxml-html-clean=0.1.1-1
'http://archive.ubuntu.com/ubuntu/pool/universe/l/lxml-html-clean/lxml-html-clean_0.1.1-1.dsc' lxml-html-clean_0.1.1-1.dsc 1897 SHA512:8931e4f3c4e1d775a78062c55dc514e7437d37e65b630beee7c535bfd92dadb9c45f388a96e884b46e08e4a8d94559f83ab612ccc2964097f375b01e665eac88
'http://archive.ubuntu.com/ubuntu/pool/universe/l/lxml-html-clean/lxml-html-clean_0.1.1.orig.tar.gz' lxml-html-clean_0.1.1.orig.tar.gz 19074 SHA512:4fe9d190c8343509c6286f5d4c830d497573363dd77e0902db89fbfb8dd90d2662930eedc65d2e314f6825dbb45797674ddd72376a658cfe20251d28ea1a45df
'http://archive.ubuntu.com/ubuntu/pool/universe/l/lxml-html-clean/lxml-html-clean_0.1.1-1.debian.tar.xz' lxml-html-clean_0.1.1-1.debian.tar.xz 2852 SHA512:f7b74fce149b7587c80de965bc44c5ad6e3684ddff8a1625817e1620f5db114f7ca6a0d0981222ee9fd7038a0926ab83722d18246e5f8c924eebd6535fe97181
```

### `dpkg` source package: `lxml=5.2.1-1ubuntu0.2`

Binary Packages:

- `python3-lxml:amd64=5.2.1-1ubuntu0.2`

Licenses: (parsed from: `/usr/share/doc/python3-lxml/copyright`)

- `GPL`
- `GPL2`
- `later`

Source:

```console
$ apt-get source -qq --print-uris lxml=5.2.1-1ubuntu0.2
'http://archive.ubuntu.com/ubuntu/pool/main/l/lxml/lxml_5.2.1.orig.tar.gz' lxml_5.2.1.orig.tar.gz 3675336 SHA512:389d9fef567648b188f600dbba74353414c7393fdb2b4ddddc228080c5a0d157331efca775561cbcbf28806eb3a1b928fed45fe45aeead2e308774e0eae019b5
'http://archive.ubuntu.com/ubuntu/pool/main/l/lxml/lxml_5.2.1-1ubuntu0.2.debian.tar.xz' lxml_5.2.1-1ubuntu0.2.debian.tar.xz 10924 SHA512:0a970c37b94b862e522cc597d7c7a278e3b6ba8adc437d59193a4f28e32546b74f3d57d83ff7f56baf51354363c5ae926b3f2032c5b2ea052f6497f7d93d4fdc
'http://archive.ubuntu.com/ubuntu/pool/main/l/lxml/lxml_5.2.1-1ubuntu0.2.dsc' lxml_5.2.1-1ubuntu0.2.dsc 2084 SHA512:c892e9fe0ef0b9810763554123ec2836c5c92e512c11cc178e9ed31a68f3b4f0b94f647c614aa427c847c792695007f4a550c620a83bc67c4219966ba2e60548
```

### `dpkg` source package: `lz4=1.9.4-1build1.1`

Binary Packages:

- `liblz4-1:amd64=1.9.4-1build1.1`

Licenses: (parsed from: `/usr/share/doc/liblz4-1/copyright`)

- `BSD-2-clause`
- `GPL-2`
- `GPL-2+`

Source:

```console
$ apt-get source -qq --print-uris lz4=1.9.4-1build1.1
'http://archive.ubuntu.com/ubuntu/pool/main/l/lz4/lz4_1.9.4.orig.tar.gz' lz4_1.9.4.orig.tar.gz 354063 SHA512:043a9acb2417624019d73db140d83b80f1d7c43a6fd5be839193d68df8fd0b3f610d7ed4d628c2a9184f7cde9a0fd1ba9d075d8251298e3eb4b3a77f52736684
'http://archive.ubuntu.com/ubuntu/pool/main/l/lz4/lz4_1.9.4-1build1.1.debian.tar.xz' lz4_1.9.4-1build1.1.debian.tar.xz 8356 SHA512:deb05c99d5ba5702997608b9c5fbe72b1a383bce253e0e25c409746c44d98245c559c0744767a18d32bdb5303a575c18f5c784fe4ad0b03565a13450c86c74f1
'http://archive.ubuntu.com/ubuntu/pool/main/l/lz4/lz4_1.9.4-1build1.1.dsc' lz4_1.9.4-1build1.1.dsc 2061 SHA512:92ed13e86d10857d6a9d0398ce200b54b6aa66d45f9f72bda5fddec53fb00291d48e6efb932085a57361c364c551a8d0e2dfe12331abcafc92b7f61884a239cd
```

### `dpkg` source package: `markupsafe=2.1.5-1build2`

Binary Packages:

- `python3-markupsafe=2.1.5-1build2`

**WARNING:** unable to detect licenses! (package likely not compliant with DEP-5)  
If source is available (seen below), check the contents of `debian/copyright` within it.


Source:

```console
$ apt-get source -qq --print-uris markupsafe=2.1.5-1build2
'http://archive.ubuntu.com/ubuntu/pool/main/m/markupsafe/markupsafe_2.1.5-1build2.dsc' markupsafe_2.1.5-1build2.dsc 2193 SHA512:65313010aa8b4df3ce9a0fcb4666a4d54b557ce9a3ce570a5ba146546c27ba15578ec47c3e85f3997f61d61549e17fdaea7ced377bd487b4802f11220485b23b
'http://archive.ubuntu.com/ubuntu/pool/main/m/markupsafe/markupsafe_2.1.5.orig.tar.gz' markupsafe_2.1.5.orig.tar.gz 19384 SHA512:3ba5af43d23c266377f5d32b11e1faa7955ea8c67eb1c32886c308527f93e75e387294d0eec7794c0c20aad0c705b27f3d1f86b04202f3b63068d12d4053cc71
'http://archive.ubuntu.com/ubuntu/pool/main/m/markupsafe/markupsafe_2.1.5-1build2.debian.tar.xz' markupsafe_2.1.5-1build2.debian.tar.xz 3812 SHA512:c4997a14ea90fc1eb0c2e56b4d7b9c3f7e61f63d5803cfcbced0d39967d69bc1b80e61730a130b909dab95d1f83bfb164416f3cdec7c22ace066f8ce93ba8f0d
```

### `dpkg` source package: `mawk=1.3.4.20240123-1build1`

Binary Packages:

- `mawk=1.3.4.20240123-1build1`

Licenses: (parsed from: `/usr/share/doc/mawk/copyright`)

- `CC-BY-3.0`
- `GPL-2`
- `GPL-2.0-only`
- `X11`

Source:

```console
$ apt-get source -qq --print-uris mawk=1.3.4.20240123-1build1
'http://archive.ubuntu.com/ubuntu/pool/main/m/mawk/mawk_1.3.4.20240123-1build1.dsc' mawk_1.3.4.20240123-1build1.dsc 2312 SHA512:ce2caf84e1323bee8329421cbda06d3cc6748c3e026a885996ca9cc1dad7b553f865f837821982e048c6456c09b6750d88da0412571011920f7f8a7239a45688
'http://archive.ubuntu.com/ubuntu/pool/main/m/mawk/mawk_1.3.4.20240123.orig.tar.gz' mawk_1.3.4.20240123.orig.tar.gz 413943 SHA512:f6d5da44280afeac4a9bb6d3788ed71ee816daaa5816f49b9d40add5292f3ae06e5af007a6c993d14405238cbb70ba4997fdd2fcd5901c9a1a4b61357045c4a6
'http://archive.ubuntu.com/ubuntu/pool/main/m/mawk/mawk_1.3.4.20240123.orig.tar.gz.asc' mawk_1.3.4.20240123.orig.tar.gz.asc 729 SHA512:3b4b8b8b7b74aff7061158a7c284d1949c09d52d78003b678c9dcc1da036a4d84b873103d76362866daf914d5a7d717c71baf13d30d7e882b03c5f87c8e4c452
'http://archive.ubuntu.com/ubuntu/pool/main/m/mawk/mawk_1.3.4.20240123-1build1.debian.tar.xz' mawk_1.3.4.20240123-1build1.debian.tar.xz 15704 SHA512:53a4367656e29f5897ba29cf38b30e2b3a2758d990bbd3a90bdbceb5d3c467615496407af8bd437b4df2e9518096865b7ec6739b0465e8bba20d87ed71782268
```

### `dpkg` source package: `media-types=10.1.0`

Binary Packages:

- `media-types=10.1.0`

Licenses: (parsed from: `/usr/share/doc/media-types/copyright`)

- `ad-hoc`

Source:

```console
$ apt-get source -qq --print-uris media-types=10.1.0
'http://archive.ubuntu.com/ubuntu/pool/main/m/media-types/media-types_10.1.0.dsc' media-types_10.1.0.dsc 1624 SHA512:78ee4c91efa0eea0314213b1df7cc659f3b47556a648e07c4044f1ae7ae08ccd6c4d479e6425297ac79c38a2a607a157ed781c66751235cecee1eb1ed8edf6b5
'http://archive.ubuntu.com/ubuntu/pool/main/m/media-types/media-types_10.1.0.tar.xz' media-types_10.1.0.tar.xz 59052 SHA512:db92986166c6eedd44d839617c75a1f60704af6d87f92a5c9bb5f207a8e4e27f67b86e340745f6f41e793908d48eb609575678495194a21d368db2fc102b35c9
```

### `dpkg` source package: `ncurses=6.4+20240113-1ubuntu2.2`

Binary Packages:

- `libncursesw6:amd64=6.4+20240113-1ubuntu2.2`
- `libtinfo6:amd64=6.4+20240113-1ubuntu2.2`
- `ncurses-base=6.4+20240113-1ubuntu2.2`
- `ncurses-bin=6.4+20240113-1ubuntu2.2`

Licenses: (parsed from: `/usr/share/doc/libncursesw6/copyright`, `/usr/share/doc/libtinfo6/copyright`, `/usr/share/doc/ncurses-base/copyright`, `/usr/share/doc/ncurses-bin/copyright`)

- `BSD-3-clause`
- `MIT/X11`
- `X11`

Source:

```console
$ apt-get source -qq --print-uris ncurses=6.4+20240113-1ubuntu2.2
'http://archive.ubuntu.com/ubuntu/pool/main/n/ncurses/ncurses_6.4%2b20240113.orig.tar.gz' ncurses_6.4+20240113.orig.tar.gz 3688489 SHA512:45a4fbfa7d6fa51f7226b35698f2ca9b9f5bbbf3243cfee28886751244d238f698d5eaae1498ae9f7965b2d618a669ff827cfbba830e3a52a26bef825dec8ed9
'http://archive.ubuntu.com/ubuntu/pool/main/n/ncurses/ncurses_6.4%2b20240113.orig.tar.gz.asc' ncurses_6.4+20240113.orig.tar.gz.asc 729 SHA512:df94456e47857abfbb47f3a5a69f03b3d418a44542e1fa699c4b13eba812e5a85173cd651d77d07973f8f8d96bc301d7e413ad379f9ba1e9feb434c4da019f13
'http://archive.ubuntu.com/ubuntu/pool/main/n/ncurses/ncurses_6.4%2b20240113-1ubuntu2.2.debian.tar.xz' ncurses_6.4+20240113-1ubuntu2.2.debian.tar.xz 50532 SHA512:74d34a108a2f479d0d0c2e4d3139ea1c920f04c34ab4bff0f73c0dae9506352afe193e6d12413031c075c1c968de504b902d04a289045aeba719262f2ee34f70
'http://archive.ubuntu.com/ubuntu/pool/main/n/ncurses/ncurses_6.4%2b20240113-1ubuntu2.2.dsc' ncurses_6.4+20240113-1ubuntu2.2.dsc 3942 SHA512:93a455270de7d3668662bbc12ddb16c35d826308d2b39bbac78898aa1c59f17f964a8938cf3d6a812e5384426d5f9060a175849899bff40bda35da236e673d59
```

### `dpkg` source package: `netbase=6.4`

Binary Packages:

- `netbase=6.4`

Licenses: (parsed from: `/usr/share/doc/netbase/copyright`)

- `GPL-2`

Source:

```console
$ apt-get source -qq --print-uris netbase=6.4
'http://archive.ubuntu.com/ubuntu/pool/main/n/netbase/netbase_6.4.dsc' netbase_6.4.dsc 898 SHA512:243ea79c8566581ff6137d0525195c0c9ceea2234cf74eb28aef5f6791ba35003e91bc063ce508c7be3038c05cf081db1d8f717d193f78554b7aa4a215d7c9ef
'http://archive.ubuntu.com/ubuntu/pool/main/n/netbase/netbase_6.4.tar.xz' netbase_6.4.tar.xz 32712 SHA512:cbc588e5fbef5e3e2c8a2dc49214237e8340bf3fae66973237d1714f67c039d4b8d6886581d92b45a004fa23ff016ad8c82cb15b6f752d1ffa23e3284fe0b80a
```

### `dpkg` source package: `nettle=3.9.1-2.2build1.1`

Binary Packages:

- `libhogweed6t64:amd64=3.9.1-2.2build1.1`
- `libnettle8t64:amd64=3.9.1-2.2build1.1`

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
$ apt-get source -qq --print-uris nettle=3.9.1-2.2build1.1
'http://archive.ubuntu.com/ubuntu/pool/main/n/nettle/nettle_3.9.1.orig.tar.gz' nettle_3.9.1.orig.tar.gz 2396741 SHA512:5939c4b43cf9ff6c6272245b85f123c81f8f4e37089fa4f39a00a570016d837f6e706a33226e4bbfc531b02a55b2756ff312461225ed88de338a73069e031ced
'http://archive.ubuntu.com/ubuntu/pool/main/n/nettle/nettle_3.9.1.orig.tar.gz.asc' nettle_3.9.1.orig.tar.gz.asc 573 SHA512:2ca8ab90c2a437c587987492be2a4c71658256020af725b48ee8f25771b7af28a9c1a8e300826dce58c4b691545d450ec44e668187daaa351a63a77eca4cedcb
'http://archive.ubuntu.com/ubuntu/pool/main/n/nettle/nettle_3.9.1-2.2build1.1.debian.tar.xz' nettle_3.9.1-2.2build1.1.debian.tar.xz 24848 SHA512:6d53ab1bd7e520c8ed10b36db6a5c584dd034ace0ef71f88445b74e566ffd35b7cc2d33267f51ce391c5833ff978d93eadd10fdb16373aee163a8434032348c8
'http://archive.ubuntu.com/ubuntu/pool/main/n/nettle/nettle_3.9.1-2.2build1.1.dsc' nettle_3.9.1-2.2build1.1.dsc 2325 SHA512:4673af3a6485b78bb8bd7fff908aaf86fabe2220f26ab8acee89ae6b1fa0d2ca12c529c677d7b9b5709068d3c0fbf38d88d2eddacf55aabe01e10d6e8451c832
```

### `dpkg` source package: `nghttp2=1.59.0-1ubuntu0.5`

Binary Packages:

- `libnghttp2-14:amd64=1.59.0-1ubuntu0.5`

Licenses: (parsed from: `/usr/share/doc/libnghttp2-14/copyright`)

- `BSD-2-clause`
- `Expat`
- `GPL-3`
- `GPL-3+ with autoconf exception`
- `MIT`
- `all-permissive`

Source:

```console
$ apt-get source -qq --print-uris nghttp2=1.59.0-1ubuntu0.5
'http://archive.ubuntu.com/ubuntu/pool/main/n/nghttp2/nghttp2_1.59.0.orig.tar.gz' nghttp2_1.59.0.orig.tar.gz 1055492 SHA512:bcb53ff45afae003f11a9feaa21dd80a3abfcde9b3a7fd1f04fc4382d71b5d4430e2d015765a7ae8d68454fcf06e4560c4cb585133aefb237d6ea526f61a8ebd
'http://archive.ubuntu.com/ubuntu/pool/main/n/nghttp2/nghttp2_1.59.0-1ubuntu0.5.debian.tar.xz' nghttp2_1.59.0-1ubuntu0.5.debian.tar.xz 19068 SHA512:a085178b35c04d8fafe529e368aca3ab5bb04f2f2a2cb2ec45355aede7584790265602581af62c1d399dbc63005cd1a7a8a51e61fd88829462526dbc70b2094a
'http://archive.ubuntu.com/ubuntu/pool/main/n/nghttp2/nghttp2_1.59.0-1ubuntu0.5.dsc' nghttp2_1.59.0-1ubuntu0.5.dsc 2624 SHA512:ab79f8b15f47e2170ae40144a79dcd430afd874f9f7e17898482e5062e4f291cea29aa0437fb0ea191630c2b1b9ec149ea739a3bfc80c64711adae2fe80c0c94
```

### `dpkg` source package: `node-busboy=1.6.0+~cs2.6.0-2`

Binary Packages:

- `node-busboy=1.6.0+~cs2.6.0-2`

Licenses: (parsed from: `/usr/share/doc/node-busboy/copyright`)

- `Expat`

Source:

```console
$ apt-get source -qq --print-uris node-busboy=1.6.0+~cs2.6.0-2
'http://archive.ubuntu.com/ubuntu/pool/universe/n/node-busboy/node-busboy_1.6.0%2b%7ecs2.6.0-2.dsc' node-busboy_1.6.0+~cs2.6.0-2.dsc 2677 SHA512:94018fbac5d546556ad3d21127fe95e36a760440fa803e0d066a76f8fa69c4a9eeca453237d92382f8588f37b8df091943968cd8cef7d531ab400162ef43daf5
'http://archive.ubuntu.com/ubuntu/pool/universe/n/node-busboy/node-busboy_1.6.0%2b%7ecs2.6.0.orig-streamsearch.tar.gz' node-busboy_1.6.0+~cs2.6.0.orig-streamsearch.tar.gz 5356 SHA512:9444a5d788926ca0aec2891cca63d16e965efb3be73fbb7069527341c22c921b4ab87ddf16582456ea719408e00abeadba833281626b9281f9070e57ba4fab65
'http://archive.ubuntu.com/ubuntu/pool/universe/n/node-busboy/node-busboy_1.6.0%2b%7ecs2.6.0.orig-types-busboy.tar.gz' node-busboy_1.6.0+~cs2.6.0.orig-types-busboy.tar.gz 3198 SHA512:9dc38e8709b21435bbe9cfd3bafbfd300f551985029fc6e5cf25a6cd810b70d1836f459758b4a6162ee126adb961d441609ae63010798d96705239497bd1c28d
'http://archive.ubuntu.com/ubuntu/pool/universe/n/node-busboy/node-busboy_1.6.0%2b%7ecs2.6.0.orig.tar.gz' node-busboy_1.6.0+~cs2.6.0.orig.tar.gz 20143 SHA512:d2de24ab3fd891816f061d06d6c1e3c85e1676a7dc50b19f5559c22304c3185a16d119d364a218b57bc87511a5d93f7875cd3b3e530c9b3725395b231a29a0a3
'http://archive.ubuntu.com/ubuntu/pool/universe/n/node-busboy/node-busboy_1.6.0%2b%7ecs2.6.0-2.debian.tar.xz' node-busboy_1.6.0+~cs2.6.0-2.debian.tar.xz 2552 SHA512:1572e0bfb8905d2f2d431fe9878ebacf877c81675ea848b5e9e87a264dcc24b35874319386209708c1abf41956687822468704b1d0d45be276e25a483828a485
```

### `dpkg` source package: `node-cjs-module-lexer=1.2.3+dfsg-1`

Binary Packages:

- `node-cjs-module-lexer=1.2.3+dfsg-1`

Licenses: (parsed from: `/usr/share/doc/node-cjs-module-lexer/copyright`)

- `Expat`

Source:

```console
$ apt-get source -qq --print-uris node-cjs-module-lexer=1.2.3+dfsg-1
'http://archive.ubuntu.com/ubuntu/pool/universe/n/node-cjs-module-lexer/node-cjs-module-lexer_1.2.3%2bdfsg-1.dsc' node-cjs-module-lexer_1.2.3+dfsg-1.dsc 2337 SHA512:eaccbb6f34821f6313b37a520d7da4e71b640d230caf0a14ac79de5a04fd8702c581a8662c20ab5a7dd3ab68ecfd969687ef1c095d6c9b312dd4179721e7cc68
'http://archive.ubuntu.com/ubuntu/pool/universe/n/node-cjs-module-lexer/node-cjs-module-lexer_1.2.3%2bdfsg.orig.tar.xz' node-cjs-module-lexer_1.2.3+dfsg.orig.tar.xz 46632 SHA512:96a4ffc4e6c8667997fda0ac55ffa96368eeeba619041d700ee91351572d548b17e5ef41dfe80daa7a48ae9534b05aa35d1dcd9ead5fa2405e6c92e8ca7c0aa2
'http://archive.ubuntu.com/ubuntu/pool/universe/n/node-cjs-module-lexer/node-cjs-module-lexer_1.2.3%2bdfsg-1.debian.tar.xz' node-cjs-module-lexer_1.2.3+dfsg-1.debian.tar.xz 3972 SHA512:640a7642f7b8788008f663c6666d82e46123f440526eb3a24ce376e193c23e860290af2238d90c7842d887ff34eb1345d43d014c2e0cfdf4083d27efb2ec331d
```

### `dpkg` source package: `node-jquery=3.6.1+dfsg+~3.5.14-1`

Binary Packages:

- `libjs-jquery=3.6.1+dfsg+~3.5.14-1`

Licenses: (parsed from: `/usr/share/doc/libjs-jquery/copyright`)

- `Expat`

Source:

```console
$ apt-get source -qq --print-uris node-jquery=3.6.1+dfsg+~3.5.14-1
'http://archive.ubuntu.com/ubuntu/pool/main/n/node-jquery/node-jquery_3.6.1%2bdfsg%2b%7e3.5.14-1.dsc' node-jquery_3.6.1+dfsg+~3.5.14-1.dsc 2699 SHA512:0ab429a20c9cabbfc280fd4e4ed52c8cc4363354327c05b081fa96161702888b86b22f0081a37f8ed8396c35a361fc64bc8fa2b40443767a41da297dc27a2ccb
'http://archive.ubuntu.com/ubuntu/pool/main/n/node-jquery/node-jquery_3.6.1%2bdfsg%2b%7e3.5.14.orig-types-jquery.tar.xz' node-jquery_3.6.1+dfsg+~3.5.14.orig-types-jquery.tar.xz 84368 SHA512:777735a37ca1b196b6fb0d1e0195227bf17f62e00ee1977826590a291e01c1f9325b5e7b887ef464c968b7975557c49eab39137f4b7cd27942f903fcfe776421
'http://archive.ubuntu.com/ubuntu/pool/main/n/node-jquery/node-jquery_3.6.1%2bdfsg%2b%7e3.5.14.orig.tar.xz' node-jquery_3.6.1+dfsg+~3.5.14.orig.tar.xz 299804 SHA512:3ea07b1a7deb690eebe71fffbe33f010eb4679172ba0e81d19d262e56866012ab0ebd59af01d7dd0d07357cacedf2d5ee6e0f6bd3984ed8f05a30375eb80ab6c
'http://archive.ubuntu.com/ubuntu/pool/main/n/node-jquery/node-jquery_3.6.1%2bdfsg%2b%7e3.5.14-1.debian.tar.xz' node-jquery_3.6.1+dfsg+~3.5.14-1.debian.tar.xz 6144 SHA512:26e7dbb2e1d1ba36f0e6a3f58d02201cfe0bb57d4ffbcadc91e1ae837f167133e325aa2c1ca39e81344e6e7516e4b10d56d5c3860851dcd809fdcc3accdd3f9a
```

### `dpkg` source package: `node-source-map=0.7.0++dfsg2+really.0.6.1-15`

Binary Packages:

- `libjs-source-map=0.7.0++dfsg2+really.0.6.1-15`
- `node-source-map=0.7.0++dfsg2+really.0.6.1-15`

Licenses: (parsed from: `/usr/share/doc/libjs-source-map/copyright`, `/usr/share/doc/node-source-map/copyright`)

- `BSD-3-clause`

Source:

```console
$ apt-get source -qq --print-uris node-source-map=0.7.0++dfsg2+really.0.6.1-15
'http://archive.ubuntu.com/ubuntu/pool/universe/n/node-source-map/node-source-map_0.7.0%2b%2bdfsg2%2breally.0.6.1-15.dsc' node-source-map_0.7.0++dfsg2+really.0.6.1-15.dsc 2303 SHA512:29709f4d43bca3b5fb0532b62a94c0387595ad83b9604375d64ac4c6a3b3d550e849dbcc22a48f15ad16adc5ce7afb72e12b33139421f21929b93fe79ca8487c
'http://archive.ubuntu.com/ubuntu/pool/universe/n/node-source-map/node-source-map_0.7.0%2b%2bdfsg2%2breally.0.6.1.orig.tar.xz' node-source-map_0.7.0++dfsg2+really.0.6.1.orig.tar.xz 45280 SHA512:d9f415d162a9e7f65a78ed191fd64f4c1417b141b9fada500f81ec7162f0a250f9e287f9b2a3c4d4289ed5c45cbd5fe7b1c6c2b4cc3874af38c91421db232a6b
'http://archive.ubuntu.com/ubuntu/pool/universe/n/node-source-map/node-source-map_0.7.0%2b%2bdfsg2%2breally.0.6.1-15.debian.tar.xz' node-source-map_0.7.0++dfsg2+really.0.6.1-15.debian.tar.xz 5872 SHA512:d5046c44c2b13dab5f6fa3821ec50baa8173a3b0da48911a2288db0f385440031732edef49af69748cf374989dcbc732f081d25ef91a976a428a74db1a4fdaa2
```

### `dpkg` source package: `node-tslib=2.4.1-1`

Binary Packages:

- `node-tslib=2.4.1-1`

Licenses: (parsed from: `/usr/share/doc/node-tslib/copyright`)

- `Apache-2.0`
- `ISC`

Source:

```console
$ apt-get source -qq --print-uris node-tslib=2.4.1-1
'http://archive.ubuntu.com/ubuntu/pool/universe/n/node-tslib/node-tslib_2.4.1-1.dsc' node-tslib_2.4.1-1.dsc 2011 SHA512:9ebee44099850f099b023e089b31dc06c366cba37c0f8e37fffd3093d70741498262c5f322ff0dd6026a1af907b6ec88671554c261019081c1cedaf2f7bb612b
'http://archive.ubuntu.com/ubuntu/pool/universe/n/node-tslib/node-tslib_2.4.1.orig.tar.gz' node-tslib_2.4.1.orig.tar.gz 21133 SHA512:303ba166d934bf567c244d2bcbfda849d26c63e22cb0725fe44485f4bccc0af037a4a666ee3886094e6db463b4e2c6994b85dbea3942d4551b6a36c82cd8bacd
'http://archive.ubuntu.com/ubuntu/pool/universe/n/node-tslib/node-tslib_2.4.1-1.debian.tar.xz' node-tslib_2.4.1-1.debian.tar.xz 3112 SHA512:55981bd59e184deb886996ef1065faa8e357ceaa42262e096996ee7ec19a8fc46b4572ce609968f99d777bf66863af8795e32e3cdd253cc9ed91fe128f8b8da3
```

### `dpkg` source package: `node-undici=5.26.3+dfsg1+~cs23.10.12-2`

Binary Packages:

- `node-undici=5.26.3+dfsg1+~cs23.10.12-2`

Licenses: (parsed from: `/usr/share/doc/node-undici/copyright`)

- `CC0-1.0`
- `Expat`

Source:

```console
$ apt-get source -qq --print-uris node-undici=5.26.3+dfsg1+~cs23.10.12-2
'http://archive.ubuntu.com/ubuntu/pool/universe/n/node-undici/node-undici_5.26.3%2bdfsg1%2b%7ecs23.10.12-2.dsc' node-undici_5.26.3+dfsg1+~cs23.10.12-2.dsc 4554 SHA512:ff2997c303ee37086df3694b297c906ab05a299b9a76f39732c8f8f112139a4becf4fd129698a5818f9cdcbdcc9ff9fd9b61c935a37dd035be2d5091398232ad
'http://archive.ubuntu.com/ubuntu/pool/universe/n/node-undici/node-undici_5.26.3%2bdfsg1%2b%7ecs23.10.12.orig-binary-search.tar.xz' node-undici_5.26.3+dfsg1+~cs23.10.12.orig-binary-search.tar.xz 2772 SHA512:443f470aa609d0c4da8625dab2e6e6500c9c4a921ec97a408d100554a35fbf83c8a44f7286d2e64d09e45f15714150ea8598029e189256db9155e70cbbac8799
'http://archive.ubuntu.com/ubuntu/pool/universe/n/node-undici/node-undici_5.26.3%2bdfsg1%2b%7ecs23.10.12.orig-fastify-busboy.tar.xz' node-undici_5.26.3+dfsg1+~cs23.10.12.orig-fastify-busboy.tar.xz 37344 SHA512:cce99454438e3aff8fdd9447f5f5b81d6a3cd107518670818576301fd3a601419b4408bc795dd6c3833f8d8792646f3865df68ce4de58bb4bd60bce5e3fc7eb0
'http://archive.ubuntu.com/ubuntu/pool/universe/n/node-undici/node-undici_5.26.3%2bdfsg1%2b%7ecs23.10.12.orig-llhttp.tar.xz' node-undici_5.26.3+dfsg1+~cs23.10.12.orig-llhttp.tar.xz 5893104 SHA512:dca1959a3a016bd2f660f20304a968e99eb1b9a9398a70fd2dc6831491bbd1b32eda879d6f03e00090e7f444344dc50835ab38d5eea3f7ac97368f41cb52c8d9
'http://archive.ubuntu.com/ubuntu/pool/universe/n/node-undici/node-undici_5.26.3%2bdfsg1%2b%7ecs23.10.12.orig-llparse-builder.tar.xz' node-undici_5.26.3+dfsg1+~cs23.10.12.orig-llparse-builder.tar.xz 27872 SHA512:99b5008024e5054e86d646422b8208587b4b77ca3d956f69a77d3edc801c217bcdcb7b55e7ac43d5026cbab1b61661df3d6ebc624cbdd3d0bef12d99ae5cdde4
'http://archive.ubuntu.com/ubuntu/pool/universe/n/node-undici/node-undici_5.26.3%2bdfsg1%2b%7ecs23.10.12.orig-llparse-frontend.tar.xz' node-undici_5.26.3+dfsg1+~cs23.10.12.orig-llparse-frontend.tar.xz 28840 SHA512:be8a1b79f0468adcf23d41ea190c1ce068d2aa3c2a22e67e380fa49b80d948e05cc85a4e3ec5fe8fa2372e29e44d8494924da86afc7a62cd77c3842766fd0b6b
'http://archive.ubuntu.com/ubuntu/pool/universe/n/node-undici/node-undici_5.26.3%2bdfsg1%2b%7ecs23.10.12.orig-llparse.tar.xz' node-undici_5.26.3+dfsg1+~cs23.10.12.orig-llparse.tar.xz 34392 SHA512:1cbb3752b1daad2d3c88f70468540918b9480138b410371d7f02af84bf64746396ceb3b57c07f932b82e997f5a8938906bae80e6211e2029d46940ffd9a00f01
'http://archive.ubuntu.com/ubuntu/pool/universe/n/node-undici/node-undici_5.26.3%2bdfsg1%2b%7ecs23.10.12.orig.tar.xz' node-undici_5.26.3+dfsg1+~cs23.10.12.orig.tar.xz 1731748 SHA512:7a56a4b8742db42dfb3b65ce7c4e769cc7708aba9901999d97dd1062e8849067a56b2e2832c0ad0bbf52035bfb90cd6667f0fdbfe2b3d4b93b10a4c3b370ab02
'http://archive.ubuntu.com/ubuntu/pool/universe/n/node-undici/node-undici_5.26.3%2bdfsg1%2b%7ecs23.10.12-2.debian.tar.xz' node-undici_5.26.3+dfsg1+~cs23.10.12-2.debian.tar.xz 213876 SHA512:5a73c2fcdc9306537d3361664f8aa60689a84d5ddd562480a4e576930df2bba4f880ca6a58e1da0a18afe19179f1e771cdb5daafc1c1be7d9020f3edb9649ee9
```

### `dpkg` source package: `node-xtend=4.0.2-3`

Binary Packages:

- `node-xtend=4.0.2-3`

Licenses: (parsed from: `/usr/share/doc/node-xtend/copyright`)

- `Expat`

Source:

```console
$ apt-get source -qq --print-uris node-xtend=4.0.2-3
'http://archive.ubuntu.com/ubuntu/pool/universe/n/node-xtend/node-xtend_4.0.2-3.dsc' node-xtend_4.0.2-3.dsc 2055 SHA512:8a45ad1e4006b6be8477446b5e105fb2195dca749ebf54ac3b48b0a34bcea076234f5f1127517eb8e99a1e3e15523491bd8df310e13ea52c3445482697a241c3
'http://archive.ubuntu.com/ubuntu/pool/universe/n/node-xtend/node-xtend_4.0.2.orig.tar.gz' node-xtend_4.0.2.orig.tar.gz 2709 SHA512:a8fcc3e60cd1d9611034a31901c226f761a432d6ba230ab53216ff337e717e5874ecf1a6cd588477f8bb97c8210aeb9bf309ba0cfa955dbf9052adda2688a58e
'http://archive.ubuntu.com/ubuntu/pool/universe/n/node-xtend/node-xtend_4.0.2-3.debian.tar.xz' node-xtend_4.0.2-3.debian.tar.xz 2668 SHA512:1742406d7fb86ebe9cbae93a183868686648fb6dd172214181a89542c9324d1ddd49bc2dd67631f6fbd3983df8c2aa2f66292c5602a6752c78474e8ba8695b2a
```

### `dpkg` source package: `nodejs=18.19.1+dfsg-6ubuntu5`

Binary Packages:

- `libnode109:amd64=18.19.1+dfsg-6ubuntu5`
- `nodejs=18.19.1+dfsg-6ubuntu5`

Licenses: (parsed from: `/usr/share/doc/libnode109/copyright`, `/usr/share/doc/nodejs/copyright`)

- `Apache-2.0`
- `BSD-2-clause~author`
- `BSD-2-clause~holders`
- `BSD-3-clause~Google`
- `BSD-3-clause~Intel`
- `BSD-3-clause~Sun`
- `BSD-3-clause~author`
- `BSD-3-clause~contributors`
- `BSD-3-clause~holders`
- `BSD-3-clause~intel`
- `BSD-4-clause~author`
- `CC0`
- `CC0-1.0`
- `Expat`
- `GPL-2`
- `GPL-3`
- `ISC`
- `ISC-no-disclaim`
- `MIT/X11`
- `MPL-2.0`
- `OpenSSL`
- `Python`
- `SSLeay`
- `W3C-Test-Suite`
- `curl`
- `zlib`

Source:

```console
$ apt-get source -qq --print-uris nodejs=18.19.1+dfsg-6ubuntu5
'http://archive.ubuntu.com/ubuntu/pool/universe/n/nodejs/nodejs_18.19.1%2bdfsg-6ubuntu5.dsc' nodejs_18.19.1+dfsg-6ubuntu5.dsc 4422 SHA512:940620400caeca600069a201c132ffd13175b99aec3b80efd04e8394ff72e602ed5352e9dc730dd4d7f1ea48ac0f8f037de3d4499fa62b1737752415f2741f97
'http://archive.ubuntu.com/ubuntu/pool/universe/n/nodejs/nodejs_18.19.1%2bdfsg.orig-ada.tar.xz' nodejs_18.19.1+dfsg.orig-ada.tar.xz 269724 SHA512:2fa2e7e9cdd4dc8d9294d8816937a741ec6e77572e5b906c343fd1a88309fb2de4a583839342c365101cbb746c3ba08337945c378ae1bf4ab268ec380566a3c5
'http://archive.ubuntu.com/ubuntu/pool/universe/n/nodejs/nodejs_18.19.1%2bdfsg.orig-types-node.tar.xz' nodejs_18.19.1+dfsg.orig-types-node.tar.xz 267236 SHA512:c1d053520a950ff99892854a7604adcc939125dfcbaacf7fc5529200d4d7184aed8abecbf37575f08a645bc0d5379ea03a2b737d822425f03b0553bf0c471183
'http://archive.ubuntu.com/ubuntu/pool/universe/n/nodejs/nodejs_18.19.1%2bdfsg.orig.tar.xz' nodejs_18.19.1+dfsg.orig.tar.xz 28802788 SHA512:7f43b179cf936d56062c41d4ba5c9bb1be4416e299d0ed49c1cd32d550ffd7d6603eab0d5b5778c7086d6da108d62ab73b77838fccdf6fb7ab9d7780d4354c6e
'http://archive.ubuntu.com/ubuntu/pool/universe/n/nodejs/nodejs_18.19.1%2bdfsg-6ubuntu5.debian.tar.xz' nodejs_18.19.1+dfsg-6ubuntu5.debian.tar.xz 225560 SHA512:b36738629d64dcfdb3f3dba4219dba7449f56cc82a8cdb2415fb4d9315d4d81576b5fc5f7a4ec1161d7080d4c11ce6887ef070ef6c1792b16d21a2067b23121c
```

### `dpkg` source package: `npth=1.6-3.1build1`

Binary Packages:

- `libnpth0t64:amd64=1.6-3.1build1`

Licenses: (parsed from: `/usr/share/doc/libnpth0t64/copyright`)

- `LGPL-2.1`
- `LGPL-2.1+`

Source:

```console
$ apt-get source -qq --print-uris npth=1.6-3.1build1
'http://archive.ubuntu.com/ubuntu/pool/main/n/npth/npth_1.6-3.1build1.dsc' npth_1.6-3.1build1.dsc 2107 SHA512:83fc5c562da895742de6b46585a0707052e053804e3187525d290e0cc05938feb7681bb9a7dd053ed930a3774c7abc95a4d1a9e437930ca72c438e29cb7183d8
'http://archive.ubuntu.com/ubuntu/pool/main/n/npth/npth_1.6.orig.tar.bz2' npth_1.6.orig.tar.bz2 300486 SHA512:2ed1012e14a9d10665420b9a23628be7e206fd9348111ec751349b93557ee69f1176bcf7e6b195b35b1c44a5e0e81ee33b713f03d79a33d1ecd9037035afeda2
'http://archive.ubuntu.com/ubuntu/pool/main/n/npth/npth_1.6-3.1build1.debian.tar.xz' npth_1.6-3.1build1.debian.tar.xz 11036 SHA512:caf36d8727c335bbcf996421e65cf044d6468d95d70e9b671b57196341e49e67f687d6c80cab78d6c0388a90f795e4ed0ff28aaa0d4e7dd6f4701abdfc77a09a
```

### `dpkg` source package: `odoo=20.0.20261215`

Binary Packages:

- `odoo=20.0.20261215`

Licenses: (parsed from: `/usr/share/doc/odoo/copyright`)

- `Apache-2.0`
- `BSD-2`
- `BSD-3`
- `DWTFYW`
- `LGPL-3`
- `LGPL-3+`
- `MIT`
- `OFL-1.1`
- `PSF`
- `SIL-Open-Font-License`
- `SIL-Open-Font-License `

**WARNING:** unable to find source (`apt-get source` failed or returned no results)!  
This is *usually* due to a new package version being released and the old version being removed.


### `dpkg` source package: `openjpeg2=2.5.0-2ubuntu0.6`

Binary Packages:

- `libopenjp2-7:amd64=2.5.0-2ubuntu0.6`

Licenses: (parsed from: `/usr/share/doc/libopenjp2-7/copyright`)

- `BSD-2`
- `BSD-3`
- `LIBPNG`
- `LIBTIFF`
- `LIBTIFF-GLARSON`
- `LIBTIFF-PIXAR`
- `MIT`
- `ZLIB`
- `public-domain`

Source:

```console
$ apt-get source -qq --print-uris openjpeg2=2.5.0-2ubuntu0.6
'http://archive.ubuntu.com/ubuntu/pool/main/o/openjpeg2/openjpeg2_2.5.0.orig.tar.xz' openjpeg2_2.5.0.orig.tar.xz 1221108 SHA512:a266297d60ff93e14dbee890b01a76870bda69f082dbe8932fc444ccd260c27aaaac8b22e3c00ca71930b2555a1cad6cf6ed0d5d882d9d13f472cc494cab8234
'http://archive.ubuntu.com/ubuntu/pool/main/o/openjpeg2/openjpeg2_2.5.0-2ubuntu0.6.debian.tar.xz' openjpeg2_2.5.0-2ubuntu0.6.debian.tar.xz 23924 SHA512:73d0b3374dcbe61354aa6dbd8b933b8f8e29108e3351818d025256d880c830d1931df6ac0d086024c50105191167d711891793b39ec328a9c45ce94acae2880c
'http://archive.ubuntu.com/ubuntu/pool/main/o/openjpeg2/openjpeg2_2.5.0-2ubuntu0.6.dsc' openjpeg2_2.5.0-2ubuntu0.6.dsc 2788 SHA512:d48c5f449516b9f7f0955b2614b8ae9a654bd3f82293f041402282cd8c91cacac6b00baacca809a581f8764631c9eb01aba6851f9b35c88d2313926ecc7c0f15
```

### `dpkg` source package: `openldap=2.6.10+dfsg-0ubuntu0.24.04.1`

Binary Packages:

- `libldap2:amd64=2.6.10+dfsg-0ubuntu0.24.04.1`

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
$ apt-get source -qq --print-uris openldap=2.6.10+dfsg-0ubuntu0.24.04.1
'http://archive.ubuntu.com/ubuntu/pool/main/o/openldap/openldap_2.6.10%2bdfsg.orig.tar.xz' openldap_2.6.10+dfsg.orig.tar.xz 3754560 SHA512:9c24cab12ea4002560670d1a6053c00582aea1713e3db262bbf5aae7666c6d50ef28e7b59ca4dbe5c5b5903e56268911a935a58ef852239c259830458e804f62
'http://archive.ubuntu.com/ubuntu/pool/main/o/openldap/openldap_2.6.10%2bdfsg-0ubuntu0.24.04.1.debian.tar.xz' openldap_2.6.10+dfsg-0ubuntu0.24.04.1.debian.tar.xz 191132 SHA512:5a64a165cd7602cff38528b117e8b5f29b8953cf3edf3cc8ff87b68ce8a84b60a0dc7c3a346dab38d0fde602a2b0a8f490af221a02891dc9624a454121dc1c00
'http://archive.ubuntu.com/ubuntu/pool/main/o/openldap/openldap_2.6.10%2bdfsg-0ubuntu0.24.04.1.dsc' openldap_2.6.10+dfsg-0ubuntu0.24.04.1.dsc 3653 SHA512:828b648db337736f5560dd9a9a8d1b49cd3a6c642cb0891091879a48783fdd9a38a074e5b8b244524021a2c4949e93edaba4e712870c1da8614c647ab8603319
```

### `dpkg` source package: `openpyxl=3.1.2+dfsg-6`

Binary Packages:

- `python3-openpyxl=3.1.2+dfsg-6`

Licenses: (parsed from: `/usr/share/doc/python3-openpyxl/copyright`)

- `MIT`

Source:

```console
$ apt-get source -qq --print-uris openpyxl=3.1.2+dfsg-6
'http://archive.ubuntu.com/ubuntu/pool/universe/o/openpyxl/openpyxl_3.1.2%2bdfsg-6.dsc' openpyxl_3.1.2+dfsg-6.dsc 2544 SHA512:95c46ab41e0178b247574a7a08019de0754c5f4b9d567a348b938ff76447d4be9c6556d2e700c442f74b372371de16e45c6315bcb626545fbcd323059102af69
'http://archive.ubuntu.com/ubuntu/pool/universe/o/openpyxl/openpyxl_3.1.2%2bdfsg.orig.tar.xz' openpyxl_3.1.2+dfsg.orig.tar.xz 2419796 SHA512:d72d02370dbf3f8bed2db8fca7793fec6c32ff6e6c8efa4efb935a96938e8366a4cbd426bb9e0746f5da9146dc944633b349150f83efb740174d535db77e16ad
'http://archive.ubuntu.com/ubuntu/pool/universe/o/openpyxl/openpyxl_3.1.2%2bdfsg-6.debian.tar.xz' openpyxl_3.1.2+dfsg-6.debian.tar.xz 22500 SHA512:fa61ae9c0a411554f119641e574755aed807bc6035b37628a8c9a47d3665dfb78b52db69d47aac0ae0e6cf664b7b8a6506132d00f1498b9a04c743c44f97ac1c
```

### `dpkg` source package: `openssl=3.0.13-0ubuntu3.18`

Binary Packages:

- `libssl-dev:amd64=3.0.13-0ubuntu3.18`
- `libssl3t64:amd64=3.0.13-0ubuntu3.18`
- `openssl=3.0.13-0ubuntu3.18`

Licenses: (parsed from: `/usr/share/doc/libssl-dev/copyright`, `/usr/share/doc/libssl3t64/copyright`, `/usr/share/doc/openssl/copyright`)

- `Apache-2.0`
- `Artistic`
- `GPL-1`
- `GPL-1+`

Source:

```console
$ apt-get source -qq --print-uris openssl=3.0.13-0ubuntu3.18
'http://archive.ubuntu.com/ubuntu/pool/main/o/openssl/openssl_3.0.13.orig.tar.gz' openssl_3.0.13.orig.tar.gz 15294843 SHA512:22f4096781f0b075f5bf81bd39a0f97e111760dfa73b6f858f6bb54968a7847944d74969ae10f9a51cc21a2f4af20d9a4c463649dc824f5e439e196d6764c4f9
'http://archive.ubuntu.com/ubuntu/pool/main/o/openssl/openssl_3.0.13-0ubuntu3.18.debian.tar.xz' openssl_3.0.13-0ubuntu3.18.debian.tar.xz 230764 SHA512:d85e7dd5a89875fa0253e1c4903d4dd34bc823075df68797846c458759863fc666d60e04860c3936226e5bee903a9f49b9257c8ad66b7ece9a1201fdca9db2b9
'http://archive.ubuntu.com/ubuntu/pool/main/o/openssl/openssl_3.0.13-0ubuntu3.18.dsc' openssl_3.0.13-0ubuntu3.18.dsc 2342 SHA512:c953985a6233d4b8e0cfc74f6c9d9b302843859cd30b4135869015d7918c9f8bbf8f6e9d41d1aa841e7eed3808268ad424a2e351959bb407d5bce26cd9195b23
```

### `dpkg` source package: `p11-kit=0.25.3-4ubuntu2.2`

Binary Packages:

- `libp11-kit0:amd64=0.25.3-4ubuntu2.2`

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
- `X11`
- `customFSFUL`
- `customFSFULLRWD`

Source:

```console
$ apt-get source -qq --print-uris p11-kit=0.25.3-4ubuntu2.2
'http://archive.ubuntu.com/ubuntu/pool/main/p/p11-kit/p11-kit_0.25.3.orig.tar.xz' p11-kit_0.25.3.orig.tar.xz 991528 SHA512:ad2d393bf122526cbba18dc9d5a13f2c1cad7d70125ec90ffd02059dfa5ef30ac59dfc0bb9bc6380c8f317e207c9e87e895f1945634f56ddf910c2958868fb4c
'http://archive.ubuntu.com/ubuntu/pool/main/p/p11-kit/p11-kit_0.25.3-4ubuntu2.2.debian.tar.xz' p11-kit_0.25.3-4ubuntu2.2.debian.tar.xz 28712 SHA512:9c1f32ba447fc31861d3cab82bda0101a1973d2772886717a769d2e1fbfe43fac82d80b2d8a7101fd73b80dc354863b8bd096f8b1ada47d32f431f36e6ae3034
'http://archive.ubuntu.com/ubuntu/pool/main/p/p11-kit/p11-kit_0.25.3-4ubuntu2.2.dsc' p11-kit_0.25.3-4ubuntu2.2.dsc 2406 SHA512:981fbc440c7bffbef5b077e976aae385d05de9f7ea7e2aa20d6b22ca6b1a7641aa62cf24e62e92daa3a6a085ebc229f96b2c6aa4e713d0c66ce3d39df27ab3d7
```

### `dpkg` source package: `pam=1.5.3-5ubuntu5.7`

Binary Packages:

- `libpam-modules:amd64=1.5.3-5ubuntu5.7`
- `libpam-modules-bin=1.5.3-5ubuntu5.7`
- `libpam-runtime=1.5.3-5ubuntu5.7`
- `libpam0g:amd64=1.5.3-5ubuntu5.7`

Licenses: (parsed from: `/usr/share/doc/libpam-modules/copyright`, `/usr/share/doc/libpam-modules-bin/copyright`, `/usr/share/doc/libpam-runtime/copyright`, `/usr/share/doc/libpam0g/copyright`)

- `BSD-3-clause`
- `BSD-tcp_wrappers`
- `Beerware`
- `GPL`
- `GPL-2`
- `GPL-2+`
- `GPL-3`
- `GPL-3+ with Bison exception`
- `LGPL-2`
- `LGPL-2+`
- `public-domain`

Source:

```console
$ apt-get source -qq --print-uris pam=1.5.3-5ubuntu5.7
'http://archive.ubuntu.com/ubuntu/pool/main/p/pam/pam_1.5.3.orig.tar.xz' pam_1.5.3.orig.tar.xz 1020076 SHA512:af88e8c1b6a9b737ffaffff7dd9ed8eec996d1fbb5804fb76f590bed66d8a1c2c6024a534d7a7b6d18496b300f3d6571a08874cf406cd2e8cea1d5eff49c136a
'http://archive.ubuntu.com/ubuntu/pool/main/p/pam/pam_1.5.3-5ubuntu5.7.debian.tar.xz' pam_1.5.3-5ubuntu5.7.debian.tar.xz 207384 SHA512:cd1992708e99ac0a2fc64ae65f0d8dfb87a97c3d70dd321a53da5277f3b15de7257ef4a5a573e00c91ecc11f4960393a3b097d39543be69953d2f931d7951eb5
'http://archive.ubuntu.com/ubuntu/pool/main/p/pam/pam_1.5.3-5ubuntu5.7.dsc' pam_1.5.3-5ubuntu5.7.dsc 2772 SHA512:41262a6c1dcbda1e6946258d069e4231516ab1effabf246ed69aab8f9468961afc9c1abaa09b30ac7e5188137acea1cabf5b35af735a8e36ce5aabbe5c1784ff
```

### `dpkg` source package: `pcre2=10.42-4ubuntu2.2`

Binary Packages:

- `libpcre2-8-0:amd64=10.42-4ubuntu2.2`

Licenses: (parsed from: `/usr/share/doc/libpcre2-8-0/copyright`)

- `BSD-2-clause`
- `BSD-3-clause`
- `BSD-3-clause-Cambridge with BINARY LIBRARY-LIKE PACKAGES exception`
- `X11`
- `public-domain`

Source:

```console
$ apt-get source -qq --print-uris pcre2=10.42-4ubuntu2.2
'http://archive.ubuntu.com/ubuntu/pool/main/p/pcre2/pcre2_10.42.orig.tar.gz' pcre2_10.42.orig.tar.gz 2397194 SHA512:a3db6c5c620775838819be616652e73ce00f5ef5c1f49f559ff3efb51a119d02f01254c5901c1f7d0c47c0ddfcf4313e38d6ca32c35381b8f87f36896d10e6f7
'http://archive.ubuntu.com/ubuntu/pool/main/p/pcre2/pcre2_10.42-4ubuntu2.2.diff.gz' pcre2_10.42-4ubuntu2.2.diff.gz 16312 SHA512:44f6cead68733bb5bde33d35d1fd08ff2e124af22cd5a42cb7fba53a34bc488c1cd9eee29c48958d08ac9b2c4db0cecb26f3b4b3f6eff1cab00b1a148488e2a9
'http://archive.ubuntu.com/ubuntu/pool/main/p/pcre2/pcre2_10.42-4ubuntu2.2.dsc' pcre2_10.42-4ubuntu2.2.dsc 2317 SHA512:7755bae9f52a617174be3be837d2f12409eba2658cf5f0a5cc7a01c17158131e06e1a72a50915f68a67109f6783e2dbd66b9e88df0877c0c238a9d2ee304afe0
```

### `dpkg` source package: `pdfminer=20221105+dfsg-1`

Binary Packages:

- `python3-pdfminer=20221105+dfsg-1`

Licenses: (parsed from: `/usr/share/doc/python3-pdfminer/copyright`)

- `BSD-Adobe`
- `Expat`
- `other-1`
- `other-2`
- `public-domain`

Source:

```console
$ apt-get source -qq --print-uris pdfminer=20221105+dfsg-1
'http://archive.ubuntu.com/ubuntu/pool/universe/p/pdfminer/pdfminer_20221105%2bdfsg-1.dsc' pdfminer_20221105+dfsg-1.dsc 2370 SHA512:e7889c905886a0abcda671edf030b4232b189df25771a1deaa0a90b8921e68b5a2fecef1e641b83821111466e39cf8549e8b52e19831027e121771ef6e96a228
'http://archive.ubuntu.com/ubuntu/pool/universe/p/pdfminer/pdfminer_20221105%2bdfsg.orig.tar.xz' pdfminer_20221105+dfsg.orig.tar.xz 5701720 SHA512:41d7f4d69cc3465ccf79787148d9b94f129c0e40427ccf5a6a5e7de0f029195c399471705097309a5b6520f041b8a6cc6a37ddcde85fae23f4a119e7bdcd4273
'http://archive.ubuntu.com/ubuntu/pool/universe/p/pdfminer/pdfminer_20221105%2bdfsg-1.debian.tar.xz' pdfminer_20221105+dfsg-1.debian.tar.xz 12096 SHA512:72b1ed39e7864b2bdf1c12b15026890c115b045efa60bef0cf46934e3d7d61148c6576b7f47cdabca6136108fcb2488b572b83746ee61adbff6734e745051b23
```

### `dpkg` source package: `perl=5.38.2-3.2ubuntu0.7`

Binary Packages:

- `libperl5.38t64:amd64=5.38.2-3.2ubuntu0.7`
- `perl=5.38.2-3.2ubuntu0.7`
- `perl-base=5.38.2-3.2ubuntu0.7`
- `perl-modules-5.38=5.38.2-3.2ubuntu0.7`

Licenses: (parsed from: `/usr/share/doc/libperl5.38t64/copyright`, `/usr/share/doc/perl/copyright`, `/usr/share/doc/perl-base/copyright`, `/usr/share/doc/perl-modules-5.38/copyright`)

- `Artistic`
- `Artistic,`
- `Artistic-2`
- `Artistic-dist`
- `BSD-3-clause`
- `BSD-3-clause-GENERIC`
- `BSD-3-clause-with-weird-numbering`
- `BSD-4-clause-POWERDOG`
- `BZIP`
- `CC0-1.0`
- `DONT-CHANGE-THE-GPL`
- `Expat`
- `FSFAP`
- `GPL-1`
- `GPL-1+`
- `GPL-2`
- `GPL-2+`
- `GPL-3+-WITH-BISON-EXCEPTION`
- `LGPL-2.1`
- `REGCOMP`
- `REGCOMP,`
- `SDBM-PUBLIC-DOMAIN`
- `TEXT-TABS`
- `Unicode`
- `ZLIB`

Source:

```console
$ apt-get source -qq --print-uris perl=5.38.2-3.2ubuntu0.7
'http://archive.ubuntu.com/ubuntu/pool/main/p/perl/perl_5.38.2.orig-regen-configure.tar.xz' perl_5.38.2.orig-regen-configure.tar.xz 418808 SHA512:c4ea40ce9eda247c2ced678a75bdbd8bc292baee5ec3490cb00b1947277e1e0e9e5160d108676380efff13d4f1304f0c8d4eaa2c7e66e543ecd57e513075cb8c
'http://archive.ubuntu.com/ubuntu/pool/main/p/perl/perl_5.38.2.orig.tar.xz' perl_5.38.2.orig.tar.xz 13679524 SHA512:0ca51e447c7a18639627c281a1c7ae6662c773745ea3c86bede46336d5514ecc97ded2c61166e1ac15635581489dc596368907aa3a775b34db225b76d7402d10
'http://archive.ubuntu.com/ubuntu/pool/main/p/perl/perl_5.38.2-3.2ubuntu0.7.debian.tar.xz' perl_5.38.2-3.2ubuntu0.7.debian.tar.xz 185768 SHA512:95f17f7acaca06b0b7091a39bf6c904d90c114a89f2c0df4dda2faeab66901e152de6e7ca57daeb7aed2beb9dd1f15eccb929c4193e2a53038ad7d9a144d0280
'http://archive.ubuntu.com/ubuntu/pool/main/p/perl/perl_5.38.2-3.2ubuntu0.7.dsc' perl_5.38.2-3.2ubuntu0.7.dsc 3065 SHA512:ecad888e2279e5f3d3efefd65bbb37b464396fec19ab5cf86f33bbd6f70dcd4c4dc4b01fe710f16cd91c7bb017afcbfa90beb12fba6d280a7b645554355b3954
```

### `dpkg` source package: `pillow=10.2.0-1ubuntu1.5`

Binary Packages:

- `python3-pil:amd64=10.2.0-1ubuntu1.5`

**WARNING:** unable to detect licenses! (package likely not compliant with DEP-5)  
If source is available (seen below), check the contents of `debian/copyright` within it.


Source:

```console
$ apt-get source -qq --print-uris pillow=10.2.0-1ubuntu1.5
'http://archive.ubuntu.com/ubuntu/pool/main/p/pillow/pillow_10.2.0.orig.tar.xz' pillow_10.2.0.orig.tar.xz 36611452 SHA512:3da711c26508b4c1c046d9ece30e26a4526d2e2b0afca05cef59852567f3c333524b76e71e985258f3591e0e7e7b0ed27e34d7f5a0292e89f91ead30de84743c
'http://archive.ubuntu.com/ubuntu/pool/main/p/pillow/pillow_10.2.0-1ubuntu1.5.debian.tar.xz' pillow_10.2.0-1ubuntu1.5.debian.tar.xz 45432 SHA512:71b80eec316adc888de2d2ee7c22201f97b82a1768304b70f33728098d1dcc9d298fb3e2d6585a21646ee180920cbecba13be50ef2690ea07811e34177c36880
'http://archive.ubuntu.com/ubuntu/pool/main/p/pillow/pillow_10.2.0-1ubuntu1.5.dsc' pillow_10.2.0-1ubuntu1.5.dsc 2410 SHA512:23c2c0ddcbb97cad533e0e32eee6ac37ca2805230868262045573e58390a1191b9ec9522d1d869ac1ef0db22491b33d80e1f9e13cb5200399efe8ce98b989df1
```

### `dpkg` source package: `pinentry=1.2.1-3ubuntu5`

Binary Packages:

- `pinentry-curses=1.2.1-3ubuntu5`

Licenses: (parsed from: `/usr/share/doc/pinentry-curses/copyright`)

- `GPL-2`
- `GPL-2+`
- `LGPL-3`
- `LGPL-3+`
- `X11`

Source:

```console
$ apt-get source -qq --print-uris pinentry=1.2.1-3ubuntu5
'http://archive.ubuntu.com/ubuntu/pool/main/p/pinentry/pinentry_1.2.1-3ubuntu5.dsc' pinentry_1.2.1-3ubuntu5.dsc 3322 SHA512:86814cb072f65755573416f567476616d001aefa000362e84b751c85ed42b02297391fc67d7dfabcfd70d7e953e0b9d95b63d98222f8ea79aec527da37fc0c15
'http://archive.ubuntu.com/ubuntu/pool/main/p/pinentry/pinentry_1.2.1.orig.tar.bz2' pinentry_1.2.1.orig.tar.bz2 547698 SHA512:a665315628f4dcf07e16a22db3f3be15d7e7e93b3deec0546c7275b71b0e3bd65535a08af5e12d6339fd6595132df86529401d9d12bd17c428a3466e8dfafab6
'http://archive.ubuntu.com/ubuntu/pool/main/p/pinentry/pinentry_1.2.1.orig.tar.bz2.asc' pinentry_1.2.1.orig.tar.bz2.asc 390 SHA512:60b63b7fe2d6793840be55635f9a704cd42eda69ccaea2453d47b5f7a5198d313b8f23555972584f7f087fd5d0fc2a379bfc5f7512f325b018cc5c3e2e54a47e
'http://archive.ubuntu.com/ubuntu/pool/main/p/pinentry/pinentry_1.2.1-3ubuntu5.debian.tar.xz' pinentry_1.2.1-3ubuntu5.debian.tar.xz 19244 SHA512:7d4a8fe8920f1d6ef656ab485e2625bc646c5726ba18f91eedb3f4c95241680f2169b80791355e34a707bbebdb0de9986e264f2d8f36848e48a8300fc8497481
```

### `dpkg` source package: `pixman=0.42.2-1build1`

Binary Packages:

- `libpixman-1-0:amd64=0.42.2-1build1`

**WARNING:** unable to detect licenses! (package likely not compliant with DEP-5)  
If source is available (seen below), check the contents of `debian/copyright` within it.


Source:

```console
$ apt-get source -qq --print-uris pixman=0.42.2-1build1
'http://archive.ubuntu.com/ubuntu/pool/main/p/pixman/pixman_0.42.2-1build1.dsc' pixman_0.42.2-1build1.dsc 2153 SHA512:433d3a48159ab6d981bc4a6c40abfb7cef8aa6ca7c893420042d071e1c236ad78471df956ac83d2e88df25e107b36b3ce808fa97bc701178804d452523ba0826
'http://archive.ubuntu.com/ubuntu/pool/main/p/pixman/pixman_0.42.2.orig.tar.gz' pixman_0.42.2.orig.tar.gz 959669 SHA512:0a4e327aef89c25f8cb474fbd01de834fd2a1b13fdf7db11ab72072082e45881cd16060673b59d02054b1711ae69c6e2395f6ae9214225ee7153939efcd2fa5d
'http://archive.ubuntu.com/ubuntu/pool/main/p/pixman/pixman_0.42.2-1build1.diff.gz' pixman_0.42.2-1build1.diff.gz 327276 SHA512:a07846ba47b3f3407e43aefee37efe6265445a8c1e81589a715f175e426ed2a75822cce7545ac94bb368c3eecaaa2ccd7b0c7944aba9b51f0e939403b2f57d1e
```

### `dpkg` source package: `platformdirs=4.2.0-1`

Binary Packages:

- `python3-platformdirs=4.2.0-1`

Licenses: (parsed from: `/usr/share/doc/python3-platformdirs/copyright`)

- `Expat`

Source:

```console
$ apt-get source -qq --print-uris platformdirs=4.2.0-1
'http://archive.ubuntu.com/ubuntu/pool/main/p/platformdirs/platformdirs_4.2.0-1.dsc' platformdirs_4.2.0-1.dsc 1701 SHA512:8afccfb25924c31f9346bea44b9bbc01c68bb78602e1d09afe784292fac1e0541f9f487d0d10f7565ab6e44da2e308483fa3f9ec0f61166c7cdb695996d5608e
'http://archive.ubuntu.com/ubuntu/pool/main/p/platformdirs/platformdirs_4.2.0.orig.tar.gz' platformdirs_4.2.0.orig.tar.gz 20055 SHA512:615742163cc4eb0ee97c4dba069d59a08e0056e05a3fbeab32dcab854ed56976e8707dd70afd65dbd0732bf1ad1a42c565fb3d980b7b668aa2cdecc5cc1de4f0
'http://archive.ubuntu.com/ubuntu/pool/main/p/platformdirs/platformdirs_4.2.0-1.debian.tar.xz' platformdirs_4.2.0-1.debian.tar.xz 4072 SHA512:59247e679325e263c52dafc64b431807d779ff90f5251ab6b025b620cd429b2206b8699ae1bf50685d099c3f89433d1eafc0f752a3e238471a33d42f4be1c0e1
```

### `dpkg` source package: `polib=1.1.1-1`

Binary Packages:

- `python3-polib=1.1.1-1`

Licenses: (parsed from: `/usr/share/doc/python3-polib/copyright`)

- `Expat`

Source:

```console
$ apt-get source -qq --print-uris polib=1.1.1-1
'http://archive.ubuntu.com/ubuntu/pool/universe/p/polib/polib_1.1.1-1.dsc' polib_1.1.1-1.dsc 2049 SHA512:6d51c53f5d7a2ad4dcea4ee0b8b3a4a5747b9542e5bb07d3cabe2767487bafd71f1504f27ada8425957cf0769b9e34e2ba79e0dc8ff284e232e758bd38f5b91d
'http://archive.ubuntu.com/ubuntu/pool/universe/p/polib/polib_1.1.1.orig.tar.gz' polib_1.1.1.orig.tar.gz 154644 SHA512:38de5fbdbc9ef879a4d55b9fe4f86a3aca3fb90dbb671745bd2b126be443598b8b18fe53afd116c3a4d3efc7a42b5ed05d75569bb5b2ef0bd2ced6e13eda95ad
'http://archive.ubuntu.com/ubuntu/pool/universe/p/polib/polib_1.1.1-1.debian.tar.xz' polib_1.1.1-1.debian.tar.xz 4592 SHA512:d3f45b5e76ee03bf707b537f6e59d90d824498de415ebf04b42817d680c482fa7febae9156c88438b825528deac7af54ab9f559dfad802909e45ee352d227c74
```

### `dpkg` source package: `postgresql-19=19.0-2.pgdg24.04+1`

Binary Packages:

- `libpq5:amd64=19.0-2.pgdg24.04+1`
- `postgresql-client-19=19.0-2.pgdg24.04+1`

Licenses: (parsed from: `/usr/share/doc/libpq5/copyright`, `/usr/share/doc/postgresql-client-19/copyright`)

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

**WARNING:** unable to find source (`apt-get source` failed or returned no results)!  
This is *usually* due to a new package version being released and the old version being removed.


### `dpkg` source package: `postgresql-common=297.pgdg24.04+1`

Binary Packages:

- `postgresql-client=19+297.pgdg24.04+1`
- `postgresql-client-common=297.pgdg24.04+1`

Licenses: (parsed from: `/usr/share/doc/postgresql-client/copyright`, `/usr/share/doc/postgresql-client-common/copyright`)

- `GPL-2`
- `GPL-2+`

**WARNING:** unable to find source (`apt-get source` failed or returned no results)!  
This is *usually* due to a new package version being released and the old version being removed.


### `dpkg` source package: `procps=2:4.0.4-4ubuntu3.3`

Binary Packages:

- `libproc2-0:amd64=2:4.0.4-4ubuntu3.3`
- `procps=2:4.0.4-4ubuntu3.3`

Licenses: (parsed from: `/usr/share/doc/libproc2-0/copyright`, `/usr/share/doc/procps/copyright`)

- `GPL-2`
- `GPL-2.0+`
- `LGPL-2`
- `LGPL-2.0+`
- `LGPL-2.1`
- `LGPL-2.1+`

Source:

```console
$ apt-get source -qq --print-uris procps=2:4.0.4-4ubuntu3.3
'http://archive.ubuntu.com/ubuntu/pool/main/p/procps/procps_4.0.4.orig.tar.xz' procps_4.0.4.orig.tar.xz 1401540 SHA512:94375544e2422fefc23d7634063c49ef1be62394c46039444f85e6d2e87e45cfadc33accba5ca43c96897b4295bfb0f88d55a30204598ddb26ef66f0420cefb4
'http://archive.ubuntu.com/ubuntu/pool/main/p/procps/procps_4.0.4-4ubuntu3.3.debian.tar.xz' procps_4.0.4-4ubuntu3.3.debian.tar.xz 39588 SHA512:36551ed9f1019c347d7a136096787195a3e1136c4f6288479e6ce4861385e108ef32200393e0fc0d3231a5655c78df46e8bb8a3845ec354db3a83f655a875800
'http://archive.ubuntu.com/ubuntu/pool/main/p/procps/procps_4.0.4-4ubuntu3.3.dsc' procps_4.0.4-4ubuntu3.3.dsc 2280 SHA512:7d48920025b9ea42c9aab24456f490b1c9813a8d52fa95fc71964084a35c0b5bd225dbdd90ca0dac0e265ea362d40a8c190b2698993bfa402e2e82cc4873ac92
```

### `dpkg` source package: `psycopg2=2.9.9-1build1`

Binary Packages:

- `python3-psycopg2=2.9.9-1build1`

Licenses: (parsed from: `/usr/share/doc/python3-psycopg2/copyright`)

- `LGPL-3`

Source:

```console
$ apt-get source -qq --print-uris psycopg2=2.9.9-1build1
'http://archive.ubuntu.com/ubuntu/pool/main/p/psycopg2/psycopg2_2.9.9-1build1.dsc' psycopg2_2.9.9-1build1.dsc 2424 SHA512:85275a471990a5a4ec339df1ecd28bc7a3d63c4b21e5cb1b71c0a2109539f4a16a3dfc9a213856d3cf3e785213cc87641e44aba042f389dad1f26c9fc84310b1
'http://archive.ubuntu.com/ubuntu/pool/main/p/psycopg2/psycopg2_2.9.9.orig.tar.gz' psycopg2_2.9.9.orig.tar.gz 385440 SHA512:99053cb40a2931453ff739643f0cbe798ec68d68d9745f276074a95e8bd3d9ae1c161e147c76a8ee0092b477495b8d5dfd3a86bda1cf869e85f73dbbf4d820bf
'http://archive.ubuntu.com/ubuntu/pool/main/p/psycopg2/psycopg2_2.9.9-1build1.debian.tar.xz' psycopg2_2.9.9-1build1.debian.tar.xz 16360 SHA512:551db588b98540e6a5d0a4e879d86a43c72d201c7bfa97d034d3a734aa902d5ff248240f117825a69778a082bb18d40549f9105e2b140dcb2c79b4b26769ea2e
```

### `dpkg` source package: `pyasn1=0.4.8-4ubuntu0.4`

Binary Packages:

- `python3-pyasn1=0.4.8-4ubuntu0.4`

Licenses: (parsed from: `/usr/share/doc/python3-pyasn1/copyright`)

- `BSD-2-clause`
- `GPL-2`
- `GPL-2+`

Source:

```console
$ apt-get source -qq --print-uris pyasn1=0.4.8-4ubuntu0.4
'http://archive.ubuntu.com/ubuntu/pool/main/p/pyasn1/pyasn1_0.4.8.orig.tar.gz' pyasn1_0.4.8.orig.tar.gz 146820 SHA512:e64e70b325c8067f87ace7c0673149e82fe564aa4b0fa146d29b43cb588ecd6e81b1b82803b8cfa7a17d3d0489b6d88b4af5afb3aa0052bf92e8a1769fe8f7b0
'http://archive.ubuntu.com/ubuntu/pool/main/p/pyasn1/pyasn1_0.4.8-4ubuntu0.4.debian.tar.xz' pyasn1_0.4.8-4ubuntu0.4.debian.tar.xz 15384 SHA512:8c1b24dffbd153149dab06091cb959b126b9bbb92e3e067dabeafc5e6f28a29a56f8b54cadbe5f98d4358ae69ed7b38b4d42309629ca68b8b44f677f47935a59
'http://archive.ubuntu.com/ubuntu/pool/main/p/pyasn1/pyasn1_0.4.8-4ubuntu0.4.dsc' pyasn1_0.4.8-4ubuntu0.4.dsc 2327 SHA512:4bcf7dbbe8896ade374c778417096f7e48c7db8b231afc610ab6304552d1ddcf544d690a1255619b9f79e8d6b06ddbca7a975e83544cde2be58c9c477f567925
```

### `dpkg` source package: `pycairo=1.25.1-2build2`

Binary Packages:

- `python3-cairo=1.25.1-2build2`

Licenses: (parsed from: `/usr/share/doc/python3-cairo/copyright`)

- `LGPL-2.1`

Source:

```console
$ apt-get source -qq --print-uris pycairo=1.25.1-2build2
'http://archive.ubuntu.com/ubuntu/pool/main/p/pycairo/pycairo_1.25.1-2build2.dsc' pycairo_1.25.1-2build2.dsc 2414 SHA512:3e992bf79f639137c22e8213b7103228c7df192d096cb12c5c2e144cf1e45cd035b63e1d5484739875c63921f20e64bf574eeec9f006c2e216a1289ffab66530
'http://archive.ubuntu.com/ubuntu/pool/main/p/pycairo/pycairo_1.25.1.orig.tar.gz' pycairo_1.25.1.orig.tar.gz 663966 SHA512:11be5e82bbf372cc457c1078b21d326128572a0c54d6d5be55ea999b0a4f690c2275bcbb360bd3a64f72e8d0b8721df6fc289e1bc955879fa491422ea3352b6a
'http://archive.ubuntu.com/ubuntu/pool/main/p/pycairo/pycairo_1.25.1-2build2.debian.tar.xz' pycairo_1.25.1-2build2.debian.tar.xz 15704 SHA512:071e33c77d71672ec7f860d42bcb6c0a1fbe26bb759ec54cb66e4d56c2f623782d096dc3bf2a0ad8a889847932f8b9745c838fcd75f21404ce486d9c59633467
```

### `dpkg` source package: `pyopenssl=23.2.0-1ubuntu0.1`

Binary Packages:

- `python3-openssl=23.2.0-1ubuntu0.1`

Licenses: (parsed from: `/usr/share/doc/python3-openssl/copyright`)

- `Apache-2.0`

Source:

```console
$ apt-get source -qq --print-uris pyopenssl=23.2.0-1ubuntu0.1
'http://archive.ubuntu.com/ubuntu/pool/main/p/pyopenssl/pyopenssl_23.2.0.orig.tar.xz' pyopenssl_23.2.0.orig.tar.xz 148456 SHA512:64d6551ce9e2bd5b229d5daa4983aa1ceab22edadde8546ec7e1db70b095d86f09d7e02ee6aa33f95fb222ae96f941a4de9d8352e811c6975da95115e0302635
'http://archive.ubuntu.com/ubuntu/pool/main/p/pyopenssl/pyopenssl_23.2.0-1ubuntu0.1.debian.tar.xz' pyopenssl_23.2.0-1ubuntu0.1.debian.tar.xz 11824 SHA512:d3e3f1b4b2e337a10a568985ae527813e80ca9e0b60b26df8879e866b3699a13608f1c22cc3e754892f06c9b7df8f65afa149a575a8efd6cd3abd40bf3630513
'http://archive.ubuntu.com/ubuntu/pool/main/p/pyopenssl/pyopenssl_23.2.0-1ubuntu0.1.dsc' pyopenssl_23.2.0-1ubuntu0.1.dsc 2364 SHA512:010be942feed46b26a0f79c48b76c8672b3f6af1c52b31fcf9ccd137ae37c1bf514ab9f5c33b2b0bbe8b385cd31fe80dab6f1fd610c2ddbf5edcd7c1ef134986
```

### `dpkg` source package: `pypdf=4.0.2-1`

Binary Packages:

- `python3-pypdf=4.0.2-1`

Licenses: (parsed from: `/usr/share/doc/python3-pypdf/copyright`)

- `BSD-3-clause`

Source:

```console
$ apt-get source -qq --print-uris pypdf=4.0.2-1
'http://archive.ubuntu.com/ubuntu/pool/universe/p/pypdf/pypdf_4.0.2-1.dsc' pypdf_4.0.2-1.dsc 2231 SHA512:8aa08d945db71c54b9e9d2cd79e539dee1269431fe9322410b046b8c3b1b5cf05788097d9731a491612771b1a8e4e84051df1e3319a80504d40d9f04c8b4b60a
'http://archive.ubuntu.com/ubuntu/pool/universe/p/pypdf/pypdf_4.0.2.orig.tar.xz' pypdf_4.0.2.orig.tar.xz 6798016 SHA512:092b89027801be4869a030c60d1464f860524a32a7647c0e0f4c36c57b10d36fb3e4ae7a0622c3971b37b5be14f88b8cba3c5a02c516955f35e9b719dc91ccf8
'http://archive.ubuntu.com/ubuntu/pool/universe/p/pypdf/pypdf_4.0.2-1.debian.tar.xz' pypdf_4.0.2-1.debian.tar.xz 8400 SHA512:11a371f135e2c88fff43f1f1525f49fa1f7b00ff3d16bdcb4521d380d315016a29e8c0f889a65cb95650679e81d71734890a76261df1cd39c017c61b14ce66ed
```

### `dpkg` source package: `pypng=0.20231004.0-2`

Binary Packages:

- `python3-png=0.20231004.0-2`

Licenses: (parsed from: `/usr/share/doc/python3-png/copyright`)

- `MIT`

Source:

```console
$ apt-get source -qq --print-uris pypng=0.20231004.0-2
'http://archive.ubuntu.com/ubuntu/pool/universe/p/pypng/pypng_0.20231004.0-2.dsc' pypng_0.20231004.0-2.dsc 1942 SHA512:90874851b6fae9424448a9727325df263058ba325f48dafe6301a5b2fbf65251348de0ae5429e516cfee5ee2f39f0c4082f8d5769ddfa94f8408822e61896d9b
'http://archive.ubuntu.com/ubuntu/pool/universe/p/pypng/pypng_0.20231004.0.orig.tar.xz' pypng_0.20231004.0.orig.tar.xz 101944 SHA512:a055234564e0dd24a99a2348673685c5e50ea052f8d2c1eeedce8d40c6c3b916614ef23552d530129e43c383d62d3febbc9af1e9792032fd634e8b1f42ba7cc4
'http://archive.ubuntu.com/ubuntu/pool/universe/p/pypng/pypng_0.20231004.0-2.debian.tar.xz' pypng_0.20231004.0-2.debian.tar.xz 3668 SHA512:f30881bffca73fe3962234883fc2a46b5e5df414fa47d17d288590f92bd0c1aa2390fffdce13312a96e04a2e758a6dc79fc3d8039b0818f3c444ee6ff6a2eac7
```

### `dpkg` source package: `pyserial=3.5-2`

Binary Packages:

- `python3-serial=3.5-2`

**WARNING:** unable to detect licenses! (package likely not compliant with DEP-5)  
If source is available (seen below), check the contents of `debian/copyright` within it.


Source:

```console
$ apt-get source -qq --print-uris pyserial=3.5-2
'http://archive.ubuntu.com/ubuntu/pool/main/p/pyserial/pyserial_3.5-2.dsc' pyserial_3.5-2.dsc 1793 SHA512:33c63fbcab51ecae598124e674103a8cd076ed4e8b4c5b2a2e1cf77a752f5997f96a77716ede25fbafae632865e122b01ff228e3cee15371dea484cac84e7cc0
'http://archive.ubuntu.com/ubuntu/pool/main/p/pyserial/pyserial_3.5.orig.tar.gz' pyserial_3.5.orig.tar.gz 159125 SHA512:c8df5e50d952d5a6dcf1d9253a6ba953e9763c545a867da66c22c90dfa015aba0194f2a8f29a229d0a5f4dc8bfeeaaab8bcfda4066ed78a18b151bc05e6ae327
'http://archive.ubuntu.com/ubuntu/pool/main/p/pyserial/pyserial_3.5-2.debian.tar.xz' pyserial_3.5-2.debian.tar.xz 4848 SHA512:ffc70f9435d1312199e1f3e5fd4808e670f25d1146831a80703978307d9d48ed6838ff31626dd0ec6e8ce01950a92a2c5caf3c2543d14f170e5826f3e1fd144b
```

### `dpkg` source package: `python-attrs=23.2.0-2`

Binary Packages:

- `python3-attr=23.2.0-2`

Licenses: (parsed from: `/usr/share/doc/python3-attr/copyright`)

- `Expat`

Source:

```console
$ apt-get source -qq --print-uris python-attrs=23.2.0-2
'http://archive.ubuntu.com/ubuntu/pool/main/p/python-attrs/python-attrs_23.2.0-2.dsc' python-attrs_23.2.0-2.dsc 2403 SHA512:5dcc1abc871808161dfbaca4561b60e74dc39d39b1f9287b47899e1f337985a211127b165a1b1ef77500b2913b80edbff4b7a353a165b059bfc0577ee9532d5c
'http://archive.ubuntu.com/ubuntu/pool/main/p/python-attrs/python-attrs_23.2.0.orig.tar.gz' python-attrs_23.2.0.orig.tar.gz 778916 SHA512:1797760e80987908bd56649b93c8d29760404f81a0ea88817fc1c2ce013d64f842e59f04639fda96e21d151a72d53ad796ea5ec7c87b39a7fcf2ec2c2cbf9bc6
'http://archive.ubuntu.com/ubuntu/pool/main/p/python-attrs/python-attrs_23.2.0-2.debian.tar.xz' python-attrs_23.2.0-2.debian.tar.xz 6328 SHA512:14c9c145f53edc76e937a654f5f156d4796d7a5ce509aa05d40237bcda8a0c8b35d9a240476e8f62530c7c1fa3461dac4b87e5412814c920764bf7d2fa45c8b2
```

### `dpkg` source package: `python-babel=2.10.3-3build1`

Binary Packages:

- `python-babel-localedata=2.10.3-3build1`
- `python3-babel=2.10.3-3build1`

Licenses: (parsed from: `/usr/share/doc/python-babel-localedata/copyright`, `/usr/share/doc/python3-babel/copyright`)

- `BSD-3-clause`
- `GPL-2`
- `GPL-2+`

Source:

```console
$ apt-get source -qq --print-uris python-babel=2.10.3-3build1
'http://archive.ubuntu.com/ubuntu/pool/main/p/python-babel/python-babel_2.10.3-3build1.dsc' python-babel_2.10.3-3build1.dsc 2339 SHA512:998347c3b15fc712be94770592b4799a9f7e47731b8cc4d472340acf14b0b7f68e5f1b69b800ca065846b6fc3cfa1b90e1b2e91373c07368419fbcc3e58fd8f0
'http://archive.ubuntu.com/ubuntu/pool/main/p/python-babel/python-babel_2.10.3.orig.tar.gz' python-babel_2.10.3.orig.tar.gz 274377 SHA512:81374fd12c37ce7a5837b3a9e0dc4388f983cbe709069024c6ca74c453ba2a7b32e4bb3c37681e768a3c5c748ffaea23fc80761bb8e96b325caced313e6701f5
'http://archive.ubuntu.com/ubuntu/pool/main/p/python-babel/python-babel_2.10.3-3build1.debian.tar.xz' python-babel_2.10.3-3build1.debian.tar.xz 11328 SHA512:0dab99706e2ec3c93b2a0cb971a4102a80910a4b30d4a2381f614cb89cd9cb4154a4ae79b7900eb0a56cdb5c613519352bc9492b0d474b8aa37a1bc99844fcc4
```

### `dpkg` source package: `python-certifi=2023.11.17-1`

Binary Packages:

- `python3-certifi=2023.11.17-1`

Licenses: (parsed from: `/usr/share/doc/python3-certifi/copyright`)

- `GPL-2`
- `MPL-2`

Source:

```console
$ apt-get source -qq --print-uris python-certifi=2023.11.17-1
'http://archive.ubuntu.com/ubuntu/pool/main/p/python-certifi/python-certifi_2023.11.17-1.dsc' python-certifi_2023.11.17-1.dsc 1657 SHA512:b71b02cb3463a91a3dd669c5b246125248d1a498b01b0e4767498c3665019244e08f4382dd4f08252c5132191b189a9574736ebd3dfc5fc7c61008842c513bf6
'http://archive.ubuntu.com/ubuntu/pool/main/p/python-certifi/python-certifi_2023.11.17.orig.tar.xz' python-certifi_2023.11.17.orig.tar.xz 149376 SHA512:92206c26672cb2eb949b6e02fd9fc8a3e22d0646dae9bad51ad8400d961dc5f6b87e2c0931d1c856257a72c4a08adf04210921428f43e0feed658daea8f468c9
'http://archive.ubuntu.com/ubuntu/pool/main/p/python-certifi/python-certifi_2023.11.17-1.debian.tar.xz' python-certifi_2023.11.17-1.debian.tar.xz 9040 SHA512:3ef6fad752d9fc68dfe17a4d874c1f1db058da16d8491658b92938d07820a5e99495eb993e0969a7912b2a573e08cefaaf28b0b1c133a30fe866dbb99354dcdf
```

### `dpkg` source package: `python-cffi=1.16.0-2build1`

Binary Packages:

- `python3-cffi-backend:amd64=1.16.0-2build1`

Licenses: (parsed from: `/usr/share/doc/python3-cffi-backend/copyright`)

- `Expat`

Source:

```console
$ apt-get source -qq --print-uris python-cffi=1.16.0-2build1
'http://archive.ubuntu.com/ubuntu/pool/main/p/python-cffi/python-cffi_1.16.0-2build1.dsc' python-cffi_1.16.0-2build1.dsc 2643 SHA512:d27297bfa195aff69ba46f3a7d2378173c8f8845c7c1bb78653a5d84b38292d81de5b94c20aae34ab068a7a1ed9b9e724c386eb47b1f8c62779a37c141f86a1c
'http://archive.ubuntu.com/ubuntu/pool/main/p/python-cffi/python-cffi_1.16.0.orig.tar.gz' python-cffi_1.16.0.orig.tar.gz 512873 SHA512:fd2588115092202aa9289c9d4e0a0b3e264b5e9ec1dc192950f31aeb412fd9f9d4e5c96a3f9c6762987b58ccc1e229f2012ddda89211797104df672d8ed51152
'http://archive.ubuntu.com/ubuntu/pool/main/p/python-cffi/python-cffi_1.16.0-2build1.debian.tar.xz' python-cffi_1.16.0-2build1.debian.tar.xz 8376 SHA512:bf996ea44fadea67b7be630135f6955bc832a4d3a5a4ac1ef56b94e98d6c4fbe8254a77f5312e407c953fbf5e952c02943ce6a9cc62826a33fb119cc23ccf85c
```

### `dpkg` source package: `python-charset-normalizer=3.3.2-1`

Binary Packages:

- `python3-charset-normalizer=3.3.2-1`

Licenses: (parsed from: `/usr/share/doc/python3-charset-normalizer/copyright`)

- `CC-BY-SA-3.0`
- `Expat`
- `PUBLIC-DOMAIN`

Source:

```console
$ apt-get source -qq --print-uris python-charset-normalizer=3.3.2-1
'http://archive.ubuntu.com/ubuntu/pool/universe/p/python-charset-normalizer/python-charset-normalizer_3.3.2-1.dsc' python-charset-normalizer_3.3.2-1.dsc 2501 SHA512:54c34d2d4895678ef0dd4b5c6b2a0fc3a0ba393699bf4633cf3857e4d72edeb2993b1eb66410260a4e9445109e5682d47ad0c6f964f09720e109b030fc74db49
'http://archive.ubuntu.com/ubuntu/pool/universe/p/python-charset-normalizer/python-charset-normalizer_3.3.2.orig.tar.gz' python-charset-normalizer_3.3.2.orig.tar.gz 94885 SHA512:0406fa3821599b07ee15fe9323857aeebde81d72ab2ae38d7e1a0f1e182a37ed8f1d590ee496f8c8de998250b80bfc9c28ca49997b3645b33917ba2a5baf011e
'http://archive.ubuntu.com/ubuntu/pool/universe/p/python-charset-normalizer/python-charset-normalizer_3.3.2-1.debian.tar.xz' python-charset-normalizer_3.3.2-1.debian.tar.xz 11048 SHA512:d6f2734b1ebe69b13bd32b3ae56682596babc1309e0403d0fc3a1d5fecb886692f96e8e17fe93c47e9378db9157c9e850290c71d7d4812a005fc94c2f4c211a1
```

### `dpkg` source package: `python-cryptography=41.0.7-4ubuntu0.4`

Binary Packages:

- `python3-cryptography=41.0.7-4ubuntu0.4`

Licenses: (parsed from: `/usr/share/doc/python3-cryptography/copyright`)

- `Apache`
- `Apache-2.0`
- `Expat`

Source:

```console
$ apt-get source -qq --print-uris python-cryptography=41.0.7-4ubuntu0.4
'http://archive.ubuntu.com/ubuntu/pool/main/p/python-cryptography/python-cryptography_41.0.7.orig.tar.gz' python-cryptography_41.0.7.orig.tar.gz 630892 SHA512:c678da6dfc02d84ca9a26bc42844da8ba356f5dc839fefa0b63636c99107b18415b5970d721b72075fc0f8aefc3785dbf143327ceb7f4ebd075df41291b63219
'http://archive.ubuntu.com/ubuntu/pool/main/p/python-cryptography/python-cryptography_41.0.7-4ubuntu0.4.debian.tar.xz' python-cryptography_41.0.7-4ubuntu0.4.debian.tar.xz 13648 SHA512:49815bdd8c8c9345e777bc2dcdb6b3c81773cad6aafb3536424ccc696ee633f46081ca88881d34fec68b76e29d1925d4a4f29a66331b041e38ee74cabfb0d0fb
'http://archive.ubuntu.com/ubuntu/pool/main/p/python-cryptography/python-cryptography_41.0.7-4ubuntu0.4.dsc' python-cryptography_41.0.7-4ubuntu0.4.dsc 3363 SHA512:76eb71ffa12cca2beb0bf55a493544fb2ebfa2cafb0a37f51de480caf1d8e3191e6517071dd303aa36d7cb38d7cf9d43c63641bef1cb657c5883aa5f75c5d7a7
```

### `dpkg` source package: `python-dateutil=2.8.2-3ubuntu1`

Binary Packages:

- `python3-dateutil=2.8.2-3ubuntu1`

Licenses: (parsed from: `/usr/share/doc/python3-dateutil/copyright`)

- `BSD-3-clause`

Source:

```console
$ apt-get source -qq --print-uris python-dateutil=2.8.2-3ubuntu1
'http://archive.ubuntu.com/ubuntu/pool/main/p/python-dateutil/python-dateutil_2.8.2-3ubuntu1.dsc' python-dateutil_2.8.2-3ubuntu1.dsc 2219 SHA512:c897bbbc1c3636e3c121cce725cc429d4508b826cf0d3262bad0ac9e832bfe1422923cfad840da5285dfed202a0338ff4942a0b6decdb0839d8b074dce0d090d
'http://archive.ubuntu.com/ubuntu/pool/main/p/python-dateutil/python-dateutil_2.8.2.orig.tar.gz' python-dateutil_2.8.2.orig.tar.gz 357324 SHA512:6538858e4a3e2d1de1bf25b6d8b25e3a8d20bf60fb85e32d07ac491c90ce193e268bb5641371b8a79fb0f033a184bac9896b3bc643c1aca9ee9c6478286ac20c
'http://archive.ubuntu.com/ubuntu/pool/main/p/python-dateutil/python-dateutil_2.8.2-3ubuntu1.debian.tar.xz' python-dateutil_2.8.2-3ubuntu1.debian.tar.xz 12364 SHA512:de15d45c9651b4cd899e47b260f17f78cc3fd4f7399afc7b9d1af9cd18c38ea293c6846a72251d541d9ce0e6519d200d68aca614bd8030455032c2398291ad59
```

### `dpkg` source package: `python-docutils=0.20.1+dfsg-3`

Binary Packages:

- `docutils-common=0.20.1+dfsg-3`
- `python3-docutils=0.20.1+dfsg-3`

Licenses: (parsed from: `/usr/share/doc/docutils-common/copyright`, `/usr/share/doc/python3-docutils/copyright`)

- `BSD-2-clause`
- `BSD-3-clause`
- `Expat`
- `GPL-3`
- `GPL-3+`
- `Python-2.1.1`
- `public-domain`

Source:

```console
$ apt-get source -qq --print-uris python-docutils=0.20.1+dfsg-3
'http://archive.ubuntu.com/ubuntu/pool/main/p/python-docutils/python-docutils_0.20.1%2bdfsg-3.dsc' python-docutils_0.20.1+dfsg-3.dsc 2368 SHA512:5892d4e78236dd7c751a49a9e8cf8ab2a06a1765efd52880a2f224821bb76d7582bba935398dd863c8aec4991c3ccf0c1295423906c531e2975c143520f6634c
'http://archive.ubuntu.com/ubuntu/pool/main/p/python-docutils/python-docutils_0.20.1%2bdfsg.orig.tar.xz' python-docutils_0.20.1+dfsg.orig.tar.xz 1530488 SHA512:57db5d60f0e06d8b834765a86218b9767553dac95c3eeed8481943dfb4d67aecd3b54fe57cf606f781d5be1f5506095a22f5a5ff6d8990fc03c96a3bffc79971
'http://archive.ubuntu.com/ubuntu/pool/main/p/python-docutils/python-docutils_0.20.1%2bdfsg-3.debian.tar.xz' python-docutils_0.20.1+dfsg-3.debian.tar.xz 32684 SHA512:f9f160c2204b7ffa9d116ea4f5036c7c528c8cfb7dbf022c2f95684af11b66f8728102f6e53e59ae7dc17cd3e91f8380d0b145fa4f0f899ad5f361db047d8ee9
```

### `dpkg` source package: `python-et-xmlfile=1.0.1-2.1`

Binary Packages:

- `python3-et-xmlfile=1.0.1-2.1`

Licenses: (parsed from: `/usr/share/doc/python3-et-xmlfile/copyright`)

- `MIT`

Source:

```console
$ apt-get source -qq --print-uris python-et-xmlfile=1.0.1-2.1
'http://archive.ubuntu.com/ubuntu/pool/universe/p/python-et-xmlfile/python-et-xmlfile_1.0.1-2.1.dsc' python-et-xmlfile_1.0.1-2.1.dsc 2043 SHA512:24696ec35cfe61e3a450f26346dfb0343907845769882fcf214ea0bf5856cb50b9e05c8524e31938e90d97a9e5bc45e39a887281612dda685aaed1d96521a6c6
'http://archive.ubuntu.com/ubuntu/pool/universe/p/python-et-xmlfile/python-et-xmlfile_1.0.1.orig.tar.bz2' python-et-xmlfile_1.0.1.orig.tar.bz2 11560 SHA512:93ec9eaf5687e600dca562e26daa980f55d5be851ff40c255fc648878876311aaafb4673696e06a92fdcef0612039b8f0e735a6c362ebdfcaa9cc5e99ba22ec6
'http://archive.ubuntu.com/ubuntu/pool/universe/p/python-et-xmlfile/python-et-xmlfile_1.0.1-2.1.debian.tar.xz' python-et-xmlfile_1.0.1-2.1.debian.tar.xz 2032 SHA512:62411046139c17c77001279dd9bd84c8a0bfaca04c354965275ae0295220748cd13c133324b92a600d6a491f2440e5f0036beccb8df30b5dad4254b3868cde25
```

### `dpkg` source package: `python-geoip2=2.9.0+dfsg1-5`

Binary Packages:

- `python3-geoip2=2.9.0+dfsg1-5`

Licenses: (parsed from: `/usr/share/doc/python3-geoip2/copyright`)

- `Apache-2`
- `Apache-2.0`

Source:

```console
$ apt-get source -qq --print-uris python-geoip2=2.9.0+dfsg1-5
'http://archive.ubuntu.com/ubuntu/pool/main/p/python-geoip2/python-geoip2_2.9.0%2bdfsg1-5.dsc' python-geoip2_2.9.0+dfsg1-5.dsc 1818 SHA512:103e67cd8a5b1e07b238a66ff6d713b1a167ff0309d3a2b3c27da29d2400a6f6821ec19e49e1b763d03bb169ca3447596cee0b84527edefcb5e35e59fb707c3a
'http://archive.ubuntu.com/ubuntu/pool/main/p/python-geoip2/python-geoip2_2.9.0%2bdfsg1.orig.tar.gz' python-geoip2_2.9.0+dfsg1.orig.tar.gz 126237 SHA512:d0769d1a4575e56ac90fe569c44a102f82180bddf78c6947c76a5a0ce8d35d50a28fa59ef67687040ec36c2faa580e6f7003501e1af519ad33d580eaf5b07fd9
'http://archive.ubuntu.com/ubuntu/pool/main/p/python-geoip2/python-geoip2_2.9.0%2bdfsg1-5.debian.tar.xz' python-geoip2_2.9.0+dfsg1-5.debian.tar.xz 2920 SHA512:089ed758e5fa31f4be88b61e9bc3226d7f2904e57a3bbf4bf299370793fa88fb7f2602dfad2fe4e97821de1a3e1acc1df4e1e6035e6cfb2017748c49ee883263
```

### `dpkg` source package: `python-gevent=24.2.1-0.1ubuntu2`

Binary Packages:

- `python3-gevent=24.2.1-0.1ubuntu2`

Licenses: (parsed from: `/usr/share/doc/python3-gevent/copyright`)

- `Apachae-2.0`
- `BSD-2-Clause`
- `BSD-3-Clause`
- `GPL-2+`
- `GPL-3`
- `MIT`
- `PSFL`

Source:

```console
$ apt-get source -qq --print-uris python-gevent=24.2.1-0.1ubuntu2
'http://archive.ubuntu.com/ubuntu/pool/universe/p/python-gevent/python-gevent_24.2.1-0.1ubuntu2.dsc' python-gevent_24.2.1-0.1ubuntu2.dsc 2467 SHA512:fcfad694803380cab891f330986ea978975ad97b29eed7b1abf0783707f724f588bd568d496ca6ee95177e95db7a5a92b391914c0e5b906e02eace7581d08cea
'http://archive.ubuntu.com/ubuntu/pool/universe/p/python-gevent/python-gevent_24.2.1.orig.tar.gz' python-gevent_24.2.1.orig.tar.gz 4322696 SHA512:bfcaf437ba4d6565bd5904dc0d45df035fe9b4bd572f8bf509d1ec9994ae812317bdea9e948b57f47435752bffebb7cc925dbf060db5d56c5c05b29cbd061639
'http://archive.ubuntu.com/ubuntu/pool/universe/p/python-gevent/python-gevent_24.2.1-0.1ubuntu2.debian.tar.xz' python-gevent_24.2.1-0.1ubuntu2.debian.tar.xz 73360 SHA512:1cfad6da84760a84588e3016422de78bd1409917b134e4cec6540b4a152a940e5d1a7687047afb3fd0a89d41e1c7165d626f54a1007a3af297b6f1c887d0840a
```

### `dpkg` source package: `python-greenlet=3.0.3-0ubuntu5.1`

Binary Packages:

- `python3-greenlet=3.0.3-0ubuntu5.1`

Licenses: (parsed from: `/usr/share/doc/python3-greenlet/copyright`)

- `CC0-1.0-Universal`
- `GPL-3`
- `MIT`
- `PSFL-2`

Source:

```console
$ apt-get source -qq --print-uris python-greenlet=3.0.3-0ubuntu5.1
'http://archive.ubuntu.com/ubuntu/pool/main/p/python-greenlet/python-greenlet_3.0.3.orig.tar.gz' python-greenlet_3.0.3.orig.tar.gz 176144 SHA512:b0aeb251e6847ab37c3d262c9e0b39d413e9e564fa7e95377d67a68970af027cc5f7d1cd5a03245855c822d94c09d2429f91c0ee1d7f36681ec2598a1d47e80e
'http://archive.ubuntu.com/ubuntu/pool/main/p/python-greenlet/python-greenlet_3.0.3-0ubuntu5.1.debian.tar.xz' python-greenlet_3.0.3-0ubuntu5.1.debian.tar.xz 10468 SHA512:b271383fb8437137325df7a40eca55ee3b83c41d7c8af82afdcdb6a377fb0cb453522fda31a18e0c1f18a32257fa996934292785dc202bde9eb44f840d82d96d
'http://archive.ubuntu.com/ubuntu/pool/main/p/python-greenlet/python-greenlet_3.0.3-0ubuntu5.1.dsc' python-greenlet_3.0.3-0ubuntu5.1.dsc 2419 SHA512:533985dadbc21aed09f6adf451ad41784252e71e73851b0f4e3e5ac1dc2f74309cdb42796e656699f8820eaa8a41e3905669a33dfb15fdc6619c3131adc5e281
```

### `dpkg` source package: `python-h11=0.14.0-1ubuntu0.24.04.1`

Binary Packages:

- `python3-h11=0.14.0-1ubuntu0.24.04.1`

Licenses: (parsed from: `/usr/share/doc/python3-h11/copyright`)

- `BSD-3-clause`
- `Expat`

Source:

```console
$ apt-get source -qq --print-uris python-h11=0.14.0-1ubuntu0.24.04.1
'http://archive.ubuntu.com/ubuntu/pool/universe/p/python-h11/python-h11_0.14.0.orig.tar.gz' python-h11_0.14.0.orig.tar.gz 106618 SHA512:f49d35876cd5e8ca190a6b5187f8580780f0517cb7de78bf32dd1de8a814c9fd000e6ee4db2d72108c8f1b6628157eed8c11ad7940adffde28e410a01c0a318e
'http://archive.ubuntu.com/ubuntu/pool/universe/p/python-h11/python-h11_0.14.0-1ubuntu0.24.04.1.debian.tar.xz' python-h11_0.14.0-1ubuntu0.24.04.1.debian.tar.xz 6296 SHA512:a6204a8a37a7458609d83eff6e42d00d728a801300f8253b59bfe0d4afd9b6e2f49bd73683662b1e1d1121a60c19f3a6e796903d678e107e72dffc0673bd4bd2
'http://archive.ubuntu.com/ubuntu/pool/universe/p/python-h11/python-h11_0.14.0-1ubuntu0.24.04.1.dsc' python-h11_0.14.0-1ubuntu0.24.04.1.dsc 2258 SHA512:5d9084f5ea938d6f4e923e478f66a94b50d54a1a00949fa1198627e0fb091c6566a6a8a42e0da8757b8cecc0bad6416a189549c5ef3888d2c425eb6e7ce6a040
```

### `dpkg` source package: `python-idna=3.6-2ubuntu0.2`

Binary Packages:

- `python3-idna=3.6-2ubuntu0.2`

Licenses: (parsed from: `/usr/share/doc/python3-idna/copyright`)

- `BSD-3-clause`
- `PSF-2`
- `Unicode`

Source:

```console
$ apt-get source -qq --print-uris python-idna=3.6-2ubuntu0.2
'http://archive.ubuntu.com/ubuntu/pool/main/p/python-idna/python-idna_3.6.orig.tar.gz' python-idna_3.6.orig.tar.gz 175426 SHA512:8bea880d1b2fae1511f21381d73445f62e786c385eb949d2c39e611f71cb6f31f7e54927833a0f456e340857d384d960ab9e6ae31ac7481314254646de656cc0
'http://archive.ubuntu.com/ubuntu/pool/main/p/python-idna/python-idna_3.6-2ubuntu0.2.debian.tar.xz' python-idna_3.6-2ubuntu0.2.debian.tar.xz 10896 SHA512:67cff3f62b19b8c4d291f099505ab16a67580461a175b9758293a7d75811537ba5d5b1195e84e35059baae6f822d1a92aefad79cd02825fdb631fe61fbfd76d1
'http://archive.ubuntu.com/ubuntu/pool/main/p/python-idna/python-idna_3.6-2ubuntu0.2.dsc' python-idna_3.6-2ubuntu0.2.dsc 2202 SHA512:95a00a972015e935fc9f628582fba8636345e1e2f7a5395a5bae09302e876d8249c22658dd85310bc119aad594be6f8dd40298e70cff853a03f86a7d6bf0ec61
```

### `dpkg` source package: `python-ldap=3.4.4-1ubuntu0.24.04.1`

Binary Packages:

- `python3-ldap=3.4.4-1ubuntu0.24.04.1`
- `python3-pyldap=3.4.4-1ubuntu0.24.04.1`

Licenses: (parsed from: `/usr/share/doc/python3-ldap/copyright`, `/usr/share/doc/python3-pyldap/copyright`)

- `GPL-2`
- `GPL-2+`
- `Python`

Source:

```console
$ apt-get source -qq --print-uris python-ldap=3.4.4-1ubuntu0.24.04.1
'http://archive.ubuntu.com/ubuntu/pool/main/p/python-ldap/python-ldap_3.4.4.orig.tar.gz' python-ldap_3.4.4.orig.tar.gz 377889 SHA512:0f29ba7f7aa4c5f5dd429b3f818094e07102ba9bf2dd131e6fa94b648d01cd9dfb564d7b536852037173591c2fa6917dd126eeb4da341b2d44879de4d83eb87c
'http://archive.ubuntu.com/ubuntu/pool/main/p/python-ldap/python-ldap_3.4.4-1ubuntu0.24.04.1.debian.tar.xz' python-ldap_3.4.4-1ubuntu0.24.04.1.debian.tar.xz 70852 SHA512:269f6bec133a3975a3dcf71f9b0dca4d4939ab3f32e5d60fcee49e9423848fb9d5a887c824f31fbbdc4a7fd57d7dc0666c56211c33202530b67bc881cf5bf13d
'http://archive.ubuntu.com/ubuntu/pool/main/p/python-ldap/python-ldap_3.4.4-1ubuntu0.24.04.1.dsc' python-ldap_3.4.4-1ubuntu0.24.04.1.dsc 2538 SHA512:11d6f03bab20cd7d512e6e978e177d4be6527e48a7305f5bd7a4f655744753f06f0df18b2d1e2eed44dac4ed31d68489fb43e4b1c54e5ba0d0ebe86f436d08b7
```

### `dpkg` source package: `python-magic=2:0.4.27-3`

Binary Packages:

- `python3-magic=2:0.4.27-3`

Licenses: (parsed from: `/usr/share/doc/python3-magic/copyright`)

- `BSD-2-Clause-alike`
- `MIT`

Source:

```console
$ apt-get source -qq --print-uris python-magic=2:0.4.27-3
'http://archive.ubuntu.com/ubuntu/pool/main/p/python-magic/python-magic_0.4.27-3.dsc' python-magic_0.4.27-3.dsc 2050 SHA512:de534bd6d69e97559c5fa53aaaf5693356c4e284d7e26fb7f5bec283e6ac4cde35b623bb3e990ec1058ca46ce1f7842228fcdc2e3228f769febc1e4a97f63f7c
'http://archive.ubuntu.com/ubuntu/pool/main/p/python-magic/python-magic_0.4.27.orig.tar.gz' python-magic_0.4.27.orig.tar.gz 863649 SHA512:a476730a5caa9a2a784187f57743d5cec4b1829a6a76d4d1fb4e0112caf5487888961df293bc38074ef1a5d313b0fc4aed4cc99b980f5336e8a907c44a33e84e
'http://archive.ubuntu.com/ubuntu/pool/main/p/python-magic/python-magic_0.4.27-3.debian.tar.xz' python-magic_0.4.27-3.debian.tar.xz 4472 SHA512:dcbb19f8bc3539ac3f469f7d467b5a45e7b2b810f4f716f7f390d27141ffb18cb03871824d87376226d65aceedf619fa172df615409cd95177048400c9f8b9cd
```

### `dpkg` source package: `python-maxminddb=2.5.2-1build1`

Binary Packages:

- `python3-maxminddb=2.5.2-1build1`

Licenses: (parsed from: `/usr/share/doc/python3-maxminddb/copyright`)

- `Apache-2.0`
- `CC-BY-SA-3.0-Unported`

Source:

```console
$ apt-get source -qq --print-uris python-maxminddb=2.5.2-1build1
'http://archive.ubuntu.com/ubuntu/pool/main/p/python-maxminddb/python-maxminddb_2.5.2-1build1.dsc' python-maxminddb_2.5.2-1build1.dsc 2533 SHA512:2216ddc4f3571238ea0f96a100c9502cb762e028bfa080b8ba666e49517cd378e89b390193902160b1ad7117c63fc03da576d9e0f1d37761b2ba17e931b8aa2c
'http://archive.ubuntu.com/ubuntu/pool/main/p/python-maxminddb/python-maxminddb_2.5.2.orig.tar.gz' python-maxminddb_2.5.2.orig.tar.gz 537010 SHA512:32a8632721e3b4f0780aef228d7ed7a18e2c459e4a5db3296a6a061fa3e5a664dc3af086a5a765e376225de35d633ebd3cae90353aedca4ba3fbced60b3e324e
'http://archive.ubuntu.com/ubuntu/pool/main/p/python-maxminddb/python-maxminddb_2.5.2-1build1.debian.tar.xz' python-maxminddb_2.5.2-1build1.debian.tar.xz 10840 SHA512:fbdcb3a8511fac5c7e5bcdaa944871bce90e3ecccf9471edbea9b3d048e7b6ef405c5527116b291feadcb714d84ce6fffa8f2176952a340759673d28cb054197
```

### `dpkg` source package: `python-num2words=0.5.13-1`

Binary Packages:

- `python3-num2words=0.5.13-1`

Licenses: (parsed from: `/usr/share/doc/python3-num2words/copyright`)

- `LGPL-2.1`
- `LGPL-2.1+`

Source:

```console
$ apt-get source -qq --print-uris python-num2words=0.5.13-1
'http://archive.ubuntu.com/ubuntu/pool/universe/p/python-num2words/python-num2words_0.5.13-1.dsc' python-num2words_0.5.13-1.dsc 1800 SHA512:09eb6d3b98a154da529581655209340f915c7517389f3dd75bec15e9a7068bd79aef89a24ae4a3d68bc3f2f99e6e27f732846565528cd7404a9bc55bc7debd58
'http://archive.ubuntu.com/ubuntu/pool/universe/p/python-num2words/python-num2words_0.5.13.orig.tar.xz' python-num2words_0.5.13.orig.tar.xz 134664 SHA512:48d1ceb5586938094a51c1dce3e6e1d2b1e1d9d91d7ac98be8a383aad30733666bcaaa74ca3ef2daa02a0cacf9b628e6c0d06cefb16ead6d81817855e53ccb3a
'http://archive.ubuntu.com/ubuntu/pool/universe/p/python-num2words/python-num2words_0.5.13-1.debian.tar.xz' python-num2words_0.5.13-1.debian.tar.xz 4000 SHA512:fc5205c14a36de8db8d42fd3bef42d84d52942f5daa0e4327ece6916c9089e2dd7ae4cfcd0dbffe8912658a00936e58bd22e16553ce5d255aab511d37659b800
```

### `dpkg` source package: `python-odf=1.4.2-2`

Binary Packages:

- `python3-odf=1.4.2-2`

Licenses: (parsed from: `/usr/share/doc/python3-odf/copyright`)

- `Apache-2`
- `Apache-2.0`
- `CC-BY-SA-3.0`
- `GPL-2`
- `GPL-2+`
- `LGPL-2`
- `LGPL-2.1+`

Source:

```console
$ apt-get source -qq --print-uris python-odf=1.4.2-2
'http://archive.ubuntu.com/ubuntu/pool/universe/p/python-odf/python-odf_1.4.2-2.dsc' python-odf_1.4.2-2.dsc 2212 SHA512:3c5e3d6edb2b0a67e551aa80a5a4253d6dd0cdd29173985d533ab148748a6e7f744356373adf8cbb1a534b7c6399c0c4a6ba6c83a17578104984a763e5e94433
'http://archive.ubuntu.com/ubuntu/pool/universe/p/python-odf/python-odf_1.4.2.orig.tar.gz' python-odf_1.4.2.orig.tar.gz 10065808 SHA512:75368010c015e13302d2b43228ef9ed1f6c9307da60cf199098609729b008c69836511c953dbc730f3097124878b1fa6de7e8d5f49e20716062ada747698f84d
'http://archive.ubuntu.com/ubuntu/pool/universe/p/python-odf/python-odf_1.4.2-2.debian.tar.xz' python-odf_1.4.2-2.debian.tar.xz 16388 SHA512:1dcb6457bb0c001ba69e6222a75c2c1651cdd6ed14a12b87a6238d09ce265e0f938c1e2a78224c307399c24866259edba4d05ab1acd7523c9aea8b8441449a37
```

### `dpkg` source package: `python-ofxparse=0.21-2`

Binary Packages:

- `python3-ofxparse=0.21-2`

Licenses: (parsed from: `/usr/share/doc/python3-ofxparse/copyright`)

- `Expat`

Source:

```console
$ apt-get source -qq --print-uris python-ofxparse=0.21-2
'http://archive.ubuntu.com/ubuntu/pool/universe/p/python-ofxparse/python-ofxparse_0.21-2.dsc' python-ofxparse_0.21-2.dsc 2013 SHA512:5652c074e858b75fa49cb50f58a2a657f07759ba6c56497e881e3353a9997a80200394e00760b7dac4c5863ce87cff335bb7cc0d5199c48a5375166204ed1769
'http://archive.ubuntu.com/ubuntu/pool/universe/p/python-ofxparse/python-ofxparse_0.21.orig.tar.gz' python-ofxparse_0.21.orig.tar.gz 53837 SHA512:0654709413a05754799bbb289d1d43aeec91313b5d12010e5bf26a31da03e8b332f85266c924a8d4c9a614bf068de2311459a808890f0206b126e9ad0cf944b9
'http://archive.ubuntu.com/ubuntu/pool/universe/p/python-ofxparse/python-ofxparse_0.21-2.debian.tar.xz' python-ofxparse_0.21-2.debian.tar.xz 2560 SHA512:9f376ad082446dcb03bb8e3b4fbee604baf4494758690446a1018a9c85f42a1a3ba1862b6d5f76ef79cd9d95244a03e3bd2e68c81e9b23c92fe8668307a7b71c
```

### `dpkg` source package: `python-passlib=1.7.4-4`

Binary Packages:

- `python3-passlib=1.7.4-4`

Licenses: (parsed from: `/usr/share/doc/python3-passlib/copyright`)

- `Aki-Yoshida`
- `BEER-WARE`
- `BSD-3-Clause`
- `Damien-Miller`

Source:

```console
$ apt-get source -qq --print-uris python-passlib=1.7.4-4
'http://archive.ubuntu.com/ubuntu/pool/main/p/python-passlib/python-passlib_1.7.4-4.dsc' python-passlib_1.7.4-4.dsc 2057 SHA512:a7fda088cd775226b1556304247666e346c994a66e42ac38acbc73e6dd8a5429ae7990b040a0bffb9e3172a832aaae4de49aa6d946c863118047703cce3bb734
'http://archive.ubuntu.com/ubuntu/pool/main/p/python-passlib/python-passlib_1.7.4.orig.tar.xz' python-passlib_1.7.4.orig.tar.xz 532384 SHA512:ee1919ddb603ebb6ad181de436ee8e97e1137b21167abc2f37f2d2eb3263ad375ee7759206ba1ec730fed60976cf8b30790b2f7933b451275eea0e2f792a192e
'http://archive.ubuntu.com/ubuntu/pool/main/p/python-passlib/python-passlib_1.7.4-4.debian.tar.xz' python-passlib_1.7.4-4.debian.tar.xz 10664 SHA512:4484f16532409289f7938ec43c12d33c24b8d9baca4f66282f1c3f09c8c89f20e114c5e1a1576df3e5932d7a9f074e6a1ebbfcea9052a10fa683ea3ffe42962f
```

### `dpkg` source package: `python-phonenumbers=8.12.57-4`

Binary Packages:

- `python3-phonenumbers=8.12.57-4`

Licenses: (parsed from: `/usr/share/doc/python3-phonenumbers/copyright`)

- `Apache-2.0`

Source:

```console
$ apt-get source -qq --print-uris python-phonenumbers=8.12.57-4
'http://archive.ubuntu.com/ubuntu/pool/universe/p/python-phonenumbers/python-phonenumbers_8.12.57-4.dsc' python-phonenumbers_8.12.57-4.dsc 1574 SHA512:792ae4e203612a6d5e838aebfad5af65d1f1f926208df28f9ca2bce83d78a78344f8cf7391e92aaa9633d9cb1ccb6f76fa20d6703485471ce230655b5526d789
'http://archive.ubuntu.com/ubuntu/pool/universe/p/python-phonenumbers/python-phonenumbers_8.12.57.orig.tar.xz' python-phonenumbers_8.12.57.orig.tar.xz 2659764 SHA512:b0a81a52950efc2d6ed0ffbdb8c347652d188c92f711364cfc06d4a618f9c62ac0a8b0bf40aed963c1d0fe9336716eaedd2d3406adc8256df7b354103b394464
'http://archive.ubuntu.com/ubuntu/pool/universe/p/python-phonenumbers/python-phonenumbers_8.12.57-4.debian.tar.xz' python-phonenumbers_8.12.57-4.debian.tar.xz 3196 SHA512:68c33eea56b6eaaa9adfe0e3b3a9829fe18ddc0d919f4b6cdda77edcd1047458ae47e10e9ea8c387598a937345b237b03fe6ef8c448079135241ff7d974babba
```

### `dpkg` source package: `python-pip=24.0+dfsg-1ubuntu1.3`

Binary Packages:

- `python3-pip=24.0+dfsg-1ubuntu1.3`

Licenses: (parsed from: `/usr/share/doc/python3-pip/copyright`)

- `Apache-2.0`
- `Apache-2.0 OR BSD-2`
- `BSD-2`
- `BSD-3`
- `Expat`
- `ISC`
- `LGPL-2.1`
- `LGPL-2.1+`
- `MPL-2`
- `MPL-2.0`
- `Python`

Source:

```console
$ apt-get source -qq --print-uris python-pip=24.0+dfsg-1ubuntu1.3
'http://archive.ubuntu.com/ubuntu/pool/universe/p/python-pip/python-pip_24.0%2bdfsg.orig.tar.xz' python-pip_24.0+dfsg.orig.tar.xz 1298912 SHA512:17c2ae27a0448938f1dabb33933acd1b4a9015d7bf6c2844e873f10495bc110d289b75b13afd849bd99eb1e2f1eaa103641594e4ecd9ba5d6f423344a3988ccb
'http://archive.ubuntu.com/ubuntu/pool/universe/p/python-pip/python-pip_24.0%2bdfsg-1ubuntu1.3.debian.tar.xz' python-pip_24.0+dfsg-1ubuntu1.3.debian.tar.xz 28000 SHA512:9e3fd3be056a7cd653b3bdc6ea9e5d10efda17da69ea4d3d2d428ee24819461a6b60234f7a8ae908cfcfe3bcdf58ba15521a4d176563e759aa6a40b8e2904ab5
'http://archive.ubuntu.com/ubuntu/pool/universe/p/python-pip/python-pip_24.0%2bdfsg-1ubuntu1.3.dsc' python-pip_24.0+dfsg-1ubuntu1.3.dsc 2416 SHA512:45bd22ba98d40c201bf2ab290d590afce2f1c64c2188fffbbf7531108b4f5197ddcd9b61072e9d41ce021ef218f3ab955e5e3d09a69538399726a4b55c2221c5
```

### `dpkg` source package: `python-psutil=5.9.8-2build2`

Binary Packages:

- `python3-psutil=5.9.8-2build2`

Licenses: (parsed from: `/usr/share/doc/python3-psutil/copyright`)

- `BSD-3-clause`

Source:

```console
$ apt-get source -qq --print-uris python-psutil=5.9.8-2build2
'http://archive.ubuntu.com/ubuntu/pool/main/p/python-psutil/python-psutil_5.9.8-2build2.dsc' python-psutil_5.9.8-2build2.dsc 2118 SHA512:6a801bc5a2c76558791d28b20da414ff50844ef50b74e7f603f43e5be423fe9ee25bbe7693bff42f77e03de32f12f117493ca3cd751e685e0332a61f0918ea08
'http://archive.ubuntu.com/ubuntu/pool/main/p/python-psutil/python-psutil_5.9.8.orig.tar.xz' python-psutil_5.9.8.orig.tar.xz 1858968 SHA512:bd2ff07c34663cabfe65f61bb9252983c1ab3a3f26145d9c3164dbd8534090061721b20a84074c4c384af66886ec179ba276766cffebc7fb1a417a73035d536c
'http://archive.ubuntu.com/ubuntu/pool/main/p/python-psutil/python-psutil_5.9.8-2build2.debian.tar.xz' python-psutil_5.9.8-2build2.debian.tar.xz 6408 SHA512:129ffd386c1488cb7adf67902504d3da1197c27fda4fcf277c0ed33d585d9d126e7f225c8e32285902b7c01a9f315d71e85f24de6ac4732651e22116609ba72d
```

### `dpkg` source package: `python-pyasn1-modules=0.2.8-1`

Binary Packages:

- `python3-pyasn1-modules=0.2.8-1`

Licenses: (parsed from: `/usr/share/doc/python3-pyasn1-modules/copyright`)

- `BSD-2-Clause`
- `BSD-3-Clause`

Source:

```console
$ apt-get source -qq --print-uris python-pyasn1-modules=0.2.8-1
'http://archive.ubuntu.com/ubuntu/pool/main/p/python-pyasn1-modules/python-pyasn1-modules_0.2.8-1.dsc' python-pyasn1-modules_0.2.8-1.dsc 2160 SHA512:072ceff1c81100f899aa5daa16cd4db0321e4fccbe75720d3bbf57be3bc53c2c0d37d61e5f97e07406a8d5138c6ebe484b12678461802768b83b7883afd5a059
'http://archive.ubuntu.com/ubuntu/pool/main/p/python-pyasn1-modules/python-pyasn1-modules_0.2.8.orig.tar.gz' python-pyasn1-modules_0.2.8.orig.tar.gz 242864 SHA512:fdfcaa065deffdd732deaa1fa30dec2fc4a90ffe15bd12de40636ce0212f447611096d2f4e652ed786b5c47544439e6a93721fabe121f3320f13965692a1ca5b
'http://archive.ubuntu.com/ubuntu/pool/main/p/python-pyasn1-modules/python-pyasn1-modules_0.2.8-1.debian.tar.xz' python-pyasn1-modules_0.2.8-1.debian.tar.xz 2668 SHA512:1891df698f3cf88751d2087940fee3d2c32a45e28ec354e7919e717e5d21b86131d15a147394be676509ba1b6e1e2983c7541a3e04bbf73f0236f861e9cc6daf
```

### `dpkg` source package: `python-qrcode=7.4.2-4`

Binary Packages:

- `python3-qrcode=7.4.2-4`

Licenses: (parsed from: `/usr/share/doc/python3-qrcode/copyright`)

- `BSD-3-clause`

Source:

```console
$ apt-get source -qq --print-uris python-qrcode=7.4.2-4
'http://archive.ubuntu.com/ubuntu/pool/universe/p/python-qrcode/python-qrcode_7.4.2-4.dsc' python-qrcode_7.4.2-4.dsc 2130 SHA512:835164c970a5ed15b49d52504b1a3194dc2727495231c2203dccb5d0aa70816fc6754b77b03074e6c8ff57e82eef6787acd2e2d6e0de774289d84199932c2c79
'http://archive.ubuntu.com/ubuntu/pool/universe/p/python-qrcode/python-qrcode_7.4.2.orig.tar.gz' python-qrcode_7.4.2.orig.tar.gz 528752 SHA512:01aee7489ac103c34d045f9c984c62da07c13bcde6cc76a51fb2940ac8a18e6809fb619ee0f44bb507264d6de31c32f2b9cf67d33704255a748cfd07f6d178ca
'http://archive.ubuntu.com/ubuntu/pool/universe/p/python-qrcode/python-qrcode_7.4.2-4.debian.tar.xz' python-qrcode_7.4.2-4.debian.tar.xz 5296 SHA512:beec4ef4e6feefc7a5c3e86783c828c43b2f6c1d35ec5660790a14d03b31fa53d1fa03991aa18defb56f67af2cb4dbac8984bc9893b85894fef99705223c70f0
```

### `dpkg` source package: `python-reportlab=4.1.0-4`

Binary Packages:

- `python3-reportlab=4.1.0-4`

Licenses: (parsed from: `/usr/share/doc/python3-reportlab/copyright`)

- `Bitstream-License`
- `GPL-2`
- `GPL-2+`
- `GPL-2-with-exception`
- `ReportLab-License`
- `Vanroose-License`

Source:

```console
$ apt-get source -qq --print-uris python-reportlab=4.1.0-4
'http://archive.ubuntu.com/ubuntu/pool/universe/p/python-reportlab/python-reportlab_4.1.0-4.dsc' python-reportlab_4.1.0-4.dsc 2240 SHA512:f5acf22d91dd3fb7bf550a76f830ec82e2a953bf35d6cf2be13a6a1f2ae938105089cd600f20e1670d0b62fdf9693a7e4b8de6ad46ca66bddbf216ce9cbb8b22
'http://archive.ubuntu.com/ubuntu/pool/universe/p/python-reportlab/python-reportlab_4.1.0.orig.tar.gz' python-reportlab_4.1.0.orig.tar.gz 3146958 SHA512:998f49cdbbea0e91bc0c61f877936b0eb62130723f565548aa5ab7a01adc59d688fcf7ce69783142fb4bbec4a97d91b8b1b2495701c6eba25b1e9878d15f6625
'http://archive.ubuntu.com/ubuntu/pool/universe/p/python-reportlab/python-reportlab_4.1.0-4.debian.tar.xz' python-reportlab_4.1.0-4.debian.tar.xz 14420 SHA512:e22ffd8bf61b53ee00a88f59bb3bc418e0efc0014045c6f0cbae17f92c8f644a4c207d457bf03c8f3210ef775b919e0a11c97f766858019eb59e980707fb85b5
```

### `dpkg` source package: `python-requests-toolbelt=1.0.0-2`

Binary Packages:

- `python3-requests-toolbelt=1.0.0-2`

Licenses: (parsed from: `/usr/share/doc/python3-requests-toolbelt/copyright`)

- `Apache-2.0`

Source:

```console
$ apt-get source -qq --print-uris python-requests-toolbelt=1.0.0-2
'http://archive.ubuntu.com/ubuntu/pool/universe/p/python-requests-toolbelt/python-requests-toolbelt_1.0.0-2.dsc' python-requests-toolbelt_1.0.0-2.dsc 2465 SHA512:cc29be709aee47ff5f36a3842c4d710099eadb9c51d1309a1aa7b437f141a448b811472a46e854244a75d1d342be0cb631da84c0e73fefe7bbbdd32ec7639947
'http://archive.ubuntu.com/ubuntu/pool/universe/p/python-requests-toolbelt/python-requests-toolbelt_1.0.0.orig.tar.gz' python-requests-toolbelt_1.0.0.orig.tar.gz 206888 SHA512:3ae130789bbe02c6dddec75c6e144a7b0810e5aa6b372d39c8e3430da8ae2a5d9d61fd1f9092b5a565f7806ce8f3af796fdfbc62dab3ba10e015f7185096e299
'http://archive.ubuntu.com/ubuntu/pool/universe/p/python-requests-toolbelt/python-requests-toolbelt_1.0.0-2.debian.tar.xz' python-requests-toolbelt_1.0.0-2.debian.tar.xz 4248 SHA512:3406f45961f1decee675c790e73d0c70a63a64c2b34d56efbf8c36396e2bda9c74d3489c1ca1c1a366be737e83a7fe4a504dabe91667c2558f46c3fbefeee940
```

### `dpkg` source package: `python-rjsmin=1.2.0+dfsg1-2build4`

Binary Packages:

- `python3-rjsmin=1.2.0+dfsg1-2build4`

Licenses: (parsed from: `/usr/share/doc/python3-rjsmin/copyright`)

- `Apache-2`
- `Apache-2.0`
- `BSD-3-clause`
- `Expat`
- `LGPL-2`

Source:

```console
$ apt-get source -qq --print-uris python-rjsmin=1.2.0+dfsg1-2build4
'http://archive.ubuntu.com/ubuntu/pool/main/p/python-rjsmin/python-rjsmin_1.2.0%2bdfsg1-2build4.dsc' python-rjsmin_1.2.0+dfsg1-2build4.dsc 2295 SHA512:b44fa00e583f4786341ad8de3222aa23ce0d3c76508ae84342256f750520b685a96906e0be405161d0e73a2514e5e86c46007616473125aeed7d826a08248ec6
'http://archive.ubuntu.com/ubuntu/pool/main/p/python-rjsmin/python-rjsmin_1.2.0%2bdfsg1.orig.tar.xz' python-rjsmin_1.2.0+dfsg1.orig.tar.xz 351908 SHA512:4b5063327f85cb6e6b527be825b03d0deeaa2b3f6b8470dd18d77a9ee015fb4057675b962edb64fe2d8de2716761e49df5dbbdfe4f49ce30bc86ee223798b853
'http://archive.ubuntu.com/ubuntu/pool/main/p/python-rjsmin/python-rjsmin_1.2.0%2bdfsg1-2build4.debian.tar.xz' python-rjsmin_1.2.0+dfsg1-2build4.debian.tar.xz 5612 SHA512:cf86ed74297c930d98df307b4fb6757e69835cabe8a23a7b2cd7b4de7247ad821d95baf7895735e7e661f6958603455a5de4d9b9ad1abf09b0713e78377fa4d2
```

### `dpkg` source package: `python-rlpycairo=0.3.0-3`

Binary Packages:

- `python3-rlpycairo=0.3.0-3`

Licenses: (parsed from: `/usr/share/doc/python3-rlpycairo/copyright`)

- `BSD-3-clause`

Source:

```console
$ apt-get source -qq --print-uris python-rlpycairo=0.3.0-3
'http://archive.ubuntu.com/ubuntu/pool/universe/p/python-rlpycairo/python-rlpycairo_0.3.0-3.dsc' python-rlpycairo_0.3.0-3.dsc 1977 SHA512:0803de657eb7c440b423ce71064447ce1fe930c3c33f5577c732fa21d10e411aeec6be68f93914d6b0566766ae96ab2d53875f0fd647e710fa8d3e48a9a11a5d
'http://archive.ubuntu.com/ubuntu/pool/universe/p/python-rlpycairo/python-rlpycairo_0.3.0.orig.tar.xz' python-rlpycairo_0.3.0.orig.tar.xz 8172 SHA512:5c0e5f53c0d858cfaa5c52cbd1b55a1b8afd881c3bf69dc2f799f97da554a83130f3e5d0a618ebcb96ec846faf6395576ba0d0be06d20ab22a55e9c2513f0456
'http://archive.ubuntu.com/ubuntu/pool/universe/p/python-rlpycairo/python-rlpycairo_0.3.0-3.debian.tar.xz' python-rlpycairo_0.3.0-3.debian.tar.xz 2972 SHA512:faa26c77a5d4532ab52c1b8ef304e02529ed7d007f8f6929e456970e40c96cc30527066831ca03905a06a8fe1cd7a7cf2aa6c33b9e044f034792d2488bdc2ae0
```

### `dpkg` source package: `python-roman=3.3-3`

Binary Packages:

- `python3-roman=3.3-3`

Licenses: (parsed from: `/usr/share/doc/python3-roman/copyright`)

- `Python-2.1.1`
- `ZPL-2.1`

Source:

```console
$ apt-get source -qq --print-uris python-roman=3.3-3
'http://archive.ubuntu.com/ubuntu/pool/main/p/python-roman/python-roman_3.3-3.dsc' python-roman_3.3-3.dsc 1522 SHA512:d8a4c214f590e33f5ad9c36f7cb8aa65b60d6b6baa48421b4c36bed81ce05201720bc5c8491d3f1df89588b8c4b1fdfd9f85739cdd029a0a9f014fb1be22f5c5
'http://archive.ubuntu.com/ubuntu/pool/main/p/python-roman/python-roman_3.3.orig.tar.gz' python-roman_3.3.orig.tar.gz 7174 SHA512:90aab322e4135f221f8278c61ee6ebf2c15f3e35c9eabea19af01c08b95fe01e32faf77da479f80897c7fea6d175dc004b4c72a3cf4105db9e9665c3a30d28ed
'http://archive.ubuntu.com/ubuntu/pool/main/p/python-roman/python-roman_3.3-3.debian.tar.xz' python-roman_3.3-3.debian.tar.xz 7116 SHA512:4f8e1739705a79c89081d1e8fea8d1ad060ff51938af7a43bb605477771bc736a8f4c218400dbcb65915f3c0544c3ed0001083abe39c1211088736f0fd4ccb16
```

### `dpkg` source package: `python-slugify=8.0.4-1`

Binary Packages:

- `python3-slugify=8.0.4-1`

Licenses: (parsed from: `/usr/share/doc/python3-slugify/copyright`)

- `Expat`

Source:

```console
$ apt-get source -qq --print-uris python-slugify=8.0.4-1
'http://archive.ubuntu.com/ubuntu/pool/universe/p/python-slugify/python-slugify_8.0.4-1.dsc' python-slugify_8.0.4-1.dsc 2146 SHA512:72643fd81e151df0acdf662db24af4ca5ba6febcb3a74cd3c9d7fc802959ee75181e106c90791dd42024674df764756ed2cefa99bb31d781bb6bc75634bc1697
'http://archive.ubuntu.com/ubuntu/pool/universe/p/python-slugify/python-slugify_8.0.4.orig.tar.gz' python-slugify_8.0.4.orig.tar.gz 14098 SHA512:b401e574f23fa77152f8c64f15263766ed7d081759e93c28fce5fa32495eb4921701030b395ca1c738ca46a509e54bc987d81ff07fa602dd42bfa630a49aa4a0
'http://archive.ubuntu.com/ubuntu/pool/universe/p/python-slugify/python-slugify_8.0.4-1.debian.tar.xz' python-slugify_8.0.4-1.debian.tar.xz 3808 SHA512:8fa26219f5ff69145a680c9979ff4a484582f0aa2437338683173a01e1515078ff489818471204fb11afeea47eb95368a6b02146bc74e63eb699ed136748bf6d
```

### `dpkg` source package: `python-stdnum=1.19-2`

Binary Packages:

- `python3-stdnum=1.19-2`

Licenses: (parsed from: `/usr/share/doc/python3-stdnum/copyright`)

- `LGPL-2.1`
- `LGPL-2.1+`

Source:

```console
$ apt-get source -qq --print-uris python-stdnum=1.19-2
'http://archive.ubuntu.com/ubuntu/pool/universe/p/python-stdnum/python-stdnum_1.19-2.dsc' python-stdnum_1.19-2.dsc 2374 SHA512:8d3a9cc7e776bacdafe1b53f9359e8133d0e343c0cce9834d2253656e754578d2ea2be12b0ad1e0ef367d98336fc07e540a6751644ea8e81b4cddd2ccbd6945e
'http://archive.ubuntu.com/ubuntu/pool/universe/p/python-stdnum/python-stdnum_1.19.orig.tar.gz' python-stdnum_1.19.orig.tar.gz 1134517 SHA512:02c56aea710a9a02e14160840fbd45751cd00f1a49b1d046124945ba92e2dd3377006f44a146030522d09b92f809ceb4d1e3589ef3d9c9302f7674a79602ef07
'http://archive.ubuntu.com/ubuntu/pool/universe/p/python-stdnum/python-stdnum_1.19.orig.tar.gz.asc' python-stdnum_1.19.orig.tar.gz.asc 866 SHA512:9893e7e2eeeecd6fa4a2b9912cbc44427766b7abc03a67de929ab5248b2414ee29ab261639ff63bc5c7d0746c4237416216be4f44bd1e67c368b6ab5a1d60ca7
'http://archive.ubuntu.com/ubuntu/pool/universe/p/python-stdnum/python-stdnum_1.19-2.debian.tar.xz' python-stdnum_1.19-2.debian.tar.xz 23732 SHA512:b93785728be16b88773084efe86bbb875ff613ee9cc677d5223188d1f358a7af123dea262ab2bedaab131150247327917d26ff0c5ed8e9113638a2f7565f6f2f
```

### `dpkg` source package: `python-typing-extensions=4.10.0-1`

Binary Packages:

- `python3-typing-extensions=4.10.0-1`

Licenses: (parsed from: `/usr/share/doc/python3-typing-extensions/copyright`)

- `PSF`

Source:

```console
$ apt-get source -qq --print-uris python-typing-extensions=4.10.0-1
'http://archive.ubuntu.com/ubuntu/pool/main/p/python-typing-extensions/python-typing-extensions_4.10.0-1.dsc' python-typing-extensions_4.10.0-1.dsc 2364 SHA512:f556f481dc2fd835acf6b61d48d935e086439a06054e22b65eff4ae9825cd0f744bd66c77188c4867dd722f37f7ab5d59e6eac782e9ef85a42a907c3d2eaf1aa
'http://archive.ubuntu.com/ubuntu/pool/main/p/python-typing-extensions/python-typing-extensions_4.10.0.orig.tar.gz' python-typing-extensions_4.10.0.orig.tar.gz 77558 SHA512:d3d840719ed0cf1435a959f84a65df93f55fb4bfdda926cd74a34a8bb6ab0407108ee8941f40b6cb570e2f7c440abffb0bc1d0f0414814047de6e9c3eeb24093
'http://archive.ubuntu.com/ubuntu/pool/main/p/python-typing-extensions/python-typing-extensions_4.10.0-1.debian.tar.xz' python-typing-extensions_4.10.0-1.debian.tar.xz 4292 SHA512:a36391cd942a8802ce271fe4eaeece447747aa3dd035356e03be1406d073ac8662b497c1bb2b7eaf67e94f51f145cb5405597fb0fa51c69309703a1cef9a4bc2
```

### `dpkg` source package: `python-tz=2024.1-2`

Binary Packages:

- `python3-tz=2024.1-2`

Licenses: (parsed from: `/usr/share/doc/python3-tz/copyright`)

- `Expat`

Source:

```console
$ apt-get source -qq --print-uris python-tz=2024.1-2
'http://archive.ubuntu.com/ubuntu/pool/main/p/python-tz/python-tz_2024.1-2.dsc' python-tz_2024.1-2.dsc 2214 SHA512:815a252ee86a3dad5b27b946bb65217b9e229923e3c6f6358797cc52fd250da10c7c3174e15bcb384a8dbab0c54b0347c8ba19f5974ccaa8de64962ee3d8e8b7
'http://archive.ubuntu.com/ubuntu/pool/main/p/python-tz/python-tz_2024.1.orig.tar.xz' python-tz_2024.1.orig.tar.xz 134944 SHA512:092d2d8174ccc4bacf5aba60a519b7da2b4baaefdd822e23a959917ad251139385df8318ef6714f68f5abc36282f6e9abfbc4e1c1c4ea8a28408835b243fec38
'http://archive.ubuntu.com/ubuntu/pool/main/p/python-tz/python-tz_2024.1-2.debian.tar.xz' python-tz_2024.1-2.debian.tar.xz 14184 SHA512:c3d45581cf2f73ea069169e249e9e64b77fb7ec60496b296d942a5fd40f509731e842bc5902a7a3824a08b40b51c0465f08232e519ecebbd40e5a2012ffd8524
```

### `dpkg` source package: `python-urllib3=2.0.7-1ubuntu0.8`

Binary Packages:

- `python3-urllib3=2.0.7-1ubuntu0.8`

Licenses: (parsed from: `/usr/share/doc/python3-urllib3/copyright`)

- `Expat`

Source:

```console
$ apt-get source -qq --print-uris python-urllib3=2.0.7-1ubuntu0.8
'http://archive.ubuntu.com/ubuntu/pool/main/p/python-urllib3/python-urllib3_2.0.7.orig.tar.gz' python-urllib3_2.0.7.orig.tar.gz 282546 SHA512:ca21dd330cfc7f53e6f00a92be1df1d24acbe61b6ca31c52a272dccd6f50d1bb797eece9132860adc84c21a9bebc3030a12816081451fcb8384c11a6cd2d1e8b
'http://archive.ubuntu.com/ubuntu/pool/main/p/python-urllib3/python-urllib3_2.0.7-1ubuntu0.8.debian.tar.xz' python-urllib3_2.0.7-1ubuntu0.8.debian.tar.xz 25956 SHA512:c193927cb0386fd6cbb4b2a25f8c015a1b7d2f0fad742e2a816fb219e1a48ca688f9c17829768105208f795653fecc37ce0415d05bf449077d75e652db1975e1
'http://archive.ubuntu.com/ubuntu/pool/main/p/python-urllib3/python-urllib3_2.0.7-1ubuntu0.8.dsc' python-urllib3_2.0.7-1ubuntu0.8.dsc 2562 SHA512:d33dfe0e03e7b87c9b7d32d6d806e6067ace68210e2d44c81c28939f64501b40b04d5bc26b0ce1b8404fd1bcd81159806f8b250b7df8279a94458c15776eb053
```

### `dpkg` source package: `python-vobject=0.9.6.1-2`

Binary Packages:

- `python3-vobject=0.9.6.1-2`

Licenses: (parsed from: `/usr/share/doc/python3-vobject/copyright`)

- `Apache-2.0`
- `Expat`

Source:

```console
$ apt-get source -qq --print-uris python-vobject=0.9.6.1-2
'http://archive.ubuntu.com/ubuntu/pool/universe/p/python-vobject/python-vobject_0.9.6.1-2.dsc' python-vobject_0.9.6.1-2.dsc 2194 SHA512:8d6c5aefd061ccb3d0a10d83c3f1b583a9f4c8dd1c6c853de45b7d71a6cea0cd584bc8c20654f739be02a5468984d7ed42c4fa8d0752177b827603ddad18f062
'http://archive.ubuntu.com/ubuntu/pool/universe/p/python-vobject/python-vobject_0.9.6.1.orig.tar.gz' python-vobject_0.9.6.1.orig.tar.gz 216565 SHA512:499f22a1a9e60398a89d3d6fa472a0b4c9dd00b98440a4ce873da824f83cef1b0a5eb9e5051267931707a3eef00a1d3fb83ff63ffe857b403c4ac3a131f18dff
'http://archive.ubuntu.com/ubuntu/pool/universe/p/python-vobject/python-vobject_0.9.6.1-2.debian.tar.xz' python-vobject_0.9.6.1-2.debian.tar.xz 6032 SHA512:f799341f094b2deac5bffd8c1593c590153ed0ae2bfec7226604da6ea324c5fa060a60a5e0cecb2831b4b56dc4fb0c50c354447bb58f6bd256521951435eb1da
```

### `dpkg` source package: `python-watchdog=3.0.0-1`

Binary Packages:

- `python3-watchdog=3.0.0-1`

Licenses: (parsed from: `/usr/share/doc/python3-watchdog/copyright`)

- `Apache-2`
- `Apache-2.0`
- `BSD-3`
- `public-domain`

Source:

```console
$ apt-get source -qq --print-uris python-watchdog=3.0.0-1
'http://archive.ubuntu.com/ubuntu/pool/universe/p/python-watchdog/python-watchdog_3.0.0-1.dsc' python-watchdog_3.0.0-1.dsc 2422 SHA512:162dc0dff48c2696660a7556084584ed4ba2b692d8f4cde2f6a7686b5f88107b6389311510875561dd7dc3894fed45fd99e99c66554c80a0d13e5ddd3e486732
'http://archive.ubuntu.com/ubuntu/pool/universe/p/python-watchdog/python-watchdog_3.0.0.orig.tar.gz' python-watchdog_3.0.0.orig.tar.gz 105624 SHA512:de4811f45a63b2e8c36c0daaf43c59844481e84b70a7732893a4340d2d7ed15249f993bd7b1c96b22d4b8f6ed3868fdf36df4cc4fcdcb24653d34ee6efec76ae
'http://archive.ubuntu.com/ubuntu/pool/universe/p/python-watchdog/python-watchdog_3.0.0-1.debian.tar.xz' python-watchdog_3.0.0-1.debian.tar.xz 6264 SHA512:caecfbb892afd1301c44cd5e01d7681db82fee408ba602b52a8bd5ef88e5e8fce14cf6b26fb09bd9705a4bc0119caafe60411856a025e3a314f62356ff4fa03a
```

### `dpkg` source package: `python-werkzeug=3.0.1-3ubuntu0.2`

Binary Packages:

- `python3-werkzeug=3.0.1-3ubuntu0.2`

Licenses: (parsed from: `/usr/share/doc/python3-werkzeug/copyright`)

- `BSD-3-clause`
- `CC-BY-SA-2.5`
- `CC-BY-SA-3.0`
- `GAP`

Source:

```console
$ apt-get source -qq --print-uris python-werkzeug=3.0.1-3ubuntu0.2
'http://archive.ubuntu.com/ubuntu/pool/main/p/python-werkzeug/python-werkzeug_3.0.1.orig.tar.xz' python-werkzeug_3.0.1.orig.tar.xz 719708 SHA512:159e51506bcb890fd974c9e8d6fecf8516f81f3bd6707d808cb97640b878722dabe45acab9ec6ec1f704489734badd2c505865d7af5aa21bbce4e3025612081d
'http://archive.ubuntu.com/ubuntu/pool/main/p/python-werkzeug/python-werkzeug_3.0.1-3ubuntu0.2.debian.tar.xz' python-werkzeug_3.0.1-3ubuntu0.2.debian.tar.xz 22452 SHA512:65a885a48acc594cfbf54fa8ea45acb4c064716ec9e013578eed2603866e33da7ff944f77a33a8dd672e0fa2f59cc47a03ac3519aba50d9bfce52fa2239ec875
'http://archive.ubuntu.com/ubuntu/pool/main/p/python-werkzeug/python-werkzeug_3.0.1-3ubuntu0.2.dsc' python-werkzeug_3.0.1-3ubuntu0.2.dsc 2954 SHA512:b4b9302f45fb841df8201b522571af81e9963137abce2df13c78c520786d355cd90bef2acfb1360e615d21f95baf4099dc74efdff2d48b89ec435a84b148bf5e
```

### `dpkg` source package: `python-xlrd=2.0.1-2`

Binary Packages:

- `python3-xlrd=2.0.1-2`

Licenses: (parsed from: `/usr/share/doc/python3-xlrd/copyright`)

- `BSD-3-clause`

Source:

```console
$ apt-get source -qq --print-uris python-xlrd=2.0.1-2
'http://archive.ubuntu.com/ubuntu/pool/universe/p/python-xlrd/python-xlrd_2.0.1-2.dsc' python-xlrd_2.0.1-2.dsc 2196 SHA512:471d2a7234b986d90b4a21a29d73b3ddea770836e22bbba7ab47516af6d76d0a50632024ff4de18f1c6c649b287ea70bd1fff5bae9943ddded29a88d35b04083
'http://archive.ubuntu.com/ubuntu/pool/universe/p/python-xlrd/python-xlrd_2.0.1.orig.tar.gz' python-xlrd_2.0.1.orig.tar.gz 368304 SHA512:b3e2efa216fc73bf55bb0b165ef63e797d16a00c62f0f2f2a2114d2db7204208f2623835697a045abe185f52c426ed5e9ef38a4f5f8e1880f0cfdf642af3c57e
'http://archive.ubuntu.com/ubuntu/pool/universe/p/python-xlrd/python-xlrd_2.0.1-2.debian.tar.xz' python-xlrd_2.0.1-2.debian.tar.xz 7172 SHA512:9ebcb7fd538d2b4d1c64c6791620f3f09a01ce02138ead9c0fe177a47f96f17f635df085c1d2a05804bf6bb27d88f967f1ac40399874ff666662f2fe61f0c08c
```

### `dpkg` source package: `python-zeep=4.2.1-2ubuntu1`

Binary Packages:

- `python3-zeep=4.2.1-2ubuntu1`

Licenses: (parsed from: `/usr/share/doc/python3-zeep/copyright`)

- `Apache`
- `BSD-3-clause`
- `Expat`
- `W3C`

Source:

```console
$ apt-get source -qq --print-uris python-zeep=4.2.1-2ubuntu1
'http://archive.ubuntu.com/ubuntu/pool/universe/p/python-zeep/python-zeep_4.2.1-2ubuntu1.dsc' python-zeep_4.2.1-2ubuntu1.dsc 2473 SHA512:0d38418a0456d99155436ed4dcbd2ba9c97513fec1d7675c4977ec8b6ea32294c1ce412837331d520c381c6b67f13ebf397ac73e9a4588253cf699b80f5c1140
'http://archive.ubuntu.com/ubuntu/pool/universe/p/python-zeep/python-zeep_4.2.1.orig.tar.gz' python-zeep_4.2.1.orig.tar.gz 161072 SHA512:08de88c1e4cd1787137ea18f12bf343c5c9bb7b353ecd8781c58c7c1acf1b6ee8a0483b47d9a78eb24c79d8ecc347eb8595d460d9f75ca0428963f36a76dff5d
'http://archive.ubuntu.com/ubuntu/pool/universe/p/python-zeep/python-zeep_4.2.1-2ubuntu1.debian.tar.xz' python-zeep_4.2.1-2ubuntu1.debian.tar.xz 12424 SHA512:1cdfb98e31cb50d8a6f84d6639ac9138d706e9bfbfbd49cdce6d032de0fe411acdc6c0133e469f4a77ce6fa65211f23e855963ad88202855aa55710dc330ff9c
```

### `dpkg` source package: `python3-defaults=3.12.3-0ubuntu2.1`

Binary Packages:

- `libpython3-stdlib:amd64=3.12.3-0ubuntu2.1`
- `python3=3.12.3-0ubuntu2.1`
- `python3-minimal=3.12.3-0ubuntu2.1`

**WARNING:** unable to detect licenses! (package likely not compliant with DEP-5)  
If source is available (seen below), check the contents of `debian/copyright` within it.


Source:

```console
$ apt-get source -qq --print-uris python3-defaults=3.12.3-0ubuntu2.1
'http://archive.ubuntu.com/ubuntu/pool/main/p/python3-defaults/python3-defaults_3.12.3-0ubuntu2.1.tar.gz' python3-defaults_3.12.3-0ubuntu2.1.tar.gz 147765 SHA512:9a729a8df22e37d473d39b8c9c95b8c5a7ad8dfd244b3c87576d389f48543edeeaa0bd8b0557de3224d0dbd0f06e02b573cb18adf685a54c02bb485a21ec36e5
'http://archive.ubuntu.com/ubuntu/pool/main/p/python3-defaults/python3-defaults_3.12.3-0ubuntu2.1.dsc' python3-defaults_3.12.3-0ubuntu2.1.dsc 3116 SHA512:34bd93d70a55ea6e57e2c8adb7fab3a23507161c2ca61b2c089208cf3706455ef7e072cc04b68af9c1ecb04ed9636e65524501d9e2eb837319f220f275582c4b
```

### `dpkg` source package: `python3.12=3.12.3-1ubuntu0.18`

Binary Packages:

- `libpython3.12-minimal:amd64=3.12.3-1ubuntu0.18`
- `libpython3.12-stdlib:amd64=3.12.3-1ubuntu0.18`
- `python3.12=3.12.3-1ubuntu0.18`
- `python3.12-minimal=3.12.3-1ubuntu0.18`

Licenses: (parsed from: `/usr/share/doc/libpython3.12-minimal/copyright`, `/usr/share/doc/libpython3.12-stdlib/copyright`, `/usr/share/doc/python3.12/copyright`, `/usr/share/doc/python3.12-minimal/copyright`)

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
$ apt-get source -qq --print-uris python3.12=3.12.3-1ubuntu0.18
'http://archive.ubuntu.com/ubuntu/pool/main/p/python3.12/python3.12_3.12.3.orig.tar.xz' python3.12_3.12.3.orig.tar.xz 20625068 SHA512:4a2213b108e7f1f1525baa8348e68b2a2336d925e60d0a59f0225fc470768a2c8031edafc0b8243f94dbae18afda335ee5adf2785328c2218fd64cbb439f13a4
'http://archive.ubuntu.com/ubuntu/pool/main/p/python3.12/python3.12_3.12.3-1ubuntu0.18.debian.tar.xz' python3.12_3.12.3-1ubuntu0.18.debian.tar.xz 320472 SHA512:94726afbfe704dc3930a67ac9f467ecebb629c3cecdc5424dea7db7e9e87b22741476996ee874d9880602bddcf837e54cb4be23dfad7d6349842831bac16131f
'http://archive.ubuntu.com/ubuntu/pool/main/p/python3.12/python3.12_3.12.3-1ubuntu0.18.dsc' python3.12_3.12.3-1ubuntu0.18.dsc 3916 SHA512:ce89f53b4c433dfafe213b84a715c78360f6a8454518524d7cffc33bd621d02055f06fe135ae838dbf20eeba1934316f75a386a57faa0823cb59492aad703c97
```

### `dpkg` source package: `pyusb=1.2.1-2`

Binary Packages:

- `python3-usb=1.2.1-2`

Licenses: (parsed from: `/usr/share/doc/python3-usb/copyright`)

- `BSD-3`

Source:

```console
$ apt-get source -qq --print-uris pyusb=1.2.1-2
'http://archive.ubuntu.com/ubuntu/pool/universe/p/pyusb/pyusb_1.2.1-2.dsc' pyusb_1.2.1-2.dsc 1491 SHA512:b571c44515907038d604ceb79602d6f938ee56e4724062ab2ac558c3d939fdbfb386a2f68efb0f7501b5f947db05d6509e75c36844a719170acbebbc72a6c976
'http://archive.ubuntu.com/ubuntu/pool/universe/p/pyusb/pyusb_1.2.1.orig.tar.gz' pyusb_1.2.1.orig.tar.gz 71549 SHA512:1cfde4f816dd3a4a8b8bdc2612c80b8b7e7e3c29b1e90e75dc32b0a40c21a5912cdbfe539e79ab82542dad324b922a97b343f0cb1eb13507be3ce16b896dd190
'http://archive.ubuntu.com/ubuntu/pool/universe/p/pyusb/pyusb_1.2.1-2.debian.tar.xz' pyusb_1.2.1-2.debian.tar.xz 5308 SHA512:82241c072dc749317089ac088fa2c302253d71985ed5b0554d0dd3490f6a95a01215512e69f49c022416fdb72645c3b34d125fd9456426f39a709e3efa4c2feb
```

### `dpkg` source package: `pyyaml=6.0.1-2build2`

Binary Packages:

- `python3-yaml=6.0.1-2build2`

**WARNING:** unable to detect licenses! (package likely not compliant with DEP-5)  
If source is available (seen below), check the contents of `debian/copyright` within it.


Source:

```console
$ apt-get source -qq --print-uris pyyaml=6.0.1-2build2
'http://archive.ubuntu.com/ubuntu/pool/main/p/pyyaml/pyyaml_6.0.1-2build2.dsc' pyyaml_6.0.1-2build2.dsc 2253 SHA512:c856d714ac11b3d0d8b3561900e08ee2abf7777c772c9c20e876591762e655125c05dd925cc710e31c3c4895726afe9f0b2e7492fc53f8e40ee755f3ba22af70
'http://archive.ubuntu.com/ubuntu/pool/main/p/pyyaml/pyyaml_6.0.1.orig.tar.gz' pyyaml_6.0.1.orig.tar.gz 125201 SHA512:94a29924484f557c0966d485c2b70232909253f27fcea9b89e1db1462abf61f2f85d55fbae0177b2bed70eb5daa75813551e868df4df4cddfdee9a87bd08485f
'http://archive.ubuntu.com/ubuntu/pool/main/p/pyyaml/pyyaml_6.0.1-2build2.debian.tar.xz' pyyaml_6.0.1-2build2.debian.tar.xz 8160 SHA512:6c2b02c5b0e274eee01863945e56414b48ef2a1c2f62a1acf5f7e33831e98c69ac0d2ce09814b422ec27bc9aa34e6e058cd30367a378ef355cf91a48f31ec35d
```

### `dpkg` source package: `raqm=0.10.1-1build1`

Binary Packages:

- `libraqm0:amd64=0.10.1-1build1`

Licenses: (parsed from: `/usr/share/doc/libraqm0/copyright`)

- `MIT`

Source:

```console
$ apt-get source -qq --print-uris raqm=0.10.1-1build1
'http://archive.ubuntu.com/ubuntu/pool/main/r/raqm/raqm_0.10.1-1build1.dsc' raqm_0.10.1-1build1.dsc 2250 SHA512:2f64dcb2871472ac85c3950a9fc68f69d91db2f8a08f52ddc536e88b708e9564edea3eb6c9f0eb647f32df40ded2178e991f01439ff6f5de2b11c4c482b59f63
'http://archive.ubuntu.com/ubuntu/pool/main/r/raqm/raqm_0.10.1.orig.tar.gz' raqm_0.10.1.orig.tar.gz 300244 SHA512:d35fd37764c153235ad89721be7a2a11212c1d3241383d81499ca5fe83e90d625e29e42a00edd626bff78bd0f72209f36826c84f59cd1504258079ed532329b6
'http://archive.ubuntu.com/ubuntu/pool/main/r/raqm/raqm_0.10.1-1build1.debian.tar.xz' raqm_0.10.1-1build1.debian.tar.xz 4416 SHA512:017f13066e36f7e63010abdc1f0aae9ea0e9ca90ebbaa37a4aab407798c220733f3714e999ec9ee300a19e14465b25205557fe069d6bcdf0085f7f44e1a4f728
```

### `dpkg` source package: `readline=8.2-4build1`

Binary Packages:

- `libreadline8t64:amd64=8.2-4build1`
- `readline-common=8.2-4build1`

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
$ apt-get source -qq --print-uris readline=8.2-4build1
'http://archive.ubuntu.com/ubuntu/pool/main/r/readline/readline_8.2-4build1.dsc' readline_8.2-4build1.dsc 2926 SHA512:8ad7e70792466e093ff1202b123e24c6fa1a9850e57ca0b775b06bfe4e502ef8ffc876eda32fb164565cda1e4e048f3f80e6ff69ae9c56f87841f15c759a7658
'http://archive.ubuntu.com/ubuntu/pool/main/r/readline/readline_8.2.orig.tar.gz' readline_8.2.orig.tar.gz 3043952 SHA512:0a451d459146bfdeecc9cdd94bda6a6416d3e93abd80885a40b334312f16eb890f8618a27ca26868cebbddf1224983e631b1cbc002c1a4d1cd0d65fba9fea49a
'http://archive.ubuntu.com/ubuntu/pool/main/r/readline/readline_8.2-4build1.debian.tar.xz' readline_8.2-4build1.debian.tar.xz 33816 SHA512:b8c92282e25f3d28acd02c1431088f5f29aa1398ce919c312de50813e8a0df07d973ffd49fccde51505538ed7e29f666d812931961746b12ebde219d16be914f
```

### `dpkg` source package: `requests-file=1.5.1-2`

Binary Packages:

- `python3-requests-file=1.5.1-2`

Licenses: (parsed from: `/usr/share/doc/python3-requests-file/copyright`)

- `Apache-2.0`

Source:

```console
$ apt-get source -qq --print-uris requests-file=1.5.1-2
'http://archive.ubuntu.com/ubuntu/pool/universe/r/requests-file/requests-file_1.5.1-2.dsc' requests-file_1.5.1-2.dsc 2010 SHA512:35ca01298e548c85d9a58be124615fb282c8b082c460ed7548b94788853cd0f7106aeb9189662e41d303a7ea7d1a194934ad31b53e3e9d55460ab7dcba9fff29
'http://archive.ubuntu.com/ubuntu/pool/universe/r/requests-file/requests-file_1.5.1.orig.tar.gz' requests-file_1.5.1.orig.tar.gz 5994 SHA512:821d2c8092b035308d2723b28d0780cb0ae52b1a2856c3399d57357fbc0da4dc3568af67a5910163e86e90bfd6dc8e7195dce3a2adee7a74b228d6dd4b10ae5a
'http://archive.ubuntu.com/ubuntu/pool/universe/r/requests-file/requests-file_1.5.1-2.debian.tar.xz' requests-file_1.5.1-2.debian.tar.xz 4120 SHA512:e3cb99c3be5742a26f9038866230f2d71ec3f85fcf973d11164bdc471fb6d93177c9990f386f0519a52b0a948bbd77849c8cd088c67d7624e6b2f07d8eb6fc0e
```

### `dpkg` source package: `requests=2.31.0+dfsg-1ubuntu1.2`

Binary Packages:

- `python3-requests=2.31.0+dfsg-1ubuntu1.2`

Licenses: (parsed from: `/usr/share/doc/python3-requests/copyright`)

- `Apache`
- `Apache-2.0`
- `other`

Source:

```console
$ apt-get source -qq --print-uris requests=2.31.0+dfsg-1ubuntu1.2
'http://archive.ubuntu.com/ubuntu/pool/main/r/requests/requests_2.31.0%2bdfsg.orig.tar.xz' requests_2.31.0+dfsg.orig.tar.xz 133388 SHA512:a9abbae225822e72965a71da8d2d57482f9ee43dea351feb8fb9faef7761f5ab49b3ae650377bef3734c9cfad15a60d89ac23c426a2da5d4406c1929f4f19b49
'http://archive.ubuntu.com/ubuntu/pool/main/r/requests/requests_2.31.0%2bdfsg-1ubuntu1.2.debian.tar.xz' requests_2.31.0+dfsg-1ubuntu1.2.debian.tar.xz 15124 SHA512:bf395ab57f877e588d86b6b6750091d1382335f1c91004339d678c22ed73ef0735d27b32a8ec2a863c4c590651266e1cf45697712ab56f3a151c366c5fb25bca
'http://archive.ubuntu.com/ubuntu/pool/main/r/requests/requests_2.31.0%2bdfsg-1ubuntu1.2.dsc' requests_2.31.0+dfsg-1ubuntu1.2.dsc 2454 SHA512:be95af6b2af9e91ca427c4052c6b71222eff1d2fb469e55790215c0d9421cd7e519ef85e18f6f820af07fe23283b243b3c4c2c1b664bd515364fc4128bbe685b
```

### `dpkg` source package: `rtmpdump=2.4+20151223.gitfa8646d.1-2build7`

Binary Packages:

- `librtmp1:amd64=2.4+20151223.gitfa8646d.1-2build7`

Licenses: (parsed from: `/usr/share/doc/librtmp1/copyright`)

- `GPL-2`
- `LGPL-2.1`

Source:

```console
$ apt-get source -qq --print-uris rtmpdump=2.4+20151223.gitfa8646d.1-2build7
'http://archive.ubuntu.com/ubuntu/pool/main/r/rtmpdump/rtmpdump_2.4%2b20151223.gitfa8646d.1-2build7.dsc' rtmpdump_2.4+20151223.gitfa8646d.1-2build7.dsc 2439 SHA512:5e2fb3986c0f0e2150c6054e0428adbf1719bb0c33f92ae4acb74a11e625d731ede0262f0d8887c769a95a61f3cd4d23d44bf2f375f0153eba6c0f25b68719c5
'http://archive.ubuntu.com/ubuntu/pool/main/r/rtmpdump/rtmpdump_2.4%2b20151223.gitfa8646d.1.orig.tar.gz' rtmpdump_2.4+20151223.gitfa8646d.1.orig.tar.gz 142213 SHA512:bdfcbab73179d614a295a7b136ea4c9d0ce4620883b493f298362784d245608cd6ad4b0ad30f94ed73a086b4555399521ae9e95b6375fce75e455ae68c055e7b
'http://archive.ubuntu.com/ubuntu/pool/main/r/rtmpdump/rtmpdump_2.4%2b20151223.gitfa8646d.1-2build7.debian.tar.xz' rtmpdump_2.4+20151223.gitfa8646d.1-2build7.debian.tar.xz 8464 SHA512:812edf4f933ad0f723404192bfbfceca86e58303169a30e3b1f47781b709b91a259621293533d31d7abd16bc522824e2db325426a4ce9a6b428b88d492ae4c6c
```

### `dpkg` source package: `sed=4.9-2ubuntu0.24.04.1`

Binary Packages:

- `sed=4.9-2ubuntu0.24.04.1`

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
$ apt-get source -qq --print-uris sed=4.9-2ubuntu0.24.04.1
'http://archive.ubuntu.com/ubuntu/pool/main/s/sed/sed_4.9.orig.tar.xz' sed_4.9.orig.tar.xz 1397092 SHA512:36157a4b4a2430cf421b7bd07f1675d680d9f1616be96cf6ad6ee74a9ec0fe695f8d0b1e1f0b008bbb33cc7fcde5e1c456359bbbc63f8aebdd4fedc3982cf6dc
'http://archive.ubuntu.com/ubuntu/pool/main/s/sed/sed_4.9-2ubuntu0.24.04.1.debian.tar.xz' sed_4.9-2ubuntu0.24.04.1.debian.tar.xz 63288 SHA512:d6fbc8c55fa3157a77d5466662f9243b7cb67914607e63a86682090c6da61ef2c15b9ab0da25a5fdf73e7bcb7048e8f921fc7c8686aa24dc46156388ba3271df
'http://archive.ubuntu.com/ubuntu/pool/main/s/sed/sed_4.9-2ubuntu0.24.04.1.dsc' sed_4.9-2ubuntu0.24.04.1.dsc 1999 SHA512:adb7be30c5f0224b11b7b12e9f2f9214a032b2794ecf026b23c9289352eafcff53cb719721fccde6d1f9ea007cdd625cc2c5940b933d6f66c9d6251ff8d13274
```

### `dpkg` source package: `sensible-utils=0.0.22`

Binary Packages:

- `sensible-utils=0.0.22`

Licenses: (parsed from: `/usr/share/doc/sensible-utils/copyright`)

- `All-permissive`
- `BSD-2-clause`
- `GPL-2`
- `GPL-2+`
- `configure`
- `installsh`

Source:

```console
$ apt-get source -qq --print-uris sensible-utils=0.0.22
'http://archive.ubuntu.com/ubuntu/pool/main/s/sensible-utils/sensible-utils_0.0.22.dsc' sensible-utils_0.0.22.dsc 1737 SHA512:be6eb8a63de0912e56d7039e616fa1ef362f1081e2edb893f3cfa8ccc3c5d2ed65ad2f477d6013b6a5ecf0f4b98a39de45ee073cdeeb3802f3eb51c754fda40d
'http://archive.ubuntu.com/ubuntu/pool/main/s/sensible-utils/sensible-utils_0.0.22.tar.xz' sensible-utils_0.0.22.tar.xz 74412 SHA512:c35ac6f9a27bf21bd496acb5ada2fd2e5eb101d661fe49a505a80dc507eea314b8b29388ae4852c14aff547fef8938f48a14898c49cf951d7ab13ccf48e77ed5
```

### `dpkg` source package: `setuptools=68.1.2-2ubuntu1.2`

Binary Packages:

- `python3-pkg-resources=68.1.2-2ubuntu1.2`
- `python3-setuptools=68.1.2-2ubuntu1.2`

Licenses: (parsed from: `/usr/share/doc/python3-pkg-resources/copyright`, `/usr/share/doc/python3-setuptools/copyright`)

- `Apache-2.0`
- `BSD-3-clause`

Source:

```console
$ apt-get source -qq --print-uris setuptools=68.1.2-2ubuntu1.2
'http://archive.ubuntu.com/ubuntu/pool/main/s/setuptools/setuptools_68.1.2.orig.tar.gz' setuptools_68.1.2.orig.tar.gz 2198001 SHA512:a5a84102ce72f38162b190b91286013cb8660b45f383df04fba65e38c658a5c5b93cdf05f789436618fa596b3ca6688a7c54d31d6d10b729124d3b135660c328
'http://archive.ubuntu.com/ubuntu/pool/main/s/setuptools/setuptools_68.1.2-2ubuntu1.2.debian.tar.xz' setuptools_68.1.2-2ubuntu1.2.debian.tar.xz 17712 SHA512:48a17f679f1122b494c68d35436ebc5f248a42bea2f0deea70b81f6d29496b15ce62e71f1e6ef35ca851a77bb0ebac94452aea32779fbecddbe832ef93184c65
'http://archive.ubuntu.com/ubuntu/pool/main/s/setuptools/setuptools_68.1.2-2ubuntu1.2.dsc' setuptools_68.1.2-2ubuntu1.2.dsc 2296 SHA512:4d7bf690b646aaaef52f1bdddba79dc2402fb941afb24f2fd4ad0339018c285ea77e7d856ce839bf99a82b3c27d99e1dfb4b6ffc27b2a5dceacf2e017292b109
```

### `dpkg` source package: `sgml-base=1.31`

Binary Packages:

- `sgml-base=1.31`

Licenses: (parsed from: `/usr/share/doc/sgml-base/copyright`)

- `GPL-2`
- `GPL-2+`

Source:

```console
$ apt-get source -qq --print-uris sgml-base=1.31
'http://archive.ubuntu.com/ubuntu/pool/main/s/sgml-base/sgml-base_1.31.dsc' sgml-base_1.31.dsc 1541 SHA512:4d97c4a3689abf277c809bbac9e22f27761f98b2ca1b9fbc27e93777c14e2a9140d0fb7d3527f34dbff2a1a1dcca7b83cde7af03dc781d19dec9b27bb59643ff
'http://archive.ubuntu.com/ubuntu/pool/main/s/sgml-base/sgml-base_1.31.tar.xz' sgml-base_1.31.tar.xz 12756 SHA512:779530426bf89dde2ba672865743d4ccdf401bc80a23065a34599671d451644c1722b41b74a08a0814d86188a8552091729d8845212b1d7d6713b90e9fd16cb2
```

### `dpkg` source package: `shadow=1:4.13+dfsg1-4ubuntu3.2`

Binary Packages:

- `login=1:4.13+dfsg1-4ubuntu3.2`
- `passwd=1:4.13+dfsg1-4ubuntu3.2`

Licenses: (parsed from: `/usr/share/doc/login/copyright`, `/usr/share/doc/passwd/copyright`)

- `BSD-3-clause`
- `GPL-1`
- `GPL-2`
- `GPL-2+`
- `public-domain`

Source:

```console
$ apt-get source -qq --print-uris shadow=1:4.13+dfsg1-4ubuntu3.2
'http://archive.ubuntu.com/ubuntu/pool/main/s/shadow/shadow_4.13%2bdfsg1.orig.tar.xz' shadow_4.13+dfsg1.orig.tar.xz 1811752 SHA512:27106ca26d6e4c9e5833cf79811b10f656ade547bbc18b87faf79bbe0581a9e1467cbb6c354320e2d5233d17208d77742ebf197d32b6d2f08439e37e368ded1d
'http://archive.ubuntu.com/ubuntu/pool/main/s/shadow/shadow_4.13%2bdfsg1-4ubuntu3.2.debian.tar.xz' shadow_4.13+dfsg1-4ubuntu3.2.debian.tar.xz 96392 SHA512:67cd7c7f869250d39ebb7af023ae4aca6eef88de143a85510135d547bb6988895ef02d9aff798888e5d507f415d7d17193c354b2437764b0c4bea18b1178531d
'http://archive.ubuntu.com/ubuntu/pool/main/s/shadow/shadow_4.13%2bdfsg1-4ubuntu3.2.dsc' shadow_4.13+dfsg1-4ubuntu3.2.dsc 2400 SHA512:705091aa67f89349a8eb829d3abbac649a417080b7c2d9aa46d0a887dacee4a1cb52642c0bc4e7cdb4b277e5747ae516330174d959522bb5d33bc8c54449a190
```

### `dpkg` source package: `six=1.16.0-4`

Binary Packages:

- `python3-six=1.16.0-4`

Licenses: (parsed from: `/usr/share/doc/python3-six/copyright`)

- `Expat`

Source:

```console
$ apt-get source -qq --print-uris six=1.16.0-4
'http://archive.ubuntu.com/ubuntu/pool/main/s/six/six_1.16.0-4.dsc' six_1.16.0-4.dsc 2069 SHA512:e17664b1ad4ebbbd878a87b13196f0d3a4345aef6461fe3bac7f18ff045a146d69062422913d53ce4f65960949ddc74deaa91f984b36e9bf255b4fc8c5ae5df4
'http://archive.ubuntu.com/ubuntu/pool/main/s/six/six_1.16.0.orig.tar.gz' six_1.16.0.orig.tar.gz 34041 SHA512:076fe31c8f03b0b52ff44346759c7dc8317da0972403b84dfe5898179f55acdba6c78827e0f8a53ff20afe8b76432c6fe0d655a75c24259d9acbaa4d9e8015c0
'http://archive.ubuntu.com/ubuntu/pool/main/s/six/six_1.16.0-4.debian.tar.xz' six_1.16.0-4.debian.tar.xz 4840 SHA512:3fc6474d75304c5f9604fb096c8b557d69d15f25c9d2e90e9c2238f52cf45aa26668750569a19b34b55c4d157c9d5f9cd1d1c06ccd6c2cdd51e8ee0f5152dd81
```

### `dpkg` source package: `soupsieve=2.5-1`

Binary Packages:

- `python3-soupsieve=2.5-1`

Licenses: (parsed from: `/usr/share/doc/python3-soupsieve/copyright`)

- `Expat`

Source:

```console
$ apt-get source -qq --print-uris soupsieve=2.5-1
'http://archive.ubuntu.com/ubuntu/pool/main/s/soupsieve/soupsieve_2.5-1.dsc' soupsieve_2.5-1.dsc 1690 SHA512:d1f625bef811ff91c7471253132d24b852e571e4c9df2f647cd84f9c4f8797bf8128083112bd80fa9ba8a67bbae1db2ef0bf7be40fe1d7b7f029e08f029d30b2
'http://archive.ubuntu.com/ubuntu/pool/main/s/soupsieve/soupsieve_2.5.orig.tar.gz' soupsieve_2.5.orig.tar.gz 100943 SHA512:d7b73f78cc37e4047e2e0c50cf2a5871892a8b15694b5e88a443b112cdbda0f3dfcaeef2e194b4bebb3759f06d8bdb00481141d88977cc82169672a5f3d23dfc
'http://archive.ubuntu.com/ubuntu/pool/main/s/soupsieve/soupsieve_2.5-1.debian.tar.xz' soupsieve_2.5-1.debian.tar.xz 3916 SHA512:17b8391585957ec2946b0b743d9d506c589e39482ddfe6e1d56238cfc3627da6be18fae9d5a14d2283f474e11d966ecadd39b05d6f12f54a9c8d748f073133e4
```

### `dpkg` source package: `sphinx=7.2.6-6`

Binary Packages:

- `libjs-sphinxdoc=7.2.6-6`

Licenses: (parsed from: `/usr/share/doc/libjs-sphinxdoc/copyright`)

- `BSD-2-clause`
- `BSD-3-clause`

Source:

```console
$ apt-get source -qq --print-uris sphinx=7.2.6-6
'http://archive.ubuntu.com/ubuntu/pool/main/s/sphinx/sphinx_7.2.6-6.dsc' sphinx_7.2.6-6.dsc 3411 SHA512:17e9dfbde71a53a7e92455979f6aa2f6b8d4e4df13b1ef2be84fbf7a3b8419c3e7453dd986eadc63946232b74e5752c48cb7f529f7f8902bd7cfbfbf251a5773
'http://archive.ubuntu.com/ubuntu/pool/main/s/sphinx/sphinx_7.2.6.orig.tar.gz' sphinx_7.2.6.orig.tar.gz 7015183 SHA512:9a42e38c3c54429cc008b58892297ade4ccdd67561ee671e42a1fae976955895bb5383d58cb66a4f9f7edd1cc50dc2d1f083efeef036eac9fffc205979d3ccbc
'http://archive.ubuntu.com/ubuntu/pool/main/s/sphinx/sphinx_7.2.6-6.debian.tar.xz' sphinx_7.2.6-6.debian.tar.xz 36404 SHA512:119db43b4bc050834592d228e543609c07fa8a6206bd3205331d426306ab0d4b5a4ee750349b0ecb570e058a0296a575b460c57c0338e5b6ce0f7d3f7e23627e
```

### `dpkg` source package: `sqlite3=3.45.1-1ubuntu2.12`

Binary Packages:

- `libsqlite3-0:amd64=3.45.1-1ubuntu2.12`

Licenses: (parsed from: `/usr/share/doc/libsqlite3-0/copyright`)

- `GPL-2`
- `GPL-2+`
- `public-domain`

Source:

```console
$ apt-get source -qq --print-uris sqlite3=3.45.1-1ubuntu2.12
'http://archive.ubuntu.com/ubuntu/pool/main/s/sqlite3/sqlite3_3.45.1.orig-www.tar.xz' sqlite3_3.45.1.orig-www.tar.xz 5693812 SHA512:dbbf32bad3912dca4d1d3366053c66dc53745d4e5c6892c10470b7452f338de03eee1406cb6c5a972c9890bd71a7b30563e4863f27bf0f2813a92ffdfd95832f
'http://archive.ubuntu.com/ubuntu/pool/main/s/sqlite3/sqlite3_3.45.1.orig.tar.xz' sqlite3_3.45.1.orig.tar.xz 8257884 SHA512:8ea4a50fe730b072271978bbeee074d567bc8cbaa3bb4a8b8802e012d470fd482d800532eedea48a54fd64785f3b02aab7b033c8e2767a5e8b9f02a9cc844b80
'http://archive.ubuntu.com/ubuntu/pool/main/s/sqlite3/sqlite3_3.45.1-1ubuntu2.12.debian.tar.xz' sqlite3_3.45.1-1ubuntu2.12.debian.tar.xz 48664 SHA512:8ea42188cc12d77ccce6b5e79b8c4ba960490f795dd44c349d67c1341529e0ec184cbabd70cb98660cd4ee09c216cd8323479fe443d7b34b148cca5dc2529f75
'http://archive.ubuntu.com/ubuntu/pool/main/s/sqlite3/sqlite3_3.45.1-1ubuntu2.12.dsc' sqlite3_3.45.1-1ubuntu2.12.dsc 2605 SHA512:77e97454b6ede95892a655949a3e1732c0b237ac949735f98d9ddbd51e333c491374be66d690355f47d04ad31392b9bcd72eaa00744623e49b08cce11526f98c
```

### `dpkg` source package: `systemd=255.4-1ubuntu8.19`

Binary Packages:

- `libsystemd0:amd64=255.4-1ubuntu8.19`
- `libudev1:amd64=255.4-1ubuntu8.19`

Licenses: (parsed from: `/usr/share/doc/libsystemd0/copyright`, `/usr/share/doc/libudev1/copyright`)

- `CC0-1.0`
- `Expat`
- `GPL-2`
- `GPL-2 with Linux-syscall-note exception`
- `GPL-2+`
- `LGPL-2.1`
- `LGPL-2.1+`
- `public-domain`

Source:

```console
$ apt-get source -qq --print-uris systemd=255.4-1ubuntu8.19
'http://archive.ubuntu.com/ubuntu/pool/main/s/systemd/systemd_255.4.orig.tar.gz' systemd_255.4.orig.tar.gz 14952427 SHA512:8a2bde11a55f7f788ba7751789a5e9be6ce9634e88d54e49f6e832c4c49020c6cacaf2a610fe26f92998b0cbf43c6c2150a96b2c0953d23261009f57d71ea979
'http://archive.ubuntu.com/ubuntu/pool/main/s/systemd/systemd_255.4-1ubuntu8.19.debian.tar.xz' systemd_255.4-1ubuntu8.19.debian.tar.xz 285192 SHA512:3c2802de91409c21f4f63f4d5ab853da8f5d2a927045bf2ae0bd369ab7699805e155a952df3a2d5d2887a728014e231fd8bef6270381eb169abc2f34c1f39f5a
'http://archive.ubuntu.com/ubuntu/pool/main/s/systemd/systemd_255.4-1ubuntu8.19.dsc' systemd_255.4-1ubuntu8.19.dsc 7536 SHA512:fc54a116ec71dd0b75ccd0bf9f3cc4b2d4d3fdf99323bb733a8fb1df74734916b4923e867c66087d33642a8b0a5fc051be35fa316baec041978d3955bed8abfa
```

### `dpkg` source package: `sysvinit=3.08-6ubuntu3`

Binary Packages:

- `sysvinit-utils=3.08-6ubuntu3`

Licenses: (parsed from: `/usr/share/doc/sysvinit-utils/copyright`)

- `GPL-2`
- `GPL-2.0`
- `GPL-2.0+`
- `GPL-3`
- `GPL-3.0`
- `LGPL-2.1`
- `LGPL-2.1+`

Source:

```console
$ apt-get source -qq --print-uris sysvinit=3.08-6ubuntu3
'http://archive.ubuntu.com/ubuntu/pool/main/s/sysvinit/sysvinit_3.08-6ubuntu3.dsc' sysvinit_3.08-6ubuntu3.dsc 2495 SHA512:8200c0fa7220e8922a8546f4f1a4beb3a7194b23abd8730c82ea0cfa57bc6fba01e0b7883a0a9b5b1f10c7b7be805689db80df2930c6d345754a3b85a4ddac02
'http://archive.ubuntu.com/ubuntu/pool/main/s/sysvinit/sysvinit_3.08.orig.tar.gz' sysvinit_3.08.orig.tar.gz 513674 SHA512:63ed7ebd50944adce1a35af7798d0e2d6248f36a606f63bb7a567424555ec33e83c33b897528c801b4b4ac61b24d2a3555c9a690031c50a94e7ead83f37f8e96
'http://archive.ubuntu.com/ubuntu/pool/main/s/sysvinit/sysvinit_3.08-6ubuntu3.debian.tar.xz' sysvinit_3.08-6ubuntu3.debian.tar.xz 140128 SHA512:fa53bd172bf4ce998743f3011b44ebf188948ed436f202181fc6eb7d4535e4d1426aeeac76cda4a650b040d22f9487b890e9f826cd222ddc5e939901c5f7c67c
```

### `dpkg` source package: `tar=1.35+dfsg-3ubuntu0.5`

Binary Packages:

- `tar=1.35+dfsg-3ubuntu0.5`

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
$ apt-get source -qq --print-uris tar=1.35+dfsg-3ubuntu0.5
'http://security.ubuntu.com/ubuntu/pool/main/t/tar/tar_1.35%2bdfsg.orig.tar.xz' tar_1.35+dfsg.orig.tar.xz 2111608 SHA512:3aea32b5c8de229131308420d8a7aa57f7fd1b376980456dd1aa66f97509572750c3833ab9cc2edc6fdea51f802033598c83a0d6e7f18680b1638996f0acaae7
'http://security.ubuntu.com/ubuntu/pool/main/t/tar/tar_1.35%2bdfsg-3ubuntu0.5.debian.tar.xz' tar_1.35+dfsg-3ubuntu0.5.debian.tar.xz 59664 SHA512:e58aedb8c3037eb1be1b09b29f8e7c5da18284f37ee8db6e9283f6bb96bc9b7e5da17b8a5a6c8005c4768e51a5663f54f6043bcf7e8dd6d64aa3c5c70747da2f
'http://security.ubuntu.com/ubuntu/pool/main/t/tar/tar_1.35%2bdfsg-3ubuntu0.5.dsc' tar_1.35+dfsg-3ubuntu0.5.dsc 2169 SHA512:1e7d3bb099256b33b13dd382b0c699410ccfdbefcc061eb7121e9226c2ea263bdd1a79e501f888e666df95a5713e92ced2720d4cbb85d711fc23a08e270c53f2
```

### `dpkg` source package: `tiff=4.5.1+git230720-4ubuntu2.7`

Binary Packages:

- `libtiff6:amd64=4.5.1+git230720-4ubuntu2.7`

Licenses: (parsed from: `/usr/share/doc/libtiff6/copyright`)

- `Hylafax`

Source:

```console
$ apt-get source -qq --print-uris tiff=4.5.1+git230720-4ubuntu2.7
'http://archive.ubuntu.com/ubuntu/pool/main/t/tiff/tiff_4.5.1%2bgit230720.orig.tar.xz' tiff_4.5.1+git230720.orig.tar.xz 1781896 SHA512:6bf9653f5c65d17c2944b20d14a5d5ab3b89d461bc6eb935a54aa8df99ce7221aeb2172f06b44affd06d81aeaab5698b90b07fde883167d0abf51debaaa6f71b
'http://archive.ubuntu.com/ubuntu/pool/main/t/tiff/tiff_4.5.1%2bgit230720-4ubuntu2.7.debian.tar.xz' tiff_4.5.1+git230720-4ubuntu2.7.debian.tar.xz 39712 SHA512:4a3f4a50d7eb089c9aa295883b264b0d690b6e9b6f11e6942c5841d060bc164c65449046116bd05afd8c44509e141f99e8f7a7f28d3579f25bd81794b1845020
'http://archive.ubuntu.com/ubuntu/pool/main/t/tiff/tiff_4.5.1%2bgit230720-4ubuntu2.7.dsc' tiff_4.5.1+git230720-4ubuntu2.7.dsc 2269 SHA512:4d71eade22990ae7642bdf8ca4fa68ef1206a5f465952776c656d3c7d73ad2755b48fdca2aa2ad16b1cf38d2a0b4a4656b97e2cc391dfddd067b63acfa286635
```

### `dpkg` source package: `tzdata=2026f-0ubuntu0.24.04.1`

Binary Packages:

- `tzdata=2026f-0ubuntu0.24.04.1`

Licenses: (parsed from: `/usr/share/doc/tzdata/copyright`)

- `ICU`
- `public-domain`

Source:

```console
$ apt-get source -qq --print-uris tzdata=2026f-0ubuntu0.24.04.1
'http://archive.ubuntu.com/ubuntu/pool/main/t/tzdata/tzdata_2026f.orig.tar.gz' tzdata_2026f.orig.tar.gz 483310 SHA512:26189803c8b3e903dcc467404e2feefb7d190cb1870249a23577ce31e9dcbf187e4704e0b45c8d1366d1c501bb5b53a2e80f8e2828b2163be15e532f6acab52d
'http://archive.ubuntu.com/ubuntu/pool/main/t/tzdata/tzdata_2026f.orig.tar.gz.asc' tzdata_2026f.orig.tar.gz.asc 833 SHA512:aed0040524675722dc7315f9afb6e091c68d54b396fbb553f22954a527d028f32f0a6e4ff12dd433cbf54ccbb29370be8a26ebd5aaa1b85361f7d2184b93b2a7
'http://archive.ubuntu.com/ubuntu/pool/main/t/tzdata/tzdata_2026f-0ubuntu0.24.04.1.debian.tar.xz' tzdata_2026f-0ubuntu0.24.04.1.debian.tar.xz 189216 SHA512:55bee50e08961aa969fa24d7e5996cc62e0f0581aee5ee4e4996dad8c2c245fe348bd3931bf6c9fa6fbe2371313ee9078e1b81c58862e6227b2813dca608c644
'http://archive.ubuntu.com/ubuntu/pool/main/t/tzdata/tzdata_2026f-0ubuntu0.24.04.1.dsc' tzdata_2026f-0ubuntu0.24.04.1.dsc 2728 SHA512:ac8adc6babfb81742d25c20a5806fed7baa9a0c75ba42ee858a8bb5ac2c47d57f84d0c79f01de1e8bc68cd59fc132f5eafbddebfc9cd55ace6cc652228cced8b
```

### `dpkg` source package: `ubuntu-keyring=2023.11.28.1`

Binary Packages:

- `ubuntu-keyring=2023.11.28.1`

Licenses: (parsed from: `/usr/share/doc/ubuntu-keyring/copyright`)

- `GPL`

Source:

```console
$ apt-get source -qq --print-uris ubuntu-keyring=2023.11.28.1
'http://archive.ubuntu.com/ubuntu/pool/main/u/ubuntu-keyring/ubuntu-keyring_2023.11.28.1.dsc' ubuntu-keyring_2023.11.28.1.dsc 1872 SHA512:4d3c094e1e01367eb8303808ea5bfea696ee672d855a64272c9222400bec397ebbaa57783bbc8eb4365f0631c9951edeb1b12f04efb3e34275408ef57620f023
'http://archive.ubuntu.com/ubuntu/pool/main/u/ubuntu-keyring/ubuntu-keyring_2023.11.28.1.tar.xz' ubuntu-keyring_2023.11.28.1.tar.xz 20236 SHA512:b17824a91d6e25c5658eae8d9ae509a4158b406768d5d4a8e117a230226ab7cd4327cf7e5b9bbb7baae7c66f3807d27926de85a1ea5c11a82684a890aeb8fd18
```

### `dpkg` source package: `underscore=1.13.4~dfsg+~1.11.4-3`

Binary Packages:

- `libjs-underscore=1.13.4~dfsg+~1.11.4-3`

Licenses: (parsed from: `/usr/share/doc/libjs-underscore/copyright`)

- `BSD-3-clause`
- `Expat`
- `GPL-3`
- `GPL-3+`

Source:

```console
$ apt-get source -qq --print-uris underscore=1.13.4~dfsg+~1.11.4-3
'http://archive.ubuntu.com/ubuntu/pool/main/u/underscore/underscore_1.13.4%7edfsg%2b%7e1.11.4-3.dsc' underscore_1.13.4~dfsg+~1.11.4-3.dsc 2567 SHA512:3a108847fa5050e2fa63aff76a8cc08442e36ae388c7ed13c8d5cac1224bcfff49b4f0c1fd42fd2de658947f9229ef4c684f16ca2a129a86caada3e5943cccf5
'http://archive.ubuntu.com/ubuntu/pool/main/u/underscore/underscore_1.13.4%7edfsg%2b%7e1.11.4.orig-types-underscore.tar.xz' underscore_1.13.4~dfsg+~1.11.4.orig-types-underscore.tar.xz 23740 SHA512:8cf35b06edf37f880c4244cf2f33b2411deade7ccdf5d8e368118a427b085ca860a6fb50f0a9611152110db776f6eae07cfc9d1233ebce0e73291956cc7a357e
'http://archive.ubuntu.com/ubuntu/pool/main/u/underscore/underscore_1.13.4%7edfsg%2b%7e1.11.4.orig.tar.xz' underscore_1.13.4~dfsg+~1.11.4.orig.tar.xz 216840 SHA512:3f08f9ec207b9a754fdbd0614aab397000163e059cbf54fda7a1225dc0861f3b56cf5ff9e925235f7c3bc37bde8d9ebc02e22774fe2486535d024eb1461ae93d
'http://archive.ubuntu.com/ubuntu/pool/main/u/underscore/underscore_1.13.4%7edfsg%2b%7e1.11.4-3.debian.tar.xz' underscore_1.13.4~dfsg+~1.11.4-3.debian.tar.xz 10068 SHA512:f5f3517144d926501e66377be4fbe8e1d7fc34016ce899c4b28b2d4cc6f4eb750a59fdafdc7effa1aee6071f8c2c5a2458117ada109404d466ab2b1015180be1
```

### `dpkg` source package: `unidecode=1.3.8-1`

Binary Packages:

- `python3-unidecode=1.3.8-1`

Licenses: (parsed from: `/usr/share/doc/python3-unidecode/copyright`)

- `GPL-2`
- `GPL-2+`

Source:

```console
$ apt-get source -qq --print-uris unidecode=1.3.8-1
'http://archive.ubuntu.com/ubuntu/pool/universe/u/unidecode/unidecode_1.3.8-1.dsc' unidecode_1.3.8-1.dsc 1467 SHA512:365292d0810cae47ebc38703ac7d8568a636d6825d9768ad26db81e8cbd0268845c5ed6cb601ae9299673a37607b30f5de1f8a23b483b706a8267733a26fc3fb
'http://archive.ubuntu.com/ubuntu/pool/universe/u/unidecode/unidecode_1.3.8.orig.tar.gz' unidecode_1.3.8.orig.tar.gz 192701 SHA512:0c93647b05b3ce041ba0091705630a4d75dfc249b3aa57b1d8bd26d26f1a067af1d0103a0f57ee2ea07224797ce204562e08df92d0fe60e250a16614bf146ece
'http://archive.ubuntu.com/ubuntu/pool/universe/u/unidecode/unidecode_1.3.8-1.debian.tar.xz' unidecode_1.3.8-1.debian.tar.xz 3936 SHA512:a5d1464c143a71aeca18d92a55adb1b2449874ed6335f0feb411be78226dc9667879e6f84255f28ece3a27e906c4d0337a209136747c4b6e3a5516a77bca3b38
```

### `dpkg` source package: `unminimize=0.2.1`

Binary Packages:

- `unminimize=0.2.1`

Licenses: (parsed from: `/usr/share/doc/unminimize/copyright`)

- `GPL-2`
- `GPL-2.0+`

Source:

```console
$ apt-get source -qq --print-uris unminimize=0.2.1
'http://archive.ubuntu.com/ubuntu/pool/main/u/unminimize/unminimize_0.2.1.tar.xz' unminimize_0.2.1.tar.xz 9400 SHA512:692ed9d0bb2d42ab5c74ef0f4c86d8f5922e4d1ee9d8efa8a03490437aff35c13b0114f7a62aa5464e95d4014db2745605a83fe7d9bfc81977de8ad56e3e901e
'http://archive.ubuntu.com/ubuntu/pool/main/u/unminimize/unminimize_0.2.1.dsc' unminimize_0.2.1.dsc 1554 SHA512:28b51904aaf6edb27c93d250e5b91caa1d39ff749e059be036be4bf8ff710ee9812b5080c678b155db45dfbbb01dd30ea7908728aa5d0129108aa630db1c2aef
```

### `dpkg` source package: `util-linux=2.39.3-9ubuntu6.7`

Binary Packages:

- `bsdutils=1:2.39.3-9ubuntu6.7`
- `libblkid1:amd64=2.39.3-9ubuntu6.7`
- `libmount1:amd64=2.39.3-9ubuntu6.7`
- `libsmartcols1:amd64=2.39.3-9ubuntu6.7`
- `libuuid1:amd64=2.39.3-9ubuntu6.7`
- `mount=2.39.3-9ubuntu6.7`
- `util-linux=2.39.3-9ubuntu6.7`

Licenses: (parsed from: `/usr/share/doc/bsdutils/copyright`, `/usr/share/doc/libblkid1/copyright`, `/usr/share/doc/libmount1/copyright`, `/usr/share/doc/libsmartcols1/copyright`, `/usr/share/doc/libuuid1/copyright`, `/usr/share/doc/mount/copyright`, `/usr/share/doc/util-linux/copyright`)

- `BSD-3-clause`
- `BSD-4-clause`
- `BSLA`
- `GPL-2`
- `GPL-2+`
- `GPL-3`
- `GPL-3+`
- `LGPL`
- `LGPL-2`
- `LGPL-2+`
- `LGPL-2.1`
- `LGPL-2.1+`
- `LGPL-3`
- `LGPL-3+`
- `MIT`
- `public-domain`

Source:

```console
$ apt-get source -qq --print-uris util-linux=2.39.3-9ubuntu6.7
'http://archive.ubuntu.com/ubuntu/pool/main/u/util-linux/util-linux_2.39.3.orig.tar.xz' util-linux_2.39.3.orig.tar.xz 8526168 SHA512:a2de1672f06ca5d2d431db1265a8499808770c3781019ec4a3a40170df4685826d8e3ca120841dcc5df4681ca8c935a993317bd0dc70465b21bf8e0efef65afa
'http://archive.ubuntu.com/ubuntu/pool/main/u/util-linux/util-linux_2.39.3-9ubuntu6.7.debian.tar.xz' util-linux_2.39.3-9ubuntu6.7.debian.tar.xz 156488 SHA512:9bdc202417450015f58d86a6f2f885bef4f7372464cad04fdbc780d22e5463581675b28fd739eb18894ff0c4c7ecd6c11f27412b05d373c3864b29264f47de48
'http://archive.ubuntu.com/ubuntu/pool/main/u/util-linux/util-linux_2.39.3-9ubuntu6.7.dsc' util-linux_2.39.3-9ubuntu6.7.dsc 4767 SHA512:e9c0f155d6a9691d88e62e9dd4646512f3acdae7e0d6c426c6bdab4c862b1eb281af507584744c4c1bddea44a433009e2303bd4d5556896bdfa60db993958a70
```

### `dpkg` source package: `wheel=0.42.0-2`

Binary Packages:

- `python3-wheel=0.42.0-2`

Licenses: (parsed from: `/usr/share/doc/python3-wheel/copyright`)

- `Apache-2.0`
- `BSD-2-Clause`
- `Expat`
- `GPL-3`

Source:

```console
$ apt-get source -qq --print-uris wheel=0.42.0-2
'http://archive.ubuntu.com/ubuntu/pool/universe/w/wheel/wheel_0.42.0-2.dsc' wheel_0.42.0-2.dsc 1776 SHA512:1a3993cd7addc9add7852d3453a4f5f80ddd41b538833f3fa15111ae400aa68159bb638ec2dec60972aa81ca352992a1cf8d30871f5e43aab7c08ff4c85e3fd3
'http://archive.ubuntu.com/ubuntu/pool/universe/w/wheel/wheel_0.42.0.orig.tar.gz' wheel_0.42.0.orig.tar.gz 98667 SHA512:4816261c0f6d8971a80665f66868ec9cb082f2189b6e31e083a0d3a6080e159f06a4152f44eda1147a2b907b5aead0f63bbac725aacb56bb8be13fc77da2b79c
'http://archive.ubuntu.com/ubuntu/pool/universe/w/wheel/wheel_0.42.0-2.debian.tar.xz' wheel_0.42.0-2.debian.tar.xz 7536 SHA512:694489aa225a996f34d1f8f2aa1ac25a2172a0299a13a2e92ab2ed57452686391f54b345ea5f50ee67acdfdeff3a9e830cb308e87732d62a5de6b517e28115cd
```

### `dpkg` source package: `wkhtmltox=1:0.12.6.1-3.jammy`

Binary Packages:

- `wkhtmltox=1:0.12.6.1-3.jammy`

**WARNING:** unable to detect licenses! (package likely not compliant with DEP-5)  
If source is available (seen below), check the contents of `debian/copyright` within it.


**WARNING:** unable to find source (`apt-get source` failed or returned no results)!  
This is *usually* due to a new package version being released and the old version being removed.


### `dpkg` source package: `xfonts-75dpi=1:1.0.5`

Binary Packages:

- `xfonts-75dpi=1:1.0.5`

**WARNING:** unable to detect licenses! (package likely not compliant with DEP-5)  
If source is available (seen below), check the contents of `debian/copyright` within it.


Source:

```console
$ apt-get source -qq --print-uris xfonts-75dpi=1:1.0.5
'http://archive.ubuntu.com/ubuntu/pool/universe/x/xfonts-75dpi/xfonts-75dpi_1.0.5.dsc' xfonts-75dpi_1.0.5.dsc 1675 SHA512:74caa90e92bd5253933c96ed138ebb59c75ba32da3380de30527c42db89795ca922d4482fcd0afc8f8bace0e01b5cd3a84db95ddffdabed0da16dd12cdd4ac5d
'http://archive.ubuntu.com/ubuntu/pool/universe/x/xfonts-75dpi/xfonts-75dpi_1.0.5.tar.gz' xfonts-75dpi_1.0.5.tar.gz 2964267 SHA512:645ef694ddd2a308cf9a4a930f77cef0d392248af534f88ba3e9b28ad3509e8ce322b4b7c66f7fa00503e896e6650fb32731182cda8ff56956440978d1a86143
```

### `dpkg` source package: `xfonts-base=1:1.0.5+nmu1`

Binary Packages:

- `xfonts-base=1:1.0.5+nmu1`

**WARNING:** unable to detect licenses! (package likely not compliant with DEP-5)  
If source is available (seen below), check the contents of `debian/copyright` within it.


Source:

```console
$ apt-get source -qq --print-uris xfonts-base=1:1.0.5+nmu1
'http://archive.ubuntu.com/ubuntu/pool/main/x/xfonts-base/xfonts-base_1.0.5%2bnmu1.dsc' xfonts-base_1.0.5+nmu1.dsc 1759 SHA512:78e6f1cb79ff6c27df3b9e8adab3dcd245512cb763902f35ca11d6a9089245283ff9852082742124319d5bb5b71fa431584d5f9c48cbca257c0f688f0e77efb4
'http://archive.ubuntu.com/ubuntu/pool/main/x/xfonts-base/xfonts-base_1.0.5%2bnmu1.tar.gz' xfonts-base_1.0.5+nmu1.tar.gz 6680462 SHA512:76f4e61680a68fe7ab727b1e4084b1ae66ce3b83a0bd9727641ff1ed286541dbfff39654def406310e74b3e17ce6b37223e2a99ae00428cf260cb11b3d291b41
```

### `dpkg` source package: `xfonts-encodings=1:1.0.5-0ubuntu2`

Binary Packages:

- `xfonts-encodings=1:1.0.5-0ubuntu2`

**WARNING:** unable to detect licenses! (package likely not compliant with DEP-5)  
If source is available (seen below), check the contents of `debian/copyright` within it.


Source:

```console
$ apt-get source -qq --print-uris xfonts-encodings=1:1.0.5-0ubuntu2
'http://archive.ubuntu.com/ubuntu/pool/main/x/xfonts-encodings/xfonts-encodings_1.0.5-0ubuntu2.dsc' xfonts-encodings_1.0.5-0ubuntu2.dsc 1464 SHA512:f4fad2eae6113ed446e02e3ad150a3a6ae12ceda3deca509099732991654d9b24cc5923ecd31db01620fc77699ed264e103827d37651bcdc527a38288e52b675
'http://archive.ubuntu.com/ubuntu/pool/main/x/xfonts-encodings/xfonts-encodings_1.0.5.orig.tar.gz' xfonts-encodings_1.0.5.orig.tar.gz 790741 SHA512:9e444ebeed0f667eb1a50d226c9953d1b3b55cb15415c4cb32ec33fd081cc62ae7df5e2925cff51d5dd14cdd82c212ba655e81ea5f83a6bf30b3031d38ccc602
'http://archive.ubuntu.com/ubuntu/pool/main/x/xfonts-encodings/xfonts-encodings_1.0.5-0ubuntu2.diff.gz' xfonts-encodings_1.0.5-0ubuntu2.diff.gz 14293 SHA512:e8ab10530deea9bca07c98cce0ae8b6bee759902b03ff3bd16f84e9c2b324e1782d1e0bccbfecc1d7302944d15f632748b77dec53e6e9bc803485e7a3508e197
```

### `dpkg` source package: `xfonts-utils=1:7.7+6build3`

Binary Packages:

- `xfonts-utils=1:7.7+6build3`

**WARNING:** unable to detect licenses! (package likely not compliant with DEP-5)  
If source is available (seen below), check the contents of `debian/copyright` within it.


Source:

```console
$ apt-get source -qq --print-uris xfonts-utils=1:7.7+6build3
'http://archive.ubuntu.com/ubuntu/pool/main/x/xfonts-utils/xfonts-utils_7.7%2b6build3.dsc' xfonts-utils_7.7+6build3.dsc 1856 SHA512:1ea590973e15ab37c114e5ce6aef0a85b92ca49fe58106cdb132929b0345e0d92a7ad342642705e9be1bc48c0b3bd6bc57fd959a044efb812a85816651974356
'http://archive.ubuntu.com/ubuntu/pool/main/x/xfonts-utils/xfonts-utils_7.7%2b6build3.tar.gz' xfonts-utils_7.7+6build3.tar.gz 847306 SHA512:669e9c0995d83b7fbf819afc18c61db366ffd36b9467d1ad7977e3f419b436a91d397cb935fc55c438c4b9338a800e6bdd3bafe5a0abd6c21195e07046f8b434
```

### `dpkg` source package: `xlsxwriter=3.1.9-1`

Binary Packages:

- `python3-xlsxwriter=3.1.9-1`

Licenses: (parsed from: `/usr/share/doc/python3-xlsxwriter/copyright`)

- `BSD-2-clause`
- `GPL-3`

Source:

```console
$ apt-get source -qq --print-uris xlsxwriter=3.1.9-1
'http://archive.ubuntu.com/ubuntu/pool/universe/x/xlsxwriter/xlsxwriter_3.1.9-1.dsc' xlsxwriter_3.1.9-1.dsc 2046 SHA512:575f6f05086c718b1020a6b3a99693bd63e5b1f217bec4cffb94718245df9eab678fe8db804e0de2dfa4341ec1920bcd9e83c08bf854bb17d1160881e861ee30
'http://archive.ubuntu.com/ubuntu/pool/universe/x/xlsxwriter/xlsxwriter_3.1.9.orig.tar.gz' xlsxwriter_3.1.9.orig.tar.gz 37377544 SHA512:1c7ea489182f1abe50fae5f1f387274f67e6043ef3fa909b015a340e38d8449f18ef1f40a64719982680371430a98bd0ac0d441b88daad655599f6eccae04a85
'http://archive.ubuntu.com/ubuntu/pool/universe/x/xlsxwriter/xlsxwriter_3.1.9-1.debian.tar.xz' xlsxwriter_3.1.9-1.debian.tar.xz 4452 SHA512:84f15bdb8bbaca1f38d8a9f3f0834b8f81bcdef159f6066624bc72ef9e793c1e4266ace57657beb57fe2cb220c6f6418292d8b3ba17522c7423780b5eaeb5ecb
```

### `dpkg` source package: `xlwt=1.3.0-4`

Binary Packages:

- `python3-xlwt=1.3.0-4`

Licenses: (parsed from: `/usr/share/doc/python3-xlwt/copyright`)

- `GPL-2`

Source:

```console
$ apt-get source -qq --print-uris xlwt=1.3.0-4
'http://archive.ubuntu.com/ubuntu/pool/universe/x/xlwt/xlwt_1.3.0-4.dsc' xlwt_1.3.0-4.dsc 2105 SHA512:aa192f6d113b8b8e1856ada3695326523c03cc77c65959d1c92d8b07b7fcfc909599044cfb1e8ded0dce238d957c9b01abd2c4e73397664dfa70ad6599ec53f0
'http://archive.ubuntu.com/ubuntu/pool/universe/x/xlwt/xlwt_1.3.0.orig.tar.gz' xlwt_1.3.0.orig.tar.gz 153929 SHA512:e09c515bda7edadb9624b842796a537316c1e2e06f3e74aca5440a5797dbc259036539fd64ea61648a30894f4091d3be829411d36e6170894980728c798c5963
'http://archive.ubuntu.com/ubuntu/pool/universe/x/xlwt/xlwt_1.3.0-4.debian.tar.xz' xlwt_1.3.0-4.debian.tar.xz 6860 SHA512:4d3a2da0ac0e9d16c963436f06a5b418b8a8c1a7eee868f5b827bb163ae2bfc5f9c88ad7cbe524dafe0530e264cb430da7fe4ddbff0dc8eab9fa12973c653509
```

### `dpkg` source package: `xml-core=0.19`

Binary Packages:

- `xml-core=0.19`

Licenses: (parsed from: `/usr/share/doc/xml-core/copyright`)

- `GPL-2`
- `GPL-2+`

Source:

```console
$ apt-get source -qq --print-uris xml-core=0.19
'http://archive.ubuntu.com/ubuntu/pool/main/x/xml-core/xml-core_0.19.dsc' xml-core_0.19.dsc 1550 SHA512:4f8b930df3f578208c69af91e5dd06376794b8a647c60d7ff61ca285d11601cc185d5b7dbccd6871442b594ceb18391b50fd5250364100f42e73874765b8239f
'http://archive.ubuntu.com/ubuntu/pool/main/x/xml-core/xml-core_0.19.tar.xz' xml-core_0.19.tar.xz 24056 SHA512:0596139fa5ed211ef61c63341ed57b1d330703685bc7a7fb6ead4c670c0b92a1ba155e67f5e27f716fddf6ed03690e2d08cc76672d030aa85d12bfe23766291b
```

### `dpkg` source package: `xorg=1:7.7+23ubuntu3`

Binary Packages:

- `x11-common=1:7.7+23ubuntu3`

Licenses: (parsed from: `/usr/share/doc/x11-common/copyright`)

- `GPL`

Source:

```console
$ apt-get source -qq --print-uris xorg=1:7.7+23ubuntu3
'http://archive.ubuntu.com/ubuntu/pool/main/x/xorg/xorg_7.7%2b23ubuntu3.dsc' xorg_7.7+23ubuntu3.dsc 2095 SHA512:dd0091767574109a7e1308a0222f8e5115529baa9def0d822f9812c1761eb43b03caa440ba80874a9c1470a52911e94e6e03f52dc94cf2339006e6bd9ea372a0
'http://archive.ubuntu.com/ubuntu/pool/main/x/xorg/xorg_7.7%2b23ubuntu3.tar.gz' xorg_7.7+23ubuntu3.tar.gz 301634 SHA512:16e7194bcbbc38f185130de2115817c2a34238a1541bbfff08239b0a84e3a5637d907dc1465556061645c6ff0845c47047231a0b384758162ace93d20db6e4d0
```

### `dpkg` source package: `xxhash=0.8.2-2build1`

Binary Packages:

- `libxxhash0:amd64=0.8.2-2build1`

Licenses: (parsed from: `/usr/share/doc/libxxhash0/copyright`)

- `BSD-2-clause`
- `GPL-2`
- `GPL-2+`

Source:

```console
$ apt-get source -qq --print-uris xxhash=0.8.2-2build1
'http://archive.ubuntu.com/ubuntu/pool/main/x/xxhash/xxhash_0.8.2-2build1.dsc' xxhash_0.8.2-2build1.dsc 2076 SHA512:9a1bc162cefe90fd63c2f1225ba28eda45a3972e2bf45fc851bc3c7adcf70e5be65a294aedebc47aedc05516f0c0d9fca065d64196d237497c44840dbf5305e9
'http://archive.ubuntu.com/ubuntu/pool/main/x/xxhash/xxhash_0.8.2.orig.tar.gz' xxhash_0.8.2.orig.tar.gz 1141188 SHA512:3e3eef21432fe88bc4dd9940ccad0308fdea3537b06fa5ac0e74c1bde53413dff29c8b3fc617a8a42b9ce88fcf213311d338a31b1ce73b3729342c9e68f06c78
'http://archive.ubuntu.com/ubuntu/pool/main/x/xxhash/xxhash_0.8.2-2build1.debian.tar.xz' xxhash_0.8.2-2build1.debian.tar.xz 5048 SHA512:c789fd0a22fd40db8983c0f69054141647ebaab94251598723ce1fdf894d0ed2d48c2d5a7f0df7d61e2d874485286e5742a546748d17cc22d5227ad61f6b4ef2
```

### `dpkg` source package: `xz-utils=5.6.1+really5.4.5-1ubuntu0.4`

Binary Packages:

- `liblzma5:amd64=5.6.1+really5.4.5-1ubuntu0.4`
- `xz-utils=5.6.1+really5.4.5-1ubuntu0.4`

Licenses: (parsed from: `/usr/share/doc/liblzma5/copyright`, `/usr/share/doc/xz-utils/copyright`)

- `Autoconf`
- `GPL-2`
- `GPL-2+`
- `GPL-3`
- `LGPL-2`
- `LGPL-2.1`
- `LGPL-2.1+`
- `PD`
- `PD-debian`
- `config-h`
- `noderivs`
- `none`
- `permissive-fsf`
- `permissive-nowarranty`
- `probably-PD`

Source:

```console
$ apt-get source -qq --print-uris xz-utils=5.6.1+really5.4.5-1ubuntu0.4
'http://archive.ubuntu.com/ubuntu/pool/main/x/xz-utils/xz-utils_5.6.1%2breally5.4.5.orig.tar.xz' xz-utils_5.6.1+really5.4.5.orig.tar.xz 1680520 SHA512:5cbc3b5bb35a9f5773ad657788fe77013471e3b621c5a8149deb7389d48535926e5bed103456fcfe5ecb044b236b1055b03938a6cc877cfc749372b899fc79e5
'http://archive.ubuntu.com/ubuntu/pool/main/x/xz-utils/xz-utils_5.6.1%2breally5.4.5-1ubuntu0.4.debian.tar.xz' xz-utils_5.6.1+really5.4.5-1ubuntu0.4.debian.tar.xz 33844 SHA512:103e129a77cab76e73d0551a867dfc6a266e142b6fe38b299040e403054c1089772a24ba4c72b0bee44ea7f642de880e30985aecce17e451f29ff7cac98c8629
'http://archive.ubuntu.com/ubuntu/pool/main/x/xz-utils/xz-utils_5.6.1%2breally5.4.5-1ubuntu0.4.dsc' xz-utils_5.6.1+really5.4.5-1ubuntu0.4.dsc 2684 SHA512:4bf1dd4b0f2abc036d94b6582633389a5a30b1e4a33bbcb77403e22772f3fad671101c8301bbe5332c7ced2c5d11a4360c2a45799b8a2bcaf3ade637e2e79634
```

### `dpkg` source package: `zlib=1:1.3.dfsg-3.1ubuntu2.3`

Binary Packages:

- `zlib1g:amd64=1:1.3.dfsg-3.1ubuntu2.3`

Licenses: (parsed from: `/usr/share/doc/zlib1g/copyright`)

- `Zlib`

Source:

```console
$ apt-get source -qq --print-uris zlib=1:1.3.dfsg-3.1ubuntu2.3
'http://archive.ubuntu.com/ubuntu/pool/main/z/zlib/zlib_1.3.dfsg.orig.tar.xz' zlib_1.3.dfsg.orig.tar.xz 1128572 SHA512:be6f020c691c61fe4ddcb27d3f8b2515435f544177e0b97286b5e85afc3862c1de6cd74a14ff6b065d620d046d35bf029fabfd1cf473f43a2cad60bf9ad55afe
'http://archive.ubuntu.com/ubuntu/pool/main/z/zlib/zlib_1.3.dfsg-3.1ubuntu2.3.debian.tar.xz' zlib_1.3.dfsg-3.1ubuntu2.3.debian.tar.xz 61772 SHA512:e2f59ee14cd0101db4738219eeaad2acad56c76619a4fcba8a94be675e53d16357120491bfafc90ee4efd76a0c702f7acbbd2393dffffea8019b58976a84ce52
'http://archive.ubuntu.com/ubuntu/pool/main/z/zlib/zlib_1.3.dfsg-3.1ubuntu2.3.dsc' zlib_1.3.dfsg-3.1ubuntu2.3.dsc 3162 SHA512:e9f6b7a559554bbfa10951cffdd220e24cf09098c1ab86016c843499a54b513aaff9efb78ded8097fae35b553eb8effbd5e6b643379ce3501283eac70953b3ce
```

### `dpkg` source package: `zope.event=5.0-0.1`

Binary Packages:

- `python3-zope.event=5.0-0.1`

Licenses: (parsed from: `/usr/share/doc/python3-zope.event/copyright`)

- `Zope-2.1`

Source:

```console
$ apt-get source -qq --print-uris zope.event=5.0-0.1
'http://archive.ubuntu.com/ubuntu/pool/universe/z/zope.event/zope.event_5.0-0.1.dsc' zope.event_5.0-0.1.dsc 1995 SHA512:3771ab3b46c2e57d7a3f4d93c923dcacd69932f7b21766d1757be709ccb3ed044d34cde7e681011fc70b7b864b07b1af0e237bf403b05348077ed8e682efdad4
'http://archive.ubuntu.com/ubuntu/pool/universe/z/zope.event/zope.event_5.0.orig.tar.gz' zope.event_5.0.orig.tar.gz 17350 SHA512:f3807580d948c11c75351d306450714b8cc285c45bed581069608e24fd20b705cff73c349c3fb3dd3f0af70508c5b8895f68bf60f8bf0c7e0a1d676191d5ce10
'http://archive.ubuntu.com/ubuntu/pool/universe/z/zope.event/zope.event_5.0-0.1.debian.tar.xz' zope.event_5.0-0.1.debian.tar.xz 4416 SHA512:b80765b7a85d8e8a0979432d2c60a48886a1f560b69ad0d6632fff874038b5cabdbd332dbf15d8b185e9404097e7dc32b87955946e58f819752965e783a43fd9
```

### `dpkg` source package: `zope.interface=6.1-1build1`

Binary Packages:

- `python3-zope.interface=6.1-1build1`

Licenses: (parsed from: `/usr/share/doc/python3-zope.interface/copyright`)

- `BSD-2-Clause`
- `Zope-2.1`

Source:

```console
$ apt-get source -qq --print-uris zope.interface=6.1-1build1
'http://archive.ubuntu.com/ubuntu/pool/main/z/zope.interface/zope.interface_6.1-1build1.dsc' zope.interface_6.1-1build1.dsc 2313 SHA512:bdeb443527eadf5a4102f279fbe8d2596576426cf3fff7bc0215a58398c66afb47dd98a8ad7fc2b9b97994d18440c262fcc5e3a5002177de42ed296aa8d6e07f
'http://archive.ubuntu.com/ubuntu/pool/main/z/zope.interface/zope.interface_6.1.orig.tar.gz' zope.interface_6.1.orig.tar.gz 223819 SHA512:49e359f906c204ee006bf9b0fb4b9dd59f87771b760bee20176681da2d1207150efcac3889262b267d9ba3c9a38186929bbb70c008e8683341612e7e4fc11915
'http://archive.ubuntu.com/ubuntu/pool/main/z/zope.interface/zope.interface_6.1-1build1.debian.tar.xz' zope.interface_6.1-1build1.debian.tar.xz 7000 SHA512:52eb550949eeb376cf6545173c40aade458949e4606ce2af2baa566045d4ccbe1b82a1995d67030f99288ae21a29d129fb24089cff85421ae891f993ffb0bafa
```
