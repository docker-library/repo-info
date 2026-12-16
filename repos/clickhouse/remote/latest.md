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
