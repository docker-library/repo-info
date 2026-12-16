<!-- THIS FILE IS GENERATED VIA './update-remote.sh' -->

# Tags of `clickhouse`

-	[`clickhouse:26.10`](#clickhouse2610)
-	[`clickhouse:26.10-jammy`](#clickhouse2610-jammy)
-	[`clickhouse:26.10.27`](#clickhouse261027)
-	[`clickhouse:26.10.27-jammy`](#clickhouse261027-jammy)
-	[`clickhouse:26.10.27.16`](#clickhouse26102716)
-	[`clickhouse:26.10.27.16-jammy`](#clickhouse26102716-jammy)
-	[`clickhouse:26.11`](#clickhouse2611)
-	[`clickhouse:26.11-jammy`](#clickhouse2611-jammy)
-	[`clickhouse:26.11.16`](#clickhouse261116)
-	[`clickhouse:26.11.16-jammy`](#clickhouse261116-jammy)
-	[`clickhouse:26.11.16.15`](#clickhouse26111615)
-	[`clickhouse:26.11.16.15-jammy`](#clickhouse26111615-jammy)
-	[`clickhouse:26.3`](#clickhouse263)
-	[`clickhouse:26.3-jammy`](#clickhouse263-jammy)
-	[`clickhouse:26.3.77`](#clickhouse26377)
-	[`clickhouse:26.3.77-jammy`](#clickhouse26377-jammy)
-	[`clickhouse:26.3.77.6`](#clickhouse263776)
-	[`clickhouse:26.3.77.6-jammy`](#clickhouse263776-jammy)
-	[`clickhouse:26.8`](#clickhouse268)
-	[`clickhouse:26.8-jammy`](#clickhouse268-jammy)
-	[`clickhouse:26.8.61`](#clickhouse26861)
-	[`clickhouse:26.8.61-jammy`](#clickhouse26861-jammy)
-	[`clickhouse:26.8.61.11`](#clickhouse2686111)
-	[`clickhouse:26.8.61.11-jammy`](#clickhouse2686111-jammy)
-	[`clickhouse:26.9`](#clickhouse269)
-	[`clickhouse:26.9-jammy`](#clickhouse269-jammy)
-	[`clickhouse:26.9.52`](#clickhouse26952)
-	[`clickhouse:26.9.52-jammy`](#clickhouse26952-jammy)
-	[`clickhouse:26.9.52.10`](#clickhouse2695210)
-	[`clickhouse:26.9.52.10-jammy`](#clickhouse2695210-jammy)
-	[`clickhouse:jammy`](#clickhousejammy)
-	[`clickhouse:latest`](#clickhouselatest)
-	[`clickhouse:lts`](#clickhouselts)
-	[`clickhouse:lts-jammy`](#clickhouselts-jammy)

## `clickhouse:26.10`

```console
$ docker pull clickhouse@sha256:6a2cccce7fbc63a8add361e74afffac65c7f194f5a9cdfbc55498a79251c5ea4
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `clickhouse:26.10` - linux; amd64

```console
$ docker pull clickhouse@sha256:02b65eb926c3c04613a1c0a5a8dbd39655acec1b96e341f3f80b6ae87920a0fe
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **309.1 MB (309086789 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d8ebfd33f6d39543315df05c53c57abaae7314ad156e476dabba9218d441fcbe`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Mon, 14 Dec 2026 20:14:08 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:14:08 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:14:08 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:14:13 GMT
ADD file:ce53e00103d03b64ec318929664474576ed41d42faedfc5e39176cabf8dedb07 in / 
# Mon, 14 Dec 2026 20:14:13 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:25:18 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Wed, 16 Dec 2026 02:25:18 GMT
ARG apt_archive=http://archive.ubuntu.com
# Wed, 16 Dec 2026 02:25:18 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Wed, 16 Dec 2026 02:25:18 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Wed, 16 Dec 2026 02:25:18 GMT
ARG REPO_CHANNEL=stable
# Wed, 16 Dec 2026 02:25:18 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Wed, 16 Dec 2026 02:25:18 GMT
ARG VERSION=26.10.27.16
# Wed, 16 Dec 2026 02:25:18 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Wed, 16 Dec 2026 02:25:55 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.27.16 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update --error-on=any     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:25:55 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.27.16 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:25:56 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.27.16 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Wed, 16 Dec 2026 02:25:56 GMT
ENV LANG=en_US.UTF-8
# Wed, 16 Dec 2026 02:25:56 GMT
ENV TZ=UTC
# Wed, 16 Dec 2026 02:25:56 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.27.16 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 02:25:56 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Wed, 16 Dec 2026 02:25:56 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:25:56 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Wed, 16 Dec 2026 02:25:56 GMT
VOLUME [/var/lib/clickhouse]
# Wed, 16 Dec 2026 02:25:56 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Wed, 16 Dec 2026 02:25:56 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:c9d5474fbbdf42c1b4618ae53b4ed8653f0d60cf1e3bc0f062290a0c717df00a`  
		Last Modified: Mon, 14 Dec 2026 21:35:32 GMT  
		Size: 29.9 MB (29877208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:19a30f80bc974a84411c80ae1238d2cb386b770dff33a4ec86c0cca573e8ebfc`  
		Last Modified: Wed, 16 Dec 2026 02:26:23 GMT  
		Size: 7.5 MB (7533313 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:919b4b7d7dcb365a21a51c983da40588ebba59cf7f6ed89fde6f28185af78fe9`  
		Last Modified: Wed, 16 Dec 2026 02:26:28 GMT  
		Size: 270.8 MB (270805951 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a8ff240a016ba509798409e8c82f013db54604e08a214cb1084336f8c8ebe148`  
		Last Modified: Wed, 16 Dec 2026 02:26:22 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8df749484eeb722501089573d44e1dc791375c4addc74578593c796dc8b10ec2`  
		Last Modified: Wed, 16 Dec 2026 02:26:23 GMT  
		Size: 865.8 KB (865752 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:da5bf2fcfe90da1bc67790cf186f39e7d460fcd54ed90b0f9fcf5cc4a1da74dd`  
		Last Modified: Wed, 16 Dec 2026 02:26:24 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4a5d5e36ebefcc4d258ae0de21cf780bb483dccab4f8a6205e7b5a0134479ff7`  
		Last Modified: Wed, 16 Dec 2026 02:26:24 GMT  
		Size: 362.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8e2536f71806b168a6559c627ace24035f48ecf4ce9851f94283537010ea578e`  
		Last Modified: Wed, 16 Dec 2026 02:26:24 GMT  
		Size: 3.9 KB (3902 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.10` - unknown; unknown

```console
$ docker pull clickhouse@sha256:4426136b8a74ebef115cc8e9f96e1144eeeeb0a3a9c49c0059ce51ad1a759161
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.2 KB (27206 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1756c43c3849762e851b90eaa4daaf5cac1f6228a1009a05c65d6ac9d90e2b49`

```dockerfile
```

-	Layers:
	-	`sha256:9348e37a84ea104c0356047e73aa7f327cb4637526abdd5e91859cadbff89297`  
		Last Modified: Wed, 16 Dec 2026 02:26:22 GMT  
		Size: 27.2 KB (27206 bytes)  
		MIME: application/vnd.in-toto+json

### `clickhouse:26.10` - linux; arm64 variant v8

```console
$ docker pull clickhouse@sha256:c2d326f750a939b3f8b8d704b54b2a8739d40e7b1f34473e4fe72cc1b7d55e3f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **283.2 MB (283151866 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:af720fca029e825efc74cf6872e0107b00e209a6cbfd0f95617a443b81a6b91a`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Mon, 14 Dec 2026 20:15:56 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:15:56 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:15:56 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:15:59 GMT
ADD file:99e6c8f4e8aecfe6da8f9637b2dae462ccb9c9596be91df01e01805e76a7057f in / 
# Mon, 14 Dec 2026 20:15:59 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:26:07 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Wed, 16 Dec 2026 02:26:07 GMT
ARG apt_archive=http://archive.ubuntu.com
# Wed, 16 Dec 2026 02:26:07 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Wed, 16 Dec 2026 02:26:07 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Wed, 16 Dec 2026 02:26:07 GMT
ARG REPO_CHANNEL=stable
# Wed, 16 Dec 2026 02:26:07 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Wed, 16 Dec 2026 02:26:07 GMT
ARG VERSION=26.10.27.16
# Wed, 16 Dec 2026 02:26:07 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Wed, 16 Dec 2026 02:26:45 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.27.16 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update --error-on=any     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:26:46 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.27.16 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:26:47 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.27.16 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Wed, 16 Dec 2026 02:26:47 GMT
ENV LANG=en_US.UTF-8
# Wed, 16 Dec 2026 02:26:47 GMT
ENV TZ=UTC
# Wed, 16 Dec 2026 02:26:47 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.27.16 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 02:26:47 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Wed, 16 Dec 2026 02:26:47 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:26:47 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Wed, 16 Dec 2026 02:26:47 GMT
VOLUME [/var/lib/clickhouse]
# Wed, 16 Dec 2026 02:26:47 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Wed, 16 Dec 2026 02:26:47 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:1d0ec1f7c4a7b50234a6cedf102270d045d296c725dcb79cb445006d136a81a1`  
		Last Modified: Mon, 14 Dec 2026 21:35:39 GMT  
		Size: 27.8 MB (27810367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9cab8c54e115c7d9e4e82b825953fecf17130b6ffd34761dc8f423f42819f3e5`  
		Last Modified: Wed, 16 Dec 2026 02:27:13 GMT  
		Size: 7.5 MB (7515543 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d6e10c1c89f871d1fcf7ef97c78c1801666428eca5d563cf259b13f0c5f689ed`  
		Last Modified: Wed, 16 Dec 2026 02:27:18 GMT  
		Size: 247.0 MB (246955640 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ef0d29fc1895e7251fbddd4f07f32a6470037424e07181eb2199d5925b859ecd`  
		Last Modified: Wed, 16 Dec 2026 02:27:12 GMT  
		Size: 183.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:08633e41220e4eda47ed1a7b60dee088c0b19824f88022aafdfae923c9838287`  
		Last Modified: Wed, 16 Dec 2026 02:27:12 GMT  
		Size: 865.8 KB (865752 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:941f4195a4b5a04a30f5300b0a730e4c01e658096161a15efa9f7568dd9a9c68`  
		Last Modified: Wed, 16 Dec 2026 02:27:13 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0972fa5e6e59bdbc2bf0c19efd9147313968dc7756c7a56f336aa200b533c2b0`  
		Last Modified: Wed, 16 Dec 2026 02:27:14 GMT  
		Size: 363.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:db86ec2ffe46d717ae945f5e81848d6af3d4ce59ef7cd2819bfdb3360e5138b2`  
		Last Modified: Wed, 16 Dec 2026 02:27:14 GMT  
		Size: 3.9 KB (3902 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.10` - unknown; unknown

```console
$ docker pull clickhouse@sha256:1c273d7ec8e12c74d039e8b9cd5bc28c9ac56b0722c9f3936cb82355df579122
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.4 KB (27394 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:422323f99d53839c0237785701ccbae5df72e1ed2475353ab47fc232c9bd1b4b`

```dockerfile
```

-	Layers:
	-	`sha256:e1797c601fd93c1c8eede0645e7494ef5aefb94505853196f829bc127ba0bb38`  
		Last Modified: Wed, 16 Dec 2026 02:27:12 GMT  
		Size: 27.4 KB (27394 bytes)  
		MIME: application/vnd.in-toto+json

## `clickhouse:26.10-jammy`

```console
$ docker pull clickhouse@sha256:6a2cccce7fbc63a8add361e74afffac65c7f194f5a9cdfbc55498a79251c5ea4
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `clickhouse:26.10-jammy` - linux; amd64

```console
$ docker pull clickhouse@sha256:02b65eb926c3c04613a1c0a5a8dbd39655acec1b96e341f3f80b6ae87920a0fe
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **309.1 MB (309086789 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d8ebfd33f6d39543315df05c53c57abaae7314ad156e476dabba9218d441fcbe`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Mon, 14 Dec 2026 20:14:08 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:14:08 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:14:08 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:14:13 GMT
ADD file:ce53e00103d03b64ec318929664474576ed41d42faedfc5e39176cabf8dedb07 in / 
# Mon, 14 Dec 2026 20:14:13 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:25:18 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Wed, 16 Dec 2026 02:25:18 GMT
ARG apt_archive=http://archive.ubuntu.com
# Wed, 16 Dec 2026 02:25:18 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Wed, 16 Dec 2026 02:25:18 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Wed, 16 Dec 2026 02:25:18 GMT
ARG REPO_CHANNEL=stable
# Wed, 16 Dec 2026 02:25:18 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Wed, 16 Dec 2026 02:25:18 GMT
ARG VERSION=26.10.27.16
# Wed, 16 Dec 2026 02:25:18 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Wed, 16 Dec 2026 02:25:55 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.27.16 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update --error-on=any     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:25:55 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.27.16 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:25:56 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.27.16 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Wed, 16 Dec 2026 02:25:56 GMT
ENV LANG=en_US.UTF-8
# Wed, 16 Dec 2026 02:25:56 GMT
ENV TZ=UTC
# Wed, 16 Dec 2026 02:25:56 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.27.16 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 02:25:56 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Wed, 16 Dec 2026 02:25:56 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:25:56 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Wed, 16 Dec 2026 02:25:56 GMT
VOLUME [/var/lib/clickhouse]
# Wed, 16 Dec 2026 02:25:56 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Wed, 16 Dec 2026 02:25:56 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:c9d5474fbbdf42c1b4618ae53b4ed8653f0d60cf1e3bc0f062290a0c717df00a`  
		Last Modified: Mon, 14 Dec 2026 21:35:32 GMT  
		Size: 29.9 MB (29877208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:19a30f80bc974a84411c80ae1238d2cb386b770dff33a4ec86c0cca573e8ebfc`  
		Last Modified: Wed, 16 Dec 2026 02:26:23 GMT  
		Size: 7.5 MB (7533313 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:919b4b7d7dcb365a21a51c983da40588ebba59cf7f6ed89fde6f28185af78fe9`  
		Last Modified: Wed, 16 Dec 2026 02:26:28 GMT  
		Size: 270.8 MB (270805951 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a8ff240a016ba509798409e8c82f013db54604e08a214cb1084336f8c8ebe148`  
		Last Modified: Wed, 16 Dec 2026 02:26:22 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8df749484eeb722501089573d44e1dc791375c4addc74578593c796dc8b10ec2`  
		Last Modified: Wed, 16 Dec 2026 02:26:23 GMT  
		Size: 865.8 KB (865752 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:da5bf2fcfe90da1bc67790cf186f39e7d460fcd54ed90b0f9fcf5cc4a1da74dd`  
		Last Modified: Wed, 16 Dec 2026 02:26:24 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4a5d5e36ebefcc4d258ae0de21cf780bb483dccab4f8a6205e7b5a0134479ff7`  
		Last Modified: Wed, 16 Dec 2026 02:26:24 GMT  
		Size: 362.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8e2536f71806b168a6559c627ace24035f48ecf4ce9851f94283537010ea578e`  
		Last Modified: Wed, 16 Dec 2026 02:26:24 GMT  
		Size: 3.9 KB (3902 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.10-jammy` - unknown; unknown

```console
$ docker pull clickhouse@sha256:4426136b8a74ebef115cc8e9f96e1144eeeeb0a3a9c49c0059ce51ad1a759161
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.2 KB (27206 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1756c43c3849762e851b90eaa4daaf5cac1f6228a1009a05c65d6ac9d90e2b49`

```dockerfile
```

-	Layers:
	-	`sha256:9348e37a84ea104c0356047e73aa7f327cb4637526abdd5e91859cadbff89297`  
		Last Modified: Wed, 16 Dec 2026 02:26:22 GMT  
		Size: 27.2 KB (27206 bytes)  
		MIME: application/vnd.in-toto+json

### `clickhouse:26.10-jammy` - linux; arm64 variant v8

```console
$ docker pull clickhouse@sha256:c2d326f750a939b3f8b8d704b54b2a8739d40e7b1f34473e4fe72cc1b7d55e3f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **283.2 MB (283151866 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:af720fca029e825efc74cf6872e0107b00e209a6cbfd0f95617a443b81a6b91a`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Mon, 14 Dec 2026 20:15:56 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:15:56 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:15:56 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:15:59 GMT
ADD file:99e6c8f4e8aecfe6da8f9637b2dae462ccb9c9596be91df01e01805e76a7057f in / 
# Mon, 14 Dec 2026 20:15:59 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:26:07 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Wed, 16 Dec 2026 02:26:07 GMT
ARG apt_archive=http://archive.ubuntu.com
# Wed, 16 Dec 2026 02:26:07 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Wed, 16 Dec 2026 02:26:07 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Wed, 16 Dec 2026 02:26:07 GMT
ARG REPO_CHANNEL=stable
# Wed, 16 Dec 2026 02:26:07 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Wed, 16 Dec 2026 02:26:07 GMT
ARG VERSION=26.10.27.16
# Wed, 16 Dec 2026 02:26:07 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Wed, 16 Dec 2026 02:26:45 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.27.16 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update --error-on=any     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:26:46 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.27.16 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:26:47 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.27.16 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Wed, 16 Dec 2026 02:26:47 GMT
ENV LANG=en_US.UTF-8
# Wed, 16 Dec 2026 02:26:47 GMT
ENV TZ=UTC
# Wed, 16 Dec 2026 02:26:47 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.27.16 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 02:26:47 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Wed, 16 Dec 2026 02:26:47 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:26:47 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Wed, 16 Dec 2026 02:26:47 GMT
VOLUME [/var/lib/clickhouse]
# Wed, 16 Dec 2026 02:26:47 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Wed, 16 Dec 2026 02:26:47 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:1d0ec1f7c4a7b50234a6cedf102270d045d296c725dcb79cb445006d136a81a1`  
		Last Modified: Mon, 14 Dec 2026 21:35:39 GMT  
		Size: 27.8 MB (27810367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9cab8c54e115c7d9e4e82b825953fecf17130b6ffd34761dc8f423f42819f3e5`  
		Last Modified: Wed, 16 Dec 2026 02:27:13 GMT  
		Size: 7.5 MB (7515543 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d6e10c1c89f871d1fcf7ef97c78c1801666428eca5d563cf259b13f0c5f689ed`  
		Last Modified: Wed, 16 Dec 2026 02:27:18 GMT  
		Size: 247.0 MB (246955640 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ef0d29fc1895e7251fbddd4f07f32a6470037424e07181eb2199d5925b859ecd`  
		Last Modified: Wed, 16 Dec 2026 02:27:12 GMT  
		Size: 183.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:08633e41220e4eda47ed1a7b60dee088c0b19824f88022aafdfae923c9838287`  
		Last Modified: Wed, 16 Dec 2026 02:27:12 GMT  
		Size: 865.8 KB (865752 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:941f4195a4b5a04a30f5300b0a730e4c01e658096161a15efa9f7568dd9a9c68`  
		Last Modified: Wed, 16 Dec 2026 02:27:13 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0972fa5e6e59bdbc2bf0c19efd9147313968dc7756c7a56f336aa200b533c2b0`  
		Last Modified: Wed, 16 Dec 2026 02:27:14 GMT  
		Size: 363.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:db86ec2ffe46d717ae945f5e81848d6af3d4ce59ef7cd2819bfdb3360e5138b2`  
		Last Modified: Wed, 16 Dec 2026 02:27:14 GMT  
		Size: 3.9 KB (3902 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.10-jammy` - unknown; unknown

```console
$ docker pull clickhouse@sha256:1c273d7ec8e12c74d039e8b9cd5bc28c9ac56b0722c9f3936cb82355df579122
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.4 KB (27394 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:422323f99d53839c0237785701ccbae5df72e1ed2475353ab47fc232c9bd1b4b`

```dockerfile
```

-	Layers:
	-	`sha256:e1797c601fd93c1c8eede0645e7494ef5aefb94505853196f829bc127ba0bb38`  
		Last Modified: Wed, 16 Dec 2026 02:27:12 GMT  
		Size: 27.4 KB (27394 bytes)  
		MIME: application/vnd.in-toto+json

## `clickhouse:26.10.27`

```console
$ docker pull clickhouse@sha256:6a2cccce7fbc63a8add361e74afffac65c7f194f5a9cdfbc55498a79251c5ea4
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `clickhouse:26.10.27` - linux; amd64

```console
$ docker pull clickhouse@sha256:02b65eb926c3c04613a1c0a5a8dbd39655acec1b96e341f3f80b6ae87920a0fe
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **309.1 MB (309086789 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d8ebfd33f6d39543315df05c53c57abaae7314ad156e476dabba9218d441fcbe`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Mon, 14 Dec 2026 20:14:08 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:14:08 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:14:08 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:14:13 GMT
ADD file:ce53e00103d03b64ec318929664474576ed41d42faedfc5e39176cabf8dedb07 in / 
# Mon, 14 Dec 2026 20:14:13 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:25:18 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Wed, 16 Dec 2026 02:25:18 GMT
ARG apt_archive=http://archive.ubuntu.com
# Wed, 16 Dec 2026 02:25:18 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Wed, 16 Dec 2026 02:25:18 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Wed, 16 Dec 2026 02:25:18 GMT
ARG REPO_CHANNEL=stable
# Wed, 16 Dec 2026 02:25:18 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Wed, 16 Dec 2026 02:25:18 GMT
ARG VERSION=26.10.27.16
# Wed, 16 Dec 2026 02:25:18 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Wed, 16 Dec 2026 02:25:55 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.27.16 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update --error-on=any     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:25:55 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.27.16 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:25:56 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.27.16 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Wed, 16 Dec 2026 02:25:56 GMT
ENV LANG=en_US.UTF-8
# Wed, 16 Dec 2026 02:25:56 GMT
ENV TZ=UTC
# Wed, 16 Dec 2026 02:25:56 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.27.16 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 02:25:56 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Wed, 16 Dec 2026 02:25:56 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:25:56 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Wed, 16 Dec 2026 02:25:56 GMT
VOLUME [/var/lib/clickhouse]
# Wed, 16 Dec 2026 02:25:56 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Wed, 16 Dec 2026 02:25:56 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:c9d5474fbbdf42c1b4618ae53b4ed8653f0d60cf1e3bc0f062290a0c717df00a`  
		Last Modified: Mon, 14 Dec 2026 21:35:32 GMT  
		Size: 29.9 MB (29877208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:19a30f80bc974a84411c80ae1238d2cb386b770dff33a4ec86c0cca573e8ebfc`  
		Last Modified: Wed, 16 Dec 2026 02:26:23 GMT  
		Size: 7.5 MB (7533313 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:919b4b7d7dcb365a21a51c983da40588ebba59cf7f6ed89fde6f28185af78fe9`  
		Last Modified: Wed, 16 Dec 2026 02:26:28 GMT  
		Size: 270.8 MB (270805951 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a8ff240a016ba509798409e8c82f013db54604e08a214cb1084336f8c8ebe148`  
		Last Modified: Wed, 16 Dec 2026 02:26:22 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8df749484eeb722501089573d44e1dc791375c4addc74578593c796dc8b10ec2`  
		Last Modified: Wed, 16 Dec 2026 02:26:23 GMT  
		Size: 865.8 KB (865752 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:da5bf2fcfe90da1bc67790cf186f39e7d460fcd54ed90b0f9fcf5cc4a1da74dd`  
		Last Modified: Wed, 16 Dec 2026 02:26:24 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4a5d5e36ebefcc4d258ae0de21cf780bb483dccab4f8a6205e7b5a0134479ff7`  
		Last Modified: Wed, 16 Dec 2026 02:26:24 GMT  
		Size: 362.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8e2536f71806b168a6559c627ace24035f48ecf4ce9851f94283537010ea578e`  
		Last Modified: Wed, 16 Dec 2026 02:26:24 GMT  
		Size: 3.9 KB (3902 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.10.27` - unknown; unknown

```console
$ docker pull clickhouse@sha256:4426136b8a74ebef115cc8e9f96e1144eeeeb0a3a9c49c0059ce51ad1a759161
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.2 KB (27206 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1756c43c3849762e851b90eaa4daaf5cac1f6228a1009a05c65d6ac9d90e2b49`

```dockerfile
```

-	Layers:
	-	`sha256:9348e37a84ea104c0356047e73aa7f327cb4637526abdd5e91859cadbff89297`  
		Last Modified: Wed, 16 Dec 2026 02:26:22 GMT  
		Size: 27.2 KB (27206 bytes)  
		MIME: application/vnd.in-toto+json

### `clickhouse:26.10.27` - linux; arm64 variant v8

```console
$ docker pull clickhouse@sha256:c2d326f750a939b3f8b8d704b54b2a8739d40e7b1f34473e4fe72cc1b7d55e3f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **283.2 MB (283151866 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:af720fca029e825efc74cf6872e0107b00e209a6cbfd0f95617a443b81a6b91a`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Mon, 14 Dec 2026 20:15:56 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:15:56 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:15:56 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:15:59 GMT
ADD file:99e6c8f4e8aecfe6da8f9637b2dae462ccb9c9596be91df01e01805e76a7057f in / 
# Mon, 14 Dec 2026 20:15:59 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:26:07 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Wed, 16 Dec 2026 02:26:07 GMT
ARG apt_archive=http://archive.ubuntu.com
# Wed, 16 Dec 2026 02:26:07 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Wed, 16 Dec 2026 02:26:07 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Wed, 16 Dec 2026 02:26:07 GMT
ARG REPO_CHANNEL=stable
# Wed, 16 Dec 2026 02:26:07 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Wed, 16 Dec 2026 02:26:07 GMT
ARG VERSION=26.10.27.16
# Wed, 16 Dec 2026 02:26:07 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Wed, 16 Dec 2026 02:26:45 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.27.16 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update --error-on=any     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:26:46 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.27.16 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:26:47 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.27.16 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Wed, 16 Dec 2026 02:26:47 GMT
ENV LANG=en_US.UTF-8
# Wed, 16 Dec 2026 02:26:47 GMT
ENV TZ=UTC
# Wed, 16 Dec 2026 02:26:47 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.27.16 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 02:26:47 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Wed, 16 Dec 2026 02:26:47 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:26:47 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Wed, 16 Dec 2026 02:26:47 GMT
VOLUME [/var/lib/clickhouse]
# Wed, 16 Dec 2026 02:26:47 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Wed, 16 Dec 2026 02:26:47 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:1d0ec1f7c4a7b50234a6cedf102270d045d296c725dcb79cb445006d136a81a1`  
		Last Modified: Mon, 14 Dec 2026 21:35:39 GMT  
		Size: 27.8 MB (27810367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9cab8c54e115c7d9e4e82b825953fecf17130b6ffd34761dc8f423f42819f3e5`  
		Last Modified: Wed, 16 Dec 2026 02:27:13 GMT  
		Size: 7.5 MB (7515543 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d6e10c1c89f871d1fcf7ef97c78c1801666428eca5d563cf259b13f0c5f689ed`  
		Last Modified: Wed, 16 Dec 2026 02:27:18 GMT  
		Size: 247.0 MB (246955640 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ef0d29fc1895e7251fbddd4f07f32a6470037424e07181eb2199d5925b859ecd`  
		Last Modified: Wed, 16 Dec 2026 02:27:12 GMT  
		Size: 183.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:08633e41220e4eda47ed1a7b60dee088c0b19824f88022aafdfae923c9838287`  
		Last Modified: Wed, 16 Dec 2026 02:27:12 GMT  
		Size: 865.8 KB (865752 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:941f4195a4b5a04a30f5300b0a730e4c01e658096161a15efa9f7568dd9a9c68`  
		Last Modified: Wed, 16 Dec 2026 02:27:13 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0972fa5e6e59bdbc2bf0c19efd9147313968dc7756c7a56f336aa200b533c2b0`  
		Last Modified: Wed, 16 Dec 2026 02:27:14 GMT  
		Size: 363.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:db86ec2ffe46d717ae945f5e81848d6af3d4ce59ef7cd2819bfdb3360e5138b2`  
		Last Modified: Wed, 16 Dec 2026 02:27:14 GMT  
		Size: 3.9 KB (3902 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.10.27` - unknown; unknown

```console
$ docker pull clickhouse@sha256:1c273d7ec8e12c74d039e8b9cd5bc28c9ac56b0722c9f3936cb82355df579122
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.4 KB (27394 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:422323f99d53839c0237785701ccbae5df72e1ed2475353ab47fc232c9bd1b4b`

```dockerfile
```

-	Layers:
	-	`sha256:e1797c601fd93c1c8eede0645e7494ef5aefb94505853196f829bc127ba0bb38`  
		Last Modified: Wed, 16 Dec 2026 02:27:12 GMT  
		Size: 27.4 KB (27394 bytes)  
		MIME: application/vnd.in-toto+json

## `clickhouse:26.10.27-jammy`

```console
$ docker pull clickhouse@sha256:6a2cccce7fbc63a8add361e74afffac65c7f194f5a9cdfbc55498a79251c5ea4
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `clickhouse:26.10.27-jammy` - linux; amd64

```console
$ docker pull clickhouse@sha256:02b65eb926c3c04613a1c0a5a8dbd39655acec1b96e341f3f80b6ae87920a0fe
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **309.1 MB (309086789 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d8ebfd33f6d39543315df05c53c57abaae7314ad156e476dabba9218d441fcbe`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Mon, 14 Dec 2026 20:14:08 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:14:08 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:14:08 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:14:13 GMT
ADD file:ce53e00103d03b64ec318929664474576ed41d42faedfc5e39176cabf8dedb07 in / 
# Mon, 14 Dec 2026 20:14:13 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:25:18 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Wed, 16 Dec 2026 02:25:18 GMT
ARG apt_archive=http://archive.ubuntu.com
# Wed, 16 Dec 2026 02:25:18 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Wed, 16 Dec 2026 02:25:18 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Wed, 16 Dec 2026 02:25:18 GMT
ARG REPO_CHANNEL=stable
# Wed, 16 Dec 2026 02:25:18 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Wed, 16 Dec 2026 02:25:18 GMT
ARG VERSION=26.10.27.16
# Wed, 16 Dec 2026 02:25:18 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Wed, 16 Dec 2026 02:25:55 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.27.16 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update --error-on=any     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:25:55 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.27.16 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:25:56 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.27.16 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Wed, 16 Dec 2026 02:25:56 GMT
ENV LANG=en_US.UTF-8
# Wed, 16 Dec 2026 02:25:56 GMT
ENV TZ=UTC
# Wed, 16 Dec 2026 02:25:56 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.27.16 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 02:25:56 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Wed, 16 Dec 2026 02:25:56 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:25:56 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Wed, 16 Dec 2026 02:25:56 GMT
VOLUME [/var/lib/clickhouse]
# Wed, 16 Dec 2026 02:25:56 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Wed, 16 Dec 2026 02:25:56 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:c9d5474fbbdf42c1b4618ae53b4ed8653f0d60cf1e3bc0f062290a0c717df00a`  
		Last Modified: Mon, 14 Dec 2026 21:35:32 GMT  
		Size: 29.9 MB (29877208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:19a30f80bc974a84411c80ae1238d2cb386b770dff33a4ec86c0cca573e8ebfc`  
		Last Modified: Wed, 16 Dec 2026 02:26:23 GMT  
		Size: 7.5 MB (7533313 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:919b4b7d7dcb365a21a51c983da40588ebba59cf7f6ed89fde6f28185af78fe9`  
		Last Modified: Wed, 16 Dec 2026 02:26:28 GMT  
		Size: 270.8 MB (270805951 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a8ff240a016ba509798409e8c82f013db54604e08a214cb1084336f8c8ebe148`  
		Last Modified: Wed, 16 Dec 2026 02:26:22 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8df749484eeb722501089573d44e1dc791375c4addc74578593c796dc8b10ec2`  
		Last Modified: Wed, 16 Dec 2026 02:26:23 GMT  
		Size: 865.8 KB (865752 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:da5bf2fcfe90da1bc67790cf186f39e7d460fcd54ed90b0f9fcf5cc4a1da74dd`  
		Last Modified: Wed, 16 Dec 2026 02:26:24 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4a5d5e36ebefcc4d258ae0de21cf780bb483dccab4f8a6205e7b5a0134479ff7`  
		Last Modified: Wed, 16 Dec 2026 02:26:24 GMT  
		Size: 362.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8e2536f71806b168a6559c627ace24035f48ecf4ce9851f94283537010ea578e`  
		Last Modified: Wed, 16 Dec 2026 02:26:24 GMT  
		Size: 3.9 KB (3902 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.10.27-jammy` - unknown; unknown

```console
$ docker pull clickhouse@sha256:4426136b8a74ebef115cc8e9f96e1144eeeeb0a3a9c49c0059ce51ad1a759161
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.2 KB (27206 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1756c43c3849762e851b90eaa4daaf5cac1f6228a1009a05c65d6ac9d90e2b49`

```dockerfile
```

-	Layers:
	-	`sha256:9348e37a84ea104c0356047e73aa7f327cb4637526abdd5e91859cadbff89297`  
		Last Modified: Wed, 16 Dec 2026 02:26:22 GMT  
		Size: 27.2 KB (27206 bytes)  
		MIME: application/vnd.in-toto+json

### `clickhouse:26.10.27-jammy` - linux; arm64 variant v8

```console
$ docker pull clickhouse@sha256:c2d326f750a939b3f8b8d704b54b2a8739d40e7b1f34473e4fe72cc1b7d55e3f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **283.2 MB (283151866 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:af720fca029e825efc74cf6872e0107b00e209a6cbfd0f95617a443b81a6b91a`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Mon, 14 Dec 2026 20:15:56 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:15:56 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:15:56 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:15:59 GMT
ADD file:99e6c8f4e8aecfe6da8f9637b2dae462ccb9c9596be91df01e01805e76a7057f in / 
# Mon, 14 Dec 2026 20:15:59 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:26:07 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Wed, 16 Dec 2026 02:26:07 GMT
ARG apt_archive=http://archive.ubuntu.com
# Wed, 16 Dec 2026 02:26:07 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Wed, 16 Dec 2026 02:26:07 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Wed, 16 Dec 2026 02:26:07 GMT
ARG REPO_CHANNEL=stable
# Wed, 16 Dec 2026 02:26:07 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Wed, 16 Dec 2026 02:26:07 GMT
ARG VERSION=26.10.27.16
# Wed, 16 Dec 2026 02:26:07 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Wed, 16 Dec 2026 02:26:45 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.27.16 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update --error-on=any     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:26:46 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.27.16 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:26:47 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.27.16 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Wed, 16 Dec 2026 02:26:47 GMT
ENV LANG=en_US.UTF-8
# Wed, 16 Dec 2026 02:26:47 GMT
ENV TZ=UTC
# Wed, 16 Dec 2026 02:26:47 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.27.16 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 02:26:47 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Wed, 16 Dec 2026 02:26:47 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:26:47 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Wed, 16 Dec 2026 02:26:47 GMT
VOLUME [/var/lib/clickhouse]
# Wed, 16 Dec 2026 02:26:47 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Wed, 16 Dec 2026 02:26:47 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:1d0ec1f7c4a7b50234a6cedf102270d045d296c725dcb79cb445006d136a81a1`  
		Last Modified: Mon, 14 Dec 2026 21:35:39 GMT  
		Size: 27.8 MB (27810367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9cab8c54e115c7d9e4e82b825953fecf17130b6ffd34761dc8f423f42819f3e5`  
		Last Modified: Wed, 16 Dec 2026 02:27:13 GMT  
		Size: 7.5 MB (7515543 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d6e10c1c89f871d1fcf7ef97c78c1801666428eca5d563cf259b13f0c5f689ed`  
		Last Modified: Wed, 16 Dec 2026 02:27:18 GMT  
		Size: 247.0 MB (246955640 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ef0d29fc1895e7251fbddd4f07f32a6470037424e07181eb2199d5925b859ecd`  
		Last Modified: Wed, 16 Dec 2026 02:27:12 GMT  
		Size: 183.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:08633e41220e4eda47ed1a7b60dee088c0b19824f88022aafdfae923c9838287`  
		Last Modified: Wed, 16 Dec 2026 02:27:12 GMT  
		Size: 865.8 KB (865752 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:941f4195a4b5a04a30f5300b0a730e4c01e658096161a15efa9f7568dd9a9c68`  
		Last Modified: Wed, 16 Dec 2026 02:27:13 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0972fa5e6e59bdbc2bf0c19efd9147313968dc7756c7a56f336aa200b533c2b0`  
		Last Modified: Wed, 16 Dec 2026 02:27:14 GMT  
		Size: 363.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:db86ec2ffe46d717ae945f5e81848d6af3d4ce59ef7cd2819bfdb3360e5138b2`  
		Last Modified: Wed, 16 Dec 2026 02:27:14 GMT  
		Size: 3.9 KB (3902 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.10.27-jammy` - unknown; unknown

```console
$ docker pull clickhouse@sha256:1c273d7ec8e12c74d039e8b9cd5bc28c9ac56b0722c9f3936cb82355df579122
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.4 KB (27394 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:422323f99d53839c0237785701ccbae5df72e1ed2475353ab47fc232c9bd1b4b`

```dockerfile
```

-	Layers:
	-	`sha256:e1797c601fd93c1c8eede0645e7494ef5aefb94505853196f829bc127ba0bb38`  
		Last Modified: Wed, 16 Dec 2026 02:27:12 GMT  
		Size: 27.4 KB (27394 bytes)  
		MIME: application/vnd.in-toto+json

## `clickhouse:26.10.27.16`

```console
$ docker pull clickhouse@sha256:6a2cccce7fbc63a8add361e74afffac65c7f194f5a9cdfbc55498a79251c5ea4
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `clickhouse:26.10.27.16` - linux; amd64

```console
$ docker pull clickhouse@sha256:02b65eb926c3c04613a1c0a5a8dbd39655acec1b96e341f3f80b6ae87920a0fe
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **309.1 MB (309086789 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d8ebfd33f6d39543315df05c53c57abaae7314ad156e476dabba9218d441fcbe`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Mon, 14 Dec 2026 20:14:08 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:14:08 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:14:08 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:14:13 GMT
ADD file:ce53e00103d03b64ec318929664474576ed41d42faedfc5e39176cabf8dedb07 in / 
# Mon, 14 Dec 2026 20:14:13 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:25:18 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Wed, 16 Dec 2026 02:25:18 GMT
ARG apt_archive=http://archive.ubuntu.com
# Wed, 16 Dec 2026 02:25:18 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Wed, 16 Dec 2026 02:25:18 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Wed, 16 Dec 2026 02:25:18 GMT
ARG REPO_CHANNEL=stable
# Wed, 16 Dec 2026 02:25:18 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Wed, 16 Dec 2026 02:25:18 GMT
ARG VERSION=26.10.27.16
# Wed, 16 Dec 2026 02:25:18 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Wed, 16 Dec 2026 02:25:55 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.27.16 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update --error-on=any     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:25:55 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.27.16 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:25:56 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.27.16 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Wed, 16 Dec 2026 02:25:56 GMT
ENV LANG=en_US.UTF-8
# Wed, 16 Dec 2026 02:25:56 GMT
ENV TZ=UTC
# Wed, 16 Dec 2026 02:25:56 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.27.16 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 02:25:56 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Wed, 16 Dec 2026 02:25:56 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:25:56 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Wed, 16 Dec 2026 02:25:56 GMT
VOLUME [/var/lib/clickhouse]
# Wed, 16 Dec 2026 02:25:56 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Wed, 16 Dec 2026 02:25:56 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:c9d5474fbbdf42c1b4618ae53b4ed8653f0d60cf1e3bc0f062290a0c717df00a`  
		Last Modified: Mon, 14 Dec 2026 21:35:32 GMT  
		Size: 29.9 MB (29877208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:19a30f80bc974a84411c80ae1238d2cb386b770dff33a4ec86c0cca573e8ebfc`  
		Last Modified: Wed, 16 Dec 2026 02:26:23 GMT  
		Size: 7.5 MB (7533313 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:919b4b7d7dcb365a21a51c983da40588ebba59cf7f6ed89fde6f28185af78fe9`  
		Last Modified: Wed, 16 Dec 2026 02:26:28 GMT  
		Size: 270.8 MB (270805951 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a8ff240a016ba509798409e8c82f013db54604e08a214cb1084336f8c8ebe148`  
		Last Modified: Wed, 16 Dec 2026 02:26:22 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8df749484eeb722501089573d44e1dc791375c4addc74578593c796dc8b10ec2`  
		Last Modified: Wed, 16 Dec 2026 02:26:23 GMT  
		Size: 865.8 KB (865752 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:da5bf2fcfe90da1bc67790cf186f39e7d460fcd54ed90b0f9fcf5cc4a1da74dd`  
		Last Modified: Wed, 16 Dec 2026 02:26:24 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4a5d5e36ebefcc4d258ae0de21cf780bb483dccab4f8a6205e7b5a0134479ff7`  
		Last Modified: Wed, 16 Dec 2026 02:26:24 GMT  
		Size: 362.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8e2536f71806b168a6559c627ace24035f48ecf4ce9851f94283537010ea578e`  
		Last Modified: Wed, 16 Dec 2026 02:26:24 GMT  
		Size: 3.9 KB (3902 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.10.27.16` - unknown; unknown

```console
$ docker pull clickhouse@sha256:4426136b8a74ebef115cc8e9f96e1144eeeeb0a3a9c49c0059ce51ad1a759161
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.2 KB (27206 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1756c43c3849762e851b90eaa4daaf5cac1f6228a1009a05c65d6ac9d90e2b49`

```dockerfile
```

-	Layers:
	-	`sha256:9348e37a84ea104c0356047e73aa7f327cb4637526abdd5e91859cadbff89297`  
		Last Modified: Wed, 16 Dec 2026 02:26:22 GMT  
		Size: 27.2 KB (27206 bytes)  
		MIME: application/vnd.in-toto+json

### `clickhouse:26.10.27.16` - linux; arm64 variant v8

```console
$ docker pull clickhouse@sha256:c2d326f750a939b3f8b8d704b54b2a8739d40e7b1f34473e4fe72cc1b7d55e3f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **283.2 MB (283151866 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:af720fca029e825efc74cf6872e0107b00e209a6cbfd0f95617a443b81a6b91a`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Mon, 14 Dec 2026 20:15:56 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:15:56 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:15:56 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:15:59 GMT
ADD file:99e6c8f4e8aecfe6da8f9637b2dae462ccb9c9596be91df01e01805e76a7057f in / 
# Mon, 14 Dec 2026 20:15:59 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:26:07 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Wed, 16 Dec 2026 02:26:07 GMT
ARG apt_archive=http://archive.ubuntu.com
# Wed, 16 Dec 2026 02:26:07 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Wed, 16 Dec 2026 02:26:07 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Wed, 16 Dec 2026 02:26:07 GMT
ARG REPO_CHANNEL=stable
# Wed, 16 Dec 2026 02:26:07 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Wed, 16 Dec 2026 02:26:07 GMT
ARG VERSION=26.10.27.16
# Wed, 16 Dec 2026 02:26:07 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Wed, 16 Dec 2026 02:26:45 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.27.16 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update --error-on=any     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:26:46 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.27.16 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:26:47 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.27.16 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Wed, 16 Dec 2026 02:26:47 GMT
ENV LANG=en_US.UTF-8
# Wed, 16 Dec 2026 02:26:47 GMT
ENV TZ=UTC
# Wed, 16 Dec 2026 02:26:47 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.27.16 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 02:26:47 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Wed, 16 Dec 2026 02:26:47 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:26:47 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Wed, 16 Dec 2026 02:26:47 GMT
VOLUME [/var/lib/clickhouse]
# Wed, 16 Dec 2026 02:26:47 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Wed, 16 Dec 2026 02:26:47 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:1d0ec1f7c4a7b50234a6cedf102270d045d296c725dcb79cb445006d136a81a1`  
		Last Modified: Mon, 14 Dec 2026 21:35:39 GMT  
		Size: 27.8 MB (27810367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9cab8c54e115c7d9e4e82b825953fecf17130b6ffd34761dc8f423f42819f3e5`  
		Last Modified: Wed, 16 Dec 2026 02:27:13 GMT  
		Size: 7.5 MB (7515543 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d6e10c1c89f871d1fcf7ef97c78c1801666428eca5d563cf259b13f0c5f689ed`  
		Last Modified: Wed, 16 Dec 2026 02:27:18 GMT  
		Size: 247.0 MB (246955640 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ef0d29fc1895e7251fbddd4f07f32a6470037424e07181eb2199d5925b859ecd`  
		Last Modified: Wed, 16 Dec 2026 02:27:12 GMT  
		Size: 183.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:08633e41220e4eda47ed1a7b60dee088c0b19824f88022aafdfae923c9838287`  
		Last Modified: Wed, 16 Dec 2026 02:27:12 GMT  
		Size: 865.8 KB (865752 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:941f4195a4b5a04a30f5300b0a730e4c01e658096161a15efa9f7568dd9a9c68`  
		Last Modified: Wed, 16 Dec 2026 02:27:13 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0972fa5e6e59bdbc2bf0c19efd9147313968dc7756c7a56f336aa200b533c2b0`  
		Last Modified: Wed, 16 Dec 2026 02:27:14 GMT  
		Size: 363.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:db86ec2ffe46d717ae945f5e81848d6af3d4ce59ef7cd2819bfdb3360e5138b2`  
		Last Modified: Wed, 16 Dec 2026 02:27:14 GMT  
		Size: 3.9 KB (3902 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.10.27.16` - unknown; unknown

```console
$ docker pull clickhouse@sha256:1c273d7ec8e12c74d039e8b9cd5bc28c9ac56b0722c9f3936cb82355df579122
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.4 KB (27394 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:422323f99d53839c0237785701ccbae5df72e1ed2475353ab47fc232c9bd1b4b`

```dockerfile
```

-	Layers:
	-	`sha256:e1797c601fd93c1c8eede0645e7494ef5aefb94505853196f829bc127ba0bb38`  
		Last Modified: Wed, 16 Dec 2026 02:27:12 GMT  
		Size: 27.4 KB (27394 bytes)  
		MIME: application/vnd.in-toto+json

## `clickhouse:26.10.27.16-jammy`

```console
$ docker pull clickhouse@sha256:6a2cccce7fbc63a8add361e74afffac65c7f194f5a9cdfbc55498a79251c5ea4
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `clickhouse:26.10.27.16-jammy` - linux; amd64

```console
$ docker pull clickhouse@sha256:02b65eb926c3c04613a1c0a5a8dbd39655acec1b96e341f3f80b6ae87920a0fe
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **309.1 MB (309086789 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d8ebfd33f6d39543315df05c53c57abaae7314ad156e476dabba9218d441fcbe`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Mon, 14 Dec 2026 20:14:08 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:14:08 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:14:08 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:14:13 GMT
ADD file:ce53e00103d03b64ec318929664474576ed41d42faedfc5e39176cabf8dedb07 in / 
# Mon, 14 Dec 2026 20:14:13 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:25:18 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Wed, 16 Dec 2026 02:25:18 GMT
ARG apt_archive=http://archive.ubuntu.com
# Wed, 16 Dec 2026 02:25:18 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Wed, 16 Dec 2026 02:25:18 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Wed, 16 Dec 2026 02:25:18 GMT
ARG REPO_CHANNEL=stable
# Wed, 16 Dec 2026 02:25:18 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Wed, 16 Dec 2026 02:25:18 GMT
ARG VERSION=26.10.27.16
# Wed, 16 Dec 2026 02:25:18 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Wed, 16 Dec 2026 02:25:55 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.27.16 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update --error-on=any     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:25:55 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.27.16 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:25:56 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.27.16 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Wed, 16 Dec 2026 02:25:56 GMT
ENV LANG=en_US.UTF-8
# Wed, 16 Dec 2026 02:25:56 GMT
ENV TZ=UTC
# Wed, 16 Dec 2026 02:25:56 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.27.16 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 02:25:56 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Wed, 16 Dec 2026 02:25:56 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:25:56 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Wed, 16 Dec 2026 02:25:56 GMT
VOLUME [/var/lib/clickhouse]
# Wed, 16 Dec 2026 02:25:56 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Wed, 16 Dec 2026 02:25:56 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:c9d5474fbbdf42c1b4618ae53b4ed8653f0d60cf1e3bc0f062290a0c717df00a`  
		Last Modified: Mon, 14 Dec 2026 21:35:32 GMT  
		Size: 29.9 MB (29877208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:19a30f80bc974a84411c80ae1238d2cb386b770dff33a4ec86c0cca573e8ebfc`  
		Last Modified: Wed, 16 Dec 2026 02:26:23 GMT  
		Size: 7.5 MB (7533313 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:919b4b7d7dcb365a21a51c983da40588ebba59cf7f6ed89fde6f28185af78fe9`  
		Last Modified: Wed, 16 Dec 2026 02:26:28 GMT  
		Size: 270.8 MB (270805951 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a8ff240a016ba509798409e8c82f013db54604e08a214cb1084336f8c8ebe148`  
		Last Modified: Wed, 16 Dec 2026 02:26:22 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8df749484eeb722501089573d44e1dc791375c4addc74578593c796dc8b10ec2`  
		Last Modified: Wed, 16 Dec 2026 02:26:23 GMT  
		Size: 865.8 KB (865752 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:da5bf2fcfe90da1bc67790cf186f39e7d460fcd54ed90b0f9fcf5cc4a1da74dd`  
		Last Modified: Wed, 16 Dec 2026 02:26:24 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4a5d5e36ebefcc4d258ae0de21cf780bb483dccab4f8a6205e7b5a0134479ff7`  
		Last Modified: Wed, 16 Dec 2026 02:26:24 GMT  
		Size: 362.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8e2536f71806b168a6559c627ace24035f48ecf4ce9851f94283537010ea578e`  
		Last Modified: Wed, 16 Dec 2026 02:26:24 GMT  
		Size: 3.9 KB (3902 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.10.27.16-jammy` - unknown; unknown

```console
$ docker pull clickhouse@sha256:4426136b8a74ebef115cc8e9f96e1144eeeeb0a3a9c49c0059ce51ad1a759161
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.2 KB (27206 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1756c43c3849762e851b90eaa4daaf5cac1f6228a1009a05c65d6ac9d90e2b49`

```dockerfile
```

-	Layers:
	-	`sha256:9348e37a84ea104c0356047e73aa7f327cb4637526abdd5e91859cadbff89297`  
		Last Modified: Wed, 16 Dec 2026 02:26:22 GMT  
		Size: 27.2 KB (27206 bytes)  
		MIME: application/vnd.in-toto+json

### `clickhouse:26.10.27.16-jammy` - linux; arm64 variant v8

```console
$ docker pull clickhouse@sha256:c2d326f750a939b3f8b8d704b54b2a8739d40e7b1f34473e4fe72cc1b7d55e3f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **283.2 MB (283151866 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:af720fca029e825efc74cf6872e0107b00e209a6cbfd0f95617a443b81a6b91a`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Mon, 14 Dec 2026 20:15:56 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:15:56 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:15:56 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:15:59 GMT
ADD file:99e6c8f4e8aecfe6da8f9637b2dae462ccb9c9596be91df01e01805e76a7057f in / 
# Mon, 14 Dec 2026 20:15:59 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:26:07 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Wed, 16 Dec 2026 02:26:07 GMT
ARG apt_archive=http://archive.ubuntu.com
# Wed, 16 Dec 2026 02:26:07 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Wed, 16 Dec 2026 02:26:07 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Wed, 16 Dec 2026 02:26:07 GMT
ARG REPO_CHANNEL=stable
# Wed, 16 Dec 2026 02:26:07 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Wed, 16 Dec 2026 02:26:07 GMT
ARG VERSION=26.10.27.16
# Wed, 16 Dec 2026 02:26:07 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Wed, 16 Dec 2026 02:26:45 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.27.16 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update --error-on=any     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:26:46 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.27.16 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:26:47 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.27.16 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Wed, 16 Dec 2026 02:26:47 GMT
ENV LANG=en_US.UTF-8
# Wed, 16 Dec 2026 02:26:47 GMT
ENV TZ=UTC
# Wed, 16 Dec 2026 02:26:47 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.27.16 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 02:26:47 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Wed, 16 Dec 2026 02:26:47 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:26:47 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Wed, 16 Dec 2026 02:26:47 GMT
VOLUME [/var/lib/clickhouse]
# Wed, 16 Dec 2026 02:26:47 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Wed, 16 Dec 2026 02:26:47 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:1d0ec1f7c4a7b50234a6cedf102270d045d296c725dcb79cb445006d136a81a1`  
		Last Modified: Mon, 14 Dec 2026 21:35:39 GMT  
		Size: 27.8 MB (27810367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9cab8c54e115c7d9e4e82b825953fecf17130b6ffd34761dc8f423f42819f3e5`  
		Last Modified: Wed, 16 Dec 2026 02:27:13 GMT  
		Size: 7.5 MB (7515543 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d6e10c1c89f871d1fcf7ef97c78c1801666428eca5d563cf259b13f0c5f689ed`  
		Last Modified: Wed, 16 Dec 2026 02:27:18 GMT  
		Size: 247.0 MB (246955640 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ef0d29fc1895e7251fbddd4f07f32a6470037424e07181eb2199d5925b859ecd`  
		Last Modified: Wed, 16 Dec 2026 02:27:12 GMT  
		Size: 183.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:08633e41220e4eda47ed1a7b60dee088c0b19824f88022aafdfae923c9838287`  
		Last Modified: Wed, 16 Dec 2026 02:27:12 GMT  
		Size: 865.8 KB (865752 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:941f4195a4b5a04a30f5300b0a730e4c01e658096161a15efa9f7568dd9a9c68`  
		Last Modified: Wed, 16 Dec 2026 02:27:13 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0972fa5e6e59bdbc2bf0c19efd9147313968dc7756c7a56f336aa200b533c2b0`  
		Last Modified: Wed, 16 Dec 2026 02:27:14 GMT  
		Size: 363.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:db86ec2ffe46d717ae945f5e81848d6af3d4ce59ef7cd2819bfdb3360e5138b2`  
		Last Modified: Wed, 16 Dec 2026 02:27:14 GMT  
		Size: 3.9 KB (3902 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.10.27.16-jammy` - unknown; unknown

```console
$ docker pull clickhouse@sha256:1c273d7ec8e12c74d039e8b9cd5bc28c9ac56b0722c9f3936cb82355df579122
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.4 KB (27394 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:422323f99d53839c0237785701ccbae5df72e1ed2475353ab47fc232c9bd1b4b`

```dockerfile
```

-	Layers:
	-	`sha256:e1797c601fd93c1c8eede0645e7494ef5aefb94505853196f829bc127ba0bb38`  
		Last Modified: Wed, 16 Dec 2026 02:27:12 GMT  
		Size: 27.4 KB (27394 bytes)  
		MIME: application/vnd.in-toto+json

## `clickhouse:26.11`

```console
$ docker pull clickhouse@sha256:a86b162ffa6a5d8f2c4da23ef42dcad184cf2cd34c7d82796bc267ea318effd5
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `clickhouse:26.11` - linux; amd64

```console
$ docker pull clickhouse@sha256:bc4759205951c8422aff361db27c321960c6de995156f6bfe5b6faf5fb11a060
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **301.3 MB (301315357 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:40a198c4a43e58ec50dd907b77009b18626acd4a87396e97574200405891c1aa`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Mon, 14 Dec 2026 20:14:08 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:14:08 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:14:08 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:14:13 GMT
ADD file:ce53e00103d03b64ec318929664474576ed41d42faedfc5e39176cabf8dedb07 in / 
# Mon, 14 Dec 2026 20:14:13 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:25:15 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Wed, 16 Dec 2026 02:25:15 GMT
ARG apt_archive=http://archive.ubuntu.com
# Wed, 16 Dec 2026 02:25:15 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Wed, 16 Dec 2026 02:25:15 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN apt_update() { apt-get update --error-on=any || { sed -i -e "s|${apt_archive}|http://archive.ubuntu.com|g" -e "s|${apt_ports_archive}|http://ports.ubuntu.com|g" /etc/apt/sources.list && apt-get update --error-on=any; }; }     && sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt_update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Wed, 16 Dec 2026 02:25:15 GMT
ARG REPO_CHANNEL=stable
# Wed, 16 Dec 2026 02:25:15 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Wed, 16 Dec 2026 02:25:15 GMT
ARG VERSION=26.11.16.15
# Wed, 16 Dec 2026 02:25:15 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Wed, 16 Dec 2026 02:25:54 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.16.15 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local --tmp -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt_update() { apt-get update --error-on=any || { sed -i -e "s|${apt_archive}|http://archive.ubuntu.com|g" -e "s|${apt_ports_archive}|http://ports.ubuntu.com|g" /etc/apt/sources.list && apt-get update --error-on=any; }; }     ; apt_update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt_update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:25:54 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.16.15 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local --tmp -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:25:55 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.16.15 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Wed, 16 Dec 2026 02:25:55 GMT
ENV LANG=en_US.UTF-8
# Wed, 16 Dec 2026 02:25:55 GMT
ENV TZ=UTC
# Wed, 16 Dec 2026 02:25:55 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.16.15 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 02:25:55 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Wed, 16 Dec 2026 02:25:55 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:25:55 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Wed, 16 Dec 2026 02:25:55 GMT
VOLUME [/var/lib/clickhouse]
# Wed, 16 Dec 2026 02:25:55 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Wed, 16 Dec 2026 02:25:55 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:c9d5474fbbdf42c1b4618ae53b4ed8653f0d60cf1e3bc0f062290a0c717df00a`  
		Last Modified: Mon, 14 Dec 2026 21:35:32 GMT  
		Size: 29.9 MB (29877208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d59a3a8f761b09aa9d7a89a6879f24042f1c7c1f86e1fe12f533dd1ebb4149bc`  
		Last Modified: Wed, 16 Dec 2026 02:26:21 GMT  
		Size: 7.5 MB (7533281 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ded55dc021f2af23ff485f717c3ce3f733e47b9f530bc41f15bc42f592ad92ac`  
		Last Modified: Wed, 16 Dec 2026 02:26:25 GMT  
		Size: 263.0 MB (263034554 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:79b20e74f3136cd835da5b0248a5d150465218777ab39dd521f25879020dfa24`  
		Last Modified: Wed, 16 Dec 2026 02:26:21 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5a246f7ef73b181025cd5b0d23006139e029f250583effe8c0a1a24f153379ba`  
		Last Modified: Wed, 16 Dec 2026 02:26:21 GMT  
		Size: 865.7 KB (865749 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:837989ffef87428f011f3c30c8ad996e3083724e33f1862dd3f0f1253210bba9`  
		Last Modified: Wed, 16 Dec 2026 02:26:22 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:126aef8e478cafb8f13cf4992895c337306f2e70fc860840bb511627221fa18d`  
		Last Modified: Wed, 16 Dec 2026 02:26:22 GMT  
		Size: 362.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cdbe1f6da526a6f16297ac42dc6d6c0bb43ea3539e6623d40e5776e8718b36e4`  
		Last Modified: Wed, 16 Dec 2026 02:26:22 GMT  
		Size: 3.9 KB (3901 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.11` - unknown; unknown

```console
$ docker pull clickhouse@sha256:acb10044ec2bb85af21a091e3ae4ff4052f55420aef5f1bebbff82d80b752ed1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **29.3 KB (29290 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:be397867bdc1a71fbf03b20b64f8f7b5979da41eb45f979e4d69522c9505ffb0`

```dockerfile
```

-	Layers:
	-	`sha256:c36eda78ee9004245115be3ca64b8e0a1342695b1e4204ffb89d20fd5601b614`  
		Last Modified: Wed, 16 Dec 2026 02:26:21 GMT  
		Size: 29.3 KB (29290 bytes)  
		MIME: application/vnd.in-toto+json

### `clickhouse:26.11` - linux; arm64 variant v8

```console
$ docker pull clickhouse@sha256:acc8253751c6f1fa85ed4d0891cb460095f7d10de7eaf1a97b6ce9ab4ba51563
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **273.7 MB (273719909 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0465d35126c58f632024da1bc8fc2ead7db7d62a8c2e077f0c9c661d34eb18dd`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Mon, 14 Dec 2026 20:15:56 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:15:56 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:15:56 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:15:59 GMT
ADD file:99e6c8f4e8aecfe6da8f9637b2dae462ccb9c9596be91df01e01805e76a7057f in / 
# Mon, 14 Dec 2026 20:15:59 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:26:07 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Wed, 16 Dec 2026 02:26:07 GMT
ARG apt_archive=http://archive.ubuntu.com
# Wed, 16 Dec 2026 02:26:07 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Wed, 16 Dec 2026 02:26:07 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN apt_update() { apt-get update --error-on=any || { sed -i -e "s|${apt_archive}|http://archive.ubuntu.com|g" -e "s|${apt_ports_archive}|http://ports.ubuntu.com|g" /etc/apt/sources.list && apt-get update --error-on=any; }; }     && sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt_update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Wed, 16 Dec 2026 02:26:07 GMT
ARG REPO_CHANNEL=stable
# Wed, 16 Dec 2026 02:26:07 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Wed, 16 Dec 2026 02:26:07 GMT
ARG VERSION=26.11.16.15
# Wed, 16 Dec 2026 02:26:07 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Wed, 16 Dec 2026 02:26:49 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.16.15 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local --tmp -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt_update() { apt-get update --error-on=any || { sed -i -e "s|${apt_archive}|http://archive.ubuntu.com|g" -e "s|${apt_ports_archive}|http://ports.ubuntu.com|g" /etc/apt/sources.list && apt-get update --error-on=any; }; }     ; apt_update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt_update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:26:49 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.16.15 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local --tmp -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:26:50 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.16.15 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Wed, 16 Dec 2026 02:26:50 GMT
ENV LANG=en_US.UTF-8
# Wed, 16 Dec 2026 02:26:50 GMT
ENV TZ=UTC
# Wed, 16 Dec 2026 02:26:50 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.16.15 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 02:26:50 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Wed, 16 Dec 2026 02:26:50 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:26:50 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Wed, 16 Dec 2026 02:26:50 GMT
VOLUME [/var/lib/clickhouse]
# Wed, 16 Dec 2026 02:26:50 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Wed, 16 Dec 2026 02:26:50 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:1d0ec1f7c4a7b50234a6cedf102270d045d296c725dcb79cb445006d136a81a1`  
		Last Modified: Mon, 14 Dec 2026 21:35:39 GMT  
		Size: 27.8 MB (27810367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ce2d27aa63967ceda30be97ecdd22e829f31a2c2fd2f2fa78b48b9d4d643b29d`  
		Last Modified: Wed, 16 Dec 2026 02:27:12 GMT  
		Size: 7.5 MB (7515500 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b2ed2b78b1727027ff435ef8fe6971fd11b51b3b3445a03dc2c9c2ec9f380938`  
		Last Modified: Wed, 16 Dec 2026 02:27:17 GMT  
		Size: 237.5 MB (237523722 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:674755594d52869ddfadf5d1cb3af37f4337ceca7c9f1930adcd4fea53cb539e`  
		Last Modified: Wed, 16 Dec 2026 02:27:12 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:33c10d7b495074632f824c677a964e7ef0e72cf1d117376b7e318e5abc0a222c`  
		Last Modified: Wed, 16 Dec 2026 02:27:12 GMT  
		Size: 865.8 KB (865753 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ba219c3e638b13b5d3f0c556eabeeee18d69e5ea803a57c849e12c0855345fba`  
		Last Modified: Wed, 16 Dec 2026 02:27:13 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9d8f821864a9c3ac76dc5acfe632356bdfa0da5e99eb4d5fbc6e2370593d4f79`  
		Last Modified: Wed, 16 Dec 2026 02:27:13 GMT  
		Size: 363.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f439ea76a34d00e46c515d70b39c78d2d24f041a2ecc130302f63294b598b992`  
		Last Modified: Wed, 16 Dec 2026 02:27:14 GMT  
		Size: 3.9 KB (3903 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.11` - unknown; unknown

```console
$ docker pull clickhouse@sha256:f8472d2b9d6ad607067725636820cbb2d39356453b713ac451396cbfae2022b2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **29.5 KB (29502 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bd249bf095def7b078b0b7f2a2413b8731f69d949450e5df0cf863296d89585b`

```dockerfile
```

-	Layers:
	-	`sha256:190d12b6cfbb828780f3de6d8f16fa09442f975f65830dc0ff7f2bcd700db662`  
		Last Modified: Wed, 16 Dec 2026 02:27:12 GMT  
		Size: 29.5 KB (29502 bytes)  
		MIME: application/vnd.in-toto+json

## `clickhouse:26.11-jammy`

```console
$ docker pull clickhouse@sha256:a86b162ffa6a5d8f2c4da23ef42dcad184cf2cd34c7d82796bc267ea318effd5
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `clickhouse:26.11-jammy` - linux; amd64

```console
$ docker pull clickhouse@sha256:bc4759205951c8422aff361db27c321960c6de995156f6bfe5b6faf5fb11a060
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **301.3 MB (301315357 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:40a198c4a43e58ec50dd907b77009b18626acd4a87396e97574200405891c1aa`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Mon, 14 Dec 2026 20:14:08 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:14:08 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:14:08 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:14:13 GMT
ADD file:ce53e00103d03b64ec318929664474576ed41d42faedfc5e39176cabf8dedb07 in / 
# Mon, 14 Dec 2026 20:14:13 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:25:15 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Wed, 16 Dec 2026 02:25:15 GMT
ARG apt_archive=http://archive.ubuntu.com
# Wed, 16 Dec 2026 02:25:15 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Wed, 16 Dec 2026 02:25:15 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN apt_update() { apt-get update --error-on=any || { sed -i -e "s|${apt_archive}|http://archive.ubuntu.com|g" -e "s|${apt_ports_archive}|http://ports.ubuntu.com|g" /etc/apt/sources.list && apt-get update --error-on=any; }; }     && sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt_update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Wed, 16 Dec 2026 02:25:15 GMT
ARG REPO_CHANNEL=stable
# Wed, 16 Dec 2026 02:25:15 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Wed, 16 Dec 2026 02:25:15 GMT
ARG VERSION=26.11.16.15
# Wed, 16 Dec 2026 02:25:15 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Wed, 16 Dec 2026 02:25:54 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.16.15 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local --tmp -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt_update() { apt-get update --error-on=any || { sed -i -e "s|${apt_archive}|http://archive.ubuntu.com|g" -e "s|${apt_ports_archive}|http://ports.ubuntu.com|g" /etc/apt/sources.list && apt-get update --error-on=any; }; }     ; apt_update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt_update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:25:54 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.16.15 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local --tmp -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:25:55 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.16.15 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Wed, 16 Dec 2026 02:25:55 GMT
ENV LANG=en_US.UTF-8
# Wed, 16 Dec 2026 02:25:55 GMT
ENV TZ=UTC
# Wed, 16 Dec 2026 02:25:55 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.16.15 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 02:25:55 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Wed, 16 Dec 2026 02:25:55 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:25:55 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Wed, 16 Dec 2026 02:25:55 GMT
VOLUME [/var/lib/clickhouse]
# Wed, 16 Dec 2026 02:25:55 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Wed, 16 Dec 2026 02:25:55 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:c9d5474fbbdf42c1b4618ae53b4ed8653f0d60cf1e3bc0f062290a0c717df00a`  
		Last Modified: Mon, 14 Dec 2026 21:35:32 GMT  
		Size: 29.9 MB (29877208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d59a3a8f761b09aa9d7a89a6879f24042f1c7c1f86e1fe12f533dd1ebb4149bc`  
		Last Modified: Wed, 16 Dec 2026 02:26:21 GMT  
		Size: 7.5 MB (7533281 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ded55dc021f2af23ff485f717c3ce3f733e47b9f530bc41f15bc42f592ad92ac`  
		Last Modified: Wed, 16 Dec 2026 02:26:25 GMT  
		Size: 263.0 MB (263034554 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:79b20e74f3136cd835da5b0248a5d150465218777ab39dd521f25879020dfa24`  
		Last Modified: Wed, 16 Dec 2026 02:26:21 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5a246f7ef73b181025cd5b0d23006139e029f250583effe8c0a1a24f153379ba`  
		Last Modified: Wed, 16 Dec 2026 02:26:21 GMT  
		Size: 865.7 KB (865749 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:837989ffef87428f011f3c30c8ad996e3083724e33f1862dd3f0f1253210bba9`  
		Last Modified: Wed, 16 Dec 2026 02:26:22 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:126aef8e478cafb8f13cf4992895c337306f2e70fc860840bb511627221fa18d`  
		Last Modified: Wed, 16 Dec 2026 02:26:22 GMT  
		Size: 362.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cdbe1f6da526a6f16297ac42dc6d6c0bb43ea3539e6623d40e5776e8718b36e4`  
		Last Modified: Wed, 16 Dec 2026 02:26:22 GMT  
		Size: 3.9 KB (3901 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.11-jammy` - unknown; unknown

```console
$ docker pull clickhouse@sha256:acb10044ec2bb85af21a091e3ae4ff4052f55420aef5f1bebbff82d80b752ed1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **29.3 KB (29290 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:be397867bdc1a71fbf03b20b64f8f7b5979da41eb45f979e4d69522c9505ffb0`

```dockerfile
```

-	Layers:
	-	`sha256:c36eda78ee9004245115be3ca64b8e0a1342695b1e4204ffb89d20fd5601b614`  
		Last Modified: Wed, 16 Dec 2026 02:26:21 GMT  
		Size: 29.3 KB (29290 bytes)  
		MIME: application/vnd.in-toto+json

### `clickhouse:26.11-jammy` - linux; arm64 variant v8

```console
$ docker pull clickhouse@sha256:acc8253751c6f1fa85ed4d0891cb460095f7d10de7eaf1a97b6ce9ab4ba51563
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **273.7 MB (273719909 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0465d35126c58f632024da1bc8fc2ead7db7d62a8c2e077f0c9c661d34eb18dd`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Mon, 14 Dec 2026 20:15:56 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:15:56 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:15:56 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:15:59 GMT
ADD file:99e6c8f4e8aecfe6da8f9637b2dae462ccb9c9596be91df01e01805e76a7057f in / 
# Mon, 14 Dec 2026 20:15:59 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:26:07 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Wed, 16 Dec 2026 02:26:07 GMT
ARG apt_archive=http://archive.ubuntu.com
# Wed, 16 Dec 2026 02:26:07 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Wed, 16 Dec 2026 02:26:07 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN apt_update() { apt-get update --error-on=any || { sed -i -e "s|${apt_archive}|http://archive.ubuntu.com|g" -e "s|${apt_ports_archive}|http://ports.ubuntu.com|g" /etc/apt/sources.list && apt-get update --error-on=any; }; }     && sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt_update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Wed, 16 Dec 2026 02:26:07 GMT
ARG REPO_CHANNEL=stable
# Wed, 16 Dec 2026 02:26:07 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Wed, 16 Dec 2026 02:26:07 GMT
ARG VERSION=26.11.16.15
# Wed, 16 Dec 2026 02:26:07 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Wed, 16 Dec 2026 02:26:49 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.16.15 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local --tmp -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt_update() { apt-get update --error-on=any || { sed -i -e "s|${apt_archive}|http://archive.ubuntu.com|g" -e "s|${apt_ports_archive}|http://ports.ubuntu.com|g" /etc/apt/sources.list && apt-get update --error-on=any; }; }     ; apt_update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt_update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:26:49 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.16.15 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local --tmp -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:26:50 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.16.15 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Wed, 16 Dec 2026 02:26:50 GMT
ENV LANG=en_US.UTF-8
# Wed, 16 Dec 2026 02:26:50 GMT
ENV TZ=UTC
# Wed, 16 Dec 2026 02:26:50 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.16.15 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 02:26:50 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Wed, 16 Dec 2026 02:26:50 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:26:50 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Wed, 16 Dec 2026 02:26:50 GMT
VOLUME [/var/lib/clickhouse]
# Wed, 16 Dec 2026 02:26:50 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Wed, 16 Dec 2026 02:26:50 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:1d0ec1f7c4a7b50234a6cedf102270d045d296c725dcb79cb445006d136a81a1`  
		Last Modified: Mon, 14 Dec 2026 21:35:39 GMT  
		Size: 27.8 MB (27810367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ce2d27aa63967ceda30be97ecdd22e829f31a2c2fd2f2fa78b48b9d4d643b29d`  
		Last Modified: Wed, 16 Dec 2026 02:27:12 GMT  
		Size: 7.5 MB (7515500 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b2ed2b78b1727027ff435ef8fe6971fd11b51b3b3445a03dc2c9c2ec9f380938`  
		Last Modified: Wed, 16 Dec 2026 02:27:17 GMT  
		Size: 237.5 MB (237523722 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:674755594d52869ddfadf5d1cb3af37f4337ceca7c9f1930adcd4fea53cb539e`  
		Last Modified: Wed, 16 Dec 2026 02:27:12 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:33c10d7b495074632f824c677a964e7ef0e72cf1d117376b7e318e5abc0a222c`  
		Last Modified: Wed, 16 Dec 2026 02:27:12 GMT  
		Size: 865.8 KB (865753 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ba219c3e638b13b5d3f0c556eabeeee18d69e5ea803a57c849e12c0855345fba`  
		Last Modified: Wed, 16 Dec 2026 02:27:13 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9d8f821864a9c3ac76dc5acfe632356bdfa0da5e99eb4d5fbc6e2370593d4f79`  
		Last Modified: Wed, 16 Dec 2026 02:27:13 GMT  
		Size: 363.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f439ea76a34d00e46c515d70b39c78d2d24f041a2ecc130302f63294b598b992`  
		Last Modified: Wed, 16 Dec 2026 02:27:14 GMT  
		Size: 3.9 KB (3903 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.11-jammy` - unknown; unknown

```console
$ docker pull clickhouse@sha256:f8472d2b9d6ad607067725636820cbb2d39356453b713ac451396cbfae2022b2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **29.5 KB (29502 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bd249bf095def7b078b0b7f2a2413b8731f69d949450e5df0cf863296d89585b`

```dockerfile
```

-	Layers:
	-	`sha256:190d12b6cfbb828780f3de6d8f16fa09442f975f65830dc0ff7f2bcd700db662`  
		Last Modified: Wed, 16 Dec 2026 02:27:12 GMT  
		Size: 29.5 KB (29502 bytes)  
		MIME: application/vnd.in-toto+json

## `clickhouse:26.11.16`

```console
$ docker pull clickhouse@sha256:a86b162ffa6a5d8f2c4da23ef42dcad184cf2cd34c7d82796bc267ea318effd5
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `clickhouse:26.11.16` - linux; amd64

```console
$ docker pull clickhouse@sha256:bc4759205951c8422aff361db27c321960c6de995156f6bfe5b6faf5fb11a060
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **301.3 MB (301315357 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:40a198c4a43e58ec50dd907b77009b18626acd4a87396e97574200405891c1aa`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Mon, 14 Dec 2026 20:14:08 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:14:08 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:14:08 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:14:13 GMT
ADD file:ce53e00103d03b64ec318929664474576ed41d42faedfc5e39176cabf8dedb07 in / 
# Mon, 14 Dec 2026 20:14:13 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:25:15 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Wed, 16 Dec 2026 02:25:15 GMT
ARG apt_archive=http://archive.ubuntu.com
# Wed, 16 Dec 2026 02:25:15 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Wed, 16 Dec 2026 02:25:15 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN apt_update() { apt-get update --error-on=any || { sed -i -e "s|${apt_archive}|http://archive.ubuntu.com|g" -e "s|${apt_ports_archive}|http://ports.ubuntu.com|g" /etc/apt/sources.list && apt-get update --error-on=any; }; }     && sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt_update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Wed, 16 Dec 2026 02:25:15 GMT
ARG REPO_CHANNEL=stable
# Wed, 16 Dec 2026 02:25:15 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Wed, 16 Dec 2026 02:25:15 GMT
ARG VERSION=26.11.16.15
# Wed, 16 Dec 2026 02:25:15 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Wed, 16 Dec 2026 02:25:54 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.16.15 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local --tmp -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt_update() { apt-get update --error-on=any || { sed -i -e "s|${apt_archive}|http://archive.ubuntu.com|g" -e "s|${apt_ports_archive}|http://ports.ubuntu.com|g" /etc/apt/sources.list && apt-get update --error-on=any; }; }     ; apt_update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt_update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:25:54 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.16.15 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local --tmp -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:25:55 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.16.15 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Wed, 16 Dec 2026 02:25:55 GMT
ENV LANG=en_US.UTF-8
# Wed, 16 Dec 2026 02:25:55 GMT
ENV TZ=UTC
# Wed, 16 Dec 2026 02:25:55 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.16.15 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 02:25:55 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Wed, 16 Dec 2026 02:25:55 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:25:55 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Wed, 16 Dec 2026 02:25:55 GMT
VOLUME [/var/lib/clickhouse]
# Wed, 16 Dec 2026 02:25:55 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Wed, 16 Dec 2026 02:25:55 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:c9d5474fbbdf42c1b4618ae53b4ed8653f0d60cf1e3bc0f062290a0c717df00a`  
		Last Modified: Mon, 14 Dec 2026 21:35:32 GMT  
		Size: 29.9 MB (29877208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d59a3a8f761b09aa9d7a89a6879f24042f1c7c1f86e1fe12f533dd1ebb4149bc`  
		Last Modified: Wed, 16 Dec 2026 02:26:21 GMT  
		Size: 7.5 MB (7533281 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ded55dc021f2af23ff485f717c3ce3f733e47b9f530bc41f15bc42f592ad92ac`  
		Last Modified: Wed, 16 Dec 2026 02:26:25 GMT  
		Size: 263.0 MB (263034554 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:79b20e74f3136cd835da5b0248a5d150465218777ab39dd521f25879020dfa24`  
		Last Modified: Wed, 16 Dec 2026 02:26:21 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5a246f7ef73b181025cd5b0d23006139e029f250583effe8c0a1a24f153379ba`  
		Last Modified: Wed, 16 Dec 2026 02:26:21 GMT  
		Size: 865.7 KB (865749 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:837989ffef87428f011f3c30c8ad996e3083724e33f1862dd3f0f1253210bba9`  
		Last Modified: Wed, 16 Dec 2026 02:26:22 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:126aef8e478cafb8f13cf4992895c337306f2e70fc860840bb511627221fa18d`  
		Last Modified: Wed, 16 Dec 2026 02:26:22 GMT  
		Size: 362.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cdbe1f6da526a6f16297ac42dc6d6c0bb43ea3539e6623d40e5776e8718b36e4`  
		Last Modified: Wed, 16 Dec 2026 02:26:22 GMT  
		Size: 3.9 KB (3901 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.11.16` - unknown; unknown

```console
$ docker pull clickhouse@sha256:acb10044ec2bb85af21a091e3ae4ff4052f55420aef5f1bebbff82d80b752ed1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **29.3 KB (29290 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:be397867bdc1a71fbf03b20b64f8f7b5979da41eb45f979e4d69522c9505ffb0`

```dockerfile
```

-	Layers:
	-	`sha256:c36eda78ee9004245115be3ca64b8e0a1342695b1e4204ffb89d20fd5601b614`  
		Last Modified: Wed, 16 Dec 2026 02:26:21 GMT  
		Size: 29.3 KB (29290 bytes)  
		MIME: application/vnd.in-toto+json

### `clickhouse:26.11.16` - linux; arm64 variant v8

```console
$ docker pull clickhouse@sha256:acc8253751c6f1fa85ed4d0891cb460095f7d10de7eaf1a97b6ce9ab4ba51563
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **273.7 MB (273719909 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0465d35126c58f632024da1bc8fc2ead7db7d62a8c2e077f0c9c661d34eb18dd`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Mon, 14 Dec 2026 20:15:56 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:15:56 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:15:56 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:15:59 GMT
ADD file:99e6c8f4e8aecfe6da8f9637b2dae462ccb9c9596be91df01e01805e76a7057f in / 
# Mon, 14 Dec 2026 20:15:59 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:26:07 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Wed, 16 Dec 2026 02:26:07 GMT
ARG apt_archive=http://archive.ubuntu.com
# Wed, 16 Dec 2026 02:26:07 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Wed, 16 Dec 2026 02:26:07 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN apt_update() { apt-get update --error-on=any || { sed -i -e "s|${apt_archive}|http://archive.ubuntu.com|g" -e "s|${apt_ports_archive}|http://ports.ubuntu.com|g" /etc/apt/sources.list && apt-get update --error-on=any; }; }     && sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt_update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Wed, 16 Dec 2026 02:26:07 GMT
ARG REPO_CHANNEL=stable
# Wed, 16 Dec 2026 02:26:07 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Wed, 16 Dec 2026 02:26:07 GMT
ARG VERSION=26.11.16.15
# Wed, 16 Dec 2026 02:26:07 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Wed, 16 Dec 2026 02:26:49 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.16.15 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local --tmp -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt_update() { apt-get update --error-on=any || { sed -i -e "s|${apt_archive}|http://archive.ubuntu.com|g" -e "s|${apt_ports_archive}|http://ports.ubuntu.com|g" /etc/apt/sources.list && apt-get update --error-on=any; }; }     ; apt_update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt_update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:26:49 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.16.15 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local --tmp -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:26:50 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.16.15 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Wed, 16 Dec 2026 02:26:50 GMT
ENV LANG=en_US.UTF-8
# Wed, 16 Dec 2026 02:26:50 GMT
ENV TZ=UTC
# Wed, 16 Dec 2026 02:26:50 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.16.15 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 02:26:50 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Wed, 16 Dec 2026 02:26:50 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:26:50 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Wed, 16 Dec 2026 02:26:50 GMT
VOLUME [/var/lib/clickhouse]
# Wed, 16 Dec 2026 02:26:50 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Wed, 16 Dec 2026 02:26:50 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:1d0ec1f7c4a7b50234a6cedf102270d045d296c725dcb79cb445006d136a81a1`  
		Last Modified: Mon, 14 Dec 2026 21:35:39 GMT  
		Size: 27.8 MB (27810367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ce2d27aa63967ceda30be97ecdd22e829f31a2c2fd2f2fa78b48b9d4d643b29d`  
		Last Modified: Wed, 16 Dec 2026 02:27:12 GMT  
		Size: 7.5 MB (7515500 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b2ed2b78b1727027ff435ef8fe6971fd11b51b3b3445a03dc2c9c2ec9f380938`  
		Last Modified: Wed, 16 Dec 2026 02:27:17 GMT  
		Size: 237.5 MB (237523722 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:674755594d52869ddfadf5d1cb3af37f4337ceca7c9f1930adcd4fea53cb539e`  
		Last Modified: Wed, 16 Dec 2026 02:27:12 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:33c10d7b495074632f824c677a964e7ef0e72cf1d117376b7e318e5abc0a222c`  
		Last Modified: Wed, 16 Dec 2026 02:27:12 GMT  
		Size: 865.8 KB (865753 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ba219c3e638b13b5d3f0c556eabeeee18d69e5ea803a57c849e12c0855345fba`  
		Last Modified: Wed, 16 Dec 2026 02:27:13 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9d8f821864a9c3ac76dc5acfe632356bdfa0da5e99eb4d5fbc6e2370593d4f79`  
		Last Modified: Wed, 16 Dec 2026 02:27:13 GMT  
		Size: 363.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f439ea76a34d00e46c515d70b39c78d2d24f041a2ecc130302f63294b598b992`  
		Last Modified: Wed, 16 Dec 2026 02:27:14 GMT  
		Size: 3.9 KB (3903 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.11.16` - unknown; unknown

```console
$ docker pull clickhouse@sha256:f8472d2b9d6ad607067725636820cbb2d39356453b713ac451396cbfae2022b2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **29.5 KB (29502 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bd249bf095def7b078b0b7f2a2413b8731f69d949450e5df0cf863296d89585b`

```dockerfile
```

-	Layers:
	-	`sha256:190d12b6cfbb828780f3de6d8f16fa09442f975f65830dc0ff7f2bcd700db662`  
		Last Modified: Wed, 16 Dec 2026 02:27:12 GMT  
		Size: 29.5 KB (29502 bytes)  
		MIME: application/vnd.in-toto+json

## `clickhouse:26.11.16-jammy`

```console
$ docker pull clickhouse@sha256:a86b162ffa6a5d8f2c4da23ef42dcad184cf2cd34c7d82796bc267ea318effd5
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `clickhouse:26.11.16-jammy` - linux; amd64

```console
$ docker pull clickhouse@sha256:bc4759205951c8422aff361db27c321960c6de995156f6bfe5b6faf5fb11a060
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **301.3 MB (301315357 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:40a198c4a43e58ec50dd907b77009b18626acd4a87396e97574200405891c1aa`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Mon, 14 Dec 2026 20:14:08 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:14:08 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:14:08 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:14:13 GMT
ADD file:ce53e00103d03b64ec318929664474576ed41d42faedfc5e39176cabf8dedb07 in / 
# Mon, 14 Dec 2026 20:14:13 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:25:15 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Wed, 16 Dec 2026 02:25:15 GMT
ARG apt_archive=http://archive.ubuntu.com
# Wed, 16 Dec 2026 02:25:15 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Wed, 16 Dec 2026 02:25:15 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN apt_update() { apt-get update --error-on=any || { sed -i -e "s|${apt_archive}|http://archive.ubuntu.com|g" -e "s|${apt_ports_archive}|http://ports.ubuntu.com|g" /etc/apt/sources.list && apt-get update --error-on=any; }; }     && sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt_update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Wed, 16 Dec 2026 02:25:15 GMT
ARG REPO_CHANNEL=stable
# Wed, 16 Dec 2026 02:25:15 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Wed, 16 Dec 2026 02:25:15 GMT
ARG VERSION=26.11.16.15
# Wed, 16 Dec 2026 02:25:15 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Wed, 16 Dec 2026 02:25:54 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.16.15 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local --tmp -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt_update() { apt-get update --error-on=any || { sed -i -e "s|${apt_archive}|http://archive.ubuntu.com|g" -e "s|${apt_ports_archive}|http://ports.ubuntu.com|g" /etc/apt/sources.list && apt-get update --error-on=any; }; }     ; apt_update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt_update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:25:54 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.16.15 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local --tmp -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:25:55 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.16.15 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Wed, 16 Dec 2026 02:25:55 GMT
ENV LANG=en_US.UTF-8
# Wed, 16 Dec 2026 02:25:55 GMT
ENV TZ=UTC
# Wed, 16 Dec 2026 02:25:55 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.16.15 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 02:25:55 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Wed, 16 Dec 2026 02:25:55 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:25:55 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Wed, 16 Dec 2026 02:25:55 GMT
VOLUME [/var/lib/clickhouse]
# Wed, 16 Dec 2026 02:25:55 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Wed, 16 Dec 2026 02:25:55 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:c9d5474fbbdf42c1b4618ae53b4ed8653f0d60cf1e3bc0f062290a0c717df00a`  
		Last Modified: Mon, 14 Dec 2026 21:35:32 GMT  
		Size: 29.9 MB (29877208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d59a3a8f761b09aa9d7a89a6879f24042f1c7c1f86e1fe12f533dd1ebb4149bc`  
		Last Modified: Wed, 16 Dec 2026 02:26:21 GMT  
		Size: 7.5 MB (7533281 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ded55dc021f2af23ff485f717c3ce3f733e47b9f530bc41f15bc42f592ad92ac`  
		Last Modified: Wed, 16 Dec 2026 02:26:25 GMT  
		Size: 263.0 MB (263034554 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:79b20e74f3136cd835da5b0248a5d150465218777ab39dd521f25879020dfa24`  
		Last Modified: Wed, 16 Dec 2026 02:26:21 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5a246f7ef73b181025cd5b0d23006139e029f250583effe8c0a1a24f153379ba`  
		Last Modified: Wed, 16 Dec 2026 02:26:21 GMT  
		Size: 865.7 KB (865749 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:837989ffef87428f011f3c30c8ad996e3083724e33f1862dd3f0f1253210bba9`  
		Last Modified: Wed, 16 Dec 2026 02:26:22 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:126aef8e478cafb8f13cf4992895c337306f2e70fc860840bb511627221fa18d`  
		Last Modified: Wed, 16 Dec 2026 02:26:22 GMT  
		Size: 362.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cdbe1f6da526a6f16297ac42dc6d6c0bb43ea3539e6623d40e5776e8718b36e4`  
		Last Modified: Wed, 16 Dec 2026 02:26:22 GMT  
		Size: 3.9 KB (3901 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.11.16-jammy` - unknown; unknown

```console
$ docker pull clickhouse@sha256:acb10044ec2bb85af21a091e3ae4ff4052f55420aef5f1bebbff82d80b752ed1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **29.3 KB (29290 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:be397867bdc1a71fbf03b20b64f8f7b5979da41eb45f979e4d69522c9505ffb0`

```dockerfile
```

-	Layers:
	-	`sha256:c36eda78ee9004245115be3ca64b8e0a1342695b1e4204ffb89d20fd5601b614`  
		Last Modified: Wed, 16 Dec 2026 02:26:21 GMT  
		Size: 29.3 KB (29290 bytes)  
		MIME: application/vnd.in-toto+json

### `clickhouse:26.11.16-jammy` - linux; arm64 variant v8

```console
$ docker pull clickhouse@sha256:acc8253751c6f1fa85ed4d0891cb460095f7d10de7eaf1a97b6ce9ab4ba51563
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **273.7 MB (273719909 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0465d35126c58f632024da1bc8fc2ead7db7d62a8c2e077f0c9c661d34eb18dd`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Mon, 14 Dec 2026 20:15:56 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:15:56 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:15:56 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:15:59 GMT
ADD file:99e6c8f4e8aecfe6da8f9637b2dae462ccb9c9596be91df01e01805e76a7057f in / 
# Mon, 14 Dec 2026 20:15:59 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:26:07 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Wed, 16 Dec 2026 02:26:07 GMT
ARG apt_archive=http://archive.ubuntu.com
# Wed, 16 Dec 2026 02:26:07 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Wed, 16 Dec 2026 02:26:07 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN apt_update() { apt-get update --error-on=any || { sed -i -e "s|${apt_archive}|http://archive.ubuntu.com|g" -e "s|${apt_ports_archive}|http://ports.ubuntu.com|g" /etc/apt/sources.list && apt-get update --error-on=any; }; }     && sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt_update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Wed, 16 Dec 2026 02:26:07 GMT
ARG REPO_CHANNEL=stable
# Wed, 16 Dec 2026 02:26:07 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Wed, 16 Dec 2026 02:26:07 GMT
ARG VERSION=26.11.16.15
# Wed, 16 Dec 2026 02:26:07 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Wed, 16 Dec 2026 02:26:49 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.16.15 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local --tmp -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt_update() { apt-get update --error-on=any || { sed -i -e "s|${apt_archive}|http://archive.ubuntu.com|g" -e "s|${apt_ports_archive}|http://ports.ubuntu.com|g" /etc/apt/sources.list && apt-get update --error-on=any; }; }     ; apt_update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt_update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:26:49 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.16.15 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local --tmp -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:26:50 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.16.15 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Wed, 16 Dec 2026 02:26:50 GMT
ENV LANG=en_US.UTF-8
# Wed, 16 Dec 2026 02:26:50 GMT
ENV TZ=UTC
# Wed, 16 Dec 2026 02:26:50 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.16.15 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 02:26:50 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Wed, 16 Dec 2026 02:26:50 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:26:50 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Wed, 16 Dec 2026 02:26:50 GMT
VOLUME [/var/lib/clickhouse]
# Wed, 16 Dec 2026 02:26:50 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Wed, 16 Dec 2026 02:26:50 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:1d0ec1f7c4a7b50234a6cedf102270d045d296c725dcb79cb445006d136a81a1`  
		Last Modified: Mon, 14 Dec 2026 21:35:39 GMT  
		Size: 27.8 MB (27810367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ce2d27aa63967ceda30be97ecdd22e829f31a2c2fd2f2fa78b48b9d4d643b29d`  
		Last Modified: Wed, 16 Dec 2026 02:27:12 GMT  
		Size: 7.5 MB (7515500 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b2ed2b78b1727027ff435ef8fe6971fd11b51b3b3445a03dc2c9c2ec9f380938`  
		Last Modified: Wed, 16 Dec 2026 02:27:17 GMT  
		Size: 237.5 MB (237523722 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:674755594d52869ddfadf5d1cb3af37f4337ceca7c9f1930adcd4fea53cb539e`  
		Last Modified: Wed, 16 Dec 2026 02:27:12 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:33c10d7b495074632f824c677a964e7ef0e72cf1d117376b7e318e5abc0a222c`  
		Last Modified: Wed, 16 Dec 2026 02:27:12 GMT  
		Size: 865.8 KB (865753 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ba219c3e638b13b5d3f0c556eabeeee18d69e5ea803a57c849e12c0855345fba`  
		Last Modified: Wed, 16 Dec 2026 02:27:13 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9d8f821864a9c3ac76dc5acfe632356bdfa0da5e99eb4d5fbc6e2370593d4f79`  
		Last Modified: Wed, 16 Dec 2026 02:27:13 GMT  
		Size: 363.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f439ea76a34d00e46c515d70b39c78d2d24f041a2ecc130302f63294b598b992`  
		Last Modified: Wed, 16 Dec 2026 02:27:14 GMT  
		Size: 3.9 KB (3903 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.11.16-jammy` - unknown; unknown

```console
$ docker pull clickhouse@sha256:f8472d2b9d6ad607067725636820cbb2d39356453b713ac451396cbfae2022b2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **29.5 KB (29502 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bd249bf095def7b078b0b7f2a2413b8731f69d949450e5df0cf863296d89585b`

```dockerfile
```

-	Layers:
	-	`sha256:190d12b6cfbb828780f3de6d8f16fa09442f975f65830dc0ff7f2bcd700db662`  
		Last Modified: Wed, 16 Dec 2026 02:27:12 GMT  
		Size: 29.5 KB (29502 bytes)  
		MIME: application/vnd.in-toto+json

## `clickhouse:26.11.16.15`

```console
$ docker pull clickhouse@sha256:a86b162ffa6a5d8f2c4da23ef42dcad184cf2cd34c7d82796bc267ea318effd5
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `clickhouse:26.11.16.15` - linux; amd64

```console
$ docker pull clickhouse@sha256:bc4759205951c8422aff361db27c321960c6de995156f6bfe5b6faf5fb11a060
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **301.3 MB (301315357 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:40a198c4a43e58ec50dd907b77009b18626acd4a87396e97574200405891c1aa`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Mon, 14 Dec 2026 20:14:08 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:14:08 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:14:08 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:14:13 GMT
ADD file:ce53e00103d03b64ec318929664474576ed41d42faedfc5e39176cabf8dedb07 in / 
# Mon, 14 Dec 2026 20:14:13 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:25:15 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Wed, 16 Dec 2026 02:25:15 GMT
ARG apt_archive=http://archive.ubuntu.com
# Wed, 16 Dec 2026 02:25:15 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Wed, 16 Dec 2026 02:25:15 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN apt_update() { apt-get update --error-on=any || { sed -i -e "s|${apt_archive}|http://archive.ubuntu.com|g" -e "s|${apt_ports_archive}|http://ports.ubuntu.com|g" /etc/apt/sources.list && apt-get update --error-on=any; }; }     && sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt_update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Wed, 16 Dec 2026 02:25:15 GMT
ARG REPO_CHANNEL=stable
# Wed, 16 Dec 2026 02:25:15 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Wed, 16 Dec 2026 02:25:15 GMT
ARG VERSION=26.11.16.15
# Wed, 16 Dec 2026 02:25:15 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Wed, 16 Dec 2026 02:25:54 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.16.15 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local --tmp -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt_update() { apt-get update --error-on=any || { sed -i -e "s|${apt_archive}|http://archive.ubuntu.com|g" -e "s|${apt_ports_archive}|http://ports.ubuntu.com|g" /etc/apt/sources.list && apt-get update --error-on=any; }; }     ; apt_update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt_update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:25:54 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.16.15 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local --tmp -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:25:55 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.16.15 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Wed, 16 Dec 2026 02:25:55 GMT
ENV LANG=en_US.UTF-8
# Wed, 16 Dec 2026 02:25:55 GMT
ENV TZ=UTC
# Wed, 16 Dec 2026 02:25:55 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.16.15 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 02:25:55 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Wed, 16 Dec 2026 02:25:55 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:25:55 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Wed, 16 Dec 2026 02:25:55 GMT
VOLUME [/var/lib/clickhouse]
# Wed, 16 Dec 2026 02:25:55 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Wed, 16 Dec 2026 02:25:55 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:c9d5474fbbdf42c1b4618ae53b4ed8653f0d60cf1e3bc0f062290a0c717df00a`  
		Last Modified: Mon, 14 Dec 2026 21:35:32 GMT  
		Size: 29.9 MB (29877208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d59a3a8f761b09aa9d7a89a6879f24042f1c7c1f86e1fe12f533dd1ebb4149bc`  
		Last Modified: Wed, 16 Dec 2026 02:26:21 GMT  
		Size: 7.5 MB (7533281 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ded55dc021f2af23ff485f717c3ce3f733e47b9f530bc41f15bc42f592ad92ac`  
		Last Modified: Wed, 16 Dec 2026 02:26:25 GMT  
		Size: 263.0 MB (263034554 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:79b20e74f3136cd835da5b0248a5d150465218777ab39dd521f25879020dfa24`  
		Last Modified: Wed, 16 Dec 2026 02:26:21 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5a246f7ef73b181025cd5b0d23006139e029f250583effe8c0a1a24f153379ba`  
		Last Modified: Wed, 16 Dec 2026 02:26:21 GMT  
		Size: 865.7 KB (865749 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:837989ffef87428f011f3c30c8ad996e3083724e33f1862dd3f0f1253210bba9`  
		Last Modified: Wed, 16 Dec 2026 02:26:22 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:126aef8e478cafb8f13cf4992895c337306f2e70fc860840bb511627221fa18d`  
		Last Modified: Wed, 16 Dec 2026 02:26:22 GMT  
		Size: 362.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cdbe1f6da526a6f16297ac42dc6d6c0bb43ea3539e6623d40e5776e8718b36e4`  
		Last Modified: Wed, 16 Dec 2026 02:26:22 GMT  
		Size: 3.9 KB (3901 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.11.16.15` - unknown; unknown

```console
$ docker pull clickhouse@sha256:acb10044ec2bb85af21a091e3ae4ff4052f55420aef5f1bebbff82d80b752ed1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **29.3 KB (29290 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:be397867bdc1a71fbf03b20b64f8f7b5979da41eb45f979e4d69522c9505ffb0`

```dockerfile
```

-	Layers:
	-	`sha256:c36eda78ee9004245115be3ca64b8e0a1342695b1e4204ffb89d20fd5601b614`  
		Last Modified: Wed, 16 Dec 2026 02:26:21 GMT  
		Size: 29.3 KB (29290 bytes)  
		MIME: application/vnd.in-toto+json

### `clickhouse:26.11.16.15` - linux; arm64 variant v8

```console
$ docker pull clickhouse@sha256:acc8253751c6f1fa85ed4d0891cb460095f7d10de7eaf1a97b6ce9ab4ba51563
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **273.7 MB (273719909 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0465d35126c58f632024da1bc8fc2ead7db7d62a8c2e077f0c9c661d34eb18dd`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Mon, 14 Dec 2026 20:15:56 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:15:56 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:15:56 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:15:59 GMT
ADD file:99e6c8f4e8aecfe6da8f9637b2dae462ccb9c9596be91df01e01805e76a7057f in / 
# Mon, 14 Dec 2026 20:15:59 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:26:07 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Wed, 16 Dec 2026 02:26:07 GMT
ARG apt_archive=http://archive.ubuntu.com
# Wed, 16 Dec 2026 02:26:07 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Wed, 16 Dec 2026 02:26:07 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN apt_update() { apt-get update --error-on=any || { sed -i -e "s|${apt_archive}|http://archive.ubuntu.com|g" -e "s|${apt_ports_archive}|http://ports.ubuntu.com|g" /etc/apt/sources.list && apt-get update --error-on=any; }; }     && sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt_update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Wed, 16 Dec 2026 02:26:07 GMT
ARG REPO_CHANNEL=stable
# Wed, 16 Dec 2026 02:26:07 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Wed, 16 Dec 2026 02:26:07 GMT
ARG VERSION=26.11.16.15
# Wed, 16 Dec 2026 02:26:07 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Wed, 16 Dec 2026 02:26:49 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.16.15 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local --tmp -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt_update() { apt-get update --error-on=any || { sed -i -e "s|${apt_archive}|http://archive.ubuntu.com|g" -e "s|${apt_ports_archive}|http://ports.ubuntu.com|g" /etc/apt/sources.list && apt-get update --error-on=any; }; }     ; apt_update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt_update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:26:49 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.16.15 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local --tmp -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:26:50 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.16.15 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Wed, 16 Dec 2026 02:26:50 GMT
ENV LANG=en_US.UTF-8
# Wed, 16 Dec 2026 02:26:50 GMT
ENV TZ=UTC
# Wed, 16 Dec 2026 02:26:50 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.16.15 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 02:26:50 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Wed, 16 Dec 2026 02:26:50 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:26:50 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Wed, 16 Dec 2026 02:26:50 GMT
VOLUME [/var/lib/clickhouse]
# Wed, 16 Dec 2026 02:26:50 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Wed, 16 Dec 2026 02:26:50 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:1d0ec1f7c4a7b50234a6cedf102270d045d296c725dcb79cb445006d136a81a1`  
		Last Modified: Mon, 14 Dec 2026 21:35:39 GMT  
		Size: 27.8 MB (27810367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ce2d27aa63967ceda30be97ecdd22e829f31a2c2fd2f2fa78b48b9d4d643b29d`  
		Last Modified: Wed, 16 Dec 2026 02:27:12 GMT  
		Size: 7.5 MB (7515500 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b2ed2b78b1727027ff435ef8fe6971fd11b51b3b3445a03dc2c9c2ec9f380938`  
		Last Modified: Wed, 16 Dec 2026 02:27:17 GMT  
		Size: 237.5 MB (237523722 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:674755594d52869ddfadf5d1cb3af37f4337ceca7c9f1930adcd4fea53cb539e`  
		Last Modified: Wed, 16 Dec 2026 02:27:12 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:33c10d7b495074632f824c677a964e7ef0e72cf1d117376b7e318e5abc0a222c`  
		Last Modified: Wed, 16 Dec 2026 02:27:12 GMT  
		Size: 865.8 KB (865753 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ba219c3e638b13b5d3f0c556eabeeee18d69e5ea803a57c849e12c0855345fba`  
		Last Modified: Wed, 16 Dec 2026 02:27:13 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9d8f821864a9c3ac76dc5acfe632356bdfa0da5e99eb4d5fbc6e2370593d4f79`  
		Last Modified: Wed, 16 Dec 2026 02:27:13 GMT  
		Size: 363.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f439ea76a34d00e46c515d70b39c78d2d24f041a2ecc130302f63294b598b992`  
		Last Modified: Wed, 16 Dec 2026 02:27:14 GMT  
		Size: 3.9 KB (3903 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.11.16.15` - unknown; unknown

```console
$ docker pull clickhouse@sha256:f8472d2b9d6ad607067725636820cbb2d39356453b713ac451396cbfae2022b2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **29.5 KB (29502 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bd249bf095def7b078b0b7f2a2413b8731f69d949450e5df0cf863296d89585b`

```dockerfile
```

-	Layers:
	-	`sha256:190d12b6cfbb828780f3de6d8f16fa09442f975f65830dc0ff7f2bcd700db662`  
		Last Modified: Wed, 16 Dec 2026 02:27:12 GMT  
		Size: 29.5 KB (29502 bytes)  
		MIME: application/vnd.in-toto+json

## `clickhouse:26.11.16.15-jammy`

```console
$ docker pull clickhouse@sha256:a86b162ffa6a5d8f2c4da23ef42dcad184cf2cd34c7d82796bc267ea318effd5
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `clickhouse:26.11.16.15-jammy` - linux; amd64

```console
$ docker pull clickhouse@sha256:bc4759205951c8422aff361db27c321960c6de995156f6bfe5b6faf5fb11a060
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **301.3 MB (301315357 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:40a198c4a43e58ec50dd907b77009b18626acd4a87396e97574200405891c1aa`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Mon, 14 Dec 2026 20:14:08 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:14:08 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:14:08 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:14:13 GMT
ADD file:ce53e00103d03b64ec318929664474576ed41d42faedfc5e39176cabf8dedb07 in / 
# Mon, 14 Dec 2026 20:14:13 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:25:15 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Wed, 16 Dec 2026 02:25:15 GMT
ARG apt_archive=http://archive.ubuntu.com
# Wed, 16 Dec 2026 02:25:15 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Wed, 16 Dec 2026 02:25:15 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN apt_update() { apt-get update --error-on=any || { sed -i -e "s|${apt_archive}|http://archive.ubuntu.com|g" -e "s|${apt_ports_archive}|http://ports.ubuntu.com|g" /etc/apt/sources.list && apt-get update --error-on=any; }; }     && sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt_update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Wed, 16 Dec 2026 02:25:15 GMT
ARG REPO_CHANNEL=stable
# Wed, 16 Dec 2026 02:25:15 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Wed, 16 Dec 2026 02:25:15 GMT
ARG VERSION=26.11.16.15
# Wed, 16 Dec 2026 02:25:15 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Wed, 16 Dec 2026 02:25:54 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.16.15 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local --tmp -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt_update() { apt-get update --error-on=any || { sed -i -e "s|${apt_archive}|http://archive.ubuntu.com|g" -e "s|${apt_ports_archive}|http://ports.ubuntu.com|g" /etc/apt/sources.list && apt-get update --error-on=any; }; }     ; apt_update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt_update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:25:54 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.16.15 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local --tmp -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:25:55 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.16.15 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Wed, 16 Dec 2026 02:25:55 GMT
ENV LANG=en_US.UTF-8
# Wed, 16 Dec 2026 02:25:55 GMT
ENV TZ=UTC
# Wed, 16 Dec 2026 02:25:55 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.16.15 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 02:25:55 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Wed, 16 Dec 2026 02:25:55 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:25:55 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Wed, 16 Dec 2026 02:25:55 GMT
VOLUME [/var/lib/clickhouse]
# Wed, 16 Dec 2026 02:25:55 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Wed, 16 Dec 2026 02:25:55 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:c9d5474fbbdf42c1b4618ae53b4ed8653f0d60cf1e3bc0f062290a0c717df00a`  
		Last Modified: Mon, 14 Dec 2026 21:35:32 GMT  
		Size: 29.9 MB (29877208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d59a3a8f761b09aa9d7a89a6879f24042f1c7c1f86e1fe12f533dd1ebb4149bc`  
		Last Modified: Wed, 16 Dec 2026 02:26:21 GMT  
		Size: 7.5 MB (7533281 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ded55dc021f2af23ff485f717c3ce3f733e47b9f530bc41f15bc42f592ad92ac`  
		Last Modified: Wed, 16 Dec 2026 02:26:25 GMT  
		Size: 263.0 MB (263034554 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:79b20e74f3136cd835da5b0248a5d150465218777ab39dd521f25879020dfa24`  
		Last Modified: Wed, 16 Dec 2026 02:26:21 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5a246f7ef73b181025cd5b0d23006139e029f250583effe8c0a1a24f153379ba`  
		Last Modified: Wed, 16 Dec 2026 02:26:21 GMT  
		Size: 865.7 KB (865749 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:837989ffef87428f011f3c30c8ad996e3083724e33f1862dd3f0f1253210bba9`  
		Last Modified: Wed, 16 Dec 2026 02:26:22 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:126aef8e478cafb8f13cf4992895c337306f2e70fc860840bb511627221fa18d`  
		Last Modified: Wed, 16 Dec 2026 02:26:22 GMT  
		Size: 362.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cdbe1f6da526a6f16297ac42dc6d6c0bb43ea3539e6623d40e5776e8718b36e4`  
		Last Modified: Wed, 16 Dec 2026 02:26:22 GMT  
		Size: 3.9 KB (3901 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.11.16.15-jammy` - unknown; unknown

```console
$ docker pull clickhouse@sha256:acb10044ec2bb85af21a091e3ae4ff4052f55420aef5f1bebbff82d80b752ed1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **29.3 KB (29290 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:be397867bdc1a71fbf03b20b64f8f7b5979da41eb45f979e4d69522c9505ffb0`

```dockerfile
```

-	Layers:
	-	`sha256:c36eda78ee9004245115be3ca64b8e0a1342695b1e4204ffb89d20fd5601b614`  
		Last Modified: Wed, 16 Dec 2026 02:26:21 GMT  
		Size: 29.3 KB (29290 bytes)  
		MIME: application/vnd.in-toto+json

### `clickhouse:26.11.16.15-jammy` - linux; arm64 variant v8

```console
$ docker pull clickhouse@sha256:acc8253751c6f1fa85ed4d0891cb460095f7d10de7eaf1a97b6ce9ab4ba51563
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **273.7 MB (273719909 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0465d35126c58f632024da1bc8fc2ead7db7d62a8c2e077f0c9c661d34eb18dd`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Mon, 14 Dec 2026 20:15:56 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:15:56 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:15:56 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:15:59 GMT
ADD file:99e6c8f4e8aecfe6da8f9637b2dae462ccb9c9596be91df01e01805e76a7057f in / 
# Mon, 14 Dec 2026 20:15:59 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:26:07 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Wed, 16 Dec 2026 02:26:07 GMT
ARG apt_archive=http://archive.ubuntu.com
# Wed, 16 Dec 2026 02:26:07 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Wed, 16 Dec 2026 02:26:07 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN apt_update() { apt-get update --error-on=any || { sed -i -e "s|${apt_archive}|http://archive.ubuntu.com|g" -e "s|${apt_ports_archive}|http://ports.ubuntu.com|g" /etc/apt/sources.list && apt-get update --error-on=any; }; }     && sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt_update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Wed, 16 Dec 2026 02:26:07 GMT
ARG REPO_CHANNEL=stable
# Wed, 16 Dec 2026 02:26:07 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Wed, 16 Dec 2026 02:26:07 GMT
ARG VERSION=26.11.16.15
# Wed, 16 Dec 2026 02:26:07 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Wed, 16 Dec 2026 02:26:49 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.16.15 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local --tmp -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt_update() { apt-get update --error-on=any || { sed -i -e "s|${apt_archive}|http://archive.ubuntu.com|g" -e "s|${apt_ports_archive}|http://ports.ubuntu.com|g" /etc/apt/sources.list && apt-get update --error-on=any; }; }     ; apt_update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt_update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:26:49 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.16.15 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local --tmp -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:26:50 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.16.15 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Wed, 16 Dec 2026 02:26:50 GMT
ENV LANG=en_US.UTF-8
# Wed, 16 Dec 2026 02:26:50 GMT
ENV TZ=UTC
# Wed, 16 Dec 2026 02:26:50 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.16.15 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 02:26:50 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Wed, 16 Dec 2026 02:26:50 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:26:50 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Wed, 16 Dec 2026 02:26:50 GMT
VOLUME [/var/lib/clickhouse]
# Wed, 16 Dec 2026 02:26:50 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Wed, 16 Dec 2026 02:26:50 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:1d0ec1f7c4a7b50234a6cedf102270d045d296c725dcb79cb445006d136a81a1`  
		Last Modified: Mon, 14 Dec 2026 21:35:39 GMT  
		Size: 27.8 MB (27810367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ce2d27aa63967ceda30be97ecdd22e829f31a2c2fd2f2fa78b48b9d4d643b29d`  
		Last Modified: Wed, 16 Dec 2026 02:27:12 GMT  
		Size: 7.5 MB (7515500 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b2ed2b78b1727027ff435ef8fe6971fd11b51b3b3445a03dc2c9c2ec9f380938`  
		Last Modified: Wed, 16 Dec 2026 02:27:17 GMT  
		Size: 237.5 MB (237523722 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:674755594d52869ddfadf5d1cb3af37f4337ceca7c9f1930adcd4fea53cb539e`  
		Last Modified: Wed, 16 Dec 2026 02:27:12 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:33c10d7b495074632f824c677a964e7ef0e72cf1d117376b7e318e5abc0a222c`  
		Last Modified: Wed, 16 Dec 2026 02:27:12 GMT  
		Size: 865.8 KB (865753 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ba219c3e638b13b5d3f0c556eabeeee18d69e5ea803a57c849e12c0855345fba`  
		Last Modified: Wed, 16 Dec 2026 02:27:13 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9d8f821864a9c3ac76dc5acfe632356bdfa0da5e99eb4d5fbc6e2370593d4f79`  
		Last Modified: Wed, 16 Dec 2026 02:27:13 GMT  
		Size: 363.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f439ea76a34d00e46c515d70b39c78d2d24f041a2ecc130302f63294b598b992`  
		Last Modified: Wed, 16 Dec 2026 02:27:14 GMT  
		Size: 3.9 KB (3903 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.11.16.15-jammy` - unknown; unknown

```console
$ docker pull clickhouse@sha256:f8472d2b9d6ad607067725636820cbb2d39356453b713ac451396cbfae2022b2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **29.5 KB (29502 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bd249bf095def7b078b0b7f2a2413b8731f69d949450e5df0cf863296d89585b`

```dockerfile
```

-	Layers:
	-	`sha256:190d12b6cfbb828780f3de6d8f16fa09442f975f65830dc0ff7f2bcd700db662`  
		Last Modified: Wed, 16 Dec 2026 02:27:12 GMT  
		Size: 29.5 KB (29502 bytes)  
		MIME: application/vnd.in-toto+json

## `clickhouse:26.3`

```console
$ docker pull clickhouse@sha256:d27ad63880a9959939df2995f2172bfc7dbdd3ec25a77eef0ca1c88630e1c9a3
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `clickhouse:26.3` - linux; amd64

```console
$ docker pull clickhouse@sha256:de7f259c6e8667bc0b3516f367f2916b0295817c36fe2f091357085663c1d24a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **269.2 MB (269244745 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cfe8fd497f956717b46d3d586069b9e1f21eba9b956cf6fd2e8e9f3d9cc8443d`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Mon, 14 Dec 2026 20:14:08 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:14:08 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:14:08 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:14:13 GMT
ADD file:ce53e00103d03b64ec318929664474576ed41d42faedfc5e39176cabf8dedb07 in / 
# Mon, 14 Dec 2026 20:14:13 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:25:49 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Wed, 16 Dec 2026 02:25:49 GMT
ARG apt_archive=http://archive.ubuntu.com
# Wed, 16 Dec 2026 02:25:49 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com
RUN sed -i "s|http://archive.ubuntu.com|${apt_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Wed, 16 Dec 2026 02:25:49 GMT
ARG REPO_CHANNEL=stable
# Wed, 16 Dec 2026 02:25:49 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Wed, 16 Dec 2026 02:25:49 GMT
ARG VERSION=26.3.77.6
# Wed, 16 Dec 2026 02:25:49 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Wed, 16 Dec 2026 02:26:14 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.77.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:26:14 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.77.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:26:15 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.77.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Wed, 16 Dec 2026 02:26:15 GMT
ENV LANG=en_US.UTF-8
# Wed, 16 Dec 2026 02:26:15 GMT
ENV TZ=UTC
# Wed, 16 Dec 2026 02:26:15 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.77.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 02:26:15 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Wed, 16 Dec 2026 02:26:15 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:26:15 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Wed, 16 Dec 2026 02:26:15 GMT
VOLUME [/var/lib/clickhouse]
# Wed, 16 Dec 2026 02:26:15 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Wed, 16 Dec 2026 02:26:15 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:c9d5474fbbdf42c1b4618ae53b4ed8653f0d60cf1e3bc0f062290a0c717df00a`  
		Last Modified: Mon, 14 Dec 2026 21:35:32 GMT  
		Size: 29.9 MB (29877208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5624bfc544575e26dc8a7c224d794a837f89c9fa862b26daeab72527073e34df`  
		Last Modified: Wed, 16 Dec 2026 02:26:38 GMT  
		Size: 7.5 MB (7533269 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6c82d5e8dd6b026db945ca8f8e3a307e4f498932d3410f42b31a4e3c2151e01c`  
		Last Modified: Wed, 16 Dec 2026 02:26:42 GMT  
		Size: 231.0 MB (230964221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d78d38b73c5c267fd317c38847c062ec270727588799248f856c6cd288db5b52`  
		Last Modified: Wed, 16 Dec 2026 02:26:38 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:56d2f5763b389fbca7473e759c7e8e11db21a2cf5fc0f8c2c32497b9c4879f57`  
		Last Modified: Wed, 16 Dec 2026 02:26:38 GMT  
		Size: 865.7 KB (865747 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:672c09a283997ce4a2dddce364004f2eadf5e1e1b1937229ed5d84ffaa40221c`  
		Last Modified: Wed, 16 Dec 2026 02:26:39 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9e25e636f8fdcf07ae7303be9350d7404a685af4d3f2401655a4117105bd0aba`  
		Last Modified: Wed, 16 Dec 2026 02:26:39 GMT  
		Size: 361.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:590dccd8d65eacd80963349135926f0bada428772f12a3554de7c02775ebb2d4`  
		Last Modified: Wed, 16 Dec 2026 02:26:40 GMT  
		Size: 3.6 KB (3638 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.3` - unknown; unknown

```console
$ docker pull clickhouse@sha256:e64330d599fbfc1649d29f4cc1eb3beb1058b33b4a7c5afc6d9aca5d3886ddbd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **26.2 KB (26224 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:957c5c3bcb6e93f06891f2ae0f4cc6d2222e71700deba85c39bca01009844ec0`

```dockerfile
```

-	Layers:
	-	`sha256:04484a06453f3a29edc0c701eec4ae77253f4f52a247468c761f62c60bb6141f`  
		Last Modified: Wed, 16 Dec 2026 02:26:38 GMT  
		Size: 26.2 KB (26224 bytes)  
		MIME: application/vnd.in-toto+json

### `clickhouse:26.3` - linux; arm64 variant v8

```console
$ docker pull clickhouse@sha256:87a96fee1990ca2892216525ddec6614ed59e2c9dd133bf9d50e9eb3cac2757c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **251.6 MB (251619028 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:61294a6eeb50089911bf8d944d5eaefbca518199eae6b866b217f8f97467c152`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Mon, 14 Dec 2026 20:15:56 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:15:56 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:15:56 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:15:59 GMT
ADD file:99e6c8f4e8aecfe6da8f9637b2dae462ccb9c9596be91df01e01805e76a7057f in / 
# Mon, 14 Dec 2026 20:15:59 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:26:15 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Wed, 16 Dec 2026 02:26:15 GMT
ARG apt_archive=http://archive.ubuntu.com
# Wed, 16 Dec 2026 02:26:15 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com
RUN sed -i "s|http://archive.ubuntu.com|${apt_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Wed, 16 Dec 2026 02:26:15 GMT
ARG REPO_CHANNEL=stable
# Wed, 16 Dec 2026 02:26:15 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Wed, 16 Dec 2026 02:26:15 GMT
ARG VERSION=26.3.77.6
# Wed, 16 Dec 2026 02:26:15 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Wed, 16 Dec 2026 02:26:42 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.77.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:26:42 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.77.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:26:44 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.77.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Wed, 16 Dec 2026 02:26:44 GMT
ENV LANG=en_US.UTF-8
# Wed, 16 Dec 2026 02:26:44 GMT
ENV TZ=UTC
# Wed, 16 Dec 2026 02:26:44 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.77.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 02:26:44 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Wed, 16 Dec 2026 02:26:44 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:26:44 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Wed, 16 Dec 2026 02:26:44 GMT
VOLUME [/var/lib/clickhouse]
# Wed, 16 Dec 2026 02:26:44 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Wed, 16 Dec 2026 02:26:44 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:1d0ec1f7c4a7b50234a6cedf102270d045d296c725dcb79cb445006d136a81a1`  
		Last Modified: Mon, 14 Dec 2026 21:35:39 GMT  
		Size: 27.8 MB (27810367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:53ce7c97ceb5bc85f2de327cfbd52845a6a6e1090ce7cf42f9105657053b238a`  
		Last Modified: Wed, 16 Dec 2026 02:27:06 GMT  
		Size: 7.5 MB (7515520 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:635ef4b19ff54c7b0be015d71fa678aa86be2cb77f54c11b540005324424ab01`  
		Last Modified: Wed, 16 Dec 2026 02:27:10 GMT  
		Size: 215.4 MB (215423090 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ca93df5cbde097900fea4726f011cf18ffbb0cb1150c91e14af538983274732f`  
		Last Modified: Wed, 16 Dec 2026 02:27:06 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2c451e31121f2a0cd847c97476c70146f811fed0f5356784222d2e3b9f24c7ed`  
		Last Modified: Wed, 16 Dec 2026 02:27:06 GMT  
		Size: 865.8 KB (865753 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:97c8c42d232985f823f1bb22170e03870b8f7ec9a79dec2fdaa1491394244b94`  
		Last Modified: Wed, 16 Dec 2026 02:27:07 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:75d327d283a28e58547d23acf26e56a32447f2064fa2255b76cacdf822dd3963`  
		Last Modified: Wed, 16 Dec 2026 02:27:07 GMT  
		Size: 361.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:56ff41e584cf1cd09e5dff13a4f7071e7167d16f574a5f0cd820033e50b08da3`  
		Last Modified: Wed, 16 Dec 2026 02:27:07 GMT  
		Size: 3.6 KB (3636 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.3` - unknown; unknown

```console
$ docker pull clickhouse@sha256:db93c480817221323ddc5df5465c4dfe87a98408840c4202df9c31d9921bcc74
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **26.4 KB (26412 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f7eda006fbdc011ce626d4eaf2b6813840eeed1c06706f504ee082777b0a771e`

```dockerfile
```

-	Layers:
	-	`sha256:72973349cefdea715a34b1c5a70a35d3b8df995872b62b7f499f887b53eccd2d`  
		Last Modified: Wed, 16 Dec 2026 02:27:06 GMT  
		Size: 26.4 KB (26412 bytes)  
		MIME: application/vnd.in-toto+json

## `clickhouse:26.3-jammy`

```console
$ docker pull clickhouse@sha256:d27ad63880a9959939df2995f2172bfc7dbdd3ec25a77eef0ca1c88630e1c9a3
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `clickhouse:26.3-jammy` - linux; amd64

```console
$ docker pull clickhouse@sha256:de7f259c6e8667bc0b3516f367f2916b0295817c36fe2f091357085663c1d24a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **269.2 MB (269244745 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cfe8fd497f956717b46d3d586069b9e1f21eba9b956cf6fd2e8e9f3d9cc8443d`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Mon, 14 Dec 2026 20:14:08 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:14:08 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:14:08 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:14:13 GMT
ADD file:ce53e00103d03b64ec318929664474576ed41d42faedfc5e39176cabf8dedb07 in / 
# Mon, 14 Dec 2026 20:14:13 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:25:49 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Wed, 16 Dec 2026 02:25:49 GMT
ARG apt_archive=http://archive.ubuntu.com
# Wed, 16 Dec 2026 02:25:49 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com
RUN sed -i "s|http://archive.ubuntu.com|${apt_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Wed, 16 Dec 2026 02:25:49 GMT
ARG REPO_CHANNEL=stable
# Wed, 16 Dec 2026 02:25:49 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Wed, 16 Dec 2026 02:25:49 GMT
ARG VERSION=26.3.77.6
# Wed, 16 Dec 2026 02:25:49 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Wed, 16 Dec 2026 02:26:14 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.77.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:26:14 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.77.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:26:15 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.77.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Wed, 16 Dec 2026 02:26:15 GMT
ENV LANG=en_US.UTF-8
# Wed, 16 Dec 2026 02:26:15 GMT
ENV TZ=UTC
# Wed, 16 Dec 2026 02:26:15 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.77.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 02:26:15 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Wed, 16 Dec 2026 02:26:15 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:26:15 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Wed, 16 Dec 2026 02:26:15 GMT
VOLUME [/var/lib/clickhouse]
# Wed, 16 Dec 2026 02:26:15 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Wed, 16 Dec 2026 02:26:15 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:c9d5474fbbdf42c1b4618ae53b4ed8653f0d60cf1e3bc0f062290a0c717df00a`  
		Last Modified: Mon, 14 Dec 2026 21:35:32 GMT  
		Size: 29.9 MB (29877208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5624bfc544575e26dc8a7c224d794a837f89c9fa862b26daeab72527073e34df`  
		Last Modified: Wed, 16 Dec 2026 02:26:38 GMT  
		Size: 7.5 MB (7533269 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6c82d5e8dd6b026db945ca8f8e3a307e4f498932d3410f42b31a4e3c2151e01c`  
		Last Modified: Wed, 16 Dec 2026 02:26:42 GMT  
		Size: 231.0 MB (230964221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d78d38b73c5c267fd317c38847c062ec270727588799248f856c6cd288db5b52`  
		Last Modified: Wed, 16 Dec 2026 02:26:38 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:56d2f5763b389fbca7473e759c7e8e11db21a2cf5fc0f8c2c32497b9c4879f57`  
		Last Modified: Wed, 16 Dec 2026 02:26:38 GMT  
		Size: 865.7 KB (865747 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:672c09a283997ce4a2dddce364004f2eadf5e1e1b1937229ed5d84ffaa40221c`  
		Last Modified: Wed, 16 Dec 2026 02:26:39 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9e25e636f8fdcf07ae7303be9350d7404a685af4d3f2401655a4117105bd0aba`  
		Last Modified: Wed, 16 Dec 2026 02:26:39 GMT  
		Size: 361.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:590dccd8d65eacd80963349135926f0bada428772f12a3554de7c02775ebb2d4`  
		Last Modified: Wed, 16 Dec 2026 02:26:40 GMT  
		Size: 3.6 KB (3638 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.3-jammy` - unknown; unknown

```console
$ docker pull clickhouse@sha256:e64330d599fbfc1649d29f4cc1eb3beb1058b33b4a7c5afc6d9aca5d3886ddbd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **26.2 KB (26224 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:957c5c3bcb6e93f06891f2ae0f4cc6d2222e71700deba85c39bca01009844ec0`

```dockerfile
```

-	Layers:
	-	`sha256:04484a06453f3a29edc0c701eec4ae77253f4f52a247468c761f62c60bb6141f`  
		Last Modified: Wed, 16 Dec 2026 02:26:38 GMT  
		Size: 26.2 KB (26224 bytes)  
		MIME: application/vnd.in-toto+json

### `clickhouse:26.3-jammy` - linux; arm64 variant v8

```console
$ docker pull clickhouse@sha256:87a96fee1990ca2892216525ddec6614ed59e2c9dd133bf9d50e9eb3cac2757c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **251.6 MB (251619028 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:61294a6eeb50089911bf8d944d5eaefbca518199eae6b866b217f8f97467c152`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Mon, 14 Dec 2026 20:15:56 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:15:56 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:15:56 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:15:59 GMT
ADD file:99e6c8f4e8aecfe6da8f9637b2dae462ccb9c9596be91df01e01805e76a7057f in / 
# Mon, 14 Dec 2026 20:15:59 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:26:15 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Wed, 16 Dec 2026 02:26:15 GMT
ARG apt_archive=http://archive.ubuntu.com
# Wed, 16 Dec 2026 02:26:15 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com
RUN sed -i "s|http://archive.ubuntu.com|${apt_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Wed, 16 Dec 2026 02:26:15 GMT
ARG REPO_CHANNEL=stable
# Wed, 16 Dec 2026 02:26:15 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Wed, 16 Dec 2026 02:26:15 GMT
ARG VERSION=26.3.77.6
# Wed, 16 Dec 2026 02:26:15 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Wed, 16 Dec 2026 02:26:42 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.77.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:26:42 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.77.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:26:44 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.77.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Wed, 16 Dec 2026 02:26:44 GMT
ENV LANG=en_US.UTF-8
# Wed, 16 Dec 2026 02:26:44 GMT
ENV TZ=UTC
# Wed, 16 Dec 2026 02:26:44 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.77.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 02:26:44 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Wed, 16 Dec 2026 02:26:44 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:26:44 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Wed, 16 Dec 2026 02:26:44 GMT
VOLUME [/var/lib/clickhouse]
# Wed, 16 Dec 2026 02:26:44 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Wed, 16 Dec 2026 02:26:44 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:1d0ec1f7c4a7b50234a6cedf102270d045d296c725dcb79cb445006d136a81a1`  
		Last Modified: Mon, 14 Dec 2026 21:35:39 GMT  
		Size: 27.8 MB (27810367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:53ce7c97ceb5bc85f2de327cfbd52845a6a6e1090ce7cf42f9105657053b238a`  
		Last Modified: Wed, 16 Dec 2026 02:27:06 GMT  
		Size: 7.5 MB (7515520 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:635ef4b19ff54c7b0be015d71fa678aa86be2cb77f54c11b540005324424ab01`  
		Last Modified: Wed, 16 Dec 2026 02:27:10 GMT  
		Size: 215.4 MB (215423090 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ca93df5cbde097900fea4726f011cf18ffbb0cb1150c91e14af538983274732f`  
		Last Modified: Wed, 16 Dec 2026 02:27:06 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2c451e31121f2a0cd847c97476c70146f811fed0f5356784222d2e3b9f24c7ed`  
		Last Modified: Wed, 16 Dec 2026 02:27:06 GMT  
		Size: 865.8 KB (865753 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:97c8c42d232985f823f1bb22170e03870b8f7ec9a79dec2fdaa1491394244b94`  
		Last Modified: Wed, 16 Dec 2026 02:27:07 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:75d327d283a28e58547d23acf26e56a32447f2064fa2255b76cacdf822dd3963`  
		Last Modified: Wed, 16 Dec 2026 02:27:07 GMT  
		Size: 361.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:56ff41e584cf1cd09e5dff13a4f7071e7167d16f574a5f0cd820033e50b08da3`  
		Last Modified: Wed, 16 Dec 2026 02:27:07 GMT  
		Size: 3.6 KB (3636 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.3-jammy` - unknown; unknown

```console
$ docker pull clickhouse@sha256:db93c480817221323ddc5df5465c4dfe87a98408840c4202df9c31d9921bcc74
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **26.4 KB (26412 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f7eda006fbdc011ce626d4eaf2b6813840eeed1c06706f504ee082777b0a771e`

```dockerfile
```

-	Layers:
	-	`sha256:72973349cefdea715a34b1c5a70a35d3b8df995872b62b7f499f887b53eccd2d`  
		Last Modified: Wed, 16 Dec 2026 02:27:06 GMT  
		Size: 26.4 KB (26412 bytes)  
		MIME: application/vnd.in-toto+json

## `clickhouse:26.3.77`

```console
$ docker pull clickhouse@sha256:d27ad63880a9959939df2995f2172bfc7dbdd3ec25a77eef0ca1c88630e1c9a3
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `clickhouse:26.3.77` - linux; amd64

```console
$ docker pull clickhouse@sha256:de7f259c6e8667bc0b3516f367f2916b0295817c36fe2f091357085663c1d24a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **269.2 MB (269244745 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cfe8fd497f956717b46d3d586069b9e1f21eba9b956cf6fd2e8e9f3d9cc8443d`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Mon, 14 Dec 2026 20:14:08 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:14:08 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:14:08 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:14:13 GMT
ADD file:ce53e00103d03b64ec318929664474576ed41d42faedfc5e39176cabf8dedb07 in / 
# Mon, 14 Dec 2026 20:14:13 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:25:49 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Wed, 16 Dec 2026 02:25:49 GMT
ARG apt_archive=http://archive.ubuntu.com
# Wed, 16 Dec 2026 02:25:49 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com
RUN sed -i "s|http://archive.ubuntu.com|${apt_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Wed, 16 Dec 2026 02:25:49 GMT
ARG REPO_CHANNEL=stable
# Wed, 16 Dec 2026 02:25:49 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Wed, 16 Dec 2026 02:25:49 GMT
ARG VERSION=26.3.77.6
# Wed, 16 Dec 2026 02:25:49 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Wed, 16 Dec 2026 02:26:14 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.77.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:26:14 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.77.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:26:15 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.77.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Wed, 16 Dec 2026 02:26:15 GMT
ENV LANG=en_US.UTF-8
# Wed, 16 Dec 2026 02:26:15 GMT
ENV TZ=UTC
# Wed, 16 Dec 2026 02:26:15 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.77.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 02:26:15 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Wed, 16 Dec 2026 02:26:15 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:26:15 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Wed, 16 Dec 2026 02:26:15 GMT
VOLUME [/var/lib/clickhouse]
# Wed, 16 Dec 2026 02:26:15 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Wed, 16 Dec 2026 02:26:15 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:c9d5474fbbdf42c1b4618ae53b4ed8653f0d60cf1e3bc0f062290a0c717df00a`  
		Last Modified: Mon, 14 Dec 2026 21:35:32 GMT  
		Size: 29.9 MB (29877208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5624bfc544575e26dc8a7c224d794a837f89c9fa862b26daeab72527073e34df`  
		Last Modified: Wed, 16 Dec 2026 02:26:38 GMT  
		Size: 7.5 MB (7533269 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6c82d5e8dd6b026db945ca8f8e3a307e4f498932d3410f42b31a4e3c2151e01c`  
		Last Modified: Wed, 16 Dec 2026 02:26:42 GMT  
		Size: 231.0 MB (230964221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d78d38b73c5c267fd317c38847c062ec270727588799248f856c6cd288db5b52`  
		Last Modified: Wed, 16 Dec 2026 02:26:38 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:56d2f5763b389fbca7473e759c7e8e11db21a2cf5fc0f8c2c32497b9c4879f57`  
		Last Modified: Wed, 16 Dec 2026 02:26:38 GMT  
		Size: 865.7 KB (865747 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:672c09a283997ce4a2dddce364004f2eadf5e1e1b1937229ed5d84ffaa40221c`  
		Last Modified: Wed, 16 Dec 2026 02:26:39 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9e25e636f8fdcf07ae7303be9350d7404a685af4d3f2401655a4117105bd0aba`  
		Last Modified: Wed, 16 Dec 2026 02:26:39 GMT  
		Size: 361.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:590dccd8d65eacd80963349135926f0bada428772f12a3554de7c02775ebb2d4`  
		Last Modified: Wed, 16 Dec 2026 02:26:40 GMT  
		Size: 3.6 KB (3638 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.3.77` - unknown; unknown

```console
$ docker pull clickhouse@sha256:e64330d599fbfc1649d29f4cc1eb3beb1058b33b4a7c5afc6d9aca5d3886ddbd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **26.2 KB (26224 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:957c5c3bcb6e93f06891f2ae0f4cc6d2222e71700deba85c39bca01009844ec0`

```dockerfile
```

-	Layers:
	-	`sha256:04484a06453f3a29edc0c701eec4ae77253f4f52a247468c761f62c60bb6141f`  
		Last Modified: Wed, 16 Dec 2026 02:26:38 GMT  
		Size: 26.2 KB (26224 bytes)  
		MIME: application/vnd.in-toto+json

### `clickhouse:26.3.77` - linux; arm64 variant v8

```console
$ docker pull clickhouse@sha256:87a96fee1990ca2892216525ddec6614ed59e2c9dd133bf9d50e9eb3cac2757c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **251.6 MB (251619028 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:61294a6eeb50089911bf8d944d5eaefbca518199eae6b866b217f8f97467c152`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Mon, 14 Dec 2026 20:15:56 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:15:56 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:15:56 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:15:59 GMT
ADD file:99e6c8f4e8aecfe6da8f9637b2dae462ccb9c9596be91df01e01805e76a7057f in / 
# Mon, 14 Dec 2026 20:15:59 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:26:15 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Wed, 16 Dec 2026 02:26:15 GMT
ARG apt_archive=http://archive.ubuntu.com
# Wed, 16 Dec 2026 02:26:15 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com
RUN sed -i "s|http://archive.ubuntu.com|${apt_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Wed, 16 Dec 2026 02:26:15 GMT
ARG REPO_CHANNEL=stable
# Wed, 16 Dec 2026 02:26:15 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Wed, 16 Dec 2026 02:26:15 GMT
ARG VERSION=26.3.77.6
# Wed, 16 Dec 2026 02:26:15 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Wed, 16 Dec 2026 02:26:42 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.77.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:26:42 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.77.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:26:44 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.77.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Wed, 16 Dec 2026 02:26:44 GMT
ENV LANG=en_US.UTF-8
# Wed, 16 Dec 2026 02:26:44 GMT
ENV TZ=UTC
# Wed, 16 Dec 2026 02:26:44 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.77.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 02:26:44 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Wed, 16 Dec 2026 02:26:44 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:26:44 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Wed, 16 Dec 2026 02:26:44 GMT
VOLUME [/var/lib/clickhouse]
# Wed, 16 Dec 2026 02:26:44 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Wed, 16 Dec 2026 02:26:44 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:1d0ec1f7c4a7b50234a6cedf102270d045d296c725dcb79cb445006d136a81a1`  
		Last Modified: Mon, 14 Dec 2026 21:35:39 GMT  
		Size: 27.8 MB (27810367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:53ce7c97ceb5bc85f2de327cfbd52845a6a6e1090ce7cf42f9105657053b238a`  
		Last Modified: Wed, 16 Dec 2026 02:27:06 GMT  
		Size: 7.5 MB (7515520 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:635ef4b19ff54c7b0be015d71fa678aa86be2cb77f54c11b540005324424ab01`  
		Last Modified: Wed, 16 Dec 2026 02:27:10 GMT  
		Size: 215.4 MB (215423090 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ca93df5cbde097900fea4726f011cf18ffbb0cb1150c91e14af538983274732f`  
		Last Modified: Wed, 16 Dec 2026 02:27:06 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2c451e31121f2a0cd847c97476c70146f811fed0f5356784222d2e3b9f24c7ed`  
		Last Modified: Wed, 16 Dec 2026 02:27:06 GMT  
		Size: 865.8 KB (865753 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:97c8c42d232985f823f1bb22170e03870b8f7ec9a79dec2fdaa1491394244b94`  
		Last Modified: Wed, 16 Dec 2026 02:27:07 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:75d327d283a28e58547d23acf26e56a32447f2064fa2255b76cacdf822dd3963`  
		Last Modified: Wed, 16 Dec 2026 02:27:07 GMT  
		Size: 361.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:56ff41e584cf1cd09e5dff13a4f7071e7167d16f574a5f0cd820033e50b08da3`  
		Last Modified: Wed, 16 Dec 2026 02:27:07 GMT  
		Size: 3.6 KB (3636 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.3.77` - unknown; unknown

```console
$ docker pull clickhouse@sha256:db93c480817221323ddc5df5465c4dfe87a98408840c4202df9c31d9921bcc74
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **26.4 KB (26412 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f7eda006fbdc011ce626d4eaf2b6813840eeed1c06706f504ee082777b0a771e`

```dockerfile
```

-	Layers:
	-	`sha256:72973349cefdea715a34b1c5a70a35d3b8df995872b62b7f499f887b53eccd2d`  
		Last Modified: Wed, 16 Dec 2026 02:27:06 GMT  
		Size: 26.4 KB (26412 bytes)  
		MIME: application/vnd.in-toto+json

## `clickhouse:26.3.77-jammy`

```console
$ docker pull clickhouse@sha256:d27ad63880a9959939df2995f2172bfc7dbdd3ec25a77eef0ca1c88630e1c9a3
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `clickhouse:26.3.77-jammy` - linux; amd64

```console
$ docker pull clickhouse@sha256:de7f259c6e8667bc0b3516f367f2916b0295817c36fe2f091357085663c1d24a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **269.2 MB (269244745 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cfe8fd497f956717b46d3d586069b9e1f21eba9b956cf6fd2e8e9f3d9cc8443d`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Mon, 14 Dec 2026 20:14:08 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:14:08 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:14:08 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:14:13 GMT
ADD file:ce53e00103d03b64ec318929664474576ed41d42faedfc5e39176cabf8dedb07 in / 
# Mon, 14 Dec 2026 20:14:13 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:25:49 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Wed, 16 Dec 2026 02:25:49 GMT
ARG apt_archive=http://archive.ubuntu.com
# Wed, 16 Dec 2026 02:25:49 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com
RUN sed -i "s|http://archive.ubuntu.com|${apt_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Wed, 16 Dec 2026 02:25:49 GMT
ARG REPO_CHANNEL=stable
# Wed, 16 Dec 2026 02:25:49 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Wed, 16 Dec 2026 02:25:49 GMT
ARG VERSION=26.3.77.6
# Wed, 16 Dec 2026 02:25:49 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Wed, 16 Dec 2026 02:26:14 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.77.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:26:14 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.77.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:26:15 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.77.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Wed, 16 Dec 2026 02:26:15 GMT
ENV LANG=en_US.UTF-8
# Wed, 16 Dec 2026 02:26:15 GMT
ENV TZ=UTC
# Wed, 16 Dec 2026 02:26:15 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.77.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 02:26:15 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Wed, 16 Dec 2026 02:26:15 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:26:15 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Wed, 16 Dec 2026 02:26:15 GMT
VOLUME [/var/lib/clickhouse]
# Wed, 16 Dec 2026 02:26:15 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Wed, 16 Dec 2026 02:26:15 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:c9d5474fbbdf42c1b4618ae53b4ed8653f0d60cf1e3bc0f062290a0c717df00a`  
		Last Modified: Mon, 14 Dec 2026 21:35:32 GMT  
		Size: 29.9 MB (29877208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5624bfc544575e26dc8a7c224d794a837f89c9fa862b26daeab72527073e34df`  
		Last Modified: Wed, 16 Dec 2026 02:26:38 GMT  
		Size: 7.5 MB (7533269 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6c82d5e8dd6b026db945ca8f8e3a307e4f498932d3410f42b31a4e3c2151e01c`  
		Last Modified: Wed, 16 Dec 2026 02:26:42 GMT  
		Size: 231.0 MB (230964221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d78d38b73c5c267fd317c38847c062ec270727588799248f856c6cd288db5b52`  
		Last Modified: Wed, 16 Dec 2026 02:26:38 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:56d2f5763b389fbca7473e759c7e8e11db21a2cf5fc0f8c2c32497b9c4879f57`  
		Last Modified: Wed, 16 Dec 2026 02:26:38 GMT  
		Size: 865.7 KB (865747 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:672c09a283997ce4a2dddce364004f2eadf5e1e1b1937229ed5d84ffaa40221c`  
		Last Modified: Wed, 16 Dec 2026 02:26:39 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9e25e636f8fdcf07ae7303be9350d7404a685af4d3f2401655a4117105bd0aba`  
		Last Modified: Wed, 16 Dec 2026 02:26:39 GMT  
		Size: 361.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:590dccd8d65eacd80963349135926f0bada428772f12a3554de7c02775ebb2d4`  
		Last Modified: Wed, 16 Dec 2026 02:26:40 GMT  
		Size: 3.6 KB (3638 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.3.77-jammy` - unknown; unknown

```console
$ docker pull clickhouse@sha256:e64330d599fbfc1649d29f4cc1eb3beb1058b33b4a7c5afc6d9aca5d3886ddbd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **26.2 KB (26224 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:957c5c3bcb6e93f06891f2ae0f4cc6d2222e71700deba85c39bca01009844ec0`

```dockerfile
```

-	Layers:
	-	`sha256:04484a06453f3a29edc0c701eec4ae77253f4f52a247468c761f62c60bb6141f`  
		Last Modified: Wed, 16 Dec 2026 02:26:38 GMT  
		Size: 26.2 KB (26224 bytes)  
		MIME: application/vnd.in-toto+json

### `clickhouse:26.3.77-jammy` - linux; arm64 variant v8

```console
$ docker pull clickhouse@sha256:87a96fee1990ca2892216525ddec6614ed59e2c9dd133bf9d50e9eb3cac2757c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **251.6 MB (251619028 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:61294a6eeb50089911bf8d944d5eaefbca518199eae6b866b217f8f97467c152`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Mon, 14 Dec 2026 20:15:56 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:15:56 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:15:56 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:15:59 GMT
ADD file:99e6c8f4e8aecfe6da8f9637b2dae462ccb9c9596be91df01e01805e76a7057f in / 
# Mon, 14 Dec 2026 20:15:59 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:26:15 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Wed, 16 Dec 2026 02:26:15 GMT
ARG apt_archive=http://archive.ubuntu.com
# Wed, 16 Dec 2026 02:26:15 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com
RUN sed -i "s|http://archive.ubuntu.com|${apt_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Wed, 16 Dec 2026 02:26:15 GMT
ARG REPO_CHANNEL=stable
# Wed, 16 Dec 2026 02:26:15 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Wed, 16 Dec 2026 02:26:15 GMT
ARG VERSION=26.3.77.6
# Wed, 16 Dec 2026 02:26:15 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Wed, 16 Dec 2026 02:26:42 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.77.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:26:42 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.77.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:26:44 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.77.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Wed, 16 Dec 2026 02:26:44 GMT
ENV LANG=en_US.UTF-8
# Wed, 16 Dec 2026 02:26:44 GMT
ENV TZ=UTC
# Wed, 16 Dec 2026 02:26:44 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.77.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 02:26:44 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Wed, 16 Dec 2026 02:26:44 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:26:44 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Wed, 16 Dec 2026 02:26:44 GMT
VOLUME [/var/lib/clickhouse]
# Wed, 16 Dec 2026 02:26:44 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Wed, 16 Dec 2026 02:26:44 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:1d0ec1f7c4a7b50234a6cedf102270d045d296c725dcb79cb445006d136a81a1`  
		Last Modified: Mon, 14 Dec 2026 21:35:39 GMT  
		Size: 27.8 MB (27810367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:53ce7c97ceb5bc85f2de327cfbd52845a6a6e1090ce7cf42f9105657053b238a`  
		Last Modified: Wed, 16 Dec 2026 02:27:06 GMT  
		Size: 7.5 MB (7515520 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:635ef4b19ff54c7b0be015d71fa678aa86be2cb77f54c11b540005324424ab01`  
		Last Modified: Wed, 16 Dec 2026 02:27:10 GMT  
		Size: 215.4 MB (215423090 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ca93df5cbde097900fea4726f011cf18ffbb0cb1150c91e14af538983274732f`  
		Last Modified: Wed, 16 Dec 2026 02:27:06 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2c451e31121f2a0cd847c97476c70146f811fed0f5356784222d2e3b9f24c7ed`  
		Last Modified: Wed, 16 Dec 2026 02:27:06 GMT  
		Size: 865.8 KB (865753 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:97c8c42d232985f823f1bb22170e03870b8f7ec9a79dec2fdaa1491394244b94`  
		Last Modified: Wed, 16 Dec 2026 02:27:07 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:75d327d283a28e58547d23acf26e56a32447f2064fa2255b76cacdf822dd3963`  
		Last Modified: Wed, 16 Dec 2026 02:27:07 GMT  
		Size: 361.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:56ff41e584cf1cd09e5dff13a4f7071e7167d16f574a5f0cd820033e50b08da3`  
		Last Modified: Wed, 16 Dec 2026 02:27:07 GMT  
		Size: 3.6 KB (3636 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.3.77-jammy` - unknown; unknown

```console
$ docker pull clickhouse@sha256:db93c480817221323ddc5df5465c4dfe87a98408840c4202df9c31d9921bcc74
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **26.4 KB (26412 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f7eda006fbdc011ce626d4eaf2b6813840eeed1c06706f504ee082777b0a771e`

```dockerfile
```

-	Layers:
	-	`sha256:72973349cefdea715a34b1c5a70a35d3b8df995872b62b7f499f887b53eccd2d`  
		Last Modified: Wed, 16 Dec 2026 02:27:06 GMT  
		Size: 26.4 KB (26412 bytes)  
		MIME: application/vnd.in-toto+json

## `clickhouse:26.3.77.6`

```console
$ docker pull clickhouse@sha256:d27ad63880a9959939df2995f2172bfc7dbdd3ec25a77eef0ca1c88630e1c9a3
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `clickhouse:26.3.77.6` - linux; amd64

```console
$ docker pull clickhouse@sha256:de7f259c6e8667bc0b3516f367f2916b0295817c36fe2f091357085663c1d24a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **269.2 MB (269244745 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cfe8fd497f956717b46d3d586069b9e1f21eba9b956cf6fd2e8e9f3d9cc8443d`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Mon, 14 Dec 2026 20:14:08 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:14:08 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:14:08 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:14:13 GMT
ADD file:ce53e00103d03b64ec318929664474576ed41d42faedfc5e39176cabf8dedb07 in / 
# Mon, 14 Dec 2026 20:14:13 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:25:49 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Wed, 16 Dec 2026 02:25:49 GMT
ARG apt_archive=http://archive.ubuntu.com
# Wed, 16 Dec 2026 02:25:49 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com
RUN sed -i "s|http://archive.ubuntu.com|${apt_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Wed, 16 Dec 2026 02:25:49 GMT
ARG REPO_CHANNEL=stable
# Wed, 16 Dec 2026 02:25:49 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Wed, 16 Dec 2026 02:25:49 GMT
ARG VERSION=26.3.77.6
# Wed, 16 Dec 2026 02:25:49 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Wed, 16 Dec 2026 02:26:14 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.77.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:26:14 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.77.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:26:15 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.77.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Wed, 16 Dec 2026 02:26:15 GMT
ENV LANG=en_US.UTF-8
# Wed, 16 Dec 2026 02:26:15 GMT
ENV TZ=UTC
# Wed, 16 Dec 2026 02:26:15 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.77.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 02:26:15 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Wed, 16 Dec 2026 02:26:15 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:26:15 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Wed, 16 Dec 2026 02:26:15 GMT
VOLUME [/var/lib/clickhouse]
# Wed, 16 Dec 2026 02:26:15 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Wed, 16 Dec 2026 02:26:15 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:c9d5474fbbdf42c1b4618ae53b4ed8653f0d60cf1e3bc0f062290a0c717df00a`  
		Last Modified: Mon, 14 Dec 2026 21:35:32 GMT  
		Size: 29.9 MB (29877208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5624bfc544575e26dc8a7c224d794a837f89c9fa862b26daeab72527073e34df`  
		Last Modified: Wed, 16 Dec 2026 02:26:38 GMT  
		Size: 7.5 MB (7533269 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6c82d5e8dd6b026db945ca8f8e3a307e4f498932d3410f42b31a4e3c2151e01c`  
		Last Modified: Wed, 16 Dec 2026 02:26:42 GMT  
		Size: 231.0 MB (230964221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d78d38b73c5c267fd317c38847c062ec270727588799248f856c6cd288db5b52`  
		Last Modified: Wed, 16 Dec 2026 02:26:38 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:56d2f5763b389fbca7473e759c7e8e11db21a2cf5fc0f8c2c32497b9c4879f57`  
		Last Modified: Wed, 16 Dec 2026 02:26:38 GMT  
		Size: 865.7 KB (865747 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:672c09a283997ce4a2dddce364004f2eadf5e1e1b1937229ed5d84ffaa40221c`  
		Last Modified: Wed, 16 Dec 2026 02:26:39 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9e25e636f8fdcf07ae7303be9350d7404a685af4d3f2401655a4117105bd0aba`  
		Last Modified: Wed, 16 Dec 2026 02:26:39 GMT  
		Size: 361.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:590dccd8d65eacd80963349135926f0bada428772f12a3554de7c02775ebb2d4`  
		Last Modified: Wed, 16 Dec 2026 02:26:40 GMT  
		Size: 3.6 KB (3638 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.3.77.6` - unknown; unknown

```console
$ docker pull clickhouse@sha256:e64330d599fbfc1649d29f4cc1eb3beb1058b33b4a7c5afc6d9aca5d3886ddbd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **26.2 KB (26224 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:957c5c3bcb6e93f06891f2ae0f4cc6d2222e71700deba85c39bca01009844ec0`

```dockerfile
```

-	Layers:
	-	`sha256:04484a06453f3a29edc0c701eec4ae77253f4f52a247468c761f62c60bb6141f`  
		Last Modified: Wed, 16 Dec 2026 02:26:38 GMT  
		Size: 26.2 KB (26224 bytes)  
		MIME: application/vnd.in-toto+json

### `clickhouse:26.3.77.6` - linux; arm64 variant v8

```console
$ docker pull clickhouse@sha256:87a96fee1990ca2892216525ddec6614ed59e2c9dd133bf9d50e9eb3cac2757c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **251.6 MB (251619028 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:61294a6eeb50089911bf8d944d5eaefbca518199eae6b866b217f8f97467c152`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Mon, 14 Dec 2026 20:15:56 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:15:56 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:15:56 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:15:59 GMT
ADD file:99e6c8f4e8aecfe6da8f9637b2dae462ccb9c9596be91df01e01805e76a7057f in / 
# Mon, 14 Dec 2026 20:15:59 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:26:15 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Wed, 16 Dec 2026 02:26:15 GMT
ARG apt_archive=http://archive.ubuntu.com
# Wed, 16 Dec 2026 02:26:15 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com
RUN sed -i "s|http://archive.ubuntu.com|${apt_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Wed, 16 Dec 2026 02:26:15 GMT
ARG REPO_CHANNEL=stable
# Wed, 16 Dec 2026 02:26:15 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Wed, 16 Dec 2026 02:26:15 GMT
ARG VERSION=26.3.77.6
# Wed, 16 Dec 2026 02:26:15 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Wed, 16 Dec 2026 02:26:42 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.77.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:26:42 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.77.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:26:44 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.77.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Wed, 16 Dec 2026 02:26:44 GMT
ENV LANG=en_US.UTF-8
# Wed, 16 Dec 2026 02:26:44 GMT
ENV TZ=UTC
# Wed, 16 Dec 2026 02:26:44 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.77.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 02:26:44 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Wed, 16 Dec 2026 02:26:44 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:26:44 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Wed, 16 Dec 2026 02:26:44 GMT
VOLUME [/var/lib/clickhouse]
# Wed, 16 Dec 2026 02:26:44 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Wed, 16 Dec 2026 02:26:44 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:1d0ec1f7c4a7b50234a6cedf102270d045d296c725dcb79cb445006d136a81a1`  
		Last Modified: Mon, 14 Dec 2026 21:35:39 GMT  
		Size: 27.8 MB (27810367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:53ce7c97ceb5bc85f2de327cfbd52845a6a6e1090ce7cf42f9105657053b238a`  
		Last Modified: Wed, 16 Dec 2026 02:27:06 GMT  
		Size: 7.5 MB (7515520 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:635ef4b19ff54c7b0be015d71fa678aa86be2cb77f54c11b540005324424ab01`  
		Last Modified: Wed, 16 Dec 2026 02:27:10 GMT  
		Size: 215.4 MB (215423090 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ca93df5cbde097900fea4726f011cf18ffbb0cb1150c91e14af538983274732f`  
		Last Modified: Wed, 16 Dec 2026 02:27:06 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2c451e31121f2a0cd847c97476c70146f811fed0f5356784222d2e3b9f24c7ed`  
		Last Modified: Wed, 16 Dec 2026 02:27:06 GMT  
		Size: 865.8 KB (865753 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:97c8c42d232985f823f1bb22170e03870b8f7ec9a79dec2fdaa1491394244b94`  
		Last Modified: Wed, 16 Dec 2026 02:27:07 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:75d327d283a28e58547d23acf26e56a32447f2064fa2255b76cacdf822dd3963`  
		Last Modified: Wed, 16 Dec 2026 02:27:07 GMT  
		Size: 361.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:56ff41e584cf1cd09e5dff13a4f7071e7167d16f574a5f0cd820033e50b08da3`  
		Last Modified: Wed, 16 Dec 2026 02:27:07 GMT  
		Size: 3.6 KB (3636 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.3.77.6` - unknown; unknown

```console
$ docker pull clickhouse@sha256:db93c480817221323ddc5df5465c4dfe87a98408840c4202df9c31d9921bcc74
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **26.4 KB (26412 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f7eda006fbdc011ce626d4eaf2b6813840eeed1c06706f504ee082777b0a771e`

```dockerfile
```

-	Layers:
	-	`sha256:72973349cefdea715a34b1c5a70a35d3b8df995872b62b7f499f887b53eccd2d`  
		Last Modified: Wed, 16 Dec 2026 02:27:06 GMT  
		Size: 26.4 KB (26412 bytes)  
		MIME: application/vnd.in-toto+json

## `clickhouse:26.3.77.6-jammy`

```console
$ docker pull clickhouse@sha256:d27ad63880a9959939df2995f2172bfc7dbdd3ec25a77eef0ca1c88630e1c9a3
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `clickhouse:26.3.77.6-jammy` - linux; amd64

```console
$ docker pull clickhouse@sha256:de7f259c6e8667bc0b3516f367f2916b0295817c36fe2f091357085663c1d24a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **269.2 MB (269244745 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cfe8fd497f956717b46d3d586069b9e1f21eba9b956cf6fd2e8e9f3d9cc8443d`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Mon, 14 Dec 2026 20:14:08 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:14:08 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:14:08 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:14:13 GMT
ADD file:ce53e00103d03b64ec318929664474576ed41d42faedfc5e39176cabf8dedb07 in / 
# Mon, 14 Dec 2026 20:14:13 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:25:49 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Wed, 16 Dec 2026 02:25:49 GMT
ARG apt_archive=http://archive.ubuntu.com
# Wed, 16 Dec 2026 02:25:49 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com
RUN sed -i "s|http://archive.ubuntu.com|${apt_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Wed, 16 Dec 2026 02:25:49 GMT
ARG REPO_CHANNEL=stable
# Wed, 16 Dec 2026 02:25:49 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Wed, 16 Dec 2026 02:25:49 GMT
ARG VERSION=26.3.77.6
# Wed, 16 Dec 2026 02:25:49 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Wed, 16 Dec 2026 02:26:14 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.77.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:26:14 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.77.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:26:15 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.77.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Wed, 16 Dec 2026 02:26:15 GMT
ENV LANG=en_US.UTF-8
# Wed, 16 Dec 2026 02:26:15 GMT
ENV TZ=UTC
# Wed, 16 Dec 2026 02:26:15 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.77.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 02:26:15 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Wed, 16 Dec 2026 02:26:15 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:26:15 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Wed, 16 Dec 2026 02:26:15 GMT
VOLUME [/var/lib/clickhouse]
# Wed, 16 Dec 2026 02:26:15 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Wed, 16 Dec 2026 02:26:15 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:c9d5474fbbdf42c1b4618ae53b4ed8653f0d60cf1e3bc0f062290a0c717df00a`  
		Last Modified: Mon, 14 Dec 2026 21:35:32 GMT  
		Size: 29.9 MB (29877208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5624bfc544575e26dc8a7c224d794a837f89c9fa862b26daeab72527073e34df`  
		Last Modified: Wed, 16 Dec 2026 02:26:38 GMT  
		Size: 7.5 MB (7533269 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6c82d5e8dd6b026db945ca8f8e3a307e4f498932d3410f42b31a4e3c2151e01c`  
		Last Modified: Wed, 16 Dec 2026 02:26:42 GMT  
		Size: 231.0 MB (230964221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d78d38b73c5c267fd317c38847c062ec270727588799248f856c6cd288db5b52`  
		Last Modified: Wed, 16 Dec 2026 02:26:38 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:56d2f5763b389fbca7473e759c7e8e11db21a2cf5fc0f8c2c32497b9c4879f57`  
		Last Modified: Wed, 16 Dec 2026 02:26:38 GMT  
		Size: 865.7 KB (865747 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:672c09a283997ce4a2dddce364004f2eadf5e1e1b1937229ed5d84ffaa40221c`  
		Last Modified: Wed, 16 Dec 2026 02:26:39 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9e25e636f8fdcf07ae7303be9350d7404a685af4d3f2401655a4117105bd0aba`  
		Last Modified: Wed, 16 Dec 2026 02:26:39 GMT  
		Size: 361.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:590dccd8d65eacd80963349135926f0bada428772f12a3554de7c02775ebb2d4`  
		Last Modified: Wed, 16 Dec 2026 02:26:40 GMT  
		Size: 3.6 KB (3638 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.3.77.6-jammy` - unknown; unknown

```console
$ docker pull clickhouse@sha256:e64330d599fbfc1649d29f4cc1eb3beb1058b33b4a7c5afc6d9aca5d3886ddbd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **26.2 KB (26224 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:957c5c3bcb6e93f06891f2ae0f4cc6d2222e71700deba85c39bca01009844ec0`

```dockerfile
```

-	Layers:
	-	`sha256:04484a06453f3a29edc0c701eec4ae77253f4f52a247468c761f62c60bb6141f`  
		Last Modified: Wed, 16 Dec 2026 02:26:38 GMT  
		Size: 26.2 KB (26224 bytes)  
		MIME: application/vnd.in-toto+json

### `clickhouse:26.3.77.6-jammy` - linux; arm64 variant v8

```console
$ docker pull clickhouse@sha256:87a96fee1990ca2892216525ddec6614ed59e2c9dd133bf9d50e9eb3cac2757c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **251.6 MB (251619028 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:61294a6eeb50089911bf8d944d5eaefbca518199eae6b866b217f8f97467c152`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Mon, 14 Dec 2026 20:15:56 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:15:56 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:15:56 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:15:59 GMT
ADD file:99e6c8f4e8aecfe6da8f9637b2dae462ccb9c9596be91df01e01805e76a7057f in / 
# Mon, 14 Dec 2026 20:15:59 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:26:15 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Wed, 16 Dec 2026 02:26:15 GMT
ARG apt_archive=http://archive.ubuntu.com
# Wed, 16 Dec 2026 02:26:15 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com
RUN sed -i "s|http://archive.ubuntu.com|${apt_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Wed, 16 Dec 2026 02:26:15 GMT
ARG REPO_CHANNEL=stable
# Wed, 16 Dec 2026 02:26:15 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Wed, 16 Dec 2026 02:26:15 GMT
ARG VERSION=26.3.77.6
# Wed, 16 Dec 2026 02:26:15 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Wed, 16 Dec 2026 02:26:42 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.77.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:26:42 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.77.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:26:44 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.77.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Wed, 16 Dec 2026 02:26:44 GMT
ENV LANG=en_US.UTF-8
# Wed, 16 Dec 2026 02:26:44 GMT
ENV TZ=UTC
# Wed, 16 Dec 2026 02:26:44 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.77.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 02:26:44 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Wed, 16 Dec 2026 02:26:44 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:26:44 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Wed, 16 Dec 2026 02:26:44 GMT
VOLUME [/var/lib/clickhouse]
# Wed, 16 Dec 2026 02:26:44 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Wed, 16 Dec 2026 02:26:44 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:1d0ec1f7c4a7b50234a6cedf102270d045d296c725dcb79cb445006d136a81a1`  
		Last Modified: Mon, 14 Dec 2026 21:35:39 GMT  
		Size: 27.8 MB (27810367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:53ce7c97ceb5bc85f2de327cfbd52845a6a6e1090ce7cf42f9105657053b238a`  
		Last Modified: Wed, 16 Dec 2026 02:27:06 GMT  
		Size: 7.5 MB (7515520 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:635ef4b19ff54c7b0be015d71fa678aa86be2cb77f54c11b540005324424ab01`  
		Last Modified: Wed, 16 Dec 2026 02:27:10 GMT  
		Size: 215.4 MB (215423090 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ca93df5cbde097900fea4726f011cf18ffbb0cb1150c91e14af538983274732f`  
		Last Modified: Wed, 16 Dec 2026 02:27:06 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2c451e31121f2a0cd847c97476c70146f811fed0f5356784222d2e3b9f24c7ed`  
		Last Modified: Wed, 16 Dec 2026 02:27:06 GMT  
		Size: 865.8 KB (865753 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:97c8c42d232985f823f1bb22170e03870b8f7ec9a79dec2fdaa1491394244b94`  
		Last Modified: Wed, 16 Dec 2026 02:27:07 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:75d327d283a28e58547d23acf26e56a32447f2064fa2255b76cacdf822dd3963`  
		Last Modified: Wed, 16 Dec 2026 02:27:07 GMT  
		Size: 361.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:56ff41e584cf1cd09e5dff13a4f7071e7167d16f574a5f0cd820033e50b08da3`  
		Last Modified: Wed, 16 Dec 2026 02:27:07 GMT  
		Size: 3.6 KB (3636 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.3.77.6-jammy` - unknown; unknown

```console
$ docker pull clickhouse@sha256:db93c480817221323ddc5df5465c4dfe87a98408840c4202df9c31d9921bcc74
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **26.4 KB (26412 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f7eda006fbdc011ce626d4eaf2b6813840eeed1c06706f504ee082777b0a771e`

```dockerfile
```

-	Layers:
	-	`sha256:72973349cefdea715a34b1c5a70a35d3b8df995872b62b7f499f887b53eccd2d`  
		Last Modified: Wed, 16 Dec 2026 02:27:06 GMT  
		Size: 26.4 KB (26412 bytes)  
		MIME: application/vnd.in-toto+json

## `clickhouse:26.8`

```console
$ docker pull clickhouse@sha256:c23667d740a2858fd26033303d9bde4cda06b21cb7ba439aa841fd7613069793
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `clickhouse:26.8` - linux; amd64

```console
$ docker pull clickhouse@sha256:fc3a7e2d09963f3047843ee834ca0fc83bc0558b66af80b0a613b766ccb3312c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **280.8 MB (280812139 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6e766a3dc75f9e85efce53f3af169377c127f2e97699a1646cc5770506be2680`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Mon, 14 Dec 2026 20:14:08 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:14:08 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:14:08 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:14:13 GMT
ADD file:ce53e00103d03b64ec318929664474576ed41d42faedfc5e39176cabf8dedb07 in / 
# Mon, 14 Dec 2026 20:14:13 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:25:44 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Wed, 16 Dec 2026 02:25:44 GMT
ARG apt_archive=http://archive.ubuntu.com
# Wed, 16 Dec 2026 02:25:44 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Wed, 16 Dec 2026 02:25:44 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Wed, 16 Dec 2026 02:25:44 GMT
ARG REPO_CHANNEL=stable
# Wed, 16 Dec 2026 02:25:44 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Wed, 16 Dec 2026 02:25:44 GMT
ARG VERSION=26.8.61.11
# Wed, 16 Dec 2026 02:25:44 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Wed, 16 Dec 2026 02:26:11 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.61.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:26:11 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.61.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:26:12 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.61.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Wed, 16 Dec 2026 02:26:12 GMT
ENV LANG=en_US.UTF-8
# Wed, 16 Dec 2026 02:26:12 GMT
ENV TZ=UTC
# Wed, 16 Dec 2026 02:26:13 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.61.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 02:26:13 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Wed, 16 Dec 2026 02:26:13 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:26:13 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Wed, 16 Dec 2026 02:26:13 GMT
VOLUME [/var/lib/clickhouse]
# Wed, 16 Dec 2026 02:26:13 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Wed, 16 Dec 2026 02:26:13 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:c9d5474fbbdf42c1b4618ae53b4ed8653f0d60cf1e3bc0f062290a0c717df00a`  
		Last Modified: Mon, 14 Dec 2026 21:35:32 GMT  
		Size: 29.9 MB (29877208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:400709a5617ec2bf3f01d729fa227b03f863f2434f2d06ea3755624a5144abef`  
		Last Modified: Wed, 16 Dec 2026 02:26:39 GMT  
		Size: 7.5 MB (7533285 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24c9a774aea677c10cdb586ad563f4dd693485836f53da9a091e052d78e67cf8`  
		Last Modified: Wed, 16 Dec 2026 02:26:43 GMT  
		Size: 242.5 MB (242531591 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c336f6a3eba968c8c96ad2669c1bd5ad4a981a144fde6e895c7885f597d66fb9`  
		Last Modified: Wed, 16 Dec 2026 02:26:38 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9b337f8b79c6a5303435b4c1e2ca3a3c2de72fa871d966c85c7d75025b42f989`  
		Last Modified: Wed, 16 Dec 2026 02:26:39 GMT  
		Size: 865.8 KB (865752 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5a33862e8c8f46d429384b7d1ce299bd4c77e1dc0d55ad43f9f29d397ba6a0c3`  
		Last Modified: Wed, 16 Dec 2026 02:26:40 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b08c2546d653d221d2244c2ec90b62c4107a3bc5075332cb70b33d5c6b7a4b38`  
		Last Modified: Wed, 16 Dec 2026 02:26:40 GMT  
		Size: 364.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:db8791407b3a2ae84d083541d13f20fadb9eccc818b2350032e2c67fcb2cd96d`  
		Last Modified: Wed, 16 Dec 2026 02:26:40 GMT  
		Size: 3.6 KB (3638 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.8` - unknown; unknown

```console
$ docker pull clickhouse@sha256:671a84f255559ee9b8732eac186d27d3dbe7fa648a0f6a2048774dda66f76e43
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.4 KB (27366 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d35d7cb39e93ffef1c40d4072b026bfd9a0e4c92f1361709456e45a228ff9c0f`

```dockerfile
```

-	Layers:
	-	`sha256:8cf8c822a70636d6f8131f2ca75dd3dc8745360761864803fb7063b385e3b8fc`  
		Last Modified: Wed, 16 Dec 2026 02:26:39 GMT  
		Size: 27.4 KB (27366 bytes)  
		MIME: application/vnd.in-toto+json

### `clickhouse:26.8` - linux; arm64 variant v8

```console
$ docker pull clickhouse@sha256:c765b82f908ed440700f813f5d4feafdd2127c5a3966bddedd019d9503d376f0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **263.3 MB (263259095 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:843bae9c0dd207c05646d98cf783a9aa8cecb689f4aefcb411de6ea9f7d94c3b`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Mon, 14 Dec 2026 20:15:56 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:15:56 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:15:56 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:15:59 GMT
ADD file:99e6c8f4e8aecfe6da8f9637b2dae462ccb9c9596be91df01e01805e76a7057f in / 
# Mon, 14 Dec 2026 20:15:59 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:26:15 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Wed, 16 Dec 2026 02:26:15 GMT
ARG apt_archive=http://archive.ubuntu.com
# Wed, 16 Dec 2026 02:26:15 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Wed, 16 Dec 2026 02:26:15 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Wed, 16 Dec 2026 02:26:15 GMT
ARG REPO_CHANNEL=stable
# Wed, 16 Dec 2026 02:26:15 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Wed, 16 Dec 2026 02:26:15 GMT
ARG VERSION=26.8.61.11
# Wed, 16 Dec 2026 02:26:15 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Wed, 16 Dec 2026 02:26:45 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.61.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:26:45 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.61.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:26:46 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.61.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Wed, 16 Dec 2026 02:26:46 GMT
ENV LANG=en_US.UTF-8
# Wed, 16 Dec 2026 02:26:46 GMT
ENV TZ=UTC
# Wed, 16 Dec 2026 02:26:46 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.61.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 02:26:46 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Wed, 16 Dec 2026 02:26:46 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:26:46 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Wed, 16 Dec 2026 02:26:46 GMT
VOLUME [/var/lib/clickhouse]
# Wed, 16 Dec 2026 02:26:46 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Wed, 16 Dec 2026 02:26:46 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:1d0ec1f7c4a7b50234a6cedf102270d045d296c725dcb79cb445006d136a81a1`  
		Last Modified: Mon, 14 Dec 2026 21:35:39 GMT  
		Size: 27.8 MB (27810367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4c80bf7515ff5dd17f3f7449ce92c6a5dd1641bc0785fa3da86ee8544b3466e8`  
		Last Modified: Wed, 16 Dec 2026 02:27:08 GMT  
		Size: 7.5 MB (7515552 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6df6ec651984bfe8ec2d7c00648e26ee8f79247df8cb37798ab5f99c09a4fa46`  
		Last Modified: Wed, 16 Dec 2026 02:27:12 GMT  
		Size: 227.1 MB (227063124 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1d17277dd9c9804eb7e24b1c1b352a1f2800e9457c737efd93dcd48ed008ad0a`  
		Last Modified: Wed, 16 Dec 2026 02:27:08 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:258e2a2280a124f709f006c8ba52f088611f27c2f5217287c1f9570d3379f4b6`  
		Last Modified: Wed, 16 Dec 2026 02:27:08 GMT  
		Size: 865.8 KB (865750 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e2aa249086e2846e629727215dcf3800348f84e0096b462b0d583d0ac1b942a2`  
		Last Modified: Wed, 16 Dec 2026 02:27:09 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:033e881922af806dfe133efabed168d7018397c82822389ee8270a8fcb310ca3`  
		Last Modified: Wed, 16 Dec 2026 02:27:09 GMT  
		Size: 363.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:49d3f6ad58709e3aabd4ed67dd0cbdd600da548b53479368c7223cf4cee58b0f`  
		Last Modified: Wed, 16 Dec 2026 02:27:10 GMT  
		Size: 3.6 KB (3638 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.8` - unknown; unknown

```console
$ docker pull clickhouse@sha256:8a54fe6d74e3d84cfcba9c5f79d95fea549a66cda19ec9331f6f4ad6fb9b3453
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.6 KB (27578 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:68e026866ab22e702dcebb142ba8bee9b195f7d81f5967aef967f802779730d3`

```dockerfile
```

-	Layers:
	-	`sha256:d5951da6692ada4bae206d2019eaabd7677dc39b183cceb2eb978e569ce6b253`  
		Last Modified: Wed, 16 Dec 2026 02:27:08 GMT  
		Size: 27.6 KB (27578 bytes)  
		MIME: application/vnd.in-toto+json

## `clickhouse:26.8-jammy`

```console
$ docker pull clickhouse@sha256:c23667d740a2858fd26033303d9bde4cda06b21cb7ba439aa841fd7613069793
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `clickhouse:26.8-jammy` - linux; amd64

```console
$ docker pull clickhouse@sha256:fc3a7e2d09963f3047843ee834ca0fc83bc0558b66af80b0a613b766ccb3312c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **280.8 MB (280812139 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6e766a3dc75f9e85efce53f3af169377c127f2e97699a1646cc5770506be2680`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Mon, 14 Dec 2026 20:14:08 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:14:08 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:14:08 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:14:13 GMT
ADD file:ce53e00103d03b64ec318929664474576ed41d42faedfc5e39176cabf8dedb07 in / 
# Mon, 14 Dec 2026 20:14:13 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:25:44 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Wed, 16 Dec 2026 02:25:44 GMT
ARG apt_archive=http://archive.ubuntu.com
# Wed, 16 Dec 2026 02:25:44 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Wed, 16 Dec 2026 02:25:44 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Wed, 16 Dec 2026 02:25:44 GMT
ARG REPO_CHANNEL=stable
# Wed, 16 Dec 2026 02:25:44 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Wed, 16 Dec 2026 02:25:44 GMT
ARG VERSION=26.8.61.11
# Wed, 16 Dec 2026 02:25:44 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Wed, 16 Dec 2026 02:26:11 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.61.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:26:11 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.61.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:26:12 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.61.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Wed, 16 Dec 2026 02:26:12 GMT
ENV LANG=en_US.UTF-8
# Wed, 16 Dec 2026 02:26:12 GMT
ENV TZ=UTC
# Wed, 16 Dec 2026 02:26:13 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.61.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 02:26:13 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Wed, 16 Dec 2026 02:26:13 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:26:13 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Wed, 16 Dec 2026 02:26:13 GMT
VOLUME [/var/lib/clickhouse]
# Wed, 16 Dec 2026 02:26:13 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Wed, 16 Dec 2026 02:26:13 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:c9d5474fbbdf42c1b4618ae53b4ed8653f0d60cf1e3bc0f062290a0c717df00a`  
		Last Modified: Mon, 14 Dec 2026 21:35:32 GMT  
		Size: 29.9 MB (29877208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:400709a5617ec2bf3f01d729fa227b03f863f2434f2d06ea3755624a5144abef`  
		Last Modified: Wed, 16 Dec 2026 02:26:39 GMT  
		Size: 7.5 MB (7533285 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24c9a774aea677c10cdb586ad563f4dd693485836f53da9a091e052d78e67cf8`  
		Last Modified: Wed, 16 Dec 2026 02:26:43 GMT  
		Size: 242.5 MB (242531591 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c336f6a3eba968c8c96ad2669c1bd5ad4a981a144fde6e895c7885f597d66fb9`  
		Last Modified: Wed, 16 Dec 2026 02:26:38 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9b337f8b79c6a5303435b4c1e2ca3a3c2de72fa871d966c85c7d75025b42f989`  
		Last Modified: Wed, 16 Dec 2026 02:26:39 GMT  
		Size: 865.8 KB (865752 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5a33862e8c8f46d429384b7d1ce299bd4c77e1dc0d55ad43f9f29d397ba6a0c3`  
		Last Modified: Wed, 16 Dec 2026 02:26:40 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b08c2546d653d221d2244c2ec90b62c4107a3bc5075332cb70b33d5c6b7a4b38`  
		Last Modified: Wed, 16 Dec 2026 02:26:40 GMT  
		Size: 364.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:db8791407b3a2ae84d083541d13f20fadb9eccc818b2350032e2c67fcb2cd96d`  
		Last Modified: Wed, 16 Dec 2026 02:26:40 GMT  
		Size: 3.6 KB (3638 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.8-jammy` - unknown; unknown

```console
$ docker pull clickhouse@sha256:671a84f255559ee9b8732eac186d27d3dbe7fa648a0f6a2048774dda66f76e43
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.4 KB (27366 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d35d7cb39e93ffef1c40d4072b026bfd9a0e4c92f1361709456e45a228ff9c0f`

```dockerfile
```

-	Layers:
	-	`sha256:8cf8c822a70636d6f8131f2ca75dd3dc8745360761864803fb7063b385e3b8fc`  
		Last Modified: Wed, 16 Dec 2026 02:26:39 GMT  
		Size: 27.4 KB (27366 bytes)  
		MIME: application/vnd.in-toto+json

### `clickhouse:26.8-jammy` - linux; arm64 variant v8

```console
$ docker pull clickhouse@sha256:c765b82f908ed440700f813f5d4feafdd2127c5a3966bddedd019d9503d376f0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **263.3 MB (263259095 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:843bae9c0dd207c05646d98cf783a9aa8cecb689f4aefcb411de6ea9f7d94c3b`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Mon, 14 Dec 2026 20:15:56 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:15:56 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:15:56 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:15:59 GMT
ADD file:99e6c8f4e8aecfe6da8f9637b2dae462ccb9c9596be91df01e01805e76a7057f in / 
# Mon, 14 Dec 2026 20:15:59 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:26:15 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Wed, 16 Dec 2026 02:26:15 GMT
ARG apt_archive=http://archive.ubuntu.com
# Wed, 16 Dec 2026 02:26:15 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Wed, 16 Dec 2026 02:26:15 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Wed, 16 Dec 2026 02:26:15 GMT
ARG REPO_CHANNEL=stable
# Wed, 16 Dec 2026 02:26:15 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Wed, 16 Dec 2026 02:26:15 GMT
ARG VERSION=26.8.61.11
# Wed, 16 Dec 2026 02:26:15 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Wed, 16 Dec 2026 02:26:45 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.61.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:26:45 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.61.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:26:46 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.61.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Wed, 16 Dec 2026 02:26:46 GMT
ENV LANG=en_US.UTF-8
# Wed, 16 Dec 2026 02:26:46 GMT
ENV TZ=UTC
# Wed, 16 Dec 2026 02:26:46 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.61.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 02:26:46 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Wed, 16 Dec 2026 02:26:46 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:26:46 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Wed, 16 Dec 2026 02:26:46 GMT
VOLUME [/var/lib/clickhouse]
# Wed, 16 Dec 2026 02:26:46 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Wed, 16 Dec 2026 02:26:46 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:1d0ec1f7c4a7b50234a6cedf102270d045d296c725dcb79cb445006d136a81a1`  
		Last Modified: Mon, 14 Dec 2026 21:35:39 GMT  
		Size: 27.8 MB (27810367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4c80bf7515ff5dd17f3f7449ce92c6a5dd1641bc0785fa3da86ee8544b3466e8`  
		Last Modified: Wed, 16 Dec 2026 02:27:08 GMT  
		Size: 7.5 MB (7515552 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6df6ec651984bfe8ec2d7c00648e26ee8f79247df8cb37798ab5f99c09a4fa46`  
		Last Modified: Wed, 16 Dec 2026 02:27:12 GMT  
		Size: 227.1 MB (227063124 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1d17277dd9c9804eb7e24b1c1b352a1f2800e9457c737efd93dcd48ed008ad0a`  
		Last Modified: Wed, 16 Dec 2026 02:27:08 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:258e2a2280a124f709f006c8ba52f088611f27c2f5217287c1f9570d3379f4b6`  
		Last Modified: Wed, 16 Dec 2026 02:27:08 GMT  
		Size: 865.8 KB (865750 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e2aa249086e2846e629727215dcf3800348f84e0096b462b0d583d0ac1b942a2`  
		Last Modified: Wed, 16 Dec 2026 02:27:09 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:033e881922af806dfe133efabed168d7018397c82822389ee8270a8fcb310ca3`  
		Last Modified: Wed, 16 Dec 2026 02:27:09 GMT  
		Size: 363.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:49d3f6ad58709e3aabd4ed67dd0cbdd600da548b53479368c7223cf4cee58b0f`  
		Last Modified: Wed, 16 Dec 2026 02:27:10 GMT  
		Size: 3.6 KB (3638 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.8-jammy` - unknown; unknown

```console
$ docker pull clickhouse@sha256:8a54fe6d74e3d84cfcba9c5f79d95fea549a66cda19ec9331f6f4ad6fb9b3453
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.6 KB (27578 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:68e026866ab22e702dcebb142ba8bee9b195f7d81f5967aef967f802779730d3`

```dockerfile
```

-	Layers:
	-	`sha256:d5951da6692ada4bae206d2019eaabd7677dc39b183cceb2eb978e569ce6b253`  
		Last Modified: Wed, 16 Dec 2026 02:27:08 GMT  
		Size: 27.6 KB (27578 bytes)  
		MIME: application/vnd.in-toto+json

## `clickhouse:26.8.61`

```console
$ docker pull clickhouse@sha256:c23667d740a2858fd26033303d9bde4cda06b21cb7ba439aa841fd7613069793
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `clickhouse:26.8.61` - linux; amd64

```console
$ docker pull clickhouse@sha256:fc3a7e2d09963f3047843ee834ca0fc83bc0558b66af80b0a613b766ccb3312c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **280.8 MB (280812139 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6e766a3dc75f9e85efce53f3af169377c127f2e97699a1646cc5770506be2680`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Mon, 14 Dec 2026 20:14:08 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:14:08 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:14:08 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:14:13 GMT
ADD file:ce53e00103d03b64ec318929664474576ed41d42faedfc5e39176cabf8dedb07 in / 
# Mon, 14 Dec 2026 20:14:13 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:25:44 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Wed, 16 Dec 2026 02:25:44 GMT
ARG apt_archive=http://archive.ubuntu.com
# Wed, 16 Dec 2026 02:25:44 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Wed, 16 Dec 2026 02:25:44 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Wed, 16 Dec 2026 02:25:44 GMT
ARG REPO_CHANNEL=stable
# Wed, 16 Dec 2026 02:25:44 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Wed, 16 Dec 2026 02:25:44 GMT
ARG VERSION=26.8.61.11
# Wed, 16 Dec 2026 02:25:44 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Wed, 16 Dec 2026 02:26:11 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.61.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:26:11 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.61.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:26:12 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.61.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Wed, 16 Dec 2026 02:26:12 GMT
ENV LANG=en_US.UTF-8
# Wed, 16 Dec 2026 02:26:12 GMT
ENV TZ=UTC
# Wed, 16 Dec 2026 02:26:13 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.61.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 02:26:13 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Wed, 16 Dec 2026 02:26:13 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:26:13 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Wed, 16 Dec 2026 02:26:13 GMT
VOLUME [/var/lib/clickhouse]
# Wed, 16 Dec 2026 02:26:13 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Wed, 16 Dec 2026 02:26:13 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:c9d5474fbbdf42c1b4618ae53b4ed8653f0d60cf1e3bc0f062290a0c717df00a`  
		Last Modified: Mon, 14 Dec 2026 21:35:32 GMT  
		Size: 29.9 MB (29877208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:400709a5617ec2bf3f01d729fa227b03f863f2434f2d06ea3755624a5144abef`  
		Last Modified: Wed, 16 Dec 2026 02:26:39 GMT  
		Size: 7.5 MB (7533285 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24c9a774aea677c10cdb586ad563f4dd693485836f53da9a091e052d78e67cf8`  
		Last Modified: Wed, 16 Dec 2026 02:26:43 GMT  
		Size: 242.5 MB (242531591 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c336f6a3eba968c8c96ad2669c1bd5ad4a981a144fde6e895c7885f597d66fb9`  
		Last Modified: Wed, 16 Dec 2026 02:26:38 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9b337f8b79c6a5303435b4c1e2ca3a3c2de72fa871d966c85c7d75025b42f989`  
		Last Modified: Wed, 16 Dec 2026 02:26:39 GMT  
		Size: 865.8 KB (865752 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5a33862e8c8f46d429384b7d1ce299bd4c77e1dc0d55ad43f9f29d397ba6a0c3`  
		Last Modified: Wed, 16 Dec 2026 02:26:40 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b08c2546d653d221d2244c2ec90b62c4107a3bc5075332cb70b33d5c6b7a4b38`  
		Last Modified: Wed, 16 Dec 2026 02:26:40 GMT  
		Size: 364.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:db8791407b3a2ae84d083541d13f20fadb9eccc818b2350032e2c67fcb2cd96d`  
		Last Modified: Wed, 16 Dec 2026 02:26:40 GMT  
		Size: 3.6 KB (3638 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.8.61` - unknown; unknown

```console
$ docker pull clickhouse@sha256:671a84f255559ee9b8732eac186d27d3dbe7fa648a0f6a2048774dda66f76e43
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.4 KB (27366 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d35d7cb39e93ffef1c40d4072b026bfd9a0e4c92f1361709456e45a228ff9c0f`

```dockerfile
```

-	Layers:
	-	`sha256:8cf8c822a70636d6f8131f2ca75dd3dc8745360761864803fb7063b385e3b8fc`  
		Last Modified: Wed, 16 Dec 2026 02:26:39 GMT  
		Size: 27.4 KB (27366 bytes)  
		MIME: application/vnd.in-toto+json

### `clickhouse:26.8.61` - linux; arm64 variant v8

```console
$ docker pull clickhouse@sha256:c765b82f908ed440700f813f5d4feafdd2127c5a3966bddedd019d9503d376f0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **263.3 MB (263259095 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:843bae9c0dd207c05646d98cf783a9aa8cecb689f4aefcb411de6ea9f7d94c3b`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Mon, 14 Dec 2026 20:15:56 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:15:56 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:15:56 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:15:59 GMT
ADD file:99e6c8f4e8aecfe6da8f9637b2dae462ccb9c9596be91df01e01805e76a7057f in / 
# Mon, 14 Dec 2026 20:15:59 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:26:15 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Wed, 16 Dec 2026 02:26:15 GMT
ARG apt_archive=http://archive.ubuntu.com
# Wed, 16 Dec 2026 02:26:15 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Wed, 16 Dec 2026 02:26:15 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Wed, 16 Dec 2026 02:26:15 GMT
ARG REPO_CHANNEL=stable
# Wed, 16 Dec 2026 02:26:15 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Wed, 16 Dec 2026 02:26:15 GMT
ARG VERSION=26.8.61.11
# Wed, 16 Dec 2026 02:26:15 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Wed, 16 Dec 2026 02:26:45 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.61.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:26:45 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.61.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:26:46 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.61.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Wed, 16 Dec 2026 02:26:46 GMT
ENV LANG=en_US.UTF-8
# Wed, 16 Dec 2026 02:26:46 GMT
ENV TZ=UTC
# Wed, 16 Dec 2026 02:26:46 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.61.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 02:26:46 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Wed, 16 Dec 2026 02:26:46 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:26:46 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Wed, 16 Dec 2026 02:26:46 GMT
VOLUME [/var/lib/clickhouse]
# Wed, 16 Dec 2026 02:26:46 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Wed, 16 Dec 2026 02:26:46 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:1d0ec1f7c4a7b50234a6cedf102270d045d296c725dcb79cb445006d136a81a1`  
		Last Modified: Mon, 14 Dec 2026 21:35:39 GMT  
		Size: 27.8 MB (27810367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4c80bf7515ff5dd17f3f7449ce92c6a5dd1641bc0785fa3da86ee8544b3466e8`  
		Last Modified: Wed, 16 Dec 2026 02:27:08 GMT  
		Size: 7.5 MB (7515552 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6df6ec651984bfe8ec2d7c00648e26ee8f79247df8cb37798ab5f99c09a4fa46`  
		Last Modified: Wed, 16 Dec 2026 02:27:12 GMT  
		Size: 227.1 MB (227063124 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1d17277dd9c9804eb7e24b1c1b352a1f2800e9457c737efd93dcd48ed008ad0a`  
		Last Modified: Wed, 16 Dec 2026 02:27:08 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:258e2a2280a124f709f006c8ba52f088611f27c2f5217287c1f9570d3379f4b6`  
		Last Modified: Wed, 16 Dec 2026 02:27:08 GMT  
		Size: 865.8 KB (865750 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e2aa249086e2846e629727215dcf3800348f84e0096b462b0d583d0ac1b942a2`  
		Last Modified: Wed, 16 Dec 2026 02:27:09 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:033e881922af806dfe133efabed168d7018397c82822389ee8270a8fcb310ca3`  
		Last Modified: Wed, 16 Dec 2026 02:27:09 GMT  
		Size: 363.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:49d3f6ad58709e3aabd4ed67dd0cbdd600da548b53479368c7223cf4cee58b0f`  
		Last Modified: Wed, 16 Dec 2026 02:27:10 GMT  
		Size: 3.6 KB (3638 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.8.61` - unknown; unknown

```console
$ docker pull clickhouse@sha256:8a54fe6d74e3d84cfcba9c5f79d95fea549a66cda19ec9331f6f4ad6fb9b3453
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.6 KB (27578 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:68e026866ab22e702dcebb142ba8bee9b195f7d81f5967aef967f802779730d3`

```dockerfile
```

-	Layers:
	-	`sha256:d5951da6692ada4bae206d2019eaabd7677dc39b183cceb2eb978e569ce6b253`  
		Last Modified: Wed, 16 Dec 2026 02:27:08 GMT  
		Size: 27.6 KB (27578 bytes)  
		MIME: application/vnd.in-toto+json

## `clickhouse:26.8.61-jammy`

```console
$ docker pull clickhouse@sha256:c23667d740a2858fd26033303d9bde4cda06b21cb7ba439aa841fd7613069793
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `clickhouse:26.8.61-jammy` - linux; amd64

```console
$ docker pull clickhouse@sha256:fc3a7e2d09963f3047843ee834ca0fc83bc0558b66af80b0a613b766ccb3312c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **280.8 MB (280812139 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6e766a3dc75f9e85efce53f3af169377c127f2e97699a1646cc5770506be2680`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Mon, 14 Dec 2026 20:14:08 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:14:08 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:14:08 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:14:13 GMT
ADD file:ce53e00103d03b64ec318929664474576ed41d42faedfc5e39176cabf8dedb07 in / 
# Mon, 14 Dec 2026 20:14:13 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:25:44 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Wed, 16 Dec 2026 02:25:44 GMT
ARG apt_archive=http://archive.ubuntu.com
# Wed, 16 Dec 2026 02:25:44 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Wed, 16 Dec 2026 02:25:44 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Wed, 16 Dec 2026 02:25:44 GMT
ARG REPO_CHANNEL=stable
# Wed, 16 Dec 2026 02:25:44 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Wed, 16 Dec 2026 02:25:44 GMT
ARG VERSION=26.8.61.11
# Wed, 16 Dec 2026 02:25:44 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Wed, 16 Dec 2026 02:26:11 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.61.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:26:11 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.61.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:26:12 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.61.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Wed, 16 Dec 2026 02:26:12 GMT
ENV LANG=en_US.UTF-8
# Wed, 16 Dec 2026 02:26:12 GMT
ENV TZ=UTC
# Wed, 16 Dec 2026 02:26:13 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.61.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 02:26:13 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Wed, 16 Dec 2026 02:26:13 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:26:13 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Wed, 16 Dec 2026 02:26:13 GMT
VOLUME [/var/lib/clickhouse]
# Wed, 16 Dec 2026 02:26:13 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Wed, 16 Dec 2026 02:26:13 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:c9d5474fbbdf42c1b4618ae53b4ed8653f0d60cf1e3bc0f062290a0c717df00a`  
		Last Modified: Mon, 14 Dec 2026 21:35:32 GMT  
		Size: 29.9 MB (29877208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:400709a5617ec2bf3f01d729fa227b03f863f2434f2d06ea3755624a5144abef`  
		Last Modified: Wed, 16 Dec 2026 02:26:39 GMT  
		Size: 7.5 MB (7533285 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24c9a774aea677c10cdb586ad563f4dd693485836f53da9a091e052d78e67cf8`  
		Last Modified: Wed, 16 Dec 2026 02:26:43 GMT  
		Size: 242.5 MB (242531591 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c336f6a3eba968c8c96ad2669c1bd5ad4a981a144fde6e895c7885f597d66fb9`  
		Last Modified: Wed, 16 Dec 2026 02:26:38 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9b337f8b79c6a5303435b4c1e2ca3a3c2de72fa871d966c85c7d75025b42f989`  
		Last Modified: Wed, 16 Dec 2026 02:26:39 GMT  
		Size: 865.8 KB (865752 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5a33862e8c8f46d429384b7d1ce299bd4c77e1dc0d55ad43f9f29d397ba6a0c3`  
		Last Modified: Wed, 16 Dec 2026 02:26:40 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b08c2546d653d221d2244c2ec90b62c4107a3bc5075332cb70b33d5c6b7a4b38`  
		Last Modified: Wed, 16 Dec 2026 02:26:40 GMT  
		Size: 364.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:db8791407b3a2ae84d083541d13f20fadb9eccc818b2350032e2c67fcb2cd96d`  
		Last Modified: Wed, 16 Dec 2026 02:26:40 GMT  
		Size: 3.6 KB (3638 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.8.61-jammy` - unknown; unknown

```console
$ docker pull clickhouse@sha256:671a84f255559ee9b8732eac186d27d3dbe7fa648a0f6a2048774dda66f76e43
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.4 KB (27366 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d35d7cb39e93ffef1c40d4072b026bfd9a0e4c92f1361709456e45a228ff9c0f`

```dockerfile
```

-	Layers:
	-	`sha256:8cf8c822a70636d6f8131f2ca75dd3dc8745360761864803fb7063b385e3b8fc`  
		Last Modified: Wed, 16 Dec 2026 02:26:39 GMT  
		Size: 27.4 KB (27366 bytes)  
		MIME: application/vnd.in-toto+json

### `clickhouse:26.8.61-jammy` - linux; arm64 variant v8

```console
$ docker pull clickhouse@sha256:c765b82f908ed440700f813f5d4feafdd2127c5a3966bddedd019d9503d376f0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **263.3 MB (263259095 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:843bae9c0dd207c05646d98cf783a9aa8cecb689f4aefcb411de6ea9f7d94c3b`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Mon, 14 Dec 2026 20:15:56 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:15:56 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:15:56 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:15:59 GMT
ADD file:99e6c8f4e8aecfe6da8f9637b2dae462ccb9c9596be91df01e01805e76a7057f in / 
# Mon, 14 Dec 2026 20:15:59 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:26:15 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Wed, 16 Dec 2026 02:26:15 GMT
ARG apt_archive=http://archive.ubuntu.com
# Wed, 16 Dec 2026 02:26:15 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Wed, 16 Dec 2026 02:26:15 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Wed, 16 Dec 2026 02:26:15 GMT
ARG REPO_CHANNEL=stable
# Wed, 16 Dec 2026 02:26:15 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Wed, 16 Dec 2026 02:26:15 GMT
ARG VERSION=26.8.61.11
# Wed, 16 Dec 2026 02:26:15 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Wed, 16 Dec 2026 02:26:45 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.61.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:26:45 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.61.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:26:46 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.61.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Wed, 16 Dec 2026 02:26:46 GMT
ENV LANG=en_US.UTF-8
# Wed, 16 Dec 2026 02:26:46 GMT
ENV TZ=UTC
# Wed, 16 Dec 2026 02:26:46 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.61.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 02:26:46 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Wed, 16 Dec 2026 02:26:46 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:26:46 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Wed, 16 Dec 2026 02:26:46 GMT
VOLUME [/var/lib/clickhouse]
# Wed, 16 Dec 2026 02:26:46 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Wed, 16 Dec 2026 02:26:46 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:1d0ec1f7c4a7b50234a6cedf102270d045d296c725dcb79cb445006d136a81a1`  
		Last Modified: Mon, 14 Dec 2026 21:35:39 GMT  
		Size: 27.8 MB (27810367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4c80bf7515ff5dd17f3f7449ce92c6a5dd1641bc0785fa3da86ee8544b3466e8`  
		Last Modified: Wed, 16 Dec 2026 02:27:08 GMT  
		Size: 7.5 MB (7515552 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6df6ec651984bfe8ec2d7c00648e26ee8f79247df8cb37798ab5f99c09a4fa46`  
		Last Modified: Wed, 16 Dec 2026 02:27:12 GMT  
		Size: 227.1 MB (227063124 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1d17277dd9c9804eb7e24b1c1b352a1f2800e9457c737efd93dcd48ed008ad0a`  
		Last Modified: Wed, 16 Dec 2026 02:27:08 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:258e2a2280a124f709f006c8ba52f088611f27c2f5217287c1f9570d3379f4b6`  
		Last Modified: Wed, 16 Dec 2026 02:27:08 GMT  
		Size: 865.8 KB (865750 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e2aa249086e2846e629727215dcf3800348f84e0096b462b0d583d0ac1b942a2`  
		Last Modified: Wed, 16 Dec 2026 02:27:09 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:033e881922af806dfe133efabed168d7018397c82822389ee8270a8fcb310ca3`  
		Last Modified: Wed, 16 Dec 2026 02:27:09 GMT  
		Size: 363.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:49d3f6ad58709e3aabd4ed67dd0cbdd600da548b53479368c7223cf4cee58b0f`  
		Last Modified: Wed, 16 Dec 2026 02:27:10 GMT  
		Size: 3.6 KB (3638 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.8.61-jammy` - unknown; unknown

```console
$ docker pull clickhouse@sha256:8a54fe6d74e3d84cfcba9c5f79d95fea549a66cda19ec9331f6f4ad6fb9b3453
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.6 KB (27578 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:68e026866ab22e702dcebb142ba8bee9b195f7d81f5967aef967f802779730d3`

```dockerfile
```

-	Layers:
	-	`sha256:d5951da6692ada4bae206d2019eaabd7677dc39b183cceb2eb978e569ce6b253`  
		Last Modified: Wed, 16 Dec 2026 02:27:08 GMT  
		Size: 27.6 KB (27578 bytes)  
		MIME: application/vnd.in-toto+json

## `clickhouse:26.8.61.11`

```console
$ docker pull clickhouse@sha256:c23667d740a2858fd26033303d9bde4cda06b21cb7ba439aa841fd7613069793
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `clickhouse:26.8.61.11` - linux; amd64

```console
$ docker pull clickhouse@sha256:fc3a7e2d09963f3047843ee834ca0fc83bc0558b66af80b0a613b766ccb3312c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **280.8 MB (280812139 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6e766a3dc75f9e85efce53f3af169377c127f2e97699a1646cc5770506be2680`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Mon, 14 Dec 2026 20:14:08 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:14:08 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:14:08 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:14:13 GMT
ADD file:ce53e00103d03b64ec318929664474576ed41d42faedfc5e39176cabf8dedb07 in / 
# Mon, 14 Dec 2026 20:14:13 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:25:44 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Wed, 16 Dec 2026 02:25:44 GMT
ARG apt_archive=http://archive.ubuntu.com
# Wed, 16 Dec 2026 02:25:44 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Wed, 16 Dec 2026 02:25:44 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Wed, 16 Dec 2026 02:25:44 GMT
ARG REPO_CHANNEL=stable
# Wed, 16 Dec 2026 02:25:44 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Wed, 16 Dec 2026 02:25:44 GMT
ARG VERSION=26.8.61.11
# Wed, 16 Dec 2026 02:25:44 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Wed, 16 Dec 2026 02:26:11 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.61.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:26:11 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.61.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:26:12 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.61.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Wed, 16 Dec 2026 02:26:12 GMT
ENV LANG=en_US.UTF-8
# Wed, 16 Dec 2026 02:26:12 GMT
ENV TZ=UTC
# Wed, 16 Dec 2026 02:26:13 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.61.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 02:26:13 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Wed, 16 Dec 2026 02:26:13 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:26:13 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Wed, 16 Dec 2026 02:26:13 GMT
VOLUME [/var/lib/clickhouse]
# Wed, 16 Dec 2026 02:26:13 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Wed, 16 Dec 2026 02:26:13 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:c9d5474fbbdf42c1b4618ae53b4ed8653f0d60cf1e3bc0f062290a0c717df00a`  
		Last Modified: Mon, 14 Dec 2026 21:35:32 GMT  
		Size: 29.9 MB (29877208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:400709a5617ec2bf3f01d729fa227b03f863f2434f2d06ea3755624a5144abef`  
		Last Modified: Wed, 16 Dec 2026 02:26:39 GMT  
		Size: 7.5 MB (7533285 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24c9a774aea677c10cdb586ad563f4dd693485836f53da9a091e052d78e67cf8`  
		Last Modified: Wed, 16 Dec 2026 02:26:43 GMT  
		Size: 242.5 MB (242531591 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c336f6a3eba968c8c96ad2669c1bd5ad4a981a144fde6e895c7885f597d66fb9`  
		Last Modified: Wed, 16 Dec 2026 02:26:38 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9b337f8b79c6a5303435b4c1e2ca3a3c2de72fa871d966c85c7d75025b42f989`  
		Last Modified: Wed, 16 Dec 2026 02:26:39 GMT  
		Size: 865.8 KB (865752 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5a33862e8c8f46d429384b7d1ce299bd4c77e1dc0d55ad43f9f29d397ba6a0c3`  
		Last Modified: Wed, 16 Dec 2026 02:26:40 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b08c2546d653d221d2244c2ec90b62c4107a3bc5075332cb70b33d5c6b7a4b38`  
		Last Modified: Wed, 16 Dec 2026 02:26:40 GMT  
		Size: 364.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:db8791407b3a2ae84d083541d13f20fadb9eccc818b2350032e2c67fcb2cd96d`  
		Last Modified: Wed, 16 Dec 2026 02:26:40 GMT  
		Size: 3.6 KB (3638 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.8.61.11` - unknown; unknown

```console
$ docker pull clickhouse@sha256:671a84f255559ee9b8732eac186d27d3dbe7fa648a0f6a2048774dda66f76e43
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.4 KB (27366 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d35d7cb39e93ffef1c40d4072b026bfd9a0e4c92f1361709456e45a228ff9c0f`

```dockerfile
```

-	Layers:
	-	`sha256:8cf8c822a70636d6f8131f2ca75dd3dc8745360761864803fb7063b385e3b8fc`  
		Last Modified: Wed, 16 Dec 2026 02:26:39 GMT  
		Size: 27.4 KB (27366 bytes)  
		MIME: application/vnd.in-toto+json

### `clickhouse:26.8.61.11` - linux; arm64 variant v8

```console
$ docker pull clickhouse@sha256:c765b82f908ed440700f813f5d4feafdd2127c5a3966bddedd019d9503d376f0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **263.3 MB (263259095 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:843bae9c0dd207c05646d98cf783a9aa8cecb689f4aefcb411de6ea9f7d94c3b`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Mon, 14 Dec 2026 20:15:56 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:15:56 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:15:56 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:15:59 GMT
ADD file:99e6c8f4e8aecfe6da8f9637b2dae462ccb9c9596be91df01e01805e76a7057f in / 
# Mon, 14 Dec 2026 20:15:59 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:26:15 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Wed, 16 Dec 2026 02:26:15 GMT
ARG apt_archive=http://archive.ubuntu.com
# Wed, 16 Dec 2026 02:26:15 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Wed, 16 Dec 2026 02:26:15 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Wed, 16 Dec 2026 02:26:15 GMT
ARG REPO_CHANNEL=stable
# Wed, 16 Dec 2026 02:26:15 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Wed, 16 Dec 2026 02:26:15 GMT
ARG VERSION=26.8.61.11
# Wed, 16 Dec 2026 02:26:15 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Wed, 16 Dec 2026 02:26:45 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.61.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:26:45 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.61.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:26:46 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.61.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Wed, 16 Dec 2026 02:26:46 GMT
ENV LANG=en_US.UTF-8
# Wed, 16 Dec 2026 02:26:46 GMT
ENV TZ=UTC
# Wed, 16 Dec 2026 02:26:46 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.61.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 02:26:46 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Wed, 16 Dec 2026 02:26:46 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:26:46 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Wed, 16 Dec 2026 02:26:46 GMT
VOLUME [/var/lib/clickhouse]
# Wed, 16 Dec 2026 02:26:46 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Wed, 16 Dec 2026 02:26:46 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:1d0ec1f7c4a7b50234a6cedf102270d045d296c725dcb79cb445006d136a81a1`  
		Last Modified: Mon, 14 Dec 2026 21:35:39 GMT  
		Size: 27.8 MB (27810367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4c80bf7515ff5dd17f3f7449ce92c6a5dd1641bc0785fa3da86ee8544b3466e8`  
		Last Modified: Wed, 16 Dec 2026 02:27:08 GMT  
		Size: 7.5 MB (7515552 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6df6ec651984bfe8ec2d7c00648e26ee8f79247df8cb37798ab5f99c09a4fa46`  
		Last Modified: Wed, 16 Dec 2026 02:27:12 GMT  
		Size: 227.1 MB (227063124 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1d17277dd9c9804eb7e24b1c1b352a1f2800e9457c737efd93dcd48ed008ad0a`  
		Last Modified: Wed, 16 Dec 2026 02:27:08 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:258e2a2280a124f709f006c8ba52f088611f27c2f5217287c1f9570d3379f4b6`  
		Last Modified: Wed, 16 Dec 2026 02:27:08 GMT  
		Size: 865.8 KB (865750 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e2aa249086e2846e629727215dcf3800348f84e0096b462b0d583d0ac1b942a2`  
		Last Modified: Wed, 16 Dec 2026 02:27:09 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:033e881922af806dfe133efabed168d7018397c82822389ee8270a8fcb310ca3`  
		Last Modified: Wed, 16 Dec 2026 02:27:09 GMT  
		Size: 363.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:49d3f6ad58709e3aabd4ed67dd0cbdd600da548b53479368c7223cf4cee58b0f`  
		Last Modified: Wed, 16 Dec 2026 02:27:10 GMT  
		Size: 3.6 KB (3638 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.8.61.11` - unknown; unknown

```console
$ docker pull clickhouse@sha256:8a54fe6d74e3d84cfcba9c5f79d95fea549a66cda19ec9331f6f4ad6fb9b3453
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.6 KB (27578 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:68e026866ab22e702dcebb142ba8bee9b195f7d81f5967aef967f802779730d3`

```dockerfile
```

-	Layers:
	-	`sha256:d5951da6692ada4bae206d2019eaabd7677dc39b183cceb2eb978e569ce6b253`  
		Last Modified: Wed, 16 Dec 2026 02:27:08 GMT  
		Size: 27.6 KB (27578 bytes)  
		MIME: application/vnd.in-toto+json

## `clickhouse:26.8.61.11-jammy`

```console
$ docker pull clickhouse@sha256:c23667d740a2858fd26033303d9bde4cda06b21cb7ba439aa841fd7613069793
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `clickhouse:26.8.61.11-jammy` - linux; amd64

```console
$ docker pull clickhouse@sha256:fc3a7e2d09963f3047843ee834ca0fc83bc0558b66af80b0a613b766ccb3312c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **280.8 MB (280812139 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6e766a3dc75f9e85efce53f3af169377c127f2e97699a1646cc5770506be2680`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Mon, 14 Dec 2026 20:14:08 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:14:08 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:14:08 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:14:13 GMT
ADD file:ce53e00103d03b64ec318929664474576ed41d42faedfc5e39176cabf8dedb07 in / 
# Mon, 14 Dec 2026 20:14:13 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:25:44 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Wed, 16 Dec 2026 02:25:44 GMT
ARG apt_archive=http://archive.ubuntu.com
# Wed, 16 Dec 2026 02:25:44 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Wed, 16 Dec 2026 02:25:44 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Wed, 16 Dec 2026 02:25:44 GMT
ARG REPO_CHANNEL=stable
# Wed, 16 Dec 2026 02:25:44 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Wed, 16 Dec 2026 02:25:44 GMT
ARG VERSION=26.8.61.11
# Wed, 16 Dec 2026 02:25:44 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Wed, 16 Dec 2026 02:26:11 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.61.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:26:11 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.61.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:26:12 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.61.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Wed, 16 Dec 2026 02:26:12 GMT
ENV LANG=en_US.UTF-8
# Wed, 16 Dec 2026 02:26:12 GMT
ENV TZ=UTC
# Wed, 16 Dec 2026 02:26:13 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.61.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 02:26:13 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Wed, 16 Dec 2026 02:26:13 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:26:13 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Wed, 16 Dec 2026 02:26:13 GMT
VOLUME [/var/lib/clickhouse]
# Wed, 16 Dec 2026 02:26:13 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Wed, 16 Dec 2026 02:26:13 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:c9d5474fbbdf42c1b4618ae53b4ed8653f0d60cf1e3bc0f062290a0c717df00a`  
		Last Modified: Mon, 14 Dec 2026 21:35:32 GMT  
		Size: 29.9 MB (29877208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:400709a5617ec2bf3f01d729fa227b03f863f2434f2d06ea3755624a5144abef`  
		Last Modified: Wed, 16 Dec 2026 02:26:39 GMT  
		Size: 7.5 MB (7533285 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24c9a774aea677c10cdb586ad563f4dd693485836f53da9a091e052d78e67cf8`  
		Last Modified: Wed, 16 Dec 2026 02:26:43 GMT  
		Size: 242.5 MB (242531591 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c336f6a3eba968c8c96ad2669c1bd5ad4a981a144fde6e895c7885f597d66fb9`  
		Last Modified: Wed, 16 Dec 2026 02:26:38 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9b337f8b79c6a5303435b4c1e2ca3a3c2de72fa871d966c85c7d75025b42f989`  
		Last Modified: Wed, 16 Dec 2026 02:26:39 GMT  
		Size: 865.8 KB (865752 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5a33862e8c8f46d429384b7d1ce299bd4c77e1dc0d55ad43f9f29d397ba6a0c3`  
		Last Modified: Wed, 16 Dec 2026 02:26:40 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b08c2546d653d221d2244c2ec90b62c4107a3bc5075332cb70b33d5c6b7a4b38`  
		Last Modified: Wed, 16 Dec 2026 02:26:40 GMT  
		Size: 364.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:db8791407b3a2ae84d083541d13f20fadb9eccc818b2350032e2c67fcb2cd96d`  
		Last Modified: Wed, 16 Dec 2026 02:26:40 GMT  
		Size: 3.6 KB (3638 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.8.61.11-jammy` - unknown; unknown

```console
$ docker pull clickhouse@sha256:671a84f255559ee9b8732eac186d27d3dbe7fa648a0f6a2048774dda66f76e43
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.4 KB (27366 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d35d7cb39e93ffef1c40d4072b026bfd9a0e4c92f1361709456e45a228ff9c0f`

```dockerfile
```

-	Layers:
	-	`sha256:8cf8c822a70636d6f8131f2ca75dd3dc8745360761864803fb7063b385e3b8fc`  
		Last Modified: Wed, 16 Dec 2026 02:26:39 GMT  
		Size: 27.4 KB (27366 bytes)  
		MIME: application/vnd.in-toto+json

### `clickhouse:26.8.61.11-jammy` - linux; arm64 variant v8

```console
$ docker pull clickhouse@sha256:c765b82f908ed440700f813f5d4feafdd2127c5a3966bddedd019d9503d376f0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **263.3 MB (263259095 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:843bae9c0dd207c05646d98cf783a9aa8cecb689f4aefcb411de6ea9f7d94c3b`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Mon, 14 Dec 2026 20:15:56 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:15:56 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:15:56 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:15:59 GMT
ADD file:99e6c8f4e8aecfe6da8f9637b2dae462ccb9c9596be91df01e01805e76a7057f in / 
# Mon, 14 Dec 2026 20:15:59 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:26:15 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Wed, 16 Dec 2026 02:26:15 GMT
ARG apt_archive=http://archive.ubuntu.com
# Wed, 16 Dec 2026 02:26:15 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Wed, 16 Dec 2026 02:26:15 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Wed, 16 Dec 2026 02:26:15 GMT
ARG REPO_CHANNEL=stable
# Wed, 16 Dec 2026 02:26:15 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Wed, 16 Dec 2026 02:26:15 GMT
ARG VERSION=26.8.61.11
# Wed, 16 Dec 2026 02:26:15 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Wed, 16 Dec 2026 02:26:45 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.61.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:26:45 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.61.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:26:46 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.61.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Wed, 16 Dec 2026 02:26:46 GMT
ENV LANG=en_US.UTF-8
# Wed, 16 Dec 2026 02:26:46 GMT
ENV TZ=UTC
# Wed, 16 Dec 2026 02:26:46 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.61.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 02:26:46 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Wed, 16 Dec 2026 02:26:46 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:26:46 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Wed, 16 Dec 2026 02:26:46 GMT
VOLUME [/var/lib/clickhouse]
# Wed, 16 Dec 2026 02:26:46 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Wed, 16 Dec 2026 02:26:46 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:1d0ec1f7c4a7b50234a6cedf102270d045d296c725dcb79cb445006d136a81a1`  
		Last Modified: Mon, 14 Dec 2026 21:35:39 GMT  
		Size: 27.8 MB (27810367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4c80bf7515ff5dd17f3f7449ce92c6a5dd1641bc0785fa3da86ee8544b3466e8`  
		Last Modified: Wed, 16 Dec 2026 02:27:08 GMT  
		Size: 7.5 MB (7515552 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6df6ec651984bfe8ec2d7c00648e26ee8f79247df8cb37798ab5f99c09a4fa46`  
		Last Modified: Wed, 16 Dec 2026 02:27:12 GMT  
		Size: 227.1 MB (227063124 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1d17277dd9c9804eb7e24b1c1b352a1f2800e9457c737efd93dcd48ed008ad0a`  
		Last Modified: Wed, 16 Dec 2026 02:27:08 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:258e2a2280a124f709f006c8ba52f088611f27c2f5217287c1f9570d3379f4b6`  
		Last Modified: Wed, 16 Dec 2026 02:27:08 GMT  
		Size: 865.8 KB (865750 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e2aa249086e2846e629727215dcf3800348f84e0096b462b0d583d0ac1b942a2`  
		Last Modified: Wed, 16 Dec 2026 02:27:09 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:033e881922af806dfe133efabed168d7018397c82822389ee8270a8fcb310ca3`  
		Last Modified: Wed, 16 Dec 2026 02:27:09 GMT  
		Size: 363.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:49d3f6ad58709e3aabd4ed67dd0cbdd600da548b53479368c7223cf4cee58b0f`  
		Last Modified: Wed, 16 Dec 2026 02:27:10 GMT  
		Size: 3.6 KB (3638 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.8.61.11-jammy` - unknown; unknown

```console
$ docker pull clickhouse@sha256:8a54fe6d74e3d84cfcba9c5f79d95fea549a66cda19ec9331f6f4ad6fb9b3453
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.6 KB (27578 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:68e026866ab22e702dcebb142ba8bee9b195f7d81f5967aef967f802779730d3`

```dockerfile
```

-	Layers:
	-	`sha256:d5951da6692ada4bae206d2019eaabd7677dc39b183cceb2eb978e569ce6b253`  
		Last Modified: Wed, 16 Dec 2026 02:27:08 GMT  
		Size: 27.6 KB (27578 bytes)  
		MIME: application/vnd.in-toto+json

## `clickhouse:26.9`

```console
$ docker pull clickhouse@sha256:83a134c067aca128ee9f893e722923ef933b797abeafe9b72f9f966dda631a6e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `clickhouse:26.9` - linux; amd64

```console
$ docker pull clickhouse@sha256:c933f002aa780bc1a206a8b8dc0c8031feede5fc46c19f6a58afba39d6983459
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **296.4 MB (296388224 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:66ab92eeab35abfab34ec0ab532681d5b91965929616cff27fb202ba8f00d3f6`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Mon, 14 Dec 2026 20:14:08 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:14:08 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:14:08 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:14:13 GMT
ADD file:ce53e00103d03b64ec318929664474576ed41d42faedfc5e39176cabf8dedb07 in / 
# Mon, 14 Dec 2026 20:14:13 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:25:26 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Wed, 16 Dec 2026 02:25:26 GMT
ARG apt_archive=http://archive.ubuntu.com
# Wed, 16 Dec 2026 02:25:26 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Wed, 16 Dec 2026 02:25:26 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Wed, 16 Dec 2026 02:25:26 GMT
ARG REPO_CHANNEL=stable
# Wed, 16 Dec 2026 02:25:26 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Wed, 16 Dec 2026 02:25:26 GMT
ARG VERSION=26.9.52.10
# Wed, 16 Dec 2026 02:25:26 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Wed, 16 Dec 2026 02:25:54 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.52.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update --error-on=any     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:25:54 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.52.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:25:55 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.52.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Wed, 16 Dec 2026 02:25:55 GMT
ENV LANG=en_US.UTF-8
# Wed, 16 Dec 2026 02:25:55 GMT
ENV TZ=UTC
# Wed, 16 Dec 2026 02:25:55 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.52.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 02:25:55 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Wed, 16 Dec 2026 02:25:55 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:25:55 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Wed, 16 Dec 2026 02:25:55 GMT
VOLUME [/var/lib/clickhouse]
# Wed, 16 Dec 2026 02:25:55 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Wed, 16 Dec 2026 02:25:55 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:c9d5474fbbdf42c1b4618ae53b4ed8653f0d60cf1e3bc0f062290a0c717df00a`  
		Last Modified: Mon, 14 Dec 2026 21:35:32 GMT  
		Size: 29.9 MB (29877208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:22e421a6e387980f19d103bc9cdfe00448dda5895d64c7d426afa191cc778758`  
		Last Modified: Wed, 16 Dec 2026 02:26:23 GMT  
		Size: 7.5 MB (7533334 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d6eda6beea2f10cd639b6200d2d4ab8e37ba4fc799ee16ac78ebcd77cf0c0517`  
		Last Modified: Wed, 16 Dec 2026 02:26:27 GMT  
		Size: 258.1 MB (258107370 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b77f85202b90354ad74fae85920a08a3d6638312bee4b4630f13591673d23945`  
		Last Modified: Wed, 16 Dec 2026 02:26:23 GMT  
		Size: 183.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5a246f7ef73b181025cd5b0d23006139e029f250583effe8c0a1a24f153379ba`  
		Last Modified: Wed, 16 Dec 2026 02:26:21 GMT  
		Size: 865.7 KB (865749 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:837989ffef87428f011f3c30c8ad996e3083724e33f1862dd3f0f1253210bba9`  
		Last Modified: Wed, 16 Dec 2026 02:26:22 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:41ddd1c117d8860859da590c298265089821141aba957d52a92b5c3d4d576299`  
		Last Modified: Wed, 16 Dec 2026 02:26:24 GMT  
		Size: 362.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b895c4a1805d9ccc32bf1841908da9ef4e3f5f7d6cb165ff734a750db801bf0d`  
		Last Modified: Wed, 16 Dec 2026 02:26:24 GMT  
		Size: 3.9 KB (3902 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.9` - unknown; unknown

```console
$ docker pull clickhouse@sha256:f6b5e2051ce156a86aaa75587a335b3cd7673543e7707a65c4ccf921e0d483a8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.2 KB (27186 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5c06961ecd7a2c1a6ab10123927bec5815c4261864d90c02b997d6519cfc8cad`

```dockerfile
```

-	Layers:
	-	`sha256:a7932cb73931ee659b85f4d6e20f40130448180bf04df94680d0601f90a6bfc7`  
		Last Modified: Wed, 16 Dec 2026 02:26:23 GMT  
		Size: 27.2 KB (27186 bytes)  
		MIME: application/vnd.in-toto+json

### `clickhouse:26.9` - linux; arm64 variant v8

```console
$ docker pull clickhouse@sha256:389c9631f9db6f7ff39524e3ae3c9cb6f751dbb06e84aaed98c70e33e91ef295
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **273.0 MB (273025501 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:37ead520f3a41338e4c73c459a8fa5c1b641a98e1d7a0de7f06be55e1afb12d0`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Mon, 14 Dec 2026 20:15:56 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:15:56 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:15:56 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:15:59 GMT
ADD file:99e6c8f4e8aecfe6da8f9637b2dae462ccb9c9596be91df01e01805e76a7057f in / 
# Mon, 14 Dec 2026 20:15:59 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:26:08 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Wed, 16 Dec 2026 02:26:08 GMT
ARG apt_archive=http://archive.ubuntu.com
# Wed, 16 Dec 2026 02:26:08 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Wed, 16 Dec 2026 02:26:08 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Wed, 16 Dec 2026 02:26:08 GMT
ARG REPO_CHANNEL=stable
# Wed, 16 Dec 2026 02:26:08 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Wed, 16 Dec 2026 02:26:08 GMT
ARG VERSION=26.9.52.10
# Wed, 16 Dec 2026 02:26:08 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Wed, 16 Dec 2026 02:26:45 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.52.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update --error-on=any     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:26:46 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.52.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:26:47 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.52.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Wed, 16 Dec 2026 02:26:47 GMT
ENV LANG=en_US.UTF-8
# Wed, 16 Dec 2026 02:26:47 GMT
ENV TZ=UTC
# Wed, 16 Dec 2026 02:26:47 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.52.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 02:26:47 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Wed, 16 Dec 2026 02:26:47 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:26:47 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Wed, 16 Dec 2026 02:26:47 GMT
VOLUME [/var/lib/clickhouse]
# Wed, 16 Dec 2026 02:26:47 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Wed, 16 Dec 2026 02:26:47 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:1d0ec1f7c4a7b50234a6cedf102270d045d296c725dcb79cb445006d136a81a1`  
		Last Modified: Mon, 14 Dec 2026 21:35:39 GMT  
		Size: 27.8 MB (27810367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c13cb4f5def0d1979241f0af4acfcd6b5c840a8f2108c4e498acc327f1e0ce82`  
		Last Modified: Wed, 16 Dec 2026 02:27:13 GMT  
		Size: 7.5 MB (7515574 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:361b1d13df292c3f07d7a8172afa2b1cc6626397b5ffebe67766733e3564e741`  
		Last Modified: Wed, 16 Dec 2026 02:27:17 GMT  
		Size: 236.8 MB (236829244 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ef0d29fc1895e7251fbddd4f07f32a6470037424e07181eb2199d5925b859ecd`  
		Last Modified: Wed, 16 Dec 2026 02:27:12 GMT  
		Size: 183.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:08633e41220e4eda47ed1a7b60dee088c0b19824f88022aafdfae923c9838287`  
		Last Modified: Wed, 16 Dec 2026 02:27:12 GMT  
		Size: 865.8 KB (865752 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:941f4195a4b5a04a30f5300b0a730e4c01e658096161a15efa9f7568dd9a9c68`  
		Last Modified: Wed, 16 Dec 2026 02:27:13 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0a8664afb8a99cc8bfe7291db1ea57db8f4e348f4c0c99b123a72f495af42554`  
		Last Modified: Wed, 16 Dec 2026 02:27:14 GMT  
		Size: 363.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cc3f18baa17c18e9ff0981d28a905b671ada4745fd0ca795bec2fb44a00028d3`  
		Last Modified: Wed, 16 Dec 2026 02:27:14 GMT  
		Size: 3.9 KB (3902 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.9` - unknown; unknown

```console
$ docker pull clickhouse@sha256:6a2fb87530b81c40839dde991757301cf6c2e682b921997c91c9a93ff8dd2752
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.4 KB (27375 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d8d62a77423da94daee6dbb73d9f9fbbbcbd8ba774f025c03f7891ab76ed3b38`

```dockerfile
```

-	Layers:
	-	`sha256:7646126ca3e00e0feaf016decc7469d01690f98fcdb960c5b39736b510cb50d4`  
		Last Modified: Wed, 16 Dec 2026 02:27:12 GMT  
		Size: 27.4 KB (27375 bytes)  
		MIME: application/vnd.in-toto+json

## `clickhouse:26.9-jammy`

```console
$ docker pull clickhouse@sha256:83a134c067aca128ee9f893e722923ef933b797abeafe9b72f9f966dda631a6e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `clickhouse:26.9-jammy` - linux; amd64

```console
$ docker pull clickhouse@sha256:c933f002aa780bc1a206a8b8dc0c8031feede5fc46c19f6a58afba39d6983459
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **296.4 MB (296388224 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:66ab92eeab35abfab34ec0ab532681d5b91965929616cff27fb202ba8f00d3f6`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Mon, 14 Dec 2026 20:14:08 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:14:08 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:14:08 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:14:13 GMT
ADD file:ce53e00103d03b64ec318929664474576ed41d42faedfc5e39176cabf8dedb07 in / 
# Mon, 14 Dec 2026 20:14:13 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:25:26 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Wed, 16 Dec 2026 02:25:26 GMT
ARG apt_archive=http://archive.ubuntu.com
# Wed, 16 Dec 2026 02:25:26 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Wed, 16 Dec 2026 02:25:26 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Wed, 16 Dec 2026 02:25:26 GMT
ARG REPO_CHANNEL=stable
# Wed, 16 Dec 2026 02:25:26 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Wed, 16 Dec 2026 02:25:26 GMT
ARG VERSION=26.9.52.10
# Wed, 16 Dec 2026 02:25:26 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Wed, 16 Dec 2026 02:25:54 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.52.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update --error-on=any     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:25:54 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.52.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:25:55 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.52.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Wed, 16 Dec 2026 02:25:55 GMT
ENV LANG=en_US.UTF-8
# Wed, 16 Dec 2026 02:25:55 GMT
ENV TZ=UTC
# Wed, 16 Dec 2026 02:25:55 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.52.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 02:25:55 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Wed, 16 Dec 2026 02:25:55 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:25:55 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Wed, 16 Dec 2026 02:25:55 GMT
VOLUME [/var/lib/clickhouse]
# Wed, 16 Dec 2026 02:25:55 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Wed, 16 Dec 2026 02:25:55 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:c9d5474fbbdf42c1b4618ae53b4ed8653f0d60cf1e3bc0f062290a0c717df00a`  
		Last Modified: Mon, 14 Dec 2026 21:35:32 GMT  
		Size: 29.9 MB (29877208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:22e421a6e387980f19d103bc9cdfe00448dda5895d64c7d426afa191cc778758`  
		Last Modified: Wed, 16 Dec 2026 02:26:23 GMT  
		Size: 7.5 MB (7533334 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d6eda6beea2f10cd639b6200d2d4ab8e37ba4fc799ee16ac78ebcd77cf0c0517`  
		Last Modified: Wed, 16 Dec 2026 02:26:27 GMT  
		Size: 258.1 MB (258107370 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b77f85202b90354ad74fae85920a08a3d6638312bee4b4630f13591673d23945`  
		Last Modified: Wed, 16 Dec 2026 02:26:23 GMT  
		Size: 183.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5a246f7ef73b181025cd5b0d23006139e029f250583effe8c0a1a24f153379ba`  
		Last Modified: Wed, 16 Dec 2026 02:26:21 GMT  
		Size: 865.7 KB (865749 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:837989ffef87428f011f3c30c8ad996e3083724e33f1862dd3f0f1253210bba9`  
		Last Modified: Wed, 16 Dec 2026 02:26:22 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:41ddd1c117d8860859da590c298265089821141aba957d52a92b5c3d4d576299`  
		Last Modified: Wed, 16 Dec 2026 02:26:24 GMT  
		Size: 362.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b895c4a1805d9ccc32bf1841908da9ef4e3f5f7d6cb165ff734a750db801bf0d`  
		Last Modified: Wed, 16 Dec 2026 02:26:24 GMT  
		Size: 3.9 KB (3902 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.9-jammy` - unknown; unknown

```console
$ docker pull clickhouse@sha256:f6b5e2051ce156a86aaa75587a335b3cd7673543e7707a65c4ccf921e0d483a8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.2 KB (27186 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5c06961ecd7a2c1a6ab10123927bec5815c4261864d90c02b997d6519cfc8cad`

```dockerfile
```

-	Layers:
	-	`sha256:a7932cb73931ee659b85f4d6e20f40130448180bf04df94680d0601f90a6bfc7`  
		Last Modified: Wed, 16 Dec 2026 02:26:23 GMT  
		Size: 27.2 KB (27186 bytes)  
		MIME: application/vnd.in-toto+json

### `clickhouse:26.9-jammy` - linux; arm64 variant v8

```console
$ docker pull clickhouse@sha256:389c9631f9db6f7ff39524e3ae3c9cb6f751dbb06e84aaed98c70e33e91ef295
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **273.0 MB (273025501 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:37ead520f3a41338e4c73c459a8fa5c1b641a98e1d7a0de7f06be55e1afb12d0`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Mon, 14 Dec 2026 20:15:56 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:15:56 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:15:56 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:15:59 GMT
ADD file:99e6c8f4e8aecfe6da8f9637b2dae462ccb9c9596be91df01e01805e76a7057f in / 
# Mon, 14 Dec 2026 20:15:59 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:26:08 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Wed, 16 Dec 2026 02:26:08 GMT
ARG apt_archive=http://archive.ubuntu.com
# Wed, 16 Dec 2026 02:26:08 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Wed, 16 Dec 2026 02:26:08 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Wed, 16 Dec 2026 02:26:08 GMT
ARG REPO_CHANNEL=stable
# Wed, 16 Dec 2026 02:26:08 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Wed, 16 Dec 2026 02:26:08 GMT
ARG VERSION=26.9.52.10
# Wed, 16 Dec 2026 02:26:08 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Wed, 16 Dec 2026 02:26:45 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.52.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update --error-on=any     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:26:46 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.52.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:26:47 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.52.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Wed, 16 Dec 2026 02:26:47 GMT
ENV LANG=en_US.UTF-8
# Wed, 16 Dec 2026 02:26:47 GMT
ENV TZ=UTC
# Wed, 16 Dec 2026 02:26:47 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.52.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 02:26:47 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Wed, 16 Dec 2026 02:26:47 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:26:47 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Wed, 16 Dec 2026 02:26:47 GMT
VOLUME [/var/lib/clickhouse]
# Wed, 16 Dec 2026 02:26:47 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Wed, 16 Dec 2026 02:26:47 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:1d0ec1f7c4a7b50234a6cedf102270d045d296c725dcb79cb445006d136a81a1`  
		Last Modified: Mon, 14 Dec 2026 21:35:39 GMT  
		Size: 27.8 MB (27810367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c13cb4f5def0d1979241f0af4acfcd6b5c840a8f2108c4e498acc327f1e0ce82`  
		Last Modified: Wed, 16 Dec 2026 02:27:13 GMT  
		Size: 7.5 MB (7515574 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:361b1d13df292c3f07d7a8172afa2b1cc6626397b5ffebe67766733e3564e741`  
		Last Modified: Wed, 16 Dec 2026 02:27:17 GMT  
		Size: 236.8 MB (236829244 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ef0d29fc1895e7251fbddd4f07f32a6470037424e07181eb2199d5925b859ecd`  
		Last Modified: Wed, 16 Dec 2026 02:27:12 GMT  
		Size: 183.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:08633e41220e4eda47ed1a7b60dee088c0b19824f88022aafdfae923c9838287`  
		Last Modified: Wed, 16 Dec 2026 02:27:12 GMT  
		Size: 865.8 KB (865752 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:941f4195a4b5a04a30f5300b0a730e4c01e658096161a15efa9f7568dd9a9c68`  
		Last Modified: Wed, 16 Dec 2026 02:27:13 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0a8664afb8a99cc8bfe7291db1ea57db8f4e348f4c0c99b123a72f495af42554`  
		Last Modified: Wed, 16 Dec 2026 02:27:14 GMT  
		Size: 363.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cc3f18baa17c18e9ff0981d28a905b671ada4745fd0ca795bec2fb44a00028d3`  
		Last Modified: Wed, 16 Dec 2026 02:27:14 GMT  
		Size: 3.9 KB (3902 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.9-jammy` - unknown; unknown

```console
$ docker pull clickhouse@sha256:6a2fb87530b81c40839dde991757301cf6c2e682b921997c91c9a93ff8dd2752
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.4 KB (27375 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d8d62a77423da94daee6dbb73d9f9fbbbcbd8ba774f025c03f7891ab76ed3b38`

```dockerfile
```

-	Layers:
	-	`sha256:7646126ca3e00e0feaf016decc7469d01690f98fcdb960c5b39736b510cb50d4`  
		Last Modified: Wed, 16 Dec 2026 02:27:12 GMT  
		Size: 27.4 KB (27375 bytes)  
		MIME: application/vnd.in-toto+json

## `clickhouse:26.9.52`

```console
$ docker pull clickhouse@sha256:83a134c067aca128ee9f893e722923ef933b797abeafe9b72f9f966dda631a6e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `clickhouse:26.9.52` - linux; amd64

```console
$ docker pull clickhouse@sha256:c933f002aa780bc1a206a8b8dc0c8031feede5fc46c19f6a58afba39d6983459
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **296.4 MB (296388224 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:66ab92eeab35abfab34ec0ab532681d5b91965929616cff27fb202ba8f00d3f6`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Mon, 14 Dec 2026 20:14:08 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:14:08 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:14:08 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:14:13 GMT
ADD file:ce53e00103d03b64ec318929664474576ed41d42faedfc5e39176cabf8dedb07 in / 
# Mon, 14 Dec 2026 20:14:13 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:25:26 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Wed, 16 Dec 2026 02:25:26 GMT
ARG apt_archive=http://archive.ubuntu.com
# Wed, 16 Dec 2026 02:25:26 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Wed, 16 Dec 2026 02:25:26 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Wed, 16 Dec 2026 02:25:26 GMT
ARG REPO_CHANNEL=stable
# Wed, 16 Dec 2026 02:25:26 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Wed, 16 Dec 2026 02:25:26 GMT
ARG VERSION=26.9.52.10
# Wed, 16 Dec 2026 02:25:26 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Wed, 16 Dec 2026 02:25:54 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.52.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update --error-on=any     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:25:54 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.52.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:25:55 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.52.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Wed, 16 Dec 2026 02:25:55 GMT
ENV LANG=en_US.UTF-8
# Wed, 16 Dec 2026 02:25:55 GMT
ENV TZ=UTC
# Wed, 16 Dec 2026 02:25:55 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.52.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 02:25:55 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Wed, 16 Dec 2026 02:25:55 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:25:55 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Wed, 16 Dec 2026 02:25:55 GMT
VOLUME [/var/lib/clickhouse]
# Wed, 16 Dec 2026 02:25:55 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Wed, 16 Dec 2026 02:25:55 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:c9d5474fbbdf42c1b4618ae53b4ed8653f0d60cf1e3bc0f062290a0c717df00a`  
		Last Modified: Mon, 14 Dec 2026 21:35:32 GMT  
		Size: 29.9 MB (29877208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:22e421a6e387980f19d103bc9cdfe00448dda5895d64c7d426afa191cc778758`  
		Last Modified: Wed, 16 Dec 2026 02:26:23 GMT  
		Size: 7.5 MB (7533334 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d6eda6beea2f10cd639b6200d2d4ab8e37ba4fc799ee16ac78ebcd77cf0c0517`  
		Last Modified: Wed, 16 Dec 2026 02:26:27 GMT  
		Size: 258.1 MB (258107370 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b77f85202b90354ad74fae85920a08a3d6638312bee4b4630f13591673d23945`  
		Last Modified: Wed, 16 Dec 2026 02:26:23 GMT  
		Size: 183.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5a246f7ef73b181025cd5b0d23006139e029f250583effe8c0a1a24f153379ba`  
		Last Modified: Wed, 16 Dec 2026 02:26:21 GMT  
		Size: 865.7 KB (865749 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:837989ffef87428f011f3c30c8ad996e3083724e33f1862dd3f0f1253210bba9`  
		Last Modified: Wed, 16 Dec 2026 02:26:22 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:41ddd1c117d8860859da590c298265089821141aba957d52a92b5c3d4d576299`  
		Last Modified: Wed, 16 Dec 2026 02:26:24 GMT  
		Size: 362.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b895c4a1805d9ccc32bf1841908da9ef4e3f5f7d6cb165ff734a750db801bf0d`  
		Last Modified: Wed, 16 Dec 2026 02:26:24 GMT  
		Size: 3.9 KB (3902 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.9.52` - unknown; unknown

```console
$ docker pull clickhouse@sha256:f6b5e2051ce156a86aaa75587a335b3cd7673543e7707a65c4ccf921e0d483a8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.2 KB (27186 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5c06961ecd7a2c1a6ab10123927bec5815c4261864d90c02b997d6519cfc8cad`

```dockerfile
```

-	Layers:
	-	`sha256:a7932cb73931ee659b85f4d6e20f40130448180bf04df94680d0601f90a6bfc7`  
		Last Modified: Wed, 16 Dec 2026 02:26:23 GMT  
		Size: 27.2 KB (27186 bytes)  
		MIME: application/vnd.in-toto+json

### `clickhouse:26.9.52` - linux; arm64 variant v8

```console
$ docker pull clickhouse@sha256:389c9631f9db6f7ff39524e3ae3c9cb6f751dbb06e84aaed98c70e33e91ef295
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **273.0 MB (273025501 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:37ead520f3a41338e4c73c459a8fa5c1b641a98e1d7a0de7f06be55e1afb12d0`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Mon, 14 Dec 2026 20:15:56 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:15:56 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:15:56 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:15:59 GMT
ADD file:99e6c8f4e8aecfe6da8f9637b2dae462ccb9c9596be91df01e01805e76a7057f in / 
# Mon, 14 Dec 2026 20:15:59 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:26:08 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Wed, 16 Dec 2026 02:26:08 GMT
ARG apt_archive=http://archive.ubuntu.com
# Wed, 16 Dec 2026 02:26:08 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Wed, 16 Dec 2026 02:26:08 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Wed, 16 Dec 2026 02:26:08 GMT
ARG REPO_CHANNEL=stable
# Wed, 16 Dec 2026 02:26:08 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Wed, 16 Dec 2026 02:26:08 GMT
ARG VERSION=26.9.52.10
# Wed, 16 Dec 2026 02:26:08 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Wed, 16 Dec 2026 02:26:45 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.52.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update --error-on=any     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:26:46 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.52.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:26:47 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.52.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Wed, 16 Dec 2026 02:26:47 GMT
ENV LANG=en_US.UTF-8
# Wed, 16 Dec 2026 02:26:47 GMT
ENV TZ=UTC
# Wed, 16 Dec 2026 02:26:47 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.52.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 02:26:47 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Wed, 16 Dec 2026 02:26:47 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:26:47 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Wed, 16 Dec 2026 02:26:47 GMT
VOLUME [/var/lib/clickhouse]
# Wed, 16 Dec 2026 02:26:47 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Wed, 16 Dec 2026 02:26:47 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:1d0ec1f7c4a7b50234a6cedf102270d045d296c725dcb79cb445006d136a81a1`  
		Last Modified: Mon, 14 Dec 2026 21:35:39 GMT  
		Size: 27.8 MB (27810367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c13cb4f5def0d1979241f0af4acfcd6b5c840a8f2108c4e498acc327f1e0ce82`  
		Last Modified: Wed, 16 Dec 2026 02:27:13 GMT  
		Size: 7.5 MB (7515574 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:361b1d13df292c3f07d7a8172afa2b1cc6626397b5ffebe67766733e3564e741`  
		Last Modified: Wed, 16 Dec 2026 02:27:17 GMT  
		Size: 236.8 MB (236829244 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ef0d29fc1895e7251fbddd4f07f32a6470037424e07181eb2199d5925b859ecd`  
		Last Modified: Wed, 16 Dec 2026 02:27:12 GMT  
		Size: 183.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:08633e41220e4eda47ed1a7b60dee088c0b19824f88022aafdfae923c9838287`  
		Last Modified: Wed, 16 Dec 2026 02:27:12 GMT  
		Size: 865.8 KB (865752 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:941f4195a4b5a04a30f5300b0a730e4c01e658096161a15efa9f7568dd9a9c68`  
		Last Modified: Wed, 16 Dec 2026 02:27:13 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0a8664afb8a99cc8bfe7291db1ea57db8f4e348f4c0c99b123a72f495af42554`  
		Last Modified: Wed, 16 Dec 2026 02:27:14 GMT  
		Size: 363.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cc3f18baa17c18e9ff0981d28a905b671ada4745fd0ca795bec2fb44a00028d3`  
		Last Modified: Wed, 16 Dec 2026 02:27:14 GMT  
		Size: 3.9 KB (3902 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.9.52` - unknown; unknown

```console
$ docker pull clickhouse@sha256:6a2fb87530b81c40839dde991757301cf6c2e682b921997c91c9a93ff8dd2752
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.4 KB (27375 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d8d62a77423da94daee6dbb73d9f9fbbbcbd8ba774f025c03f7891ab76ed3b38`

```dockerfile
```

-	Layers:
	-	`sha256:7646126ca3e00e0feaf016decc7469d01690f98fcdb960c5b39736b510cb50d4`  
		Last Modified: Wed, 16 Dec 2026 02:27:12 GMT  
		Size: 27.4 KB (27375 bytes)  
		MIME: application/vnd.in-toto+json

## `clickhouse:26.9.52-jammy`

```console
$ docker pull clickhouse@sha256:83a134c067aca128ee9f893e722923ef933b797abeafe9b72f9f966dda631a6e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `clickhouse:26.9.52-jammy` - linux; amd64

```console
$ docker pull clickhouse@sha256:c933f002aa780bc1a206a8b8dc0c8031feede5fc46c19f6a58afba39d6983459
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **296.4 MB (296388224 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:66ab92eeab35abfab34ec0ab532681d5b91965929616cff27fb202ba8f00d3f6`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Mon, 14 Dec 2026 20:14:08 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:14:08 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:14:08 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:14:13 GMT
ADD file:ce53e00103d03b64ec318929664474576ed41d42faedfc5e39176cabf8dedb07 in / 
# Mon, 14 Dec 2026 20:14:13 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:25:26 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Wed, 16 Dec 2026 02:25:26 GMT
ARG apt_archive=http://archive.ubuntu.com
# Wed, 16 Dec 2026 02:25:26 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Wed, 16 Dec 2026 02:25:26 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Wed, 16 Dec 2026 02:25:26 GMT
ARG REPO_CHANNEL=stable
# Wed, 16 Dec 2026 02:25:26 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Wed, 16 Dec 2026 02:25:26 GMT
ARG VERSION=26.9.52.10
# Wed, 16 Dec 2026 02:25:26 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Wed, 16 Dec 2026 02:25:54 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.52.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update --error-on=any     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:25:54 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.52.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:25:55 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.52.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Wed, 16 Dec 2026 02:25:55 GMT
ENV LANG=en_US.UTF-8
# Wed, 16 Dec 2026 02:25:55 GMT
ENV TZ=UTC
# Wed, 16 Dec 2026 02:25:55 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.52.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 02:25:55 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Wed, 16 Dec 2026 02:25:55 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:25:55 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Wed, 16 Dec 2026 02:25:55 GMT
VOLUME [/var/lib/clickhouse]
# Wed, 16 Dec 2026 02:25:55 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Wed, 16 Dec 2026 02:25:55 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:c9d5474fbbdf42c1b4618ae53b4ed8653f0d60cf1e3bc0f062290a0c717df00a`  
		Last Modified: Mon, 14 Dec 2026 21:35:32 GMT  
		Size: 29.9 MB (29877208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:22e421a6e387980f19d103bc9cdfe00448dda5895d64c7d426afa191cc778758`  
		Last Modified: Wed, 16 Dec 2026 02:26:23 GMT  
		Size: 7.5 MB (7533334 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d6eda6beea2f10cd639b6200d2d4ab8e37ba4fc799ee16ac78ebcd77cf0c0517`  
		Last Modified: Wed, 16 Dec 2026 02:26:27 GMT  
		Size: 258.1 MB (258107370 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b77f85202b90354ad74fae85920a08a3d6638312bee4b4630f13591673d23945`  
		Last Modified: Wed, 16 Dec 2026 02:26:23 GMT  
		Size: 183.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5a246f7ef73b181025cd5b0d23006139e029f250583effe8c0a1a24f153379ba`  
		Last Modified: Wed, 16 Dec 2026 02:26:21 GMT  
		Size: 865.7 KB (865749 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:837989ffef87428f011f3c30c8ad996e3083724e33f1862dd3f0f1253210bba9`  
		Last Modified: Wed, 16 Dec 2026 02:26:22 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:41ddd1c117d8860859da590c298265089821141aba957d52a92b5c3d4d576299`  
		Last Modified: Wed, 16 Dec 2026 02:26:24 GMT  
		Size: 362.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b895c4a1805d9ccc32bf1841908da9ef4e3f5f7d6cb165ff734a750db801bf0d`  
		Last Modified: Wed, 16 Dec 2026 02:26:24 GMT  
		Size: 3.9 KB (3902 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.9.52-jammy` - unknown; unknown

```console
$ docker pull clickhouse@sha256:f6b5e2051ce156a86aaa75587a335b3cd7673543e7707a65c4ccf921e0d483a8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.2 KB (27186 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5c06961ecd7a2c1a6ab10123927bec5815c4261864d90c02b997d6519cfc8cad`

```dockerfile
```

-	Layers:
	-	`sha256:a7932cb73931ee659b85f4d6e20f40130448180bf04df94680d0601f90a6bfc7`  
		Last Modified: Wed, 16 Dec 2026 02:26:23 GMT  
		Size: 27.2 KB (27186 bytes)  
		MIME: application/vnd.in-toto+json

### `clickhouse:26.9.52-jammy` - linux; arm64 variant v8

```console
$ docker pull clickhouse@sha256:389c9631f9db6f7ff39524e3ae3c9cb6f751dbb06e84aaed98c70e33e91ef295
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **273.0 MB (273025501 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:37ead520f3a41338e4c73c459a8fa5c1b641a98e1d7a0de7f06be55e1afb12d0`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Mon, 14 Dec 2026 20:15:56 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:15:56 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:15:56 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:15:59 GMT
ADD file:99e6c8f4e8aecfe6da8f9637b2dae462ccb9c9596be91df01e01805e76a7057f in / 
# Mon, 14 Dec 2026 20:15:59 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:26:08 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Wed, 16 Dec 2026 02:26:08 GMT
ARG apt_archive=http://archive.ubuntu.com
# Wed, 16 Dec 2026 02:26:08 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Wed, 16 Dec 2026 02:26:08 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Wed, 16 Dec 2026 02:26:08 GMT
ARG REPO_CHANNEL=stable
# Wed, 16 Dec 2026 02:26:08 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Wed, 16 Dec 2026 02:26:08 GMT
ARG VERSION=26.9.52.10
# Wed, 16 Dec 2026 02:26:08 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Wed, 16 Dec 2026 02:26:45 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.52.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update --error-on=any     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:26:46 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.52.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:26:47 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.52.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Wed, 16 Dec 2026 02:26:47 GMT
ENV LANG=en_US.UTF-8
# Wed, 16 Dec 2026 02:26:47 GMT
ENV TZ=UTC
# Wed, 16 Dec 2026 02:26:47 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.52.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 02:26:47 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Wed, 16 Dec 2026 02:26:47 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:26:47 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Wed, 16 Dec 2026 02:26:47 GMT
VOLUME [/var/lib/clickhouse]
# Wed, 16 Dec 2026 02:26:47 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Wed, 16 Dec 2026 02:26:47 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:1d0ec1f7c4a7b50234a6cedf102270d045d296c725dcb79cb445006d136a81a1`  
		Last Modified: Mon, 14 Dec 2026 21:35:39 GMT  
		Size: 27.8 MB (27810367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c13cb4f5def0d1979241f0af4acfcd6b5c840a8f2108c4e498acc327f1e0ce82`  
		Last Modified: Wed, 16 Dec 2026 02:27:13 GMT  
		Size: 7.5 MB (7515574 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:361b1d13df292c3f07d7a8172afa2b1cc6626397b5ffebe67766733e3564e741`  
		Last Modified: Wed, 16 Dec 2026 02:27:17 GMT  
		Size: 236.8 MB (236829244 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ef0d29fc1895e7251fbddd4f07f32a6470037424e07181eb2199d5925b859ecd`  
		Last Modified: Wed, 16 Dec 2026 02:27:12 GMT  
		Size: 183.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:08633e41220e4eda47ed1a7b60dee088c0b19824f88022aafdfae923c9838287`  
		Last Modified: Wed, 16 Dec 2026 02:27:12 GMT  
		Size: 865.8 KB (865752 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:941f4195a4b5a04a30f5300b0a730e4c01e658096161a15efa9f7568dd9a9c68`  
		Last Modified: Wed, 16 Dec 2026 02:27:13 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0a8664afb8a99cc8bfe7291db1ea57db8f4e348f4c0c99b123a72f495af42554`  
		Last Modified: Wed, 16 Dec 2026 02:27:14 GMT  
		Size: 363.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cc3f18baa17c18e9ff0981d28a905b671ada4745fd0ca795bec2fb44a00028d3`  
		Last Modified: Wed, 16 Dec 2026 02:27:14 GMT  
		Size: 3.9 KB (3902 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.9.52-jammy` - unknown; unknown

```console
$ docker pull clickhouse@sha256:6a2fb87530b81c40839dde991757301cf6c2e682b921997c91c9a93ff8dd2752
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.4 KB (27375 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d8d62a77423da94daee6dbb73d9f9fbbbcbd8ba774f025c03f7891ab76ed3b38`

```dockerfile
```

-	Layers:
	-	`sha256:7646126ca3e00e0feaf016decc7469d01690f98fcdb960c5b39736b510cb50d4`  
		Last Modified: Wed, 16 Dec 2026 02:27:12 GMT  
		Size: 27.4 KB (27375 bytes)  
		MIME: application/vnd.in-toto+json

## `clickhouse:26.9.52.10`

```console
$ docker pull clickhouse@sha256:83a134c067aca128ee9f893e722923ef933b797abeafe9b72f9f966dda631a6e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `clickhouse:26.9.52.10` - linux; amd64

```console
$ docker pull clickhouse@sha256:c933f002aa780bc1a206a8b8dc0c8031feede5fc46c19f6a58afba39d6983459
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **296.4 MB (296388224 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:66ab92eeab35abfab34ec0ab532681d5b91965929616cff27fb202ba8f00d3f6`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Mon, 14 Dec 2026 20:14:08 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:14:08 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:14:08 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:14:13 GMT
ADD file:ce53e00103d03b64ec318929664474576ed41d42faedfc5e39176cabf8dedb07 in / 
# Mon, 14 Dec 2026 20:14:13 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:25:26 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Wed, 16 Dec 2026 02:25:26 GMT
ARG apt_archive=http://archive.ubuntu.com
# Wed, 16 Dec 2026 02:25:26 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Wed, 16 Dec 2026 02:25:26 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Wed, 16 Dec 2026 02:25:26 GMT
ARG REPO_CHANNEL=stable
# Wed, 16 Dec 2026 02:25:26 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Wed, 16 Dec 2026 02:25:26 GMT
ARG VERSION=26.9.52.10
# Wed, 16 Dec 2026 02:25:26 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Wed, 16 Dec 2026 02:25:54 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.52.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update --error-on=any     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:25:54 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.52.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:25:55 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.52.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Wed, 16 Dec 2026 02:25:55 GMT
ENV LANG=en_US.UTF-8
# Wed, 16 Dec 2026 02:25:55 GMT
ENV TZ=UTC
# Wed, 16 Dec 2026 02:25:55 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.52.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 02:25:55 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Wed, 16 Dec 2026 02:25:55 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:25:55 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Wed, 16 Dec 2026 02:25:55 GMT
VOLUME [/var/lib/clickhouse]
# Wed, 16 Dec 2026 02:25:55 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Wed, 16 Dec 2026 02:25:55 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:c9d5474fbbdf42c1b4618ae53b4ed8653f0d60cf1e3bc0f062290a0c717df00a`  
		Last Modified: Mon, 14 Dec 2026 21:35:32 GMT  
		Size: 29.9 MB (29877208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:22e421a6e387980f19d103bc9cdfe00448dda5895d64c7d426afa191cc778758`  
		Last Modified: Wed, 16 Dec 2026 02:26:23 GMT  
		Size: 7.5 MB (7533334 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d6eda6beea2f10cd639b6200d2d4ab8e37ba4fc799ee16ac78ebcd77cf0c0517`  
		Last Modified: Wed, 16 Dec 2026 02:26:27 GMT  
		Size: 258.1 MB (258107370 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b77f85202b90354ad74fae85920a08a3d6638312bee4b4630f13591673d23945`  
		Last Modified: Wed, 16 Dec 2026 02:26:23 GMT  
		Size: 183.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5a246f7ef73b181025cd5b0d23006139e029f250583effe8c0a1a24f153379ba`  
		Last Modified: Wed, 16 Dec 2026 02:26:21 GMT  
		Size: 865.7 KB (865749 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:837989ffef87428f011f3c30c8ad996e3083724e33f1862dd3f0f1253210bba9`  
		Last Modified: Wed, 16 Dec 2026 02:26:22 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:41ddd1c117d8860859da590c298265089821141aba957d52a92b5c3d4d576299`  
		Last Modified: Wed, 16 Dec 2026 02:26:24 GMT  
		Size: 362.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b895c4a1805d9ccc32bf1841908da9ef4e3f5f7d6cb165ff734a750db801bf0d`  
		Last Modified: Wed, 16 Dec 2026 02:26:24 GMT  
		Size: 3.9 KB (3902 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.9.52.10` - unknown; unknown

```console
$ docker pull clickhouse@sha256:f6b5e2051ce156a86aaa75587a335b3cd7673543e7707a65c4ccf921e0d483a8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.2 KB (27186 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5c06961ecd7a2c1a6ab10123927bec5815c4261864d90c02b997d6519cfc8cad`

```dockerfile
```

-	Layers:
	-	`sha256:a7932cb73931ee659b85f4d6e20f40130448180bf04df94680d0601f90a6bfc7`  
		Last Modified: Wed, 16 Dec 2026 02:26:23 GMT  
		Size: 27.2 KB (27186 bytes)  
		MIME: application/vnd.in-toto+json

### `clickhouse:26.9.52.10` - linux; arm64 variant v8

```console
$ docker pull clickhouse@sha256:389c9631f9db6f7ff39524e3ae3c9cb6f751dbb06e84aaed98c70e33e91ef295
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **273.0 MB (273025501 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:37ead520f3a41338e4c73c459a8fa5c1b641a98e1d7a0de7f06be55e1afb12d0`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Mon, 14 Dec 2026 20:15:56 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:15:56 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:15:56 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:15:59 GMT
ADD file:99e6c8f4e8aecfe6da8f9637b2dae462ccb9c9596be91df01e01805e76a7057f in / 
# Mon, 14 Dec 2026 20:15:59 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:26:08 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Wed, 16 Dec 2026 02:26:08 GMT
ARG apt_archive=http://archive.ubuntu.com
# Wed, 16 Dec 2026 02:26:08 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Wed, 16 Dec 2026 02:26:08 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Wed, 16 Dec 2026 02:26:08 GMT
ARG REPO_CHANNEL=stable
# Wed, 16 Dec 2026 02:26:08 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Wed, 16 Dec 2026 02:26:08 GMT
ARG VERSION=26.9.52.10
# Wed, 16 Dec 2026 02:26:08 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Wed, 16 Dec 2026 02:26:45 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.52.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update --error-on=any     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:26:46 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.52.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:26:47 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.52.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Wed, 16 Dec 2026 02:26:47 GMT
ENV LANG=en_US.UTF-8
# Wed, 16 Dec 2026 02:26:47 GMT
ENV TZ=UTC
# Wed, 16 Dec 2026 02:26:47 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.52.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 02:26:47 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Wed, 16 Dec 2026 02:26:47 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:26:47 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Wed, 16 Dec 2026 02:26:47 GMT
VOLUME [/var/lib/clickhouse]
# Wed, 16 Dec 2026 02:26:47 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Wed, 16 Dec 2026 02:26:47 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:1d0ec1f7c4a7b50234a6cedf102270d045d296c725dcb79cb445006d136a81a1`  
		Last Modified: Mon, 14 Dec 2026 21:35:39 GMT  
		Size: 27.8 MB (27810367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c13cb4f5def0d1979241f0af4acfcd6b5c840a8f2108c4e498acc327f1e0ce82`  
		Last Modified: Wed, 16 Dec 2026 02:27:13 GMT  
		Size: 7.5 MB (7515574 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:361b1d13df292c3f07d7a8172afa2b1cc6626397b5ffebe67766733e3564e741`  
		Last Modified: Wed, 16 Dec 2026 02:27:17 GMT  
		Size: 236.8 MB (236829244 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ef0d29fc1895e7251fbddd4f07f32a6470037424e07181eb2199d5925b859ecd`  
		Last Modified: Wed, 16 Dec 2026 02:27:12 GMT  
		Size: 183.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:08633e41220e4eda47ed1a7b60dee088c0b19824f88022aafdfae923c9838287`  
		Last Modified: Wed, 16 Dec 2026 02:27:12 GMT  
		Size: 865.8 KB (865752 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:941f4195a4b5a04a30f5300b0a730e4c01e658096161a15efa9f7568dd9a9c68`  
		Last Modified: Wed, 16 Dec 2026 02:27:13 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0a8664afb8a99cc8bfe7291db1ea57db8f4e348f4c0c99b123a72f495af42554`  
		Last Modified: Wed, 16 Dec 2026 02:27:14 GMT  
		Size: 363.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cc3f18baa17c18e9ff0981d28a905b671ada4745fd0ca795bec2fb44a00028d3`  
		Last Modified: Wed, 16 Dec 2026 02:27:14 GMT  
		Size: 3.9 KB (3902 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.9.52.10` - unknown; unknown

```console
$ docker pull clickhouse@sha256:6a2fb87530b81c40839dde991757301cf6c2e682b921997c91c9a93ff8dd2752
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.4 KB (27375 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d8d62a77423da94daee6dbb73d9f9fbbbcbd8ba774f025c03f7891ab76ed3b38`

```dockerfile
```

-	Layers:
	-	`sha256:7646126ca3e00e0feaf016decc7469d01690f98fcdb960c5b39736b510cb50d4`  
		Last Modified: Wed, 16 Dec 2026 02:27:12 GMT  
		Size: 27.4 KB (27375 bytes)  
		MIME: application/vnd.in-toto+json

## `clickhouse:26.9.52.10-jammy`

```console
$ docker pull clickhouse@sha256:83a134c067aca128ee9f893e722923ef933b797abeafe9b72f9f966dda631a6e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `clickhouse:26.9.52.10-jammy` - linux; amd64

```console
$ docker pull clickhouse@sha256:c933f002aa780bc1a206a8b8dc0c8031feede5fc46c19f6a58afba39d6983459
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **296.4 MB (296388224 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:66ab92eeab35abfab34ec0ab532681d5b91965929616cff27fb202ba8f00d3f6`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Mon, 14 Dec 2026 20:14:08 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:14:08 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:14:08 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:14:13 GMT
ADD file:ce53e00103d03b64ec318929664474576ed41d42faedfc5e39176cabf8dedb07 in / 
# Mon, 14 Dec 2026 20:14:13 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:25:26 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Wed, 16 Dec 2026 02:25:26 GMT
ARG apt_archive=http://archive.ubuntu.com
# Wed, 16 Dec 2026 02:25:26 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Wed, 16 Dec 2026 02:25:26 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Wed, 16 Dec 2026 02:25:26 GMT
ARG REPO_CHANNEL=stable
# Wed, 16 Dec 2026 02:25:26 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Wed, 16 Dec 2026 02:25:26 GMT
ARG VERSION=26.9.52.10
# Wed, 16 Dec 2026 02:25:26 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Wed, 16 Dec 2026 02:25:54 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.52.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update --error-on=any     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:25:54 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.52.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:25:55 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.52.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Wed, 16 Dec 2026 02:25:55 GMT
ENV LANG=en_US.UTF-8
# Wed, 16 Dec 2026 02:25:55 GMT
ENV TZ=UTC
# Wed, 16 Dec 2026 02:25:55 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.52.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 02:25:55 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Wed, 16 Dec 2026 02:25:55 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:25:55 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Wed, 16 Dec 2026 02:25:55 GMT
VOLUME [/var/lib/clickhouse]
# Wed, 16 Dec 2026 02:25:55 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Wed, 16 Dec 2026 02:25:55 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:c9d5474fbbdf42c1b4618ae53b4ed8653f0d60cf1e3bc0f062290a0c717df00a`  
		Last Modified: Mon, 14 Dec 2026 21:35:32 GMT  
		Size: 29.9 MB (29877208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:22e421a6e387980f19d103bc9cdfe00448dda5895d64c7d426afa191cc778758`  
		Last Modified: Wed, 16 Dec 2026 02:26:23 GMT  
		Size: 7.5 MB (7533334 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d6eda6beea2f10cd639b6200d2d4ab8e37ba4fc799ee16ac78ebcd77cf0c0517`  
		Last Modified: Wed, 16 Dec 2026 02:26:27 GMT  
		Size: 258.1 MB (258107370 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b77f85202b90354ad74fae85920a08a3d6638312bee4b4630f13591673d23945`  
		Last Modified: Wed, 16 Dec 2026 02:26:23 GMT  
		Size: 183.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5a246f7ef73b181025cd5b0d23006139e029f250583effe8c0a1a24f153379ba`  
		Last Modified: Wed, 16 Dec 2026 02:26:21 GMT  
		Size: 865.7 KB (865749 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:837989ffef87428f011f3c30c8ad996e3083724e33f1862dd3f0f1253210bba9`  
		Last Modified: Wed, 16 Dec 2026 02:26:22 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:41ddd1c117d8860859da590c298265089821141aba957d52a92b5c3d4d576299`  
		Last Modified: Wed, 16 Dec 2026 02:26:24 GMT  
		Size: 362.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b895c4a1805d9ccc32bf1841908da9ef4e3f5f7d6cb165ff734a750db801bf0d`  
		Last Modified: Wed, 16 Dec 2026 02:26:24 GMT  
		Size: 3.9 KB (3902 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.9.52.10-jammy` - unknown; unknown

```console
$ docker pull clickhouse@sha256:f6b5e2051ce156a86aaa75587a335b3cd7673543e7707a65c4ccf921e0d483a8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.2 KB (27186 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5c06961ecd7a2c1a6ab10123927bec5815c4261864d90c02b997d6519cfc8cad`

```dockerfile
```

-	Layers:
	-	`sha256:a7932cb73931ee659b85f4d6e20f40130448180bf04df94680d0601f90a6bfc7`  
		Last Modified: Wed, 16 Dec 2026 02:26:23 GMT  
		Size: 27.2 KB (27186 bytes)  
		MIME: application/vnd.in-toto+json

### `clickhouse:26.9.52.10-jammy` - linux; arm64 variant v8

```console
$ docker pull clickhouse@sha256:389c9631f9db6f7ff39524e3ae3c9cb6f751dbb06e84aaed98c70e33e91ef295
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **273.0 MB (273025501 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:37ead520f3a41338e4c73c459a8fa5c1b641a98e1d7a0de7f06be55e1afb12d0`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Mon, 14 Dec 2026 20:15:56 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:15:56 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:15:56 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:15:59 GMT
ADD file:99e6c8f4e8aecfe6da8f9637b2dae462ccb9c9596be91df01e01805e76a7057f in / 
# Mon, 14 Dec 2026 20:15:59 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:26:08 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Wed, 16 Dec 2026 02:26:08 GMT
ARG apt_archive=http://archive.ubuntu.com
# Wed, 16 Dec 2026 02:26:08 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Wed, 16 Dec 2026 02:26:08 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Wed, 16 Dec 2026 02:26:08 GMT
ARG REPO_CHANNEL=stable
# Wed, 16 Dec 2026 02:26:08 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Wed, 16 Dec 2026 02:26:08 GMT
ARG VERSION=26.9.52.10
# Wed, 16 Dec 2026 02:26:08 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Wed, 16 Dec 2026 02:26:45 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.52.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update --error-on=any     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:26:46 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.52.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:26:47 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.52.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Wed, 16 Dec 2026 02:26:47 GMT
ENV LANG=en_US.UTF-8
# Wed, 16 Dec 2026 02:26:47 GMT
ENV TZ=UTC
# Wed, 16 Dec 2026 02:26:47 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.52.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 02:26:47 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Wed, 16 Dec 2026 02:26:47 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:26:47 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Wed, 16 Dec 2026 02:26:47 GMT
VOLUME [/var/lib/clickhouse]
# Wed, 16 Dec 2026 02:26:47 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Wed, 16 Dec 2026 02:26:47 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:1d0ec1f7c4a7b50234a6cedf102270d045d296c725dcb79cb445006d136a81a1`  
		Last Modified: Mon, 14 Dec 2026 21:35:39 GMT  
		Size: 27.8 MB (27810367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c13cb4f5def0d1979241f0af4acfcd6b5c840a8f2108c4e498acc327f1e0ce82`  
		Last Modified: Wed, 16 Dec 2026 02:27:13 GMT  
		Size: 7.5 MB (7515574 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:361b1d13df292c3f07d7a8172afa2b1cc6626397b5ffebe67766733e3564e741`  
		Last Modified: Wed, 16 Dec 2026 02:27:17 GMT  
		Size: 236.8 MB (236829244 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ef0d29fc1895e7251fbddd4f07f32a6470037424e07181eb2199d5925b859ecd`  
		Last Modified: Wed, 16 Dec 2026 02:27:12 GMT  
		Size: 183.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:08633e41220e4eda47ed1a7b60dee088c0b19824f88022aafdfae923c9838287`  
		Last Modified: Wed, 16 Dec 2026 02:27:12 GMT  
		Size: 865.8 KB (865752 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:941f4195a4b5a04a30f5300b0a730e4c01e658096161a15efa9f7568dd9a9c68`  
		Last Modified: Wed, 16 Dec 2026 02:27:13 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0a8664afb8a99cc8bfe7291db1ea57db8f4e348f4c0c99b123a72f495af42554`  
		Last Modified: Wed, 16 Dec 2026 02:27:14 GMT  
		Size: 363.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cc3f18baa17c18e9ff0981d28a905b671ada4745fd0ca795bec2fb44a00028d3`  
		Last Modified: Wed, 16 Dec 2026 02:27:14 GMT  
		Size: 3.9 KB (3902 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.9.52.10-jammy` - unknown; unknown

```console
$ docker pull clickhouse@sha256:6a2fb87530b81c40839dde991757301cf6c2e682b921997c91c9a93ff8dd2752
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.4 KB (27375 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d8d62a77423da94daee6dbb73d9f9fbbbcbd8ba774f025c03f7891ab76ed3b38`

```dockerfile
```

-	Layers:
	-	`sha256:7646126ca3e00e0feaf016decc7469d01690f98fcdb960c5b39736b510cb50d4`  
		Last Modified: Wed, 16 Dec 2026 02:27:12 GMT  
		Size: 27.4 KB (27375 bytes)  
		MIME: application/vnd.in-toto+json

## `clickhouse:jammy`

```console
$ docker pull clickhouse@sha256:a86b162ffa6a5d8f2c4da23ef42dcad184cf2cd34c7d82796bc267ea318effd5
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `clickhouse:jammy` - linux; amd64

```console
$ docker pull clickhouse@sha256:bc4759205951c8422aff361db27c321960c6de995156f6bfe5b6faf5fb11a060
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **301.3 MB (301315357 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:40a198c4a43e58ec50dd907b77009b18626acd4a87396e97574200405891c1aa`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Mon, 14 Dec 2026 20:14:08 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:14:08 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:14:08 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:14:13 GMT
ADD file:ce53e00103d03b64ec318929664474576ed41d42faedfc5e39176cabf8dedb07 in / 
# Mon, 14 Dec 2026 20:14:13 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:25:15 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Wed, 16 Dec 2026 02:25:15 GMT
ARG apt_archive=http://archive.ubuntu.com
# Wed, 16 Dec 2026 02:25:15 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Wed, 16 Dec 2026 02:25:15 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN apt_update() { apt-get update --error-on=any || { sed -i -e "s|${apt_archive}|http://archive.ubuntu.com|g" -e "s|${apt_ports_archive}|http://ports.ubuntu.com|g" /etc/apt/sources.list && apt-get update --error-on=any; }; }     && sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt_update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Wed, 16 Dec 2026 02:25:15 GMT
ARG REPO_CHANNEL=stable
# Wed, 16 Dec 2026 02:25:15 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Wed, 16 Dec 2026 02:25:15 GMT
ARG VERSION=26.11.16.15
# Wed, 16 Dec 2026 02:25:15 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Wed, 16 Dec 2026 02:25:54 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.16.15 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local --tmp -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt_update() { apt-get update --error-on=any || { sed -i -e "s|${apt_archive}|http://archive.ubuntu.com|g" -e "s|${apt_ports_archive}|http://ports.ubuntu.com|g" /etc/apt/sources.list && apt-get update --error-on=any; }; }     ; apt_update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt_update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:25:54 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.16.15 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local --tmp -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:25:55 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.16.15 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Wed, 16 Dec 2026 02:25:55 GMT
ENV LANG=en_US.UTF-8
# Wed, 16 Dec 2026 02:25:55 GMT
ENV TZ=UTC
# Wed, 16 Dec 2026 02:25:55 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.16.15 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 02:25:55 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Wed, 16 Dec 2026 02:25:55 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:25:55 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Wed, 16 Dec 2026 02:25:55 GMT
VOLUME [/var/lib/clickhouse]
# Wed, 16 Dec 2026 02:25:55 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Wed, 16 Dec 2026 02:25:55 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:c9d5474fbbdf42c1b4618ae53b4ed8653f0d60cf1e3bc0f062290a0c717df00a`  
		Last Modified: Mon, 14 Dec 2026 21:35:32 GMT  
		Size: 29.9 MB (29877208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d59a3a8f761b09aa9d7a89a6879f24042f1c7c1f86e1fe12f533dd1ebb4149bc`  
		Last Modified: Wed, 16 Dec 2026 02:26:21 GMT  
		Size: 7.5 MB (7533281 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ded55dc021f2af23ff485f717c3ce3f733e47b9f530bc41f15bc42f592ad92ac`  
		Last Modified: Wed, 16 Dec 2026 02:26:25 GMT  
		Size: 263.0 MB (263034554 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:79b20e74f3136cd835da5b0248a5d150465218777ab39dd521f25879020dfa24`  
		Last Modified: Wed, 16 Dec 2026 02:26:21 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5a246f7ef73b181025cd5b0d23006139e029f250583effe8c0a1a24f153379ba`  
		Last Modified: Wed, 16 Dec 2026 02:26:21 GMT  
		Size: 865.7 KB (865749 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:837989ffef87428f011f3c30c8ad996e3083724e33f1862dd3f0f1253210bba9`  
		Last Modified: Wed, 16 Dec 2026 02:26:22 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:126aef8e478cafb8f13cf4992895c337306f2e70fc860840bb511627221fa18d`  
		Last Modified: Wed, 16 Dec 2026 02:26:22 GMT  
		Size: 362.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cdbe1f6da526a6f16297ac42dc6d6c0bb43ea3539e6623d40e5776e8718b36e4`  
		Last Modified: Wed, 16 Dec 2026 02:26:22 GMT  
		Size: 3.9 KB (3901 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:jammy` - unknown; unknown

```console
$ docker pull clickhouse@sha256:acb10044ec2bb85af21a091e3ae4ff4052f55420aef5f1bebbff82d80b752ed1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **29.3 KB (29290 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:be397867bdc1a71fbf03b20b64f8f7b5979da41eb45f979e4d69522c9505ffb0`

```dockerfile
```

-	Layers:
	-	`sha256:c36eda78ee9004245115be3ca64b8e0a1342695b1e4204ffb89d20fd5601b614`  
		Last Modified: Wed, 16 Dec 2026 02:26:21 GMT  
		Size: 29.3 KB (29290 bytes)  
		MIME: application/vnd.in-toto+json

### `clickhouse:jammy` - linux; arm64 variant v8

```console
$ docker pull clickhouse@sha256:acc8253751c6f1fa85ed4d0891cb460095f7d10de7eaf1a97b6ce9ab4ba51563
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **273.7 MB (273719909 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0465d35126c58f632024da1bc8fc2ead7db7d62a8c2e077f0c9c661d34eb18dd`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Mon, 14 Dec 2026 20:15:56 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:15:56 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:15:56 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:15:59 GMT
ADD file:99e6c8f4e8aecfe6da8f9637b2dae462ccb9c9596be91df01e01805e76a7057f in / 
# Mon, 14 Dec 2026 20:15:59 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:26:07 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Wed, 16 Dec 2026 02:26:07 GMT
ARG apt_archive=http://archive.ubuntu.com
# Wed, 16 Dec 2026 02:26:07 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Wed, 16 Dec 2026 02:26:07 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN apt_update() { apt-get update --error-on=any || { sed -i -e "s|${apt_archive}|http://archive.ubuntu.com|g" -e "s|${apt_ports_archive}|http://ports.ubuntu.com|g" /etc/apt/sources.list && apt-get update --error-on=any; }; }     && sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt_update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Wed, 16 Dec 2026 02:26:07 GMT
ARG REPO_CHANNEL=stable
# Wed, 16 Dec 2026 02:26:07 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Wed, 16 Dec 2026 02:26:07 GMT
ARG VERSION=26.11.16.15
# Wed, 16 Dec 2026 02:26:07 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Wed, 16 Dec 2026 02:26:49 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.16.15 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local --tmp -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt_update() { apt-get update --error-on=any || { sed -i -e "s|${apt_archive}|http://archive.ubuntu.com|g" -e "s|${apt_ports_archive}|http://ports.ubuntu.com|g" /etc/apt/sources.list && apt-get update --error-on=any; }; }     ; apt_update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt_update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:26:49 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.16.15 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local --tmp -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:26:50 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.16.15 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Wed, 16 Dec 2026 02:26:50 GMT
ENV LANG=en_US.UTF-8
# Wed, 16 Dec 2026 02:26:50 GMT
ENV TZ=UTC
# Wed, 16 Dec 2026 02:26:50 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.16.15 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 02:26:50 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Wed, 16 Dec 2026 02:26:50 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:26:50 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Wed, 16 Dec 2026 02:26:50 GMT
VOLUME [/var/lib/clickhouse]
# Wed, 16 Dec 2026 02:26:50 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Wed, 16 Dec 2026 02:26:50 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:1d0ec1f7c4a7b50234a6cedf102270d045d296c725dcb79cb445006d136a81a1`  
		Last Modified: Mon, 14 Dec 2026 21:35:39 GMT  
		Size: 27.8 MB (27810367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ce2d27aa63967ceda30be97ecdd22e829f31a2c2fd2f2fa78b48b9d4d643b29d`  
		Last Modified: Wed, 16 Dec 2026 02:27:12 GMT  
		Size: 7.5 MB (7515500 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b2ed2b78b1727027ff435ef8fe6971fd11b51b3b3445a03dc2c9c2ec9f380938`  
		Last Modified: Wed, 16 Dec 2026 02:27:17 GMT  
		Size: 237.5 MB (237523722 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:674755594d52869ddfadf5d1cb3af37f4337ceca7c9f1930adcd4fea53cb539e`  
		Last Modified: Wed, 16 Dec 2026 02:27:12 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:33c10d7b495074632f824c677a964e7ef0e72cf1d117376b7e318e5abc0a222c`  
		Last Modified: Wed, 16 Dec 2026 02:27:12 GMT  
		Size: 865.8 KB (865753 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ba219c3e638b13b5d3f0c556eabeeee18d69e5ea803a57c849e12c0855345fba`  
		Last Modified: Wed, 16 Dec 2026 02:27:13 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9d8f821864a9c3ac76dc5acfe632356bdfa0da5e99eb4d5fbc6e2370593d4f79`  
		Last Modified: Wed, 16 Dec 2026 02:27:13 GMT  
		Size: 363.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f439ea76a34d00e46c515d70b39c78d2d24f041a2ecc130302f63294b598b992`  
		Last Modified: Wed, 16 Dec 2026 02:27:14 GMT  
		Size: 3.9 KB (3903 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:jammy` - unknown; unknown

```console
$ docker pull clickhouse@sha256:f8472d2b9d6ad607067725636820cbb2d39356453b713ac451396cbfae2022b2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **29.5 KB (29502 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bd249bf095def7b078b0b7f2a2413b8731f69d949450e5df0cf863296d89585b`

```dockerfile
```

-	Layers:
	-	`sha256:190d12b6cfbb828780f3de6d8f16fa09442f975f65830dc0ff7f2bcd700db662`  
		Last Modified: Wed, 16 Dec 2026 02:27:12 GMT  
		Size: 29.5 KB (29502 bytes)  
		MIME: application/vnd.in-toto+json

## `clickhouse:latest`

```console
$ docker pull clickhouse@sha256:a86b162ffa6a5d8f2c4da23ef42dcad184cf2cd34c7d82796bc267ea318effd5
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `clickhouse:latest` - linux; amd64

```console
$ docker pull clickhouse@sha256:bc4759205951c8422aff361db27c321960c6de995156f6bfe5b6faf5fb11a060
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **301.3 MB (301315357 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:40a198c4a43e58ec50dd907b77009b18626acd4a87396e97574200405891c1aa`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Mon, 14 Dec 2026 20:14:08 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:14:08 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:14:08 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:14:13 GMT
ADD file:ce53e00103d03b64ec318929664474576ed41d42faedfc5e39176cabf8dedb07 in / 
# Mon, 14 Dec 2026 20:14:13 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:25:15 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Wed, 16 Dec 2026 02:25:15 GMT
ARG apt_archive=http://archive.ubuntu.com
# Wed, 16 Dec 2026 02:25:15 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Wed, 16 Dec 2026 02:25:15 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN apt_update() { apt-get update --error-on=any || { sed -i -e "s|${apt_archive}|http://archive.ubuntu.com|g" -e "s|${apt_ports_archive}|http://ports.ubuntu.com|g" /etc/apt/sources.list && apt-get update --error-on=any; }; }     && sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt_update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Wed, 16 Dec 2026 02:25:15 GMT
ARG REPO_CHANNEL=stable
# Wed, 16 Dec 2026 02:25:15 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Wed, 16 Dec 2026 02:25:15 GMT
ARG VERSION=26.11.16.15
# Wed, 16 Dec 2026 02:25:15 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Wed, 16 Dec 2026 02:25:54 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.16.15 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local --tmp -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt_update() { apt-get update --error-on=any || { sed -i -e "s|${apt_archive}|http://archive.ubuntu.com|g" -e "s|${apt_ports_archive}|http://ports.ubuntu.com|g" /etc/apt/sources.list && apt-get update --error-on=any; }; }     ; apt_update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt_update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:25:54 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.16.15 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local --tmp -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:25:55 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.16.15 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Wed, 16 Dec 2026 02:25:55 GMT
ENV LANG=en_US.UTF-8
# Wed, 16 Dec 2026 02:25:55 GMT
ENV TZ=UTC
# Wed, 16 Dec 2026 02:25:55 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.16.15 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 02:25:55 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Wed, 16 Dec 2026 02:25:55 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:25:55 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Wed, 16 Dec 2026 02:25:55 GMT
VOLUME [/var/lib/clickhouse]
# Wed, 16 Dec 2026 02:25:55 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Wed, 16 Dec 2026 02:25:55 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:c9d5474fbbdf42c1b4618ae53b4ed8653f0d60cf1e3bc0f062290a0c717df00a`  
		Last Modified: Mon, 14 Dec 2026 21:35:32 GMT  
		Size: 29.9 MB (29877208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d59a3a8f761b09aa9d7a89a6879f24042f1c7c1f86e1fe12f533dd1ebb4149bc`  
		Last Modified: Wed, 16 Dec 2026 02:26:21 GMT  
		Size: 7.5 MB (7533281 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ded55dc021f2af23ff485f717c3ce3f733e47b9f530bc41f15bc42f592ad92ac`  
		Last Modified: Wed, 16 Dec 2026 02:26:25 GMT  
		Size: 263.0 MB (263034554 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:79b20e74f3136cd835da5b0248a5d150465218777ab39dd521f25879020dfa24`  
		Last Modified: Wed, 16 Dec 2026 02:26:21 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5a246f7ef73b181025cd5b0d23006139e029f250583effe8c0a1a24f153379ba`  
		Last Modified: Wed, 16 Dec 2026 02:26:21 GMT  
		Size: 865.7 KB (865749 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:837989ffef87428f011f3c30c8ad996e3083724e33f1862dd3f0f1253210bba9`  
		Last Modified: Wed, 16 Dec 2026 02:26:22 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:126aef8e478cafb8f13cf4992895c337306f2e70fc860840bb511627221fa18d`  
		Last Modified: Wed, 16 Dec 2026 02:26:22 GMT  
		Size: 362.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cdbe1f6da526a6f16297ac42dc6d6c0bb43ea3539e6623d40e5776e8718b36e4`  
		Last Modified: Wed, 16 Dec 2026 02:26:22 GMT  
		Size: 3.9 KB (3901 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:latest` - unknown; unknown

```console
$ docker pull clickhouse@sha256:acb10044ec2bb85af21a091e3ae4ff4052f55420aef5f1bebbff82d80b752ed1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **29.3 KB (29290 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:be397867bdc1a71fbf03b20b64f8f7b5979da41eb45f979e4d69522c9505ffb0`

```dockerfile
```

-	Layers:
	-	`sha256:c36eda78ee9004245115be3ca64b8e0a1342695b1e4204ffb89d20fd5601b614`  
		Last Modified: Wed, 16 Dec 2026 02:26:21 GMT  
		Size: 29.3 KB (29290 bytes)  
		MIME: application/vnd.in-toto+json

### `clickhouse:latest` - linux; arm64 variant v8

```console
$ docker pull clickhouse@sha256:acc8253751c6f1fa85ed4d0891cb460095f7d10de7eaf1a97b6ce9ab4ba51563
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **273.7 MB (273719909 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0465d35126c58f632024da1bc8fc2ead7db7d62a8c2e077f0c9c661d34eb18dd`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Mon, 14 Dec 2026 20:15:56 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:15:56 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:15:56 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:15:59 GMT
ADD file:99e6c8f4e8aecfe6da8f9637b2dae462ccb9c9596be91df01e01805e76a7057f in / 
# Mon, 14 Dec 2026 20:15:59 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:26:07 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Wed, 16 Dec 2026 02:26:07 GMT
ARG apt_archive=http://archive.ubuntu.com
# Wed, 16 Dec 2026 02:26:07 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Wed, 16 Dec 2026 02:26:07 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN apt_update() { apt-get update --error-on=any || { sed -i -e "s|${apt_archive}|http://archive.ubuntu.com|g" -e "s|${apt_ports_archive}|http://ports.ubuntu.com|g" /etc/apt/sources.list && apt-get update --error-on=any; }; }     && sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt_update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Wed, 16 Dec 2026 02:26:07 GMT
ARG REPO_CHANNEL=stable
# Wed, 16 Dec 2026 02:26:07 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Wed, 16 Dec 2026 02:26:07 GMT
ARG VERSION=26.11.16.15
# Wed, 16 Dec 2026 02:26:07 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Wed, 16 Dec 2026 02:26:49 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.16.15 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local --tmp -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt_update() { apt-get update --error-on=any || { sed -i -e "s|${apt_archive}|http://archive.ubuntu.com|g" -e "s|${apt_ports_archive}|http://ports.ubuntu.com|g" /etc/apt/sources.list && apt-get update --error-on=any; }; }     ; apt_update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt_update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:26:49 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.16.15 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local --tmp -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:26:50 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.16.15 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Wed, 16 Dec 2026 02:26:50 GMT
ENV LANG=en_US.UTF-8
# Wed, 16 Dec 2026 02:26:50 GMT
ENV TZ=UTC
# Wed, 16 Dec 2026 02:26:50 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.16.15 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 02:26:50 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Wed, 16 Dec 2026 02:26:50 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:26:50 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Wed, 16 Dec 2026 02:26:50 GMT
VOLUME [/var/lib/clickhouse]
# Wed, 16 Dec 2026 02:26:50 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Wed, 16 Dec 2026 02:26:50 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:1d0ec1f7c4a7b50234a6cedf102270d045d296c725dcb79cb445006d136a81a1`  
		Last Modified: Mon, 14 Dec 2026 21:35:39 GMT  
		Size: 27.8 MB (27810367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ce2d27aa63967ceda30be97ecdd22e829f31a2c2fd2f2fa78b48b9d4d643b29d`  
		Last Modified: Wed, 16 Dec 2026 02:27:12 GMT  
		Size: 7.5 MB (7515500 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b2ed2b78b1727027ff435ef8fe6971fd11b51b3b3445a03dc2c9c2ec9f380938`  
		Last Modified: Wed, 16 Dec 2026 02:27:17 GMT  
		Size: 237.5 MB (237523722 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:674755594d52869ddfadf5d1cb3af37f4337ceca7c9f1930adcd4fea53cb539e`  
		Last Modified: Wed, 16 Dec 2026 02:27:12 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:33c10d7b495074632f824c677a964e7ef0e72cf1d117376b7e318e5abc0a222c`  
		Last Modified: Wed, 16 Dec 2026 02:27:12 GMT  
		Size: 865.8 KB (865753 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ba219c3e638b13b5d3f0c556eabeeee18d69e5ea803a57c849e12c0855345fba`  
		Last Modified: Wed, 16 Dec 2026 02:27:13 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9d8f821864a9c3ac76dc5acfe632356bdfa0da5e99eb4d5fbc6e2370593d4f79`  
		Last Modified: Wed, 16 Dec 2026 02:27:13 GMT  
		Size: 363.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f439ea76a34d00e46c515d70b39c78d2d24f041a2ecc130302f63294b598b992`  
		Last Modified: Wed, 16 Dec 2026 02:27:14 GMT  
		Size: 3.9 KB (3903 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:latest` - unknown; unknown

```console
$ docker pull clickhouse@sha256:f8472d2b9d6ad607067725636820cbb2d39356453b713ac451396cbfae2022b2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **29.5 KB (29502 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bd249bf095def7b078b0b7f2a2413b8731f69d949450e5df0cf863296d89585b`

```dockerfile
```

-	Layers:
	-	`sha256:190d12b6cfbb828780f3de6d8f16fa09442f975f65830dc0ff7f2bcd700db662`  
		Last Modified: Wed, 16 Dec 2026 02:27:12 GMT  
		Size: 29.5 KB (29502 bytes)  
		MIME: application/vnd.in-toto+json

## `clickhouse:lts`

```console
$ docker pull clickhouse@sha256:c23667d740a2858fd26033303d9bde4cda06b21cb7ba439aa841fd7613069793
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `clickhouse:lts` - linux; amd64

```console
$ docker pull clickhouse@sha256:fc3a7e2d09963f3047843ee834ca0fc83bc0558b66af80b0a613b766ccb3312c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **280.8 MB (280812139 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6e766a3dc75f9e85efce53f3af169377c127f2e97699a1646cc5770506be2680`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Mon, 14 Dec 2026 20:14:08 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:14:08 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:14:08 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:14:13 GMT
ADD file:ce53e00103d03b64ec318929664474576ed41d42faedfc5e39176cabf8dedb07 in / 
# Mon, 14 Dec 2026 20:14:13 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:25:44 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Wed, 16 Dec 2026 02:25:44 GMT
ARG apt_archive=http://archive.ubuntu.com
# Wed, 16 Dec 2026 02:25:44 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Wed, 16 Dec 2026 02:25:44 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Wed, 16 Dec 2026 02:25:44 GMT
ARG REPO_CHANNEL=stable
# Wed, 16 Dec 2026 02:25:44 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Wed, 16 Dec 2026 02:25:44 GMT
ARG VERSION=26.8.61.11
# Wed, 16 Dec 2026 02:25:44 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Wed, 16 Dec 2026 02:26:11 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.61.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:26:11 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.61.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:26:12 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.61.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Wed, 16 Dec 2026 02:26:12 GMT
ENV LANG=en_US.UTF-8
# Wed, 16 Dec 2026 02:26:12 GMT
ENV TZ=UTC
# Wed, 16 Dec 2026 02:26:13 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.61.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 02:26:13 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Wed, 16 Dec 2026 02:26:13 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:26:13 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Wed, 16 Dec 2026 02:26:13 GMT
VOLUME [/var/lib/clickhouse]
# Wed, 16 Dec 2026 02:26:13 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Wed, 16 Dec 2026 02:26:13 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:c9d5474fbbdf42c1b4618ae53b4ed8653f0d60cf1e3bc0f062290a0c717df00a`  
		Last Modified: Mon, 14 Dec 2026 21:35:32 GMT  
		Size: 29.9 MB (29877208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:400709a5617ec2bf3f01d729fa227b03f863f2434f2d06ea3755624a5144abef`  
		Last Modified: Wed, 16 Dec 2026 02:26:39 GMT  
		Size: 7.5 MB (7533285 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24c9a774aea677c10cdb586ad563f4dd693485836f53da9a091e052d78e67cf8`  
		Last Modified: Wed, 16 Dec 2026 02:26:43 GMT  
		Size: 242.5 MB (242531591 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c336f6a3eba968c8c96ad2669c1bd5ad4a981a144fde6e895c7885f597d66fb9`  
		Last Modified: Wed, 16 Dec 2026 02:26:38 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9b337f8b79c6a5303435b4c1e2ca3a3c2de72fa871d966c85c7d75025b42f989`  
		Last Modified: Wed, 16 Dec 2026 02:26:39 GMT  
		Size: 865.8 KB (865752 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5a33862e8c8f46d429384b7d1ce299bd4c77e1dc0d55ad43f9f29d397ba6a0c3`  
		Last Modified: Wed, 16 Dec 2026 02:26:40 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b08c2546d653d221d2244c2ec90b62c4107a3bc5075332cb70b33d5c6b7a4b38`  
		Last Modified: Wed, 16 Dec 2026 02:26:40 GMT  
		Size: 364.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:db8791407b3a2ae84d083541d13f20fadb9eccc818b2350032e2c67fcb2cd96d`  
		Last Modified: Wed, 16 Dec 2026 02:26:40 GMT  
		Size: 3.6 KB (3638 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:lts` - unknown; unknown

```console
$ docker pull clickhouse@sha256:671a84f255559ee9b8732eac186d27d3dbe7fa648a0f6a2048774dda66f76e43
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.4 KB (27366 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d35d7cb39e93ffef1c40d4072b026bfd9a0e4c92f1361709456e45a228ff9c0f`

```dockerfile
```

-	Layers:
	-	`sha256:8cf8c822a70636d6f8131f2ca75dd3dc8745360761864803fb7063b385e3b8fc`  
		Last Modified: Wed, 16 Dec 2026 02:26:39 GMT  
		Size: 27.4 KB (27366 bytes)  
		MIME: application/vnd.in-toto+json

### `clickhouse:lts` - linux; arm64 variant v8

```console
$ docker pull clickhouse@sha256:c765b82f908ed440700f813f5d4feafdd2127c5a3966bddedd019d9503d376f0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **263.3 MB (263259095 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:843bae9c0dd207c05646d98cf783a9aa8cecb689f4aefcb411de6ea9f7d94c3b`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Mon, 14 Dec 2026 20:15:56 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:15:56 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:15:56 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:15:59 GMT
ADD file:99e6c8f4e8aecfe6da8f9637b2dae462ccb9c9596be91df01e01805e76a7057f in / 
# Mon, 14 Dec 2026 20:15:59 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:26:15 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Wed, 16 Dec 2026 02:26:15 GMT
ARG apt_archive=http://archive.ubuntu.com
# Wed, 16 Dec 2026 02:26:15 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Wed, 16 Dec 2026 02:26:15 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Wed, 16 Dec 2026 02:26:15 GMT
ARG REPO_CHANNEL=stable
# Wed, 16 Dec 2026 02:26:15 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Wed, 16 Dec 2026 02:26:15 GMT
ARG VERSION=26.8.61.11
# Wed, 16 Dec 2026 02:26:15 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Wed, 16 Dec 2026 02:26:45 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.61.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:26:45 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.61.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:26:46 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.61.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Wed, 16 Dec 2026 02:26:46 GMT
ENV LANG=en_US.UTF-8
# Wed, 16 Dec 2026 02:26:46 GMT
ENV TZ=UTC
# Wed, 16 Dec 2026 02:26:46 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.61.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 02:26:46 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Wed, 16 Dec 2026 02:26:46 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:26:46 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Wed, 16 Dec 2026 02:26:46 GMT
VOLUME [/var/lib/clickhouse]
# Wed, 16 Dec 2026 02:26:46 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Wed, 16 Dec 2026 02:26:46 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:1d0ec1f7c4a7b50234a6cedf102270d045d296c725dcb79cb445006d136a81a1`  
		Last Modified: Mon, 14 Dec 2026 21:35:39 GMT  
		Size: 27.8 MB (27810367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4c80bf7515ff5dd17f3f7449ce92c6a5dd1641bc0785fa3da86ee8544b3466e8`  
		Last Modified: Wed, 16 Dec 2026 02:27:08 GMT  
		Size: 7.5 MB (7515552 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6df6ec651984bfe8ec2d7c00648e26ee8f79247df8cb37798ab5f99c09a4fa46`  
		Last Modified: Wed, 16 Dec 2026 02:27:12 GMT  
		Size: 227.1 MB (227063124 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1d17277dd9c9804eb7e24b1c1b352a1f2800e9457c737efd93dcd48ed008ad0a`  
		Last Modified: Wed, 16 Dec 2026 02:27:08 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:258e2a2280a124f709f006c8ba52f088611f27c2f5217287c1f9570d3379f4b6`  
		Last Modified: Wed, 16 Dec 2026 02:27:08 GMT  
		Size: 865.8 KB (865750 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e2aa249086e2846e629727215dcf3800348f84e0096b462b0d583d0ac1b942a2`  
		Last Modified: Wed, 16 Dec 2026 02:27:09 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:033e881922af806dfe133efabed168d7018397c82822389ee8270a8fcb310ca3`  
		Last Modified: Wed, 16 Dec 2026 02:27:09 GMT  
		Size: 363.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:49d3f6ad58709e3aabd4ed67dd0cbdd600da548b53479368c7223cf4cee58b0f`  
		Last Modified: Wed, 16 Dec 2026 02:27:10 GMT  
		Size: 3.6 KB (3638 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:lts` - unknown; unknown

```console
$ docker pull clickhouse@sha256:8a54fe6d74e3d84cfcba9c5f79d95fea549a66cda19ec9331f6f4ad6fb9b3453
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.6 KB (27578 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:68e026866ab22e702dcebb142ba8bee9b195f7d81f5967aef967f802779730d3`

```dockerfile
```

-	Layers:
	-	`sha256:d5951da6692ada4bae206d2019eaabd7677dc39b183cceb2eb978e569ce6b253`  
		Last Modified: Wed, 16 Dec 2026 02:27:08 GMT  
		Size: 27.6 KB (27578 bytes)  
		MIME: application/vnd.in-toto+json

## `clickhouse:lts-jammy`

```console
$ docker pull clickhouse@sha256:c23667d740a2858fd26033303d9bde4cda06b21cb7ba439aa841fd7613069793
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `clickhouse:lts-jammy` - linux; amd64

```console
$ docker pull clickhouse@sha256:fc3a7e2d09963f3047843ee834ca0fc83bc0558b66af80b0a613b766ccb3312c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **280.8 MB (280812139 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6e766a3dc75f9e85efce53f3af169377c127f2e97699a1646cc5770506be2680`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Mon, 14 Dec 2026 20:14:08 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:14:08 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:14:08 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:14:13 GMT
ADD file:ce53e00103d03b64ec318929664474576ed41d42faedfc5e39176cabf8dedb07 in / 
# Mon, 14 Dec 2026 20:14:13 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:25:44 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Wed, 16 Dec 2026 02:25:44 GMT
ARG apt_archive=http://archive.ubuntu.com
# Wed, 16 Dec 2026 02:25:44 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Wed, 16 Dec 2026 02:25:44 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Wed, 16 Dec 2026 02:25:44 GMT
ARG REPO_CHANNEL=stable
# Wed, 16 Dec 2026 02:25:44 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Wed, 16 Dec 2026 02:25:44 GMT
ARG VERSION=26.8.61.11
# Wed, 16 Dec 2026 02:25:44 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Wed, 16 Dec 2026 02:26:11 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.61.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:26:11 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.61.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:26:12 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.61.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Wed, 16 Dec 2026 02:26:12 GMT
ENV LANG=en_US.UTF-8
# Wed, 16 Dec 2026 02:26:12 GMT
ENV TZ=UTC
# Wed, 16 Dec 2026 02:26:13 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.61.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 02:26:13 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Wed, 16 Dec 2026 02:26:13 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:26:13 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Wed, 16 Dec 2026 02:26:13 GMT
VOLUME [/var/lib/clickhouse]
# Wed, 16 Dec 2026 02:26:13 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Wed, 16 Dec 2026 02:26:13 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:c9d5474fbbdf42c1b4618ae53b4ed8653f0d60cf1e3bc0f062290a0c717df00a`  
		Last Modified: Mon, 14 Dec 2026 21:35:32 GMT  
		Size: 29.9 MB (29877208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:400709a5617ec2bf3f01d729fa227b03f863f2434f2d06ea3755624a5144abef`  
		Last Modified: Wed, 16 Dec 2026 02:26:39 GMT  
		Size: 7.5 MB (7533285 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24c9a774aea677c10cdb586ad563f4dd693485836f53da9a091e052d78e67cf8`  
		Last Modified: Wed, 16 Dec 2026 02:26:43 GMT  
		Size: 242.5 MB (242531591 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c336f6a3eba968c8c96ad2669c1bd5ad4a981a144fde6e895c7885f597d66fb9`  
		Last Modified: Wed, 16 Dec 2026 02:26:38 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9b337f8b79c6a5303435b4c1e2ca3a3c2de72fa871d966c85c7d75025b42f989`  
		Last Modified: Wed, 16 Dec 2026 02:26:39 GMT  
		Size: 865.8 KB (865752 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5a33862e8c8f46d429384b7d1ce299bd4c77e1dc0d55ad43f9f29d397ba6a0c3`  
		Last Modified: Wed, 16 Dec 2026 02:26:40 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b08c2546d653d221d2244c2ec90b62c4107a3bc5075332cb70b33d5c6b7a4b38`  
		Last Modified: Wed, 16 Dec 2026 02:26:40 GMT  
		Size: 364.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:db8791407b3a2ae84d083541d13f20fadb9eccc818b2350032e2c67fcb2cd96d`  
		Last Modified: Wed, 16 Dec 2026 02:26:40 GMT  
		Size: 3.6 KB (3638 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:lts-jammy` - unknown; unknown

```console
$ docker pull clickhouse@sha256:671a84f255559ee9b8732eac186d27d3dbe7fa648a0f6a2048774dda66f76e43
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.4 KB (27366 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d35d7cb39e93ffef1c40d4072b026bfd9a0e4c92f1361709456e45a228ff9c0f`

```dockerfile
```

-	Layers:
	-	`sha256:8cf8c822a70636d6f8131f2ca75dd3dc8745360761864803fb7063b385e3b8fc`  
		Last Modified: Wed, 16 Dec 2026 02:26:39 GMT  
		Size: 27.4 KB (27366 bytes)  
		MIME: application/vnd.in-toto+json

### `clickhouse:lts-jammy` - linux; arm64 variant v8

```console
$ docker pull clickhouse@sha256:c765b82f908ed440700f813f5d4feafdd2127c5a3966bddedd019d9503d376f0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **263.3 MB (263259095 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:843bae9c0dd207c05646d98cf783a9aa8cecb689f4aefcb411de6ea9f7d94c3b`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Mon, 14 Dec 2026 20:15:56 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:15:56 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:15:56 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:15:59 GMT
ADD file:99e6c8f4e8aecfe6da8f9637b2dae462ccb9c9596be91df01e01805e76a7057f in / 
# Mon, 14 Dec 2026 20:15:59 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:26:15 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Wed, 16 Dec 2026 02:26:15 GMT
ARG apt_archive=http://archive.ubuntu.com
# Wed, 16 Dec 2026 02:26:15 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Wed, 16 Dec 2026 02:26:15 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Wed, 16 Dec 2026 02:26:15 GMT
ARG REPO_CHANNEL=stable
# Wed, 16 Dec 2026 02:26:15 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Wed, 16 Dec 2026 02:26:15 GMT
ARG VERSION=26.8.61.11
# Wed, 16 Dec 2026 02:26:15 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Wed, 16 Dec 2026 02:26:45 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.61.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:26:45 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.61.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Wed, 16 Dec 2026 02:26:46 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.61.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Wed, 16 Dec 2026 02:26:46 GMT
ENV LANG=en_US.UTF-8
# Wed, 16 Dec 2026 02:26:46 GMT
ENV TZ=UTC
# Wed, 16 Dec 2026 02:26:46 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.61.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 02:26:46 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Wed, 16 Dec 2026 02:26:46 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:26:46 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Wed, 16 Dec 2026 02:26:46 GMT
VOLUME [/var/lib/clickhouse]
# Wed, 16 Dec 2026 02:26:46 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Wed, 16 Dec 2026 02:26:46 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:1d0ec1f7c4a7b50234a6cedf102270d045d296c725dcb79cb445006d136a81a1`  
		Last Modified: Mon, 14 Dec 2026 21:35:39 GMT  
		Size: 27.8 MB (27810367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4c80bf7515ff5dd17f3f7449ce92c6a5dd1641bc0785fa3da86ee8544b3466e8`  
		Last Modified: Wed, 16 Dec 2026 02:27:08 GMT  
		Size: 7.5 MB (7515552 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6df6ec651984bfe8ec2d7c00648e26ee8f79247df8cb37798ab5f99c09a4fa46`  
		Last Modified: Wed, 16 Dec 2026 02:27:12 GMT  
		Size: 227.1 MB (227063124 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1d17277dd9c9804eb7e24b1c1b352a1f2800e9457c737efd93dcd48ed008ad0a`  
		Last Modified: Wed, 16 Dec 2026 02:27:08 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:258e2a2280a124f709f006c8ba52f088611f27c2f5217287c1f9570d3379f4b6`  
		Last Modified: Wed, 16 Dec 2026 02:27:08 GMT  
		Size: 865.8 KB (865750 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e2aa249086e2846e629727215dcf3800348f84e0096b462b0d583d0ac1b942a2`  
		Last Modified: Wed, 16 Dec 2026 02:27:09 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:033e881922af806dfe133efabed168d7018397c82822389ee8270a8fcb310ca3`  
		Last Modified: Wed, 16 Dec 2026 02:27:09 GMT  
		Size: 363.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:49d3f6ad58709e3aabd4ed67dd0cbdd600da548b53479368c7223cf4cee58b0f`  
		Last Modified: Wed, 16 Dec 2026 02:27:10 GMT  
		Size: 3.6 KB (3638 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:lts-jammy` - unknown; unknown

```console
$ docker pull clickhouse@sha256:8a54fe6d74e3d84cfcba9c5f79d95fea549a66cda19ec9331f6f4ad6fb9b3453
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.6 KB (27578 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:68e026866ab22e702dcebb142ba8bee9b195f7d81f5967aef967f802779730d3`

```dockerfile
```

-	Layers:
	-	`sha256:d5951da6692ada4bae206d2019eaabd7677dc39b183cceb2eb978e569ce6b253`  
		Last Modified: Wed, 16 Dec 2026 02:27:08 GMT  
		Size: 27.6 KB (27578 bytes)  
		MIME: application/vnd.in-toto+json
