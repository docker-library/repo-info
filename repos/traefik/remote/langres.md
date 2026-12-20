## `traefik:langres`

```console
$ docker pull traefik@sha256:b6dce0b5902ca369f049d44a97f4932856472682764e2572f760694a9e61c968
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
$ docker pull traefik@sha256:ba775bcc536876fbb0e2ee9953fe5e2d6bc8e8b2c71f35ca5b6fb253e6317745
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **55.6 MB (55644114 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:84724bdb5c9b5e4d17a7edb575862f457eff90a067346dd9c98e2aeaa602e615`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["traefik"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:48 GMT
ADD alpine-minirootfs-3.25.1-x86_64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:48 GMT
CMD ["/bin/sh"]
# Thu, 17 Dec 2026 19:50:51 GMT
RUN apk --no-cache add ca-certificates tzdata # buildkit
# Thu, 17 Dec 2026 19:50:54 GMT
RUN set -ex; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		armhf) arch='armv6' ;;         armv7) arch='armv7' ;; 		aarch64) arch='arm64' ;; 		x86_64) arch='amd64' ;; 		riscv64) arch='riscv64' ;; 		s390x) arch='s390x' ;; 		ppc64le) arch='ppc64le' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget --quiet -O /tmp/traefik.tar.gz "https://github.com/traefik/traefik/releases/download/v3.7.23/traefik_v3.7.23_linux_$arch.tar.gz"; 	tar xzvf /tmp/traefik.tar.gz -C /usr/local/bin traefik; 	rm -f /tmp/traefik.tar.gz; 	chmod +x /usr/local/bin/traefik # buildkit
# Thu, 17 Dec 2026 19:50:54 GMT
COPY entrypoint.sh / # buildkit
# Thu, 17 Dec 2026 19:50:54 GMT
EXPOSE map[80/tcp:{}]
# Thu, 17 Dec 2026 19:50:54 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Thu, 17 Dec 2026 19:50:54 GMT
CMD ["traefik"]
# Thu, 17 Dec 2026 19:50:54 GMT
LABEL org.opencontainers.image.vendor=Traefik Labs org.opencontainers.image.url=https://traefik.io org.opencontainers.image.source=https://github.com/traefik/traefik org.opencontainers.image.title=Traefik org.opencontainers.image.description=A modern reverse-proxy org.opencontainers.image.version=v3.7.23 org.opencontainers.image.documentation=https://docs.traefik.io
```

-	Layers:
	-	`sha256:da0a1c98e295b19bf90c5840431e659b00b7b814a34fb0f154b38040131cf2a1`  
		Last Modified: Wed, 16 Dec 2026 01:13:55 GMT  
		Size: 3.9 MB (3873817 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:16dd7c1c0db36f6a3ab2c559160fa0bca333268dbf32d9d29d2edf1bccf21424`  
		Last Modified: Thu, 17 Dec 2026 19:51:13 GMT  
		Size: 412.0 KB (412029 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3cbb64d43fe0467c8d2ca7a006d8e89f43d84dbbbfdad16964f375e0872e16e0`  
		Last Modified: Thu, 17 Dec 2026 19:51:14 GMT  
		Size: 51.4 MB (51357899 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fd362aaefa3570c7c34c08d9296d5b4517db614cf8d0b1c8b2025a8056969bb6`  
		Last Modified: Thu, 17 Dec 2026 19:51:13 GMT  
		Size: 369.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `traefik:langres` - unknown; unknown

```console
$ docker pull traefik@sha256:8c4ecbe74b9c4b721acced5e4a17520b182cefcce3824e698419239d95a17062
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.3 MB (1254495 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:04c4d0921881c85dd6a399980e132adf7115a5cfe592fe3520bd9577f76c19a5`

```dockerfile
```

-	Layers:
	-	`sha256:b17ada2956d81dcc5d736d441bb42b664597790fbda169d34dd8288e26bd5d3c`  
		Last Modified: Thu, 17 Dec 2026 19:51:13 GMT  
		Size: 1.2 MB (1242489 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:95ae611e24aa21c7675cecc80690fe05837f1ec6c339b1f7c3191ff6282364ef`  
		Last Modified: Thu, 17 Dec 2026 19:51:13 GMT  
		Size: 12.0 KB (12006 bytes)  
		MIME: application/vnd.in-toto+json

### `traefik:langres` - linux; arm variant v6

```console
$ docker pull traefik@sha256:97ca0ac0066749c5ba35b75d9eeff340d1a7f540876c0b253c85d1ac67b8be2b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **51.0 MB (51029619 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0f15423a9bf142aabf62751629585aac1dd1ac6f155e53900e9220c510df75e8`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["traefik"]`

```dockerfile
# Wed, 16 Dec 2026 01:15:08 GMT
ADD alpine-minirootfs-3.25.1-armhf.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:15:08 GMT
CMD ["/bin/sh"]
# Thu, 17 Dec 2026 19:47:02 GMT
RUN apk --no-cache add ca-certificates tzdata # buildkit
# Thu, 17 Dec 2026 19:47:05 GMT
RUN set -ex; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		armhf) arch='armv6' ;;         armv7) arch='armv7' ;; 		aarch64) arch='arm64' ;; 		x86_64) arch='amd64' ;; 		riscv64) arch='riscv64' ;; 		s390x) arch='s390x' ;; 		ppc64le) arch='ppc64le' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget --quiet -O /tmp/traefik.tar.gz "https://github.com/traefik/traefik/releases/download/v3.7.23/traefik_v3.7.23_linux_$arch.tar.gz"; 	tar xzvf /tmp/traefik.tar.gz -C /usr/local/bin traefik; 	rm -f /tmp/traefik.tar.gz; 	chmod +x /usr/local/bin/traefik # buildkit
# Thu, 17 Dec 2026 19:47:06 GMT
COPY entrypoint.sh / # buildkit
# Thu, 17 Dec 2026 19:47:06 GMT
EXPOSE map[80/tcp:{}]
# Thu, 17 Dec 2026 19:47:06 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Thu, 17 Dec 2026 19:47:06 GMT
CMD ["traefik"]
# Thu, 17 Dec 2026 19:47:06 GMT
LABEL org.opencontainers.image.vendor=Traefik Labs org.opencontainers.image.url=https://traefik.io org.opencontainers.image.source=https://github.com/traefik/traefik org.opencontainers.image.title=Traefik org.opencontainers.image.description=A modern reverse-proxy org.opencontainers.image.version=v3.7.23 org.opencontainers.image.documentation=https://docs.traefik.io
```

-	Layers:
	-	`sha256:c01322409eab2e036e8646c236c2b9a2f9ab5dd6882d3c5a42b5ba01899ce7f0`  
		Last Modified: Wed, 16 Dec 2026 01:15:12 GMT  
		Size: 3.6 MB (3579435 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2b071763b10ccd34037b3b828f19a9bb44f8c44e6f90f4a2edbf8d6e20a58415`  
		Last Modified: Thu, 17 Dec 2026 19:47:14 GMT  
		Size: 413.7 KB (413744 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9f07ee5679ae37164563cc761853ba99aa1e1263313627792e6f9e4e4cea6f54`  
		Last Modified: Thu, 17 Dec 2026 19:47:15 GMT  
		Size: 47.0 MB (47036074 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:82a1a385fbfa910b73821cd4cc0fd2d17a345bfc6405fb56c1834caa3410f9d4`  
		Last Modified: Thu, 17 Dec 2026 19:47:14 GMT  
		Size: 366.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `traefik:langres` - unknown; unknown

```console
$ docker pull traefik@sha256:b564c4a776b6cef1a4119e636709cadfb6c4529ea03e9e6c1862ce5d98cf018e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.9 KB (11893 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0163ec5b5861db9a569b5e09408754179e09ca5e5d1d37cab25e3ae578ba1e75`

```dockerfile
```

-	Layers:
	-	`sha256:c94005d67692f4808e54eb393ff41a448321f26c1ef3bed3465aae7ab6d9e892`  
		Last Modified: Thu, 17 Dec 2026 19:47:14 GMT  
		Size: 11.9 KB (11893 bytes)  
		MIME: application/vnd.in-toto+json

### `traefik:langres` - linux; arm64 variant v8

```console
$ docker pull traefik@sha256:579869378f62e85b7201bedb3de508e44a97a920e35d5bf776588f9a1b6505a5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **50.3 MB (50303753 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:107348393c8b5ecdab9470f97ceea13dc206a94c2c8723c3a5fc63f1f5013065`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["traefik"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:42 GMT
ADD alpine-minirootfs-3.25.1-aarch64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:42 GMT
CMD ["/bin/sh"]
# Thu, 17 Dec 2026 19:50:56 GMT
RUN apk --no-cache add ca-certificates tzdata # buildkit
# Thu, 17 Dec 2026 19:51:00 GMT
RUN set -ex; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		armhf) arch='armv6' ;;         armv7) arch='armv7' ;; 		aarch64) arch='arm64' ;; 		x86_64) arch='amd64' ;; 		riscv64) arch='riscv64' ;; 		s390x) arch='s390x' ;; 		ppc64le) arch='ppc64le' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget --quiet -O /tmp/traefik.tar.gz "https://github.com/traefik/traefik/releases/download/v3.7.23/traefik_v3.7.23_linux_$arch.tar.gz"; 	tar xzvf /tmp/traefik.tar.gz -C /usr/local/bin traefik; 	rm -f /tmp/traefik.tar.gz; 	chmod +x /usr/local/bin/traefik # buildkit
# Thu, 17 Dec 2026 19:51:00 GMT
COPY entrypoint.sh / # buildkit
# Thu, 17 Dec 2026 19:51:00 GMT
EXPOSE map[80/tcp:{}]
# Thu, 17 Dec 2026 19:51:00 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Thu, 17 Dec 2026 19:51:00 GMT
CMD ["traefik"]
# Thu, 17 Dec 2026 19:51:00 GMT
LABEL org.opencontainers.image.vendor=Traefik Labs org.opencontainers.image.url=https://traefik.io org.opencontainers.image.source=https://github.com/traefik/traefik org.opencontainers.image.title=Traefik org.opencontainers.image.description=A modern reverse-proxy org.opencontainers.image.version=v3.7.23 org.opencontainers.image.documentation=https://docs.traefik.io
```

-	Layers:
	-	`sha256:a41bd753a09b7ed72d1914aefb9f61000832301f2027d58baee9489242c1d0cb`  
		Last Modified: Wed, 16 Dec 2026 01:13:48 GMT  
		Size: 4.2 MB (4209212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f33c5a3a0f5e46d44f1bc4f4d2039698995abeb542d9eae608a577ea3d41ed4c`  
		Last Modified: Thu, 17 Dec 2026 19:51:20 GMT  
		Size: 415.6 KB (415569 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7c2786528636b4e45800813e273afe37be4a3ee4e61eea5fbf7b5ce00825c37b`  
		Last Modified: Thu, 17 Dec 2026 19:51:22 GMT  
		Size: 45.7 MB (45678603 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:45c63ab55d20f5eb5717f72805610061c2bc4b580ccf351cc36a09997f0784dd`  
		Last Modified: Thu, 17 Dec 2026 19:51:20 GMT  
		Size: 369.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `traefik:langres` - unknown; unknown

```console
$ docker pull traefik@sha256:db4dbd2e7e0b45787913a27559762c03ce21c72fd23ee59712029844dc9048bf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.3 MB (1254068 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e8e840c22985a44173499661274f5f235a4f9c9adccb29a04d5a3cf571e711ab`

```dockerfile
```

-	Layers:
	-	`sha256:c6e8abcc2e1b2642fc8501c8363cf2f8dda85701734abd00ca2c143a490276cb`  
		Last Modified: Thu, 17 Dec 2026 19:51:21 GMT  
		Size: 1.2 MB (1241931 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:32a87e2d560ec976f456acde1ac7e783043918659b7e328b19d8fb148eb30379`  
		Last Modified: Thu, 17 Dec 2026 19:51:20 GMT  
		Size: 12.1 KB (12137 bytes)  
		MIME: application/vnd.in-toto+json

### `traefik:langres` - linux; ppc64le

```console
$ docker pull traefik@sha256:6a9416075603aaee4594c1f62b4104452d2833821db11c7fc7735f3a376d6283
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **48.7 MB (48705433 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dc05bdb306f67b0ccbeeb35bc4a17db8a095f94f6d67c9e16b9f5ceefb1ef475`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["traefik"]`

```dockerfile
# Wed, 16 Dec 2026 01:26:28 GMT
ADD alpine-minirootfs-3.25.1-ppc64le.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:26:28 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 03:55:02 GMT
RUN apk --no-cache add ca-certificates tzdata # buildkit
# Thu, 17 Dec 2026 22:46:42 GMT
RUN set -ex; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		armhf) arch='armv6' ;;         armv7) arch='armv7' ;; 		aarch64) arch='arm64' ;; 		x86_64) arch='amd64' ;; 		riscv64) arch='riscv64' ;; 		s390x) arch='s390x' ;; 		ppc64le) arch='ppc64le' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget --quiet -O /tmp/traefik.tar.gz "https://github.com/traefik/traefik/releases/download/v3.7.23/traefik_v3.7.23_linux_$arch.tar.gz"; 	tar xzvf /tmp/traefik.tar.gz -C /usr/local/bin traefik; 	rm -f /tmp/traefik.tar.gz; 	chmod +x /usr/local/bin/traefik # buildkit
# Thu, 17 Dec 2026 22:46:43 GMT
COPY entrypoint.sh / # buildkit
# Thu, 17 Dec 2026 22:46:43 GMT
EXPOSE map[80/tcp:{}]
# Thu, 17 Dec 2026 22:46:43 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Thu, 17 Dec 2026 22:46:43 GMT
CMD ["traefik"]
# Thu, 17 Dec 2026 22:46:43 GMT
LABEL org.opencontainers.image.vendor=Traefik Labs org.opencontainers.image.url=https://traefik.io org.opencontainers.image.source=https://github.com/traefik/traefik org.opencontainers.image.title=Traefik org.opencontainers.image.description=A modern reverse-proxy org.opencontainers.image.version=v3.7.23 org.opencontainers.image.documentation=https://docs.traefik.io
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
	-	`sha256:93a83eb04ca46b34ac9a32460b920a53a01a08f3b98f647edcca1d4dd426dd72`  
		Last Modified: Thu, 17 Dec 2026 22:47:38 GMT  
		Size: 44.5 MB (44450428 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bfb619e330c85a5fda0eaa1a31cde62acfcee471565783099fe4b803c39b30a2`  
		Last Modified: Thu, 17 Dec 2026 22:47:37 GMT  
		Size: 368.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `traefik:langres` - unknown; unknown

```console
$ docker pull traefik@sha256:1f11366a1474c0ccae408fab232579e7782100fc5fc3adc6a956d23027d5cbb0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.3 MB (1253961 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:adfdd41f97ea78e18cb6e3503054c06c4d85ba6be980a0795d0b7731c5ab6289`

```dockerfile
```

-	Layers:
	-	`sha256:46ed510d5fbc1794b7f360a8cd53c9972af893f080c3677f43d1a8c4b6911bd6`  
		Last Modified: Thu, 17 Dec 2026 22:47:37 GMT  
		Size: 1.2 MB (1241902 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a4f59bf2f1376a0fb4f739c65ea2a74f2549a18bdfc9a5f2fbfc08f01ee79eca`  
		Last Modified: Thu, 17 Dec 2026 22:47:37 GMT  
		Size: 12.1 KB (12059 bytes)  
		MIME: application/vnd.in-toto+json

### `traefik:langres` - linux; riscv64

```console
$ docker pull traefik@sha256:c9365bdda9b5461c11758a2910c31a43369991ece47d2ff37ac85f68bdbb98dc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **53.4 MB (53393188 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e2c20d8d88ecc90bac085d327b6d81f46af5983dafb4db324395829cf7554b73`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["traefik"]`

```dockerfile
# Wed, 16 Dec 2026 01:38:20 GMT
ADD alpine-minirootfs-3.25.1-riscv64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:38:20 GMT
CMD ["/bin/sh"]
# Thu, 17 Dec 2026 18:37:44 GMT
RUN apk --no-cache add ca-certificates tzdata # buildkit
# Sun, 20 Dec 2026 08:27:22 GMT
RUN set -ex; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		armhf) arch='armv6' ;;         armv7) arch='armv7' ;; 		aarch64) arch='arm64' ;; 		x86_64) arch='amd64' ;; 		riscv64) arch='riscv64' ;; 		s390x) arch='s390x' ;; 		ppc64le) arch='ppc64le' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget --quiet -O /tmp/traefik.tar.gz "https://github.com/traefik/traefik/releases/download/v3.7.23/traefik_v3.7.23_linux_$arch.tar.gz"; 	tar xzvf /tmp/traefik.tar.gz -C /usr/local/bin traefik; 	rm -f /tmp/traefik.tar.gz; 	chmod +x /usr/local/bin/traefik # buildkit
# Sun, 20 Dec 2026 08:27:22 GMT
COPY entrypoint.sh / # buildkit
# Sun, 20 Dec 2026 08:27:22 GMT
EXPOSE map[80/tcp:{}]
# Sun, 20 Dec 2026 08:27:22 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Sun, 20 Dec 2026 08:27:22 GMT
CMD ["traefik"]
# Sun, 20 Dec 2026 08:27:22 GMT
LABEL org.opencontainers.image.vendor=Traefik Labs org.opencontainers.image.url=https://traefik.io org.opencontainers.image.source=https://github.com/traefik/traefik org.opencontainers.image.title=Traefik org.opencontainers.image.description=A modern reverse-proxy org.opencontainers.image.version=v3.7.23 org.opencontainers.image.documentation=https://docs.traefik.io
```

-	Layers:
	-	`sha256:b3ef933f454808f8384f7f8545aaaa8c27a19fbf1669cb69fcc6d314c5eb0d64`  
		Last Modified: Wed, 16 Dec 2026 01:38:50 GMT  
		Size: 3.6 MB (3599252 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:19910ee457120e3fd036554ab8c05233651b46e159d2a77f4e5bc82d634cc219`  
		Last Modified: Thu, 17 Dec 2026 18:42:44 GMT  
		Size: 412.6 KB (412575 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:39f3d3293931c56985b8508e1c92614198c72e7929074002df70f78ccf1ccb63`  
		Last Modified: Sun, 20 Dec 2026 08:32:02 GMT  
		Size: 49.4 MB (49380992 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8db8bed90aab92dc17f8207779550b2caa08751fa1e7fac355545c2a0b8ca76e`  
		Last Modified: Sun, 20 Dec 2026 08:31:54 GMT  
		Size: 369.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `traefik:langres` - unknown; unknown

```console
$ docker pull traefik@sha256:6c5fc501e6fab18a7c22b3f5d5479c09314a38a28033ae74ca23ea8afe6d9c34
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.3 MB (1253957 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:78d94c2ddbd23f89478c010fb505f3df0d49f69ec8824fe3e437e5a8213126da`

```dockerfile
```

-	Layers:
	-	`sha256:1173ddd8b2096cb458794addb271cc06e43ed5d1424a1232bca2b5e77c64aa2b`  
		Last Modified: Sun, 20 Dec 2026 08:31:55 GMT  
		Size: 1.2 MB (1241898 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:65098ce3b5b0b2c9e564f9de409ddd670a82d9f7d32a7a1035d09f6a3c38bda6`  
		Last Modified: Sun, 20 Dec 2026 08:31:54 GMT  
		Size: 12.1 KB (12059 bytes)  
		MIME: application/vnd.in-toto+json

### `traefik:langres` - linux; s390x

```console
$ docker pull traefik@sha256:cb066ffdc5ed8dfe93a4db3d06ca02cbcf6e9aa45456ba1621974f82bcd1e857
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **53.6 MB (53635349 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f999f7d03437d1a9878f7eb14f356f271e4846f9c2c769cd171aa0197312cb6f`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["traefik"]`

```dockerfile
# Wed, 16 Dec 2026 02:15:35 GMT
ADD alpine-minirootfs-3.25.1-s390x.tar.gz / # buildkit
# Wed, 16 Dec 2026 02:15:35 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 03:58:47 GMT
RUN apk --no-cache add ca-certificates tzdata # buildkit
# Thu, 17 Dec 2026 19:44:55 GMT
RUN set -ex; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		armhf) arch='armv6' ;;         armv7) arch='armv7' ;; 		aarch64) arch='arm64' ;; 		x86_64) arch='amd64' ;; 		riscv64) arch='riscv64' ;; 		s390x) arch='s390x' ;; 		ppc64le) arch='ppc64le' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget --quiet -O /tmp/traefik.tar.gz "https://github.com/traefik/traefik/releases/download/v3.7.23/traefik_v3.7.23_linux_$arch.tar.gz"; 	tar xzvf /tmp/traefik.tar.gz -C /usr/local/bin traefik; 	rm -f /tmp/traefik.tar.gz; 	chmod +x /usr/local/bin/traefik # buildkit
# Thu, 17 Dec 2026 19:44:55 GMT
COPY entrypoint.sh / # buildkit
# Thu, 17 Dec 2026 19:44:55 GMT
EXPOSE map[80/tcp:{}]
# Thu, 17 Dec 2026 19:44:55 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Thu, 17 Dec 2026 19:44:55 GMT
CMD ["traefik"]
# Thu, 17 Dec 2026 19:44:55 GMT
LABEL org.opencontainers.image.vendor=Traefik Labs org.opencontainers.image.url=https://traefik.io org.opencontainers.image.source=https://github.com/traefik/traefik org.opencontainers.image.title=Traefik org.opencontainers.image.description=A modern reverse-proxy org.opencontainers.image.version=v3.7.23 org.opencontainers.image.documentation=https://docs.traefik.io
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
	-	`sha256:81d223a9b33419bc12ba345720bb2083aa52410fe63f302ffcacff71e3b8d982`  
		Last Modified: Thu, 17 Dec 2026 19:45:35 GMT  
		Size: 49.5 MB (49488502 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a45c7d6374f6656db0c09d454ce63c5232b20e9e3560bbf2e5b91d66edd69d0b`  
		Last Modified: Thu, 17 Dec 2026 19:45:34 GMT  
		Size: 369.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `traefik:langres` - unknown; unknown

```console
$ docker pull traefik@sha256:f30813eeb99f650de091e2ba1c618bc6ffc0c5945bc5897eb92f6da6ae9faa65
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.3 MB (1253819 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3a25a2ff1549424b9ed6bc3342eb0059bea803fdfb41475aabe37ea824aab88e`

```dockerfile
```

-	Layers:
	-	`sha256:b7bf4f22ff549ccf656a93ccbc58f649cdfe1c6a8a1652045d7924154165ac80`  
		Last Modified: Thu, 17 Dec 2026 19:45:34 GMT  
		Size: 1.2 MB (1241812 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:15c2ec6b80614f38ffb790ddd1dafa0740ee3ea8c81b18629b30a102586c8956`  
		Last Modified: Thu, 17 Dec 2026 19:45:34 GMT  
		Size: 12.0 KB (12007 bytes)  
		MIME: application/vnd.in-toto+json
