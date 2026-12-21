## `postgres:16-alpine3.24`

```console
$ docker pull postgres@sha256:42914b05f8e415ea80eb523e0e969468b03c9275dbe9de3fe7d465d2b0f3b7c9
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

### `postgres:16-alpine3.24` - linux; amd64

```console
$ docker pull postgres@sha256:a57ffd0e539298e6b2e911f39ca6346960ab643ab641953477396810638ff8bb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **121.5 MB (121506757 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b838805d68250526417b3ca62f97654ccb7a851c41690bd8fd6befcac0b9ba4c`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["postgres"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:28 GMT
ADD alpine-minirootfs-3.24.4-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:28 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 00:56:42 GMT
RUN set -eux; 	addgroup -g 70 -S postgres; 	adduser -u 70 -S -D -G postgres -H -h /var/lib/postgresql -s /bin/sh postgres; 		install --verbose --directory --owner postgres --group postgres --mode 1777 /var/lib/postgresql; 		install --verbose --directory --owner postgres --group postgres --mode 3777 /run/postgresql # buildkit
# Wed, 16 Dec 2026 00:56:44 GMT
ENV GOSU_VERSION=1.20
# Wed, 16 Dec 2026 00:56:44 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 16 Dec 2026 00:56:44 GMT
RUN set -eux; ln -svf gosu /usr/local/bin/su-exec; su-exec nobody true # backwards compatibility (removed in PostgreSQL 17+) # buildkit
# Wed, 16 Dec 2026 00:56:44 GMT
ENV LANG=en_US.utf8
# Wed, 16 Dec 2026 00:56:44 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 00:56:44 GMT
ENV PG_MAJOR=16
# Wed, 16 Dec 2026 00:56:44 GMT
ENV PG_VERSION=16.16
# Wed, 16 Dec 2026 00:56:44 GMT
ENV PG_SHA256=9d5cd8633043b75740d5d59749c6b7365e6aeb53c47098b1a5e80bb18f87881a
# Wed, 16 Dec 2026 00:56:44 GMT
ENV DOCKER_PG_LLVM_DEPS=llvm22-dev 		clang22
# Wed, 16 Dec 2026 00:58:48 GMT
RUN set -eux; 		wget -O postgresql.tar.bz2 "https://ftp.postgresql.org/pub/source/v$PG_VERSION/postgresql-$PG_VERSION.tar.bz2"; 	echo "$PG_SHA256 *postgresql.tar.bz2" | sha256sum -c -; 	mkdir -p /usr/src/postgresql; 	tar 		--extract 		--file postgresql.tar.bz2 		--directory /usr/src/postgresql 		--strip-components 1 	; 	rm postgresql.tar.bz2; 		apk add --no-cache --virtual .build-deps 		$DOCKER_PG_LLVM_DEPS 		bison 		coreutils 		dpkg-dev dpkg 		flex 		g++ 		gcc 		krb5-dev 		libc-dev 		libedit-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		openldap-dev 		openssl-dev 		perl-dev 		perl-ipc-run 		perl-utils 		python3-dev 		tcl-dev 		util-linux-dev 		zlib-dev 		icu-dev 		lz4-dev 		zstd-dev 	; 		cd /usr/src/postgresql; 	awk '$1 == "#define" && $2 == "DEFAULT_PGSOCKET_DIR" && $3 == "\"/tmp\"" { $3 = "\"/run/postgresql\""; print; next } { print }' src/include/pg_config_manual.h > src/include/pg_config_manual.h.new; 	grep '/run/postgresql' src/include/pg_config_manual.h.new; 	mv src/include/pg_config_manual.h.new src/include/pg_config_manual.h; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 		export LLVM_CONFIG="/usr/lib/llvm22/bin/llvm-config"; 	export CLANG=clang-22; 		./configure 		--enable-option-checking=fatal 		--build="$gnuArch" 		--enable-integer-datetimes 		--enable-thread-safety 		--enable-tap-tests 		--disable-rpath 		--with-uuid=e2fs 		--with-pgport=5432 		--with-system-tzdata=/usr/share/zoneinfo 		--prefix=/usr/local 		--with-includes=/usr/local/include 		--with-libraries=/usr/local/lib 		--with-gssapi 		--with-icu 		--with-ldap 		--with-libxml 		--with-libxslt 		--with-llvm 		--with-lz4 		--with-openssl 		--with-perl 		--with-python 		--with-tcl 		--with-zstd 	; 	make -j "$(nproc)" world-bin; 	make install-world-bin; 	make -C contrib install; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 			| grep -v -e perl -e python -e tcl 	)"; 	apk add --no-cache --virtual .postgresql-rundeps 		$runDeps 		bash 		tzdata 		zstd 		icu-data-full 		$([ "$(apk --print-arch)" != 'ppc64le' ] && echo 'nss_wrapper') 	; 	apk del --no-network .build-deps; 	cd /; 	rm -rf 		/usr/src/postgresql 		/usr/local/share/doc 		/usr/local/share/man 	; 		postgres --version # buildkit
# Wed, 16 Dec 2026 00:58:48 GMT
RUN set -eux; 	cp -v /usr/local/share/postgresql/postgresql.conf.sample /usr/local/share/postgresql/postgresql.conf.sample.orig; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/local/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/local/share/postgresql/postgresql.conf.sample # buildkit
# Wed, 16 Dec 2026 00:58:48 GMT
ENV PGDATA=/var/lib/postgresql/data
# Wed, 16 Dec 2026 00:58:48 GMT
RUN install --verbose --directory --owner postgres --group postgres --mode 1777 "$PGDATA" # buildkit
# Wed, 16 Dec 2026 00:58:48 GMT
VOLUME [/var/lib/postgresql/data]
# Wed, 16 Dec 2026 00:58:48 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 00:58:48 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Wed, 16 Dec 2026 00:58:48 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 00:58:48 GMT
STOPSIGNAL SIGINT
# Wed, 16 Dec 2026 00:58:48 GMT
EXPOSE map[5432/tcp:{}]
# Wed, 16 Dec 2026 00:58:48 GMT
CMD ["postgres"]
```

-	Layers:
	-	`sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17`  
		Last Modified: Thu, 05 Nov 2026 18:00:35 GMT  
		Size: 3.9 MB (3853673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e0d976d425b962ad0239ec2e91de36bc428c8640364f96708eb2aba6a22b78e4`  
		Last Modified: Wed, 16 Dec 2026 00:59:04 GMT  
		Size: 997.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:83eab7279fa3a1cd3a4dc43e242032c8399828a092b39051dcd67c51341e6966`  
		Last Modified: Wed, 16 Dec 2026 00:59:04 GMT  
		Size: 901.1 KB (901105 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0221978aab78e487064d584f556a58849efe35a2a4f1ea312720ca3840f2aeb9`  
		Last Modified: Wed, 16 Dec 2026 00:59:04 GMT  
		Size: 172.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d09a81cbeb517fcb1161f144dd74558ee6b9b0f17a6fc59299319e070e920f18`  
		Last Modified: Wed, 16 Dec 2026 00:59:04 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ad1adabe1ed7aa7c88e58e6ee8913a54b484d08e53c1a9158f71953aff94df64`  
		Last Modified: Wed, 16 Dec 2026 00:59:08 GMT  
		Size: 116.7 MB (116734492 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:606bac1091e5eda32e6745527bb124ddcf59af2cef79315cc1210027554380f6`  
		Last Modified: Wed, 16 Dec 2026 00:59:05 GMT  
		Size: 9.7 KB (9672 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:573acbdea0beb2ba3b0a7d577fe916dbc55bb6e9f136e72dd6e60ec2ff1d7a1b`  
		Last Modified: Wed, 16 Dec 2026 00:59:05 GMT  
		Size: 171.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d1692c63d595138fd4240e6be82774e63b6064ae4bde6c09c80e6b5dcc40b1a5`  
		Last Modified: Wed, 16 Dec 2026 00:59:05 GMT  
		Size: 6.2 KB (6175 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:026503ba015bb3995fe510e9baa2342ea684fba76f37f93293a68b8e6f534b09`  
		Last Modified: Wed, 16 Dec 2026 00:59:07 GMT  
		Size: 184.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:16-alpine3.24` - unknown; unknown

```console
$ docker pull postgres@sha256:022b33f5d8837533b61639827cc7b32ddc54c44064634875d8dcf1dec8c47aed
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **659.3 KB (659310 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e729f0caeb3d80c7c737d21a98750c3f3e731235ab3c79f2c938f2e2f2651b54`

```dockerfile
```

-	Layers:
	-	`sha256:f1619d43de6a7c5156e981372f27a749f4f38bbe5f6b67e36cda8f258377b4ca`  
		Last Modified: Wed, 16 Dec 2026 00:59:04 GMT  
		Size: 617.6 KB (617650 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a393e1f14a45af9c18879704e40169e6c92e2d73dd0f5087eb61b1a035ea8576`  
		Last Modified: Wed, 16 Dec 2026 00:59:04 GMT  
		Size: 41.7 KB (41660 bytes)  
		MIME: application/vnd.in-toto+json

### `postgres:16-alpine3.24` - linux; arm variant v6

```console
$ docker pull postgres@sha256:4405e8ddcf1bb62da95dce012352e4f2818aa075838f532010fe785df09502ec
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **117.3 MB (117290688 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f8ac366ff72f6a2423471c86c30c43e3479919f8e75a903c8006c818a3d36c39`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["postgres"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:33 GMT
ADD alpine-minirootfs-3.24.4-armhf.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:33 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 01:08:52 GMT
RUN set -eux; 	addgroup -g 70 -S postgres; 	adduser -u 70 -S -D -G postgres -H -h /var/lib/postgresql -s /bin/sh postgres; 		install --verbose --directory --owner postgres --group postgres --mode 1777 /var/lib/postgresql; 		install --verbose --directory --owner postgres --group postgres --mode 3777 /run/postgresql # buildkit
# Wed, 16 Dec 2026 01:08:55 GMT
ENV GOSU_VERSION=1.20
# Wed, 16 Dec 2026 01:08:55 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 16 Dec 2026 01:08:55 GMT
RUN set -eux; ln -svf gosu /usr/local/bin/su-exec; su-exec nobody true # backwards compatibility (removed in PostgreSQL 17+) # buildkit
# Wed, 16 Dec 2026 01:08:55 GMT
ENV LANG=en_US.utf8
# Wed, 16 Dec 2026 01:08:55 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 01:08:55 GMT
ENV PG_MAJOR=16
# Wed, 16 Dec 2026 01:08:55 GMT
ENV PG_VERSION=16.16
# Wed, 16 Dec 2026 01:08:55 GMT
ENV PG_SHA256=9d5cd8633043b75740d5d59749c6b7365e6aeb53c47098b1a5e80bb18f87881a
# Wed, 16 Dec 2026 01:08:55 GMT
ENV DOCKER_PG_LLVM_DEPS=llvm22-dev 		clang22
# Wed, 16 Dec 2026 01:11:53 GMT
RUN set -eux; 		wget -O postgresql.tar.bz2 "https://ftp.postgresql.org/pub/source/v$PG_VERSION/postgresql-$PG_VERSION.tar.bz2"; 	echo "$PG_SHA256 *postgresql.tar.bz2" | sha256sum -c -; 	mkdir -p /usr/src/postgresql; 	tar 		--extract 		--file postgresql.tar.bz2 		--directory /usr/src/postgresql 		--strip-components 1 	; 	rm postgresql.tar.bz2; 		apk add --no-cache --virtual .build-deps 		$DOCKER_PG_LLVM_DEPS 		bison 		coreutils 		dpkg-dev dpkg 		flex 		g++ 		gcc 		krb5-dev 		libc-dev 		libedit-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		openldap-dev 		openssl-dev 		perl-dev 		perl-ipc-run 		perl-utils 		python3-dev 		tcl-dev 		util-linux-dev 		zlib-dev 		icu-dev 		lz4-dev 		zstd-dev 	; 		cd /usr/src/postgresql; 	awk '$1 == "#define" && $2 == "DEFAULT_PGSOCKET_DIR" && $3 == "\"/tmp\"" { $3 = "\"/run/postgresql\""; print; next } { print }' src/include/pg_config_manual.h > src/include/pg_config_manual.h.new; 	grep '/run/postgresql' src/include/pg_config_manual.h.new; 	mv src/include/pg_config_manual.h.new src/include/pg_config_manual.h; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 		export LLVM_CONFIG="/usr/lib/llvm22/bin/llvm-config"; 	export CLANG=clang-22; 		./configure 		--enable-option-checking=fatal 		--build="$gnuArch" 		--enable-integer-datetimes 		--enable-thread-safety 		--enable-tap-tests 		--disable-rpath 		--with-uuid=e2fs 		--with-pgport=5432 		--with-system-tzdata=/usr/share/zoneinfo 		--prefix=/usr/local 		--with-includes=/usr/local/include 		--with-libraries=/usr/local/lib 		--with-gssapi 		--with-icu 		--with-ldap 		--with-libxml 		--with-libxslt 		--with-llvm 		--with-lz4 		--with-openssl 		--with-perl 		--with-python 		--with-tcl 		--with-zstd 	; 	make -j "$(nproc)" world-bin; 	make install-world-bin; 	make -C contrib install; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 			| grep -v -e perl -e python -e tcl 	)"; 	apk add --no-cache --virtual .postgresql-rundeps 		$runDeps 		bash 		tzdata 		zstd 		icu-data-full 		$([ "$(apk --print-arch)" != 'ppc64le' ] && echo 'nss_wrapper') 	; 	apk del --no-network .build-deps; 	cd /; 	rm -rf 		/usr/src/postgresql 		/usr/local/share/doc 		/usr/local/share/man 	; 		postgres --version # buildkit
# Wed, 16 Dec 2026 01:11:54 GMT
RUN set -eux; 	cp -v /usr/local/share/postgresql/postgresql.conf.sample /usr/local/share/postgresql/postgresql.conf.sample.orig; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/local/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/local/share/postgresql/postgresql.conf.sample # buildkit
# Wed, 16 Dec 2026 01:11:54 GMT
ENV PGDATA=/var/lib/postgresql/data
# Wed, 16 Dec 2026 01:11:54 GMT
RUN install --verbose --directory --owner postgres --group postgres --mode 1777 "$PGDATA" # buildkit
# Wed, 16 Dec 2026 01:11:54 GMT
VOLUME [/var/lib/postgresql/data]
# Wed, 16 Dec 2026 01:11:54 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 01:11:54 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Wed, 16 Dec 2026 01:11:54 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 01:11:54 GMT
STOPSIGNAL SIGINT
# Wed, 16 Dec 2026 01:11:54 GMT
EXPOSE map[5432/tcp:{}]
# Wed, 16 Dec 2026 01:11:54 GMT
CMD ["postgres"]
```

-	Layers:
	-	`sha256:bbbd9a2247710d6d877faf0dc146019901aef9271f5acb2dfc6fd59a9f3d0916`  
		Last Modified: Thu, 05 Nov 2026 18:00:37 GMT  
		Size: 3.6 MB (3558401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5d1eba94eeab722a24466cca4e4b7fcced56285e9c238c356d866194cc041359`  
		Last Modified: Wed, 16 Dec 2026 01:12:06 GMT  
		Size: 998.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5a3f81d792daac6361c30f8bffb638dc6968dfa7762f15a33e50bdc87461cfe4`  
		Last Modified: Wed, 16 Dec 2026 01:12:06 GMT  
		Size: 865.4 KB (865397 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b120c621eceb39ef4b4fa0140aa14cbb103ef163cbb5d5fce48defddb41a41c6`  
		Last Modified: Wed, 16 Dec 2026 01:12:06 GMT  
		Size: 174.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:db3e3025bcb6163c81bf23e8ea2b9d8294238c4f7ea7c6dbd26783bb1da0fcad`  
		Last Modified: Wed, 16 Dec 2026 01:12:06 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3c01db1b26555b59a1dfade0fba687af661ae3c341196f5bf10eb28704144098`  
		Last Modified: Wed, 16 Dec 2026 01:12:10 GMT  
		Size: 112.8 MB (112849400 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:64e0b2c962ada0858d4bd75c9ab6a3f23a836a77bb7c0f132eb7ad80d3361966`  
		Last Modified: Wed, 16 Dec 2026 01:12:07 GMT  
		Size: 9.7 KB (9671 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:50cc6346a79c254961b3df22e398521dc3aec7596a5e4992ba6718e4841aaa3f`  
		Last Modified: Wed, 16 Dec 2026 01:12:07 GMT  
		Size: 171.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ab09c323d74c337a1a0231f5cbfb005ed28f264e9755f6f603932edc5e6dd380`  
		Last Modified: Wed, 16 Dec 2026 01:12:07 GMT  
		Size: 6.2 KB (6175 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:96bc1e98c606c3ca80ea16045367467750b3cb1a53319a02ffbd5f1d57963c9d`  
		Last Modified: Wed, 16 Dec 2026 01:12:08 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:16-alpine3.24` - unknown; unknown

```console
$ docker pull postgres@sha256:f7453272e6eb3f764eca285617f1c28338d1c4ed36ae3b0310eb28129d471d69
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **41.6 KB (41600 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b8192c1e595d9e294a7fef6d5636331229ad2b73b8c41be442fd2632414edb48`

```dockerfile
```

-	Layers:
	-	`sha256:8db9d885373e8ec28dda9715d5f0b6e518b8c69e847608fced32bafa16080190`  
		Last Modified: Wed, 16 Dec 2026 01:12:06 GMT  
		Size: 41.6 KB (41600 bytes)  
		MIME: application/vnd.in-toto+json

### `postgres:16-alpine3.24` - linux; arm variant v7

```console
$ docker pull postgres@sha256:cf0591c4b479b3058ccea5174fbb2123b089eceb369aa8bd40bebc5d9522240e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **110.6 MB (110602914 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5c67db68e3c9972cee7d41e34afd8dc4fe0bf86701a24dbf3f649ca42a889554`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["postgres"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:33 GMT
ADD alpine-minirootfs-3.24.4-armv7.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:33 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 01:13:04 GMT
RUN set -eux; 	addgroup -g 70 -S postgres; 	adduser -u 70 -S -D -G postgres -H -h /var/lib/postgresql -s /bin/sh postgres; 		install --verbose --directory --owner postgres --group postgres --mode 1777 /var/lib/postgresql; 		install --verbose --directory --owner postgres --group postgres --mode 3777 /run/postgresql # buildkit
# Wed, 16 Dec 2026 01:13:07 GMT
ENV GOSU_VERSION=1.20
# Wed, 16 Dec 2026 01:13:07 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 16 Dec 2026 01:13:07 GMT
RUN set -eux; ln -svf gosu /usr/local/bin/su-exec; su-exec nobody true # backwards compatibility (removed in PostgreSQL 17+) # buildkit
# Wed, 16 Dec 2026 01:13:07 GMT
ENV LANG=en_US.utf8
# Wed, 16 Dec 2026 01:13:08 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 01:13:08 GMT
ENV PG_MAJOR=16
# Wed, 16 Dec 2026 01:13:08 GMT
ENV PG_VERSION=16.16
# Wed, 16 Dec 2026 01:13:08 GMT
ENV PG_SHA256=9d5cd8633043b75740d5d59749c6b7365e6aeb53c47098b1a5e80bb18f87881a
# Wed, 16 Dec 2026 01:13:08 GMT
ENV DOCKER_PG_LLVM_DEPS=llvm22-dev 		clang22
# Wed, 16 Dec 2026 01:16:02 GMT
RUN set -eux; 		wget -O postgresql.tar.bz2 "https://ftp.postgresql.org/pub/source/v$PG_VERSION/postgresql-$PG_VERSION.tar.bz2"; 	echo "$PG_SHA256 *postgresql.tar.bz2" | sha256sum -c -; 	mkdir -p /usr/src/postgresql; 	tar 		--extract 		--file postgresql.tar.bz2 		--directory /usr/src/postgresql 		--strip-components 1 	; 	rm postgresql.tar.bz2; 		apk add --no-cache --virtual .build-deps 		$DOCKER_PG_LLVM_DEPS 		bison 		coreutils 		dpkg-dev dpkg 		flex 		g++ 		gcc 		krb5-dev 		libc-dev 		libedit-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		openldap-dev 		openssl-dev 		perl-dev 		perl-ipc-run 		perl-utils 		python3-dev 		tcl-dev 		util-linux-dev 		zlib-dev 		icu-dev 		lz4-dev 		zstd-dev 	; 		cd /usr/src/postgresql; 	awk '$1 == "#define" && $2 == "DEFAULT_PGSOCKET_DIR" && $3 == "\"/tmp\"" { $3 = "\"/run/postgresql\""; print; next } { print }' src/include/pg_config_manual.h > src/include/pg_config_manual.h.new; 	grep '/run/postgresql' src/include/pg_config_manual.h.new; 	mv src/include/pg_config_manual.h.new src/include/pg_config_manual.h; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 		export LLVM_CONFIG="/usr/lib/llvm22/bin/llvm-config"; 	export CLANG=clang-22; 		./configure 		--enable-option-checking=fatal 		--build="$gnuArch" 		--enable-integer-datetimes 		--enable-thread-safety 		--enable-tap-tests 		--disable-rpath 		--with-uuid=e2fs 		--with-pgport=5432 		--with-system-tzdata=/usr/share/zoneinfo 		--prefix=/usr/local 		--with-includes=/usr/local/include 		--with-libraries=/usr/local/lib 		--with-gssapi 		--with-icu 		--with-ldap 		--with-libxml 		--with-libxslt 		--with-llvm 		--with-lz4 		--with-openssl 		--with-perl 		--with-python 		--with-tcl 		--with-zstd 	; 	make -j "$(nproc)" world-bin; 	make install-world-bin; 	make -C contrib install; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 			| grep -v -e perl -e python -e tcl 	)"; 	apk add --no-cache --virtual .postgresql-rundeps 		$runDeps 		bash 		tzdata 		zstd 		icu-data-full 		$([ "$(apk --print-arch)" != 'ppc64le' ] && echo 'nss_wrapper') 	; 	apk del --no-network .build-deps; 	cd /; 	rm -rf 		/usr/src/postgresql 		/usr/local/share/doc 		/usr/local/share/man 	; 		postgres --version # buildkit
# Wed, 16 Dec 2026 01:16:02 GMT
RUN set -eux; 	cp -v /usr/local/share/postgresql/postgresql.conf.sample /usr/local/share/postgresql/postgresql.conf.sample.orig; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/local/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/local/share/postgresql/postgresql.conf.sample # buildkit
# Wed, 16 Dec 2026 01:16:02 GMT
ENV PGDATA=/var/lib/postgresql/data
# Wed, 16 Dec 2026 01:16:02 GMT
RUN install --verbose --directory --owner postgres --group postgres --mode 1777 "$PGDATA" # buildkit
# Wed, 16 Dec 2026 01:16:02 GMT
VOLUME [/var/lib/postgresql/data]
# Wed, 16 Dec 2026 01:16:02 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 01:16:02 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Wed, 16 Dec 2026 01:16:02 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 01:16:02 GMT
STOPSIGNAL SIGINT
# Wed, 16 Dec 2026 01:16:02 GMT
EXPOSE map[5432/tcp:{}]
# Wed, 16 Dec 2026 01:16:02 GMT
CMD ["postgres"]
```

-	Layers:
	-	`sha256:65a28aac190acedef9641ef1fe0a534d87761f771c07944b54d40fcab2536913`  
		Last Modified: Thu, 05 Nov 2026 18:00:41 GMT  
		Size: 3.3 MB (3267733 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:635a05366b52a6e597736e85af4a0b7664eb40e228f90b14f8fadea3edcfc74d`  
		Last Modified: Wed, 16 Dec 2026 01:16:16 GMT  
		Size: 997.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:146a5551ae3f09ed71f2fc6526cee3beb26c4071562bc7237e96049510fd1273`  
		Last Modified: Wed, 16 Dec 2026 01:16:16 GMT  
		Size: 865.4 KB (865409 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e5058609a58e51222da8088fb654ecef97923163a8765ff30766d028444131ce`  
		Last Modified: Wed, 16 Dec 2026 01:16:16 GMT  
		Size: 174.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fdb5e8d8cfef20da08deecf1b900d9390295cafb3d3ac5e4a4623f5d91b6bd13`  
		Last Modified: Wed, 16 Dec 2026 01:16:16 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ed24950b4f06ef18d88114934d61f410b40c70ff7ce442e4cab6fe3533d45a43`  
		Last Modified: Wed, 16 Dec 2026 01:16:20 GMT  
		Size: 106.5 MB (106452291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bb52d0498eef07be7b75773cd49e175fa154aaf859a2a149784c659007d8252e`  
		Last Modified: Wed, 16 Dec 2026 01:16:17 GMT  
		Size: 9.7 KB (9669 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:099387a2f1d60d8ba088f245a4b08134733e65de2bcce440b4f4c5ab117825ca`  
		Last Modified: Wed, 16 Dec 2026 01:16:17 GMT  
		Size: 170.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1a29c2216cc6b7abe268aa3baf22a7bebb9dcbdf0566f7d8da7fa13130ae8362`  
		Last Modified: Wed, 16 Dec 2026 01:16:17 GMT  
		Size: 6.2 KB (6173 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a7f498b10ffac39ab2b297a562b2b6f7cb9a2608f18584bacf93cdda798c2d4a`  
		Last Modified: Wed, 16 Dec 2026 01:16:19 GMT  
		Size: 182.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:16-alpine3.24` - unknown; unknown

```console
$ docker pull postgres@sha256:af7ce926fb67b8b042ff3a0e0bc625ac7eeb48f8bad11c1f5df5894b807e138e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **658.8 KB (658785 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:21b81898dd53b44c5bc5530413924b97b11c88a4e8cee9361c1341e2dc86d9f2`

```dockerfile
```

-	Layers:
	-	`sha256:b91ce3052503666e2b37890f446d59dc2aae96a44661b18fd48234a60f30578a`  
		Last Modified: Wed, 16 Dec 2026 01:16:16 GMT  
		Size: 617.0 KB (616970 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:cb595631d8d55f1c56ad3c47719efc9a9527e48d9dbeabdc8af912c2a880684d`  
		Last Modified: Wed, 16 Dec 2026 01:16:16 GMT  
		Size: 41.8 KB (41815 bytes)  
		MIME: application/vnd.in-toto+json

### `postgres:16-alpine3.24` - linux; arm64 variant v8

```console
$ docker pull postgres@sha256:1f023d64096f302ab1b7b12d30e41582749f73feececa0853ae9146280345d2d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **119.5 MB (119544681 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5f34de299c8a7de90d464702a7389a158370996a6ed88e2bfdc8bf7503b5491e`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["postgres"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:31 GMT
ADD alpine-minirootfs-3.24.4-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:31 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 00:56:29 GMT
RUN set -eux; 	addgroup -g 70 -S postgres; 	adduser -u 70 -S -D -G postgres -H -h /var/lib/postgresql -s /bin/sh postgres; 		install --verbose --directory --owner postgres --group postgres --mode 1777 /var/lib/postgresql; 		install --verbose --directory --owner postgres --group postgres --mode 3777 /run/postgresql # buildkit
# Wed, 16 Dec 2026 00:56:32 GMT
ENV GOSU_VERSION=1.20
# Wed, 16 Dec 2026 00:56:32 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 16 Dec 2026 00:56:32 GMT
RUN set -eux; ln -svf gosu /usr/local/bin/su-exec; su-exec nobody true # backwards compatibility (removed in PostgreSQL 17+) # buildkit
# Wed, 16 Dec 2026 00:56:32 GMT
ENV LANG=en_US.utf8
# Wed, 16 Dec 2026 00:56:32 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 00:56:32 GMT
ENV PG_MAJOR=16
# Wed, 16 Dec 2026 00:56:32 GMT
ENV PG_VERSION=16.16
# Wed, 16 Dec 2026 00:56:32 GMT
ENV PG_SHA256=9d5cd8633043b75740d5d59749c6b7365e6aeb53c47098b1a5e80bb18f87881a
# Wed, 16 Dec 2026 00:56:32 GMT
ENV DOCKER_PG_LLVM_DEPS=llvm22-dev 		clang22
# Wed, 16 Dec 2026 00:58:54 GMT
RUN set -eux; 		wget -O postgresql.tar.bz2 "https://ftp.postgresql.org/pub/source/v$PG_VERSION/postgresql-$PG_VERSION.tar.bz2"; 	echo "$PG_SHA256 *postgresql.tar.bz2" | sha256sum -c -; 	mkdir -p /usr/src/postgresql; 	tar 		--extract 		--file postgresql.tar.bz2 		--directory /usr/src/postgresql 		--strip-components 1 	; 	rm postgresql.tar.bz2; 		apk add --no-cache --virtual .build-deps 		$DOCKER_PG_LLVM_DEPS 		bison 		coreutils 		dpkg-dev dpkg 		flex 		g++ 		gcc 		krb5-dev 		libc-dev 		libedit-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		openldap-dev 		openssl-dev 		perl-dev 		perl-ipc-run 		perl-utils 		python3-dev 		tcl-dev 		util-linux-dev 		zlib-dev 		icu-dev 		lz4-dev 		zstd-dev 	; 		cd /usr/src/postgresql; 	awk '$1 == "#define" && $2 == "DEFAULT_PGSOCKET_DIR" && $3 == "\"/tmp\"" { $3 = "\"/run/postgresql\""; print; next } { print }' src/include/pg_config_manual.h > src/include/pg_config_manual.h.new; 	grep '/run/postgresql' src/include/pg_config_manual.h.new; 	mv src/include/pg_config_manual.h.new src/include/pg_config_manual.h; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 		export LLVM_CONFIG="/usr/lib/llvm22/bin/llvm-config"; 	export CLANG=clang-22; 		./configure 		--enable-option-checking=fatal 		--build="$gnuArch" 		--enable-integer-datetimes 		--enable-thread-safety 		--enable-tap-tests 		--disable-rpath 		--with-uuid=e2fs 		--with-pgport=5432 		--with-system-tzdata=/usr/share/zoneinfo 		--prefix=/usr/local 		--with-includes=/usr/local/include 		--with-libraries=/usr/local/lib 		--with-gssapi 		--with-icu 		--with-ldap 		--with-libxml 		--with-libxslt 		--with-llvm 		--with-lz4 		--with-openssl 		--with-perl 		--with-python 		--with-tcl 		--with-zstd 	; 	make -j "$(nproc)" world-bin; 	make install-world-bin; 	make -C contrib install; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 			| grep -v -e perl -e python -e tcl 	)"; 	apk add --no-cache --virtual .postgresql-rundeps 		$runDeps 		bash 		tzdata 		zstd 		icu-data-full 		$([ "$(apk --print-arch)" != 'ppc64le' ] && echo 'nss_wrapper') 	; 	apk del --no-network .build-deps; 	cd /; 	rm -rf 		/usr/src/postgresql 		/usr/local/share/doc 		/usr/local/share/man 	; 		postgres --version # buildkit
# Wed, 16 Dec 2026 00:58:54 GMT
RUN set -eux; 	cp -v /usr/local/share/postgresql/postgresql.conf.sample /usr/local/share/postgresql/postgresql.conf.sample.orig; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/local/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/local/share/postgresql/postgresql.conf.sample # buildkit
# Wed, 16 Dec 2026 00:58:54 GMT
ENV PGDATA=/var/lib/postgresql/data
# Wed, 16 Dec 2026 00:58:54 GMT
RUN install --verbose --directory --owner postgres --group postgres --mode 1777 "$PGDATA" # buildkit
# Wed, 16 Dec 2026 00:58:54 GMT
VOLUME [/var/lib/postgresql/data]
# Wed, 16 Dec 2026 00:58:55 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 00:58:55 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Wed, 16 Dec 2026 00:58:55 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 00:58:55 GMT
STOPSIGNAL SIGINT
# Wed, 16 Dec 2026 00:58:55 GMT
EXPOSE map[5432/tcp:{}]
# Wed, 16 Dec 2026 00:58:55 GMT
CMD ["postgres"]
```

-	Layers:
	-	`sha256:b90627b8f4292fd3cb63f0f27f0b11c37f04ba88ef3b78d4948ea0ace18c85e9`  
		Last Modified: Thu, 05 Nov 2026 18:00:38 GMT  
		Size: 4.2 MB (4190595 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c94c000e707448e328f5562dba438d6d52ac43588e0163d086ab8e9b54ea95e5`  
		Last Modified: Wed, 16 Dec 2026 00:59:11 GMT  
		Size: 996.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:643340e1c95fe8761ffb3740a1a297e11c50f354730baf2a3db30ad6c1bbd84a`  
		Last Modified: Wed, 16 Dec 2026 00:59:11 GMT  
		Size: 852.8 KB (852818 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:28d77f8063693e50804dbcb661f6f1f179ca9d280fb0c457f8c88a53d093c5dd`  
		Last Modified: Wed, 16 Dec 2026 00:59:11 GMT  
		Size: 172.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:965887db76e1d9842a57b5ccb0741123eba57d7159208e79067c03b8f12a0660`  
		Last Modified: Wed, 16 Dec 2026 00:59:11 GMT  
		Size: 114.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5af33ddac8ac7532d56236c8eeecd221f91a0f08df9e58a1f692367db9d4142c`  
		Last Modified: Wed, 16 Dec 2026 00:59:15 GMT  
		Size: 114.5 MB (114483790 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2514a66420ab8f03167d876e00b68aac78442d3534ea63c3c48ecf888d622d98`  
		Last Modified: Wed, 16 Dec 2026 00:59:12 GMT  
		Size: 9.7 KB (9671 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:38bda03ea91f65c9d323305b0799e6f550cf2f8661cbbbc295d603187561c9b0`  
		Last Modified: Wed, 16 Dec 2026 00:59:12 GMT  
		Size: 167.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ce652740f7254076291b7b4d6af79474563b9af606a497bb28fba25e5092c8b1`  
		Last Modified: Wed, 16 Dec 2026 00:59:12 GMT  
		Size: 6.2 KB (6174 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:465f8d28d0cb91cd09cc203b5669de8959685230ec658cd1c736c4a1cd37bd02`  
		Last Modified: Wed, 16 Dec 2026 00:59:13 GMT  
		Size: 184.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:16-alpine3.24` - unknown; unknown

```console
$ docker pull postgres@sha256:ea4ce9cc204e92e10ef74520872e10c6cac5d4bdad50d0c7e149d4d004d67744
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **658.9 KB (658927 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c83ba2e9fbb2708ab658fe7c802ad11b284f4b84170ced9897ef7880e5851e3d`

```dockerfile
```

-	Layers:
	-	`sha256:0a2866c8a15f2e05a07b49cb6b8f60073fa9a7e732e9847e559faf9ffae59280`  
		Last Modified: Wed, 16 Dec 2026 00:59:11 GMT  
		Size: 617.1 KB (617082 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:14ac6d5aa68e64e76ed2e700052aeec7b7679670860a29d68135dfe0918a15c4`  
		Last Modified: Wed, 16 Dec 2026 00:59:11 GMT  
		Size: 41.8 KB (41845 bytes)  
		MIME: application/vnd.in-toto+json

### `postgres:16-alpine3.24` - linux; 386

```console
$ docker pull postgres@sha256:40bd39277b7e6288a10b4efc35932157d74b74044f648b4658ff7bd050a6872c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **128.0 MB (128038062 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2577b6d40908806ee16758a8aea2cff2b0d931876e7d125c9313dce826d0d6af`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["postgres"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:36 GMT
ADD alpine-minirootfs-3.24.4-x86.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:36 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 00:58:26 GMT
RUN set -eux; 	addgroup -g 70 -S postgres; 	adduser -u 70 -S -D -G postgres -H -h /var/lib/postgresql -s /bin/sh postgres; 		install --verbose --directory --owner postgres --group postgres --mode 1777 /var/lib/postgresql; 		install --verbose --directory --owner postgres --group postgres --mode 3777 /run/postgresql # buildkit
# Wed, 16 Dec 2026 00:58:29 GMT
ENV GOSU_VERSION=1.20
# Wed, 16 Dec 2026 00:58:29 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 16 Dec 2026 01:01:44 GMT
RUN set -eux; ln -svf gosu /usr/local/bin/su-exec; su-exec nobody true # backwards compatibility (removed in PostgreSQL 17+) # buildkit
# Wed, 16 Dec 2026 01:01:44 GMT
ENV LANG=en_US.utf8
# Wed, 16 Dec 2026 01:01:45 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 01:01:45 GMT
ENV PG_MAJOR=16
# Wed, 16 Dec 2026 01:01:45 GMT
ENV PG_VERSION=16.16
# Wed, 16 Dec 2026 01:01:45 GMT
ENV PG_SHA256=9d5cd8633043b75740d5d59749c6b7365e6aeb53c47098b1a5e80bb18f87881a
# Wed, 16 Dec 2026 01:01:45 GMT
ENV DOCKER_PG_LLVM_DEPS=llvm22-dev 		clang22
# Wed, 16 Dec 2026 01:04:22 GMT
RUN set -eux; 		wget -O postgresql.tar.bz2 "https://ftp.postgresql.org/pub/source/v$PG_VERSION/postgresql-$PG_VERSION.tar.bz2"; 	echo "$PG_SHA256 *postgresql.tar.bz2" | sha256sum -c -; 	mkdir -p /usr/src/postgresql; 	tar 		--extract 		--file postgresql.tar.bz2 		--directory /usr/src/postgresql 		--strip-components 1 	; 	rm postgresql.tar.bz2; 		apk add --no-cache --virtual .build-deps 		$DOCKER_PG_LLVM_DEPS 		bison 		coreutils 		dpkg-dev dpkg 		flex 		g++ 		gcc 		krb5-dev 		libc-dev 		libedit-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		openldap-dev 		openssl-dev 		perl-dev 		perl-ipc-run 		perl-utils 		python3-dev 		tcl-dev 		util-linux-dev 		zlib-dev 		icu-dev 		lz4-dev 		zstd-dev 	; 		cd /usr/src/postgresql; 	awk '$1 == "#define" && $2 == "DEFAULT_PGSOCKET_DIR" && $3 == "\"/tmp\"" { $3 = "\"/run/postgresql\""; print; next } { print }' src/include/pg_config_manual.h > src/include/pg_config_manual.h.new; 	grep '/run/postgresql' src/include/pg_config_manual.h.new; 	mv src/include/pg_config_manual.h.new src/include/pg_config_manual.h; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 		export LLVM_CONFIG="/usr/lib/llvm22/bin/llvm-config"; 	export CLANG=clang-22; 		./configure 		--enable-option-checking=fatal 		--build="$gnuArch" 		--enable-integer-datetimes 		--enable-thread-safety 		--enable-tap-tests 		--disable-rpath 		--with-uuid=e2fs 		--with-pgport=5432 		--with-system-tzdata=/usr/share/zoneinfo 		--prefix=/usr/local 		--with-includes=/usr/local/include 		--with-libraries=/usr/local/lib 		--with-gssapi 		--with-icu 		--with-ldap 		--with-libxml 		--with-libxslt 		--with-llvm 		--with-lz4 		--with-openssl 		--with-perl 		--with-python 		--with-tcl 		--with-zstd 	; 	make -j "$(nproc)" world-bin; 	make install-world-bin; 	make -C contrib install; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 			| grep -v -e perl -e python -e tcl 	)"; 	apk add --no-cache --virtual .postgresql-rundeps 		$runDeps 		bash 		tzdata 		zstd 		icu-data-full 		$([ "$(apk --print-arch)" != 'ppc64le' ] && echo 'nss_wrapper') 	; 	apk del --no-network .build-deps; 	cd /; 	rm -rf 		/usr/src/postgresql 		/usr/local/share/doc 		/usr/local/share/man 	; 		postgres --version # buildkit
# Wed, 16 Dec 2026 01:04:23 GMT
RUN set -eux; 	cp -v /usr/local/share/postgresql/postgresql.conf.sample /usr/local/share/postgresql/postgresql.conf.sample.orig; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/local/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/local/share/postgresql/postgresql.conf.sample # buildkit
# Wed, 16 Dec 2026 01:04:23 GMT
ENV PGDATA=/var/lib/postgresql/data
# Wed, 16 Dec 2026 01:04:23 GMT
RUN install --verbose --directory --owner postgres --group postgres --mode 1777 "$PGDATA" # buildkit
# Wed, 16 Dec 2026 01:04:23 GMT
VOLUME [/var/lib/postgresql/data]
# Wed, 16 Dec 2026 01:04:23 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 01:04:23 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Wed, 16 Dec 2026 01:04:23 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 01:04:23 GMT
STOPSIGNAL SIGINT
# Wed, 16 Dec 2026 01:04:23 GMT
EXPOSE map[5432/tcp:{}]
# Wed, 16 Dec 2026 01:04:23 GMT
CMD ["postgres"]
```

-	Layers:
	-	`sha256:06411751d8457a2918efa7465118355ef368f933fb66e52d872db258f1e92e7e`  
		Last Modified: Thu, 05 Nov 2026 18:00:44 GMT  
		Size: 3.7 MB (3680361 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f52d0845df9e035a61e6c2e444a4e7a35a7511ffb61f38905c12965f13ce7d43`  
		Last Modified: Wed, 16 Dec 2026 01:01:36 GMT  
		Size: 995.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7c69e3cad62643a87dbb7b77b54144699e4832d112a0546925bf4b2bb46e2acf`  
		Last Modified: Wed, 16 Dec 2026 01:01:36 GMT  
		Size: 869.8 KB (869817 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:57f26c0377116e760e54c2b2f86ccb6f14d4f7e7584ae9c17265310ba3f44a9b`  
		Last Modified: Wed, 16 Dec 2026 01:04:40 GMT  
		Size: 175.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:465f11d0121b2b53ccc6ee2012c82b45a02febb7b5b8f954d90913307e825b78`  
		Last Modified: Wed, 16 Dec 2026 01:04:40 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e1db421088a2da42fcf14bb0739866d73bc411f23a8b9f5c14bf45959dcb92f0`  
		Last Modified: Wed, 16 Dec 2026 01:04:43 GMT  
		Size: 123.5 MB (123470401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f48c0beb8ae42ec274c55e86d8bb686af5af0683d0cf86c96e36571dd792fd88`  
		Last Modified: Wed, 16 Dec 2026 01:04:40 GMT  
		Size: 9.7 KB (9671 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cfe84d7d318cd5b1919acc87b5ffe3cf3f44de29af896c0e5baff771c249843e`  
		Last Modified: Wed, 16 Dec 2026 01:04:41 GMT  
		Size: 170.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:23204238ffceab0068ec9810ccca699b8141d16967cbc59c6220d6b164988b0c`  
		Last Modified: Wed, 16 Dec 2026 01:04:41 GMT  
		Size: 6.2 KB (6173 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0d95461838002fb672948408c21030bd2eb672d4a658b67e8e5ad2d39881c5ff`  
		Last Modified: Wed, 16 Dec 2026 01:04:41 GMT  
		Size: 183.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:16-alpine3.24` - unknown; unknown

```console
$ docker pull postgres@sha256:8352740a2c4bbe195f2886c043210e273805d085c32732e2e13be3e2e805fac6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **659.1 KB (659108 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:14c8c8cdf0826c84fe4b3d99919179a91178740f4df2c75de1d41ad236d4b899`

```dockerfile
```

-	Layers:
	-	`sha256:5a3f99a839232913d486f0727b51fe8de80b8e8dc5a6ea31d64430ff2dde8e01`  
		Last Modified: Wed, 16 Dec 2026 01:04:40 GMT  
		Size: 617.5 KB (617485 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ebfa6854ced8ab407858e9f99cb96f2ae141fa1f81361a4112ca1da422720fc7`  
		Last Modified: Wed, 16 Dec 2026 01:04:40 GMT  
		Size: 41.6 KB (41623 bytes)  
		MIME: application/vnd.in-toto+json

### `postgres:16-alpine3.24` - linux; ppc64le

```console
$ docker pull postgres@sha256:cd944ec9ed422f083f8afd45c1ea9777da742ab1be6b043807fbe8741e4b14ac
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **123.7 MB (123692473 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6af65f3b18e97f86eeb14569aa55e34c807063c32e8d2942f7d875ee716546c1`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["postgres"]`

```dockerfile
# Thu, 05 Nov 2026 20:43:48 GMT
ADD alpine-minirootfs-3.24.4-ppc64le.tar.gz / # buildkit
# Thu, 05 Nov 2026 20:43:48 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 00:56:19 GMT
RUN set -eux; 	addgroup -g 70 -S postgres; 	adduser -u 70 -S -D -G postgres -H -h /var/lib/postgresql -s /bin/sh postgres; 		install --verbose --directory --owner postgres --group postgres --mode 1777 /var/lib/postgresql; 		install --verbose --directory --owner postgres --group postgres --mode 3777 /run/postgresql # buildkit
# Wed, 16 Dec 2026 00:56:23 GMT
ENV GOSU_VERSION=1.20
# Wed, 16 Dec 2026 00:56:23 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 16 Dec 2026 01:16:43 GMT
RUN set -eux; ln -svf gosu /usr/local/bin/su-exec; su-exec nobody true # backwards compatibility (removed in PostgreSQL 17+) # buildkit
# Wed, 16 Dec 2026 01:16:43 GMT
ENV LANG=en_US.utf8
# Wed, 16 Dec 2026 01:16:43 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 01:16:43 GMT
ENV PG_MAJOR=16
# Wed, 16 Dec 2026 01:16:43 GMT
ENV PG_VERSION=16.16
# Wed, 16 Dec 2026 01:16:43 GMT
ENV PG_SHA256=9d5cd8633043b75740d5d59749c6b7365e6aeb53c47098b1a5e80bb18f87881a
# Wed, 16 Dec 2026 01:16:43 GMT
ENV DOCKER_PG_LLVM_DEPS=llvm22-dev 		clang22
# Wed, 16 Dec 2026 01:20:23 GMT
RUN set -eux; 		wget -O postgresql.tar.bz2 "https://ftp.postgresql.org/pub/source/v$PG_VERSION/postgresql-$PG_VERSION.tar.bz2"; 	echo "$PG_SHA256 *postgresql.tar.bz2" | sha256sum -c -; 	mkdir -p /usr/src/postgresql; 	tar 		--extract 		--file postgresql.tar.bz2 		--directory /usr/src/postgresql 		--strip-components 1 	; 	rm postgresql.tar.bz2; 		apk add --no-cache --virtual .build-deps 		$DOCKER_PG_LLVM_DEPS 		bison 		coreutils 		dpkg-dev dpkg 		flex 		g++ 		gcc 		krb5-dev 		libc-dev 		libedit-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		openldap-dev 		openssl-dev 		perl-dev 		perl-ipc-run 		perl-utils 		python3-dev 		tcl-dev 		util-linux-dev 		zlib-dev 		icu-dev 		lz4-dev 		zstd-dev 	; 		cd /usr/src/postgresql; 	awk '$1 == "#define" && $2 == "DEFAULT_PGSOCKET_DIR" && $3 == "\"/tmp\"" { $3 = "\"/run/postgresql\""; print; next } { print }' src/include/pg_config_manual.h > src/include/pg_config_manual.h.new; 	grep '/run/postgresql' src/include/pg_config_manual.h.new; 	mv src/include/pg_config_manual.h.new src/include/pg_config_manual.h; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 		export LLVM_CONFIG="/usr/lib/llvm22/bin/llvm-config"; 	export CLANG=clang-22; 		./configure 		--enable-option-checking=fatal 		--build="$gnuArch" 		--enable-integer-datetimes 		--enable-thread-safety 		--enable-tap-tests 		--disable-rpath 		--with-uuid=e2fs 		--with-pgport=5432 		--with-system-tzdata=/usr/share/zoneinfo 		--prefix=/usr/local 		--with-includes=/usr/local/include 		--with-libraries=/usr/local/lib 		--with-gssapi 		--with-icu 		--with-ldap 		--with-libxml 		--with-libxslt 		--with-llvm 		--with-lz4 		--with-openssl 		--with-perl 		--with-python 		--with-tcl 		--with-zstd 	; 	make -j "$(nproc)" world-bin; 	make install-world-bin; 	make -C contrib install; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 			| grep -v -e perl -e python -e tcl 	)"; 	apk add --no-cache --virtual .postgresql-rundeps 		$runDeps 		bash 		tzdata 		zstd 		icu-data-full 		$([ "$(apk --print-arch)" != 'ppc64le' ] && echo 'nss_wrapper') 	; 	apk del --no-network .build-deps; 	cd /; 	rm -rf 		/usr/src/postgresql 		/usr/local/share/doc 		/usr/local/share/man 	; 		postgres --version # buildkit
# Wed, 16 Dec 2026 01:20:23 GMT
RUN set -eux; 	cp -v /usr/local/share/postgresql/postgresql.conf.sample /usr/local/share/postgresql/postgresql.conf.sample.orig; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/local/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/local/share/postgresql/postgresql.conf.sample # buildkit
# Wed, 16 Dec 2026 01:20:23 GMT
ENV PGDATA=/var/lib/postgresql/data
# Wed, 16 Dec 2026 01:20:24 GMT
RUN install --verbose --directory --owner postgres --group postgres --mode 1777 "$PGDATA" # buildkit
# Wed, 16 Dec 2026 01:20:24 GMT
VOLUME [/var/lib/postgresql/data]
# Wed, 16 Dec 2026 01:20:24 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 01:20:25 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Wed, 16 Dec 2026 01:20:25 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 01:20:25 GMT
STOPSIGNAL SIGINT
# Wed, 16 Dec 2026 01:20:25 GMT
EXPOSE map[5432/tcp:{}]
# Wed, 16 Dec 2026 01:20:25 GMT
CMD ["postgres"]
```

-	Layers:
	-	`sha256:63173c91ecfa1a1b450c7163702444fba0c00b8e569a0f194cae56e03a995608`  
		Last Modified: Thu, 05 Nov 2026 20:43:59 GMT  
		Size: 3.8 MB (3821920 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d8c905f5d60383ee9177a053a1dc5065d7fbced6bd92dbc1d07b9ddb159899e4`  
		Last Modified: Wed, 16 Dec 2026 01:01:59 GMT  
		Size: 997.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e0860ac8994d31111b53ecb18e1fe7cdbf850fa48e638532824e2ee3eedadd61`  
		Last Modified: Wed, 16 Dec 2026 01:01:59 GMT  
		Size: 858.0 KB (857995 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b2440e682d47864f816fcc1ced7429164970cab0deb5b4948afdc15a486c1631`  
		Last Modified: Wed, 16 Dec 2026 01:21:04 GMT  
		Size: 176.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d28a4f4386157c63cc0fa3048160f2bcb3a6fcc69a1e47bf872d02efb11394a9`  
		Last Modified: Wed, 16 Dec 2026 01:21:04 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5119ddf3a1f9c3b408bbca1489a2a20967c3911f1f5b7b8f54d5e364d4d8c83a`  
		Last Modified: Wed, 16 Dec 2026 01:21:07 GMT  
		Size: 119.0 MB (118995071 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:114f5f838e6de2af126485e916bdcae7ceb057de78ff7a99465b60f2b267e14e`  
		Last Modified: Wed, 16 Dec 2026 01:21:04 GMT  
		Size: 9.7 KB (9670 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a774abffa640348f09f8bd6e97334eb1ad6491dc6937aecc62beaf22cf25529a`  
		Last Modified: Wed, 16 Dec 2026 01:21:05 GMT  
		Size: 172.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:72826249ebf7ec729334bd015327cded43deea883af2978648900bc455215245`  
		Last Modified: Wed, 16 Dec 2026 01:21:05 GMT  
		Size: 6.2 KB (6173 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:366d47675020cb758ef05200e162bd2f6773538f3539cddc54e2d436133ae76d`  
		Last Modified: Wed, 16 Dec 2026 01:21:06 GMT  
		Size: 183.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:16-alpine3.24` - unknown; unknown

```console
$ docker pull postgres@sha256:0c57dcba4e6201e8c191ef5358d6ff68e68500aafb043fce6254adc5000d9cd6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **657.0 KB (656995 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f8cfa40692627679a694d0dc944945581c8ef423c82bbbbe1b9d6191712eaab1`

```dockerfile
```

-	Layers:
	-	`sha256:2195a7ad4c222200d52249405840f34da7176da3d5e69acf41b9138e26aed489`  
		Last Modified: Wed, 16 Dec 2026 01:21:04 GMT  
		Size: 615.3 KB (615289 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:554baff1fb286bc367d02ef340f88fe066339e2c236d9ddb2dc28c57a9392a6d`  
		Last Modified: Wed, 16 Dec 2026 01:21:04 GMT  
		Size: 41.7 KB (41706 bytes)  
		MIME: application/vnd.in-toto+json

### `postgres:16-alpine3.24` - linux; riscv64

```console
$ docker pull postgres@sha256:95bb6a9ffbed0226eeb26d79e11887bb2de4ff01475a1ba1d187447dc762befa
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **123.4 MB (123395661 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e8043a39a194db7222a44fbfec6ef55f85d8b775163d7bc823538eaa3e38f503`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["postgres"]`

```dockerfile
# Sun, 08 Nov 2026 12:33:46 GMT
ADD alpine-minirootfs-3.24.4-riscv64.tar.gz / # buildkit
# Sun, 08 Nov 2026 12:33:46 GMT
CMD ["/bin/sh"]
# Sat, 21 Nov 2026 14:21:12 GMT
RUN set -eux; 	addgroup -g 70 -S postgres; 	adduser -u 70 -S -D -G postgres -H -h /var/lib/postgresql -s /bin/sh postgres; 		install --verbose --directory --owner postgres --group postgres --mode 1777 /var/lib/postgresql; 		install --verbose --directory --owner postgres --group postgres --mode 3777 /run/postgresql # buildkit
# Sat, 21 Nov 2026 14:21:24 GMT
ENV GOSU_VERSION=1.20
# Sat, 21 Nov 2026 14:21:24 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Sun, 20 Dec 2026 15:26:26 GMT
RUN set -eux; ln -svf gosu /usr/local/bin/su-exec; su-exec nobody true # backwards compatibility (removed in PostgreSQL 17+) # buildkit
# Sun, 20 Dec 2026 15:26:26 GMT
ENV LANG=en_US.utf8
# Sun, 20 Dec 2026 15:26:26 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Sun, 20 Dec 2026 15:26:26 GMT
ENV PG_MAJOR=16
# Sun, 20 Dec 2026 15:26:26 GMT
ENV PG_VERSION=16.16
# Sun, 20 Dec 2026 15:26:26 GMT
ENV PG_SHA256=9d5cd8633043b75740d5d59749c6b7365e6aeb53c47098b1a5e80bb18f87881a
# Sun, 20 Dec 2026 15:26:26 GMT
ENV DOCKER_PG_LLVM_DEPS=llvm22-dev 		clang22
# Mon, 21 Dec 2026 11:39:19 GMT
RUN set -eux; 		wget -O postgresql.tar.bz2 "https://ftp.postgresql.org/pub/source/v$PG_VERSION/postgresql-$PG_VERSION.tar.bz2"; 	echo "$PG_SHA256 *postgresql.tar.bz2" | sha256sum -c -; 	mkdir -p /usr/src/postgresql; 	tar 		--extract 		--file postgresql.tar.bz2 		--directory /usr/src/postgresql 		--strip-components 1 	; 	rm postgresql.tar.bz2; 		apk add --no-cache --virtual .build-deps 		$DOCKER_PG_LLVM_DEPS 		bison 		coreutils 		dpkg-dev dpkg 		flex 		g++ 		gcc 		krb5-dev 		libc-dev 		libedit-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		openldap-dev 		openssl-dev 		perl-dev 		perl-ipc-run 		perl-utils 		python3-dev 		tcl-dev 		util-linux-dev 		zlib-dev 		icu-dev 		lz4-dev 		zstd-dev 	; 		cd /usr/src/postgresql; 	awk '$1 == "#define" && $2 == "DEFAULT_PGSOCKET_DIR" && $3 == "\"/tmp\"" { $3 = "\"/run/postgresql\""; print; next } { print }' src/include/pg_config_manual.h > src/include/pg_config_manual.h.new; 	grep '/run/postgresql' src/include/pg_config_manual.h.new; 	mv src/include/pg_config_manual.h.new src/include/pg_config_manual.h; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 		export LLVM_CONFIG="/usr/lib/llvm22/bin/llvm-config"; 	export CLANG=clang-22; 		./configure 		--enable-option-checking=fatal 		--build="$gnuArch" 		--enable-integer-datetimes 		--enable-thread-safety 		--enable-tap-tests 		--disable-rpath 		--with-uuid=e2fs 		--with-pgport=5432 		--with-system-tzdata=/usr/share/zoneinfo 		--prefix=/usr/local 		--with-includes=/usr/local/include 		--with-libraries=/usr/local/lib 		--with-gssapi 		--with-icu 		--with-ldap 		--with-libxml 		--with-libxslt 		--with-llvm 		--with-lz4 		--with-openssl 		--with-perl 		--with-python 		--with-tcl 		--with-zstd 	; 	make -j "$(nproc)" world-bin; 	make install-world-bin; 	make -C contrib install; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 			| grep -v -e perl -e python -e tcl 	)"; 	apk add --no-cache --virtual .postgresql-rundeps 		$runDeps 		bash 		tzdata 		zstd 		icu-data-full 		$([ "$(apk --print-arch)" != 'ppc64le' ] && echo 'nss_wrapper') 	; 	apk del --no-network .build-deps; 	cd /; 	rm -rf 		/usr/src/postgresql 		/usr/local/share/doc 		/usr/local/share/man 	; 		postgres --version # buildkit
# Mon, 21 Dec 2026 11:39:20 GMT
RUN set -eux; 	cp -v /usr/local/share/postgresql/postgresql.conf.sample /usr/local/share/postgresql/postgresql.conf.sample.orig; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/local/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/local/share/postgresql/postgresql.conf.sample # buildkit
# Mon, 21 Dec 2026 11:39:20 GMT
ENV PGDATA=/var/lib/postgresql/data
# Mon, 21 Dec 2026 11:39:21 GMT
RUN install --verbose --directory --owner postgres --group postgres --mode 1777 "$PGDATA" # buildkit
# Mon, 21 Dec 2026 11:39:21 GMT
VOLUME [/var/lib/postgresql/data]
# Mon, 21 Dec 2026 11:39:21 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Mon, 21 Dec 2026 11:39:21 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Mon, 21 Dec 2026 11:39:21 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Mon, 21 Dec 2026 11:39:21 GMT
STOPSIGNAL SIGINT
# Mon, 21 Dec 2026 11:39:21 GMT
EXPOSE map[5432/tcp:{}]
# Mon, 21 Dec 2026 11:39:21 GMT
CMD ["postgres"]
```

-	Layers:
	-	`sha256:248497acdc975d47d1d576f068cfa311688b2fc870a859b6631b3538b043c70e`  
		Last Modified: Sun, 08 Nov 2026 12:34:20 GMT  
		Size: 3.6 MB (3580610 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:872f5b27746219283e0f0f8bce7523c7ad239136aabf2ed30a20fbf9fdfbc19a`  
		Last Modified: Sat, 21 Nov 2026 15:18:32 GMT  
		Size: 999.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:56e02a62cd79d5f4341b1c36382e127a1fb1afbc22ab3f4fbe443ede66522a3f`  
		Last Modified: Sat, 21 Nov 2026 15:18:33 GMT  
		Size: 845.5 KB (845503 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4d05d019eff92f7375244387743d17657aede1e2acc4176495ccfd95a9878630`  
		Last Modified: Sun, 20 Dec 2026 16:48:47 GMT  
		Size: 179.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9b52b5b3cc5cf95763727e6caf881020ef9967c64353f82b74c1f1669f5a42a7`  
		Last Modified: Sun, 20 Dec 2026 16:48:47 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b8b838137858c681cc0ff77a62d07f69e57949a5523db3563715ad5b478ff4ba`  
		Last Modified: Mon, 21 Dec 2026 11:42:51 GMT  
		Size: 119.0 MB (118952038 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5820c7aad6556b4650d770131cd0e838cd404cfc68809e0ff64caf6138551623`  
		Last Modified: Mon, 21 Dec 2026 11:42:34 GMT  
		Size: 9.7 KB (9680 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a7a3c58bad9b44be1534185b2c6b8139b11f3f85a636f4097c328f63f5d1061f`  
		Last Modified: Mon, 21 Dec 2026 11:42:34 GMT  
		Size: 171.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:89321a3bd56540847972e135baedf27a406a90c18e01fead02dc0eb9a2748193`  
		Last Modified: Mon, 21 Dec 2026 11:42:34 GMT  
		Size: 6.2 KB (6179 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:13b78a54a57e71e4bf2ead31e56b3775cf167f3503c2a7e6ddfcbebcd9942983`  
		Last Modified: Mon, 21 Dec 2026 11:42:35 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:16-alpine3.24` - unknown; unknown

```console
$ docker pull postgres@sha256:62261f0c9dae8ebe39a29d430830191e3aef9520c4a471703f079de3591f2037
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **658.8 KB (658773 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ac7ecc90e4383cfd81da785a2dc97985808535e42b9f351b35ab60275a654333`

```dockerfile
```

-	Layers:
	-	`sha256:4e4c32035730a143174c447a17d90de95723d0434ceba29215213d579a454132`  
		Last Modified: Mon, 21 Dec 2026 11:42:34 GMT  
		Size: 617.1 KB (617067 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1ecf337ca876c79f63326bc37022f7a333eb2922c1310ab341d5ee3ff08a51fe`  
		Last Modified: Mon, 21 Dec 2026 11:42:34 GMT  
		Size: 41.7 KB (41706 bytes)  
		MIME: application/vnd.in-toto+json

### `postgres:16-alpine3.24` - linux; s390x

```console
$ docker pull postgres@sha256:b80dcdca0da42ec60ab333d0bb0b738f6914574a87b404ea31926088de61132b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **127.6 MB (127564444 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6b62a4d8bd86c1ab57698a9fe2e2c06fe7f6d9c3c5a06549fa6c05bf6e5940b5`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["postgres"]`

```dockerfile
# Thu, 05 Nov 2026 17:59:34 GMT
ADD alpine-minirootfs-3.24.4-s390x.tar.gz / # buildkit
# Thu, 05 Nov 2026 17:59:34 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 01:43:03 GMT
RUN set -eux; 	addgroup -g 70 -S postgres; 	adduser -u 70 -S -D -G postgres -H -h /var/lib/postgresql -s /bin/sh postgres; 		install --verbose --directory --owner postgres --group postgres --mode 1777 /var/lib/postgresql; 		install --verbose --directory --owner postgres --group postgres --mode 3777 /run/postgresql # buildkit
# Wed, 16 Dec 2026 01:43:13 GMT
ENV GOSU_VERSION=1.20
# Wed, 16 Dec 2026 01:43:13 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 16 Dec 2026 01:43:14 GMT
RUN set -eux; ln -svf gosu /usr/local/bin/su-exec; su-exec nobody true # backwards compatibility (removed in PostgreSQL 17+) # buildkit
# Wed, 16 Dec 2026 01:43:14 GMT
ENV LANG=en_US.utf8
# Wed, 16 Dec 2026 01:43:16 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 01:43:16 GMT
ENV PG_MAJOR=16
# Wed, 16 Dec 2026 01:43:16 GMT
ENV PG_VERSION=16.16
# Wed, 16 Dec 2026 01:43:16 GMT
ENV PG_SHA256=9d5cd8633043b75740d5d59749c6b7365e6aeb53c47098b1a5e80bb18f87881a
# Wed, 16 Dec 2026 01:43:16 GMT
ENV DOCKER_PG_LLVM_DEPS=llvm22-dev 		clang22
# Wed, 16 Dec 2026 01:49:01 GMT
RUN set -eux; 		wget -O postgresql.tar.bz2 "https://ftp.postgresql.org/pub/source/v$PG_VERSION/postgresql-$PG_VERSION.tar.bz2"; 	echo "$PG_SHA256 *postgresql.tar.bz2" | sha256sum -c -; 	mkdir -p /usr/src/postgresql; 	tar 		--extract 		--file postgresql.tar.bz2 		--directory /usr/src/postgresql 		--strip-components 1 	; 	rm postgresql.tar.bz2; 		apk add --no-cache --virtual .build-deps 		$DOCKER_PG_LLVM_DEPS 		bison 		coreutils 		dpkg-dev dpkg 		flex 		g++ 		gcc 		krb5-dev 		libc-dev 		libedit-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		openldap-dev 		openssl-dev 		perl-dev 		perl-ipc-run 		perl-utils 		python3-dev 		tcl-dev 		util-linux-dev 		zlib-dev 		icu-dev 		lz4-dev 		zstd-dev 	; 		cd /usr/src/postgresql; 	awk '$1 == "#define" && $2 == "DEFAULT_PGSOCKET_DIR" && $3 == "\"/tmp\"" { $3 = "\"/run/postgresql\""; print; next } { print }' src/include/pg_config_manual.h > src/include/pg_config_manual.h.new; 	grep '/run/postgresql' src/include/pg_config_manual.h.new; 	mv src/include/pg_config_manual.h.new src/include/pg_config_manual.h; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 		export LLVM_CONFIG="/usr/lib/llvm22/bin/llvm-config"; 	export CLANG=clang-22; 		./configure 		--enable-option-checking=fatal 		--build="$gnuArch" 		--enable-integer-datetimes 		--enable-thread-safety 		--enable-tap-tests 		--disable-rpath 		--with-uuid=e2fs 		--with-pgport=5432 		--with-system-tzdata=/usr/share/zoneinfo 		--prefix=/usr/local 		--with-includes=/usr/local/include 		--with-libraries=/usr/local/lib 		--with-gssapi 		--with-icu 		--with-ldap 		--with-libxml 		--with-libxslt 		--with-llvm 		--with-lz4 		--with-openssl 		--with-perl 		--with-python 		--with-tcl 		--with-zstd 	; 	make -j "$(nproc)" world-bin; 	make install-world-bin; 	make -C contrib install; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 			| grep -v -e perl -e python -e tcl 	)"; 	apk add --no-cache --virtual .postgresql-rundeps 		$runDeps 		bash 		tzdata 		zstd 		icu-data-full 		$([ "$(apk --print-arch)" != 'ppc64le' ] && echo 'nss_wrapper') 	; 	apk del --no-network .build-deps; 	cd /; 	rm -rf 		/usr/src/postgresql 		/usr/local/share/doc 		/usr/local/share/man 	; 		postgres --version # buildkit
# Wed, 16 Dec 2026 01:49:03 GMT
RUN set -eux; 	cp -v /usr/local/share/postgresql/postgresql.conf.sample /usr/local/share/postgresql/postgresql.conf.sample.orig; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/local/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/local/share/postgresql/postgresql.conf.sample # buildkit
# Wed, 16 Dec 2026 01:49:03 GMT
ENV PGDATA=/var/lib/postgresql/data
# Wed, 16 Dec 2026 01:49:04 GMT
RUN install --verbose --directory --owner postgres --group postgres --mode 1777 "$PGDATA" # buildkit
# Wed, 16 Dec 2026 01:49:04 GMT
VOLUME [/var/lib/postgresql/data]
# Wed, 16 Dec 2026 01:49:06 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 01:49:08 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Wed, 16 Dec 2026 01:49:08 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 01:49:08 GMT
STOPSIGNAL SIGINT
# Wed, 16 Dec 2026 01:49:08 GMT
EXPOSE map[5432/tcp:{}]
# Wed, 16 Dec 2026 01:49:08 GMT
CMD ["postgres"]
```

-	Layers:
	-	`sha256:f6c87f14eed8192c7e7f03f26f84cfe5203d90e32c61d885929f4567d4731497`  
		Last Modified: Thu, 05 Nov 2026 17:59:43 GMT  
		Size: 3.7 MB (3720670 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aa848c38ef3713113e07ecbf7d01c46e6639e53ffd04785cbd641e159bfbd97f`  
		Last Modified: Wed, 16 Dec 2026 01:50:12 GMT  
		Size: 1000.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f80c20e34f68a566194bb81d9e030d366671e856f44c4ea8dbd9646012bd224`  
		Last Modified: Wed, 16 Dec 2026 01:50:13 GMT  
		Size: 875.4 KB (875352 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2535a52bd48116baaf2b015961f7785ef52baaa89505eafa0a7bda4335ade38f`  
		Last Modified: Wed, 16 Dec 2026 01:50:12 GMT  
		Size: 174.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c11ad02fc33794e1100790abc7aab8b259fc0cf611094712c090579c87797882`  
		Last Modified: Wed, 16 Dec 2026 01:50:12 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5b4046d564f625560ca998f089cbe027b3b1847de8f376f08bf22c9be16200e4`  
		Last Modified: Wed, 16 Dec 2026 01:50:19 GMT  
		Size: 123.0 MB (122950917 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:688c9f74502588e267515d85f2234ea77a650cfc40f44afc71ea70874c0a37fa`  
		Last Modified: Wed, 16 Dec 2026 01:50:15 GMT  
		Size: 9.7 KB (9678 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6c29823846271f62ed3c6624c0477920dd34632be328ebcf58b5e7843e119e27`  
		Last Modified: Wed, 16 Dec 2026 01:50:15 GMT  
		Size: 171.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:928cfa8ed78a14be5fac15d871e5885e016caee16f62a60afbea036641b6ccdb`  
		Last Modified: Wed, 16 Dec 2026 01:50:15 GMT  
		Size: 6.2 KB (6179 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7aeb3cbe98634d315faf90da12c311f656eb30c336058db6b2dc728e22859759`  
		Last Modified: Wed, 16 Dec 2026 01:50:17 GMT  
		Size: 187.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:16-alpine3.24` - unknown; unknown

```console
$ docker pull postgres@sha256:c091f5c49ef2acf62c82cfc869c15fc95f427a6a570b571d8ba7572985bc3479
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **658.6 KB (658618 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dbc58138f6af8cc7beb99a52aa9f807f3924d9b400fb580ffa5698a090f22737`

```dockerfile
```

-	Layers:
	-	`sha256:68a6b47f693abe4bb95f0706543588bad204ce81f3b805ebc32c3ffadf3523a7`  
		Last Modified: Wed, 16 Dec 2026 01:50:12 GMT  
		Size: 616.9 KB (616949 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f7063abb4523ae0e7c75a53e179693b166ec813f5731785425475741d9d86cd4`  
		Last Modified: Wed, 16 Dec 2026 01:50:12 GMT  
		Size: 41.7 KB (41669 bytes)  
		MIME: application/vnd.in-toto+json
