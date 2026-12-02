## `mongo:8-noble`

```console
$ docker pull mongo@sha256:8d1a75c5e7db2bfd540025732bb1845c79c20b803a7dbb7b1cd2c6c16a5e5060
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mongo:8-noble` - linux; amd64

```console
$ docker pull mongo@sha256:528a7717e782a548789e4559c6b416cc262dc997e1825110b2f0b7309c524f47
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **308.1 MB (308112698 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2821eb005bfc7e7670ba529a91fc818aa1bf4b477773ad948ef07cdb356d4b11`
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
# Wed, 02 Dec 2026 05:17:17 GMT
RUN set -eux; 	groupadd --gid 999 --system mongodb; 	useradd --uid 999 --system --gid mongodb --home-dir /data/db mongodb; 	mkdir -p /data/db /data/configdb; 	chown -R mongodb:mongodb /data/db /data/configdb # buildkit
# Wed, 02 Dec 2026 05:17:22 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		jq 		numactl 		procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:17:31 GMT
ENV GOSU_VERSION=1.19
# Wed, 02 Dec 2026 05:17:31 GMT
ENV JSYAML_VERSION=3.13.1
# Wed, 02 Dec 2026 05:17:31 GMT
ENV JSYAML_CHECKSUM=662e32319bdd378e91f67578e56a34954b0a2e33aca11d70ab9f4826af24b941
# Wed, 02 Dec 2026 05:17:31 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		gnupg 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		mkdir -p /opt/js-yaml/; 	wget -O /opt/js-yaml/js-yaml.tgz https://registry.npmjs.org/js-yaml/-/js-yaml-${JSYAML_VERSION}.tgz; 	echo "$JSYAML_CHECKSUM */opt/js-yaml/js-yaml.tgz" | sha256sum -c -; 	tar -xz --strip-components=1 -f /opt/js-yaml/js-yaml.tgz -C /opt/js-yaml package/dist/js-yaml.js package/package.json; 	rm /opt/js-yaml/js-yaml.tgz; 	ln -s /opt/js-yaml/dist/js-yaml.js /js-yaml.js; 		export GNUPGHOME="$(mktemp -d)"; 	wget -O KEYS 'https://pgp.mongodb.com/server-8.0.asc'; 	gpg --batch --import KEYS; 	mkdir -p /etc/apt/keyrings; 	gpg --batch --export --armor '4B0752C1BCA238C0B4EE14DC41DE058A4E7DCA05' > /etc/apt/keyrings/mongodb.asc; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" KEYS; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 05:17:31 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 02 Dec 2026 05:17:31 GMT
ARG MONGO_PACKAGE=mongodb-org
# Wed, 02 Dec 2026 05:17:31 GMT
ARG MONGO_REPO=repo.mongodb.org
# Wed, 02 Dec 2026 05:17:31 GMT
ENV MONGO_PACKAGE=mongodb-org MONGO_REPO=repo.mongodb.org
# Wed, 02 Dec 2026 05:17:31 GMT
ENV MONGO_MAJOR=8.3
# Wed, 02 Dec 2026 05:17:31 GMT
# ARGS: MONGO_PACKAGE=mongodb-org MONGO_REPO=repo.mongodb.org
RUN echo "deb [ signed-by=/etc/apt/keyrings/mongodb.asc ] http://$MONGO_REPO/apt/ubuntu noble/$MONGO_PACKAGE/$MONGO_MAJOR multiverse" | tee "/etc/apt/sources.list.d/$MONGO_PACKAGE.list" # buildkit
# Wed, 02 Dec 2026 05:17:31 GMT
ENV MONGO_VERSION=8.3.17
# Wed, 02 Dec 2026 05:17:48 GMT
# ARGS: MONGO_PACKAGE=mongodb-org MONGO_REPO=repo.mongodb.org
RUN set -x 	&& export DEBIAN_FRONTEND=noninteractive 	&& apt-get update 	&& apt-get install -y 		${MONGO_PACKAGE}=$MONGO_VERSION 		${MONGO_PACKAGE}-server=$MONGO_VERSION 		${MONGO_PACKAGE}-shell=$MONGO_VERSION 		${MONGO_PACKAGE}-mongos=$MONGO_VERSION 		${MONGO_PACKAGE}-tools=$MONGO_VERSION 		${MONGO_PACKAGE}-database=$MONGO_VERSION 		${MONGO_PACKAGE}-database-tools-extra=$MONGO_VERSION 	&& rm -rf /var/lib/apt/lists/* 	&& rm -rf /var/lib/mongodb 	&& mv /etc/mongod.conf /etc/mongod.conf.orig # buildkit
# Wed, 02 Dec 2026 05:17:48 GMT
VOLUME [/data/db /data/configdb]
# Wed, 02 Dec 2026 05:17:48 GMT
ENV HOME=/data/db
# Wed, 02 Dec 2026 05:17:48 GMT
ENV GLIBC_TUNABLES=glibc.pthread.rseq=0
# Wed, 02 Dec 2026 05:17:48 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 05:17:48 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 05:17:48 GMT
EXPOSE map[27017/tcp:{}]
# Wed, 02 Dec 2026 05:17:48 GMT
CMD ["mongod"]
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a0e5d4b99a3db4f85bcf75473e7e47ec036e089f3e4012db47f0090f2d7f0f22`  
		Last Modified: Wed, 02 Dec 2026 05:18:21 GMT  
		Size: 1.2 KB (1215 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:794ee6fd24ba5dc6c6bc8444ccf7441449e24068bdd8482255a5b8903435df22`  
		Last Modified: Wed, 02 Dec 2026 05:18:21 GMT  
		Size: 3.9 MB (3858182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:43a1e0f8d184baa60ea4412ab33178faa5860386de4e4e529c075b23476e78ed`  
		Last Modified: Wed, 02 Dec 2026 05:18:21 GMT  
		Size: 934.2 KB (934229 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e2067c8eb594950e4b648f74deb5f56ed3d283868fa1a7e47b6a0e42f038a249`  
		Last Modified: Wed, 02 Dec 2026 05:18:21 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:866bfdc7e8e70c737ca3640863c5f1cd0166f8515c23af8b703b67b487ee9bee`  
		Last Modified: Wed, 02 Dec 2026 05:18:22 GMT  
		Size: 263.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:463e5c9d943a3c0ea362912ce2568d4b2e2f459b6c8e2739dedf0c3dd2bffc35`  
		Last Modified: Wed, 02 Dec 2026 05:18:27 GMT  
		Size: 273.5 MB (273519872 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5ed1fadaf918102018d875beb2cebb7bc3b2fda7d5d1984b7a6d16ac586ac57a`  
		Last Modified: Wed, 02 Dec 2026 05:18:22 GMT  
		Size: 5.0 KB (5000 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mongo:8-noble` - unknown; unknown

```console
$ docker pull mongo@sha256:8afaa8ac49402a4886596a874c9fa8a49195094e70eaa4099630fa13f02c933d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.7 MB (2664092 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0c44477c9c08fe52f62da302f42995f221d9d5ca1f1f94bf4409337689a8475b`

```dockerfile
```

-	Layers:
	-	`sha256:826293f2fa674b58135bf9a89f41958fe31a08b3000c553073c23e25ccd1dde4`  
		Last Modified: Wed, 02 Dec 2026 05:18:21 GMT  
		Size: 2.6 MB (2635941 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a71fba5b3886d3e1b72aeb0c2592c3703249371974a007334a62d4ca9e6ebe75`  
		Last Modified: Wed, 02 Dec 2026 05:18:20 GMT  
		Size: 28.2 KB (28151 bytes)  
		MIME: application/vnd.in-toto+json

### `mongo:8-noble` - linux; arm64 variant v8

```console
$ docker pull mongo@sha256:af7530772bbc044310f24687ab01e63181627024beb8b814e07a9187009315e1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **294.5 MB (294547119 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b5bdc911b4839498da408e700cc141210fb9376f8ca2e483ed7e6941824a0c37`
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
# Wed, 02 Dec 2026 05:17:07 GMT
RUN set -eux; 	groupadd --gid 999 --system mongodb; 	useradd --uid 999 --system --gid mongodb --home-dir /data/db mongodb; 	mkdir -p /data/db /data/configdb; 	chown -R mongodb:mongodb /data/db /data/configdb # buildkit
# Wed, 02 Dec 2026 05:17:13 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		jq 		numactl 		procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:17:23 GMT
ENV GOSU_VERSION=1.19
# Wed, 02 Dec 2026 05:17:23 GMT
ENV JSYAML_VERSION=3.13.1
# Wed, 02 Dec 2026 05:17:23 GMT
ENV JSYAML_CHECKSUM=662e32319bdd378e91f67578e56a34954b0a2e33aca11d70ab9f4826af24b941
# Wed, 02 Dec 2026 05:17:23 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		gnupg 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		mkdir -p /opt/js-yaml/; 	wget -O /opt/js-yaml/js-yaml.tgz https://registry.npmjs.org/js-yaml/-/js-yaml-${JSYAML_VERSION}.tgz; 	echo "$JSYAML_CHECKSUM */opt/js-yaml/js-yaml.tgz" | sha256sum -c -; 	tar -xz --strip-components=1 -f /opt/js-yaml/js-yaml.tgz -C /opt/js-yaml package/dist/js-yaml.js package/package.json; 	rm /opt/js-yaml/js-yaml.tgz; 	ln -s /opt/js-yaml/dist/js-yaml.js /js-yaml.js; 		export GNUPGHOME="$(mktemp -d)"; 	wget -O KEYS 'https://pgp.mongodb.com/server-8.0.asc'; 	gpg --batch --import KEYS; 	mkdir -p /etc/apt/keyrings; 	gpg --batch --export --armor '4B0752C1BCA238C0B4EE14DC41DE058A4E7DCA05' > /etc/apt/keyrings/mongodb.asc; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" KEYS; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 02 Dec 2026 05:17:23 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 02 Dec 2026 05:17:23 GMT
ARG MONGO_PACKAGE=mongodb-org
# Wed, 02 Dec 2026 05:17:23 GMT
ARG MONGO_REPO=repo.mongodb.org
# Wed, 02 Dec 2026 05:17:23 GMT
ENV MONGO_PACKAGE=mongodb-org MONGO_REPO=repo.mongodb.org
# Wed, 02 Dec 2026 05:17:23 GMT
ENV MONGO_MAJOR=8.3
# Wed, 02 Dec 2026 05:17:23 GMT
# ARGS: MONGO_PACKAGE=mongodb-org MONGO_REPO=repo.mongodb.org
RUN echo "deb [ signed-by=/etc/apt/keyrings/mongodb.asc ] http://$MONGO_REPO/apt/ubuntu noble/$MONGO_PACKAGE/$MONGO_MAJOR multiverse" | tee "/etc/apt/sources.list.d/$MONGO_PACKAGE.list" # buildkit
# Wed, 02 Dec 2026 05:17:23 GMT
ENV MONGO_VERSION=8.3.17
# Wed, 02 Dec 2026 05:17:43 GMT
# ARGS: MONGO_PACKAGE=mongodb-org MONGO_REPO=repo.mongodb.org
RUN set -x 	&& export DEBIAN_FRONTEND=noninteractive 	&& apt-get update 	&& apt-get install -y 		${MONGO_PACKAGE}=$MONGO_VERSION 		${MONGO_PACKAGE}-server=$MONGO_VERSION 		${MONGO_PACKAGE}-shell=$MONGO_VERSION 		${MONGO_PACKAGE}-mongos=$MONGO_VERSION 		${MONGO_PACKAGE}-tools=$MONGO_VERSION 		${MONGO_PACKAGE}-database=$MONGO_VERSION 		${MONGO_PACKAGE}-database-tools-extra=$MONGO_VERSION 	&& rm -rf /var/lib/apt/lists/* 	&& rm -rf /var/lib/mongodb 	&& mv /etc/mongod.conf /etc/mongod.conf.orig # buildkit
# Wed, 02 Dec 2026 05:17:43 GMT
VOLUME [/data/db /data/configdb]
# Wed, 02 Dec 2026 05:17:43 GMT
ENV HOME=/data/db
# Wed, 02 Dec 2026 05:17:43 GMT
ENV GLIBC_TUNABLES=glibc.pthread.rseq=0
# Wed, 02 Dec 2026 05:17:43 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 02 Dec 2026 05:17:43 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 02 Dec 2026 05:17:43 GMT
EXPOSE map[27017/tcp:{}]
# Wed, 02 Dec 2026 05:17:43 GMT
CMD ["mongod"]
```

-	Layers:
	-	`sha256:4cd80df08cb20bc30affe4e10c7bc9f4298d8c668c6f5bf56444a8caa3bfc0cc`  
		Last Modified: Mon, 23 Nov 2026 11:43:34 GMT  
		Size: 29.0 MB (28964379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ae4feb2f829ab531be98089235a325617c03c63bd2592916b10595a48b034c4a`  
		Last Modified: Wed, 02 Dec 2026 05:18:15 GMT  
		Size: 1.2 KB (1215 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:682cc4d9f8fe19ee9e2f9eded01c7ec498b78c023db581bb6880a1dd7a0fba49`  
		Last Modified: Wed, 02 Dec 2026 05:18:15 GMT  
		Size: 3.7 MB (3700046 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5e1dc46c7572266cde66a1346519cb9a7e8c955f08086f915dac67165375a66d`  
		Last Modified: Wed, 02 Dec 2026 05:18:15 GMT  
		Size: 886.7 KB (886694 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c6ee0e7cfea1c1b1a51d3c3c25ba93893241ac05ca0ad0556351c374acafe757`  
		Last Modified: Wed, 02 Dec 2026 05:18:15 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3002240b15e95cbd3138e274d741fe6abd43c293387869edc80901833b89ab30`  
		Last Modified: Wed, 02 Dec 2026 05:18:16 GMT  
		Size: 262.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:940c817e0b6e0657354ccbeaca0f9069c29b0330295322fe7fcad1e8e71a8e4c`  
		Last Modified: Wed, 02 Dec 2026 05:18:21 GMT  
		Size: 261.0 MB (260989407 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e186ba1a513631fe5ed1829ff1f7a5f6b274277f2076984935bac6acbfac9f30`  
		Last Modified: Wed, 02 Dec 2026 05:18:16 GMT  
		Size: 5.0 KB (5000 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mongo:8-noble` - unknown; unknown

```console
$ docker pull mongo@sha256:2a52b756818bae840ee2c7cfda4582def260396ff5d4953185511f66fa48e07b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.7 MB (2665407 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1c633303f48fbf32406b0f5d90a66a13cf4fa999d71bca72babeb4ebd873b080`

```dockerfile
```

-	Layers:
	-	`sha256:6daf142c5847b6c482145344bd28910cdea19fff3cb12f111e6d677654737866`  
		Last Modified: Wed, 02 Dec 2026 05:18:15 GMT  
		Size: 2.6 MB (2637053 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:fa56b3092863eeb54ab35c3e3c563577939428f0ac63b7a0c8c44751c0dcf478`  
		Last Modified: Wed, 02 Dec 2026 05:18:15 GMT  
		Size: 28.4 KB (28354 bytes)  
		MIME: application/vnd.in-toto+json
