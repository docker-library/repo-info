## `postgres:17-alpine3.25`

```console
$ docker pull postgres@sha256:69bacad2d537e24ac7f3e54cf875c3f0c2e8a985a40db3f63d27ab777748cd67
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

### `postgres:17-alpine3.25` - linux; amd64

```console
$ docker pull postgres@sha256:a47ffc115cc828d446c940effea9911ff81d845434449b821e260fbeab6bbf11
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **120.1 MB (120135430 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7ca836c067afa3803fd1bdfe759372265d0b1918a1cae475a16f4490034b3408`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["postgres"]`

```dockerfile
# Fri, 04 Dec 2026 01:25:37 GMT
ADD alpine-minirootfs-3.25.0-x86_64.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:25:37 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 01:19:33 GMT
RUN set -eux; 	addgroup -g 70 -S postgres; 	adduser -u 70 -S -D -G postgres -H -h /var/lib/postgresql -s /bin/sh postgres; 		install --verbose --directory --owner postgres --group postgres --mode 1777 /var/lib/postgresql; 		install --verbose --directory --owner postgres --group postgres --mode 3777 /run/postgresql # buildkit
# Tue, 08 Dec 2026 01:19:36 GMT
ENV GOSU_VERSION=1.20
# Tue, 08 Dec 2026 01:19:36 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 01:19:36 GMT
ENV LANG=en_US.utf8
# Tue, 08 Dec 2026 01:19:36 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Tue, 08 Dec 2026 01:19:36 GMT
ENV PG_MAJOR=17
# Tue, 08 Dec 2026 01:19:36 GMT
ENV PG_VERSION=17.12
# Tue, 08 Dec 2026 01:19:36 GMT
ENV PG_SHA256=9cf136a703d8ee2f83465c43be4e9e8e7930c82b0bfba13be7e2537be769ac55
# Tue, 08 Dec 2026 01:19:36 GMT
ENV DOCKER_PG_LLVM_DEPS=llvm22-dev 		clang22
# Tue, 08 Dec 2026 01:21:51 GMT
RUN set -eux; 		wget -O postgresql.tar.bz2 "https://ftp.postgresql.org/pub/source/v$PG_VERSION/postgresql-$PG_VERSION.tar.bz2"; 	echo "$PG_SHA256 *postgresql.tar.bz2" | sha256sum -c -; 	mkdir -p /usr/src/postgresql; 	tar 		--extract 		--file postgresql.tar.bz2 		--directory /usr/src/postgresql 		--strip-components 1 	; 	rm postgresql.tar.bz2; 		apk add --no-cache --virtual .build-deps 		$DOCKER_PG_LLVM_DEPS 		bison 		coreutils 		dpkg-dev dpkg 		flex 		g++ 		gcc 		krb5-dev 		libc-dev 		libedit-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		openldap-dev 		openssl-dev 		perl-dev 		perl-ipc-run 		perl-utils 		python3-dev 		tcl-dev 		util-linux-dev 		zlib-dev 		icu-dev 		lz4-dev 		zstd-dev 	; 		cd /usr/src/postgresql; 	awk '$1 == "#define" && $2 == "DEFAULT_PGSOCKET_DIR" && $3 == "\"/tmp\"" { $3 = "\"/run/postgresql\""; print; next } { print }' src/include/pg_config_manual.h > src/include/pg_config_manual.h.new; 	grep '/run/postgresql' src/include/pg_config_manual.h.new; 	mv src/include/pg_config_manual.h.new src/include/pg_config_manual.h; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 		export LLVM_CONFIG="/usr/lib/llvm22/bin/llvm-config"; 	export CLANG=clang-22; 		./configure 		--enable-option-checking=fatal 		--build="$gnuArch" 		--enable-integer-datetimes 		--enable-tap-tests 		--disable-rpath 		--with-uuid=e2fs 		--with-pgport=5432 		--with-system-tzdata=/usr/share/zoneinfo 		--prefix=/usr/local 		--with-includes=/usr/local/include 		--with-libraries=/usr/local/lib 		--with-gssapi 		--with-icu 		--with-ldap 		--with-libxml 		--with-libxslt 		--with-llvm 		--with-lz4 		--with-openssl 		--with-perl 		--with-python 		--with-tcl 		--with-zstd 	; 	make -j "$(nproc)" world-bin; 	make install-world-bin; 	make -C contrib install; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 			| grep -v -e perl -e python -e tcl 	)"; 	apk add --no-cache --virtual .postgresql-rundeps 		$runDeps 		bash 		tzdata 		zstd 		icu-data-full 		$([ "$(apk --print-arch)" != 'ppc64le' ] && echo 'nss_wrapper') 	; 	apk del --no-network .build-deps; 	cd /; 	rm -rf 		/usr/src/postgresql 		/usr/local/share/doc 		/usr/local/share/man 	; 		postgres --version # buildkit
# Tue, 08 Dec 2026 01:21:51 GMT
RUN set -eux; 	cp -v /usr/local/share/postgresql/postgresql.conf.sample /usr/local/share/postgresql/postgresql.conf.sample.orig; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/local/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/local/share/postgresql/postgresql.conf.sample # buildkit
# Tue, 08 Dec 2026 01:21:51 GMT
ENV PGDATA=/var/lib/postgresql/data
# Tue, 08 Dec 2026 01:21:51 GMT
RUN install --verbose --directory --owner postgres --group postgres --mode 1777 "$PGDATA" # buildkit
# Tue, 08 Dec 2026 01:21:51 GMT
VOLUME [/var/lib/postgresql/data]
# Tue, 08 Dec 2026 01:21:51 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 01:21:51 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Tue, 08 Dec 2026 01:21:51 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 01:21:51 GMT
STOPSIGNAL SIGINT
# Tue, 08 Dec 2026 01:21:51 GMT
EXPOSE map[5432/tcp:{}]
# Tue, 08 Dec 2026 01:21:51 GMT
CMD ["postgres"]
```

-	Layers:
	-	`sha256:916b0eb93fdee80c2fba4dbe91e5d1bec47c7d8424a3a15ad7f7526b3032a30b`  
		Last Modified: Fri, 04 Dec 2026 01:25:41 GMT  
		Size: 3.9 MB (3870084 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f2de117a268f2ddb6abf42ecb67a0321d14cff5401cc6560b8d82564a8eb2eab`  
		Last Modified: Tue, 08 Dec 2026 01:22:07 GMT  
		Size: 1.0 KB (1003 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:91a38d14e48c33a5c9bc3d075cf295333b580f2b9dfc03e1a954397490e7eb92`  
		Last Modified: Tue, 08 Dec 2026 01:22:07 GMT  
		Size: 901.1 KB (901066 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24ffd0f373dfbdf36074dbcf0b1aaa5952ddac41738267f745dc1e918cbde823`  
		Last Modified: Tue, 08 Dec 2026 01:22:07 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fe535386b763e09dd0b7c445ced9fc912a928a6d04a9c8e056f1a70d497850f1`  
		Last Modified: Tue, 08 Dec 2026 01:22:09 GMT  
		Size: 115.3 MB (115346708 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3df561f1dda255caa2143438939fac16acd6eed7a5a02e307dff18a8adf0d76f`  
		Last Modified: Tue, 08 Dec 2026 01:22:08 GMT  
		Size: 10.0 KB (9998 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6ebf3eb55feda7d4c64b2767b87a744da25853746b3a043d80c428a898d7c3f9`  
		Last Modified: Tue, 08 Dec 2026 01:22:08 GMT  
		Size: 168.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:171522d3f39a55664bfae68ca99cda5aa2340d3781824919b05921df354708dd`  
		Last Modified: Tue, 08 Dec 2026 01:22:08 GMT  
		Size: 6.1 KB (6104 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9e1bad0720cc99ce48672370e6ed425bc66ecc510b9822dd48def4b58f210af0`  
		Last Modified: Tue, 08 Dec 2026 01:22:09 GMT  
		Size: 183.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:17-alpine3.25` - unknown; unknown

```console
$ docker pull postgres@sha256:8d85ae3d7e7a1fc149210745ec22787157ca9bd7fc55ca61166bd5c2b813f687
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **638.6 KB (638650 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:442a7395e1beef767d5221e6a59184dfe6074907b5d395e04bb47587c33fba23`

```dockerfile
```

-	Layers:
	-	`sha256:51d2abc4df1627ca5338ee7928c02e0363a5c88035494fff17f918798d2ec0a6`  
		Last Modified: Tue, 08 Dec 2026 01:22:07 GMT  
		Size: 598.8 KB (598821 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:85e7aefb2297e7d2b41fcfe1e56d894fd1f3a5d04213186d97aaec72ce3aeead`  
		Last Modified: Tue, 08 Dec 2026 01:22:07 GMT  
		Size: 39.8 KB (39829 bytes)  
		MIME: application/vnd.in-toto+json

### `postgres:17-alpine3.25` - linux; arm variant v6

```console
$ docker pull postgres@sha256:4cdf91030381f62a02a31c680a87366136a72e409379a7c2d97ca490badd98e8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **116.3 MB (116255793 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7ad59ad850f490be8afac13b1de742ea1aa9be2a8997716c0b04d94d90c74503`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["postgres"]`

```dockerfile
# Fri, 04 Dec 2026 01:22:38 GMT
ADD alpine-minirootfs-3.25.0-armhf.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:22:38 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 01:33:53 GMT
RUN set -eux; 	addgroup -g 70 -S postgres; 	adduser -u 70 -S -D -G postgres -H -h /var/lib/postgresql -s /bin/sh postgres; 		install --verbose --directory --owner postgres --group postgres --mode 1777 /var/lib/postgresql; 		install --verbose --directory --owner postgres --group postgres --mode 3777 /run/postgresql # buildkit
# Tue, 08 Dec 2026 01:33:57 GMT
ENV GOSU_VERSION=1.20
# Tue, 08 Dec 2026 01:33:57 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 01:33:57 GMT
ENV LANG=en_US.utf8
# Tue, 08 Dec 2026 01:33:57 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Tue, 08 Dec 2026 01:33:57 GMT
ENV PG_MAJOR=17
# Tue, 08 Dec 2026 01:33:57 GMT
ENV PG_VERSION=17.12
# Tue, 08 Dec 2026 01:33:57 GMT
ENV PG_SHA256=9cf136a703d8ee2f83465c43be4e9e8e7930c82b0bfba13be7e2537be769ac55
# Tue, 08 Dec 2026 01:33:57 GMT
ENV DOCKER_PG_LLVM_DEPS=llvm22-dev 		clang22
# Tue, 08 Dec 2026 01:37:15 GMT
RUN set -eux; 		wget -O postgresql.tar.bz2 "https://ftp.postgresql.org/pub/source/v$PG_VERSION/postgresql-$PG_VERSION.tar.bz2"; 	echo "$PG_SHA256 *postgresql.tar.bz2" | sha256sum -c -; 	mkdir -p /usr/src/postgresql; 	tar 		--extract 		--file postgresql.tar.bz2 		--directory /usr/src/postgresql 		--strip-components 1 	; 	rm postgresql.tar.bz2; 		apk add --no-cache --virtual .build-deps 		$DOCKER_PG_LLVM_DEPS 		bison 		coreutils 		dpkg-dev dpkg 		flex 		g++ 		gcc 		krb5-dev 		libc-dev 		libedit-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		openldap-dev 		openssl-dev 		perl-dev 		perl-ipc-run 		perl-utils 		python3-dev 		tcl-dev 		util-linux-dev 		zlib-dev 		icu-dev 		lz4-dev 		zstd-dev 	; 		cd /usr/src/postgresql; 	awk '$1 == "#define" && $2 == "DEFAULT_PGSOCKET_DIR" && $3 == "\"/tmp\"" { $3 = "\"/run/postgresql\""; print; next } { print }' src/include/pg_config_manual.h > src/include/pg_config_manual.h.new; 	grep '/run/postgresql' src/include/pg_config_manual.h.new; 	mv src/include/pg_config_manual.h.new src/include/pg_config_manual.h; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 		export LLVM_CONFIG="/usr/lib/llvm22/bin/llvm-config"; 	export CLANG=clang-22; 		./configure 		--enable-option-checking=fatal 		--build="$gnuArch" 		--enable-integer-datetimes 		--enable-tap-tests 		--disable-rpath 		--with-uuid=e2fs 		--with-pgport=5432 		--with-system-tzdata=/usr/share/zoneinfo 		--prefix=/usr/local 		--with-includes=/usr/local/include 		--with-libraries=/usr/local/lib 		--with-gssapi 		--with-icu 		--with-ldap 		--with-libxml 		--with-libxslt 		--with-llvm 		--with-lz4 		--with-openssl 		--with-perl 		--with-python 		--with-tcl 		--with-zstd 	; 	make -j "$(nproc)" world-bin; 	make install-world-bin; 	make -C contrib install; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 			| grep -v -e perl -e python -e tcl 	)"; 	apk add --no-cache --virtual .postgresql-rundeps 		$runDeps 		bash 		tzdata 		zstd 		icu-data-full 		$([ "$(apk --print-arch)" != 'ppc64le' ] && echo 'nss_wrapper') 	; 	apk del --no-network .build-deps; 	cd /; 	rm -rf 		/usr/src/postgresql 		/usr/local/share/doc 		/usr/local/share/man 	; 		postgres --version # buildkit
# Tue, 08 Dec 2026 01:37:15 GMT
RUN set -eux; 	cp -v /usr/local/share/postgresql/postgresql.conf.sample /usr/local/share/postgresql/postgresql.conf.sample.orig; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/local/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/local/share/postgresql/postgresql.conf.sample # buildkit
# Tue, 08 Dec 2026 01:37:15 GMT
ENV PGDATA=/var/lib/postgresql/data
# Tue, 08 Dec 2026 01:37:15 GMT
RUN install --verbose --directory --owner postgres --group postgres --mode 1777 "$PGDATA" # buildkit
# Tue, 08 Dec 2026 01:37:15 GMT
VOLUME [/var/lib/postgresql/data]
# Tue, 08 Dec 2026 01:37:15 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 01:37:15 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Tue, 08 Dec 2026 01:37:15 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 01:37:15 GMT
STOPSIGNAL SIGINT
# Tue, 08 Dec 2026 01:37:15 GMT
EXPOSE map[5432/tcp:{}]
# Tue, 08 Dec 2026 01:37:15 GMT
CMD ["postgres"]
```

-	Layers:
	-	`sha256:7826fd8f57d624bd9b2c5e0fc03978dd2a7b652f7faa676b6e31f9c9e5e50bc8`  
		Last Modified: Fri, 04 Dec 2026 01:22:42 GMT  
		Size: 3.6 MB (3578204 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3d06a5613bca1f2d5c16e2bca35f1828206c35ef048d59063fac2a413e0e80d8`  
		Last Modified: Tue, 08 Dec 2026 01:37:27 GMT  
		Size: 1.0 KB (1002 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:170f3a337eac6b87ba713424648eaffd93cdee86cb683e8e201e8688b3131ffe`  
		Last Modified: Tue, 08 Dec 2026 01:37:28 GMT  
		Size: 865.4 KB (865389 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:192f836525ad5e7cc573e96ee092574700e30bbde450954fe59b4a8f50192ecb`  
		Last Modified: Tue, 08 Dec 2026 01:37:28 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2ba7000dce01c8cc4139027604afbaf3b29637be9a3ca6da1a75e35fe622c6ef`  
		Last Modified: Tue, 08 Dec 2026 01:37:30 GMT  
		Size: 111.8 MB (111794634 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:449cb6ba889340274cb135a0ad74a32c9d944da4d4be0711be5e924dcdae3f9a`  
		Last Modified: Tue, 08 Dec 2026 01:37:29 GMT  
		Size: 10.0 KB (9997 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a5dfa818a26c46208c6fcde408f0826c132603746468fc10ff0a3f59a5145313`  
		Last Modified: Tue, 08 Dec 2026 01:37:29 GMT  
		Size: 169.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:445491051de36d5942563b31f830f247a3746ea43aba6b76837b10c907dd8ef2`  
		Last Modified: Tue, 08 Dec 2026 01:37:29 GMT  
		Size: 6.1 KB (6100 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aebeb7d9163f2be817bfce35de25e6d3c811228c242f66d93007a1111424c94e`  
		Last Modified: Tue, 08 Dec 2026 01:37:30 GMT  
		Size: 182.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:17-alpine3.25` - unknown; unknown

```console
$ docker pull postgres@sha256:52df5546a92b5b8b0b18d24ca4756c9a7d995aab4dd6416bce7259c03b6c2e5e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **39.8 KB (39772 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:da23b6ed000df66edbfd409a9d15e469f68a56664a1954bdcce215b7fdafa30e`

```dockerfile
```

-	Layers:
	-	`sha256:aaa789312f8651213da551936253e1cc2e70293ab43a970acc15c10641358f21`  
		Last Modified: Tue, 08 Dec 2026 01:37:27 GMT  
		Size: 39.8 KB (39772 bytes)  
		MIME: application/vnd.in-toto+json

### `postgres:17-alpine3.25` - linux; arm variant v7

```console
$ docker pull postgres@sha256:d13ee3b8c4bb2a0ba3827c0f03c686dcb7bc63aa50f93a0e592f60c65572d2b6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **109.7 MB (109695754 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d013fef6b909659e62786a3f3c05aaa3e0f5a061c210e2643efe90851265e0bb`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["postgres"]`

```dockerfile
# Fri, 04 Dec 2026 01:22:24 GMT
ADD alpine-minirootfs-3.25.0-armv7.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:22:24 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 01:46:16 GMT
RUN set -eux; 	addgroup -g 70 -S postgres; 	adduser -u 70 -S -D -G postgres -H -h /var/lib/postgresql -s /bin/sh postgres; 		install --verbose --directory --owner postgres --group postgres --mode 1777 /var/lib/postgresql; 		install --verbose --directory --owner postgres --group postgres --mode 3777 /run/postgresql # buildkit
# Tue, 08 Dec 2026 01:46:20 GMT
ENV GOSU_VERSION=1.20
# Tue, 08 Dec 2026 01:46:20 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 01:46:20 GMT
ENV LANG=en_US.utf8
# Tue, 08 Dec 2026 01:46:20 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Tue, 08 Dec 2026 01:46:20 GMT
ENV PG_MAJOR=17
# Tue, 08 Dec 2026 01:46:20 GMT
ENV PG_VERSION=17.12
# Tue, 08 Dec 2026 01:46:20 GMT
ENV PG_SHA256=9cf136a703d8ee2f83465c43be4e9e8e7930c82b0bfba13be7e2537be769ac55
# Tue, 08 Dec 2026 01:46:20 GMT
ENV DOCKER_PG_LLVM_DEPS=llvm22-dev 		clang22
# Tue, 08 Dec 2026 01:49:26 GMT
RUN set -eux; 		wget -O postgresql.tar.bz2 "https://ftp.postgresql.org/pub/source/v$PG_VERSION/postgresql-$PG_VERSION.tar.bz2"; 	echo "$PG_SHA256 *postgresql.tar.bz2" | sha256sum -c -; 	mkdir -p /usr/src/postgresql; 	tar 		--extract 		--file postgresql.tar.bz2 		--directory /usr/src/postgresql 		--strip-components 1 	; 	rm postgresql.tar.bz2; 		apk add --no-cache --virtual .build-deps 		$DOCKER_PG_LLVM_DEPS 		bison 		coreutils 		dpkg-dev dpkg 		flex 		g++ 		gcc 		krb5-dev 		libc-dev 		libedit-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		openldap-dev 		openssl-dev 		perl-dev 		perl-ipc-run 		perl-utils 		python3-dev 		tcl-dev 		util-linux-dev 		zlib-dev 		icu-dev 		lz4-dev 		zstd-dev 	; 		cd /usr/src/postgresql; 	awk '$1 == "#define" && $2 == "DEFAULT_PGSOCKET_DIR" && $3 == "\"/tmp\"" { $3 = "\"/run/postgresql\""; print; next } { print }' src/include/pg_config_manual.h > src/include/pg_config_manual.h.new; 	grep '/run/postgresql' src/include/pg_config_manual.h.new; 	mv src/include/pg_config_manual.h.new src/include/pg_config_manual.h; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 		export LLVM_CONFIG="/usr/lib/llvm22/bin/llvm-config"; 	export CLANG=clang-22; 		./configure 		--enable-option-checking=fatal 		--build="$gnuArch" 		--enable-integer-datetimes 		--enable-tap-tests 		--disable-rpath 		--with-uuid=e2fs 		--with-pgport=5432 		--with-system-tzdata=/usr/share/zoneinfo 		--prefix=/usr/local 		--with-includes=/usr/local/include 		--with-libraries=/usr/local/lib 		--with-gssapi 		--with-icu 		--with-ldap 		--with-libxml 		--with-libxslt 		--with-llvm 		--with-lz4 		--with-openssl 		--with-perl 		--with-python 		--with-tcl 		--with-zstd 	; 	make -j "$(nproc)" world-bin; 	make install-world-bin; 	make -C contrib install; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 			| grep -v -e perl -e python -e tcl 	)"; 	apk add --no-cache --virtual .postgresql-rundeps 		$runDeps 		bash 		tzdata 		zstd 		icu-data-full 		$([ "$(apk --print-arch)" != 'ppc64le' ] && echo 'nss_wrapper') 	; 	apk del --no-network .build-deps; 	cd /; 	rm -rf 		/usr/src/postgresql 		/usr/local/share/doc 		/usr/local/share/man 	; 		postgres --version # buildkit
# Tue, 08 Dec 2026 01:49:26 GMT
RUN set -eux; 	cp -v /usr/local/share/postgresql/postgresql.conf.sample /usr/local/share/postgresql/postgresql.conf.sample.orig; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/local/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/local/share/postgresql/postgresql.conf.sample # buildkit
# Tue, 08 Dec 2026 01:49:26 GMT
ENV PGDATA=/var/lib/postgresql/data
# Tue, 08 Dec 2026 01:49:26 GMT
RUN install --verbose --directory --owner postgres --group postgres --mode 1777 "$PGDATA" # buildkit
# Tue, 08 Dec 2026 01:49:26 GMT
VOLUME [/var/lib/postgresql/data]
# Tue, 08 Dec 2026 01:49:26 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 01:49:26 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Tue, 08 Dec 2026 01:49:26 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 01:49:26 GMT
STOPSIGNAL SIGINT
# Tue, 08 Dec 2026 01:49:26 GMT
EXPOSE map[5432/tcp:{}]
# Tue, 08 Dec 2026 01:49:26 GMT
CMD ["postgres"]
```

-	Layers:
	-	`sha256:b03a6a637b37a567a0d97c6b3fed751c70b3c6dc182c96db1d99698bafa93463`  
		Last Modified: Fri, 04 Dec 2026 01:22:30 GMT  
		Size: 3.3 MB (3285517 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5591bfaa3de965ae15f8c1718eef62b5aa22a190d0d48e900cb6beac79032238`  
		Last Modified: Tue, 08 Dec 2026 01:49:40 GMT  
		Size: 1000.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:11c0d14a15d1eb4492a7e0dee8944994a8705e4aa9170a3b2ec8893626adaa3b`  
		Last Modified: Tue, 08 Dec 2026 01:49:40 GMT  
		Size: 865.4 KB (865388 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a4902c91849642f9c68a5e26c35303fefc0f3dd86af0d874329d63fd4859d393`  
		Last Modified: Tue, 08 Dec 2026 01:49:40 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b22764b9ed5d14968caa260def390e768e024f2b0c9b3c34c3163dfd55f539b2`  
		Last Modified: Tue, 08 Dec 2026 01:49:42 GMT  
		Size: 105.5 MB (105527272 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e9c6d4a1186ab89707c9fe25ec8213e1e42620c6e44c9e785726dd4c4c01e4ef`  
		Last Modified: Tue, 08 Dec 2026 01:49:41 GMT  
		Size: 10.0 KB (10001 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e4d1c4122604ad0438cb9460c4adf21c7c1e619cf1c5a26551ff98c99409e8d7`  
		Last Modified: Tue, 08 Dec 2026 01:49:41 GMT  
		Size: 169.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cf454b27bd6675d63692abbe5703ee6e6dfe851d4524b1b053e8c1e2fe8bf29d`  
		Last Modified: Tue, 08 Dec 2026 01:49:41 GMT  
		Size: 6.1 KB (6106 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:daf7fa22d5faf29ce707c37246b318fcd44353e8033c409c255348eb0ae9ea07`  
		Last Modified: Tue, 08 Dec 2026 01:49:42 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:17-alpine3.25` - unknown; unknown

```console
$ docker pull postgres@sha256:7c6358b1715af89b6e5a8940ae6b780f20b9d208d67ab4b63e6ac0fe0acacd8b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **638.2 KB (638197 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:868853cc0d9c873512678209fbae5b64cee97bfce586e5d15c7327cc791d540a`

```dockerfile
```

-	Layers:
	-	`sha256:8bbe85e978080de15ee7c2a72d354d37e7356eb30f323596562b0723995ae24f`  
		Last Modified: Tue, 08 Dec 2026 01:49:40 GMT  
		Size: 598.2 KB (598207 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b7a4479b61d9e2199b6cfa3fda8d5c54c4744a30656bde7f94be8bc2669a9eef`  
		Last Modified: Tue, 08 Dec 2026 01:49:40 GMT  
		Size: 40.0 KB (39990 bytes)  
		MIME: application/vnd.in-toto+json

### `postgres:17-alpine3.25` - linux; arm64 variant v8

```console
$ docker pull postgres@sha256:f1f9df4c9786240d91260ddd903d97f1886782bb61d93ac5d73efbb57efddc3c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **117.9 MB (117877926 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f7eed64d09d052b05ec1e4b04c1553753a035b5d37d5b6617b464fe43320c5b0`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["postgres"]`

```dockerfile
# Fri, 04 Dec 2026 01:26:11 GMT
ADD alpine-minirootfs-3.25.0-aarch64.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:26:11 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 01:22:34 GMT
RUN set -eux; 	addgroup -g 70 -S postgres; 	adduser -u 70 -S -D -G postgres -H -h /var/lib/postgresql -s /bin/sh postgres; 		install --verbose --directory --owner postgres --group postgres --mode 1777 /var/lib/postgresql; 		install --verbose --directory --owner postgres --group postgres --mode 3777 /run/postgresql # buildkit
# Tue, 08 Dec 2026 01:22:37 GMT
ENV GOSU_VERSION=1.20
# Tue, 08 Dec 2026 01:22:37 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 01:22:37 GMT
ENV LANG=en_US.utf8
# Tue, 08 Dec 2026 01:22:37 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Tue, 08 Dec 2026 01:22:37 GMT
ENV PG_MAJOR=17
# Tue, 08 Dec 2026 01:22:37 GMT
ENV PG_VERSION=17.12
# Tue, 08 Dec 2026 01:22:37 GMT
ENV PG_SHA256=9cf136a703d8ee2f83465c43be4e9e8e7930c82b0bfba13be7e2537be769ac55
# Tue, 08 Dec 2026 01:22:37 GMT
ENV DOCKER_PG_LLVM_DEPS=llvm22-dev 		clang22
# Tue, 08 Dec 2026 01:25:13 GMT
RUN set -eux; 		wget -O postgresql.tar.bz2 "https://ftp.postgresql.org/pub/source/v$PG_VERSION/postgresql-$PG_VERSION.tar.bz2"; 	echo "$PG_SHA256 *postgresql.tar.bz2" | sha256sum -c -; 	mkdir -p /usr/src/postgresql; 	tar 		--extract 		--file postgresql.tar.bz2 		--directory /usr/src/postgresql 		--strip-components 1 	; 	rm postgresql.tar.bz2; 		apk add --no-cache --virtual .build-deps 		$DOCKER_PG_LLVM_DEPS 		bison 		coreutils 		dpkg-dev dpkg 		flex 		g++ 		gcc 		krb5-dev 		libc-dev 		libedit-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		openldap-dev 		openssl-dev 		perl-dev 		perl-ipc-run 		perl-utils 		python3-dev 		tcl-dev 		util-linux-dev 		zlib-dev 		icu-dev 		lz4-dev 		zstd-dev 	; 		cd /usr/src/postgresql; 	awk '$1 == "#define" && $2 == "DEFAULT_PGSOCKET_DIR" && $3 == "\"/tmp\"" { $3 = "\"/run/postgresql\""; print; next } { print }' src/include/pg_config_manual.h > src/include/pg_config_manual.h.new; 	grep '/run/postgresql' src/include/pg_config_manual.h.new; 	mv src/include/pg_config_manual.h.new src/include/pg_config_manual.h; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 		export LLVM_CONFIG="/usr/lib/llvm22/bin/llvm-config"; 	export CLANG=clang-22; 		./configure 		--enable-option-checking=fatal 		--build="$gnuArch" 		--enable-integer-datetimes 		--enable-tap-tests 		--disable-rpath 		--with-uuid=e2fs 		--with-pgport=5432 		--with-system-tzdata=/usr/share/zoneinfo 		--prefix=/usr/local 		--with-includes=/usr/local/include 		--with-libraries=/usr/local/lib 		--with-gssapi 		--with-icu 		--with-ldap 		--with-libxml 		--with-libxslt 		--with-llvm 		--with-lz4 		--with-openssl 		--with-perl 		--with-python 		--with-tcl 		--with-zstd 	; 	make -j "$(nproc)" world-bin; 	make install-world-bin; 	make -C contrib install; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 			| grep -v -e perl -e python -e tcl 	)"; 	apk add --no-cache --virtual .postgresql-rundeps 		$runDeps 		bash 		tzdata 		zstd 		icu-data-full 		$([ "$(apk --print-arch)" != 'ppc64le' ] && echo 'nss_wrapper') 	; 	apk del --no-network .build-deps; 	cd /; 	rm -rf 		/usr/src/postgresql 		/usr/local/share/doc 		/usr/local/share/man 	; 		postgres --version # buildkit
# Tue, 08 Dec 2026 01:25:13 GMT
RUN set -eux; 	cp -v /usr/local/share/postgresql/postgresql.conf.sample /usr/local/share/postgresql/postgresql.conf.sample.orig; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/local/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/local/share/postgresql/postgresql.conf.sample # buildkit
# Tue, 08 Dec 2026 01:25:13 GMT
ENV PGDATA=/var/lib/postgresql/data
# Tue, 08 Dec 2026 01:25:13 GMT
RUN install --verbose --directory --owner postgres --group postgres --mode 1777 "$PGDATA" # buildkit
# Tue, 08 Dec 2026 01:25:13 GMT
VOLUME [/var/lib/postgresql/data]
# Tue, 08 Dec 2026 01:25:13 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 01:25:14 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Tue, 08 Dec 2026 01:25:14 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 01:25:14 GMT
STOPSIGNAL SIGINT
# Tue, 08 Dec 2026 01:25:14 GMT
EXPOSE map[5432/tcp:{}]
# Tue, 08 Dec 2026 01:25:14 GMT
CMD ["postgres"]
```

-	Layers:
	-	`sha256:9da433b04da59ef99c04cb4adb18de4b272fa6f5116efa4eb779876d95e50f39`  
		Last Modified: Fri, 04 Dec 2026 01:26:16 GMT  
		Size: 4.2 MB (4205320 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:46d2cee61b2dfb55455ab0653d159b152310f5cdefb2d31a7177a2b2350cd225`  
		Last Modified: Tue, 08 Dec 2026 01:25:29 GMT  
		Size: 1.0 KB (1002 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c727ce6e2014c6c728cebef130694ef727c2248abec623b864c655f669c6d1e2`  
		Last Modified: Tue, 08 Dec 2026 01:25:29 GMT  
		Size: 852.8 KB (852788 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:709f5666d5f371e73e791f68ae7f9d0745b6b5d6e17db59deaf9ba5ee66a8abf`  
		Last Modified: Tue, 08 Dec 2026 01:25:29 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:20633133b84407f6e68df58c2008fb71ebde357490b9a006f6d3a03902ac47f2`  
		Last Modified: Tue, 08 Dec 2026 01:25:32 GMT  
		Size: 112.8 MB (112802252 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:21e492592d81f94cb95f495dd36433e1169003a8a9294eb693b335985d624c45`  
		Last Modified: Tue, 08 Dec 2026 01:25:30 GMT  
		Size: 10.0 KB (9994 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:77c37a77fdc8b89affdf8142f65d7f6d87701ec604f2c95de875253afad3d94f`  
		Last Modified: Tue, 08 Dec 2026 01:25:30 GMT  
		Size: 167.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:051c20c050525d598960597944364390b609c966e09e24352737d4460ba831e1`  
		Last Modified: Tue, 08 Dec 2026 01:25:31 GMT  
		Size: 6.1 KB (6102 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3260ff344505cb0bd8145c8b7ae92775b579a3196e45d12980c8e7e8429c903d`  
		Last Modified: Tue, 08 Dec 2026 01:25:32 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:17-alpine3.25` - unknown; unknown

```console
$ docker pull postgres@sha256:c1286fabaa896964d34ecfd83685bea3f923e88eaf93b68483a57af26f73a80f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **638.2 KB (638250 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5f4fc231e93567789ed8264ba879c07ecc1a98928170f1f9a9d872079709a683`

```dockerfile
```

-	Layers:
	-	`sha256:eff93fb19b80fd2bb17fc6f3b20e3d615187c37c5a073c1d3c1ecf45376fad89`  
		Last Modified: Tue, 08 Dec 2026 01:25:29 GMT  
		Size: 598.2 KB (598227 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5c7b3af2b9316b447bd8997f03d7aa1a25a6c32a536a70e1447c43938568b588`  
		Last Modified: Tue, 08 Dec 2026 01:25:29 GMT  
		Size: 40.0 KB (40023 bytes)  
		MIME: application/vnd.in-toto+json

### `postgres:17-alpine3.25` - linux; 386

```console
$ docker pull postgres@sha256:c87988c9cfc7d46bc26f6134c8896ad72c083e96e22ca8ec50b3b4da554d8619
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **126.9 MB (126905398 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1f2424a1636c35705ddc551e99e2529252f09a786b46e441aa2ac9dd20c89049`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["postgres"]`

```dockerfile
# Fri, 04 Dec 2026 01:22:23 GMT
ADD alpine-minirootfs-3.25.0-x86.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:22:23 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 01:23:54 GMT
RUN set -eux; 	addgroup -g 70 -S postgres; 	adduser -u 70 -S -D -G postgres -H -h /var/lib/postgresql -s /bin/sh postgres; 		install --verbose --directory --owner postgres --group postgres --mode 1777 /var/lib/postgresql; 		install --verbose --directory --owner postgres --group postgres --mode 3777 /run/postgresql # buildkit
# Tue, 08 Dec 2026 01:23:58 GMT
ENV GOSU_VERSION=1.20
# Tue, 08 Dec 2026 01:23:58 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 01:23:58 GMT
ENV LANG=en_US.utf8
# Tue, 08 Dec 2026 01:23:58 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Tue, 08 Dec 2026 01:23:58 GMT
ENV PG_MAJOR=17
# Tue, 08 Dec 2026 01:23:58 GMT
ENV PG_VERSION=17.12
# Tue, 08 Dec 2026 01:23:58 GMT
ENV PG_SHA256=9cf136a703d8ee2f83465c43be4e9e8e7930c82b0bfba13be7e2537be769ac55
# Tue, 08 Dec 2026 01:23:58 GMT
ENV DOCKER_PG_LLVM_DEPS=llvm22-dev 		clang22
# Tue, 08 Dec 2026 01:26:28 GMT
RUN set -eux; 		wget -O postgresql.tar.bz2 "https://ftp.postgresql.org/pub/source/v$PG_VERSION/postgresql-$PG_VERSION.tar.bz2"; 	echo "$PG_SHA256 *postgresql.tar.bz2" | sha256sum -c -; 	mkdir -p /usr/src/postgresql; 	tar 		--extract 		--file postgresql.tar.bz2 		--directory /usr/src/postgresql 		--strip-components 1 	; 	rm postgresql.tar.bz2; 		apk add --no-cache --virtual .build-deps 		$DOCKER_PG_LLVM_DEPS 		bison 		coreutils 		dpkg-dev dpkg 		flex 		g++ 		gcc 		krb5-dev 		libc-dev 		libedit-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		openldap-dev 		openssl-dev 		perl-dev 		perl-ipc-run 		perl-utils 		python3-dev 		tcl-dev 		util-linux-dev 		zlib-dev 		icu-dev 		lz4-dev 		zstd-dev 	; 		cd /usr/src/postgresql; 	awk '$1 == "#define" && $2 == "DEFAULT_PGSOCKET_DIR" && $3 == "\"/tmp\"" { $3 = "\"/run/postgresql\""; print; next } { print }' src/include/pg_config_manual.h > src/include/pg_config_manual.h.new; 	grep '/run/postgresql' src/include/pg_config_manual.h.new; 	mv src/include/pg_config_manual.h.new src/include/pg_config_manual.h; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 		export LLVM_CONFIG="/usr/lib/llvm22/bin/llvm-config"; 	export CLANG=clang-22; 		./configure 		--enable-option-checking=fatal 		--build="$gnuArch" 		--enable-integer-datetimes 		--enable-tap-tests 		--disable-rpath 		--with-uuid=e2fs 		--with-pgport=5432 		--with-system-tzdata=/usr/share/zoneinfo 		--prefix=/usr/local 		--with-includes=/usr/local/include 		--with-libraries=/usr/local/lib 		--with-gssapi 		--with-icu 		--with-ldap 		--with-libxml 		--with-libxslt 		--with-llvm 		--with-lz4 		--with-openssl 		--with-perl 		--with-python 		--with-tcl 		--with-zstd 	; 	make -j "$(nproc)" world-bin; 	make install-world-bin; 	make -C contrib install; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 			| grep -v -e perl -e python -e tcl 	)"; 	apk add --no-cache --virtual .postgresql-rundeps 		$runDeps 		bash 		tzdata 		zstd 		icu-data-full 		$([ "$(apk --print-arch)" != 'ppc64le' ] && echo 'nss_wrapper') 	; 	apk del --no-network .build-deps; 	cd /; 	rm -rf 		/usr/src/postgresql 		/usr/local/share/doc 		/usr/local/share/man 	; 		postgres --version # buildkit
# Tue, 08 Dec 2026 01:26:28 GMT
RUN set -eux; 	cp -v /usr/local/share/postgresql/postgresql.conf.sample /usr/local/share/postgresql/postgresql.conf.sample.orig; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/local/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/local/share/postgresql/postgresql.conf.sample # buildkit
# Tue, 08 Dec 2026 01:26:28 GMT
ENV PGDATA=/var/lib/postgresql/data
# Tue, 08 Dec 2026 01:26:28 GMT
RUN install --verbose --directory --owner postgres --group postgres --mode 1777 "$PGDATA" # buildkit
# Tue, 08 Dec 2026 01:26:28 GMT
VOLUME [/var/lib/postgresql/data]
# Tue, 08 Dec 2026 01:26:28 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 01:26:28 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Tue, 08 Dec 2026 01:26:28 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 01:26:28 GMT
STOPSIGNAL SIGINT
# Tue, 08 Dec 2026 01:26:28 GMT
EXPOSE map[5432/tcp:{}]
# Tue, 08 Dec 2026 01:26:28 GMT
CMD ["postgres"]
```

-	Layers:
	-	`sha256:087fcfd3da7821e5b3b14d6b59db37bd9ab9b54f578dedce1b58bdcd98c5b158`  
		Last Modified: Fri, 04 Dec 2026 01:22:28 GMT  
		Size: 3.7 MB (3693956 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:08b4b6215134b2b4c88f8db17734a020cd7c98a775b413ef86cc44ae6ba07f57`  
		Last Modified: Tue, 08 Dec 2026 01:26:44 GMT  
		Size: 1.0 KB (1002 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:21f375d3d7441e4e4cc7a742b3429e86d5c5019b0022d7a975c705c4e37aa618`  
		Last Modified: Tue, 08 Dec 2026 01:26:44 GMT  
		Size: 869.8 KB (869806 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8bd922fa16ee6a1e3ce16b689821565bcb620dadb2f13a748d9211e2a686eb99`  
		Last Modified: Tue, 08 Dec 2026 01:26:44 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d43012fe19cc08ecde16b1d6bd5b5ae65a893785e1a3a661393b38f6a7ba7c13`  
		Last Modified: Tue, 08 Dec 2026 01:26:47 GMT  
		Size: 122.3 MB (122324062 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8c319442a398ec1c406d9989a2028b2ab0b006fddc747d3a204cbafe1b001b6f`  
		Last Modified: Tue, 08 Dec 2026 01:26:45 GMT  
		Size: 10.0 KB (10000 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8a5e51fb840dee16739025961a91630446ca14d4313d3b80edcbbe977b83d3b9`  
		Last Modified: Tue, 08 Dec 2026 01:26:45 GMT  
		Size: 167.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8ba93052c4bacd7a80f56f232dd126e7d76c856aa3833878444bb1be961f6276`  
		Last Modified: Tue, 08 Dec 2026 01:26:45 GMT  
		Size: 6.1 KB (6106 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d0481f19eeaf480b88e600f68b11df10127e6f00d233b8be04725afa1ed69791`  
		Last Modified: Tue, 08 Dec 2026 01:26:46 GMT  
		Size: 183.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:17-alpine3.25` - unknown; unknown

```console
$ docker pull postgres@sha256:e1eeb47262d17603f56bc64e027fe5cc9b1709c7e210abdbfadab6c1de0bc1ac
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **638.6 KB (638584 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c7bee1082a3589ac0296af2ff54396d9d3ebc10283c3b642868f1c632d33f02a`

```dockerfile
```

-	Layers:
	-	`sha256:45282e349ea43250c8f65d00426d3fb85b29a4b808f488b6fd12d52b30dc6040`  
		Last Modified: Tue, 08 Dec 2026 01:26:44 GMT  
		Size: 598.8 KB (598796 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f2f1c983792d1e03cee7bcc802c50fff9321c5f059075400c23b73fb43558e01`  
		Last Modified: Tue, 08 Dec 2026 01:26:44 GMT  
		Size: 39.8 KB (39788 bytes)  
		MIME: application/vnd.in-toto+json

### `postgres:17-alpine3.25` - linux; ppc64le

```console
$ docker pull postgres@sha256:99aa87f49a443000e0e17c1a1e3e9a0c102fce1bd15f84746d8153bce6c9cf49
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **122.5 MB (122518077 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f9bb2b36118283983da1d33e749d8d441adbe3b5ba33fec72e97574a7ca6bbd9`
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
ENV PG_MAJOR=17
# Tue, 08 Dec 2026 05:07:17 GMT
ENV PG_VERSION=17.12
# Tue, 08 Dec 2026 05:07:17 GMT
ENV PG_SHA256=9cf136a703d8ee2f83465c43be4e9e8e7930c82b0bfba13be7e2537be769ac55
# Tue, 08 Dec 2026 05:07:17 GMT
ENV DOCKER_PG_LLVM_DEPS=llvm22-dev 		clang22
# Tue, 08 Dec 2026 05:21:22 GMT
RUN set -eux; 		wget -O postgresql.tar.bz2 "https://ftp.postgresql.org/pub/source/v$PG_VERSION/postgresql-$PG_VERSION.tar.bz2"; 	echo "$PG_SHA256 *postgresql.tar.bz2" | sha256sum -c -; 	mkdir -p /usr/src/postgresql; 	tar 		--extract 		--file postgresql.tar.bz2 		--directory /usr/src/postgresql 		--strip-components 1 	; 	rm postgresql.tar.bz2; 		apk add --no-cache --virtual .build-deps 		$DOCKER_PG_LLVM_DEPS 		bison 		coreutils 		dpkg-dev dpkg 		flex 		g++ 		gcc 		krb5-dev 		libc-dev 		libedit-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		openldap-dev 		openssl-dev 		perl-dev 		perl-ipc-run 		perl-utils 		python3-dev 		tcl-dev 		util-linux-dev 		zlib-dev 		icu-dev 		lz4-dev 		zstd-dev 	; 		cd /usr/src/postgresql; 	awk '$1 == "#define" && $2 == "DEFAULT_PGSOCKET_DIR" && $3 == "\"/tmp\"" { $3 = "\"/run/postgresql\""; print; next } { print }' src/include/pg_config_manual.h > src/include/pg_config_manual.h.new; 	grep '/run/postgresql' src/include/pg_config_manual.h.new; 	mv src/include/pg_config_manual.h.new src/include/pg_config_manual.h; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 		export LLVM_CONFIG="/usr/lib/llvm22/bin/llvm-config"; 	export CLANG=clang-22; 		./configure 		--enable-option-checking=fatal 		--build="$gnuArch" 		--enable-integer-datetimes 		--enable-tap-tests 		--disable-rpath 		--with-uuid=e2fs 		--with-pgport=5432 		--with-system-tzdata=/usr/share/zoneinfo 		--prefix=/usr/local 		--with-includes=/usr/local/include 		--with-libraries=/usr/local/lib 		--with-gssapi 		--with-icu 		--with-ldap 		--with-libxml 		--with-libxslt 		--with-llvm 		--with-lz4 		--with-openssl 		--with-perl 		--with-python 		--with-tcl 		--with-zstd 	; 	make -j "$(nproc)" world-bin; 	make install-world-bin; 	make -C contrib install; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 			| grep -v -e perl -e python -e tcl 	)"; 	apk add --no-cache --virtual .postgresql-rundeps 		$runDeps 		bash 		tzdata 		zstd 		icu-data-full 		$([ "$(apk --print-arch)" != 'ppc64le' ] && echo 'nss_wrapper') 	; 	apk del --no-network .build-deps; 	cd /; 	rm -rf 		/usr/src/postgresql 		/usr/local/share/doc 		/usr/local/share/man 	; 		postgres --version # buildkit
# Tue, 08 Dec 2026 05:21:22 GMT
RUN set -eux; 	cp -v /usr/local/share/postgresql/postgresql.conf.sample /usr/local/share/postgresql/postgresql.conf.sample.orig; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/local/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/local/share/postgresql/postgresql.conf.sample # buildkit
# Tue, 08 Dec 2026 05:21:22 GMT
ENV PGDATA=/var/lib/postgresql/data
# Tue, 08 Dec 2026 05:21:22 GMT
RUN install --verbose --directory --owner postgres --group postgres --mode 1777 "$PGDATA" # buildkit
# Tue, 08 Dec 2026 05:21:22 GMT
VOLUME [/var/lib/postgresql/data]
# Tue, 08 Dec 2026 05:21:22 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 05:21:23 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Tue, 08 Dec 2026 05:21:23 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 05:21:23 GMT
STOPSIGNAL SIGINT
# Tue, 08 Dec 2026 05:21:23 GMT
EXPOSE map[5432/tcp:{}]
# Tue, 08 Dec 2026 05:21:23 GMT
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
	-	`sha256:d195e2da4de91acbc1eebbe02a4e095b4f64c13766a44d07e456a4344fc9c8f4`  
		Last Modified: Tue, 08 Dec 2026 05:21:59 GMT  
		Size: 117.8 MB (117805279 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0f1de42c6afb7b467290b2c0cae3b3e247e8705936c88e2a26de81fd18d1477b`  
		Last Modified: Tue, 08 Dec 2026 05:21:56 GMT  
		Size: 10.0 KB (10006 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c9fad3cbc1b1f9d839416180c6f4950371ea85489dd02a000e98bd31d221d854`  
		Last Modified: Tue, 08 Dec 2026 05:21:56 GMT  
		Size: 169.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0e9e3080cd5828481605d0b6bba802237d53532da673abc8e9ed08e7b5d80f0f`  
		Last Modified: Tue, 08 Dec 2026 05:21:56 GMT  
		Size: 6.1 KB (6105 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b863857c06b4acd11536e30368e7cb2234fde5f129ce434ba4756f1cb1408560`  
		Last Modified: Tue, 08 Dec 2026 05:21:58 GMT  
		Size: 183.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:17-alpine3.25` - unknown; unknown

```console
$ docker pull postgres@sha256:b1de0fc749588ac2a9b55bc869dd43b7ff7756196562028309e3b9fbf2977b57
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **636.4 KB (636431 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:676940a017c23ad19e0dee6aa44ce9e9e4966e13cc4f9f8bb1a87fff3c7f51e0`

```dockerfile
```

-	Layers:
	-	`sha256:7abcff17379169279eeead5fd47fe61a540e0c220f82ff369a81ba8b43b15afa`  
		Last Modified: Tue, 08 Dec 2026 05:21:56 GMT  
		Size: 596.5 KB (596542 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:239bcf63d365a51aabda56c762835f90a0616b79efcfccae012a5536045aaff0`  
		Last Modified: Tue, 08 Dec 2026 05:21:56 GMT  
		Size: 39.9 KB (39889 bytes)  
		MIME: application/vnd.in-toto+json

### `postgres:17-alpine3.25` - linux; riscv64

```console
$ docker pull postgres@sha256:afbe551ca3bb68c63917948bcdc1b07a5c0b39bf89b2ae6065f0d109dd935bca
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **122.4 MB (122431629 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7b63a2bc35687de68f1fff14cd3727fac4e5084c656e555adf4ee5c0fd8935bc`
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
ENV PG_MAJOR=17
# Thu, 10 Dec 2026 12:52:24 GMT
ENV PG_VERSION=17.12
# Thu, 10 Dec 2026 12:52:24 GMT
ENV PG_SHA256=9cf136a703d8ee2f83465c43be4e9e8e7930c82b0bfba13be7e2537be769ac55
# Thu, 10 Dec 2026 12:52:24 GMT
ENV DOCKER_PG_LLVM_DEPS=llvm22-dev 		clang22
# Thu, 10 Dec 2026 17:44:35 GMT
RUN set -eux; 		wget -O postgresql.tar.bz2 "https://ftp.postgresql.org/pub/source/v$PG_VERSION/postgresql-$PG_VERSION.tar.bz2"; 	echo "$PG_SHA256 *postgresql.tar.bz2" | sha256sum -c -; 	mkdir -p /usr/src/postgresql; 	tar 		--extract 		--file postgresql.tar.bz2 		--directory /usr/src/postgresql 		--strip-components 1 	; 	rm postgresql.tar.bz2; 		apk add --no-cache --virtual .build-deps 		$DOCKER_PG_LLVM_DEPS 		bison 		coreutils 		dpkg-dev dpkg 		flex 		g++ 		gcc 		krb5-dev 		libc-dev 		libedit-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		openldap-dev 		openssl-dev 		perl-dev 		perl-ipc-run 		perl-utils 		python3-dev 		tcl-dev 		util-linux-dev 		zlib-dev 		icu-dev 		lz4-dev 		zstd-dev 	; 		cd /usr/src/postgresql; 	awk '$1 == "#define" && $2 == "DEFAULT_PGSOCKET_DIR" && $3 == "\"/tmp\"" { $3 = "\"/run/postgresql\""; print; next } { print }' src/include/pg_config_manual.h > src/include/pg_config_manual.h.new; 	grep '/run/postgresql' src/include/pg_config_manual.h.new; 	mv src/include/pg_config_manual.h.new src/include/pg_config_manual.h; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 		export LLVM_CONFIG="/usr/lib/llvm22/bin/llvm-config"; 	export CLANG=clang-22; 		./configure 		--enable-option-checking=fatal 		--build="$gnuArch" 		--enable-integer-datetimes 		--enable-tap-tests 		--disable-rpath 		--with-uuid=e2fs 		--with-pgport=5432 		--with-system-tzdata=/usr/share/zoneinfo 		--prefix=/usr/local 		--with-includes=/usr/local/include 		--with-libraries=/usr/local/lib 		--with-gssapi 		--with-icu 		--with-ldap 		--with-libxml 		--with-libxslt 		--with-llvm 		--with-lz4 		--with-openssl 		--with-perl 		--with-python 		--with-tcl 		--with-zstd 	; 	make -j "$(nproc)" world-bin; 	make install-world-bin; 	make -C contrib install; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 			| grep -v -e perl -e python -e tcl 	)"; 	apk add --no-cache --virtual .postgresql-rundeps 		$runDeps 		bash 		tzdata 		zstd 		icu-data-full 		$([ "$(apk --print-arch)" != 'ppc64le' ] && echo 'nss_wrapper') 	; 	apk del --no-network .build-deps; 	cd /; 	rm -rf 		/usr/src/postgresql 		/usr/local/share/doc 		/usr/local/share/man 	; 		postgres --version # buildkit
# Thu, 10 Dec 2026 17:44:35 GMT
RUN set -eux; 	cp -v /usr/local/share/postgresql/postgresql.conf.sample /usr/local/share/postgresql/postgresql.conf.sample.orig; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/local/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/local/share/postgresql/postgresql.conf.sample # buildkit
# Thu, 10 Dec 2026 17:44:35 GMT
ENV PGDATA=/var/lib/postgresql/data
# Thu, 10 Dec 2026 17:44:36 GMT
RUN install --verbose --directory --owner postgres --group postgres --mode 1777 "$PGDATA" # buildkit
# Thu, 10 Dec 2026 17:44:36 GMT
VOLUME [/var/lib/postgresql/data]
# Thu, 10 Dec 2026 17:44:36 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Thu, 10 Dec 2026 17:44:36 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Thu, 10 Dec 2026 17:44:36 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 10 Dec 2026 17:44:36 GMT
STOPSIGNAL SIGINT
# Thu, 10 Dec 2026 17:44:36 GMT
EXPOSE map[5432/tcp:{}]
# Thu, 10 Dec 2026 17:44:36 GMT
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
	-	`sha256:b383fdad501ba5d3b2007f8d575aaa27733a0333e12a591a904bba64d8b37b66`  
		Last Modified: Thu, 10 Dec 2026 17:47:59 GMT  
		Size: 118.0 MB (117972554 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24464bcb036eb5e552d3cc4ba5797a72e0f0af6ff301fb74f9036bdbf53db215`  
		Last Modified: Thu, 10 Dec 2026 17:47:41 GMT  
		Size: 10.0 KB (10008 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e9470bc5d5c20de1678a636f7b5edfa4b5990f9df8cee82e0daa8c1d565718b4`  
		Last Modified: Thu, 10 Dec 2026 17:47:40 GMT  
		Size: 169.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6d08f1dacf4fb420d641124ccc7a24d88704c0448482e5fc898806e2fd236785`  
		Last Modified: Thu, 10 Dec 2026 17:47:41 GMT  
		Size: 6.1 KB (6113 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1cbb33e6d9f922a3bfae1c73d621210a93fe65187be267334e8471f0a15f8789`  
		Last Modified: Thu, 10 Dec 2026 17:47:42 GMT  
		Size: 188.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:17-alpine3.25` - unknown; unknown

```console
$ docker pull postgres@sha256:e67475259d8aaf0b7432bc73444500709a367a56e5965aaf53a4ffc614721e89
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **638.1 KB (638089 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:65fd502e93dd3801d5967a5d92038a7b437202247e213bfe95bfe3f2441a4508`

```dockerfile
```

-	Layers:
	-	`sha256:0d1bcdb3a948db43bb00710f1873fa4496864576e31ecd7e94337e865434187a`  
		Last Modified: Thu, 10 Dec 2026 17:47:41 GMT  
		Size: 598.2 KB (598200 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:71b9d10d0056fcaa26c416f63872b3addeb250e026576c17db916ff010eb9829`  
		Last Modified: Thu, 10 Dec 2026 17:47:40 GMT  
		Size: 39.9 KB (39889 bytes)  
		MIME: application/vnd.in-toto+json

### `postgres:17-alpine3.25` - linux; s390x

```console
$ docker pull postgres@sha256:81e0eb992c68675fc2542c00b67ae1d67d39ccbdc1a375635a4c781054608818
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **126.4 MB (126405135 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2751ae8737addeff1d9faf8005781a8af0ef65f7359248f07c5940dd53026f43`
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
ENV PG_MAJOR=17
# Tue, 08 Dec 2026 02:02:14 GMT
ENV PG_VERSION=17.12
# Tue, 08 Dec 2026 02:02:14 GMT
ENV PG_SHA256=9cf136a703d8ee2f83465c43be4e9e8e7930c82b0bfba13be7e2537be769ac55
# Tue, 08 Dec 2026 02:02:14 GMT
ENV DOCKER_PG_LLVM_DEPS=llvm22-dev 		clang22
# Tue, 08 Dec 2026 02:13:46 GMT
RUN set -eux; 		wget -O postgresql.tar.bz2 "https://ftp.postgresql.org/pub/source/v$PG_VERSION/postgresql-$PG_VERSION.tar.bz2"; 	echo "$PG_SHA256 *postgresql.tar.bz2" | sha256sum -c -; 	mkdir -p /usr/src/postgresql; 	tar 		--extract 		--file postgresql.tar.bz2 		--directory /usr/src/postgresql 		--strip-components 1 	; 	rm postgresql.tar.bz2; 		apk add --no-cache --virtual .build-deps 		$DOCKER_PG_LLVM_DEPS 		bison 		coreutils 		dpkg-dev dpkg 		flex 		g++ 		gcc 		krb5-dev 		libc-dev 		libedit-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		openldap-dev 		openssl-dev 		perl-dev 		perl-ipc-run 		perl-utils 		python3-dev 		tcl-dev 		util-linux-dev 		zlib-dev 		icu-dev 		lz4-dev 		zstd-dev 	; 		cd /usr/src/postgresql; 	awk '$1 == "#define" && $2 == "DEFAULT_PGSOCKET_DIR" && $3 == "\"/tmp\"" { $3 = "\"/run/postgresql\""; print; next } { print }' src/include/pg_config_manual.h > src/include/pg_config_manual.h.new; 	grep '/run/postgresql' src/include/pg_config_manual.h.new; 	mv src/include/pg_config_manual.h.new src/include/pg_config_manual.h; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 		export LLVM_CONFIG="/usr/lib/llvm22/bin/llvm-config"; 	export CLANG=clang-22; 		./configure 		--enable-option-checking=fatal 		--build="$gnuArch" 		--enable-integer-datetimes 		--enable-tap-tests 		--disable-rpath 		--with-uuid=e2fs 		--with-pgport=5432 		--with-system-tzdata=/usr/share/zoneinfo 		--prefix=/usr/local 		--with-includes=/usr/local/include 		--with-libraries=/usr/local/lib 		--with-gssapi 		--with-icu 		--with-ldap 		--with-libxml 		--with-libxslt 		--with-llvm 		--with-lz4 		--with-openssl 		--with-perl 		--with-python 		--with-tcl 		--with-zstd 	; 	make -j "$(nproc)" world-bin; 	make install-world-bin; 	make -C contrib install; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 			| grep -v -e perl -e python -e tcl 	)"; 	apk add --no-cache --virtual .postgresql-rundeps 		$runDeps 		bash 		tzdata 		zstd 		icu-data-full 		$([ "$(apk --print-arch)" != 'ppc64le' ] && echo 'nss_wrapper') 	; 	apk del --no-network .build-deps; 	cd /; 	rm -rf 		/usr/src/postgresql 		/usr/local/share/doc 		/usr/local/share/man 	; 		postgres --version # buildkit
# Tue, 08 Dec 2026 02:13:48 GMT
RUN set -eux; 	cp -v /usr/local/share/postgresql/postgresql.conf.sample /usr/local/share/postgresql/postgresql.conf.sample.orig; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/local/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/local/share/postgresql/postgresql.conf.sample # buildkit
# Tue, 08 Dec 2026 02:13:48 GMT
ENV PGDATA=/var/lib/postgresql/data
# Tue, 08 Dec 2026 02:13:51 GMT
RUN install --verbose --directory --owner postgres --group postgres --mode 1777 "$PGDATA" # buildkit
# Tue, 08 Dec 2026 02:13:51 GMT
VOLUME [/var/lib/postgresql/data]
# Tue, 08 Dec 2026 02:13:54 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 02:13:55 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Tue, 08 Dec 2026 02:13:55 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 02:13:55 GMT
STOPSIGNAL SIGINT
# Tue, 08 Dec 2026 02:13:55 GMT
EXPOSE map[5432/tcp:{}]
# Tue, 08 Dec 2026 02:13:55 GMT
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
	-	`sha256:fb804ea9643fb3ef1e64ac763d9064df4e6263f92f80dc32ff281fce1fe2f1b3`  
		Last Modified: Tue, 08 Dec 2026 02:14:49 GMT  
		Size: 121.8 MB (121782799 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:28b3105cf6762e9143b0669e49aa61919d2a38fbf8166e39ec4db775e8cdaf09`  
		Last Modified: Tue, 08 Dec 2026 02:14:42 GMT  
		Size: 10.0 KB (10005 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9e2ac3fd4f1a2f0858b1c9f0e95ea0f5bbe66d6ad8e1cc08cc4a5a46989f05fa`  
		Last Modified: Tue, 08 Dec 2026 02:14:42 GMT  
		Size: 169.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0fed85e25190b379f16e38fbf4c80bc5e2073840defc529e7b589b8deecd48fb`  
		Last Modified: Tue, 08 Dec 2026 02:14:42 GMT  
		Size: 6.1 KB (6106 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8eb90010c195afb377147d6b9c1eb7afe071aa41be228dd13711e2913ae000bf`  
		Last Modified: Tue, 08 Dec 2026 02:14:45 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:17-alpine3.25` - unknown; unknown

```console
$ docker pull postgres@sha256:31b2df8bb15299e205fbb05ffc9ceb97d518a7fe19f773fcf13ac1e13d7c3a23
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **638.0 KB (638002 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ac617deed802a9d16c2369dd8762cc91dfc350e502031ff54439a478438d28da`

```dockerfile
```

-	Layers:
	-	`sha256:5271c64fc3a71c231c3dea49b152b173513328a28f41a5587ae50b055daf5b02`  
		Last Modified: Tue, 08 Dec 2026 02:14:42 GMT  
		Size: 598.2 KB (598170 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:81a99a6ca09cdf8c52bec5444953226e1e5bf24b70a1e3dab5610fb2d2417a3e`  
		Last Modified: Tue, 08 Dec 2026 02:14:42 GMT  
		Size: 39.8 KB (39832 bytes)  
		MIME: application/vnd.in-toto+json
