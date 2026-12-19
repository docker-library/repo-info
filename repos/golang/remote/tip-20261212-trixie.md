## `golang:tip-20261212-trixie`

```console
$ docker pull golang@sha256:474f16759d0f362fcb5740082c9c526d06977970fe19a26f64af9e1acc24dcd6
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

### `golang:tip-20261212-trixie` - linux; amd64

```console
$ docker pull golang@sha256:84be455bacf008d503e1ac59d9065bcad3f723f3e0cc1cec366a2bf13bb1b54f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **356.5 MB (356510802 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c01ac6d4f4a057e201a4a0e32ef1eb09cfad2d134953ce4274fd8ee28611b4d6`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:40:48 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 03:26:20 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 05:15:21 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		g++ 		gcc 		libc6-dev 		make 		pkgconf 	; 	dpkgArch="$(dpkg --print-architecture)"; 	if [ "$dpkgArch" = 'arm64' ]; then 		apt-get install -y --no-install-recommends binutils-gold; 	fi; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 05:16:34 GMT
ENV GOTOOLCHAIN=local
# Sat, 19 Dec 2026 05:16:34 GMT
ENV GOPATH=/go
# Sat, 19 Dec 2026 05:16:34 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 05:16:34 GMT
COPY /target/ / # buildkit
# Sat, 19 Dec 2026 05:16:37 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Sat, 19 Dec 2026 05:16:37 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:b0a8c25fcc4a1bd6fb20746ceefa341604da76e8a8044eb166aa1ed4933a72c4`  
		Last Modified: Sat, 19 Dec 2026 01:17:06 GMT  
		Size: 49.5 MB (49503992 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:698d49b613c78a19f8c2d838a0048c4fc6942f43eb91b6a85d83ed5b1696a360`  
		Last Modified: Sat, 19 Dec 2026 02:40:57 GMT  
		Size: 25.6 MB (25619242 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dd02494ead16a1ff24a4c73be11e5c9019b55a7e0ebf1eba25a4a363e9e48cc2`  
		Last Modified: Sat, 19 Dec 2026 03:26:42 GMT  
		Size: 68.0 MB (68012946 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:02c502f94f735ba45830d3067a65eb0dd1e01c1abfff9f0abc7a54a5cae30231`  
		Last Modified: Sat, 19 Dec 2026 05:17:04 GMT  
		Size: 102.6 MB (102611737 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ef7da820a8c4969b9aa4da360a6ec5c841d429a7f3d1f627f3a65b53cc77d69c`  
		Last Modified: Mon, 14 Dec 2026 21:45:15 GMT  
		Size: 110.8 MB (110762727 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1f858c5c95f69bb5982d8e3451d4c521d20d06f4076060b56fa542dd6cf2a849`  
		Last Modified: Sat, 19 Dec 2026 05:17:01 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-20261212-trixie` - unknown; unknown

```console
$ docker pull golang@sha256:da7c654ca32a777635c229de13912cd94beaff460c67bf0eceae35b81b7093af
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.0 MB (10951380 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9f5036cef71f1f4d71ff700bcffe38622aca3a8e77723e8525bae2e610d3280a`

```dockerfile
```

-	Layers:
	-	`sha256:07361a43dcf5782d3661d5f0965cfe0904c0b3b1a9a671a758593bd3abf2ae75`  
		Last Modified: Sat, 19 Dec 2026 05:17:02 GMT  
		Size: 10.9 MB (10922703 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6ded84b6be065f060f121c8e2665c9c4a9a0dcae85914610e73aaf85340c2899`  
		Last Modified: Sat, 19 Dec 2026 05:17:01 GMT  
		Size: 28.7 KB (28677 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-20261212-trixie` - linux; arm variant v7

```console
$ docker pull golang@sha256:3f94c1b3ea8ead8e3e973c267cd1c2c97ddd59ae017d3aace18296048b327d4c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **317.9 MB (317879131 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0e9d8f15a1cbf035bc36375aba4d84240b01f823b85c92e4608c9988e258bf70`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 05:16:12 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Tue, 24 Nov 2026 06:42:10 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Mon, 14 Dec 2026 21:39:46 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		g++ 		gcc 		libc6-dev 		make 		pkgconf 	; 	dpkgArch="$(dpkg --print-architecture)"; 	if [ "$dpkgArch" = 'arm64' ]; then 		apt-get install -y --no-install-recommends binutils-gold; 	fi; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 14 Dec 2026 21:41:15 GMT
ENV GOTOOLCHAIN=local
# Mon, 14 Dec 2026 21:41:15 GMT
ENV GOPATH=/go
# Mon, 14 Dec 2026 21:41:15 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 14 Dec 2026 21:41:15 GMT
COPY /target/ / # buildkit
# Mon, 14 Dec 2026 21:41:18 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Mon, 14 Dec 2026 21:41:18 GMT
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
	-	`sha256:b750e94af31477a7deba33405b5923741604732f17c597dfc94728529d887271`  
		Last Modified: Mon, 14 Dec 2026 21:41:45 GMT  
		Size: 79.2 MB (79200426 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:20cbf3ae4de849389f650b7bee100389529ca543bce788608b500a5588a0b334`  
		Last Modified: Mon, 14 Dec 2026 21:41:46 GMT  
		Size: 106.4 MB (106429562 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3bbbdf499cb2c112348db0abecb5eb5f5d8e3a334f2796da4877568fa7fb1162`  
		Last Modified: Mon, 14 Dec 2026 21:41:42 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-20261212-trixie` - unknown; unknown

```console
$ docker pull golang@sha256:a6d4c36bc650cca9bd342ca54983f10f6a87a146ad092e42365dec3c8aabe376
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.6 MB (10611908 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d123512d576acfc2e706a070b55f9332f2e4ff0b1c0e1b532b78b91fabc49d28`

```dockerfile
```

-	Layers:
	-	`sha256:e86b0869bdc61af968122976987ec6ddb703b61eb5543d6974f8863a6a5be957`  
		Last Modified: Mon, 14 Dec 2026 21:41:43 GMT  
		Size: 10.6 MB (10583107 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3faa2cb85c060f03cbc83725ea1a778085113d64efdf68d41db880665ce32178`  
		Last Modified: Mon, 14 Dec 2026 21:41:42 GMT  
		Size: 28.8 KB (28801 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-20261212-trixie` - linux; arm64 variant v8

```console
$ docker pull golang@sha256:39f3b3397c39f948ab2972239988607dbda152af9e14dd7729095a06d8e5dbe1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **346.4 MB (346362701 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7d7e28add07bc484448a9e70be0290a777dcefbbfe1e5bc18533b6c82738efdb`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:45:02 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 03:36:11 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 05:16:17 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		g++ 		gcc 		libc6-dev 		make 		pkgconf 	; 	dpkgArch="$(dpkg --print-architecture)"; 	if [ "$dpkgArch" = 'arm64' ]; then 		apt-get install -y --no-install-recommends binutils-gold; 	fi; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 05:17:16 GMT
ENV GOTOOLCHAIN=local
# Sat, 19 Dec 2026 05:17:16 GMT
ENV GOPATH=/go
# Sat, 19 Dec 2026 05:17:16 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 05:17:16 GMT
COPY /target/ / # buildkit
# Sat, 19 Dec 2026 05:17:19 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Sat, 19 Dec 2026 05:17:19 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:9eeb2fc611872e0b9548f57d45db97ff33c103cc7aa489d2a5e9ff497a7a23c0`  
		Last Modified: Sat, 19 Dec 2026 01:16:25 GMT  
		Size: 49.9 MB (49868065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6e2c2db761300f1c55dbcdd255d7f1b0675889d3a1f694f96b55ebe85d5c1278`  
		Last Modified: Sat, 19 Dec 2026 02:45:12 GMT  
		Size: 25.0 MB (25008775 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:117cf2d9ddf0a3cf80855f0558d404992ce8466b932f30687c6f1c3c7bb36bad`  
		Last Modified: Sat, 19 Dec 2026 03:36:33 GMT  
		Size: 67.8 MB (67847012 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:779c1f01d6481dc314abfdbfe1819af84a542498dd3611938cee843161c5975b`  
		Last Modified: Sat, 19 Dec 2026 05:17:47 GMT  
		Size: 98.8 MB (98756495 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:23afecfa939275c24c6c0978c088515e7e38c82e1f8a4367b41866de4eeab84b`  
		Last Modified: Mon, 14 Dec 2026 21:44:36 GMT  
		Size: 104.9 MB (104882195 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:95fc5b449ff1561c2a42c5fd2f8fb66a33e91beb6405019857c7983a6b78b57f`  
		Last Modified: Sat, 19 Dec 2026 05:17:44 GMT  
		Size: 127.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-20261212-trixie` - unknown; unknown

```console
$ docker pull golang@sha256:0aff97bdb10850bb3a3dc16506a2ea92d692ee3dd087098444df5f2bc684ff01
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.1 MB (11070610 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:19e8dad942617d0a49811e77b9351d2235ae53e27f23a0595814da44b9eff344`

```dockerfile
```

-	Layers:
	-	`sha256:18158e7012bdfde8e0853dda548a751e93021a183f6ccacaabfa54089a5521d7`  
		Last Modified: Sat, 19 Dec 2026 05:17:45 GMT  
		Size: 11.0 MB (11041777 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d1bf04fac2078fa91d4a09b33c78f8da7ba9ee3e75433cb4010be4c6837458a8`  
		Last Modified: Sat, 19 Dec 2026 05:17:44 GMT  
		Size: 28.8 KB (28833 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-20261212-trixie` - linux; 386

```console
$ docker pull golang@sha256:68d2f89c1b75d3aa85501bf956a0c069a9f517bcdd5d6a6ba105ce0740e0ee6f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **357.4 MB (357433802 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e0bb6a188c925cb45819d9748228b14435fb043535cfa09dcc52f6dba007b21e`
-	Default Command: `["bash"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:43:21 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 03:22:45 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 05:12:51 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		g++ 		gcc 		libc6-dev 		make 		pkgconf 	; 	dpkgArch="$(dpkg --print-architecture)"; 	if [ "$dpkgArch" = 'arm64' ]; then 		apt-get install -y --no-install-recommends binutils-gold; 	fi; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 05:14:14 GMT
ENV GOTOOLCHAIN=local
# Sat, 19 Dec 2026 05:14:14 GMT
ENV GOPATH=/go
# Sat, 19 Dec 2026 05:14:14 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 05:14:14 GMT
COPY /target/ / # buildkit
# Sat, 19 Dec 2026 05:14:17 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Sat, 19 Dec 2026 05:14:17 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:b5d6bc4dd9660d84d41aa36abe69b542ce5a395d0186425129a5b428b0c744f1`  
		Last Modified: Sat, 19 Dec 2026 01:16:38 GMT  
		Size: 51.0 MB (51021430 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a743b25af33496813a552dc2c34c837d4c92aded9dcc24a18385679b81e44e64`  
		Last Modified: Sat, 19 Dec 2026 02:43:30 GMT  
		Size: 26.8 MB (26780356 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e6c0c7051ca28364f96e3f7ed12bb5bf6f42ff985fecfc07d8c082d304c3b2e1`  
		Last Modified: Sat, 19 Dec 2026 03:23:06 GMT  
		Size: 70.1 MB (70100534 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ac5895f3107c0ece8194b627460ff6a5d9e02128cef55974325707e6387aa5e0`  
		Last Modified: Sat, 19 Dec 2026 05:14:45 GMT  
		Size: 101.1 MB (101051472 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bb81fc3810fc67f05a8e2408a8472016e281d8c5d13f75cbd4bc6a98798e609c`  
		Last Modified: Mon, 14 Dec 2026 21:39:16 GMT  
		Size: 108.5 MB (108479853 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d7417ca3a546976ba2b8d7ceacf0f09793abf520e31b38852c12aa0449c8b67e`  
		Last Modified: Sat, 19 Dec 2026 05:14:43 GMT  
		Size: 125.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-20261212-trixie` - unknown; unknown

```console
$ docker pull golang@sha256:fbd01da1de32c369a4e09fadbce41bc0bb1620d35a27aa580cdb9bdd943a75dc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.9 MB (10917628 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b41c4b01097167ea20f6e711f7e3315312dfa7ac847dcc7853d6b8ba7e1718f3`

```dockerfile
```

-	Layers:
	-	`sha256:df944502ae47afb86f4ea3dd95d668a78a7fde465442046f0e25822851401b6b`  
		Last Modified: Sat, 19 Dec 2026 05:14:43 GMT  
		Size: 10.9 MB (10888993 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b3c6fbf88865c9e55623f2033226d31ad626663ad0fd3f6c263d624293b258ac`  
		Last Modified: Sat, 19 Dec 2026 05:14:43 GMT  
		Size: 28.6 KB (28635 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-20261212-trixie` - linux; ppc64le

```console
$ docker pull golang@sha256:b582de60c4a2bf296312efc0363ee502b4167881388c6633edada7a02398e206
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **361.0 MB (360968261 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cc2fd75585aa9149668764afa4d2273e66f04254c6ee6e6b35717e8b1f6d2967`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 06:52:44 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Tue, 24 Nov 2026 14:04:57 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Mon, 14 Dec 2026 21:50:00 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		g++ 		gcc 		libc6-dev 		make 		pkgconf 	; 	dpkgArch="$(dpkg --print-architecture)"; 	if [ "$dpkgArch" = 'arm64' ]; then 		apt-get install -y --no-install-recommends binutils-gold; 	fi; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 14 Dec 2026 21:52:03 GMT
ENV GOTOOLCHAIN=local
# Mon, 14 Dec 2026 21:52:03 GMT
ENV GOPATH=/go
# Mon, 14 Dec 2026 21:52:03 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 14 Dec 2026 21:52:03 GMT
COPY /target/ / # buildkit
# Mon, 14 Dec 2026 21:52:09 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Mon, 14 Dec 2026 21:52:10 GMT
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
	-	`sha256:323110355849aac8c3d0eb48f45ae5aa5fb17e66fed7a68bbf83e3b51b556b97`  
		Last Modified: Mon, 14 Dec 2026 21:53:07 GMT  
		Size: 100.7 MB (100680618 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f06d968b1a2c8554dceb0ac8f1d333057d1f6eda8a156d5ed95a4083cc3cea77`  
		Last Modified: Mon, 14 Dec 2026 21:53:08 GMT  
		Size: 106.9 MB (106927624 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dcadb9fd71b14f7f6ee4132819fac2ca1ac1726d6ee468d598eb37c6ef038a14`  
		Last Modified: Mon, 14 Dec 2026 21:53:03 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-20261212-trixie` - unknown; unknown

```console
$ docker pull golang@sha256:914e04b007321a13e5d4b21261ca9134dccc5deff481957ef5bd28df1fb68de8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.8 MB (10811738 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ab00548bbb9c21eea95d33d42290092996ef7aaed13b74007b79f1094ef68a4e`

```dockerfile
```

-	Layers:
	-	`sha256:72ba129d09a5d50a46fe951ee7e425c461d9db134c6c22a008f405303e0251ad`  
		Last Modified: Mon, 14 Dec 2026 21:53:03 GMT  
		Size: 10.8 MB (10783002 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:901bf60f48a696dfa173dc57eec007fc56965d0a5610799fce09b09a4d93fa01`  
		Last Modified: Mon, 14 Dec 2026 21:53:03 GMT  
		Size: 28.7 KB (28736 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-20261212-trixie` - linux; riscv64

```console
$ docker pull golang@sha256:205fb829096381c7688a21cafcdfb7cb308ae32d86207e7c402f1e1ca0d7545d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **384.1 MB (384127429 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:14b0f38df3792b59a8223bee738eb06915c9cb6ef9ecc010504de319e91c9343`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'trixie' '@1795392000'
# Fri, 27 Nov 2026 01:31:07 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Sun, 29 Nov 2026 14:05:22 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Fri, 11 Dec 2026 07:14:49 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		g++ 		gcc 		libc6-dev 		make 		pkgconf 	; 	dpkgArch="$(dpkg --print-architecture)"; 	if [ "$dpkgArch" = 'arm64' ]; then 		apt-get install -y --no-install-recommends binutils-gold; 	fi; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 15 Dec 2026 05:29:48 GMT
ENV GOTOOLCHAIN=local
# Tue, 15 Dec 2026 05:29:48 GMT
ENV GOPATH=/go
# Tue, 15 Dec 2026 05:29:48 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 15 Dec 2026 05:29:48 GMT
COPY /target/ / # buildkit
# Tue, 15 Dec 2026 05:30:08 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Tue, 15 Dec 2026 05:30:08 GMT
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
	-	`sha256:8e6dd2c1a81e0b108dde9c0db4b406f8a95bf42917e4874c978bbe58087ece9d`  
		Last Modified: Fri, 11 Dec 2026 07:23:38 GMT  
		Size: 137.6 MB (137602002 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5d3d2b245949c3e8481a00ae7b8ab6134798c8b086ff0dc41cd5661b75da5026`  
		Last Modified: Tue, 15 Dec 2026 05:37:28 GMT  
		Size: 106.9 MB (106937458 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ae394a35f7d82bc8d50480cf265b83285edd07fab8b8004192511d8ba09d088e`  
		Last Modified: Tue, 15 Dec 2026 05:37:10 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-20261212-trixie` - unknown; unknown

```console
$ docker pull golang@sha256:f6347d7b9b6549f964806333134629a3ace78099fffd0ddd209c2ab3256da328
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.9 MB (10885567 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5b99c2750bbb5b6807e4040b4a08432685d2c8cf26bd2d134e5f0dd7c67f3b0b`

```dockerfile
```

-	Layers:
	-	`sha256:92008b91967d73c38717c9c55f37103b7804c6017ab97a9fdf2b230fc29d9cd0`  
		Last Modified: Tue, 15 Dec 2026 05:37:13 GMT  
		Size: 10.9 MB (10856831 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:07fb2266856070334d038813b6bbd80fa5fe98e2cb3f644d4421602a200dbfa7`  
		Last Modified: Tue, 15 Dec 2026 05:37:10 GMT  
		Size: 28.7 KB (28736 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-20261212-trixie` - linux; s390x

```console
$ docker pull golang@sha256:a46e16ae53e46eba2fae3f35d2c0090ac335c7650c1bb0d6babf44cffbcce9d7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **336.7 MB (336665563 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8f810d25a3bce03f5b8af8b427fcf0ddfb2c55ec44847e7b9a375db51ac3d8bd`
-	Default Command: `["bash"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 04:53:24 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Tue, 24 Nov 2026 05:41:58 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Mon, 14 Dec 2026 21:42:31 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		g++ 		gcc 		libc6-dev 		make 		pkgconf 	; 	dpkgArch="$(dpkg --print-architecture)"; 	if [ "$dpkgArch" = 'arm64' ]; then 		apt-get install -y --no-install-recommends binutils-gold; 	fi; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 14 Dec 2026 21:42:21 GMT
ENV GOTOOLCHAIN=local
# Mon, 14 Dec 2026 21:42:21 GMT
ENV GOPATH=/go
# Mon, 14 Dec 2026 21:42:21 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 14 Dec 2026 21:42:21 GMT
COPY /target/ / # buildkit
# Mon, 14 Dec 2026 21:42:33 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Mon, 14 Dec 2026 21:42:33 GMT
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
	-	`sha256:e117e9b83a6243632199b4cf7d55adc18087a4bf23092bc64f8706e92eef7c31`  
		Last Modified: Mon, 14 Dec 2026 21:43:10 GMT  
		Size: 82.3 MB (82283389 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0f4ed11b5e43a32ea35f8cdb7bdb6c9958f33e23d073a314edf86ebeccd6d285`  
		Last Modified: Mon, 14 Dec 2026 21:43:10 GMT  
		Size: 109.4 MB (109406547 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:355ac9e3ebac168373852e3556440e41b37aa0aba82be06f38d49d0b75e28ce7`  
		Last Modified: Mon, 14 Dec 2026 21:43:07 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-20261212-trixie` - unknown; unknown

```console
$ docker pull golang@sha256:0796b62304f297a0b330ea6cb683150619931f2e27d028a927e444ae1042fcd1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **10.6 MB (10626291 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5de32ea6e8875bc403446dc1ab0cc6cd1ef9a3f8e6fd6da501f7ae852136db6d`

```dockerfile
```

-	Layers:
	-	`sha256:a85d47e42b6bbaa315fc9870b95d577d0bd548dbc14d0cab43f466adb47039cc`  
		Last Modified: Mon, 14 Dec 2026 21:43:08 GMT  
		Size: 10.6 MB (10597618 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c800f60604aee2141cbe845058cf7a36718cf6af18a6b5f0cd6a8490929a2f37`  
		Last Modified: Mon, 14 Dec 2026 21:43:07 GMT  
		Size: 28.7 KB (28673 bytes)  
		MIME: application/vnd.in-toto+json
