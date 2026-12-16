## `nats:2-alpine3.25`

```console
$ docker pull nats@sha256:0050e7ff21d17eb1930e244db2c8aa5e1e420920926ee66afbcd8b267add1243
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
$ docker pull nats@sha256:ce9c1f497da3d6c239f06c2c38879c678fe9b8c6ba65354094ca245f914e0dfd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.5 MB (11495913 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:88c4774116dbddc878b3c2bbc04a7db82d1c4fe46044c01a8cae340a327cad1d`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Fri, 04 Dec 2026 01:26:11 GMT
ADD alpine-minirootfs-3.25.0-aarch64.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:26:11 GMT
CMD ["/bin/sh"]
# Tue, 15 Dec 2026 20:34:26 GMT
ENV NATS_SERVER=2.15.4
# Tue, 15 Dec 2026 20:34:26 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Tue, 15 Dec 2026 20:34:26 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='8ce448e40add804c5ed7be3fffe6d0e821d62afe4206c3241dad5c1266434d93' ;;     armhf) natsArch='arm6'; sha256='c3b8d24c07c9d359dc7abd457a373d5293f6e538fb3c09f52010304f98e995d0' ;;     armv7) natsArch='arm7'; sha256='7994e06dd65e9afc2b98fcd716585873c06eff5e019c0934edd9e393ec455110' ;;     x86_64) natsArch='amd64'; sha256='f18e89a0646174fef4eae3ba9f6e8bec96f277657f089f1c2e6b51d3f37b9d85' ;;     x86) natsArch='386'; sha256='c087aef973aa7a694801dc6e40eac52e287e2d9ed91c03fe8e3a698ec85fc0c8' ;;     s390x) natsArch='s390x'; sha256='a167dfa2edf79278f30a05e9d37c4fbb9f3b42ca0489b577a74689cef6ef2f2e' ;;     ppc64le) natsArch='ppc64le'; sha256='23bedda072781833e9ae83d0a2c1d3b1a906ec856c746b036bcc4f49957aabc5' ;;     loong64) natsArch='loong64'; sha256='562e6738d8271a3f389042206c9d7c8a1b7f013a375300c06d59ab8acb188341' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Tue, 15 Dec 2026 20:34:26 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Tue, 15 Dec 2026 20:34:26 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Tue, 15 Dec 2026 20:34:26 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 20:34:26 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 15 Dec 2026 20:34:26 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:9da433b04da59ef99c04cb4adb18de4b272fa6f5116efa4eb779876d95e50f39`  
		Last Modified: Fri, 04 Dec 2026 01:26:16 GMT  
		Size: 4.2 MB (4205320 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:51424311f061d3bc5ccf00dc2ed801b2ba3e9da6d2491f608919ab70a1bd7c01`  
		Last Modified: Tue, 15 Dec 2026 20:34:31 GMT  
		Size: 7.3 MB (7289626 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7fa6a8285f552213abbd9c0bd4fa4bd4f82765af1e902f52e2c7bac1ab4a0caa`  
		Last Modified: Tue, 15 Dec 2026 20:34:30 GMT  
		Size: 560.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f6c3e988ae0a07fa97425e161497eb676e353ca1ff2a84644b964531690b7fde`  
		Last Modified: Tue, 15 Dec 2026 20:34:31 GMT  
		Size: 407.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2-alpine3.25` - unknown; unknown

```console
$ docker pull nats@sha256:341abfe7a6fc1831bc71931ca161a80838d85f0db68ec3c74057d884251900d5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.6 KB (15556 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:45fd9be1036e2c7afc3ec7b98aa04c74f05c21ab71ec8f6b98c9282f8ff948b1`

```dockerfile
```

-	Layers:
	-	`sha256:41aced6500877d232fb27b1ba95b3aa99701db0a80df0180c30d90f23bf73543`  
		Last Modified: Tue, 15 Dec 2026 20:34:31 GMT  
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
$ docker pull nats@sha256:f0552a78665b937a703611ee91f800c02a2e0e66086f1541c0c78b03a1fdb90a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.5 MB (11526336 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cbd3f7da2b362e0d0f448c53c3b63a8d4ec77e6cc2e9191831832323aa43c140`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Fri, 04 Dec 2026 02:02:01 GMT
ADD alpine-minirootfs-3.25.0-s390x.tar.gz / # buildkit
# Fri, 04 Dec 2026 02:02:01 GMT
CMD ["/bin/sh"]
# Tue, 15 Dec 2026 22:22:21 GMT
ENV NATS_SERVER=2.15.4
# Tue, 15 Dec 2026 22:22:21 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Tue, 15 Dec 2026 22:22:21 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='8ce448e40add804c5ed7be3fffe6d0e821d62afe4206c3241dad5c1266434d93' ;;     armhf) natsArch='arm6'; sha256='c3b8d24c07c9d359dc7abd457a373d5293f6e538fb3c09f52010304f98e995d0' ;;     armv7) natsArch='arm7'; sha256='7994e06dd65e9afc2b98fcd716585873c06eff5e019c0934edd9e393ec455110' ;;     x86_64) natsArch='amd64'; sha256='f18e89a0646174fef4eae3ba9f6e8bec96f277657f089f1c2e6b51d3f37b9d85' ;;     x86) natsArch='386'; sha256='c087aef973aa7a694801dc6e40eac52e287e2d9ed91c03fe8e3a698ec85fc0c8' ;;     s390x) natsArch='s390x'; sha256='a167dfa2edf79278f30a05e9d37c4fbb9f3b42ca0489b577a74689cef6ef2f2e' ;;     ppc64le) natsArch='ppc64le'; sha256='23bedda072781833e9ae83d0a2c1d3b1a906ec856c746b036bcc4f49957aabc5' ;;     loong64) natsArch='loong64'; sha256='562e6738d8271a3f389042206c9d7c8a1b7f013a375300c06d59ab8acb188341' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Tue, 15 Dec 2026 22:22:23 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Tue, 15 Dec 2026 22:22:26 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Tue, 15 Dec 2026 22:22:26 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Tue, 15 Dec 2026 22:22:26 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 15 Dec 2026 22:22:26 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:678dd8ae712dc370f8fc08deb563042dd55cacf36703086c9c76cd928e23b4f2`  
		Last Modified: Fri, 04 Dec 2026 02:02:55 GMT  
		Size: 3.7 MB (3729409 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:afc0654cb8d242c09144f48bfa0a1059792b4c63e81df9e59f832f9ac76693d5`  
		Last Modified: Tue, 15 Dec 2026 22:22:56 GMT  
		Size: 7.8 MB (7795956 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a001d46249f3a9bcd079054b0e3a1fc4612f5bad788a47b210b5b10141b65e7f`  
		Last Modified: Tue, 15 Dec 2026 22:22:55 GMT  
		Size: 561.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:91ff8d6d7651068edb1793d328d5ceef6e2e1f7b3adb68ff3df3dc0aaf80bd63`  
		Last Modified: Tue, 15 Dec 2026 22:22:55 GMT  
		Size: 410.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2-alpine3.25` - unknown; unknown

```console
$ docker pull nats@sha256:0fb25789ed07ea9d795527d97d04d260a5e0d0a2b9c3b30bfd26972415cec41e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.4 KB (15404 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0759e73d47082de7dddd5acc0281dc155c9960e6bd3c978127e8a02acc4f325b`

```dockerfile
```

-	Layers:
	-	`sha256:d667622251112e3aefb1f18e6a4742e044c62e576e8e3142df06490be6c33cf2`  
		Last Modified: Tue, 15 Dec 2026 22:22:55 GMT  
		Size: 15.4 KB (15404 bytes)  
		MIME: application/vnd.in-toto+json
