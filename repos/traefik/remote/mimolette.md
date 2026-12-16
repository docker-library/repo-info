## `traefik:mimolette`

```console
$ docker pull traefik@sha256:d3bd6250ee12ca670c14cf23ce590cfeb964516746a4578e045507c62b2999d1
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
$ docker pull traefik@sha256:7ec61777b941e7027b3beba16a0fb8b0333246b73a0f7c5e96a1a45cc441950a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **54.5 MB (54546914 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6829a6a58b59049a065dfce7baec3e1ad55fbc50d9bdcf77adc0121a85c25239`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["traefik"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:48 GMT
ADD alpine-minirootfs-3.25.1-x86_64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:48 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:24:42 GMT
RUN apk --no-cache add ca-certificates tzdata # buildkit
# Wed, 16 Dec 2026 02:24:45 GMT
RUN set -ex; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		armhf) arch='armv6' ;;         armv7) arch='armv7' ;; 		aarch64) arch='arm64' ;; 		x86_64) arch='amd64' ;; 		riscv64) arch='riscv64' ;; 		s390x) arch='s390x' ;; 		ppc64le) arch='ppc64le' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget --quiet -O /tmp/traefik.tar.gz "https://github.com/traefik/traefik/releases/download/v2.11.66/traefik_v2.11.66_linux_$arch.tar.gz"; 	tar xzvf /tmp/traefik.tar.gz -C /usr/local/bin traefik; 	rm -f /tmp/traefik.tar.gz; 	chmod +x /usr/local/bin/traefik # buildkit
# Wed, 16 Dec 2026 02:24:45 GMT
COPY entrypoint.sh / # buildkit
# Wed, 16 Dec 2026 02:24:45 GMT
EXPOSE map[80/tcp:{}]
# Wed, 16 Dec 2026 02:24:45 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 16 Dec 2026 02:24:45 GMT
CMD ["traefik"]
# Wed, 16 Dec 2026 02:24:45 GMT
LABEL org.opencontainers.image.vendor=Traefik Labs org.opencontainers.image.url=https://traefik.io org.opencontainers.image.source=https://github.com/traefik/traefik org.opencontainers.image.title=Traefik org.opencontainers.image.description=A modern reverse-proxy org.opencontainers.image.version=v2.11.66 org.opencontainers.image.documentation=https://docs.traefik.io
```

-	Layers:
	-	`sha256:da0a1c98e295b19bf90c5840431e659b00b7b814a34fb0f154b38040131cf2a1`  
		Last Modified: Wed, 16 Dec 2026 01:13:55 GMT  
		Size: 3.9 MB (3873817 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ab66c838e42f24119372a2ccd4ca64ec2ff3f3441ae33c6427ca9adb254a8859`  
		Last Modified: Wed, 16 Dec 2026 02:25:10 GMT  
		Size: 412.0 KB (412036 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d4dcab7f7a0b8c793d359b7be6b00be0e987054884057ef914d9cee932bb536f`  
		Last Modified: Wed, 16 Dec 2026 02:25:11 GMT  
		Size: 50.3 MB (50260693 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9b346aa3258cf25807a5a9fda9b5bccddd544d07524cce7c073abf2f847002e2`  
		Last Modified: Wed, 16 Dec 2026 02:25:10 GMT  
		Size: 368.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `traefik:mimolette` - unknown; unknown

```console
$ docker pull traefik@sha256:a09e37e9ab2e2cbf593ef1f4e1f70b49c76850d0b2ad6ad0f848ed68ececf282
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.3 MB (1276653 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8e64801de53dab4ad441161bc6d61366d0efed9d2b158319d29115da23242ee5`

```dockerfile
```

-	Layers:
	-	`sha256:86af76ab0d300627c79475d42963994bb43c21707808833dabb4f75db1a78658`  
		Last Modified: Wed, 16 Dec 2026 02:25:10 GMT  
		Size: 1.3 MB (1264043 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b91d71dda8eb6f0ea1082b269e70d26381865f8b24af11f5fe8bf81b11131014`  
		Last Modified: Wed, 16 Dec 2026 02:25:10 GMT  
		Size: 12.6 KB (12610 bytes)  
		MIME: application/vnd.in-toto+json

### `traefik:mimolette` - linux; arm variant v6

```console
$ docker pull traefik@sha256:51283cd01a1cc9a4b98cb46593a09fd1c2792d3583944855d02a8744e755a131
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **50.2 MB (50154675 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:94b88d3471bb147927fb02e504940b758ca189c3c6b63170ab88f2a1c203ef07`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["traefik"]`

```dockerfile
# Wed, 16 Dec 2026 01:15:08 GMT
ADD alpine-minirootfs-3.25.1-armhf.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:15:08 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:37:13 GMT
RUN apk --no-cache add ca-certificates tzdata # buildkit
# Wed, 16 Dec 2026 02:37:51 GMT
RUN set -ex; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		armhf) arch='armv6' ;;         armv7) arch='armv7' ;; 		aarch64) arch='arm64' ;; 		x86_64) arch='amd64' ;; 		riscv64) arch='riscv64' ;; 		s390x) arch='s390x' ;; 		ppc64le) arch='ppc64le' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget --quiet -O /tmp/traefik.tar.gz "https://github.com/traefik/traefik/releases/download/v2.11.66/traefik_v2.11.66_linux_$arch.tar.gz"; 	tar xzvf /tmp/traefik.tar.gz -C /usr/local/bin traefik; 	rm -f /tmp/traefik.tar.gz; 	chmod +x /usr/local/bin/traefik # buildkit
# Wed, 16 Dec 2026 02:37:51 GMT
COPY entrypoint.sh / # buildkit
# Wed, 16 Dec 2026 02:37:51 GMT
EXPOSE map[80/tcp:{}]
# Wed, 16 Dec 2026 02:37:51 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 16 Dec 2026 02:37:51 GMT
CMD ["traefik"]
# Wed, 16 Dec 2026 02:37:51 GMT
LABEL org.opencontainers.image.vendor=Traefik Labs org.opencontainers.image.url=https://traefik.io org.opencontainers.image.source=https://github.com/traefik/traefik org.opencontainers.image.title=Traefik org.opencontainers.image.description=A modern reverse-proxy org.opencontainers.image.version=v2.11.66 org.opencontainers.image.documentation=https://docs.traefik.io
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
	-	`sha256:df5f5a97cc43f8c1cf7424a63e10921fbb5eb7e388f39aadee76cdca30c5ecf9`  
		Last Modified: Wed, 16 Dec 2026 02:38:01 GMT  
		Size: 46.2 MB (46161144 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f2fd583cd384754ce82f8315c66a40633a02d3d5ddb4035edc64751f24a02b9f`  
		Last Modified: Wed, 16 Dec 2026 02:38:00 GMT  
		Size: 367.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `traefik:mimolette` - unknown; unknown

```console
$ docker pull traefik@sha256:9d55399558f1bd9f96ead3de0ed7d41a7ca145e6e5c52ecfda83157062c14216
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **12.5 KB (12512 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:945344d5d04460c7c44f91d4b5113c801b4f54174309c82f29463f4f8f14104f`

```dockerfile
```

-	Layers:
	-	`sha256:495860e3e19cda9af22f709a00ab824366d1626a99ecbcd0d425e725d040b30f`  
		Last Modified: Wed, 16 Dec 2026 02:38:00 GMT  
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
$ docker pull traefik@sha256:fbfd1e5671c721925beb8f3c07ada742f3230dc7b1c274c13e01a0cbfcef7959
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **47.9 MB (47864841 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0e556b0c31ce56f5289c1e9a4b7ba32deac3588a981c0efe3cdde2dc9ed26522`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["traefik"]`

```dockerfile
# Wed, 16 Dec 2026 01:26:28 GMT
ADD alpine-minirootfs-3.25.1-ppc64le.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:26:28 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 03:55:02 GMT
RUN apk --no-cache add ca-certificates tzdata # buildkit
# Wed, 16 Dec 2026 03:57:20 GMT
RUN set -ex; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		armhf) arch='armv6' ;;         armv7) arch='armv7' ;; 		aarch64) arch='arm64' ;; 		x86_64) arch='amd64' ;; 		riscv64) arch='riscv64' ;; 		s390x) arch='s390x' ;; 		ppc64le) arch='ppc64le' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget --quiet -O /tmp/traefik.tar.gz "https://github.com/traefik/traefik/releases/download/v2.11.66/traefik_v2.11.66_linux_$arch.tar.gz"; 	tar xzvf /tmp/traefik.tar.gz -C /usr/local/bin traefik; 	rm -f /tmp/traefik.tar.gz; 	chmod +x /usr/local/bin/traefik # buildkit
# Wed, 16 Dec 2026 03:57:20 GMT
COPY entrypoint.sh / # buildkit
# Wed, 16 Dec 2026 03:57:20 GMT
EXPOSE map[80/tcp:{}]
# Wed, 16 Dec 2026 03:57:20 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 16 Dec 2026 03:57:20 GMT
CMD ["traefik"]
# Wed, 16 Dec 2026 03:57:20 GMT
LABEL org.opencontainers.image.vendor=Traefik Labs org.opencontainers.image.url=https://traefik.io org.opencontainers.image.source=https://github.com/traefik/traefik org.opencontainers.image.title=Traefik org.opencontainers.image.description=A modern reverse-proxy org.opencontainers.image.version=v2.11.66 org.opencontainers.image.documentation=https://docs.traefik.io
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
	-	`sha256:e3fa3b4f190a666a315fe2ded898f390bb750fd69d01ec968c644e1963a6c399`  
		Last Modified: Wed, 16 Dec 2026 03:58:20 GMT  
		Size: 43.6 MB (43609835 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:42359f31d328270c4e37df9d190c2bb854134dbb01b96c59fd036f979333f499`  
		Last Modified: Wed, 16 Dec 2026 03:58:19 GMT  
		Size: 369.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `traefik:mimolette` - unknown; unknown

```console
$ docker pull traefik@sha256:5c5e6df7ae5d7e2770e8c38444f4e4e552d1db63ccee1bb3c323d3fa0621483d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.3 MB (1274255 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c3a95b93419a6558e01089d83e6f24132917508535e263aa0682df5888b3b504`

```dockerfile
```

-	Layers:
	-	`sha256:c29d573ed3d7c2b1a3217d84b24a2a37165be5ea1f52f10f2886e1157961990a`  
		Last Modified: Wed, 16 Dec 2026 03:58:19 GMT  
		Size: 1.3 MB (1261581 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d1e53b22c618bbb38d745e236da16abf1a8800d3882ea114bfa729de7ffa50fe`  
		Last Modified: Wed, 16 Dec 2026 03:58:19 GMT  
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
