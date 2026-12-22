<!-- THIS FILE IS GENERATED VIA './update-remote.sh' -->

# Tags of `neurodebian`

-	[`neurodebian:bookworm`](#neurodebianbookworm)
-	[`neurodebian:bookworm-non-free`](#neurodebianbookworm-non-free)
-	[`neurodebian:forky`](#neurodebianforky)
-	[`neurodebian:forky-non-free`](#neurodebianforky-non-free)
-	[`neurodebian:jammy`](#neurodebianjammy)
-	[`neurodebian:jammy-non-free`](#neurodebianjammy-non-free)
-	[`neurodebian:latest`](#neurodebianlatest)
-	[`neurodebian:nd`](#neurodebiannd)
-	[`neurodebian:nd-non-free`](#neurodebiannd-non-free)
-	[`neurodebian:nd120`](#neurodebiannd120)
-	[`neurodebian:nd120-non-free`](#neurodebiannd120-non-free)
-	[`neurodebian:nd130`](#neurodebiannd130)
-	[`neurodebian:nd130-non-free`](#neurodebiannd130-non-free)
-	[`neurodebian:nd140`](#neurodebiannd140)
-	[`neurodebian:nd140-non-free`](#neurodebiannd140-non-free)
-	[`neurodebian:nd22.04`](#neurodebiannd2204)
-	[`neurodebian:nd22.04-non-free`](#neurodebiannd2204-non-free)
-	[`neurodebian:nd24.04`](#neurodebiannd2404)
-	[`neurodebian:nd24.04-non-free`](#neurodebiannd2404-non-free)
-	[`neurodebian:nd26.04`](#neurodebiannd2604)
-	[`neurodebian:nd26.04-non-free`](#neurodebiannd2604-non-free)
-	[`neurodebian:noble`](#neurodebiannoble)
-	[`neurodebian:noble-non-free`](#neurodebiannoble-non-free)
-	[`neurodebian:non-free`](#neurodebiannon-free)
-	[`neurodebian:resolute`](#neurodebianresolute)
-	[`neurodebian:resolute-non-free`](#neurodebianresolute-non-free)
-	[`neurodebian:sid`](#neurodebiansid)
-	[`neurodebian:sid-non-free`](#neurodebiansid-non-free)
-	[`neurodebian:trixie`](#neurodebiantrixie)
-	[`neurodebian:trixie-non-free`](#neurodebiantrixie-non-free)

## `neurodebian:bookworm`

```console
$ docker pull neurodebian@sha256:cc56cb6d20eb96680a9f5103f2d375f0926cac762b8a770b1003aa7e0b4c0a8e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown

### `neurodebian:bookworm` - linux; amd64

```console
$ docker pull neurodebian@sha256:aeeffedb1a82db22593528962d62be37f314d966fa7a2f450fee8559ea14cbfe
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **59.9 MB (59903097 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:688d5993724d6247d979d01a0e0d05d52bea8c0418bb03b942aec4161b39a5a9`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:43:38 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:43:38 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys DD95CC430502E37EF840ACEEA5D32F012649A5A9 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor DD95CC430502E37EF840ACEEA5D32F012649A5A9 > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Sat, 19 Dec 2026 02:43:38 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian bookworm main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel bookworm main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Sat, 19 Dec 2026 02:43:41 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:7a0f09ed50fc45b7720dfd8e71b473402e44de0efabdc9f035e153a488a19033`  
		Last Modified: Sat, 19 Dec 2026 01:15:57 GMT  
		Size: 48.5 MB (48533776 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4337feb71f171b4a49f0d3f89121e198d78cf97233e1190774c4e8949f37de73`  
		Last Modified: Sat, 19 Dec 2026 02:43:48 GMT  
		Size: 11.3 MB (11273703 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:627e0c09e13b84f7ea2b968c47f804c7161a0086c44ad897cdc6173c6873bb0e`  
		Last Modified: Sat, 19 Dec 2026 02:43:48 GMT  
		Size: 1.9 KB (1899 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5d1d92a53728691774c84ec641d160e2e1573383d163cb8ce7649fd225e7bac3`  
		Last Modified: Sat, 19 Dec 2026 02:43:48 GMT  
		Size: 272.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d0f2fa9c249c5e30f7d3fb9bbe5ea8c82b8f851a48c11399540550d0ce2062d7`  
		Last Modified: Sat, 19 Dec 2026 02:43:48 GMT  
		Size: 93.4 KB (93447 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:bookworm` - unknown; unknown

```console
$ docker pull neurodebian@sha256:08e98e56099efbf5b5773c964287c60ae099dcc6f6ff7aaae5453548a6f7f481
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.1 MB (4116337 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5f0a300db38a0aa8b55a250b600b7a436efb8d79a879cad48dd107ef2a47ef20`

```dockerfile
```

-	Layers:
	-	`sha256:16cdd7069f50ae4464f1ad3393568d0369e454a75d1ea1218858046987369bb8`  
		Last Modified: Sat, 19 Dec 2026 02:43:48 GMT  
		Size: 4.1 MB (4102372 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:cac21cb0afd6354f60e12f48cc57e1d8df0547ac02749b287ed15ae3a03fc038`  
		Last Modified: Sat, 19 Dec 2026 02:43:48 GMT  
		Size: 14.0 KB (13965 bytes)  
		MIME: application/vnd.in-toto+json

### `neurodebian:bookworm` - linux; arm64 variant v8

```console
$ docker pull neurodebian@sha256:152e1eb1ef89d3bc88c2cbba10452fff757174d6ce943cbadece43e2075dd8bf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **59.8 MB (59780116 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c2983be4f6c3c33287e411a532814a58acffb929733407eb8c850b682b96b98b`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:47:51 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:47:52 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys DD95CC430502E37EF840ACEEA5D32F012649A5A9 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor DD95CC430502E37EF840ACEEA5D32F012649A5A9 > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Sat, 19 Dec 2026 02:47:52 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian bookworm main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel bookworm main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Sat, 19 Dec 2026 02:47:55 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:100f19ce285856fb5d4ea208918929481fc18e73f4b87af515524504594d85d7`  
		Last Modified: Sat, 19 Dec 2026 01:15:51 GMT  
		Size: 48.4 MB (48431337 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:55b125efe6e64803db0a5f5533833a7f1010aa9dcdee86656b410ccedef65c10`  
		Last Modified: Sat, 19 Dec 2026 02:48:06 GMT  
		Size: 11.3 MB (11253012 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7df00aa3810d8c37a52585c63be9b03f1c3817067e25e15358a629de71943e14`  
		Last Modified: Sat, 19 Dec 2026 02:48:06 GMT  
		Size: 1.9 KB (1901 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cb38c4419db53ee20ab8d69890796397eaf16b3636392332dcec34e586c1809a`  
		Last Modified: Sat, 19 Dec 2026 02:48:06 GMT  
		Size: 271.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:45663f3eecc92d2985d4fdfc45f19c7f9f8503536e1ae19f6f7d87c1ec6fbb4a`  
		Last Modified: Sat, 19 Dec 2026 02:48:06 GMT  
		Size: 93.6 KB (93595 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:bookworm` - unknown; unknown

```console
$ docker pull neurodebian@sha256:5b195830f8f4e58db12576dd76fbd61cb9dbd8fcd30ed6e2a930f1ace66b551c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.1 MB (4116704 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:48db4cdcd5eecb7b30ad07dd45d79097ca22ec808091242030e863cee99f234f`

```dockerfile
```

-	Layers:
	-	`sha256:990b0c9cedd8aa043208b6a7ab62cf619340c7f6ed5c8eef292d608ce016ba5c`  
		Last Modified: Sat, 19 Dec 2026 02:48:06 GMT  
		Size: 4.1 MB (4102614 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:862eec4352b36ca8814b27b02241f53070736f5556fb9230af8b807a9ce26ae9`  
		Last Modified: Sat, 19 Dec 2026 02:48:05 GMT  
		Size: 14.1 KB (14090 bytes)  
		MIME: application/vnd.in-toto+json

### `neurodebian:bookworm` - linux; 386

```console
$ docker pull neurodebian@sha256:6115ae04928c6a30a26c909d30373c339176e26cab8d9496e084bc0b74a537f6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **61.3 MB (61305590 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c5e21198821a37c1cb37135649813f9f1eef4b56894649b3e76f819e79740b4b`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:43:46 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:43:46 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys DD95CC430502E37EF840ACEEA5D32F012649A5A9 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor DD95CC430502E37EF840ACEEA5D32F012649A5A9 > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Sat, 19 Dec 2026 02:43:46 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian bookworm main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel bookworm main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Sat, 19 Dec 2026 02:43:49 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:7c43c7c39ec52ac0a1c2030ba9fad46d160831a4a01f51cad33512e855da174e`  
		Last Modified: Sat, 19 Dec 2026 01:16:07 GMT  
		Size: 49.5 MB (49515737 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:300d545ea0ec3bfeedb9bb6c52fd0b7e8e12e0ee3ebd5f2f45a0bc0f92c3e44a`  
		Last Modified: Sat, 19 Dec 2026 02:43:57 GMT  
		Size: 11.7 MB (11694201 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:289cacdeb601757208eb0f16d348a4c809e16b4ba9bbab2f7855e415eb7ac01b`  
		Last Modified: Sat, 19 Dec 2026 02:43:57 GMT  
		Size: 1.9 KB (1899 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b6bc5d8958756bc7169dd086ef46c7946379afb65d40bfc8c45ee86df55de9e1`  
		Last Modified: Sat, 19 Dec 2026 02:43:56 GMT  
		Size: 272.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d8fd2bb0ae9864ae3aa22d3ab874c49c1472ee81289c7603b6c8b62e81f16bfe`  
		Last Modified: Sat, 19 Dec 2026 02:43:57 GMT  
		Size: 93.5 KB (93481 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:bookworm` - unknown; unknown

```console
$ docker pull neurodebian@sha256:2acda32c3c1bd9f45eee43f39f8293022ac775c6e0377341fa221c530a478281
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.1 MB (4114171 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0c956b2f9e6f1ab4f1531951e47f3a8296bbf85b6e3e67a0a437cf23c105ad24`

```dockerfile
```

-	Layers:
	-	`sha256:bf0d7f2aebed3ce85b2264276cfdab2d459aa3eafd30721f974d0419e545767d`  
		Last Modified: Sat, 19 Dec 2026 02:43:57 GMT  
		Size: 4.1 MB (4100234 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d07466e01ce7d7c37fca853b629e610b5c9726f06bd1cb7fd29ad1347440adb4`  
		Last Modified: Sat, 19 Dec 2026 02:43:56 GMT  
		Size: 13.9 KB (13937 bytes)  
		MIME: application/vnd.in-toto+json

## `neurodebian:bookworm-non-free`

```console
$ docker pull neurodebian@sha256:b47f1cd83e7e4a9ae54c32edbdd83884bc2df1e31496eccb299dbb886aa93e84
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown

### `neurodebian:bookworm-non-free` - linux; amd64

```console
$ docker pull neurodebian@sha256:5fb016ab8f654d190beaa66cf6327cc510202ea00ddd2150180b5ba155a5ebba
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **59.9 MB (59903574 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ea200df77bb6166b11173c11c4f574a8b2688c7fbd6ad191fac2336c47621d8b`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:43:51 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:43:51 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys DD95CC430502E37EF840ACEEA5D32F012649A5A9 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor DD95CC430502E37EF840ACEEA5D32F012649A5A9 > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Sat, 19 Dec 2026 02:43:51 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian bookworm main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel bookworm main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Sat, 19 Dec 2026 02:43:54 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:43:54 GMT
RUN [ -e /etc/apt/sources.list.d/debian.sources ] && srcs=/etc/apt/sources.list.d/debian.sources || srcs=/etc/apt/sources.list; sed -i -e 's,main *$,main contrib non-free,g' /etc/apt/sources.list.d/neurodebian.sources.list $srcs # buildkit
```

-	Layers:
	-	`sha256:7a0f09ed50fc45b7720dfd8e71b473402e44de0efabdc9f035e153a488a19033`  
		Last Modified: Sat, 19 Dec 2026 01:15:57 GMT  
		Size: 48.5 MB (48533776 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a63f1d1bee243a354b128716d6128c9514dcc9177b0a9d5666a39a6fd85b46d7`  
		Last Modified: Sat, 19 Dec 2026 02:44:00 GMT  
		Size: 11.3 MB (11273735 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:45d815a1f83d96d492f1621918d198fe5a1fbe4612d7c21da82a9fa580934bae`  
		Last Modified: Sat, 19 Dec 2026 02:44:00 GMT  
		Size: 1.9 KB (1899 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d7917cff4f5dbbcd6a057d801b47cff27ec2e800205e5d62593c1ddecb9d6add`  
		Last Modified: Sat, 19 Dec 2026 02:44:00 GMT  
		Size: 273.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:58a192e340ca97fa60ea0506141d690d9292f90dec0e4f98d3569a356455a427`  
		Last Modified: Sat, 19 Dec 2026 02:44:00 GMT  
		Size: 93.4 KB (93442 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:632bf4c06f3dc7d043e32e2cb6d4fe32beac7a4b694d01a543d9cbb283d3b60f`  
		Last Modified: Sat, 19 Dec 2026 02:44:01 GMT  
		Size: 449.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:bookworm-non-free` - unknown; unknown

```console
$ docker pull neurodebian@sha256:d9b2dea52a937b6a72a1a9ddd76c31bac7dda74fb8584b26f1b383b21f095851
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.1 MB (4118400 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b007ac72172c430d7c4e038b28575f6868001abb652e694b2190a1a511db7696`

```dockerfile
```

-	Layers:
	-	`sha256:7c7c306f7ad296e9838adb795f0cd5ac19a7065da25735ecd0e67bd0ecee8284`  
		Last Modified: Sat, 19 Dec 2026 02:44:00 GMT  
		Size: 4.1 MB (4102408 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:969bdbd771531f2913156056ff4ab9762ef214e561ae62d2c8f4653a47daa0f8`  
		Last Modified: Sat, 19 Dec 2026 02:44:00 GMT  
		Size: 16.0 KB (15992 bytes)  
		MIME: application/vnd.in-toto+json

### `neurodebian:bookworm-non-free` - linux; arm64 variant v8

```console
$ docker pull neurodebian@sha256:edfc25a95e182aa6592d4039417aaf2403023372a933b0856e4a53e660c00537
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **59.8 MB (59780618 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:93e1aa0b345396ea002e0a016eb73b9bf7b75e78a0be767a2e82ee3ee13c00de`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:48:03 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:48:03 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys DD95CC430502E37EF840ACEEA5D32F012649A5A9 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor DD95CC430502E37EF840ACEEA5D32F012649A5A9 > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Sat, 19 Dec 2026 02:48:03 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian bookworm main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel bookworm main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Sat, 19 Dec 2026 02:48:06 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:48:06 GMT
RUN [ -e /etc/apt/sources.list.d/debian.sources ] && srcs=/etc/apt/sources.list.d/debian.sources || srcs=/etc/apt/sources.list; sed -i -e 's,main *$,main contrib non-free,g' /etc/apt/sources.list.d/neurodebian.sources.list $srcs # buildkit
```

-	Layers:
	-	`sha256:100f19ce285856fb5d4ea208918929481fc18e73f4b87af515524504594d85d7`  
		Last Modified: Sat, 19 Dec 2026 01:15:51 GMT  
		Size: 48.4 MB (48431337 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:37c5c104b644147cb5c912165d58cf04672722f078b6c88c04a87cfa6805b2f7`  
		Last Modified: Sat, 19 Dec 2026 02:48:14 GMT  
		Size: 11.3 MB (11253048 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:994bd85eb8597395e7345354c299e47036f769e4166b82cb9b3c12643d416aa1`  
		Last Modified: Sat, 19 Dec 2026 02:48:13 GMT  
		Size: 1.9 KB (1899 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ea5cbb5c36621d7dbd673813e937619c4f5121c59c255e34dd58338f12e649d7`  
		Last Modified: Sat, 19 Dec 2026 02:48:13 GMT  
		Size: 271.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d85b680c05eeaa30bde3aba487b521bbdb6aaff6cbebbcb595916f1a2fc8d962`  
		Last Modified: Sat, 19 Dec 2026 02:48:14 GMT  
		Size: 93.6 KB (93612 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:22e6874b0475bd3b4f8b66652605a8a2ae17a2e819f6adce071cf88948127c79`  
		Last Modified: Sat, 19 Dec 2026 02:48:14 GMT  
		Size: 451.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:bookworm-non-free` - unknown; unknown

```console
$ docker pull neurodebian@sha256:ca16e5e6e4af0c6013ffc84d52bf8afa9a080e2ed60ce970cb8faaa87d5e0426
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.1 MB (4118782 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:81a6099c600952e10901ef4b6ea1bad292f626477146b1961a222e909d5f5fa4`

```dockerfile
```

-	Layers:
	-	`sha256:820fe125c817d32baeb0736f2e9d27e62f8521f3151c616fccbff1711e004737`  
		Last Modified: Sat, 19 Dec 2026 02:48:14 GMT  
		Size: 4.1 MB (4102650 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b1a31cca8d5cdd1d646168f9106a276ce1ca2ca26c519da7e6a3e955741242e0`  
		Last Modified: Sat, 19 Dec 2026 02:48:13 GMT  
		Size: 16.1 KB (16132 bytes)  
		MIME: application/vnd.in-toto+json

### `neurodebian:bookworm-non-free` - linux; 386

```console
$ docker pull neurodebian@sha256:295be8cd621566704ac950d637b38c3e31c7e51aedba411bc9f2b210b518cb38
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **61.3 MB (61305994 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:399f95440f7e0adfceceb7abfa0365133ca12c9f5c0918f8338aa014778d4ca5`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:43:45 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:43:46 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys DD95CC430502E37EF840ACEEA5D32F012649A5A9 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor DD95CC430502E37EF840ACEEA5D32F012649A5A9 > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Sat, 19 Dec 2026 02:43:46 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian bookworm main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel bookworm main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Sat, 19 Dec 2026 02:43:49 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:43:49 GMT
RUN [ -e /etc/apt/sources.list.d/debian.sources ] && srcs=/etc/apt/sources.list.d/debian.sources || srcs=/etc/apt/sources.list; sed -i -e 's,main *$,main contrib non-free,g' /etc/apt/sources.list.d/neurodebian.sources.list $srcs # buildkit
```

-	Layers:
	-	`sha256:7c43c7c39ec52ac0a1c2030ba9fad46d160831a4a01f51cad33512e855da174e`  
		Last Modified: Sat, 19 Dec 2026 01:16:07 GMT  
		Size: 49.5 MB (49515737 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3c1ee480f3b012213fb121b1223bedfe7ead6c799fdf629ed40a9e86a4753d1c`  
		Last Modified: Sat, 19 Dec 2026 02:43:57 GMT  
		Size: 11.7 MB (11694178 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:58525efd733e2f5e788b4969bf0bb4d740867f4f5584b8896883e5acb962aff0`  
		Last Modified: Sat, 19 Dec 2026 02:43:57 GMT  
		Size: 1.9 KB (1902 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b6bc5d8958756bc7169dd086ef46c7946379afb65d40bfc8c45ee86df55de9e1`  
		Last Modified: Sat, 19 Dec 2026 02:43:56 GMT  
		Size: 272.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:85241a3aac7d539caa4894b2d4f21ebc93b89f9b34b9037fcc98b1ce3867dd12`  
		Last Modified: Sat, 19 Dec 2026 02:43:57 GMT  
		Size: 93.5 KB (93456 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c76f434140c23b4c016d081ca00ad2c0e16aab5b48861c24d753a8d6f4ba62e3`  
		Last Modified: Sat, 19 Dec 2026 02:43:58 GMT  
		Size: 449.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:bookworm-non-free` - unknown; unknown

```console
$ docker pull neurodebian@sha256:c2e48345098d0a7b2cd93ff72d2ce4016e4ade363ac04f25019f1d91092633a6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.1 MB (4116232 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:38ccea39aac65262a43783ee2d62252d6f9f28d36f3bb57cb89235d5e9ff0ce5`

```dockerfile
```

-	Layers:
	-	`sha256:91c9ad1e06e68d9a26646dfdbd72a043f5779b4fd59e6149e3dec939535c347d`  
		Last Modified: Sat, 19 Dec 2026 02:43:57 GMT  
		Size: 4.1 MB (4100270 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2655986768218023f80e649bd8ef83439f96224119fc3e1bf385fba681a4965b`  
		Last Modified: Sat, 19 Dec 2026 02:43:57 GMT  
		Size: 16.0 KB (15962 bytes)  
		MIME: application/vnd.in-toto+json

## `neurodebian:forky`

```console
$ docker pull neurodebian@sha256:c0b06f43973c7c5a3d2d69782709fb087db7dd67c8beca434f0d5fe7ed3f6c0f
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown

### `neurodebian:forky` - linux; amd64

```console
$ docker pull neurodebian@sha256:5bd1e0c3f3a2c9cdb017a4b832d57a8a7a63ae510c116216e9b579fbdcffe7dc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **63.2 MB (63158168 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4ec2cf80a03fd35627d0f484a5f51c680a9ff46d3c484fdbde298921bea75d2e`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'forky' '@1797552000'
# Sat, 19 Dec 2026 02:44:13 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:44:14 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4E9A2E702A23C7C882574536439754ED1F42AA2C 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor 4E9A2E702A23C7C882574536439754ED1F42AA2C > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Sat, 19 Dec 2026 02:44:14 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian forky main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel forky main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Sat, 19 Dec 2026 02:44:17 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:2cab2f559d6a3eeb67c6481aad8aa9d71ff49bc1ee81be5647a0ec7d71b623d0`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 51.1 MB (51091888 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:057d1ea652e2e7178b17e3f08cab8a9d6920f00fc8c6844ce8dc393021e5d0ed`  
		Last Modified: Sat, 19 Dec 2026 02:44:24 GMT  
		Size: 12.0 MB (11972344 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9a4d0fed3201f97270d81f5e12d3969a36c6649e89cac5c3c53366e3eef76dde`  
		Last Modified: Sat, 19 Dec 2026 02:44:24 GMT  
		Size: 2.6 KB (2636 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f7fa77ccf66526435eedee6681b230333a25049a9f6cd54f13b149c4745d7d6`  
		Last Modified: Sat, 19 Dec 2026 02:44:24 GMT  
		Size: 270.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8d2a3ac2c5c75453330a5e44a2abf94b4391544881de0387b23e5fd39632e232`  
		Last Modified: Sat, 19 Dec 2026 02:44:24 GMT  
		Size: 91.0 KB (91030 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:forky` - unknown; unknown

```console
$ docker pull neurodebian@sha256:052ff1d3e1f5d9049a07e1d0884a07d9f270873a8fb998fbe466914970326d03
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.6 MB (3644877 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4834d62dffb7120a6552d2f7ca53be97be7ea28ecf6a3b39a76dc0e6a8011a4f`

```dockerfile
```

-	Layers:
	-	`sha256:37a39851d09174f14d8fc8b9281fe44e003ce344629b9a7e515c1a4a03985cd1`  
		Last Modified: Sat, 19 Dec 2026 02:44:24 GMT  
		Size: 3.6 MB (3630945 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e3b58f66d3dde2e4cc90fc2d2996d745b6653c561082af48989777eb78bee7c2`  
		Last Modified: Sat, 19 Dec 2026 02:44:24 GMT  
		Size: 13.9 KB (13932 bytes)  
		MIME: application/vnd.in-toto+json

### `neurodebian:forky` - linux; arm64 variant v8

```console
$ docker pull neurodebian@sha256:335ee5dfe2bdaa4c09588f8f7c1088da825c824a82b2acc70763cc943bbd3181
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **61.7 MB (61654398 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7c4c93971a90a418f6fe9a9adb9a8daf5610105dd005297ed473e382a01df04b`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'forky' '@1797552000'
# Sat, 19 Dec 2026 02:48:34 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:48:34 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4E9A2E702A23C7C882574536439754ED1F42AA2C 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor 4E9A2E702A23C7C882574536439754ED1F42AA2C > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Sat, 19 Dec 2026 02:48:34 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian forky main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel forky main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Sat, 19 Dec 2026 02:48:38 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:c879162ea2af92b7d1398ed6b59d616d73443807eaed17d985d02f99f4e274ab`  
		Last Modified: Sat, 19 Dec 2026 01:17:20 GMT  
		Size: 50.2 MB (50183610 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:55f2e4a7c43d6904bab115e193b2fda31638083fe7b1c00cc4f2af3d615597d0`  
		Last Modified: Sat, 19 Dec 2026 02:48:47 GMT  
		Size: 11.4 MB (11376397 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b5626e4dd85c6f68a8862eab491bf52c796ecf34eef8343280614d56cd713780`  
		Last Modified: Sat, 19 Dec 2026 02:48:47 GMT  
		Size: 2.6 KB (2632 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:513454e6a8556ba5dff931c5ebec5d33812f9fadcb358d2482615e3bf4bcaf92`  
		Last Modified: Sat, 19 Dec 2026 02:48:47 GMT  
		Size: 270.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:14ae05d27c10dd6634fb58af49b8e7e524c099abe5177cef8b263cbe12bcc72a`  
		Last Modified: Sat, 19 Dec 2026 02:48:47 GMT  
		Size: 91.5 KB (91489 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:forky` - unknown; unknown

```console
$ docker pull neurodebian@sha256:874f31d71c290cdaa0848fe5a2c5c4eb7e29d279b759aac702e52d74b136e2e2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.6 MB (3647993 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a3104875a997d3b8e8d567e7398b0e2c6422b5259617ecc22b417a6e79c5bb4d`

```dockerfile
```

-	Layers:
	-	`sha256:6dfabf66dd2df04d2870458bcd6149d43806e07d32e00f452daa4f99a57afd5e`  
		Last Modified: Sat, 19 Dec 2026 02:48:47 GMT  
		Size: 3.6 MB (3633936 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9da667ac0b38ff12b1306e89fa3b33f1cf0ddc876a87895ca55a9210ffe6b357`  
		Last Modified: Sat, 19 Dec 2026 02:48:47 GMT  
		Size: 14.1 KB (14057 bytes)  
		MIME: application/vnd.in-toto+json

### `neurodebian:forky` - linux; 386

```console
$ docker pull neurodebian@sha256:efb0099d65a0b289c8c0012cad6fcb804866579e551fc34d91d0166972a3599c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **64.4 MB (64376940 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a48a30cda0b4a826c15a5bf94d86d1139f7fec87af0cf8e5ca4993f85264f889`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'forky' '@1797552000'
# Sat, 19 Dec 2026 02:44:11 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:44:12 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4E9A2E702A23C7C882574536439754ED1F42AA2C 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor 4E9A2E702A23C7C882574536439754ED1F42AA2C > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Sat, 19 Dec 2026 02:44:12 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian forky main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel forky main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Sat, 19 Dec 2026 02:44:16 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:5272edad4ac362f2d18b77cbd49d6e7ff9857e57a81e7c99c35039e72557f86c`  
		Last Modified: Sat, 19 Dec 2026 01:16:21 GMT  
		Size: 52.1 MB (52147554 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:963feea72e3720acc359229b9372676c51c31d6d6bebc8bf4b53bd81af9ff741`  
		Last Modified: Sat, 19 Dec 2026 02:44:24 GMT  
		Size: 12.1 MB (12135148 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:069baf7c5f9abe9fe68f480938cb276b0ed414f95874ee5480de72a50fdafbca`  
		Last Modified: Sat, 19 Dec 2026 02:44:23 GMT  
		Size: 2.6 KB (2636 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:27e4773573d1e02da94e503ea7cd3373e3b8b14f5df524f7050ff005c965f27d`  
		Last Modified: Sat, 19 Dec 2026 02:44:23 GMT  
		Size: 271.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:920546ff7757d45c787d5c35e12dca89f591fc51c3c680f81cb64ba878544ba1`  
		Last Modified: Sat, 19 Dec 2026 02:44:23 GMT  
		Size: 91.3 KB (91331 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:forky` - unknown; unknown

```console
$ docker pull neurodebian@sha256:37db4c0bd89d2f68f1101db869efb0123f54fc47383f71f7bfba73bf559d2940
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.6 MB (3642567 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:77962afeb4a442195511bc572dd23e9a90c77b5b0f8fee27d49f7bd1532b8106`

```dockerfile
```

-	Layers:
	-	`sha256:80a2ae9db595f3ee8bc5b5aace91c07473689158f1b3b0f4beb21a592392a294`  
		Last Modified: Sat, 19 Dec 2026 02:44:23 GMT  
		Size: 3.6 MB (3628663 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2fcef67885cd14adb5b365070f6ad2b4be2a89295d0326a54c3e61613b8d4752`  
		Last Modified: Sat, 19 Dec 2026 02:44:23 GMT  
		Size: 13.9 KB (13904 bytes)  
		MIME: application/vnd.in-toto+json

## `neurodebian:forky-non-free`

```console
$ docker pull neurodebian@sha256:8f22e37f09d661cc7d7677d5a05dc275ed83db7c6e2079718d36b691f54b3a09
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown

### `neurodebian:forky-non-free` - linux; amd64

```console
$ docker pull neurodebian@sha256:75749f2efd6e15564c62f3d9a753adc3ce4eb3b13e0420d3dbcc3187a45562cc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **63.2 MB (63158593 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:47076711ce7c7b41f92177e8b2324c99e110821178609680eb644e905d6395e4`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'forky' '@1797552000'
# Sat, 19 Dec 2026 02:44:27 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:44:27 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4E9A2E702A23C7C882574536439754ED1F42AA2C 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor 4E9A2E702A23C7C882574536439754ED1F42AA2C > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Sat, 19 Dec 2026 02:44:27 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian forky main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel forky main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Sat, 19 Dec 2026 02:44:30 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:44:30 GMT
RUN [ -e /etc/apt/sources.list.d/debian.sources ] && srcs=/etc/apt/sources.list.d/debian.sources || srcs=/etc/apt/sources.list; sed -i -e 's,main *$,main contrib non-free,g' /etc/apt/sources.list.d/neurodebian.sources.list $srcs # buildkit
```

-	Layers:
	-	`sha256:2cab2f559d6a3eeb67c6481aad8aa9d71ff49bc1ee81be5647a0ec7d71b623d0`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 51.1 MB (51091888 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:78870d4369244712fc426d2d74fad2f87f68a97a61adda159fea0d0df9fa79ab`  
		Last Modified: Sat, 19 Dec 2026 02:44:38 GMT  
		Size: 12.0 MB (11972351 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f2c2cc1fd1e6635ea9d64c59ad7616323ea5f125a4053b14a43484e811c26e95`  
		Last Modified: Sat, 19 Dec 2026 02:44:38 GMT  
		Size: 2.6 KB (2632 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:101c561610e647eadf3d817a1671e1bd0b71906857c924c5caeabe337bab8082`  
		Last Modified: Sat, 19 Dec 2026 02:44:38 GMT  
		Size: 270.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2a87d5591f2543f93433daf792b332b57ee6b443e7ce7abff0b4177b34b8c03e`  
		Last Modified: Sat, 19 Dec 2026 02:44:38 GMT  
		Size: 91.0 KB (91004 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:160af14ee5660d3c42f888a8c7e6278e92e75c137f4de32f0b94a7920c38837c`  
		Last Modified: Sat, 19 Dec 2026 02:44:39 GMT  
		Size: 448.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:forky-non-free` - unknown; unknown

```console
$ docker pull neurodebian@sha256:ed8796b089437e8ad269d8701281a609099fec3d19795ac5f4d8ae7365890594
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.6 MB (3646940 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:370126475f805a30fa69d86aa820b697600e2efec6ecc73153242c4b3b9c5f4c`

```dockerfile
```

-	Layers:
	-	`sha256:73894d94b292dece84bbec6447f1e428097a255f36535b2f9eb33eddc0ae3297`  
		Last Modified: Sat, 19 Dec 2026 02:44:38 GMT  
		Size: 3.6 MB (3630981 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:87df94672a113ad10a04e7beca90beedc9317e065067d6b65301a32eb4450d59`  
		Last Modified: Sat, 19 Dec 2026 02:44:38 GMT  
		Size: 16.0 KB (15959 bytes)  
		MIME: application/vnd.in-toto+json

### `neurodebian:forky-non-free` - linux; arm64 variant v8

```console
$ docker pull neurodebian@sha256:9ba4244cf3f5729f4990424c806b2affc115c59047dcd69a6bafb81eddb8f588
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **61.7 MB (61654784 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c70829199190c2ae7c242d036b289f2a620d57b3e828b7850cc16f9e0bde3634`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'forky' '@1797552000'
# Sat, 19 Dec 2026 02:48:29 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:48:29 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4E9A2E702A23C7C882574536439754ED1F42AA2C 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor 4E9A2E702A23C7C882574536439754ED1F42AA2C > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Sat, 19 Dec 2026 02:48:29 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian forky main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel forky main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Sat, 19 Dec 2026 02:48:33 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:48:33 GMT
RUN [ -e /etc/apt/sources.list.d/debian.sources ] && srcs=/etc/apt/sources.list.d/debian.sources || srcs=/etc/apt/sources.list; sed -i -e 's,main *$,main contrib non-free,g' /etc/apt/sources.list.d/neurodebian.sources.list $srcs # buildkit
```

-	Layers:
	-	`sha256:c879162ea2af92b7d1398ed6b59d616d73443807eaed17d985d02f99f4e274ab`  
		Last Modified: Sat, 19 Dec 2026 01:17:20 GMT  
		Size: 50.2 MB (50183610 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:12ee14042128745472093ad10d03cc7818479a99909cce5219e87885220a772d`  
		Last Modified: Sat, 19 Dec 2026 02:48:43 GMT  
		Size: 11.4 MB (11376374 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:90fc6cdfd7a3f509d26f7b4949a5ae59a69c99c67ebc5cd71918efeb7899f77a`  
		Last Modified: Sat, 19 Dec 2026 02:48:43 GMT  
		Size: 2.6 KB (2632 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a10170c7c4e894d003758d92e8bab100389bee7b3f40fe132524f8a8a683bf6e`  
		Last Modified: Sat, 19 Dec 2026 02:48:43 GMT  
		Size: 270.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ebfd55786e0605122584e64ee84ff38924e1514ef9816bc0a533ed2891c1ccca`  
		Last Modified: Sat, 19 Dec 2026 02:48:43 GMT  
		Size: 91.5 KB (91450 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ed9ccffae4b3029d4f6831dba423b4bcef00e3c135074f1a16ca95085fea94b7`  
		Last Modified: Sat, 19 Dec 2026 02:48:44 GMT  
		Size: 448.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:forky-non-free` - unknown; unknown

```console
$ docker pull neurodebian@sha256:4e8809388ec35fc728b27d9f5dc2379e1b61a9ec9f158f3a30c1cc8d834d5666
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3650071 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b50e2887aa434cd48d75ba998796d4bb0ea1e1141578482e7fec81733ab77182`

```dockerfile
```

-	Layers:
	-	`sha256:10650153dc0802ee23731f1df2ce6b4071cf8d4715e2566d841a0943ce778677`  
		Last Modified: Sat, 19 Dec 2026 02:48:43 GMT  
		Size: 3.6 MB (3633972 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3ad4ddc036dc3080b924c57de8773be885e4f29219feb437a22a2d4a59fc1191`  
		Last Modified: Sat, 19 Dec 2026 02:48:43 GMT  
		Size: 16.1 KB (16099 bytes)  
		MIME: application/vnd.in-toto+json

### `neurodebian:forky-non-free` - linux; 386

```console
$ docker pull neurodebian@sha256:f6817b11b401fe35845fb9b3aeee7df93132a8af079a39b6ae75afd41a86ab69
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **64.4 MB (64377605 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1d727f9095a71c3a85ebf10e3bced685a9e2cfc80f98fab2932d36c8bf9f1bd3`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'forky' '@1797552000'
# Sat, 19 Dec 2026 02:44:11 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:44:11 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4E9A2E702A23C7C882574536439754ED1F42AA2C 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor 4E9A2E702A23C7C882574536439754ED1F42AA2C > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Sat, 19 Dec 2026 02:44:12 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian forky main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel forky main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Sat, 19 Dec 2026 02:44:16 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:44:16 GMT
RUN [ -e /etc/apt/sources.list.d/debian.sources ] && srcs=/etc/apt/sources.list.d/debian.sources || srcs=/etc/apt/sources.list; sed -i -e 's,main *$,main contrib non-free,g' /etc/apt/sources.list.d/neurodebian.sources.list $srcs # buildkit
```

-	Layers:
	-	`sha256:5272edad4ac362f2d18b77cbd49d6e7ff9857e57a81e7c99c35039e72557f86c`  
		Last Modified: Sat, 19 Dec 2026 01:16:21 GMT  
		Size: 52.1 MB (52147554 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:adb1e92cfa5b77a485796424e7db93e974685f5f8813787184d84fa837efe439`  
		Last Modified: Sat, 19 Dec 2026 02:44:23 GMT  
		Size: 12.1 MB (12135363 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:be736b4729e29a7d649a3bdc5c43f4307ba0cc86776f7437fa4df22be5a76a90`  
		Last Modified: Sat, 19 Dec 2026 02:44:23 GMT  
		Size: 2.6 KB (2632 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bba84689f0f55e2450290f48fd4ac0e17eb31d9846bec89462b714b816f7e6df`  
		Last Modified: Sat, 19 Dec 2026 02:44:23 GMT  
		Size: 273.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:061a62fa17336e4cc49d6082b661775968d6b530869e80227f7187a511ea8ea0`  
		Last Modified: Sat, 19 Dec 2026 02:44:23 GMT  
		Size: 91.3 KB (91338 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b8440bb3981d5c955b7119d4cd3659111eec4e9c9d08d68d4cb01625619a4ff3`  
		Last Modified: Sat, 19 Dec 2026 02:44:24 GMT  
		Size: 445.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:forky-non-free` - unknown; unknown

```console
$ docker pull neurodebian@sha256:27240277f80dfc4bd2a533acc59733b7c477046031469206e6b12df6938c7421
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.6 MB (3644628 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:01f9e0da7f61b6a66331bc465e6b2dc0579d6ba45275d4facf1da5f26206bfd6`

```dockerfile
```

-	Layers:
	-	`sha256:3c0b2a8c6efe0562231d37ffd99908743e8947ef6e52de5a41569fdd1d2c3973`  
		Last Modified: Sat, 19 Dec 2026 02:44:23 GMT  
		Size: 3.6 MB (3628699 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:dfe4918546b51a44b54ddd17dc897d98f124629e9b8ff57cde1d739158caaa63`  
		Last Modified: Sat, 19 Dec 2026 02:44:23 GMT  
		Size: 15.9 KB (15929 bytes)  
		MIME: application/vnd.in-toto+json

## `neurodebian:jammy`

```console
$ docker pull neurodebian@sha256:8511b50169f84e9df5d7216a1136c556d8b6b914e366e0e91a0e94226c647706
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `neurodebian:jammy` - linux; amd64

```console
$ docker pull neurodebian@sha256:b29ea3849f0b4f2a80906c104ed86735d0a803f7c90fbc4951fc88a6a875b1ba
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **33.6 MB (33617352 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e5e3e4fb52d30016ab7a106567e1fb0107a482090a76b1f68243938236419d77`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Mon, 14 Dec 2026 20:14:08 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:14:08 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:14:08 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:14:13 GMT
ADD file:ce53e00103d03b64ec318929664474576ed41d42faedfc5e39176cabf8dedb07 in / 
# Mon, 14 Dec 2026 20:14:13 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:45:57 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:45:58 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys DD95CC430502E37EF840ACEEA5D32F012649A5A9 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor DD95CC430502E37EF840ACEEA5D32F012649A5A9 > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Wed, 16 Dec 2026 02:45:58 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian jammy main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel jammy main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Wed, 16 Dec 2026 02:46:02 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:c9d5474fbbdf42c1b4618ae53b4ed8653f0d60cf1e3bc0f062290a0c717df00a`  
		Last Modified: Mon, 14 Dec 2026 21:35:32 GMT  
		Size: 29.9 MB (29877208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1703cf51f6ae2fa244e53dd757a0b072e1adf38412d166fac7df0524eb70466f`  
		Last Modified: Wed, 16 Dec 2026 02:46:08 GMT  
		Size: 3.6 MB (3626050 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8371e7a5b282c03c33fdda7a6d3a56ad0912d6bcf9aa68e323529e1928b3093d`  
		Last Modified: Wed, 16 Dec 2026 02:46:08 GMT  
		Size: 1.9 KB (1902 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aac0e760fccdec69bd31d068da09b83f6bbb505278d370dd8f792ff164b19680`  
		Last Modified: Wed, 16 Dec 2026 02:46:08 GMT  
		Size: 273.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b4db25a8234fb9dafbe7c28f12707dd67c1fff57170288e645a57c1209f86b7e`  
		Last Modified: Wed, 16 Dec 2026 02:46:08 GMT  
		Size: 111.9 KB (111919 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:jammy` - unknown; unknown

```console
$ docker pull neurodebian@sha256:e22f2261a5de8b83275572ca7f5f97905f580d8c2efd4348aff2d2824f2bafc8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.2 MB (2241099 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:919b07488193f504eb1a9919d66a2f82abb730fc19e59d2c5527f9c40503fec9`

```dockerfile
```

-	Layers:
	-	`sha256:634e8cec89d4c4939f74481fe89f293241f72ff8022ad02358f663212f3d6da5`  
		Last Modified: Wed, 16 Dec 2026 02:46:08 GMT  
		Size: 2.2 MB (2227167 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ad75423bf893cddd121ddde3fe6b3b17584854122fa33a4b2d99c4966e9d57bb`  
		Last Modified: Wed, 16 Dec 2026 02:46:08 GMT  
		Size: 13.9 KB (13932 bytes)  
		MIME: application/vnd.in-toto+json

### `neurodebian:jammy` - linux; arm64 variant v8

```console
$ docker pull neurodebian@sha256:3029c99d3dc653d4a9a02319c2ae097b48c97f6f2c9dd4e74c74939fadb6a26a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **31.5 MB (31536225 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6d82ff782d6bdd9b15eb4b6f165baa230edda785a1d975a08a0bb8e50d662de3`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Mon, 14 Dec 2026 20:15:56 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:15:56 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:15:56 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:15:59 GMT
ADD file:99e6c8f4e8aecfe6da8f9637b2dae462ccb9c9596be91df01e01805e76a7057f in / 
# Mon, 14 Dec 2026 20:15:59 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:47:05 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:47:06 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys DD95CC430502E37EF840ACEEA5D32F012649A5A9 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor DD95CC430502E37EF840ACEEA5D32F012649A5A9 > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Wed, 16 Dec 2026 02:47:06 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian jammy main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel jammy main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Wed, 16 Dec 2026 02:47:11 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:1d0ec1f7c4a7b50234a6cedf102270d045d296c725dcb79cb445006d136a81a1`  
		Last Modified: Mon, 14 Dec 2026 21:35:39 GMT  
		Size: 27.8 MB (27810367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f3261fecbc9612e1e41826035e6101bf3284a9837c749f8073f95b4116b31a26`  
		Last Modified: Wed, 16 Dec 2026 02:47:17 GMT  
		Size: 3.6 MB (3611894 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:049ed69dbc782a51f29688260ea4a319b1a03c989a7b012a4073670846672f95`  
		Last Modified: Wed, 16 Dec 2026 02:47:17 GMT  
		Size: 1.9 KB (1902 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fb406e016e0cab3c61f21aec532082471d00772251c37aea8e6f97b21b4d30ea`  
		Last Modified: Wed, 16 Dec 2026 02:47:17 GMT  
		Size: 273.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a4dd7bc37bbbc04e00712fa22852c410ce26a5c7d152df1dc759b7e498ef0236`  
		Last Modified: Wed, 16 Dec 2026 02:47:17 GMT  
		Size: 111.8 KB (111789 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:jammy` - unknown; unknown

```console
$ docker pull neurodebian@sha256:4f442d821f817f1fbfe8196d49d5f30e2555c59880729e55343716ecf065de6e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.2 MB (2241484 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:95604cc20eaac8b54fcbe2c9deac39818b6ab79d5fd79cf33fa99f2e5b519be6`

```dockerfile
```

-	Layers:
	-	`sha256:0924c7a9a2804fb1801f1cd513af006c84f38742dc665e488fc9ebaf0bae8246`  
		Last Modified: Wed, 16 Dec 2026 02:47:17 GMT  
		Size: 2.2 MB (2227427 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:77b2c92f96c071f5871ad4f396f96492c228616096566a3be83e663b2332e1bb`  
		Last Modified: Wed, 16 Dec 2026 02:47:17 GMT  
		Size: 14.1 KB (14057 bytes)  
		MIME: application/vnd.in-toto+json

## `neurodebian:jammy-non-free`

```console
$ docker pull neurodebian@sha256:d2e2d6167e7f9d7faffaeea2305bbbaea92799173ceef995b20e036a3b13dd33
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `neurodebian:jammy-non-free` - linux; amd64

```console
$ docker pull neurodebian@sha256:340a685c88fabbfa04e1caafd873277746cc8ee1d3d7e4329670a4fb806c47d9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **33.6 MB (33617697 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:818ed2cedb8b4c8551e400fe574d3ffaf334ce49d72c1cf108ae1595f605dd56`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Mon, 14 Dec 2026 20:14:08 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:14:08 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:14:08 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:14:13 GMT
ADD file:ce53e00103d03b64ec318929664474576ed41d42faedfc5e39176cabf8dedb07 in / 
# Mon, 14 Dec 2026 20:14:13 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:45:58 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:45:58 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys DD95CC430502E37EF840ACEEA5D32F012649A5A9 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor DD95CC430502E37EF840ACEEA5D32F012649A5A9 > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Wed, 16 Dec 2026 02:45:58 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian jammy main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel jammy main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Wed, 16 Dec 2026 02:46:03 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:46:03 GMT
RUN [ -e /etc/apt/sources.list.d/debian.sources ] && srcs=/etc/apt/sources.list.d/debian.sources || srcs=/etc/apt/sources.list; sed -i -e 's,main *$,main contrib non-free,g' /etc/apt/sources.list.d/neurodebian.sources.list; grep -q 'deb .* multiverse$' $srcs || sed -i -e 's,universe *$,universe multiverse,g' $srcs # buildkit
```

-	Layers:
	-	`sha256:c9d5474fbbdf42c1b4618ae53b4ed8653f0d60cf1e3bc0f062290a0c717df00a`  
		Last Modified: Mon, 14 Dec 2026 21:35:32 GMT  
		Size: 29.9 MB (29877208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f9c26ea78d705708af6025a0bccd0ad4002ccfb49556916fd80482ab91f5131b`  
		Last Modified: Wed, 16 Dec 2026 02:46:09 GMT  
		Size: 3.6 MB (3626082 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8371e7a5b282c03c33fdda7a6d3a56ad0912d6bcf9aa68e323529e1928b3093d`  
		Last Modified: Wed, 16 Dec 2026 02:46:08 GMT  
		Size: 1.9 KB (1902 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aac0e760fccdec69bd31d068da09b83f6bbb505278d370dd8f792ff164b19680`  
		Last Modified: Wed, 16 Dec 2026 02:46:08 GMT  
		Size: 273.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ef2251c9e75ebd5d19bffef718fff68933c5b5f69c7b3c68d90cad2a3d9b8773`  
		Last Modified: Wed, 16 Dec 2026 02:46:09 GMT  
		Size: 112.0 KB (111950 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4a453dd737d3ddb88c1e261da96d67931949b95f64df1c5fdeb1e6af288b8343`  
		Last Modified: Wed, 16 Dec 2026 02:46:10 GMT  
		Size: 282.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:jammy-non-free` - unknown; unknown

```console
$ docker pull neurodebian@sha256:0171fdebca306dfb642682811aa0769c14cd9aab8770551cffec12edd519bee3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.2 MB (2243366 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5d89f59617193347d956d33dd3760351062fa9b93a32fb67a7769c5c9f98d814`

```dockerfile
```

-	Layers:
	-	`sha256:9a469f7a1cab8cf3faa68ef220fde8488abd1626584b9a8702dcb8ed3154db1e`  
		Last Modified: Wed, 16 Dec 2026 02:46:09 GMT  
		Size: 2.2 MB (2227203 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ae5cdc766baa9763fdd4dab11ef803eccfbc3e3490e5af621676c3dff7b75911`  
		Last Modified: Wed, 16 Dec 2026 02:46:09 GMT  
		Size: 16.2 KB (16163 bytes)  
		MIME: application/vnd.in-toto+json

### `neurodebian:jammy-non-free` - linux; arm64 variant v8

```console
$ docker pull neurodebian@sha256:41c2f84ba13bf90adec74d01498808e76bca54f743b2a50ef7f23a87cc5cb061
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **31.5 MB (31536549 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f68203110d1e884deb00ae85f380539853e0bd6c9b26480452e9b64a92e5e5ef`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Mon, 14 Dec 2026 20:15:56 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:15:56 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:15:56 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:15:59 GMT
ADD file:99e6c8f4e8aecfe6da8f9637b2dae462ccb9c9596be91df01e01805e76a7057f in / 
# Mon, 14 Dec 2026 20:15:59 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:47:19 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:47:20 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys DD95CC430502E37EF840ACEEA5D32F012649A5A9 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor DD95CC430502E37EF840ACEEA5D32F012649A5A9 > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Wed, 16 Dec 2026 02:47:20 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian jammy main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel jammy main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Wed, 16 Dec 2026 02:47:26 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:47:26 GMT
RUN [ -e /etc/apt/sources.list.d/debian.sources ] && srcs=/etc/apt/sources.list.d/debian.sources || srcs=/etc/apt/sources.list; sed -i -e 's,main *$,main contrib non-free,g' /etc/apt/sources.list.d/neurodebian.sources.list; grep -q 'deb .* multiverse$' $srcs || sed -i -e 's,universe *$,universe multiverse,g' $srcs # buildkit
```

-	Layers:
	-	`sha256:1d0ec1f7c4a7b50234a6cedf102270d045d296c725dcb79cb445006d136a81a1`  
		Last Modified: Mon, 14 Dec 2026 21:35:39 GMT  
		Size: 27.8 MB (27810367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5a17c0951650f48b06b53fb98a1aec209d7c0f6c2af8e73d853c33c7a59989af`  
		Last Modified: Wed, 16 Dec 2026 02:47:32 GMT  
		Size: 3.6 MB (3611941 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f81781e1b394b378f47451117b4d2bee8866442a5887e0853642b115bd99e342`  
		Last Modified: Wed, 16 Dec 2026 02:47:31 GMT  
		Size: 1.9 KB (1903 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d788d8739e916c6503324a05c3a6b0056746ba016d7b7fc2dd325fe58a66babf`  
		Last Modified: Wed, 16 Dec 2026 02:47:31 GMT  
		Size: 274.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4519b9518d573c67cc2b23bc8e6133587f0e2ff5b5e77fb5123de4b16f2240a2`  
		Last Modified: Wed, 16 Dec 2026 02:47:31 GMT  
		Size: 111.8 KB (111781 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bed90c92044df1333aa85f7dbc23b3da26abc7d9a18c7a0261e3a1cc235fdf3a`  
		Last Modified: Wed, 16 Dec 2026 02:47:32 GMT  
		Size: 283.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:jammy-non-free` - unknown; unknown

```console
$ docker pull neurodebian@sha256:6b08b46905b350a47e0067169177ff6e1a837d21befa8e88c04740ad2fb349fe
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.2 MB (2243766 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:04836958a72879137174af0b640ec7921c2ea3e7920396399b7589a51e41eec4`

```dockerfile
```

-	Layers:
	-	`sha256:512787edb17ca9c14c8c1ea58ea632100c9b724ee48b2491d1b5ac3ff0a9f451`  
		Last Modified: Wed, 16 Dec 2026 02:47:31 GMT  
		Size: 2.2 MB (2227463 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6c319d1b142e2e88fe0921dd6a0e5e7949680f0eb63ecbe0c6f1f8e0919bc665`  
		Last Modified: Wed, 16 Dec 2026 02:47:31 GMT  
		Size: 16.3 KB (16303 bytes)  
		MIME: application/vnd.in-toto+json

## `neurodebian:latest`

```console
$ docker pull neurodebian@sha256:e3fe3dc4f5f7e1e0595c73133dd7893260dd950596e5bdbf390ed2fd60d826d8
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown

### `neurodebian:latest` - linux; amd64

```console
$ docker pull neurodebian@sha256:aba4c26321fae09c347bdda84a2cdb9264e2d714a96419086e834b39814e6685
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **59.9 MB (59891476 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d6b6e600ed44ed8706e349687e7adc20e1a90bbd5fbe8b92d40ed4980bd13e17`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:44:02 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:44:02 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4E9A2E702A23C7C882574536439754ED1F42AA2C 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor 4E9A2E702A23C7C882574536439754ED1F42AA2C > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Sat, 19 Dec 2026 02:44:02 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian trixie main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel trixie main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Sat, 19 Dec 2026 02:44:05 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:b0a8c25fcc4a1bd6fb20746ceefa341604da76e8a8044eb166aa1ed4933a72c4`  
		Last Modified: Sat, 19 Dec 2026 01:17:06 GMT  
		Size: 49.5 MB (49503992 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f019496fb111aad9e01d8af71cc75276a8c91aaaf5ccf69ad4dde169b3654ee3`  
		Last Modified: Sat, 19 Dec 2026 02:44:13 GMT  
		Size: 10.3 MB (10294162 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5c510fc64dad5e7f47a285da21491e1aabe60c3030f8f676ed92b4697160a02f`  
		Last Modified: Sat, 19 Dec 2026 02:44:13 GMT  
		Size: 2.6 KB (2631 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5eadf95448c5b2477b9a2950fe2d05e5cb2be709400717a5efbd09ed79132990`  
		Last Modified: Sat, 19 Dec 2026 02:44:13 GMT  
		Size: 270.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3fc62e1b81c5c32107c5fdc8ab4cbedcebda24cc78d309c31977df0cede4b414`  
		Last Modified: Sat, 19 Dec 2026 02:44:13 GMT  
		Size: 90.4 KB (90421 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:latest` - unknown; unknown

```console
$ docker pull neurodebian@sha256:09b4a5e243c1769e0852dab79ed506e7080d82e534109ee403d9ec059b288686
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3657852 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:194f583be0f97db5f2901f8c1f976058b4766c048f89ef8948601ea8fabc7254`

```dockerfile
```

-	Layers:
	-	`sha256:566d9bc0940f6370519685110872a9beb15795334ef7c2f16d2aea53fdf8bf94`  
		Last Modified: Sat, 19 Dec 2026 02:44:13 GMT  
		Size: 3.6 MB (3643601 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:52df0e618d635f8756018b4b8be258467b07ab54323fe34da9f40bb75902ab54`  
		Last Modified: Sat, 19 Dec 2026 02:44:12 GMT  
		Size: 14.3 KB (14251 bytes)  
		MIME: application/vnd.in-toto+json

### `neurodebian:latest` - linux; arm64 variant v8

```console
$ docker pull neurodebian@sha256:cc311331974a543166e509856867c5a21d9fd76924190c90ca49c0fb5974a6bb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **60.0 MB (60040819 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:498d7340d21e669e83b845b44b77df319306dcfadb965350486e8f7192d0dec2`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:48:14 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:48:14 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4E9A2E702A23C7C882574536439754ED1F42AA2C 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor 4E9A2E702A23C7C882574536439754ED1F42AA2C > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Sat, 19 Dec 2026 02:48:15 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian trixie main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel trixie main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Sat, 19 Dec 2026 02:48:18 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:9eeb2fc611872e0b9548f57d45db97ff33c103cc7aa489d2a5e9ff497a7a23c0`  
		Last Modified: Sat, 19 Dec 2026 01:16:25 GMT  
		Size: 49.9 MB (49868065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:00b21dd348b5d4de8f0763705df3c1ad398a96f4d1a4dc6a8d2a382c61a6161a`  
		Last Modified: Sat, 19 Dec 2026 02:48:26 GMT  
		Size: 10.1 MB (10078842 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7df555763912921a800828d84e5dc3d675e45bde6ae54f647b36ae8df734e713`  
		Last Modified: Sat, 19 Dec 2026 02:48:26 GMT  
		Size: 2.6 KB (2632 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aec5cf3375c5fd18269235956a7f3ec10f6c9b1d9442caeb390d9d49c7914951`  
		Last Modified: Sat, 19 Dec 2026 02:48:26 GMT  
		Size: 270.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e3e0ceb53e8c20a3524e3400d395590a0c5f0f5d6434a15caf4c6f19abd556c1`  
		Last Modified: Sat, 19 Dec 2026 02:48:26 GMT  
		Size: 91.0 KB (91010 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:latest` - unknown; unknown

```console
$ docker pull neurodebian@sha256:00980d02ec734ffc42fb677b58cd7d0e0d264527541614b42d569f36756d1740
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3658907 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fd73333e25dff2f345207a8749ab99120d7c84f2382ce5e1b3730b72924d76ae`

```dockerfile
```

-	Layers:
	-	`sha256:6592a8c00476c7b632c4ce22e6fe1b1589b1911ccbe5051c33b130a3e29c5487`  
		Last Modified: Sat, 19 Dec 2026 02:48:26 GMT  
		Size: 3.6 MB (3644519 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:cac43d56f6df6153d14d9db250f49d212c736f4f1768fd66351876ccb67fff75`  
		Last Modified: Sat, 19 Dec 2026 02:48:26 GMT  
		Size: 14.4 KB (14388 bytes)  
		MIME: application/vnd.in-toto+json

### `neurodebian:latest` - linux; 386

```console
$ docker pull neurodebian@sha256:c88d147daa2595829050f35476985ec71d0053095d7e17041a41268cab0131f0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **61.6 MB (61583351 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:68b5e8027f6d64da24aac0417c9597a9b7ec8bf957aff873c032d580bdcb9e5e`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:43:47 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:43:47 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4E9A2E702A23C7C882574536439754ED1F42AA2C 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor 4E9A2E702A23C7C882574536439754ED1F42AA2C > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Sat, 19 Dec 2026 02:43:47 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian trixie main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel trixie main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Sat, 19 Dec 2026 02:43:52 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:b5d6bc4dd9660d84d41aa36abe69b542ce5a395d0186425129a5b428b0c744f1`  
		Last Modified: Sat, 19 Dec 2026 01:16:38 GMT  
		Size: 51.0 MB (51021430 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c044d5841740d397f153c31f83cf69c9ef1ec20d10f47ef392099f5b3dba15b9`  
		Last Modified: Sat, 19 Dec 2026 02:43:59 GMT  
		Size: 10.5 MB (10468258 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4b3d26db75c328d10f89da38938d7706571e4845f92b7e11b21ef3a7cf7ad2a5`  
		Last Modified: Sat, 19 Dec 2026 02:43:59 GMT  
		Size: 2.6 KB (2631 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8bd0f74bc0399e984aad53ecb32f79129e075b27f634e718d381fbf96c49741d`  
		Last Modified: Sat, 19 Dec 2026 02:43:59 GMT  
		Size: 269.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a036dd4c56994922b3c7959761da483dac7e680ea5992fcac3baa8b01e0416b9`  
		Last Modified: Sat, 19 Dec 2026 02:43:59 GMT  
		Size: 90.8 KB (90763 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:latest` - unknown; unknown

```console
$ docker pull neurodebian@sha256:3f3765fffd4863e739044b010bd5ab81723ed5e9eb90c8e1f0abe45e54655b3b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3655668 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4f06523ace555cf36afc4d83577d12529bb58fd43bc2b7c14999cac875311fed`

```dockerfile
```

-	Layers:
	-	`sha256:548ba80abaf592e5a8cebe12682a39642974e3e829545e073f1b9a6f2f41dea9`  
		Last Modified: Sat, 19 Dec 2026 02:43:59 GMT  
		Size: 3.6 MB (3641450 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9112ff334854e8eec0f76930782296cab7477f9cce06f1622ae0c2f8e608526f`  
		Last Modified: Sat, 19 Dec 2026 02:43:59 GMT  
		Size: 14.2 KB (14218 bytes)  
		MIME: application/vnd.in-toto+json

## `neurodebian:nd`

```console
$ docker pull neurodebian@sha256:52e20e63e16e0e86bd6a70cc241f4f264725039613056f53fa8b467da38bb2e2
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown

### `neurodebian:nd` - linux; amd64

```console
$ docker pull neurodebian@sha256:ee03b62b57f105af52397073aae1406e7bcf325b2628458a9de8d57944c36999
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **65.0 MB (64970705 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8e16c2af80de76bb10af7324d25b64317feaf54a97dcf70bf10564fc5764f22d`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'sid' '@1797552000'
# Sat, 19 Dec 2026 02:44:26 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:44:27 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4E9A2E702A23C7C882574536439754ED1F42AA2C 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor 4E9A2E702A23C7C882574536439754ED1F42AA2C > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Sat, 19 Dec 2026 02:44:27 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian sid main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel sid main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Sat, 19 Dec 2026 02:44:29 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:f92402774096c516e6291befa71cb5744b7e17fa197a6d4b38553ed2cef8a8ce`  
		Last Modified: Sat, 19 Dec 2026 01:16:47 GMT  
		Size: 53.0 MB (53040212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:346457a389ddd5860faa783e2571b12785e74f731fa8f3cf8e78452080dd7052`  
		Last Modified: Sat, 19 Dec 2026 02:44:37 GMT  
		Size: 11.8 MB (11835347 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4a7391a9b8a7809fdedee929fef3d423e4352511a9136e8ac5aab02f0d78cccf`  
		Last Modified: Sat, 19 Dec 2026 02:44:37 GMT  
		Size: 2.6 KB (2636 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aab3d249d24650b374e5bcd9ffc259585579deca9d54a38b28320c3c89a5a92b`  
		Last Modified: Sat, 19 Dec 2026 02:44:37 GMT  
		Size: 269.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bebc0f9a6faa0a025573af0b0d104bb33d445e659c11fe3c52c5cad510737622`  
		Last Modified: Sat, 19 Dec 2026 02:44:37 GMT  
		Size: 92.2 KB (92241 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:nd` - unknown; unknown

```console
$ docker pull neurodebian@sha256:950cb0bc28abd60d92dbfb93482ea37c77ef788a94ebc4a105117eceb61997d3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.8 MB (3772611 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dd929296980145ffc8c754de26b91c370d9f3111e5ff269a1328276cd55a5bf3`

```dockerfile
```

-	Layers:
	-	`sha256:99b81f78dba7342134bc58f94fcd7dca705985fb45587b973a02043a7090fc80`  
		Last Modified: Sat, 19 Dec 2026 02:44:37 GMT  
		Size: 3.8 MB (3758707 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f1ecc53a0345dc5db51405d6820b20d7e5008dd2064ec4b5e29fc7a49b38a5ea`  
		Last Modified: Sat, 19 Dec 2026 02:44:37 GMT  
		Size: 13.9 KB (13904 bytes)  
		MIME: application/vnd.in-toto+json

### `neurodebian:nd` - linux; arm64 variant v8

```console
$ docker pull neurodebian@sha256:aa4482f8c6f2da3183a7b6d91deabf1b8dced9248179c870c1abcad4b8c4636c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **63.4 MB (63427721 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bea45304259c56b6bfbd54687ff93067c7cf6c8b87e468ba8b1a68feaffd5c20`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'sid' '@1797552000'
# Sat, 19 Dec 2026 02:48:41 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:48:42 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4E9A2E702A23C7C882574536439754ED1F42AA2C 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor 4E9A2E702A23C7C882574536439754ED1F42AA2C > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Sat, 19 Dec 2026 02:48:42 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian sid main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel sid main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Sat, 19 Dec 2026 02:48:46 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:a3f14cae041a5431fdab9920ac629f4e934b4af858599ca82666321fad7a8366`  
		Last Modified: Sat, 19 Dec 2026 01:16:28 GMT  
		Size: 52.1 MB (52108295 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eccee3823b9a62dc328a7c3a589831727e2dc9fc6276c0f854457d338dbcbfa4`  
		Last Modified: Sat, 19 Dec 2026 02:48:53 GMT  
		Size: 11.2 MB (11223870 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6b28d8a32ac97838025aa43ae2fdad4b72c2fdf8fda99b74eb6c45e9f4122d9c`  
		Last Modified: Sat, 19 Dec 2026 02:48:53 GMT  
		Size: 2.6 KB (2636 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:83f4939c80634d1e8cff538921d2f9afef8d15120c6299348711d982b5fe6425`  
		Last Modified: Sat, 19 Dec 2026 02:48:53 GMT  
		Size: 269.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:942e25a526230c61e39ab4c3126c1ede35356c5ca58b69553f58e21c27030e88`  
		Last Modified: Sat, 19 Dec 2026 02:48:53 GMT  
		Size: 92.7 KB (92651 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:nd` - unknown; unknown

```console
$ docker pull neurodebian@sha256:69a450321270f68a8641b4861fffa234fe9587836a73960997a44203252f04a0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.8 MB (3775728 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d062acb4ea6971d16080070a2893b6b8983318636c9e253078dc11dcd7f06dc1`

```dockerfile
```

-	Layers:
	-	`sha256:f08bd1b0568b9b67f4693a628fd8a6bfd2420d1d2b18524d25e1ff9201ebab8a`  
		Last Modified: Sat, 19 Dec 2026 02:48:53 GMT  
		Size: 3.8 MB (3761700 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:01a1321fbedad860892e7e4abc54845ade225bdf59dd2f195f4b8e7354f03617`  
		Last Modified: Sat, 19 Dec 2026 02:48:53 GMT  
		Size: 14.0 KB (14028 bytes)  
		MIME: application/vnd.in-toto+json

### `neurodebian:nd` - linux; 386

```console
$ docker pull neurodebian@sha256:6b9a25077ba37ab2616b125fce2048d6166d4070e45f323363775cd61b20cbd6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **66.2 MB (66224891 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:873346d7c4b8a8907ca528e3e1060e534b4a044e8e483782e41e9c0858b1a838`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'sid' '@1797552000'
# Sat, 19 Dec 2026 02:44:15 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:44:15 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4E9A2E702A23C7C882574536439754ED1F42AA2C 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor 4E9A2E702A23C7C882574536439754ED1F42AA2C > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Sat, 19 Dec 2026 02:44:15 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian sid main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel sid main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Sat, 19 Dec 2026 02:44:19 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:5095ab182a1c83773af02a30182353d209926846a1b36572cc6038d49ea70f91`  
		Last Modified: Sat, 19 Dec 2026 01:16:23 GMT  
		Size: 54.2 MB (54160329 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2c31fe0206b47e7d6ff6cfff02d30b962614f0b50d2790dd86fe72610a1e8ea0`  
		Last Modified: Sat, 19 Dec 2026 02:44:27 GMT  
		Size: 12.0 MB (11969198 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cd9fe0bd1dff1672475b9dca9e4c4b395adb38515d58b1a8c6eedd31247d51db`  
		Last Modified: Sat, 19 Dec 2026 02:44:27 GMT  
		Size: 2.6 KB (2633 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ad1d7402736b0c30727a9b90453a2d994caf7fefa6ea45f2dc492da566f63c03`  
		Last Modified: Sat, 19 Dec 2026 02:44:27 GMT  
		Size: 269.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e7accd83eb0329efbb1d3bbcf0b2d04c49281cf62c9d56c2840b482381eea039`  
		Last Modified: Sat, 19 Dec 2026 02:44:27 GMT  
		Size: 92.5 KB (92462 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:nd` - unknown; unknown

```console
$ docker pull neurodebian@sha256:093fa51cb2572b947ec5c97e76f0a6238be03766ad3ef69d0fa20424af13243f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.8 MB (3770296 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:971379fba0a0aff49a1000bee3a3812e8f63f0a9005f477b638e200c9d30f332`

```dockerfile
```

-	Layers:
	-	`sha256:fbf381232ec6d1b83028b617a40b598f04854538e4789174cc3b22996a9c1b81`  
		Last Modified: Sat, 19 Dec 2026 02:44:27 GMT  
		Size: 3.8 MB (3756420 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a087323de78a20058378734b36a422f0cbd2df7acee81b4cd9450d513157ec9f`  
		Last Modified: Sat, 19 Dec 2026 02:44:27 GMT  
		Size: 13.9 KB (13876 bytes)  
		MIME: application/vnd.in-toto+json

## `neurodebian:nd-non-free`

```console
$ docker pull neurodebian@sha256:111dd09328a372182f13df17198eaa64a477008691336f8b7abca4f013042f1b
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown

### `neurodebian:nd-non-free` - linux; amd64

```console
$ docker pull neurodebian@sha256:b3f0b93f1d9dad93b31b1cee0b8d19688a2490d7e6425af9b7324b3dbd170e3f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **65.0 MB (64971186 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f8b2a4c2e360dcaa021f74d174327dccf9067d096167667b395332b7ab38546c`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'sid' '@1797552000'
# Sat, 19 Dec 2026 02:44:29 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:44:30 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4E9A2E702A23C7C882574536439754ED1F42AA2C 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor 4E9A2E702A23C7C882574536439754ED1F42AA2C > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Sat, 19 Dec 2026 02:44:30 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian sid main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel sid main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Sat, 19 Dec 2026 02:44:33 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:44:33 GMT
RUN [ -e /etc/apt/sources.list.d/debian.sources ] && srcs=/etc/apt/sources.list.d/debian.sources || srcs=/etc/apt/sources.list; sed -i -e 's,main *$,main contrib non-free,g' /etc/apt/sources.list.d/neurodebian.sources.list $srcs # buildkit
```

-	Layers:
	-	`sha256:f92402774096c516e6291befa71cb5744b7e17fa197a6d4b38553ed2cef8a8ce`  
		Last Modified: Sat, 19 Dec 2026 01:16:47 GMT  
		Size: 53.0 MB (53040212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:405ceaeb6256bea00e8b28c76bb5444ee0e7e696f50c7922ad1a59e3a58b0416`  
		Last Modified: Sat, 19 Dec 2026 02:44:41 GMT  
		Size: 11.8 MB (11835369 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7590c9bde4be40dc7b3d42497a5f7d0412ea9afa0683495d1d39f5e679cf98ec`  
		Last Modified: Sat, 19 Dec 2026 02:44:40 GMT  
		Size: 2.6 KB (2635 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6350d16efc1203c5dd38e7d097fd9938efd36d8d94aa525d3daaa423f6707ca1`  
		Last Modified: Sat, 19 Dec 2026 02:44:40 GMT  
		Size: 268.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4460bed2f22c8ac5ab45260b398f67cfaa866318d576437e0e7f4c3e53956c43`  
		Last Modified: Sat, 19 Dec 2026 02:44:40 GMT  
		Size: 92.3 KB (92283 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:62475e084f0a53c9c94abb6cbcd0098166926ee43f48497c920e8dbda2c89b37`  
		Last Modified: Sat, 19 Dec 2026 02:44:41 GMT  
		Size: 419.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:nd-non-free` - unknown; unknown

```console
$ docker pull neurodebian@sha256:c399bc5f13c727a89595a22211a90fbd6812bbafdd8f328bd964306a0e997bc7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.8 MB (3774674 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:feb7a13ae3f570086c8119f5baf2ef2d454577d5588f78845422c6bdb47481e6`

```dockerfile
```

-	Layers:
	-	`sha256:4ed3d6f01194d6bc1c4d58123dce292a2d31c7efc0c7ed9e9428384e1bf7f432`  
		Last Modified: Sat, 19 Dec 2026 02:44:40 GMT  
		Size: 3.8 MB (3758743 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7e112ade560121eb3ca3e4f55c8b935c67afc1b262cf697ca41c1399bc4f6949`  
		Last Modified: Sat, 19 Dec 2026 02:44:40 GMT  
		Size: 15.9 KB (15931 bytes)  
		MIME: application/vnd.in-toto+json

### `neurodebian:nd-non-free` - linux; arm64 variant v8

```console
$ docker pull neurodebian@sha256:bb7b6d96e8078924a52bd80169e1b9ed8ce104235d4322c6eeff39b225a02da0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **63.4 MB (63428106 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:94ca9dd662aa90c5772b6d6a0434c23937a7fce873d070df5267749f77d2a393`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'sid' '@1797552000'
# Sat, 19 Dec 2026 02:48:46 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:48:46 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4E9A2E702A23C7C882574536439754ED1F42AA2C 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor 4E9A2E702A23C7C882574536439754ED1F42AA2C > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Sat, 19 Dec 2026 02:48:46 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian sid main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel sid main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Sat, 19 Dec 2026 02:48:50 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:48:50 GMT
RUN [ -e /etc/apt/sources.list.d/debian.sources ] && srcs=/etc/apt/sources.list.d/debian.sources || srcs=/etc/apt/sources.list; sed -i -e 's,main *$,main contrib non-free,g' /etc/apt/sources.list.d/neurodebian.sources.list $srcs # buildkit
```

-	Layers:
	-	`sha256:a3f14cae041a5431fdab9920ac629f4e934b4af858599ca82666321fad7a8366`  
		Last Modified: Sat, 19 Dec 2026 01:16:28 GMT  
		Size: 52.1 MB (52108295 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:38c14f012b481ba2286eddd29209f90b51dc21736b1398a18779b1dc881346d6`  
		Last Modified: Sat, 19 Dec 2026 02:48:58 GMT  
		Size: 11.2 MB (11223848 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e8af1fd594ae3c8cf428147c3972bc60bb845d3b43772f9522374f7b498901f3`  
		Last Modified: Sat, 19 Dec 2026 02:48:58 GMT  
		Size: 2.6 KB (2632 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:637e40b1ea7a2ca0695680030182fda5af49d7b1adfa352ed3e28d594721a4fe`  
		Last Modified: Sat, 19 Dec 2026 02:48:58 GMT  
		Size: 269.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9d42c96606743205b464cd346500c197f90091ff6017c1ef57ae53ace2364955`  
		Last Modified: Sat, 19 Dec 2026 02:48:58 GMT  
		Size: 92.6 KB (92643 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:66342dc04c2e7ee351c21a88038698a37bbf6086dacc47e5fa8dcbe232eb98bd`  
		Last Modified: Sat, 19 Dec 2026 02:48:59 GMT  
		Size: 419.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:nd-non-free` - unknown; unknown

```console
$ docker pull neurodebian@sha256:fcaf59cd63dcfea7b76f064eb88f8d59561738ed5a4fc340d4afba441c0b645f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.8 MB (3777807 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2831c30c733fdce6387fd02e04d3ddc37094494255d003fd61d5e61d35518ef1`

```dockerfile
```

-	Layers:
	-	`sha256:2c01d3a05a36d25ab4f29f742f64fb16a1643dff8aab12fccbc81f3cf513d63a`  
		Last Modified: Sat, 19 Dec 2026 02:48:58 GMT  
		Size: 3.8 MB (3761736 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:fb75274bbbbeb2f23bd48f14a9c7e7cd041c8c226484b5233401a5321e1bdea5`  
		Last Modified: Sat, 19 Dec 2026 02:48:58 GMT  
		Size: 16.1 KB (16071 bytes)  
		MIME: application/vnd.in-toto+json

### `neurodebian:nd-non-free` - linux; 386

```console
$ docker pull neurodebian@sha256:b34d60b64a6c8889e9669eacc15ac73563a11202f3949b85787ee1f8f84b67f0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **66.2 MB (66225416 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8d423f5ae43392b14320b82945ccef7eb2b7d92cdced9840a30845dd3d6b62c6`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'sid' '@1797552000'
# Sat, 19 Dec 2026 02:44:32 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:44:32 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4E9A2E702A23C7C882574536439754ED1F42AA2C 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor 4E9A2E702A23C7C882574536439754ED1F42AA2C > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Sat, 19 Dec 2026 02:44:32 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian sid main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel sid main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Sat, 19 Dec 2026 02:44:37 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:44:37 GMT
RUN [ -e /etc/apt/sources.list.d/debian.sources ] && srcs=/etc/apt/sources.list.d/debian.sources || srcs=/etc/apt/sources.list; sed -i -e 's,main *$,main contrib non-free,g' /etc/apt/sources.list.d/neurodebian.sources.list $srcs # buildkit
```

-	Layers:
	-	`sha256:5095ab182a1c83773af02a30182353d209926846a1b36572cc6038d49ea70f91`  
		Last Modified: Sat, 19 Dec 2026 01:16:23 GMT  
		Size: 54.2 MB (54160329 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:50f10627a6c6e89c2763fb80856069cd1b929c86b0906368a0dd513506e085dd`  
		Last Modified: Sat, 19 Dec 2026 02:44:45 GMT  
		Size: 12.0 MB (11969246 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:42458a9c3644ba29dd683397fdca8a6b731cc55830ac3745fe69f93888c19455`  
		Last Modified: Sat, 19 Dec 2026 02:44:45 GMT  
		Size: 2.6 KB (2632 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:34855d3f9299cc59fa3af5b1f860237d050b01b65f5bdbfa449704ae2553b4d4`  
		Last Modified: Sat, 19 Dec 2026 02:44:45 GMT  
		Size: 269.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7d115d5a70d1122e0e054022725c182008b5d54e3f5c375a6e29d6fae8a6be44`  
		Last Modified: Sat, 19 Dec 2026 02:44:45 GMT  
		Size: 92.5 KB (92521 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d7fd002c6cfd8923af2fdc0967def651c4a558cd0335dbe7976637942f167d9e`  
		Last Modified: Sat, 19 Dec 2026 02:44:46 GMT  
		Size: 419.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:nd-non-free` - unknown; unknown

```console
$ docker pull neurodebian@sha256:e6899ce68ab372ebdcadb4c8fe47e587606b31fd3be5f37ba0fac64f03a73d81
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.8 MB (3772357 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b4b9b4bb46dbada6f8cba6a879a884046016f8857a4cd55dc6e1a38443ceb936`

```dockerfile
```

-	Layers:
	-	`sha256:3b3a0840c9da18a4851bed8220c2d0da6b91cc4c038667247f02773daabd7a1e`  
		Last Modified: Sat, 19 Dec 2026 02:44:45 GMT  
		Size: 3.8 MB (3756456 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9b3099c768ff999d3863332150feeefec3df3e45b608f1e9af0e3cc441ec6192`  
		Last Modified: Sat, 19 Dec 2026 02:44:45 GMT  
		Size: 15.9 KB (15901 bytes)  
		MIME: application/vnd.in-toto+json

## `neurodebian:nd120`

```console
$ docker pull neurodebian@sha256:cc56cb6d20eb96680a9f5103f2d375f0926cac762b8a770b1003aa7e0b4c0a8e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown

### `neurodebian:nd120` - linux; amd64

```console
$ docker pull neurodebian@sha256:aeeffedb1a82db22593528962d62be37f314d966fa7a2f450fee8559ea14cbfe
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **59.9 MB (59903097 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:688d5993724d6247d979d01a0e0d05d52bea8c0418bb03b942aec4161b39a5a9`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:43:38 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:43:38 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys DD95CC430502E37EF840ACEEA5D32F012649A5A9 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor DD95CC430502E37EF840ACEEA5D32F012649A5A9 > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Sat, 19 Dec 2026 02:43:38 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian bookworm main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel bookworm main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Sat, 19 Dec 2026 02:43:41 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:7a0f09ed50fc45b7720dfd8e71b473402e44de0efabdc9f035e153a488a19033`  
		Last Modified: Sat, 19 Dec 2026 01:15:57 GMT  
		Size: 48.5 MB (48533776 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4337feb71f171b4a49f0d3f89121e198d78cf97233e1190774c4e8949f37de73`  
		Last Modified: Sat, 19 Dec 2026 02:43:48 GMT  
		Size: 11.3 MB (11273703 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:627e0c09e13b84f7ea2b968c47f804c7161a0086c44ad897cdc6173c6873bb0e`  
		Last Modified: Sat, 19 Dec 2026 02:43:48 GMT  
		Size: 1.9 KB (1899 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5d1d92a53728691774c84ec641d160e2e1573383d163cb8ce7649fd225e7bac3`  
		Last Modified: Sat, 19 Dec 2026 02:43:48 GMT  
		Size: 272.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d0f2fa9c249c5e30f7d3fb9bbe5ea8c82b8f851a48c11399540550d0ce2062d7`  
		Last Modified: Sat, 19 Dec 2026 02:43:48 GMT  
		Size: 93.4 KB (93447 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:nd120` - unknown; unknown

```console
$ docker pull neurodebian@sha256:08e98e56099efbf5b5773c964287c60ae099dcc6f6ff7aaae5453548a6f7f481
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.1 MB (4116337 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5f0a300db38a0aa8b55a250b600b7a436efb8d79a879cad48dd107ef2a47ef20`

```dockerfile
```

-	Layers:
	-	`sha256:16cdd7069f50ae4464f1ad3393568d0369e454a75d1ea1218858046987369bb8`  
		Last Modified: Sat, 19 Dec 2026 02:43:48 GMT  
		Size: 4.1 MB (4102372 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:cac21cb0afd6354f60e12f48cc57e1d8df0547ac02749b287ed15ae3a03fc038`  
		Last Modified: Sat, 19 Dec 2026 02:43:48 GMT  
		Size: 14.0 KB (13965 bytes)  
		MIME: application/vnd.in-toto+json

### `neurodebian:nd120` - linux; arm64 variant v8

```console
$ docker pull neurodebian@sha256:152e1eb1ef89d3bc88c2cbba10452fff757174d6ce943cbadece43e2075dd8bf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **59.8 MB (59780116 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c2983be4f6c3c33287e411a532814a58acffb929733407eb8c850b682b96b98b`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:47:51 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:47:52 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys DD95CC430502E37EF840ACEEA5D32F012649A5A9 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor DD95CC430502E37EF840ACEEA5D32F012649A5A9 > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Sat, 19 Dec 2026 02:47:52 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian bookworm main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel bookworm main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Sat, 19 Dec 2026 02:47:55 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:100f19ce285856fb5d4ea208918929481fc18e73f4b87af515524504594d85d7`  
		Last Modified: Sat, 19 Dec 2026 01:15:51 GMT  
		Size: 48.4 MB (48431337 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:55b125efe6e64803db0a5f5533833a7f1010aa9dcdee86656b410ccedef65c10`  
		Last Modified: Sat, 19 Dec 2026 02:48:06 GMT  
		Size: 11.3 MB (11253012 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7df00aa3810d8c37a52585c63be9b03f1c3817067e25e15358a629de71943e14`  
		Last Modified: Sat, 19 Dec 2026 02:48:06 GMT  
		Size: 1.9 KB (1901 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cb38c4419db53ee20ab8d69890796397eaf16b3636392332dcec34e586c1809a`  
		Last Modified: Sat, 19 Dec 2026 02:48:06 GMT  
		Size: 271.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:45663f3eecc92d2985d4fdfc45f19c7f9f8503536e1ae19f6f7d87c1ec6fbb4a`  
		Last Modified: Sat, 19 Dec 2026 02:48:06 GMT  
		Size: 93.6 KB (93595 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:nd120` - unknown; unknown

```console
$ docker pull neurodebian@sha256:5b195830f8f4e58db12576dd76fbd61cb9dbd8fcd30ed6e2a930f1ace66b551c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.1 MB (4116704 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:48db4cdcd5eecb7b30ad07dd45d79097ca22ec808091242030e863cee99f234f`

```dockerfile
```

-	Layers:
	-	`sha256:990b0c9cedd8aa043208b6a7ab62cf619340c7f6ed5c8eef292d608ce016ba5c`  
		Last Modified: Sat, 19 Dec 2026 02:48:06 GMT  
		Size: 4.1 MB (4102614 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:862eec4352b36ca8814b27b02241f53070736f5556fb9230af8b807a9ce26ae9`  
		Last Modified: Sat, 19 Dec 2026 02:48:05 GMT  
		Size: 14.1 KB (14090 bytes)  
		MIME: application/vnd.in-toto+json

### `neurodebian:nd120` - linux; 386

```console
$ docker pull neurodebian@sha256:6115ae04928c6a30a26c909d30373c339176e26cab8d9496e084bc0b74a537f6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **61.3 MB (61305590 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c5e21198821a37c1cb37135649813f9f1eef4b56894649b3e76f819e79740b4b`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:43:46 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:43:46 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys DD95CC430502E37EF840ACEEA5D32F012649A5A9 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor DD95CC430502E37EF840ACEEA5D32F012649A5A9 > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Sat, 19 Dec 2026 02:43:46 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian bookworm main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel bookworm main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Sat, 19 Dec 2026 02:43:49 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:7c43c7c39ec52ac0a1c2030ba9fad46d160831a4a01f51cad33512e855da174e`  
		Last Modified: Sat, 19 Dec 2026 01:16:07 GMT  
		Size: 49.5 MB (49515737 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:300d545ea0ec3bfeedb9bb6c52fd0b7e8e12e0ee3ebd5f2f45a0bc0f92c3e44a`  
		Last Modified: Sat, 19 Dec 2026 02:43:57 GMT  
		Size: 11.7 MB (11694201 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:289cacdeb601757208eb0f16d348a4c809e16b4ba9bbab2f7855e415eb7ac01b`  
		Last Modified: Sat, 19 Dec 2026 02:43:57 GMT  
		Size: 1.9 KB (1899 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b6bc5d8958756bc7169dd086ef46c7946379afb65d40bfc8c45ee86df55de9e1`  
		Last Modified: Sat, 19 Dec 2026 02:43:56 GMT  
		Size: 272.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d8fd2bb0ae9864ae3aa22d3ab874c49c1472ee81289c7603b6c8b62e81f16bfe`  
		Last Modified: Sat, 19 Dec 2026 02:43:57 GMT  
		Size: 93.5 KB (93481 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:nd120` - unknown; unknown

```console
$ docker pull neurodebian@sha256:2acda32c3c1bd9f45eee43f39f8293022ac775c6e0377341fa221c530a478281
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.1 MB (4114171 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0c956b2f9e6f1ab4f1531951e47f3a8296bbf85b6e3e67a0a437cf23c105ad24`

```dockerfile
```

-	Layers:
	-	`sha256:bf0d7f2aebed3ce85b2264276cfdab2d459aa3eafd30721f974d0419e545767d`  
		Last Modified: Sat, 19 Dec 2026 02:43:57 GMT  
		Size: 4.1 MB (4100234 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d07466e01ce7d7c37fca853b629e610b5c9726f06bd1cb7fd29ad1347440adb4`  
		Last Modified: Sat, 19 Dec 2026 02:43:56 GMT  
		Size: 13.9 KB (13937 bytes)  
		MIME: application/vnd.in-toto+json

## `neurodebian:nd120-non-free`

```console
$ docker pull neurodebian@sha256:b47f1cd83e7e4a9ae54c32edbdd83884bc2df1e31496eccb299dbb886aa93e84
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown

### `neurodebian:nd120-non-free` - linux; amd64

```console
$ docker pull neurodebian@sha256:5fb016ab8f654d190beaa66cf6327cc510202ea00ddd2150180b5ba155a5ebba
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **59.9 MB (59903574 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ea200df77bb6166b11173c11c4f574a8b2688c7fbd6ad191fac2336c47621d8b`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:43:51 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:43:51 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys DD95CC430502E37EF840ACEEA5D32F012649A5A9 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor DD95CC430502E37EF840ACEEA5D32F012649A5A9 > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Sat, 19 Dec 2026 02:43:51 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian bookworm main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel bookworm main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Sat, 19 Dec 2026 02:43:54 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:43:54 GMT
RUN [ -e /etc/apt/sources.list.d/debian.sources ] && srcs=/etc/apt/sources.list.d/debian.sources || srcs=/etc/apt/sources.list; sed -i -e 's,main *$,main contrib non-free,g' /etc/apt/sources.list.d/neurodebian.sources.list $srcs # buildkit
```

-	Layers:
	-	`sha256:7a0f09ed50fc45b7720dfd8e71b473402e44de0efabdc9f035e153a488a19033`  
		Last Modified: Sat, 19 Dec 2026 01:15:57 GMT  
		Size: 48.5 MB (48533776 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a63f1d1bee243a354b128716d6128c9514dcc9177b0a9d5666a39a6fd85b46d7`  
		Last Modified: Sat, 19 Dec 2026 02:44:00 GMT  
		Size: 11.3 MB (11273735 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:45d815a1f83d96d492f1621918d198fe5a1fbe4612d7c21da82a9fa580934bae`  
		Last Modified: Sat, 19 Dec 2026 02:44:00 GMT  
		Size: 1.9 KB (1899 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d7917cff4f5dbbcd6a057d801b47cff27ec2e800205e5d62593c1ddecb9d6add`  
		Last Modified: Sat, 19 Dec 2026 02:44:00 GMT  
		Size: 273.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:58a192e340ca97fa60ea0506141d690d9292f90dec0e4f98d3569a356455a427`  
		Last Modified: Sat, 19 Dec 2026 02:44:00 GMT  
		Size: 93.4 KB (93442 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:632bf4c06f3dc7d043e32e2cb6d4fe32beac7a4b694d01a543d9cbb283d3b60f`  
		Last Modified: Sat, 19 Dec 2026 02:44:01 GMT  
		Size: 449.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:nd120-non-free` - unknown; unknown

```console
$ docker pull neurodebian@sha256:d9b2dea52a937b6a72a1a9ddd76c31bac7dda74fb8584b26f1b383b21f095851
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.1 MB (4118400 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b007ac72172c430d7c4e038b28575f6868001abb652e694b2190a1a511db7696`

```dockerfile
```

-	Layers:
	-	`sha256:7c7c306f7ad296e9838adb795f0cd5ac19a7065da25735ecd0e67bd0ecee8284`  
		Last Modified: Sat, 19 Dec 2026 02:44:00 GMT  
		Size: 4.1 MB (4102408 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:969bdbd771531f2913156056ff4ab9762ef214e561ae62d2c8f4653a47daa0f8`  
		Last Modified: Sat, 19 Dec 2026 02:44:00 GMT  
		Size: 16.0 KB (15992 bytes)  
		MIME: application/vnd.in-toto+json

### `neurodebian:nd120-non-free` - linux; arm64 variant v8

```console
$ docker pull neurodebian@sha256:edfc25a95e182aa6592d4039417aaf2403023372a933b0856e4a53e660c00537
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **59.8 MB (59780618 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:93e1aa0b345396ea002e0a016eb73b9bf7b75e78a0be767a2e82ee3ee13c00de`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:48:03 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:48:03 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys DD95CC430502E37EF840ACEEA5D32F012649A5A9 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor DD95CC430502E37EF840ACEEA5D32F012649A5A9 > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Sat, 19 Dec 2026 02:48:03 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian bookworm main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel bookworm main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Sat, 19 Dec 2026 02:48:06 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:48:06 GMT
RUN [ -e /etc/apt/sources.list.d/debian.sources ] && srcs=/etc/apt/sources.list.d/debian.sources || srcs=/etc/apt/sources.list; sed -i -e 's,main *$,main contrib non-free,g' /etc/apt/sources.list.d/neurodebian.sources.list $srcs # buildkit
```

-	Layers:
	-	`sha256:100f19ce285856fb5d4ea208918929481fc18e73f4b87af515524504594d85d7`  
		Last Modified: Sat, 19 Dec 2026 01:15:51 GMT  
		Size: 48.4 MB (48431337 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:37c5c104b644147cb5c912165d58cf04672722f078b6c88c04a87cfa6805b2f7`  
		Last Modified: Sat, 19 Dec 2026 02:48:14 GMT  
		Size: 11.3 MB (11253048 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:994bd85eb8597395e7345354c299e47036f769e4166b82cb9b3c12643d416aa1`  
		Last Modified: Sat, 19 Dec 2026 02:48:13 GMT  
		Size: 1.9 KB (1899 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ea5cbb5c36621d7dbd673813e937619c4f5121c59c255e34dd58338f12e649d7`  
		Last Modified: Sat, 19 Dec 2026 02:48:13 GMT  
		Size: 271.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d85b680c05eeaa30bde3aba487b521bbdb6aaff6cbebbcb595916f1a2fc8d962`  
		Last Modified: Sat, 19 Dec 2026 02:48:14 GMT  
		Size: 93.6 KB (93612 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:22e6874b0475bd3b4f8b66652605a8a2ae17a2e819f6adce071cf88948127c79`  
		Last Modified: Sat, 19 Dec 2026 02:48:14 GMT  
		Size: 451.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:nd120-non-free` - unknown; unknown

```console
$ docker pull neurodebian@sha256:ca16e5e6e4af0c6013ffc84d52bf8afa9a080e2ed60ce970cb8faaa87d5e0426
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.1 MB (4118782 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:81a6099c600952e10901ef4b6ea1bad292f626477146b1961a222e909d5f5fa4`

```dockerfile
```

-	Layers:
	-	`sha256:820fe125c817d32baeb0736f2e9d27e62f8521f3151c616fccbff1711e004737`  
		Last Modified: Sat, 19 Dec 2026 02:48:14 GMT  
		Size: 4.1 MB (4102650 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b1a31cca8d5cdd1d646168f9106a276ce1ca2ca26c519da7e6a3e955741242e0`  
		Last Modified: Sat, 19 Dec 2026 02:48:13 GMT  
		Size: 16.1 KB (16132 bytes)  
		MIME: application/vnd.in-toto+json

### `neurodebian:nd120-non-free` - linux; 386

```console
$ docker pull neurodebian@sha256:295be8cd621566704ac950d637b38c3e31c7e51aedba411bc9f2b210b518cb38
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **61.3 MB (61305994 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:399f95440f7e0adfceceb7abfa0365133ca12c9f5c0918f8338aa014778d4ca5`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:43:45 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:43:46 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys DD95CC430502E37EF840ACEEA5D32F012649A5A9 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor DD95CC430502E37EF840ACEEA5D32F012649A5A9 > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Sat, 19 Dec 2026 02:43:46 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian bookworm main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel bookworm main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Sat, 19 Dec 2026 02:43:49 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:43:49 GMT
RUN [ -e /etc/apt/sources.list.d/debian.sources ] && srcs=/etc/apt/sources.list.d/debian.sources || srcs=/etc/apt/sources.list; sed -i -e 's,main *$,main contrib non-free,g' /etc/apt/sources.list.d/neurodebian.sources.list $srcs # buildkit
```

-	Layers:
	-	`sha256:7c43c7c39ec52ac0a1c2030ba9fad46d160831a4a01f51cad33512e855da174e`  
		Last Modified: Sat, 19 Dec 2026 01:16:07 GMT  
		Size: 49.5 MB (49515737 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3c1ee480f3b012213fb121b1223bedfe7ead6c799fdf629ed40a9e86a4753d1c`  
		Last Modified: Sat, 19 Dec 2026 02:43:57 GMT  
		Size: 11.7 MB (11694178 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:58525efd733e2f5e788b4969bf0bb4d740867f4f5584b8896883e5acb962aff0`  
		Last Modified: Sat, 19 Dec 2026 02:43:57 GMT  
		Size: 1.9 KB (1902 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b6bc5d8958756bc7169dd086ef46c7946379afb65d40bfc8c45ee86df55de9e1`  
		Last Modified: Sat, 19 Dec 2026 02:43:56 GMT  
		Size: 272.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:85241a3aac7d539caa4894b2d4f21ebc93b89f9b34b9037fcc98b1ce3867dd12`  
		Last Modified: Sat, 19 Dec 2026 02:43:57 GMT  
		Size: 93.5 KB (93456 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c76f434140c23b4c016d081ca00ad2c0e16aab5b48861c24d753a8d6f4ba62e3`  
		Last Modified: Sat, 19 Dec 2026 02:43:58 GMT  
		Size: 449.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:nd120-non-free` - unknown; unknown

```console
$ docker pull neurodebian@sha256:c2e48345098d0a7b2cd93ff72d2ce4016e4ade363ac04f25019f1d91092633a6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.1 MB (4116232 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:38ccea39aac65262a43783ee2d62252d6f9f28d36f3bb57cb89235d5e9ff0ce5`

```dockerfile
```

-	Layers:
	-	`sha256:91c9ad1e06e68d9a26646dfdbd72a043f5779b4fd59e6149e3dec939535c347d`  
		Last Modified: Sat, 19 Dec 2026 02:43:57 GMT  
		Size: 4.1 MB (4100270 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2655986768218023f80e649bd8ef83439f96224119fc3e1bf385fba681a4965b`  
		Last Modified: Sat, 19 Dec 2026 02:43:57 GMT  
		Size: 16.0 KB (15962 bytes)  
		MIME: application/vnd.in-toto+json

## `neurodebian:nd130`

```console
$ docker pull neurodebian@sha256:e3fe3dc4f5f7e1e0595c73133dd7893260dd950596e5bdbf390ed2fd60d826d8
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown

### `neurodebian:nd130` - linux; amd64

```console
$ docker pull neurodebian@sha256:aba4c26321fae09c347bdda84a2cdb9264e2d714a96419086e834b39814e6685
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **59.9 MB (59891476 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d6b6e600ed44ed8706e349687e7adc20e1a90bbd5fbe8b92d40ed4980bd13e17`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:44:02 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:44:02 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4E9A2E702A23C7C882574536439754ED1F42AA2C 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor 4E9A2E702A23C7C882574536439754ED1F42AA2C > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Sat, 19 Dec 2026 02:44:02 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian trixie main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel trixie main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Sat, 19 Dec 2026 02:44:05 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:b0a8c25fcc4a1bd6fb20746ceefa341604da76e8a8044eb166aa1ed4933a72c4`  
		Last Modified: Sat, 19 Dec 2026 01:17:06 GMT  
		Size: 49.5 MB (49503992 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f019496fb111aad9e01d8af71cc75276a8c91aaaf5ccf69ad4dde169b3654ee3`  
		Last Modified: Sat, 19 Dec 2026 02:44:13 GMT  
		Size: 10.3 MB (10294162 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5c510fc64dad5e7f47a285da21491e1aabe60c3030f8f676ed92b4697160a02f`  
		Last Modified: Sat, 19 Dec 2026 02:44:13 GMT  
		Size: 2.6 KB (2631 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5eadf95448c5b2477b9a2950fe2d05e5cb2be709400717a5efbd09ed79132990`  
		Last Modified: Sat, 19 Dec 2026 02:44:13 GMT  
		Size: 270.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3fc62e1b81c5c32107c5fdc8ab4cbedcebda24cc78d309c31977df0cede4b414`  
		Last Modified: Sat, 19 Dec 2026 02:44:13 GMT  
		Size: 90.4 KB (90421 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:nd130` - unknown; unknown

```console
$ docker pull neurodebian@sha256:09b4a5e243c1769e0852dab79ed506e7080d82e534109ee403d9ec059b288686
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3657852 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:194f583be0f97db5f2901f8c1f976058b4766c048f89ef8948601ea8fabc7254`

```dockerfile
```

-	Layers:
	-	`sha256:566d9bc0940f6370519685110872a9beb15795334ef7c2f16d2aea53fdf8bf94`  
		Last Modified: Sat, 19 Dec 2026 02:44:13 GMT  
		Size: 3.6 MB (3643601 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:52df0e618d635f8756018b4b8be258467b07ab54323fe34da9f40bb75902ab54`  
		Last Modified: Sat, 19 Dec 2026 02:44:12 GMT  
		Size: 14.3 KB (14251 bytes)  
		MIME: application/vnd.in-toto+json

### `neurodebian:nd130` - linux; arm64 variant v8

```console
$ docker pull neurodebian@sha256:cc311331974a543166e509856867c5a21d9fd76924190c90ca49c0fb5974a6bb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **60.0 MB (60040819 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:498d7340d21e669e83b845b44b77df319306dcfadb965350486e8f7192d0dec2`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:48:14 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:48:14 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4E9A2E702A23C7C882574536439754ED1F42AA2C 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor 4E9A2E702A23C7C882574536439754ED1F42AA2C > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Sat, 19 Dec 2026 02:48:15 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian trixie main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel trixie main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Sat, 19 Dec 2026 02:48:18 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:9eeb2fc611872e0b9548f57d45db97ff33c103cc7aa489d2a5e9ff497a7a23c0`  
		Last Modified: Sat, 19 Dec 2026 01:16:25 GMT  
		Size: 49.9 MB (49868065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:00b21dd348b5d4de8f0763705df3c1ad398a96f4d1a4dc6a8d2a382c61a6161a`  
		Last Modified: Sat, 19 Dec 2026 02:48:26 GMT  
		Size: 10.1 MB (10078842 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7df555763912921a800828d84e5dc3d675e45bde6ae54f647b36ae8df734e713`  
		Last Modified: Sat, 19 Dec 2026 02:48:26 GMT  
		Size: 2.6 KB (2632 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aec5cf3375c5fd18269235956a7f3ec10f6c9b1d9442caeb390d9d49c7914951`  
		Last Modified: Sat, 19 Dec 2026 02:48:26 GMT  
		Size: 270.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e3e0ceb53e8c20a3524e3400d395590a0c5f0f5d6434a15caf4c6f19abd556c1`  
		Last Modified: Sat, 19 Dec 2026 02:48:26 GMT  
		Size: 91.0 KB (91010 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:nd130` - unknown; unknown

```console
$ docker pull neurodebian@sha256:00980d02ec734ffc42fb677b58cd7d0e0d264527541614b42d569f36756d1740
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3658907 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fd73333e25dff2f345207a8749ab99120d7c84f2382ce5e1b3730b72924d76ae`

```dockerfile
```

-	Layers:
	-	`sha256:6592a8c00476c7b632c4ce22e6fe1b1589b1911ccbe5051c33b130a3e29c5487`  
		Last Modified: Sat, 19 Dec 2026 02:48:26 GMT  
		Size: 3.6 MB (3644519 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:cac43d56f6df6153d14d9db250f49d212c736f4f1768fd66351876ccb67fff75`  
		Last Modified: Sat, 19 Dec 2026 02:48:26 GMT  
		Size: 14.4 KB (14388 bytes)  
		MIME: application/vnd.in-toto+json

### `neurodebian:nd130` - linux; 386

```console
$ docker pull neurodebian@sha256:c88d147daa2595829050f35476985ec71d0053095d7e17041a41268cab0131f0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **61.6 MB (61583351 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:68b5e8027f6d64da24aac0417c9597a9b7ec8bf957aff873c032d580bdcb9e5e`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:43:47 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:43:47 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4E9A2E702A23C7C882574536439754ED1F42AA2C 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor 4E9A2E702A23C7C882574536439754ED1F42AA2C > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Sat, 19 Dec 2026 02:43:47 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian trixie main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel trixie main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Sat, 19 Dec 2026 02:43:52 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:b5d6bc4dd9660d84d41aa36abe69b542ce5a395d0186425129a5b428b0c744f1`  
		Last Modified: Sat, 19 Dec 2026 01:16:38 GMT  
		Size: 51.0 MB (51021430 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c044d5841740d397f153c31f83cf69c9ef1ec20d10f47ef392099f5b3dba15b9`  
		Last Modified: Sat, 19 Dec 2026 02:43:59 GMT  
		Size: 10.5 MB (10468258 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4b3d26db75c328d10f89da38938d7706571e4845f92b7e11b21ef3a7cf7ad2a5`  
		Last Modified: Sat, 19 Dec 2026 02:43:59 GMT  
		Size: 2.6 KB (2631 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8bd0f74bc0399e984aad53ecb32f79129e075b27f634e718d381fbf96c49741d`  
		Last Modified: Sat, 19 Dec 2026 02:43:59 GMT  
		Size: 269.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a036dd4c56994922b3c7959761da483dac7e680ea5992fcac3baa8b01e0416b9`  
		Last Modified: Sat, 19 Dec 2026 02:43:59 GMT  
		Size: 90.8 KB (90763 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:nd130` - unknown; unknown

```console
$ docker pull neurodebian@sha256:3f3765fffd4863e739044b010bd5ab81723ed5e9eb90c8e1f0abe45e54655b3b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3655668 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4f06523ace555cf36afc4d83577d12529bb58fd43bc2b7c14999cac875311fed`

```dockerfile
```

-	Layers:
	-	`sha256:548ba80abaf592e5a8cebe12682a39642974e3e829545e073f1b9a6f2f41dea9`  
		Last Modified: Sat, 19 Dec 2026 02:43:59 GMT  
		Size: 3.6 MB (3641450 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9112ff334854e8eec0f76930782296cab7477f9cce06f1622ae0c2f8e608526f`  
		Last Modified: Sat, 19 Dec 2026 02:43:59 GMT  
		Size: 14.2 KB (14218 bytes)  
		MIME: application/vnd.in-toto+json

## `neurodebian:nd130-non-free`

```console
$ docker pull neurodebian@sha256:17a1678e42ddc404766652245b91f496b84325e8c2678463e45a6482421a19be
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown

### `neurodebian:nd130-non-free` - linux; amd64

```console
$ docker pull neurodebian@sha256:a842652760c5e4b50d88d7afc88835991a1cd2ce589256b19603713a508201a8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **59.9 MB (59891882 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:32850832704809a2e663db1af75dea16d1c767caac485bdb7cbcd3a9f34ed4e1`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:44:03 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:44:04 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4E9A2E702A23C7C882574536439754ED1F42AA2C 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor 4E9A2E702A23C7C882574536439754ED1F42AA2C > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Sat, 19 Dec 2026 02:44:04 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian trixie main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel trixie main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Sat, 19 Dec 2026 02:44:06 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:44:07 GMT
RUN [ -e /etc/apt/sources.list.d/debian.sources ] && srcs=/etc/apt/sources.list.d/debian.sources || srcs=/etc/apt/sources.list; sed -i -e 's,main *$,main contrib non-free,g' /etc/apt/sources.list.d/neurodebian.sources.list $srcs # buildkit
```

-	Layers:
	-	`sha256:b0a8c25fcc4a1bd6fb20746ceefa341604da76e8a8044eb166aa1ed4933a72c4`  
		Last Modified: Sat, 19 Dec 2026 01:17:06 GMT  
		Size: 49.5 MB (49503992 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ef68b504e2cad05dcf8e1212ba856cb47fbe79243189e1ac257c9e3a64564d8e`  
		Last Modified: Sat, 19 Dec 2026 02:44:14 GMT  
		Size: 10.3 MB (10294168 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cee133e427ee5201f155ff15a9d3e80195ed07f8545729a2b65b64e51d3030d2`  
		Last Modified: Sat, 19 Dec 2026 02:44:14 GMT  
		Size: 2.6 KB (2636 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7125053d5bc8315913ac467afbf49d201c1288796d6558dd134249765033819c`  
		Last Modified: Sat, 19 Dec 2026 02:44:13 GMT  
		Size: 270.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:858920d8fcf51bca5577a96722df83ef1c941b1a9790bac0b6118d685c8c3917`  
		Last Modified: Sat, 19 Dec 2026 02:44:14 GMT  
		Size: 90.4 KB (90370 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:66f221a8f7205cbb7b5666e2f358fb6f767c5224cca85a88757f073225b8d79c`  
		Last Modified: Sat, 19 Dec 2026 02:44:15 GMT  
		Size: 446.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:nd130-non-free` - unknown; unknown

```console
$ docker pull neurodebian@sha256:db01c3ea63ab41eba8f4f6c1abdcdef2f2bd423bc57a9c52d12385166441d1a3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3659923 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:99326dc175fc9d53b8b63332a1d8418d7f6629e8e299eccac51f5bed881e5d6d`

```dockerfile
```

-	Layers:
	-	`sha256:00ac51ace6b25f7a664c6f42a947f670fcc18a2645461cc7626961e301579015`  
		Last Modified: Sat, 19 Dec 2026 02:44:14 GMT  
		Size: 3.6 MB (3643641 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:178f03094df764597d3e8e49d86eea00c93525f30dfd2bae771314a04058224f`  
		Last Modified: Sat, 19 Dec 2026 02:44:13 GMT  
		Size: 16.3 KB (16282 bytes)  
		MIME: application/vnd.in-toto+json

### `neurodebian:nd130-non-free` - linux; arm64 variant v8

```console
$ docker pull neurodebian@sha256:cd041e2387f8a482a6dc45cd6185512f4ed8fb4efb82cbcbf72a5b8caea40ad8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **60.0 MB (60041407 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:07344cd9d5c77cc27027de993601374414979725af461f70aa8d212ee4fcc88c`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:48:19 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:48:20 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4E9A2E702A23C7C882574536439754ED1F42AA2C 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor 4E9A2E702A23C7C882574536439754ED1F42AA2C > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Sat, 19 Dec 2026 02:48:20 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian trixie main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel trixie main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Sat, 19 Dec 2026 02:48:24 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:48:24 GMT
RUN [ -e /etc/apt/sources.list.d/debian.sources ] && srcs=/etc/apt/sources.list.d/debian.sources || srcs=/etc/apt/sources.list; sed -i -e 's,main *$,main contrib non-free,g' /etc/apt/sources.list.d/neurodebian.sources.list $srcs # buildkit
```

-	Layers:
	-	`sha256:9eeb2fc611872e0b9548f57d45db97ff33c103cc7aa489d2a5e9ff497a7a23c0`  
		Last Modified: Sat, 19 Dec 2026 01:16:25 GMT  
		Size: 49.9 MB (49868065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6daa2f0af5d9f6315ab9210bc49670feef5d054cf37d58fad6c57e4def7c6500`  
		Last Modified: Sat, 19 Dec 2026 02:48:31 GMT  
		Size: 10.1 MB (10078943 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2749c7687374302afb1af77138fd2f5311226a7d9e940923b8326c6a60483dc1`  
		Last Modified: Sat, 19 Dec 2026 02:48:30 GMT  
		Size: 2.6 KB (2635 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9e5ce9420457b783ba4e863fc3bbff0582f5353b0863a6543c11e766c2349c83`  
		Last Modified: Sat, 19 Dec 2026 02:48:31 GMT  
		Size: 270.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0ef1245f6d89f974cd74eaa76aba412d2e3bb2a4d54319e3502685019e34d352`  
		Last Modified: Sat, 19 Dec 2026 02:48:31 GMT  
		Size: 91.0 KB (91048 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:25ed03d95b5321299b5ae6a152b90869c09c47cfe8537847e9cc5241eac17d23`  
		Last Modified: Sat, 19 Dec 2026 02:48:32 GMT  
		Size: 446.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:nd130-non-free` - unknown; unknown

```console
$ docker pull neurodebian@sha256:1cd93d6bd5dae1818e11ecc682d806aa3e1b735a73b3a4ac53af8e413f559257
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3660993 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:37d19161b02c4a53314622d4478575c26c777e743c9ada4f3f85a806c610750d`

```dockerfile
```

-	Layers:
	-	`sha256:a91a044a3ef43b885ce97b1593c16b51e2e2ff2e28888a17fccda275c7b18963`  
		Last Modified: Sat, 19 Dec 2026 02:48:31 GMT  
		Size: 3.6 MB (3644559 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5151f5eff86daa672d68c205cf8b7206b001ab92fe6165d3ed0bb4bb528767e7`  
		Last Modified: Sat, 19 Dec 2026 02:48:31 GMT  
		Size: 16.4 KB (16434 bytes)  
		MIME: application/vnd.in-toto+json

### `neurodebian:nd130-non-free` - linux; 386

```console
$ docker pull neurodebian@sha256:fedaec4d816b697862206b20fb5dc0dc26fa20d1c418daf7536c57548882648e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **61.6 MB (61583794 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:56d47fbec0a32691cc682f39d760bc70adef04bbc73cde38a75e1a688de256b8`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:44:03 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:44:04 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4E9A2E702A23C7C882574536439754ED1F42AA2C 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor 4E9A2E702A23C7C882574536439754ED1F42AA2C > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Sat, 19 Dec 2026 02:44:04 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian trixie main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel trixie main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Sat, 19 Dec 2026 02:44:08 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:44:08 GMT
RUN [ -e /etc/apt/sources.list.d/debian.sources ] && srcs=/etc/apt/sources.list.d/debian.sources || srcs=/etc/apt/sources.list; sed -i -e 's,main *$,main contrib non-free,g' /etc/apt/sources.list.d/neurodebian.sources.list $srcs # buildkit
```

-	Layers:
	-	`sha256:b5d6bc4dd9660d84d41aa36abe69b542ce5a395d0186425129a5b428b0c744f1`  
		Last Modified: Sat, 19 Dec 2026 01:16:38 GMT  
		Size: 51.0 MB (51021430 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6bb7b1a9b6f0e894b670091fa4d3fbed6efd85dfb8e3a17a3178f5726fed5854`  
		Last Modified: Sat, 19 Dec 2026 02:44:16 GMT  
		Size: 10.5 MB (10468265 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cee133e427ee5201f155ff15a9d3e80195ed07f8545729a2b65b64e51d3030d2`  
		Last Modified: Sat, 19 Dec 2026 02:44:14 GMT  
		Size: 2.6 KB (2636 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7125053d5bc8315913ac467afbf49d201c1288796d6558dd134249765033819c`  
		Last Modified: Sat, 19 Dec 2026 02:44:13 GMT  
		Size: 270.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1c24488cb67975390ccba693d799f676a0f5f793a559e3cf9dff60630019ac9a`  
		Last Modified: Sat, 19 Dec 2026 02:44:16 GMT  
		Size: 90.7 KB (90748 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:23c7cd018b1dbdcb8f9d1266dada53bb9b16d4a67c8ca78598e2b3bdfab87092`  
		Last Modified: Sat, 19 Dec 2026 02:44:17 GMT  
		Size: 445.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:nd130-non-free` - unknown; unknown

```console
$ docker pull neurodebian@sha256:01d430dedcfc76197f1020e2c4f8e961fee90b78a7bebab2afa2f05732d63bc8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3657737 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f520e974c67e8048ff26342332d6d61a2a1aa404eba9a94f519f75da635ad6f2`

```dockerfile
```

-	Layers:
	-	`sha256:5877a9fbf334f36799b9d25a011918cfabac91b2565e4e78c4fecbb81efb01e7`  
		Last Modified: Sat, 19 Dec 2026 02:44:16 GMT  
		Size: 3.6 MB (3641490 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5eae976123ba92a3343b8639f323275693a8b176950050cebf5668ca0a17e78f`  
		Last Modified: Sat, 19 Dec 2026 02:44:16 GMT  
		Size: 16.2 KB (16247 bytes)  
		MIME: application/vnd.in-toto+json

## `neurodebian:nd140`

```console
$ docker pull neurodebian@sha256:c0b06f43973c7c5a3d2d69782709fb087db7dd67c8beca434f0d5fe7ed3f6c0f
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown

### `neurodebian:nd140` - linux; amd64

```console
$ docker pull neurodebian@sha256:5bd1e0c3f3a2c9cdb017a4b832d57a8a7a63ae510c116216e9b579fbdcffe7dc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **63.2 MB (63158168 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4ec2cf80a03fd35627d0f484a5f51c680a9ff46d3c484fdbde298921bea75d2e`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'forky' '@1797552000'
# Sat, 19 Dec 2026 02:44:13 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:44:14 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4E9A2E702A23C7C882574536439754ED1F42AA2C 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor 4E9A2E702A23C7C882574536439754ED1F42AA2C > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Sat, 19 Dec 2026 02:44:14 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian forky main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel forky main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Sat, 19 Dec 2026 02:44:17 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:2cab2f559d6a3eeb67c6481aad8aa9d71ff49bc1ee81be5647a0ec7d71b623d0`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 51.1 MB (51091888 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:057d1ea652e2e7178b17e3f08cab8a9d6920f00fc8c6844ce8dc393021e5d0ed`  
		Last Modified: Sat, 19 Dec 2026 02:44:24 GMT  
		Size: 12.0 MB (11972344 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9a4d0fed3201f97270d81f5e12d3969a36c6649e89cac5c3c53366e3eef76dde`  
		Last Modified: Sat, 19 Dec 2026 02:44:24 GMT  
		Size: 2.6 KB (2636 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f7fa77ccf66526435eedee6681b230333a25049a9f6cd54f13b149c4745d7d6`  
		Last Modified: Sat, 19 Dec 2026 02:44:24 GMT  
		Size: 270.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8d2a3ac2c5c75453330a5e44a2abf94b4391544881de0387b23e5fd39632e232`  
		Last Modified: Sat, 19 Dec 2026 02:44:24 GMT  
		Size: 91.0 KB (91030 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:nd140` - unknown; unknown

```console
$ docker pull neurodebian@sha256:052ff1d3e1f5d9049a07e1d0884a07d9f270873a8fb998fbe466914970326d03
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.6 MB (3644877 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4834d62dffb7120a6552d2f7ca53be97be7ea28ecf6a3b39a76dc0e6a8011a4f`

```dockerfile
```

-	Layers:
	-	`sha256:37a39851d09174f14d8fc8b9281fe44e003ce344629b9a7e515c1a4a03985cd1`  
		Last Modified: Sat, 19 Dec 2026 02:44:24 GMT  
		Size: 3.6 MB (3630945 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e3b58f66d3dde2e4cc90fc2d2996d745b6653c561082af48989777eb78bee7c2`  
		Last Modified: Sat, 19 Dec 2026 02:44:24 GMT  
		Size: 13.9 KB (13932 bytes)  
		MIME: application/vnd.in-toto+json

### `neurodebian:nd140` - linux; arm64 variant v8

```console
$ docker pull neurodebian@sha256:335ee5dfe2bdaa4c09588f8f7c1088da825c824a82b2acc70763cc943bbd3181
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **61.7 MB (61654398 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7c4c93971a90a418f6fe9a9adb9a8daf5610105dd005297ed473e382a01df04b`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'forky' '@1797552000'
# Sat, 19 Dec 2026 02:48:34 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:48:34 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4E9A2E702A23C7C882574536439754ED1F42AA2C 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor 4E9A2E702A23C7C882574536439754ED1F42AA2C > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Sat, 19 Dec 2026 02:48:34 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian forky main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel forky main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Sat, 19 Dec 2026 02:48:38 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:c879162ea2af92b7d1398ed6b59d616d73443807eaed17d985d02f99f4e274ab`  
		Last Modified: Sat, 19 Dec 2026 01:17:20 GMT  
		Size: 50.2 MB (50183610 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:55f2e4a7c43d6904bab115e193b2fda31638083fe7b1c00cc4f2af3d615597d0`  
		Last Modified: Sat, 19 Dec 2026 02:48:47 GMT  
		Size: 11.4 MB (11376397 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b5626e4dd85c6f68a8862eab491bf52c796ecf34eef8343280614d56cd713780`  
		Last Modified: Sat, 19 Dec 2026 02:48:47 GMT  
		Size: 2.6 KB (2632 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:513454e6a8556ba5dff931c5ebec5d33812f9fadcb358d2482615e3bf4bcaf92`  
		Last Modified: Sat, 19 Dec 2026 02:48:47 GMT  
		Size: 270.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:14ae05d27c10dd6634fb58af49b8e7e524c099abe5177cef8b263cbe12bcc72a`  
		Last Modified: Sat, 19 Dec 2026 02:48:47 GMT  
		Size: 91.5 KB (91489 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:nd140` - unknown; unknown

```console
$ docker pull neurodebian@sha256:874f31d71c290cdaa0848fe5a2c5c4eb7e29d279b759aac702e52d74b136e2e2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.6 MB (3647993 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a3104875a997d3b8e8d567e7398b0e2c6422b5259617ecc22b417a6e79c5bb4d`

```dockerfile
```

-	Layers:
	-	`sha256:6dfabf66dd2df04d2870458bcd6149d43806e07d32e00f452daa4f99a57afd5e`  
		Last Modified: Sat, 19 Dec 2026 02:48:47 GMT  
		Size: 3.6 MB (3633936 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9da667ac0b38ff12b1306e89fa3b33f1cf0ddc876a87895ca55a9210ffe6b357`  
		Last Modified: Sat, 19 Dec 2026 02:48:47 GMT  
		Size: 14.1 KB (14057 bytes)  
		MIME: application/vnd.in-toto+json

### `neurodebian:nd140` - linux; 386

```console
$ docker pull neurodebian@sha256:efb0099d65a0b289c8c0012cad6fcb804866579e551fc34d91d0166972a3599c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **64.4 MB (64376940 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a48a30cda0b4a826c15a5bf94d86d1139f7fec87af0cf8e5ca4993f85264f889`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'forky' '@1797552000'
# Sat, 19 Dec 2026 02:44:11 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:44:12 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4E9A2E702A23C7C882574536439754ED1F42AA2C 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor 4E9A2E702A23C7C882574536439754ED1F42AA2C > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Sat, 19 Dec 2026 02:44:12 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian forky main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel forky main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Sat, 19 Dec 2026 02:44:16 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:5272edad4ac362f2d18b77cbd49d6e7ff9857e57a81e7c99c35039e72557f86c`  
		Last Modified: Sat, 19 Dec 2026 01:16:21 GMT  
		Size: 52.1 MB (52147554 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:963feea72e3720acc359229b9372676c51c31d6d6bebc8bf4b53bd81af9ff741`  
		Last Modified: Sat, 19 Dec 2026 02:44:24 GMT  
		Size: 12.1 MB (12135148 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:069baf7c5f9abe9fe68f480938cb276b0ed414f95874ee5480de72a50fdafbca`  
		Last Modified: Sat, 19 Dec 2026 02:44:23 GMT  
		Size: 2.6 KB (2636 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:27e4773573d1e02da94e503ea7cd3373e3b8b14f5df524f7050ff005c965f27d`  
		Last Modified: Sat, 19 Dec 2026 02:44:23 GMT  
		Size: 271.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:920546ff7757d45c787d5c35e12dca89f591fc51c3c680f81cb64ba878544ba1`  
		Last Modified: Sat, 19 Dec 2026 02:44:23 GMT  
		Size: 91.3 KB (91331 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:nd140` - unknown; unknown

```console
$ docker pull neurodebian@sha256:37db4c0bd89d2f68f1101db869efb0123f54fc47383f71f7bfba73bf559d2940
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.6 MB (3642567 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:77962afeb4a442195511bc572dd23e9a90c77b5b0f8fee27d49f7bd1532b8106`

```dockerfile
```

-	Layers:
	-	`sha256:80a2ae9db595f3ee8bc5b5aace91c07473689158f1b3b0f4beb21a592392a294`  
		Last Modified: Sat, 19 Dec 2026 02:44:23 GMT  
		Size: 3.6 MB (3628663 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2fcef67885cd14adb5b365070f6ad2b4be2a89295d0326a54c3e61613b8d4752`  
		Last Modified: Sat, 19 Dec 2026 02:44:23 GMT  
		Size: 13.9 KB (13904 bytes)  
		MIME: application/vnd.in-toto+json

## `neurodebian:nd140-non-free`

```console
$ docker pull neurodebian@sha256:8f22e37f09d661cc7d7677d5a05dc275ed83db7c6e2079718d36b691f54b3a09
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown

### `neurodebian:nd140-non-free` - linux; amd64

```console
$ docker pull neurodebian@sha256:75749f2efd6e15564c62f3d9a753adc3ce4eb3b13e0420d3dbcc3187a45562cc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **63.2 MB (63158593 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:47076711ce7c7b41f92177e8b2324c99e110821178609680eb644e905d6395e4`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'forky' '@1797552000'
# Sat, 19 Dec 2026 02:44:27 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:44:27 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4E9A2E702A23C7C882574536439754ED1F42AA2C 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor 4E9A2E702A23C7C882574536439754ED1F42AA2C > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Sat, 19 Dec 2026 02:44:27 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian forky main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel forky main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Sat, 19 Dec 2026 02:44:30 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:44:30 GMT
RUN [ -e /etc/apt/sources.list.d/debian.sources ] && srcs=/etc/apt/sources.list.d/debian.sources || srcs=/etc/apt/sources.list; sed -i -e 's,main *$,main contrib non-free,g' /etc/apt/sources.list.d/neurodebian.sources.list $srcs # buildkit
```

-	Layers:
	-	`sha256:2cab2f559d6a3eeb67c6481aad8aa9d71ff49bc1ee81be5647a0ec7d71b623d0`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 51.1 MB (51091888 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:78870d4369244712fc426d2d74fad2f87f68a97a61adda159fea0d0df9fa79ab`  
		Last Modified: Sat, 19 Dec 2026 02:44:38 GMT  
		Size: 12.0 MB (11972351 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f2c2cc1fd1e6635ea9d64c59ad7616323ea5f125a4053b14a43484e811c26e95`  
		Last Modified: Sat, 19 Dec 2026 02:44:38 GMT  
		Size: 2.6 KB (2632 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:101c561610e647eadf3d817a1671e1bd0b71906857c924c5caeabe337bab8082`  
		Last Modified: Sat, 19 Dec 2026 02:44:38 GMT  
		Size: 270.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2a87d5591f2543f93433daf792b332b57ee6b443e7ce7abff0b4177b34b8c03e`  
		Last Modified: Sat, 19 Dec 2026 02:44:38 GMT  
		Size: 91.0 KB (91004 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:160af14ee5660d3c42f888a8c7e6278e92e75c137f4de32f0b94a7920c38837c`  
		Last Modified: Sat, 19 Dec 2026 02:44:39 GMT  
		Size: 448.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:nd140-non-free` - unknown; unknown

```console
$ docker pull neurodebian@sha256:ed8796b089437e8ad269d8701281a609099fec3d19795ac5f4d8ae7365890594
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.6 MB (3646940 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:370126475f805a30fa69d86aa820b697600e2efec6ecc73153242c4b3b9c5f4c`

```dockerfile
```

-	Layers:
	-	`sha256:73894d94b292dece84bbec6447f1e428097a255f36535b2f9eb33eddc0ae3297`  
		Last Modified: Sat, 19 Dec 2026 02:44:38 GMT  
		Size: 3.6 MB (3630981 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:87df94672a113ad10a04e7beca90beedc9317e065067d6b65301a32eb4450d59`  
		Last Modified: Sat, 19 Dec 2026 02:44:38 GMT  
		Size: 16.0 KB (15959 bytes)  
		MIME: application/vnd.in-toto+json

### `neurodebian:nd140-non-free` - linux; arm64 variant v8

```console
$ docker pull neurodebian@sha256:9ba4244cf3f5729f4990424c806b2affc115c59047dcd69a6bafb81eddb8f588
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **61.7 MB (61654784 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c70829199190c2ae7c242d036b289f2a620d57b3e828b7850cc16f9e0bde3634`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'forky' '@1797552000'
# Sat, 19 Dec 2026 02:48:29 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:48:29 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4E9A2E702A23C7C882574536439754ED1F42AA2C 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor 4E9A2E702A23C7C882574536439754ED1F42AA2C > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Sat, 19 Dec 2026 02:48:29 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian forky main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel forky main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Sat, 19 Dec 2026 02:48:33 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:48:33 GMT
RUN [ -e /etc/apt/sources.list.d/debian.sources ] && srcs=/etc/apt/sources.list.d/debian.sources || srcs=/etc/apt/sources.list; sed -i -e 's,main *$,main contrib non-free,g' /etc/apt/sources.list.d/neurodebian.sources.list $srcs # buildkit
```

-	Layers:
	-	`sha256:c879162ea2af92b7d1398ed6b59d616d73443807eaed17d985d02f99f4e274ab`  
		Last Modified: Sat, 19 Dec 2026 01:17:20 GMT  
		Size: 50.2 MB (50183610 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:12ee14042128745472093ad10d03cc7818479a99909cce5219e87885220a772d`  
		Last Modified: Sat, 19 Dec 2026 02:48:43 GMT  
		Size: 11.4 MB (11376374 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:90fc6cdfd7a3f509d26f7b4949a5ae59a69c99c67ebc5cd71918efeb7899f77a`  
		Last Modified: Sat, 19 Dec 2026 02:48:43 GMT  
		Size: 2.6 KB (2632 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a10170c7c4e894d003758d92e8bab100389bee7b3f40fe132524f8a8a683bf6e`  
		Last Modified: Sat, 19 Dec 2026 02:48:43 GMT  
		Size: 270.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ebfd55786e0605122584e64ee84ff38924e1514ef9816bc0a533ed2891c1ccca`  
		Last Modified: Sat, 19 Dec 2026 02:48:43 GMT  
		Size: 91.5 KB (91450 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ed9ccffae4b3029d4f6831dba423b4bcef00e3c135074f1a16ca95085fea94b7`  
		Last Modified: Sat, 19 Dec 2026 02:48:44 GMT  
		Size: 448.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:nd140-non-free` - unknown; unknown

```console
$ docker pull neurodebian@sha256:4e8809388ec35fc728b27d9f5dc2379e1b61a9ec9f158f3a30c1cc8d834d5666
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3650071 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b50e2887aa434cd48d75ba998796d4bb0ea1e1141578482e7fec81733ab77182`

```dockerfile
```

-	Layers:
	-	`sha256:10650153dc0802ee23731f1df2ce6b4071cf8d4715e2566d841a0943ce778677`  
		Last Modified: Sat, 19 Dec 2026 02:48:43 GMT  
		Size: 3.6 MB (3633972 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3ad4ddc036dc3080b924c57de8773be885e4f29219feb437a22a2d4a59fc1191`  
		Last Modified: Sat, 19 Dec 2026 02:48:43 GMT  
		Size: 16.1 KB (16099 bytes)  
		MIME: application/vnd.in-toto+json

### `neurodebian:nd140-non-free` - linux; 386

```console
$ docker pull neurodebian@sha256:f6817b11b401fe35845fb9b3aeee7df93132a8af079a39b6ae75afd41a86ab69
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **64.4 MB (64377605 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1d727f9095a71c3a85ebf10e3bced685a9e2cfc80f98fab2932d36c8bf9f1bd3`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'forky' '@1797552000'
# Sat, 19 Dec 2026 02:44:11 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:44:11 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4E9A2E702A23C7C882574536439754ED1F42AA2C 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor 4E9A2E702A23C7C882574536439754ED1F42AA2C > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Sat, 19 Dec 2026 02:44:12 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian forky main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel forky main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Sat, 19 Dec 2026 02:44:16 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:44:16 GMT
RUN [ -e /etc/apt/sources.list.d/debian.sources ] && srcs=/etc/apt/sources.list.d/debian.sources || srcs=/etc/apt/sources.list; sed -i -e 's,main *$,main contrib non-free,g' /etc/apt/sources.list.d/neurodebian.sources.list $srcs # buildkit
```

-	Layers:
	-	`sha256:5272edad4ac362f2d18b77cbd49d6e7ff9857e57a81e7c99c35039e72557f86c`  
		Last Modified: Sat, 19 Dec 2026 01:16:21 GMT  
		Size: 52.1 MB (52147554 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:adb1e92cfa5b77a485796424e7db93e974685f5f8813787184d84fa837efe439`  
		Last Modified: Sat, 19 Dec 2026 02:44:23 GMT  
		Size: 12.1 MB (12135363 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:be736b4729e29a7d649a3bdc5c43f4307ba0cc86776f7437fa4df22be5a76a90`  
		Last Modified: Sat, 19 Dec 2026 02:44:23 GMT  
		Size: 2.6 KB (2632 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bba84689f0f55e2450290f48fd4ac0e17eb31d9846bec89462b714b816f7e6df`  
		Last Modified: Sat, 19 Dec 2026 02:44:23 GMT  
		Size: 273.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:061a62fa17336e4cc49d6082b661775968d6b530869e80227f7187a511ea8ea0`  
		Last Modified: Sat, 19 Dec 2026 02:44:23 GMT  
		Size: 91.3 KB (91338 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b8440bb3981d5c955b7119d4cd3659111eec4e9c9d08d68d4cb01625619a4ff3`  
		Last Modified: Sat, 19 Dec 2026 02:44:24 GMT  
		Size: 445.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:nd140-non-free` - unknown; unknown

```console
$ docker pull neurodebian@sha256:27240277f80dfc4bd2a533acc59733b7c477046031469206e6b12df6938c7421
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.6 MB (3644628 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:01f9e0da7f61b6a66331bc465e6b2dc0579d6ba45275d4facf1da5f26206bfd6`

```dockerfile
```

-	Layers:
	-	`sha256:3c0b2a8c6efe0562231d37ffd99908743e8947ef6e52de5a41569fdd1d2c3973`  
		Last Modified: Sat, 19 Dec 2026 02:44:23 GMT  
		Size: 3.6 MB (3628699 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:dfe4918546b51a44b54ddd17dc897d98f124629e9b8ff57cde1d739158caaa63`  
		Last Modified: Sat, 19 Dec 2026 02:44:23 GMT  
		Size: 15.9 KB (15929 bytes)  
		MIME: application/vnd.in-toto+json

## `neurodebian:nd22.04`

```console
$ docker pull neurodebian@sha256:8511b50169f84e9df5d7216a1136c556d8b6b914e366e0e91a0e94226c647706
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `neurodebian:nd22.04` - linux; amd64

```console
$ docker pull neurodebian@sha256:b29ea3849f0b4f2a80906c104ed86735d0a803f7c90fbc4951fc88a6a875b1ba
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **33.6 MB (33617352 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e5e3e4fb52d30016ab7a106567e1fb0107a482090a76b1f68243938236419d77`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Mon, 14 Dec 2026 20:14:08 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:14:08 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:14:08 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:14:13 GMT
ADD file:ce53e00103d03b64ec318929664474576ed41d42faedfc5e39176cabf8dedb07 in / 
# Mon, 14 Dec 2026 20:14:13 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:45:57 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:45:58 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys DD95CC430502E37EF840ACEEA5D32F012649A5A9 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor DD95CC430502E37EF840ACEEA5D32F012649A5A9 > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Wed, 16 Dec 2026 02:45:58 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian jammy main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel jammy main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Wed, 16 Dec 2026 02:46:02 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:c9d5474fbbdf42c1b4618ae53b4ed8653f0d60cf1e3bc0f062290a0c717df00a`  
		Last Modified: Mon, 14 Dec 2026 21:35:32 GMT  
		Size: 29.9 MB (29877208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1703cf51f6ae2fa244e53dd757a0b072e1adf38412d166fac7df0524eb70466f`  
		Last Modified: Wed, 16 Dec 2026 02:46:08 GMT  
		Size: 3.6 MB (3626050 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8371e7a5b282c03c33fdda7a6d3a56ad0912d6bcf9aa68e323529e1928b3093d`  
		Last Modified: Wed, 16 Dec 2026 02:46:08 GMT  
		Size: 1.9 KB (1902 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aac0e760fccdec69bd31d068da09b83f6bbb505278d370dd8f792ff164b19680`  
		Last Modified: Wed, 16 Dec 2026 02:46:08 GMT  
		Size: 273.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b4db25a8234fb9dafbe7c28f12707dd67c1fff57170288e645a57c1209f86b7e`  
		Last Modified: Wed, 16 Dec 2026 02:46:08 GMT  
		Size: 111.9 KB (111919 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:nd22.04` - unknown; unknown

```console
$ docker pull neurodebian@sha256:e22f2261a5de8b83275572ca7f5f97905f580d8c2efd4348aff2d2824f2bafc8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.2 MB (2241099 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:919b07488193f504eb1a9919d66a2f82abb730fc19e59d2c5527f9c40503fec9`

```dockerfile
```

-	Layers:
	-	`sha256:634e8cec89d4c4939f74481fe89f293241f72ff8022ad02358f663212f3d6da5`  
		Last Modified: Wed, 16 Dec 2026 02:46:08 GMT  
		Size: 2.2 MB (2227167 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ad75423bf893cddd121ddde3fe6b3b17584854122fa33a4b2d99c4966e9d57bb`  
		Last Modified: Wed, 16 Dec 2026 02:46:08 GMT  
		Size: 13.9 KB (13932 bytes)  
		MIME: application/vnd.in-toto+json

### `neurodebian:nd22.04` - linux; arm64 variant v8

```console
$ docker pull neurodebian@sha256:3029c99d3dc653d4a9a02319c2ae097b48c97f6f2c9dd4e74c74939fadb6a26a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **31.5 MB (31536225 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6d82ff782d6bdd9b15eb4b6f165baa230edda785a1d975a08a0bb8e50d662de3`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Mon, 14 Dec 2026 20:15:56 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:15:56 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:15:56 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:15:59 GMT
ADD file:99e6c8f4e8aecfe6da8f9637b2dae462ccb9c9596be91df01e01805e76a7057f in / 
# Mon, 14 Dec 2026 20:15:59 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:47:05 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:47:06 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys DD95CC430502E37EF840ACEEA5D32F012649A5A9 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor DD95CC430502E37EF840ACEEA5D32F012649A5A9 > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Wed, 16 Dec 2026 02:47:06 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian jammy main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel jammy main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Wed, 16 Dec 2026 02:47:11 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:1d0ec1f7c4a7b50234a6cedf102270d045d296c725dcb79cb445006d136a81a1`  
		Last Modified: Mon, 14 Dec 2026 21:35:39 GMT  
		Size: 27.8 MB (27810367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f3261fecbc9612e1e41826035e6101bf3284a9837c749f8073f95b4116b31a26`  
		Last Modified: Wed, 16 Dec 2026 02:47:17 GMT  
		Size: 3.6 MB (3611894 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:049ed69dbc782a51f29688260ea4a319b1a03c989a7b012a4073670846672f95`  
		Last Modified: Wed, 16 Dec 2026 02:47:17 GMT  
		Size: 1.9 KB (1902 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fb406e016e0cab3c61f21aec532082471d00772251c37aea8e6f97b21b4d30ea`  
		Last Modified: Wed, 16 Dec 2026 02:47:17 GMT  
		Size: 273.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a4dd7bc37bbbc04e00712fa22852c410ce26a5c7d152df1dc759b7e498ef0236`  
		Last Modified: Wed, 16 Dec 2026 02:47:17 GMT  
		Size: 111.8 KB (111789 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:nd22.04` - unknown; unknown

```console
$ docker pull neurodebian@sha256:4f442d821f817f1fbfe8196d49d5f30e2555c59880729e55343716ecf065de6e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.2 MB (2241484 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:95604cc20eaac8b54fcbe2c9deac39818b6ab79d5fd79cf33fa99f2e5b519be6`

```dockerfile
```

-	Layers:
	-	`sha256:0924c7a9a2804fb1801f1cd513af006c84f38742dc665e488fc9ebaf0bae8246`  
		Last Modified: Wed, 16 Dec 2026 02:47:17 GMT  
		Size: 2.2 MB (2227427 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:77b2c92f96c071f5871ad4f396f96492c228616096566a3be83e663b2332e1bb`  
		Last Modified: Wed, 16 Dec 2026 02:47:17 GMT  
		Size: 14.1 KB (14057 bytes)  
		MIME: application/vnd.in-toto+json

## `neurodebian:nd22.04-non-free`

```console
$ docker pull neurodebian@sha256:d2e2d6167e7f9d7faffaeea2305bbbaea92799173ceef995b20e036a3b13dd33
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `neurodebian:nd22.04-non-free` - linux; amd64

```console
$ docker pull neurodebian@sha256:340a685c88fabbfa04e1caafd873277746cc8ee1d3d7e4329670a4fb806c47d9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **33.6 MB (33617697 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:818ed2cedb8b4c8551e400fe574d3ffaf334ce49d72c1cf108ae1595f605dd56`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Mon, 14 Dec 2026 20:14:08 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:14:08 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:14:08 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:14:13 GMT
ADD file:ce53e00103d03b64ec318929664474576ed41d42faedfc5e39176cabf8dedb07 in / 
# Mon, 14 Dec 2026 20:14:13 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:45:58 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:45:58 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys DD95CC430502E37EF840ACEEA5D32F012649A5A9 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor DD95CC430502E37EF840ACEEA5D32F012649A5A9 > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Wed, 16 Dec 2026 02:45:58 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian jammy main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel jammy main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Wed, 16 Dec 2026 02:46:03 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:46:03 GMT
RUN [ -e /etc/apt/sources.list.d/debian.sources ] && srcs=/etc/apt/sources.list.d/debian.sources || srcs=/etc/apt/sources.list; sed -i -e 's,main *$,main contrib non-free,g' /etc/apt/sources.list.d/neurodebian.sources.list; grep -q 'deb .* multiverse$' $srcs || sed -i -e 's,universe *$,universe multiverse,g' $srcs # buildkit
```

-	Layers:
	-	`sha256:c9d5474fbbdf42c1b4618ae53b4ed8653f0d60cf1e3bc0f062290a0c717df00a`  
		Last Modified: Mon, 14 Dec 2026 21:35:32 GMT  
		Size: 29.9 MB (29877208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f9c26ea78d705708af6025a0bccd0ad4002ccfb49556916fd80482ab91f5131b`  
		Last Modified: Wed, 16 Dec 2026 02:46:09 GMT  
		Size: 3.6 MB (3626082 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8371e7a5b282c03c33fdda7a6d3a56ad0912d6bcf9aa68e323529e1928b3093d`  
		Last Modified: Wed, 16 Dec 2026 02:46:08 GMT  
		Size: 1.9 KB (1902 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aac0e760fccdec69bd31d068da09b83f6bbb505278d370dd8f792ff164b19680`  
		Last Modified: Wed, 16 Dec 2026 02:46:08 GMT  
		Size: 273.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ef2251c9e75ebd5d19bffef718fff68933c5b5f69c7b3c68d90cad2a3d9b8773`  
		Last Modified: Wed, 16 Dec 2026 02:46:09 GMT  
		Size: 112.0 KB (111950 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4a453dd737d3ddb88c1e261da96d67931949b95f64df1c5fdeb1e6af288b8343`  
		Last Modified: Wed, 16 Dec 2026 02:46:10 GMT  
		Size: 282.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:nd22.04-non-free` - unknown; unknown

```console
$ docker pull neurodebian@sha256:0171fdebca306dfb642682811aa0769c14cd9aab8770551cffec12edd519bee3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.2 MB (2243366 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5d89f59617193347d956d33dd3760351062fa9b93a32fb67a7769c5c9f98d814`

```dockerfile
```

-	Layers:
	-	`sha256:9a469f7a1cab8cf3faa68ef220fde8488abd1626584b9a8702dcb8ed3154db1e`  
		Last Modified: Wed, 16 Dec 2026 02:46:09 GMT  
		Size: 2.2 MB (2227203 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ae5cdc766baa9763fdd4dab11ef803eccfbc3e3490e5af621676c3dff7b75911`  
		Last Modified: Wed, 16 Dec 2026 02:46:09 GMT  
		Size: 16.2 KB (16163 bytes)  
		MIME: application/vnd.in-toto+json

### `neurodebian:nd22.04-non-free` - linux; arm64 variant v8

```console
$ docker pull neurodebian@sha256:41c2f84ba13bf90adec74d01498808e76bca54f743b2a50ef7f23a87cc5cb061
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **31.5 MB (31536549 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f68203110d1e884deb00ae85f380539853e0bd6c9b26480452e9b64a92e5e5ef`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Mon, 14 Dec 2026 20:15:56 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:15:56 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:15:56 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:15:59 GMT
ADD file:99e6c8f4e8aecfe6da8f9637b2dae462ccb9c9596be91df01e01805e76a7057f in / 
# Mon, 14 Dec 2026 20:15:59 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:47:19 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:47:20 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys DD95CC430502E37EF840ACEEA5D32F012649A5A9 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor DD95CC430502E37EF840ACEEA5D32F012649A5A9 > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Wed, 16 Dec 2026 02:47:20 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian jammy main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel jammy main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Wed, 16 Dec 2026 02:47:26 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:47:26 GMT
RUN [ -e /etc/apt/sources.list.d/debian.sources ] && srcs=/etc/apt/sources.list.d/debian.sources || srcs=/etc/apt/sources.list; sed -i -e 's,main *$,main contrib non-free,g' /etc/apt/sources.list.d/neurodebian.sources.list; grep -q 'deb .* multiverse$' $srcs || sed -i -e 's,universe *$,universe multiverse,g' $srcs # buildkit
```

-	Layers:
	-	`sha256:1d0ec1f7c4a7b50234a6cedf102270d045d296c725dcb79cb445006d136a81a1`  
		Last Modified: Mon, 14 Dec 2026 21:35:39 GMT  
		Size: 27.8 MB (27810367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5a17c0951650f48b06b53fb98a1aec209d7c0f6c2af8e73d853c33c7a59989af`  
		Last Modified: Wed, 16 Dec 2026 02:47:32 GMT  
		Size: 3.6 MB (3611941 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f81781e1b394b378f47451117b4d2bee8866442a5887e0853642b115bd99e342`  
		Last Modified: Wed, 16 Dec 2026 02:47:31 GMT  
		Size: 1.9 KB (1903 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d788d8739e916c6503324a05c3a6b0056746ba016d7b7fc2dd325fe58a66babf`  
		Last Modified: Wed, 16 Dec 2026 02:47:31 GMT  
		Size: 274.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4519b9518d573c67cc2b23bc8e6133587f0e2ff5b5e77fb5123de4b16f2240a2`  
		Last Modified: Wed, 16 Dec 2026 02:47:31 GMT  
		Size: 111.8 KB (111781 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bed90c92044df1333aa85f7dbc23b3da26abc7d9a18c7a0261e3a1cc235fdf3a`  
		Last Modified: Wed, 16 Dec 2026 02:47:32 GMT  
		Size: 283.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:nd22.04-non-free` - unknown; unknown

```console
$ docker pull neurodebian@sha256:6b08b46905b350a47e0067169177ff6e1a837d21befa8e88c04740ad2fb349fe
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.2 MB (2243766 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:04836958a72879137174af0b640ec7921c2ea3e7920396399b7589a51e41eec4`

```dockerfile
```

-	Layers:
	-	`sha256:512787edb17ca9c14c8c1ea58ea632100c9b724ee48b2491d1b5ac3ff0a9f451`  
		Last Modified: Wed, 16 Dec 2026 02:47:31 GMT  
		Size: 2.2 MB (2227463 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6c319d1b142e2e88fe0921dd6a0e5e7949680f0eb63ecbe0c6f1f8e0919bc665`  
		Last Modified: Wed, 16 Dec 2026 02:47:31 GMT  
		Size: 16.3 KB (16303 bytes)  
		MIME: application/vnd.in-toto+json

## `neurodebian:nd24.04`

```console
$ docker pull neurodebian@sha256:86e546ef57513b232687ba7446f24f3bd8ce0b11fb3d296eef278547cf790b97
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `neurodebian:nd24.04` - linux; amd64

```console
$ docker pull neurodebian@sha256:6c615e709ae3b1661e2879333b3ecae261ac034c5194eacf5de39bb0077e2c59
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **33.5 MB (33471783 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b80d5f38cb42612466e6111ab4c671d1a9e4cf19212cd5ebe1dfcf525e51f0a5`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:33 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:33 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:33 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:28:36 GMT
ADD file:386e8095830c34a79fdb0d6c794ef42edc41f22d265be423b66bf5f7812db703 in / 
# Mon, 14 Dec 2026 21:28:37 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:45:58 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:45:59 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4E9A2E702A23C7C882574536439754ED1F42AA2C 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor 4E9A2E702A23C7C882574536439754ED1F42AA2C > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Wed, 16 Dec 2026 02:45:59 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian noble main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel noble main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Wed, 16 Dec 2026 02:46:03 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9dcac1c7be8d90cb9d80032a1ef23f4fc6cdbbf8fa197c2eb315adc5d059bead`  
		Last Modified: Wed, 16 Dec 2026 02:46:09 GMT  
		Size: 3.6 MB (3568250 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1cc818093a6c129ab5de407bb6a90d1a6a4a17dc11510fc5876f6dd47741711f`  
		Last Modified: Wed, 16 Dec 2026 02:46:09 GMT  
		Size: 2.6 KB (2637 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:219758dfb6a15218761510b103245ed7dc72dc02e50108f53615006fbc5d14d6`  
		Last Modified: Wed, 16 Dec 2026 02:46:09 GMT  
		Size: 272.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:46a9685ad1ae889d1d1a8c2d251f6d0183c03989975cf19dd53ff2e2ed59f7ce`  
		Last Modified: Wed, 16 Dec 2026 02:46:09 GMT  
		Size: 104.8 KB (104799 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:nd24.04` - unknown; unknown

```console
$ docker pull neurodebian@sha256:a0d386f062e8e75096a8ce9760a78e01f03bb2f744046270585206ef1a78121c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.2 MB (2157975 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d8216de0c99c3f63bb5377048988bb704e898b7f9e3941738440344d35ea0866`

```dockerfile
```

-	Layers:
	-	`sha256:f42924f149cda48bed272c4f8ce3b179513aeea59dff6e2149f2cfcded071d1f`  
		Last Modified: Wed, 16 Dec 2026 02:46:09 GMT  
		Size: 2.1 MB (2144043 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:703899dd8c0db478c3636cfcf16664820814474f30487eb8b97bd05cb5c08d37`  
		Last Modified: Wed, 16 Dec 2026 02:46:09 GMT  
		Size: 13.9 KB (13932 bytes)  
		MIME: application/vnd.in-toto+json

### `neurodebian:nd24.04` - linux; arm64 variant v8

```console
$ docker pull neurodebian@sha256:29a2bb7533f6aa3ba72898c572f4c3121ad4f49ac31b9372e38dcaf7bfbbc0d9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **32.6 MB (32642964 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b40f85033f2e5ae5e62c5bf9cc8e36add67f6396cc5a6edb47600a60cf104870`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:59 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:59 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:29:02 GMT
ADD file:4083c8fc46a7ac99a1dbd21c49b0aac6cbb5f4b22a18d9ea2e5006913a76784d in / 
# Mon, 14 Dec 2026 21:29:02 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:47:17 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:47:18 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4E9A2E702A23C7C882574536439754ED1F42AA2C 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor 4E9A2E702A23C7C882574536439754ED1F42AA2C > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Wed, 16 Dec 2026 02:47:18 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian noble main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel noble main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Wed, 16 Dec 2026 02:47:23 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9868ecf4b941fbd29fad0a6ea079703201717f68a50cf07cf4c82dbddf16a322`  
		Last Modified: Wed, 16 Dec 2026 02:47:29 GMT  
		Size: 3.6 MB (3566496 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ca3f3acaa1206ce616def9924cc1c62e054faf150ff7a2be945d99b2292aad5c`  
		Last Modified: Wed, 16 Dec 2026 02:47:29 GMT  
		Size: 2.6 KB (2636 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aa6c4dc1002d2426e46b2a8487bb7d218086510824f9d75cce0d382dc49b3abe`  
		Last Modified: Wed, 16 Dec 2026 02:47:29 GMT  
		Size: 274.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b7a3723f43dafa89b2da68e64d51f843d4c73d68ecaa39faf63a39166ccac4f2`  
		Last Modified: Wed, 16 Dec 2026 02:47:29 GMT  
		Size: 105.8 KB (105842 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:nd24.04` - unknown; unknown

```console
$ docker pull neurodebian@sha256:0e57611d0b464392e4a22c7e5c856a030eafa3660172c1f441da728d375c2f18
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.2 MB (2159146 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:229d31108ee187a83fb91e63a020cac694f77f04560ea1bc3c9fb9c4d3f08da9`

```dockerfile
```

-	Layers:
	-	`sha256:af5370c10341f305c479642a93dc1e4fbe2e2d296a2b6041fd727ac19c36d3ac`  
		Last Modified: Wed, 16 Dec 2026 02:47:29 GMT  
		Size: 2.1 MB (2145088 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9cd300edd7039169226b9a7e2b47c94fbfb9dc0d4f02fe4746de79beb5995612`  
		Last Modified: Wed, 16 Dec 2026 02:47:29 GMT  
		Size: 14.1 KB (14058 bytes)  
		MIME: application/vnd.in-toto+json

## `neurodebian:nd24.04-non-free`

```console
$ docker pull neurodebian@sha256:633cbfda366839fea261fcaa7d3a42288da7b69650e9aa48d02c741265bacced
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `neurodebian:nd24.04-non-free` - linux; amd64

```console
$ docker pull neurodebian@sha256:4c4ea98e9fe9dffca23b87509e7fedc93969d4558d878e6b3e3ab9870f340daf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **33.5 MB (33472269 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7b93639963cf81510fe8f4e134c0f2eb6dd6f785ebe2e02056cf58eb7c68a435`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:33 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:33 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:33 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:28:36 GMT
ADD file:386e8095830c34a79fdb0d6c794ef42edc41f22d265be423b66bf5f7812db703 in / 
# Mon, 14 Dec 2026 21:28:37 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:45:59 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:45:59 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4E9A2E702A23C7C882574536439754ED1F42AA2C 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor 4E9A2E702A23C7C882574536439754ED1F42AA2C > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Wed, 16 Dec 2026 02:46:00 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian noble main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel noble main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Wed, 16 Dec 2026 02:46:03 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:46:04 GMT
RUN [ -e /etc/apt/sources.list.d/debian.sources ] && srcs=/etc/apt/sources.list.d/debian.sources || srcs=/etc/apt/sources.list; sed -i -e 's,main *$,main contrib non-free,g' /etc/apt/sources.list.d/neurodebian.sources.list; grep -q 'deb .* multiverse$' $srcs || sed -i -e 's,universe *$,universe multiverse,g' $srcs # buildkit
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:45f725dc282bd765fa6604575fb500537e5002a7c02ea8b21af914c8b5c6be0b`  
		Last Modified: Wed, 16 Dec 2026 02:46:10 GMT  
		Size: 3.6 MB (3568305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8b7c244c707843b4a245c01dd0aabaab3ce541ac32bbac7a85cdb30f430d9bac`  
		Last Modified: Wed, 16 Dec 2026 02:46:09 GMT  
		Size: 2.6 KB (2637 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f034c9ef88c9e0ff64d6ba81655344e7053a2c1aabf42ca454fb9fdd0ec1e80f`  
		Last Modified: Wed, 16 Dec 2026 02:46:09 GMT  
		Size: 272.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:93a8c13cd5b30d91821b064f0a40a3144c55fabff501fed4e764e3ecc30af172`  
		Last Modified: Wed, 16 Dec 2026 02:46:10 GMT  
		Size: 104.8 KB (104798 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:25641e64868f602864dc83791a0900f1d0665702bec7a5bd3b6e8c36618c6037`  
		Last Modified: Wed, 16 Dec 2026 02:46:10 GMT  
		Size: 432.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:nd24.04-non-free` - unknown; unknown

```console
$ docker pull neurodebian@sha256:d785b3908f57e26f4c3c5a0e7695174f1fd3daf0c1beb6439e383ee0471118d4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.2 MB (2160240 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a0bd6eec8895d0bd5ba49676d23efa8bccdb6a19eafb5f6d241ad99ba78928a3`

```dockerfile
```

-	Layers:
	-	`sha256:9e118870f6b3e2c5c1d914f0626d389855a7e6f591c067c23a2a3bdb63fd7f63`  
		Last Modified: Wed, 16 Dec 2026 02:46:10 GMT  
		Size: 2.1 MB (2144079 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:757573f87a2ff7b8ca6b66136f61e6a33cc7a6de7e6ba212cfbce9509432e9a7`  
		Last Modified: Wed, 16 Dec 2026 02:46:09 GMT  
		Size: 16.2 KB (16161 bytes)  
		MIME: application/vnd.in-toto+json

### `neurodebian:nd24.04-non-free` - linux; arm64 variant v8

```console
$ docker pull neurodebian@sha256:dec66a9a4043cd9191f9a1121dcb7c57bffb2a27c3cdb8fb98a22748f6c16c24
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **32.6 MB (32643234 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:44500a5c8e1b3c19c8d3a423c7b80064565fe706ae5f4710f4a6220d682a54bf`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:59 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:59 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:29:02 GMT
ADD file:4083c8fc46a7ac99a1dbd21c49b0aac6cbb5f4b22a18d9ea2e5006913a76784d in / 
# Mon, 14 Dec 2026 21:29:02 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:47:19 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:47:20 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4E9A2E702A23C7C882574536439754ED1F42AA2C 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor 4E9A2E702A23C7C882574536439754ED1F42AA2C > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Wed, 16 Dec 2026 02:47:20 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian noble main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel noble main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Wed, 16 Dec 2026 02:47:24 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:47:24 GMT
RUN [ -e /etc/apt/sources.list.d/debian.sources ] && srcs=/etc/apt/sources.list.d/debian.sources || srcs=/etc/apt/sources.list; sed -i -e 's,main *$,main contrib non-free,g' /etc/apt/sources.list.d/neurodebian.sources.list; grep -q 'deb .* multiverse$' $srcs || sed -i -e 's,universe *$,universe multiverse,g' $srcs # buildkit
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ef2d11275b25b713a44257aaaed42b0ae469c8b1202e5f7c80575b35c5cc4679`  
		Last Modified: Wed, 16 Dec 2026 02:47:30 GMT  
		Size: 3.6 MB (3566412 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a7c849f01f6f857dbf379a471ddcbf55444b382a28cfe274723b768581589d56`  
		Last Modified: Wed, 16 Dec 2026 02:47:30 GMT  
		Size: 2.6 KB (2638 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eb898ac954e84bb532aaf2ca454179941b0ec716303ba91143ac02cd3fbe55a0`  
		Last Modified: Wed, 16 Dec 2026 02:47:30 GMT  
		Size: 274.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:23e4efb4aab7ae6dadeca960fe6417bc2faa6323470a61311bc5aaf89c160ad8`  
		Last Modified: Wed, 16 Dec 2026 02:47:30 GMT  
		Size: 105.8 KB (105765 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bf39a4e89728f9c97602b56671bd29a004842223a616010f4f5ccabfbb54fe17`  
		Last Modified: Wed, 16 Dec 2026 02:47:31 GMT  
		Size: 429.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:nd24.04-non-free` - unknown; unknown

```console
$ docker pull neurodebian@sha256:ce43e34e2c0b22bc1da46fbbc7b23c57365ac8a43d08921119f18920ba32c453
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.2 MB (2161426 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c743adb58dbd2aaadad3d58ada1021802dfdeb26c60d9738e61f0476daf37ecc`

```dockerfile
```

-	Layers:
	-	`sha256:3fc172f67d87930982eb0339a60fa468a62d322485499cbb87bdf7fa3340ddcf`  
		Last Modified: Wed, 16 Dec 2026 02:47:30 GMT  
		Size: 2.1 MB (2145124 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:01a111ba6aa4c3616454641a3ce2e27cf9900b1e63abc8f29315c69ae1de9e26`  
		Last Modified: Wed, 16 Dec 2026 02:47:30 GMT  
		Size: 16.3 KB (16302 bytes)  
		MIME: application/vnd.in-toto+json

## `neurodebian:nd26.04`

```console
$ docker pull neurodebian@sha256:5a08ca5e0a1a72fcc63e3bf866f88435be600f09f7265f3db0c38afdb4a5f1ef
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `neurodebian:nd26.04` - linux; amd64

```console
$ docker pull neurodebian@sha256:750da920ff4996ddd8523d99ad4f3ac70f5ea24e360ba0af4cadf58bb50a545d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **48.7 MB (48705555 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:72e0c60bdc8f3c8ac63f836f6fe0c21573c775b27bd12448db1dfe16ada9ddd5`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.8938.tar --tag 26.04
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.entrypoint --clear=config.cmd
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.cmd --config.cmd /bin/bash
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.labels --config.label org.opencontainers.image.version=26.04 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-11-23T15:48:40.751463+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=26.04 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-11-23T15:48:40.751463+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.control_data.8938.tar
# Tue, 22 Dec 2026 01:16:36 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 22 Dec 2026 01:16:37 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4E9A2E702A23C7C882574536439754ED1F42AA2C 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor 4E9A2E702A23C7C882574536439754ED1F42AA2C > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Tue, 22 Dec 2026 01:16:37 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian resolute main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel resolute main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Tue, 22 Dec 2026 01:16:41 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:07873f573b71b12308b6c7fe38318dd9970613a2c6bc77b3bfe5cb60a7bee04f`  
		Last Modified: Mon, 23 Nov 2026 20:05:54 GMT  
		Size: 42.2 MB (42167406 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:061e132f606220c8d42ae98242ab863bbc69f6f6c8c843fe203da74664d22264`  
		Last Modified: Mon, 23 Nov 2026 20:05:57 GMT  
		Size: 407.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:efa468cf895b8969444d0a0b7bc6189eaa78203e94d0b664594363b7149e0e05`  
		Last Modified: Tue, 22 Dec 2026 01:16:50 GMT  
		Size: 6.4 MB (6431370 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e6bd73c9db1f62e8a2170ae15fb5abddc596ab157b1fc00769eda3c33501b262`  
		Last Modified: Tue, 22 Dec 2026 01:16:50 GMT  
		Size: 2.6 KB (2638 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d28fd72b31745555a053ec4bd0004324be7f3f527d3f22b9c08b17a630c8f240`  
		Last Modified: Tue, 22 Dec 2026 01:16:50 GMT  
		Size: 273.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:59eb95b92c6c210dd2905766447e8e6def0747b721e67178de84f0192e1f3a52`  
		Last Modified: Tue, 22 Dec 2026 01:16:50 GMT  
		Size: 103.5 KB (103461 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:nd26.04` - unknown; unknown

```console
$ docker pull neurodebian@sha256:cd2502615a44629d1916f18be9939994c3c37b80b1308144ae8af9c21d480cbc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.2 MB (4162946 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:995c11e9459f3b7516e9a2e1d08acec13b9a7b5b8eefe002361983c55c57cf32`

```dockerfile
```

-	Layers:
	-	`sha256:4de919b6da9c146bb6544c0d7389abb83dbd0797b94c2e197f941668dfb76817`  
		Last Modified: Tue, 22 Dec 2026 01:16:50 GMT  
		Size: 4.1 MB (4148210 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:57e47c3b06b5488bfa7689fbd5df9fe64abc37218062cafd29950acd3e81827e`  
		Last Modified: Tue, 22 Dec 2026 01:16:50 GMT  
		Size: 14.7 KB (14736 bytes)  
		MIME: application/vnd.in-toto+json

### `neurodebian:nd26.04` - linux; arm64 variant v8

```console
$ docker pull neurodebian@sha256:a40052b9e4fca319c9ca661ea9d87ed7ecbc0422cd258f598810204d58a47290
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **47.5 MB (47533004 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:851a021ee9fc998dbba1e9e4529fd03aff166f194e9b63d0938c97d49b189f97`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Mon, 23 Nov 2026 15:53:17 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.9016.tar --tag 26.04
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.entrypoint --clear=config.cmd
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.cmd --config.cmd /bin/bash
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.labels --config.label org.opencontainers.image.version=26.04 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-11-23T15:53:18.425428+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=26.04 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-11-23T15:53:18.425428+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.control_data.9016.tar
# Tue, 22 Dec 2026 01:17:16 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 22 Dec 2026 01:17:17 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4E9A2E702A23C7C882574536439754ED1F42AA2C 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor 4E9A2E702A23C7C882574536439754ED1F42AA2C > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Tue, 22 Dec 2026 01:17:17 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian resolute main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel resolute main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Tue, 22 Dec 2026 01:17:22 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:d9711e48cf8a570448c902531a4a78152b15f65dbcdf76b79b0234c293a89628`  
		Last Modified: Mon, 23 Nov 2026 20:06:04 GMT  
		Size: 41.1 MB (41147176 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cb456b7bdd306013b3e86fd981a2e63258b4fb14dc9cd4f06ffb2a87b362c2dc`  
		Last Modified: Mon, 23 Nov 2026 20:06:06 GMT  
		Size: 388.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:090a96dc1cb587c543f2b779f8a76e731bf2e725d8ed43a27580118b64a197a7`  
		Last Modified: Tue, 22 Dec 2026 01:17:30 GMT  
		Size: 6.3 MB (6278221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1d8b464b43e45553ae79334876b0ad97383c96d807f5fbb7d0ff496d3f958080`  
		Last Modified: Tue, 22 Dec 2026 01:17:30 GMT  
		Size: 2.6 KB (2639 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:085aefb62a24b4f6f19df1237bf594b39adaa006932adef5bdd095ab09d01991`  
		Last Modified: Tue, 22 Dec 2026 01:17:30 GMT  
		Size: 276.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:84eb600ef302937bc6805a141af4234e9455fb4f136f49eca148bc46d7d4c1bb`  
		Last Modified: Tue, 22 Dec 2026 01:17:30 GMT  
		Size: 104.3 KB (104304 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:nd26.04` - unknown; unknown

```console
$ docker pull neurodebian@sha256:92206084e85195a03ca66ea255b47a6ab0871f3b034441752591683b7bf86422
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.2 MB (4163314 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:93aa369a3079f76fd64ea35eab5cb3792cf421bf824a56fa91d15a8edae3e09d`

```dockerfile
```

-	Layers:
	-	`sha256:3159abfec1280532931bfa25372ab5c512821cf4d7f9d26d0269b4754e9d4afb`  
		Last Modified: Tue, 22 Dec 2026 01:17:30 GMT  
		Size: 4.1 MB (4148453 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:eefd532384416d497963f81f4548fceaf361237c9139f3a6cb468b8cea2e6bc3`  
		Last Modified: Tue, 22 Dec 2026 01:17:30 GMT  
		Size: 14.9 KB (14861 bytes)  
		MIME: application/vnd.in-toto+json

## `neurodebian:nd26.04-non-free`

```console
$ docker pull neurodebian@sha256:99317a43a1e50f2b3ef99668e4433dded9d2a830bba577d579f14f5896c419c5
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `neurodebian:nd26.04-non-free` - linux; amd64

```console
$ docker pull neurodebian@sha256:dc69600456b0ee90a0f01c39cb8620dd7bf86c1c21d17d648f9b95ded4b744a6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **48.7 MB (48705963 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c463e6513005d748b4b072c4d36a47bde6e1c8cc47b98cfc57f3462dabfa2922`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.8938.tar --tag 26.04
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.entrypoint --clear=config.cmd
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.cmd --config.cmd /bin/bash
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.labels --config.label org.opencontainers.image.version=26.04 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-11-23T15:48:40.751463+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=26.04 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-11-23T15:48:40.751463+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.control_data.8938.tar
# Tue, 22 Dec 2026 01:16:37 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 22 Dec 2026 01:16:38 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4E9A2E702A23C7C882574536439754ED1F42AA2C 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor 4E9A2E702A23C7C882574536439754ED1F42AA2C > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Tue, 22 Dec 2026 01:16:38 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian resolute main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel resolute main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Tue, 22 Dec 2026 01:16:42 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 22 Dec 2026 01:16:42 GMT
RUN [ -e /etc/apt/sources.list.d/debian.sources ] && srcs=/etc/apt/sources.list.d/debian.sources || srcs=/etc/apt/sources.list; sed -i -e 's,main *$,main contrib non-free,g' /etc/apt/sources.list.d/neurodebian.sources.list; grep -q 'deb .* multiverse$' $srcs || sed -i -e 's,universe *$,universe multiverse,g' $srcs # buildkit
```

-	Layers:
	-	`sha256:07873f573b71b12308b6c7fe38318dd9970613a2c6bc77b3bfe5cb60a7bee04f`  
		Last Modified: Mon, 23 Nov 2026 20:05:54 GMT  
		Size: 42.2 MB (42167406 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:061e132f606220c8d42ae98242ab863bbc69f6f6c8c843fe203da74664d22264`  
		Last Modified: Mon, 23 Nov 2026 20:05:57 GMT  
		Size: 407.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f874fc8abffd85c26ef3674c652d086a3687039943839b0ff9026929c54f4286`  
		Last Modified: Tue, 22 Dec 2026 01:16:51 GMT  
		Size: 6.4 MB (6431370 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4e90f5adf0cd97172ec1720a676a1221a1a117646ba275e2a92078cd6eb74b10`  
		Last Modified: Tue, 22 Dec 2026 01:16:51 GMT  
		Size: 2.6 KB (2638 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f71a33e223be1bf4bf6f6fb621b1339832f09a63586df7322e4dfe632867ae6a`  
		Last Modified: Tue, 22 Dec 2026 01:16:51 GMT  
		Size: 274.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3041219d87b72d4d7654b73bdcf37eeb42e27a5023024b6fa2cee1d20c4e36f9`  
		Last Modified: Tue, 22 Dec 2026 01:16:51 GMT  
		Size: 103.4 KB (103438 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:47565ec9c11b5e2a0d914affd55c272564386030c1f15a48edb872ec9f0a4de7`  
		Last Modified: Tue, 22 Dec 2026 01:16:52 GMT  
		Size: 430.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:nd26.04-non-free` - unknown; unknown

```console
$ docker pull neurodebian@sha256:bb3df7541c8c2a3b4d02dafb6270b4cb4967cbb3a36b561c970eff6ddae75bfb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.2 MB (4165366 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ad1a20b076e761598992505702e7a1318caf37b2d443c41e5733675d2569674b`

```dockerfile
```

-	Layers:
	-	`sha256:98290b9fded1999f08a83baae24e5359c1d68dada119f695ff4d2f547d9b30cf`  
		Last Modified: Tue, 22 Dec 2026 01:16:51 GMT  
		Size: 4.1 MB (4148246 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3bdbcde90d1a0cd16d0e6e724c4d41ca513e55b3a6e85495a472a3287e30dfaf`  
		Last Modified: Tue, 22 Dec 2026 01:16:51 GMT  
		Size: 17.1 KB (17120 bytes)  
		MIME: application/vnd.in-toto+json

### `neurodebian:nd26.04-non-free` - linux; arm64 variant v8

```console
$ docker pull neurodebian@sha256:4222a9efff5163f97233888230bfc588873e96f0a56eb3a72d68a3ae863ebfe7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **47.5 MB (47533382 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:48b4ef0c1e5f2f51a5d3b8bfe7f28bfccc6313f0f34331b917b25ed1f24d60a5`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Mon, 23 Nov 2026 15:53:17 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.9016.tar --tag 26.04
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.entrypoint --clear=config.cmd
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.cmd --config.cmd /bin/bash
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.labels --config.label org.opencontainers.image.version=26.04 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-11-23T15:53:18.425428+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=26.04 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-11-23T15:53:18.425428+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.control_data.9016.tar
# Tue, 22 Dec 2026 01:17:16 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 22 Dec 2026 01:17:16 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4E9A2E702A23C7C882574536439754ED1F42AA2C 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor 4E9A2E702A23C7C882574536439754ED1F42AA2C > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Tue, 22 Dec 2026 01:17:16 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian resolute main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel resolute main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Tue, 22 Dec 2026 01:17:21 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 22 Dec 2026 01:17:21 GMT
RUN [ -e /etc/apt/sources.list.d/debian.sources ] && srcs=/etc/apt/sources.list.d/debian.sources || srcs=/etc/apt/sources.list; sed -i -e 's,main *$,main contrib non-free,g' /etc/apt/sources.list.d/neurodebian.sources.list; grep -q 'deb .* multiverse$' $srcs || sed -i -e 's,universe *$,universe multiverse,g' $srcs # buildkit
```

-	Layers:
	-	`sha256:d9711e48cf8a570448c902531a4a78152b15f65dbcdf76b79b0234c293a89628`  
		Last Modified: Mon, 23 Nov 2026 20:06:04 GMT  
		Size: 41.1 MB (41147176 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cb456b7bdd306013b3e86fd981a2e63258b4fb14dc9cd4f06ffb2a87b362c2dc`  
		Last Modified: Mon, 23 Nov 2026 20:06:06 GMT  
		Size: 388.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:385ddee47a3b0b58898510b0cbc34824e49734e7ee08a5daebbad1c84c2d745a`  
		Last Modified: Tue, 22 Dec 2026 01:17:30 GMT  
		Size: 6.3 MB (6278210 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1d8b464b43e45553ae79334876b0ad97383c96d807f5fbb7d0ff496d3f958080`  
		Last Modified: Tue, 22 Dec 2026 01:17:30 GMT  
		Size: 2.6 KB (2639 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:59a6d384492d49e8427ba12dfa14798f741ee380d94fb99da3eb61cb0faacc46`  
		Last Modified: Tue, 22 Dec 2026 01:17:30 GMT  
		Size: 275.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:731c469eb93104852bc3d4b2e5584c3c47e0f622594c1940e59eadaa51011d07`  
		Last Modified: Tue, 22 Dec 2026 01:17:30 GMT  
		Size: 104.3 KB (104264 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d0010964e6d147038fc60e7f7d1ef62e50b6ef4500d42d1574596a8df9e77a73`  
		Last Modified: Tue, 22 Dec 2026 01:17:31 GMT  
		Size: 430.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:nd26.04-non-free` - unknown; unknown

```console
$ docker pull neurodebian@sha256:5c85bb4e7aeb5c8431210efc3b82a1aa7207b439816396e3d9d1933dd0fa1794
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.2 MB (4165748 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7a757fedb69df20b30990f915ae3a5ec07161ea4630848fa97a4b609d5a531db`

```dockerfile
```

-	Layers:
	-	`sha256:ceca85bfc58c4ad4f3df0ca6b8115a17a092ee12349d1f165bbb79ab6c0e93d1`  
		Last Modified: Tue, 22 Dec 2026 01:17:30 GMT  
		Size: 4.1 MB (4148489 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:465a6c1649b5c34d0cd323dfa6ac2730fd1ccf623490d39812544f11936cbb78`  
		Last Modified: Tue, 22 Dec 2026 01:17:30 GMT  
		Size: 17.3 KB (17259 bytes)  
		MIME: application/vnd.in-toto+json

## `neurodebian:noble`

```console
$ docker pull neurodebian@sha256:86e546ef57513b232687ba7446f24f3bd8ce0b11fb3d296eef278547cf790b97
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `neurodebian:noble` - linux; amd64

```console
$ docker pull neurodebian@sha256:6c615e709ae3b1661e2879333b3ecae261ac034c5194eacf5de39bb0077e2c59
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **33.5 MB (33471783 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b80d5f38cb42612466e6111ab4c671d1a9e4cf19212cd5ebe1dfcf525e51f0a5`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:33 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:33 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:33 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:28:36 GMT
ADD file:386e8095830c34a79fdb0d6c794ef42edc41f22d265be423b66bf5f7812db703 in / 
# Mon, 14 Dec 2026 21:28:37 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:45:58 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:45:59 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4E9A2E702A23C7C882574536439754ED1F42AA2C 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor 4E9A2E702A23C7C882574536439754ED1F42AA2C > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Wed, 16 Dec 2026 02:45:59 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian noble main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel noble main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Wed, 16 Dec 2026 02:46:03 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9dcac1c7be8d90cb9d80032a1ef23f4fc6cdbbf8fa197c2eb315adc5d059bead`  
		Last Modified: Wed, 16 Dec 2026 02:46:09 GMT  
		Size: 3.6 MB (3568250 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1cc818093a6c129ab5de407bb6a90d1a6a4a17dc11510fc5876f6dd47741711f`  
		Last Modified: Wed, 16 Dec 2026 02:46:09 GMT  
		Size: 2.6 KB (2637 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:219758dfb6a15218761510b103245ed7dc72dc02e50108f53615006fbc5d14d6`  
		Last Modified: Wed, 16 Dec 2026 02:46:09 GMT  
		Size: 272.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:46a9685ad1ae889d1d1a8c2d251f6d0183c03989975cf19dd53ff2e2ed59f7ce`  
		Last Modified: Wed, 16 Dec 2026 02:46:09 GMT  
		Size: 104.8 KB (104799 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:noble` - unknown; unknown

```console
$ docker pull neurodebian@sha256:a0d386f062e8e75096a8ce9760a78e01f03bb2f744046270585206ef1a78121c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.2 MB (2157975 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d8216de0c99c3f63bb5377048988bb704e898b7f9e3941738440344d35ea0866`

```dockerfile
```

-	Layers:
	-	`sha256:f42924f149cda48bed272c4f8ce3b179513aeea59dff6e2149f2cfcded071d1f`  
		Last Modified: Wed, 16 Dec 2026 02:46:09 GMT  
		Size: 2.1 MB (2144043 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:703899dd8c0db478c3636cfcf16664820814474f30487eb8b97bd05cb5c08d37`  
		Last Modified: Wed, 16 Dec 2026 02:46:09 GMT  
		Size: 13.9 KB (13932 bytes)  
		MIME: application/vnd.in-toto+json

### `neurodebian:noble` - linux; arm64 variant v8

```console
$ docker pull neurodebian@sha256:29a2bb7533f6aa3ba72898c572f4c3121ad4f49ac31b9372e38dcaf7bfbbc0d9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **32.6 MB (32642964 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b40f85033f2e5ae5e62c5bf9cc8e36add67f6396cc5a6edb47600a60cf104870`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:59 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:59 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:29:02 GMT
ADD file:4083c8fc46a7ac99a1dbd21c49b0aac6cbb5f4b22a18d9ea2e5006913a76784d in / 
# Mon, 14 Dec 2026 21:29:02 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:47:17 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:47:18 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4E9A2E702A23C7C882574536439754ED1F42AA2C 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor 4E9A2E702A23C7C882574536439754ED1F42AA2C > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Wed, 16 Dec 2026 02:47:18 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian noble main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel noble main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Wed, 16 Dec 2026 02:47:23 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9868ecf4b941fbd29fad0a6ea079703201717f68a50cf07cf4c82dbddf16a322`  
		Last Modified: Wed, 16 Dec 2026 02:47:29 GMT  
		Size: 3.6 MB (3566496 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ca3f3acaa1206ce616def9924cc1c62e054faf150ff7a2be945d99b2292aad5c`  
		Last Modified: Wed, 16 Dec 2026 02:47:29 GMT  
		Size: 2.6 KB (2636 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aa6c4dc1002d2426e46b2a8487bb7d218086510824f9d75cce0d382dc49b3abe`  
		Last Modified: Wed, 16 Dec 2026 02:47:29 GMT  
		Size: 274.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b7a3723f43dafa89b2da68e64d51f843d4c73d68ecaa39faf63a39166ccac4f2`  
		Last Modified: Wed, 16 Dec 2026 02:47:29 GMT  
		Size: 105.8 KB (105842 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:noble` - unknown; unknown

```console
$ docker pull neurodebian@sha256:0e57611d0b464392e4a22c7e5c856a030eafa3660172c1f441da728d375c2f18
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.2 MB (2159146 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:229d31108ee187a83fb91e63a020cac694f77f04560ea1bc3c9fb9c4d3f08da9`

```dockerfile
```

-	Layers:
	-	`sha256:af5370c10341f305c479642a93dc1e4fbe2e2d296a2b6041fd727ac19c36d3ac`  
		Last Modified: Wed, 16 Dec 2026 02:47:29 GMT  
		Size: 2.1 MB (2145088 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9cd300edd7039169226b9a7e2b47c94fbfb9dc0d4f02fe4746de79beb5995612`  
		Last Modified: Wed, 16 Dec 2026 02:47:29 GMT  
		Size: 14.1 KB (14058 bytes)  
		MIME: application/vnd.in-toto+json

## `neurodebian:noble-non-free`

```console
$ docker pull neurodebian@sha256:633cbfda366839fea261fcaa7d3a42288da7b69650e9aa48d02c741265bacced
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `neurodebian:noble-non-free` - linux; amd64

```console
$ docker pull neurodebian@sha256:4c4ea98e9fe9dffca23b87509e7fedc93969d4558d878e6b3e3ab9870f340daf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **33.5 MB (33472269 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7b93639963cf81510fe8f4e134c0f2eb6dd6f785ebe2e02056cf58eb7c68a435`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:33 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:33 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:33 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:28:36 GMT
ADD file:386e8095830c34a79fdb0d6c794ef42edc41f22d265be423b66bf5f7812db703 in / 
# Mon, 14 Dec 2026 21:28:37 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:45:59 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:45:59 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4E9A2E702A23C7C882574536439754ED1F42AA2C 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor 4E9A2E702A23C7C882574536439754ED1F42AA2C > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Wed, 16 Dec 2026 02:46:00 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian noble main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel noble main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Wed, 16 Dec 2026 02:46:03 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:46:04 GMT
RUN [ -e /etc/apt/sources.list.d/debian.sources ] && srcs=/etc/apt/sources.list.d/debian.sources || srcs=/etc/apt/sources.list; sed -i -e 's,main *$,main contrib non-free,g' /etc/apt/sources.list.d/neurodebian.sources.list; grep -q 'deb .* multiverse$' $srcs || sed -i -e 's,universe *$,universe multiverse,g' $srcs # buildkit
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:45f725dc282bd765fa6604575fb500537e5002a7c02ea8b21af914c8b5c6be0b`  
		Last Modified: Wed, 16 Dec 2026 02:46:10 GMT  
		Size: 3.6 MB (3568305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8b7c244c707843b4a245c01dd0aabaab3ce541ac32bbac7a85cdb30f430d9bac`  
		Last Modified: Wed, 16 Dec 2026 02:46:09 GMT  
		Size: 2.6 KB (2637 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f034c9ef88c9e0ff64d6ba81655344e7053a2c1aabf42ca454fb9fdd0ec1e80f`  
		Last Modified: Wed, 16 Dec 2026 02:46:09 GMT  
		Size: 272.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:93a8c13cd5b30d91821b064f0a40a3144c55fabff501fed4e764e3ecc30af172`  
		Last Modified: Wed, 16 Dec 2026 02:46:10 GMT  
		Size: 104.8 KB (104798 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:25641e64868f602864dc83791a0900f1d0665702bec7a5bd3b6e8c36618c6037`  
		Last Modified: Wed, 16 Dec 2026 02:46:10 GMT  
		Size: 432.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:noble-non-free` - unknown; unknown

```console
$ docker pull neurodebian@sha256:d785b3908f57e26f4c3c5a0e7695174f1fd3daf0c1beb6439e383ee0471118d4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.2 MB (2160240 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a0bd6eec8895d0bd5ba49676d23efa8bccdb6a19eafb5f6d241ad99ba78928a3`

```dockerfile
```

-	Layers:
	-	`sha256:9e118870f6b3e2c5c1d914f0626d389855a7e6f591c067c23a2a3bdb63fd7f63`  
		Last Modified: Wed, 16 Dec 2026 02:46:10 GMT  
		Size: 2.1 MB (2144079 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:757573f87a2ff7b8ca6b66136f61e6a33cc7a6de7e6ba212cfbce9509432e9a7`  
		Last Modified: Wed, 16 Dec 2026 02:46:09 GMT  
		Size: 16.2 KB (16161 bytes)  
		MIME: application/vnd.in-toto+json

### `neurodebian:noble-non-free` - linux; arm64 variant v8

```console
$ docker pull neurodebian@sha256:dec66a9a4043cd9191f9a1121dcb7c57bffb2a27c3cdb8fb98a22748f6c16c24
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **32.6 MB (32643234 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:44500a5c8e1b3c19c8d3a423c7b80064565fe706ae5f4710f4a6220d682a54bf`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:59 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:59 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:29:02 GMT
ADD file:4083c8fc46a7ac99a1dbd21c49b0aac6cbb5f4b22a18d9ea2e5006913a76784d in / 
# Mon, 14 Dec 2026 21:29:02 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:47:19 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:47:20 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4E9A2E702A23C7C882574536439754ED1F42AA2C 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor 4E9A2E702A23C7C882574536439754ED1F42AA2C > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Wed, 16 Dec 2026 02:47:20 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian noble main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel noble main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Wed, 16 Dec 2026 02:47:24 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:47:24 GMT
RUN [ -e /etc/apt/sources.list.d/debian.sources ] && srcs=/etc/apt/sources.list.d/debian.sources || srcs=/etc/apt/sources.list; sed -i -e 's,main *$,main contrib non-free,g' /etc/apt/sources.list.d/neurodebian.sources.list; grep -q 'deb .* multiverse$' $srcs || sed -i -e 's,universe *$,universe multiverse,g' $srcs # buildkit
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ef2d11275b25b713a44257aaaed42b0ae469c8b1202e5f7c80575b35c5cc4679`  
		Last Modified: Wed, 16 Dec 2026 02:47:30 GMT  
		Size: 3.6 MB (3566412 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a7c849f01f6f857dbf379a471ddcbf55444b382a28cfe274723b768581589d56`  
		Last Modified: Wed, 16 Dec 2026 02:47:30 GMT  
		Size: 2.6 KB (2638 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eb898ac954e84bb532aaf2ca454179941b0ec716303ba91143ac02cd3fbe55a0`  
		Last Modified: Wed, 16 Dec 2026 02:47:30 GMT  
		Size: 274.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:23e4efb4aab7ae6dadeca960fe6417bc2faa6323470a61311bc5aaf89c160ad8`  
		Last Modified: Wed, 16 Dec 2026 02:47:30 GMT  
		Size: 105.8 KB (105765 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bf39a4e89728f9c97602b56671bd29a004842223a616010f4f5ccabfbb54fe17`  
		Last Modified: Wed, 16 Dec 2026 02:47:31 GMT  
		Size: 429.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:noble-non-free` - unknown; unknown

```console
$ docker pull neurodebian@sha256:ce43e34e2c0b22bc1da46fbbc7b23c57365ac8a43d08921119f18920ba32c453
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.2 MB (2161426 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c743adb58dbd2aaadad3d58ada1021802dfdeb26c60d9738e61f0476daf37ecc`

```dockerfile
```

-	Layers:
	-	`sha256:3fc172f67d87930982eb0339a60fa468a62d322485499cbb87bdf7fa3340ddcf`  
		Last Modified: Wed, 16 Dec 2026 02:47:30 GMT  
		Size: 2.1 MB (2145124 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:01a111ba6aa4c3616454641a3ce2e27cf9900b1e63abc8f29315c69ae1de9e26`  
		Last Modified: Wed, 16 Dec 2026 02:47:30 GMT  
		Size: 16.3 KB (16302 bytes)  
		MIME: application/vnd.in-toto+json

## `neurodebian:non-free`

```console
$ docker pull neurodebian@sha256:17a1678e42ddc404766652245b91f496b84325e8c2678463e45a6482421a19be
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown

### `neurodebian:non-free` - linux; amd64

```console
$ docker pull neurodebian@sha256:a842652760c5e4b50d88d7afc88835991a1cd2ce589256b19603713a508201a8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **59.9 MB (59891882 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:32850832704809a2e663db1af75dea16d1c767caac485bdb7cbcd3a9f34ed4e1`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:44:03 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:44:04 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4E9A2E702A23C7C882574536439754ED1F42AA2C 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor 4E9A2E702A23C7C882574536439754ED1F42AA2C > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Sat, 19 Dec 2026 02:44:04 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian trixie main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel trixie main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Sat, 19 Dec 2026 02:44:06 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:44:07 GMT
RUN [ -e /etc/apt/sources.list.d/debian.sources ] && srcs=/etc/apt/sources.list.d/debian.sources || srcs=/etc/apt/sources.list; sed -i -e 's,main *$,main contrib non-free,g' /etc/apt/sources.list.d/neurodebian.sources.list $srcs # buildkit
```

-	Layers:
	-	`sha256:b0a8c25fcc4a1bd6fb20746ceefa341604da76e8a8044eb166aa1ed4933a72c4`  
		Last Modified: Sat, 19 Dec 2026 01:17:06 GMT  
		Size: 49.5 MB (49503992 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ef68b504e2cad05dcf8e1212ba856cb47fbe79243189e1ac257c9e3a64564d8e`  
		Last Modified: Sat, 19 Dec 2026 02:44:14 GMT  
		Size: 10.3 MB (10294168 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cee133e427ee5201f155ff15a9d3e80195ed07f8545729a2b65b64e51d3030d2`  
		Last Modified: Sat, 19 Dec 2026 02:44:14 GMT  
		Size: 2.6 KB (2636 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7125053d5bc8315913ac467afbf49d201c1288796d6558dd134249765033819c`  
		Last Modified: Sat, 19 Dec 2026 02:44:13 GMT  
		Size: 270.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:858920d8fcf51bca5577a96722df83ef1c941b1a9790bac0b6118d685c8c3917`  
		Last Modified: Sat, 19 Dec 2026 02:44:14 GMT  
		Size: 90.4 KB (90370 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:66f221a8f7205cbb7b5666e2f358fb6f767c5224cca85a88757f073225b8d79c`  
		Last Modified: Sat, 19 Dec 2026 02:44:15 GMT  
		Size: 446.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:non-free` - unknown; unknown

```console
$ docker pull neurodebian@sha256:db01c3ea63ab41eba8f4f6c1abdcdef2f2bd423bc57a9c52d12385166441d1a3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3659923 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:99326dc175fc9d53b8b63332a1d8418d7f6629e8e299eccac51f5bed881e5d6d`

```dockerfile
```

-	Layers:
	-	`sha256:00ac51ace6b25f7a664c6f42a947f670fcc18a2645461cc7626961e301579015`  
		Last Modified: Sat, 19 Dec 2026 02:44:14 GMT  
		Size: 3.6 MB (3643641 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:178f03094df764597d3e8e49d86eea00c93525f30dfd2bae771314a04058224f`  
		Last Modified: Sat, 19 Dec 2026 02:44:13 GMT  
		Size: 16.3 KB (16282 bytes)  
		MIME: application/vnd.in-toto+json

### `neurodebian:non-free` - linux; arm64 variant v8

```console
$ docker pull neurodebian@sha256:cd041e2387f8a482a6dc45cd6185512f4ed8fb4efb82cbcbf72a5b8caea40ad8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **60.0 MB (60041407 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:07344cd9d5c77cc27027de993601374414979725af461f70aa8d212ee4fcc88c`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:48:19 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:48:20 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4E9A2E702A23C7C882574536439754ED1F42AA2C 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor 4E9A2E702A23C7C882574536439754ED1F42AA2C > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Sat, 19 Dec 2026 02:48:20 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian trixie main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel trixie main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Sat, 19 Dec 2026 02:48:24 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:48:24 GMT
RUN [ -e /etc/apt/sources.list.d/debian.sources ] && srcs=/etc/apt/sources.list.d/debian.sources || srcs=/etc/apt/sources.list; sed -i -e 's,main *$,main contrib non-free,g' /etc/apt/sources.list.d/neurodebian.sources.list $srcs # buildkit
```

-	Layers:
	-	`sha256:9eeb2fc611872e0b9548f57d45db97ff33c103cc7aa489d2a5e9ff497a7a23c0`  
		Last Modified: Sat, 19 Dec 2026 01:16:25 GMT  
		Size: 49.9 MB (49868065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6daa2f0af5d9f6315ab9210bc49670feef5d054cf37d58fad6c57e4def7c6500`  
		Last Modified: Sat, 19 Dec 2026 02:48:31 GMT  
		Size: 10.1 MB (10078943 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2749c7687374302afb1af77138fd2f5311226a7d9e940923b8326c6a60483dc1`  
		Last Modified: Sat, 19 Dec 2026 02:48:30 GMT  
		Size: 2.6 KB (2635 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9e5ce9420457b783ba4e863fc3bbff0582f5353b0863a6543c11e766c2349c83`  
		Last Modified: Sat, 19 Dec 2026 02:48:31 GMT  
		Size: 270.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0ef1245f6d89f974cd74eaa76aba412d2e3bb2a4d54319e3502685019e34d352`  
		Last Modified: Sat, 19 Dec 2026 02:48:31 GMT  
		Size: 91.0 KB (91048 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:25ed03d95b5321299b5ae6a152b90869c09c47cfe8537847e9cc5241eac17d23`  
		Last Modified: Sat, 19 Dec 2026 02:48:32 GMT  
		Size: 446.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:non-free` - unknown; unknown

```console
$ docker pull neurodebian@sha256:1cd93d6bd5dae1818e11ecc682d806aa3e1b735a73b3a4ac53af8e413f559257
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3660993 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:37d19161b02c4a53314622d4478575c26c777e743c9ada4f3f85a806c610750d`

```dockerfile
```

-	Layers:
	-	`sha256:a91a044a3ef43b885ce97b1593c16b51e2e2ff2e28888a17fccda275c7b18963`  
		Last Modified: Sat, 19 Dec 2026 02:48:31 GMT  
		Size: 3.6 MB (3644559 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5151f5eff86daa672d68c205cf8b7206b001ab92fe6165d3ed0bb4bb528767e7`  
		Last Modified: Sat, 19 Dec 2026 02:48:31 GMT  
		Size: 16.4 KB (16434 bytes)  
		MIME: application/vnd.in-toto+json

### `neurodebian:non-free` - linux; 386

```console
$ docker pull neurodebian@sha256:fedaec4d816b697862206b20fb5dc0dc26fa20d1c418daf7536c57548882648e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **61.6 MB (61583794 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:56d47fbec0a32691cc682f39d760bc70adef04bbc73cde38a75e1a688de256b8`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:44:03 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:44:04 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4E9A2E702A23C7C882574536439754ED1F42AA2C 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor 4E9A2E702A23C7C882574536439754ED1F42AA2C > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Sat, 19 Dec 2026 02:44:04 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian trixie main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel trixie main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Sat, 19 Dec 2026 02:44:08 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:44:08 GMT
RUN [ -e /etc/apt/sources.list.d/debian.sources ] && srcs=/etc/apt/sources.list.d/debian.sources || srcs=/etc/apt/sources.list; sed -i -e 's,main *$,main contrib non-free,g' /etc/apt/sources.list.d/neurodebian.sources.list $srcs # buildkit
```

-	Layers:
	-	`sha256:b5d6bc4dd9660d84d41aa36abe69b542ce5a395d0186425129a5b428b0c744f1`  
		Last Modified: Sat, 19 Dec 2026 01:16:38 GMT  
		Size: 51.0 MB (51021430 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6bb7b1a9b6f0e894b670091fa4d3fbed6efd85dfb8e3a17a3178f5726fed5854`  
		Last Modified: Sat, 19 Dec 2026 02:44:16 GMT  
		Size: 10.5 MB (10468265 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cee133e427ee5201f155ff15a9d3e80195ed07f8545729a2b65b64e51d3030d2`  
		Last Modified: Sat, 19 Dec 2026 02:44:14 GMT  
		Size: 2.6 KB (2636 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7125053d5bc8315913ac467afbf49d201c1288796d6558dd134249765033819c`  
		Last Modified: Sat, 19 Dec 2026 02:44:13 GMT  
		Size: 270.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1c24488cb67975390ccba693d799f676a0f5f793a559e3cf9dff60630019ac9a`  
		Last Modified: Sat, 19 Dec 2026 02:44:16 GMT  
		Size: 90.7 KB (90748 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:23c7cd018b1dbdcb8f9d1266dada53bb9b16d4a67c8ca78598e2b3bdfab87092`  
		Last Modified: Sat, 19 Dec 2026 02:44:17 GMT  
		Size: 445.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:non-free` - unknown; unknown

```console
$ docker pull neurodebian@sha256:01d430dedcfc76197f1020e2c4f8e961fee90b78a7bebab2afa2f05732d63bc8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3657737 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f520e974c67e8048ff26342332d6d61a2a1aa404eba9a94f519f75da635ad6f2`

```dockerfile
```

-	Layers:
	-	`sha256:5877a9fbf334f36799b9d25a011918cfabac91b2565e4e78c4fecbb81efb01e7`  
		Last Modified: Sat, 19 Dec 2026 02:44:16 GMT  
		Size: 3.6 MB (3641490 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5eae976123ba92a3343b8639f323275693a8b176950050cebf5668ca0a17e78f`  
		Last Modified: Sat, 19 Dec 2026 02:44:16 GMT  
		Size: 16.2 KB (16247 bytes)  
		MIME: application/vnd.in-toto+json

## `neurodebian:resolute`

```console
$ docker pull neurodebian@sha256:5a08ca5e0a1a72fcc63e3bf866f88435be600f09f7265f3db0c38afdb4a5f1ef
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `neurodebian:resolute` - linux; amd64

```console
$ docker pull neurodebian@sha256:750da920ff4996ddd8523d99ad4f3ac70f5ea24e360ba0af4cadf58bb50a545d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **48.7 MB (48705555 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:72e0c60bdc8f3c8ac63f836f6fe0c21573c775b27bd12448db1dfe16ada9ddd5`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.8938.tar --tag 26.04
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.entrypoint --clear=config.cmd
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.cmd --config.cmd /bin/bash
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.labels --config.label org.opencontainers.image.version=26.04 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-11-23T15:48:40.751463+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=26.04 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-11-23T15:48:40.751463+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.control_data.8938.tar
# Tue, 22 Dec 2026 01:16:36 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 22 Dec 2026 01:16:37 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4E9A2E702A23C7C882574536439754ED1F42AA2C 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor 4E9A2E702A23C7C882574536439754ED1F42AA2C > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Tue, 22 Dec 2026 01:16:37 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian resolute main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel resolute main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Tue, 22 Dec 2026 01:16:41 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:07873f573b71b12308b6c7fe38318dd9970613a2c6bc77b3bfe5cb60a7bee04f`  
		Last Modified: Mon, 23 Nov 2026 20:05:54 GMT  
		Size: 42.2 MB (42167406 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:061e132f606220c8d42ae98242ab863bbc69f6f6c8c843fe203da74664d22264`  
		Last Modified: Mon, 23 Nov 2026 20:05:57 GMT  
		Size: 407.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:efa468cf895b8969444d0a0b7bc6189eaa78203e94d0b664594363b7149e0e05`  
		Last Modified: Tue, 22 Dec 2026 01:16:50 GMT  
		Size: 6.4 MB (6431370 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e6bd73c9db1f62e8a2170ae15fb5abddc596ab157b1fc00769eda3c33501b262`  
		Last Modified: Tue, 22 Dec 2026 01:16:50 GMT  
		Size: 2.6 KB (2638 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d28fd72b31745555a053ec4bd0004324be7f3f527d3f22b9c08b17a630c8f240`  
		Last Modified: Tue, 22 Dec 2026 01:16:50 GMT  
		Size: 273.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:59eb95b92c6c210dd2905766447e8e6def0747b721e67178de84f0192e1f3a52`  
		Last Modified: Tue, 22 Dec 2026 01:16:50 GMT  
		Size: 103.5 KB (103461 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:resolute` - unknown; unknown

```console
$ docker pull neurodebian@sha256:cd2502615a44629d1916f18be9939994c3c37b80b1308144ae8af9c21d480cbc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.2 MB (4162946 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:995c11e9459f3b7516e9a2e1d08acec13b9a7b5b8eefe002361983c55c57cf32`

```dockerfile
```

-	Layers:
	-	`sha256:4de919b6da9c146bb6544c0d7389abb83dbd0797b94c2e197f941668dfb76817`  
		Last Modified: Tue, 22 Dec 2026 01:16:50 GMT  
		Size: 4.1 MB (4148210 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:57e47c3b06b5488bfa7689fbd5df9fe64abc37218062cafd29950acd3e81827e`  
		Last Modified: Tue, 22 Dec 2026 01:16:50 GMT  
		Size: 14.7 KB (14736 bytes)  
		MIME: application/vnd.in-toto+json

### `neurodebian:resolute` - linux; arm64 variant v8

```console
$ docker pull neurodebian@sha256:a40052b9e4fca319c9ca661ea9d87ed7ecbc0422cd258f598810204d58a47290
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **47.5 MB (47533004 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:851a021ee9fc998dbba1e9e4529fd03aff166f194e9b63d0938c97d49b189f97`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Mon, 23 Nov 2026 15:53:17 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.9016.tar --tag 26.04
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.entrypoint --clear=config.cmd
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.cmd --config.cmd /bin/bash
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.labels --config.label org.opencontainers.image.version=26.04 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-11-23T15:53:18.425428+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=26.04 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-11-23T15:53:18.425428+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.control_data.9016.tar
# Tue, 22 Dec 2026 01:17:16 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 22 Dec 2026 01:17:17 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4E9A2E702A23C7C882574536439754ED1F42AA2C 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor 4E9A2E702A23C7C882574536439754ED1F42AA2C > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Tue, 22 Dec 2026 01:17:17 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian resolute main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel resolute main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Tue, 22 Dec 2026 01:17:22 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:d9711e48cf8a570448c902531a4a78152b15f65dbcdf76b79b0234c293a89628`  
		Last Modified: Mon, 23 Nov 2026 20:06:04 GMT  
		Size: 41.1 MB (41147176 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cb456b7bdd306013b3e86fd981a2e63258b4fb14dc9cd4f06ffb2a87b362c2dc`  
		Last Modified: Mon, 23 Nov 2026 20:06:06 GMT  
		Size: 388.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:090a96dc1cb587c543f2b779f8a76e731bf2e725d8ed43a27580118b64a197a7`  
		Last Modified: Tue, 22 Dec 2026 01:17:30 GMT  
		Size: 6.3 MB (6278221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1d8b464b43e45553ae79334876b0ad97383c96d807f5fbb7d0ff496d3f958080`  
		Last Modified: Tue, 22 Dec 2026 01:17:30 GMT  
		Size: 2.6 KB (2639 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:085aefb62a24b4f6f19df1237bf594b39adaa006932adef5bdd095ab09d01991`  
		Last Modified: Tue, 22 Dec 2026 01:17:30 GMT  
		Size: 276.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:84eb600ef302937bc6805a141af4234e9455fb4f136f49eca148bc46d7d4c1bb`  
		Last Modified: Tue, 22 Dec 2026 01:17:30 GMT  
		Size: 104.3 KB (104304 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:resolute` - unknown; unknown

```console
$ docker pull neurodebian@sha256:92206084e85195a03ca66ea255b47a6ab0871f3b034441752591683b7bf86422
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.2 MB (4163314 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:93aa369a3079f76fd64ea35eab5cb3792cf421bf824a56fa91d15a8edae3e09d`

```dockerfile
```

-	Layers:
	-	`sha256:3159abfec1280532931bfa25372ab5c512821cf4d7f9d26d0269b4754e9d4afb`  
		Last Modified: Tue, 22 Dec 2026 01:17:30 GMT  
		Size: 4.1 MB (4148453 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:eefd532384416d497963f81f4548fceaf361237c9139f3a6cb468b8cea2e6bc3`  
		Last Modified: Tue, 22 Dec 2026 01:17:30 GMT  
		Size: 14.9 KB (14861 bytes)  
		MIME: application/vnd.in-toto+json

## `neurodebian:resolute-non-free`

```console
$ docker pull neurodebian@sha256:99317a43a1e50f2b3ef99668e4433dded9d2a830bba577d579f14f5896c419c5
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `neurodebian:resolute-non-free` - linux; amd64

```console
$ docker pull neurodebian@sha256:dc69600456b0ee90a0f01c39cb8620dd7bf86c1c21d17d648f9b95ded4b744a6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **48.7 MB (48705963 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c463e6513005d748b4b072c4d36a47bde6e1c8cc47b98cfc57f3462dabfa2922`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.8938.tar --tag 26.04
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.entrypoint --clear=config.cmd
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.cmd --config.cmd /bin/bash
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.labels --config.label org.opencontainers.image.version=26.04 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-11-23T15:48:40.751463+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=26.04 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-11-23T15:48:40.751463+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:48:40 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.control_data.8938.tar
# Tue, 22 Dec 2026 01:16:37 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 22 Dec 2026 01:16:38 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4E9A2E702A23C7C882574536439754ED1F42AA2C 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor 4E9A2E702A23C7C882574536439754ED1F42AA2C > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Tue, 22 Dec 2026 01:16:38 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian resolute main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel resolute main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Tue, 22 Dec 2026 01:16:42 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 22 Dec 2026 01:16:42 GMT
RUN [ -e /etc/apt/sources.list.d/debian.sources ] && srcs=/etc/apt/sources.list.d/debian.sources || srcs=/etc/apt/sources.list; sed -i -e 's,main *$,main contrib non-free,g' /etc/apt/sources.list.d/neurodebian.sources.list; grep -q 'deb .* multiverse$' $srcs || sed -i -e 's,universe *$,universe multiverse,g' $srcs # buildkit
```

-	Layers:
	-	`sha256:07873f573b71b12308b6c7fe38318dd9970613a2c6bc77b3bfe5cb60a7bee04f`  
		Last Modified: Mon, 23 Nov 2026 20:05:54 GMT  
		Size: 42.2 MB (42167406 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:061e132f606220c8d42ae98242ab863bbc69f6f6c8c843fe203da74664d22264`  
		Last Modified: Mon, 23 Nov 2026 20:05:57 GMT  
		Size: 407.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f874fc8abffd85c26ef3674c652d086a3687039943839b0ff9026929c54f4286`  
		Last Modified: Tue, 22 Dec 2026 01:16:51 GMT  
		Size: 6.4 MB (6431370 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4e90f5adf0cd97172ec1720a676a1221a1a117646ba275e2a92078cd6eb74b10`  
		Last Modified: Tue, 22 Dec 2026 01:16:51 GMT  
		Size: 2.6 KB (2638 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f71a33e223be1bf4bf6f6fb621b1339832f09a63586df7322e4dfe632867ae6a`  
		Last Modified: Tue, 22 Dec 2026 01:16:51 GMT  
		Size: 274.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3041219d87b72d4d7654b73bdcf37eeb42e27a5023024b6fa2cee1d20c4e36f9`  
		Last Modified: Tue, 22 Dec 2026 01:16:51 GMT  
		Size: 103.4 KB (103438 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:47565ec9c11b5e2a0d914affd55c272564386030c1f15a48edb872ec9f0a4de7`  
		Last Modified: Tue, 22 Dec 2026 01:16:52 GMT  
		Size: 430.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:resolute-non-free` - unknown; unknown

```console
$ docker pull neurodebian@sha256:bb3df7541c8c2a3b4d02dafb6270b4cb4967cbb3a36b561c970eff6ddae75bfb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.2 MB (4165366 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ad1a20b076e761598992505702e7a1318caf37b2d443c41e5733675d2569674b`

```dockerfile
```

-	Layers:
	-	`sha256:98290b9fded1999f08a83baae24e5359c1d68dada119f695ff4d2f547d9b30cf`  
		Last Modified: Tue, 22 Dec 2026 01:16:51 GMT  
		Size: 4.1 MB (4148246 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3bdbcde90d1a0cd16d0e6e724c4d41ca513e55b3a6e85495a472a3287e30dfaf`  
		Last Modified: Tue, 22 Dec 2026 01:16:51 GMT  
		Size: 17.1 KB (17120 bytes)  
		MIME: application/vnd.in-toto+json

### `neurodebian:resolute-non-free` - linux; arm64 variant v8

```console
$ docker pull neurodebian@sha256:4222a9efff5163f97233888230bfc588873e96f0a56eb3a72d68a3ae863ebfe7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **47.5 MB (47533382 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:48b4ef0c1e5f2f51a5d3b8bfe7f28bfccc6313f0f34331b917b25ed1f24d60a5`
-	Default Command: `["\/bin\/bash"]`

```dockerfile
# Mon, 23 Nov 2026 15:53:17 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.9016.tar --tag 26.04
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.entrypoint --clear=config.cmd
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.cmd --config.cmd /bin/bash
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=config.labels --config.label org.opencontainers.image.version=26.04 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-11-23T15:53:18.425428+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=26.04 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-11-23T15:53:18.425428+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Mon, 23 Nov 2026 15:53:18 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/ubuntu:26.04 /home/buildd/rockcraft-ubuntu-49a17f033f402ec29c094cfd7caf5354/images/.temp_layer.control_data.9016.tar
# Tue, 22 Dec 2026 01:17:16 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 22 Dec 2026 01:17:16 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4E9A2E702A23C7C882574536439754ED1F42AA2C 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor 4E9A2E702A23C7C882574536439754ED1F42AA2C > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Tue, 22 Dec 2026 01:17:16 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian resolute main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel resolute main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Tue, 22 Dec 2026 01:17:21 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 22 Dec 2026 01:17:21 GMT
RUN [ -e /etc/apt/sources.list.d/debian.sources ] && srcs=/etc/apt/sources.list.d/debian.sources || srcs=/etc/apt/sources.list; sed -i -e 's,main *$,main contrib non-free,g' /etc/apt/sources.list.d/neurodebian.sources.list; grep -q 'deb .* multiverse$' $srcs || sed -i -e 's,universe *$,universe multiverse,g' $srcs # buildkit
```

-	Layers:
	-	`sha256:d9711e48cf8a570448c902531a4a78152b15f65dbcdf76b79b0234c293a89628`  
		Last Modified: Mon, 23 Nov 2026 20:06:04 GMT  
		Size: 41.1 MB (41147176 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cb456b7bdd306013b3e86fd981a2e63258b4fb14dc9cd4f06ffb2a87b362c2dc`  
		Last Modified: Mon, 23 Nov 2026 20:06:06 GMT  
		Size: 388.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:385ddee47a3b0b58898510b0cbc34824e49734e7ee08a5daebbad1c84c2d745a`  
		Last Modified: Tue, 22 Dec 2026 01:17:30 GMT  
		Size: 6.3 MB (6278210 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1d8b464b43e45553ae79334876b0ad97383c96d807f5fbb7d0ff496d3f958080`  
		Last Modified: Tue, 22 Dec 2026 01:17:30 GMT  
		Size: 2.6 KB (2639 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:59a6d384492d49e8427ba12dfa14798f741ee380d94fb99da3eb61cb0faacc46`  
		Last Modified: Tue, 22 Dec 2026 01:17:30 GMT  
		Size: 275.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:731c469eb93104852bc3d4b2e5584c3c47e0f622594c1940e59eadaa51011d07`  
		Last Modified: Tue, 22 Dec 2026 01:17:30 GMT  
		Size: 104.3 KB (104264 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d0010964e6d147038fc60e7f7d1ef62e50b6ef4500d42d1574596a8df9e77a73`  
		Last Modified: Tue, 22 Dec 2026 01:17:31 GMT  
		Size: 430.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:resolute-non-free` - unknown; unknown

```console
$ docker pull neurodebian@sha256:5c85bb4e7aeb5c8431210efc3b82a1aa7207b439816396e3d9d1933dd0fa1794
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.2 MB (4165748 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7a757fedb69df20b30990f915ae3a5ec07161ea4630848fa97a4b609d5a531db`

```dockerfile
```

-	Layers:
	-	`sha256:ceca85bfc58c4ad4f3df0ca6b8115a17a092ee12349d1f165bbb79ab6c0e93d1`  
		Last Modified: Tue, 22 Dec 2026 01:17:30 GMT  
		Size: 4.1 MB (4148489 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:465a6c1649b5c34d0cd323dfa6ac2730fd1ccf623490d39812544f11936cbb78`  
		Last Modified: Tue, 22 Dec 2026 01:17:30 GMT  
		Size: 17.3 KB (17259 bytes)  
		MIME: application/vnd.in-toto+json

## `neurodebian:sid`

```console
$ docker pull neurodebian@sha256:52e20e63e16e0e86bd6a70cc241f4f264725039613056f53fa8b467da38bb2e2
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown

### `neurodebian:sid` - linux; amd64

```console
$ docker pull neurodebian@sha256:ee03b62b57f105af52397073aae1406e7bcf325b2628458a9de8d57944c36999
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **65.0 MB (64970705 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8e16c2af80de76bb10af7324d25b64317feaf54a97dcf70bf10564fc5764f22d`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'sid' '@1797552000'
# Sat, 19 Dec 2026 02:44:26 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:44:27 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4E9A2E702A23C7C882574536439754ED1F42AA2C 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor 4E9A2E702A23C7C882574536439754ED1F42AA2C > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Sat, 19 Dec 2026 02:44:27 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian sid main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel sid main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Sat, 19 Dec 2026 02:44:29 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:f92402774096c516e6291befa71cb5744b7e17fa197a6d4b38553ed2cef8a8ce`  
		Last Modified: Sat, 19 Dec 2026 01:16:47 GMT  
		Size: 53.0 MB (53040212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:346457a389ddd5860faa783e2571b12785e74f731fa8f3cf8e78452080dd7052`  
		Last Modified: Sat, 19 Dec 2026 02:44:37 GMT  
		Size: 11.8 MB (11835347 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4a7391a9b8a7809fdedee929fef3d423e4352511a9136e8ac5aab02f0d78cccf`  
		Last Modified: Sat, 19 Dec 2026 02:44:37 GMT  
		Size: 2.6 KB (2636 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aab3d249d24650b374e5bcd9ffc259585579deca9d54a38b28320c3c89a5a92b`  
		Last Modified: Sat, 19 Dec 2026 02:44:37 GMT  
		Size: 269.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bebc0f9a6faa0a025573af0b0d104bb33d445e659c11fe3c52c5cad510737622`  
		Last Modified: Sat, 19 Dec 2026 02:44:37 GMT  
		Size: 92.2 KB (92241 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:sid` - unknown; unknown

```console
$ docker pull neurodebian@sha256:950cb0bc28abd60d92dbfb93482ea37c77ef788a94ebc4a105117eceb61997d3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.8 MB (3772611 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dd929296980145ffc8c754de26b91c370d9f3111e5ff269a1328276cd55a5bf3`

```dockerfile
```

-	Layers:
	-	`sha256:99b81f78dba7342134bc58f94fcd7dca705985fb45587b973a02043a7090fc80`  
		Last Modified: Sat, 19 Dec 2026 02:44:37 GMT  
		Size: 3.8 MB (3758707 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f1ecc53a0345dc5db51405d6820b20d7e5008dd2064ec4b5e29fc7a49b38a5ea`  
		Last Modified: Sat, 19 Dec 2026 02:44:37 GMT  
		Size: 13.9 KB (13904 bytes)  
		MIME: application/vnd.in-toto+json

### `neurodebian:sid` - linux; arm64 variant v8

```console
$ docker pull neurodebian@sha256:aa4482f8c6f2da3183a7b6d91deabf1b8dced9248179c870c1abcad4b8c4636c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **63.4 MB (63427721 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bea45304259c56b6bfbd54687ff93067c7cf6c8b87e468ba8b1a68feaffd5c20`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'sid' '@1797552000'
# Sat, 19 Dec 2026 02:48:41 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:48:42 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4E9A2E702A23C7C882574536439754ED1F42AA2C 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor 4E9A2E702A23C7C882574536439754ED1F42AA2C > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Sat, 19 Dec 2026 02:48:42 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian sid main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel sid main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Sat, 19 Dec 2026 02:48:46 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:a3f14cae041a5431fdab9920ac629f4e934b4af858599ca82666321fad7a8366`  
		Last Modified: Sat, 19 Dec 2026 01:16:28 GMT  
		Size: 52.1 MB (52108295 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eccee3823b9a62dc328a7c3a589831727e2dc9fc6276c0f854457d338dbcbfa4`  
		Last Modified: Sat, 19 Dec 2026 02:48:53 GMT  
		Size: 11.2 MB (11223870 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6b28d8a32ac97838025aa43ae2fdad4b72c2fdf8fda99b74eb6c45e9f4122d9c`  
		Last Modified: Sat, 19 Dec 2026 02:48:53 GMT  
		Size: 2.6 KB (2636 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:83f4939c80634d1e8cff538921d2f9afef8d15120c6299348711d982b5fe6425`  
		Last Modified: Sat, 19 Dec 2026 02:48:53 GMT  
		Size: 269.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:942e25a526230c61e39ab4c3126c1ede35356c5ca58b69553f58e21c27030e88`  
		Last Modified: Sat, 19 Dec 2026 02:48:53 GMT  
		Size: 92.7 KB (92651 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:sid` - unknown; unknown

```console
$ docker pull neurodebian@sha256:69a450321270f68a8641b4861fffa234fe9587836a73960997a44203252f04a0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.8 MB (3775728 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d062acb4ea6971d16080070a2893b6b8983318636c9e253078dc11dcd7f06dc1`

```dockerfile
```

-	Layers:
	-	`sha256:f08bd1b0568b9b67f4693a628fd8a6bfd2420d1d2b18524d25e1ff9201ebab8a`  
		Last Modified: Sat, 19 Dec 2026 02:48:53 GMT  
		Size: 3.8 MB (3761700 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:01a1321fbedad860892e7e4abc54845ade225bdf59dd2f195f4b8e7354f03617`  
		Last Modified: Sat, 19 Dec 2026 02:48:53 GMT  
		Size: 14.0 KB (14028 bytes)  
		MIME: application/vnd.in-toto+json

### `neurodebian:sid` - linux; 386

```console
$ docker pull neurodebian@sha256:6b9a25077ba37ab2616b125fce2048d6166d4070e45f323363775cd61b20cbd6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **66.2 MB (66224891 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:873346d7c4b8a8907ca528e3e1060e534b4a044e8e483782e41e9c0858b1a838`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'sid' '@1797552000'
# Sat, 19 Dec 2026 02:44:15 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:44:15 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4E9A2E702A23C7C882574536439754ED1F42AA2C 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor 4E9A2E702A23C7C882574536439754ED1F42AA2C > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Sat, 19 Dec 2026 02:44:15 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian sid main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel sid main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Sat, 19 Dec 2026 02:44:19 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:5095ab182a1c83773af02a30182353d209926846a1b36572cc6038d49ea70f91`  
		Last Modified: Sat, 19 Dec 2026 01:16:23 GMT  
		Size: 54.2 MB (54160329 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2c31fe0206b47e7d6ff6cfff02d30b962614f0b50d2790dd86fe72610a1e8ea0`  
		Last Modified: Sat, 19 Dec 2026 02:44:27 GMT  
		Size: 12.0 MB (11969198 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cd9fe0bd1dff1672475b9dca9e4c4b395adb38515d58b1a8c6eedd31247d51db`  
		Last Modified: Sat, 19 Dec 2026 02:44:27 GMT  
		Size: 2.6 KB (2633 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ad1d7402736b0c30727a9b90453a2d994caf7fefa6ea45f2dc492da566f63c03`  
		Last Modified: Sat, 19 Dec 2026 02:44:27 GMT  
		Size: 269.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e7accd83eb0329efbb1d3bbcf0b2d04c49281cf62c9d56c2840b482381eea039`  
		Last Modified: Sat, 19 Dec 2026 02:44:27 GMT  
		Size: 92.5 KB (92462 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:sid` - unknown; unknown

```console
$ docker pull neurodebian@sha256:093fa51cb2572b947ec5c97e76f0a6238be03766ad3ef69d0fa20424af13243f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.8 MB (3770296 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:971379fba0a0aff49a1000bee3a3812e8f63f0a9005f477b638e200c9d30f332`

```dockerfile
```

-	Layers:
	-	`sha256:fbf381232ec6d1b83028b617a40b598f04854538e4789174cc3b22996a9c1b81`  
		Last Modified: Sat, 19 Dec 2026 02:44:27 GMT  
		Size: 3.8 MB (3756420 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a087323de78a20058378734b36a422f0cbd2df7acee81b4cd9450d513157ec9f`  
		Last Modified: Sat, 19 Dec 2026 02:44:27 GMT  
		Size: 13.9 KB (13876 bytes)  
		MIME: application/vnd.in-toto+json

## `neurodebian:sid-non-free`

```console
$ docker pull neurodebian@sha256:111dd09328a372182f13df17198eaa64a477008691336f8b7abca4f013042f1b
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown

### `neurodebian:sid-non-free` - linux; amd64

```console
$ docker pull neurodebian@sha256:b3f0b93f1d9dad93b31b1cee0b8d19688a2490d7e6425af9b7324b3dbd170e3f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **65.0 MB (64971186 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f8b2a4c2e360dcaa021f74d174327dccf9067d096167667b395332b7ab38546c`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'sid' '@1797552000'
# Sat, 19 Dec 2026 02:44:29 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:44:30 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4E9A2E702A23C7C882574536439754ED1F42AA2C 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor 4E9A2E702A23C7C882574536439754ED1F42AA2C > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Sat, 19 Dec 2026 02:44:30 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian sid main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel sid main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Sat, 19 Dec 2026 02:44:33 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:44:33 GMT
RUN [ -e /etc/apt/sources.list.d/debian.sources ] && srcs=/etc/apt/sources.list.d/debian.sources || srcs=/etc/apt/sources.list; sed -i -e 's,main *$,main contrib non-free,g' /etc/apt/sources.list.d/neurodebian.sources.list $srcs # buildkit
```

-	Layers:
	-	`sha256:f92402774096c516e6291befa71cb5744b7e17fa197a6d4b38553ed2cef8a8ce`  
		Last Modified: Sat, 19 Dec 2026 01:16:47 GMT  
		Size: 53.0 MB (53040212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:405ceaeb6256bea00e8b28c76bb5444ee0e7e696f50c7922ad1a59e3a58b0416`  
		Last Modified: Sat, 19 Dec 2026 02:44:41 GMT  
		Size: 11.8 MB (11835369 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7590c9bde4be40dc7b3d42497a5f7d0412ea9afa0683495d1d39f5e679cf98ec`  
		Last Modified: Sat, 19 Dec 2026 02:44:40 GMT  
		Size: 2.6 KB (2635 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6350d16efc1203c5dd38e7d097fd9938efd36d8d94aa525d3daaa423f6707ca1`  
		Last Modified: Sat, 19 Dec 2026 02:44:40 GMT  
		Size: 268.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4460bed2f22c8ac5ab45260b398f67cfaa866318d576437e0e7f4c3e53956c43`  
		Last Modified: Sat, 19 Dec 2026 02:44:40 GMT  
		Size: 92.3 KB (92283 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:62475e084f0a53c9c94abb6cbcd0098166926ee43f48497c920e8dbda2c89b37`  
		Last Modified: Sat, 19 Dec 2026 02:44:41 GMT  
		Size: 419.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:sid-non-free` - unknown; unknown

```console
$ docker pull neurodebian@sha256:c399bc5f13c727a89595a22211a90fbd6812bbafdd8f328bd964306a0e997bc7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.8 MB (3774674 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:feb7a13ae3f570086c8119f5baf2ef2d454577d5588f78845422c6bdb47481e6`

```dockerfile
```

-	Layers:
	-	`sha256:4ed3d6f01194d6bc1c4d58123dce292a2d31c7efc0c7ed9e9428384e1bf7f432`  
		Last Modified: Sat, 19 Dec 2026 02:44:40 GMT  
		Size: 3.8 MB (3758743 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7e112ade560121eb3ca3e4f55c8b935c67afc1b262cf697ca41c1399bc4f6949`  
		Last Modified: Sat, 19 Dec 2026 02:44:40 GMT  
		Size: 15.9 KB (15931 bytes)  
		MIME: application/vnd.in-toto+json

### `neurodebian:sid-non-free` - linux; arm64 variant v8

```console
$ docker pull neurodebian@sha256:bb7b6d96e8078924a52bd80169e1b9ed8ce104235d4322c6eeff39b225a02da0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **63.4 MB (63428106 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:94ca9dd662aa90c5772b6d6a0434c23937a7fce873d070df5267749f77d2a393`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'sid' '@1797552000'
# Sat, 19 Dec 2026 02:48:46 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:48:46 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4E9A2E702A23C7C882574536439754ED1F42AA2C 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor 4E9A2E702A23C7C882574536439754ED1F42AA2C > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Sat, 19 Dec 2026 02:48:46 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian sid main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel sid main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Sat, 19 Dec 2026 02:48:50 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:48:50 GMT
RUN [ -e /etc/apt/sources.list.d/debian.sources ] && srcs=/etc/apt/sources.list.d/debian.sources || srcs=/etc/apt/sources.list; sed -i -e 's,main *$,main contrib non-free,g' /etc/apt/sources.list.d/neurodebian.sources.list $srcs # buildkit
```

-	Layers:
	-	`sha256:a3f14cae041a5431fdab9920ac629f4e934b4af858599ca82666321fad7a8366`  
		Last Modified: Sat, 19 Dec 2026 01:16:28 GMT  
		Size: 52.1 MB (52108295 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:38c14f012b481ba2286eddd29209f90b51dc21736b1398a18779b1dc881346d6`  
		Last Modified: Sat, 19 Dec 2026 02:48:58 GMT  
		Size: 11.2 MB (11223848 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e8af1fd594ae3c8cf428147c3972bc60bb845d3b43772f9522374f7b498901f3`  
		Last Modified: Sat, 19 Dec 2026 02:48:58 GMT  
		Size: 2.6 KB (2632 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:637e40b1ea7a2ca0695680030182fda5af49d7b1adfa352ed3e28d594721a4fe`  
		Last Modified: Sat, 19 Dec 2026 02:48:58 GMT  
		Size: 269.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9d42c96606743205b464cd346500c197f90091ff6017c1ef57ae53ace2364955`  
		Last Modified: Sat, 19 Dec 2026 02:48:58 GMT  
		Size: 92.6 KB (92643 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:66342dc04c2e7ee351c21a88038698a37bbf6086dacc47e5fa8dcbe232eb98bd`  
		Last Modified: Sat, 19 Dec 2026 02:48:59 GMT  
		Size: 419.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:sid-non-free` - unknown; unknown

```console
$ docker pull neurodebian@sha256:fcaf59cd63dcfea7b76f064eb88f8d59561738ed5a4fc340d4afba441c0b645f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.8 MB (3777807 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2831c30c733fdce6387fd02e04d3ddc37094494255d003fd61d5e61d35518ef1`

```dockerfile
```

-	Layers:
	-	`sha256:2c01d3a05a36d25ab4f29f742f64fb16a1643dff8aab12fccbc81f3cf513d63a`  
		Last Modified: Sat, 19 Dec 2026 02:48:58 GMT  
		Size: 3.8 MB (3761736 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:fb75274bbbbeb2f23bd48f14a9c7e7cd041c8c226484b5233401a5321e1bdea5`  
		Last Modified: Sat, 19 Dec 2026 02:48:58 GMT  
		Size: 16.1 KB (16071 bytes)  
		MIME: application/vnd.in-toto+json

### `neurodebian:sid-non-free` - linux; 386

```console
$ docker pull neurodebian@sha256:b34d60b64a6c8889e9669eacc15ac73563a11202f3949b85787ee1f8f84b67f0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **66.2 MB (66225416 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8d423f5ae43392b14320b82945ccef7eb2b7d92cdced9840a30845dd3d6b62c6`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'sid' '@1797552000'
# Sat, 19 Dec 2026 02:44:32 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:44:32 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4E9A2E702A23C7C882574536439754ED1F42AA2C 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor 4E9A2E702A23C7C882574536439754ED1F42AA2C > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Sat, 19 Dec 2026 02:44:32 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian sid main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel sid main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Sat, 19 Dec 2026 02:44:37 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:44:37 GMT
RUN [ -e /etc/apt/sources.list.d/debian.sources ] && srcs=/etc/apt/sources.list.d/debian.sources || srcs=/etc/apt/sources.list; sed -i -e 's,main *$,main contrib non-free,g' /etc/apt/sources.list.d/neurodebian.sources.list $srcs # buildkit
```

-	Layers:
	-	`sha256:5095ab182a1c83773af02a30182353d209926846a1b36572cc6038d49ea70f91`  
		Last Modified: Sat, 19 Dec 2026 01:16:23 GMT  
		Size: 54.2 MB (54160329 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:50f10627a6c6e89c2763fb80856069cd1b929c86b0906368a0dd513506e085dd`  
		Last Modified: Sat, 19 Dec 2026 02:44:45 GMT  
		Size: 12.0 MB (11969246 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:42458a9c3644ba29dd683397fdca8a6b731cc55830ac3745fe69f93888c19455`  
		Last Modified: Sat, 19 Dec 2026 02:44:45 GMT  
		Size: 2.6 KB (2632 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:34855d3f9299cc59fa3af5b1f860237d050b01b65f5bdbfa449704ae2553b4d4`  
		Last Modified: Sat, 19 Dec 2026 02:44:45 GMT  
		Size: 269.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7d115d5a70d1122e0e054022725c182008b5d54e3f5c375a6e29d6fae8a6be44`  
		Last Modified: Sat, 19 Dec 2026 02:44:45 GMT  
		Size: 92.5 KB (92521 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d7fd002c6cfd8923af2fdc0967def651c4a558cd0335dbe7976637942f167d9e`  
		Last Modified: Sat, 19 Dec 2026 02:44:46 GMT  
		Size: 419.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:sid-non-free` - unknown; unknown

```console
$ docker pull neurodebian@sha256:e6899ce68ab372ebdcadb4c8fe47e587606b31fd3be5f37ba0fac64f03a73d81
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.8 MB (3772357 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b4b9b4bb46dbada6f8cba6a879a884046016f8857a4cd55dc6e1a38443ceb936`

```dockerfile
```

-	Layers:
	-	`sha256:3b3a0840c9da18a4851bed8220c2d0da6b91cc4c038667247f02773daabd7a1e`  
		Last Modified: Sat, 19 Dec 2026 02:44:45 GMT  
		Size: 3.8 MB (3756456 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9b3099c768ff999d3863332150feeefec3df3e45b608f1e9af0e3cc441ec6192`  
		Last Modified: Sat, 19 Dec 2026 02:44:45 GMT  
		Size: 15.9 KB (15901 bytes)  
		MIME: application/vnd.in-toto+json

## `neurodebian:trixie`

```console
$ docker pull neurodebian@sha256:e3fe3dc4f5f7e1e0595c73133dd7893260dd950596e5bdbf390ed2fd60d826d8
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown

### `neurodebian:trixie` - linux; amd64

```console
$ docker pull neurodebian@sha256:aba4c26321fae09c347bdda84a2cdb9264e2d714a96419086e834b39814e6685
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **59.9 MB (59891476 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d6b6e600ed44ed8706e349687e7adc20e1a90bbd5fbe8b92d40ed4980bd13e17`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:44:02 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:44:02 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4E9A2E702A23C7C882574536439754ED1F42AA2C 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor 4E9A2E702A23C7C882574536439754ED1F42AA2C > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Sat, 19 Dec 2026 02:44:02 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian trixie main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel trixie main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Sat, 19 Dec 2026 02:44:05 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:b0a8c25fcc4a1bd6fb20746ceefa341604da76e8a8044eb166aa1ed4933a72c4`  
		Last Modified: Sat, 19 Dec 2026 01:17:06 GMT  
		Size: 49.5 MB (49503992 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f019496fb111aad9e01d8af71cc75276a8c91aaaf5ccf69ad4dde169b3654ee3`  
		Last Modified: Sat, 19 Dec 2026 02:44:13 GMT  
		Size: 10.3 MB (10294162 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5c510fc64dad5e7f47a285da21491e1aabe60c3030f8f676ed92b4697160a02f`  
		Last Modified: Sat, 19 Dec 2026 02:44:13 GMT  
		Size: 2.6 KB (2631 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5eadf95448c5b2477b9a2950fe2d05e5cb2be709400717a5efbd09ed79132990`  
		Last Modified: Sat, 19 Dec 2026 02:44:13 GMT  
		Size: 270.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3fc62e1b81c5c32107c5fdc8ab4cbedcebda24cc78d309c31977df0cede4b414`  
		Last Modified: Sat, 19 Dec 2026 02:44:13 GMT  
		Size: 90.4 KB (90421 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:trixie` - unknown; unknown

```console
$ docker pull neurodebian@sha256:09b4a5e243c1769e0852dab79ed506e7080d82e534109ee403d9ec059b288686
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3657852 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:194f583be0f97db5f2901f8c1f976058b4766c048f89ef8948601ea8fabc7254`

```dockerfile
```

-	Layers:
	-	`sha256:566d9bc0940f6370519685110872a9beb15795334ef7c2f16d2aea53fdf8bf94`  
		Last Modified: Sat, 19 Dec 2026 02:44:13 GMT  
		Size: 3.6 MB (3643601 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:52df0e618d635f8756018b4b8be258467b07ab54323fe34da9f40bb75902ab54`  
		Last Modified: Sat, 19 Dec 2026 02:44:12 GMT  
		Size: 14.3 KB (14251 bytes)  
		MIME: application/vnd.in-toto+json

### `neurodebian:trixie` - linux; arm64 variant v8

```console
$ docker pull neurodebian@sha256:cc311331974a543166e509856867c5a21d9fd76924190c90ca49c0fb5974a6bb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **60.0 MB (60040819 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:498d7340d21e669e83b845b44b77df319306dcfadb965350486e8f7192d0dec2`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:48:14 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:48:14 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4E9A2E702A23C7C882574536439754ED1F42AA2C 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor 4E9A2E702A23C7C882574536439754ED1F42AA2C > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Sat, 19 Dec 2026 02:48:15 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian trixie main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel trixie main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Sat, 19 Dec 2026 02:48:18 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:9eeb2fc611872e0b9548f57d45db97ff33c103cc7aa489d2a5e9ff497a7a23c0`  
		Last Modified: Sat, 19 Dec 2026 01:16:25 GMT  
		Size: 49.9 MB (49868065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:00b21dd348b5d4de8f0763705df3c1ad398a96f4d1a4dc6a8d2a382c61a6161a`  
		Last Modified: Sat, 19 Dec 2026 02:48:26 GMT  
		Size: 10.1 MB (10078842 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7df555763912921a800828d84e5dc3d675e45bde6ae54f647b36ae8df734e713`  
		Last Modified: Sat, 19 Dec 2026 02:48:26 GMT  
		Size: 2.6 KB (2632 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aec5cf3375c5fd18269235956a7f3ec10f6c9b1d9442caeb390d9d49c7914951`  
		Last Modified: Sat, 19 Dec 2026 02:48:26 GMT  
		Size: 270.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e3e0ceb53e8c20a3524e3400d395590a0c5f0f5d6434a15caf4c6f19abd556c1`  
		Last Modified: Sat, 19 Dec 2026 02:48:26 GMT  
		Size: 91.0 KB (91010 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:trixie` - unknown; unknown

```console
$ docker pull neurodebian@sha256:00980d02ec734ffc42fb677b58cd7d0e0d264527541614b42d569f36756d1740
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3658907 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fd73333e25dff2f345207a8749ab99120d7c84f2382ce5e1b3730b72924d76ae`

```dockerfile
```

-	Layers:
	-	`sha256:6592a8c00476c7b632c4ce22e6fe1b1589b1911ccbe5051c33b130a3e29c5487`  
		Last Modified: Sat, 19 Dec 2026 02:48:26 GMT  
		Size: 3.6 MB (3644519 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:cac43d56f6df6153d14d9db250f49d212c736f4f1768fd66351876ccb67fff75`  
		Last Modified: Sat, 19 Dec 2026 02:48:26 GMT  
		Size: 14.4 KB (14388 bytes)  
		MIME: application/vnd.in-toto+json

### `neurodebian:trixie` - linux; 386

```console
$ docker pull neurodebian@sha256:c88d147daa2595829050f35476985ec71d0053095d7e17041a41268cab0131f0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **61.6 MB (61583351 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:68b5e8027f6d64da24aac0417c9597a9b7ec8bf957aff873c032d580bdcb9e5e`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:43:47 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:43:47 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4E9A2E702A23C7C882574536439754ED1F42AA2C 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor 4E9A2E702A23C7C882574536439754ED1F42AA2C > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Sat, 19 Dec 2026 02:43:47 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian trixie main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel trixie main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Sat, 19 Dec 2026 02:43:52 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
```

-	Layers:
	-	`sha256:b5d6bc4dd9660d84d41aa36abe69b542ce5a395d0186425129a5b428b0c744f1`  
		Last Modified: Sat, 19 Dec 2026 01:16:38 GMT  
		Size: 51.0 MB (51021430 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c044d5841740d397f153c31f83cf69c9ef1ec20d10f47ef392099f5b3dba15b9`  
		Last Modified: Sat, 19 Dec 2026 02:43:59 GMT  
		Size: 10.5 MB (10468258 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4b3d26db75c328d10f89da38938d7706571e4845f92b7e11b21ef3a7cf7ad2a5`  
		Last Modified: Sat, 19 Dec 2026 02:43:59 GMT  
		Size: 2.6 KB (2631 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8bd0f74bc0399e984aad53ecb32f79129e075b27f634e718d381fbf96c49741d`  
		Last Modified: Sat, 19 Dec 2026 02:43:59 GMT  
		Size: 269.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a036dd4c56994922b3c7959761da483dac7e680ea5992fcac3baa8b01e0416b9`  
		Last Modified: Sat, 19 Dec 2026 02:43:59 GMT  
		Size: 90.8 KB (90763 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:trixie` - unknown; unknown

```console
$ docker pull neurodebian@sha256:3f3765fffd4863e739044b010bd5ab81723ed5e9eb90c8e1f0abe45e54655b3b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3655668 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4f06523ace555cf36afc4d83577d12529bb58fd43bc2b7c14999cac875311fed`

```dockerfile
```

-	Layers:
	-	`sha256:548ba80abaf592e5a8cebe12682a39642974e3e829545e073f1b9a6f2f41dea9`  
		Last Modified: Sat, 19 Dec 2026 02:43:59 GMT  
		Size: 3.6 MB (3641450 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9112ff334854e8eec0f76930782296cab7477f9cce06f1622ae0c2f8e608526f`  
		Last Modified: Sat, 19 Dec 2026 02:43:59 GMT  
		Size: 14.2 KB (14218 bytes)  
		MIME: application/vnd.in-toto+json

## `neurodebian:trixie-non-free`

```console
$ docker pull neurodebian@sha256:17a1678e42ddc404766652245b91f496b84325e8c2678463e45a6482421a19be
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown

### `neurodebian:trixie-non-free` - linux; amd64

```console
$ docker pull neurodebian@sha256:a842652760c5e4b50d88d7afc88835991a1cd2ce589256b19603713a508201a8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **59.9 MB (59891882 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:32850832704809a2e663db1af75dea16d1c767caac485bdb7cbcd3a9f34ed4e1`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:44:03 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:44:04 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4E9A2E702A23C7C882574536439754ED1F42AA2C 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor 4E9A2E702A23C7C882574536439754ED1F42AA2C > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Sat, 19 Dec 2026 02:44:04 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian trixie main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel trixie main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Sat, 19 Dec 2026 02:44:06 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:44:07 GMT
RUN [ -e /etc/apt/sources.list.d/debian.sources ] && srcs=/etc/apt/sources.list.d/debian.sources || srcs=/etc/apt/sources.list; sed -i -e 's,main *$,main contrib non-free,g' /etc/apt/sources.list.d/neurodebian.sources.list $srcs # buildkit
```

-	Layers:
	-	`sha256:b0a8c25fcc4a1bd6fb20746ceefa341604da76e8a8044eb166aa1ed4933a72c4`  
		Last Modified: Sat, 19 Dec 2026 01:17:06 GMT  
		Size: 49.5 MB (49503992 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ef68b504e2cad05dcf8e1212ba856cb47fbe79243189e1ac257c9e3a64564d8e`  
		Last Modified: Sat, 19 Dec 2026 02:44:14 GMT  
		Size: 10.3 MB (10294168 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cee133e427ee5201f155ff15a9d3e80195ed07f8545729a2b65b64e51d3030d2`  
		Last Modified: Sat, 19 Dec 2026 02:44:14 GMT  
		Size: 2.6 KB (2636 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7125053d5bc8315913ac467afbf49d201c1288796d6558dd134249765033819c`  
		Last Modified: Sat, 19 Dec 2026 02:44:13 GMT  
		Size: 270.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:858920d8fcf51bca5577a96722df83ef1c941b1a9790bac0b6118d685c8c3917`  
		Last Modified: Sat, 19 Dec 2026 02:44:14 GMT  
		Size: 90.4 KB (90370 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:66f221a8f7205cbb7b5666e2f358fb6f767c5224cca85a88757f073225b8d79c`  
		Last Modified: Sat, 19 Dec 2026 02:44:15 GMT  
		Size: 446.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:trixie-non-free` - unknown; unknown

```console
$ docker pull neurodebian@sha256:db01c3ea63ab41eba8f4f6c1abdcdef2f2bd423bc57a9c52d12385166441d1a3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3659923 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:99326dc175fc9d53b8b63332a1d8418d7f6629e8e299eccac51f5bed881e5d6d`

```dockerfile
```

-	Layers:
	-	`sha256:00ac51ace6b25f7a664c6f42a947f670fcc18a2645461cc7626961e301579015`  
		Last Modified: Sat, 19 Dec 2026 02:44:14 GMT  
		Size: 3.6 MB (3643641 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:178f03094df764597d3e8e49d86eea00c93525f30dfd2bae771314a04058224f`  
		Last Modified: Sat, 19 Dec 2026 02:44:13 GMT  
		Size: 16.3 KB (16282 bytes)  
		MIME: application/vnd.in-toto+json

### `neurodebian:trixie-non-free` - linux; arm64 variant v8

```console
$ docker pull neurodebian@sha256:cd041e2387f8a482a6dc45cd6185512f4ed8fb4efb82cbcbf72a5b8caea40ad8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **60.0 MB (60041407 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:07344cd9d5c77cc27027de993601374414979725af461f70aa8d212ee4fcc88c`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:48:19 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:48:20 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4E9A2E702A23C7C882574536439754ED1F42AA2C 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor 4E9A2E702A23C7C882574536439754ED1F42AA2C > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Sat, 19 Dec 2026 02:48:20 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian trixie main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel trixie main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Sat, 19 Dec 2026 02:48:24 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:48:24 GMT
RUN [ -e /etc/apt/sources.list.d/debian.sources ] && srcs=/etc/apt/sources.list.d/debian.sources || srcs=/etc/apt/sources.list; sed -i -e 's,main *$,main contrib non-free,g' /etc/apt/sources.list.d/neurodebian.sources.list $srcs # buildkit
```

-	Layers:
	-	`sha256:9eeb2fc611872e0b9548f57d45db97ff33c103cc7aa489d2a5e9ff497a7a23c0`  
		Last Modified: Sat, 19 Dec 2026 01:16:25 GMT  
		Size: 49.9 MB (49868065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6daa2f0af5d9f6315ab9210bc49670feef5d054cf37d58fad6c57e4def7c6500`  
		Last Modified: Sat, 19 Dec 2026 02:48:31 GMT  
		Size: 10.1 MB (10078943 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2749c7687374302afb1af77138fd2f5311226a7d9e940923b8326c6a60483dc1`  
		Last Modified: Sat, 19 Dec 2026 02:48:30 GMT  
		Size: 2.6 KB (2635 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9e5ce9420457b783ba4e863fc3bbff0582f5353b0863a6543c11e766c2349c83`  
		Last Modified: Sat, 19 Dec 2026 02:48:31 GMT  
		Size: 270.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0ef1245f6d89f974cd74eaa76aba412d2e3bb2a4d54319e3502685019e34d352`  
		Last Modified: Sat, 19 Dec 2026 02:48:31 GMT  
		Size: 91.0 KB (91048 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:25ed03d95b5321299b5ae6a152b90869c09c47cfe8537847e9cc5241eac17d23`  
		Last Modified: Sat, 19 Dec 2026 02:48:32 GMT  
		Size: 446.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:trixie-non-free` - unknown; unknown

```console
$ docker pull neurodebian@sha256:1cd93d6bd5dae1818e11ecc682d806aa3e1b735a73b3a4ac53af8e413f559257
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3660993 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:37d19161b02c4a53314622d4478575c26c777e743c9ada4f3f85a806c610750d`

```dockerfile
```

-	Layers:
	-	`sha256:a91a044a3ef43b885ce97b1593c16b51e2e2ff2e28888a17fccda275c7b18963`  
		Last Modified: Sat, 19 Dec 2026 02:48:31 GMT  
		Size: 3.6 MB (3644559 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5151f5eff86daa672d68c205cf8b7206b001ab92fe6165d3ed0bb4bb528767e7`  
		Last Modified: Sat, 19 Dec 2026 02:48:31 GMT  
		Size: 16.4 KB (16434 bytes)  
		MIME: application/vnd.in-toto+json

### `neurodebian:trixie-non-free` - linux; 386

```console
$ docker pull neurodebian@sha256:fedaec4d816b697862206b20fb5dc0dc26fa20d1c418daf7536c57548882648e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **61.6 MB (61583794 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:56d47fbec0a32691cc682f39d760bc70adef04bbc73cde38a75e1a688de256b8`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:44:03 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:44:04 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 4E9A2E702A23C7C882574536439754ED1F42AA2C 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor 4E9A2E702A23C7C882574536439754ED1F42AA2C > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Sat, 19 Dec 2026 02:44:04 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian trixie main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel trixie main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Sat, 19 Dec 2026 02:44:08 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:44:08 GMT
RUN [ -e /etc/apt/sources.list.d/debian.sources ] && srcs=/etc/apt/sources.list.d/debian.sources || srcs=/etc/apt/sources.list; sed -i -e 's,main *$,main contrib non-free,g' /etc/apt/sources.list.d/neurodebian.sources.list $srcs # buildkit
```

-	Layers:
	-	`sha256:b5d6bc4dd9660d84d41aa36abe69b542ce5a395d0186425129a5b428b0c744f1`  
		Last Modified: Sat, 19 Dec 2026 01:16:38 GMT  
		Size: 51.0 MB (51021430 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6bb7b1a9b6f0e894b670091fa4d3fbed6efd85dfb8e3a17a3178f5726fed5854`  
		Last Modified: Sat, 19 Dec 2026 02:44:16 GMT  
		Size: 10.5 MB (10468265 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cee133e427ee5201f155ff15a9d3e80195ed07f8545729a2b65b64e51d3030d2`  
		Last Modified: Sat, 19 Dec 2026 02:44:14 GMT  
		Size: 2.6 KB (2636 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7125053d5bc8315913ac467afbf49d201c1288796d6558dd134249765033819c`  
		Last Modified: Sat, 19 Dec 2026 02:44:13 GMT  
		Size: 270.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1c24488cb67975390ccba693d799f676a0f5f793a559e3cf9dff60630019ac9a`  
		Last Modified: Sat, 19 Dec 2026 02:44:16 GMT  
		Size: 90.7 KB (90748 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:23c7cd018b1dbdcb8f9d1266dada53bb9b16d4a67c8ca78598e2b3bdfab87092`  
		Last Modified: Sat, 19 Dec 2026 02:44:17 GMT  
		Size: 445.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:trixie-non-free` - unknown; unknown

```console
$ docker pull neurodebian@sha256:01d430dedcfc76197f1020e2c4f8e961fee90b78a7bebab2afa2f05732d63bc8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3657737 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f520e974c67e8048ff26342332d6d61a2a1aa404eba9a94f519f75da635ad6f2`

```dockerfile
```

-	Layers:
	-	`sha256:5877a9fbf334f36799b9d25a011918cfabac91b2565e4e78c4fecbb81efb01e7`  
		Last Modified: Sat, 19 Dec 2026 02:44:16 GMT  
		Size: 3.6 MB (3641490 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5eae976123ba92a3343b8639f323275693a8b176950050cebf5668ca0a17e78f`  
		Last Modified: Sat, 19 Dec 2026 02:44:16 GMT  
		Size: 16.2 KB (16247 bytes)  
		MIME: application/vnd.in-toto+json
