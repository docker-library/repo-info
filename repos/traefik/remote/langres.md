## `traefik:langres`

```console
$ docker pull traefik@sha256:af77f1599cd4f5fedc32d459ced77117a4362997739700e68ce3aac25f73d267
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
$ docker pull traefik@sha256:ed2260dee17c2ed5fc75500de3d6d2ce4c900152dedcd2c9b86a5e2f71627894
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **50.2 MB (50192969 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ea5cb731a71a2846fa8e31bf0251a68968bb57034aa217bed5bf9e11f19d1b7a`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["traefik"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:42 GMT
ADD alpine-minirootfs-3.25.1-aarch64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:42 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:25:12 GMT
RUN apk --no-cache add ca-certificates tzdata # buildkit
# Wed, 16 Dec 2026 02:25:15 GMT
RUN set -ex; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		armhf) arch='armv6' ;;         armv7) arch='armv7' ;; 		aarch64) arch='arm64' ;; 		x86_64) arch='amd64' ;; 		riscv64) arch='riscv64' ;; 		s390x) arch='s390x' ;; 		ppc64le) arch='ppc64le' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget --quiet -O /tmp/traefik.tar.gz "https://github.com/traefik/traefik/releases/download/v3.7.22/traefik_v3.7.22_linux_$arch.tar.gz"; 	tar xzvf /tmp/traefik.tar.gz -C /usr/local/bin traefik; 	rm -f /tmp/traefik.tar.gz; 	chmod +x /usr/local/bin/traefik # buildkit
# Wed, 16 Dec 2026 02:25:15 GMT
COPY entrypoint.sh / # buildkit
# Wed, 16 Dec 2026 02:25:15 GMT
EXPOSE map[80/tcp:{}]
# Wed, 16 Dec 2026 02:25:15 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 16 Dec 2026 02:25:15 GMT
CMD ["traefik"]
# Wed, 16 Dec 2026 02:25:15 GMT
LABEL org.opencontainers.image.vendor=Traefik Labs org.opencontainers.image.url=https://traefik.io org.opencontainers.image.source=https://github.com/traefik/traefik org.opencontainers.image.title=Traefik org.opencontainers.image.description=A modern reverse-proxy org.opencontainers.image.version=v3.7.22 org.opencontainers.image.documentation=https://docs.traefik.io
```

-	Layers:
	-	`sha256:a41bd753a09b7ed72d1914aefb9f61000832301f2027d58baee9489242c1d0cb`  
		Last Modified: Wed, 16 Dec 2026 01:13:48 GMT  
		Size: 4.2 MB (4209212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:88c48d6d49e894d64d5c33553035ad9fdfad28c46000756f09df84acb0aa53b6`  
		Last Modified: Wed, 16 Dec 2026 02:25:35 GMT  
		Size: 415.6 KB (415610 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1367f28934b79c62270f99d91cc6b99012f2919e94b98ee99e3f82b7a9daee7f`  
		Last Modified: Wed, 16 Dec 2026 02:25:37 GMT  
		Size: 45.6 MB (45567779 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0fd39983e51850cdc7ba0fe0ae2c36f21ba65255dbc539499d3754cf902aa911`  
		Last Modified: Wed, 16 Dec 2026 02:25:35 GMT  
		Size: 368.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `traefik:langres` - unknown; unknown

```console
$ docker pull traefik@sha256:6aa5f8a769e801bda2d860573348c397b6a856a036775d18b77903927ad1e5ff
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.3 MB (1254079 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f08ef7e55151a7c0f3f50341621b8d20b31e18f4038b84375cc767fda7118e8b`

```dockerfile
```

-	Layers:
	-	`sha256:872237ef82317eda3a3ee31e00f542e7653741af5579a885fc09103edcef88ef`  
		Last Modified: Wed, 16 Dec 2026 02:25:35 GMT  
		Size: 1.2 MB (1241941 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0176b68b31cb79a2b7ae15012f78c27229d9baa2eeceb02567cd5c5452eac1d8`  
		Last Modified: Wed, 16 Dec 2026 02:25:35 GMT  
		Size: 12.1 KB (12138 bytes)  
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
$ docker pull traefik@sha256:77e4df338cec7264d37ada4a0df2f08279020d4cc65208b0ba0a6e2b8111a187
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **53.3 MB (53265559 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c9eafd6ae0b8df1cf32ffa64357cee18f6a55ce84be535b232f2765f452886da`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["traefik"]`

```dockerfile
# Fri, 04 Dec 2026 03:17:46 GMT
ADD alpine-minirootfs-3.25.0-riscv64.tar.gz / # buildkit
# Fri, 04 Dec 2026 03:17:46 GMT
CMD ["/bin/sh"]
# Sat, 12 Dec 2026 13:30:34 GMT
RUN apk --no-cache add ca-certificates tzdata # buildkit
# Sat, 12 Dec 2026 13:36:38 GMT
RUN set -ex; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		armhf) arch='armv6' ;;         armv7) arch='armv7' ;; 		aarch64) arch='arm64' ;; 		x86_64) arch='amd64' ;; 		riscv64) arch='riscv64' ;; 		s390x) arch='s390x' ;; 		ppc64le) arch='ppc64le' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget --quiet -O /tmp/traefik.tar.gz "https://github.com/traefik/traefik/releases/download/v3.7.22/traefik_v3.7.22_linux_$arch.tar.gz"; 	tar xzvf /tmp/traefik.tar.gz -C /usr/local/bin traefik; 	rm -f /tmp/traefik.tar.gz; 	chmod +x /usr/local/bin/traefik # buildkit
# Sat, 12 Dec 2026 13:36:38 GMT
COPY entrypoint.sh / # buildkit
# Sat, 12 Dec 2026 13:36:38 GMT
EXPOSE map[80/tcp:{}]
# Sat, 12 Dec 2026 13:36:38 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Sat, 12 Dec 2026 13:36:38 GMT
CMD ["traefik"]
# Sat, 12 Dec 2026 13:36:38 GMT
LABEL org.opencontainers.image.vendor=Traefik Labs org.opencontainers.image.url=https://traefik.io org.opencontainers.image.source=https://github.com/traefik/traefik org.opencontainers.image.title=Traefik org.opencontainers.image.description=A modern reverse-proxy org.opencontainers.image.version=v3.7.22 org.opencontainers.image.documentation=https://docs.traefik.io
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
	-	`sha256:2ba5cdd2e5ef48f53991fbff92ba5a616ab7de261dc68252da98d751891188fc`  
		Last Modified: Sat, 12 Dec 2026 13:41:14 GMT  
		Size: 49.3 MB (49256627 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0382e818cd16320c6e98dcb97b57d501c16d40ccfbf298bb3696a517c11e6b10`  
		Last Modified: Sat, 12 Dec 2026 13:41:06 GMT  
		Size: 369.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `traefik:langres` - unknown; unknown

```console
$ docker pull traefik@sha256:8da6d8542c175eaf42215a0b695661829884c0f8575628c21aa977c2206a2450
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **847.1 KB (847064 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8b2d07fede3ea054027b1931030d803e92eaa2ebc68f48da9652433c73b6dd04`

```dockerfile
```

-	Layers:
	-	`sha256:f316c5520a3a5b1249ebc9b2262b6954c40664215bacbd3ca62ed41b417a2c7c`  
		Last Modified: Sat, 12 Dec 2026 13:41:06 GMT  
		Size: 835.0 KB (835006 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:09260e2f2f1af8b0bb396474c7236c7bf3b7e2c697aa616881cd6b134bd65ee2`  
		Last Modified: Sat, 12 Dec 2026 13:41:06 GMT  
		Size: 12.1 KB (12058 bytes)  
		MIME: application/vnd.in-toto+json

### `traefik:langres` - linux; s390x

```console
$ docker pull traefik@sha256:311fdbf09c441ea728cbf1ee38ec12017631dd4eeda165bcf7601bb07cceb0b9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **53.5 MB (53515332 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a04d71b8990fffdf439df2c78dc664250003460a2b8690cedc1842e83aead0ff`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["traefik"]`

```dockerfile
# Wed, 16 Dec 2026 02:15:35 GMT
ADD alpine-minirootfs-3.25.1-s390x.tar.gz / # buildkit
# Wed, 16 Dec 2026 02:15:35 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 03:58:47 GMT
RUN apk --no-cache add ca-certificates tzdata # buildkit
# Wed, 16 Dec 2026 03:58:50 GMT
RUN set -ex; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		armhf) arch='armv6' ;;         armv7) arch='armv7' ;; 		aarch64) arch='arm64' ;; 		x86_64) arch='amd64' ;; 		riscv64) arch='riscv64' ;; 		s390x) arch='s390x' ;; 		ppc64le) arch='ppc64le' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget --quiet -O /tmp/traefik.tar.gz "https://github.com/traefik/traefik/releases/download/v3.7.22/traefik_v3.7.22_linux_$arch.tar.gz"; 	tar xzvf /tmp/traefik.tar.gz -C /usr/local/bin traefik; 	rm -f /tmp/traefik.tar.gz; 	chmod +x /usr/local/bin/traefik # buildkit
# Wed, 16 Dec 2026 03:58:50 GMT
COPY entrypoint.sh / # buildkit
# Wed, 16 Dec 2026 03:58:50 GMT
EXPOSE map[80/tcp:{}]
# Wed, 16 Dec 2026 03:58:50 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Wed, 16 Dec 2026 03:58:50 GMT
CMD ["traefik"]
# Wed, 16 Dec 2026 03:58:50 GMT
LABEL org.opencontainers.image.vendor=Traefik Labs org.opencontainers.image.url=https://traefik.io org.opencontainers.image.source=https://github.com/traefik/traefik org.opencontainers.image.title=Traefik org.opencontainers.image.description=A modern reverse-proxy org.opencontainers.image.version=v3.7.22 org.opencontainers.image.documentation=https://docs.traefik.io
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
	-	`sha256:b05e58dcbc1f76fa50cb4b53d714778bb93d9ed56eac8e4c59fc956c025f5374`  
		Last Modified: Wed, 16 Dec 2026 03:59:31 GMT  
		Size: 49.4 MB (49368485 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eedc9d95d86f0cda217e8df9dcab81d8a5dd6227cfb41e5f26735c318ccea453`  
		Last Modified: Wed, 16 Dec 2026 03:59:30 GMT  
		Size: 369.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `traefik:langres` - unknown; unknown

```console
$ docker pull traefik@sha256:0f606649aedf049702cc42647bdd76e45255343f3db239af3f81610e2f2f5ea6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.3 MB (1253829 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cba9dc9869796b54e775c22a35f026b55d9f20365ad91a88715c66c7ae542bba`

```dockerfile
```

-	Layers:
	-	`sha256:9b6f2bbe2cd20dd359cdcd70a6bfb4c82e9794e5035d4b4d9fccc7361a63858b`  
		Last Modified: Wed, 16 Dec 2026 03:59:30 GMT  
		Size: 1.2 MB (1241822 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:96c415d0ac2ee53cc1fd85ad5530d5c89693bf7f41b8237f22750cff5f0f9993`  
		Last Modified: Wed, 16 Dec 2026 03:59:30 GMT  
		Size: 12.0 KB (12007 bytes)  
		MIME: application/vnd.in-toto+json
