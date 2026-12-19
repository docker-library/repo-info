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
