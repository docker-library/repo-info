## `clickhouse:lts-jammy`

```console
$ docker pull clickhouse@sha256:64a861a57dd6c38f1e7dddfb7a43c1af1d69fb6f3a26d11e3fa237babd6e4b9e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `clickhouse:lts-jammy` - linux; amd64

```console
$ docker pull clickhouse@sha256:94f6155d174bc0805565c0c5a13492d82d7bbb69e5818465f1b73f5dc0dffe1a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **281.0 MB (281004761 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:40613ddf9c1c6c0c27680385aca6b9517ede651ea16f0d1e5b3ed64343e979f3`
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
# Fri, 11 Dec 2026 20:14:54 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Fri, 11 Dec 2026 20:14:54 GMT
ARG apt_archive=http://archive.ubuntu.com
# Fri, 11 Dec 2026 20:14:54 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Fri, 11 Dec 2026 20:14:54 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Fri, 11 Dec 2026 20:14:54 GMT
ARG REPO_CHANNEL=stable
# Fri, 11 Dec 2026 20:14:54 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Fri, 11 Dec 2026 20:14:54 GMT
ARG VERSION=26.8.61.11
# Fri, 11 Dec 2026 20:14:54 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Fri, 11 Dec 2026 20:15:20 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.61.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Fri, 11 Dec 2026 20:15:20 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.61.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Fri, 11 Dec 2026 20:15:21 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.61.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Fri, 11 Dec 2026 20:15:21 GMT
ENV LANG=en_US.UTF-8
# Fri, 11 Dec 2026 20:15:21 GMT
ENV TZ=UTC
# Fri, 11 Dec 2026 20:15:21 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.61.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Fri, 11 Dec 2026 20:15:21 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Fri, 11 Dec 2026 20:15:21 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Fri, 11 Dec 2026 20:15:21 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Fri, 11 Dec 2026 20:15:21 GMT
VOLUME [/var/lib/clickhouse]
# Fri, 11 Dec 2026 20:15:21 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Fri, 11 Dec 2026 20:15:21 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:ba082564e6605eeb2e1abc91a762985d2e8afea393433de08e798c1eee36d028`  
		Last Modified: Tue, 17 Nov 2026 10:29:03 GMT  
		Size: 30.1 MB (30069815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c38e904b19b868d7cfeb6fa305f01209c7571a12b499b62a008436162a1f6d37`  
		Last Modified: Fri, 11 Dec 2026 20:15:52 GMT  
		Size: 7.5 MB (7533284 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f336f85b7a8614ea7df19abe3bf9810169a93f5ddd939ee87091fdb5adfe86c9`  
		Last Modified: Fri, 11 Dec 2026 20:15:56 GMT  
		Size: 242.5 MB (242531614 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a184c0966cb73417aae38ca12999efb416153e55efbfa53f8910d6290ea7f472`  
		Last Modified: Fri, 11 Dec 2026 20:15:51 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:58a61dee92e70ef0f377121773486f8e9f886be7d6cc91c62ea3e1e913407918`  
		Last Modified: Fri, 11 Dec 2026 20:15:51 GMT  
		Size: 865.7 KB (865747 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ec19e5e99980ab7cceb01b4fdb2948e1208867ef7d15dc4c5e9403eb87421f61`  
		Last Modified: Fri, 11 Dec 2026 20:15:53 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b686c4f5eb4e42aa9e2fa63dd0230ed351cfcabf5981f74f12d0c028fdcf7fb4`  
		Last Modified: Fri, 11 Dec 2026 20:15:53 GMT  
		Size: 362.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1cfcc06a6f7b877e3c2956646ecddc488807b9b4c884bb9127c8080cf731b2a5`  
		Last Modified: Fri, 11 Dec 2026 20:15:53 GMT  
		Size: 3.6 KB (3638 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:lts-jammy` - unknown; unknown

```console
$ docker pull clickhouse@sha256:68ed9618650fc53cf7a231c4a75e616ac1e39ac55124f1b9b72da727f32c02f2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.4 KB (27364 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f0b50624f00b41450f79fe2dcaf7e09243ef9aa55e9b0ebaee2a73b17895364c`

```dockerfile
```

-	Layers:
	-	`sha256:276a9486f1dd37febec1aac55db3ab228ef86dbeff9143178854a838f67108d6`  
		Last Modified: Fri, 11 Dec 2026 20:15:51 GMT  
		Size: 27.4 KB (27364 bytes)  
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
