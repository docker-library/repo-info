## `golang:tip-20261127-bookworm`

```console
$ docker pull golang@sha256:ee53d30d78ccf0c950006a4aa4168971d8786687b6217f2d20c9a5b20706ef56
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 10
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

### `golang:tip-20261127-bookworm` - linux; amd64

```console
$ docker pull golang@sha256:d119bb5e1e11038b133840307c46285f39b16bc729b620b4964c47a4a368fd9c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **338.9 MB (338934732 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:85e1d47ce9137b53b235bc12e3735463dadcb6fc7fc2cc924b27339e865ce9cf`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 04:39:14 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 05:20:44 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 01 Dec 2026 18:33:35 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		g++ 		gcc 		libc6-dev 		make 		pkg-config 	; 	dpkgArch="$(dpkg --print-architecture)"; 	if [ "$dpkgArch" = 'arm64' ]; then 		apt-get install -y --no-install-recommends binutils-gold; 	fi; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 01 Dec 2026 18:34:54 GMT
ENV GOTOOLCHAIN=local
# Tue, 01 Dec 2026 18:34:54 GMT
ENV GOPATH=/go
# Tue, 01 Dec 2026 18:34:54 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 01 Dec 2026 18:34:54 GMT
COPY /target/ / # buildkit
# Tue, 01 Dec 2026 18:34:57 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Tue, 01 Dec 2026 18:34:57 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:1e6e7ca511b93bafc42241ad75a24d3a61d0ff7191dfcd2337b8c61b142d978b`  
		Last Modified: Tue, 24 Nov 2026 03:39:45 GMT  
		Size: 48.5 MB (48526379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bdae095a5e1967682906bd4de72089b39695c9f840e0639c2cae2c959288ec67`  
		Last Modified: Tue, 24 Nov 2026 04:39:23 GMT  
		Size: 23.9 MB (23873253 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:db1d5603818e4025d8c8e4b5578914535e7e3466d860768e69f957f49fc5fac8`  
		Last Modified: Tue, 24 Nov 2026 05:21:02 GMT  
		Size: 64.4 MB (64432507 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bbd2283a4674585437304fa1f603646311b14350dd78331b92b5ee3d7979a75b`  
		Last Modified: Tue, 01 Dec 2026 18:35:25 GMT  
		Size: 92.7 MB (92679135 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e43f7386e8a2dc60dc80af9ed5c2b78f0f177d267fad9f68bb3ca4c7678cb38b`  
		Last Modified: Tue, 01 Dec 2026 18:34:24 GMT  
		Size: 109.4 MB (109423300 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:75270f01ab40f508b9efef48317a2ccceda9c738fff3be23fec47b57995a4dab`  
		Last Modified: Tue, 01 Dec 2026 18:35:22 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-20261127-bookworm` - unknown; unknown

```console
$ docker pull golang@sha256:808f9cf5ae2bef637802ac7d7ae70649b4db1365cc3a0bd3207abea75cfa32b7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.5 MB (10529175 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3848bced7ff3aacea47e4bd245d95db7b23a368aa7cfb9d5fce09445e2434ffe`

```dockerfile
```

-	Layers:
	-	`sha256:0afc052be5230ec5e151a2c1a9ed59509b5946eb352c79ac97accb9a16f0c49a`  
		Last Modified: Tue, 01 Dec 2026 18:35:23 GMT  
		Size: 10.5 MB (10501073 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2067a45758156983e4aa9a0b835e1876ac8b5d5116d28a704ccc634feb834a4f`  
		Last Modified: Tue, 01 Dec 2026 18:35:22 GMT  
		Size: 28.1 KB (28102 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-20261127-bookworm` - linux; arm variant v7

```console
$ docker pull golang@sha256:43c3aced102f9594c1dfc5ef24efa71efc5ad911078a71e0de7a038b1b5c58fb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **297.4 MB (297383555 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dbdff2ca3455d69f292adfe10c5a9297fd2f73837033422b8b2be178269df458`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 05:15:57 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 06:41:58 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 01 Dec 2026 18:33:46 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		g++ 		gcc 		libc6-dev 		make 		pkg-config 	; 	dpkgArch="$(dpkg --print-architecture)"; 	if [ "$dpkgArch" = 'arm64' ]; then 		apt-get install -y --no-install-recommends binutils-gold; 	fi; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 01 Dec 2026 18:35:24 GMT
ENV GOTOOLCHAIN=local
# Tue, 01 Dec 2026 18:35:24 GMT
ENV GOPATH=/go
# Tue, 01 Dec 2026 18:35:24 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 01 Dec 2026 18:35:24 GMT
COPY /target/ / # buildkit
# Tue, 01 Dec 2026 18:35:27 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Tue, 01 Dec 2026 18:35:27 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:bf46e8a44ab51f3c808ab48aaf11399ad2da7d0966cd41620337234ab118fa7f`  
		Last Modified: Tue, 24 Nov 2026 03:39:44 GMT  
		Size: 44.2 MB (44223203 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dfd6ac0d814892f590af7533060e7d411f4b069b41846d6b77643c1ec671212d`  
		Last Modified: Tue, 24 Nov 2026 05:16:06 GMT  
		Size: 21.8 MB (21769445 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:22aecb817db0f9e40c6e19edcff5610744501481756bfd0fbc3b3cfe54d407ef`  
		Last Modified: Tue, 24 Nov 2026 06:42:14 GMT  
		Size: 59.7 MB (59697363 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2767b6cd725bcd832c4b22b5269a84c42e116153eba6a67a5dd4fa0be8289f16`  
		Last Modified: Tue, 01 Dec 2026 18:35:52 GMT  
		Size: 66.5 MB (66532348 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0e376dc9981f22e39b7af8a34a5c278d0215a274112276ebedd9bb2ecfeb335a`  
		Last Modified: Tue, 01 Dec 2026 18:35:30 GMT  
		Size: 105.2 MB (105161038 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f2da7757852c8790e49c57a102d67cfbd56a1b663657452a397c4e9535ce74f5`  
		Last Modified: Tue, 01 Dec 2026 18:35:50 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-20261127-bookworm` - unknown; unknown

```console
$ docker pull golang@sha256:ac2beef19d69e5b58cb633e4952e4df50f8bec0e14411adfd88cad12590fd8da
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.3 MB (10335981 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:339db5ab34e308ec5de3c7172edc06582e865b92b4f016cb4e6dfb05c44c6604`

```dockerfile
```

-	Layers:
	-	`sha256:d97bbc29f830efe934481338587e6bbafc9a94ceb705832d5f71bc7619af9bc7`  
		Last Modified: Tue, 01 Dec 2026 18:35:50 GMT  
		Size: 10.3 MB (10307767 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b30bf92a2c3624b6217b5ee94f06e5dd16ffff9e42f90427c45f77660bfdb160`  
		Last Modified: Tue, 01 Dec 2026 18:35:50 GMT  
		Size: 28.2 KB (28214 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-20261127-bookworm` - linux; arm64 variant v8

```console
$ docker pull golang@sha256:339463bb0f361465611bc9d94f0e31998f503842d255c1c7b61fb726682fb348
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **326.8 MB (326805896 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:872649373a9c7e3b1d2dad42af6aaa3c29a7ec50f96d3634fd365c6bd3d51d19`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 04:43:24 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 05:32:02 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 01 Dec 2026 18:34:17 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		g++ 		gcc 		libc6-dev 		make 		pkg-config 	; 	dpkgArch="$(dpkg --print-architecture)"; 	if [ "$dpkgArch" = 'arm64' ]; then 		apt-get install -y --no-install-recommends binutils-gold; 	fi; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 01 Dec 2026 18:35:18 GMT
ENV GOTOOLCHAIN=local
# Tue, 01 Dec 2026 18:35:18 GMT
ENV GOPATH=/go
# Tue, 01 Dec 2026 18:35:18 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 01 Dec 2026 18:35:18 GMT
COPY /target/ / # buildkit
# Tue, 01 Dec 2026 18:35:22 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Tue, 01 Dec 2026 18:35:22 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:5253071eb43403aa847239c81e354ab7f008a222e5f909eb323f9db555504a95`  
		Last Modified: Tue, 24 Nov 2026 03:39:43 GMT  
		Size: 48.4 MB (48412261 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:41e80db409d5b905f3c0d8228a2f82637b923bf2af30b11e87cb3b42e5e070d7`  
		Last Modified: Tue, 24 Nov 2026 04:43:36 GMT  
		Size: 23.4 MB (23440379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0c4d528de4b5383d96c1d03b858675d089f6dffcb1103cda3766265f17482fda`  
		Last Modified: Tue, 24 Nov 2026 05:32:20 GMT  
		Size: 64.5 MB (64528539 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2bfc7c6b7e2b0491a7c1dea597e25db712474ca3631678005f73b496e511a50d`  
		Last Modified: Tue, 01 Dec 2026 18:35:48 GMT  
		Size: 86.7 MB (86749065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:30a374968284194a2b3619fa757ff215a0c121811470e4abef41dbde8b5fd1bf`  
		Last Modified: Tue, 01 Dec 2026 18:34:51 GMT  
		Size: 103.7 MB (103675496 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:df6163a2498ff6d33eead2c6a2a15bc2c3551bd32382e5aeaf367eaef837359e`  
		Last Modified: Tue, 01 Dec 2026 18:35:46 GMT  
		Size: 124.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-20261127-bookworm` - unknown; unknown

```console
$ docker pull golang@sha256:0cca0f98222c1b0fa5359f83c4c55e1f50c14ea08926c1056204834605a600a2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.6 MB (10557134 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:11d17289947dc392b26f80f53ce7aabdbc50822696201d4055abeb33e76d7767`

```dockerfile
```

-	Layers:
	-	`sha256:0aacc7b6697e2f7f3fcb3e6d7087a78a6e03e963fee104d3049eb909248440ab`  
		Last Modified: Tue, 01 Dec 2026 18:35:46 GMT  
		Size: 10.5 MB (10528897 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f9a9293bd23d1667d4c3124261b6155ffb4b20ad74093ecb3e25e150197a23cb`  
		Last Modified: Tue, 01 Dec 2026 18:35:46 GMT  
		Size: 28.2 KB (28237 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-20261127-bookworm` - linux; 386

```console
$ docker pull golang@sha256:5a795506b42482d8b0aff41669ea85b532812d248e202654951ba96c3fe9f1d9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **337.7 MB (337747142 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:301557bb5a1707546ca2027bc4bc20e068fae978c06bfdbc86d0ac0a7dbacac0`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 04:41:03 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 05:24:20 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 01 Dec 2026 18:33:56 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		g++ 		gcc 		libc6-dev 		make 		pkg-config 	; 	dpkgArch="$(dpkg --print-architecture)"; 	if [ "$dpkgArch" = 'arm64' ]; then 		apt-get install -y --no-install-recommends binutils-gold; 	fi; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 01 Dec 2026 18:35:21 GMT
ENV GOTOOLCHAIN=local
# Tue, 01 Dec 2026 18:35:21 GMT
ENV GOPATH=/go
# Tue, 01 Dec 2026 18:35:21 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 01 Dec 2026 18:35:21 GMT
COPY /target/ / # buildkit
# Tue, 01 Dec 2026 18:35:23 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Tue, 01 Dec 2026 18:35:24 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:09060430fb43c1c139cc1889a4b8e7bb0d465c2c692e898e363029cce671f6ce`  
		Last Modified: Tue, 24 Nov 2026 03:39:50 GMT  
		Size: 49.5 MB (49515532 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:88783f32aad09b5608dad8e3ae3a279d819927fdfd70306f643bde0f0d4fee0c`  
		Last Modified: Tue, 24 Nov 2026 04:41:12 GMT  
		Size: 24.7 MB (24703788 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:76dab45eed6abc8d2bffa7ecbd77476aa63bebb9085d90a9465823b63c72419c`  
		Last Modified: Tue, 24 Nov 2026 05:24:37 GMT  
		Size: 66.3 MB (66278926 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cb8668fc9b842f6037ff5f33939ad91d73e049f3f065406c82b7f96ad9b6f9be`  
		Last Modified: Tue, 01 Dec 2026 18:35:50 GMT  
		Size: 90.1 MB (90099620 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f020dc9b04d22c43b5e4961c260f2301eedc09ed6da33aacc9936a1b322ccc3d`  
		Last Modified: Tue, 01 Dec 2026 18:35:19 GMT  
		Size: 107.1 MB (107149118 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eb8f323bdda7a3334c3d228de66185d15066c520131f91c3ca017c0cb1deda27`  
		Last Modified: Tue, 01 Dec 2026 18:35:40 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-20261127-bookworm` - unknown; unknown

```console
$ docker pull golang@sha256:be7660198c2aaf1b8583f3adca3a29e26f34e7f49b7a15a1124c637e1dfd57f4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.5 MB (10508722 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:04eda712f7b3ff9f0ccf22ef7b556399c0e916782bd302516a29b8e9718a1346`

```dockerfile
```

-	Layers:
	-	`sha256:a8db50f035411972927d2e2698c4ebaf3ef10d04b2b19410f49e82e897a2a08a`  
		Last Modified: Tue, 01 Dec 2026 18:35:49 GMT  
		Size: 10.5 MB (10480653 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c77e1bc178eba9499739bca7d046a4f72b4372f1fd7a5ca80e3f81a15ddd686e`  
		Last Modified: Tue, 01 Dec 2026 18:35:48 GMT  
		Size: 28.1 KB (28069 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-20261127-bookworm` - linux; ppc64le

```console
$ docker pull golang@sha256:042291a2122b1b37569a1e5497bdfdafb5ee05dad4e5030ff46d8c5a2752b1a0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **344.2 MB (344200749 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2670c99a4c70e46bbbff8c6adc706439843e67577aee1114d7e2d7c3df2a294e`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 06:50:38 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 14:03:00 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 01 Dec 2026 18:34:47 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		g++ 		gcc 		libc6-dev 		make 		pkg-config 	; 	dpkgArch="$(dpkg --print-architecture)"; 	if [ "$dpkgArch" = 'arm64' ]; then 		apt-get install -y --no-install-recommends binutils-gold; 	fi; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 01 Dec 2026 18:34:24 GMT
ENV GOTOOLCHAIN=local
# Tue, 01 Dec 2026 18:34:24 GMT
ENV GOPATH=/go
# Tue, 01 Dec 2026 18:34:24 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 01 Dec 2026 18:34:24 GMT
COPY /target/ / # buildkit
# Tue, 01 Dec 2026 18:34:54 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Tue, 01 Dec 2026 18:34:54 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:936a6a1e0c40eccb1f23047919ed843c0c969e4e372431764e94fd25b358e9c4`  
		Last Modified: Tue, 24 Nov 2026 03:39:19 GMT  
		Size: 52.4 MB (52368504 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5b7ed8c49f58d7cef751e5a8d933be1e5cbede20189d3feec192fcca8c63783a`  
		Last Modified: Tue, 24 Nov 2026 06:51:01 GMT  
		Size: 25.5 MB (25515180 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2f8a075a611c950b5418ef5c183f5c32939050bc2f1b43d9f568986900fa9b4b`  
		Last Modified: Tue, 24 Nov 2026 14:03:43 GMT  
		Size: 69.9 MB (69899368 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ed680942924f5ba2ce8324c40ff74e96304807a5d6968087eaef2bcea19affdd`  
		Last Modified: Tue, 01 Dec 2026 18:36:01 GMT  
		Size: 90.7 MB (90670948 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a0076ab471dc7a4958be0364c7a3b0a65d6a9a4fc11ef514bedabee4f7f3a436`  
		Last Modified: Tue, 01 Dec 2026 18:36:02 GMT  
		Size: 105.7 MB (105746591 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:503fe1a2b82383fa57dedda224b89b7a3f5584d3a1776c33659b136e86838c3c`  
		Last Modified: Tue, 01 Dec 2026 18:35:57 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-20261127-bookworm` - unknown; unknown

```console
$ docker pull golang@sha256:a1e41071169b2a46e95763544634acd4676a22f299e96c1346c48c69fdb98345
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.5 MB (10501704 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b0d1aeade8166ce15d232585ac74027dc202dda5e62352a3554add72037da5bc`

```dockerfile
```

-	Layers:
	-	`sha256:0323e81dc378f8c5914718203e5ff20d33782e9b2b08635db97defe98aa6493d`  
		Last Modified: Tue, 01 Dec 2026 18:35:58 GMT  
		Size: 10.5 MB (10473556 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:711af84cad8ca450fe92c05c78effc01aecf6461b3831324c3078693a27c2237`  
		Last Modified: Tue, 01 Dec 2026 18:35:57 GMT  
		Size: 28.1 KB (28148 bytes)  
		MIME: application/vnd.in-toto+json
