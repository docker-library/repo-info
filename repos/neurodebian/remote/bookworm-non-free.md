## `neurodebian:bookworm-non-free`

```console
$ docker pull neurodebian@sha256:effa5a7c7a78c9361fbd16971bb86af74b2d9ed0ff44f5eb44bb14e66b755278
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
$ docker pull neurodebian@sha256:2a57daa1ec3ba29c06817329119b31f1f5741cedc3bb6c1477ad74a5766bae2b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **61.3 MB (61305766 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:40279a8a5248964f9ebc63f6887de89423717864160c92a5db5e452a54cb404d`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 04:41:49 GMT
RUN set -x 	&& apt-get update 	&& { 		which gpg 		|| apt-get install -y --no-install-recommends gnupg 	; } 	&& { 		gpg --version | grep -q '^gpg (GnuPG) 1\.' 		|| apt-get install -y --no-install-recommends dirmngr 	; } 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 04:41:50 GMT
RUN set -x 	&& export GNUPGHOME="$(mktemp -d)" 	&& gpg --batch --keyserver keyserver.ubuntu.com --recv-keys DD95CC430502E37EF840ACEEA5D32F012649A5A9 	&& mkdir -p /etc/apt/keyrings 	&& gpg --batch --export --armor DD95CC430502E37EF840ACEEA5D32F012649A5A9 > /etc/apt/keyrings/neurodebian.asc 	&& rm -rf "$GNUPGHOME" # buildkit
# Tue, 24 Nov 2026 04:41:50 GMT
RUN { 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian bookworm main'; 	echo 'deb [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian data main'; 	echo '#deb-src [signed-by=/etc/apt/keyrings/neurodebian.asc] http://neuro.debian.net/debian-devel bookworm main'; } > /etc/apt/sources.list.d/neurodebian.sources.list # buildkit
# Tue, 24 Nov 2026 04:41:52 GMT
RUN set -x 	&& apt-get update 	&& apt-get install -y --no-install-recommends neurodebian-freeze eatmydata 	&& ln -s /usr/bin/eatmydata /usr/local/bin/apt-get 	&& rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 04:41:53 GMT
RUN [ -e /etc/apt/sources.list.d/debian.sources ] && srcs=/etc/apt/sources.list.d/debian.sources || srcs=/etc/apt/sources.list; sed -i -e 's,main *$,main contrib non-free,g' /etc/apt/sources.list.d/neurodebian.sources.list $srcs # buildkit
```

-	Layers:
	-	`sha256:09060430fb43c1c139cc1889a4b8e7bb0d465c2c692e898e363029cce671f6ce`  
		Last Modified: Tue, 24 Nov 2026 03:39:50 GMT  
		Size: 49.5 MB (49515532 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:37050afe46d46602aec7ba6e593adecfc2a6edcb1bf9a9e237bf622f1f6b3256`  
		Last Modified: Tue, 24 Nov 2026 04:42:01 GMT  
		Size: 11.7 MB (11694149 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cb23c1dfa9edc158f80a17649cbd610e1119a0bf9c8df95f850c1055b1801b66`  
		Last Modified: Tue, 24 Nov 2026 04:42:00 GMT  
		Size: 1.9 KB (1902 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ddad520486416a43ec84a12ea399a379d386fc8954db407ca44a53b2c9090411`  
		Last Modified: Tue, 24 Nov 2026 04:42:00 GMT  
		Size: 273.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dc57fe6bc595a4e7248af93b81d81f02d970f4196976a042e1b4ddc5177d0e1b`  
		Last Modified: Tue, 24 Nov 2026 04:42:00 GMT  
		Size: 93.5 KB (93461 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a2dfff8c2aeb3cbc2174ec9f63b001d1b8de2b0ce1c1286dbe69481bdaf04ccc`  
		Last Modified: Tue, 24 Nov 2026 04:42:01 GMT  
		Size: 449.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `neurodebian:bookworm-non-free` - unknown; unknown

```console
$ docker pull neurodebian@sha256:636c7d7f223bfa7aff780578345229a0fe9548c0e2c5286893ea6c77a5bbda20
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.1 MB (4090006 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b7cb40dda4278114bf695ced3986fe2f123cea448b6934ad1d9c566da92d31ec`

```dockerfile
```

-	Layers:
	-	`sha256:15fb229ccd6ed3aa40ca16216136edc1089086a0268304b67dc91967abe722f6`  
		Last Modified: Tue, 24 Nov 2026 04:42:00 GMT  
		Size: 4.1 MB (4074044 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:338aaa29dfc59295151527542b6598b75ef1220c89161045501c5c17329e83d0`  
		Last Modified: Tue, 24 Nov 2026 04:42:00 GMT  
		Size: 16.0 KB (15962 bytes)  
		MIME: application/vnd.in-toto+json
