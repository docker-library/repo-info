## `traefik:mimolette`

```console
$ docker pull traefik@sha256:fab3875e6dd36f6efec8d02623c9b0d24055c3c4ecdbbab27cd95cd65091eb0e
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

### `traefik:mimolette` - linux; amd64

```console
$ docker pull traefik@sha256:afafef7c0b1c9b8fe520de4f4c18eaa88742eda66f9d32d56cf9c9e50ad9990b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **54.5 MB (54514558 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f912ef247a165ff5a0f1e6cb70f10182c0f8d58df66bad464abdad44fbee6e46`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["traefik"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:28 GMT
ADD alpine-minirootfs-3.24.4-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:28 GMT
CMD ["/bin/sh"]
# Mon, 07 Dec 2026 19:35:25 GMT
RUN apk --no-cache add ca-certificates tzdata # buildkit
# Mon, 07 Dec 2026 19:35:57 GMT
RUN set -ex; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		armhf) arch='armv6' ;;         armv7) arch='armv7' ;; 		aarch64) arch='arm64' ;; 		x86_64) arch='amd64' ;; 		riscv64) arch='riscv64' ;; 		s390x) arch='s390x' ;; 		ppc64le) arch='ppc64le' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget --quiet -O /tmp/traefik.tar.gz "https://github.com/traefik/traefik/releases/download/v2.11.65/traefik_v2.11.65_linux_$arch.tar.gz"; 	tar xzvf /tmp/traefik.tar.gz -C /usr/local/bin traefik; 	rm -f /tmp/traefik.tar.gz; 	chmod +x /usr/local/bin/traefik # buildkit
# Mon, 07 Dec 2026 19:35:57 GMT
COPY entrypoint.sh / # buildkit
# Mon, 07 Dec 2026 19:35:57 GMT
EXPOSE map[80/tcp:{}]
# Mon, 07 Dec 2026 19:35:57 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Mon, 07 Dec 2026 19:35:57 GMT
CMD ["traefik"]
# Mon, 07 Dec 2026 19:35:57 GMT
LABEL org.opencontainers.image.vendor=Traefik Labs org.opencontainers.image.url=https://traefik.io org.opencontainers.image.source=https://github.com/traefik/traefik org.opencontainers.image.title=Traefik org.opencontainers.image.description=A modern reverse-proxy org.opencontainers.image.version=v2.11.65 org.opencontainers.image.documentation=https://docs.traefik.io
```

-	Layers:
	-	`sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17`  
		Last Modified: Thu, 05 Nov 2026 18:00:35 GMT  
		Size: 3.9 MB (3853673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3c774fdce90342021491e9168564201e7f421e4be4faefdbd2b3cae52be2d7a8`  
		Last Modified: Mon, 07 Dec 2026 19:35:47 GMT  
		Size: 412.0 KB (412031 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f21e52c20320af8ac407750cf6ad0181ee3a00e65231d7f233ac39e0a7247da9`  
		Last Modified: Mon, 07 Dec 2026 19:36:18 GMT  
		Size: 50.2 MB (50248485 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7ebd9d1f14417ab6a2a4c878ca03390d5b8a01948e2e23bdcf741f7a6436bc81`  
		Last Modified: Mon, 07 Dec 2026 19:36:17 GMT  
		Size: 369.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `traefik:mimolette` - unknown; unknown

```console
$ docker pull traefik@sha256:1accb73948f7f3968ccabc3f559c6defd452f5b59f95be9c6f0e160bf03ccc95
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **858.4 KB (858445 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:200032d3683e100b92ce34f4afe69fc7f3744a68b7758dc1d3cf5a37b37fd682`

```dockerfile
```

-	Layers:
	-	`sha256:6db2dd876fd87990ab8dae6c414dd8d484193b153969dd810457ad57bb4d9543`  
		Last Modified: Mon, 07 Dec 2026 19:36:17 GMT  
		Size: 845.8 KB (845836 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7fbdbe8ce4efb8cb14a5602d6374a2576a366d5c5cab91f5dba95fd5029fdc68`  
		Last Modified: Mon, 07 Dec 2026 19:36:17 GMT  
		Size: 12.6 KB (12609 bytes)  
		MIME: application/vnd.in-toto+json

### `traefik:mimolette` - linux; arm variant v6

```console
$ docker pull traefik@sha256:6e102a46fa5e6388380168c841c96496b42c8f3108771d1d40c2bf8f94152128
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **50.1 MB (50122614 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f8d6d16a0b3739821481dd78c83b1deba2904f821ea9dc2c941b69eb9a32d775`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["traefik"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:33 GMT
ADD alpine-minirootfs-3.24.4-armhf.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:33 GMT
CMD ["/bin/sh"]
# Mon, 07 Dec 2026 19:36:47 GMT
RUN apk --no-cache add ca-certificates tzdata # buildkit
# Mon, 07 Dec 2026 19:37:13 GMT
RUN set -ex; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		armhf) arch='armv6' ;;         armv7) arch='armv7' ;; 		aarch64) arch='arm64' ;; 		x86_64) arch='amd64' ;; 		riscv64) arch='riscv64' ;; 		s390x) arch='s390x' ;; 		ppc64le) arch='ppc64le' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget --quiet -O /tmp/traefik.tar.gz "https://github.com/traefik/traefik/releases/download/v2.11.65/traefik_v2.11.65_linux_$arch.tar.gz"; 	tar xzvf /tmp/traefik.tar.gz -C /usr/local/bin traefik; 	rm -f /tmp/traefik.tar.gz; 	chmod +x /usr/local/bin/traefik # buildkit
# Mon, 07 Dec 2026 19:37:13 GMT
COPY entrypoint.sh / # buildkit
# Mon, 07 Dec 2026 19:37:13 GMT
EXPOSE map[80/tcp:{}]
# Mon, 07 Dec 2026 19:37:13 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Mon, 07 Dec 2026 19:37:13 GMT
CMD ["traefik"]
# Mon, 07 Dec 2026 19:37:13 GMT
LABEL org.opencontainers.image.vendor=Traefik Labs org.opencontainers.image.url=https://traefik.io org.opencontainers.image.source=https://github.com/traefik/traefik org.opencontainers.image.title=Traefik org.opencontainers.image.description=A modern reverse-proxy org.opencontainers.image.version=v2.11.65 org.opencontainers.image.documentation=https://docs.traefik.io
```

-	Layers:
	-	`sha256:bbbd9a2247710d6d877faf0dc146019901aef9271f5acb2dfc6fd59a9f3d0916`  
		Last Modified: Thu, 05 Nov 2026 18:00:37 GMT  
		Size: 3.6 MB (3558401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d52e4ce673f8fff345b2e29b366820b23ef54592e17aa8e00ecc6b952c59dcdc`  
		Last Modified: Mon, 07 Dec 2026 19:37:00 GMT  
		Size: 413.7 KB (413743 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a8a6a562dbf7d55c1402ab3e9873dbab340b7c1de5474341c2a00b5160721df5`  
		Last Modified: Mon, 07 Dec 2026 19:37:23 GMT  
		Size: 46.2 MB (46150101 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3998131930bbc1ca9db3c12077dfaad65c38f9f7b054ee31cc15c309c4dfa6d9`  
		Last Modified: Mon, 07 Dec 2026 19:37:22 GMT  
		Size: 369.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `traefik:mimolette` - unknown; unknown

```console
$ docker pull traefik@sha256:119593452dd9f1bef5a0eb4a1bd19c5bc3924192b20f9430b4fe7d18ec5f0460
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **12.5 KB (12512 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1f3ad9996d63d9261b0e82a46428106c9a11419affcdaf5b043143c148e18210`

```dockerfile
```

-	Layers:
	-	`sha256:444c4009fe6e2c859622b71cbb8c27073ce16826c977ea23c37e158aab7e9135`  
		Last Modified: Mon, 07 Dec 2026 19:37:22 GMT  
		Size: 12.5 KB (12512 bytes)  
		MIME: application/vnd.in-toto+json

### `traefik:mimolette` - linux; arm64 variant v8

```console
$ docker pull traefik@sha256:aee716073a7d864d2de00828406f30ab09e9a763f2c0852e8f5b95fc07594e67
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **49.3 MB (49288081 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1494d52d661055a8837e10151e49832a17f8622a35f1979e9169ffa8d1832a83`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["traefik"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:31 GMT
ADD alpine-minirootfs-3.24.4-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:31 GMT
CMD ["/bin/sh"]
# Mon, 07 Dec 2026 19:36:37 GMT
RUN apk --no-cache add ca-certificates tzdata # buildkit
# Mon, 07 Dec 2026 19:37:16 GMT
RUN set -ex; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		armhf) arch='armv6' ;;         armv7) arch='armv7' ;; 		aarch64) arch='arm64' ;; 		x86_64) arch='amd64' ;; 		riscv64) arch='riscv64' ;; 		s390x) arch='s390x' ;; 		ppc64le) arch='ppc64le' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget --quiet -O /tmp/traefik.tar.gz "https://github.com/traefik/traefik/releases/download/v2.11.65/traefik_v2.11.65_linux_$arch.tar.gz"; 	tar xzvf /tmp/traefik.tar.gz -C /usr/local/bin traefik; 	rm -f /tmp/traefik.tar.gz; 	chmod +x /usr/local/bin/traefik # buildkit
# Mon, 07 Dec 2026 19:37:16 GMT
COPY entrypoint.sh / # buildkit
# Mon, 07 Dec 2026 19:37:16 GMT
EXPOSE map[80/tcp:{}]
# Mon, 07 Dec 2026 19:37:16 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Mon, 07 Dec 2026 19:37:16 GMT
CMD ["traefik"]
# Mon, 07 Dec 2026 19:37:16 GMT
LABEL org.opencontainers.image.vendor=Traefik Labs org.opencontainers.image.url=https://traefik.io org.opencontainers.image.source=https://github.com/traefik/traefik org.opencontainers.image.title=Traefik org.opencontainers.image.description=A modern reverse-proxy org.opencontainers.image.version=v2.11.65 org.opencontainers.image.documentation=https://docs.traefik.io
```

-	Layers:
	-	`sha256:b90627b8f4292fd3cb63f0f27f0b11c37f04ba88ef3b78d4948ea0ace18c85e9`  
		Last Modified: Thu, 05 Nov 2026 18:00:38 GMT  
		Size: 4.2 MB (4190595 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:72d6cefa542d8f8b029ae3f764436141f47a5274a2d2cfed259a5fbb99c3a34c`  
		Last Modified: Mon, 07 Dec 2026 19:37:04 GMT  
		Size: 415.6 KB (415551 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1059a510193a80fc2700a2394b37ecf54fbcb60c864482e629f6004d34d2d783`  
		Last Modified: Mon, 07 Dec 2026 19:37:39 GMT  
		Size: 44.7 MB (44681566 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:32f05bf28b7942d8dd7efb323316307c82513c7b40593f494fa9bd699a425129`  
		Last Modified: Mon, 07 Dec 2026 19:37:37 GMT  
		Size: 369.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `traefik:mimolette` - unknown; unknown

```console
$ docker pull traefik@sha256:39056ab1784eded670e3280ce0e4b7792d2ce937daf78ea0483265b1efdc1d0f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **857.2 KB (857238 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cfe577b6fad946964a33959af6ebf7b5973ece330e5c026cdeb619a337d6f5ac`

```dockerfile
```

-	Layers:
	-	`sha256:f1e74c57cc36ed6a3c99bd20d0964886f03e52342147d424dc1f12aef8a21702`  
		Last Modified: Mon, 07 Dec 2026 19:37:37 GMT  
		Size: 844.5 KB (844473 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a0037e11ea8f7ba60bea3b72ffb7036ad9b9dde2da40848e69da98cd5ee4d30b`  
		Last Modified: Mon, 07 Dec 2026 19:37:37 GMT  
		Size: 12.8 KB (12765 bytes)  
		MIME: application/vnd.in-toto+json

### `traefik:mimolette` - linux; ppc64le

```console
$ docker pull traefik@sha256:60eea9dc8b5545590eb2c416aaf0e7cae5fc79d13b7512d2ee90d651f61aa2bb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **47.8 MB (47825974 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fe262764479ed1340fddaeedf1a932a04a70b9dc44c1171229ba31f0dad83228`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["traefik"]`

```dockerfile
# Thu, 05 Nov 2026 20:43:48 GMT
ADD alpine-minirootfs-3.24.4-ppc64le.tar.gz / # buildkit
# Thu, 05 Nov 2026 20:43:48 GMT
CMD ["/bin/sh"]
# Mon, 07 Dec 2026 19:36:00 GMT
RUN apk --no-cache add ca-certificates tzdata # buildkit
# Mon, 07 Dec 2026 19:37:21 GMT
RUN set -ex; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		armhf) arch='armv6' ;;         armv7) arch='armv7' ;; 		aarch64) arch='arm64' ;; 		x86_64) arch='amd64' ;; 		riscv64) arch='riscv64' ;; 		s390x) arch='s390x' ;; 		ppc64le) arch='ppc64le' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget --quiet -O /tmp/traefik.tar.gz "https://github.com/traefik/traefik/releases/download/v2.11.65/traefik_v2.11.65_linux_$arch.tar.gz"; 	tar xzvf /tmp/traefik.tar.gz -C /usr/local/bin traefik; 	rm -f /tmp/traefik.tar.gz; 	chmod +x /usr/local/bin/traefik # buildkit
# Mon, 07 Dec 2026 19:37:22 GMT
COPY entrypoint.sh / # buildkit
# Mon, 07 Dec 2026 19:37:22 GMT
EXPOSE map[80/tcp:{}]
# Mon, 07 Dec 2026 19:37:22 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Mon, 07 Dec 2026 19:37:22 GMT
CMD ["traefik"]
# Mon, 07 Dec 2026 19:37:22 GMT
LABEL org.opencontainers.image.vendor=Traefik Labs org.opencontainers.image.url=https://traefik.io org.opencontainers.image.source=https://github.com/traefik/traefik org.opencontainers.image.title=Traefik org.opencontainers.image.description=A modern reverse-proxy org.opencontainers.image.version=v2.11.65 org.opencontainers.image.documentation=https://docs.traefik.io
```

-	Layers:
	-	`sha256:63173c91ecfa1a1b450c7163702444fba0c00b8e569a0f194cae56e03a995608`  
		Last Modified: Thu, 05 Nov 2026 20:43:59 GMT  
		Size: 3.8 MB (3821920 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fe32879777e336470b3b1dbab579540165148917fef9a5d8084a462789b5a57d`  
		Last Modified: Mon, 07 Dec 2026 19:36:59 GMT  
		Size: 416.1 KB (416069 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0fdea7d863f3fe6fd410d51e8c9e909154e050a5ac1da766d11ee6a7eeab6b19`  
		Last Modified: Mon, 07 Dec 2026 19:38:08 GMT  
		Size: 43.6 MB (43587616 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2a505ba1e5fb0ed698e6e99c02b383887316ab2157f0d96a75aa16284bf3be32`  
		Last Modified: Mon, 07 Dec 2026 19:38:07 GMT  
		Size: 369.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `traefik:mimolette` - unknown; unknown

```console
$ docker pull traefik@sha256:7a72e95082864f5bcee5383460f248b9d151daaf595784457eedd9dc5a79154e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **857.1 KB (857106 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f6d03533f7cc3663f58e00468bbae5f4185d2aca31e8e10366d758cac40083ee`

```dockerfile
```

-	Layers:
	-	`sha256:9830f2c294e0161c3f1c8c7ece50a3259d88541ac5ed938f8e3a43ea49f50961`  
		Last Modified: Mon, 07 Dec 2026 19:38:07 GMT  
		Size: 844.4 KB (844432 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3686f37471255b076f5093ffb13e4dea51fb385bb5fce27522f84c9757abbf41`  
		Last Modified: Mon, 07 Dec 2026 19:38:07 GMT  
		Size: 12.7 KB (12674 bytes)  
		MIME: application/vnd.in-toto+json

### `traefik:mimolette` - linux; riscv64

```console
$ docker pull traefik@sha256:1136d229cd7cd95cb32f049c2cabdf8a26d2812d241d2ab445713de647f269f5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **52.6 MB (52593051 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:035e0de84197454557085f720fb6e7e901af3aba9eb68bc7dc805d1f8f44f4e5`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["traefik"]`

```dockerfile
# Sun, 08 Nov 2026 12:33:46 GMT
ADD alpine-minirootfs-3.24.4-riscv64.tar.gz / # buildkit
# Sun, 08 Nov 2026 12:33:46 GMT
CMD ["/bin/sh"]
# Mon, 07 Dec 2026 19:37:19 GMT
RUN apk --no-cache add ca-certificates tzdata # buildkit
# Mon, 07 Dec 2026 19:50:02 GMT
RUN set -ex; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		armhf) arch='armv6' ;;         armv7) arch='armv7' ;; 		aarch64) arch='arm64' ;; 		x86_64) arch='amd64' ;; 		riscv64) arch='riscv64' ;; 		s390x) arch='s390x' ;; 		ppc64le) arch='ppc64le' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget --quiet -O /tmp/traefik.tar.gz "https://github.com/traefik/traefik/releases/download/v2.11.65/traefik_v2.11.65_linux_$arch.tar.gz"; 	tar xzvf /tmp/traefik.tar.gz -C /usr/local/bin traefik; 	rm -f /tmp/traefik.tar.gz; 	chmod +x /usr/local/bin/traefik # buildkit
# Mon, 07 Dec 2026 19:50:02 GMT
COPY entrypoint.sh / # buildkit
# Mon, 07 Dec 2026 19:50:02 GMT
EXPOSE map[80/tcp:{}]
# Mon, 07 Dec 2026 19:50:02 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Mon, 07 Dec 2026 19:50:02 GMT
CMD ["traefik"]
# Mon, 07 Dec 2026 19:50:02 GMT
LABEL org.opencontainers.image.vendor=Traefik Labs org.opencontainers.image.url=https://traefik.io org.opencontainers.image.source=https://github.com/traefik/traefik org.opencontainers.image.title=Traefik org.opencontainers.image.description=A modern reverse-proxy org.opencontainers.image.version=v2.11.65 org.opencontainers.image.documentation=https://docs.traefik.io
```

-	Layers:
	-	`sha256:248497acdc975d47d1d576f068cfa311688b2fc870a859b6631b3538b043c70e`  
		Last Modified: Sun, 08 Nov 2026 12:34:20 GMT  
		Size: 3.6 MB (3580610 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:89de1ac074b1d074adeb8ff1079ffeba407bdcac8adc04e63181a150f80c1344`  
		Last Modified: Mon, 07 Dec 2026 19:42:14 GMT  
		Size: 412.5 KB (412528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ef0b97e87dd636a14ad667aad82d52a4768ea6b614096b485ef48cbd768c4003`  
		Last Modified: Mon, 07 Dec 2026 19:54:09 GMT  
		Size: 48.6 MB (48599544 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ba76ecc2ffc0be759ae6888e5861d8ef170d8e7283f82d8158ef8c1c3a4ed3c0`  
		Last Modified: Mon, 07 Dec 2026 19:54:01 GMT  
		Size: 369.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `traefik:mimolette` - unknown; unknown

```console
$ docker pull traefik@sha256:8969e3cc34a7023f4ff20122bd3690e53ea20c97d40830845ccb17ae6da13386
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **857.1 KB (857102 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fe1878059e5d676a5f86959d41243e4ac927b2905ac2aa2a758d3036dfa268f6`

```dockerfile
```

-	Layers:
	-	`sha256:0567b38d98ffcef4d5bcebc82ea5653e33294a23dbcc1b03ec1070bfd31e4455`  
		Last Modified: Mon, 07 Dec 2026 19:54:02 GMT  
		Size: 844.4 KB (844428 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:bbc776076239175e12c510c7a6e96f5b1350afc4db44a06520d6300e1ab947d6`  
		Last Modified: Mon, 07 Dec 2026 19:54:02 GMT  
		Size: 12.7 KB (12674 bytes)  
		MIME: application/vnd.in-toto+json

### `traefik:mimolette` - linux; s390x

```console
$ docker pull traefik@sha256:50c7166ce50bee2e3c57f3fa0170e0c9da7e4b0187cd6ecbde611611a452ca61
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **52.8 MB (52795511 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:584e77909f6f20b737a21dbe71cf46945195f77c6f2399979b35c3503c7078a2`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["traefik"]`

```dockerfile
# Thu, 05 Nov 2026 17:59:34 GMT
ADD alpine-minirootfs-3.24.4-s390x.tar.gz / # buildkit
# Thu, 05 Nov 2026 17:59:34 GMT
CMD ["/bin/sh"]
# Mon, 07 Dec 2026 19:35:49 GMT
RUN apk --no-cache add ca-certificates tzdata # buildkit
# Mon, 07 Dec 2026 19:35:52 GMT
RUN set -ex; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		armhf) arch='armv6' ;;         armv7) arch='armv7' ;; 		aarch64) arch='arm64' ;; 		x86_64) arch='amd64' ;; 		riscv64) arch='riscv64' ;; 		s390x) arch='s390x' ;; 		ppc64le) arch='ppc64le' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget --quiet -O /tmp/traefik.tar.gz "https://github.com/traefik/traefik/releases/download/v2.11.65/traefik_v2.11.65_linux_$arch.tar.gz"; 	tar xzvf /tmp/traefik.tar.gz -C /usr/local/bin traefik; 	rm -f /tmp/traefik.tar.gz; 	chmod +x /usr/local/bin/traefik # buildkit
# Mon, 07 Dec 2026 19:35:52 GMT
COPY entrypoint.sh / # buildkit
# Mon, 07 Dec 2026 19:35:52 GMT
EXPOSE map[80/tcp:{}]
# Mon, 07 Dec 2026 19:35:52 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Mon, 07 Dec 2026 19:35:52 GMT
CMD ["traefik"]
# Mon, 07 Dec 2026 19:35:52 GMT
LABEL org.opencontainers.image.vendor=Traefik Labs org.opencontainers.image.url=https://traefik.io org.opencontainers.image.source=https://github.com/traefik/traefik org.opencontainers.image.title=Traefik org.opencontainers.image.description=A modern reverse-proxy org.opencontainers.image.version=v2.11.65 org.opencontainers.image.documentation=https://docs.traefik.io
```

-	Layers:
	-	`sha256:f6c87f14eed8192c7e7f03f26f84cfe5203d90e32c61d885929f4567d4731497`  
		Last Modified: Thu, 05 Nov 2026 17:59:43 GMT  
		Size: 3.7 MB (3720670 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:075cd07391bdd464d965cea809eb8c7dfbbf8208a1fda46fec89340cce8540aa`  
		Last Modified: Mon, 07 Dec 2026 19:36:37 GMT  
		Size: 413.4 KB (413434 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a0f7856d5b74792cdf982cbf12802214270733a31a381289abee237620dc6b40`  
		Last Modified: Mon, 07 Dec 2026 19:36:38 GMT  
		Size: 48.7 MB (48661038 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:adaf0c94fbb439d5e8cbf9c2dcba367cbe761f299c1d451a715fc13e256759dc`  
		Last Modified: Mon, 07 Dec 2026 19:36:37 GMT  
		Size: 369.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `traefik:mimolette` - unknown; unknown

```console
$ docker pull traefik@sha256:e4176834a25be42baf25788a783d9c28059975a6a9eb83747047543c582eeada
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **857.0 KB (856985 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7031873a4ed7026328c6290c596a1e46b8e2858d64bc95c825386b445ec03c17`

```dockerfile
```

-	Layers:
	-	`sha256:43b865fcf1c74ebc4bc53cfee7bf93fdc6cb87e1efbc067ed669830accdbf1c9`  
		Last Modified: Mon, 07 Dec 2026 19:36:37 GMT  
		Size: 844.4 KB (844376 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:109d17a300bc3dfc23bb33c7e3d43d18cb8b83ca67386a19aa19d8e2c4c56ed5`  
		Last Modified: Mon, 07 Dec 2026 19:36:37 GMT  
		Size: 12.6 KB (12609 bytes)  
		MIME: application/vnd.in-toto+json
