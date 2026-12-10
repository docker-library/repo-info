## `postgres:19-alpine3.24`

```console
$ docker pull postgres@sha256:49d9f0e13889c07cc04f112a627f3a8804eaf61a01048f646de94e54eca54a04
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

### `postgres:19-alpine3.24` - linux; amd64

```console
$ docker pull postgres@sha256:049bea78f6752444b20ffb990d597e11685312b16249750a062224521966a49d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **126.6 MB (126556817 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:512fc66fa73e8fda8574d8d7bfb1d5f70a5fefc7f310252737e4698d259a834a`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["postgres"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:28 GMT
ADD alpine-minirootfs-3.24.4-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:28 GMT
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
ENV PG_MAJOR=19
# Tue, 08 Dec 2026 01:19:33 GMT
ENV PG_VERSION=19.0
# Tue, 08 Dec 2026 01:19:33 GMT
ENV PG_SHA256=a89fd70efbad6a08c7dbed8d4872e3af30170d9e5ca9dc7906523be95b4e692d
# Tue, 08 Dec 2026 01:19:33 GMT
ENV DOCKER_PG_LLVM_DEPS=llvm22-dev 		clang22
# Tue, 08 Dec 2026 01:21:59 GMT
RUN set -eux; 		wget -O postgresql.tar.bz2 "https://ftp.postgresql.org/pub/source/v$PG_VERSION/postgresql-$PG_VERSION.tar.bz2"; 	echo "$PG_SHA256 *postgresql.tar.bz2" | sha256sum -c -; 	mkdir -p /usr/src/postgresql; 	tar 		--extract 		--file postgresql.tar.bz2 		--directory /usr/src/postgresql 		--strip-components 1 	; 	rm postgresql.tar.bz2; 		apk add --no-cache --virtual .build-deps 		$DOCKER_PG_LLVM_DEPS 		bison 		coreutils 		dpkg-dev dpkg 		flex 		g++ 		gcc 		krb5-dev 		libc-dev 		libedit-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		openldap-dev 		openssl-dev 		perl-dev 		perl-ipc-run 		perl-utils 		python3-dev 		tcl-dev 		util-linux-dev 		zlib-dev 		icu-dev 		lz4-dev 		zstd-dev 		curl-dev 		liburing-dev 	; 		cd /usr/src/postgresql; 	awk '$1 == "#define" && $2 == "DEFAULT_PGSOCKET_DIR" && $3 == "\"/tmp\"" { $3 = "\"/run/postgresql\""; print; next } { print }' src/include/pg_config_manual.h > src/include/pg_config_manual.h.new; 	grep '/run/postgresql' src/include/pg_config_manual.h.new; 	mv src/include/pg_config_manual.h.new src/include/pg_config_manual.h; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 		export LLVM_CONFIG="/usr/lib/llvm22/bin/llvm-config"; 	export CLANG=clang-22; 		./configure 		--enable-option-checking=fatal 		--build="$gnuArch" 		--enable-integer-datetimes 		--enable-tap-tests 		--disable-rpath 		--with-uuid=e2fs 		--with-pgport=5432 		--with-system-tzdata=/usr/share/zoneinfo 		--prefix=/usr/local 		--with-includes=/usr/local/include 		--with-libraries=/usr/local/lib 		--with-gssapi 		--with-icu 		--with-ldap 		--with-libcurl 		--with-liburing 		--with-libxml 		--with-libxslt 		--with-llvm 		--with-lz4 		--with-openssl 		--with-perl 		--with-python 		--with-tcl 		--with-zstd 	; 	make -j "$(nproc)" world-bin; 	make install-world-bin; 	make -C contrib install; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 			| grep -v -e perl -e python -e tcl 	)"; 	apk add --no-cache --virtual .postgresql-rundeps 		$runDeps 		bash 		tzdata 		zstd 		icu-data-full 		$([ "$(apk --print-arch)" != 'ppc64le' ] && echo 'nss_wrapper') 	; 	apk del --no-network .build-deps; 	cd /; 	rm -rf 		/usr/src/postgresql 		/usr/local/share/doc 		/usr/local/share/man 	; 		postgres --version # buildkit
# Tue, 08 Dec 2026 01:21:59 GMT
RUN set -eux; 	cp -v /usr/local/share/postgresql/postgresql.conf.sample /usr/local/share/postgresql/postgresql.conf.sample.orig; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/local/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/local/share/postgresql/postgresql.conf.sample # buildkit
# Tue, 08 Dec 2026 01:21:59 GMT
ENV PGDATA=/var/lib/postgresql/19/docker
# Tue, 08 Dec 2026 01:21:59 GMT
VOLUME [/var/lib/postgresql]
# Tue, 08 Dec 2026 01:21:59 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 01:22:00 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Tue, 08 Dec 2026 01:22:00 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 01:22:00 GMT
STOPSIGNAL SIGINT
# Tue, 08 Dec 2026 01:22:00 GMT
EXPOSE map[5432/tcp:{}]
# Tue, 08 Dec 2026 01:22:00 GMT
CMD ["postgres"]
```

-	Layers:
	-	`sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17`  
		Last Modified: Thu, 05 Nov 2026 18:00:35 GMT  
		Size: 3.9 MB (3853673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cfb75889d82ec25e7994f0581b91ba324a666bf8e4256afca24be7137d2d4dc4`  
		Last Modified: Tue, 08 Dec 2026 01:22:17 GMT  
		Size: 996.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:65f5362a41c0860fc550dc03554f8c7dcdc2cb7454ce7d2b88ec65765638d64f`  
		Last Modified: Tue, 08 Dec 2026 01:22:17 GMT  
		Size: 901.1 KB (901108 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:61ff50019efce87c498a3139b26a3daf6b434804f076fe4fbf887d532708b003`  
		Last Modified: Tue, 08 Dec 2026 01:22:09 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b876cb547799e44b4db49d122c190993ee23a02cbdebff8809b1ec908246e9a4`  
		Last Modified: Tue, 08 Dec 2026 01:22:20 GMT  
		Size: 121.8 MB (121773440 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:186e9ecc77e106d85ce096ab15be8eac3000b45de206e93465b318881b601dad`  
		Last Modified: Tue, 08 Dec 2026 01:22:17 GMT  
		Size: 21.2 KB (21195 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0b16ea6838974816221748488c42622d43c6e4b1a6cb6a6affdd9058a70453cb`  
		Last Modified: Tue, 08 Dec 2026 01:22:18 GMT  
		Size: 6.1 KB (6104 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:55d2d5d7282c4cc9ed32bb9d8312cc40ad4148171b0db9e3e2ad56275c4bd984`  
		Last Modified: Tue, 08 Dec 2026 01:22:18 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:19-alpine3.24` - unknown; unknown

```console
$ docker pull postgres@sha256:df067e9dc4c116c1d3b6b35523de86b618d5c61d5aed2030afc1740eee8b1a4a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **654.8 KB (654756 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:79e0297f29b781661f5e6cb0433077fa70653bafef27a99cbc271bbde7eb6f8f`

```dockerfile
```

-	Layers:
	-	`sha256:cb2cefa34b5685d5845f23db48e0217fdd39038956d1b3a8903cc82b515b9cbb`  
		Last Modified: Tue, 08 Dec 2026 01:22:17 GMT  
		Size: 616.3 KB (616344 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5f0abe8b092b02eb72ea749201ee5283b34509492090cb03abf2f8bc6a635663`  
		Last Modified: Tue, 08 Dec 2026 01:22:17 GMT  
		Size: 38.4 KB (38412 bytes)  
		MIME: application/vnd.in-toto+json

### `postgres:19-alpine3.24` - linux; arm variant v6

```console
$ docker pull postgres@sha256:9aa50eb0720356a8d189b3973e54d0252b555f420e27b302b69144d37561a12e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **122.3 MB (122313504 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4b217689e6fee81db7246dca38dadc19e4185a7ae5923071d6eb322f3201c107`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["postgres"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:33 GMT
ADD alpine-minirootfs-3.24.4-armhf.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:33 GMT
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
ENV PG_MAJOR=19
# Tue, 08 Dec 2026 01:33:25 GMT
ENV PG_VERSION=19.0
# Tue, 08 Dec 2026 01:33:25 GMT
ENV PG_SHA256=a89fd70efbad6a08c7dbed8d4872e3af30170d9e5ca9dc7906523be95b4e692d
# Tue, 08 Dec 2026 01:33:25 GMT
ENV DOCKER_PG_LLVM_DEPS=llvm22-dev 		clang22
# Tue, 08 Dec 2026 01:36:23 GMT
RUN set -eux; 		wget -O postgresql.tar.bz2 "https://ftp.postgresql.org/pub/source/v$PG_VERSION/postgresql-$PG_VERSION.tar.bz2"; 	echo "$PG_SHA256 *postgresql.tar.bz2" | sha256sum -c -; 	mkdir -p /usr/src/postgresql; 	tar 		--extract 		--file postgresql.tar.bz2 		--directory /usr/src/postgresql 		--strip-components 1 	; 	rm postgresql.tar.bz2; 		apk add --no-cache --virtual .build-deps 		$DOCKER_PG_LLVM_DEPS 		bison 		coreutils 		dpkg-dev dpkg 		flex 		g++ 		gcc 		krb5-dev 		libc-dev 		libedit-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		openldap-dev 		openssl-dev 		perl-dev 		perl-ipc-run 		perl-utils 		python3-dev 		tcl-dev 		util-linux-dev 		zlib-dev 		icu-dev 		lz4-dev 		zstd-dev 		curl-dev 		liburing-dev 	; 		cd /usr/src/postgresql; 	awk '$1 == "#define" && $2 == "DEFAULT_PGSOCKET_DIR" && $3 == "\"/tmp\"" { $3 = "\"/run/postgresql\""; print; next } { print }' src/include/pg_config_manual.h > src/include/pg_config_manual.h.new; 	grep '/run/postgresql' src/include/pg_config_manual.h.new; 	mv src/include/pg_config_manual.h.new src/include/pg_config_manual.h; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 		export LLVM_CONFIG="/usr/lib/llvm22/bin/llvm-config"; 	export CLANG=clang-22; 		./configure 		--enable-option-checking=fatal 		--build="$gnuArch" 		--enable-integer-datetimes 		--enable-tap-tests 		--disable-rpath 		--with-uuid=e2fs 		--with-pgport=5432 		--with-system-tzdata=/usr/share/zoneinfo 		--prefix=/usr/local 		--with-includes=/usr/local/include 		--with-libraries=/usr/local/lib 		--with-gssapi 		--with-icu 		--with-ldap 		--with-libcurl 		--with-liburing 		--with-libxml 		--with-libxslt 		--with-llvm 		--with-lz4 		--with-openssl 		--with-perl 		--with-python 		--with-tcl 		--with-zstd 	; 	make -j "$(nproc)" world-bin; 	make install-world-bin; 	make -C contrib install; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 			| grep -v -e perl -e python -e tcl 	)"; 	apk add --no-cache --virtual .postgresql-rundeps 		$runDeps 		bash 		tzdata 		zstd 		icu-data-full 		$([ "$(apk --print-arch)" != 'ppc64le' ] && echo 'nss_wrapper') 	; 	apk del --no-network .build-deps; 	cd /; 	rm -rf 		/usr/src/postgresql 		/usr/local/share/doc 		/usr/local/share/man 	; 		postgres --version # buildkit
# Tue, 08 Dec 2026 01:36:23 GMT
RUN set -eux; 	cp -v /usr/local/share/postgresql/postgresql.conf.sample /usr/local/share/postgresql/postgresql.conf.sample.orig; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/local/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/local/share/postgresql/postgresql.conf.sample # buildkit
# Tue, 08 Dec 2026 01:36:23 GMT
ENV PGDATA=/var/lib/postgresql/19/docker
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
	-	`sha256:bbbd9a2247710d6d877faf0dc146019901aef9271f5acb2dfc6fd59a9f3d0916`  
		Last Modified: Thu, 05 Nov 2026 18:00:37 GMT  
		Size: 3.6 MB (3558401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8065a3c1afb65e22cf93ba296aeffba4624cd2c62152e792f1d0137e9bf4ae9d`  
		Last Modified: Tue, 08 Dec 2026 01:36:36 GMT  
		Size: 998.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:62fe1d86856d34edc222db17160950d3844c96c1b9c18c72bce6bec007d838bb`  
		Last Modified: Tue, 08 Dec 2026 01:36:36 GMT  
		Size: 865.4 KB (865393 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2ef5cfb56622206f2de3c1e186d19ee6e054afc1611d95bd7f6c404a667fb2e0`  
		Last Modified: Tue, 08 Dec 2026 01:36:36 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9764d8ba1510fce496b28cfc9b8fa8b09729a8ae393946b36772b851ce4a6fd4`  
		Last Modified: Tue, 08 Dec 2026 01:36:39 GMT  
		Size: 117.9 MB (117861111 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9711602c3a7951082ca5d013389f0522f4f8de4a6cbe86d7690d9897086372a0`  
		Last Modified: Tue, 08 Dec 2026 01:36:37 GMT  
		Size: 21.2 KB (21195 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bffe2e812aa97fd161d5ca3a6d671236f376ac50568724ac63df8de1ce063584`  
		Last Modified: Tue, 08 Dec 2026 01:36:37 GMT  
		Size: 6.1 KB (6105 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:be327e14fc832ebd5d9d749a93e3c6b058c8b0e5536fde78c170c5dda8d5fb22`  
		Last Modified: Tue, 08 Dec 2026 01:36:38 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:19-alpine3.24` - unknown; unknown

```console
$ docker pull postgres@sha256:c66098d7cf05f5522e639bec02052cd96c427042cfdc5e920ce092ab616878e6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **38.3 KB (38335 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6b40d89d50ee6fa0d41ed86f77c4f7de745a32a1da482df67945a6804a763acc`

```dockerfile
```

-	Layers:
	-	`sha256:34414765ea6021e8a6d6d2a05749e35cca099f25a12e288e8bb7a262007ac4a9`  
		Last Modified: Tue, 08 Dec 2026 01:36:36 GMT  
		Size: 38.3 KB (38335 bytes)  
		MIME: application/vnd.in-toto+json

### `postgres:19-alpine3.24` - linux; arm variant v7

```console
$ docker pull postgres@sha256:9e81eba7332855da24e80e903b1408d93fe2a1e51a3597f250f8b60e31ebb168
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **115.5 MB (115451284 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ce82ef4d46698214ca3c698023f66bb4b26243298ccade7642e82ab2ab74200e`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["postgres"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:33 GMT
ADD alpine-minirootfs-3.24.4-armv7.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:33 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 01:45:41 GMT
RUN set -eux; 	addgroup -g 70 -S postgres; 	adduser -u 70 -S -D -G postgres -H -h /var/lib/postgresql -s /bin/sh postgres; 		install --verbose --directory --owner postgres --group postgres --mode 1777 /var/lib/postgresql; 		install --verbose --directory --owner postgres --group postgres --mode 3777 /run/postgresql # buildkit
# Tue, 08 Dec 2026 01:45:43 GMT
ENV GOSU_VERSION=1.20
# Tue, 08 Dec 2026 01:45:43 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 01:45:43 GMT
ENV LANG=en_US.utf8
# Tue, 08 Dec 2026 01:45:44 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Tue, 08 Dec 2026 01:45:44 GMT
ENV PG_MAJOR=19
# Tue, 08 Dec 2026 01:45:44 GMT
ENV PG_VERSION=19.0
# Tue, 08 Dec 2026 01:45:44 GMT
ENV PG_SHA256=a89fd70efbad6a08c7dbed8d4872e3af30170d9e5ca9dc7906523be95b4e692d
# Tue, 08 Dec 2026 01:45:44 GMT
ENV DOCKER_PG_LLVM_DEPS=llvm22-dev 		clang22
# Tue, 08 Dec 2026 01:48:49 GMT
RUN set -eux; 		wget -O postgresql.tar.bz2 "https://ftp.postgresql.org/pub/source/v$PG_VERSION/postgresql-$PG_VERSION.tar.bz2"; 	echo "$PG_SHA256 *postgresql.tar.bz2" | sha256sum -c -; 	mkdir -p /usr/src/postgresql; 	tar 		--extract 		--file postgresql.tar.bz2 		--directory /usr/src/postgresql 		--strip-components 1 	; 	rm postgresql.tar.bz2; 		apk add --no-cache --virtual .build-deps 		$DOCKER_PG_LLVM_DEPS 		bison 		coreutils 		dpkg-dev dpkg 		flex 		g++ 		gcc 		krb5-dev 		libc-dev 		libedit-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		openldap-dev 		openssl-dev 		perl-dev 		perl-ipc-run 		perl-utils 		python3-dev 		tcl-dev 		util-linux-dev 		zlib-dev 		icu-dev 		lz4-dev 		zstd-dev 		curl-dev 		liburing-dev 	; 		cd /usr/src/postgresql; 	awk '$1 == "#define" && $2 == "DEFAULT_PGSOCKET_DIR" && $3 == "\"/tmp\"" { $3 = "\"/run/postgresql\""; print; next } { print }' src/include/pg_config_manual.h > src/include/pg_config_manual.h.new; 	grep '/run/postgresql' src/include/pg_config_manual.h.new; 	mv src/include/pg_config_manual.h.new src/include/pg_config_manual.h; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 		export LLVM_CONFIG="/usr/lib/llvm22/bin/llvm-config"; 	export CLANG=clang-22; 		./configure 		--enable-option-checking=fatal 		--build="$gnuArch" 		--enable-integer-datetimes 		--enable-tap-tests 		--disable-rpath 		--with-uuid=e2fs 		--with-pgport=5432 		--with-system-tzdata=/usr/share/zoneinfo 		--prefix=/usr/local 		--with-includes=/usr/local/include 		--with-libraries=/usr/local/lib 		--with-gssapi 		--with-icu 		--with-ldap 		--with-libcurl 		--with-liburing 		--with-libxml 		--with-libxslt 		--with-llvm 		--with-lz4 		--with-openssl 		--with-perl 		--with-python 		--with-tcl 		--with-zstd 	; 	make -j "$(nproc)" world-bin; 	make install-world-bin; 	make -C contrib install; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 			| grep -v -e perl -e python -e tcl 	)"; 	apk add --no-cache --virtual .postgresql-rundeps 		$runDeps 		bash 		tzdata 		zstd 		icu-data-full 		$([ "$(apk --print-arch)" != 'ppc64le' ] && echo 'nss_wrapper') 	; 	apk del --no-network .build-deps; 	cd /; 	rm -rf 		/usr/src/postgresql 		/usr/local/share/doc 		/usr/local/share/man 	; 		postgres --version # buildkit
# Tue, 08 Dec 2026 01:48:49 GMT
RUN set -eux; 	cp -v /usr/local/share/postgresql/postgresql.conf.sample /usr/local/share/postgresql/postgresql.conf.sample.orig; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/local/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/local/share/postgresql/postgresql.conf.sample # buildkit
# Tue, 08 Dec 2026 01:48:49 GMT
ENV PGDATA=/var/lib/postgresql/19/docker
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
	-	`sha256:65a28aac190acedef9641ef1fe0a534d87761f771c07944b54d40fcab2536913`  
		Last Modified: Thu, 05 Nov 2026 18:00:41 GMT  
		Size: 3.3 MB (3267733 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:09c56fbddbc6e549ce2574f262a13ccb70fa95982256513c28fa8852ee85bde7`  
		Last Modified: Tue, 08 Dec 2026 01:49:04 GMT  
		Size: 996.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a1c5860f6ddf2fb5cf190d1c051e675b866d4bafab568d2095566cff16de7b73`  
		Last Modified: Tue, 08 Dec 2026 01:49:04 GMT  
		Size: 865.4 KB (865409 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f25832c07309b71273e31a8c65ade6f63729410d1d945e6ae8e86a4c463ff06`  
		Last Modified: Tue, 08 Dec 2026 01:49:04 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:54203e3c4974902eb5fd7f5de2b37db4b5f7052d22fd51a7b9df5e35f86b97be`  
		Last Modified: Tue, 08 Dec 2026 01:49:07 GMT  
		Size: 111.3 MB (111289549 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4b58165fb70db1d6c915e5626bb69a431fd608190bb33474097b7d9b60a22a61`  
		Last Modified: Tue, 08 Dec 2026 01:49:05 GMT  
		Size: 21.2 KB (21192 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:28b46327021f383503c4407aefb8d1e9f278410f1eb31ad61d89c80049c6ccc8`  
		Last Modified: Tue, 08 Dec 2026 01:49:05 GMT  
		Size: 6.1 KB (6105 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:64a59a133ca794bf9508a0b8ae572030aef3b4810a311606fc8afbfd08188449`  
		Last Modified: Tue, 08 Dec 2026 01:49:05 GMT  
		Size: 184.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:19-alpine3.24` - unknown; unknown

```console
$ docker pull postgres@sha256:4ab77e957e870cf9dfb6ea7e2a8da233725a575cc32dab12d2c2f645fb75e6c5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **654.3 KB (654272 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a6d629056983a80fcfefd607a1dd7f9cbfbf27d2a0ef32d127042b81ce1c73cc`

```dockerfile
```

-	Layers:
	-	`sha256:17164c5b1e990c5e0ade5c4e7571b51835091cce55edeb237618bbd2a3eae2e9`  
		Last Modified: Tue, 08 Dec 2026 01:49:04 GMT  
		Size: 615.7 KB (615722 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:58a9727c6a1213c4d65b32420acf1462dcb048a3296b74d54a1bd1aa7f7d54ee`  
		Last Modified: Tue, 08 Dec 2026 01:49:04 GMT  
		Size: 38.5 KB (38550 bytes)  
		MIME: application/vnd.in-toto+json

### `postgres:19-alpine3.24` - linux; arm64 variant v8

```console
$ docker pull postgres@sha256:65e591e92e9c3a7e130cb32dabffd8118c7d8a4052a8e81582bafe185ab00d03
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **124.5 MB (124547628 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:da4aa1b31e7732a57cec77d1f65a9609a85b8918ed7d66c34ada83e3485f5831`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["postgres"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:31 GMT
ADD alpine-minirootfs-3.24.4-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:31 GMT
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
ENV PG_MAJOR=19
# Tue, 08 Dec 2026 01:22:34 GMT
ENV PG_VERSION=19.0
# Tue, 08 Dec 2026 01:22:34 GMT
ENV PG_SHA256=a89fd70efbad6a08c7dbed8d4872e3af30170d9e5ca9dc7906523be95b4e692d
# Tue, 08 Dec 2026 01:22:34 GMT
ENV DOCKER_PG_LLVM_DEPS=llvm22-dev 		clang22
# Tue, 08 Dec 2026 01:25:04 GMT
RUN set -eux; 		wget -O postgresql.tar.bz2 "https://ftp.postgresql.org/pub/source/v$PG_VERSION/postgresql-$PG_VERSION.tar.bz2"; 	echo "$PG_SHA256 *postgresql.tar.bz2" | sha256sum -c -; 	mkdir -p /usr/src/postgresql; 	tar 		--extract 		--file postgresql.tar.bz2 		--directory /usr/src/postgresql 		--strip-components 1 	; 	rm postgresql.tar.bz2; 		apk add --no-cache --virtual .build-deps 		$DOCKER_PG_LLVM_DEPS 		bison 		coreutils 		dpkg-dev dpkg 		flex 		g++ 		gcc 		krb5-dev 		libc-dev 		libedit-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		openldap-dev 		openssl-dev 		perl-dev 		perl-ipc-run 		perl-utils 		python3-dev 		tcl-dev 		util-linux-dev 		zlib-dev 		icu-dev 		lz4-dev 		zstd-dev 		curl-dev 		liburing-dev 	; 		cd /usr/src/postgresql; 	awk '$1 == "#define" && $2 == "DEFAULT_PGSOCKET_DIR" && $3 == "\"/tmp\"" { $3 = "\"/run/postgresql\""; print; next } { print }' src/include/pg_config_manual.h > src/include/pg_config_manual.h.new; 	grep '/run/postgresql' src/include/pg_config_manual.h.new; 	mv src/include/pg_config_manual.h.new src/include/pg_config_manual.h; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 		export LLVM_CONFIG="/usr/lib/llvm22/bin/llvm-config"; 	export CLANG=clang-22; 		./configure 		--enable-option-checking=fatal 		--build="$gnuArch" 		--enable-integer-datetimes 		--enable-tap-tests 		--disable-rpath 		--with-uuid=e2fs 		--with-pgport=5432 		--with-system-tzdata=/usr/share/zoneinfo 		--prefix=/usr/local 		--with-includes=/usr/local/include 		--with-libraries=/usr/local/lib 		--with-gssapi 		--with-icu 		--with-ldap 		--with-libcurl 		--with-liburing 		--with-libxml 		--with-libxslt 		--with-llvm 		--with-lz4 		--with-openssl 		--with-perl 		--with-python 		--with-tcl 		--with-zstd 	; 	make -j "$(nproc)" world-bin; 	make install-world-bin; 	make -C contrib install; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 			| grep -v -e perl -e python -e tcl 	)"; 	apk add --no-cache --virtual .postgresql-rundeps 		$runDeps 		bash 		tzdata 		zstd 		icu-data-full 		$([ "$(apk --print-arch)" != 'ppc64le' ] && echo 'nss_wrapper') 	; 	apk del --no-network .build-deps; 	cd /; 	rm -rf 		/usr/src/postgresql 		/usr/local/share/doc 		/usr/local/share/man 	; 		postgres --version # buildkit
# Tue, 08 Dec 2026 01:25:04 GMT
RUN set -eux; 	cp -v /usr/local/share/postgresql/postgresql.conf.sample /usr/local/share/postgresql/postgresql.conf.sample.orig; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/local/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/local/share/postgresql/postgresql.conf.sample # buildkit
# Tue, 08 Dec 2026 01:25:04 GMT
ENV PGDATA=/var/lib/postgresql/19/docker
# Tue, 08 Dec 2026 01:25:04 GMT
VOLUME [/var/lib/postgresql]
# Tue, 08 Dec 2026 01:25:04 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 01:25:04 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Tue, 08 Dec 2026 01:25:04 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 01:25:04 GMT
STOPSIGNAL SIGINT
# Tue, 08 Dec 2026 01:25:04 GMT
EXPOSE map[5432/tcp:{}]
# Tue, 08 Dec 2026 01:25:04 GMT
CMD ["postgres"]
```

-	Layers:
	-	`sha256:b90627b8f4292fd3cb63f0f27f0b11c37f04ba88ef3b78d4948ea0ace18c85e9`  
		Last Modified: Thu, 05 Nov 2026 18:00:38 GMT  
		Size: 4.2 MB (4190595 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9f86fae96f8c65f7a92e3f3dd342cf2ced1459de9d7954f0048da09090f4e34`  
		Last Modified: Tue, 08 Dec 2026 01:25:20 GMT  
		Size: 998.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c19b2289fbaad058d4aeb48e2eb8df152060acf62e01b4fbc200d60d3769b34e`  
		Last Modified: Tue, 08 Dec 2026 01:25:20 GMT  
		Size: 852.8 KB (852816 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a4f053145be2fc8c63c968d3dd454434eb450da8e22493582ec9bc6e8ec06fda`  
		Last Modified: Tue, 08 Dec 2026 01:25:20 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:17ed3aacf20009a8256617e07a7156dad1cdf3c5ace81422d9548daa29ff1a7a`  
		Last Modified: Tue, 08 Dec 2026 01:25:23 GMT  
		Size: 119.5 MB (119475626 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:37cc17fa01def5eef9d7a286a23e5d572082f1f045a1459d4162a78bac9ff2b2`  
		Last Modified: Tue, 08 Dec 2026 01:25:21 GMT  
		Size: 21.2 KB (21192 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b13a1fe11177c515b5743051783602b5fd1b7584d22d7a545ccbfd13943435b3`  
		Last Modified: Tue, 08 Dec 2026 01:25:22 GMT  
		Size: 6.1 KB (6103 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:529d038990877ab8c12a6157c8b50cb2a7208758ba539117be3108985422778a`  
		Last Modified: Tue, 08 Dec 2026 01:25:22 GMT  
		Size: 182.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:19-alpine3.24` - unknown; unknown

```console
$ docker pull postgres@sha256:de08b2866229405e9d40d444166cc98775f11149714ab99d70ba8f63d24de528
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **654.3 KB (654318 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d5b74e46653fa1da023af7b70b37ee340e63cafed9989610cf2f341b04e403b6`

```dockerfile
```

-	Layers:
	-	`sha256:dd3cfc8cc6bf0206858cb52d607d21d0e129db5e6a7b226d93eca0c6e4dda8b6`  
		Last Modified: Tue, 08 Dec 2026 01:25:20 GMT  
		Size: 615.7 KB (615738 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:51ada62f18dcfa1c11ac845dce6cab67d5a0a9410a22bd7a4e441f27a7cde8b7`  
		Last Modified: Tue, 08 Dec 2026 01:25:20 GMT  
		Size: 38.6 KB (38580 bytes)  
		MIME: application/vnd.in-toto+json

### `postgres:19-alpine3.24` - linux; 386

```console
$ docker pull postgres@sha256:2465f4ba81e37ea8d95fe74cd57401131bf86654c33b35d8e4879bd0b0bd1227
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **133.4 MB (133362524 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dd3fab7e44692a59419ad6d27655197da736b8e173884c35871999491579b41b`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["postgres"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:36 GMT
ADD alpine-minirootfs-3.24.4-x86.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:36 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 01:23:51 GMT
RUN set -eux; 	addgroup -g 70 -S postgres; 	adduser -u 70 -S -D -G postgres -H -h /var/lib/postgresql -s /bin/sh postgres; 		install --verbose --directory --owner postgres --group postgres --mode 1777 /var/lib/postgresql; 		install --verbose --directory --owner postgres --group postgres --mode 3777 /run/postgresql # buildkit
# Tue, 08 Dec 2026 01:23:54 GMT
ENV GOSU_VERSION=1.20
# Tue, 08 Dec 2026 01:23:54 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 01:23:54 GMT
ENV LANG=en_US.utf8
# Tue, 08 Dec 2026 01:23:54 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Tue, 08 Dec 2026 01:23:54 GMT
ENV PG_MAJOR=19
# Tue, 08 Dec 2026 01:23:54 GMT
ENV PG_VERSION=19.0
# Tue, 08 Dec 2026 01:23:54 GMT
ENV PG_SHA256=a89fd70efbad6a08c7dbed8d4872e3af30170d9e5ca9dc7906523be95b4e692d
# Tue, 08 Dec 2026 01:23:54 GMT
ENV DOCKER_PG_LLVM_DEPS=llvm22-dev 		clang22
# Tue, 08 Dec 2026 01:26:52 GMT
RUN set -eux; 		wget -O postgresql.tar.bz2 "https://ftp.postgresql.org/pub/source/v$PG_VERSION/postgresql-$PG_VERSION.tar.bz2"; 	echo "$PG_SHA256 *postgresql.tar.bz2" | sha256sum -c -; 	mkdir -p /usr/src/postgresql; 	tar 		--extract 		--file postgresql.tar.bz2 		--directory /usr/src/postgresql 		--strip-components 1 	; 	rm postgresql.tar.bz2; 		apk add --no-cache --virtual .build-deps 		$DOCKER_PG_LLVM_DEPS 		bison 		coreutils 		dpkg-dev dpkg 		flex 		g++ 		gcc 		krb5-dev 		libc-dev 		libedit-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		openldap-dev 		openssl-dev 		perl-dev 		perl-ipc-run 		perl-utils 		python3-dev 		tcl-dev 		util-linux-dev 		zlib-dev 		icu-dev 		lz4-dev 		zstd-dev 		curl-dev 		liburing-dev 	; 		cd /usr/src/postgresql; 	awk '$1 == "#define" && $2 == "DEFAULT_PGSOCKET_DIR" && $3 == "\"/tmp\"" { $3 = "\"/run/postgresql\""; print; next } { print }' src/include/pg_config_manual.h > src/include/pg_config_manual.h.new; 	grep '/run/postgresql' src/include/pg_config_manual.h.new; 	mv src/include/pg_config_manual.h.new src/include/pg_config_manual.h; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 		export LLVM_CONFIG="/usr/lib/llvm22/bin/llvm-config"; 	export CLANG=clang-22; 		./configure 		--enable-option-checking=fatal 		--build="$gnuArch" 		--enable-integer-datetimes 		--enable-tap-tests 		--disable-rpath 		--with-uuid=e2fs 		--with-pgport=5432 		--with-system-tzdata=/usr/share/zoneinfo 		--prefix=/usr/local 		--with-includes=/usr/local/include 		--with-libraries=/usr/local/lib 		--with-gssapi 		--with-icu 		--with-ldap 		--with-libcurl 		--with-liburing 		--with-libxml 		--with-libxslt 		--with-llvm 		--with-lz4 		--with-openssl 		--with-perl 		--with-python 		--with-tcl 		--with-zstd 	; 	make -j "$(nproc)" world-bin; 	make install-world-bin; 	make -C contrib install; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 			| grep -v -e perl -e python -e tcl 	)"; 	apk add --no-cache --virtual .postgresql-rundeps 		$runDeps 		bash 		tzdata 		zstd 		icu-data-full 		$([ "$(apk --print-arch)" != 'ppc64le' ] && echo 'nss_wrapper') 	; 	apk del --no-network .build-deps; 	cd /; 	rm -rf 		/usr/src/postgresql 		/usr/local/share/doc 		/usr/local/share/man 	; 		postgres --version # buildkit
# Tue, 08 Dec 2026 01:26:52 GMT
RUN set -eux; 	cp -v /usr/local/share/postgresql/postgresql.conf.sample /usr/local/share/postgresql/postgresql.conf.sample.orig; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/local/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/local/share/postgresql/postgresql.conf.sample # buildkit
# Tue, 08 Dec 2026 01:26:52 GMT
ENV PGDATA=/var/lib/postgresql/19/docker
# Tue, 08 Dec 2026 01:26:52 GMT
VOLUME [/var/lib/postgresql]
# Tue, 08 Dec 2026 01:26:52 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 01:26:52 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Tue, 08 Dec 2026 01:26:52 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 01:26:52 GMT
STOPSIGNAL SIGINT
# Tue, 08 Dec 2026 01:26:52 GMT
EXPOSE map[5432/tcp:{}]
# Tue, 08 Dec 2026 01:26:52 GMT
CMD ["postgres"]
```

-	Layers:
	-	`sha256:06411751d8457a2918efa7465118355ef368f933fb66e52d872db258f1e92e7e`  
		Last Modified: Thu, 05 Nov 2026 18:00:44 GMT  
		Size: 3.7 MB (3680361 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3fb60e83738b2f21e00b10aaa21df6e7b3702b1a2f49b5e6346fbff9470f7325`  
		Last Modified: Tue, 08 Dec 2026 01:27:11 GMT  
		Size: 996.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1731895465227c0b46c6074da61bb3713227bfcd63076377621c02888163bad2`  
		Last Modified: Tue, 08 Dec 2026 01:27:11 GMT  
		Size: 869.8 KB (869818 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:68c571e3338629350d7add26ff7bc6f268433051c368b51bd1e1b92690261a8f`  
		Last Modified: Tue, 08 Dec 2026 01:27:11 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:791c8b6b0790eb791985cd41137c107c8373d4d831235f4f7f4a6b0a810f5380`  
		Last Modified: Tue, 08 Dec 2026 01:27:16 GMT  
		Size: 128.8 MB (128783750 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ae2a6647a6b8c962337834ccfccc44a24b33c2ebfe1968df2a627d3efafd216d`  
		Last Modified: Tue, 08 Dec 2026 01:27:12 GMT  
		Size: 21.2 KB (21194 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:84347eab8454df350936d45e88d2377daf5bfba0c8344cf66c7bb5ab26225788`  
		Last Modified: Tue, 08 Dec 2026 01:27:12 GMT  
		Size: 6.1 KB (6105 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5813c021e62858b84461da8817303c2087664623f7710448475aa882398ba7ae`  
		Last Modified: Tue, 08 Dec 2026 01:27:12 GMT  
		Size: 184.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:19-alpine3.24` - unknown; unknown

```console
$ docker pull postgres@sha256:cbd9e49e7eefde9158ce02e61f377c5ca53a3184c005126c37e279ab100dcd0d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **654.7 KB (654700 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:aec2285230c780ea5af976f13eed75b4f5a09adea9d3199e766f8ab6e6f6c8bc`

```dockerfile
```

-	Layers:
	-	`sha256:bc29eccc10a0f569f995df86b18a0dfd8cf2c4abbd4df57846dfb0127d3a271c`  
		Last Modified: Tue, 08 Dec 2026 01:27:11 GMT  
		Size: 616.3 KB (616324 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c88a99a609b657f51bcaf7204e4c2b9a6b684555c4c1c73ddfa30389fad3ae81`  
		Last Modified: Tue, 08 Dec 2026 01:27:11 GMT  
		Size: 38.4 KB (38376 bytes)  
		MIME: application/vnd.in-toto+json

### `postgres:19-alpine3.24` - linux; ppc64le

```console
$ docker pull postgres@sha256:0124be5663cb1682f0388b717b8657092877aef194220a31e0d1fc763cd62175
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **129.1 MB (129097822 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8570e4e147a13f07c9181da38d5d33daadf250055ab5f6c14dc0d78d40a88781`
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
# Tue, 08 Dec 2026 05:07:41 GMT
ENV LANG=en_US.utf8
# Tue, 08 Dec 2026 05:07:41 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Tue, 08 Dec 2026 05:07:41 GMT
ENV PG_MAJOR=19
# Tue, 08 Dec 2026 05:07:41 GMT
ENV PG_VERSION=19.0
# Tue, 08 Dec 2026 05:07:41 GMT
ENV PG_SHA256=a89fd70efbad6a08c7dbed8d4872e3af30170d9e5ca9dc7906523be95b4e692d
# Tue, 08 Dec 2026 05:07:41 GMT
ENV DOCKER_PG_LLVM_DEPS=llvm22-dev 		clang22
# Tue, 08 Dec 2026 05:12:02 GMT
RUN set -eux; 		wget -O postgresql.tar.bz2 "https://ftp.postgresql.org/pub/source/v$PG_VERSION/postgresql-$PG_VERSION.tar.bz2"; 	echo "$PG_SHA256 *postgresql.tar.bz2" | sha256sum -c -; 	mkdir -p /usr/src/postgresql; 	tar 		--extract 		--file postgresql.tar.bz2 		--directory /usr/src/postgresql 		--strip-components 1 	; 	rm postgresql.tar.bz2; 		apk add --no-cache --virtual .build-deps 		$DOCKER_PG_LLVM_DEPS 		bison 		coreutils 		dpkg-dev dpkg 		flex 		g++ 		gcc 		krb5-dev 		libc-dev 		libedit-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		openldap-dev 		openssl-dev 		perl-dev 		perl-ipc-run 		perl-utils 		python3-dev 		tcl-dev 		util-linux-dev 		zlib-dev 		icu-dev 		lz4-dev 		zstd-dev 		curl-dev 		liburing-dev 	; 		cd /usr/src/postgresql; 	awk '$1 == "#define" && $2 == "DEFAULT_PGSOCKET_DIR" && $3 == "\"/tmp\"" { $3 = "\"/run/postgresql\""; print; next } { print }' src/include/pg_config_manual.h > src/include/pg_config_manual.h.new; 	grep '/run/postgresql' src/include/pg_config_manual.h.new; 	mv src/include/pg_config_manual.h.new src/include/pg_config_manual.h; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 		export LLVM_CONFIG="/usr/lib/llvm22/bin/llvm-config"; 	export CLANG=clang-22; 		./configure 		--enable-option-checking=fatal 		--build="$gnuArch" 		--enable-integer-datetimes 		--enable-tap-tests 		--disable-rpath 		--with-uuid=e2fs 		--with-pgport=5432 		--with-system-tzdata=/usr/share/zoneinfo 		--prefix=/usr/local 		--with-includes=/usr/local/include 		--with-libraries=/usr/local/lib 		--with-gssapi 		--with-icu 		--with-ldap 		--with-libcurl 		--with-liburing 		--with-libxml 		--with-libxslt 		--with-llvm 		--with-lz4 		--with-openssl 		--with-perl 		--with-python 		--with-tcl 		--with-zstd 	; 	make -j "$(nproc)" world-bin; 	make install-world-bin; 	make -C contrib install; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 			| grep -v -e perl -e python -e tcl 	)"; 	apk add --no-cache --virtual .postgresql-rundeps 		$runDeps 		bash 		tzdata 		zstd 		icu-data-full 		$([ "$(apk --print-arch)" != 'ppc64le' ] && echo 'nss_wrapper') 	; 	apk del --no-network .build-deps; 	cd /; 	rm -rf 		/usr/src/postgresql 		/usr/local/share/doc 		/usr/local/share/man 	; 		postgres --version # buildkit
# Tue, 08 Dec 2026 05:12:02 GMT
RUN set -eux; 	cp -v /usr/local/share/postgresql/postgresql.conf.sample /usr/local/share/postgresql/postgresql.conf.sample.orig; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/local/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/local/share/postgresql/postgresql.conf.sample # buildkit
# Tue, 08 Dec 2026 05:12:02 GMT
ENV PGDATA=/var/lib/postgresql/19/docker
# Tue, 08 Dec 2026 05:12:02 GMT
VOLUME [/var/lib/postgresql]
# Tue, 08 Dec 2026 05:12:03 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 05:12:03 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Tue, 08 Dec 2026 05:12:03 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 05:12:03 GMT
STOPSIGNAL SIGINT
# Tue, 08 Dec 2026 05:12:03 GMT
EXPOSE map[5432/tcp:{}]
# Tue, 08 Dec 2026 05:12:03 GMT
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
	-	`sha256:f06518ccfdced2174dfb0e3202085f4ab35302cb165f9bfcc760307957d1badf`  
		Last Modified: Tue, 08 Dec 2026 05:12:39 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7aea6fc2ab020b5cc74b214f87620f2c62b4118540f6f895466a424583fc1f94`  
		Last Modified: Tue, 08 Dec 2026 05:12:43 GMT  
		Size: 124.4 MB (124389302 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3ad9e40f786cc60db062daf9b896972ecba9bcf51cfd9c40ad07758aa508af95`  
		Last Modified: Tue, 08 Dec 2026 05:12:41 GMT  
		Size: 21.2 KB (21199 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8951a2deb4704a8e9d69f7d7a3f9bee72f2c8bdb30cb91dc60688d6c0bfa5431`  
		Last Modified: Tue, 08 Dec 2026 05:12:41 GMT  
		Size: 6.1 KB (6107 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d8778a1bbf44369f1fa2aa1d1d3749d0f0d22c06b1601e8ba1d6026d6189bdff`  
		Last Modified: Tue, 08 Dec 2026 05:12:41 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:19-alpine3.24` - unknown; unknown

```console
$ docker pull postgres@sha256:61c6898f5cf5629a33b6e41636c3144de778e58c8866872347525a94fc319a7f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **652.5 KB (652520 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2db782483001d4659ccdd53983aec3d1f09148f84faf7ff8085ba3a321083604`

```dockerfile
```

-	Layers:
	-	`sha256:b40a17143b21fc3bf10746cb1453de2dafaafb39071c4716e44537e5b5064b10`  
		Last Modified: Tue, 08 Dec 2026 05:12:40 GMT  
		Size: 614.1 KB (614059 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6892bec4b4b2d48eee563b693e8a8f1b98cd52fac203b7ede83b744b67269e9a`  
		Last Modified: Tue, 08 Dec 2026 05:12:39 GMT  
		Size: 38.5 KB (38461 bytes)  
		MIME: application/vnd.in-toto+json

### `postgres:19-alpine3.24` - linux; riscv64

```console
$ docker pull postgres@sha256:334859b177f67c7558d2fe3aa9a23464b8773db19e3ecd8b4466f0a5c56d79ed
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **129.0 MB (129039912 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cfc4deb17994225d362eb634ef7b824da568da4372912c414d2a55872e3c9dd0`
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
# Sat, 21 Nov 2026 14:21:24 GMT
ENV LANG=en_US.utf8
# Thu, 10 Dec 2026 13:51:20 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Thu, 10 Dec 2026 13:51:20 GMT
ENV PG_MAJOR=19
# Thu, 10 Dec 2026 13:51:20 GMT
ENV PG_VERSION=19.0
# Thu, 10 Dec 2026 13:51:20 GMT
ENV PG_SHA256=a89fd70efbad6a08c7dbed8d4872e3af30170d9e5ca9dc7906523be95b4e692d
# Thu, 10 Dec 2026 13:51:20 GMT
ENV DOCKER_PG_LLVM_DEPS=llvm22-dev 		clang22
# Thu, 10 Dec 2026 14:46:22 GMT
RUN set -eux; 		wget -O postgresql.tar.bz2 "https://ftp.postgresql.org/pub/source/v$PG_VERSION/postgresql-$PG_VERSION.tar.bz2"; 	echo "$PG_SHA256 *postgresql.tar.bz2" | sha256sum -c -; 	mkdir -p /usr/src/postgresql; 	tar 		--extract 		--file postgresql.tar.bz2 		--directory /usr/src/postgresql 		--strip-components 1 	; 	rm postgresql.tar.bz2; 		apk add --no-cache --virtual .build-deps 		$DOCKER_PG_LLVM_DEPS 		bison 		coreutils 		dpkg-dev dpkg 		flex 		g++ 		gcc 		krb5-dev 		libc-dev 		libedit-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		openldap-dev 		openssl-dev 		perl-dev 		perl-ipc-run 		perl-utils 		python3-dev 		tcl-dev 		util-linux-dev 		zlib-dev 		icu-dev 		lz4-dev 		zstd-dev 		curl-dev 		liburing-dev 	; 		cd /usr/src/postgresql; 	awk '$1 == "#define" && $2 == "DEFAULT_PGSOCKET_DIR" && $3 == "\"/tmp\"" { $3 = "\"/run/postgresql\""; print; next } { print }' src/include/pg_config_manual.h > src/include/pg_config_manual.h.new; 	grep '/run/postgresql' src/include/pg_config_manual.h.new; 	mv src/include/pg_config_manual.h.new src/include/pg_config_manual.h; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 		export LLVM_CONFIG="/usr/lib/llvm22/bin/llvm-config"; 	export CLANG=clang-22; 		./configure 		--enable-option-checking=fatal 		--build="$gnuArch" 		--enable-integer-datetimes 		--enable-tap-tests 		--disable-rpath 		--with-uuid=e2fs 		--with-pgport=5432 		--with-system-tzdata=/usr/share/zoneinfo 		--prefix=/usr/local 		--with-includes=/usr/local/include 		--with-libraries=/usr/local/lib 		--with-gssapi 		--with-icu 		--with-ldap 		--with-libcurl 		--with-liburing 		--with-libxml 		--with-libxslt 		--with-llvm 		--with-lz4 		--with-openssl 		--with-perl 		--with-python 		--with-tcl 		--with-zstd 	; 	make -j "$(nproc)" world-bin; 	make install-world-bin; 	make -C contrib install; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 			| grep -v -e perl -e python -e tcl 	)"; 	apk add --no-cache --virtual .postgresql-rundeps 		$runDeps 		bash 		tzdata 		zstd 		icu-data-full 		$([ "$(apk --print-arch)" != 'ppc64le' ] && echo 'nss_wrapper') 	; 	apk del --no-network .build-deps; 	cd /; 	rm -rf 		/usr/src/postgresql 		/usr/local/share/doc 		/usr/local/share/man 	; 		postgres --version # buildkit
# Thu, 10 Dec 2026 14:46:22 GMT
RUN set -eux; 	cp -v /usr/local/share/postgresql/postgresql.conf.sample /usr/local/share/postgresql/postgresql.conf.sample.orig; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/local/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/local/share/postgresql/postgresql.conf.sample # buildkit
# Thu, 10 Dec 2026 14:46:22 GMT
ENV PGDATA=/var/lib/postgresql/19/docker
# Thu, 10 Dec 2026 14:46:22 GMT
VOLUME [/var/lib/postgresql]
# Thu, 10 Dec 2026 14:46:23 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Thu, 10 Dec 2026 14:46:23 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Thu, 10 Dec 2026 14:46:23 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 10 Dec 2026 14:46:23 GMT
STOPSIGNAL SIGINT
# Thu, 10 Dec 2026 14:46:23 GMT
EXPOSE map[5432/tcp:{}]
# Thu, 10 Dec 2026 14:46:23 GMT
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
	-	`sha256:8831f73781d4e381605c1c979f7bcc756a425d9e54d918eb9b1018b914dd4547`  
		Last Modified: Thu, 10 Dec 2026 14:49:43 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5e0ccd2ec6186743949e7f22ec82fe9a48add618af98f185f8a65f6c4c57d0cf`  
		Last Modified: Thu, 10 Dec 2026 14:50:02 GMT  
		Size: 124.6 MB (124585186 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:032d283b34fd546c433a35a1bcb30c2ea86685fb43dc08fa1fc2de4fa0d873a1`  
		Last Modified: Thu, 10 Dec 2026 14:49:43 GMT  
		Size: 21.2 KB (21203 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b782916335cec294875ea3d515cc875cbd3799ab87640c95287538a4c098bbe4`  
		Last Modified: Thu, 10 Dec 2026 14:49:43 GMT  
		Size: 6.1 KB (6108 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:99b0a343e35b008b4f64a314ef3c106cfde21f811d85992dec058998d484ed3b`  
		Last Modified: Thu, 10 Dec 2026 14:49:44 GMT  
		Size: 187.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:19-alpine3.24` - unknown; unknown

```console
$ docker pull postgres@sha256:fb1d8b0048742525a25cef5791d6390bafc6958e3b0d715b9fd11d13e1175bd4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **654.2 KB (654178 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b6af42749d25a85a6dc357814f23d15da445b8788afe794a1a7c8c9472c6ad5d`

```dockerfile
```

-	Layers:
	-	`sha256:00b45321d1c032a164149eafc2ef9698bc09e5716e14be9c29d4f67879973052`  
		Last Modified: Thu, 10 Dec 2026 14:49:43 GMT  
		Size: 615.7 KB (615717 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c6fce871e30a46a8d7b5febe69d1388f36d448321fdc4726d70cea273a92b958`  
		Last Modified: Thu, 10 Dec 2026 14:49:43 GMT  
		Size: 38.5 KB (38461 bytes)  
		MIME: application/vnd.in-toto+json

### `postgres:19-alpine3.24` - linux; s390x

```console
$ docker pull postgres@sha256:e0267514ba54658c744629df7bf3139bac37352b8504c3a3dca03fb6d52727b9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **132.7 MB (132650713 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:68ab115d3b1689a7715f92d15e08fc0f7eb510e5cb827871c73cef20a018077d`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["postgres"]`

```dockerfile
# Thu, 05 Nov 2026 17:59:34 GMT
ADD alpine-minirootfs-3.24.4-s390x.tar.gz / # buildkit
# Thu, 05 Nov 2026 17:59:34 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 02:02:15 GMT
RUN set -eux; 	addgroup -g 70 -S postgres; 	adduser -u 70 -S -D -G postgres -H -h /var/lib/postgresql -s /bin/sh postgres; 		install --verbose --directory --owner postgres --group postgres --mode 1777 /var/lib/postgresql; 		install --verbose --directory --owner postgres --group postgres --mode 3777 /run/postgresql # buildkit
# Tue, 08 Dec 2026 02:02:20 GMT
ENV GOSU_VERSION=1.20
# Tue, 08 Dec 2026 02:02:20 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 02:02:20 GMT
ENV LANG=en_US.utf8
# Tue, 08 Dec 2026 02:02:20 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Tue, 08 Dec 2026 02:02:20 GMT
ENV PG_MAJOR=19
# Tue, 08 Dec 2026 02:02:20 GMT
ENV PG_VERSION=19.0
# Tue, 08 Dec 2026 02:02:20 GMT
ENV PG_SHA256=a89fd70efbad6a08c7dbed8d4872e3af30170d9e5ca9dc7906523be95b4e692d
# Tue, 08 Dec 2026 02:02:20 GMT
ENV DOCKER_PG_LLVM_DEPS=llvm22-dev 		clang22
# Tue, 08 Dec 2026 02:08:01 GMT
RUN set -eux; 		wget -O postgresql.tar.bz2 "https://ftp.postgresql.org/pub/source/v$PG_VERSION/postgresql-$PG_VERSION.tar.bz2"; 	echo "$PG_SHA256 *postgresql.tar.bz2" | sha256sum -c -; 	mkdir -p /usr/src/postgresql; 	tar 		--extract 		--file postgresql.tar.bz2 		--directory /usr/src/postgresql 		--strip-components 1 	; 	rm postgresql.tar.bz2; 		apk add --no-cache --virtual .build-deps 		$DOCKER_PG_LLVM_DEPS 		bison 		coreutils 		dpkg-dev dpkg 		flex 		g++ 		gcc 		krb5-dev 		libc-dev 		libedit-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		openldap-dev 		openssl-dev 		perl-dev 		perl-ipc-run 		perl-utils 		python3-dev 		tcl-dev 		util-linux-dev 		zlib-dev 		icu-dev 		lz4-dev 		zstd-dev 		curl-dev 		liburing-dev 	; 		cd /usr/src/postgresql; 	awk '$1 == "#define" && $2 == "DEFAULT_PGSOCKET_DIR" && $3 == "\"/tmp\"" { $3 = "\"/run/postgresql\""; print; next } { print }' src/include/pg_config_manual.h > src/include/pg_config_manual.h.new; 	grep '/run/postgresql' src/include/pg_config_manual.h.new; 	mv src/include/pg_config_manual.h.new src/include/pg_config_manual.h; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 		export LLVM_CONFIG="/usr/lib/llvm22/bin/llvm-config"; 	export CLANG=clang-22; 		./configure 		--enable-option-checking=fatal 		--build="$gnuArch" 		--enable-integer-datetimes 		--enable-tap-tests 		--disable-rpath 		--with-uuid=e2fs 		--with-pgport=5432 		--with-system-tzdata=/usr/share/zoneinfo 		--prefix=/usr/local 		--with-includes=/usr/local/include 		--with-libraries=/usr/local/lib 		--with-gssapi 		--with-icu 		--with-ldap 		--with-libcurl 		--with-liburing 		--with-libxml 		--with-libxslt 		--with-llvm 		--with-lz4 		--with-openssl 		--with-perl 		--with-python 		--with-tcl 		--with-zstd 	; 	make -j "$(nproc)" world-bin; 	make install-world-bin; 	make -C contrib install; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 			| grep -v -e perl -e python -e tcl 	)"; 	apk add --no-cache --virtual .postgresql-rundeps 		$runDeps 		bash 		tzdata 		zstd 		icu-data-full 		$([ "$(apk --print-arch)" != 'ppc64le' ] && echo 'nss_wrapper') 	; 	apk del --no-network .build-deps; 	cd /; 	rm -rf 		/usr/src/postgresql 		/usr/local/share/doc 		/usr/local/share/man 	; 		postgres --version # buildkit
# Tue, 08 Dec 2026 02:08:03 GMT
RUN set -eux; 	cp -v /usr/local/share/postgresql/postgresql.conf.sample /usr/local/share/postgresql/postgresql.conf.sample.orig; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/local/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/local/share/postgresql/postgresql.conf.sample # buildkit
# Tue, 08 Dec 2026 02:08:03 GMT
ENV PGDATA=/var/lib/postgresql/19/docker
# Tue, 08 Dec 2026 02:08:03 GMT
VOLUME [/var/lib/postgresql]
# Tue, 08 Dec 2026 02:08:04 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 02:08:06 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Tue, 08 Dec 2026 02:08:06 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 02:08:06 GMT
STOPSIGNAL SIGINT
# Tue, 08 Dec 2026 02:08:06 GMT
EXPOSE map[5432/tcp:{}]
# Tue, 08 Dec 2026 02:08:06 GMT
CMD ["postgres"]
```

-	Layers:
	-	`sha256:f6c87f14eed8192c7e7f03f26f84cfe5203d90e32c61d885929f4567d4731497`  
		Last Modified: Thu, 05 Nov 2026 17:59:43 GMT  
		Size: 3.7 MB (3720670 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c0dcf5caa69c8903871562dc2e8bd4684ec629ef8cf1ee0b8c815271791c651c`  
		Last Modified: Tue, 08 Dec 2026 02:09:20 GMT  
		Size: 996.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:355958562e6629fd7d843cc9047bdc4b234804ef89a03843bb6f1c753b06be49`  
		Last Modified: Tue, 08 Dec 2026 02:09:20 GMT  
		Size: 875.3 KB (875343 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7f655fc40a560dd1d02dc6a0ece9663fc916bce16be5f7af3e4edf25e1f3fa2c`  
		Last Modified: Tue, 08 Dec 2026 02:09:20 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bdfe8fae5f374399aa76c685979231cf41fe5e3d0afed13e7b2d53ee06855776`  
		Last Modified: Tue, 08 Dec 2026 02:09:25 GMT  
		Size: 128.0 MB (128026094 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ffd6b09f107b07db53ea55b4a7399903d008f2c56a78dfa71f44c25edf554a68`  
		Last Modified: Tue, 08 Dec 2026 02:09:22 GMT  
		Size: 21.2 KB (21197 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f4cbe11a362163d78316a655ab64619e54498079e03c56fda4ddc949c142caff`  
		Last Modified: Tue, 08 Dec 2026 02:09:22 GMT  
		Size: 6.1 KB (6108 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5d415a426ca4b43719e28565597b969d51ca2d172df5cdac6419f59c3cec17ef`  
		Last Modified: Tue, 08 Dec 2026 02:09:23 GMT  
		Size: 189.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:19-alpine3.24` - unknown; unknown

```console
$ docker pull postgres@sha256:b16c614469bc37219fd2b1bd4d62eee9d3c5b9dd170b2d1bf3421a389098d73e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **654.1 KB (654106 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5c5e8311dad0c1c75e77d46cf2191482af9a6ec1b3483e0a99554975bf32f4a0`

```dockerfile
```

-	Layers:
	-	`sha256:cec13569bf1bc53959d736fe631b3d152bf9a7860974a4d698ee625a42ba7c0d`  
		Last Modified: Tue, 08 Dec 2026 02:09:20 GMT  
		Size: 615.7 KB (615693 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f61e1d68d818d0a8bcf2456a18ba8e9ff5e274c7c31cf7d272294f1050dc59b6`  
		Last Modified: Tue, 08 Dec 2026 02:09:20 GMT  
		Size: 38.4 KB (38413 bytes)  
		MIME: application/vnd.in-toto+json
