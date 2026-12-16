## `traefik:langres`

```console
$ docker pull traefik@sha256:12da7194e45b607214a94bb8101b6e382a9ad9ff3366a6c5c25378480f273dad
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 12
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v6
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown
	-	linux; riscv64
	-	unknown; unknown
	-	linux; s390x
	-	unknown; unknown

### `traefik:langres` - linux; amd64

```console
$ docker pull traefik@sha256:190e2440742da71d34e907b15aa1704a9865694b3d92ee72dfd95757d40d796c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **55.5 MB (55517509 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4071f07d75edaae10f1905b8ee971c339f1b85f68e37d5330681091ff71b7bd7`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["traefik"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:48 GMT
ADD alpine-minirootfs-3.25.1-x86_64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:48 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:24:18 GMT
RUN apk --no-cache add ca-certificates tzdata # buildkit
# Wed, 16 Dec 2026 02:24:21 GMT
RUN set -ex; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		armhf) arch='armv6' ;;         armv7) arch='armv7' ;; 		aarch64) arch='arm64' ;; 		x86_64) arch='amd64' ;; 		riscv64) arch='riscv64' ;; 		s390x) arch='s390x' ;; 		ppc64le) arch='ppc64le' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget --quiet -O /tmp/traefik.tar.gz "https://github.com/traefik/traefik/releases/download/v3.7.22/traefik_v3.7.22_linux_$arch.tar.gz"; 	tar xzvf /tmp/traefik.tar.gz -C /usr/local/bin traefik; 	rm -f /tmp/traefik.tar.gz; 	chmod +x /usr/local/bin/traefik # buildkit
# Wed, 16 Dec 2026 02:24:21 GMT
COPY entrypoint.sh / # buildkit
# Wed, 16 Dec 2026 02:24:21 GMT
EXPOSE map[80/tcp:{}]
# Wed, 16 Dec 2026 02:24:21 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 16 Dec 2026 02:24:21 GMT
CMD ["traefik"]
# Wed, 16 Dec 2026 02:24:21 GMT
LABEL org.opencontainers.image.vendor=Traefik Labs org.opencontainers.image.url=https://traefik.io org.opencontainers.image.source=https://github.com/traefik/traefik org.opencontainers.image.title=Traefik org.opencontainers.image.description=A modern reverse-proxy org.opencontainers.image.version=v3.7.22 org.opencontainers.image.documentation=https://docs.traefik.io
```

-	Layers:
	-	`sha256:da0a1c98e295b19bf90c5840431e659b00b7b814a34fb0f154b38040131cf2a1`  
		Last Modified: Wed, 16 Dec 2026 01:13:55 GMT  
		Size: 3.9 MB (3873817 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:52bb1937fd40d4ae16a80ae96127d3f093ab01ca0b456496e0eca8d3aac02018`  
		Last Modified: Wed, 16 Dec 2026 02:24:39 GMT  
		Size: 412.0 KB (412032 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2e4f8dda58b6290156b19e90923440be67534c18f438bb6f0d5879e7739c5ffb`  
		Last Modified: Wed, 16 Dec 2026 02:24:40 GMT  
		Size: 51.2 MB (51231291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4119d01be6605f00650d8837d94d0c7ddaf0dada5fa06c3bce6f84ee11c7df78`  
		Last Modified: Wed, 16 Dec 2026 02:24:39 GMT  
		Size: 369.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `traefik:langres` - unknown; unknown

```console
$ docker pull traefik@sha256:c609366907b8615131ec576ea5ffea9c4d5e001e799a32ba877554d5cf20b680
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.3 MB (1254506 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7ea904cd759bfae4325ead0d75d2fef82fcb06801f2f4afc5306fc9cbe32d94b`

```dockerfile
```

-	Layers:
	-	`sha256:57e45e3fc7751a20264a2a24ed053e5d65c808623bcc506e5da4ed76e59e11b9`  
		Last Modified: Wed, 16 Dec 2026 02:24:39 GMT  
		Size: 1.2 MB (1242499 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b29495ff657538470d4e47f93fd08064c97a1f19b6155d3b90226f4516c30f91`  
		Last Modified: Wed, 16 Dec 2026 02:24:39 GMT  
		Size: 12.0 KB (12007 bytes)  
		MIME: application/vnd.in-toto+json

### `traefik:langres` - linux; arm variant v6

```console
$ docker pull traefik@sha256:a6218fd67b5fd61ae6492570fa6ffc8050d09b957d1e2639d54715bf15cfe632
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **50.9 MB (50916967 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3a7cdb409d9f2110b505cac32fdc0cf40aa59231a9426d42c80b852ab46df3c9`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["traefik"]`

```dockerfile
# Wed, 16 Dec 2026 01:15:08 GMT
ADD alpine-minirootfs-3.25.1-armhf.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:15:08 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:37:13 GMT
RUN apk --no-cache add ca-certificates tzdata # buildkit
# Wed, 16 Dec 2026 02:37:17 GMT
RUN set -ex; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		armhf) arch='armv6' ;;         armv7) arch='armv7' ;; 		aarch64) arch='arm64' ;; 		x86_64) arch='amd64' ;; 		riscv64) arch='riscv64' ;; 		s390x) arch='s390x' ;; 		ppc64le) arch='ppc64le' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget --quiet -O /tmp/traefik.tar.gz "https://github.com/traefik/traefik/releases/download/v3.7.22/traefik_v3.7.22_linux_$arch.tar.gz"; 	tar xzvf /tmp/traefik.tar.gz -C /usr/local/bin traefik; 	rm -f /tmp/traefik.tar.gz; 	chmod +x /usr/local/bin/traefik # buildkit
# Wed, 16 Dec 2026 02:37:17 GMT
COPY entrypoint.sh / # buildkit
# Wed, 16 Dec 2026 02:37:17 GMT
EXPOSE map[80/tcp:{}]
# Wed, 16 Dec 2026 02:37:17 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 16 Dec 2026 02:37:17 GMT
CMD ["traefik"]
# Wed, 16 Dec 2026 02:37:17 GMT
LABEL org.opencontainers.image.vendor=Traefik Labs org.opencontainers.image.url=https://traefik.io org.opencontainers.image.source=https://github.com/traefik/traefik org.opencontainers.image.title=Traefik org.opencontainers.image.description=A modern reverse-proxy org.opencontainers.image.version=v3.7.22 org.opencontainers.image.documentation=https://docs.traefik.io
```

-	Layers:
	-	`sha256:c01322409eab2e036e8646c236c2b9a2f9ab5dd6882d3c5a42b5ba01899ce7f0`  
		Last Modified: Wed, 16 Dec 2026 01:15:12 GMT  
		Size: 3.6 MB (3579435 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:be2556013c6a9937da72db7637c79c0387076475541c831ba4261f376ed600f3`  
		Last Modified: Wed, 16 Dec 2026 02:37:26 GMT  
		Size: 413.7 KB (413729 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3d22f1d754e49f60b6a3d12f3f6d806fe93bda9145f4872eb338b838e5179736`  
		Last Modified: Wed, 16 Dec 2026 02:37:28 GMT  
		Size: 46.9 MB (46923434 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cd3c54352dd6f5111dfd28bb74c3ce3fb4f5c0a21c675c19d4de7c1293b0cfa5`  
		Last Modified: Wed, 16 Dec 2026 02:37:26 GMT  
		Size: 369.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `traefik:langres` - unknown; unknown

```console
$ docker pull traefik@sha256:75f32fad602c31a0800de386ab9170ec9254f125fc07d50b3a4d5d00a89fd94e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.9 KB (11893 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:04c98b930aabf8d83928a355bc62b975781aab4c24d7366bb46fd93c0afdd3d9`

```dockerfile
```

-	Layers:
	-	`sha256:beaede6ed0c15e96cc28b3170295867638e35f807f0fd2f2a60d6fe229c06401`  
		Last Modified: Wed, 16 Dec 2026 02:37:26 GMT  
		Size: 11.9 KB (11893 bytes)  
		MIME: application/vnd.in-toto+json

### `traefik:langres` - linux; arm64 variant v8

```console
$ docker pull traefik@sha256:ed2260dee17c2ed5fc75500de3d6d2ce4c900152dedcd2c9b86a5e2f71627894
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **50.2 MB (50192969 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ea5cb731a71a2846fa8e31bf0251a68968bb57034aa217bed5bf9e11f19d1b7a`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["traefik"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:42 GMT
ADD alpine-minirootfs-3.25.1-aarch64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:42 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:25:12 GMT
RUN apk --no-cache add ca-certificates tzdata # buildkit
# Wed, 16 Dec 2026 02:25:15 GMT
RUN set -ex; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		armhf) arch='armv6' ;;         armv7) arch='armv7' ;; 		aarch64) arch='arm64' ;; 		x86_64) arch='amd64' ;; 		riscv64) arch='riscv64' ;; 		s390x) arch='s390x' ;; 		ppc64le) arch='ppc64le' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget --quiet -O /tmp/traefik.tar.gz "https://github.com/traefik/traefik/releases/download/v3.7.22/traefik_v3.7.22_linux_$arch.tar.gz"; 	tar xzvf /tmp/traefik.tar.gz -C /usr/local/bin traefik; 	rm -f /tmp/traefik.tar.gz; 	chmod +x /usr/local/bin/traefik # buildkit
# Wed, 16 Dec 2026 02:25:15 GMT
COPY entrypoint.sh / # buildkit
# Wed, 16 Dec 2026 02:25:15 GMT
EXPOSE map[80/tcp:{}]
# Wed, 16 Dec 2026 02:25:15 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 16 Dec 2026 02:25:15 GMT
CMD ["traefik"]
# Wed, 16 Dec 2026 02:25:15 GMT
LABEL org.opencontainers.image.vendor=Traefik Labs org.opencontainers.image.url=https://traefik.io org.opencontainers.image.source=https://github.com/traefik/traefik org.opencontainers.image.title=Traefik org.opencontainers.image.description=A modern reverse-proxy org.opencontainers.image.version=v3.7.22 org.opencontainers.image.documentation=https://docs.traefik.io
```

-	Layers:
	-	`sha256:a41bd753a09b7ed72d1914aefb9f61000832301f2027d58baee9489242c1d0cb`  
		Last Modified: Wed, 16 Dec 2026 01:13:48 GMT  
		Size: 4.2 MB (4209212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:88c48d6d49e894d64d5c33553035ad9fdfad28c46000756f09df84acb0aa53b6`  
		Last Modified: Wed, 16 Dec 2026 02:25:35 GMT  
		Size: 415.6 KB (415610 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1367f28934b79c62270f99d91cc6b99012f2919e94b98ee99e3f82b7a9daee7f`  
		Last Modified: Wed, 16 Dec 2026 02:25:37 GMT  
		Size: 45.6 MB (45567779 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0fd39983e51850cdc7ba0fe0ae2c36f21ba65255dbc539499d3754cf902aa911`  
		Last Modified: Wed, 16 Dec 2026 02:25:35 GMT  
		Size: 368.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `traefik:langres` - unknown; unknown

```console
$ docker pull traefik@sha256:6aa5f8a769e801bda2d860573348c397b6a856a036775d18b77903927ad1e5ff
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.3 MB (1254079 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f08ef7e55151a7c0f3f50341621b8d20b31e18f4038b84375cc767fda7118e8b`

```dockerfile
```

-	Layers:
	-	`sha256:872237ef82317eda3a3ee31e00f542e7653741af5579a885fc09103edcef88ef`  
		Last Modified: Wed, 16 Dec 2026 02:25:35 GMT  
		Size: 1.2 MB (1241941 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0176b68b31cb79a2b7ae15012f78c27229d9baa2eeceb02567cd5c5452eac1d8`  
		Last Modified: Wed, 16 Dec 2026 02:25:35 GMT  
		Size: 12.1 KB (12138 bytes)  
		MIME: application/vnd.in-toto+json

### `traefik:langres` - linux; ppc64le

```console
$ docker pull traefik@sha256:9e43dcfb0b39a9675d363a7d14b5f939853dbf7f71614fa69ef25c922e4cf2f7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **48.6 MB (48608496 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4233f097b4f6c1995e96d563c2628390ea0976d18b74c7e250e2e7d039d0a9e4`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["traefik"]`

```dockerfile
# Wed, 16 Dec 2026 01:26:28 GMT
ADD alpine-minirootfs-3.25.1-ppc64le.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:26:28 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 03:55:02 GMT
RUN apk --no-cache add ca-certificates tzdata # buildkit
# Wed, 16 Dec 2026 03:56:17 GMT
RUN set -ex; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		armhf) arch='armv6' ;;         armv7) arch='armv7' ;; 		aarch64) arch='arm64' ;; 		x86_64) arch='amd64' ;; 		riscv64) arch='riscv64' ;; 		s390x) arch='s390x' ;; 		ppc64le) arch='ppc64le' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget --quiet -O /tmp/traefik.tar.gz "https://github.com/traefik/traefik/releases/download/v3.7.22/traefik_v3.7.22_linux_$arch.tar.gz"; 	tar xzvf /tmp/traefik.tar.gz -C /usr/local/bin traefik; 	rm -f /tmp/traefik.tar.gz; 	chmod +x /usr/local/bin/traefik # buildkit
# Wed, 16 Dec 2026 03:56:17 GMT
COPY entrypoint.sh / # buildkit
# Wed, 16 Dec 2026 03:56:17 GMT
EXPOSE map[80/tcp:{}]
# Wed, 16 Dec 2026 03:56:17 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 16 Dec 2026 03:56:17 GMT
CMD ["traefik"]
# Wed, 16 Dec 2026 03:56:17 GMT
LABEL org.opencontainers.image.vendor=Traefik Labs org.opencontainers.image.url=https://traefik.io org.opencontainers.image.source=https://github.com/traefik/traefik org.opencontainers.image.title=Traefik org.opencontainers.image.description=A modern reverse-proxy org.opencontainers.image.version=v3.7.22 org.opencontainers.image.documentation=https://docs.traefik.io
```

-	Layers:
	-	`sha256:7d45215827e4f54f84a7b15819e1a0c24cf6f91b8a64460e75da22a804d96ed4`  
		Last Modified: Wed, 16 Dec 2026 01:26:47 GMT  
		Size: 3.8 MB (3838581 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5374143f8fa184e149a9b1ca1393cc8967e9e6359a64aec44cb23823746fd8f2`  
		Last Modified: Wed, 16 Dec 2026 03:55:59 GMT  
		Size: 416.1 KB (416056 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b0b6fd27166221d81be802303d3ec667c36463da0081ba2e259a45c25779a536`  
		Last Modified: Wed, 16 Dec 2026 03:57:03 GMT  
		Size: 44.4 MB (44353490 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b710e2176c5272378420177f7461d681c315cd6b525c8ab25139518524a958f0`  
		Last Modified: Wed, 16 Dec 2026 03:57:02 GMT  
		Size: 369.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `traefik:langres` - unknown; unknown

```console
$ docker pull traefik@sha256:a053a56084bf4901381ee24367992fb472f3889ee19c3d1aae975bea81bd1e67
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.3 MB (1253971 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7de253b4f551760edbd3c55ad9c7ef9b907f491462f2baf0b30da204bb234e38`

```dockerfile
```

-	Layers:
	-	`sha256:ac91c1ab9ad2268850af8c2d97fbfe1a0d25b8d3c608c9a734d10e3f5a2b3331`  
		Last Modified: Wed, 16 Dec 2026 03:57:02 GMT  
		Size: 1.2 MB (1241912 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:50405c66615286341916cc055d330ac2665316dbe69ee38d3524c3b7cf4baa4c`  
		Last Modified: Wed, 16 Dec 2026 03:57:02 GMT  
		Size: 12.1 KB (12059 bytes)  
		MIME: application/vnd.in-toto+json

### `traefik:langres` - linux; riscv64

```console
$ docker pull traefik@sha256:77e4df338cec7264d37ada4a0df2f08279020d4cc65208b0ba0a6e2b8111a187
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **53.3 MB (53265559 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c9eafd6ae0b8df1cf32ffa64357cee18f6a55ce84be535b232f2765f452886da`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["traefik"]`

```dockerfile
# Fri, 04 Dec 2026 03:17:46 GMT
ADD alpine-minirootfs-3.25.0-riscv64.tar.gz / # buildkit
# Fri, 04 Dec 2026 03:17:46 GMT
CMD ["/bin/sh"]
# Sat, 12 Dec 2026 13:30:34 GMT
RUN apk --no-cache add ca-certificates tzdata # buildkit
# Sat, 12 Dec 2026 13:36:38 GMT
RUN set -ex; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		armhf) arch='armv6' ;;         armv7) arch='armv7' ;; 		aarch64) arch='arm64' ;; 		x86_64) arch='amd64' ;; 		riscv64) arch='riscv64' ;; 		s390x) arch='s390x' ;; 		ppc64le) arch='ppc64le' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget --quiet -O /tmp/traefik.tar.gz "https://github.com/traefik/traefik/releases/download/v3.7.22/traefik_v3.7.22_linux_$arch.tar.gz"; 	tar xzvf /tmp/traefik.tar.gz -C /usr/local/bin traefik; 	rm -f /tmp/traefik.tar.gz; 	chmod +x /usr/local/bin/traefik # buildkit
# Sat, 12 Dec 2026 13:36:38 GMT
COPY entrypoint.sh / # buildkit
# Sat, 12 Dec 2026 13:36:38 GMT
EXPOSE map[80/tcp:{}]
# Sat, 12 Dec 2026 13:36:38 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Sat, 12 Dec 2026 13:36:38 GMT
CMD ["traefik"]
# Sat, 12 Dec 2026 13:36:38 GMT
LABEL org.opencontainers.image.vendor=Traefik Labs org.opencontainers.image.url=https://traefik.io org.opencontainers.image.source=https://github.com/traefik/traefik org.opencontainers.image.title=Traefik org.opencontainers.image.description=A modern reverse-proxy org.opencontainers.image.version=v3.7.22 org.opencontainers.image.documentation=https://docs.traefik.io
```

-	Layers:
	-	`sha256:0d1701ffbb80f163afe2631dd823ed5785e7db0144464aaf85b3838326ae8d5b`  
		Last Modified: Fri, 04 Dec 2026 03:18:21 GMT  
		Size: 3.6 MB (3595988 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ffda83078101319d3535ed4145dd00e9903bcfdcc19bae6ba47269800d5eeed8`  
		Last Modified: Sat, 12 Dec 2026 13:35:49 GMT  
		Size: 412.6 KB (412575 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2ba5cdd2e5ef48f53991fbff92ba5a616ab7de261dc68252da98d751891188fc`  
		Last Modified: Sat, 12 Dec 2026 13:41:14 GMT  
		Size: 49.3 MB (49256627 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0382e818cd16320c6e98dcb97b57d501c16d40ccfbf298bb3696a517c11e6b10`  
		Last Modified: Sat, 12 Dec 2026 13:41:06 GMT  
		Size: 369.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `traefik:langres` - unknown; unknown

```console
$ docker pull traefik@sha256:8da6d8542c175eaf42215a0b695661829884c0f8575628c21aa977c2206a2450
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **847.1 KB (847064 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8b2d07fede3ea054027b1931030d803e92eaa2ebc68f48da9652433c73b6dd04`

```dockerfile
```

-	Layers:
	-	`sha256:f316c5520a3a5b1249ebc9b2262b6954c40664215bacbd3ca62ed41b417a2c7c`  
		Last Modified: Sat, 12 Dec 2026 13:41:06 GMT  
		Size: 835.0 KB (835006 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:09260e2f2f1af8b0bb396474c7236c7bf3b7e2c697aa616881cd6b134bd65ee2`  
		Last Modified: Sat, 12 Dec 2026 13:41:06 GMT  
		Size: 12.1 KB (12058 bytes)  
		MIME: application/vnd.in-toto+json

### `traefik:langres` - linux; s390x

```console
$ docker pull traefik@sha256:311fdbf09c441ea728cbf1ee38ec12017631dd4eeda165bcf7601bb07cceb0b9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **53.5 MB (53515332 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a04d71b8990fffdf439df2c78dc664250003460a2b8690cedc1842e83aead0ff`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["traefik"]`

```dockerfile
# Wed, 16 Dec 2026 02:15:35 GMT
ADD alpine-minirootfs-3.25.1-s390x.tar.gz / # buildkit
# Wed, 16 Dec 2026 02:15:35 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 03:58:47 GMT
RUN apk --no-cache add ca-certificates tzdata # buildkit
# Wed, 16 Dec 2026 03:58:50 GMT
RUN set -ex; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		armhf) arch='armv6' ;;         armv7) arch='armv7' ;; 		aarch64) arch='arm64' ;; 		x86_64) arch='amd64' ;; 		riscv64) arch='riscv64' ;; 		s390x) arch='s390x' ;; 		ppc64le) arch='ppc64le' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget --quiet -O /tmp/traefik.tar.gz "https://github.com/traefik/traefik/releases/download/v3.7.22/traefik_v3.7.22_linux_$arch.tar.gz"; 	tar xzvf /tmp/traefik.tar.gz -C /usr/local/bin traefik; 	rm -f /tmp/traefik.tar.gz; 	chmod +x /usr/local/bin/traefik # buildkit
# Wed, 16 Dec 2026 03:58:50 GMT
COPY entrypoint.sh / # buildkit
# Wed, 16 Dec 2026 03:58:50 GMT
EXPOSE map[80/tcp:{}]
# Wed, 16 Dec 2026 03:58:50 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 16 Dec 2026 03:58:50 GMT
CMD ["traefik"]
# Wed, 16 Dec 2026 03:58:50 GMT
LABEL org.opencontainers.image.vendor=Traefik Labs org.opencontainers.image.url=https://traefik.io org.opencontainers.image.source=https://github.com/traefik/traefik org.opencontainers.image.title=Traefik org.opencontainers.image.description=A modern reverse-proxy org.opencontainers.image.version=v3.7.22 org.opencontainers.image.documentation=https://docs.traefik.io
```

-	Layers:
	-	`sha256:15783d4c87e5d41f0ea054b413517fb28d6f042d5ac99a8bc085e8977891c600`  
		Last Modified: Wed, 16 Dec 2026 02:15:54 GMT  
		Size: 3.7 MB (3733046 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8c50481afa4c1198ca3c2a94358650ee0c7cddd98b05b67bd89649c7d442ac43`  
		Last Modified: Wed, 16 Dec 2026 03:59:30 GMT  
		Size: 413.4 KB (413432 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b05e58dcbc1f76fa50cb4b53d714778bb93d9ed56eac8e4c59fc956c025f5374`  
		Last Modified: Wed, 16 Dec 2026 03:59:31 GMT  
		Size: 49.4 MB (49368485 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eedc9d95d86f0cda217e8df9dcab81d8a5dd6227cfb41e5f26735c318ccea453`  
		Last Modified: Wed, 16 Dec 2026 03:59:30 GMT  
		Size: 369.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `traefik:langres` - unknown; unknown

```console
$ docker pull traefik@sha256:0f606649aedf049702cc42647bdd76e45255343f3db239af3f81610e2f2f5ea6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.3 MB (1253829 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cba9dc9869796b54e775c22a35f026b55d9f20365ad91a88715c66c7ae542bba`

```dockerfile
```

-	Layers:
	-	`sha256:9b6f2bbe2cd20dd359cdcd70a6bfb4c82e9794e5035d4b4d9fccc7361a63858b`  
		Last Modified: Wed, 16 Dec 2026 03:59:30 GMT  
		Size: 1.2 MB (1241822 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:96c415d0ac2ee53cc1fd85ad5530d5c89693bf7f41b8237f22750cff5f0f9993`  
		Last Modified: Wed, 16 Dec 2026 03:59:30 GMT  
		Size: 12.0 KB (12007 bytes)  
		MIME: application/vnd.in-toto+json
