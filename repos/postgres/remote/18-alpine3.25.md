## `postgres:18-alpine3.25`

```console
$ docker pull postgres@sha256:274016f9d7fc08c22eee9e3bee2d669672be5e1bce176346ba2d6f85e662ec25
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
$ docker pull postgres@sha256:e36f9d7e8a6e720033ec2c0e2592d0bcbdd805a9dc76f03345ff107388c4af79
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **123.0 MB (123013779 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3489980cd9c3fb65e251bedfaf4d04da2c088b63580c2c161c03bca50c589938`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["postgres"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:48 GMT
ADD alpine-minirootfs-3.25.1-x86_64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:48 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:22:35 GMT
RUN set -eux; 	addgroup -g 70 -S postgres; 	adduser -u 70 -S -D -G postgres -H -h /var/lib/postgresql -s /bin/sh postgres; 		install --verbose --directory --owner postgres --group postgres --mode 1777 /var/lib/postgresql; 		install --verbose --directory --owner postgres --group postgres --mode 3777 /run/postgresql # buildkit
# Wed, 16 Dec 2026 02:22:38 GMT
ENV GOSU_VERSION=1.20
# Wed, 16 Dec 2026 02:22:38 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 16 Dec 2026 02:22:38 GMT
ENV LANG=en_US.utf8
# Wed, 16 Dec 2026 02:22:39 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 02:22:39 GMT
ENV PG_MAJOR=18
# Wed, 16 Dec 2026 02:22:39 GMT
ENV PG_VERSION=18.7
# Wed, 16 Dec 2026 02:22:39 GMT
ENV PG_SHA256=441dfae4280cae3e0425e5f876f80559fb0731c140f1aae22b3e5a54d0411bfd
# Wed, 16 Dec 2026 02:22:39 GMT
ENV DOCKER_PG_LLVM_DEPS=llvm22-dev 		clang22
# Wed, 16 Dec 2026 02:25:24 GMT
RUN set -eux; 		wget -O postgresql.tar.bz2 "https://ftp.postgresql.org/pub/source/v$PG_VERSION/postgresql-$PG_VERSION.tar.bz2"; 	echo "$PG_SHA256 *postgresql.tar.bz2" | sha256sum -c -; 	mkdir -p /usr/src/postgresql; 	tar 		--extract 		--file postgresql.tar.bz2 		--directory /usr/src/postgresql 		--strip-components 1 	; 	rm postgresql.tar.bz2; 		apk add --no-cache --virtual .build-deps 		$DOCKER_PG_LLVM_DEPS 		bison 		coreutils 		dpkg-dev dpkg 		flex 		g++ 		gcc 		krb5-dev 		libc-dev 		libedit-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		openldap-dev 		openssl-dev 		perl-dev 		perl-ipc-run 		perl-utils 		python3-dev 		tcl-dev 		util-linux-dev 		zlib-dev 		icu-dev 		lz4-dev 		zstd-dev 		curl-dev 		liburing-dev 	; 		cd /usr/src/postgresql; 	awk '$1 == "#define" && $2 == "DEFAULT_PGSOCKET_DIR" && $3 == "\"/tmp\"" { $3 = "\"/run/postgresql\""; print; next } { print }' src/include/pg_config_manual.h > src/include/pg_config_manual.h.new; 	grep '/run/postgresql' src/include/pg_config_manual.h.new; 	mv src/include/pg_config_manual.h.new src/include/pg_config_manual.h; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 		export LLVM_CONFIG="/usr/lib/llvm22/bin/llvm-config"; 	export CLANG=clang-22; 		./configure 		--enable-option-checking=fatal 		--build="$gnuArch" 		--enable-integer-datetimes 		--enable-tap-tests 		--disable-rpath 		--with-uuid=e2fs 		--with-pgport=5432 		--with-system-tzdata=/usr/share/zoneinfo 		--prefix=/usr/local 		--with-includes=/usr/local/include 		--with-libraries=/usr/local/lib 		--with-gssapi 		--with-icu 		--with-ldap 		--with-libcurl 		--with-liburing 		--with-libxml 		--with-libxslt 		--with-llvm 		--with-lz4 		--with-openssl 		--with-perl 		--with-python 		--with-tcl 		--with-zstd 	; 	make -j "$(nproc)" world-bin; 	make install-world-bin; 	make -C contrib install; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 			| grep -v -e perl -e python -e tcl 	)"; 	apk add --no-cache --virtual .postgresql-rundeps 		$runDeps 		bash 		tzdata 		zstd 		icu-data-full 		$([ "$(apk --print-arch)" != 'ppc64le' ] && echo 'nss_wrapper') 	; 	apk del --no-network .build-deps; 	cd /; 	rm -rf 		/usr/src/postgresql 		/usr/local/share/doc 		/usr/local/share/man 	; 		postgres --version # buildkit
# Wed, 16 Dec 2026 02:25:24 GMT
RUN set -eux; 	cp -v /usr/local/share/postgresql/postgresql.conf.sample /usr/local/share/postgresql/postgresql.conf.sample.orig; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/local/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/local/share/postgresql/postgresql.conf.sample # buildkit
# Wed, 16 Dec 2026 02:25:24 GMT
ENV PGDATA=/var/lib/postgresql/18/docker
# Wed, 16 Dec 2026 02:25:24 GMT
VOLUME [/var/lib/postgresql]
# Wed, 16 Dec 2026 02:25:24 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 02:25:24 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Wed, 16 Dec 2026 02:25:24 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:25:24 GMT
STOPSIGNAL SIGINT
# Wed, 16 Dec 2026 02:25:24 GMT
EXPOSE map[5432/tcp:{}]
# Wed, 16 Dec 2026 02:25:24 GMT
CMD ["postgres"]
```

-	Layers:
	-	`sha256:da0a1c98e295b19bf90c5840431e659b00b7b814a34fb0f154b38040131cf2a1`  
		Last Modified: Wed, 16 Dec 2026 01:13:55 GMT  
		Size: 3.9 MB (3873817 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:574c1d5ba9b802e1b1680f9f3c209a43c8837f6637696d30e2f3bcf075fa2938`  
		Last Modified: Wed, 16 Dec 2026 02:25:41 GMT  
		Size: 1.0 KB (1005 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bc1158b21424c455a8570d0800f6994a6679a70ae0c8a31a7a39ac9711739612`  
		Last Modified: Wed, 16 Dec 2026 02:25:42 GMT  
		Size: 901.1 KB (901074 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ad69d16e960556f9eda186ab9ce9b23de4b7443eea914c7db81656b438a4e3f3`  
		Last Modified: Wed, 16 Dec 2026 02:25:25 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1de743a9c557f1a804bce537102a34fb96c41bb41c4c20a8ea8f85f58c56025d`  
		Last Modified: Wed, 16 Dec 2026 02:25:44 GMT  
		Size: 118.2 MB (118212402 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:825740e4b121c2a2cb5cb890d680797458227e100f41e3bd086a25c14f97e6b2`  
		Last Modified: Wed, 16 Dec 2026 02:25:43 GMT  
		Size: 19.0 KB (19008 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a7a378b9e450af8cb0f36782f0e5a428bc2b0fdfc5bd45c454d866f368aa26b5`  
		Last Modified: Wed, 16 Dec 2026 02:25:43 GMT  
		Size: 6.2 KB (6174 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d4ce4616af0fed18c9362f1d3fc1b913e71e3d6f4256631af4a131d64e90010e`  
		Last Modified: Wed, 16 Dec 2026 02:25:43 GMT  
		Size: 183.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:18-alpine3.25` - unknown; unknown

```console
$ docker pull postgres@sha256:30d1cb8aae243e4e0228f8af5cab1cb9dc555cd2394816a582b9e2defa2e5ae0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **677.8 KB (677753 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:68edce11165c865cbd402feda1a425f49d91cc2bc83f456906e0f19f2f9e524d`

```dockerfile
```

-	Layers:
	-	`sha256:0537327d5682cb489c062bb9e5951c559f7e2d2a68ed5af32fce8214ba7b9d51`  
		Last Modified: Wed, 16 Dec 2026 02:25:42 GMT  
		Size: 639.0 KB (639023 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:cf0f29fe9c17254eaf9a3c0dc2fc7022956da14d581be4fd44ad358b4be68e8a`  
		Last Modified: Wed, 16 Dec 2026 02:25:41 GMT  
		Size: 38.7 KB (38730 bytes)  
		MIME: application/vnd.in-toto+json

### `postgres:18-alpine3.25` - linux; arm variant v6

```console
$ docker pull postgres@sha256:1eaf423b9ff2354d1b00f8dc303a8d1b9694039a617436ed0f41032310d3e658
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **119.1 MB (119100697 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2d215365a2ad08da615b8bcd5618ebeac46c41e1c9081c07ef2ad3a1b64ff06a`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["postgres"]`

```dockerfile
# Wed, 16 Dec 2026 01:15:08 GMT
ADD alpine-minirootfs-3.25.1-armhf.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:15:08 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:34:01 GMT
RUN set -eux; 	addgroup -g 70 -S postgres; 	adduser -u 70 -S -D -G postgres -H -h /var/lib/postgresql -s /bin/sh postgres; 		install --verbose --directory --owner postgres --group postgres --mode 1777 /var/lib/postgresql; 		install --verbose --directory --owner postgres --group postgres --mode 3777 /run/postgresql # buildkit
# Wed, 16 Dec 2026 02:34:05 GMT
ENV GOSU_VERSION=1.20
# Wed, 16 Dec 2026 02:34:05 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 16 Dec 2026 02:34:05 GMT
ENV LANG=en_US.utf8
# Wed, 16 Dec 2026 02:34:06 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 02:34:06 GMT
ENV PG_MAJOR=18
# Wed, 16 Dec 2026 02:34:06 GMT
ENV PG_VERSION=18.7
# Wed, 16 Dec 2026 02:34:06 GMT
ENV PG_SHA256=441dfae4280cae3e0425e5f876f80559fb0731c140f1aae22b3e5a54d0411bfd
# Wed, 16 Dec 2026 02:34:06 GMT
ENV DOCKER_PG_LLVM_DEPS=llvm22-dev 		clang22
# Wed, 16 Dec 2026 02:37:02 GMT
RUN set -eux; 		wget -O postgresql.tar.bz2 "https://ftp.postgresql.org/pub/source/v$PG_VERSION/postgresql-$PG_VERSION.tar.bz2"; 	echo "$PG_SHA256 *postgresql.tar.bz2" | sha256sum -c -; 	mkdir -p /usr/src/postgresql; 	tar 		--extract 		--file postgresql.tar.bz2 		--directory /usr/src/postgresql 		--strip-components 1 	; 	rm postgresql.tar.bz2; 		apk add --no-cache --virtual .build-deps 		$DOCKER_PG_LLVM_DEPS 		bison 		coreutils 		dpkg-dev dpkg 		flex 		g++ 		gcc 		krb5-dev 		libc-dev 		libedit-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		openldap-dev 		openssl-dev 		perl-dev 		perl-ipc-run 		perl-utils 		python3-dev 		tcl-dev 		util-linux-dev 		zlib-dev 		icu-dev 		lz4-dev 		zstd-dev 		curl-dev 		liburing-dev 	; 		cd /usr/src/postgresql; 	awk '$1 == "#define" && $2 == "DEFAULT_PGSOCKET_DIR" && $3 == "\"/tmp\"" { $3 = "\"/run/postgresql\""; print; next } { print }' src/include/pg_config_manual.h > src/include/pg_config_manual.h.new; 	grep '/run/postgresql' src/include/pg_config_manual.h.new; 	mv src/include/pg_config_manual.h.new src/include/pg_config_manual.h; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 		export LLVM_CONFIG="/usr/lib/llvm22/bin/llvm-config"; 	export CLANG=clang-22; 		./configure 		--enable-option-checking=fatal 		--build="$gnuArch" 		--enable-integer-datetimes 		--enable-tap-tests 		--disable-rpath 		--with-uuid=e2fs 		--with-pgport=5432 		--with-system-tzdata=/usr/share/zoneinfo 		--prefix=/usr/local 		--with-includes=/usr/local/include 		--with-libraries=/usr/local/lib 		--with-gssapi 		--with-icu 		--with-ldap 		--with-libcurl 		--with-liburing 		--with-libxml 		--with-libxslt 		--with-llvm 		--with-lz4 		--with-openssl 		--with-perl 		--with-python 		--with-tcl 		--with-zstd 	; 	make -j "$(nproc)" world-bin; 	make install-world-bin; 	make -C contrib install; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 			| grep -v -e perl -e python -e tcl 	)"; 	apk add --no-cache --virtual .postgresql-rundeps 		$runDeps 		bash 		tzdata 		zstd 		icu-data-full 		$([ "$(apk --print-arch)" != 'ppc64le' ] && echo 'nss_wrapper') 	; 	apk del --no-network .build-deps; 	cd /; 	rm -rf 		/usr/src/postgresql 		/usr/local/share/doc 		/usr/local/share/man 	; 		postgres --version # buildkit
# Wed, 16 Dec 2026 02:37:02 GMT
RUN set -eux; 	cp -v /usr/local/share/postgresql/postgresql.conf.sample /usr/local/share/postgresql/postgresql.conf.sample.orig; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/local/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/local/share/postgresql/postgresql.conf.sample # buildkit
# Wed, 16 Dec 2026 02:37:02 GMT
ENV PGDATA=/var/lib/postgresql/18/docker
# Wed, 16 Dec 2026 02:37:02 GMT
VOLUME [/var/lib/postgresql]
# Wed, 16 Dec 2026 02:37:02 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 02:37:02 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Wed, 16 Dec 2026 02:37:02 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:37:02 GMT
STOPSIGNAL SIGINT
# Wed, 16 Dec 2026 02:37:02 GMT
EXPOSE map[5432/tcp:{}]
# Wed, 16 Dec 2026 02:37:02 GMT
CMD ["postgres"]
```

-	Layers:
	-	`sha256:c01322409eab2e036e8646c236c2b9a2f9ab5dd6882d3c5a42b5ba01899ce7f0`  
		Last Modified: Wed, 16 Dec 2026 01:15:12 GMT  
		Size: 3.6 MB (3579435 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3274169fbaf22f980058400125b85b8d2f4a4aed22a7b8cb8664f366b5af616b`  
		Last Modified: Wed, 16 Dec 2026 02:37:17 GMT  
		Size: 1.0 KB (1002 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2255ca246c423bdb09240ef2f6a73680097ddd04cb620497b5cc3dc8c6a70b73`  
		Last Modified: Wed, 16 Dec 2026 02:37:18 GMT  
		Size: 865.4 KB (865387 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:68df964ab3696683c86f6d18fbec71180fb550a0c69ba5ca5e2a88f2261b2c0e`  
		Last Modified: Wed, 16 Dec 2026 02:37:17 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:09247e28d1a19adb8f6b2ff8b8079ef7a057b13ec62cec005aab5897d7d11065`  
		Last Modified: Wed, 16 Dec 2026 02:37:33 GMT  
		Size: 114.6 MB (114629394 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:801317bdc40c01dca8b1079e11cbf3e5fe2540cad215e51934909ffd03188c57`  
		Last Modified: Wed, 16 Dec 2026 02:37:20 GMT  
		Size: 19.0 KB (19008 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1e5e9a3f387f9453c6e132c5b738dcba913bc7ad10368cff0cc234ed2474eb55`  
		Last Modified: Wed, 16 Dec 2026 02:37:22 GMT  
		Size: 6.2 KB (6172 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7d562e215a9bf695fdc6aef8b14c6563d0e40bac1f4e0cdcffb551f9e103301d`  
		Last Modified: Wed, 16 Dec 2026 02:37:23 GMT  
		Size: 183.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:18-alpine3.25` - unknown; unknown

```console
$ docker pull postgres@sha256:b7eef947fc78d2abd6c1fabdd8df7ae465cf91d89e8807ea44150b561292a043
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **38.7 KB (38660 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d7dd30ebc6d40f938cda37747d9fa51d349466cef3e9a8a0bdcdbbec8a30c08b`

```dockerfile
```

-	Layers:
	-	`sha256:443bfe2206e2fa117525bc077765c2d345dccdfcb41c56e23b288ab4aa232937`  
		Last Modified: Wed, 16 Dec 2026 02:37:17 GMT  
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
$ docker pull postgres@sha256:b9b4c4309aca6f72bd8a820ebfd61a03fe45a1362d54c79e79aa11145ecf1fd1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **120.8 MB (120758434 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cb8dc84633e5a0f034bb1343c88abd04152b082cbd96c654ff155fdf94db0af6`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["postgres"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:42 GMT
ADD alpine-minirootfs-3.25.1-aarch64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:42 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:22:15 GMT
RUN set -eux; 	addgroup -g 70 -S postgres; 	adduser -u 70 -S -D -G postgres -H -h /var/lib/postgresql -s /bin/sh postgres; 		install --verbose --directory --owner postgres --group postgres --mode 1777 /var/lib/postgresql; 		install --verbose --directory --owner postgres --group postgres --mode 3777 /run/postgresql # buildkit
# Wed, 16 Dec 2026 02:22:19 GMT
ENV GOSU_VERSION=1.20
# Wed, 16 Dec 2026 02:22:19 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 16 Dec 2026 02:22:19 GMT
ENV LANG=en_US.utf8
# Wed, 16 Dec 2026 02:22:19 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 02:22:19 GMT
ENV PG_MAJOR=18
# Wed, 16 Dec 2026 02:22:19 GMT
ENV PG_VERSION=18.7
# Wed, 16 Dec 2026 02:22:19 GMT
ENV PG_SHA256=441dfae4280cae3e0425e5f876f80559fb0731c140f1aae22b3e5a54d0411bfd
# Wed, 16 Dec 2026 02:22:19 GMT
ENV DOCKER_PG_LLVM_DEPS=llvm22-dev 		clang22
# Wed, 16 Dec 2026 02:24:47 GMT
RUN set -eux; 		wget -O postgresql.tar.bz2 "https://ftp.postgresql.org/pub/source/v$PG_VERSION/postgresql-$PG_VERSION.tar.bz2"; 	echo "$PG_SHA256 *postgresql.tar.bz2" | sha256sum -c -; 	mkdir -p /usr/src/postgresql; 	tar 		--extract 		--file postgresql.tar.bz2 		--directory /usr/src/postgresql 		--strip-components 1 	; 	rm postgresql.tar.bz2; 		apk add --no-cache --virtual .build-deps 		$DOCKER_PG_LLVM_DEPS 		bison 		coreutils 		dpkg-dev dpkg 		flex 		g++ 		gcc 		krb5-dev 		libc-dev 		libedit-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		openldap-dev 		openssl-dev 		perl-dev 		perl-ipc-run 		perl-utils 		python3-dev 		tcl-dev 		util-linux-dev 		zlib-dev 		icu-dev 		lz4-dev 		zstd-dev 		curl-dev 		liburing-dev 	; 		cd /usr/src/postgresql; 	awk '$1 == "#define" && $2 == "DEFAULT_PGSOCKET_DIR" && $3 == "\"/tmp\"" { $3 = "\"/run/postgresql\""; print; next } { print }' src/include/pg_config_manual.h > src/include/pg_config_manual.h.new; 	grep '/run/postgresql' src/include/pg_config_manual.h.new; 	mv src/include/pg_config_manual.h.new src/include/pg_config_manual.h; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 		export LLVM_CONFIG="/usr/lib/llvm22/bin/llvm-config"; 	export CLANG=clang-22; 		./configure 		--enable-option-checking=fatal 		--build="$gnuArch" 		--enable-integer-datetimes 		--enable-tap-tests 		--disable-rpath 		--with-uuid=e2fs 		--with-pgport=5432 		--with-system-tzdata=/usr/share/zoneinfo 		--prefix=/usr/local 		--with-includes=/usr/local/include 		--with-libraries=/usr/local/lib 		--with-gssapi 		--with-icu 		--with-ldap 		--with-libcurl 		--with-liburing 		--with-libxml 		--with-libxslt 		--with-llvm 		--with-lz4 		--with-openssl 		--with-perl 		--with-python 		--with-tcl 		--with-zstd 	; 	make -j "$(nproc)" world-bin; 	make install-world-bin; 	make -C contrib install; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 			| grep -v -e perl -e python -e tcl 	)"; 	apk add --no-cache --virtual .postgresql-rundeps 		$runDeps 		bash 		tzdata 		zstd 		icu-data-full 		$([ "$(apk --print-arch)" != 'ppc64le' ] && echo 'nss_wrapper') 	; 	apk del --no-network .build-deps; 	cd /; 	rm -rf 		/usr/src/postgresql 		/usr/local/share/doc 		/usr/local/share/man 	; 		postgres --version # buildkit
# Wed, 16 Dec 2026 02:24:47 GMT
RUN set -eux; 	cp -v /usr/local/share/postgresql/postgresql.conf.sample /usr/local/share/postgresql/postgresql.conf.sample.orig; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/local/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/local/share/postgresql/postgresql.conf.sample # buildkit
# Wed, 16 Dec 2026 02:24:47 GMT
ENV PGDATA=/var/lib/postgresql/18/docker
# Wed, 16 Dec 2026 02:24:47 GMT
VOLUME [/var/lib/postgresql]
# Wed, 16 Dec 2026 02:24:47 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 02:24:47 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Wed, 16 Dec 2026 02:24:47 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:24:47 GMT
STOPSIGNAL SIGINT
# Wed, 16 Dec 2026 02:24:47 GMT
EXPOSE map[5432/tcp:{}]
# Wed, 16 Dec 2026 02:24:47 GMT
CMD ["postgres"]
```

-	Layers:
	-	`sha256:a41bd753a09b7ed72d1914aefb9f61000832301f2027d58baee9489242c1d0cb`  
		Last Modified: Wed, 16 Dec 2026 01:13:48 GMT  
		Size: 4.2 MB (4209212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e934a43572ead8e0bc6a5599ab19ef6dccf9d3d60881eb703d156b6dd5eef86f`  
		Last Modified: Wed, 16 Dec 2026 02:25:02 GMT  
		Size: 1.0 KB (1003 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:37109899143b7fedc955f2b120ca36f27779fb62b831c826d52af0e348306c71`  
		Last Modified: Wed, 16 Dec 2026 02:25:02 GMT  
		Size: 852.8 KB (852799 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:28b12bf50ec226840c2d82334cce46f66874cc1348c57c060211f9566c9655ff`  
		Last Modified: Wed, 16 Dec 2026 02:25:02 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:54fffb7922a40a33c6449ee7a24b40107955e1a2e3a6a85fb9efd8e477f8dbf8`  
		Last Modified: Wed, 16 Dec 2026 02:25:05 GMT  
		Size: 115.7 MB (115669938 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:149a1d8334bdd7ce7d726f2372540deb61996d7a9a2702c2e33dd4ec90bc1529`  
		Last Modified: Wed, 16 Dec 2026 02:25:04 GMT  
		Size: 19.0 KB (19010 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a4aab3c211d77f1247918f94e81a0b1eb795de3f00c33be428cf94935c1c258c`  
		Last Modified: Wed, 16 Dec 2026 02:25:04 GMT  
		Size: 6.2 KB (6173 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e1a6ed9174ff2e508b21e1b89f2124f0d31bb2919b29069df20f654fa4e90d7c`  
		Last Modified: Wed, 16 Dec 2026 02:25:04 GMT  
		Size: 183.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:18-alpine3.25` - unknown; unknown

```console
$ docker pull postgres@sha256:f855e3d6de60375a945bd6818d09e07d3f3aae1f0a8109edf045d3b8690c9199
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **677.4 KB (677395 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1d9babf70e968da8e4054e5cc5f93ad4efaea27f15eadb3b1de0267f9bb66380`

```dockerfile
```

-	Layers:
	-	`sha256:984b0e0490b2218e6217f1819a4c2057d1edee192245f4bd1a829cd625ec9038`  
		Last Modified: Wed, 16 Dec 2026 02:25:03 GMT  
		Size: 638.5 KB (638487 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c589d43c3d2bcecda82900f064cb2cb4bb5ae7773714c4138665a4069459ac1c`  
		Last Modified: Wed, 16 Dec 2026 02:25:02 GMT  
		Size: 38.9 KB (38908 bytes)  
		MIME: application/vnd.in-toto+json

### `postgres:18-alpine3.25` - linux; 386

```console
$ docker pull postgres@sha256:336a162240af94ba2b45d8ce8c081bb4db7501218e1faaf5e309ad734a6a3e3c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **129.9 MB (129890053 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:47e3480c554f71753e23b0838922649953e4725443ae02f7c48503adf90f6ab2`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["postgres"]`

```dockerfile
# Wed, 16 Dec 2026 01:12:37 GMT
ADD alpine-minirootfs-3.25.1-x86.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:12:37 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 01:28:37 GMT
RUN set -eux; 	addgroup -g 70 -S postgres; 	adduser -u 70 -S -D -G postgres -H -h /var/lib/postgresql -s /bin/sh postgres; 		install --verbose --directory --owner postgres --group postgres --mode 1777 /var/lib/postgresql; 		install --verbose --directory --owner postgres --group postgres --mode 3777 /run/postgresql # buildkit
# Wed, 16 Dec 2026 01:28:41 GMT
ENV GOSU_VERSION=1.20
# Wed, 16 Dec 2026 01:28:41 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 16 Dec 2026 01:28:41 GMT
ENV LANG=en_US.utf8
# Wed, 16 Dec 2026 01:28:41 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 01:28:41 GMT
ENV PG_MAJOR=18
# Wed, 16 Dec 2026 01:28:41 GMT
ENV PG_VERSION=18.7
# Wed, 16 Dec 2026 01:28:41 GMT
ENV PG_SHA256=441dfae4280cae3e0425e5f876f80559fb0731c140f1aae22b3e5a54d0411bfd
# Wed, 16 Dec 2026 01:28:41 GMT
ENV DOCKER_PG_LLVM_DEPS=llvm22-dev 		clang22
# Wed, 16 Dec 2026 01:31:28 GMT
RUN set -eux; 		wget -O postgresql.tar.bz2 "https://ftp.postgresql.org/pub/source/v$PG_VERSION/postgresql-$PG_VERSION.tar.bz2"; 	echo "$PG_SHA256 *postgresql.tar.bz2" | sha256sum -c -; 	mkdir -p /usr/src/postgresql; 	tar 		--extract 		--file postgresql.tar.bz2 		--directory /usr/src/postgresql 		--strip-components 1 	; 	rm postgresql.tar.bz2; 		apk add --no-cache --virtual .build-deps 		$DOCKER_PG_LLVM_DEPS 		bison 		coreutils 		dpkg-dev dpkg 		flex 		g++ 		gcc 		krb5-dev 		libc-dev 		libedit-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		openldap-dev 		openssl-dev 		perl-dev 		perl-ipc-run 		perl-utils 		python3-dev 		tcl-dev 		util-linux-dev 		zlib-dev 		icu-dev 		lz4-dev 		zstd-dev 		curl-dev 		liburing-dev 	; 		cd /usr/src/postgresql; 	awk '$1 == "#define" && $2 == "DEFAULT_PGSOCKET_DIR" && $3 == "\"/tmp\"" { $3 = "\"/run/postgresql\""; print; next } { print }' src/include/pg_config_manual.h > src/include/pg_config_manual.h.new; 	grep '/run/postgresql' src/include/pg_config_manual.h.new; 	mv src/include/pg_config_manual.h.new src/include/pg_config_manual.h; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 		export LLVM_CONFIG="/usr/lib/llvm22/bin/llvm-config"; 	export CLANG=clang-22; 		./configure 		--enable-option-checking=fatal 		--build="$gnuArch" 		--enable-integer-datetimes 		--enable-tap-tests 		--disable-rpath 		--with-uuid=e2fs 		--with-pgport=5432 		--with-system-tzdata=/usr/share/zoneinfo 		--prefix=/usr/local 		--with-includes=/usr/local/include 		--with-libraries=/usr/local/lib 		--with-gssapi 		--with-icu 		--with-ldap 		--with-libcurl 		--with-liburing 		--with-libxml 		--with-libxslt 		--with-llvm 		--with-lz4 		--with-openssl 		--with-perl 		--with-python 		--with-tcl 		--with-zstd 	; 	make -j "$(nproc)" world-bin; 	make install-world-bin; 	make -C contrib install; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 			| grep -v -e perl -e python -e tcl 	)"; 	apk add --no-cache --virtual .postgresql-rundeps 		$runDeps 		bash 		tzdata 		zstd 		icu-data-full 		$([ "$(apk --print-arch)" != 'ppc64le' ] && echo 'nss_wrapper') 	; 	apk del --no-network .build-deps; 	cd /; 	rm -rf 		/usr/src/postgresql 		/usr/local/share/doc 		/usr/local/share/man 	; 		postgres --version # buildkit
# Wed, 16 Dec 2026 01:31:28 GMT
RUN set -eux; 	cp -v /usr/local/share/postgresql/postgresql.conf.sample /usr/local/share/postgresql/postgresql.conf.sample.orig; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/local/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/local/share/postgresql/postgresql.conf.sample # buildkit
# Wed, 16 Dec 2026 01:31:28 GMT
ENV PGDATA=/var/lib/postgresql/18/docker
# Wed, 16 Dec 2026 01:31:28 GMT
VOLUME [/var/lib/postgresql]
# Wed, 16 Dec 2026 01:31:28 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 01:31:28 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Wed, 16 Dec 2026 01:31:28 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 01:31:28 GMT
STOPSIGNAL SIGINT
# Wed, 16 Dec 2026 01:31:28 GMT
EXPOSE map[5432/tcp:{}]
# Wed, 16 Dec 2026 01:31:28 GMT
CMD ["postgres"]
```

-	Layers:
	-	`sha256:8d55b18cae02c445238bb1368423f924a6b74b9e8568a68f85e1f460fa651d67`  
		Last Modified: Wed, 16 Dec 2026 01:12:42 GMT  
		Size: 3.7 MB (3696229 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1c63887841e7a80bffc4451e2831e33da5e8a17a68691c5e37cc7afe81dc611b`  
		Last Modified: Wed, 16 Dec 2026 01:31:45 GMT  
		Size: 1.0 KB (1003 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7440adcfce5862f85e5f2ccfefbd125d4f3abb1f4d36594945e5017f4d7469fc`  
		Last Modified: Wed, 16 Dec 2026 01:31:45 GMT  
		Size: 869.8 KB (869811 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:185c0fce801df0bd922e5573bff16886bd202ae65c129d42ac11c2735d3772ca`  
		Last Modified: Wed, 16 Dec 2026 01:31:45 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:df8da6b50ef18e23143b20fc6807962bd787f0066cef96f7b7a9a647a045f3f4`  
		Last Modified: Wed, 16 Dec 2026 01:31:48 GMT  
		Size: 125.3 MB (125297527 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2dd0f03e8a4d97754038ca11837047dc8e74a959bb83b3a735c1cd0e943d4f3b`  
		Last Modified: Wed, 16 Dec 2026 01:31:46 GMT  
		Size: 19.0 KB (19010 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0539b377390ef1b3d98665da4d76bf4cc2dafba56e9bc106910a8a0cb0471657`  
		Last Modified: Wed, 16 Dec 2026 01:31:46 GMT  
		Size: 6.2 KB (6174 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:558439f33d89e242e634d04b73d77fc61742a94c12e990cadae940e56f7085b8`  
		Last Modified: Wed, 16 Dec 2026 01:31:46 GMT  
		Size: 183.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:18-alpine3.25` - unknown; unknown

```console
$ docker pull postgres@sha256:6b673682ce387cb6231bbc742394b446838962043775ea8807e1211a9c4de8a8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **677.5 KB (677512 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:41bdeb9a501fcac0c45ce15e3bb9ac71453bcafad878743fbeeb77c5ec2939ee`

```dockerfile
```

-	Layers:
	-	`sha256:2f2fdc564a4290334cad4018af2a99758dcfc79149fd98b59c412a0cb9de7e7c`  
		Last Modified: Wed, 16 Dec 2026 01:31:45 GMT  
		Size: 638.8 KB (638824 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:63a1a824d1818e9690fdf881c6150a3f6ca0f313ea226a9c1a957af7c949c56d`  
		Last Modified: Wed, 16 Dec 2026 01:31:45 GMT  
		Size: 38.7 KB (38688 bytes)  
		MIME: application/vnd.in-toto+json

### `postgres:18-alpine3.25` - linux; ppc64le

```console
$ docker pull postgres@sha256:bed0d91b36d48bd865c1a8145817abe05af6982550e9cd472d6671f5b8b38cdc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **125.6 MB (125596765 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5fb6de4fa78ffa3e175748e9953dcf3382fb92ecbcbd8485cf69827227e3b017`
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
ENV PG_MAJOR=18
# Wed, 16 Dec 2026 03:43:09 GMT
ENV PG_VERSION=18.7
# Wed, 16 Dec 2026 03:43:09 GMT
ENV PG_SHA256=441dfae4280cae3e0425e5f876f80559fb0731c140f1aae22b3e5a54d0411bfd
# Wed, 16 Dec 2026 03:43:09 GMT
ENV DOCKER_PG_LLVM_DEPS=llvm22-dev 		clang22
# Wed, 16 Dec 2026 03:48:33 GMT
RUN set -eux; 		wget -O postgresql.tar.bz2 "https://ftp.postgresql.org/pub/source/v$PG_VERSION/postgresql-$PG_VERSION.tar.bz2"; 	echo "$PG_SHA256 *postgresql.tar.bz2" | sha256sum -c -; 	mkdir -p /usr/src/postgresql; 	tar 		--extract 		--file postgresql.tar.bz2 		--directory /usr/src/postgresql 		--strip-components 1 	; 	rm postgresql.tar.bz2; 		apk add --no-cache --virtual .build-deps 		$DOCKER_PG_LLVM_DEPS 		bison 		coreutils 		dpkg-dev dpkg 		flex 		g++ 		gcc 		krb5-dev 		libc-dev 		libedit-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		openldap-dev 		openssl-dev 		perl-dev 		perl-ipc-run 		perl-utils 		python3-dev 		tcl-dev 		util-linux-dev 		zlib-dev 		icu-dev 		lz4-dev 		zstd-dev 		curl-dev 		liburing-dev 	; 		cd /usr/src/postgresql; 	awk '$1 == "#define" && $2 == "DEFAULT_PGSOCKET_DIR" && $3 == "\"/tmp\"" { $3 = "\"/run/postgresql\""; print; next } { print }' src/include/pg_config_manual.h > src/include/pg_config_manual.h.new; 	grep '/run/postgresql' src/include/pg_config_manual.h.new; 	mv src/include/pg_config_manual.h.new src/include/pg_config_manual.h; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 		export LLVM_CONFIG="/usr/lib/llvm22/bin/llvm-config"; 	export CLANG=clang-22; 		./configure 		--enable-option-checking=fatal 		--build="$gnuArch" 		--enable-integer-datetimes 		--enable-tap-tests 		--disable-rpath 		--with-uuid=e2fs 		--with-pgport=5432 		--with-system-tzdata=/usr/share/zoneinfo 		--prefix=/usr/local 		--with-includes=/usr/local/include 		--with-libraries=/usr/local/lib 		--with-gssapi 		--with-icu 		--with-ldap 		--with-libcurl 		--with-liburing 		--with-libxml 		--with-libxslt 		--with-llvm 		--with-lz4 		--with-openssl 		--with-perl 		--with-python 		--with-tcl 		--with-zstd 	; 	make -j "$(nproc)" world-bin; 	make install-world-bin; 	make -C contrib install; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 			| grep -v -e perl -e python -e tcl 	)"; 	apk add --no-cache --virtual .postgresql-rundeps 		$runDeps 		bash 		tzdata 		zstd 		icu-data-full 		$([ "$(apk --print-arch)" != 'ppc64le' ] && echo 'nss_wrapper') 	; 	apk del --no-network .build-deps; 	cd /; 	rm -rf 		/usr/src/postgresql 		/usr/local/share/doc 		/usr/local/share/man 	; 		postgres --version # buildkit
# Wed, 16 Dec 2026 03:48:34 GMT
RUN set -eux; 	cp -v /usr/local/share/postgresql/postgresql.conf.sample /usr/local/share/postgresql/postgresql.conf.sample.orig; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/local/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/local/share/postgresql/postgresql.conf.sample # buildkit
# Wed, 16 Dec 2026 03:48:34 GMT
ENV PGDATA=/var/lib/postgresql/18/docker
# Wed, 16 Dec 2026 03:48:34 GMT
VOLUME [/var/lib/postgresql]
# Wed, 16 Dec 2026 03:48:34 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 03:48:34 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Wed, 16 Dec 2026 03:48:34 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 03:48:34 GMT
STOPSIGNAL SIGINT
# Wed, 16 Dec 2026 03:48:34 GMT
EXPOSE map[5432/tcp:{}]
# Wed, 16 Dec 2026 03:48:34 GMT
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
	-	`sha256:88bf723e07c5b40407f225cb68ef571b5a02da93a09105c40d1ba286c6099a65`  
		Last Modified: Wed, 16 Dec 2026 03:49:14 GMT  
		Size: 120.9 MB (120873682 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0f074a94dbcbca9c2b67f1711c4962d56585e00fedb6f25b611deb0bbd79dcb0`  
		Last Modified: Wed, 16 Dec 2026 03:49:11 GMT  
		Size: 19.0 KB (19015 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:77d4ee0145256eb5be47d4acc7c219aa200a8ff2370777f873da9f28c0fad48b`  
		Last Modified: Wed, 16 Dec 2026 03:49:11 GMT  
		Size: 6.2 KB (6178 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6aa2de85bebf6f36136de92c9c7504e4c9c2953f1add3ecc44fe1145bab8b444`  
		Last Modified: Wed, 16 Dec 2026 03:49:11 GMT  
		Size: 187.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:18-alpine3.25` - unknown; unknown

```console
$ docker pull postgres@sha256:613475242c1714814df534617599b321bc337ba37086d03955fab91ab1c2758a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **675.5 KB (675466 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4ed0a05db270bab8c9bd1a033a815801fd56d53044f370d07a6a7e8286af6427`

```dockerfile
```

-	Layers:
	-	`sha256:dedffc1a422a87cb5d09d110cccf6da77d9de919449ab46daece26e506ef987e`  
		Last Modified: Wed, 16 Dec 2026 03:49:11 GMT  
		Size: 636.7 KB (636682 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:670b32b3d311c8d3d78723a737c35947526e13719728e0c5ca061785fa37e104`  
		Last Modified: Wed, 16 Dec 2026 03:49:11 GMT  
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
$ docker pull postgres@sha256:6e271f5d49f630c1bde84941ad5cae057c3c443f6f6c79103741c580c67142ac
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **129.4 MB (129379920 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a2a88e7a82e81ef890f4046d8c08cd18689527a4ec9878489224a6d3de3e8792`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["postgres"]`

```dockerfile
# Wed, 16 Dec 2026 02:15:35 GMT
ADD alpine-minirootfs-3.25.1-s390x.tar.gz / # buildkit
# Wed, 16 Dec 2026 02:15:35 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 03:53:36 GMT
RUN set -eux; 	addgroup -g 70 -S postgres; 	adduser -u 70 -S -D -G postgres -H -h /var/lib/postgresql -s /bin/sh postgres; 		install --verbose --directory --owner postgres --group postgres --mode 1777 /var/lib/postgresql; 		install --verbose --directory --owner postgres --group postgres --mode 3777 /run/postgresql # buildkit
# Wed, 16 Dec 2026 03:53:40 GMT
ENV GOSU_VERSION=1.20
# Wed, 16 Dec 2026 03:53:40 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 16 Dec 2026 03:53:40 GMT
ENV LANG=en_US.utf8
# Wed, 16 Dec 2026 03:53:41 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 03:53:41 GMT
ENV PG_MAJOR=18
# Wed, 16 Dec 2026 03:53:41 GMT
ENV PG_VERSION=18.7
# Wed, 16 Dec 2026 03:53:41 GMT
ENV PG_SHA256=441dfae4280cae3e0425e5f876f80559fb0731c140f1aae22b3e5a54d0411bfd
# Wed, 16 Dec 2026 03:53:41 GMT
ENV DOCKER_PG_LLVM_DEPS=llvm22-dev 		clang22
# Wed, 16 Dec 2026 03:57:16 GMT
RUN set -eux; 		wget -O postgresql.tar.bz2 "https://ftp.postgresql.org/pub/source/v$PG_VERSION/postgresql-$PG_VERSION.tar.bz2"; 	echo "$PG_SHA256 *postgresql.tar.bz2" | sha256sum -c -; 	mkdir -p /usr/src/postgresql; 	tar 		--extract 		--file postgresql.tar.bz2 		--directory /usr/src/postgresql 		--strip-components 1 	; 	rm postgresql.tar.bz2; 		apk add --no-cache --virtual .build-deps 		$DOCKER_PG_LLVM_DEPS 		bison 		coreutils 		dpkg-dev dpkg 		flex 		g++ 		gcc 		krb5-dev 		libc-dev 		libedit-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		openldap-dev 		openssl-dev 		perl-dev 		perl-ipc-run 		perl-utils 		python3-dev 		tcl-dev 		util-linux-dev 		zlib-dev 		icu-dev 		lz4-dev 		zstd-dev 		curl-dev 		liburing-dev 	; 		cd /usr/src/postgresql; 	awk '$1 == "#define" && $2 == "DEFAULT_PGSOCKET_DIR" && $3 == "\"/tmp\"" { $3 = "\"/run/postgresql\""; print; next } { print }' src/include/pg_config_manual.h > src/include/pg_config_manual.h.new; 	grep '/run/postgresql' src/include/pg_config_manual.h.new; 	mv src/include/pg_config_manual.h.new src/include/pg_config_manual.h; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 		export LLVM_CONFIG="/usr/lib/llvm22/bin/llvm-config"; 	export CLANG=clang-22; 		./configure 		--enable-option-checking=fatal 		--build="$gnuArch" 		--enable-integer-datetimes 		--enable-tap-tests 		--disable-rpath 		--with-uuid=e2fs 		--with-pgport=5432 		--with-system-tzdata=/usr/share/zoneinfo 		--prefix=/usr/local 		--with-includes=/usr/local/include 		--with-libraries=/usr/local/lib 		--with-gssapi 		--with-icu 		--with-ldap 		--with-libcurl 		--with-liburing 		--with-libxml 		--with-libxslt 		--with-llvm 		--with-lz4 		--with-openssl 		--with-perl 		--with-python 		--with-tcl 		--with-zstd 	; 	make -j "$(nproc)" world-bin; 	make install-world-bin; 	make -C contrib install; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 			| grep -v -e perl -e python -e tcl 	)"; 	apk add --no-cache --virtual .postgresql-rundeps 		$runDeps 		bash 		tzdata 		zstd 		icu-data-full 		$([ "$(apk --print-arch)" != 'ppc64le' ] && echo 'nss_wrapper') 	; 	apk del --no-network .build-deps; 	cd /; 	rm -rf 		/usr/src/postgresql 		/usr/local/share/doc 		/usr/local/share/man 	; 		postgres --version # buildkit
# Wed, 16 Dec 2026 03:57:16 GMT
RUN set -eux; 	cp -v /usr/local/share/postgresql/postgresql.conf.sample /usr/local/share/postgresql/postgresql.conf.sample.orig; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/local/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/local/share/postgresql/postgresql.conf.sample # buildkit
# Wed, 16 Dec 2026 03:57:16 GMT
ENV PGDATA=/var/lib/postgresql/18/docker
# Wed, 16 Dec 2026 03:57:16 GMT
VOLUME [/var/lib/postgresql]
# Wed, 16 Dec 2026 03:57:16 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 03:57:17 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Wed, 16 Dec 2026 03:57:17 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 03:57:17 GMT
STOPSIGNAL SIGINT
# Wed, 16 Dec 2026 03:57:17 GMT
EXPOSE map[5432/tcp:{}]
# Wed, 16 Dec 2026 03:57:17 GMT
CMD ["postgres"]
```

-	Layers:
	-	`sha256:15783d4c87e5d41f0ea054b413517fb28d6f042d5ac99a8bc085e8977891c600`  
		Last Modified: Wed, 16 Dec 2026 02:15:54 GMT  
		Size: 3.7 MB (3733046 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:26308272c1e44efe46be1b98bc5b546a04b4add272ca22336c4dece53eec6352`  
		Last Modified: Wed, 16 Dec 2026 03:57:43 GMT  
		Size: 1.0 KB (1003 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4258007f449f477247e457819a20b05ac153ec97da0a1b64383ca2e028729056`  
		Last Modified: Wed, 16 Dec 2026 03:57:43 GMT  
		Size: 875.3 KB (875343 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6eabbb0ccd394d6de6f2109769e474daa2ebd5a7c418ca2afe2c1e8864ecc656`  
		Last Modified: Wed, 16 Dec 2026 03:57:42 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a6f9f7500efdb080eb21284fa121d28826fdcfec0300b03df132612f622cd014`  
		Last Modified: Wed, 16 Dec 2026 03:57:46 GMT  
		Size: 124.7 MB (124745045 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:908d2b124ef048d1aaef06a158fcb60f96573ad0ebe3a99663eed59bc7bd0f3e`  
		Last Modified: Wed, 16 Dec 2026 03:57:43 GMT  
		Size: 19.0 KB (19008 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cce06b86039276b614e2508af625c2d0682dfd4fdd1b5b3aa6f9e1582b04b30a`  
		Last Modified: Wed, 16 Dec 2026 03:57:44 GMT  
		Size: 6.2 KB (6174 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:806da08964c1d8b03ea300ee353e0ce2f9199f1d511b92e2fd21c8bc36b77f1d`  
		Last Modified: Wed, 16 Dec 2026 03:57:44 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:18-alpine3.25` - unknown; unknown

```console
$ docker pull postgres@sha256:76dc5c2b3efa8099fb3e6b85dcaaa03a7b15c1896c92590b0925ba01e920611d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **677.0 KB (677044 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:75116cc7e7b38569fb12c3654cacc75f1a465a9729646862d543ed03dc30c429`

```dockerfile
```

-	Layers:
	-	`sha256:e22e5c2b9a5dc6439b19cd174b431b92659c0cef210d8f4469390dd7ec7161b8`  
		Last Modified: Wed, 16 Dec 2026 03:57:43 GMT  
		Size: 638.3 KB (638314 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:80a19ff4cc44b1f47ba1ab06beb7dac9cf20bcb76d48671aab996e1545d4436f`  
		Last Modified: Wed, 16 Dec 2026 03:57:42 GMT  
		Size: 38.7 KB (38730 bytes)  
		MIME: application/vnd.in-toto+json
