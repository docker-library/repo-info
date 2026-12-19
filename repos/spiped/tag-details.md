<!-- THIS FILE IS GENERATED VIA './update-remote.sh' -->

# Tags of `spiped`

-	[`spiped:1`](#spiped1)
-	[`spiped:1-alpine`](#spiped1-alpine)
-	[`spiped:1.6`](#spiped16)
-	[`spiped:1.6-alpine`](#spiped16-alpine)
-	[`spiped:1.6.4`](#spiped164)
-	[`spiped:1.6.4-alpine`](#spiped164-alpine)
-	[`spiped:alpine`](#spipedalpine)
-	[`spiped:latest`](#spipedlatest)

## `spiped:1`

```console
$ docker pull spiped@sha256:470413dd48a58c0b969a2f30d68070f3113ece9edb19b3699d64d97b3370b254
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

### `spiped:1` - linux; amd64

```console
$ docker pull spiped@sha256:b82ee89600ea18e4be37e968e310b0c9fa1e448bf571242e5ea8e4e6f99cf5b2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **37.0 MB (36983606 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1f6c34d7658a387577164daf5282d821d89c9a6712e389b1196cbedb105e93cf`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["spiped"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:34:03 GMT
RUN set -x &&	groupadd -r spiped &&	useradd -r -g spiped spiped # buildkit
# Sat, 19 Dec 2026 02:34:05 GMT
RUN export DEBIAN_FRONTEND="noninteractive" &&	set -x &&	apt-get update &&	apt-get install -y libssl3t64 --no-install-recommends &&	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:34:27 GMT
ENV SPIPED_VERSION=1.6.4 SPIPED_DOWNLOAD_SHA256=424fb4d3769d912b04de43d21cc32748cdfd3121c4f1d26d549992a54678e06a
# Sat, 19 Dec 2026 02:34:27 GMT
RUN export DEBIAN_FRONTEND="noninteractive" &&	set -x &&	buildDeps='libssl-dev libc-dev gcc make curl ca-certificates' &&	apt-get update &&	apt-get install -y $buildDeps --no-install-recommends &&	rm -rf /var/lib/apt/lists/* &&	curl -fsSL "https://www.tarsnap.com/spiped/spiped-$SPIPED_VERSION.tgz" -o spiped.tar.gz &&	echo "$SPIPED_DOWNLOAD_SHA256 *spiped.tar.gz" |sha256sum -c - &&	mkdir -p /usr/local/src/spiped &&	tar xzf "spiped.tar.gz" -C /usr/local/src/spiped --strip-components=1 &&	rm "spiped.tar.gz" &&	CC=gcc make -C /usr/local/src/spiped &&	make -C /usr/local/src/spiped install &&	rm -rf /usr/local/src/spiped &&	apt-get purge -y --auto-remove $buildDeps # buildkit
# Sat, 19 Dec 2026 02:34:27 GMT
VOLUME [/spiped]
# Sat, 19 Dec 2026 02:34:28 GMT
WORKDIR /spiped
# Sat, 19 Dec 2026 02:34:28 GMT
COPY *.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:34:28 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:34:28 GMT
CMD ["spiped"]
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d64af4b1eda9354380f2cd80c3f676bb21dad07074b3267c5af4439d96013281`  
		Last Modified: Sat, 19 Dec 2026 02:34:34 GMT  
		Size: 1.1 KB (1106 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:60d1c6ecb639f520a791740df20f6f2e521846db02894b14189b36dd9e49cc89`  
		Last Modified: Sat, 19 Dec 2026 02:34:35 GMT  
		Size: 943.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:535c852636a080bdb6ce7126a42b4ffca1efc8b23d26df23d1a107a8e0d04670`  
		Last Modified: Sat, 19 Dec 2026 02:34:35 GMT  
		Size: 7.1 MB (7051308 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:108fd22775c77efde96de0b1000ab10a7ec801c62e12894ac0baf7c802d068d7`  
		Last Modified: Sat, 19 Dec 2026 02:34:35 GMT  
		Size: 96.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e2173018b388d7454da4c22a319228e37b0cc5100bb35cf27e3f0fecc04232a6`  
		Last Modified: Sat, 19 Dec 2026 02:34:35 GMT  
		Size: 338.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `spiped:1` - unknown; unknown

```console
$ docker pull spiped@sha256:3060b099aaca9d103c9ec167299d8b58a3315b02e83a0df7b08aa64453144276
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3661415 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:241a72cc060f650e6fec6a3e9b3ce824ea74ceba87f45eaf5f089055bd18b5d2`

```dockerfile
```

-	Layers:
	-	`sha256:788105d667208e4acc396e412c997be27ce8f059e8bf7be0afdbcc7673fcdd82`  
		Last Modified: Sat, 19 Dec 2026 02:34:35 GMT  
		Size: 3.6 MB (3646433 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:348f1111007fac5111ae07604e97b1cef2158922882a326507fb17927bfa4fc0`  
		Last Modified: Sat, 19 Dec 2026 02:34:34 GMT  
		Size: 15.0 KB (14982 bytes)  
		MIME: application/vnd.in-toto+json

### `spiped:1` - linux; arm variant v5

```console
$ docker pull spiped@sha256:2d41fcc7a2bc7618d711e4dca5e86b5736cf0bc10188b3725fe84215a28b4c28
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **33.9 MB (33892770 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:79f20e393eea6f4de9f4a47191886f3ef19d59a4ea5ac59a5734ec58b1b6a327`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["spiped"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armel' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:39:37 GMT
RUN set -x &&	groupadd -r spiped &&	useradd -r -g spiped spiped # buildkit
# Sat, 19 Dec 2026 02:39:42 GMT
RUN export DEBIAN_FRONTEND="noninteractive" &&	set -x &&	apt-get update &&	apt-get install -y libssl3t64 --no-install-recommends &&	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:40:10 GMT
ENV SPIPED_VERSION=1.6.4 SPIPED_DOWNLOAD_SHA256=424fb4d3769d912b04de43d21cc32748cdfd3121c4f1d26d549992a54678e06a
# Sat, 19 Dec 2026 02:40:10 GMT
RUN export DEBIAN_FRONTEND="noninteractive" &&	set -x &&	buildDeps='libssl-dev libc-dev gcc make curl ca-certificates' &&	apt-get update &&	apt-get install -y $buildDeps --no-install-recommends &&	rm -rf /var/lib/apt/lists/* &&	curl -fsSL "https://www.tarsnap.com/spiped/spiped-$SPIPED_VERSION.tgz" -o spiped.tar.gz &&	echo "$SPIPED_DOWNLOAD_SHA256 *spiped.tar.gz" |sha256sum -c - &&	mkdir -p /usr/local/src/spiped &&	tar xzf "spiped.tar.gz" -C /usr/local/src/spiped --strip-components=1 &&	rm "spiped.tar.gz" &&	CC=gcc make -C /usr/local/src/spiped &&	make -C /usr/local/src/spiped install &&	rm -rf /usr/local/src/spiped &&	apt-get purge -y --auto-remove $buildDeps # buildkit
# Sat, 19 Dec 2026 02:40:10 GMT
VOLUME [/spiped]
# Sat, 19 Dec 2026 02:40:10 GMT
WORKDIR /spiped
# Sat, 19 Dec 2026 02:40:10 GMT
COPY *.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:40:10 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:40:10 GMT
CMD ["spiped"]
```

-	Layers:
	-	`sha256:3d0dabce55fb6fcd7ffd88ac78361d9c054eb1f9df99ca2b138f247463822874`  
		Last Modified: Sat, 19 Dec 2026 01:14:59 GMT  
		Size: 28.1 MB (28096397 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3cccee71722e97f947792d1acac84c3521e5ec3193ee2ab5a16c6d7a83b0e270`  
		Last Modified: Sat, 19 Dec 2026 02:40:17 GMT  
		Size: 1.1 KB (1107 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f230aa040de3e1efdb10d7cf27d87f70c34f76abf841f12ed97a8ba64a44f3b3`  
		Last Modified: Sat, 19 Dec 2026 02:40:17 GMT  
		Size: 943.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:039091eb5c4c9f25749b2e9824f0e0257d618a238a0a96b452a263d647be487b`  
		Last Modified: Sat, 19 Dec 2026 02:40:18 GMT  
		Size: 5.8 MB (5793889 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:825be0f48c6ebcfe7680755aaf8e359391ab4bb0059801204da8a4466a01170b`  
		Last Modified: Sat, 19 Dec 2026 02:40:17 GMT  
		Size: 96.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fff4acf7d6ec24b30ed9e94e8b252d621ade8c850ea4e86ddbc92475102efb2e`  
		Last Modified: Sat, 19 Dec 2026 02:40:18 GMT  
		Size: 338.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `spiped:1` - unknown; unknown

```console
$ docker pull spiped@sha256:b5948177eb51a0ec11845a36f1ab3bc9b4c49d285ed95799f4380aa3294d6147
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3655976 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7b15947e1b50be1cc75f07d3e2c5d4e8d4c9936d0fe9fa15fb7ac799a1472379`

```dockerfile
```

-	Layers:
	-	`sha256:6a2f68db9c6a3f5d8a1c51d704e8f260b7e445d2e5541ae2455bd0dee1eb6dd6`  
		Last Modified: Sat, 19 Dec 2026 02:40:18 GMT  
		Size: 3.6 MB (3640889 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:835603cd1c93a91e7402c92b6f2569db3652270bb60180371fb7938ca9568f41`  
		Last Modified: Sat, 19 Dec 2026 02:40:17 GMT  
		Size: 15.1 KB (15087 bytes)  
		MIME: application/vnd.in-toto+json

### `spiped:1` - linux; arm variant v7

```console
$ docker pull spiped@sha256:6fd0acf5c1e872b8fa64e115b8061bab493a6e82e3d33e65c58db920f9786256
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **31.9 MB (31939931 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a963aaaa409eea596dc4ea7c31e8583107bfa4af2743c6d4a4b9efd53694f1c6`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["spiped"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:18:25 GMT
RUN set -x &&	groupadd -r spiped &&	useradd -r -g spiped spiped # buildkit
# Sat, 19 Dec 2026 03:18:28 GMT
RUN export DEBIAN_FRONTEND="noninteractive" &&	set -x &&	apt-get update &&	apt-get install -y libssl3t64 --no-install-recommends &&	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:18:50 GMT
ENV SPIPED_VERSION=1.6.4 SPIPED_DOWNLOAD_SHA256=424fb4d3769d912b04de43d21cc32748cdfd3121c4f1d26d549992a54678e06a
# Sat, 19 Dec 2026 03:18:50 GMT
RUN export DEBIAN_FRONTEND="noninteractive" &&	set -x &&	buildDeps='libssl-dev libc-dev gcc make curl ca-certificates' &&	apt-get update &&	apt-get install -y $buildDeps --no-install-recommends &&	rm -rf /var/lib/apt/lists/* &&	curl -fsSL "https://www.tarsnap.com/spiped/spiped-$SPIPED_VERSION.tgz" -o spiped.tar.gz &&	echo "$SPIPED_DOWNLOAD_SHA256 *spiped.tar.gz" |sha256sum -c - &&	mkdir -p /usr/local/src/spiped &&	tar xzf "spiped.tar.gz" -C /usr/local/src/spiped --strip-components=1 &&	rm "spiped.tar.gz" &&	CC=gcc make -C /usr/local/src/spiped &&	make -C /usr/local/src/spiped install &&	rm -rf /usr/local/src/spiped &&	apt-get purge -y --auto-remove $buildDeps # buildkit
# Sat, 19 Dec 2026 03:18:50 GMT
VOLUME [/spiped]
# Sat, 19 Dec 2026 03:18:50 GMT
WORKDIR /spiped
# Sat, 19 Dec 2026 03:18:50 GMT
COPY *.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 03:18:50 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 03:18:50 GMT
CMD ["spiped"]
```

-	Layers:
	-	`sha256:67ddc0e63a62f9370b2107407107cd4b1bc90be9db4d27a74cd0283f1beac1d2`  
		Last Modified: Sat, 19 Dec 2026 01:15:40 GMT  
		Size: 26.3 MB (26348740 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7df85919eb702f9ec5efd8535bf5d60d7acccefcd4515892490eb7bcbdfade93`  
		Last Modified: Sat, 19 Dec 2026 03:18:57 GMT  
		Size: 1.1 KB (1105 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9851383995f6f1acbb57744d99f41996fc0d24c8e137d39122379a47540e5909`  
		Last Modified: Sat, 19 Dec 2026 03:18:57 GMT  
		Size: 941.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ad13c24fd4c45cc4a9047a227dcb044d64d0fd4f1da48d60d86a7be9e5e80072`  
		Last Modified: Sat, 19 Dec 2026 03:18:57 GMT  
		Size: 5.6 MB (5588713 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:14a8b425fca64be6df84b96559a31358f996d54f3403e39ee4c6b105b49ecae4`  
		Last Modified: Sat, 19 Dec 2026 03:18:57 GMT  
		Size: 96.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e84d0867a831a3cdcc883bb16213df6bf1ef4a53eb8fb802ce913a060b901306`  
		Last Modified: Sat, 19 Dec 2026 03:18:58 GMT  
		Size: 336.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `spiped:1` - unknown; unknown

```console
$ docker pull spiped@sha256:4e530ed1423146ccc974d6ae477dbd4e098b4116f9a0be32b66edbfb5751dda2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3653638 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:55c3da541fc28487bee1b2105eb67a3e4cd3ea5c42c3a53f4d11220ae8bee260`

```dockerfile
```

-	Layers:
	-	`sha256:83b1694f8de36dd7ce7fc72a88355717d89501a36da78cd1aa9c43f196429b88`  
		Last Modified: Sat, 19 Dec 2026 03:18:57 GMT  
		Size: 3.6 MB (3638551 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:11c496f6c0e4917f3e1dbdd92a4e97c36e02c3b753cc030694a8e784f3746361`  
		Last Modified: Sat, 19 Dec 2026 03:18:57 GMT  
		Size: 15.1 KB (15087 bytes)  
		MIME: application/vnd.in-toto+json

### `spiped:1` - linux; arm64 variant v8

```console
$ docker pull spiped@sha256:a2c5596f032383c56312a654a66097d599b7cee5152f8f4a107c8cdf786ab4ec
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **36.5 MB (36525969 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6453bc0bfb8b3fd30388c16849aafeabb7f1b05bd34095e91d256dd06cc3551d`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["spiped"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:38:09 GMT
RUN set -x &&	groupadd -r spiped &&	useradd -r -g spiped spiped # buildkit
# Sat, 19 Dec 2026 02:38:11 GMT
RUN export DEBIAN_FRONTEND="noninteractive" &&	set -x &&	apt-get update &&	apt-get install -y libssl3t64 --no-install-recommends &&	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:38:34 GMT
ENV SPIPED_VERSION=1.6.4 SPIPED_DOWNLOAD_SHA256=424fb4d3769d912b04de43d21cc32748cdfd3121c4f1d26d549992a54678e06a
# Sat, 19 Dec 2026 02:38:34 GMT
RUN export DEBIAN_FRONTEND="noninteractive" &&	set -x &&	buildDeps='libssl-dev libc-dev gcc make curl ca-certificates' &&	apt-get update &&	apt-get install -y $buildDeps --no-install-recommends &&	rm -rf /var/lib/apt/lists/* &&	curl -fsSL "https://www.tarsnap.com/spiped/spiped-$SPIPED_VERSION.tgz" -o spiped.tar.gz &&	echo "$SPIPED_DOWNLOAD_SHA256 *spiped.tar.gz" |sha256sum -c - &&	mkdir -p /usr/local/src/spiped &&	tar xzf "spiped.tar.gz" -C /usr/local/src/spiped --strip-components=1 &&	rm "spiped.tar.gz" &&	CC=gcc make -C /usr/local/src/spiped &&	make -C /usr/local/src/spiped install &&	rm -rf /usr/local/src/spiped &&	apt-get purge -y --auto-remove $buildDeps # buildkit
# Sat, 19 Dec 2026 02:38:34 GMT
VOLUME [/spiped]
# Sat, 19 Dec 2026 02:38:34 GMT
WORKDIR /spiped
# Sat, 19 Dec 2026 02:38:34 GMT
COPY *.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:38:34 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:38:34 GMT
CMD ["spiped"]
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cd2f377419e4927d3d38ecd3053d254be2f1f3c19d08c18e160a7cc904eeb1e4`  
		Last Modified: Sat, 19 Dec 2026 02:38:41 GMT  
		Size: 1.1 KB (1107 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c56a2c87fc83dca2efa109e6916a7b481749945e708fb641cac7b68ca5cabdc0`  
		Last Modified: Sat, 19 Dec 2026 02:38:41 GMT  
		Size: 942.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6ae2c113cc4b7ada62f7184d106e21271470d3e0b4bf06fc465417ee91670ec5`  
		Last Modified: Sat, 19 Dec 2026 02:38:41 GMT  
		Size: 6.2 MB (6239195 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e085508458157622a47d35a48dd180c7a53961cc6ef5b80c9411e4d4def0b825`  
		Last Modified: Sat, 19 Dec 2026 02:38:41 GMT  
		Size: 96.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:11d4edd485018b655a1b8e3ab5d49b735f53953b1ac0cbf276778f30d075f38c`  
		Last Modified: Sat, 19 Dec 2026 02:38:42 GMT  
		Size: 338.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `spiped:1` - unknown; unknown

```console
$ docker pull spiped@sha256:efe9ec231e5b41d5785cfbe6b2f2017f8c0225a542d8af52fc93413aee980f67
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3656643 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:371017bb3977cc449f39a97ac64e5b6ce305c72bdab33f5c6ac65c9eb42b05a3`

```dockerfile
```

-	Layers:
	-	`sha256:cbee3fa9e6f562ed787d5e6ad162e6ec69a79d5c62ea9b59220b69604318eea7`  
		Last Modified: Sat, 19 Dec 2026 02:38:41 GMT  
		Size: 3.6 MB (3641527 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2ad17b79d9ff085f040e44976fa1edbb9e70da75d70f068960c62b27ed085f52`  
		Last Modified: Sat, 19 Dec 2026 02:38:41 GMT  
		Size: 15.1 KB (15116 bytes)  
		MIME: application/vnd.in-toto+json

### `spiped:1` - linux; 386

```console
$ docker pull spiped@sha256:16a06c0b08f793f9c84e5fe3e2c7e3d10b98574a2a034c85917589390e2b8391
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **37.9 MB (37894240 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c6893668f31a202e75733ed05a9d39396f4c9c6db0bff97bae399412a3c3e73e`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["spiped"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:42:56 GMT
RUN set -x &&	groupadd -r spiped &&	useradd -r -g spiped spiped # buildkit
# Sat, 19 Dec 2026 02:42:59 GMT
RUN export DEBIAN_FRONTEND="noninteractive" &&	set -x &&	apt-get update &&	apt-get install -y libssl3t64 --no-install-recommends &&	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:43:25 GMT
ENV SPIPED_VERSION=1.6.4 SPIPED_DOWNLOAD_SHA256=424fb4d3769d912b04de43d21cc32748cdfd3121c4f1d26d549992a54678e06a
# Sat, 19 Dec 2026 02:43:25 GMT
RUN export DEBIAN_FRONTEND="noninteractive" &&	set -x &&	buildDeps='libssl-dev libc-dev gcc make curl ca-certificates' &&	apt-get update &&	apt-get install -y $buildDeps --no-install-recommends &&	rm -rf /var/lib/apt/lists/* &&	curl -fsSL "https://www.tarsnap.com/spiped/spiped-$SPIPED_VERSION.tgz" -o spiped.tar.gz &&	echo "$SPIPED_DOWNLOAD_SHA256 *spiped.tar.gz" |sha256sum -c - &&	mkdir -p /usr/local/src/spiped &&	tar xzf "spiped.tar.gz" -C /usr/local/src/spiped --strip-components=1 &&	rm "spiped.tar.gz" &&	CC=gcc make -C /usr/local/src/spiped &&	make -C /usr/local/src/spiped install &&	rm -rf /usr/local/src/spiped &&	apt-get purge -y --auto-remove $buildDeps # buildkit
# Sat, 19 Dec 2026 02:43:25 GMT
VOLUME [/spiped]
# Sat, 19 Dec 2026 02:43:25 GMT
WORKDIR /spiped
# Sat, 19 Dec 2026 02:43:25 GMT
COPY *.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:43:25 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:43:25 GMT
CMD ["spiped"]
```

-	Layers:
	-	`sha256:fa3b425bceec8c30f26c22d8a5db7c56ee56338a3482a586601cac5c53df26c6`  
		Last Modified: Sat, 19 Dec 2026 01:16:48 GMT  
		Size: 31.4 MB (31445065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:711928e4005e04df2d08e86e98acbcd9e1ffa7a296756a7c228811448dcaa439`  
		Last Modified: Sat, 19 Dec 2026 02:43:31 GMT  
		Size: 1.1 KB (1104 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2471540bab008833cb5311839989b73ca3cb15ffc8a665d2e8a8666e4d0c7848`  
		Last Modified: Sat, 19 Dec 2026 02:43:31 GMT  
		Size: 945.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a533c42106c01bbf6f3daf62c11831ab2b856899dc02d6b9b016dc0d464352de`  
		Last Modified: Sat, 19 Dec 2026 02:43:32 GMT  
		Size: 6.4 MB (6446691 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:485f2b8a91f6f94388269f5d2ac52a1d5d1a8b39cd22f0689edc801cb0a7735c`  
		Last Modified: Sat, 19 Dec 2026 02:43:31 GMT  
		Size: 96.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a16059a7a130b159745fed5ff71e22f5d5f35f28d6b715e29c47b77ad524bfb1`  
		Last Modified: Sat, 19 Dec 2026 02:43:32 GMT  
		Size: 339.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `spiped:1` - unknown; unknown

```console
$ docker pull spiped@sha256:99e20d8a1a91014abb8e3216a3da324fb2ee2447834c214f10668e2e9260fa65
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3655422 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6c149ad707844c04c37b860e3c2110b9c69798f36d37019b580537b483b75472`

```dockerfile
```

-	Layers:
	-	`sha256:7bc0ad969d5dd0d91adf52827a27eee542c3303f0585b9efe2d0e57bab2f77d8`  
		Last Modified: Sat, 19 Dec 2026 02:43:31 GMT  
		Size: 3.6 MB (3640476 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:cb10d4452e4a361da2d1bf5dba4c46dfd0b3a2c43c0634dc8ee118b7f80cf6f8`  
		Last Modified: Sat, 19 Dec 2026 02:43:31 GMT  
		Size: 14.9 KB (14946 bytes)  
		MIME: application/vnd.in-toto+json

### `spiped:1` - linux; ppc64le

```console
$ docker pull spiped@sha256:0907bc295ca4c601ff22fe7a4a9ebe4ba1e67b78078103f7e8b5bba0f1599e8c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **40.6 MB (40589681 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:62839e2abbee63d37e6acda6ffd291b5aba054c27da0826d5a5fb3f928794e5d`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["spiped"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 10:13:24 GMT
RUN set -x &&	groupadd -r spiped &&	useradd -r -g spiped spiped # buildkit
# Sat, 19 Dec 2026 10:13:29 GMT
RUN export DEBIAN_FRONTEND="noninteractive" &&	set -x &&	apt-get update &&	apt-get install -y libssl3t64 --no-install-recommends &&	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 10:14:15 GMT
ENV SPIPED_VERSION=1.6.4 SPIPED_DOWNLOAD_SHA256=424fb4d3769d912b04de43d21cc32748cdfd3121c4f1d26d549992a54678e06a
# Sat, 19 Dec 2026 10:14:15 GMT
RUN export DEBIAN_FRONTEND="noninteractive" &&	set -x &&	buildDeps='libssl-dev libc-dev gcc make curl ca-certificates' &&	apt-get update &&	apt-get install -y $buildDeps --no-install-recommends &&	rm -rf /var/lib/apt/lists/* &&	curl -fsSL "https://www.tarsnap.com/spiped/spiped-$SPIPED_VERSION.tgz" -o spiped.tar.gz &&	echo "$SPIPED_DOWNLOAD_SHA256 *spiped.tar.gz" |sha256sum -c - &&	mkdir -p /usr/local/src/spiped &&	tar xzf "spiped.tar.gz" -C /usr/local/src/spiped --strip-components=1 &&	rm "spiped.tar.gz" &&	CC=gcc make -C /usr/local/src/spiped &&	make -C /usr/local/src/spiped install &&	rm -rf /usr/local/src/spiped &&	apt-get purge -y --auto-remove $buildDeps # buildkit
# Sat, 19 Dec 2026 10:14:15 GMT
VOLUME [/spiped]
# Sat, 19 Dec 2026 10:14:15 GMT
WORKDIR /spiped
# Sat, 19 Dec 2026 10:14:16 GMT
COPY *.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 10:14:16 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 10:14:16 GMT
CMD ["spiped"]
```

-	Layers:
	-	`sha256:a00ffc9f1441bd3e97b65fb4fe3c14a6963af981adf5b5b920791a131eb2384a`  
		Last Modified: Sat, 19 Dec 2026 01:18:24 GMT  
		Size: 33.7 MB (33738339 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2ecc4859f72fe914c5aec6ffbfd354640bbf8b4289bf0bfeeaeebe73117290bf`  
		Last Modified: Sat, 19 Dec 2026 10:14:31 GMT  
		Size: 1.1 KB (1106 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f186e59500f36fb2e087d5b009776109815f6db2075bd837af4a6d376a0d99f`  
		Last Modified: Sat, 19 Dec 2026 10:14:30 GMT  
		Size: 948.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fe511be2ed65b9018a5e1836b99bebc739919d45cef83b12df740f49bac32674`  
		Last Modified: Sat, 19 Dec 2026 10:14:31 GMT  
		Size: 6.8 MB (6848853 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:54e26768764dbdfdf8a53ef0e71b74cb954041f7f52791630f6a7886840455be`  
		Last Modified: Sat, 19 Dec 2026 10:14:31 GMT  
		Size: 96.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0dd2d8b9769c629aa1b20249ed5eb43a24555d5a53b40c3ceeb463a9b165cdbf`  
		Last Modified: Sat, 19 Dec 2026 10:14:32 GMT  
		Size: 339.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `spiped:1` - unknown; unknown

```console
$ docker pull spiped@sha256:b639eef31958eaef3d026ffe2410585abe946bd5241c39edd39f05ab4431e3c3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3657372 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dcbfb7436c28cf2d14a40106dfe0c4c0a035fb1e19f94554f114ec19a076f638`

```dockerfile
```

-	Layers:
	-	`sha256:616d318ec0940a24b41a308cd9f184052190b7b9a955909a30e14ecfabb4ee39`  
		Last Modified: Sat, 19 Dec 2026 10:14:31 GMT  
		Size: 3.6 MB (3642343 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:caf981268d692f6525c10356cefe41d234182d5cb7e1cf49b9656ee740774916`  
		Last Modified: Sat, 19 Dec 2026 10:14:30 GMT  
		Size: 15.0 KB (15029 bytes)  
		MIME: application/vnd.in-toto+json

### `spiped:1` - linux; riscv64

```console
$ docker pull spiped@sha256:1b534d57c908b807dae556817abfb6024c5b9ee05948c55139e7d00fbc772c4a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **37.7 MB (37686119 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b9d59be3d80a4aed1d1e80e547878479419bed73217137dadf3ac63eeb05eda3`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["spiped"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'trixie' '@1795392000'
# Thu, 26 Nov 2026 23:55:19 GMT
RUN set -x &&	groupadd -r spiped &&	useradd -r -g spiped spiped # buildkit
# Thu, 26 Nov 2026 23:55:54 GMT
RUN export DEBIAN_FRONTEND="noninteractive" &&	set -x &&	apt-get update &&	apt-get install -y libssl3t64 --no-install-recommends &&	rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 26 Nov 2026 23:59:07 GMT
ENV SPIPED_VERSION=1.6.4 SPIPED_DOWNLOAD_SHA256=424fb4d3769d912b04de43d21cc32748cdfd3121c4f1d26d549992a54678e06a
# Thu, 26 Nov 2026 23:59:07 GMT
RUN export DEBIAN_FRONTEND="noninteractive" &&	set -x &&	buildDeps='libssl-dev libc-dev gcc make curl ca-certificates' &&	apt-get update &&	apt-get install -y $buildDeps --no-install-recommends &&	rm -rf /var/lib/apt/lists/* &&	curl -fsSL "https://www.tarsnap.com/spiped/spiped-$SPIPED_VERSION.tgz" -o spiped.tar.gz &&	echo "$SPIPED_DOWNLOAD_SHA256 *spiped.tar.gz" |sha256sum -c - &&	mkdir -p /usr/local/src/spiped &&	tar xzf "spiped.tar.gz" -C /usr/local/src/spiped --strip-components=1 &&	rm "spiped.tar.gz" &&	CC=gcc make -C /usr/local/src/spiped &&	make -C /usr/local/src/spiped install &&	rm -rf /usr/local/src/spiped &&	apt-get purge -y --auto-remove $buildDeps # buildkit
# Thu, 26 Nov 2026 23:59:07 GMT
VOLUME [/spiped]
# Thu, 26 Nov 2026 23:59:07 GMT
WORKDIR /spiped
# Thu, 26 Nov 2026 23:59:07 GMT
COPY *.sh /usr/local/bin/ # buildkit
# Thu, 26 Nov 2026 23:59:07 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 26 Nov 2026 23:59:07 GMT
CMD ["spiped"]
```

-	Layers:
	-	`sha256:b07b5cc48f273ac97ec9a206cde2c52bcddea72c7c92bb45fdccce25449d7ee7`  
		Last Modified: Tue, 24 Nov 2026 03:57:16 GMT  
		Size: 28.3 MB (28333648 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ab0eaa67362247ed839a5c46547bcc3e8ed73ec9562a37de981ad096fa903b19`  
		Last Modified: Fri, 27 Nov 2026 00:00:22 GMT  
		Size: 1.1 KB (1104 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8e69bbdaecd822d83f57cc97e0fdcb6ea9e17a3df8d58aa25cc1f5b9b24c359a`  
		Last Modified: Fri, 27 Nov 2026 00:00:23 GMT  
		Size: 824.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:763e467ce11a86a91c9714bf6a237d6e0fc8f1a0deb244b8168c93b0e3abd285`  
		Last Modified: Fri, 27 Nov 2026 00:00:24 GMT  
		Size: 9.4 MB (9350109 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:709e1f6e8bcead6e728b1db06e90b802b409740422bd996f00a5f0746c96a7a9`  
		Last Modified: Fri, 27 Nov 2026 00:00:22 GMT  
		Size: 96.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:55b01397df808d48e34d706fb79b7b76cd42c09387945ba5562757f55da1b6b4`  
		Last Modified: Fri, 27 Nov 2026 00:00:23 GMT  
		Size: 338.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `spiped:1` - unknown; unknown

```console
$ docker pull spiped@sha256:137e0b06f912f6e7517ae362b214ac4ee04a49d5b14c81feabacb4f4d3332818
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.6 MB (3635249 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a2759d769a21219b3569e2e15149cfbb29d395465c53971448ac375b9cb258d7`

```dockerfile
```

-	Layers:
	-	`sha256:e286a2ebfa6167c89237296f0d8f8e315c57439bef231c4b17b095c143196029`  
		Last Modified: Fri, 27 Nov 2026 00:00:23 GMT  
		Size: 3.6 MB (3620219 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:42578de6a249a0a65175a334b2ee061a267d377806ae915c424b84f59cfeb2a2`  
		Last Modified: Fri, 27 Nov 2026 00:00:23 GMT  
		Size: 15.0 KB (15030 bytes)  
		MIME: application/vnd.in-toto+json

### `spiped:1` - linux; s390x

```console
$ docker pull spiped@sha256:ce900f9f72fcd797f4bfe284fc5a250050f44e98e5a0ef5d971dafbf931e97db
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **36.1 MB (36123574 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:848c24b506d2663c0820a30acd0f67888e17b6dce75854aac2a6f621eed18670`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["spiped"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:20:02 GMT
RUN set -x &&	groupadd -r spiped &&	useradd -r -g spiped spiped # buildkit
# Sat, 19 Dec 2026 03:20:05 GMT
RUN export DEBIAN_FRONTEND="noninteractive" &&	set -x &&	apt-get update &&	apt-get install -y libssl3t64 --no-install-recommends &&	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:20:32 GMT
ENV SPIPED_VERSION=1.6.4 SPIPED_DOWNLOAD_SHA256=424fb4d3769d912b04de43d21cc32748cdfd3121c4f1d26d549992a54678e06a
# Sat, 19 Dec 2026 03:20:32 GMT
RUN export DEBIAN_FRONTEND="noninteractive" &&	set -x &&	buildDeps='libssl-dev libc-dev gcc make curl ca-certificates' &&	apt-get update &&	apt-get install -y $buildDeps --no-install-recommends &&	rm -rf /var/lib/apt/lists/* &&	curl -fsSL "https://www.tarsnap.com/spiped/spiped-$SPIPED_VERSION.tgz" -o spiped.tar.gz &&	echo "$SPIPED_DOWNLOAD_SHA256 *spiped.tar.gz" |sha256sum -c - &&	mkdir -p /usr/local/src/spiped &&	tar xzf "spiped.tar.gz" -C /usr/local/src/spiped --strip-components=1 &&	rm "spiped.tar.gz" &&	CC=gcc make -C /usr/local/src/spiped &&	make -C /usr/local/src/spiped install &&	rm -rf /usr/local/src/spiped &&	apt-get purge -y --auto-remove $buildDeps # buildkit
# Sat, 19 Dec 2026 03:20:32 GMT
VOLUME [/spiped]
# Sat, 19 Dec 2026 03:20:32 GMT
WORKDIR /spiped
# Sat, 19 Dec 2026 03:20:32 GMT
COPY *.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 03:20:32 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 03:20:32 GMT
CMD ["spiped"]
```

-	Layers:
	-	`sha256:f125d8b13baf3a55a16153639c3289f9c3c054b56d62c9ffad887c39f55b6ce5`  
		Last Modified: Sat, 19 Dec 2026 01:16:26 GMT  
		Size: 30.0 MB (29994235 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:53875bc9c10c61e994b957639ee10e605276672b98055e81c409d1c64abea019`  
		Last Modified: Sat, 19 Dec 2026 03:20:46 GMT  
		Size: 1.1 KB (1110 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d4987b694149d29d415d44fc8dcd8c5bca50bb662ea5c770fa915c7092aec62e`  
		Last Modified: Sat, 19 Dec 2026 03:20:46 GMT  
		Size: 948.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a6acf74a526859735c4e4b4e91c84c882194591f90e4d14df73bd56c167e4b9d`  
		Last Modified: Sat, 19 Dec 2026 03:20:46 GMT  
		Size: 6.1 MB (6126853 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b0910bd69e73bb2e4db1f7c1827b3c6df68cbd2088601d8c200cced5525820e1`  
		Last Modified: Sat, 19 Dec 2026 03:20:46 GMT  
		Size: 93.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:56718d5bed0941766d5781268a22a7968d43190a4bb5c106d00b69c1e24e42cf`  
		Last Modified: Sat, 19 Dec 2026 03:20:46 GMT  
		Size: 335.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `spiped:1` - unknown; unknown

```console
$ docker pull spiped@sha256:a03c29ba80fd79189d5ffbb0639da6312652068bf76d8ce4f26ec5ff6027ea62
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3653776 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:95d6b7da3e4f2b305526716265dd33493998e34360cb4658de96b3355b011c6a`

```dockerfile
```

-	Layers:
	-	`sha256:0192104c951980767a2bf27e1a3497351d867af8d7c463fe8a0162f5c5914ba6`  
		Last Modified: Sat, 19 Dec 2026 03:20:46 GMT  
		Size: 3.6 MB (3638795 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:cadf57e181438f0a588bbb935a51dc4859f4c875efecaa6aaf7c37ca72b7439e`  
		Last Modified: Sat, 19 Dec 2026 03:20:46 GMT  
		Size: 15.0 KB (14981 bytes)  
		MIME: application/vnd.in-toto+json

## `spiped:1-alpine`

```console
$ docker pull spiped@sha256:7acba2c58083cf5246e055818bd95932bb6a26851e0123543a3c4b9681a07061
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 16
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v6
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

### `spiped:1-alpine` - linux; amd64

```console
$ docker pull spiped@sha256:c8814ead20dd0135d43845bdb606434de17dd4d8394a77db82f8cd1419bbf4de
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.0 MB (3974747 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:017cf7a2498139d32c92843ec0042267d9ed0f5b9be74a16bd1e73a9d88f0d0b`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["spiped"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:28 GMT
ADD alpine-minirootfs-3.24.4-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:28 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 19:11:09 GMT
RUN set -x &&	addgroup -S spiped &&	adduser -S -G spiped spiped # buildkit
# Thu, 05 Nov 2026 19:11:10 GMT
RUN apk add --no-cache libssl3 # buildkit
# Thu, 05 Nov 2026 19:11:20 GMT
ENV SPIPED_VERSION=1.6.4 SPIPED_DOWNLOAD_SHA256=424fb4d3769d912b04de43d21cc32748cdfd3121c4f1d26d549992a54678e06a
# Thu, 05 Nov 2026 19:11:20 GMT
RUN set -x &&	apk add --no-cache --virtual .build-deps 		curl 		gcc 		make 		musl-dev 		openssl-dev 		tar &&	curl -fsSL "https://www.tarsnap.com/spiped/spiped-$SPIPED_VERSION.tgz" -o spiped.tar.gz &&	echo "$SPIPED_DOWNLOAD_SHA256 *spiped.tar.gz" |sha256sum -c - &&	mkdir -p /usr/local/src/spiped &&	tar xzf "spiped.tar.gz" -C /usr/local/src/spiped --strip-components=1 &&	rm "spiped.tar.gz" &&	CC=gcc make -C /usr/local/src/spiped &&	make -C /usr/local/src/spiped install &&	rm -rf /usr/local/src/spiped &&	apk del --no-network .build-deps # buildkit
# Thu, 05 Nov 2026 19:11:20 GMT
VOLUME [/spiped]
# Thu, 05 Nov 2026 19:11:20 GMT
WORKDIR /spiped
# Thu, 05 Nov 2026 19:11:20 GMT
COPY *.sh /usr/local/bin/ # buildkit
# Thu, 05 Nov 2026 19:11:20 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 05 Nov 2026 19:11:20 GMT
CMD ["spiped"]
```

-	Layers:
	-	`sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17`  
		Last Modified: Thu, 05 Nov 2026 18:00:35 GMT  
		Size: 3.9 MB (3853673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3acd53230c52bec943981247a905df07d70dc469b82dac9bf38a418fef554944`  
		Last Modified: Thu, 05 Nov 2026 19:11:25 GMT  
		Size: 948.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fdbf9f86182e7ab01acb625bac991d1a7f4384ac5ca4fec81b3e099b8d867320`  
		Last Modified: Thu, 05 Nov 2026 19:11:25 GMT  
		Size: 8.8 KB (8813 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b52b53a35477527b1abac84987377e2f7b4a61a0b1a1234078e4ee114e2cd347`  
		Last Modified: Thu, 05 Nov 2026 19:11:25 GMT  
		Size: 110.9 KB (110880 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f254df10c93c764806260eea3e3e599d2078b1f26b31ab7ad3544ee5ce5e8506`  
		Last Modified: Thu, 05 Nov 2026 19:11:25 GMT  
		Size: 96.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5717d2606e46632e930687a1018927c12250db01ee27fe066803833c7e15ccea`  
		Last Modified: Thu, 05 Nov 2026 19:11:26 GMT  
		Size: 337.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `spiped:1-alpine` - unknown; unknown

```console
$ docker pull spiped@sha256:ba58f5dc970b3cfd128f4e3bdb45898784da729523674112c24de415b7de4bdd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **95.2 KB (95167 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c83bb2ce7201d9ed10437f997b4d90bf1f461199a89778928579e27de14caaf6`

```dockerfile
```

-	Layers:
	-	`sha256:fa86b9d5aee07aba15b79553b8ab7d4ed67320708d0f325c1cade2cdf66af211`  
		Last Modified: Thu, 05 Nov 2026 19:11:25 GMT  
		Size: 80.9 KB (80909 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:08b71a8ff2d7c76f094fc79a8a6edfd6d25700299c758df034a23387a14d0197`  
		Last Modified: Thu, 05 Nov 2026 19:11:25 GMT  
		Size: 14.3 KB (14258 bytes)  
		MIME: application/vnd.in-toto+json

### `spiped:1-alpine` - linux; arm variant v6

```console
$ docker pull spiped@sha256:70db8d86b05ec26142aa3d3d8961a775de77f3a621bc1e9298556a107ca23484
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3660502 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2602118fa9da33230ea21f6ef767c71561dd78ec70bba98ca802aa3edc91c737`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["spiped"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:33 GMT
ADD alpine-minirootfs-3.24.4-armhf.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:33 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 18:48:48 GMT
RUN set -x &&	addgroup -S spiped &&	adduser -S -G spiped spiped # buildkit
# Thu, 05 Nov 2026 18:48:48 GMT
RUN apk add --no-cache libssl3 # buildkit
# Thu, 05 Nov 2026 18:48:58 GMT
ENV SPIPED_VERSION=1.6.4 SPIPED_DOWNLOAD_SHA256=424fb4d3769d912b04de43d21cc32748cdfd3121c4f1d26d549992a54678e06a
# Thu, 05 Nov 2026 18:48:58 GMT
RUN set -x &&	apk add --no-cache --virtual .build-deps 		curl 		gcc 		make 		musl-dev 		openssl-dev 		tar &&	curl -fsSL "https://www.tarsnap.com/spiped/spiped-$SPIPED_VERSION.tgz" -o spiped.tar.gz &&	echo "$SPIPED_DOWNLOAD_SHA256 *spiped.tar.gz" |sha256sum -c - &&	mkdir -p /usr/local/src/spiped &&	tar xzf "spiped.tar.gz" -C /usr/local/src/spiped --strip-components=1 &&	rm "spiped.tar.gz" &&	CC=gcc make -C /usr/local/src/spiped &&	make -C /usr/local/src/spiped install &&	rm -rf /usr/local/src/spiped &&	apk del --no-network .build-deps # buildkit
# Thu, 05 Nov 2026 18:48:58 GMT
VOLUME [/spiped]
# Thu, 05 Nov 2026 18:48:58 GMT
WORKDIR /spiped
# Thu, 05 Nov 2026 18:48:58 GMT
COPY *.sh /usr/local/bin/ # buildkit
# Thu, 05 Nov 2026 18:48:58 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 05 Nov 2026 18:48:58 GMT
CMD ["spiped"]
```

-	Layers:
	-	`sha256:bbbd9a2247710d6d877faf0dc146019901aef9271f5acb2dfc6fd59a9f3d0916`  
		Last Modified: Thu, 05 Nov 2026 18:00:37 GMT  
		Size: 3.6 MB (3558401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:25ca1a2659556803f6a1f6ac7d6023ca9f508e3d7125c7b01c95946924b2ed51`  
		Last Modified: Thu, 05 Nov 2026 18:49:02 GMT  
		Size: 950.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:37684309d1b4eb2dd500cfd27f41468d43228f7fcfa563c08f5b640f8dccd8e3`  
		Last Modified: Thu, 05 Nov 2026 18:49:02 GMT  
		Size: 8.8 KB (8790 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d3fc4301184250473c315117e1c261152628841241af29638ba9b0000f761d5a`  
		Last Modified: Thu, 05 Nov 2026 18:49:02 GMT  
		Size: 91.9 KB (91929 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4cc65774cf43bfde90b2b7d93317e188ef54b067c5dfae29f8f01aab354dd033`  
		Last Modified: Thu, 05 Nov 2026 18:49:02 GMT  
		Size: 96.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8a2c948f14287f8c84f3eb612a8cc4a5045675206711a7bcdffe757246dd581d`  
		Last Modified: Thu, 05 Nov 2026 18:49:03 GMT  
		Size: 336.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `spiped:1-alpine` - unknown; unknown

```console
$ docker pull spiped@sha256:a8e07addb11eb7b1aabb2dd5fb32ebe27e8da3033fb4d4f84de7412d2ba5c7ec
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.1 KB (14147 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e68283f9451e454b2fe6cc00e43c70e595e7c4191722af9f1c6270480a25f8cd`

```dockerfile
```

-	Layers:
	-	`sha256:dd196a5d75b963fe9314f6a2063792de81c9861494363261ecca095942aab9fe`  
		Last Modified: Thu, 05 Nov 2026 18:49:02 GMT  
		Size: 14.1 KB (14147 bytes)  
		MIME: application/vnd.in-toto+json

### `spiped:1-alpine` - linux; arm variant v7

```console
$ docker pull spiped@sha256:ab66d876a3ca036eda73796574f97547d4de5c3ceefc7ea5a7767e86e2920ea0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.4 MB (3362718 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f6b0075220b5c19f3262bcd77d4e12f9b0517aa8cd9602ea68c9f9259f6c552b`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["spiped"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:33 GMT
ADD alpine-minirootfs-3.24.4-armv7.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:33 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 18:48:30 GMT
RUN set -x &&	addgroup -S spiped &&	adduser -S -G spiped spiped # buildkit
# Thu, 05 Nov 2026 18:48:30 GMT
RUN apk add --no-cache libssl3 # buildkit
# Thu, 05 Nov 2026 18:48:40 GMT
ENV SPIPED_VERSION=1.6.4 SPIPED_DOWNLOAD_SHA256=424fb4d3769d912b04de43d21cc32748cdfd3121c4f1d26d549992a54678e06a
# Thu, 05 Nov 2026 18:48:40 GMT
RUN set -x &&	apk add --no-cache --virtual .build-deps 		curl 		gcc 		make 		musl-dev 		openssl-dev 		tar &&	curl -fsSL "https://www.tarsnap.com/spiped/spiped-$SPIPED_VERSION.tgz" -o spiped.tar.gz &&	echo "$SPIPED_DOWNLOAD_SHA256 *spiped.tar.gz" |sha256sum -c - &&	mkdir -p /usr/local/src/spiped &&	tar xzf "spiped.tar.gz" -C /usr/local/src/spiped --strip-components=1 &&	rm "spiped.tar.gz" &&	CC=gcc make -C /usr/local/src/spiped &&	make -C /usr/local/src/spiped install &&	rm -rf /usr/local/src/spiped &&	apk del --no-network .build-deps # buildkit
# Thu, 05 Nov 2026 18:48:40 GMT
VOLUME [/spiped]
# Thu, 05 Nov 2026 18:48:40 GMT
WORKDIR /spiped
# Thu, 05 Nov 2026 18:48:40 GMT
COPY *.sh /usr/local/bin/ # buildkit
# Thu, 05 Nov 2026 18:48:40 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 05 Nov 2026 18:48:40 GMT
CMD ["spiped"]
```

-	Layers:
	-	`sha256:65a28aac190acedef9641ef1fe0a534d87761f771c07944b54d40fcab2536913`  
		Last Modified: Thu, 05 Nov 2026 18:00:41 GMT  
		Size: 3.3 MB (3267733 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:99d0f0615e8d55c6242d81d13f3db7fffca693c9cbd68870becb41c713fe8019`  
		Last Modified: Thu, 05 Nov 2026 18:48:45 GMT  
		Size: 950.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:02e3f2f3661700aab30f46d94b02ae98b5c1f6100ef137252e1eb3dc45a1de78`  
		Last Modified: Thu, 05 Nov 2026 18:48:45 GMT  
		Size: 8.8 KB (8817 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9c8265b684072869980c8eddf8c8d3e07321db73132a997574d0b315ba5626e8`  
		Last Modified: Thu, 05 Nov 2026 18:48:45 GMT  
		Size: 84.8 KB (84786 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ab8199b54aa825b54f8e4ac23282635f854437170901b91eef0c2ce97669440f`  
		Last Modified: Thu, 05 Nov 2026 18:48:45 GMT  
		Size: 96.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1eda927b0712de724ea660dab6136c859fc0eddc89a00ebe34a2960e6716e34f`  
		Last Modified: Thu, 05 Nov 2026 18:48:46 GMT  
		Size: 336.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `spiped:1-alpine` - unknown; unknown

```console
$ docker pull spiped@sha256:0aa6ecee97db325b426397a987ac96f9a0a978c974728b01f8cf059da73b5c83
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **94.7 KB (94656 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e8ad275529a3f6f0d250f7a5b7dd0a44019ec27127e76fd41b9a96ccb0e5dfda`

```dockerfile
```

-	Layers:
	-	`sha256:59064eebff5f6739a4626bd342f2333fc6e7d7d904f086ae2300d8ff58f7760e`  
		Last Modified: Thu, 05 Nov 2026 18:48:45 GMT  
		Size: 80.3 KB (80295 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:94106d1790a743d9aecf4d888ac34ed9f68d2a2987676bc74011be7c36a838fa`  
		Last Modified: Thu, 05 Nov 2026 18:48:45 GMT  
		Size: 14.4 KB (14361 bytes)  
		MIME: application/vnd.in-toto+json

### `spiped:1-alpine` - linux; arm64 variant v8

```console
$ docker pull spiped@sha256:366d3152f6ae8a2c1bb9cc6aef0528a26a2fbc2b0806610c25cd830cb62dbfd3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4303303 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f1bed8cb5fc52d4c7a4744ecb4d7a857e45a708ece281dc5b6de8c564adbc4e9`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["spiped"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:31 GMT
ADD alpine-minirootfs-3.24.4-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:31 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 19:06:50 GMT
RUN set -x &&	addgroup -S spiped &&	adduser -S -G spiped spiped # buildkit
# Thu, 05 Nov 2026 19:06:51 GMT
RUN apk add --no-cache libssl3 # buildkit
# Thu, 05 Nov 2026 19:07:01 GMT
ENV SPIPED_VERSION=1.6.4 SPIPED_DOWNLOAD_SHA256=424fb4d3769d912b04de43d21cc32748cdfd3121c4f1d26d549992a54678e06a
# Thu, 05 Nov 2026 19:07:01 GMT
RUN set -x &&	apk add --no-cache --virtual .build-deps 		curl 		gcc 		make 		musl-dev 		openssl-dev 		tar &&	curl -fsSL "https://www.tarsnap.com/spiped/spiped-$SPIPED_VERSION.tgz" -o spiped.tar.gz &&	echo "$SPIPED_DOWNLOAD_SHA256 *spiped.tar.gz" |sha256sum -c - &&	mkdir -p /usr/local/src/spiped &&	tar xzf "spiped.tar.gz" -C /usr/local/src/spiped --strip-components=1 &&	rm "spiped.tar.gz" &&	CC=gcc make -C /usr/local/src/spiped &&	make -C /usr/local/src/spiped install &&	rm -rf /usr/local/src/spiped &&	apk del --no-network .build-deps # buildkit
# Thu, 05 Nov 2026 19:07:01 GMT
VOLUME [/spiped]
# Thu, 05 Nov 2026 19:07:01 GMT
WORKDIR /spiped
# Thu, 05 Nov 2026 19:07:01 GMT
COPY *.sh /usr/local/bin/ # buildkit
# Thu, 05 Nov 2026 19:07:01 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 05 Nov 2026 19:07:01 GMT
CMD ["spiped"]
```

-	Layers:
	-	`sha256:b90627b8f4292fd3cb63f0f27f0b11c37f04ba88ef3b78d4948ea0ace18c85e9`  
		Last Modified: Thu, 05 Nov 2026 18:00:38 GMT  
		Size: 4.2 MB (4190595 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7ed8812f601e63f3ae2d579822b2ca176eb0b42230acbb2109d22e2be1c99a8d`  
		Last Modified: Thu, 05 Nov 2026 19:07:05 GMT  
		Size: 949.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:62fe94e4f4b71b1cfcb08ae673678374424b90f412b61a6d870faf0ef3648206`  
		Last Modified: Thu, 05 Nov 2026 19:07:05 GMT  
		Size: 8.8 KB (8803 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9a9f5ddfd40b137c9e556f63e5963e2b2363476b8361639d04daf1a13f6a274`  
		Last Modified: Thu, 05 Nov 2026 19:07:05 GMT  
		Size: 102.5 KB (102525 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bfbe8768f2b4db8a252a2cd0b149c7be784a73134c8a44ed6a776302c957dab8`  
		Last Modified: Thu, 05 Nov 2026 19:07:05 GMT  
		Size: 96.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bfae279723b6acec32f3f4ad5d384a9655279b4a06e3f52bb336397acd247415`  
		Last Modified: Thu, 05 Nov 2026 19:07:07 GMT  
		Size: 335.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `spiped:1-alpine` - unknown; unknown

```console
$ docker pull spiped@sha256:b23a8ab6e6e4b0875fd5d8a28e8b3aaa3dec523a658350d7c7038f54b15df376
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **94.7 KB (94708 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:adfca6d13959e631b9f334ea9e7448a1b714fa92334d59f5960e25493357e508`

```dockerfile
```

-	Layers:
	-	`sha256:dd1a15271bc9858a87a2c35b58f5794baea4506e0d853fffc823261a0ed5298f`  
		Last Modified: Thu, 05 Nov 2026 19:07:05 GMT  
		Size: 80.3 KB (80315 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d2b42d1db8e90cc38fddac94c8b48cbbd255237a357e250f3a83ecbcc4038a77`  
		Last Modified: Thu, 05 Nov 2026 19:07:05 GMT  
		Size: 14.4 KB (14393 bytes)  
		MIME: application/vnd.in-toto+json

### `spiped:1-alpine` - linux; 386

```console
$ docker pull spiped@sha256:c318b0571478e852feb5b4e868f09bb5a8621e23388bfeb5ad9ce197bcfb383b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.8 MB (3813213 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f123fa232629113cd3fcfe9ff59c0b8726a45936d92b8420704df4ca581a5a8c`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["spiped"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:36 GMT
ADD alpine-minirootfs-3.24.4-x86.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:36 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 18:31:04 GMT
RUN set -x &&	addgroup -S spiped &&	adduser -S -G spiped spiped # buildkit
# Thu, 05 Nov 2026 18:31:05 GMT
RUN apk add --no-cache libssl3 # buildkit
# Thu, 05 Nov 2026 18:31:15 GMT
ENV SPIPED_VERSION=1.6.4 SPIPED_DOWNLOAD_SHA256=424fb4d3769d912b04de43d21cc32748cdfd3121c4f1d26d549992a54678e06a
# Thu, 05 Nov 2026 18:31:15 GMT
RUN set -x &&	apk add --no-cache --virtual .build-deps 		curl 		gcc 		make 		musl-dev 		openssl-dev 		tar &&	curl -fsSL "https://www.tarsnap.com/spiped/spiped-$SPIPED_VERSION.tgz" -o spiped.tar.gz &&	echo "$SPIPED_DOWNLOAD_SHA256 *spiped.tar.gz" |sha256sum -c - &&	mkdir -p /usr/local/src/spiped &&	tar xzf "spiped.tar.gz" -C /usr/local/src/spiped --strip-components=1 &&	rm "spiped.tar.gz" &&	CC=gcc make -C /usr/local/src/spiped &&	make -C /usr/local/src/spiped install &&	rm -rf /usr/local/src/spiped &&	apk del --no-network .build-deps # buildkit
# Thu, 05 Nov 2026 18:31:15 GMT
VOLUME [/spiped]
# Thu, 05 Nov 2026 18:31:15 GMT
WORKDIR /spiped
# Thu, 05 Nov 2026 18:31:15 GMT
COPY *.sh /usr/local/bin/ # buildkit
# Thu, 05 Nov 2026 18:31:15 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 05 Nov 2026 18:31:15 GMT
CMD ["spiped"]
```

-	Layers:
	-	`sha256:06411751d8457a2918efa7465118355ef368f933fb66e52d872db258f1e92e7e`  
		Last Modified: Thu, 05 Nov 2026 18:00:44 GMT  
		Size: 3.7 MB (3680361 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7263a3eef9df69172f478cbecf184e19615d2c98fcaf5c4d5a3da329cd922a05`  
		Last Modified: Thu, 05 Nov 2026 18:31:20 GMT  
		Size: 948.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6278b421c79ae1ed4441d3ce137340a27b51d545b06ba8b61503fc6934778f82`  
		Last Modified: Thu, 05 Nov 2026 18:31:20 GMT  
		Size: 8.8 KB (8806 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0ba8ad68ec67b53b2a247693a26c0fc581705b877a8f91c12fc2f14894ce7495`  
		Last Modified: Thu, 05 Nov 2026 18:31:20 GMT  
		Size: 122.7 KB (122667 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0471844cad600228f0a90ea657792a5bdd89cec1204267a9f33abf76ddc7aed3`  
		Last Modified: Thu, 05 Nov 2026 18:31:20 GMT  
		Size: 96.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a24cc3c0807bac51471a18717507ad53ba7ceae67b78b75b1f264398cf80a781`  
		Last Modified: Thu, 05 Nov 2026 18:31:21 GMT  
		Size: 335.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `spiped:1-alpine` - unknown; unknown

```console
$ docker pull spiped@sha256:6b5f659dcf7ff13d36b6d2f6ace3e0709f4eee888c5b0d6cfaf4f38cd2df9788
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **95.1 KB (95107 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b7ff6af46d8f6d2a6ee115485fef72ecaa3b67879d6e2b434326b14134e83b38`

```dockerfile
```

-	Layers:
	-	`sha256:7f50c2732b10dd5e78a79a62553481b58d9d92fe68207b27d3742f833a06c6a5`  
		Last Modified: Thu, 05 Nov 2026 18:31:20 GMT  
		Size: 80.9 KB (80884 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7d3cf60335290bbd6f70a6eb2e820264e02f1ef240d37c2efaf09586a01f8a9e`  
		Last Modified: Thu, 05 Nov 2026 18:31:20 GMT  
		Size: 14.2 KB (14223 bytes)  
		MIME: application/vnd.in-toto+json

### `spiped:1-alpine` - linux; ppc64le

```console
$ docker pull spiped@sha256:c3b74127fd762270ea09516893a3a510f2ea6b8380ec818d941dd4a7fef9982c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.9 MB (3946878 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:61b700e11283501869f4300663854274d43bbadda041f36f3bbb6891966ebaa8`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["spiped"]`

```dockerfile
# Thu, 05 Nov 2026 20:43:48 GMT
ADD alpine-minirootfs-3.24.4-ppc64le.tar.gz / # buildkit
# Thu, 05 Nov 2026 20:43:48 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 23:38:20 GMT
RUN set -x &&	addgroup -S spiped &&	adduser -S -G spiped spiped # buildkit
# Thu, 05 Nov 2026 23:38:25 GMT
RUN apk add --no-cache libssl3 # buildkit
# Thu, 05 Nov 2026 23:38:44 GMT
ENV SPIPED_VERSION=1.6.4 SPIPED_DOWNLOAD_SHA256=424fb4d3769d912b04de43d21cc32748cdfd3121c4f1d26d549992a54678e06a
# Thu, 05 Nov 2026 23:38:44 GMT
RUN set -x &&	apk add --no-cache --virtual .build-deps 		curl 		gcc 		make 		musl-dev 		openssl-dev 		tar &&	curl -fsSL "https://www.tarsnap.com/spiped/spiped-$SPIPED_VERSION.tgz" -o spiped.tar.gz &&	echo "$SPIPED_DOWNLOAD_SHA256 *spiped.tar.gz" |sha256sum -c - &&	mkdir -p /usr/local/src/spiped &&	tar xzf "spiped.tar.gz" -C /usr/local/src/spiped --strip-components=1 &&	rm "spiped.tar.gz" &&	CC=gcc make -C /usr/local/src/spiped &&	make -C /usr/local/src/spiped install &&	rm -rf /usr/local/src/spiped &&	apk del --no-network .build-deps # buildkit
# Thu, 05 Nov 2026 23:38:44 GMT
VOLUME [/spiped]
# Thu, 05 Nov 2026 23:38:45 GMT
WORKDIR /spiped
# Thu, 05 Nov 2026 23:38:45 GMT
COPY *.sh /usr/local/bin/ # buildkit
# Thu, 05 Nov 2026 23:38:45 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 05 Nov 2026 23:38:45 GMT
CMD ["spiped"]
```

-	Layers:
	-	`sha256:63173c91ecfa1a1b450c7163702444fba0c00b8e569a0f194cae56e03a995608`  
		Last Modified: Thu, 05 Nov 2026 20:43:59 GMT  
		Size: 3.8 MB (3821920 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b875e42055c8d6b3aaec97f6a84522e08cdf7023ca5a47f402b8daa7ace993da`  
		Last Modified: Thu, 05 Nov 2026 23:38:55 GMT  
		Size: 960.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:336256a0193a36892fe91c980764cff3ff84622befa5704a4f9b43a4ee5b68d4`  
		Last Modified: Thu, 05 Nov 2026 23:38:55 GMT  
		Size: 8.8 KB (8795 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:efa1948355a9639a5a35a86cd0b34e2dc70214438b051760716501e3adea582e`  
		Last Modified: Thu, 05 Nov 2026 23:38:55 GMT  
		Size: 114.8 KB (114768 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3bda1f7eb51c3167d00d5e47401f03a9e07d7039c865d5e7eef633f9572a431e`  
		Last Modified: Thu, 05 Nov 2026 23:38:55 GMT  
		Size: 96.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:da55f6f39777ca28d8374a3230edf168a0f220873e981c6c48ca066756d97d91`  
		Last Modified: Thu, 05 Nov 2026 23:38:56 GMT  
		Size: 339.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `spiped:1-alpine` - unknown; unknown

```console
$ docker pull spiped@sha256:bfb4fdf17be8d322d203e7b8b67fb60c0e09ea2f4247dee2ff9c4fc2c0f913a5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **94.6 KB (94599 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:abc83bb2bbdada5a2f9041b79b683476ca96619264bfc8f172835dc941adfe85`

```dockerfile
```

-	Layers:
	-	`sha256:ddcc8b73c16cc397632839e15fb28bb764aa075907181e0eb66db19c82743c99`  
		Last Modified: Thu, 05 Nov 2026 23:38:55 GMT  
		Size: 80.3 KB (80292 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a05044ae64e9d40114fce788798d1f0aad9e1514dd48da371b89313f45ff8086`  
		Last Modified: Thu, 05 Nov 2026 23:38:55 GMT  
		Size: 14.3 KB (14307 bytes)  
		MIME: application/vnd.in-toto+json

### `spiped:1-alpine` - linux; riscv64

```console
$ docker pull spiped@sha256:dadf18f82eee65e3838fd2eb34f8d72ab72772f49aa93db19a0a13d4e3a8fb72
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3690720 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5016a1412ba4ecf671f92adbc6611f14bab16899b6b66da7a9f75a79aeb59f54`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["spiped"]`

```dockerfile
# Sun, 08 Nov 2026 12:33:46 GMT
ADD alpine-minirootfs-3.24.4-riscv64.tar.gz / # buildkit
# Sun, 08 Nov 2026 12:33:46 GMT
CMD ["/bin/sh"]
# Wed, 11 Nov 2026 22:36:03 GMT
RUN set -x &&	addgroup -S spiped &&	adduser -S -G spiped spiped # buildkit
# Wed, 11 Nov 2026 22:36:07 GMT
RUN apk add --no-cache libssl3 # buildkit
# Wed, 11 Nov 2026 22:37:53 GMT
ENV SPIPED_VERSION=1.6.4 SPIPED_DOWNLOAD_SHA256=424fb4d3769d912b04de43d21cc32748cdfd3121c4f1d26d549992a54678e06a
# Wed, 11 Nov 2026 22:37:53 GMT
RUN set -x &&	apk add --no-cache --virtual .build-deps 		curl 		gcc 		make 		musl-dev 		openssl-dev 		tar &&	curl -fsSL "https://www.tarsnap.com/spiped/spiped-$SPIPED_VERSION.tgz" -o spiped.tar.gz &&	echo "$SPIPED_DOWNLOAD_SHA256 *spiped.tar.gz" |sha256sum -c - &&	mkdir -p /usr/local/src/spiped &&	tar xzf "spiped.tar.gz" -C /usr/local/src/spiped --strip-components=1 &&	rm "spiped.tar.gz" &&	CC=gcc make -C /usr/local/src/spiped &&	make -C /usr/local/src/spiped install &&	rm -rf /usr/local/src/spiped &&	apk del --no-network .build-deps # buildkit
# Wed, 11 Nov 2026 22:37:53 GMT
VOLUME [/spiped]
# Wed, 11 Nov 2026 22:37:53 GMT
WORKDIR /spiped
# Wed, 11 Nov 2026 22:37:53 GMT
COPY *.sh /usr/local/bin/ # buildkit
# Wed, 11 Nov 2026 22:37:53 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 11 Nov 2026 22:37:53 GMT
CMD ["spiped"]
```

-	Layers:
	-	`sha256:248497acdc975d47d1d576f068cfa311688b2fc870a859b6631b3538b043c70e`  
		Last Modified: Sun, 08 Nov 2026 12:34:20 GMT  
		Size: 3.6 MB (3580610 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4e05f161df46ae72c8b186f3a9bb5d9ead065043fcddd2b3b4403f0ddddafaa8`  
		Last Modified: Wed, 11 Nov 2026 22:38:24 GMT  
		Size: 952.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:670410ca393732984f1ef705bc50ed09a16cd7c6ac4042388c7ec606981496d7`  
		Last Modified: Wed, 11 Nov 2026 22:38:24 GMT  
		Size: 8.8 KB (8807 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f6d8a2048e856be5d72b4a87a50e558c3932a3ffde819f63f42f6b94a07a4777`  
		Last Modified: Wed, 11 Nov 2026 22:38:25 GMT  
		Size: 99.9 KB (99919 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f7ee1aecd55e1dfeb9366aa3eda304573a03be0f11fce1343e5f306b9a496a07`  
		Last Modified: Wed, 11 Nov 2026 22:38:25 GMT  
		Size: 96.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:02a13d85f57cd29bdd1459de372a2094e5b680f2e76b76ac027cb5b954b3a8de`  
		Last Modified: Wed, 11 Nov 2026 22:38:25 GMT  
		Size: 336.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `spiped:1-alpine` - unknown; unknown

```console
$ docker pull spiped@sha256:07f733e4a076be0883af4641a6b32a2035d51bb14ccae8b78097770f77e4deae
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **94.6 KB (94591 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5c8e9ff4b673b2e7f6a4a7ae453381acce021cbef0bd508e7890454319db3ddc`

```dockerfile
```

-	Layers:
	-	`sha256:a536706220e5af9f592ce1db2a95a2a6695925c17bdb68a94b9bd8b07bb14754`  
		Last Modified: Wed, 11 Nov 2026 22:38:24 GMT  
		Size: 80.3 KB (80288 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:40f94b9fc57452f9dcdb95303ba8ac0e5b3f04bc2c3e86bbcf6fa85fea97b27e`  
		Last Modified: Wed, 11 Nov 2026 22:38:24 GMT  
		Size: 14.3 KB (14303 bytes)  
		MIME: application/vnd.in-toto+json

### `spiped:1-alpine` - linux; s390x

```console
$ docker pull spiped@sha256:b09f57888b62efc1cbe09acab75f347b92538b3554788d9e04543dfd43b43a55
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.8 MB (3829421 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c27da4bf2cbd844403f63a249fe6a86cddb47f49a6fa6430f5672cb322e14274`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["spiped"]`

```dockerfile
# Thu, 05 Nov 2026 17:59:34 GMT
ADD alpine-minirootfs-3.24.4-s390x.tar.gz / # buildkit
# Thu, 05 Nov 2026 17:59:34 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 19:14:13 GMT
RUN set -x &&	addgroup -S spiped &&	adduser -S -G spiped spiped # buildkit
# Thu, 05 Nov 2026 19:14:14 GMT
RUN apk add --no-cache libssl3 # buildkit
# Thu, 05 Nov 2026 19:14:22 GMT
ENV SPIPED_VERSION=1.6.4 SPIPED_DOWNLOAD_SHA256=424fb4d3769d912b04de43d21cc32748cdfd3121c4f1d26d549992a54678e06a
# Thu, 05 Nov 2026 19:14:22 GMT
RUN set -x &&	apk add --no-cache --virtual .build-deps 		curl 		gcc 		make 		musl-dev 		openssl-dev 		tar &&	curl -fsSL "https://www.tarsnap.com/spiped/spiped-$SPIPED_VERSION.tgz" -o spiped.tar.gz &&	echo "$SPIPED_DOWNLOAD_SHA256 *spiped.tar.gz" |sha256sum -c - &&	mkdir -p /usr/local/src/spiped &&	tar xzf "spiped.tar.gz" -C /usr/local/src/spiped --strip-components=1 &&	rm "spiped.tar.gz" &&	CC=gcc make -C /usr/local/src/spiped &&	make -C /usr/local/src/spiped install &&	rm -rf /usr/local/src/spiped &&	apk del --no-network .build-deps # buildkit
# Thu, 05 Nov 2026 19:14:22 GMT
VOLUME [/spiped]
# Thu, 05 Nov 2026 19:14:22 GMT
WORKDIR /spiped
# Thu, 05 Nov 2026 19:14:23 GMT
COPY *.sh /usr/local/bin/ # buildkit
# Thu, 05 Nov 2026 19:14:23 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 05 Nov 2026 19:14:23 GMT
CMD ["spiped"]
```

-	Layers:
	-	`sha256:f6c87f14eed8192c7e7f03f26f84cfe5203d90e32c61d885929f4567d4731497`  
		Last Modified: Thu, 05 Nov 2026 17:59:43 GMT  
		Size: 3.7 MB (3720670 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aaf905e459948a0f823dff09c6fb4e54324cf9cf736c2beb2a1be4dfbe9dda66`  
		Last Modified: Thu, 05 Nov 2026 19:14:32 GMT  
		Size: 950.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a2ff33e4b9d337e9d280713326a5e8371625c094921391c35517fa7297d2c4e6`  
		Last Modified: Thu, 05 Nov 2026 19:14:32 GMT  
		Size: 8.8 KB (8809 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e1fa783ac66a3f2a6cf773250b6d6be238bea1a4336e6ce63cf4c6983bdd82f5`  
		Last Modified: Thu, 05 Nov 2026 19:14:32 GMT  
		Size: 98.6 KB (98559 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9b7f9044e5d9d66eda59cbaea85817f5d7a2e2ca2e64432d742a8d46d7cdfa84`  
		Last Modified: Thu, 05 Nov 2026 19:14:32 GMT  
		Size: 96.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f7f6d4ee01f72cdf5e63a9c5c10186f476a3af211e45301ce0f23a9d11f341d9`  
		Last Modified: Thu, 05 Nov 2026 19:14:33 GMT  
		Size: 337.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `spiped:1-alpine` - unknown; unknown

```console
$ docker pull spiped@sha256:97c0a7161662a2fb8015a6fa218302b603787306deb433a10a1df4456deee4a4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **94.5 KB (94514 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:95915711476b52732e3c71221566386a66e4941d22c85d40865e43f10b9ea0d2`

```dockerfile
```

-	Layers:
	-	`sha256:4590a6964bc71086b68e5b24103a500cd2ed1af028e21d853e9db1c092b785e4`  
		Last Modified: Thu, 05 Nov 2026 19:14:32 GMT  
		Size: 80.3 KB (80258 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c6f1d8bd9114220e9ae5b442e52da6643b78f65ed11772c184a527b21aa5de3d`  
		Last Modified: Thu, 05 Nov 2026 19:14:32 GMT  
		Size: 14.3 KB (14256 bytes)  
		MIME: application/vnd.in-toto+json

## `spiped:1.6`

```console
$ docker pull spiped@sha256:470413dd48a58c0b969a2f30d68070f3113ece9edb19b3699d64d97b3370b254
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

### `spiped:1.6` - linux; amd64

```console
$ docker pull spiped@sha256:b82ee89600ea18e4be37e968e310b0c9fa1e448bf571242e5ea8e4e6f99cf5b2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **37.0 MB (36983606 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1f6c34d7658a387577164daf5282d821d89c9a6712e389b1196cbedb105e93cf`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["spiped"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:34:03 GMT
RUN set -x &&	groupadd -r spiped &&	useradd -r -g spiped spiped # buildkit
# Sat, 19 Dec 2026 02:34:05 GMT
RUN export DEBIAN_FRONTEND="noninteractive" &&	set -x &&	apt-get update &&	apt-get install -y libssl3t64 --no-install-recommends &&	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:34:27 GMT
ENV SPIPED_VERSION=1.6.4 SPIPED_DOWNLOAD_SHA256=424fb4d3769d912b04de43d21cc32748cdfd3121c4f1d26d549992a54678e06a
# Sat, 19 Dec 2026 02:34:27 GMT
RUN export DEBIAN_FRONTEND="noninteractive" &&	set -x &&	buildDeps='libssl-dev libc-dev gcc make curl ca-certificates' &&	apt-get update &&	apt-get install -y $buildDeps --no-install-recommends &&	rm -rf /var/lib/apt/lists/* &&	curl -fsSL "https://www.tarsnap.com/spiped/spiped-$SPIPED_VERSION.tgz" -o spiped.tar.gz &&	echo "$SPIPED_DOWNLOAD_SHA256 *spiped.tar.gz" |sha256sum -c - &&	mkdir -p /usr/local/src/spiped &&	tar xzf "spiped.tar.gz" -C /usr/local/src/spiped --strip-components=1 &&	rm "spiped.tar.gz" &&	CC=gcc make -C /usr/local/src/spiped &&	make -C /usr/local/src/spiped install &&	rm -rf /usr/local/src/spiped &&	apt-get purge -y --auto-remove $buildDeps # buildkit
# Sat, 19 Dec 2026 02:34:27 GMT
VOLUME [/spiped]
# Sat, 19 Dec 2026 02:34:28 GMT
WORKDIR /spiped
# Sat, 19 Dec 2026 02:34:28 GMT
COPY *.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:34:28 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:34:28 GMT
CMD ["spiped"]
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d64af4b1eda9354380f2cd80c3f676bb21dad07074b3267c5af4439d96013281`  
		Last Modified: Sat, 19 Dec 2026 02:34:34 GMT  
		Size: 1.1 KB (1106 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:60d1c6ecb639f520a791740df20f6f2e521846db02894b14189b36dd9e49cc89`  
		Last Modified: Sat, 19 Dec 2026 02:34:35 GMT  
		Size: 943.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:535c852636a080bdb6ce7126a42b4ffca1efc8b23d26df23d1a107a8e0d04670`  
		Last Modified: Sat, 19 Dec 2026 02:34:35 GMT  
		Size: 7.1 MB (7051308 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:108fd22775c77efde96de0b1000ab10a7ec801c62e12894ac0baf7c802d068d7`  
		Last Modified: Sat, 19 Dec 2026 02:34:35 GMT  
		Size: 96.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e2173018b388d7454da4c22a319228e37b0cc5100bb35cf27e3f0fecc04232a6`  
		Last Modified: Sat, 19 Dec 2026 02:34:35 GMT  
		Size: 338.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `spiped:1.6` - unknown; unknown

```console
$ docker pull spiped@sha256:3060b099aaca9d103c9ec167299d8b58a3315b02e83a0df7b08aa64453144276
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3661415 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:241a72cc060f650e6fec6a3e9b3ce824ea74ceba87f45eaf5f089055bd18b5d2`

```dockerfile
```

-	Layers:
	-	`sha256:788105d667208e4acc396e412c997be27ce8f059e8bf7be0afdbcc7673fcdd82`  
		Last Modified: Sat, 19 Dec 2026 02:34:35 GMT  
		Size: 3.6 MB (3646433 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:348f1111007fac5111ae07604e97b1cef2158922882a326507fb17927bfa4fc0`  
		Last Modified: Sat, 19 Dec 2026 02:34:34 GMT  
		Size: 15.0 KB (14982 bytes)  
		MIME: application/vnd.in-toto+json

### `spiped:1.6` - linux; arm variant v5

```console
$ docker pull spiped@sha256:2d41fcc7a2bc7618d711e4dca5e86b5736cf0bc10188b3725fe84215a28b4c28
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **33.9 MB (33892770 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:79f20e393eea6f4de9f4a47191886f3ef19d59a4ea5ac59a5734ec58b1b6a327`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["spiped"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armel' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:39:37 GMT
RUN set -x &&	groupadd -r spiped &&	useradd -r -g spiped spiped # buildkit
# Sat, 19 Dec 2026 02:39:42 GMT
RUN export DEBIAN_FRONTEND="noninteractive" &&	set -x &&	apt-get update &&	apt-get install -y libssl3t64 --no-install-recommends &&	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:40:10 GMT
ENV SPIPED_VERSION=1.6.4 SPIPED_DOWNLOAD_SHA256=424fb4d3769d912b04de43d21cc32748cdfd3121c4f1d26d549992a54678e06a
# Sat, 19 Dec 2026 02:40:10 GMT
RUN export DEBIAN_FRONTEND="noninteractive" &&	set -x &&	buildDeps='libssl-dev libc-dev gcc make curl ca-certificates' &&	apt-get update &&	apt-get install -y $buildDeps --no-install-recommends &&	rm -rf /var/lib/apt/lists/* &&	curl -fsSL "https://www.tarsnap.com/spiped/spiped-$SPIPED_VERSION.tgz" -o spiped.tar.gz &&	echo "$SPIPED_DOWNLOAD_SHA256 *spiped.tar.gz" |sha256sum -c - &&	mkdir -p /usr/local/src/spiped &&	tar xzf "spiped.tar.gz" -C /usr/local/src/spiped --strip-components=1 &&	rm "spiped.tar.gz" &&	CC=gcc make -C /usr/local/src/spiped &&	make -C /usr/local/src/spiped install &&	rm -rf /usr/local/src/spiped &&	apt-get purge -y --auto-remove $buildDeps # buildkit
# Sat, 19 Dec 2026 02:40:10 GMT
VOLUME [/spiped]
# Sat, 19 Dec 2026 02:40:10 GMT
WORKDIR /spiped
# Sat, 19 Dec 2026 02:40:10 GMT
COPY *.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:40:10 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:40:10 GMT
CMD ["spiped"]
```

-	Layers:
	-	`sha256:3d0dabce55fb6fcd7ffd88ac78361d9c054eb1f9df99ca2b138f247463822874`  
		Last Modified: Sat, 19 Dec 2026 01:14:59 GMT  
		Size: 28.1 MB (28096397 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3cccee71722e97f947792d1acac84c3521e5ec3193ee2ab5a16c6d7a83b0e270`  
		Last Modified: Sat, 19 Dec 2026 02:40:17 GMT  
		Size: 1.1 KB (1107 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f230aa040de3e1efdb10d7cf27d87f70c34f76abf841f12ed97a8ba64a44f3b3`  
		Last Modified: Sat, 19 Dec 2026 02:40:17 GMT  
		Size: 943.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:039091eb5c4c9f25749b2e9824f0e0257d618a238a0a96b452a263d647be487b`  
		Last Modified: Sat, 19 Dec 2026 02:40:18 GMT  
		Size: 5.8 MB (5793889 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:825be0f48c6ebcfe7680755aaf8e359391ab4bb0059801204da8a4466a01170b`  
		Last Modified: Sat, 19 Dec 2026 02:40:17 GMT  
		Size: 96.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fff4acf7d6ec24b30ed9e94e8b252d621ade8c850ea4e86ddbc92475102efb2e`  
		Last Modified: Sat, 19 Dec 2026 02:40:18 GMT  
		Size: 338.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `spiped:1.6` - unknown; unknown

```console
$ docker pull spiped@sha256:b5948177eb51a0ec11845a36f1ab3bc9b4c49d285ed95799f4380aa3294d6147
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3655976 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7b15947e1b50be1cc75f07d3e2c5d4e8d4c9936d0fe9fa15fb7ac799a1472379`

```dockerfile
```

-	Layers:
	-	`sha256:6a2f68db9c6a3f5d8a1c51d704e8f260b7e445d2e5541ae2455bd0dee1eb6dd6`  
		Last Modified: Sat, 19 Dec 2026 02:40:18 GMT  
		Size: 3.6 MB (3640889 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:835603cd1c93a91e7402c92b6f2569db3652270bb60180371fb7938ca9568f41`  
		Last Modified: Sat, 19 Dec 2026 02:40:17 GMT  
		Size: 15.1 KB (15087 bytes)  
		MIME: application/vnd.in-toto+json

### `spiped:1.6` - linux; arm variant v7

```console
$ docker pull spiped@sha256:6fd0acf5c1e872b8fa64e115b8061bab493a6e82e3d33e65c58db920f9786256
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **31.9 MB (31939931 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a963aaaa409eea596dc4ea7c31e8583107bfa4af2743c6d4a4b9efd53694f1c6`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["spiped"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:18:25 GMT
RUN set -x &&	groupadd -r spiped &&	useradd -r -g spiped spiped # buildkit
# Sat, 19 Dec 2026 03:18:28 GMT
RUN export DEBIAN_FRONTEND="noninteractive" &&	set -x &&	apt-get update &&	apt-get install -y libssl3t64 --no-install-recommends &&	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:18:50 GMT
ENV SPIPED_VERSION=1.6.4 SPIPED_DOWNLOAD_SHA256=424fb4d3769d912b04de43d21cc32748cdfd3121c4f1d26d549992a54678e06a
# Sat, 19 Dec 2026 03:18:50 GMT
RUN export DEBIAN_FRONTEND="noninteractive" &&	set -x &&	buildDeps='libssl-dev libc-dev gcc make curl ca-certificates' &&	apt-get update &&	apt-get install -y $buildDeps --no-install-recommends &&	rm -rf /var/lib/apt/lists/* &&	curl -fsSL "https://www.tarsnap.com/spiped/spiped-$SPIPED_VERSION.tgz" -o spiped.tar.gz &&	echo "$SPIPED_DOWNLOAD_SHA256 *spiped.tar.gz" |sha256sum -c - &&	mkdir -p /usr/local/src/spiped &&	tar xzf "spiped.tar.gz" -C /usr/local/src/spiped --strip-components=1 &&	rm "spiped.tar.gz" &&	CC=gcc make -C /usr/local/src/spiped &&	make -C /usr/local/src/spiped install &&	rm -rf /usr/local/src/spiped &&	apt-get purge -y --auto-remove $buildDeps # buildkit
# Sat, 19 Dec 2026 03:18:50 GMT
VOLUME [/spiped]
# Sat, 19 Dec 2026 03:18:50 GMT
WORKDIR /spiped
# Sat, 19 Dec 2026 03:18:50 GMT
COPY *.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 03:18:50 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 03:18:50 GMT
CMD ["spiped"]
```

-	Layers:
	-	`sha256:67ddc0e63a62f9370b2107407107cd4b1bc90be9db4d27a74cd0283f1beac1d2`  
		Last Modified: Sat, 19 Dec 2026 01:15:40 GMT  
		Size: 26.3 MB (26348740 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7df85919eb702f9ec5efd8535bf5d60d7acccefcd4515892490eb7bcbdfade93`  
		Last Modified: Sat, 19 Dec 2026 03:18:57 GMT  
		Size: 1.1 KB (1105 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9851383995f6f1acbb57744d99f41996fc0d24c8e137d39122379a47540e5909`  
		Last Modified: Sat, 19 Dec 2026 03:18:57 GMT  
		Size: 941.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ad13c24fd4c45cc4a9047a227dcb044d64d0fd4f1da48d60d86a7be9e5e80072`  
		Last Modified: Sat, 19 Dec 2026 03:18:57 GMT  
		Size: 5.6 MB (5588713 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:14a8b425fca64be6df84b96559a31358f996d54f3403e39ee4c6b105b49ecae4`  
		Last Modified: Sat, 19 Dec 2026 03:18:57 GMT  
		Size: 96.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e84d0867a831a3cdcc883bb16213df6bf1ef4a53eb8fb802ce913a060b901306`  
		Last Modified: Sat, 19 Dec 2026 03:18:58 GMT  
		Size: 336.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `spiped:1.6` - unknown; unknown

```console
$ docker pull spiped@sha256:4e530ed1423146ccc974d6ae477dbd4e098b4116f9a0be32b66edbfb5751dda2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3653638 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:55c3da541fc28487bee1b2105eb67a3e4cd3ea5c42c3a53f4d11220ae8bee260`

```dockerfile
```

-	Layers:
	-	`sha256:83b1694f8de36dd7ce7fc72a88355717d89501a36da78cd1aa9c43f196429b88`  
		Last Modified: Sat, 19 Dec 2026 03:18:57 GMT  
		Size: 3.6 MB (3638551 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:11c496f6c0e4917f3e1dbdd92a4e97c36e02c3b753cc030694a8e784f3746361`  
		Last Modified: Sat, 19 Dec 2026 03:18:57 GMT  
		Size: 15.1 KB (15087 bytes)  
		MIME: application/vnd.in-toto+json

### `spiped:1.6` - linux; arm64 variant v8

```console
$ docker pull spiped@sha256:a2c5596f032383c56312a654a66097d599b7cee5152f8f4a107c8cdf786ab4ec
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **36.5 MB (36525969 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6453bc0bfb8b3fd30388c16849aafeabb7f1b05bd34095e91d256dd06cc3551d`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["spiped"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:38:09 GMT
RUN set -x &&	groupadd -r spiped &&	useradd -r -g spiped spiped # buildkit
# Sat, 19 Dec 2026 02:38:11 GMT
RUN export DEBIAN_FRONTEND="noninteractive" &&	set -x &&	apt-get update &&	apt-get install -y libssl3t64 --no-install-recommends &&	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:38:34 GMT
ENV SPIPED_VERSION=1.6.4 SPIPED_DOWNLOAD_SHA256=424fb4d3769d912b04de43d21cc32748cdfd3121c4f1d26d549992a54678e06a
# Sat, 19 Dec 2026 02:38:34 GMT
RUN export DEBIAN_FRONTEND="noninteractive" &&	set -x &&	buildDeps='libssl-dev libc-dev gcc make curl ca-certificates' &&	apt-get update &&	apt-get install -y $buildDeps --no-install-recommends &&	rm -rf /var/lib/apt/lists/* &&	curl -fsSL "https://www.tarsnap.com/spiped/spiped-$SPIPED_VERSION.tgz" -o spiped.tar.gz &&	echo "$SPIPED_DOWNLOAD_SHA256 *spiped.tar.gz" |sha256sum -c - &&	mkdir -p /usr/local/src/spiped &&	tar xzf "spiped.tar.gz" -C /usr/local/src/spiped --strip-components=1 &&	rm "spiped.tar.gz" &&	CC=gcc make -C /usr/local/src/spiped &&	make -C /usr/local/src/spiped install &&	rm -rf /usr/local/src/spiped &&	apt-get purge -y --auto-remove $buildDeps # buildkit
# Sat, 19 Dec 2026 02:38:34 GMT
VOLUME [/spiped]
# Sat, 19 Dec 2026 02:38:34 GMT
WORKDIR /spiped
# Sat, 19 Dec 2026 02:38:34 GMT
COPY *.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:38:34 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:38:34 GMT
CMD ["spiped"]
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cd2f377419e4927d3d38ecd3053d254be2f1f3c19d08c18e160a7cc904eeb1e4`  
		Last Modified: Sat, 19 Dec 2026 02:38:41 GMT  
		Size: 1.1 KB (1107 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c56a2c87fc83dca2efa109e6916a7b481749945e708fb641cac7b68ca5cabdc0`  
		Last Modified: Sat, 19 Dec 2026 02:38:41 GMT  
		Size: 942.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6ae2c113cc4b7ada62f7184d106e21271470d3e0b4bf06fc465417ee91670ec5`  
		Last Modified: Sat, 19 Dec 2026 02:38:41 GMT  
		Size: 6.2 MB (6239195 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e085508458157622a47d35a48dd180c7a53961cc6ef5b80c9411e4d4def0b825`  
		Last Modified: Sat, 19 Dec 2026 02:38:41 GMT  
		Size: 96.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:11d4edd485018b655a1b8e3ab5d49b735f53953b1ac0cbf276778f30d075f38c`  
		Last Modified: Sat, 19 Dec 2026 02:38:42 GMT  
		Size: 338.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `spiped:1.6` - unknown; unknown

```console
$ docker pull spiped@sha256:efe9ec231e5b41d5785cfbe6b2f2017f8c0225a542d8af52fc93413aee980f67
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3656643 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:371017bb3977cc449f39a97ac64e5b6ce305c72bdab33f5c6ac65c9eb42b05a3`

```dockerfile
```

-	Layers:
	-	`sha256:cbee3fa9e6f562ed787d5e6ad162e6ec69a79d5c62ea9b59220b69604318eea7`  
		Last Modified: Sat, 19 Dec 2026 02:38:41 GMT  
		Size: 3.6 MB (3641527 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2ad17b79d9ff085f040e44976fa1edbb9e70da75d70f068960c62b27ed085f52`  
		Last Modified: Sat, 19 Dec 2026 02:38:41 GMT  
		Size: 15.1 KB (15116 bytes)  
		MIME: application/vnd.in-toto+json

### `spiped:1.6` - linux; 386

```console
$ docker pull spiped@sha256:16a06c0b08f793f9c84e5fe3e2c7e3d10b98574a2a034c85917589390e2b8391
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **37.9 MB (37894240 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c6893668f31a202e75733ed05a9d39396f4c9c6db0bff97bae399412a3c3e73e`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["spiped"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:42:56 GMT
RUN set -x &&	groupadd -r spiped &&	useradd -r -g spiped spiped # buildkit
# Sat, 19 Dec 2026 02:42:59 GMT
RUN export DEBIAN_FRONTEND="noninteractive" &&	set -x &&	apt-get update &&	apt-get install -y libssl3t64 --no-install-recommends &&	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:43:25 GMT
ENV SPIPED_VERSION=1.6.4 SPIPED_DOWNLOAD_SHA256=424fb4d3769d912b04de43d21cc32748cdfd3121c4f1d26d549992a54678e06a
# Sat, 19 Dec 2026 02:43:25 GMT
RUN export DEBIAN_FRONTEND="noninteractive" &&	set -x &&	buildDeps='libssl-dev libc-dev gcc make curl ca-certificates' &&	apt-get update &&	apt-get install -y $buildDeps --no-install-recommends &&	rm -rf /var/lib/apt/lists/* &&	curl -fsSL "https://www.tarsnap.com/spiped/spiped-$SPIPED_VERSION.tgz" -o spiped.tar.gz &&	echo "$SPIPED_DOWNLOAD_SHA256 *spiped.tar.gz" |sha256sum -c - &&	mkdir -p /usr/local/src/spiped &&	tar xzf "spiped.tar.gz" -C /usr/local/src/spiped --strip-components=1 &&	rm "spiped.tar.gz" &&	CC=gcc make -C /usr/local/src/spiped &&	make -C /usr/local/src/spiped install &&	rm -rf /usr/local/src/spiped &&	apt-get purge -y --auto-remove $buildDeps # buildkit
# Sat, 19 Dec 2026 02:43:25 GMT
VOLUME [/spiped]
# Sat, 19 Dec 2026 02:43:25 GMT
WORKDIR /spiped
# Sat, 19 Dec 2026 02:43:25 GMT
COPY *.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:43:25 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:43:25 GMT
CMD ["spiped"]
```

-	Layers:
	-	`sha256:fa3b425bceec8c30f26c22d8a5db7c56ee56338a3482a586601cac5c53df26c6`  
		Last Modified: Sat, 19 Dec 2026 01:16:48 GMT  
		Size: 31.4 MB (31445065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:711928e4005e04df2d08e86e98acbcd9e1ffa7a296756a7c228811448dcaa439`  
		Last Modified: Sat, 19 Dec 2026 02:43:31 GMT  
		Size: 1.1 KB (1104 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2471540bab008833cb5311839989b73ca3cb15ffc8a665d2e8a8666e4d0c7848`  
		Last Modified: Sat, 19 Dec 2026 02:43:31 GMT  
		Size: 945.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a533c42106c01bbf6f3daf62c11831ab2b856899dc02d6b9b016dc0d464352de`  
		Last Modified: Sat, 19 Dec 2026 02:43:32 GMT  
		Size: 6.4 MB (6446691 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:485f2b8a91f6f94388269f5d2ac52a1d5d1a8b39cd22f0689edc801cb0a7735c`  
		Last Modified: Sat, 19 Dec 2026 02:43:31 GMT  
		Size: 96.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a16059a7a130b159745fed5ff71e22f5d5f35f28d6b715e29c47b77ad524bfb1`  
		Last Modified: Sat, 19 Dec 2026 02:43:32 GMT  
		Size: 339.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `spiped:1.6` - unknown; unknown

```console
$ docker pull spiped@sha256:99e20d8a1a91014abb8e3216a3da324fb2ee2447834c214f10668e2e9260fa65
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3655422 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6c149ad707844c04c37b860e3c2110b9c69798f36d37019b580537b483b75472`

```dockerfile
```

-	Layers:
	-	`sha256:7bc0ad969d5dd0d91adf52827a27eee542c3303f0585b9efe2d0e57bab2f77d8`  
		Last Modified: Sat, 19 Dec 2026 02:43:31 GMT  
		Size: 3.6 MB (3640476 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:cb10d4452e4a361da2d1bf5dba4c46dfd0b3a2c43c0634dc8ee118b7f80cf6f8`  
		Last Modified: Sat, 19 Dec 2026 02:43:31 GMT  
		Size: 14.9 KB (14946 bytes)  
		MIME: application/vnd.in-toto+json

### `spiped:1.6` - linux; ppc64le

```console
$ docker pull spiped@sha256:0907bc295ca4c601ff22fe7a4a9ebe4ba1e67b78078103f7e8b5bba0f1599e8c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **40.6 MB (40589681 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:62839e2abbee63d37e6acda6ffd291b5aba054c27da0826d5a5fb3f928794e5d`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["spiped"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 10:13:24 GMT
RUN set -x &&	groupadd -r spiped &&	useradd -r -g spiped spiped # buildkit
# Sat, 19 Dec 2026 10:13:29 GMT
RUN export DEBIAN_FRONTEND="noninteractive" &&	set -x &&	apt-get update &&	apt-get install -y libssl3t64 --no-install-recommends &&	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 10:14:15 GMT
ENV SPIPED_VERSION=1.6.4 SPIPED_DOWNLOAD_SHA256=424fb4d3769d912b04de43d21cc32748cdfd3121c4f1d26d549992a54678e06a
# Sat, 19 Dec 2026 10:14:15 GMT
RUN export DEBIAN_FRONTEND="noninteractive" &&	set -x &&	buildDeps='libssl-dev libc-dev gcc make curl ca-certificates' &&	apt-get update &&	apt-get install -y $buildDeps --no-install-recommends &&	rm -rf /var/lib/apt/lists/* &&	curl -fsSL "https://www.tarsnap.com/spiped/spiped-$SPIPED_VERSION.tgz" -o spiped.tar.gz &&	echo "$SPIPED_DOWNLOAD_SHA256 *spiped.tar.gz" |sha256sum -c - &&	mkdir -p /usr/local/src/spiped &&	tar xzf "spiped.tar.gz" -C /usr/local/src/spiped --strip-components=1 &&	rm "spiped.tar.gz" &&	CC=gcc make -C /usr/local/src/spiped &&	make -C /usr/local/src/spiped install &&	rm -rf /usr/local/src/spiped &&	apt-get purge -y --auto-remove $buildDeps # buildkit
# Sat, 19 Dec 2026 10:14:15 GMT
VOLUME [/spiped]
# Sat, 19 Dec 2026 10:14:15 GMT
WORKDIR /spiped
# Sat, 19 Dec 2026 10:14:16 GMT
COPY *.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 10:14:16 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 10:14:16 GMT
CMD ["spiped"]
```

-	Layers:
	-	`sha256:a00ffc9f1441bd3e97b65fb4fe3c14a6963af981adf5b5b920791a131eb2384a`  
		Last Modified: Sat, 19 Dec 2026 01:18:24 GMT  
		Size: 33.7 MB (33738339 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2ecc4859f72fe914c5aec6ffbfd354640bbf8b4289bf0bfeeaeebe73117290bf`  
		Last Modified: Sat, 19 Dec 2026 10:14:31 GMT  
		Size: 1.1 KB (1106 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f186e59500f36fb2e087d5b009776109815f6db2075bd837af4a6d376a0d99f`  
		Last Modified: Sat, 19 Dec 2026 10:14:30 GMT  
		Size: 948.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fe511be2ed65b9018a5e1836b99bebc739919d45cef83b12df740f49bac32674`  
		Last Modified: Sat, 19 Dec 2026 10:14:31 GMT  
		Size: 6.8 MB (6848853 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:54e26768764dbdfdf8a53ef0e71b74cb954041f7f52791630f6a7886840455be`  
		Last Modified: Sat, 19 Dec 2026 10:14:31 GMT  
		Size: 96.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0dd2d8b9769c629aa1b20249ed5eb43a24555d5a53b40c3ceeb463a9b165cdbf`  
		Last Modified: Sat, 19 Dec 2026 10:14:32 GMT  
		Size: 339.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `spiped:1.6` - unknown; unknown

```console
$ docker pull spiped@sha256:b639eef31958eaef3d026ffe2410585abe946bd5241c39edd39f05ab4431e3c3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3657372 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dcbfb7436c28cf2d14a40106dfe0c4c0a035fb1e19f94554f114ec19a076f638`

```dockerfile
```

-	Layers:
	-	`sha256:616d318ec0940a24b41a308cd9f184052190b7b9a955909a30e14ecfabb4ee39`  
		Last Modified: Sat, 19 Dec 2026 10:14:31 GMT  
		Size: 3.6 MB (3642343 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:caf981268d692f6525c10356cefe41d234182d5cb7e1cf49b9656ee740774916`  
		Last Modified: Sat, 19 Dec 2026 10:14:30 GMT  
		Size: 15.0 KB (15029 bytes)  
		MIME: application/vnd.in-toto+json

### `spiped:1.6` - linux; riscv64

```console
$ docker pull spiped@sha256:1b534d57c908b807dae556817abfb6024c5b9ee05948c55139e7d00fbc772c4a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **37.7 MB (37686119 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b9d59be3d80a4aed1d1e80e547878479419bed73217137dadf3ac63eeb05eda3`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["spiped"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'trixie' '@1795392000'
# Thu, 26 Nov 2026 23:55:19 GMT
RUN set -x &&	groupadd -r spiped &&	useradd -r -g spiped spiped # buildkit
# Thu, 26 Nov 2026 23:55:54 GMT
RUN export DEBIAN_FRONTEND="noninteractive" &&	set -x &&	apt-get update &&	apt-get install -y libssl3t64 --no-install-recommends &&	rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 26 Nov 2026 23:59:07 GMT
ENV SPIPED_VERSION=1.6.4 SPIPED_DOWNLOAD_SHA256=424fb4d3769d912b04de43d21cc32748cdfd3121c4f1d26d549992a54678e06a
# Thu, 26 Nov 2026 23:59:07 GMT
RUN export DEBIAN_FRONTEND="noninteractive" &&	set -x &&	buildDeps='libssl-dev libc-dev gcc make curl ca-certificates' &&	apt-get update &&	apt-get install -y $buildDeps --no-install-recommends &&	rm -rf /var/lib/apt/lists/* &&	curl -fsSL "https://www.tarsnap.com/spiped/spiped-$SPIPED_VERSION.tgz" -o spiped.tar.gz &&	echo "$SPIPED_DOWNLOAD_SHA256 *spiped.tar.gz" |sha256sum -c - &&	mkdir -p /usr/local/src/spiped &&	tar xzf "spiped.tar.gz" -C /usr/local/src/spiped --strip-components=1 &&	rm "spiped.tar.gz" &&	CC=gcc make -C /usr/local/src/spiped &&	make -C /usr/local/src/spiped install &&	rm -rf /usr/local/src/spiped &&	apt-get purge -y --auto-remove $buildDeps # buildkit
# Thu, 26 Nov 2026 23:59:07 GMT
VOLUME [/spiped]
# Thu, 26 Nov 2026 23:59:07 GMT
WORKDIR /spiped
# Thu, 26 Nov 2026 23:59:07 GMT
COPY *.sh /usr/local/bin/ # buildkit
# Thu, 26 Nov 2026 23:59:07 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 26 Nov 2026 23:59:07 GMT
CMD ["spiped"]
```

-	Layers:
	-	`sha256:b07b5cc48f273ac97ec9a206cde2c52bcddea72c7c92bb45fdccce25449d7ee7`  
		Last Modified: Tue, 24 Nov 2026 03:57:16 GMT  
		Size: 28.3 MB (28333648 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ab0eaa67362247ed839a5c46547bcc3e8ed73ec9562a37de981ad096fa903b19`  
		Last Modified: Fri, 27 Nov 2026 00:00:22 GMT  
		Size: 1.1 KB (1104 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8e69bbdaecd822d83f57cc97e0fdcb6ea9e17a3df8d58aa25cc1f5b9b24c359a`  
		Last Modified: Fri, 27 Nov 2026 00:00:23 GMT  
		Size: 824.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:763e467ce11a86a91c9714bf6a237d6e0fc8f1a0deb244b8168c93b0e3abd285`  
		Last Modified: Fri, 27 Nov 2026 00:00:24 GMT  
		Size: 9.4 MB (9350109 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:709e1f6e8bcead6e728b1db06e90b802b409740422bd996f00a5f0746c96a7a9`  
		Last Modified: Fri, 27 Nov 2026 00:00:22 GMT  
		Size: 96.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:55b01397df808d48e34d706fb79b7b76cd42c09387945ba5562757f55da1b6b4`  
		Last Modified: Fri, 27 Nov 2026 00:00:23 GMT  
		Size: 338.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `spiped:1.6` - unknown; unknown

```console
$ docker pull spiped@sha256:137e0b06f912f6e7517ae362b214ac4ee04a49d5b14c81feabacb4f4d3332818
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.6 MB (3635249 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a2759d769a21219b3569e2e15149cfbb29d395465c53971448ac375b9cb258d7`

```dockerfile
```

-	Layers:
	-	`sha256:e286a2ebfa6167c89237296f0d8f8e315c57439bef231c4b17b095c143196029`  
		Last Modified: Fri, 27 Nov 2026 00:00:23 GMT  
		Size: 3.6 MB (3620219 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:42578de6a249a0a65175a334b2ee061a267d377806ae915c424b84f59cfeb2a2`  
		Last Modified: Fri, 27 Nov 2026 00:00:23 GMT  
		Size: 15.0 KB (15030 bytes)  
		MIME: application/vnd.in-toto+json

### `spiped:1.6` - linux; s390x

```console
$ docker pull spiped@sha256:ce900f9f72fcd797f4bfe284fc5a250050f44e98e5a0ef5d971dafbf931e97db
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **36.1 MB (36123574 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:848c24b506d2663c0820a30acd0f67888e17b6dce75854aac2a6f621eed18670`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["spiped"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:20:02 GMT
RUN set -x &&	groupadd -r spiped &&	useradd -r -g spiped spiped # buildkit
# Sat, 19 Dec 2026 03:20:05 GMT
RUN export DEBIAN_FRONTEND="noninteractive" &&	set -x &&	apt-get update &&	apt-get install -y libssl3t64 --no-install-recommends &&	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:20:32 GMT
ENV SPIPED_VERSION=1.6.4 SPIPED_DOWNLOAD_SHA256=424fb4d3769d912b04de43d21cc32748cdfd3121c4f1d26d549992a54678e06a
# Sat, 19 Dec 2026 03:20:32 GMT
RUN export DEBIAN_FRONTEND="noninteractive" &&	set -x &&	buildDeps='libssl-dev libc-dev gcc make curl ca-certificates' &&	apt-get update &&	apt-get install -y $buildDeps --no-install-recommends &&	rm -rf /var/lib/apt/lists/* &&	curl -fsSL "https://www.tarsnap.com/spiped/spiped-$SPIPED_VERSION.tgz" -o spiped.tar.gz &&	echo "$SPIPED_DOWNLOAD_SHA256 *spiped.tar.gz" |sha256sum -c - &&	mkdir -p /usr/local/src/spiped &&	tar xzf "spiped.tar.gz" -C /usr/local/src/spiped --strip-components=1 &&	rm "spiped.tar.gz" &&	CC=gcc make -C /usr/local/src/spiped &&	make -C /usr/local/src/spiped install &&	rm -rf /usr/local/src/spiped &&	apt-get purge -y --auto-remove $buildDeps # buildkit
# Sat, 19 Dec 2026 03:20:32 GMT
VOLUME [/spiped]
# Sat, 19 Dec 2026 03:20:32 GMT
WORKDIR /spiped
# Sat, 19 Dec 2026 03:20:32 GMT
COPY *.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 03:20:32 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 03:20:32 GMT
CMD ["spiped"]
```

-	Layers:
	-	`sha256:f125d8b13baf3a55a16153639c3289f9c3c054b56d62c9ffad887c39f55b6ce5`  
		Last Modified: Sat, 19 Dec 2026 01:16:26 GMT  
		Size: 30.0 MB (29994235 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:53875bc9c10c61e994b957639ee10e605276672b98055e81c409d1c64abea019`  
		Last Modified: Sat, 19 Dec 2026 03:20:46 GMT  
		Size: 1.1 KB (1110 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d4987b694149d29d415d44fc8dcd8c5bca50bb662ea5c770fa915c7092aec62e`  
		Last Modified: Sat, 19 Dec 2026 03:20:46 GMT  
		Size: 948.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a6acf74a526859735c4e4b4e91c84c882194591f90e4d14df73bd56c167e4b9d`  
		Last Modified: Sat, 19 Dec 2026 03:20:46 GMT  
		Size: 6.1 MB (6126853 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b0910bd69e73bb2e4db1f7c1827b3c6df68cbd2088601d8c200cced5525820e1`  
		Last Modified: Sat, 19 Dec 2026 03:20:46 GMT  
		Size: 93.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:56718d5bed0941766d5781268a22a7968d43190a4bb5c106d00b69c1e24e42cf`  
		Last Modified: Sat, 19 Dec 2026 03:20:46 GMT  
		Size: 335.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `spiped:1.6` - unknown; unknown

```console
$ docker pull spiped@sha256:a03c29ba80fd79189d5ffbb0639da6312652068bf76d8ce4f26ec5ff6027ea62
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3653776 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:95d6b7da3e4f2b305526716265dd33493998e34360cb4658de96b3355b011c6a`

```dockerfile
```

-	Layers:
	-	`sha256:0192104c951980767a2bf27e1a3497351d867af8d7c463fe8a0162f5c5914ba6`  
		Last Modified: Sat, 19 Dec 2026 03:20:46 GMT  
		Size: 3.6 MB (3638795 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:cadf57e181438f0a588bbb935a51dc4859f4c875efecaa6aaf7c37ca72b7439e`  
		Last Modified: Sat, 19 Dec 2026 03:20:46 GMT  
		Size: 15.0 KB (14981 bytes)  
		MIME: application/vnd.in-toto+json

## `spiped:1.6-alpine`

```console
$ docker pull spiped@sha256:7acba2c58083cf5246e055818bd95932bb6a26851e0123543a3c4b9681a07061
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 16
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v6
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

### `spiped:1.6-alpine` - linux; amd64

```console
$ docker pull spiped@sha256:c8814ead20dd0135d43845bdb606434de17dd4d8394a77db82f8cd1419bbf4de
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.0 MB (3974747 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:017cf7a2498139d32c92843ec0042267d9ed0f5b9be74a16bd1e73a9d88f0d0b`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["spiped"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:28 GMT
ADD alpine-minirootfs-3.24.4-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:28 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 19:11:09 GMT
RUN set -x &&	addgroup -S spiped &&	adduser -S -G spiped spiped # buildkit
# Thu, 05 Nov 2026 19:11:10 GMT
RUN apk add --no-cache libssl3 # buildkit
# Thu, 05 Nov 2026 19:11:20 GMT
ENV SPIPED_VERSION=1.6.4 SPIPED_DOWNLOAD_SHA256=424fb4d3769d912b04de43d21cc32748cdfd3121c4f1d26d549992a54678e06a
# Thu, 05 Nov 2026 19:11:20 GMT
RUN set -x &&	apk add --no-cache --virtual .build-deps 		curl 		gcc 		make 		musl-dev 		openssl-dev 		tar &&	curl -fsSL "https://www.tarsnap.com/spiped/spiped-$SPIPED_VERSION.tgz" -o spiped.tar.gz &&	echo "$SPIPED_DOWNLOAD_SHA256 *spiped.tar.gz" |sha256sum -c - &&	mkdir -p /usr/local/src/spiped &&	tar xzf "spiped.tar.gz" -C /usr/local/src/spiped --strip-components=1 &&	rm "spiped.tar.gz" &&	CC=gcc make -C /usr/local/src/spiped &&	make -C /usr/local/src/spiped install &&	rm -rf /usr/local/src/spiped &&	apk del --no-network .build-deps # buildkit
# Thu, 05 Nov 2026 19:11:20 GMT
VOLUME [/spiped]
# Thu, 05 Nov 2026 19:11:20 GMT
WORKDIR /spiped
# Thu, 05 Nov 2026 19:11:20 GMT
COPY *.sh /usr/local/bin/ # buildkit
# Thu, 05 Nov 2026 19:11:20 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 05 Nov 2026 19:11:20 GMT
CMD ["spiped"]
```

-	Layers:
	-	`sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17`  
		Last Modified: Thu, 05 Nov 2026 18:00:35 GMT  
		Size: 3.9 MB (3853673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3acd53230c52bec943981247a905df07d70dc469b82dac9bf38a418fef554944`  
		Last Modified: Thu, 05 Nov 2026 19:11:25 GMT  
		Size: 948.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fdbf9f86182e7ab01acb625bac991d1a7f4384ac5ca4fec81b3e099b8d867320`  
		Last Modified: Thu, 05 Nov 2026 19:11:25 GMT  
		Size: 8.8 KB (8813 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b52b53a35477527b1abac84987377e2f7b4a61a0b1a1234078e4ee114e2cd347`  
		Last Modified: Thu, 05 Nov 2026 19:11:25 GMT  
		Size: 110.9 KB (110880 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f254df10c93c764806260eea3e3e599d2078b1f26b31ab7ad3544ee5ce5e8506`  
		Last Modified: Thu, 05 Nov 2026 19:11:25 GMT  
		Size: 96.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5717d2606e46632e930687a1018927c12250db01ee27fe066803833c7e15ccea`  
		Last Modified: Thu, 05 Nov 2026 19:11:26 GMT  
		Size: 337.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `spiped:1.6-alpine` - unknown; unknown

```console
$ docker pull spiped@sha256:ba58f5dc970b3cfd128f4e3bdb45898784da729523674112c24de415b7de4bdd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **95.2 KB (95167 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c83bb2ce7201d9ed10437f997b4d90bf1f461199a89778928579e27de14caaf6`

```dockerfile
```

-	Layers:
	-	`sha256:fa86b9d5aee07aba15b79553b8ab7d4ed67320708d0f325c1cade2cdf66af211`  
		Last Modified: Thu, 05 Nov 2026 19:11:25 GMT  
		Size: 80.9 KB (80909 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:08b71a8ff2d7c76f094fc79a8a6edfd6d25700299c758df034a23387a14d0197`  
		Last Modified: Thu, 05 Nov 2026 19:11:25 GMT  
		Size: 14.3 KB (14258 bytes)  
		MIME: application/vnd.in-toto+json

### `spiped:1.6-alpine` - linux; arm variant v6

```console
$ docker pull spiped@sha256:70db8d86b05ec26142aa3d3d8961a775de77f3a621bc1e9298556a107ca23484
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3660502 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2602118fa9da33230ea21f6ef767c71561dd78ec70bba98ca802aa3edc91c737`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["spiped"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:33 GMT
ADD alpine-minirootfs-3.24.4-armhf.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:33 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 18:48:48 GMT
RUN set -x &&	addgroup -S spiped &&	adduser -S -G spiped spiped # buildkit
# Thu, 05 Nov 2026 18:48:48 GMT
RUN apk add --no-cache libssl3 # buildkit
# Thu, 05 Nov 2026 18:48:58 GMT
ENV SPIPED_VERSION=1.6.4 SPIPED_DOWNLOAD_SHA256=424fb4d3769d912b04de43d21cc32748cdfd3121c4f1d26d549992a54678e06a
# Thu, 05 Nov 2026 18:48:58 GMT
RUN set -x &&	apk add --no-cache --virtual .build-deps 		curl 		gcc 		make 		musl-dev 		openssl-dev 		tar &&	curl -fsSL "https://www.tarsnap.com/spiped/spiped-$SPIPED_VERSION.tgz" -o spiped.tar.gz &&	echo "$SPIPED_DOWNLOAD_SHA256 *spiped.tar.gz" |sha256sum -c - &&	mkdir -p /usr/local/src/spiped &&	tar xzf "spiped.tar.gz" -C /usr/local/src/spiped --strip-components=1 &&	rm "spiped.tar.gz" &&	CC=gcc make -C /usr/local/src/spiped &&	make -C /usr/local/src/spiped install &&	rm -rf /usr/local/src/spiped &&	apk del --no-network .build-deps # buildkit
# Thu, 05 Nov 2026 18:48:58 GMT
VOLUME [/spiped]
# Thu, 05 Nov 2026 18:48:58 GMT
WORKDIR /spiped
# Thu, 05 Nov 2026 18:48:58 GMT
COPY *.sh /usr/local/bin/ # buildkit
# Thu, 05 Nov 2026 18:48:58 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 05 Nov 2026 18:48:58 GMT
CMD ["spiped"]
```

-	Layers:
	-	`sha256:bbbd9a2247710d6d877faf0dc146019901aef9271f5acb2dfc6fd59a9f3d0916`  
		Last Modified: Thu, 05 Nov 2026 18:00:37 GMT  
		Size: 3.6 MB (3558401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:25ca1a2659556803f6a1f6ac7d6023ca9f508e3d7125c7b01c95946924b2ed51`  
		Last Modified: Thu, 05 Nov 2026 18:49:02 GMT  
		Size: 950.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:37684309d1b4eb2dd500cfd27f41468d43228f7fcfa563c08f5b640f8dccd8e3`  
		Last Modified: Thu, 05 Nov 2026 18:49:02 GMT  
		Size: 8.8 KB (8790 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d3fc4301184250473c315117e1c261152628841241af29638ba9b0000f761d5a`  
		Last Modified: Thu, 05 Nov 2026 18:49:02 GMT  
		Size: 91.9 KB (91929 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4cc65774cf43bfde90b2b7d93317e188ef54b067c5dfae29f8f01aab354dd033`  
		Last Modified: Thu, 05 Nov 2026 18:49:02 GMT  
		Size: 96.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8a2c948f14287f8c84f3eb612a8cc4a5045675206711a7bcdffe757246dd581d`  
		Last Modified: Thu, 05 Nov 2026 18:49:03 GMT  
		Size: 336.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `spiped:1.6-alpine` - unknown; unknown

```console
$ docker pull spiped@sha256:a8e07addb11eb7b1aabb2dd5fb32ebe27e8da3033fb4d4f84de7412d2ba5c7ec
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.1 KB (14147 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e68283f9451e454b2fe6cc00e43c70e595e7c4191722af9f1c6270480a25f8cd`

```dockerfile
```

-	Layers:
	-	`sha256:dd196a5d75b963fe9314f6a2063792de81c9861494363261ecca095942aab9fe`  
		Last Modified: Thu, 05 Nov 2026 18:49:02 GMT  
		Size: 14.1 KB (14147 bytes)  
		MIME: application/vnd.in-toto+json

### `spiped:1.6-alpine` - linux; arm variant v7

```console
$ docker pull spiped@sha256:ab66d876a3ca036eda73796574f97547d4de5c3ceefc7ea5a7767e86e2920ea0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.4 MB (3362718 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f6b0075220b5c19f3262bcd77d4e12f9b0517aa8cd9602ea68c9f9259f6c552b`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["spiped"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:33 GMT
ADD alpine-minirootfs-3.24.4-armv7.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:33 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 18:48:30 GMT
RUN set -x &&	addgroup -S spiped &&	adduser -S -G spiped spiped # buildkit
# Thu, 05 Nov 2026 18:48:30 GMT
RUN apk add --no-cache libssl3 # buildkit
# Thu, 05 Nov 2026 18:48:40 GMT
ENV SPIPED_VERSION=1.6.4 SPIPED_DOWNLOAD_SHA256=424fb4d3769d912b04de43d21cc32748cdfd3121c4f1d26d549992a54678e06a
# Thu, 05 Nov 2026 18:48:40 GMT
RUN set -x &&	apk add --no-cache --virtual .build-deps 		curl 		gcc 		make 		musl-dev 		openssl-dev 		tar &&	curl -fsSL "https://www.tarsnap.com/spiped/spiped-$SPIPED_VERSION.tgz" -o spiped.tar.gz &&	echo "$SPIPED_DOWNLOAD_SHA256 *spiped.tar.gz" |sha256sum -c - &&	mkdir -p /usr/local/src/spiped &&	tar xzf "spiped.tar.gz" -C /usr/local/src/spiped --strip-components=1 &&	rm "spiped.tar.gz" &&	CC=gcc make -C /usr/local/src/spiped &&	make -C /usr/local/src/spiped install &&	rm -rf /usr/local/src/spiped &&	apk del --no-network .build-deps # buildkit
# Thu, 05 Nov 2026 18:48:40 GMT
VOLUME [/spiped]
# Thu, 05 Nov 2026 18:48:40 GMT
WORKDIR /spiped
# Thu, 05 Nov 2026 18:48:40 GMT
COPY *.sh /usr/local/bin/ # buildkit
# Thu, 05 Nov 2026 18:48:40 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 05 Nov 2026 18:48:40 GMT
CMD ["spiped"]
```

-	Layers:
	-	`sha256:65a28aac190acedef9641ef1fe0a534d87761f771c07944b54d40fcab2536913`  
		Last Modified: Thu, 05 Nov 2026 18:00:41 GMT  
		Size: 3.3 MB (3267733 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:99d0f0615e8d55c6242d81d13f3db7fffca693c9cbd68870becb41c713fe8019`  
		Last Modified: Thu, 05 Nov 2026 18:48:45 GMT  
		Size: 950.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:02e3f2f3661700aab30f46d94b02ae98b5c1f6100ef137252e1eb3dc45a1de78`  
		Last Modified: Thu, 05 Nov 2026 18:48:45 GMT  
		Size: 8.8 KB (8817 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9c8265b684072869980c8eddf8c8d3e07321db73132a997574d0b315ba5626e8`  
		Last Modified: Thu, 05 Nov 2026 18:48:45 GMT  
		Size: 84.8 KB (84786 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ab8199b54aa825b54f8e4ac23282635f854437170901b91eef0c2ce97669440f`  
		Last Modified: Thu, 05 Nov 2026 18:48:45 GMT  
		Size: 96.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1eda927b0712de724ea660dab6136c859fc0eddc89a00ebe34a2960e6716e34f`  
		Last Modified: Thu, 05 Nov 2026 18:48:46 GMT  
		Size: 336.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `spiped:1.6-alpine` - unknown; unknown

```console
$ docker pull spiped@sha256:0aa6ecee97db325b426397a987ac96f9a0a978c974728b01f8cf059da73b5c83
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **94.7 KB (94656 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e8ad275529a3f6f0d250f7a5b7dd0a44019ec27127e76fd41b9a96ccb0e5dfda`

```dockerfile
```

-	Layers:
	-	`sha256:59064eebff5f6739a4626bd342f2333fc6e7d7d904f086ae2300d8ff58f7760e`  
		Last Modified: Thu, 05 Nov 2026 18:48:45 GMT  
		Size: 80.3 KB (80295 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:94106d1790a743d9aecf4d888ac34ed9f68d2a2987676bc74011be7c36a838fa`  
		Last Modified: Thu, 05 Nov 2026 18:48:45 GMT  
		Size: 14.4 KB (14361 bytes)  
		MIME: application/vnd.in-toto+json

### `spiped:1.6-alpine` - linux; arm64 variant v8

```console
$ docker pull spiped@sha256:366d3152f6ae8a2c1bb9cc6aef0528a26a2fbc2b0806610c25cd830cb62dbfd3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4303303 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f1bed8cb5fc52d4c7a4744ecb4d7a857e45a708ece281dc5b6de8c564adbc4e9`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["spiped"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:31 GMT
ADD alpine-minirootfs-3.24.4-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:31 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 19:06:50 GMT
RUN set -x &&	addgroup -S spiped &&	adduser -S -G spiped spiped # buildkit
# Thu, 05 Nov 2026 19:06:51 GMT
RUN apk add --no-cache libssl3 # buildkit
# Thu, 05 Nov 2026 19:07:01 GMT
ENV SPIPED_VERSION=1.6.4 SPIPED_DOWNLOAD_SHA256=424fb4d3769d912b04de43d21cc32748cdfd3121c4f1d26d549992a54678e06a
# Thu, 05 Nov 2026 19:07:01 GMT
RUN set -x &&	apk add --no-cache --virtual .build-deps 		curl 		gcc 		make 		musl-dev 		openssl-dev 		tar &&	curl -fsSL "https://www.tarsnap.com/spiped/spiped-$SPIPED_VERSION.tgz" -o spiped.tar.gz &&	echo "$SPIPED_DOWNLOAD_SHA256 *spiped.tar.gz" |sha256sum -c - &&	mkdir -p /usr/local/src/spiped &&	tar xzf "spiped.tar.gz" -C /usr/local/src/spiped --strip-components=1 &&	rm "spiped.tar.gz" &&	CC=gcc make -C /usr/local/src/spiped &&	make -C /usr/local/src/spiped install &&	rm -rf /usr/local/src/spiped &&	apk del --no-network .build-deps # buildkit
# Thu, 05 Nov 2026 19:07:01 GMT
VOLUME [/spiped]
# Thu, 05 Nov 2026 19:07:01 GMT
WORKDIR /spiped
# Thu, 05 Nov 2026 19:07:01 GMT
COPY *.sh /usr/local/bin/ # buildkit
# Thu, 05 Nov 2026 19:07:01 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 05 Nov 2026 19:07:01 GMT
CMD ["spiped"]
```

-	Layers:
	-	`sha256:b90627b8f4292fd3cb63f0f27f0b11c37f04ba88ef3b78d4948ea0ace18c85e9`  
		Last Modified: Thu, 05 Nov 2026 18:00:38 GMT  
		Size: 4.2 MB (4190595 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7ed8812f601e63f3ae2d579822b2ca176eb0b42230acbb2109d22e2be1c99a8d`  
		Last Modified: Thu, 05 Nov 2026 19:07:05 GMT  
		Size: 949.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:62fe94e4f4b71b1cfcb08ae673678374424b90f412b61a6d870faf0ef3648206`  
		Last Modified: Thu, 05 Nov 2026 19:07:05 GMT  
		Size: 8.8 KB (8803 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9a9f5ddfd40b137c9e556f63e5963e2b2363476b8361639d04daf1a13f6a274`  
		Last Modified: Thu, 05 Nov 2026 19:07:05 GMT  
		Size: 102.5 KB (102525 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bfbe8768f2b4db8a252a2cd0b149c7be784a73134c8a44ed6a776302c957dab8`  
		Last Modified: Thu, 05 Nov 2026 19:07:05 GMT  
		Size: 96.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bfae279723b6acec32f3f4ad5d384a9655279b4a06e3f52bb336397acd247415`  
		Last Modified: Thu, 05 Nov 2026 19:07:07 GMT  
		Size: 335.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `spiped:1.6-alpine` - unknown; unknown

```console
$ docker pull spiped@sha256:b23a8ab6e6e4b0875fd5d8a28e8b3aaa3dec523a658350d7c7038f54b15df376
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **94.7 KB (94708 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:adfca6d13959e631b9f334ea9e7448a1b714fa92334d59f5960e25493357e508`

```dockerfile
```

-	Layers:
	-	`sha256:dd1a15271bc9858a87a2c35b58f5794baea4506e0d853fffc823261a0ed5298f`  
		Last Modified: Thu, 05 Nov 2026 19:07:05 GMT  
		Size: 80.3 KB (80315 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d2b42d1db8e90cc38fddac94c8b48cbbd255237a357e250f3a83ecbcc4038a77`  
		Last Modified: Thu, 05 Nov 2026 19:07:05 GMT  
		Size: 14.4 KB (14393 bytes)  
		MIME: application/vnd.in-toto+json

### `spiped:1.6-alpine` - linux; 386

```console
$ docker pull spiped@sha256:c318b0571478e852feb5b4e868f09bb5a8621e23388bfeb5ad9ce197bcfb383b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.8 MB (3813213 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f123fa232629113cd3fcfe9ff59c0b8726a45936d92b8420704df4ca581a5a8c`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["spiped"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:36 GMT
ADD alpine-minirootfs-3.24.4-x86.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:36 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 18:31:04 GMT
RUN set -x &&	addgroup -S spiped &&	adduser -S -G spiped spiped # buildkit
# Thu, 05 Nov 2026 18:31:05 GMT
RUN apk add --no-cache libssl3 # buildkit
# Thu, 05 Nov 2026 18:31:15 GMT
ENV SPIPED_VERSION=1.6.4 SPIPED_DOWNLOAD_SHA256=424fb4d3769d912b04de43d21cc32748cdfd3121c4f1d26d549992a54678e06a
# Thu, 05 Nov 2026 18:31:15 GMT
RUN set -x &&	apk add --no-cache --virtual .build-deps 		curl 		gcc 		make 		musl-dev 		openssl-dev 		tar &&	curl -fsSL "https://www.tarsnap.com/spiped/spiped-$SPIPED_VERSION.tgz" -o spiped.tar.gz &&	echo "$SPIPED_DOWNLOAD_SHA256 *spiped.tar.gz" |sha256sum -c - &&	mkdir -p /usr/local/src/spiped &&	tar xzf "spiped.tar.gz" -C /usr/local/src/spiped --strip-components=1 &&	rm "spiped.tar.gz" &&	CC=gcc make -C /usr/local/src/spiped &&	make -C /usr/local/src/spiped install &&	rm -rf /usr/local/src/spiped &&	apk del --no-network .build-deps # buildkit
# Thu, 05 Nov 2026 18:31:15 GMT
VOLUME [/spiped]
# Thu, 05 Nov 2026 18:31:15 GMT
WORKDIR /spiped
# Thu, 05 Nov 2026 18:31:15 GMT
COPY *.sh /usr/local/bin/ # buildkit
# Thu, 05 Nov 2026 18:31:15 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 05 Nov 2026 18:31:15 GMT
CMD ["spiped"]
```

-	Layers:
	-	`sha256:06411751d8457a2918efa7465118355ef368f933fb66e52d872db258f1e92e7e`  
		Last Modified: Thu, 05 Nov 2026 18:00:44 GMT  
		Size: 3.7 MB (3680361 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7263a3eef9df69172f478cbecf184e19615d2c98fcaf5c4d5a3da329cd922a05`  
		Last Modified: Thu, 05 Nov 2026 18:31:20 GMT  
		Size: 948.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6278b421c79ae1ed4441d3ce137340a27b51d545b06ba8b61503fc6934778f82`  
		Last Modified: Thu, 05 Nov 2026 18:31:20 GMT  
		Size: 8.8 KB (8806 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0ba8ad68ec67b53b2a247693a26c0fc581705b877a8f91c12fc2f14894ce7495`  
		Last Modified: Thu, 05 Nov 2026 18:31:20 GMT  
		Size: 122.7 KB (122667 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0471844cad600228f0a90ea657792a5bdd89cec1204267a9f33abf76ddc7aed3`  
		Last Modified: Thu, 05 Nov 2026 18:31:20 GMT  
		Size: 96.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a24cc3c0807bac51471a18717507ad53ba7ceae67b78b75b1f264398cf80a781`  
		Last Modified: Thu, 05 Nov 2026 18:31:21 GMT  
		Size: 335.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `spiped:1.6-alpine` - unknown; unknown

```console
$ docker pull spiped@sha256:6b5f659dcf7ff13d36b6d2f6ace3e0709f4eee888c5b0d6cfaf4f38cd2df9788
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **95.1 KB (95107 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b7ff6af46d8f6d2a6ee115485fef72ecaa3b67879d6e2b434326b14134e83b38`

```dockerfile
```

-	Layers:
	-	`sha256:7f50c2732b10dd5e78a79a62553481b58d9d92fe68207b27d3742f833a06c6a5`  
		Last Modified: Thu, 05 Nov 2026 18:31:20 GMT  
		Size: 80.9 KB (80884 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7d3cf60335290bbd6f70a6eb2e820264e02f1ef240d37c2efaf09586a01f8a9e`  
		Last Modified: Thu, 05 Nov 2026 18:31:20 GMT  
		Size: 14.2 KB (14223 bytes)  
		MIME: application/vnd.in-toto+json

### `spiped:1.6-alpine` - linux; ppc64le

```console
$ docker pull spiped@sha256:c3b74127fd762270ea09516893a3a510f2ea6b8380ec818d941dd4a7fef9982c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.9 MB (3946878 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:61b700e11283501869f4300663854274d43bbadda041f36f3bbb6891966ebaa8`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["spiped"]`

```dockerfile
# Thu, 05 Nov 2026 20:43:48 GMT
ADD alpine-minirootfs-3.24.4-ppc64le.tar.gz / # buildkit
# Thu, 05 Nov 2026 20:43:48 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 23:38:20 GMT
RUN set -x &&	addgroup -S spiped &&	adduser -S -G spiped spiped # buildkit
# Thu, 05 Nov 2026 23:38:25 GMT
RUN apk add --no-cache libssl3 # buildkit
# Thu, 05 Nov 2026 23:38:44 GMT
ENV SPIPED_VERSION=1.6.4 SPIPED_DOWNLOAD_SHA256=424fb4d3769d912b04de43d21cc32748cdfd3121c4f1d26d549992a54678e06a
# Thu, 05 Nov 2026 23:38:44 GMT
RUN set -x &&	apk add --no-cache --virtual .build-deps 		curl 		gcc 		make 		musl-dev 		openssl-dev 		tar &&	curl -fsSL "https://www.tarsnap.com/spiped/spiped-$SPIPED_VERSION.tgz" -o spiped.tar.gz &&	echo "$SPIPED_DOWNLOAD_SHA256 *spiped.tar.gz" |sha256sum -c - &&	mkdir -p /usr/local/src/spiped &&	tar xzf "spiped.tar.gz" -C /usr/local/src/spiped --strip-components=1 &&	rm "spiped.tar.gz" &&	CC=gcc make -C /usr/local/src/spiped &&	make -C /usr/local/src/spiped install &&	rm -rf /usr/local/src/spiped &&	apk del --no-network .build-deps # buildkit
# Thu, 05 Nov 2026 23:38:44 GMT
VOLUME [/spiped]
# Thu, 05 Nov 2026 23:38:45 GMT
WORKDIR /spiped
# Thu, 05 Nov 2026 23:38:45 GMT
COPY *.sh /usr/local/bin/ # buildkit
# Thu, 05 Nov 2026 23:38:45 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 05 Nov 2026 23:38:45 GMT
CMD ["spiped"]
```

-	Layers:
	-	`sha256:63173c91ecfa1a1b450c7163702444fba0c00b8e569a0f194cae56e03a995608`  
		Last Modified: Thu, 05 Nov 2026 20:43:59 GMT  
		Size: 3.8 MB (3821920 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b875e42055c8d6b3aaec97f6a84522e08cdf7023ca5a47f402b8daa7ace993da`  
		Last Modified: Thu, 05 Nov 2026 23:38:55 GMT  
		Size: 960.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:336256a0193a36892fe91c980764cff3ff84622befa5704a4f9b43a4ee5b68d4`  
		Last Modified: Thu, 05 Nov 2026 23:38:55 GMT  
		Size: 8.8 KB (8795 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:efa1948355a9639a5a35a86cd0b34e2dc70214438b051760716501e3adea582e`  
		Last Modified: Thu, 05 Nov 2026 23:38:55 GMT  
		Size: 114.8 KB (114768 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3bda1f7eb51c3167d00d5e47401f03a9e07d7039c865d5e7eef633f9572a431e`  
		Last Modified: Thu, 05 Nov 2026 23:38:55 GMT  
		Size: 96.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:da55f6f39777ca28d8374a3230edf168a0f220873e981c6c48ca066756d97d91`  
		Last Modified: Thu, 05 Nov 2026 23:38:56 GMT  
		Size: 339.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `spiped:1.6-alpine` - unknown; unknown

```console
$ docker pull spiped@sha256:bfb4fdf17be8d322d203e7b8b67fb60c0e09ea2f4247dee2ff9c4fc2c0f913a5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **94.6 KB (94599 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:abc83bb2bbdada5a2f9041b79b683476ca96619264bfc8f172835dc941adfe85`

```dockerfile
```

-	Layers:
	-	`sha256:ddcc8b73c16cc397632839e15fb28bb764aa075907181e0eb66db19c82743c99`  
		Last Modified: Thu, 05 Nov 2026 23:38:55 GMT  
		Size: 80.3 KB (80292 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a05044ae64e9d40114fce788798d1f0aad9e1514dd48da371b89313f45ff8086`  
		Last Modified: Thu, 05 Nov 2026 23:38:55 GMT  
		Size: 14.3 KB (14307 bytes)  
		MIME: application/vnd.in-toto+json

### `spiped:1.6-alpine` - linux; riscv64

```console
$ docker pull spiped@sha256:dadf18f82eee65e3838fd2eb34f8d72ab72772f49aa93db19a0a13d4e3a8fb72
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3690720 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5016a1412ba4ecf671f92adbc6611f14bab16899b6b66da7a9f75a79aeb59f54`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["spiped"]`

```dockerfile
# Sun, 08 Nov 2026 12:33:46 GMT
ADD alpine-minirootfs-3.24.4-riscv64.tar.gz / # buildkit
# Sun, 08 Nov 2026 12:33:46 GMT
CMD ["/bin/sh"]
# Wed, 11 Nov 2026 22:36:03 GMT
RUN set -x &&	addgroup -S spiped &&	adduser -S -G spiped spiped # buildkit
# Wed, 11 Nov 2026 22:36:07 GMT
RUN apk add --no-cache libssl3 # buildkit
# Wed, 11 Nov 2026 22:37:53 GMT
ENV SPIPED_VERSION=1.6.4 SPIPED_DOWNLOAD_SHA256=424fb4d3769d912b04de43d21cc32748cdfd3121c4f1d26d549992a54678e06a
# Wed, 11 Nov 2026 22:37:53 GMT
RUN set -x &&	apk add --no-cache --virtual .build-deps 		curl 		gcc 		make 		musl-dev 		openssl-dev 		tar &&	curl -fsSL "https://www.tarsnap.com/spiped/spiped-$SPIPED_VERSION.tgz" -o spiped.tar.gz &&	echo "$SPIPED_DOWNLOAD_SHA256 *spiped.tar.gz" |sha256sum -c - &&	mkdir -p /usr/local/src/spiped &&	tar xzf "spiped.tar.gz" -C /usr/local/src/spiped --strip-components=1 &&	rm "spiped.tar.gz" &&	CC=gcc make -C /usr/local/src/spiped &&	make -C /usr/local/src/spiped install &&	rm -rf /usr/local/src/spiped &&	apk del --no-network .build-deps # buildkit
# Wed, 11 Nov 2026 22:37:53 GMT
VOLUME [/spiped]
# Wed, 11 Nov 2026 22:37:53 GMT
WORKDIR /spiped
# Wed, 11 Nov 2026 22:37:53 GMT
COPY *.sh /usr/local/bin/ # buildkit
# Wed, 11 Nov 2026 22:37:53 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 11 Nov 2026 22:37:53 GMT
CMD ["spiped"]
```

-	Layers:
	-	`sha256:248497acdc975d47d1d576f068cfa311688b2fc870a859b6631b3538b043c70e`  
		Last Modified: Sun, 08 Nov 2026 12:34:20 GMT  
		Size: 3.6 MB (3580610 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4e05f161df46ae72c8b186f3a9bb5d9ead065043fcddd2b3b4403f0ddddafaa8`  
		Last Modified: Wed, 11 Nov 2026 22:38:24 GMT  
		Size: 952.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:670410ca393732984f1ef705bc50ed09a16cd7c6ac4042388c7ec606981496d7`  
		Last Modified: Wed, 11 Nov 2026 22:38:24 GMT  
		Size: 8.8 KB (8807 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f6d8a2048e856be5d72b4a87a50e558c3932a3ffde819f63f42f6b94a07a4777`  
		Last Modified: Wed, 11 Nov 2026 22:38:25 GMT  
		Size: 99.9 KB (99919 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f7ee1aecd55e1dfeb9366aa3eda304573a03be0f11fce1343e5f306b9a496a07`  
		Last Modified: Wed, 11 Nov 2026 22:38:25 GMT  
		Size: 96.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:02a13d85f57cd29bdd1459de372a2094e5b680f2e76b76ac027cb5b954b3a8de`  
		Last Modified: Wed, 11 Nov 2026 22:38:25 GMT  
		Size: 336.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `spiped:1.6-alpine` - unknown; unknown

```console
$ docker pull spiped@sha256:07f733e4a076be0883af4641a6b32a2035d51bb14ccae8b78097770f77e4deae
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **94.6 KB (94591 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5c8e9ff4b673b2e7f6a4a7ae453381acce021cbef0bd508e7890454319db3ddc`

```dockerfile
```

-	Layers:
	-	`sha256:a536706220e5af9f592ce1db2a95a2a6695925c17bdb68a94b9bd8b07bb14754`  
		Last Modified: Wed, 11 Nov 2026 22:38:24 GMT  
		Size: 80.3 KB (80288 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:40f94b9fc57452f9dcdb95303ba8ac0e5b3f04bc2c3e86bbcf6fa85fea97b27e`  
		Last Modified: Wed, 11 Nov 2026 22:38:24 GMT  
		Size: 14.3 KB (14303 bytes)  
		MIME: application/vnd.in-toto+json

### `spiped:1.6-alpine` - linux; s390x

```console
$ docker pull spiped@sha256:b09f57888b62efc1cbe09acab75f347b92538b3554788d9e04543dfd43b43a55
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.8 MB (3829421 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c27da4bf2cbd844403f63a249fe6a86cddb47f49a6fa6430f5672cb322e14274`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["spiped"]`

```dockerfile
# Thu, 05 Nov 2026 17:59:34 GMT
ADD alpine-minirootfs-3.24.4-s390x.tar.gz / # buildkit
# Thu, 05 Nov 2026 17:59:34 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 19:14:13 GMT
RUN set -x &&	addgroup -S spiped &&	adduser -S -G spiped spiped # buildkit
# Thu, 05 Nov 2026 19:14:14 GMT
RUN apk add --no-cache libssl3 # buildkit
# Thu, 05 Nov 2026 19:14:22 GMT
ENV SPIPED_VERSION=1.6.4 SPIPED_DOWNLOAD_SHA256=424fb4d3769d912b04de43d21cc32748cdfd3121c4f1d26d549992a54678e06a
# Thu, 05 Nov 2026 19:14:22 GMT
RUN set -x &&	apk add --no-cache --virtual .build-deps 		curl 		gcc 		make 		musl-dev 		openssl-dev 		tar &&	curl -fsSL "https://www.tarsnap.com/spiped/spiped-$SPIPED_VERSION.tgz" -o spiped.tar.gz &&	echo "$SPIPED_DOWNLOAD_SHA256 *spiped.tar.gz" |sha256sum -c - &&	mkdir -p /usr/local/src/spiped &&	tar xzf "spiped.tar.gz" -C /usr/local/src/spiped --strip-components=1 &&	rm "spiped.tar.gz" &&	CC=gcc make -C /usr/local/src/spiped &&	make -C /usr/local/src/spiped install &&	rm -rf /usr/local/src/spiped &&	apk del --no-network .build-deps # buildkit
# Thu, 05 Nov 2026 19:14:22 GMT
VOLUME [/spiped]
# Thu, 05 Nov 2026 19:14:22 GMT
WORKDIR /spiped
# Thu, 05 Nov 2026 19:14:23 GMT
COPY *.sh /usr/local/bin/ # buildkit
# Thu, 05 Nov 2026 19:14:23 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 05 Nov 2026 19:14:23 GMT
CMD ["spiped"]
```

-	Layers:
	-	`sha256:f6c87f14eed8192c7e7f03f26f84cfe5203d90e32c61d885929f4567d4731497`  
		Last Modified: Thu, 05 Nov 2026 17:59:43 GMT  
		Size: 3.7 MB (3720670 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aaf905e459948a0f823dff09c6fb4e54324cf9cf736c2beb2a1be4dfbe9dda66`  
		Last Modified: Thu, 05 Nov 2026 19:14:32 GMT  
		Size: 950.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a2ff33e4b9d337e9d280713326a5e8371625c094921391c35517fa7297d2c4e6`  
		Last Modified: Thu, 05 Nov 2026 19:14:32 GMT  
		Size: 8.8 KB (8809 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e1fa783ac66a3f2a6cf773250b6d6be238bea1a4336e6ce63cf4c6983bdd82f5`  
		Last Modified: Thu, 05 Nov 2026 19:14:32 GMT  
		Size: 98.6 KB (98559 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9b7f9044e5d9d66eda59cbaea85817f5d7a2e2ca2e64432d742a8d46d7cdfa84`  
		Last Modified: Thu, 05 Nov 2026 19:14:32 GMT  
		Size: 96.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f7f6d4ee01f72cdf5e63a9c5c10186f476a3af211e45301ce0f23a9d11f341d9`  
		Last Modified: Thu, 05 Nov 2026 19:14:33 GMT  
		Size: 337.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `spiped:1.6-alpine` - unknown; unknown

```console
$ docker pull spiped@sha256:97c0a7161662a2fb8015a6fa218302b603787306deb433a10a1df4456deee4a4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **94.5 KB (94514 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:95915711476b52732e3c71221566386a66e4941d22c85d40865e43f10b9ea0d2`

```dockerfile
```

-	Layers:
	-	`sha256:4590a6964bc71086b68e5b24103a500cd2ed1af028e21d853e9db1c092b785e4`  
		Last Modified: Thu, 05 Nov 2026 19:14:32 GMT  
		Size: 80.3 KB (80258 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c6f1d8bd9114220e9ae5b442e52da6643b78f65ed11772c184a527b21aa5de3d`  
		Last Modified: Thu, 05 Nov 2026 19:14:32 GMT  
		Size: 14.3 KB (14256 bytes)  
		MIME: application/vnd.in-toto+json

## `spiped:1.6.4`

```console
$ docker pull spiped@sha256:470413dd48a58c0b969a2f30d68070f3113ece9edb19b3699d64d97b3370b254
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

### `spiped:1.6.4` - linux; amd64

```console
$ docker pull spiped@sha256:b82ee89600ea18e4be37e968e310b0c9fa1e448bf571242e5ea8e4e6f99cf5b2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **37.0 MB (36983606 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1f6c34d7658a387577164daf5282d821d89c9a6712e389b1196cbedb105e93cf`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["spiped"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:34:03 GMT
RUN set -x &&	groupadd -r spiped &&	useradd -r -g spiped spiped # buildkit
# Sat, 19 Dec 2026 02:34:05 GMT
RUN export DEBIAN_FRONTEND="noninteractive" &&	set -x &&	apt-get update &&	apt-get install -y libssl3t64 --no-install-recommends &&	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:34:27 GMT
ENV SPIPED_VERSION=1.6.4 SPIPED_DOWNLOAD_SHA256=424fb4d3769d912b04de43d21cc32748cdfd3121c4f1d26d549992a54678e06a
# Sat, 19 Dec 2026 02:34:27 GMT
RUN export DEBIAN_FRONTEND="noninteractive" &&	set -x &&	buildDeps='libssl-dev libc-dev gcc make curl ca-certificates' &&	apt-get update &&	apt-get install -y $buildDeps --no-install-recommends &&	rm -rf /var/lib/apt/lists/* &&	curl -fsSL "https://www.tarsnap.com/spiped/spiped-$SPIPED_VERSION.tgz" -o spiped.tar.gz &&	echo "$SPIPED_DOWNLOAD_SHA256 *spiped.tar.gz" |sha256sum -c - &&	mkdir -p /usr/local/src/spiped &&	tar xzf "spiped.tar.gz" -C /usr/local/src/spiped --strip-components=1 &&	rm "spiped.tar.gz" &&	CC=gcc make -C /usr/local/src/spiped &&	make -C /usr/local/src/spiped install &&	rm -rf /usr/local/src/spiped &&	apt-get purge -y --auto-remove $buildDeps # buildkit
# Sat, 19 Dec 2026 02:34:27 GMT
VOLUME [/spiped]
# Sat, 19 Dec 2026 02:34:28 GMT
WORKDIR /spiped
# Sat, 19 Dec 2026 02:34:28 GMT
COPY *.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:34:28 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:34:28 GMT
CMD ["spiped"]
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d64af4b1eda9354380f2cd80c3f676bb21dad07074b3267c5af4439d96013281`  
		Last Modified: Sat, 19 Dec 2026 02:34:34 GMT  
		Size: 1.1 KB (1106 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:60d1c6ecb639f520a791740df20f6f2e521846db02894b14189b36dd9e49cc89`  
		Last Modified: Sat, 19 Dec 2026 02:34:35 GMT  
		Size: 943.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:535c852636a080bdb6ce7126a42b4ffca1efc8b23d26df23d1a107a8e0d04670`  
		Last Modified: Sat, 19 Dec 2026 02:34:35 GMT  
		Size: 7.1 MB (7051308 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:108fd22775c77efde96de0b1000ab10a7ec801c62e12894ac0baf7c802d068d7`  
		Last Modified: Sat, 19 Dec 2026 02:34:35 GMT  
		Size: 96.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e2173018b388d7454da4c22a319228e37b0cc5100bb35cf27e3f0fecc04232a6`  
		Last Modified: Sat, 19 Dec 2026 02:34:35 GMT  
		Size: 338.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `spiped:1.6.4` - unknown; unknown

```console
$ docker pull spiped@sha256:3060b099aaca9d103c9ec167299d8b58a3315b02e83a0df7b08aa64453144276
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3661415 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:241a72cc060f650e6fec6a3e9b3ce824ea74ceba87f45eaf5f089055bd18b5d2`

```dockerfile
```

-	Layers:
	-	`sha256:788105d667208e4acc396e412c997be27ce8f059e8bf7be0afdbcc7673fcdd82`  
		Last Modified: Sat, 19 Dec 2026 02:34:35 GMT  
		Size: 3.6 MB (3646433 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:348f1111007fac5111ae07604e97b1cef2158922882a326507fb17927bfa4fc0`  
		Last Modified: Sat, 19 Dec 2026 02:34:34 GMT  
		Size: 15.0 KB (14982 bytes)  
		MIME: application/vnd.in-toto+json

### `spiped:1.6.4` - linux; arm variant v5

```console
$ docker pull spiped@sha256:2d41fcc7a2bc7618d711e4dca5e86b5736cf0bc10188b3725fe84215a28b4c28
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **33.9 MB (33892770 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:79f20e393eea6f4de9f4a47191886f3ef19d59a4ea5ac59a5734ec58b1b6a327`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["spiped"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armel' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:39:37 GMT
RUN set -x &&	groupadd -r spiped &&	useradd -r -g spiped spiped # buildkit
# Sat, 19 Dec 2026 02:39:42 GMT
RUN export DEBIAN_FRONTEND="noninteractive" &&	set -x &&	apt-get update &&	apt-get install -y libssl3t64 --no-install-recommends &&	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:40:10 GMT
ENV SPIPED_VERSION=1.6.4 SPIPED_DOWNLOAD_SHA256=424fb4d3769d912b04de43d21cc32748cdfd3121c4f1d26d549992a54678e06a
# Sat, 19 Dec 2026 02:40:10 GMT
RUN export DEBIAN_FRONTEND="noninteractive" &&	set -x &&	buildDeps='libssl-dev libc-dev gcc make curl ca-certificates' &&	apt-get update &&	apt-get install -y $buildDeps --no-install-recommends &&	rm -rf /var/lib/apt/lists/* &&	curl -fsSL "https://www.tarsnap.com/spiped/spiped-$SPIPED_VERSION.tgz" -o spiped.tar.gz &&	echo "$SPIPED_DOWNLOAD_SHA256 *spiped.tar.gz" |sha256sum -c - &&	mkdir -p /usr/local/src/spiped &&	tar xzf "spiped.tar.gz" -C /usr/local/src/spiped --strip-components=1 &&	rm "spiped.tar.gz" &&	CC=gcc make -C /usr/local/src/spiped &&	make -C /usr/local/src/spiped install &&	rm -rf /usr/local/src/spiped &&	apt-get purge -y --auto-remove $buildDeps # buildkit
# Sat, 19 Dec 2026 02:40:10 GMT
VOLUME [/spiped]
# Sat, 19 Dec 2026 02:40:10 GMT
WORKDIR /spiped
# Sat, 19 Dec 2026 02:40:10 GMT
COPY *.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:40:10 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:40:10 GMT
CMD ["spiped"]
```

-	Layers:
	-	`sha256:3d0dabce55fb6fcd7ffd88ac78361d9c054eb1f9df99ca2b138f247463822874`  
		Last Modified: Sat, 19 Dec 2026 01:14:59 GMT  
		Size: 28.1 MB (28096397 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3cccee71722e97f947792d1acac84c3521e5ec3193ee2ab5a16c6d7a83b0e270`  
		Last Modified: Sat, 19 Dec 2026 02:40:17 GMT  
		Size: 1.1 KB (1107 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f230aa040de3e1efdb10d7cf27d87f70c34f76abf841f12ed97a8ba64a44f3b3`  
		Last Modified: Sat, 19 Dec 2026 02:40:17 GMT  
		Size: 943.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:039091eb5c4c9f25749b2e9824f0e0257d618a238a0a96b452a263d647be487b`  
		Last Modified: Sat, 19 Dec 2026 02:40:18 GMT  
		Size: 5.8 MB (5793889 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:825be0f48c6ebcfe7680755aaf8e359391ab4bb0059801204da8a4466a01170b`  
		Last Modified: Sat, 19 Dec 2026 02:40:17 GMT  
		Size: 96.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fff4acf7d6ec24b30ed9e94e8b252d621ade8c850ea4e86ddbc92475102efb2e`  
		Last Modified: Sat, 19 Dec 2026 02:40:18 GMT  
		Size: 338.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `spiped:1.6.4` - unknown; unknown

```console
$ docker pull spiped@sha256:b5948177eb51a0ec11845a36f1ab3bc9b4c49d285ed95799f4380aa3294d6147
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3655976 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7b15947e1b50be1cc75f07d3e2c5d4e8d4c9936d0fe9fa15fb7ac799a1472379`

```dockerfile
```

-	Layers:
	-	`sha256:6a2f68db9c6a3f5d8a1c51d704e8f260b7e445d2e5541ae2455bd0dee1eb6dd6`  
		Last Modified: Sat, 19 Dec 2026 02:40:18 GMT  
		Size: 3.6 MB (3640889 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:835603cd1c93a91e7402c92b6f2569db3652270bb60180371fb7938ca9568f41`  
		Last Modified: Sat, 19 Dec 2026 02:40:17 GMT  
		Size: 15.1 KB (15087 bytes)  
		MIME: application/vnd.in-toto+json

### `spiped:1.6.4` - linux; arm variant v7

```console
$ docker pull spiped@sha256:6fd0acf5c1e872b8fa64e115b8061bab493a6e82e3d33e65c58db920f9786256
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **31.9 MB (31939931 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a963aaaa409eea596dc4ea7c31e8583107bfa4af2743c6d4a4b9efd53694f1c6`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["spiped"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:18:25 GMT
RUN set -x &&	groupadd -r spiped &&	useradd -r -g spiped spiped # buildkit
# Sat, 19 Dec 2026 03:18:28 GMT
RUN export DEBIAN_FRONTEND="noninteractive" &&	set -x &&	apt-get update &&	apt-get install -y libssl3t64 --no-install-recommends &&	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:18:50 GMT
ENV SPIPED_VERSION=1.6.4 SPIPED_DOWNLOAD_SHA256=424fb4d3769d912b04de43d21cc32748cdfd3121c4f1d26d549992a54678e06a
# Sat, 19 Dec 2026 03:18:50 GMT
RUN export DEBIAN_FRONTEND="noninteractive" &&	set -x &&	buildDeps='libssl-dev libc-dev gcc make curl ca-certificates' &&	apt-get update &&	apt-get install -y $buildDeps --no-install-recommends &&	rm -rf /var/lib/apt/lists/* &&	curl -fsSL "https://www.tarsnap.com/spiped/spiped-$SPIPED_VERSION.tgz" -o spiped.tar.gz &&	echo "$SPIPED_DOWNLOAD_SHA256 *spiped.tar.gz" |sha256sum -c - &&	mkdir -p /usr/local/src/spiped &&	tar xzf "spiped.tar.gz" -C /usr/local/src/spiped --strip-components=1 &&	rm "spiped.tar.gz" &&	CC=gcc make -C /usr/local/src/spiped &&	make -C /usr/local/src/spiped install &&	rm -rf /usr/local/src/spiped &&	apt-get purge -y --auto-remove $buildDeps # buildkit
# Sat, 19 Dec 2026 03:18:50 GMT
VOLUME [/spiped]
# Sat, 19 Dec 2026 03:18:50 GMT
WORKDIR /spiped
# Sat, 19 Dec 2026 03:18:50 GMT
COPY *.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 03:18:50 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 03:18:50 GMT
CMD ["spiped"]
```

-	Layers:
	-	`sha256:67ddc0e63a62f9370b2107407107cd4b1bc90be9db4d27a74cd0283f1beac1d2`  
		Last Modified: Sat, 19 Dec 2026 01:15:40 GMT  
		Size: 26.3 MB (26348740 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7df85919eb702f9ec5efd8535bf5d60d7acccefcd4515892490eb7bcbdfade93`  
		Last Modified: Sat, 19 Dec 2026 03:18:57 GMT  
		Size: 1.1 KB (1105 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9851383995f6f1acbb57744d99f41996fc0d24c8e137d39122379a47540e5909`  
		Last Modified: Sat, 19 Dec 2026 03:18:57 GMT  
		Size: 941.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ad13c24fd4c45cc4a9047a227dcb044d64d0fd4f1da48d60d86a7be9e5e80072`  
		Last Modified: Sat, 19 Dec 2026 03:18:57 GMT  
		Size: 5.6 MB (5588713 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:14a8b425fca64be6df84b96559a31358f996d54f3403e39ee4c6b105b49ecae4`  
		Last Modified: Sat, 19 Dec 2026 03:18:57 GMT  
		Size: 96.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e84d0867a831a3cdcc883bb16213df6bf1ef4a53eb8fb802ce913a060b901306`  
		Last Modified: Sat, 19 Dec 2026 03:18:58 GMT  
		Size: 336.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `spiped:1.6.4` - unknown; unknown

```console
$ docker pull spiped@sha256:4e530ed1423146ccc974d6ae477dbd4e098b4116f9a0be32b66edbfb5751dda2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3653638 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:55c3da541fc28487bee1b2105eb67a3e4cd3ea5c42c3a53f4d11220ae8bee260`

```dockerfile
```

-	Layers:
	-	`sha256:83b1694f8de36dd7ce7fc72a88355717d89501a36da78cd1aa9c43f196429b88`  
		Last Modified: Sat, 19 Dec 2026 03:18:57 GMT  
		Size: 3.6 MB (3638551 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:11c496f6c0e4917f3e1dbdd92a4e97c36e02c3b753cc030694a8e784f3746361`  
		Last Modified: Sat, 19 Dec 2026 03:18:57 GMT  
		Size: 15.1 KB (15087 bytes)  
		MIME: application/vnd.in-toto+json

### `spiped:1.6.4` - linux; arm64 variant v8

```console
$ docker pull spiped@sha256:a2c5596f032383c56312a654a66097d599b7cee5152f8f4a107c8cdf786ab4ec
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **36.5 MB (36525969 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6453bc0bfb8b3fd30388c16849aafeabb7f1b05bd34095e91d256dd06cc3551d`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["spiped"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:38:09 GMT
RUN set -x &&	groupadd -r spiped &&	useradd -r -g spiped spiped # buildkit
# Sat, 19 Dec 2026 02:38:11 GMT
RUN export DEBIAN_FRONTEND="noninteractive" &&	set -x &&	apt-get update &&	apt-get install -y libssl3t64 --no-install-recommends &&	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:38:34 GMT
ENV SPIPED_VERSION=1.6.4 SPIPED_DOWNLOAD_SHA256=424fb4d3769d912b04de43d21cc32748cdfd3121c4f1d26d549992a54678e06a
# Sat, 19 Dec 2026 02:38:34 GMT
RUN export DEBIAN_FRONTEND="noninteractive" &&	set -x &&	buildDeps='libssl-dev libc-dev gcc make curl ca-certificates' &&	apt-get update &&	apt-get install -y $buildDeps --no-install-recommends &&	rm -rf /var/lib/apt/lists/* &&	curl -fsSL "https://www.tarsnap.com/spiped/spiped-$SPIPED_VERSION.tgz" -o spiped.tar.gz &&	echo "$SPIPED_DOWNLOAD_SHA256 *spiped.tar.gz" |sha256sum -c - &&	mkdir -p /usr/local/src/spiped &&	tar xzf "spiped.tar.gz" -C /usr/local/src/spiped --strip-components=1 &&	rm "spiped.tar.gz" &&	CC=gcc make -C /usr/local/src/spiped &&	make -C /usr/local/src/spiped install &&	rm -rf /usr/local/src/spiped &&	apt-get purge -y --auto-remove $buildDeps # buildkit
# Sat, 19 Dec 2026 02:38:34 GMT
VOLUME [/spiped]
# Sat, 19 Dec 2026 02:38:34 GMT
WORKDIR /spiped
# Sat, 19 Dec 2026 02:38:34 GMT
COPY *.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:38:34 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:38:34 GMT
CMD ["spiped"]
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cd2f377419e4927d3d38ecd3053d254be2f1f3c19d08c18e160a7cc904eeb1e4`  
		Last Modified: Sat, 19 Dec 2026 02:38:41 GMT  
		Size: 1.1 KB (1107 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c56a2c87fc83dca2efa109e6916a7b481749945e708fb641cac7b68ca5cabdc0`  
		Last Modified: Sat, 19 Dec 2026 02:38:41 GMT  
		Size: 942.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6ae2c113cc4b7ada62f7184d106e21271470d3e0b4bf06fc465417ee91670ec5`  
		Last Modified: Sat, 19 Dec 2026 02:38:41 GMT  
		Size: 6.2 MB (6239195 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e085508458157622a47d35a48dd180c7a53961cc6ef5b80c9411e4d4def0b825`  
		Last Modified: Sat, 19 Dec 2026 02:38:41 GMT  
		Size: 96.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:11d4edd485018b655a1b8e3ab5d49b735f53953b1ac0cbf276778f30d075f38c`  
		Last Modified: Sat, 19 Dec 2026 02:38:42 GMT  
		Size: 338.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `spiped:1.6.4` - unknown; unknown

```console
$ docker pull spiped@sha256:efe9ec231e5b41d5785cfbe6b2f2017f8c0225a542d8af52fc93413aee980f67
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3656643 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:371017bb3977cc449f39a97ac64e5b6ce305c72bdab33f5c6ac65c9eb42b05a3`

```dockerfile
```

-	Layers:
	-	`sha256:cbee3fa9e6f562ed787d5e6ad162e6ec69a79d5c62ea9b59220b69604318eea7`  
		Last Modified: Sat, 19 Dec 2026 02:38:41 GMT  
		Size: 3.6 MB (3641527 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2ad17b79d9ff085f040e44976fa1edbb9e70da75d70f068960c62b27ed085f52`  
		Last Modified: Sat, 19 Dec 2026 02:38:41 GMT  
		Size: 15.1 KB (15116 bytes)  
		MIME: application/vnd.in-toto+json

### `spiped:1.6.4` - linux; 386

```console
$ docker pull spiped@sha256:16a06c0b08f793f9c84e5fe3e2c7e3d10b98574a2a034c85917589390e2b8391
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **37.9 MB (37894240 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c6893668f31a202e75733ed05a9d39396f4c9c6db0bff97bae399412a3c3e73e`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["spiped"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:42:56 GMT
RUN set -x &&	groupadd -r spiped &&	useradd -r -g spiped spiped # buildkit
# Sat, 19 Dec 2026 02:42:59 GMT
RUN export DEBIAN_FRONTEND="noninteractive" &&	set -x &&	apt-get update &&	apt-get install -y libssl3t64 --no-install-recommends &&	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:43:25 GMT
ENV SPIPED_VERSION=1.6.4 SPIPED_DOWNLOAD_SHA256=424fb4d3769d912b04de43d21cc32748cdfd3121c4f1d26d549992a54678e06a
# Sat, 19 Dec 2026 02:43:25 GMT
RUN export DEBIAN_FRONTEND="noninteractive" &&	set -x &&	buildDeps='libssl-dev libc-dev gcc make curl ca-certificates' &&	apt-get update &&	apt-get install -y $buildDeps --no-install-recommends &&	rm -rf /var/lib/apt/lists/* &&	curl -fsSL "https://www.tarsnap.com/spiped/spiped-$SPIPED_VERSION.tgz" -o spiped.tar.gz &&	echo "$SPIPED_DOWNLOAD_SHA256 *spiped.tar.gz" |sha256sum -c - &&	mkdir -p /usr/local/src/spiped &&	tar xzf "spiped.tar.gz" -C /usr/local/src/spiped --strip-components=1 &&	rm "spiped.tar.gz" &&	CC=gcc make -C /usr/local/src/spiped &&	make -C /usr/local/src/spiped install &&	rm -rf /usr/local/src/spiped &&	apt-get purge -y --auto-remove $buildDeps # buildkit
# Sat, 19 Dec 2026 02:43:25 GMT
VOLUME [/spiped]
# Sat, 19 Dec 2026 02:43:25 GMT
WORKDIR /spiped
# Sat, 19 Dec 2026 02:43:25 GMT
COPY *.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:43:25 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:43:25 GMT
CMD ["spiped"]
```

-	Layers:
	-	`sha256:fa3b425bceec8c30f26c22d8a5db7c56ee56338a3482a586601cac5c53df26c6`  
		Last Modified: Sat, 19 Dec 2026 01:16:48 GMT  
		Size: 31.4 MB (31445065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:711928e4005e04df2d08e86e98acbcd9e1ffa7a296756a7c228811448dcaa439`  
		Last Modified: Sat, 19 Dec 2026 02:43:31 GMT  
		Size: 1.1 KB (1104 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2471540bab008833cb5311839989b73ca3cb15ffc8a665d2e8a8666e4d0c7848`  
		Last Modified: Sat, 19 Dec 2026 02:43:31 GMT  
		Size: 945.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a533c42106c01bbf6f3daf62c11831ab2b856899dc02d6b9b016dc0d464352de`  
		Last Modified: Sat, 19 Dec 2026 02:43:32 GMT  
		Size: 6.4 MB (6446691 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:485f2b8a91f6f94388269f5d2ac52a1d5d1a8b39cd22f0689edc801cb0a7735c`  
		Last Modified: Sat, 19 Dec 2026 02:43:31 GMT  
		Size: 96.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a16059a7a130b159745fed5ff71e22f5d5f35f28d6b715e29c47b77ad524bfb1`  
		Last Modified: Sat, 19 Dec 2026 02:43:32 GMT  
		Size: 339.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `spiped:1.6.4` - unknown; unknown

```console
$ docker pull spiped@sha256:99e20d8a1a91014abb8e3216a3da324fb2ee2447834c214f10668e2e9260fa65
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3655422 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6c149ad707844c04c37b860e3c2110b9c69798f36d37019b580537b483b75472`

```dockerfile
```

-	Layers:
	-	`sha256:7bc0ad969d5dd0d91adf52827a27eee542c3303f0585b9efe2d0e57bab2f77d8`  
		Last Modified: Sat, 19 Dec 2026 02:43:31 GMT  
		Size: 3.6 MB (3640476 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:cb10d4452e4a361da2d1bf5dba4c46dfd0b3a2c43c0634dc8ee118b7f80cf6f8`  
		Last Modified: Sat, 19 Dec 2026 02:43:31 GMT  
		Size: 14.9 KB (14946 bytes)  
		MIME: application/vnd.in-toto+json

### `spiped:1.6.4` - linux; ppc64le

```console
$ docker pull spiped@sha256:0907bc295ca4c601ff22fe7a4a9ebe4ba1e67b78078103f7e8b5bba0f1599e8c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **40.6 MB (40589681 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:62839e2abbee63d37e6acda6ffd291b5aba054c27da0826d5a5fb3f928794e5d`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["spiped"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 10:13:24 GMT
RUN set -x &&	groupadd -r spiped &&	useradd -r -g spiped spiped # buildkit
# Sat, 19 Dec 2026 10:13:29 GMT
RUN export DEBIAN_FRONTEND="noninteractive" &&	set -x &&	apt-get update &&	apt-get install -y libssl3t64 --no-install-recommends &&	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 10:14:15 GMT
ENV SPIPED_VERSION=1.6.4 SPIPED_DOWNLOAD_SHA256=424fb4d3769d912b04de43d21cc32748cdfd3121c4f1d26d549992a54678e06a
# Sat, 19 Dec 2026 10:14:15 GMT
RUN export DEBIAN_FRONTEND="noninteractive" &&	set -x &&	buildDeps='libssl-dev libc-dev gcc make curl ca-certificates' &&	apt-get update &&	apt-get install -y $buildDeps --no-install-recommends &&	rm -rf /var/lib/apt/lists/* &&	curl -fsSL "https://www.tarsnap.com/spiped/spiped-$SPIPED_VERSION.tgz" -o spiped.tar.gz &&	echo "$SPIPED_DOWNLOAD_SHA256 *spiped.tar.gz" |sha256sum -c - &&	mkdir -p /usr/local/src/spiped &&	tar xzf "spiped.tar.gz" -C /usr/local/src/spiped --strip-components=1 &&	rm "spiped.tar.gz" &&	CC=gcc make -C /usr/local/src/spiped &&	make -C /usr/local/src/spiped install &&	rm -rf /usr/local/src/spiped &&	apt-get purge -y --auto-remove $buildDeps # buildkit
# Sat, 19 Dec 2026 10:14:15 GMT
VOLUME [/spiped]
# Sat, 19 Dec 2026 10:14:15 GMT
WORKDIR /spiped
# Sat, 19 Dec 2026 10:14:16 GMT
COPY *.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 10:14:16 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 10:14:16 GMT
CMD ["spiped"]
```

-	Layers:
	-	`sha256:a00ffc9f1441bd3e97b65fb4fe3c14a6963af981adf5b5b920791a131eb2384a`  
		Last Modified: Sat, 19 Dec 2026 01:18:24 GMT  
		Size: 33.7 MB (33738339 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2ecc4859f72fe914c5aec6ffbfd354640bbf8b4289bf0bfeeaeebe73117290bf`  
		Last Modified: Sat, 19 Dec 2026 10:14:31 GMT  
		Size: 1.1 KB (1106 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f186e59500f36fb2e087d5b009776109815f6db2075bd837af4a6d376a0d99f`  
		Last Modified: Sat, 19 Dec 2026 10:14:30 GMT  
		Size: 948.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fe511be2ed65b9018a5e1836b99bebc739919d45cef83b12df740f49bac32674`  
		Last Modified: Sat, 19 Dec 2026 10:14:31 GMT  
		Size: 6.8 MB (6848853 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:54e26768764dbdfdf8a53ef0e71b74cb954041f7f52791630f6a7886840455be`  
		Last Modified: Sat, 19 Dec 2026 10:14:31 GMT  
		Size: 96.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0dd2d8b9769c629aa1b20249ed5eb43a24555d5a53b40c3ceeb463a9b165cdbf`  
		Last Modified: Sat, 19 Dec 2026 10:14:32 GMT  
		Size: 339.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `spiped:1.6.4` - unknown; unknown

```console
$ docker pull spiped@sha256:b639eef31958eaef3d026ffe2410585abe946bd5241c39edd39f05ab4431e3c3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3657372 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dcbfb7436c28cf2d14a40106dfe0c4c0a035fb1e19f94554f114ec19a076f638`

```dockerfile
```

-	Layers:
	-	`sha256:616d318ec0940a24b41a308cd9f184052190b7b9a955909a30e14ecfabb4ee39`  
		Last Modified: Sat, 19 Dec 2026 10:14:31 GMT  
		Size: 3.6 MB (3642343 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:caf981268d692f6525c10356cefe41d234182d5cb7e1cf49b9656ee740774916`  
		Last Modified: Sat, 19 Dec 2026 10:14:30 GMT  
		Size: 15.0 KB (15029 bytes)  
		MIME: application/vnd.in-toto+json

### `spiped:1.6.4` - linux; riscv64

```console
$ docker pull spiped@sha256:1b534d57c908b807dae556817abfb6024c5b9ee05948c55139e7d00fbc772c4a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **37.7 MB (37686119 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b9d59be3d80a4aed1d1e80e547878479419bed73217137dadf3ac63eeb05eda3`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["spiped"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'trixie' '@1795392000'
# Thu, 26 Nov 2026 23:55:19 GMT
RUN set -x &&	groupadd -r spiped &&	useradd -r -g spiped spiped # buildkit
# Thu, 26 Nov 2026 23:55:54 GMT
RUN export DEBIAN_FRONTEND="noninteractive" &&	set -x &&	apt-get update &&	apt-get install -y libssl3t64 --no-install-recommends &&	rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 26 Nov 2026 23:59:07 GMT
ENV SPIPED_VERSION=1.6.4 SPIPED_DOWNLOAD_SHA256=424fb4d3769d912b04de43d21cc32748cdfd3121c4f1d26d549992a54678e06a
# Thu, 26 Nov 2026 23:59:07 GMT
RUN export DEBIAN_FRONTEND="noninteractive" &&	set -x &&	buildDeps='libssl-dev libc-dev gcc make curl ca-certificates' &&	apt-get update &&	apt-get install -y $buildDeps --no-install-recommends &&	rm -rf /var/lib/apt/lists/* &&	curl -fsSL "https://www.tarsnap.com/spiped/spiped-$SPIPED_VERSION.tgz" -o spiped.tar.gz &&	echo "$SPIPED_DOWNLOAD_SHA256 *spiped.tar.gz" |sha256sum -c - &&	mkdir -p /usr/local/src/spiped &&	tar xzf "spiped.tar.gz" -C /usr/local/src/spiped --strip-components=1 &&	rm "spiped.tar.gz" &&	CC=gcc make -C /usr/local/src/spiped &&	make -C /usr/local/src/spiped install &&	rm -rf /usr/local/src/spiped &&	apt-get purge -y --auto-remove $buildDeps # buildkit
# Thu, 26 Nov 2026 23:59:07 GMT
VOLUME [/spiped]
# Thu, 26 Nov 2026 23:59:07 GMT
WORKDIR /spiped
# Thu, 26 Nov 2026 23:59:07 GMT
COPY *.sh /usr/local/bin/ # buildkit
# Thu, 26 Nov 2026 23:59:07 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 26 Nov 2026 23:59:07 GMT
CMD ["spiped"]
```

-	Layers:
	-	`sha256:b07b5cc48f273ac97ec9a206cde2c52bcddea72c7c92bb45fdccce25449d7ee7`  
		Last Modified: Tue, 24 Nov 2026 03:57:16 GMT  
		Size: 28.3 MB (28333648 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ab0eaa67362247ed839a5c46547bcc3e8ed73ec9562a37de981ad096fa903b19`  
		Last Modified: Fri, 27 Nov 2026 00:00:22 GMT  
		Size: 1.1 KB (1104 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8e69bbdaecd822d83f57cc97e0fdcb6ea9e17a3df8d58aa25cc1f5b9b24c359a`  
		Last Modified: Fri, 27 Nov 2026 00:00:23 GMT  
		Size: 824.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:763e467ce11a86a91c9714bf6a237d6e0fc8f1a0deb244b8168c93b0e3abd285`  
		Last Modified: Fri, 27 Nov 2026 00:00:24 GMT  
		Size: 9.4 MB (9350109 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:709e1f6e8bcead6e728b1db06e90b802b409740422bd996f00a5f0746c96a7a9`  
		Last Modified: Fri, 27 Nov 2026 00:00:22 GMT  
		Size: 96.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:55b01397df808d48e34d706fb79b7b76cd42c09387945ba5562757f55da1b6b4`  
		Last Modified: Fri, 27 Nov 2026 00:00:23 GMT  
		Size: 338.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `spiped:1.6.4` - unknown; unknown

```console
$ docker pull spiped@sha256:137e0b06f912f6e7517ae362b214ac4ee04a49d5b14c81feabacb4f4d3332818
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.6 MB (3635249 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a2759d769a21219b3569e2e15149cfbb29d395465c53971448ac375b9cb258d7`

```dockerfile
```

-	Layers:
	-	`sha256:e286a2ebfa6167c89237296f0d8f8e315c57439bef231c4b17b095c143196029`  
		Last Modified: Fri, 27 Nov 2026 00:00:23 GMT  
		Size: 3.6 MB (3620219 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:42578de6a249a0a65175a334b2ee061a267d377806ae915c424b84f59cfeb2a2`  
		Last Modified: Fri, 27 Nov 2026 00:00:23 GMT  
		Size: 15.0 KB (15030 bytes)  
		MIME: application/vnd.in-toto+json

### `spiped:1.6.4` - linux; s390x

```console
$ docker pull spiped@sha256:ce900f9f72fcd797f4bfe284fc5a250050f44e98e5a0ef5d971dafbf931e97db
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **36.1 MB (36123574 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:848c24b506d2663c0820a30acd0f67888e17b6dce75854aac2a6f621eed18670`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["spiped"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:20:02 GMT
RUN set -x &&	groupadd -r spiped &&	useradd -r -g spiped spiped # buildkit
# Sat, 19 Dec 2026 03:20:05 GMT
RUN export DEBIAN_FRONTEND="noninteractive" &&	set -x &&	apt-get update &&	apt-get install -y libssl3t64 --no-install-recommends &&	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:20:32 GMT
ENV SPIPED_VERSION=1.6.4 SPIPED_DOWNLOAD_SHA256=424fb4d3769d912b04de43d21cc32748cdfd3121c4f1d26d549992a54678e06a
# Sat, 19 Dec 2026 03:20:32 GMT
RUN export DEBIAN_FRONTEND="noninteractive" &&	set -x &&	buildDeps='libssl-dev libc-dev gcc make curl ca-certificates' &&	apt-get update &&	apt-get install -y $buildDeps --no-install-recommends &&	rm -rf /var/lib/apt/lists/* &&	curl -fsSL "https://www.tarsnap.com/spiped/spiped-$SPIPED_VERSION.tgz" -o spiped.tar.gz &&	echo "$SPIPED_DOWNLOAD_SHA256 *spiped.tar.gz" |sha256sum -c - &&	mkdir -p /usr/local/src/spiped &&	tar xzf "spiped.tar.gz" -C /usr/local/src/spiped --strip-components=1 &&	rm "spiped.tar.gz" &&	CC=gcc make -C /usr/local/src/spiped &&	make -C /usr/local/src/spiped install &&	rm -rf /usr/local/src/spiped &&	apt-get purge -y --auto-remove $buildDeps # buildkit
# Sat, 19 Dec 2026 03:20:32 GMT
VOLUME [/spiped]
# Sat, 19 Dec 2026 03:20:32 GMT
WORKDIR /spiped
# Sat, 19 Dec 2026 03:20:32 GMT
COPY *.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 03:20:32 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 03:20:32 GMT
CMD ["spiped"]
```

-	Layers:
	-	`sha256:f125d8b13baf3a55a16153639c3289f9c3c054b56d62c9ffad887c39f55b6ce5`  
		Last Modified: Sat, 19 Dec 2026 01:16:26 GMT  
		Size: 30.0 MB (29994235 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:53875bc9c10c61e994b957639ee10e605276672b98055e81c409d1c64abea019`  
		Last Modified: Sat, 19 Dec 2026 03:20:46 GMT  
		Size: 1.1 KB (1110 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d4987b694149d29d415d44fc8dcd8c5bca50bb662ea5c770fa915c7092aec62e`  
		Last Modified: Sat, 19 Dec 2026 03:20:46 GMT  
		Size: 948.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a6acf74a526859735c4e4b4e91c84c882194591f90e4d14df73bd56c167e4b9d`  
		Last Modified: Sat, 19 Dec 2026 03:20:46 GMT  
		Size: 6.1 MB (6126853 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b0910bd69e73bb2e4db1f7c1827b3c6df68cbd2088601d8c200cced5525820e1`  
		Last Modified: Sat, 19 Dec 2026 03:20:46 GMT  
		Size: 93.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:56718d5bed0941766d5781268a22a7968d43190a4bb5c106d00b69c1e24e42cf`  
		Last Modified: Sat, 19 Dec 2026 03:20:46 GMT  
		Size: 335.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `spiped:1.6.4` - unknown; unknown

```console
$ docker pull spiped@sha256:a03c29ba80fd79189d5ffbb0639da6312652068bf76d8ce4f26ec5ff6027ea62
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3653776 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:95d6b7da3e4f2b305526716265dd33493998e34360cb4658de96b3355b011c6a`

```dockerfile
```

-	Layers:
	-	`sha256:0192104c951980767a2bf27e1a3497351d867af8d7c463fe8a0162f5c5914ba6`  
		Last Modified: Sat, 19 Dec 2026 03:20:46 GMT  
		Size: 3.6 MB (3638795 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:cadf57e181438f0a588bbb935a51dc4859f4c875efecaa6aaf7c37ca72b7439e`  
		Last Modified: Sat, 19 Dec 2026 03:20:46 GMT  
		Size: 15.0 KB (14981 bytes)  
		MIME: application/vnd.in-toto+json

## `spiped:1.6.4-alpine`

```console
$ docker pull spiped@sha256:7acba2c58083cf5246e055818bd95932bb6a26851e0123543a3c4b9681a07061
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 16
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v6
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

### `spiped:1.6.4-alpine` - linux; amd64

```console
$ docker pull spiped@sha256:c8814ead20dd0135d43845bdb606434de17dd4d8394a77db82f8cd1419bbf4de
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.0 MB (3974747 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:017cf7a2498139d32c92843ec0042267d9ed0f5b9be74a16bd1e73a9d88f0d0b`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["spiped"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:28 GMT
ADD alpine-minirootfs-3.24.4-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:28 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 19:11:09 GMT
RUN set -x &&	addgroup -S spiped &&	adduser -S -G spiped spiped # buildkit
# Thu, 05 Nov 2026 19:11:10 GMT
RUN apk add --no-cache libssl3 # buildkit
# Thu, 05 Nov 2026 19:11:20 GMT
ENV SPIPED_VERSION=1.6.4 SPIPED_DOWNLOAD_SHA256=424fb4d3769d912b04de43d21cc32748cdfd3121c4f1d26d549992a54678e06a
# Thu, 05 Nov 2026 19:11:20 GMT
RUN set -x &&	apk add --no-cache --virtual .build-deps 		curl 		gcc 		make 		musl-dev 		openssl-dev 		tar &&	curl -fsSL "https://www.tarsnap.com/spiped/spiped-$SPIPED_VERSION.tgz" -o spiped.tar.gz &&	echo "$SPIPED_DOWNLOAD_SHA256 *spiped.tar.gz" |sha256sum -c - &&	mkdir -p /usr/local/src/spiped &&	tar xzf "spiped.tar.gz" -C /usr/local/src/spiped --strip-components=1 &&	rm "spiped.tar.gz" &&	CC=gcc make -C /usr/local/src/spiped &&	make -C /usr/local/src/spiped install &&	rm -rf /usr/local/src/spiped &&	apk del --no-network .build-deps # buildkit
# Thu, 05 Nov 2026 19:11:20 GMT
VOLUME [/spiped]
# Thu, 05 Nov 2026 19:11:20 GMT
WORKDIR /spiped
# Thu, 05 Nov 2026 19:11:20 GMT
COPY *.sh /usr/local/bin/ # buildkit
# Thu, 05 Nov 2026 19:11:20 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 05 Nov 2026 19:11:20 GMT
CMD ["spiped"]
```

-	Layers:
	-	`sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17`  
		Last Modified: Thu, 05 Nov 2026 18:00:35 GMT  
		Size: 3.9 MB (3853673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3acd53230c52bec943981247a905df07d70dc469b82dac9bf38a418fef554944`  
		Last Modified: Thu, 05 Nov 2026 19:11:25 GMT  
		Size: 948.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fdbf9f86182e7ab01acb625bac991d1a7f4384ac5ca4fec81b3e099b8d867320`  
		Last Modified: Thu, 05 Nov 2026 19:11:25 GMT  
		Size: 8.8 KB (8813 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b52b53a35477527b1abac84987377e2f7b4a61a0b1a1234078e4ee114e2cd347`  
		Last Modified: Thu, 05 Nov 2026 19:11:25 GMT  
		Size: 110.9 KB (110880 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f254df10c93c764806260eea3e3e599d2078b1f26b31ab7ad3544ee5ce5e8506`  
		Last Modified: Thu, 05 Nov 2026 19:11:25 GMT  
		Size: 96.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5717d2606e46632e930687a1018927c12250db01ee27fe066803833c7e15ccea`  
		Last Modified: Thu, 05 Nov 2026 19:11:26 GMT  
		Size: 337.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `spiped:1.6.4-alpine` - unknown; unknown

```console
$ docker pull spiped@sha256:ba58f5dc970b3cfd128f4e3bdb45898784da729523674112c24de415b7de4bdd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **95.2 KB (95167 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c83bb2ce7201d9ed10437f997b4d90bf1f461199a89778928579e27de14caaf6`

```dockerfile
```

-	Layers:
	-	`sha256:fa86b9d5aee07aba15b79553b8ab7d4ed67320708d0f325c1cade2cdf66af211`  
		Last Modified: Thu, 05 Nov 2026 19:11:25 GMT  
		Size: 80.9 KB (80909 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:08b71a8ff2d7c76f094fc79a8a6edfd6d25700299c758df034a23387a14d0197`  
		Last Modified: Thu, 05 Nov 2026 19:11:25 GMT  
		Size: 14.3 KB (14258 bytes)  
		MIME: application/vnd.in-toto+json

### `spiped:1.6.4-alpine` - linux; arm variant v6

```console
$ docker pull spiped@sha256:70db8d86b05ec26142aa3d3d8961a775de77f3a621bc1e9298556a107ca23484
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3660502 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2602118fa9da33230ea21f6ef767c71561dd78ec70bba98ca802aa3edc91c737`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["spiped"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:33 GMT
ADD alpine-minirootfs-3.24.4-armhf.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:33 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 18:48:48 GMT
RUN set -x &&	addgroup -S spiped &&	adduser -S -G spiped spiped # buildkit
# Thu, 05 Nov 2026 18:48:48 GMT
RUN apk add --no-cache libssl3 # buildkit
# Thu, 05 Nov 2026 18:48:58 GMT
ENV SPIPED_VERSION=1.6.4 SPIPED_DOWNLOAD_SHA256=424fb4d3769d912b04de43d21cc32748cdfd3121c4f1d26d549992a54678e06a
# Thu, 05 Nov 2026 18:48:58 GMT
RUN set -x &&	apk add --no-cache --virtual .build-deps 		curl 		gcc 		make 		musl-dev 		openssl-dev 		tar &&	curl -fsSL "https://www.tarsnap.com/spiped/spiped-$SPIPED_VERSION.tgz" -o spiped.tar.gz &&	echo "$SPIPED_DOWNLOAD_SHA256 *spiped.tar.gz" |sha256sum -c - &&	mkdir -p /usr/local/src/spiped &&	tar xzf "spiped.tar.gz" -C /usr/local/src/spiped --strip-components=1 &&	rm "spiped.tar.gz" &&	CC=gcc make -C /usr/local/src/spiped &&	make -C /usr/local/src/spiped install &&	rm -rf /usr/local/src/spiped &&	apk del --no-network .build-deps # buildkit
# Thu, 05 Nov 2026 18:48:58 GMT
VOLUME [/spiped]
# Thu, 05 Nov 2026 18:48:58 GMT
WORKDIR /spiped
# Thu, 05 Nov 2026 18:48:58 GMT
COPY *.sh /usr/local/bin/ # buildkit
# Thu, 05 Nov 2026 18:48:58 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 05 Nov 2026 18:48:58 GMT
CMD ["spiped"]
```

-	Layers:
	-	`sha256:bbbd9a2247710d6d877faf0dc146019901aef9271f5acb2dfc6fd59a9f3d0916`  
		Last Modified: Thu, 05 Nov 2026 18:00:37 GMT  
		Size: 3.6 MB (3558401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:25ca1a2659556803f6a1f6ac7d6023ca9f508e3d7125c7b01c95946924b2ed51`  
		Last Modified: Thu, 05 Nov 2026 18:49:02 GMT  
		Size: 950.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:37684309d1b4eb2dd500cfd27f41468d43228f7fcfa563c08f5b640f8dccd8e3`  
		Last Modified: Thu, 05 Nov 2026 18:49:02 GMT  
		Size: 8.8 KB (8790 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d3fc4301184250473c315117e1c261152628841241af29638ba9b0000f761d5a`  
		Last Modified: Thu, 05 Nov 2026 18:49:02 GMT  
		Size: 91.9 KB (91929 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4cc65774cf43bfde90b2b7d93317e188ef54b067c5dfae29f8f01aab354dd033`  
		Last Modified: Thu, 05 Nov 2026 18:49:02 GMT  
		Size: 96.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8a2c948f14287f8c84f3eb612a8cc4a5045675206711a7bcdffe757246dd581d`  
		Last Modified: Thu, 05 Nov 2026 18:49:03 GMT  
		Size: 336.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `spiped:1.6.4-alpine` - unknown; unknown

```console
$ docker pull spiped@sha256:a8e07addb11eb7b1aabb2dd5fb32ebe27e8da3033fb4d4f84de7412d2ba5c7ec
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.1 KB (14147 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e68283f9451e454b2fe6cc00e43c70e595e7c4191722af9f1c6270480a25f8cd`

```dockerfile
```

-	Layers:
	-	`sha256:dd196a5d75b963fe9314f6a2063792de81c9861494363261ecca095942aab9fe`  
		Last Modified: Thu, 05 Nov 2026 18:49:02 GMT  
		Size: 14.1 KB (14147 bytes)  
		MIME: application/vnd.in-toto+json

### `spiped:1.6.4-alpine` - linux; arm variant v7

```console
$ docker pull spiped@sha256:ab66d876a3ca036eda73796574f97547d4de5c3ceefc7ea5a7767e86e2920ea0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.4 MB (3362718 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f6b0075220b5c19f3262bcd77d4e12f9b0517aa8cd9602ea68c9f9259f6c552b`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["spiped"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:33 GMT
ADD alpine-minirootfs-3.24.4-armv7.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:33 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 18:48:30 GMT
RUN set -x &&	addgroup -S spiped &&	adduser -S -G spiped spiped # buildkit
# Thu, 05 Nov 2026 18:48:30 GMT
RUN apk add --no-cache libssl3 # buildkit
# Thu, 05 Nov 2026 18:48:40 GMT
ENV SPIPED_VERSION=1.6.4 SPIPED_DOWNLOAD_SHA256=424fb4d3769d912b04de43d21cc32748cdfd3121c4f1d26d549992a54678e06a
# Thu, 05 Nov 2026 18:48:40 GMT
RUN set -x &&	apk add --no-cache --virtual .build-deps 		curl 		gcc 		make 		musl-dev 		openssl-dev 		tar &&	curl -fsSL "https://www.tarsnap.com/spiped/spiped-$SPIPED_VERSION.tgz" -o spiped.tar.gz &&	echo "$SPIPED_DOWNLOAD_SHA256 *spiped.tar.gz" |sha256sum -c - &&	mkdir -p /usr/local/src/spiped &&	tar xzf "spiped.tar.gz" -C /usr/local/src/spiped --strip-components=1 &&	rm "spiped.tar.gz" &&	CC=gcc make -C /usr/local/src/spiped &&	make -C /usr/local/src/spiped install &&	rm -rf /usr/local/src/spiped &&	apk del --no-network .build-deps # buildkit
# Thu, 05 Nov 2026 18:48:40 GMT
VOLUME [/spiped]
# Thu, 05 Nov 2026 18:48:40 GMT
WORKDIR /spiped
# Thu, 05 Nov 2026 18:48:40 GMT
COPY *.sh /usr/local/bin/ # buildkit
# Thu, 05 Nov 2026 18:48:40 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 05 Nov 2026 18:48:40 GMT
CMD ["spiped"]
```

-	Layers:
	-	`sha256:65a28aac190acedef9641ef1fe0a534d87761f771c07944b54d40fcab2536913`  
		Last Modified: Thu, 05 Nov 2026 18:00:41 GMT  
		Size: 3.3 MB (3267733 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:99d0f0615e8d55c6242d81d13f3db7fffca693c9cbd68870becb41c713fe8019`  
		Last Modified: Thu, 05 Nov 2026 18:48:45 GMT  
		Size: 950.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:02e3f2f3661700aab30f46d94b02ae98b5c1f6100ef137252e1eb3dc45a1de78`  
		Last Modified: Thu, 05 Nov 2026 18:48:45 GMT  
		Size: 8.8 KB (8817 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9c8265b684072869980c8eddf8c8d3e07321db73132a997574d0b315ba5626e8`  
		Last Modified: Thu, 05 Nov 2026 18:48:45 GMT  
		Size: 84.8 KB (84786 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ab8199b54aa825b54f8e4ac23282635f854437170901b91eef0c2ce97669440f`  
		Last Modified: Thu, 05 Nov 2026 18:48:45 GMT  
		Size: 96.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1eda927b0712de724ea660dab6136c859fc0eddc89a00ebe34a2960e6716e34f`  
		Last Modified: Thu, 05 Nov 2026 18:48:46 GMT  
		Size: 336.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `spiped:1.6.4-alpine` - unknown; unknown

```console
$ docker pull spiped@sha256:0aa6ecee97db325b426397a987ac96f9a0a978c974728b01f8cf059da73b5c83
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **94.7 KB (94656 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e8ad275529a3f6f0d250f7a5b7dd0a44019ec27127e76fd41b9a96ccb0e5dfda`

```dockerfile
```

-	Layers:
	-	`sha256:59064eebff5f6739a4626bd342f2333fc6e7d7d904f086ae2300d8ff58f7760e`  
		Last Modified: Thu, 05 Nov 2026 18:48:45 GMT  
		Size: 80.3 KB (80295 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:94106d1790a743d9aecf4d888ac34ed9f68d2a2987676bc74011be7c36a838fa`  
		Last Modified: Thu, 05 Nov 2026 18:48:45 GMT  
		Size: 14.4 KB (14361 bytes)  
		MIME: application/vnd.in-toto+json

### `spiped:1.6.4-alpine` - linux; arm64 variant v8

```console
$ docker pull spiped@sha256:366d3152f6ae8a2c1bb9cc6aef0528a26a2fbc2b0806610c25cd830cb62dbfd3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4303303 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f1bed8cb5fc52d4c7a4744ecb4d7a857e45a708ece281dc5b6de8c564adbc4e9`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["spiped"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:31 GMT
ADD alpine-minirootfs-3.24.4-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:31 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 19:06:50 GMT
RUN set -x &&	addgroup -S spiped &&	adduser -S -G spiped spiped # buildkit
# Thu, 05 Nov 2026 19:06:51 GMT
RUN apk add --no-cache libssl3 # buildkit
# Thu, 05 Nov 2026 19:07:01 GMT
ENV SPIPED_VERSION=1.6.4 SPIPED_DOWNLOAD_SHA256=424fb4d3769d912b04de43d21cc32748cdfd3121c4f1d26d549992a54678e06a
# Thu, 05 Nov 2026 19:07:01 GMT
RUN set -x &&	apk add --no-cache --virtual .build-deps 		curl 		gcc 		make 		musl-dev 		openssl-dev 		tar &&	curl -fsSL "https://www.tarsnap.com/spiped/spiped-$SPIPED_VERSION.tgz" -o spiped.tar.gz &&	echo "$SPIPED_DOWNLOAD_SHA256 *spiped.tar.gz" |sha256sum -c - &&	mkdir -p /usr/local/src/spiped &&	tar xzf "spiped.tar.gz" -C /usr/local/src/spiped --strip-components=1 &&	rm "spiped.tar.gz" &&	CC=gcc make -C /usr/local/src/spiped &&	make -C /usr/local/src/spiped install &&	rm -rf /usr/local/src/spiped &&	apk del --no-network .build-deps # buildkit
# Thu, 05 Nov 2026 19:07:01 GMT
VOLUME [/spiped]
# Thu, 05 Nov 2026 19:07:01 GMT
WORKDIR /spiped
# Thu, 05 Nov 2026 19:07:01 GMT
COPY *.sh /usr/local/bin/ # buildkit
# Thu, 05 Nov 2026 19:07:01 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 05 Nov 2026 19:07:01 GMT
CMD ["spiped"]
```

-	Layers:
	-	`sha256:b90627b8f4292fd3cb63f0f27f0b11c37f04ba88ef3b78d4948ea0ace18c85e9`  
		Last Modified: Thu, 05 Nov 2026 18:00:38 GMT  
		Size: 4.2 MB (4190595 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7ed8812f601e63f3ae2d579822b2ca176eb0b42230acbb2109d22e2be1c99a8d`  
		Last Modified: Thu, 05 Nov 2026 19:07:05 GMT  
		Size: 949.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:62fe94e4f4b71b1cfcb08ae673678374424b90f412b61a6d870faf0ef3648206`  
		Last Modified: Thu, 05 Nov 2026 19:07:05 GMT  
		Size: 8.8 KB (8803 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9a9f5ddfd40b137c9e556f63e5963e2b2363476b8361639d04daf1a13f6a274`  
		Last Modified: Thu, 05 Nov 2026 19:07:05 GMT  
		Size: 102.5 KB (102525 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bfbe8768f2b4db8a252a2cd0b149c7be784a73134c8a44ed6a776302c957dab8`  
		Last Modified: Thu, 05 Nov 2026 19:07:05 GMT  
		Size: 96.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bfae279723b6acec32f3f4ad5d384a9655279b4a06e3f52bb336397acd247415`  
		Last Modified: Thu, 05 Nov 2026 19:07:07 GMT  
		Size: 335.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `spiped:1.6.4-alpine` - unknown; unknown

```console
$ docker pull spiped@sha256:b23a8ab6e6e4b0875fd5d8a28e8b3aaa3dec523a658350d7c7038f54b15df376
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **94.7 KB (94708 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:adfca6d13959e631b9f334ea9e7448a1b714fa92334d59f5960e25493357e508`

```dockerfile
```

-	Layers:
	-	`sha256:dd1a15271bc9858a87a2c35b58f5794baea4506e0d853fffc823261a0ed5298f`  
		Last Modified: Thu, 05 Nov 2026 19:07:05 GMT  
		Size: 80.3 KB (80315 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d2b42d1db8e90cc38fddac94c8b48cbbd255237a357e250f3a83ecbcc4038a77`  
		Last Modified: Thu, 05 Nov 2026 19:07:05 GMT  
		Size: 14.4 KB (14393 bytes)  
		MIME: application/vnd.in-toto+json

### `spiped:1.6.4-alpine` - linux; 386

```console
$ docker pull spiped@sha256:c318b0571478e852feb5b4e868f09bb5a8621e23388bfeb5ad9ce197bcfb383b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.8 MB (3813213 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f123fa232629113cd3fcfe9ff59c0b8726a45936d92b8420704df4ca581a5a8c`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["spiped"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:36 GMT
ADD alpine-minirootfs-3.24.4-x86.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:36 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 18:31:04 GMT
RUN set -x &&	addgroup -S spiped &&	adduser -S -G spiped spiped # buildkit
# Thu, 05 Nov 2026 18:31:05 GMT
RUN apk add --no-cache libssl3 # buildkit
# Thu, 05 Nov 2026 18:31:15 GMT
ENV SPIPED_VERSION=1.6.4 SPIPED_DOWNLOAD_SHA256=424fb4d3769d912b04de43d21cc32748cdfd3121c4f1d26d549992a54678e06a
# Thu, 05 Nov 2026 18:31:15 GMT
RUN set -x &&	apk add --no-cache --virtual .build-deps 		curl 		gcc 		make 		musl-dev 		openssl-dev 		tar &&	curl -fsSL "https://www.tarsnap.com/spiped/spiped-$SPIPED_VERSION.tgz" -o spiped.tar.gz &&	echo "$SPIPED_DOWNLOAD_SHA256 *spiped.tar.gz" |sha256sum -c - &&	mkdir -p /usr/local/src/spiped &&	tar xzf "spiped.tar.gz" -C /usr/local/src/spiped --strip-components=1 &&	rm "spiped.tar.gz" &&	CC=gcc make -C /usr/local/src/spiped &&	make -C /usr/local/src/spiped install &&	rm -rf /usr/local/src/spiped &&	apk del --no-network .build-deps # buildkit
# Thu, 05 Nov 2026 18:31:15 GMT
VOLUME [/spiped]
# Thu, 05 Nov 2026 18:31:15 GMT
WORKDIR /spiped
# Thu, 05 Nov 2026 18:31:15 GMT
COPY *.sh /usr/local/bin/ # buildkit
# Thu, 05 Nov 2026 18:31:15 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 05 Nov 2026 18:31:15 GMT
CMD ["spiped"]
```

-	Layers:
	-	`sha256:06411751d8457a2918efa7465118355ef368f933fb66e52d872db258f1e92e7e`  
		Last Modified: Thu, 05 Nov 2026 18:00:44 GMT  
		Size: 3.7 MB (3680361 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7263a3eef9df69172f478cbecf184e19615d2c98fcaf5c4d5a3da329cd922a05`  
		Last Modified: Thu, 05 Nov 2026 18:31:20 GMT  
		Size: 948.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6278b421c79ae1ed4441d3ce137340a27b51d545b06ba8b61503fc6934778f82`  
		Last Modified: Thu, 05 Nov 2026 18:31:20 GMT  
		Size: 8.8 KB (8806 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0ba8ad68ec67b53b2a247693a26c0fc581705b877a8f91c12fc2f14894ce7495`  
		Last Modified: Thu, 05 Nov 2026 18:31:20 GMT  
		Size: 122.7 KB (122667 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0471844cad600228f0a90ea657792a5bdd89cec1204267a9f33abf76ddc7aed3`  
		Last Modified: Thu, 05 Nov 2026 18:31:20 GMT  
		Size: 96.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a24cc3c0807bac51471a18717507ad53ba7ceae67b78b75b1f264398cf80a781`  
		Last Modified: Thu, 05 Nov 2026 18:31:21 GMT  
		Size: 335.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `spiped:1.6.4-alpine` - unknown; unknown

```console
$ docker pull spiped@sha256:6b5f659dcf7ff13d36b6d2f6ace3e0709f4eee888c5b0d6cfaf4f38cd2df9788
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **95.1 KB (95107 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b7ff6af46d8f6d2a6ee115485fef72ecaa3b67879d6e2b434326b14134e83b38`

```dockerfile
```

-	Layers:
	-	`sha256:7f50c2732b10dd5e78a79a62553481b58d9d92fe68207b27d3742f833a06c6a5`  
		Last Modified: Thu, 05 Nov 2026 18:31:20 GMT  
		Size: 80.9 KB (80884 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7d3cf60335290bbd6f70a6eb2e820264e02f1ef240d37c2efaf09586a01f8a9e`  
		Last Modified: Thu, 05 Nov 2026 18:31:20 GMT  
		Size: 14.2 KB (14223 bytes)  
		MIME: application/vnd.in-toto+json

### `spiped:1.6.4-alpine` - linux; ppc64le

```console
$ docker pull spiped@sha256:c3b74127fd762270ea09516893a3a510f2ea6b8380ec818d941dd4a7fef9982c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.9 MB (3946878 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:61b700e11283501869f4300663854274d43bbadda041f36f3bbb6891966ebaa8`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["spiped"]`

```dockerfile
# Thu, 05 Nov 2026 20:43:48 GMT
ADD alpine-minirootfs-3.24.4-ppc64le.tar.gz / # buildkit
# Thu, 05 Nov 2026 20:43:48 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 23:38:20 GMT
RUN set -x &&	addgroup -S spiped &&	adduser -S -G spiped spiped # buildkit
# Thu, 05 Nov 2026 23:38:25 GMT
RUN apk add --no-cache libssl3 # buildkit
# Thu, 05 Nov 2026 23:38:44 GMT
ENV SPIPED_VERSION=1.6.4 SPIPED_DOWNLOAD_SHA256=424fb4d3769d912b04de43d21cc32748cdfd3121c4f1d26d549992a54678e06a
# Thu, 05 Nov 2026 23:38:44 GMT
RUN set -x &&	apk add --no-cache --virtual .build-deps 		curl 		gcc 		make 		musl-dev 		openssl-dev 		tar &&	curl -fsSL "https://www.tarsnap.com/spiped/spiped-$SPIPED_VERSION.tgz" -o spiped.tar.gz &&	echo "$SPIPED_DOWNLOAD_SHA256 *spiped.tar.gz" |sha256sum -c - &&	mkdir -p /usr/local/src/spiped &&	tar xzf "spiped.tar.gz" -C /usr/local/src/spiped --strip-components=1 &&	rm "spiped.tar.gz" &&	CC=gcc make -C /usr/local/src/spiped &&	make -C /usr/local/src/spiped install &&	rm -rf /usr/local/src/spiped &&	apk del --no-network .build-deps # buildkit
# Thu, 05 Nov 2026 23:38:44 GMT
VOLUME [/spiped]
# Thu, 05 Nov 2026 23:38:45 GMT
WORKDIR /spiped
# Thu, 05 Nov 2026 23:38:45 GMT
COPY *.sh /usr/local/bin/ # buildkit
# Thu, 05 Nov 2026 23:38:45 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 05 Nov 2026 23:38:45 GMT
CMD ["spiped"]
```

-	Layers:
	-	`sha256:63173c91ecfa1a1b450c7163702444fba0c00b8e569a0f194cae56e03a995608`  
		Last Modified: Thu, 05 Nov 2026 20:43:59 GMT  
		Size: 3.8 MB (3821920 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b875e42055c8d6b3aaec97f6a84522e08cdf7023ca5a47f402b8daa7ace993da`  
		Last Modified: Thu, 05 Nov 2026 23:38:55 GMT  
		Size: 960.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:336256a0193a36892fe91c980764cff3ff84622befa5704a4f9b43a4ee5b68d4`  
		Last Modified: Thu, 05 Nov 2026 23:38:55 GMT  
		Size: 8.8 KB (8795 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:efa1948355a9639a5a35a86cd0b34e2dc70214438b051760716501e3adea582e`  
		Last Modified: Thu, 05 Nov 2026 23:38:55 GMT  
		Size: 114.8 KB (114768 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3bda1f7eb51c3167d00d5e47401f03a9e07d7039c865d5e7eef633f9572a431e`  
		Last Modified: Thu, 05 Nov 2026 23:38:55 GMT  
		Size: 96.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:da55f6f39777ca28d8374a3230edf168a0f220873e981c6c48ca066756d97d91`  
		Last Modified: Thu, 05 Nov 2026 23:38:56 GMT  
		Size: 339.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `spiped:1.6.4-alpine` - unknown; unknown

```console
$ docker pull spiped@sha256:bfb4fdf17be8d322d203e7b8b67fb60c0e09ea2f4247dee2ff9c4fc2c0f913a5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **94.6 KB (94599 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:abc83bb2bbdada5a2f9041b79b683476ca96619264bfc8f172835dc941adfe85`

```dockerfile
```

-	Layers:
	-	`sha256:ddcc8b73c16cc397632839e15fb28bb764aa075907181e0eb66db19c82743c99`  
		Last Modified: Thu, 05 Nov 2026 23:38:55 GMT  
		Size: 80.3 KB (80292 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a05044ae64e9d40114fce788798d1f0aad9e1514dd48da371b89313f45ff8086`  
		Last Modified: Thu, 05 Nov 2026 23:38:55 GMT  
		Size: 14.3 KB (14307 bytes)  
		MIME: application/vnd.in-toto+json

### `spiped:1.6.4-alpine` - linux; riscv64

```console
$ docker pull spiped@sha256:dadf18f82eee65e3838fd2eb34f8d72ab72772f49aa93db19a0a13d4e3a8fb72
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3690720 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5016a1412ba4ecf671f92adbc6611f14bab16899b6b66da7a9f75a79aeb59f54`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["spiped"]`

```dockerfile
# Sun, 08 Nov 2026 12:33:46 GMT
ADD alpine-minirootfs-3.24.4-riscv64.tar.gz / # buildkit
# Sun, 08 Nov 2026 12:33:46 GMT
CMD ["/bin/sh"]
# Wed, 11 Nov 2026 22:36:03 GMT
RUN set -x &&	addgroup -S spiped &&	adduser -S -G spiped spiped # buildkit
# Wed, 11 Nov 2026 22:36:07 GMT
RUN apk add --no-cache libssl3 # buildkit
# Wed, 11 Nov 2026 22:37:53 GMT
ENV SPIPED_VERSION=1.6.4 SPIPED_DOWNLOAD_SHA256=424fb4d3769d912b04de43d21cc32748cdfd3121c4f1d26d549992a54678e06a
# Wed, 11 Nov 2026 22:37:53 GMT
RUN set -x &&	apk add --no-cache --virtual .build-deps 		curl 		gcc 		make 		musl-dev 		openssl-dev 		tar &&	curl -fsSL "https://www.tarsnap.com/spiped/spiped-$SPIPED_VERSION.tgz" -o spiped.tar.gz &&	echo "$SPIPED_DOWNLOAD_SHA256 *spiped.tar.gz" |sha256sum -c - &&	mkdir -p /usr/local/src/spiped &&	tar xzf "spiped.tar.gz" -C /usr/local/src/spiped --strip-components=1 &&	rm "spiped.tar.gz" &&	CC=gcc make -C /usr/local/src/spiped &&	make -C /usr/local/src/spiped install &&	rm -rf /usr/local/src/spiped &&	apk del --no-network .build-deps # buildkit
# Wed, 11 Nov 2026 22:37:53 GMT
VOLUME [/spiped]
# Wed, 11 Nov 2026 22:37:53 GMT
WORKDIR /spiped
# Wed, 11 Nov 2026 22:37:53 GMT
COPY *.sh /usr/local/bin/ # buildkit
# Wed, 11 Nov 2026 22:37:53 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 11 Nov 2026 22:37:53 GMT
CMD ["spiped"]
```

-	Layers:
	-	`sha256:248497acdc975d47d1d576f068cfa311688b2fc870a859b6631b3538b043c70e`  
		Last Modified: Sun, 08 Nov 2026 12:34:20 GMT  
		Size: 3.6 MB (3580610 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4e05f161df46ae72c8b186f3a9bb5d9ead065043fcddd2b3b4403f0ddddafaa8`  
		Last Modified: Wed, 11 Nov 2026 22:38:24 GMT  
		Size: 952.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:670410ca393732984f1ef705bc50ed09a16cd7c6ac4042388c7ec606981496d7`  
		Last Modified: Wed, 11 Nov 2026 22:38:24 GMT  
		Size: 8.8 KB (8807 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f6d8a2048e856be5d72b4a87a50e558c3932a3ffde819f63f42f6b94a07a4777`  
		Last Modified: Wed, 11 Nov 2026 22:38:25 GMT  
		Size: 99.9 KB (99919 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f7ee1aecd55e1dfeb9366aa3eda304573a03be0f11fce1343e5f306b9a496a07`  
		Last Modified: Wed, 11 Nov 2026 22:38:25 GMT  
		Size: 96.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:02a13d85f57cd29bdd1459de372a2094e5b680f2e76b76ac027cb5b954b3a8de`  
		Last Modified: Wed, 11 Nov 2026 22:38:25 GMT  
		Size: 336.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `spiped:1.6.4-alpine` - unknown; unknown

```console
$ docker pull spiped@sha256:07f733e4a076be0883af4641a6b32a2035d51bb14ccae8b78097770f77e4deae
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **94.6 KB (94591 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5c8e9ff4b673b2e7f6a4a7ae453381acce021cbef0bd508e7890454319db3ddc`

```dockerfile
```

-	Layers:
	-	`sha256:a536706220e5af9f592ce1db2a95a2a6695925c17bdb68a94b9bd8b07bb14754`  
		Last Modified: Wed, 11 Nov 2026 22:38:24 GMT  
		Size: 80.3 KB (80288 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:40f94b9fc57452f9dcdb95303ba8ac0e5b3f04bc2c3e86bbcf6fa85fea97b27e`  
		Last Modified: Wed, 11 Nov 2026 22:38:24 GMT  
		Size: 14.3 KB (14303 bytes)  
		MIME: application/vnd.in-toto+json

### `spiped:1.6.4-alpine` - linux; s390x

```console
$ docker pull spiped@sha256:b09f57888b62efc1cbe09acab75f347b92538b3554788d9e04543dfd43b43a55
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.8 MB (3829421 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c27da4bf2cbd844403f63a249fe6a86cddb47f49a6fa6430f5672cb322e14274`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["spiped"]`

```dockerfile
# Thu, 05 Nov 2026 17:59:34 GMT
ADD alpine-minirootfs-3.24.4-s390x.tar.gz / # buildkit
# Thu, 05 Nov 2026 17:59:34 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 19:14:13 GMT
RUN set -x &&	addgroup -S spiped &&	adduser -S -G spiped spiped # buildkit
# Thu, 05 Nov 2026 19:14:14 GMT
RUN apk add --no-cache libssl3 # buildkit
# Thu, 05 Nov 2026 19:14:22 GMT
ENV SPIPED_VERSION=1.6.4 SPIPED_DOWNLOAD_SHA256=424fb4d3769d912b04de43d21cc32748cdfd3121c4f1d26d549992a54678e06a
# Thu, 05 Nov 2026 19:14:22 GMT
RUN set -x &&	apk add --no-cache --virtual .build-deps 		curl 		gcc 		make 		musl-dev 		openssl-dev 		tar &&	curl -fsSL "https://www.tarsnap.com/spiped/spiped-$SPIPED_VERSION.tgz" -o spiped.tar.gz &&	echo "$SPIPED_DOWNLOAD_SHA256 *spiped.tar.gz" |sha256sum -c - &&	mkdir -p /usr/local/src/spiped &&	tar xzf "spiped.tar.gz" -C /usr/local/src/spiped --strip-components=1 &&	rm "spiped.tar.gz" &&	CC=gcc make -C /usr/local/src/spiped &&	make -C /usr/local/src/spiped install &&	rm -rf /usr/local/src/spiped &&	apk del --no-network .build-deps # buildkit
# Thu, 05 Nov 2026 19:14:22 GMT
VOLUME [/spiped]
# Thu, 05 Nov 2026 19:14:22 GMT
WORKDIR /spiped
# Thu, 05 Nov 2026 19:14:23 GMT
COPY *.sh /usr/local/bin/ # buildkit
# Thu, 05 Nov 2026 19:14:23 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 05 Nov 2026 19:14:23 GMT
CMD ["spiped"]
```

-	Layers:
	-	`sha256:f6c87f14eed8192c7e7f03f26f84cfe5203d90e32c61d885929f4567d4731497`  
		Last Modified: Thu, 05 Nov 2026 17:59:43 GMT  
		Size: 3.7 MB (3720670 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aaf905e459948a0f823dff09c6fb4e54324cf9cf736c2beb2a1be4dfbe9dda66`  
		Last Modified: Thu, 05 Nov 2026 19:14:32 GMT  
		Size: 950.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a2ff33e4b9d337e9d280713326a5e8371625c094921391c35517fa7297d2c4e6`  
		Last Modified: Thu, 05 Nov 2026 19:14:32 GMT  
		Size: 8.8 KB (8809 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e1fa783ac66a3f2a6cf773250b6d6be238bea1a4336e6ce63cf4c6983bdd82f5`  
		Last Modified: Thu, 05 Nov 2026 19:14:32 GMT  
		Size: 98.6 KB (98559 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9b7f9044e5d9d66eda59cbaea85817f5d7a2e2ca2e64432d742a8d46d7cdfa84`  
		Last Modified: Thu, 05 Nov 2026 19:14:32 GMT  
		Size: 96.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f7f6d4ee01f72cdf5e63a9c5c10186f476a3af211e45301ce0f23a9d11f341d9`  
		Last Modified: Thu, 05 Nov 2026 19:14:33 GMT  
		Size: 337.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `spiped:1.6.4-alpine` - unknown; unknown

```console
$ docker pull spiped@sha256:97c0a7161662a2fb8015a6fa218302b603787306deb433a10a1df4456deee4a4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **94.5 KB (94514 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:95915711476b52732e3c71221566386a66e4941d22c85d40865e43f10b9ea0d2`

```dockerfile
```

-	Layers:
	-	`sha256:4590a6964bc71086b68e5b24103a500cd2ed1af028e21d853e9db1c092b785e4`  
		Last Modified: Thu, 05 Nov 2026 19:14:32 GMT  
		Size: 80.3 KB (80258 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c6f1d8bd9114220e9ae5b442e52da6643b78f65ed11772c184a527b21aa5de3d`  
		Last Modified: Thu, 05 Nov 2026 19:14:32 GMT  
		Size: 14.3 KB (14256 bytes)  
		MIME: application/vnd.in-toto+json

## `spiped:alpine`

```console
$ docker pull spiped@sha256:7acba2c58083cf5246e055818bd95932bb6a26851e0123543a3c4b9681a07061
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 16
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v6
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

### `spiped:alpine` - linux; amd64

```console
$ docker pull spiped@sha256:c8814ead20dd0135d43845bdb606434de17dd4d8394a77db82f8cd1419bbf4de
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.0 MB (3974747 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:017cf7a2498139d32c92843ec0042267d9ed0f5b9be74a16bd1e73a9d88f0d0b`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["spiped"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:28 GMT
ADD alpine-minirootfs-3.24.4-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:28 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 19:11:09 GMT
RUN set -x &&	addgroup -S spiped &&	adduser -S -G spiped spiped # buildkit
# Thu, 05 Nov 2026 19:11:10 GMT
RUN apk add --no-cache libssl3 # buildkit
# Thu, 05 Nov 2026 19:11:20 GMT
ENV SPIPED_VERSION=1.6.4 SPIPED_DOWNLOAD_SHA256=424fb4d3769d912b04de43d21cc32748cdfd3121c4f1d26d549992a54678e06a
# Thu, 05 Nov 2026 19:11:20 GMT
RUN set -x &&	apk add --no-cache --virtual .build-deps 		curl 		gcc 		make 		musl-dev 		openssl-dev 		tar &&	curl -fsSL "https://www.tarsnap.com/spiped/spiped-$SPIPED_VERSION.tgz" -o spiped.tar.gz &&	echo "$SPIPED_DOWNLOAD_SHA256 *spiped.tar.gz" |sha256sum -c - &&	mkdir -p /usr/local/src/spiped &&	tar xzf "spiped.tar.gz" -C /usr/local/src/spiped --strip-components=1 &&	rm "spiped.tar.gz" &&	CC=gcc make -C /usr/local/src/spiped &&	make -C /usr/local/src/spiped install &&	rm -rf /usr/local/src/spiped &&	apk del --no-network .build-deps # buildkit
# Thu, 05 Nov 2026 19:11:20 GMT
VOLUME [/spiped]
# Thu, 05 Nov 2026 19:11:20 GMT
WORKDIR /spiped
# Thu, 05 Nov 2026 19:11:20 GMT
COPY *.sh /usr/local/bin/ # buildkit
# Thu, 05 Nov 2026 19:11:20 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 05 Nov 2026 19:11:20 GMT
CMD ["spiped"]
```

-	Layers:
	-	`sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17`  
		Last Modified: Thu, 05 Nov 2026 18:00:35 GMT  
		Size: 3.9 MB (3853673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3acd53230c52bec943981247a905df07d70dc469b82dac9bf38a418fef554944`  
		Last Modified: Thu, 05 Nov 2026 19:11:25 GMT  
		Size: 948.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fdbf9f86182e7ab01acb625bac991d1a7f4384ac5ca4fec81b3e099b8d867320`  
		Last Modified: Thu, 05 Nov 2026 19:11:25 GMT  
		Size: 8.8 KB (8813 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b52b53a35477527b1abac84987377e2f7b4a61a0b1a1234078e4ee114e2cd347`  
		Last Modified: Thu, 05 Nov 2026 19:11:25 GMT  
		Size: 110.9 KB (110880 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f254df10c93c764806260eea3e3e599d2078b1f26b31ab7ad3544ee5ce5e8506`  
		Last Modified: Thu, 05 Nov 2026 19:11:25 GMT  
		Size: 96.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5717d2606e46632e930687a1018927c12250db01ee27fe066803833c7e15ccea`  
		Last Modified: Thu, 05 Nov 2026 19:11:26 GMT  
		Size: 337.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `spiped:alpine` - unknown; unknown

```console
$ docker pull spiped@sha256:ba58f5dc970b3cfd128f4e3bdb45898784da729523674112c24de415b7de4bdd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **95.2 KB (95167 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c83bb2ce7201d9ed10437f997b4d90bf1f461199a89778928579e27de14caaf6`

```dockerfile
```

-	Layers:
	-	`sha256:fa86b9d5aee07aba15b79553b8ab7d4ed67320708d0f325c1cade2cdf66af211`  
		Last Modified: Thu, 05 Nov 2026 19:11:25 GMT  
		Size: 80.9 KB (80909 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:08b71a8ff2d7c76f094fc79a8a6edfd6d25700299c758df034a23387a14d0197`  
		Last Modified: Thu, 05 Nov 2026 19:11:25 GMT  
		Size: 14.3 KB (14258 bytes)  
		MIME: application/vnd.in-toto+json

### `spiped:alpine` - linux; arm variant v6

```console
$ docker pull spiped@sha256:70db8d86b05ec26142aa3d3d8961a775de77f3a621bc1e9298556a107ca23484
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3660502 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2602118fa9da33230ea21f6ef767c71561dd78ec70bba98ca802aa3edc91c737`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["spiped"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:33 GMT
ADD alpine-minirootfs-3.24.4-armhf.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:33 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 18:48:48 GMT
RUN set -x &&	addgroup -S spiped &&	adduser -S -G spiped spiped # buildkit
# Thu, 05 Nov 2026 18:48:48 GMT
RUN apk add --no-cache libssl3 # buildkit
# Thu, 05 Nov 2026 18:48:58 GMT
ENV SPIPED_VERSION=1.6.4 SPIPED_DOWNLOAD_SHA256=424fb4d3769d912b04de43d21cc32748cdfd3121c4f1d26d549992a54678e06a
# Thu, 05 Nov 2026 18:48:58 GMT
RUN set -x &&	apk add --no-cache --virtual .build-deps 		curl 		gcc 		make 		musl-dev 		openssl-dev 		tar &&	curl -fsSL "https://www.tarsnap.com/spiped/spiped-$SPIPED_VERSION.tgz" -o spiped.tar.gz &&	echo "$SPIPED_DOWNLOAD_SHA256 *spiped.tar.gz" |sha256sum -c - &&	mkdir -p /usr/local/src/spiped &&	tar xzf "spiped.tar.gz" -C /usr/local/src/spiped --strip-components=1 &&	rm "spiped.tar.gz" &&	CC=gcc make -C /usr/local/src/spiped &&	make -C /usr/local/src/spiped install &&	rm -rf /usr/local/src/spiped &&	apk del --no-network .build-deps # buildkit
# Thu, 05 Nov 2026 18:48:58 GMT
VOLUME [/spiped]
# Thu, 05 Nov 2026 18:48:58 GMT
WORKDIR /spiped
# Thu, 05 Nov 2026 18:48:58 GMT
COPY *.sh /usr/local/bin/ # buildkit
# Thu, 05 Nov 2026 18:48:58 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 05 Nov 2026 18:48:58 GMT
CMD ["spiped"]
```

-	Layers:
	-	`sha256:bbbd9a2247710d6d877faf0dc146019901aef9271f5acb2dfc6fd59a9f3d0916`  
		Last Modified: Thu, 05 Nov 2026 18:00:37 GMT  
		Size: 3.6 MB (3558401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:25ca1a2659556803f6a1f6ac7d6023ca9f508e3d7125c7b01c95946924b2ed51`  
		Last Modified: Thu, 05 Nov 2026 18:49:02 GMT  
		Size: 950.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:37684309d1b4eb2dd500cfd27f41468d43228f7fcfa563c08f5b640f8dccd8e3`  
		Last Modified: Thu, 05 Nov 2026 18:49:02 GMT  
		Size: 8.8 KB (8790 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d3fc4301184250473c315117e1c261152628841241af29638ba9b0000f761d5a`  
		Last Modified: Thu, 05 Nov 2026 18:49:02 GMT  
		Size: 91.9 KB (91929 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4cc65774cf43bfde90b2b7d93317e188ef54b067c5dfae29f8f01aab354dd033`  
		Last Modified: Thu, 05 Nov 2026 18:49:02 GMT  
		Size: 96.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8a2c948f14287f8c84f3eb612a8cc4a5045675206711a7bcdffe757246dd581d`  
		Last Modified: Thu, 05 Nov 2026 18:49:03 GMT  
		Size: 336.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `spiped:alpine` - unknown; unknown

```console
$ docker pull spiped@sha256:a8e07addb11eb7b1aabb2dd5fb32ebe27e8da3033fb4d4f84de7412d2ba5c7ec
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **14.1 KB (14147 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e68283f9451e454b2fe6cc00e43c70e595e7c4191722af9f1c6270480a25f8cd`

```dockerfile
```

-	Layers:
	-	`sha256:dd196a5d75b963fe9314f6a2063792de81c9861494363261ecca095942aab9fe`  
		Last Modified: Thu, 05 Nov 2026 18:49:02 GMT  
		Size: 14.1 KB (14147 bytes)  
		MIME: application/vnd.in-toto+json

### `spiped:alpine` - linux; arm variant v7

```console
$ docker pull spiped@sha256:ab66d876a3ca036eda73796574f97547d4de5c3ceefc7ea5a7767e86e2920ea0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.4 MB (3362718 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f6b0075220b5c19f3262bcd77d4e12f9b0517aa8cd9602ea68c9f9259f6c552b`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["spiped"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:33 GMT
ADD alpine-minirootfs-3.24.4-armv7.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:33 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 18:48:30 GMT
RUN set -x &&	addgroup -S spiped &&	adduser -S -G spiped spiped # buildkit
# Thu, 05 Nov 2026 18:48:30 GMT
RUN apk add --no-cache libssl3 # buildkit
# Thu, 05 Nov 2026 18:48:40 GMT
ENV SPIPED_VERSION=1.6.4 SPIPED_DOWNLOAD_SHA256=424fb4d3769d912b04de43d21cc32748cdfd3121c4f1d26d549992a54678e06a
# Thu, 05 Nov 2026 18:48:40 GMT
RUN set -x &&	apk add --no-cache --virtual .build-deps 		curl 		gcc 		make 		musl-dev 		openssl-dev 		tar &&	curl -fsSL "https://www.tarsnap.com/spiped/spiped-$SPIPED_VERSION.tgz" -o spiped.tar.gz &&	echo "$SPIPED_DOWNLOAD_SHA256 *spiped.tar.gz" |sha256sum -c - &&	mkdir -p /usr/local/src/spiped &&	tar xzf "spiped.tar.gz" -C /usr/local/src/spiped --strip-components=1 &&	rm "spiped.tar.gz" &&	CC=gcc make -C /usr/local/src/spiped &&	make -C /usr/local/src/spiped install &&	rm -rf /usr/local/src/spiped &&	apk del --no-network .build-deps # buildkit
# Thu, 05 Nov 2026 18:48:40 GMT
VOLUME [/spiped]
# Thu, 05 Nov 2026 18:48:40 GMT
WORKDIR /spiped
# Thu, 05 Nov 2026 18:48:40 GMT
COPY *.sh /usr/local/bin/ # buildkit
# Thu, 05 Nov 2026 18:48:40 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 05 Nov 2026 18:48:40 GMT
CMD ["spiped"]
```

-	Layers:
	-	`sha256:65a28aac190acedef9641ef1fe0a534d87761f771c07944b54d40fcab2536913`  
		Last Modified: Thu, 05 Nov 2026 18:00:41 GMT  
		Size: 3.3 MB (3267733 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:99d0f0615e8d55c6242d81d13f3db7fffca693c9cbd68870becb41c713fe8019`  
		Last Modified: Thu, 05 Nov 2026 18:48:45 GMT  
		Size: 950.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:02e3f2f3661700aab30f46d94b02ae98b5c1f6100ef137252e1eb3dc45a1de78`  
		Last Modified: Thu, 05 Nov 2026 18:48:45 GMT  
		Size: 8.8 KB (8817 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9c8265b684072869980c8eddf8c8d3e07321db73132a997574d0b315ba5626e8`  
		Last Modified: Thu, 05 Nov 2026 18:48:45 GMT  
		Size: 84.8 KB (84786 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ab8199b54aa825b54f8e4ac23282635f854437170901b91eef0c2ce97669440f`  
		Last Modified: Thu, 05 Nov 2026 18:48:45 GMT  
		Size: 96.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1eda927b0712de724ea660dab6136c859fc0eddc89a00ebe34a2960e6716e34f`  
		Last Modified: Thu, 05 Nov 2026 18:48:46 GMT  
		Size: 336.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `spiped:alpine` - unknown; unknown

```console
$ docker pull spiped@sha256:0aa6ecee97db325b426397a987ac96f9a0a978c974728b01f8cf059da73b5c83
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **94.7 KB (94656 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e8ad275529a3f6f0d250f7a5b7dd0a44019ec27127e76fd41b9a96ccb0e5dfda`

```dockerfile
```

-	Layers:
	-	`sha256:59064eebff5f6739a4626bd342f2333fc6e7d7d904f086ae2300d8ff58f7760e`  
		Last Modified: Thu, 05 Nov 2026 18:48:45 GMT  
		Size: 80.3 KB (80295 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:94106d1790a743d9aecf4d888ac34ed9f68d2a2987676bc74011be7c36a838fa`  
		Last Modified: Thu, 05 Nov 2026 18:48:45 GMT  
		Size: 14.4 KB (14361 bytes)  
		MIME: application/vnd.in-toto+json

### `spiped:alpine` - linux; arm64 variant v8

```console
$ docker pull spiped@sha256:366d3152f6ae8a2c1bb9cc6aef0528a26a2fbc2b0806610c25cd830cb62dbfd3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.3 MB (4303303 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f1bed8cb5fc52d4c7a4744ecb4d7a857e45a708ece281dc5b6de8c564adbc4e9`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["spiped"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:31 GMT
ADD alpine-minirootfs-3.24.4-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:31 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 19:06:50 GMT
RUN set -x &&	addgroup -S spiped &&	adduser -S -G spiped spiped # buildkit
# Thu, 05 Nov 2026 19:06:51 GMT
RUN apk add --no-cache libssl3 # buildkit
# Thu, 05 Nov 2026 19:07:01 GMT
ENV SPIPED_VERSION=1.6.4 SPIPED_DOWNLOAD_SHA256=424fb4d3769d912b04de43d21cc32748cdfd3121c4f1d26d549992a54678e06a
# Thu, 05 Nov 2026 19:07:01 GMT
RUN set -x &&	apk add --no-cache --virtual .build-deps 		curl 		gcc 		make 		musl-dev 		openssl-dev 		tar &&	curl -fsSL "https://www.tarsnap.com/spiped/spiped-$SPIPED_VERSION.tgz" -o spiped.tar.gz &&	echo "$SPIPED_DOWNLOAD_SHA256 *spiped.tar.gz" |sha256sum -c - &&	mkdir -p /usr/local/src/spiped &&	tar xzf "spiped.tar.gz" -C /usr/local/src/spiped --strip-components=1 &&	rm "spiped.tar.gz" &&	CC=gcc make -C /usr/local/src/spiped &&	make -C /usr/local/src/spiped install &&	rm -rf /usr/local/src/spiped &&	apk del --no-network .build-deps # buildkit
# Thu, 05 Nov 2026 19:07:01 GMT
VOLUME [/spiped]
# Thu, 05 Nov 2026 19:07:01 GMT
WORKDIR /spiped
# Thu, 05 Nov 2026 19:07:01 GMT
COPY *.sh /usr/local/bin/ # buildkit
# Thu, 05 Nov 2026 19:07:01 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 05 Nov 2026 19:07:01 GMT
CMD ["spiped"]
```

-	Layers:
	-	`sha256:b90627b8f4292fd3cb63f0f27f0b11c37f04ba88ef3b78d4948ea0ace18c85e9`  
		Last Modified: Thu, 05 Nov 2026 18:00:38 GMT  
		Size: 4.2 MB (4190595 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7ed8812f601e63f3ae2d579822b2ca176eb0b42230acbb2109d22e2be1c99a8d`  
		Last Modified: Thu, 05 Nov 2026 19:07:05 GMT  
		Size: 949.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:62fe94e4f4b71b1cfcb08ae673678374424b90f412b61a6d870faf0ef3648206`  
		Last Modified: Thu, 05 Nov 2026 19:07:05 GMT  
		Size: 8.8 KB (8803 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9a9f5ddfd40b137c9e556f63e5963e2b2363476b8361639d04daf1a13f6a274`  
		Last Modified: Thu, 05 Nov 2026 19:07:05 GMT  
		Size: 102.5 KB (102525 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bfbe8768f2b4db8a252a2cd0b149c7be784a73134c8a44ed6a776302c957dab8`  
		Last Modified: Thu, 05 Nov 2026 19:07:05 GMT  
		Size: 96.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bfae279723b6acec32f3f4ad5d384a9655279b4a06e3f52bb336397acd247415`  
		Last Modified: Thu, 05 Nov 2026 19:07:07 GMT  
		Size: 335.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `spiped:alpine` - unknown; unknown

```console
$ docker pull spiped@sha256:b23a8ab6e6e4b0875fd5d8a28e8b3aaa3dec523a658350d7c7038f54b15df376
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **94.7 KB (94708 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:adfca6d13959e631b9f334ea9e7448a1b714fa92334d59f5960e25493357e508`

```dockerfile
```

-	Layers:
	-	`sha256:dd1a15271bc9858a87a2c35b58f5794baea4506e0d853fffc823261a0ed5298f`  
		Last Modified: Thu, 05 Nov 2026 19:07:05 GMT  
		Size: 80.3 KB (80315 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d2b42d1db8e90cc38fddac94c8b48cbbd255237a357e250f3a83ecbcc4038a77`  
		Last Modified: Thu, 05 Nov 2026 19:07:05 GMT  
		Size: 14.4 KB (14393 bytes)  
		MIME: application/vnd.in-toto+json

### `spiped:alpine` - linux; 386

```console
$ docker pull spiped@sha256:c318b0571478e852feb5b4e868f09bb5a8621e23388bfeb5ad9ce197bcfb383b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.8 MB (3813213 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f123fa232629113cd3fcfe9ff59c0b8726a45936d92b8420704df4ca581a5a8c`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["spiped"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:36 GMT
ADD alpine-minirootfs-3.24.4-x86.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:36 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 18:31:04 GMT
RUN set -x &&	addgroup -S spiped &&	adduser -S -G spiped spiped # buildkit
# Thu, 05 Nov 2026 18:31:05 GMT
RUN apk add --no-cache libssl3 # buildkit
# Thu, 05 Nov 2026 18:31:15 GMT
ENV SPIPED_VERSION=1.6.4 SPIPED_DOWNLOAD_SHA256=424fb4d3769d912b04de43d21cc32748cdfd3121c4f1d26d549992a54678e06a
# Thu, 05 Nov 2026 18:31:15 GMT
RUN set -x &&	apk add --no-cache --virtual .build-deps 		curl 		gcc 		make 		musl-dev 		openssl-dev 		tar &&	curl -fsSL "https://www.tarsnap.com/spiped/spiped-$SPIPED_VERSION.tgz" -o spiped.tar.gz &&	echo "$SPIPED_DOWNLOAD_SHA256 *spiped.tar.gz" |sha256sum -c - &&	mkdir -p /usr/local/src/spiped &&	tar xzf "spiped.tar.gz" -C /usr/local/src/spiped --strip-components=1 &&	rm "spiped.tar.gz" &&	CC=gcc make -C /usr/local/src/spiped &&	make -C /usr/local/src/spiped install &&	rm -rf /usr/local/src/spiped &&	apk del --no-network .build-deps # buildkit
# Thu, 05 Nov 2026 18:31:15 GMT
VOLUME [/spiped]
# Thu, 05 Nov 2026 18:31:15 GMT
WORKDIR /spiped
# Thu, 05 Nov 2026 18:31:15 GMT
COPY *.sh /usr/local/bin/ # buildkit
# Thu, 05 Nov 2026 18:31:15 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 05 Nov 2026 18:31:15 GMT
CMD ["spiped"]
```

-	Layers:
	-	`sha256:06411751d8457a2918efa7465118355ef368f933fb66e52d872db258f1e92e7e`  
		Last Modified: Thu, 05 Nov 2026 18:00:44 GMT  
		Size: 3.7 MB (3680361 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7263a3eef9df69172f478cbecf184e19615d2c98fcaf5c4d5a3da329cd922a05`  
		Last Modified: Thu, 05 Nov 2026 18:31:20 GMT  
		Size: 948.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6278b421c79ae1ed4441d3ce137340a27b51d545b06ba8b61503fc6934778f82`  
		Last Modified: Thu, 05 Nov 2026 18:31:20 GMT  
		Size: 8.8 KB (8806 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0ba8ad68ec67b53b2a247693a26c0fc581705b877a8f91c12fc2f14894ce7495`  
		Last Modified: Thu, 05 Nov 2026 18:31:20 GMT  
		Size: 122.7 KB (122667 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0471844cad600228f0a90ea657792a5bdd89cec1204267a9f33abf76ddc7aed3`  
		Last Modified: Thu, 05 Nov 2026 18:31:20 GMT  
		Size: 96.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a24cc3c0807bac51471a18717507ad53ba7ceae67b78b75b1f264398cf80a781`  
		Last Modified: Thu, 05 Nov 2026 18:31:21 GMT  
		Size: 335.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `spiped:alpine` - unknown; unknown

```console
$ docker pull spiped@sha256:6b5f659dcf7ff13d36b6d2f6ace3e0709f4eee888c5b0d6cfaf4f38cd2df9788
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **95.1 KB (95107 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b7ff6af46d8f6d2a6ee115485fef72ecaa3b67879d6e2b434326b14134e83b38`

```dockerfile
```

-	Layers:
	-	`sha256:7f50c2732b10dd5e78a79a62553481b58d9d92fe68207b27d3742f833a06c6a5`  
		Last Modified: Thu, 05 Nov 2026 18:31:20 GMT  
		Size: 80.9 KB (80884 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7d3cf60335290bbd6f70a6eb2e820264e02f1ef240d37c2efaf09586a01f8a9e`  
		Last Modified: Thu, 05 Nov 2026 18:31:20 GMT  
		Size: 14.2 KB (14223 bytes)  
		MIME: application/vnd.in-toto+json

### `spiped:alpine` - linux; ppc64le

```console
$ docker pull spiped@sha256:c3b74127fd762270ea09516893a3a510f2ea6b8380ec818d941dd4a7fef9982c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.9 MB (3946878 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:61b700e11283501869f4300663854274d43bbadda041f36f3bbb6891966ebaa8`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["spiped"]`

```dockerfile
# Thu, 05 Nov 2026 20:43:48 GMT
ADD alpine-minirootfs-3.24.4-ppc64le.tar.gz / # buildkit
# Thu, 05 Nov 2026 20:43:48 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 23:38:20 GMT
RUN set -x &&	addgroup -S spiped &&	adduser -S -G spiped spiped # buildkit
# Thu, 05 Nov 2026 23:38:25 GMT
RUN apk add --no-cache libssl3 # buildkit
# Thu, 05 Nov 2026 23:38:44 GMT
ENV SPIPED_VERSION=1.6.4 SPIPED_DOWNLOAD_SHA256=424fb4d3769d912b04de43d21cc32748cdfd3121c4f1d26d549992a54678e06a
# Thu, 05 Nov 2026 23:38:44 GMT
RUN set -x &&	apk add --no-cache --virtual .build-deps 		curl 		gcc 		make 		musl-dev 		openssl-dev 		tar &&	curl -fsSL "https://www.tarsnap.com/spiped/spiped-$SPIPED_VERSION.tgz" -o spiped.tar.gz &&	echo "$SPIPED_DOWNLOAD_SHA256 *spiped.tar.gz" |sha256sum -c - &&	mkdir -p /usr/local/src/spiped &&	tar xzf "spiped.tar.gz" -C /usr/local/src/spiped --strip-components=1 &&	rm "spiped.tar.gz" &&	CC=gcc make -C /usr/local/src/spiped &&	make -C /usr/local/src/spiped install &&	rm -rf /usr/local/src/spiped &&	apk del --no-network .build-deps # buildkit
# Thu, 05 Nov 2026 23:38:44 GMT
VOLUME [/spiped]
# Thu, 05 Nov 2026 23:38:45 GMT
WORKDIR /spiped
# Thu, 05 Nov 2026 23:38:45 GMT
COPY *.sh /usr/local/bin/ # buildkit
# Thu, 05 Nov 2026 23:38:45 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 05 Nov 2026 23:38:45 GMT
CMD ["spiped"]
```

-	Layers:
	-	`sha256:63173c91ecfa1a1b450c7163702444fba0c00b8e569a0f194cae56e03a995608`  
		Last Modified: Thu, 05 Nov 2026 20:43:59 GMT  
		Size: 3.8 MB (3821920 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b875e42055c8d6b3aaec97f6a84522e08cdf7023ca5a47f402b8daa7ace993da`  
		Last Modified: Thu, 05 Nov 2026 23:38:55 GMT  
		Size: 960.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:336256a0193a36892fe91c980764cff3ff84622befa5704a4f9b43a4ee5b68d4`  
		Last Modified: Thu, 05 Nov 2026 23:38:55 GMT  
		Size: 8.8 KB (8795 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:efa1948355a9639a5a35a86cd0b34e2dc70214438b051760716501e3adea582e`  
		Last Modified: Thu, 05 Nov 2026 23:38:55 GMT  
		Size: 114.8 KB (114768 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3bda1f7eb51c3167d00d5e47401f03a9e07d7039c865d5e7eef633f9572a431e`  
		Last Modified: Thu, 05 Nov 2026 23:38:55 GMT  
		Size: 96.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:da55f6f39777ca28d8374a3230edf168a0f220873e981c6c48ca066756d97d91`  
		Last Modified: Thu, 05 Nov 2026 23:38:56 GMT  
		Size: 339.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `spiped:alpine` - unknown; unknown

```console
$ docker pull spiped@sha256:bfb4fdf17be8d322d203e7b8b67fb60c0e09ea2f4247dee2ff9c4fc2c0f913a5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **94.6 KB (94599 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:abc83bb2bbdada5a2f9041b79b683476ca96619264bfc8f172835dc941adfe85`

```dockerfile
```

-	Layers:
	-	`sha256:ddcc8b73c16cc397632839e15fb28bb764aa075907181e0eb66db19c82743c99`  
		Last Modified: Thu, 05 Nov 2026 23:38:55 GMT  
		Size: 80.3 KB (80292 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a05044ae64e9d40114fce788798d1f0aad9e1514dd48da371b89313f45ff8086`  
		Last Modified: Thu, 05 Nov 2026 23:38:55 GMT  
		Size: 14.3 KB (14307 bytes)  
		MIME: application/vnd.in-toto+json

### `spiped:alpine` - linux; riscv64

```console
$ docker pull spiped@sha256:dadf18f82eee65e3838fd2eb34f8d72ab72772f49aa93db19a0a13d4e3a8fb72
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3690720 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5016a1412ba4ecf671f92adbc6611f14bab16899b6b66da7a9f75a79aeb59f54`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["spiped"]`

```dockerfile
# Sun, 08 Nov 2026 12:33:46 GMT
ADD alpine-minirootfs-3.24.4-riscv64.tar.gz / # buildkit
# Sun, 08 Nov 2026 12:33:46 GMT
CMD ["/bin/sh"]
# Wed, 11 Nov 2026 22:36:03 GMT
RUN set -x &&	addgroup -S spiped &&	adduser -S -G spiped spiped # buildkit
# Wed, 11 Nov 2026 22:36:07 GMT
RUN apk add --no-cache libssl3 # buildkit
# Wed, 11 Nov 2026 22:37:53 GMT
ENV SPIPED_VERSION=1.6.4 SPIPED_DOWNLOAD_SHA256=424fb4d3769d912b04de43d21cc32748cdfd3121c4f1d26d549992a54678e06a
# Wed, 11 Nov 2026 22:37:53 GMT
RUN set -x &&	apk add --no-cache --virtual .build-deps 		curl 		gcc 		make 		musl-dev 		openssl-dev 		tar &&	curl -fsSL "https://www.tarsnap.com/spiped/spiped-$SPIPED_VERSION.tgz" -o spiped.tar.gz &&	echo "$SPIPED_DOWNLOAD_SHA256 *spiped.tar.gz" |sha256sum -c - &&	mkdir -p /usr/local/src/spiped &&	tar xzf "spiped.tar.gz" -C /usr/local/src/spiped --strip-components=1 &&	rm "spiped.tar.gz" &&	CC=gcc make -C /usr/local/src/spiped &&	make -C /usr/local/src/spiped install &&	rm -rf /usr/local/src/spiped &&	apk del --no-network .build-deps # buildkit
# Wed, 11 Nov 2026 22:37:53 GMT
VOLUME [/spiped]
# Wed, 11 Nov 2026 22:37:53 GMT
WORKDIR /spiped
# Wed, 11 Nov 2026 22:37:53 GMT
COPY *.sh /usr/local/bin/ # buildkit
# Wed, 11 Nov 2026 22:37:53 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 11 Nov 2026 22:37:53 GMT
CMD ["spiped"]
```

-	Layers:
	-	`sha256:248497acdc975d47d1d576f068cfa311688b2fc870a859b6631b3538b043c70e`  
		Last Modified: Sun, 08 Nov 2026 12:34:20 GMT  
		Size: 3.6 MB (3580610 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4e05f161df46ae72c8b186f3a9bb5d9ead065043fcddd2b3b4403f0ddddafaa8`  
		Last Modified: Wed, 11 Nov 2026 22:38:24 GMT  
		Size: 952.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:670410ca393732984f1ef705bc50ed09a16cd7c6ac4042388c7ec606981496d7`  
		Last Modified: Wed, 11 Nov 2026 22:38:24 GMT  
		Size: 8.8 KB (8807 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f6d8a2048e856be5d72b4a87a50e558c3932a3ffde819f63f42f6b94a07a4777`  
		Last Modified: Wed, 11 Nov 2026 22:38:25 GMT  
		Size: 99.9 KB (99919 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f7ee1aecd55e1dfeb9366aa3eda304573a03be0f11fce1343e5f306b9a496a07`  
		Last Modified: Wed, 11 Nov 2026 22:38:25 GMT  
		Size: 96.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:02a13d85f57cd29bdd1459de372a2094e5b680f2e76b76ac027cb5b954b3a8de`  
		Last Modified: Wed, 11 Nov 2026 22:38:25 GMT  
		Size: 336.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `spiped:alpine` - unknown; unknown

```console
$ docker pull spiped@sha256:07f733e4a076be0883af4641a6b32a2035d51bb14ccae8b78097770f77e4deae
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **94.6 KB (94591 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5c8e9ff4b673b2e7f6a4a7ae453381acce021cbef0bd508e7890454319db3ddc`

```dockerfile
```

-	Layers:
	-	`sha256:a536706220e5af9f592ce1db2a95a2a6695925c17bdb68a94b9bd8b07bb14754`  
		Last Modified: Wed, 11 Nov 2026 22:38:24 GMT  
		Size: 80.3 KB (80288 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:40f94b9fc57452f9dcdb95303ba8ac0e5b3f04bc2c3e86bbcf6fa85fea97b27e`  
		Last Modified: Wed, 11 Nov 2026 22:38:24 GMT  
		Size: 14.3 KB (14303 bytes)  
		MIME: application/vnd.in-toto+json

### `spiped:alpine` - linux; s390x

```console
$ docker pull spiped@sha256:b09f57888b62efc1cbe09acab75f347b92538b3554788d9e04543dfd43b43a55
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.8 MB (3829421 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c27da4bf2cbd844403f63a249fe6a86cddb47f49a6fa6430f5672cb322e14274`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["spiped"]`

```dockerfile
# Thu, 05 Nov 2026 17:59:34 GMT
ADD alpine-minirootfs-3.24.4-s390x.tar.gz / # buildkit
# Thu, 05 Nov 2026 17:59:34 GMT
CMD ["/bin/sh"]
# Thu, 05 Nov 2026 19:14:13 GMT
RUN set -x &&	addgroup -S spiped &&	adduser -S -G spiped spiped # buildkit
# Thu, 05 Nov 2026 19:14:14 GMT
RUN apk add --no-cache libssl3 # buildkit
# Thu, 05 Nov 2026 19:14:22 GMT
ENV SPIPED_VERSION=1.6.4 SPIPED_DOWNLOAD_SHA256=424fb4d3769d912b04de43d21cc32748cdfd3121c4f1d26d549992a54678e06a
# Thu, 05 Nov 2026 19:14:22 GMT
RUN set -x &&	apk add --no-cache --virtual .build-deps 		curl 		gcc 		make 		musl-dev 		openssl-dev 		tar &&	curl -fsSL "https://www.tarsnap.com/spiped/spiped-$SPIPED_VERSION.tgz" -o spiped.tar.gz &&	echo "$SPIPED_DOWNLOAD_SHA256 *spiped.tar.gz" |sha256sum -c - &&	mkdir -p /usr/local/src/spiped &&	tar xzf "spiped.tar.gz" -C /usr/local/src/spiped --strip-components=1 &&	rm "spiped.tar.gz" &&	CC=gcc make -C /usr/local/src/spiped &&	make -C /usr/local/src/spiped install &&	rm -rf /usr/local/src/spiped &&	apk del --no-network .build-deps # buildkit
# Thu, 05 Nov 2026 19:14:22 GMT
VOLUME [/spiped]
# Thu, 05 Nov 2026 19:14:22 GMT
WORKDIR /spiped
# Thu, 05 Nov 2026 19:14:23 GMT
COPY *.sh /usr/local/bin/ # buildkit
# Thu, 05 Nov 2026 19:14:23 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 05 Nov 2026 19:14:23 GMT
CMD ["spiped"]
```

-	Layers:
	-	`sha256:f6c87f14eed8192c7e7f03f26f84cfe5203d90e32c61d885929f4567d4731497`  
		Last Modified: Thu, 05 Nov 2026 17:59:43 GMT  
		Size: 3.7 MB (3720670 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aaf905e459948a0f823dff09c6fb4e54324cf9cf736c2beb2a1be4dfbe9dda66`  
		Last Modified: Thu, 05 Nov 2026 19:14:32 GMT  
		Size: 950.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a2ff33e4b9d337e9d280713326a5e8371625c094921391c35517fa7297d2c4e6`  
		Last Modified: Thu, 05 Nov 2026 19:14:32 GMT  
		Size: 8.8 KB (8809 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e1fa783ac66a3f2a6cf773250b6d6be238bea1a4336e6ce63cf4c6983bdd82f5`  
		Last Modified: Thu, 05 Nov 2026 19:14:32 GMT  
		Size: 98.6 KB (98559 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9b7f9044e5d9d66eda59cbaea85817f5d7a2e2ca2e64432d742a8d46d7cdfa84`  
		Last Modified: Thu, 05 Nov 2026 19:14:32 GMT  
		Size: 96.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f7f6d4ee01f72cdf5e63a9c5c10186f476a3af211e45301ce0f23a9d11f341d9`  
		Last Modified: Thu, 05 Nov 2026 19:14:33 GMT  
		Size: 337.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `spiped:alpine` - unknown; unknown

```console
$ docker pull spiped@sha256:97c0a7161662a2fb8015a6fa218302b603787306deb433a10a1df4456deee4a4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **94.5 KB (94514 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:95915711476b52732e3c71221566386a66e4941d22c85d40865e43f10b9ea0d2`

```dockerfile
```

-	Layers:
	-	`sha256:4590a6964bc71086b68e5b24103a500cd2ed1af028e21d853e9db1c092b785e4`  
		Last Modified: Thu, 05 Nov 2026 19:14:32 GMT  
		Size: 80.3 KB (80258 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c6f1d8bd9114220e9ae5b442e52da6643b78f65ed11772c184a527b21aa5de3d`  
		Last Modified: Thu, 05 Nov 2026 19:14:32 GMT  
		Size: 14.3 KB (14256 bytes)  
		MIME: application/vnd.in-toto+json

## `spiped:latest`

```console
$ docker pull spiped@sha256:470413dd48a58c0b969a2f30d68070f3113ece9edb19b3699d64d97b3370b254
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

### `spiped:latest` - linux; amd64

```console
$ docker pull spiped@sha256:b82ee89600ea18e4be37e968e310b0c9fa1e448bf571242e5ea8e4e6f99cf5b2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **37.0 MB (36983606 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1f6c34d7658a387577164daf5282d821d89c9a6712e389b1196cbedb105e93cf`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["spiped"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:34:03 GMT
RUN set -x &&	groupadd -r spiped &&	useradd -r -g spiped spiped # buildkit
# Sat, 19 Dec 2026 02:34:05 GMT
RUN export DEBIAN_FRONTEND="noninteractive" &&	set -x &&	apt-get update &&	apt-get install -y libssl3t64 --no-install-recommends &&	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:34:27 GMT
ENV SPIPED_VERSION=1.6.4 SPIPED_DOWNLOAD_SHA256=424fb4d3769d912b04de43d21cc32748cdfd3121c4f1d26d549992a54678e06a
# Sat, 19 Dec 2026 02:34:27 GMT
RUN export DEBIAN_FRONTEND="noninteractive" &&	set -x &&	buildDeps='libssl-dev libc-dev gcc make curl ca-certificates' &&	apt-get update &&	apt-get install -y $buildDeps --no-install-recommends &&	rm -rf /var/lib/apt/lists/* &&	curl -fsSL "https://www.tarsnap.com/spiped/spiped-$SPIPED_VERSION.tgz" -o spiped.tar.gz &&	echo "$SPIPED_DOWNLOAD_SHA256 *spiped.tar.gz" |sha256sum -c - &&	mkdir -p /usr/local/src/spiped &&	tar xzf "spiped.tar.gz" -C /usr/local/src/spiped --strip-components=1 &&	rm "spiped.tar.gz" &&	CC=gcc make -C /usr/local/src/spiped &&	make -C /usr/local/src/spiped install &&	rm -rf /usr/local/src/spiped &&	apt-get purge -y --auto-remove $buildDeps # buildkit
# Sat, 19 Dec 2026 02:34:27 GMT
VOLUME [/spiped]
# Sat, 19 Dec 2026 02:34:28 GMT
WORKDIR /spiped
# Sat, 19 Dec 2026 02:34:28 GMT
COPY *.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:34:28 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:34:28 GMT
CMD ["spiped"]
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d64af4b1eda9354380f2cd80c3f676bb21dad07074b3267c5af4439d96013281`  
		Last Modified: Sat, 19 Dec 2026 02:34:34 GMT  
		Size: 1.1 KB (1106 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:60d1c6ecb639f520a791740df20f6f2e521846db02894b14189b36dd9e49cc89`  
		Last Modified: Sat, 19 Dec 2026 02:34:35 GMT  
		Size: 943.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:535c852636a080bdb6ce7126a42b4ffca1efc8b23d26df23d1a107a8e0d04670`  
		Last Modified: Sat, 19 Dec 2026 02:34:35 GMT  
		Size: 7.1 MB (7051308 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:108fd22775c77efde96de0b1000ab10a7ec801c62e12894ac0baf7c802d068d7`  
		Last Modified: Sat, 19 Dec 2026 02:34:35 GMT  
		Size: 96.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e2173018b388d7454da4c22a319228e37b0cc5100bb35cf27e3f0fecc04232a6`  
		Last Modified: Sat, 19 Dec 2026 02:34:35 GMT  
		Size: 338.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `spiped:latest` - unknown; unknown

```console
$ docker pull spiped@sha256:3060b099aaca9d103c9ec167299d8b58a3315b02e83a0df7b08aa64453144276
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3661415 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:241a72cc060f650e6fec6a3e9b3ce824ea74ceba87f45eaf5f089055bd18b5d2`

```dockerfile
```

-	Layers:
	-	`sha256:788105d667208e4acc396e412c997be27ce8f059e8bf7be0afdbcc7673fcdd82`  
		Last Modified: Sat, 19 Dec 2026 02:34:35 GMT  
		Size: 3.6 MB (3646433 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:348f1111007fac5111ae07604e97b1cef2158922882a326507fb17927bfa4fc0`  
		Last Modified: Sat, 19 Dec 2026 02:34:34 GMT  
		Size: 15.0 KB (14982 bytes)  
		MIME: application/vnd.in-toto+json

### `spiped:latest` - linux; arm variant v5

```console
$ docker pull spiped@sha256:2d41fcc7a2bc7618d711e4dca5e86b5736cf0bc10188b3725fe84215a28b4c28
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **33.9 MB (33892770 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:79f20e393eea6f4de9f4a47191886f3ef19d59a4ea5ac59a5734ec58b1b6a327`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["spiped"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armel' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:39:37 GMT
RUN set -x &&	groupadd -r spiped &&	useradd -r -g spiped spiped # buildkit
# Sat, 19 Dec 2026 02:39:42 GMT
RUN export DEBIAN_FRONTEND="noninteractive" &&	set -x &&	apt-get update &&	apt-get install -y libssl3t64 --no-install-recommends &&	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:40:10 GMT
ENV SPIPED_VERSION=1.6.4 SPIPED_DOWNLOAD_SHA256=424fb4d3769d912b04de43d21cc32748cdfd3121c4f1d26d549992a54678e06a
# Sat, 19 Dec 2026 02:40:10 GMT
RUN export DEBIAN_FRONTEND="noninteractive" &&	set -x &&	buildDeps='libssl-dev libc-dev gcc make curl ca-certificates' &&	apt-get update &&	apt-get install -y $buildDeps --no-install-recommends &&	rm -rf /var/lib/apt/lists/* &&	curl -fsSL "https://www.tarsnap.com/spiped/spiped-$SPIPED_VERSION.tgz" -o spiped.tar.gz &&	echo "$SPIPED_DOWNLOAD_SHA256 *spiped.tar.gz" |sha256sum -c - &&	mkdir -p /usr/local/src/spiped &&	tar xzf "spiped.tar.gz" -C /usr/local/src/spiped --strip-components=1 &&	rm "spiped.tar.gz" &&	CC=gcc make -C /usr/local/src/spiped &&	make -C /usr/local/src/spiped install &&	rm -rf /usr/local/src/spiped &&	apt-get purge -y --auto-remove $buildDeps # buildkit
# Sat, 19 Dec 2026 02:40:10 GMT
VOLUME [/spiped]
# Sat, 19 Dec 2026 02:40:10 GMT
WORKDIR /spiped
# Sat, 19 Dec 2026 02:40:10 GMT
COPY *.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:40:10 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:40:10 GMT
CMD ["spiped"]
```

-	Layers:
	-	`sha256:3d0dabce55fb6fcd7ffd88ac78361d9c054eb1f9df99ca2b138f247463822874`  
		Last Modified: Sat, 19 Dec 2026 01:14:59 GMT  
		Size: 28.1 MB (28096397 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3cccee71722e97f947792d1acac84c3521e5ec3193ee2ab5a16c6d7a83b0e270`  
		Last Modified: Sat, 19 Dec 2026 02:40:17 GMT  
		Size: 1.1 KB (1107 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f230aa040de3e1efdb10d7cf27d87f70c34f76abf841f12ed97a8ba64a44f3b3`  
		Last Modified: Sat, 19 Dec 2026 02:40:17 GMT  
		Size: 943.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:039091eb5c4c9f25749b2e9824f0e0257d618a238a0a96b452a263d647be487b`  
		Last Modified: Sat, 19 Dec 2026 02:40:18 GMT  
		Size: 5.8 MB (5793889 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:825be0f48c6ebcfe7680755aaf8e359391ab4bb0059801204da8a4466a01170b`  
		Last Modified: Sat, 19 Dec 2026 02:40:17 GMT  
		Size: 96.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fff4acf7d6ec24b30ed9e94e8b252d621ade8c850ea4e86ddbc92475102efb2e`  
		Last Modified: Sat, 19 Dec 2026 02:40:18 GMT  
		Size: 338.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `spiped:latest` - unknown; unknown

```console
$ docker pull spiped@sha256:b5948177eb51a0ec11845a36f1ab3bc9b4c49d285ed95799f4380aa3294d6147
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3655976 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7b15947e1b50be1cc75f07d3e2c5d4e8d4c9936d0fe9fa15fb7ac799a1472379`

```dockerfile
```

-	Layers:
	-	`sha256:6a2f68db9c6a3f5d8a1c51d704e8f260b7e445d2e5541ae2455bd0dee1eb6dd6`  
		Last Modified: Sat, 19 Dec 2026 02:40:18 GMT  
		Size: 3.6 MB (3640889 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:835603cd1c93a91e7402c92b6f2569db3652270bb60180371fb7938ca9568f41`  
		Last Modified: Sat, 19 Dec 2026 02:40:17 GMT  
		Size: 15.1 KB (15087 bytes)  
		MIME: application/vnd.in-toto+json

### `spiped:latest` - linux; arm variant v7

```console
$ docker pull spiped@sha256:6fd0acf5c1e872b8fa64e115b8061bab493a6e82e3d33e65c58db920f9786256
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **31.9 MB (31939931 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a963aaaa409eea596dc4ea7c31e8583107bfa4af2743c6d4a4b9efd53694f1c6`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["spiped"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:18:25 GMT
RUN set -x &&	groupadd -r spiped &&	useradd -r -g spiped spiped # buildkit
# Sat, 19 Dec 2026 03:18:28 GMT
RUN export DEBIAN_FRONTEND="noninteractive" &&	set -x &&	apt-get update &&	apt-get install -y libssl3t64 --no-install-recommends &&	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:18:50 GMT
ENV SPIPED_VERSION=1.6.4 SPIPED_DOWNLOAD_SHA256=424fb4d3769d912b04de43d21cc32748cdfd3121c4f1d26d549992a54678e06a
# Sat, 19 Dec 2026 03:18:50 GMT
RUN export DEBIAN_FRONTEND="noninteractive" &&	set -x &&	buildDeps='libssl-dev libc-dev gcc make curl ca-certificates' &&	apt-get update &&	apt-get install -y $buildDeps --no-install-recommends &&	rm -rf /var/lib/apt/lists/* &&	curl -fsSL "https://www.tarsnap.com/spiped/spiped-$SPIPED_VERSION.tgz" -o spiped.tar.gz &&	echo "$SPIPED_DOWNLOAD_SHA256 *spiped.tar.gz" |sha256sum -c - &&	mkdir -p /usr/local/src/spiped &&	tar xzf "spiped.tar.gz" -C /usr/local/src/spiped --strip-components=1 &&	rm "spiped.tar.gz" &&	CC=gcc make -C /usr/local/src/spiped &&	make -C /usr/local/src/spiped install &&	rm -rf /usr/local/src/spiped &&	apt-get purge -y --auto-remove $buildDeps # buildkit
# Sat, 19 Dec 2026 03:18:50 GMT
VOLUME [/spiped]
# Sat, 19 Dec 2026 03:18:50 GMT
WORKDIR /spiped
# Sat, 19 Dec 2026 03:18:50 GMT
COPY *.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 03:18:50 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 03:18:50 GMT
CMD ["spiped"]
```

-	Layers:
	-	`sha256:67ddc0e63a62f9370b2107407107cd4b1bc90be9db4d27a74cd0283f1beac1d2`  
		Last Modified: Sat, 19 Dec 2026 01:15:40 GMT  
		Size: 26.3 MB (26348740 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7df85919eb702f9ec5efd8535bf5d60d7acccefcd4515892490eb7bcbdfade93`  
		Last Modified: Sat, 19 Dec 2026 03:18:57 GMT  
		Size: 1.1 KB (1105 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9851383995f6f1acbb57744d99f41996fc0d24c8e137d39122379a47540e5909`  
		Last Modified: Sat, 19 Dec 2026 03:18:57 GMT  
		Size: 941.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ad13c24fd4c45cc4a9047a227dcb044d64d0fd4f1da48d60d86a7be9e5e80072`  
		Last Modified: Sat, 19 Dec 2026 03:18:57 GMT  
		Size: 5.6 MB (5588713 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:14a8b425fca64be6df84b96559a31358f996d54f3403e39ee4c6b105b49ecae4`  
		Last Modified: Sat, 19 Dec 2026 03:18:57 GMT  
		Size: 96.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e84d0867a831a3cdcc883bb16213df6bf1ef4a53eb8fb802ce913a060b901306`  
		Last Modified: Sat, 19 Dec 2026 03:18:58 GMT  
		Size: 336.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `spiped:latest` - unknown; unknown

```console
$ docker pull spiped@sha256:4e530ed1423146ccc974d6ae477dbd4e098b4116f9a0be32b66edbfb5751dda2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3653638 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:55c3da541fc28487bee1b2105eb67a3e4cd3ea5c42c3a53f4d11220ae8bee260`

```dockerfile
```

-	Layers:
	-	`sha256:83b1694f8de36dd7ce7fc72a88355717d89501a36da78cd1aa9c43f196429b88`  
		Last Modified: Sat, 19 Dec 2026 03:18:57 GMT  
		Size: 3.6 MB (3638551 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:11c496f6c0e4917f3e1dbdd92a4e97c36e02c3b753cc030694a8e784f3746361`  
		Last Modified: Sat, 19 Dec 2026 03:18:57 GMT  
		Size: 15.1 KB (15087 bytes)  
		MIME: application/vnd.in-toto+json

### `spiped:latest` - linux; arm64 variant v8

```console
$ docker pull spiped@sha256:a2c5596f032383c56312a654a66097d599b7cee5152f8f4a107c8cdf786ab4ec
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **36.5 MB (36525969 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6453bc0bfb8b3fd30388c16849aafeabb7f1b05bd34095e91d256dd06cc3551d`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["spiped"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:38:09 GMT
RUN set -x &&	groupadd -r spiped &&	useradd -r -g spiped spiped # buildkit
# Sat, 19 Dec 2026 02:38:11 GMT
RUN export DEBIAN_FRONTEND="noninteractive" &&	set -x &&	apt-get update &&	apt-get install -y libssl3t64 --no-install-recommends &&	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:38:34 GMT
ENV SPIPED_VERSION=1.6.4 SPIPED_DOWNLOAD_SHA256=424fb4d3769d912b04de43d21cc32748cdfd3121c4f1d26d549992a54678e06a
# Sat, 19 Dec 2026 02:38:34 GMT
RUN export DEBIAN_FRONTEND="noninteractive" &&	set -x &&	buildDeps='libssl-dev libc-dev gcc make curl ca-certificates' &&	apt-get update &&	apt-get install -y $buildDeps --no-install-recommends &&	rm -rf /var/lib/apt/lists/* &&	curl -fsSL "https://www.tarsnap.com/spiped/spiped-$SPIPED_VERSION.tgz" -o spiped.tar.gz &&	echo "$SPIPED_DOWNLOAD_SHA256 *spiped.tar.gz" |sha256sum -c - &&	mkdir -p /usr/local/src/spiped &&	tar xzf "spiped.tar.gz" -C /usr/local/src/spiped --strip-components=1 &&	rm "spiped.tar.gz" &&	CC=gcc make -C /usr/local/src/spiped &&	make -C /usr/local/src/spiped install &&	rm -rf /usr/local/src/spiped &&	apt-get purge -y --auto-remove $buildDeps # buildkit
# Sat, 19 Dec 2026 02:38:34 GMT
VOLUME [/spiped]
# Sat, 19 Dec 2026 02:38:34 GMT
WORKDIR /spiped
# Sat, 19 Dec 2026 02:38:34 GMT
COPY *.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:38:34 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:38:34 GMT
CMD ["spiped"]
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cd2f377419e4927d3d38ecd3053d254be2f1f3c19d08c18e160a7cc904eeb1e4`  
		Last Modified: Sat, 19 Dec 2026 02:38:41 GMT  
		Size: 1.1 KB (1107 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c56a2c87fc83dca2efa109e6916a7b481749945e708fb641cac7b68ca5cabdc0`  
		Last Modified: Sat, 19 Dec 2026 02:38:41 GMT  
		Size: 942.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6ae2c113cc4b7ada62f7184d106e21271470d3e0b4bf06fc465417ee91670ec5`  
		Last Modified: Sat, 19 Dec 2026 02:38:41 GMT  
		Size: 6.2 MB (6239195 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e085508458157622a47d35a48dd180c7a53961cc6ef5b80c9411e4d4def0b825`  
		Last Modified: Sat, 19 Dec 2026 02:38:41 GMT  
		Size: 96.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:11d4edd485018b655a1b8e3ab5d49b735f53953b1ac0cbf276778f30d075f38c`  
		Last Modified: Sat, 19 Dec 2026 02:38:42 GMT  
		Size: 338.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `spiped:latest` - unknown; unknown

```console
$ docker pull spiped@sha256:efe9ec231e5b41d5785cfbe6b2f2017f8c0225a542d8af52fc93413aee980f67
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3656643 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:371017bb3977cc449f39a97ac64e5b6ce305c72bdab33f5c6ac65c9eb42b05a3`

```dockerfile
```

-	Layers:
	-	`sha256:cbee3fa9e6f562ed787d5e6ad162e6ec69a79d5c62ea9b59220b69604318eea7`  
		Last Modified: Sat, 19 Dec 2026 02:38:41 GMT  
		Size: 3.6 MB (3641527 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2ad17b79d9ff085f040e44976fa1edbb9e70da75d70f068960c62b27ed085f52`  
		Last Modified: Sat, 19 Dec 2026 02:38:41 GMT  
		Size: 15.1 KB (15116 bytes)  
		MIME: application/vnd.in-toto+json

### `spiped:latest` - linux; 386

```console
$ docker pull spiped@sha256:16a06c0b08f793f9c84e5fe3e2c7e3d10b98574a2a034c85917589390e2b8391
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **37.9 MB (37894240 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c6893668f31a202e75733ed05a9d39396f4c9c6db0bff97bae399412a3c3e73e`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["spiped"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:42:56 GMT
RUN set -x &&	groupadd -r spiped &&	useradd -r -g spiped spiped # buildkit
# Sat, 19 Dec 2026 02:42:59 GMT
RUN export DEBIAN_FRONTEND="noninteractive" &&	set -x &&	apt-get update &&	apt-get install -y libssl3t64 --no-install-recommends &&	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:43:25 GMT
ENV SPIPED_VERSION=1.6.4 SPIPED_DOWNLOAD_SHA256=424fb4d3769d912b04de43d21cc32748cdfd3121c4f1d26d549992a54678e06a
# Sat, 19 Dec 2026 02:43:25 GMT
RUN export DEBIAN_FRONTEND="noninteractive" &&	set -x &&	buildDeps='libssl-dev libc-dev gcc make curl ca-certificates' &&	apt-get update &&	apt-get install -y $buildDeps --no-install-recommends &&	rm -rf /var/lib/apt/lists/* &&	curl -fsSL "https://www.tarsnap.com/spiped/spiped-$SPIPED_VERSION.tgz" -o spiped.tar.gz &&	echo "$SPIPED_DOWNLOAD_SHA256 *spiped.tar.gz" |sha256sum -c - &&	mkdir -p /usr/local/src/spiped &&	tar xzf "spiped.tar.gz" -C /usr/local/src/spiped --strip-components=1 &&	rm "spiped.tar.gz" &&	CC=gcc make -C /usr/local/src/spiped &&	make -C /usr/local/src/spiped install &&	rm -rf /usr/local/src/spiped &&	apt-get purge -y --auto-remove $buildDeps # buildkit
# Sat, 19 Dec 2026 02:43:25 GMT
VOLUME [/spiped]
# Sat, 19 Dec 2026 02:43:25 GMT
WORKDIR /spiped
# Sat, 19 Dec 2026 02:43:25 GMT
COPY *.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:43:25 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:43:25 GMT
CMD ["spiped"]
```

-	Layers:
	-	`sha256:fa3b425bceec8c30f26c22d8a5db7c56ee56338a3482a586601cac5c53df26c6`  
		Last Modified: Sat, 19 Dec 2026 01:16:48 GMT  
		Size: 31.4 MB (31445065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:711928e4005e04df2d08e86e98acbcd9e1ffa7a296756a7c228811448dcaa439`  
		Last Modified: Sat, 19 Dec 2026 02:43:31 GMT  
		Size: 1.1 KB (1104 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2471540bab008833cb5311839989b73ca3cb15ffc8a665d2e8a8666e4d0c7848`  
		Last Modified: Sat, 19 Dec 2026 02:43:31 GMT  
		Size: 945.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a533c42106c01bbf6f3daf62c11831ab2b856899dc02d6b9b016dc0d464352de`  
		Last Modified: Sat, 19 Dec 2026 02:43:32 GMT  
		Size: 6.4 MB (6446691 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:485f2b8a91f6f94388269f5d2ac52a1d5d1a8b39cd22f0689edc801cb0a7735c`  
		Last Modified: Sat, 19 Dec 2026 02:43:31 GMT  
		Size: 96.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a16059a7a130b159745fed5ff71e22f5d5f35f28d6b715e29c47b77ad524bfb1`  
		Last Modified: Sat, 19 Dec 2026 02:43:32 GMT  
		Size: 339.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `spiped:latest` - unknown; unknown

```console
$ docker pull spiped@sha256:99e20d8a1a91014abb8e3216a3da324fb2ee2447834c214f10668e2e9260fa65
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3655422 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6c149ad707844c04c37b860e3c2110b9c69798f36d37019b580537b483b75472`

```dockerfile
```

-	Layers:
	-	`sha256:7bc0ad969d5dd0d91adf52827a27eee542c3303f0585b9efe2d0e57bab2f77d8`  
		Last Modified: Sat, 19 Dec 2026 02:43:31 GMT  
		Size: 3.6 MB (3640476 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:cb10d4452e4a361da2d1bf5dba4c46dfd0b3a2c43c0634dc8ee118b7f80cf6f8`  
		Last Modified: Sat, 19 Dec 2026 02:43:31 GMT  
		Size: 14.9 KB (14946 bytes)  
		MIME: application/vnd.in-toto+json

### `spiped:latest` - linux; ppc64le

```console
$ docker pull spiped@sha256:0907bc295ca4c601ff22fe7a4a9ebe4ba1e67b78078103f7e8b5bba0f1599e8c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **40.6 MB (40589681 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:62839e2abbee63d37e6acda6ffd291b5aba054c27da0826d5a5fb3f928794e5d`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["spiped"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 10:13:24 GMT
RUN set -x &&	groupadd -r spiped &&	useradd -r -g spiped spiped # buildkit
# Sat, 19 Dec 2026 10:13:29 GMT
RUN export DEBIAN_FRONTEND="noninteractive" &&	set -x &&	apt-get update &&	apt-get install -y libssl3t64 --no-install-recommends &&	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 10:14:15 GMT
ENV SPIPED_VERSION=1.6.4 SPIPED_DOWNLOAD_SHA256=424fb4d3769d912b04de43d21cc32748cdfd3121c4f1d26d549992a54678e06a
# Sat, 19 Dec 2026 10:14:15 GMT
RUN export DEBIAN_FRONTEND="noninteractive" &&	set -x &&	buildDeps='libssl-dev libc-dev gcc make curl ca-certificates' &&	apt-get update &&	apt-get install -y $buildDeps --no-install-recommends &&	rm -rf /var/lib/apt/lists/* &&	curl -fsSL "https://www.tarsnap.com/spiped/spiped-$SPIPED_VERSION.tgz" -o spiped.tar.gz &&	echo "$SPIPED_DOWNLOAD_SHA256 *spiped.tar.gz" |sha256sum -c - &&	mkdir -p /usr/local/src/spiped &&	tar xzf "spiped.tar.gz" -C /usr/local/src/spiped --strip-components=1 &&	rm "spiped.tar.gz" &&	CC=gcc make -C /usr/local/src/spiped &&	make -C /usr/local/src/spiped install &&	rm -rf /usr/local/src/spiped &&	apt-get purge -y --auto-remove $buildDeps # buildkit
# Sat, 19 Dec 2026 10:14:15 GMT
VOLUME [/spiped]
# Sat, 19 Dec 2026 10:14:15 GMT
WORKDIR /spiped
# Sat, 19 Dec 2026 10:14:16 GMT
COPY *.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 10:14:16 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 10:14:16 GMT
CMD ["spiped"]
```

-	Layers:
	-	`sha256:a00ffc9f1441bd3e97b65fb4fe3c14a6963af981adf5b5b920791a131eb2384a`  
		Last Modified: Sat, 19 Dec 2026 01:18:24 GMT  
		Size: 33.7 MB (33738339 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2ecc4859f72fe914c5aec6ffbfd354640bbf8b4289bf0bfeeaeebe73117290bf`  
		Last Modified: Sat, 19 Dec 2026 10:14:31 GMT  
		Size: 1.1 KB (1106 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f186e59500f36fb2e087d5b009776109815f6db2075bd837af4a6d376a0d99f`  
		Last Modified: Sat, 19 Dec 2026 10:14:30 GMT  
		Size: 948.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fe511be2ed65b9018a5e1836b99bebc739919d45cef83b12df740f49bac32674`  
		Last Modified: Sat, 19 Dec 2026 10:14:31 GMT  
		Size: 6.8 MB (6848853 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:54e26768764dbdfdf8a53ef0e71b74cb954041f7f52791630f6a7886840455be`  
		Last Modified: Sat, 19 Dec 2026 10:14:31 GMT  
		Size: 96.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0dd2d8b9769c629aa1b20249ed5eb43a24555d5a53b40c3ceeb463a9b165cdbf`  
		Last Modified: Sat, 19 Dec 2026 10:14:32 GMT  
		Size: 339.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `spiped:latest` - unknown; unknown

```console
$ docker pull spiped@sha256:b639eef31958eaef3d026ffe2410585abe946bd5241c39edd39f05ab4431e3c3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3657372 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dcbfb7436c28cf2d14a40106dfe0c4c0a035fb1e19f94554f114ec19a076f638`

```dockerfile
```

-	Layers:
	-	`sha256:616d318ec0940a24b41a308cd9f184052190b7b9a955909a30e14ecfabb4ee39`  
		Last Modified: Sat, 19 Dec 2026 10:14:31 GMT  
		Size: 3.6 MB (3642343 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:caf981268d692f6525c10356cefe41d234182d5cb7e1cf49b9656ee740774916`  
		Last Modified: Sat, 19 Dec 2026 10:14:30 GMT  
		Size: 15.0 KB (15029 bytes)  
		MIME: application/vnd.in-toto+json

### `spiped:latest` - linux; riscv64

```console
$ docker pull spiped@sha256:1b534d57c908b807dae556817abfb6024c5b9ee05948c55139e7d00fbc772c4a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **37.7 MB (37686119 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b9d59be3d80a4aed1d1e80e547878479419bed73217137dadf3ac63eeb05eda3`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["spiped"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'trixie' '@1795392000'
# Thu, 26 Nov 2026 23:55:19 GMT
RUN set -x &&	groupadd -r spiped &&	useradd -r -g spiped spiped # buildkit
# Thu, 26 Nov 2026 23:55:54 GMT
RUN export DEBIAN_FRONTEND="noninteractive" &&	set -x &&	apt-get update &&	apt-get install -y libssl3t64 --no-install-recommends &&	rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 26 Nov 2026 23:59:07 GMT
ENV SPIPED_VERSION=1.6.4 SPIPED_DOWNLOAD_SHA256=424fb4d3769d912b04de43d21cc32748cdfd3121c4f1d26d549992a54678e06a
# Thu, 26 Nov 2026 23:59:07 GMT
RUN export DEBIAN_FRONTEND="noninteractive" &&	set -x &&	buildDeps='libssl-dev libc-dev gcc make curl ca-certificates' &&	apt-get update &&	apt-get install -y $buildDeps --no-install-recommends &&	rm -rf /var/lib/apt/lists/* &&	curl -fsSL "https://www.tarsnap.com/spiped/spiped-$SPIPED_VERSION.tgz" -o spiped.tar.gz &&	echo "$SPIPED_DOWNLOAD_SHA256 *spiped.tar.gz" |sha256sum -c - &&	mkdir -p /usr/local/src/spiped &&	tar xzf "spiped.tar.gz" -C /usr/local/src/spiped --strip-components=1 &&	rm "spiped.tar.gz" &&	CC=gcc make -C /usr/local/src/spiped &&	make -C /usr/local/src/spiped install &&	rm -rf /usr/local/src/spiped &&	apt-get purge -y --auto-remove $buildDeps # buildkit
# Thu, 26 Nov 2026 23:59:07 GMT
VOLUME [/spiped]
# Thu, 26 Nov 2026 23:59:07 GMT
WORKDIR /spiped
# Thu, 26 Nov 2026 23:59:07 GMT
COPY *.sh /usr/local/bin/ # buildkit
# Thu, 26 Nov 2026 23:59:07 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 26 Nov 2026 23:59:07 GMT
CMD ["spiped"]
```

-	Layers:
	-	`sha256:b07b5cc48f273ac97ec9a206cde2c52bcddea72c7c92bb45fdccce25449d7ee7`  
		Last Modified: Tue, 24 Nov 2026 03:57:16 GMT  
		Size: 28.3 MB (28333648 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ab0eaa67362247ed839a5c46547bcc3e8ed73ec9562a37de981ad096fa903b19`  
		Last Modified: Fri, 27 Nov 2026 00:00:22 GMT  
		Size: 1.1 KB (1104 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8e69bbdaecd822d83f57cc97e0fdcb6ea9e17a3df8d58aa25cc1f5b9b24c359a`  
		Last Modified: Fri, 27 Nov 2026 00:00:23 GMT  
		Size: 824.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:763e467ce11a86a91c9714bf6a237d6e0fc8f1a0deb244b8168c93b0e3abd285`  
		Last Modified: Fri, 27 Nov 2026 00:00:24 GMT  
		Size: 9.4 MB (9350109 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:709e1f6e8bcead6e728b1db06e90b802b409740422bd996f00a5f0746c96a7a9`  
		Last Modified: Fri, 27 Nov 2026 00:00:22 GMT  
		Size: 96.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:55b01397df808d48e34d706fb79b7b76cd42c09387945ba5562757f55da1b6b4`  
		Last Modified: Fri, 27 Nov 2026 00:00:23 GMT  
		Size: 338.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `spiped:latest` - unknown; unknown

```console
$ docker pull spiped@sha256:137e0b06f912f6e7517ae362b214ac4ee04a49d5b14c81feabacb4f4d3332818
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.6 MB (3635249 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a2759d769a21219b3569e2e15149cfbb29d395465c53971448ac375b9cb258d7`

```dockerfile
```

-	Layers:
	-	`sha256:e286a2ebfa6167c89237296f0d8f8e315c57439bef231c4b17b095c143196029`  
		Last Modified: Fri, 27 Nov 2026 00:00:23 GMT  
		Size: 3.6 MB (3620219 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:42578de6a249a0a65175a334b2ee061a267d377806ae915c424b84f59cfeb2a2`  
		Last Modified: Fri, 27 Nov 2026 00:00:23 GMT  
		Size: 15.0 KB (15030 bytes)  
		MIME: application/vnd.in-toto+json

### `spiped:latest` - linux; s390x

```console
$ docker pull spiped@sha256:ce900f9f72fcd797f4bfe284fc5a250050f44e98e5a0ef5d971dafbf931e97db
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **36.1 MB (36123574 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:848c24b506d2663c0820a30acd0f67888e17b6dce75854aac2a6f621eed18670`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["spiped"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:20:02 GMT
RUN set -x &&	groupadd -r spiped &&	useradd -r -g spiped spiped # buildkit
# Sat, 19 Dec 2026 03:20:05 GMT
RUN export DEBIAN_FRONTEND="noninteractive" &&	set -x &&	apt-get update &&	apt-get install -y libssl3t64 --no-install-recommends &&	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:20:32 GMT
ENV SPIPED_VERSION=1.6.4 SPIPED_DOWNLOAD_SHA256=424fb4d3769d912b04de43d21cc32748cdfd3121c4f1d26d549992a54678e06a
# Sat, 19 Dec 2026 03:20:32 GMT
RUN export DEBIAN_FRONTEND="noninteractive" &&	set -x &&	buildDeps='libssl-dev libc-dev gcc make curl ca-certificates' &&	apt-get update &&	apt-get install -y $buildDeps --no-install-recommends &&	rm -rf /var/lib/apt/lists/* &&	curl -fsSL "https://www.tarsnap.com/spiped/spiped-$SPIPED_VERSION.tgz" -o spiped.tar.gz &&	echo "$SPIPED_DOWNLOAD_SHA256 *spiped.tar.gz" |sha256sum -c - &&	mkdir -p /usr/local/src/spiped &&	tar xzf "spiped.tar.gz" -C /usr/local/src/spiped --strip-components=1 &&	rm "spiped.tar.gz" &&	CC=gcc make -C /usr/local/src/spiped &&	make -C /usr/local/src/spiped install &&	rm -rf /usr/local/src/spiped &&	apt-get purge -y --auto-remove $buildDeps # buildkit
# Sat, 19 Dec 2026 03:20:32 GMT
VOLUME [/spiped]
# Sat, 19 Dec 2026 03:20:32 GMT
WORKDIR /spiped
# Sat, 19 Dec 2026 03:20:32 GMT
COPY *.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 03:20:32 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 03:20:32 GMT
CMD ["spiped"]
```

-	Layers:
	-	`sha256:f125d8b13baf3a55a16153639c3289f9c3c054b56d62c9ffad887c39f55b6ce5`  
		Last Modified: Sat, 19 Dec 2026 01:16:26 GMT  
		Size: 30.0 MB (29994235 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:53875bc9c10c61e994b957639ee10e605276672b98055e81c409d1c64abea019`  
		Last Modified: Sat, 19 Dec 2026 03:20:46 GMT  
		Size: 1.1 KB (1110 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d4987b694149d29d415d44fc8dcd8c5bca50bb662ea5c770fa915c7092aec62e`  
		Last Modified: Sat, 19 Dec 2026 03:20:46 GMT  
		Size: 948.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a6acf74a526859735c4e4b4e91c84c882194591f90e4d14df73bd56c167e4b9d`  
		Last Modified: Sat, 19 Dec 2026 03:20:46 GMT  
		Size: 6.1 MB (6126853 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b0910bd69e73bb2e4db1f7c1827b3c6df68cbd2088601d8c200cced5525820e1`  
		Last Modified: Sat, 19 Dec 2026 03:20:46 GMT  
		Size: 93.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:56718d5bed0941766d5781268a22a7968d43190a4bb5c106d00b69c1e24e42cf`  
		Last Modified: Sat, 19 Dec 2026 03:20:46 GMT  
		Size: 335.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `spiped:latest` - unknown; unknown

```console
$ docker pull spiped@sha256:a03c29ba80fd79189d5ffbb0639da6312652068bf76d8ce4f26ec5ff6027ea62
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3653776 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:95d6b7da3e4f2b305526716265dd33493998e34360cb4658de96b3355b011c6a`

```dockerfile
```

-	Layers:
	-	`sha256:0192104c951980767a2bf27e1a3497351d867af8d7c463fe8a0162f5c5914ba6`  
		Last Modified: Sat, 19 Dec 2026 03:20:46 GMT  
		Size: 3.6 MB (3638795 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:cadf57e181438f0a588bbb935a51dc4859f4c875efecaa6aaf7c37ca72b7439e`  
		Last Modified: Sat, 19 Dec 2026 03:20:46 GMT  
		Size: 15.0 KB (14981 bytes)  
		MIME: application/vnd.in-toto+json
