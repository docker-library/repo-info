## `postgres:18-alpine3.25`

```console
$ docker pull postgres@sha256:160c9d77c84f677c94b26bd4756374f9e5a482a2d225b727776e4d8ad864bf58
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

### `postgres:18-alpine3.25` - linux; amd64

```console
$ docker pull postgres@sha256:21972f924ebcc8ab732377382b38f1c8e192ec060c4a6e52fe6f593ee9b52272
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **123.0 MB (122991840 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:366a0fd48ee26cc98914ec8383ed885a683dfb7e30feed4384036ea7ca3cc72e`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["postgres"]`

```dockerfile
# Fri, 04 Dec 2026 01:25:37 GMT
ADD alpine-minirootfs-3.25.0-x86_64.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:25:37 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 01:19:30 GMT
RUN set -eux; 	addgroup -g 70 -S postgres; 	adduser -u 70 -S -D -G postgres -H -h /var/lib/postgresql -s /bin/sh postgres; 		install --verbose --directory --owner postgres --group postgres --mode 1777 /var/lib/postgresql; 		install --verbose --directory --owner postgres --group postgres --mode 3777 /run/postgresql # buildkit
# Tue, 08 Dec 2026 01:19:33 GMT
ENV GOSU_VERSION=1.20
# Tue, 08 Dec 2026 01:19:33 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 01:19:33 GMT
ENV LANG=en_US.utf8
# Tue, 08 Dec 2026 01:19:33 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Tue, 08 Dec 2026 01:19:33 GMT
ENV PG_MAJOR=18
# Tue, 08 Dec 2026 01:19:33 GMT
ENV PG_VERSION=18.7
# Tue, 08 Dec 2026 01:19:33 GMT
ENV PG_SHA256=441dfae4280cae3e0425e5f876f80559fb0731c140f1aae22b3e5a54d0411bfd
# Tue, 08 Dec 2026 01:19:33 GMT
ENV DOCKER_PG_LLVM_DEPS=llvm22-dev 		clang22
# Tue, 08 Dec 2026 01:21:53 GMT
RUN set -eux; 		wget -O postgresql.tar.bz2 "https://ftp.postgresql.org/pub/source/v$PG_VERSION/postgresql-$PG_VERSION.tar.bz2"; 	echo "$PG_SHA256 *postgresql.tar.bz2" | sha256sum -c -; 	mkdir -p /usr/src/postgresql; 	tar 		--extract 		--file postgresql.tar.bz2 		--directory /usr/src/postgresql 		--strip-components 1 	; 	rm postgresql.tar.bz2; 		apk add --no-cache --virtual .build-deps 		$DOCKER_PG_LLVM_DEPS 		bison 		coreutils 		dpkg-dev dpkg 		flex 		g++ 		gcc 		krb5-dev 		libc-dev 		libedit-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		openldap-dev 		openssl-dev 		perl-dev 		perl-ipc-run 		perl-utils 		python3-dev 		tcl-dev 		util-linux-dev 		zlib-dev 		icu-dev 		lz4-dev 		zstd-dev 		curl-dev 		liburing-dev 	; 		cd /usr/src/postgresql; 	awk '$1 == "#define" && $2 == "DEFAULT_PGSOCKET_DIR" && $3 == "\"/tmp\"" { $3 = "\"/run/postgresql\""; print; next } { print }' src/include/pg_config_manual.h > src/include/pg_config_manual.h.new; 	grep '/run/postgresql' src/include/pg_config_manual.h.new; 	mv src/include/pg_config_manual.h.new src/include/pg_config_manual.h; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 		export LLVM_CONFIG="/usr/lib/llvm22/bin/llvm-config"; 	export CLANG=clang-22; 		./configure 		--enable-option-checking=fatal 		--build="$gnuArch" 		--enable-integer-datetimes 		--enable-tap-tests 		--disable-rpath 		--with-uuid=e2fs 		--with-pgport=5432 		--with-system-tzdata=/usr/share/zoneinfo 		--prefix=/usr/local 		--with-includes=/usr/local/include 		--with-libraries=/usr/local/lib 		--with-gssapi 		--with-icu 		--with-ldap 		--with-libcurl 		--with-liburing 		--with-libxml 		--with-libxslt 		--with-llvm 		--with-lz4 		--with-openssl 		--with-perl 		--with-python 		--with-tcl 		--with-zstd 	; 	make -j "$(nproc)" world-bin; 	make install-world-bin; 	make -C contrib install; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 			| grep -v -e perl -e python -e tcl 	)"; 	apk add --no-cache --virtual .postgresql-rundeps 		$runDeps 		bash 		tzdata 		zstd 		icu-data-full 		$([ "$(apk --print-arch)" != 'ppc64le' ] && echo 'nss_wrapper') 	; 	apk del --no-network .build-deps; 	cd /; 	rm -rf 		/usr/src/postgresql 		/usr/local/share/doc 		/usr/local/share/man 	; 		postgres --version # buildkit
# Tue, 08 Dec 2026 01:21:53 GMT
RUN set -eux; 	cp -v /usr/local/share/postgresql/postgresql.conf.sample /usr/local/share/postgresql/postgresql.conf.sample.orig; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/local/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/local/share/postgresql/postgresql.conf.sample # buildkit
# Tue, 08 Dec 2026 01:21:53 GMT
ENV PGDATA=/var/lib/postgresql/18/docker
# Tue, 08 Dec 2026 01:21:53 GMT
VOLUME [/var/lib/postgresql]
# Tue, 08 Dec 2026 01:21:53 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 01:21:53 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Tue, 08 Dec 2026 01:21:53 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 01:21:53 GMT
STOPSIGNAL SIGINT
# Tue, 08 Dec 2026 01:21:53 GMT
EXPOSE map[5432/tcp:{}]
# Tue, 08 Dec 2026 01:21:53 GMT
CMD ["postgres"]
```

-	Layers:
	-	`sha256:916b0eb93fdee80c2fba4dbe91e5d1bec47c7d8424a3a15ad7f7526b3032a30b`  
		Last Modified: Fri, 04 Dec 2026 01:25:41 GMT  
		Size: 3.9 MB (3870084 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:343183f09c162218251216805ce0926939c64f174894dc4c3b62676dd23c931f`  
		Last Modified: Tue, 08 Dec 2026 01:22:09 GMT  
		Size: 1.0 KB (1002 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:249e1faf4d1b93a71cc3849c272c39aa5360e6525dabeedd8e07db3c58df130e`  
		Last Modified: Tue, 08 Dec 2026 01:22:09 GMT  
		Size: 901.1 KB (901067 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:61ff50019efce87c498a3139b26a3daf6b434804f076fe4fbf887d532708b003`  
		Last Modified: Tue, 08 Dec 2026 01:22:09 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a96b21e6e66ec657bc3a91c9a3d1b2a26cdeb65a1d0b4e43750aa4f11a4ea279`  
		Last Modified: Tue, 08 Dec 2026 01:22:12 GMT  
		Size: 118.2 MB (118194269 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:79d1b712a76a5c885a99cd48d97f8362c429321edcfd4e5ebeeaa2222a2a97c6`  
		Last Modified: Tue, 08 Dec 2026 01:22:10 GMT  
		Size: 19.0 KB (19009 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:72cf26599707077ce4556cf6e84a7d0690936566f34a7ef96a0153f1c1e9132b`  
		Last Modified: Tue, 08 Dec 2026 01:22:10 GMT  
		Size: 6.1 KB (6107 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ff20e7612387041db324402384bda4c31efb8ce01a0dde2b507487ebacee3fba`  
		Last Modified: Tue, 08 Dec 2026 01:22:11 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:18-alpine3.25` - unknown; unknown

```console
$ docker pull postgres@sha256:b592ea84ff3e060a79605965a087923dc65ae0dade455a71253a418b761c1b24
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **656.2 KB (656205 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:aa669b89180b7dc2ba8e10edf5035006f398496ad10498bd973beb8a63f41f81`

```dockerfile
```

-	Layers:
	-	`sha256:95636177d944bb77c1e2fd240bbaf0ae62a789498cd4c621944af4b84ee34d53`  
		Last Modified: Tue, 08 Dec 2026 01:22:09 GMT  
		Size: 617.5 KB (617475 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8aff0b402adcafe0faf9b13e11e5fe3054758212a7b506e68987d3add1cf6f25`  
		Last Modified: Tue, 08 Dec 2026 01:22:09 GMT  
		Size: 38.7 KB (38730 bytes)  
		MIME: application/vnd.in-toto+json

### `postgres:18-alpine3.25` - linux; arm variant v6

```console
$ docker pull postgres@sha256:2fbbcec181b9478846496f913d126cbeba1d2e24436f074a02fafa7f99ad72ad
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **119.1 MB (119094229 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a8805f23932b1a7a6cd7ee78d7900d28296312336e82daf4a7634f5c2facf770`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["postgres"]`

```dockerfile
# Fri, 04 Dec 2026 01:22:38 GMT
ADD alpine-minirootfs-3.25.0-armhf.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:22:38 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 01:33:21 GMT
RUN set -eux; 	addgroup -g 70 -S postgres; 	adduser -u 70 -S -D -G postgres -H -h /var/lib/postgresql -s /bin/sh postgres; 		install --verbose --directory --owner postgres --group postgres --mode 1777 /var/lib/postgresql; 		install --verbose --directory --owner postgres --group postgres --mode 3777 /run/postgresql # buildkit
# Tue, 08 Dec 2026 01:33:25 GMT
ENV GOSU_VERSION=1.20
# Tue, 08 Dec 2026 01:33:25 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 01:33:25 GMT
ENV LANG=en_US.utf8
# Tue, 08 Dec 2026 01:33:25 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Tue, 08 Dec 2026 01:33:25 GMT
ENV PG_MAJOR=18
# Tue, 08 Dec 2026 01:33:25 GMT
ENV PG_VERSION=18.7
# Tue, 08 Dec 2026 01:33:25 GMT
ENV PG_SHA256=441dfae4280cae3e0425e5f876f80559fb0731c140f1aae22b3e5a54d0411bfd
# Tue, 08 Dec 2026 01:33:25 GMT
ENV DOCKER_PG_LLVM_DEPS=llvm22-dev 		clang22
# Tue, 08 Dec 2026 01:36:23 GMT
RUN set -eux; 		wget -O postgresql.tar.bz2 "https://ftp.postgresql.org/pub/source/v$PG_VERSION/postgresql-$PG_VERSION.tar.bz2"; 	echo "$PG_SHA256 *postgresql.tar.bz2" | sha256sum -c -; 	mkdir -p /usr/src/postgresql; 	tar 		--extract 		--file postgresql.tar.bz2 		--directory /usr/src/postgresql 		--strip-components 1 	; 	rm postgresql.tar.bz2; 		apk add --no-cache --virtual .build-deps 		$DOCKER_PG_LLVM_DEPS 		bison 		coreutils 		dpkg-dev dpkg 		flex 		g++ 		gcc 		krb5-dev 		libc-dev 		libedit-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		openldap-dev 		openssl-dev 		perl-dev 		perl-ipc-run 		perl-utils 		python3-dev 		tcl-dev 		util-linux-dev 		zlib-dev 		icu-dev 		lz4-dev 		zstd-dev 		curl-dev 		liburing-dev 	; 		cd /usr/src/postgresql; 	awk '$1 == "#define" && $2 == "DEFAULT_PGSOCKET_DIR" && $3 == "\"/tmp\"" { $3 = "\"/run/postgresql\""; print; next } { print }' src/include/pg_config_manual.h > src/include/pg_config_manual.h.new; 	grep '/run/postgresql' src/include/pg_config_manual.h.new; 	mv src/include/pg_config_manual.h.new src/include/pg_config_manual.h; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 		export LLVM_CONFIG="/usr/lib/llvm22/bin/llvm-config"; 	export CLANG=clang-22; 		./configure 		--enable-option-checking=fatal 		--build="$gnuArch" 		--enable-integer-datetimes 		--enable-tap-tests 		--disable-rpath 		--with-uuid=e2fs 		--with-pgport=5432 		--with-system-tzdata=/usr/share/zoneinfo 		--prefix=/usr/local 		--with-includes=/usr/local/include 		--with-libraries=/usr/local/lib 		--with-gssapi 		--with-icu 		--with-ldap 		--with-libcurl 		--with-liburing 		--with-libxml 		--with-libxslt 		--with-llvm 		--with-lz4 		--with-openssl 		--with-perl 		--with-python 		--with-tcl 		--with-zstd 	; 	make -j "$(nproc)" world-bin; 	make install-world-bin; 	make -C contrib install; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 			| grep -v -e perl -e python -e tcl 	)"; 	apk add --no-cache --virtual .postgresql-rundeps 		$runDeps 		bash 		tzdata 		zstd 		icu-data-full 		$([ "$(apk --print-arch)" != 'ppc64le' ] && echo 'nss_wrapper') 	; 	apk del --no-network .build-deps; 	cd /; 	rm -rf 		/usr/src/postgresql 		/usr/local/share/doc 		/usr/local/share/man 	; 		postgres --version # buildkit
# Tue, 08 Dec 2026 01:36:23 GMT
RUN set -eux; 	cp -v /usr/local/share/postgresql/postgresql.conf.sample /usr/local/share/postgresql/postgresql.conf.sample.orig; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/local/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/local/share/postgresql/postgresql.conf.sample # buildkit
# Tue, 08 Dec 2026 01:36:23 GMT
ENV PGDATA=/var/lib/postgresql/18/docker
# Tue, 08 Dec 2026 01:36:23 GMT
VOLUME [/var/lib/postgresql]
# Tue, 08 Dec 2026 01:36:23 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 01:36:23 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Tue, 08 Dec 2026 01:36:23 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 01:36:23 GMT
STOPSIGNAL SIGINT
# Tue, 08 Dec 2026 01:36:23 GMT
EXPOSE map[5432/tcp:{}]
# Tue, 08 Dec 2026 01:36:23 GMT
CMD ["postgres"]
```

-	Layers:
	-	`sha256:7826fd8f57d624bd9b2c5e0fc03978dd2a7b652f7faa676b6e31f9c9e5e50bc8`  
		Last Modified: Fri, 04 Dec 2026 01:22:42 GMT  
		Size: 3.6 MB (3578204 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b189b00ddcc9dcdde7b44306f6043ee3e4d96f2a91cf5c05205bdc7bd1bf04d6`  
		Last Modified: Tue, 08 Dec 2026 01:36:36 GMT  
		Size: 1.0 KB (1002 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:00e5bdd8444bc0bfc08d17edbc841222e16f9c4e0942abafe5f8fcdc00774e94`  
		Last Modified: Tue, 08 Dec 2026 01:36:36 GMT  
		Size: 865.4 KB (865384 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2ef5cfb56622206f2de3c1e186d19ee6e054afc1611d95bd7f6c404a667fb2e0`  
		Last Modified: Tue, 08 Dec 2026 01:36:36 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98830d0f19ba1ae3753c2296888355e1a31c719f5d9d8b01511f0c9f22b6f36f`  
		Last Modified: Tue, 08 Dec 2026 01:36:39 GMT  
		Size: 114.6 MB (114624223 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1a0c07ed7b51ec10aee841c147c0c697f51d954d63a05295fba9730a0b97cc4c`  
		Last Modified: Tue, 08 Dec 2026 01:36:37 GMT  
		Size: 19.0 KB (19010 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:367c4adc50750a55965b33bd8825b859cdaa3c6e88fb0b4d7b45a27b5bd8fa01`  
		Last Modified: Tue, 08 Dec 2026 01:36:37 GMT  
		Size: 6.1 KB (6105 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:be327e14fc832ebd5d9d749a93e3c6b058c8b0e5536fde78c170c5dda8d5fb22`  
		Last Modified: Tue, 08 Dec 2026 01:36:38 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:18-alpine3.25` - unknown; unknown

```console
$ docker pull postgres@sha256:88c8dfac909bbba4f7a2ba46804eb8afaa1cf7b747102347df02669e0a9df6a0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **38.7 KB (38660 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:02bcfadac067fc0f4fe10cb13da9115c6d46c78ba2b1a6040fdda139e016dbf6`

```dockerfile
```

-	Layers:
	-	`sha256:af3c737b43cc72b62318872a397172e31ea03fce11da93c8bda2ebf2be9604d2`  
		Last Modified: Tue, 08 Dec 2026 01:36:36 GMT  
		Size: 38.7 KB (38660 bytes)  
		MIME: application/vnd.in-toto+json

### `postgres:18-alpine3.25` - linux; arm variant v7

```console
$ docker pull postgres@sha256:44ffa37a8433e7d81b4cb8ff0104c22b49440365a6db346320b5301d736bbc19
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **112.4 MB (112427962 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9b540a030a8d3d7af6b7977c6d5a806a05f2e6e7cb02266502dfb1beaac78439`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["postgres"]`

```dockerfile
# Fri, 04 Dec 2026 01:22:24 GMT
ADD alpine-minirootfs-3.25.0-armv7.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:22:24 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 01:45:58 GMT
RUN set -eux; 	addgroup -g 70 -S postgres; 	adduser -u 70 -S -D -G postgres -H -h /var/lib/postgresql -s /bin/sh postgres; 		install --verbose --directory --owner postgres --group postgres --mode 1777 /var/lib/postgresql; 		install --verbose --directory --owner postgres --group postgres --mode 3777 /run/postgresql # buildkit
# Tue, 08 Dec 2026 01:46:02 GMT
ENV GOSU_VERSION=1.20
# Tue, 08 Dec 2026 01:46:02 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 01:46:02 GMT
ENV LANG=en_US.utf8
# Tue, 08 Dec 2026 01:46:02 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Tue, 08 Dec 2026 01:46:02 GMT
ENV PG_MAJOR=18
# Tue, 08 Dec 2026 01:46:02 GMT
ENV PG_VERSION=18.7
# Tue, 08 Dec 2026 01:46:02 GMT
ENV PG_SHA256=441dfae4280cae3e0425e5f876f80559fb0731c140f1aae22b3e5a54d0411bfd
# Tue, 08 Dec 2026 01:46:02 GMT
ENV DOCKER_PG_LLVM_DEPS=llvm22-dev 		clang22
# Tue, 08 Dec 2026 01:48:49 GMT
RUN set -eux; 		wget -O postgresql.tar.bz2 "https://ftp.postgresql.org/pub/source/v$PG_VERSION/postgresql-$PG_VERSION.tar.bz2"; 	echo "$PG_SHA256 *postgresql.tar.bz2" | sha256sum -c -; 	mkdir -p /usr/src/postgresql; 	tar 		--extract 		--file postgresql.tar.bz2 		--directory /usr/src/postgresql 		--strip-components 1 	; 	rm postgresql.tar.bz2; 		apk add --no-cache --virtual .build-deps 		$DOCKER_PG_LLVM_DEPS 		bison 		coreutils 		dpkg-dev dpkg 		flex 		g++ 		gcc 		krb5-dev 		libc-dev 		libedit-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		openldap-dev 		openssl-dev 		perl-dev 		perl-ipc-run 		perl-utils 		python3-dev 		tcl-dev 		util-linux-dev 		zlib-dev 		icu-dev 		lz4-dev 		zstd-dev 		curl-dev 		liburing-dev 	; 		cd /usr/src/postgresql; 	awk '$1 == "#define" && $2 == "DEFAULT_PGSOCKET_DIR" && $3 == "\"/tmp\"" { $3 = "\"/run/postgresql\""; print; next } { print }' src/include/pg_config_manual.h > src/include/pg_config_manual.h.new; 	grep '/run/postgresql' src/include/pg_config_manual.h.new; 	mv src/include/pg_config_manual.h.new src/include/pg_config_manual.h; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 		export LLVM_CONFIG="/usr/lib/llvm22/bin/llvm-config"; 	export CLANG=clang-22; 		./configure 		--enable-option-checking=fatal 		--build="$gnuArch" 		--enable-integer-datetimes 		--enable-tap-tests 		--disable-rpath 		--with-uuid=e2fs 		--with-pgport=5432 		--with-system-tzdata=/usr/share/zoneinfo 		--prefix=/usr/local 		--with-includes=/usr/local/include 		--with-libraries=/usr/local/lib 		--with-gssapi 		--with-icu 		--with-ldap 		--with-libcurl 		--with-liburing 		--with-libxml 		--with-libxslt 		--with-llvm 		--with-lz4 		--with-openssl 		--with-perl 		--with-python 		--with-tcl 		--with-zstd 	; 	make -j "$(nproc)" world-bin; 	make install-world-bin; 	make -C contrib install; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 			| grep -v -e perl -e python -e tcl 	)"; 	apk add --no-cache --virtual .postgresql-rundeps 		$runDeps 		bash 		tzdata 		zstd 		icu-data-full 		$([ "$(apk --print-arch)" != 'ppc64le' ] && echo 'nss_wrapper') 	; 	apk del --no-network .build-deps; 	cd /; 	rm -rf 		/usr/src/postgresql 		/usr/local/share/doc 		/usr/local/share/man 	; 		postgres --version # buildkit
# Tue, 08 Dec 2026 01:48:49 GMT
RUN set -eux; 	cp -v /usr/local/share/postgresql/postgresql.conf.sample /usr/local/share/postgresql/postgresql.conf.sample.orig; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/local/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/local/share/postgresql/postgresql.conf.sample # buildkit
# Tue, 08 Dec 2026 01:48:49 GMT
ENV PGDATA=/var/lib/postgresql/18/docker
# Tue, 08 Dec 2026 01:48:49 GMT
VOLUME [/var/lib/postgresql]
# Tue, 08 Dec 2026 01:48:49 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 01:48:49 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Tue, 08 Dec 2026 01:48:49 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 01:48:49 GMT
STOPSIGNAL SIGINT
# Tue, 08 Dec 2026 01:48:49 GMT
EXPOSE map[5432/tcp:{}]
# Tue, 08 Dec 2026 01:48:49 GMT
CMD ["postgres"]
```

-	Layers:
	-	`sha256:b03a6a637b37a567a0d97c6b3fed751c70b3c6dc182c96db1d99698bafa93463`  
		Last Modified: Fri, 04 Dec 2026 01:22:30 GMT  
		Size: 3.3 MB (3285517 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4d21843887f2a2d21f6cee58dca824fe66b0367753cb6417eb0b065c775f0c96`  
		Last Modified: Tue, 08 Dec 2026 01:49:03 GMT  
		Size: 1.0 KB (1003 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bf07007ad35c76de31ca24b58c7d47b53de8ca5a8766208bfe5cd429c4b3a296`  
		Last Modified: Tue, 08 Dec 2026 01:49:03 GMT  
		Size: 865.4 KB (865381 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6cb8c239d23f77375ce5801458919b3b56af26a910ef8a1b965dd6a7265c4106`  
		Last Modified: Tue, 08 Dec 2026 01:49:03 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4cf0f9401160bceecfeabef5cbfff365c28c820054cc7ca441db3c597e062310`  
		Last Modified: Tue, 08 Dec 2026 01:49:06 GMT  
		Size: 108.3 MB (108250645 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aa5e0eb8243b41f1f8d36fdccdfe793ed414d24c6cff078c776e7d0eeb1f14f1`  
		Last Modified: Tue, 08 Dec 2026 01:49:04 GMT  
		Size: 19.0 KB (19008 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:39d78084bbd60e97f8fe5417c1982dbb6a0e858007c183ef230a560c4e264478`  
		Last Modified: Tue, 08 Dec 2026 01:49:04 GMT  
		Size: 6.1 KB (6106 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ff5540e32ba250a44cff9996aa4a8436a07a82d00d26c064572f108705f2ca24`  
		Last Modified: Tue, 08 Dec 2026 01:49:05 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:18-alpine3.25` - unknown; unknown

```console
$ docker pull postgres@sha256:34091d2507251ac2c534a9bc5cd89464af9fcee80ba9b40e92edee6623b922f0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **655.7 KB (655736 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6f756677ec2a1e0c51c4e643cd50d1590ab1652367480b9333a4552d71efe864`

```dockerfile
```

-	Layers:
	-	`sha256:0927b2c7d8c64db92a2cc8601696ab7bcebf29c43886e61ef9dd8679fa462232`  
		Last Modified: Tue, 08 Dec 2026 01:49:03 GMT  
		Size: 616.9 KB (616861 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f021e8a36db8f40899d443d675e778d6a23c0067f4c2586fd4ded0429c768a31`  
		Last Modified: Tue, 08 Dec 2026 01:49:03 GMT  
		Size: 38.9 KB (38875 bytes)  
		MIME: application/vnd.in-toto+json

### `postgres:18-alpine3.25` - linux; arm64 variant v8

```console
$ docker pull postgres@sha256:529fa6f100dd3362fc5b69b5202def03967083406037ab20033ad0748ac70d0a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **120.8 MB (120762023 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e3f38e1eb48b4abf16b5aa6010f0ec127bd6d77f7053547aee587fa33479e038`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["postgres"]`

```dockerfile
# Fri, 04 Dec 2026 01:26:11 GMT
ADD alpine-minirootfs-3.25.0-aarch64.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:26:11 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 01:22:31 GMT
RUN set -eux; 	addgroup -g 70 -S postgres; 	adduser -u 70 -S -D -G postgres -H -h /var/lib/postgresql -s /bin/sh postgres; 		install --verbose --directory --owner postgres --group postgres --mode 1777 /var/lib/postgresql; 		install --verbose --directory --owner postgres --group postgres --mode 3777 /run/postgresql # buildkit
# Tue, 08 Dec 2026 01:22:34 GMT
ENV GOSU_VERSION=1.20
# Tue, 08 Dec 2026 01:22:34 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 01:22:34 GMT
ENV LANG=en_US.utf8
# Tue, 08 Dec 2026 01:22:34 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Tue, 08 Dec 2026 01:22:34 GMT
ENV PG_MAJOR=18
# Tue, 08 Dec 2026 01:22:34 GMT
ENV PG_VERSION=18.7
# Tue, 08 Dec 2026 01:22:34 GMT
ENV PG_SHA256=441dfae4280cae3e0425e5f876f80559fb0731c140f1aae22b3e5a54d0411bfd
# Tue, 08 Dec 2026 01:22:34 GMT
ENV DOCKER_PG_LLVM_DEPS=llvm22-dev 		clang22
# Tue, 08 Dec 2026 01:25:07 GMT
RUN set -eux; 		wget -O postgresql.tar.bz2 "https://ftp.postgresql.org/pub/source/v$PG_VERSION/postgresql-$PG_VERSION.tar.bz2"; 	echo "$PG_SHA256 *postgresql.tar.bz2" | sha256sum -c -; 	mkdir -p /usr/src/postgresql; 	tar 		--extract 		--file postgresql.tar.bz2 		--directory /usr/src/postgresql 		--strip-components 1 	; 	rm postgresql.tar.bz2; 		apk add --no-cache --virtual .build-deps 		$DOCKER_PG_LLVM_DEPS 		bison 		coreutils 		dpkg-dev dpkg 		flex 		g++ 		gcc 		krb5-dev 		libc-dev 		libedit-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		openldap-dev 		openssl-dev 		perl-dev 		perl-ipc-run 		perl-utils 		python3-dev 		tcl-dev 		util-linux-dev 		zlib-dev 		icu-dev 		lz4-dev 		zstd-dev 		curl-dev 		liburing-dev 	; 		cd /usr/src/postgresql; 	awk '$1 == "#define" && $2 == "DEFAULT_PGSOCKET_DIR" && $3 == "\"/tmp\"" { $3 = "\"/run/postgresql\""; print; next } { print }' src/include/pg_config_manual.h > src/include/pg_config_manual.h.new; 	grep '/run/postgresql' src/include/pg_config_manual.h.new; 	mv src/include/pg_config_manual.h.new src/include/pg_config_manual.h; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 		export LLVM_CONFIG="/usr/lib/llvm22/bin/llvm-config"; 	export CLANG=clang-22; 		./configure 		--enable-option-checking=fatal 		--build="$gnuArch" 		--enable-integer-datetimes 		--enable-tap-tests 		--disable-rpath 		--with-uuid=e2fs 		--with-pgport=5432 		--with-system-tzdata=/usr/share/zoneinfo 		--prefix=/usr/local 		--with-includes=/usr/local/include 		--with-libraries=/usr/local/lib 		--with-gssapi 		--with-icu 		--with-ldap 		--with-libcurl 		--with-liburing 		--with-libxml 		--with-libxslt 		--with-llvm 		--with-lz4 		--with-openssl 		--with-perl 		--with-python 		--with-tcl 		--with-zstd 	; 	make -j "$(nproc)" world-bin; 	make install-world-bin; 	make -C contrib install; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 			| grep -v -e perl -e python -e tcl 	)"; 	apk add --no-cache --virtual .postgresql-rundeps 		$runDeps 		bash 		tzdata 		zstd 		icu-data-full 		$([ "$(apk --print-arch)" != 'ppc64le' ] && echo 'nss_wrapper') 	; 	apk del --no-network .build-deps; 	cd /; 	rm -rf 		/usr/src/postgresql 		/usr/local/share/doc 		/usr/local/share/man 	; 		postgres --version # buildkit
# Tue, 08 Dec 2026 01:25:07 GMT
RUN set -eux; 	cp -v /usr/local/share/postgresql/postgresql.conf.sample /usr/local/share/postgresql/postgresql.conf.sample.orig; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/local/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/local/share/postgresql/postgresql.conf.sample # buildkit
# Tue, 08 Dec 2026 01:25:07 GMT
ENV PGDATA=/var/lib/postgresql/18/docker
# Tue, 08 Dec 2026 01:25:07 GMT
VOLUME [/var/lib/postgresql]
# Tue, 08 Dec 2026 01:25:08 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 01:25:08 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Tue, 08 Dec 2026 01:25:08 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 01:25:08 GMT
STOPSIGNAL SIGINT
# Tue, 08 Dec 2026 01:25:08 GMT
EXPOSE map[5432/tcp:{}]
# Tue, 08 Dec 2026 01:25:08 GMT
CMD ["postgres"]
```

-	Layers:
	-	`sha256:9da433b04da59ef99c04cb4adb18de4b272fa6f5116efa4eb779876d95e50f39`  
		Last Modified: Fri, 04 Dec 2026 01:26:16 GMT  
		Size: 4.2 MB (4205320 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3a59012dc58c3fa2e27ff00e18f6d3c91b85f726b997c393a163dceda23c7c79`  
		Last Modified: Tue, 08 Dec 2026 01:25:23 GMT  
		Size: 1.0 KB (1003 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5de86897abccd103c5b7e9f7bf786c989fb5629a9b9cf5eddbf86438fbbf88a1`  
		Last Modified: Tue, 08 Dec 2026 01:25:23 GMT  
		Size: 852.8 KB (852792 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a4f053145be2fc8c63c968d3dd454434eb450da8e22493582ec9bc6e8ec06fda`  
		Last Modified: Tue, 08 Dec 2026 01:25:20 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:04c483529a715998f0b2fe321b54e1ba3775fdf494541ba27743637cce8a9d99`  
		Last Modified: Tue, 08 Dec 2026 01:25:26 GMT  
		Size: 115.7 MB (115677490 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9d76fa384ce76315924f0717dcc28f6e82d6b9d040712b434bb9ee534880e025`  
		Last Modified: Tue, 08 Dec 2026 01:25:23 GMT  
		Size: 19.0 KB (19010 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d99f580f24f3d3e2da94f783360c4de5c0be5dc336259bffe7ef3c9fb9fe6fb7`  
		Last Modified: Tue, 08 Dec 2026 01:25:25 GMT  
		Size: 6.1 KB (6106 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:68e522f85ff565c172305cc6d0faffd577044742da542f67c58db56af2dd3423`  
		Last Modified: Tue, 08 Dec 2026 01:25:25 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:18-alpine3.25` - unknown; unknown

```console
$ docker pull postgres@sha256:ea2ea012370a23afdbe0d9ec5c071832024b975d50080ad624fb7992455bada8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **655.8 KB (655790 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fc79056b4dacc34afd075156e3bf4e0e675119590e90b92861d017be6c513981`

```dockerfile
```

-	Layers:
	-	`sha256:849a2e6016b3ea22893ac805be9c09dd79ed7b3a9443dfaf5d3bbbb6af947506`  
		Last Modified: Tue, 08 Dec 2026 01:25:23 GMT  
		Size: 616.9 KB (616881 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b1a024f8ebd8cfb8d2823bc3f3035bc0cd336b8ab05c4636c222a3e6eee93a6c`  
		Last Modified: Tue, 08 Dec 2026 01:25:23 GMT  
		Size: 38.9 KB (38909 bytes)  
		MIME: application/vnd.in-toto+json

### `postgres:18-alpine3.25` - linux; 386

```console
$ docker pull postgres@sha256:2d23e1828a950d3b8fa98f483f819d564cddbf2fb8f17febe3c85a3dbc1bb7d7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **129.9 MB (129887714 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e66e2ebb8339c20677789cc7b77b05ceb1942f67d0181d78ef90f84f5029467b`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["postgres"]`

```dockerfile
# Fri, 04 Dec 2026 01:22:23 GMT
ADD alpine-minirootfs-3.25.0-x86.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:22:23 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 01:23:50 GMT
RUN set -eux; 	addgroup -g 70 -S postgres; 	adduser -u 70 -S -D -G postgres -H -h /var/lib/postgresql -s /bin/sh postgres; 		install --verbose --directory --owner postgres --group postgres --mode 1777 /var/lib/postgresql; 		install --verbose --directory --owner postgres --group postgres --mode 3777 /run/postgresql # buildkit
# Tue, 08 Dec 2026 01:23:55 GMT
ENV GOSU_VERSION=1.20
# Tue, 08 Dec 2026 01:23:55 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 01:23:55 GMT
ENV LANG=en_US.utf8
# Tue, 08 Dec 2026 01:23:55 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Tue, 08 Dec 2026 01:23:55 GMT
ENV PG_MAJOR=18
# Tue, 08 Dec 2026 01:23:55 GMT
ENV PG_VERSION=18.7
# Tue, 08 Dec 2026 01:23:55 GMT
ENV PG_SHA256=441dfae4280cae3e0425e5f876f80559fb0731c140f1aae22b3e5a54d0411bfd
# Tue, 08 Dec 2026 01:23:55 GMT
ENV DOCKER_PG_LLVM_DEPS=llvm22-dev 		clang22
# Tue, 08 Dec 2026 01:26:50 GMT
RUN set -eux; 		wget -O postgresql.tar.bz2 "https://ftp.postgresql.org/pub/source/v$PG_VERSION/postgresql-$PG_VERSION.tar.bz2"; 	echo "$PG_SHA256 *postgresql.tar.bz2" | sha256sum -c -; 	mkdir -p /usr/src/postgresql; 	tar 		--extract 		--file postgresql.tar.bz2 		--directory /usr/src/postgresql 		--strip-components 1 	; 	rm postgresql.tar.bz2; 		apk add --no-cache --virtual .build-deps 		$DOCKER_PG_LLVM_DEPS 		bison 		coreutils 		dpkg-dev dpkg 		flex 		g++ 		gcc 		krb5-dev 		libc-dev 		libedit-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		openldap-dev 		openssl-dev 		perl-dev 		perl-ipc-run 		perl-utils 		python3-dev 		tcl-dev 		util-linux-dev 		zlib-dev 		icu-dev 		lz4-dev 		zstd-dev 		curl-dev 		liburing-dev 	; 		cd /usr/src/postgresql; 	awk '$1 == "#define" && $2 == "DEFAULT_PGSOCKET_DIR" && $3 == "\"/tmp\"" { $3 = "\"/run/postgresql\""; print; next } { print }' src/include/pg_config_manual.h > src/include/pg_config_manual.h.new; 	grep '/run/postgresql' src/include/pg_config_manual.h.new; 	mv src/include/pg_config_manual.h.new src/include/pg_config_manual.h; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 		export LLVM_CONFIG="/usr/lib/llvm22/bin/llvm-config"; 	export CLANG=clang-22; 		./configure 		--enable-option-checking=fatal 		--build="$gnuArch" 		--enable-integer-datetimes 		--enable-tap-tests 		--disable-rpath 		--with-uuid=e2fs 		--with-pgport=5432 		--with-system-tzdata=/usr/share/zoneinfo 		--prefix=/usr/local 		--with-includes=/usr/local/include 		--with-libraries=/usr/local/lib 		--with-gssapi 		--with-icu 		--with-ldap 		--with-libcurl 		--with-liburing 		--with-libxml 		--with-libxslt 		--with-llvm 		--with-lz4 		--with-openssl 		--with-perl 		--with-python 		--with-tcl 		--with-zstd 	; 	make -j "$(nproc)" world-bin; 	make install-world-bin; 	make -C contrib install; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 			| grep -v -e perl -e python -e tcl 	)"; 	apk add --no-cache --virtual .postgresql-rundeps 		$runDeps 		bash 		tzdata 		zstd 		icu-data-full 		$([ "$(apk --print-arch)" != 'ppc64le' ] && echo 'nss_wrapper') 	; 	apk del --no-network .build-deps; 	cd /; 	rm -rf 		/usr/src/postgresql 		/usr/local/share/doc 		/usr/local/share/man 	; 		postgres --version # buildkit
# Tue, 08 Dec 2026 01:26:50 GMT
RUN set -eux; 	cp -v /usr/local/share/postgresql/postgresql.conf.sample /usr/local/share/postgresql/postgresql.conf.sample.orig; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/local/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/local/share/postgresql/postgresql.conf.sample # buildkit
# Tue, 08 Dec 2026 01:26:50 GMT
ENV PGDATA=/var/lib/postgresql/18/docker
# Tue, 08 Dec 2026 01:26:50 GMT
VOLUME [/var/lib/postgresql]
# Tue, 08 Dec 2026 01:26:50 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 01:26:50 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Tue, 08 Dec 2026 01:26:50 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 01:26:50 GMT
STOPSIGNAL SIGINT
# Tue, 08 Dec 2026 01:26:50 GMT
EXPOSE map[5432/tcp:{}]
# Tue, 08 Dec 2026 01:26:50 GMT
CMD ["postgres"]
```

-	Layers:
	-	`sha256:087fcfd3da7821e5b3b14d6b59db37bd9ab9b54f578dedce1b58bdcd98c5b158`  
		Last Modified: Fri, 04 Dec 2026 01:22:28 GMT  
		Size: 3.7 MB (3693956 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ed5fcbe5e641098b7362e9e70a6e04d86dc638c746e915c439adfa9b41a198ad`  
		Last Modified: Tue, 08 Dec 2026 01:27:08 GMT  
		Size: 1.0 KB (1004 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:91bd8702ad1ce396f4b0081357bcb8232b53857b833c00c36337415cbd2aa819`  
		Last Modified: Tue, 08 Dec 2026 01:27:09 GMT  
		Size: 869.8 KB (869811 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bfb23cc03764bf1fa2608313fade2a174c7199d75e9affa29a67e2931f637d59`  
		Last Modified: Tue, 08 Dec 2026 01:27:08 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:016e65b3ecb4925166ca52703652e6999f1294ab71728cd8e0229d872f6f5354`  
		Last Modified: Tue, 08 Dec 2026 01:27:12 GMT  
		Size: 125.3 MB (125297530 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:01bec8ab173a4f77340727360908df8c1bc8f02d5e23585c4081d8d58c830c6b`  
		Last Modified: Tue, 08 Dec 2026 01:27:10 GMT  
		Size: 19.0 KB (19010 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c607d372853af72c551f4eb4f7c282cc60b8303dd8e89501fa29751df3cb7228`  
		Last Modified: Tue, 08 Dec 2026 01:27:10 GMT  
		Size: 6.1 KB (6104 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a099555220457f23e03d440c575e4c6c079a465ac4b8011662ccd052ef4d27be`  
		Last Modified: Tue, 08 Dec 2026 01:27:10 GMT  
		Size: 183.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:18-alpine3.25` - unknown; unknown

```console
$ docker pull postgres@sha256:0a2ed0bfd2e921ad8d8d0e8818c849ed3ff25e069bc7607afcddbc37b4271d36
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **656.1 KB (656138 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d58845899ae33f1ac7d193445906767b369ab04b93b1ea5977683b61e4cc48d7`

```dockerfile
```

-	Layers:
	-	`sha256:fde459084fcc3a71320a74d9e6646b65f7a9ece2ec714d31e1f7947e5acfdc0f`  
		Last Modified: Tue, 08 Dec 2026 01:27:09 GMT  
		Size: 617.5 KB (617450 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ac3297bbfffafdd11abf63cc7af35c9af3c20b0aa9a0cb3c88ff3fb31818e51e`  
		Last Modified: Tue, 08 Dec 2026 01:27:08 GMT  
		Size: 38.7 KB (38688 bytes)  
		MIME: application/vnd.in-toto+json

### `postgres:18-alpine3.25` - linux; ppc64le

```console
$ docker pull postgres@sha256:ca0b63681435cbb270c7a2de166e0e20d02aed8b760507debca0402624aaecc3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **125.6 MB (125602925 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1da329ea92bf9cd8e03dfcea0eab9dd1dc0fe78dc359ae9056643b43c963c02e`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["postgres"]`

```dockerfile
# Fri, 04 Dec 2026 01:46:28 GMT
ADD alpine-minirootfs-3.25.0-ppc64le.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:46:28 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 05:07:11 GMT
RUN set -eux; 	addgroup -g 70 -S postgres; 	adduser -u 70 -S -D -G postgres -H -h /var/lib/postgresql -s /bin/sh postgres; 		install --verbose --directory --owner postgres --group postgres --mode 1777 /var/lib/postgresql; 		install --verbose --directory --owner postgres --group postgres --mode 3777 /run/postgresql # buildkit
# Tue, 08 Dec 2026 05:07:17 GMT
ENV GOSU_VERSION=1.20
# Tue, 08 Dec 2026 05:07:17 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 05:07:17 GMT
ENV LANG=en_US.utf8
# Tue, 08 Dec 2026 05:07:17 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Tue, 08 Dec 2026 05:07:17 GMT
ENV PG_MAJOR=18
# Tue, 08 Dec 2026 05:07:17 GMT
ENV PG_VERSION=18.7
# Tue, 08 Dec 2026 05:07:17 GMT
ENV PG_SHA256=441dfae4280cae3e0425e5f876f80559fb0731c140f1aae22b3e5a54d0411bfd
# Tue, 08 Dec 2026 05:07:17 GMT
ENV DOCKER_PG_LLVM_DEPS=llvm22-dev 		clang22
# Tue, 08 Dec 2026 05:16:20 GMT
RUN set -eux; 		wget -O postgresql.tar.bz2 "https://ftp.postgresql.org/pub/source/v$PG_VERSION/postgresql-$PG_VERSION.tar.bz2"; 	echo "$PG_SHA256 *postgresql.tar.bz2" | sha256sum -c -; 	mkdir -p /usr/src/postgresql; 	tar 		--extract 		--file postgresql.tar.bz2 		--directory /usr/src/postgresql 		--strip-components 1 	; 	rm postgresql.tar.bz2; 		apk add --no-cache --virtual .build-deps 		$DOCKER_PG_LLVM_DEPS 		bison 		coreutils 		dpkg-dev dpkg 		flex 		g++ 		gcc 		krb5-dev 		libc-dev 		libedit-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		openldap-dev 		openssl-dev 		perl-dev 		perl-ipc-run 		perl-utils 		python3-dev 		tcl-dev 		util-linux-dev 		zlib-dev 		icu-dev 		lz4-dev 		zstd-dev 		curl-dev 		liburing-dev 	; 		cd /usr/src/postgresql; 	awk '$1 == "#define" && $2 == "DEFAULT_PGSOCKET_DIR" && $3 == "\"/tmp\"" { $3 = "\"/run/postgresql\""; print; next } { print }' src/include/pg_config_manual.h > src/include/pg_config_manual.h.new; 	grep '/run/postgresql' src/include/pg_config_manual.h.new; 	mv src/include/pg_config_manual.h.new src/include/pg_config_manual.h; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 		export LLVM_CONFIG="/usr/lib/llvm22/bin/llvm-config"; 	export CLANG=clang-22; 		./configure 		--enable-option-checking=fatal 		--build="$gnuArch" 		--enable-integer-datetimes 		--enable-tap-tests 		--disable-rpath 		--with-uuid=e2fs 		--with-pgport=5432 		--with-system-tzdata=/usr/share/zoneinfo 		--prefix=/usr/local 		--with-includes=/usr/local/include 		--with-libraries=/usr/local/lib 		--with-gssapi 		--with-icu 		--with-ldap 		--with-libcurl 		--with-liburing 		--with-libxml 		--with-libxslt 		--with-llvm 		--with-lz4 		--with-openssl 		--with-perl 		--with-python 		--with-tcl 		--with-zstd 	; 	make -j "$(nproc)" world-bin; 	make install-world-bin; 	make -C contrib install; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 			| grep -v -e perl -e python -e tcl 	)"; 	apk add --no-cache --virtual .postgresql-rundeps 		$runDeps 		bash 		tzdata 		zstd 		icu-data-full 		$([ "$(apk --print-arch)" != 'ppc64le' ] && echo 'nss_wrapper') 	; 	apk del --no-network .build-deps; 	cd /; 	rm -rf 		/usr/src/postgresql 		/usr/local/share/doc 		/usr/local/share/man 	; 		postgres --version # buildkit
# Tue, 08 Dec 2026 05:16:20 GMT
RUN set -eux; 	cp -v /usr/local/share/postgresql/postgresql.conf.sample /usr/local/share/postgresql/postgresql.conf.sample.orig; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/local/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/local/share/postgresql/postgresql.conf.sample # buildkit
# Tue, 08 Dec 2026 05:16:20 GMT
ENV PGDATA=/var/lib/postgresql/18/docker
# Tue, 08 Dec 2026 05:16:20 GMT
VOLUME [/var/lib/postgresql]
# Tue, 08 Dec 2026 05:16:22 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 05:16:22 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Tue, 08 Dec 2026 05:16:22 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 05:16:22 GMT
STOPSIGNAL SIGINT
# Tue, 08 Dec 2026 05:16:22 GMT
EXPOSE map[5432/tcp:{}]
# Tue, 08 Dec 2026 05:16:22 GMT
CMD ["postgres"]
```

-	Layers:
	-	`sha256:27566861a3922d00c54c643ab0ecde690b5e51cfc5481300eed1d56fdbc4a6d9`  
		Last Modified: Fri, 04 Dec 2026 01:46:40 GMT  
		Size: 3.8 MB (3837217 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e3f9dff9a67810cefe068758f47ae7cf9930cd9a87576240f9268477416692c0`  
		Last Modified: Tue, 08 Dec 2026 05:12:10 GMT  
		Size: 1.0 KB (1002 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9302544eb3a1208745e41f22f1db2829fc2a38a27d4fd3b41cef28640afa7044`  
		Last Modified: Tue, 08 Dec 2026 05:12:10 GMT  
		Size: 858.0 KB (858000 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9ed8821e8fd5025e2b2b8634e4acb10b1e7a695625f34acdf44c8d2a443738b0`  
		Last Modified: Tue, 08 Dec 2026 05:12:10 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b6880de69572ef36d1cb9ea5b0085f1b18712d7540e6ab9f3778e47d46d35fd9`  
		Last Modified: Tue, 08 Dec 2026 05:17:01 GMT  
		Size: 120.9 MB (120881285 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:877d1d82a49aa923f8b4a4f73a03e648ca8b64bfe10a294a921d847235a42e81`  
		Last Modified: Tue, 08 Dec 2026 05:16:58 GMT  
		Size: 19.0 KB (19012 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98283da74b55e615020696c98439a1ba61db8eaef856c2aca562df8650381f02`  
		Last Modified: Tue, 08 Dec 2026 05:16:58 GMT  
		Size: 6.1 KB (6108 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48699af5fbbf5526819ca1b8f4188d0d9e951af4a87a157dcb18a275d5b22510`  
		Last Modified: Tue, 08 Dec 2026 05:16:58 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:18-alpine3.25` - unknown; unknown

```console
$ docker pull postgres@sha256:7bc8fd925337a9f21aabe8cb59a02bae75be1d4f0930da7ed6a9a10bdd6e685c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **654.0 KB (653980 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3f141420f7213f9b34ea980be2a11f0a896226b4b9075f809142b25ed72d81b2`

```dockerfile
```

-	Layers:
	-	`sha256:52602aca5add21df93c32704b6259a0cf0d8e3b868074746edc6e6b081129a07`  
		Last Modified: Tue, 08 Dec 2026 05:16:58 GMT  
		Size: 615.2 KB (615196 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9ada1f8f4a3a839f2222420d47c3eba1f4c7d2e1f006ec0adad162031303b14d`  
		Last Modified: Tue, 08 Dec 2026 05:16:58 GMT  
		Size: 38.8 KB (38784 bytes)  
		MIME: application/vnd.in-toto+json

### `postgres:18-alpine3.25` - linux; riscv64

```console
$ docker pull postgres@sha256:da833bb5646391cb24dc091abe4f791596b1fb824a8f07541ad9c99392ecd995
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **125.6 MB (125643530 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c7b1819fef64f3186577d6173e1fc4a3ca34c92258b059d5719ee620b6e0560f`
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
ENV PG_MAJOR=18
# Thu, 10 Dec 2026 12:52:24 GMT
ENV PG_VERSION=18.7
# Thu, 10 Dec 2026 12:52:24 GMT
ENV PG_SHA256=441dfae4280cae3e0425e5f876f80559fb0731c140f1aae22b3e5a54d0411bfd
# Thu, 10 Dec 2026 12:52:24 GMT
ENV DOCKER_PG_LLVM_DEPS=llvm22-dev 		clang22
# Thu, 10 Dec 2026 15:44:47 GMT
RUN set -eux; 		wget -O postgresql.tar.bz2 "https://ftp.postgresql.org/pub/source/v$PG_VERSION/postgresql-$PG_VERSION.tar.bz2"; 	echo "$PG_SHA256 *postgresql.tar.bz2" | sha256sum -c -; 	mkdir -p /usr/src/postgresql; 	tar 		--extract 		--file postgresql.tar.bz2 		--directory /usr/src/postgresql 		--strip-components 1 	; 	rm postgresql.tar.bz2; 		apk add --no-cache --virtual .build-deps 		$DOCKER_PG_LLVM_DEPS 		bison 		coreutils 		dpkg-dev dpkg 		flex 		g++ 		gcc 		krb5-dev 		libc-dev 		libedit-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		openldap-dev 		openssl-dev 		perl-dev 		perl-ipc-run 		perl-utils 		python3-dev 		tcl-dev 		util-linux-dev 		zlib-dev 		icu-dev 		lz4-dev 		zstd-dev 		curl-dev 		liburing-dev 	; 		cd /usr/src/postgresql; 	awk '$1 == "#define" && $2 == "DEFAULT_PGSOCKET_DIR" && $3 == "\"/tmp\"" { $3 = "\"/run/postgresql\""; print; next } { print }' src/include/pg_config_manual.h > src/include/pg_config_manual.h.new; 	grep '/run/postgresql' src/include/pg_config_manual.h.new; 	mv src/include/pg_config_manual.h.new src/include/pg_config_manual.h; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 		export LLVM_CONFIG="/usr/lib/llvm22/bin/llvm-config"; 	export CLANG=clang-22; 		./configure 		--enable-option-checking=fatal 		--build="$gnuArch" 		--enable-integer-datetimes 		--enable-tap-tests 		--disable-rpath 		--with-uuid=e2fs 		--with-pgport=5432 		--with-system-tzdata=/usr/share/zoneinfo 		--prefix=/usr/local 		--with-includes=/usr/local/include 		--with-libraries=/usr/local/lib 		--with-gssapi 		--with-icu 		--with-ldap 		--with-libcurl 		--with-liburing 		--with-libxml 		--with-libxslt 		--with-llvm 		--with-lz4 		--with-openssl 		--with-perl 		--with-python 		--with-tcl 		--with-zstd 	; 	make -j "$(nproc)" world-bin; 	make install-world-bin; 	make -C contrib install; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 			| grep -v -e perl -e python -e tcl 	)"; 	apk add --no-cache --virtual .postgresql-rundeps 		$runDeps 		bash 		tzdata 		zstd 		icu-data-full 		$([ "$(apk --print-arch)" != 'ppc64le' ] && echo 'nss_wrapper') 	; 	apk del --no-network .build-deps; 	cd /; 	rm -rf 		/usr/src/postgresql 		/usr/local/share/doc 		/usr/local/share/man 	; 		postgres --version # buildkit
# Thu, 10 Dec 2026 15:44:47 GMT
RUN set -eux; 	cp -v /usr/local/share/postgresql/postgresql.conf.sample /usr/local/share/postgresql/postgresql.conf.sample.orig; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/local/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/local/share/postgresql/postgresql.conf.sample # buildkit
# Thu, 10 Dec 2026 15:44:47 GMT
ENV PGDATA=/var/lib/postgresql/18/docker
# Thu, 10 Dec 2026 15:44:47 GMT
VOLUME [/var/lib/postgresql]
# Thu, 10 Dec 2026 15:44:47 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Thu, 10 Dec 2026 15:44:48 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Thu, 10 Dec 2026 15:44:48 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 10 Dec 2026 15:44:48 GMT
STOPSIGNAL SIGINT
# Thu, 10 Dec 2026 15:44:48 GMT
EXPOSE map[5432/tcp:{}]
# Thu, 10 Dec 2026 15:44:48 GMT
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
	-	`sha256:3c93c83f46f8c688d16823a1dd9f7dc6cb932ea1d75c05fad10dbc018d1d2940`  
		Last Modified: Thu, 10 Dec 2026 15:48:21 GMT  
		Size: 121.2 MB (121175625 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7edf3c04e46c28e2d57cea893118471adfbddce2f48c24648840d3e1d4ad8b8f`  
		Last Modified: Thu, 10 Dec 2026 15:48:03 GMT  
		Size: 19.0 KB (19016 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6ec0707f09ec7db18cc083150934fbf27e47cebe5e4544bd773da3fb0ee4c244`  
		Last Modified: Thu, 10 Dec 2026 15:48:03 GMT  
		Size: 6.1 KB (6107 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:892ae47e9d879f977fbbee5f746061eb394c9ef12b6075e1b8398265d52ca6fe`  
		Last Modified: Thu, 10 Dec 2026 15:48:03 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:18-alpine3.25` - unknown; unknown

```console
$ docker pull postgres@sha256:902fe0f3316d969b24ba21401a45a9d93858274a8cf1b54f8cafcebd8c36840a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **655.6 KB (655638 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7cd3fab7eacaf63e534d25e671576d115f2add749476888314fc4dc2e50fb880`

```dockerfile
```

-	Layers:
	-	`sha256:2b2b2fa7a3bdacadfded2ab4890e96240f60fb5ea6e76bce0b380093dc34fd1c`  
		Last Modified: Thu, 10 Dec 2026 15:48:03 GMT  
		Size: 616.9 KB (616854 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5de8e3a0fe9ab82d9e9280aefc5434ff615d8000cf61f7fb7b3cdcb874b54aa8`  
		Last Modified: Thu, 10 Dec 2026 15:48:02 GMT  
		Size: 38.8 KB (38784 bytes)  
		MIME: application/vnd.in-toto+json

### `postgres:18-alpine3.25` - linux; s390x

```console
$ docker pull postgres@sha256:e15a12ac141acb4e40112d57813f9c365e965edaf998301d9aa6bd34ca92ee8f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **129.4 MB (129358861 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bdeedc03e1b940cd195334a709844aa1383b856e43fbb8ab1283ae6117a6eca1`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["postgres"]`

```dockerfile
# Fri, 04 Dec 2026 02:02:01 GMT
ADD alpine-minirootfs-3.25.0-s390x.tar.gz / # buildkit
# Fri, 04 Dec 2026 02:02:01 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 02:02:08 GMT
RUN set -eux; 	addgroup -g 70 -S postgres; 	adduser -u 70 -S -D -G postgres -H -h /var/lib/postgresql -s /bin/sh postgres; 		install --verbose --directory --owner postgres --group postgres --mode 1777 /var/lib/postgresql; 		install --verbose --directory --owner postgres --group postgres --mode 3777 /run/postgresql # buildkit
# Tue, 08 Dec 2026 02:02:13 GMT
ENV GOSU_VERSION=1.20
# Tue, 08 Dec 2026 02:02:13 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 02:02:13 GMT
ENV LANG=en_US.utf8
# Tue, 08 Dec 2026 02:02:14 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Tue, 08 Dec 2026 02:02:14 GMT
ENV PG_MAJOR=18
# Tue, 08 Dec 2026 02:02:14 GMT
ENV PG_VERSION=18.7
# Tue, 08 Dec 2026 02:02:14 GMT
ENV PG_SHA256=441dfae4280cae3e0425e5f876f80559fb0731c140f1aae22b3e5a54d0411bfd
# Tue, 08 Dec 2026 02:02:14 GMT
ENV DOCKER_PG_LLVM_DEPS=llvm22-dev 		clang22
# Tue, 08 Dec 2026 02:06:48 GMT
RUN set -eux; 		wget -O postgresql.tar.bz2 "https://ftp.postgresql.org/pub/source/v$PG_VERSION/postgresql-$PG_VERSION.tar.bz2"; 	echo "$PG_SHA256 *postgresql.tar.bz2" | sha256sum -c -; 	mkdir -p /usr/src/postgresql; 	tar 		--extract 		--file postgresql.tar.bz2 		--directory /usr/src/postgresql 		--strip-components 1 	; 	rm postgresql.tar.bz2; 		apk add --no-cache --virtual .build-deps 		$DOCKER_PG_LLVM_DEPS 		bison 		coreutils 		dpkg-dev dpkg 		flex 		g++ 		gcc 		krb5-dev 		libc-dev 		libedit-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		openldap-dev 		openssl-dev 		perl-dev 		perl-ipc-run 		perl-utils 		python3-dev 		tcl-dev 		util-linux-dev 		zlib-dev 		icu-dev 		lz4-dev 		zstd-dev 		curl-dev 		liburing-dev 	; 		cd /usr/src/postgresql; 	awk '$1 == "#define" && $2 == "DEFAULT_PGSOCKET_DIR" && $3 == "\"/tmp\"" { $3 = "\"/run/postgresql\""; print; next } { print }' src/include/pg_config_manual.h > src/include/pg_config_manual.h.new; 	grep '/run/postgresql' src/include/pg_config_manual.h.new; 	mv src/include/pg_config_manual.h.new src/include/pg_config_manual.h; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 		export LLVM_CONFIG="/usr/lib/llvm22/bin/llvm-config"; 	export CLANG=clang-22; 		./configure 		--enable-option-checking=fatal 		--build="$gnuArch" 		--enable-integer-datetimes 		--enable-tap-tests 		--disable-rpath 		--with-uuid=e2fs 		--with-pgport=5432 		--with-system-tzdata=/usr/share/zoneinfo 		--prefix=/usr/local 		--with-includes=/usr/local/include 		--with-libraries=/usr/local/lib 		--with-gssapi 		--with-icu 		--with-ldap 		--with-libcurl 		--with-liburing 		--with-libxml 		--with-libxslt 		--with-llvm 		--with-lz4 		--with-openssl 		--with-perl 		--with-python 		--with-tcl 		--with-zstd 	; 	make -j "$(nproc)" world-bin; 	make install-world-bin; 	make -C contrib install; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 			| grep -v -e perl -e python -e tcl 	)"; 	apk add --no-cache --virtual .postgresql-rundeps 		$runDeps 		bash 		tzdata 		zstd 		icu-data-full 		$([ "$(apk --print-arch)" != 'ppc64le' ] && echo 'nss_wrapper') 	; 	apk del --no-network .build-deps; 	cd /; 	rm -rf 		/usr/src/postgresql 		/usr/local/share/doc 		/usr/local/share/man 	; 		postgres --version # buildkit
# Tue, 08 Dec 2026 02:06:51 GMT
RUN set -eux; 	cp -v /usr/local/share/postgresql/postgresql.conf.sample /usr/local/share/postgresql/postgresql.conf.sample.orig; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/local/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/local/share/postgresql/postgresql.conf.sample # buildkit
# Tue, 08 Dec 2026 02:06:51 GMT
ENV PGDATA=/var/lib/postgresql/18/docker
# Tue, 08 Dec 2026 02:06:51 GMT
VOLUME [/var/lib/postgresql]
# Tue, 08 Dec 2026 02:06:53 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 02:06:55 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Tue, 08 Dec 2026 02:06:55 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 02:06:55 GMT
STOPSIGNAL SIGINT
# Tue, 08 Dec 2026 02:06:55 GMT
EXPOSE map[5432/tcp:{}]
# Tue, 08 Dec 2026 02:06:55 GMT
CMD ["postgres"]
```

-	Layers:
	-	`sha256:678dd8ae712dc370f8fc08deb563042dd55cacf36703086c9c76cd928e23b4f2`  
		Last Modified: Fri, 04 Dec 2026 02:02:55 GMT  
		Size: 3.7 MB (3729409 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:39d1bb7b9234f34de856ffe1ee68bcf38513c221abe4713c4b5e0ce529784fd1`  
		Last Modified: Tue, 08 Dec 2026 02:07:56 GMT  
		Size: 1.0 KB (1002 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:027be587cd2ce0e2bb8e51ead661f4d23fc856982290864cbef100369b739448`  
		Last Modified: Tue, 08 Dec 2026 02:07:56 GMT  
		Size: 875.3 KB (875344 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:89d1ddf2d7d622aec93bb1fb1a053a0d983962457d67601e71dec1d63159457f`  
		Last Modified: Tue, 08 Dec 2026 02:07:56 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:84f3051b54a32e128bba5b33a9b70f2a008e14fca0357bf921c26e9752b196de`  
		Last Modified: Tue, 08 Dec 2026 02:08:02 GMT  
		Size: 124.7 MB (124727679 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f89a822030eafeb8353fbf1a6eb8b77304587ac2b20f821d8bdc13d4e57e6d1c`  
		Last Modified: Tue, 08 Dec 2026 02:07:58 GMT  
		Size: 19.0 KB (19019 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:157f9d63205a300674b2c0077514f4b9a7bb9e0c3f94d82cdfc7b028f4b48111`  
		Last Modified: Tue, 08 Dec 2026 02:07:58 GMT  
		Size: 6.1 KB (6108 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cd1f54a7ea143eb66d5b6ced6c1cc66829b91909504f7689ae19e2c09d692f8b`  
		Last Modified: Tue, 08 Dec 2026 02:07:58 GMT  
		Size: 184.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:18-alpine3.25` - unknown; unknown

```console
$ docker pull postgres@sha256:b412ff6bb0d30490928bce32a5007c1ca8dad5c13a721841e620adf3470ed646
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **655.6 KB (655554 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0ded5182ac318eb6c8c5aa83037ffbc152b232d6a46c5e23eb977fbdfb79f8b8`

```dockerfile
```

-	Layers:
	-	`sha256:d9cb7dc51d1ebb29665430f8a5917b0d524c70a50e3c91842bdd20cf6f53b1a2`  
		Last Modified: Tue, 08 Dec 2026 02:07:56 GMT  
		Size: 616.8 KB (616824 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2293a825ab94c3a4d33ae08b2b070960328842af59f2842cf07c23b1b63737ee`  
		Last Modified: Tue, 08 Dec 2026 02:07:56 GMT  
		Size: 38.7 KB (38730 bytes)  
		MIME: application/vnd.in-toto+json
