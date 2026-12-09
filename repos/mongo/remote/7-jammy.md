## `mongo:7-jammy`

```console
$ docker pull mongo@sha256:2d752144818d9e988b667df92092ec05666cc4008d0ec5b6a0ff92ab241aec2c
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mongo:7-jammy` - linux; amd64

```console
$ docker pull mongo@sha256:1a9a2788f42f574f0f937c9c0c981fe84140a2b6bcb2777d9edcb7896ef19b97
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **301.4 MB (301351950 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:84cc29f7d44bb4e181c0f537eb2c8bc5672b93a066318deac780406d865ca0af`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mongod"]`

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
# Tue, 08 Dec 2026 21:54:37 GMT
RUN set -eux; 	groupadd --gid 999 --system mongodb; 	useradd --uid 999 --system --gid mongodb --home-dir /data/db mongodb; 	mkdir -p /data/db /data/configdb; 	chown -R mongodb:mongodb /data/db /data/configdb # buildkit
# Tue, 08 Dec 2026 21:54:58 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		jq 		numactl 		procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 08 Dec 2026 21:55:23 GMT
ENV GOSU_VERSION=1.19
# Tue, 08 Dec 2026 21:55:23 GMT
ENV JSYAML_VERSION=3.13.1
# Tue, 08 Dec 2026 21:55:23 GMT
ENV JSYAML_CHECKSUM=662e32319bdd378e91f67578e56a34954b0a2e33aca11d70ab9f4826af24b941
# Tue, 08 Dec 2026 21:55:23 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		gnupg 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		mkdir -p /opt/js-yaml/; 	wget -O /opt/js-yaml/js-yaml.tgz https://registry.npmjs.org/js-yaml/-/js-yaml-${JSYAML_VERSION}.tgz; 	echo "$JSYAML_CHECKSUM */opt/js-yaml/js-yaml.tgz" | sha256sum -c -; 	tar -xz --strip-components=1 -f /opt/js-yaml/js-yaml.tgz -C /opt/js-yaml package/dist/js-yaml.js package/package.json; 	rm /opt/js-yaml/js-yaml.tgz; 	ln -s /opt/js-yaml/dist/js-yaml.js /js-yaml.js; 		export GNUPGHOME="$(mktemp -d)"; 	wget -O KEYS 'https://pgp.mongodb.com/server-7.0.asc'; 	gpg --batch --import KEYS; 	mkdir -p /etc/apt/keyrings; 	gpg --batch --export --armor 'E58830201F7DD82CD808AA84160D26BB1785BA38' > /etc/apt/keyrings/mongodb.asc; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" KEYS; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 21:55:23 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Tue, 08 Dec 2026 21:55:23 GMT
ARG MONGO_PACKAGE=mongodb-org
# Tue, 08 Dec 2026 21:55:23 GMT
ARG MONGO_REPO=repo.mongodb.org
# Tue, 08 Dec 2026 21:55:23 GMT
ENV MONGO_PACKAGE=mongodb-org MONGO_REPO=repo.mongodb.org
# Tue, 08 Dec 2026 21:55:23 GMT
ENV MONGO_MAJOR=7.0
# Tue, 08 Dec 2026 21:55:23 GMT
# ARGS: MONGO_PACKAGE=mongodb-org MONGO_REPO=repo.mongodb.org
RUN echo "deb [ signed-by=/etc/apt/keyrings/mongodb.asc ] http://$MONGO_REPO/apt/ubuntu jammy/$MONGO_PACKAGE/$MONGO_MAJOR multiverse" | tee "/etc/apt/sources.list.d/$MONGO_PACKAGE.list" # buildkit
# Tue, 08 Dec 2026 21:55:23 GMT
ENV MONGO_VERSION=7.0.50
# Tue, 08 Dec 2026 21:55:47 GMT
# ARGS: MONGO_PACKAGE=mongodb-org MONGO_REPO=repo.mongodb.org
RUN set -x 	&& export DEBIAN_FRONTEND=noninteractive 	&& apt-get update 	&& apt-get install -y 		${MONGO_PACKAGE}=$MONGO_VERSION 		${MONGO_PACKAGE}-server=$MONGO_VERSION 		${MONGO_PACKAGE}-shell=$MONGO_VERSION 		${MONGO_PACKAGE}-mongos=$MONGO_VERSION 		${MONGO_PACKAGE}-tools=$MONGO_VERSION 		${MONGO_PACKAGE}-database=$MONGO_VERSION 		${MONGO_PACKAGE}-database-tools-extra=$MONGO_VERSION 	&& rm -rf /var/lib/apt/lists/* 	&& rm -rf /var/lib/mongodb 	&& mv /etc/mongod.conf /etc/mongod.conf.orig # buildkit
# Tue, 08 Dec 2026 21:55:47 GMT
VOLUME [/data/db /data/configdb]
# Tue, 08 Dec 2026 21:55:47 GMT
ENV HOME=/data/db
# Tue, 08 Dec 2026 21:55:47 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 21:55:47 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 21:55:47 GMT
EXPOSE map[27017/tcp:{}]
# Tue, 08 Dec 2026 21:55:47 GMT
CMD ["mongod"]
```

-	Layers:
	-	`sha256:ba082564e6605eeb2e1abc91a762985d2e8afea393433de08e798c1eee36d028`  
		Last Modified: Tue, 17 Nov 2026 10:29:03 GMT  
		Size: 30.1 MB (30069815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c451cf305a491bef70c1cba070b543245ab34ac92b0bebacd8b4e5e60694f1fb`  
		Last Modified: Tue, 08 Dec 2026 21:56:19 GMT  
		Size: 1.8 KB (1782 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2b93e73f9d6174e9343c0f6d6c50b1e250388bfaca989cde76187cbe3b7fa7fc`  
		Last Modified: Tue, 08 Dec 2026 21:56:19 GMT  
		Size: 1.5 MB (1453659 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f2493f22c1c3e44d7ec42c7e00a8802da397df21ed698437f68c29c885ac7813`  
		Last Modified: Tue, 08 Dec 2026 21:56:19 GMT  
		Size: 898.9 KB (898883 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:29afd713d26b94c3282bbaf8146812a72fc7957ab207f6921ebb4fde183b6479`  
		Last Modified: Tue, 08 Dec 2026 21:56:19 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1993d0a5a7b9ed23553774848e6a89ca5e436c7ac2edf65d45865e39c8cd1964`  
		Last Modified: Tue, 08 Dec 2026 21:56:20 GMT  
		Size: 263.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:50c3786526ff5bff86c1dfb235d743f6c952dc6d5b05cb1cd77d7154007e29a1`  
		Last Modified: Tue, 08 Dec 2026 21:56:25 GMT  
		Size: 268.9 MB (268922428 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e82f19a7cdc06ea7784b7cfa710288729776b65985696eb73b41816b7e754410`  
		Last Modified: Tue, 08 Dec 2026 21:56:20 GMT  
		Size: 5.0 KB (5004 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mongo:7-jammy` - unknown; unknown

```console
$ docker pull mongo@sha256:7a15b6229e888a9ace1cf4baf39409aff3b649e7611eeafc9e10213a42e15b23
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3223862 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:032e691a3c7265ba2d1f37784a52d61859774919f5614058c6e99f5b32fae118`

```dockerfile
```

-	Layers:
	-	`sha256:441f714d575cf54b5fbbadcbcece5e869a5dedc17b94ebf0213302143ba03274`  
		Last Modified: Tue, 08 Dec 2026 21:56:19 GMT  
		Size: 3.2 MB (3195975 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0308db95fbeee94d054be3c42812cb075876cabd5e660457cfc050857269d410`  
		Last Modified: Tue, 08 Dec 2026 21:56:19 GMT  
		Size: 27.9 KB (27887 bytes)  
		MIME: application/vnd.in-toto+json

### `mongo:7-jammy` - linux; arm64 variant v8

```console
$ docker pull mongo@sha256:093ba869fe142bc2d8a3dbc355916d3786cacfd60ea6a454d1b54bc1ec20d4fd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **287.7 MB (287704377 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6e2d52aad6de023ae242abe013709c93cd51873ab4fe15abc947a9c44c9047e6`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mongod"]`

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
# Tue, 08 Dec 2026 21:55:28 GMT
RUN set -eux; 	groupadd --gid 999 --system mongodb; 	useradd --uid 999 --system --gid mongodb --home-dir /data/db mongodb; 	mkdir -p /data/db /data/configdb; 	chown -R mongodb:mongodb /data/db /data/configdb # buildkit
# Tue, 08 Dec 2026 21:55:39 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		jq 		numactl 		procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 08 Dec 2026 21:55:51 GMT
ENV GOSU_VERSION=1.19
# Tue, 08 Dec 2026 21:55:51 GMT
ENV JSYAML_VERSION=3.13.1
# Tue, 08 Dec 2026 21:55:51 GMT
ENV JSYAML_CHECKSUM=662e32319bdd378e91f67578e56a34954b0a2e33aca11d70ab9f4826af24b941
# Tue, 08 Dec 2026 21:55:51 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		gnupg 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		mkdir -p /opt/js-yaml/; 	wget -O /opt/js-yaml/js-yaml.tgz https://registry.npmjs.org/js-yaml/-/js-yaml-${JSYAML_VERSION}.tgz; 	echo "$JSYAML_CHECKSUM */opt/js-yaml/js-yaml.tgz" | sha256sum -c -; 	tar -xz --strip-components=1 -f /opt/js-yaml/js-yaml.tgz -C /opt/js-yaml package/dist/js-yaml.js package/package.json; 	rm /opt/js-yaml/js-yaml.tgz; 	ln -s /opt/js-yaml/dist/js-yaml.js /js-yaml.js; 		export GNUPGHOME="$(mktemp -d)"; 	wget -O KEYS 'https://pgp.mongodb.com/server-7.0.asc'; 	gpg --batch --import KEYS; 	mkdir -p /etc/apt/keyrings; 	gpg --batch --export --armor 'E58830201F7DD82CD808AA84160D26BB1785BA38' > /etc/apt/keyrings/mongodb.asc; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" KEYS; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 21:55:51 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Tue, 08 Dec 2026 21:55:51 GMT
ARG MONGO_PACKAGE=mongodb-org
# Tue, 08 Dec 2026 21:55:51 GMT
ARG MONGO_REPO=repo.mongodb.org
# Tue, 08 Dec 2026 21:55:51 GMT
ENV MONGO_PACKAGE=mongodb-org MONGO_REPO=repo.mongodb.org
# Tue, 08 Dec 2026 21:55:51 GMT
ENV MONGO_MAJOR=7.0
# Tue, 08 Dec 2026 21:55:51 GMT
# ARGS: MONGO_PACKAGE=mongodb-org MONGO_REPO=repo.mongodb.org
RUN echo "deb [ signed-by=/etc/apt/keyrings/mongodb.asc ] http://$MONGO_REPO/apt/ubuntu jammy/$MONGO_PACKAGE/$MONGO_MAJOR multiverse" | tee "/etc/apt/sources.list.d/$MONGO_PACKAGE.list" # buildkit
# Tue, 08 Dec 2026 21:55:51 GMT
ENV MONGO_VERSION=7.0.50
# Tue, 08 Dec 2026 21:56:14 GMT
# ARGS: MONGO_PACKAGE=mongodb-org MONGO_REPO=repo.mongodb.org
RUN set -x 	&& export DEBIAN_FRONTEND=noninteractive 	&& apt-get update 	&& apt-get install -y 		${MONGO_PACKAGE}=$MONGO_VERSION 		${MONGO_PACKAGE}-server=$MONGO_VERSION 		${MONGO_PACKAGE}-shell=$MONGO_VERSION 		${MONGO_PACKAGE}-mongos=$MONGO_VERSION 		${MONGO_PACKAGE}-tools=$MONGO_VERSION 		${MONGO_PACKAGE}-database=$MONGO_VERSION 		${MONGO_PACKAGE}-database-tools-extra=$MONGO_VERSION 	&& rm -rf /var/lib/apt/lists/* 	&& rm -rf /var/lib/mongodb 	&& mv /etc/mongod.conf /etc/mongod.conf.orig # buildkit
# Tue, 08 Dec 2026 21:56:14 GMT
VOLUME [/data/db /data/configdb]
# Tue, 08 Dec 2026 21:56:14 GMT
ENV HOME=/data/db
# Tue, 08 Dec 2026 21:56:14 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 21:56:14 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 21:56:14 GMT
EXPOSE map[27017/tcp:{}]
# Tue, 08 Dec 2026 21:56:14 GMT
CMD ["mongod"]
```

-	Layers:
	-	`sha256:f74d428f3a50d80794f319eb7946ab24cf864bf8f7b5ce874517630417932f0c`  
		Last Modified: Tue, 17 Nov 2026 10:29:10 GMT  
		Size: 28.0 MB (28001401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d35d574214c3ef71e8662bd82d21d1ae76c9b363356faeaba4709141c8ebc09e`  
		Last Modified: Tue, 08 Dec 2026 21:56:44 GMT  
		Size: 1.8 KB (1789 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:27b00fb57bb87c1ce03175dc17f2b7c7a1224d59c73d96e75b2b6dfcc4e91d55`  
		Last Modified: Tue, 08 Dec 2026 21:56:44 GMT  
		Size: 1.4 MB (1422281 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:447a609b18f9d8a71bb09b38c0fc16974ed50edc8a2f2e85e4683ed794907dc3`  
		Last Modified: Tue, 08 Dec 2026 21:56:44 GMT  
		Size: 851.3 KB (851281 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9830e436a9faada5f72a4942663741a6ed6f7c5e0b72c719b2a9ccf5899e89ff`  
		Last Modified: Tue, 08 Dec 2026 21:56:44 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b787fcf56af46ceed58eeec4583bc7fd3d0be1e984abcd3a2d5e1be1123cf3b2`  
		Last Modified: Tue, 08 Dec 2026 21:56:45 GMT  
		Size: 264.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e0d2628f603a6dbb882189233e7af1b32b3ad5b6f503e524c37f66fcba10a228`  
		Last Modified: Tue, 08 Dec 2026 21:56:50 GMT  
		Size: 257.4 MB (257422243 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:907608fdc660d03f90c5eed0f0fe6af497dc181978b1ea176ed234fb7de3c56a`  
		Last Modified: Tue, 08 Dec 2026 21:56:45 GMT  
		Size: 5.0 KB (5002 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mongo:7-jammy` - unknown; unknown

```console
$ docker pull mongo@sha256:0e5e195fe41727b5236162366f08adaca0db97c1ff952212b7f372cb4ca69445
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.2 MB (3224383 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:55d1baae1b16f27c810d3e599d622a1809c56ff23d7199a6af400f27ed871a30`

```dockerfile
```

-	Layers:
	-	`sha256:eb0ed82fa2364c3939563e76bcad6f60dc16abdf66480cbd89a75555a69cf69b`  
		Last Modified: Tue, 08 Dec 2026 21:56:44 GMT  
		Size: 3.2 MB (3196294 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:104754be86ed157c3056cb23fdd808ffdade3f8b0bb011ce1508acf381fee090`  
		Last Modified: Tue, 08 Dec 2026 21:56:44 GMT  
		Size: 28.1 KB (28089 bytes)  
		MIME: application/vnd.in-toto+json
