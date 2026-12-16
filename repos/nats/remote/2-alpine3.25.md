## `nats:2-alpine3.25`

```console
$ docker pull nats@sha256:272332ed05267f3d45e2a2e0b2de55096c1909f12d47ff463fac10a180ca8e60
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 12
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v6
	-	unknown; unknown
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown
	-	linux; s390x
	-	unknown; unknown

### `nats:2-alpine3.25` - linux; amd64

```console
$ docker pull nats@sha256:332a0a5c14e866c1797474b6d8ca611ea06f92e02604bb981c4ee5f6e346af58
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.9 MB (11875383 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1868826a595ed86267ef92902c2bd2a07e7a24126d780a896c3616fce1a9f4c6`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Fri, 04 Dec 2026 01:25:37 GMT
ADD alpine-minirootfs-3.25.0-x86_64.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:25:37 GMT
CMD ["/bin/sh"]
# Tue, 15 Dec 2026 20:33:30 GMT
ENV NATS_SERVER=2.15.4
# Tue, 15 Dec 2026 20:33:30 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Tue, 15 Dec 2026 20:33:30 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='8ce448e40add804c5ed7be3fffe6d0e821d62afe4206c3241dad5c1266434d93' ;;     armhf) natsArch='arm6'; sha256='c3b8d24c07c9d359dc7abd457a373d5293f6e538fb3c09f52010304f98e995d0' ;;     armv7) natsArch='arm7'; sha256='7994e06dd65e9afc2b98fcd716585873c06eff5e019c0934edd9e393ec455110' ;;     x86_64) natsArch='amd64'; sha256='f18e89a0646174fef4eae3ba9f6e8bec96f277657f089f1c2e6b51d3f37b9d85' ;;     x86) natsArch='386'; sha256='c087aef973aa7a694801dc6e40eac52e287e2d9ed91c03fe8e3a698ec85fc0c8' ;;     s390x) natsArch='s390x'; sha256='a167dfa2edf79278f30a05e9d37c4fbb9f3b42ca0489b577a74689cef6ef2f2e' ;;     ppc64le) natsArch='ppc64le'; sha256='23bedda072781833e9ae83d0a2c1d3b1a906ec856c746b036bcc4f49957aabc5' ;;     loong64) natsArch='loong64'; sha256='562e6738d8271a3f389042206c9d7c8a1b7f013a375300c06d59ab8acb188341' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Tue, 15 Dec 2026 20:33:30 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Tue, 15 Dec 2026 20:33:30 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Tue, 15 Dec 2026 20:33:30 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 20:33:30 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 15 Dec 2026 20:33:30 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:916b0eb93fdee80c2fba4dbe91e5d1bec47c7d8424a3a15ad7f7526b3032a30b`  
		Last Modified: Fri, 04 Dec 2026 01:25:41 GMT  
		Size: 3.9 MB (3870084 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2b4c1030679b35a744306eb67df93c67e91cc1a2acbe54b3e4593caa9c254134`  
		Last Modified: Tue, 15 Dec 2026 20:33:35 GMT  
		Size: 8.0 MB (8004331 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fc63e31d0938b3b05336236a1fefce76d2eced2e3ca2c18eae14764a1995ce26`  
		Last Modified: Tue, 15 Dec 2026 20:33:35 GMT  
		Size: 560.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:886bb7f14f326a5d547363443df40bfb3cc1ebe41e93070fe8a92a3db6cac5a6`  
		Last Modified: Tue, 15 Dec 2026 20:33:35 GMT  
		Size: 408.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2-alpine3.25` - unknown; unknown

```console
$ docker pull nats@sha256:a4ae96bd764b62760201ca553c60ae86a38cd96f02c6fa57e472065154283b25
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.4 KB (15404 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a76199f57bf6e6211a237bf9f33a602fc6edffd53d85084ee28cc9ee229dea13`

```dockerfile
```

-	Layers:
	-	`sha256:ea16aa93ff5049183725ff08aa8bbec1eb60b70812a0fa8944600e1e45c94c58`  
		Last Modified: Tue, 15 Dec 2026 20:33:35 GMT  
		Size: 15.4 KB (15404 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2-alpine3.25` - linux; arm variant v6

```console
$ docker pull nats@sha256:46645f016a9f063e1318c9e451bebace79ab93993b67d1bd7660f356a098c96c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.3 MB (11321705 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f360b78b223928d712c179a676119505b2182492da153dee496804146447d94d`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Fri, 04 Dec 2026 01:22:38 GMT
ADD alpine-minirootfs-3.25.0-armhf.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:22:38 GMT
CMD ["/bin/sh"]
# Tue, 15 Dec 2026 20:26:10 GMT
ENV NATS_SERVER=2.15.4
# Tue, 15 Dec 2026 20:26:10 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Tue, 15 Dec 2026 20:26:10 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='8ce448e40add804c5ed7be3fffe6d0e821d62afe4206c3241dad5c1266434d93' ;;     armhf) natsArch='arm6'; sha256='c3b8d24c07c9d359dc7abd457a373d5293f6e538fb3c09f52010304f98e995d0' ;;     armv7) natsArch='arm7'; sha256='7994e06dd65e9afc2b98fcd716585873c06eff5e019c0934edd9e393ec455110' ;;     x86_64) natsArch='amd64'; sha256='f18e89a0646174fef4eae3ba9f6e8bec96f277657f089f1c2e6b51d3f37b9d85' ;;     x86) natsArch='386'; sha256='c087aef973aa7a694801dc6e40eac52e287e2d9ed91c03fe8e3a698ec85fc0c8' ;;     s390x) natsArch='s390x'; sha256='a167dfa2edf79278f30a05e9d37c4fbb9f3b42ca0489b577a74689cef6ef2f2e' ;;     ppc64le) natsArch='ppc64le'; sha256='23bedda072781833e9ae83d0a2c1d3b1a906ec856c746b036bcc4f49957aabc5' ;;     loong64) natsArch='loong64'; sha256='562e6738d8271a3f389042206c9d7c8a1b7f013a375300c06d59ab8acb188341' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Tue, 15 Dec 2026 20:26:10 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Tue, 15 Dec 2026 20:26:10 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Tue, 15 Dec 2026 20:26:10 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 20:26:10 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 15 Dec 2026 20:26:10 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:7826fd8f57d624bd9b2c5e0fc03978dd2a7b652f7faa676b6e31f9c9e5e50bc8`  
		Last Modified: Fri, 04 Dec 2026 01:22:42 GMT  
		Size: 3.6 MB (3578204 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ff890f05fd864e6ac0fc0ce12964f41b6ea0a32d7f2fa25256de607bc5d9b3dd`  
		Last Modified: Tue, 15 Dec 2026 20:26:15 GMT  
		Size: 7.7 MB (7742533 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f479ba60e5f0b9301d9fdc27560d71d57b80c8f497096ba7d016b0076b8aa8ea`  
		Last Modified: Tue, 15 Dec 2026 20:26:15 GMT  
		Size: 559.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f9977b7624c5c3550a289dc5da1472dbf561d01f30b8616d3765a57fb1dcf57`  
		Last Modified: Tue, 15 Dec 2026 20:26:15 GMT  
		Size: 409.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2-alpine3.25` - unknown; unknown

```console
$ docker pull nats@sha256:e5cfa02f75993a903cc6a779d45db9365dbc40467b1298c10c8134bd70ec9a97
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.5 KB (15515 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9d07d4f614205cc66bdec741088092c1afb5dd39c050a5dafad4c417b292b1f2`

```dockerfile
```

-	Layers:
	-	`sha256:d678aaf0bdf7a1fea0371c192a6e97ad4a2d18337da3e207fa5333153b05c1f4`  
		Last Modified: Tue, 15 Dec 2026 20:26:15 GMT  
		Size: 15.5 KB (15515 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2-alpine3.25` - linux; arm variant v7

```console
$ docker pull nats@sha256:ae4d4291849ece291f3d8a3a84dd84acb88b3e849b4c6290cb10bb2096ba7014
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.0 MB (11020587 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2db7f0ed4779674b6ef399e6f2017010f68986a50d8e28186eb4e983f219e29c`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Fri, 04 Dec 2026 01:22:24 GMT
ADD alpine-minirootfs-3.25.0-armv7.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:22:24 GMT
CMD ["/bin/sh"]
# Tue, 15 Dec 2026 20:25:27 GMT
ENV NATS_SERVER=2.15.4
# Tue, 15 Dec 2026 20:25:27 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Tue, 15 Dec 2026 20:25:27 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='8ce448e40add804c5ed7be3fffe6d0e821d62afe4206c3241dad5c1266434d93' ;;     armhf) natsArch='arm6'; sha256='c3b8d24c07c9d359dc7abd457a373d5293f6e538fb3c09f52010304f98e995d0' ;;     armv7) natsArch='arm7'; sha256='7994e06dd65e9afc2b98fcd716585873c06eff5e019c0934edd9e393ec455110' ;;     x86_64) natsArch='amd64'; sha256='f18e89a0646174fef4eae3ba9f6e8bec96f277657f089f1c2e6b51d3f37b9d85' ;;     x86) natsArch='386'; sha256='c087aef973aa7a694801dc6e40eac52e287e2d9ed91c03fe8e3a698ec85fc0c8' ;;     s390x) natsArch='s390x'; sha256='a167dfa2edf79278f30a05e9d37c4fbb9f3b42ca0489b577a74689cef6ef2f2e' ;;     ppc64le) natsArch='ppc64le'; sha256='23bedda072781833e9ae83d0a2c1d3b1a906ec856c746b036bcc4f49957aabc5' ;;     loong64) natsArch='loong64'; sha256='562e6738d8271a3f389042206c9d7c8a1b7f013a375300c06d59ab8acb188341' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Tue, 15 Dec 2026 20:25:27 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Tue, 15 Dec 2026 20:25:27 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Tue, 15 Dec 2026 20:25:27 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 20:25:27 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 15 Dec 2026 20:25:27 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:b03a6a637b37a567a0d97c6b3fed751c70b3c6dc182c96db1d99698bafa93463`  
		Last Modified: Fri, 04 Dec 2026 01:22:30 GMT  
		Size: 3.3 MB (3285517 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6bac65bc4241d3923db3f66875ab11443bd160bb6bd5933daebe0aa0f1eaad9f`  
		Last Modified: Tue, 15 Dec 2026 20:25:32 GMT  
		Size: 7.7 MB (7734102 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:595d7669fd109235e6e405f681dcd67b353385ea40a256fb2fb9e2071786bbd8`  
		Last Modified: Tue, 15 Dec 2026 20:25:31 GMT  
		Size: 560.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:61c6d32baea6d61f61cc7e87cedbc78e8fda25a79557c6d3cc61c2d1a1d70174`  
		Last Modified: Tue, 15 Dec 2026 20:25:31 GMT  
		Size: 408.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2-alpine3.25` - unknown; unknown

```console
$ docker pull nats@sha256:51e6386f30cb4f9cce1cad8ebf3aa7d8cdb4d9765eec49402f63927df43eba84
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.5 KB (15515 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:88feedf762f5ef4c7fb76f7cfddf0b2ebe4c9cebab9dea6a3870a870d257a549`

```dockerfile
```

-	Layers:
	-	`sha256:0ae1892bb9ef321ff39c9ac469efb6a62856c2bade121e599e1976651d2920c4`  
		Last Modified: Tue, 15 Dec 2026 20:25:31 GMT  
		Size: 15.5 KB (15515 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2-alpine3.25` - linux; arm64 variant v8

```console
$ docker pull nats@sha256:b2200b0545e271d3f297a3cfbf6b9de23cbe1feecb88fd2675aafad1b61f7ed3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.5 MB (11499803 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:37ab29753b52ea4e91283cd85e926bf44aa85d6d03bd67da750e7b77078aea9d`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:42 GMT
ADD alpine-minirootfs-3.25.1-aarch64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:42 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:14:03 GMT
ENV NATS_SERVER=2.15.4
# Wed, 16 Dec 2026 02:14:03 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Wed, 16 Dec 2026 02:14:03 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='8ce448e40add804c5ed7be3fffe6d0e821d62afe4206c3241dad5c1266434d93' ;;     armhf) natsArch='arm6'; sha256='c3b8d24c07c9d359dc7abd457a373d5293f6e538fb3c09f52010304f98e995d0' ;;     armv7) natsArch='arm7'; sha256='7994e06dd65e9afc2b98fcd716585873c06eff5e019c0934edd9e393ec455110' ;;     x86_64) natsArch='amd64'; sha256='f18e89a0646174fef4eae3ba9f6e8bec96f277657f089f1c2e6b51d3f37b9d85' ;;     x86) natsArch='386'; sha256='c087aef973aa7a694801dc6e40eac52e287e2d9ed91c03fe8e3a698ec85fc0c8' ;;     s390x) natsArch='s390x'; sha256='a167dfa2edf79278f30a05e9d37c4fbb9f3b42ca0489b577a74689cef6ef2f2e' ;;     ppc64le) natsArch='ppc64le'; sha256='23bedda072781833e9ae83d0a2c1d3b1a906ec856c746b036bcc4f49957aabc5' ;;     loong64) natsArch='loong64'; sha256='562e6738d8271a3f389042206c9d7c8a1b7f013a375300c06d59ab8acb188341' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Wed, 16 Dec 2026 02:14:03 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Wed, 16 Dec 2026 02:14:03 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Wed, 16 Dec 2026 02:14:03 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 02:14:03 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:14:03 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:a41bd753a09b7ed72d1914aefb9f61000832301f2027d58baee9489242c1d0cb`  
		Last Modified: Wed, 16 Dec 2026 01:13:48 GMT  
		Size: 4.2 MB (4209212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:20cd207e585a3580fb3af42341e9d7abab95d58aaaf852151351a6380618206c`  
		Last Modified: Wed, 16 Dec 2026 02:14:08 GMT  
		Size: 7.3 MB (7289622 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:63e4a4ce9ae52b150deb913cc527411d1a997b44d690a56ada06a618b07048cc`  
		Last Modified: Wed, 16 Dec 2026 02:14:08 GMT  
		Size: 560.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ffc932e0fa75c7bdb2cadf173484212e74f394e326c86d1ce6e278ded3951aa9`  
		Last Modified: Wed, 16 Dec 2026 02:14:08 GMT  
		Size: 409.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2-alpine3.25` - unknown; unknown

```console
$ docker pull nats@sha256:2421236859d4164fe8be7db2ac5df323c6cf0948cee8b2996a69475100e8b9d8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.6 KB (15556 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:91e913f23f9146359e80fd8d3b9b580ea9557d2b413fbea79895a01247244301`

```dockerfile
```

-	Layers:
	-	`sha256:019fc593a1568291156b5785d5569b77e5890f9634810ab5ca357c5193178904`  
		Last Modified: Wed, 16 Dec 2026 02:14:08 GMT  
		Size: 15.6 KB (15556 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2-alpine3.25` - linux; ppc64le

```console
$ docker pull nats@sha256:900a9feaddea26e5e863d3c53cdfaebf7d93ba79b06e5b7941e1c1155ca7807f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.2 MB (11201836 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b015b78059ba5a0b62044f57ebbc18572f2db0e5f4fca28418d4976e0429d360`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Fri, 04 Dec 2026 01:46:28 GMT
ADD alpine-minirootfs-3.25.0-ppc64le.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:46:28 GMT
CMD ["/bin/sh"]
# Tue, 15 Dec 2026 20:24:10 GMT
ENV NATS_SERVER=2.15.4
# Tue, 15 Dec 2026 20:24:10 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Tue, 15 Dec 2026 20:24:10 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='8ce448e40add804c5ed7be3fffe6d0e821d62afe4206c3241dad5c1266434d93' ;;     armhf) natsArch='arm6'; sha256='c3b8d24c07c9d359dc7abd457a373d5293f6e538fb3c09f52010304f98e995d0' ;;     armv7) natsArch='arm7'; sha256='7994e06dd65e9afc2b98fcd716585873c06eff5e019c0934edd9e393ec455110' ;;     x86_64) natsArch='amd64'; sha256='f18e89a0646174fef4eae3ba9f6e8bec96f277657f089f1c2e6b51d3f37b9d85' ;;     x86) natsArch='386'; sha256='c087aef973aa7a694801dc6e40eac52e287e2d9ed91c03fe8e3a698ec85fc0c8' ;;     s390x) natsArch='s390x'; sha256='a167dfa2edf79278f30a05e9d37c4fbb9f3b42ca0489b577a74689cef6ef2f2e' ;;     ppc64le) natsArch='ppc64le'; sha256='23bedda072781833e9ae83d0a2c1d3b1a906ec856c746b036bcc4f49957aabc5' ;;     loong64) natsArch='loong64'; sha256='562e6738d8271a3f389042206c9d7c8a1b7f013a375300c06d59ab8acb188341' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Tue, 15 Dec 2026 20:24:11 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Tue, 15 Dec 2026 20:24:12 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Tue, 15 Dec 2026 20:24:12 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 20:24:12 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 15 Dec 2026 20:24:12 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:27566861a3922d00c54c643ab0ecde690b5e51cfc5481300eed1d56fdbc4a6d9`  
		Last Modified: Fri, 04 Dec 2026 01:46:40 GMT  
		Size: 3.8 MB (3837217 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98e47a75351accb21626a391a06e9497621d6a38216d6ec9473307e5e3c354ed`  
		Last Modified: Tue, 15 Dec 2026 20:24:19 GMT  
		Size: 7.4 MB (7363650 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b6103c87f16e6ec73c5bf798047f8106b3f7fc5bbe2d5d15949271724d329822`  
		Last Modified: Tue, 15 Dec 2026 20:24:19 GMT  
		Size: 560.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5cc1a03de35ed5a5e40854dcfeb2e86c651dd9c123d7e97e86e69df058e7e978`  
		Last Modified: Tue, 15 Dec 2026 20:24:19 GMT  
		Size: 409.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2-alpine3.25` - unknown; unknown

```console
$ docker pull nats@sha256:0f5e7cf7c88d6f435d8a3ffc07e7bd999060d8a3001057aff83193d3f986353e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.5 KB (15472 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c2d7c9b6c9e9c3cf9ad392359dfee88f2a9e21756e5cc53e4721028830334103`

```dockerfile
```

-	Layers:
	-	`sha256:abba02da3f1fede2d2549f4ba380ec991cdd404fd5ff190ad24d3a132cb14b90`  
		Last Modified: Tue, 15 Dec 2026 20:24:19 GMT  
		Size: 15.5 KB (15472 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2-alpine3.25` - linux; s390x

```console
$ docker pull nats@sha256:03ebd3a719315e5de3713f90dbfeee603ce40637bd2ca480580373d5adc148a8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.5 MB (11529959 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e22bf812b70859b3db05062a3905de738cfcf1b8d90b707aa7f0f2709d8ec8b2`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 02:15:35 GMT
ADD alpine-minirootfs-3.25.1-s390x.tar.gz / # buildkit
# Wed, 16 Dec 2026 02:15:35 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 03:23:14 GMT
ENV NATS_SERVER=2.15.4
# Wed, 16 Dec 2026 03:23:14 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Wed, 16 Dec 2026 03:23:14 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='8ce448e40add804c5ed7be3fffe6d0e821d62afe4206c3241dad5c1266434d93' ;;     armhf) natsArch='arm6'; sha256='c3b8d24c07c9d359dc7abd457a373d5293f6e538fb3c09f52010304f98e995d0' ;;     armv7) natsArch='arm7'; sha256='7994e06dd65e9afc2b98fcd716585873c06eff5e019c0934edd9e393ec455110' ;;     x86_64) natsArch='amd64'; sha256='f18e89a0646174fef4eae3ba9f6e8bec96f277657f089f1c2e6b51d3f37b9d85' ;;     x86) natsArch='386'; sha256='c087aef973aa7a694801dc6e40eac52e287e2d9ed91c03fe8e3a698ec85fc0c8' ;;     s390x) natsArch='s390x'; sha256='a167dfa2edf79278f30a05e9d37c4fbb9f3b42ca0489b577a74689cef6ef2f2e' ;;     ppc64le) natsArch='ppc64le'; sha256='23bedda072781833e9ae83d0a2c1d3b1a906ec856c746b036bcc4f49957aabc5' ;;     loong64) natsArch='loong64'; sha256='562e6738d8271a3f389042206c9d7c8a1b7f013a375300c06d59ab8acb188341' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Wed, 16 Dec 2026 03:23:14 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Wed, 16 Dec 2026 03:23:14 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Wed, 16 Dec 2026 03:23:14 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 03:23:14 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 03:23:14 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:15783d4c87e5d41f0ea054b413517fb28d6f042d5ac99a8bc085e8977891c600`  
		Last Modified: Wed, 16 Dec 2026 02:15:54 GMT  
		Size: 3.7 MB (3733046 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bf8a44af7e78af355bcd4e7bf2ad19492d4e72dc31210b0061003565e3542f96`  
		Last Modified: Wed, 16 Dec 2026 03:23:22 GMT  
		Size: 7.8 MB (7795946 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a6b8fd11d1e9bf278152f7b861c25126942c7dbff0c338db2b3bfaaa4a546430`  
		Last Modified: Wed, 16 Dec 2026 03:23:22 GMT  
		Size: 560.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:72843d7b7087a45828cea9b87e1aded1932bc5000cd1795612df6353d4de8261`  
		Last Modified: Wed, 16 Dec 2026 03:23:22 GMT  
		Size: 407.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2-alpine3.25` - unknown; unknown

```console
$ docker pull nats@sha256:5f87a883f5bb4f89efcc871aa883bff5e8916767ee4cc9647a56ca76a2dc4486
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.4 KB (15404 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6eab71614e2bbd7aa0aa55ed91cdcb2361ce59055739a4ee1ed836c9ef0d8a76`

```dockerfile
```

-	Layers:
	-	`sha256:9ce791cccdc622de931a7c1efcbdfe651ad94e4f380ad0c7c796f109c8403d1c`  
		Last Modified: Wed, 16 Dec 2026 03:23:22 GMT  
		Size: 15.4 KB (15404 bytes)  
		MIME: application/vnd.in-toto+json
