## `traefik:salers`

```console
$ docker pull traefik@sha256:86457ad26c771ac4735b04cf205f0f05b0ec4fb16fb1018f6f2f031d20410e9a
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
$ docker pull traefik@sha256:8d8a2877818d02eeb15028333d95c365ee7093d01c11838b54a3b42471d4afbb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **58.6 MB (58600782 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3992c801fa7f0c4323f43df7dee22f724fd99590ee2f5d7a32eddf33bf3237b3`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["traefik"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:42 GMT
ADD alpine-minirootfs-3.25.1-aarch64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:42 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:25:09 GMT
RUN apk --no-cache add ca-certificates tzdata # buildkit
# Wed, 16 Dec 2026 02:25:12 GMT
RUN set -ex; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		armhf) arch='armv6' ;;         armv7) arch='armv7' ;; 		aarch64) arch='arm64' ;; 		x86_64) arch='amd64' ;; 		riscv64) arch='riscv64' ;; 		s390x) arch='s390x' ;; 		ppc64le) arch='ppc64le' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget --quiet -O /tmp/traefik.tar.gz "https://github.com/traefik/traefik/releases/download/v3.8.2/traefik_v3.8.2_linux_$arch.tar.gz"; 	tar xzvf /tmp/traefik.tar.gz -C /usr/local/bin traefik; 	rm -f /tmp/traefik.tar.gz; 	chmod +x /usr/local/bin/traefik # buildkit
# Wed, 16 Dec 2026 02:25:12 GMT
COPY entrypoint.sh / # buildkit
# Wed, 16 Dec 2026 02:25:12 GMT
EXPOSE map[80/tcp:{}]
# Wed, 16 Dec 2026 02:25:12 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 16 Dec 2026 02:25:12 GMT
CMD ["traefik"]
# Wed, 16 Dec 2026 02:25:12 GMT
LABEL org.opencontainers.image.vendor=Traefik Labs org.opencontainers.image.url=https://traefik.io org.opencontainers.image.source=https://github.com/traefik/traefik org.opencontainers.image.title=Traefik org.opencontainers.image.description=A modern reverse-proxy org.opencontainers.image.version=v3.8.2 org.opencontainers.image.documentation=https://docs.traefik.io
```

-	Layers:
	-	`sha256:a41bd753a09b7ed72d1914aefb9f61000832301f2027d58baee9489242c1d0cb`  
		Last Modified: Wed, 16 Dec 2026 01:13:48 GMT  
		Size: 4.2 MB (4209212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ff9f83f800657f915974761f4ea0b3592ec1636493a3430d3b40edb1b0eedec9`  
		Last Modified: Wed, 16 Dec 2026 02:25:46 GMT  
		Size: 415.6 KB (415590 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f2fcad0fd3f09d6a74f1594ee47ad4993969c457e71456ac743778a6d7881ecc`  
		Last Modified: Wed, 16 Dec 2026 02:25:48 GMT  
		Size: 54.0 MB (53975611 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:66a1b6a971dfeb9a127b4b1ae114a6ecbb089bffb15c0f32c25969780481c181`  
		Last Modified: Wed, 16 Dec 2026 02:25:46 GMT  
		Size: 369.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `traefik:salers` - unknown; unknown

```console
$ docker pull traefik@sha256:c1a9415378c619b7cbee9af7d17f9261d31a733c97299694ddcd14624b3fbfa0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.3 MB (1256997 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2a294c501fa2f47d0c6bce0a244b3b1260bc132b4a9411f635832ee858ead631`

```dockerfile
```

-	Layers:
	-	`sha256:29a6e0b98ad3cd0731e93fd16b449c455ed50e837960d9c051b9a4bb4e540cb4`  
		Last Modified: Wed, 16 Dec 2026 02:25:46 GMT  
		Size: 1.2 MB (1243953 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d6a9e0f276f0a922ca4e138a99a6640af36026d57e0a9e798b69e74447cec394`  
		Last Modified: Wed, 16 Dec 2026 02:25:46 GMT  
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
$ docker pull traefik@sha256:380973cca85486ae5d96f2eac04baf5d38d5fbce47cb118cf1729f82c1464454
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **62.1 MB (62060594 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:897ead3954ff183cbbd53c45f90bc771d71ad3ae6134df26b18a15fc4f85f91d`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["traefik"]`

```dockerfile
# Fri, 04 Dec 2026 03:17:46 GMT
ADD alpine-minirootfs-3.25.0-riscv64.tar.gz / # buildkit
# Fri, 04 Dec 2026 03:17:46 GMT
CMD ["/bin/sh"]
# Sat, 12 Dec 2026 13:30:34 GMT
RUN apk --no-cache add ca-certificates tzdata # buildkit
# Sat, 12 Dec 2026 13:30:49 GMT
RUN set -ex; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		armhf) arch='armv6' ;;         armv7) arch='armv7' ;; 		aarch64) arch='arm64' ;; 		x86_64) arch='amd64' ;; 		riscv64) arch='riscv64' ;; 		s390x) arch='s390x' ;; 		ppc64le) arch='ppc64le' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget --quiet -O /tmp/traefik.tar.gz "https://github.com/traefik/traefik/releases/download/v3.8.2/traefik_v3.8.2_linux_$arch.tar.gz"; 	tar xzvf /tmp/traefik.tar.gz -C /usr/local/bin traefik; 	rm -f /tmp/traefik.tar.gz; 	chmod +x /usr/local/bin/traefik # buildkit
# Sat, 12 Dec 2026 13:30:49 GMT
COPY entrypoint.sh / # buildkit
# Sat, 12 Dec 2026 13:30:49 GMT
EXPOSE map[80/tcp:{}]
# Sat, 12 Dec 2026 13:30:49 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Sat, 12 Dec 2026 13:30:49 GMT
CMD ["traefik"]
# Sat, 12 Dec 2026 13:30:49 GMT
LABEL org.opencontainers.image.vendor=Traefik Labs org.opencontainers.image.url=https://traefik.io org.opencontainers.image.source=https://github.com/traefik/traefik org.opencontainers.image.title=Traefik org.opencontainers.image.description=A modern reverse-proxy org.opencontainers.image.version=v3.8.2 org.opencontainers.image.documentation=https://docs.traefik.io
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
	-	`sha256:12771c2d8c1602752b1ff648c58b47349bf6f827f1cfe03a23c881372388c184`  
		Last Modified: Sat, 12 Dec 2026 13:35:58 GMT  
		Size: 58.1 MB (58051662 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4b3f5fadcbb1b498958537a7cb433ac49194d4937d0bb7ec69ae75930c969d1c`  
		Last Modified: Sat, 12 Dec 2026 13:35:49 GMT  
		Size: 369.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `traefik:salers` - unknown; unknown

```console
$ docker pull traefik@sha256:9fd7c1b9fea51acab535395c4b4aef8f1e5a7a8bd96b79986c063653745d1266
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **849.7 KB (849660 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:39990b1d83772289b330b259f72784137da123454042e1fcca791cdd5ec4b325`

```dockerfile
```

-	Layers:
	-	`sha256:5d5ba76193101a755f7db070a3db2f6e4a539166f0bccfceaa20f57d94a25a3e`  
		Last Modified: Sat, 12 Dec 2026 13:35:49 GMT  
		Size: 836.7 KB (836713 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2c3edc0e165461879c67d31722983269aac4bc2820d6a1cffe0a7cd1b3c44889`  
		Last Modified: Sat, 12 Dec 2026 13:35:49 GMT  
		Size: 12.9 KB (12947 bytes)  
		MIME: application/vnd.in-toto+json

### `traefik:salers` - linux; s390x

```console
$ docker pull traefik@sha256:64b2959afb1a69ed4d36b53a20482afa2a4be1ce475f9f8a52017db310384268
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **62.4 MB (62375159 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fc172be3fd208afaa808e562b12ea844ee85d353343929562b1140b15f32b663`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["traefik"]`

```dockerfile
# Wed, 16 Dec 2026 02:15:35 GMT
ADD alpine-minirootfs-3.25.1-s390x.tar.gz / # buildkit
# Wed, 16 Dec 2026 02:15:35 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 03:58:36 GMT
RUN apk --no-cache add ca-certificates tzdata # buildkit
# Wed, 16 Dec 2026 03:58:39 GMT
RUN set -ex; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		armhf) arch='armv6' ;;         armv7) arch='armv7' ;; 		aarch64) arch='arm64' ;; 		x86_64) arch='amd64' ;; 		riscv64) arch='riscv64' ;; 		s390x) arch='s390x' ;; 		ppc64le) arch='ppc64le' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget --quiet -O /tmp/traefik.tar.gz "https://github.com/traefik/traefik/releases/download/v3.8.2/traefik_v3.8.2_linux_$arch.tar.gz"; 	tar xzvf /tmp/traefik.tar.gz -C /usr/local/bin traefik; 	rm -f /tmp/traefik.tar.gz; 	chmod +x /usr/local/bin/traefik # buildkit
# Wed, 16 Dec 2026 03:58:39 GMT
COPY entrypoint.sh / # buildkit
# Wed, 16 Dec 2026 03:58:39 GMT
EXPOSE map[80/tcp:{}]
# Wed, 16 Dec 2026 03:58:39 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 16 Dec 2026 03:58:39 GMT
CMD ["traefik"]
# Wed, 16 Dec 2026 03:58:39 GMT
LABEL org.opencontainers.image.vendor=Traefik Labs org.opencontainers.image.url=https://traefik.io org.opencontainers.image.source=https://github.com/traefik/traefik org.opencontainers.image.title=Traefik org.opencontainers.image.description=A modern reverse-proxy org.opencontainers.image.version=v3.8.2 org.opencontainers.image.documentation=https://docs.traefik.io
```

-	Layers:
	-	`sha256:15783d4c87e5d41f0ea054b413517fb28d6f042d5ac99a8bc085e8977891c600`  
		Last Modified: Wed, 16 Dec 2026 02:15:54 GMT  
		Size: 3.7 MB (3733046 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6ab336123c6b72c9f448b486d3d42ad5e40aca13250672965a20357d35104c3a`  
		Last Modified: Wed, 16 Dec 2026 03:59:25 GMT  
		Size: 413.4 KB (413431 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:21a3eea080dccac5936f204717f9bfe711a896c66ff363dd8334ce6641d561fa`  
		Last Modified: Wed, 16 Dec 2026 03:59:26 GMT  
		Size: 58.2 MB (58228313 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:31b002161f6c80b67aa1f314b753451d732e621490508d022a82886baa34686f`  
		Last Modified: Wed, 16 Dec 2026 03:59:25 GMT  
		Size: 369.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `traefik:salers` - unknown; unknown

```console
$ docker pull traefik@sha256:39db4ce4aaa263e853cf86edd6f317aa75eb0202ebea5bf8db7dd61f3a0b1775
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.3 MB (1257472 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:243b1cb7c4fd776ff0338d54a522fba075c0bd8675f11363190546958b633f68`

```dockerfile
```

-	Layers:
	-	`sha256:6d2afbfe07421b4c2c74b4d2701f12e36d31db08d810fa0cdce24c8be0b81dac`  
		Last Modified: Wed, 16 Dec 2026 03:59:25 GMT  
		Size: 1.2 MB (1244595 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:06914f1c4afc81ae317fe47bf0f1f69fe3632b3b5972ee2fc814706703aa6199`  
		Last Modified: Wed, 16 Dec 2026 03:59:25 GMT  
		Size: 12.9 KB (12877 bytes)  
		MIME: application/vnd.in-toto+json
