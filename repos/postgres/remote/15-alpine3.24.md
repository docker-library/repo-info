## `postgres:15-alpine3.24`

```console
$ docker pull postgres@sha256:8f2be9a53c1d8ac9b05479dfd67b7e9fcf50c121994507b010049dd17d56d7cb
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

### `postgres:15-alpine3.24` - linux; amd64

```console
$ docker pull postgres@sha256:b34278e7d3a52f4514ea667e5b23492fcaf6f8ad53b4e0f29eb3b828f0897adb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **120.7 MB (120667451 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d30d6edcef47bb5995ffacb311d50f9d58dfde14768746a40ae13565de9d273e`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["postgres"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:28 GMT
ADD alpine-minirootfs-3.24.4-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:28 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 00:57:42 GMT
RUN set -eux; 	addgroup -g 70 -S postgres; 	adduser -u 70 -S -D -G postgres -H -h /var/lib/postgresql -s /bin/sh postgres; 		install --verbose --directory --owner postgres --group postgres --mode 1777 /var/lib/postgresql; 		install --verbose --directory --owner postgres --group postgres --mode 3777 /run/postgresql # buildkit
# Wed, 16 Dec 2026 00:57:44 GMT
ENV GOSU_VERSION=1.20
# Wed, 16 Dec 2026 00:57:44 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 16 Dec 2026 00:57:45 GMT
RUN set -eux; ln -svf gosu /usr/local/bin/su-exec; su-exec nobody true # backwards compatibility (removed in PostgreSQL 17+) # buildkit
# Wed, 16 Dec 2026 00:57:45 GMT
ENV LANG=en_US.utf8
# Wed, 16 Dec 2026 00:57:45 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 00:57:45 GMT
ENV PG_MAJOR=15
# Wed, 16 Dec 2026 00:57:45 GMT
ENV PG_VERSION=15.20
# Wed, 16 Dec 2026 00:57:45 GMT
ENV PG_SHA256=30e65cbbb771a39b553ed2df7e65622e65647aed55dbc19bd0fe853ff0a08442
# Wed, 16 Dec 2026 00:57:45 GMT
ENV DOCKER_PG_LLVM_DEPS=llvm22-dev 		clang22
# Wed, 16 Dec 2026 00:59:47 GMT
RUN set -eux; 		wget -O postgresql.tar.bz2 "https://ftp.postgresql.org/pub/source/v$PG_VERSION/postgresql-$PG_VERSION.tar.bz2"; 	echo "$PG_SHA256 *postgresql.tar.bz2" | sha256sum -c -; 	mkdir -p /usr/src/postgresql; 	tar 		--extract 		--file postgresql.tar.bz2 		--directory /usr/src/postgresql 		--strip-components 1 	; 	rm postgresql.tar.bz2; 		apk add --no-cache --virtual .build-deps 		$DOCKER_PG_LLVM_DEPS 		bison 		coreutils 		dpkg-dev dpkg 		flex 		g++ 		gcc 		krb5-dev 		libc-dev 		libedit-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		openldap-dev 		openssl-dev 		perl-dev 		perl-ipc-run 		perl-utils 		python3-dev 		tcl-dev 		util-linux-dev 		zlib-dev 		icu-dev 		lz4-dev 		zstd-dev 	; 		cd /usr/src/postgresql; 	awk '$1 == "#define" && $2 == "DEFAULT_PGSOCKET_DIR" && $3 == "\"/tmp\"" { $3 = "\"/run/postgresql\""; print; next } { print }' src/include/pg_config_manual.h > src/include/pg_config_manual.h.new; 	grep '/run/postgresql' src/include/pg_config_manual.h.new; 	mv src/include/pg_config_manual.h.new src/include/pg_config_manual.h; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 		export LLVM_CONFIG="/usr/lib/llvm22/bin/llvm-config"; 	export CLANG=clang-22; 		./configure 		--enable-option-checking=fatal 		--build="$gnuArch" 		--enable-integer-datetimes 		--enable-thread-safety 		--enable-tap-tests 		--disable-rpath 		--with-uuid=e2fs 		--with-gnu-ld 		--with-pgport=5432 		--with-system-tzdata=/usr/share/zoneinfo 		--prefix=/usr/local 		--with-includes=/usr/local/include 		--with-libraries=/usr/local/lib 		--with-gssapi 		--with-icu 		--with-ldap 		--with-libxml 		--with-libxslt 		--with-llvm 		--with-lz4 		--with-openssl 		--with-perl 		--with-python 		--with-tcl 		--with-zstd 	; 	make -j "$(nproc)" world-bin; 	make install-world-bin; 	make -C contrib install; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 			| grep -v -e perl -e python -e tcl 	)"; 	apk add --no-cache --virtual .postgresql-rundeps 		$runDeps 		bash 		tzdata 		zstd 		icu-data-full 		$([ "$(apk --print-arch)" != 'ppc64le' ] && echo 'nss_wrapper') 	; 	apk del --no-network .build-deps; 	cd /; 	rm -rf 		/usr/src/postgresql 		/usr/local/share/doc 		/usr/local/share/man 	; 		postgres --version # buildkit
# Wed, 16 Dec 2026 00:59:47 GMT
RUN set -eux; 	cp -v /usr/local/share/postgresql/postgresql.conf.sample /usr/local/share/postgresql/postgresql.conf.sample.orig; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/local/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/local/share/postgresql/postgresql.conf.sample # buildkit
# Wed, 16 Dec 2026 00:59:47 GMT
ENV PGDATA=/var/lib/postgresql/data
# Wed, 16 Dec 2026 00:59:47 GMT
RUN install --verbose --directory --owner postgres --group postgres --mode 1777 "$PGDATA" # buildkit
# Wed, 16 Dec 2026 00:59:47 GMT
VOLUME [/var/lib/postgresql/data]
# Wed, 16 Dec 2026 00:59:47 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 00:59:47 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Wed, 16 Dec 2026 00:59:47 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 00:59:47 GMT
STOPSIGNAL SIGINT
# Wed, 16 Dec 2026 00:59:47 GMT
EXPOSE map[5432/tcp:{}]
# Wed, 16 Dec 2026 00:59:47 GMT
CMD ["postgres"]
```

-	Layers:
	-	`sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17`  
		Last Modified: Thu, 05 Nov 2026 18:00:35 GMT  
		Size: 3.9 MB (3853673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:493c0a1da223fab24930b8ddc9e0ccaf4f69809a16531aa57b6bbd11d8dfcd2f`  
		Last Modified: Wed, 16 Dec 2026 01:00:11 GMT  
		Size: 995.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:310b2c348dc9fc451ec90daa48c65b95f6e7695f04c7406759aff9c50e54dc06`  
		Last Modified: Wed, 16 Dec 2026 01:00:10 GMT  
		Size: 901.1 KB (901107 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1e49f57aacf61d9596793c77685e75b6ebd3caa809ae9f77cdfe7080c55a6425`  
		Last Modified: Wed, 16 Dec 2026 01:00:10 GMT  
		Size: 175.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9060bc03e61dbd7de009414edf8a197d9b14914ca19fd4ade36b8319ea57e82b`  
		Last Modified: Wed, 16 Dec 2026 01:00:10 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:30f33b227fcb3ad8ff86f5604a3fc3b39e6332523c328542bb880843a196b385`  
		Last Modified: Wed, 16 Dec 2026 01:00:14 GMT  
		Size: 115.9 MB (115895373 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:430665b765b72df96000c3cc74ec59ed4bc6a2a586a56fc302522c9b249d6228`  
		Last Modified: Wed, 16 Dec 2026 01:00:12 GMT  
		Size: 9.5 KB (9489 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c52311a42aa8189f3907fc6f6b2ed2263807deae037d93bda279203555a0d472`  
		Last Modified: Wed, 16 Dec 2026 01:00:12 GMT  
		Size: 170.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:745666196c2248b635795e2382c2fef304f239ecb4964c01efd6a7f3a5ed981f`  
		Last Modified: Wed, 16 Dec 2026 01:00:13 GMT  
		Size: 6.2 KB (6171 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:81bd76a22b33cb8e06491b2ad4d46b1eb59799d1a684c2dc64a33f9f451e238d`  
		Last Modified: Wed, 16 Dec 2026 01:00:14 GMT  
		Size: 182.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:15-alpine3.24` - unknown; unknown

```console
$ docker pull postgres@sha256:a67a0ca7f6b3a3213321ddb69c9e9120f25873d6bd277f3a7bbadfc8f7e4b9ee
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **659.4 KB (659394 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d382af06b73ca3c5a781d25894825ec645148a1a1abfe4d26f87dead8205350b`

```dockerfile
```

-	Layers:
	-	`sha256:3afafdc1ccb62458a13a07371086165a61b7efbf083cf1ccb96dd56e8b18ce26`  
		Last Modified: Wed, 16 Dec 2026 01:00:10 GMT  
		Size: 617.6 KB (617650 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:545e4eb1518a4234cff306ded1a0fd17e12857378499f3c7f0fc4426cee64e8a`  
		Last Modified: Wed, 16 Dec 2026 01:00:10 GMT  
		Size: 41.7 KB (41744 bytes)  
		MIME: application/vnd.in-toto+json

### `postgres:15-alpine3.24` - linux; arm variant v6

```console
$ docker pull postgres@sha256:3c666e7842b1698eb37e6bafc067bc1606255603d945c3e4298480596e94a997
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **116.5 MB (116525672 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:376167302fa29671ca39e6e1f65c583427f874966c8b52e2028c88a123947e7b`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["postgres"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:33 GMT
ADD alpine-minirootfs-3.24.4-armhf.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:33 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 01:09:26 GMT
RUN set -eux; 	addgroup -g 70 -S postgres; 	adduser -u 70 -S -D -G postgres -H -h /var/lib/postgresql -s /bin/sh postgres; 		install --verbose --directory --owner postgres --group postgres --mode 1777 /var/lib/postgresql; 		install --verbose --directory --owner postgres --group postgres --mode 3777 /run/postgresql # buildkit
# Wed, 16 Dec 2026 01:09:30 GMT
ENV GOSU_VERSION=1.20
# Wed, 16 Dec 2026 01:09:30 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 16 Dec 2026 01:09:30 GMT
RUN set -eux; ln -svf gosu /usr/local/bin/su-exec; su-exec nobody true # backwards compatibility (removed in PostgreSQL 17+) # buildkit
# Wed, 16 Dec 2026 01:09:30 GMT
ENV LANG=en_US.utf8
# Wed, 16 Dec 2026 01:09:30 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 01:09:30 GMT
ENV PG_MAJOR=15
# Wed, 16 Dec 2026 01:09:30 GMT
ENV PG_VERSION=15.20
# Wed, 16 Dec 2026 01:09:30 GMT
ENV PG_SHA256=30e65cbbb771a39b553ed2df7e65622e65647aed55dbc19bd0fe853ff0a08442
# Wed, 16 Dec 2026 01:09:30 GMT
ENV DOCKER_PG_LLVM_DEPS=llvm22-dev 		clang22
# Wed, 16 Dec 2026 01:12:32 GMT
RUN set -eux; 		wget -O postgresql.tar.bz2 "https://ftp.postgresql.org/pub/source/v$PG_VERSION/postgresql-$PG_VERSION.tar.bz2"; 	echo "$PG_SHA256 *postgresql.tar.bz2" | sha256sum -c -; 	mkdir -p /usr/src/postgresql; 	tar 		--extract 		--file postgresql.tar.bz2 		--directory /usr/src/postgresql 		--strip-components 1 	; 	rm postgresql.tar.bz2; 		apk add --no-cache --virtual .build-deps 		$DOCKER_PG_LLVM_DEPS 		bison 		coreutils 		dpkg-dev dpkg 		flex 		g++ 		gcc 		krb5-dev 		libc-dev 		libedit-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		openldap-dev 		openssl-dev 		perl-dev 		perl-ipc-run 		perl-utils 		python3-dev 		tcl-dev 		util-linux-dev 		zlib-dev 		icu-dev 		lz4-dev 		zstd-dev 	; 		cd /usr/src/postgresql; 	awk '$1 == "#define" && $2 == "DEFAULT_PGSOCKET_DIR" && $3 == "\"/tmp\"" { $3 = "\"/run/postgresql\""; print; next } { print }' src/include/pg_config_manual.h > src/include/pg_config_manual.h.new; 	grep '/run/postgresql' src/include/pg_config_manual.h.new; 	mv src/include/pg_config_manual.h.new src/include/pg_config_manual.h; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 		export LLVM_CONFIG="/usr/lib/llvm22/bin/llvm-config"; 	export CLANG=clang-22; 		./configure 		--enable-option-checking=fatal 		--build="$gnuArch" 		--enable-integer-datetimes 		--enable-thread-safety 		--enable-tap-tests 		--disable-rpath 		--with-uuid=e2fs 		--with-gnu-ld 		--with-pgport=5432 		--with-system-tzdata=/usr/share/zoneinfo 		--prefix=/usr/local 		--with-includes=/usr/local/include 		--with-libraries=/usr/local/lib 		--with-gssapi 		--with-icu 		--with-ldap 		--with-libxml 		--with-libxslt 		--with-llvm 		--with-lz4 		--with-openssl 		--with-perl 		--with-python 		--with-tcl 		--with-zstd 	; 	make -j "$(nproc)" world-bin; 	make install-world-bin; 	make -C contrib install; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 			| grep -v -e perl -e python -e tcl 	)"; 	apk add --no-cache --virtual .postgresql-rundeps 		$runDeps 		bash 		tzdata 		zstd 		icu-data-full 		$([ "$(apk --print-arch)" != 'ppc64le' ] && echo 'nss_wrapper') 	; 	apk del --no-network .build-deps; 	cd /; 	rm -rf 		/usr/src/postgresql 		/usr/local/share/doc 		/usr/local/share/man 	; 		postgres --version # buildkit
# Wed, 16 Dec 2026 01:12:32 GMT
RUN set -eux; 	cp -v /usr/local/share/postgresql/postgresql.conf.sample /usr/local/share/postgresql/postgresql.conf.sample.orig; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/local/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/local/share/postgresql/postgresql.conf.sample # buildkit
# Wed, 16 Dec 2026 01:12:32 GMT
ENV PGDATA=/var/lib/postgresql/data
# Wed, 16 Dec 2026 01:12:32 GMT
RUN install --verbose --directory --owner postgres --group postgres --mode 1777 "$PGDATA" # buildkit
# Wed, 16 Dec 2026 01:12:32 GMT
VOLUME [/var/lib/postgresql/data]
# Wed, 16 Dec 2026 01:12:32 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 01:12:32 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Wed, 16 Dec 2026 01:12:32 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 01:12:32 GMT
STOPSIGNAL SIGINT
# Wed, 16 Dec 2026 01:12:32 GMT
EXPOSE map[5432/tcp:{}]
# Wed, 16 Dec 2026 01:12:32 GMT
CMD ["postgres"]
```

-	Layers:
	-	`sha256:bbbd9a2247710d6d877faf0dc146019901aef9271f5acb2dfc6fd59a9f3d0916`  
		Last Modified: Thu, 05 Nov 2026 18:00:37 GMT  
		Size: 3.6 MB (3558401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:134515bfab08c2cb9d143872e49a8a1f1276517bacc1affd793d01bbb668eb31`  
		Last Modified: Wed, 16 Dec 2026 01:12:45 GMT  
		Size: 996.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d34ea014b99d8c021cb7d9d97602f5d4c9bc82bdf3906fb515492656143e3a2b`  
		Last Modified: Wed, 16 Dec 2026 01:12:45 GMT  
		Size: 865.4 KB (865398 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:44a1dc36c107bea8b3cf60551ed9a76c91958731fc56f56d0092acc99effaa9d`  
		Last Modified: Wed, 16 Dec 2026 01:12:45 GMT  
		Size: 171.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c9b7c0a3727d70b09fa895fda10fc8992e0b28d5431750f67a77acaf603647a3`  
		Last Modified: Wed, 16 Dec 2026 01:12:45 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5562b73b5610094ebe067a4166f9a7e22f18c206f58d6c2513361b044470c523`  
		Last Modified: Wed, 16 Dec 2026 01:12:49 GMT  
		Size: 112.1 MB (112084567 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5c0c8194cba8cdf97b3cfd071cbff9bdff2e0ba3bfdb1e40ce9c021c734768f3`  
		Last Modified: Wed, 16 Dec 2026 01:12:47 GMT  
		Size: 9.5 KB (9491 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8dd5993abfb65b75b6c88cd3d55a675bed23fda26aeed0365d951985636bdd2a`  
		Last Modified: Wed, 16 Dec 2026 01:12:47 GMT  
		Size: 170.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:23fb76ef3c047ffdf04a5b2873f6265d32db220b1af9267d67783231ff3bd9fe`  
		Last Modified: Wed, 16 Dec 2026 01:12:47 GMT  
		Size: 6.2 KB (6175 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e807c2642a4753b5d6e683c65c6b101cfb6f381c3e930acc33f15fe04ed9410d`  
		Last Modified: Wed, 16 Dec 2026 01:12:48 GMT  
		Size: 187.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:15-alpine3.24` - unknown; unknown

```console
$ docker pull postgres@sha256:21bf4749d3f88eb6457e7b80dde9ae89c0703b4de3b87b7f8549896aa622df48
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **41.7 KB (41684 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9f6b050d607a26a7061ee83513d99f8ec2b70692eef5cc76efe407f41842535c`

```dockerfile
```

-	Layers:
	-	`sha256:da151bf8a150067311f56d41e07c30fe884768395f1b3beb85f62ba2f031c2a3`  
		Last Modified: Wed, 16 Dec 2026 01:12:45 GMT  
		Size: 41.7 KB (41684 bytes)  
		MIME: application/vnd.in-toto+json

### `postgres:15-alpine3.24` - linux; arm variant v7

```console
$ docker pull postgres@sha256:706cd4db3d6abcdfd792d9f845303f3ddb12431d4f17690d860aa74392ddd2ce
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **109.9 MB (109854004 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6e9757da7a16cbdf21d2d1a5add7835721d625232777e1c060651d15038835c3`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["postgres"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:33 GMT
ADD alpine-minirootfs-3.24.4-armv7.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:33 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 01:14:29 GMT
RUN set -eux; 	addgroup -g 70 -S postgres; 	adduser -u 70 -S -D -G postgres -H -h /var/lib/postgresql -s /bin/sh postgres; 		install --verbose --directory --owner postgres --group postgres --mode 1777 /var/lib/postgresql; 		install --verbose --directory --owner postgres --group postgres --mode 3777 /run/postgresql # buildkit
# Wed, 16 Dec 2026 01:14:32 GMT
ENV GOSU_VERSION=1.20
# Wed, 16 Dec 2026 01:14:32 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 16 Dec 2026 01:14:32 GMT
RUN set -eux; ln -svf gosu /usr/local/bin/su-exec; su-exec nobody true # backwards compatibility (removed in PostgreSQL 17+) # buildkit
# Wed, 16 Dec 2026 01:14:32 GMT
ENV LANG=en_US.utf8
# Wed, 16 Dec 2026 01:14:32 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 01:14:32 GMT
ENV PG_MAJOR=15
# Wed, 16 Dec 2026 01:14:32 GMT
ENV PG_VERSION=15.20
# Wed, 16 Dec 2026 01:14:32 GMT
ENV PG_SHA256=30e65cbbb771a39b553ed2df7e65622e65647aed55dbc19bd0fe853ff0a08442
# Wed, 16 Dec 2026 01:14:32 GMT
ENV DOCKER_PG_LLVM_DEPS=llvm22-dev 		clang22
# Wed, 16 Dec 2026 01:17:20 GMT
RUN set -eux; 		wget -O postgresql.tar.bz2 "https://ftp.postgresql.org/pub/source/v$PG_VERSION/postgresql-$PG_VERSION.tar.bz2"; 	echo "$PG_SHA256 *postgresql.tar.bz2" | sha256sum -c -; 	mkdir -p /usr/src/postgresql; 	tar 		--extract 		--file postgresql.tar.bz2 		--directory /usr/src/postgresql 		--strip-components 1 	; 	rm postgresql.tar.bz2; 		apk add --no-cache --virtual .build-deps 		$DOCKER_PG_LLVM_DEPS 		bison 		coreutils 		dpkg-dev dpkg 		flex 		g++ 		gcc 		krb5-dev 		libc-dev 		libedit-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		openldap-dev 		openssl-dev 		perl-dev 		perl-ipc-run 		perl-utils 		python3-dev 		tcl-dev 		util-linux-dev 		zlib-dev 		icu-dev 		lz4-dev 		zstd-dev 	; 		cd /usr/src/postgresql; 	awk '$1 == "#define" && $2 == "DEFAULT_PGSOCKET_DIR" && $3 == "\"/tmp\"" { $3 = "\"/run/postgresql\""; print; next } { print }' src/include/pg_config_manual.h > src/include/pg_config_manual.h.new; 	grep '/run/postgresql' src/include/pg_config_manual.h.new; 	mv src/include/pg_config_manual.h.new src/include/pg_config_manual.h; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 		export LLVM_CONFIG="/usr/lib/llvm22/bin/llvm-config"; 	export CLANG=clang-22; 		./configure 		--enable-option-checking=fatal 		--build="$gnuArch" 		--enable-integer-datetimes 		--enable-thread-safety 		--enable-tap-tests 		--disable-rpath 		--with-uuid=e2fs 		--with-gnu-ld 		--with-pgport=5432 		--with-system-tzdata=/usr/share/zoneinfo 		--prefix=/usr/local 		--with-includes=/usr/local/include 		--with-libraries=/usr/local/lib 		--with-gssapi 		--with-icu 		--with-ldap 		--with-libxml 		--with-libxslt 		--with-llvm 		--with-lz4 		--with-openssl 		--with-perl 		--with-python 		--with-tcl 		--with-zstd 	; 	make -j "$(nproc)" world-bin; 	make install-world-bin; 	make -C contrib install; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 			| grep -v -e perl -e python -e tcl 	)"; 	apk add --no-cache --virtual .postgresql-rundeps 		$runDeps 		bash 		tzdata 		zstd 		icu-data-full 		$([ "$(apk --print-arch)" != 'ppc64le' ] && echo 'nss_wrapper') 	; 	apk del --no-network .build-deps; 	cd /; 	rm -rf 		/usr/src/postgresql 		/usr/local/share/doc 		/usr/local/share/man 	; 		postgres --version # buildkit
# Wed, 16 Dec 2026 01:17:20 GMT
RUN set -eux; 	cp -v /usr/local/share/postgresql/postgresql.conf.sample /usr/local/share/postgresql/postgresql.conf.sample.orig; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/local/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/local/share/postgresql/postgresql.conf.sample # buildkit
# Wed, 16 Dec 2026 01:17:20 GMT
ENV PGDATA=/var/lib/postgresql/data
# Wed, 16 Dec 2026 01:17:20 GMT
RUN install --verbose --directory --owner postgres --group postgres --mode 1777 "$PGDATA" # buildkit
# Wed, 16 Dec 2026 01:17:20 GMT
VOLUME [/var/lib/postgresql/data]
# Wed, 16 Dec 2026 01:17:20 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 01:17:20 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Wed, 16 Dec 2026 01:17:20 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 01:17:20 GMT
STOPSIGNAL SIGINT
# Wed, 16 Dec 2026 01:17:20 GMT
EXPOSE map[5432/tcp:{}]
# Wed, 16 Dec 2026 01:17:20 GMT
CMD ["postgres"]
```

-	Layers:
	-	`sha256:65a28aac190acedef9641ef1fe0a534d87761f771c07944b54d40fcab2536913`  
		Last Modified: Thu, 05 Nov 2026 18:00:41 GMT  
		Size: 3.3 MB (3267733 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6b2e9d536507089573f5b7dbcfcefe6eb8cf6bd64c92ef07d84e83184a151a6d`  
		Last Modified: Wed, 16 Dec 2026 01:17:34 GMT  
		Size: 998.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1e998c7d90a075081b0c4910cd933f0eb0e5c31bfcfa9ddece0f097340be6e2c`  
		Last Modified: Wed, 16 Dec 2026 01:17:34 GMT  
		Size: 865.4 KB (865415 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8897f041d4fa5628e579ab9dbc544c796669a3be10298f7cbcff03979241512d`  
		Last Modified: Wed, 16 Dec 2026 01:17:34 GMT  
		Size: 173.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f883c9f99e57963109244c58fe0fce1fe45f16e05d4f70733123b45fb6bd4b62`  
		Last Modified: Wed, 16 Dec 2026 01:17:34 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4bd1c4de5950863490a4e1d6efba548c908e9cf5cdfb93c7fec5740e930c04c2`  
		Last Modified: Wed, 16 Dec 2026 01:17:38 GMT  
		Size: 105.7 MB (105703554 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:41f71eeaf203372fc4dd2f16a1e0114334682c92c3b1c04f98a6057bf0d3c86f`  
		Last Modified: Wed, 16 Dec 2026 01:17:36 GMT  
		Size: 9.5 KB (9488 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4b52bd16e578d8f005382248173e01d0eb4e72b10149e626678d84d00ffdda64`  
		Last Modified: Wed, 16 Dec 2026 01:17:36 GMT  
		Size: 170.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5736af95ce9c1635a04996668b5974e51fa6b4bc0e7317a047a50f90e2a60f6b`  
		Last Modified: Wed, 16 Dec 2026 01:17:36 GMT  
		Size: 6.2 KB (6173 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:49529b83b9b2f7bf6b7db6b8256c21b94e0c7d2e906f3c94bee914981ff38fed`  
		Last Modified: Wed, 16 Dec 2026 01:17:37 GMT  
		Size: 184.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:15-alpine3.24` - unknown; unknown

```console
$ docker pull postgres@sha256:9f1395e96d2fe1239075d88081ff3f4aaf667705ea3f6c25f28b6e2f874a83ee
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **658.9 KB (658869 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8398bc78c2b4d141e7eba307df01d46bf9f33cb798b5eb581c5fa7b95b261daf`

```dockerfile
```

-	Layers:
	-	`sha256:3041622a3296a078e426956105e7077f0a78e3b8133c18e668c88fb2ece7c7a6`  
		Last Modified: Wed, 16 Dec 2026 01:17:34 GMT  
		Size: 617.0 KB (616970 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:664878e958bdbbd356d28544587d09a9558006e6d80a42acf65ab6e1ed6f4c2e`  
		Last Modified: Wed, 16 Dec 2026 01:17:34 GMT  
		Size: 41.9 KB (41899 bytes)  
		MIME: application/vnd.in-toto+json

### `postgres:15-alpine3.24` - linux; arm64 variant v8

```console
$ docker pull postgres@sha256:a6dd2720db154d49c6919fecb03a75e0eb92403b9d19857f3eba4ceedf369a02
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **118.7 MB (118719363 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bc6cb4b12d7c98c31bbf2b197254b43babf94327efc20dc7749501f7a21869d6`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["postgres"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:31 GMT
ADD alpine-minirootfs-3.24.4-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:31 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 00:57:37 GMT
RUN set -eux; 	addgroup -g 70 -S postgres; 	adduser -u 70 -S -D -G postgres -H -h /var/lib/postgresql -s /bin/sh postgres; 		install --verbose --directory --owner postgres --group postgres --mode 1777 /var/lib/postgresql; 		install --verbose --directory --owner postgres --group postgres --mode 3777 /run/postgresql # buildkit
# Wed, 16 Dec 2026 00:57:40 GMT
ENV GOSU_VERSION=1.20
# Wed, 16 Dec 2026 00:57:40 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 16 Dec 2026 00:57:40 GMT
RUN set -eux; ln -svf gosu /usr/local/bin/su-exec; su-exec nobody true # backwards compatibility (removed in PostgreSQL 17+) # buildkit
# Wed, 16 Dec 2026 00:57:40 GMT
ENV LANG=en_US.utf8
# Wed, 16 Dec 2026 00:57:40 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 00:57:40 GMT
ENV PG_MAJOR=15
# Wed, 16 Dec 2026 00:57:40 GMT
ENV PG_VERSION=15.20
# Wed, 16 Dec 2026 00:57:40 GMT
ENV PG_SHA256=30e65cbbb771a39b553ed2df7e65622e65647aed55dbc19bd0fe853ff0a08442
# Wed, 16 Dec 2026 00:57:40 GMT
ENV DOCKER_PG_LLVM_DEPS=llvm22-dev 		clang22
# Wed, 16 Dec 2026 00:59:50 GMT
RUN set -eux; 		wget -O postgresql.tar.bz2 "https://ftp.postgresql.org/pub/source/v$PG_VERSION/postgresql-$PG_VERSION.tar.bz2"; 	echo "$PG_SHA256 *postgresql.tar.bz2" | sha256sum -c -; 	mkdir -p /usr/src/postgresql; 	tar 		--extract 		--file postgresql.tar.bz2 		--directory /usr/src/postgresql 		--strip-components 1 	; 	rm postgresql.tar.bz2; 		apk add --no-cache --virtual .build-deps 		$DOCKER_PG_LLVM_DEPS 		bison 		coreutils 		dpkg-dev dpkg 		flex 		g++ 		gcc 		krb5-dev 		libc-dev 		libedit-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		openldap-dev 		openssl-dev 		perl-dev 		perl-ipc-run 		perl-utils 		python3-dev 		tcl-dev 		util-linux-dev 		zlib-dev 		icu-dev 		lz4-dev 		zstd-dev 	; 		cd /usr/src/postgresql; 	awk '$1 == "#define" && $2 == "DEFAULT_PGSOCKET_DIR" && $3 == "\"/tmp\"" { $3 = "\"/run/postgresql\""; print; next } { print }' src/include/pg_config_manual.h > src/include/pg_config_manual.h.new; 	grep '/run/postgresql' src/include/pg_config_manual.h.new; 	mv src/include/pg_config_manual.h.new src/include/pg_config_manual.h; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 		export LLVM_CONFIG="/usr/lib/llvm22/bin/llvm-config"; 	export CLANG=clang-22; 		./configure 		--enable-option-checking=fatal 		--build="$gnuArch" 		--enable-integer-datetimes 		--enable-thread-safety 		--enable-tap-tests 		--disable-rpath 		--with-uuid=e2fs 		--with-gnu-ld 		--with-pgport=5432 		--with-system-tzdata=/usr/share/zoneinfo 		--prefix=/usr/local 		--with-includes=/usr/local/include 		--with-libraries=/usr/local/lib 		--with-gssapi 		--with-icu 		--with-ldap 		--with-libxml 		--with-libxslt 		--with-llvm 		--with-lz4 		--with-openssl 		--with-perl 		--with-python 		--with-tcl 		--with-zstd 	; 	make -j "$(nproc)" world-bin; 	make install-world-bin; 	make -C contrib install; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 			| grep -v -e perl -e python -e tcl 	)"; 	apk add --no-cache --virtual .postgresql-rundeps 		$runDeps 		bash 		tzdata 		zstd 		icu-data-full 		$([ "$(apk --print-arch)" != 'ppc64le' ] && echo 'nss_wrapper') 	; 	apk del --no-network .build-deps; 	cd /; 	rm -rf 		/usr/src/postgresql 		/usr/local/share/doc 		/usr/local/share/man 	; 		postgres --version # buildkit
# Wed, 16 Dec 2026 00:59:50 GMT
RUN set -eux; 	cp -v /usr/local/share/postgresql/postgresql.conf.sample /usr/local/share/postgresql/postgresql.conf.sample.orig; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/local/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/local/share/postgresql/postgresql.conf.sample # buildkit
# Wed, 16 Dec 2026 00:59:50 GMT
ENV PGDATA=/var/lib/postgresql/data
# Wed, 16 Dec 2026 00:59:50 GMT
RUN install --verbose --directory --owner postgres --group postgres --mode 1777 "$PGDATA" # buildkit
# Wed, 16 Dec 2026 00:59:50 GMT
VOLUME [/var/lib/postgresql/data]
# Wed, 16 Dec 2026 00:59:50 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 00:59:51 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Wed, 16 Dec 2026 00:59:51 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 00:59:51 GMT
STOPSIGNAL SIGINT
# Wed, 16 Dec 2026 00:59:51 GMT
EXPOSE map[5432/tcp:{}]
# Wed, 16 Dec 2026 00:59:51 GMT
CMD ["postgres"]
```

-	Layers:
	-	`sha256:b90627b8f4292fd3cb63f0f27f0b11c37f04ba88ef3b78d4948ea0ace18c85e9`  
		Last Modified: Thu, 05 Nov 2026 18:00:38 GMT  
		Size: 4.2 MB (4190595 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4a7a7aa80ce6988a7228e48db4de89ed276f485d4094b9e3df84ae5a7fc2072a`  
		Last Modified: Wed, 16 Dec 2026 01:00:12 GMT  
		Size: 995.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eaa68e5e8d11638a5158d7aed2e0d73badaa7ea0361957218804e8550cce35bf`  
		Last Modified: Wed, 16 Dec 2026 01:00:12 GMT  
		Size: 852.8 KB (852814 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:11b2235ebbc1328e3ae0237e0289141da7455bf50b5b4ae6997c7060f55838cd`  
		Last Modified: Wed, 16 Dec 2026 01:00:12 GMT  
		Size: 173.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:67a47681f715add1272d475b1fef2ef9a1b9e4f84f0d631531794c548ae88ccf`  
		Last Modified: Wed, 16 Dec 2026 01:00:12 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:792fc10a284e0d42f1eb0c12c0be92ab33fd03528f00a53c720e455614881301`  
		Last Modified: Wed, 16 Dec 2026 01:00:16 GMT  
		Size: 113.7 MB (113658654 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b21a50a82762a4de66583bebc01e163c91836d5881f0b47a7ed72c1aaff5457d`  
		Last Modified: Wed, 16 Dec 2026 01:00:13 GMT  
		Size: 9.5 KB (9490 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f6d27873eaa531c5aee351ba9f4db8e578a13793e850b39e998ba79dba5a6bab`  
		Last Modified: Wed, 16 Dec 2026 01:00:13 GMT  
		Size: 168.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0a21d50752dfcd4c98d314ce14592abb17c156c8d9f92f2ad4a7f394c5d36158`  
		Last Modified: Wed, 16 Dec 2026 01:00:13 GMT  
		Size: 6.2 KB (6171 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:86efbfe1676cbaff2d1c298d84786e5f1591668e0c752aa9b866701a5f6f4bf4`  
		Last Modified: Wed, 16 Dec 2026 01:00:15 GMT  
		Size: 187.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:15-alpine3.24` - unknown; unknown

```console
$ docker pull postgres@sha256:b4cecde63e73bbc09f31c00bbd8eb66d60d3884ca51a0863b2e225ebe3a07d39
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **659.0 KB (659010 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e80be701b5f4d7179a712924c26a1485810de3d6388b2a660dfc0389c2fdc1eb`

```dockerfile
```

-	Layers:
	-	`sha256:3176ca7847ce516b13527ba147ea31fa6799b4e86e2af531f6b5767b4f0b37ce`  
		Last Modified: Wed, 16 Dec 2026 01:00:12 GMT  
		Size: 617.1 KB (617082 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:762927b2210659952be274cfd841d78813ef1542b1e445af2e1684a05b6d6a4a`  
		Last Modified: Wed, 16 Dec 2026 01:00:11 GMT  
		Size: 41.9 KB (41928 bytes)  
		MIME: application/vnd.in-toto+json

### `postgres:15-alpine3.24` - linux; 386

```console
$ docker pull postgres@sha256:37206f97c11b97215a8d3eba8cf5f942b66ff740e19d4bd2b9d7b211a73e8515
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **127.2 MB (127249993 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cf5b6fbdb0cd57bd4ada8dcf71c9e7d3392020526dc07d6c37a520fb6f08858d`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["postgres"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:36 GMT
ADD alpine-minirootfs-3.24.4-x86.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:36 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 01:04:34 GMT
RUN set -eux; 	addgroup -g 70 -S postgres; 	adduser -u 70 -S -D -G postgres -H -h /var/lib/postgresql -s /bin/sh postgres; 		install --verbose --directory --owner postgres --group postgres --mode 1777 /var/lib/postgresql; 		install --verbose --directory --owner postgres --group postgres --mode 3777 /run/postgresql # buildkit
# Wed, 16 Dec 2026 01:04:38 GMT
ENV GOSU_VERSION=1.20
# Wed, 16 Dec 2026 01:04:38 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 16 Dec 2026 01:04:38 GMT
RUN set -eux; ln -svf gosu /usr/local/bin/su-exec; su-exec nobody true # backwards compatibility (removed in PostgreSQL 17+) # buildkit
# Wed, 16 Dec 2026 01:04:38 GMT
ENV LANG=en_US.utf8
# Wed, 16 Dec 2026 01:04:38 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 01:04:38 GMT
ENV PG_MAJOR=15
# Wed, 16 Dec 2026 01:04:38 GMT
ENV PG_VERSION=15.20
# Wed, 16 Dec 2026 01:04:38 GMT
ENV PG_SHA256=30e65cbbb771a39b553ed2df7e65622e65647aed55dbc19bd0fe853ff0a08442
# Wed, 16 Dec 2026 01:04:38 GMT
ENV DOCKER_PG_LLVM_DEPS=llvm22-dev 		clang22
# Wed, 16 Dec 2026 01:07:03 GMT
RUN set -eux; 		wget -O postgresql.tar.bz2 "https://ftp.postgresql.org/pub/source/v$PG_VERSION/postgresql-$PG_VERSION.tar.bz2"; 	echo "$PG_SHA256 *postgresql.tar.bz2" | sha256sum -c -; 	mkdir -p /usr/src/postgresql; 	tar 		--extract 		--file postgresql.tar.bz2 		--directory /usr/src/postgresql 		--strip-components 1 	; 	rm postgresql.tar.bz2; 		apk add --no-cache --virtual .build-deps 		$DOCKER_PG_LLVM_DEPS 		bison 		coreutils 		dpkg-dev dpkg 		flex 		g++ 		gcc 		krb5-dev 		libc-dev 		libedit-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		openldap-dev 		openssl-dev 		perl-dev 		perl-ipc-run 		perl-utils 		python3-dev 		tcl-dev 		util-linux-dev 		zlib-dev 		icu-dev 		lz4-dev 		zstd-dev 	; 		cd /usr/src/postgresql; 	awk '$1 == "#define" && $2 == "DEFAULT_PGSOCKET_DIR" && $3 == "\"/tmp\"" { $3 = "\"/run/postgresql\""; print; next } { print }' src/include/pg_config_manual.h > src/include/pg_config_manual.h.new; 	grep '/run/postgresql' src/include/pg_config_manual.h.new; 	mv src/include/pg_config_manual.h.new src/include/pg_config_manual.h; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 		export LLVM_CONFIG="/usr/lib/llvm22/bin/llvm-config"; 	export CLANG=clang-22; 		./configure 		--enable-option-checking=fatal 		--build="$gnuArch" 		--enable-integer-datetimes 		--enable-thread-safety 		--enable-tap-tests 		--disable-rpath 		--with-uuid=e2fs 		--with-gnu-ld 		--with-pgport=5432 		--with-system-tzdata=/usr/share/zoneinfo 		--prefix=/usr/local 		--with-includes=/usr/local/include 		--with-libraries=/usr/local/lib 		--with-gssapi 		--with-icu 		--with-ldap 		--with-libxml 		--with-libxslt 		--with-llvm 		--with-lz4 		--with-openssl 		--with-perl 		--with-python 		--with-tcl 		--with-zstd 	; 	make -j "$(nproc)" world-bin; 	make install-world-bin; 	make -C contrib install; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 			| grep -v -e perl -e python -e tcl 	)"; 	apk add --no-cache --virtual .postgresql-rundeps 		$runDeps 		bash 		tzdata 		zstd 		icu-data-full 		$([ "$(apk --print-arch)" != 'ppc64le' ] && echo 'nss_wrapper') 	; 	apk del --no-network .build-deps; 	cd /; 	rm -rf 		/usr/src/postgresql 		/usr/local/share/doc 		/usr/local/share/man 	; 		postgres --version # buildkit
# Wed, 16 Dec 2026 01:07:03 GMT
RUN set -eux; 	cp -v /usr/local/share/postgresql/postgresql.conf.sample /usr/local/share/postgresql/postgresql.conf.sample.orig; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/local/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/local/share/postgresql/postgresql.conf.sample # buildkit
# Wed, 16 Dec 2026 01:07:03 GMT
ENV PGDATA=/var/lib/postgresql/data
# Wed, 16 Dec 2026 01:07:03 GMT
RUN install --verbose --directory --owner postgres --group postgres --mode 1777 "$PGDATA" # buildkit
# Wed, 16 Dec 2026 01:07:03 GMT
VOLUME [/var/lib/postgresql/data]
# Wed, 16 Dec 2026 01:07:03 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 01:07:03 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Wed, 16 Dec 2026 01:07:03 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 01:07:03 GMT
STOPSIGNAL SIGINT
# Wed, 16 Dec 2026 01:07:03 GMT
EXPOSE map[5432/tcp:{}]
# Wed, 16 Dec 2026 01:07:03 GMT
CMD ["postgres"]
```

-	Layers:
	-	`sha256:06411751d8457a2918efa7465118355ef368f933fb66e52d872db258f1e92e7e`  
		Last Modified: Thu, 05 Nov 2026 18:00:44 GMT  
		Size: 3.7 MB (3680361 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d930140db2a7329500b6e7d991fa91a8c8faf47af8df3540a563f4ce752e5dfc`  
		Last Modified: Wed, 16 Dec 2026 01:07:19 GMT  
		Size: 996.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c15bffad4a52cacfecdf1e1cb09673ad1ae8a730349d416019ba69f30b921d6a`  
		Last Modified: Wed, 16 Dec 2026 01:07:19 GMT  
		Size: 869.8 KB (869813 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e8e0373ca24c812499c8af3801490d515852650283ef43b8760cd3ebb0982945`  
		Last Modified: Wed, 16 Dec 2026 01:07:19 GMT  
		Size: 172.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fab365224e9173772f77dc8c32d346a2d61cd9b02c54a3b07dff14d28cbb7522`  
		Last Modified: Wed, 16 Dec 2026 01:07:19 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:33af019511b1078532c8b17cc8a0acb993f20821f4b6b6bafc79ee3dc2b7e82f`  
		Last Modified: Wed, 16 Dec 2026 01:07:23 GMT  
		Size: 122.7 MB (122682516 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dda9131c89f176772be06d15e44b746d042a7eeeefce2c77ef8f42ed34fa030d`  
		Last Modified: Wed, 16 Dec 2026 01:07:20 GMT  
		Size: 9.5 KB (9489 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3a7406befb466a48f6ee638f371c3788c406c995ebeaab5e2d07a70060076528`  
		Last Modified: Wed, 16 Dec 2026 01:07:21 GMT  
		Size: 171.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d355cee627d451a1a09f656c4dc2fe7fb0267ef5f02c32658dde26eca0a63e84`  
		Last Modified: Wed, 16 Dec 2026 01:07:21 GMT  
		Size: 6.2 KB (6175 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b28f61d442de60efd88cf979d257bfe8520988182bc01c8713697d677f6b5d58`  
		Last Modified: Wed, 16 Dec 2026 01:07:22 GMT  
		Size: 184.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:15-alpine3.24` - unknown; unknown

```console
$ docker pull postgres@sha256:388536af54e8cce33c64be5d143ad298289a7993cbde64c0860f5474cfd83ce0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **659.2 KB (659193 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:476d807884806c2a8aa94ecca6ed8ab98210771195fbd39b17bd6853e22fe6ad`

```dockerfile
```

-	Layers:
	-	`sha256:3d2ed5b63a39650b36ef8b872f5491d1a1cd36248a72fab135e7e035f3077896`  
		Last Modified: Wed, 16 Dec 2026 01:07:19 GMT  
		Size: 617.5 KB (617485 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:00b4257c04098d217a227bbe33b83ccc874382582dbc179ba07392b9e6898412`  
		Last Modified: Wed, 16 Dec 2026 01:07:19 GMT  
		Size: 41.7 KB (41708 bytes)  
		MIME: application/vnd.in-toto+json

### `postgres:15-alpine3.24` - linux; ppc64le

```console
$ docker pull postgres@sha256:aa6f4842a9a4600e9b663115437d2fd10ff03032a604fc11bd9c848a38bff1b4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **122.8 MB (122825927 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f2d614a066780e96f86d774464af56a448dbb8839e6bcba2a79e56b06a053b61`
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
ENV PG_MAJOR=15
# Wed, 16 Dec 2026 01:16:43 GMT
ENV PG_VERSION=15.20
# Wed, 16 Dec 2026 01:16:43 GMT
ENV PG_SHA256=30e65cbbb771a39b553ed2df7e65622e65647aed55dbc19bd0fe853ff0a08442
# Wed, 16 Dec 2026 01:16:43 GMT
ENV DOCKER_PG_LLVM_DEPS=llvm22-dev 		clang22
# Wed, 16 Dec 2026 01:24:52 GMT
RUN set -eux; 		wget -O postgresql.tar.bz2 "https://ftp.postgresql.org/pub/source/v$PG_VERSION/postgresql-$PG_VERSION.tar.bz2"; 	echo "$PG_SHA256 *postgresql.tar.bz2" | sha256sum -c -; 	mkdir -p /usr/src/postgresql; 	tar 		--extract 		--file postgresql.tar.bz2 		--directory /usr/src/postgresql 		--strip-components 1 	; 	rm postgresql.tar.bz2; 		apk add --no-cache --virtual .build-deps 		$DOCKER_PG_LLVM_DEPS 		bison 		coreutils 		dpkg-dev dpkg 		flex 		g++ 		gcc 		krb5-dev 		libc-dev 		libedit-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		openldap-dev 		openssl-dev 		perl-dev 		perl-ipc-run 		perl-utils 		python3-dev 		tcl-dev 		util-linux-dev 		zlib-dev 		icu-dev 		lz4-dev 		zstd-dev 	; 		cd /usr/src/postgresql; 	awk '$1 == "#define" && $2 == "DEFAULT_PGSOCKET_DIR" && $3 == "\"/tmp\"" { $3 = "\"/run/postgresql\""; print; next } { print }' src/include/pg_config_manual.h > src/include/pg_config_manual.h.new; 	grep '/run/postgresql' src/include/pg_config_manual.h.new; 	mv src/include/pg_config_manual.h.new src/include/pg_config_manual.h; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 		export LLVM_CONFIG="/usr/lib/llvm22/bin/llvm-config"; 	export CLANG=clang-22; 		./configure 		--enable-option-checking=fatal 		--build="$gnuArch" 		--enable-integer-datetimes 		--enable-thread-safety 		--enable-tap-tests 		--disable-rpath 		--with-uuid=e2fs 		--with-gnu-ld 		--with-pgport=5432 		--with-system-tzdata=/usr/share/zoneinfo 		--prefix=/usr/local 		--with-includes=/usr/local/include 		--with-libraries=/usr/local/lib 		--with-gssapi 		--with-icu 		--with-ldap 		--with-libxml 		--with-libxslt 		--with-llvm 		--with-lz4 		--with-openssl 		--with-perl 		--with-python 		--with-tcl 		--with-zstd 	; 	make -j "$(nproc)" world-bin; 	make install-world-bin; 	make -C contrib install; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 			| grep -v -e perl -e python -e tcl 	)"; 	apk add --no-cache --virtual .postgresql-rundeps 		$runDeps 		bash 		tzdata 		zstd 		icu-data-full 		$([ "$(apk --print-arch)" != 'ppc64le' ] && echo 'nss_wrapper') 	; 	apk del --no-network .build-deps; 	cd /; 	rm -rf 		/usr/src/postgresql 		/usr/local/share/doc 		/usr/local/share/man 	; 		postgres --version # buildkit
# Wed, 16 Dec 2026 01:24:53 GMT
RUN set -eux; 	cp -v /usr/local/share/postgresql/postgresql.conf.sample /usr/local/share/postgresql/postgresql.conf.sample.orig; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/local/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/local/share/postgresql/postgresql.conf.sample # buildkit
# Wed, 16 Dec 2026 01:24:53 GMT
ENV PGDATA=/var/lib/postgresql/data
# Wed, 16 Dec 2026 01:24:55 GMT
RUN install --verbose --directory --owner postgres --group postgres --mode 1777 "$PGDATA" # buildkit
# Wed, 16 Dec 2026 01:24:55 GMT
VOLUME [/var/lib/postgresql/data]
# Wed, 16 Dec 2026 01:24:57 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 01:24:58 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Wed, 16 Dec 2026 01:24:58 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 01:24:58 GMT
STOPSIGNAL SIGINT
# Wed, 16 Dec 2026 01:24:58 GMT
EXPOSE map[5432/tcp:{}]
# Wed, 16 Dec 2026 01:24:58 GMT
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
	-	`sha256:e047f3805dfff1fa60c2ede655b6f4fc57fa1eb0ad5623b6fe02d01dd06f5360`  
		Last Modified: Wed, 16 Dec 2026 01:25:50 GMT  
		Size: 118.1 MB (118128701 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:de543badc44836a957ca206056888c23672e8fada9128a3785666a5c9178daa6`  
		Last Modified: Wed, 16 Dec 2026 01:25:47 GMT  
		Size: 9.5 KB (9491 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6c8818ac7754961541afd02e1c8eecc10729fbb04cd9f34114dafa6829f8a829`  
		Last Modified: Wed, 16 Dec 2026 01:25:47 GMT  
		Size: 169.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7fc19b4d374db119158794321d1e883c6074d934eb11ca46b366909713c31f85`  
		Last Modified: Wed, 16 Dec 2026 01:25:47 GMT  
		Size: 6.2 KB (6177 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fa607f5256d97106de48885a39bd72263708d99ff38298a6af6e2a350df2a1b3`  
		Last Modified: Wed, 16 Dec 2026 01:25:48 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:15-alpine3.24` - unknown; unknown

```console
$ docker pull postgres@sha256:bcf1c20da5699b301eebc30d59794b19e0ad9e1456414c5b8837fccb1024fa9f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **657.1 KB (657079 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a5eacebfbbb7f0d68fb2c49901e0a34b1af45b6320d2f7e4611aaad82829f142`

```dockerfile
```

-	Layers:
	-	`sha256:42af79fa0a6bf576072f8a56749dfd41ff7dec4a362f858eef728fe38ae87b0b`  
		Last Modified: Wed, 16 Dec 2026 01:25:47 GMT  
		Size: 615.3 KB (615289 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:df109b5c991d4888ea7c26b0cc3a56b1f8110f2f85c0786d74f8492f809bc416`  
		Last Modified: Wed, 16 Dec 2026 01:25:46 GMT  
		Size: 41.8 KB (41790 bytes)  
		MIME: application/vnd.in-toto+json

### `postgres:15-alpine3.24` - linux; riscv64

```console
$ docker pull postgres@sha256:c49a453677fa4d535447790012fa2fa2b527dbf8e97c6fda0089d3d9a4824a08
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **122.5 MB (122451318 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d4b858d59bbd33ea44e154928354a8fbc7c1a083a98cb7f7cc5b5efe9ca510c4`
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
ENV PG_MAJOR=15
# Sun, 20 Dec 2026 15:26:26 GMT
ENV PG_VERSION=15.20
# Sun, 20 Dec 2026 15:26:26 GMT
ENV PG_SHA256=30e65cbbb771a39b553ed2df7e65622e65647aed55dbc19bd0fe853ff0a08442
# Sun, 20 Dec 2026 15:26:26 GMT
ENV DOCKER_PG_LLVM_DEPS=llvm22-dev 		clang22
# Sun, 20 Dec 2026 16:45:34 GMT
RUN set -eux; 		wget -O postgresql.tar.bz2 "https://ftp.postgresql.org/pub/source/v$PG_VERSION/postgresql-$PG_VERSION.tar.bz2"; 	echo "$PG_SHA256 *postgresql.tar.bz2" | sha256sum -c -; 	mkdir -p /usr/src/postgresql; 	tar 		--extract 		--file postgresql.tar.bz2 		--directory /usr/src/postgresql 		--strip-components 1 	; 	rm postgresql.tar.bz2; 		apk add --no-cache --virtual .build-deps 		$DOCKER_PG_LLVM_DEPS 		bison 		coreutils 		dpkg-dev dpkg 		flex 		g++ 		gcc 		krb5-dev 		libc-dev 		libedit-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		openldap-dev 		openssl-dev 		perl-dev 		perl-ipc-run 		perl-utils 		python3-dev 		tcl-dev 		util-linux-dev 		zlib-dev 		icu-dev 		lz4-dev 		zstd-dev 	; 		cd /usr/src/postgresql; 	awk '$1 == "#define" && $2 == "DEFAULT_PGSOCKET_DIR" && $3 == "\"/tmp\"" { $3 = "\"/run/postgresql\""; print; next } { print }' src/include/pg_config_manual.h > src/include/pg_config_manual.h.new; 	grep '/run/postgresql' src/include/pg_config_manual.h.new; 	mv src/include/pg_config_manual.h.new src/include/pg_config_manual.h; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 		export LLVM_CONFIG="/usr/lib/llvm22/bin/llvm-config"; 	export CLANG=clang-22; 		./configure 		--enable-option-checking=fatal 		--build="$gnuArch" 		--enable-integer-datetimes 		--enable-thread-safety 		--enable-tap-tests 		--disable-rpath 		--with-uuid=e2fs 		--with-gnu-ld 		--with-pgport=5432 		--with-system-tzdata=/usr/share/zoneinfo 		--prefix=/usr/local 		--with-includes=/usr/local/include 		--with-libraries=/usr/local/lib 		--with-gssapi 		--with-icu 		--with-ldap 		--with-libxml 		--with-libxslt 		--with-llvm 		--with-lz4 		--with-openssl 		--with-perl 		--with-python 		--with-tcl 		--with-zstd 	; 	make -j "$(nproc)" world-bin; 	make install-world-bin; 	make -C contrib install; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 			| grep -v -e perl -e python -e tcl 	)"; 	apk add --no-cache --virtual .postgresql-rundeps 		$runDeps 		bash 		tzdata 		zstd 		icu-data-full 		$([ "$(apk --print-arch)" != 'ppc64le' ] && echo 'nss_wrapper') 	; 	apk del --no-network .build-deps; 	cd /; 	rm -rf 		/usr/src/postgresql 		/usr/local/share/doc 		/usr/local/share/man 	; 		postgres --version # buildkit
# Sun, 20 Dec 2026 16:45:35 GMT
RUN set -eux; 	cp -v /usr/local/share/postgresql/postgresql.conf.sample /usr/local/share/postgresql/postgresql.conf.sample.orig; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/local/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/local/share/postgresql/postgresql.conf.sample # buildkit
# Sun, 20 Dec 2026 16:45:35 GMT
ENV PGDATA=/var/lib/postgresql/data
# Sun, 20 Dec 2026 16:45:35 GMT
RUN install --verbose --directory --owner postgres --group postgres --mode 1777 "$PGDATA" # buildkit
# Sun, 20 Dec 2026 16:45:35 GMT
VOLUME [/var/lib/postgresql/data]
# Sun, 20 Dec 2026 16:45:35 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Sun, 20 Dec 2026 16:45:36 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Sun, 20 Dec 2026 16:45:36 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sun, 20 Dec 2026 16:45:36 GMT
STOPSIGNAL SIGINT
# Sun, 20 Dec 2026 16:45:36 GMT
EXPOSE map[5432/tcp:{}]
# Sun, 20 Dec 2026 16:45:36 GMT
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
	-	`sha256:f662188fd31a10c1c1274b457ed3d4ad4f5b86079bce8be07acf6f048fd38c5b`  
		Last Modified: Sun, 20 Dec 2026 16:49:04 GMT  
		Size: 118.0 MB (118007882 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98081fb604ea34e731db63b09f597339fd30ab2d424c2487d734132ed3201fc1`  
		Last Modified: Sun, 20 Dec 2026 16:48:47 GMT  
		Size: 9.5 KB (9494 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:969c7398e7a756b68cea73fe47794d880294704e06382117543587ab20edceee`  
		Last Modified: Sun, 20 Dec 2026 16:48:48 GMT  
		Size: 171.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:183c7d29d3e96968db2aaefc773e1e60645be8e6a3d3cf03c2f1dedeb9abd0ef`  
		Last Modified: Sun, 20 Dec 2026 16:48:48 GMT  
		Size: 6.2 KB (6179 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:470888a9cc5df6a34347b9d3ec5da25aeaed53417ebf51537c95ff38258d6306`  
		Last Modified: Sun, 20 Dec 2026 16:48:48 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:15-alpine3.24` - unknown; unknown

```console
$ docker pull postgres@sha256:f7bdf8ed8add51d79d499de23d3296a37edae864cb8671b0f86b4cb64a1accbc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **658.9 KB (658857 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a1fb0a21df6951c17984631a9018ac547da5c60976e52193886b71d2415b5ce2`

```dockerfile
```

-	Layers:
	-	`sha256:8056b0ef9ffc55729ad02046337103c35237a1e1ef804c35c9216ab930b01108`  
		Last Modified: Sun, 20 Dec 2026 16:48:47 GMT  
		Size: 617.1 KB (617067 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:80f9c0d3a1201d71652ac225a74a3e0c4d7d7e8dd55bf878c4c046ffe0e0e12e`  
		Last Modified: Sun, 20 Dec 2026 16:48:47 GMT  
		Size: 41.8 KB (41790 bytes)  
		MIME: application/vnd.in-toto+json

### `postgres:15-alpine3.24` - linux; s390x

```console
$ docker pull postgres@sha256:2132833669409c266be71dde4c5d083313872e8955387692dee14a6448a404b2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **126.7 MB (126728132 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:be9b317b78e94724a27cfd063c2a349876354d0d68fc1ff454cd3c68f3d39951`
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
ENV PG_MAJOR=15
# Wed, 16 Dec 2026 01:43:16 GMT
ENV PG_VERSION=15.20
# Wed, 16 Dec 2026 01:43:16 GMT
ENV PG_SHA256=30e65cbbb771a39b553ed2df7e65622e65647aed55dbc19bd0fe853ff0a08442
# Wed, 16 Dec 2026 01:43:16 GMT
ENV DOCKER_PG_LLVM_DEPS=llvm22-dev 		clang22
# Wed, 16 Dec 2026 01:56:15 GMT
RUN set -eux; 		wget -O postgresql.tar.bz2 "https://ftp.postgresql.org/pub/source/v$PG_VERSION/postgresql-$PG_VERSION.tar.bz2"; 	echo "$PG_SHA256 *postgresql.tar.bz2" | sha256sum -c -; 	mkdir -p /usr/src/postgresql; 	tar 		--extract 		--file postgresql.tar.bz2 		--directory /usr/src/postgresql 		--strip-components 1 	; 	rm postgresql.tar.bz2; 		apk add --no-cache --virtual .build-deps 		$DOCKER_PG_LLVM_DEPS 		bison 		coreutils 		dpkg-dev dpkg 		flex 		g++ 		gcc 		krb5-dev 		libc-dev 		libedit-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		openldap-dev 		openssl-dev 		perl-dev 		perl-ipc-run 		perl-utils 		python3-dev 		tcl-dev 		util-linux-dev 		zlib-dev 		icu-dev 		lz4-dev 		zstd-dev 	; 		cd /usr/src/postgresql; 	awk '$1 == "#define" && $2 == "DEFAULT_PGSOCKET_DIR" && $3 == "\"/tmp\"" { $3 = "\"/run/postgresql\""; print; next } { print }' src/include/pg_config_manual.h > src/include/pg_config_manual.h.new; 	grep '/run/postgresql' src/include/pg_config_manual.h.new; 	mv src/include/pg_config_manual.h.new src/include/pg_config_manual.h; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 		export LLVM_CONFIG="/usr/lib/llvm22/bin/llvm-config"; 	export CLANG=clang-22; 		./configure 		--enable-option-checking=fatal 		--build="$gnuArch" 		--enable-integer-datetimes 		--enable-thread-safety 		--enable-tap-tests 		--disable-rpath 		--with-uuid=e2fs 		--with-gnu-ld 		--with-pgport=5432 		--with-system-tzdata=/usr/share/zoneinfo 		--prefix=/usr/local 		--with-includes=/usr/local/include 		--with-libraries=/usr/local/lib 		--with-gssapi 		--with-icu 		--with-ldap 		--with-libxml 		--with-libxslt 		--with-llvm 		--with-lz4 		--with-openssl 		--with-perl 		--with-python 		--with-tcl 		--with-zstd 	; 	make -j "$(nproc)" world-bin; 	make install-world-bin; 	make -C contrib install; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 			| grep -v -e perl -e python -e tcl 	)"; 	apk add --no-cache --virtual .postgresql-rundeps 		$runDeps 		bash 		tzdata 		zstd 		icu-data-full 		$([ "$(apk --print-arch)" != 'ppc64le' ] && echo 'nss_wrapper') 	; 	apk del --no-network .build-deps; 	cd /; 	rm -rf 		/usr/src/postgresql 		/usr/local/share/doc 		/usr/local/share/man 	; 		postgres --version # buildkit
# Wed, 16 Dec 2026 01:56:16 GMT
RUN set -eux; 	cp -v /usr/local/share/postgresql/postgresql.conf.sample /usr/local/share/postgresql/postgresql.conf.sample.orig; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/local/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/local/share/postgresql/postgresql.conf.sample # buildkit
# Wed, 16 Dec 2026 01:56:16 GMT
ENV PGDATA=/var/lib/postgresql/data
# Wed, 16 Dec 2026 01:56:18 GMT
RUN install --verbose --directory --owner postgres --group postgres --mode 1777 "$PGDATA" # buildkit
# Wed, 16 Dec 2026 01:56:18 GMT
VOLUME [/var/lib/postgresql/data]
# Wed, 16 Dec 2026 01:56:20 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 01:56:22 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Wed, 16 Dec 2026 01:56:22 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 01:56:22 GMT
STOPSIGNAL SIGINT
# Wed, 16 Dec 2026 01:56:22 GMT
EXPOSE map[5432/tcp:{}]
# Wed, 16 Dec 2026 01:56:22 GMT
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
	-	`sha256:317ad158e6a53832b5130736ee061fe0483286560d9c7891fb3773effcc57c7f`  
		Last Modified: Wed, 16 Dec 2026 01:57:25 GMT  
		Size: 122.1 MB (122114801 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b60dfe707fd89ed14206ea644bac04f089b1b8c5e39370d1f813e2ccaad79ff3`  
		Last Modified: Wed, 16 Dec 2026 01:57:18 GMT  
		Size: 9.5 KB (9491 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:180ee4a404fb1fd4b31cbb9661f3a6937024d5d0b2f31b4d844edbb634487968`  
		Last Modified: Wed, 16 Dec 2026 01:57:19 GMT  
		Size: 169.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:58c6a43fd3967cb0f5bb3de4335ec375b7ad1f6bdfce65a2dd58ffe4908115ca`  
		Last Modified: Wed, 16 Dec 2026 01:57:19 GMT  
		Size: 6.2 KB (6175 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:230d29087b5b8f90441a299511252150eefba157462090a721873c85a078fff9`  
		Last Modified: Wed, 16 Dec 2026 01:57:21 GMT  
		Size: 184.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:15-alpine3.24` - unknown; unknown

```console
$ docker pull postgres@sha256:97bef4f745379a39c6eda0b02b8551fa4b9dd41b180b9ae7f636fcdef5ecec2f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **658.7 KB (658701 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7a1e455683b82c48c96bd2ee005570eeaa1044b3eb0707a72c0774b5c8ba1e6e`

```dockerfile
```

-	Layers:
	-	`sha256:005ad91816c75851dd6567c4d5fc80fd6cd6613a34ab22176fd1fb7e52c2d18e`  
		Last Modified: Wed, 16 Dec 2026 01:57:19 GMT  
		Size: 616.9 KB (616949 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:26fedaec41c857ee716e9eec68e7cc163c3ed6df4332051338d206b8f916ac85`  
		Last Modified: Wed, 16 Dec 2026 01:57:18 GMT  
		Size: 41.8 KB (41752 bytes)  
		MIME: application/vnd.in-toto+json
