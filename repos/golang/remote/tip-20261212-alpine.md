## `golang:tip-20261212-alpine`

```console
$ docker pull golang@sha256:4ab4ce26bfd4210b7a139eb340a569727d49728649e65f4a83a582337aebf238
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

### `golang:tip-20261212-alpine` - linux; amd64

```console
$ docker pull golang@sha256:d47ca1ee9aa8c612c1dcedda7987811096a060b08ee30452d2b80375df82d8b5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **114.9 MB (114877437 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2a6c6afd7a500b5e7430a729b29df958efc7d65059bf4adb724c48396ba47053`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Fri, 04 Dec 2026 01:25:37 GMT
ADD alpine-minirootfs-3.25.0-x86_64.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:25:37 GMT
CMD ["/bin/sh"]
# Mon, 14 Dec 2026 21:43:37 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Mon, 14 Dec 2026 21:44:55 GMT
ENV GOTOOLCHAIN=local
# Mon, 14 Dec 2026 21:44:55 GMT
ENV GOPATH=/go
# Mon, 14 Dec 2026 21:44:55 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 14 Dec 2026 21:44:55 GMT
COPY /target/ / # buildkit
# Mon, 14 Dec 2026 21:44:58 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Mon, 14 Dec 2026 21:44:58 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:916b0eb93fdee80c2fba4dbe91e5d1bec47c7d8424a3a15ad7f7526b3032a30b`  
		Last Modified: Fri, 04 Dec 2026 01:25:41 GMT  
		Size: 3.9 MB (3870084 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d6acc86d31598848970ce9e92774661f56e5e24fe66b035a32a8751e14f9d3c8`  
		Last Modified: Mon, 14 Dec 2026 21:45:13 GMT  
		Size: 244.5 KB (244468 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ef7da820a8c4969b9aa4da360a6ec5c841d429a7f3d1f627f3a65b53cc77d69c`  
		Last Modified: Mon, 14 Dec 2026 21:45:15 GMT  
		Size: 110.8 MB (110762727 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1fc5eb881b517ad46d75c84b052d56e3ec87fa8ed98b3498d09745784ca719c6`  
		Last Modified: Mon, 14 Dec 2026 21:45:13 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-20261212-alpine` - unknown; unknown

```console
$ docker pull golang@sha256:5edbbd00588cb5f5f21dcab65edb5332c48368ac014de6b2963c557d0f779d2d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **202.7 KB (202690 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fb678480af6980cb95f304927475771364e5953295449f1d45ca4143536cb204`

```dockerfile
```

-	Layers:
	-	`sha256:e25bf97ea7797287da5cb69117754d9e11379c766cc04c13f6abb3f0ddfaef75`  
		Last Modified: Mon, 14 Dec 2026 21:45:13 GMT  
		Size: 177.6 KB (177591 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:abe3a964a3732ca869708557a62a7a776e5bbc45eb38e2890bb64b23860764ea`  
		Last Modified: Mon, 14 Dec 2026 21:45:13 GMT  
		Size: 25.1 KB (25099 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-20261212-alpine` - linux; arm variant v6

```console
$ docker pull golang@sha256:8de1c2953ef0d31c3d7e6b9f49bf985277c64195f174d2a3a230758693d5dd9b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **110.6 MB (110599012 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ffcbfe480552257f8a00ea35be310f9b284b3059d98207533cfa0f636ec1d0f4`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Fri, 04 Dec 2026 01:22:38 GMT
ADD alpine-minirootfs-3.25.0-armhf.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:22:38 GMT
CMD ["/bin/sh"]
# Mon, 14 Dec 2026 21:37:00 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Mon, 14 Dec 2026 21:38:43 GMT
ENV GOTOOLCHAIN=local
# Mon, 14 Dec 2026 21:38:43 GMT
ENV GOPATH=/go
# Mon, 14 Dec 2026 21:38:43 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 14 Dec 2026 21:38:43 GMT
COPY /target/ / # buildkit
# Mon, 14 Dec 2026 21:38:46 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Mon, 14 Dec 2026 21:38:46 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:7826fd8f57d624bd9b2c5e0fc03978dd2a7b652f7faa676b6e31f9c9e5e50bc8`  
		Last Modified: Fri, 04 Dec 2026 01:22:42 GMT  
		Size: 3.6 MB (3578204 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f19ad7a7c1649a72fd556b52325371f3a97b1b3ef2efa5f06b5abf3780d51ee7`  
		Last Modified: Mon, 14 Dec 2026 21:38:59 GMT  
		Size: 245.6 KB (245585 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c18b50737735f6fd94bda42b47e638260c5f9c648d35420ba7c68b11f64e6ca0`  
		Last Modified: Mon, 14 Dec 2026 21:39:02 GMT  
		Size: 106.8 MB (106775065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5465ffb0db326ed3d9f114baaaee48182a84c5ae014b587a3688824bc4b99a64`  
		Last Modified: Mon, 14 Dec 2026 21:38:59 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-20261212-alpine` - unknown; unknown

```console
$ docker pull golang@sha256:5dc3e8ee651ab6643db1bbb2238a448b97d415af8141a6ead138ec99333012eb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **25.0 KB (25011 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d101e5d3535a7906adf27219de0566fa80d2bd3800eef2d77445c9f16f33dfeb`

```dockerfile
```

-	Layers:
	-	`sha256:b1b8d3d0183874d55d731395abf0bd0e5f4a05abf33eadd5bde17a7df3e9b116`  
		Last Modified: Mon, 14 Dec 2026 21:38:59 GMT  
		Size: 25.0 KB (25011 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-20261212-alpine` - linux; arm variant v7

```console
$ docker pull golang@sha256:d600e0877c2644316cfda363201868917fac8c3a00bd0584e57ac329a4af018b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **110.0 MB (109959770 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c6de59c4798833fb56ca45a325a440b60ff410577e6d5fd88078d713c1569312`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Fri, 04 Dec 2026 01:22:24 GMT
ADD alpine-minirootfs-3.25.0-armv7.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:22:24 GMT
CMD ["/bin/sh"]
# Mon, 14 Dec 2026 21:40:58 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Mon, 14 Dec 2026 21:42:40 GMT
ENV GOTOOLCHAIN=local
# Mon, 14 Dec 2026 21:42:40 GMT
ENV GOPATH=/go
# Mon, 14 Dec 2026 21:42:40 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 14 Dec 2026 21:42:40 GMT
COPY /target/ / # buildkit
# Mon, 14 Dec 2026 21:42:44 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Mon, 14 Dec 2026 21:42:44 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:b03a6a637b37a567a0d97c6b3fed751c70b3c6dc182c96db1d99698bafa93463`  
		Last Modified: Fri, 04 Dec 2026 01:22:30 GMT  
		Size: 3.3 MB (3285517 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:84da47bc3f198ffaa33edba6fdf126e80254da9ad12e1a450d334ef173e96bc8`  
		Last Modified: Mon, 14 Dec 2026 21:43:00 GMT  
		Size: 244.5 KB (244533 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:20cbf3ae4de849389f650b7bee100389529ca543bce788608b500a5588a0b334`  
		Last Modified: Mon, 14 Dec 2026 21:41:46 GMT  
		Size: 106.4 MB (106429562 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:144459e38cfaf09e71660456e73f696b9a1ac3c11fe12aa4928d4d2b6ef2297e`  
		Last Modified: Mon, 14 Dec 2026 21:43:00 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-20261212-alpine` - unknown; unknown

```console
$ docker pull golang@sha256:5bf97f570b05c3ead29ffac90a5f883cc951044885a69a2cd1981ffcac581b53
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **202.2 KB (202186 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:378a6f31d33fbd075ec4c970a8a8027a8c66059eeeedc35545c066b563fb5537`

```dockerfile
```

-	Layers:
	-	`sha256:669ae74d493db1830493dc3ab3b74098d817c7388f2ef3f7a080123499df5900`  
		Last Modified: Mon, 14 Dec 2026 21:43:00 GMT  
		Size: 177.0 KB (176959 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b50bc3461c1c0831f565e5bbe787931b24fd41c7454086cd6314ce982eda4cf4`  
		Last Modified: Mon, 14 Dec 2026 21:43:00 GMT  
		Size: 25.2 KB (25227 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-20261212-alpine` - linux; arm64 variant v8

```console
$ docker pull golang@sha256:137c79f4264dd2568d7066203c45fcb981e0876a6c6477e89aa42f79096ec917
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **109.3 MB (109334635 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ca0fe2ab6f2270b1c38c0466fa04c42847106ca16d6de74dcb8c09a0ff4f43d3`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Fri, 04 Dec 2026 01:26:11 GMT
ADD alpine-minirootfs-3.25.0-aarch64.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:26:11 GMT
CMD ["/bin/sh"]
# Mon, 14 Dec 2026 21:43:49 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Mon, 14 Dec 2026 21:44:58 GMT
ENV GOTOOLCHAIN=local
# Mon, 14 Dec 2026 21:44:58 GMT
ENV GOPATH=/go
# Mon, 14 Dec 2026 21:44:58 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 14 Dec 2026 21:44:58 GMT
COPY /target/ / # buildkit
# Mon, 14 Dec 2026 21:45:01 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Mon, 14 Dec 2026 21:45:01 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:9da433b04da59ef99c04cb4adb18de4b272fa6f5116efa4eb779876d95e50f39`  
		Last Modified: Fri, 04 Dec 2026 01:26:16 GMT  
		Size: 4.2 MB (4205320 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:be75ac0a0ae79ce487ad8cbbfd119bcb578cd4e55a538762010478ec04d5f2f0`  
		Last Modified: Mon, 14 Dec 2026 21:45:17 GMT  
		Size: 247.0 KB (246963 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:23afecfa939275c24c6c0978c088515e7e38c82e1f8a4367b41866de4eeab84b`  
		Last Modified: Mon, 14 Dec 2026 21:44:36 GMT  
		Size: 104.9 MB (104882195 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e48d47266e11a0270aa4d7496f230645a1d2b23aa4fca963602680ccb4764d1a`  
		Last Modified: Mon, 14 Dec 2026 21:45:17 GMT  
		Size: 125.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-20261212-alpine` - unknown; unknown

```console
$ docker pull golang@sha256:fd4b44b562b5fe6cbb14ea212c4df16aa7c1ea699282e71c20db6b5a0d12dfff
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **202.3 KB (202254 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:06c05e3beacbcd5268ab4a151d28c42e738a7a9b505a7ebe080060c96a74c628`

```dockerfile
```

-	Layers:
	-	`sha256:019acfb0d0892aa85591e88e28b1cf34f247b2ab654095215295f48086bb240c`  
		Last Modified: Mon, 14 Dec 2026 21:45:17 GMT  
		Size: 177.0 KB (176997 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:dbb03249d632bc7c923e719b232832f9455ff636a091db5b02b9eed356f6266e`  
		Last Modified: Mon, 14 Dec 2026 21:45:17 GMT  
		Size: 25.3 KB (25257 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-20261212-alpine` - linux; 386

```console
$ docker pull golang@sha256:290ce432801603927e5a10c9c4ef51843d2edb10398283ab6d55309996083b20
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **112.4 MB (112421255 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d4f1bd69d64728be74e3aac87121228dac209b79b70e50c0098125c2dec97c44`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Wed, 16 Dec 2026 01:12:37 GMT
ADD alpine-minirootfs-3.25.1-x86.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:12:37 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:14:01 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Wed, 16 Dec 2026 02:15:43 GMT
ENV GOTOOLCHAIN=local
# Wed, 16 Dec 2026 02:15:43 GMT
ENV GOPATH=/go
# Wed, 16 Dec 2026 02:15:43 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 02:15:43 GMT
COPY /target/ / # buildkit
# Wed, 16 Dec 2026 02:15:46 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Wed, 16 Dec 2026 02:15:46 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:8d55b18cae02c445238bb1368423f924a6b74b9e8568a68f85e1f460fa651d67`  
		Last Modified: Wed, 16 Dec 2026 01:12:42 GMT  
		Size: 3.7 MB (3696229 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dfa424d98e694c03076fbc3ffd9c0b009b7c7b64a63ba25357f36ed14577c5f0`  
		Last Modified: Wed, 16 Dec 2026 02:16:01 GMT  
		Size: 245.0 KB (245016 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bb81fc3810fc67f05a8e2408a8472016e281d8c5d13f75cbd4bc6a98798e609c`  
		Last Modified: Mon, 14 Dec 2026 21:39:16 GMT  
		Size: 108.5 MB (108479853 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8cd9420358fa59ae71f992c58e960c945c61ea34ce17fc96bfe11adbab5eb75a`  
		Last Modified: Wed, 16 Dec 2026 02:16:01 GMT  
		Size: 125.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-20261212-alpine` - unknown; unknown

```console
$ docker pull golang@sha256:beb21e668a9028653bbafc2a623ca0924c1f9f1283c7df23273db03637857898
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **234.7 KB (234681 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e191b583ef32971aec458c15c2019b300599a191a93f01be4e1b1952a37e359a`

```dockerfile
```

-	Layers:
	-	`sha256:42754600e94b592c80ac176aef799d174eec89e84d7a3fc0aee48c9fb3601ce9`  
		Last Modified: Wed, 16 Dec 2026 02:16:01 GMT  
		Size: 209.6 KB (209625 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:02aef4f6656103b3d9747c29e8bfacae06c517733df9f5a7ad05e40cbaa47c95`  
		Last Modified: Wed, 16 Dec 2026 02:16:01 GMT  
		Size: 25.1 KB (25056 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-20261212-alpine` - linux; ppc64le

```console
$ docker pull golang@sha256:ad6cd90e58531f59201113d0f98265c8652bbf7cd1309bdc1cc155ea2130b1de
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **111.0 MB (111012366 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:40e240ff9225c59fdfe81c2e7f20904120c04fd06e51cc08eee0862644d8617d`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Fri, 04 Dec 2026 01:46:28 GMT
ADD alpine-minirootfs-3.25.0-ppc64le.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:46:28 GMT
CMD ["/bin/sh"]
# Mon, 14 Dec 2026 21:53:21 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Mon, 14 Dec 2026 21:52:03 GMT
ENV GOTOOLCHAIN=local
# Mon, 14 Dec 2026 21:52:03 GMT
ENV GOPATH=/go
# Mon, 14 Dec 2026 21:52:03 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 14 Dec 2026 21:52:03 GMT
COPY /target/ / # buildkit
# Mon, 14 Dec 2026 21:55:49 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Mon, 14 Dec 2026 21:55:50 GMT
WORKDIR /go
```

-	Layers:
	-	`sha256:27566861a3922d00c54c643ab0ecde690b5e51cfc5481300eed1d56fdbc4a6d9`  
		Last Modified: Fri, 04 Dec 2026 01:46:40 GMT  
		Size: 3.8 MB (3837217 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b590449841e94d87fc96a9da31583ea622d37d96e06d7a41c733613e4b9f10a6`  
		Last Modified: Mon, 14 Dec 2026 21:56:06 GMT  
		Size: 247.4 KB (247367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f06d968b1a2c8554dceb0ac8f1d333057d1f6eda8a156d5ed95a4083cc3cea77`  
		Last Modified: Mon, 14 Dec 2026 21:53:08 GMT  
		Size: 106.9 MB (106927624 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ddfce9accb6b445b60206a2b670ee686a8148e7b0f2d25adaac1c8a2438ffced`  
		Last Modified: Mon, 14 Dec 2026 21:56:06 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-20261212-alpine` - unknown; unknown

```console
$ docker pull golang@sha256:289b74021968c866d212124cf85951dc0a8741a2bcb6f3ac68bc49ea972795ce
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **202.1 KB (202149 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:506a976de458798456e2605ac775a4f156ec8f6e1c077d9cec32e4833d4bb1cf`

```dockerfile
```

-	Layers:
	-	`sha256:b5cbb6eafc5624b4281081501f97c83e6fc507f1f507ed9c2c758c7d36a11450`  
		Last Modified: Mon, 14 Dec 2026 21:56:06 GMT  
		Size: 177.0 KB (176992 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9d83e024b94ab623c98d54e766420d9e055e897fd60efa61d87bb300427ff034`  
		Last Modified: Mon, 14 Dec 2026 21:56:06 GMT  
		Size: 25.2 KB (25157 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-20261212-alpine` - linux; riscv64

```console
$ docker pull golang@sha256:87f2631ac39b1a8f056e8888755fe633cac2b8014c8f68aee8f5d724cf7b97e8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **110.8 MB (110778497 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4de7131a33d86fa3a1e52fc8598cd6293089b57e394b6b48e30e18d90d59fb32`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Fri, 04 Dec 2026 03:17:46 GMT
ADD alpine-minirootfs-3.25.0-riscv64.tar.gz / # buildkit
# Fri, 04 Dec 2026 03:17:46 GMT
CMD ["/bin/sh"]
# Fri, 11 Dec 2026 07:24:11 GMT
RUN apk add --no-cache ca-certificates # buildkit
# Tue, 15 Dec 2026 05:29:48 GMT
ENV GOTOOLCHAIN=local
# Tue, 15 Dec 2026 05:29:48 GMT
ENV GOPATH=/go
# Tue, 15 Dec 2026 05:29:48 GMT
ENV PATH=/go/bin:/usr/local/go/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 15 Dec 2026 05:29:48 GMT
COPY /target/ / # buildkit
# Tue, 15 Dec 2026 06:11:25 GMT
RUN mkdir -p "$GOPATH/src" "$GOPATH/bin" && chmod -R 1777 "$GOPATH" # buildkit
# Tue, 15 Dec 2026 06:11:26 GMT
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
	-	`sha256:5d3d2b245949c3e8481a00ae7b8ab6134798c8b086ff0dc41cd5661b75da5026`  
		Last Modified: Tue, 15 Dec 2026 05:37:28 GMT  
		Size: 106.9 MB (106937458 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b3ff9f987c29023e577f82b103dc42102cb7d01f58fe53e5fba80f97f01e19ed`  
		Last Modified: Tue, 15 Dec 2026 06:12:47 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `golang:tip-20261212-alpine` - unknown; unknown

```console
$ docker pull golang@sha256:5029c86b8c8fc715d5acc271f7f8e94964e228d287742b1eb599d44921dffa7b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **202.1 KB (202145 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:12aaa412eec2d27357c374d77327a3ce99ab61685165fdac42e7995aed27c2f9`

```dockerfile
```

-	Layers:
	-	`sha256:9d3d1f1adbdbe3e5f524fe5ccd540cf6332743de8833559d3eb09f395799562d`  
		Last Modified: Tue, 15 Dec 2026 06:12:47 GMT  
		Size: 177.0 KB (176988 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:452df3215d50f74e88b586746bf502304b110961801cb21e85d2d3ee50cf1623`  
		Last Modified: Tue, 15 Dec 2026 06:12:47 GMT  
		Size: 25.2 KB (25157 bytes)  
		MIME: application/vnd.in-toto+json

### `golang:tip-20261212-alpine` - linux; s390x

```console
$ docker pull golang@sha256:0fd31b1ec142d45f78b2306d0d6f4c3defbc594b6554d2af52430be59fcb553a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **113.4 MB (113381696 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:90bc01e0b236223512706cd2c5de0cbd13aeb5d3a4985475e849b1b329e31688`
-	Default Command: `["\/bin\/sh"]`

```dockerfile
# Fri, 04 Dec 2026 02:02:01 GMT
ADD alpine-minirootfs-3.25.0-s390x.tar.gz / # buildkit
# Fri, 04 Dec 2026 02:02:01 GMT
CMD ["/bin/sh"]
# Mon, 14 Dec 2026 21:43:24 GMT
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
	-	`sha256:678dd8ae712dc370f8fc08deb563042dd55cacf36703086c9c76cd928e23b4f2`  
		Last Modified: Fri, 04 Dec 2026 02:02:55 GMT  
		Size: 3.7 MB (3729409 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dd2d1d6fed665956da23ca2ae5a0519665268daa0a0883aa73f761335815331c`  
		Last Modified: Mon, 14 Dec 2026 21:43:48 GMT  
		Size: 245.6 KB (245582 bytes)  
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

### `golang:tip-20261212-alpine` - unknown; unknown

```console
$ docker pull golang@sha256:0f21dbeff8a254114670fb4fe93b753544ac146abbcd3da372892b7f4d7a07c4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **201.9 KB (201865 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2574e2e0e4174ded00fa52ac90c5d0922aa0808ebf086871fffc766060875fa3`

```dockerfile
```

-	Layers:
	-	`sha256:5a570cb1169cc566da3c81ab77d6c8829fabd4e128b5e259740b865bf29f498a`  
		Last Modified: Mon, 14 Dec 2026 21:43:48 GMT  
		Size: 176.9 KB (176940 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d2c6c5928f501534850ad1446ff3a11fea0aa9f7a34a890d255e9a2773ebab0c`  
		Last Modified: Mon, 14 Dec 2026 21:43:48 GMT  
		Size: 24.9 KB (24925 bytes)  
		MIME: application/vnd.in-toto+json
