## `postgres:16-alpine3.25`

```console
$ docker pull postgres@sha256:7f634ea2234cfa863bbc86534c76263ad759af36bd36c1354d486f512efd279d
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

### `postgres:16-alpine3.25` - linux; amd64

```console
$ docker pull postgres@sha256:5d522d0586817f1c679d9ae2c1952fc2989fefe65d48738982b48501c558f6ee
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **119.0 MB (118987964 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1041b4d17c2e92c48f1a882907c9a8adc558a9662addf35f351b22e4f629d3ab`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["postgres"]`

```dockerfile
# Fri, 04 Dec 2026 01:25:37 GMT
ADD alpine-minirootfs-3.25.0-x86_64.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:25:37 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 01:19:37 GMT
RUN set -eux; 	addgroup -g 70 -S postgres; 	adduser -u 70 -S -D -G postgres -H -h /var/lib/postgresql -s /bin/sh postgres; 		install --verbose --directory --owner postgres --group postgres --mode 1777 /var/lib/postgresql; 		install --verbose --directory --owner postgres --group postgres --mode 3777 /run/postgresql # buildkit
# Tue, 08 Dec 2026 01:19:39 GMT
ENV GOSU_VERSION=1.20
# Tue, 08 Dec 2026 01:19:39 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 01:19:39 GMT
RUN set -eux; ln -svf gosu /usr/local/bin/su-exec; su-exec nobody true # backwards compatibility (removed in PostgreSQL 17+) # buildkit
# Tue, 08 Dec 2026 01:19:39 GMT
ENV LANG=en_US.utf8
# Tue, 08 Dec 2026 01:19:39 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Tue, 08 Dec 2026 01:19:39 GMT
ENV PG_MAJOR=16
# Tue, 08 Dec 2026 01:19:39 GMT
ENV PG_VERSION=16.16
# Tue, 08 Dec 2026 01:19:39 GMT
ENV PG_SHA256=9d5cd8633043b75740d5d59749c6b7365e6aeb53c47098b1a5e80bb18f87881a
# Tue, 08 Dec 2026 01:19:39 GMT
ENV DOCKER_PG_LLVM_DEPS=llvm22-dev 		clang22
# Tue, 08 Dec 2026 01:21:57 GMT
RUN set -eux; 		wget -O postgresql.tar.bz2 "https://ftp.postgresql.org/pub/source/v$PG_VERSION/postgresql-$PG_VERSION.tar.bz2"; 	echo "$PG_SHA256 *postgresql.tar.bz2" | sha256sum -c -; 	mkdir -p /usr/src/postgresql; 	tar 		--extract 		--file postgresql.tar.bz2 		--directory /usr/src/postgresql 		--strip-components 1 	; 	rm postgresql.tar.bz2; 		apk add --no-cache --virtual .build-deps 		$DOCKER_PG_LLVM_DEPS 		bison 		coreutils 		dpkg-dev dpkg 		flex 		g++ 		gcc 		krb5-dev 		libc-dev 		libedit-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		openldap-dev 		openssl-dev 		perl-dev 		perl-ipc-run 		perl-utils 		python3-dev 		tcl-dev 		util-linux-dev 		zlib-dev 		icu-dev 		lz4-dev 		zstd-dev 	; 		cd /usr/src/postgresql; 	awk '$1 == "#define" && $2 == "DEFAULT_PGSOCKET_DIR" && $3 == "\"/tmp\"" { $3 = "\"/run/postgresql\""; print; next } { print }' src/include/pg_config_manual.h > src/include/pg_config_manual.h.new; 	grep '/run/postgresql' src/include/pg_config_manual.h.new; 	mv src/include/pg_config_manual.h.new src/include/pg_config_manual.h; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 		export LLVM_CONFIG="/usr/lib/llvm22/bin/llvm-config"; 	export CLANG=clang-22; 		./configure 		--enable-option-checking=fatal 		--build="$gnuArch" 		--enable-integer-datetimes 		--enable-thread-safety 		--enable-tap-tests 		--disable-rpath 		--with-uuid=e2fs 		--with-pgport=5432 		--with-system-tzdata=/usr/share/zoneinfo 		--prefix=/usr/local 		--with-includes=/usr/local/include 		--with-libraries=/usr/local/lib 		--with-gssapi 		--with-icu 		--with-ldap 		--with-libxml 		--with-libxslt 		--with-llvm 		--with-lz4 		--with-openssl 		--with-perl 		--with-python 		--with-tcl 		--with-zstd 	; 	make -j "$(nproc)" world-bin; 	make install-world-bin; 	make -C contrib install; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 			| grep -v -e perl -e python -e tcl 	)"; 	apk add --no-cache --virtual .postgresql-rundeps 		$runDeps 		bash 		tzdata 		zstd 		icu-data-full 		$([ "$(apk --print-arch)" != 'ppc64le' ] && echo 'nss_wrapper') 	; 	apk del --no-network .build-deps; 	cd /; 	rm -rf 		/usr/src/postgresql 		/usr/local/share/doc 		/usr/local/share/man 	; 		postgres --version # buildkit
# Tue, 08 Dec 2026 01:21:57 GMT
RUN set -eux; 	cp -v /usr/local/share/postgresql/postgresql.conf.sample /usr/local/share/postgresql/postgresql.conf.sample.orig; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/local/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/local/share/postgresql/postgresql.conf.sample # buildkit
# Tue, 08 Dec 2026 01:21:57 GMT
ENV PGDATA=/var/lib/postgresql/data
# Tue, 08 Dec 2026 01:21:57 GMT
RUN install --verbose --directory --owner postgres --group postgres --mode 1777 "$PGDATA" # buildkit
# Tue, 08 Dec 2026 01:21:57 GMT
VOLUME [/var/lib/postgresql/data]
# Tue, 08 Dec 2026 01:21:57 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 01:21:57 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Tue, 08 Dec 2026 01:21:57 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 01:21:57 GMT
STOPSIGNAL SIGINT
# Tue, 08 Dec 2026 01:21:57 GMT
EXPOSE map[5432/tcp:{}]
# Tue, 08 Dec 2026 01:21:57 GMT
CMD ["postgres"]
```

-	Layers:
	-	`sha256:916b0eb93fdee80c2fba4dbe91e5d1bec47c7d8424a3a15ad7f7526b3032a30b`  
		Last Modified: Fri, 04 Dec 2026 01:25:41 GMT  
		Size: 3.9 MB (3870084 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:898651e0ce15f5cf8a23a89bdf28c48c2868b37ba47f7e5f2172900d131ee5b5`  
		Last Modified: Tue, 08 Dec 2026 01:22:14 GMT  
		Size: 1.0 KB (1002 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9097855ad67b41e8994ab4656d0862563e53bb841c7256d23784d40c16a1781b`  
		Last Modified: Tue, 08 Dec 2026 01:22:14 GMT  
		Size: 901.1 KB (901064 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:500db269cc2e09d2a3b0c2d12b467e0fcb62c18c91fdef1a59f3071e17706f4b`  
		Last Modified: Tue, 08 Dec 2026 01:22:14 GMT  
		Size: 171.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0f410340a957d2bb9eadadc1daf1e35b65249ff825af1c55db29e246d5d0abda`  
		Last Modified: Tue, 08 Dec 2026 01:22:14 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:27d27886f93b1947c752a8132c4e9d4a6acae4b5eaa144079e821c9a42fd1e07`  
		Last Modified: Tue, 08 Dec 2026 01:22:19 GMT  
		Size: 114.2 MB (114199404 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:23754c26a4adc19f17b2f9a6885764002429eb19c5201daeaee7b62fb9039771`  
		Last Modified: Tue, 08 Dec 2026 01:22:16 GMT  
		Size: 9.7 KB (9671 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:572487191001f1c632cb6fa016db36a5a09ad2d360dd7c286060511d021daf25`  
		Last Modified: Tue, 08 Dec 2026 01:22:16 GMT  
		Size: 166.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e2a854d6d25eaa2eba92d5792423df23f70b1f6ea1e324354ccc7fa3e49266a6`  
		Last Modified: Tue, 08 Dec 2026 01:22:16 GMT  
		Size: 6.1 KB (6103 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aaf58bcf45308abec7e2a99850c6b5ac8b94ddf9fd99549ff63b2adf24dd2f27`  
		Last Modified: Tue, 08 Dec 2026 01:22:17 GMT  
		Size: 183.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:16-alpine3.25` - unknown; unknown

```console
$ docker pull postgres@sha256:b12a2492ba31d8117125b3e1e56d66a537cfa0656dfa040ac5afc47b4e1ed429
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **641.1 KB (641112 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:59ab1be9e0d4cdd9123bb8bfac1ad470554635e3b25f2f73a4626b7531833b4e`

```dockerfile
```

-	Layers:
	-	`sha256:11c1972e35d8a35b46e139df2f7d6369ada8d858f5171c8c6b21e7da82e0add3`  
		Last Modified: Tue, 08 Dec 2026 01:22:14 GMT  
		Size: 598.8 KB (598821 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:eb872e918173b993f3338aec1a3cbe83ad253f272bf80479362962a2767c32fd`  
		Last Modified: Tue, 08 Dec 2026 01:22:14 GMT  
		Size: 42.3 KB (42291 bytes)  
		MIME: application/vnd.in-toto+json

### `postgres:16-alpine3.25` - linux; arm variant v6

```console
$ docker pull postgres@sha256:8e23b8ba17ccacc44257e41b78d60d78804d6c657871cfe8c36ffb9d96a4ffde
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **115.1 MB (115148958 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d90eda4c23b9c7ea02aaa40ec399c044ba1f6e28aec85e3bdb3b660c131b7d64`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["postgres"]`

```dockerfile
# Fri, 04 Dec 2026 01:22:38 GMT
ADD alpine-minirootfs-3.25.0-armhf.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:22:38 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 01:33:56 GMT
RUN set -eux; 	addgroup -g 70 -S postgres; 	adduser -u 70 -S -D -G postgres -H -h /var/lib/postgresql -s /bin/sh postgres; 		install --verbose --directory --owner postgres --group postgres --mode 1777 /var/lib/postgresql; 		install --verbose --directory --owner postgres --group postgres --mode 3777 /run/postgresql # buildkit
# Tue, 08 Dec 2026 01:34:00 GMT
ENV GOSU_VERSION=1.20
# Tue, 08 Dec 2026 01:34:00 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 01:34:00 GMT
RUN set -eux; ln -svf gosu /usr/local/bin/su-exec; su-exec nobody true # backwards compatibility (removed in PostgreSQL 17+) # buildkit
# Tue, 08 Dec 2026 01:34:00 GMT
ENV LANG=en_US.utf8
# Tue, 08 Dec 2026 01:34:00 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Tue, 08 Dec 2026 01:34:00 GMT
ENV PG_MAJOR=16
# Tue, 08 Dec 2026 01:34:00 GMT
ENV PG_VERSION=16.16
# Tue, 08 Dec 2026 01:34:00 GMT
ENV PG_SHA256=9d5cd8633043b75740d5d59749c6b7365e6aeb53c47098b1a5e80bb18f87881a
# Tue, 08 Dec 2026 01:34:00 GMT
ENV DOCKER_PG_LLVM_DEPS=llvm22-dev 		clang22
# Tue, 08 Dec 2026 01:37:06 GMT
RUN set -eux; 		wget -O postgresql.tar.bz2 "https://ftp.postgresql.org/pub/source/v$PG_VERSION/postgresql-$PG_VERSION.tar.bz2"; 	echo "$PG_SHA256 *postgresql.tar.bz2" | sha256sum -c -; 	mkdir -p /usr/src/postgresql; 	tar 		--extract 		--file postgresql.tar.bz2 		--directory /usr/src/postgresql 		--strip-components 1 	; 	rm postgresql.tar.bz2; 		apk add --no-cache --virtual .build-deps 		$DOCKER_PG_LLVM_DEPS 		bison 		coreutils 		dpkg-dev dpkg 		flex 		g++ 		gcc 		krb5-dev 		libc-dev 		libedit-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		openldap-dev 		openssl-dev 		perl-dev 		perl-ipc-run 		perl-utils 		python3-dev 		tcl-dev 		util-linux-dev 		zlib-dev 		icu-dev 		lz4-dev 		zstd-dev 	; 		cd /usr/src/postgresql; 	awk '$1 == "#define" && $2 == "DEFAULT_PGSOCKET_DIR" && $3 == "\"/tmp\"" { $3 = "\"/run/postgresql\""; print; next } { print }' src/include/pg_config_manual.h > src/include/pg_config_manual.h.new; 	grep '/run/postgresql' src/include/pg_config_manual.h.new; 	mv src/include/pg_config_manual.h.new src/include/pg_config_manual.h; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 		export LLVM_CONFIG="/usr/lib/llvm22/bin/llvm-config"; 	export CLANG=clang-22; 		./configure 		--enable-option-checking=fatal 		--build="$gnuArch" 		--enable-integer-datetimes 		--enable-thread-safety 		--enable-tap-tests 		--disable-rpath 		--with-uuid=e2fs 		--with-pgport=5432 		--with-system-tzdata=/usr/share/zoneinfo 		--prefix=/usr/local 		--with-includes=/usr/local/include 		--with-libraries=/usr/local/lib 		--with-gssapi 		--with-icu 		--with-ldap 		--with-libxml 		--with-libxslt 		--with-llvm 		--with-lz4 		--with-openssl 		--with-perl 		--with-python 		--with-tcl 		--with-zstd 	; 	make -j "$(nproc)" world-bin; 	make install-world-bin; 	make -C contrib install; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 			| grep -v -e perl -e python -e tcl 	)"; 	apk add --no-cache --virtual .postgresql-rundeps 		$runDeps 		bash 		tzdata 		zstd 		icu-data-full 		$([ "$(apk --print-arch)" != 'ppc64le' ] && echo 'nss_wrapper') 	; 	apk del --no-network .build-deps; 	cd /; 	rm -rf 		/usr/src/postgresql 		/usr/local/share/doc 		/usr/local/share/man 	; 		postgres --version # buildkit
# Tue, 08 Dec 2026 01:37:06 GMT
RUN set -eux; 	cp -v /usr/local/share/postgresql/postgresql.conf.sample /usr/local/share/postgresql/postgresql.conf.sample.orig; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/local/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/local/share/postgresql/postgresql.conf.sample # buildkit
# Tue, 08 Dec 2026 01:37:06 GMT
ENV PGDATA=/var/lib/postgresql/data
# Tue, 08 Dec 2026 01:37:06 GMT
RUN install --verbose --directory --owner postgres --group postgres --mode 1777 "$PGDATA" # buildkit
# Tue, 08 Dec 2026 01:37:06 GMT
VOLUME [/var/lib/postgresql/data]
# Tue, 08 Dec 2026 01:37:06 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 01:37:06 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Tue, 08 Dec 2026 01:37:06 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 01:37:06 GMT
STOPSIGNAL SIGINT
# Tue, 08 Dec 2026 01:37:06 GMT
EXPOSE map[5432/tcp:{}]
# Tue, 08 Dec 2026 01:37:06 GMT
CMD ["postgres"]
```

-	Layers:
	-	`sha256:7826fd8f57d624bd9b2c5e0fc03978dd2a7b652f7faa676b6e31f9c9e5e50bc8`  
		Last Modified: Fri, 04 Dec 2026 01:22:42 GMT  
		Size: 3.6 MB (3578204 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:444f2a7335639436c793828d54e45b91679fa38144fb3f43111bfb0d694f0c37`  
		Last Modified: Tue, 08 Dec 2026 01:37:19 GMT  
		Size: 1.0 KB (1002 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d8bb78bbba64779fa902a623cabbc015c13ffaf984ad144072436723fce220f5`  
		Last Modified: Tue, 08 Dec 2026 01:37:19 GMT  
		Size: 865.4 KB (865383 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c3258b7b224e478f97f1f90b57c42fb72bbf0faf4ee34fe8e3992a928b994b96`  
		Last Modified: Tue, 08 Dec 2026 01:37:19 GMT  
		Size: 173.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fe74ef81f1aa9f95bc68e4c6cea0667176cebc41d8c993ca85aecd58acf8c8e4`  
		Last Modified: Tue, 08 Dec 2026 01:37:19 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:79de6e63b950baa1469c69ab6045cae3d42805eade0fd22d9369d01c750bc981`  
		Last Modified: Tue, 08 Dec 2026 01:37:22 GMT  
		Size: 110.7 MB (110687959 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8a4e805f2f47922a2aa96adc305870fbb45b0c9c6dfc8275f173fb6b6511815d`  
		Last Modified: Tue, 08 Dec 2026 01:37:20 GMT  
		Size: 9.7 KB (9669 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:22faf860fde2da583d33b02a2da890c27fae53fc968b453b79ff8a17486e214f`  
		Last Modified: Tue, 08 Dec 2026 01:37:20 GMT  
		Size: 169.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6de3c06040ced15e86a735d793e84e77d09899b9af1171c85f73f3da2bbb769e`  
		Last Modified: Tue, 08 Dec 2026 01:37:20 GMT  
		Size: 6.1 KB (6102 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:879ddc2f848fac736c67b1c7db4423841970f7fca7576b507416390308f2557c`  
		Last Modified: Tue, 08 Dec 2026 01:37:21 GMT  
		Size: 181.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:16-alpine3.25` - unknown; unknown

```console
$ docker pull postgres@sha256:b9ffb04a90e90a854d571deb20955613450773a043fa9da8fa4d376d9386f2c2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **42.2 KB (42247 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:473361319a69376448e3b93511bc0080544ea87186aae4c43caae02b4fd29f06`

```dockerfile
```

-	Layers:
	-	`sha256:c2ef7e53c2c739f2c80b6cf735a47f1574e9d189c2fcf86529b10fe9e398e82d`  
		Last Modified: Tue, 08 Dec 2026 01:37:19 GMT  
		Size: 42.2 KB (42247 bytes)  
		MIME: application/vnd.in-toto+json

### `postgres:16-alpine3.25` - linux; arm variant v7

```console
$ docker pull postgres@sha256:be4c2818829efcc31c7097c559542df1fcf62f01c46c882e41e69cfcad88b504
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **108.6 MB (108625687 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:36ae243a35acdc48afaa4c83e75fcd2fc884d22d9cd56de178894de87eb161ac`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["postgres"]`

```dockerfile
# Fri, 04 Dec 2026 01:22:24 GMT
ADD alpine-minirootfs-3.25.0-armv7.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:22:24 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 01:46:22 GMT
RUN set -eux; 	addgroup -g 70 -S postgres; 	adduser -u 70 -S -D -G postgres -H -h /var/lib/postgresql -s /bin/sh postgres; 		install --verbose --directory --owner postgres --group postgres --mode 1777 /var/lib/postgresql; 		install --verbose --directory --owner postgres --group postgres --mode 3777 /run/postgresql # buildkit
# Tue, 08 Dec 2026 01:46:26 GMT
ENV GOSU_VERSION=1.20
# Tue, 08 Dec 2026 01:46:26 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 01:46:26 GMT
RUN set -eux; ln -svf gosu /usr/local/bin/su-exec; su-exec nobody true # backwards compatibility (removed in PostgreSQL 17+) # buildkit
# Tue, 08 Dec 2026 01:46:26 GMT
ENV LANG=en_US.utf8
# Tue, 08 Dec 2026 01:46:26 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Tue, 08 Dec 2026 01:46:26 GMT
ENV PG_MAJOR=16
# Tue, 08 Dec 2026 01:46:26 GMT
ENV PG_VERSION=16.16
# Tue, 08 Dec 2026 01:46:26 GMT
ENV PG_SHA256=9d5cd8633043b75740d5d59749c6b7365e6aeb53c47098b1a5e80bb18f87881a
# Tue, 08 Dec 2026 01:46:26 GMT
ENV DOCKER_PG_LLVM_DEPS=llvm22-dev 		clang22
# Tue, 08 Dec 2026 01:49:24 GMT
RUN set -eux; 		wget -O postgresql.tar.bz2 "https://ftp.postgresql.org/pub/source/v$PG_VERSION/postgresql-$PG_VERSION.tar.bz2"; 	echo "$PG_SHA256 *postgresql.tar.bz2" | sha256sum -c -; 	mkdir -p /usr/src/postgresql; 	tar 		--extract 		--file postgresql.tar.bz2 		--directory /usr/src/postgresql 		--strip-components 1 	; 	rm postgresql.tar.bz2; 		apk add --no-cache --virtual .build-deps 		$DOCKER_PG_LLVM_DEPS 		bison 		coreutils 		dpkg-dev dpkg 		flex 		g++ 		gcc 		krb5-dev 		libc-dev 		libedit-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		openldap-dev 		openssl-dev 		perl-dev 		perl-ipc-run 		perl-utils 		python3-dev 		tcl-dev 		util-linux-dev 		zlib-dev 		icu-dev 		lz4-dev 		zstd-dev 	; 		cd /usr/src/postgresql; 	awk '$1 == "#define" && $2 == "DEFAULT_PGSOCKET_DIR" && $3 == "\"/tmp\"" { $3 = "\"/run/postgresql\""; print; next } { print }' src/include/pg_config_manual.h > src/include/pg_config_manual.h.new; 	grep '/run/postgresql' src/include/pg_config_manual.h.new; 	mv src/include/pg_config_manual.h.new src/include/pg_config_manual.h; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 		export LLVM_CONFIG="/usr/lib/llvm22/bin/llvm-config"; 	export CLANG=clang-22; 		./configure 		--enable-option-checking=fatal 		--build="$gnuArch" 		--enable-integer-datetimes 		--enable-thread-safety 		--enable-tap-tests 		--disable-rpath 		--with-uuid=e2fs 		--with-pgport=5432 		--with-system-tzdata=/usr/share/zoneinfo 		--prefix=/usr/local 		--with-includes=/usr/local/include 		--with-libraries=/usr/local/lib 		--with-gssapi 		--with-icu 		--with-ldap 		--with-libxml 		--with-libxslt 		--with-llvm 		--with-lz4 		--with-openssl 		--with-perl 		--with-python 		--with-tcl 		--with-zstd 	; 	make -j "$(nproc)" world-bin; 	make install-world-bin; 	make -C contrib install; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 			| grep -v -e perl -e python -e tcl 	)"; 	apk add --no-cache --virtual .postgresql-rundeps 		$runDeps 		bash 		tzdata 		zstd 		icu-data-full 		$([ "$(apk --print-arch)" != 'ppc64le' ] && echo 'nss_wrapper') 	; 	apk del --no-network .build-deps; 	cd /; 	rm -rf 		/usr/src/postgresql 		/usr/local/share/doc 		/usr/local/share/man 	; 		postgres --version # buildkit
# Tue, 08 Dec 2026 01:49:24 GMT
RUN set -eux; 	cp -v /usr/local/share/postgresql/postgresql.conf.sample /usr/local/share/postgresql/postgresql.conf.sample.orig; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/local/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/local/share/postgresql/postgresql.conf.sample # buildkit
# Tue, 08 Dec 2026 01:49:24 GMT
ENV PGDATA=/var/lib/postgresql/data
# Tue, 08 Dec 2026 01:49:24 GMT
RUN install --verbose --directory --owner postgres --group postgres --mode 1777 "$PGDATA" # buildkit
# Tue, 08 Dec 2026 01:49:24 GMT
VOLUME [/var/lib/postgresql/data]
# Tue, 08 Dec 2026 01:49:24 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 01:49:24 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Tue, 08 Dec 2026 01:49:24 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 01:49:24 GMT
STOPSIGNAL SIGINT
# Tue, 08 Dec 2026 01:49:24 GMT
EXPOSE map[5432/tcp:{}]
# Tue, 08 Dec 2026 01:49:24 GMT
CMD ["postgres"]
```

-	Layers:
	-	`sha256:b03a6a637b37a567a0d97c6b3fed751c70b3c6dc182c96db1d99698bafa93463`  
		Last Modified: Fri, 04 Dec 2026 01:22:30 GMT  
		Size: 3.3 MB (3285517 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fa624f4078677c60cd8c390fc92379872e50a22e8e1de2a48046f7f153eae5b6`  
		Last Modified: Tue, 08 Dec 2026 01:49:38 GMT  
		Size: 1.0 KB (1002 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f1d651d3817338ba03403d34843c49d021ef2e3794d29dcf4c5ab0fa5710f5e7`  
		Last Modified: Tue, 08 Dec 2026 01:49:38 GMT  
		Size: 865.4 KB (865379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:39a84ac8f646154cd8496a45f3d52e77b42c78ee273d2983a5892dbe453a9838`  
		Last Modified: Tue, 08 Dec 2026 01:49:38 GMT  
		Size: 173.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2d32bc733ce105e27875c32f64b257347adb63460f695be4e9682371ed707017`  
		Last Modified: Tue, 08 Dec 2026 01:49:38 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:979eca8ea56423b62737c1520f3058a2f5926337187371f5110f3633ebcb693f`  
		Last Modified: Tue, 08 Dec 2026 01:49:41 GMT  
		Size: 104.5 MB (104457375 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:87728b5c849ccb8c93b12b399c9a8cb62afad751b888e4a06657bc1db6bab674`  
		Last Modified: Tue, 08 Dec 2026 01:49:39 GMT  
		Size: 9.7 KB (9669 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:08b628b8dffe1154bce36f8568661105db88fe16c5267786bb0bdfe9e048e605`  
		Last Modified: Tue, 08 Dec 2026 01:49:39 GMT  
		Size: 169.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:becb41347bad0fd0bfeee7191a088ecd9e5567fd6f4a60a66db66a0bc3880563`  
		Last Modified: Tue, 08 Dec 2026 01:49:39 GMT  
		Size: 6.1 KB (6104 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f0f7fadcaabd0aa95ab4cf29b8cdde7995dda18ef187169bd09415d67fc1da15`  
		Last Modified: Tue, 08 Dec 2026 01:49:40 GMT  
		Size: 183.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:16-alpine3.25` - unknown; unknown

```console
$ docker pull postgres@sha256:97acb0898c874bde9edf35ab4334515bdd26c320558babad92aa132dfa66951e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **640.7 KB (640669 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:39d990b674677b303ecd7a71fc189f3a5a4b7e3f7de592fd4dc8a4b6efd6d58f`

```dockerfile
```

-	Layers:
	-	`sha256:f20d31b4110f1275a99782bd34403e54ed0cbbe3ed3a5d480f879072da996972`  
		Last Modified: Tue, 08 Dec 2026 01:49:38 GMT  
		Size: 598.2 KB (598207 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:dbd8bb9f501222699fafc026cdd7b15add4d32f3184d4c068e809a951bb17069`  
		Last Modified: Tue, 08 Dec 2026 01:49:38 GMT  
		Size: 42.5 KB (42462 bytes)  
		MIME: application/vnd.in-toto+json

### `postgres:16-alpine3.25` - linux; arm64 variant v8

```console
$ docker pull postgres@sha256:0c39272ad29a6727398a3544a91ccdcc54752fd9224c56c9554638a8c02b8fac
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **116.8 MB (116763788 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:24fe5bafb6d4221d3e1f3cbce9e5f8059c401219a5b02eb2ac84307a1b2be967`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["postgres"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:42 GMT
ADD alpine-minirootfs-3.25.1-aarch64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:42 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:22:48 GMT
RUN set -eux; 	addgroup -g 70 -S postgres; 	adduser -u 70 -S -D -G postgres -H -h /var/lib/postgresql -s /bin/sh postgres; 		install --verbose --directory --owner postgres --group postgres --mode 1777 /var/lib/postgresql; 		install --verbose --directory --owner postgres --group postgres --mode 3777 /run/postgresql # buildkit
# Wed, 16 Dec 2026 02:22:52 GMT
ENV GOSU_VERSION=1.20
# Wed, 16 Dec 2026 02:22:52 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 16 Dec 2026 02:22:53 GMT
RUN set -eux; ln -svf gosu /usr/local/bin/su-exec; su-exec nobody true # backwards compatibility (removed in PostgreSQL 17+) # buildkit
# Wed, 16 Dec 2026 02:22:53 GMT
ENV LANG=en_US.utf8
# Wed, 16 Dec 2026 02:22:53 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 02:22:53 GMT
ENV PG_MAJOR=16
# Wed, 16 Dec 2026 02:22:53 GMT
ENV PG_VERSION=16.16
# Wed, 16 Dec 2026 02:22:53 GMT
ENV PG_SHA256=9d5cd8633043b75740d5d59749c6b7365e6aeb53c47098b1a5e80bb18f87881a
# Wed, 16 Dec 2026 02:22:53 GMT
ENV DOCKER_PG_LLVM_DEPS=llvm22-dev 		clang22
# Wed, 16 Dec 2026 02:25:09 GMT
RUN set -eux; 		wget -O postgresql.tar.bz2 "https://ftp.postgresql.org/pub/source/v$PG_VERSION/postgresql-$PG_VERSION.tar.bz2"; 	echo "$PG_SHA256 *postgresql.tar.bz2" | sha256sum -c -; 	mkdir -p /usr/src/postgresql; 	tar 		--extract 		--file postgresql.tar.bz2 		--directory /usr/src/postgresql 		--strip-components 1 	; 	rm postgresql.tar.bz2; 		apk add --no-cache --virtual .build-deps 		$DOCKER_PG_LLVM_DEPS 		bison 		coreutils 		dpkg-dev dpkg 		flex 		g++ 		gcc 		krb5-dev 		libc-dev 		libedit-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		openldap-dev 		openssl-dev 		perl-dev 		perl-ipc-run 		perl-utils 		python3-dev 		tcl-dev 		util-linux-dev 		zlib-dev 		icu-dev 		lz4-dev 		zstd-dev 	; 		cd /usr/src/postgresql; 	awk '$1 == "#define" && $2 == "DEFAULT_PGSOCKET_DIR" && $3 == "\"/tmp\"" { $3 = "\"/run/postgresql\""; print; next } { print }' src/include/pg_config_manual.h > src/include/pg_config_manual.h.new; 	grep '/run/postgresql' src/include/pg_config_manual.h.new; 	mv src/include/pg_config_manual.h.new src/include/pg_config_manual.h; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 		export LLVM_CONFIG="/usr/lib/llvm22/bin/llvm-config"; 	export CLANG=clang-22; 		./configure 		--enable-option-checking=fatal 		--build="$gnuArch" 		--enable-integer-datetimes 		--enable-thread-safety 		--enable-tap-tests 		--disable-rpath 		--with-uuid=e2fs 		--with-pgport=5432 		--with-system-tzdata=/usr/share/zoneinfo 		--prefix=/usr/local 		--with-includes=/usr/local/include 		--with-libraries=/usr/local/lib 		--with-gssapi 		--with-icu 		--with-ldap 		--with-libxml 		--with-libxslt 		--with-llvm 		--with-lz4 		--with-openssl 		--with-perl 		--with-python 		--with-tcl 		--with-zstd 	; 	make -j "$(nproc)" world-bin; 	make install-world-bin; 	make -C contrib install; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 			| grep -v -e perl -e python -e tcl 	)"; 	apk add --no-cache --virtual .postgresql-rundeps 		$runDeps 		bash 		tzdata 		zstd 		icu-data-full 		$([ "$(apk --print-arch)" != 'ppc64le' ] && echo 'nss_wrapper') 	; 	apk del --no-network .build-deps; 	cd /; 	rm -rf 		/usr/src/postgresql 		/usr/local/share/doc 		/usr/local/share/man 	; 		postgres --version # buildkit
# Wed, 16 Dec 2026 02:25:09 GMT
RUN set -eux; 	cp -v /usr/local/share/postgresql/postgresql.conf.sample /usr/local/share/postgresql/postgresql.conf.sample.orig; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/local/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/local/share/postgresql/postgresql.conf.sample # buildkit
# Wed, 16 Dec 2026 02:25:09 GMT
ENV PGDATA=/var/lib/postgresql/data
# Wed, 16 Dec 2026 02:25:10 GMT
RUN install --verbose --directory --owner postgres --group postgres --mode 1777 "$PGDATA" # buildkit
# Wed, 16 Dec 2026 02:25:10 GMT
VOLUME [/var/lib/postgresql/data]
# Wed, 16 Dec 2026 02:25:10 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 02:25:10 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Wed, 16 Dec 2026 02:25:10 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:25:10 GMT
STOPSIGNAL SIGINT
# Wed, 16 Dec 2026 02:25:10 GMT
EXPOSE map[5432/tcp:{}]
# Wed, 16 Dec 2026 02:25:10 GMT
CMD ["postgres"]
```

-	Layers:
	-	`sha256:a41bd753a09b7ed72d1914aefb9f61000832301f2027d58baee9489242c1d0cb`  
		Last Modified: Wed, 16 Dec 2026 01:13:48 GMT  
		Size: 4.2 MB (4209212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fb2c14e2d77356567378bb0ac7828ca45b0d54ce24b7784f20a62c9bcf9f18bb`  
		Last Modified: Wed, 16 Dec 2026 02:25:25 GMT  
		Size: 1000.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ee58b17787bc1433fb333ca5992f5cdd7467a12a45aefdfc1a1c346a76f99d02`  
		Last Modified: Wed, 16 Dec 2026 02:25:25 GMT  
		Size: 852.8 KB (852793 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a68db191d637648850bb9fcdd92d891e6d2918191546d6f0e8f6ccd4d9a0ef92`  
		Last Modified: Wed, 16 Dec 2026 02:25:25 GMT  
		Size: 174.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5e9fd2467457d1ea2e6bd6a8ee4b016bfe8e1dd63f9b5276d57419f91d1e8066`  
		Last Modified: Wed, 16 Dec 2026 02:25:25 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9cef7f45c07b14679a0391e4b7014b71ad7f16e17fb34a449b7fdbee9aa412fe`  
		Last Modified: Wed, 16 Dec 2026 02:25:29 GMT  
		Size: 111.7 MB (111684289 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d057f33e4e5cf65350d9f990f8d262f66f43d34a55ae46e02818193f569e046c`  
		Last Modified: Wed, 16 Dec 2026 02:25:26 GMT  
		Size: 9.7 KB (9672 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:31172207f8484a02cc7d5c18f3fe43a63dfb24a3c9592644a9949997654388bb`  
		Last Modified: Wed, 16 Dec 2026 02:25:26 GMT  
		Size: 170.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ad3246baa219545466031d481460e80f878f699572240978a67db30763e1cb1a`  
		Last Modified: Wed, 16 Dec 2026 02:25:26 GMT  
		Size: 6.2 KB (6177 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:405e9d0db35796c98e17b53f93fbd7ba4ec35c8905813fb473ad15ba335dc0c5`  
		Last Modified: Wed, 16 Dec 2026 02:25:27 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:16-alpine3.25` - unknown; unknown

```console
$ docker pull postgres@sha256:7bdfa25dd332d69138a661f667bd268387632f28042e7be78ed4040fe4c70c51
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **661.0 KB (661005 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:03825d0fbbe69553e8ffb13f328a46f2e82a6afbe8c496ed4719a7ed80a5f12f`

```dockerfile
```

-	Layers:
	-	`sha256:ddb23a0d5e78567e5e24b27e87d8bf1a30dec4f7e357831c04b4b0484e646765`  
		Last Modified: Wed, 16 Dec 2026 02:25:25 GMT  
		Size: 618.5 KB (618505 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e5057a6ab3d63f15768f9d474a2b7bc93cacea08341f710e7198b17800dfe49b`  
		Last Modified: Wed, 16 Dec 2026 02:25:25 GMT  
		Size: 42.5 KB (42500 bytes)  
		MIME: application/vnd.in-toto+json

### `postgres:16-alpine3.25` - linux; 386

```console
$ docker pull postgres@sha256:90b5f6c3ef0e51532fdaf0430b108e55df19bf5044942724532fd2ddc5b1006f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **125.7 MB (125720312 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:121b7820638074a15d568cec94bc6c02a21e2ed80b7b1a1aa54e5b138607de84`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["postgres"]`

```dockerfile
# Wed, 16 Dec 2026 01:12:37 GMT
ADD alpine-minirootfs-3.25.1-x86.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:12:37 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 01:29:02 GMT
RUN set -eux; 	addgroup -g 70 -S postgres; 	adduser -u 70 -S -D -G postgres -H -h /var/lib/postgresql -s /bin/sh postgres; 		install --verbose --directory --owner postgres --group postgres --mode 1777 /var/lib/postgresql; 		install --verbose --directory --owner postgres --group postgres --mode 3777 /run/postgresql # buildkit
# Wed, 16 Dec 2026 01:29:07 GMT
ENV GOSU_VERSION=1.20
# Wed, 16 Dec 2026 01:29:07 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 16 Dec 2026 01:29:07 GMT
RUN set -eux; ln -svf gosu /usr/local/bin/su-exec; su-exec nobody true # backwards compatibility (removed in PostgreSQL 17+) # buildkit
# Wed, 16 Dec 2026 01:29:07 GMT
ENV LANG=en_US.utf8
# Wed, 16 Dec 2026 01:29:07 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 01:29:07 GMT
ENV PG_MAJOR=16
# Wed, 16 Dec 2026 01:29:07 GMT
ENV PG_VERSION=16.16
# Wed, 16 Dec 2026 01:29:07 GMT
ENV PG_SHA256=9d5cd8633043b75740d5d59749c6b7365e6aeb53c47098b1a5e80bb18f87881a
# Wed, 16 Dec 2026 01:29:07 GMT
ENV DOCKER_PG_LLVM_DEPS=llvm22-dev 		clang22
# Wed, 16 Dec 2026 01:31:48 GMT
RUN set -eux; 		wget -O postgresql.tar.bz2 "https://ftp.postgresql.org/pub/source/v$PG_VERSION/postgresql-$PG_VERSION.tar.bz2"; 	echo "$PG_SHA256 *postgresql.tar.bz2" | sha256sum -c -; 	mkdir -p /usr/src/postgresql; 	tar 		--extract 		--file postgresql.tar.bz2 		--directory /usr/src/postgresql 		--strip-components 1 	; 	rm postgresql.tar.bz2; 		apk add --no-cache --virtual .build-deps 		$DOCKER_PG_LLVM_DEPS 		bison 		coreutils 		dpkg-dev dpkg 		flex 		g++ 		gcc 		krb5-dev 		libc-dev 		libedit-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		openldap-dev 		openssl-dev 		perl-dev 		perl-ipc-run 		perl-utils 		python3-dev 		tcl-dev 		util-linux-dev 		zlib-dev 		icu-dev 		lz4-dev 		zstd-dev 	; 		cd /usr/src/postgresql; 	awk '$1 == "#define" && $2 == "DEFAULT_PGSOCKET_DIR" && $3 == "\"/tmp\"" { $3 = "\"/run/postgresql\""; print; next } { print }' src/include/pg_config_manual.h > src/include/pg_config_manual.h.new; 	grep '/run/postgresql' src/include/pg_config_manual.h.new; 	mv src/include/pg_config_manual.h.new src/include/pg_config_manual.h; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 		export LLVM_CONFIG="/usr/lib/llvm22/bin/llvm-config"; 	export CLANG=clang-22; 		./configure 		--enable-option-checking=fatal 		--build="$gnuArch" 		--enable-integer-datetimes 		--enable-thread-safety 		--enable-tap-tests 		--disable-rpath 		--with-uuid=e2fs 		--with-pgport=5432 		--with-system-tzdata=/usr/share/zoneinfo 		--prefix=/usr/local 		--with-includes=/usr/local/include 		--with-libraries=/usr/local/lib 		--with-gssapi 		--with-icu 		--with-ldap 		--with-libxml 		--with-libxslt 		--with-llvm 		--with-lz4 		--with-openssl 		--with-perl 		--with-python 		--with-tcl 		--with-zstd 	; 	make -j "$(nproc)" world-bin; 	make install-world-bin; 	make -C contrib install; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 			| grep -v -e perl -e python -e tcl 	)"; 	apk add --no-cache --virtual .postgresql-rundeps 		$runDeps 		bash 		tzdata 		zstd 		icu-data-full 		$([ "$(apk --print-arch)" != 'ppc64le' ] && echo 'nss_wrapper') 	; 	apk del --no-network .build-deps; 	cd /; 	rm -rf 		/usr/src/postgresql 		/usr/local/share/doc 		/usr/local/share/man 	; 		postgres --version # buildkit
# Wed, 16 Dec 2026 01:31:48 GMT
RUN set -eux; 	cp -v /usr/local/share/postgresql/postgresql.conf.sample /usr/local/share/postgresql/postgresql.conf.sample.orig; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/local/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/local/share/postgresql/postgresql.conf.sample # buildkit
# Wed, 16 Dec 2026 01:31:48 GMT
ENV PGDATA=/var/lib/postgresql/data
# Wed, 16 Dec 2026 01:31:48 GMT
RUN install --verbose --directory --owner postgres --group postgres --mode 1777 "$PGDATA" # buildkit
# Wed, 16 Dec 2026 01:31:48 GMT
VOLUME [/var/lib/postgresql/data]
# Wed, 16 Dec 2026 01:31:48 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 01:31:48 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Wed, 16 Dec 2026 01:31:48 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 01:31:48 GMT
STOPSIGNAL SIGINT
# Wed, 16 Dec 2026 01:31:48 GMT
EXPOSE map[5432/tcp:{}]
# Wed, 16 Dec 2026 01:31:48 GMT
CMD ["postgres"]
```

-	Layers:
	-	`sha256:8d55b18cae02c445238bb1368423f924a6b74b9e8568a68f85e1f460fa651d67`  
		Last Modified: Wed, 16 Dec 2026 01:12:42 GMT  
		Size: 3.7 MB (3696229 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:67e18d7255add6498ac661b8ebf7f2b4f1f59029a1308bc3fb0ed0262f26b590`  
		Last Modified: Wed, 16 Dec 2026 01:32:05 GMT  
		Size: 1.0 KB (1002 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2a680873e1edc23887760665a121ddfc3c70654356ea4d8d6eee16ce4aad0467`  
		Last Modified: Wed, 16 Dec 2026 01:32:06 GMT  
		Size: 869.8 KB (869824 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:49dcc1e28b5da1659a676282ab76edf64acc8d5d34bd0d8e3131caa53fc474c0`  
		Last Modified: Wed, 16 Dec 2026 01:32:05 GMT  
		Size: 171.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:638408dc6ef5ad094ee3e40adcb5d7a2574159e595463a3d4cdfa1188aa7a3ab`  
		Last Modified: Wed, 16 Dec 2026 01:32:06 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b00344a0705d2f7890749133aef2736641165a2dbdc483fb628da4e40119dd3b`  
		Last Modified: Wed, 16 Dec 2026 01:32:09 GMT  
		Size: 121.1 MB (121136774 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9ae6cdac81ee042ca29718c92ab50fd6e6fb4337caeec1b4aeb70d8806689302`  
		Last Modified: Wed, 16 Dec 2026 01:32:07 GMT  
		Size: 9.7 KB (9672 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:85b9251bb22ec2970b95c945b17ff70c196028c5facf96637eaee1e3a90e137c`  
		Last Modified: Wed, 16 Dec 2026 01:32:07 GMT  
		Size: 165.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c27485d2ebd8bdd72286f77384c7d2c2b1eef4240ed814980ad359720d7b029c`  
		Last Modified: Wed, 16 Dec 2026 01:32:07 GMT  
		Size: 6.2 KB (6176 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fff4c914df7106f3e36e6f2f89e6c6cfde7d285f7d5fd198da72a4c4aa993008`  
		Last Modified: Wed, 16 Dec 2026 01:32:08 GMT  
		Size: 183.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:16-alpine3.25` - unknown; unknown

```console
$ docker pull postgres@sha256:1dc5b0773c879d2e554d3b6db1e68c19bcd4d6ebd75fd290f8e6421dc37c99ec
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **661.1 KB (661119 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4e78b139a25ac1430e6742f848896f2be66ce9d9cb0f8508b698a23952e536b4`

```dockerfile
```

-	Layers:
	-	`sha256:3ee453c37ac1f8bba5205d94ef784ceeaffb5423f7333e22d8666dac2d29aacb`  
		Last Modified: Wed, 16 Dec 2026 01:32:06 GMT  
		Size: 618.9 KB (618874 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:83b5d9d1bf482d94a304734c628b4723ad31a07cba62a8a15dc1c2ad83b12440`  
		Last Modified: Wed, 16 Dec 2026 01:32:06 GMT  
		Size: 42.2 KB (42245 bytes)  
		MIME: application/vnd.in-toto+json

### `postgres:16-alpine3.25` - linux; ppc64le

```console
$ docker pull postgres@sha256:86e3f8ff3c14a2728cbba5c7609552cf57fa6fdcb3b7bf88785c4c4c8ee1e08f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **121.3 MB (121290942 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0f685ddb168b0da154c1d4ed7c1267e0ffe263c0d01cf221e4dfddf70871dcff`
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
# Tue, 08 Dec 2026 05:22:16 GMT
RUN set -eux; ln -svf gosu /usr/local/bin/su-exec; su-exec nobody true # backwards compatibility (removed in PostgreSQL 17+) # buildkit
# Tue, 08 Dec 2026 05:22:16 GMT
ENV LANG=en_US.utf8
# Tue, 08 Dec 2026 05:22:17 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Tue, 08 Dec 2026 05:22:17 GMT
ENV PG_MAJOR=16
# Tue, 08 Dec 2026 05:22:17 GMT
ENV PG_VERSION=16.16
# Tue, 08 Dec 2026 05:22:17 GMT
ENV PG_SHA256=9d5cd8633043b75740d5d59749c6b7365e6aeb53c47098b1a5e80bb18f87881a
# Tue, 08 Dec 2026 05:22:17 GMT
ENV DOCKER_PG_LLVM_DEPS=llvm22-dev 		clang22
# Tue, 08 Dec 2026 05:26:03 GMT
RUN set -eux; 		wget -O postgresql.tar.bz2 "https://ftp.postgresql.org/pub/source/v$PG_VERSION/postgresql-$PG_VERSION.tar.bz2"; 	echo "$PG_SHA256 *postgresql.tar.bz2" | sha256sum -c -; 	mkdir -p /usr/src/postgresql; 	tar 		--extract 		--file postgresql.tar.bz2 		--directory /usr/src/postgresql 		--strip-components 1 	; 	rm postgresql.tar.bz2; 		apk add --no-cache --virtual .build-deps 		$DOCKER_PG_LLVM_DEPS 		bison 		coreutils 		dpkg-dev dpkg 		flex 		g++ 		gcc 		krb5-dev 		libc-dev 		libedit-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		openldap-dev 		openssl-dev 		perl-dev 		perl-ipc-run 		perl-utils 		python3-dev 		tcl-dev 		util-linux-dev 		zlib-dev 		icu-dev 		lz4-dev 		zstd-dev 	; 		cd /usr/src/postgresql; 	awk '$1 == "#define" && $2 == "DEFAULT_PGSOCKET_DIR" && $3 == "\"/tmp\"" { $3 = "\"/run/postgresql\""; print; next } { print }' src/include/pg_config_manual.h > src/include/pg_config_manual.h.new; 	grep '/run/postgresql' src/include/pg_config_manual.h.new; 	mv src/include/pg_config_manual.h.new src/include/pg_config_manual.h; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 		export LLVM_CONFIG="/usr/lib/llvm22/bin/llvm-config"; 	export CLANG=clang-22; 		./configure 		--enable-option-checking=fatal 		--build="$gnuArch" 		--enable-integer-datetimes 		--enable-thread-safety 		--enable-tap-tests 		--disable-rpath 		--with-uuid=e2fs 		--with-pgport=5432 		--with-system-tzdata=/usr/share/zoneinfo 		--prefix=/usr/local 		--with-includes=/usr/local/include 		--with-libraries=/usr/local/lib 		--with-gssapi 		--with-icu 		--with-ldap 		--with-libxml 		--with-libxslt 		--with-llvm 		--with-lz4 		--with-openssl 		--with-perl 		--with-python 		--with-tcl 		--with-zstd 	; 	make -j "$(nproc)" world-bin; 	make install-world-bin; 	make -C contrib install; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 			| grep -v -e perl -e python -e tcl 	)"; 	apk add --no-cache --virtual .postgresql-rundeps 		$runDeps 		bash 		tzdata 		zstd 		icu-data-full 		$([ "$(apk --print-arch)" != 'ppc64le' ] && echo 'nss_wrapper') 	; 	apk del --no-network .build-deps; 	cd /; 	rm -rf 		/usr/src/postgresql 		/usr/local/share/doc 		/usr/local/share/man 	; 		postgres --version # buildkit
# Tue, 08 Dec 2026 05:26:03 GMT
RUN set -eux; 	cp -v /usr/local/share/postgresql/postgresql.conf.sample /usr/local/share/postgresql/postgresql.conf.sample.orig; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/local/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/local/share/postgresql/postgresql.conf.sample # buildkit
# Tue, 08 Dec 2026 05:26:03 GMT
ENV PGDATA=/var/lib/postgresql/data
# Tue, 08 Dec 2026 05:26:03 GMT
RUN install --verbose --directory --owner postgres --group postgres --mode 1777 "$PGDATA" # buildkit
# Tue, 08 Dec 2026 05:26:03 GMT
VOLUME [/var/lib/postgresql/data]
# Tue, 08 Dec 2026 05:26:04 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 05:26:04 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Tue, 08 Dec 2026 05:26:04 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 05:26:04 GMT
STOPSIGNAL SIGINT
# Tue, 08 Dec 2026 05:26:04 GMT
EXPOSE map[5432/tcp:{}]
# Tue, 08 Dec 2026 05:26:04 GMT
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
	-	`sha256:2b89b50a3c69157e75efea40dd949407becfeabc6dbd4c03fe321688f7e79c84`  
		Last Modified: Tue, 08 Dec 2026 05:26:41 GMT  
		Size: 172.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:801827905e29be4f047e6f82f548e20f91959b551f0473974f924d78f5531bfb`  
		Last Modified: Tue, 08 Dec 2026 05:26:41 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cf31d2a468829cd8583bb597b70b332f54cef26b86c252a7ce5462f2041fbeb9`  
		Last Modified: Tue, 08 Dec 2026 05:26:44 GMT  
		Size: 116.6 MB (116578301 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ec61a8f80dd96300e6f0734e9bd3d9d9ace9b46b838e537cead556b6b6792ea7`  
		Last Modified: Tue, 08 Dec 2026 05:26:41 GMT  
		Size: 9.7 KB (9677 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d44ff84ae7bf5ebca360a5661b2806b34b49fdf4e12c55adb9ce5052a0bf03e6`  
		Last Modified: Tue, 08 Dec 2026 05:26:42 GMT  
		Size: 167.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c33d6e1486fb588a6c2380a3423cfa3898fb0f96c09877a97d0318de8952489b`  
		Last Modified: Tue, 08 Dec 2026 05:26:42 GMT  
		Size: 6.1 KB (6104 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cc2fbef5fdbe7b460f700d33fc37ffacba71aa32299e919f4b197b8bae561031`  
		Last Modified: Tue, 08 Dec 2026 05:26:42 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:16-alpine3.25` - unknown; unknown

```console
$ docker pull postgres@sha256:3e27112e071d3a967be0b20a60edff8785413d23f9d94db1505be46c455fc267
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **638.9 KB (638891 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:69d5b2483bd844b87d94c7e5f6888a374ababb2b8b4a1d449f212526c05c83bb`

```dockerfile
```

-	Layers:
	-	`sha256:df665048bde175b301a7ba7004af9c03ebc08cbd3b9539f1efce4ad10daa5b9f`  
		Last Modified: Tue, 08 Dec 2026 05:26:41 GMT  
		Size: 596.5 KB (596542 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f9c2771c21f4387d208f9a4212b710843b8cdaeb639c5ac91acc5c0e2b651345`  
		Last Modified: Tue, 08 Dec 2026 05:26:41 GMT  
		Size: 42.3 KB (42349 bytes)  
		MIME: application/vnd.in-toto+json

### `postgres:16-alpine3.25` - linux; riscv64

```console
$ docker pull postgres@sha256:14e9e247d0e5c19675bc9b67384f28ca0760850ad7f8ccfc73e2dc3baf060889
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **121.2 MB (121211328 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:619828235fdd79208227a3ef2a4c0ba28bd1615df3471896781da2b4c56b22b8`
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
# Thu, 10 Dec 2026 18:50:16 GMT
RUN set -eux; ln -svf gosu /usr/local/bin/su-exec; su-exec nobody true # backwards compatibility (removed in PostgreSQL 17+) # buildkit
# Thu, 10 Dec 2026 18:50:16 GMT
ENV LANG=en_US.utf8
# Thu, 10 Dec 2026 18:50:16 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Thu, 10 Dec 2026 18:50:16 GMT
ENV PG_MAJOR=16
# Thu, 10 Dec 2026 18:50:16 GMT
ENV PG_VERSION=16.16
# Thu, 10 Dec 2026 18:50:16 GMT
ENV PG_SHA256=9d5cd8633043b75740d5d59749c6b7365e6aeb53c47098b1a5e80bb18f87881a
# Thu, 10 Dec 2026 18:50:16 GMT
ENV DOCKER_PG_LLVM_DEPS=llvm22-dev 		clang22
# Thu, 10 Dec 2026 19:44:26 GMT
RUN set -eux; 		wget -O postgresql.tar.bz2 "https://ftp.postgresql.org/pub/source/v$PG_VERSION/postgresql-$PG_VERSION.tar.bz2"; 	echo "$PG_SHA256 *postgresql.tar.bz2" | sha256sum -c -; 	mkdir -p /usr/src/postgresql; 	tar 		--extract 		--file postgresql.tar.bz2 		--directory /usr/src/postgresql 		--strip-components 1 	; 	rm postgresql.tar.bz2; 		apk add --no-cache --virtual .build-deps 		$DOCKER_PG_LLVM_DEPS 		bison 		coreutils 		dpkg-dev dpkg 		flex 		g++ 		gcc 		krb5-dev 		libc-dev 		libedit-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		openldap-dev 		openssl-dev 		perl-dev 		perl-ipc-run 		perl-utils 		python3-dev 		tcl-dev 		util-linux-dev 		zlib-dev 		icu-dev 		lz4-dev 		zstd-dev 	; 		cd /usr/src/postgresql; 	awk '$1 == "#define" && $2 == "DEFAULT_PGSOCKET_DIR" && $3 == "\"/tmp\"" { $3 = "\"/run/postgresql\""; print; next } { print }' src/include/pg_config_manual.h > src/include/pg_config_manual.h.new; 	grep '/run/postgresql' src/include/pg_config_manual.h.new; 	mv src/include/pg_config_manual.h.new src/include/pg_config_manual.h; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 		export LLVM_CONFIG="/usr/lib/llvm22/bin/llvm-config"; 	export CLANG=clang-22; 		./configure 		--enable-option-checking=fatal 		--build="$gnuArch" 		--enable-integer-datetimes 		--enable-thread-safety 		--enable-tap-tests 		--disable-rpath 		--with-uuid=e2fs 		--with-pgport=5432 		--with-system-tzdata=/usr/share/zoneinfo 		--prefix=/usr/local 		--with-includes=/usr/local/include 		--with-libraries=/usr/local/lib 		--with-gssapi 		--with-icu 		--with-ldap 		--with-libxml 		--with-libxslt 		--with-llvm 		--with-lz4 		--with-openssl 		--with-perl 		--with-python 		--with-tcl 		--with-zstd 	; 	make -j "$(nproc)" world-bin; 	make install-world-bin; 	make -C contrib install; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 			| grep -v -e perl -e python -e tcl 	)"; 	apk add --no-cache --virtual .postgresql-rundeps 		$runDeps 		bash 		tzdata 		zstd 		icu-data-full 		$([ "$(apk --print-arch)" != 'ppc64le' ] && echo 'nss_wrapper') 	; 	apk del --no-network .build-deps; 	cd /; 	rm -rf 		/usr/src/postgresql 		/usr/local/share/doc 		/usr/local/share/man 	; 		postgres --version # buildkit
# Thu, 10 Dec 2026 19:44:26 GMT
RUN set -eux; 	cp -v /usr/local/share/postgresql/postgresql.conf.sample /usr/local/share/postgresql/postgresql.conf.sample.orig; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/local/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/local/share/postgresql/postgresql.conf.sample # buildkit
# Thu, 10 Dec 2026 19:44:26 GMT
ENV PGDATA=/var/lib/postgresql/data
# Thu, 10 Dec 2026 19:44:27 GMT
RUN install --verbose --directory --owner postgres --group postgres --mode 1777 "$PGDATA" # buildkit
# Thu, 10 Dec 2026 19:44:27 GMT
VOLUME [/var/lib/postgresql/data]
# Thu, 10 Dec 2026 19:44:27 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Thu, 10 Dec 2026 19:44:28 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Thu, 10 Dec 2026 19:44:28 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 10 Dec 2026 19:44:28 GMT
STOPSIGNAL SIGINT
# Thu, 10 Dec 2026 19:44:28 GMT
EXPOSE map[5432/tcp:{}]
# Thu, 10 Dec 2026 19:44:28 GMT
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
	-	`sha256:1a0c6c1bbd25dd087c4f446e3e6d8aa21c6abae9706a0c4edcd5f0217a6eb3c6`  
		Last Modified: Thu, 10 Dec 2026 19:47:32 GMT  
		Size: 175.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d9968cdbc1215cdeb20132a2ba3b695006d0e5e59d15c286e3d088854d69cd74`  
		Last Modified: Thu, 10 Dec 2026 19:47:32 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:86607f0c5057661139c028381211df14d01ac155ecbdb22852cf116051d17fdd`  
		Last Modified: Thu, 10 Dec 2026 19:47:50 GMT  
		Size: 116.8 MB (116752413 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:73eb7b90f6388e021c2ce8d88407992d57e5a691848021350330f1898be29bb5`  
		Last Modified: Thu, 10 Dec 2026 19:47:32 GMT  
		Size: 9.7 KB (9677 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7290757a5fed1bd7f40ffc1a43121c412ba661fde068f6d914c0996862f8ca35`  
		Last Modified: Thu, 10 Dec 2026 19:47:34 GMT  
		Size: 168.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1fc93ccafa0ecb24aa1c8f92591f9c8450e76e3d94f190dc2e281bb6ac351883`  
		Last Modified: Thu, 10 Dec 2026 19:47:34 GMT  
		Size: 6.1 KB (6111 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4103457b92ef0a5073a716f2a6337b4641d7ad61512ca936659710f42fcb7ecd`  
		Last Modified: Thu, 10 Dec 2026 19:47:34 GMT  
		Size: 187.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:16-alpine3.25` - unknown; unknown

```console
$ docker pull postgres@sha256:bd463adf925dd7488f43a5ae03334c0e4d02b28f4059a5d411d34c69b97f8b65
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **640.5 KB (640549 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3d3bdb0b95943ccbe39e7707e1ecd275fb745cc2844ee38274fff4d5996cd164`

```dockerfile
```

-	Layers:
	-	`sha256:12910bf5acd8a7e963eb238f39f62901d870282b7498c2b8319ed858c8024167`  
		Last Modified: Thu, 10 Dec 2026 19:47:32 GMT  
		Size: 598.2 KB (598200 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:13139463a07cf8e3580491d4354f51bfd09ba494301582410a3955a248e3d7de`  
		Last Modified: Thu, 10 Dec 2026 19:47:32 GMT  
		Size: 42.3 KB (42349 bytes)  
		MIME: application/vnd.in-toto+json

### `postgres:16-alpine3.25` - linux; s390x

```console
$ docker pull postgres@sha256:2045834df03111eb6ad471f5295c32f83625567bc07476fb3047e23c557b2654
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **125.3 MB (125266482 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:81a9876ddb3f6599671324c05b6f68a8ceb6e09983ad58fab01f8910ea226d53`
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
# Tue, 08 Dec 2026 02:09:52 GMT
RUN set -eux; ln -svf gosu /usr/local/bin/su-exec; su-exec nobody true # backwards compatibility (removed in PostgreSQL 17+) # buildkit
# Tue, 08 Dec 2026 02:09:52 GMT
ENV LANG=en_US.utf8
# Tue, 08 Dec 2026 02:09:54 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Tue, 08 Dec 2026 02:09:54 GMT
ENV PG_MAJOR=16
# Tue, 08 Dec 2026 02:09:54 GMT
ENV PG_VERSION=16.16
# Tue, 08 Dec 2026 02:09:54 GMT
ENV PG_SHA256=9d5cd8633043b75740d5d59749c6b7365e6aeb53c47098b1a5e80bb18f87881a
# Tue, 08 Dec 2026 02:09:54 GMT
ENV DOCKER_PG_LLVM_DEPS=llvm22-dev 		clang22
# Tue, 08 Dec 2026 02:15:41 GMT
RUN set -eux; 		wget -O postgresql.tar.bz2 "https://ftp.postgresql.org/pub/source/v$PG_VERSION/postgresql-$PG_VERSION.tar.bz2"; 	echo "$PG_SHA256 *postgresql.tar.bz2" | sha256sum -c -; 	mkdir -p /usr/src/postgresql; 	tar 		--extract 		--file postgresql.tar.bz2 		--directory /usr/src/postgresql 		--strip-components 1 	; 	rm postgresql.tar.bz2; 		apk add --no-cache --virtual .build-deps 		$DOCKER_PG_LLVM_DEPS 		bison 		coreutils 		dpkg-dev dpkg 		flex 		g++ 		gcc 		krb5-dev 		libc-dev 		libedit-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		openldap-dev 		openssl-dev 		perl-dev 		perl-ipc-run 		perl-utils 		python3-dev 		tcl-dev 		util-linux-dev 		zlib-dev 		icu-dev 		lz4-dev 		zstd-dev 	; 		cd /usr/src/postgresql; 	awk '$1 == "#define" && $2 == "DEFAULT_PGSOCKET_DIR" && $3 == "\"/tmp\"" { $3 = "\"/run/postgresql\""; print; next } { print }' src/include/pg_config_manual.h > src/include/pg_config_manual.h.new; 	grep '/run/postgresql' src/include/pg_config_manual.h.new; 	mv src/include/pg_config_manual.h.new src/include/pg_config_manual.h; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 		export LLVM_CONFIG="/usr/lib/llvm22/bin/llvm-config"; 	export CLANG=clang-22; 		./configure 		--enable-option-checking=fatal 		--build="$gnuArch" 		--enable-integer-datetimes 		--enable-thread-safety 		--enable-tap-tests 		--disable-rpath 		--with-uuid=e2fs 		--with-pgport=5432 		--with-system-tzdata=/usr/share/zoneinfo 		--prefix=/usr/local 		--with-includes=/usr/local/include 		--with-libraries=/usr/local/lib 		--with-gssapi 		--with-icu 		--with-ldap 		--with-libxml 		--with-libxslt 		--with-llvm 		--with-lz4 		--with-openssl 		--with-perl 		--with-python 		--with-tcl 		--with-zstd 	; 	make -j "$(nproc)" world-bin; 	make install-world-bin; 	make -C contrib install; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 			| grep -v -e perl -e python -e tcl 	)"; 	apk add --no-cache --virtual .postgresql-rundeps 		$runDeps 		bash 		tzdata 		zstd 		icu-data-full 		$([ "$(apk --print-arch)" != 'ppc64le' ] && echo 'nss_wrapper') 	; 	apk del --no-network .build-deps; 	cd /; 	rm -rf 		/usr/src/postgresql 		/usr/local/share/doc 		/usr/local/share/man 	; 		postgres --version # buildkit
# Tue, 08 Dec 2026 02:15:42 GMT
RUN set -eux; 	cp -v /usr/local/share/postgresql/postgresql.conf.sample /usr/local/share/postgresql/postgresql.conf.sample.orig; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/local/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/local/share/postgresql/postgresql.conf.sample # buildkit
# Tue, 08 Dec 2026 02:15:42 GMT
ENV PGDATA=/var/lib/postgresql/data
# Tue, 08 Dec 2026 02:15:43 GMT
RUN install --verbose --directory --owner postgres --group postgres --mode 1777 "$PGDATA" # buildkit
# Tue, 08 Dec 2026 02:15:43 GMT
VOLUME [/var/lib/postgresql/data]
# Tue, 08 Dec 2026 02:15:44 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 02:15:45 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Tue, 08 Dec 2026 02:15:45 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 02:15:45 GMT
STOPSIGNAL SIGINT
# Tue, 08 Dec 2026 02:15:45 GMT
EXPOSE map[5432/tcp:{}]
# Tue, 08 Dec 2026 02:15:45 GMT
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
	-	`sha256:7c4307eaa81e17c9423f5ef7b16cadad98696637b0b96df125452c51cd03d069`  
		Last Modified: Tue, 08 Dec 2026 02:16:42 GMT  
		Size: 176.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:65eea643180f732fb644bf9e3f35686aa12a13a604e8f97222930ee437c2c542`  
		Last Modified: Tue, 08 Dec 2026 02:16:42 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d9d5bb03db18fb1b11d05d2c047e2e121171828390957d3f5c2bfca8f73953f5`  
		Last Modified: Tue, 08 Dec 2026 02:16:48 GMT  
		Size: 120.6 MB (120644287 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bf4d29e9eeae69eb66baf71fe4d8ca50b76a2597f8886edf8c2130e7a5e3171e`  
		Last Modified: Tue, 08 Dec 2026 02:16:42 GMT  
		Size: 9.7 KB (9681 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e827c42db7f6c1ee01fb29dc5764dc334e81adf101c8843b17442e44776214f9`  
		Last Modified: Tue, 08 Dec 2026 02:16:44 GMT  
		Size: 167.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3e063437f8e56b2afd7ff88a1ed98efbe92eb7754765f607c2e043a0b1ac1956`  
		Last Modified: Tue, 08 Dec 2026 02:16:45 GMT  
		Size: 6.1 KB (6107 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:937c8557a2f79ddf72b1fea6bfcbe2224082118f1c45cec0ca2ac25f5f62a755`  
		Last Modified: Tue, 08 Dec 2026 02:16:45 GMT  
		Size: 188.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:16-alpine3.25` - unknown; unknown

```console
$ docker pull postgres@sha256:5a865990438f374202dbd2a26559fa447819c5a36cec0f33f6e6dfddd1125dd9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **640.5 KB (640461 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:546c708455a4a22e3b14d20cb18743682f113a7cc55143e10a1e53ae02773147`

```dockerfile
```

-	Layers:
	-	`sha256:4ed9ffbb4a3712ec0b556c3c250aef2a6d4ddb8de64335e3779229b17cb4c4aa`  
		Last Modified: Tue, 08 Dec 2026 02:16:42 GMT  
		Size: 598.2 KB (598170 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d5614d29d9b73a9403614e0f577c05ce6064d44c0a20dec54fb56f3a91ef77c2`  
		Last Modified: Tue, 08 Dec 2026 02:16:41 GMT  
		Size: 42.3 KB (42291 bytes)  
		MIME: application/vnd.in-toto+json
