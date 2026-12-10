## `postgres:19-alpine3.25`

```console
$ docker pull postgres@sha256:5ff02674c0b20dbb699e58729e56619dec69c9f3f691f303b629c0326f552c89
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
$ docker pull postgres@sha256:376cef3def623f3602935ddaa9895ed1058dab82d1e62723818fa2b98c0945fe
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **124.0 MB (124042352 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d317674043362db806463a132ca3ab25bb5ce047602aa601768eb8cb8240d9db`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["postgres"]`

```dockerfile
# Fri, 04 Dec 2026 01:25:37 GMT
ADD alpine-minirootfs-3.25.0-x86_64.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:25:37 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 01:18:55 GMT
RUN set -eux; 	addgroup -g 70 -S postgres; 	adduser -u 70 -S -D -G postgres -H -h /var/lib/postgresql -s /bin/sh postgres; 		install --verbose --directory --owner postgres --group postgres --mode 1777 /var/lib/postgresql; 		install --verbose --directory --owner postgres --group postgres --mode 3777 /run/postgresql # buildkit
# Tue, 08 Dec 2026 01:18:58 GMT
ENV GOSU_VERSION=1.20
# Tue, 08 Dec 2026 01:18:58 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 01:18:58 GMT
ENV LANG=en_US.utf8
# Tue, 08 Dec 2026 01:18:58 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Tue, 08 Dec 2026 01:18:58 GMT
ENV PG_MAJOR=19
# Tue, 08 Dec 2026 01:18:58 GMT
ENV PG_VERSION=19.0
# Tue, 08 Dec 2026 01:18:58 GMT
ENV PG_SHA256=a89fd70efbad6a08c7dbed8d4872e3af30170d9e5ca9dc7906523be95b4e692d
# Tue, 08 Dec 2026 01:18:58 GMT
ENV DOCKER_PG_LLVM_DEPS=llvm22-dev 		clang22
# Tue, 08 Dec 2026 01:21:14 GMT
RUN set -eux; 		wget -O postgresql.tar.bz2 "https://ftp.postgresql.org/pub/source/v$PG_VERSION/postgresql-$PG_VERSION.tar.bz2"; 	echo "$PG_SHA256 *postgresql.tar.bz2" | sha256sum -c -; 	mkdir -p /usr/src/postgresql; 	tar 		--extract 		--file postgresql.tar.bz2 		--directory /usr/src/postgresql 		--strip-components 1 	; 	rm postgresql.tar.bz2; 		apk add --no-cache --virtual .build-deps 		$DOCKER_PG_LLVM_DEPS 		bison 		coreutils 		dpkg-dev dpkg 		flex 		g++ 		gcc 		krb5-dev 		libc-dev 		libedit-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		openldap-dev 		openssl-dev 		perl-dev 		perl-ipc-run 		perl-utils 		python3-dev 		tcl-dev 		util-linux-dev 		zlib-dev 		icu-dev 		lz4-dev 		zstd-dev 		curl-dev 		liburing-dev 	; 		cd /usr/src/postgresql; 	awk '$1 == "#define" && $2 == "DEFAULT_PGSOCKET_DIR" && $3 == "\"/tmp\"" { $3 = "\"/run/postgresql\""; print; next } { print }' src/include/pg_config_manual.h > src/include/pg_config_manual.h.new; 	grep '/run/postgresql' src/include/pg_config_manual.h.new; 	mv src/include/pg_config_manual.h.new src/include/pg_config_manual.h; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 		export LLVM_CONFIG="/usr/lib/llvm22/bin/llvm-config"; 	export CLANG=clang-22; 		./configure 		--enable-option-checking=fatal 		--build="$gnuArch" 		--enable-integer-datetimes 		--enable-tap-tests 		--disable-rpath 		--with-uuid=e2fs 		--with-pgport=5432 		--with-system-tzdata=/usr/share/zoneinfo 		--prefix=/usr/local 		--with-includes=/usr/local/include 		--with-libraries=/usr/local/lib 		--with-gssapi 		--with-icu 		--with-ldap 		--with-libcurl 		--with-liburing 		--with-libxml 		--with-libxslt 		--with-llvm 		--with-lz4 		--with-openssl 		--with-perl 		--with-python 		--with-tcl 		--with-zstd 	; 	make -j "$(nproc)" world-bin; 	make install-world-bin; 	make -C contrib install; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 			| grep -v -e perl -e python -e tcl 	)"; 	apk add --no-cache --virtual .postgresql-rundeps 		$runDeps 		bash 		tzdata 		zstd 		icu-data-full 		$([ "$(apk --print-arch)" != 'ppc64le' ] && echo 'nss_wrapper') 	; 	apk del --no-network .build-deps; 	cd /; 	rm -rf 		/usr/src/postgresql 		/usr/local/share/doc 		/usr/local/share/man 	; 		postgres --version # buildkit
# Tue, 08 Dec 2026 01:21:14 GMT
RUN set -eux; 	cp -v /usr/local/share/postgresql/postgresql.conf.sample /usr/local/share/postgresql/postgresql.conf.sample.orig; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/local/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/local/share/postgresql/postgresql.conf.sample # buildkit
# Tue, 08 Dec 2026 01:21:14 GMT
ENV PGDATA=/var/lib/postgresql/19/docker
# Tue, 08 Dec 2026 01:21:14 GMT
VOLUME [/var/lib/postgresql]
# Tue, 08 Dec 2026 01:21:14 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 01:21:14 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Tue, 08 Dec 2026 01:21:14 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 01:21:14 GMT
STOPSIGNAL SIGINT
# Tue, 08 Dec 2026 01:21:14 GMT
EXPOSE map[5432/tcp:{}]
# Tue, 08 Dec 2026 01:21:14 GMT
CMD ["postgres"]
```

-	Layers:
	-	`sha256:916b0eb93fdee80c2fba4dbe91e5d1bec47c7d8424a3a15ad7f7526b3032a30b`  
		Last Modified: Fri, 04 Dec 2026 01:25:41 GMT  
		Size: 3.9 MB (3870084 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:58f6dedabe149dbfbd653af1f0b07af3f5531b500e18cf050f2cae6e52c3567e`  
		Last Modified: Tue, 08 Dec 2026 01:21:30 GMT  
		Size: 1.0 KB (1001 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1c9327909fde72283dcf993b50d5b99bc42b5fdadaa81af003b691fdea27da36`  
		Last Modified: Tue, 08 Dec 2026 01:21:30 GMT  
		Size: 901.1 KB (901071 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ea99f87c29cad2fb57f2da77e25c006ebc5611b79e0fd84bd2468ef581626cae`  
		Last Modified: Tue, 08 Dec 2026 01:21:29 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:80489d8247b24b780e0e69998bd50eb6ad0678cbcb17fdaedb7cfaeadf222267`  
		Last Modified: Tue, 08 Dec 2026 01:21:32 GMT  
		Size: 119.2 MB (119242592 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a637a6a0cb652ce763d7184f13d76d2d8104591704f987a81eb949537ee9602f`  
		Last Modified: Tue, 08 Dec 2026 01:21:31 GMT  
		Size: 21.2 KB (21195 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6e745b61bc35b9eb8e51074b3b71e5b397bbe7ed964f048af5a0d32f8c73d665`  
		Last Modified: Tue, 08 Dec 2026 01:21:31 GMT  
		Size: 6.1 KB (6107 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3cb9ff60cc9d8b3034f096d9e85d82ebf254e149063a447abdaa2e901c028385`  
		Last Modified: Tue, 08 Dec 2026 01:21:31 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:19-alpine3.25` - unknown; unknown

```console
$ docker pull postgres@sha256:253ce2030e40f8cf51053391a22e4617a26356f81244731d96ad6c8bc1c858fb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **657.4 KB (657429 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6fb9059d1c821ad59b202976ac9157b500c1e1428ceaabc694b4afb95fa9e666`

```dockerfile
```

-	Layers:
	-	`sha256:f015227543e72ac7179b41560d6f96698a800f16e8b68de4df712f8ce6e13bb3`  
		Last Modified: Tue, 08 Dec 2026 01:21:30 GMT  
		Size: 618.1 KB (618087 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2d4fc6b699d92cefc8867ec8784e526c7ffbbc22f8089fb71419990e6faffd5a`  
		Last Modified: Tue, 08 Dec 2026 01:21:29 GMT  
		Size: 39.3 KB (39342 bytes)  
		MIME: application/vnd.in-toto+json

### `postgres:19-alpine3.25` - linux; arm variant v6

```console
$ docker pull postgres@sha256:9453ba8bcc60ab5412d6bbd40978dc68058fdb0ecff2f57d0d4a62e0ec86e467
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **120.2 MB (120183311 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8aa6a8ab3429ddfc409f3dac3b6afe6c7dd451df570be337c24e9cd29b49983a`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["postgres"]`

```dockerfile
# Fri, 04 Dec 2026 01:22:38 GMT
ADD alpine-minirootfs-3.25.0-armhf.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:22:38 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 01:33:19 GMT
RUN set -eux; 	addgroup -g 70 -S postgres; 	adduser -u 70 -S -D -G postgres -H -h /var/lib/postgresql -s /bin/sh postgres; 		install --verbose --directory --owner postgres --group postgres --mode 1777 /var/lib/postgresql; 		install --verbose --directory --owner postgres --group postgres --mode 3777 /run/postgresql # buildkit
# Tue, 08 Dec 2026 01:33:23 GMT
ENV GOSU_VERSION=1.20
# Tue, 08 Dec 2026 01:33:23 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 01:33:23 GMT
ENV LANG=en_US.utf8
# Tue, 08 Dec 2026 01:33:23 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Tue, 08 Dec 2026 01:33:23 GMT
ENV PG_MAJOR=19
# Tue, 08 Dec 2026 01:33:23 GMT
ENV PG_VERSION=19.0
# Tue, 08 Dec 2026 01:33:23 GMT
ENV PG_SHA256=a89fd70efbad6a08c7dbed8d4872e3af30170d9e5ca9dc7906523be95b4e692d
# Tue, 08 Dec 2026 01:33:23 GMT
ENV DOCKER_PG_LLVM_DEPS=llvm22-dev 		clang22
# Tue, 08 Dec 2026 01:36:24 GMT
RUN set -eux; 		wget -O postgresql.tar.bz2 "https://ftp.postgresql.org/pub/source/v$PG_VERSION/postgresql-$PG_VERSION.tar.bz2"; 	echo "$PG_SHA256 *postgresql.tar.bz2" | sha256sum -c -; 	mkdir -p /usr/src/postgresql; 	tar 		--extract 		--file postgresql.tar.bz2 		--directory /usr/src/postgresql 		--strip-components 1 	; 	rm postgresql.tar.bz2; 		apk add --no-cache --virtual .build-deps 		$DOCKER_PG_LLVM_DEPS 		bison 		coreutils 		dpkg-dev dpkg 		flex 		g++ 		gcc 		krb5-dev 		libc-dev 		libedit-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		openldap-dev 		openssl-dev 		perl-dev 		perl-ipc-run 		perl-utils 		python3-dev 		tcl-dev 		util-linux-dev 		zlib-dev 		icu-dev 		lz4-dev 		zstd-dev 		curl-dev 		liburing-dev 	; 		cd /usr/src/postgresql; 	awk '$1 == "#define" && $2 == "DEFAULT_PGSOCKET_DIR" && $3 == "\"/tmp\"" { $3 = "\"/run/postgresql\""; print; next } { print }' src/include/pg_config_manual.h > src/include/pg_config_manual.h.new; 	grep '/run/postgresql' src/include/pg_config_manual.h.new; 	mv src/include/pg_config_manual.h.new src/include/pg_config_manual.h; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 		export LLVM_CONFIG="/usr/lib/llvm22/bin/llvm-config"; 	export CLANG=clang-22; 		./configure 		--enable-option-checking=fatal 		--build="$gnuArch" 		--enable-integer-datetimes 		--enable-tap-tests 		--disable-rpath 		--with-uuid=e2fs 		--with-pgport=5432 		--with-system-tzdata=/usr/share/zoneinfo 		--prefix=/usr/local 		--with-includes=/usr/local/include 		--with-libraries=/usr/local/lib 		--with-gssapi 		--with-icu 		--with-ldap 		--with-libcurl 		--with-liburing 		--with-libxml 		--with-libxslt 		--with-llvm 		--with-lz4 		--with-openssl 		--with-perl 		--with-python 		--with-tcl 		--with-zstd 	; 	make -j "$(nproc)" world-bin; 	make install-world-bin; 	make -C contrib install; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 			| grep -v -e perl -e python -e tcl 	)"; 	apk add --no-cache --virtual .postgresql-rundeps 		$runDeps 		bash 		tzdata 		zstd 		icu-data-full 		$([ "$(apk --print-arch)" != 'ppc64le' ] && echo 'nss_wrapper') 	; 	apk del --no-network .build-deps; 	cd /; 	rm -rf 		/usr/src/postgresql 		/usr/local/share/doc 		/usr/local/share/man 	; 		postgres --version # buildkit
# Tue, 08 Dec 2026 01:36:24 GMT
RUN set -eux; 	cp -v /usr/local/share/postgresql/postgresql.conf.sample /usr/local/share/postgresql/postgresql.conf.sample.orig; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/local/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/local/share/postgresql/postgresql.conf.sample # buildkit
# Tue, 08 Dec 2026 01:36:24 GMT
ENV PGDATA=/var/lib/postgresql/19/docker
# Tue, 08 Dec 2026 01:36:24 GMT
VOLUME [/var/lib/postgresql]
# Tue, 08 Dec 2026 01:36:24 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 01:36:24 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Tue, 08 Dec 2026 01:36:24 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 01:36:24 GMT
STOPSIGNAL SIGINT
# Tue, 08 Dec 2026 01:36:24 GMT
EXPOSE map[5432/tcp:{}]
# Tue, 08 Dec 2026 01:36:24 GMT
CMD ["postgres"]
```

-	Layers:
	-	`sha256:7826fd8f57d624bd9b2c5e0fc03978dd2a7b652f7faa676b6e31f9c9e5e50bc8`  
		Last Modified: Fri, 04 Dec 2026 01:22:42 GMT  
		Size: 3.6 MB (3578204 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b255304dd87ad3d2e0163741f3c366d5eb06c8318f2330f71b3bc74e6d92ceea`  
		Last Modified: Tue, 08 Dec 2026 01:36:38 GMT  
		Size: 1.0 KB (1003 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:02069f7d3eb960d5a1f89a3a306d7ba66c25dc105cf7d1b03ff8095fada42daf`  
		Last Modified: Tue, 08 Dec 2026 01:36:37 GMT  
		Size: 865.4 KB (865395 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1271250687e04a7ab9ce7b761a656db915f29569ce94f79e7f65fef28dcf6431`  
		Last Modified: Tue, 08 Dec 2026 01:36:38 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e8a4694d7f13e3201f516675ccfbdabb6c31cb50ee705a7568a27d10d50a210f`  
		Last Modified: Tue, 08 Dec 2026 01:36:40 GMT  
		Size: 115.7 MB (115711114 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c667c8901a1a47989cac1c6e93247a71fc45368a2fe7d30c464cf550440ecdd0`  
		Last Modified: Tue, 08 Dec 2026 01:36:39 GMT  
		Size: 21.2 KB (21192 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cd3bfff4dd178ee08f12c1148ee31b506015e0aa54853be5aa78ab193bc13341`  
		Last Modified: Tue, 08 Dec 2026 01:36:39 GMT  
		Size: 6.1 KB (6103 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8788f5a3f3f4da4314cb67b3752fb0bd17a74c851c0e49dafc788fb11ac542d8`  
		Last Modified: Tue, 08 Dec 2026 01:36:39 GMT  
		Size: 184.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:19-alpine3.25` - unknown; unknown

```console
$ docker pull postgres@sha256:d916cce026d133098f0fdcd90dca5a5c08194cb4baa535650924cfa0a04f3eef
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **39.3 KB (39288 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5f0da101589a41446b17fb6fbf13b9a0e34562804d3a66d5f74b9b794738fb96`

```dockerfile
```

-	Layers:
	-	`sha256:e7820137ea49225cf61880e8f4df31707bb3f81d83ed79901d0a0bff5bdc069d`  
		Last Modified: Tue, 08 Dec 2026 01:36:37 GMT  
		Size: 39.3 KB (39288 bytes)  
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
$ docker pull postgres@sha256:8d6fe3dda06d1af2e26461eccc8f6156da9e2032484c857650ea643dece980df
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **121.8 MB (121756711 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:86708a4f71e8295b4474063991efa57aa0a60f3d1272089257cb9590c0f24af7`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["postgres"]`

```dockerfile
# Fri, 04 Dec 2026 01:26:11 GMT
ADD alpine-minirootfs-3.25.0-aarch64.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:26:11 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 01:22:07 GMT
RUN set -eux; 	addgroup -g 70 -S postgres; 	adduser -u 70 -S -D -G postgres -H -h /var/lib/postgresql -s /bin/sh postgres; 		install --verbose --directory --owner postgres --group postgres --mode 1777 /var/lib/postgresql; 		install --verbose --directory --owner postgres --group postgres --mode 3777 /run/postgresql # buildkit
# Tue, 08 Dec 2026 01:22:11 GMT
ENV GOSU_VERSION=1.20
# Tue, 08 Dec 2026 01:22:11 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 01:22:11 GMT
ENV LANG=en_US.utf8
# Tue, 08 Dec 2026 01:22:11 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Tue, 08 Dec 2026 01:22:11 GMT
ENV PG_MAJOR=19
# Tue, 08 Dec 2026 01:22:11 GMT
ENV PG_VERSION=19.0
# Tue, 08 Dec 2026 01:22:11 GMT
ENV PG_SHA256=a89fd70efbad6a08c7dbed8d4872e3af30170d9e5ca9dc7906523be95b4e692d
# Tue, 08 Dec 2026 01:22:11 GMT
ENV DOCKER_PG_LLVM_DEPS=llvm22-dev 		clang22
# Tue, 08 Dec 2026 01:24:45 GMT
RUN set -eux; 		wget -O postgresql.tar.bz2 "https://ftp.postgresql.org/pub/source/v$PG_VERSION/postgresql-$PG_VERSION.tar.bz2"; 	echo "$PG_SHA256 *postgresql.tar.bz2" | sha256sum -c -; 	mkdir -p /usr/src/postgresql; 	tar 		--extract 		--file postgresql.tar.bz2 		--directory /usr/src/postgresql 		--strip-components 1 	; 	rm postgresql.tar.bz2; 		apk add --no-cache --virtual .build-deps 		$DOCKER_PG_LLVM_DEPS 		bison 		coreutils 		dpkg-dev dpkg 		flex 		g++ 		gcc 		krb5-dev 		libc-dev 		libedit-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		openldap-dev 		openssl-dev 		perl-dev 		perl-ipc-run 		perl-utils 		python3-dev 		tcl-dev 		util-linux-dev 		zlib-dev 		icu-dev 		lz4-dev 		zstd-dev 		curl-dev 		liburing-dev 	; 		cd /usr/src/postgresql; 	awk '$1 == "#define" && $2 == "DEFAULT_PGSOCKET_DIR" && $3 == "\"/tmp\"" { $3 = "\"/run/postgresql\""; print; next } { print }' src/include/pg_config_manual.h > src/include/pg_config_manual.h.new; 	grep '/run/postgresql' src/include/pg_config_manual.h.new; 	mv src/include/pg_config_manual.h.new src/include/pg_config_manual.h; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 		export LLVM_CONFIG="/usr/lib/llvm22/bin/llvm-config"; 	export CLANG=clang-22; 		./configure 		--enable-option-checking=fatal 		--build="$gnuArch" 		--enable-integer-datetimes 		--enable-tap-tests 		--disable-rpath 		--with-uuid=e2fs 		--with-pgport=5432 		--with-system-tzdata=/usr/share/zoneinfo 		--prefix=/usr/local 		--with-includes=/usr/local/include 		--with-libraries=/usr/local/lib 		--with-gssapi 		--with-icu 		--with-ldap 		--with-libcurl 		--with-liburing 		--with-libxml 		--with-libxslt 		--with-llvm 		--with-lz4 		--with-openssl 		--with-perl 		--with-python 		--with-tcl 		--with-zstd 	; 	make -j "$(nproc)" world-bin; 	make install-world-bin; 	make -C contrib install; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 			| grep -v -e perl -e python -e tcl 	)"; 	apk add --no-cache --virtual .postgresql-rundeps 		$runDeps 		bash 		tzdata 		zstd 		icu-data-full 		$([ "$(apk --print-arch)" != 'ppc64le' ] && echo 'nss_wrapper') 	; 	apk del --no-network .build-deps; 	cd /; 	rm -rf 		/usr/src/postgresql 		/usr/local/share/doc 		/usr/local/share/man 	; 		postgres --version # buildkit
# Tue, 08 Dec 2026 01:24:45 GMT
RUN set -eux; 	cp -v /usr/local/share/postgresql/postgresql.conf.sample /usr/local/share/postgresql/postgresql.conf.sample.orig; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/local/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/local/share/postgresql/postgresql.conf.sample # buildkit
# Tue, 08 Dec 2026 01:24:45 GMT
ENV PGDATA=/var/lib/postgresql/19/docker
# Tue, 08 Dec 2026 01:24:45 GMT
VOLUME [/var/lib/postgresql]
# Tue, 08 Dec 2026 01:24:45 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 01:24:45 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Tue, 08 Dec 2026 01:24:45 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 01:24:45 GMT
STOPSIGNAL SIGINT
# Tue, 08 Dec 2026 01:24:45 GMT
EXPOSE map[5432/tcp:{}]
# Tue, 08 Dec 2026 01:24:45 GMT
CMD ["postgres"]
```

-	Layers:
	-	`sha256:9da433b04da59ef99c04cb4adb18de4b272fa6f5116efa4eb779876d95e50f39`  
		Last Modified: Fri, 04 Dec 2026 01:26:16 GMT  
		Size: 4.2 MB (4205320 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:86161ad21b46000a45a772b429e1df6779530b1899ee36502e6e44d4728a9fc9`  
		Last Modified: Tue, 08 Dec 2026 01:25:00 GMT  
		Size: 1.0 KB (1002 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:64424fb72079b5f0afd9330421020fcb698d180b2dd0c8b691713efdee7b33d1`  
		Last Modified: Tue, 08 Dec 2026 01:25:01 GMT  
		Size: 852.8 KB (852799 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5836d27c672aa083a779ef6f72256d0f95018f65179f333c4928ddbff4425ea8`  
		Last Modified: Tue, 08 Dec 2026 01:25:01 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cf612bdb1d57b6e5696e570571806143de21bd39de7e7d2f10b8763297567ce1`  
		Last Modified: Tue, 08 Dec 2026 01:25:03 GMT  
		Size: 116.7 MB (116669988 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ca27f3b4f06cbf60a14f16672c34b89178ec303d0748abe3222698e8b40085ce`  
		Last Modified: Tue, 08 Dec 2026 01:25:02 GMT  
		Size: 21.2 KB (21194 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bac31df7f4ed72a608b0ddc3c4310cb1183e26509463299ee7c783e9dce46dd6`  
		Last Modified: Tue, 08 Dec 2026 01:25:02 GMT  
		Size: 6.1 KB (6107 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b3378a65f40091f0f573998951fd65314f1a1184c67e74855699ce57504c4cba`  
		Last Modified: Tue, 08 Dec 2026 01:25:02 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:19-alpine3.25` - unknown; unknown

```console
$ docker pull postgres@sha256:3673aead1279b0d038307903767caa7e8790e633adaaff74a0cd92d43b28e45d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **657.1 KB (657061 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:86c7976f323242d52dc95b22bd0a261d4d5a8d1aae71c22cf9b042cadfcd8745`

```dockerfile
```

-	Layers:
	-	`sha256:fe562913d85593832fd26c97d72114c11ebd5a8349dc6d2a792dbd44baebcb0c`  
		Last Modified: Tue, 08 Dec 2026 01:25:01 GMT  
		Size: 617.5 KB (617517 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8d612c395e03daee7b8a23e136cddfe75c58e58ff51bf09c750c76ed4f49d976`  
		Last Modified: Tue, 08 Dec 2026 01:25:00 GMT  
		Size: 39.5 KB (39544 bytes)  
		MIME: application/vnd.in-toto+json

### `postgres:19-alpine3.25` - linux; 386

```console
$ docker pull postgres@sha256:d0397d4fd599550119929e49c56ee445ebf1cc0aaad62fbe70988c39eed7992d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **131.0 MB (131045295 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6d92bd1e296b329a484c0a970e51b38d2ec86a8a76359124cc83f23500afa83c`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["postgres"]`

```dockerfile
# Fri, 04 Dec 2026 01:22:23 GMT
ADD alpine-minirootfs-3.25.0-x86.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:22:23 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 01:23:14 GMT
RUN set -eux; 	addgroup -g 70 -S postgres; 	adduser -u 70 -S -D -G postgres -H -h /var/lib/postgresql -s /bin/sh postgres; 		install --verbose --directory --owner postgres --group postgres --mode 1777 /var/lib/postgresql; 		install --verbose --directory --owner postgres --group postgres --mode 3777 /run/postgresql # buildkit
# Tue, 08 Dec 2026 01:23:18 GMT
ENV GOSU_VERSION=1.20
# Tue, 08 Dec 2026 01:23:18 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 01:23:18 GMT
ENV LANG=en_US.utf8
# Tue, 08 Dec 2026 01:23:18 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Tue, 08 Dec 2026 01:23:18 GMT
ENV PG_MAJOR=19
# Tue, 08 Dec 2026 01:23:18 GMT
ENV PG_VERSION=19.0
# Tue, 08 Dec 2026 01:23:18 GMT
ENV PG_SHA256=a89fd70efbad6a08c7dbed8d4872e3af30170d9e5ca9dc7906523be95b4e692d
# Tue, 08 Dec 2026 01:23:18 GMT
ENV DOCKER_PG_LLVM_DEPS=llvm22-dev 		clang22
# Tue, 08 Dec 2026 01:26:17 GMT
RUN set -eux; 		wget -O postgresql.tar.bz2 "https://ftp.postgresql.org/pub/source/v$PG_VERSION/postgresql-$PG_VERSION.tar.bz2"; 	echo "$PG_SHA256 *postgresql.tar.bz2" | sha256sum -c -; 	mkdir -p /usr/src/postgresql; 	tar 		--extract 		--file postgresql.tar.bz2 		--directory /usr/src/postgresql 		--strip-components 1 	; 	rm postgresql.tar.bz2; 		apk add --no-cache --virtual .build-deps 		$DOCKER_PG_LLVM_DEPS 		bison 		coreutils 		dpkg-dev dpkg 		flex 		g++ 		gcc 		krb5-dev 		libc-dev 		libedit-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		openldap-dev 		openssl-dev 		perl-dev 		perl-ipc-run 		perl-utils 		python3-dev 		tcl-dev 		util-linux-dev 		zlib-dev 		icu-dev 		lz4-dev 		zstd-dev 		curl-dev 		liburing-dev 	; 		cd /usr/src/postgresql; 	awk '$1 == "#define" && $2 == "DEFAULT_PGSOCKET_DIR" && $3 == "\"/tmp\"" { $3 = "\"/run/postgresql\""; print; next } { print }' src/include/pg_config_manual.h > src/include/pg_config_manual.h.new; 	grep '/run/postgresql' src/include/pg_config_manual.h.new; 	mv src/include/pg_config_manual.h.new src/include/pg_config_manual.h; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 		export LLVM_CONFIG="/usr/lib/llvm22/bin/llvm-config"; 	export CLANG=clang-22; 		./configure 		--enable-option-checking=fatal 		--build="$gnuArch" 		--enable-integer-datetimes 		--enable-tap-tests 		--disable-rpath 		--with-uuid=e2fs 		--with-pgport=5432 		--with-system-tzdata=/usr/share/zoneinfo 		--prefix=/usr/local 		--with-includes=/usr/local/include 		--with-libraries=/usr/local/lib 		--with-gssapi 		--with-icu 		--with-ldap 		--with-libcurl 		--with-liburing 		--with-libxml 		--with-libxslt 		--with-llvm 		--with-lz4 		--with-openssl 		--with-perl 		--with-python 		--with-tcl 		--with-zstd 	; 	make -j "$(nproc)" world-bin; 	make install-world-bin; 	make -C contrib install; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 			| grep -v -e perl -e python -e tcl 	)"; 	apk add --no-cache --virtual .postgresql-rundeps 		$runDeps 		bash 		tzdata 		zstd 		icu-data-full 		$([ "$(apk --print-arch)" != 'ppc64le' ] && echo 'nss_wrapper') 	; 	apk del --no-network .build-deps; 	cd /; 	rm -rf 		/usr/src/postgresql 		/usr/local/share/doc 		/usr/local/share/man 	; 		postgres --version # buildkit
# Tue, 08 Dec 2026 01:26:17 GMT
RUN set -eux; 	cp -v /usr/local/share/postgresql/postgresql.conf.sample /usr/local/share/postgresql/postgresql.conf.sample.orig; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/local/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/local/share/postgresql/postgresql.conf.sample # buildkit
# Tue, 08 Dec 2026 01:26:17 GMT
ENV PGDATA=/var/lib/postgresql/19/docker
# Tue, 08 Dec 2026 01:26:17 GMT
VOLUME [/var/lib/postgresql]
# Tue, 08 Dec 2026 01:26:17 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 01:26:17 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Tue, 08 Dec 2026 01:26:17 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 01:26:17 GMT
STOPSIGNAL SIGINT
# Tue, 08 Dec 2026 01:26:17 GMT
EXPOSE map[5432/tcp:{}]
# Tue, 08 Dec 2026 01:26:17 GMT
CMD ["postgres"]
```

-	Layers:
	-	`sha256:087fcfd3da7821e5b3b14d6b59db37bd9ab9b54f578dedce1b58bdcd98c5b158`  
		Last Modified: Fri, 04 Dec 2026 01:22:28 GMT  
		Size: 3.7 MB (3693956 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e5f0e812ae176da634b635cdadbb90ebb6af486bdc75bdee8cc9ff1b77d6c3dc`  
		Last Modified: Tue, 08 Dec 2026 01:26:34 GMT  
		Size: 1.0 KB (1004 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:47e1f643742757a367318c9b2d2871e80b57cd08fa25b472cb8c46a4973db4e4`  
		Last Modified: Tue, 08 Dec 2026 01:26:34 GMT  
		Size: 869.8 KB (869807 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ed465c592f5dc8d7643c106f69902f1079b2a91dbfe6fa189930c7b7251dc7f8`  
		Last Modified: Tue, 08 Dec 2026 01:26:34 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d44738c1e6b92fff0f5440777ae684fde71b70f9abf5af4718b762546110d119`  
		Last Modified: Tue, 08 Dec 2026 01:26:37 GMT  
		Size: 126.5 MB (126452931 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:05acca505804630e012f02b073c5ed61db7771867ca81c4c3a0ba14185aa62e3`  
		Last Modified: Tue, 08 Dec 2026 01:26:35 GMT  
		Size: 21.2 KB (21194 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7dbbefd7bcf087ccbf08206257535fb78cbd60b88357d987639f4c87be9c938f`  
		Last Modified: Tue, 08 Dec 2026 01:26:35 GMT  
		Size: 6.1 KB (6104 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:667156eff636794ea40beec22848a93f875584a303f032c531f196fcd69e139b`  
		Last Modified: Tue, 08 Dec 2026 01:26:35 GMT  
		Size: 183.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:19-alpine3.25` - unknown; unknown

```console
$ docker pull postgres@sha256:016cd0e06b69a774ff984671b8b69860f59759f58ca789cdb55a95885643a6ca
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **657.3 KB (657342 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b9ad9f5dbdef646de60d6d4cc988cd82d4410c507a92c0c0c5af2f0e2ceb3c82`

```dockerfile
```

-	Layers:
	-	`sha256:5512bcf8b9987f2174cb49f1b72a3064d7e946be1a963d531809ae77942a44e1`  
		Last Modified: Tue, 08 Dec 2026 01:26:34 GMT  
		Size: 618.1 KB (618052 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5d97daf2fa7b97bd67ff9d72762842559a71f6886273c2fe25dd11828553122d`  
		Last Modified: Tue, 08 Dec 2026 01:26:34 GMT  
		Size: 39.3 KB (39290 bytes)  
		MIME: application/vnd.in-toto+json

### `postgres:19-alpine3.25` - linux; ppc64le

```console
$ docker pull postgres@sha256:68974bef530cae94888d0f9cee4e1ab25dc1ea993b23d25e64abb851f45a7d2a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **126.7 MB (126703387 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:25594f670407de3ef822cf5f2ed9747415c00468159ae579b0c19adf52db3090`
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
ENV PG_MAJOR=19
# Tue, 08 Dec 2026 05:07:17 GMT
ENV PG_VERSION=19.0
# Tue, 08 Dec 2026 05:07:17 GMT
ENV PG_SHA256=a89fd70efbad6a08c7dbed8d4872e3af30170d9e5ca9dc7906523be95b4e692d
# Tue, 08 Dec 2026 05:07:17 GMT
ENV DOCKER_PG_LLVM_DEPS=llvm22-dev 		clang22
# Tue, 08 Dec 2026 05:11:31 GMT
RUN set -eux; 		wget -O postgresql.tar.bz2 "https://ftp.postgresql.org/pub/source/v$PG_VERSION/postgresql-$PG_VERSION.tar.bz2"; 	echo "$PG_SHA256 *postgresql.tar.bz2" | sha256sum -c -; 	mkdir -p /usr/src/postgresql; 	tar 		--extract 		--file postgresql.tar.bz2 		--directory /usr/src/postgresql 		--strip-components 1 	; 	rm postgresql.tar.bz2; 		apk add --no-cache --virtual .build-deps 		$DOCKER_PG_LLVM_DEPS 		bison 		coreutils 		dpkg-dev dpkg 		flex 		g++ 		gcc 		krb5-dev 		libc-dev 		libedit-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		openldap-dev 		openssl-dev 		perl-dev 		perl-ipc-run 		perl-utils 		python3-dev 		tcl-dev 		util-linux-dev 		zlib-dev 		icu-dev 		lz4-dev 		zstd-dev 		curl-dev 		liburing-dev 	; 		cd /usr/src/postgresql; 	awk '$1 == "#define" && $2 == "DEFAULT_PGSOCKET_DIR" && $3 == "\"/tmp\"" { $3 = "\"/run/postgresql\""; print; next } { print }' src/include/pg_config_manual.h > src/include/pg_config_manual.h.new; 	grep '/run/postgresql' src/include/pg_config_manual.h.new; 	mv src/include/pg_config_manual.h.new src/include/pg_config_manual.h; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 		export LLVM_CONFIG="/usr/lib/llvm22/bin/llvm-config"; 	export CLANG=clang-22; 		./configure 		--enable-option-checking=fatal 		--build="$gnuArch" 		--enable-integer-datetimes 		--enable-tap-tests 		--disable-rpath 		--with-uuid=e2fs 		--with-pgport=5432 		--with-system-tzdata=/usr/share/zoneinfo 		--prefix=/usr/local 		--with-includes=/usr/local/include 		--with-libraries=/usr/local/lib 		--with-gssapi 		--with-icu 		--with-ldap 		--with-libcurl 		--with-liburing 		--with-libxml 		--with-libxslt 		--with-llvm 		--with-lz4 		--with-openssl 		--with-perl 		--with-python 		--with-tcl 		--with-zstd 	; 	make -j "$(nproc)" world-bin; 	make install-world-bin; 	make -C contrib install; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 			| grep -v -e perl -e python -e tcl 	)"; 	apk add --no-cache --virtual .postgresql-rundeps 		$runDeps 		bash 		tzdata 		zstd 		icu-data-full 		$([ "$(apk --print-arch)" != 'ppc64le' ] && echo 'nss_wrapper') 	; 	apk del --no-network .build-deps; 	cd /; 	rm -rf 		/usr/src/postgresql 		/usr/local/share/doc 		/usr/local/share/man 	; 		postgres --version # buildkit
# Tue, 08 Dec 2026 05:11:32 GMT
RUN set -eux; 	cp -v /usr/local/share/postgresql/postgresql.conf.sample /usr/local/share/postgresql/postgresql.conf.sample.orig; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/local/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/local/share/postgresql/postgresql.conf.sample # buildkit
# Tue, 08 Dec 2026 05:11:32 GMT
ENV PGDATA=/var/lib/postgresql/19/docker
# Tue, 08 Dec 2026 05:11:32 GMT
VOLUME [/var/lib/postgresql]
# Tue, 08 Dec 2026 05:11:32 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 05:11:33 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Tue, 08 Dec 2026 05:11:33 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 05:11:33 GMT
STOPSIGNAL SIGINT
# Tue, 08 Dec 2026 05:11:33 GMT
EXPOSE map[5432/tcp:{}]
# Tue, 08 Dec 2026 05:11:33 GMT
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
	-	`sha256:868c07ebfbd8cbbdec5ffa49b72b418950f203d801da78516f07e3cff52f3b9c`  
		Last Modified: Tue, 08 Dec 2026 05:12:13 GMT  
		Size: 122.0 MB (121979565 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:df294704fa8ffcddb9f195ec5a0b829e9765e02b31b8be27f5d0513fb5b106f1`  
		Last Modified: Tue, 08 Dec 2026 05:12:11 GMT  
		Size: 21.2 KB (21196 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6107766a05f8bc3283b0bf8bb0376f218a95ca896374f82645715f7901516d66`  
		Last Modified: Tue, 08 Dec 2026 05:12:11 GMT  
		Size: 6.1 KB (6106 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0a1b8384bcde0539e9f975ba83ce5ffc288295651d0867911b801b42d1f0d2c6`  
		Last Modified: Tue, 08 Dec 2026 05:12:11 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:19-alpine3.25` - unknown; unknown

```console
$ docker pull postgres@sha256:0010e664cac4e96c122c4de77ae845e0ce9f0f4d1395e6805295a8243046a7ca
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **655.2 KB (655228 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d9abe4c19172b73f33495159cead5eff52dda0804f2b23149c083395fe602aec`

```dockerfile
```

-	Layers:
	-	`sha256:15579c2b5256fb840facdd3fb3a508b2f64c097a31d03d2afce17ad3c1da0a23`  
		Last Modified: Tue, 08 Dec 2026 05:12:10 GMT  
		Size: 615.8 KB (615820 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ff44d3b179a76561edbe4d4a61ed9531831e8141fa6eab3ff2e02248b53f6544`  
		Last Modified: Tue, 08 Dec 2026 05:12:10 GMT  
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
$ docker pull postgres@sha256:02b50e4a8bfa93ca5af7f25c73b5eec61d4d0851a86c4390166260aa705a2c6e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **130.4 MB (130356925 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:764823398af3609b3fdf3d9882a219417fd874496fc0797424f00d2fb348f695`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["postgres"]`

```dockerfile
# Fri, 04 Dec 2026 02:02:01 GMT
ADD alpine-minirootfs-3.25.0-s390x.tar.gz / # buildkit
# Fri, 04 Dec 2026 02:02:01 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 02:02:15 GMT
RUN set -eux; 	addgroup -g 70 -S postgres; 	adduser -u 70 -S -D -G postgres -H -h /var/lib/postgresql -s /bin/sh postgres; 		install --verbose --directory --owner postgres --group postgres --mode 1777 /var/lib/postgresql; 		install --verbose --directory --owner postgres --group postgres --mode 3777 /run/postgresql # buildkit
# Tue, 08 Dec 2026 02:02:20 GMT
ENV GOSU_VERSION=1.20
# Tue, 08 Dec 2026 02:02:20 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 02:02:20 GMT
ENV LANG=en_US.utf8
# Tue, 08 Dec 2026 02:02:21 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Tue, 08 Dec 2026 02:02:21 GMT
ENV PG_MAJOR=19
# Tue, 08 Dec 2026 02:02:21 GMT
ENV PG_VERSION=19.0
# Tue, 08 Dec 2026 02:02:21 GMT
ENV PG_SHA256=a89fd70efbad6a08c7dbed8d4872e3af30170d9e5ca9dc7906523be95b4e692d
# Tue, 08 Dec 2026 02:02:21 GMT
ENV DOCKER_PG_LLVM_DEPS=llvm22-dev 		clang22
# Tue, 08 Dec 2026 02:08:04 GMT
RUN set -eux; 		wget -O postgresql.tar.bz2 "https://ftp.postgresql.org/pub/source/v$PG_VERSION/postgresql-$PG_VERSION.tar.bz2"; 	echo "$PG_SHA256 *postgresql.tar.bz2" | sha256sum -c -; 	mkdir -p /usr/src/postgresql; 	tar 		--extract 		--file postgresql.tar.bz2 		--directory /usr/src/postgresql 		--strip-components 1 	; 	rm postgresql.tar.bz2; 		apk add --no-cache --virtual .build-deps 		$DOCKER_PG_LLVM_DEPS 		bison 		coreutils 		dpkg-dev dpkg 		flex 		g++ 		gcc 		krb5-dev 		libc-dev 		libedit-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		openldap-dev 		openssl-dev 		perl-dev 		perl-ipc-run 		perl-utils 		python3-dev 		tcl-dev 		util-linux-dev 		zlib-dev 		icu-dev 		lz4-dev 		zstd-dev 		curl-dev 		liburing-dev 	; 		cd /usr/src/postgresql; 	awk '$1 == "#define" && $2 == "DEFAULT_PGSOCKET_DIR" && $3 == "\"/tmp\"" { $3 = "\"/run/postgresql\""; print; next } { print }' src/include/pg_config_manual.h > src/include/pg_config_manual.h.new; 	grep '/run/postgresql' src/include/pg_config_manual.h.new; 	mv src/include/pg_config_manual.h.new src/include/pg_config_manual.h; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 		export LLVM_CONFIG="/usr/lib/llvm22/bin/llvm-config"; 	export CLANG=clang-22; 		./configure 		--enable-option-checking=fatal 		--build="$gnuArch" 		--enable-integer-datetimes 		--enable-tap-tests 		--disable-rpath 		--with-uuid=e2fs 		--with-pgport=5432 		--with-system-tzdata=/usr/share/zoneinfo 		--prefix=/usr/local 		--with-includes=/usr/local/include 		--with-libraries=/usr/local/lib 		--with-gssapi 		--with-icu 		--with-ldap 		--with-libcurl 		--with-liburing 		--with-libxml 		--with-libxslt 		--with-llvm 		--with-lz4 		--with-openssl 		--with-perl 		--with-python 		--with-tcl 		--with-zstd 	; 	make -j "$(nproc)" world-bin; 	make install-world-bin; 	make -C contrib install; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 			| grep -v -e perl -e python -e tcl 	)"; 	apk add --no-cache --virtual .postgresql-rundeps 		$runDeps 		bash 		tzdata 		zstd 		icu-data-full 		$([ "$(apk --print-arch)" != 'ppc64le' ] && echo 'nss_wrapper') 	; 	apk del --no-network .build-deps; 	cd /; 	rm -rf 		/usr/src/postgresql 		/usr/local/share/doc 		/usr/local/share/man 	; 		postgres --version # buildkit
# Tue, 08 Dec 2026 02:08:05 GMT
RUN set -eux; 	cp -v /usr/local/share/postgresql/postgresql.conf.sample /usr/local/share/postgresql/postgresql.conf.sample.orig; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/local/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/local/share/postgresql/postgresql.conf.sample # buildkit
# Tue, 08 Dec 2026 02:08:05 GMT
ENV PGDATA=/var/lib/postgresql/19/docker
# Tue, 08 Dec 2026 02:08:05 GMT
VOLUME [/var/lib/postgresql]
# Tue, 08 Dec 2026 02:08:08 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 02:08:11 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Tue, 08 Dec 2026 02:08:11 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 02:08:11 GMT
STOPSIGNAL SIGINT
# Tue, 08 Dec 2026 02:08:11 GMT
EXPOSE map[5432/tcp:{}]
# Tue, 08 Dec 2026 02:08:11 GMT
CMD ["postgres"]
```

-	Layers:
	-	`sha256:678dd8ae712dc370f8fc08deb563042dd55cacf36703086c9c76cd928e23b4f2`  
		Last Modified: Fri, 04 Dec 2026 02:02:55 GMT  
		Size: 3.7 MB (3729409 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:64db13ffc3390b8d94a5414bc5b1c00b7ba831fcd6de6ff7828580559c05072b`  
		Last Modified: Tue, 08 Dec 2026 02:09:12 GMT  
		Size: 1.0 KB (1004 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:331f405ebe10e725302f62b4e1d300e3913e2f186699fb53ee1d69426935bdb0`  
		Last Modified: Tue, 08 Dec 2026 02:09:13 GMT  
		Size: 875.3 KB (875347 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8ac222eada144906a80ebbdf33ead2cc3bfec782a55cbd2768c3e408dc849d67`  
		Last Modified: Tue, 08 Dec 2026 02:09:12 GMT  
		Size: 114.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fee86e2a7fdfe6240aa50c73a5f86bb412bccceb4c8dd94f9c209a6dbf366356`  
		Last Modified: Tue, 08 Dec 2026 02:09:18 GMT  
		Size: 125.7 MB (125723560 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5cab1cad0259ec1c6088823b7798b2c168f2b9738c532a85a9bf4dffefd0251c`  
		Last Modified: Tue, 08 Dec 2026 02:09:15 GMT  
		Size: 21.2 KB (21197 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9ccb42c0af29ab336ae4578e7e89dede91ca0716f4f7c9ac37d273974e818ea3`  
		Last Modified: Tue, 08 Dec 2026 02:09:15 GMT  
		Size: 6.1 KB (6109 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9b12d7e8148df4461590a7e2173a01da4bbc85321e830e0083c94caf0754f977`  
		Last Modified: Tue, 08 Dec 2026 02:09:15 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:19-alpine3.25` - unknown; unknown

```console
$ docker pull postgres@sha256:c114cd0fb199451f8e22ff3136ac6c9d44bc389ed4bfed660cfab0eb0aa5d95e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **656.8 KB (656778 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3de3c8a5fcb9c15982a053e592df035f6a83fc5b40450c65ec265157a43e4b3e`

```dockerfile
```

-	Layers:
	-	`sha256:3d931fd7669ec8127874d5aba8e655af621cd26dbb1d018b2bc4442c91e35b97`  
		Last Modified: Tue, 08 Dec 2026 02:09:12 GMT  
		Size: 617.4 KB (617436 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:05572dd49d740a3b64d4f37bd962c29ef5d630163cb3c9e3bcb2f5cd969ba4f9`  
		Last Modified: Tue, 08 Dec 2026 02:09:12 GMT  
		Size: 39.3 KB (39342 bytes)  
		MIME: application/vnd.in-toto+json
