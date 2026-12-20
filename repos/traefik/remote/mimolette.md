## `traefik:mimolette`

```console
$ docker pull traefik@sha256:a2793bff1e3624b0dc09a142da5cbcc5eb918c68989bc1b5098d48d0530160aa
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
$ docker pull traefik@sha256:b7477403c6fb565a2a753baac011ffc4ba792cdf86e885d06ab6f4b41d795d2a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **55.2 MB (55202534 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:aa48bef7f046df4428397a00a91c2db6e534c0fb71e5cb2c1492650415280998`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["traefik"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:48 GMT
ADD alpine-minirootfs-3.25.1-x86_64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:48 GMT
CMD ["/bin/sh"]
# Thu, 17 Dec 2026 19:50:59 GMT
RUN apk --no-cache add ca-certificates tzdata # buildkit
# Thu, 17 Dec 2026 19:51:03 GMT
RUN set -ex; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		armhf) arch='armv6' ;;         armv7) arch='armv7' ;; 		aarch64) arch='arm64' ;; 		x86_64) arch='amd64' ;; 		riscv64) arch='riscv64' ;; 		s390x) arch='s390x' ;; 		ppc64le) arch='ppc64le' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget --quiet -O /tmp/traefik.tar.gz "https://github.com/traefik/traefik/releases/download/v2.11.67/traefik_v2.11.67_linux_$arch.tar.gz"; 	tar xzvf /tmp/traefik.tar.gz -C /usr/local/bin traefik; 	rm -f /tmp/traefik.tar.gz; 	chmod +x /usr/local/bin/traefik # buildkit
# Thu, 17 Dec 2026 19:51:03 GMT
COPY entrypoint.sh / # buildkit
# Thu, 17 Dec 2026 19:51:03 GMT
EXPOSE map[80/tcp:{}]
# Thu, 17 Dec 2026 19:51:03 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Thu, 17 Dec 2026 19:51:03 GMT
CMD ["traefik"]
# Thu, 17 Dec 2026 19:51:03 GMT
LABEL org.opencontainers.image.vendor=Traefik Labs org.opencontainers.image.url=https://traefik.io org.opencontainers.image.source=https://github.com/traefik/traefik org.opencontainers.image.title=Traefik org.opencontainers.image.description=A modern reverse-proxy org.opencontainers.image.version=v2.11.67 org.opencontainers.image.documentation=https://docs.traefik.io
```

-	Layers:
	-	`sha256:da0a1c98e295b19bf90c5840431e659b00b7b814a34fb0f154b38040131cf2a1`  
		Last Modified: Wed, 16 Dec 2026 01:13:55 GMT  
		Size: 3.9 MB (3873817 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:56815602d2fe768b52c114263f0db7e9b6ce21bbbb435286f25c527053c265d1`  
		Last Modified: Thu, 17 Dec 2026 19:51:30 GMT  
		Size: 412.0 KB (412030 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4fe7bbb1d9b8d1ebd3d3591bca697bef3b02ceea082177e6092b045ac3b8dc2d`  
		Last Modified: Thu, 17 Dec 2026 19:51:31 GMT  
		Size: 50.9 MB (50916318 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a155f740f490715882599d49b5ecdfdd90b3587635ad3b4c444442829a7fbf79`  
		Last Modified: Thu, 17 Dec 2026 19:51:30 GMT  
		Size: 369.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `traefik:mimolette` - unknown; unknown

```console
$ docker pull traefik@sha256:a55b198c8b4428ded073699179f083dce89d585d29bc7221755299c943e3a403
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.3 MB (1290250 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:96f2b28b0bd4341a0ffae42cb8a0c713012966b4bef076e1509398abe191443c`

```dockerfile
```

-	Layers:
	-	`sha256:8ebc8428154ac48e8dcb687770810e23d320552472f2d98dd7e8215e91e2f27b`  
		Last Modified: Thu, 17 Dec 2026 19:51:30 GMT  
		Size: 1.3 MB (1277640 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b909a36e0e93f0ff6cb029013c1b9d40c4264602f09748efff42fb49e94ee6ea`  
		Last Modified: Thu, 17 Dec 2026 19:51:30 GMT  
		Size: 12.6 KB (12610 bytes)  
		MIME: application/vnd.in-toto+json

### `traefik:mimolette` - linux; arm variant v6

```console
$ docker pull traefik@sha256:94c7a661411071a59181f648dd08cf8fd43f6b4d637f9ceb5066db23b2338451
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **50.9 MB (50914320 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3362cd6b133b7739184ebffee130455cdc0f620cbaaf96f7e08afbd2a8e646ad`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["traefik"]`

```dockerfile
# Wed, 16 Dec 2026 01:15:08 GMT
ADD alpine-minirootfs-3.25.1-armhf.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:15:08 GMT
CMD ["/bin/sh"]
# Thu, 17 Dec 2026 19:46:48 GMT
RUN apk --no-cache add ca-certificates tzdata # buildkit
# Thu, 17 Dec 2026 19:46:53 GMT
RUN set -ex; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		armhf) arch='armv6' ;;         armv7) arch='armv7' ;; 		aarch64) arch='arm64' ;; 		x86_64) arch='amd64' ;; 		riscv64) arch='riscv64' ;; 		s390x) arch='s390x' ;; 		ppc64le) arch='ppc64le' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget --quiet -O /tmp/traefik.tar.gz "https://github.com/traefik/traefik/releases/download/v2.11.67/traefik_v2.11.67_linux_$arch.tar.gz"; 	tar xzvf /tmp/traefik.tar.gz -C /usr/local/bin traefik; 	rm -f /tmp/traefik.tar.gz; 	chmod +x /usr/local/bin/traefik # buildkit
# Thu, 17 Dec 2026 19:46:53 GMT
COPY entrypoint.sh / # buildkit
# Thu, 17 Dec 2026 19:46:53 GMT
EXPOSE map[80/tcp:{}]
# Thu, 17 Dec 2026 19:46:53 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Thu, 17 Dec 2026 19:46:53 GMT
CMD ["traefik"]
# Thu, 17 Dec 2026 19:46:53 GMT
LABEL org.opencontainers.image.vendor=Traefik Labs org.opencontainers.image.url=https://traefik.io org.opencontainers.image.source=https://github.com/traefik/traefik org.opencontainers.image.title=Traefik org.opencontainers.image.description=A modern reverse-proxy org.opencontainers.image.version=v2.11.67 org.opencontainers.image.documentation=https://docs.traefik.io
```

-	Layers:
	-	`sha256:c01322409eab2e036e8646c236c2b9a2f9ab5dd6882d3c5a42b5ba01899ce7f0`  
		Last Modified: Wed, 16 Dec 2026 01:15:12 GMT  
		Size: 3.6 MB (3579435 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:90774dc825a88776835716594423097a1299bb1636ce4cac7ec80bc397543d96`  
		Last Modified: Thu, 17 Dec 2026 19:47:02 GMT  
		Size: 413.7 KB (413743 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:549b32ccd6ccf9a1fdc26b4f14f0af2f774977ce15933d45551cc0f222e3f58a`  
		Last Modified: Thu, 17 Dec 2026 19:47:03 GMT  
		Size: 46.9 MB (46920773 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cc3ea901f3990e2e8c95639fc1885baf7479eb2d29841f9bce405374f649350b`  
		Last Modified: Thu, 17 Dec 2026 19:47:02 GMT  
		Size: 369.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `traefik:mimolette` - unknown; unknown

```console
$ docker pull traefik@sha256:61b771b184c401a1af8d02d6118a644ae8ace1e8fc0d5a3eb3979e8908840d3d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **12.5 KB (12511 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8d59d5c00b42c74db4f1b9732fa5c2cdc64d8a8cd4f98914ae39fc55ce2ac5b6`

```dockerfile
```

-	Layers:
	-	`sha256:6a680ff42d1786fcd8abf1e4deb303d9d620fd69442fa2e0c0f8bbe373df8df4`  
		Last Modified: Thu, 17 Dec 2026 19:47:02 GMT  
		Size: 12.5 KB (12511 bytes)  
		MIME: application/vnd.in-toto+json

### `traefik:mimolette` - linux; arm64 variant v8

```console
$ docker pull traefik@sha256:994b009698d092b9a60272e5c4d3ff05d71073632d9553e9fdfd37a5f5468e5f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **50.0 MB (49984189 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7fd837db49bd5d3bc2c598c4e339fda0b80e00507d17a2a4767f23e793092be3`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["traefik"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:42 GMT
ADD alpine-minirootfs-3.25.1-aarch64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:42 GMT
CMD ["/bin/sh"]
# Thu, 17 Dec 2026 19:51:30 GMT
RUN apk --no-cache add ca-certificates tzdata # buildkit
# Thu, 17 Dec 2026 19:51:34 GMT
RUN set -ex; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		armhf) arch='armv6' ;;         armv7) arch='armv7' ;; 		aarch64) arch='arm64' ;; 		x86_64) arch='amd64' ;; 		riscv64) arch='riscv64' ;; 		s390x) arch='s390x' ;; 		ppc64le) arch='ppc64le' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget --quiet -O /tmp/traefik.tar.gz "https://github.com/traefik/traefik/releases/download/v2.11.67/traefik_v2.11.67_linux_$arch.tar.gz"; 	tar xzvf /tmp/traefik.tar.gz -C /usr/local/bin traefik; 	rm -f /tmp/traefik.tar.gz; 	chmod +x /usr/local/bin/traefik # buildkit
# Thu, 17 Dec 2026 19:51:34 GMT
COPY entrypoint.sh / # buildkit
# Thu, 17 Dec 2026 19:51:34 GMT
EXPOSE map[80/tcp:{}]
# Thu, 17 Dec 2026 19:51:34 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Thu, 17 Dec 2026 19:51:34 GMT
CMD ["traefik"]
# Thu, 17 Dec 2026 19:51:34 GMT
LABEL org.opencontainers.image.vendor=Traefik Labs org.opencontainers.image.url=https://traefik.io org.opencontainers.image.source=https://github.com/traefik/traefik org.opencontainers.image.title=Traefik org.opencontainers.image.description=A modern reverse-proxy org.opencontainers.image.version=v2.11.67 org.opencontainers.image.documentation=https://docs.traefik.io
```

-	Layers:
	-	`sha256:a41bd753a09b7ed72d1914aefb9f61000832301f2027d58baee9489242c1d0cb`  
		Last Modified: Wed, 16 Dec 2026 01:13:48 GMT  
		Size: 4.2 MB (4209212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3fa255f168d72f61d5c3c1b245c3c79d818ef745415afc6b7ee3f85df165e7b9`  
		Last Modified: Thu, 17 Dec 2026 19:52:04 GMT  
		Size: 415.6 KB (415606 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0c44f5a149296ccdeea5cc2732e2a6593162fc76fce96686f373d0eb3070ff55`  
		Last Modified: Thu, 17 Dec 2026 19:52:05 GMT  
		Size: 45.4 MB (45359002 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4a7833351f4aa85990770897a5fab6dd810d5fd3804b00877062ea23ed1ec324`  
		Last Modified: Thu, 17 Dec 2026 19:52:04 GMT  
		Size: 369.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `traefik:mimolette` - unknown; unknown

```console
$ docker pull traefik@sha256:67cdb4565db35969d94619b8d45471ae973830549cd0d8b35af2007756e88ba7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.3 MB (1287983 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:025d98c54a0b0481fb5abe687e8b8c3f8083a6265ef32afd639f6b61de12b58d`

```dockerfile
```

-	Layers:
	-	`sha256:3278c033de8752189151959837bacb7d42b68ad639e73f158a4a0f8779d8c5e1`  
		Last Modified: Thu, 17 Dec 2026 19:52:04 GMT  
		Size: 1.3 MB (1275219 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4400261ad5d072ccc3c5195ce17058feccb3129f9b50c26e56cd37abc2163d1d`  
		Last Modified: Thu, 17 Dec 2026 19:52:04 GMT  
		Size: 12.8 KB (12764 bytes)  
		MIME: application/vnd.in-toto+json

### `traefik:mimolette` - linux; ppc64le

```console
$ docker pull traefik@sha256:266586b05c828e8f5859234a7fb349bc606c626653572365ef170d8eb72fe8d9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **48.6 MB (48608358 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9769e384cfcf92ac1fb8f3d7081e5ff9f864d1505812286f2057e3e625987b0f`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["traefik"]`

```dockerfile
# Wed, 16 Dec 2026 01:26:28 GMT
ADD alpine-minirootfs-3.25.1-ppc64le.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:26:28 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 03:55:02 GMT
RUN apk --no-cache add ca-certificates tzdata # buildkit
# Thu, 17 Dec 2026 22:47:03 GMT
RUN set -ex; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		armhf) arch='armv6' ;;         armv7) arch='armv7' ;; 		aarch64) arch='arm64' ;; 		x86_64) arch='amd64' ;; 		riscv64) arch='riscv64' ;; 		s390x) arch='s390x' ;; 		ppc64le) arch='ppc64le' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget --quiet -O /tmp/traefik.tar.gz "https://github.com/traefik/traefik/releases/download/v2.11.67/traefik_v2.11.67_linux_$arch.tar.gz"; 	tar xzvf /tmp/traefik.tar.gz -C /usr/local/bin traefik; 	rm -f /tmp/traefik.tar.gz; 	chmod +x /usr/local/bin/traefik # buildkit
# Thu, 17 Dec 2026 22:47:03 GMT
COPY entrypoint.sh / # buildkit
# Thu, 17 Dec 2026 22:47:03 GMT
EXPOSE map[80/tcp:{}]
# Thu, 17 Dec 2026 22:47:03 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Thu, 17 Dec 2026 22:47:03 GMT
CMD ["traefik"]
# Thu, 17 Dec 2026 22:47:03 GMT
LABEL org.opencontainers.image.vendor=Traefik Labs org.opencontainers.image.url=https://traefik.io org.opencontainers.image.source=https://github.com/traefik/traefik org.opencontainers.image.title=Traefik org.opencontainers.image.description=A modern reverse-proxy org.opencontainers.image.version=v2.11.67 org.opencontainers.image.documentation=https://docs.traefik.io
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
	-	`sha256:60d5bc117d6932ca1f6f08565eb777901ef1abb3c4ace0826ba370eab41b8e78`  
		Last Modified: Thu, 17 Dec 2026 22:48:16 GMT  
		Size: 44.4 MB (44353353 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aaba79682ddcd1536ed222f0730e01f43406d0097314497ecc3f3934316b08e8`  
		Last Modified: Thu, 17 Dec 2026 22:48:15 GMT  
		Size: 368.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `traefik:mimolette` - unknown; unknown

```console
$ docker pull traefik@sha256:4234133a71fc0990dfe0fb52a1f04c68f92c4c82bcaeb9fb8f256141e1687512
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.3 MB (1287851 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3e65813eae308f2bfd10efa6df3a013fb54a121a550a3fcbe2b705d648ad8396`

```dockerfile
```

-	Layers:
	-	`sha256:2ca236b1704d266e4b57fccb63a24f4631668e40c7b06416b06e5d8051b80486`  
		Last Modified: Thu, 17 Dec 2026 22:48:15 GMT  
		Size: 1.3 MB (1275178 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:375764d083346eff3cfdf3f8a1e723b93b356095ada4e3be51033896c02f458d`  
		Last Modified: Thu, 17 Dec 2026 22:48:15 GMT  
		Size: 12.7 KB (12673 bytes)  
		MIME: application/vnd.in-toto+json

### `traefik:mimolette` - linux; riscv64

```console
$ docker pull traefik@sha256:5f749b181a60c605552094f679cbefd50d00eec2168f0788748bffb887e57410
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **53.2 MB (53210610 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8aad6f9abd5138ca9fcbe5364d26fb9cfc4393fa94f3fa62e6a21b3e8d4a235a`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["traefik"]`

```dockerfile
# Wed, 16 Dec 2026 01:38:20 GMT
ADD alpine-minirootfs-3.25.1-riscv64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:38:20 GMT
CMD ["/bin/sh"]
# Thu, 17 Dec 2026 18:37:44 GMT
RUN apk --no-cache add ca-certificates tzdata # buildkit
# Sun, 20 Dec 2026 08:32:43 GMT
RUN set -ex; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		armhf) arch='armv6' ;;         armv7) arch='armv7' ;; 		aarch64) arch='arm64' ;; 		x86_64) arch='amd64' ;; 		riscv64) arch='riscv64' ;; 		s390x) arch='s390x' ;; 		ppc64le) arch='ppc64le' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget --quiet -O /tmp/traefik.tar.gz "https://github.com/traefik/traefik/releases/download/v2.11.67/traefik_v2.11.67_linux_$arch.tar.gz"; 	tar xzvf /tmp/traefik.tar.gz -C /usr/local/bin traefik; 	rm -f /tmp/traefik.tar.gz; 	chmod +x /usr/local/bin/traefik # buildkit
# Sun, 20 Dec 2026 08:32:44 GMT
COPY entrypoint.sh / # buildkit
# Sun, 20 Dec 2026 08:32:44 GMT
EXPOSE map[80/tcp:{}]
# Sun, 20 Dec 2026 08:32:44 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Sun, 20 Dec 2026 08:32:44 GMT
CMD ["traefik"]
# Sun, 20 Dec 2026 08:32:44 GMT
LABEL org.opencontainers.image.vendor=Traefik Labs org.opencontainers.image.url=https://traefik.io org.opencontainers.image.source=https://github.com/traefik/traefik org.opencontainers.image.title=Traefik org.opencontainers.image.description=A modern reverse-proxy org.opencontainers.image.version=v2.11.67 org.opencontainers.image.documentation=https://docs.traefik.io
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
	-	`sha256:ae2f7f6c324efa7175576c79965b1f0add099e4360bd2ecaf9df0a23c085fc71`  
		Last Modified: Sun, 20 Dec 2026 08:39:09 GMT  
		Size: 49.2 MB (49198415 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1c3e5b9e395a442a194a4fedfeb71040ed606478315ae6e000166e610d007fd7`  
		Last Modified: Sun, 20 Dec 2026 08:39:01 GMT  
		Size: 368.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `traefik:mimolette` - unknown; unknown

```console
$ docker pull traefik@sha256:d7c8343c72072535fcc6a27a7f9d9feba3920fbb6fa2fd95d02c485c43e4193e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.3 MB (1287848 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:65f29b5c78f4c715fb2d64532d327553eb950c07a3da068cef21104d824d6f4c`

```dockerfile
```

-	Layers:
	-	`sha256:d860eaf3b6e86e67b6d60b54af7f9792a489636fccfc4f81bef065d1e45bc213`  
		Last Modified: Sun, 20 Dec 2026 08:39:02 GMT  
		Size: 1.3 MB (1275174 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f7ad87d178d4de8cf3e69e20d2d27740b28090dd6ef3e7a37cc465bcea02dc51`  
		Last Modified: Sun, 20 Dec 2026 08:39:01 GMT  
		Size: 12.7 KB (12674 bytes)  
		MIME: application/vnd.in-toto+json

### `traefik:mimolette` - linux; s390x

```console
$ docker pull traefik@sha256:9cb540e11bab9f2a8625c6a5ca589ae7ce4f348c7845cb29035ed7f602d84090
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **53.5 MB (53458499 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:87184061916f6739d0b27d08b6e2d648a1bcea3b67eeb2dbcf4f445eb3bdd487`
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
RUN set -ex; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		armhf) arch='armv6' ;;         armv7) arch='armv7' ;; 		aarch64) arch='arm64' ;; 		x86_64) arch='amd64' ;; 		riscv64) arch='riscv64' ;; 		s390x) arch='s390x' ;; 		ppc64le) arch='ppc64le' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget --quiet -O /tmp/traefik.tar.gz "https://github.com/traefik/traefik/releases/download/v2.11.67/traefik_v2.11.67_linux_$arch.tar.gz"; 	tar xzvf /tmp/traefik.tar.gz -C /usr/local/bin traefik; 	rm -f /tmp/traefik.tar.gz; 	chmod +x /usr/local/bin/traefik # buildkit
# Thu, 17 Dec 2026 19:44:55 GMT
COPY entrypoint.sh / # buildkit
# Thu, 17 Dec 2026 19:44:55 GMT
EXPOSE map[80/tcp:{}]
# Thu, 17 Dec 2026 19:44:55 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Thu, 17 Dec 2026 19:44:55 GMT
CMD ["traefik"]
# Thu, 17 Dec 2026 19:44:55 GMT
LABEL org.opencontainers.image.vendor=Traefik Labs org.opencontainers.image.url=https://traefik.io org.opencontainers.image.source=https://github.com/traefik/traefik org.opencontainers.image.title=Traefik org.opencontainers.image.description=A modern reverse-proxy org.opencontainers.image.version=v2.11.67 org.opencontainers.image.documentation=https://docs.traefik.io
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
	-	`sha256:3ef951e50c4723af3c69fb533b69d30386345d728369c85eb400bce7d69ab778`  
		Last Modified: Thu, 17 Dec 2026 19:45:34 GMT  
		Size: 49.3 MB (49311653 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:79d7ea38b97fd2e9c9af325a7f9ae35487ab8b38b33defb8990fb88319320643`  
		Last Modified: Thu, 17 Dec 2026 19:45:33 GMT  
		Size: 368.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `traefik:mimolette` - unknown; unknown

```console
$ docker pull traefik@sha256:fc987654867c083aaf92b24b21cba78c88c0c5ea89cea801f8924e8be0b5ce86
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.3 MB (1288483 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c310a15cf225d1db2d447b611f05bca60600cb1af1831ef66c76a8d5425543f5`

```dockerfile
```

-	Layers:
	-	`sha256:026bcd367c10757c1f324ecef527fab5f57986a902fce2c06019456218d01a61`  
		Last Modified: Thu, 17 Dec 2026 19:45:33 GMT  
		Size: 1.3 MB (1275873 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c8cd6cb5a89e3db4ee2e1cec202dfb3cc371e3d93b24aff3e904f45584c349a1`  
		Last Modified: Thu, 17 Dec 2026 19:45:33 GMT  
		Size: 12.6 KB (12610 bytes)  
		MIME: application/vnd.in-toto+json
