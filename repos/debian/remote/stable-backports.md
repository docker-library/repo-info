## `debian:stable-backports`

```console
$ docker pull debian@sha256:f2ffd32f301ff4e4ce8bb9722d0497e3dcb273e41b415b38ca70cb410cccb454
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 16
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v5
	-	unknown; unknown
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown
	-	linux; riscv64
	-	unknown; unknown
	-	linux; s390x
	-	unknown; unknown

### `debian:stable-backports` - linux; amd64

```console
$ docker pull debian@sha256:e8357d55fffcfb2f974352d496177636a811f89b7e7b9336bc697622e7a92b66
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **49.5 MB (49504214 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:318b19fdf7a609fd8bd7a0f5d1e137a7f87b116b1c99fe79e4386b3e752ee152`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'stable' '@1797552000'
# Sat, 19 Dec 2026 02:13:16 GMT
RUN echo 'deb http://deb.debian.org/debian stable-backports main' > /etc/apt/sources.list.d/backports.list # buildkit
```

-	Layers:
	-	`sha256:b400d91ba22beb42b32329cb71204750d584773d6e28aba9865264f6c71e0697`  
		Last Modified: Sat, 19 Dec 2026 01:16:49 GMT  
		Size: 49.5 MB (49503993 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:faa271532c7935a3a3d3b9701d0ec801f80a9119c8a2ce40ecb514e43229c227`  
		Last Modified: Sat, 19 Dec 2026 02:13:22 GMT  
		Size: 221.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `debian:stable-backports` - unknown; unknown

```console
$ docker pull debian@sha256:6c03f80b974f0af64da9214f2714e11abf74c39a102ee610d0e35b0bcc8cb73a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3197140 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5fdf96c09a041e30aba8cb1ebe0512d2d35e893a403c59a68404c0ec392feb10`

```dockerfile
```

-	Layers:
	-	`sha256:da98a5c604d68ee76d5fbd4ae3bd72cb5b2e3b9b57286d84a71586bd8bb7c564`  
		Last Modified: Sat, 19 Dec 2026 02:13:23 GMT  
		Size: 3.2 MB (3191356 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:651ba3ed17b75824861992c2085c448e0197a62710244545208ea9ceaf6a7c46`  
		Last Modified: Sat, 19 Dec 2026 02:13:22 GMT  
		Size: 5.8 KB (5784 bytes)  
		MIME: application/vnd.in-toto+json

### `debian:stable-backports` - linux; arm variant v5

```console
$ docker pull debian@sha256:b606a51525afe6252bfbfc2fa4f993568842daa41f1c4901b9330b82590a109b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **47.6 MB (47571038 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fdf83aed1be4e169ba3d778d6bd591c89566a5614078d4dee19dcc82da64995b`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armel' out/ 'stable' '@1795392000'
# Tue, 24 Nov 2026 04:12:41 GMT
RUN echo 'deb http://deb.debian.org/debian stable-backports main' > /etc/apt/sources.list.d/backports.list # buildkit
```

-	Layers:
	-	`sha256:1568d293f6eaaef970da42e362f4d6d2125ca25281b0bdd35ea9565040f715b4`  
		Last Modified: Tue, 24 Nov 2026 03:39:29 GMT  
		Size: 47.6 MB (47570817 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c811c7a1cd685f92164bdf696841f2781ca81919a32134f47b03860ab78ff713`  
		Last Modified: Tue, 24 Nov 2026 04:12:48 GMT  
		Size: 221.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `debian:stable-backports` - unknown; unknown

```console
$ docker pull debian@sha256:f6b19cce4c31c57719dbcf4983497287fd41892142dd06f796f7761b8d1da3d1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3188880 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f5a0366e919a8f3e83df45403f5f6cf12b74f2780c4fa107cf73d5ce9e029a07`

```dockerfile
```

-	Layers:
	-	`sha256:4d07564f9360fd1b157adb552572e4a7fc139edf0a3bbf90850ecfd2b3ff7c54`  
		Last Modified: Tue, 24 Nov 2026 04:12:48 GMT  
		Size: 3.2 MB (3183041 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8e24ab31931841f881968aac66d34de26c582c153d450f4ab2923131d343eb98`  
		Last Modified: Tue, 24 Nov 2026 04:12:48 GMT  
		Size: 5.8 KB (5839 bytes)  
		MIME: application/vnd.in-toto+json

### `debian:stable-backports` - linux; arm variant v7

```console
$ docker pull debian@sha256:9ce3effc94a51d59a84d8c79ddad0c3cafb57d790716adf8ca72868dae0f583a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **45.8 MB (45839024 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e44799f6fdb01cbef32f0f40ec78944d77b5b46d178a83ff8f9cf5c13b99b212`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'stable' '@1795392000'
# Tue, 24 Nov 2026 04:13:21 GMT
RUN echo 'deb http://deb.debian.org/debian stable-backports main' > /etc/apt/sources.list.d/backports.list # buildkit
```

-	Layers:
	-	`sha256:d871dc858683a7f202387170b6827f92121ea961f8dd46b20150e1e082164e55`  
		Last Modified: Tue, 24 Nov 2026 03:40:14 GMT  
		Size: 45.8 MB (45838801 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9575b83befaefa2caf7aab673970a7d445847ab684751e8dfc3d6d75de962e22`  
		Last Modified: Tue, 24 Nov 2026 04:13:28 GMT  
		Size: 223.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `debian:stable-backports` - unknown; unknown

```console
$ docker pull debian@sha256:f8d0495fd81b9eb190ebe900bfe2a757c2bcd081df131a334a0d232ff2968eb5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3187318 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d5c0a2b11915bdcbceeb7e9f298f676731ef14f13d84d558206287729753978f`

```dockerfile
```

-	Layers:
	-	`sha256:ddffd4382ef65df33f6ae61f2dc7225333c3c9f8162eb883596a883cc2762b03`  
		Last Modified: Tue, 24 Nov 2026 04:13:28 GMT  
		Size: 3.2 MB (3181478 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9530045af98f6b256549fb6a9e7a2c15085a812281149190dae3979ba6a32649`  
		Last Modified: Tue, 24 Nov 2026 04:13:28 GMT  
		Size: 5.8 KB (5840 bytes)  
		MIME: application/vnd.in-toto+json

### `debian:stable-backports` - linux; arm64 variant v8

```console
$ docker pull debian@sha256:130c1e4d76280518fdc99415fb9cafae565157b1906449e654bc6b5a2e624e5b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **49.9 MB (49868285 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f4f1fc4bdcb9ed22fda4448fc0a8923055183865df2f2c2438da98b07741fc54`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'stable' '@1797552000'
# Sat, 19 Dec 2026 02:12:49 GMT
RUN echo 'deb http://deb.debian.org/debian stable-backports main' > /etc/apt/sources.list.d/backports.list # buildkit
```

-	Layers:
	-	`sha256:ab21c80ad5576ae63494b9b50201c8623494eb177332d9d35f50441dc66c3ff4`  
		Last Modified: Sat, 19 Dec 2026 01:16:07 GMT  
		Size: 49.9 MB (49868064 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5f89769f73a5858363ddc3caf75985625b82e018dd56d1cf99c9d528c5e23a18`  
		Last Modified: Sat, 19 Dec 2026 02:12:55 GMT  
		Size: 221.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `debian:stable-backports` - unknown; unknown

```console
$ docker pull debian@sha256:85a11c4f0949b6de3038ef2a320e2d76d5b631fa2dd742424c434718e399c489
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3198080 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:67cb4baecc83008fa1d1bf11e88d505514a2a770b24abc652ef1957d92bcdaed`

```dockerfile
```

-	Layers:
	-	`sha256:009c59773c0888e4c0844a4a36d3242aece0bd1e2df54ce932dfaa5fee397e06`  
		Last Modified: Sat, 19 Dec 2026 02:12:55 GMT  
		Size: 3.2 MB (3192228 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0ba45f108320c9239b663af87c07dcbc2130acef36c1cc9afe2ddd3bdadcd231`  
		Last Modified: Sat, 19 Dec 2026 02:12:55 GMT  
		Size: 5.9 KB (5852 bytes)  
		MIME: application/vnd.in-toto+json

### `debian:stable-backports` - linux; 386

```console
$ docker pull debian@sha256:21a1f945f98a1215aa463c99e77ea6e6bd02148e7d9066fa7f9ac26f1da8284c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **50.9 MB (50925665 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:15d7a22f8296eef148fffefb8a248808904acaf43cade916e60f0c1d637ab776`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'stable' '@1795392000'
# Tue, 24 Nov 2026 04:13:26 GMT
RUN echo 'deb http://deb.debian.org/debian stable-backports main' > /etc/apt/sources.list.d/backports.list # buildkit
```

-	Layers:
	-	`sha256:7f382cdfb62067cf7428699e7d42273bcfacd90224c427e6ff545d09ff98ac2c`  
		Last Modified: Tue, 24 Nov 2026 03:40:18 GMT  
		Size: 50.9 MB (50925442 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:51d9d05aa91383f0debca6157bdd63a1b63916c5e72d0d4248599342bb2ed667`  
		Last Modified: Tue, 24 Nov 2026 04:13:33 GMT  
		Size: 223.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `debian:stable-backports` - unknown; unknown

```console
$ docker pull debian@sha256:042a193c3d7566cb6eec90b90859baa2e14bbc2a453d90541ee1d19298f2be47
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3183075 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e621b7669db594fb584749b7cba31f396adfb0e219588b7a8df65e4066f65871`

```dockerfile
```

-	Layers:
	-	`sha256:9bc8d39f3c997a6bd6d2ef29f1bd45c01e63131d4ef7bd7c997ad13956d1ee67`  
		Last Modified: Tue, 24 Nov 2026 04:13:33 GMT  
		Size: 3.2 MB (3177308 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:91a31108c42e2ac07e657ab46721fd91e4eeab5cbc0b680d0ac8bf9937695f2a`  
		Last Modified: Tue, 24 Nov 2026 04:13:33 GMT  
		Size: 5.8 KB (5767 bytes)  
		MIME: application/vnd.in-toto+json

### `debian:stable-backports` - linux; ppc64le

```console
$ docker pull debian@sha256:6cd3b611100493b4a1833ef01362e04c22697c5b468b4ea6c3a72e61092f2403
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **53.2 MB (53230065 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2741feef434037c6fc942eb3c3143f53b3756065b9ea1e3ea0f4b9ea56f6fcba`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'stable' '@1795392000'
# Tue, 24 Nov 2026 04:12:40 GMT
RUN echo 'deb http://deb.debian.org/debian stable-backports main' > /etc/apt/sources.list.d/backports.list # buildkit
```

-	Layers:
	-	`sha256:1523d25c917e0b232c93dd6ab465716bfc3d031b8c3857f2c53e572bb4b5cd0f`  
		Last Modified: Tue, 24 Nov 2026 03:41:37 GMT  
		Size: 53.2 MB (53229842 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fbd3c995c0fbc782df83e333736528d6f7ba474aa587b52ae38161072c91442a`  
		Last Modified: Tue, 24 Nov 2026 04:12:56 GMT  
		Size: 223.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `debian:stable-backports` - unknown; unknown

```console
$ docker pull debian@sha256:4b05151199966a5545117449435b93fe52e5408b53e722fc06598fd8fbdd0f07
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3189423 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:297db8b600ce15b696b2b3f37b5bc1c33477f45173bd88e1c21b03af2762b3ae`

```dockerfile
```

-	Layers:
	-	`sha256:1d1df1fc973a71983bb6da4bbb60823c049d321afea492d9763f0a8050ca746b`  
		Last Modified: Tue, 24 Nov 2026 04:12:56 GMT  
		Size: 3.2 MB (3183613 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4425a755b2b2208888fe88b9272bdad6c2a1268d0c064f8190e1f9343b32aacb`  
		Last Modified: Tue, 24 Nov 2026 04:12:56 GMT  
		Size: 5.8 KB (5810 bytes)  
		MIME: application/vnd.in-toto+json

### `debian:stable-backports` - linux; riscv64

```console
$ docker pull debian@sha256:5983a2a5b5c26cea87cbf0a2086a2b3f8ff7d820f8c548334552d376e51c3283
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **47.9 MB (47895361 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2c415b0bc09655ff1900d5b78384dc773932a242410ebf9cff53743d9b516895`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'stable' '@1795392000'
# Wed, 25 Nov 2026 17:24:10 GMT
RUN echo 'deb http://deb.debian.org/debian stable-backports main' > /etc/apt/sources.list.d/backports.list # buildkit
```

-	Layers:
	-	`sha256:5f5b32ec17ea44edbdf868811b3007d6972532eb96e0b2d68e5aa5ebba8fe192`  
		Last Modified: Tue, 24 Nov 2026 03:48:21 GMT  
		Size: 47.9 MB (47895138 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:73d3d3a6eabe899de489c3ac6b4caeb8da4a1db7ab570926f1d3845e605f7f06`  
		Last Modified: Wed, 25 Nov 2026 17:25:14 GMT  
		Size: 223.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `debian:stable-backports` - unknown; unknown

```console
$ docker pull debian@sha256:df76041d1144641720f7320c9f65e96fd3b6c47a69f28863edb3f912866736d3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3178235 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:91a952b798f2495bbed818f17fbd1a061a79ce1870304f55c1c435fc569aedad`

```dockerfile
```

-	Layers:
	-	`sha256:caa4bcb49309ba182727c7635fa9ce61cf88790aa16b02d3293d22b5d20274a7`  
		Last Modified: Wed, 25 Nov 2026 17:25:15 GMT  
		Size: 3.2 MB (3172425 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:bc9d15daffc2cfcc83a0d8810e07bd8683df8fb9da8cd34c0577a8d58d3f01c1`  
		Last Modified: Wed, 25 Nov 2026 17:25:14 GMT  
		Size: 5.8 KB (5810 bytes)  
		MIME: application/vnd.in-toto+json

### `debian:stable-backports` - linux; s390x

```console
$ docker pull debian@sha256:f1bea65794cf6f93c8834288b0136e9b4706002a10a5d0aed85033736bb3a6ad
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **49.5 MB (49482918 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:522cbf5a76551aa0ccfa7c976d4b7f944971388cd5d193cac24c9b07e42c752a`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'stable' '@1795392000'
# Tue, 24 Nov 2026 04:11:51 GMT
RUN echo 'deb http://deb.debian.org/debian stable-backports main' > /etc/apt/sources.list.d/backports.list # buildkit
```

-	Layers:
	-	`sha256:c907268c8d104324a17c9b052b5829f8e76376596e57551e9f35d16506402693`  
		Last Modified: Tue, 24 Nov 2026 03:39:33 GMT  
		Size: 49.5 MB (49482695 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6914843f429f454f2850fd82eeeebe61c9ecba8018e1e0db8be028fbdba5130f`  
		Last Modified: Tue, 24 Nov 2026 04:12:01 GMT  
		Size: 223.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `debian:stable-backports` - unknown; unknown

```console
$ docker pull debian@sha256:fcdfdf858f2812493738eb5a6b91a8765ca54af1bfe945c6c36e125b9e70f21c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3187335 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d0abd3e26c72e6e537a08724df250f7ea64043364ba9328d695af51c3b27e4ad`

```dockerfile
```

-	Layers:
	-	`sha256:f3da1e6e5893f3277a7a86c16f10eb6da52dfa24351e4d82669b8875a0c4fa72`  
		Last Modified: Tue, 24 Nov 2026 04:12:01 GMT  
		Size: 3.2 MB (3181551 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3419850c43894f1995bb867231cbb45ddf5ab9a4ff1297c90d3b135182ca12a9`  
		Last Modified: Tue, 24 Nov 2026 04:12:01 GMT  
		Size: 5.8 KB (5784 bytes)  
		MIME: application/vnd.in-toto+json
