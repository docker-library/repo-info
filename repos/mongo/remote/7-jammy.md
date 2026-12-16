## `mongo:7-jammy`

```console
$ docker pull mongo@sha256:6906055e7ba07510fd90079afd6e7e77b353e8dc0b8a5d13954a9eae1a71a8b9
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `mongo:7-jammy` - linux; amd64

```console
$ docker pull mongo@sha256:df2d794e8d384c989c1fd36731001942aee0169d3444023743ff569c1fe2d38e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **301.4 MB (301400573 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:732ab660a08d9097f8b2c789b155a52a8bd1b430ba3c1ccba758005c2b6bb3cd`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mongod"]`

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
# Wed, 16 Dec 2026 02:45:25 GMT
RUN set -eux; 	groupadd --gid 999 --system mongodb; 	useradd --uid 999 --system --gid mongodb --home-dir /data/db mongodb; 	mkdir -p /data/db /data/configdb; 	chown -R mongodb:mongodb /data/db /data/configdb # buildkit
# Wed, 16 Dec 2026 02:45:32 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		jq 		numactl 		procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:45:44 GMT
ENV GOSU_VERSION=1.19
# Wed, 16 Dec 2026 02:45:44 GMT
ENV JSYAML_VERSION=3.13.1
# Wed, 16 Dec 2026 02:45:44 GMT
ENV JSYAML_CHECKSUM=662e32319bdd378e91f67578e56a34954b0a2e33aca11d70ab9f4826af24b941
# Wed, 16 Dec 2026 02:45:44 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		gnupg 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		mkdir -p /opt/js-yaml/; 	wget -O /opt/js-yaml/js-yaml.tgz https://registry.npmjs.org/js-yaml/-/js-yaml-${JSYAML_VERSION}.tgz; 	echo "$JSYAML_CHECKSUM */opt/js-yaml/js-yaml.tgz" | sha256sum -c -; 	tar -xz --strip-components=1 -f /opt/js-yaml/js-yaml.tgz -C /opt/js-yaml package/dist/js-yaml.js package/package.json; 	rm /opt/js-yaml/js-yaml.tgz; 	ln -s /opt/js-yaml/dist/js-yaml.js /js-yaml.js; 		export GNUPGHOME="$(mktemp -d)"; 	wget -O KEYS 'https://pgp.mongodb.com/server-7.0.asc'; 	gpg --batch --import KEYS; 	mkdir -p /etc/apt/keyrings; 	gpg --batch --export --armor 'E58830201F7DD82CD808AA84160D26BB1785BA38' > /etc/apt/keyrings/mongodb.asc; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" KEYS; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 16 Dec 2026 02:45:44 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 02:45:44 GMT
ARG MONGO_PACKAGE=mongodb-org
# Wed, 16 Dec 2026 02:45:44 GMT
ARG MONGO_REPO=repo.mongodb.org
# Wed, 16 Dec 2026 02:45:44 GMT
ENV MONGO_PACKAGE=mongodb-org MONGO_REPO=repo.mongodb.org
# Wed, 16 Dec 2026 02:45:44 GMT
ENV MONGO_MAJOR=7.0
# Wed, 16 Dec 2026 02:45:44 GMT
# ARGS: MONGO_PACKAGE=mongodb-org MONGO_REPO=repo.mongodb.org
RUN echo "deb [ signed-by=/etc/apt/keyrings/mongodb.asc ] http://$MONGO_REPO/apt/ubuntu jammy/$MONGO_PACKAGE/$MONGO_MAJOR multiverse" | tee "/etc/apt/sources.list.d/$MONGO_PACKAGE.list" # buildkit
# Wed, 16 Dec 2026 02:45:44 GMT
ENV MONGO_VERSION=7.0.50
# Wed, 16 Dec 2026 02:46:05 GMT
# ARGS: MONGO_PACKAGE=mongodb-org MONGO_REPO=repo.mongodb.org
RUN set -x 	&& export DEBIAN_FRONTEND=noninteractive 	&& apt-get update 	&& apt-get install -y 		${MONGO_PACKAGE}=$MONGO_VERSION 		${MONGO_PACKAGE}-server=$MONGO_VERSION 		${MONGO_PACKAGE}-shell=$MONGO_VERSION 		${MONGO_PACKAGE}-mongos=$MONGO_VERSION 		${MONGO_PACKAGE}-tools=$MONGO_VERSION 		${MONGO_PACKAGE}-database=$MONGO_VERSION 		${MONGO_PACKAGE}-database-tools-extra=$MONGO_VERSION 	&& rm -rf /var/lib/apt/lists/* 	&& rm -rf /var/lib/mongodb 	&& mv /etc/mongod.conf /etc/mongod.conf.orig # buildkit
# Wed, 16 Dec 2026 02:46:05 GMT
VOLUME [/data/db /data/configdb]
# Wed, 16 Dec 2026 02:46:05 GMT
ENV HOME=/data/db
# Wed, 16 Dec 2026 02:46:05 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 02:46:05 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:46:05 GMT
EXPOSE map[27017/tcp:{}]
# Wed, 16 Dec 2026 02:46:05 GMT
CMD ["mongod"]
```

-	Layers:
	-	`sha256:c9d5474fbbdf42c1b4618ae53b4ed8653f0d60cf1e3bc0f062290a0c717df00a`  
		Last Modified: Mon, 14 Dec 2026 21:35:32 GMT  
		Size: 29.9 MB (29877208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:39d8f7ad1352eb469630b6e582827726ee63282cb79f27d19f9909a331098b8d`  
		Last Modified: Wed, 16 Dec 2026 02:47:03 GMT  
		Size: 1.8 KB (1780 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f6d1076b5255cd4c01b805842355653a9b3964ae37d40f42f424df0e5bb4edb2`  
		Last Modified: Wed, 16 Dec 2026 02:47:03 GMT  
		Size: 1.5 MB (1454789 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:122555ce1feac4388dbdf9d6fce21f4ecd0d11814a41b0558a99711dfbdf9ab6`  
		Last Modified: Wed, 16 Dec 2026 02:47:03 GMT  
		Size: 898.9 KB (898881 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f4633325befe585c9fe0c8bcfc980e18431c296b2ce539a161a2dc1c4d4668ee`  
		Last Modified: Wed, 16 Dec 2026 02:47:03 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d073189f08dc6e5a6465443b7ccee254fa046ba4d20c0ac11f5084cd43516830`  
		Last Modified: Wed, 16 Dec 2026 02:47:04 GMT  
		Size: 261.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d738b2b81e3f195c6205762893a9cc9a75987aa55bad0484f3d5c8ed1bf37991`  
		Last Modified: Wed, 16 Dec 2026 02:47:09 GMT  
		Size: 269.2 MB (269162540 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:97cc3d80e1d91e512ffa7e0c1797fa3718b95268964c8471283e0b203f437bf6`  
		Last Modified: Wed, 16 Dec 2026 02:47:04 GMT  
		Size: 5.0 KB (4998 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mongo:7-jammy` - unknown; unknown

```console
$ docker pull mongo@sha256:6e24ba02d5a6deef501a21593be21eba4336f0966a2d839533314ea0a8b04c09
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.5 MB (3536598 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2688a442bbcd86798e7f2f356a8d33ce2a74ac8a7ca404f6f8835db5633b8266`

```dockerfile
```

-	Layers:
	-	`sha256:8a5515a893ff2760089f33a45e90d8903119b7faaa74b717b92267750bc19e69`  
		Last Modified: Wed, 16 Dec 2026 02:47:03 GMT  
		Size: 3.5 MB (3508712 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7474b8cfa92fdf1a0605b2d81827e6684fed8229beebc537550a93ab19563ffb`  
		Last Modified: Wed, 16 Dec 2026 02:47:03 GMT  
		Size: 27.9 KB (27886 bytes)  
		MIME: application/vnd.in-toto+json

### `mongo:7-jammy` - linux; arm64 variant v8

```console
$ docker pull mongo@sha256:9287aa2b0f1632ee6754ae2e96e477c89137a58ac6d3a45255f35e4b11946936
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **287.7 MB (287660584 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b5d18c6fcded811c1879d09fd6d0b037d344627d48a96afedc8bbff26cd8ede1`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["mongod"]`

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
# Wed, 16 Dec 2026 02:46:50 GMT
RUN set -eux; 	groupadd --gid 999 --system mongodb; 	useradd --uid 999 --system --gid mongodb --home-dir /data/db mongodb; 	mkdir -p /data/db /data/configdb; 	chown -R mongodb:mongodb /data/db /data/configdb # buildkit
# Wed, 16 Dec 2026 02:46:58 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		jq 		numactl 		procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:47:10 GMT
ENV GOSU_VERSION=1.19
# Wed, 16 Dec 2026 02:47:10 GMT
ENV JSYAML_VERSION=3.13.1
# Wed, 16 Dec 2026 02:47:10 GMT
ENV JSYAML_CHECKSUM=662e32319bdd378e91f67578e56a34954b0a2e33aca11d70ab9f4826af24b941
# Wed, 16 Dec 2026 02:47:10 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		gnupg 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		mkdir -p /opt/js-yaml/; 	wget -O /opt/js-yaml/js-yaml.tgz https://registry.npmjs.org/js-yaml/-/js-yaml-${JSYAML_VERSION}.tgz; 	echo "$JSYAML_CHECKSUM */opt/js-yaml/js-yaml.tgz" | sha256sum -c -; 	tar -xz --strip-components=1 -f /opt/js-yaml/js-yaml.tgz -C /opt/js-yaml package/dist/js-yaml.js package/package.json; 	rm /opt/js-yaml/js-yaml.tgz; 	ln -s /opt/js-yaml/dist/js-yaml.js /js-yaml.js; 		export GNUPGHOME="$(mktemp -d)"; 	wget -O KEYS 'https://pgp.mongodb.com/server-7.0.asc'; 	gpg --batch --import KEYS; 	mkdir -p /etc/apt/keyrings; 	gpg --batch --export --armor 'E58830201F7DD82CD808AA84160D26BB1785BA38' > /etc/apt/keyrings/mongodb.asc; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" KEYS; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 16 Dec 2026 02:47:10 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 02:47:10 GMT
ARG MONGO_PACKAGE=mongodb-org
# Wed, 16 Dec 2026 02:47:10 GMT
ARG MONGO_REPO=repo.mongodb.org
# Wed, 16 Dec 2026 02:47:10 GMT
ENV MONGO_PACKAGE=mongodb-org MONGO_REPO=repo.mongodb.org
# Wed, 16 Dec 2026 02:47:10 GMT
ENV MONGO_MAJOR=7.0
# Wed, 16 Dec 2026 02:47:10 GMT
# ARGS: MONGO_PACKAGE=mongodb-org MONGO_REPO=repo.mongodb.org
RUN echo "deb [ signed-by=/etc/apt/keyrings/mongodb.asc ] http://$MONGO_REPO/apt/ubuntu jammy/$MONGO_PACKAGE/$MONGO_MAJOR multiverse" | tee "/etc/apt/sources.list.d/$MONGO_PACKAGE.list" # buildkit
# Wed, 16 Dec 2026 02:47:10 GMT
ENV MONGO_VERSION=7.0.50
# Wed, 16 Dec 2026 02:47:30 GMT
# ARGS: MONGO_PACKAGE=mongodb-org MONGO_REPO=repo.mongodb.org
RUN set -x 	&& export DEBIAN_FRONTEND=noninteractive 	&& apt-get update 	&& apt-get install -y 		${MONGO_PACKAGE}=$MONGO_VERSION 		${MONGO_PACKAGE}-server=$MONGO_VERSION 		${MONGO_PACKAGE}-shell=$MONGO_VERSION 		${MONGO_PACKAGE}-mongos=$MONGO_VERSION 		${MONGO_PACKAGE}-tools=$MONGO_VERSION 		${MONGO_PACKAGE}-database=$MONGO_VERSION 		${MONGO_PACKAGE}-database-tools-extra=$MONGO_VERSION 	&& rm -rf /var/lib/apt/lists/* 	&& rm -rf /var/lib/mongodb 	&& mv /etc/mongod.conf /etc/mongod.conf.orig # buildkit
# Wed, 16 Dec 2026 02:47:30 GMT
VOLUME [/data/db /data/configdb]
# Wed, 16 Dec 2026 02:47:30 GMT
ENV HOME=/data/db
# Wed, 16 Dec 2026 02:47:30 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 02:47:30 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:47:30 GMT
EXPOSE map[27017/tcp:{}]
# Wed, 16 Dec 2026 02:47:30 GMT
CMD ["mongod"]
```

-	Layers:
	-	`sha256:1d0ec1f7c4a7b50234a6cedf102270d045d296c725dcb79cb445006d136a81a1`  
		Last Modified: Mon, 14 Dec 2026 21:35:39 GMT  
		Size: 27.8 MB (27810367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:69af81cabe822642abe691ab26757330f92ec3857a6590e428a1778b1f227490`  
		Last Modified: Wed, 16 Dec 2026 02:48:27 GMT  
		Size: 1.8 KB (1779 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d19a6d0792c3d62bbc159f8f09cdc28843e59b6604c084b060e511cc32b91b5b`  
		Last Modified: Wed, 16 Dec 2026 02:48:27 GMT  
		Size: 1.4 MB (1424173 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3d97168067714e7dd1a1297a86341c9f256d20643295b6b6259df9fe7fe25611`  
		Last Modified: Wed, 16 Dec 2026 02:48:27 GMT  
		Size: 851.2 KB (851188 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c37a91f445a97eb75f71795344936e5d23de853b34f9dd65ac237ee38ce560b7`  
		Last Modified: Wed, 16 Dec 2026 02:48:27 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d16681ab741a1087084a61ad0c84042196478617c21e26e6e5133d5f728a973c`  
		Last Modified: Wed, 16 Dec 2026 02:48:28 GMT  
		Size: 263.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f45b198fc3535f2595705bffd3d0d8ec62555c1dacb960e213b425b728ffdc62`  
		Last Modified: Wed, 16 Dec 2026 02:48:33 GMT  
		Size: 257.6 MB (257567697 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:028271d5c9dd0e91d64d15f7471756d652f5b7f351928b2ecb324e4657ac7e32`  
		Last Modified: Wed, 16 Dec 2026 02:48:28 GMT  
		Size: 5.0 KB (5001 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mongo:7-jammy` - unknown; unknown

```console
$ docker pull mongo@sha256:c45820ed6ba0e34ad6e33fc7a4590fff1c11ddf778cc94bb43b71d793eaf56f9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.5 MB (3537121 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:50d06f73698ecd70889f9496b0d4293d0f472988fb93542b492f7611df4459a5`

```dockerfile
```

-	Layers:
	-	`sha256:a82a7899471e8e6f016b6ee2eb363272567eaa674506fbf89c38b9627b1150ac`  
		Last Modified: Wed, 16 Dec 2026 02:48:27 GMT  
		Size: 3.5 MB (3509031 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2b24d11ff112b7f1815b7677f443885b0d8ff3ebebb4490af8f839536f271371`  
		Last Modified: Wed, 16 Dec 2026 02:48:27 GMT  
		Size: 28.1 KB (28090 bytes)  
		MIME: application/vnd.in-toto+json
