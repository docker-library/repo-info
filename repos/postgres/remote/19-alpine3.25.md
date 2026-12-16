## `postgres:19-alpine3.25`

```console
$ docker pull postgres@sha256:13bce259ad07db8cc889c7b393bcaef807dd1a3d0d858dfcbbd22d42ac12f357
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 16
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v6
	-	unknown; unknown
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown
	-	linux; riscv64
	-	unknown; unknown
	-	linux; s390x
	-	unknown; unknown

### `postgres:19-alpine3.25` - linux; amd64

```console
$ docker pull postgres@sha256:89b4108c50afe016d8515d3476fe68f73c8b2a316d445b08498e14e74451448e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **124.1 MB (124063196 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c1832a53d85e9b4852fd920e581d0401772481674401efa94d093e36bbe6f007`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["postgres"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:48 GMT
ADD alpine-minirootfs-3.25.1-x86_64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:48 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:22:00 GMT
RUN set -eux; 	addgroup -g 70 -S postgres; 	adduser -u 70 -S -D -G postgres -H -h /var/lib/postgresql -s /bin/sh postgres; 		install --verbose --directory --owner postgres --group postgres --mode 1777 /var/lib/postgresql; 		install --verbose --directory --owner postgres --group postgres --mode 3777 /run/postgresql # buildkit
# Wed, 16 Dec 2026 02:22:03 GMT
ENV GOSU_VERSION=1.20
# Wed, 16 Dec 2026 02:22:03 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 16 Dec 2026 02:22:03 GMT
ENV LANG=en_US.utf8
# Wed, 16 Dec 2026 02:22:03 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 02:22:03 GMT
ENV PG_MAJOR=19
# Wed, 16 Dec 2026 02:22:03 GMT
ENV PG_VERSION=19.0
# Wed, 16 Dec 2026 02:22:03 GMT
ENV PG_SHA256=a89fd70efbad6a08c7dbed8d4872e3af30170d9e5ca9dc7906523be95b4e692d
# Wed, 16 Dec 2026 02:22:03 GMT
ENV DOCKER_PG_LLVM_DEPS=llvm22-dev 		clang22
# Wed, 16 Dec 2026 02:24:23 GMT
RUN set -eux; 		wget -O postgresql.tar.bz2 "https://ftp.postgresql.org/pub/source/v$PG_VERSION/postgresql-$PG_VERSION.tar.bz2"; 	echo "$PG_SHA256 *postgresql.tar.bz2" | sha256sum -c -; 	mkdir -p /usr/src/postgresql; 	tar 		--extract 		--file postgresql.tar.bz2 		--directory /usr/src/postgresql 		--strip-components 1 	; 	rm postgresql.tar.bz2; 		apk add --no-cache --virtual .build-deps 		$DOCKER_PG_LLVM_DEPS 		bison 		coreutils 		dpkg-dev dpkg 		flex 		g++ 		gcc 		krb5-dev 		libc-dev 		libedit-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		openldap-dev 		openssl-dev 		perl-dev 		perl-ipc-run 		perl-utils 		python3-dev 		tcl-dev 		util-linux-dev 		zlib-dev 		icu-dev 		lz4-dev 		zstd-dev 		curl-dev 		liburing-dev 	; 		cd /usr/src/postgresql; 	awk '$1 == "#define" && $2 == "DEFAULT_PGSOCKET_DIR" && $3 == "\"/tmp\"" { $3 = "\"/run/postgresql\""; print; next } { print }' src/include/pg_config_manual.h > src/include/pg_config_manual.h.new; 	grep '/run/postgresql' src/include/pg_config_manual.h.new; 	mv src/include/pg_config_manual.h.new src/include/pg_config_manual.h; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 		export LLVM_CONFIG="/usr/lib/llvm22/bin/llvm-config"; 	export CLANG=clang-22; 		./configure 		--enable-option-checking=fatal 		--build="$gnuArch" 		--enable-integer-datetimes 		--enable-tap-tests 		--disable-rpath 		--with-uuid=e2fs 		--with-pgport=5432 		--with-system-tzdata=/usr/share/zoneinfo 		--prefix=/usr/local 		--with-includes=/usr/local/include 		--with-libraries=/usr/local/lib 		--with-gssapi 		--with-icu 		--with-ldap 		--with-libcurl 		--with-liburing 		--with-libxml 		--with-libxslt 		--with-llvm 		--with-lz4 		--with-openssl 		--with-perl 		--with-python 		--with-tcl 		--with-zstd 	; 	make -j "$(nproc)" world-bin; 	make install-world-bin; 	make -C contrib install; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 			| grep -v -e perl -e python -e tcl 	)"; 	apk add --no-cache --virtual .postgresql-rundeps 		$runDeps 		bash 		tzdata 		zstd 		icu-data-full 		$([ "$(apk --print-arch)" != 'ppc64le' ] && echo 'nss_wrapper') 	; 	apk del --no-network .build-deps; 	cd /; 	rm -rf 		/usr/src/postgresql 		/usr/local/share/doc 		/usr/local/share/man 	; 		postgres --version # buildkit
# Wed, 16 Dec 2026 02:24:23 GMT
RUN set -eux; 	cp -v /usr/local/share/postgresql/postgresql.conf.sample /usr/local/share/postgresql/postgresql.conf.sample.orig; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/local/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/local/share/postgresql/postgresql.conf.sample # buildkit
# Wed, 16 Dec 2026 02:24:23 GMT
ENV PGDATA=/var/lib/postgresql/19/docker
# Wed, 16 Dec 2026 02:24:23 GMT
VOLUME [/var/lib/postgresql]
# Wed, 16 Dec 2026 02:24:23 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 02:24:23 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Wed, 16 Dec 2026 02:24:23 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:24:23 GMT
STOPSIGNAL SIGINT
# Wed, 16 Dec 2026 02:24:23 GMT
EXPOSE map[5432/tcp:{}]
# Wed, 16 Dec 2026 02:24:23 GMT
CMD ["postgres"]
```

-	Layers:
	-	`sha256:da0a1c98e295b19bf90c5840431e659b00b7b814a34fb0f154b38040131cf2a1`  
		Last Modified: Wed, 16 Dec 2026 01:13:55 GMT  
		Size: 3.9 MB (3873817 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6ef3612c12c9e5a9f7aa8faf0700d383260a290d3d086ae4a7ca868531235261`  
		Last Modified: Wed, 16 Dec 2026 02:24:39 GMT  
		Size: 1000.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:772197f6e2ad8d83cab47349db28a80144b16e8d9e8154eb3aa48630e32f239e`  
		Last Modified: Wed, 16 Dec 2026 02:24:39 GMT  
		Size: 901.1 KB (901079 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1576f219ee8180e0118a8c617e139f335c81031060cd521228169aae7cb5124c`  
		Last Modified: Wed, 16 Dec 2026 02:24:39 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f137481e71a2d61ab67a3bddba6b35204e69605e43eda7563ce926d2ad8c5254`  
		Last Modified: Wed, 16 Dec 2026 02:24:42 GMT  
		Size: 119.3 MB (119259629 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4058153c2a5f195dd6763db9f1a12aed7f906aef2f39ab821ff0cacbe126280e`  
		Last Modified: Wed, 16 Dec 2026 02:24:40 GMT  
		Size: 21.2 KB (21195 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2c83b54726964d7a223107a0fba2bbb31cbd39af294f3a0ebb6a489f58adab8a`  
		Last Modified: Wed, 16 Dec 2026 02:24:40 GMT  
		Size: 6.2 KB (6175 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:716123df6f5b806565fff79cd5a1e856195498bc45c987df5b49ac5c3945b4e0`  
		Last Modified: Wed, 16 Dec 2026 02:24:40 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:19-alpine3.25` - unknown; unknown

```console
$ docker pull postgres@sha256:158f4dbbc47e6c778790e4e22b63ee6fbee23497f4459a1cfc81968bb0d5c32c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **679.0 KB (678977 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:be50263207ed6e868897a5ba990b59c8feb492206b4ab252648c25d5cc68f87c`

```dockerfile
```

-	Layers:
	-	`sha256:c80b718ff9e7a79afd27ee02ad5c2bb80a7e29d4034f61b62b7c60475bd28d29`  
		Last Modified: Wed, 16 Dec 2026 02:24:39 GMT  
		Size: 639.6 KB (639635 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:32007a25d4c2a92e1c653eca039a004e62623d2dc35756981e6b7cb9f0905c03`  
		Last Modified: Wed, 16 Dec 2026 02:24:39 GMT  
		Size: 39.3 KB (39342 bytes)  
		MIME: application/vnd.in-toto+json

### `postgres:19-alpine3.25` - linux; arm variant v6

```console
$ docker pull postgres@sha256:e2b427b1d65822992bece2dc279cf1c9600c093cb3f61a5d8c08a522d2c1e825
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **120.2 MB (120204538 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a3e1df513c151b4659696bd6ff6c23ca3d00947c348ff363898ac3977b064ed6`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["postgres"]`

```dockerfile
# Wed, 16 Dec 2026 01:15:08 GMT
ADD alpine-minirootfs-3.25.1-armhf.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:15:08 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:33:51 GMT
RUN set -eux; 	addgroup -g 70 -S postgres; 	adduser -u 70 -S -D -G postgres -H -h /var/lib/postgresql -s /bin/sh postgres; 		install --verbose --directory --owner postgres --group postgres --mode 1777 /var/lib/postgresql; 		install --verbose --directory --owner postgres --group postgres --mode 3777 /run/postgresql # buildkit
# Wed, 16 Dec 2026 02:33:56 GMT
ENV GOSU_VERSION=1.20
# Wed, 16 Dec 2026 02:33:56 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 16 Dec 2026 02:33:56 GMT
ENV LANG=en_US.utf8
# Wed, 16 Dec 2026 02:33:56 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 02:33:56 GMT
ENV PG_MAJOR=19
# Wed, 16 Dec 2026 02:33:56 GMT
ENV PG_VERSION=19.0
# Wed, 16 Dec 2026 02:33:56 GMT
ENV PG_SHA256=a89fd70efbad6a08c7dbed8d4872e3af30170d9e5ca9dc7906523be95b4e692d
# Wed, 16 Dec 2026 02:33:56 GMT
ENV DOCKER_PG_LLVM_DEPS=llvm22-dev 		clang22
# Wed, 16 Dec 2026 02:36:50 GMT
RUN set -eux; 		wget -O postgresql.tar.bz2 "https://ftp.postgresql.org/pub/source/v$PG_VERSION/postgresql-$PG_VERSION.tar.bz2"; 	echo "$PG_SHA256 *postgresql.tar.bz2" | sha256sum -c -; 	mkdir -p /usr/src/postgresql; 	tar 		--extract 		--file postgresql.tar.bz2 		--directory /usr/src/postgresql 		--strip-components 1 	; 	rm postgresql.tar.bz2; 		apk add --no-cache --virtual .build-deps 		$DOCKER_PG_LLVM_DEPS 		bison 		coreutils 		dpkg-dev dpkg 		flex 		g++ 		gcc 		krb5-dev 		libc-dev 		libedit-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		openldap-dev 		openssl-dev 		perl-dev 		perl-ipc-run 		perl-utils 		python3-dev 		tcl-dev 		util-linux-dev 		zlib-dev 		icu-dev 		lz4-dev 		zstd-dev 		curl-dev 		liburing-dev 	; 		cd /usr/src/postgresql; 	awk '$1 == "#define" && $2 == "DEFAULT_PGSOCKET_DIR" && $3 == "\"/tmp\"" { $3 = "\"/run/postgresql\""; print; next } { print }' src/include/pg_config_manual.h > src/include/pg_config_manual.h.new; 	grep '/run/postgresql' src/include/pg_config_manual.h.new; 	mv src/include/pg_config_manual.h.new src/include/pg_config_manual.h; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 		export LLVM_CONFIG="/usr/lib/llvm22/bin/llvm-config"; 	export CLANG=clang-22; 		./configure 		--enable-option-checking=fatal 		--build="$gnuArch" 		--enable-integer-datetimes 		--enable-tap-tests 		--disable-rpath 		--with-uuid=e2fs 		--with-pgport=5432 		--with-system-tzdata=/usr/share/zoneinfo 		--prefix=/usr/local 		--with-includes=/usr/local/include 		--with-libraries=/usr/local/lib 		--with-gssapi 		--with-icu 		--with-ldap 		--with-libcurl 		--with-liburing 		--with-libxml 		--with-libxslt 		--with-llvm 		--with-lz4 		--with-openssl 		--with-perl 		--with-python 		--with-tcl 		--with-zstd 	; 	make -j "$(nproc)" world-bin; 	make install-world-bin; 	make -C contrib install; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 			| grep -v -e perl -e python -e tcl 	)"; 	apk add --no-cache --virtual .postgresql-rundeps 		$runDeps 		bash 		tzdata 		zstd 		icu-data-full 		$([ "$(apk --print-arch)" != 'ppc64le' ] && echo 'nss_wrapper') 	; 	apk del --no-network .build-deps; 	cd /; 	rm -rf 		/usr/src/postgresql 		/usr/local/share/doc 		/usr/local/share/man 	; 		postgres --version # buildkit
# Wed, 16 Dec 2026 02:36:50 GMT
RUN set -eux; 	cp -v /usr/local/share/postgresql/postgresql.conf.sample /usr/local/share/postgresql/postgresql.conf.sample.orig; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/local/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/local/share/postgresql/postgresql.conf.sample # buildkit
# Wed, 16 Dec 2026 02:36:50 GMT
ENV PGDATA=/var/lib/postgresql/19/docker
# Wed, 16 Dec 2026 02:36:50 GMT
VOLUME [/var/lib/postgresql]
# Wed, 16 Dec 2026 02:36:50 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 02:36:50 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Wed, 16 Dec 2026 02:36:50 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:36:50 GMT
STOPSIGNAL SIGINT
# Wed, 16 Dec 2026 02:36:50 GMT
EXPOSE map[5432/tcp:{}]
# Wed, 16 Dec 2026 02:36:50 GMT
CMD ["postgres"]
```

-	Layers:
	-	`sha256:c01322409eab2e036e8646c236c2b9a2f9ab5dd6882d3c5a42b5ba01899ce7f0`  
		Last Modified: Wed, 16 Dec 2026 01:15:12 GMT  
		Size: 3.6 MB (3579435 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0cdf257caaeb3108dc725c576f07e5ddaaeb099e3f262e18c6cea5b3f987a187`  
		Last Modified: Wed, 16 Dec 2026 02:37:03 GMT  
		Size: 1.0 KB (1003 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a1978565100c316af4c2dc304350d4976a64d4ac2b245c0a8a864e5451ee3831`  
		Last Modified: Wed, 16 Dec 2026 02:37:04 GMT  
		Size: 865.4 KB (865395 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0ffa6d7787f7f4326cf6f3272b2ba26b14b5e64ed9c6f2de5ba393df3fdac477`  
		Last Modified: Wed, 16 Dec 2026 02:37:04 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:51d5213d0fac96b79faa7d7903e14a577123a34bd50b6e23de0ac0de0fda9de5`  
		Last Modified: Wed, 16 Dec 2026 02:37:06 GMT  
		Size: 115.7 MB (115731034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2270e605ce56e882e9faa1241fed885846a426bc09630fee8482ca70cbb88851`  
		Last Modified: Wed, 16 Dec 2026 02:37:05 GMT  
		Size: 21.2 KB (21194 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:056de849d86910411b3a51ad4204a87d5790c67ab79b02b08694b9d0a13763e5`  
		Last Modified: Wed, 16 Dec 2026 02:37:05 GMT  
		Size: 6.2 KB (6176 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b77503053d4f4806d4b89d09f0f7d566a3222c21f301116ebc9bfef117a156bd`  
		Last Modified: Wed, 16 Dec 2026 02:37:05 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:19-alpine3.25` - unknown; unknown

```console
$ docker pull postgres@sha256:51671ccb7db6ae098e5592be0408cd67b53b36bd74de273a9c9124ea1137d093
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **39.3 KB (39287 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f87244404926b0d6f694f8f6dbf3ca74082314fd641baf6f68b6b69e1a838d37`

```dockerfile
```

-	Layers:
	-	`sha256:f2e69873687477bbf508082e502a7a3ad38a558ec2c74602fccc32cf71672516`  
		Last Modified: Wed, 16 Dec 2026 02:37:04 GMT  
		Size: 39.3 KB (39287 bytes)  
		MIME: application/vnd.in-toto+json

### `postgres:19-alpine3.25` - linux; arm variant v7

```console
$ docker pull postgres@sha256:9ef789e8d18a510ec679ff8f0e492ff5c34e17f7a00186474298a329e34f706e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **113.5 MB (113472041 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1464d0f4f793ba525afa04141458b84ab7e8b336dcfcfbe14251f52517107dc1`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["postgres"]`

```dockerfile
# Fri, 04 Dec 2026 01:22:24 GMT
ADD alpine-minirootfs-3.25.0-armv7.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:22:24 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 01:45:39 GMT
RUN set -eux; 	addgroup -g 70 -S postgres; 	adduser -u 70 -S -D -G postgres -H -h /var/lib/postgresql -s /bin/sh postgres; 		install --verbose --directory --owner postgres --group postgres --mode 1777 /var/lib/postgresql; 		install --verbose --directory --owner postgres --group postgres --mode 3777 /run/postgresql # buildkit
# Tue, 08 Dec 2026 01:45:42 GMT
ENV GOSU_VERSION=1.20
# Tue, 08 Dec 2026 01:45:42 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 01:45:42 GMT
ENV LANG=en_US.utf8
# Tue, 08 Dec 2026 01:45:42 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Tue, 08 Dec 2026 01:45:42 GMT
ENV PG_MAJOR=19
# Tue, 08 Dec 2026 01:45:42 GMT
ENV PG_VERSION=19.0
# Tue, 08 Dec 2026 01:45:42 GMT
ENV PG_SHA256=a89fd70efbad6a08c7dbed8d4872e3af30170d9e5ca9dc7906523be95b4e692d
# Tue, 08 Dec 2026 01:45:42 GMT
ENV DOCKER_PG_LLVM_DEPS=llvm22-dev 		clang22
# Tue, 08 Dec 2026 01:48:43 GMT
RUN set -eux; 		wget -O postgresql.tar.bz2 "https://ftp.postgresql.org/pub/source/v$PG_VERSION/postgresql-$PG_VERSION.tar.bz2"; 	echo "$PG_SHA256 *postgresql.tar.bz2" | sha256sum -c -; 	mkdir -p /usr/src/postgresql; 	tar 		--extract 		--file postgresql.tar.bz2 		--directory /usr/src/postgresql 		--strip-components 1 	; 	rm postgresql.tar.bz2; 		apk add --no-cache --virtual .build-deps 		$DOCKER_PG_LLVM_DEPS 		bison 		coreutils 		dpkg-dev dpkg 		flex 		g++ 		gcc 		krb5-dev 		libc-dev 		libedit-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		openldap-dev 		openssl-dev 		perl-dev 		perl-ipc-run 		perl-utils 		python3-dev 		tcl-dev 		util-linux-dev 		zlib-dev 		icu-dev 		lz4-dev 		zstd-dev 		curl-dev 		liburing-dev 	; 		cd /usr/src/postgresql; 	awk '$1 == "#define" && $2 == "DEFAULT_PGSOCKET_DIR" && $3 == "\"/tmp\"" { $3 = "\"/run/postgresql\""; print; next } { print }' src/include/pg_config_manual.h > src/include/pg_config_manual.h.new; 	grep '/run/postgresql' src/include/pg_config_manual.h.new; 	mv src/include/pg_config_manual.h.new src/include/pg_config_manual.h; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 		export LLVM_CONFIG="/usr/lib/llvm22/bin/llvm-config"; 	export CLANG=clang-22; 		./configure 		--enable-option-checking=fatal 		--build="$gnuArch" 		--enable-integer-datetimes 		--enable-tap-tests 		--disable-rpath 		--with-uuid=e2fs 		--with-pgport=5432 		--with-system-tzdata=/usr/share/zoneinfo 		--prefix=/usr/local 		--with-includes=/usr/local/include 		--with-libraries=/usr/local/lib 		--with-gssapi 		--with-icu 		--with-ldap 		--with-libcurl 		--with-liburing 		--with-libxml 		--with-libxslt 		--with-llvm 		--with-lz4 		--with-openssl 		--with-perl 		--with-python 		--with-tcl 		--with-zstd 	; 	make -j "$(nproc)" world-bin; 	make install-world-bin; 	make -C contrib install; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 			| grep -v -e perl -e python -e tcl 	)"; 	apk add --no-cache --virtual .postgresql-rundeps 		$runDeps 		bash 		tzdata 		zstd 		icu-data-full 		$([ "$(apk --print-arch)" != 'ppc64le' ] && echo 'nss_wrapper') 	; 	apk del --no-network .build-deps; 	cd /; 	rm -rf 		/usr/src/postgresql 		/usr/local/share/doc 		/usr/local/share/man 	; 		postgres --version # buildkit
# Tue, 08 Dec 2026 01:48:43 GMT
RUN set -eux; 	cp -v /usr/local/share/postgresql/postgresql.conf.sample /usr/local/share/postgresql/postgresql.conf.sample.orig; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/local/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/local/share/postgresql/postgresql.conf.sample # buildkit
# Tue, 08 Dec 2026 01:48:43 GMT
ENV PGDATA=/var/lib/postgresql/19/docker
# Tue, 08 Dec 2026 01:48:43 GMT
VOLUME [/var/lib/postgresql]
# Tue, 08 Dec 2026 01:48:43 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 01:48:43 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Tue, 08 Dec 2026 01:48:43 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 01:48:43 GMT
STOPSIGNAL SIGINT
# Tue, 08 Dec 2026 01:48:43 GMT
EXPOSE map[5432/tcp:{}]
# Tue, 08 Dec 2026 01:48:43 GMT
CMD ["postgres"]
```

-	Layers:
	-	`sha256:b03a6a637b37a567a0d97c6b3fed751c70b3c6dc182c96db1d99698bafa93463`  
		Last Modified: Fri, 04 Dec 2026 01:22:30 GMT  
		Size: 3.3 MB (3285517 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0042f8c24de9af5af5b1c8dbd8059580257ab41a2dcb873dc0c63f7b3a2f9a78`  
		Last Modified: Tue, 08 Dec 2026 01:48:57 GMT  
		Size: 1.0 KB (1002 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f52df18af73318206c76d29cfc646561cb121dd84dd5c0a3ebbc2c0d969cd44a`  
		Last Modified: Tue, 08 Dec 2026 01:48:57 GMT  
		Size: 865.4 KB (865383 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b4642215d41b2a635cdbf2ead8e4512965064737219a614e9e18dbe537107393`  
		Last Modified: Tue, 08 Dec 2026 01:48:57 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dfdc58bd3424548e862b8df2a76a704bfbf039e3e53b2d00b50b4d76e728ff23`  
		Last Modified: Tue, 08 Dec 2026 01:48:59 GMT  
		Size: 109.3 MB (109292541 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6311c48eb3104bacaf396cbda5e17f9f819a07e5fc2c8fbc880e648520f4efb7`  
		Last Modified: Tue, 08 Dec 2026 01:48:58 GMT  
		Size: 21.2 KB (21195 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:187b5a74b22faad0ba6747e04bf48513e1fe0a13646b54e7d5d6c44c51be1eec`  
		Last Modified: Tue, 08 Dec 2026 01:48:58 GMT  
		Size: 6.1 KB (6104 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d6f796f5df4ab6c131647ae0d544dd523857345507596bbed5db29710167c552`  
		Last Modified: Tue, 08 Dec 2026 01:48:58 GMT  
		Size: 183.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:19-alpine3.25` - unknown; unknown

```console
$ docker pull postgres@sha256:d345511dd78bd2bf9b6017ee7b73c5d5382faa2e109af1fea580c298a1518519
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **657.0 KB (656992 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3002f060868986f4d8f8072fc6d11ad5175c9a73bdd65655b893880591de29ce`

```dockerfile
```

-	Layers:
	-	`sha256:697d6a37d60bbf81acaf506ee0dffbc5dfdcccd14262981b7c4fe006c869d44f`  
		Last Modified: Tue, 08 Dec 2026 01:48:57 GMT  
		Size: 617.5 KB (617489 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ce797c682539ac00744df0b60b269927ffd9e7b6012fa937b06822dc4deb59ec`  
		Last Modified: Tue, 08 Dec 2026 01:48:57 GMT  
		Size: 39.5 KB (39503 bytes)  
		MIME: application/vnd.in-toto+json

### `postgres:19-alpine3.25` - linux; arm64 variant v8

```console
$ docker pull postgres@sha256:0a6a3fe9e27c605e85f49b658b856f706475584e952a82c9bed449220966b537
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **121.8 MB (121763253 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c726edfe76fa67b7a1dc3f8c1c75d80e6e9c6b2fe8e3cad7ce947072a5fea57c`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["postgres"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:42 GMT
ADD alpine-minirootfs-3.25.1-aarch64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:42 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:22:10 GMT
RUN set -eux; 	addgroup -g 70 -S postgres; 	adduser -u 70 -S -D -G postgres -H -h /var/lib/postgresql -s /bin/sh postgres; 		install --verbose --directory --owner postgres --group postgres --mode 1777 /var/lib/postgresql; 		install --verbose --directory --owner postgres --group postgres --mode 3777 /run/postgresql # buildkit
# Wed, 16 Dec 2026 02:22:15 GMT
ENV GOSU_VERSION=1.20
# Wed, 16 Dec 2026 02:22:15 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 16 Dec 2026 02:22:15 GMT
ENV LANG=en_US.utf8
# Wed, 16 Dec 2026 02:22:15 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 02:22:15 GMT
ENV PG_MAJOR=19
# Wed, 16 Dec 2026 02:22:15 GMT
ENV PG_VERSION=19.0
# Wed, 16 Dec 2026 02:22:15 GMT
ENV PG_SHA256=a89fd70efbad6a08c7dbed8d4872e3af30170d9e5ca9dc7906523be95b4e692d
# Wed, 16 Dec 2026 02:22:15 GMT
ENV DOCKER_PG_LLVM_DEPS=llvm22-dev 		clang22
# Wed, 16 Dec 2026 02:24:42 GMT
RUN set -eux; 		wget -O postgresql.tar.bz2 "https://ftp.postgresql.org/pub/source/v$PG_VERSION/postgresql-$PG_VERSION.tar.bz2"; 	echo "$PG_SHA256 *postgresql.tar.bz2" | sha256sum -c -; 	mkdir -p /usr/src/postgresql; 	tar 		--extract 		--file postgresql.tar.bz2 		--directory /usr/src/postgresql 		--strip-components 1 	; 	rm postgresql.tar.bz2; 		apk add --no-cache --virtual .build-deps 		$DOCKER_PG_LLVM_DEPS 		bison 		coreutils 		dpkg-dev dpkg 		flex 		g++ 		gcc 		krb5-dev 		libc-dev 		libedit-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		openldap-dev 		openssl-dev 		perl-dev 		perl-ipc-run 		perl-utils 		python3-dev 		tcl-dev 		util-linux-dev 		zlib-dev 		icu-dev 		lz4-dev 		zstd-dev 		curl-dev 		liburing-dev 	; 		cd /usr/src/postgresql; 	awk '$1 == "#define" && $2 == "DEFAULT_PGSOCKET_DIR" && $3 == "\"/tmp\"" { $3 = "\"/run/postgresql\""; print; next } { print }' src/include/pg_config_manual.h > src/include/pg_config_manual.h.new; 	grep '/run/postgresql' src/include/pg_config_manual.h.new; 	mv src/include/pg_config_manual.h.new src/include/pg_config_manual.h; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 		export LLVM_CONFIG="/usr/lib/llvm22/bin/llvm-config"; 	export CLANG=clang-22; 		./configure 		--enable-option-checking=fatal 		--build="$gnuArch" 		--enable-integer-datetimes 		--enable-tap-tests 		--disable-rpath 		--with-uuid=e2fs 		--with-pgport=5432 		--with-system-tzdata=/usr/share/zoneinfo 		--prefix=/usr/local 		--with-includes=/usr/local/include 		--with-libraries=/usr/local/lib 		--with-gssapi 		--with-icu 		--with-ldap 		--with-libcurl 		--with-liburing 		--with-libxml 		--with-libxslt 		--with-llvm 		--with-lz4 		--with-openssl 		--with-perl 		--with-python 		--with-tcl 		--with-zstd 	; 	make -j "$(nproc)" world-bin; 	make install-world-bin; 	make -C contrib install; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 			| grep -v -e perl -e python -e tcl 	)"; 	apk add --no-cache --virtual .postgresql-rundeps 		$runDeps 		bash 		tzdata 		zstd 		icu-data-full 		$([ "$(apk --print-arch)" != 'ppc64le' ] && echo 'nss_wrapper') 	; 	apk del --no-network .build-deps; 	cd /; 	rm -rf 		/usr/src/postgresql 		/usr/local/share/doc 		/usr/local/share/man 	; 		postgres --version # buildkit
# Wed, 16 Dec 2026 02:24:42 GMT
RUN set -eux; 	cp -v /usr/local/share/postgresql/postgresql.conf.sample /usr/local/share/postgresql/postgresql.conf.sample.orig; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/local/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/local/share/postgresql/postgresql.conf.sample # buildkit
# Wed, 16 Dec 2026 02:24:42 GMT
ENV PGDATA=/var/lib/postgresql/19/docker
# Wed, 16 Dec 2026 02:24:42 GMT
VOLUME [/var/lib/postgresql]
# Wed, 16 Dec 2026 02:24:42 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 02:24:42 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Wed, 16 Dec 2026 02:24:42 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:24:42 GMT
STOPSIGNAL SIGINT
# Wed, 16 Dec 2026 02:24:42 GMT
EXPOSE map[5432/tcp:{}]
# Wed, 16 Dec 2026 02:24:42 GMT
CMD ["postgres"]
```

-	Layers:
	-	`sha256:a41bd753a09b7ed72d1914aefb9f61000832301f2027d58baee9489242c1d0cb`  
		Last Modified: Wed, 16 Dec 2026 01:13:48 GMT  
		Size: 4.2 MB (4209212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4a544b92d88598289a981916ac21a0b65eb2fe4ed05e699b5f8b51df8930c97d`  
		Last Modified: Wed, 16 Dec 2026 02:24:58 GMT  
		Size: 1.0 KB (1002 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f3471db91ff1522876dcf636b840dc717852ec40ef4994511c90dcfd7f712346`  
		Last Modified: Wed, 16 Dec 2026 02:24:58 GMT  
		Size: 852.8 KB (852793 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:19560348b076831d5a704ad419e4f224f91f9355820cf67de3732b22d733f83b`  
		Last Modified: Wed, 16 Dec 2026 02:24:58 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a93b9c410b724404fcfe8d2c6c2b6650ca62a838170ba4b5194b337e6b35e7f8`  
		Last Modified: Wed, 16 Dec 2026 02:25:01 GMT  
		Size: 116.7 MB (116672582 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:05cff71e56b85ab438bc85d3b6468d9527ee935e3ef459e79de220626f81e619`  
		Last Modified: Wed, 16 Dec 2026 02:24:59 GMT  
		Size: 21.2 KB (21193 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:441f4ad323c962f6b680f8ac5a4f548ff9fb7d6754aa5d86f149d8ead7f69477`  
		Last Modified: Wed, 16 Dec 2026 02:25:00 GMT  
		Size: 6.2 KB (6172 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8bd3fa555c70b847f150e948dbcaf9402cc7bd95ae2a2297f05a2d66b8b12f7f`  
		Last Modified: Wed, 16 Dec 2026 02:25:00 GMT  
		Size: 183.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:19-alpine3.25` - unknown; unknown

```console
$ docker pull postgres@sha256:50cf4d1f9d050c49fe54884daa9e72bac59b7cdcd0cdc0ff5ca482693aee2f77
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **678.7 KB (678668 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fffe1d79545c31e7354ea5c4ed8214bfec354806794ee4f804fe0dd43aaa4bab`

```dockerfile
```

-	Layers:
	-	`sha256:4c56b10685acf7aad6bf0969c9892ecda27e8764c97d54dda89fe1409df3ed12`  
		Last Modified: Wed, 16 Dec 2026 02:24:58 GMT  
		Size: 639.1 KB (639123 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c1dfcf8a9dd1c69895e08d0535e27102304a20ff6827e92c7770b8df7639517c`  
		Last Modified: Wed, 16 Dec 2026 02:24:58 GMT  
		Size: 39.5 KB (39545 bytes)  
		MIME: application/vnd.in-toto+json

### `postgres:19-alpine3.25` - linux; 386

```console
$ docker pull postgres@sha256:227fbe2b312ccb5f9f783d7c4258a77b405b6b5065703e583764c31843a7785b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **131.1 MB (131065355 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c29934caa2bef54a00789ddf95898a84eac176571d5937c3b08df05e85659049`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["postgres"]`

```dockerfile
# Wed, 16 Dec 2026 01:12:37 GMT
ADD alpine-minirootfs-3.25.1-x86.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:12:37 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 01:27:32 GMT
RUN set -eux; 	addgroup -g 70 -S postgres; 	adduser -u 70 -S -D -G postgres -H -h /var/lib/postgresql -s /bin/sh postgres; 		install --verbose --directory --owner postgres --group postgres --mode 1777 /var/lib/postgresql; 		install --verbose --directory --owner postgres --group postgres --mode 3777 /run/postgresql # buildkit
# Wed, 16 Dec 2026 01:27:36 GMT
ENV GOSU_VERSION=1.20
# Wed, 16 Dec 2026 01:27:36 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 16 Dec 2026 01:27:36 GMT
ENV LANG=en_US.utf8
# Wed, 16 Dec 2026 01:27:36 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 01:27:36 GMT
ENV PG_MAJOR=19
# Wed, 16 Dec 2026 01:27:36 GMT
ENV PG_VERSION=19.0
# Wed, 16 Dec 2026 01:27:36 GMT
ENV PG_SHA256=a89fd70efbad6a08c7dbed8d4872e3af30170d9e5ca9dc7906523be95b4e692d
# Wed, 16 Dec 2026 01:27:36 GMT
ENV DOCKER_PG_LLVM_DEPS=llvm22-dev 		clang22
# Wed, 16 Dec 2026 01:30:31 GMT
RUN set -eux; 		wget -O postgresql.tar.bz2 "https://ftp.postgresql.org/pub/source/v$PG_VERSION/postgresql-$PG_VERSION.tar.bz2"; 	echo "$PG_SHA256 *postgresql.tar.bz2" | sha256sum -c -; 	mkdir -p /usr/src/postgresql; 	tar 		--extract 		--file postgresql.tar.bz2 		--directory /usr/src/postgresql 		--strip-components 1 	; 	rm postgresql.tar.bz2; 		apk add --no-cache --virtual .build-deps 		$DOCKER_PG_LLVM_DEPS 		bison 		coreutils 		dpkg-dev dpkg 		flex 		g++ 		gcc 		krb5-dev 		libc-dev 		libedit-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		openldap-dev 		openssl-dev 		perl-dev 		perl-ipc-run 		perl-utils 		python3-dev 		tcl-dev 		util-linux-dev 		zlib-dev 		icu-dev 		lz4-dev 		zstd-dev 		curl-dev 		liburing-dev 	; 		cd /usr/src/postgresql; 	awk '$1 == "#define" && $2 == "DEFAULT_PGSOCKET_DIR" && $3 == "\"/tmp\"" { $3 = "\"/run/postgresql\""; print; next } { print }' src/include/pg_config_manual.h > src/include/pg_config_manual.h.new; 	grep '/run/postgresql' src/include/pg_config_manual.h.new; 	mv src/include/pg_config_manual.h.new src/include/pg_config_manual.h; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 		export LLVM_CONFIG="/usr/lib/llvm22/bin/llvm-config"; 	export CLANG=clang-22; 		./configure 		--enable-option-checking=fatal 		--build="$gnuArch" 		--enable-integer-datetimes 		--enable-tap-tests 		--disable-rpath 		--with-uuid=e2fs 		--with-pgport=5432 		--with-system-tzdata=/usr/share/zoneinfo 		--prefix=/usr/local 		--with-includes=/usr/local/include 		--with-libraries=/usr/local/lib 		--with-gssapi 		--with-icu 		--with-ldap 		--with-libcurl 		--with-liburing 		--with-libxml 		--with-libxslt 		--with-llvm 		--with-lz4 		--with-openssl 		--with-perl 		--with-python 		--with-tcl 		--with-zstd 	; 	make -j "$(nproc)" world-bin; 	make install-world-bin; 	make -C contrib install; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 			| grep -v -e perl -e python -e tcl 	)"; 	apk add --no-cache --virtual .postgresql-rundeps 		$runDeps 		bash 		tzdata 		zstd 		icu-data-full 		$([ "$(apk --print-arch)" != 'ppc64le' ] && echo 'nss_wrapper') 	; 	apk del --no-network .build-deps; 	cd /; 	rm -rf 		/usr/src/postgresql 		/usr/local/share/doc 		/usr/local/share/man 	; 		postgres --version # buildkit
# Wed, 16 Dec 2026 01:30:32 GMT
RUN set -eux; 	cp -v /usr/local/share/postgresql/postgresql.conf.sample /usr/local/share/postgresql/postgresql.conf.sample.orig; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/local/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/local/share/postgresql/postgresql.conf.sample # buildkit
# Wed, 16 Dec 2026 01:30:32 GMT
ENV PGDATA=/var/lib/postgresql/19/docker
# Wed, 16 Dec 2026 01:30:32 GMT
VOLUME [/var/lib/postgresql]
# Wed, 16 Dec 2026 01:30:32 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 01:30:32 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Wed, 16 Dec 2026 01:30:32 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 01:30:32 GMT
STOPSIGNAL SIGINT
# Wed, 16 Dec 2026 01:30:32 GMT
EXPOSE map[5432/tcp:{}]
# Wed, 16 Dec 2026 01:30:32 GMT
CMD ["postgres"]
```

-	Layers:
	-	`sha256:8d55b18cae02c445238bb1368423f924a6b74b9e8568a68f85e1f460fa651d67`  
		Last Modified: Wed, 16 Dec 2026 01:12:42 GMT  
		Size: 3.7 MB (3696229 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:68fd5e3d1990874258405da0a1a36fe9a6f9407334898d5cd2b8cfed247f7943`  
		Last Modified: Wed, 16 Dec 2026 01:30:49 GMT  
		Size: 1.0 KB (1003 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:16e6c8d30fb32a1e8934a8b1c62d76d69fd56ea8fe77641c693ef02b41681c53`  
		Last Modified: Wed, 16 Dec 2026 01:30:50 GMT  
		Size: 869.8 KB (869821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1cbac2c3eedc176403c0aeda8c8f94f29d7464cb6461fd31dc3f7229789fdb46`  
		Last Modified: Wed, 16 Dec 2026 01:30:49 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3469977e1877cead7188db27951228fb1e0bdf36b7cabab86a3ca245f029086d`  
		Last Modified: Wed, 16 Dec 2026 01:30:53 GMT  
		Size: 126.5 MB (126470634 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8654fec9beae47c96cb270be6ef6bbb151da4beb91f18900d6170950b2651499`  
		Last Modified: Wed, 16 Dec 2026 01:30:51 GMT  
		Size: 21.2 KB (21194 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:610ebdd6168ecbb158312d91ee33bd55fc8a893c5f9c7177a6d5cbc5a2bf2168`  
		Last Modified: Wed, 16 Dec 2026 01:30:51 GMT  
		Size: 6.2 KB (6175 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9d9246767879eee77b3ba785fbe509099c856950ea26595d33c1f7537003b4d7`  
		Last Modified: Wed, 16 Dec 2026 01:30:51 GMT  
		Size: 183.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:19-alpine3.25` - unknown; unknown

```console
$ docker pull postgres@sha256:59ba28db8dbdc3dc2b83cff6e9644435cb3edac4786e29813c8386a3bedaf651
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **678.7 KB (678716 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:19cb483438f71b0c2bb5e6ce0dbc97e3bb5964d5101ce74c6e680f11996c91c6`

```dockerfile
```

-	Layers:
	-	`sha256:948bf9c3257ab2af11ee3a9f57e8d9d13362764c01c822ce058427808b2994f3`  
		Last Modified: Wed, 16 Dec 2026 01:30:50 GMT  
		Size: 639.4 KB (639426 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:cf2b4e56a4806eda61edf244e6e2df7cdf3e669fbcf786bea67fe8efb5e898bb`  
		Last Modified: Wed, 16 Dec 2026 01:30:49 GMT  
		Size: 39.3 KB (39290 bytes)  
		MIME: application/vnd.in-toto+json

### `postgres:19-alpine3.25` - linux; ppc64le

```console
$ docker pull postgres@sha256:5ffb910de52a6000e12c348d0d4e1fd9f5d76f71c2a2711618378ab8a6608a44
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **126.7 MB (126736436 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a2a81cd1caaccf12b9a9ce2da4078abef487dfa957c5b2cadc52d721a40d6e9d`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["postgres"]`

```dockerfile
# Wed, 16 Dec 2026 01:26:28 GMT
ADD alpine-minirootfs-3.25.1-ppc64le.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:26:28 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 03:43:02 GMT
RUN set -eux; 	addgroup -g 70 -S postgres; 	adduser -u 70 -S -D -G postgres -H -h /var/lib/postgresql -s /bin/sh postgres; 		install --verbose --directory --owner postgres --group postgres --mode 1777 /var/lib/postgresql; 		install --verbose --directory --owner postgres --group postgres --mode 3777 /run/postgresql # buildkit
# Wed, 16 Dec 2026 03:43:08 GMT
ENV GOSU_VERSION=1.20
# Wed, 16 Dec 2026 03:43:08 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 16 Dec 2026 03:43:08 GMT
ENV LANG=en_US.utf8
# Wed, 16 Dec 2026 03:43:09 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 03:43:09 GMT
ENV PG_MAJOR=19
# Wed, 16 Dec 2026 03:43:09 GMT
ENV PG_VERSION=19.0
# Wed, 16 Dec 2026 03:43:09 GMT
ENV PG_SHA256=a89fd70efbad6a08c7dbed8d4872e3af30170d9e5ca9dc7906523be95b4e692d
# Wed, 16 Dec 2026 03:43:09 GMT
ENV DOCKER_PG_LLVM_DEPS=llvm22-dev 		clang22
# Wed, 16 Dec 2026 03:47:12 GMT
RUN set -eux; 		wget -O postgresql.tar.bz2 "https://ftp.postgresql.org/pub/source/v$PG_VERSION/postgresql-$PG_VERSION.tar.bz2"; 	echo "$PG_SHA256 *postgresql.tar.bz2" | sha256sum -c -; 	mkdir -p /usr/src/postgresql; 	tar 		--extract 		--file postgresql.tar.bz2 		--directory /usr/src/postgresql 		--strip-components 1 	; 	rm postgresql.tar.bz2; 		apk add --no-cache --virtual .build-deps 		$DOCKER_PG_LLVM_DEPS 		bison 		coreutils 		dpkg-dev dpkg 		flex 		g++ 		gcc 		krb5-dev 		libc-dev 		libedit-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		openldap-dev 		openssl-dev 		perl-dev 		perl-ipc-run 		perl-utils 		python3-dev 		tcl-dev 		util-linux-dev 		zlib-dev 		icu-dev 		lz4-dev 		zstd-dev 		curl-dev 		liburing-dev 	; 		cd /usr/src/postgresql; 	awk '$1 == "#define" && $2 == "DEFAULT_PGSOCKET_DIR" && $3 == "\"/tmp\"" { $3 = "\"/run/postgresql\""; print; next } { print }' src/include/pg_config_manual.h > src/include/pg_config_manual.h.new; 	grep '/run/postgresql' src/include/pg_config_manual.h.new; 	mv src/include/pg_config_manual.h.new src/include/pg_config_manual.h; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 		export LLVM_CONFIG="/usr/lib/llvm22/bin/llvm-config"; 	export CLANG=clang-22; 		./configure 		--enable-option-checking=fatal 		--build="$gnuArch" 		--enable-integer-datetimes 		--enable-tap-tests 		--disable-rpath 		--with-uuid=e2fs 		--with-pgport=5432 		--with-system-tzdata=/usr/share/zoneinfo 		--prefix=/usr/local 		--with-includes=/usr/local/include 		--with-libraries=/usr/local/lib 		--with-gssapi 		--with-icu 		--with-ldap 		--with-libcurl 		--with-liburing 		--with-libxml 		--with-libxslt 		--with-llvm 		--with-lz4 		--with-openssl 		--with-perl 		--with-python 		--with-tcl 		--with-zstd 	; 	make -j "$(nproc)" world-bin; 	make install-world-bin; 	make -C contrib install; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 			| grep -v -e perl -e python -e tcl 	)"; 	apk add --no-cache --virtual .postgresql-rundeps 		$runDeps 		bash 		tzdata 		zstd 		icu-data-full 		$([ "$(apk --print-arch)" != 'ppc64le' ] && echo 'nss_wrapper') 	; 	apk del --no-network .build-deps; 	cd /; 	rm -rf 		/usr/src/postgresql 		/usr/local/share/doc 		/usr/local/share/man 	; 		postgres --version # buildkit
# Wed, 16 Dec 2026 03:47:13 GMT
RUN set -eux; 	cp -v /usr/local/share/postgresql/postgresql.conf.sample /usr/local/share/postgresql/postgresql.conf.sample.orig; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/local/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/local/share/postgresql/postgresql.conf.sample # buildkit
# Wed, 16 Dec 2026 03:47:13 GMT
ENV PGDATA=/var/lib/postgresql/19/docker
# Wed, 16 Dec 2026 03:47:13 GMT
VOLUME [/var/lib/postgresql]
# Wed, 16 Dec 2026 03:47:13 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 03:47:14 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Wed, 16 Dec 2026 03:47:14 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 03:47:14 GMT
STOPSIGNAL SIGINT
# Wed, 16 Dec 2026 03:47:14 GMT
EXPOSE map[5432/tcp:{}]
# Wed, 16 Dec 2026 03:47:14 GMT
CMD ["postgres"]
```

-	Layers:
	-	`sha256:7d45215827e4f54f84a7b15819e1a0c24cf6f91b8a64460e75da22a804d96ed4`  
		Last Modified: Wed, 16 Dec 2026 01:26:47 GMT  
		Size: 3.8 MB (3838581 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6067c36550461a972fdcdc6edc3757f450f79d40804041af281ce705cacc02b3`  
		Last Modified: Wed, 16 Dec 2026 03:47:52 GMT  
		Size: 1.0 KB (1003 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:44d74947c31f16919584720e34767638caf41cc6e62636623456f5de909d4308`  
		Last Modified: Wed, 16 Dec 2026 03:47:52 GMT  
		Size: 858.0 KB (858003 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:92d721da4b6875881c14866ef54616be71bd00e0ec1ed6ef4527c7c1111f02bb`  
		Last Modified: Wed, 16 Dec 2026 03:47:52 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1bda05a939811c04603d16ba250b7f4402049e5cf4e4d66bc763a55f8d71a3dd`  
		Last Modified: Wed, 16 Dec 2026 03:47:55 GMT  
		Size: 122.0 MB (122011169 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5e4e4449d2470ae0f528ea89102476e3728562ae431ab1a81910e5fa122ba53b`  
		Last Modified: Wed, 16 Dec 2026 03:47:53 GMT  
		Size: 21.2 KB (21200 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f7a1c6361b9c1a68ef51a15a2430c3e8f7fae63ac2bd0a825357d081467ec498`  
		Last Modified: Wed, 16 Dec 2026 03:47:53 GMT  
		Size: 6.2 KB (6177 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e842ca7bf5a48e0939ee42d7cf9c4100ddd1fc6e2fe26a6a5e098b931e6295f3`  
		Last Modified: Wed, 16 Dec 2026 03:47:53 GMT  
		Size: 187.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:19-alpine3.25` - unknown; unknown

```console
$ docker pull postgres@sha256:b78101b93b2d10efdd94e1a8f58a97f167c08a0de12d8ea1d3b7e0d674b98c45
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **676.7 KB (676714 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d8de04f702a9a58748932604b397dada63fcc6c6c8f1dfc380c5b4e83ed13b47`

```dockerfile
```

-	Layers:
	-	`sha256:0365d89d3645de37562328a83c4266d28f6031173188ca600b4af65be537ec1c`  
		Last Modified: Wed, 16 Dec 2026 03:47:52 GMT  
		Size: 637.3 KB (637306 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:bc62727965d7124b7ff3d6ccc65294d2c70f494182680b0013eadf21170aad5b`  
		Last Modified: Wed, 16 Dec 2026 03:47:52 GMT  
		Size: 39.4 KB (39408 bytes)  
		MIME: application/vnd.in-toto+json

### `postgres:19-alpine3.25` - linux; riscv64

```console
$ docker pull postgres@sha256:7419cbd901f0e68fa46f8df3ab2ae14c64b7db4a94eda8ac6a380d023eaec710
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **126.9 MB (126881603 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bb06537b01924bdebc09e6a6b9a074355c31a0ac8d51f82f08be442fe1a31f0b`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["postgres"]`

```dockerfile
# Fri, 04 Dec 2026 03:17:46 GMT
ADD alpine-minirootfs-3.25.0-riscv64.tar.gz / # buildkit
# Fri, 04 Dec 2026 03:17:46 GMT
CMD ["/bin/sh"]
# Thu, 10 Dec 2026 12:52:12 GMT
RUN set -eux; 	addgroup -g 70 -S postgres; 	adduser -u 70 -S -D -G postgres -H -h /var/lib/postgresql -s /bin/sh postgres; 		install --verbose --directory --owner postgres --group postgres --mode 1777 /var/lib/postgresql; 		install --verbose --directory --owner postgres --group postgres --mode 3777 /run/postgresql # buildkit
# Thu, 10 Dec 2026 12:52:24 GMT
ENV GOSU_VERSION=1.20
# Thu, 10 Dec 2026 12:52:24 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Thu, 10 Dec 2026 12:52:24 GMT
ENV LANG=en_US.utf8
# Thu, 10 Dec 2026 12:52:24 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Thu, 10 Dec 2026 12:52:24 GMT
ENV PG_MAJOR=19
# Thu, 10 Dec 2026 12:52:24 GMT
ENV PG_VERSION=19.0
# Thu, 10 Dec 2026 12:52:24 GMT
ENV PG_SHA256=a89fd70efbad6a08c7dbed8d4872e3af30170d9e5ca9dc7906523be95b4e692d
# Thu, 10 Dec 2026 12:52:24 GMT
ENV DOCKER_PG_LLVM_DEPS=llvm22-dev 		clang22
# Thu, 10 Dec 2026 13:47:02 GMT
RUN set -eux; 		wget -O postgresql.tar.bz2 "https://ftp.postgresql.org/pub/source/v$PG_VERSION/postgresql-$PG_VERSION.tar.bz2"; 	echo "$PG_SHA256 *postgresql.tar.bz2" | sha256sum -c -; 	mkdir -p /usr/src/postgresql; 	tar 		--extract 		--file postgresql.tar.bz2 		--directory /usr/src/postgresql 		--strip-components 1 	; 	rm postgresql.tar.bz2; 		apk add --no-cache --virtual .build-deps 		$DOCKER_PG_LLVM_DEPS 		bison 		coreutils 		dpkg-dev dpkg 		flex 		g++ 		gcc 		krb5-dev 		libc-dev 		libedit-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		openldap-dev 		openssl-dev 		perl-dev 		perl-ipc-run 		perl-utils 		python3-dev 		tcl-dev 		util-linux-dev 		zlib-dev 		icu-dev 		lz4-dev 		zstd-dev 		curl-dev 		liburing-dev 	; 		cd /usr/src/postgresql; 	awk '$1 == "#define" && $2 == "DEFAULT_PGSOCKET_DIR" && $3 == "\"/tmp\"" { $3 = "\"/run/postgresql\""; print; next } { print }' src/include/pg_config_manual.h > src/include/pg_config_manual.h.new; 	grep '/run/postgresql' src/include/pg_config_manual.h.new; 	mv src/include/pg_config_manual.h.new src/include/pg_config_manual.h; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 		export LLVM_CONFIG="/usr/lib/llvm22/bin/llvm-config"; 	export CLANG=clang-22; 		./configure 		--enable-option-checking=fatal 		--build="$gnuArch" 		--enable-integer-datetimes 		--enable-tap-tests 		--disable-rpath 		--with-uuid=e2fs 		--with-pgport=5432 		--with-system-tzdata=/usr/share/zoneinfo 		--prefix=/usr/local 		--with-includes=/usr/local/include 		--with-libraries=/usr/local/lib 		--with-gssapi 		--with-icu 		--with-ldap 		--with-libcurl 		--with-liburing 		--with-libxml 		--with-libxslt 		--with-llvm 		--with-lz4 		--with-openssl 		--with-perl 		--with-python 		--with-tcl 		--with-zstd 	; 	make -j "$(nproc)" world-bin; 	make install-world-bin; 	make -C contrib install; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 			| grep -v -e perl -e python -e tcl 	)"; 	apk add --no-cache --virtual .postgresql-rundeps 		$runDeps 		bash 		tzdata 		zstd 		icu-data-full 		$([ "$(apk --print-arch)" != 'ppc64le' ] && echo 'nss_wrapper') 	; 	apk del --no-network .build-deps; 	cd /; 	rm -rf 		/usr/src/postgresql 		/usr/local/share/doc 		/usr/local/share/man 	; 		postgres --version # buildkit
# Thu, 10 Dec 2026 13:47:03 GMT
RUN set -eux; 	cp -v /usr/local/share/postgresql/postgresql.conf.sample /usr/local/share/postgresql/postgresql.conf.sample.orig; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/local/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/local/share/postgresql/postgresql.conf.sample # buildkit
# Thu, 10 Dec 2026 13:47:03 GMT
ENV PGDATA=/var/lib/postgresql/19/docker
# Thu, 10 Dec 2026 13:47:03 GMT
VOLUME [/var/lib/postgresql]
# Thu, 10 Dec 2026 13:47:03 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Thu, 10 Dec 2026 13:47:03 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Thu, 10 Dec 2026 13:47:03 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 10 Dec 2026 13:47:03 GMT
STOPSIGNAL SIGINT
# Thu, 10 Dec 2026 13:47:03 GMT
EXPOSE map[5432/tcp:{}]
# Thu, 10 Dec 2026 13:47:03 GMT
CMD ["postgres"]
```

-	Layers:
	-	`sha256:0d1701ffbb80f163afe2631dd823ed5785e7db0144464aaf85b3838326ae8d5b`  
		Last Modified: Fri, 04 Dec 2026 03:18:21 GMT  
		Size: 3.6 MB (3595988 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4bd0963c13071a237000880d79f4efcc0526877f2b68b11f5f1659cd6c2b6bdc`  
		Last Modified: Thu, 10 Dec 2026 13:50:16 GMT  
		Size: 1.0 KB (1004 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:75c39d989f7c9297b05c9583a2b9d6db262043231df110eef54eed3275391f81`  
		Last Modified: Thu, 10 Dec 2026 13:50:17 GMT  
		Size: 845.5 KB (845489 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:95cb3a14ccafd753f9ed6383ee8f76b8e7aa105c03df2d38bfb8fc864ba190b3`  
		Last Modified: Thu, 10 Dec 2026 13:50:16 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4e810cc6b0958d8b6f91f1c8f20c2011f033a3d5e62dd769e21d5a9dc2ceab26`  
		Last Modified: Thu, 10 Dec 2026 13:50:36 GMT  
		Size: 122.4 MB (122411515 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a356d47cfe7893d8590b6b1674678fa944e156feb9e3cf1f19fda80f6489dfa7`  
		Last Modified: Thu, 10 Dec 2026 13:50:18 GMT  
		Size: 21.2 KB (21196 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c816b138b3b7c3aecd8b7dc051f5f0f9e8f8e868abfc02857892f94a83480e33`  
		Last Modified: Thu, 10 Dec 2026 13:50:18 GMT  
		Size: 6.1 KB (6109 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:112e791e5287f9a1dae122e9e1c8a786f3c35640fa6a3a8750cd6bbf9fe35062`  
		Last Modified: Thu, 10 Dec 2026 13:50:18 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:19-alpine3.25` - unknown; unknown

```console
$ docker pull postgres@sha256:54698cd36ddeac59789631b0b1534fb4f29583f72ceff4847c202bbc914f96ce
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **656.9 KB (656886 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dd99426ca43d5bbad046d38323b285cf03539036053fe189c2ba13b8f0bbe705`

```dockerfile
```

-	Layers:
	-	`sha256:beada79a3ba3db02eaf404e71d3475dbf50aaf85e6a9e682978a19a3ba62b20c`  
		Last Modified: Thu, 10 Dec 2026 13:50:16 GMT  
		Size: 617.5 KB (617478 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:14eb578a203a9cb53954b0139d9afc2c01da67c9f931238139d328b09930da5c`  
		Last Modified: Thu, 10 Dec 2026 13:50:16 GMT  
		Size: 39.4 KB (39408 bytes)  
		MIME: application/vnd.in-toto+json

### `postgres:19-alpine3.25` - linux; s390x

```console
$ docker pull postgres@sha256:b4002e50db462c036c98157cfc78c5107a336ecc5fe43d3fbe77da38bfd6d7c0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **130.4 MB (130360314 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4b3289042641f30efefd5cff30db96226c12d9378404c45e7b50bf396ee09b0c`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["postgres"]`

```dockerfile
# Wed, 16 Dec 2026 02:15:35 GMT
ADD alpine-minirootfs-3.25.1-s390x.tar.gz / # buildkit
# Wed, 16 Dec 2026 02:15:35 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 03:52:18 GMT
RUN set -eux; 	addgroup -g 70 -S postgres; 	adduser -u 70 -S -D -G postgres -H -h /var/lib/postgresql -s /bin/sh postgres; 		install --verbose --directory --owner postgres --group postgres --mode 1777 /var/lib/postgresql; 		install --verbose --directory --owner postgres --group postgres --mode 3777 /run/postgresql # buildkit
# Wed, 16 Dec 2026 03:52:23 GMT
ENV GOSU_VERSION=1.20
# Wed, 16 Dec 2026 03:52:23 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 16 Dec 2026 03:52:23 GMT
ENV LANG=en_US.utf8
# Wed, 16 Dec 2026 03:52:23 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 03:52:23 GMT
ENV PG_MAJOR=19
# Wed, 16 Dec 2026 03:52:23 GMT
ENV PG_VERSION=19.0
# Wed, 16 Dec 2026 03:52:23 GMT
ENV PG_SHA256=a89fd70efbad6a08c7dbed8d4872e3af30170d9e5ca9dc7906523be95b4e692d
# Wed, 16 Dec 2026 03:52:23 GMT
ENV DOCKER_PG_LLVM_DEPS=llvm22-dev 		clang22
# Wed, 16 Dec 2026 03:55:52 GMT
RUN set -eux; 		wget -O postgresql.tar.bz2 "https://ftp.postgresql.org/pub/source/v$PG_VERSION/postgresql-$PG_VERSION.tar.bz2"; 	echo "$PG_SHA256 *postgresql.tar.bz2" | sha256sum -c -; 	mkdir -p /usr/src/postgresql; 	tar 		--extract 		--file postgresql.tar.bz2 		--directory /usr/src/postgresql 		--strip-components 1 	; 	rm postgresql.tar.bz2; 		apk add --no-cache --virtual .build-deps 		$DOCKER_PG_LLVM_DEPS 		bison 		coreutils 		dpkg-dev dpkg 		flex 		g++ 		gcc 		krb5-dev 		libc-dev 		libedit-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		openldap-dev 		openssl-dev 		perl-dev 		perl-ipc-run 		perl-utils 		python3-dev 		tcl-dev 		util-linux-dev 		zlib-dev 		icu-dev 		lz4-dev 		zstd-dev 		curl-dev 		liburing-dev 	; 		cd /usr/src/postgresql; 	awk '$1 == "#define" && $2 == "DEFAULT_PGSOCKET_DIR" && $3 == "\"/tmp\"" { $3 = "\"/run/postgresql\""; print; next } { print }' src/include/pg_config_manual.h > src/include/pg_config_manual.h.new; 	grep '/run/postgresql' src/include/pg_config_manual.h.new; 	mv src/include/pg_config_manual.h.new src/include/pg_config_manual.h; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 		export LLVM_CONFIG="/usr/lib/llvm22/bin/llvm-config"; 	export CLANG=clang-22; 		./configure 		--enable-option-checking=fatal 		--build="$gnuArch" 		--enable-integer-datetimes 		--enable-tap-tests 		--disable-rpath 		--with-uuid=e2fs 		--with-pgport=5432 		--with-system-tzdata=/usr/share/zoneinfo 		--prefix=/usr/local 		--with-includes=/usr/local/include 		--with-libraries=/usr/local/lib 		--with-gssapi 		--with-icu 		--with-ldap 		--with-libcurl 		--with-liburing 		--with-libxml 		--with-libxslt 		--with-llvm 		--with-lz4 		--with-openssl 		--with-perl 		--with-python 		--with-tcl 		--with-zstd 	; 	make -j "$(nproc)" world-bin; 	make install-world-bin; 	make -C contrib install; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 			| grep -v -e perl -e python -e tcl 	)"; 	apk add --no-cache --virtual .postgresql-rundeps 		$runDeps 		bash 		tzdata 		zstd 		icu-data-full 		$([ "$(apk --print-arch)" != 'ppc64le' ] && echo 'nss_wrapper') 	; 	apk del --no-network .build-deps; 	cd /; 	rm -rf 		/usr/src/postgresql 		/usr/local/share/doc 		/usr/local/share/man 	; 		postgres --version # buildkit
# Wed, 16 Dec 2026 03:55:52 GMT
RUN set -eux; 	cp -v /usr/local/share/postgresql/postgresql.conf.sample /usr/local/share/postgresql/postgresql.conf.sample.orig; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/local/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/local/share/postgresql/postgresql.conf.sample # buildkit
# Wed, 16 Dec 2026 03:55:52 GMT
ENV PGDATA=/var/lib/postgresql/19/docker
# Wed, 16 Dec 2026 03:55:52 GMT
VOLUME [/var/lib/postgresql]
# Wed, 16 Dec 2026 03:55:52 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 03:55:53 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Wed, 16 Dec 2026 03:55:53 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 03:55:53 GMT
STOPSIGNAL SIGINT
# Wed, 16 Dec 2026 03:55:53 GMT
EXPOSE map[5432/tcp:{}]
# Wed, 16 Dec 2026 03:55:53 GMT
CMD ["postgres"]
```

-	Layers:
	-	`sha256:15783d4c87e5d41f0ea054b413517fb28d6f042d5ac99a8bc085e8977891c600`  
		Last Modified: Wed, 16 Dec 2026 02:15:54 GMT  
		Size: 3.7 MB (3733046 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cc6f7bca1cf33732d868496dce2287b2c220f755de1b5f80bdb59ed6af801ce3`  
		Last Modified: Wed, 16 Dec 2026 03:56:21 GMT  
		Size: 1.0 KB (1005 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f45a9e6913c78fc3a24de371759053dd9761992658c72be2cec8a8bde143a173`  
		Last Modified: Wed, 16 Dec 2026 03:56:21 GMT  
		Size: 875.3 KB (875347 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dae34325d9723dbfc0cbff2ed6e80c48bea0d08eb84200e219d8637a50fc9d91`  
		Last Modified: Wed, 16 Dec 2026 03:56:21 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dffe130bbbf351f14f93271e190b20d5a234bfe371757b3799ff461a8252601e`  
		Last Modified: Wed, 16 Dec 2026 03:56:23 GMT  
		Size: 125.7 MB (125723248 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:23703801b82ec1e2eb5ea5eec68656c815d553b78541ef0fb21a44844235aacb`  
		Last Modified: Wed, 16 Dec 2026 03:56:22 GMT  
		Size: 21.2 KB (21195 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fdb6eafef76128144ec2d9268c7ed9e9f5e9ffad7889f20f175fecd8050d1ace`  
		Last Modified: Wed, 16 Dec 2026 03:56:22 GMT  
		Size: 6.2 KB (6171 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5069c460c1cf2e5ab187121717733383ad00b1a51b31dedcc71c9f92970270d2`  
		Last Modified: Wed, 16 Dec 2026 03:56:22 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:19-alpine3.25` - unknown; unknown

```console
$ docker pull postgres@sha256:704e23f7ac8c4cdda8e371fd411acea1b12099061df558bff985c6a884337a90
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **678.3 KB (678268 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:13fdd1061ab94aba04473d966dec8e2534ad70bd17414f2f09a6a272981e3cea`

```dockerfile
```

-	Layers:
	-	`sha256:c4b8ee3af130834e77a4bd1c106e849d9d5372eb2a62d704283a22ca87756735`  
		Last Modified: Wed, 16 Dec 2026 03:56:21 GMT  
		Size: 638.9 KB (638926 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7f2e4700e47030e44ce6c802ea492a1bd7438777ed87c4a7794474e7ad34d087`  
		Last Modified: Wed, 16 Dec 2026 03:56:21 GMT  
		Size: 39.3 KB (39342 bytes)  
		MIME: application/vnd.in-toto+json
