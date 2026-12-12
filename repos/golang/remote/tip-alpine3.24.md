## `golang:tip-alpine3.24`

```console
$ docker pull golang@sha256:d67c9404ef41082c4b6a956b687970568d052284b01b59678fa357815ee9b833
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

### `golang:tip-alpine3.24` - linux; amd64

```console
$ docker pull golang@sha256:159537fa18fdd5c33c4451d9002b6d22c71df82fee2ea32ed1ce293fc9ce6a84
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **113.7 MB (113676682 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5803192963a6b5f0c4af5670a5a1b0303c7bec796cad6563215e1399879471f1`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:28 GMT
ADD alpine-minirootfs-3.24.4-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:28 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 18:22:09 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Tue, 08 Dec 2026 18:23:37 GMT
ENV GOTOOLCHAIN=local
# Tue, 08 Dec 2026 18:23:37 GMT
ENV GOPATH=/go
# Tue, 08 Dec 2026 18:23:37 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 18:23:37 GMT
COPY /target/ / # buildkit
# Tue, 08 Dec 2026 18:23:40 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Tue, 08 Dec 2026 18:23:40 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17`  
		Last Modified: Thu, 05 Nov 2026 18:00:35 GMT  
		Size: 3.9 MB (3853673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a3b33f2c6f6ef6a3d9e0b0c9afb3743e06cea5e3e8758548b7c74e8c777dff82`  
		Last Modified: Tue, 08 Dec 2026 18:23:56 GMT  
		Size: 244.5 KB (244470 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3e502abc33173d628bbf8c2a0616b0e31eb64ee22c0fafd67e6de7a14a2f96d7`  
		Last Modified: Tue, 08 Dec 2026 18:23:47 GMT  
		Size: 109.6 MB (109578381 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:71092ac48778f0cc08d8ea7bd25344e8c78185464b9ff6b4891dec293469bddf`  
		Last Modified: Tue, 08 Dec 2026 18:23:56 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-alpine3.24` - unknown; unknown

```console
$ docker pull golang@sha256:5bbb0258e21e19bacf69048679850ac801835c5212ef89b3fcd04c1bcaf0a72e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **201.4 KB (201428 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8a3b85c3ec20302f206d24645816ad686341fe73b36d5102999f82590962e0f9`

```dockerfile
```

-	Layers:
	-	`sha256:9d4946b93032ed8d4adc9c1204353c770740afe54d5dcb1cf24af0cf883499ff`  
		Last Modified: Tue, 08 Dec 2026 18:23:56 GMT  
		Size: 177.0 KB (176959 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c40c34dbef26ebd9927bed06796f31430020040522d1241138cacf525bd3354b`  
		Last Modified: Tue, 08 Dec 2026 18:23:56 GMT  
		Size: 24.5 KB (24469 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-alpine3.24` - linux; arm variant v6

```console
$ docker pull golang@sha256:d23001d6199b7b185aae375031a1e93424b2e15f8d3cd84a9bf48472efbfb896
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **109.5 MB (109469387 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8496be0c8f01ebbe41b1139d007b8061aff664ce4041fbae5f6e4e51f1f3bb77`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:33 GMT
ADD alpine-minirootfs-3.24.4-armhf.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:33 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 18:23:58 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Tue, 08 Dec 2026 18:25:43 GMT
ENV GOTOOLCHAIN=local
# Tue, 08 Dec 2026 18:25:43 GMT
ENV GOPATH=/go
# Tue, 08 Dec 2026 18:25:43 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 18:25:43 GMT
COPY /target/ / # buildkit
# Tue, 08 Dec 2026 18:25:46 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Tue, 08 Dec 2026 18:25:46 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:bbbd9a2247710d6d877faf0dc146019901aef9271f5acb2dfc6fd59a9f3d0916`  
		Last Modified: Thu, 05 Nov 2026 18:00:37 GMT  
		Size: 3.6 MB (3558401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:215962883271fcb5cca4f9092b5401a481fe40b8f8d21ab51f559c5f668f2878`  
		Last Modified: Tue, 08 Dec 2026 18:26:00 GMT  
		Size: 245.6 KB (245567 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e0279732fc713324da51714a34dc0e47178da6d63b5513c1949740b1b0cb1929`  
		Last Modified: Tue, 08 Dec 2026 18:24:54 GMT  
		Size: 105.7 MB (105665261 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6f8a7af7cf2c98cc50a41673cebae5173a4537fc967ba34ae4074105a87f94b8`  
		Last Modified: Tue, 08 Dec 2026 18:26:00 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-alpine3.24` - unknown; unknown

```console
$ docker pull golang@sha256:3ed765c1271ac536c1bcfc8cf59bb86e5b4001a3d872eb38a0b1ede3b0f089f2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **24.4 KB (24366 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:687f6539cb04b36ae22706f0331ee5a76db984c04866c1c030796f17fdb43798`

```dockerfile
```

-	Layers:
	-	`sha256:322ae039678a725309c0d89e21d9cde1491b32d9d11ba2a6cec4c50ef25ab099`  
		Last Modified: Tue, 08 Dec 2026 18:26:00 GMT  
		Size: 24.4 KB (24366 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-alpine3.24` - linux; arm variant v7

```console
$ docker pull golang@sha256:ab9494570adcad0a83ed33b14ada3c52ecb28e0bc4176a0dd7c7094a32c3a580
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **108.8 MB (108846761 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d3567c5ff65805bfd3baf4e15ca787779c71b99ae071cde42f911d2b43b0b476`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:33 GMT
ADD alpine-minirootfs-3.24.4-armv7.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:33 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 18:24:41 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Tue, 08 Dec 2026 18:26:26 GMT
ENV GOTOOLCHAIN=local
# Tue, 08 Dec 2026 18:26:26 GMT
ENV GOPATH=/go
# Tue, 08 Dec 2026 18:26:26 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 18:26:26 GMT
COPY /target/ / # buildkit
# Tue, 08 Dec 2026 18:26:29 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Tue, 08 Dec 2026 18:26:29 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:65a28aac190acedef9641ef1fe0a534d87761f771c07944b54d40fcab2536913`  
		Last Modified: Thu, 05 Nov 2026 18:00:41 GMT  
		Size: 3.3 MB (3267733 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:034e9be52ff9df65a9d21dc9aaff1774c9c9eaee1d9631a77a6bc1a31cc13ff8`  
		Last Modified: Tue, 08 Dec 2026 18:26:45 GMT  
		Size: 244.5 KB (244532 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:82eb6dc378be74fb3ee31838745f6c9effc3c6ff851a9dc75b0cfba0b5e38ed3`  
		Last Modified: Tue, 08 Dec 2026 18:25:13 GMT  
		Size: 105.3 MB (105334338 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9f371e01f2515cf21134ce79f4116f3de0a76d1ca2a66c2697302183c8555d0f`  
		Last Modified: Tue, 08 Dec 2026 18:26:45 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-alpine3.24` - unknown; unknown

```console
$ docker pull golang@sha256:97524176d38734a0ed9ce706bbaf50d5d0a0baefc2202451188c69a3b24d972e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **200.9 KB (200890 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a8ba16e56149527eb11d7ad23d413ae277d751eb939e1766e07ac3413548b286`

```dockerfile
```

-	Layers:
	-	`sha256:140e5a7943751fe03fb9ed8f1302a0ef14d9b3ca957dd0cbe16c51a5034ea892`  
		Last Modified: Tue, 08 Dec 2026 18:26:45 GMT  
		Size: 176.3 KB (176311 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:86254db151b3af88055139638806f9de68d04f9ad6bd7c5eda22ad094329e039`  
		Last Modified: Tue, 08 Dec 2026 18:26:45 GMT  
		Size: 24.6 KB (24579 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-alpine3.24` - linux; arm64 variant v8

```console
$ docker pull golang@sha256:9a286b13e0e180774d751c63c7a06da12303edb9fddeab891696eba07350115c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **108.3 MB (108295686 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:af589cc844b2c69cea04829677e90fc32373b2610a8c775eb7e123b53b5391e7`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:31 GMT
ADD alpine-minirootfs-3.24.4-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:31 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 18:24:45 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Tue, 08 Dec 2026 18:26:00 GMT
ENV GOTOOLCHAIN=local
# Tue, 08 Dec 2026 18:26:00 GMT
ENV GOPATH=/go
# Tue, 08 Dec 2026 18:26:00 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 18:26:00 GMT
COPY /target/ / # buildkit
# Tue, 08 Dec 2026 18:26:04 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Tue, 08 Dec 2026 18:26:04 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:b90627b8f4292fd3cb63f0f27f0b11c37f04ba88ef3b78d4948ea0ace18c85e9`  
		Last Modified: Thu, 05 Nov 2026 18:00:38 GMT  
		Size: 4.2 MB (4190595 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:706d1014f89dd46337a104f823b8f488b791bfd87942a80478f84f7f8548b83e`  
		Last Modified: Tue, 08 Dec 2026 18:26:20 GMT  
		Size: 246.9 KB (246925 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c7d7e95d5f7c69b145d1ad48ec4385e5c7c407e1e0ffa277715804db8ad9b897`  
		Last Modified: Tue, 08 Dec 2026 18:26:16 GMT  
		Size: 103.9 MB (103858008 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c6ed26409a0dbb64fce85357ca9984a426c64df878f650a0fba7958ba105a0c6`  
		Last Modified: Tue, 08 Dec 2026 18:26:20 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-alpine3.24` - unknown; unknown

```console
$ docker pull golang@sha256:0aa08da804916a021c4c8e97a1bd7e9d38ce7938d859f6e5c854d02b4269be90
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **200.9 KB (200945 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:63750c9923c88aacc6b02c4a182beb318c4b3c6956ccffc35928b954457fd8c5`

```dockerfile
```

-	Layers:
	-	`sha256:f02b946192fc43d9439f9c69e27a913243d415b50d9301f38ad6b2729f25f76c`  
		Last Modified: Tue, 08 Dec 2026 18:26:20 GMT  
		Size: 176.3 KB (176341 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:98b5b43f6d9a798035a6647454b2d4351d79fdfc94b0cee77137c03e3e0016e2`  
		Last Modified: Tue, 08 Dec 2026 18:26:20 GMT  
		Size: 24.6 KB (24604 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-alpine3.24` - linux; 386

```console
$ docker pull golang@sha256:c323180e284dfd4361eca92db2e9dc3e59d22f7dc3566256b298c64078614abc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **111.2 MB (111239140 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:032342813a2f158e69946a6e41cb5f3d341ec7f4b87d57a1fa0e1ec1bc1d2dd9`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:36 GMT
ADD alpine-minirootfs-3.24.4-x86.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:36 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 18:25:19 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Tue, 08 Dec 2026 18:24:38 GMT
ENV GOTOOLCHAIN=local
# Tue, 08 Dec 2026 18:24:38 GMT
ENV GOPATH=/go
# Tue, 08 Dec 2026 18:24:38 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 18:24:38 GMT
COPY /target/ / # buildkit
# Tue, 08 Dec 2026 18:26:52 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Tue, 08 Dec 2026 18:26:52 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:06411751d8457a2918efa7465118355ef368f933fb66e52d872db258f1e92e7e`  
		Last Modified: Thu, 05 Nov 2026 18:00:44 GMT  
		Size: 3.7 MB (3680361 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a4dbe0c2a13db4a8d52b14cc7365ba16d70c479cc47c83ae895bb8cb0c2341df`  
		Last Modified: Tue, 08 Dec 2026 18:26:58 GMT  
		Size: 245.0 KB (245006 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3e498f448ba586635732ffd10c458b228a762814dbf5b74186b524f45bc53ea9`  
		Last Modified: Tue, 08 Dec 2026 18:25:11 GMT  
		Size: 107.3 MB (107313615 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c2941582814b08196886b44761f1dfe53f301207e90529df0baa131078c5a245`  
		Last Modified: Tue, 08 Dec 2026 18:26:58 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-alpine3.24` - unknown; unknown

```console
$ docker pull golang@sha256:f29264ffd8ad0bbc876aeeaa5b7cb4e3c58df33487312774e3e6de4bfaa99fcc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **201.4 KB (201361 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3b87af91661ad06c3a36057257d581f2ce89b6a34d68cc6c531cc0bb7cb8205a`

```dockerfile
```

-	Layers:
	-	`sha256:d8f64f60f173b3f59a5b22aa949e8fa5810cf5b92640af6cd667fa79163d44d0`  
		Last Modified: Tue, 08 Dec 2026 18:26:58 GMT  
		Size: 176.9 KB (176926 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:29b5b717b2ff5265a7c792d3cd2b5691db32327982b3300785d6091edc3ee255`  
		Last Modified: Tue, 08 Dec 2026 18:26:58 GMT  
		Size: 24.4 KB (24435 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-alpine3.24` - linux; ppc64le

```console
$ docker pull golang@sha256:ab0db653f7d2adca0d31a5a61b92780765e0989a5cbcd252dc44122e37f33378
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **110.0 MB (109973945 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:737e15d66ff92bf9e4a44c1896de0927311af937a7d0251324402c09335ce5b9`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Thu, 05 Nov 2026 20:43:48 GMT
ADD alpine-minirootfs-3.24.4-ppc64le.tar.gz / # buildkit
# Thu, 05 Nov 2026 20:43:48 GMT
CMD ["/bin/sh"]
# Tue, 01 Dec 2026 18:39:04 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Tue, 08 Dec 2026 18:42:34 GMT
ENV GOTOOLCHAIN=local
# Tue, 08 Dec 2026 18:42:34 GMT
ENV GOPATH=/go
# Tue, 08 Dec 2026 18:42:34 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 18:42:34 GMT
COPY /target/ / # buildkit
# Tue, 08 Dec 2026 18:46:44 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Tue, 08 Dec 2026 18:46:44 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:63173c91ecfa1a1b450c7163702444fba0c00b8e569a0f194cae56e03a995608`  
		Last Modified: Thu, 05 Nov 2026 20:43:59 GMT  
		Size: 3.8 MB (3821920 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:115ec285a491637d1e31a044146b4815850167bed11e44813862e84e897cd31d`  
		Last Modified: Tue, 01 Dec 2026 18:39:32 GMT  
		Size: 247.4 KB (247366 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:05167dbe0af359c3a8fa793379c0b003bae957caa864f34a53ae4506f783bcd2`  
		Last Modified: Tue, 08 Dec 2026 18:43:40 GMT  
		Size: 105.9 MB (105904502 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bf3099a3d12c925fbb0513c31a91369ebea30bf66c652d2a9abf5fd0001e85ef`  
		Last Modified: Tue, 08 Dec 2026 18:47:00 GMT  
		Size: 125.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-alpine3.24` - unknown; unknown

```console
$ docker pull golang@sha256:ab0d182b4fb0acab33dc8058c72023fb6aa5745b81438724a6322a0b753447c7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **200.9 KB (200863 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4d2e5e4f51d6b79f1241149d63f35a60a4ff67ea89ef9b0a2e94ff59ccde56c0`

```dockerfile
```

-	Layers:
	-	`sha256:9b136f377c0a05d1dd7572ce936efc2c083a99e702187a460a9941c5e077e472`  
		Last Modified: Tue, 08 Dec 2026 18:47:00 GMT  
		Size: 176.3 KB (176348 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:fb1cff6452d3974ac196906f2ba5256f0ba0736e7234cc86cc77a5acb9ecda1b`  
		Last Modified: Tue, 08 Dec 2026 18:47:00 GMT  
		Size: 24.5 KB (24515 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-alpine3.24` - linux; riscv64

```console
$ docker pull golang@sha256:f20bdf5ada33ae495dbc57418d0ccb77eac15461c5703178982335ac92a61b7f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **109.6 MB (109628152 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d7152db899606055f356d313fefc7f31d8bd02554487be00c6829aec37e88061`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Sun, 08 Nov 2026 12:33:46 GMT
ADD alpine-minirootfs-3.24.4-riscv64.tar.gz / # buildkit
# Sun, 08 Nov 2026 12:33:46 GMT
CMD ["/bin/sh"]
# Sat, 28 Nov 2026 16:26:37 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Sat, 12 Dec 2026 18:16:47 GMT
ENV GOTOOLCHAIN=local
# Sat, 12 Dec 2026 18:16:47 GMT
ENV GOPATH=/go
# Sat, 12 Dec 2026 18:16:47 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 12 Dec 2026 18:16:47 GMT
COPY /target/ / # buildkit
# Sat, 12 Dec 2026 19:32:35 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Sat, 12 Dec 2026 19:32:35 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:248497acdc975d47d1d576f068cfa311688b2fc870a859b6631b3538b043c70e`  
		Last Modified: Sun, 08 Nov 2026 12:34:20 GMT  
		Size: 3.6 MB (3580610 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b149d2f5a4780506f794ad23d3979776f833fb442fa1696eceb5443d5181ec46`  
		Last Modified: Sat, 28 Nov 2026 16:30:20 GMT  
		Size: 244.9 KB (244879 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d54f94c67e9c8336b12b530d18b88424540ac68a088ead843e7525ef33425191`  
		Last Modified: Sat, 12 Dec 2026 18:24:19 GMT  
		Size: 105.8 MB (105802504 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dfe2e3b80009327723907c0a9a4e126fd27f23da70926bff7562974353bb74c9`  
		Last Modified: Sat, 12 Dec 2026 19:34:00 GMT  
		Size: 127.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-alpine3.24` - unknown; unknown

```console
$ docker pull golang@sha256:da0fc16a98098421a644d5ebc261b190cc05d1a16538f41806d7443343b809e2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **200.9 KB (200859 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:02b373a80276630671e812a7e7f016bb7c3e811707e02f067a421f4dbef5b062`

```dockerfile
```

-	Layers:
	-	`sha256:2d45464255c4e4028d3635303dc90bbac816f46d0e705afd9850a34f8b25b4b3`  
		Last Modified: Sat, 12 Dec 2026 19:34:00 GMT  
		Size: 176.3 KB (176344 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:03e2c0b9cd3ae9a91342db957c1de6943fa4fefacfd6d3cc294ddad310c6ec06`  
		Last Modified: Sat, 12 Dec 2026 19:34:00 GMT  
		Size: 24.5 KB (24515 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-alpine3.24` - linux; s390x

```console
$ docker pull golang@sha256:6a292020f0e341fd62ceef411cc66e4928aaeba183e053ee00803abea24d2944
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **112.2 MB (112218143 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:aa4cc4b6c614eebc917b3bdb6eee55fa4ad67db737cc606b75f919ab637e5c52`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Thu, 05 Nov 2026 17:59:34 GMT
ADD alpine-minirootfs-3.24.4-s390x.tar.gz / # buildkit
# Thu, 05 Nov 2026 17:59:34 GMT
CMD ["/bin/sh"]
# Tue, 01 Dec 2026 18:34:15 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Tue, 08 Dec 2026 18:24:36 GMT
ENV GOTOOLCHAIN=local
# Tue, 08 Dec 2026 18:24:36 GMT
ENV GOPATH=/go
# Tue, 08 Dec 2026 18:24:36 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 18:24:36 GMT
COPY /target/ / # buildkit
# Tue, 08 Dec 2026 18:24:38 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Tue, 08 Dec 2026 18:24:38 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:f6c87f14eed8192c7e7f03f26f84cfe5203d90e32c61d885929f4567d4731497`  
		Last Modified: Thu, 05 Nov 2026 17:59:43 GMT  
		Size: 3.7 MB (3720670 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:08f9e872f2fab2cea6cf069b4af1d2ecaf29413676ac31e474ee39bc06437742`  
		Last Modified: Tue, 01 Dec 2026 18:34:41 GMT  
		Size: 245.6 KB (245581 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:100f9ba9adad1029b8d7b3d596ec87c6855f11cac80be11cef1833122fc897b0`  
		Last Modified: Tue, 08 Dec 2026 18:24:10 GMT  
		Size: 108.3 MB (108251734 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3cba58291fa118d6db558990059e10ce204732200b06d75ba4763f9599b09c05`  
		Last Modified: Tue, 08 Dec 2026 18:25:03 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-alpine3.24` - unknown; unknown

```console
$ docker pull golang@sha256:d6ad5b702f3626c3d276fe2a46ba39224cec7598a9a61d26ed317eb9a838329c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **200.6 KB (200603 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f289e1a23e0026a600c1b37bcfff4d7283c627aff2633a7a0818bb02c85e8517`

```dockerfile
```

-	Layers:
	-	`sha256:0ef9a5f2ec0f938cdcc8c065f2ddaf5dc1d257738fbe4304b311c86249d6ed92`  
		Last Modified: Tue, 08 Dec 2026 18:25:03 GMT  
		Size: 176.3 KB (176308 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5a19c47ff9807490ff5e1e1e6162e8fe5c6f45791e130d7adfacd03926096d5a`  
		Last Modified: Tue, 08 Dec 2026 18:25:03 GMT  
		Size: 24.3 KB (24295 bytes)  
		MIME: application/vnd.in-toto+json
