<!-- THIS FILE IS GENERATED VIA './update-remote.sh' -->

# Tags of `clickhouse`

-	[`clickhouse:26.10`](#clickhouse2610)
-	[`clickhouse:26.10-jammy`](#clickhouse2610-jammy)
-	[`clickhouse:26.10.14`](#clickhouse261014)
-	[`clickhouse:26.10.14-jammy`](#clickhouse261014-jammy)
-	[`clickhouse:26.10.14.14`](#clickhouse26101414)
-	[`clickhouse:26.10.14.14-jammy`](#clickhouse26101414-jammy)
-	[`clickhouse:26.11`](#clickhouse2611)
-	[`clickhouse:26.11-jammy`](#clickhouse2611-jammy)
-	[`clickhouse:26.11.3`](#clickhouse26113)
-	[`clickhouse:26.11.3-jammy`](#clickhouse26113-jammy)
-	[`clickhouse:26.11.3.10`](#clickhouse2611310)
-	[`clickhouse:26.11.3.10-jammy`](#clickhouse2611310-jammy)
-	[`clickhouse:26.3`](#clickhouse263)
-	[`clickhouse:26.3-jammy`](#clickhouse263-jammy)
-	[`clickhouse:26.3.72`](#clickhouse26372)
-	[`clickhouse:26.3.72-jammy`](#clickhouse26372-jammy)
-	[`clickhouse:26.3.72.6`](#clickhouse263726)
-	[`clickhouse:26.3.72.6-jammy`](#clickhouse263726-jammy)
-	[`clickhouse:26.8`](#clickhouse268)
-	[`clickhouse:26.8-jammy`](#clickhouse268-jammy)
-	[`clickhouse:26.8.48`](#clickhouse26848)
-	[`clickhouse:26.8.48-jammy`](#clickhouse26848-jammy)
-	[`clickhouse:26.8.48.11`](#clickhouse2684811)
-	[`clickhouse:26.8.48.11-jammy`](#clickhouse2684811-jammy)
-	[`clickhouse:26.9`](#clickhouse269)
-	[`clickhouse:26.9-jammy`](#clickhouse269-jammy)
-	[`clickhouse:26.9.40`](#clickhouse26940)
-	[`clickhouse:26.9.40-jammy`](#clickhouse26940-jammy)
-	[`clickhouse:26.9.40.9`](#clickhouse269409)
-	[`clickhouse:26.9.40.9-jammy`](#clickhouse269409-jammy)
-	[`clickhouse:jammy`](#clickhousejammy)
-	[`clickhouse:latest`](#clickhouselatest)
-	[`clickhouse:lts`](#clickhouselts)
-	[`clickhouse:lts-jammy`](#clickhouselts-jammy)

## `clickhouse:26.10`

```console
$ docker pull clickhouse@sha256:cb9589fed017a9805178b2ab2922367167ec01e1ac2f4f1dd580333b01471420
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `clickhouse:26.10` - linux; amd64

```console
$ docker pull clickhouse@sha256:d9d57d300e5eecdd08692d04c44e6123f4271164be0babd0c93627100a2580e2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **309.1 MB (309062529 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:62c44e9f6ded55ffb78a60c9ff8b06e09486aa4497a91a252472b543e219df2e`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Tue, 17 Nov 2026 09:18:24 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:18:24 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:18:24 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:18:27 GMT
ADD file:577abcbf057cdd5d520b6dbfa56d772c9fb1fa3dd63cb6db8942d63dfc9d902b in / 
# Tue, 17 Nov 2026 09:18:27 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 19:49:47 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Mon, 30 Nov 2026 19:49:47 GMT
ARG apt_archive=http://archive.ubuntu.com
# Mon, 30 Nov 2026 19:49:47 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Mon, 30 Nov 2026 19:49:47 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Mon, 30 Nov 2026 19:49:47 GMT
ARG REPO_CHANNEL=stable
# Mon, 30 Nov 2026 19:49:47 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Mon, 30 Nov 2026 19:49:47 GMT
ARG VERSION=26.10.14.14
# Mon, 30 Nov 2026 19:49:47 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Mon, 30 Nov 2026 19:50:17 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.14.14 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update --error-on=any     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:50:17 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.14.14 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:50:18 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.14.14 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Mon, 30 Nov 2026 19:50:18 GMT
ENV LANG=en_US.UTF-8
# Mon, 30 Nov 2026 19:50:18 GMT
ENV TZ=UTC
# Mon, 30 Nov 2026 19:50:18 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.14.14 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Mon, 30 Nov 2026 19:50:18 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Mon, 30 Nov 2026 19:50:18 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Mon, 30 Nov 2026 19:50:18 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Mon, 30 Nov 2026 19:50:18 GMT
VOLUME [/var/lib/clickhouse]
# Mon, 30 Nov 2026 19:50:18 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Mon, 30 Nov 2026 19:50:18 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:ba082564e6605eeb2e1abc91a762985d2e8afea393433de08e798c1eee36d028`  
		Last Modified: Tue, 17 Nov 2026 10:29:03 GMT  
		Size: 30.1 MB (30069815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e60686c14c6d95c21edc899632926f2830b3934aba2011cec2f5f96de4c4e3d6`  
		Last Modified: Mon, 30 Nov 2026 19:50:44 GMT  
		Size: 7.5 MB (7549174 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3985403572d6b95a2fd310cb53ee15691ba6649aae3c66fc2b704b9baa6207f7`  
		Last Modified: Mon, 30 Nov 2026 19:50:49 GMT  
		Size: 270.6 MB (270573220 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a90cdee0348c66026cf8af02d8970f38e1a4f2156b67c65cfbd53369374e4f67`  
		Last Modified: Mon, 30 Nov 2026 19:50:43 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:01193aaf9976ac5be0f11341caad5df98d84443f3e3ea33edae363d55977a2b1`  
		Last Modified: Mon, 30 Nov 2026 19:50:44 GMT  
		Size: 865.8 KB (865752 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0c59830d5218a8ec30376dc5e5bd03717740d5dc347b94c75a8482f3d46ae5b2`  
		Last Modified: Mon, 30 Nov 2026 19:50:45 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:927edb0e727a0f5cc876b1ebcba66ac19cf92d21b2821b045b720096e14c7a3c`  
		Last Modified: Mon, 30 Nov 2026 19:50:45 GMT  
		Size: 363.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3974918349c2a24ad959de5880467ffd781044dcb3e7a27ece2a753168e56269`  
		Last Modified: Mon, 30 Nov 2026 19:50:45 GMT  
		Size: 3.9 KB (3903 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.10` - unknown; unknown

```console
$ docker pull clickhouse@sha256:75237e2afdaa229a0fe800fbe4687e18c1eb4ebc15dcb25df341ab32aaf7fdcb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.2 KB (27206 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c754b81973e3f2b95904270139dab57f9f7d9d6d2bdcf1221913b2740ed367df`

```dockerfile
```

-	Layers:
	-	`sha256:ad760e4ae5c21b6e94024295ac2b10fdfd43c890416067692fb0f5db8d7f4958`  
		Last Modified: Mon, 30 Nov 2026 19:50:44 GMT  
		Size: 27.2 KB (27206 bytes)  
		MIME: application/vnd.in-toto+json

### `clickhouse:26.10` - linux; arm64 variant v8

```console
$ docker pull clickhouse@sha256:6f22b67bb95e20805977cbc70e36182bed9a6db05a3a0c234a837465c1a49261
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **283.2 MB (283205817 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fe8ca0477cb02a796f980af355e56f917359b14adc377cc0c76699dab972330f`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Tue, 17 Nov 2026 09:19:59 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:19:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:19:59 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:20:01 GMT
ADD file:6bce4fdebb10a8b24e53d16e55018c30492d5ee28cb2fef5f2d3c884f6604f00 in / 
# Tue, 17 Nov 2026 09:20:01 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 19:48:27 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Mon, 30 Nov 2026 19:48:27 GMT
ARG apt_archive=http://archive.ubuntu.com
# Mon, 30 Nov 2026 19:48:27 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Mon, 30 Nov 2026 19:48:27 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Mon, 30 Nov 2026 19:48:27 GMT
ARG REPO_CHANNEL=stable
# Mon, 30 Nov 2026 19:48:27 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Mon, 30 Nov 2026 19:48:27 GMT
ARG VERSION=26.10.14.14
# Mon, 30 Nov 2026 19:48:27 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Mon, 30 Nov 2026 19:49:02 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.14.14 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update --error-on=any     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:49:02 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.14.14 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:49:04 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.14.14 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Mon, 30 Nov 2026 19:49:04 GMT
ENV LANG=en_US.UTF-8
# Mon, 30 Nov 2026 19:49:04 GMT
ENV TZ=UTC
# Mon, 30 Nov 2026 19:49:04 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.14.14 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Mon, 30 Nov 2026 19:49:04 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Mon, 30 Nov 2026 19:49:04 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Mon, 30 Nov 2026 19:49:04 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Mon, 30 Nov 2026 19:49:04 GMT
VOLUME [/var/lib/clickhouse]
# Mon, 30 Nov 2026 19:49:04 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Mon, 30 Nov 2026 19:49:04 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:f74d428f3a50d80794f319eb7946ab24cf864bf8f7b5ce874517630417932f0c`  
		Last Modified: Tue, 17 Nov 2026 10:29:10 GMT  
		Size: 28.0 MB (28001401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dc174d6fe609e3a52107e031d4d3e82fbd8ce6f6fc8e2fede20ae34a835e0267`  
		Last Modified: Mon, 30 Nov 2026 19:49:27 GMT  
		Size: 7.5 MB (7532169 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:591f29e0fa2f081220560c5c746c88202540f7eccfc28d8c91b481d265f4f371`  
		Last Modified: Mon, 30 Nov 2026 19:49:31 GMT  
		Size: 246.8 MB (246801931 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:33b4683b229f3f75f669298c650457d62d4df5e50fbaa10ae13df75be7e0ef00`  
		Last Modified: Mon, 30 Nov 2026 19:49:26 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:068ae1bd05861395c05b3206b813b88744d58a423dbb9261c559f85d843ddf65`  
		Last Modified: Mon, 30 Nov 2026 19:49:27 GMT  
		Size: 865.8 KB (865752 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e71932f297d239639a12b1356f3b758ebe56e59c8d3190631be2949078caa250`  
		Last Modified: Mon, 30 Nov 2026 19:49:27 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2689a955d7cc659a555fe496c4aaec8969549f3dc4a13d577d2e1a0ad90ea6fa`  
		Last Modified: Mon, 30 Nov 2026 19:49:28 GMT  
		Size: 360.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a6571e36d14dadf7de83d8270180ca50f654f513b6443f3fbfaf7a7a04cb6bdd`  
		Last Modified: Mon, 30 Nov 2026 19:49:28 GMT  
		Size: 3.9 KB (3903 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.10` - unknown; unknown

```console
$ docker pull clickhouse@sha256:88d41d83494311aeabc16e9c566efeb9984f5e00dedf7a914e8d70c5e065c8b3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.4 KB (27394 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:482b3e373b427f777e88e37f9276cd1b24702fe51403157273a585402280ea48`

```dockerfile
```

-	Layers:
	-	`sha256:89de8a4d62ac9f11a709352202bc932520daddf97560b71a9d6c382d4164d13f`  
		Last Modified: Mon, 30 Nov 2026 19:49:26 GMT  
		Size: 27.4 KB (27394 bytes)  
		MIME: application/vnd.in-toto+json

## `clickhouse:26.10-jammy`

```console
$ docker pull clickhouse@sha256:cb9589fed017a9805178b2ab2922367167ec01e1ac2f4f1dd580333b01471420
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `clickhouse:26.10-jammy` - linux; amd64

```console
$ docker pull clickhouse@sha256:d9d57d300e5eecdd08692d04c44e6123f4271164be0babd0c93627100a2580e2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **309.1 MB (309062529 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:62c44e9f6ded55ffb78a60c9ff8b06e09486aa4497a91a252472b543e219df2e`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Tue, 17 Nov 2026 09:18:24 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:18:24 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:18:24 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:18:27 GMT
ADD file:577abcbf057cdd5d520b6dbfa56d772c9fb1fa3dd63cb6db8942d63dfc9d902b in / 
# Tue, 17 Nov 2026 09:18:27 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 19:49:47 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Mon, 30 Nov 2026 19:49:47 GMT
ARG apt_archive=http://archive.ubuntu.com
# Mon, 30 Nov 2026 19:49:47 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Mon, 30 Nov 2026 19:49:47 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Mon, 30 Nov 2026 19:49:47 GMT
ARG REPO_CHANNEL=stable
# Mon, 30 Nov 2026 19:49:47 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Mon, 30 Nov 2026 19:49:47 GMT
ARG VERSION=26.10.14.14
# Mon, 30 Nov 2026 19:49:47 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Mon, 30 Nov 2026 19:50:17 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.14.14 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update --error-on=any     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:50:17 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.14.14 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:50:18 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.14.14 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Mon, 30 Nov 2026 19:50:18 GMT
ENV LANG=en_US.UTF-8
# Mon, 30 Nov 2026 19:50:18 GMT
ENV TZ=UTC
# Mon, 30 Nov 2026 19:50:18 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.14.14 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Mon, 30 Nov 2026 19:50:18 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Mon, 30 Nov 2026 19:50:18 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Mon, 30 Nov 2026 19:50:18 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Mon, 30 Nov 2026 19:50:18 GMT
VOLUME [/var/lib/clickhouse]
# Mon, 30 Nov 2026 19:50:18 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Mon, 30 Nov 2026 19:50:18 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:ba082564e6605eeb2e1abc91a762985d2e8afea393433de08e798c1eee36d028`  
		Last Modified: Tue, 17 Nov 2026 10:29:03 GMT  
		Size: 30.1 MB (30069815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e60686c14c6d95c21edc899632926f2830b3934aba2011cec2f5f96de4c4e3d6`  
		Last Modified: Mon, 30 Nov 2026 19:50:44 GMT  
		Size: 7.5 MB (7549174 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3985403572d6b95a2fd310cb53ee15691ba6649aae3c66fc2b704b9baa6207f7`  
		Last Modified: Mon, 30 Nov 2026 19:50:49 GMT  
		Size: 270.6 MB (270573220 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a90cdee0348c66026cf8af02d8970f38e1a4f2156b67c65cfbd53369374e4f67`  
		Last Modified: Mon, 30 Nov 2026 19:50:43 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:01193aaf9976ac5be0f11341caad5df98d84443f3e3ea33edae363d55977a2b1`  
		Last Modified: Mon, 30 Nov 2026 19:50:44 GMT  
		Size: 865.8 KB (865752 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0c59830d5218a8ec30376dc5e5bd03717740d5dc347b94c75a8482f3d46ae5b2`  
		Last Modified: Mon, 30 Nov 2026 19:50:45 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:927edb0e727a0f5cc876b1ebcba66ac19cf92d21b2821b045b720096e14c7a3c`  
		Last Modified: Mon, 30 Nov 2026 19:50:45 GMT  
		Size: 363.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3974918349c2a24ad959de5880467ffd781044dcb3e7a27ece2a753168e56269`  
		Last Modified: Mon, 30 Nov 2026 19:50:45 GMT  
		Size: 3.9 KB (3903 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.10-jammy` - unknown; unknown

```console
$ docker pull clickhouse@sha256:75237e2afdaa229a0fe800fbe4687e18c1eb4ebc15dcb25df341ab32aaf7fdcb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.2 KB (27206 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c754b81973e3f2b95904270139dab57f9f7d9d6d2bdcf1221913b2740ed367df`

```dockerfile
```

-	Layers:
	-	`sha256:ad760e4ae5c21b6e94024295ac2b10fdfd43c890416067692fb0f5db8d7f4958`  
		Last Modified: Mon, 30 Nov 2026 19:50:44 GMT  
		Size: 27.2 KB (27206 bytes)  
		MIME: application/vnd.in-toto+json

### `clickhouse:26.10-jammy` - linux; arm64 variant v8

```console
$ docker pull clickhouse@sha256:6f22b67bb95e20805977cbc70e36182bed9a6db05a3a0c234a837465c1a49261
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **283.2 MB (283205817 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fe8ca0477cb02a796f980af355e56f917359b14adc377cc0c76699dab972330f`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Tue, 17 Nov 2026 09:19:59 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:19:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:19:59 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:20:01 GMT
ADD file:6bce4fdebb10a8b24e53d16e55018c30492d5ee28cb2fef5f2d3c884f6604f00 in / 
# Tue, 17 Nov 2026 09:20:01 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 19:48:27 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Mon, 30 Nov 2026 19:48:27 GMT
ARG apt_archive=http://archive.ubuntu.com
# Mon, 30 Nov 2026 19:48:27 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Mon, 30 Nov 2026 19:48:27 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Mon, 30 Nov 2026 19:48:27 GMT
ARG REPO_CHANNEL=stable
# Mon, 30 Nov 2026 19:48:27 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Mon, 30 Nov 2026 19:48:27 GMT
ARG VERSION=26.10.14.14
# Mon, 30 Nov 2026 19:48:27 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Mon, 30 Nov 2026 19:49:02 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.14.14 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update --error-on=any     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:49:02 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.14.14 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:49:04 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.14.14 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Mon, 30 Nov 2026 19:49:04 GMT
ENV LANG=en_US.UTF-8
# Mon, 30 Nov 2026 19:49:04 GMT
ENV TZ=UTC
# Mon, 30 Nov 2026 19:49:04 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.14.14 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Mon, 30 Nov 2026 19:49:04 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Mon, 30 Nov 2026 19:49:04 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Mon, 30 Nov 2026 19:49:04 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Mon, 30 Nov 2026 19:49:04 GMT
VOLUME [/var/lib/clickhouse]
# Mon, 30 Nov 2026 19:49:04 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Mon, 30 Nov 2026 19:49:04 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:f74d428f3a50d80794f319eb7946ab24cf864bf8f7b5ce874517630417932f0c`  
		Last Modified: Tue, 17 Nov 2026 10:29:10 GMT  
		Size: 28.0 MB (28001401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dc174d6fe609e3a52107e031d4d3e82fbd8ce6f6fc8e2fede20ae34a835e0267`  
		Last Modified: Mon, 30 Nov 2026 19:49:27 GMT  
		Size: 7.5 MB (7532169 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:591f29e0fa2f081220560c5c746c88202540f7eccfc28d8c91b481d265f4f371`  
		Last Modified: Mon, 30 Nov 2026 19:49:31 GMT  
		Size: 246.8 MB (246801931 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:33b4683b229f3f75f669298c650457d62d4df5e50fbaa10ae13df75be7e0ef00`  
		Last Modified: Mon, 30 Nov 2026 19:49:26 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:068ae1bd05861395c05b3206b813b88744d58a423dbb9261c559f85d843ddf65`  
		Last Modified: Mon, 30 Nov 2026 19:49:27 GMT  
		Size: 865.8 KB (865752 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e71932f297d239639a12b1356f3b758ebe56e59c8d3190631be2949078caa250`  
		Last Modified: Mon, 30 Nov 2026 19:49:27 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2689a955d7cc659a555fe496c4aaec8969549f3dc4a13d577d2e1a0ad90ea6fa`  
		Last Modified: Mon, 30 Nov 2026 19:49:28 GMT  
		Size: 360.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a6571e36d14dadf7de83d8270180ca50f654f513b6443f3fbfaf7a7a04cb6bdd`  
		Last Modified: Mon, 30 Nov 2026 19:49:28 GMT  
		Size: 3.9 KB (3903 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.10-jammy` - unknown; unknown

```console
$ docker pull clickhouse@sha256:88d41d83494311aeabc16e9c566efeb9984f5e00dedf7a914e8d70c5e065c8b3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.4 KB (27394 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:482b3e373b427f777e88e37f9276cd1b24702fe51403157273a585402280ea48`

```dockerfile
```

-	Layers:
	-	`sha256:89de8a4d62ac9f11a709352202bc932520daddf97560b71a9d6c382d4164d13f`  
		Last Modified: Mon, 30 Nov 2026 19:49:26 GMT  
		Size: 27.4 KB (27394 bytes)  
		MIME: application/vnd.in-toto+json

## `clickhouse:26.10.14`

```console
$ docker pull clickhouse@sha256:cb9589fed017a9805178b2ab2922367167ec01e1ac2f4f1dd580333b01471420
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `clickhouse:26.10.14` - linux; amd64

```console
$ docker pull clickhouse@sha256:d9d57d300e5eecdd08692d04c44e6123f4271164be0babd0c93627100a2580e2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **309.1 MB (309062529 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:62c44e9f6ded55ffb78a60c9ff8b06e09486aa4497a91a252472b543e219df2e`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Tue, 17 Nov 2026 09:18:24 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:18:24 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:18:24 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:18:27 GMT
ADD file:577abcbf057cdd5d520b6dbfa56d772c9fb1fa3dd63cb6db8942d63dfc9d902b in / 
# Tue, 17 Nov 2026 09:18:27 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 19:49:47 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Mon, 30 Nov 2026 19:49:47 GMT
ARG apt_archive=http://archive.ubuntu.com
# Mon, 30 Nov 2026 19:49:47 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Mon, 30 Nov 2026 19:49:47 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Mon, 30 Nov 2026 19:49:47 GMT
ARG REPO_CHANNEL=stable
# Mon, 30 Nov 2026 19:49:47 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Mon, 30 Nov 2026 19:49:47 GMT
ARG VERSION=26.10.14.14
# Mon, 30 Nov 2026 19:49:47 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Mon, 30 Nov 2026 19:50:17 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.14.14 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update --error-on=any     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:50:17 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.14.14 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:50:18 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.14.14 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Mon, 30 Nov 2026 19:50:18 GMT
ENV LANG=en_US.UTF-8
# Mon, 30 Nov 2026 19:50:18 GMT
ENV TZ=UTC
# Mon, 30 Nov 2026 19:50:18 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.14.14 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Mon, 30 Nov 2026 19:50:18 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Mon, 30 Nov 2026 19:50:18 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Mon, 30 Nov 2026 19:50:18 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Mon, 30 Nov 2026 19:50:18 GMT
VOLUME [/var/lib/clickhouse]
# Mon, 30 Nov 2026 19:50:18 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Mon, 30 Nov 2026 19:50:18 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:ba082564e6605eeb2e1abc91a762985d2e8afea393433de08e798c1eee36d028`  
		Last Modified: Tue, 17 Nov 2026 10:29:03 GMT  
		Size: 30.1 MB (30069815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e60686c14c6d95c21edc899632926f2830b3934aba2011cec2f5f96de4c4e3d6`  
		Last Modified: Mon, 30 Nov 2026 19:50:44 GMT  
		Size: 7.5 MB (7549174 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3985403572d6b95a2fd310cb53ee15691ba6649aae3c66fc2b704b9baa6207f7`  
		Last Modified: Mon, 30 Nov 2026 19:50:49 GMT  
		Size: 270.6 MB (270573220 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a90cdee0348c66026cf8af02d8970f38e1a4f2156b67c65cfbd53369374e4f67`  
		Last Modified: Mon, 30 Nov 2026 19:50:43 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:01193aaf9976ac5be0f11341caad5df98d84443f3e3ea33edae363d55977a2b1`  
		Last Modified: Mon, 30 Nov 2026 19:50:44 GMT  
		Size: 865.8 KB (865752 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0c59830d5218a8ec30376dc5e5bd03717740d5dc347b94c75a8482f3d46ae5b2`  
		Last Modified: Mon, 30 Nov 2026 19:50:45 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:927edb0e727a0f5cc876b1ebcba66ac19cf92d21b2821b045b720096e14c7a3c`  
		Last Modified: Mon, 30 Nov 2026 19:50:45 GMT  
		Size: 363.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3974918349c2a24ad959de5880467ffd781044dcb3e7a27ece2a753168e56269`  
		Last Modified: Mon, 30 Nov 2026 19:50:45 GMT  
		Size: 3.9 KB (3903 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.10.14` - unknown; unknown

```console
$ docker pull clickhouse@sha256:75237e2afdaa229a0fe800fbe4687e18c1eb4ebc15dcb25df341ab32aaf7fdcb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.2 KB (27206 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c754b81973e3f2b95904270139dab57f9f7d9d6d2bdcf1221913b2740ed367df`

```dockerfile
```

-	Layers:
	-	`sha256:ad760e4ae5c21b6e94024295ac2b10fdfd43c890416067692fb0f5db8d7f4958`  
		Last Modified: Mon, 30 Nov 2026 19:50:44 GMT  
		Size: 27.2 KB (27206 bytes)  
		MIME: application/vnd.in-toto+json

### `clickhouse:26.10.14` - linux; arm64 variant v8

```console
$ docker pull clickhouse@sha256:6f22b67bb95e20805977cbc70e36182bed9a6db05a3a0c234a837465c1a49261
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **283.2 MB (283205817 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fe8ca0477cb02a796f980af355e56f917359b14adc377cc0c76699dab972330f`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Tue, 17 Nov 2026 09:19:59 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:19:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:19:59 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:20:01 GMT
ADD file:6bce4fdebb10a8b24e53d16e55018c30492d5ee28cb2fef5f2d3c884f6604f00 in / 
# Tue, 17 Nov 2026 09:20:01 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 19:48:27 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Mon, 30 Nov 2026 19:48:27 GMT
ARG apt_archive=http://archive.ubuntu.com
# Mon, 30 Nov 2026 19:48:27 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Mon, 30 Nov 2026 19:48:27 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Mon, 30 Nov 2026 19:48:27 GMT
ARG REPO_CHANNEL=stable
# Mon, 30 Nov 2026 19:48:27 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Mon, 30 Nov 2026 19:48:27 GMT
ARG VERSION=26.10.14.14
# Mon, 30 Nov 2026 19:48:27 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Mon, 30 Nov 2026 19:49:02 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.14.14 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update --error-on=any     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:49:02 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.14.14 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:49:04 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.14.14 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Mon, 30 Nov 2026 19:49:04 GMT
ENV LANG=en_US.UTF-8
# Mon, 30 Nov 2026 19:49:04 GMT
ENV TZ=UTC
# Mon, 30 Nov 2026 19:49:04 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.14.14 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Mon, 30 Nov 2026 19:49:04 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Mon, 30 Nov 2026 19:49:04 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Mon, 30 Nov 2026 19:49:04 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Mon, 30 Nov 2026 19:49:04 GMT
VOLUME [/var/lib/clickhouse]
# Mon, 30 Nov 2026 19:49:04 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Mon, 30 Nov 2026 19:49:04 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:f74d428f3a50d80794f319eb7946ab24cf864bf8f7b5ce874517630417932f0c`  
		Last Modified: Tue, 17 Nov 2026 10:29:10 GMT  
		Size: 28.0 MB (28001401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dc174d6fe609e3a52107e031d4d3e82fbd8ce6f6fc8e2fede20ae34a835e0267`  
		Last Modified: Mon, 30 Nov 2026 19:49:27 GMT  
		Size: 7.5 MB (7532169 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:591f29e0fa2f081220560c5c746c88202540f7eccfc28d8c91b481d265f4f371`  
		Last Modified: Mon, 30 Nov 2026 19:49:31 GMT  
		Size: 246.8 MB (246801931 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:33b4683b229f3f75f669298c650457d62d4df5e50fbaa10ae13df75be7e0ef00`  
		Last Modified: Mon, 30 Nov 2026 19:49:26 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:068ae1bd05861395c05b3206b813b88744d58a423dbb9261c559f85d843ddf65`  
		Last Modified: Mon, 30 Nov 2026 19:49:27 GMT  
		Size: 865.8 KB (865752 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e71932f297d239639a12b1356f3b758ebe56e59c8d3190631be2949078caa250`  
		Last Modified: Mon, 30 Nov 2026 19:49:27 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2689a955d7cc659a555fe496c4aaec8969549f3dc4a13d577d2e1a0ad90ea6fa`  
		Last Modified: Mon, 30 Nov 2026 19:49:28 GMT  
		Size: 360.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a6571e36d14dadf7de83d8270180ca50f654f513b6443f3fbfaf7a7a04cb6bdd`  
		Last Modified: Mon, 30 Nov 2026 19:49:28 GMT  
		Size: 3.9 KB (3903 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.10.14` - unknown; unknown

```console
$ docker pull clickhouse@sha256:88d41d83494311aeabc16e9c566efeb9984f5e00dedf7a914e8d70c5e065c8b3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.4 KB (27394 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:482b3e373b427f777e88e37f9276cd1b24702fe51403157273a585402280ea48`

```dockerfile
```

-	Layers:
	-	`sha256:89de8a4d62ac9f11a709352202bc932520daddf97560b71a9d6c382d4164d13f`  
		Last Modified: Mon, 30 Nov 2026 19:49:26 GMT  
		Size: 27.4 KB (27394 bytes)  
		MIME: application/vnd.in-toto+json

## `clickhouse:26.10.14-jammy`

```console
$ docker pull clickhouse@sha256:cb9589fed017a9805178b2ab2922367167ec01e1ac2f4f1dd580333b01471420
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `clickhouse:26.10.14-jammy` - linux; amd64

```console
$ docker pull clickhouse@sha256:d9d57d300e5eecdd08692d04c44e6123f4271164be0babd0c93627100a2580e2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **309.1 MB (309062529 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:62c44e9f6ded55ffb78a60c9ff8b06e09486aa4497a91a252472b543e219df2e`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Tue, 17 Nov 2026 09:18:24 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:18:24 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:18:24 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:18:27 GMT
ADD file:577abcbf057cdd5d520b6dbfa56d772c9fb1fa3dd63cb6db8942d63dfc9d902b in / 
# Tue, 17 Nov 2026 09:18:27 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 19:49:47 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Mon, 30 Nov 2026 19:49:47 GMT
ARG apt_archive=http://archive.ubuntu.com
# Mon, 30 Nov 2026 19:49:47 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Mon, 30 Nov 2026 19:49:47 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Mon, 30 Nov 2026 19:49:47 GMT
ARG REPO_CHANNEL=stable
# Mon, 30 Nov 2026 19:49:47 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Mon, 30 Nov 2026 19:49:47 GMT
ARG VERSION=26.10.14.14
# Mon, 30 Nov 2026 19:49:47 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Mon, 30 Nov 2026 19:50:17 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.14.14 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update --error-on=any     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:50:17 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.14.14 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:50:18 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.14.14 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Mon, 30 Nov 2026 19:50:18 GMT
ENV LANG=en_US.UTF-8
# Mon, 30 Nov 2026 19:50:18 GMT
ENV TZ=UTC
# Mon, 30 Nov 2026 19:50:18 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.14.14 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Mon, 30 Nov 2026 19:50:18 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Mon, 30 Nov 2026 19:50:18 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Mon, 30 Nov 2026 19:50:18 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Mon, 30 Nov 2026 19:50:18 GMT
VOLUME [/var/lib/clickhouse]
# Mon, 30 Nov 2026 19:50:18 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Mon, 30 Nov 2026 19:50:18 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:ba082564e6605eeb2e1abc91a762985d2e8afea393433de08e798c1eee36d028`  
		Last Modified: Tue, 17 Nov 2026 10:29:03 GMT  
		Size: 30.1 MB (30069815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e60686c14c6d95c21edc899632926f2830b3934aba2011cec2f5f96de4c4e3d6`  
		Last Modified: Mon, 30 Nov 2026 19:50:44 GMT  
		Size: 7.5 MB (7549174 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3985403572d6b95a2fd310cb53ee15691ba6649aae3c66fc2b704b9baa6207f7`  
		Last Modified: Mon, 30 Nov 2026 19:50:49 GMT  
		Size: 270.6 MB (270573220 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a90cdee0348c66026cf8af02d8970f38e1a4f2156b67c65cfbd53369374e4f67`  
		Last Modified: Mon, 30 Nov 2026 19:50:43 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:01193aaf9976ac5be0f11341caad5df98d84443f3e3ea33edae363d55977a2b1`  
		Last Modified: Mon, 30 Nov 2026 19:50:44 GMT  
		Size: 865.8 KB (865752 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0c59830d5218a8ec30376dc5e5bd03717740d5dc347b94c75a8482f3d46ae5b2`  
		Last Modified: Mon, 30 Nov 2026 19:50:45 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:927edb0e727a0f5cc876b1ebcba66ac19cf92d21b2821b045b720096e14c7a3c`  
		Last Modified: Mon, 30 Nov 2026 19:50:45 GMT  
		Size: 363.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3974918349c2a24ad959de5880467ffd781044dcb3e7a27ece2a753168e56269`  
		Last Modified: Mon, 30 Nov 2026 19:50:45 GMT  
		Size: 3.9 KB (3903 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.10.14-jammy` - unknown; unknown

```console
$ docker pull clickhouse@sha256:75237e2afdaa229a0fe800fbe4687e18c1eb4ebc15dcb25df341ab32aaf7fdcb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.2 KB (27206 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c754b81973e3f2b95904270139dab57f9f7d9d6d2bdcf1221913b2740ed367df`

```dockerfile
```

-	Layers:
	-	`sha256:ad760e4ae5c21b6e94024295ac2b10fdfd43c890416067692fb0f5db8d7f4958`  
		Last Modified: Mon, 30 Nov 2026 19:50:44 GMT  
		Size: 27.2 KB (27206 bytes)  
		MIME: application/vnd.in-toto+json

### `clickhouse:26.10.14-jammy` - linux; arm64 variant v8

```console
$ docker pull clickhouse@sha256:6f22b67bb95e20805977cbc70e36182bed9a6db05a3a0c234a837465c1a49261
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **283.2 MB (283205817 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fe8ca0477cb02a796f980af355e56f917359b14adc377cc0c76699dab972330f`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Tue, 17 Nov 2026 09:19:59 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:19:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:19:59 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:20:01 GMT
ADD file:6bce4fdebb10a8b24e53d16e55018c30492d5ee28cb2fef5f2d3c884f6604f00 in / 
# Tue, 17 Nov 2026 09:20:01 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 19:48:27 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Mon, 30 Nov 2026 19:48:27 GMT
ARG apt_archive=http://archive.ubuntu.com
# Mon, 30 Nov 2026 19:48:27 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Mon, 30 Nov 2026 19:48:27 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Mon, 30 Nov 2026 19:48:27 GMT
ARG REPO_CHANNEL=stable
# Mon, 30 Nov 2026 19:48:27 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Mon, 30 Nov 2026 19:48:27 GMT
ARG VERSION=26.10.14.14
# Mon, 30 Nov 2026 19:48:27 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Mon, 30 Nov 2026 19:49:02 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.14.14 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update --error-on=any     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:49:02 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.14.14 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:49:04 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.14.14 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Mon, 30 Nov 2026 19:49:04 GMT
ENV LANG=en_US.UTF-8
# Mon, 30 Nov 2026 19:49:04 GMT
ENV TZ=UTC
# Mon, 30 Nov 2026 19:49:04 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.14.14 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Mon, 30 Nov 2026 19:49:04 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Mon, 30 Nov 2026 19:49:04 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Mon, 30 Nov 2026 19:49:04 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Mon, 30 Nov 2026 19:49:04 GMT
VOLUME [/var/lib/clickhouse]
# Mon, 30 Nov 2026 19:49:04 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Mon, 30 Nov 2026 19:49:04 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:f74d428f3a50d80794f319eb7946ab24cf864bf8f7b5ce874517630417932f0c`  
		Last Modified: Tue, 17 Nov 2026 10:29:10 GMT  
		Size: 28.0 MB (28001401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dc174d6fe609e3a52107e031d4d3e82fbd8ce6f6fc8e2fede20ae34a835e0267`  
		Last Modified: Mon, 30 Nov 2026 19:49:27 GMT  
		Size: 7.5 MB (7532169 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:591f29e0fa2f081220560c5c746c88202540f7eccfc28d8c91b481d265f4f371`  
		Last Modified: Mon, 30 Nov 2026 19:49:31 GMT  
		Size: 246.8 MB (246801931 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:33b4683b229f3f75f669298c650457d62d4df5e50fbaa10ae13df75be7e0ef00`  
		Last Modified: Mon, 30 Nov 2026 19:49:26 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:068ae1bd05861395c05b3206b813b88744d58a423dbb9261c559f85d843ddf65`  
		Last Modified: Mon, 30 Nov 2026 19:49:27 GMT  
		Size: 865.8 KB (865752 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e71932f297d239639a12b1356f3b758ebe56e59c8d3190631be2949078caa250`  
		Last Modified: Mon, 30 Nov 2026 19:49:27 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2689a955d7cc659a555fe496c4aaec8969549f3dc4a13d577d2e1a0ad90ea6fa`  
		Last Modified: Mon, 30 Nov 2026 19:49:28 GMT  
		Size: 360.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a6571e36d14dadf7de83d8270180ca50f654f513b6443f3fbfaf7a7a04cb6bdd`  
		Last Modified: Mon, 30 Nov 2026 19:49:28 GMT  
		Size: 3.9 KB (3903 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.10.14-jammy` - unknown; unknown

```console
$ docker pull clickhouse@sha256:88d41d83494311aeabc16e9c566efeb9984f5e00dedf7a914e8d70c5e065c8b3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.4 KB (27394 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:482b3e373b427f777e88e37f9276cd1b24702fe51403157273a585402280ea48`

```dockerfile
```

-	Layers:
	-	`sha256:89de8a4d62ac9f11a709352202bc932520daddf97560b71a9d6c382d4164d13f`  
		Last Modified: Mon, 30 Nov 2026 19:49:26 GMT  
		Size: 27.4 KB (27394 bytes)  
		MIME: application/vnd.in-toto+json

## `clickhouse:26.10.14.14`

```console
$ docker pull clickhouse@sha256:cb9589fed017a9805178b2ab2922367167ec01e1ac2f4f1dd580333b01471420
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `clickhouse:26.10.14.14` - linux; amd64

```console
$ docker pull clickhouse@sha256:d9d57d300e5eecdd08692d04c44e6123f4271164be0babd0c93627100a2580e2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **309.1 MB (309062529 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:62c44e9f6ded55ffb78a60c9ff8b06e09486aa4497a91a252472b543e219df2e`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Tue, 17 Nov 2026 09:18:24 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:18:24 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:18:24 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:18:27 GMT
ADD file:577abcbf057cdd5d520b6dbfa56d772c9fb1fa3dd63cb6db8942d63dfc9d902b in / 
# Tue, 17 Nov 2026 09:18:27 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 19:49:47 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Mon, 30 Nov 2026 19:49:47 GMT
ARG apt_archive=http://archive.ubuntu.com
# Mon, 30 Nov 2026 19:49:47 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Mon, 30 Nov 2026 19:49:47 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Mon, 30 Nov 2026 19:49:47 GMT
ARG REPO_CHANNEL=stable
# Mon, 30 Nov 2026 19:49:47 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Mon, 30 Nov 2026 19:49:47 GMT
ARG VERSION=26.10.14.14
# Mon, 30 Nov 2026 19:49:47 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Mon, 30 Nov 2026 19:50:17 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.14.14 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update --error-on=any     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:50:17 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.14.14 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:50:18 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.14.14 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Mon, 30 Nov 2026 19:50:18 GMT
ENV LANG=en_US.UTF-8
# Mon, 30 Nov 2026 19:50:18 GMT
ENV TZ=UTC
# Mon, 30 Nov 2026 19:50:18 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.14.14 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Mon, 30 Nov 2026 19:50:18 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Mon, 30 Nov 2026 19:50:18 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Mon, 30 Nov 2026 19:50:18 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Mon, 30 Nov 2026 19:50:18 GMT
VOLUME [/var/lib/clickhouse]
# Mon, 30 Nov 2026 19:50:18 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Mon, 30 Nov 2026 19:50:18 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:ba082564e6605eeb2e1abc91a762985d2e8afea393433de08e798c1eee36d028`  
		Last Modified: Tue, 17 Nov 2026 10:29:03 GMT  
		Size: 30.1 MB (30069815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e60686c14c6d95c21edc899632926f2830b3934aba2011cec2f5f96de4c4e3d6`  
		Last Modified: Mon, 30 Nov 2026 19:50:44 GMT  
		Size: 7.5 MB (7549174 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3985403572d6b95a2fd310cb53ee15691ba6649aae3c66fc2b704b9baa6207f7`  
		Last Modified: Mon, 30 Nov 2026 19:50:49 GMT  
		Size: 270.6 MB (270573220 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a90cdee0348c66026cf8af02d8970f38e1a4f2156b67c65cfbd53369374e4f67`  
		Last Modified: Mon, 30 Nov 2026 19:50:43 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:01193aaf9976ac5be0f11341caad5df98d84443f3e3ea33edae363d55977a2b1`  
		Last Modified: Mon, 30 Nov 2026 19:50:44 GMT  
		Size: 865.8 KB (865752 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0c59830d5218a8ec30376dc5e5bd03717740d5dc347b94c75a8482f3d46ae5b2`  
		Last Modified: Mon, 30 Nov 2026 19:50:45 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:927edb0e727a0f5cc876b1ebcba66ac19cf92d21b2821b045b720096e14c7a3c`  
		Last Modified: Mon, 30 Nov 2026 19:50:45 GMT  
		Size: 363.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3974918349c2a24ad959de5880467ffd781044dcb3e7a27ece2a753168e56269`  
		Last Modified: Mon, 30 Nov 2026 19:50:45 GMT  
		Size: 3.9 KB (3903 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.10.14.14` - unknown; unknown

```console
$ docker pull clickhouse@sha256:75237e2afdaa229a0fe800fbe4687e18c1eb4ebc15dcb25df341ab32aaf7fdcb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.2 KB (27206 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c754b81973e3f2b95904270139dab57f9f7d9d6d2bdcf1221913b2740ed367df`

```dockerfile
```

-	Layers:
	-	`sha256:ad760e4ae5c21b6e94024295ac2b10fdfd43c890416067692fb0f5db8d7f4958`  
		Last Modified: Mon, 30 Nov 2026 19:50:44 GMT  
		Size: 27.2 KB (27206 bytes)  
		MIME: application/vnd.in-toto+json

### `clickhouse:26.10.14.14` - linux; arm64 variant v8

```console
$ docker pull clickhouse@sha256:6f22b67bb95e20805977cbc70e36182bed9a6db05a3a0c234a837465c1a49261
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **283.2 MB (283205817 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fe8ca0477cb02a796f980af355e56f917359b14adc377cc0c76699dab972330f`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Tue, 17 Nov 2026 09:19:59 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:19:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:19:59 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:20:01 GMT
ADD file:6bce4fdebb10a8b24e53d16e55018c30492d5ee28cb2fef5f2d3c884f6604f00 in / 
# Tue, 17 Nov 2026 09:20:01 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 19:48:27 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Mon, 30 Nov 2026 19:48:27 GMT
ARG apt_archive=http://archive.ubuntu.com
# Mon, 30 Nov 2026 19:48:27 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Mon, 30 Nov 2026 19:48:27 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Mon, 30 Nov 2026 19:48:27 GMT
ARG REPO_CHANNEL=stable
# Mon, 30 Nov 2026 19:48:27 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Mon, 30 Nov 2026 19:48:27 GMT
ARG VERSION=26.10.14.14
# Mon, 30 Nov 2026 19:48:27 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Mon, 30 Nov 2026 19:49:02 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.14.14 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update --error-on=any     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:49:02 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.14.14 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:49:04 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.14.14 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Mon, 30 Nov 2026 19:49:04 GMT
ENV LANG=en_US.UTF-8
# Mon, 30 Nov 2026 19:49:04 GMT
ENV TZ=UTC
# Mon, 30 Nov 2026 19:49:04 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.14.14 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Mon, 30 Nov 2026 19:49:04 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Mon, 30 Nov 2026 19:49:04 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Mon, 30 Nov 2026 19:49:04 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Mon, 30 Nov 2026 19:49:04 GMT
VOLUME [/var/lib/clickhouse]
# Mon, 30 Nov 2026 19:49:04 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Mon, 30 Nov 2026 19:49:04 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:f74d428f3a50d80794f319eb7946ab24cf864bf8f7b5ce874517630417932f0c`  
		Last Modified: Tue, 17 Nov 2026 10:29:10 GMT  
		Size: 28.0 MB (28001401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dc174d6fe609e3a52107e031d4d3e82fbd8ce6f6fc8e2fede20ae34a835e0267`  
		Last Modified: Mon, 30 Nov 2026 19:49:27 GMT  
		Size: 7.5 MB (7532169 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:591f29e0fa2f081220560c5c746c88202540f7eccfc28d8c91b481d265f4f371`  
		Last Modified: Mon, 30 Nov 2026 19:49:31 GMT  
		Size: 246.8 MB (246801931 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:33b4683b229f3f75f669298c650457d62d4df5e50fbaa10ae13df75be7e0ef00`  
		Last Modified: Mon, 30 Nov 2026 19:49:26 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:068ae1bd05861395c05b3206b813b88744d58a423dbb9261c559f85d843ddf65`  
		Last Modified: Mon, 30 Nov 2026 19:49:27 GMT  
		Size: 865.8 KB (865752 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e71932f297d239639a12b1356f3b758ebe56e59c8d3190631be2949078caa250`  
		Last Modified: Mon, 30 Nov 2026 19:49:27 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2689a955d7cc659a555fe496c4aaec8969549f3dc4a13d577d2e1a0ad90ea6fa`  
		Last Modified: Mon, 30 Nov 2026 19:49:28 GMT  
		Size: 360.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a6571e36d14dadf7de83d8270180ca50f654f513b6443f3fbfaf7a7a04cb6bdd`  
		Last Modified: Mon, 30 Nov 2026 19:49:28 GMT  
		Size: 3.9 KB (3903 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.10.14.14` - unknown; unknown

```console
$ docker pull clickhouse@sha256:88d41d83494311aeabc16e9c566efeb9984f5e00dedf7a914e8d70c5e065c8b3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.4 KB (27394 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:482b3e373b427f777e88e37f9276cd1b24702fe51403157273a585402280ea48`

```dockerfile
```

-	Layers:
	-	`sha256:89de8a4d62ac9f11a709352202bc932520daddf97560b71a9d6c382d4164d13f`  
		Last Modified: Mon, 30 Nov 2026 19:49:26 GMT  
		Size: 27.4 KB (27394 bytes)  
		MIME: application/vnd.in-toto+json

## `clickhouse:26.10.14.14-jammy`

```console
$ docker pull clickhouse@sha256:cb9589fed017a9805178b2ab2922367167ec01e1ac2f4f1dd580333b01471420
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `clickhouse:26.10.14.14-jammy` - linux; amd64

```console
$ docker pull clickhouse@sha256:d9d57d300e5eecdd08692d04c44e6123f4271164be0babd0c93627100a2580e2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **309.1 MB (309062529 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:62c44e9f6ded55ffb78a60c9ff8b06e09486aa4497a91a252472b543e219df2e`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Tue, 17 Nov 2026 09:18:24 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:18:24 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:18:24 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:18:27 GMT
ADD file:577abcbf057cdd5d520b6dbfa56d772c9fb1fa3dd63cb6db8942d63dfc9d902b in / 
# Tue, 17 Nov 2026 09:18:27 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 19:49:47 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Mon, 30 Nov 2026 19:49:47 GMT
ARG apt_archive=http://archive.ubuntu.com
# Mon, 30 Nov 2026 19:49:47 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Mon, 30 Nov 2026 19:49:47 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Mon, 30 Nov 2026 19:49:47 GMT
ARG REPO_CHANNEL=stable
# Mon, 30 Nov 2026 19:49:47 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Mon, 30 Nov 2026 19:49:47 GMT
ARG VERSION=26.10.14.14
# Mon, 30 Nov 2026 19:49:47 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Mon, 30 Nov 2026 19:50:17 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.14.14 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update --error-on=any     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:50:17 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.14.14 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:50:18 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.14.14 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Mon, 30 Nov 2026 19:50:18 GMT
ENV LANG=en_US.UTF-8
# Mon, 30 Nov 2026 19:50:18 GMT
ENV TZ=UTC
# Mon, 30 Nov 2026 19:50:18 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.14.14 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Mon, 30 Nov 2026 19:50:18 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Mon, 30 Nov 2026 19:50:18 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Mon, 30 Nov 2026 19:50:18 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Mon, 30 Nov 2026 19:50:18 GMT
VOLUME [/var/lib/clickhouse]
# Mon, 30 Nov 2026 19:50:18 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Mon, 30 Nov 2026 19:50:18 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:ba082564e6605eeb2e1abc91a762985d2e8afea393433de08e798c1eee36d028`  
		Last Modified: Tue, 17 Nov 2026 10:29:03 GMT  
		Size: 30.1 MB (30069815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e60686c14c6d95c21edc899632926f2830b3934aba2011cec2f5f96de4c4e3d6`  
		Last Modified: Mon, 30 Nov 2026 19:50:44 GMT  
		Size: 7.5 MB (7549174 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3985403572d6b95a2fd310cb53ee15691ba6649aae3c66fc2b704b9baa6207f7`  
		Last Modified: Mon, 30 Nov 2026 19:50:49 GMT  
		Size: 270.6 MB (270573220 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a90cdee0348c66026cf8af02d8970f38e1a4f2156b67c65cfbd53369374e4f67`  
		Last Modified: Mon, 30 Nov 2026 19:50:43 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:01193aaf9976ac5be0f11341caad5df98d84443f3e3ea33edae363d55977a2b1`  
		Last Modified: Mon, 30 Nov 2026 19:50:44 GMT  
		Size: 865.8 KB (865752 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0c59830d5218a8ec30376dc5e5bd03717740d5dc347b94c75a8482f3d46ae5b2`  
		Last Modified: Mon, 30 Nov 2026 19:50:45 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:927edb0e727a0f5cc876b1ebcba66ac19cf92d21b2821b045b720096e14c7a3c`  
		Last Modified: Mon, 30 Nov 2026 19:50:45 GMT  
		Size: 363.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3974918349c2a24ad959de5880467ffd781044dcb3e7a27ece2a753168e56269`  
		Last Modified: Mon, 30 Nov 2026 19:50:45 GMT  
		Size: 3.9 KB (3903 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.10.14.14-jammy` - unknown; unknown

```console
$ docker pull clickhouse@sha256:75237e2afdaa229a0fe800fbe4687e18c1eb4ebc15dcb25df341ab32aaf7fdcb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.2 KB (27206 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c754b81973e3f2b95904270139dab57f9f7d9d6d2bdcf1221913b2740ed367df`

```dockerfile
```

-	Layers:
	-	`sha256:ad760e4ae5c21b6e94024295ac2b10fdfd43c890416067692fb0f5db8d7f4958`  
		Last Modified: Mon, 30 Nov 2026 19:50:44 GMT  
		Size: 27.2 KB (27206 bytes)  
		MIME: application/vnd.in-toto+json

### `clickhouse:26.10.14.14-jammy` - linux; arm64 variant v8

```console
$ docker pull clickhouse@sha256:6f22b67bb95e20805977cbc70e36182bed9a6db05a3a0c234a837465c1a49261
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **283.2 MB (283205817 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fe8ca0477cb02a796f980af355e56f917359b14adc377cc0c76699dab972330f`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Tue, 17 Nov 2026 09:19:59 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:19:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:19:59 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:20:01 GMT
ADD file:6bce4fdebb10a8b24e53d16e55018c30492d5ee28cb2fef5f2d3c884f6604f00 in / 
# Tue, 17 Nov 2026 09:20:01 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 19:48:27 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Mon, 30 Nov 2026 19:48:27 GMT
ARG apt_archive=http://archive.ubuntu.com
# Mon, 30 Nov 2026 19:48:27 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Mon, 30 Nov 2026 19:48:27 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Mon, 30 Nov 2026 19:48:27 GMT
ARG REPO_CHANNEL=stable
# Mon, 30 Nov 2026 19:48:27 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Mon, 30 Nov 2026 19:48:27 GMT
ARG VERSION=26.10.14.14
# Mon, 30 Nov 2026 19:48:27 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Mon, 30 Nov 2026 19:49:02 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.14.14 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update --error-on=any     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:49:02 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.14.14 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:49:04 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.14.14 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Mon, 30 Nov 2026 19:49:04 GMT
ENV LANG=en_US.UTF-8
# Mon, 30 Nov 2026 19:49:04 GMT
ENV TZ=UTC
# Mon, 30 Nov 2026 19:49:04 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.14.14 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Mon, 30 Nov 2026 19:49:04 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Mon, 30 Nov 2026 19:49:04 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Mon, 30 Nov 2026 19:49:04 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Mon, 30 Nov 2026 19:49:04 GMT
VOLUME [/var/lib/clickhouse]
# Mon, 30 Nov 2026 19:49:04 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Mon, 30 Nov 2026 19:49:04 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:f74d428f3a50d80794f319eb7946ab24cf864bf8f7b5ce874517630417932f0c`  
		Last Modified: Tue, 17 Nov 2026 10:29:10 GMT  
		Size: 28.0 MB (28001401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dc174d6fe609e3a52107e031d4d3e82fbd8ce6f6fc8e2fede20ae34a835e0267`  
		Last Modified: Mon, 30 Nov 2026 19:49:27 GMT  
		Size: 7.5 MB (7532169 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:591f29e0fa2f081220560c5c746c88202540f7eccfc28d8c91b481d265f4f371`  
		Last Modified: Mon, 30 Nov 2026 19:49:31 GMT  
		Size: 246.8 MB (246801931 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:33b4683b229f3f75f669298c650457d62d4df5e50fbaa10ae13df75be7e0ef00`  
		Last Modified: Mon, 30 Nov 2026 19:49:26 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:068ae1bd05861395c05b3206b813b88744d58a423dbb9261c559f85d843ddf65`  
		Last Modified: Mon, 30 Nov 2026 19:49:27 GMT  
		Size: 865.8 KB (865752 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e71932f297d239639a12b1356f3b758ebe56e59c8d3190631be2949078caa250`  
		Last Modified: Mon, 30 Nov 2026 19:49:27 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2689a955d7cc659a555fe496c4aaec8969549f3dc4a13d577d2e1a0ad90ea6fa`  
		Last Modified: Mon, 30 Nov 2026 19:49:28 GMT  
		Size: 360.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a6571e36d14dadf7de83d8270180ca50f654f513b6443f3fbfaf7a7a04cb6bdd`  
		Last Modified: Mon, 30 Nov 2026 19:49:28 GMT  
		Size: 3.9 KB (3903 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.10.14.14-jammy` - unknown; unknown

```console
$ docker pull clickhouse@sha256:88d41d83494311aeabc16e9c566efeb9984f5e00dedf7a914e8d70c5e065c8b3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.4 KB (27394 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:482b3e373b427f777e88e37f9276cd1b24702fe51403157273a585402280ea48`

```dockerfile
```

-	Layers:
	-	`sha256:89de8a4d62ac9f11a709352202bc932520daddf97560b71a9d6c382d4164d13f`  
		Last Modified: Mon, 30 Nov 2026 19:49:26 GMT  
		Size: 27.4 KB (27394 bytes)  
		MIME: application/vnd.in-toto+json

## `clickhouse:26.11`

```console
$ docker pull clickhouse@sha256:69c9c2981d3323ebdca513e4d78eb92b6b92abdcca305f9855ef639424790a64
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `clickhouse:26.11` - linux; amd64

```console
$ docker pull clickhouse@sha256:3321880203d7e89b06c7bcae40aa5181cce2177c6203ef2d3fb65a01bf75436c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **301.3 MB (301260310 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bdf41d0c7d42cb4f24414b8aa6022935d52af0c05b501d735a768bbb58c41dd3`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Tue, 17 Nov 2026 09:18:24 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:18:24 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:18:24 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:18:27 GMT
ADD file:577abcbf057cdd5d520b6dbfa56d772c9fb1fa3dd63cb6db8942d63dfc9d902b in / 
# Tue, 17 Nov 2026 09:18:27 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 19:49:46 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Mon, 30 Nov 2026 19:49:46 GMT
ARG apt_archive=http://archive.ubuntu.com
# Mon, 30 Nov 2026 19:49:46 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Mon, 30 Nov 2026 19:49:46 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN apt_update() { apt-get update --error-on=any || { sed -i -e "s|${apt_archive}|http://archive.ubuntu.com|g" -e "s|${apt_ports_archive}|http://ports.ubuntu.com|g" /etc/apt/sources.list && apt-get update --error-on=any; }; }     && sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt_update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Mon, 30 Nov 2026 19:49:46 GMT
ARG REPO_CHANNEL=stable
# Mon, 30 Nov 2026 19:49:46 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Mon, 30 Nov 2026 19:49:46 GMT
ARG VERSION=26.11.3.10
# Mon, 30 Nov 2026 19:49:46 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Mon, 30 Nov 2026 19:50:13 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.3.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local --tmp -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt_update() { apt-get update --error-on=any || { sed -i -e "s|${apt_archive}|http://archive.ubuntu.com|g" -e "s|${apt_ports_archive}|http://ports.ubuntu.com|g" /etc/apt/sources.list && apt-get update --error-on=any; }; }     ; apt_update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt_update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:50:14 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.3.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local --tmp -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:50:15 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.3.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Mon, 30 Nov 2026 19:50:15 GMT
ENV LANG=en_US.UTF-8
# Mon, 30 Nov 2026 19:50:15 GMT
ENV TZ=UTC
# Mon, 30 Nov 2026 19:50:15 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.3.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Mon, 30 Nov 2026 19:50:15 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Mon, 30 Nov 2026 19:50:15 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Mon, 30 Nov 2026 19:50:15 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Mon, 30 Nov 2026 19:50:15 GMT
VOLUME [/var/lib/clickhouse]
# Mon, 30 Nov 2026 19:50:15 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Mon, 30 Nov 2026 19:50:15 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:ba082564e6605eeb2e1abc91a762985d2e8afea393433de08e798c1eee36d028`  
		Last Modified: Tue, 17 Nov 2026 10:29:03 GMT  
		Size: 30.1 MB (30069815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:681a43eb3f28b56d734563d6ab8ede05be408e435b2088a7e1cc2a7d2655694d`  
		Last Modified: Mon, 30 Nov 2026 19:50:41 GMT  
		Size: 7.5 MB (7549089 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:761e4917eb5e41aa035701c233b5ca53f53c26699ed3d8669146efc63446a3f3`  
		Last Modified: Mon, 30 Nov 2026 19:50:46 GMT  
		Size: 262.8 MB (262771090 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9fc977b43bfcad86904a3b76af5c4f355d33512429c78cd9d4853dddb3d668aa`  
		Last Modified: Mon, 30 Nov 2026 19:50:41 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b5ba3e364a66ca722930037a5b7a8667893b42fa522261ef7dab7414f57d8855`  
		Last Modified: Mon, 30 Nov 2026 19:50:41 GMT  
		Size: 865.8 KB (865750 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:415c70d31d6e5941d6b2186ea92dbde166eed362193aeadbf517ce7245617ba7`  
		Last Modified: Mon, 30 Nov 2026 19:50:42 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b16ec05add6f9abeb44d68977585149c7e0085f51a1cd48417a01d7a3085e812`  
		Last Modified: Mon, 30 Nov 2026 19:50:42 GMT  
		Size: 362.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ede61c01b5d095649bb66a196b7422080a3c64aa2597bfeb572bf82d70311a59`  
		Last Modified: Mon, 30 Nov 2026 19:50:42 GMT  
		Size: 3.9 KB (3902 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.11` - unknown; unknown

```console
$ docker pull clickhouse@sha256:c0b8a97dff6b5676cd65e9a23a2647dd278d879692603cb67347bdfc9344fc6b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **29.3 KB (29275 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1226310a19695a770f41e5f842dbc9c97009fc6acbabf770910bb2ccba1b4bc4`

```dockerfile
```

-	Layers:
	-	`sha256:27146ed7deb5d170b174481fab6ce92ec61cf006a4e0a4bd9b6a3eba59334ec6`  
		Last Modified: Mon, 30 Nov 2026 19:50:41 GMT  
		Size: 29.3 KB (29275 bytes)  
		MIME: application/vnd.in-toto+json

### `clickhouse:26.11` - linux; arm64 variant v8

```console
$ docker pull clickhouse@sha256:b46e214dca038a255f039befaef9f1d135da1190eee9344105934b5036c444bd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **273.8 MB (273765197 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e5f1e40673976e25825d52a02dc8215186a17e6358ff36d51e45f13e599c228e`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Tue, 17 Nov 2026 09:19:59 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:19:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:19:59 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:20:01 GMT
ADD file:6bce4fdebb10a8b24e53d16e55018c30492d5ee28cb2fef5f2d3c884f6604f00 in / 
# Tue, 17 Nov 2026 09:20:01 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 19:48:24 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Mon, 30 Nov 2026 19:48:24 GMT
ARG apt_archive=http://archive.ubuntu.com
# Mon, 30 Nov 2026 19:48:24 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Mon, 30 Nov 2026 19:48:24 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN apt_update() { apt-get update --error-on=any || { sed -i -e "s|${apt_archive}|http://archive.ubuntu.com|g" -e "s|${apt_ports_archive}|http://ports.ubuntu.com|g" /etc/apt/sources.list && apt-get update --error-on=any; }; }     && sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt_update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Mon, 30 Nov 2026 19:48:24 GMT
ARG REPO_CHANNEL=stable
# Mon, 30 Nov 2026 19:48:24 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Mon, 30 Nov 2026 19:48:24 GMT
ARG VERSION=26.11.3.10
# Mon, 30 Nov 2026 19:48:24 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Mon, 30 Nov 2026 19:48:57 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.3.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local --tmp -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt_update() { apt-get update --error-on=any || { sed -i -e "s|${apt_archive}|http://archive.ubuntu.com|g" -e "s|${apt_ports_archive}|http://ports.ubuntu.com|g" /etc/apt/sources.list && apt-get update --error-on=any; }; }     ; apt_update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt_update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:48:57 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.3.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local --tmp -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:48:58 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.3.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Mon, 30 Nov 2026 19:48:58 GMT
ENV LANG=en_US.UTF-8
# Mon, 30 Nov 2026 19:48:58 GMT
ENV TZ=UTC
# Mon, 30 Nov 2026 19:48:58 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.3.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Mon, 30 Nov 2026 19:48:58 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Mon, 30 Nov 2026 19:48:58 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Mon, 30 Nov 2026 19:48:58 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Mon, 30 Nov 2026 19:48:58 GMT
VOLUME [/var/lib/clickhouse]
# Mon, 30 Nov 2026 19:48:58 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Mon, 30 Nov 2026 19:48:58 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:f74d428f3a50d80794f319eb7946ab24cf864bf8f7b5ce874517630417932f0c`  
		Last Modified: Tue, 17 Nov 2026 10:29:10 GMT  
		Size: 28.0 MB (28001401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6bde6b6db50bd3fd88e87ddafcb17a28175e6ccb5a3902dcc09abddbdebc9fae`  
		Last Modified: Mon, 30 Nov 2026 19:49:18 GMT  
		Size: 7.5 MB (7532184 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:94aa11154eca144d7ceccda4097a81896084c42f4a6550882eba56bf3ca50aef`  
		Last Modified: Mon, 30 Nov 2026 19:49:22 GMT  
		Size: 237.4 MB (237361293 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6bcbef8ecafba0bb3ecd94bc7d1c4ed51c235a8ddc560fbb718b888b95b7a9a3`  
		Last Modified: Mon, 30 Nov 2026 19:49:17 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4fe5d6d0b9a8634364d5ba63f916954468d9322547d0e201747f2d0a3ad335b1`  
		Last Modified: Mon, 30 Nov 2026 19:49:17 GMT  
		Size: 865.8 KB (865752 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d663254c1972000082c93ada7e48a06e40958780cf782acbaf159f88899eeefa`  
		Last Modified: Mon, 30 Nov 2026 19:49:19 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9ac6e8311e2308ecf9dff69370ffc4f4c1675ce110368fdf0bc8141ab10fc6ba`  
		Last Modified: Mon, 30 Nov 2026 19:49:19 GMT  
		Size: 364.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0de2f0a2b3fdd2d2052a7b5486d2688e026a5e43ec9864f855547bf80f7b970f`  
		Last Modified: Mon, 30 Nov 2026 19:49:19 GMT  
		Size: 3.9 KB (3901 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.11` - unknown; unknown

```console
$ docker pull clickhouse@sha256:ade1113b5aeec3def6792065dbb94191f97a84f576166cb764f8eab996bf2936
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **29.5 KB (29486 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fc0489810cc20e523cce07e4edf88fff9b24aa9fcee9967d35adf3718332a7bb`

```dockerfile
```

-	Layers:
	-	`sha256:5139fb7209916d9ae669bd2ca93b676d4d1335e82a2b4013853809a525cc643a`  
		Last Modified: Mon, 30 Nov 2026 19:49:17 GMT  
		Size: 29.5 KB (29486 bytes)  
		MIME: application/vnd.in-toto+json

## `clickhouse:26.11-jammy`

```console
$ docker pull clickhouse@sha256:69c9c2981d3323ebdca513e4d78eb92b6b92abdcca305f9855ef639424790a64
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `clickhouse:26.11-jammy` - linux; amd64

```console
$ docker pull clickhouse@sha256:3321880203d7e89b06c7bcae40aa5181cce2177c6203ef2d3fb65a01bf75436c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **301.3 MB (301260310 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bdf41d0c7d42cb4f24414b8aa6022935d52af0c05b501d735a768bbb58c41dd3`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Tue, 17 Nov 2026 09:18:24 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:18:24 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:18:24 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:18:27 GMT
ADD file:577abcbf057cdd5d520b6dbfa56d772c9fb1fa3dd63cb6db8942d63dfc9d902b in / 
# Tue, 17 Nov 2026 09:18:27 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 19:49:46 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Mon, 30 Nov 2026 19:49:46 GMT
ARG apt_archive=http://archive.ubuntu.com
# Mon, 30 Nov 2026 19:49:46 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Mon, 30 Nov 2026 19:49:46 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN apt_update() { apt-get update --error-on=any || { sed -i -e "s|${apt_archive}|http://archive.ubuntu.com|g" -e "s|${apt_ports_archive}|http://ports.ubuntu.com|g" /etc/apt/sources.list && apt-get update --error-on=any; }; }     && sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt_update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Mon, 30 Nov 2026 19:49:46 GMT
ARG REPO_CHANNEL=stable
# Mon, 30 Nov 2026 19:49:46 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Mon, 30 Nov 2026 19:49:46 GMT
ARG VERSION=26.11.3.10
# Mon, 30 Nov 2026 19:49:46 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Mon, 30 Nov 2026 19:50:13 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.3.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local --tmp -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt_update() { apt-get update --error-on=any || { sed -i -e "s|${apt_archive}|http://archive.ubuntu.com|g" -e "s|${apt_ports_archive}|http://ports.ubuntu.com|g" /etc/apt/sources.list && apt-get update --error-on=any; }; }     ; apt_update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt_update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:50:14 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.3.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local --tmp -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:50:15 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.3.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Mon, 30 Nov 2026 19:50:15 GMT
ENV LANG=en_US.UTF-8
# Mon, 30 Nov 2026 19:50:15 GMT
ENV TZ=UTC
# Mon, 30 Nov 2026 19:50:15 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.3.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Mon, 30 Nov 2026 19:50:15 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Mon, 30 Nov 2026 19:50:15 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Mon, 30 Nov 2026 19:50:15 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Mon, 30 Nov 2026 19:50:15 GMT
VOLUME [/var/lib/clickhouse]
# Mon, 30 Nov 2026 19:50:15 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Mon, 30 Nov 2026 19:50:15 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:ba082564e6605eeb2e1abc91a762985d2e8afea393433de08e798c1eee36d028`  
		Last Modified: Tue, 17 Nov 2026 10:29:03 GMT  
		Size: 30.1 MB (30069815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:681a43eb3f28b56d734563d6ab8ede05be408e435b2088a7e1cc2a7d2655694d`  
		Last Modified: Mon, 30 Nov 2026 19:50:41 GMT  
		Size: 7.5 MB (7549089 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:761e4917eb5e41aa035701c233b5ca53f53c26699ed3d8669146efc63446a3f3`  
		Last Modified: Mon, 30 Nov 2026 19:50:46 GMT  
		Size: 262.8 MB (262771090 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9fc977b43bfcad86904a3b76af5c4f355d33512429c78cd9d4853dddb3d668aa`  
		Last Modified: Mon, 30 Nov 2026 19:50:41 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b5ba3e364a66ca722930037a5b7a8667893b42fa522261ef7dab7414f57d8855`  
		Last Modified: Mon, 30 Nov 2026 19:50:41 GMT  
		Size: 865.8 KB (865750 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:415c70d31d6e5941d6b2186ea92dbde166eed362193aeadbf517ce7245617ba7`  
		Last Modified: Mon, 30 Nov 2026 19:50:42 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b16ec05add6f9abeb44d68977585149c7e0085f51a1cd48417a01d7a3085e812`  
		Last Modified: Mon, 30 Nov 2026 19:50:42 GMT  
		Size: 362.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ede61c01b5d095649bb66a196b7422080a3c64aa2597bfeb572bf82d70311a59`  
		Last Modified: Mon, 30 Nov 2026 19:50:42 GMT  
		Size: 3.9 KB (3902 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.11-jammy` - unknown; unknown

```console
$ docker pull clickhouse@sha256:c0b8a97dff6b5676cd65e9a23a2647dd278d879692603cb67347bdfc9344fc6b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **29.3 KB (29275 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1226310a19695a770f41e5f842dbc9c97009fc6acbabf770910bb2ccba1b4bc4`

```dockerfile
```

-	Layers:
	-	`sha256:27146ed7deb5d170b174481fab6ce92ec61cf006a4e0a4bd9b6a3eba59334ec6`  
		Last Modified: Mon, 30 Nov 2026 19:50:41 GMT  
		Size: 29.3 KB (29275 bytes)  
		MIME: application/vnd.in-toto+json

### `clickhouse:26.11-jammy` - linux; arm64 variant v8

```console
$ docker pull clickhouse@sha256:b46e214dca038a255f039befaef9f1d135da1190eee9344105934b5036c444bd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **273.8 MB (273765197 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e5f1e40673976e25825d52a02dc8215186a17e6358ff36d51e45f13e599c228e`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Tue, 17 Nov 2026 09:19:59 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:19:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:19:59 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:20:01 GMT
ADD file:6bce4fdebb10a8b24e53d16e55018c30492d5ee28cb2fef5f2d3c884f6604f00 in / 
# Tue, 17 Nov 2026 09:20:01 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 19:48:24 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Mon, 30 Nov 2026 19:48:24 GMT
ARG apt_archive=http://archive.ubuntu.com
# Mon, 30 Nov 2026 19:48:24 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Mon, 30 Nov 2026 19:48:24 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN apt_update() { apt-get update --error-on=any || { sed -i -e "s|${apt_archive}|http://archive.ubuntu.com|g" -e "s|${apt_ports_archive}|http://ports.ubuntu.com|g" /etc/apt/sources.list && apt-get update --error-on=any; }; }     && sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt_update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Mon, 30 Nov 2026 19:48:24 GMT
ARG REPO_CHANNEL=stable
# Mon, 30 Nov 2026 19:48:24 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Mon, 30 Nov 2026 19:48:24 GMT
ARG VERSION=26.11.3.10
# Mon, 30 Nov 2026 19:48:24 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Mon, 30 Nov 2026 19:48:57 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.3.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local --tmp -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt_update() { apt-get update --error-on=any || { sed -i -e "s|${apt_archive}|http://archive.ubuntu.com|g" -e "s|${apt_ports_archive}|http://ports.ubuntu.com|g" /etc/apt/sources.list && apt-get update --error-on=any; }; }     ; apt_update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt_update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:48:57 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.3.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local --tmp -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:48:58 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.3.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Mon, 30 Nov 2026 19:48:58 GMT
ENV LANG=en_US.UTF-8
# Mon, 30 Nov 2026 19:48:58 GMT
ENV TZ=UTC
# Mon, 30 Nov 2026 19:48:58 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.3.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Mon, 30 Nov 2026 19:48:58 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Mon, 30 Nov 2026 19:48:58 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Mon, 30 Nov 2026 19:48:58 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Mon, 30 Nov 2026 19:48:58 GMT
VOLUME [/var/lib/clickhouse]
# Mon, 30 Nov 2026 19:48:58 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Mon, 30 Nov 2026 19:48:58 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:f74d428f3a50d80794f319eb7946ab24cf864bf8f7b5ce874517630417932f0c`  
		Last Modified: Tue, 17 Nov 2026 10:29:10 GMT  
		Size: 28.0 MB (28001401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6bde6b6db50bd3fd88e87ddafcb17a28175e6ccb5a3902dcc09abddbdebc9fae`  
		Last Modified: Mon, 30 Nov 2026 19:49:18 GMT  
		Size: 7.5 MB (7532184 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:94aa11154eca144d7ceccda4097a81896084c42f4a6550882eba56bf3ca50aef`  
		Last Modified: Mon, 30 Nov 2026 19:49:22 GMT  
		Size: 237.4 MB (237361293 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6bcbef8ecafba0bb3ecd94bc7d1c4ed51c235a8ddc560fbb718b888b95b7a9a3`  
		Last Modified: Mon, 30 Nov 2026 19:49:17 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4fe5d6d0b9a8634364d5ba63f916954468d9322547d0e201747f2d0a3ad335b1`  
		Last Modified: Mon, 30 Nov 2026 19:49:17 GMT  
		Size: 865.8 KB (865752 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d663254c1972000082c93ada7e48a06e40958780cf782acbaf159f88899eeefa`  
		Last Modified: Mon, 30 Nov 2026 19:49:19 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9ac6e8311e2308ecf9dff69370ffc4f4c1675ce110368fdf0bc8141ab10fc6ba`  
		Last Modified: Mon, 30 Nov 2026 19:49:19 GMT  
		Size: 364.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0de2f0a2b3fdd2d2052a7b5486d2688e026a5e43ec9864f855547bf80f7b970f`  
		Last Modified: Mon, 30 Nov 2026 19:49:19 GMT  
		Size: 3.9 KB (3901 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.11-jammy` - unknown; unknown

```console
$ docker pull clickhouse@sha256:ade1113b5aeec3def6792065dbb94191f97a84f576166cb764f8eab996bf2936
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **29.5 KB (29486 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fc0489810cc20e523cce07e4edf88fff9b24aa9fcee9967d35adf3718332a7bb`

```dockerfile
```

-	Layers:
	-	`sha256:5139fb7209916d9ae669bd2ca93b676d4d1335e82a2b4013853809a525cc643a`  
		Last Modified: Mon, 30 Nov 2026 19:49:17 GMT  
		Size: 29.5 KB (29486 bytes)  
		MIME: application/vnd.in-toto+json

## `clickhouse:26.11.3`

```console
$ docker pull clickhouse@sha256:69c9c2981d3323ebdca513e4d78eb92b6b92abdcca305f9855ef639424790a64
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `clickhouse:26.11.3` - linux; amd64

```console
$ docker pull clickhouse@sha256:3321880203d7e89b06c7bcae40aa5181cce2177c6203ef2d3fb65a01bf75436c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **301.3 MB (301260310 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bdf41d0c7d42cb4f24414b8aa6022935d52af0c05b501d735a768bbb58c41dd3`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Tue, 17 Nov 2026 09:18:24 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:18:24 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:18:24 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:18:27 GMT
ADD file:577abcbf057cdd5d520b6dbfa56d772c9fb1fa3dd63cb6db8942d63dfc9d902b in / 
# Tue, 17 Nov 2026 09:18:27 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 19:49:46 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Mon, 30 Nov 2026 19:49:46 GMT
ARG apt_archive=http://archive.ubuntu.com
# Mon, 30 Nov 2026 19:49:46 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Mon, 30 Nov 2026 19:49:46 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN apt_update() { apt-get update --error-on=any || { sed -i -e "s|${apt_archive}|http://archive.ubuntu.com|g" -e "s|${apt_ports_archive}|http://ports.ubuntu.com|g" /etc/apt/sources.list && apt-get update --error-on=any; }; }     && sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt_update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Mon, 30 Nov 2026 19:49:46 GMT
ARG REPO_CHANNEL=stable
# Mon, 30 Nov 2026 19:49:46 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Mon, 30 Nov 2026 19:49:46 GMT
ARG VERSION=26.11.3.10
# Mon, 30 Nov 2026 19:49:46 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Mon, 30 Nov 2026 19:50:13 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.3.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local --tmp -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt_update() { apt-get update --error-on=any || { sed -i -e "s|${apt_archive}|http://archive.ubuntu.com|g" -e "s|${apt_ports_archive}|http://ports.ubuntu.com|g" /etc/apt/sources.list && apt-get update --error-on=any; }; }     ; apt_update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt_update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:50:14 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.3.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local --tmp -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:50:15 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.3.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Mon, 30 Nov 2026 19:50:15 GMT
ENV LANG=en_US.UTF-8
# Mon, 30 Nov 2026 19:50:15 GMT
ENV TZ=UTC
# Mon, 30 Nov 2026 19:50:15 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.3.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Mon, 30 Nov 2026 19:50:15 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Mon, 30 Nov 2026 19:50:15 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Mon, 30 Nov 2026 19:50:15 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Mon, 30 Nov 2026 19:50:15 GMT
VOLUME [/var/lib/clickhouse]
# Mon, 30 Nov 2026 19:50:15 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Mon, 30 Nov 2026 19:50:15 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:ba082564e6605eeb2e1abc91a762985d2e8afea393433de08e798c1eee36d028`  
		Last Modified: Tue, 17 Nov 2026 10:29:03 GMT  
		Size: 30.1 MB (30069815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:681a43eb3f28b56d734563d6ab8ede05be408e435b2088a7e1cc2a7d2655694d`  
		Last Modified: Mon, 30 Nov 2026 19:50:41 GMT  
		Size: 7.5 MB (7549089 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:761e4917eb5e41aa035701c233b5ca53f53c26699ed3d8669146efc63446a3f3`  
		Last Modified: Mon, 30 Nov 2026 19:50:46 GMT  
		Size: 262.8 MB (262771090 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9fc977b43bfcad86904a3b76af5c4f355d33512429c78cd9d4853dddb3d668aa`  
		Last Modified: Mon, 30 Nov 2026 19:50:41 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b5ba3e364a66ca722930037a5b7a8667893b42fa522261ef7dab7414f57d8855`  
		Last Modified: Mon, 30 Nov 2026 19:50:41 GMT  
		Size: 865.8 KB (865750 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:415c70d31d6e5941d6b2186ea92dbde166eed362193aeadbf517ce7245617ba7`  
		Last Modified: Mon, 30 Nov 2026 19:50:42 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b16ec05add6f9abeb44d68977585149c7e0085f51a1cd48417a01d7a3085e812`  
		Last Modified: Mon, 30 Nov 2026 19:50:42 GMT  
		Size: 362.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ede61c01b5d095649bb66a196b7422080a3c64aa2597bfeb572bf82d70311a59`  
		Last Modified: Mon, 30 Nov 2026 19:50:42 GMT  
		Size: 3.9 KB (3902 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.11.3` - unknown; unknown

```console
$ docker pull clickhouse@sha256:c0b8a97dff6b5676cd65e9a23a2647dd278d879692603cb67347bdfc9344fc6b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **29.3 KB (29275 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1226310a19695a770f41e5f842dbc9c97009fc6acbabf770910bb2ccba1b4bc4`

```dockerfile
```

-	Layers:
	-	`sha256:27146ed7deb5d170b174481fab6ce92ec61cf006a4e0a4bd9b6a3eba59334ec6`  
		Last Modified: Mon, 30 Nov 2026 19:50:41 GMT  
		Size: 29.3 KB (29275 bytes)  
		MIME: application/vnd.in-toto+json

### `clickhouse:26.11.3` - linux; arm64 variant v8

```console
$ docker pull clickhouse@sha256:b46e214dca038a255f039befaef9f1d135da1190eee9344105934b5036c444bd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **273.8 MB (273765197 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e5f1e40673976e25825d52a02dc8215186a17e6358ff36d51e45f13e599c228e`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Tue, 17 Nov 2026 09:19:59 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:19:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:19:59 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:20:01 GMT
ADD file:6bce4fdebb10a8b24e53d16e55018c30492d5ee28cb2fef5f2d3c884f6604f00 in / 
# Tue, 17 Nov 2026 09:20:01 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 19:48:24 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Mon, 30 Nov 2026 19:48:24 GMT
ARG apt_archive=http://archive.ubuntu.com
# Mon, 30 Nov 2026 19:48:24 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Mon, 30 Nov 2026 19:48:24 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN apt_update() { apt-get update --error-on=any || { sed -i -e "s|${apt_archive}|http://archive.ubuntu.com|g" -e "s|${apt_ports_archive}|http://ports.ubuntu.com|g" /etc/apt/sources.list && apt-get update --error-on=any; }; }     && sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt_update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Mon, 30 Nov 2026 19:48:24 GMT
ARG REPO_CHANNEL=stable
# Mon, 30 Nov 2026 19:48:24 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Mon, 30 Nov 2026 19:48:24 GMT
ARG VERSION=26.11.3.10
# Mon, 30 Nov 2026 19:48:24 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Mon, 30 Nov 2026 19:48:57 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.3.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local --tmp -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt_update() { apt-get update --error-on=any || { sed -i -e "s|${apt_archive}|http://archive.ubuntu.com|g" -e "s|${apt_ports_archive}|http://ports.ubuntu.com|g" /etc/apt/sources.list && apt-get update --error-on=any; }; }     ; apt_update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt_update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:48:57 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.3.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local --tmp -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:48:58 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.3.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Mon, 30 Nov 2026 19:48:58 GMT
ENV LANG=en_US.UTF-8
# Mon, 30 Nov 2026 19:48:58 GMT
ENV TZ=UTC
# Mon, 30 Nov 2026 19:48:58 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.3.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Mon, 30 Nov 2026 19:48:58 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Mon, 30 Nov 2026 19:48:58 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Mon, 30 Nov 2026 19:48:58 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Mon, 30 Nov 2026 19:48:58 GMT
VOLUME [/var/lib/clickhouse]
# Mon, 30 Nov 2026 19:48:58 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Mon, 30 Nov 2026 19:48:58 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:f74d428f3a50d80794f319eb7946ab24cf864bf8f7b5ce874517630417932f0c`  
		Last Modified: Tue, 17 Nov 2026 10:29:10 GMT  
		Size: 28.0 MB (28001401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6bde6b6db50bd3fd88e87ddafcb17a28175e6ccb5a3902dcc09abddbdebc9fae`  
		Last Modified: Mon, 30 Nov 2026 19:49:18 GMT  
		Size: 7.5 MB (7532184 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:94aa11154eca144d7ceccda4097a81896084c42f4a6550882eba56bf3ca50aef`  
		Last Modified: Mon, 30 Nov 2026 19:49:22 GMT  
		Size: 237.4 MB (237361293 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6bcbef8ecafba0bb3ecd94bc7d1c4ed51c235a8ddc560fbb718b888b95b7a9a3`  
		Last Modified: Mon, 30 Nov 2026 19:49:17 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4fe5d6d0b9a8634364d5ba63f916954468d9322547d0e201747f2d0a3ad335b1`  
		Last Modified: Mon, 30 Nov 2026 19:49:17 GMT  
		Size: 865.8 KB (865752 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d663254c1972000082c93ada7e48a06e40958780cf782acbaf159f88899eeefa`  
		Last Modified: Mon, 30 Nov 2026 19:49:19 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9ac6e8311e2308ecf9dff69370ffc4f4c1675ce110368fdf0bc8141ab10fc6ba`  
		Last Modified: Mon, 30 Nov 2026 19:49:19 GMT  
		Size: 364.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0de2f0a2b3fdd2d2052a7b5486d2688e026a5e43ec9864f855547bf80f7b970f`  
		Last Modified: Mon, 30 Nov 2026 19:49:19 GMT  
		Size: 3.9 KB (3901 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.11.3` - unknown; unknown

```console
$ docker pull clickhouse@sha256:ade1113b5aeec3def6792065dbb94191f97a84f576166cb764f8eab996bf2936
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **29.5 KB (29486 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fc0489810cc20e523cce07e4edf88fff9b24aa9fcee9967d35adf3718332a7bb`

```dockerfile
```

-	Layers:
	-	`sha256:5139fb7209916d9ae669bd2ca93b676d4d1335e82a2b4013853809a525cc643a`  
		Last Modified: Mon, 30 Nov 2026 19:49:17 GMT  
		Size: 29.5 KB (29486 bytes)  
		MIME: application/vnd.in-toto+json

## `clickhouse:26.11.3-jammy`

```console
$ docker pull clickhouse@sha256:69c9c2981d3323ebdca513e4d78eb92b6b92abdcca305f9855ef639424790a64
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `clickhouse:26.11.3-jammy` - linux; amd64

```console
$ docker pull clickhouse@sha256:3321880203d7e89b06c7bcae40aa5181cce2177c6203ef2d3fb65a01bf75436c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **301.3 MB (301260310 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bdf41d0c7d42cb4f24414b8aa6022935d52af0c05b501d735a768bbb58c41dd3`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Tue, 17 Nov 2026 09:18:24 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:18:24 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:18:24 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:18:27 GMT
ADD file:577abcbf057cdd5d520b6dbfa56d772c9fb1fa3dd63cb6db8942d63dfc9d902b in / 
# Tue, 17 Nov 2026 09:18:27 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 19:49:46 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Mon, 30 Nov 2026 19:49:46 GMT
ARG apt_archive=http://archive.ubuntu.com
# Mon, 30 Nov 2026 19:49:46 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Mon, 30 Nov 2026 19:49:46 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN apt_update() { apt-get update --error-on=any || { sed -i -e "s|${apt_archive}|http://archive.ubuntu.com|g" -e "s|${apt_ports_archive}|http://ports.ubuntu.com|g" /etc/apt/sources.list && apt-get update --error-on=any; }; }     && sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt_update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Mon, 30 Nov 2026 19:49:46 GMT
ARG REPO_CHANNEL=stable
# Mon, 30 Nov 2026 19:49:46 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Mon, 30 Nov 2026 19:49:46 GMT
ARG VERSION=26.11.3.10
# Mon, 30 Nov 2026 19:49:46 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Mon, 30 Nov 2026 19:50:13 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.3.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local --tmp -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt_update() { apt-get update --error-on=any || { sed -i -e "s|${apt_archive}|http://archive.ubuntu.com|g" -e "s|${apt_ports_archive}|http://ports.ubuntu.com|g" /etc/apt/sources.list && apt-get update --error-on=any; }; }     ; apt_update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt_update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:50:14 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.3.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local --tmp -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:50:15 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.3.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Mon, 30 Nov 2026 19:50:15 GMT
ENV LANG=en_US.UTF-8
# Mon, 30 Nov 2026 19:50:15 GMT
ENV TZ=UTC
# Mon, 30 Nov 2026 19:50:15 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.3.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Mon, 30 Nov 2026 19:50:15 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Mon, 30 Nov 2026 19:50:15 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Mon, 30 Nov 2026 19:50:15 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Mon, 30 Nov 2026 19:50:15 GMT
VOLUME [/var/lib/clickhouse]
# Mon, 30 Nov 2026 19:50:15 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Mon, 30 Nov 2026 19:50:15 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:ba082564e6605eeb2e1abc91a762985d2e8afea393433de08e798c1eee36d028`  
		Last Modified: Tue, 17 Nov 2026 10:29:03 GMT  
		Size: 30.1 MB (30069815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:681a43eb3f28b56d734563d6ab8ede05be408e435b2088a7e1cc2a7d2655694d`  
		Last Modified: Mon, 30 Nov 2026 19:50:41 GMT  
		Size: 7.5 MB (7549089 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:761e4917eb5e41aa035701c233b5ca53f53c26699ed3d8669146efc63446a3f3`  
		Last Modified: Mon, 30 Nov 2026 19:50:46 GMT  
		Size: 262.8 MB (262771090 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9fc977b43bfcad86904a3b76af5c4f355d33512429c78cd9d4853dddb3d668aa`  
		Last Modified: Mon, 30 Nov 2026 19:50:41 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b5ba3e364a66ca722930037a5b7a8667893b42fa522261ef7dab7414f57d8855`  
		Last Modified: Mon, 30 Nov 2026 19:50:41 GMT  
		Size: 865.8 KB (865750 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:415c70d31d6e5941d6b2186ea92dbde166eed362193aeadbf517ce7245617ba7`  
		Last Modified: Mon, 30 Nov 2026 19:50:42 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b16ec05add6f9abeb44d68977585149c7e0085f51a1cd48417a01d7a3085e812`  
		Last Modified: Mon, 30 Nov 2026 19:50:42 GMT  
		Size: 362.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ede61c01b5d095649bb66a196b7422080a3c64aa2597bfeb572bf82d70311a59`  
		Last Modified: Mon, 30 Nov 2026 19:50:42 GMT  
		Size: 3.9 KB (3902 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.11.3-jammy` - unknown; unknown

```console
$ docker pull clickhouse@sha256:c0b8a97dff6b5676cd65e9a23a2647dd278d879692603cb67347bdfc9344fc6b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **29.3 KB (29275 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1226310a19695a770f41e5f842dbc9c97009fc6acbabf770910bb2ccba1b4bc4`

```dockerfile
```

-	Layers:
	-	`sha256:27146ed7deb5d170b174481fab6ce92ec61cf006a4e0a4bd9b6a3eba59334ec6`  
		Last Modified: Mon, 30 Nov 2026 19:50:41 GMT  
		Size: 29.3 KB (29275 bytes)  
		MIME: application/vnd.in-toto+json

### `clickhouse:26.11.3-jammy` - linux; arm64 variant v8

```console
$ docker pull clickhouse@sha256:b46e214dca038a255f039befaef9f1d135da1190eee9344105934b5036c444bd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **273.8 MB (273765197 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e5f1e40673976e25825d52a02dc8215186a17e6358ff36d51e45f13e599c228e`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Tue, 17 Nov 2026 09:19:59 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:19:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:19:59 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:20:01 GMT
ADD file:6bce4fdebb10a8b24e53d16e55018c30492d5ee28cb2fef5f2d3c884f6604f00 in / 
# Tue, 17 Nov 2026 09:20:01 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 19:48:24 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Mon, 30 Nov 2026 19:48:24 GMT
ARG apt_archive=http://archive.ubuntu.com
# Mon, 30 Nov 2026 19:48:24 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Mon, 30 Nov 2026 19:48:24 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN apt_update() { apt-get update --error-on=any || { sed -i -e "s|${apt_archive}|http://archive.ubuntu.com|g" -e "s|${apt_ports_archive}|http://ports.ubuntu.com|g" /etc/apt/sources.list && apt-get update --error-on=any; }; }     && sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt_update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Mon, 30 Nov 2026 19:48:24 GMT
ARG REPO_CHANNEL=stable
# Mon, 30 Nov 2026 19:48:24 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Mon, 30 Nov 2026 19:48:24 GMT
ARG VERSION=26.11.3.10
# Mon, 30 Nov 2026 19:48:24 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Mon, 30 Nov 2026 19:48:57 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.3.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local --tmp -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt_update() { apt-get update --error-on=any || { sed -i -e "s|${apt_archive}|http://archive.ubuntu.com|g" -e "s|${apt_ports_archive}|http://ports.ubuntu.com|g" /etc/apt/sources.list && apt-get update --error-on=any; }; }     ; apt_update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt_update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:48:57 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.3.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local --tmp -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:48:58 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.3.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Mon, 30 Nov 2026 19:48:58 GMT
ENV LANG=en_US.UTF-8
# Mon, 30 Nov 2026 19:48:58 GMT
ENV TZ=UTC
# Mon, 30 Nov 2026 19:48:58 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.3.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Mon, 30 Nov 2026 19:48:58 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Mon, 30 Nov 2026 19:48:58 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Mon, 30 Nov 2026 19:48:58 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Mon, 30 Nov 2026 19:48:58 GMT
VOLUME [/var/lib/clickhouse]
# Mon, 30 Nov 2026 19:48:58 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Mon, 30 Nov 2026 19:48:58 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:f74d428f3a50d80794f319eb7946ab24cf864bf8f7b5ce874517630417932f0c`  
		Last Modified: Tue, 17 Nov 2026 10:29:10 GMT  
		Size: 28.0 MB (28001401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6bde6b6db50bd3fd88e87ddafcb17a28175e6ccb5a3902dcc09abddbdebc9fae`  
		Last Modified: Mon, 30 Nov 2026 19:49:18 GMT  
		Size: 7.5 MB (7532184 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:94aa11154eca144d7ceccda4097a81896084c42f4a6550882eba56bf3ca50aef`  
		Last Modified: Mon, 30 Nov 2026 19:49:22 GMT  
		Size: 237.4 MB (237361293 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6bcbef8ecafba0bb3ecd94bc7d1c4ed51c235a8ddc560fbb718b888b95b7a9a3`  
		Last Modified: Mon, 30 Nov 2026 19:49:17 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4fe5d6d0b9a8634364d5ba63f916954468d9322547d0e201747f2d0a3ad335b1`  
		Last Modified: Mon, 30 Nov 2026 19:49:17 GMT  
		Size: 865.8 KB (865752 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d663254c1972000082c93ada7e48a06e40958780cf782acbaf159f88899eeefa`  
		Last Modified: Mon, 30 Nov 2026 19:49:19 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9ac6e8311e2308ecf9dff69370ffc4f4c1675ce110368fdf0bc8141ab10fc6ba`  
		Last Modified: Mon, 30 Nov 2026 19:49:19 GMT  
		Size: 364.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0de2f0a2b3fdd2d2052a7b5486d2688e026a5e43ec9864f855547bf80f7b970f`  
		Last Modified: Mon, 30 Nov 2026 19:49:19 GMT  
		Size: 3.9 KB (3901 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.11.3-jammy` - unknown; unknown

```console
$ docker pull clickhouse@sha256:ade1113b5aeec3def6792065dbb94191f97a84f576166cb764f8eab996bf2936
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **29.5 KB (29486 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fc0489810cc20e523cce07e4edf88fff9b24aa9fcee9967d35adf3718332a7bb`

```dockerfile
```

-	Layers:
	-	`sha256:5139fb7209916d9ae669bd2ca93b676d4d1335e82a2b4013853809a525cc643a`  
		Last Modified: Mon, 30 Nov 2026 19:49:17 GMT  
		Size: 29.5 KB (29486 bytes)  
		MIME: application/vnd.in-toto+json

## `clickhouse:26.11.3.10`

```console
$ docker pull clickhouse@sha256:69c9c2981d3323ebdca513e4d78eb92b6b92abdcca305f9855ef639424790a64
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `clickhouse:26.11.3.10` - linux; amd64

```console
$ docker pull clickhouse@sha256:3321880203d7e89b06c7bcae40aa5181cce2177c6203ef2d3fb65a01bf75436c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **301.3 MB (301260310 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bdf41d0c7d42cb4f24414b8aa6022935d52af0c05b501d735a768bbb58c41dd3`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Tue, 17 Nov 2026 09:18:24 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:18:24 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:18:24 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:18:27 GMT
ADD file:577abcbf057cdd5d520b6dbfa56d772c9fb1fa3dd63cb6db8942d63dfc9d902b in / 
# Tue, 17 Nov 2026 09:18:27 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 19:49:46 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Mon, 30 Nov 2026 19:49:46 GMT
ARG apt_archive=http://archive.ubuntu.com
# Mon, 30 Nov 2026 19:49:46 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Mon, 30 Nov 2026 19:49:46 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN apt_update() { apt-get update --error-on=any || { sed -i -e "s|${apt_archive}|http://archive.ubuntu.com|g" -e "s|${apt_ports_archive}|http://ports.ubuntu.com|g" /etc/apt/sources.list && apt-get update --error-on=any; }; }     && sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt_update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Mon, 30 Nov 2026 19:49:46 GMT
ARG REPO_CHANNEL=stable
# Mon, 30 Nov 2026 19:49:46 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Mon, 30 Nov 2026 19:49:46 GMT
ARG VERSION=26.11.3.10
# Mon, 30 Nov 2026 19:49:46 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Mon, 30 Nov 2026 19:50:13 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.3.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local --tmp -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt_update() { apt-get update --error-on=any || { sed -i -e "s|${apt_archive}|http://archive.ubuntu.com|g" -e "s|${apt_ports_archive}|http://ports.ubuntu.com|g" /etc/apt/sources.list && apt-get update --error-on=any; }; }     ; apt_update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt_update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:50:14 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.3.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local --tmp -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:50:15 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.3.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Mon, 30 Nov 2026 19:50:15 GMT
ENV LANG=en_US.UTF-8
# Mon, 30 Nov 2026 19:50:15 GMT
ENV TZ=UTC
# Mon, 30 Nov 2026 19:50:15 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.3.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Mon, 30 Nov 2026 19:50:15 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Mon, 30 Nov 2026 19:50:15 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Mon, 30 Nov 2026 19:50:15 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Mon, 30 Nov 2026 19:50:15 GMT
VOLUME [/var/lib/clickhouse]
# Mon, 30 Nov 2026 19:50:15 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Mon, 30 Nov 2026 19:50:15 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:ba082564e6605eeb2e1abc91a762985d2e8afea393433de08e798c1eee36d028`  
		Last Modified: Tue, 17 Nov 2026 10:29:03 GMT  
		Size: 30.1 MB (30069815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:681a43eb3f28b56d734563d6ab8ede05be408e435b2088a7e1cc2a7d2655694d`  
		Last Modified: Mon, 30 Nov 2026 19:50:41 GMT  
		Size: 7.5 MB (7549089 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:761e4917eb5e41aa035701c233b5ca53f53c26699ed3d8669146efc63446a3f3`  
		Last Modified: Mon, 30 Nov 2026 19:50:46 GMT  
		Size: 262.8 MB (262771090 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9fc977b43bfcad86904a3b76af5c4f355d33512429c78cd9d4853dddb3d668aa`  
		Last Modified: Mon, 30 Nov 2026 19:50:41 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b5ba3e364a66ca722930037a5b7a8667893b42fa522261ef7dab7414f57d8855`  
		Last Modified: Mon, 30 Nov 2026 19:50:41 GMT  
		Size: 865.8 KB (865750 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:415c70d31d6e5941d6b2186ea92dbde166eed362193aeadbf517ce7245617ba7`  
		Last Modified: Mon, 30 Nov 2026 19:50:42 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b16ec05add6f9abeb44d68977585149c7e0085f51a1cd48417a01d7a3085e812`  
		Last Modified: Mon, 30 Nov 2026 19:50:42 GMT  
		Size: 362.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ede61c01b5d095649bb66a196b7422080a3c64aa2597bfeb572bf82d70311a59`  
		Last Modified: Mon, 30 Nov 2026 19:50:42 GMT  
		Size: 3.9 KB (3902 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.11.3.10` - unknown; unknown

```console
$ docker pull clickhouse@sha256:c0b8a97dff6b5676cd65e9a23a2647dd278d879692603cb67347bdfc9344fc6b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **29.3 KB (29275 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1226310a19695a770f41e5f842dbc9c97009fc6acbabf770910bb2ccba1b4bc4`

```dockerfile
```

-	Layers:
	-	`sha256:27146ed7deb5d170b174481fab6ce92ec61cf006a4e0a4bd9b6a3eba59334ec6`  
		Last Modified: Mon, 30 Nov 2026 19:50:41 GMT  
		Size: 29.3 KB (29275 bytes)  
		MIME: application/vnd.in-toto+json

### `clickhouse:26.11.3.10` - linux; arm64 variant v8

```console
$ docker pull clickhouse@sha256:b46e214dca038a255f039befaef9f1d135da1190eee9344105934b5036c444bd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **273.8 MB (273765197 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e5f1e40673976e25825d52a02dc8215186a17e6358ff36d51e45f13e599c228e`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Tue, 17 Nov 2026 09:19:59 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:19:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:19:59 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:20:01 GMT
ADD file:6bce4fdebb10a8b24e53d16e55018c30492d5ee28cb2fef5f2d3c884f6604f00 in / 
# Tue, 17 Nov 2026 09:20:01 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 19:48:24 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Mon, 30 Nov 2026 19:48:24 GMT
ARG apt_archive=http://archive.ubuntu.com
# Mon, 30 Nov 2026 19:48:24 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Mon, 30 Nov 2026 19:48:24 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN apt_update() { apt-get update --error-on=any || { sed -i -e "s|${apt_archive}|http://archive.ubuntu.com|g" -e "s|${apt_ports_archive}|http://ports.ubuntu.com|g" /etc/apt/sources.list && apt-get update --error-on=any; }; }     && sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt_update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Mon, 30 Nov 2026 19:48:24 GMT
ARG REPO_CHANNEL=stable
# Mon, 30 Nov 2026 19:48:24 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Mon, 30 Nov 2026 19:48:24 GMT
ARG VERSION=26.11.3.10
# Mon, 30 Nov 2026 19:48:24 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Mon, 30 Nov 2026 19:48:57 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.3.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local --tmp -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt_update() { apt-get update --error-on=any || { sed -i -e "s|${apt_archive}|http://archive.ubuntu.com|g" -e "s|${apt_ports_archive}|http://ports.ubuntu.com|g" /etc/apt/sources.list && apt-get update --error-on=any; }; }     ; apt_update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt_update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:48:57 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.3.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local --tmp -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:48:58 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.3.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Mon, 30 Nov 2026 19:48:58 GMT
ENV LANG=en_US.UTF-8
# Mon, 30 Nov 2026 19:48:58 GMT
ENV TZ=UTC
# Mon, 30 Nov 2026 19:48:58 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.3.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Mon, 30 Nov 2026 19:48:58 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Mon, 30 Nov 2026 19:48:58 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Mon, 30 Nov 2026 19:48:58 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Mon, 30 Nov 2026 19:48:58 GMT
VOLUME [/var/lib/clickhouse]
# Mon, 30 Nov 2026 19:48:58 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Mon, 30 Nov 2026 19:48:58 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:f74d428f3a50d80794f319eb7946ab24cf864bf8f7b5ce874517630417932f0c`  
		Last Modified: Tue, 17 Nov 2026 10:29:10 GMT  
		Size: 28.0 MB (28001401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6bde6b6db50bd3fd88e87ddafcb17a28175e6ccb5a3902dcc09abddbdebc9fae`  
		Last Modified: Mon, 30 Nov 2026 19:49:18 GMT  
		Size: 7.5 MB (7532184 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:94aa11154eca144d7ceccda4097a81896084c42f4a6550882eba56bf3ca50aef`  
		Last Modified: Mon, 30 Nov 2026 19:49:22 GMT  
		Size: 237.4 MB (237361293 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6bcbef8ecafba0bb3ecd94bc7d1c4ed51c235a8ddc560fbb718b888b95b7a9a3`  
		Last Modified: Mon, 30 Nov 2026 19:49:17 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4fe5d6d0b9a8634364d5ba63f916954468d9322547d0e201747f2d0a3ad335b1`  
		Last Modified: Mon, 30 Nov 2026 19:49:17 GMT  
		Size: 865.8 KB (865752 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d663254c1972000082c93ada7e48a06e40958780cf782acbaf159f88899eeefa`  
		Last Modified: Mon, 30 Nov 2026 19:49:19 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9ac6e8311e2308ecf9dff69370ffc4f4c1675ce110368fdf0bc8141ab10fc6ba`  
		Last Modified: Mon, 30 Nov 2026 19:49:19 GMT  
		Size: 364.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0de2f0a2b3fdd2d2052a7b5486d2688e026a5e43ec9864f855547bf80f7b970f`  
		Last Modified: Mon, 30 Nov 2026 19:49:19 GMT  
		Size: 3.9 KB (3901 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.11.3.10` - unknown; unknown

```console
$ docker pull clickhouse@sha256:ade1113b5aeec3def6792065dbb94191f97a84f576166cb764f8eab996bf2936
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **29.5 KB (29486 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fc0489810cc20e523cce07e4edf88fff9b24aa9fcee9967d35adf3718332a7bb`

```dockerfile
```

-	Layers:
	-	`sha256:5139fb7209916d9ae669bd2ca93b676d4d1335e82a2b4013853809a525cc643a`  
		Last Modified: Mon, 30 Nov 2026 19:49:17 GMT  
		Size: 29.5 KB (29486 bytes)  
		MIME: application/vnd.in-toto+json

## `clickhouse:26.11.3.10-jammy`

```console
$ docker pull clickhouse@sha256:69c9c2981d3323ebdca513e4d78eb92b6b92abdcca305f9855ef639424790a64
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `clickhouse:26.11.3.10-jammy` - linux; amd64

```console
$ docker pull clickhouse@sha256:3321880203d7e89b06c7bcae40aa5181cce2177c6203ef2d3fb65a01bf75436c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **301.3 MB (301260310 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bdf41d0c7d42cb4f24414b8aa6022935d52af0c05b501d735a768bbb58c41dd3`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Tue, 17 Nov 2026 09:18:24 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:18:24 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:18:24 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:18:27 GMT
ADD file:577abcbf057cdd5d520b6dbfa56d772c9fb1fa3dd63cb6db8942d63dfc9d902b in / 
# Tue, 17 Nov 2026 09:18:27 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 19:49:46 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Mon, 30 Nov 2026 19:49:46 GMT
ARG apt_archive=http://archive.ubuntu.com
# Mon, 30 Nov 2026 19:49:46 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Mon, 30 Nov 2026 19:49:46 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN apt_update() { apt-get update --error-on=any || { sed -i -e "s|${apt_archive}|http://archive.ubuntu.com|g" -e "s|${apt_ports_archive}|http://ports.ubuntu.com|g" /etc/apt/sources.list && apt-get update --error-on=any; }; }     && sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt_update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Mon, 30 Nov 2026 19:49:46 GMT
ARG REPO_CHANNEL=stable
# Mon, 30 Nov 2026 19:49:46 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Mon, 30 Nov 2026 19:49:46 GMT
ARG VERSION=26.11.3.10
# Mon, 30 Nov 2026 19:49:46 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Mon, 30 Nov 2026 19:50:13 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.3.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local --tmp -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt_update() { apt-get update --error-on=any || { sed -i -e "s|${apt_archive}|http://archive.ubuntu.com|g" -e "s|${apt_ports_archive}|http://ports.ubuntu.com|g" /etc/apt/sources.list && apt-get update --error-on=any; }; }     ; apt_update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt_update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:50:14 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.3.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local --tmp -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:50:15 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.3.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Mon, 30 Nov 2026 19:50:15 GMT
ENV LANG=en_US.UTF-8
# Mon, 30 Nov 2026 19:50:15 GMT
ENV TZ=UTC
# Mon, 30 Nov 2026 19:50:15 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.3.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Mon, 30 Nov 2026 19:50:15 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Mon, 30 Nov 2026 19:50:15 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Mon, 30 Nov 2026 19:50:15 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Mon, 30 Nov 2026 19:50:15 GMT
VOLUME [/var/lib/clickhouse]
# Mon, 30 Nov 2026 19:50:15 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Mon, 30 Nov 2026 19:50:15 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:ba082564e6605eeb2e1abc91a762985d2e8afea393433de08e798c1eee36d028`  
		Last Modified: Tue, 17 Nov 2026 10:29:03 GMT  
		Size: 30.1 MB (30069815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:681a43eb3f28b56d734563d6ab8ede05be408e435b2088a7e1cc2a7d2655694d`  
		Last Modified: Mon, 30 Nov 2026 19:50:41 GMT  
		Size: 7.5 MB (7549089 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:761e4917eb5e41aa035701c233b5ca53f53c26699ed3d8669146efc63446a3f3`  
		Last Modified: Mon, 30 Nov 2026 19:50:46 GMT  
		Size: 262.8 MB (262771090 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9fc977b43bfcad86904a3b76af5c4f355d33512429c78cd9d4853dddb3d668aa`  
		Last Modified: Mon, 30 Nov 2026 19:50:41 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b5ba3e364a66ca722930037a5b7a8667893b42fa522261ef7dab7414f57d8855`  
		Last Modified: Mon, 30 Nov 2026 19:50:41 GMT  
		Size: 865.8 KB (865750 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:415c70d31d6e5941d6b2186ea92dbde166eed362193aeadbf517ce7245617ba7`  
		Last Modified: Mon, 30 Nov 2026 19:50:42 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b16ec05add6f9abeb44d68977585149c7e0085f51a1cd48417a01d7a3085e812`  
		Last Modified: Mon, 30 Nov 2026 19:50:42 GMT  
		Size: 362.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ede61c01b5d095649bb66a196b7422080a3c64aa2597bfeb572bf82d70311a59`  
		Last Modified: Mon, 30 Nov 2026 19:50:42 GMT  
		Size: 3.9 KB (3902 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.11.3.10-jammy` - unknown; unknown

```console
$ docker pull clickhouse@sha256:c0b8a97dff6b5676cd65e9a23a2647dd278d879692603cb67347bdfc9344fc6b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **29.3 KB (29275 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1226310a19695a770f41e5f842dbc9c97009fc6acbabf770910bb2ccba1b4bc4`

```dockerfile
```

-	Layers:
	-	`sha256:27146ed7deb5d170b174481fab6ce92ec61cf006a4e0a4bd9b6a3eba59334ec6`  
		Last Modified: Mon, 30 Nov 2026 19:50:41 GMT  
		Size: 29.3 KB (29275 bytes)  
		MIME: application/vnd.in-toto+json

### `clickhouse:26.11.3.10-jammy` - linux; arm64 variant v8

```console
$ docker pull clickhouse@sha256:b46e214dca038a255f039befaef9f1d135da1190eee9344105934b5036c444bd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **273.8 MB (273765197 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e5f1e40673976e25825d52a02dc8215186a17e6358ff36d51e45f13e599c228e`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Tue, 17 Nov 2026 09:19:59 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:19:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:19:59 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:20:01 GMT
ADD file:6bce4fdebb10a8b24e53d16e55018c30492d5ee28cb2fef5f2d3c884f6604f00 in / 
# Tue, 17 Nov 2026 09:20:01 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 19:48:24 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Mon, 30 Nov 2026 19:48:24 GMT
ARG apt_archive=http://archive.ubuntu.com
# Mon, 30 Nov 2026 19:48:24 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Mon, 30 Nov 2026 19:48:24 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN apt_update() { apt-get update --error-on=any || { sed -i -e "s|${apt_archive}|http://archive.ubuntu.com|g" -e "s|${apt_ports_archive}|http://ports.ubuntu.com|g" /etc/apt/sources.list && apt-get update --error-on=any; }; }     && sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt_update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Mon, 30 Nov 2026 19:48:24 GMT
ARG REPO_CHANNEL=stable
# Mon, 30 Nov 2026 19:48:24 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Mon, 30 Nov 2026 19:48:24 GMT
ARG VERSION=26.11.3.10
# Mon, 30 Nov 2026 19:48:24 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Mon, 30 Nov 2026 19:48:57 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.3.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local --tmp -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt_update() { apt-get update --error-on=any || { sed -i -e "s|${apt_archive}|http://archive.ubuntu.com|g" -e "s|${apt_ports_archive}|http://ports.ubuntu.com|g" /etc/apt/sources.list && apt-get update --error-on=any; }; }     ; apt_update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt_update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:48:57 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.3.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local --tmp -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:48:58 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.3.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Mon, 30 Nov 2026 19:48:58 GMT
ENV LANG=en_US.UTF-8
# Mon, 30 Nov 2026 19:48:58 GMT
ENV TZ=UTC
# Mon, 30 Nov 2026 19:48:58 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.3.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Mon, 30 Nov 2026 19:48:58 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Mon, 30 Nov 2026 19:48:58 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Mon, 30 Nov 2026 19:48:58 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Mon, 30 Nov 2026 19:48:58 GMT
VOLUME [/var/lib/clickhouse]
# Mon, 30 Nov 2026 19:48:58 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Mon, 30 Nov 2026 19:48:58 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:f74d428f3a50d80794f319eb7946ab24cf864bf8f7b5ce874517630417932f0c`  
		Last Modified: Tue, 17 Nov 2026 10:29:10 GMT  
		Size: 28.0 MB (28001401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6bde6b6db50bd3fd88e87ddafcb17a28175e6ccb5a3902dcc09abddbdebc9fae`  
		Last Modified: Mon, 30 Nov 2026 19:49:18 GMT  
		Size: 7.5 MB (7532184 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:94aa11154eca144d7ceccda4097a81896084c42f4a6550882eba56bf3ca50aef`  
		Last Modified: Mon, 30 Nov 2026 19:49:22 GMT  
		Size: 237.4 MB (237361293 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6bcbef8ecafba0bb3ecd94bc7d1c4ed51c235a8ddc560fbb718b888b95b7a9a3`  
		Last Modified: Mon, 30 Nov 2026 19:49:17 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4fe5d6d0b9a8634364d5ba63f916954468d9322547d0e201747f2d0a3ad335b1`  
		Last Modified: Mon, 30 Nov 2026 19:49:17 GMT  
		Size: 865.8 KB (865752 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d663254c1972000082c93ada7e48a06e40958780cf782acbaf159f88899eeefa`  
		Last Modified: Mon, 30 Nov 2026 19:49:19 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9ac6e8311e2308ecf9dff69370ffc4f4c1675ce110368fdf0bc8141ab10fc6ba`  
		Last Modified: Mon, 30 Nov 2026 19:49:19 GMT  
		Size: 364.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0de2f0a2b3fdd2d2052a7b5486d2688e026a5e43ec9864f855547bf80f7b970f`  
		Last Modified: Mon, 30 Nov 2026 19:49:19 GMT  
		Size: 3.9 KB (3901 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.11.3.10-jammy` - unknown; unknown

```console
$ docker pull clickhouse@sha256:ade1113b5aeec3def6792065dbb94191f97a84f576166cb764f8eab996bf2936
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **29.5 KB (29486 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fc0489810cc20e523cce07e4edf88fff9b24aa9fcee9967d35adf3718332a7bb`

```dockerfile
```

-	Layers:
	-	`sha256:5139fb7209916d9ae669bd2ca93b676d4d1335e82a2b4013853809a525cc643a`  
		Last Modified: Mon, 30 Nov 2026 19:49:17 GMT  
		Size: 29.5 KB (29486 bytes)  
		MIME: application/vnd.in-toto+json

## `clickhouse:26.3`

```console
$ docker pull clickhouse@sha256:cc1e57ad058c24a49d7c6c59371297f6a68450497c6d80847b53bcb2b11b2295
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `clickhouse:26.3` - linux; amd64

```console
$ docker pull clickhouse@sha256:76704e1799d77380cfac306f165c72b8c0d6499c2383b1fae705eaf280a6bf1d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **269.4 MB (269426518 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f00a451deddef3de3923a825fd59eea0fbfe7eb65be98352c5d185358df2996d`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Tue, 17 Nov 2026 09:18:24 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:18:24 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:18:24 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:18:27 GMT
ADD file:577abcbf057cdd5d520b6dbfa56d772c9fb1fa3dd63cb6db8942d63dfc9d902b in / 
# Tue, 17 Nov 2026 09:18:27 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 19:49:52 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Mon, 30 Nov 2026 19:49:52 GMT
ARG apt_archive=http://archive.ubuntu.com
# Mon, 30 Nov 2026 19:49:52 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com
RUN sed -i "s|http://archive.ubuntu.com|${apt_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Mon, 30 Nov 2026 19:49:52 GMT
ARG REPO_CHANNEL=stable
# Mon, 30 Nov 2026 19:49:52 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Mon, 30 Nov 2026 19:49:52 GMT
ARG VERSION=26.3.72.6
# Mon, 30 Nov 2026 19:49:52 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Mon, 30 Nov 2026 19:50:22 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.72.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:50:22 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.72.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:50:23 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.72.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Mon, 30 Nov 2026 19:50:23 GMT
ENV LANG=en_US.UTF-8
# Mon, 30 Nov 2026 19:50:23 GMT
ENV TZ=UTC
# Mon, 30 Nov 2026 19:50:23 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.72.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Mon, 30 Nov 2026 19:50:23 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Mon, 30 Nov 2026 19:50:23 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Mon, 30 Nov 2026 19:50:23 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Mon, 30 Nov 2026 19:50:23 GMT
VOLUME [/var/lib/clickhouse]
# Mon, 30 Nov 2026 19:50:23 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Mon, 30 Nov 2026 19:50:23 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:ba082564e6605eeb2e1abc91a762985d2e8afea393433de08e798c1eee36d028`  
		Last Modified: Tue, 17 Nov 2026 10:29:03 GMT  
		Size: 30.1 MB (30069815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:af5219826463dc0a4ce6eb408e047133b1b392a2251de97a8cf5a2c21b51f4bb`  
		Last Modified: Mon, 30 Nov 2026 19:50:47 GMT  
		Size: 7.5 MB (7549156 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7047afd6549d291ebc27ebd3d0b1d6eee6c8986c4e6c3a2a8eb41000945df536`  
		Last Modified: Mon, 30 Nov 2026 19:50:51 GMT  
		Size: 230.9 MB (230937498 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fad73d6f40baaf5221242bf56e73ec089826adc66a994ef4f85e31e9e0fbe78a`  
		Last Modified: Mon, 30 Nov 2026 19:50:46 GMT  
		Size: 187.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5707a6f908eceae0b025f608b5ae15d5343cfa1beba28c6551f51ed764a4232a`  
		Last Modified: Mon, 30 Nov 2026 19:50:46 GMT  
		Size: 865.7 KB (865748 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3b21928fa59de084294cb5405da897f855141bbbf22bd1e8ff025fbd193730c3`  
		Last Modified: Mon, 30 Nov 2026 19:50:48 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f392874730f25e956171045118606b544e31f932afa04a7285e68473c9ac5ee`  
		Last Modified: Mon, 30 Nov 2026 19:50:48 GMT  
		Size: 362.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8b27531cf6d6474010a4c751b8ad901031c825daf05c4572a9742a62477b1d7e`  
		Last Modified: Mon, 30 Nov 2026 19:50:48 GMT  
		Size: 3.6 KB (3636 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.3` - unknown; unknown

```console
$ docker pull clickhouse@sha256:51d4f69f3cd40b80376b91afc134bcc7678c5f3bfc377cefd8109017f2bdfd75
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **26.2 KB (26223 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:501a0e75a4854461c87ce46fa16afab970d2192dcda14e752326738a5077187a`

```dockerfile
```

-	Layers:
	-	`sha256:5f20f35b9162ccd2a2654d15eaddac251f4cf10bf1ee42f1989ffc78f00f4dfa`  
		Last Modified: Mon, 30 Nov 2026 19:50:46 GMT  
		Size: 26.2 KB (26223 bytes)  
		MIME: application/vnd.in-toto+json

### `clickhouse:26.3` - linux; arm64 variant v8

```console
$ docker pull clickhouse@sha256:4ab757fca425b4d6d9d60a99a9f2a5917c39bcd52bb6a73f309322820b51ccd4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **251.8 MB (251771764 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6312b6b741427cfb6808a772e1b7cd80aa14e7a66f46663df6bb9a9e5a4f579b`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Tue, 17 Nov 2026 09:19:59 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:19:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:19:59 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:20:01 GMT
ADD file:6bce4fdebb10a8b24e53d16e55018c30492d5ee28cb2fef5f2d3c884f6604f00 in / 
# Tue, 17 Nov 2026 09:20:01 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 19:48:33 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Mon, 30 Nov 2026 19:48:33 GMT
ARG apt_archive=http://archive.ubuntu.com
# Mon, 30 Nov 2026 19:48:33 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com
RUN sed -i "s|http://archive.ubuntu.com|${apt_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Mon, 30 Nov 2026 19:48:33 GMT
ARG REPO_CHANNEL=stable
# Mon, 30 Nov 2026 19:48:33 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Mon, 30 Nov 2026 19:48:33 GMT
ARG VERSION=26.3.72.6
# Mon, 30 Nov 2026 19:48:33 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Mon, 30 Nov 2026 19:49:06 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.72.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:49:06 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.72.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:49:07 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.72.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Mon, 30 Nov 2026 19:49:07 GMT
ENV LANG=en_US.UTF-8
# Mon, 30 Nov 2026 19:49:07 GMT
ENV TZ=UTC
# Mon, 30 Nov 2026 19:49:07 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.72.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Mon, 30 Nov 2026 19:49:07 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Mon, 30 Nov 2026 19:49:08 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Mon, 30 Nov 2026 19:49:08 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Mon, 30 Nov 2026 19:49:08 GMT
VOLUME [/var/lib/clickhouse]
# Mon, 30 Nov 2026 19:49:08 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Mon, 30 Nov 2026 19:49:08 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:f74d428f3a50d80794f319eb7946ab24cf864bf8f7b5ce874517630417932f0c`  
		Last Modified: Tue, 17 Nov 2026 10:29:10 GMT  
		Size: 28.0 MB (28001401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5448495de936725145b8927ec4c1076c05714b3bcc9f1ae21cc3d817974a106e`  
		Last Modified: Mon, 30 Nov 2026 19:49:29 GMT  
		Size: 7.5 MB (7532172 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b275a230e266cc47f631ab271c8902068177eb0352bea182d3bf01436fc7f854`  
		Last Modified: Mon, 30 Nov 2026 19:49:33 GMT  
		Size: 215.4 MB (215368143 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cca5a07f5efbec670248f818cf23d3b7f8f42fac67e7ef51e179eaea71efaac8`  
		Last Modified: Mon, 30 Nov 2026 19:49:29 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1900b28592e9199e0dcb5807d3c0639952e89515f6a195aa1efecf66de945721`  
		Last Modified: Mon, 30 Nov 2026 19:49:29 GMT  
		Size: 865.7 KB (865749 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:54b4b5b0e5e8a7df89da60184dd0b8ff94e66dc99168bfd64fc74cf17d14faf6`  
		Last Modified: Mon, 30 Nov 2026 19:49:30 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dc3fa7cef73937eae19fc123d33aeefbf702d565aea98b74594c46f3bc559c72`  
		Last Modified: Mon, 30 Nov 2026 19:49:30 GMT  
		Size: 361.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:915308399fc762a759b795bbeb95f08e4d79d0ed20d22c5e6d000b88c87d430b`  
		Last Modified: Mon, 30 Nov 2026 19:49:31 GMT  
		Size: 3.6 KB (3636 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.3` - unknown; unknown

```console
$ docker pull clickhouse@sha256:ef7383d6ba0f2b727bb4a64456f1d2cc0e855f39696e1cc76c3c5564a3565ec2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **26.4 KB (26412 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f53b6e87d769e13919997c82d2d72869048cb5bb918a39b226906c9b0ef8b718`

```dockerfile
```

-	Layers:
	-	`sha256:a235df11240d1c6f4255c16e446003d2e972dd4f48c30699fb745a6872e1a406`  
		Last Modified: Mon, 30 Nov 2026 19:49:29 GMT  
		Size: 26.4 KB (26412 bytes)  
		MIME: application/vnd.in-toto+json

## `clickhouse:26.3-jammy`

```console
$ docker pull clickhouse@sha256:cc1e57ad058c24a49d7c6c59371297f6a68450497c6d80847b53bcb2b11b2295
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `clickhouse:26.3-jammy` - linux; amd64

```console
$ docker pull clickhouse@sha256:76704e1799d77380cfac306f165c72b8c0d6499c2383b1fae705eaf280a6bf1d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **269.4 MB (269426518 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f00a451deddef3de3923a825fd59eea0fbfe7eb65be98352c5d185358df2996d`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Tue, 17 Nov 2026 09:18:24 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:18:24 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:18:24 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:18:27 GMT
ADD file:577abcbf057cdd5d520b6dbfa56d772c9fb1fa3dd63cb6db8942d63dfc9d902b in / 
# Tue, 17 Nov 2026 09:18:27 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 19:49:52 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Mon, 30 Nov 2026 19:49:52 GMT
ARG apt_archive=http://archive.ubuntu.com
# Mon, 30 Nov 2026 19:49:52 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com
RUN sed -i "s|http://archive.ubuntu.com|${apt_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Mon, 30 Nov 2026 19:49:52 GMT
ARG REPO_CHANNEL=stable
# Mon, 30 Nov 2026 19:49:52 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Mon, 30 Nov 2026 19:49:52 GMT
ARG VERSION=26.3.72.6
# Mon, 30 Nov 2026 19:49:52 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Mon, 30 Nov 2026 19:50:22 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.72.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:50:22 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.72.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:50:23 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.72.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Mon, 30 Nov 2026 19:50:23 GMT
ENV LANG=en_US.UTF-8
# Mon, 30 Nov 2026 19:50:23 GMT
ENV TZ=UTC
# Mon, 30 Nov 2026 19:50:23 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.72.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Mon, 30 Nov 2026 19:50:23 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Mon, 30 Nov 2026 19:50:23 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Mon, 30 Nov 2026 19:50:23 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Mon, 30 Nov 2026 19:50:23 GMT
VOLUME [/var/lib/clickhouse]
# Mon, 30 Nov 2026 19:50:23 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Mon, 30 Nov 2026 19:50:23 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:ba082564e6605eeb2e1abc91a762985d2e8afea393433de08e798c1eee36d028`  
		Last Modified: Tue, 17 Nov 2026 10:29:03 GMT  
		Size: 30.1 MB (30069815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:af5219826463dc0a4ce6eb408e047133b1b392a2251de97a8cf5a2c21b51f4bb`  
		Last Modified: Mon, 30 Nov 2026 19:50:47 GMT  
		Size: 7.5 MB (7549156 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7047afd6549d291ebc27ebd3d0b1d6eee6c8986c4e6c3a2a8eb41000945df536`  
		Last Modified: Mon, 30 Nov 2026 19:50:51 GMT  
		Size: 230.9 MB (230937498 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fad73d6f40baaf5221242bf56e73ec089826adc66a994ef4f85e31e9e0fbe78a`  
		Last Modified: Mon, 30 Nov 2026 19:50:46 GMT  
		Size: 187.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5707a6f908eceae0b025f608b5ae15d5343cfa1beba28c6551f51ed764a4232a`  
		Last Modified: Mon, 30 Nov 2026 19:50:46 GMT  
		Size: 865.7 KB (865748 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3b21928fa59de084294cb5405da897f855141bbbf22bd1e8ff025fbd193730c3`  
		Last Modified: Mon, 30 Nov 2026 19:50:48 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f392874730f25e956171045118606b544e31f932afa04a7285e68473c9ac5ee`  
		Last Modified: Mon, 30 Nov 2026 19:50:48 GMT  
		Size: 362.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8b27531cf6d6474010a4c751b8ad901031c825daf05c4572a9742a62477b1d7e`  
		Last Modified: Mon, 30 Nov 2026 19:50:48 GMT  
		Size: 3.6 KB (3636 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.3-jammy` - unknown; unknown

```console
$ docker pull clickhouse@sha256:51d4f69f3cd40b80376b91afc134bcc7678c5f3bfc377cefd8109017f2bdfd75
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **26.2 KB (26223 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:501a0e75a4854461c87ce46fa16afab970d2192dcda14e752326738a5077187a`

```dockerfile
```

-	Layers:
	-	`sha256:5f20f35b9162ccd2a2654d15eaddac251f4cf10bf1ee42f1989ffc78f00f4dfa`  
		Last Modified: Mon, 30 Nov 2026 19:50:46 GMT  
		Size: 26.2 KB (26223 bytes)  
		MIME: application/vnd.in-toto+json

### `clickhouse:26.3-jammy` - linux; arm64 variant v8

```console
$ docker pull clickhouse@sha256:4ab757fca425b4d6d9d60a99a9f2a5917c39bcd52bb6a73f309322820b51ccd4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **251.8 MB (251771764 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6312b6b741427cfb6808a772e1b7cd80aa14e7a66f46663df6bb9a9e5a4f579b`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Tue, 17 Nov 2026 09:19:59 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:19:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:19:59 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:20:01 GMT
ADD file:6bce4fdebb10a8b24e53d16e55018c30492d5ee28cb2fef5f2d3c884f6604f00 in / 
# Tue, 17 Nov 2026 09:20:01 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 19:48:33 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Mon, 30 Nov 2026 19:48:33 GMT
ARG apt_archive=http://archive.ubuntu.com
# Mon, 30 Nov 2026 19:48:33 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com
RUN sed -i "s|http://archive.ubuntu.com|${apt_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Mon, 30 Nov 2026 19:48:33 GMT
ARG REPO_CHANNEL=stable
# Mon, 30 Nov 2026 19:48:33 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Mon, 30 Nov 2026 19:48:33 GMT
ARG VERSION=26.3.72.6
# Mon, 30 Nov 2026 19:48:33 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Mon, 30 Nov 2026 19:49:06 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.72.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:49:06 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.72.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:49:07 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.72.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Mon, 30 Nov 2026 19:49:07 GMT
ENV LANG=en_US.UTF-8
# Mon, 30 Nov 2026 19:49:07 GMT
ENV TZ=UTC
# Mon, 30 Nov 2026 19:49:07 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.72.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Mon, 30 Nov 2026 19:49:07 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Mon, 30 Nov 2026 19:49:08 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Mon, 30 Nov 2026 19:49:08 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Mon, 30 Nov 2026 19:49:08 GMT
VOLUME [/var/lib/clickhouse]
# Mon, 30 Nov 2026 19:49:08 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Mon, 30 Nov 2026 19:49:08 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:f74d428f3a50d80794f319eb7946ab24cf864bf8f7b5ce874517630417932f0c`  
		Last Modified: Tue, 17 Nov 2026 10:29:10 GMT  
		Size: 28.0 MB (28001401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5448495de936725145b8927ec4c1076c05714b3bcc9f1ae21cc3d817974a106e`  
		Last Modified: Mon, 30 Nov 2026 19:49:29 GMT  
		Size: 7.5 MB (7532172 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b275a230e266cc47f631ab271c8902068177eb0352bea182d3bf01436fc7f854`  
		Last Modified: Mon, 30 Nov 2026 19:49:33 GMT  
		Size: 215.4 MB (215368143 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cca5a07f5efbec670248f818cf23d3b7f8f42fac67e7ef51e179eaea71efaac8`  
		Last Modified: Mon, 30 Nov 2026 19:49:29 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1900b28592e9199e0dcb5807d3c0639952e89515f6a195aa1efecf66de945721`  
		Last Modified: Mon, 30 Nov 2026 19:49:29 GMT  
		Size: 865.7 KB (865749 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:54b4b5b0e5e8a7df89da60184dd0b8ff94e66dc99168bfd64fc74cf17d14faf6`  
		Last Modified: Mon, 30 Nov 2026 19:49:30 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dc3fa7cef73937eae19fc123d33aeefbf702d565aea98b74594c46f3bc559c72`  
		Last Modified: Mon, 30 Nov 2026 19:49:30 GMT  
		Size: 361.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:915308399fc762a759b795bbeb95f08e4d79d0ed20d22c5e6d000b88c87d430b`  
		Last Modified: Mon, 30 Nov 2026 19:49:31 GMT  
		Size: 3.6 KB (3636 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.3-jammy` - unknown; unknown

```console
$ docker pull clickhouse@sha256:ef7383d6ba0f2b727bb4a64456f1d2cc0e855f39696e1cc76c3c5564a3565ec2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **26.4 KB (26412 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f53b6e87d769e13919997c82d2d72869048cb5bb918a39b226906c9b0ef8b718`

```dockerfile
```

-	Layers:
	-	`sha256:a235df11240d1c6f4255c16e446003d2e972dd4f48c30699fb745a6872e1a406`  
		Last Modified: Mon, 30 Nov 2026 19:49:29 GMT  
		Size: 26.4 KB (26412 bytes)  
		MIME: application/vnd.in-toto+json

## `clickhouse:26.3.72`

```console
$ docker pull clickhouse@sha256:cc1e57ad058c24a49d7c6c59371297f6a68450497c6d80847b53bcb2b11b2295
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `clickhouse:26.3.72` - linux; amd64

```console
$ docker pull clickhouse@sha256:76704e1799d77380cfac306f165c72b8c0d6499c2383b1fae705eaf280a6bf1d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **269.4 MB (269426518 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f00a451deddef3de3923a825fd59eea0fbfe7eb65be98352c5d185358df2996d`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Tue, 17 Nov 2026 09:18:24 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:18:24 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:18:24 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:18:27 GMT
ADD file:577abcbf057cdd5d520b6dbfa56d772c9fb1fa3dd63cb6db8942d63dfc9d902b in / 
# Tue, 17 Nov 2026 09:18:27 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 19:49:52 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Mon, 30 Nov 2026 19:49:52 GMT
ARG apt_archive=http://archive.ubuntu.com
# Mon, 30 Nov 2026 19:49:52 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com
RUN sed -i "s|http://archive.ubuntu.com|${apt_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Mon, 30 Nov 2026 19:49:52 GMT
ARG REPO_CHANNEL=stable
# Mon, 30 Nov 2026 19:49:52 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Mon, 30 Nov 2026 19:49:52 GMT
ARG VERSION=26.3.72.6
# Mon, 30 Nov 2026 19:49:52 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Mon, 30 Nov 2026 19:50:22 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.72.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:50:22 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.72.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:50:23 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.72.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Mon, 30 Nov 2026 19:50:23 GMT
ENV LANG=en_US.UTF-8
# Mon, 30 Nov 2026 19:50:23 GMT
ENV TZ=UTC
# Mon, 30 Nov 2026 19:50:23 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.72.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Mon, 30 Nov 2026 19:50:23 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Mon, 30 Nov 2026 19:50:23 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Mon, 30 Nov 2026 19:50:23 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Mon, 30 Nov 2026 19:50:23 GMT
VOLUME [/var/lib/clickhouse]
# Mon, 30 Nov 2026 19:50:23 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Mon, 30 Nov 2026 19:50:23 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:ba082564e6605eeb2e1abc91a762985d2e8afea393433de08e798c1eee36d028`  
		Last Modified: Tue, 17 Nov 2026 10:29:03 GMT  
		Size: 30.1 MB (30069815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:af5219826463dc0a4ce6eb408e047133b1b392a2251de97a8cf5a2c21b51f4bb`  
		Last Modified: Mon, 30 Nov 2026 19:50:47 GMT  
		Size: 7.5 MB (7549156 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7047afd6549d291ebc27ebd3d0b1d6eee6c8986c4e6c3a2a8eb41000945df536`  
		Last Modified: Mon, 30 Nov 2026 19:50:51 GMT  
		Size: 230.9 MB (230937498 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fad73d6f40baaf5221242bf56e73ec089826adc66a994ef4f85e31e9e0fbe78a`  
		Last Modified: Mon, 30 Nov 2026 19:50:46 GMT  
		Size: 187.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5707a6f908eceae0b025f608b5ae15d5343cfa1beba28c6551f51ed764a4232a`  
		Last Modified: Mon, 30 Nov 2026 19:50:46 GMT  
		Size: 865.7 KB (865748 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3b21928fa59de084294cb5405da897f855141bbbf22bd1e8ff025fbd193730c3`  
		Last Modified: Mon, 30 Nov 2026 19:50:48 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f392874730f25e956171045118606b544e31f932afa04a7285e68473c9ac5ee`  
		Last Modified: Mon, 30 Nov 2026 19:50:48 GMT  
		Size: 362.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8b27531cf6d6474010a4c751b8ad901031c825daf05c4572a9742a62477b1d7e`  
		Last Modified: Mon, 30 Nov 2026 19:50:48 GMT  
		Size: 3.6 KB (3636 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.3.72` - unknown; unknown

```console
$ docker pull clickhouse@sha256:51d4f69f3cd40b80376b91afc134bcc7678c5f3bfc377cefd8109017f2bdfd75
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **26.2 KB (26223 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:501a0e75a4854461c87ce46fa16afab970d2192dcda14e752326738a5077187a`

```dockerfile
```

-	Layers:
	-	`sha256:5f20f35b9162ccd2a2654d15eaddac251f4cf10bf1ee42f1989ffc78f00f4dfa`  
		Last Modified: Mon, 30 Nov 2026 19:50:46 GMT  
		Size: 26.2 KB (26223 bytes)  
		MIME: application/vnd.in-toto+json

### `clickhouse:26.3.72` - linux; arm64 variant v8

```console
$ docker pull clickhouse@sha256:4ab757fca425b4d6d9d60a99a9f2a5917c39bcd52bb6a73f309322820b51ccd4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **251.8 MB (251771764 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6312b6b741427cfb6808a772e1b7cd80aa14e7a66f46663df6bb9a9e5a4f579b`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Tue, 17 Nov 2026 09:19:59 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:19:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:19:59 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:20:01 GMT
ADD file:6bce4fdebb10a8b24e53d16e55018c30492d5ee28cb2fef5f2d3c884f6604f00 in / 
# Tue, 17 Nov 2026 09:20:01 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 19:48:33 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Mon, 30 Nov 2026 19:48:33 GMT
ARG apt_archive=http://archive.ubuntu.com
# Mon, 30 Nov 2026 19:48:33 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com
RUN sed -i "s|http://archive.ubuntu.com|${apt_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Mon, 30 Nov 2026 19:48:33 GMT
ARG REPO_CHANNEL=stable
# Mon, 30 Nov 2026 19:48:33 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Mon, 30 Nov 2026 19:48:33 GMT
ARG VERSION=26.3.72.6
# Mon, 30 Nov 2026 19:48:33 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Mon, 30 Nov 2026 19:49:06 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.72.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:49:06 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.72.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:49:07 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.72.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Mon, 30 Nov 2026 19:49:07 GMT
ENV LANG=en_US.UTF-8
# Mon, 30 Nov 2026 19:49:07 GMT
ENV TZ=UTC
# Mon, 30 Nov 2026 19:49:07 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.72.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Mon, 30 Nov 2026 19:49:07 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Mon, 30 Nov 2026 19:49:08 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Mon, 30 Nov 2026 19:49:08 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Mon, 30 Nov 2026 19:49:08 GMT
VOLUME [/var/lib/clickhouse]
# Mon, 30 Nov 2026 19:49:08 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Mon, 30 Nov 2026 19:49:08 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:f74d428f3a50d80794f319eb7946ab24cf864bf8f7b5ce874517630417932f0c`  
		Last Modified: Tue, 17 Nov 2026 10:29:10 GMT  
		Size: 28.0 MB (28001401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5448495de936725145b8927ec4c1076c05714b3bcc9f1ae21cc3d817974a106e`  
		Last Modified: Mon, 30 Nov 2026 19:49:29 GMT  
		Size: 7.5 MB (7532172 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b275a230e266cc47f631ab271c8902068177eb0352bea182d3bf01436fc7f854`  
		Last Modified: Mon, 30 Nov 2026 19:49:33 GMT  
		Size: 215.4 MB (215368143 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cca5a07f5efbec670248f818cf23d3b7f8f42fac67e7ef51e179eaea71efaac8`  
		Last Modified: Mon, 30 Nov 2026 19:49:29 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1900b28592e9199e0dcb5807d3c0639952e89515f6a195aa1efecf66de945721`  
		Last Modified: Mon, 30 Nov 2026 19:49:29 GMT  
		Size: 865.7 KB (865749 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:54b4b5b0e5e8a7df89da60184dd0b8ff94e66dc99168bfd64fc74cf17d14faf6`  
		Last Modified: Mon, 30 Nov 2026 19:49:30 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dc3fa7cef73937eae19fc123d33aeefbf702d565aea98b74594c46f3bc559c72`  
		Last Modified: Mon, 30 Nov 2026 19:49:30 GMT  
		Size: 361.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:915308399fc762a759b795bbeb95f08e4d79d0ed20d22c5e6d000b88c87d430b`  
		Last Modified: Mon, 30 Nov 2026 19:49:31 GMT  
		Size: 3.6 KB (3636 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.3.72` - unknown; unknown

```console
$ docker pull clickhouse@sha256:ef7383d6ba0f2b727bb4a64456f1d2cc0e855f39696e1cc76c3c5564a3565ec2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **26.4 KB (26412 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f53b6e87d769e13919997c82d2d72869048cb5bb918a39b226906c9b0ef8b718`

```dockerfile
```

-	Layers:
	-	`sha256:a235df11240d1c6f4255c16e446003d2e972dd4f48c30699fb745a6872e1a406`  
		Last Modified: Mon, 30 Nov 2026 19:49:29 GMT  
		Size: 26.4 KB (26412 bytes)  
		MIME: application/vnd.in-toto+json

## `clickhouse:26.3.72-jammy`

```console
$ docker pull clickhouse@sha256:cc1e57ad058c24a49d7c6c59371297f6a68450497c6d80847b53bcb2b11b2295
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `clickhouse:26.3.72-jammy` - linux; amd64

```console
$ docker pull clickhouse@sha256:76704e1799d77380cfac306f165c72b8c0d6499c2383b1fae705eaf280a6bf1d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **269.4 MB (269426518 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f00a451deddef3de3923a825fd59eea0fbfe7eb65be98352c5d185358df2996d`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Tue, 17 Nov 2026 09:18:24 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:18:24 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:18:24 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:18:27 GMT
ADD file:577abcbf057cdd5d520b6dbfa56d772c9fb1fa3dd63cb6db8942d63dfc9d902b in / 
# Tue, 17 Nov 2026 09:18:27 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 19:49:52 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Mon, 30 Nov 2026 19:49:52 GMT
ARG apt_archive=http://archive.ubuntu.com
# Mon, 30 Nov 2026 19:49:52 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com
RUN sed -i "s|http://archive.ubuntu.com|${apt_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Mon, 30 Nov 2026 19:49:52 GMT
ARG REPO_CHANNEL=stable
# Mon, 30 Nov 2026 19:49:52 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Mon, 30 Nov 2026 19:49:52 GMT
ARG VERSION=26.3.72.6
# Mon, 30 Nov 2026 19:49:52 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Mon, 30 Nov 2026 19:50:22 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.72.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:50:22 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.72.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:50:23 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.72.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Mon, 30 Nov 2026 19:50:23 GMT
ENV LANG=en_US.UTF-8
# Mon, 30 Nov 2026 19:50:23 GMT
ENV TZ=UTC
# Mon, 30 Nov 2026 19:50:23 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.72.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Mon, 30 Nov 2026 19:50:23 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Mon, 30 Nov 2026 19:50:23 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Mon, 30 Nov 2026 19:50:23 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Mon, 30 Nov 2026 19:50:23 GMT
VOLUME [/var/lib/clickhouse]
# Mon, 30 Nov 2026 19:50:23 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Mon, 30 Nov 2026 19:50:23 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:ba082564e6605eeb2e1abc91a762985d2e8afea393433de08e798c1eee36d028`  
		Last Modified: Tue, 17 Nov 2026 10:29:03 GMT  
		Size: 30.1 MB (30069815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:af5219826463dc0a4ce6eb408e047133b1b392a2251de97a8cf5a2c21b51f4bb`  
		Last Modified: Mon, 30 Nov 2026 19:50:47 GMT  
		Size: 7.5 MB (7549156 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7047afd6549d291ebc27ebd3d0b1d6eee6c8986c4e6c3a2a8eb41000945df536`  
		Last Modified: Mon, 30 Nov 2026 19:50:51 GMT  
		Size: 230.9 MB (230937498 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fad73d6f40baaf5221242bf56e73ec089826adc66a994ef4f85e31e9e0fbe78a`  
		Last Modified: Mon, 30 Nov 2026 19:50:46 GMT  
		Size: 187.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5707a6f908eceae0b025f608b5ae15d5343cfa1beba28c6551f51ed764a4232a`  
		Last Modified: Mon, 30 Nov 2026 19:50:46 GMT  
		Size: 865.7 KB (865748 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3b21928fa59de084294cb5405da897f855141bbbf22bd1e8ff025fbd193730c3`  
		Last Modified: Mon, 30 Nov 2026 19:50:48 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f392874730f25e956171045118606b544e31f932afa04a7285e68473c9ac5ee`  
		Last Modified: Mon, 30 Nov 2026 19:50:48 GMT  
		Size: 362.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8b27531cf6d6474010a4c751b8ad901031c825daf05c4572a9742a62477b1d7e`  
		Last Modified: Mon, 30 Nov 2026 19:50:48 GMT  
		Size: 3.6 KB (3636 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.3.72-jammy` - unknown; unknown

```console
$ docker pull clickhouse@sha256:51d4f69f3cd40b80376b91afc134bcc7678c5f3bfc377cefd8109017f2bdfd75
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **26.2 KB (26223 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:501a0e75a4854461c87ce46fa16afab970d2192dcda14e752326738a5077187a`

```dockerfile
```

-	Layers:
	-	`sha256:5f20f35b9162ccd2a2654d15eaddac251f4cf10bf1ee42f1989ffc78f00f4dfa`  
		Last Modified: Mon, 30 Nov 2026 19:50:46 GMT  
		Size: 26.2 KB (26223 bytes)  
		MIME: application/vnd.in-toto+json

### `clickhouse:26.3.72-jammy` - linux; arm64 variant v8

```console
$ docker pull clickhouse@sha256:4ab757fca425b4d6d9d60a99a9f2a5917c39bcd52bb6a73f309322820b51ccd4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **251.8 MB (251771764 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6312b6b741427cfb6808a772e1b7cd80aa14e7a66f46663df6bb9a9e5a4f579b`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Tue, 17 Nov 2026 09:19:59 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:19:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:19:59 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:20:01 GMT
ADD file:6bce4fdebb10a8b24e53d16e55018c30492d5ee28cb2fef5f2d3c884f6604f00 in / 
# Tue, 17 Nov 2026 09:20:01 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 19:48:33 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Mon, 30 Nov 2026 19:48:33 GMT
ARG apt_archive=http://archive.ubuntu.com
# Mon, 30 Nov 2026 19:48:33 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com
RUN sed -i "s|http://archive.ubuntu.com|${apt_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Mon, 30 Nov 2026 19:48:33 GMT
ARG REPO_CHANNEL=stable
# Mon, 30 Nov 2026 19:48:33 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Mon, 30 Nov 2026 19:48:33 GMT
ARG VERSION=26.3.72.6
# Mon, 30 Nov 2026 19:48:33 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Mon, 30 Nov 2026 19:49:06 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.72.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:49:06 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.72.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:49:07 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.72.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Mon, 30 Nov 2026 19:49:07 GMT
ENV LANG=en_US.UTF-8
# Mon, 30 Nov 2026 19:49:07 GMT
ENV TZ=UTC
# Mon, 30 Nov 2026 19:49:07 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.72.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Mon, 30 Nov 2026 19:49:07 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Mon, 30 Nov 2026 19:49:08 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Mon, 30 Nov 2026 19:49:08 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Mon, 30 Nov 2026 19:49:08 GMT
VOLUME [/var/lib/clickhouse]
# Mon, 30 Nov 2026 19:49:08 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Mon, 30 Nov 2026 19:49:08 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:f74d428f3a50d80794f319eb7946ab24cf864bf8f7b5ce874517630417932f0c`  
		Last Modified: Tue, 17 Nov 2026 10:29:10 GMT  
		Size: 28.0 MB (28001401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5448495de936725145b8927ec4c1076c05714b3bcc9f1ae21cc3d817974a106e`  
		Last Modified: Mon, 30 Nov 2026 19:49:29 GMT  
		Size: 7.5 MB (7532172 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b275a230e266cc47f631ab271c8902068177eb0352bea182d3bf01436fc7f854`  
		Last Modified: Mon, 30 Nov 2026 19:49:33 GMT  
		Size: 215.4 MB (215368143 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cca5a07f5efbec670248f818cf23d3b7f8f42fac67e7ef51e179eaea71efaac8`  
		Last Modified: Mon, 30 Nov 2026 19:49:29 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1900b28592e9199e0dcb5807d3c0639952e89515f6a195aa1efecf66de945721`  
		Last Modified: Mon, 30 Nov 2026 19:49:29 GMT  
		Size: 865.7 KB (865749 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:54b4b5b0e5e8a7df89da60184dd0b8ff94e66dc99168bfd64fc74cf17d14faf6`  
		Last Modified: Mon, 30 Nov 2026 19:49:30 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dc3fa7cef73937eae19fc123d33aeefbf702d565aea98b74594c46f3bc559c72`  
		Last Modified: Mon, 30 Nov 2026 19:49:30 GMT  
		Size: 361.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:915308399fc762a759b795bbeb95f08e4d79d0ed20d22c5e6d000b88c87d430b`  
		Last Modified: Mon, 30 Nov 2026 19:49:31 GMT  
		Size: 3.6 KB (3636 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.3.72-jammy` - unknown; unknown

```console
$ docker pull clickhouse@sha256:ef7383d6ba0f2b727bb4a64456f1d2cc0e855f39696e1cc76c3c5564a3565ec2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **26.4 KB (26412 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f53b6e87d769e13919997c82d2d72869048cb5bb918a39b226906c9b0ef8b718`

```dockerfile
```

-	Layers:
	-	`sha256:a235df11240d1c6f4255c16e446003d2e972dd4f48c30699fb745a6872e1a406`  
		Last Modified: Mon, 30 Nov 2026 19:49:29 GMT  
		Size: 26.4 KB (26412 bytes)  
		MIME: application/vnd.in-toto+json

## `clickhouse:26.3.72.6`

```console
$ docker pull clickhouse@sha256:cc1e57ad058c24a49d7c6c59371297f6a68450497c6d80847b53bcb2b11b2295
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `clickhouse:26.3.72.6` - linux; amd64

```console
$ docker pull clickhouse@sha256:76704e1799d77380cfac306f165c72b8c0d6499c2383b1fae705eaf280a6bf1d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **269.4 MB (269426518 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f00a451deddef3de3923a825fd59eea0fbfe7eb65be98352c5d185358df2996d`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Tue, 17 Nov 2026 09:18:24 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:18:24 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:18:24 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:18:27 GMT
ADD file:577abcbf057cdd5d520b6dbfa56d772c9fb1fa3dd63cb6db8942d63dfc9d902b in / 
# Tue, 17 Nov 2026 09:18:27 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 19:49:52 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Mon, 30 Nov 2026 19:49:52 GMT
ARG apt_archive=http://archive.ubuntu.com
# Mon, 30 Nov 2026 19:49:52 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com
RUN sed -i "s|http://archive.ubuntu.com|${apt_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Mon, 30 Nov 2026 19:49:52 GMT
ARG REPO_CHANNEL=stable
# Mon, 30 Nov 2026 19:49:52 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Mon, 30 Nov 2026 19:49:52 GMT
ARG VERSION=26.3.72.6
# Mon, 30 Nov 2026 19:49:52 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Mon, 30 Nov 2026 19:50:22 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.72.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:50:22 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.72.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:50:23 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.72.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Mon, 30 Nov 2026 19:50:23 GMT
ENV LANG=en_US.UTF-8
# Mon, 30 Nov 2026 19:50:23 GMT
ENV TZ=UTC
# Mon, 30 Nov 2026 19:50:23 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.72.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Mon, 30 Nov 2026 19:50:23 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Mon, 30 Nov 2026 19:50:23 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Mon, 30 Nov 2026 19:50:23 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Mon, 30 Nov 2026 19:50:23 GMT
VOLUME [/var/lib/clickhouse]
# Mon, 30 Nov 2026 19:50:23 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Mon, 30 Nov 2026 19:50:23 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:ba082564e6605eeb2e1abc91a762985d2e8afea393433de08e798c1eee36d028`  
		Last Modified: Tue, 17 Nov 2026 10:29:03 GMT  
		Size: 30.1 MB (30069815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:af5219826463dc0a4ce6eb408e047133b1b392a2251de97a8cf5a2c21b51f4bb`  
		Last Modified: Mon, 30 Nov 2026 19:50:47 GMT  
		Size: 7.5 MB (7549156 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7047afd6549d291ebc27ebd3d0b1d6eee6c8986c4e6c3a2a8eb41000945df536`  
		Last Modified: Mon, 30 Nov 2026 19:50:51 GMT  
		Size: 230.9 MB (230937498 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fad73d6f40baaf5221242bf56e73ec089826adc66a994ef4f85e31e9e0fbe78a`  
		Last Modified: Mon, 30 Nov 2026 19:50:46 GMT  
		Size: 187.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5707a6f908eceae0b025f608b5ae15d5343cfa1beba28c6551f51ed764a4232a`  
		Last Modified: Mon, 30 Nov 2026 19:50:46 GMT  
		Size: 865.7 KB (865748 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3b21928fa59de084294cb5405da897f855141bbbf22bd1e8ff025fbd193730c3`  
		Last Modified: Mon, 30 Nov 2026 19:50:48 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f392874730f25e956171045118606b544e31f932afa04a7285e68473c9ac5ee`  
		Last Modified: Mon, 30 Nov 2026 19:50:48 GMT  
		Size: 362.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8b27531cf6d6474010a4c751b8ad901031c825daf05c4572a9742a62477b1d7e`  
		Last Modified: Mon, 30 Nov 2026 19:50:48 GMT  
		Size: 3.6 KB (3636 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.3.72.6` - unknown; unknown

```console
$ docker pull clickhouse@sha256:51d4f69f3cd40b80376b91afc134bcc7678c5f3bfc377cefd8109017f2bdfd75
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **26.2 KB (26223 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:501a0e75a4854461c87ce46fa16afab970d2192dcda14e752326738a5077187a`

```dockerfile
```

-	Layers:
	-	`sha256:5f20f35b9162ccd2a2654d15eaddac251f4cf10bf1ee42f1989ffc78f00f4dfa`  
		Last Modified: Mon, 30 Nov 2026 19:50:46 GMT  
		Size: 26.2 KB (26223 bytes)  
		MIME: application/vnd.in-toto+json

### `clickhouse:26.3.72.6` - linux; arm64 variant v8

```console
$ docker pull clickhouse@sha256:4ab757fca425b4d6d9d60a99a9f2a5917c39bcd52bb6a73f309322820b51ccd4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **251.8 MB (251771764 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6312b6b741427cfb6808a772e1b7cd80aa14e7a66f46663df6bb9a9e5a4f579b`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Tue, 17 Nov 2026 09:19:59 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:19:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:19:59 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:20:01 GMT
ADD file:6bce4fdebb10a8b24e53d16e55018c30492d5ee28cb2fef5f2d3c884f6604f00 in / 
# Tue, 17 Nov 2026 09:20:01 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 19:48:33 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Mon, 30 Nov 2026 19:48:33 GMT
ARG apt_archive=http://archive.ubuntu.com
# Mon, 30 Nov 2026 19:48:33 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com
RUN sed -i "s|http://archive.ubuntu.com|${apt_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Mon, 30 Nov 2026 19:48:33 GMT
ARG REPO_CHANNEL=stable
# Mon, 30 Nov 2026 19:48:33 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Mon, 30 Nov 2026 19:48:33 GMT
ARG VERSION=26.3.72.6
# Mon, 30 Nov 2026 19:48:33 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Mon, 30 Nov 2026 19:49:06 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.72.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:49:06 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.72.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:49:07 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.72.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Mon, 30 Nov 2026 19:49:07 GMT
ENV LANG=en_US.UTF-8
# Mon, 30 Nov 2026 19:49:07 GMT
ENV TZ=UTC
# Mon, 30 Nov 2026 19:49:07 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.72.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Mon, 30 Nov 2026 19:49:07 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Mon, 30 Nov 2026 19:49:08 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Mon, 30 Nov 2026 19:49:08 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Mon, 30 Nov 2026 19:49:08 GMT
VOLUME [/var/lib/clickhouse]
# Mon, 30 Nov 2026 19:49:08 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Mon, 30 Nov 2026 19:49:08 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:f74d428f3a50d80794f319eb7946ab24cf864bf8f7b5ce874517630417932f0c`  
		Last Modified: Tue, 17 Nov 2026 10:29:10 GMT  
		Size: 28.0 MB (28001401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5448495de936725145b8927ec4c1076c05714b3bcc9f1ae21cc3d817974a106e`  
		Last Modified: Mon, 30 Nov 2026 19:49:29 GMT  
		Size: 7.5 MB (7532172 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b275a230e266cc47f631ab271c8902068177eb0352bea182d3bf01436fc7f854`  
		Last Modified: Mon, 30 Nov 2026 19:49:33 GMT  
		Size: 215.4 MB (215368143 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cca5a07f5efbec670248f818cf23d3b7f8f42fac67e7ef51e179eaea71efaac8`  
		Last Modified: Mon, 30 Nov 2026 19:49:29 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1900b28592e9199e0dcb5807d3c0639952e89515f6a195aa1efecf66de945721`  
		Last Modified: Mon, 30 Nov 2026 19:49:29 GMT  
		Size: 865.7 KB (865749 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:54b4b5b0e5e8a7df89da60184dd0b8ff94e66dc99168bfd64fc74cf17d14faf6`  
		Last Modified: Mon, 30 Nov 2026 19:49:30 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dc3fa7cef73937eae19fc123d33aeefbf702d565aea98b74594c46f3bc559c72`  
		Last Modified: Mon, 30 Nov 2026 19:49:30 GMT  
		Size: 361.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:915308399fc762a759b795bbeb95f08e4d79d0ed20d22c5e6d000b88c87d430b`  
		Last Modified: Mon, 30 Nov 2026 19:49:31 GMT  
		Size: 3.6 KB (3636 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.3.72.6` - unknown; unknown

```console
$ docker pull clickhouse@sha256:ef7383d6ba0f2b727bb4a64456f1d2cc0e855f39696e1cc76c3c5564a3565ec2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **26.4 KB (26412 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f53b6e87d769e13919997c82d2d72869048cb5bb918a39b226906c9b0ef8b718`

```dockerfile
```

-	Layers:
	-	`sha256:a235df11240d1c6f4255c16e446003d2e972dd4f48c30699fb745a6872e1a406`  
		Last Modified: Mon, 30 Nov 2026 19:49:29 GMT  
		Size: 26.4 KB (26412 bytes)  
		MIME: application/vnd.in-toto+json

## `clickhouse:26.3.72.6-jammy`

```console
$ docker pull clickhouse@sha256:cc1e57ad058c24a49d7c6c59371297f6a68450497c6d80847b53bcb2b11b2295
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `clickhouse:26.3.72.6-jammy` - linux; amd64

```console
$ docker pull clickhouse@sha256:76704e1799d77380cfac306f165c72b8c0d6499c2383b1fae705eaf280a6bf1d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **269.4 MB (269426518 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f00a451deddef3de3923a825fd59eea0fbfe7eb65be98352c5d185358df2996d`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Tue, 17 Nov 2026 09:18:24 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:18:24 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:18:24 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:18:27 GMT
ADD file:577abcbf057cdd5d520b6dbfa56d772c9fb1fa3dd63cb6db8942d63dfc9d902b in / 
# Tue, 17 Nov 2026 09:18:27 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 19:49:52 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Mon, 30 Nov 2026 19:49:52 GMT
ARG apt_archive=http://archive.ubuntu.com
# Mon, 30 Nov 2026 19:49:52 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com
RUN sed -i "s|http://archive.ubuntu.com|${apt_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Mon, 30 Nov 2026 19:49:52 GMT
ARG REPO_CHANNEL=stable
# Mon, 30 Nov 2026 19:49:52 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Mon, 30 Nov 2026 19:49:52 GMT
ARG VERSION=26.3.72.6
# Mon, 30 Nov 2026 19:49:52 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Mon, 30 Nov 2026 19:50:22 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.72.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:50:22 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.72.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:50:23 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.72.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Mon, 30 Nov 2026 19:50:23 GMT
ENV LANG=en_US.UTF-8
# Mon, 30 Nov 2026 19:50:23 GMT
ENV TZ=UTC
# Mon, 30 Nov 2026 19:50:23 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.72.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Mon, 30 Nov 2026 19:50:23 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Mon, 30 Nov 2026 19:50:23 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Mon, 30 Nov 2026 19:50:23 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Mon, 30 Nov 2026 19:50:23 GMT
VOLUME [/var/lib/clickhouse]
# Mon, 30 Nov 2026 19:50:23 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Mon, 30 Nov 2026 19:50:23 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:ba082564e6605eeb2e1abc91a762985d2e8afea393433de08e798c1eee36d028`  
		Last Modified: Tue, 17 Nov 2026 10:29:03 GMT  
		Size: 30.1 MB (30069815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:af5219826463dc0a4ce6eb408e047133b1b392a2251de97a8cf5a2c21b51f4bb`  
		Last Modified: Mon, 30 Nov 2026 19:50:47 GMT  
		Size: 7.5 MB (7549156 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7047afd6549d291ebc27ebd3d0b1d6eee6c8986c4e6c3a2a8eb41000945df536`  
		Last Modified: Mon, 30 Nov 2026 19:50:51 GMT  
		Size: 230.9 MB (230937498 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fad73d6f40baaf5221242bf56e73ec089826adc66a994ef4f85e31e9e0fbe78a`  
		Last Modified: Mon, 30 Nov 2026 19:50:46 GMT  
		Size: 187.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5707a6f908eceae0b025f608b5ae15d5343cfa1beba28c6551f51ed764a4232a`  
		Last Modified: Mon, 30 Nov 2026 19:50:46 GMT  
		Size: 865.7 KB (865748 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3b21928fa59de084294cb5405da897f855141bbbf22bd1e8ff025fbd193730c3`  
		Last Modified: Mon, 30 Nov 2026 19:50:48 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f392874730f25e956171045118606b544e31f932afa04a7285e68473c9ac5ee`  
		Last Modified: Mon, 30 Nov 2026 19:50:48 GMT  
		Size: 362.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8b27531cf6d6474010a4c751b8ad901031c825daf05c4572a9742a62477b1d7e`  
		Last Modified: Mon, 30 Nov 2026 19:50:48 GMT  
		Size: 3.6 KB (3636 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.3.72.6-jammy` - unknown; unknown

```console
$ docker pull clickhouse@sha256:51d4f69f3cd40b80376b91afc134bcc7678c5f3bfc377cefd8109017f2bdfd75
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **26.2 KB (26223 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:501a0e75a4854461c87ce46fa16afab970d2192dcda14e752326738a5077187a`

```dockerfile
```

-	Layers:
	-	`sha256:5f20f35b9162ccd2a2654d15eaddac251f4cf10bf1ee42f1989ffc78f00f4dfa`  
		Last Modified: Mon, 30 Nov 2026 19:50:46 GMT  
		Size: 26.2 KB (26223 bytes)  
		MIME: application/vnd.in-toto+json

### `clickhouse:26.3.72.6-jammy` - linux; arm64 variant v8

```console
$ docker pull clickhouse@sha256:4ab757fca425b4d6d9d60a99a9f2a5917c39bcd52bb6a73f309322820b51ccd4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **251.8 MB (251771764 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6312b6b741427cfb6808a772e1b7cd80aa14e7a66f46663df6bb9a9e5a4f579b`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Tue, 17 Nov 2026 09:19:59 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:19:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:19:59 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:20:01 GMT
ADD file:6bce4fdebb10a8b24e53d16e55018c30492d5ee28cb2fef5f2d3c884f6604f00 in / 
# Tue, 17 Nov 2026 09:20:01 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 19:48:33 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Mon, 30 Nov 2026 19:48:33 GMT
ARG apt_archive=http://archive.ubuntu.com
# Mon, 30 Nov 2026 19:48:33 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com
RUN sed -i "s|http://archive.ubuntu.com|${apt_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Mon, 30 Nov 2026 19:48:33 GMT
ARG REPO_CHANNEL=stable
# Mon, 30 Nov 2026 19:48:33 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Mon, 30 Nov 2026 19:48:33 GMT
ARG VERSION=26.3.72.6
# Mon, 30 Nov 2026 19:48:33 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Mon, 30 Nov 2026 19:49:06 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.72.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:49:06 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.72.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:49:07 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.72.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Mon, 30 Nov 2026 19:49:07 GMT
ENV LANG=en_US.UTF-8
# Mon, 30 Nov 2026 19:49:07 GMT
ENV TZ=UTC
# Mon, 30 Nov 2026 19:49:07 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.72.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Mon, 30 Nov 2026 19:49:07 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Mon, 30 Nov 2026 19:49:08 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Mon, 30 Nov 2026 19:49:08 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Mon, 30 Nov 2026 19:49:08 GMT
VOLUME [/var/lib/clickhouse]
# Mon, 30 Nov 2026 19:49:08 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Mon, 30 Nov 2026 19:49:08 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:f74d428f3a50d80794f319eb7946ab24cf864bf8f7b5ce874517630417932f0c`  
		Last Modified: Tue, 17 Nov 2026 10:29:10 GMT  
		Size: 28.0 MB (28001401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5448495de936725145b8927ec4c1076c05714b3bcc9f1ae21cc3d817974a106e`  
		Last Modified: Mon, 30 Nov 2026 19:49:29 GMT  
		Size: 7.5 MB (7532172 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b275a230e266cc47f631ab271c8902068177eb0352bea182d3bf01436fc7f854`  
		Last Modified: Mon, 30 Nov 2026 19:49:33 GMT  
		Size: 215.4 MB (215368143 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cca5a07f5efbec670248f818cf23d3b7f8f42fac67e7ef51e179eaea71efaac8`  
		Last Modified: Mon, 30 Nov 2026 19:49:29 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1900b28592e9199e0dcb5807d3c0639952e89515f6a195aa1efecf66de945721`  
		Last Modified: Mon, 30 Nov 2026 19:49:29 GMT  
		Size: 865.7 KB (865749 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:54b4b5b0e5e8a7df89da60184dd0b8ff94e66dc99168bfd64fc74cf17d14faf6`  
		Last Modified: Mon, 30 Nov 2026 19:49:30 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dc3fa7cef73937eae19fc123d33aeefbf702d565aea98b74594c46f3bc559c72`  
		Last Modified: Mon, 30 Nov 2026 19:49:30 GMT  
		Size: 361.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:915308399fc762a759b795bbeb95f08e4d79d0ed20d22c5e6d000b88c87d430b`  
		Last Modified: Mon, 30 Nov 2026 19:49:31 GMT  
		Size: 3.6 KB (3636 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.3.72.6-jammy` - unknown; unknown

```console
$ docker pull clickhouse@sha256:ef7383d6ba0f2b727bb4a64456f1d2cc0e855f39696e1cc76c3c5564a3565ec2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **26.4 KB (26412 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f53b6e87d769e13919997c82d2d72869048cb5bb918a39b226906c9b0ef8b718`

```dockerfile
```

-	Layers:
	-	`sha256:a235df11240d1c6f4255c16e446003d2e972dd4f48c30699fb745a6872e1a406`  
		Last Modified: Mon, 30 Nov 2026 19:49:29 GMT  
		Size: 26.4 KB (26412 bytes)  
		MIME: application/vnd.in-toto+json

## `clickhouse:26.8`

```console
$ docker pull clickhouse@sha256:09e3201a88fb817781d35881d194f7b84dd7fb209db7d273f62f74468a690eaf
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `clickhouse:26.8` - linux; amd64

```console
$ docker pull clickhouse@sha256:6eebe52005e8c3600cd48666af30bc1706136b5fc565d89700f0649008f2e9a7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **280.9 MB (280863811 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e1b6394f90ee896b5ec157c5fd258937b5375de788b15fe1f595a8ea6adfde68`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Tue, 17 Nov 2026 09:18:24 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:18:24 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:18:24 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:18:27 GMT
ADD file:577abcbf057cdd5d520b6dbfa56d772c9fb1fa3dd63cb6db8942d63dfc9d902b in / 
# Tue, 17 Nov 2026 09:18:27 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 19:49:50 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Mon, 30 Nov 2026 19:49:50 GMT
ARG apt_archive=http://archive.ubuntu.com
# Mon, 30 Nov 2026 19:49:50 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Mon, 30 Nov 2026 19:49:50 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Mon, 30 Nov 2026 19:49:50 GMT
ARG REPO_CHANNEL=stable
# Mon, 30 Nov 2026 19:49:50 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Mon, 30 Nov 2026 19:49:50 GMT
ARG VERSION=26.8.48.11
# Mon, 30 Nov 2026 19:49:50 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Mon, 30 Nov 2026 19:50:16 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.48.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:50:16 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.48.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:50:17 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.48.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Mon, 30 Nov 2026 19:50:17 GMT
ENV LANG=en_US.UTF-8
# Mon, 30 Nov 2026 19:50:17 GMT
ENV TZ=UTC
# Mon, 30 Nov 2026 19:50:17 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.48.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Mon, 30 Nov 2026 19:50:17 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Mon, 30 Nov 2026 19:50:17 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Mon, 30 Nov 2026 19:50:17 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Mon, 30 Nov 2026 19:50:17 GMT
VOLUME [/var/lib/clickhouse]
# Mon, 30 Nov 2026 19:50:17 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Mon, 30 Nov 2026 19:50:17 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:ba082564e6605eeb2e1abc91a762985d2e8afea393433de08e798c1eee36d028`  
		Last Modified: Tue, 17 Nov 2026 10:29:03 GMT  
		Size: 30.1 MB (30069815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7b5228289139b340ac69973121e96f2b906edeaf6d83fffd8143f140ad38b9a8`  
		Last Modified: Mon, 30 Nov 2026 19:50:43 GMT  
		Size: 7.5 MB (7549144 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d3b07734012363f62bb505b8fd2300528744eab1abb85e248d17467c93d62572`  
		Last Modified: Mon, 30 Nov 2026 19:50:48 GMT  
		Size: 242.4 MB (242374804 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a90cdee0348c66026cf8af02d8970f38e1a4f2156b67c65cfbd53369374e4f67`  
		Last Modified: Mon, 30 Nov 2026 19:50:43 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e32bd497fe6cfa71f6abe09b1ef3ab4013db3954b3337ca485531c92197c0e55`  
		Last Modified: Mon, 30 Nov 2026 19:50:43 GMT  
		Size: 865.7 KB (865747 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a009de01a900a0fd6cd30b286830d6056000060eab8a949fe5b5adc3c5850da4`  
		Last Modified: Mon, 30 Nov 2026 19:50:44 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:337c891a3898eb63e581525d0e491d050166b28649cb894b3c87fa3173c3d79b`  
		Last Modified: Mon, 30 Nov 2026 19:50:44 GMT  
		Size: 361.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:97e3dc4f51420f0505857680a824637b7c10175d82e19ce3864d212e75200b3e`  
		Last Modified: Mon, 30 Nov 2026 19:50:44 GMT  
		Size: 3.6 KB (3638 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.8` - unknown; unknown

```console
$ docker pull clickhouse@sha256:bcc82a18d3628f4df47cc5edc99e2816a5f4de7f06702db6ac2263305929e394
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.4 KB (27366 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3a6d533f5dfa2880586ca38c111f68e28bd30bb4c4d4aa9a2e17e055edcf88b8`

```dockerfile
```

-	Layers:
	-	`sha256:d80e7307d8ec86fc1bce694dff81951f103ca3a68e9e5b476b0b4fc705ebb863`  
		Last Modified: Mon, 30 Nov 2026 19:50:42 GMT  
		Size: 27.4 KB (27366 bytes)  
		MIME: application/vnd.in-toto+json

### `clickhouse:26.8` - linux; arm64 variant v8

```console
$ docker pull clickhouse@sha256:2e4b3601f027c56c1c83d444aef5ea4178e27f94bd136f8ec48521190275d1e6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **263.3 MB (263346073 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e1fefc8df3cdef07cfe574ec5273874048b01207eb9f74fb7253233b86d0a953`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Tue, 17 Nov 2026 09:19:59 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:19:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:19:59 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:20:01 GMT
ADD file:6bce4fdebb10a8b24e53d16e55018c30492d5ee28cb2fef5f2d3c884f6604f00 in / 
# Tue, 17 Nov 2026 09:20:01 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 19:48:29 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Mon, 30 Nov 2026 19:48:29 GMT
ARG apt_archive=http://archive.ubuntu.com
# Mon, 30 Nov 2026 19:48:29 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Mon, 30 Nov 2026 19:48:29 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Mon, 30 Nov 2026 19:48:29 GMT
ARG REPO_CHANNEL=stable
# Mon, 30 Nov 2026 19:48:29 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Mon, 30 Nov 2026 19:48:29 GMT
ARG VERSION=26.8.48.11
# Mon, 30 Nov 2026 19:48:29 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Mon, 30 Nov 2026 19:49:04 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.48.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:49:04 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.48.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:49:06 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.48.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Mon, 30 Nov 2026 19:49:06 GMT
ENV LANG=en_US.UTF-8
# Mon, 30 Nov 2026 19:49:06 GMT
ENV TZ=UTC
# Mon, 30 Nov 2026 19:49:06 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.48.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Mon, 30 Nov 2026 19:49:06 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Mon, 30 Nov 2026 19:49:06 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Mon, 30 Nov 2026 19:49:06 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Mon, 30 Nov 2026 19:49:06 GMT
VOLUME [/var/lib/clickhouse]
# Mon, 30 Nov 2026 19:49:06 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Mon, 30 Nov 2026 19:49:06 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:f74d428f3a50d80794f319eb7946ab24cf864bf8f7b5ce874517630417932f0c`  
		Last Modified: Tue, 17 Nov 2026 10:29:10 GMT  
		Size: 28.0 MB (28001401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:30eb2dea65b194162432767c3edde6223e4ba82ff886757cb27e0081a93398f5`  
		Last Modified: Mon, 30 Nov 2026 19:49:28 GMT  
		Size: 7.5 MB (7532231 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:548aa8c6a36c48c766a9897c7486611f352e9dc1d34bc206a387643adb5fe149`  
		Last Modified: Mon, 30 Nov 2026 19:49:32 GMT  
		Size: 226.9 MB (226942388 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:71f5ed485a1a565ddf3f708b1db20d9206fc847c93999f6f0975c66dd3f896b3`  
		Last Modified: Mon, 30 Nov 2026 19:49:27 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:568e64f13986182ec0e51500725898e910325915bce4d08ac07e2aee9336bb2b`  
		Last Modified: Mon, 30 Nov 2026 19:49:28 GMT  
		Size: 865.8 KB (865752 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a44cd0d5c0f3261f360030ceb16391e4089ef0f75abea7c93e9b94cd435fe33b`  
		Last Modified: Mon, 30 Nov 2026 19:49:29 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c519c30b0786d2916829d189f009ebbbadafdee03094a91c50523929725bee92`  
		Last Modified: Mon, 30 Nov 2026 19:49:29 GMT  
		Size: 361.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8ebba3e4e2a679574832de3d5445296228934b19e72fb35dd4180381a2c33ee8`  
		Last Modified: Mon, 30 Nov 2026 19:49:29 GMT  
		Size: 3.6 KB (3638 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.8` - unknown; unknown

```console
$ docker pull clickhouse@sha256:c4d23c1360d41811de4e042f74547635a8786b0bf8f09f2c3ece75cab5bc2a27
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.6 KB (27578 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e79066b67d9088db5b42848d313292187060cdd2fa77181f43d4f8d8329abae4`

```dockerfile
```

-	Layers:
	-	`sha256:62544e8630b85d9f8bd5d4cd41e44966af783b98865c954a82ce8d33b47d3d05`  
		Last Modified: Mon, 30 Nov 2026 19:49:28 GMT  
		Size: 27.6 KB (27578 bytes)  
		MIME: application/vnd.in-toto+json

## `clickhouse:26.8-jammy`

```console
$ docker pull clickhouse@sha256:09e3201a88fb817781d35881d194f7b84dd7fb209db7d273f62f74468a690eaf
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `clickhouse:26.8-jammy` - linux; amd64

```console
$ docker pull clickhouse@sha256:6eebe52005e8c3600cd48666af30bc1706136b5fc565d89700f0649008f2e9a7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **280.9 MB (280863811 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e1b6394f90ee896b5ec157c5fd258937b5375de788b15fe1f595a8ea6adfde68`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Tue, 17 Nov 2026 09:18:24 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:18:24 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:18:24 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:18:27 GMT
ADD file:577abcbf057cdd5d520b6dbfa56d772c9fb1fa3dd63cb6db8942d63dfc9d902b in / 
# Tue, 17 Nov 2026 09:18:27 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 19:49:50 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Mon, 30 Nov 2026 19:49:50 GMT
ARG apt_archive=http://archive.ubuntu.com
# Mon, 30 Nov 2026 19:49:50 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Mon, 30 Nov 2026 19:49:50 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Mon, 30 Nov 2026 19:49:50 GMT
ARG REPO_CHANNEL=stable
# Mon, 30 Nov 2026 19:49:50 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Mon, 30 Nov 2026 19:49:50 GMT
ARG VERSION=26.8.48.11
# Mon, 30 Nov 2026 19:49:50 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Mon, 30 Nov 2026 19:50:16 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.48.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:50:16 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.48.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:50:17 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.48.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Mon, 30 Nov 2026 19:50:17 GMT
ENV LANG=en_US.UTF-8
# Mon, 30 Nov 2026 19:50:17 GMT
ENV TZ=UTC
# Mon, 30 Nov 2026 19:50:17 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.48.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Mon, 30 Nov 2026 19:50:17 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Mon, 30 Nov 2026 19:50:17 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Mon, 30 Nov 2026 19:50:17 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Mon, 30 Nov 2026 19:50:17 GMT
VOLUME [/var/lib/clickhouse]
# Mon, 30 Nov 2026 19:50:17 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Mon, 30 Nov 2026 19:50:17 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:ba082564e6605eeb2e1abc91a762985d2e8afea393433de08e798c1eee36d028`  
		Last Modified: Tue, 17 Nov 2026 10:29:03 GMT  
		Size: 30.1 MB (30069815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7b5228289139b340ac69973121e96f2b906edeaf6d83fffd8143f140ad38b9a8`  
		Last Modified: Mon, 30 Nov 2026 19:50:43 GMT  
		Size: 7.5 MB (7549144 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d3b07734012363f62bb505b8fd2300528744eab1abb85e248d17467c93d62572`  
		Last Modified: Mon, 30 Nov 2026 19:50:48 GMT  
		Size: 242.4 MB (242374804 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a90cdee0348c66026cf8af02d8970f38e1a4f2156b67c65cfbd53369374e4f67`  
		Last Modified: Mon, 30 Nov 2026 19:50:43 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e32bd497fe6cfa71f6abe09b1ef3ab4013db3954b3337ca485531c92197c0e55`  
		Last Modified: Mon, 30 Nov 2026 19:50:43 GMT  
		Size: 865.7 KB (865747 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a009de01a900a0fd6cd30b286830d6056000060eab8a949fe5b5adc3c5850da4`  
		Last Modified: Mon, 30 Nov 2026 19:50:44 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:337c891a3898eb63e581525d0e491d050166b28649cb894b3c87fa3173c3d79b`  
		Last Modified: Mon, 30 Nov 2026 19:50:44 GMT  
		Size: 361.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:97e3dc4f51420f0505857680a824637b7c10175d82e19ce3864d212e75200b3e`  
		Last Modified: Mon, 30 Nov 2026 19:50:44 GMT  
		Size: 3.6 KB (3638 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.8-jammy` - unknown; unknown

```console
$ docker pull clickhouse@sha256:bcc82a18d3628f4df47cc5edc99e2816a5f4de7f06702db6ac2263305929e394
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.4 KB (27366 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3a6d533f5dfa2880586ca38c111f68e28bd30bb4c4d4aa9a2e17e055edcf88b8`

```dockerfile
```

-	Layers:
	-	`sha256:d80e7307d8ec86fc1bce694dff81951f103ca3a68e9e5b476b0b4fc705ebb863`  
		Last Modified: Mon, 30 Nov 2026 19:50:42 GMT  
		Size: 27.4 KB (27366 bytes)  
		MIME: application/vnd.in-toto+json

### `clickhouse:26.8-jammy` - linux; arm64 variant v8

```console
$ docker pull clickhouse@sha256:2e4b3601f027c56c1c83d444aef5ea4178e27f94bd136f8ec48521190275d1e6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **263.3 MB (263346073 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e1fefc8df3cdef07cfe574ec5273874048b01207eb9f74fb7253233b86d0a953`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Tue, 17 Nov 2026 09:19:59 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:19:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:19:59 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:20:01 GMT
ADD file:6bce4fdebb10a8b24e53d16e55018c30492d5ee28cb2fef5f2d3c884f6604f00 in / 
# Tue, 17 Nov 2026 09:20:01 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 19:48:29 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Mon, 30 Nov 2026 19:48:29 GMT
ARG apt_archive=http://archive.ubuntu.com
# Mon, 30 Nov 2026 19:48:29 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Mon, 30 Nov 2026 19:48:29 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Mon, 30 Nov 2026 19:48:29 GMT
ARG REPO_CHANNEL=stable
# Mon, 30 Nov 2026 19:48:29 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Mon, 30 Nov 2026 19:48:29 GMT
ARG VERSION=26.8.48.11
# Mon, 30 Nov 2026 19:48:29 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Mon, 30 Nov 2026 19:49:04 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.48.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:49:04 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.48.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:49:06 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.48.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Mon, 30 Nov 2026 19:49:06 GMT
ENV LANG=en_US.UTF-8
# Mon, 30 Nov 2026 19:49:06 GMT
ENV TZ=UTC
# Mon, 30 Nov 2026 19:49:06 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.48.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Mon, 30 Nov 2026 19:49:06 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Mon, 30 Nov 2026 19:49:06 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Mon, 30 Nov 2026 19:49:06 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Mon, 30 Nov 2026 19:49:06 GMT
VOLUME [/var/lib/clickhouse]
# Mon, 30 Nov 2026 19:49:06 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Mon, 30 Nov 2026 19:49:06 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:f74d428f3a50d80794f319eb7946ab24cf864bf8f7b5ce874517630417932f0c`  
		Last Modified: Tue, 17 Nov 2026 10:29:10 GMT  
		Size: 28.0 MB (28001401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:30eb2dea65b194162432767c3edde6223e4ba82ff886757cb27e0081a93398f5`  
		Last Modified: Mon, 30 Nov 2026 19:49:28 GMT  
		Size: 7.5 MB (7532231 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:548aa8c6a36c48c766a9897c7486611f352e9dc1d34bc206a387643adb5fe149`  
		Last Modified: Mon, 30 Nov 2026 19:49:32 GMT  
		Size: 226.9 MB (226942388 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:71f5ed485a1a565ddf3f708b1db20d9206fc847c93999f6f0975c66dd3f896b3`  
		Last Modified: Mon, 30 Nov 2026 19:49:27 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:568e64f13986182ec0e51500725898e910325915bce4d08ac07e2aee9336bb2b`  
		Last Modified: Mon, 30 Nov 2026 19:49:28 GMT  
		Size: 865.8 KB (865752 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a44cd0d5c0f3261f360030ceb16391e4089ef0f75abea7c93e9b94cd435fe33b`  
		Last Modified: Mon, 30 Nov 2026 19:49:29 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c519c30b0786d2916829d189f009ebbbadafdee03094a91c50523929725bee92`  
		Last Modified: Mon, 30 Nov 2026 19:49:29 GMT  
		Size: 361.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8ebba3e4e2a679574832de3d5445296228934b19e72fb35dd4180381a2c33ee8`  
		Last Modified: Mon, 30 Nov 2026 19:49:29 GMT  
		Size: 3.6 KB (3638 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.8-jammy` - unknown; unknown

```console
$ docker pull clickhouse@sha256:c4d23c1360d41811de4e042f74547635a8786b0bf8f09f2c3ece75cab5bc2a27
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.6 KB (27578 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e79066b67d9088db5b42848d313292187060cdd2fa77181f43d4f8d8329abae4`

```dockerfile
```

-	Layers:
	-	`sha256:62544e8630b85d9f8bd5d4cd41e44966af783b98865c954a82ce8d33b47d3d05`  
		Last Modified: Mon, 30 Nov 2026 19:49:28 GMT  
		Size: 27.6 KB (27578 bytes)  
		MIME: application/vnd.in-toto+json

## `clickhouse:26.8.48`

```console
$ docker pull clickhouse@sha256:09e3201a88fb817781d35881d194f7b84dd7fb209db7d273f62f74468a690eaf
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `clickhouse:26.8.48` - linux; amd64

```console
$ docker pull clickhouse@sha256:6eebe52005e8c3600cd48666af30bc1706136b5fc565d89700f0649008f2e9a7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **280.9 MB (280863811 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e1b6394f90ee896b5ec157c5fd258937b5375de788b15fe1f595a8ea6adfde68`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Tue, 17 Nov 2026 09:18:24 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:18:24 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:18:24 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:18:27 GMT
ADD file:577abcbf057cdd5d520b6dbfa56d772c9fb1fa3dd63cb6db8942d63dfc9d902b in / 
# Tue, 17 Nov 2026 09:18:27 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 19:49:50 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Mon, 30 Nov 2026 19:49:50 GMT
ARG apt_archive=http://archive.ubuntu.com
# Mon, 30 Nov 2026 19:49:50 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Mon, 30 Nov 2026 19:49:50 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Mon, 30 Nov 2026 19:49:50 GMT
ARG REPO_CHANNEL=stable
# Mon, 30 Nov 2026 19:49:50 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Mon, 30 Nov 2026 19:49:50 GMT
ARG VERSION=26.8.48.11
# Mon, 30 Nov 2026 19:49:50 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Mon, 30 Nov 2026 19:50:16 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.48.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:50:16 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.48.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:50:17 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.48.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Mon, 30 Nov 2026 19:50:17 GMT
ENV LANG=en_US.UTF-8
# Mon, 30 Nov 2026 19:50:17 GMT
ENV TZ=UTC
# Mon, 30 Nov 2026 19:50:17 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.48.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Mon, 30 Nov 2026 19:50:17 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Mon, 30 Nov 2026 19:50:17 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Mon, 30 Nov 2026 19:50:17 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Mon, 30 Nov 2026 19:50:17 GMT
VOLUME [/var/lib/clickhouse]
# Mon, 30 Nov 2026 19:50:17 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Mon, 30 Nov 2026 19:50:17 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:ba082564e6605eeb2e1abc91a762985d2e8afea393433de08e798c1eee36d028`  
		Last Modified: Tue, 17 Nov 2026 10:29:03 GMT  
		Size: 30.1 MB (30069815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7b5228289139b340ac69973121e96f2b906edeaf6d83fffd8143f140ad38b9a8`  
		Last Modified: Mon, 30 Nov 2026 19:50:43 GMT  
		Size: 7.5 MB (7549144 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d3b07734012363f62bb505b8fd2300528744eab1abb85e248d17467c93d62572`  
		Last Modified: Mon, 30 Nov 2026 19:50:48 GMT  
		Size: 242.4 MB (242374804 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a90cdee0348c66026cf8af02d8970f38e1a4f2156b67c65cfbd53369374e4f67`  
		Last Modified: Mon, 30 Nov 2026 19:50:43 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e32bd497fe6cfa71f6abe09b1ef3ab4013db3954b3337ca485531c92197c0e55`  
		Last Modified: Mon, 30 Nov 2026 19:50:43 GMT  
		Size: 865.7 KB (865747 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a009de01a900a0fd6cd30b286830d6056000060eab8a949fe5b5adc3c5850da4`  
		Last Modified: Mon, 30 Nov 2026 19:50:44 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:337c891a3898eb63e581525d0e491d050166b28649cb894b3c87fa3173c3d79b`  
		Last Modified: Mon, 30 Nov 2026 19:50:44 GMT  
		Size: 361.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:97e3dc4f51420f0505857680a824637b7c10175d82e19ce3864d212e75200b3e`  
		Last Modified: Mon, 30 Nov 2026 19:50:44 GMT  
		Size: 3.6 KB (3638 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.8.48` - unknown; unknown

```console
$ docker pull clickhouse@sha256:bcc82a18d3628f4df47cc5edc99e2816a5f4de7f06702db6ac2263305929e394
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.4 KB (27366 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3a6d533f5dfa2880586ca38c111f68e28bd30bb4c4d4aa9a2e17e055edcf88b8`

```dockerfile
```

-	Layers:
	-	`sha256:d80e7307d8ec86fc1bce694dff81951f103ca3a68e9e5b476b0b4fc705ebb863`  
		Last Modified: Mon, 30 Nov 2026 19:50:42 GMT  
		Size: 27.4 KB (27366 bytes)  
		MIME: application/vnd.in-toto+json

### `clickhouse:26.8.48` - linux; arm64 variant v8

```console
$ docker pull clickhouse@sha256:2e4b3601f027c56c1c83d444aef5ea4178e27f94bd136f8ec48521190275d1e6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **263.3 MB (263346073 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e1fefc8df3cdef07cfe574ec5273874048b01207eb9f74fb7253233b86d0a953`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Tue, 17 Nov 2026 09:19:59 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:19:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:19:59 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:20:01 GMT
ADD file:6bce4fdebb10a8b24e53d16e55018c30492d5ee28cb2fef5f2d3c884f6604f00 in / 
# Tue, 17 Nov 2026 09:20:01 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 19:48:29 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Mon, 30 Nov 2026 19:48:29 GMT
ARG apt_archive=http://archive.ubuntu.com
# Mon, 30 Nov 2026 19:48:29 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Mon, 30 Nov 2026 19:48:29 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Mon, 30 Nov 2026 19:48:29 GMT
ARG REPO_CHANNEL=stable
# Mon, 30 Nov 2026 19:48:29 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Mon, 30 Nov 2026 19:48:29 GMT
ARG VERSION=26.8.48.11
# Mon, 30 Nov 2026 19:48:29 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Mon, 30 Nov 2026 19:49:04 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.48.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:49:04 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.48.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:49:06 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.48.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Mon, 30 Nov 2026 19:49:06 GMT
ENV LANG=en_US.UTF-8
# Mon, 30 Nov 2026 19:49:06 GMT
ENV TZ=UTC
# Mon, 30 Nov 2026 19:49:06 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.48.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Mon, 30 Nov 2026 19:49:06 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Mon, 30 Nov 2026 19:49:06 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Mon, 30 Nov 2026 19:49:06 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Mon, 30 Nov 2026 19:49:06 GMT
VOLUME [/var/lib/clickhouse]
# Mon, 30 Nov 2026 19:49:06 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Mon, 30 Nov 2026 19:49:06 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:f74d428f3a50d80794f319eb7946ab24cf864bf8f7b5ce874517630417932f0c`  
		Last Modified: Tue, 17 Nov 2026 10:29:10 GMT  
		Size: 28.0 MB (28001401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:30eb2dea65b194162432767c3edde6223e4ba82ff886757cb27e0081a93398f5`  
		Last Modified: Mon, 30 Nov 2026 19:49:28 GMT  
		Size: 7.5 MB (7532231 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:548aa8c6a36c48c766a9897c7486611f352e9dc1d34bc206a387643adb5fe149`  
		Last Modified: Mon, 30 Nov 2026 19:49:32 GMT  
		Size: 226.9 MB (226942388 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:71f5ed485a1a565ddf3f708b1db20d9206fc847c93999f6f0975c66dd3f896b3`  
		Last Modified: Mon, 30 Nov 2026 19:49:27 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:568e64f13986182ec0e51500725898e910325915bce4d08ac07e2aee9336bb2b`  
		Last Modified: Mon, 30 Nov 2026 19:49:28 GMT  
		Size: 865.8 KB (865752 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a44cd0d5c0f3261f360030ceb16391e4089ef0f75abea7c93e9b94cd435fe33b`  
		Last Modified: Mon, 30 Nov 2026 19:49:29 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c519c30b0786d2916829d189f009ebbbadafdee03094a91c50523929725bee92`  
		Last Modified: Mon, 30 Nov 2026 19:49:29 GMT  
		Size: 361.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8ebba3e4e2a679574832de3d5445296228934b19e72fb35dd4180381a2c33ee8`  
		Last Modified: Mon, 30 Nov 2026 19:49:29 GMT  
		Size: 3.6 KB (3638 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.8.48` - unknown; unknown

```console
$ docker pull clickhouse@sha256:c4d23c1360d41811de4e042f74547635a8786b0bf8f09f2c3ece75cab5bc2a27
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.6 KB (27578 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e79066b67d9088db5b42848d313292187060cdd2fa77181f43d4f8d8329abae4`

```dockerfile
```

-	Layers:
	-	`sha256:62544e8630b85d9f8bd5d4cd41e44966af783b98865c954a82ce8d33b47d3d05`  
		Last Modified: Mon, 30 Nov 2026 19:49:28 GMT  
		Size: 27.6 KB (27578 bytes)  
		MIME: application/vnd.in-toto+json

## `clickhouse:26.8.48-jammy`

```console
$ docker pull clickhouse@sha256:09e3201a88fb817781d35881d194f7b84dd7fb209db7d273f62f74468a690eaf
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `clickhouse:26.8.48-jammy` - linux; amd64

```console
$ docker pull clickhouse@sha256:6eebe52005e8c3600cd48666af30bc1706136b5fc565d89700f0649008f2e9a7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **280.9 MB (280863811 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e1b6394f90ee896b5ec157c5fd258937b5375de788b15fe1f595a8ea6adfde68`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Tue, 17 Nov 2026 09:18:24 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:18:24 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:18:24 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:18:27 GMT
ADD file:577abcbf057cdd5d520b6dbfa56d772c9fb1fa3dd63cb6db8942d63dfc9d902b in / 
# Tue, 17 Nov 2026 09:18:27 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 19:49:50 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Mon, 30 Nov 2026 19:49:50 GMT
ARG apt_archive=http://archive.ubuntu.com
# Mon, 30 Nov 2026 19:49:50 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Mon, 30 Nov 2026 19:49:50 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Mon, 30 Nov 2026 19:49:50 GMT
ARG REPO_CHANNEL=stable
# Mon, 30 Nov 2026 19:49:50 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Mon, 30 Nov 2026 19:49:50 GMT
ARG VERSION=26.8.48.11
# Mon, 30 Nov 2026 19:49:50 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Mon, 30 Nov 2026 19:50:16 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.48.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:50:16 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.48.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:50:17 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.48.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Mon, 30 Nov 2026 19:50:17 GMT
ENV LANG=en_US.UTF-8
# Mon, 30 Nov 2026 19:50:17 GMT
ENV TZ=UTC
# Mon, 30 Nov 2026 19:50:17 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.48.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Mon, 30 Nov 2026 19:50:17 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Mon, 30 Nov 2026 19:50:17 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Mon, 30 Nov 2026 19:50:17 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Mon, 30 Nov 2026 19:50:17 GMT
VOLUME [/var/lib/clickhouse]
# Mon, 30 Nov 2026 19:50:17 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Mon, 30 Nov 2026 19:50:17 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:ba082564e6605eeb2e1abc91a762985d2e8afea393433de08e798c1eee36d028`  
		Last Modified: Tue, 17 Nov 2026 10:29:03 GMT  
		Size: 30.1 MB (30069815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7b5228289139b340ac69973121e96f2b906edeaf6d83fffd8143f140ad38b9a8`  
		Last Modified: Mon, 30 Nov 2026 19:50:43 GMT  
		Size: 7.5 MB (7549144 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d3b07734012363f62bb505b8fd2300528744eab1abb85e248d17467c93d62572`  
		Last Modified: Mon, 30 Nov 2026 19:50:48 GMT  
		Size: 242.4 MB (242374804 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a90cdee0348c66026cf8af02d8970f38e1a4f2156b67c65cfbd53369374e4f67`  
		Last Modified: Mon, 30 Nov 2026 19:50:43 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e32bd497fe6cfa71f6abe09b1ef3ab4013db3954b3337ca485531c92197c0e55`  
		Last Modified: Mon, 30 Nov 2026 19:50:43 GMT  
		Size: 865.7 KB (865747 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a009de01a900a0fd6cd30b286830d6056000060eab8a949fe5b5adc3c5850da4`  
		Last Modified: Mon, 30 Nov 2026 19:50:44 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:337c891a3898eb63e581525d0e491d050166b28649cb894b3c87fa3173c3d79b`  
		Last Modified: Mon, 30 Nov 2026 19:50:44 GMT  
		Size: 361.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:97e3dc4f51420f0505857680a824637b7c10175d82e19ce3864d212e75200b3e`  
		Last Modified: Mon, 30 Nov 2026 19:50:44 GMT  
		Size: 3.6 KB (3638 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.8.48-jammy` - unknown; unknown

```console
$ docker pull clickhouse@sha256:bcc82a18d3628f4df47cc5edc99e2816a5f4de7f06702db6ac2263305929e394
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.4 KB (27366 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3a6d533f5dfa2880586ca38c111f68e28bd30bb4c4d4aa9a2e17e055edcf88b8`

```dockerfile
```

-	Layers:
	-	`sha256:d80e7307d8ec86fc1bce694dff81951f103ca3a68e9e5b476b0b4fc705ebb863`  
		Last Modified: Mon, 30 Nov 2026 19:50:42 GMT  
		Size: 27.4 KB (27366 bytes)  
		MIME: application/vnd.in-toto+json

### `clickhouse:26.8.48-jammy` - linux; arm64 variant v8

```console
$ docker pull clickhouse@sha256:2e4b3601f027c56c1c83d444aef5ea4178e27f94bd136f8ec48521190275d1e6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **263.3 MB (263346073 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e1fefc8df3cdef07cfe574ec5273874048b01207eb9f74fb7253233b86d0a953`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Tue, 17 Nov 2026 09:19:59 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:19:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:19:59 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:20:01 GMT
ADD file:6bce4fdebb10a8b24e53d16e55018c30492d5ee28cb2fef5f2d3c884f6604f00 in / 
# Tue, 17 Nov 2026 09:20:01 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 19:48:29 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Mon, 30 Nov 2026 19:48:29 GMT
ARG apt_archive=http://archive.ubuntu.com
# Mon, 30 Nov 2026 19:48:29 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Mon, 30 Nov 2026 19:48:29 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Mon, 30 Nov 2026 19:48:29 GMT
ARG REPO_CHANNEL=stable
# Mon, 30 Nov 2026 19:48:29 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Mon, 30 Nov 2026 19:48:29 GMT
ARG VERSION=26.8.48.11
# Mon, 30 Nov 2026 19:48:29 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Mon, 30 Nov 2026 19:49:04 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.48.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:49:04 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.48.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:49:06 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.48.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Mon, 30 Nov 2026 19:49:06 GMT
ENV LANG=en_US.UTF-8
# Mon, 30 Nov 2026 19:49:06 GMT
ENV TZ=UTC
# Mon, 30 Nov 2026 19:49:06 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.48.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Mon, 30 Nov 2026 19:49:06 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Mon, 30 Nov 2026 19:49:06 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Mon, 30 Nov 2026 19:49:06 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Mon, 30 Nov 2026 19:49:06 GMT
VOLUME [/var/lib/clickhouse]
# Mon, 30 Nov 2026 19:49:06 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Mon, 30 Nov 2026 19:49:06 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:f74d428f3a50d80794f319eb7946ab24cf864bf8f7b5ce874517630417932f0c`  
		Last Modified: Tue, 17 Nov 2026 10:29:10 GMT  
		Size: 28.0 MB (28001401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:30eb2dea65b194162432767c3edde6223e4ba82ff886757cb27e0081a93398f5`  
		Last Modified: Mon, 30 Nov 2026 19:49:28 GMT  
		Size: 7.5 MB (7532231 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:548aa8c6a36c48c766a9897c7486611f352e9dc1d34bc206a387643adb5fe149`  
		Last Modified: Mon, 30 Nov 2026 19:49:32 GMT  
		Size: 226.9 MB (226942388 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:71f5ed485a1a565ddf3f708b1db20d9206fc847c93999f6f0975c66dd3f896b3`  
		Last Modified: Mon, 30 Nov 2026 19:49:27 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:568e64f13986182ec0e51500725898e910325915bce4d08ac07e2aee9336bb2b`  
		Last Modified: Mon, 30 Nov 2026 19:49:28 GMT  
		Size: 865.8 KB (865752 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a44cd0d5c0f3261f360030ceb16391e4089ef0f75abea7c93e9b94cd435fe33b`  
		Last Modified: Mon, 30 Nov 2026 19:49:29 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c519c30b0786d2916829d189f009ebbbadafdee03094a91c50523929725bee92`  
		Last Modified: Mon, 30 Nov 2026 19:49:29 GMT  
		Size: 361.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8ebba3e4e2a679574832de3d5445296228934b19e72fb35dd4180381a2c33ee8`  
		Last Modified: Mon, 30 Nov 2026 19:49:29 GMT  
		Size: 3.6 KB (3638 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.8.48-jammy` - unknown; unknown

```console
$ docker pull clickhouse@sha256:c4d23c1360d41811de4e042f74547635a8786b0bf8f09f2c3ece75cab5bc2a27
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.6 KB (27578 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e79066b67d9088db5b42848d313292187060cdd2fa77181f43d4f8d8329abae4`

```dockerfile
```

-	Layers:
	-	`sha256:62544e8630b85d9f8bd5d4cd41e44966af783b98865c954a82ce8d33b47d3d05`  
		Last Modified: Mon, 30 Nov 2026 19:49:28 GMT  
		Size: 27.6 KB (27578 bytes)  
		MIME: application/vnd.in-toto+json

## `clickhouse:26.8.48.11`

```console
$ docker pull clickhouse@sha256:09e3201a88fb817781d35881d194f7b84dd7fb209db7d273f62f74468a690eaf
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `clickhouse:26.8.48.11` - linux; amd64

```console
$ docker pull clickhouse@sha256:6eebe52005e8c3600cd48666af30bc1706136b5fc565d89700f0649008f2e9a7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **280.9 MB (280863811 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e1b6394f90ee896b5ec157c5fd258937b5375de788b15fe1f595a8ea6adfde68`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Tue, 17 Nov 2026 09:18:24 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:18:24 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:18:24 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:18:27 GMT
ADD file:577abcbf057cdd5d520b6dbfa56d772c9fb1fa3dd63cb6db8942d63dfc9d902b in / 
# Tue, 17 Nov 2026 09:18:27 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 19:49:50 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Mon, 30 Nov 2026 19:49:50 GMT
ARG apt_archive=http://archive.ubuntu.com
# Mon, 30 Nov 2026 19:49:50 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Mon, 30 Nov 2026 19:49:50 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Mon, 30 Nov 2026 19:49:50 GMT
ARG REPO_CHANNEL=stable
# Mon, 30 Nov 2026 19:49:50 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Mon, 30 Nov 2026 19:49:50 GMT
ARG VERSION=26.8.48.11
# Mon, 30 Nov 2026 19:49:50 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Mon, 30 Nov 2026 19:50:16 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.48.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:50:16 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.48.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:50:17 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.48.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Mon, 30 Nov 2026 19:50:17 GMT
ENV LANG=en_US.UTF-8
# Mon, 30 Nov 2026 19:50:17 GMT
ENV TZ=UTC
# Mon, 30 Nov 2026 19:50:17 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.48.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Mon, 30 Nov 2026 19:50:17 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Mon, 30 Nov 2026 19:50:17 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Mon, 30 Nov 2026 19:50:17 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Mon, 30 Nov 2026 19:50:17 GMT
VOLUME [/var/lib/clickhouse]
# Mon, 30 Nov 2026 19:50:17 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Mon, 30 Nov 2026 19:50:17 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:ba082564e6605eeb2e1abc91a762985d2e8afea393433de08e798c1eee36d028`  
		Last Modified: Tue, 17 Nov 2026 10:29:03 GMT  
		Size: 30.1 MB (30069815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7b5228289139b340ac69973121e96f2b906edeaf6d83fffd8143f140ad38b9a8`  
		Last Modified: Mon, 30 Nov 2026 19:50:43 GMT  
		Size: 7.5 MB (7549144 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d3b07734012363f62bb505b8fd2300528744eab1abb85e248d17467c93d62572`  
		Last Modified: Mon, 30 Nov 2026 19:50:48 GMT  
		Size: 242.4 MB (242374804 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a90cdee0348c66026cf8af02d8970f38e1a4f2156b67c65cfbd53369374e4f67`  
		Last Modified: Mon, 30 Nov 2026 19:50:43 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e32bd497fe6cfa71f6abe09b1ef3ab4013db3954b3337ca485531c92197c0e55`  
		Last Modified: Mon, 30 Nov 2026 19:50:43 GMT  
		Size: 865.7 KB (865747 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a009de01a900a0fd6cd30b286830d6056000060eab8a949fe5b5adc3c5850da4`  
		Last Modified: Mon, 30 Nov 2026 19:50:44 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:337c891a3898eb63e581525d0e491d050166b28649cb894b3c87fa3173c3d79b`  
		Last Modified: Mon, 30 Nov 2026 19:50:44 GMT  
		Size: 361.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:97e3dc4f51420f0505857680a824637b7c10175d82e19ce3864d212e75200b3e`  
		Last Modified: Mon, 30 Nov 2026 19:50:44 GMT  
		Size: 3.6 KB (3638 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.8.48.11` - unknown; unknown

```console
$ docker pull clickhouse@sha256:bcc82a18d3628f4df47cc5edc99e2816a5f4de7f06702db6ac2263305929e394
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.4 KB (27366 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3a6d533f5dfa2880586ca38c111f68e28bd30bb4c4d4aa9a2e17e055edcf88b8`

```dockerfile
```

-	Layers:
	-	`sha256:d80e7307d8ec86fc1bce694dff81951f103ca3a68e9e5b476b0b4fc705ebb863`  
		Last Modified: Mon, 30 Nov 2026 19:50:42 GMT  
		Size: 27.4 KB (27366 bytes)  
		MIME: application/vnd.in-toto+json

### `clickhouse:26.8.48.11` - linux; arm64 variant v8

```console
$ docker pull clickhouse@sha256:2e4b3601f027c56c1c83d444aef5ea4178e27f94bd136f8ec48521190275d1e6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **263.3 MB (263346073 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e1fefc8df3cdef07cfe574ec5273874048b01207eb9f74fb7253233b86d0a953`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Tue, 17 Nov 2026 09:19:59 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:19:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:19:59 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:20:01 GMT
ADD file:6bce4fdebb10a8b24e53d16e55018c30492d5ee28cb2fef5f2d3c884f6604f00 in / 
# Tue, 17 Nov 2026 09:20:01 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 19:48:29 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Mon, 30 Nov 2026 19:48:29 GMT
ARG apt_archive=http://archive.ubuntu.com
# Mon, 30 Nov 2026 19:48:29 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Mon, 30 Nov 2026 19:48:29 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Mon, 30 Nov 2026 19:48:29 GMT
ARG REPO_CHANNEL=stable
# Mon, 30 Nov 2026 19:48:29 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Mon, 30 Nov 2026 19:48:29 GMT
ARG VERSION=26.8.48.11
# Mon, 30 Nov 2026 19:48:29 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Mon, 30 Nov 2026 19:49:04 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.48.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:49:04 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.48.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:49:06 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.48.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Mon, 30 Nov 2026 19:49:06 GMT
ENV LANG=en_US.UTF-8
# Mon, 30 Nov 2026 19:49:06 GMT
ENV TZ=UTC
# Mon, 30 Nov 2026 19:49:06 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.48.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Mon, 30 Nov 2026 19:49:06 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Mon, 30 Nov 2026 19:49:06 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Mon, 30 Nov 2026 19:49:06 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Mon, 30 Nov 2026 19:49:06 GMT
VOLUME [/var/lib/clickhouse]
# Mon, 30 Nov 2026 19:49:06 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Mon, 30 Nov 2026 19:49:06 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:f74d428f3a50d80794f319eb7946ab24cf864bf8f7b5ce874517630417932f0c`  
		Last Modified: Tue, 17 Nov 2026 10:29:10 GMT  
		Size: 28.0 MB (28001401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:30eb2dea65b194162432767c3edde6223e4ba82ff886757cb27e0081a93398f5`  
		Last Modified: Mon, 30 Nov 2026 19:49:28 GMT  
		Size: 7.5 MB (7532231 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:548aa8c6a36c48c766a9897c7486611f352e9dc1d34bc206a387643adb5fe149`  
		Last Modified: Mon, 30 Nov 2026 19:49:32 GMT  
		Size: 226.9 MB (226942388 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:71f5ed485a1a565ddf3f708b1db20d9206fc847c93999f6f0975c66dd3f896b3`  
		Last Modified: Mon, 30 Nov 2026 19:49:27 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:568e64f13986182ec0e51500725898e910325915bce4d08ac07e2aee9336bb2b`  
		Last Modified: Mon, 30 Nov 2026 19:49:28 GMT  
		Size: 865.8 KB (865752 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a44cd0d5c0f3261f360030ceb16391e4089ef0f75abea7c93e9b94cd435fe33b`  
		Last Modified: Mon, 30 Nov 2026 19:49:29 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c519c30b0786d2916829d189f009ebbbadafdee03094a91c50523929725bee92`  
		Last Modified: Mon, 30 Nov 2026 19:49:29 GMT  
		Size: 361.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8ebba3e4e2a679574832de3d5445296228934b19e72fb35dd4180381a2c33ee8`  
		Last Modified: Mon, 30 Nov 2026 19:49:29 GMT  
		Size: 3.6 KB (3638 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.8.48.11` - unknown; unknown

```console
$ docker pull clickhouse@sha256:c4d23c1360d41811de4e042f74547635a8786b0bf8f09f2c3ece75cab5bc2a27
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.6 KB (27578 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e79066b67d9088db5b42848d313292187060cdd2fa77181f43d4f8d8329abae4`

```dockerfile
```

-	Layers:
	-	`sha256:62544e8630b85d9f8bd5d4cd41e44966af783b98865c954a82ce8d33b47d3d05`  
		Last Modified: Mon, 30 Nov 2026 19:49:28 GMT  
		Size: 27.6 KB (27578 bytes)  
		MIME: application/vnd.in-toto+json

## `clickhouse:26.8.48.11-jammy`

```console
$ docker pull clickhouse@sha256:09e3201a88fb817781d35881d194f7b84dd7fb209db7d273f62f74468a690eaf
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `clickhouse:26.8.48.11-jammy` - linux; amd64

```console
$ docker pull clickhouse@sha256:6eebe52005e8c3600cd48666af30bc1706136b5fc565d89700f0649008f2e9a7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **280.9 MB (280863811 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e1b6394f90ee896b5ec157c5fd258937b5375de788b15fe1f595a8ea6adfde68`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Tue, 17 Nov 2026 09:18:24 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:18:24 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:18:24 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:18:27 GMT
ADD file:577abcbf057cdd5d520b6dbfa56d772c9fb1fa3dd63cb6db8942d63dfc9d902b in / 
# Tue, 17 Nov 2026 09:18:27 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 19:49:50 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Mon, 30 Nov 2026 19:49:50 GMT
ARG apt_archive=http://archive.ubuntu.com
# Mon, 30 Nov 2026 19:49:50 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Mon, 30 Nov 2026 19:49:50 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Mon, 30 Nov 2026 19:49:50 GMT
ARG REPO_CHANNEL=stable
# Mon, 30 Nov 2026 19:49:50 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Mon, 30 Nov 2026 19:49:50 GMT
ARG VERSION=26.8.48.11
# Mon, 30 Nov 2026 19:49:50 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Mon, 30 Nov 2026 19:50:16 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.48.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:50:16 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.48.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:50:17 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.48.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Mon, 30 Nov 2026 19:50:17 GMT
ENV LANG=en_US.UTF-8
# Mon, 30 Nov 2026 19:50:17 GMT
ENV TZ=UTC
# Mon, 30 Nov 2026 19:50:17 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.48.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Mon, 30 Nov 2026 19:50:17 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Mon, 30 Nov 2026 19:50:17 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Mon, 30 Nov 2026 19:50:17 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Mon, 30 Nov 2026 19:50:17 GMT
VOLUME [/var/lib/clickhouse]
# Mon, 30 Nov 2026 19:50:17 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Mon, 30 Nov 2026 19:50:17 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:ba082564e6605eeb2e1abc91a762985d2e8afea393433de08e798c1eee36d028`  
		Last Modified: Tue, 17 Nov 2026 10:29:03 GMT  
		Size: 30.1 MB (30069815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7b5228289139b340ac69973121e96f2b906edeaf6d83fffd8143f140ad38b9a8`  
		Last Modified: Mon, 30 Nov 2026 19:50:43 GMT  
		Size: 7.5 MB (7549144 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d3b07734012363f62bb505b8fd2300528744eab1abb85e248d17467c93d62572`  
		Last Modified: Mon, 30 Nov 2026 19:50:48 GMT  
		Size: 242.4 MB (242374804 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a90cdee0348c66026cf8af02d8970f38e1a4f2156b67c65cfbd53369374e4f67`  
		Last Modified: Mon, 30 Nov 2026 19:50:43 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e32bd497fe6cfa71f6abe09b1ef3ab4013db3954b3337ca485531c92197c0e55`  
		Last Modified: Mon, 30 Nov 2026 19:50:43 GMT  
		Size: 865.7 KB (865747 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a009de01a900a0fd6cd30b286830d6056000060eab8a949fe5b5adc3c5850da4`  
		Last Modified: Mon, 30 Nov 2026 19:50:44 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:337c891a3898eb63e581525d0e491d050166b28649cb894b3c87fa3173c3d79b`  
		Last Modified: Mon, 30 Nov 2026 19:50:44 GMT  
		Size: 361.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:97e3dc4f51420f0505857680a824637b7c10175d82e19ce3864d212e75200b3e`  
		Last Modified: Mon, 30 Nov 2026 19:50:44 GMT  
		Size: 3.6 KB (3638 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.8.48.11-jammy` - unknown; unknown

```console
$ docker pull clickhouse@sha256:bcc82a18d3628f4df47cc5edc99e2816a5f4de7f06702db6ac2263305929e394
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.4 KB (27366 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3a6d533f5dfa2880586ca38c111f68e28bd30bb4c4d4aa9a2e17e055edcf88b8`

```dockerfile
```

-	Layers:
	-	`sha256:d80e7307d8ec86fc1bce694dff81951f103ca3a68e9e5b476b0b4fc705ebb863`  
		Last Modified: Mon, 30 Nov 2026 19:50:42 GMT  
		Size: 27.4 KB (27366 bytes)  
		MIME: application/vnd.in-toto+json

### `clickhouse:26.8.48.11-jammy` - linux; arm64 variant v8

```console
$ docker pull clickhouse@sha256:2e4b3601f027c56c1c83d444aef5ea4178e27f94bd136f8ec48521190275d1e6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **263.3 MB (263346073 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e1fefc8df3cdef07cfe574ec5273874048b01207eb9f74fb7253233b86d0a953`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Tue, 17 Nov 2026 09:19:59 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:19:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:19:59 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:20:01 GMT
ADD file:6bce4fdebb10a8b24e53d16e55018c30492d5ee28cb2fef5f2d3c884f6604f00 in / 
# Tue, 17 Nov 2026 09:20:01 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 19:48:29 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Mon, 30 Nov 2026 19:48:29 GMT
ARG apt_archive=http://archive.ubuntu.com
# Mon, 30 Nov 2026 19:48:29 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Mon, 30 Nov 2026 19:48:29 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Mon, 30 Nov 2026 19:48:29 GMT
ARG REPO_CHANNEL=stable
# Mon, 30 Nov 2026 19:48:29 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Mon, 30 Nov 2026 19:48:29 GMT
ARG VERSION=26.8.48.11
# Mon, 30 Nov 2026 19:48:29 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Mon, 30 Nov 2026 19:49:04 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.48.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:49:04 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.48.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:49:06 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.48.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Mon, 30 Nov 2026 19:49:06 GMT
ENV LANG=en_US.UTF-8
# Mon, 30 Nov 2026 19:49:06 GMT
ENV TZ=UTC
# Mon, 30 Nov 2026 19:49:06 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.48.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Mon, 30 Nov 2026 19:49:06 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Mon, 30 Nov 2026 19:49:06 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Mon, 30 Nov 2026 19:49:06 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Mon, 30 Nov 2026 19:49:06 GMT
VOLUME [/var/lib/clickhouse]
# Mon, 30 Nov 2026 19:49:06 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Mon, 30 Nov 2026 19:49:06 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:f74d428f3a50d80794f319eb7946ab24cf864bf8f7b5ce874517630417932f0c`  
		Last Modified: Tue, 17 Nov 2026 10:29:10 GMT  
		Size: 28.0 MB (28001401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:30eb2dea65b194162432767c3edde6223e4ba82ff886757cb27e0081a93398f5`  
		Last Modified: Mon, 30 Nov 2026 19:49:28 GMT  
		Size: 7.5 MB (7532231 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:548aa8c6a36c48c766a9897c7486611f352e9dc1d34bc206a387643adb5fe149`  
		Last Modified: Mon, 30 Nov 2026 19:49:32 GMT  
		Size: 226.9 MB (226942388 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:71f5ed485a1a565ddf3f708b1db20d9206fc847c93999f6f0975c66dd3f896b3`  
		Last Modified: Mon, 30 Nov 2026 19:49:27 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:568e64f13986182ec0e51500725898e910325915bce4d08ac07e2aee9336bb2b`  
		Last Modified: Mon, 30 Nov 2026 19:49:28 GMT  
		Size: 865.8 KB (865752 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a44cd0d5c0f3261f360030ceb16391e4089ef0f75abea7c93e9b94cd435fe33b`  
		Last Modified: Mon, 30 Nov 2026 19:49:29 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c519c30b0786d2916829d189f009ebbbadafdee03094a91c50523929725bee92`  
		Last Modified: Mon, 30 Nov 2026 19:49:29 GMT  
		Size: 361.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8ebba3e4e2a679574832de3d5445296228934b19e72fb35dd4180381a2c33ee8`  
		Last Modified: Mon, 30 Nov 2026 19:49:29 GMT  
		Size: 3.6 KB (3638 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.8.48.11-jammy` - unknown; unknown

```console
$ docker pull clickhouse@sha256:c4d23c1360d41811de4e042f74547635a8786b0bf8f09f2c3ece75cab5bc2a27
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.6 KB (27578 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e79066b67d9088db5b42848d313292187060cdd2fa77181f43d4f8d8329abae4`

```dockerfile
```

-	Layers:
	-	`sha256:62544e8630b85d9f8bd5d4cd41e44966af783b98865c954a82ce8d33b47d3d05`  
		Last Modified: Mon, 30 Nov 2026 19:49:28 GMT  
		Size: 27.6 KB (27578 bytes)  
		MIME: application/vnd.in-toto+json

## `clickhouse:26.9`

```console
$ docker pull clickhouse@sha256:1fd81c671dfb0fc8e4dee1d5a7e2b90dd37bbdec2a66b4260624edfd804a49a1
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `clickhouse:26.9` - linux; amd64

```console
$ docker pull clickhouse@sha256:daabc8a5ce75f95e361a570f2b07ef2381daba835821722ec0e58f389d6322c2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **296.5 MB (296468719 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bc3ef257358c6cc63f478b4ef0ff39701ab1cd81c3403d185f122d587f453674`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Tue, 17 Nov 2026 09:18:24 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:18:24 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:18:24 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:18:27 GMT
ADD file:577abcbf057cdd5d520b6dbfa56d772c9fb1fa3dd63cb6db8942d63dfc9d902b in / 
# Tue, 17 Nov 2026 09:18:27 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 19:49:47 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Mon, 30 Nov 2026 19:49:47 GMT
ARG apt_archive=http://archive.ubuntu.com
# Mon, 30 Nov 2026 19:49:47 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Mon, 30 Nov 2026 19:49:47 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Mon, 30 Nov 2026 19:49:47 GMT
ARG REPO_CHANNEL=stable
# Mon, 30 Nov 2026 19:49:47 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Mon, 30 Nov 2026 19:49:47 GMT
ARG VERSION=26.9.40.9
# Mon, 30 Nov 2026 19:49:47 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Mon, 30 Nov 2026 19:50:20 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.40.9 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update --error-on=any     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:50:20 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.40.9 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:50:21 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.40.9 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Mon, 30 Nov 2026 19:50:21 GMT
ENV LANG=en_US.UTF-8
# Mon, 30 Nov 2026 19:50:21 GMT
ENV TZ=UTC
# Mon, 30 Nov 2026 19:50:21 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.40.9 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Mon, 30 Nov 2026 19:50:21 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Mon, 30 Nov 2026 19:50:21 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Mon, 30 Nov 2026 19:50:21 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Mon, 30 Nov 2026 19:50:21 GMT
VOLUME [/var/lib/clickhouse]
# Mon, 30 Nov 2026 19:50:21 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Mon, 30 Nov 2026 19:50:21 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:ba082564e6605eeb2e1abc91a762985d2e8afea393433de08e798c1eee36d028`  
		Last Modified: Tue, 17 Nov 2026 10:29:03 GMT  
		Size: 30.1 MB (30069815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2cbbf5435f21ff0284ae39fee0c5402f47050c5a7f782937976d1cf11c5702c0`  
		Last Modified: Mon, 30 Nov 2026 19:50:48 GMT  
		Size: 7.5 MB (7549198 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:313e5cf281383cec4abd35d4ed9c566f188bce181acd217bba826a2abc6cb3e7`  
		Last Modified: Mon, 30 Nov 2026 19:50:52 GMT  
		Size: 258.0 MB (257979393 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:da33e276ff7786f8003eede2c7babec6345ac3a8536f4122ced8fb4663957ec3`  
		Last Modified: Mon, 30 Nov 2026 19:50:47 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ed419914999fec6a46e7b0cdc4ef50863437524504b0053c3fd4091862c25a1a`  
		Last Modified: Mon, 30 Nov 2026 19:50:47 GMT  
		Size: 865.7 KB (865747 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:73ec2db6940c2dafaeb25efaebcb12f28bb531cfd34c1740dbe9fbcc98e97abe`  
		Last Modified: Mon, 30 Nov 2026 19:50:48 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9a85447e93d4984ec1604219f6b2ddaa93d4c8f1d5e71c8f9648db5a68318137`  
		Last Modified: Mon, 30 Nov 2026 19:50:48 GMT  
		Size: 362.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:608fa9a3ed911a6b48cc777b1c2317c50d4b7e19a439527f7c530554f6c66af8`  
		Last Modified: Mon, 30 Nov 2026 19:50:49 GMT  
		Size: 3.9 KB (3902 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.9` - unknown; unknown

```console
$ docker pull clickhouse@sha256:1fa5bbc60dc3d4b2662053b5d14e99518b365bec4ea343ced75ce562151909b1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.2 KB (27171 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8ebdbe91a68dec4efa13da613cf387938e647d3846e6429ead609760d61742b2`

```dockerfile
```

-	Layers:
	-	`sha256:e91f1e500eb881379e410f82f79baf3e1e9ab364a59b5284b9dfb01120301963`  
		Last Modified: Mon, 30 Nov 2026 19:50:47 GMT  
		Size: 27.2 KB (27171 bytes)  
		MIME: application/vnd.in-toto+json

### `clickhouse:26.9` - linux; arm64 variant v8

```console
$ docker pull clickhouse@sha256:419e4cd637fb89ac68eb760d692c47dd8b5737f9f85319f9440f51099880ceff
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **273.1 MB (273138036 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:73cac6230274745785d7fd27229d5ea7958b7b6f3caca0e3e8e21276fd7e1971`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Tue, 17 Nov 2026 09:19:59 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:19:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:19:59 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:20:01 GMT
ADD file:6bce4fdebb10a8b24e53d16e55018c30492d5ee28cb2fef5f2d3c884f6604f00 in / 
# Tue, 17 Nov 2026 09:20:01 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 19:48:29 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Mon, 30 Nov 2026 19:48:29 GMT
ARG apt_archive=http://archive.ubuntu.com
# Mon, 30 Nov 2026 19:48:29 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Mon, 30 Nov 2026 19:48:29 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Mon, 30 Nov 2026 19:48:29 GMT
ARG REPO_CHANNEL=stable
# Mon, 30 Nov 2026 19:48:29 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Mon, 30 Nov 2026 19:48:29 GMT
ARG VERSION=26.9.40.9
# Mon, 30 Nov 2026 19:48:29 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Mon, 30 Nov 2026 19:49:03 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.40.9 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update --error-on=any     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:49:03 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.40.9 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:49:04 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.40.9 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Mon, 30 Nov 2026 19:49:04 GMT
ENV LANG=en_US.UTF-8
# Mon, 30 Nov 2026 19:49:04 GMT
ENV TZ=UTC
# Mon, 30 Nov 2026 19:49:04 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.40.9 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Mon, 30 Nov 2026 19:49:04 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Mon, 30 Nov 2026 19:49:04 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Mon, 30 Nov 2026 19:49:04 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Mon, 30 Nov 2026 19:49:04 GMT
VOLUME [/var/lib/clickhouse]
# Mon, 30 Nov 2026 19:49:04 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Mon, 30 Nov 2026 19:49:04 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:f74d428f3a50d80794f319eb7946ab24cf864bf8f7b5ce874517630417932f0c`  
		Last Modified: Tue, 17 Nov 2026 10:29:10 GMT  
		Size: 28.0 MB (28001401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48a212dff4b6c4e963a6c992b0748688dec7d83228d2dcef51bab64542e3cdd4`  
		Last Modified: Mon, 30 Nov 2026 19:49:27 GMT  
		Size: 7.5 MB (7532174 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e92ce63c6d3a1342da8e4a51fb4c62185de57ef6f4831d670ddfc64158369b99`  
		Last Modified: Mon, 30 Nov 2026 19:49:31 GMT  
		Size: 236.7 MB (236734149 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2dad28cf5bc0949c6de084b62a141079122a1e83befed6d2727123ad9b137700`  
		Last Modified: Mon, 30 Nov 2026 19:49:26 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5a7a22da2dd907f4f19624244fd3a8c7cae86ced3feadafcb6055e75fb10b251`  
		Last Modified: Mon, 30 Nov 2026 19:49:26 GMT  
		Size: 865.7 KB (865749 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e71932f297d239639a12b1356f3b758ebe56e59c8d3190631be2949078caa250`  
		Last Modified: Mon, 30 Nov 2026 19:49:27 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dc22e5b02a26932d022fdbd80bf7bac8ca4503f9d26c1ba0ae0fca2db46a905d`  
		Last Modified: Mon, 30 Nov 2026 19:49:28 GMT  
		Size: 359.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c656cb97773affc1335ce7f1fb780edd856cc37dee62d3c39e00da791e7feea2`  
		Last Modified: Mon, 30 Nov 2026 19:49:28 GMT  
		Size: 3.9 KB (3902 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.9` - unknown; unknown

```console
$ docker pull clickhouse@sha256:b50f02199f0e5c5e6cf3e6146d82ab98442ab99d380465e2360ad810512782dd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.4 KB (27360 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b7b38a2543a11a86859202c4eccb693d825a6e6ebb0c0290f15b46aa4277d452`

```dockerfile
```

-	Layers:
	-	`sha256:97356b595db13a3a83460023a48c17eead50c0a9a6ad5490e5b5ad8bef5acfcb`  
		Last Modified: Mon, 30 Nov 2026 19:49:26 GMT  
		Size: 27.4 KB (27360 bytes)  
		MIME: application/vnd.in-toto+json

## `clickhouse:26.9-jammy`

```console
$ docker pull clickhouse@sha256:1fd81c671dfb0fc8e4dee1d5a7e2b90dd37bbdec2a66b4260624edfd804a49a1
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `clickhouse:26.9-jammy` - linux; amd64

```console
$ docker pull clickhouse@sha256:daabc8a5ce75f95e361a570f2b07ef2381daba835821722ec0e58f389d6322c2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **296.5 MB (296468719 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bc3ef257358c6cc63f478b4ef0ff39701ab1cd81c3403d185f122d587f453674`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Tue, 17 Nov 2026 09:18:24 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:18:24 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:18:24 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:18:27 GMT
ADD file:577abcbf057cdd5d520b6dbfa56d772c9fb1fa3dd63cb6db8942d63dfc9d902b in / 
# Tue, 17 Nov 2026 09:18:27 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 19:49:47 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Mon, 30 Nov 2026 19:49:47 GMT
ARG apt_archive=http://archive.ubuntu.com
# Mon, 30 Nov 2026 19:49:47 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Mon, 30 Nov 2026 19:49:47 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Mon, 30 Nov 2026 19:49:47 GMT
ARG REPO_CHANNEL=stable
# Mon, 30 Nov 2026 19:49:47 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Mon, 30 Nov 2026 19:49:47 GMT
ARG VERSION=26.9.40.9
# Mon, 30 Nov 2026 19:49:47 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Mon, 30 Nov 2026 19:50:20 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.40.9 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update --error-on=any     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:50:20 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.40.9 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:50:21 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.40.9 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Mon, 30 Nov 2026 19:50:21 GMT
ENV LANG=en_US.UTF-8
# Mon, 30 Nov 2026 19:50:21 GMT
ENV TZ=UTC
# Mon, 30 Nov 2026 19:50:21 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.40.9 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Mon, 30 Nov 2026 19:50:21 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Mon, 30 Nov 2026 19:50:21 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Mon, 30 Nov 2026 19:50:21 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Mon, 30 Nov 2026 19:50:21 GMT
VOLUME [/var/lib/clickhouse]
# Mon, 30 Nov 2026 19:50:21 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Mon, 30 Nov 2026 19:50:21 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:ba082564e6605eeb2e1abc91a762985d2e8afea393433de08e798c1eee36d028`  
		Last Modified: Tue, 17 Nov 2026 10:29:03 GMT  
		Size: 30.1 MB (30069815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2cbbf5435f21ff0284ae39fee0c5402f47050c5a7f782937976d1cf11c5702c0`  
		Last Modified: Mon, 30 Nov 2026 19:50:48 GMT  
		Size: 7.5 MB (7549198 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:313e5cf281383cec4abd35d4ed9c566f188bce181acd217bba826a2abc6cb3e7`  
		Last Modified: Mon, 30 Nov 2026 19:50:52 GMT  
		Size: 258.0 MB (257979393 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:da33e276ff7786f8003eede2c7babec6345ac3a8536f4122ced8fb4663957ec3`  
		Last Modified: Mon, 30 Nov 2026 19:50:47 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ed419914999fec6a46e7b0cdc4ef50863437524504b0053c3fd4091862c25a1a`  
		Last Modified: Mon, 30 Nov 2026 19:50:47 GMT  
		Size: 865.7 KB (865747 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:73ec2db6940c2dafaeb25efaebcb12f28bb531cfd34c1740dbe9fbcc98e97abe`  
		Last Modified: Mon, 30 Nov 2026 19:50:48 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9a85447e93d4984ec1604219f6b2ddaa93d4c8f1d5e71c8f9648db5a68318137`  
		Last Modified: Mon, 30 Nov 2026 19:50:48 GMT  
		Size: 362.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:608fa9a3ed911a6b48cc777b1c2317c50d4b7e19a439527f7c530554f6c66af8`  
		Last Modified: Mon, 30 Nov 2026 19:50:49 GMT  
		Size: 3.9 KB (3902 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.9-jammy` - unknown; unknown

```console
$ docker pull clickhouse@sha256:1fa5bbc60dc3d4b2662053b5d14e99518b365bec4ea343ced75ce562151909b1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.2 KB (27171 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8ebdbe91a68dec4efa13da613cf387938e647d3846e6429ead609760d61742b2`

```dockerfile
```

-	Layers:
	-	`sha256:e91f1e500eb881379e410f82f79baf3e1e9ab364a59b5284b9dfb01120301963`  
		Last Modified: Mon, 30 Nov 2026 19:50:47 GMT  
		Size: 27.2 KB (27171 bytes)  
		MIME: application/vnd.in-toto+json

### `clickhouse:26.9-jammy` - linux; arm64 variant v8

```console
$ docker pull clickhouse@sha256:419e4cd637fb89ac68eb760d692c47dd8b5737f9f85319f9440f51099880ceff
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **273.1 MB (273138036 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:73cac6230274745785d7fd27229d5ea7958b7b6f3caca0e3e8e21276fd7e1971`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Tue, 17 Nov 2026 09:19:59 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:19:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:19:59 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:20:01 GMT
ADD file:6bce4fdebb10a8b24e53d16e55018c30492d5ee28cb2fef5f2d3c884f6604f00 in / 
# Tue, 17 Nov 2026 09:20:01 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 19:48:29 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Mon, 30 Nov 2026 19:48:29 GMT
ARG apt_archive=http://archive.ubuntu.com
# Mon, 30 Nov 2026 19:48:29 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Mon, 30 Nov 2026 19:48:29 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Mon, 30 Nov 2026 19:48:29 GMT
ARG REPO_CHANNEL=stable
# Mon, 30 Nov 2026 19:48:29 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Mon, 30 Nov 2026 19:48:29 GMT
ARG VERSION=26.9.40.9
# Mon, 30 Nov 2026 19:48:29 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Mon, 30 Nov 2026 19:49:03 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.40.9 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update --error-on=any     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:49:03 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.40.9 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:49:04 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.40.9 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Mon, 30 Nov 2026 19:49:04 GMT
ENV LANG=en_US.UTF-8
# Mon, 30 Nov 2026 19:49:04 GMT
ENV TZ=UTC
# Mon, 30 Nov 2026 19:49:04 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.40.9 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Mon, 30 Nov 2026 19:49:04 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Mon, 30 Nov 2026 19:49:04 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Mon, 30 Nov 2026 19:49:04 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Mon, 30 Nov 2026 19:49:04 GMT
VOLUME [/var/lib/clickhouse]
# Mon, 30 Nov 2026 19:49:04 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Mon, 30 Nov 2026 19:49:04 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:f74d428f3a50d80794f319eb7946ab24cf864bf8f7b5ce874517630417932f0c`  
		Last Modified: Tue, 17 Nov 2026 10:29:10 GMT  
		Size: 28.0 MB (28001401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48a212dff4b6c4e963a6c992b0748688dec7d83228d2dcef51bab64542e3cdd4`  
		Last Modified: Mon, 30 Nov 2026 19:49:27 GMT  
		Size: 7.5 MB (7532174 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e92ce63c6d3a1342da8e4a51fb4c62185de57ef6f4831d670ddfc64158369b99`  
		Last Modified: Mon, 30 Nov 2026 19:49:31 GMT  
		Size: 236.7 MB (236734149 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2dad28cf5bc0949c6de084b62a141079122a1e83befed6d2727123ad9b137700`  
		Last Modified: Mon, 30 Nov 2026 19:49:26 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5a7a22da2dd907f4f19624244fd3a8c7cae86ced3feadafcb6055e75fb10b251`  
		Last Modified: Mon, 30 Nov 2026 19:49:26 GMT  
		Size: 865.7 KB (865749 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e71932f297d239639a12b1356f3b758ebe56e59c8d3190631be2949078caa250`  
		Last Modified: Mon, 30 Nov 2026 19:49:27 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dc22e5b02a26932d022fdbd80bf7bac8ca4503f9d26c1ba0ae0fca2db46a905d`  
		Last Modified: Mon, 30 Nov 2026 19:49:28 GMT  
		Size: 359.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c656cb97773affc1335ce7f1fb780edd856cc37dee62d3c39e00da791e7feea2`  
		Last Modified: Mon, 30 Nov 2026 19:49:28 GMT  
		Size: 3.9 KB (3902 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.9-jammy` - unknown; unknown

```console
$ docker pull clickhouse@sha256:b50f02199f0e5c5e6cf3e6146d82ab98442ab99d380465e2360ad810512782dd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.4 KB (27360 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b7b38a2543a11a86859202c4eccb693d825a6e6ebb0c0290f15b46aa4277d452`

```dockerfile
```

-	Layers:
	-	`sha256:97356b595db13a3a83460023a48c17eead50c0a9a6ad5490e5b5ad8bef5acfcb`  
		Last Modified: Mon, 30 Nov 2026 19:49:26 GMT  
		Size: 27.4 KB (27360 bytes)  
		MIME: application/vnd.in-toto+json

## `clickhouse:26.9.40`

```console
$ docker pull clickhouse@sha256:1fd81c671dfb0fc8e4dee1d5a7e2b90dd37bbdec2a66b4260624edfd804a49a1
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `clickhouse:26.9.40` - linux; amd64

```console
$ docker pull clickhouse@sha256:daabc8a5ce75f95e361a570f2b07ef2381daba835821722ec0e58f389d6322c2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **296.5 MB (296468719 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bc3ef257358c6cc63f478b4ef0ff39701ab1cd81c3403d185f122d587f453674`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Tue, 17 Nov 2026 09:18:24 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:18:24 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:18:24 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:18:27 GMT
ADD file:577abcbf057cdd5d520b6dbfa56d772c9fb1fa3dd63cb6db8942d63dfc9d902b in / 
# Tue, 17 Nov 2026 09:18:27 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 19:49:47 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Mon, 30 Nov 2026 19:49:47 GMT
ARG apt_archive=http://archive.ubuntu.com
# Mon, 30 Nov 2026 19:49:47 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Mon, 30 Nov 2026 19:49:47 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Mon, 30 Nov 2026 19:49:47 GMT
ARG REPO_CHANNEL=stable
# Mon, 30 Nov 2026 19:49:47 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Mon, 30 Nov 2026 19:49:47 GMT
ARG VERSION=26.9.40.9
# Mon, 30 Nov 2026 19:49:47 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Mon, 30 Nov 2026 19:50:20 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.40.9 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update --error-on=any     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:50:20 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.40.9 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:50:21 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.40.9 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Mon, 30 Nov 2026 19:50:21 GMT
ENV LANG=en_US.UTF-8
# Mon, 30 Nov 2026 19:50:21 GMT
ENV TZ=UTC
# Mon, 30 Nov 2026 19:50:21 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.40.9 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Mon, 30 Nov 2026 19:50:21 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Mon, 30 Nov 2026 19:50:21 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Mon, 30 Nov 2026 19:50:21 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Mon, 30 Nov 2026 19:50:21 GMT
VOLUME [/var/lib/clickhouse]
# Mon, 30 Nov 2026 19:50:21 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Mon, 30 Nov 2026 19:50:21 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:ba082564e6605eeb2e1abc91a762985d2e8afea393433de08e798c1eee36d028`  
		Last Modified: Tue, 17 Nov 2026 10:29:03 GMT  
		Size: 30.1 MB (30069815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2cbbf5435f21ff0284ae39fee0c5402f47050c5a7f782937976d1cf11c5702c0`  
		Last Modified: Mon, 30 Nov 2026 19:50:48 GMT  
		Size: 7.5 MB (7549198 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:313e5cf281383cec4abd35d4ed9c566f188bce181acd217bba826a2abc6cb3e7`  
		Last Modified: Mon, 30 Nov 2026 19:50:52 GMT  
		Size: 258.0 MB (257979393 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:da33e276ff7786f8003eede2c7babec6345ac3a8536f4122ced8fb4663957ec3`  
		Last Modified: Mon, 30 Nov 2026 19:50:47 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ed419914999fec6a46e7b0cdc4ef50863437524504b0053c3fd4091862c25a1a`  
		Last Modified: Mon, 30 Nov 2026 19:50:47 GMT  
		Size: 865.7 KB (865747 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:73ec2db6940c2dafaeb25efaebcb12f28bb531cfd34c1740dbe9fbcc98e97abe`  
		Last Modified: Mon, 30 Nov 2026 19:50:48 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9a85447e93d4984ec1604219f6b2ddaa93d4c8f1d5e71c8f9648db5a68318137`  
		Last Modified: Mon, 30 Nov 2026 19:50:48 GMT  
		Size: 362.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:608fa9a3ed911a6b48cc777b1c2317c50d4b7e19a439527f7c530554f6c66af8`  
		Last Modified: Mon, 30 Nov 2026 19:50:49 GMT  
		Size: 3.9 KB (3902 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.9.40` - unknown; unknown

```console
$ docker pull clickhouse@sha256:1fa5bbc60dc3d4b2662053b5d14e99518b365bec4ea343ced75ce562151909b1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.2 KB (27171 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8ebdbe91a68dec4efa13da613cf387938e647d3846e6429ead609760d61742b2`

```dockerfile
```

-	Layers:
	-	`sha256:e91f1e500eb881379e410f82f79baf3e1e9ab364a59b5284b9dfb01120301963`  
		Last Modified: Mon, 30 Nov 2026 19:50:47 GMT  
		Size: 27.2 KB (27171 bytes)  
		MIME: application/vnd.in-toto+json

### `clickhouse:26.9.40` - linux; arm64 variant v8

```console
$ docker pull clickhouse@sha256:419e4cd637fb89ac68eb760d692c47dd8b5737f9f85319f9440f51099880ceff
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **273.1 MB (273138036 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:73cac6230274745785d7fd27229d5ea7958b7b6f3caca0e3e8e21276fd7e1971`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Tue, 17 Nov 2026 09:19:59 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:19:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:19:59 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:20:01 GMT
ADD file:6bce4fdebb10a8b24e53d16e55018c30492d5ee28cb2fef5f2d3c884f6604f00 in / 
# Tue, 17 Nov 2026 09:20:01 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 19:48:29 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Mon, 30 Nov 2026 19:48:29 GMT
ARG apt_archive=http://archive.ubuntu.com
# Mon, 30 Nov 2026 19:48:29 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Mon, 30 Nov 2026 19:48:29 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Mon, 30 Nov 2026 19:48:29 GMT
ARG REPO_CHANNEL=stable
# Mon, 30 Nov 2026 19:48:29 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Mon, 30 Nov 2026 19:48:29 GMT
ARG VERSION=26.9.40.9
# Mon, 30 Nov 2026 19:48:29 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Mon, 30 Nov 2026 19:49:03 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.40.9 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update --error-on=any     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:49:03 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.40.9 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:49:04 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.40.9 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Mon, 30 Nov 2026 19:49:04 GMT
ENV LANG=en_US.UTF-8
# Mon, 30 Nov 2026 19:49:04 GMT
ENV TZ=UTC
# Mon, 30 Nov 2026 19:49:04 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.40.9 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Mon, 30 Nov 2026 19:49:04 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Mon, 30 Nov 2026 19:49:04 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Mon, 30 Nov 2026 19:49:04 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Mon, 30 Nov 2026 19:49:04 GMT
VOLUME [/var/lib/clickhouse]
# Mon, 30 Nov 2026 19:49:04 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Mon, 30 Nov 2026 19:49:04 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:f74d428f3a50d80794f319eb7946ab24cf864bf8f7b5ce874517630417932f0c`  
		Last Modified: Tue, 17 Nov 2026 10:29:10 GMT  
		Size: 28.0 MB (28001401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48a212dff4b6c4e963a6c992b0748688dec7d83228d2dcef51bab64542e3cdd4`  
		Last Modified: Mon, 30 Nov 2026 19:49:27 GMT  
		Size: 7.5 MB (7532174 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e92ce63c6d3a1342da8e4a51fb4c62185de57ef6f4831d670ddfc64158369b99`  
		Last Modified: Mon, 30 Nov 2026 19:49:31 GMT  
		Size: 236.7 MB (236734149 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2dad28cf5bc0949c6de084b62a141079122a1e83befed6d2727123ad9b137700`  
		Last Modified: Mon, 30 Nov 2026 19:49:26 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5a7a22da2dd907f4f19624244fd3a8c7cae86ced3feadafcb6055e75fb10b251`  
		Last Modified: Mon, 30 Nov 2026 19:49:26 GMT  
		Size: 865.7 KB (865749 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e71932f297d239639a12b1356f3b758ebe56e59c8d3190631be2949078caa250`  
		Last Modified: Mon, 30 Nov 2026 19:49:27 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dc22e5b02a26932d022fdbd80bf7bac8ca4503f9d26c1ba0ae0fca2db46a905d`  
		Last Modified: Mon, 30 Nov 2026 19:49:28 GMT  
		Size: 359.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c656cb97773affc1335ce7f1fb780edd856cc37dee62d3c39e00da791e7feea2`  
		Last Modified: Mon, 30 Nov 2026 19:49:28 GMT  
		Size: 3.9 KB (3902 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.9.40` - unknown; unknown

```console
$ docker pull clickhouse@sha256:b50f02199f0e5c5e6cf3e6146d82ab98442ab99d380465e2360ad810512782dd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.4 KB (27360 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b7b38a2543a11a86859202c4eccb693d825a6e6ebb0c0290f15b46aa4277d452`

```dockerfile
```

-	Layers:
	-	`sha256:97356b595db13a3a83460023a48c17eead50c0a9a6ad5490e5b5ad8bef5acfcb`  
		Last Modified: Mon, 30 Nov 2026 19:49:26 GMT  
		Size: 27.4 KB (27360 bytes)  
		MIME: application/vnd.in-toto+json

## `clickhouse:26.9.40-jammy`

```console
$ docker pull clickhouse@sha256:1fd81c671dfb0fc8e4dee1d5a7e2b90dd37bbdec2a66b4260624edfd804a49a1
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `clickhouse:26.9.40-jammy` - linux; amd64

```console
$ docker pull clickhouse@sha256:daabc8a5ce75f95e361a570f2b07ef2381daba835821722ec0e58f389d6322c2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **296.5 MB (296468719 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bc3ef257358c6cc63f478b4ef0ff39701ab1cd81c3403d185f122d587f453674`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Tue, 17 Nov 2026 09:18:24 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:18:24 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:18:24 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:18:27 GMT
ADD file:577abcbf057cdd5d520b6dbfa56d772c9fb1fa3dd63cb6db8942d63dfc9d902b in / 
# Tue, 17 Nov 2026 09:18:27 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 19:49:47 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Mon, 30 Nov 2026 19:49:47 GMT
ARG apt_archive=http://archive.ubuntu.com
# Mon, 30 Nov 2026 19:49:47 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Mon, 30 Nov 2026 19:49:47 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Mon, 30 Nov 2026 19:49:47 GMT
ARG REPO_CHANNEL=stable
# Mon, 30 Nov 2026 19:49:47 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Mon, 30 Nov 2026 19:49:47 GMT
ARG VERSION=26.9.40.9
# Mon, 30 Nov 2026 19:49:47 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Mon, 30 Nov 2026 19:50:20 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.40.9 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update --error-on=any     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:50:20 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.40.9 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:50:21 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.40.9 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Mon, 30 Nov 2026 19:50:21 GMT
ENV LANG=en_US.UTF-8
# Mon, 30 Nov 2026 19:50:21 GMT
ENV TZ=UTC
# Mon, 30 Nov 2026 19:50:21 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.40.9 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Mon, 30 Nov 2026 19:50:21 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Mon, 30 Nov 2026 19:50:21 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Mon, 30 Nov 2026 19:50:21 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Mon, 30 Nov 2026 19:50:21 GMT
VOLUME [/var/lib/clickhouse]
# Mon, 30 Nov 2026 19:50:21 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Mon, 30 Nov 2026 19:50:21 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:ba082564e6605eeb2e1abc91a762985d2e8afea393433de08e798c1eee36d028`  
		Last Modified: Tue, 17 Nov 2026 10:29:03 GMT  
		Size: 30.1 MB (30069815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2cbbf5435f21ff0284ae39fee0c5402f47050c5a7f782937976d1cf11c5702c0`  
		Last Modified: Mon, 30 Nov 2026 19:50:48 GMT  
		Size: 7.5 MB (7549198 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:313e5cf281383cec4abd35d4ed9c566f188bce181acd217bba826a2abc6cb3e7`  
		Last Modified: Mon, 30 Nov 2026 19:50:52 GMT  
		Size: 258.0 MB (257979393 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:da33e276ff7786f8003eede2c7babec6345ac3a8536f4122ced8fb4663957ec3`  
		Last Modified: Mon, 30 Nov 2026 19:50:47 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ed419914999fec6a46e7b0cdc4ef50863437524504b0053c3fd4091862c25a1a`  
		Last Modified: Mon, 30 Nov 2026 19:50:47 GMT  
		Size: 865.7 KB (865747 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:73ec2db6940c2dafaeb25efaebcb12f28bb531cfd34c1740dbe9fbcc98e97abe`  
		Last Modified: Mon, 30 Nov 2026 19:50:48 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9a85447e93d4984ec1604219f6b2ddaa93d4c8f1d5e71c8f9648db5a68318137`  
		Last Modified: Mon, 30 Nov 2026 19:50:48 GMT  
		Size: 362.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:608fa9a3ed911a6b48cc777b1c2317c50d4b7e19a439527f7c530554f6c66af8`  
		Last Modified: Mon, 30 Nov 2026 19:50:49 GMT  
		Size: 3.9 KB (3902 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.9.40-jammy` - unknown; unknown

```console
$ docker pull clickhouse@sha256:1fa5bbc60dc3d4b2662053b5d14e99518b365bec4ea343ced75ce562151909b1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.2 KB (27171 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8ebdbe91a68dec4efa13da613cf387938e647d3846e6429ead609760d61742b2`

```dockerfile
```

-	Layers:
	-	`sha256:e91f1e500eb881379e410f82f79baf3e1e9ab364a59b5284b9dfb01120301963`  
		Last Modified: Mon, 30 Nov 2026 19:50:47 GMT  
		Size: 27.2 KB (27171 bytes)  
		MIME: application/vnd.in-toto+json

### `clickhouse:26.9.40-jammy` - linux; arm64 variant v8

```console
$ docker pull clickhouse@sha256:419e4cd637fb89ac68eb760d692c47dd8b5737f9f85319f9440f51099880ceff
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **273.1 MB (273138036 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:73cac6230274745785d7fd27229d5ea7958b7b6f3caca0e3e8e21276fd7e1971`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Tue, 17 Nov 2026 09:19:59 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:19:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:19:59 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:20:01 GMT
ADD file:6bce4fdebb10a8b24e53d16e55018c30492d5ee28cb2fef5f2d3c884f6604f00 in / 
# Tue, 17 Nov 2026 09:20:01 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 19:48:29 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Mon, 30 Nov 2026 19:48:29 GMT
ARG apt_archive=http://archive.ubuntu.com
# Mon, 30 Nov 2026 19:48:29 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Mon, 30 Nov 2026 19:48:29 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Mon, 30 Nov 2026 19:48:29 GMT
ARG REPO_CHANNEL=stable
# Mon, 30 Nov 2026 19:48:29 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Mon, 30 Nov 2026 19:48:29 GMT
ARG VERSION=26.9.40.9
# Mon, 30 Nov 2026 19:48:29 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Mon, 30 Nov 2026 19:49:03 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.40.9 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update --error-on=any     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:49:03 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.40.9 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:49:04 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.40.9 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Mon, 30 Nov 2026 19:49:04 GMT
ENV LANG=en_US.UTF-8
# Mon, 30 Nov 2026 19:49:04 GMT
ENV TZ=UTC
# Mon, 30 Nov 2026 19:49:04 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.40.9 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Mon, 30 Nov 2026 19:49:04 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Mon, 30 Nov 2026 19:49:04 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Mon, 30 Nov 2026 19:49:04 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Mon, 30 Nov 2026 19:49:04 GMT
VOLUME [/var/lib/clickhouse]
# Mon, 30 Nov 2026 19:49:04 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Mon, 30 Nov 2026 19:49:04 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:f74d428f3a50d80794f319eb7946ab24cf864bf8f7b5ce874517630417932f0c`  
		Last Modified: Tue, 17 Nov 2026 10:29:10 GMT  
		Size: 28.0 MB (28001401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48a212dff4b6c4e963a6c992b0748688dec7d83228d2dcef51bab64542e3cdd4`  
		Last Modified: Mon, 30 Nov 2026 19:49:27 GMT  
		Size: 7.5 MB (7532174 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e92ce63c6d3a1342da8e4a51fb4c62185de57ef6f4831d670ddfc64158369b99`  
		Last Modified: Mon, 30 Nov 2026 19:49:31 GMT  
		Size: 236.7 MB (236734149 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2dad28cf5bc0949c6de084b62a141079122a1e83befed6d2727123ad9b137700`  
		Last Modified: Mon, 30 Nov 2026 19:49:26 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5a7a22da2dd907f4f19624244fd3a8c7cae86ced3feadafcb6055e75fb10b251`  
		Last Modified: Mon, 30 Nov 2026 19:49:26 GMT  
		Size: 865.7 KB (865749 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e71932f297d239639a12b1356f3b758ebe56e59c8d3190631be2949078caa250`  
		Last Modified: Mon, 30 Nov 2026 19:49:27 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dc22e5b02a26932d022fdbd80bf7bac8ca4503f9d26c1ba0ae0fca2db46a905d`  
		Last Modified: Mon, 30 Nov 2026 19:49:28 GMT  
		Size: 359.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c656cb97773affc1335ce7f1fb780edd856cc37dee62d3c39e00da791e7feea2`  
		Last Modified: Mon, 30 Nov 2026 19:49:28 GMT  
		Size: 3.9 KB (3902 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.9.40-jammy` - unknown; unknown

```console
$ docker pull clickhouse@sha256:b50f02199f0e5c5e6cf3e6146d82ab98442ab99d380465e2360ad810512782dd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.4 KB (27360 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b7b38a2543a11a86859202c4eccb693d825a6e6ebb0c0290f15b46aa4277d452`

```dockerfile
```

-	Layers:
	-	`sha256:97356b595db13a3a83460023a48c17eead50c0a9a6ad5490e5b5ad8bef5acfcb`  
		Last Modified: Mon, 30 Nov 2026 19:49:26 GMT  
		Size: 27.4 KB (27360 bytes)  
		MIME: application/vnd.in-toto+json

## `clickhouse:26.9.40.9`

```console
$ docker pull clickhouse@sha256:1fd81c671dfb0fc8e4dee1d5a7e2b90dd37bbdec2a66b4260624edfd804a49a1
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `clickhouse:26.9.40.9` - linux; amd64

```console
$ docker pull clickhouse@sha256:daabc8a5ce75f95e361a570f2b07ef2381daba835821722ec0e58f389d6322c2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **296.5 MB (296468719 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bc3ef257358c6cc63f478b4ef0ff39701ab1cd81c3403d185f122d587f453674`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Tue, 17 Nov 2026 09:18:24 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:18:24 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:18:24 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:18:27 GMT
ADD file:577abcbf057cdd5d520b6dbfa56d772c9fb1fa3dd63cb6db8942d63dfc9d902b in / 
# Tue, 17 Nov 2026 09:18:27 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 19:49:47 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Mon, 30 Nov 2026 19:49:47 GMT
ARG apt_archive=http://archive.ubuntu.com
# Mon, 30 Nov 2026 19:49:47 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Mon, 30 Nov 2026 19:49:47 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Mon, 30 Nov 2026 19:49:47 GMT
ARG REPO_CHANNEL=stable
# Mon, 30 Nov 2026 19:49:47 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Mon, 30 Nov 2026 19:49:47 GMT
ARG VERSION=26.9.40.9
# Mon, 30 Nov 2026 19:49:47 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Mon, 30 Nov 2026 19:50:20 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.40.9 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update --error-on=any     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:50:20 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.40.9 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:50:21 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.40.9 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Mon, 30 Nov 2026 19:50:21 GMT
ENV LANG=en_US.UTF-8
# Mon, 30 Nov 2026 19:50:21 GMT
ENV TZ=UTC
# Mon, 30 Nov 2026 19:50:21 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.40.9 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Mon, 30 Nov 2026 19:50:21 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Mon, 30 Nov 2026 19:50:21 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Mon, 30 Nov 2026 19:50:21 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Mon, 30 Nov 2026 19:50:21 GMT
VOLUME [/var/lib/clickhouse]
# Mon, 30 Nov 2026 19:50:21 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Mon, 30 Nov 2026 19:50:21 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:ba082564e6605eeb2e1abc91a762985d2e8afea393433de08e798c1eee36d028`  
		Last Modified: Tue, 17 Nov 2026 10:29:03 GMT  
		Size: 30.1 MB (30069815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2cbbf5435f21ff0284ae39fee0c5402f47050c5a7f782937976d1cf11c5702c0`  
		Last Modified: Mon, 30 Nov 2026 19:50:48 GMT  
		Size: 7.5 MB (7549198 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:313e5cf281383cec4abd35d4ed9c566f188bce181acd217bba826a2abc6cb3e7`  
		Last Modified: Mon, 30 Nov 2026 19:50:52 GMT  
		Size: 258.0 MB (257979393 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:da33e276ff7786f8003eede2c7babec6345ac3a8536f4122ced8fb4663957ec3`  
		Last Modified: Mon, 30 Nov 2026 19:50:47 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ed419914999fec6a46e7b0cdc4ef50863437524504b0053c3fd4091862c25a1a`  
		Last Modified: Mon, 30 Nov 2026 19:50:47 GMT  
		Size: 865.7 KB (865747 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:73ec2db6940c2dafaeb25efaebcb12f28bb531cfd34c1740dbe9fbcc98e97abe`  
		Last Modified: Mon, 30 Nov 2026 19:50:48 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9a85447e93d4984ec1604219f6b2ddaa93d4c8f1d5e71c8f9648db5a68318137`  
		Last Modified: Mon, 30 Nov 2026 19:50:48 GMT  
		Size: 362.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:608fa9a3ed911a6b48cc777b1c2317c50d4b7e19a439527f7c530554f6c66af8`  
		Last Modified: Mon, 30 Nov 2026 19:50:49 GMT  
		Size: 3.9 KB (3902 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.9.40.9` - unknown; unknown

```console
$ docker pull clickhouse@sha256:1fa5bbc60dc3d4b2662053b5d14e99518b365bec4ea343ced75ce562151909b1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.2 KB (27171 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8ebdbe91a68dec4efa13da613cf387938e647d3846e6429ead609760d61742b2`

```dockerfile
```

-	Layers:
	-	`sha256:e91f1e500eb881379e410f82f79baf3e1e9ab364a59b5284b9dfb01120301963`  
		Last Modified: Mon, 30 Nov 2026 19:50:47 GMT  
		Size: 27.2 KB (27171 bytes)  
		MIME: application/vnd.in-toto+json

### `clickhouse:26.9.40.9` - linux; arm64 variant v8

```console
$ docker pull clickhouse@sha256:419e4cd637fb89ac68eb760d692c47dd8b5737f9f85319f9440f51099880ceff
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **273.1 MB (273138036 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:73cac6230274745785d7fd27229d5ea7958b7b6f3caca0e3e8e21276fd7e1971`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Tue, 17 Nov 2026 09:19:59 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:19:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:19:59 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:20:01 GMT
ADD file:6bce4fdebb10a8b24e53d16e55018c30492d5ee28cb2fef5f2d3c884f6604f00 in / 
# Tue, 17 Nov 2026 09:20:01 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 19:48:29 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Mon, 30 Nov 2026 19:48:29 GMT
ARG apt_archive=http://archive.ubuntu.com
# Mon, 30 Nov 2026 19:48:29 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Mon, 30 Nov 2026 19:48:29 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Mon, 30 Nov 2026 19:48:29 GMT
ARG REPO_CHANNEL=stable
# Mon, 30 Nov 2026 19:48:29 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Mon, 30 Nov 2026 19:48:29 GMT
ARG VERSION=26.9.40.9
# Mon, 30 Nov 2026 19:48:29 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Mon, 30 Nov 2026 19:49:03 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.40.9 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update --error-on=any     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:49:03 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.40.9 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:49:04 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.40.9 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Mon, 30 Nov 2026 19:49:04 GMT
ENV LANG=en_US.UTF-8
# Mon, 30 Nov 2026 19:49:04 GMT
ENV TZ=UTC
# Mon, 30 Nov 2026 19:49:04 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.40.9 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Mon, 30 Nov 2026 19:49:04 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Mon, 30 Nov 2026 19:49:04 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Mon, 30 Nov 2026 19:49:04 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Mon, 30 Nov 2026 19:49:04 GMT
VOLUME [/var/lib/clickhouse]
# Mon, 30 Nov 2026 19:49:04 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Mon, 30 Nov 2026 19:49:04 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:f74d428f3a50d80794f319eb7946ab24cf864bf8f7b5ce874517630417932f0c`  
		Last Modified: Tue, 17 Nov 2026 10:29:10 GMT  
		Size: 28.0 MB (28001401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48a212dff4b6c4e963a6c992b0748688dec7d83228d2dcef51bab64542e3cdd4`  
		Last Modified: Mon, 30 Nov 2026 19:49:27 GMT  
		Size: 7.5 MB (7532174 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e92ce63c6d3a1342da8e4a51fb4c62185de57ef6f4831d670ddfc64158369b99`  
		Last Modified: Mon, 30 Nov 2026 19:49:31 GMT  
		Size: 236.7 MB (236734149 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2dad28cf5bc0949c6de084b62a141079122a1e83befed6d2727123ad9b137700`  
		Last Modified: Mon, 30 Nov 2026 19:49:26 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5a7a22da2dd907f4f19624244fd3a8c7cae86ced3feadafcb6055e75fb10b251`  
		Last Modified: Mon, 30 Nov 2026 19:49:26 GMT  
		Size: 865.7 KB (865749 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e71932f297d239639a12b1356f3b758ebe56e59c8d3190631be2949078caa250`  
		Last Modified: Mon, 30 Nov 2026 19:49:27 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dc22e5b02a26932d022fdbd80bf7bac8ca4503f9d26c1ba0ae0fca2db46a905d`  
		Last Modified: Mon, 30 Nov 2026 19:49:28 GMT  
		Size: 359.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c656cb97773affc1335ce7f1fb780edd856cc37dee62d3c39e00da791e7feea2`  
		Last Modified: Mon, 30 Nov 2026 19:49:28 GMT  
		Size: 3.9 KB (3902 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.9.40.9` - unknown; unknown

```console
$ docker pull clickhouse@sha256:b50f02199f0e5c5e6cf3e6146d82ab98442ab99d380465e2360ad810512782dd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.4 KB (27360 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b7b38a2543a11a86859202c4eccb693d825a6e6ebb0c0290f15b46aa4277d452`

```dockerfile
```

-	Layers:
	-	`sha256:97356b595db13a3a83460023a48c17eead50c0a9a6ad5490e5b5ad8bef5acfcb`  
		Last Modified: Mon, 30 Nov 2026 19:49:26 GMT  
		Size: 27.4 KB (27360 bytes)  
		MIME: application/vnd.in-toto+json

## `clickhouse:26.9.40.9-jammy`

```console
$ docker pull clickhouse@sha256:1fd81c671dfb0fc8e4dee1d5a7e2b90dd37bbdec2a66b4260624edfd804a49a1
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `clickhouse:26.9.40.9-jammy` - linux; amd64

```console
$ docker pull clickhouse@sha256:daabc8a5ce75f95e361a570f2b07ef2381daba835821722ec0e58f389d6322c2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **296.5 MB (296468719 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bc3ef257358c6cc63f478b4ef0ff39701ab1cd81c3403d185f122d587f453674`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Tue, 17 Nov 2026 09:18:24 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:18:24 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:18:24 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:18:27 GMT
ADD file:577abcbf057cdd5d520b6dbfa56d772c9fb1fa3dd63cb6db8942d63dfc9d902b in / 
# Tue, 17 Nov 2026 09:18:27 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 19:49:47 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Mon, 30 Nov 2026 19:49:47 GMT
ARG apt_archive=http://archive.ubuntu.com
# Mon, 30 Nov 2026 19:49:47 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Mon, 30 Nov 2026 19:49:47 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Mon, 30 Nov 2026 19:49:47 GMT
ARG REPO_CHANNEL=stable
# Mon, 30 Nov 2026 19:49:47 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Mon, 30 Nov 2026 19:49:47 GMT
ARG VERSION=26.9.40.9
# Mon, 30 Nov 2026 19:49:47 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Mon, 30 Nov 2026 19:50:20 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.40.9 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update --error-on=any     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:50:20 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.40.9 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:50:21 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.40.9 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Mon, 30 Nov 2026 19:50:21 GMT
ENV LANG=en_US.UTF-8
# Mon, 30 Nov 2026 19:50:21 GMT
ENV TZ=UTC
# Mon, 30 Nov 2026 19:50:21 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.40.9 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Mon, 30 Nov 2026 19:50:21 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Mon, 30 Nov 2026 19:50:21 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Mon, 30 Nov 2026 19:50:21 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Mon, 30 Nov 2026 19:50:21 GMT
VOLUME [/var/lib/clickhouse]
# Mon, 30 Nov 2026 19:50:21 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Mon, 30 Nov 2026 19:50:21 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:ba082564e6605eeb2e1abc91a762985d2e8afea393433de08e798c1eee36d028`  
		Last Modified: Tue, 17 Nov 2026 10:29:03 GMT  
		Size: 30.1 MB (30069815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2cbbf5435f21ff0284ae39fee0c5402f47050c5a7f782937976d1cf11c5702c0`  
		Last Modified: Mon, 30 Nov 2026 19:50:48 GMT  
		Size: 7.5 MB (7549198 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:313e5cf281383cec4abd35d4ed9c566f188bce181acd217bba826a2abc6cb3e7`  
		Last Modified: Mon, 30 Nov 2026 19:50:52 GMT  
		Size: 258.0 MB (257979393 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:da33e276ff7786f8003eede2c7babec6345ac3a8536f4122ced8fb4663957ec3`  
		Last Modified: Mon, 30 Nov 2026 19:50:47 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ed419914999fec6a46e7b0cdc4ef50863437524504b0053c3fd4091862c25a1a`  
		Last Modified: Mon, 30 Nov 2026 19:50:47 GMT  
		Size: 865.7 KB (865747 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:73ec2db6940c2dafaeb25efaebcb12f28bb531cfd34c1740dbe9fbcc98e97abe`  
		Last Modified: Mon, 30 Nov 2026 19:50:48 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9a85447e93d4984ec1604219f6b2ddaa93d4c8f1d5e71c8f9648db5a68318137`  
		Last Modified: Mon, 30 Nov 2026 19:50:48 GMT  
		Size: 362.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:608fa9a3ed911a6b48cc777b1c2317c50d4b7e19a439527f7c530554f6c66af8`  
		Last Modified: Mon, 30 Nov 2026 19:50:49 GMT  
		Size: 3.9 KB (3902 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.9.40.9-jammy` - unknown; unknown

```console
$ docker pull clickhouse@sha256:1fa5bbc60dc3d4b2662053b5d14e99518b365bec4ea343ced75ce562151909b1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.2 KB (27171 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8ebdbe91a68dec4efa13da613cf387938e647d3846e6429ead609760d61742b2`

```dockerfile
```

-	Layers:
	-	`sha256:e91f1e500eb881379e410f82f79baf3e1e9ab364a59b5284b9dfb01120301963`  
		Last Modified: Mon, 30 Nov 2026 19:50:47 GMT  
		Size: 27.2 KB (27171 bytes)  
		MIME: application/vnd.in-toto+json

### `clickhouse:26.9.40.9-jammy` - linux; arm64 variant v8

```console
$ docker pull clickhouse@sha256:419e4cd637fb89ac68eb760d692c47dd8b5737f9f85319f9440f51099880ceff
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **273.1 MB (273138036 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:73cac6230274745785d7fd27229d5ea7958b7b6f3caca0e3e8e21276fd7e1971`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Tue, 17 Nov 2026 09:19:59 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:19:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:19:59 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:20:01 GMT
ADD file:6bce4fdebb10a8b24e53d16e55018c30492d5ee28cb2fef5f2d3c884f6604f00 in / 
# Tue, 17 Nov 2026 09:20:01 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 19:48:29 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Mon, 30 Nov 2026 19:48:29 GMT
ARG apt_archive=http://archive.ubuntu.com
# Mon, 30 Nov 2026 19:48:29 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Mon, 30 Nov 2026 19:48:29 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Mon, 30 Nov 2026 19:48:29 GMT
ARG REPO_CHANNEL=stable
# Mon, 30 Nov 2026 19:48:29 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Mon, 30 Nov 2026 19:48:29 GMT
ARG VERSION=26.9.40.9
# Mon, 30 Nov 2026 19:48:29 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Mon, 30 Nov 2026 19:49:03 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.40.9 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update --error-on=any     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:49:03 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.40.9 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:49:04 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.40.9 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Mon, 30 Nov 2026 19:49:04 GMT
ENV LANG=en_US.UTF-8
# Mon, 30 Nov 2026 19:49:04 GMT
ENV TZ=UTC
# Mon, 30 Nov 2026 19:49:04 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.40.9 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Mon, 30 Nov 2026 19:49:04 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Mon, 30 Nov 2026 19:49:04 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Mon, 30 Nov 2026 19:49:04 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Mon, 30 Nov 2026 19:49:04 GMT
VOLUME [/var/lib/clickhouse]
# Mon, 30 Nov 2026 19:49:04 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Mon, 30 Nov 2026 19:49:04 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:f74d428f3a50d80794f319eb7946ab24cf864bf8f7b5ce874517630417932f0c`  
		Last Modified: Tue, 17 Nov 2026 10:29:10 GMT  
		Size: 28.0 MB (28001401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48a212dff4b6c4e963a6c992b0748688dec7d83228d2dcef51bab64542e3cdd4`  
		Last Modified: Mon, 30 Nov 2026 19:49:27 GMT  
		Size: 7.5 MB (7532174 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e92ce63c6d3a1342da8e4a51fb4c62185de57ef6f4831d670ddfc64158369b99`  
		Last Modified: Mon, 30 Nov 2026 19:49:31 GMT  
		Size: 236.7 MB (236734149 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2dad28cf5bc0949c6de084b62a141079122a1e83befed6d2727123ad9b137700`  
		Last Modified: Mon, 30 Nov 2026 19:49:26 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5a7a22da2dd907f4f19624244fd3a8c7cae86ced3feadafcb6055e75fb10b251`  
		Last Modified: Mon, 30 Nov 2026 19:49:26 GMT  
		Size: 865.7 KB (865749 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e71932f297d239639a12b1356f3b758ebe56e59c8d3190631be2949078caa250`  
		Last Modified: Mon, 30 Nov 2026 19:49:27 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dc22e5b02a26932d022fdbd80bf7bac8ca4503f9d26c1ba0ae0fca2db46a905d`  
		Last Modified: Mon, 30 Nov 2026 19:49:28 GMT  
		Size: 359.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c656cb97773affc1335ce7f1fb780edd856cc37dee62d3c39e00da791e7feea2`  
		Last Modified: Mon, 30 Nov 2026 19:49:28 GMT  
		Size: 3.9 KB (3902 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.9.40.9-jammy` - unknown; unknown

```console
$ docker pull clickhouse@sha256:b50f02199f0e5c5e6cf3e6146d82ab98442ab99d380465e2360ad810512782dd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.4 KB (27360 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b7b38a2543a11a86859202c4eccb693d825a6e6ebb0c0290f15b46aa4277d452`

```dockerfile
```

-	Layers:
	-	`sha256:97356b595db13a3a83460023a48c17eead50c0a9a6ad5490e5b5ad8bef5acfcb`  
		Last Modified: Mon, 30 Nov 2026 19:49:26 GMT  
		Size: 27.4 KB (27360 bytes)  
		MIME: application/vnd.in-toto+json

## `clickhouse:jammy`

```console
$ docker pull clickhouse@sha256:69c9c2981d3323ebdca513e4d78eb92b6b92abdcca305f9855ef639424790a64
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `clickhouse:jammy` - linux; amd64

```console
$ docker pull clickhouse@sha256:3321880203d7e89b06c7bcae40aa5181cce2177c6203ef2d3fb65a01bf75436c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **301.3 MB (301260310 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bdf41d0c7d42cb4f24414b8aa6022935d52af0c05b501d735a768bbb58c41dd3`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Tue, 17 Nov 2026 09:18:24 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:18:24 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:18:24 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:18:27 GMT
ADD file:577abcbf057cdd5d520b6dbfa56d772c9fb1fa3dd63cb6db8942d63dfc9d902b in / 
# Tue, 17 Nov 2026 09:18:27 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 19:49:46 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Mon, 30 Nov 2026 19:49:46 GMT
ARG apt_archive=http://archive.ubuntu.com
# Mon, 30 Nov 2026 19:49:46 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Mon, 30 Nov 2026 19:49:46 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN apt_update() { apt-get update --error-on=any || { sed -i -e "s|${apt_archive}|http://archive.ubuntu.com|g" -e "s|${apt_ports_archive}|http://ports.ubuntu.com|g" /etc/apt/sources.list && apt-get update --error-on=any; }; }     && sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt_update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Mon, 30 Nov 2026 19:49:46 GMT
ARG REPO_CHANNEL=stable
# Mon, 30 Nov 2026 19:49:46 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Mon, 30 Nov 2026 19:49:46 GMT
ARG VERSION=26.11.3.10
# Mon, 30 Nov 2026 19:49:46 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Mon, 30 Nov 2026 19:50:13 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.3.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local --tmp -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt_update() { apt-get update --error-on=any || { sed -i -e "s|${apt_archive}|http://archive.ubuntu.com|g" -e "s|${apt_ports_archive}|http://ports.ubuntu.com|g" /etc/apt/sources.list && apt-get update --error-on=any; }; }     ; apt_update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt_update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:50:14 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.3.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local --tmp -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:50:15 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.3.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Mon, 30 Nov 2026 19:50:15 GMT
ENV LANG=en_US.UTF-8
# Mon, 30 Nov 2026 19:50:15 GMT
ENV TZ=UTC
# Mon, 30 Nov 2026 19:50:15 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.3.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Mon, 30 Nov 2026 19:50:15 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Mon, 30 Nov 2026 19:50:15 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Mon, 30 Nov 2026 19:50:15 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Mon, 30 Nov 2026 19:50:15 GMT
VOLUME [/var/lib/clickhouse]
# Mon, 30 Nov 2026 19:50:15 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Mon, 30 Nov 2026 19:50:15 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:ba082564e6605eeb2e1abc91a762985d2e8afea393433de08e798c1eee36d028`  
		Last Modified: Tue, 17 Nov 2026 10:29:03 GMT  
		Size: 30.1 MB (30069815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:681a43eb3f28b56d734563d6ab8ede05be408e435b2088a7e1cc2a7d2655694d`  
		Last Modified: Mon, 30 Nov 2026 19:50:41 GMT  
		Size: 7.5 MB (7549089 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:761e4917eb5e41aa035701c233b5ca53f53c26699ed3d8669146efc63446a3f3`  
		Last Modified: Mon, 30 Nov 2026 19:50:46 GMT  
		Size: 262.8 MB (262771090 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9fc977b43bfcad86904a3b76af5c4f355d33512429c78cd9d4853dddb3d668aa`  
		Last Modified: Mon, 30 Nov 2026 19:50:41 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b5ba3e364a66ca722930037a5b7a8667893b42fa522261ef7dab7414f57d8855`  
		Last Modified: Mon, 30 Nov 2026 19:50:41 GMT  
		Size: 865.8 KB (865750 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:415c70d31d6e5941d6b2186ea92dbde166eed362193aeadbf517ce7245617ba7`  
		Last Modified: Mon, 30 Nov 2026 19:50:42 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b16ec05add6f9abeb44d68977585149c7e0085f51a1cd48417a01d7a3085e812`  
		Last Modified: Mon, 30 Nov 2026 19:50:42 GMT  
		Size: 362.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ede61c01b5d095649bb66a196b7422080a3c64aa2597bfeb572bf82d70311a59`  
		Last Modified: Mon, 30 Nov 2026 19:50:42 GMT  
		Size: 3.9 KB (3902 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:jammy` - unknown; unknown

```console
$ docker pull clickhouse@sha256:c0b8a97dff6b5676cd65e9a23a2647dd278d879692603cb67347bdfc9344fc6b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **29.3 KB (29275 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1226310a19695a770f41e5f842dbc9c97009fc6acbabf770910bb2ccba1b4bc4`

```dockerfile
```

-	Layers:
	-	`sha256:27146ed7deb5d170b174481fab6ce92ec61cf006a4e0a4bd9b6a3eba59334ec6`  
		Last Modified: Mon, 30 Nov 2026 19:50:41 GMT  
		Size: 29.3 KB (29275 bytes)  
		MIME: application/vnd.in-toto+json

### `clickhouse:jammy` - linux; arm64 variant v8

```console
$ docker pull clickhouse@sha256:b46e214dca038a255f039befaef9f1d135da1190eee9344105934b5036c444bd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **273.8 MB (273765197 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e5f1e40673976e25825d52a02dc8215186a17e6358ff36d51e45f13e599c228e`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Tue, 17 Nov 2026 09:19:59 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:19:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:19:59 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:20:01 GMT
ADD file:6bce4fdebb10a8b24e53d16e55018c30492d5ee28cb2fef5f2d3c884f6604f00 in / 
# Tue, 17 Nov 2026 09:20:01 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 19:48:24 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Mon, 30 Nov 2026 19:48:24 GMT
ARG apt_archive=http://archive.ubuntu.com
# Mon, 30 Nov 2026 19:48:24 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Mon, 30 Nov 2026 19:48:24 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN apt_update() { apt-get update --error-on=any || { sed -i -e "s|${apt_archive}|http://archive.ubuntu.com|g" -e "s|${apt_ports_archive}|http://ports.ubuntu.com|g" /etc/apt/sources.list && apt-get update --error-on=any; }; }     && sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt_update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Mon, 30 Nov 2026 19:48:24 GMT
ARG REPO_CHANNEL=stable
# Mon, 30 Nov 2026 19:48:24 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Mon, 30 Nov 2026 19:48:24 GMT
ARG VERSION=26.11.3.10
# Mon, 30 Nov 2026 19:48:24 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Mon, 30 Nov 2026 19:48:57 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.3.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local --tmp -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt_update() { apt-get update --error-on=any || { sed -i -e "s|${apt_archive}|http://archive.ubuntu.com|g" -e "s|${apt_ports_archive}|http://ports.ubuntu.com|g" /etc/apt/sources.list && apt-get update --error-on=any; }; }     ; apt_update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt_update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:48:57 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.3.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local --tmp -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:48:58 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.3.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Mon, 30 Nov 2026 19:48:58 GMT
ENV LANG=en_US.UTF-8
# Mon, 30 Nov 2026 19:48:58 GMT
ENV TZ=UTC
# Mon, 30 Nov 2026 19:48:58 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.3.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Mon, 30 Nov 2026 19:48:58 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Mon, 30 Nov 2026 19:48:58 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Mon, 30 Nov 2026 19:48:58 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Mon, 30 Nov 2026 19:48:58 GMT
VOLUME [/var/lib/clickhouse]
# Mon, 30 Nov 2026 19:48:58 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Mon, 30 Nov 2026 19:48:58 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:f74d428f3a50d80794f319eb7946ab24cf864bf8f7b5ce874517630417932f0c`  
		Last Modified: Tue, 17 Nov 2026 10:29:10 GMT  
		Size: 28.0 MB (28001401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6bde6b6db50bd3fd88e87ddafcb17a28175e6ccb5a3902dcc09abddbdebc9fae`  
		Last Modified: Mon, 30 Nov 2026 19:49:18 GMT  
		Size: 7.5 MB (7532184 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:94aa11154eca144d7ceccda4097a81896084c42f4a6550882eba56bf3ca50aef`  
		Last Modified: Mon, 30 Nov 2026 19:49:22 GMT  
		Size: 237.4 MB (237361293 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6bcbef8ecafba0bb3ecd94bc7d1c4ed51c235a8ddc560fbb718b888b95b7a9a3`  
		Last Modified: Mon, 30 Nov 2026 19:49:17 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4fe5d6d0b9a8634364d5ba63f916954468d9322547d0e201747f2d0a3ad335b1`  
		Last Modified: Mon, 30 Nov 2026 19:49:17 GMT  
		Size: 865.8 KB (865752 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d663254c1972000082c93ada7e48a06e40958780cf782acbaf159f88899eeefa`  
		Last Modified: Mon, 30 Nov 2026 19:49:19 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9ac6e8311e2308ecf9dff69370ffc4f4c1675ce110368fdf0bc8141ab10fc6ba`  
		Last Modified: Mon, 30 Nov 2026 19:49:19 GMT  
		Size: 364.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0de2f0a2b3fdd2d2052a7b5486d2688e026a5e43ec9864f855547bf80f7b970f`  
		Last Modified: Mon, 30 Nov 2026 19:49:19 GMT  
		Size: 3.9 KB (3901 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:jammy` - unknown; unknown

```console
$ docker pull clickhouse@sha256:ade1113b5aeec3def6792065dbb94191f97a84f576166cb764f8eab996bf2936
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **29.5 KB (29486 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fc0489810cc20e523cce07e4edf88fff9b24aa9fcee9967d35adf3718332a7bb`

```dockerfile
```

-	Layers:
	-	`sha256:5139fb7209916d9ae669bd2ca93b676d4d1335e82a2b4013853809a525cc643a`  
		Last Modified: Mon, 30 Nov 2026 19:49:17 GMT  
		Size: 29.5 KB (29486 bytes)  
		MIME: application/vnd.in-toto+json

## `clickhouse:latest`

```console
$ docker pull clickhouse@sha256:69c9c2981d3323ebdca513e4d78eb92b6b92abdcca305f9855ef639424790a64
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `clickhouse:latest` - linux; amd64

```console
$ docker pull clickhouse@sha256:3321880203d7e89b06c7bcae40aa5181cce2177c6203ef2d3fb65a01bf75436c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **301.3 MB (301260310 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bdf41d0c7d42cb4f24414b8aa6022935d52af0c05b501d735a768bbb58c41dd3`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Tue, 17 Nov 2026 09:18:24 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:18:24 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:18:24 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:18:27 GMT
ADD file:577abcbf057cdd5d520b6dbfa56d772c9fb1fa3dd63cb6db8942d63dfc9d902b in / 
# Tue, 17 Nov 2026 09:18:27 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 19:49:46 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Mon, 30 Nov 2026 19:49:46 GMT
ARG apt_archive=http://archive.ubuntu.com
# Mon, 30 Nov 2026 19:49:46 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Mon, 30 Nov 2026 19:49:46 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN apt_update() { apt-get update --error-on=any || { sed -i -e "s|${apt_archive}|http://archive.ubuntu.com|g" -e "s|${apt_ports_archive}|http://ports.ubuntu.com|g" /etc/apt/sources.list && apt-get update --error-on=any; }; }     && sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt_update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Mon, 30 Nov 2026 19:49:46 GMT
ARG REPO_CHANNEL=stable
# Mon, 30 Nov 2026 19:49:46 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Mon, 30 Nov 2026 19:49:46 GMT
ARG VERSION=26.11.3.10
# Mon, 30 Nov 2026 19:49:46 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Mon, 30 Nov 2026 19:50:13 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.3.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local --tmp -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt_update() { apt-get update --error-on=any || { sed -i -e "s|${apt_archive}|http://archive.ubuntu.com|g" -e "s|${apt_ports_archive}|http://ports.ubuntu.com|g" /etc/apt/sources.list && apt-get update --error-on=any; }; }     ; apt_update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt_update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:50:14 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.3.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local --tmp -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:50:15 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.3.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Mon, 30 Nov 2026 19:50:15 GMT
ENV LANG=en_US.UTF-8
# Mon, 30 Nov 2026 19:50:15 GMT
ENV TZ=UTC
# Mon, 30 Nov 2026 19:50:15 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.3.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Mon, 30 Nov 2026 19:50:15 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Mon, 30 Nov 2026 19:50:15 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Mon, 30 Nov 2026 19:50:15 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Mon, 30 Nov 2026 19:50:15 GMT
VOLUME [/var/lib/clickhouse]
# Mon, 30 Nov 2026 19:50:15 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Mon, 30 Nov 2026 19:50:15 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:ba082564e6605eeb2e1abc91a762985d2e8afea393433de08e798c1eee36d028`  
		Last Modified: Tue, 17 Nov 2026 10:29:03 GMT  
		Size: 30.1 MB (30069815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:681a43eb3f28b56d734563d6ab8ede05be408e435b2088a7e1cc2a7d2655694d`  
		Last Modified: Mon, 30 Nov 2026 19:50:41 GMT  
		Size: 7.5 MB (7549089 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:761e4917eb5e41aa035701c233b5ca53f53c26699ed3d8669146efc63446a3f3`  
		Last Modified: Mon, 30 Nov 2026 19:50:46 GMT  
		Size: 262.8 MB (262771090 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9fc977b43bfcad86904a3b76af5c4f355d33512429c78cd9d4853dddb3d668aa`  
		Last Modified: Mon, 30 Nov 2026 19:50:41 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b5ba3e364a66ca722930037a5b7a8667893b42fa522261ef7dab7414f57d8855`  
		Last Modified: Mon, 30 Nov 2026 19:50:41 GMT  
		Size: 865.8 KB (865750 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:415c70d31d6e5941d6b2186ea92dbde166eed362193aeadbf517ce7245617ba7`  
		Last Modified: Mon, 30 Nov 2026 19:50:42 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b16ec05add6f9abeb44d68977585149c7e0085f51a1cd48417a01d7a3085e812`  
		Last Modified: Mon, 30 Nov 2026 19:50:42 GMT  
		Size: 362.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ede61c01b5d095649bb66a196b7422080a3c64aa2597bfeb572bf82d70311a59`  
		Last Modified: Mon, 30 Nov 2026 19:50:42 GMT  
		Size: 3.9 KB (3902 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:latest` - unknown; unknown

```console
$ docker pull clickhouse@sha256:c0b8a97dff6b5676cd65e9a23a2647dd278d879692603cb67347bdfc9344fc6b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **29.3 KB (29275 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1226310a19695a770f41e5f842dbc9c97009fc6acbabf770910bb2ccba1b4bc4`

```dockerfile
```

-	Layers:
	-	`sha256:27146ed7deb5d170b174481fab6ce92ec61cf006a4e0a4bd9b6a3eba59334ec6`  
		Last Modified: Mon, 30 Nov 2026 19:50:41 GMT  
		Size: 29.3 KB (29275 bytes)  
		MIME: application/vnd.in-toto+json

### `clickhouse:latest` - linux; arm64 variant v8

```console
$ docker pull clickhouse@sha256:b46e214dca038a255f039befaef9f1d135da1190eee9344105934b5036c444bd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **273.8 MB (273765197 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e5f1e40673976e25825d52a02dc8215186a17e6358ff36d51e45f13e599c228e`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Tue, 17 Nov 2026 09:19:59 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:19:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:19:59 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:20:01 GMT
ADD file:6bce4fdebb10a8b24e53d16e55018c30492d5ee28cb2fef5f2d3c884f6604f00 in / 
# Tue, 17 Nov 2026 09:20:01 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 19:48:24 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Mon, 30 Nov 2026 19:48:24 GMT
ARG apt_archive=http://archive.ubuntu.com
# Mon, 30 Nov 2026 19:48:24 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Mon, 30 Nov 2026 19:48:24 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN apt_update() { apt-get update --error-on=any || { sed -i -e "s|${apt_archive}|http://archive.ubuntu.com|g" -e "s|${apt_ports_archive}|http://ports.ubuntu.com|g" /etc/apt/sources.list && apt-get update --error-on=any; }; }     && sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt_update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Mon, 30 Nov 2026 19:48:24 GMT
ARG REPO_CHANNEL=stable
# Mon, 30 Nov 2026 19:48:24 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Mon, 30 Nov 2026 19:48:24 GMT
ARG VERSION=26.11.3.10
# Mon, 30 Nov 2026 19:48:24 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Mon, 30 Nov 2026 19:48:57 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.3.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local --tmp -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt_update() { apt-get update --error-on=any || { sed -i -e "s|${apt_archive}|http://archive.ubuntu.com|g" -e "s|${apt_ports_archive}|http://ports.ubuntu.com|g" /etc/apt/sources.list && apt-get update --error-on=any; }; }     ; apt_update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt_update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:48:57 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.3.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local --tmp -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:48:58 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.3.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Mon, 30 Nov 2026 19:48:58 GMT
ENV LANG=en_US.UTF-8
# Mon, 30 Nov 2026 19:48:58 GMT
ENV TZ=UTC
# Mon, 30 Nov 2026 19:48:58 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.3.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Mon, 30 Nov 2026 19:48:58 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Mon, 30 Nov 2026 19:48:58 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Mon, 30 Nov 2026 19:48:58 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Mon, 30 Nov 2026 19:48:58 GMT
VOLUME [/var/lib/clickhouse]
# Mon, 30 Nov 2026 19:48:58 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Mon, 30 Nov 2026 19:48:58 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:f74d428f3a50d80794f319eb7946ab24cf864bf8f7b5ce874517630417932f0c`  
		Last Modified: Tue, 17 Nov 2026 10:29:10 GMT  
		Size: 28.0 MB (28001401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6bde6b6db50bd3fd88e87ddafcb17a28175e6ccb5a3902dcc09abddbdebc9fae`  
		Last Modified: Mon, 30 Nov 2026 19:49:18 GMT  
		Size: 7.5 MB (7532184 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:94aa11154eca144d7ceccda4097a81896084c42f4a6550882eba56bf3ca50aef`  
		Last Modified: Mon, 30 Nov 2026 19:49:22 GMT  
		Size: 237.4 MB (237361293 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6bcbef8ecafba0bb3ecd94bc7d1c4ed51c235a8ddc560fbb718b888b95b7a9a3`  
		Last Modified: Mon, 30 Nov 2026 19:49:17 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4fe5d6d0b9a8634364d5ba63f916954468d9322547d0e201747f2d0a3ad335b1`  
		Last Modified: Mon, 30 Nov 2026 19:49:17 GMT  
		Size: 865.8 KB (865752 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d663254c1972000082c93ada7e48a06e40958780cf782acbaf159f88899eeefa`  
		Last Modified: Mon, 30 Nov 2026 19:49:19 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9ac6e8311e2308ecf9dff69370ffc4f4c1675ce110368fdf0bc8141ab10fc6ba`  
		Last Modified: Mon, 30 Nov 2026 19:49:19 GMT  
		Size: 364.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0de2f0a2b3fdd2d2052a7b5486d2688e026a5e43ec9864f855547bf80f7b970f`  
		Last Modified: Mon, 30 Nov 2026 19:49:19 GMT  
		Size: 3.9 KB (3901 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:latest` - unknown; unknown

```console
$ docker pull clickhouse@sha256:ade1113b5aeec3def6792065dbb94191f97a84f576166cb764f8eab996bf2936
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **29.5 KB (29486 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fc0489810cc20e523cce07e4edf88fff9b24aa9fcee9967d35adf3718332a7bb`

```dockerfile
```

-	Layers:
	-	`sha256:5139fb7209916d9ae669bd2ca93b676d4d1335e82a2b4013853809a525cc643a`  
		Last Modified: Mon, 30 Nov 2026 19:49:17 GMT  
		Size: 29.5 KB (29486 bytes)  
		MIME: application/vnd.in-toto+json

## `clickhouse:lts`

```console
$ docker pull clickhouse@sha256:09e3201a88fb817781d35881d194f7b84dd7fb209db7d273f62f74468a690eaf
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `clickhouse:lts` - linux; amd64

```console
$ docker pull clickhouse@sha256:6eebe52005e8c3600cd48666af30bc1706136b5fc565d89700f0649008f2e9a7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **280.9 MB (280863811 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e1b6394f90ee896b5ec157c5fd258937b5375de788b15fe1f595a8ea6adfde68`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Tue, 17 Nov 2026 09:18:24 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:18:24 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:18:24 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:18:27 GMT
ADD file:577abcbf057cdd5d520b6dbfa56d772c9fb1fa3dd63cb6db8942d63dfc9d902b in / 
# Tue, 17 Nov 2026 09:18:27 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 19:49:50 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Mon, 30 Nov 2026 19:49:50 GMT
ARG apt_archive=http://archive.ubuntu.com
# Mon, 30 Nov 2026 19:49:50 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Mon, 30 Nov 2026 19:49:50 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Mon, 30 Nov 2026 19:49:50 GMT
ARG REPO_CHANNEL=stable
# Mon, 30 Nov 2026 19:49:50 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Mon, 30 Nov 2026 19:49:50 GMT
ARG VERSION=26.8.48.11
# Mon, 30 Nov 2026 19:49:50 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Mon, 30 Nov 2026 19:50:16 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.48.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:50:16 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.48.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:50:17 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.48.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Mon, 30 Nov 2026 19:50:17 GMT
ENV LANG=en_US.UTF-8
# Mon, 30 Nov 2026 19:50:17 GMT
ENV TZ=UTC
# Mon, 30 Nov 2026 19:50:17 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.48.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Mon, 30 Nov 2026 19:50:17 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Mon, 30 Nov 2026 19:50:17 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Mon, 30 Nov 2026 19:50:17 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Mon, 30 Nov 2026 19:50:17 GMT
VOLUME [/var/lib/clickhouse]
# Mon, 30 Nov 2026 19:50:17 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Mon, 30 Nov 2026 19:50:17 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:ba082564e6605eeb2e1abc91a762985d2e8afea393433de08e798c1eee36d028`  
		Last Modified: Tue, 17 Nov 2026 10:29:03 GMT  
		Size: 30.1 MB (30069815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7b5228289139b340ac69973121e96f2b906edeaf6d83fffd8143f140ad38b9a8`  
		Last Modified: Mon, 30 Nov 2026 19:50:43 GMT  
		Size: 7.5 MB (7549144 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d3b07734012363f62bb505b8fd2300528744eab1abb85e248d17467c93d62572`  
		Last Modified: Mon, 30 Nov 2026 19:50:48 GMT  
		Size: 242.4 MB (242374804 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a90cdee0348c66026cf8af02d8970f38e1a4f2156b67c65cfbd53369374e4f67`  
		Last Modified: Mon, 30 Nov 2026 19:50:43 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e32bd497fe6cfa71f6abe09b1ef3ab4013db3954b3337ca485531c92197c0e55`  
		Last Modified: Mon, 30 Nov 2026 19:50:43 GMT  
		Size: 865.7 KB (865747 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a009de01a900a0fd6cd30b286830d6056000060eab8a949fe5b5adc3c5850da4`  
		Last Modified: Mon, 30 Nov 2026 19:50:44 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:337c891a3898eb63e581525d0e491d050166b28649cb894b3c87fa3173c3d79b`  
		Last Modified: Mon, 30 Nov 2026 19:50:44 GMT  
		Size: 361.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:97e3dc4f51420f0505857680a824637b7c10175d82e19ce3864d212e75200b3e`  
		Last Modified: Mon, 30 Nov 2026 19:50:44 GMT  
		Size: 3.6 KB (3638 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:lts` - unknown; unknown

```console
$ docker pull clickhouse@sha256:bcc82a18d3628f4df47cc5edc99e2816a5f4de7f06702db6ac2263305929e394
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.4 KB (27366 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3a6d533f5dfa2880586ca38c111f68e28bd30bb4c4d4aa9a2e17e055edcf88b8`

```dockerfile
```

-	Layers:
	-	`sha256:d80e7307d8ec86fc1bce694dff81951f103ca3a68e9e5b476b0b4fc705ebb863`  
		Last Modified: Mon, 30 Nov 2026 19:50:42 GMT  
		Size: 27.4 KB (27366 bytes)  
		MIME: application/vnd.in-toto+json

### `clickhouse:lts` - linux; arm64 variant v8

```console
$ docker pull clickhouse@sha256:2e4b3601f027c56c1c83d444aef5ea4178e27f94bd136f8ec48521190275d1e6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **263.3 MB (263346073 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e1fefc8df3cdef07cfe574ec5273874048b01207eb9f74fb7253233b86d0a953`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Tue, 17 Nov 2026 09:19:59 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:19:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:19:59 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:20:01 GMT
ADD file:6bce4fdebb10a8b24e53d16e55018c30492d5ee28cb2fef5f2d3c884f6604f00 in / 
# Tue, 17 Nov 2026 09:20:01 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 19:48:29 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Mon, 30 Nov 2026 19:48:29 GMT
ARG apt_archive=http://archive.ubuntu.com
# Mon, 30 Nov 2026 19:48:29 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Mon, 30 Nov 2026 19:48:29 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Mon, 30 Nov 2026 19:48:29 GMT
ARG REPO_CHANNEL=stable
# Mon, 30 Nov 2026 19:48:29 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Mon, 30 Nov 2026 19:48:29 GMT
ARG VERSION=26.8.48.11
# Mon, 30 Nov 2026 19:48:29 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Mon, 30 Nov 2026 19:49:04 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.48.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:49:04 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.48.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:49:06 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.48.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Mon, 30 Nov 2026 19:49:06 GMT
ENV LANG=en_US.UTF-8
# Mon, 30 Nov 2026 19:49:06 GMT
ENV TZ=UTC
# Mon, 30 Nov 2026 19:49:06 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.48.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Mon, 30 Nov 2026 19:49:06 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Mon, 30 Nov 2026 19:49:06 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Mon, 30 Nov 2026 19:49:06 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Mon, 30 Nov 2026 19:49:06 GMT
VOLUME [/var/lib/clickhouse]
# Mon, 30 Nov 2026 19:49:06 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Mon, 30 Nov 2026 19:49:06 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:f74d428f3a50d80794f319eb7946ab24cf864bf8f7b5ce874517630417932f0c`  
		Last Modified: Tue, 17 Nov 2026 10:29:10 GMT  
		Size: 28.0 MB (28001401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:30eb2dea65b194162432767c3edde6223e4ba82ff886757cb27e0081a93398f5`  
		Last Modified: Mon, 30 Nov 2026 19:49:28 GMT  
		Size: 7.5 MB (7532231 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:548aa8c6a36c48c766a9897c7486611f352e9dc1d34bc206a387643adb5fe149`  
		Last Modified: Mon, 30 Nov 2026 19:49:32 GMT  
		Size: 226.9 MB (226942388 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:71f5ed485a1a565ddf3f708b1db20d9206fc847c93999f6f0975c66dd3f896b3`  
		Last Modified: Mon, 30 Nov 2026 19:49:27 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:568e64f13986182ec0e51500725898e910325915bce4d08ac07e2aee9336bb2b`  
		Last Modified: Mon, 30 Nov 2026 19:49:28 GMT  
		Size: 865.8 KB (865752 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a44cd0d5c0f3261f360030ceb16391e4089ef0f75abea7c93e9b94cd435fe33b`  
		Last Modified: Mon, 30 Nov 2026 19:49:29 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c519c30b0786d2916829d189f009ebbbadafdee03094a91c50523929725bee92`  
		Last Modified: Mon, 30 Nov 2026 19:49:29 GMT  
		Size: 361.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8ebba3e4e2a679574832de3d5445296228934b19e72fb35dd4180381a2c33ee8`  
		Last Modified: Mon, 30 Nov 2026 19:49:29 GMT  
		Size: 3.6 KB (3638 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:lts` - unknown; unknown

```console
$ docker pull clickhouse@sha256:c4d23c1360d41811de4e042f74547635a8786b0bf8f09f2c3ece75cab5bc2a27
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.6 KB (27578 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e79066b67d9088db5b42848d313292187060cdd2fa77181f43d4f8d8329abae4`

```dockerfile
```

-	Layers:
	-	`sha256:62544e8630b85d9f8bd5d4cd41e44966af783b98865c954a82ce8d33b47d3d05`  
		Last Modified: Mon, 30 Nov 2026 19:49:28 GMT  
		Size: 27.6 KB (27578 bytes)  
		MIME: application/vnd.in-toto+json

## `clickhouse:lts-jammy`

```console
$ docker pull clickhouse@sha256:09e3201a88fb817781d35881d194f7b84dd7fb209db7d273f62f74468a690eaf
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `clickhouse:lts-jammy` - linux; amd64

```console
$ docker pull clickhouse@sha256:6eebe52005e8c3600cd48666af30bc1706136b5fc565d89700f0649008f2e9a7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **280.9 MB (280863811 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e1b6394f90ee896b5ec157c5fd258937b5375de788b15fe1f595a8ea6adfde68`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Tue, 17 Nov 2026 09:18:24 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:18:24 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:18:24 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:18:27 GMT
ADD file:577abcbf057cdd5d520b6dbfa56d772c9fb1fa3dd63cb6db8942d63dfc9d902b in / 
# Tue, 17 Nov 2026 09:18:27 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 19:49:50 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Mon, 30 Nov 2026 19:49:50 GMT
ARG apt_archive=http://archive.ubuntu.com
# Mon, 30 Nov 2026 19:49:50 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Mon, 30 Nov 2026 19:49:50 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Mon, 30 Nov 2026 19:49:50 GMT
ARG REPO_CHANNEL=stable
# Mon, 30 Nov 2026 19:49:50 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Mon, 30 Nov 2026 19:49:50 GMT
ARG VERSION=26.8.48.11
# Mon, 30 Nov 2026 19:49:50 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Mon, 30 Nov 2026 19:50:16 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.48.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:50:16 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.48.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:50:17 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.48.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Mon, 30 Nov 2026 19:50:17 GMT
ENV LANG=en_US.UTF-8
# Mon, 30 Nov 2026 19:50:17 GMT
ENV TZ=UTC
# Mon, 30 Nov 2026 19:50:17 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.48.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Mon, 30 Nov 2026 19:50:17 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Mon, 30 Nov 2026 19:50:17 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Mon, 30 Nov 2026 19:50:17 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Mon, 30 Nov 2026 19:50:17 GMT
VOLUME [/var/lib/clickhouse]
# Mon, 30 Nov 2026 19:50:17 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Mon, 30 Nov 2026 19:50:17 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:ba082564e6605eeb2e1abc91a762985d2e8afea393433de08e798c1eee36d028`  
		Last Modified: Tue, 17 Nov 2026 10:29:03 GMT  
		Size: 30.1 MB (30069815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7b5228289139b340ac69973121e96f2b906edeaf6d83fffd8143f140ad38b9a8`  
		Last Modified: Mon, 30 Nov 2026 19:50:43 GMT  
		Size: 7.5 MB (7549144 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d3b07734012363f62bb505b8fd2300528744eab1abb85e248d17467c93d62572`  
		Last Modified: Mon, 30 Nov 2026 19:50:48 GMT  
		Size: 242.4 MB (242374804 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a90cdee0348c66026cf8af02d8970f38e1a4f2156b67c65cfbd53369374e4f67`  
		Last Modified: Mon, 30 Nov 2026 19:50:43 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e32bd497fe6cfa71f6abe09b1ef3ab4013db3954b3337ca485531c92197c0e55`  
		Last Modified: Mon, 30 Nov 2026 19:50:43 GMT  
		Size: 865.7 KB (865747 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a009de01a900a0fd6cd30b286830d6056000060eab8a949fe5b5adc3c5850da4`  
		Last Modified: Mon, 30 Nov 2026 19:50:44 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:337c891a3898eb63e581525d0e491d050166b28649cb894b3c87fa3173c3d79b`  
		Last Modified: Mon, 30 Nov 2026 19:50:44 GMT  
		Size: 361.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:97e3dc4f51420f0505857680a824637b7c10175d82e19ce3864d212e75200b3e`  
		Last Modified: Mon, 30 Nov 2026 19:50:44 GMT  
		Size: 3.6 KB (3638 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:lts-jammy` - unknown; unknown

```console
$ docker pull clickhouse@sha256:bcc82a18d3628f4df47cc5edc99e2816a5f4de7f06702db6ac2263305929e394
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.4 KB (27366 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3a6d533f5dfa2880586ca38c111f68e28bd30bb4c4d4aa9a2e17e055edcf88b8`

```dockerfile
```

-	Layers:
	-	`sha256:d80e7307d8ec86fc1bce694dff81951f103ca3a68e9e5b476b0b4fc705ebb863`  
		Last Modified: Mon, 30 Nov 2026 19:50:42 GMT  
		Size: 27.4 KB (27366 bytes)  
		MIME: application/vnd.in-toto+json

### `clickhouse:lts-jammy` - linux; arm64 variant v8

```console
$ docker pull clickhouse@sha256:2e4b3601f027c56c1c83d444aef5ea4178e27f94bd136f8ec48521190275d1e6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **263.3 MB (263346073 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e1fefc8df3cdef07cfe574ec5273874048b01207eb9f74fb7253233b86d0a953`
-	Entrypoint: `["\/entrypoint.sh"]`

```dockerfile
# Tue, 17 Nov 2026 09:19:59 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:19:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:19:59 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:20:01 GMT
ADD file:6bce4fdebb10a8b24e53d16e55018c30492d5ee28cb2fef5f2d3c884f6604f00 in / 
# Tue, 17 Nov 2026 09:20:01 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 19:48:29 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Mon, 30 Nov 2026 19:48:29 GMT
ARG apt_archive=http://archive.ubuntu.com
# Mon, 30 Nov 2026 19:48:29 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Mon, 30 Nov 2026 19:48:29 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Mon, 30 Nov 2026 19:48:29 GMT
ARG REPO_CHANNEL=stable
# Mon, 30 Nov 2026 19:48:29 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Mon, 30 Nov 2026 19:48:29 GMT
ARG VERSION=26.8.48.11
# Mon, 30 Nov 2026 19:48:29 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Mon, 30 Nov 2026 19:49:04 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.48.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:49:04 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.48.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Mon, 30 Nov 2026 19:49:06 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.48.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Mon, 30 Nov 2026 19:49:06 GMT
ENV LANG=en_US.UTF-8
# Mon, 30 Nov 2026 19:49:06 GMT
ENV TZ=UTC
# Mon, 30 Nov 2026 19:49:06 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.48.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Mon, 30 Nov 2026 19:49:06 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Mon, 30 Nov 2026 19:49:06 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Mon, 30 Nov 2026 19:49:06 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Mon, 30 Nov 2026 19:49:06 GMT
VOLUME [/var/lib/clickhouse]
# Mon, 30 Nov 2026 19:49:06 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Mon, 30 Nov 2026 19:49:06 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:f74d428f3a50d80794f319eb7946ab24cf864bf8f7b5ce874517630417932f0c`  
		Last Modified: Tue, 17 Nov 2026 10:29:10 GMT  
		Size: 28.0 MB (28001401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:30eb2dea65b194162432767c3edde6223e4ba82ff886757cb27e0081a93398f5`  
		Last Modified: Mon, 30 Nov 2026 19:49:28 GMT  
		Size: 7.5 MB (7532231 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:548aa8c6a36c48c766a9897c7486611f352e9dc1d34bc206a387643adb5fe149`  
		Last Modified: Mon, 30 Nov 2026 19:49:32 GMT  
		Size: 226.9 MB (226942388 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:71f5ed485a1a565ddf3f708b1db20d9206fc847c93999f6f0975c66dd3f896b3`  
		Last Modified: Mon, 30 Nov 2026 19:49:27 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:568e64f13986182ec0e51500725898e910325915bce4d08ac07e2aee9336bb2b`  
		Last Modified: Mon, 30 Nov 2026 19:49:28 GMT  
		Size: 865.8 KB (865752 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a44cd0d5c0f3261f360030ceb16391e4089ef0f75abea7c93e9b94cd435fe33b`  
		Last Modified: Mon, 30 Nov 2026 19:49:29 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c519c30b0786d2916829d189f009ebbbadafdee03094a91c50523929725bee92`  
		Last Modified: Mon, 30 Nov 2026 19:49:29 GMT  
		Size: 361.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8ebba3e4e2a679574832de3d5445296228934b19e72fb35dd4180381a2c33ee8`  
		Last Modified: Mon, 30 Nov 2026 19:49:29 GMT  
		Size: 3.6 KB (3638 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:lts-jammy` - unknown; unknown

```console
$ docker pull clickhouse@sha256:c4d23c1360d41811de4e042f74547635a8786b0bf8f09f2c3ece75cab5bc2a27
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.6 KB (27578 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e79066b67d9088db5b42848d313292187060cdd2fa77181f43d4f8d8329abae4`

```dockerfile
```

-	Layers:
	-	`sha256:62544e8630b85d9f8bd5d4cd41e44966af783b98865c954a82ce8d33b47d3d05`  
		Last Modified: Mon, 30 Nov 2026 19:49:28 GMT  
		Size: 27.6 KB (27578 bytes)  
		MIME: application/vnd.in-toto+json
