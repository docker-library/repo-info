## `golang:1-alpine3.24`

```console
$ docker pull golang@sha256:73ccbb50bd7aee45389a12248d61e76f144a841429551fd6208201b535b09868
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

### `golang:1-alpine3.24` - linux; amd64

```console
$ docker pull golang@sha256:36cfc34f83827376c65008785f9be4be7928cfc9ac6c211f891b5380c15e4f5c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **75.4 MB (75406032 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3eb57f1b6adebd88f6afa0ff32e7071071e3155c5bc6354b2997e993652b81dc`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:28 GMT
ADD alpine-minirootfs-3.24.4-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:28 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 18:11:29 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Tue, 08 Dec 2026 18:11:37 GMT
ENV GOLANG_VERSION=1.27.5
# Tue, 08 Dec 2026 18:11:37 GMT
ENV GOTOOLCHAIN=local
# Tue, 08 Dec 2026 18:11:37 GMT
ENV GOPATH=/go
# Tue, 08 Dec 2026 18:11:37 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 18:11:37 GMT
COPY /target/ / # buildkit
# Tue, 08 Dec 2026 18:11:39 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Tue, 08 Dec 2026 18:11:39 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17`  
		Last Modified: Thu, 05 Nov 2026 18:00:35 GMT  
		Size: 3.9 MB (3853673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:72f614bf3966409bd2ca80488bd492f9bf3a8f2d66f7d1b4404ded9f7ca83924`  
		Last Modified: Tue, 08 Dec 2026 18:11:53 GMT  
		Size: 244.5 KB (244488 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:690722e8f1df5048295007d73ea58a54f9aa14d3b57620d0c399b4aea0e5ad19`  
		Last Modified: Tue, 08 Dec 2026 18:11:54 GMT  
		Size: 71.3 MB (71307713 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9f2118ea6240aa9991ee11cc0aad94c98c666be58034065bbea453eef898e8ca`  
		Last Modified: Tue, 08 Dec 2026 18:11:53 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:1-alpine3.24` - unknown; unknown

```console
$ docker pull golang@sha256:e4259f004c7173bf8d7d71833411912a925ad49634252efce98864fc16696ba4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **201.1 KB (201115 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:509f30fec7f7dfb79c31326fdc8c85d87a272339a040554ae1f36fab01e4a9ae`

```dockerfile
```

-	Layers:
	-	`sha256:f53a0607499c998cd356ae4eb7c777f5227bbf3063322e93e3c7a32118aa6f31`  
		Last Modified: Tue, 08 Dec 2026 18:11:53 GMT  
		Size: 176.3 KB (176308 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e5758e557669c7936ea2c49f15d93c93dca5eedcd4e31623216c35b65ebb30d2`  
		Last Modified: Tue, 08 Dec 2026 18:11:53 GMT  
		Size: 24.8 KB (24807 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:1-alpine3.24` - linux; arm variant v6

```console
$ docker pull golang@sha256:579a3a834115267d05e44304353a545cbdd296a2a9668d06b3d562c15ae537a5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **73.6 MB (73623686 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0f3fe2e8e2c55ab7af2d554010f3826d4f2bab144d7a5cdce6d1a137e0775f55`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:33 GMT
ADD alpine-minirootfs-3.24.4-armhf.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:33 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 18:08:55 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Tue, 08 Dec 2026 18:09:04 GMT
ENV GOLANG_VERSION=1.27.5
# Tue, 08 Dec 2026 18:09:04 GMT
ENV GOTOOLCHAIN=local
# Tue, 08 Dec 2026 18:09:04 GMT
ENV GOPATH=/go
# Tue, 08 Dec 2026 18:09:04 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 18:09:04 GMT
COPY /target/ / # buildkit
# Tue, 08 Dec 2026 18:09:07 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Tue, 08 Dec 2026 18:09:07 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:bbbd9a2247710d6d877faf0dc146019901aef9271f5acb2dfc6fd59a9f3d0916`  
		Last Modified: Thu, 05 Nov 2026 18:00:37 GMT  
		Size: 3.6 MB (3558401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dd65fa8b50104c01f67257d5ae7ffefa9196d6a2f65254ac17a8fd09b73d3efa`  
		Last Modified: Tue, 08 Dec 2026 18:09:19 GMT  
		Size: 245.6 KB (245567 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3f591f9ba1302048188100bde27377ace8d245edfc2c95054dddba325b85a8c9`  
		Last Modified: Tue, 08 Dec 2026 18:09:18 GMT  
		Size: 69.8 MB (69819560 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eb8ea1b9c1ec560e362355d147414fe042f39c0ea83e4a43be48ceae603ebbf4`  
		Last Modified: Tue, 08 Dec 2026 18:09:19 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:1-alpine3.24` - unknown; unknown

```console
$ docker pull golang@sha256:5b16e9cc2772b76e2e56f3a55595a165bf7cc2d8c82769623f5081f76f7d97e6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **24.7 KB (24698 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7d8793ed6e0bf42ae99d4f325d9dbd92f27c014c6b9f1c8eb75953a1a8397750`

```dockerfile
```

-	Layers:
	-	`sha256:452a015b2212fd34971d1e82bba7b098b5f7c9201bc7b47d91d354d47bd379df`  
		Last Modified: Tue, 08 Dec 2026 18:09:19 GMT  
		Size: 24.7 KB (24698 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:1-alpine3.24` - linux; arm variant v7

```console
$ docker pull golang@sha256:ce42c21234b6c915fe0f58a1971386b9b27f09c14b93b6e32df796a931af745e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **73.3 MB (73332054 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:858c3a0aa13c07a86c603e5ab819f4188390ad452db1efe3d66f4530252dcb0f`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:33 GMT
ADD alpine-minirootfs-3.24.4-armv7.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:33 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 18:09:07 GMT
RUN apk add --no-cache ca-certificates # buildkit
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
# Tue, 08 Dec 2026 18:09:19 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Tue, 08 Dec 2026 18:09:19 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:65a28aac190acedef9641ef1fe0a534d87761f771c07944b54d40fcab2536913`  
		Last Modified: Thu, 05 Nov 2026 18:00:41 GMT  
		Size: 3.3 MB (3267733 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:10289695f3728dc4fa620030610afadda58a284d9c6bcce864b65a00df39199c`  
		Last Modified: Tue, 08 Dec 2026 18:09:34 GMT  
		Size: 244.5 KB (244523 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9ab1b16b7ce700d88e00cf2de6e1615fb85096a45e14844432f05fdb0d32a09a`  
		Last Modified: Tue, 08 Dec 2026 18:09:36 GMT  
		Size: 69.8 MB (69819640 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a4fd62fb4c0ba2eb30869ec27a76e36237dc73034aada8fc8727c81c7f739867`  
		Last Modified: Tue, 08 Dec 2026 18:09:34 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:1-alpine3.24` - unknown; unknown

```console
$ docker pull golang@sha256:d7cb750a4be47b1c256f91a52a28373b3d692b8695f3ec4c5f2be7a0e408b6cf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **200.6 KB (200591 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:600bfa7432f874b225853c68983367cf76bef9b4f198161aa59136f735bf1d4a`

```dockerfile
```

-	Layers:
	-	`sha256:2e95532d448f41ae463a263b499c6616e3aa48cf2c247504473c620a86521bd2`  
		Last Modified: Tue, 08 Dec 2026 18:09:34 GMT  
		Size: 175.7 KB (175678 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4539e46bd7b3169f9c4a2580a79547afbf12348a879c42df35c105724f40ac8c`  
		Last Modified: Tue, 08 Dec 2026 18:09:33 GMT  
		Size: 24.9 KB (24913 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:1-alpine3.24` - linux; arm64 variant v8

```console
$ docker pull golang@sha256:10a10e1424bc9711fce7dc4ea7face6221856a3f4849ce8bd90315a987682d80
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **72.3 MB (72307138 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:13e433b675016ce79cc5215ac9400c35d912b36e77cf4672ae8e9a347f6e70a3`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:31 GMT
ADD alpine-minirootfs-3.24.4-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:31 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 18:12:05 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Tue, 08 Dec 2026 18:12:13 GMT
ENV GOLANG_VERSION=1.27.5
# Tue, 08 Dec 2026 18:12:13 GMT
ENV GOTOOLCHAIN=local
# Tue, 08 Dec 2026 18:12:13 GMT
ENV GOPATH=/go
# Tue, 08 Dec 2026 18:12:13 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 18:12:13 GMT
COPY /target/ / # buildkit
# Tue, 08 Dec 2026 18:12:16 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Tue, 08 Dec 2026 18:12:16 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:b90627b8f4292fd3cb63f0f27f0b11c37f04ba88ef3b78d4948ea0ace18c85e9`  
		Last Modified: Thu, 05 Nov 2026 18:00:38 GMT  
		Size: 4.2 MB (4190595 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bb1634f3210703098ef6447d423f3ea13420ce478ebdfb8d0d599be8425eba76`  
		Last Modified: Tue, 08 Dec 2026 18:12:30 GMT  
		Size: 246.9 KB (246935 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aaea1a0a974c5e19d53ec377804f10ddc918cd382c52d925b3e8da583dacfdb7`  
		Last Modified: Tue, 08 Dec 2026 18:12:32 GMT  
		Size: 67.9 MB (67869450 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2f25bf777b8361d69cca9936babdd347ab37219fcff301adb0cd52da100599ee`  
		Last Modified: Tue, 08 Dec 2026 18:12:30 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:1-alpine3.24` - unknown; unknown

```console
$ docker pull golang@sha256:8e46354d1ba964a942160a167f0b386df14819b27ecb149ae7fb2a271fbaa6e3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **200.7 KB (200655 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:24b7a14a24e9d74666c98262a00eaae3e8538a2fbadf6185486f88552b42d096`

```dockerfile
```

-	Layers:
	-	`sha256:cd0b6d7fc9fd438cde827bc1ba70372da49793d66c5de6510c5f4cbbb2bd8e97`  
		Last Modified: Tue, 08 Dec 2026 18:12:30 GMT  
		Size: 175.7 KB (175714 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2e73f2b7a4f8a6673083d290fae25794ad995777a1ba1aee064adfa115d2c0d6`  
		Last Modified: Tue, 08 Dec 2026 18:12:30 GMT  
		Size: 24.9 KB (24941 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:1-alpine3.24` - linux; 386

```console
$ docker pull golang@sha256:bb1e4e5d48f66584ff98894dd0427f5ecd611125ba69df72ab52eb4780124d08
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **73.4 MB (73422209 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:88bac0bb9bae30662c1421b36619d774bb16b4043229b712b23343356ac4fd88`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:36 GMT
ADD alpine-minirootfs-3.24.4-x86.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:36 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 18:08:54 GMT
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
	-	`sha256:06411751d8457a2918efa7465118355ef368f933fb66e52d872db258f1e92e7e`  
		Last Modified: Thu, 05 Nov 2026 18:00:44 GMT  
		Size: 3.7 MB (3680361 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:56fd8a8906214a20e4080387845bc2239e297037b162986edd6155e4e210ac2b`  
		Last Modified: Tue, 08 Dec 2026 18:09:18 GMT  
		Size: 245.0 KB (245007 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:06608488adf0d2ad22b17ec59193ec09c2f72243b85395b530164b75dfd050a8`  
		Last Modified: Tue, 08 Dec 2026 18:09:17 GMT  
		Size: 69.5 MB (69496684 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ada7a6631888356b207e224af716cb0bbe79f0144dc9d2b27df7c3303ab0525c`  
		Last Modified: Tue, 08 Dec 2026 18:09:16 GMT  
		Size: 125.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:1-alpine3.24` - unknown; unknown

```console
$ docker pull golang@sha256:27c003b97920bfd3a166328843599e1fd7c235e916d96cb28150e603197321d8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **201.0 KB (201038 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:42d4e55479a0b2692124216c6469985676664c13e32256e378495f58a3f486b9`

```dockerfile
```

-	Layers:
	-	`sha256:ee4ba5db0b1945ef830e8ed546cbf5d8d8c59e26a40cf84ac50fc35d52d9c32b`  
		Last Modified: Tue, 08 Dec 2026 18:09:18 GMT  
		Size: 176.3 KB (176267 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:77ace74317c427ec55337ebe68baeb1756bb4b311c4b74a069c3a372a5c8a20c`  
		Last Modified: Tue, 08 Dec 2026 18:09:18 GMT  
		Size: 24.8 KB (24771 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:1-alpine3.24` - linux; ppc64le

```console
$ docker pull golang@sha256:a3fcc2f5ae3ce061a4d713b52c9aa4b2820e051a61de51caf866beaa5f37c71b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **72.7 MB (72714481 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1b5faa13ca47e4bb2ae48ef9ddad9f4220cfbee408c5848e166ada26fbe55d14`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Thu, 05 Nov 2026 20:43:48 GMT
ADD alpine-minirootfs-3.24.4-ppc64le.tar.gz / # buildkit
# Thu, 05 Nov 2026 20:43:48 GMT
CMD ["/bin/sh"]
# Tue, 01 Dec 2026 18:39:04 GMT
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
	-	`sha256:63173c91ecfa1a1b450c7163702444fba0c00b8e569a0f194cae56e03a995608`  
		Last Modified: Thu, 05 Nov 2026 20:43:59 GMT  
		Size: 3.8 MB (3821920 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:115ec285a491637d1e31a044146b4815850167bed11e44813862e84e897cd31d`  
		Last Modified: Tue, 01 Dec 2026 18:39:32 GMT  
		Size: 247.4 KB (247366 bytes)  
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

### `golang:1-alpine3.24` - unknown; unknown

```console
$ docker pull golang@sha256:976efd02389f213a253710247c5dfca20aee81ea666c64e2aaf7211a4571ff3c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **200.4 KB (200388 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6f21202e9fd92dd7826558d11edcc468693b6a3a6bc3872d6db1e6aa9d9086d3`

```dockerfile
```

-	Layers:
	-	`sha256:f2967615c025c016a4656c710e231e8e90e5e1b3311a5efdf1bb671bf067fe45`  
		Last Modified: Tue, 08 Dec 2026 18:31:15 GMT  
		Size: 175.7 KB (175707 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:79f45e097507d9b79f92a023d57d443425e689ea0852277d68363a4aa8a25f83`  
		Last Modified: Tue, 08 Dec 2026 18:31:15 GMT  
		Size: 24.7 KB (24681 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:1-alpine3.24` - linux; riscv64

```console
$ docker pull golang@sha256:7dd855a1c9410bd52251de2de4c457d417872736cfc798107607644140d27890
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **73.2 MB (73157914 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:697d5d68c4fc5bcc2737889ab528ce704d02aa291128f1fb48fc9834a2e5de4a`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Sun, 08 Nov 2026 12:33:46 GMT
ADD alpine-minirootfs-3.24.4-riscv64.tar.gz / # buildkit
# Sun, 08 Nov 2026 12:33:46 GMT
CMD ["/bin/sh"]
# Sat, 28 Nov 2026 16:26:37 GMT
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
# Fri, 11 Dec 2026 07:28:32 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Fri, 11 Dec 2026 07:28:32 GMT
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
	-	`sha256:17d21ab89b72fa31374e50d4101138108c3c772f7a630663d0cd8f49615d135e`  
		Last Modified: Fri, 11 Dec 2026 07:23:28 GMT  
		Size: 69.3 MB (69332267 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6c23ffbd22b9ab090732acf726906571a11cba61552932132f4ca3b81621c599`  
		Last Modified: Fri, 11 Dec 2026 07:29:44 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:1-alpine3.24` - unknown; unknown

```console
$ docker pull golang@sha256:5372a5369a5314e77d911dc1b0b1aa388e77e5ea623e6e26ca5cc39eced23723
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **200.6 KB (200558 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d87c460ed2d9350cb1fbb1fe17d1335842ccde12a403f5a0321b20d3f26e5517`

```dockerfile
```

-	Layers:
	-	`sha256:fdc560901da283c197ff887c2153557cb220fe297f7311b9c155731ef8d0ff44`  
		Last Modified: Fri, 11 Dec 2026 07:29:44 GMT  
		Size: 175.7 KB (175703 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:59d5ad16d0882fed998a3acfed35695d038905fc71b8745550a5e48d9ae2bf08`  
		Last Modified: Fri, 11 Dec 2026 07:29:44 GMT  
		Size: 24.9 KB (24855 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:1-alpine3.24` - linux; s390x

```console
$ docker pull golang@sha256:073e462be05b58e192e8d1f97cf8cffc6851610a5d2d3be04ce0cc85c8bdc7d6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **74.4 MB (74416269 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:099391a17cea7c25f94425f6f05f27dac947c1c7661efdb2a4bb21c1d3c8d221`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Thu, 05 Nov 2026 17:59:34 GMT
ADD alpine-minirootfs-3.24.4-s390x.tar.gz / # buildkit
# Thu, 05 Nov 2026 17:59:34 GMT
CMD ["/bin/sh"]
# Tue, 01 Dec 2026 18:34:15 GMT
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
# Tue, 08 Dec 2026 18:17:17 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Tue, 08 Dec 2026 18:17:17 GMT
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
	-	`sha256:4cc8796fdfe09b0348c732265bac72778fbf489510d814857d173d8ddc025de3`  
		Last Modified: Tue, 08 Dec 2026 18:16:44 GMT  
		Size: 70.4 MB (70449860 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4908be3d1878709f298beaacdb3f68fd08a9fcf9697ffd1d20d216d799323002`  
		Last Modified: Tue, 08 Dec 2026 18:17:27 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:1-alpine3.24` - unknown; unknown

```console
$ docker pull golang@sha256:597e0f14c35cb488f838444ca7c2f2534421dcdf57b28cf6f645c3a771885fd6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **201.0 KB (200960 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d5e6aaf85ebde0e5ab25218d04bd297f79f1fe448a6a30e1c616364408fc02ca`

```dockerfile
```

-	Layers:
	-	`sha256:b0911b5aa8c4076dc6bcbcac4ebb8bdd7325701cd4a3339d5e67d4692995c46e`  
		Last Modified: Tue, 08 Dec 2026 18:17:27 GMT  
		Size: 176.2 KB (176153 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:56fe6e5473b13ff881a025cdab296c7232230d22b95e70fa4456b567c6bbd19e`  
		Last Modified: Tue, 08 Dec 2026 18:17:27 GMT  
		Size: 24.8 KB (24807 bytes)  
		MIME: application/vnd.in-toto+json
