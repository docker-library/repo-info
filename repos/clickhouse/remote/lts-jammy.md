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
