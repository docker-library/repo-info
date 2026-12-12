## `clickhouse:latest`

```console
$ docker pull clickhouse@sha256:12ea7595c47438b3c01e7171d1c06d413d6b676c31ea0d5adbf2425d668fc217
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `clickhouse:latest` - linux; amd64

```console
$ docker pull clickhouse@sha256:c099c6c6e9de33c919a7aec595235e566193e5bd942da8f5475501ead1d8efc5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **301.5 MB (301507952 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bd23974534efe006c9c19a007146e3d7e066a63c6ca3f5d19c19bc0ecc7c1c2b`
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
# Fri, 11 Dec 2026 20:13:09 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Fri, 11 Dec 2026 20:13:09 GMT
ARG apt_archive=http://archive.ubuntu.com
# Fri, 11 Dec 2026 20:13:09 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Fri, 11 Dec 2026 20:13:09 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN apt_update() { apt-get update --error-on=any || { sed -i -e "s|${apt_archive}|http://archive.ubuntu.com|g" -e "s|${apt_ports_archive}|http://ports.ubuntu.com|g" /etc/apt/sources.list && apt-get update --error-on=any; }; }     && sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt_update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Fri, 11 Dec 2026 20:13:09 GMT
ARG REPO_CHANNEL=stable
# Fri, 11 Dec 2026 20:13:09 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Fri, 11 Dec 2026 20:13:09 GMT
ARG VERSION=26.11.16.15
# Fri, 11 Dec 2026 20:13:09 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Fri, 11 Dec 2026 20:13:48 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.16.15 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local --tmp -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt_update() { apt-get update --error-on=any || { sed -i -e "s|${apt_archive}|http://archive.ubuntu.com|g" -e "s|${apt_ports_archive}|http://ports.ubuntu.com|g" /etc/apt/sources.list && apt-get update --error-on=any; }; }     ; apt_update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt_update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Fri, 11 Dec 2026 20:13:49 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.16.15 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local --tmp -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Fri, 11 Dec 2026 20:13:50 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.16.15 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Fri, 11 Dec 2026 20:13:50 GMT
ENV LANG=en_US.UTF-8
# Fri, 11 Dec 2026 20:13:50 GMT
ENV TZ=UTC
# Fri, 11 Dec 2026 20:13:50 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.16.15 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Fri, 11 Dec 2026 20:13:50 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Fri, 11 Dec 2026 20:13:50 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Fri, 11 Dec 2026 20:13:50 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Fri, 11 Dec 2026 20:13:50 GMT
VOLUME [/var/lib/clickhouse]
# Fri, 11 Dec 2026 20:13:50 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Fri, 11 Dec 2026 20:13:50 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:ba082564e6605eeb2e1abc91a762985d2e8afea393433de08e798c1eee36d028`  
		Last Modified: Tue, 17 Nov 2026 10:29:03 GMT  
		Size: 30.1 MB (30069815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:de20273cc727302c51bf793e4259a58212ef1e98b5abb5e97f341456d8801713`  
		Last Modified: Fri, 11 Dec 2026 20:14:16 GMT  
		Size: 7.5 MB (7533279 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:331b37e479ea3c73bf705bb53a072af354afa9774b871c488994a85384ce12ea`  
		Last Modified: Fri, 11 Dec 2026 20:14:22 GMT  
		Size: 263.0 MB (263034544 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1016c4873ade0a8e36fb0f752bd880fdadbfcf2205d0871914c8dde359d1b399`  
		Last Modified: Fri, 11 Dec 2026 20:14:16 GMT  
		Size: 184.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bfdfbb8e30c71b3e9e49bd1ff329ca7eb32c64e2b3bf9dc75c01ab4de749d4ae`  
		Last Modified: Fri, 11 Dec 2026 20:14:16 GMT  
		Size: 865.8 KB (865750 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9351050df215ca02bda6fdd206865c976a8b96e92e47645e50d0b242fc0e938a`  
		Last Modified: Fri, 11 Dec 2026 20:14:17 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:25ec3d519a5d350619e03bdbaa97ccb992f46754cdd8181048d7260b92f7da40`  
		Last Modified: Fri, 11 Dec 2026 20:14:17 GMT  
		Size: 362.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d55a38a7d14224a99a40d55402308e48b08a795b696800b44a0f4f94c2f47a18`  
		Last Modified: Fri, 11 Dec 2026 20:14:17 GMT  
		Size: 3.9 KB (3902 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:latest` - unknown; unknown

```console
$ docker pull clickhouse@sha256:9aff42788879268f5c1746d3847c33b484d2f646cd6c8e1865665e4841ac5a4a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **29.3 KB (29290 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4afd02e0a7bf5048aa1816d48706d52ff669fc6c05dc66b5c56649f0b3fbb5c7`

```dockerfile
```

-	Layers:
	-	`sha256:8d3ec8467df7c241e432b9b10f1799d37a5bd1dfb1da1672804dc74ab717f74d`  
		Last Modified: Fri, 11 Dec 2026 20:14:16 GMT  
		Size: 29.3 KB (29290 bytes)  
		MIME: application/vnd.in-toto+json

### `clickhouse:latest` - linux; arm64 variant v8

```console
$ docker pull clickhouse@sha256:fc6240ebf0b30b05fb25d1bafb5bb149d57565f1c4acae655252d951c269f325
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **273.9 MB (273910041 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:157801035ae717dca99132d2633895273db50ef7cda5d9fe16930d23f43f21c3`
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
# Fri, 11 Dec 2026 20:13:43 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Fri, 11 Dec 2026 20:13:43 GMT
ARG apt_archive=http://archive.ubuntu.com
# Fri, 11 Dec 2026 20:13:43 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Fri, 11 Dec 2026 20:13:43 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN apt_update() { apt-get update --error-on=any || { sed -i -e "s|${apt_archive}|http://archive.ubuntu.com|g" -e "s|${apt_ports_archive}|http://ports.ubuntu.com|g" /etc/apt/sources.list && apt-get update --error-on=any; }; }     && sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt_update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Fri, 11 Dec 2026 20:13:43 GMT
ARG REPO_CHANNEL=stable
# Fri, 11 Dec 2026 20:13:43 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Fri, 11 Dec 2026 20:13:43 GMT
ARG VERSION=26.11.16.15
# Fri, 11 Dec 2026 20:13:43 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Fri, 11 Dec 2026 20:14:22 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.16.15 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local --tmp -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt_update() { apt-get update --error-on=any || { sed -i -e "s|${apt_archive}|http://archive.ubuntu.com|g" -e "s|${apt_ports_archive}|http://ports.ubuntu.com|g" /etc/apt/sources.list && apt-get update --error-on=any; }; }     ; apt_update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt_update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Fri, 11 Dec 2026 20:14:22 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.16.15 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local --tmp -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Fri, 11 Dec 2026 20:14:23 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.16.15 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Fri, 11 Dec 2026 20:14:23 GMT
ENV LANG=en_US.UTF-8
# Fri, 11 Dec 2026 20:14:23 GMT
ENV TZ=UTC
# Fri, 11 Dec 2026 20:14:24 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.11.16.15 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Fri, 11 Dec 2026 20:14:24 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Fri, 11 Dec 2026 20:14:24 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Fri, 11 Dec 2026 20:14:24 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Fri, 11 Dec 2026 20:14:24 GMT
VOLUME [/var/lib/clickhouse]
# Fri, 11 Dec 2026 20:14:24 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Fri, 11 Dec 2026 20:14:24 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:f74d428f3a50d80794f319eb7946ab24cf864bf8f7b5ce874517630417932f0c`  
		Last Modified: Tue, 17 Nov 2026 10:29:10 GMT  
		Size: 28.0 MB (28001401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c5dabb58128701f0f3e6f5cc1af4e1c59cd459c621691d1a699183ed7ca264e6`  
		Last Modified: Fri, 11 Dec 2026 20:14:46 GMT  
		Size: 7.5 MB (7514530 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9bd5ef02137be07be4d6af95cb6124ce6ab16b824ae8590050e13c37514f5119`  
		Last Modified: Fri, 11 Dec 2026 20:14:51 GMT  
		Size: 237.5 MB (237523795 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:75ab74417ca17a05c12de88cf220e06207e91fa29f7819ce011e929fdd8ba3b3`  
		Last Modified: Fri, 11 Dec 2026 20:14:46 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:915957881039b34f6bd071384166151e6716f2dc79c3a86b06a10cb7818870c3`  
		Last Modified: Fri, 11 Dec 2026 20:14:46 GMT  
		Size: 865.8 KB (865750 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a2126221513fc5aa5ac54c9ba9b7c32a63ad7375d1a909e304f6d39e0c988895`  
		Last Modified: Fri, 11 Dec 2026 20:14:47 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:30b1b453be08988c75cfc12cf8dc4f3f987767f66ad269388fc5cdbcc36c8378`  
		Last Modified: Fri, 11 Dec 2026 20:14:47 GMT  
		Size: 362.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e88c8ffd6eec270f2c24731df3bd53b43d4260e94ee800af5236544f5904e288`  
		Last Modified: Fri, 11 Dec 2026 20:14:48 GMT  
		Size: 3.9 KB (3902 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:latest` - unknown; unknown

```console
$ docker pull clickhouse@sha256:3e024bfd508f06af5d8d70e3f69e0920d03f77a03a83be6ac7fdd09efe7206f8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **29.5 KB (29502 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c10cf85991d6c668764de05cc4b73412f9524408e8cfa4fb8706ed26db15db7f`

```dockerfile
```

-	Layers:
	-	`sha256:85d6792bd0ee3ef94e16d5be33db0ffad204eb247a2f6100c862ede0e8423d25`  
		Last Modified: Fri, 11 Dec 2026 20:14:46 GMT  
		Size: 29.5 KB (29502 bytes)  
		MIME: application/vnd.in-toto+json
