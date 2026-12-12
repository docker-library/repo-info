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
$ docker pull clickhouse@sha256:7f92c5173af3971919a9310d82ac15527f22de7d011d94de89e432bab04cbfc1
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `clickhouse:26.10` - linux; amd64

```console
$ docker pull clickhouse@sha256:381bfadd553b078ff46960706cb2b07628681a0190afc329c8b43d9c68e0fd13
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **309.3 MB (309279213 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:35c82167ae98e23a012c9720964725be11425e852a422952d1a11ee108d7aa56`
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
# Fri, 11 Dec 2026 20:14:19 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Fri, 11 Dec 2026 20:14:19 GMT
ARG apt_archive=http://archive.ubuntu.com
# Fri, 11 Dec 2026 20:14:19 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Fri, 11 Dec 2026 20:14:19 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Fri, 11 Dec 2026 20:14:19 GMT
ARG REPO_CHANNEL=stable
# Fri, 11 Dec 2026 20:14:19 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Fri, 11 Dec 2026 20:14:19 GMT
ARG VERSION=26.10.27.16
# Fri, 11 Dec 2026 20:14:19 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Fri, 11 Dec 2026 20:14:48 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.27.16 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update --error-on=any     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Fri, 11 Dec 2026 20:14:48 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.27.16 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Fri, 11 Dec 2026 20:14:49 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.27.16 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Fri, 11 Dec 2026 20:14:49 GMT
ENV LANG=en_US.UTF-8
# Fri, 11 Dec 2026 20:14:49 GMT
ENV TZ=UTC
# Fri, 11 Dec 2026 20:14:49 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.27.16 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Fri, 11 Dec 2026 20:14:49 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Fri, 11 Dec 2026 20:14:49 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Fri, 11 Dec 2026 20:14:49 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Fri, 11 Dec 2026 20:14:49 GMT
VOLUME [/var/lib/clickhouse]
# Fri, 11 Dec 2026 20:14:49 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Fri, 11 Dec 2026 20:14:49 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:ba082564e6605eeb2e1abc91a762985d2e8afea393433de08e798c1eee36d028`  
		Last Modified: Tue, 17 Nov 2026 10:29:03 GMT  
		Size: 30.1 MB (30069815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1f0eb6216bf15d7fc9d5966a0ecd073bead96b9008a771f234d743a7be93a969`  
		Last Modified: Fri, 11 Dec 2026 20:15:24 GMT  
		Size: 7.5 MB (7533268 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ea40272d7774e82fe6d6fa39f4922fe6810c3c4871fb4e8ec20a62b8d8895b86`  
		Last Modified: Fri, 11 Dec 2026 20:15:30 GMT  
		Size: 270.8 MB (270805817 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:75946f0d1ded7f1d80d5ea59014aa688fb436a7e9f98cca264b0d4cc5c5a1345`  
		Last Modified: Fri, 11 Dec 2026 20:15:23 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d095cd9001009590c0a9510a888fc5d876be07ce871666d831c2c8e98583fa36`  
		Last Modified: Fri, 11 Dec 2026 20:15:23 GMT  
		Size: 865.7 KB (865746 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:15b1180b49af67058a191b79e2a804e595cbb3fbedcda53c58f5909147f2b8a3`  
		Last Modified: Fri, 11 Dec 2026 20:15:24 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f4a43776222b71f3e51f183fb3bbc683396adf442bc4961ee845ee7c210d85a9`  
		Last Modified: Fri, 11 Dec 2026 20:15:25 GMT  
		Size: 361.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6683d5f753dc9bbf8da114b29d8287db9704affa0c33cceb9c5182a87a92bca5`  
		Last Modified: Fri, 11 Dec 2026 20:15:25 GMT  
		Size: 3.9 KB (3904 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.10` - unknown; unknown

```console
$ docker pull clickhouse@sha256:bb2c67330ae2519841f1ea252e317af7c796a93614d3e2b11c1d53822c21bcfe
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.2 KB (27205 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:30bf01aa521f0294ed235cc30e00ca3b69617fed70fcb77a685305c826ec959a`

```dockerfile
```

-	Layers:
	-	`sha256:c4d1c3670ae192626709be39026ff30c08bd65e648c526bf0bd901f2f55dd2ae`  
		Last Modified: Fri, 11 Dec 2026 20:15:23 GMT  
		Size: 27.2 KB (27205 bytes)  
		MIME: application/vnd.in-toto+json

### `clickhouse:26.10` - linux; arm64 variant v8

```console
$ docker pull clickhouse@sha256:1e03548b29653837de4528a2bf32783c29251da1d9c269f506982fd2df681c56
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **283.3 MB (283341913 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b565c3dbb221d1407e311a8a95bd6f7ffe587d50cc6b27c80c6a335ba18c0553`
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
# Fri, 11 Dec 2026 20:13:57 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Fri, 11 Dec 2026 20:13:57 GMT
ARG apt_archive=http://archive.ubuntu.com
# Fri, 11 Dec 2026 20:13:57 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Fri, 11 Dec 2026 20:13:57 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Fri, 11 Dec 2026 20:13:57 GMT
ARG REPO_CHANNEL=stable
# Fri, 11 Dec 2026 20:13:57 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Fri, 11 Dec 2026 20:13:57 GMT
ARG VERSION=26.10.27.16
# Fri, 11 Dec 2026 20:13:57 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Fri, 11 Dec 2026 20:14:27 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.27.16 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update --error-on=any     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Fri, 11 Dec 2026 20:14:27 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.27.16 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Fri, 11 Dec 2026 20:14:28 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.27.16 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Fri, 11 Dec 2026 20:14:28 GMT
ENV LANG=en_US.UTF-8
# Fri, 11 Dec 2026 20:14:28 GMT
ENV TZ=UTC
# Fri, 11 Dec 2026 20:14:28 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.27.16 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Fri, 11 Dec 2026 20:14:28 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Fri, 11 Dec 2026 20:14:28 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Fri, 11 Dec 2026 20:14:28 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Fri, 11 Dec 2026 20:14:28 GMT
VOLUME [/var/lib/clickhouse]
# Fri, 11 Dec 2026 20:14:28 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Fri, 11 Dec 2026 20:14:28 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:f74d428f3a50d80794f319eb7946ab24cf864bf8f7b5ce874517630417932f0c`  
		Last Modified: Tue, 17 Nov 2026 10:29:10 GMT  
		Size: 28.0 MB (28001401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9061f56ea19423d26146e123e70cabb12842173e3edaf714217fb47b7c0650f1`  
		Last Modified: Fri, 11 Dec 2026 20:14:55 GMT  
		Size: 7.5 MB (7514492 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:07138676b17cd0861cdd30c58fa926d74a0377270e39bf4017d0d71e1fa2663d`  
		Last Modified: Fri, 11 Dec 2026 20:14:59 GMT  
		Size: 247.0 MB (246955704 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e2b77d19e4436416a3c8b96705af2f8f4705e1c3a7b2d7312b2bc3cf838a333b`  
		Last Modified: Fri, 11 Dec 2026 20:14:54 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e115a4c192b8a77f9adb9e5f59ac20938e519b639a5a8447ef9591310b2366c6`  
		Last Modified: Fri, 11 Dec 2026 20:14:54 GMT  
		Size: 865.8 KB (865750 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d1abc25253b051ce731ad259771dd422744c5614e20ae490d50ad67a22e3bd37`  
		Last Modified: Fri, 11 Dec 2026 20:14:56 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a7f9ad8979e5dce5d0b6d8db77ce3fe6a6b32af998d1f4622786ab937765bc16`  
		Last Modified: Fri, 11 Dec 2026 20:14:56 GMT  
		Size: 362.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5d49743dc5076346b213de2d121b5b62d6d6c09cfce4806fdd06af13f0cd23db`  
		Last Modified: Fri, 11 Dec 2026 20:14:56 GMT  
		Size: 3.9 KB (3902 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.10` - unknown; unknown

```console
$ docker pull clickhouse@sha256:a5e649d706d548a75c6a8d6041568892a1d1d4ddc85f0c83cfb8b8949ef984bc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.4 KB (27394 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3ad4d887c35e1cea123995acb3553f30a18dc0ff8b7e7c2c384901c9dbcfe85e`

```dockerfile
```

-	Layers:
	-	`sha256:ce615ab0f8c4a865b6824f07178a2008853924cd2d8fe48cb966274fff6934e4`  
		Last Modified: Fri, 11 Dec 2026 20:14:54 GMT  
		Size: 27.4 KB (27394 bytes)  
		MIME: application/vnd.in-toto+json

## `clickhouse:26.10-jammy`

```console
$ docker pull clickhouse@sha256:7f92c5173af3971919a9310d82ac15527f22de7d011d94de89e432bab04cbfc1
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `clickhouse:26.10-jammy` - linux; amd64

```console
$ docker pull clickhouse@sha256:381bfadd553b078ff46960706cb2b07628681a0190afc329c8b43d9c68e0fd13
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **309.3 MB (309279213 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:35c82167ae98e23a012c9720964725be11425e852a422952d1a11ee108d7aa56`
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
# Fri, 11 Dec 2026 20:14:19 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Fri, 11 Dec 2026 20:14:19 GMT
ARG apt_archive=http://archive.ubuntu.com
# Fri, 11 Dec 2026 20:14:19 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Fri, 11 Dec 2026 20:14:19 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Fri, 11 Dec 2026 20:14:19 GMT
ARG REPO_CHANNEL=stable
# Fri, 11 Dec 2026 20:14:19 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Fri, 11 Dec 2026 20:14:19 GMT
ARG VERSION=26.10.27.16
# Fri, 11 Dec 2026 20:14:19 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Fri, 11 Dec 2026 20:14:48 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.27.16 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update --error-on=any     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Fri, 11 Dec 2026 20:14:48 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.27.16 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Fri, 11 Dec 2026 20:14:49 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.27.16 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Fri, 11 Dec 2026 20:14:49 GMT
ENV LANG=en_US.UTF-8
# Fri, 11 Dec 2026 20:14:49 GMT
ENV TZ=UTC
# Fri, 11 Dec 2026 20:14:49 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.27.16 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Fri, 11 Dec 2026 20:14:49 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Fri, 11 Dec 2026 20:14:49 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Fri, 11 Dec 2026 20:14:49 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Fri, 11 Dec 2026 20:14:49 GMT
VOLUME [/var/lib/clickhouse]
# Fri, 11 Dec 2026 20:14:49 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Fri, 11 Dec 2026 20:14:49 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:ba082564e6605eeb2e1abc91a762985d2e8afea393433de08e798c1eee36d028`  
		Last Modified: Tue, 17 Nov 2026 10:29:03 GMT  
		Size: 30.1 MB (30069815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1f0eb6216bf15d7fc9d5966a0ecd073bead96b9008a771f234d743a7be93a969`  
		Last Modified: Fri, 11 Dec 2026 20:15:24 GMT  
		Size: 7.5 MB (7533268 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ea40272d7774e82fe6d6fa39f4922fe6810c3c4871fb4e8ec20a62b8d8895b86`  
		Last Modified: Fri, 11 Dec 2026 20:15:30 GMT  
		Size: 270.8 MB (270805817 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:75946f0d1ded7f1d80d5ea59014aa688fb436a7e9f98cca264b0d4cc5c5a1345`  
		Last Modified: Fri, 11 Dec 2026 20:15:23 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d095cd9001009590c0a9510a888fc5d876be07ce871666d831c2c8e98583fa36`  
		Last Modified: Fri, 11 Dec 2026 20:15:23 GMT  
		Size: 865.7 KB (865746 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:15b1180b49af67058a191b79e2a804e595cbb3fbedcda53c58f5909147f2b8a3`  
		Last Modified: Fri, 11 Dec 2026 20:15:24 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f4a43776222b71f3e51f183fb3bbc683396adf442bc4961ee845ee7c210d85a9`  
		Last Modified: Fri, 11 Dec 2026 20:15:25 GMT  
		Size: 361.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6683d5f753dc9bbf8da114b29d8287db9704affa0c33cceb9c5182a87a92bca5`  
		Last Modified: Fri, 11 Dec 2026 20:15:25 GMT  
		Size: 3.9 KB (3904 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.10-jammy` - unknown; unknown

```console
$ docker pull clickhouse@sha256:bb2c67330ae2519841f1ea252e317af7c796a93614d3e2b11c1d53822c21bcfe
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.2 KB (27205 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:30bf01aa521f0294ed235cc30e00ca3b69617fed70fcb77a685305c826ec959a`

```dockerfile
```

-	Layers:
	-	`sha256:c4d1c3670ae192626709be39026ff30c08bd65e648c526bf0bd901f2f55dd2ae`  
		Last Modified: Fri, 11 Dec 2026 20:15:23 GMT  
		Size: 27.2 KB (27205 bytes)  
		MIME: application/vnd.in-toto+json

### `clickhouse:26.10-jammy` - linux; arm64 variant v8

```console
$ docker pull clickhouse@sha256:1e03548b29653837de4528a2bf32783c29251da1d9c269f506982fd2df681c56
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **283.3 MB (283341913 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b565c3dbb221d1407e311a8a95bd6f7ffe587d50cc6b27c80c6a335ba18c0553`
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
# Fri, 11 Dec 2026 20:13:57 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Fri, 11 Dec 2026 20:13:57 GMT
ARG apt_archive=http://archive.ubuntu.com
# Fri, 11 Dec 2026 20:13:57 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Fri, 11 Dec 2026 20:13:57 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Fri, 11 Dec 2026 20:13:57 GMT
ARG REPO_CHANNEL=stable
# Fri, 11 Dec 2026 20:13:57 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Fri, 11 Dec 2026 20:13:57 GMT
ARG VERSION=26.10.27.16
# Fri, 11 Dec 2026 20:13:57 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Fri, 11 Dec 2026 20:14:27 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.27.16 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update --error-on=any     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Fri, 11 Dec 2026 20:14:27 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.27.16 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Fri, 11 Dec 2026 20:14:28 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.27.16 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Fri, 11 Dec 2026 20:14:28 GMT
ENV LANG=en_US.UTF-8
# Fri, 11 Dec 2026 20:14:28 GMT
ENV TZ=UTC
# Fri, 11 Dec 2026 20:14:28 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.27.16 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Fri, 11 Dec 2026 20:14:28 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Fri, 11 Dec 2026 20:14:28 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Fri, 11 Dec 2026 20:14:28 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Fri, 11 Dec 2026 20:14:28 GMT
VOLUME [/var/lib/clickhouse]
# Fri, 11 Dec 2026 20:14:28 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Fri, 11 Dec 2026 20:14:28 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:f74d428f3a50d80794f319eb7946ab24cf864bf8f7b5ce874517630417932f0c`  
		Last Modified: Tue, 17 Nov 2026 10:29:10 GMT  
		Size: 28.0 MB (28001401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9061f56ea19423d26146e123e70cabb12842173e3edaf714217fb47b7c0650f1`  
		Last Modified: Fri, 11 Dec 2026 20:14:55 GMT  
		Size: 7.5 MB (7514492 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:07138676b17cd0861cdd30c58fa926d74a0377270e39bf4017d0d71e1fa2663d`  
		Last Modified: Fri, 11 Dec 2026 20:14:59 GMT  
		Size: 247.0 MB (246955704 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e2b77d19e4436416a3c8b96705af2f8f4705e1c3a7b2d7312b2bc3cf838a333b`  
		Last Modified: Fri, 11 Dec 2026 20:14:54 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e115a4c192b8a77f9adb9e5f59ac20938e519b639a5a8447ef9591310b2366c6`  
		Last Modified: Fri, 11 Dec 2026 20:14:54 GMT  
		Size: 865.8 KB (865750 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d1abc25253b051ce731ad259771dd422744c5614e20ae490d50ad67a22e3bd37`  
		Last Modified: Fri, 11 Dec 2026 20:14:56 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a7f9ad8979e5dce5d0b6d8db77ce3fe6a6b32af998d1f4622786ab937765bc16`  
		Last Modified: Fri, 11 Dec 2026 20:14:56 GMT  
		Size: 362.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5d49743dc5076346b213de2d121b5b62d6d6c09cfce4806fdd06af13f0cd23db`  
		Last Modified: Fri, 11 Dec 2026 20:14:56 GMT  
		Size: 3.9 KB (3902 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.10-jammy` - unknown; unknown

```console
$ docker pull clickhouse@sha256:a5e649d706d548a75c6a8d6041568892a1d1d4ddc85f0c83cfb8b8949ef984bc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.4 KB (27394 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3ad4d887c35e1cea123995acb3553f30a18dc0ff8b7e7c2c384901c9dbcfe85e`

```dockerfile
```

-	Layers:
	-	`sha256:ce615ab0f8c4a865b6824f07178a2008853924cd2d8fe48cb966274fff6934e4`  
		Last Modified: Fri, 11 Dec 2026 20:14:54 GMT  
		Size: 27.4 KB (27394 bytes)  
		MIME: application/vnd.in-toto+json

## `clickhouse:26.10.27`

```console
$ docker pull clickhouse@sha256:7f92c5173af3971919a9310d82ac15527f22de7d011d94de89e432bab04cbfc1
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `clickhouse:26.10.27` - linux; amd64

```console
$ docker pull clickhouse@sha256:381bfadd553b078ff46960706cb2b07628681a0190afc329c8b43d9c68e0fd13
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **309.3 MB (309279213 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:35c82167ae98e23a012c9720964725be11425e852a422952d1a11ee108d7aa56`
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
# Fri, 11 Dec 2026 20:14:19 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Fri, 11 Dec 2026 20:14:19 GMT
ARG apt_archive=http://archive.ubuntu.com
# Fri, 11 Dec 2026 20:14:19 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Fri, 11 Dec 2026 20:14:19 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Fri, 11 Dec 2026 20:14:19 GMT
ARG REPO_CHANNEL=stable
# Fri, 11 Dec 2026 20:14:19 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Fri, 11 Dec 2026 20:14:19 GMT
ARG VERSION=26.10.27.16
# Fri, 11 Dec 2026 20:14:19 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Fri, 11 Dec 2026 20:14:48 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.27.16 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update --error-on=any     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Fri, 11 Dec 2026 20:14:48 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.27.16 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Fri, 11 Dec 2026 20:14:49 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.27.16 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Fri, 11 Dec 2026 20:14:49 GMT
ENV LANG=en_US.UTF-8
# Fri, 11 Dec 2026 20:14:49 GMT
ENV TZ=UTC
# Fri, 11 Dec 2026 20:14:49 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.27.16 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Fri, 11 Dec 2026 20:14:49 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Fri, 11 Dec 2026 20:14:49 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Fri, 11 Dec 2026 20:14:49 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Fri, 11 Dec 2026 20:14:49 GMT
VOLUME [/var/lib/clickhouse]
# Fri, 11 Dec 2026 20:14:49 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Fri, 11 Dec 2026 20:14:49 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:ba082564e6605eeb2e1abc91a762985d2e8afea393433de08e798c1eee36d028`  
		Last Modified: Tue, 17 Nov 2026 10:29:03 GMT  
		Size: 30.1 MB (30069815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1f0eb6216bf15d7fc9d5966a0ecd073bead96b9008a771f234d743a7be93a969`  
		Last Modified: Fri, 11 Dec 2026 20:15:24 GMT  
		Size: 7.5 MB (7533268 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ea40272d7774e82fe6d6fa39f4922fe6810c3c4871fb4e8ec20a62b8d8895b86`  
		Last Modified: Fri, 11 Dec 2026 20:15:30 GMT  
		Size: 270.8 MB (270805817 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:75946f0d1ded7f1d80d5ea59014aa688fb436a7e9f98cca264b0d4cc5c5a1345`  
		Last Modified: Fri, 11 Dec 2026 20:15:23 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d095cd9001009590c0a9510a888fc5d876be07ce871666d831c2c8e98583fa36`  
		Last Modified: Fri, 11 Dec 2026 20:15:23 GMT  
		Size: 865.7 KB (865746 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:15b1180b49af67058a191b79e2a804e595cbb3fbedcda53c58f5909147f2b8a3`  
		Last Modified: Fri, 11 Dec 2026 20:15:24 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f4a43776222b71f3e51f183fb3bbc683396adf442bc4961ee845ee7c210d85a9`  
		Last Modified: Fri, 11 Dec 2026 20:15:25 GMT  
		Size: 361.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6683d5f753dc9bbf8da114b29d8287db9704affa0c33cceb9c5182a87a92bca5`  
		Last Modified: Fri, 11 Dec 2026 20:15:25 GMT  
		Size: 3.9 KB (3904 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.10.27` - unknown; unknown

```console
$ docker pull clickhouse@sha256:bb2c67330ae2519841f1ea252e317af7c796a93614d3e2b11c1d53822c21bcfe
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.2 KB (27205 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:30bf01aa521f0294ed235cc30e00ca3b69617fed70fcb77a685305c826ec959a`

```dockerfile
```

-	Layers:
	-	`sha256:c4d1c3670ae192626709be39026ff30c08bd65e648c526bf0bd901f2f55dd2ae`  
		Last Modified: Fri, 11 Dec 2026 20:15:23 GMT  
		Size: 27.2 KB (27205 bytes)  
		MIME: application/vnd.in-toto+json

### `clickhouse:26.10.27` - linux; arm64 variant v8

```console
$ docker pull clickhouse@sha256:1e03548b29653837de4528a2bf32783c29251da1d9c269f506982fd2df681c56
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **283.3 MB (283341913 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b565c3dbb221d1407e311a8a95bd6f7ffe587d50cc6b27c80c6a335ba18c0553`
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
# Fri, 11 Dec 2026 20:13:57 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Fri, 11 Dec 2026 20:13:57 GMT
ARG apt_archive=http://archive.ubuntu.com
# Fri, 11 Dec 2026 20:13:57 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Fri, 11 Dec 2026 20:13:57 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Fri, 11 Dec 2026 20:13:57 GMT
ARG REPO_CHANNEL=stable
# Fri, 11 Dec 2026 20:13:57 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Fri, 11 Dec 2026 20:13:57 GMT
ARG VERSION=26.10.27.16
# Fri, 11 Dec 2026 20:13:57 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Fri, 11 Dec 2026 20:14:27 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.27.16 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update --error-on=any     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Fri, 11 Dec 2026 20:14:27 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.27.16 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Fri, 11 Dec 2026 20:14:28 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.27.16 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Fri, 11 Dec 2026 20:14:28 GMT
ENV LANG=en_US.UTF-8
# Fri, 11 Dec 2026 20:14:28 GMT
ENV TZ=UTC
# Fri, 11 Dec 2026 20:14:28 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.27.16 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Fri, 11 Dec 2026 20:14:28 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Fri, 11 Dec 2026 20:14:28 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Fri, 11 Dec 2026 20:14:28 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Fri, 11 Dec 2026 20:14:28 GMT
VOLUME [/var/lib/clickhouse]
# Fri, 11 Dec 2026 20:14:28 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Fri, 11 Dec 2026 20:14:28 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:f74d428f3a50d80794f319eb7946ab24cf864bf8f7b5ce874517630417932f0c`  
		Last Modified: Tue, 17 Nov 2026 10:29:10 GMT  
		Size: 28.0 MB (28001401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9061f56ea19423d26146e123e70cabb12842173e3edaf714217fb47b7c0650f1`  
		Last Modified: Fri, 11 Dec 2026 20:14:55 GMT  
		Size: 7.5 MB (7514492 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:07138676b17cd0861cdd30c58fa926d74a0377270e39bf4017d0d71e1fa2663d`  
		Last Modified: Fri, 11 Dec 2026 20:14:59 GMT  
		Size: 247.0 MB (246955704 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e2b77d19e4436416a3c8b96705af2f8f4705e1c3a7b2d7312b2bc3cf838a333b`  
		Last Modified: Fri, 11 Dec 2026 20:14:54 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e115a4c192b8a77f9adb9e5f59ac20938e519b639a5a8447ef9591310b2366c6`  
		Last Modified: Fri, 11 Dec 2026 20:14:54 GMT  
		Size: 865.8 KB (865750 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d1abc25253b051ce731ad259771dd422744c5614e20ae490d50ad67a22e3bd37`  
		Last Modified: Fri, 11 Dec 2026 20:14:56 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a7f9ad8979e5dce5d0b6d8db77ce3fe6a6b32af998d1f4622786ab937765bc16`  
		Last Modified: Fri, 11 Dec 2026 20:14:56 GMT  
		Size: 362.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5d49743dc5076346b213de2d121b5b62d6d6c09cfce4806fdd06af13f0cd23db`  
		Last Modified: Fri, 11 Dec 2026 20:14:56 GMT  
		Size: 3.9 KB (3902 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.10.27` - unknown; unknown

```console
$ docker pull clickhouse@sha256:a5e649d706d548a75c6a8d6041568892a1d1d4ddc85f0c83cfb8b8949ef984bc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.4 KB (27394 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3ad4d887c35e1cea123995acb3553f30a18dc0ff8b7e7c2c384901c9dbcfe85e`

```dockerfile
```

-	Layers:
	-	`sha256:ce615ab0f8c4a865b6824f07178a2008853924cd2d8fe48cb966274fff6934e4`  
		Last Modified: Fri, 11 Dec 2026 20:14:54 GMT  
		Size: 27.4 KB (27394 bytes)  
		MIME: application/vnd.in-toto+json

## `clickhouse:26.10.27-jammy`

```console
$ docker pull clickhouse@sha256:7f92c5173af3971919a9310d82ac15527f22de7d011d94de89e432bab04cbfc1
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `clickhouse:26.10.27-jammy` - linux; amd64

```console
$ docker pull clickhouse@sha256:381bfadd553b078ff46960706cb2b07628681a0190afc329c8b43d9c68e0fd13
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **309.3 MB (309279213 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:35c82167ae98e23a012c9720964725be11425e852a422952d1a11ee108d7aa56`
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
# Fri, 11 Dec 2026 20:14:19 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Fri, 11 Dec 2026 20:14:19 GMT
ARG apt_archive=http://archive.ubuntu.com
# Fri, 11 Dec 2026 20:14:19 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Fri, 11 Dec 2026 20:14:19 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Fri, 11 Dec 2026 20:14:19 GMT
ARG REPO_CHANNEL=stable
# Fri, 11 Dec 2026 20:14:19 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Fri, 11 Dec 2026 20:14:19 GMT
ARG VERSION=26.10.27.16
# Fri, 11 Dec 2026 20:14:19 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Fri, 11 Dec 2026 20:14:48 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.27.16 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update --error-on=any     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Fri, 11 Dec 2026 20:14:48 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.27.16 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Fri, 11 Dec 2026 20:14:49 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.27.16 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Fri, 11 Dec 2026 20:14:49 GMT
ENV LANG=en_US.UTF-8
# Fri, 11 Dec 2026 20:14:49 GMT
ENV TZ=UTC
# Fri, 11 Dec 2026 20:14:49 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.27.16 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Fri, 11 Dec 2026 20:14:49 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Fri, 11 Dec 2026 20:14:49 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Fri, 11 Dec 2026 20:14:49 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Fri, 11 Dec 2026 20:14:49 GMT
VOLUME [/var/lib/clickhouse]
# Fri, 11 Dec 2026 20:14:49 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Fri, 11 Dec 2026 20:14:49 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:ba082564e6605eeb2e1abc91a762985d2e8afea393433de08e798c1eee36d028`  
		Last Modified: Tue, 17 Nov 2026 10:29:03 GMT  
		Size: 30.1 MB (30069815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1f0eb6216bf15d7fc9d5966a0ecd073bead96b9008a771f234d743a7be93a969`  
		Last Modified: Fri, 11 Dec 2026 20:15:24 GMT  
		Size: 7.5 MB (7533268 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ea40272d7774e82fe6d6fa39f4922fe6810c3c4871fb4e8ec20a62b8d8895b86`  
		Last Modified: Fri, 11 Dec 2026 20:15:30 GMT  
		Size: 270.8 MB (270805817 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:75946f0d1ded7f1d80d5ea59014aa688fb436a7e9f98cca264b0d4cc5c5a1345`  
		Last Modified: Fri, 11 Dec 2026 20:15:23 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d095cd9001009590c0a9510a888fc5d876be07ce871666d831c2c8e98583fa36`  
		Last Modified: Fri, 11 Dec 2026 20:15:23 GMT  
		Size: 865.7 KB (865746 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:15b1180b49af67058a191b79e2a804e595cbb3fbedcda53c58f5909147f2b8a3`  
		Last Modified: Fri, 11 Dec 2026 20:15:24 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f4a43776222b71f3e51f183fb3bbc683396adf442bc4961ee845ee7c210d85a9`  
		Last Modified: Fri, 11 Dec 2026 20:15:25 GMT  
		Size: 361.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6683d5f753dc9bbf8da114b29d8287db9704affa0c33cceb9c5182a87a92bca5`  
		Last Modified: Fri, 11 Dec 2026 20:15:25 GMT  
		Size: 3.9 KB (3904 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.10.27-jammy` - unknown; unknown

```console
$ docker pull clickhouse@sha256:bb2c67330ae2519841f1ea252e317af7c796a93614d3e2b11c1d53822c21bcfe
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.2 KB (27205 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:30bf01aa521f0294ed235cc30e00ca3b69617fed70fcb77a685305c826ec959a`

```dockerfile
```

-	Layers:
	-	`sha256:c4d1c3670ae192626709be39026ff30c08bd65e648c526bf0bd901f2f55dd2ae`  
		Last Modified: Fri, 11 Dec 2026 20:15:23 GMT  
		Size: 27.2 KB (27205 bytes)  
		MIME: application/vnd.in-toto+json

### `clickhouse:26.10.27-jammy` - linux; arm64 variant v8

```console
$ docker pull clickhouse@sha256:1e03548b29653837de4528a2bf32783c29251da1d9c269f506982fd2df681c56
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **283.3 MB (283341913 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b565c3dbb221d1407e311a8a95bd6f7ffe587d50cc6b27c80c6a335ba18c0553`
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
# Fri, 11 Dec 2026 20:13:57 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Fri, 11 Dec 2026 20:13:57 GMT
ARG apt_archive=http://archive.ubuntu.com
# Fri, 11 Dec 2026 20:13:57 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Fri, 11 Dec 2026 20:13:57 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Fri, 11 Dec 2026 20:13:57 GMT
ARG REPO_CHANNEL=stable
# Fri, 11 Dec 2026 20:13:57 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Fri, 11 Dec 2026 20:13:57 GMT
ARG VERSION=26.10.27.16
# Fri, 11 Dec 2026 20:13:57 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Fri, 11 Dec 2026 20:14:27 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.27.16 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update --error-on=any     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Fri, 11 Dec 2026 20:14:27 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.27.16 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Fri, 11 Dec 2026 20:14:28 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.27.16 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Fri, 11 Dec 2026 20:14:28 GMT
ENV LANG=en_US.UTF-8
# Fri, 11 Dec 2026 20:14:28 GMT
ENV TZ=UTC
# Fri, 11 Dec 2026 20:14:28 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.27.16 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Fri, 11 Dec 2026 20:14:28 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Fri, 11 Dec 2026 20:14:28 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Fri, 11 Dec 2026 20:14:28 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Fri, 11 Dec 2026 20:14:28 GMT
VOLUME [/var/lib/clickhouse]
# Fri, 11 Dec 2026 20:14:28 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Fri, 11 Dec 2026 20:14:28 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:f74d428f3a50d80794f319eb7946ab24cf864bf8f7b5ce874517630417932f0c`  
		Last Modified: Tue, 17 Nov 2026 10:29:10 GMT  
		Size: 28.0 MB (28001401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9061f56ea19423d26146e123e70cabb12842173e3edaf714217fb47b7c0650f1`  
		Last Modified: Fri, 11 Dec 2026 20:14:55 GMT  
		Size: 7.5 MB (7514492 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:07138676b17cd0861cdd30c58fa926d74a0377270e39bf4017d0d71e1fa2663d`  
		Last Modified: Fri, 11 Dec 2026 20:14:59 GMT  
		Size: 247.0 MB (246955704 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e2b77d19e4436416a3c8b96705af2f8f4705e1c3a7b2d7312b2bc3cf838a333b`  
		Last Modified: Fri, 11 Dec 2026 20:14:54 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e115a4c192b8a77f9adb9e5f59ac20938e519b639a5a8447ef9591310b2366c6`  
		Last Modified: Fri, 11 Dec 2026 20:14:54 GMT  
		Size: 865.8 KB (865750 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d1abc25253b051ce731ad259771dd422744c5614e20ae490d50ad67a22e3bd37`  
		Last Modified: Fri, 11 Dec 2026 20:14:56 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a7f9ad8979e5dce5d0b6d8db77ce3fe6a6b32af998d1f4622786ab937765bc16`  
		Last Modified: Fri, 11 Dec 2026 20:14:56 GMT  
		Size: 362.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5d49743dc5076346b213de2d121b5b62d6d6c09cfce4806fdd06af13f0cd23db`  
		Last Modified: Fri, 11 Dec 2026 20:14:56 GMT  
		Size: 3.9 KB (3902 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.10.27-jammy` - unknown; unknown

```console
$ docker pull clickhouse@sha256:a5e649d706d548a75c6a8d6041568892a1d1d4ddc85f0c83cfb8b8949ef984bc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.4 KB (27394 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3ad4d887c35e1cea123995acb3553f30a18dc0ff8b7e7c2c384901c9dbcfe85e`

```dockerfile
```

-	Layers:
	-	`sha256:ce615ab0f8c4a865b6824f07178a2008853924cd2d8fe48cb966274fff6934e4`  
		Last Modified: Fri, 11 Dec 2026 20:14:54 GMT  
		Size: 27.4 KB (27394 bytes)  
		MIME: application/vnd.in-toto+json

## `clickhouse:26.10.27.16`

```console
$ docker pull clickhouse@sha256:7f92c5173af3971919a9310d82ac15527f22de7d011d94de89e432bab04cbfc1
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `clickhouse:26.10.27.16` - linux; amd64

```console
$ docker pull clickhouse@sha256:381bfadd553b078ff46960706cb2b07628681a0190afc329c8b43d9c68e0fd13
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **309.3 MB (309279213 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:35c82167ae98e23a012c9720964725be11425e852a422952d1a11ee108d7aa56`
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
# Fri, 11 Dec 2026 20:14:19 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Fri, 11 Dec 2026 20:14:19 GMT
ARG apt_archive=http://archive.ubuntu.com
# Fri, 11 Dec 2026 20:14:19 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Fri, 11 Dec 2026 20:14:19 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Fri, 11 Dec 2026 20:14:19 GMT
ARG REPO_CHANNEL=stable
# Fri, 11 Dec 2026 20:14:19 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Fri, 11 Dec 2026 20:14:19 GMT
ARG VERSION=26.10.27.16
# Fri, 11 Dec 2026 20:14:19 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Fri, 11 Dec 2026 20:14:48 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.27.16 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update --error-on=any     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Fri, 11 Dec 2026 20:14:48 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.27.16 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Fri, 11 Dec 2026 20:14:49 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.27.16 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Fri, 11 Dec 2026 20:14:49 GMT
ENV LANG=en_US.UTF-8
# Fri, 11 Dec 2026 20:14:49 GMT
ENV TZ=UTC
# Fri, 11 Dec 2026 20:14:49 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.27.16 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Fri, 11 Dec 2026 20:14:49 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Fri, 11 Dec 2026 20:14:49 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Fri, 11 Dec 2026 20:14:49 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Fri, 11 Dec 2026 20:14:49 GMT
VOLUME [/var/lib/clickhouse]
# Fri, 11 Dec 2026 20:14:49 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Fri, 11 Dec 2026 20:14:49 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:ba082564e6605eeb2e1abc91a762985d2e8afea393433de08e798c1eee36d028`  
		Last Modified: Tue, 17 Nov 2026 10:29:03 GMT  
		Size: 30.1 MB (30069815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1f0eb6216bf15d7fc9d5966a0ecd073bead96b9008a771f234d743a7be93a969`  
		Last Modified: Fri, 11 Dec 2026 20:15:24 GMT  
		Size: 7.5 MB (7533268 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ea40272d7774e82fe6d6fa39f4922fe6810c3c4871fb4e8ec20a62b8d8895b86`  
		Last Modified: Fri, 11 Dec 2026 20:15:30 GMT  
		Size: 270.8 MB (270805817 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:75946f0d1ded7f1d80d5ea59014aa688fb436a7e9f98cca264b0d4cc5c5a1345`  
		Last Modified: Fri, 11 Dec 2026 20:15:23 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d095cd9001009590c0a9510a888fc5d876be07ce871666d831c2c8e98583fa36`  
		Last Modified: Fri, 11 Dec 2026 20:15:23 GMT  
		Size: 865.7 KB (865746 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:15b1180b49af67058a191b79e2a804e595cbb3fbedcda53c58f5909147f2b8a3`  
		Last Modified: Fri, 11 Dec 2026 20:15:24 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f4a43776222b71f3e51f183fb3bbc683396adf442bc4961ee845ee7c210d85a9`  
		Last Modified: Fri, 11 Dec 2026 20:15:25 GMT  
		Size: 361.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6683d5f753dc9bbf8da114b29d8287db9704affa0c33cceb9c5182a87a92bca5`  
		Last Modified: Fri, 11 Dec 2026 20:15:25 GMT  
		Size: 3.9 KB (3904 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.10.27.16` - unknown; unknown

```console
$ docker pull clickhouse@sha256:bb2c67330ae2519841f1ea252e317af7c796a93614d3e2b11c1d53822c21bcfe
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.2 KB (27205 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:30bf01aa521f0294ed235cc30e00ca3b69617fed70fcb77a685305c826ec959a`

```dockerfile
```

-	Layers:
	-	`sha256:c4d1c3670ae192626709be39026ff30c08bd65e648c526bf0bd901f2f55dd2ae`  
		Last Modified: Fri, 11 Dec 2026 20:15:23 GMT  
		Size: 27.2 KB (27205 bytes)  
		MIME: application/vnd.in-toto+json

### `clickhouse:26.10.27.16` - linux; arm64 variant v8

```console
$ docker pull clickhouse@sha256:1e03548b29653837de4528a2bf32783c29251da1d9c269f506982fd2df681c56
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **283.3 MB (283341913 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b565c3dbb221d1407e311a8a95bd6f7ffe587d50cc6b27c80c6a335ba18c0553`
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
# Fri, 11 Dec 2026 20:13:57 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Fri, 11 Dec 2026 20:13:57 GMT
ARG apt_archive=http://archive.ubuntu.com
# Fri, 11 Dec 2026 20:13:57 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Fri, 11 Dec 2026 20:13:57 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Fri, 11 Dec 2026 20:13:57 GMT
ARG REPO_CHANNEL=stable
# Fri, 11 Dec 2026 20:13:57 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Fri, 11 Dec 2026 20:13:57 GMT
ARG VERSION=26.10.27.16
# Fri, 11 Dec 2026 20:13:57 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Fri, 11 Dec 2026 20:14:27 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.27.16 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update --error-on=any     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Fri, 11 Dec 2026 20:14:27 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.27.16 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Fri, 11 Dec 2026 20:14:28 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.27.16 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Fri, 11 Dec 2026 20:14:28 GMT
ENV LANG=en_US.UTF-8
# Fri, 11 Dec 2026 20:14:28 GMT
ENV TZ=UTC
# Fri, 11 Dec 2026 20:14:28 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.27.16 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Fri, 11 Dec 2026 20:14:28 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Fri, 11 Dec 2026 20:14:28 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Fri, 11 Dec 2026 20:14:28 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Fri, 11 Dec 2026 20:14:28 GMT
VOLUME [/var/lib/clickhouse]
# Fri, 11 Dec 2026 20:14:28 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Fri, 11 Dec 2026 20:14:28 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:f74d428f3a50d80794f319eb7946ab24cf864bf8f7b5ce874517630417932f0c`  
		Last Modified: Tue, 17 Nov 2026 10:29:10 GMT  
		Size: 28.0 MB (28001401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9061f56ea19423d26146e123e70cabb12842173e3edaf714217fb47b7c0650f1`  
		Last Modified: Fri, 11 Dec 2026 20:14:55 GMT  
		Size: 7.5 MB (7514492 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:07138676b17cd0861cdd30c58fa926d74a0377270e39bf4017d0d71e1fa2663d`  
		Last Modified: Fri, 11 Dec 2026 20:14:59 GMT  
		Size: 247.0 MB (246955704 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e2b77d19e4436416a3c8b96705af2f8f4705e1c3a7b2d7312b2bc3cf838a333b`  
		Last Modified: Fri, 11 Dec 2026 20:14:54 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e115a4c192b8a77f9adb9e5f59ac20938e519b639a5a8447ef9591310b2366c6`  
		Last Modified: Fri, 11 Dec 2026 20:14:54 GMT  
		Size: 865.8 KB (865750 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d1abc25253b051ce731ad259771dd422744c5614e20ae490d50ad67a22e3bd37`  
		Last Modified: Fri, 11 Dec 2026 20:14:56 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a7f9ad8979e5dce5d0b6d8db77ce3fe6a6b32af998d1f4622786ab937765bc16`  
		Last Modified: Fri, 11 Dec 2026 20:14:56 GMT  
		Size: 362.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5d49743dc5076346b213de2d121b5b62d6d6c09cfce4806fdd06af13f0cd23db`  
		Last Modified: Fri, 11 Dec 2026 20:14:56 GMT  
		Size: 3.9 KB (3902 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.10.27.16` - unknown; unknown

```console
$ docker pull clickhouse@sha256:a5e649d706d548a75c6a8d6041568892a1d1d4ddc85f0c83cfb8b8949ef984bc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.4 KB (27394 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3ad4d887c35e1cea123995acb3553f30a18dc0ff8b7e7c2c384901c9dbcfe85e`

```dockerfile
```

-	Layers:
	-	`sha256:ce615ab0f8c4a865b6824f07178a2008853924cd2d8fe48cb966274fff6934e4`  
		Last Modified: Fri, 11 Dec 2026 20:14:54 GMT  
		Size: 27.4 KB (27394 bytes)  
		MIME: application/vnd.in-toto+json

## `clickhouse:26.10.27.16-jammy`

```console
$ docker pull clickhouse@sha256:7f92c5173af3971919a9310d82ac15527f22de7d011d94de89e432bab04cbfc1
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `clickhouse:26.10.27.16-jammy` - linux; amd64

```console
$ docker pull clickhouse@sha256:381bfadd553b078ff46960706cb2b07628681a0190afc329c8b43d9c68e0fd13
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **309.3 MB (309279213 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:35c82167ae98e23a012c9720964725be11425e852a422952d1a11ee108d7aa56`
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
# Fri, 11 Dec 2026 20:14:19 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Fri, 11 Dec 2026 20:14:19 GMT
ARG apt_archive=http://archive.ubuntu.com
# Fri, 11 Dec 2026 20:14:19 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Fri, 11 Dec 2026 20:14:19 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Fri, 11 Dec 2026 20:14:19 GMT
ARG REPO_CHANNEL=stable
# Fri, 11 Dec 2026 20:14:19 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Fri, 11 Dec 2026 20:14:19 GMT
ARG VERSION=26.10.27.16
# Fri, 11 Dec 2026 20:14:19 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Fri, 11 Dec 2026 20:14:48 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.27.16 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update --error-on=any     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Fri, 11 Dec 2026 20:14:48 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.27.16 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Fri, 11 Dec 2026 20:14:49 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.27.16 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Fri, 11 Dec 2026 20:14:49 GMT
ENV LANG=en_US.UTF-8
# Fri, 11 Dec 2026 20:14:49 GMT
ENV TZ=UTC
# Fri, 11 Dec 2026 20:14:49 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.27.16 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Fri, 11 Dec 2026 20:14:49 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Fri, 11 Dec 2026 20:14:49 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Fri, 11 Dec 2026 20:14:49 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Fri, 11 Dec 2026 20:14:49 GMT
VOLUME [/var/lib/clickhouse]
# Fri, 11 Dec 2026 20:14:49 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Fri, 11 Dec 2026 20:14:49 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:ba082564e6605eeb2e1abc91a762985d2e8afea393433de08e798c1eee36d028`  
		Last Modified: Tue, 17 Nov 2026 10:29:03 GMT  
		Size: 30.1 MB (30069815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1f0eb6216bf15d7fc9d5966a0ecd073bead96b9008a771f234d743a7be93a969`  
		Last Modified: Fri, 11 Dec 2026 20:15:24 GMT  
		Size: 7.5 MB (7533268 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ea40272d7774e82fe6d6fa39f4922fe6810c3c4871fb4e8ec20a62b8d8895b86`  
		Last Modified: Fri, 11 Dec 2026 20:15:30 GMT  
		Size: 270.8 MB (270805817 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:75946f0d1ded7f1d80d5ea59014aa688fb436a7e9f98cca264b0d4cc5c5a1345`  
		Last Modified: Fri, 11 Dec 2026 20:15:23 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d095cd9001009590c0a9510a888fc5d876be07ce871666d831c2c8e98583fa36`  
		Last Modified: Fri, 11 Dec 2026 20:15:23 GMT  
		Size: 865.7 KB (865746 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:15b1180b49af67058a191b79e2a804e595cbb3fbedcda53c58f5909147f2b8a3`  
		Last Modified: Fri, 11 Dec 2026 20:15:24 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f4a43776222b71f3e51f183fb3bbc683396adf442bc4961ee845ee7c210d85a9`  
		Last Modified: Fri, 11 Dec 2026 20:15:25 GMT  
		Size: 361.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6683d5f753dc9bbf8da114b29d8287db9704affa0c33cceb9c5182a87a92bca5`  
		Last Modified: Fri, 11 Dec 2026 20:15:25 GMT  
		Size: 3.9 KB (3904 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.10.27.16-jammy` - unknown; unknown

```console
$ docker pull clickhouse@sha256:bb2c67330ae2519841f1ea252e317af7c796a93614d3e2b11c1d53822c21bcfe
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.2 KB (27205 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:30bf01aa521f0294ed235cc30e00ca3b69617fed70fcb77a685305c826ec959a`

```dockerfile
```

-	Layers:
	-	`sha256:c4d1c3670ae192626709be39026ff30c08bd65e648c526bf0bd901f2f55dd2ae`  
		Last Modified: Fri, 11 Dec 2026 20:15:23 GMT  
		Size: 27.2 KB (27205 bytes)  
		MIME: application/vnd.in-toto+json

### `clickhouse:26.10.27.16-jammy` - linux; arm64 variant v8

```console
$ docker pull clickhouse@sha256:1e03548b29653837de4528a2bf32783c29251da1d9c269f506982fd2df681c56
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **283.3 MB (283341913 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b565c3dbb221d1407e311a8a95bd6f7ffe587d50cc6b27c80c6a335ba18c0553`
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
# Fri, 11 Dec 2026 20:13:57 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Fri, 11 Dec 2026 20:13:57 GMT
ARG apt_archive=http://archive.ubuntu.com
# Fri, 11 Dec 2026 20:13:57 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Fri, 11 Dec 2026 20:13:57 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Fri, 11 Dec 2026 20:13:57 GMT
ARG REPO_CHANNEL=stable
# Fri, 11 Dec 2026 20:13:57 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Fri, 11 Dec 2026 20:13:57 GMT
ARG VERSION=26.10.27.16
# Fri, 11 Dec 2026 20:13:57 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Fri, 11 Dec 2026 20:14:27 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.27.16 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update --error-on=any     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Fri, 11 Dec 2026 20:14:27 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.27.16 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Fri, 11 Dec 2026 20:14:28 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.27.16 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Fri, 11 Dec 2026 20:14:28 GMT
ENV LANG=en_US.UTF-8
# Fri, 11 Dec 2026 20:14:28 GMT
ENV TZ=UTC
# Fri, 11 Dec 2026 20:14:28 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.10.27.16 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Fri, 11 Dec 2026 20:14:28 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Fri, 11 Dec 2026 20:14:28 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Fri, 11 Dec 2026 20:14:28 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Fri, 11 Dec 2026 20:14:28 GMT
VOLUME [/var/lib/clickhouse]
# Fri, 11 Dec 2026 20:14:28 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Fri, 11 Dec 2026 20:14:28 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:f74d428f3a50d80794f319eb7946ab24cf864bf8f7b5ce874517630417932f0c`  
		Last Modified: Tue, 17 Nov 2026 10:29:10 GMT  
		Size: 28.0 MB (28001401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9061f56ea19423d26146e123e70cabb12842173e3edaf714217fb47b7c0650f1`  
		Last Modified: Fri, 11 Dec 2026 20:14:55 GMT  
		Size: 7.5 MB (7514492 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:07138676b17cd0861cdd30c58fa926d74a0377270e39bf4017d0d71e1fa2663d`  
		Last Modified: Fri, 11 Dec 2026 20:14:59 GMT  
		Size: 247.0 MB (246955704 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e2b77d19e4436416a3c8b96705af2f8f4705e1c3a7b2d7312b2bc3cf838a333b`  
		Last Modified: Fri, 11 Dec 2026 20:14:54 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e115a4c192b8a77f9adb9e5f59ac20938e519b639a5a8447ef9591310b2366c6`  
		Last Modified: Fri, 11 Dec 2026 20:14:54 GMT  
		Size: 865.8 KB (865750 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d1abc25253b051ce731ad259771dd422744c5614e20ae490d50ad67a22e3bd37`  
		Last Modified: Fri, 11 Dec 2026 20:14:56 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a7f9ad8979e5dce5d0b6d8db77ce3fe6a6b32af998d1f4622786ab937765bc16`  
		Last Modified: Fri, 11 Dec 2026 20:14:56 GMT  
		Size: 362.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5d49743dc5076346b213de2d121b5b62d6d6c09cfce4806fdd06af13f0cd23db`  
		Last Modified: Fri, 11 Dec 2026 20:14:56 GMT  
		Size: 3.9 KB (3902 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.10.27.16-jammy` - unknown; unknown

```console
$ docker pull clickhouse@sha256:a5e649d706d548a75c6a8d6041568892a1d1d4ddc85f0c83cfb8b8949ef984bc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.4 KB (27394 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3ad4d887c35e1cea123995acb3553f30a18dc0ff8b7e7c2c384901c9dbcfe85e`

```dockerfile
```

-	Layers:
	-	`sha256:ce615ab0f8c4a865b6824f07178a2008853924cd2d8fe48cb966274fff6934e4`  
		Last Modified: Fri, 11 Dec 2026 20:14:54 GMT  
		Size: 27.4 KB (27394 bytes)  
		MIME: application/vnd.in-toto+json

## `clickhouse:26.11`

```console
$ docker pull clickhouse@sha256:12ea7595c47438b3c01e7171d1c06d413d6b676c31ea0d5adbf2425d668fc217
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `clickhouse:26.11` - linux; amd64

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

### `clickhouse:26.11` - unknown; unknown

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

### `clickhouse:26.11` - linux; arm64 variant v8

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

### `clickhouse:26.11` - unknown; unknown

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

## `clickhouse:26.11-jammy`

```console
$ docker pull clickhouse@sha256:12ea7595c47438b3c01e7171d1c06d413d6b676c31ea0d5adbf2425d668fc217
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `clickhouse:26.11-jammy` - linux; amd64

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

### `clickhouse:26.11-jammy` - unknown; unknown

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

### `clickhouse:26.11-jammy` - linux; arm64 variant v8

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

### `clickhouse:26.11-jammy` - unknown; unknown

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

## `clickhouse:26.11.16`

```console
$ docker pull clickhouse@sha256:12ea7595c47438b3c01e7171d1c06d413d6b676c31ea0d5adbf2425d668fc217
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `clickhouse:26.11.16` - linux; amd64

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

### `clickhouse:26.11.16` - unknown; unknown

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

### `clickhouse:26.11.16` - linux; arm64 variant v8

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

### `clickhouse:26.11.16` - unknown; unknown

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

## `clickhouse:26.11.16-jammy`

```console
$ docker pull clickhouse@sha256:12ea7595c47438b3c01e7171d1c06d413d6b676c31ea0d5adbf2425d668fc217
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `clickhouse:26.11.16-jammy` - linux; amd64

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

### `clickhouse:26.11.16-jammy` - unknown; unknown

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

### `clickhouse:26.11.16-jammy` - linux; arm64 variant v8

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

### `clickhouse:26.11.16-jammy` - unknown; unknown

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

## `clickhouse:26.11.16.15`

```console
$ docker pull clickhouse@sha256:12ea7595c47438b3c01e7171d1c06d413d6b676c31ea0d5adbf2425d668fc217
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `clickhouse:26.11.16.15` - linux; amd64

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

### `clickhouse:26.11.16.15` - unknown; unknown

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

### `clickhouse:26.11.16.15` - linux; arm64 variant v8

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

### `clickhouse:26.11.16.15` - unknown; unknown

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

## `clickhouse:26.11.16.15-jammy`

```console
$ docker pull clickhouse@sha256:12ea7595c47438b3c01e7171d1c06d413d6b676c31ea0d5adbf2425d668fc217
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `clickhouse:26.11.16.15-jammy` - linux; amd64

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

### `clickhouse:26.11.16.15-jammy` - unknown; unknown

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

### `clickhouse:26.11.16.15-jammy` - linux; arm64 variant v8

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

### `clickhouse:26.11.16.15-jammy` - unknown; unknown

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

## `clickhouse:26.3`

```console
$ docker pull clickhouse@sha256:472077d4d322cb8214776db78a43036e23740479ca47ac9816462bfc8c79203f
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `clickhouse:26.3` - linux; amd64

```console
$ docker pull clickhouse@sha256:ec7de56073f7b81e0e3d257d24883a616b3ba689a8bde9893e418f42e37bc692
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **269.4 MB (269436769 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c6415e7b64ab37ba3cf8ca94f91b10853520c80f6aae503d1b4fde21104b3c0d`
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
# Fri, 04 Dec 2026 18:16:22 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Fri, 04 Dec 2026 18:16:22 GMT
ARG apt_archive=http://archive.ubuntu.com
# Fri, 04 Dec 2026 18:16:22 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com
RUN sed -i "s|http://archive.ubuntu.com|${apt_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Fri, 04 Dec 2026 18:16:22 GMT
ARG REPO_CHANNEL=stable
# Fri, 04 Dec 2026 18:16:22 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Fri, 04 Dec 2026 18:16:22 GMT
ARG VERSION=26.3.77.6
# Fri, 04 Dec 2026 18:16:22 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Fri, 04 Dec 2026 18:16:49 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.77.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Fri, 04 Dec 2026 18:16:49 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.77.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Fri, 04 Dec 2026 18:16:50 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.77.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Fri, 04 Dec 2026 18:16:50 GMT
ENV LANG=en_US.UTF-8
# Fri, 04 Dec 2026 18:16:50 GMT
ENV TZ=UTC
# Fri, 04 Dec 2026 18:16:50 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.77.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Fri, 04 Dec 2026 18:16:50 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Fri, 04 Dec 2026 18:16:50 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Fri, 04 Dec 2026 18:16:50 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Fri, 04 Dec 2026 18:16:50 GMT
VOLUME [/var/lib/clickhouse]
# Fri, 04 Dec 2026 18:16:50 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Fri, 04 Dec 2026 18:16:50 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:ba082564e6605eeb2e1abc91a762985d2e8afea393433de08e798c1eee36d028`  
		Last Modified: Tue, 17 Nov 2026 10:29:03 GMT  
		Size: 30.1 MB (30069815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1b59fc61177e3320a17d49936efa176ee7e605c708b988b2267a2cab149bfe94`  
		Last Modified: Fri, 04 Dec 2026 18:17:16 GMT  
		Size: 7.5 MB (7532610 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ec7002806f1f6b640c96d1dffe9785aa992c18e2f8cdbf7d74353d80fa188553`  
		Last Modified: Fri, 04 Dec 2026 18:17:21 GMT  
		Size: 231.0 MB (230964297 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:14ef100312c6110215cc67961de61224e674d931cce9e8b7ef60780375fcf1ea`  
		Last Modified: Fri, 04 Dec 2026 18:17:16 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9b550dcdb71583fe09b17a9968b2625e3e344b21b6b02d0ee35b309db6a5c0e8`  
		Last Modified: Fri, 04 Dec 2026 18:17:16 GMT  
		Size: 865.7 KB (865749 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e28ca4da68f187d2c2be328f90768cb4459d43ff2db68c2ff306aec8a0ea09a7`  
		Last Modified: Fri, 04 Dec 2026 18:17:17 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:051661365c53217d9c28c43798ac066254c148d6879f06055179cb0dc55426f7`  
		Last Modified: Fri, 04 Dec 2026 18:17:17 GMT  
		Size: 360.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d81499c3b4a807960ee3c175980053c5a8d26293e78621ecce31b908c616a865`  
		Last Modified: Fri, 04 Dec 2026 18:17:18 GMT  
		Size: 3.6 KB (3637 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.3` - unknown; unknown

```console
$ docker pull clickhouse@sha256:a4ac11a956430eac84fbb907c461360d415f779712693d60aaffed2a3c4c799b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **26.2 KB (26224 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7aeb4b069b99a1ff19934e5f1431a4cb5bebb055cbd54d25475e30a9765b332b`

```dockerfile
```

-	Layers:
	-	`sha256:548ca9403d5199606363a2744798e1b74b5aebe997c36d2589425999c2433d9d`  
		Last Modified: Fri, 04 Dec 2026 18:17:16 GMT  
		Size: 26.2 KB (26224 bytes)  
		MIME: application/vnd.in-toto+json

### `clickhouse:26.3` - linux; arm64 variant v8

```console
$ docker pull clickhouse@sha256:3be58fc290d990967a01789a70bd497f2de2282be33f4f023581ae4aa443edd4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **251.8 MB (251808656 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1affbaa7dfc0aec52f6b3ec02756136eb7e6781123d3f88e0562ce68c84fda38`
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
# Fri, 04 Dec 2026 18:43:28 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Fri, 04 Dec 2026 18:43:28 GMT
ARG apt_archive=http://archive.ubuntu.com
# Fri, 04 Dec 2026 18:43:28 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com
RUN sed -i "s|http://archive.ubuntu.com|${apt_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Fri, 04 Dec 2026 18:43:28 GMT
ARG REPO_CHANNEL=stable
# Fri, 04 Dec 2026 18:43:28 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Fri, 04 Dec 2026 18:43:28 GMT
ARG VERSION=26.3.77.6
# Fri, 04 Dec 2026 18:43:28 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Fri, 04 Dec 2026 18:43:55 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.77.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Fri, 04 Dec 2026 18:43:55 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.77.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Fri, 04 Dec 2026 18:43:57 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.77.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Fri, 04 Dec 2026 18:43:57 GMT
ENV LANG=en_US.UTF-8
# Fri, 04 Dec 2026 18:43:57 GMT
ENV TZ=UTC
# Fri, 04 Dec 2026 18:43:57 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.77.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Fri, 04 Dec 2026 18:43:57 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Fri, 04 Dec 2026 18:43:57 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Fri, 04 Dec 2026 18:43:57 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Fri, 04 Dec 2026 18:43:57 GMT
VOLUME [/var/lib/clickhouse]
# Fri, 04 Dec 2026 18:43:57 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Fri, 04 Dec 2026 18:43:57 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:f74d428f3a50d80794f319eb7946ab24cf864bf8f7b5ce874517630417932f0c`  
		Last Modified: Tue, 17 Nov 2026 10:29:10 GMT  
		Size: 28.0 MB (28001401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1ebf4f412cfffe821cb32e10155e327d5b381e0e1f407f391ba5182ba397d83f`  
		Last Modified: Fri, 04 Dec 2026 18:44:19 GMT  
		Size: 7.5 MB (7514052 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7e23f0a4ed60ecf5f7b1f2bd0f6f2a6b9f0fa3f1af567f6a377c9bdcd2aa42ec`  
		Last Modified: Fri, 04 Dec 2026 18:44:23 GMT  
		Size: 215.4 MB (215423163 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a9ac5426c1a51aecd22ee26df72c59e059b03f322ce1270a2292351e8ce42042`  
		Last Modified: Fri, 04 Dec 2026 18:44:19 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c464ebdcfb3fa4d1c4e9b9fedd75cee7e90e44d36c4566287cdb373e7b05791a`  
		Last Modified: Fri, 04 Dec 2026 18:44:19 GMT  
		Size: 865.7 KB (865747 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8611505d1e670f8acf5c5e6151c47fbc7b4ca72cc7c2101ca89a2adf2a918df6`  
		Last Modified: Fri, 04 Dec 2026 18:44:20 GMT  
		Size: 113.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5f8274538cf711bf765c144988d0ed02bdda95a3b659eea7a1a57c785a42ee0e`  
		Last Modified: Fri, 04 Dec 2026 18:44:20 GMT  
		Size: 360.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48ab314dc0b2a2e44a903ec4518abe331daa7e50dd01104870b0dc70bc4a4451`  
		Last Modified: Fri, 04 Dec 2026 18:44:20 GMT  
		Size: 3.6 KB (3634 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.3` - unknown; unknown

```console
$ docker pull clickhouse@sha256:9a667623f36ef5c8de92fab97a4de4ea30faa8883d3d9b0bc19a6996ef56ffaa
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **26.4 KB (26411 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9a69f25d1ab3ef3f61859c810b03fd1356756095889dd20587178ce5aa986745`

```dockerfile
```

-	Layers:
	-	`sha256:91717e1c7aa2eeb76ee0095c695c6e30fbbb3ba83dfa34e8e5a4fc954b0bf45a`  
		Last Modified: Fri, 04 Dec 2026 18:44:19 GMT  
		Size: 26.4 KB (26411 bytes)  
		MIME: application/vnd.in-toto+json

## `clickhouse:26.3-jammy`

```console
$ docker pull clickhouse@sha256:472077d4d322cb8214776db78a43036e23740479ca47ac9816462bfc8c79203f
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `clickhouse:26.3-jammy` - linux; amd64

```console
$ docker pull clickhouse@sha256:ec7de56073f7b81e0e3d257d24883a616b3ba689a8bde9893e418f42e37bc692
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **269.4 MB (269436769 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c6415e7b64ab37ba3cf8ca94f91b10853520c80f6aae503d1b4fde21104b3c0d`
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
# Fri, 04 Dec 2026 18:16:22 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Fri, 04 Dec 2026 18:16:22 GMT
ARG apt_archive=http://archive.ubuntu.com
# Fri, 04 Dec 2026 18:16:22 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com
RUN sed -i "s|http://archive.ubuntu.com|${apt_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Fri, 04 Dec 2026 18:16:22 GMT
ARG REPO_CHANNEL=stable
# Fri, 04 Dec 2026 18:16:22 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Fri, 04 Dec 2026 18:16:22 GMT
ARG VERSION=26.3.77.6
# Fri, 04 Dec 2026 18:16:22 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Fri, 04 Dec 2026 18:16:49 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.77.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Fri, 04 Dec 2026 18:16:49 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.77.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Fri, 04 Dec 2026 18:16:50 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.77.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Fri, 04 Dec 2026 18:16:50 GMT
ENV LANG=en_US.UTF-8
# Fri, 04 Dec 2026 18:16:50 GMT
ENV TZ=UTC
# Fri, 04 Dec 2026 18:16:50 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.77.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Fri, 04 Dec 2026 18:16:50 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Fri, 04 Dec 2026 18:16:50 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Fri, 04 Dec 2026 18:16:50 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Fri, 04 Dec 2026 18:16:50 GMT
VOLUME [/var/lib/clickhouse]
# Fri, 04 Dec 2026 18:16:50 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Fri, 04 Dec 2026 18:16:50 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:ba082564e6605eeb2e1abc91a762985d2e8afea393433de08e798c1eee36d028`  
		Last Modified: Tue, 17 Nov 2026 10:29:03 GMT  
		Size: 30.1 MB (30069815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1b59fc61177e3320a17d49936efa176ee7e605c708b988b2267a2cab149bfe94`  
		Last Modified: Fri, 04 Dec 2026 18:17:16 GMT  
		Size: 7.5 MB (7532610 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ec7002806f1f6b640c96d1dffe9785aa992c18e2f8cdbf7d74353d80fa188553`  
		Last Modified: Fri, 04 Dec 2026 18:17:21 GMT  
		Size: 231.0 MB (230964297 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:14ef100312c6110215cc67961de61224e674d931cce9e8b7ef60780375fcf1ea`  
		Last Modified: Fri, 04 Dec 2026 18:17:16 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9b550dcdb71583fe09b17a9968b2625e3e344b21b6b02d0ee35b309db6a5c0e8`  
		Last Modified: Fri, 04 Dec 2026 18:17:16 GMT  
		Size: 865.7 KB (865749 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e28ca4da68f187d2c2be328f90768cb4459d43ff2db68c2ff306aec8a0ea09a7`  
		Last Modified: Fri, 04 Dec 2026 18:17:17 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:051661365c53217d9c28c43798ac066254c148d6879f06055179cb0dc55426f7`  
		Last Modified: Fri, 04 Dec 2026 18:17:17 GMT  
		Size: 360.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d81499c3b4a807960ee3c175980053c5a8d26293e78621ecce31b908c616a865`  
		Last Modified: Fri, 04 Dec 2026 18:17:18 GMT  
		Size: 3.6 KB (3637 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.3-jammy` - unknown; unknown

```console
$ docker pull clickhouse@sha256:a4ac11a956430eac84fbb907c461360d415f779712693d60aaffed2a3c4c799b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **26.2 KB (26224 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7aeb4b069b99a1ff19934e5f1431a4cb5bebb055cbd54d25475e30a9765b332b`

```dockerfile
```

-	Layers:
	-	`sha256:548ca9403d5199606363a2744798e1b74b5aebe997c36d2589425999c2433d9d`  
		Last Modified: Fri, 04 Dec 2026 18:17:16 GMT  
		Size: 26.2 KB (26224 bytes)  
		MIME: application/vnd.in-toto+json

### `clickhouse:26.3-jammy` - linux; arm64 variant v8

```console
$ docker pull clickhouse@sha256:3be58fc290d990967a01789a70bd497f2de2282be33f4f023581ae4aa443edd4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **251.8 MB (251808656 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1affbaa7dfc0aec52f6b3ec02756136eb7e6781123d3f88e0562ce68c84fda38`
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
# Fri, 04 Dec 2026 18:43:28 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Fri, 04 Dec 2026 18:43:28 GMT
ARG apt_archive=http://archive.ubuntu.com
# Fri, 04 Dec 2026 18:43:28 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com
RUN sed -i "s|http://archive.ubuntu.com|${apt_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Fri, 04 Dec 2026 18:43:28 GMT
ARG REPO_CHANNEL=stable
# Fri, 04 Dec 2026 18:43:28 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Fri, 04 Dec 2026 18:43:28 GMT
ARG VERSION=26.3.77.6
# Fri, 04 Dec 2026 18:43:28 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Fri, 04 Dec 2026 18:43:55 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.77.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Fri, 04 Dec 2026 18:43:55 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.77.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Fri, 04 Dec 2026 18:43:57 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.77.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Fri, 04 Dec 2026 18:43:57 GMT
ENV LANG=en_US.UTF-8
# Fri, 04 Dec 2026 18:43:57 GMT
ENV TZ=UTC
# Fri, 04 Dec 2026 18:43:57 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.77.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Fri, 04 Dec 2026 18:43:57 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Fri, 04 Dec 2026 18:43:57 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Fri, 04 Dec 2026 18:43:57 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Fri, 04 Dec 2026 18:43:57 GMT
VOLUME [/var/lib/clickhouse]
# Fri, 04 Dec 2026 18:43:57 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Fri, 04 Dec 2026 18:43:57 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:f74d428f3a50d80794f319eb7946ab24cf864bf8f7b5ce874517630417932f0c`  
		Last Modified: Tue, 17 Nov 2026 10:29:10 GMT  
		Size: 28.0 MB (28001401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1ebf4f412cfffe821cb32e10155e327d5b381e0e1f407f391ba5182ba397d83f`  
		Last Modified: Fri, 04 Dec 2026 18:44:19 GMT  
		Size: 7.5 MB (7514052 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7e23f0a4ed60ecf5f7b1f2bd0f6f2a6b9f0fa3f1af567f6a377c9bdcd2aa42ec`  
		Last Modified: Fri, 04 Dec 2026 18:44:23 GMT  
		Size: 215.4 MB (215423163 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a9ac5426c1a51aecd22ee26df72c59e059b03f322ce1270a2292351e8ce42042`  
		Last Modified: Fri, 04 Dec 2026 18:44:19 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c464ebdcfb3fa4d1c4e9b9fedd75cee7e90e44d36c4566287cdb373e7b05791a`  
		Last Modified: Fri, 04 Dec 2026 18:44:19 GMT  
		Size: 865.7 KB (865747 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8611505d1e670f8acf5c5e6151c47fbc7b4ca72cc7c2101ca89a2adf2a918df6`  
		Last Modified: Fri, 04 Dec 2026 18:44:20 GMT  
		Size: 113.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5f8274538cf711bf765c144988d0ed02bdda95a3b659eea7a1a57c785a42ee0e`  
		Last Modified: Fri, 04 Dec 2026 18:44:20 GMT  
		Size: 360.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48ab314dc0b2a2e44a903ec4518abe331daa7e50dd01104870b0dc70bc4a4451`  
		Last Modified: Fri, 04 Dec 2026 18:44:20 GMT  
		Size: 3.6 KB (3634 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.3-jammy` - unknown; unknown

```console
$ docker pull clickhouse@sha256:9a667623f36ef5c8de92fab97a4de4ea30faa8883d3d9b0bc19a6996ef56ffaa
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **26.4 KB (26411 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9a69f25d1ab3ef3f61859c810b03fd1356756095889dd20587178ce5aa986745`

```dockerfile
```

-	Layers:
	-	`sha256:91717e1c7aa2eeb76ee0095c695c6e30fbbb3ba83dfa34e8e5a4fc954b0bf45a`  
		Last Modified: Fri, 04 Dec 2026 18:44:19 GMT  
		Size: 26.4 KB (26411 bytes)  
		MIME: application/vnd.in-toto+json

## `clickhouse:26.3.77`

```console
$ docker pull clickhouse@sha256:472077d4d322cb8214776db78a43036e23740479ca47ac9816462bfc8c79203f
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `clickhouse:26.3.77` - linux; amd64

```console
$ docker pull clickhouse@sha256:ec7de56073f7b81e0e3d257d24883a616b3ba689a8bde9893e418f42e37bc692
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **269.4 MB (269436769 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c6415e7b64ab37ba3cf8ca94f91b10853520c80f6aae503d1b4fde21104b3c0d`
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
# Fri, 04 Dec 2026 18:16:22 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Fri, 04 Dec 2026 18:16:22 GMT
ARG apt_archive=http://archive.ubuntu.com
# Fri, 04 Dec 2026 18:16:22 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com
RUN sed -i "s|http://archive.ubuntu.com|${apt_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Fri, 04 Dec 2026 18:16:22 GMT
ARG REPO_CHANNEL=stable
# Fri, 04 Dec 2026 18:16:22 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Fri, 04 Dec 2026 18:16:22 GMT
ARG VERSION=26.3.77.6
# Fri, 04 Dec 2026 18:16:22 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Fri, 04 Dec 2026 18:16:49 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.77.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Fri, 04 Dec 2026 18:16:49 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.77.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Fri, 04 Dec 2026 18:16:50 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.77.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Fri, 04 Dec 2026 18:16:50 GMT
ENV LANG=en_US.UTF-8
# Fri, 04 Dec 2026 18:16:50 GMT
ENV TZ=UTC
# Fri, 04 Dec 2026 18:16:50 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.77.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Fri, 04 Dec 2026 18:16:50 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Fri, 04 Dec 2026 18:16:50 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Fri, 04 Dec 2026 18:16:50 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Fri, 04 Dec 2026 18:16:50 GMT
VOLUME [/var/lib/clickhouse]
# Fri, 04 Dec 2026 18:16:50 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Fri, 04 Dec 2026 18:16:50 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:ba082564e6605eeb2e1abc91a762985d2e8afea393433de08e798c1eee36d028`  
		Last Modified: Tue, 17 Nov 2026 10:29:03 GMT  
		Size: 30.1 MB (30069815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1b59fc61177e3320a17d49936efa176ee7e605c708b988b2267a2cab149bfe94`  
		Last Modified: Fri, 04 Dec 2026 18:17:16 GMT  
		Size: 7.5 MB (7532610 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ec7002806f1f6b640c96d1dffe9785aa992c18e2f8cdbf7d74353d80fa188553`  
		Last Modified: Fri, 04 Dec 2026 18:17:21 GMT  
		Size: 231.0 MB (230964297 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:14ef100312c6110215cc67961de61224e674d931cce9e8b7ef60780375fcf1ea`  
		Last Modified: Fri, 04 Dec 2026 18:17:16 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9b550dcdb71583fe09b17a9968b2625e3e344b21b6b02d0ee35b309db6a5c0e8`  
		Last Modified: Fri, 04 Dec 2026 18:17:16 GMT  
		Size: 865.7 KB (865749 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e28ca4da68f187d2c2be328f90768cb4459d43ff2db68c2ff306aec8a0ea09a7`  
		Last Modified: Fri, 04 Dec 2026 18:17:17 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:051661365c53217d9c28c43798ac066254c148d6879f06055179cb0dc55426f7`  
		Last Modified: Fri, 04 Dec 2026 18:17:17 GMT  
		Size: 360.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d81499c3b4a807960ee3c175980053c5a8d26293e78621ecce31b908c616a865`  
		Last Modified: Fri, 04 Dec 2026 18:17:18 GMT  
		Size: 3.6 KB (3637 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.3.77` - unknown; unknown

```console
$ docker pull clickhouse@sha256:a4ac11a956430eac84fbb907c461360d415f779712693d60aaffed2a3c4c799b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **26.2 KB (26224 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7aeb4b069b99a1ff19934e5f1431a4cb5bebb055cbd54d25475e30a9765b332b`

```dockerfile
```

-	Layers:
	-	`sha256:548ca9403d5199606363a2744798e1b74b5aebe997c36d2589425999c2433d9d`  
		Last Modified: Fri, 04 Dec 2026 18:17:16 GMT  
		Size: 26.2 KB (26224 bytes)  
		MIME: application/vnd.in-toto+json

### `clickhouse:26.3.77` - linux; arm64 variant v8

```console
$ docker pull clickhouse@sha256:3be58fc290d990967a01789a70bd497f2de2282be33f4f023581ae4aa443edd4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **251.8 MB (251808656 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1affbaa7dfc0aec52f6b3ec02756136eb7e6781123d3f88e0562ce68c84fda38`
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
# Fri, 04 Dec 2026 18:43:28 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Fri, 04 Dec 2026 18:43:28 GMT
ARG apt_archive=http://archive.ubuntu.com
# Fri, 04 Dec 2026 18:43:28 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com
RUN sed -i "s|http://archive.ubuntu.com|${apt_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Fri, 04 Dec 2026 18:43:28 GMT
ARG REPO_CHANNEL=stable
# Fri, 04 Dec 2026 18:43:28 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Fri, 04 Dec 2026 18:43:28 GMT
ARG VERSION=26.3.77.6
# Fri, 04 Dec 2026 18:43:28 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Fri, 04 Dec 2026 18:43:55 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.77.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Fri, 04 Dec 2026 18:43:55 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.77.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Fri, 04 Dec 2026 18:43:57 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.77.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Fri, 04 Dec 2026 18:43:57 GMT
ENV LANG=en_US.UTF-8
# Fri, 04 Dec 2026 18:43:57 GMT
ENV TZ=UTC
# Fri, 04 Dec 2026 18:43:57 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.77.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Fri, 04 Dec 2026 18:43:57 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Fri, 04 Dec 2026 18:43:57 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Fri, 04 Dec 2026 18:43:57 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Fri, 04 Dec 2026 18:43:57 GMT
VOLUME [/var/lib/clickhouse]
# Fri, 04 Dec 2026 18:43:57 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Fri, 04 Dec 2026 18:43:57 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:f74d428f3a50d80794f319eb7946ab24cf864bf8f7b5ce874517630417932f0c`  
		Last Modified: Tue, 17 Nov 2026 10:29:10 GMT  
		Size: 28.0 MB (28001401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1ebf4f412cfffe821cb32e10155e327d5b381e0e1f407f391ba5182ba397d83f`  
		Last Modified: Fri, 04 Dec 2026 18:44:19 GMT  
		Size: 7.5 MB (7514052 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7e23f0a4ed60ecf5f7b1f2bd0f6f2a6b9f0fa3f1af567f6a377c9bdcd2aa42ec`  
		Last Modified: Fri, 04 Dec 2026 18:44:23 GMT  
		Size: 215.4 MB (215423163 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a9ac5426c1a51aecd22ee26df72c59e059b03f322ce1270a2292351e8ce42042`  
		Last Modified: Fri, 04 Dec 2026 18:44:19 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c464ebdcfb3fa4d1c4e9b9fedd75cee7e90e44d36c4566287cdb373e7b05791a`  
		Last Modified: Fri, 04 Dec 2026 18:44:19 GMT  
		Size: 865.7 KB (865747 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8611505d1e670f8acf5c5e6151c47fbc7b4ca72cc7c2101ca89a2adf2a918df6`  
		Last Modified: Fri, 04 Dec 2026 18:44:20 GMT  
		Size: 113.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5f8274538cf711bf765c144988d0ed02bdda95a3b659eea7a1a57c785a42ee0e`  
		Last Modified: Fri, 04 Dec 2026 18:44:20 GMT  
		Size: 360.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48ab314dc0b2a2e44a903ec4518abe331daa7e50dd01104870b0dc70bc4a4451`  
		Last Modified: Fri, 04 Dec 2026 18:44:20 GMT  
		Size: 3.6 KB (3634 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.3.77` - unknown; unknown

```console
$ docker pull clickhouse@sha256:9a667623f36ef5c8de92fab97a4de4ea30faa8883d3d9b0bc19a6996ef56ffaa
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **26.4 KB (26411 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9a69f25d1ab3ef3f61859c810b03fd1356756095889dd20587178ce5aa986745`

```dockerfile
```

-	Layers:
	-	`sha256:91717e1c7aa2eeb76ee0095c695c6e30fbbb3ba83dfa34e8e5a4fc954b0bf45a`  
		Last Modified: Fri, 04 Dec 2026 18:44:19 GMT  
		Size: 26.4 KB (26411 bytes)  
		MIME: application/vnd.in-toto+json

## `clickhouse:26.3.77-jammy`

```console
$ docker pull clickhouse@sha256:472077d4d322cb8214776db78a43036e23740479ca47ac9816462bfc8c79203f
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `clickhouse:26.3.77-jammy` - linux; amd64

```console
$ docker pull clickhouse@sha256:ec7de56073f7b81e0e3d257d24883a616b3ba689a8bde9893e418f42e37bc692
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **269.4 MB (269436769 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c6415e7b64ab37ba3cf8ca94f91b10853520c80f6aae503d1b4fde21104b3c0d`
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
# Fri, 04 Dec 2026 18:16:22 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Fri, 04 Dec 2026 18:16:22 GMT
ARG apt_archive=http://archive.ubuntu.com
# Fri, 04 Dec 2026 18:16:22 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com
RUN sed -i "s|http://archive.ubuntu.com|${apt_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Fri, 04 Dec 2026 18:16:22 GMT
ARG REPO_CHANNEL=stable
# Fri, 04 Dec 2026 18:16:22 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Fri, 04 Dec 2026 18:16:22 GMT
ARG VERSION=26.3.77.6
# Fri, 04 Dec 2026 18:16:22 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Fri, 04 Dec 2026 18:16:49 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.77.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Fri, 04 Dec 2026 18:16:49 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.77.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Fri, 04 Dec 2026 18:16:50 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.77.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Fri, 04 Dec 2026 18:16:50 GMT
ENV LANG=en_US.UTF-8
# Fri, 04 Dec 2026 18:16:50 GMT
ENV TZ=UTC
# Fri, 04 Dec 2026 18:16:50 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.77.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Fri, 04 Dec 2026 18:16:50 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Fri, 04 Dec 2026 18:16:50 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Fri, 04 Dec 2026 18:16:50 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Fri, 04 Dec 2026 18:16:50 GMT
VOLUME [/var/lib/clickhouse]
# Fri, 04 Dec 2026 18:16:50 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Fri, 04 Dec 2026 18:16:50 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:ba082564e6605eeb2e1abc91a762985d2e8afea393433de08e798c1eee36d028`  
		Last Modified: Tue, 17 Nov 2026 10:29:03 GMT  
		Size: 30.1 MB (30069815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1b59fc61177e3320a17d49936efa176ee7e605c708b988b2267a2cab149bfe94`  
		Last Modified: Fri, 04 Dec 2026 18:17:16 GMT  
		Size: 7.5 MB (7532610 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ec7002806f1f6b640c96d1dffe9785aa992c18e2f8cdbf7d74353d80fa188553`  
		Last Modified: Fri, 04 Dec 2026 18:17:21 GMT  
		Size: 231.0 MB (230964297 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:14ef100312c6110215cc67961de61224e674d931cce9e8b7ef60780375fcf1ea`  
		Last Modified: Fri, 04 Dec 2026 18:17:16 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9b550dcdb71583fe09b17a9968b2625e3e344b21b6b02d0ee35b309db6a5c0e8`  
		Last Modified: Fri, 04 Dec 2026 18:17:16 GMT  
		Size: 865.7 KB (865749 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e28ca4da68f187d2c2be328f90768cb4459d43ff2db68c2ff306aec8a0ea09a7`  
		Last Modified: Fri, 04 Dec 2026 18:17:17 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:051661365c53217d9c28c43798ac066254c148d6879f06055179cb0dc55426f7`  
		Last Modified: Fri, 04 Dec 2026 18:17:17 GMT  
		Size: 360.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d81499c3b4a807960ee3c175980053c5a8d26293e78621ecce31b908c616a865`  
		Last Modified: Fri, 04 Dec 2026 18:17:18 GMT  
		Size: 3.6 KB (3637 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.3.77-jammy` - unknown; unknown

```console
$ docker pull clickhouse@sha256:a4ac11a956430eac84fbb907c461360d415f779712693d60aaffed2a3c4c799b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **26.2 KB (26224 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7aeb4b069b99a1ff19934e5f1431a4cb5bebb055cbd54d25475e30a9765b332b`

```dockerfile
```

-	Layers:
	-	`sha256:548ca9403d5199606363a2744798e1b74b5aebe997c36d2589425999c2433d9d`  
		Last Modified: Fri, 04 Dec 2026 18:17:16 GMT  
		Size: 26.2 KB (26224 bytes)  
		MIME: application/vnd.in-toto+json

### `clickhouse:26.3.77-jammy` - linux; arm64 variant v8

```console
$ docker pull clickhouse@sha256:3be58fc290d990967a01789a70bd497f2de2282be33f4f023581ae4aa443edd4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **251.8 MB (251808656 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1affbaa7dfc0aec52f6b3ec02756136eb7e6781123d3f88e0562ce68c84fda38`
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
# Fri, 04 Dec 2026 18:43:28 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Fri, 04 Dec 2026 18:43:28 GMT
ARG apt_archive=http://archive.ubuntu.com
# Fri, 04 Dec 2026 18:43:28 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com
RUN sed -i "s|http://archive.ubuntu.com|${apt_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Fri, 04 Dec 2026 18:43:28 GMT
ARG REPO_CHANNEL=stable
# Fri, 04 Dec 2026 18:43:28 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Fri, 04 Dec 2026 18:43:28 GMT
ARG VERSION=26.3.77.6
# Fri, 04 Dec 2026 18:43:28 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Fri, 04 Dec 2026 18:43:55 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.77.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Fri, 04 Dec 2026 18:43:55 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.77.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Fri, 04 Dec 2026 18:43:57 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.77.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Fri, 04 Dec 2026 18:43:57 GMT
ENV LANG=en_US.UTF-8
# Fri, 04 Dec 2026 18:43:57 GMT
ENV TZ=UTC
# Fri, 04 Dec 2026 18:43:57 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.77.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Fri, 04 Dec 2026 18:43:57 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Fri, 04 Dec 2026 18:43:57 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Fri, 04 Dec 2026 18:43:57 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Fri, 04 Dec 2026 18:43:57 GMT
VOLUME [/var/lib/clickhouse]
# Fri, 04 Dec 2026 18:43:57 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Fri, 04 Dec 2026 18:43:57 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:f74d428f3a50d80794f319eb7946ab24cf864bf8f7b5ce874517630417932f0c`  
		Last Modified: Tue, 17 Nov 2026 10:29:10 GMT  
		Size: 28.0 MB (28001401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1ebf4f412cfffe821cb32e10155e327d5b381e0e1f407f391ba5182ba397d83f`  
		Last Modified: Fri, 04 Dec 2026 18:44:19 GMT  
		Size: 7.5 MB (7514052 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7e23f0a4ed60ecf5f7b1f2bd0f6f2a6b9f0fa3f1af567f6a377c9bdcd2aa42ec`  
		Last Modified: Fri, 04 Dec 2026 18:44:23 GMT  
		Size: 215.4 MB (215423163 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a9ac5426c1a51aecd22ee26df72c59e059b03f322ce1270a2292351e8ce42042`  
		Last Modified: Fri, 04 Dec 2026 18:44:19 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c464ebdcfb3fa4d1c4e9b9fedd75cee7e90e44d36c4566287cdb373e7b05791a`  
		Last Modified: Fri, 04 Dec 2026 18:44:19 GMT  
		Size: 865.7 KB (865747 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8611505d1e670f8acf5c5e6151c47fbc7b4ca72cc7c2101ca89a2adf2a918df6`  
		Last Modified: Fri, 04 Dec 2026 18:44:20 GMT  
		Size: 113.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5f8274538cf711bf765c144988d0ed02bdda95a3b659eea7a1a57c785a42ee0e`  
		Last Modified: Fri, 04 Dec 2026 18:44:20 GMT  
		Size: 360.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48ab314dc0b2a2e44a903ec4518abe331daa7e50dd01104870b0dc70bc4a4451`  
		Last Modified: Fri, 04 Dec 2026 18:44:20 GMT  
		Size: 3.6 KB (3634 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.3.77-jammy` - unknown; unknown

```console
$ docker pull clickhouse@sha256:9a667623f36ef5c8de92fab97a4de4ea30faa8883d3d9b0bc19a6996ef56ffaa
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **26.4 KB (26411 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9a69f25d1ab3ef3f61859c810b03fd1356756095889dd20587178ce5aa986745`

```dockerfile
```

-	Layers:
	-	`sha256:91717e1c7aa2eeb76ee0095c695c6e30fbbb3ba83dfa34e8e5a4fc954b0bf45a`  
		Last Modified: Fri, 04 Dec 2026 18:44:19 GMT  
		Size: 26.4 KB (26411 bytes)  
		MIME: application/vnd.in-toto+json

## `clickhouse:26.3.77.6`

```console
$ docker pull clickhouse@sha256:472077d4d322cb8214776db78a43036e23740479ca47ac9816462bfc8c79203f
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `clickhouse:26.3.77.6` - linux; amd64

```console
$ docker pull clickhouse@sha256:ec7de56073f7b81e0e3d257d24883a616b3ba689a8bde9893e418f42e37bc692
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **269.4 MB (269436769 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c6415e7b64ab37ba3cf8ca94f91b10853520c80f6aae503d1b4fde21104b3c0d`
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
# Fri, 04 Dec 2026 18:16:22 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Fri, 04 Dec 2026 18:16:22 GMT
ARG apt_archive=http://archive.ubuntu.com
# Fri, 04 Dec 2026 18:16:22 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com
RUN sed -i "s|http://archive.ubuntu.com|${apt_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Fri, 04 Dec 2026 18:16:22 GMT
ARG REPO_CHANNEL=stable
# Fri, 04 Dec 2026 18:16:22 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Fri, 04 Dec 2026 18:16:22 GMT
ARG VERSION=26.3.77.6
# Fri, 04 Dec 2026 18:16:22 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Fri, 04 Dec 2026 18:16:49 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.77.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Fri, 04 Dec 2026 18:16:49 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.77.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Fri, 04 Dec 2026 18:16:50 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.77.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Fri, 04 Dec 2026 18:16:50 GMT
ENV LANG=en_US.UTF-8
# Fri, 04 Dec 2026 18:16:50 GMT
ENV TZ=UTC
# Fri, 04 Dec 2026 18:16:50 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.77.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Fri, 04 Dec 2026 18:16:50 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Fri, 04 Dec 2026 18:16:50 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Fri, 04 Dec 2026 18:16:50 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Fri, 04 Dec 2026 18:16:50 GMT
VOLUME [/var/lib/clickhouse]
# Fri, 04 Dec 2026 18:16:50 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Fri, 04 Dec 2026 18:16:50 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:ba082564e6605eeb2e1abc91a762985d2e8afea393433de08e798c1eee36d028`  
		Last Modified: Tue, 17 Nov 2026 10:29:03 GMT  
		Size: 30.1 MB (30069815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1b59fc61177e3320a17d49936efa176ee7e605c708b988b2267a2cab149bfe94`  
		Last Modified: Fri, 04 Dec 2026 18:17:16 GMT  
		Size: 7.5 MB (7532610 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ec7002806f1f6b640c96d1dffe9785aa992c18e2f8cdbf7d74353d80fa188553`  
		Last Modified: Fri, 04 Dec 2026 18:17:21 GMT  
		Size: 231.0 MB (230964297 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:14ef100312c6110215cc67961de61224e674d931cce9e8b7ef60780375fcf1ea`  
		Last Modified: Fri, 04 Dec 2026 18:17:16 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9b550dcdb71583fe09b17a9968b2625e3e344b21b6b02d0ee35b309db6a5c0e8`  
		Last Modified: Fri, 04 Dec 2026 18:17:16 GMT  
		Size: 865.7 KB (865749 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e28ca4da68f187d2c2be328f90768cb4459d43ff2db68c2ff306aec8a0ea09a7`  
		Last Modified: Fri, 04 Dec 2026 18:17:17 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:051661365c53217d9c28c43798ac066254c148d6879f06055179cb0dc55426f7`  
		Last Modified: Fri, 04 Dec 2026 18:17:17 GMT  
		Size: 360.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d81499c3b4a807960ee3c175980053c5a8d26293e78621ecce31b908c616a865`  
		Last Modified: Fri, 04 Dec 2026 18:17:18 GMT  
		Size: 3.6 KB (3637 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.3.77.6` - unknown; unknown

```console
$ docker pull clickhouse@sha256:a4ac11a956430eac84fbb907c461360d415f779712693d60aaffed2a3c4c799b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **26.2 KB (26224 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7aeb4b069b99a1ff19934e5f1431a4cb5bebb055cbd54d25475e30a9765b332b`

```dockerfile
```

-	Layers:
	-	`sha256:548ca9403d5199606363a2744798e1b74b5aebe997c36d2589425999c2433d9d`  
		Last Modified: Fri, 04 Dec 2026 18:17:16 GMT  
		Size: 26.2 KB (26224 bytes)  
		MIME: application/vnd.in-toto+json

### `clickhouse:26.3.77.6` - linux; arm64 variant v8

```console
$ docker pull clickhouse@sha256:3be58fc290d990967a01789a70bd497f2de2282be33f4f023581ae4aa443edd4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **251.8 MB (251808656 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1affbaa7dfc0aec52f6b3ec02756136eb7e6781123d3f88e0562ce68c84fda38`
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
# Fri, 04 Dec 2026 18:43:28 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Fri, 04 Dec 2026 18:43:28 GMT
ARG apt_archive=http://archive.ubuntu.com
# Fri, 04 Dec 2026 18:43:28 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com
RUN sed -i "s|http://archive.ubuntu.com|${apt_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Fri, 04 Dec 2026 18:43:28 GMT
ARG REPO_CHANNEL=stable
# Fri, 04 Dec 2026 18:43:28 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Fri, 04 Dec 2026 18:43:28 GMT
ARG VERSION=26.3.77.6
# Fri, 04 Dec 2026 18:43:28 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Fri, 04 Dec 2026 18:43:55 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.77.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Fri, 04 Dec 2026 18:43:55 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.77.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Fri, 04 Dec 2026 18:43:57 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.77.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Fri, 04 Dec 2026 18:43:57 GMT
ENV LANG=en_US.UTF-8
# Fri, 04 Dec 2026 18:43:57 GMT
ENV TZ=UTC
# Fri, 04 Dec 2026 18:43:57 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.77.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Fri, 04 Dec 2026 18:43:57 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Fri, 04 Dec 2026 18:43:57 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Fri, 04 Dec 2026 18:43:57 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Fri, 04 Dec 2026 18:43:57 GMT
VOLUME [/var/lib/clickhouse]
# Fri, 04 Dec 2026 18:43:57 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Fri, 04 Dec 2026 18:43:57 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:f74d428f3a50d80794f319eb7946ab24cf864bf8f7b5ce874517630417932f0c`  
		Last Modified: Tue, 17 Nov 2026 10:29:10 GMT  
		Size: 28.0 MB (28001401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1ebf4f412cfffe821cb32e10155e327d5b381e0e1f407f391ba5182ba397d83f`  
		Last Modified: Fri, 04 Dec 2026 18:44:19 GMT  
		Size: 7.5 MB (7514052 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7e23f0a4ed60ecf5f7b1f2bd0f6f2a6b9f0fa3f1af567f6a377c9bdcd2aa42ec`  
		Last Modified: Fri, 04 Dec 2026 18:44:23 GMT  
		Size: 215.4 MB (215423163 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a9ac5426c1a51aecd22ee26df72c59e059b03f322ce1270a2292351e8ce42042`  
		Last Modified: Fri, 04 Dec 2026 18:44:19 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c464ebdcfb3fa4d1c4e9b9fedd75cee7e90e44d36c4566287cdb373e7b05791a`  
		Last Modified: Fri, 04 Dec 2026 18:44:19 GMT  
		Size: 865.7 KB (865747 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8611505d1e670f8acf5c5e6151c47fbc7b4ca72cc7c2101ca89a2adf2a918df6`  
		Last Modified: Fri, 04 Dec 2026 18:44:20 GMT  
		Size: 113.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5f8274538cf711bf765c144988d0ed02bdda95a3b659eea7a1a57c785a42ee0e`  
		Last Modified: Fri, 04 Dec 2026 18:44:20 GMT  
		Size: 360.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48ab314dc0b2a2e44a903ec4518abe331daa7e50dd01104870b0dc70bc4a4451`  
		Last Modified: Fri, 04 Dec 2026 18:44:20 GMT  
		Size: 3.6 KB (3634 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.3.77.6` - unknown; unknown

```console
$ docker pull clickhouse@sha256:9a667623f36ef5c8de92fab97a4de4ea30faa8883d3d9b0bc19a6996ef56ffaa
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **26.4 KB (26411 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9a69f25d1ab3ef3f61859c810b03fd1356756095889dd20587178ce5aa986745`

```dockerfile
```

-	Layers:
	-	`sha256:91717e1c7aa2eeb76ee0095c695c6e30fbbb3ba83dfa34e8e5a4fc954b0bf45a`  
		Last Modified: Fri, 04 Dec 2026 18:44:19 GMT  
		Size: 26.4 KB (26411 bytes)  
		MIME: application/vnd.in-toto+json

## `clickhouse:26.3.77.6-jammy`

```console
$ docker pull clickhouse@sha256:472077d4d322cb8214776db78a43036e23740479ca47ac9816462bfc8c79203f
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `clickhouse:26.3.77.6-jammy` - linux; amd64

```console
$ docker pull clickhouse@sha256:ec7de56073f7b81e0e3d257d24883a616b3ba689a8bde9893e418f42e37bc692
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **269.4 MB (269436769 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c6415e7b64ab37ba3cf8ca94f91b10853520c80f6aae503d1b4fde21104b3c0d`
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
# Fri, 04 Dec 2026 18:16:22 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Fri, 04 Dec 2026 18:16:22 GMT
ARG apt_archive=http://archive.ubuntu.com
# Fri, 04 Dec 2026 18:16:22 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com
RUN sed -i "s|http://archive.ubuntu.com|${apt_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Fri, 04 Dec 2026 18:16:22 GMT
ARG REPO_CHANNEL=stable
# Fri, 04 Dec 2026 18:16:22 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Fri, 04 Dec 2026 18:16:22 GMT
ARG VERSION=26.3.77.6
# Fri, 04 Dec 2026 18:16:22 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Fri, 04 Dec 2026 18:16:49 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.77.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Fri, 04 Dec 2026 18:16:49 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.77.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Fri, 04 Dec 2026 18:16:50 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.77.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Fri, 04 Dec 2026 18:16:50 GMT
ENV LANG=en_US.UTF-8
# Fri, 04 Dec 2026 18:16:50 GMT
ENV TZ=UTC
# Fri, 04 Dec 2026 18:16:50 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.77.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Fri, 04 Dec 2026 18:16:50 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Fri, 04 Dec 2026 18:16:50 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Fri, 04 Dec 2026 18:16:50 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Fri, 04 Dec 2026 18:16:50 GMT
VOLUME [/var/lib/clickhouse]
# Fri, 04 Dec 2026 18:16:50 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Fri, 04 Dec 2026 18:16:50 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:ba082564e6605eeb2e1abc91a762985d2e8afea393433de08e798c1eee36d028`  
		Last Modified: Tue, 17 Nov 2026 10:29:03 GMT  
		Size: 30.1 MB (30069815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1b59fc61177e3320a17d49936efa176ee7e605c708b988b2267a2cab149bfe94`  
		Last Modified: Fri, 04 Dec 2026 18:17:16 GMT  
		Size: 7.5 MB (7532610 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ec7002806f1f6b640c96d1dffe9785aa992c18e2f8cdbf7d74353d80fa188553`  
		Last Modified: Fri, 04 Dec 2026 18:17:21 GMT  
		Size: 231.0 MB (230964297 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:14ef100312c6110215cc67961de61224e674d931cce9e8b7ef60780375fcf1ea`  
		Last Modified: Fri, 04 Dec 2026 18:17:16 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9b550dcdb71583fe09b17a9968b2625e3e344b21b6b02d0ee35b309db6a5c0e8`  
		Last Modified: Fri, 04 Dec 2026 18:17:16 GMT  
		Size: 865.7 KB (865749 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e28ca4da68f187d2c2be328f90768cb4459d43ff2db68c2ff306aec8a0ea09a7`  
		Last Modified: Fri, 04 Dec 2026 18:17:17 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:051661365c53217d9c28c43798ac066254c148d6879f06055179cb0dc55426f7`  
		Last Modified: Fri, 04 Dec 2026 18:17:17 GMT  
		Size: 360.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d81499c3b4a807960ee3c175980053c5a8d26293e78621ecce31b908c616a865`  
		Last Modified: Fri, 04 Dec 2026 18:17:18 GMT  
		Size: 3.6 KB (3637 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.3.77.6-jammy` - unknown; unknown

```console
$ docker pull clickhouse@sha256:a4ac11a956430eac84fbb907c461360d415f779712693d60aaffed2a3c4c799b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **26.2 KB (26224 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7aeb4b069b99a1ff19934e5f1431a4cb5bebb055cbd54d25475e30a9765b332b`

```dockerfile
```

-	Layers:
	-	`sha256:548ca9403d5199606363a2744798e1b74b5aebe997c36d2589425999c2433d9d`  
		Last Modified: Fri, 04 Dec 2026 18:17:16 GMT  
		Size: 26.2 KB (26224 bytes)  
		MIME: application/vnd.in-toto+json

### `clickhouse:26.3.77.6-jammy` - linux; arm64 variant v8

```console
$ docker pull clickhouse@sha256:3be58fc290d990967a01789a70bd497f2de2282be33f4f023581ae4aa443edd4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **251.8 MB (251808656 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1affbaa7dfc0aec52f6b3ec02756136eb7e6781123d3f88e0562ce68c84fda38`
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
# Fri, 04 Dec 2026 18:43:28 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Fri, 04 Dec 2026 18:43:28 GMT
ARG apt_archive=http://archive.ubuntu.com
# Fri, 04 Dec 2026 18:43:28 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com
RUN sed -i "s|http://archive.ubuntu.com|${apt_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Fri, 04 Dec 2026 18:43:28 GMT
ARG REPO_CHANNEL=stable
# Fri, 04 Dec 2026 18:43:28 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Fri, 04 Dec 2026 18:43:28 GMT
ARG VERSION=26.3.77.6
# Fri, 04 Dec 2026 18:43:28 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Fri, 04 Dec 2026 18:43:55 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.77.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Fri, 04 Dec 2026 18:43:55 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.77.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Fri, 04 Dec 2026 18:43:57 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.77.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Fri, 04 Dec 2026 18:43:57 GMT
ENV LANG=en_US.UTF-8
# Fri, 04 Dec 2026 18:43:57 GMT
ENV TZ=UTC
# Fri, 04 Dec 2026 18:43:57 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.3.77.6 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Fri, 04 Dec 2026 18:43:57 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Fri, 04 Dec 2026 18:43:57 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Fri, 04 Dec 2026 18:43:57 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Fri, 04 Dec 2026 18:43:57 GMT
VOLUME [/var/lib/clickhouse]
# Fri, 04 Dec 2026 18:43:57 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Fri, 04 Dec 2026 18:43:57 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:f74d428f3a50d80794f319eb7946ab24cf864bf8f7b5ce874517630417932f0c`  
		Last Modified: Tue, 17 Nov 2026 10:29:10 GMT  
		Size: 28.0 MB (28001401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1ebf4f412cfffe821cb32e10155e327d5b381e0e1f407f391ba5182ba397d83f`  
		Last Modified: Fri, 04 Dec 2026 18:44:19 GMT  
		Size: 7.5 MB (7514052 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7e23f0a4ed60ecf5f7b1f2bd0f6f2a6b9f0fa3f1af567f6a377c9bdcd2aa42ec`  
		Last Modified: Fri, 04 Dec 2026 18:44:23 GMT  
		Size: 215.4 MB (215423163 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a9ac5426c1a51aecd22ee26df72c59e059b03f322ce1270a2292351e8ce42042`  
		Last Modified: Fri, 04 Dec 2026 18:44:19 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c464ebdcfb3fa4d1c4e9b9fedd75cee7e90e44d36c4566287cdb373e7b05791a`  
		Last Modified: Fri, 04 Dec 2026 18:44:19 GMT  
		Size: 865.7 KB (865747 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8611505d1e670f8acf5c5e6151c47fbc7b4ca72cc7c2101ca89a2adf2a918df6`  
		Last Modified: Fri, 04 Dec 2026 18:44:20 GMT  
		Size: 113.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5f8274538cf711bf765c144988d0ed02bdda95a3b659eea7a1a57c785a42ee0e`  
		Last Modified: Fri, 04 Dec 2026 18:44:20 GMT  
		Size: 360.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48ab314dc0b2a2e44a903ec4518abe331daa7e50dd01104870b0dc70bc4a4451`  
		Last Modified: Fri, 04 Dec 2026 18:44:20 GMT  
		Size: 3.6 KB (3634 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.3.77.6-jammy` - unknown; unknown

```console
$ docker pull clickhouse@sha256:9a667623f36ef5c8de92fab97a4de4ea30faa8883d3d9b0bc19a6996ef56ffaa
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **26.4 KB (26411 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9a69f25d1ab3ef3f61859c810b03fd1356756095889dd20587178ce5aa986745`

```dockerfile
```

-	Layers:
	-	`sha256:91717e1c7aa2eeb76ee0095c695c6e30fbbb3ba83dfa34e8e5a4fc954b0bf45a`  
		Last Modified: Fri, 04 Dec 2026 18:44:19 GMT  
		Size: 26.4 KB (26411 bytes)  
		MIME: application/vnd.in-toto+json

## `clickhouse:26.8`

```console
$ docker pull clickhouse@sha256:5da703ec83fc60d20bee181374e1a48638ae6819790a397d5bfd4038c01f175d
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `clickhouse:26.8` - linux; amd64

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

### `clickhouse:26.8` - unknown; unknown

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

### `clickhouse:26.8` - linux; arm64 variant v8

```console
$ docker pull clickhouse@sha256:737b84be44369ababfa7537d3a10d161cd5021830b032db0ccd1cea926e0840e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **263.4 MB (263449096 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0b31117defe83b1ed227fff22426934cb612e5d0f64e1b0d18f009d635e793a2`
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
# Fri, 11 Dec 2026 20:15:04 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Fri, 11 Dec 2026 20:15:04 GMT
ARG apt_archive=http://archive.ubuntu.com
# Fri, 11 Dec 2026 20:15:04 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Fri, 11 Dec 2026 20:15:04 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Fri, 11 Dec 2026 20:15:04 GMT
ARG REPO_CHANNEL=stable
# Fri, 11 Dec 2026 20:15:04 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Fri, 11 Dec 2026 20:15:04 GMT
ARG VERSION=26.8.61.11
# Fri, 11 Dec 2026 20:15:04 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Fri, 11 Dec 2026 20:15:29 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.61.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Fri, 11 Dec 2026 20:15:29 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.61.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Fri, 11 Dec 2026 20:15:31 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.61.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Fri, 11 Dec 2026 20:15:31 GMT
ENV LANG=en_US.UTF-8
# Fri, 11 Dec 2026 20:15:31 GMT
ENV TZ=UTC
# Fri, 11 Dec 2026 20:15:31 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.61.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Fri, 11 Dec 2026 20:15:31 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Fri, 11 Dec 2026 20:15:31 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Fri, 11 Dec 2026 20:15:31 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Fri, 11 Dec 2026 20:15:31 GMT
VOLUME [/var/lib/clickhouse]
# Fri, 11 Dec 2026 20:15:31 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Fri, 11 Dec 2026 20:15:31 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:f74d428f3a50d80794f319eb7946ab24cf864bf8f7b5ce874517630417932f0c`  
		Last Modified: Tue, 17 Nov 2026 10:29:10 GMT  
		Size: 28.0 MB (28001401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1537055f263b81ca8d62c3e61873ff410011233474b22bfb7682bd8b47b95769`  
		Last Modified: Fri, 11 Dec 2026 20:16:04 GMT  
		Size: 7.5 MB (7514528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8bc661cd7c0efd03e93fa1744446ed87492aa9a4dd65ececd9a750c4c4e98389`  
		Last Modified: Fri, 11 Dec 2026 20:16:08 GMT  
		Size: 227.1 MB (227063116 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c00ec3495cf4886641f21ba20ce7bf92aee6429c6901df4be7641033d6eb82a7`  
		Last Modified: Fri, 11 Dec 2026 20:16:03 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9318cf5f407923c3a6da53c468024d186032daea4e5806f35476aa44187a317`  
		Last Modified: Fri, 11 Dec 2026 20:16:03 GMT  
		Size: 865.8 KB (865750 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d465ef3774cb84e7ebed3024bb416729d50259da6e08309226232f900e5e8a56`  
		Last Modified: Fri, 11 Dec 2026 20:16:04 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0b46dd0ffb5f3fef09b18e103318c13f88d21b3014c820338e5aaf8b841cb65c`  
		Last Modified: Fri, 11 Dec 2026 20:16:05 GMT  
		Size: 362.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7463960fc3ec554639a7d03284f3f18c622eef43bc0cd6148632858a8af70b06`  
		Last Modified: Fri, 11 Dec 2026 20:16:05 GMT  
		Size: 3.6 KB (3637 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.8` - unknown; unknown

```console
$ docker pull clickhouse@sha256:823514ca9113cd794b59eb8f0ca17fbc0efe85747faa6ecba3efaffc92648eba
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.6 KB (27578 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b4dc45706262351205d751c6b0288b7e91fc21c7ef816e9099aca51f37e33b68`

```dockerfile
```

-	Layers:
	-	`sha256:d05a0b0753469a883efc72077daf273c8429cc38c085c4db27d920163c993caa`  
		Last Modified: Fri, 11 Dec 2026 20:16:03 GMT  
		Size: 27.6 KB (27578 bytes)  
		MIME: application/vnd.in-toto+json

## `clickhouse:26.8-jammy`

```console
$ docker pull clickhouse@sha256:5da703ec83fc60d20bee181374e1a48638ae6819790a397d5bfd4038c01f175d
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `clickhouse:26.8-jammy` - linux; amd64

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

### `clickhouse:26.8-jammy` - unknown; unknown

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

### `clickhouse:26.8-jammy` - linux; arm64 variant v8

```console
$ docker pull clickhouse@sha256:737b84be44369ababfa7537d3a10d161cd5021830b032db0ccd1cea926e0840e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **263.4 MB (263449096 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0b31117defe83b1ed227fff22426934cb612e5d0f64e1b0d18f009d635e793a2`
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
# Fri, 11 Dec 2026 20:15:04 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Fri, 11 Dec 2026 20:15:04 GMT
ARG apt_archive=http://archive.ubuntu.com
# Fri, 11 Dec 2026 20:15:04 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Fri, 11 Dec 2026 20:15:04 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Fri, 11 Dec 2026 20:15:04 GMT
ARG REPO_CHANNEL=stable
# Fri, 11 Dec 2026 20:15:04 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Fri, 11 Dec 2026 20:15:04 GMT
ARG VERSION=26.8.61.11
# Fri, 11 Dec 2026 20:15:04 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Fri, 11 Dec 2026 20:15:29 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.61.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Fri, 11 Dec 2026 20:15:29 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.61.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Fri, 11 Dec 2026 20:15:31 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.61.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Fri, 11 Dec 2026 20:15:31 GMT
ENV LANG=en_US.UTF-8
# Fri, 11 Dec 2026 20:15:31 GMT
ENV TZ=UTC
# Fri, 11 Dec 2026 20:15:31 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.61.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Fri, 11 Dec 2026 20:15:31 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Fri, 11 Dec 2026 20:15:31 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Fri, 11 Dec 2026 20:15:31 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Fri, 11 Dec 2026 20:15:31 GMT
VOLUME [/var/lib/clickhouse]
# Fri, 11 Dec 2026 20:15:31 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Fri, 11 Dec 2026 20:15:31 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:f74d428f3a50d80794f319eb7946ab24cf864bf8f7b5ce874517630417932f0c`  
		Last Modified: Tue, 17 Nov 2026 10:29:10 GMT  
		Size: 28.0 MB (28001401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1537055f263b81ca8d62c3e61873ff410011233474b22bfb7682bd8b47b95769`  
		Last Modified: Fri, 11 Dec 2026 20:16:04 GMT  
		Size: 7.5 MB (7514528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8bc661cd7c0efd03e93fa1744446ed87492aa9a4dd65ececd9a750c4c4e98389`  
		Last Modified: Fri, 11 Dec 2026 20:16:08 GMT  
		Size: 227.1 MB (227063116 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c00ec3495cf4886641f21ba20ce7bf92aee6429c6901df4be7641033d6eb82a7`  
		Last Modified: Fri, 11 Dec 2026 20:16:03 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9318cf5f407923c3a6da53c468024d186032daea4e5806f35476aa44187a317`  
		Last Modified: Fri, 11 Dec 2026 20:16:03 GMT  
		Size: 865.8 KB (865750 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d465ef3774cb84e7ebed3024bb416729d50259da6e08309226232f900e5e8a56`  
		Last Modified: Fri, 11 Dec 2026 20:16:04 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0b46dd0ffb5f3fef09b18e103318c13f88d21b3014c820338e5aaf8b841cb65c`  
		Last Modified: Fri, 11 Dec 2026 20:16:05 GMT  
		Size: 362.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7463960fc3ec554639a7d03284f3f18c622eef43bc0cd6148632858a8af70b06`  
		Last Modified: Fri, 11 Dec 2026 20:16:05 GMT  
		Size: 3.6 KB (3637 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.8-jammy` - unknown; unknown

```console
$ docker pull clickhouse@sha256:823514ca9113cd794b59eb8f0ca17fbc0efe85747faa6ecba3efaffc92648eba
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.6 KB (27578 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b4dc45706262351205d751c6b0288b7e91fc21c7ef816e9099aca51f37e33b68`

```dockerfile
```

-	Layers:
	-	`sha256:d05a0b0753469a883efc72077daf273c8429cc38c085c4db27d920163c993caa`  
		Last Modified: Fri, 11 Dec 2026 20:16:03 GMT  
		Size: 27.6 KB (27578 bytes)  
		MIME: application/vnd.in-toto+json

## `clickhouse:26.8.61`

```console
$ docker pull clickhouse@sha256:5da703ec83fc60d20bee181374e1a48638ae6819790a397d5bfd4038c01f175d
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `clickhouse:26.8.61` - linux; amd64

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

### `clickhouse:26.8.61` - unknown; unknown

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

### `clickhouse:26.8.61` - linux; arm64 variant v8

```console
$ docker pull clickhouse@sha256:737b84be44369ababfa7537d3a10d161cd5021830b032db0ccd1cea926e0840e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **263.4 MB (263449096 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0b31117defe83b1ed227fff22426934cb612e5d0f64e1b0d18f009d635e793a2`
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
# Fri, 11 Dec 2026 20:15:04 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Fri, 11 Dec 2026 20:15:04 GMT
ARG apt_archive=http://archive.ubuntu.com
# Fri, 11 Dec 2026 20:15:04 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Fri, 11 Dec 2026 20:15:04 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Fri, 11 Dec 2026 20:15:04 GMT
ARG REPO_CHANNEL=stable
# Fri, 11 Dec 2026 20:15:04 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Fri, 11 Dec 2026 20:15:04 GMT
ARG VERSION=26.8.61.11
# Fri, 11 Dec 2026 20:15:04 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Fri, 11 Dec 2026 20:15:29 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.61.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Fri, 11 Dec 2026 20:15:29 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.61.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Fri, 11 Dec 2026 20:15:31 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.61.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Fri, 11 Dec 2026 20:15:31 GMT
ENV LANG=en_US.UTF-8
# Fri, 11 Dec 2026 20:15:31 GMT
ENV TZ=UTC
# Fri, 11 Dec 2026 20:15:31 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.61.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Fri, 11 Dec 2026 20:15:31 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Fri, 11 Dec 2026 20:15:31 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Fri, 11 Dec 2026 20:15:31 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Fri, 11 Dec 2026 20:15:31 GMT
VOLUME [/var/lib/clickhouse]
# Fri, 11 Dec 2026 20:15:31 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Fri, 11 Dec 2026 20:15:31 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:f74d428f3a50d80794f319eb7946ab24cf864bf8f7b5ce874517630417932f0c`  
		Last Modified: Tue, 17 Nov 2026 10:29:10 GMT  
		Size: 28.0 MB (28001401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1537055f263b81ca8d62c3e61873ff410011233474b22bfb7682bd8b47b95769`  
		Last Modified: Fri, 11 Dec 2026 20:16:04 GMT  
		Size: 7.5 MB (7514528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8bc661cd7c0efd03e93fa1744446ed87492aa9a4dd65ececd9a750c4c4e98389`  
		Last Modified: Fri, 11 Dec 2026 20:16:08 GMT  
		Size: 227.1 MB (227063116 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c00ec3495cf4886641f21ba20ce7bf92aee6429c6901df4be7641033d6eb82a7`  
		Last Modified: Fri, 11 Dec 2026 20:16:03 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9318cf5f407923c3a6da53c468024d186032daea4e5806f35476aa44187a317`  
		Last Modified: Fri, 11 Dec 2026 20:16:03 GMT  
		Size: 865.8 KB (865750 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d465ef3774cb84e7ebed3024bb416729d50259da6e08309226232f900e5e8a56`  
		Last Modified: Fri, 11 Dec 2026 20:16:04 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0b46dd0ffb5f3fef09b18e103318c13f88d21b3014c820338e5aaf8b841cb65c`  
		Last Modified: Fri, 11 Dec 2026 20:16:05 GMT  
		Size: 362.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7463960fc3ec554639a7d03284f3f18c622eef43bc0cd6148632858a8af70b06`  
		Last Modified: Fri, 11 Dec 2026 20:16:05 GMT  
		Size: 3.6 KB (3637 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.8.61` - unknown; unknown

```console
$ docker pull clickhouse@sha256:823514ca9113cd794b59eb8f0ca17fbc0efe85747faa6ecba3efaffc92648eba
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.6 KB (27578 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b4dc45706262351205d751c6b0288b7e91fc21c7ef816e9099aca51f37e33b68`

```dockerfile
```

-	Layers:
	-	`sha256:d05a0b0753469a883efc72077daf273c8429cc38c085c4db27d920163c993caa`  
		Last Modified: Fri, 11 Dec 2026 20:16:03 GMT  
		Size: 27.6 KB (27578 bytes)  
		MIME: application/vnd.in-toto+json

## `clickhouse:26.8.61-jammy`

```console
$ docker pull clickhouse@sha256:5da703ec83fc60d20bee181374e1a48638ae6819790a397d5bfd4038c01f175d
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `clickhouse:26.8.61-jammy` - linux; amd64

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

### `clickhouse:26.8.61-jammy` - unknown; unknown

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

### `clickhouse:26.8.61-jammy` - linux; arm64 variant v8

```console
$ docker pull clickhouse@sha256:737b84be44369ababfa7537d3a10d161cd5021830b032db0ccd1cea926e0840e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **263.4 MB (263449096 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0b31117defe83b1ed227fff22426934cb612e5d0f64e1b0d18f009d635e793a2`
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
# Fri, 11 Dec 2026 20:15:04 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Fri, 11 Dec 2026 20:15:04 GMT
ARG apt_archive=http://archive.ubuntu.com
# Fri, 11 Dec 2026 20:15:04 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Fri, 11 Dec 2026 20:15:04 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Fri, 11 Dec 2026 20:15:04 GMT
ARG REPO_CHANNEL=stable
# Fri, 11 Dec 2026 20:15:04 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Fri, 11 Dec 2026 20:15:04 GMT
ARG VERSION=26.8.61.11
# Fri, 11 Dec 2026 20:15:04 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Fri, 11 Dec 2026 20:15:29 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.61.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Fri, 11 Dec 2026 20:15:29 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.61.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Fri, 11 Dec 2026 20:15:31 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.61.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Fri, 11 Dec 2026 20:15:31 GMT
ENV LANG=en_US.UTF-8
# Fri, 11 Dec 2026 20:15:31 GMT
ENV TZ=UTC
# Fri, 11 Dec 2026 20:15:31 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.61.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Fri, 11 Dec 2026 20:15:31 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Fri, 11 Dec 2026 20:15:31 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Fri, 11 Dec 2026 20:15:31 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Fri, 11 Dec 2026 20:15:31 GMT
VOLUME [/var/lib/clickhouse]
# Fri, 11 Dec 2026 20:15:31 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Fri, 11 Dec 2026 20:15:31 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:f74d428f3a50d80794f319eb7946ab24cf864bf8f7b5ce874517630417932f0c`  
		Last Modified: Tue, 17 Nov 2026 10:29:10 GMT  
		Size: 28.0 MB (28001401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1537055f263b81ca8d62c3e61873ff410011233474b22bfb7682bd8b47b95769`  
		Last Modified: Fri, 11 Dec 2026 20:16:04 GMT  
		Size: 7.5 MB (7514528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8bc661cd7c0efd03e93fa1744446ed87492aa9a4dd65ececd9a750c4c4e98389`  
		Last Modified: Fri, 11 Dec 2026 20:16:08 GMT  
		Size: 227.1 MB (227063116 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c00ec3495cf4886641f21ba20ce7bf92aee6429c6901df4be7641033d6eb82a7`  
		Last Modified: Fri, 11 Dec 2026 20:16:03 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9318cf5f407923c3a6da53c468024d186032daea4e5806f35476aa44187a317`  
		Last Modified: Fri, 11 Dec 2026 20:16:03 GMT  
		Size: 865.8 KB (865750 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d465ef3774cb84e7ebed3024bb416729d50259da6e08309226232f900e5e8a56`  
		Last Modified: Fri, 11 Dec 2026 20:16:04 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0b46dd0ffb5f3fef09b18e103318c13f88d21b3014c820338e5aaf8b841cb65c`  
		Last Modified: Fri, 11 Dec 2026 20:16:05 GMT  
		Size: 362.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7463960fc3ec554639a7d03284f3f18c622eef43bc0cd6148632858a8af70b06`  
		Last Modified: Fri, 11 Dec 2026 20:16:05 GMT  
		Size: 3.6 KB (3637 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.8.61-jammy` - unknown; unknown

```console
$ docker pull clickhouse@sha256:823514ca9113cd794b59eb8f0ca17fbc0efe85747faa6ecba3efaffc92648eba
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.6 KB (27578 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b4dc45706262351205d751c6b0288b7e91fc21c7ef816e9099aca51f37e33b68`

```dockerfile
```

-	Layers:
	-	`sha256:d05a0b0753469a883efc72077daf273c8429cc38c085c4db27d920163c993caa`  
		Last Modified: Fri, 11 Dec 2026 20:16:03 GMT  
		Size: 27.6 KB (27578 bytes)  
		MIME: application/vnd.in-toto+json

## `clickhouse:26.8.61.11`

```console
$ docker pull clickhouse@sha256:5da703ec83fc60d20bee181374e1a48638ae6819790a397d5bfd4038c01f175d
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `clickhouse:26.8.61.11` - linux; amd64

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

### `clickhouse:26.8.61.11` - unknown; unknown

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

### `clickhouse:26.8.61.11` - linux; arm64 variant v8

```console
$ docker pull clickhouse@sha256:737b84be44369ababfa7537d3a10d161cd5021830b032db0ccd1cea926e0840e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **263.4 MB (263449096 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0b31117defe83b1ed227fff22426934cb612e5d0f64e1b0d18f009d635e793a2`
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
# Fri, 11 Dec 2026 20:15:04 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Fri, 11 Dec 2026 20:15:04 GMT
ARG apt_archive=http://archive.ubuntu.com
# Fri, 11 Dec 2026 20:15:04 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Fri, 11 Dec 2026 20:15:04 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Fri, 11 Dec 2026 20:15:04 GMT
ARG REPO_CHANNEL=stable
# Fri, 11 Dec 2026 20:15:04 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Fri, 11 Dec 2026 20:15:04 GMT
ARG VERSION=26.8.61.11
# Fri, 11 Dec 2026 20:15:04 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Fri, 11 Dec 2026 20:15:29 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.61.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Fri, 11 Dec 2026 20:15:29 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.61.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Fri, 11 Dec 2026 20:15:31 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.61.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Fri, 11 Dec 2026 20:15:31 GMT
ENV LANG=en_US.UTF-8
# Fri, 11 Dec 2026 20:15:31 GMT
ENV TZ=UTC
# Fri, 11 Dec 2026 20:15:31 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.61.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Fri, 11 Dec 2026 20:15:31 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Fri, 11 Dec 2026 20:15:31 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Fri, 11 Dec 2026 20:15:31 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Fri, 11 Dec 2026 20:15:31 GMT
VOLUME [/var/lib/clickhouse]
# Fri, 11 Dec 2026 20:15:31 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Fri, 11 Dec 2026 20:15:31 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:f74d428f3a50d80794f319eb7946ab24cf864bf8f7b5ce874517630417932f0c`  
		Last Modified: Tue, 17 Nov 2026 10:29:10 GMT  
		Size: 28.0 MB (28001401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1537055f263b81ca8d62c3e61873ff410011233474b22bfb7682bd8b47b95769`  
		Last Modified: Fri, 11 Dec 2026 20:16:04 GMT  
		Size: 7.5 MB (7514528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8bc661cd7c0efd03e93fa1744446ed87492aa9a4dd65ececd9a750c4c4e98389`  
		Last Modified: Fri, 11 Dec 2026 20:16:08 GMT  
		Size: 227.1 MB (227063116 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c00ec3495cf4886641f21ba20ce7bf92aee6429c6901df4be7641033d6eb82a7`  
		Last Modified: Fri, 11 Dec 2026 20:16:03 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9318cf5f407923c3a6da53c468024d186032daea4e5806f35476aa44187a317`  
		Last Modified: Fri, 11 Dec 2026 20:16:03 GMT  
		Size: 865.8 KB (865750 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d465ef3774cb84e7ebed3024bb416729d50259da6e08309226232f900e5e8a56`  
		Last Modified: Fri, 11 Dec 2026 20:16:04 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0b46dd0ffb5f3fef09b18e103318c13f88d21b3014c820338e5aaf8b841cb65c`  
		Last Modified: Fri, 11 Dec 2026 20:16:05 GMT  
		Size: 362.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7463960fc3ec554639a7d03284f3f18c622eef43bc0cd6148632858a8af70b06`  
		Last Modified: Fri, 11 Dec 2026 20:16:05 GMT  
		Size: 3.6 KB (3637 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.8.61.11` - unknown; unknown

```console
$ docker pull clickhouse@sha256:823514ca9113cd794b59eb8f0ca17fbc0efe85747faa6ecba3efaffc92648eba
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.6 KB (27578 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b4dc45706262351205d751c6b0288b7e91fc21c7ef816e9099aca51f37e33b68`

```dockerfile
```

-	Layers:
	-	`sha256:d05a0b0753469a883efc72077daf273c8429cc38c085c4db27d920163c993caa`  
		Last Modified: Fri, 11 Dec 2026 20:16:03 GMT  
		Size: 27.6 KB (27578 bytes)  
		MIME: application/vnd.in-toto+json

## `clickhouse:26.8.61.11-jammy`

```console
$ docker pull clickhouse@sha256:5da703ec83fc60d20bee181374e1a48638ae6819790a397d5bfd4038c01f175d
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `clickhouse:26.8.61.11-jammy` - linux; amd64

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

### `clickhouse:26.8.61.11-jammy` - unknown; unknown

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

### `clickhouse:26.8.61.11-jammy` - linux; arm64 variant v8

```console
$ docker pull clickhouse@sha256:737b84be44369ababfa7537d3a10d161cd5021830b032db0ccd1cea926e0840e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **263.4 MB (263449096 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0b31117defe83b1ed227fff22426934cb612e5d0f64e1b0d18f009d635e793a2`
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
# Fri, 11 Dec 2026 20:15:04 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Fri, 11 Dec 2026 20:15:04 GMT
ARG apt_archive=http://archive.ubuntu.com
# Fri, 11 Dec 2026 20:15:04 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Fri, 11 Dec 2026 20:15:04 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Fri, 11 Dec 2026 20:15:04 GMT
ARG REPO_CHANNEL=stable
# Fri, 11 Dec 2026 20:15:04 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Fri, 11 Dec 2026 20:15:04 GMT
ARG VERSION=26.8.61.11
# Fri, 11 Dec 2026 20:15:04 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Fri, 11 Dec 2026 20:15:29 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.61.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Fri, 11 Dec 2026 20:15:29 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.61.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Fri, 11 Dec 2026 20:15:31 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.61.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Fri, 11 Dec 2026 20:15:31 GMT
ENV LANG=en_US.UTF-8
# Fri, 11 Dec 2026 20:15:31 GMT
ENV TZ=UTC
# Fri, 11 Dec 2026 20:15:31 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.61.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Fri, 11 Dec 2026 20:15:31 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Fri, 11 Dec 2026 20:15:31 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Fri, 11 Dec 2026 20:15:31 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Fri, 11 Dec 2026 20:15:31 GMT
VOLUME [/var/lib/clickhouse]
# Fri, 11 Dec 2026 20:15:31 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Fri, 11 Dec 2026 20:15:31 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:f74d428f3a50d80794f319eb7946ab24cf864bf8f7b5ce874517630417932f0c`  
		Last Modified: Tue, 17 Nov 2026 10:29:10 GMT  
		Size: 28.0 MB (28001401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1537055f263b81ca8d62c3e61873ff410011233474b22bfb7682bd8b47b95769`  
		Last Modified: Fri, 11 Dec 2026 20:16:04 GMT  
		Size: 7.5 MB (7514528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8bc661cd7c0efd03e93fa1744446ed87492aa9a4dd65ececd9a750c4c4e98389`  
		Last Modified: Fri, 11 Dec 2026 20:16:08 GMT  
		Size: 227.1 MB (227063116 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c00ec3495cf4886641f21ba20ce7bf92aee6429c6901df4be7641033d6eb82a7`  
		Last Modified: Fri, 11 Dec 2026 20:16:03 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9318cf5f407923c3a6da53c468024d186032daea4e5806f35476aa44187a317`  
		Last Modified: Fri, 11 Dec 2026 20:16:03 GMT  
		Size: 865.8 KB (865750 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d465ef3774cb84e7ebed3024bb416729d50259da6e08309226232f900e5e8a56`  
		Last Modified: Fri, 11 Dec 2026 20:16:04 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0b46dd0ffb5f3fef09b18e103318c13f88d21b3014c820338e5aaf8b841cb65c`  
		Last Modified: Fri, 11 Dec 2026 20:16:05 GMT  
		Size: 362.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7463960fc3ec554639a7d03284f3f18c622eef43bc0cd6148632858a8af70b06`  
		Last Modified: Fri, 11 Dec 2026 20:16:05 GMT  
		Size: 3.6 KB (3637 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.8.61.11-jammy` - unknown; unknown

```console
$ docker pull clickhouse@sha256:823514ca9113cd794b59eb8f0ca17fbc0efe85747faa6ecba3efaffc92648eba
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.6 KB (27578 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b4dc45706262351205d751c6b0288b7e91fc21c7ef816e9099aca51f37e33b68`

```dockerfile
```

-	Layers:
	-	`sha256:d05a0b0753469a883efc72077daf273c8429cc38c085c4db27d920163c993caa`  
		Last Modified: Fri, 11 Dec 2026 20:16:03 GMT  
		Size: 27.6 KB (27578 bytes)  
		MIME: application/vnd.in-toto+json

## `clickhouse:26.9`

```console
$ docker pull clickhouse@sha256:be70d18adb3cd2656bf8cd85245eefb0b83b84f9121c5d5c3bcece7c55026674
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `clickhouse:26.9` - linux; amd64

```console
$ docker pull clickhouse@sha256:703f93176b485c440b702f462490aa0e7cac7b3316a82790414f3cfe080d6508
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **296.6 MB (296580806 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4a06d814be41f12a2e0b0dd1f02b2d5e311d777c776399b2516cebb21daee759`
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
# Fri, 11 Dec 2026 20:14:56 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Fri, 11 Dec 2026 20:14:56 GMT
ARG apt_archive=http://archive.ubuntu.com
# Fri, 11 Dec 2026 20:14:56 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Fri, 11 Dec 2026 20:14:56 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Fri, 11 Dec 2026 20:14:56 GMT
ARG REPO_CHANNEL=stable
# Fri, 11 Dec 2026 20:14:56 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Fri, 11 Dec 2026 20:14:56 GMT
ARG VERSION=26.9.52.10
# Fri, 11 Dec 2026 20:14:56 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Fri, 11 Dec 2026 20:15:30 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.52.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update --error-on=any     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Fri, 11 Dec 2026 20:15:30 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.52.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Fri, 11 Dec 2026 20:15:31 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.52.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Fri, 11 Dec 2026 20:15:31 GMT
ENV LANG=en_US.UTF-8
# Fri, 11 Dec 2026 20:15:31 GMT
ENV TZ=UTC
# Fri, 11 Dec 2026 20:15:31 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.52.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Fri, 11 Dec 2026 20:15:31 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Fri, 11 Dec 2026 20:15:31 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Fri, 11 Dec 2026 20:15:31 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Fri, 11 Dec 2026 20:15:31 GMT
VOLUME [/var/lib/clickhouse]
# Fri, 11 Dec 2026 20:15:31 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Fri, 11 Dec 2026 20:15:31 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:ba082564e6605eeb2e1abc91a762985d2e8afea393433de08e798c1eee36d028`  
		Last Modified: Tue, 17 Nov 2026 10:29:03 GMT  
		Size: 30.1 MB (30069815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e3957d24268c654444f89ea816c688d24b88430c73f4ae89605f9821a9d6360a`  
		Last Modified: Fri, 11 Dec 2026 20:16:04 GMT  
		Size: 7.5 MB (7533316 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:778281d0c7e35fb0ed0dda45990de7629e03af52b1ae161082425c7ec433895c`  
		Last Modified: Fri, 11 Dec 2026 20:16:10 GMT  
		Size: 258.1 MB (258107358 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:93f62aa45a4880d3f7215f533ec82491e781ecfaa39939d33255255e578c52d5`  
		Last Modified: Fri, 11 Dec 2026 20:16:04 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ae78f33249250ea999bc18c5234faa8718a77415f530dc8b5bd88ed406f648ee`  
		Last Modified: Fri, 11 Dec 2026 20:16:04 GMT  
		Size: 865.8 KB (865752 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d465ef3774cb84e7ebed3024bb416729d50259da6e08309226232f900e5e8a56`  
		Last Modified: Fri, 11 Dec 2026 20:16:04 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a094b285f9b5a1cd10a761c56a31ac052b231029acd30f7c8660aa324e408ed4`  
		Last Modified: Fri, 11 Dec 2026 20:16:05 GMT  
		Size: 361.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ee24de0c6362588bf79c00b70339a0348c117d65d3af1b12d4048b15357c35f6`  
		Last Modified: Fri, 11 Dec 2026 20:16:06 GMT  
		Size: 3.9 KB (3902 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.9` - unknown; unknown

```console
$ docker pull clickhouse@sha256:2e4b5c4f8fd20fadf276f83e0b3279c64db089e65ca15c5ecfdbac77c4814da0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.2 KB (27186 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:92642df742adfbef93ea50b68c9699441d20c5f5bdc82851a925f3d0579a2962`

```dockerfile
```

-	Layers:
	-	`sha256:4f6531f32a16178098edddcca8e2bd89997dd8595f7c616e5623b0a5d16128fe`  
		Last Modified: Fri, 11 Dec 2026 20:16:04 GMT  
		Size: 27.2 KB (27186 bytes)  
		MIME: application/vnd.in-toto+json

### `clickhouse:26.9` - linux; arm64 variant v8

```console
$ docker pull clickhouse@sha256:3504e099967082bab4fb6bb456f5a2f7b7dc437aad219f88e1f67f95b9f0a460
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **273.2 MB (273215485 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:99f13bb4c2eadc3b1faae1da562ec97cbda374863a8342997e614060096fc1a2`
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
# Fri, 11 Dec 2026 20:14:36 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Fri, 11 Dec 2026 20:14:36 GMT
ARG apt_archive=http://archive.ubuntu.com
# Fri, 11 Dec 2026 20:14:36 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Fri, 11 Dec 2026 20:14:36 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Fri, 11 Dec 2026 20:14:36 GMT
ARG REPO_CHANNEL=stable
# Fri, 11 Dec 2026 20:14:36 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Fri, 11 Dec 2026 20:14:36 GMT
ARG VERSION=26.9.52.10
# Fri, 11 Dec 2026 20:14:36 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Fri, 11 Dec 2026 20:15:02 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.52.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update --error-on=any     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Fri, 11 Dec 2026 20:15:02 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.52.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Fri, 11 Dec 2026 20:15:03 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.52.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Fri, 11 Dec 2026 20:15:03 GMT
ENV LANG=en_US.UTF-8
# Fri, 11 Dec 2026 20:15:03 GMT
ENV TZ=UTC
# Fri, 11 Dec 2026 20:15:04 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.52.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Fri, 11 Dec 2026 20:15:04 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Fri, 11 Dec 2026 20:15:04 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Fri, 11 Dec 2026 20:15:04 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Fri, 11 Dec 2026 20:15:04 GMT
VOLUME [/var/lib/clickhouse]
# Fri, 11 Dec 2026 20:15:04 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Fri, 11 Dec 2026 20:15:04 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:f74d428f3a50d80794f319eb7946ab24cf864bf8f7b5ce874517630417932f0c`  
		Last Modified: Tue, 17 Nov 2026 10:29:10 GMT  
		Size: 28.0 MB (28001401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8a06f9a0bf2f9b2537640cec5d040175f2dfa47f034c313e95e871463be3d466`  
		Last Modified: Fri, 11 Dec 2026 20:15:27 GMT  
		Size: 7.5 MB (7514501 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:34ced0054cf3b72a0fb60954032a810d0255bbc1a080457a189365d4dc4929ba`  
		Last Modified: Fri, 11 Dec 2026 20:15:32 GMT  
		Size: 236.8 MB (236829268 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c775945a78d68a9fa54bc45a918097300514df3542707c9c987dabb46ed4b938`  
		Last Modified: Fri, 11 Dec 2026 20:15:27 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:45289f0dd16563de1ffad6c3eef85fcaa7eebdb45d88e3547f19d54d90af8ebd`  
		Last Modified: Fri, 11 Dec 2026 20:15:27 GMT  
		Size: 865.8 KB (865750 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:59d7ee9a14000fc694e2baa31dd53fe7685adf9113eb3745c46cd18a7764b78b`  
		Last Modified: Fri, 11 Dec 2026 20:15:28 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e2b84b7269b735d4ac52f205dde4b431b00208f30a48312979b6af91350b5116`  
		Last Modified: Fri, 11 Dec 2026 20:15:28 GMT  
		Size: 361.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fc36f050fc1e3f6dc5820b3a1a833c959572f1496382bc67a2ed13b110f54aae`  
		Last Modified: Fri, 11 Dec 2026 20:15:29 GMT  
		Size: 3.9 KB (3902 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.9` - unknown; unknown

```console
$ docker pull clickhouse@sha256:49a9aba0ba78ae7ae1e23a1414e4e4049242283eea4d9fcf8ce574ceae2e6efd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.4 KB (27375 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1be08e948c04bc7df3078e1eb614b83c14f4f6679e56195dcfbd02c8c6ea5f6b`

```dockerfile
```

-	Layers:
	-	`sha256:d4a0ab793017d937d4e3906f85e91bd19a3c32eba3298a800f75fa91b478a963`  
		Last Modified: Fri, 11 Dec 2026 20:15:27 GMT  
		Size: 27.4 KB (27375 bytes)  
		MIME: application/vnd.in-toto+json

## `clickhouse:26.9-jammy`

```console
$ docker pull clickhouse@sha256:be70d18adb3cd2656bf8cd85245eefb0b83b84f9121c5d5c3bcece7c55026674
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `clickhouse:26.9-jammy` - linux; amd64

```console
$ docker pull clickhouse@sha256:703f93176b485c440b702f462490aa0e7cac7b3316a82790414f3cfe080d6508
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **296.6 MB (296580806 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4a06d814be41f12a2e0b0dd1f02b2d5e311d777c776399b2516cebb21daee759`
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
# Fri, 11 Dec 2026 20:14:56 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Fri, 11 Dec 2026 20:14:56 GMT
ARG apt_archive=http://archive.ubuntu.com
# Fri, 11 Dec 2026 20:14:56 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Fri, 11 Dec 2026 20:14:56 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Fri, 11 Dec 2026 20:14:56 GMT
ARG REPO_CHANNEL=stable
# Fri, 11 Dec 2026 20:14:56 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Fri, 11 Dec 2026 20:14:56 GMT
ARG VERSION=26.9.52.10
# Fri, 11 Dec 2026 20:14:56 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Fri, 11 Dec 2026 20:15:30 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.52.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update --error-on=any     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Fri, 11 Dec 2026 20:15:30 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.52.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Fri, 11 Dec 2026 20:15:31 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.52.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Fri, 11 Dec 2026 20:15:31 GMT
ENV LANG=en_US.UTF-8
# Fri, 11 Dec 2026 20:15:31 GMT
ENV TZ=UTC
# Fri, 11 Dec 2026 20:15:31 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.52.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Fri, 11 Dec 2026 20:15:31 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Fri, 11 Dec 2026 20:15:31 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Fri, 11 Dec 2026 20:15:31 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Fri, 11 Dec 2026 20:15:31 GMT
VOLUME [/var/lib/clickhouse]
# Fri, 11 Dec 2026 20:15:31 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Fri, 11 Dec 2026 20:15:31 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:ba082564e6605eeb2e1abc91a762985d2e8afea393433de08e798c1eee36d028`  
		Last Modified: Tue, 17 Nov 2026 10:29:03 GMT  
		Size: 30.1 MB (30069815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e3957d24268c654444f89ea816c688d24b88430c73f4ae89605f9821a9d6360a`  
		Last Modified: Fri, 11 Dec 2026 20:16:04 GMT  
		Size: 7.5 MB (7533316 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:778281d0c7e35fb0ed0dda45990de7629e03af52b1ae161082425c7ec433895c`  
		Last Modified: Fri, 11 Dec 2026 20:16:10 GMT  
		Size: 258.1 MB (258107358 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:93f62aa45a4880d3f7215f533ec82491e781ecfaa39939d33255255e578c52d5`  
		Last Modified: Fri, 11 Dec 2026 20:16:04 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ae78f33249250ea999bc18c5234faa8718a77415f530dc8b5bd88ed406f648ee`  
		Last Modified: Fri, 11 Dec 2026 20:16:04 GMT  
		Size: 865.8 KB (865752 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d465ef3774cb84e7ebed3024bb416729d50259da6e08309226232f900e5e8a56`  
		Last Modified: Fri, 11 Dec 2026 20:16:04 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a094b285f9b5a1cd10a761c56a31ac052b231029acd30f7c8660aa324e408ed4`  
		Last Modified: Fri, 11 Dec 2026 20:16:05 GMT  
		Size: 361.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ee24de0c6362588bf79c00b70339a0348c117d65d3af1b12d4048b15357c35f6`  
		Last Modified: Fri, 11 Dec 2026 20:16:06 GMT  
		Size: 3.9 KB (3902 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.9-jammy` - unknown; unknown

```console
$ docker pull clickhouse@sha256:2e4b5c4f8fd20fadf276f83e0b3279c64db089e65ca15c5ecfdbac77c4814da0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.2 KB (27186 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:92642df742adfbef93ea50b68c9699441d20c5f5bdc82851a925f3d0579a2962`

```dockerfile
```

-	Layers:
	-	`sha256:4f6531f32a16178098edddcca8e2bd89997dd8595f7c616e5623b0a5d16128fe`  
		Last Modified: Fri, 11 Dec 2026 20:16:04 GMT  
		Size: 27.2 KB (27186 bytes)  
		MIME: application/vnd.in-toto+json

### `clickhouse:26.9-jammy` - linux; arm64 variant v8

```console
$ docker pull clickhouse@sha256:3504e099967082bab4fb6bb456f5a2f7b7dc437aad219f88e1f67f95b9f0a460
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **273.2 MB (273215485 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:99f13bb4c2eadc3b1faae1da562ec97cbda374863a8342997e614060096fc1a2`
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
# Fri, 11 Dec 2026 20:14:36 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Fri, 11 Dec 2026 20:14:36 GMT
ARG apt_archive=http://archive.ubuntu.com
# Fri, 11 Dec 2026 20:14:36 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Fri, 11 Dec 2026 20:14:36 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Fri, 11 Dec 2026 20:14:36 GMT
ARG REPO_CHANNEL=stable
# Fri, 11 Dec 2026 20:14:36 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Fri, 11 Dec 2026 20:14:36 GMT
ARG VERSION=26.9.52.10
# Fri, 11 Dec 2026 20:14:36 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Fri, 11 Dec 2026 20:15:02 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.52.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update --error-on=any     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Fri, 11 Dec 2026 20:15:02 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.52.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Fri, 11 Dec 2026 20:15:03 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.52.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Fri, 11 Dec 2026 20:15:03 GMT
ENV LANG=en_US.UTF-8
# Fri, 11 Dec 2026 20:15:03 GMT
ENV TZ=UTC
# Fri, 11 Dec 2026 20:15:04 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.52.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Fri, 11 Dec 2026 20:15:04 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Fri, 11 Dec 2026 20:15:04 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Fri, 11 Dec 2026 20:15:04 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Fri, 11 Dec 2026 20:15:04 GMT
VOLUME [/var/lib/clickhouse]
# Fri, 11 Dec 2026 20:15:04 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Fri, 11 Dec 2026 20:15:04 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:f74d428f3a50d80794f319eb7946ab24cf864bf8f7b5ce874517630417932f0c`  
		Last Modified: Tue, 17 Nov 2026 10:29:10 GMT  
		Size: 28.0 MB (28001401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8a06f9a0bf2f9b2537640cec5d040175f2dfa47f034c313e95e871463be3d466`  
		Last Modified: Fri, 11 Dec 2026 20:15:27 GMT  
		Size: 7.5 MB (7514501 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:34ced0054cf3b72a0fb60954032a810d0255bbc1a080457a189365d4dc4929ba`  
		Last Modified: Fri, 11 Dec 2026 20:15:32 GMT  
		Size: 236.8 MB (236829268 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c775945a78d68a9fa54bc45a918097300514df3542707c9c987dabb46ed4b938`  
		Last Modified: Fri, 11 Dec 2026 20:15:27 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:45289f0dd16563de1ffad6c3eef85fcaa7eebdb45d88e3547f19d54d90af8ebd`  
		Last Modified: Fri, 11 Dec 2026 20:15:27 GMT  
		Size: 865.8 KB (865750 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:59d7ee9a14000fc694e2baa31dd53fe7685adf9113eb3745c46cd18a7764b78b`  
		Last Modified: Fri, 11 Dec 2026 20:15:28 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e2b84b7269b735d4ac52f205dde4b431b00208f30a48312979b6af91350b5116`  
		Last Modified: Fri, 11 Dec 2026 20:15:28 GMT  
		Size: 361.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fc36f050fc1e3f6dc5820b3a1a833c959572f1496382bc67a2ed13b110f54aae`  
		Last Modified: Fri, 11 Dec 2026 20:15:29 GMT  
		Size: 3.9 KB (3902 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.9-jammy` - unknown; unknown

```console
$ docker pull clickhouse@sha256:49a9aba0ba78ae7ae1e23a1414e4e4049242283eea4d9fcf8ce574ceae2e6efd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.4 KB (27375 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1be08e948c04bc7df3078e1eb614b83c14f4f6679e56195dcfbd02c8c6ea5f6b`

```dockerfile
```

-	Layers:
	-	`sha256:d4a0ab793017d937d4e3906f85e91bd19a3c32eba3298a800f75fa91b478a963`  
		Last Modified: Fri, 11 Dec 2026 20:15:27 GMT  
		Size: 27.4 KB (27375 bytes)  
		MIME: application/vnd.in-toto+json

## `clickhouse:26.9.52`

```console
$ docker pull clickhouse@sha256:be70d18adb3cd2656bf8cd85245eefb0b83b84f9121c5d5c3bcece7c55026674
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `clickhouse:26.9.52` - linux; amd64

```console
$ docker pull clickhouse@sha256:703f93176b485c440b702f462490aa0e7cac7b3316a82790414f3cfe080d6508
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **296.6 MB (296580806 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4a06d814be41f12a2e0b0dd1f02b2d5e311d777c776399b2516cebb21daee759`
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
# Fri, 11 Dec 2026 20:14:56 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Fri, 11 Dec 2026 20:14:56 GMT
ARG apt_archive=http://archive.ubuntu.com
# Fri, 11 Dec 2026 20:14:56 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Fri, 11 Dec 2026 20:14:56 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Fri, 11 Dec 2026 20:14:56 GMT
ARG REPO_CHANNEL=stable
# Fri, 11 Dec 2026 20:14:56 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Fri, 11 Dec 2026 20:14:56 GMT
ARG VERSION=26.9.52.10
# Fri, 11 Dec 2026 20:14:56 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Fri, 11 Dec 2026 20:15:30 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.52.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update --error-on=any     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Fri, 11 Dec 2026 20:15:30 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.52.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Fri, 11 Dec 2026 20:15:31 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.52.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Fri, 11 Dec 2026 20:15:31 GMT
ENV LANG=en_US.UTF-8
# Fri, 11 Dec 2026 20:15:31 GMT
ENV TZ=UTC
# Fri, 11 Dec 2026 20:15:31 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.52.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Fri, 11 Dec 2026 20:15:31 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Fri, 11 Dec 2026 20:15:31 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Fri, 11 Dec 2026 20:15:31 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Fri, 11 Dec 2026 20:15:31 GMT
VOLUME [/var/lib/clickhouse]
# Fri, 11 Dec 2026 20:15:31 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Fri, 11 Dec 2026 20:15:31 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:ba082564e6605eeb2e1abc91a762985d2e8afea393433de08e798c1eee36d028`  
		Last Modified: Tue, 17 Nov 2026 10:29:03 GMT  
		Size: 30.1 MB (30069815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e3957d24268c654444f89ea816c688d24b88430c73f4ae89605f9821a9d6360a`  
		Last Modified: Fri, 11 Dec 2026 20:16:04 GMT  
		Size: 7.5 MB (7533316 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:778281d0c7e35fb0ed0dda45990de7629e03af52b1ae161082425c7ec433895c`  
		Last Modified: Fri, 11 Dec 2026 20:16:10 GMT  
		Size: 258.1 MB (258107358 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:93f62aa45a4880d3f7215f533ec82491e781ecfaa39939d33255255e578c52d5`  
		Last Modified: Fri, 11 Dec 2026 20:16:04 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ae78f33249250ea999bc18c5234faa8718a77415f530dc8b5bd88ed406f648ee`  
		Last Modified: Fri, 11 Dec 2026 20:16:04 GMT  
		Size: 865.8 KB (865752 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d465ef3774cb84e7ebed3024bb416729d50259da6e08309226232f900e5e8a56`  
		Last Modified: Fri, 11 Dec 2026 20:16:04 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a094b285f9b5a1cd10a761c56a31ac052b231029acd30f7c8660aa324e408ed4`  
		Last Modified: Fri, 11 Dec 2026 20:16:05 GMT  
		Size: 361.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ee24de0c6362588bf79c00b70339a0348c117d65d3af1b12d4048b15357c35f6`  
		Last Modified: Fri, 11 Dec 2026 20:16:06 GMT  
		Size: 3.9 KB (3902 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.9.52` - unknown; unknown

```console
$ docker pull clickhouse@sha256:2e4b5c4f8fd20fadf276f83e0b3279c64db089e65ca15c5ecfdbac77c4814da0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.2 KB (27186 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:92642df742adfbef93ea50b68c9699441d20c5f5bdc82851a925f3d0579a2962`

```dockerfile
```

-	Layers:
	-	`sha256:4f6531f32a16178098edddcca8e2bd89997dd8595f7c616e5623b0a5d16128fe`  
		Last Modified: Fri, 11 Dec 2026 20:16:04 GMT  
		Size: 27.2 KB (27186 bytes)  
		MIME: application/vnd.in-toto+json

### `clickhouse:26.9.52` - linux; arm64 variant v8

```console
$ docker pull clickhouse@sha256:3504e099967082bab4fb6bb456f5a2f7b7dc437aad219f88e1f67f95b9f0a460
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **273.2 MB (273215485 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:99f13bb4c2eadc3b1faae1da562ec97cbda374863a8342997e614060096fc1a2`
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
# Fri, 11 Dec 2026 20:14:36 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Fri, 11 Dec 2026 20:14:36 GMT
ARG apt_archive=http://archive.ubuntu.com
# Fri, 11 Dec 2026 20:14:36 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Fri, 11 Dec 2026 20:14:36 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Fri, 11 Dec 2026 20:14:36 GMT
ARG REPO_CHANNEL=stable
# Fri, 11 Dec 2026 20:14:36 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Fri, 11 Dec 2026 20:14:36 GMT
ARG VERSION=26.9.52.10
# Fri, 11 Dec 2026 20:14:36 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Fri, 11 Dec 2026 20:15:02 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.52.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update --error-on=any     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Fri, 11 Dec 2026 20:15:02 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.52.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Fri, 11 Dec 2026 20:15:03 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.52.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Fri, 11 Dec 2026 20:15:03 GMT
ENV LANG=en_US.UTF-8
# Fri, 11 Dec 2026 20:15:03 GMT
ENV TZ=UTC
# Fri, 11 Dec 2026 20:15:04 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.52.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Fri, 11 Dec 2026 20:15:04 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Fri, 11 Dec 2026 20:15:04 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Fri, 11 Dec 2026 20:15:04 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Fri, 11 Dec 2026 20:15:04 GMT
VOLUME [/var/lib/clickhouse]
# Fri, 11 Dec 2026 20:15:04 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Fri, 11 Dec 2026 20:15:04 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:f74d428f3a50d80794f319eb7946ab24cf864bf8f7b5ce874517630417932f0c`  
		Last Modified: Tue, 17 Nov 2026 10:29:10 GMT  
		Size: 28.0 MB (28001401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8a06f9a0bf2f9b2537640cec5d040175f2dfa47f034c313e95e871463be3d466`  
		Last Modified: Fri, 11 Dec 2026 20:15:27 GMT  
		Size: 7.5 MB (7514501 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:34ced0054cf3b72a0fb60954032a810d0255bbc1a080457a189365d4dc4929ba`  
		Last Modified: Fri, 11 Dec 2026 20:15:32 GMT  
		Size: 236.8 MB (236829268 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c775945a78d68a9fa54bc45a918097300514df3542707c9c987dabb46ed4b938`  
		Last Modified: Fri, 11 Dec 2026 20:15:27 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:45289f0dd16563de1ffad6c3eef85fcaa7eebdb45d88e3547f19d54d90af8ebd`  
		Last Modified: Fri, 11 Dec 2026 20:15:27 GMT  
		Size: 865.8 KB (865750 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:59d7ee9a14000fc694e2baa31dd53fe7685adf9113eb3745c46cd18a7764b78b`  
		Last Modified: Fri, 11 Dec 2026 20:15:28 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e2b84b7269b735d4ac52f205dde4b431b00208f30a48312979b6af91350b5116`  
		Last Modified: Fri, 11 Dec 2026 20:15:28 GMT  
		Size: 361.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fc36f050fc1e3f6dc5820b3a1a833c959572f1496382bc67a2ed13b110f54aae`  
		Last Modified: Fri, 11 Dec 2026 20:15:29 GMT  
		Size: 3.9 KB (3902 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.9.52` - unknown; unknown

```console
$ docker pull clickhouse@sha256:49a9aba0ba78ae7ae1e23a1414e4e4049242283eea4d9fcf8ce574ceae2e6efd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.4 KB (27375 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1be08e948c04bc7df3078e1eb614b83c14f4f6679e56195dcfbd02c8c6ea5f6b`

```dockerfile
```

-	Layers:
	-	`sha256:d4a0ab793017d937d4e3906f85e91bd19a3c32eba3298a800f75fa91b478a963`  
		Last Modified: Fri, 11 Dec 2026 20:15:27 GMT  
		Size: 27.4 KB (27375 bytes)  
		MIME: application/vnd.in-toto+json

## `clickhouse:26.9.52-jammy`

```console
$ docker pull clickhouse@sha256:be70d18adb3cd2656bf8cd85245eefb0b83b84f9121c5d5c3bcece7c55026674
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `clickhouse:26.9.52-jammy` - linux; amd64

```console
$ docker pull clickhouse@sha256:703f93176b485c440b702f462490aa0e7cac7b3316a82790414f3cfe080d6508
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **296.6 MB (296580806 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4a06d814be41f12a2e0b0dd1f02b2d5e311d777c776399b2516cebb21daee759`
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
# Fri, 11 Dec 2026 20:14:56 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Fri, 11 Dec 2026 20:14:56 GMT
ARG apt_archive=http://archive.ubuntu.com
# Fri, 11 Dec 2026 20:14:56 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Fri, 11 Dec 2026 20:14:56 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Fri, 11 Dec 2026 20:14:56 GMT
ARG REPO_CHANNEL=stable
# Fri, 11 Dec 2026 20:14:56 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Fri, 11 Dec 2026 20:14:56 GMT
ARG VERSION=26.9.52.10
# Fri, 11 Dec 2026 20:14:56 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Fri, 11 Dec 2026 20:15:30 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.52.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update --error-on=any     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Fri, 11 Dec 2026 20:15:30 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.52.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Fri, 11 Dec 2026 20:15:31 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.52.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Fri, 11 Dec 2026 20:15:31 GMT
ENV LANG=en_US.UTF-8
# Fri, 11 Dec 2026 20:15:31 GMT
ENV TZ=UTC
# Fri, 11 Dec 2026 20:15:31 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.52.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Fri, 11 Dec 2026 20:15:31 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Fri, 11 Dec 2026 20:15:31 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Fri, 11 Dec 2026 20:15:31 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Fri, 11 Dec 2026 20:15:31 GMT
VOLUME [/var/lib/clickhouse]
# Fri, 11 Dec 2026 20:15:31 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Fri, 11 Dec 2026 20:15:31 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:ba082564e6605eeb2e1abc91a762985d2e8afea393433de08e798c1eee36d028`  
		Last Modified: Tue, 17 Nov 2026 10:29:03 GMT  
		Size: 30.1 MB (30069815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e3957d24268c654444f89ea816c688d24b88430c73f4ae89605f9821a9d6360a`  
		Last Modified: Fri, 11 Dec 2026 20:16:04 GMT  
		Size: 7.5 MB (7533316 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:778281d0c7e35fb0ed0dda45990de7629e03af52b1ae161082425c7ec433895c`  
		Last Modified: Fri, 11 Dec 2026 20:16:10 GMT  
		Size: 258.1 MB (258107358 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:93f62aa45a4880d3f7215f533ec82491e781ecfaa39939d33255255e578c52d5`  
		Last Modified: Fri, 11 Dec 2026 20:16:04 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ae78f33249250ea999bc18c5234faa8718a77415f530dc8b5bd88ed406f648ee`  
		Last Modified: Fri, 11 Dec 2026 20:16:04 GMT  
		Size: 865.8 KB (865752 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d465ef3774cb84e7ebed3024bb416729d50259da6e08309226232f900e5e8a56`  
		Last Modified: Fri, 11 Dec 2026 20:16:04 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a094b285f9b5a1cd10a761c56a31ac052b231029acd30f7c8660aa324e408ed4`  
		Last Modified: Fri, 11 Dec 2026 20:16:05 GMT  
		Size: 361.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ee24de0c6362588bf79c00b70339a0348c117d65d3af1b12d4048b15357c35f6`  
		Last Modified: Fri, 11 Dec 2026 20:16:06 GMT  
		Size: 3.9 KB (3902 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.9.52-jammy` - unknown; unknown

```console
$ docker pull clickhouse@sha256:2e4b5c4f8fd20fadf276f83e0b3279c64db089e65ca15c5ecfdbac77c4814da0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.2 KB (27186 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:92642df742adfbef93ea50b68c9699441d20c5f5bdc82851a925f3d0579a2962`

```dockerfile
```

-	Layers:
	-	`sha256:4f6531f32a16178098edddcca8e2bd89997dd8595f7c616e5623b0a5d16128fe`  
		Last Modified: Fri, 11 Dec 2026 20:16:04 GMT  
		Size: 27.2 KB (27186 bytes)  
		MIME: application/vnd.in-toto+json

### `clickhouse:26.9.52-jammy` - linux; arm64 variant v8

```console
$ docker pull clickhouse@sha256:3504e099967082bab4fb6bb456f5a2f7b7dc437aad219f88e1f67f95b9f0a460
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **273.2 MB (273215485 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:99f13bb4c2eadc3b1faae1da562ec97cbda374863a8342997e614060096fc1a2`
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
# Fri, 11 Dec 2026 20:14:36 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Fri, 11 Dec 2026 20:14:36 GMT
ARG apt_archive=http://archive.ubuntu.com
# Fri, 11 Dec 2026 20:14:36 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Fri, 11 Dec 2026 20:14:36 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Fri, 11 Dec 2026 20:14:36 GMT
ARG REPO_CHANNEL=stable
# Fri, 11 Dec 2026 20:14:36 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Fri, 11 Dec 2026 20:14:36 GMT
ARG VERSION=26.9.52.10
# Fri, 11 Dec 2026 20:14:36 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Fri, 11 Dec 2026 20:15:02 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.52.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update --error-on=any     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Fri, 11 Dec 2026 20:15:02 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.52.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Fri, 11 Dec 2026 20:15:03 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.52.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Fri, 11 Dec 2026 20:15:03 GMT
ENV LANG=en_US.UTF-8
# Fri, 11 Dec 2026 20:15:03 GMT
ENV TZ=UTC
# Fri, 11 Dec 2026 20:15:04 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.52.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Fri, 11 Dec 2026 20:15:04 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Fri, 11 Dec 2026 20:15:04 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Fri, 11 Dec 2026 20:15:04 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Fri, 11 Dec 2026 20:15:04 GMT
VOLUME [/var/lib/clickhouse]
# Fri, 11 Dec 2026 20:15:04 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Fri, 11 Dec 2026 20:15:04 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:f74d428f3a50d80794f319eb7946ab24cf864bf8f7b5ce874517630417932f0c`  
		Last Modified: Tue, 17 Nov 2026 10:29:10 GMT  
		Size: 28.0 MB (28001401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8a06f9a0bf2f9b2537640cec5d040175f2dfa47f034c313e95e871463be3d466`  
		Last Modified: Fri, 11 Dec 2026 20:15:27 GMT  
		Size: 7.5 MB (7514501 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:34ced0054cf3b72a0fb60954032a810d0255bbc1a080457a189365d4dc4929ba`  
		Last Modified: Fri, 11 Dec 2026 20:15:32 GMT  
		Size: 236.8 MB (236829268 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c775945a78d68a9fa54bc45a918097300514df3542707c9c987dabb46ed4b938`  
		Last Modified: Fri, 11 Dec 2026 20:15:27 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:45289f0dd16563de1ffad6c3eef85fcaa7eebdb45d88e3547f19d54d90af8ebd`  
		Last Modified: Fri, 11 Dec 2026 20:15:27 GMT  
		Size: 865.8 KB (865750 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:59d7ee9a14000fc694e2baa31dd53fe7685adf9113eb3745c46cd18a7764b78b`  
		Last Modified: Fri, 11 Dec 2026 20:15:28 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e2b84b7269b735d4ac52f205dde4b431b00208f30a48312979b6af91350b5116`  
		Last Modified: Fri, 11 Dec 2026 20:15:28 GMT  
		Size: 361.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fc36f050fc1e3f6dc5820b3a1a833c959572f1496382bc67a2ed13b110f54aae`  
		Last Modified: Fri, 11 Dec 2026 20:15:29 GMT  
		Size: 3.9 KB (3902 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.9.52-jammy` - unknown; unknown

```console
$ docker pull clickhouse@sha256:49a9aba0ba78ae7ae1e23a1414e4e4049242283eea4d9fcf8ce574ceae2e6efd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.4 KB (27375 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1be08e948c04bc7df3078e1eb614b83c14f4f6679e56195dcfbd02c8c6ea5f6b`

```dockerfile
```

-	Layers:
	-	`sha256:d4a0ab793017d937d4e3906f85e91bd19a3c32eba3298a800f75fa91b478a963`  
		Last Modified: Fri, 11 Dec 2026 20:15:27 GMT  
		Size: 27.4 KB (27375 bytes)  
		MIME: application/vnd.in-toto+json

## `clickhouse:26.9.52.10`

```console
$ docker pull clickhouse@sha256:be70d18adb3cd2656bf8cd85245eefb0b83b84f9121c5d5c3bcece7c55026674
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `clickhouse:26.9.52.10` - linux; amd64

```console
$ docker pull clickhouse@sha256:703f93176b485c440b702f462490aa0e7cac7b3316a82790414f3cfe080d6508
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **296.6 MB (296580806 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4a06d814be41f12a2e0b0dd1f02b2d5e311d777c776399b2516cebb21daee759`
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
# Fri, 11 Dec 2026 20:14:56 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Fri, 11 Dec 2026 20:14:56 GMT
ARG apt_archive=http://archive.ubuntu.com
# Fri, 11 Dec 2026 20:14:56 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Fri, 11 Dec 2026 20:14:56 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Fri, 11 Dec 2026 20:14:56 GMT
ARG REPO_CHANNEL=stable
# Fri, 11 Dec 2026 20:14:56 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Fri, 11 Dec 2026 20:14:56 GMT
ARG VERSION=26.9.52.10
# Fri, 11 Dec 2026 20:14:56 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Fri, 11 Dec 2026 20:15:30 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.52.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update --error-on=any     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Fri, 11 Dec 2026 20:15:30 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.52.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Fri, 11 Dec 2026 20:15:31 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.52.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Fri, 11 Dec 2026 20:15:31 GMT
ENV LANG=en_US.UTF-8
# Fri, 11 Dec 2026 20:15:31 GMT
ENV TZ=UTC
# Fri, 11 Dec 2026 20:15:31 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.52.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Fri, 11 Dec 2026 20:15:31 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Fri, 11 Dec 2026 20:15:31 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Fri, 11 Dec 2026 20:15:31 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Fri, 11 Dec 2026 20:15:31 GMT
VOLUME [/var/lib/clickhouse]
# Fri, 11 Dec 2026 20:15:31 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Fri, 11 Dec 2026 20:15:31 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:ba082564e6605eeb2e1abc91a762985d2e8afea393433de08e798c1eee36d028`  
		Last Modified: Tue, 17 Nov 2026 10:29:03 GMT  
		Size: 30.1 MB (30069815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e3957d24268c654444f89ea816c688d24b88430c73f4ae89605f9821a9d6360a`  
		Last Modified: Fri, 11 Dec 2026 20:16:04 GMT  
		Size: 7.5 MB (7533316 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:778281d0c7e35fb0ed0dda45990de7629e03af52b1ae161082425c7ec433895c`  
		Last Modified: Fri, 11 Dec 2026 20:16:10 GMT  
		Size: 258.1 MB (258107358 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:93f62aa45a4880d3f7215f533ec82491e781ecfaa39939d33255255e578c52d5`  
		Last Modified: Fri, 11 Dec 2026 20:16:04 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ae78f33249250ea999bc18c5234faa8718a77415f530dc8b5bd88ed406f648ee`  
		Last Modified: Fri, 11 Dec 2026 20:16:04 GMT  
		Size: 865.8 KB (865752 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d465ef3774cb84e7ebed3024bb416729d50259da6e08309226232f900e5e8a56`  
		Last Modified: Fri, 11 Dec 2026 20:16:04 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a094b285f9b5a1cd10a761c56a31ac052b231029acd30f7c8660aa324e408ed4`  
		Last Modified: Fri, 11 Dec 2026 20:16:05 GMT  
		Size: 361.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ee24de0c6362588bf79c00b70339a0348c117d65d3af1b12d4048b15357c35f6`  
		Last Modified: Fri, 11 Dec 2026 20:16:06 GMT  
		Size: 3.9 KB (3902 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.9.52.10` - unknown; unknown

```console
$ docker pull clickhouse@sha256:2e4b5c4f8fd20fadf276f83e0b3279c64db089e65ca15c5ecfdbac77c4814da0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.2 KB (27186 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:92642df742adfbef93ea50b68c9699441d20c5f5bdc82851a925f3d0579a2962`

```dockerfile
```

-	Layers:
	-	`sha256:4f6531f32a16178098edddcca8e2bd89997dd8595f7c616e5623b0a5d16128fe`  
		Last Modified: Fri, 11 Dec 2026 20:16:04 GMT  
		Size: 27.2 KB (27186 bytes)  
		MIME: application/vnd.in-toto+json

### `clickhouse:26.9.52.10` - linux; arm64 variant v8

```console
$ docker pull clickhouse@sha256:3504e099967082bab4fb6bb456f5a2f7b7dc437aad219f88e1f67f95b9f0a460
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **273.2 MB (273215485 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:99f13bb4c2eadc3b1faae1da562ec97cbda374863a8342997e614060096fc1a2`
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
# Fri, 11 Dec 2026 20:14:36 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Fri, 11 Dec 2026 20:14:36 GMT
ARG apt_archive=http://archive.ubuntu.com
# Fri, 11 Dec 2026 20:14:36 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Fri, 11 Dec 2026 20:14:36 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Fri, 11 Dec 2026 20:14:36 GMT
ARG REPO_CHANNEL=stable
# Fri, 11 Dec 2026 20:14:36 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Fri, 11 Dec 2026 20:14:36 GMT
ARG VERSION=26.9.52.10
# Fri, 11 Dec 2026 20:14:36 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Fri, 11 Dec 2026 20:15:02 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.52.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update --error-on=any     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Fri, 11 Dec 2026 20:15:02 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.52.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Fri, 11 Dec 2026 20:15:03 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.52.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Fri, 11 Dec 2026 20:15:03 GMT
ENV LANG=en_US.UTF-8
# Fri, 11 Dec 2026 20:15:03 GMT
ENV TZ=UTC
# Fri, 11 Dec 2026 20:15:04 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.52.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Fri, 11 Dec 2026 20:15:04 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Fri, 11 Dec 2026 20:15:04 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Fri, 11 Dec 2026 20:15:04 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Fri, 11 Dec 2026 20:15:04 GMT
VOLUME [/var/lib/clickhouse]
# Fri, 11 Dec 2026 20:15:04 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Fri, 11 Dec 2026 20:15:04 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:f74d428f3a50d80794f319eb7946ab24cf864bf8f7b5ce874517630417932f0c`  
		Last Modified: Tue, 17 Nov 2026 10:29:10 GMT  
		Size: 28.0 MB (28001401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8a06f9a0bf2f9b2537640cec5d040175f2dfa47f034c313e95e871463be3d466`  
		Last Modified: Fri, 11 Dec 2026 20:15:27 GMT  
		Size: 7.5 MB (7514501 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:34ced0054cf3b72a0fb60954032a810d0255bbc1a080457a189365d4dc4929ba`  
		Last Modified: Fri, 11 Dec 2026 20:15:32 GMT  
		Size: 236.8 MB (236829268 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c775945a78d68a9fa54bc45a918097300514df3542707c9c987dabb46ed4b938`  
		Last Modified: Fri, 11 Dec 2026 20:15:27 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:45289f0dd16563de1ffad6c3eef85fcaa7eebdb45d88e3547f19d54d90af8ebd`  
		Last Modified: Fri, 11 Dec 2026 20:15:27 GMT  
		Size: 865.8 KB (865750 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:59d7ee9a14000fc694e2baa31dd53fe7685adf9113eb3745c46cd18a7764b78b`  
		Last Modified: Fri, 11 Dec 2026 20:15:28 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e2b84b7269b735d4ac52f205dde4b431b00208f30a48312979b6af91350b5116`  
		Last Modified: Fri, 11 Dec 2026 20:15:28 GMT  
		Size: 361.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fc36f050fc1e3f6dc5820b3a1a833c959572f1496382bc67a2ed13b110f54aae`  
		Last Modified: Fri, 11 Dec 2026 20:15:29 GMT  
		Size: 3.9 KB (3902 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.9.52.10` - unknown; unknown

```console
$ docker pull clickhouse@sha256:49a9aba0ba78ae7ae1e23a1414e4e4049242283eea4d9fcf8ce574ceae2e6efd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.4 KB (27375 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1be08e948c04bc7df3078e1eb614b83c14f4f6679e56195dcfbd02c8c6ea5f6b`

```dockerfile
```

-	Layers:
	-	`sha256:d4a0ab793017d937d4e3906f85e91bd19a3c32eba3298a800f75fa91b478a963`  
		Last Modified: Fri, 11 Dec 2026 20:15:27 GMT  
		Size: 27.4 KB (27375 bytes)  
		MIME: application/vnd.in-toto+json

## `clickhouse:26.9.52.10-jammy`

```console
$ docker pull clickhouse@sha256:be70d18adb3cd2656bf8cd85245eefb0b83b84f9121c5d5c3bcece7c55026674
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `clickhouse:26.9.52.10-jammy` - linux; amd64

```console
$ docker pull clickhouse@sha256:703f93176b485c440b702f462490aa0e7cac7b3316a82790414f3cfe080d6508
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **296.6 MB (296580806 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4a06d814be41f12a2e0b0dd1f02b2d5e311d777c776399b2516cebb21daee759`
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
# Fri, 11 Dec 2026 20:14:56 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Fri, 11 Dec 2026 20:14:56 GMT
ARG apt_archive=http://archive.ubuntu.com
# Fri, 11 Dec 2026 20:14:56 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Fri, 11 Dec 2026 20:14:56 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Fri, 11 Dec 2026 20:14:56 GMT
ARG REPO_CHANNEL=stable
# Fri, 11 Dec 2026 20:14:56 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Fri, 11 Dec 2026 20:14:56 GMT
ARG VERSION=26.9.52.10
# Fri, 11 Dec 2026 20:14:56 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Fri, 11 Dec 2026 20:15:30 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.52.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update --error-on=any     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Fri, 11 Dec 2026 20:15:30 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.52.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Fri, 11 Dec 2026 20:15:31 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.52.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Fri, 11 Dec 2026 20:15:31 GMT
ENV LANG=en_US.UTF-8
# Fri, 11 Dec 2026 20:15:31 GMT
ENV TZ=UTC
# Fri, 11 Dec 2026 20:15:31 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.52.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Fri, 11 Dec 2026 20:15:31 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Fri, 11 Dec 2026 20:15:31 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Fri, 11 Dec 2026 20:15:31 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Fri, 11 Dec 2026 20:15:31 GMT
VOLUME [/var/lib/clickhouse]
# Fri, 11 Dec 2026 20:15:31 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Fri, 11 Dec 2026 20:15:31 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:ba082564e6605eeb2e1abc91a762985d2e8afea393433de08e798c1eee36d028`  
		Last Modified: Tue, 17 Nov 2026 10:29:03 GMT  
		Size: 30.1 MB (30069815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e3957d24268c654444f89ea816c688d24b88430c73f4ae89605f9821a9d6360a`  
		Last Modified: Fri, 11 Dec 2026 20:16:04 GMT  
		Size: 7.5 MB (7533316 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:778281d0c7e35fb0ed0dda45990de7629e03af52b1ae161082425c7ec433895c`  
		Last Modified: Fri, 11 Dec 2026 20:16:10 GMT  
		Size: 258.1 MB (258107358 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:93f62aa45a4880d3f7215f533ec82491e781ecfaa39939d33255255e578c52d5`  
		Last Modified: Fri, 11 Dec 2026 20:16:04 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ae78f33249250ea999bc18c5234faa8718a77415f530dc8b5bd88ed406f648ee`  
		Last Modified: Fri, 11 Dec 2026 20:16:04 GMT  
		Size: 865.8 KB (865752 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d465ef3774cb84e7ebed3024bb416729d50259da6e08309226232f900e5e8a56`  
		Last Modified: Fri, 11 Dec 2026 20:16:04 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a094b285f9b5a1cd10a761c56a31ac052b231029acd30f7c8660aa324e408ed4`  
		Last Modified: Fri, 11 Dec 2026 20:16:05 GMT  
		Size: 361.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ee24de0c6362588bf79c00b70339a0348c117d65d3af1b12d4048b15357c35f6`  
		Last Modified: Fri, 11 Dec 2026 20:16:06 GMT  
		Size: 3.9 KB (3902 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.9.52.10-jammy` - unknown; unknown

```console
$ docker pull clickhouse@sha256:2e4b5c4f8fd20fadf276f83e0b3279c64db089e65ca15c5ecfdbac77c4814da0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.2 KB (27186 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:92642df742adfbef93ea50b68c9699441d20c5f5bdc82851a925f3d0579a2962`

```dockerfile
```

-	Layers:
	-	`sha256:4f6531f32a16178098edddcca8e2bd89997dd8595f7c616e5623b0a5d16128fe`  
		Last Modified: Fri, 11 Dec 2026 20:16:04 GMT  
		Size: 27.2 KB (27186 bytes)  
		MIME: application/vnd.in-toto+json

### `clickhouse:26.9.52.10-jammy` - linux; arm64 variant v8

```console
$ docker pull clickhouse@sha256:3504e099967082bab4fb6bb456f5a2f7b7dc437aad219f88e1f67f95b9f0a460
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **273.2 MB (273215485 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:99f13bb4c2eadc3b1faae1da562ec97cbda374863a8342997e614060096fc1a2`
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
# Fri, 11 Dec 2026 20:14:36 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Fri, 11 Dec 2026 20:14:36 GMT
ARG apt_archive=http://archive.ubuntu.com
# Fri, 11 Dec 2026 20:14:36 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Fri, 11 Dec 2026 20:14:36 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Fri, 11 Dec 2026 20:14:36 GMT
ARG REPO_CHANNEL=stable
# Fri, 11 Dec 2026 20:14:36 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Fri, 11 Dec 2026 20:14:36 GMT
ARG VERSION=26.9.52.10
# Fri, 11 Dec 2026 20:14:36 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Fri, 11 Dec 2026 20:15:02 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.52.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update --error-on=any     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update --error-on=any     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Fri, 11 Dec 2026 20:15:02 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.52.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Fri, 11 Dec 2026 20:15:03 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.52.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Fri, 11 Dec 2026 20:15:03 GMT
ENV LANG=en_US.UTF-8
# Fri, 11 Dec 2026 20:15:03 GMT
ENV TZ=UTC
# Fri, 11 Dec 2026 20:15:04 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.9.52.10 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Fri, 11 Dec 2026 20:15:04 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Fri, 11 Dec 2026 20:15:04 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Fri, 11 Dec 2026 20:15:04 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Fri, 11 Dec 2026 20:15:04 GMT
VOLUME [/var/lib/clickhouse]
# Fri, 11 Dec 2026 20:15:04 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Fri, 11 Dec 2026 20:15:04 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:f74d428f3a50d80794f319eb7946ab24cf864bf8f7b5ce874517630417932f0c`  
		Last Modified: Tue, 17 Nov 2026 10:29:10 GMT  
		Size: 28.0 MB (28001401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8a06f9a0bf2f9b2537640cec5d040175f2dfa47f034c313e95e871463be3d466`  
		Last Modified: Fri, 11 Dec 2026 20:15:27 GMT  
		Size: 7.5 MB (7514501 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:34ced0054cf3b72a0fb60954032a810d0255bbc1a080457a189365d4dc4929ba`  
		Last Modified: Fri, 11 Dec 2026 20:15:32 GMT  
		Size: 236.8 MB (236829268 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c775945a78d68a9fa54bc45a918097300514df3542707c9c987dabb46ed4b938`  
		Last Modified: Fri, 11 Dec 2026 20:15:27 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:45289f0dd16563de1ffad6c3eef85fcaa7eebdb45d88e3547f19d54d90af8ebd`  
		Last Modified: Fri, 11 Dec 2026 20:15:27 GMT  
		Size: 865.8 KB (865750 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:59d7ee9a14000fc694e2baa31dd53fe7685adf9113eb3745c46cd18a7764b78b`  
		Last Modified: Fri, 11 Dec 2026 20:15:28 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e2b84b7269b735d4ac52f205dde4b431b00208f30a48312979b6af91350b5116`  
		Last Modified: Fri, 11 Dec 2026 20:15:28 GMT  
		Size: 361.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fc36f050fc1e3f6dc5820b3a1a833c959572f1496382bc67a2ed13b110f54aae`  
		Last Modified: Fri, 11 Dec 2026 20:15:29 GMT  
		Size: 3.9 KB (3902 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:26.9.52.10-jammy` - unknown; unknown

```console
$ docker pull clickhouse@sha256:49a9aba0ba78ae7ae1e23a1414e4e4049242283eea4d9fcf8ce574ceae2e6efd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.4 KB (27375 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1be08e948c04bc7df3078e1eb614b83c14f4f6679e56195dcfbd02c8c6ea5f6b`

```dockerfile
```

-	Layers:
	-	`sha256:d4a0ab793017d937d4e3906f85e91bd19a3c32eba3298a800f75fa91b478a963`  
		Last Modified: Fri, 11 Dec 2026 20:15:27 GMT  
		Size: 27.4 KB (27375 bytes)  
		MIME: application/vnd.in-toto+json

## `clickhouse:jammy`

```console
$ docker pull clickhouse@sha256:12ea7595c47438b3c01e7171d1c06d413d6b676c31ea0d5adbf2425d668fc217
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `clickhouse:jammy` - linux; amd64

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

### `clickhouse:jammy` - unknown; unknown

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

### `clickhouse:jammy` - linux; arm64 variant v8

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

### `clickhouse:jammy` - unknown; unknown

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

## `clickhouse:lts`

```console
$ docker pull clickhouse@sha256:5da703ec83fc60d20bee181374e1a48638ae6819790a397d5bfd4038c01f175d
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `clickhouse:lts` - linux; amd64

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

### `clickhouse:lts` - unknown; unknown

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

### `clickhouse:lts` - linux; arm64 variant v8

```console
$ docker pull clickhouse@sha256:737b84be44369ababfa7537d3a10d161cd5021830b032db0ccd1cea926e0840e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **263.4 MB (263449096 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0b31117defe83b1ed227fff22426934cb612e5d0f64e1b0d18f009d635e793a2`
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
# Fri, 11 Dec 2026 20:15:04 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Fri, 11 Dec 2026 20:15:04 GMT
ARG apt_archive=http://archive.ubuntu.com
# Fri, 11 Dec 2026 20:15:04 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Fri, 11 Dec 2026 20:15:04 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Fri, 11 Dec 2026 20:15:04 GMT
ARG REPO_CHANNEL=stable
# Fri, 11 Dec 2026 20:15:04 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Fri, 11 Dec 2026 20:15:04 GMT
ARG VERSION=26.8.61.11
# Fri, 11 Dec 2026 20:15:04 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Fri, 11 Dec 2026 20:15:29 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.61.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Fri, 11 Dec 2026 20:15:29 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.61.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Fri, 11 Dec 2026 20:15:31 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.61.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Fri, 11 Dec 2026 20:15:31 GMT
ENV LANG=en_US.UTF-8
# Fri, 11 Dec 2026 20:15:31 GMT
ENV TZ=UTC
# Fri, 11 Dec 2026 20:15:31 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.61.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Fri, 11 Dec 2026 20:15:31 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Fri, 11 Dec 2026 20:15:31 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Fri, 11 Dec 2026 20:15:31 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Fri, 11 Dec 2026 20:15:31 GMT
VOLUME [/var/lib/clickhouse]
# Fri, 11 Dec 2026 20:15:31 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Fri, 11 Dec 2026 20:15:31 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:f74d428f3a50d80794f319eb7946ab24cf864bf8f7b5ce874517630417932f0c`  
		Last Modified: Tue, 17 Nov 2026 10:29:10 GMT  
		Size: 28.0 MB (28001401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1537055f263b81ca8d62c3e61873ff410011233474b22bfb7682bd8b47b95769`  
		Last Modified: Fri, 11 Dec 2026 20:16:04 GMT  
		Size: 7.5 MB (7514528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8bc661cd7c0efd03e93fa1744446ed87492aa9a4dd65ececd9a750c4c4e98389`  
		Last Modified: Fri, 11 Dec 2026 20:16:08 GMT  
		Size: 227.1 MB (227063116 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c00ec3495cf4886641f21ba20ce7bf92aee6429c6901df4be7641033d6eb82a7`  
		Last Modified: Fri, 11 Dec 2026 20:16:03 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9318cf5f407923c3a6da53c468024d186032daea4e5806f35476aa44187a317`  
		Last Modified: Fri, 11 Dec 2026 20:16:03 GMT  
		Size: 865.8 KB (865750 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d465ef3774cb84e7ebed3024bb416729d50259da6e08309226232f900e5e8a56`  
		Last Modified: Fri, 11 Dec 2026 20:16:04 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0b46dd0ffb5f3fef09b18e103318c13f88d21b3014c820338e5aaf8b841cb65c`  
		Last Modified: Fri, 11 Dec 2026 20:16:05 GMT  
		Size: 362.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7463960fc3ec554639a7d03284f3f18c622eef43bc0cd6148632858a8af70b06`  
		Last Modified: Fri, 11 Dec 2026 20:16:05 GMT  
		Size: 3.6 KB (3637 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:lts` - unknown; unknown

```console
$ docker pull clickhouse@sha256:823514ca9113cd794b59eb8f0ca17fbc0efe85747faa6ecba3efaffc92648eba
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.6 KB (27578 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b4dc45706262351205d751c6b0288b7e91fc21c7ef816e9099aca51f37e33b68`

```dockerfile
```

-	Layers:
	-	`sha256:d05a0b0753469a883efc72077daf273c8429cc38c085c4db27d920163c993caa`  
		Last Modified: Fri, 11 Dec 2026 20:16:03 GMT  
		Size: 27.6 KB (27578 bytes)  
		MIME: application/vnd.in-toto+json

## `clickhouse:lts-jammy`

```console
$ docker pull clickhouse@sha256:5da703ec83fc60d20bee181374e1a48638ae6819790a397d5bfd4038c01f175d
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
$ docker pull clickhouse@sha256:737b84be44369ababfa7537d3a10d161cd5021830b032db0ccd1cea926e0840e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **263.4 MB (263449096 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0b31117defe83b1ed227fff22426934cb612e5d0f64e1b0d18f009d635e793a2`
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
# Fri, 11 Dec 2026 20:15:04 GMT
ARG DEBIAN_FRONTEND=noninteractive
# Fri, 11 Dec 2026 20:15:04 GMT
ARG apt_archive=http://archive.ubuntu.com
# Fri, 11 Dec 2026 20:15:04 GMT
ARG apt_ports_archive=http://ports.ubuntu.com
# Fri, 11 Dec 2026 20:15:04 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com
RUN sed -i -e "s|http://archive.ubuntu.com|${apt_archive}|g" -e "s|http://ports.ubuntu.com|${apt_ports_archive}|g" /etc/apt/sources.list     && groupadd -r clickhouse --gid=101     && useradd -r -g clickhouse --uid=101 --home-dir=/var/lib/clickhouse --shell=/bin/bash clickhouse     && apt-get update     && apt-get install --yes --no-install-recommends         busybox         ca-certificates         locales         tzdata         wget     && busybox --install -s     && rm -rf /var/lib/apt/lists/* /var/cache/debconf /tmp/* # buildkit
# Fri, 11 Dec 2026 20:15:04 GMT
ARG REPO_CHANNEL=stable
# Fri, 11 Dec 2026 20:15:04 GMT
ARG REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main
# Fri, 11 Dec 2026 20:15:04 GMT
ARG VERSION=26.8.61.11
# Fri, 11 Dec 2026 20:15:04 GMT
ARG PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
# Fri, 11 Dec 2026 20:15:29 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.61.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse local -q 'SELECT 1' >/dev/null 2>&1 && exit 0 || :     ; apt-get update     && apt-get install --yes --no-install-recommends         dirmngr         gnupg2     && mkdir -p /etc/apt/sources.list.d     && GNUPGHOME=$(mktemp -d)     && ( set +e;         for KEYSERVER in             hkp://keys.openpgp.org:80             hkp://pgp.mit.edu:80             hkp://keyserver.ubuntu.com:80; do             GNUPGHOME="$GNUPGHOME" gpg --batch --no-default-keyring                 --keyring /usr/share/keyrings/clickhouse-keyring.gpg                 --keyserver "$KEYSERVER"                 --recv-keys 3a9ea1193a97b548be1457d48919f6bd2b48d754 && break;         done || exit 1     )     && rm -rf "$GNUPGHOME"     && chmod +r /usr/share/keyrings/clickhouse-keyring.gpg     && echo "${REPOSITORY}" > /etc/apt/sources.list.d/clickhouse.list     && echo "installing from repository: ${REPOSITORY}"     && apt-get update     && for package in ${PACKAGES}; do         packages="${packages} ${package}=${VERSION}"     ; done     && apt-get install --yes --no-install-recommends ${packages} || exit 1     && rm -rf         /var/lib/apt/lists/*         /var/cache/debconf         /tmp/*     && apt-get autoremove --purge -yq dirmngr gnupg2     && chmod ugo+Xrw -R /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Fri, 11 Dec 2026 20:15:29 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.61.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN clickhouse-local -q 'SELECT * FROM system.build_options'     && mkdir -p /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client     && chmod ugo+Xrw -R /var/lib/clickhouse /var/log/clickhouse-server /etc/clickhouse-server /etc/clickhouse-client # buildkit
# Fri, 11 Dec 2026 20:15:31 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.61.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN locale-gen en_US.UTF-8 # buildkit
# Fri, 11 Dec 2026 20:15:31 GMT
ENV LANG=en_US.UTF-8
# Fri, 11 Dec 2026 20:15:31 GMT
ENV TZ=UTC
# Fri, 11 Dec 2026 20:15:31 GMT
# ARGS: DEBIAN_FRONTEND=noninteractive apt_archive=http://archive.ubuntu.com apt_ports_archive=http://ports.ubuntu.com REPO_CHANNEL=stable REPOSITORY=deb [signed-by=/usr/share/keyrings/clickhouse-keyring.gpg] https://packages.clickhouse.com/deb stable main VERSION=26.8.61.11 PACKAGES=clickhouse-client clickhouse-server clickhouse-common-static
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Fri, 11 Dec 2026 20:15:31 GMT
COPY docker_related_config.xml /etc/clickhouse-server/config.d/ # buildkit
# Fri, 11 Dec 2026 20:15:31 GMT
COPY entrypoint.sh /entrypoint.sh # buildkit
# Fri, 11 Dec 2026 20:15:31 GMT
EXPOSE map[8123/tcp:{} 9000/tcp:{} 9009/tcp:{}]
# Fri, 11 Dec 2026 20:15:31 GMT
VOLUME [/var/lib/clickhouse]
# Fri, 11 Dec 2026 20:15:31 GMT
ENV CLICKHOUSE_CONFIG=/etc/clickhouse-server/config.xml
# Fri, 11 Dec 2026 20:15:31 GMT
ENTRYPOINT ["/entrypoint.sh"]
```

-	Layers:
	-	`sha256:f74d428f3a50d80794f319eb7946ab24cf864bf8f7b5ce874517630417932f0c`  
		Last Modified: Tue, 17 Nov 2026 10:29:10 GMT  
		Size: 28.0 MB (28001401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1537055f263b81ca8d62c3e61873ff410011233474b22bfb7682bd8b47b95769`  
		Last Modified: Fri, 11 Dec 2026 20:16:04 GMT  
		Size: 7.5 MB (7514528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8bc661cd7c0efd03e93fa1744446ed87492aa9a4dd65ececd9a750c4c4e98389`  
		Last Modified: Fri, 11 Dec 2026 20:16:08 GMT  
		Size: 227.1 MB (227063116 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c00ec3495cf4886641f21ba20ce7bf92aee6429c6901df4be7641033d6eb82a7`  
		Last Modified: Fri, 11 Dec 2026 20:16:03 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9318cf5f407923c3a6da53c468024d186032daea4e5806f35476aa44187a317`  
		Last Modified: Fri, 11 Dec 2026 20:16:03 GMT  
		Size: 865.8 KB (865750 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d465ef3774cb84e7ebed3024bb416729d50259da6e08309226232f900e5e8a56`  
		Last Modified: Fri, 11 Dec 2026 20:16:04 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0b46dd0ffb5f3fef09b18e103318c13f88d21b3014c820338e5aaf8b841cb65c`  
		Last Modified: Fri, 11 Dec 2026 20:16:05 GMT  
		Size: 362.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7463960fc3ec554639a7d03284f3f18c622eef43bc0cd6148632858a8af70b06`  
		Last Modified: Fri, 11 Dec 2026 20:16:05 GMT  
		Size: 3.6 KB (3637 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `clickhouse:lts-jammy` - unknown; unknown

```console
$ docker pull clickhouse@sha256:823514ca9113cd794b59eb8f0ca17fbc0efe85747faa6ecba3efaffc92648eba
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **27.6 KB (27578 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b4dc45706262351205d751c6b0288b7e91fc21c7ef816e9099aca51f37e33b68`

```dockerfile
```

-	Layers:
	-	`sha256:d05a0b0753469a883efc72077daf273c8429cc38c085c4db27d920163c993caa`  
		Last Modified: Fri, 11 Dec 2026 20:16:03 GMT  
		Size: 27.6 KB (27578 bytes)  
		MIME: application/vnd.in-toto+json
