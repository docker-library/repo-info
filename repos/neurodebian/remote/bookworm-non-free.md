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
