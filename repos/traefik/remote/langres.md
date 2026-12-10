## `traefik:langres`

```console
$ docker pull traefik@sha256:cb7bf507198eb9f7f754c88bc90efa5367efba3b428e2452fe79f36668d8d0c9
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
$ docker pull traefik@sha256:0d3c135ae1cf51db3be9b6245972f08fd49811886c44f35e393cf2b25937a6a6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **55.5 MB (55513784 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cde6a4f2858958e7a28016288c34df4a21351725f0d51f4ebeaf7165bcb3ed4b`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["traefik"]`

```dockerfile
# Fri, 04 Dec 2026 01:25:37 GMT
ADD alpine-minirootfs-3.25.0-x86_64.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:25:37 GMT
CMD ["/bin/sh"]
# Thu, 10 Dec 2026 19:44:50 GMT
RUN apk --no-cache add ca-certificates tzdata # buildkit
# Thu, 10 Dec 2026 19:44:52 GMT
RUN set -ex; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		armhf) arch='armv6' ;;         armv7) arch='armv7' ;; 		aarch64) arch='arm64' ;; 		x86_64) arch='amd64' ;; 		riscv64) arch='riscv64' ;; 		s390x) arch='s390x' ;; 		ppc64le) arch='ppc64le' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget --quiet -O /tmp/traefik.tar.gz "https://github.com/traefik/traefik/releases/download/v3.7.22/traefik_v3.7.22_linux_$arch.tar.gz"; 	tar xzvf /tmp/traefik.tar.gz -C /usr/local/bin traefik; 	rm -f /tmp/traefik.tar.gz; 	chmod +x /usr/local/bin/traefik # buildkit
# Thu, 10 Dec 2026 19:44:52 GMT
COPY entrypoint.sh / # buildkit
# Thu, 10 Dec 2026 19:44:52 GMT
EXPOSE map[80/tcp:{}]
# Thu, 10 Dec 2026 19:44:52 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Thu, 10 Dec 2026 19:44:52 GMT
CMD ["traefik"]
# Thu, 10 Dec 2026 19:44:52 GMT
LABEL org.opencontainers.image.vendor=Traefik Labs org.opencontainers.image.url=https://traefik.io org.opencontainers.image.source=https://github.com/traefik/traefik org.opencontainers.image.title=Traefik org.opencontainers.image.description=A modern reverse-proxy org.opencontainers.image.version=v3.7.22 org.opencontainers.image.documentation=https://docs.traefik.io
```

-	Layers:
	-	`sha256:916b0eb93fdee80c2fba4dbe91e5d1bec47c7d8424a3a15ad7f7526b3032a30b`  
		Last Modified: Fri, 04 Dec 2026 01:25:41 GMT  
		Size: 3.9 MB (3870084 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fc5150e3eb4137fd6199f65ebf707f296f2002a38c99676b19af69dbc5d8ee6b`  
		Last Modified: Thu, 10 Dec 2026 19:45:15 GMT  
		Size: 412.0 KB (412040 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aa51cf3350980a796f023007d8ab695311964960a0d5bd750a9560f6b246ce16`  
		Last Modified: Thu, 10 Dec 2026 19:45:16 GMT  
		Size: 51.2 MB (51231291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0abb2424d397252bbf1af28ce438837c52ed2cf9742f4e24c2eb6b711430f442`  
		Last Modified: Thu, 10 Dec 2026 19:44:51 GMT  
		Size: 369.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `traefik:langres` - unknown; unknown

```console
$ docker pull traefik@sha256:ce6fc229ba3ad611dee4c019a63153114a3d215a451cbde011131286dad1d0f6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **847.6 KB (847628 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6df6cf2a3877186ef6c8c4314be02dbb1fe331f7cbf386e932b1dd04508be4dc`

```dockerfile
```

-	Layers:
	-	`sha256:9f1d67e540b2278c8f840cb486ecc3b1e309650f35a7efeadf1cc51bad22f9f5`  
		Last Modified: Thu, 10 Dec 2026 19:45:15 GMT  
		Size: 835.6 KB (835621 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:21979d03defc89457bf732012a6d2f13e407d8041423846818b25d12beb4ae0d`  
		Last Modified: Thu, 10 Dec 2026 19:45:15 GMT  
		Size: 12.0 KB (12007 bytes)  
		MIME: application/vnd.in-toto+json

### `traefik:langres` - linux; arm variant v6

```console
$ docker pull traefik@sha256:1bb4bcb07060a0b55cb42a3fc52820a155a0f86a560f9a6ebe12d720f074686c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **50.9 MB (50915756 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:05ae13e4af493fecf40c7e9b17a3916ed33973d7699926a10f9dd5df61a7f596`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["traefik"]`

```dockerfile
# Fri, 04 Dec 2026 01:22:38 GMT
ADD alpine-minirootfs-3.25.0-armhf.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:22:38 GMT
CMD ["/bin/sh"]
# Thu, 10 Dec 2026 19:43:58 GMT
RUN apk --no-cache add ca-certificates tzdata # buildkit
# Thu, 10 Dec 2026 19:44:23 GMT
RUN set -ex; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		armhf) arch='armv6' ;;         armv7) arch='armv7' ;; 		aarch64) arch='arm64' ;; 		x86_64) arch='amd64' ;; 		riscv64) arch='riscv64' ;; 		s390x) arch='s390x' ;; 		ppc64le) arch='ppc64le' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget --quiet -O /tmp/traefik.tar.gz "https://github.com/traefik/traefik/releases/download/v3.7.22/traefik_v3.7.22_linux_$arch.tar.gz"; 	tar xzvf /tmp/traefik.tar.gz -C /usr/local/bin traefik; 	rm -f /tmp/traefik.tar.gz; 	chmod +x /usr/local/bin/traefik # buildkit
# Thu, 10 Dec 2026 19:44:23 GMT
COPY entrypoint.sh / # buildkit
# Thu, 10 Dec 2026 19:44:23 GMT
EXPOSE map[80/tcp:{}]
# Thu, 10 Dec 2026 19:44:23 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Thu, 10 Dec 2026 19:44:23 GMT
CMD ["traefik"]
# Thu, 10 Dec 2026 19:44:23 GMT
LABEL org.opencontainers.image.vendor=Traefik Labs org.opencontainers.image.url=https://traefik.io org.opencontainers.image.source=https://github.com/traefik/traefik org.opencontainers.image.title=Traefik org.opencontainers.image.description=A modern reverse-proxy org.opencontainers.image.version=v3.7.22 org.opencontainers.image.documentation=https://docs.traefik.io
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
	-	`sha256:ea0844fcf95e7f04942ecda123365daf041a0791ec8dbc85bd0a82a6aae602d4`  
		Last Modified: Thu, 10 Dec 2026 19:44:33 GMT  
		Size: 46.9 MB (46923431 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3c2bb305af520f069a0bea96424863a8ad17538ec3990f37fca9864df7d53609`  
		Last Modified: Thu, 10 Dec 2026 19:44:32 GMT  
		Size: 369.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `traefik:langres` - unknown; unknown

```console
$ docker pull traefik@sha256:73149c046fe4cb3431297d7f21a4a98848c4b5f3eb98973652e7ea3c64e0b14d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.9 KB (11893 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cf0a9bca764aed226b78136c7e32f3185e14b38277bfc45ecc3e1d257646c7c7`

```dockerfile
```

-	Layers:
	-	`sha256:fe1c373f49a0ab38aa9db30501b6bd27af6e986e471ad6830ce4a0016f81a234`  
		Last Modified: Thu, 10 Dec 2026 19:44:32 GMT  
		Size: 11.9 KB (11893 bytes)  
		MIME: application/vnd.in-toto+json

### `traefik:langres` - linux; arm64 variant v8

```console
$ docker pull traefik@sha256:7c13a2d3a410f9975d5034608139ec78f46e01a87998dc5259f6c11edab593db
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **50.2 MB (50189040 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b65b1f731b68a9b6782bfcd5503a6dd8cbaf169e5318a8a70974c61a4edde516`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["traefik"]`

```dockerfile
# Fri, 04 Dec 2026 01:26:11 GMT
ADD alpine-minirootfs-3.25.0-aarch64.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:26:11 GMT
CMD ["/bin/sh"]
# Thu, 10 Dec 2026 20:06:51 GMT
RUN apk --no-cache add ca-certificates tzdata # buildkit
# Thu, 10 Dec 2026 20:06:54 GMT
RUN set -ex; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		armhf) arch='armv6' ;;         armv7) arch='armv7' ;; 		aarch64) arch='arm64' ;; 		x86_64) arch='amd64' ;; 		riscv64) arch='riscv64' ;; 		s390x) arch='s390x' ;; 		ppc64le) arch='ppc64le' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget --quiet -O /tmp/traefik.tar.gz "https://github.com/traefik/traefik/releases/download/v3.7.22/traefik_v3.7.22_linux_$arch.tar.gz"; 	tar xzvf /tmp/traefik.tar.gz -C /usr/local/bin traefik; 	rm -f /tmp/traefik.tar.gz; 	chmod +x /usr/local/bin/traefik # buildkit
# Thu, 10 Dec 2026 20:06:54 GMT
COPY entrypoint.sh / # buildkit
# Thu, 10 Dec 2026 20:06:54 GMT
EXPOSE map[80/tcp:{}]
# Thu, 10 Dec 2026 20:06:54 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Thu, 10 Dec 2026 20:06:54 GMT
CMD ["traefik"]
# Thu, 10 Dec 2026 20:06:54 GMT
LABEL org.opencontainers.image.vendor=Traefik Labs org.opencontainers.image.url=https://traefik.io org.opencontainers.image.source=https://github.com/traefik/traefik org.opencontainers.image.title=Traefik org.opencontainers.image.description=A modern reverse-proxy org.opencontainers.image.version=v3.7.22 org.opencontainers.image.documentation=https://docs.traefik.io
```

-	Layers:
	-	`sha256:9da433b04da59ef99c04cb4adb18de4b272fa6f5116efa4eb779876d95e50f39`  
		Last Modified: Fri, 04 Dec 2026 01:26:16 GMT  
		Size: 4.2 MB (4205320 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:594504295fa5a7369fcac37b47c3b530bcd083d644a65a9da16c0d21b517b7fa`  
		Last Modified: Thu, 10 Dec 2026 20:07:15 GMT  
		Size: 415.6 KB (415575 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eb59a37c0d51ecb6cc66e6df520f2a2b8bb80b020e31aeef7f0f36fd612f153c`  
		Last Modified: Thu, 10 Dec 2026 20:07:17 GMT  
		Size: 45.6 MB (45567777 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7319ca17c3ecd90bc96be5858c541d19a3139ba38980c5cb6ca007d4b54e8c09`  
		Last Modified: Thu, 10 Dec 2026 20:07:15 GMT  
		Size: 368.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `traefik:langres` - unknown; unknown

```console
$ docker pull traefik@sha256:da133addb978cb306114e1b546ddebf52182a96f5e76b33c444c43f29c1dd045
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **847.2 KB (847176 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0a81b678f3a58c73d263acdb9d05bbcc93fdee3dd282383e8762509c9d113389`

```dockerfile
```

-	Layers:
	-	`sha256:e03111b4369ccd092104db9950afa0b68fa4580eed0d717fd5ebfe305e872a63`  
		Last Modified: Thu, 10 Dec 2026 20:07:15 GMT  
		Size: 835.0 KB (835039 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:62581ffde08c5e0902132ecee58165443cda0ca7218237792c4750cac8179edc`  
		Last Modified: Thu, 10 Dec 2026 20:07:15 GMT  
		Size: 12.1 KB (12137 bytes)  
		MIME: application/vnd.in-toto+json

### `traefik:langres` - linux; ppc64le

```console
$ docker pull traefik@sha256:26ca5dcb0976842208b4b5cedca4352d63a1d8b5fbf937a177933f785da6b9d8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **48.6 MB (48607144 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2f3dae36b524a4f84e9b9d092e0262bb9c4b6b7507b700db9b711e688de315eb`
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
RUN set -ex; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		armhf) arch='armv6' ;;         armv7) arch='armv7' ;; 		aarch64) arch='arm64' ;; 		x86_64) arch='amd64' ;; 		riscv64) arch='riscv64' ;; 		s390x) arch='s390x' ;; 		ppc64le) arch='ppc64le' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget --quiet -O /tmp/traefik.tar.gz "https://github.com/traefik/traefik/releases/download/v3.7.22/traefik_v3.7.22_linux_$arch.tar.gz"; 	tar xzvf /tmp/traefik.tar.gz -C /usr/local/bin traefik; 	rm -f /tmp/traefik.tar.gz; 	chmod +x /usr/local/bin/traefik # buildkit
# Thu, 10 Dec 2026 19:42:50 GMT
COPY entrypoint.sh / # buildkit
# Thu, 10 Dec 2026 19:42:50 GMT
EXPOSE map[80/tcp:{}]
# Thu, 10 Dec 2026 19:42:50 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Thu, 10 Dec 2026 19:42:50 GMT
CMD ["traefik"]
# Thu, 10 Dec 2026 19:42:50 GMT
LABEL org.opencontainers.image.vendor=Traefik Labs org.opencontainers.image.url=https://traefik.io org.opencontainers.image.source=https://github.com/traefik/traefik org.opencontainers.image.title=Traefik org.opencontainers.image.description=A modern reverse-proxy org.opencontainers.image.version=v3.7.22 org.opencontainers.image.documentation=https://docs.traefik.io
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
	-	`sha256:b36f36b6a94ce9edff7c9b21558afe47ec9b2c912c8885474bb4cd5d84ff0985`  
		Last Modified: Thu, 10 Dec 2026 19:43:36 GMT  
		Size: 44.4 MB (44353480 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:561fd28ed49a3027673b2b4b237edb80f3727ea6b45f943c03883c235b89e61d`  
		Last Modified: Thu, 10 Dec 2026 19:43:34 GMT  
		Size: 368.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `traefik:langres` - unknown; unknown

```console
$ docker pull traefik@sha256:fb77cd632f36f3f76bebd7199559505828ad462ebffd03b0762691435e362270
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **847.1 KB (847069 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:708ed017baa78460345d599b6ec180ce1d9068b4017f94dc7a51425b8887ab4f`

```dockerfile
```

-	Layers:
	-	`sha256:30abe441990174bbabc39c22a16f2c2b8e810a481111746b332a5f74748ff15c`  
		Last Modified: Thu, 10 Dec 2026 19:43:34 GMT  
		Size: 835.0 KB (835010 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2aaa239dd18f32830e4c7ea1beef0211fcc46b20d65a4d1489e0f627013b11e8`  
		Last Modified: Thu, 10 Dec 2026 19:43:34 GMT  
		Size: 12.1 KB (12059 bytes)  
		MIME: application/vnd.in-toto+json

### `traefik:langres` - linux; riscv64

```console
$ docker pull traefik@sha256:24cb1fc18e8667de1451c83c46ec1a2855e7b09787bed56f9c63baada81dae89
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **53.2 MB (53225615 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ddbeecdbd68c19ccb208f06c99df0fade5a46125c2d0f9a1a42c31794284eaff`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["traefik"]`

```dockerfile
# Sun, 08 Nov 2026 12:33:46 GMT
ADD alpine-minirootfs-3.24.4-riscv64.tar.gz / # buildkit
# Sun, 08 Nov 2026 12:33:46 GMT
CMD ["/bin/sh"]
# Mon, 07 Dec 2026 19:37:19 GMT
RUN apk --no-cache add ca-certificates tzdata # buildkit
# Mon, 07 Dec 2026 19:44:27 GMT
RUN set -ex; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		armhf) arch='armv6' ;;         armv7) arch='armv7' ;; 		aarch64) arch='arm64' ;; 		x86_64) arch='amd64' ;; 		riscv64) arch='riscv64' ;; 		s390x) arch='s390x' ;; 		ppc64le) arch='ppc64le' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget --quiet -O /tmp/traefik.tar.gz "https://github.com/traefik/traefik/releases/download/v3.7.21/traefik_v3.7.21_linux_$arch.tar.gz"; 	tar xzvf /tmp/traefik.tar.gz -C /usr/local/bin traefik; 	rm -f /tmp/traefik.tar.gz; 	chmod +x /usr/local/bin/traefik # buildkit
# Mon, 07 Dec 2026 19:44:27 GMT
COPY entrypoint.sh / # buildkit
# Mon, 07 Dec 2026 19:44:27 GMT
EXPOSE map[80/tcp:{}]
# Mon, 07 Dec 2026 19:44:27 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Mon, 07 Dec 2026 19:44:27 GMT
CMD ["traefik"]
# Mon, 07 Dec 2026 19:44:27 GMT
LABEL org.opencontainers.image.vendor=Traefik Labs org.opencontainers.image.url=https://traefik.io org.opencontainers.image.source=https://github.com/traefik/traefik org.opencontainers.image.title=Traefik org.opencontainers.image.description=A modern reverse-proxy org.opencontainers.image.version=v3.7.21 org.opencontainers.image.documentation=https://docs.traefik.io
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
	-	`sha256:514eb7e064f2471d08d72bb73301d2306b20f39536aad78adfd57fbbacceb37f`  
		Last Modified: Mon, 07 Dec 2026 19:48:16 GMT  
		Size: 49.2 MB (49232108 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98a45c0cf189fc1973da1e6d23285629ea0b031462dfb8bf763895a900341ec4`  
		Last Modified: Mon, 07 Dec 2026 19:48:08 GMT  
		Size: 369.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `traefik:langres` - unknown; unknown

```console
$ docker pull traefik@sha256:ee481a51cddcf240dd806281da84f79b581f6730bb50c850ea22259dcb6a1ab7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **847.1 KB (847063 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:074afbf999015d2c4367fb01614457bac01020a8fb356ca69435f7131b5ec9d7`

```dockerfile
```

-	Layers:
	-	`sha256:e3c003caa70a2cea41b5f024f0e6131fb7cdbe1287b9f326108e04744fc217d7`  
		Last Modified: Mon, 07 Dec 2026 19:48:08 GMT  
		Size: 835.0 KB (835004 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c37a387b505fca18b96b87e14c8c133a04bf38e526b8939e116a2da4111d1af5`  
		Last Modified: Mon, 07 Dec 2026 19:48:08 GMT  
		Size: 12.1 KB (12059 bytes)  
		MIME: application/vnd.in-toto+json

### `traefik:langres` - linux; s390x

```console
$ docker pull traefik@sha256:12f3514980eae4c0e2279d8b317a5fe81c428ac63e0cac0f9cf1ab268fede2c2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **53.5 MB (53511730 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7ecf1cc41740cf06093f432e2ce95a4e11d3c256f29142dcd8d0051fb5aa0233`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["traefik"]`

```dockerfile
# Fri, 04 Dec 2026 02:02:01 GMT
ADD alpine-minirootfs-3.25.0-s390x.tar.gz / # buildkit
# Fri, 04 Dec 2026 02:02:01 GMT
CMD ["/bin/sh"]
# Thu, 10 Dec 2026 19:43:16 GMT
RUN apk --no-cache add ca-certificates tzdata # buildkit
# Thu, 10 Dec 2026 19:43:20 GMT
RUN set -ex; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		armhf) arch='armv6' ;;         armv7) arch='armv7' ;; 		aarch64) arch='arm64' ;; 		x86_64) arch='amd64' ;; 		riscv64) arch='riscv64' ;; 		s390x) arch='s390x' ;; 		ppc64le) arch='ppc64le' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget --quiet -O /tmp/traefik.tar.gz "https://github.com/traefik/traefik/releases/download/v3.7.22/traefik_v3.7.22_linux_$arch.tar.gz"; 	tar xzvf /tmp/traefik.tar.gz -C /usr/local/bin traefik; 	rm -f /tmp/traefik.tar.gz; 	chmod +x /usr/local/bin/traefik # buildkit
# Thu, 10 Dec 2026 19:43:21 GMT
COPY entrypoint.sh / # buildkit
# Thu, 10 Dec 2026 19:43:21 GMT
EXPOSE map[80/tcp:{}]
# Thu, 10 Dec 2026 19:43:21 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Thu, 10 Dec 2026 19:43:21 GMT
CMD ["traefik"]
# Thu, 10 Dec 2026 19:43:21 GMT
LABEL org.opencontainers.image.vendor=Traefik Labs org.opencontainers.image.url=https://traefik.io org.opencontainers.image.source=https://github.com/traefik/traefik org.opencontainers.image.title=Traefik org.opencontainers.image.description=A modern reverse-proxy org.opencontainers.image.version=v3.7.22 org.opencontainers.image.documentation=https://docs.traefik.io
```

-	Layers:
	-	`sha256:678dd8ae712dc370f8fc08deb563042dd55cacf36703086c9c76cd928e23b4f2`  
		Last Modified: Fri, 04 Dec 2026 02:02:55 GMT  
		Size: 3.7 MB (3729409 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2688ec0674a7c4936aeeefd802c9e484e9824de2b5514974654d1ad6d8ea9e8d`  
		Last Modified: Thu, 10 Dec 2026 19:44:13 GMT  
		Size: 413.4 KB (413430 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:566a25b92a27b572fbcc065a5839335d6545d3162c18455aae583cda7b414c71`  
		Last Modified: Thu, 10 Dec 2026 19:44:16 GMT  
		Size: 49.4 MB (49368522 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c708849ff573cceaa37613928aff3cab576039c8d3bdf665f6a1b9f37dfc7bbf`  
		Last Modified: Thu, 10 Dec 2026 19:44:14 GMT  
		Size: 369.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `traefik:langres` - unknown; unknown

```console
$ docker pull traefik@sha256:ad4bdd1c5cdfe38bd930ee00d3ba0ae901fb24bdfbb022bd0505f19b5bb586a8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **847.0 KB (846975 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fe3f2210314e17482eed57be31416df1f91511e6f0c976787e400f24cdf0127b`

```dockerfile
```

-	Layers:
	-	`sha256:3e73eb2a40e9ef81322448b5151f6d7f75e57465a99711a9af1b32fac5fd1450`  
		Last Modified: Thu, 10 Dec 2026 19:44:14 GMT  
		Size: 835.0 KB (834968 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:09ea322c8a66d3c64fe98fa4e914934c5e6bea9840150686a71cbfe45f32eab1`  
		Last Modified: Thu, 10 Dec 2026 19:44:14 GMT  
		Size: 12.0 KB (12007 bytes)  
		MIME: application/vnd.in-toto+json
