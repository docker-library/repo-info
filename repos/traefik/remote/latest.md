## `traefik:latest`

```console
$ docker pull traefik@sha256:1701c98c915dcfb1e7b38d2aac9b0ac9e0383c7f6fbc5a41bea5a8b5bef183ec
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
$ docker pull traefik@sha256:dcd30d229a11fabc2294845349b5a5b12b9d7a7a7fba5fde72c799394e1de56d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **64.7 MB (64658632 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2a571719e34b95bef2c4a449f503f73547829fbacdc9eb96f4035f18eb3f0634`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["traefik"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:48 GMT
ADD alpine-minirootfs-3.25.1-x86_64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:48 GMT
CMD ["/bin/sh"]
# Thu, 17 Dec 2026 19:49:58 GMT
RUN apk --no-cache add ca-certificates tzdata # buildkit
# Thu, 17 Dec 2026 19:50:07 GMT
RUN set -ex; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		armhf) arch='armv6' ;;         armv7) arch='armv7' ;; 		aarch64) arch='arm64' ;; 		x86_64) arch='amd64' ;; 		riscv64) arch='riscv64' ;; 		s390x) arch='s390x' ;; 		ppc64le) arch='ppc64le' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget --quiet -O /tmp/traefik.tar.gz "https://github.com/traefik/traefik/releases/download/v3.8.3/traefik_v3.8.3_linux_$arch.tar.gz"; 	tar xzvf /tmp/traefik.tar.gz -C /usr/local/bin traefik; 	rm -f /tmp/traefik.tar.gz; 	chmod +x /usr/local/bin/traefik # buildkit
# Thu, 17 Dec 2026 19:50:07 GMT
COPY entrypoint.sh / # buildkit
# Thu, 17 Dec 2026 19:50:07 GMT
EXPOSE map[80/tcp:{}]
# Thu, 17 Dec 2026 19:50:07 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Thu, 17 Dec 2026 19:50:07 GMT
CMD ["traefik"]
# Thu, 17 Dec 2026 19:50:07 GMT
LABEL org.opencontainers.image.vendor=Traefik Labs org.opencontainers.image.url=https://traefik.io org.opencontainers.image.source=https://github.com/traefik/traefik org.opencontainers.image.title=Traefik org.opencontainers.image.description=A modern reverse-proxy org.opencontainers.image.version=v3.8.3 org.opencontainers.image.documentation=https://docs.traefik.io
```

-	Layers:
	-	`sha256:da0a1c98e295b19bf90c5840431e659b00b7b814a34fb0f154b38040131cf2a1`  
		Last Modified: Wed, 16 Dec 2026 01:13:55 GMT  
		Size: 3.9 MB (3873817 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f816148d5d90559b24a27db4dd8ebc14d5dd96609d2e5a3f13595973ff35b740`  
		Last Modified: Thu, 17 Dec 2026 19:50:36 GMT  
		Size: 412.0 KB (412032 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ce2ce89a71754f1d8eda4ea0697b6961e9b90bfd292e69ca9a1eb1195a529787`  
		Last Modified: Thu, 17 Dec 2026 19:50:38 GMT  
		Size: 60.4 MB (60372414 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:66c6f3b25ce93f84fd1553135bc61f6549ea26ae6303ec3b608b9a2a69666a0c`  
		Last Modified: Thu, 17 Dec 2026 19:50:36 GMT  
		Size: 369.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `traefik:latest` - unknown; unknown

```console
$ docker pull traefik@sha256:4ef80a7f9b2086530f33f28c21c28c5afd44061d74bd6e83107e65ffa2bd833f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.3 MB (1257356 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:118f3acba6e01793b660d63db982841a829a9b2aa3cec309dc84b3321e8c8a0c`

```dockerfile
```

-	Layers:
	-	`sha256:5f1232cdd8f4c89757f1d9c4ffadd5b29f3b4b36b0fb29fabde8c59f3833a344`  
		Last Modified: Thu, 17 Dec 2026 19:50:36 GMT  
		Size: 1.2 MB (1244479 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:fe5dde82a1072a8cf4f9d598bde3a180cffde495b04af6e830d85d6463074911`  
		Last Modified: Thu, 17 Dec 2026 19:50:36 GMT  
		Size: 12.9 KB (12877 bytes)  
		MIME: application/vnd.in-toto+json

### `traefik:latest` - linux; arm variant v6

```console
$ docker pull traefik@sha256:3a02e823c2ddcff646444184941e0fd8f4e26f3a0bb7ccdf4f391a3fc5b76434
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **59.6 MB (59606374 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:560fb946ac40cd43f8afcbfac669a948365292bdf84933023be532befb7bf0c4`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["traefik"]`

```dockerfile
# Wed, 16 Dec 2026 01:15:08 GMT
ADD alpine-minirootfs-3.25.1-armhf.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:15:08 GMT
CMD ["/bin/sh"]
# Thu, 17 Dec 2026 19:46:17 GMT
RUN apk --no-cache add ca-certificates tzdata # buildkit
# Thu, 17 Dec 2026 19:46:21 GMT
RUN set -ex; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		armhf) arch='armv6' ;;         armv7) arch='armv7' ;; 		aarch64) arch='arm64' ;; 		x86_64) arch='amd64' ;; 		riscv64) arch='riscv64' ;; 		s390x) arch='s390x' ;; 		ppc64le) arch='ppc64le' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget --quiet -O /tmp/traefik.tar.gz "https://github.com/traefik/traefik/releases/download/v3.8.3/traefik_v3.8.3_linux_$arch.tar.gz"; 	tar xzvf /tmp/traefik.tar.gz -C /usr/local/bin traefik; 	rm -f /tmp/traefik.tar.gz; 	chmod +x /usr/local/bin/traefik # buildkit
# Thu, 17 Dec 2026 19:46:22 GMT
COPY entrypoint.sh / # buildkit
# Thu, 17 Dec 2026 19:46:22 GMT
EXPOSE map[80/tcp:{}]
# Thu, 17 Dec 2026 19:46:22 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Thu, 17 Dec 2026 19:46:22 GMT
CMD ["traefik"]
# Thu, 17 Dec 2026 19:46:22 GMT
LABEL org.opencontainers.image.vendor=Traefik Labs org.opencontainers.image.url=https://traefik.io org.opencontainers.image.source=https://github.com/traefik/traefik org.opencontainers.image.title=Traefik org.opencontainers.image.description=A modern reverse-proxy org.opencontainers.image.version=v3.8.3 org.opencontainers.image.documentation=https://docs.traefik.io
```

-	Layers:
	-	`sha256:c01322409eab2e036e8646c236c2b9a2f9ab5dd6882d3c5a42b5ba01899ce7f0`  
		Last Modified: Wed, 16 Dec 2026 01:15:12 GMT  
		Size: 3.6 MB (3579435 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ebd42bd1d43d298f75c63329d8c893c4b666bcec4d70241fec8beffc6b10f1c6`  
		Last Modified: Thu, 17 Dec 2026 19:46:30 GMT  
		Size: 413.7 KB (413738 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d1b5cd67461d729147f3833154c23e1b4ab4d9fde1586c814e7a3990758c06be`  
		Last Modified: Thu, 17 Dec 2026 19:46:32 GMT  
		Size: 55.6 MB (55612835 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0a6060df31c95f0c3f70ce6749f56b5068c52c03fadb30eedd387e83e6b7e128`  
		Last Modified: Thu, 17 Dec 2026 19:46:30 GMT  
		Size: 366.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `traefik:latest` - unknown; unknown

```console
$ docker pull traefik@sha256:69bebf2465dbf74b043be7ee2d307d2318c5b11892e459b00d28ccfbda74a30b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **12.8 KB (12787 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:015cf52d90c470b1a233692fd1e959881e40a15499270f9460b0a1781d6affb6`

```dockerfile
```

-	Layers:
	-	`sha256:6203233dce8b902a070e7c797c2b0810d5d8c0362987d9f871407d2dede35807`  
		Last Modified: Thu, 17 Dec 2026 19:46:30 GMT  
		Size: 12.8 KB (12787 bytes)  
		MIME: application/vnd.in-toto+json

### `traefik:latest` - linux; arm64 variant v8

```console
$ docker pull traefik@sha256:f8fd1a477779237aff792056354dabf02f55178bb26a7aef79c8a9dfd7a4d491
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **58.6 MB (58628523 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:83ccea2277a4ea7bd1428e2444b4aed771702bb0f0bc1cf5f19d4eeeaf74ac33`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["traefik"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:42 GMT
ADD alpine-minirootfs-3.25.1-aarch64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:42 GMT
CMD ["/bin/sh"]
# Thu, 17 Dec 2026 19:50:17 GMT
RUN apk --no-cache add ca-certificates tzdata # buildkit
# Thu, 17 Dec 2026 19:50:20 GMT
RUN set -ex; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		armhf) arch='armv6' ;;         armv7) arch='armv7' ;; 		aarch64) arch='arm64' ;; 		x86_64) arch='amd64' ;; 		riscv64) arch='riscv64' ;; 		s390x) arch='s390x' ;; 		ppc64le) arch='ppc64le' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget --quiet -O /tmp/traefik.tar.gz "https://github.com/traefik/traefik/releases/download/v3.8.3/traefik_v3.8.3_linux_$arch.tar.gz"; 	tar xzvf /tmp/traefik.tar.gz -C /usr/local/bin traefik; 	rm -f /tmp/traefik.tar.gz; 	chmod +x /usr/local/bin/traefik # buildkit
# Thu, 17 Dec 2026 19:50:20 GMT
COPY entrypoint.sh / # buildkit
# Thu, 17 Dec 2026 19:50:20 GMT
EXPOSE map[80/tcp:{}]
# Thu, 17 Dec 2026 19:50:20 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Thu, 17 Dec 2026 19:50:20 GMT
CMD ["traefik"]
# Thu, 17 Dec 2026 19:50:20 GMT
LABEL org.opencontainers.image.vendor=Traefik Labs org.opencontainers.image.url=https://traefik.io org.opencontainers.image.source=https://github.com/traefik/traefik org.opencontainers.image.title=Traefik org.opencontainers.image.description=A modern reverse-proxy org.opencontainers.image.version=v3.8.3 org.opencontainers.image.documentation=https://docs.traefik.io
```

-	Layers:
	-	`sha256:a41bd753a09b7ed72d1914aefb9f61000832301f2027d58baee9489242c1d0cb`  
		Last Modified: Wed, 16 Dec 2026 01:13:48 GMT  
		Size: 4.2 MB (4209212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1bd41b649e37f4baa84dc27e0a77222c1f66e187b04c682354703b54bcbe4f0d`  
		Last Modified: Thu, 17 Dec 2026 19:50:54 GMT  
		Size: 415.6 KB (415574 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e58f3395c4bc28c866eb35dd968a6d255ac2f2ff013a07179e10cdbccbf5e129`  
		Last Modified: Thu, 17 Dec 2026 19:50:55 GMT  
		Size: 54.0 MB (54003368 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c07bf03ef93d1d617b68c1cdeb85b8ff2646f2d2aa85ccdeef2de4f3d033f626`  
		Last Modified: Thu, 17 Dec 2026 19:50:54 GMT  
		Size: 369.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `traefik:latest` - unknown; unknown

```console
$ docker pull traefik@sha256:cedb69c4ff07cb240095981347bfa1736b3e43a34464a01ce08d327033c5b15e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.3 MB (1257001 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9dc5558e011c8f2d40e0d18b8bebab81a966d6712ca16d7d4ac285fd658361d0`

```dockerfile
```

-	Layers:
	-	`sha256:c270ee15a34657c8ef1ccbca4305aa21448d725b9184b0ccb7dc4a655d01d1ba`  
		Last Modified: Thu, 17 Dec 2026 19:50:54 GMT  
		Size: 1.2 MB (1243957 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e812e6ac374f8171fc6c9073e0aa5ccd28e79577a9b6850822864e60426bd7ac`  
		Last Modified: Thu, 17 Dec 2026 19:50:54 GMT  
		Size: 13.0 KB (13044 bytes)  
		MIME: application/vnd.in-toto+json

### `traefik:latest` - linux; ppc64le

```console
$ docker pull traefik@sha256:ba579f6c7c1902445cda6560f32268aa556a6ac987016da49e16256d6f249505
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **57.0 MB (56958782 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c7164c2630dbcfe97a9864cc8003353b1c73e540772c799c7ae43a9ed93bcfcc`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["traefik"]`

```dockerfile
# Wed, 16 Dec 2026 01:26:28 GMT
ADD alpine-minirootfs-3.25.1-ppc64le.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:26:28 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 03:55:02 GMT
RUN apk --no-cache add ca-certificates tzdata # buildkit
# Thu, 17 Dec 2026 22:45:46 GMT
RUN set -ex; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		armhf) arch='armv6' ;;         armv7) arch='armv7' ;; 		aarch64) arch='arm64' ;; 		x86_64) arch='amd64' ;; 		riscv64) arch='riscv64' ;; 		s390x) arch='s390x' ;; 		ppc64le) arch='ppc64le' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget --quiet -O /tmp/traefik.tar.gz "https://github.com/traefik/traefik/releases/download/v3.8.3/traefik_v3.8.3_linux_$arch.tar.gz"; 	tar xzvf /tmp/traefik.tar.gz -C /usr/local/bin traefik; 	rm -f /tmp/traefik.tar.gz; 	chmod +x /usr/local/bin/traefik # buildkit
# Thu, 17 Dec 2026 22:45:47 GMT
COPY entrypoint.sh / # buildkit
# Thu, 17 Dec 2026 22:45:47 GMT
EXPOSE map[80/tcp:{}]
# Thu, 17 Dec 2026 22:45:47 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Thu, 17 Dec 2026 22:45:47 GMT
CMD ["traefik"]
# Thu, 17 Dec 2026 22:45:47 GMT
LABEL org.opencontainers.image.vendor=Traefik Labs org.opencontainers.image.url=https://traefik.io org.opencontainers.image.source=https://github.com/traefik/traefik org.opencontainers.image.title=Traefik org.opencontainers.image.description=A modern reverse-proxy org.opencontainers.image.version=v3.8.3 org.opencontainers.image.documentation=https://docs.traefik.io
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
	-	`sha256:90c68c8d10c5a72e5422f24d447266c560c591f06b5fda743382f58d61730cf4`  
		Last Modified: Thu, 17 Dec 2026 22:46:47 GMT  
		Size: 52.7 MB (52703777 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24524c1902ae46fc533a91e9faf82d972f86b90c9ada484d0d42b141a346c8cb`  
		Last Modified: Thu, 17 Dec 2026 22:46:45 GMT  
		Size: 368.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `traefik:latest` - unknown; unknown

```console
$ docker pull traefik@sha256:887b7c25be8619f46a7b3cbafff828d74957ba58ce141ac743c056e65a3c6740
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.3 MB (1257651 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c9e1f8d3e1ade53867afa384c96f1f842d754a6bf8a758df18309890d78a6431`

```dockerfile
```

-	Layers:
	-	`sha256:5e06780ab2231649e9f91c371a2490df26b0eb994754a61c752e6fa3cb52f6c0`  
		Last Modified: Thu, 17 Dec 2026 22:46:45 GMT  
		Size: 1.2 MB (1244705 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1ba6a824b1d3b66429cc323158680c76fafc89c0e43026691d8784bd1feb01a0`  
		Last Modified: Thu, 17 Dec 2026 22:46:45 GMT  
		Size: 12.9 KB (12946 bytes)  
		MIME: application/vnd.in-toto+json

### `traefik:latest` - linux; riscv64

```console
$ docker pull traefik@sha256:122cb7f50850d72867ec7586a136b3b82ffa09b0a127bc95b0ea8be5bd3b8206
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **62.1 MB (62063871 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f1937186bf6698f11a844cbd5a4d8e77bcbd72c5dff66fcd4b9a12961dafa945`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["traefik"]`

```dockerfile
# Wed, 16 Dec 2026 01:38:20 GMT
ADD alpine-minirootfs-3.25.1-riscv64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:38:20 GMT
CMD ["/bin/sh"]
# Thu, 17 Dec 2026 18:37:44 GMT
RUN apk --no-cache add ca-certificates tzdata # buildkit
# Thu, 17 Dec 2026 18:37:59 GMT
RUN set -ex; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		armhf) arch='armv6' ;;         armv7) arch='armv7' ;; 		aarch64) arch='arm64' ;; 		x86_64) arch='amd64' ;; 		riscv64) arch='riscv64' ;; 		s390x) arch='s390x' ;; 		ppc64le) arch='ppc64le' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget --quiet -O /tmp/traefik.tar.gz "https://github.com/traefik/traefik/releases/download/v3.8.2/traefik_v3.8.2_linux_$arch.tar.gz"; 	tar xzvf /tmp/traefik.tar.gz -C /usr/local/bin traefik; 	rm -f /tmp/traefik.tar.gz; 	chmod +x /usr/local/bin/traefik # buildkit
# Thu, 17 Dec 2026 18:37:59 GMT
COPY entrypoint.sh / # buildkit
# Thu, 17 Dec 2026 18:37:59 GMT
EXPOSE map[80/tcp:{}]
# Thu, 17 Dec 2026 18:37:59 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Thu, 17 Dec 2026 18:37:59 GMT
CMD ["traefik"]
# Thu, 17 Dec 2026 18:37:59 GMT
LABEL org.opencontainers.image.vendor=Traefik Labs org.opencontainers.image.url=https://traefik.io org.opencontainers.image.source=https://github.com/traefik/traefik org.opencontainers.image.title=Traefik org.opencontainers.image.description=A modern reverse-proxy org.opencontainers.image.version=v3.8.2 org.opencontainers.image.documentation=https://docs.traefik.io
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
	-	`sha256:15717bbbbc7cf217d2018fdd045abf509e1f1d2ef34ef471eec1e9b36ac8deff`  
		Last Modified: Thu, 17 Dec 2026 18:42:52 GMT  
		Size: 58.1 MB (58051675 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2c331b5b71934b4448fbd370645f87c9e2e57f116fa9dbfb76cddff075a14f1a`  
		Last Modified: Thu, 17 Dec 2026 18:42:43 GMT  
		Size: 369.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `traefik:latest` - unknown; unknown

```console
$ docker pull traefik@sha256:1d967eb5e3c7562b85def4ccfebb9aa4a6bf4122627f5635050dfa974658da29
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.3 MB (1257644 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:227c0057a200ec91b3344ad8e5dbf1f2e0f422034888c4a8aef7b57046096168`

```dockerfile
```

-	Layers:
	-	`sha256:64b66a6e928cafab99a0a8bd2740cc0eda70b5294ce803e326cf2856dde3c4d7`  
		Last Modified: Thu, 17 Dec 2026 18:42:44 GMT  
		Size: 1.2 MB (1244697 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ed7ffb163fd0c1126755ab254e55efe34c12364ca3ee9fc5daca3c8c7105d5ed`  
		Last Modified: Thu, 17 Dec 2026 18:42:43 GMT  
		Size: 12.9 KB (12947 bytes)  
		MIME: application/vnd.in-toto+json

### `traefik:latest` - linux; s390x

```console
$ docker pull traefik@sha256:7f6f1aca587f1b874e525fcc8e56b20e13bf68d46a1b8d4bedd5aa122d3ef8ef
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **62.4 MB (62400857 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:de4d64606b5901f8fd728635379fe7f3cf2cdf022955e207122e2045ff5e5dea`
-	Entrypoint: `["\/entrypoint.sh"]`
-	Default Command: `["traefik"]`

```dockerfile
# Wed, 16 Dec 2026 02:15:35 GMT
ADD alpine-minirootfs-3.25.1-s390x.tar.gz / # buildkit
# Wed, 16 Dec 2026 02:15:35 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 03:58:36 GMT
RUN apk --no-cache add ca-certificates tzdata # buildkit
# Thu, 17 Dec 2026 19:44:52 GMT
RUN set -ex; 	apkArch="$(apk --print-arch)"; 	case "$apkArch" in 		armhf) arch='armv6' ;;         armv7) arch='armv7' ;; 		aarch64) arch='arm64' ;; 		x86_64) arch='amd64' ;; 		riscv64) arch='riscv64' ;; 		s390x) arch='s390x' ;; 		ppc64le) arch='ppc64le' ;; 		*) echo >&2 "error: unsupported architecture: $apkArch"; exit 1 ;; 	esac; 	wget --quiet -O /tmp/traefik.tar.gz "https://github.com/traefik/traefik/releases/download/v3.8.3/traefik_v3.8.3_linux_$arch.tar.gz"; 	tar xzvf /tmp/traefik.tar.gz -C /usr/local/bin traefik; 	rm -f /tmp/traefik.tar.gz; 	chmod +x /usr/local/bin/traefik # buildkit
# Thu, 17 Dec 2026 19:44:52 GMT
COPY entrypoint.sh / # buildkit
# Thu, 17 Dec 2026 19:44:52 GMT
EXPOSE map[80/tcp:{}]
# Thu, 17 Dec 2026 19:44:52 GMT
ENTRYPOINT ["/entrypoint.sh"]
# Thu, 17 Dec 2026 19:44:52 GMT
CMD ["traefik"]
# Thu, 17 Dec 2026 19:44:52 GMT
LABEL org.opencontainers.image.vendor=Traefik Labs org.opencontainers.image.url=https://traefik.io org.opencontainers.image.source=https://github.com/traefik/traefik org.opencontainers.image.title=Traefik org.opencontainers.image.description=A modern reverse-proxy org.opencontainers.image.version=v3.8.3 org.opencontainers.image.documentation=https://docs.traefik.io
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
	-	`sha256:af72c2fff44ca4fc2461da4763f31053acad13c18dfd044adee0ceffb413078e`  
		Last Modified: Thu, 17 Dec 2026 19:45:35 GMT  
		Size: 58.3 MB (58254011 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:90793d5d46e6a50db9e7d6e65498cccf0fa7cbe2609c9cc9e6e27d3aa40df6c9`  
		Last Modified: Thu, 17 Dec 2026 19:45:33 GMT  
		Size: 369.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `traefik:latest` - unknown; unknown

```console
$ docker pull traefik@sha256:6cdf4d16814e033b9e978a9f515436b001cc7e0f2d10487cebd8670da8822cf6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.3 MB (1257476 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c631d8004bcae5b5a2ede4e4cd299d35ca3614298417b7e6162052b2b53cde21`

```dockerfile
```

-	Layers:
	-	`sha256:a059683a968a8c513da1867d31328f4aaf36f02391da8bbd8d65f35cdb6b359a`  
		Last Modified: Thu, 17 Dec 2026 19:45:33 GMT  
		Size: 1.2 MB (1244599 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2dd5c7ccc6d31dd8719e5386908e71547bfd5b1d4ad35760e67bae2d66f46e2a`  
		Last Modified: Thu, 17 Dec 2026 19:45:33 GMT  
		Size: 12.9 KB (12877 bytes)  
		MIME: application/vnd.in-toto+json
