## `clickhouse:latest`

```console
$ docker pull clickhouse@sha256:240f8a27a80f6d1844a7440aae903b739ef24afc9d89ca03114f93e458f711e8
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `clickhouse:latest` - linux; amd64

```console
$ docker pull clickhouse@sha256:94444f1628c586187addff674d1a7e86e1f1547c48fa5b12f082856f8fc0688e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **301.4 MB (301432442 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:315e7565858652ba7305e9a2ec45db193e24bebf5a0c4e14fd74b602cc3f1b55`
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
# Fri, 04 Dec 2026 18:14:34 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Fri, 04 Dec 2026 18:14:34 GMT
ARG apt_archive=http://archive.ubuntu.com
# Fri, 04 Dec 2026 18:14:34 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Fri, 04 Dec 2026 18:14:34 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN apt_update() { apt-get update --error-on=any || { sed -i -e "s|${apt_archive}|http://archive.ubuntu.com|g" -e "s|${apt_ports_archive}|http://ports.ubuntu.com|g" /etc/apt/sources.list && apt-get update --error-on=any; }; }     && sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt_update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Fri, 04 Dec 2026 18:14:34 GMT
ARG REPO_CHANNEL=stable
# Fri, 04 Dec 2026 18:14:34 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Fri, 04 Dec 2026 18:14:34 GMT
ARG VERSION=26.11.9.22
# Fri, 04 Dec 2026 18:14:34 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Fri, 04 Dec 2026 18:15:19 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.9.22 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local --tmp -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt_update() { apt-get update --error-on=any || { sed -i -e "s|${apt_archive}|http://archive.ubuntu.com|g" -e "s|${apt_ports_archive}|http://ports.ubuntu.com|g" /etc/apt/sources.list && apt-get update --error-on=any; }; }     ; apt_update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt_update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Fri, 04 Dec 2026 18:15:19 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.9.22 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local --tmp -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Fri, 04 Dec 2026 18:15:20 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.9.22 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Fri, 04 Dec 2026 18:15:20 GMT
ENV LANG=en_US.UTF-8
# Fri, 04 Dec 2026 18:15:20 GMT
ENV TZ=UTC
# Fri, 04 Dec 2026 18:15:20 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.9.22 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Fri, 04 Dec 2026 18:15:20 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Fri, 04 Dec 2026 18:15:20 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Fri, 04 Dec 2026 18:15:20 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Fri, 04 Dec 2026 18:15:20 GMT
VOLUME [/var/lib/clickhouse]
# Fri, 04 Dec 2026 18:15:20 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Fri, 04 Dec 2026 18:15:20 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:ba082564e6605eeb2e1abc91a762985d2e8afea393433de08e798c1eee36d028`  
		Last Modified: Tue, 17 Nov 2026 10:29:03 GMT  
		Size: 30.1 MB (30069815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:303c844129c6fce381761de50ac9ab773b37a840bae3d63845456d7f00dde95b`  
		Last Modified: Fri, 04 Dec 2026 18:15:48 GMT  
		Size: 7.5 MB (7532624 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9af9eb5554b550108e837325f02a8ccbd7bac79de006b7b2344b3d23d18f5a67`  
		Last Modified: Fri, 04 Dec 2026 18:15:52 GMT  
		Size: 263.0 MB (262959689 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b708e847a7ba9b442978ae5eebc471c3a4c9d80f65058337b2a187382e26c5d2`  
		Last Modified: Fri, 04 Dec 2026 18:15:47 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e0d36ddb72a3a6c2a84c64da7b7ef12ede63dda567b4322ae4f33ac06b6dde01`  
		Last Modified: Fri, 04 Dec 2026 18:15:47 GMT  
		Size: 865.7 KB (865748 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:75047c9a7f3f62ddeb7084492dd2c6535a24ed557d280e41244e01f515ac2562`  
		Last Modified: Fri, 04 Dec 2026 18:15:48 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f9ee80c788383b3b30b66f9b3d9360ac0fbe80e96267a093a9175c2399118e06`  
		Last Modified: Fri, 04 Dec 2026 18:15:49 GMT  
		Size: 362.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:15b174fc6d5e98959417ede934c1d38fc19dcbbe13ad35113015a2a47d424ad7`  
		Last Modified: Fri, 04 Dec 2026 18:15:49 GMT  
		Size: 3.9 KB (3902 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:latest` - unknown; unknown

```console
$ docker pull clickhouse@sha256:cb7cef7f967827c3b06095151691fbb14b78cac624ea145bbdf4e4cebfefa007
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **29.3 KB (29275 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cbc42f4e24a142976e37ad9e75c797c7c308f9dd72dc4d4b63c3f839727930fb`

```dockerfile
```

-	Layers:
	-	`sha256:379b67d35c869098024981514827ddf3df95dbc42fc452f88a11c29a34aa7d1d`  
		Last Modified: Fri, 04 Dec 2026 18:15:47 GMT  
		Size: 29.3 KB (29275 bytes)  
		MIME: application/vnd.in-toto+json

### `clickhouse:latest` - linux; arm64 variant v8

```console
$ docker pull clickhouse@sha256:2e3b5f2a819a2dd72134c44011d9a83179d4cb7e899aafb8384821582583d77b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **273.9 MB (273885513 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:95b82589631df3c90ddf8d8e7bf265e083a12e2de9d07b7233446b5cd8c53817`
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
# Fri, 04 Dec 2026 18:39:51 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Fri, 04 Dec 2026 18:39:51 GMT
ARG apt_archive=http://archive.ubuntu.com
# Fri, 04 Dec 2026 18:39:51 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Fri, 04 Dec 2026 18:39:51 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN apt_update() { apt-get update --error-on=any || { sed -i -e "s|${apt_archive}|http://archive.ubuntu.com|g" -e "s|${apt_ports_archive}|http://ports.ubuntu.com|g" /etc/apt/sources.list && apt-get update --error-on=any; }; }     && sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt_update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Fri, 04 Dec 2026 18:39:51 GMT
ARG REPO_CHANNEL=stable
# Fri, 04 Dec 2026 18:39:51 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Fri, 04 Dec 2026 18:39:51 GMT
ARG VERSION=26.11.9.22
# Fri, 04 Dec 2026 18:39:51 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Fri, 04 Dec 2026 18:40:34 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.9.22 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local --tmp -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt_update() { apt-get update --error-on=any || { sed -i -e "s|${apt_archive}|http://archive.ubuntu.com|g" -e "s|${apt_ports_archive}|http://ports.ubuntu.com|g" /etc/apt/sources.list && apt-get update --error-on=any; }; }     ; apt_update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt_update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Fri, 04 Dec 2026 18:40:35 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.9.22 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local --tmp -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Fri, 04 Dec 2026 18:40:36 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.9.22 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Fri, 04 Dec 2026 18:40:36 GMT
ENV LANG=en_US.UTF-8
# Fri, 04 Dec 2026 18:40:36 GMT
ENV TZ=UTC
# Fri, 04 Dec 2026 18:40:36 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.9.22 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Fri, 04 Dec 2026 18:40:36 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Fri, 04 Dec 2026 18:40:36 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Fri, 04 Dec 2026 18:40:36 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Fri, 04 Dec 2026 18:40:36 GMT
VOLUME [/var/lib/clickhouse]
# Fri, 04 Dec 2026 18:40:36 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Fri, 04 Dec 2026 18:40:36 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:f74d428f3a50d80794f319eb7946ab24cf864bf8f7b5ce874517630417932f0c`  
		Last Modified: Tue, 17 Nov 2026 10:29:10 GMT  
		Size: 28.0 MB (28001401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:20e670133fcf7717aab926f81b190c7914cd69ec20c56f3acb7053f38048b527`  
		Last Modified: Fri, 04 Dec 2026 18:40:56 GMT  
		Size: 7.5 MB (7514029 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:15d8a5c17b4f16ef8ee16304d70748fe6b1b4569abf985d085a2332508603f71`  
		Last Modified: Fri, 04 Dec 2026 18:41:00 GMT  
		Size: 237.5 MB (237499767 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a47b19de2c40e02d5695a48664a9eddcc4e2053eb2360c2d866b6063c590fa4c`  
		Last Modified: Fri, 04 Dec 2026 18:40:55 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4d787b79c861734b4566bef4df978ae9e98a47aaa278c5cd0877e35706d76418`  
		Last Modified: Fri, 04 Dec 2026 18:40:55 GMT  
		Size: 865.7 KB (865749 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:348a81b7c37346872ec90a39d934967838ef377f222ed13094c941255f6284ab`  
		Last Modified: Fri, 04 Dec 2026 18:40:57 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:737a2df058ecec060c178ab546db1b17c3f8aefb3fd5f97011106932c7a895e7`  
		Last Modified: Fri, 04 Dec 2026 18:40:57 GMT  
		Size: 362.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7447389862d0dc5a9130debae4525044724180ecae48db4f425443c4dbafd766`  
		Last Modified: Fri, 04 Dec 2026 18:40:57 GMT  
		Size: 3.9 KB (3903 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:latest` - unknown; unknown

```console
$ docker pull clickhouse@sha256:f2de30a67ae6e11f306711328c2ac120e2f70648158b7658ee7fe463a683d9f2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **29.5 KB (29487 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b66aa107626eaf1ac54105a20cb53e45f5b6b75c592bca1edcaade376747e836`

```dockerfile
```

-	Layers:
	-	`sha256:deed0d42c92cdea2d28e3b50107c9c35ac95eae2eb4af3df20c36bd5eba99be7`  
		Last Modified: Fri, 04 Dec 2026 18:40:55 GMT  
		Size: 29.5 KB (29487 bytes)  
		MIME: application/vnd.in-toto+json
