## `golang:tip-20261127-trixie`

```console
$ docker pull golang@sha256:e98df1ff88944bfc715dcdc9384e9c2fc0dd9ceb766879822f9f2c8295be3140
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 14
	-	linux; amd64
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

### `golang:tip-20261127-trixie` - linux; amd64

```console
$ docker pull golang@sha256:b939a8f88c260faa132351ee527a338f2b20087aca946672bf54fa583775e55e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **354.8 MB (354828600 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f1b6d7d86240778ec3a2078f3a5e855336c24e632f39bdd07e23ab171f005041`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 04:39:21 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Tue, 24 Nov 2026 05:21:18 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Tue, 01 Dec 2026 18:32:42 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		g++ 		gcc 		libc6-dev 		make 		pkg-config 	; 	dpkgArch="$(dpkg --print-architecture)"; 	if [ "$dpkgArch" = 'arm64' ]; then 		apt-get install -y --no-install-recommends binutils-gold; 	fi; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 01 Dec 2026 18:33:53 GMT
ENV GOTOOLCHAIN=local
# Tue, 01 Dec 2026 18:33:53 GMT
ENV GOPATH=/go
# Tue, 01 Dec 2026 18:33:53 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 01 Dec 2026 18:33:53 GMT
COPY /target/ / # buildkit
# Tue, 01 Dec 2026 18:33:56 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Tue, 01 Dec 2026 18:33:56 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:133e21d3e00f3d2179ee10bc16a86f143abd8d09d42089b8b8542a3f01c80448`  
		Last Modified: Tue, 24 Nov 2026 03:40:25 GMT  
		Size: 49.4 MB (49409288 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f0be6780dc18eb58a60fabb4c8bedb0c3ea852f4f3c7d199d0dd2ca073068d3c`  
		Last Modified: Tue, 24 Nov 2026 04:39:30 GMT  
		Size: 25.7 MB (25650878 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c2acb1a7e2440113768de2c5a81ca8c6c89281a433d4e9f05eecc3082aac2c04`  
		Last Modified: Tue, 24 Nov 2026 05:21:36 GMT  
		Size: 67.8 MB (67818732 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:67c29f9024387bc1c36e62e8a833d0e09009c27fe5e9b6b714800d6004cb7ef2`  
		Last Modified: Tue, 01 Dec 2026 18:34:24 GMT  
		Size: 102.5 MB (102526243 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e43f7386e8a2dc60dc80af9ed5c2b78f0f177d267fad9f68bb3ca4c7678cb38b`  
		Last Modified: Tue, 01 Dec 2026 18:34:24 GMT  
		Size: 109.4 MB (109423300 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:56f17a840613496012b9f6cdcba149dc4ca9fe8d0f74c108d0fb2967f0fb19ec`  
		Last Modified: Tue, 01 Dec 2026 18:34:20 GMT  
		Size: 127.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-20261127-trixie` - unknown; unknown

```console
$ docker pull golang@sha256:31b9c6c627de3155527e893eb4301688bbff8ab8fe6647c6fe79885433bbc8e5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.8 MB (10823376 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:39fe4fb2a877a32fb349f27d57d34aef84a30eab430b87e7f78a8f65faa624c0`

```dockerfile
```

-	Layers:
	-	`sha256:3c446dfe5a44a75b84f657717faae6b21d3482e7c46fdd277931aca0982dd9b3`  
		Last Modified: Tue, 01 Dec 2026 18:34:21 GMT  
		Size: 10.8 MB (10794691 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:37a094ef9eb7940856f04b3b83bbcc5eeb11b11aec1c11312e49d23f1bb8e8d4`  
		Last Modified: Tue, 01 Dec 2026 18:34:20 GMT  
		Size: 28.7 KB (28685 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-20261127-trixie` - linux; arm variant v7

```console
$ docker pull golang@sha256:6c87be8f0b2855749e03913cd8b09ba088fe5ca599ebf54ad8064e7fb547de15
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **310.6 MB (310573775 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:aafe35c267f8824b1cad0b8bed26f79148311e7686841ed1f219111e2c4d72be`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 05:16:12 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Tue, 24 Nov 2026 06:42:10 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Tue, 01 Dec 2026 18:33:24 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		g++ 		gcc 		libc6-dev 		make 		pkg-config 	; 	dpkgArch="$(dpkg --print-architecture)"; 	if [ "$dpkgArch" = 'arm64' ]; then 		apt-get install -y --no-install-recommends binutils-gold; 	fi; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 01 Dec 2026 18:34:59 GMT
ENV GOTOOLCHAIN=local
# Tue, 01 Dec 2026 18:34:59 GMT
ENV GOPATH=/go
# Tue, 01 Dec 2026 18:34:59 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 01 Dec 2026 18:34:59 GMT
COPY /target/ / # buildkit
# Tue, 01 Dec 2026 18:35:02 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Tue, 01 Dec 2026 18:35:02 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:dfa0232b027632cfcd6c75af294b9fb093493d5e9bedb208e40bbda0d946291d`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 45.8 MB (45838797 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a206e093b7d6b9756ce6436106bd63bfb623d6bd0cde12e4a8b4c232298b048d`  
		Last Modified: Tue, 24 Nov 2026 05:16:21 GMT  
		Size: 23.7 MB (23657477 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8301dea1564c32e919589729d3a99d246c0e513c2f4ce53d05c49a87fcba793e`  
		Last Modified: Tue, 24 Nov 2026 06:42:28 GMT  
		Size: 62.8 MB (62752711 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48f26d09558df517ac3a1959dc857114829081aef3298633e417cec5f71a650e`  
		Last Modified: Tue, 01 Dec 2026 18:35:29 GMT  
		Size: 73.2 MB (73163593 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0e376dc9981f22e39b7af8a34a5c278d0215a274112276ebedd9bb2ecfeb335a`  
		Last Modified: Tue, 01 Dec 2026 18:35:30 GMT  
		Size: 105.2 MB (105161038 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5dfe8f74c9c7199fc56b0458557fcc118961a453a1207c878a47ae80a5ed56a9`  
		Last Modified: Tue, 01 Dec 2026 18:35:26 GMT  
		Size: 127.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-20261127-trixie` - unknown; unknown

```console
$ docker pull golang@sha256:d63becdd46a412fa2b3ebf7674a7b27da100f7c73e694842000ca3870499019c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.6 MB (10619387 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:aa48dc01b7907c502a347f9b34537fa5526e33354340a62a1c3c3f1900be5860`

```dockerfile
```

-	Layers:
	-	`sha256:30b5abc81d996b6304f0057523efcaa1e21d749cb05da0e9134baf10c66c561c`  
		Last Modified: Tue, 01 Dec 2026 18:35:27 GMT  
		Size: 10.6 MB (10590579 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5ed581bc13920967c7c075d226c4380d01557ee3fbd9f68eba59fff62c09caa0`  
		Last Modified: Tue, 01 Dec 2026 18:35:26 GMT  
		Size: 28.8 KB (28808 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-20261127-trixie` - linux; arm64 variant v8

```console
$ docker pull golang@sha256:5171de8d69bbb5be6cb4cb534733c70a505dce1c5131bd02c28dfeb6d562ae19
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **344.8 MB (344800398 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5cc5754871864f00f85c54d52c4dc8c4ba5e677702ca53f29a736cc8b2c69098`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 04:43:37 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Tue, 24 Nov 2026 05:33:12 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Tue, 01 Dec 2026 18:33:16 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		g++ 		gcc 		libc6-dev 		make 		pkg-config 	; 	dpkgArch="$(dpkg --print-architecture)"; 	if [ "$dpkgArch" = 'arm64' ]; then 		apt-get install -y --no-install-recommends binutils-gold; 	fi; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 01 Dec 2026 18:34:18 GMT
ENV GOTOOLCHAIN=local
# Tue, 01 Dec 2026 18:34:18 GMT
ENV GOPATH=/go
# Tue, 01 Dec 2026 18:34:18 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 01 Dec 2026 18:34:18 GMT
COPY /target/ / # buildkit
# Tue, 01 Dec 2026 18:34:21 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Tue, 01 Dec 2026 18:34:21 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:6bf9dd8e528e8b59aba65241842ec43567ab9ff163d6d444bb4701ece0f11093`  
		Last Modified: Tue, 24 Nov 2026 03:40:31 GMT  
		Size: 49.8 MB (49770086 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2dacf7f1531c38a9330958dd49f965097481ac7feb033dbc834cab26a8120fa0`  
		Last Modified: Tue, 24 Nov 2026 04:43:47 GMT  
		Size: 25.0 MB (25045881 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:873295aab70feef1201ca10ab9b403b459ce2e560c88640595466a3bb0b2c5ed`  
		Last Modified: Tue, 24 Nov 2026 05:33:30 GMT  
		Size: 67.6 MB (67633993 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b749dafe8804724b7554cd4be9e3b5128a53bfc635357e18e4438f02f7206e56`  
		Last Modified: Tue, 01 Dec 2026 18:34:50 GMT  
		Size: 98.7 MB (98674783 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:30a374968284194a2b3619fa757ff215a0c121811470e4abef41dbde8b5fd1bf`  
		Last Modified: Tue, 01 Dec 2026 18:34:51 GMT  
		Size: 103.7 MB (103675496 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9af3f00c85831fb666984ba4ec5336e35d3fe4085ac1beaf5c0320e1cc7925a`  
		Last Modified: Tue, 01 Dec 2026 18:34:46 GMT  
		Size: 127.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-20261127-trixie` - unknown; unknown

```console
$ docker pull golang@sha256:373cbfb5ff49b8ba8528fc380b395ae8f87704975308c9c11e98beae7a36c936
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.9 MB (10943350 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0463ddfff9b3b5eec0eeb5368bae8fa99b54ce98059bad5e0532a132f113b853`

```dockerfile
```

-	Layers:
	-	`sha256:8b826c51becc3473e730f311a386e548047fe5fb2b4c079e3e7460c5e8c39d55`  
		Last Modified: Tue, 01 Dec 2026 18:34:47 GMT  
		Size: 10.9 MB (10914510 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ddfb2f0da95b1b0b2480c2dd2d8ab1100609d0ceb4bbb52f3f0f879e1e4da756`  
		Last Modified: Tue, 01 Dec 2026 18:34:46 GMT  
		Size: 28.8 KB (28840 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-20261127-trixie` - linux; 386

```console
$ docker pull golang@sha256:ec3b04792f3bd7180c83d71b7aea82b0c3cfdceeac412bcbb0ef913ae0a6793b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **355.7 MB (355709826 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c8953ec5bdccd13e3c3e83e2139c2e0ad742d115b4c2eed8680599f8bddc46e8`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 04:41:30 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Tue, 24 Nov 2026 05:25:00 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Tue, 01 Dec 2026 18:33:15 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		g++ 		gcc 		libc6-dev 		make 		pkg-config 	; 	dpkgArch="$(dpkg --print-architecture)"; 	if [ "$dpkgArch" = 'arm64' ]; then 		apt-get install -y --no-install-recommends binutils-gold; 	fi; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 01 Dec 2026 18:34:47 GMT
ENV GOTOOLCHAIN=local
# Tue, 01 Dec 2026 18:34:47 GMT
ENV GOPATH=/go
# Tue, 01 Dec 2026 18:34:47 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 01 Dec 2026 18:34:47 GMT
COPY /target/ / # buildkit
# Tue, 01 Dec 2026 18:34:49 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Tue, 01 Dec 2026 18:34:50 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:9af4383b67e6d57ef0b9b950c7fd66e6f3be9666b3ba1dfd64327e86ab4a7c8e`  
		Last Modified: Tue, 24 Nov 2026 03:40:30 GMT  
		Size: 50.9 MB (50925445 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6ad941d6d2e360c11be5bab67f076a725561b77784d7d2677f094938e20cc0c5`  
		Last Modified: Tue, 24 Nov 2026 04:41:39 GMT  
		Size: 26.8 MB (26810342 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e57f569e4512c64e1bfa4a948ff7d606bc67eb9529e900abeea67665fe98f04b`  
		Last Modified: Tue, 24 Nov 2026 05:25:20 GMT  
		Size: 69.9 MB (69857338 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d533ceb70ae4934b00743f1ccf9b3c74e24db2632bfff51112aaf7d9f7eb1b06`  
		Last Modified: Tue, 01 Dec 2026 18:35:19 GMT  
		Size: 101.0 MB (100967425 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f020dc9b04d22c43b5e4961c260f2301eedc09ed6da33aacc9936a1b322ccc3d`  
		Last Modified: Tue, 01 Dec 2026 18:35:19 GMT  
		Size: 107.1 MB (107149118 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:340bd9fb2213d218993040846e35b02e230db7668b45986170e558b151410761`  
		Last Modified: Tue, 01 Dec 2026 18:35:15 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-20261127-trixie` - unknown; unknown

```console
$ docker pull golang@sha256:ad0fd1eb588e861fca491d1a7ca6aff22ffce891ff06d53f6a70ea96df3c5cc0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.8 MB (10794596 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f0dd62c8d3db6ba5b964cc5b1c9ca3cc9044ab8ba07346441ec7feb0f77d3074`

```dockerfile
```

-	Layers:
	-	`sha256:07ecf0458d2ce694c894ffbece16098d8b30c315d5074440952f749d70316db2`  
		Last Modified: Tue, 01 Dec 2026 18:35:15 GMT  
		Size: 10.8 MB (10765954 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2442e7933f45831d6310f33e24b1850db5122f5021a880579e3c6ce186e90e2c`  
		Last Modified: Tue, 01 Dec 2026 18:35:15 GMT  
		Size: 28.6 KB (28642 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-20261127-trixie` - linux; ppc64le

```console
$ docker pull golang@sha256:db736bd908c600cef945590b1c708c2273e3591a55d6169f0a217d84d156a1fa
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **352.3 MB (352339502 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1ca628ac113c8ea5f59ba4ae0062af5b2efe56567d58b755c4825dc4efd80fee`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 06:52:44 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Tue, 24 Nov 2026 14:04:57 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Tue, 01 Dec 2026 18:34:56 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		g++ 		gcc 		libc6-dev 		make 		pkg-config 	; 	dpkgArch="$(dpkg --print-architecture)"; 	if [ "$dpkgArch" = 'arm64' ]; then 		apt-get install -y --no-install-recommends binutils-gold; 	fi; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 01 Dec 2026 18:34:24 GMT
ENV GOTOOLCHAIN=local
# Tue, 01 Dec 2026 18:34:24 GMT
ENV GOPATH=/go
# Tue, 01 Dec 2026 18:34:24 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 01 Dec 2026 18:34:24 GMT
COPY /target/ / # buildkit
# Tue, 01 Dec 2026 18:35:00 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Tue, 01 Dec 2026 18:35:01 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:093f53d0e9f641810a7485217f02bd22f1e2ef53f6967daec0ea023f2413dcba`  
		Last Modified: Tue, 24 Nov 2026 03:42:43 GMT  
		Size: 53.2 MB (53229845 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:97f511b5b325c69d6a4a96a572a778958b1386314d7c6a837c0a1d614395b62b`  
		Last Modified: Tue, 24 Nov 2026 06:53:10 GMT  
		Size: 27.0 MB (27042631 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1fb0c5e858e334a1201fd045983093765bfba0cfd88b8f8f40614e0937845326`  
		Last Modified: Tue, 24 Nov 2026 14:05:39 GMT  
		Size: 73.1 MB (73087385 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f14e64c9ec7ea319ae2d4f5af445cf34899c93bf7a4b00ea3e818e8967b452a6`  
		Last Modified: Tue, 01 Dec 2026 18:36:05 GMT  
		Size: 93.2 MB (93232891 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a0076ab471dc7a4958be0364c7a3b0a65d6a9a4fc11ef514bedabee4f7f3a436`  
		Last Modified: Tue, 01 Dec 2026 18:36:02 GMT  
		Size: 105.7 MB (105746591 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5dfe8f74c9c7199fc56b0458557fcc118961a453a1207c878a47ae80a5ed56a9`  
		Last Modified: Tue, 01 Dec 2026 18:35:26 GMT  
		Size: 127.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-20261127-trixie` - unknown; unknown

```console
$ docker pull golang@sha256:4429e902c48b603d92258feac1ad694686b1554460a3a7e8a0e2057005ce03a0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.8 MB (10819042 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:64c9409a03121dac81947fbea2b36dd0a7326fe997d7415e3f07974dc9e884ec`

```dockerfile
```

-	Layers:
	-	`sha256:1fbf22996573694470925a83920aec9321a4c793c19368698f72da0a8568514f`  
		Last Modified: Tue, 01 Dec 2026 18:36:01 GMT  
		Size: 10.8 MB (10790478 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1011a1b71303b506333f510404faa402d83af1cc102ea3e7a54e9b4967802ed4`  
		Last Modified: Tue, 01 Dec 2026 18:36:00 GMT  
		Size: 28.6 KB (28564 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-20261127-trixie` - linux; riscv64

```console
$ docker pull golang@sha256:839f154834ff244307ddd44daf7569eee0c01e99fe54d3b1493dc24a487fc5c7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **377.2 MB (377229198 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0b09dfa32ca4de16832bb08e55580886daf9abaad3410da76da01ee84447fe15`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'trixie' '@1795392000'
# Fri, 27 Nov 2026 01:31:07 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Sun, 29 Nov 2026 14:05:22 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Mon, 30 Nov 2026 22:45:14 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		g++ 		gcc 		libc6-dev 		make 		pkg-config 	; 	dpkgArch="$(dpkg --print-architecture)"; 	if [ "$dpkgArch" = 'arm64' ]; then 		apt-get install -y --no-install-recommends binutils-gold; 	fi; 	rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 03 Dec 2026 07:09:38 GMT
ENV GOTOOLCHAIN=local
# Thu, 03 Dec 2026 07:09:38 GMT
ENV GOPATH=/go
# Thu, 03 Dec 2026 07:09:38 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Thu, 03 Dec 2026 07:09:38 GMT
COPY /target/ / # buildkit
# Thu, 03 Dec 2026 07:09:57 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Thu, 03 Dec 2026 07:09:57 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:7e2a264f16d9da2cf2c29cfb971a35bc9c10b3f0d4b549dcc67cdd18cd01a72c`  
		Last Modified: Tue, 24 Nov 2026 03:55:41 GMT  
		Size: 47.9 MB (47895133 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cb165eb7e07c013a4b9d841a7203b137b6a1f04a59aadf7c4ffec67bf25e1168`  
		Last Modified: Fri, 27 Nov 2026 01:32:46 GMT  
		Size: 25.0 MB (24980739 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9d10685237f843acf6b79aac581466b2aa4b9344ab3b4974d5d4902611274f2c`  
		Last Modified: Sun, 29 Nov 2026 14:09:04 GMT  
		Size: 66.7 MB (66711939 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b5694cf033dfb12d744b3faf52c7e4dd43436dd68f1461d96d8823d26454bc45`  
		Last Modified: Mon, 30 Nov 2026 22:53:52 GMT  
		Size: 132.0 MB (131994574 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a5d48f4d57bfc675b1d3cc8628ad1f12f431a76ff0094a8455c890bb337c39cf`  
		Last Modified: Thu, 03 Dec 2026 07:17:21 GMT  
		Size: 105.6 MB (105646655 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:746b3c67ad9f584daaae3d96b3a80ba223540861635700e1cad2ac0577c1a9c1`  
		Last Modified: Thu, 03 Dec 2026 07:17:03 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-20261127-trixie` - unknown; unknown

```console
$ docker pull golang@sha256:377cbb748137501bd91db7fde17164b7a49f062f633523d40f1029aafdf8473f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.9 MB (10893049 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e621e2cbdb53be83d1e413f1fb6680fcbff2e560303ae3fae661255237e63019`

```dockerfile
```

-	Layers:
	-	`sha256:86a142a2c08a56c457be8c70881be5b3dc749582eec965ae040b79d666db6859`  
		Last Modified: Thu, 03 Dec 2026 07:17:06 GMT  
		Size: 10.9 MB (10864307 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6ef97a3ff4e6d82c7e20fe99c354ef49f6a317e7cfd40394252337f74b46fd15`  
		Last Modified: Thu, 03 Dec 2026 07:17:03 GMT  
		Size: 28.7 KB (28742 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-20261127-trixie` - linux; s390x

```console
$ docker pull golang@sha256:3145f9ad03b8841c5d99b12a602592218a5e1489fb6814cb8ec7570c73f66147
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **329.4 MB (329410399 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ceecb019cec042f23506d04693e65b5787eba1aa284e9a546983bdde728fb597`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 04:53:24 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Tue, 24 Nov 2026 05:41:58 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Tue, 01 Dec 2026 18:33:16 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		g++ 		gcc 		libc6-dev 		make 		pkg-config 	; 	dpkgArch="$(dpkg --print-architecture)"; 	if [ "$dpkgArch" = 'arm64' ]; then 		apt-get install -y --no-install-recommends binutils-gold; 	fi; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 01 Dec 2026 18:33:00 GMT
ENV GOTOOLCHAIN=local
# Tue, 01 Dec 2026 18:33:00 GMT
ENV GOPATH=/go
# Tue, 01 Dec 2026 18:33:00 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 01 Dec 2026 18:33:00 GMT
COPY /target/ / # buildkit
# Tue, 01 Dec 2026 18:33:19 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Tue, 01 Dec 2026 18:33:19 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:e99295c5b1d848573a03490220a471f79f26f0d941445a1a1aafd0b9580e414f`  
		Last Modified: Tue, 24 Nov 2026 03:39:40 GMT  
		Size: 49.5 MB (49482692 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ff3f4ce2bcba42a9f49e1dce7fbd9adaa01993b467a604f99739eb8a2c8ef380`  
		Last Modified: Tue, 24 Nov 2026 04:53:37 GMT  
		Size: 26.8 MB (26829608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b882c152e55bcff64f0d4b9871cc103b5a85e1de8b9ff0bc0015cf9263213ba7`  
		Last Modified: Tue, 24 Nov 2026 05:42:22 GMT  
		Size: 68.7 MB (68663169 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e63ba80e76b6c934d63865ff1a740ff09b22cb1cb2eaa617e2361c7a63e35662`  
		Last Modified: Tue, 01 Dec 2026 18:34:04 GMT  
		Size: 76.3 MB (76341729 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3cc59f4b0479ddd1a3f4d4baad4e4076689b0bdac98e5310098f90e4bb19223c`  
		Last Modified: Tue, 01 Dec 2026 18:34:05 GMT  
		Size: 108.1 MB (108093044 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:84b70905901b383f0824094bb61aec3a3e7fa61f24d55799ed171bef4a30bd6c`  
		Last Modified: Tue, 01 Dec 2026 18:34:02 GMT  
		Size: 125.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-20261127-trixie` - unknown; unknown

```console
$ docker pull golang@sha256:bd6608fb21790f29cba82e0488277ed83a6ef1505a9cecc0288ca7b5b3f97b7b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.6 MB (10633770 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bd9a59cecaf7c184581a5778713421a7332396b3db49307064407dfbc1ee55ec`

```dockerfile
```

-	Layers:
	-	`sha256:8baa4320312c46ff0bf3fb4bfd6c330ecc88f5159612c9be51cebf17b3453267`  
		Last Modified: Tue, 01 Dec 2026 18:34:02 GMT  
		Size: 10.6 MB (10605090 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e83f73acb9cdf9a2220ecc5fee4b1c363f77e746134e46c9bb24a9bdf5effff2`  
		Last Modified: Tue, 01 Dec 2026 18:34:02 GMT  
		Size: 28.7 KB (28680 bytes)  
		MIME: application/vnd.in-toto+json
