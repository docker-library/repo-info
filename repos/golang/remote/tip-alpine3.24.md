## `golang:tip-alpine3.24`

```console
$ docker pull golang@sha256:2ee31700c75e7acf1595f24a237674dc5a3eee86b503c4a0163c1eb4415a2935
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
$ docker pull golang@sha256:02bb62a503b59bf243f0fc2896111ea50b45deaef8dcc27195fd0b9fa6b8cb7d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **114.9 MB (114861046 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:490ed7ecb317210633b048f95496434d44f2663ac4126a133b28bbe3c53692ef`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:28 GMT
ADD alpine-minirootfs-3.24.4-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:28 GMT
CMD ["/bin/sh"]
# Mon, 14 Dec 2026 21:43:40 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Mon, 14 Dec 2026 21:45:12 GMT
ENV GOTOOLCHAIN=local
# Mon, 14 Dec 2026 21:45:12 GMT
ENV GOPATH=/go
# Mon, 14 Dec 2026 21:45:12 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 14 Dec 2026 21:45:12 GMT
COPY /target/ / # buildkit
# Mon, 14 Dec 2026 21:45:15 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Mon, 14 Dec 2026 21:45:15 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17`  
		Last Modified: Thu, 05 Nov 2026 18:00:35 GMT  
		Size: 3.9 MB (3853673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2daae94648cbbfa6fe60f185a32b8b048069cbe5eddd69e4aecd99968b51a093`  
		Last Modified: Mon, 14 Dec 2026 21:45:31 GMT  
		Size: 244.5 KB (244488 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ef7da820a8c4969b9aa4da360a6ec5c841d429a7f3d1f627f3a65b53cc77d69c`  
		Last Modified: Mon, 14 Dec 2026 21:45:15 GMT  
		Size: 110.8 MB (110762727 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9ba0a5116c41214e34bd8a01a0aae9913a6ddbb76cf5a1f33351f6f5a52030ac`  
		Last Modified: Mon, 14 Dec 2026 21:45:31 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-alpine3.24` - unknown; unknown

```console
$ docker pull golang@sha256:fa6d01ad9b20f52d3700e7e48840444da18127f10476a8373ef4d12a6a97ffb0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **201.4 KB (201428 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:766087348fee163da7ecf87b312c2d31f29bb775f7903a2d7fc39d47b42be70f`

```dockerfile
```

-	Layers:
	-	`sha256:63cf76567b880128027cf108ea76228cb82cf1e86334c33fd1e82194ad9fb41c`  
		Last Modified: Mon, 14 Dec 2026 21:45:31 GMT  
		Size: 177.0 KB (176959 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d211aca020405a236aa63faea3a5199282565da752218670b9fe46d6e7f4e514`  
		Last Modified: Mon, 14 Dec 2026 21:45:31 GMT  
		Size: 24.5 KB (24469 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-alpine3.24` - linux; arm variant v6

```console
$ docker pull golang@sha256:6dc96c1b33182ce2f9a1a8cc373cc711ca623483bc354b092bf6e518e11a6754
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **110.6 MB (110579196 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:44ca4f659ee211a7eb94f100f25be4b8e2e26204845791cd7c7e03c29d85b810`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:33 GMT
ADD alpine-minirootfs-3.24.4-armhf.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:33 GMT
CMD ["/bin/sh"]
# Mon, 14 Dec 2026 21:40:35 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Mon, 14 Dec 2026 21:42:20 GMT
ENV GOTOOLCHAIN=local
# Mon, 14 Dec 2026 21:42:20 GMT
ENV GOPATH=/go
# Mon, 14 Dec 2026 21:42:20 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 14 Dec 2026 21:42:20 GMT
COPY /target/ / # buildkit
# Mon, 14 Dec 2026 21:42:23 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Mon, 14 Dec 2026 21:42:23 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:bbbd9a2247710d6d877faf0dc146019901aef9271f5acb2dfc6fd59a9f3d0916`  
		Last Modified: Thu, 05 Nov 2026 18:00:37 GMT  
		Size: 3.6 MB (3558401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b677be0d99e007374e4da16dd51ccb9f7c97f697a90e91bc856fec9fde70371a`  
		Last Modified: Mon, 14 Dec 2026 21:42:37 GMT  
		Size: 245.6 KB (245572 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c18b50737735f6fd94bda42b47e638260c5f9c648d35420ba7c68b11f64e6ca0`  
		Last Modified: Mon, 14 Dec 2026 21:39:02 GMT  
		Size: 106.8 MB (106775065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e4b6c2177c5b25defd1fb925af4f8ab67bee323c7233f72959670eb20e8792b6`  
		Last Modified: Mon, 14 Dec 2026 21:42:37 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-alpine3.24` - unknown; unknown

```console
$ docker pull golang@sha256:5bfba315abc1b4a0ba22e367100e6f1bb027a7105dfa9deeaed74ce31deb1892
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **24.4 KB (24366 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5b74f6833a167075885a26c295aaf59b29ab90a7e99ba14dfc32b9a34fbdabad`

```dockerfile
```

-	Layers:
	-	`sha256:1bdd1ccffe21601ee47a39fa0e9afb796f3350031778043135f45b471ade4a07`  
		Last Modified: Mon, 14 Dec 2026 21:42:37 GMT  
		Size: 24.4 KB (24366 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-alpine3.24` - linux; arm variant v7

```console
$ docker pull golang@sha256:46c62bc0f33b6368778203d2a85e330cbf394c9c8d2c48f07cc9243bc7af1145
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **109.9 MB (109941977 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:03fc057ca0f9a76b777720a78d095e111a217151bc46a8c48dbfd73f6f6e0edb`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:33 GMT
ADD alpine-minirootfs-3.24.4-armv7.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:33 GMT
CMD ["/bin/sh"]
# Mon, 14 Dec 2026 21:42:35 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Mon, 14 Dec 2026 21:41:57 GMT
ENV GOTOOLCHAIN=local
# Mon, 14 Dec 2026 21:41:57 GMT
ENV GOPATH=/go
# Mon, 14 Dec 2026 21:41:57 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 14 Dec 2026 21:41:57 GMT
COPY /target/ / # buildkit
# Mon, 14 Dec 2026 21:44:22 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Mon, 14 Dec 2026 21:44:22 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:65a28aac190acedef9641ef1fe0a534d87761f771c07944b54d40fcab2536913`  
		Last Modified: Thu, 05 Nov 2026 18:00:41 GMT  
		Size: 3.3 MB (3267733 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:51519c832b1f9aab778dafb5d6314fb09e85115bc1396b3edaa02bb69e13651f`  
		Last Modified: Mon, 14 Dec 2026 21:44:29 GMT  
		Size: 244.5 KB (244524 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:20cbf3ae4de849389f650b7bee100389529ca543bce788608b500a5588a0b334`  
		Last Modified: Mon, 14 Dec 2026 21:41:46 GMT  
		Size: 106.4 MB (106429562 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:003216c08e9c5629dfee672358e583da8ae3e503ffabd433b4407102a6bd874e`  
		Last Modified: Mon, 14 Dec 2026 21:44:29 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-alpine3.24` - unknown; unknown

```console
$ docker pull golang@sha256:a1ca44eecadf8cd5794c2b2d14793d9907d9fc76752b35dc3d280bf843abd94d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **200.9 KB (200891 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1c06037e976585cf9900c892eb3266c10d8669d7a3ed70f8a056ca70fb2e5de1`

```dockerfile
```

-	Layers:
	-	`sha256:1f4553685bc30d187ccfe21a2635d5b24bca227813f378f9a53341847220e930`  
		Last Modified: Mon, 14 Dec 2026 21:44:29 GMT  
		Size: 176.3 KB (176311 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:28782f1a8c49d780cf1a11293c086cc5bdc8d803aaa78720d0c9980aab9bab16`  
		Last Modified: Mon, 14 Dec 2026 21:44:29 GMT  
		Size: 24.6 KB (24580 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-alpine3.24` - linux; arm64 variant v8

```console
$ docker pull golang@sha256:a9244dc8a87c240897fda8b42b6ecc656e71b0ed46621a42a4a478e6cbe220a4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **109.3 MB (109319882 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5a2e51c080f3e15128f94bc324e3b0fd96be2c4fbe7759363e74fcc267498491`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:31 GMT
ADD alpine-minirootfs-3.24.4-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:31 GMT
CMD ["/bin/sh"]
# Mon, 14 Dec 2026 21:43:33 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Mon, 14 Dec 2026 21:44:43 GMT
ENV GOTOOLCHAIN=local
# Mon, 14 Dec 2026 21:44:43 GMT
ENV GOPATH=/go
# Mon, 14 Dec 2026 21:44:43 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 14 Dec 2026 21:44:43 GMT
COPY /target/ / # buildkit
# Mon, 14 Dec 2026 21:44:46 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Mon, 14 Dec 2026 21:44:46 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:b90627b8f4292fd3cb63f0f27f0b11c37f04ba88ef3b78d4948ea0ace18c85e9`  
		Last Modified: Thu, 05 Nov 2026 18:00:38 GMT  
		Size: 4.2 MB (4190595 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ebbfe0d2a723b73dd629e687c5c083e29f608e4803e1ad30cc810c17ee8e6d67`  
		Last Modified: Mon, 14 Dec 2026 21:45:03 GMT  
		Size: 246.9 KB (246934 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:23afecfa939275c24c6c0978c088515e7e38c82e1f8a4367b41866de4eeab84b`  
		Last Modified: Mon, 14 Dec 2026 21:44:36 GMT  
		Size: 104.9 MB (104882195 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2ad96e1151f1587a1a294cc15c059ae5c87762ee65f8e47972da175bab0c6a44`  
		Last Modified: Mon, 14 Dec 2026 21:45:03 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-alpine3.24` - unknown; unknown

```console
$ docker pull golang@sha256:34267fd96ef5a88e848479d4189ac150d1545ad5d01bc94792347fc75d7595ec
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **200.9 KB (200946 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4d1c5d36646ac91a569bdf746af4305f562968edd660347d5a493233c6a457d6`

```dockerfile
```

-	Layers:
	-	`sha256:fd79148b3142ad0ef0cee42f6b126e04f5c6c65084fb12537e3074d3248f7fd6`  
		Last Modified: Mon, 14 Dec 2026 21:45:03 GMT  
		Size: 176.3 KB (176341 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:33191171a29b520f14c6c8542079c6382a21e00278b0f06a875d206e856207d4`  
		Last Modified: Mon, 14 Dec 2026 21:45:03 GMT  
		Size: 24.6 KB (24605 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-alpine3.24` - linux; 386

```console
$ docker pull golang@sha256:79c168d2fb3ca240a3d571d8c5e3aab8943e5ddbc6cb0f25fff5279fa30bad2a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **112.4 MB (112405381 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:eb6e2e0449af7ab9ee1e2adb68c53a6da2412ba0a009836758e4123a5a54035c`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:36 GMT
ADD alpine-minirootfs-3.24.4-x86.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:36 GMT
CMD ["/bin/sh"]
# Mon, 14 Dec 2026 21:40:21 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Mon, 14 Dec 2026 21:42:01 GMT
ENV GOTOOLCHAIN=local
# Mon, 14 Dec 2026 21:42:01 GMT
ENV GOPATH=/go
# Mon, 14 Dec 2026 21:42:01 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 14 Dec 2026 21:42:01 GMT
COPY /target/ / # buildkit
# Mon, 14 Dec 2026 21:42:04 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Mon, 14 Dec 2026 21:42:04 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:06411751d8457a2918efa7465118355ef368f933fb66e52d872db258f1e92e7e`  
		Last Modified: Thu, 05 Nov 2026 18:00:44 GMT  
		Size: 3.7 MB (3680361 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:839f125db91e3397313372f3cc62cadbafe2641f30f6f23d1e15704f7dac0b4f`  
		Last Modified: Mon, 14 Dec 2026 21:42:20 GMT  
		Size: 245.0 KB (245009 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bb81fc3810fc67f05a8e2408a8472016e281d8c5d13f75cbd4bc6a98798e609c`  
		Last Modified: Mon, 14 Dec 2026 21:39:16 GMT  
		Size: 108.5 MB (108479853 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0ae747f4b3918b3e824700f31dbc9c767ca0a26666f92485d26b06608227b4b4`  
		Last Modified: Mon, 14 Dec 2026 21:42:20 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-alpine3.24` - unknown; unknown

```console
$ docker pull golang@sha256:e71ec5121aea14ed7e7c276ac62cf0f175443e9e2423c773ba270bb56339b644
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **201.4 KB (201362 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:991f25da315652807a48c0373329a88844e3701df086ad2caf94fbd66add1ec9`

```dockerfile
```

-	Layers:
	-	`sha256:43897c98a5fa3b4dbbe46d4f0482cddacb09a2a570ba4ab62aff8c6777fc4a47`  
		Last Modified: Mon, 14 Dec 2026 21:42:20 GMT  
		Size: 176.9 KB (176926 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4cb4a763f6b7948dd44748c71bcf6bcf165d70c17780a818aa24f58a511d786c`  
		Last Modified: Mon, 14 Dec 2026 21:42:20 GMT  
		Size: 24.4 KB (24436 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-alpine3.24` - linux; ppc64le

```console
$ docker pull golang@sha256:cd2d546ba8995af56d88eb440bbe37bb203badede227ac0a12d85875a2aa7671
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **111.0 MB (110997064 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b95e2bb71d217735d68aa7455ad439638efcc6efcac5b590be873ff525b30cde`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Thu, 05 Nov 2026 20:43:48 GMT
ADD alpine-minirootfs-3.24.4-ppc64le.tar.gz / # buildkit
# Thu, 05 Nov 2026 20:43:48 GMT
CMD ["/bin/sh"]
# Mon, 14 Dec 2026 21:53:33 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Mon, 14 Dec 2026 21:52:03 GMT
ENV GOTOOLCHAIN=local
# Mon, 14 Dec 2026 21:52:03 GMT
ENV GOPATH=/go
# Mon, 14 Dec 2026 21:52:03 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 14 Dec 2026 21:52:03 GMT
COPY /target/ / # buildkit
# Mon, 14 Dec 2026 21:55:59 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Mon, 14 Dec 2026 21:56:00 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:63173c91ecfa1a1b450c7163702444fba0c00b8e569a0f194cae56e03a995608`  
		Last Modified: Thu, 05 Nov 2026 20:43:59 GMT  
		Size: 3.8 MB (3821920 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:711dcfd0c68de3f17b16c7cc78b633168e1c860832f5ab4fd1cdb224ae46b545`  
		Last Modified: Mon, 14 Dec 2026 21:56:18 GMT  
		Size: 247.4 KB (247362 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f06d968b1a2c8554dceb0ac8f1d333057d1f6eda8a156d5ed95a4083cc3cea77`  
		Last Modified: Mon, 14 Dec 2026 21:53:08 GMT  
		Size: 106.9 MB (106927624 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:644b65ea2c1827df107ad65fbf6af1bd54b1859ce1c687975cf0e9ac7a1abe72`  
		Last Modified: Mon, 14 Dec 2026 21:56:18 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-alpine3.24` - unknown; unknown

```console
$ docker pull golang@sha256:0759bd1ed1416f1fb940a2192d6463c9df711879df5f51f94afe8b49c3adc59b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **200.7 KB (200689 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:96876a35fe02d4b29aa890c7854cff948c60a6f29dc8dfb98814fd6cfb22238d`

```dockerfile
```

-	Layers:
	-	`sha256:6f208bdf3d9b2837a157fd2c0d12e2a567a9e7a436984abe5d5abe33e3607efd`  
		Last Modified: Mon, 14 Dec 2026 21:56:18 GMT  
		Size: 176.3 KB (176348 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1937e50dba7fd2b033c0114a1287b84272b55cd7ccf35357c2c63b9e025ec549`  
		Last Modified: Mon, 14 Dec 2026 21:56:18 GMT  
		Size: 24.3 KB (24341 bytes)  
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
$ docker pull golang@sha256:6fe06cb48bd3a8300ecaaf38538fd035d08068ba7bb73c207e6f1c7fc4e3fefb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **113.4 MB (113372951 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a7af49a6f897fb1be9a0e215961b678f0423b738a4eaa6a2c5b5f73143e94af1`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Thu, 05 Nov 2026 17:59:34 GMT
ADD alpine-minirootfs-3.24.4-s390x.tar.gz / # buildkit
# Thu, 05 Nov 2026 17:59:34 GMT
CMD ["/bin/sh"]
# Mon, 14 Dec 2026 21:41:06 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Mon, 14 Dec 2026 21:43:24 GMT
ENV GOTOOLCHAIN=local
# Mon, 14 Dec 2026 21:43:24 GMT
ENV GOPATH=/go
# Mon, 14 Dec 2026 21:43:24 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 14 Dec 2026 21:43:24 GMT
COPY /target/ / # buildkit
# Mon, 14 Dec 2026 21:43:26 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Mon, 14 Dec 2026 21:43:26 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:f6c87f14eed8192c7e7f03f26f84cfe5203d90e32c61d885929f4567d4731497`  
		Last Modified: Thu, 05 Nov 2026 17:59:43 GMT  
		Size: 3.7 MB (3720670 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24213d08de524eaebe1e1f2ed0374253d5fd3eea9b280944e402c7ed7fb5ea34`  
		Last Modified: Mon, 14 Dec 2026 21:43:48 GMT  
		Size: 245.6 KB (245576 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0f4ed11b5e43a32ea35f8cdb7bdb6c9958f33e23d073a314edf86ebeccd6d285`  
		Last Modified: Mon, 14 Dec 2026 21:43:10 GMT  
		Size: 109.4 MB (109406547 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4c35628615bf453065cf328cb508759a9bf6f4ccad4cbd42d0026eeaeca818c5`  
		Last Modified: Mon, 14 Dec 2026 21:43:48 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-alpine3.24` - unknown; unknown

```console
$ docker pull golang@sha256:011850dadd74c20c90b5bb4c8e5dccec79e3a702a0d2c224e136e8e0ddb71ec1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **200.8 KB (200777 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:83ff1505ad4ebc6b58cb53988bbeea83e7fe6cfe74527651f5cbfd887f487eda`

```dockerfile
```

-	Layers:
	-	`sha256:31e1b28b2cae2af71a780db21428a6586197f3cf68ff3c632d6ce0bccbb5add9`  
		Last Modified: Mon, 14 Dec 2026 21:43:48 GMT  
		Size: 176.3 KB (176308 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0c0ed179fb8e45e8b719bef78593dde2cc833236f30a6ef92964c8fa7844f06f`  
		Last Modified: Mon, 14 Dec 2026 21:43:48 GMT  
		Size: 24.5 KB (24469 bytes)  
		MIME: application/vnd.in-toto+json
