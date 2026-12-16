## `nats:2-alpine3.25`

```console
$ docker pull nats@sha256:fa092d225d8f01cf6a2e8dd0cb51f2dc9457a4cabc47996c18eb1c0bd79aa523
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
$ docker pull nats@sha256:b88c8eef9987be4f8a0f6e0e352959f17672557f6d7dd950f007a9533a75a389
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.9 MB (11879109 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6776d7aefff36cae0316597f7361dc1b16e1e06d8c398083eb7968d90e3fd7fd`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:48 GMT
ADD alpine-minirootfs-3.25.1-x86_64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:48 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:14:17 GMT
ENV NATS_SERVER=2.15.4
# Wed, 16 Dec 2026 02:14:17 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Wed, 16 Dec 2026 02:14:17 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='8ce448e40add804c5ed7be3fffe6d0e821d62afe4206c3241dad5c1266434d93' ;;     armhf) natsArch='arm6'; sha256='c3b8d24c07c9d359dc7abd457a373d5293f6e538fb3c09f52010304f98e995d0' ;;     armv7) natsArch='arm7'; sha256='7994e06dd65e9afc2b98fcd716585873c06eff5e019c0934edd9e393ec455110' ;;     x86_64) natsArch='amd64'; sha256='f18e89a0646174fef4eae3ba9f6e8bec96f277657f089f1c2e6b51d3f37b9d85' ;;     x86) natsArch='386'; sha256='c087aef973aa7a694801dc6e40eac52e287e2d9ed91c03fe8e3a698ec85fc0c8' ;;     s390x) natsArch='s390x'; sha256='a167dfa2edf79278f30a05e9d37c4fbb9f3b42ca0489b577a74689cef6ef2f2e' ;;     ppc64le) natsArch='ppc64le'; sha256='23bedda072781833e9ae83d0a2c1d3b1a906ec856c746b036bcc4f49957aabc5' ;;     loong64) natsArch='loong64'; sha256='562e6738d8271a3f389042206c9d7c8a1b7f013a375300c06d59ab8acb188341' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Wed, 16 Dec 2026 02:14:17 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Wed, 16 Dec 2026 02:14:17 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Wed, 16 Dec 2026 02:14:17 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 02:14:17 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:14:17 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:da0a1c98e295b19bf90c5840431e659b00b7b814a34fb0f154b38040131cf2a1`  
		Last Modified: Wed, 16 Dec 2026 01:13:55 GMT  
		Size: 3.9 MB (3873817 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c9e9464aaa2e1b49acb9162ff116199e4c51a74a97a5b1d4fead53442d329d5e`  
		Last Modified: Wed, 16 Dec 2026 02:14:22 GMT  
		Size: 8.0 MB (8004326 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:92b03e14d94ff115f674ba7402e4c6b1bc41b426117ae57b788644b7efcc7c8f`  
		Last Modified: Wed, 16 Dec 2026 02:14:22 GMT  
		Size: 559.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:85ec4a060faa4bdaf657e9549736964e1f97b047d0c10025a17adb9c4b32d694`  
		Last Modified: Wed, 16 Dec 2026 02:14:22 GMT  
		Size: 407.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2-alpine3.25` - unknown; unknown

```console
$ docker pull nats@sha256:d750f6175713f73b2f0bc5204ed4b436384b31104e19876275a739d9d84486f4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.4 KB (15404 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:66a3123d8a8c05bbbab69679977e908f20afc40667503c665f67c33983ced353`

```dockerfile
```

-	Layers:
	-	`sha256:4e6dcec5569da83715d0497e7e835682009b6ed27d5ac96ca934b77847d3c168`  
		Last Modified: Wed, 16 Dec 2026 02:14:22 GMT  
		Size: 15.4 KB (15404 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2-alpine3.25` - linux; arm variant v6

```console
$ docker pull nats@sha256:7363241cab8dbce0379c5f77dd4aa31f2b1630034fa0c057dae867b656628e80
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.3 MB (11322939 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:70324a678e64e9386a7ae930ed94218a5baedd027cd81e10ffc39fabe46119dc`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 01:15:08 GMT
ADD alpine-minirootfs-3.25.1-armhf.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:15:08 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:17:39 GMT
ENV NATS_SERVER=2.15.4
# Wed, 16 Dec 2026 02:17:39 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Wed, 16 Dec 2026 02:17:39 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='8ce448e40add804c5ed7be3fffe6d0e821d62afe4206c3241dad5c1266434d93' ;;     armhf) natsArch='arm6'; sha256='c3b8d24c07c9d359dc7abd457a373d5293f6e538fb3c09f52010304f98e995d0' ;;     armv7) natsArch='arm7'; sha256='7994e06dd65e9afc2b98fcd716585873c06eff5e019c0934edd9e393ec455110' ;;     x86_64) natsArch='amd64'; sha256='f18e89a0646174fef4eae3ba9f6e8bec96f277657f089f1c2e6b51d3f37b9d85' ;;     x86) natsArch='386'; sha256='c087aef973aa7a694801dc6e40eac52e287e2d9ed91c03fe8e3a698ec85fc0c8' ;;     s390x) natsArch='s390x'; sha256='a167dfa2edf79278f30a05e9d37c4fbb9f3b42ca0489b577a74689cef6ef2f2e' ;;     ppc64le) natsArch='ppc64le'; sha256='23bedda072781833e9ae83d0a2c1d3b1a906ec856c746b036bcc4f49957aabc5' ;;     loong64) natsArch='loong64'; sha256='562e6738d8271a3f389042206c9d7c8a1b7f013a375300c06d59ab8acb188341' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Wed, 16 Dec 2026 02:17:39 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Wed, 16 Dec 2026 02:17:39 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Wed, 16 Dec 2026 02:17:39 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 02:17:39 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:17:39 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:c01322409eab2e036e8646c236c2b9a2f9ab5dd6882d3c5a42b5ba01899ce7f0`  
		Last Modified: Wed, 16 Dec 2026 01:15:12 GMT  
		Size: 3.6 MB (3579435 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4aa460bbc8eb6b5d65e266b616c974a9766edb90809e8313e7129db887acfbd3`  
		Last Modified: Wed, 16 Dec 2026 02:17:44 GMT  
		Size: 7.7 MB (7742537 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e67b79cc71e2cd20963d8350a2b64cf9b5a6093782a8576b76d1c156d24b7244`  
		Last Modified: Wed, 16 Dec 2026 02:17:43 GMT  
		Size: 559.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1e402bc0c345e1ee4fd15ddb6069cc3805ca2dcb296d173aec387d079ae3c70e`  
		Last Modified: Wed, 16 Dec 2026 02:17:43 GMT  
		Size: 408.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2-alpine3.25` - unknown; unknown

```console
$ docker pull nats@sha256:24db4fc68526b0141f8e87f38ab16900d322482d64386cbe44e7523155a104ee
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.5 KB (15516 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d66247ca16c8955a2ec74012c4ac10952293e6efcc223c1d1fe926b06483878c`

```dockerfile
```

-	Layers:
	-	`sha256:779849fda4fb6cf813abc5ee894c7805a3256d46bbcfac10c6c2d4155ad0b888`  
		Last Modified: Wed, 16 Dec 2026 02:17:43 GMT  
		Size: 15.5 KB (15516 bytes)  
		MIME: application/vnd.in-toto+json

### `nats:2-alpine3.25` - linux; arm variant v7

```console
$ docker pull nats@sha256:eb1f1ee50f3c7d5bed6270fdc950b80bd47a18bf9917c7df51b7552daaebba5a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.0 MB (11021591 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8a8d70d1921159828ab75e03b369788a3f9f9385a90c42af2f8afab3b7ef8c73`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 01:25:59 GMT
ADD alpine-minirootfs-3.25.1-armv7.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:25:59 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:17:27 GMT
ENV NATS_SERVER=2.15.4
# Wed, 16 Dec 2026 02:17:27 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Wed, 16 Dec 2026 02:17:27 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='8ce448e40add804c5ed7be3fffe6d0e821d62afe4206c3241dad5c1266434d93' ;;     armhf) natsArch='arm6'; sha256='c3b8d24c07c9d359dc7abd457a373d5293f6e538fb3c09f52010304f98e995d0' ;;     armv7) natsArch='arm7'; sha256='7994e06dd65e9afc2b98fcd716585873c06eff5e019c0934edd9e393ec455110' ;;     x86_64) natsArch='amd64'; sha256='f18e89a0646174fef4eae3ba9f6e8bec96f277657f089f1c2e6b51d3f37b9d85' ;;     x86) natsArch='386'; sha256='c087aef973aa7a694801dc6e40eac52e287e2d9ed91c03fe8e3a698ec85fc0c8' ;;     s390x) natsArch='s390x'; sha256='a167dfa2edf79278f30a05e9d37c4fbb9f3b42ca0489b577a74689cef6ef2f2e' ;;     ppc64le) natsArch='ppc64le'; sha256='23bedda072781833e9ae83d0a2c1d3b1a906ec856c746b036bcc4f49957aabc5' ;;     loong64) natsArch='loong64'; sha256='562e6738d8271a3f389042206c9d7c8a1b7f013a375300c06d59ab8acb188341' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Wed, 16 Dec 2026 02:17:27 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Wed, 16 Dec 2026 02:17:27 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Wed, 16 Dec 2026 02:17:27 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 02:17:27 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:17:27 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:1e82f38c7010c64cedf5e9035ebf9cb0d2a8636a840a1a5b8eb1d4ccbab3bbb4`  
		Last Modified: Wed, 16 Dec 2026 01:26:04 GMT  
		Size: 3.3 MB (3286528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:38d034e4cfebec645e319e18efd18ded93703cc632370efea88c8df03283de66`  
		Last Modified: Wed, 16 Dec 2026 02:17:32 GMT  
		Size: 7.7 MB (7734094 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b68cb87ace3dcd63179297fabce9e212c456f4af0f5c5247b015f82c5c6ae143`  
		Last Modified: Wed, 16 Dec 2026 02:17:31 GMT  
		Size: 561.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:62db2c061f6e53208ea6cc3f4f956b03cee35f3fad2a830125f488ee74f5a566`  
		Last Modified: Wed, 16 Dec 2026 02:17:31 GMT  
		Size: 408.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2-alpine3.25` - unknown; unknown

```console
$ docker pull nats@sha256:5585479ee779cb4c9acb3875a4e646a7f206b33e7ccf3cc96f6cfe79e9f67bbe
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.5 KB (15516 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:85e1a82310ae7e9d68c9dbdc6a054742c7732d20c8cff55e1a63d7cbb96a0740`

```dockerfile
```

-	Layers:
	-	`sha256:686151d58aaacd4651a964bc78f833ea6e258e36abee10829db752896d2e8a23`  
		Last Modified: Wed, 16 Dec 2026 02:17:32 GMT  
		Size: 15.5 KB (15516 bytes)  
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
$ docker pull nats@sha256:fe0abce73cfa53bcdeb792112c758e2a9be6425b6a3db2ccf58a4b202e5c35d6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.2 MB (11203189 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ac1a18f785cd5c159d4852fa82a47be01c4e077c7b333ac26b9210cbce48fafe`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["nats-server","--config","\/etc\/nats\/nats-server.conf"]`

```dockerfile
# Wed, 16 Dec 2026 01:26:28 GMT
ADD alpine-minirootfs-3.25.1-ppc64le.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:26:28 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:31:36 GMT
ENV NATS_SERVER=2.15.4
# Wed, 16 Dec 2026 02:31:36 GMT
LABEL org.opencontainers.image.title=NATS Server org.opencontainers.image.description=NATS is an open-source, high-performance, cloud native messaging system. org.opencontainers.image.url=https://nats.io org.opencontainers.image.documentation=https://docs.nats.io org.opencontainers.image.source=https://github.com/nats-io/nats-docker org.opencontainers.image.vendor=NATS.io org.opencontainers.image.licenses=Apache-2.0 org.opencontainers.image.version=2.15.4
# Wed, 16 Dec 2026 02:31:36 GMT
RUN set -eux;     apkArch="$(apk --print-arch)";     case "$apkArch" in     aarch64) natsArch='arm64'; sha256='8ce448e40add804c5ed7be3fffe6d0e821d62afe4206c3241dad5c1266434d93' ;;     armhf) natsArch='arm6'; sha256='c3b8d24c07c9d359dc7abd457a373d5293f6e538fb3c09f52010304f98e995d0' ;;     armv7) natsArch='arm7'; sha256='7994e06dd65e9afc2b98fcd716585873c06eff5e019c0934edd9e393ec455110' ;;     x86_64) natsArch='amd64'; sha256='f18e89a0646174fef4eae3ba9f6e8bec96f277657f089f1c2e6b51d3f37b9d85' ;;     x86) natsArch='386'; sha256='c087aef973aa7a694801dc6e40eac52e287e2d9ed91c03fe8e3a698ec85fc0c8' ;;     s390x) natsArch='s390x'; sha256='a167dfa2edf79278f30a05e9d37c4fbb9f3b42ca0489b577a74689cef6ef2f2e' ;;     ppc64le) natsArch='ppc64le'; sha256='23bedda072781833e9ae83d0a2c1d3b1a906ec856c746b036bcc4f49957aabc5' ;;     loong64) natsArch='loong64'; sha256='562e6738d8271a3f389042206c9d7c8a1b7f013a375300c06d59ab8acb188341' ;;     *) echo >&2 "error: $apkArch is not supported!"; exit 1 ;;     esac;         wget -O nats-server.tar.gz "https://github.com/nats-io/nats-server/releases/download/v${NATS_SERVER}/nats-server-v${NATS_SERVER}-linux-${natsArch}.tar.gz";     echo "${sha256} *nats-server.tar.gz" | sha256sum -c -;         apk add --no-cache ca-certificates tzdata;         tar -xf nats-server.tar.gz;     rm nats-server.tar.gz;     mv "nats-server-v${NATS_SERVER}-linux-${natsArch}/nats-server" /usr/local/bin;     rm -rf "nats-server-v${NATS_SERVER}-linux-${natsArch}"; # buildkit
# Wed, 16 Dec 2026 02:31:36 GMT
COPY nats-server.conf /etc/nats/nats-server.conf # buildkit
# Wed, 16 Dec 2026 02:31:37 GMT
COPY docker-entrypoint.sh /usr/local/bin # buildkit
# Wed, 16 Dec 2026 02:31:37 GMT
EXPOSE map[4222/tcp:{} 6222/tcp:{} 8222/tcp:{}]
# Wed, 16 Dec 2026 02:31:37 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:31:37 GMT
CMD ["nats-server" "--config" "/etc/nats/nats-server.conf"]
```

-	Layers:
	-	`sha256:7d45215827e4f54f84a7b15819e1a0c24cf6f91b8a64460e75da22a804d96ed4`  
		Last Modified: Wed, 16 Dec 2026 01:26:47 GMT  
		Size: 3.8 MB (3838581 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:84087cf37433eaf93bf54bd60941ec5be269e0326a123cc2122b2cecf20bcc59`  
		Last Modified: Wed, 16 Dec 2026 02:31:44 GMT  
		Size: 7.4 MB (7363642 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:46e9f07e178247d12339f3019f6b34d486e0f943701c5bcf85f6d98f7a272f09`  
		Last Modified: Wed, 16 Dec 2026 02:31:44 GMT  
		Size: 559.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3b607c49c8c093f36831ddd2488b7c902d46e38831c455d3f2291443f62a0232`  
		Last Modified: Wed, 16 Dec 2026 02:31:44 GMT  
		Size: 407.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `nats:2-alpine3.25` - unknown; unknown

```console
$ docker pull nats@sha256:ee9ce2825d2c131891f75e20405727bc37c59ec2136e3ba593f6f02f3c039bce
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **15.5 KB (15472 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4ea4b991b684205bb2dcea2dbd3db7150b256027fbdb7ac52b21fc96fa253c77`

```dockerfile
```

-	Layers:
	-	`sha256:4a9c35e8c2e874b11eaf023f0186eea0b5b41e06528224e16ebc94cba93a7f48`  
		Last Modified: Wed, 16 Dec 2026 02:31:44 GMT  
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
