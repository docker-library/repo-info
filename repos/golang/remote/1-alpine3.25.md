## `golang:1-alpine3.25`

```console
$ docker pull golang@sha256:5f45016684b61f62471a0fb44e9f5db16a4583df2cd2897c8e601123415c124d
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
$ docker pull golang@sha256:bb0124fdd77229d64a02467c0767f5b4f5909e3a16698c50044e5c9c972eddc5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **75.4 MB (75426161 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4446251c4078a7f4e9fe39d49e3c09057adb6b72288dcf640103d85ec8f2d3d8`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:48 GMT
ADD alpine-minirootfs-3.25.1-x86_64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:48 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:34:44 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Wed, 16 Dec 2026 02:34:51 GMT
ENV GOLANG_VERSION=1.27.5
# Wed, 16 Dec 2026 02:34:51 GMT
ENV GOTOOLCHAIN=local
# Wed, 16 Dec 2026 02:34:51 GMT
ENV GOPATH=/go
# Wed, 16 Dec 2026 02:34:51 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 02:34:51 GMT
COPY /target/ / # buildkit
# Wed, 16 Dec 2026 02:34:54 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Wed, 16 Dec 2026 02:34:54 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:da0a1c98e295b19bf90c5840431e659b00b7b814a34fb0f154b38040131cf2a1`  
		Last Modified: Wed, 16 Dec 2026 01:13:55 GMT  
		Size: 3.9 MB (3873817 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:529755a50dabfd72137e4ded7c6cd0cb7e973a80653d457c7b95d19883c2e659`  
		Last Modified: Wed, 16 Dec 2026 02:35:07 GMT  
		Size: 244.5 KB (244473 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:690722e8f1df5048295007d73ea58a54f9aa14d3b57620d0c399b4aea0e5ad19`  
		Last Modified: Tue, 08 Dec 2026 18:11:54 GMT  
		Size: 71.3 MB (71307713 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:852e6a3346083c22030da3d28792cb920a32718361f00f7a5a353c1012462881`  
		Last Modified: Wed, 16 Dec 2026 02:35:07 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:1-alpine3.25` - unknown; unknown

```console
$ docker pull golang@sha256:43aaca290313ebd8eaef675f4521b2df7abe28d6db5dd3f8769075b10a1cfce0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **225.6 KB (225587 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7d5bed1c8d94fa1498d89cb43e178ccbf94791a0739bf2ea76af1437b05c11f0`

```dockerfile
```

-	Layers:
	-	`sha256:9ecf1ab4c6a059855a4736ee5bbc57868a1fcaa41ee8ab6c67f5bf3adc2e35ff`  
		Last Modified: Wed, 16 Dec 2026 02:35:07 GMT  
		Size: 199.6 KB (199560 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5fc1ca5de1134db98f915626bd7c757e5053798cf53740a4820735d9fcfe6f25`  
		Last Modified: Wed, 16 Dec 2026 02:35:07 GMT  
		Size: 26.0 KB (26027 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:1-alpine3.25` - linux; arm variant v6

```console
$ docker pull golang@sha256:fadd10a1b1f7b33382c2520d9b85d8eaf0fabf95fb8c52a964762976ddd51ac6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **73.6 MB (73644731 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d355d5548b996387f27fb6ce16a696261dce2c775f2111b45c094a794b2141f2`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Wed, 16 Dec 2026 01:15:08 GMT
ADD alpine-minirootfs-3.25.1-armhf.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:15:08 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:37:40 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Wed, 16 Dec 2026 02:37:51 GMT
ENV GOLANG_VERSION=1.27.5
# Wed, 16 Dec 2026 02:37:51 GMT
ENV GOTOOLCHAIN=local
# Wed, 16 Dec 2026 02:37:51 GMT
ENV GOPATH=/go
# Wed, 16 Dec 2026 02:37:51 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 02:37:51 GMT
COPY /target/ / # buildkit
# Wed, 16 Dec 2026 02:37:54 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Wed, 16 Dec 2026 02:37:54 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:c01322409eab2e036e8646c236c2b9a2f9ab5dd6882d3c5a42b5ba01899ce7f0`  
		Last Modified: Wed, 16 Dec 2026 01:15:12 GMT  
		Size: 3.6 MB (3579435 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9b33186bff0975608c2a2b4854efc703fec5ec3638b658b5a85407d7937f1345`  
		Last Modified: Wed, 16 Dec 2026 02:38:06 GMT  
		Size: 245.6 KB (245578 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3f591f9ba1302048188100bde27377ace8d245edfc2c95054dddba325b85a8c9`  
		Last Modified: Tue, 08 Dec 2026 18:09:18 GMT  
		Size: 69.8 MB (69819560 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1ab1fc60d0260399eee13e33bce7962666d4c5d3385db561c70ed393726f3a5a`  
		Last Modified: Wed, 16 Dec 2026 02:38:06 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:1-alpine3.25` - unknown; unknown

```console
$ docker pull golang@sha256:e3863e78cbe7955f236502629e84f7edbc457025f92938f518db32e98676e900
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **25.9 KB (25950 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a7f77cc9a0d117356c396ba13fa2e58d99246155ca38b3d12738e6e9666a2ada`

```dockerfile
```

-	Layers:
	-	`sha256:490f4dd7a0a348d30b341bf769b105055fb82af63616d69c6c34632c64e407c8`  
		Last Modified: Wed, 16 Dec 2026 02:38:06 GMT  
		Size: 25.9 KB (25950 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:1-alpine3.25` - linux; arm variant v7

```console
$ docker pull golang@sha256:386bf8cc4bd2b1a8277606ca3203cfe29108bf17153b8f413379db8df4a39808
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **73.4 MB (73350847 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e0bd835b97c6207d4c178cf0d9d75b59bb91f72e3a3243b44636a934c538cc0d`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Wed, 16 Dec 2026 01:25:59 GMT
ADD alpine-minirootfs-3.25.1-armv7.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:25:59 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:42:32 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Wed, 16 Dec 2026 02:42:42 GMT
ENV GOLANG_VERSION=1.27.5
# Wed, 16 Dec 2026 02:42:42 GMT
ENV GOTOOLCHAIN=local
# Wed, 16 Dec 2026 02:42:42 GMT
ENV GOPATH=/go
# Wed, 16 Dec 2026 02:42:42 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 02:42:42 GMT
COPY /target/ / # buildkit
# Wed, 16 Dec 2026 02:42:44 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Wed, 16 Dec 2026 02:42:44 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:1e82f38c7010c64cedf5e9035ebf9cb0d2a8636a840a1a5b8eb1d4ccbab3bbb4`  
		Last Modified: Wed, 16 Dec 2026 01:26:04 GMT  
		Size: 3.3 MB (3286528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:424c2b986f3b3f13f7ac60d87450c39044e8b322f4e0da516ad6d9c8d8c653fe`  
		Last Modified: Wed, 16 Dec 2026 02:42:59 GMT  
		Size: 244.5 KB (244521 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9ab1b16b7ce700d88e00cf2de6e1615fb85096a45e14844432f05fdb0d32a09a`  
		Last Modified: Tue, 08 Dec 2026 18:09:36 GMT  
		Size: 69.8 MB (69819640 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:475020df503d9c7c8a87ec14839d5d3f1940f0ede77adce83cdfceab859e7842`  
		Last Modified: Wed, 16 Dec 2026 02:42:59 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:1-alpine3.25` - unknown; unknown

```console
$ docker pull golang@sha256:59cc4808923a76394d37c39af79c2ab00e60c6fbd0fb97ebf328273b7c05a4f0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **225.1 KB (225104 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:377e640531b06ce9cace8dda0df48cff4e676fcd6b9e8bbfe380f7554bc60af5`

```dockerfile
```

-	Layers:
	-	`sha256:1df2688945d4f36d33348452154cda2aec148d2c902226a505540ee8bfe1912a`  
		Last Modified: Wed, 16 Dec 2026 02:42:59 GMT  
		Size: 198.9 KB (198939 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:32dec12a0ae7e252a66639464f29c326b2815c6373e37ecfa6bf3f744b8ebd28`  
		Last Modified: Wed, 16 Dec 2026 02:42:59 GMT  
		Size: 26.2 KB (26165 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:1-alpine3.25` - linux; arm64 variant v8

```console
$ docker pull golang@sha256:03a6877afd64ab8dc5732dacba689a6a696f7463a1a71efee71fec74084025d1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **72.3 MB (72325767 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a0d0519a00ca9fa026a247a9e170191b453d60921149bc5a1070a84f8a244fd7`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:42 GMT
ADD alpine-minirootfs-3.25.1-aarch64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:42 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:36:15 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Wed, 16 Dec 2026 02:36:24 GMT
ENV GOLANG_VERSION=1.27.5
# Wed, 16 Dec 2026 02:36:24 GMT
ENV GOTOOLCHAIN=local
# Wed, 16 Dec 2026 02:36:24 GMT
ENV GOPATH=/go
# Wed, 16 Dec 2026 02:36:24 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 02:36:24 GMT
COPY /target/ / # buildkit
# Wed, 16 Dec 2026 02:36:27 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Wed, 16 Dec 2026 02:36:27 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:a41bd753a09b7ed72d1914aefb9f61000832301f2027d58baee9489242c1d0cb`  
		Last Modified: Wed, 16 Dec 2026 01:13:48 GMT  
		Size: 4.2 MB (4209212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:504f61511df4ef665aed9f7d05cae0ee3b27b710a67ced2b5712357444c4e624`  
		Last Modified: Wed, 16 Dec 2026 02:36:41 GMT  
		Size: 246.9 KB (246947 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aaea1a0a974c5e19d53ec377804f10ddc918cd382c52d925b3e8da583dacfdb7`  
		Last Modified: Tue, 08 Dec 2026 18:12:32 GMT  
		Size: 67.9 MB (67869450 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:abc3fd2e1bc961848ef3e6fed669b7d2004ffc85a0b078a537c4cdb4a20fa954`  
		Last Modified: Wed, 16 Dec 2026 02:36:41 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:1-alpine3.25` - unknown; unknown

```console
$ docker pull golang@sha256:595526fae1457218b5d1df181001e76fc16e071d9b982b4d0be2a6f8e5e0f539
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **225.2 KB (225245 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8f00a367fd0e0ddfa99e3309619e523710fb3c2f130a92efc4c8da9ca0a44e5b`

```dockerfile
```

-	Layers:
	-	`sha256:c9e57c01fae040ee1f2698f8c60e2e0dc98ee3543194ec1eedd5cf5c445c443e`  
		Last Modified: Wed, 16 Dec 2026 02:36:41 GMT  
		Size: 199.0 KB (199037 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ac22dea29d7415d1e71657a7106dca813552f5381c9bfccae118468286d04673`  
		Last Modified: Wed, 16 Dec 2026 02:36:41 GMT  
		Size: 26.2 KB (26208 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:1-alpine3.25` - linux; 386

```console
$ docker pull golang@sha256:0ceecdbdaae44af837f745349957ff096887f7e49e34bebe1a3716d33fe72586
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **73.4 MB (73438073 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e888d89adcd307a9eed4779f016b07538f46ee6a0c719dac7ab9b756c85b52de`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Wed, 16 Dec 2026 01:12:37 GMT
ADD alpine-minirootfs-3.25.1-x86.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:12:37 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 01:29:12 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Wed, 16 Dec 2026 01:29:21 GMT
ENV GOLANG_VERSION=1.27.5
# Wed, 16 Dec 2026 01:29:21 GMT
ENV GOTOOLCHAIN=local
# Wed, 16 Dec 2026 01:29:21 GMT
ENV GOPATH=/go
# Wed, 16 Dec 2026 01:29:21 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 01:29:21 GMT
COPY /target/ / # buildkit
# Wed, 16 Dec 2026 01:29:24 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Wed, 16 Dec 2026 01:29:24 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:8d55b18cae02c445238bb1368423f924a6b74b9e8568a68f85e1f460fa651d67`  
		Last Modified: Wed, 16 Dec 2026 01:12:42 GMT  
		Size: 3.7 MB (3696229 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:245601cc327373e10de2fc5bf65bdff8e508c6347f6f96333bd38dc38abdeedd`  
		Last Modified: Wed, 16 Dec 2026 01:29:37 GMT  
		Size: 245.0 KB (245001 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:06608488adf0d2ad22b17ec59193ec09c2f72243b85395b530164b75dfd050a8`  
		Last Modified: Tue, 08 Dec 2026 18:09:17 GMT  
		Size: 69.5 MB (69496684 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:69408a2951fa7d2a9bf8964e5376ef2cc0b3213a788b4c9d2035de8956f460b7`  
		Last Modified: Wed, 16 Dec 2026 01:29:38 GMT  
		Size: 127.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:1-alpine3.25` - unknown; unknown

```console
$ docker pull golang@sha256:b2f85d67bd5fe55dd32f2b8f77bed74ec1d57ed69ebbeef8bd1e8413ddd5200a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **225.4 KB (225401 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ff4283fca72d8983e422fbfbdb682e9bbfb0b6670b0f56f3bdd4f79b08f832c5`

```dockerfile
```

-	Layers:
	-	`sha256:5c920663307fbcad060f220b4c35c42e098a9ad37eb177aa77c4280bf2d36fb9`  
		Last Modified: Wed, 16 Dec 2026 01:29:38 GMT  
		Size: 199.4 KB (199430 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d68cca93ed61bb3df96da17212457cf10121c9f649b3bdd6ebf4247d3b8c9e77`  
		Last Modified: Wed, 16 Dec 2026 01:29:38 GMT  
		Size: 26.0 KB (25971 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:1-alpine3.25` - linux; ppc64le

```console
$ docker pull golang@sha256:bb2b4ede60d6cba1778a7cd3952ffad536b49a7a4fd0fc0086cc1ed1ea4671f2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **72.7 MB (72731138 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f96007b469f93c34025b9559cd10d02c4d945c75054a8c17d592f8b2422995eb`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Wed, 16 Dec 2026 01:26:28 GMT
ADD alpine-minirootfs-3.25.1-ppc64le.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:26:28 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 03:54:28 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Wed, 16 Dec 2026 04:20:35 GMT
ENV GOLANG_VERSION=1.27.5
# Wed, 16 Dec 2026 04:20:35 GMT
ENV GOTOOLCHAIN=local
# Wed, 16 Dec 2026 04:20:35 GMT
ENV GOPATH=/go
# Wed, 16 Dec 2026 04:20:35 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 04:20:35 GMT
COPY /target/ / # buildkit
# Wed, 16 Dec 2026 04:20:41 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Wed, 16 Dec 2026 04:20:41 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:7d45215827e4f54f84a7b15819e1a0c24cf6f91b8a64460e75da22a804d96ed4`  
		Last Modified: Wed, 16 Dec 2026 01:26:47 GMT  
		Size: 3.8 MB (3838581 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7b5f44f409bceb87d920aaa9c18706e8e20bd9353949a0e8e325ddd1bddd7170`  
		Last Modified: Wed, 16 Dec 2026 03:54:48 GMT  
		Size: 247.4 KB (247362 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:79bba621edd335231d242a0d9bdc31183d4b2161e7825c9f050dabff40abc23f`  
		Last Modified: Tue, 08 Dec 2026 18:30:12 GMT  
		Size: 68.6 MB (68645037 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4aa5ecdebadd913dfac36ee0375c0c26313f4cec55dae4ec81586321f5c32b3c`  
		Last Modified: Wed, 16 Dec 2026 04:21:20 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:1-alpine3.25` - unknown; unknown

```console
$ docker pull golang@sha256:56e96e2724dbbc7d55e57a29f7088d8f52a1855f9dc978e200b363b9e3704020
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **225.1 KB (225104 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ae260188cb044b74e0234c49cd34ed5cdbf81e42d6055c25a2710ad4b01452ff`

```dockerfile
```

-	Layers:
	-	`sha256:b2730171daf1fbf5ab2dfdbe9457f66f8eb11f9f5d7453bb1be20c5c83bf7643`  
		Last Modified: Wed, 16 Dec 2026 04:21:20 GMT  
		Size: 199.0 KB (199006 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c865cac40e1f162d87647234bd108cf0ba25fc7d244a6fdde4f2911b13979d1e`  
		Last Modified: Wed, 16 Dec 2026 04:21:20 GMT  
		Size: 26.1 KB (26098 bytes)  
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
$ docker pull golang@sha256:4ce2bbab27f9baa19fa109bc062df9eb02131c8b7f1bde4717b3caeba0920b78
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **74.4 MB (74428637 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5eaca3cd2ae36686bb5a7ce7014d0e8c18b1f119abdafaae336e0536a59ec8c8`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Wed, 16 Dec 2026 02:15:35 GMT
ADD alpine-minirootfs-3.25.1-s390x.tar.gz / # buildkit
# Wed, 16 Dec 2026 02:15:35 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 04:06:23 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Wed, 16 Dec 2026 04:06:34 GMT
ENV GOLANG_VERSION=1.27.5
# Wed, 16 Dec 2026 04:06:34 GMT
ENV GOTOOLCHAIN=local
# Wed, 16 Dec 2026 04:06:34 GMT
ENV GOPATH=/go
# Wed, 16 Dec 2026 04:06:34 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 04:06:34 GMT
COPY /target/ / # buildkit
# Wed, 16 Dec 2026 04:06:36 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Wed, 16 Dec 2026 04:06:36 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:15783d4c87e5d41f0ea054b413517fb28d6f042d5ac99a8bc085e8977891c600`  
		Last Modified: Wed, 16 Dec 2026 02:15:54 GMT  
		Size: 3.7 MB (3733046 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d71d26999cdb3d622193737b7998b2769227657f3020143c62fea49f80d04c79`  
		Last Modified: Wed, 16 Dec 2026 04:06:56 GMT  
		Size: 245.6 KB (245574 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4cc8796fdfe09b0348c732265bac72778fbf489510d814857d173d8ddc025de3`  
		Last Modified: Tue, 08 Dec 2026 18:16:44 GMT  
		Size: 70.4 MB (70449860 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:abdb494419526275664451052ae1b4b8094760114e69972b715fb7268f37526b`  
		Last Modified: Wed, 16 Dec 2026 04:06:56 GMT  
		Size: 125.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:1-alpine3.25` - unknown; unknown

```console
$ docker pull golang@sha256:2633ba4b06d3f5822e802fc1e60769e88b256069a0b80d95141b3302fb2e42a5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **224.9 KB (224907 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e25416325f61a82e31277de5bb1992174be5a04431940f168a60842865cae130`

```dockerfile
```

-	Layers:
	-	`sha256:e0818ab7721fe3d8753ecdab6064c9d39c3aefac1e2a2529c7db25e2becd698a`  
		Last Modified: Wed, 16 Dec 2026 04:06:56 GMT  
		Size: 198.9 KB (198880 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4cfdaa391c789d3f3fb32fb26b658be1b494643d8ab8f5320c4f1b19aa4d3df7`  
		Last Modified: Wed, 16 Dec 2026 04:06:56 GMT  
		Size: 26.0 KB (26027 bytes)  
		MIME: application/vnd.in-toto+json
