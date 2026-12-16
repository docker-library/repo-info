## `traefik:mimolette`

```console
$ docker pull traefik@sha256:c0b0f32049f0890d667690bbc134aaa18aacad95974f6f63c296aea80898e41d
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
$ docker pull traefik@sha256:bb1533d780485c5bfd042972443a7f0450c0fdf4ddd55d7172bbc346f23c7ad1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **49.3 MB (49321414 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:64025bf6a884c59e012f0c9d08083ccfda7b2557a5ffd9f3f5f9ddf920a95cd2`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["traefik"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:42 GMT
ADD alpine-minirootfs-3.25.1-aarch64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:42 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:25:28 GMT
RUN apk --no-cache add ca-certificates tzdata # buildkit
# Wed, 16 Dec 2026 02:25:30 GMT
RUN set -ex; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		armhf) arch='armv6' ;;         armv7) arch='armv7' ;; 		aarch64) arch='arm64' ;; 		x86_64) arch='amd64' ;; 		riscv64) arch='riscv64' ;; 		s390x) arch='s390x' ;; 		ppc64le) arch='ppc64le' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget --quiet -O /tmp/traefik.tar.gz "https://github.com/traefik/traefik/releases/download/v2.11.66/traefik_v2.11.66_linux_$arch.tar.gz"; 	tar xzvf /tmp/traefik.tar.gz -C /usr/local/bin traefik; 	rm -f /tmp/traefik.tar.gz; 	chmod +x /usr/local/bin/traefik # buildkit
# Wed, 16 Dec 2026 02:25:30 GMT
COPY entrypoint.sh / # buildkit
# Wed, 16 Dec 2026 02:25:30 GMT
EXPOSE map[80/tcp:{}]
# Wed, 16 Dec 2026 02:25:30 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 16 Dec 2026 02:25:30 GMT
CMD ["traefik"]
# Wed, 16 Dec 2026 02:25:30 GMT
LABEL org.opencontainers.image.vendor=Traefik Labs org.opencontainers.image.url=https://traefik.io org.opencontainers.image.source=https://github.com/traefik/traefik org.opencontainers.image.title=Traefik org.opencontainers.image.description=A modern reverse-proxy org.opencontainers.image.version=v2.11.66 org.opencontainers.image.documentation=https://docs.traefik.io
```

-	Layers:
	-	`sha256:a41bd753a09b7ed72d1914aefb9f61000832301f2027d58baee9489242c1d0cb`  
		Last Modified: Wed, 16 Dec 2026 01:13:48 GMT  
		Size: 4.2 MB (4209212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:64f07db597a47d5b045f65dfb3533ec01519650014274891ffee41b2cce062ef`  
		Last Modified: Wed, 16 Dec 2026 02:25:59 GMT  
		Size: 415.6 KB (415596 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7de0692f2ecf4d790603caa8357510289edfe5adf71c3071dfa9d8e773aba46e`  
		Last Modified: Wed, 16 Dec 2026 02:26:00 GMT  
		Size: 44.7 MB (44696236 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a2b0f7b7acee0db5fc86d9d9133f65307ce3326867afeaead8775248a6639512`  
		Last Modified: Wed, 16 Dec 2026 02:25:59 GMT  
		Size: 370.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `traefik:mimolette` - unknown; unknown

```console
$ docker pull traefik@sha256:e68982403d7e153005395963b0051be4f7478f65d2575b9500ceb410091e8b73
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.3 MB (1274387 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6e0b1f10b32ed92916899b7622459c468550b66b9c9e3007216b62ac30e61ade`

```dockerfile
```

-	Layers:
	-	`sha256:3522c76963b2c87355d827f5181ed99f5e6985c3a183f98f78c70bb90a733211`  
		Last Modified: Wed, 16 Dec 2026 02:25:59 GMT  
		Size: 1.3 MB (1261622 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:18ecf7c4f5e650efbb511c5eb4e3b45baa314f6493d89bb9dbdd2e9ac082d642`  
		Last Modified: Wed, 16 Dec 2026 02:25:59 GMT  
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
$ docker pull traefik@sha256:c8ea4f84582d22ce91e2128738fc2f75f3830d920c16c2781862c761066a6ad3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **52.6 MB (52626206 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d6f100ab09be25cc584c2400299460dc90ade1a79a0c06d6c9044853256330cd`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["traefik"]`

```dockerfile
# Fri, 04 Dec 2026 03:17:46 GMT
ADD alpine-minirootfs-3.25.0-riscv64.tar.gz / # buildkit
# Fri, 04 Dec 2026 03:17:46 GMT
CMD ["/bin/sh"]
# Sat, 12 Dec 2026 13:30:34 GMT
RUN apk --no-cache add ca-certificates tzdata # buildkit
# Sat, 12 Dec 2026 13:41:55 GMT
RUN set -ex; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		armhf) arch='armv6' ;;         armv7) arch='armv7' ;; 		aarch64) arch='arm64' ;; 		x86_64) arch='amd64' ;; 		riscv64) arch='riscv64' ;; 		s390x) arch='s390x' ;; 		ppc64le) arch='ppc64le' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget --quiet -O /tmp/traefik.tar.gz "https://github.com/traefik/traefik/releases/download/v2.11.66/traefik_v2.11.66_linux_$arch.tar.gz"; 	tar xzvf /tmp/traefik.tar.gz -C /usr/local/bin traefik; 	rm -f /tmp/traefik.tar.gz; 	chmod +x /usr/local/bin/traefik # buildkit
# Sat, 12 Dec 2026 13:41:55 GMT
COPY entrypoint.sh / # buildkit
# Sat, 12 Dec 2026 13:41:55 GMT
EXPOSE map[80/tcp:{}]
# Sat, 12 Dec 2026 13:41:55 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Sat, 12 Dec 2026 13:41:55 GMT
CMD ["traefik"]
# Sat, 12 Dec 2026 13:41:55 GMT
LABEL org.opencontainers.image.vendor=Traefik Labs org.opencontainers.image.url=https://traefik.io org.opencontainers.image.source=https://github.com/traefik/traefik org.opencontainers.image.title=Traefik org.opencontainers.image.description=A modern reverse-proxy org.opencontainers.image.version=v2.11.66 org.opencontainers.image.documentation=https://docs.traefik.io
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
	-	`sha256:2cef6bbae3e336a060fb0e5ea7947c4749258615712ed3f88da546866931f855`  
		Last Modified: Sat, 12 Dec 2026 13:46:33 GMT  
		Size: 48.6 MB (48617273 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f9b18f224a91fd2dec7f56a9d510e17831857ac88268be4bdb8181a2d9f23084`  
		Last Modified: Sat, 12 Dec 2026 13:46:25 GMT  
		Size: 370.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `traefik:mimolette` - unknown; unknown

```console
$ docker pull traefik@sha256:f8962abf04d055b91d9901ce9c2d6a7adff122889d6deefb18413bb4a9c58a40
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **857.1 KB (857104 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7a104bd674e7b0250659c6222fade376ff792f510cb8b04f0832bffcb909c804`

```dockerfile
```

-	Layers:
	-	`sha256:e7277f3c1a6eb86122c2d872f9e6558b614c7d920eb331aa89940a9aacd5ee0e`  
		Last Modified: Sat, 12 Dec 2026 13:46:25 GMT  
		Size: 844.4 KB (844430 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:cae5ca368ada327f2c5e35212d80af4351ad8e66602edad1330c42cf3dcfdb51`  
		Last Modified: Sat, 12 Dec 2026 13:46:25 GMT  
		Size: 12.7 KB (12674 bytes)  
		MIME: application/vnd.in-toto+json

### `traefik:mimolette` - linux; s390x

```console
$ docker pull traefik@sha256:a8067cfd67fca4e1ee2b82a0d44e8dce252d07484ec4b042f344f4a08e169b93
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **52.8 MB (52825262 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:da6491a0ab3e1ce7ce0838d1b5bfbebd68f2eaa1f1c3e6c6b3a6bac3875cf072`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["traefik"]`

```dockerfile
# Wed, 16 Dec 2026 02:15:35 GMT
ADD alpine-minirootfs-3.25.1-s390x.tar.gz / # buildkit
# Wed, 16 Dec 2026 02:15:35 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 03:58:47 GMT
RUN apk --no-cache add ca-certificates tzdata # buildkit
# Wed, 16 Dec 2026 03:59:21 GMT
RUN set -ex; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		armhf) arch='armv6' ;;         armv7) arch='armv7' ;; 		aarch64) arch='arm64' ;; 		x86_64) arch='amd64' ;; 		riscv64) arch='riscv64' ;; 		s390x) arch='s390x' ;; 		ppc64le) arch='ppc64le' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget --quiet -O /tmp/traefik.tar.gz "https://github.com/traefik/traefik/releases/download/v2.11.66/traefik_v2.11.66_linux_$arch.tar.gz"; 	tar xzvf /tmp/traefik.tar.gz -C /usr/local/bin traefik; 	rm -f /tmp/traefik.tar.gz; 	chmod +x /usr/local/bin/traefik # buildkit
# Wed, 16 Dec 2026 03:59:21 GMT
COPY entrypoint.sh / # buildkit
# Wed, 16 Dec 2026 03:59:21 GMT
EXPOSE map[80/tcp:{}]
# Wed, 16 Dec 2026 03:59:21 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 16 Dec 2026 03:59:21 GMT
CMD ["traefik"]
# Wed, 16 Dec 2026 03:59:21 GMT
LABEL org.opencontainers.image.vendor=Traefik Labs org.opencontainers.image.url=https://traefik.io org.opencontainers.image.source=https://github.com/traefik/traefik org.opencontainers.image.title=Traefik org.opencontainers.image.description=A modern reverse-proxy org.opencontainers.image.version=v2.11.66 org.opencontainers.image.documentation=https://docs.traefik.io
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
	-	`sha256:ef9949661222507c09e415e79e459237e8644597015d6b99ac599e32f5a3e10e`  
		Last Modified: Wed, 16 Dec 2026 04:00:01 GMT  
		Size: 48.7 MB (48678415 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c679e5f17e9f1af3f76327cefb103c7486e77aac091879e69d27dfe338e914a5`  
		Last Modified: Wed, 16 Dec 2026 04:00:00 GMT  
		Size: 369.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `traefik:mimolette` - unknown; unknown

```console
$ docker pull traefik@sha256:c94192b2e0859e4a74001318ce15e23ce1a7d2f23597d699426b5abe1448e7f0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.3 MB (1274886 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:488778f4ada572fcf5023910072bcec776ceef0987fa803103aa2e48b69f26a0`

```dockerfile
```

-	Layers:
	-	`sha256:18d5864988c8a332b10becaf6e67e9ca7690e2fdaf33e4f9aa86f6da5009b7e2`  
		Last Modified: Wed, 16 Dec 2026 04:00:00 GMT  
		Size: 1.3 MB (1262276 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f85d75aa389d65029140c58b00564d60683d2e9e89ee82c04b1b5112d09a1d4a`  
		Last Modified: Wed, 16 Dec 2026 04:00:00 GMT  
		Size: 12.6 KB (12610 bytes)  
		MIME: application/vnd.in-toto+json
