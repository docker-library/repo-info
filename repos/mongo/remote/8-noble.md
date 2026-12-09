## `mongo:8-noble`

```console
$ docker pull mongo@sha256:3a7cb2f394ecbc327e2f2c5e7551d7631f7d58efc3b8d8ea23dade67e7078b68
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mongo:8-noble` - linux; amd64

```console
$ docker pull mongo@sha256:0bc9441b65b004f7d73b7d443655b8847dec947078f4fdbe8b734a55987b1325
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **308.2 MB (308237825 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bdff40ba6aa7369e548c4d7923032863444893e0665f307570c0b878439c6fe0`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mongod"]`

```dockerfile
# Mon, 23 Nov 2026 10:52:26 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:52:26 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:52:26 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:52:29 GMT
ADD file:99999b0090aa60eb32b002ac67315dd17be1a25f6e9314695ee8096a19cd8146 in / 
# Mon, 23 Nov 2026 10:52:29 GMT
CMD ["/bin/bash"]
# Tue, 08 Dec 2026 21:54:32 GMT
RUN set -eux; 	groupadd --gid 999 --system mongodb; 	useradd --uid 999 --system --gid mongodb --home-dir /data/db mongodb; 	mkdir -p /data/db /data/configdb; 	chown -R mongodb:mongodb /data/db /data/configdb # buildkit
# Tue, 08 Dec 2026 21:54:43 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		jq 		numactl 		procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 08 Dec 2026 21:55:03 GMT
ENV GOSU_VERSION=1.19
# Tue, 08 Dec 2026 21:55:03 GMT
ENV JSYAML_VERSION=3.13.1
# Tue, 08 Dec 2026 21:55:03 GMT
ENV JSYAML_CHECKSUM=662e32319bdd378e91f67578e56a34954b0a2e33aca11d70ab9f4826af24b941
# Tue, 08 Dec 2026 21:55:03 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		gnupg 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		mkdir -p /opt/js-yaml/; 	wget -O /opt/js-yaml/js-yaml.tgz https://registry.npmjs.org/js-yaml/-/js-yaml-${JSYAML_VERSION}.tgz; 	echo "$JSYAML_CHECKSUM */opt/js-yaml/js-yaml.tgz" | sha256sum -c -; 	tar -xz --strip-components=1 -f /opt/js-yaml/js-yaml.tgz -C /opt/js-yaml package/dist/js-yaml.js package/package.json; 	rm /opt/js-yaml/js-yaml.tgz; 	ln -s /opt/js-yaml/dist/js-yaml.js /js-yaml.js; 		export GNUPGHOME="$(mktemp -d)"; 	wget -O KEYS 'https://pgp.mongodb.com/server-8.0.asc'; 	gpg --batch --import KEYS; 	mkdir -p /etc/apt/keyrings; 	gpg --batch --export --armor '4B0752C1BCA238C0B4EE14DC41DE058A4E7DCA05' > /etc/apt/keyrings/mongodb.asc; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" KEYS; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 21:55:03 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Tue, 08 Dec 2026 21:55:03 GMT
ARG MONGO_PACKAGE=mongodb-org
# Tue, 08 Dec 2026 21:55:03 GMT
ARG MONGO_REPO=repo.mongodb.org
# Tue, 08 Dec 2026 21:55:03 GMT
ENV MONGO_PACKAGE=mongodb-org MONGO_REPO=repo.mongodb.org
# Tue, 08 Dec 2026 21:55:03 GMT
ENV MONGO_MAJOR=8.3
# Tue, 08 Dec 2026 21:55:04 GMT
# ARGS: MONGO_PACKAGE=mongodb-org MONGO_REPO=repo.mongodb.org
RUN echo "deb [ signed-by=/etc/apt/keyrings/mongodb.asc ] http://$MONGO_REPO/apt/ubuntu noble/$MONGO_PACKAGE/$MONGO_MAJOR multiverse" | tee "/etc/apt/sources.list.d/$MONGO_PACKAGE.list" # buildkit
# Tue, 08 Dec 2026 21:55:04 GMT
ENV MONGO_VERSION=8.3.18
# Tue, 08 Dec 2026 21:55:25 GMT
# ARGS: MONGO_PACKAGE=mongodb-org MONGO_REPO=repo.mongodb.org
RUN set -x 	&& export DEBIAN_FRONTEND=noninteractive 	&& apt-get update 	&& apt-get install -y 		${MONGO_PACKAGE}=$MONGO_VERSION 		${MONGO_PACKAGE}-server=$MONGO_VERSION 		${MONGO_PACKAGE}-shell=$MONGO_VERSION 		${MONGO_PACKAGE}-mongos=$MONGO_VERSION 		${MONGO_PACKAGE}-tools=$MONGO_VERSION 		${MONGO_PACKAGE}-database=$MONGO_VERSION 		${MONGO_PACKAGE}-database-tools-extra=$MONGO_VERSION 	&& rm -rf /var/lib/apt/lists/* 	&& rm -rf /var/lib/mongodb 	&& mv /etc/mongod.conf /etc/mongod.conf.orig # buildkit
# Tue, 08 Dec 2026 21:55:25 GMT
VOLUME [/data/db /data/configdb]
# Tue, 08 Dec 2026 21:55:25 GMT
ENV HOME=/data/db
# Tue, 08 Dec 2026 21:55:25 GMT
ENV GLIBC_TUNABLES=glibc.pthread.rseq=0
# Tue, 08 Dec 2026 21:55:25 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 21:55:25 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 21:55:25 GMT
EXPOSE map[27017/tcp:{}]
# Tue, 08 Dec 2026 21:55:25 GMT
CMD ["mongod"]
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a5167928fad05eca77dbe588fca719c755a4415f872d984a606da92b0f2ffd08`  
		Last Modified: Tue, 08 Dec 2026 21:55:55 GMT  
		Size: 1.2 KB (1215 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:746f0607edfd26841f30c8e3108fd4698fb19608e9caf1c101a7051028eeb4a1`  
		Last Modified: Tue, 08 Dec 2026 21:55:56 GMT  
		Size: 3.9 MB (3859347 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d6f44d0ae3d1b12221811089b14f6dc33107db758b66209c763f4e6c391ac7ed`  
		Last Modified: Tue, 08 Dec 2026 21:55:55 GMT  
		Size: 934.2 KB (934220 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c8292dc5b5ef49dffa2b87a9a4c29b02aa55f11f534cbb4c60adb6db9b72a4bb`  
		Last Modified: Tue, 08 Dec 2026 21:55:55 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:415651cee79700747977483c0b3810c0bda413695fe6a817d157de742cfd7e3f`  
		Last Modified: Tue, 08 Dec 2026 21:55:56 GMT  
		Size: 265.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2df6d9bfc065277a8296f7447d7772927fdb484c597e37b2bad0739a87af1786`  
		Last Modified: Tue, 08 Dec 2026 21:56:05 GMT  
		Size: 273.6 MB (273643837 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:99c091a553837bff32eaa60f41935a0f79731fc19f28f39f898984e96a432015`  
		Last Modified: Tue, 08 Dec 2026 21:55:57 GMT  
		Size: 5.0 KB (5004 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mongo:8-noble` - unknown; unknown

```console
$ docker pull mongo@sha256:a6ba00afce5838ea9d2b07f5b4d746212b31815ce12f92a97d8f254a23142240
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.7 MB (2664092 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:325028dfcf6c53661884261cfa285d9a4eb6d6c2785fd8eb4cbcef3377abf675`

```dockerfile
```

-	Layers:
	-	`sha256:558522f70694168f539ab0f7cadbdaf856244b0175fca3aecb28c190e5209a3f`  
		Last Modified: Tue, 08 Dec 2026 21:55:56 GMT  
		Size: 2.6 MB (2635941 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2e7f73ff69deece7878d47592c83145ce6bd4209b6912c6b3fcb7969ad815c42`  
		Last Modified: Tue, 08 Dec 2026 21:55:55 GMT  
		Size: 28.2 KB (28151 bytes)  
		MIME: application/vnd.in-toto+json

### `mongo:8-noble` - linux; arm64 variant v8

```console
$ docker pull mongo@sha256:5c9237528622bf8cb8ab2cc1c868483a280f592a9676a5f992e74e8a4957ad94
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **294.6 MB (294633405 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:60993993c30cff6692736bd57133d269fb4816199772f760f9657c0396f55d3e`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mongod"]`

```dockerfile
# Mon, 23 Nov 2026 10:53:45 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:53:45 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:53:45 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:53:48 GMT
ADD file:5d9d432b7493eecc31fc5397e52d363328aa43879d40a60f39926d69b387e98a in / 
# Mon, 23 Nov 2026 10:53:48 GMT
CMD ["/bin/bash"]
# Tue, 08 Dec 2026 21:55:22 GMT
RUN set -eux; 	groupadd --gid 999 --system mongodb; 	useradd --uid 999 --system --gid mongodb --home-dir /data/db mongodb; 	mkdir -p /data/db /data/configdb; 	chown -R mongodb:mongodb /data/db /data/configdb # buildkit
# Tue, 08 Dec 2026 21:55:30 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		jq 		numactl 		procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 08 Dec 2026 21:55:40 GMT
ENV GOSU_VERSION=1.19
# Tue, 08 Dec 2026 21:55:40 GMT
ENV JSYAML_VERSION=3.13.1
# Tue, 08 Dec 2026 21:55:40 GMT
ENV JSYAML_CHECKSUM=662e32319bdd378e91f67578e56a34954b0a2e33aca11d70ab9f4826af24b941
# Tue, 08 Dec 2026 21:55:40 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		gnupg 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		mkdir -p /opt/js-yaml/; 	wget -O /opt/js-yaml/js-yaml.tgz https://registry.npmjs.org/js-yaml/-/js-yaml-${JSYAML_VERSION}.tgz; 	echo "$JSYAML_CHECKSUM */opt/js-yaml/js-yaml.tgz" | sha256sum -c -; 	tar -xz --strip-components=1 -f /opt/js-yaml/js-yaml.tgz -C /opt/js-yaml package/dist/js-yaml.js package/package.json; 	rm /opt/js-yaml/js-yaml.tgz; 	ln -s /opt/js-yaml/dist/js-yaml.js /js-yaml.js; 		export GNUPGHOME="$(mktemp -d)"; 	wget -O KEYS 'https://pgp.mongodb.com/server-8.0.asc'; 	gpg --batch --import KEYS; 	mkdir -p /etc/apt/keyrings; 	gpg --batch --export --armor '4B0752C1BCA238C0B4EE14DC41DE058A4E7DCA05' > /etc/apt/keyrings/mongodb.asc; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" KEYS; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 21:55:40 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Tue, 08 Dec 2026 21:55:40 GMT
ARG MONGO_PACKAGE=mongodb-org
# Tue, 08 Dec 2026 21:55:40 GMT
ARG MONGO_REPO=repo.mongodb.org
# Tue, 08 Dec 2026 21:55:40 GMT
ENV MONGO_PACKAGE=mongodb-org MONGO_REPO=repo.mongodb.org
# Tue, 08 Dec 2026 21:55:40 GMT
ENV MONGO_MAJOR=8.3
# Tue, 08 Dec 2026 21:55:40 GMT
# ARGS: MONGO_PACKAGE=mongodb-org MONGO_REPO=repo.mongodb.org
RUN echo "deb [ signed-by=/etc/apt/keyrings/mongodb.asc ] http://$MONGO_REPO/apt/ubuntu noble/$MONGO_PACKAGE/$MONGO_MAJOR multiverse" | tee "/etc/apt/sources.list.d/$MONGO_PACKAGE.list" # buildkit
# Tue, 08 Dec 2026 21:55:40 GMT
ENV MONGO_VERSION=8.3.18
# Tue, 08 Dec 2026 21:55:57 GMT
# ARGS: MONGO_PACKAGE=mongodb-org MONGO_REPO=repo.mongodb.org
RUN set -x 	&& export DEBIAN_FRONTEND=noninteractive 	&& apt-get update 	&& apt-get install -y 		${MONGO_PACKAGE}=$MONGO_VERSION 		${MONGO_PACKAGE}-server=$MONGO_VERSION 		${MONGO_PACKAGE}-shell=$MONGO_VERSION 		${MONGO_PACKAGE}-mongos=$MONGO_VERSION 		${MONGO_PACKAGE}-tools=$MONGO_VERSION 		${MONGO_PACKAGE}-database=$MONGO_VERSION 		${MONGO_PACKAGE}-database-tools-extra=$MONGO_VERSION 	&& rm -rf /var/lib/apt/lists/* 	&& rm -rf /var/lib/mongodb 	&& mv /etc/mongod.conf /etc/mongod.conf.orig # buildkit
# Tue, 08 Dec 2026 21:55:57 GMT
VOLUME [/data/db /data/configdb]
# Tue, 08 Dec 2026 21:55:57 GMT
ENV HOME=/data/db
# Tue, 08 Dec 2026 21:55:57 GMT
ENV GLIBC_TUNABLES=glibc.pthread.rseq=0
# Tue, 08 Dec 2026 21:55:57 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 21:55:57 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 21:55:57 GMT
EXPOSE map[27017/tcp:{}]
# Tue, 08 Dec 2026 21:55:57 GMT
CMD ["mongod"]
```

-	Layers:
	-	`sha256:4cd80df08cb20bc30affe4e10c7bc9f4298d8c668c6f5bf56444a8caa3bfc0cc`  
		Last Modified: Mon, 23 Nov 2026 11:43:34 GMT  
		Size: 29.0 MB (28964379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5fbf3193dd84e9d8c1d0bfaaeeb5e620d265acb3365b94dc49f791fc3c572b57`  
		Last Modified: Tue, 08 Dec 2026 21:56:28 GMT  
		Size: 1.2 KB (1214 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b2374801bad65e1481d02a9c675d2bcd952fe8f437cc6ad501a39226c3d91d6c`  
		Last Modified: Tue, 08 Dec 2026 21:56:29 GMT  
		Size: 3.7 MB (3701297 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0b87640749be951a906ef228f9238bb29635abee7d99a95bb6bdfd90b0a0105d`  
		Last Modified: Tue, 08 Dec 2026 21:56:28 GMT  
		Size: 886.7 KB (886692 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:38a7daacc554ba57942fb54238ab99fcc35663c1ce0a00f832242b90fd540575`  
		Last Modified: Tue, 08 Dec 2026 21:56:29 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:19b9a188a6196ff855f3d222cfbf2bf09e2eba9610eab8a27916c79c560dbedd`  
		Last Modified: Tue, 08 Dec 2026 21:56:30 GMT  
		Size: 265.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:649d8338d8ae5ce46cfc343da78f8a2df37e75ec5034f8de2f0e50facdbf0d33`  
		Last Modified: Tue, 08 Dec 2026 21:56:34 GMT  
		Size: 261.1 MB (261074445 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2b1f18ed3460a20301c1795c963082004919d9daf5d104042c1d192c4a1b044e`  
		Last Modified: Tue, 08 Dec 2026 21:56:30 GMT  
		Size: 5.0 KB (4997 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mongo:8-noble` - unknown; unknown

```console
$ docker pull mongo@sha256:bdd64bc3b5f298f15a7477bba321ee3b0fe5a078e82d7418cf1288350d6ec24f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.7 MB (2665407 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:67fb82861d3534e79db5171ebc55a3ffefb5787220a5ac25f3f384e0e1f4bef4`

```dockerfile
```

-	Layers:
	-	`sha256:8650e352aa2ee59456115ab5df9c4621423254324fde44bb034ae152a1de5db2`  
		Last Modified: Tue, 08 Dec 2026 21:56:29 GMT  
		Size: 2.6 MB (2637053 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:86e8629b7abdcd369f8554b8a34f1c5179b9bbe1f9a48a403828eb912b3fc50b`  
		Last Modified: Tue, 08 Dec 2026 21:56:28 GMT  
		Size: 28.4 KB (28354 bytes)  
		MIME: application/vnd.in-toto+json
