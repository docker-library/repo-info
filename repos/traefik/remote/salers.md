## `traefik:salers`

```console
$ docker pull traefik@sha256:dfa0119fead67882b18e8395ddd0087434c2a7a4bd09352c5bc363072d4075ba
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

### `traefik:salers` - linux; amd64

```console
$ docker pull traefik@sha256:46854f008e3e93eddbaaa5c8becee4e69cae62a019455f155a4c995e8263c429
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **64.6 MB (64618094 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3fb5b34b9ac920f74e1c3ea798a84077fe459721d037f020f7068c4e2ff9f231`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["traefik"]`

```dockerfile
# Fri, 04 Dec 2026 01:25:37 GMT
ADD alpine-minirootfs-3.25.0-x86_64.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:25:37 GMT
CMD ["/bin/sh"]
# Thu, 10 Dec 2026 19:43:51 GMT
RUN apk --no-cache add ca-certificates tzdata # buildkit
# Thu, 10 Dec 2026 19:43:54 GMT
RUN set -ex; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		armhf) arch='armv6' ;;         armv7) arch='armv7' ;; 		aarch64) arch='arm64' ;; 		x86_64) arch='amd64' ;; 		riscv64) arch='riscv64' ;; 		s390x) arch='s390x' ;; 		ppc64le) arch='ppc64le' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget --quiet -O /tmp/traefik.tar.gz "https://github.com/traefik/traefik/releases/download/v3.8.2/traefik_v3.8.2_linux_$arch.tar.gz"; 	tar xzvf /tmp/traefik.tar.gz -C /usr/local/bin traefik; 	rm -f /tmp/traefik.tar.gz; 	chmod +x /usr/local/bin/traefik # buildkit
# Thu, 10 Dec 2026 19:43:54 GMT
COPY entrypoint.sh / # buildkit
# Thu, 10 Dec 2026 19:43:54 GMT
EXPOSE map[80/tcp:{}]
# Thu, 10 Dec 2026 19:43:54 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Thu, 10 Dec 2026 19:43:54 GMT
CMD ["traefik"]
# Thu, 10 Dec 2026 19:43:54 GMT
LABEL org.opencontainers.image.vendor=Traefik Labs org.opencontainers.image.url=https://traefik.io org.opencontainers.image.source=https://github.com/traefik/traefik org.opencontainers.image.title=Traefik org.opencontainers.image.description=A modern reverse-proxy org.opencontainers.image.version=v3.8.2 org.opencontainers.image.documentation=https://docs.traefik.io
```

-	Layers:
	-	`sha256:916b0eb93fdee80c2fba4dbe91e5d1bec47c7d8424a3a15ad7f7526b3032a30b`  
		Last Modified: Fri, 04 Dec 2026 01:25:41 GMT  
		Size: 3.9 MB (3870084 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:46931e667cf80c34f41dce4c7efa97612287dd629a53a16a99bd2283ab9032a4`  
		Last Modified: Thu, 10 Dec 2026 19:44:18 GMT  
		Size: 412.0 KB (412031 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:80698b3228f658c7da190f92027c86b411a4e8089c7da8a433af309e4f916084`  
		Last Modified: Thu, 10 Dec 2026 19:44:21 GMT  
		Size: 60.3 MB (60335611 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dd3768fafb0cf9f2886bf6d33d4c9cdbc95aa462772a39fa44d304da61fa2425`  
		Last Modified: Thu, 10 Dec 2026 19:44:18 GMT  
		Size: 368.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `traefik:salers` - unknown; unknown

```console
$ docker pull traefik@sha256:298f98d045f8fcf50c9f253356195463c0e9dbf71847d9c049e03747e99cbf95
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **850.2 KB (850187 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:291ee396754689a29f903a7c59eb066843c53f62c4ba7c530d7aabea768d068d`

```dockerfile
```

-	Layers:
	-	`sha256:2dfdaaf3900c29f28ba9f933df234c7faaa58e53a84120836eb50a2e7944efc6`  
		Last Modified: Thu, 10 Dec 2026 19:44:18 GMT  
		Size: 837.3 KB (837310 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9593936fee40f1164738ca95d838c9f64149ac1de5564a3bd179967265fbb478`  
		Last Modified: Thu, 10 Dec 2026 19:44:18 GMT  
		Size: 12.9 KB (12877 bytes)  
		MIME: application/vnd.in-toto+json

### `traefik:salers` - linux; arm variant v6

```console
$ docker pull traefik@sha256:4ad655c993749d6525520076bfe6948f75de1a7be1d7f788d9b932e03c48c71b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **59.6 MB (59563076 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c1917b2d7e3e1bfa591937251831d79b17d963c83a612dc7465b4a9fcd8704e4`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["traefik"]`

```dockerfile
# Fri, 04 Dec 2026 01:22:38 GMT
ADD alpine-minirootfs-3.25.0-armhf.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:22:38 GMT
CMD ["/bin/sh"]
# Thu, 10 Dec 2026 19:43:58 GMT
RUN apk --no-cache add ca-certificates tzdata # buildkit
# Thu, 10 Dec 2026 19:44:02 GMT
RUN set -ex; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		armhf) arch='armv6' ;;         armv7) arch='armv7' ;; 		aarch64) arch='arm64' ;; 		x86_64) arch='amd64' ;; 		riscv64) arch='riscv64' ;; 		s390x) arch='s390x' ;; 		ppc64le) arch='ppc64le' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget --quiet -O /tmp/traefik.tar.gz "https://github.com/traefik/traefik/releases/download/v3.8.2/traefik_v3.8.2_linux_$arch.tar.gz"; 	tar xzvf /tmp/traefik.tar.gz -C /usr/local/bin traefik; 	rm -f /tmp/traefik.tar.gz; 	chmod +x /usr/local/bin/traefik # buildkit
# Thu, 10 Dec 2026 19:44:02 GMT
COPY entrypoint.sh / # buildkit
# Thu, 10 Dec 2026 19:44:02 GMT
EXPOSE map[80/tcp:{}]
# Thu, 10 Dec 2026 19:44:02 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Thu, 10 Dec 2026 19:44:02 GMT
CMD ["traefik"]
# Thu, 10 Dec 2026 19:44:02 GMT
LABEL org.opencontainers.image.vendor=Traefik Labs org.opencontainers.image.url=https://traefik.io org.opencontainers.image.source=https://github.com/traefik/traefik org.opencontainers.image.title=Traefik org.opencontainers.image.description=A modern reverse-proxy org.opencontainers.image.version=v3.8.2 org.opencontainers.image.documentation=https://docs.traefik.io
```

-	Layers:
	-	`sha256:7826fd8f57d624bd9b2c5e0fc03978dd2a7b652f7faa676b6e31f9c9e5e50bc8`  
		Last Modified: Fri, 04 Dec 2026 01:22:42 GMT  
		Size: 3.6 MB (3578204 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cb94bdb83913baad97cee78016a4e1f23b82e292108c3c0fac8d48b6e2ff8ddc`  
		Last Modified: Thu, 10 Dec 2026 19:44:12 GMT  
		Size: 413.8 KB (413752 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8521df8287cf60a7f812bebb18e8992527ffaf433c2264f4729175f2dc8915b3`  
		Last Modified: Thu, 10 Dec 2026 19:44:14 GMT  
		Size: 55.6 MB (55570751 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:73339281451149373abc7da3e722ccfb68a852eaef605140166adc790d9f1863`  
		Last Modified: Thu, 10 Dec 2026 19:44:12 GMT  
		Size: 369.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `traefik:salers` - unknown; unknown

```console
$ docker pull traefik@sha256:5cb28b822a25bdbf3989a8bd16c55829a40d868b9a4157b450595780163b1ecb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **12.8 KB (12787 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ed99cd8cc83232ca26afa447a77589b70b963a546e958fac0719f3bb090d84c8`

```dockerfile
```

-	Layers:
	-	`sha256:e1e532932e12d74c7b3706dcf7cd952c5cf82affa3da377fb1f10c2c2faeff7a`  
		Last Modified: Thu, 10 Dec 2026 19:44:12 GMT  
		Size: 12.8 KB (12787 bytes)  
		MIME: application/vnd.in-toto+json

### `traefik:salers` - linux; arm64 variant v8

```console
$ docker pull traefik@sha256:d7cc61a685c485ff47423c43c4408e9f21ff50225ab86e42e96190074d80541b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **58.6 MB (58596875 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:917d1025cc244a06c5f69bc6b8bee4540a64465c0e2d6f3c9f14c982b182bfb7`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["traefik"]`

```dockerfile
# Fri, 04 Dec 2026 01:26:11 GMT
ADD alpine-minirootfs-3.25.0-aarch64.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:26:11 GMT
CMD ["/bin/sh"]
# Thu, 10 Dec 2026 20:06:49 GMT
RUN apk --no-cache add ca-certificates tzdata # buildkit
# Thu, 10 Dec 2026 20:06:53 GMT
RUN set -ex; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		armhf) arch='armv6' ;;         armv7) arch='armv7' ;; 		aarch64) arch='arm64' ;; 		x86_64) arch='amd64' ;; 		riscv64) arch='riscv64' ;; 		s390x) arch='s390x' ;; 		ppc64le) arch='ppc64le' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget --quiet -O /tmp/traefik.tar.gz "https://github.com/traefik/traefik/releases/download/v3.8.2/traefik_v3.8.2_linux_$arch.tar.gz"; 	tar xzvf /tmp/traefik.tar.gz -C /usr/local/bin traefik; 	rm -f /tmp/traefik.tar.gz; 	chmod +x /usr/local/bin/traefik # buildkit
# Thu, 10 Dec 2026 20:06:53 GMT
COPY entrypoint.sh / # buildkit
# Thu, 10 Dec 2026 20:06:53 GMT
EXPOSE map[80/tcp:{}]
# Thu, 10 Dec 2026 20:06:53 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Thu, 10 Dec 2026 20:06:53 GMT
CMD ["traefik"]
# Thu, 10 Dec 2026 20:06:53 GMT
LABEL org.opencontainers.image.vendor=Traefik Labs org.opencontainers.image.url=https://traefik.io org.opencontainers.image.source=https://github.com/traefik/traefik org.opencontainers.image.title=Traefik org.opencontainers.image.description=A modern reverse-proxy org.opencontainers.image.version=v3.8.2 org.opencontainers.image.documentation=https://docs.traefik.io
```

-	Layers:
	-	`sha256:9da433b04da59ef99c04cb4adb18de4b272fa6f5116efa4eb779876d95e50f39`  
		Last Modified: Fri, 04 Dec 2026 01:26:16 GMT  
		Size: 4.2 MB (4205320 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7cc527e9aaf443e1067c1a57f9b92023d5cf0631b47340f93aadc7a46ac97cef`  
		Last Modified: Thu, 10 Dec 2026 20:07:16 GMT  
		Size: 415.6 KB (415574 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:edab00e358921402f2d4429d123cd885f14985b24d79788db2f0134735cf0740`  
		Last Modified: Thu, 10 Dec 2026 20:07:18 GMT  
		Size: 54.0 MB (53975611 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4986a1c0c44c1a05c37b56b20599d0d43226b2b639485c61e860d746ff67fea4`  
		Last Modified: Thu, 10 Dec 2026 20:07:16 GMT  
		Size: 370.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `traefik:salers` - unknown; unknown

```console
$ docker pull traefik@sha256:1f231bf54075c1a4a66cdded0fb9819a45fd78b07948614e02e6bcd801491166
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **849.8 KB (849808 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dae98128133dc55b83bdec3f762b21b197d0c09b78c05b1b38d72175a5b036bd`

```dockerfile
```

-	Layers:
	-	`sha256:e76b0e983597c594a855465d2c335f12e0a381b98990b65fbf8b61a75bba523a`  
		Last Modified: Thu, 10 Dec 2026 20:07:16 GMT  
		Size: 836.8 KB (836764 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c43a9f79bcaade43e084dce121d56f3b632b43ce6e46b32418eab8210a9144e5`  
		Last Modified: Thu, 10 Dec 2026 20:07:16 GMT  
		Size: 13.0 KB (13044 bytes)  
		MIME: application/vnd.in-toto+json

### `traefik:salers` - linux; ppc64le

```console
$ docker pull traefik@sha256:94864063b80df3ce09472d8dc7d74608c95f840bacc6fff4cf741e2a41a38581
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **57.0 MB (56955220 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:de925af12e0e52ea9576d2f16aef3c4c5fa6ed60ac7dfd448757d1eb53ca08b2`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["traefik"]`

```dockerfile
# Fri, 04 Dec 2026 01:46:28 GMT
ADD alpine-minirootfs-3.25.0-ppc64le.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:46:28 GMT
CMD ["/bin/sh"]
# Thu, 10 Dec 2026 19:42:43 GMT
RUN apk --no-cache add ca-certificates tzdata # buildkit
# Thu, 10 Dec 2026 19:42:49 GMT
RUN set -ex; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		armhf) arch='armv6' ;;         armv7) arch='armv7' ;; 		aarch64) arch='arm64' ;; 		x86_64) arch='amd64' ;; 		riscv64) arch='riscv64' ;; 		s390x) arch='s390x' ;; 		ppc64le) arch='ppc64le' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget --quiet -O /tmp/traefik.tar.gz "https://github.com/traefik/traefik/releases/download/v3.8.2/traefik_v3.8.2_linux_$arch.tar.gz"; 	tar xzvf /tmp/traefik.tar.gz -C /usr/local/bin traefik; 	rm -f /tmp/traefik.tar.gz; 	chmod +x /usr/local/bin/traefik # buildkit
# Thu, 10 Dec 2026 19:42:50 GMT
COPY entrypoint.sh / # buildkit
# Thu, 10 Dec 2026 19:42:50 GMT
EXPOSE map[80/tcp:{}]
# Thu, 10 Dec 2026 19:42:50 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Thu, 10 Dec 2026 19:42:50 GMT
CMD ["traefik"]
# Thu, 10 Dec 2026 19:42:50 GMT
LABEL org.opencontainers.image.vendor=Traefik Labs org.opencontainers.image.url=https://traefik.io org.opencontainers.image.source=https://github.com/traefik/traefik org.opencontainers.image.title=Traefik org.opencontainers.image.description=A modern reverse-proxy org.opencontainers.image.version=v3.8.2 org.opencontainers.image.documentation=https://docs.traefik.io
```

-	Layers:
	-	`sha256:27566861a3922d00c54c643ab0ecde690b5e51cfc5481300eed1d56fdbc4a6d9`  
		Last Modified: Fri, 04 Dec 2026 01:46:40 GMT  
		Size: 3.8 MB (3837217 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:341efcca516b0f777775ab5eb856f790a691fbdd33484da82c739c3802892bbc`  
		Last Modified: Thu, 10 Dec 2026 19:43:34 GMT  
		Size: 416.1 KB (416079 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:69de29281448e7c53df75e189e5e957dd1640965f2884e69cde08c58a5756592`  
		Last Modified: Thu, 10 Dec 2026 19:43:41 GMT  
		Size: 52.7 MB (52701554 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:20da2faca5459c43b6099e0ecea5116752b71356ea936f099ee314155b5a01ea`  
		Last Modified: Thu, 10 Dec 2026 19:43:40 GMT  
		Size: 370.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `traefik:salers` - unknown; unknown

```console
$ docker pull traefik@sha256:c0ab9950d67ee68d2b46448340b28ab8dab4506758019509d34b4b39eaae8879
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **849.7 KB (849664 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b041b84217a7bc86d40328b360e07992da78732dddc0ce57509c99c0c7ff5fe9`

```dockerfile
```

-	Layers:
	-	`sha256:a70069f29ad7e03771106d2720094a524ef155b202193d5190481fe9ac0865f6`  
		Last Modified: Thu, 10 Dec 2026 19:43:40 GMT  
		Size: 836.7 KB (836717 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9f53f41e91b4594f322a1ec58d4f53437183b8703367f92b2c66a43db68e466c`  
		Last Modified: Thu, 10 Dec 2026 19:43:40 GMT  
		Size: 12.9 KB (12947 bytes)  
		MIME: application/vnd.in-toto+json

### `traefik:salers` - linux; riscv64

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

### `traefik:salers` - unknown; unknown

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

### `traefik:salers` - linux; s390x

```console
$ docker pull traefik@sha256:5ad99aedac27b9db20621793803a4aabef086b818f974cd83f2ed0420c748ddb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **62.4 MB (62371534 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:403c9484fc7faa1754aa27b774e70e5ccb3845b4675a68df2e090d4e0d57250f`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["traefik"]`

```dockerfile
# Fri, 04 Dec 2026 02:02:01 GMT
ADD alpine-minirootfs-3.25.0-s390x.tar.gz / # buildkit
# Fri, 04 Dec 2026 02:02:01 GMT
CMD ["/bin/sh"]
# Thu, 10 Dec 2026 19:43:11 GMT
RUN apk --no-cache add ca-certificates tzdata # buildkit
# Thu, 10 Dec 2026 19:43:15 GMT
RUN set -ex; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		armhf) arch='armv6' ;;         armv7) arch='armv7' ;; 		aarch64) arch='arm64' ;; 		x86_64) arch='amd64' ;; 		riscv64) arch='riscv64' ;; 		s390x) arch='s390x' ;; 		ppc64le) arch='ppc64le' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget --quiet -O /tmp/traefik.tar.gz "https://github.com/traefik/traefik/releases/download/v3.8.2/traefik_v3.8.2_linux_$arch.tar.gz"; 	tar xzvf /tmp/traefik.tar.gz -C /usr/local/bin traefik; 	rm -f /tmp/traefik.tar.gz; 	chmod +x /usr/local/bin/traefik # buildkit
# Thu, 10 Dec 2026 19:43:15 GMT
COPY entrypoint.sh / # buildkit
# Thu, 10 Dec 2026 19:43:15 GMT
EXPOSE map[80/tcp:{}]
# Thu, 10 Dec 2026 19:43:15 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Thu, 10 Dec 2026 19:43:15 GMT
CMD ["traefik"]
# Thu, 10 Dec 2026 19:43:15 GMT
LABEL org.opencontainers.image.vendor=Traefik Labs org.opencontainers.image.url=https://traefik.io org.opencontainers.image.source=https://github.com/traefik/traefik org.opencontainers.image.title=Traefik org.opencontainers.image.description=A modern reverse-proxy org.opencontainers.image.version=v3.8.2 org.opencontainers.image.documentation=https://docs.traefik.io
```

-	Layers:
	-	`sha256:678dd8ae712dc370f8fc08deb563042dd55cacf36703086c9c76cd928e23b4f2`  
		Last Modified: Fri, 04 Dec 2026 02:02:55 GMT  
		Size: 3.7 MB (3729409 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:78c4f14dac9a02d13545d48e285c760f795251d9ed43b3c352c1f40d853f6846`  
		Last Modified: Thu, 10 Dec 2026 19:44:14 GMT  
		Size: 413.4 KB (413442 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:424cd947fff9506026a6ca0dec13b3b7c462becb5dbda204bc0668175cf7ceca`  
		Last Modified: Thu, 10 Dec 2026 19:44:18 GMT  
		Size: 58.2 MB (58228314 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5735645fcc7247e9a8713a0ae9b22718a5e65dd396f65020939096ee8324c690`  
		Last Modified: Thu, 10 Dec 2026 19:44:13 GMT  
		Size: 369.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `traefik:salers` - unknown; unknown

```console
$ docker pull traefik@sha256:872f40421fcde5889f968c6b6f60a3fc4101102e425e9d0cf9346e2113d309b9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **849.5 KB (849536 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ce32f4237e6fe141c89bcda1e761cace34902fa01cf48f4d9a702fd78400b181`

```dockerfile
```

-	Layers:
	-	`sha256:ab2f48a13e4bc03bf5dfe1fdd2f9e1eab38ffd97a5c3d93d5cc91a793f122cfc`  
		Last Modified: Thu, 10 Dec 2026 19:44:14 GMT  
		Size: 836.7 KB (836659 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ff790a2bd274af8572d9f4bf165bb64f7efceb300be2b66708878058c223d7db`  
		Last Modified: Thu, 10 Dec 2026 19:44:14 GMT  
		Size: 12.9 KB (12877 bytes)  
		MIME: application/vnd.in-toto+json
