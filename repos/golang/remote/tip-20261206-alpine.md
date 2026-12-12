## `golang:tip-20261206-alpine`

```console
$ docker pull golang@sha256:54a6b98b6bec8c25b8fb101202892a549561628684cb8584255244b3114581ac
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

### `golang:tip-20261206-alpine` - linux; amd64

```console
$ docker pull golang@sha256:dc8d4d975fb91a8373e652f5c0d2dc8137d13b15d86e3ea295bae84501ae1d0d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **113.7 MB (113693082 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2afd794e18ff58445d48ab206cfb06758ead68206064618197787c282cbe05d5`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Fri, 04 Dec 2026 01:25:37 GMT
ADD alpine-minirootfs-3.25.0-x86_64.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:25:37 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 18:22:06 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Tue, 08 Dec 2026 18:23:26 GMT
ENV GOTOOLCHAIN=local
# Tue, 08 Dec 2026 18:23:26 GMT
ENV GOPATH=/go
# Tue, 08 Dec 2026 18:23:26 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 18:23:26 GMT
COPY /target/ / # buildkit
# Tue, 08 Dec 2026 18:23:29 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Tue, 08 Dec 2026 18:23:29 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:916b0eb93fdee80c2fba4dbe91e5d1bec47c7d8424a3a15ad7f7526b3032a30b`  
		Last Modified: Fri, 04 Dec 2026 01:25:41 GMT  
		Size: 3.9 MB (3870084 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5679668f793d72d372e5e135067b5703fd5e00c64664c3fab19a90d5a1d2d51a`  
		Last Modified: Tue, 08 Dec 2026 18:23:44 GMT  
		Size: 244.5 KB (244459 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3e502abc33173d628bbf8c2a0616b0e31eb64ee22c0fafd67e6de7a14a2f96d7`  
		Last Modified: Tue, 08 Dec 2026 18:23:47 GMT  
		Size: 109.6 MB (109578381 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9369885c0ce56ce50ee3fb9f5883b17f0008d085fe98e8e2f8814ebbcf380e73`  
		Last Modified: Tue, 08 Dec 2026 18:23:44 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-20261206-alpine` - unknown; unknown

```console
$ docker pull golang@sha256:2e43a3dfec3957c820e4db4c8072eb6055c0bc3bfb33f6a236e5a11abfe0889b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **202.7 KB (202690 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:05a8eb13efcd9f51b08d94ccb96d1870389eb66a7862dbf1ab020a050dc8aa39`

```dockerfile
```

-	Layers:
	-	`sha256:1a393e5befdc2ee576792554d8b5dee22f03fcf42f0e1744ea51c29518984a80`  
		Last Modified: Tue, 08 Dec 2026 18:23:44 GMT  
		Size: 177.6 KB (177591 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8b152b85d3bb77538d7967e0b28f977f1def814e0e01cdf66a078e4a7ceafb88`  
		Last Modified: Tue, 08 Dec 2026 18:23:44 GMT  
		Size: 25.1 KB (25099 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-20261206-alpine` - linux; arm variant v6

```console
$ docker pull golang@sha256:9302a9973143896e5cd5dc5efeb2a7f0fda6e3b4b4f9688060b3254f2676f759
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **109.5 MB (109489209 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6493a48802a5c85cf89019db64c0299137d4aa66247de4e139324a5fb7f0a6cb`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Fri, 04 Dec 2026 01:22:38 GMT
ADD alpine-minirootfs-3.25.0-armhf.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:22:38 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 18:22:46 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Tue, 08 Dec 2026 18:24:32 GMT
ENV GOTOOLCHAIN=local
# Tue, 08 Dec 2026 18:24:32 GMT
ENV GOPATH=/go
# Tue, 08 Dec 2026 18:24:32 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 18:24:32 GMT
COPY /target/ / # buildkit
# Tue, 08 Dec 2026 18:24:38 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Tue, 08 Dec 2026 18:24:38 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:7826fd8f57d624bd9b2c5e0fc03978dd2a7b652f7faa676b6e31f9c9e5e50bc8`  
		Last Modified: Fri, 04 Dec 2026 01:22:42 GMT  
		Size: 3.6 MB (3578204 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a4e67a94b58b6e2d13a94c4306d76ab5c8b49e0ae180d465989073220ce09346`  
		Last Modified: Tue, 08 Dec 2026 18:24:52 GMT  
		Size: 245.6 KB (245586 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e0279732fc713324da51714a34dc0e47178da6d63b5513c1949740b1b0cb1929`  
		Last Modified: Tue, 08 Dec 2026 18:24:54 GMT  
		Size: 105.7 MB (105665261 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c41ced0c3c80660b31b2096adefaeb4d411c80ffd0fc63897575cbecc0116bd2`  
		Last Modified: Tue, 08 Dec 2026 18:24:51 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-20261206-alpine` - unknown; unknown

```console
$ docker pull golang@sha256:c69e6b5a60b518aa220789a768f4669d82b60bae6f10491a6d2b50497a058f45
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **25.0 KB (25010 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d6d62fef87e8114e2d423c06b31b8e6c633146783a17dd7f5657f8978327c4de`

```dockerfile
```

-	Layers:
	-	`sha256:dcfd54523c181a437e144beba072153595ac041cfc811aeeee5d656ef176dc45`  
		Last Modified: Tue, 08 Dec 2026 18:24:51 GMT  
		Size: 25.0 KB (25010 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-20261206-alpine` - linux; arm variant v7

```console
$ docker pull golang@sha256:ff888ece4781ecab00607cafa2dba40af7e350b47df1931b9bbd6dbb96b271f0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **108.9 MB (108864540 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4cdfc1664b0e35fb8e544cecda005eab99eab8d1b1abef802bc97e0b14d00c45`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Fri, 04 Dec 2026 01:22:24 GMT
ADD alpine-minirootfs-3.25.0-armv7.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:22:24 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 18:24:23 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Tue, 08 Dec 2026 18:26:04 GMT
ENV GOTOOLCHAIN=local
# Tue, 08 Dec 2026 18:26:04 GMT
ENV GOPATH=/go
# Tue, 08 Dec 2026 18:26:04 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 18:26:04 GMT
COPY /target/ / # buildkit
# Tue, 08 Dec 2026 18:26:07 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Tue, 08 Dec 2026 18:26:07 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:b03a6a637b37a567a0d97c6b3fed751c70b3c6dc182c96db1d99698bafa93463`  
		Last Modified: Fri, 04 Dec 2026 01:22:30 GMT  
		Size: 3.3 MB (3285517 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d1c629f3bd84563b9944008fdfa767c74bae79ff5475ce398defac219f80b708`  
		Last Modified: Tue, 08 Dec 2026 18:26:23 GMT  
		Size: 244.5 KB (244527 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:82eb6dc378be74fb3ee31838745f6c9effc3c6ff851a9dc75b0cfba0b5e38ed3`  
		Last Modified: Tue, 08 Dec 2026 18:25:13 GMT  
		Size: 105.3 MB (105334338 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5ac5d88e0a5420b6ea7fe801c4cc63932fb0d86a991a85f7588a7a90e446c3d7`  
		Last Modified: Tue, 08 Dec 2026 18:26:23 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-20261206-alpine` - unknown; unknown

```console
$ docker pull golang@sha256:7eaeafb1ef4897eb2c97e8e29829c7fcb80e52dd06b3dae30565872b71add138
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **202.2 KB (202186 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d3bd64a0253fb656e2bf057c3bbb56cf2a740572c64b5d9d667404b97f198900`

```dockerfile
```

-	Layers:
	-	`sha256:e3cc395dc1a65bddb0650c63c3370b7ebfdb872fe3e42324c843cd212fea184b`  
		Last Modified: Tue, 08 Dec 2026 18:26:23 GMT  
		Size: 177.0 KB (176959 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b7fc842339bcd4b2f9e38f0112f61a84e74b762aaf6d8da4e03640c1ddbf580f`  
		Last Modified: Tue, 08 Dec 2026 18:26:23 GMT  
		Size: 25.2 KB (25227 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-20261206-alpine` - linux; arm64 variant v8

```console
$ docker pull golang@sha256:0be73c480d432342221f413fc59b346d39b06c719de75d95e11c7f2b3c29f21b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **108.3 MB (108310441 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e9fcb0baf0a3a07ba0c5e1126fa230d3706f96a5a29ae71b7563e74a1d0aa255`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Fri, 04 Dec 2026 01:26:11 GMT
ADD alpine-minirootfs-3.25.0-aarch64.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:26:11 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 18:24:39 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Tue, 08 Dec 2026 18:25:54 GMT
ENV GOTOOLCHAIN=local
# Tue, 08 Dec 2026 18:25:54 GMT
ENV GOPATH=/go
# Tue, 08 Dec 2026 18:25:54 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 18:25:54 GMT
COPY /target/ / # buildkit
# Tue, 08 Dec 2026 18:25:57 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Tue, 08 Dec 2026 18:25:57 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:9da433b04da59ef99c04cb4adb18de4b272fa6f5116efa4eb779876d95e50f39`  
		Last Modified: Fri, 04 Dec 2026 01:26:16 GMT  
		Size: 4.2 MB (4205320 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a5731ef94fc57bce31a986bc429f66c448c26c800f7fb9830d5e714be3351ea3`  
		Last Modified: Tue, 08 Dec 2026 18:26:13 GMT  
		Size: 247.0 KB (246955 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c7d7e95d5f7c69b145d1ad48ec4385e5c7c407e1e0ffa277715804db8ad9b897`  
		Last Modified: Tue, 08 Dec 2026 18:26:16 GMT  
		Size: 103.9 MB (103858008 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:62761e16a06a7979976f0c47854537db39600974d634d1a5f01b59ff31309979`  
		Last Modified: Tue, 08 Dec 2026 18:26:13 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-20261206-alpine` - unknown; unknown

```console
$ docker pull golang@sha256:57da14bbf4d1ab5f8a9824730dc41878b2ed6f75b1411b767d382151fe6ba27f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **202.3 KB (202256 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2c2728155d7d73160802df170f2c8904bc2de69bc28691b2d719810391a2926c`

```dockerfile
```

-	Layers:
	-	`sha256:6c3fae6a416b1375fde5abd016f4d4f61b109db57a980bab43d9b9d4a2f8e092`  
		Last Modified: Tue, 08 Dec 2026 18:26:13 GMT  
		Size: 177.0 KB (176997 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4a70902f9bfc189655a095519559f9fc7a26855fc6c6e1c34f0cfc7b2e65aebd`  
		Last Modified: Tue, 08 Dec 2026 18:26:13 GMT  
		Size: 25.3 KB (25259 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-20261206-alpine` - linux; 386

```console
$ docker pull golang@sha256:169b155bb3bf4373da9620896438d165dc4b7bf2d60d7f96372be1f69f7a6577
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **111.3 MB (111252733 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ac4431fe1d1969b35389eadcc4a10ca7b35de673de65fdc2182d1b58178dd28b`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Fri, 04 Dec 2026 01:22:23 GMT
ADD alpine-minirootfs-3.25.0-x86.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:22:23 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 18:23:43 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Tue, 08 Dec 2026 18:25:20 GMT
ENV GOTOOLCHAIN=local
# Tue, 08 Dec 2026 18:25:20 GMT
ENV GOPATH=/go
# Tue, 08 Dec 2026 18:25:20 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 18:25:20 GMT
COPY /target/ / # buildkit
# Tue, 08 Dec 2026 18:25:23 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Tue, 08 Dec 2026 18:25:23 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:087fcfd3da7821e5b3b14d6b59db37bd9ab9b54f578dedce1b58bdcd98c5b158`  
		Last Modified: Fri, 04 Dec 2026 01:22:28 GMT  
		Size: 3.7 MB (3693956 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0da0629cdd158d0b2715a3c9100baf2b3900108c456760b1447cf7f6eabb9b15`  
		Last Modified: Tue, 08 Dec 2026 18:25:38 GMT  
		Size: 245.0 KB (245004 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3e498f448ba586635732ffd10c458b228a762814dbf5b74186b524f45bc53ea9`  
		Last Modified: Tue, 08 Dec 2026 18:25:11 GMT  
		Size: 107.3 MB (107313615 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ccba84af0c28f31f6f01c21390a4b6acd6ee57ff05978a3e34306a8053e3aab7`  
		Last Modified: Tue, 08 Dec 2026 18:25:38 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-20261206-alpine` - unknown; unknown

```console
$ docker pull golang@sha256:5d9bb23ccae825727f77b4effb23091458524ad1e83d9b154b9e607e8648c1aa
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **202.6 KB (202604 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:566584c4595c0e94934652a3aa0881982541e5666fb0ae7c35a2848fe1fc85b4`

```dockerfile
```

-	Layers:
	-	`sha256:bc8c60487c8c608fb3ddf4d4afdaa759da543de4d04ccc6b24d9b40e40115d0c`  
		Last Modified: Tue, 08 Dec 2026 18:25:38 GMT  
		Size: 177.5 KB (177548 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e14bdd176374818caa1f945adf50495b337d88615e698ce573e226941c6e7a0e`  
		Last Modified: Tue, 08 Dec 2026 18:25:38 GMT  
		Size: 25.1 KB (25056 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-20261206-alpine` - linux; ppc64le

```console
$ docker pull golang@sha256:fca364066b65dda4e5cdf71bfcf5c80b274082c0200c3097b77f6cb777ff9cd1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **110.0 MB (109989243 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b2fe2db64b26ad5b074ab037a839163d157cdc3113be323b55c69871bf37f589`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Fri, 04 Dec 2026 01:46:28 GMT
ADD alpine-minirootfs-3.25.0-ppc64le.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:46:28 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 18:30:42 GMT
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
	-	`sha256:27566861a3922d00c54c643ab0ecde690b5e51cfc5481300eed1d56fdbc4a6d9`  
		Last Modified: Fri, 04 Dec 2026 01:46:40 GMT  
		Size: 3.8 MB (3837217 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5674abfe7def01239d68359c6b03e14f84502290df85b8257cd788d05b9ace2f`  
		Last Modified: Tue, 08 Dec 2026 18:31:15 GMT  
		Size: 247.4 KB (247367 bytes)  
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

### `golang:tip-20261206-alpine` - unknown; unknown

```console
$ docker pull golang@sha256:993e7e10c076c3767e1f5414c58a4b1d8fa8d3ad8ba8c6cb3ce55e00b25eafff
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **202.0 KB (201974 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8c105bff39415bc8b456544c3e0278494883b1c96bb9e1d24424b98658b5f93e`

```dockerfile
```

-	Layers:
	-	`sha256:044a6f0f0445932e6b080982320240b7139cbe011acadd9f5ddadd4de3d99573`  
		Last Modified: Tue, 08 Dec 2026 18:47:01 GMT  
		Size: 177.0 KB (176992 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2ad95f8e22d25c5b5c415df1ad5b3cd1300512ea808d536262f1387989888302`  
		Last Modified: Tue, 08 Dec 2026 18:47:01 GMT  
		Size: 25.0 KB (24982 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-20261206-alpine` - linux; riscv64

```console
$ docker pull golang@sha256:427adbd967a4576cfe69be7990babe2d3d576f994b3bdc0ebe543bf871756e61
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **109.6 MB (109643543 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7149b4e64036379c1843d3a7296526835bc14b6ca7f0721767daa8f234e04096`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Fri, 04 Dec 2026 03:17:46 GMT
ADD alpine-minirootfs-3.25.0-riscv64.tar.gz / # buildkit
# Fri, 04 Dec 2026 03:17:46 GMT
CMD ["/bin/sh"]
# Fri, 11 Dec 2026 07:24:11 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Sat, 12 Dec 2026 18:16:47 GMT
ENV GOTOOLCHAIN=local
# Sat, 12 Dec 2026 18:16:47 GMT
ENV GOPATH=/go
# Sat, 12 Dec 2026 18:16:47 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 12 Dec 2026 18:16:47 GMT
COPY /target/ / # buildkit
# Sat, 12 Dec 2026 18:57:49 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Sat, 12 Dec 2026 18:57:49 GMT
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
	-	`sha256:d54f94c67e9c8336b12b530d18b88424540ac68a088ead843e7525ef33425191`  
		Last Modified: Sat, 12 Dec 2026 18:24:19 GMT  
		Size: 105.8 MB (105802504 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:05da1d17577745baba8a40c98915fbe4b88fcccde12e9854157980d4b358ebc7`  
		Last Modified: Sat, 12 Dec 2026 18:59:14 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-20261206-alpine` - unknown; unknown

```console
$ docker pull golang@sha256:77d91adcb9479608c8d58d4fe79a2a20a7c060643e322af7b95c5c0ef3344e9d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **202.1 KB (202145 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dbc8c080a8d354fc844306cfefe7011ccff8c07abe0a5c6ae257e4f4194bf0ba`

```dockerfile
```

-	Layers:
	-	`sha256:623f21146ebc37dff8b508a44bcc60af057bf691e2bb0d2209fae2e4e2f73353`  
		Last Modified: Sat, 12 Dec 2026 18:59:14 GMT  
		Size: 177.0 KB (176988 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:15e406c437b9789eb8b30a27b4d5c16a52214eebb980ed0032a3fcf61e797ad5`  
		Last Modified: Sat, 12 Dec 2026 18:59:14 GMT  
		Size: 25.2 KB (25157 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-20261206-alpine` - linux; s390x

```console
$ docker pull golang@sha256:7231e419a57638c8d300ec0f2d99d78fbb29680f855f6ed7bcd0b8c81c70d2bd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **112.2 MB (112226881 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2758320546618725ddffa51aa2f1a5ca6c15eb35d17846a106ed002e2c27e11e`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Fri, 04 Dec 2026 02:02:01 GMT
ADD alpine-minirootfs-3.25.0-s390x.tar.gz / # buildkit
# Fri, 04 Dec 2026 02:02:01 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 18:16:49 GMT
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
	-	`sha256:678dd8ae712dc370f8fc08deb563042dd55cacf36703086c9c76cd928e23b4f2`  
		Last Modified: Fri, 04 Dec 2026 02:02:55 GMT  
		Size: 3.7 MB (3729409 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1d52c56ba6e3648194c95beb736ba36a8cf11c92e1923b5ae2d6a030a9a8d5a6`  
		Last Modified: Tue, 08 Dec 2026 18:17:11 GMT  
		Size: 245.6 KB (245580 bytes)  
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

### `golang:tip-20261206-alpine` - unknown; unknown

```console
$ docker pull golang@sha256:1daa91fd194d304ea2b3797a4e05dab8c347f0b88bec88fc08af5ceacfb57226
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **202.0 KB (202039 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:df2072ae6c93337bf33a2a3ce9218aeda01297d6991080a43e924fae8a328188`

```dockerfile
```

-	Layers:
	-	`sha256:963ad77e2daa597318a4d124e120d736ae9bde2b820eca84db49f39c4ac497c5`  
		Last Modified: Tue, 08 Dec 2026 18:25:03 GMT  
		Size: 176.9 KB (176940 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:43297d79f5aa00bac900b05226a6a06e9008420de2d8eb6d349bc5eb57bf4074`  
		Last Modified: Tue, 08 Dec 2026 18:25:03 GMT  
		Size: 25.1 KB (25099 bytes)  
		MIME: application/vnd.in-toto+json
