## `golang:1-alpine3.25`

```console
$ docker pull golang@sha256:116c17d8c68fa18fe4d06e6701246279c4640780f2b45d91282fa33b3bc8e3b1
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

### `golang:1-alpine3.25` - linux; amd64

```console
$ docker pull golang@sha256:8880bf9b77fb0f31eaf36b526f5a11eeaa808318e3d54468af6ec8771f2229fb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **75.4 MB (75422408 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6285793fca595f10821ba3ecc057f1dd3c15f9cd1fc57e751018fa18c11a86df`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Fri, 04 Dec 2026 01:25:37 GMT
ADD alpine-minirootfs-3.25.0-x86_64.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:25:37 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 18:11:26 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Tue, 08 Dec 2026 18:11:34 GMT
ENV GOLANG_VERSION=1.27.5
# Tue, 08 Dec 2026 18:11:34 GMT
ENV GOTOOLCHAIN=local
# Tue, 08 Dec 2026 18:11:34 GMT
ENV GOPATH=/go
# Tue, 08 Dec 2026 18:11:34 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 18:11:34 GMT
COPY /target/ / # buildkit
# Tue, 08 Dec 2026 18:11:37 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Tue, 08 Dec 2026 18:11:37 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:916b0eb93fdee80c2fba4dbe91e5d1bec47c7d8424a3a15ad7f7526b3032a30b`  
		Last Modified: Fri, 04 Dec 2026 01:25:41 GMT  
		Size: 3.9 MB (3870084 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a1743733fc93823aed3f6bf5efa997d9e90724e4e1fb6d246de4e12bc9a1d610`  
		Last Modified: Tue, 08 Dec 2026 18:11:51 GMT  
		Size: 244.5 KB (244453 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:690722e8f1df5048295007d73ea58a54f9aa14d3b57620d0c399b4aea0e5ad19`  
		Last Modified: Tue, 08 Dec 2026 18:11:54 GMT  
		Size: 71.3 MB (71307713 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9f10564d7b5af813e35c4b7ea12180480621460979b20509dc23b01736155338`  
		Last Modified: Tue, 08 Dec 2026 18:11:51 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:1-alpine3.25` - unknown; unknown

```console
$ docker pull golang@sha256:99d1e14fded7e1ab0181c6c4bc73ee630a094d0035d602e9c8e3becada9b834b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **203.6 KB (203557 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c1e52af6fa844664c6b86d5386eb47a1d0f69928ccc1c2d746ec404a31a215ee`

```dockerfile
```

-	Layers:
	-	`sha256:957607712b3eed825a5380c9eedfb92159e5e76a165d3e315e57aff38af84108`  
		Last Modified: Tue, 08 Dec 2026 18:11:52 GMT  
		Size: 177.5 KB (177530 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:897d6aa51f90877244150dd87578f00863479b0037ccb25a48d4f3b5d68aa77d`  
		Last Modified: Tue, 08 Dec 2026 18:11:52 GMT  
		Size: 26.0 KB (26027 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:1-alpine3.25` - linux; arm variant v6

```console
$ docker pull golang@sha256:b25d09c90442daeacb4925e39e6ce6e98bafcd5fe0b11b48e3ff500f7473eb36
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **73.6 MB (73643505 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5257c3a72da55fea251699245a84aa19696522bc01237bc3aaadc85503be024a`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Fri, 04 Dec 2026 01:22:38 GMT
ADD alpine-minirootfs-3.25.0-armhf.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:22:38 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 18:08:50 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Tue, 08 Dec 2026 18:09:02 GMT
ENV GOLANG_VERSION=1.27.5
# Tue, 08 Dec 2026 18:09:02 GMT
ENV GOTOOLCHAIN=local
# Tue, 08 Dec 2026 18:09:02 GMT
ENV GOPATH=/go
# Tue, 08 Dec 2026 18:09:02 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 18:09:02 GMT
COPY /target/ / # buildkit
# Tue, 08 Dec 2026 18:09:04 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Tue, 08 Dec 2026 18:09:04 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:7826fd8f57d624bd9b2c5e0fc03978dd2a7b652f7faa676b6e31f9c9e5e50bc8`  
		Last Modified: Fri, 04 Dec 2026 01:22:42 GMT  
		Size: 3.6 MB (3578204 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:577d9e8b745bfe279e67c4892a25042608856a243d89f63397bbd2955646540e`  
		Last Modified: Tue, 08 Dec 2026 18:09:16 GMT  
		Size: 245.6 KB (245584 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3f591f9ba1302048188100bde27377ace8d245edfc2c95054dddba325b85a8c9`  
		Last Modified: Tue, 08 Dec 2026 18:09:18 GMT  
		Size: 69.8 MB (69819560 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ada7a6631888356b207e224af716cb0bbe79f0144dc9d2b27df7c3303ab0525c`  
		Last Modified: Tue, 08 Dec 2026 18:09:16 GMT  
		Size: 125.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:1-alpine3.25` - unknown; unknown

```console
$ docker pull golang@sha256:9fe6fe0f8d927b23c77b835f51bb663b74ff3ac6f3d85de23282440fdc06a497
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **25.9 KB (25949 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c8ac0d0d1a57550d21e345b66a2c1f5e444d167b3e4df0b72a9a7a42035567cf`

```dockerfile
```

-	Layers:
	-	`sha256:3ece4a18086f28d68f53bda6afed565af9970fed4e6ab9a9caa91ff86fa006df`  
		Last Modified: Tue, 08 Dec 2026 18:09:16 GMT  
		Size: 25.9 KB (25949 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:1-alpine3.25` - linux; arm variant v7

```console
$ docker pull golang@sha256:22aace955c0d96639996cc9238f15236928c2b8cea4c9648f1d99b07f07129f2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **73.3 MB (73349831 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9af53a7b473797790a39593348801476e97ceebc31fc8d5e72b5f9dd5ce5288d`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Fri, 04 Dec 2026 01:22:24 GMT
ADD alpine-minirootfs-3.25.0-armv7.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:22:24 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 18:09:19 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Tue, 08 Dec 2026 18:09:28 GMT
ENV GOLANG_VERSION=1.27.5
# Tue, 08 Dec 2026 18:09:28 GMT
ENV GOTOOLCHAIN=local
# Tue, 08 Dec 2026 18:09:28 GMT
ENV GOPATH=/go
# Tue, 08 Dec 2026 18:09:28 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 18:09:28 GMT
COPY /target/ / # buildkit
# Tue, 08 Dec 2026 18:09:31 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Tue, 08 Dec 2026 18:09:31 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:b03a6a637b37a567a0d97c6b3fed751c70b3c6dc182c96db1d99698bafa93463`  
		Last Modified: Fri, 04 Dec 2026 01:22:30 GMT  
		Size: 3.3 MB (3285517 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3f50c99a5478adb079867385ba6bd4589bf5922c9b396a11b1e0effc6174e9ac`  
		Last Modified: Tue, 08 Dec 2026 18:09:45 GMT  
		Size: 244.5 KB (244516 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9ab1b16b7ce700d88e00cf2de6e1615fb85096a45e14844432f05fdb0d32a09a`  
		Last Modified: Tue, 08 Dec 2026 18:09:36 GMT  
		Size: 69.8 MB (69819640 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1d046459dfa17af053ce93dda4cbee10299f9b492ff98b61e4f42f91510a1bcd`  
		Last Modified: Tue, 08 Dec 2026 18:09:45 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:1-alpine3.25` - unknown; unknown

```console
$ docker pull golang@sha256:0ecf01bf8a1bd2f7122fc7e0b5ddcc2ffb3c4e4a735d2615f6d8b0e45140b04b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **203.1 KB (203097 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5a411678630597751ac54cea2ab0cce8a119a2a6fea9036418d634646150cc20`

```dockerfile
```

-	Layers:
	-	`sha256:d57f7c17a2983e946f2ff37b941eb7496c7ed965e68a3d03e0fee00cc733efd6`  
		Last Modified: Tue, 08 Dec 2026 18:09:45 GMT  
		Size: 176.9 KB (176932 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:37c3596265899f40e775f8977fb69e4906ec7d79c69b2c8400bfa0cc57236602`  
		Last Modified: Tue, 08 Dec 2026 18:09:45 GMT  
		Size: 26.2 KB (26165 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:1-alpine3.25` - linux; arm64 variant v8

```console
$ docker pull golang@sha256:65d3a95d796975da5652187b1a07f045db323be4f36a9549d40b7a6ae36f51dc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **72.3 MB (72321889 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:29f1122c215752de5cdff0367b9e1b83724454b101c7fd0b8fbbe92f25bf6828`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Fri, 04 Dec 2026 01:26:11 GMT
ADD alpine-minirootfs-3.25.0-aarch64.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:26:11 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 18:12:06 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Tue, 08 Dec 2026 18:12:15 GMT
ENV GOLANG_VERSION=1.27.5
# Tue, 08 Dec 2026 18:12:15 GMT
ENV GOTOOLCHAIN=local
# Tue, 08 Dec 2026 18:12:15 GMT
ENV GOPATH=/go
# Tue, 08 Dec 2026 18:12:15 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 18:12:15 GMT
COPY /target/ / # buildkit
# Tue, 08 Dec 2026 18:12:17 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Tue, 08 Dec 2026 18:12:17 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:9da433b04da59ef99c04cb4adb18de4b272fa6f5116efa4eb779876d95e50f39`  
		Last Modified: Fri, 04 Dec 2026 01:26:16 GMT  
		Size: 4.2 MB (4205320 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e9eadba29be706d9f6908ebd42e7e2a108caefbcd1595ab0b48d68cf88e0ab66`  
		Last Modified: Tue, 08 Dec 2026 18:12:32 GMT  
		Size: 247.0 KB (246962 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aaea1a0a974c5e19d53ec377804f10ddc918cd382c52d925b3e8da583dacfdb7`  
		Last Modified: Tue, 08 Dec 2026 18:12:32 GMT  
		Size: 67.9 MB (67869450 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1f4f493ce3502810d6b40dd9273e2ebc50f070629846da01999bd29664486788`  
		Last Modified: Tue, 08 Dec 2026 18:12:32 GMT  
		Size: 125.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:1-alpine3.25` - unknown; unknown

```console
$ docker pull golang@sha256:dca2418653ef1783a2bf411d56e19f1532ba3dc7f3bf4c5d7e2dec07cc2cc9d2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **203.2 KB (203193 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9a936e1851327a2304e6471e287e18f78d3bfd62f9d26d5f144d3b9cd37d50a1`

```dockerfile
```

-	Layers:
	-	`sha256:1f10b0cea9bbf1364f5a7af59bf39d2a1cf05158caca3591b95b80d03cee6f83`  
		Last Modified: Tue, 08 Dec 2026 18:12:32 GMT  
		Size: 177.0 KB (176984 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c1e8954d50c9d914651fd1b325f5477bf0b301e10c24e9dc4b784cbbe5d697fa`  
		Last Modified: Tue, 08 Dec 2026 18:12:32 GMT  
		Size: 26.2 KB (26209 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:1-alpine3.25` - linux; 386

```console
$ docker pull golang@sha256:7ea7679b4fe27751d20d06c484c6f5a423f2043f7249a394f977b252f2ae94fd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **73.4 MB (73435810 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d42140e2215ebde8eaf88e4018ea68d299c6aa257750ef39c119b86bb890183d`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Fri, 04 Dec 2026 01:22:23 GMT
ADD alpine-minirootfs-3.25.0-x86.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:22:23 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 18:08:49 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Tue, 08 Dec 2026 18:08:59 GMT
ENV GOLANG_VERSION=1.27.5
# Tue, 08 Dec 2026 18:08:59 GMT
ENV GOTOOLCHAIN=local
# Tue, 08 Dec 2026 18:08:59 GMT
ENV GOPATH=/go
# Tue, 08 Dec 2026 18:08:59 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 18:08:59 GMT
COPY /target/ / # buildkit
# Tue, 08 Dec 2026 18:09:01 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Tue, 08 Dec 2026 18:09:01 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:087fcfd3da7821e5b3b14d6b59db37bd9ab9b54f578dedce1b58bdcd98c5b158`  
		Last Modified: Fri, 04 Dec 2026 01:22:28 GMT  
		Size: 3.7 MB (3693956 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:30a0db4172f3481f0b1624d76415ebc8eae97a56a065495d0a21e8a1f1fe7468`  
		Last Modified: Tue, 08 Dec 2026 18:09:15 GMT  
		Size: 245.0 KB (245012 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:06608488adf0d2ad22b17ec59193ec09c2f72243b85395b530164b75dfd050a8`  
		Last Modified: Tue, 08 Dec 2026 18:09:17 GMT  
		Size: 69.5 MB (69496684 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6ed9d39f8074a365ad66a0ce78cfdfd1df6ff6a99db6843179fff7f9b9dc228d`  
		Last Modified: Tue, 08 Dec 2026 18:09:15 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:1-alpine3.25` - unknown; unknown

```console
$ docker pull golang@sha256:5718e9ad612f86d4c15ed75751263b7ca7cf1c90cab12ac7ecc481dcc559dc76
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **203.4 KB (203439 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cad8104e64fcf294f349aafa219a956288155f85fbfc87c1f8c3947ccf5b070a`

```dockerfile
```

-	Layers:
	-	`sha256:30bd961e1796908205e1044ac85cfd2b21b368d867e428a0688fac380150ec0b`  
		Last Modified: Tue, 08 Dec 2026 18:09:15 GMT  
		Size: 177.5 KB (177469 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2e7a718c192c81ccd33929e80b97657398376cac322b2284b63c2c3942a21a93`  
		Last Modified: Tue, 08 Dec 2026 18:09:15 GMT  
		Size: 26.0 KB (25970 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:1-alpine3.25` - linux; ppc64le

```console
$ docker pull golang@sha256:94070b43065205228d8ea27dd1e9c218f1f0057a39013b6867fb0a96b39695ec
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **72.7 MB (72729779 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ac04eff0631140217efa755a5c281149df9600bc5334bc633533c964f30d864f`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Fri, 04 Dec 2026 01:46:28 GMT
ADD alpine-minirootfs-3.25.0-ppc64le.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:46:28 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 18:30:42 GMT
RUN apk add --no-cache ca-certificates # buildkit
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
# Tue, 08 Dec 2026 18:30:59 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Tue, 08 Dec 2026 18:31:00 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:27566861a3922d00c54c643ab0ecde690b5e51cfc5481300eed1d56fdbc4a6d9`  
		Last Modified: Fri, 04 Dec 2026 01:46:40 GMT  
		Size: 3.8 MB (3837217 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5674abfe7def01239d68359c6b03e14f84502290df85b8257cd788d05b9ace2f`  
		Last Modified: Tue, 08 Dec 2026 18:31:15 GMT  
		Size: 247.4 KB (247367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:79bba621edd335231d242a0d9bdc31183d4b2161e7825c9f050dabff40abc23f`  
		Last Modified: Tue, 08 Dec 2026 18:30:12 GMT  
		Size: 68.6 MB (68645037 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bccf89761f323adb129100c95c7771b6211ec355ee115bc02424e8e97286d5ed`  
		Last Modified: Tue, 08 Dec 2026 18:31:15 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:1-alpine3.25` - unknown; unknown

```console
$ docker pull golang@sha256:da1bda5b57ccc472ba562e7e2ef368d2d56f0a0aaaf68689b334dca2a7ecad29
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **203.1 KB (203052 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:218cc4d1b296680aecb275c09b39164bd9dbb9e093607e07a2633349e236fca0`

```dockerfile
```

-	Layers:
	-	`sha256:94b7395be2297ff35d0d2c85b249cf1711eb539acfee8541f7a6a4f917891745`  
		Last Modified: Tue, 08 Dec 2026 18:31:15 GMT  
		Size: 177.0 KB (176953 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7f47e9cf8e0525ebd589e65f39a4f1bbdf57780bf24f82c8533d9b2f4125667e`  
		Last Modified: Tue, 08 Dec 2026 18:31:15 GMT  
		Size: 26.1 KB (26099 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:1-alpine3.25` - linux; riscv64

```console
$ docker pull golang@sha256:94e123d5fbbaecec555bdd8b3cd1ba74e01fdbfff68e7cdbe6fc3dfc416a4345
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **73.2 MB (73173307 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ae4b5603d0bc333b8e6ac726d6d675cbc16e977efc3e5d1be6c7957306b40698`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Fri, 04 Dec 2026 03:17:46 GMT
ADD alpine-minirootfs-3.25.0-riscv64.tar.gz / # buildkit
# Fri, 04 Dec 2026 03:17:46 GMT
CMD ["/bin/sh"]
# Fri, 11 Dec 2026 07:24:11 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Fri, 11 Dec 2026 07:14:27 GMT
ENV GOLANG_VERSION=1.27.5
# Fri, 11 Dec 2026 07:14:27 GMT
ENV GOTOOLCHAIN=local
# Fri, 11 Dec 2026 07:14:27 GMT
ENV GOPATH=/go
# Fri, 11 Dec 2026 07:14:27 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 11 Dec 2026 07:14:27 GMT
COPY /target/ / # buildkit
# Fri, 11 Dec 2026 07:25:30 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Fri, 11 Dec 2026 07:25:30 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:0d1701ffbb80f163afe2631dd823ed5785e7db0144464aaf85b3838326ae8d5b`  
		Last Modified: Fri, 04 Dec 2026 03:18:21 GMT  
		Size: 3.6 MB (3595988 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8cf3b60b82fc07f5f3182d3eb498b6ebf54ecd93db01bff1fd257d805f216e21`  
		Last Modified: Fri, 11 Dec 2026 07:26:41 GMT  
		Size: 244.9 KB (244893 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:17d21ab89b72fa31374e50d4101138108c3c772f7a630663d0cd8f49615d135e`  
		Last Modified: Fri, 11 Dec 2026 07:23:28 GMT  
		Size: 69.3 MB (69332267 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ef03ca096bfa2f991bc66a2d303125de84771f8ce8bf53c96ef569824b6e9ec7`  
		Last Modified: Fri, 11 Dec 2026 07:26:40 GMT  
		Size: 127.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:1-alpine3.25` - unknown; unknown

```console
$ docker pull golang@sha256:180378ed8667d9d2b4881dddf3ee1621d3f3f044ad79ed4138925381535699aa
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **203.0 KB (203048 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5a816993c1a42aaa0240ef47afe32ac7dfcf34730dacb50d8c711a6336c0c483`

```dockerfile
```

-	Layers:
	-	`sha256:7aa5ad207e0bba4a900bb9ba7ee9c4f0055308144c33c653164d4fd28cd6da06`  
		Last Modified: Fri, 11 Dec 2026 07:26:41 GMT  
		Size: 176.9 KB (176949 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a4b7fc2434d542e428af7856d4b5476cfd0a96cf9efc8f6b45b8f2ded8f514d9`  
		Last Modified: Fri, 11 Dec 2026 07:26:40 GMT  
		Size: 26.1 KB (26099 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:1-alpine3.25` - linux; s390x

```console
$ docker pull golang@sha256:455663100697afa3314b2906cb323379cb7334245c0c707d51b7a2d682962e41
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **74.4 MB (74425007 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f8ccad050637500ebcf26aab1ee955bd80a8fdd5fa6953a4f2bf5aea486a632a`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Fri, 04 Dec 2026 02:02:01 GMT
ADD alpine-minirootfs-3.25.0-s390x.tar.gz / # buildkit
# Fri, 04 Dec 2026 02:02:01 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 18:16:49 GMT
RUN apk add --no-cache ca-certificates # buildkit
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
# Tue, 08 Dec 2026 18:17:00 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Tue, 08 Dec 2026 18:17:00 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:678dd8ae712dc370f8fc08deb563042dd55cacf36703086c9c76cd928e23b4f2`  
		Last Modified: Fri, 04 Dec 2026 02:02:55 GMT  
		Size: 3.7 MB (3729409 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1d52c56ba6e3648194c95beb736ba36a8cf11c92e1923b5ae2d6a030a9a8d5a6`  
		Last Modified: Tue, 08 Dec 2026 18:17:11 GMT  
		Size: 245.6 KB (245580 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4cc8796fdfe09b0348c732265bac72778fbf489510d814857d173d8ddc025de3`  
		Last Modified: Tue, 08 Dec 2026 18:16:44 GMT  
		Size: 70.4 MB (70449860 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:65eb1d8fe30a48799f92f8a1d2c0d9850a11ba8b654dd87d5a01af75f33e57e9`  
		Last Modified: Tue, 08 Dec 2026 18:17:11 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:1-alpine3.25` - unknown; unknown

```console
$ docker pull golang@sha256:7bfa74a288361458271cb100a86c5e7691a458bdbdfe4fe0ec5486ae2405ffb6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **203.4 KB (203400 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:232a3f9b46af99122f3a8ef237f02a65b5334ba3d6103e91798dea708a80cf91`

```dockerfile
```

-	Layers:
	-	`sha256:eed13287f5d5694b4b47eb5ee928f4c877f64a779e25fc66bc3b0aef547647d6`  
		Last Modified: Tue, 08 Dec 2026 18:17:11 GMT  
		Size: 177.4 KB (177375 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:acdeb143cb989bdcd216b5daf80f43c83f4acc4f7b8c5494d4294631579ba494`  
		Last Modified: Tue, 08 Dec 2026 18:17:11 GMT  
		Size: 26.0 KB (26025 bytes)  
		MIME: application/vnd.in-toto+json
