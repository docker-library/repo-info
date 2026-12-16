## `mongo:8-noble`

```console
$ docker pull mongo@sha256:ac2c450993fad94bef1f29ce542544177aa677d7d3aae2301060f08a533eb52f
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mongo:8-noble` - linux; amd64

```console
$ docker pull mongo@sha256:9c9c765309278f6e3f9eb5ed537b072c96da0731bcd32d2b8525f5f6bf8680d0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **306.1 MB (306060284 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1bc360b4be86a493f66cf8a6561643cb079fd77ca51f84d24d291e20c9724c6c`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mongod"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:33 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:33 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:33 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:28:36 GMT
ADD file:386e8095830c34a79fdb0d6c794ef42edc41f22d265be423b66bf5f7812db703 in / 
# Mon, 14 Dec 2026 21:28:37 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:45:09 GMT
RUN set -eux; 	groupadd --gid 999 --system mongodb; 	useradd --uid 999 --system --gid mongodb --home-dir /data/db mongodb; 	mkdir -p /data/db /data/configdb; 	chown -R mongodb:mongodb /data/db /data/configdb # buildkit
# Wed, 16 Dec 2026 02:45:15 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		jq 		numactl 		procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:45:23 GMT
ENV GOSU_VERSION=1.19
# Wed, 16 Dec 2026 02:45:23 GMT
ENV JSYAML_VERSION=3.13.1
# Wed, 16 Dec 2026 02:45:23 GMT
ENV JSYAML_CHECKSUM=662e32319bdd378e91f67578e56a34954b0a2e33aca11d70ab9f4826af24b941
# Wed, 16 Dec 2026 02:45:23 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		gnupg 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		mkdir -p /opt/js-yaml/; 	wget -O /opt/js-yaml/js-yaml.tgz https://registry.npmjs.org/js-yaml/-/js-yaml-${JSYAML_VERSION}.tgz; 	echo "$JSYAML_CHECKSUM */opt/js-yaml/js-yaml.tgz" | sha256sum -c -; 	tar -xz --strip-components=1 -f /opt/js-yaml/js-yaml.tgz -C /opt/js-yaml package/dist/js-yaml.js package/package.json; 	rm /opt/js-yaml/js-yaml.tgz; 	ln -s /opt/js-yaml/dist/js-yaml.js /js-yaml.js; 		export GNUPGHOME="$(mktemp -d)"; 	wget -O KEYS 'https://pgp.mongodb.com/server-8.0.asc'; 	gpg --batch --import KEYS; 	mkdir -p /etc/apt/keyrings; 	gpg --batch --export --armor '4B0752C1BCA238C0B4EE14DC41DE058A4E7DCA05' > /etc/apt/keyrings/mongodb.asc; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" KEYS; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 16 Dec 2026 02:45:23 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 02:45:23 GMT
ARG MONGO_PACKAGE=mongodb-org
# Wed, 16 Dec 2026 02:45:23 GMT
ARG MONGO_REPO=repo.mongodb.org
# Wed, 16 Dec 2026 02:45:23 GMT
ENV MONGO_PACKAGE=mongodb-org MONGO_REPO=repo.mongodb.org
# Wed, 16 Dec 2026 02:45:23 GMT
ENV MONGO_MAJOR=8.3
# Wed, 16 Dec 2026 02:45:23 GMT
# ARGS: MONGO_PACKAGE=mongodb-org MONGO_REPO=repo.mongodb.org
RUN echo "deb [ signed-by=/etc/apt/keyrings/mongodb.asc ] http://$MONGO_REPO/apt/ubuntu noble/$MONGO_PACKAGE/$MONGO_MAJOR multiverse" | tee "/etc/apt/sources.list.d/$MONGO_PACKAGE.list" # buildkit
# Wed, 16 Dec 2026 02:45:23 GMT
ENV MONGO_VERSION=8.3.18
# Wed, 16 Dec 2026 02:45:40 GMT
# ARGS: MONGO_PACKAGE=mongodb-org MONGO_REPO=repo.mongodb.org
RUN set -x 	&& export DEBIAN_FRONTEND=noninteractive 	&& apt-get update 	&& apt-get install -y 		${MONGO_PACKAGE}=$MONGO_VERSION 		${MONGO_PACKAGE}-server=$MONGO_VERSION 		${MONGO_PACKAGE}-shell=$MONGO_VERSION 		${MONGO_PACKAGE}-mongos=$MONGO_VERSION 		${MONGO_PACKAGE}-tools=$MONGO_VERSION 		${MONGO_PACKAGE}-database=$MONGO_VERSION 		${MONGO_PACKAGE}-database-tools-extra=$MONGO_VERSION 	&& rm -rf /var/lib/apt/lists/* 	&& rm -rf /var/lib/mongodb 	&& mv /etc/mongod.conf /etc/mongod.conf.orig # buildkit
# Wed, 16 Dec 2026 02:45:40 GMT
VOLUME [/data/db /data/configdb]
# Wed, 16 Dec 2026 02:45:40 GMT
ENV HOME=/data/db
# Wed, 16 Dec 2026 02:45:40 GMT
ENV GLIBC_TUNABLES=glibc.pthread.rseq=0
# Wed, 16 Dec 2026 02:45:40 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 02:45:40 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:45:40 GMT
EXPOSE map[27017/tcp:{}]
# Wed, 16 Dec 2026 02:45:40 GMT
CMD ["mongod"]
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3bddc583a0a3f1ace510d542824a3d851849133ed81cc5cb025f40b1b5c68af1`  
		Last Modified: Wed, 16 Dec 2026 02:46:36 GMT  
		Size: 1.2 KB (1214 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e1ffb5302e33a9c2130f2ff40d917e83ffa437dce7740dd340cace2752502e2a`  
		Last Modified: Wed, 16 Dec 2026 02:46:37 GMT  
		Size: 1.5 MB (1451364 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:632e45139f2d73ac6b7c2148b8aa4c31575b175a8189609edf189a27f8159c82`  
		Last Modified: Wed, 16 Dec 2026 02:46:36 GMT  
		Size: 934.1 KB (934127 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:abdc526ca4d727905b3a457a5dc91e29436d8214562c20d267d44955cc38fa73`  
		Last Modified: Wed, 16 Dec 2026 02:46:36 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0eaa7049d86860597b6feb4cc114a4beb238040607462aa886f8479b0f3efe56`  
		Last Modified: Wed, 16 Dec 2026 02:46:38 GMT  
		Size: 262.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fdaa5a6f793d41aedbcb1bac7c5b29ce8e4a6777a6592ef64d64b28559c4bd4c`  
		Last Modified: Wed, 16 Dec 2026 02:46:43 GMT  
		Size: 273.9 MB (273872376 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f8d43c3cc91b162023b6f14688e8f6e5d5d0d7f6d91a4a9085dabce2192edd86`  
		Last Modified: Wed, 16 Dec 2026 02:46:38 GMT  
		Size: 5.0 KB (5000 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mongo:8-noble` - unknown; unknown

```console
$ docker pull mongo@sha256:6b714c675e646ff894e2306f6e133a17177856a481bfcfb896ca6f6e9ba0f872
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (2978213 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e560569bd78ea926b531cc111b579fd303e4ed1c0cf0779b8be8bf6e1eb64c49`

```dockerfile
```

-	Layers:
	-	`sha256:482a7bbad1a7bb78b2e52680c69212b3c8afde855c218b35bb41b8be6dc0c6d4`  
		Last Modified: Wed, 16 Dec 2026 02:46:37 GMT  
		Size: 3.0 MB (2950063 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1bd49e357d12cb36f0684b5d511b5c9b23f1ae10415130e6685c80034051e57c`  
		Last Modified: Wed, 16 Dec 2026 02:46:36 GMT  
		Size: 28.1 KB (28150 bytes)  
		MIME: application/vnd.in-toto+json

### `mongo:8-noble` - linux; arm64 variant v8

```console
$ docker pull mongo@sha256:24475e36c87e12cedeff8fae649f4981b1e03b501a76599d33750b9da86e0eed
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **292.5 MB (292524344 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d50cc2e63617466424dd8f19a66cdb4da8a33ab64cd7dd0159fb46c037d7a55a`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mongod"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:59 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:59 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:29:02 GMT
ADD file:4083c8fc46a7ac99a1dbd21c49b0aac6cbb5f4b22a18d9ea2e5006913a76784d in / 
# Mon, 14 Dec 2026 21:29:02 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:46:22 GMT
RUN set -eux; 	groupadd --gid 999 --system mongodb; 	useradd --uid 999 --system --gid mongodb --home-dir /data/db mongodb; 	mkdir -p /data/db /data/configdb; 	chown -R mongodb:mongodb /data/db /data/configdb # buildkit
# Wed, 16 Dec 2026 02:46:30 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		jq 		numactl 		procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:46:40 GMT
ENV GOSU_VERSION=1.19
# Wed, 16 Dec 2026 02:46:40 GMT
ENV JSYAML_VERSION=3.13.1
# Wed, 16 Dec 2026 02:46:40 GMT
ENV JSYAML_CHECKSUM=662e32319bdd378e91f67578e56a34954b0a2e33aca11d70ab9f4826af24b941
# Wed, 16 Dec 2026 02:46:40 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		gnupg 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		mkdir -p /opt/js-yaml/; 	wget -O /opt/js-yaml/js-yaml.tgz https://registry.npmjs.org/js-yaml/-/js-yaml-${JSYAML_VERSION}.tgz; 	echo "$JSYAML_CHECKSUM */opt/js-yaml/js-yaml.tgz" | sha256sum -c -; 	tar -xz --strip-components=1 -f /opt/js-yaml/js-yaml.tgz -C /opt/js-yaml package/dist/js-yaml.js package/package.json; 	rm /opt/js-yaml/js-yaml.tgz; 	ln -s /opt/js-yaml/dist/js-yaml.js /js-yaml.js; 		export GNUPGHOME="$(mktemp -d)"; 	wget -O KEYS 'https://pgp.mongodb.com/server-8.0.asc'; 	gpg --batch --import KEYS; 	mkdir -p /etc/apt/keyrings; 	gpg --batch --export --armor '4B0752C1BCA238C0B4EE14DC41DE058A4E7DCA05' > /etc/apt/keyrings/mongodb.asc; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" KEYS; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 16 Dec 2026 02:46:40 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 02:46:40 GMT
ARG MONGO_PACKAGE=mongodb-org
# Wed, 16 Dec 2026 02:46:40 GMT
ARG MONGO_REPO=repo.mongodb.org
# Wed, 16 Dec 2026 02:46:40 GMT
ENV MONGO_PACKAGE=mongodb-org MONGO_REPO=repo.mongodb.org
# Wed, 16 Dec 2026 02:46:40 GMT
ENV MONGO_MAJOR=8.3
# Wed, 16 Dec 2026 02:46:40 GMT
# ARGS: MONGO_PACKAGE=mongodb-org MONGO_REPO=repo.mongodb.org
RUN echo "deb [ signed-by=/etc/apt/keyrings/mongodb.asc ] http://$MONGO_REPO/apt/ubuntu noble/$MONGO_PACKAGE/$MONGO_MAJOR multiverse" | tee "/etc/apt/sources.list.d/$MONGO_PACKAGE.list" # buildkit
# Wed, 16 Dec 2026 02:46:40 GMT
ENV MONGO_VERSION=8.3.18
# Wed, 16 Dec 2026 02:46:56 GMT
# ARGS: MONGO_PACKAGE=mongodb-org MONGO_REPO=repo.mongodb.org
RUN set -x 	&& export DEBIAN_FRONTEND=noninteractive 	&& apt-get update 	&& apt-get install -y 		${MONGO_PACKAGE}=$MONGO_VERSION 		${MONGO_PACKAGE}-server=$MONGO_VERSION 		${MONGO_PACKAGE}-shell=$MONGO_VERSION 		${MONGO_PACKAGE}-mongos=$MONGO_VERSION 		${MONGO_PACKAGE}-tools=$MONGO_VERSION 		${MONGO_PACKAGE}-database=$MONGO_VERSION 		${MONGO_PACKAGE}-database-tools-extra=$MONGO_VERSION 	&& rm -rf /var/lib/apt/lists/* 	&& rm -rf /var/lib/mongodb 	&& mv /etc/mongod.conf /etc/mongod.conf.orig # buildkit
# Wed, 16 Dec 2026 02:46:56 GMT
VOLUME [/data/db /data/configdb]
# Wed, 16 Dec 2026 02:46:56 GMT
ENV HOME=/data/db
# Wed, 16 Dec 2026 02:46:56 GMT
ENV GLIBC_TUNABLES=glibc.pthread.rseq=0
# Wed, 16 Dec 2026 02:46:56 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 02:46:56 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:46:56 GMT
EXPOSE map[27017/tcp:{}]
# Wed, 16 Dec 2026 02:46:56 GMT
CMD ["mongod"]
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1dd77448a01dbcd60ee37ab710faf44e45ced334a10ac45f49bf38adf584bd08`  
		Last Modified: Wed, 16 Dec 2026 02:47:53 GMT  
		Size: 1.2 KB (1214 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8c90cbdb64675bddadc5ca9e90cbb7c1ba21c2b2a742eb205cd46957b26e9fd2`  
		Last Modified: Wed, 16 Dec 2026 02:47:53 GMT  
		Size: 1.4 MB (1435231 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8df71893ecda4993ff2b2c05eae9e2bb287161b9c20432b0ccd78a8d13af6ead`  
		Last Modified: Wed, 16 Dec 2026 02:47:53 GMT  
		Size: 886.6 KB (886556 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:323beabd85b0ad64fa5be5bedfd48a724ff3a945859a3a594cc3f133d7cf817f`  
		Last Modified: Wed, 16 Dec 2026 02:47:53 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6cb1f53d2c5879e37942eadee1cabb873430d0fe6cd3a02e3805b010992ed132`  
		Last Modified: Wed, 16 Dec 2026 02:47:54 GMT  
		Size: 263.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eff8cb0aeab5095d7c8b42adf08049ac49aefe65ebd42fb12e4a715b71cca9a1`  
		Last Modified: Wed, 16 Dec 2026 02:48:00 GMT  
		Size: 261.2 MB (261228245 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f491bad45cd548c5e02ff38c89e5a77f337fde8314525b960b296274bf38d1e8`  
		Last Modified: Wed, 16 Dec 2026 02:47:55 GMT  
		Size: 5.0 KB (5003 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mongo:8-noble` - unknown; unknown

```console
$ docker pull mongo@sha256:1bb4b550ef066d5d73fff70bc440ba583d577122e8bc2c5635fcf32284098fb7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.0 MB (2979528 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:66e0655bc907eb59a730ed8d65ff8c8762700a55583aaee82dd3d47ffb27f317`

```dockerfile
```

-	Layers:
	-	`sha256:ec016985fa1ccf5005f77db839aa256e1c60c2404dedea38eb76ebeb363c9fd7`  
		Last Modified: Wed, 16 Dec 2026 02:47:53 GMT  
		Size: 3.0 MB (2951175 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c61e81e36f59b37343ece43eb139788d34e63d45f496669dfb191e37bfa6ec00`  
		Last Modified: Wed, 16 Dec 2026 02:47:53 GMT  
		Size: 28.4 KB (28353 bytes)  
		MIME: application/vnd.in-toto+json
