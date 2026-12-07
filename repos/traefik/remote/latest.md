## `traefik:latest`

```console
$ docker pull traefik@sha256:e7db1d52872c35deece0a5094549bd49ff8f63f940b88b92b9fc6a48a80c729a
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

### `traefik:latest` - linux; amd64

```console
$ docker pull traefik@sha256:e1d45b296671d073a266f249c184794d4eae5cfead1abdd91ac2625725f7cc97
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **64.3 MB (64285309 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7f52f7a355c2a691a2ac110f0a6b5a9eafad50056c38c0ae12ddad00e1fcafcd`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["traefik"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:28 GMT
ADD alpine-minirootfs-3.24.4-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:28 GMT
CMD ["/bin/sh"]
# Mon, 07 Dec 2026 19:35:23 GMT
RUN apk --no-cache add ca-certificates tzdata # buildkit
# Mon, 07 Dec 2026 19:35:26 GMT
RUN set -ex; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		armhf) arch='armv6' ;;         armv7) arch='armv7' ;; 		aarch64) arch='arm64' ;; 		x86_64) arch='amd64' ;; 		riscv64) arch='riscv64' ;; 		s390x) arch='s390x' ;; 		ppc64le) arch='ppc64le' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget --quiet -O /tmp/traefik.tar.gz "https://github.com/traefik/traefik/releases/download/v3.8.1/traefik_v3.8.1_linux_$arch.tar.gz"; 	tar xzvf /tmp/traefik.tar.gz -C /usr/local/bin traefik; 	rm -f /tmp/traefik.tar.gz; 	chmod +x /usr/local/bin/traefik # buildkit
# Mon, 07 Dec 2026 19:35:26 GMT
COPY entrypoint.sh / # buildkit
# Mon, 07 Dec 2026 19:35:26 GMT
EXPOSE map[80/tcp:{}]
# Mon, 07 Dec 2026 19:35:26 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Mon, 07 Dec 2026 19:35:26 GMT
CMD ["traefik"]
# Mon, 07 Dec 2026 19:35:26 GMT
LABEL org.opencontainers.image.vendor=Traefik Labs org.opencontainers.image.url=https://traefik.io org.opencontainers.image.source=https://github.com/traefik/traefik org.opencontainers.image.title=Traefik org.opencontainers.image.description=A modern reverse-proxy org.opencontainers.image.version=v3.8.1 org.opencontainers.image.documentation=https://docs.traefik.io
```

-	Layers:
	-	`sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17`  
		Last Modified: Thu, 05 Nov 2026 18:00:35 GMT  
		Size: 3.9 MB (3853673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aea2c3bb931f2d644a7aeb8bbd856de80375277670b30bf3786c8a9a6bbe54fb`  
		Last Modified: Mon, 07 Dec 2026 19:35:51 GMT  
		Size: 412.0 KB (412022 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a4b66413a4c66e758078df4239d8f81f7e2343a7d2d05f4db1e5e252748a11b7`  
		Last Modified: Mon, 07 Dec 2026 19:35:53 GMT  
		Size: 60.0 MB (60019245 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1ecbb2252e723b2b3716fafc919cd631891a0e2fc7e195f79c87319bd04c3ba2`  
		Last Modified: Mon, 07 Dec 2026 19:35:51 GMT  
		Size: 369.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `traefik:latest` - unknown; unknown

```console
$ docker pull traefik@sha256:7bec75acfc6797b39f7cc23b68157e421ea7764ef1a576d8142bafe3027a4ff5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **850.2 KB (850197 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0e47ee4e5ce20a3d9e08eba543f866f00459fb770c290acdbd8f152fa2dd8130`

```dockerfile
```

-	Layers:
	-	`sha256:1b2c94d0445e14f3b88c3af6f356f83dfdc1067ef16234a822d8d393822bd7dd`  
		Last Modified: Mon, 07 Dec 2026 19:35:51 GMT  
		Size: 837.3 KB (837320 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c0cb9384f6474ad02383a38797c0a85c953560ddb2badb5b5d1bdcf385ec507b`  
		Last Modified: Mon, 07 Dec 2026 19:35:51 GMT  
		Size: 12.9 KB (12877 bytes)  
		MIME: application/vnd.in-toto+json

### `traefik:latest` - linux; arm variant v6

```console
$ docker pull traefik@sha256:70be19bcb28c5c8b138dcde04eb549b069a5e10da778a6ffa79141d51136453a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **59.4 MB (59376190 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2ffaced1ff3eac8765129e7c7f0691f8d2c0d3d3d9ebbec374a1ccb360f7b4d8`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["traefik"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:33 GMT
ADD alpine-minirootfs-3.24.4-armhf.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:33 GMT
CMD ["/bin/sh"]
# Mon, 07 Dec 2026 19:36:47 GMT
RUN apk --no-cache add ca-certificates tzdata # buildkit
# Mon, 07 Dec 2026 19:36:51 GMT
RUN set -ex; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		armhf) arch='armv6' ;;         armv7) arch='armv7' ;; 		aarch64) arch='arm64' ;; 		x86_64) arch='amd64' ;; 		riscv64) arch='riscv64' ;; 		s390x) arch='s390x' ;; 		ppc64le) arch='ppc64le' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget --quiet -O /tmp/traefik.tar.gz "https://github.com/traefik/traefik/releases/download/v3.8.1/traefik_v3.8.1_linux_$arch.tar.gz"; 	tar xzvf /tmp/traefik.tar.gz -C /usr/local/bin traefik; 	rm -f /tmp/traefik.tar.gz; 	chmod +x /usr/local/bin/traefik # buildkit
# Mon, 07 Dec 2026 19:36:51 GMT
COPY entrypoint.sh / # buildkit
# Mon, 07 Dec 2026 19:36:51 GMT
EXPOSE map[80/tcp:{}]
# Mon, 07 Dec 2026 19:36:51 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Mon, 07 Dec 2026 19:36:51 GMT
CMD ["traefik"]
# Mon, 07 Dec 2026 19:36:51 GMT
LABEL org.opencontainers.image.vendor=Traefik Labs org.opencontainers.image.url=https://traefik.io org.opencontainers.image.source=https://github.com/traefik/traefik org.opencontainers.image.title=Traefik org.opencontainers.image.description=A modern reverse-proxy org.opencontainers.image.version=v3.8.1 org.opencontainers.image.documentation=https://docs.traefik.io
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
	-	`sha256:d097b9e07cbff745ea813a8f77bcde49209d9440df5a659c505cbd17a682dd17`  
		Last Modified: Mon, 07 Dec 2026 19:37:02 GMT  
		Size: 55.4 MB (55403677 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b7e206095ac1365f299962acffaaaae1fa0500be1adf5aefdcad5bf21303abf1`  
		Last Modified: Mon, 07 Dec 2026 19:37:00 GMT  
		Size: 369.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `traefik:latest` - unknown; unknown

```console
$ docker pull traefik@sha256:52ca434c059eb67da8070959b8dbb09f0b8c9a098b9dbc3391f47771066fa742
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **12.8 KB (12787 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cc7f37d110c464c7a28670c8dc248810f520a8ef176994e29d93f50c42ad665b`

```dockerfile
```

-	Layers:
	-	`sha256:860ea1e467f796e31897b0f419852e7d7c63a026011d17124ce9d141eda03e41`  
		Last Modified: Mon, 07 Dec 2026 19:37:00 GMT  
		Size: 12.8 KB (12787 bytes)  
		MIME: application/vnd.in-toto+json

### `traefik:latest` - linux; arm64 variant v8

```console
$ docker pull traefik@sha256:fa2ec494851c89032a4dcd60b4e7344202b2c149cb66da59a8ba5bfb0667019f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **58.3 MB (58293264 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4add254ef21d645f14eb452f043cc4126b682b10414d1d9e281fa73c9719621a`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["traefik"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:31 GMT
ADD alpine-minirootfs-3.24.4-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:31 GMT
CMD ["/bin/sh"]
# Mon, 07 Dec 2026 19:36:37 GMT
RUN apk --no-cache add ca-certificates tzdata # buildkit
# Mon, 07 Dec 2026 19:36:40 GMT
RUN set -ex; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		armhf) arch='armv6' ;;         armv7) arch='armv7' ;; 		aarch64) arch='arm64' ;; 		x86_64) arch='amd64' ;; 		riscv64) arch='riscv64' ;; 		s390x) arch='s390x' ;; 		ppc64le) arch='ppc64le' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget --quiet -O /tmp/traefik.tar.gz "https://github.com/traefik/traefik/releases/download/v3.8.1/traefik_v3.8.1_linux_$arch.tar.gz"; 	tar xzvf /tmp/traefik.tar.gz -C /usr/local/bin traefik; 	rm -f /tmp/traefik.tar.gz; 	chmod +x /usr/local/bin/traefik # buildkit
# Mon, 07 Dec 2026 19:36:40 GMT
COPY entrypoint.sh / # buildkit
# Mon, 07 Dec 2026 19:36:40 GMT
EXPOSE map[80/tcp:{}]
# Mon, 07 Dec 2026 19:36:40 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Mon, 07 Dec 2026 19:36:40 GMT
CMD ["traefik"]
# Mon, 07 Dec 2026 19:36:40 GMT
LABEL org.opencontainers.image.vendor=Traefik Labs org.opencontainers.image.url=https://traefik.io org.opencontainers.image.source=https://github.com/traefik/traefik org.opencontainers.image.title=Traefik org.opencontainers.image.description=A modern reverse-proxy org.opencontainers.image.version=v3.8.1 org.opencontainers.image.documentation=https://docs.traefik.io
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
	-	`sha256:87992da4d5c12a9635815d92c1ce8c8a2ed783c44792e07cc30580eaadb9d715`  
		Last Modified: Mon, 07 Dec 2026 19:37:05 GMT  
		Size: 53.7 MB (53686748 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8c4d5225c0fe5cc1cdd3c02d8ef08293e16dd0ab96b31e81fed13ffbbaf48d81`  
		Last Modified: Mon, 07 Dec 2026 19:37:04 GMT  
		Size: 370.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `traefik:latest` - unknown; unknown

```console
$ docker pull traefik@sha256:b8b6952386aa406f45e7628e7643b2e07d568059e4fee32e6932e8900664d962
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **849.8 KB (849818 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:321702ce3d20156a75f64ba9f502cdf22484d491d3680ae6ae52da495fa4c0d6`

```dockerfile
```

-	Layers:
	-	`sha256:90b0e0a78c3ef91232c80c822085673d09b30d1332643a554a5eb8aa38ba928a`  
		Last Modified: Mon, 07 Dec 2026 19:37:04 GMT  
		Size: 836.8 KB (836774 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:07b51fc4e7bd67797e54cbaec51ac4c01bd937554a11cb9981ecee9ef86e750c`  
		Last Modified: Mon, 07 Dec 2026 19:37:04 GMT  
		Size: 13.0 KB (13044 bytes)  
		MIME: application/vnd.in-toto+json

### `traefik:latest` - linux; ppc64le

```console
$ docker pull traefik@sha256:56291953d8f46630ed67ede3ece1c6e1a5deb5f3ddad3f2b869550f7a6a5dc21
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **56.8 MB (56770740 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:87f28e78cd904c0b5b08e8ef0bf94b146f178a824df8162d7bb99c9e8250f78e`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["traefik"]`

```dockerfile
# Thu, 05 Nov 2026 20:43:48 GMT
ADD alpine-minirootfs-3.24.4-ppc64le.tar.gz / # buildkit
# Thu, 05 Nov 2026 20:43:48 GMT
CMD ["/bin/sh"]
# Mon, 07 Dec 2026 19:36:00 GMT
RUN apk --no-cache add ca-certificates tzdata # buildkit
# Mon, 07 Dec 2026 19:36:07 GMT
RUN set -ex; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		armhf) arch='armv6' ;;         armv7) arch='armv7' ;; 		aarch64) arch='arm64' ;; 		x86_64) arch='amd64' ;; 		riscv64) arch='riscv64' ;; 		s390x) arch='s390x' ;; 		ppc64le) arch='ppc64le' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget --quiet -O /tmp/traefik.tar.gz "https://github.com/traefik/traefik/releases/download/v3.8.1/traefik_v3.8.1_linux_$arch.tar.gz"; 	tar xzvf /tmp/traefik.tar.gz -C /usr/local/bin traefik; 	rm -f /tmp/traefik.tar.gz; 	chmod +x /usr/local/bin/traefik # buildkit
# Mon, 07 Dec 2026 19:36:07 GMT
COPY entrypoint.sh / # buildkit
# Mon, 07 Dec 2026 19:36:07 GMT
EXPOSE map[80/tcp:{}]
# Mon, 07 Dec 2026 19:36:07 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Mon, 07 Dec 2026 19:36:07 GMT
CMD ["traefik"]
# Mon, 07 Dec 2026 19:36:07 GMT
LABEL org.opencontainers.image.vendor=Traefik Labs org.opencontainers.image.url=https://traefik.io org.opencontainers.image.source=https://github.com/traefik/traefik org.opencontainers.image.title=Traefik org.opencontainers.image.description=A modern reverse-proxy org.opencontainers.image.version=v3.8.1 org.opencontainers.image.documentation=https://docs.traefik.io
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
	-	`sha256:5a81187f45890fbf29961b251084852926fa68ac264874b48d9645970d144a69`  
		Last Modified: Mon, 07 Dec 2026 19:37:05 GMT  
		Size: 52.5 MB (52532382 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e757ce90a1ba402e4743670220ef7f5239b5b2b4824d99448d6cc838aa0364f3`  
		Last Modified: Mon, 07 Dec 2026 19:37:04 GMT  
		Size: 369.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `traefik:latest` - unknown; unknown

```console
$ docker pull traefik@sha256:2bdc7118e141f924ac5efdb3e645c2f7191847a9c42ca7b2a76a85074c2c886c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **849.7 KB (849674 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:66c8c7186f54d277f8679f3f3fadcd16c48800f64f0bcc40a9a73e46c73820ff`

```dockerfile
```

-	Layers:
	-	`sha256:95015272a94deef4514e625012d807acb17315d450b519a835e31cf18251a0ac`  
		Last Modified: Mon, 07 Dec 2026 19:37:04 GMT  
		Size: 836.7 KB (836727 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:08c0628159a6a41614e7c48cf088c0f6f104c05d863ede3bc4805222b9f7fd74`  
		Last Modified: Mon, 07 Dec 2026 19:37:03 GMT  
		Size: 12.9 KB (12947 bytes)  
		MIME: application/vnd.in-toto+json

### `traefik:latest` - linux; riscv64

```console
$ docker pull traefik@sha256:9486fe35dbbfdbdb345ad5b59eeed2c180310b282ec340753d065a3c67255b33
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **61.9 MB (61884818 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:77d6ab0c448181b28ed8d8f3aa3ff4be1a547fd44cab65a8a7555a221121877c`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["traefik"]`

```dockerfile
# Sun, 08 Nov 2026 12:33:46 GMT
ADD alpine-minirootfs-3.24.4-riscv64.tar.gz / # buildkit
# Sun, 08 Nov 2026 12:33:46 GMT
CMD ["/bin/sh"]
# Mon, 07 Dec 2026 19:37:19 GMT
RUN apk --no-cache add ca-certificates tzdata # buildkit
# Mon, 07 Dec 2026 19:37:33 GMT
RUN set -ex; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		armhf) arch='armv6' ;;         armv7) arch='armv7' ;; 		aarch64) arch='arm64' ;; 		x86_64) arch='amd64' ;; 		riscv64) arch='riscv64' ;; 		s390x) arch='s390x' ;; 		ppc64le) arch='ppc64le' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget --quiet -O /tmp/traefik.tar.gz "https://github.com/traefik/traefik/releases/download/v3.8.1/traefik_v3.8.1_linux_$arch.tar.gz"; 	tar xzvf /tmp/traefik.tar.gz -C /usr/local/bin traefik; 	rm -f /tmp/traefik.tar.gz; 	chmod +x /usr/local/bin/traefik # buildkit
# Mon, 07 Dec 2026 19:37:33 GMT
COPY entrypoint.sh / # buildkit
# Mon, 07 Dec 2026 19:37:33 GMT
EXPOSE map[80/tcp:{}]
# Mon, 07 Dec 2026 19:37:33 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Mon, 07 Dec 2026 19:37:33 GMT
CMD ["traefik"]
# Mon, 07 Dec 2026 19:37:33 GMT
LABEL org.opencontainers.image.vendor=Traefik Labs org.opencontainers.image.url=https://traefik.io org.opencontainers.image.source=https://github.com/traefik/traefik org.opencontainers.image.title=Traefik org.opencontainers.image.description=A modern reverse-proxy org.opencontainers.image.version=v3.8.1 org.opencontainers.image.documentation=https://docs.traefik.io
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
	-	`sha256:877ac3891d9452414c620e5ebcd58ed49e07e8e4c6f165d500e32eb5d40036e9`  
		Last Modified: Mon, 07 Dec 2026 19:42:23 GMT  
		Size: 57.9 MB (57891311 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:738c241cbab12c3b1d1254a8423c797dac7e080e1b085a7ac1d83f08d787f174`  
		Last Modified: Mon, 07 Dec 2026 19:42:14 GMT  
		Size: 369.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `traefik:latest` - unknown; unknown

```console
$ docker pull traefik@sha256:bda31a741946e7fb24899bb80ae4bc94c16f0ed55e79393ab44180ddb8796382
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **849.7 KB (849670 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:87e98e4fd0be2a13bf60cb24e5410fb2dec88cc4a89f812d1dffb1cd1491daec`

```dockerfile
```

-	Layers:
	-	`sha256:42e4fcd93b4bb3334c41a72a4b1824cd5307f02f009585e9f522883ff80e0987`  
		Last Modified: Mon, 07 Dec 2026 19:42:14 GMT  
		Size: 836.7 KB (836723 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b5ee1f2b46a3f02d2108efbab3d69ee667a1596d97e340854c4a19a5eff1f2a1`  
		Last Modified: Mon, 07 Dec 2026 19:42:14 GMT  
		Size: 12.9 KB (12947 bytes)  
		MIME: application/vnd.in-toto+json

### `traefik:latest` - linux; s390x

```console
$ docker pull traefik@sha256:5970de6f1446cf2883faa0ef42abc72cff81cc7d6c655cebcec08787c5dd43fc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **62.2 MB (62201004 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c4df1c565b757316c079f18a120a72c487670d2e4ecd147baabe73339a7412fa`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["traefik"]`

```dockerfile
# Thu, 05 Nov 2026 17:59:34 GMT
ADD alpine-minirootfs-3.24.4-s390x.tar.gz / # buildkit
# Thu, 05 Nov 2026 17:59:34 GMT
CMD ["/bin/sh"]
# Mon, 07 Dec 2026 19:35:48 GMT
RUN apk --no-cache add ca-certificates tzdata # buildkit
# Mon, 07 Dec 2026 19:35:51 GMT
RUN set -ex; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		armhf) arch='armv6' ;;         armv7) arch='armv7' ;; 		aarch64) arch='arm64' ;; 		x86_64) arch='amd64' ;; 		riscv64) arch='riscv64' ;; 		s390x) arch='s390x' ;; 		ppc64le) arch='ppc64le' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget --quiet -O /tmp/traefik.tar.gz "https://github.com/traefik/traefik/releases/download/v3.8.1/traefik_v3.8.1_linux_$arch.tar.gz"; 	tar xzvf /tmp/traefik.tar.gz -C /usr/local/bin traefik; 	rm -f /tmp/traefik.tar.gz; 	chmod +x /usr/local/bin/traefik # buildkit
# Mon, 07 Dec 2026 19:35:51 GMT
COPY entrypoint.sh / # buildkit
# Mon, 07 Dec 2026 19:35:51 GMT
EXPOSE map[80/tcp:{}]
# Mon, 07 Dec 2026 19:35:51 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Mon, 07 Dec 2026 19:35:51 GMT
CMD ["traefik"]
# Mon, 07 Dec 2026 19:35:51 GMT
LABEL org.opencontainers.image.vendor=Traefik Labs org.opencontainers.image.url=https://traefik.io org.opencontainers.image.source=https://github.com/traefik/traefik org.opencontainers.image.title=Traefik org.opencontainers.image.description=A modern reverse-proxy org.opencontainers.image.version=v3.8.1 org.opencontainers.image.documentation=https://docs.traefik.io
```

-	Layers:
	-	`sha256:f6c87f14eed8192c7e7f03f26f84cfe5203d90e32c61d885929f4567d4731497`  
		Last Modified: Thu, 05 Nov 2026 17:59:43 GMT  
		Size: 3.7 MB (3720670 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dd641c420d57e4559083c77db64f7039ec257f33da084694a4708bb3bdf4a318`  
		Last Modified: Mon, 07 Dec 2026 19:36:43 GMT  
		Size: 413.4 KB (413420 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ebed0cebb71b2b9d89467f5aeda80aa47459be7f3748919714ecefc8aab01365`  
		Last Modified: Mon, 07 Dec 2026 19:36:44 GMT  
		Size: 58.1 MB (58066545 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f48cd40b592aa528947f460a20e35b13731dc5aca879c04a0346b6674ff925b8`  
		Last Modified: Mon, 07 Dec 2026 19:36:43 GMT  
		Size: 369.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `traefik:latest` - unknown; unknown

```console
$ docker pull traefik@sha256:c4e5afdbb062acece4c3871ace2c62317dc508dadd9379d7c5bce5337cffd2ed
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **849.5 KB (849546 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:acc0ab8b7cc8d8917148f4bdf998741a2f30a6ac30cf91d233f896a5f05e3d92`

```dockerfile
```

-	Layers:
	-	`sha256:de15e5a50d0441dda793517781e62fc557cbfc6158283a4790767a13eee4b45d`  
		Last Modified: Mon, 07 Dec 2026 19:36:43 GMT  
		Size: 836.7 KB (836669 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0564272ba012b42788d3ecd15627cb9d2a44101b2923d7b0963b55f9c317f6a2`  
		Last Modified: Mon, 07 Dec 2026 19:36:43 GMT  
		Size: 12.9 KB (12877 bytes)  
		MIME: application/vnd.in-toto+json
