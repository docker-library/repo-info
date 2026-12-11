## `postgres:15-alpine3.24`

```console
$ docker pull postgres@sha256:b47f89df623f210d4984b1a96daba75ef504f14f5f1944eaf027acef6eb0ee19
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
$ docker pull postgres@sha256:a9f87880060637f810ddd6ed170d87f77b39770fb5f7ce77a74cb2d84c4640f9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **120.7 MB (120667592 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1ba450bb1e0a3aa7947299b4cbdd37ad77a957adafc587f1c10006e19d5a273f`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["postgres"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:28 GMT
ADD alpine-minirootfs-3.24.4-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:28 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 01:20:13 GMT
RUN set -eux; 	addgroup -g 70 -S postgres; 	adduser -u 70 -S -D -G postgres -H -h /var/lib/postgresql -s /bin/sh postgres; 		install --verbose --directory --owner postgres --group postgres --mode 1777 /var/lib/postgresql; 		install --verbose --directory --owner postgres --group postgres --mode 3777 /run/postgresql # buildkit
# Tue, 08 Dec 2026 01:20:15 GMT
ENV GOSU_VERSION=1.20
# Tue, 08 Dec 2026 01:20:15 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 01:20:15 GMT
RUN set -eux; ln -svf gosu /usr/local/bin/su-exec; su-exec nobody true # backwards compatibility (removed in PostgreSQL 17+) # buildkit
# Tue, 08 Dec 2026 01:20:15 GMT
ENV LANG=en_US.utf8
# Tue, 08 Dec 2026 01:20:15 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Tue, 08 Dec 2026 01:20:15 GMT
ENV PG_MAJOR=15
# Tue, 08 Dec 2026 01:20:15 GMT
ENV PG_VERSION=15.20
# Tue, 08 Dec 2026 01:20:15 GMT
ENV PG_SHA256=30e65cbbb771a39b553ed2df7e65622e65647aed55dbc19bd0fe853ff0a08442
# Tue, 08 Dec 2026 01:20:15 GMT
ENV DOCKER_PG_LLVM_DEPS=llvm22-dev 		clang22
# Tue, 08 Dec 2026 01:22:35 GMT
RUN set -eux; 		wget -O postgresql.tar.bz2 "https://ftp.postgresql.org/pub/source/v$PG_VERSION/postgresql-$PG_VERSION.tar.bz2"; 	echo "$PG_SHA256 *postgresql.tar.bz2" | sha256sum -c -; 	mkdir -p /usr/src/postgresql; 	tar 		--extract 		--file postgresql.tar.bz2 		--directory /usr/src/postgresql 		--strip-components 1 	; 	rm postgresql.tar.bz2; 		apk add --no-cache --virtual .build-deps 		$DOCKER_PG_LLVM_DEPS 		bison 		coreutils 		dpkg-dev dpkg 		flex 		g++ 		gcc 		krb5-dev 		libc-dev 		libedit-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		openldap-dev 		openssl-dev 		perl-dev 		perl-ipc-run 		perl-utils 		python3-dev 		tcl-dev 		util-linux-dev 		zlib-dev 		icu-dev 		lz4-dev 		zstd-dev 	; 		cd /usr/src/postgresql; 	awk '$1 == "#define" && $2 == "DEFAULT_PGSOCKET_DIR" && $3 == "\"/tmp\"" { $3 = "\"/run/postgresql\""; print; next } { print }' src/include/pg_config_manual.h > src/include/pg_config_manual.h.new; 	grep '/run/postgresql' src/include/pg_config_manual.h.new; 	mv src/include/pg_config_manual.h.new src/include/pg_config_manual.h; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 		export LLVM_CONFIG="/usr/lib/llvm22/bin/llvm-config"; 	export CLANG=clang-22; 		./configure 		--enable-option-checking=fatal 		--build="$gnuArch" 		--enable-integer-datetimes 		--enable-thread-safety 		--enable-tap-tests 		--disable-rpath 		--with-uuid=e2fs 		--with-gnu-ld 		--with-pgport=5432 		--with-system-tzdata=/usr/share/zoneinfo 		--prefix=/usr/local 		--with-includes=/usr/local/include 		--with-libraries=/usr/local/lib 		--with-gssapi 		--with-icu 		--with-ldap 		--with-libxml 		--with-libxslt 		--with-llvm 		--with-lz4 		--with-openssl 		--with-perl 		--with-python 		--with-tcl 		--with-zstd 	; 	make -j "$(nproc)" world-bin; 	make install-world-bin; 	make -C contrib install; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 			| grep -v -e perl -e python -e tcl 	)"; 	apk add --no-cache --virtual .postgresql-rundeps 		$runDeps 		bash 		tzdata 		zstd 		icu-data-full 		$([ "$(apk --print-arch)" != 'ppc64le' ] && echo 'nss_wrapper') 	; 	apk del --no-network .build-deps; 	cd /; 	rm -rf 		/usr/src/postgresql 		/usr/local/share/doc 		/usr/local/share/man 	; 		postgres --version # buildkit
# Tue, 08 Dec 2026 01:22:35 GMT
RUN set -eux; 	cp -v /usr/local/share/postgresql/postgresql.conf.sample /usr/local/share/postgresql/postgresql.conf.sample.orig; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/local/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/local/share/postgresql/postgresql.conf.sample # buildkit
# Tue, 08 Dec 2026 01:22:35 GMT
ENV PGDATA=/var/lib/postgresql/data
# Tue, 08 Dec 2026 01:22:35 GMT
RUN install --verbose --directory --owner postgres --group postgres --mode 1777 "$PGDATA" # buildkit
# Tue, 08 Dec 2026 01:22:35 GMT
VOLUME [/var/lib/postgresql/data]
# Tue, 08 Dec 2026 01:22:36 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 01:22:36 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Tue, 08 Dec 2026 01:22:36 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 01:22:36 GMT
STOPSIGNAL SIGINT
# Tue, 08 Dec 2026 01:22:36 GMT
EXPOSE map[5432/tcp:{}]
# Tue, 08 Dec 2026 01:22:36 GMT
CMD ["postgres"]
```

-	Layers:
	-	`sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17`  
		Last Modified: Thu, 05 Nov 2026 18:00:35 GMT  
		Size: 3.9 MB (3853673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:614d3bbf7748da7f07d9c03592c77e1157ec1177acb3ebc6260591a2f3461ff1`  
		Last Modified: Tue, 08 Dec 2026 01:22:53 GMT  
		Size: 995.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a7099845f0050b67d2f669944c13c12ef0443beff8e82ebbb10f74e2c99afa4b`  
		Last Modified: Tue, 08 Dec 2026 01:22:53 GMT  
		Size: 901.1 KB (901101 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7f5ec9ae9987bca0ca4d4b6ee0d230a6e066e70eb91e1343c3ec8c31983efdc2`  
		Last Modified: Tue, 08 Dec 2026 01:22:52 GMT  
		Size: 172.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7c5eebe60a830b5495cb3a6ed60d677133c02662c84dbf2c37cdec8f78eddac8`  
		Last Modified: Tue, 08 Dec 2026 01:22:53 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ecabf8b099f48705429b0344c49a3735a20e5cc0d47b7f218b8c9afb116fabed`  
		Last Modified: Tue, 08 Dec 2026 01:22:56 GMT  
		Size: 115.9 MB (115895588 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7783a7f3ba10a464ee48d4b486aaeee85886d5e1aed3f7b5360723aecee35f15`  
		Last Modified: Tue, 08 Dec 2026 01:22:54 GMT  
		Size: 9.5 KB (9489 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:25c8d37f7b2e50539f1e72268f52933d175838e5bb6a81a18b00268d7f0cdf03`  
		Last Modified: Tue, 08 Dec 2026 01:22:54 GMT  
		Size: 169.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ca778ab5e50c6994b4451d69669e0f5d8f9196fd1f604bdd2848a87a77bf1f31`  
		Last Modified: Tue, 08 Dec 2026 01:22:54 GMT  
		Size: 6.1 KB (6104 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e48e24164559f9c0a900687ce7ea3e871eb0de6553873e4692471bd7d9cf4786`  
		Last Modified: Tue, 08 Dec 2026 01:22:55 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:15-alpine3.24` - unknown; unknown

```console
$ docker pull postgres@sha256:5ffa7938754a4cfd1f546aec29c2723390d69d670401c39a1926dd26cbb4ba70
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **639.2 KB (639163 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:461e77f57718ce75a2a5e331c27bb2a7da47a3a5681fa0c9409c2b1bb9cb633f`

```dockerfile
```

-	Layers:
	-	`sha256:a00d4a8b660416b4b909456dc5a9ed5151c16ef75f2944a625e3bbab4f3cfdc2`  
		Last Modified: Tue, 08 Dec 2026 01:22:52 GMT  
		Size: 597.4 KB (597420 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0d86ed49c7feaa5d29d7fdb3024517f4bbea2bc4920a818d8c3c82fa6eeda2b6`  
		Last Modified: Tue, 08 Dec 2026 01:22:52 GMT  
		Size: 41.7 KB (41743 bytes)  
		MIME: application/vnd.in-toto+json

### `postgres:15-alpine3.24` - linux; arm variant v6

```console
$ docker pull postgres@sha256:1f829f960d459b2f79e536fd9e1d1847b09458aee6a65c0242764009b11b3755
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **116.5 MB (116513815 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:63e50794e34b5c1cce8095621d3a4857ef32fda86aea54f62d402b50f47e9d14`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["postgres"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:33 GMT
ADD alpine-minirootfs-3.24.4-armhf.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:33 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 01:34:46 GMT
RUN set -eux; 	addgroup -g 70 -S postgres; 	adduser -u 70 -S -D -G postgres -H -h /var/lib/postgresql -s /bin/sh postgres; 		install --verbose --directory --owner postgres --group postgres --mode 1777 /var/lib/postgresql; 		install --verbose --directory --owner postgres --group postgres --mode 3777 /run/postgresql # buildkit
# Tue, 08 Dec 2026 01:34:50 GMT
ENV GOSU_VERSION=1.20
# Tue, 08 Dec 2026 01:34:50 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 01:34:50 GMT
RUN set -eux; ln -svf gosu /usr/local/bin/su-exec; su-exec nobody true # backwards compatibility (removed in PostgreSQL 17+) # buildkit
# Tue, 08 Dec 2026 01:34:50 GMT
ENV LANG=en_US.utf8
# Tue, 08 Dec 2026 01:34:50 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Tue, 08 Dec 2026 01:34:50 GMT
ENV PG_MAJOR=15
# Tue, 08 Dec 2026 01:34:50 GMT
ENV PG_VERSION=15.20
# Tue, 08 Dec 2026 01:34:50 GMT
ENV PG_SHA256=30e65cbbb771a39b553ed2df7e65622e65647aed55dbc19bd0fe853ff0a08442
# Tue, 08 Dec 2026 01:34:50 GMT
ENV DOCKER_PG_LLVM_DEPS=llvm22-dev 		clang22
# Tue, 08 Dec 2026 01:37:55 GMT
RUN set -eux; 		wget -O postgresql.tar.bz2 "https://ftp.postgresql.org/pub/source/v$PG_VERSION/postgresql-$PG_VERSION.tar.bz2"; 	echo "$PG_SHA256 *postgresql.tar.bz2" | sha256sum -c -; 	mkdir -p /usr/src/postgresql; 	tar 		--extract 		--file postgresql.tar.bz2 		--directory /usr/src/postgresql 		--strip-components 1 	; 	rm postgresql.tar.bz2; 		apk add --no-cache --virtual .build-deps 		$DOCKER_PG_LLVM_DEPS 		bison 		coreutils 		dpkg-dev dpkg 		flex 		g++ 		gcc 		krb5-dev 		libc-dev 		libedit-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		openldap-dev 		openssl-dev 		perl-dev 		perl-ipc-run 		perl-utils 		python3-dev 		tcl-dev 		util-linux-dev 		zlib-dev 		icu-dev 		lz4-dev 		zstd-dev 	; 		cd /usr/src/postgresql; 	awk '$1 == "#define" && $2 == "DEFAULT_PGSOCKET_DIR" && $3 == "\"/tmp\"" { $3 = "\"/run/postgresql\""; print; next } { print }' src/include/pg_config_manual.h > src/include/pg_config_manual.h.new; 	grep '/run/postgresql' src/include/pg_config_manual.h.new; 	mv src/include/pg_config_manual.h.new src/include/pg_config_manual.h; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 		export LLVM_CONFIG="/usr/lib/llvm22/bin/llvm-config"; 	export CLANG=clang-22; 		./configure 		--enable-option-checking=fatal 		--build="$gnuArch" 		--enable-integer-datetimes 		--enable-thread-safety 		--enable-tap-tests 		--disable-rpath 		--with-uuid=e2fs 		--with-gnu-ld 		--with-pgport=5432 		--with-system-tzdata=/usr/share/zoneinfo 		--prefix=/usr/local 		--with-includes=/usr/local/include 		--with-libraries=/usr/local/lib 		--with-gssapi 		--with-icu 		--with-ldap 		--with-libxml 		--with-libxslt 		--with-llvm 		--with-lz4 		--with-openssl 		--with-perl 		--with-python 		--with-tcl 		--with-zstd 	; 	make -j "$(nproc)" world-bin; 	make install-world-bin; 	make -C contrib install; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 			| grep -v -e perl -e python -e tcl 	)"; 	apk add --no-cache --virtual .postgresql-rundeps 		$runDeps 		bash 		tzdata 		zstd 		icu-data-full 		$([ "$(apk --print-arch)" != 'ppc64le' ] && echo 'nss_wrapper') 	; 	apk del --no-network .build-deps; 	cd /; 	rm -rf 		/usr/src/postgresql 		/usr/local/share/doc 		/usr/local/share/man 	; 		postgres --version # buildkit
# Tue, 08 Dec 2026 01:37:55 GMT
RUN set -eux; 	cp -v /usr/local/share/postgresql/postgresql.conf.sample /usr/local/share/postgresql/postgresql.conf.sample.orig; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/local/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/local/share/postgresql/postgresql.conf.sample # buildkit
# Tue, 08 Dec 2026 01:37:55 GMT
ENV PGDATA=/var/lib/postgresql/data
# Tue, 08 Dec 2026 01:37:55 GMT
RUN install --verbose --directory --owner postgres --group postgres --mode 1777 "$PGDATA" # buildkit
# Tue, 08 Dec 2026 01:37:55 GMT
VOLUME [/var/lib/postgresql/data]
# Tue, 08 Dec 2026 01:37:55 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 01:37:55 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Tue, 08 Dec 2026 01:37:55 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 01:37:55 GMT
STOPSIGNAL SIGINT
# Tue, 08 Dec 2026 01:37:55 GMT
EXPOSE map[5432/tcp:{}]
# Tue, 08 Dec 2026 01:37:55 GMT
CMD ["postgres"]
```

-	Layers:
	-	`sha256:bbbd9a2247710d6d877faf0dc146019901aef9271f5acb2dfc6fd59a9f3d0916`  
		Last Modified: Thu, 05 Nov 2026 18:00:37 GMT  
		Size: 3.6 MB (3558401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8ff20f3d8e79698028258579fbc81435e4c09f1613cf3920e5324906a9b67a46`  
		Last Modified: Tue, 08 Dec 2026 01:38:07 GMT  
		Size: 997.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5dcbf7e074c0a0fb66fae0d5f40e84cddc2f094934af162e0e1e063af949c176`  
		Last Modified: Tue, 08 Dec 2026 01:38:08 GMT  
		Size: 865.4 KB (865398 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:da6e65c1db3b5d5b2fb7306496e1775a1fa0a66103c109787bcc81291c3edee3`  
		Last Modified: Tue, 08 Dec 2026 01:38:07 GMT  
		Size: 172.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:69de96ca240542c21cd62d1128fcb6d40581f117d491f33d034863e6fcdc5825`  
		Last Modified: Tue, 08 Dec 2026 01:38:08 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:35f728ef99d23aefbb67e0b3505fc99da268925fca2ac8da650a63bfc6c39119`  
		Last Modified: Tue, 08 Dec 2026 01:38:11 GMT  
		Size: 112.1 MB (112072785 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7d429996022c99a9c3f8b8f9ad0ae31ceff9e144705e2df6bc51b69c6e476d26`  
		Last Modified: Tue, 08 Dec 2026 01:38:09 GMT  
		Size: 9.5 KB (9487 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:50c500164c1686d87a3224630a0696a907ddedf29b15907f147e645510f7d016`  
		Last Modified: Tue, 08 Dec 2026 01:38:09 GMT  
		Size: 171.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b40222e0a6a3208a98a5da60c424a31306c959ee0d99680142e2302c84e0b9a6`  
		Last Modified: Tue, 08 Dec 2026 01:38:09 GMT  
		Size: 6.1 KB (6104 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8c68b10091ea1c368dda1c5d301702e9ac108420d25f616237104a062ec13165`  
		Last Modified: Tue, 08 Dec 2026 01:38:10 GMT  
		Size: 184.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:15-alpine3.24` - unknown; unknown

```console
$ docker pull postgres@sha256:886c4932e5f3d459ed01c3c7017242634115faa909ef5818c553516ad341425d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **41.7 KB (41683 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:02f1f2ecb7fc0f80186111cc2431e97f464214e9b248d1fe3de6132bd4872921`

```dockerfile
```

-	Layers:
	-	`sha256:75c9a77fa559a028ecf33d594a3170b72fd7e02baf6e99e76844c7d3430c3945`  
		Last Modified: Tue, 08 Dec 2026 01:38:07 GMT  
		Size: 41.7 KB (41683 bytes)  
		MIME: application/vnd.in-toto+json

### `postgres:15-alpine3.24` - linux; arm variant v7

```console
$ docker pull postgres@sha256:bc69bb6cce07d8d9c40867e20e052422efe9209bc731aecf3909cd2fd26e10fd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **109.8 MB (109846220 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b93f3885f58b0effaf180aeda2e7425bc3545a149cc184fcf0209557772f8ec0`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["postgres"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:33 GMT
ADD alpine-minirootfs-3.24.4-armv7.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:33 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 01:47:07 GMT
RUN set -eux; 	addgroup -g 70 -S postgres; 	adduser -u 70 -S -D -G postgres -H -h /var/lib/postgresql -s /bin/sh postgres; 		install --verbose --directory --owner postgres --group postgres --mode 1777 /var/lib/postgresql; 		install --verbose --directory --owner postgres --group postgres --mode 3777 /run/postgresql # buildkit
# Tue, 08 Dec 2026 01:47:10 GMT
ENV GOSU_VERSION=1.20
# Tue, 08 Dec 2026 01:47:10 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 01:47:10 GMT
RUN set -eux; ln -svf gosu /usr/local/bin/su-exec; su-exec nobody true # backwards compatibility (removed in PostgreSQL 17+) # buildkit
# Tue, 08 Dec 2026 01:47:10 GMT
ENV LANG=en_US.utf8
# Tue, 08 Dec 2026 01:47:10 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Tue, 08 Dec 2026 01:47:10 GMT
ENV PG_MAJOR=15
# Tue, 08 Dec 2026 01:47:10 GMT
ENV PG_VERSION=15.20
# Tue, 08 Dec 2026 01:47:10 GMT
ENV PG_SHA256=30e65cbbb771a39b553ed2df7e65622e65647aed55dbc19bd0fe853ff0a08442
# Tue, 08 Dec 2026 01:47:10 GMT
ENV DOCKER_PG_LLVM_DEPS=llvm22-dev 		clang22
# Tue, 08 Dec 2026 01:49:56 GMT
RUN set -eux; 		wget -O postgresql.tar.bz2 "https://ftp.postgresql.org/pub/source/v$PG_VERSION/postgresql-$PG_VERSION.tar.bz2"; 	echo "$PG_SHA256 *postgresql.tar.bz2" | sha256sum -c -; 	mkdir -p /usr/src/postgresql; 	tar 		--extract 		--file postgresql.tar.bz2 		--directory /usr/src/postgresql 		--strip-components 1 	; 	rm postgresql.tar.bz2; 		apk add --no-cache --virtual .build-deps 		$DOCKER_PG_LLVM_DEPS 		bison 		coreutils 		dpkg-dev dpkg 		flex 		g++ 		gcc 		krb5-dev 		libc-dev 		libedit-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		openldap-dev 		openssl-dev 		perl-dev 		perl-ipc-run 		perl-utils 		python3-dev 		tcl-dev 		util-linux-dev 		zlib-dev 		icu-dev 		lz4-dev 		zstd-dev 	; 		cd /usr/src/postgresql; 	awk '$1 == "#define" && $2 == "DEFAULT_PGSOCKET_DIR" && $3 == "\"/tmp\"" { $3 = "\"/run/postgresql\""; print; next } { print }' src/include/pg_config_manual.h > src/include/pg_config_manual.h.new; 	grep '/run/postgresql' src/include/pg_config_manual.h.new; 	mv src/include/pg_config_manual.h.new src/include/pg_config_manual.h; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 		export LLVM_CONFIG="/usr/lib/llvm22/bin/llvm-config"; 	export CLANG=clang-22; 		./configure 		--enable-option-checking=fatal 		--build="$gnuArch" 		--enable-integer-datetimes 		--enable-thread-safety 		--enable-tap-tests 		--disable-rpath 		--with-uuid=e2fs 		--with-gnu-ld 		--with-pgport=5432 		--with-system-tzdata=/usr/share/zoneinfo 		--prefix=/usr/local 		--with-includes=/usr/local/include 		--with-libraries=/usr/local/lib 		--with-gssapi 		--with-icu 		--with-ldap 		--with-libxml 		--with-libxslt 		--with-llvm 		--with-lz4 		--with-openssl 		--with-perl 		--with-python 		--with-tcl 		--with-zstd 	; 	make -j "$(nproc)" world-bin; 	make install-world-bin; 	make -C contrib install; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 			| grep -v -e perl -e python -e tcl 	)"; 	apk add --no-cache --virtual .postgresql-rundeps 		$runDeps 		bash 		tzdata 		zstd 		icu-data-full 		$([ "$(apk --print-arch)" != 'ppc64le' ] && echo 'nss_wrapper') 	; 	apk del --no-network .build-deps; 	cd /; 	rm -rf 		/usr/src/postgresql 		/usr/local/share/doc 		/usr/local/share/man 	; 		postgres --version # buildkit
# Tue, 08 Dec 2026 01:49:56 GMT
RUN set -eux; 	cp -v /usr/local/share/postgresql/postgresql.conf.sample /usr/local/share/postgresql/postgresql.conf.sample.orig; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/local/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/local/share/postgresql/postgresql.conf.sample # buildkit
# Tue, 08 Dec 2026 01:49:56 GMT
ENV PGDATA=/var/lib/postgresql/data
# Tue, 08 Dec 2026 01:49:57 GMT
RUN install --verbose --directory --owner postgres --group postgres --mode 1777 "$PGDATA" # buildkit
# Tue, 08 Dec 2026 01:49:57 GMT
VOLUME [/var/lib/postgresql/data]
# Tue, 08 Dec 2026 01:49:57 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 01:49:57 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Tue, 08 Dec 2026 01:49:57 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 01:49:57 GMT
STOPSIGNAL SIGINT
# Tue, 08 Dec 2026 01:49:57 GMT
EXPOSE map[5432/tcp:{}]
# Tue, 08 Dec 2026 01:49:57 GMT
CMD ["postgres"]
```

-	Layers:
	-	`sha256:65a28aac190acedef9641ef1fe0a534d87761f771c07944b54d40fcab2536913`  
		Last Modified: Thu, 05 Nov 2026 18:00:41 GMT  
		Size: 3.3 MB (3267733 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3eb2708d7b864c1621ae75cc22dde2ace417550ef2e8fd6f496711750bcd4524`  
		Last Modified: Tue, 08 Dec 2026 01:50:10 GMT  
		Size: 996.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ba2d006b6ed95dae77a90f2d09126fbda9bc7cb45950cae4ebe968402b6062f7`  
		Last Modified: Tue, 08 Dec 2026 01:50:10 GMT  
		Size: 865.4 KB (865412 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c1b31ae0c311179fb3ce6db18889807b57a305ef48ae008efa94cb67e41d53ab`  
		Last Modified: Tue, 08 Dec 2026 01:50:10 GMT  
		Size: 174.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d4a5b6feeb7d7752f62af490ea17c4a5d1002d7375ce830e3b500348179b7991`  
		Last Modified: Tue, 08 Dec 2026 01:50:09 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d86639a6550a34b8a87bc14edb5de40a5225773f6ed6a7b62ef4a6423854f9ff`  
		Last Modified: Tue, 08 Dec 2026 01:50:13 GMT  
		Size: 105.7 MB (105695835 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7680c1f30e0441aa27ef9c70586f9d119c5fb55452808da3636c6fddd1bf3117`  
		Last Modified: Tue, 08 Dec 2026 01:50:12 GMT  
		Size: 9.5 KB (9490 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:172049ef05b8008824057a8a7ba50411621391656f96adff83ee971283e4abe4`  
		Last Modified: Tue, 08 Dec 2026 01:50:12 GMT  
		Size: 170.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:06921098e6f8d30aad3b02ed35a47c5b909ed71dcf0a0830af9d91fbefd57ebf`  
		Last Modified: Tue, 08 Dec 2026 01:50:12 GMT  
		Size: 6.1 KB (6109 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:846fc1c62bc75dad74612e76b3897780963a7e53d7037836f864c0b0e908e5d3`  
		Last Modified: Tue, 08 Dec 2026 01:50:13 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:15-alpine3.24` - unknown; unknown

```console
$ docker pull postgres@sha256:2f0f8cc97664f482210efe049072b89956f3849a3f9e136d1a265f8bb362acc8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **638.7 KB (638689 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:84db0ee42ee6e6ab994935b87cce2cab8f054123fe18f5eeff36410ca9014752`

```dockerfile
```

-	Layers:
	-	`sha256:659e0b98994a515266f3ca059f829ef8a151932512505f060fcfd168729a2991`  
		Last Modified: Tue, 08 Dec 2026 01:50:11 GMT  
		Size: 596.8 KB (596790 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1b95ee26ae0edd30078bb354a766843cd603cb5ec4a1c36b17d20e9d30c4a8f2`  
		Last Modified: Tue, 08 Dec 2026 01:50:10 GMT  
		Size: 41.9 KB (41899 bytes)  
		MIME: application/vnd.in-toto+json

### `postgres:15-alpine3.24` - linux; arm64 variant v8

```console
$ docker pull postgres@sha256:3af7472858cf1c550d7a7e664a10e47dceb2024f816cc93fc3c74f65b4518264
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **118.7 MB (118721592 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ad687207fbf551e66734ac2f4ce7e04f5e8fe823dd8c4fff25399c278294e056`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["postgres"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:31 GMT
ADD alpine-minirootfs-3.24.4-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:31 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 01:23:28 GMT
RUN set -eux; 	addgroup -g 70 -S postgres; 	adduser -u 70 -S -D -G postgres -H -h /var/lib/postgresql -s /bin/sh postgres; 		install --verbose --directory --owner postgres --group postgres --mode 1777 /var/lib/postgresql; 		install --verbose --directory --owner postgres --group postgres --mode 3777 /run/postgresql # buildkit
# Tue, 08 Dec 2026 01:23:30 GMT
ENV GOSU_VERSION=1.20
# Tue, 08 Dec 2026 01:23:30 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 01:23:30 GMT
RUN set -eux; ln -svf gosu /usr/local/bin/su-exec; su-exec nobody true # backwards compatibility (removed in PostgreSQL 17+) # buildkit
# Tue, 08 Dec 2026 01:23:30 GMT
ENV LANG=en_US.utf8
# Tue, 08 Dec 2026 01:23:30 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Tue, 08 Dec 2026 01:23:30 GMT
ENV PG_MAJOR=15
# Tue, 08 Dec 2026 01:23:30 GMT
ENV PG_VERSION=15.20
# Tue, 08 Dec 2026 01:23:30 GMT
ENV PG_SHA256=30e65cbbb771a39b553ed2df7e65622e65647aed55dbc19bd0fe853ff0a08442
# Tue, 08 Dec 2026 01:23:30 GMT
ENV DOCKER_PG_LLVM_DEPS=llvm22-dev 		clang22
# Tue, 08 Dec 2026 01:25:46 GMT
RUN set -eux; 		wget -O postgresql.tar.bz2 "https://ftp.postgresql.org/pub/source/v$PG_VERSION/postgresql-$PG_VERSION.tar.bz2"; 	echo "$PG_SHA256 *postgresql.tar.bz2" | sha256sum -c -; 	mkdir -p /usr/src/postgresql; 	tar 		--extract 		--file postgresql.tar.bz2 		--directory /usr/src/postgresql 		--strip-components 1 	; 	rm postgresql.tar.bz2; 		apk add --no-cache --virtual .build-deps 		$DOCKER_PG_LLVM_DEPS 		bison 		coreutils 		dpkg-dev dpkg 		flex 		g++ 		gcc 		krb5-dev 		libc-dev 		libedit-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		openldap-dev 		openssl-dev 		perl-dev 		perl-ipc-run 		perl-utils 		python3-dev 		tcl-dev 		util-linux-dev 		zlib-dev 		icu-dev 		lz4-dev 		zstd-dev 	; 		cd /usr/src/postgresql; 	awk '$1 == "#define" && $2 == "DEFAULT_PGSOCKET_DIR" && $3 == "\"/tmp\"" { $3 = "\"/run/postgresql\""; print; next } { print }' src/include/pg_config_manual.h > src/include/pg_config_manual.h.new; 	grep '/run/postgresql' src/include/pg_config_manual.h.new; 	mv src/include/pg_config_manual.h.new src/include/pg_config_manual.h; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 		export LLVM_CONFIG="/usr/lib/llvm22/bin/llvm-config"; 	export CLANG=clang-22; 		./configure 		--enable-option-checking=fatal 		--build="$gnuArch" 		--enable-integer-datetimes 		--enable-thread-safety 		--enable-tap-tests 		--disable-rpath 		--with-uuid=e2fs 		--with-gnu-ld 		--with-pgport=5432 		--with-system-tzdata=/usr/share/zoneinfo 		--prefix=/usr/local 		--with-includes=/usr/local/include 		--with-libraries=/usr/local/lib 		--with-gssapi 		--with-icu 		--with-ldap 		--with-libxml 		--with-libxslt 		--with-llvm 		--with-lz4 		--with-openssl 		--with-perl 		--with-python 		--with-tcl 		--with-zstd 	; 	make -j "$(nproc)" world-bin; 	make install-world-bin; 	make -C contrib install; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 			| grep -v -e perl -e python -e tcl 	)"; 	apk add --no-cache --virtual .postgresql-rundeps 		$runDeps 		bash 		tzdata 		zstd 		icu-data-full 		$([ "$(apk --print-arch)" != 'ppc64le' ] && echo 'nss_wrapper') 	; 	apk del --no-network .build-deps; 	cd /; 	rm -rf 		/usr/src/postgresql 		/usr/local/share/doc 		/usr/local/share/man 	; 		postgres --version # buildkit
# Tue, 08 Dec 2026 01:25:46 GMT
RUN set -eux; 	cp -v /usr/local/share/postgresql/postgresql.conf.sample /usr/local/share/postgresql/postgresql.conf.sample.orig; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/local/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/local/share/postgresql/postgresql.conf.sample # buildkit
# Tue, 08 Dec 2026 01:25:46 GMT
ENV PGDATA=/var/lib/postgresql/data
# Tue, 08 Dec 2026 01:25:46 GMT
RUN install --verbose --directory --owner postgres --group postgres --mode 1777 "$PGDATA" # buildkit
# Tue, 08 Dec 2026 01:25:46 GMT
VOLUME [/var/lib/postgresql/data]
# Tue, 08 Dec 2026 01:25:46 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 01:25:46 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Tue, 08 Dec 2026 01:25:46 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 01:25:46 GMT
STOPSIGNAL SIGINT
# Tue, 08 Dec 2026 01:25:46 GMT
EXPOSE map[5432/tcp:{}]
# Tue, 08 Dec 2026 01:25:46 GMT
CMD ["postgres"]
```

-	Layers:
	-	`sha256:b90627b8f4292fd3cb63f0f27f0b11c37f04ba88ef3b78d4948ea0ace18c85e9`  
		Last Modified: Thu, 05 Nov 2026 18:00:38 GMT  
		Size: 4.2 MB (4190595 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b1c5967a30bf5864192458bb71508d1466684caabfdc09467874545ed4947bde`  
		Last Modified: Tue, 08 Dec 2026 01:26:02 GMT  
		Size: 995.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:586f67f7cd102f818ae53cee44390e584147b5af10c56e618b716b25bdc674a1`  
		Last Modified: Tue, 08 Dec 2026 01:26:02 GMT  
		Size: 852.8 KB (852816 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0e3dfb1a7205b117a2d81491165eed744931f26e2d3e297900bf1bb27c401c4f`  
		Last Modified: Tue, 08 Dec 2026 01:26:02 GMT  
		Size: 174.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3a28b9d243a703de787b8ea8b37f028d3ec400fb6aaad07b821373687cf717d4`  
		Last Modified: Tue, 08 Dec 2026 01:26:01 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:90b696205702e7c6a658af085076156bd1b2ec9d12ba120440d1e213b0b46f99`  
		Last Modified: Tue, 08 Dec 2026 01:26:05 GMT  
		Size: 113.7 MB (113660950 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8d7b0493e43798290d50a2c579bf748c69e03ec9a34b7108f693069ecd0bc9ff`  
		Last Modified: Tue, 08 Dec 2026 01:26:03 GMT  
		Size: 9.5 KB (9489 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:634d04851cb1606495a1890b7844d554f3eed264914e1d4b6bab19929879e5b6`  
		Last Modified: Tue, 08 Dec 2026 01:26:03 GMT  
		Size: 169.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e5de58b6354949987a8167f1a86780aabd8305d2d18b5f3083739c1ba8734ec8`  
		Last Modified: Tue, 08 Dec 2026 01:26:03 GMT  
		Size: 6.1 KB (6104 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cda0605716bd9d15bd378a3955e1a3c989383be5e45f3221a98029dd87986491`  
		Last Modified: Tue, 08 Dec 2026 01:26:04 GMT  
		Size: 184.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:15-alpine3.24` - unknown; unknown

```console
$ docker pull postgres@sha256:4841a0d451b5ffa1f1c377fb32ef2ea0412f428a48c7538d5b3819aeac2beb12
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **638.7 KB (638731 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ee8d6a027a86100f7620405972036848ffbe8a8ce110c8d16f897ba2b31d74c3`

```dockerfile
```

-	Layers:
	-	`sha256:c62a9969ec05a152db24b3975fbe01537356ea8cde280b3c7e45e382f950637d`  
		Last Modified: Tue, 08 Dec 2026 01:26:01 GMT  
		Size: 596.8 KB (596802 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9c6989e2520e4aa2e542a6c72ba56bf1e4341623fece4846d64391c0c78750e1`  
		Last Modified: Tue, 08 Dec 2026 01:26:02 GMT  
		Size: 41.9 KB (41929 bytes)  
		MIME: application/vnd.in-toto+json

### `postgres:15-alpine3.24` - linux; 386

```console
$ docker pull postgres@sha256:95f0fd2bb032d771f1a7eb0ccb1c2568c1818a548c241683a78a993fbb617fa2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **127.3 MB (127255511 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3e0392ff882fad01f63ffbb56b7cdcc9115bd0655b6328adf521cd0cecb3a911`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["postgres"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:36 GMT
ADD alpine-minirootfs-3.24.4-x86.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:36 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 01:24:37 GMT
RUN set -eux; 	addgroup -g 70 -S postgres; 	adduser -u 70 -S -D -G postgres -H -h /var/lib/postgresql -s /bin/sh postgres; 		install --verbose --directory --owner postgres --group postgres --mode 1777 /var/lib/postgresql; 		install --verbose --directory --owner postgres --group postgres --mode 3777 /run/postgresql # buildkit
# Tue, 08 Dec 2026 01:24:40 GMT
ENV GOSU_VERSION=1.20
# Tue, 08 Dec 2026 01:24:40 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 01:24:40 GMT
RUN set -eux; ln -svf gosu /usr/local/bin/su-exec; su-exec nobody true # backwards compatibility (removed in PostgreSQL 17+) # buildkit
# Tue, 08 Dec 2026 01:24:40 GMT
ENV LANG=en_US.utf8
# Tue, 08 Dec 2026 01:24:40 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Tue, 08 Dec 2026 01:24:40 GMT
ENV PG_MAJOR=15
# Tue, 08 Dec 2026 01:24:40 GMT
ENV PG_VERSION=15.20
# Tue, 08 Dec 2026 01:24:40 GMT
ENV PG_SHA256=30e65cbbb771a39b553ed2df7e65622e65647aed55dbc19bd0fe853ff0a08442
# Tue, 08 Dec 2026 01:24:40 GMT
ENV DOCKER_PG_LLVM_DEPS=llvm22-dev 		clang22
# Tue, 08 Dec 2026 01:27:17 GMT
RUN set -eux; 		wget -O postgresql.tar.bz2 "https://ftp.postgresql.org/pub/source/v$PG_VERSION/postgresql-$PG_VERSION.tar.bz2"; 	echo "$PG_SHA256 *postgresql.tar.bz2" | sha256sum -c -; 	mkdir -p /usr/src/postgresql; 	tar 		--extract 		--file postgresql.tar.bz2 		--directory /usr/src/postgresql 		--strip-components 1 	; 	rm postgresql.tar.bz2; 		apk add --no-cache --virtual .build-deps 		$DOCKER_PG_LLVM_DEPS 		bison 		coreutils 		dpkg-dev dpkg 		flex 		g++ 		gcc 		krb5-dev 		libc-dev 		libedit-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		openldap-dev 		openssl-dev 		perl-dev 		perl-ipc-run 		perl-utils 		python3-dev 		tcl-dev 		util-linux-dev 		zlib-dev 		icu-dev 		lz4-dev 		zstd-dev 	; 		cd /usr/src/postgresql; 	awk '$1 == "#define" && $2 == "DEFAULT_PGSOCKET_DIR" && $3 == "\"/tmp\"" { $3 = "\"/run/postgresql\""; print; next } { print }' src/include/pg_config_manual.h > src/include/pg_config_manual.h.new; 	grep '/run/postgresql' src/include/pg_config_manual.h.new; 	mv src/include/pg_config_manual.h.new src/include/pg_config_manual.h; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 		export LLVM_CONFIG="/usr/lib/llvm22/bin/llvm-config"; 	export CLANG=clang-22; 		./configure 		--enable-option-checking=fatal 		--build="$gnuArch" 		--enable-integer-datetimes 		--enable-thread-safety 		--enable-tap-tests 		--disable-rpath 		--with-uuid=e2fs 		--with-gnu-ld 		--with-pgport=5432 		--with-system-tzdata=/usr/share/zoneinfo 		--prefix=/usr/local 		--with-includes=/usr/local/include 		--with-libraries=/usr/local/lib 		--with-gssapi 		--with-icu 		--with-ldap 		--with-libxml 		--with-libxslt 		--with-llvm 		--with-lz4 		--with-openssl 		--with-perl 		--with-python 		--with-tcl 		--with-zstd 	; 	make -j "$(nproc)" world-bin; 	make install-world-bin; 	make -C contrib install; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 			| grep -v -e perl -e python -e tcl 	)"; 	apk add --no-cache --virtual .postgresql-rundeps 		$runDeps 		bash 		tzdata 		zstd 		icu-data-full 		$([ "$(apk --print-arch)" != 'ppc64le' ] && echo 'nss_wrapper') 	; 	apk del --no-network .build-deps; 	cd /; 	rm -rf 		/usr/src/postgresql 		/usr/local/share/doc 		/usr/local/share/man 	; 		postgres --version # buildkit
# Tue, 08 Dec 2026 01:27:17 GMT
RUN set -eux; 	cp -v /usr/local/share/postgresql/postgresql.conf.sample /usr/local/share/postgresql/postgresql.conf.sample.orig; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/local/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/local/share/postgresql/postgresql.conf.sample # buildkit
# Tue, 08 Dec 2026 01:27:17 GMT
ENV PGDATA=/var/lib/postgresql/data
# Tue, 08 Dec 2026 01:27:17 GMT
RUN install --verbose --directory --owner postgres --group postgres --mode 1777 "$PGDATA" # buildkit
# Tue, 08 Dec 2026 01:27:17 GMT
VOLUME [/var/lib/postgresql/data]
# Tue, 08 Dec 2026 01:27:17 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 01:27:17 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Tue, 08 Dec 2026 01:27:17 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 01:27:17 GMT
STOPSIGNAL SIGINT
# Tue, 08 Dec 2026 01:27:17 GMT
EXPOSE map[5432/tcp:{}]
# Tue, 08 Dec 2026 01:27:17 GMT
CMD ["postgres"]
```

-	Layers:
	-	`sha256:06411751d8457a2918efa7465118355ef368f933fb66e52d872db258f1e92e7e`  
		Last Modified: Thu, 05 Nov 2026 18:00:44 GMT  
		Size: 3.7 MB (3680361 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9af7921b947a59ac0f179d4815ab4572da2586797c401658d7893ace74a95c05`  
		Last Modified: Tue, 08 Dec 2026 01:27:35 GMT  
		Size: 996.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d977f6ae06aad4ea29a6461ff529c262253d0a2a83821297fa32f5bfd246fc4d`  
		Last Modified: Tue, 08 Dec 2026 01:27:35 GMT  
		Size: 869.8 KB (869812 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d7161f99fcd818a008584fa20348b47b43d15c9b188843df5d1430fb43962fde`  
		Last Modified: Tue, 08 Dec 2026 01:27:35 GMT  
		Size: 173.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:643f6c3b90014d4977819e080a0a79c3d761dd87cbf756e352387744abf96de2`  
		Last Modified: Tue, 08 Dec 2026 01:27:35 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:82d531b45e4c7b42dfd0c67caf789e447ffdb0f1d3b08c3bdc1e04605697eb05`  
		Last Modified: Tue, 08 Dec 2026 01:27:39 GMT  
		Size: 122.7 MB (122688104 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ca60ea42491a521959c09e074790aaf0733d367b9021fa4457eaf3eb31b45934`  
		Last Modified: Tue, 08 Dec 2026 01:27:36 GMT  
		Size: 9.5 KB (9490 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f15a9ad0f6167c1a9768420f9f389ff5657045fee6fe5ec47ae0c17f961c15fa`  
		Last Modified: Tue, 08 Dec 2026 01:27:36 GMT  
		Size: 171.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2149a71ad4e5e214e694c8a758b493c4cb4264a13003c79756108047a9283f58`  
		Last Modified: Tue, 08 Dec 2026 01:27:36 GMT  
		Size: 6.1 KB (6104 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aa1d36b843a9602500508128927035aa978fa48928bda8b6d0128750075eb9f3`  
		Last Modified: Tue, 08 Dec 2026 01:27:37 GMT  
		Size: 184.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:15-alpine3.24` - unknown; unknown

```console
$ docker pull postgres@sha256:2ce905ffc9e02f883a3c47fd930e65982ef4d025a931845537f9fa170351e9c1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **639.1 KB (639113 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:27e3199fe487fd3576b2bf6b7f4a13e3ecf13a57f2f3bbe3eb02b9a27e8b3f82`

```dockerfile
```

-	Layers:
	-	`sha256:66ba2db412a87b5f768c086b07d8f2bd0000aead5bbf6042bf123e5353cfc9b2`  
		Last Modified: Tue, 08 Dec 2026 01:27:35 GMT  
		Size: 597.4 KB (597405 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f6080d9b85e1267d04b4b84f1b9881f910a699ae13dba259bd2601bd694784b1`  
		Last Modified: Tue, 08 Dec 2026 01:27:35 GMT  
		Size: 41.7 KB (41708 bytes)  
		MIME: application/vnd.in-toto+json

### `postgres:15-alpine3.24` - linux; ppc64le

```console
$ docker pull postgres@sha256:29cfdf8f403a0cc24dc05d5e12d8c12cfcb7b97f28fc54be5beee7991c481d38
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **122.8 MB (122831079 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ca8ddf65c97aeb6b5ab1d7216d345b959bf3aedb09aea76d66a3da565ee4a921`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["postgres"]`

```dockerfile
# Thu, 05 Nov 2026 20:43:48 GMT
ADD alpine-minirootfs-3.24.4-ppc64le.tar.gz / # buildkit
# Thu, 05 Nov 2026 20:43:48 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 05:07:36 GMT
RUN set -eux; 	addgroup -g 70 -S postgres; 	adduser -u 70 -S -D -G postgres -H -h /var/lib/postgresql -s /bin/sh postgres; 		install --verbose --directory --owner postgres --group postgres --mode 1777 /var/lib/postgresql; 		install --verbose --directory --owner postgres --group postgres --mode 3777 /run/postgresql # buildkit
# Tue, 08 Dec 2026 05:07:41 GMT
ENV GOSU_VERSION=1.20
# Tue, 08 Dec 2026 05:07:41 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 05:23:07 GMT
RUN set -eux; ln -svf gosu /usr/local/bin/su-exec; su-exec nobody true # backwards compatibility (removed in PostgreSQL 17+) # buildkit
# Tue, 08 Dec 2026 05:23:07 GMT
ENV LANG=en_US.utf8
# Tue, 08 Dec 2026 05:23:08 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Tue, 08 Dec 2026 05:23:08 GMT
ENV PG_MAJOR=15
# Tue, 08 Dec 2026 05:23:08 GMT
ENV PG_VERSION=15.20
# Tue, 08 Dec 2026 05:23:08 GMT
ENV PG_SHA256=30e65cbbb771a39b553ed2df7e65622e65647aed55dbc19bd0fe853ff0a08442
# Tue, 08 Dec 2026 05:23:08 GMT
ENV DOCKER_PG_LLVM_DEPS=llvm22-dev 		clang22
# Tue, 08 Dec 2026 05:31:25 GMT
RUN set -eux; 		wget -O postgresql.tar.bz2 "https://ftp.postgresql.org/pub/source/v$PG_VERSION/postgresql-$PG_VERSION.tar.bz2"; 	echo "$PG_SHA256 *postgresql.tar.bz2" | sha256sum -c -; 	mkdir -p /usr/src/postgresql; 	tar 		--extract 		--file postgresql.tar.bz2 		--directory /usr/src/postgresql 		--strip-components 1 	; 	rm postgresql.tar.bz2; 		apk add --no-cache --virtual .build-deps 		$DOCKER_PG_LLVM_DEPS 		bison 		coreutils 		dpkg-dev dpkg 		flex 		g++ 		gcc 		krb5-dev 		libc-dev 		libedit-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		openldap-dev 		openssl-dev 		perl-dev 		perl-ipc-run 		perl-utils 		python3-dev 		tcl-dev 		util-linux-dev 		zlib-dev 		icu-dev 		lz4-dev 		zstd-dev 	; 		cd /usr/src/postgresql; 	awk '$1 == "#define" && $2 == "DEFAULT_PGSOCKET_DIR" && $3 == "\"/tmp\"" { $3 = "\"/run/postgresql\""; print; next } { print }' src/include/pg_config_manual.h > src/include/pg_config_manual.h.new; 	grep '/run/postgresql' src/include/pg_config_manual.h.new; 	mv src/include/pg_config_manual.h.new src/include/pg_config_manual.h; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 		export LLVM_CONFIG="/usr/lib/llvm22/bin/llvm-config"; 	export CLANG=clang-22; 		./configure 		--enable-option-checking=fatal 		--build="$gnuArch" 		--enable-integer-datetimes 		--enable-thread-safety 		--enable-tap-tests 		--disable-rpath 		--with-uuid=e2fs 		--with-gnu-ld 		--with-pgport=5432 		--with-system-tzdata=/usr/share/zoneinfo 		--prefix=/usr/local 		--with-includes=/usr/local/include 		--with-libraries=/usr/local/lib 		--with-gssapi 		--with-icu 		--with-ldap 		--with-libxml 		--with-libxslt 		--with-llvm 		--with-lz4 		--with-openssl 		--with-perl 		--with-python 		--with-tcl 		--with-zstd 	; 	make -j "$(nproc)" world-bin; 	make install-world-bin; 	make -C contrib install; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 			| grep -v -e perl -e python -e tcl 	)"; 	apk add --no-cache --virtual .postgresql-rundeps 		$runDeps 		bash 		tzdata 		zstd 		icu-data-full 		$([ "$(apk --print-arch)" != 'ppc64le' ] && echo 'nss_wrapper') 	; 	apk del --no-network .build-deps; 	cd /; 	rm -rf 		/usr/src/postgresql 		/usr/local/share/doc 		/usr/local/share/man 	; 		postgres --version # buildkit
# Tue, 08 Dec 2026 05:31:26 GMT
RUN set -eux; 	cp -v /usr/local/share/postgresql/postgresql.conf.sample /usr/local/share/postgresql/postgresql.conf.sample.orig; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/local/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/local/share/postgresql/postgresql.conf.sample # buildkit
# Tue, 08 Dec 2026 05:31:26 GMT
ENV PGDATA=/var/lib/postgresql/data
# Tue, 08 Dec 2026 05:31:26 GMT
RUN install --verbose --directory --owner postgres --group postgres --mode 1777 "$PGDATA" # buildkit
# Tue, 08 Dec 2026 05:31:26 GMT
VOLUME [/var/lib/postgresql/data]
# Tue, 08 Dec 2026 05:31:27 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 05:31:28 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Tue, 08 Dec 2026 05:31:28 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 05:31:28 GMT
STOPSIGNAL SIGINT
# Tue, 08 Dec 2026 05:31:28 GMT
EXPOSE map[5432/tcp:{}]
# Tue, 08 Dec 2026 05:31:28 GMT
CMD ["postgres"]
```

-	Layers:
	-	`sha256:63173c91ecfa1a1b450c7163702444fba0c00b8e569a0f194cae56e03a995608`  
		Last Modified: Thu, 05 Nov 2026 20:43:59 GMT  
		Size: 3.8 MB (3821920 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1ee2053e6495847d47094f76f06455ab26d15514fea61a3d7b8806e85bdb194b`  
		Last Modified: Tue, 08 Dec 2026 05:12:39 GMT  
		Size: 997.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2c70b8ec1cb8f7d98bd827bba715d099abc0a2da1ebe93a9ca47a5536ceec146`  
		Last Modified: Tue, 08 Dec 2026 05:12:39 GMT  
		Size: 858.0 KB (857995 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b1e7769de55208e552c96116d4e396186c3bf9b1ded07f353af70c96776e260f`  
		Last Modified: Tue, 08 Dec 2026 05:27:34 GMT  
		Size: 175.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:059f855707a7fd222ea2710778346eba16698a56f54014a7bbcedc26c909ac1c`  
		Last Modified: Tue, 08 Dec 2026 05:27:34 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ac7811581d251eef0e239b4acda7a28b77e3a0be16fc18e2897def839c19060e`  
		Last Modified: Tue, 08 Dec 2026 05:32:06 GMT  
		Size: 118.1 MB (118133914 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ced17a328444349f7b614d57ca92bc970d8955f913b118809e1a576cf32b2f47`  
		Last Modified: Tue, 08 Dec 2026 05:32:03 GMT  
		Size: 9.5 KB (9500 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a722c6db1ccd8f9b5b19fb2e1ee42e53eefba40b8a84e4e1576815f43b81567a`  
		Last Modified: Tue, 08 Dec 2026 05:32:03 GMT  
		Size: 169.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c42bb9a51d2465e49645645a0b07e30b463a228dcb5a34e7c65d9e286e04abfa`  
		Last Modified: Tue, 08 Dec 2026 05:32:03 GMT  
		Size: 6.1 KB (6107 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0c439cf241f5dbd45639f13531955ee840f1751838ebdce627c1eb4709b521b5`  
		Last Modified: Tue, 08 Dec 2026 05:32:04 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:15-alpine3.24` - unknown; unknown

```console
$ docker pull postgres@sha256:70cfe0b017bf9629f9b51855a368f275bd7a236360793b1cd94c3c2e034175eb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **636.9 KB (636918 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:92da4072c820058e29649795dfa782ec5deb9304af871e8d80c9947f7b4ed338`

```dockerfile
```

-	Layers:
	-	`sha256:953bf12a30aa9f8ae17af58f93ce52114ee895039d5daaa52b114d2eadd259ba`  
		Last Modified: Tue, 08 Dec 2026 05:32:03 GMT  
		Size: 595.1 KB (595129 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b63c25a37bc1724014e1add8d15a6a1bb65b4c563643c1ba15072eb07414195d`  
		Last Modified: Tue, 08 Dec 2026 05:32:03 GMT  
		Size: 41.8 KB (41789 bytes)  
		MIME: application/vnd.in-toto+json

### `postgres:15-alpine3.24` - linux; riscv64

```console
$ docker pull postgres@sha256:8652458017f129ce6f6b45aa8dcef587929eea9d97eb92c1ff54f98a4ff600ba
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **122.5 MB (122450646 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:521e4957bda9fd197db970378b4f65200e7fdf3f3d1ee31723441ec72d380c8d`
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
# Sat, 21 Nov 2026 21:56:46 GMT
RUN set -eux; ln -svf gosu /usr/local/bin/su-exec; su-exec nobody true # backwards compatibility (removed in PostgreSQL 17+) # buildkit
# Sat, 21 Nov 2026 21:56:46 GMT
ENV LANG=en_US.utf8
# Sat, 21 Nov 2026 21:56:47 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Sat, 21 Nov 2026 21:56:47 GMT
ENV PG_MAJOR=15
# Sat, 21 Nov 2026 21:56:47 GMT
ENV PG_VERSION=15.20
# Sat, 21 Nov 2026 21:56:47 GMT
ENV PG_SHA256=30e65cbbb771a39b553ed2df7e65622e65647aed55dbc19bd0fe853ff0a08442
# Sat, 21 Nov 2026 21:56:47 GMT
ENV DOCKER_PG_LLVM_DEPS=llvm22-dev 		clang22
# Thu, 10 Dec 2026 22:35:41 GMT
RUN set -eux; 		wget -O postgresql.tar.bz2 "https://ftp.postgresql.org/pub/source/v$PG_VERSION/postgresql-$PG_VERSION.tar.bz2"; 	echo "$PG_SHA256 *postgresql.tar.bz2" | sha256sum -c -; 	mkdir -p /usr/src/postgresql; 	tar 		--extract 		--file postgresql.tar.bz2 		--directory /usr/src/postgresql 		--strip-components 1 	; 	rm postgresql.tar.bz2; 		apk add --no-cache --virtual .build-deps 		$DOCKER_PG_LLVM_DEPS 		bison 		coreutils 		dpkg-dev dpkg 		flex 		g++ 		gcc 		krb5-dev 		libc-dev 		libedit-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		openldap-dev 		openssl-dev 		perl-dev 		perl-ipc-run 		perl-utils 		python3-dev 		tcl-dev 		util-linux-dev 		zlib-dev 		icu-dev 		lz4-dev 		zstd-dev 	; 		cd /usr/src/postgresql; 	awk '$1 == "#define" && $2 == "DEFAULT_PGSOCKET_DIR" && $3 == "\"/tmp\"" { $3 = "\"/run/postgresql\""; print; next } { print }' src/include/pg_config_manual.h > src/include/pg_config_manual.h.new; 	grep '/run/postgresql' src/include/pg_config_manual.h.new; 	mv src/include/pg_config_manual.h.new src/include/pg_config_manual.h; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 		export LLVM_CONFIG="/usr/lib/llvm22/bin/llvm-config"; 	export CLANG=clang-22; 		./configure 		--enable-option-checking=fatal 		--build="$gnuArch" 		--enable-integer-datetimes 		--enable-thread-safety 		--enable-tap-tests 		--disable-rpath 		--with-uuid=e2fs 		--with-gnu-ld 		--with-pgport=5432 		--with-system-tzdata=/usr/share/zoneinfo 		--prefix=/usr/local 		--with-includes=/usr/local/include 		--with-libraries=/usr/local/lib 		--with-gssapi 		--with-icu 		--with-ldap 		--with-libxml 		--with-libxslt 		--with-llvm 		--with-lz4 		--with-openssl 		--with-perl 		--with-python 		--with-tcl 		--with-zstd 	; 	make -j "$(nproc)" world-bin; 	make install-world-bin; 	make -C contrib install; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 			| grep -v -e perl -e python -e tcl 	)"; 	apk add --no-cache --virtual .postgresql-rundeps 		$runDeps 		bash 		tzdata 		zstd 		icu-data-full 		$([ "$(apk --print-arch)" != 'ppc64le' ] && echo 'nss_wrapper') 	; 	apk del --no-network .build-deps; 	cd /; 	rm -rf 		/usr/src/postgresql 		/usr/local/share/doc 		/usr/local/share/man 	; 		postgres --version # buildkit
# Thu, 10 Dec 2026 22:35:41 GMT
RUN set -eux; 	cp -v /usr/local/share/postgresql/postgresql.conf.sample /usr/local/share/postgresql/postgresql.conf.sample.orig; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/local/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/local/share/postgresql/postgresql.conf.sample # buildkit
# Thu, 10 Dec 2026 22:35:41 GMT
ENV PGDATA=/var/lib/postgresql/data
# Thu, 10 Dec 2026 22:35:42 GMT
RUN install --verbose --directory --owner postgres --group postgres --mode 1777 "$PGDATA" # buildkit
# Thu, 10 Dec 2026 22:35:42 GMT
VOLUME [/var/lib/postgresql/data]
# Thu, 10 Dec 2026 22:35:42 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Thu, 10 Dec 2026 22:35:42 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Thu, 10 Dec 2026 22:35:42 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 10 Dec 2026 22:35:42 GMT
STOPSIGNAL SIGINT
# Thu, 10 Dec 2026 22:35:42 GMT
EXPOSE map[5432/tcp:{}]
# Thu, 10 Dec 2026 22:35:42 GMT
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
	-	`sha256:53ec57054d9517d7e6cba638a0a5b9583832f66a3f5da6b3c9e63552c563de99`  
		Last Modified: Sat, 21 Nov 2026 22:53:54 GMT  
		Size: 178.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3cd0f89123bfcd0fbad398f52c6ce05c6c3c1a4823937dfc61bfab0aaf878162`  
		Last Modified: Sat, 21 Nov 2026 22:53:54 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a14da5522d2d58f1e332ab8c66c7283f9dedb69777a3f2ed56d940fdef710392`  
		Last Modified: Thu, 10 Dec 2026 22:39:07 GMT  
		Size: 118.0 MB (118007275 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:26c5ee822ad4b34dbb1f676374dcdf257fac9f08cc56b463fbae6a8b8b9887b3`  
		Last Modified: Thu, 10 Dec 2026 22:38:48 GMT  
		Size: 9.5 KB (9496 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:46269c3ed8cfd1f9fbc3746bcfd7de9d5c0e86270f8a6358aa229ecb47c8798d`  
		Last Modified: Thu, 10 Dec 2026 22:38:48 GMT  
		Size: 172.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a65574e4b5414e62e5cc48aa19d0bfeb4d7a0fd014794c7ce1bfa4240574592c`  
		Last Modified: Thu, 10 Dec 2026 22:38:48 GMT  
		Size: 6.1 KB (6111 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:97613ff85dd350d63dc7d64ddaec2d5fb2f379c85bfe08ee0f158e0783830a83`  
		Last Modified: Thu, 10 Dec 2026 22:38:50 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:15-alpine3.24` - unknown; unknown

```console
$ docker pull postgres@sha256:64e8a1ff7a7c0ecb9a7083435c03bf5d6338bdca8d04b4229551e18498ab4b9d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **638.6 KB (638577 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:81e718fa3f6067c453aeee6df384ed820d41b5e85d8fda00ddbcaed06d67b237`

```dockerfile
```

-	Layers:
	-	`sha256:66e0cf3287bdcb95960a6143b458c61f09ec5d95381b2ff65e6e9169616b4afc`  
		Last Modified: Thu, 10 Dec 2026 22:38:48 GMT  
		Size: 596.8 KB (596787 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:25eb110b24a74e9ebab642ed490ec4150c3aa10cf435460220596e6c5e61b8ce`  
		Last Modified: Thu, 10 Dec 2026 22:38:48 GMT  
		Size: 41.8 KB (41790 bytes)  
		MIME: application/vnd.in-toto+json

### `postgres:15-alpine3.24` - linux; s390x

```console
$ docker pull postgres@sha256:24dd3cad7200fb5520ea07bbe0c44f225f3d82d3b827f677189b7d364b8c6bdf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **126.7 MB (126723080 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c2a574045d7571777fba2aef37a8c1d79e059906835bcb3e43c4434853d7e348`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["postgres"]`

```dockerfile
# Thu, 05 Nov 2026 17:59:34 GMT
ADD alpine-minirootfs-3.24.4-s390x.tar.gz / # buildkit
# Thu, 05 Nov 2026 17:59:34 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 02:03:13 GMT
RUN set -eux; 	addgroup -g 70 -S postgres; 	adduser -u 70 -S -D -G postgres -H -h /var/lib/postgresql -s /bin/sh postgres; 		install --verbose --directory --owner postgres --group postgres --mode 1777 /var/lib/postgresql; 		install --verbose --directory --owner postgres --group postgres --mode 3777 /run/postgresql # buildkit
# Tue, 08 Dec 2026 02:03:21 GMT
ENV GOSU_VERSION=1.20
# Tue, 08 Dec 2026 02:03:21 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 02:10:34 GMT
RUN set -eux; ln -svf gosu /usr/local/bin/su-exec; su-exec nobody true # backwards compatibility (removed in PostgreSQL 17+) # buildkit
# Tue, 08 Dec 2026 02:10:34 GMT
ENV LANG=en_US.utf8
# Tue, 08 Dec 2026 02:10:37 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Tue, 08 Dec 2026 02:10:37 GMT
ENV PG_MAJOR=15
# Tue, 08 Dec 2026 02:10:37 GMT
ENV PG_VERSION=15.20
# Tue, 08 Dec 2026 02:10:37 GMT
ENV PG_SHA256=30e65cbbb771a39b553ed2df7e65622e65647aed55dbc19bd0fe853ff0a08442
# Tue, 08 Dec 2026 02:10:37 GMT
ENV DOCKER_PG_LLVM_DEPS=llvm22-dev 		clang22
# Tue, 08 Dec 2026 02:21:40 GMT
RUN set -eux; 		wget -O postgresql.tar.bz2 "https://ftp.postgresql.org/pub/source/v$PG_VERSION/postgresql-$PG_VERSION.tar.bz2"; 	echo "$PG_SHA256 *postgresql.tar.bz2" | sha256sum -c -; 	mkdir -p /usr/src/postgresql; 	tar 		--extract 		--file postgresql.tar.bz2 		--directory /usr/src/postgresql 		--strip-components 1 	; 	rm postgresql.tar.bz2; 		apk add --no-cache --virtual .build-deps 		$DOCKER_PG_LLVM_DEPS 		bison 		coreutils 		dpkg-dev dpkg 		flex 		g++ 		gcc 		krb5-dev 		libc-dev 		libedit-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		openldap-dev 		openssl-dev 		perl-dev 		perl-ipc-run 		perl-utils 		python3-dev 		tcl-dev 		util-linux-dev 		zlib-dev 		icu-dev 		lz4-dev 		zstd-dev 	; 		cd /usr/src/postgresql; 	awk '$1 == "#define" && $2 == "DEFAULT_PGSOCKET_DIR" && $3 == "\"/tmp\"" { $3 = "\"/run/postgresql\""; print; next } { print }' src/include/pg_config_manual.h > src/include/pg_config_manual.h.new; 	grep '/run/postgresql' src/include/pg_config_manual.h.new; 	mv src/include/pg_config_manual.h.new src/include/pg_config_manual.h; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 		export LLVM_CONFIG="/usr/lib/llvm22/bin/llvm-config"; 	export CLANG=clang-22; 		./configure 		--enable-option-checking=fatal 		--build="$gnuArch" 		--enable-integer-datetimes 		--enable-thread-safety 		--enable-tap-tests 		--disable-rpath 		--with-uuid=e2fs 		--with-gnu-ld 		--with-pgport=5432 		--with-system-tzdata=/usr/share/zoneinfo 		--prefix=/usr/local 		--with-includes=/usr/local/include 		--with-libraries=/usr/local/lib 		--with-gssapi 		--with-icu 		--with-ldap 		--with-libxml 		--with-libxslt 		--with-llvm 		--with-lz4 		--with-openssl 		--with-perl 		--with-python 		--with-tcl 		--with-zstd 	; 	make -j "$(nproc)" world-bin; 	make install-world-bin; 	make -C contrib install; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 			| grep -v -e perl -e python -e tcl 	)"; 	apk add --no-cache --virtual .postgresql-rundeps 		$runDeps 		bash 		tzdata 		zstd 		icu-data-full 		$([ "$(apk --print-arch)" != 'ppc64le' ] && echo 'nss_wrapper') 	; 	apk del --no-network .build-deps; 	cd /; 	rm -rf 		/usr/src/postgresql 		/usr/local/share/doc 		/usr/local/share/man 	; 		postgres --version # buildkit
# Tue, 08 Dec 2026 02:21:41 GMT
RUN set -eux; 	cp -v /usr/local/share/postgresql/postgresql.conf.sample /usr/local/share/postgresql/postgresql.conf.sample.orig; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/local/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/local/share/postgresql/postgresql.conf.sample # buildkit
# Tue, 08 Dec 2026 02:21:41 GMT
ENV PGDATA=/var/lib/postgresql/data
# Tue, 08 Dec 2026 02:21:42 GMT
RUN install --verbose --directory --owner postgres --group postgres --mode 1777 "$PGDATA" # buildkit
# Tue, 08 Dec 2026 02:21:42 GMT
VOLUME [/var/lib/postgresql/data]
# Tue, 08 Dec 2026 02:21:43 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 02:21:44 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Tue, 08 Dec 2026 02:21:44 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 02:21:44 GMT
STOPSIGNAL SIGINT
# Tue, 08 Dec 2026 02:21:44 GMT
EXPOSE map[5432/tcp:{}]
# Tue, 08 Dec 2026 02:21:44 GMT
CMD ["postgres"]
```

-	Layers:
	-	`sha256:f6c87f14eed8192c7e7f03f26f84cfe5203d90e32c61d885929f4567d4731497`  
		Last Modified: Thu, 05 Nov 2026 17:59:43 GMT  
		Size: 3.7 MB (3720670 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b73ed28ee32dc15b97a25fbec32ee0e38f7337159855c4eec441c93b3163c53d`  
		Last Modified: Tue, 08 Dec 2026 02:09:48 GMT  
		Size: 1000.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2a195d9b3326641a19f63cf55eadd5a764d5e21a2f2946a008f9b6d11e7fd5c5`  
		Last Modified: Tue, 08 Dec 2026 02:09:49 GMT  
		Size: 875.4 KB (875350 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6bcc8b7068a12eae29ccd030dcc88fdb717646881666fa9a93097fc404111b1c`  
		Last Modified: Tue, 08 Dec 2026 02:16:23 GMT  
		Size: 176.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:195880c55f5d5ce8737957882de94fdd1d8059de4d4b7962948362b09f765f09`  
		Last Modified: Tue, 08 Dec 2026 02:16:23 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:44d81916a878af599261da3443d1d45f0ce1c9e630a76871e63a50ea533bbbd7`  
		Last Modified: Tue, 08 Dec 2026 02:22:40 GMT  
		Size: 122.1 MB (122109820 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1a9051037757a49aaabb804a6025c4b0380275de07c65e702cf91fbcd2f01898`  
		Last Modified: Tue, 08 Dec 2026 02:22:36 GMT  
		Size: 9.5 KB (9488 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5aa49eefdd55f4f8ce468e02a610bbf574ab849ca77a88740e82e1fadb80f3d3`  
		Last Modified: Tue, 08 Dec 2026 02:22:36 GMT  
		Size: 171.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:79eff47dcde16a72782e91f60dc2c0567fad48f9c958cc3b499499aa1a73d64e`  
		Last Modified: Tue, 08 Dec 2026 02:22:36 GMT  
		Size: 6.1 KB (6105 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:28c13cb0fd2523535ae3538a52bd0e86a9cb9ca9ffe086eeebd9a2909de2daf7`  
		Last Modified: Tue, 08 Dec 2026 02:22:37 GMT  
		Size: 184.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:15-alpine3.24` - unknown; unknown

```console
$ docker pull postgres@sha256:071e71002a074ce9bb7cdbca51b3e3a9adc8dd779c1defa08a29f7f5505d404d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **638.5 KB (638521 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:95706d3f593a074fd702677ad2628789e3cc63c8f717c09df11cfeab66e82370`

```dockerfile
```

-	Layers:
	-	`sha256:b4fb87f84e30b22fe4fea813d0e4b21246b021f84a9b27542669fdb5c85da08e`  
		Last Modified: Tue, 08 Dec 2026 02:22:36 GMT  
		Size: 596.8 KB (596769 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:85d90bdb860a0e0d0d5991855643b9dd45288ba859fea1a6a320ffbb4e5d9477`  
		Last Modified: Tue, 08 Dec 2026 02:22:36 GMT  
		Size: 41.8 KB (41752 bytes)  
		MIME: application/vnd.in-toto+json
