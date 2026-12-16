## `postgres:19-alpine3.24`

```console
$ docker pull postgres@sha256:aa5f1dbf672ed8bedc75f350272ce9614808adb0891aeed17ddcc7178b210cb4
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
$ docker pull postgres@sha256:55cf11835db37673ef49e6034fd1806289092fc34743987d56da333a02c3db88
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **126.6 MB (126560633 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8c47dc121ec837ab7d09b217376a2aa677c5340874ef02934a4fa6e6c929ec7e`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["postgres"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:28 GMT
ADD alpine-minirootfs-3.24.4-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:28 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 00:54:53 GMT
RUN set -eux; 	addgroup -g 70 -S postgres; 	adduser -u 70 -S -D -G postgres -H -h /var/lib/postgresql -s /bin/sh postgres; 		install --verbose --directory --owner postgres --group postgres --mode 1777 /var/lib/postgresql; 		install --verbose --directory --owner postgres --group postgres --mode 3777 /run/postgresql # buildkit
# Wed, 16 Dec 2026 00:54:56 GMT
ENV GOSU_VERSION=1.20
# Wed, 16 Dec 2026 00:54:56 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 16 Dec 2026 00:54:56 GMT
ENV LANG=en_US.utf8
# Wed, 16 Dec 2026 00:54:56 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 00:54:56 GMT
ENV PG_MAJOR=19
# Wed, 16 Dec 2026 00:54:56 GMT
ENV PG_VERSION=19.0
# Wed, 16 Dec 2026 00:54:56 GMT
ENV PG_SHA256=a89fd70efbad6a08c7dbed8d4872e3af30170d9e5ca9dc7906523be95b4e692d
# Wed, 16 Dec 2026 00:54:56 GMT
ENV DOCKER_PG_LLVM_DEPS=llvm22-dev 		clang22
# Wed, 16 Dec 2026 00:57:16 GMT
RUN set -eux; 		wget -O postgresql.tar.bz2 "https://ftp.postgresql.org/pub/source/v$PG_VERSION/postgresql-$PG_VERSION.tar.bz2"; 	echo "$PG_SHA256 *postgresql.tar.bz2" | sha256sum -c -; 	mkdir -p /usr/src/postgresql; 	tar 		--extract 		--file postgresql.tar.bz2 		--directory /usr/src/postgresql 		--strip-components 1 	; 	rm postgresql.tar.bz2; 		apk add --no-cache --virtual .build-deps 		$DOCKER_PG_LLVM_DEPS 		bison 		coreutils 		dpkg-dev dpkg 		flex 		g++ 		gcc 		krb5-dev 		libc-dev 		libedit-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		openldap-dev 		openssl-dev 		perl-dev 		perl-ipc-run 		perl-utils 		python3-dev 		tcl-dev 		util-linux-dev 		zlib-dev 		icu-dev 		lz4-dev 		zstd-dev 		curl-dev 		liburing-dev 	; 		cd /usr/src/postgresql; 	awk '$1 == "#define" && $2 == "DEFAULT_PGSOCKET_DIR" && $3 == "\"/tmp\"" { $3 = "\"/run/postgresql\""; print; next } { print }' src/include/pg_config_manual.h > src/include/pg_config_manual.h.new; 	grep '/run/postgresql' src/include/pg_config_manual.h.new; 	mv src/include/pg_config_manual.h.new src/include/pg_config_manual.h; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 		export LLVM_CONFIG="/usr/lib/llvm22/bin/llvm-config"; 	export CLANG=clang-22; 		./configure 		--enable-option-checking=fatal 		--build="$gnuArch" 		--enable-integer-datetimes 		--enable-tap-tests 		--disable-rpath 		--with-uuid=e2fs 		--with-pgport=5432 		--with-system-tzdata=/usr/share/zoneinfo 		--prefix=/usr/local 		--with-includes=/usr/local/include 		--with-libraries=/usr/local/lib 		--with-gssapi 		--with-icu 		--with-ldap 		--with-libcurl 		--with-liburing 		--with-libxml 		--with-libxslt 		--with-llvm 		--with-lz4 		--with-openssl 		--with-perl 		--with-python 		--with-tcl 		--with-zstd 	; 	make -j "$(nproc)" world-bin; 	make install-world-bin; 	make -C contrib install; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 			| grep -v -e perl -e python -e tcl 	)"; 	apk add --no-cache --virtual .postgresql-rundeps 		$runDeps 		bash 		tzdata 		zstd 		icu-data-full 		$([ "$(apk --print-arch)" != 'ppc64le' ] && echo 'nss_wrapper') 	; 	apk del --no-network .build-deps; 	cd /; 	rm -rf 		/usr/src/postgresql 		/usr/local/share/doc 		/usr/local/share/man 	; 		postgres --version # buildkit
# Wed, 16 Dec 2026 00:57:16 GMT
RUN set -eux; 	cp -v /usr/local/share/postgresql/postgresql.conf.sample /usr/local/share/postgresql/postgresql.conf.sample.orig; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/local/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/local/share/postgresql/postgresql.conf.sample # buildkit
# Wed, 16 Dec 2026 00:57:16 GMT
ENV PGDATA=/var/lib/postgresql/19/docker
# Wed, 16 Dec 2026 00:57:16 GMT
VOLUME [/var/lib/postgresql]
# Wed, 16 Dec 2026 00:57:17 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 00:57:17 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Wed, 16 Dec 2026 00:57:17 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 00:57:17 GMT
STOPSIGNAL SIGINT
# Wed, 16 Dec 2026 00:57:17 GMT
EXPOSE map[5432/tcp:{}]
# Wed, 16 Dec 2026 00:57:17 GMT
CMD ["postgres"]
```

-	Layers:
	-	`sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17`  
		Last Modified: Thu, 05 Nov 2026 18:00:35 GMT  
		Size: 3.9 MB (3853673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b32c10446b3ff6f8bd3cb09d42d3975e73e209caef8ef43c121873335ccefbe2`  
		Last Modified: Wed, 16 Dec 2026 00:57:34 GMT  
		Size: 995.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d197aaf83102356370ec2a7f7bdfdb4fab1ac9acb45a660f2335f9a5bfdb6fa6`  
		Last Modified: Wed, 16 Dec 2026 00:57:34 GMT  
		Size: 901.1 KB (901106 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bbbb9e210daa8ef4c36a3243d1ef30e13b22bdf9d36427f83efda63b5b168668`  
		Last Modified: Wed, 16 Dec 2026 00:57:34 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3052750f4b962c6c42719f1f0f32822d9485295254a218eb56e8eae3c471d3a3`  
		Last Modified: Wed, 16 Dec 2026 00:57:36 GMT  
		Size: 121.8 MB (121777191 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4554bb4ed7e805069bfc8818b616a9ef28c5a59cba418150075fa830e98584d7`  
		Last Modified: Wed, 16 Dec 2026 00:57:35 GMT  
		Size: 21.2 KB (21191 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:176d422ee527f4552fa24cc52e947be5dcd9edd2819a300d3712cc3a7acace94`  
		Last Modified: Wed, 16 Dec 2026 00:57:35 GMT  
		Size: 6.2 KB (6176 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5a643126979562eeb394923fae89b41e7925d749b2e15e08593a67b6d02fc060`  
		Last Modified: Wed, 16 Dec 2026 00:57:35 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:19-alpine3.24` - unknown; unknown

```console
$ docker pull postgres@sha256:07c9711f5db8d7c49e7862f81a3a49036d47e79110c97c076f4f819528675e9c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **676.3 KB (676307 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:81b5afa0d661f4ea2d82fefce9845f6e686a335e1ecc394f7a228f6d389f6339`

```dockerfile
```

-	Layers:
	-	`sha256:eca78a22f06f473f8b6b6885611730a794a14b88549f87203f003e67d80548f5`  
		Last Modified: Wed, 16 Dec 2026 00:57:34 GMT  
		Size: 637.9 KB (637894 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:40cc5b667dc0c9eeb7b9ac369fc48a6de353255a054e52da2259cd0ba4844b28`  
		Last Modified: Wed, 16 Dec 2026 00:57:34 GMT  
		Size: 38.4 KB (38413 bytes)  
		MIME: application/vnd.in-toto+json

### `postgres:19-alpine3.24` - linux; arm variant v6

```console
$ docker pull postgres@sha256:a2e1f3f7a116856d8b5488e7f4ac12ff670a5fa64a84101b5b33c94ec275285e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **122.3 MB (122310764 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dd5ae4baadee330c9d651d083a23c41bb28f86d8d7df2eef0593f3b45275c65b`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["postgres"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:33 GMT
ADD alpine-minirootfs-3.24.4-armhf.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:33 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 00:54:45 GMT
RUN set -eux; 	addgroup -g 70 -S postgres; 	adduser -u 70 -S -D -G postgres -H -h /var/lib/postgresql -s /bin/sh postgres; 		install --verbose --directory --owner postgres --group postgres --mode 1777 /var/lib/postgresql; 		install --verbose --directory --owner postgres --group postgres --mode 3777 /run/postgresql # buildkit
# Wed, 16 Dec 2026 00:54:49 GMT
ENV GOSU_VERSION=1.20
# Wed, 16 Dec 2026 00:54:49 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 16 Dec 2026 00:54:49 GMT
ENV LANG=en_US.utf8
# Wed, 16 Dec 2026 00:54:49 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 00:54:49 GMT
ENV PG_MAJOR=19
# Wed, 16 Dec 2026 00:54:49 GMT
ENV PG_VERSION=19.0
# Wed, 16 Dec 2026 00:54:49 GMT
ENV PG_SHA256=a89fd70efbad6a08c7dbed8d4872e3af30170d9e5ca9dc7906523be95b4e692d
# Wed, 16 Dec 2026 00:54:49 GMT
ENV DOCKER_PG_LLVM_DEPS=llvm22-dev 		clang22
# Wed, 16 Dec 2026 00:57:55 GMT
RUN set -eux; 		wget -O postgresql.tar.bz2 "https://ftp.postgresql.org/pub/source/v$PG_VERSION/postgresql-$PG_VERSION.tar.bz2"; 	echo "$PG_SHA256 *postgresql.tar.bz2" | sha256sum -c -; 	mkdir -p /usr/src/postgresql; 	tar 		--extract 		--file postgresql.tar.bz2 		--directory /usr/src/postgresql 		--strip-components 1 	; 	rm postgresql.tar.bz2; 		apk add --no-cache --virtual .build-deps 		$DOCKER_PG_LLVM_DEPS 		bison 		coreutils 		dpkg-dev dpkg 		flex 		g++ 		gcc 		krb5-dev 		libc-dev 		libedit-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		openldap-dev 		openssl-dev 		perl-dev 		perl-ipc-run 		perl-utils 		python3-dev 		tcl-dev 		util-linux-dev 		zlib-dev 		icu-dev 		lz4-dev 		zstd-dev 		curl-dev 		liburing-dev 	; 		cd /usr/src/postgresql; 	awk '$1 == "#define" && $2 == "DEFAULT_PGSOCKET_DIR" && $3 == "\"/tmp\"" { $3 = "\"/run/postgresql\""; print; next } { print }' src/include/pg_config_manual.h > src/include/pg_config_manual.h.new; 	grep '/run/postgresql' src/include/pg_config_manual.h.new; 	mv src/include/pg_config_manual.h.new src/include/pg_config_manual.h; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 		export LLVM_CONFIG="/usr/lib/llvm22/bin/llvm-config"; 	export CLANG=clang-22; 		./configure 		--enable-option-checking=fatal 		--build="$gnuArch" 		--enable-integer-datetimes 		--enable-tap-tests 		--disable-rpath 		--with-uuid=e2fs 		--with-pgport=5432 		--with-system-tzdata=/usr/share/zoneinfo 		--prefix=/usr/local 		--with-includes=/usr/local/include 		--with-libraries=/usr/local/lib 		--with-gssapi 		--with-icu 		--with-ldap 		--with-libcurl 		--with-liburing 		--with-libxml 		--with-libxslt 		--with-llvm 		--with-lz4 		--with-openssl 		--with-perl 		--with-python 		--with-tcl 		--with-zstd 	; 	make -j "$(nproc)" world-bin; 	make install-world-bin; 	make -C contrib install; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 			| grep -v -e perl -e python -e tcl 	)"; 	apk add --no-cache --virtual .postgresql-rundeps 		$runDeps 		bash 		tzdata 		zstd 		icu-data-full 		$([ "$(apk --print-arch)" != 'ppc64le' ] && echo 'nss_wrapper') 	; 	apk del --no-network .build-deps; 	cd /; 	rm -rf 		/usr/src/postgresql 		/usr/local/share/doc 		/usr/local/share/man 	; 		postgres --version # buildkit
# Wed, 16 Dec 2026 00:57:55 GMT
RUN set -eux; 	cp -v /usr/local/share/postgresql/postgresql.conf.sample /usr/local/share/postgresql/postgresql.conf.sample.orig; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/local/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/local/share/postgresql/postgresql.conf.sample # buildkit
# Wed, 16 Dec 2026 00:57:55 GMT
ENV PGDATA=/var/lib/postgresql/19/docker
# Wed, 16 Dec 2026 00:57:55 GMT
VOLUME [/var/lib/postgresql]
# Wed, 16 Dec 2026 00:57:55 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 00:57:55 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Wed, 16 Dec 2026 00:57:55 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 00:57:55 GMT
STOPSIGNAL SIGINT
# Wed, 16 Dec 2026 00:57:55 GMT
EXPOSE map[5432/tcp:{}]
# Wed, 16 Dec 2026 00:57:55 GMT
CMD ["postgres"]
```

-	Layers:
	-	`sha256:bbbd9a2247710d6d877faf0dc146019901aef9271f5acb2dfc6fd59a9f3d0916`  
		Last Modified: Thu, 05 Nov 2026 18:00:37 GMT  
		Size: 3.6 MB (3558401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:953ebca439fae34d206233db1881cfa2b9dbf40d574fff8e956bd9ace20b319e`  
		Last Modified: Wed, 16 Dec 2026 00:58:08 GMT  
		Size: 997.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:53da13453e6c6e75c7dc57e69998dd33a2c5f85c6b4c86dde4ad94312b67575c`  
		Last Modified: Wed, 16 Dec 2026 00:58:08 GMT  
		Size: 865.4 KB (865400 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:15bb545080cadf41aa0baef4a074b815c31a2a0cbb3ec36a4f42391ae471c83d`  
		Last Modified: Wed, 16 Dec 2026 00:58:08 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8df5f911df42589cac10a4cd22289184e252cf6cd8787af04fcfbdd4a59412e8`  
		Last Modified: Wed, 16 Dec 2026 00:58:11 GMT  
		Size: 117.9 MB (117858298 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:653c2f110e2c4f181bf6b512831b30cab325962d7730598e93f322b6aeeaa8de`  
		Last Modified: Wed, 16 Dec 2026 00:58:10 GMT  
		Size: 21.2 KB (21193 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:45d2874c1ca2cfd52b3da8d4c09d9c717c3a468987ad365bbaa7f9d6c0461d85`  
		Last Modified: Wed, 16 Dec 2026 00:58:10 GMT  
		Size: 6.2 KB (6174 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:55d8aac0e6d283f5d6ced561e42fb6319a2fd75c432903c6262dc3ab284cbd38`  
		Last Modified: Wed, 16 Dec 2026 00:58:10 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:19-alpine3.24` - unknown; unknown

```console
$ docker pull postgres@sha256:5bbccfa06b2c699c58c3dd4377e02675d6a537b7b1d9652f7e54a653570134e2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **38.3 KB (38335 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:10ddebbe128c6d7385cba5a80e6377fb4081e3b11fcef065419c6a82914a1eb4`

```dockerfile
```

-	Layers:
	-	`sha256:60e5f84e810b774a9a443ef4d5d6a9b891141efaa8876599afd287edfcc7ce6d`  
		Last Modified: Wed, 16 Dec 2026 00:58:08 GMT  
		Size: 38.3 KB (38335 bytes)  
		MIME: application/vnd.in-toto+json

### `postgres:19-alpine3.24` - linux; arm variant v7

```console
$ docker pull postgres@sha256:b2475d3b278b9cd797be298873fc775bd02efaad3ca98a62c8308aca5bd062ff
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **115.4 MB (115449766 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8929c580b6b21a76152038c343ccb53f3addab18b85c68a956a6ec2f5581f3e8`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["postgres"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:33 GMT
ADD alpine-minirootfs-3.24.4-armv7.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:33 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 00:58:24 GMT
RUN set -eux; 	addgroup -g 70 -S postgres; 	adduser -u 70 -S -D -G postgres -H -h /var/lib/postgresql -s /bin/sh postgres; 		install --verbose --directory --owner postgres --group postgres --mode 1777 /var/lib/postgresql; 		install --verbose --directory --owner postgres --group postgres --mode 3777 /run/postgresql # buildkit
# Wed, 16 Dec 2026 00:58:27 GMT
ENV GOSU_VERSION=1.20
# Wed, 16 Dec 2026 00:58:27 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 16 Dec 2026 00:58:27 GMT
ENV LANG=en_US.utf8
# Wed, 16 Dec 2026 00:58:27 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 00:58:27 GMT
ENV PG_MAJOR=19
# Wed, 16 Dec 2026 00:58:27 GMT
ENV PG_VERSION=19.0
# Wed, 16 Dec 2026 00:58:27 GMT
ENV PG_SHA256=a89fd70efbad6a08c7dbed8d4872e3af30170d9e5ca9dc7906523be95b4e692d
# Wed, 16 Dec 2026 00:58:27 GMT
ENV DOCKER_PG_LLVM_DEPS=llvm22-dev 		clang22
# Wed, 16 Dec 2026 01:01:18 GMT
RUN set -eux; 		wget -O postgresql.tar.bz2 "https://ftp.postgresql.org/pub/source/v$PG_VERSION/postgresql-$PG_VERSION.tar.bz2"; 	echo "$PG_SHA256 *postgresql.tar.bz2" | sha256sum -c -; 	mkdir -p /usr/src/postgresql; 	tar 		--extract 		--file postgresql.tar.bz2 		--directory /usr/src/postgresql 		--strip-components 1 	; 	rm postgresql.tar.bz2; 		apk add --no-cache --virtual .build-deps 		$DOCKER_PG_LLVM_DEPS 		bison 		coreutils 		dpkg-dev dpkg 		flex 		g++ 		gcc 		krb5-dev 		libc-dev 		libedit-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		openldap-dev 		openssl-dev 		perl-dev 		perl-ipc-run 		perl-utils 		python3-dev 		tcl-dev 		util-linux-dev 		zlib-dev 		icu-dev 		lz4-dev 		zstd-dev 		curl-dev 		liburing-dev 	; 		cd /usr/src/postgresql; 	awk '$1 == "#define" && $2 == "DEFAULT_PGSOCKET_DIR" && $3 == "\"/tmp\"" { $3 = "\"/run/postgresql\""; print; next } { print }' src/include/pg_config_manual.h > src/include/pg_config_manual.h.new; 	grep '/run/postgresql' src/include/pg_config_manual.h.new; 	mv src/include/pg_config_manual.h.new src/include/pg_config_manual.h; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 		export LLVM_CONFIG="/usr/lib/llvm22/bin/llvm-config"; 	export CLANG=clang-22; 		./configure 		--enable-option-checking=fatal 		--build="$gnuArch" 		--enable-integer-datetimes 		--enable-tap-tests 		--disable-rpath 		--with-uuid=e2fs 		--with-pgport=5432 		--with-system-tzdata=/usr/share/zoneinfo 		--prefix=/usr/local 		--with-includes=/usr/local/include 		--with-libraries=/usr/local/lib 		--with-gssapi 		--with-icu 		--with-ldap 		--with-libcurl 		--with-liburing 		--with-libxml 		--with-libxslt 		--with-llvm 		--with-lz4 		--with-openssl 		--with-perl 		--with-python 		--with-tcl 		--with-zstd 	; 	make -j "$(nproc)" world-bin; 	make install-world-bin; 	make -C contrib install; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 			| grep -v -e perl -e python -e tcl 	)"; 	apk add --no-cache --virtual .postgresql-rundeps 		$runDeps 		bash 		tzdata 		zstd 		icu-data-full 		$([ "$(apk --print-arch)" != 'ppc64le' ] && echo 'nss_wrapper') 	; 	apk del --no-network .build-deps; 	cd /; 	rm -rf 		/usr/src/postgresql 		/usr/local/share/doc 		/usr/local/share/man 	; 		postgres --version # buildkit
# Wed, 16 Dec 2026 01:01:18 GMT
RUN set -eux; 	cp -v /usr/local/share/postgresql/postgresql.conf.sample /usr/local/share/postgresql/postgresql.conf.sample.orig; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/local/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/local/share/postgresql/postgresql.conf.sample # buildkit
# Wed, 16 Dec 2026 01:01:18 GMT
ENV PGDATA=/var/lib/postgresql/19/docker
# Wed, 16 Dec 2026 01:01:18 GMT
VOLUME [/var/lib/postgresql]
# Wed, 16 Dec 2026 01:01:18 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 01:01:18 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Wed, 16 Dec 2026 01:01:18 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 01:01:18 GMT
STOPSIGNAL SIGINT
# Wed, 16 Dec 2026 01:01:18 GMT
EXPOSE map[5432/tcp:{}]
# Wed, 16 Dec 2026 01:01:18 GMT
CMD ["postgres"]
```

-	Layers:
	-	`sha256:65a28aac190acedef9641ef1fe0a534d87761f771c07944b54d40fcab2536913`  
		Last Modified: Thu, 05 Nov 2026 18:00:41 GMT  
		Size: 3.3 MB (3267733 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7cb495780b4cc2034f64b9303681bad49755b1f5a5240f475bf433ef54712555`  
		Last Modified: Wed, 16 Dec 2026 01:01:32 GMT  
		Size: 997.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2cdc9b703aafec636ad13ba3b7891ad3b97cb7744b18b490e0bfece8b8933fea`  
		Last Modified: Wed, 16 Dec 2026 01:01:32 GMT  
		Size: 865.4 KB (865407 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fe41566c2fa730d2b4ca2e344cee44355280d9f39859ed2200def73580bf268d`  
		Last Modified: Wed, 16 Dec 2026 01:01:32 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b15d96f8ba334a7a2998b243dacd641449c6d9cf7e40615d900bbe9414792d2c`  
		Last Modified: Wed, 16 Dec 2026 01:01:35 GMT  
		Size: 111.3 MB (111287968 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:90071b499c6e4a9bdb60f04de5a7bd460b2ecba893898b5d8794416646b1ce6a`  
		Last Modified: Wed, 16 Dec 2026 01:01:33 GMT  
		Size: 21.2 KB (21191 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0f3a32853d05e5d202a95e7f3974fe859d3af771ad6521ec19a42c4e15b44bcb`  
		Last Modified: Wed, 16 Dec 2026 01:01:33 GMT  
		Size: 6.2 KB (6170 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:53bc50e5457686a121e296c57cf203826eafe3e75636ef881039f56c09cbad38`  
		Last Modified: Wed, 16 Dec 2026 01:01:34 GMT  
		Size: 184.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:19-alpine3.24` - unknown; unknown

```console
$ docker pull postgres@sha256:c884ebe8a0eddfb25ba0b50291872fc50f7cd49446fcfff804b391a62961671d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **675.8 KB (675764 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ef52f5f8fd5ff0af373ef7d66813511bc16fb4380f7db947c2b676e923436c1d`

```dockerfile
```

-	Layers:
	-	`sha256:300363c9c66ec5725009583fb62e2094da2afdd1d64d1df6cef886c085e79b33`  
		Last Modified: Wed, 16 Dec 2026 01:01:32 GMT  
		Size: 637.2 KB (637214 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:77d8cc574a7b7f64fcef73de65e0ef1cccae143245d13402a9b06ff2807b6f17`  
		Last Modified: Wed, 16 Dec 2026 01:01:32 GMT  
		Size: 38.5 KB (38550 bytes)  
		MIME: application/vnd.in-toto+json

### `postgres:19-alpine3.24` - linux; arm64 variant v8

```console
$ docker pull postgres@sha256:28d2d2f3e636af00bf8368ce098c36e88835ba7790d2bd56129c1a5a493f47ab
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **124.5 MB (124546856 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:202afee93ff6ced5f267e04968ed549e4d7aaec3ca9db27412dab38c7bd70822`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["postgres"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:31 GMT
ADD alpine-minirootfs-3.24.4-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:31 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 01:14:14 GMT
RUN set -eux; 	addgroup -g 70 -S postgres; 	adduser -u 70 -S -D -G postgres -H -h /var/lib/postgresql -s /bin/sh postgres; 		install --verbose --directory --owner postgres --group postgres --mode 1777 /var/lib/postgresql; 		install --verbose --directory --owner postgres --group postgres --mode 3777 /run/postgresql # buildkit
# Wed, 16 Dec 2026 01:14:17 GMT
ENV GOSU_VERSION=1.20
# Wed, 16 Dec 2026 01:14:17 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 16 Dec 2026 01:14:17 GMT
ENV LANG=en_US.utf8
# Wed, 16 Dec 2026 01:14:17 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 01:14:17 GMT
ENV PG_MAJOR=19
# Wed, 16 Dec 2026 01:14:17 GMT
ENV PG_VERSION=19.0
# Wed, 16 Dec 2026 01:14:17 GMT
ENV PG_SHA256=a89fd70efbad6a08c7dbed8d4872e3af30170d9e5ca9dc7906523be95b4e692d
# Wed, 16 Dec 2026 01:14:17 GMT
ENV DOCKER_PG_LLVM_DEPS=llvm22-dev 		clang22
# Wed, 16 Dec 2026 01:16:44 GMT
RUN set -eux; 		wget -O postgresql.tar.bz2 "https://ftp.postgresql.org/pub/source/v$PG_VERSION/postgresql-$PG_VERSION.tar.bz2"; 	echo "$PG_SHA256 *postgresql.tar.bz2" | sha256sum -c -; 	mkdir -p /usr/src/postgresql; 	tar 		--extract 		--file postgresql.tar.bz2 		--directory /usr/src/postgresql 		--strip-components 1 	; 	rm postgresql.tar.bz2; 		apk add --no-cache --virtual .build-deps 		$DOCKER_PG_LLVM_DEPS 		bison 		coreutils 		dpkg-dev dpkg 		flex 		g++ 		gcc 		krb5-dev 		libc-dev 		libedit-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		openldap-dev 		openssl-dev 		perl-dev 		perl-ipc-run 		perl-utils 		python3-dev 		tcl-dev 		util-linux-dev 		zlib-dev 		icu-dev 		lz4-dev 		zstd-dev 		curl-dev 		liburing-dev 	; 		cd /usr/src/postgresql; 	awk '$1 == "#define" && $2 == "DEFAULT_PGSOCKET_DIR" && $3 == "\"/tmp\"" { $3 = "\"/run/postgresql\""; print; next } { print }' src/include/pg_config_manual.h > src/include/pg_config_manual.h.new; 	grep '/run/postgresql' src/include/pg_config_manual.h.new; 	mv src/include/pg_config_manual.h.new src/include/pg_config_manual.h; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 		export LLVM_CONFIG="/usr/lib/llvm22/bin/llvm-config"; 	export CLANG=clang-22; 		./configure 		--enable-option-checking=fatal 		--build="$gnuArch" 		--enable-integer-datetimes 		--enable-tap-tests 		--disable-rpath 		--with-uuid=e2fs 		--with-pgport=5432 		--with-system-tzdata=/usr/share/zoneinfo 		--prefix=/usr/local 		--with-includes=/usr/local/include 		--with-libraries=/usr/local/lib 		--with-gssapi 		--with-icu 		--with-ldap 		--with-libcurl 		--with-liburing 		--with-libxml 		--with-libxslt 		--with-llvm 		--with-lz4 		--with-openssl 		--with-perl 		--with-python 		--with-tcl 		--with-zstd 	; 	make -j "$(nproc)" world-bin; 	make install-world-bin; 	make -C contrib install; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 			| grep -v -e perl -e python -e tcl 	)"; 	apk add --no-cache --virtual .postgresql-rundeps 		$runDeps 		bash 		tzdata 		zstd 		icu-data-full 		$([ "$(apk --print-arch)" != 'ppc64le' ] && echo 'nss_wrapper') 	; 	apk del --no-network .build-deps; 	cd /; 	rm -rf 		/usr/src/postgresql 		/usr/local/share/doc 		/usr/local/share/man 	; 		postgres --version # buildkit
# Wed, 16 Dec 2026 01:16:45 GMT
RUN set -eux; 	cp -v /usr/local/share/postgresql/postgresql.conf.sample /usr/local/share/postgresql/postgresql.conf.sample.orig; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/local/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/local/share/postgresql/postgresql.conf.sample # buildkit
# Wed, 16 Dec 2026 01:16:45 GMT
ENV PGDATA=/var/lib/postgresql/19/docker
# Wed, 16 Dec 2026 01:16:45 GMT
VOLUME [/var/lib/postgresql]
# Wed, 16 Dec 2026 01:16:45 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 01:16:45 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Wed, 16 Dec 2026 01:16:45 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 01:16:45 GMT
STOPSIGNAL SIGINT
# Wed, 16 Dec 2026 01:16:45 GMT
EXPOSE map[5432/tcp:{}]
# Wed, 16 Dec 2026 01:16:45 GMT
CMD ["postgres"]
```

-	Layers:
	-	`sha256:b90627b8f4292fd3cb63f0f27f0b11c37f04ba88ef3b78d4948ea0ace18c85e9`  
		Last Modified: Thu, 05 Nov 2026 18:00:38 GMT  
		Size: 4.2 MB (4190595 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:018c6e4ed227f64feb1b86cb4a0bb2814bc89b3c184aa8e0be8183bf359f1244`  
		Last Modified: Wed, 16 Dec 2026 01:17:01 GMT  
		Size: 995.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:964a3e9c2559bb1ee0ac2e951cff3decdb389fbd8a92d43bc1f7f55cdc65f6d6`  
		Last Modified: Wed, 16 Dec 2026 01:17:01 GMT  
		Size: 852.8 KB (852821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a93a5d08c0085bcdba0b938bd30a29642b4372a8319c391ae791a2c169a1b6f7`  
		Last Modified: Wed, 16 Dec 2026 01:17:01 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9711a598fd981eaa54f664f10c7696d4a3b92f1f5bf3ae72a2626906871eb6e1`  
		Last Modified: Wed, 16 Dec 2026 01:17:04 GMT  
		Size: 119.5 MB (119474773 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b4a36b6b90d2bcf0175017c74b5a445cfc20bea36d504702ad20ba9e3cab2389`  
		Last Modified: Wed, 16 Dec 2026 01:17:02 GMT  
		Size: 21.2 KB (21196 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:52fe2722e72c3c1ee9aa310c988a4cb18ea1020dd4e265568bef9b66e4043fa1`  
		Last Modified: Wed, 16 Dec 2026 01:17:02 GMT  
		Size: 6.2 KB (6174 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c61d24453c0a3d98e68562afc5176acdcac63ab1a830da1945aac2523d1e18ad`  
		Last Modified: Wed, 16 Dec 2026 01:17:03 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:19-alpine3.24` - unknown; unknown

```console
$ docker pull postgres@sha256:d33cec684bcba0dfcdc6e3f529f0bfc74f9e72edc605880f985843d5ade24c54
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **675.9 KB (675925 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8d875f271f6c2f82ea05afaa051dfc299aea6d4ee950495768b1f6eff7a6a1fb`

```dockerfile
```

-	Layers:
	-	`sha256:4dee73793d77cffbfef9a3a368924cea95cb6a4ef0358dcd30aa519e8556e310`  
		Last Modified: Wed, 16 Dec 2026 01:17:01 GMT  
		Size: 637.3 KB (637346 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9a5637f6e631113f111af2777c47c1e40aa1d5440e2354daddf3440387a3d65b`  
		Last Modified: Wed, 16 Dec 2026 01:17:01 GMT  
		Size: 38.6 KB (38579 bytes)  
		MIME: application/vnd.in-toto+json

### `postgres:19-alpine3.24` - linux; 386

```console
$ docker pull postgres@sha256:461af90c1dae1c1ee79cbdb8bcd29817db58d7a34066943d0027e79ea4363a48
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **133.4 MB (133360648 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d576eea565f96bb3283b6352ff707caaa0100c2771b70ad9f29189492261eff2`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["postgres"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:36 GMT
ADD alpine-minirootfs-3.24.4-x86.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:36 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 00:54:59 GMT
RUN set -eux; 	addgroup -g 70 -S postgres; 	adduser -u 70 -S -D -G postgres -H -h /var/lib/postgresql -s /bin/sh postgres; 		install --verbose --directory --owner postgres --group postgres --mode 1777 /var/lib/postgresql; 		install --verbose --directory --owner postgres --group postgres --mode 3777 /run/postgresql # buildkit
# Wed, 16 Dec 2026 00:55:03 GMT
ENV GOSU_VERSION=1.20
# Wed, 16 Dec 2026 00:55:03 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 16 Dec 2026 00:55:03 GMT
ENV LANG=en_US.utf8
# Wed, 16 Dec 2026 00:55:03 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 00:55:03 GMT
ENV PG_MAJOR=19
# Wed, 16 Dec 2026 00:55:03 GMT
ENV PG_VERSION=19.0
# Wed, 16 Dec 2026 00:55:03 GMT
ENV PG_SHA256=a89fd70efbad6a08c7dbed8d4872e3af30170d9e5ca9dc7906523be95b4e692d
# Wed, 16 Dec 2026 00:55:03 GMT
ENV DOCKER_PG_LLVM_DEPS=llvm22-dev 		clang22
# Wed, 16 Dec 2026 00:58:02 GMT
RUN set -eux; 		wget -O postgresql.tar.bz2 "https://ftp.postgresql.org/pub/source/v$PG_VERSION/postgresql-$PG_VERSION.tar.bz2"; 	echo "$PG_SHA256 *postgresql.tar.bz2" | sha256sum -c -; 	mkdir -p /usr/src/postgresql; 	tar 		--extract 		--file postgresql.tar.bz2 		--directory /usr/src/postgresql 		--strip-components 1 	; 	rm postgresql.tar.bz2; 		apk add --no-cache --virtual .build-deps 		$DOCKER_PG_LLVM_DEPS 		bison 		coreutils 		dpkg-dev dpkg 		flex 		g++ 		gcc 		krb5-dev 		libc-dev 		libedit-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		openldap-dev 		openssl-dev 		perl-dev 		perl-ipc-run 		perl-utils 		python3-dev 		tcl-dev 		util-linux-dev 		zlib-dev 		icu-dev 		lz4-dev 		zstd-dev 		curl-dev 		liburing-dev 	; 		cd /usr/src/postgresql; 	awk '$1 == "#define" && $2 == "DEFAULT_PGSOCKET_DIR" && $3 == "\"/tmp\"" { $3 = "\"/run/postgresql\""; print; next } { print }' src/include/pg_config_manual.h > src/include/pg_config_manual.h.new; 	grep '/run/postgresql' src/include/pg_config_manual.h.new; 	mv src/include/pg_config_manual.h.new src/include/pg_config_manual.h; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 		export LLVM_CONFIG="/usr/lib/llvm22/bin/llvm-config"; 	export CLANG=clang-22; 		./configure 		--enable-option-checking=fatal 		--build="$gnuArch" 		--enable-integer-datetimes 		--enable-tap-tests 		--disable-rpath 		--with-uuid=e2fs 		--with-pgport=5432 		--with-system-tzdata=/usr/share/zoneinfo 		--prefix=/usr/local 		--with-includes=/usr/local/include 		--with-libraries=/usr/local/lib 		--with-gssapi 		--with-icu 		--with-ldap 		--with-libcurl 		--with-liburing 		--with-libxml 		--with-libxslt 		--with-llvm 		--with-lz4 		--with-openssl 		--with-perl 		--with-python 		--with-tcl 		--with-zstd 	; 	make -j "$(nproc)" world-bin; 	make install-world-bin; 	make -C contrib install; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 			| grep -v -e perl -e python -e tcl 	)"; 	apk add --no-cache --virtual .postgresql-rundeps 		$runDeps 		bash 		tzdata 		zstd 		icu-data-full 		$([ "$(apk --print-arch)" != 'ppc64le' ] && echo 'nss_wrapper') 	; 	apk del --no-network .build-deps; 	cd /; 	rm -rf 		/usr/src/postgresql 		/usr/local/share/doc 		/usr/local/share/man 	; 		postgres --version # buildkit
# Wed, 16 Dec 2026 00:58:02 GMT
RUN set -eux; 	cp -v /usr/local/share/postgresql/postgresql.conf.sample /usr/local/share/postgresql/postgresql.conf.sample.orig; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/local/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/local/share/postgresql/postgresql.conf.sample # buildkit
# Wed, 16 Dec 2026 00:58:02 GMT
ENV PGDATA=/var/lib/postgresql/19/docker
# Wed, 16 Dec 2026 00:58:02 GMT
VOLUME [/var/lib/postgresql]
# Wed, 16 Dec 2026 00:58:02 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 00:58:02 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Wed, 16 Dec 2026 00:58:02 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 00:58:02 GMT
STOPSIGNAL SIGINT
# Wed, 16 Dec 2026 00:58:02 GMT
EXPOSE map[5432/tcp:{}]
# Wed, 16 Dec 2026 00:58:02 GMT
CMD ["postgres"]
```

-	Layers:
	-	`sha256:06411751d8457a2918efa7465118355ef368f933fb66e52d872db258f1e92e7e`  
		Last Modified: Thu, 05 Nov 2026 18:00:44 GMT  
		Size: 3.7 MB (3680361 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a8f0118d147830d31fe9c33f37f56c1530e8d1229aa1894be94123650111d327`  
		Last Modified: Wed, 16 Dec 2026 00:58:20 GMT  
		Size: 996.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eb6f511b44d68837ef45e116df841ea970e63710cf15e0315480e38778ffdd25`  
		Last Modified: Wed, 16 Dec 2026 00:58:20 GMT  
		Size: 869.8 KB (869821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3fe9fce1161effe480d60b4518b45103a41860d106bd24c2d7219a714d419420`  
		Last Modified: Wed, 16 Dec 2026 00:58:20 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1bc20bf28f70be1180d60d16d4fef5aabe36cd570e019a2fe15c14aafb887797`  
		Last Modified: Wed, 16 Dec 2026 00:58:23 GMT  
		Size: 128.8 MB (128781806 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c18ef6bf7b9a9ef5961d12c6f94b7651362665ae82cbbacc28d8fa4b18c0f768`  
		Last Modified: Wed, 16 Dec 2026 00:58:21 GMT  
		Size: 21.2 KB (21193 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2a095e263365c9424070c181ed402f860c7b8a21a5b68e0f515f411b25704064`  
		Last Modified: Wed, 16 Dec 2026 00:58:21 GMT  
		Size: 6.2 KB (6172 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e9d004d7e4ce2f99eb5ac523f1a57175f824007667efb6dd6388f771ac01e7fd`  
		Last Modified: Wed, 16 Dec 2026 00:58:21 GMT  
		Size: 183.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:19-alpine3.24` - unknown; unknown

```console
$ docker pull postgres@sha256:49d7dfd15c0bfcb09d862935ed0f0dd72a074163e986333b7c650da19be4a73a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **676.1 KB (676074 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:458a96c3c542f9b3be49c7ddd6278cb7922981b8a363fbfe6453a787044238a8`

```dockerfile
```

-	Layers:
	-	`sha256:2d90f10885581a348f50d3b0fcdb9c11e868bec852b426d6ec307aad7b58a9c1`  
		Last Modified: Wed, 16 Dec 2026 00:58:20 GMT  
		Size: 637.7 KB (637700 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:03594c809844636ee5bfe12dac4d3af733bfb6fc000792cc769a89735716ddcc`  
		Last Modified: Wed, 16 Dec 2026 00:58:20 GMT  
		Size: 38.4 KB (38374 bytes)  
		MIME: application/vnd.in-toto+json

### `postgres:19-alpine3.24` - linux; ppc64le

```console
$ docker pull postgres@sha256:3f96fb0bbc8bc3bebdf84d6fb1471a3432cde6dafe01ef07a05868dafd5963cb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **129.1 MB (129099770 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c876f61ed23071e22e09096af3326a2a013feb3ba008d19ea63044cec5bc4ab9`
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
# Wed, 16 Dec 2026 00:56:23 GMT
ENV LANG=en_US.utf8
# Wed, 16 Dec 2026 00:56:24 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 00:56:24 GMT
ENV PG_MAJOR=19
# Wed, 16 Dec 2026 00:56:24 GMT
ENV PG_VERSION=19.0
# Wed, 16 Dec 2026 00:56:24 GMT
ENV PG_SHA256=a89fd70efbad6a08c7dbed8d4872e3af30170d9e5ca9dc7906523be95b4e692d
# Wed, 16 Dec 2026 00:56:24 GMT
ENV DOCKER_PG_LLVM_DEPS=llvm22-dev 		clang22
# Wed, 16 Dec 2026 01:01:17 GMT
RUN set -eux; 		wget -O postgresql.tar.bz2 "https://ftp.postgresql.org/pub/source/v$PG_VERSION/postgresql-$PG_VERSION.tar.bz2"; 	echo "$PG_SHA256 *postgresql.tar.bz2" | sha256sum -c -; 	mkdir -p /usr/src/postgresql; 	tar 		--extract 		--file postgresql.tar.bz2 		--directory /usr/src/postgresql 		--strip-components 1 	; 	rm postgresql.tar.bz2; 		apk add --no-cache --virtual .build-deps 		$DOCKER_PG_LLVM_DEPS 		bison 		coreutils 		dpkg-dev dpkg 		flex 		g++ 		gcc 		krb5-dev 		libc-dev 		libedit-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		openldap-dev 		openssl-dev 		perl-dev 		perl-ipc-run 		perl-utils 		python3-dev 		tcl-dev 		util-linux-dev 		zlib-dev 		icu-dev 		lz4-dev 		zstd-dev 		curl-dev 		liburing-dev 	; 		cd /usr/src/postgresql; 	awk '$1 == "#define" && $2 == "DEFAULT_PGSOCKET_DIR" && $3 == "\"/tmp\"" { $3 = "\"/run/postgresql\""; print; next } { print }' src/include/pg_config_manual.h > src/include/pg_config_manual.h.new; 	grep '/run/postgresql' src/include/pg_config_manual.h.new; 	mv src/include/pg_config_manual.h.new src/include/pg_config_manual.h; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 		export LLVM_CONFIG="/usr/lib/llvm22/bin/llvm-config"; 	export CLANG=clang-22; 		./configure 		--enable-option-checking=fatal 		--build="$gnuArch" 		--enable-integer-datetimes 		--enable-tap-tests 		--disable-rpath 		--with-uuid=e2fs 		--with-pgport=5432 		--with-system-tzdata=/usr/share/zoneinfo 		--prefix=/usr/local 		--with-includes=/usr/local/include 		--with-libraries=/usr/local/lib 		--with-gssapi 		--with-icu 		--with-ldap 		--with-libcurl 		--with-liburing 		--with-libxml 		--with-libxslt 		--with-llvm 		--with-lz4 		--with-openssl 		--with-perl 		--with-python 		--with-tcl 		--with-zstd 	; 	make -j "$(nproc)" world-bin; 	make install-world-bin; 	make -C contrib install; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 			| grep -v -e perl -e python -e tcl 	)"; 	apk add --no-cache --virtual .postgresql-rundeps 		$runDeps 		bash 		tzdata 		zstd 		icu-data-full 		$([ "$(apk --print-arch)" != 'ppc64le' ] && echo 'nss_wrapper') 	; 	apk del --no-network .build-deps; 	cd /; 	rm -rf 		/usr/src/postgresql 		/usr/local/share/doc 		/usr/local/share/man 	; 		postgres --version # buildkit
# Wed, 16 Dec 2026 01:01:18 GMT
RUN set -eux; 	cp -v /usr/local/share/postgresql/postgresql.conf.sample /usr/local/share/postgresql/postgresql.conf.sample.orig; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/local/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/local/share/postgresql/postgresql.conf.sample # buildkit
# Wed, 16 Dec 2026 01:01:18 GMT
ENV PGDATA=/var/lib/postgresql/19/docker
# Wed, 16 Dec 2026 01:01:18 GMT
VOLUME [/var/lib/postgresql]
# Wed, 16 Dec 2026 01:01:18 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 01:01:19 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Wed, 16 Dec 2026 01:01:19 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 01:01:19 GMT
STOPSIGNAL SIGINT
# Wed, 16 Dec 2026 01:01:19 GMT
EXPOSE map[5432/tcp:{}]
# Wed, 16 Dec 2026 01:01:19 GMT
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
	-	`sha256:02ff51d7e94c92041bb456bcf12079ea80ba85d485a12831248846877a64770b`  
		Last Modified: Wed, 16 Dec 2026 01:01:59 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fa3cfa69244de04b206cc612d6ac3fa34e697aaa2907abaa0ad65f477186f088`  
		Last Modified: Wed, 16 Dec 2026 01:02:02 GMT  
		Size: 124.4 MB (124391193 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e1fe8763775ccb543a4509bf80dfaaf89db6b624d6c5592bee946e7d8e3796d8`  
		Last Modified: Wed, 16 Dec 2026 01:02:00 GMT  
		Size: 21.2 KB (21192 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f31bbb2808859f37bf2284786b4fc49c17e6011f7349291e2248c99fc3c1323a`  
		Last Modified: Wed, 16 Dec 2026 01:02:00 GMT  
		Size: 6.2 KB (6173 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:79eae0cd54da7414f57c3a0537e4d80de880ec439ecf9d5ad15f2ecbb99f1ab0`  
		Last Modified: Wed, 16 Dec 2026 01:02:00 GMT  
		Size: 184.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:19-alpine3.24` - unknown; unknown

```console
$ docker pull postgres@sha256:9f3fc48bc273f27fb99e5c817c14a45fd300f202bb6607c3f44526bc31535489
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **674.0 KB (674008 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:805f818ade9f41abf63b44426751a24cabadb44ae29e70b14cf2e6a6996fbc9f`

```dockerfile
```

-	Layers:
	-	`sha256:8a0b7ba0416f1f2454a2585dd0bcb6e8fd72d54bac2d30e6845a3ca03d91252b`  
		Last Modified: Wed, 16 Dec 2026 01:01:59 GMT  
		Size: 635.5 KB (635547 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:19f821b9f310617dba914ea41fa908c9ddef712c7aaffac2fa220ae5efd62348`  
		Last Modified: Wed, 16 Dec 2026 01:01:59 GMT  
		Size: 38.5 KB (38461 bytes)  
		MIME: application/vnd.in-toto+json

### `postgres:19-alpine3.24` - linux; riscv64

```console
$ docker pull postgres@sha256:dd98ec974cb5cb5847aa17d84863b97155533c34a397e4f261c9d56c0bef3e64
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **129.0 MB (129041323 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a12aeeb23215cc44e790d6f22be44feb3e10e2975ee20eafd423fbcb7e5a080f`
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
# Wed, 16 Dec 2026 01:59:15 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 01:59:15 GMT
ENV PG_MAJOR=19
# Wed, 16 Dec 2026 01:59:15 GMT
ENV PG_VERSION=19.0
# Wed, 16 Dec 2026 01:59:15 GMT
ENV PG_SHA256=a89fd70efbad6a08c7dbed8d4872e3af30170d9e5ca9dc7906523be95b4e692d
# Wed, 16 Dec 2026 01:59:15 GMT
ENV DOCKER_PG_LLVM_DEPS=llvm22-dev 		clang22
# Wed, 16 Dec 2026 02:54:28 GMT
RUN set -eux; 		wget -O postgresql.tar.bz2 "https://ftp.postgresql.org/pub/source/v$PG_VERSION/postgresql-$PG_VERSION.tar.bz2"; 	echo "$PG_SHA256 *postgresql.tar.bz2" | sha256sum -c -; 	mkdir -p /usr/src/postgresql; 	tar 		--extract 		--file postgresql.tar.bz2 		--directory /usr/src/postgresql 		--strip-components 1 	; 	rm postgresql.tar.bz2; 		apk add --no-cache --virtual .build-deps 		$DOCKER_PG_LLVM_DEPS 		bison 		coreutils 		dpkg-dev dpkg 		flex 		g++ 		gcc 		krb5-dev 		libc-dev 		libedit-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		openldap-dev 		openssl-dev 		perl-dev 		perl-ipc-run 		perl-utils 		python3-dev 		tcl-dev 		util-linux-dev 		zlib-dev 		icu-dev 		lz4-dev 		zstd-dev 		curl-dev 		liburing-dev 	; 		cd /usr/src/postgresql; 	awk '$1 == "#define" && $2 == "DEFAULT_PGSOCKET_DIR" && $3 == "\"/tmp\"" { $3 = "\"/run/postgresql\""; print; next } { print }' src/include/pg_config_manual.h > src/include/pg_config_manual.h.new; 	grep '/run/postgresql' src/include/pg_config_manual.h.new; 	mv src/include/pg_config_manual.h.new src/include/pg_config_manual.h; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 		export LLVM_CONFIG="/usr/lib/llvm22/bin/llvm-config"; 	export CLANG=clang-22; 		./configure 		--enable-option-checking=fatal 		--build="$gnuArch" 		--enable-integer-datetimes 		--enable-tap-tests 		--disable-rpath 		--with-uuid=e2fs 		--with-pgport=5432 		--with-system-tzdata=/usr/share/zoneinfo 		--prefix=/usr/local 		--with-includes=/usr/local/include 		--with-libraries=/usr/local/lib 		--with-gssapi 		--with-icu 		--with-ldap 		--with-libcurl 		--with-liburing 		--with-libxml 		--with-libxslt 		--with-llvm 		--with-lz4 		--with-openssl 		--with-perl 		--with-python 		--with-tcl 		--with-zstd 	; 	make -j "$(nproc)" world-bin; 	make install-world-bin; 	make -C contrib install; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 			| grep -v -e perl -e python -e tcl 	)"; 	apk add --no-cache --virtual .postgresql-rundeps 		$runDeps 		bash 		tzdata 		zstd 		icu-data-full 		$([ "$(apk --print-arch)" != 'ppc64le' ] && echo 'nss_wrapper') 	; 	apk del --no-network .build-deps; 	cd /; 	rm -rf 		/usr/src/postgresql 		/usr/local/share/doc 		/usr/local/share/man 	; 		postgres --version # buildkit
# Wed, 16 Dec 2026 02:54:28 GMT
RUN set -eux; 	cp -v /usr/local/share/postgresql/postgresql.conf.sample /usr/local/share/postgresql/postgresql.conf.sample.orig; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/local/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/local/share/postgresql/postgresql.conf.sample # buildkit
# Wed, 16 Dec 2026 02:54:28 GMT
ENV PGDATA=/var/lib/postgresql/19/docker
# Wed, 16 Dec 2026 02:54:28 GMT
VOLUME [/var/lib/postgresql]
# Wed, 16 Dec 2026 02:54:29 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 02:54:29 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Wed, 16 Dec 2026 02:54:29 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:54:29 GMT
STOPSIGNAL SIGINT
# Wed, 16 Dec 2026 02:54:29 GMT
EXPOSE map[5432/tcp:{}]
# Wed, 16 Dec 2026 02:54:29 GMT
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
	-	`sha256:288fa8dae723998a54dac56af9da236b22d73c20145df6294a87af6af05bdb0f`  
		Last Modified: Wed, 16 Dec 2026 02:57:51 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4fbba25a150dd718ce83b1c19e45debafc934fd672a0cd028579a73680b2202e`  
		Last Modified: Wed, 16 Dec 2026 02:58:10 GMT  
		Size: 124.6 MB (124586531 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:06e1d19d15e242d1319db2a87b7fb758ae4846a86069adbf6a58c8e4af5a370a`  
		Last Modified: Wed, 16 Dec 2026 02:57:51 GMT  
		Size: 21.2 KB (21201 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cf3ac12d876cff9d4fd7868f6cd8201e4ec4662ade611b87f0f6649739e93fb9`  
		Last Modified: Wed, 16 Dec 2026 02:57:51 GMT  
		Size: 6.2 KB (6178 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e90aef870c46ddeb99bcdffdac5fe7324fde69fdd7305c698960ef98cb6add68`  
		Last Modified: Wed, 16 Dec 2026 02:57:53 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:19-alpine3.24` - unknown; unknown

```console
$ docker pull postgres@sha256:dd0822709f14945bd5cf7d878d29bbd314241d5aa697e6e03b1c827133802ff2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **675.8 KB (675786 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a40913e4bd4f063601e2f3a1e3050585c309708e67e96abeafafcaf62e26a182`

```dockerfile
```

-	Layers:
	-	`sha256:dd35b8224e5b9eee02c1c06e09ad94855c2bef8c571a0019d221bb7dd4f12d9c`  
		Last Modified: Wed, 16 Dec 2026 02:57:52 GMT  
		Size: 637.3 KB (637325 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6f24e160762a1798bf79a409b3c26112440018adc41b22eb9edf2fb69c22a9a6`  
		Last Modified: Wed, 16 Dec 2026 02:57:51 GMT  
		Size: 38.5 KB (38461 bytes)  
		MIME: application/vnd.in-toto+json

### `postgres:19-alpine3.24` - linux; s390x

```console
$ docker pull postgres@sha256:c7ec014e3a88b8e722f3df29606f1a53adf61fc9ae796ef2064e05a08473929d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **132.7 MB (132651792 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:64631eb9aa21970f74f2794988aade0de129da8633712de142fa0e0a93533f3a`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["postgres"]`

```dockerfile
# Thu, 05 Nov 2026 17:59:34 GMT
ADD alpine-minirootfs-3.24.4-s390x.tar.gz / # buildkit
# Thu, 05 Nov 2026 17:59:34 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 00:53:35 GMT
RUN set -eux; 	addgroup -g 70 -S postgres; 	adduser -u 70 -S -D -G postgres -H -h /var/lib/postgresql -s /bin/sh postgres; 		install --verbose --directory --owner postgres --group postgres --mode 1777 /var/lib/postgresql; 		install --verbose --directory --owner postgres --group postgres --mode 3777 /run/postgresql # buildkit
# Wed, 16 Dec 2026 00:53:46 GMT
ENV GOSU_VERSION=1.20
# Wed, 16 Dec 2026 00:53:46 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 16 Dec 2026 00:53:46 GMT
ENV LANG=en_US.utf8
# Wed, 16 Dec 2026 00:53:48 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 16 Dec 2026 00:53:48 GMT
ENV PG_MAJOR=19
# Wed, 16 Dec 2026 00:53:48 GMT
ENV PG_VERSION=19.0
# Wed, 16 Dec 2026 00:53:48 GMT
ENV PG_SHA256=a89fd70efbad6a08c7dbed8d4872e3af30170d9e5ca9dc7906523be95b4e692d
# Wed, 16 Dec 2026 00:53:48 GMT
ENV DOCKER_PG_LLVM_DEPS=llvm22-dev 		clang22
# Wed, 16 Dec 2026 01:01:11 GMT
RUN set -eux; 		wget -O postgresql.tar.bz2 "https://ftp.postgresql.org/pub/source/v$PG_VERSION/postgresql-$PG_VERSION.tar.bz2"; 	echo "$PG_SHA256 *postgresql.tar.bz2" | sha256sum -c -; 	mkdir -p /usr/src/postgresql; 	tar 		--extract 		--file postgresql.tar.bz2 		--directory /usr/src/postgresql 		--strip-components 1 	; 	rm postgresql.tar.bz2; 		apk add --no-cache --virtual .build-deps 		$DOCKER_PG_LLVM_DEPS 		bison 		coreutils 		dpkg-dev dpkg 		flex 		g++ 		gcc 		krb5-dev 		libc-dev 		libedit-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		openldap-dev 		openssl-dev 		perl-dev 		perl-ipc-run 		perl-utils 		python3-dev 		tcl-dev 		util-linux-dev 		zlib-dev 		icu-dev 		lz4-dev 		zstd-dev 		curl-dev 		liburing-dev 	; 		cd /usr/src/postgresql; 	awk '$1 == "#define" && $2 == "DEFAULT_PGSOCKET_DIR" && $3 == "\"/tmp\"" { $3 = "\"/run/postgresql\""; print; next } { print }' src/include/pg_config_manual.h > src/include/pg_config_manual.h.new; 	grep '/run/postgresql' src/include/pg_config_manual.h.new; 	mv src/include/pg_config_manual.h.new src/include/pg_config_manual.h; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 		export LLVM_CONFIG="/usr/lib/llvm22/bin/llvm-config"; 	export CLANG=clang-22; 		./configure 		--enable-option-checking=fatal 		--build="$gnuArch" 		--enable-integer-datetimes 		--enable-tap-tests 		--disable-rpath 		--with-uuid=e2fs 		--with-pgport=5432 		--with-system-tzdata=/usr/share/zoneinfo 		--prefix=/usr/local 		--with-includes=/usr/local/include 		--with-libraries=/usr/local/lib 		--with-gssapi 		--with-icu 		--with-ldap 		--with-libcurl 		--with-liburing 		--with-libxml 		--with-libxslt 		--with-llvm 		--with-lz4 		--with-openssl 		--with-perl 		--with-python 		--with-tcl 		--with-zstd 	; 	make -j "$(nproc)" world-bin; 	make install-world-bin; 	make -C contrib install; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 			| grep -v -e perl -e python -e tcl 	)"; 	apk add --no-cache --virtual .postgresql-rundeps 		$runDeps 		bash 		tzdata 		zstd 		icu-data-full 		$([ "$(apk --print-arch)" != 'ppc64le' ] && echo 'nss_wrapper') 	; 	apk del --no-network .build-deps; 	cd /; 	rm -rf 		/usr/src/postgresql 		/usr/local/share/doc 		/usr/local/share/man 	; 		postgres --version # buildkit
# Wed, 16 Dec 2026 01:01:13 GMT
RUN set -eux; 	cp -v /usr/local/share/postgresql/postgresql.conf.sample /usr/local/share/postgresql/postgresql.conf.sample.orig; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/local/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/local/share/postgresql/postgresql.conf.sample # buildkit
# Wed, 16 Dec 2026 01:01:13 GMT
ENV PGDATA=/var/lib/postgresql/19/docker
# Wed, 16 Dec 2026 01:01:13 GMT
VOLUME [/var/lib/postgresql]
# Wed, 16 Dec 2026 01:01:15 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 01:01:18 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Wed, 16 Dec 2026 01:01:18 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 01:01:18 GMT
STOPSIGNAL SIGINT
# Wed, 16 Dec 2026 01:01:18 GMT
EXPOSE map[5432/tcp:{}]
# Wed, 16 Dec 2026 01:01:18 GMT
CMD ["postgres"]
```

-	Layers:
	-	`sha256:f6c87f14eed8192c7e7f03f26f84cfe5203d90e32c61d885929f4567d4731497`  
		Last Modified: Thu, 05 Nov 2026 17:59:43 GMT  
		Size: 3.7 MB (3720670 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f881153407b98f4c24823be3f311eb7b007ff3c295824f9d8ae2c4edc17f20d2`  
		Last Modified: Wed, 16 Dec 2026 01:02:17 GMT  
		Size: 999.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:00ab4864090f3a5c2b6f26cf718f217a00a2df3afbb119024de99734618c3dc6`  
		Last Modified: Wed, 16 Dec 2026 01:02:17 GMT  
		Size: 875.4 KB (875352 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9c5915ddb4456debd87f4e1f24221f52de5513b699c969fa8c17df0435d8a7b7`  
		Last Modified: Wed, 16 Dec 2026 00:54:13 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d680ccc4cc2e4bc4c9215e322add985019e5fbf332535fd5eab59d9b1bc9dfb9`  
		Last Modified: Wed, 16 Dec 2026 01:02:33 GMT  
		Size: 128.0 MB (128027091 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:039ca545b5588222a4c3c37d5e5d9a081eb88d4b97f5f381f0f7f2a3db056d16`  
		Last Modified: Wed, 16 Dec 2026 01:02:19 GMT  
		Size: 21.2 KB (21203 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:781c102a2f7974e059751dc33d67bccb202e8b30018731e07485c79210485448`  
		Last Modified: Wed, 16 Dec 2026 01:02:19 GMT  
		Size: 6.2 KB (6176 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:22715a348e26ef619ee6c557b97503a5389b70f77c700cbaf0b3528bf13e3d1d`  
		Last Modified: Wed, 16 Dec 2026 01:02:20 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:19-alpine3.24` - unknown; unknown

```console
$ docker pull postgres@sha256:5c09eb2ac876b190cd06d814969ee195ccd716a72c78932941c00c37fe47287c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **675.6 KB (675598 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c3cac31afee0f50439c5c2d9525bea7d984dbb6499de5f3a24e4e63f5d2ab4c7`

```dockerfile
```

-	Layers:
	-	`sha256:7812ac775331955365fb527b7b72f2a73cc36a73e281c6b3a77565e52a272603`  
		Last Modified: Wed, 16 Dec 2026 01:02:17 GMT  
		Size: 637.2 KB (637185 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5e14ae2f0bd4c67d72d440ba98d1dad2e98a5bc5663c62a3054be179b58fc179`  
		Last Modified: Wed, 16 Dec 2026 01:02:17 GMT  
		Size: 38.4 KB (38413 bytes)  
		MIME: application/vnd.in-toto+json
