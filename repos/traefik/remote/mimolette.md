## `traefik:mimolette`

```console
$ docker pull traefik@sha256:1b4ebba97d9f8a91b625d8a16ac3af1e08b0cd70d2c000e7b014546cd047ae95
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
$ docker pull traefik@sha256:1001bec39ba9d2a2cce06c12991ed3b05be63d065aa5f9d7af9ade3ba1680a01
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **54.5 MB (54543184 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ed34d4b5c141224498bc9337478c6f747dc2290e8d48b259ef63d6722a6ba0ba`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["traefik"]`

```dockerfile
# Fri, 04 Dec 2026 01:25:37 GMT
ADD alpine-minirootfs-3.25.0-x86_64.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:25:37 GMT
CMD ["/bin/sh"]
# Thu, 10 Dec 2026 19:43:51 GMT
RUN apk --no-cache add ca-certificates tzdata # buildkit
# Thu, 10 Dec 2026 19:44:29 GMT
RUN set -ex; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		armhf) arch='armv6' ;;         armv7) arch='armv7' ;; 		aarch64) arch='arm64' ;; 		x86_64) arch='amd64' ;; 		riscv64) arch='riscv64' ;; 		s390x) arch='s390x' ;; 		ppc64le) arch='ppc64le' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget --quiet -O /tmp/traefik.tar.gz "https://github.com/traefik/traefik/releases/download/v2.11.66/traefik_v2.11.66_linux_$arch.tar.gz"; 	tar xzvf /tmp/traefik.tar.gz -C /usr/local/bin traefik; 	rm -f /tmp/traefik.tar.gz; 	chmod +x /usr/local/bin/traefik # buildkit
# Thu, 10 Dec 2026 19:44:29 GMT
COPY entrypoint.sh / # buildkit
# Thu, 10 Dec 2026 19:44:29 GMT
EXPOSE map[80/tcp:{}]
# Thu, 10 Dec 2026 19:44:29 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Thu, 10 Dec 2026 19:44:29 GMT
CMD ["traefik"]
# Thu, 10 Dec 2026 19:44:29 GMT
LABEL org.opencontainers.image.vendor=Traefik Labs org.opencontainers.image.url=https://traefik.io org.opencontainers.image.source=https://github.com/traefik/traefik org.opencontainers.image.title=Traefik org.opencontainers.image.description=A modern reverse-proxy org.opencontainers.image.version=v2.11.66 org.opencontainers.image.documentation=https://docs.traefik.io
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
	-	`sha256:cdc1015bce6fea5d18504bb40781d4cd6be2e23dcfb09433b5ecda198ee4d504`  
		Last Modified: Thu, 10 Dec 2026 19:44:54 GMT  
		Size: 50.3 MB (50260699 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:38a7c9ad76466070ee809a627c83dca94548003fddce10f36682d17c644ddc9f`  
		Last Modified: Thu, 10 Dec 2026 19:44:51 GMT  
		Size: 370.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `traefik:mimolette` - unknown; unknown

```console
$ docker pull traefik@sha256:cf6bee0e90195d68bcf0830532fa2779d8a0bca81c49f47d3a039d11f734f19b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **858.4 KB (858448 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:831c50c3cb598d5d92811a8087014b8d2187e4173e2b6b9b1f4b1c71a3290b08`

```dockerfile
```

-	Layers:
	-	`sha256:9df5de36f7365c8c463945b1d678630e0738b0ed4030cab49b74f3e02a39bdc1`  
		Last Modified: Thu, 10 Dec 2026 19:44:51 GMT  
		Size: 845.8 KB (845838 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:21487ca5d3954d639b04131a0dc96b27839f00a670ba56b858414bd21b68207a`  
		Last Modified: Thu, 10 Dec 2026 19:44:51 GMT  
		Size: 12.6 KB (12610 bytes)  
		MIME: application/vnd.in-toto+json

### `traefik:mimolette` - linux; arm variant v6

```console
$ docker pull traefik@sha256:418231444592952d52096aba744699280561289b9af1e1390a642ed4ee794578
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **50.2 MB (50153458 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ca4a84831556ffccc38b824175f3f0bd365b7d52a15f0b4584bda39f1f7e417b`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["traefik"]`

```dockerfile
# Fri, 04 Dec 2026 01:22:38 GMT
ADD alpine-minirootfs-3.25.0-armhf.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:22:38 GMT
CMD ["/bin/sh"]
# Thu, 10 Dec 2026 19:43:58 GMT
RUN apk --no-cache add ca-certificates tzdata # buildkit
# Thu, 10 Dec 2026 19:44:43 GMT
RUN set -ex; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		armhf) arch='armv6' ;;         armv7) arch='armv7' ;; 		aarch64) arch='arm64' ;; 		x86_64) arch='amd64' ;; 		riscv64) arch='riscv64' ;; 		s390x) arch='s390x' ;; 		ppc64le) arch='ppc64le' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget --quiet -O /tmp/traefik.tar.gz "https://github.com/traefik/traefik/releases/download/v2.11.66/traefik_v2.11.66_linux_$arch.tar.gz"; 	tar xzvf /tmp/traefik.tar.gz -C /usr/local/bin traefik; 	rm -f /tmp/traefik.tar.gz; 	chmod +x /usr/local/bin/traefik # buildkit
# Thu, 10 Dec 2026 19:44:43 GMT
COPY entrypoint.sh / # buildkit
# Thu, 10 Dec 2026 19:44:43 GMT
EXPOSE map[80/tcp:{}]
# Thu, 10 Dec 2026 19:44:43 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Thu, 10 Dec 2026 19:44:43 GMT
CMD ["traefik"]
# Thu, 10 Dec 2026 19:44:43 GMT
LABEL org.opencontainers.image.vendor=Traefik Labs org.opencontainers.image.url=https://traefik.io org.opencontainers.image.source=https://github.com/traefik/traefik org.opencontainers.image.title=Traefik org.opencontainers.image.description=A modern reverse-proxy org.opencontainers.image.version=v2.11.66 org.opencontainers.image.documentation=https://docs.traefik.io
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
	-	`sha256:6e4da93bbbc78b34001d7ec3f93097193076de4693066d3a4fd413542bad719c`  
		Last Modified: Thu, 10 Dec 2026 19:44:53 GMT  
		Size: 46.2 MB (46161133 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0abb2424d397252bbf1af28ce438837c52ed2cf9742f4e24c2eb6b711430f442`  
		Last Modified: Thu, 10 Dec 2026 19:44:51 GMT  
		Size: 369.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `traefik:mimolette` - unknown; unknown

```console
$ docker pull traefik@sha256:24f7293aa7b1f4518394e61be300a54164407b46e293bbbfda642e189104d17a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **12.5 KB (12512 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3defab35fb3dcc6a053249827c4e26f3beac375cd899c9385d26f5e8495ea0d4`

```dockerfile
```

-	Layers:
	-	`sha256:bab5bdbfee057db8f6e2caf9aad30fe2a448165aa36a827abd0c81057ced0f2e`  
		Last Modified: Thu, 10 Dec 2026 19:44:51 GMT  
		Size: 12.5 KB (12512 bytes)  
		MIME: application/vnd.in-toto+json

### `traefik:mimolette` - linux; arm64 variant v8

```console
$ docker pull traefik@sha256:d83eedadc8d5b7fa266a5e6d5566ba04a83a036147a45bac8fae814d86cfc69a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **49.3 MB (49317523 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a36a23085a0204407240b7bdb065356a7df4f9cd4259725b20a568daa9b2d4a6`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["traefik"]`

```dockerfile
# Fri, 04 Dec 2026 01:26:11 GMT
ADD alpine-minirootfs-3.25.0-aarch64.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:26:11 GMT
CMD ["/bin/sh"]
# Thu, 10 Dec 2026 20:06:51 GMT
RUN apk --no-cache add ca-certificates tzdata # buildkit
# Thu, 10 Dec 2026 20:07:25 GMT
RUN set -ex; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		armhf) arch='armv6' ;;         armv7) arch='armv7' ;; 		aarch64) arch='arm64' ;; 		x86_64) arch='amd64' ;; 		riscv64) arch='riscv64' ;; 		s390x) arch='s390x' ;; 		ppc64le) arch='ppc64le' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget --quiet -O /tmp/traefik.tar.gz "https://github.com/traefik/traefik/releases/download/v2.11.66/traefik_v2.11.66_linux_$arch.tar.gz"; 	tar xzvf /tmp/traefik.tar.gz -C /usr/local/bin traefik; 	rm -f /tmp/traefik.tar.gz; 	chmod +x /usr/local/bin/traefik # buildkit
# Thu, 10 Dec 2026 20:07:25 GMT
COPY entrypoint.sh / # buildkit
# Thu, 10 Dec 2026 20:07:25 GMT
EXPOSE map[80/tcp:{}]
# Thu, 10 Dec 2026 20:07:25 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Thu, 10 Dec 2026 20:07:25 GMT
CMD ["traefik"]
# Thu, 10 Dec 2026 20:07:25 GMT
LABEL org.opencontainers.image.vendor=Traefik Labs org.opencontainers.image.url=https://traefik.io org.opencontainers.image.source=https://github.com/traefik/traefik org.opencontainers.image.title=Traefik org.opencontainers.image.description=A modern reverse-proxy org.opencontainers.image.version=v2.11.66 org.opencontainers.image.documentation=https://docs.traefik.io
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
	-	`sha256:2e12e0593da3c09c448bac9d785dbcbbc3964b915cb17fb13812b4a20cc17c50`  
		Last Modified: Thu, 10 Dec 2026 20:07:49 GMT  
		Size: 44.7 MB (44696258 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ad0fb8d694f472551e5acb94bdc71d1e8ae6ac2965973f6a0bc430926c10dde0`  
		Last Modified: Thu, 10 Dec 2026 20:07:47 GMT  
		Size: 370.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `traefik:mimolette` - unknown; unknown

```console
$ docker pull traefik@sha256:6efae95a92cf8d8e1cd772512c9916598308095d91a5d258304e0a9cd8a22cc6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **857.2 KB (857240 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:887f6e0cac6796398e825e6e9e51419e58d103e4532f1df48638670444c69f97`

```dockerfile
```

-	Layers:
	-	`sha256:7d496cece6b7629990856ba43aee1d5162dfe1f0a9c22e4c1f4976c83a24250b`  
		Last Modified: Thu, 10 Dec 2026 20:07:47 GMT  
		Size: 844.5 KB (844475 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:10f4d7d746364187a79fe6fc92fef906af3eb9cac44349c03e32c1e6722ae0f1`  
		Last Modified: Thu, 10 Dec 2026 20:07:47 GMT  
		Size: 12.8 KB (12765 bytes)  
		MIME: application/vnd.in-toto+json

### `traefik:mimolette` - linux; ppc64le

```console
$ docker pull traefik@sha256:f3fcc448446616e827704d9ecf045be8c81392ed33cc6c568fa15bece9a98fcd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **47.9 MB (47863489 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:54dd6a675d0dede95ba0d5a7c6e599dd3aca4debd41a8b58d62b7bbcfe4d5acf`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["traefik"]`

```dockerfile
# Fri, 04 Dec 2026 01:46:28 GMT
ADD alpine-minirootfs-3.25.0-ppc64le.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:46:28 GMT
CMD ["/bin/sh"]
# Thu, 10 Dec 2026 19:42:43 GMT
RUN apk --no-cache add ca-certificates tzdata # buildkit
# Thu, 10 Dec 2026 19:43:51 GMT
RUN set -ex; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		armhf) arch='armv6' ;;         armv7) arch='armv7' ;; 		aarch64) arch='arm64' ;; 		x86_64) arch='amd64' ;; 		riscv64) arch='riscv64' ;; 		s390x) arch='s390x' ;; 		ppc64le) arch='ppc64le' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget --quiet -O /tmp/traefik.tar.gz "https://github.com/traefik/traefik/releases/download/v2.11.66/traefik_v2.11.66_linux_$arch.tar.gz"; 	tar xzvf /tmp/traefik.tar.gz -C /usr/local/bin traefik; 	rm -f /tmp/traefik.tar.gz; 	chmod +x /usr/local/bin/traefik # buildkit
# Thu, 10 Dec 2026 19:43:51 GMT
COPY entrypoint.sh / # buildkit
# Thu, 10 Dec 2026 19:43:51 GMT
EXPOSE map[80/tcp:{}]
# Thu, 10 Dec 2026 19:43:51 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Thu, 10 Dec 2026 19:43:51 GMT
CMD ["traefik"]
# Thu, 10 Dec 2026 19:43:51 GMT
LABEL org.opencontainers.image.vendor=Traefik Labs org.opencontainers.image.url=https://traefik.io org.opencontainers.image.source=https://github.com/traefik/traefik org.opencontainers.image.title=Traefik org.opencontainers.image.description=A modern reverse-proxy org.opencontainers.image.version=v2.11.66 org.opencontainers.image.documentation=https://docs.traefik.io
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
	-	`sha256:1053a364a677b95a7ab88161aad5dbb6ac073f00b719eca85a19e6da61c85f62`  
		Last Modified: Thu, 10 Dec 2026 19:44:37 GMT  
		Size: 43.6 MB (43609825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:193fd8058874210a0d1b588af3c965d7cc0c4e4b4f6ecf7d5e14b1fedc6416d2`  
		Last Modified: Thu, 10 Dec 2026 19:44:36 GMT  
		Size: 368.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `traefik:mimolette` - unknown; unknown

```console
$ docker pull traefik@sha256:d6d6cb589d93d2dc2b7e661de9b1873b6e0f5fdd180644aea371828a1dbceb2b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **857.1 KB (857108 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9642d86913990cb05cc90713b5a0b7f23db02ba541197656b14c3206926cde5b`

```dockerfile
```

-	Layers:
	-	`sha256:e27c16b53b8006e1bc3f31f8a5e70df910f49a085f8ec70b66064e64851ef9a7`  
		Last Modified: Thu, 10 Dec 2026 19:44:36 GMT  
		Size: 844.4 KB (844434 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:da74cde6eb2ceb811c026b825ef574fba7936aa8ef8b156cc5d17e39fc89f88f`  
		Last Modified: Thu, 10 Dec 2026 19:44:35 GMT  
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
$ docker pull traefik@sha256:2ada69c5adc377fabb0a975d3330620069eafc8dc9e7731abec38edd7d0a72fd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **52.8 MB (52821621 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f0acabf952dc9a8f5049e236af44432507b663ef3997fc8ccda98a26e9984765`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["traefik"]`

```dockerfile
# Fri, 04 Dec 2026 02:02:01 GMT
ADD alpine-minirootfs-3.25.0-s390x.tar.gz / # buildkit
# Fri, 04 Dec 2026 02:02:01 GMT
CMD ["/bin/sh"]
# Thu, 10 Dec 2026 19:43:16 GMT
RUN apk --no-cache add ca-certificates tzdata # buildkit
# Thu, 10 Dec 2026 19:43:21 GMT
RUN set -ex; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		armhf) arch='armv6' ;;         armv7) arch='armv7' ;; 		aarch64) arch='arm64' ;; 		x86_64) arch='amd64' ;; 		riscv64) arch='riscv64' ;; 		s390x) arch='s390x' ;; 		ppc64le) arch='ppc64le' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget --quiet -O /tmp/traefik.tar.gz "https://github.com/traefik/traefik/releases/download/v2.11.66/traefik_v2.11.66_linux_$arch.tar.gz"; 	tar xzvf /tmp/traefik.tar.gz -C /usr/local/bin traefik; 	rm -f /tmp/traefik.tar.gz; 	chmod +x /usr/local/bin/traefik # buildkit
# Thu, 10 Dec 2026 19:43:21 GMT
COPY entrypoint.sh / # buildkit
# Thu, 10 Dec 2026 19:43:21 GMT
EXPOSE map[80/tcp:{}]
# Thu, 10 Dec 2026 19:43:21 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Thu, 10 Dec 2026 19:43:21 GMT
CMD ["traefik"]
# Thu, 10 Dec 2026 19:43:21 GMT
LABEL org.opencontainers.image.vendor=Traefik Labs org.opencontainers.image.url=https://traefik.io org.opencontainers.image.source=https://github.com/traefik/traefik org.opencontainers.image.title=Traefik org.opencontainers.image.description=A modern reverse-proxy org.opencontainers.image.version=v2.11.66 org.opencontainers.image.documentation=https://docs.traefik.io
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
	-	`sha256:48e43cee181134d32f2e6742ae16e12d3dd2d2f6cf62590b89ec3ae762024c5c`  
		Last Modified: Thu, 10 Dec 2026 19:44:14 GMT  
		Size: 48.7 MB (48678413 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:337d4447c89f413924c9db8551d8721270c081230d0ab632c5932433e6dc90e3`  
		Last Modified: Thu, 10 Dec 2026 19:44:13 GMT  
		Size: 369.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `traefik:mimolette` - unknown; unknown

```console
$ docker pull traefik@sha256:bb54b34edcd0f2bf5583b5233a150fe626f9e954416a79af26aaab95a606ba84
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **857.0 KB (856988 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:161cf5583a4eb5da4a633b86ab39459c5f594b3c39d8c78b6b1d18d0552b3377`

```dockerfile
```

-	Layers:
	-	`sha256:a3e0606891ca194a85778fcfef6735ab488a2cdc2411b1aad8039dcf15d8a58b`  
		Last Modified: Thu, 10 Dec 2026 19:44:13 GMT  
		Size: 844.4 KB (844378 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:78669923e146897d33fe34bd9fcf04201d4fe219f7367551db74d0b438129851`  
		Last Modified: Thu, 10 Dec 2026 19:44:13 GMT  
		Size: 12.6 KB (12610 bytes)  
		MIME: application/vnd.in-toto+json
