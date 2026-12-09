## `golang:latest`

```console
$ docker pull golang@sha256:a9a48511c94092783cd3f8021dc1588e1a8c38c7a1a1365dc14014785c9da7bc
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 16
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
	-	windows version 10.0.26100.34029; amd64
	-	windows version 10.0.20348.6016; amd64

### `golang:latest` - linux; amd64

```console
$ docker pull golang@sha256:6fe2543c0b54c17b8b2f76b53fa15c6b4136bcf5bbb2f3f142546d688ca39ae8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **323.4 MB (323356799 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6902aa6f9c1ed2f90e85d0ce2d9e5d4f0e50de1d47dc7a3b4f1c2bcb2d5f0f03`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 04:39:21 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Tue, 24 Nov 2026 05:21:18 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Tue, 08 Dec 2026 18:11:39 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		g++ 		gcc 		libc6-dev 		make 		pkgconf 	; 	dpkgArch="$(dpkg --print-architecture)"; 	if [ "$dpkgArch" = 'arm64' ]; then 		apt-get install -y --no-install-recommends binutils-gold; 	fi; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 08 Dec 2026 18:11:31 GMT
ENV GOLANG_VERSION=1.27.5
# Tue, 08 Dec 2026 18:11:31 GMT
ENV GOTOOLCHAIN=local
# Tue, 08 Dec 2026 18:11:31 GMT
ENV GOPATH=/go
# Tue, 08 Dec 2026 18:11:31 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 18:11:31 GMT
COPY /target/ / # buildkit
# Tue, 08 Dec 2026 18:11:40 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Tue, 08 Dec 2026 18:11:40 GMT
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
	-	`sha256:299a8534f335cda77fbe40ea636b09b9f35865c8c17f08adc28688106a77c0fa`  
		Last Modified: Tue, 08 Dec 2026 18:12:05 GMT  
		Size: 109.2 MB (109170030 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:690722e8f1df5048295007d73ea58a54f9aa14d3b57620d0c399b4aea0e5ad19`  
		Last Modified: Tue, 08 Dec 2026 18:11:54 GMT  
		Size: 71.3 MB (71307713 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:52d38569f8eac605fc1a03ce3d4b697d345de82d1558528a11b7cb554f75babb`  
		Last Modified: Tue, 08 Dec 2026 18:12:03 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:latest` - unknown; unknown

```console
$ docker pull golang@sha256:ba9fe6bebf76adf77345e93a098f88da87ff3231a1db865c49d06540bbfc11bf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.8 MB (10815499 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e3f680970b5e6a568ca66b80741caff906f711721543bb0036c7f502fe273741`

```dockerfile
```

-	Layers:
	-	`sha256:cd629ccfb32b09e3d139c2ad4f42d16a345f606aa54aa671247e9c751d77d9d8`  
		Last Modified: Tue, 08 Dec 2026 18:12:03 GMT  
		Size: 10.8 MB (10787128 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:aca0871365d7ee5e6ddb7a9836c7ccc43d9458c495e0a765de3c189bff9bde1b`  
		Last Modified: Tue, 08 Dec 2026 18:12:03 GMT  
		Size: 28.4 KB (28371 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:latest` - linux; arm variant v7

```console
$ docker pull golang@sha256:52ad568791e8dfba7bb2c089dc8fc8500ee800d694221e905c5934a625bee44d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **281.3 MB (281269268 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:75b81db2c4cb6605f980ffab5d1168ade3905edc29ab17c144a0fbc0ad09b7e4`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 05:16:12 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Tue, 24 Nov 2026 06:42:10 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Tue, 08 Dec 2026 18:09:20 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		g++ 		gcc 		libc6-dev 		make 		pkgconf 	; 	dpkgArch="$(dpkg --print-architecture)"; 	if [ "$dpkgArch" = 'arm64' ]; then 		apt-get install -y --no-install-recommends binutils-gold; 	fi; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 08 Dec 2026 18:09:16 GMT
ENV GOLANG_VERSION=1.27.5
# Tue, 08 Dec 2026 18:09:16 GMT
ENV GOTOOLCHAIN=local
# Tue, 08 Dec 2026 18:09:16 GMT
ENV GOPATH=/go
# Tue, 08 Dec 2026 18:09:16 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 18:09:16 GMT
COPY /target/ / # buildkit
# Tue, 08 Dec 2026 18:09:22 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Tue, 08 Dec 2026 18:09:22 GMT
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
	-	`sha256:f4434bc6df09ca2f00fa4cc1518abbc378394927e6713e8ca2b896778230be56`  
		Last Modified: Tue, 08 Dec 2026 18:09:46 GMT  
		Size: 79.2 MB (79200486 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9ab1b16b7ce700d88e00cf2de6e1615fb85096a45e14844432f05fdb0d32a09a`  
		Last Modified: Tue, 08 Dec 2026 18:09:36 GMT  
		Size: 69.8 MB (69819640 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ebf42dd59a82066a848fac08b17f174eacdcb9099997aaac2363bf591744dc00`  
		Last Modified: Tue, 08 Dec 2026 18:09:44 GMT  
		Size: 125.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:latest` - unknown; unknown

```console
$ docker pull golang@sha256:edac91ffb25974d79efd4220cec9b88f30f7566f499bd9a066ccc4921fd151b0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.6 MB (10611555 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5f47b2bdf5851c355e4a52b3526db67a6daf9a44e1777be3bc166c6c5e6757ab`

```dockerfile
```

-	Layers:
	-	`sha256:6b8655ec158c8812955f730c96c9dd3f127b2f755f37b1926dbcd4527eb108a8`  
		Last Modified: Tue, 08 Dec 2026 18:09:44 GMT  
		Size: 10.6 MB (10583050 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d8f3d1ee2f8fa1eb57a45dbc6ef1285528e3f39e11072dae7711380a884433bd`  
		Last Modified: Tue, 08 Dec 2026 18:09:44 GMT  
		Size: 28.5 KB (28505 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:latest` - linux; arm64 variant v8

```console
$ docker pull golang@sha256:415670ab4a30986227548917c70397d4197aaed50dd7d0e79a2bb29803b1ac1d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **315.7 MB (315671680 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9f5b3f30f3c4d793dd26cdc22e3aee85695add86e3ff47577b78378054f13b68`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 04:43:37 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Tue, 24 Nov 2026 05:33:12 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Tue, 08 Dec 2026 18:12:15 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		g++ 		gcc 		libc6-dev 		make 		pkgconf 	; 	dpkgArch="$(dpkg --print-architecture)"; 	if [ "$dpkgArch" = 'arm64' ]; then 		apt-get install -y --no-install-recommends binutils-gold; 	fi; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 08 Dec 2026 18:12:06 GMT
ENV GOLANG_VERSION=1.27.5
# Tue, 08 Dec 2026 18:12:06 GMT
ENV GOTOOLCHAIN=local
# Tue, 08 Dec 2026 18:12:06 GMT
ENV GOPATH=/go
# Tue, 08 Dec 2026 18:12:06 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 18:12:06 GMT
COPY /target/ / # buildkit
# Tue, 08 Dec 2026 18:12:17 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Tue, 08 Dec 2026 18:12:17 GMT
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
	-	`sha256:5e5ddba2af43741065824e47707b9fb2d5c9ffe57c70fbf2a17575df131135f3`  
		Last Modified: Tue, 08 Dec 2026 18:12:44 GMT  
		Size: 105.4 MB (105352112 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aaea1a0a974c5e19d53ec377804f10ddc918cd382c52d925b3e8da583dacfdb7`  
		Last Modified: Tue, 08 Dec 2026 18:12:32 GMT  
		Size: 67.9 MB (67869450 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ba342e47eaef4d1d4c97d80b27db0b279086860e99f6e1bd3bc82198bebb38c8`  
		Last Modified: Tue, 08 Dec 2026 18:12:41 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:latest` - unknown; unknown

```console
$ docker pull golang@sha256:9113afc6dd92797166d75cd2c7ef50561ec4f0606c0dba580ed0961addc50d29
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.9 MB (10935546 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1ae100aefc964281139fb31eacb9067fa65a182a4173dace48ab97910a2c03c7`

```dockerfile
```

-	Layers:
	-	`sha256:b00af6f803a2af6930089641f206f34a4fe9be364887f99106c3108d75705131`  
		Last Modified: Tue, 08 Dec 2026 18:12:42 GMT  
		Size: 10.9 MB (10906995 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:bc61053ada53bb2065cdb170bc92dd3f14e61cc89bd983997d9ce5e1a78b8155`  
		Last Modified: Tue, 08 Dec 2026 18:12:41 GMT  
		Size: 28.6 KB (28551 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:latest` - linux; 386

```console
$ docker pull golang@sha256:fe62f1238c5540ac3c1a15eccba1050b2d01dfcbfd4bdaee10c19bebf5eb8b0f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **324.3 MB (324316270 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:feb015bf11629578494ef950177eeb158825d4d6ddd0bba504295ee17805e89e`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 04:41:30 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Tue, 24 Nov 2026 05:25:00 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Tue, 08 Dec 2026 18:09:10 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		g++ 		gcc 		libc6-dev 		make 		pkgconf 	; 	dpkgArch="$(dpkg --print-architecture)"; 	if [ "$dpkgArch" = 'arm64' ]; then 		apt-get install -y --no-install-recommends binutils-gold; 	fi; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 08 Dec 2026 18:09:01 GMT
ENV GOLANG_VERSION=1.27.5
# Tue, 08 Dec 2026 18:09:01 GMT
ENV GOTOOLCHAIN=local
# Tue, 08 Dec 2026 18:09:01 GMT
ENV GOPATH=/go
# Tue, 08 Dec 2026 18:09:01 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 18:09:01 GMT
COPY /target/ / # buildkit
# Tue, 08 Dec 2026 18:09:11 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Tue, 08 Dec 2026 18:09:11 GMT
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
	-	`sha256:d2bd0d5e2df71ff5a9d6fbd4407c0af4e881c4eb97bb558e3fca92fc0822476d`  
		Last Modified: Tue, 08 Dec 2026 18:09:38 GMT  
		Size: 107.2 MB (107226303 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:06608488adf0d2ad22b17ec59193ec09c2f72243b85395b530164b75dfd050a8`  
		Last Modified: Tue, 08 Dec 2026 18:09:17 GMT  
		Size: 69.5 MB (69496684 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dff028941d8114a94dcc0d3659ab051f26d8ca6c2e32454bc9fd6f7cca91b461`  
		Last Modified: Tue, 08 Dec 2026 18:09:32 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:latest` - unknown; unknown

```console
$ docker pull golang@sha256:bf44a1d672333f091e53b9f0cd1aef10b4a9841aa2af1e0f0f34a510f36231cb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.8 MB (10786691 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:43954f5a49872be5b21662e197a96939424e4ca17f55d000b653e742f2c2b737`

```dockerfile
```

-	Layers:
	-	`sha256:f094b75ed29f17872a2a309af6c74a856a3bff06e44510c42e8834e43c4d3033`  
		Last Modified: Tue, 08 Dec 2026 18:09:36 GMT  
		Size: 10.8 MB (10758377 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:09d4199c3b9493a178d46ca7b6d59a93c7ee47c5179a142db48556b8ddd075e7`  
		Last Modified: Tue, 08 Dec 2026 18:09:35 GMT  
		Size: 28.3 KB (28314 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:latest` - linux; ppc64le

```console
$ docker pull golang@sha256:679f53e1b43e7bea270811e647db970eec682a6ee16bdb7e7142b343c26e06da
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **322.7 MB (322685714 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7d8bea5f2de435ffdc6503989702bd1ed1ab84484b1a37f99be8d837b10191ea`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 06:52:44 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Tue, 24 Nov 2026 14:04:57 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Tue, 08 Dec 2026 18:29:06 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		g++ 		gcc 		libc6-dev 		make 		pkgconf 	; 	dpkgArch="$(dpkg --print-architecture)"; 	if [ "$dpkgArch" = 'arm64' ]; then 		apt-get install -y --no-install-recommends binutils-gold; 	fi; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 08 Dec 2026 18:28:47 GMT
ENV GOLANG_VERSION=1.27.5
# Tue, 08 Dec 2026 18:28:47 GMT
ENV GOTOOLCHAIN=local
# Tue, 08 Dec 2026 18:28:47 GMT
ENV GOPATH=/go
# Tue, 08 Dec 2026 18:28:47 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 18:28:47 GMT
COPY /target/ / # buildkit
# Tue, 08 Dec 2026 18:29:11 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Tue, 08 Dec 2026 18:29:11 GMT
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
	-	`sha256:8fb5d01ca9cc56854a862bb0359026e65160ea724c363269ac15ad84e99eab5f`  
		Last Modified: Tue, 08 Dec 2026 18:30:12 GMT  
		Size: 100.7 MB (100680658 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:79bba621edd335231d242a0d9bdc31183d4b2161e7825c9f050dabff40abc23f`  
		Last Modified: Tue, 08 Dec 2026 18:30:12 GMT  
		Size: 68.6 MB (68645037 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e59a4bd5c78083ab5366d2ec448bda6146422761cc7bd4ca629252b97cde7986`  
		Last Modified: Tue, 08 Dec 2026 18:30:08 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:latest` - unknown; unknown

```console
$ docker pull golang@sha256:fe46d21c403a9497d30950dd758d1d853aa6058324192d741da70a023a6c0900
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.8 MB (10811376 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:53e8d596c1b1dfa95f038f772c75506719b9aa5995acf36056240f0a7e00705b`

```dockerfile
```

-	Layers:
	-	`sha256:c5f59a7d5fb5687ac3ad09698bc8307fa386c2e510a2173fb691b2ae04d67d93`  
		Last Modified: Tue, 08 Dec 2026 18:30:09 GMT  
		Size: 10.8 MB (10782933 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7e1e700a6586365b34a39227565d82ac29ac6b10342b9926fea92e97c6c27016`  
		Last Modified: Tue, 08 Dec 2026 18:30:08 GMT  
		Size: 28.4 KB (28443 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:latest` - linux; riscv64

```console
$ docker pull golang@sha256:3bdb2468f533bce46b0a5553219835b7fe7a3ecac81119704c370c2199dcc228
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **340.8 MB (340831688 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bf6cbbdae8f9525b3ae39b9dbd42260dc4f5765d990f1c966080a4f381aedc22`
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
# Mon, 30 Nov 2026 22:44:54 GMT
ENV GOLANG_VERSION=1.27.4
# Mon, 30 Nov 2026 22:44:54 GMT
ENV GOTOOLCHAIN=local
# Mon, 30 Nov 2026 22:44:54 GMT
ENV GOPATH=/go
# Mon, 30 Nov 2026 22:44:54 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 22:44:54 GMT
COPY /target/ / # buildkit
# Mon, 30 Nov 2026 22:45:30 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Mon, 30 Nov 2026 22:45:30 GMT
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
	-	`sha256:b9795cba6dd160f3c15d8025d2d30912eedffd2eb3c226c21bab4064243c1680`  
		Last Modified: Mon, 16 Nov 2026 05:31:41 GMT  
		Size: 69.2 MB (69249145 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4de28ab62fbe820577f9dfa1304f548d87407353ff13f650fe203d47fb795c89`  
		Last Modified: Mon, 30 Nov 2026 22:53:28 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:latest` - unknown; unknown

```console
$ docker pull golang@sha256:d811300a1cb7d386dc17a409212039bbc23d6d7bf3a2f00631e4ba09b34a0f08
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.9 MB (10892687 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7956c86581e6a12be6c29bb21396365e41bd0d700b024c270b62eb86e5f2d4dd`

```dockerfile
```

-	Layers:
	-	`sha256:a4e5113d28bd94e2eb7a11ca6fe8d4530ee034228df145b888362d46db136fc4`  
		Last Modified: Mon, 30 Nov 2026 22:53:31 GMT  
		Size: 10.9 MB (10864238 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a91a3df5e8981c5181cbc210d45baebe65f0fe8526ab1bd9a56cd6a8f886d725`  
		Last Modified: Mon, 30 Nov 2026 22:53:28 GMT  
		Size: 28.4 KB (28449 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:latest` - linux; s390x

```console
$ docker pull golang@sha256:38284ed19b347aadb0aa7f00a2beb2b9d1fb3ffd876fc2846f0e71295dac7d04
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **297.7 MB (297708835 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f72f0d979af98fb9434a8b7570ff8835e5208aa2848d7fcdf2f9902c8072600e`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 04:53:24 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Tue, 24 Nov 2026 05:41:58 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Tue, 08 Dec 2026 18:16:01 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		g++ 		gcc 		libc6-dev 		make 		pkgconf 	; 	dpkgArch="$(dpkg --print-architecture)"; 	if [ "$dpkgArch" = 'arm64' ]; then 		apt-get install -y --no-install-recommends binutils-gold; 	fi; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 08 Dec 2026 18:15:47 GMT
ENV GOLANG_VERSION=1.27.5
# Tue, 08 Dec 2026 18:15:47 GMT
ENV GOTOOLCHAIN=local
# Tue, 08 Dec 2026 18:15:47 GMT
ENV GOPATH=/go
# Tue, 08 Dec 2026 18:15:47 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 18:15:47 GMT
COPY /target/ / # buildkit
# Tue, 08 Dec 2026 18:16:04 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Tue, 08 Dec 2026 18:16:04 GMT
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
	-	`sha256:eeff94ac52bbb76968bbc66aaa5f8f9bc3898b1fcf26c136336f97cf3ffe925c`  
		Last Modified: Tue, 08 Dec 2026 18:16:44 GMT  
		Size: 82.3 MB (82283348 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4cc8796fdfe09b0348c732265bac72778fbf489510d814857d173d8ddc025de3`  
		Last Modified: Tue, 08 Dec 2026 18:16:44 GMT  
		Size: 70.4 MB (70449860 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dfabdd655f7dacdc871e1ac457fa95cc02aa1178e08bddf34fa3bbc1164fc304`  
		Last Modified: Tue, 08 Dec 2026 18:16:42 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:latest` - unknown; unknown

```console
$ docker pull golang@sha256:5e3a5f66b40d23dc8c9028f3af2da73a3134050358525d7473c9692dd4258f1b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.6 MB (10626390 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:86d977651b1da48eea07be5c775c8d1a8a06a89e6aca9f15e0a27165ba707570`

```dockerfile
```

-	Layers:
	-	`sha256:8561cd4307612bd3a84b06d6a5200816183014d1a818c8811069d93cb37d158a`  
		Last Modified: Tue, 08 Dec 2026 18:16:42 GMT  
		Size: 10.6 MB (10598023 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7b553b61fe255499aaac1dc241572a2d41ce8f85929c89a4148e52fc0ad0ba97`  
		Last Modified: Tue, 08 Dec 2026 18:16:42 GMT  
		Size: 28.4 KB (28367 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:latest` - windows version 10.0.26100.34029; amd64

```console
$ docker pull golang@sha256:d6d8738e15bbcb873398545049cb4aab7514e5459f4dabebb1d9a5c17849d1c7
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 GB (2535220047 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a314300b316bd430f614964c1094071c4753731fa7646cd3b6713f05dddc3efb`
-	Default Command: `["c:\\windows\\system32\\cmd.exe"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Sun, 11 Jan 2026 09:57:36 GMT
RUN Apply image 10.0.26100.32230
# Sat, 05 Dec 2026 21:01:55 GMT
RUN Install update 10.0.26100.34029
# Tue, 08 Dec 2026 22:11:28 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Tue, 08 Dec 2026 22:18:58 GMT
ENV GIT_VERSION=2.56.1
# Tue, 08 Dec 2026 22:18:59 GMT
ENV GIT_TAG=v2.56.1.windows.1
# Tue, 08 Dec 2026 22:18:59 GMT
ENV GIT_DOWNLOAD_URL=https://github.com/git-for-windows/git/releases/download/v2.56.1.windows.1/MinGit-2.56.1-64-bit.zip
# Tue, 08 Dec 2026 22:19:00 GMT
ENV GIT_DOWNLOAD_SHA256=4a92850b6e917da4fd010669b614b55dccf5b0ec333a534cc4be4700dfefdafd
# Tue, 08 Dec 2026 22:19:11 GMT
RUN Write-Host ('Downloading {0} ...' -f $env:GIT_DOWNLOAD_URL); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $env:GIT_DOWNLOAD_URL -OutFile 'git.zip'; 		Write-Host ('Verifying sha256 ({0}) ...' -f $env:GIT_DOWNLOAD_SHA256); 	if ((Get-FileHash git.zip -Algorithm sha256).Hash -ne $env:GIT_DOWNLOAD_SHA256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Expanding ...'; 	Expand-Archive -Path git.zip -DestinationPath C:\git\.; 		Write-Host 'Removing ...'; 	Remove-Item git.zip -Force; 		Write-Host 'Updating PATH ...'; 	$env:PATH = 'C:\git\cmd;C:\git\ucrt64\bin;C:\git\usr\bin;' + $env:PATH; 	[Environment]::SetEnvironmentVariable('PATH', $env:PATH, [EnvironmentVariableTarget]::Machine); 		Write-Host 'Verifying install ("git version") ...'; 	git version; 		Write-Host 'Complete.';
# Tue, 08 Dec 2026 22:19:12 GMT
ENV GOPATH=C:\go
# Tue, 08 Dec 2026 22:19:18 GMT
RUN $newPath = ('{0}\bin;C:\Program Files\Go\bin;{1}' -f $env:GOPATH, $env:PATH); 	Write-Host ('Updating PATH: {0}' -f $newPath); 	[Environment]::SetEnvironmentVariable('PATH', $newPath, [EnvironmentVariableTarget]::Machine);
# Tue, 08 Dec 2026 22:19:18 GMT
ENV GOLANG_VERSION=1.27.5
# Tue, 08 Dec 2026 22:20:42 GMT
RUN $url = 'https://dl.google.com/go/go1.27.5.windows-amd64.zip'; 	Write-Host ('Downloading {0} ...' -f $url); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $url -OutFile 'go.zip'; 		$sha256 = 'd32fac0b088b92c35df5c230fd5e8a71f3b68c5196c5c53dd349cbcb989e1847'; 	Write-Host ('Verifying sha256 ({0}) ...' -f $sha256); 	if ((Get-FileHash go.zip -Algorithm sha256).Hash -ne $sha256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Expanding ...'; 	Expand-Archive go.zip -DestinationPath C:\; 		Write-Host 'Moving ...'; 	Move-Item -Path C:\go -Destination 'C:\Program Files\Go'; 		Write-Host 'Removing ...'; 	Remove-Item go.zip -Force; 		Write-Host 'Verifying install ("go version") ...'; 	go version; 		Write-Host 'Complete.';
# Tue, 08 Dec 2026 22:20:43 GMT
WORKDIR C:\go
```

-	Layers:
	-	`sha256:0938cf51b672b81c9804d1d5f0c57031c931f41b279270e84820c63642d6a3bd`  
		Last Modified: Tue, 10 Feb 2026 18:56:17 GMT  
		Size: 1.5 GB (1523059351 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:e16d773b740479fd6c8a2c9f30ce11d52ad7f5584944894ef1df8e0a8d978c71`  
		Last Modified: Tue, 08 Dec 2026 18:59:56 GMT  
		Size: 894.5 MB (894497090 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:187862e1f6d9ccd44305d9cd2145ba519ca971429f98c65388c6805e0509525a`  
		Last Modified: Tue, 08 Dec 2026 22:13:15 GMT  
		Size: 1.3 KB (1292 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:24159ab8ffac755b968d7c214afd7998f329a9f0a7a94bf28f766e5a489101d8`  
		Last Modified: Tue, 08 Dec 2026 22:20:58 GMT  
		Size: 1.3 KB (1287 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:c3f2e26ab10a7f311030731620f992886be5548f042da42822588a2b57b6fd58`  
		Last Modified: Tue, 08 Dec 2026 22:20:56 GMT  
		Size: 1.3 KB (1285 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:0eed519b6df75c9b1bdf70f5d4251645b3822ef8479016a7f6f4bcb724d91679`  
		Last Modified: Tue, 08 Dec 2026 22:20:56 GMT  
		Size: 1.3 KB (1302 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:f927be50120ff5f6cb11e03a4261c6816603718387c4bcbb7af41b0aa169cd76`  
		Last Modified: Tue, 08 Dec 2026 22:20:56 GMT  
		Size: 1.3 KB (1261 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:3c4f65887e115e81a330dc23ff7fa51b0934c816e8903810d48a324cddcb1f2b`  
		Last Modified: Tue, 08 Dec 2026 22:21:01 GMT  
		Size: 43.3 MB (43347155 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b3320f0a50ab436c1aa62905c70864d82dd29f48adb77de96148d5120c60638b`  
		Last Modified: Tue, 08 Dec 2026 22:20:54 GMT  
		Size: 1.3 KB (1294 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:c8b9c241bc1e886a4bb39df37ba10b9533a99d0a9c686af3f9207e85b0ab4189`  
		Last Modified: Tue, 08 Dec 2026 22:20:55 GMT  
		Size: 344.1 KB (344057 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:30243414fe3dcdbdd5358974c3c7db73ffd3ca9560f6acef3c1b3ff999923b7f`  
		Last Modified: Tue, 08 Dec 2026 22:20:54 GMT  
		Size: 1.3 KB (1290 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:e171e87c4dc400319783647019a11689f7d71ba7a3a69baf3020434a840e2e70`  
		Last Modified: Tue, 08 Dec 2026 22:21:05 GMT  
		Size: 74.0 MB (73961970 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:6299d6d0b5549ef41dbe7042c15172522db75dbdc429a662161cd3e3cf115803`  
		Last Modified: Tue, 08 Dec 2026 22:20:54 GMT  
		Size: 1.4 KB (1413 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip

### `golang:latest` - windows version 10.0.20348.6016; amd64

```console
$ docker pull golang@sha256:8bd28d9813c0cf49adf287bd86c3d7058e879f2cc991c54af611733e3c067fa4
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 GB (2378896674 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8ef3f5bcc18e61476fdb95f2901dc238ef3c4003416979ff6712bf4556b2b628`
-	Default Command: `["c:\\windows\\system32\\cmd.exe"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Thu, 09 Oct 2025 07:51:18 GMT
RUN Apply image 10.0.20348.4294
# Mon, 07 Dec 2026 01:50:05 GMT
RUN Install update 10.0.20348.6016
# Tue, 08 Dec 2026 22:03:41 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Tue, 08 Dec 2026 22:20:02 GMT
ENV GIT_VERSION=2.56.1
# Tue, 08 Dec 2026 22:20:03 GMT
ENV GIT_TAG=v2.56.1.windows.1
# Tue, 08 Dec 2026 22:20:03 GMT
ENV GIT_DOWNLOAD_URL=https://github.com/git-for-windows/git/releases/download/v2.56.1.windows.1/MinGit-2.56.1-64-bit.zip
# Tue, 08 Dec 2026 22:20:04 GMT
ENV GIT_DOWNLOAD_SHA256=4a92850b6e917da4fd010669b614b55dccf5b0ec333a534cc4be4700dfefdafd
# Tue, 08 Dec 2026 22:20:17 GMT
RUN Write-Host ('Downloading {0} ...' -f $env:GIT_DOWNLOAD_URL); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $env:GIT_DOWNLOAD_URL -OutFile 'git.zip'; 		Write-Host ('Verifying sha256 ({0}) ...' -f $env:GIT_DOWNLOAD_SHA256); 	if ((Get-FileHash git.zip -Algorithm sha256).Hash -ne $env:GIT_DOWNLOAD_SHA256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Expanding ...'; 	Expand-Archive -Path git.zip -DestinationPath C:\git\.; 		Write-Host 'Removing ...'; 	Remove-Item git.zip -Force; 		Write-Host 'Updating PATH ...'; 	$env:PATH = 'C:\git\cmd;C:\git\ucrt64\bin;C:\git\usr\bin;' + $env:PATH; 	[Environment]::SetEnvironmentVariable('PATH', $env:PATH, [EnvironmentVariableTarget]::Machine); 		Write-Host 'Verifying install ("git version") ...'; 	git version; 		Write-Host 'Complete.';
# Tue, 08 Dec 2026 22:20:18 GMT
ENV GOPATH=C:\go
# Tue, 08 Dec 2026 22:20:24 GMT
RUN $newPath = ('{0}\bin;C:\Program Files\Go\bin;{1}' -f $env:GOPATH, $env:PATH); 	Write-Host ('Updating PATH: {0}' -f $newPath); 	[Environment]::SetEnvironmentVariable('PATH', $newPath, [EnvironmentVariableTarget]::Machine);
# Tue, 08 Dec 2026 22:20:24 GMT
ENV GOLANG_VERSION=1.27.5
# Tue, 08 Dec 2026 22:21:52 GMT
RUN $url = 'https://dl.google.com/go/go1.27.5.windows-amd64.zip'; 	Write-Host ('Downloading {0} ...' -f $url); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $url -OutFile 'go.zip'; 		$sha256 = 'd32fac0b088b92c35df5c230fd5e8a71f3b68c5196c5c53dd349cbcb989e1847'; 	Write-Host ('Verifying sha256 ({0}) ...' -f $sha256); 	if ((Get-FileHash go.zip -Algorithm sha256).Hash -ne $sha256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Expanding ...'; 	Expand-Archive go.zip -DestinationPath C:\; 		Write-Host 'Moving ...'; 	Move-Item -Path C:\go -Destination 'C:\Program Files\Go'; 		Write-Host 'Removing ...'; 	Remove-Item go.zip -Force; 		Write-Host 'Verifying install ("go version") ...'; 	go version; 		Write-Host 'Complete.';
# Tue, 08 Dec 2026 22:21:54 GMT
WORKDIR C:\go
```

-	Layers:
	-	`sha256:3cc21a1b754848d23f00aa65cb94ec34c9a5dc6028b3aada42039c824738d02f`  
		Last Modified: Tue, 14 Oct 2025 18:58:34 GMT  
		Size: 1.5 GB (1489019076 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:59e1b28cb235d4a139933672e8845aaf1a3eb04e08fee3883654c068e747aff4`  
		Last Modified: Tue, 08 Dec 2026 18:20:08 GMT  
		Size: 772.3 MB (772258968 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:655dcf0669aa4150f9ec604aaefa8753dea5f534103c1c794ed5bf58e35ec30a`  
		Last Modified: Tue, 08 Dec 2026 22:04:41 GMT  
		Size: 1.3 KB (1321 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:e7c7a67249e2e7a531fbca330108ac67ede03347e232aa47b615b5c546b9f295`  
		Last Modified: Tue, 08 Dec 2026 22:22:11 GMT  
		Size: 1.3 KB (1327 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:4e58483e9fba97f29ac068f656b537d2fec5c243ed54057ae75722deb8422aef`  
		Last Modified: Tue, 08 Dec 2026 22:22:09 GMT  
		Size: 1.3 KB (1287 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:a931279459dc8c44c109341da2ecdd6dc2912d07e954ad5fbc0186a40a5fa06d`  
		Last Modified: Tue, 08 Dec 2026 22:22:09 GMT  
		Size: 1.3 KB (1291 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:f4198c8a0ebb1bf09bb6a2594b5db50ac75c85610c0f1f962937f773ff6360a4`  
		Last Modified: Tue, 08 Dec 2026 22:22:09 GMT  
		Size: 1.3 KB (1319 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:137f5fd82b21a170e65f154802b5da64d17d65b03ae378b6cdc3fe2a344f905c`  
		Last Modified: Tue, 08 Dec 2026 22:22:13 GMT  
		Size: 43.3 MB (43338303 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:549fac07000f385b29b6a00c700b543becf1151ffdf900a8335b2ec80df37e1b`  
		Last Modified: Tue, 08 Dec 2026 22:22:07 GMT  
		Size: 1.3 KB (1292 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:405cdaef9d79819b44fcc5ae6f1e8f1405578b70f38869d43e7e7296f9e10b72`  
		Last Modified: Tue, 08 Dec 2026 22:22:07 GMT  
		Size: 328.6 KB (328650 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:284c07de3b7bd523a581caf11cbd8cc6da3e9efead4467fe027dc85ce36300ca`  
		Last Modified: Tue, 08 Dec 2026 22:22:07 GMT  
		Size: 1.3 KB (1288 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:c42bddc77cef3e83300248813b0924c1326bfb636de6df4d964aed47c22ba909`  
		Last Modified: Tue, 08 Dec 2026 22:22:17 GMT  
		Size: 73.9 MB (73941080 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:def81a7c6c6a873e84d62573326e74410451c6d85cb010cb47f113462f97c2c8`  
		Last Modified: Tue, 08 Dec 2026 22:22:07 GMT  
		Size: 1.5 KB (1472 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
