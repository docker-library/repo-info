## `postgres:17-alpine3.24`

```console
$ docker pull postgres@sha256:1434f46a5c2d27b525ed495d942cc571293482ce0524786a4120fc11247fea17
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

### `postgres:17-alpine3.24` - linux; amd64

```console
$ docker pull postgres@sha256:44422f7e5faecb6785c6e909a2b5ffc890d68e0d20950b4baee80e2dd3c7854d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **122.6 MB (122633869 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1fcb9378fd8458b5d3a260e77d3bdc06c221c1dd34736718ea465d8253c700c3`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["postgres"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:28 GMT
ADD alpine-minirootfs-3.24.4-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:28 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 01:19:36 GMT
RUN set -eux; 	addgroup -g 70 -S postgres; 	adduser -u 70 -S -D -G postgres -H -h /var/lib/postgresql -s /bin/sh postgres; 		install --verbose --directory --owner postgres --group postgres --mode 1777 /var/lib/postgresql; 		install --verbose --directory --owner postgres --group postgres --mode 3777 /run/postgresql # buildkit
# Tue, 08 Dec 2026 01:19:38 GMT
ENV GOSU_VERSION=1.20
# Tue, 08 Dec 2026 01:19:38 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 01:19:38 GMT
ENV LANG=en_US.utf8
# Tue, 08 Dec 2026 01:19:38 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Tue, 08 Dec 2026 01:19:38 GMT
ENV PG_MAJOR=17
# Tue, 08 Dec 2026 01:19:38 GMT
ENV PG_VERSION=17.12
# Tue, 08 Dec 2026 01:19:38 GMT
ENV PG_SHA256=9cf136a703d8ee2f83465c43be4e9e8e7930c82b0bfba13be7e2537be769ac55
# Tue, 08 Dec 2026 01:19:38 GMT
ENV DOCKER_PG_LLVM_DEPS=llvm22-dev 		clang22
# Tue, 08 Dec 2026 01:22:09 GMT
RUN set -eux; 		wget -O postgresql.tar.bz2 "https://ftp.postgresql.org/pub/source/v$PG_VERSION/postgresql-$PG_VERSION.tar.bz2"; 	echo "$PG_SHA256 *postgresql.tar.bz2" | sha256sum -c -; 	mkdir -p /usr/src/postgresql; 	tar 		--extract 		--file postgresql.tar.bz2 		--directory /usr/src/postgresql 		--strip-components 1 	; 	rm postgresql.tar.bz2; 		apk add --no-cache --virtual .build-deps 		$DOCKER_PG_LLVM_DEPS 		bison 		coreutils 		dpkg-dev dpkg 		flex 		g++ 		gcc 		krb5-dev 		libc-dev 		libedit-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		openldap-dev 		openssl-dev 		perl-dev 		perl-ipc-run 		perl-utils 		python3-dev 		tcl-dev 		util-linux-dev 		zlib-dev 		icu-dev 		lz4-dev 		zstd-dev 	; 		cd /usr/src/postgresql; 	awk '$1 == "#define" && $2 == "DEFAULT_PGSOCKET_DIR" && $3 == "\"/tmp\"" { $3 = "\"/run/postgresql\""; print; next } { print }' src/include/pg_config_manual.h > src/include/pg_config_manual.h.new; 	grep '/run/postgresql' src/include/pg_config_manual.h.new; 	mv src/include/pg_config_manual.h.new src/include/pg_config_manual.h; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 		export LLVM_CONFIG="/usr/lib/llvm22/bin/llvm-config"; 	export CLANG=clang-22; 		./configure 		--enable-option-checking=fatal 		--build="$gnuArch" 		--enable-integer-datetimes 		--enable-tap-tests 		--disable-rpath 		--with-uuid=e2fs 		--with-pgport=5432 		--with-system-tzdata=/usr/share/zoneinfo 		--prefix=/usr/local 		--with-includes=/usr/local/include 		--with-libraries=/usr/local/lib 		--with-gssapi 		--with-icu 		--with-ldap 		--with-libxml 		--with-libxslt 		--with-llvm 		--with-lz4 		--with-openssl 		--with-perl 		--with-python 		--with-tcl 		--with-zstd 	; 	make -j "$(nproc)" world-bin; 	make install-world-bin; 	make -C contrib install; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 			| grep -v -e perl -e python -e tcl 	)"; 	apk add --no-cache --virtual .postgresql-rundeps 		$runDeps 		bash 		tzdata 		zstd 		icu-data-full 		$([ "$(apk --print-arch)" != 'ppc64le' ] && echo 'nss_wrapper') 	; 	apk del --no-network .build-deps; 	cd /; 	rm -rf 		/usr/src/postgresql 		/usr/local/share/doc 		/usr/local/share/man 	; 		postgres --version # buildkit
# Tue, 08 Dec 2026 01:22:09 GMT
RUN set -eux; 	cp -v /usr/local/share/postgresql/postgresql.conf.sample /usr/local/share/postgresql/postgresql.conf.sample.orig; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/local/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/local/share/postgresql/postgresql.conf.sample # buildkit
# Tue, 08 Dec 2026 01:22:09 GMT
ENV PGDATA=/var/lib/postgresql/data
# Tue, 08 Dec 2026 01:22:09 GMT
RUN install --verbose --directory --owner postgres --group postgres --mode 1777 "$PGDATA" # buildkit
# Tue, 08 Dec 2026 01:22:09 GMT
VOLUME [/var/lib/postgresql/data]
# Tue, 08 Dec 2026 01:22:09 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 01:22:09 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Tue, 08 Dec 2026 01:22:09 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 01:22:09 GMT
STOPSIGNAL SIGINT
# Tue, 08 Dec 2026 01:22:09 GMT
EXPOSE map[5432/tcp:{}]
# Tue, 08 Dec 2026 01:22:09 GMT
CMD ["postgres"]
```

-	Layers:
	-	`sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17`  
		Last Modified: Thu, 05 Nov 2026 18:00:35 GMT  
		Size: 3.9 MB (3853673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b1762852c9cedd4f069e05f15b938b7e4a21beec0e425cb42f8f727a767ca9b9`  
		Last Modified: Tue, 08 Dec 2026 01:22:26 GMT  
		Size: 996.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:de8849ac953a38cf00909b331ca3d2296a5c04f73fae3692cb28e10a0188aaea`  
		Last Modified: Tue, 08 Dec 2026 01:22:26 GMT  
		Size: 901.1 KB (901102 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:27115bee9bba38537a9baecffa603109e102afc534498ef3c481aa04707d7652`  
		Last Modified: Tue, 08 Dec 2026 01:22:27 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:378d7c6040a0fffa2b65253d0200602b99e33c6a193c282d1c25e138fc6b56d4`  
		Last Modified: Tue, 08 Dec 2026 01:22:29 GMT  
		Size: 117.9 MB (117861524 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:463157af70e0d5856ff4d85c2b902b559ed550a2ddd7f857211eadbbe9b444d1`  
		Last Modified: Tue, 08 Dec 2026 01:22:27 GMT  
		Size: 10.0 KB (10000 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:141d29090b5d7031daf786cceac7634845d37e466d569d6f9bfdf5b5c3cc066a`  
		Last Modified: Tue, 08 Dec 2026 01:22:28 GMT  
		Size: 169.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5c8e656b2871c1cc15f51d29104701cd2c72141a9e12cb48b78c4c7e3d230f92`  
		Last Modified: Tue, 08 Dec 2026 01:22:28 GMT  
		Size: 6.1 KB (6105 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b164cb77c5150ffac71cbb21c070dfec580d62899bd792db5eb3de9d83651c0b`  
		Last Modified: Tue, 08 Dec 2026 01:22:29 GMT  
		Size: 184.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:17-alpine3.24` - unknown; unknown

```console
$ docker pull postgres@sha256:0ba4d458bfbfa5c51a548a442dd7d55bff4f02d888899e82073466bfe4f4fc3a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **636.6 KB (636623 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:61814ffdaf0152b61061b6bedff5f3d46054f3fb9b11fb5445df7827c129e9ae`

```dockerfile
```

-	Layers:
	-	`sha256:da9a5ee6dab5fd1ebc1e44c8cdce35077d6d912bee89cde973df0888f0abcec9`  
		Last Modified: Tue, 08 Dec 2026 01:22:27 GMT  
		Size: 597.4 KB (597420 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:081e37fe8df0951393ed5d374e7c933cb476eee6356a50b462d06e4750aa0567`  
		Last Modified: Tue, 08 Dec 2026 01:22:26 GMT  
		Size: 39.2 KB (39203 bytes)  
		MIME: application/vnd.in-toto+json

### `postgres:17-alpine3.24` - linux; arm variant v6

```console
$ docker pull postgres@sha256:3d39a335861c1156fecb3dd258d671c0300525ce5faea4fa28b8aeba1c28fd7e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **118.4 MB (118368932 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3541e5efadbd2099da90eb46835156adf071865f39142e580e7b1ec9569cbca2`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["postgres"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:33 GMT
ADD alpine-minirootfs-3.24.4-armhf.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:33 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 01:33:54 GMT
RUN set -eux; 	addgroup -g 70 -S postgres; 	adduser -u 70 -S -D -G postgres -H -h /var/lib/postgresql -s /bin/sh postgres; 		install --verbose --directory --owner postgres --group postgres --mode 1777 /var/lib/postgresql; 		install --verbose --directory --owner postgres --group postgres --mode 3777 /run/postgresql # buildkit
# Tue, 08 Dec 2026 01:33:58 GMT
ENV GOSU_VERSION=1.20
# Tue, 08 Dec 2026 01:33:58 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 01:33:58 GMT
ENV LANG=en_US.utf8
# Tue, 08 Dec 2026 01:33:58 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Tue, 08 Dec 2026 01:33:58 GMT
ENV PG_MAJOR=17
# Tue, 08 Dec 2026 01:33:58 GMT
ENV PG_VERSION=17.12
# Tue, 08 Dec 2026 01:33:58 GMT
ENV PG_SHA256=9cf136a703d8ee2f83465c43be4e9e8e7930c82b0bfba13be7e2537be769ac55
# Tue, 08 Dec 2026 01:33:58 GMT
ENV DOCKER_PG_LLVM_DEPS=llvm22-dev 		clang22
# Tue, 08 Dec 2026 01:37:21 GMT
RUN set -eux; 		wget -O postgresql.tar.bz2 "https://ftp.postgresql.org/pub/source/v$PG_VERSION/postgresql-$PG_VERSION.tar.bz2"; 	echo "$PG_SHA256 *postgresql.tar.bz2" | sha256sum -c -; 	mkdir -p /usr/src/postgresql; 	tar 		--extract 		--file postgresql.tar.bz2 		--directory /usr/src/postgresql 		--strip-components 1 	; 	rm postgresql.tar.bz2; 		apk add --no-cache --virtual .build-deps 		$DOCKER_PG_LLVM_DEPS 		bison 		coreutils 		dpkg-dev dpkg 		flex 		g++ 		gcc 		krb5-dev 		libc-dev 		libedit-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		openldap-dev 		openssl-dev 		perl-dev 		perl-ipc-run 		perl-utils 		python3-dev 		tcl-dev 		util-linux-dev 		zlib-dev 		icu-dev 		lz4-dev 		zstd-dev 	; 		cd /usr/src/postgresql; 	awk '$1 == "#define" && $2 == "DEFAULT_PGSOCKET_DIR" && $3 == "\"/tmp\"" { $3 = "\"/run/postgresql\""; print; next } { print }' src/include/pg_config_manual.h > src/include/pg_config_manual.h.new; 	grep '/run/postgresql' src/include/pg_config_manual.h.new; 	mv src/include/pg_config_manual.h.new src/include/pg_config_manual.h; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 		export LLVM_CONFIG="/usr/lib/llvm22/bin/llvm-config"; 	export CLANG=clang-22; 		./configure 		--enable-option-checking=fatal 		--build="$gnuArch" 		--enable-integer-datetimes 		--enable-tap-tests 		--disable-rpath 		--with-uuid=e2fs 		--with-pgport=5432 		--with-system-tzdata=/usr/share/zoneinfo 		--prefix=/usr/local 		--with-includes=/usr/local/include 		--with-libraries=/usr/local/lib 		--with-gssapi 		--with-icu 		--with-ldap 		--with-libxml 		--with-libxslt 		--with-llvm 		--with-lz4 		--with-openssl 		--with-perl 		--with-python 		--with-tcl 		--with-zstd 	; 	make -j "$(nproc)" world-bin; 	make install-world-bin; 	make -C contrib install; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 			| grep -v -e perl -e python -e tcl 	)"; 	apk add --no-cache --virtual .postgresql-rundeps 		$runDeps 		bash 		tzdata 		zstd 		icu-data-full 		$([ "$(apk --print-arch)" != 'ppc64le' ] && echo 'nss_wrapper') 	; 	apk del --no-network .build-deps; 	cd /; 	rm -rf 		/usr/src/postgresql 		/usr/local/share/doc 		/usr/local/share/man 	; 		postgres --version # buildkit
# Tue, 08 Dec 2026 01:37:21 GMT
RUN set -eux; 	cp -v /usr/local/share/postgresql/postgresql.conf.sample /usr/local/share/postgresql/postgresql.conf.sample.orig; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/local/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/local/share/postgresql/postgresql.conf.sample # buildkit
# Tue, 08 Dec 2026 01:37:21 GMT
ENV PGDATA=/var/lib/postgresql/data
# Tue, 08 Dec 2026 01:37:21 GMT
RUN install --verbose --directory --owner postgres --group postgres --mode 1777 "$PGDATA" # buildkit
# Tue, 08 Dec 2026 01:37:21 GMT
VOLUME [/var/lib/postgresql/data]
# Tue, 08 Dec 2026 01:37:21 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 01:37:21 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Tue, 08 Dec 2026 01:37:21 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 01:37:21 GMT
STOPSIGNAL SIGINT
# Tue, 08 Dec 2026 01:37:21 GMT
EXPOSE map[5432/tcp:{}]
# Tue, 08 Dec 2026 01:37:21 GMT
CMD ["postgres"]
```

-	Layers:
	-	`sha256:bbbd9a2247710d6d877faf0dc146019901aef9271f5acb2dfc6fd59a9f3d0916`  
		Last Modified: Thu, 05 Nov 2026 18:00:37 GMT  
		Size: 3.6 MB (3558401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f71f1890f3d3f3396ba5db67d6e6b1878dee199e4a54c6be2f5eccc49a4f2688`  
		Last Modified: Tue, 08 Dec 2026 01:37:35 GMT  
		Size: 998.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d72c899c4943b2384896708e9509e50bea9a195ebdad35afe9c3e31c386aeadd`  
		Last Modified: Tue, 08 Dec 2026 01:37:35 GMT  
		Size: 865.4 KB (865395 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f172c4db89e6de13eaedd5bc94eb66d7cd4a4da1563e9d9d88b2f1d838091201`  
		Last Modified: Tue, 08 Dec 2026 01:37:35 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1683cc8af2885750aab980a304e902b7e52e9c5a7f591c5b624014cbb8dde056`  
		Last Modified: Tue, 08 Dec 2026 01:37:38 GMT  
		Size: 113.9 MB (113927572 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d69dc1819e4c1106edb670bebc2db869a3dae23297a213bf08cfead36b8ce719`  
		Last Modified: Tue, 08 Dec 2026 01:37:36 GMT  
		Size: 10.0 KB (9997 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a9c213f792e510e42f3e40be41e657deca0465e6515ad83069c26285c4d5ac6e`  
		Last Modified: Tue, 08 Dec 2026 01:37:36 GMT  
		Size: 168.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:975e6c98e11385aabc57f70af698d2e6a0fb17c47fd2ae715c6bfe5a0c4877ce`  
		Last Modified: Tue, 08 Dec 2026 01:37:36 GMT  
		Size: 6.1 KB (6103 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bbf736fb7b078778d125897336c3fd8dd29568ef285c5e76f96e939b74b19339`  
		Last Modified: Tue, 08 Dec 2026 01:37:37 GMT  
		Size: 182.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:17-alpine3.24` - unknown; unknown

```console
$ docker pull postgres@sha256:ef3fe0f95e48dc8cd6b5af66d92ec6cb289100b764b82d1a815a0dab99b6492b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **39.1 KB (39126 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5457169d8488ff3c4789ee6c6a36fddfaa9090b2ded67ddb83356aea9b065fc2`

```dockerfile
```

-	Layers:
	-	`sha256:d1282834b2ddf2aa554d39f0f5a8ee59e09df886821b31947af290e698efb489`  
		Last Modified: Tue, 08 Dec 2026 01:37:35 GMT  
		Size: 39.1 KB (39126 bytes)  
		MIME: application/vnd.in-toto+json

### `postgres:17-alpine3.24` - linux; arm variant v7

```console
$ docker pull postgres@sha256:a16386bd75fa1eff657617c8283643429a29efd336e2a8a135fec6b0f8ac3520
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **111.7 MB (111673011 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:03347d34b7fc354936b3cd9a6e85e30480c168ce589e4fb761ab9118669beffc`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["postgres"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:33 GMT
ADD alpine-minirootfs-3.24.4-armv7.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:33 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 01:46:22 GMT
RUN set -eux; 	addgroup -g 70 -S postgres; 	adduser -u 70 -S -D -G postgres -H -h /var/lib/postgresql -s /bin/sh postgres; 		install --verbose --directory --owner postgres --group postgres --mode 1777 /var/lib/postgresql; 		install --verbose --directory --owner postgres --group postgres --mode 3777 /run/postgresql # buildkit
# Tue, 08 Dec 2026 01:46:24 GMT
ENV GOSU_VERSION=1.20
# Tue, 08 Dec 2026 01:46:24 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 01:46:24 GMT
ENV LANG=en_US.utf8
# Tue, 08 Dec 2026 01:46:24 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Tue, 08 Dec 2026 01:46:24 GMT
ENV PG_MAJOR=17
# Tue, 08 Dec 2026 01:46:24 GMT
ENV PG_VERSION=17.12
# Tue, 08 Dec 2026 01:46:24 GMT
ENV PG_SHA256=9cf136a703d8ee2f83465c43be4e9e8e7930c82b0bfba13be7e2537be769ac55
# Tue, 08 Dec 2026 01:46:24 GMT
ENV DOCKER_PG_LLVM_DEPS=llvm22-dev 		clang22
# Tue, 08 Dec 2026 01:49:37 GMT
RUN set -eux; 		wget -O postgresql.tar.bz2 "https://ftp.postgresql.org/pub/source/v$PG_VERSION/postgresql-$PG_VERSION.tar.bz2"; 	echo "$PG_SHA256 *postgresql.tar.bz2" | sha256sum -c -; 	mkdir -p /usr/src/postgresql; 	tar 		--extract 		--file postgresql.tar.bz2 		--directory /usr/src/postgresql 		--strip-components 1 	; 	rm postgresql.tar.bz2; 		apk add --no-cache --virtual .build-deps 		$DOCKER_PG_LLVM_DEPS 		bison 		coreutils 		dpkg-dev dpkg 		flex 		g++ 		gcc 		krb5-dev 		libc-dev 		libedit-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		openldap-dev 		openssl-dev 		perl-dev 		perl-ipc-run 		perl-utils 		python3-dev 		tcl-dev 		util-linux-dev 		zlib-dev 		icu-dev 		lz4-dev 		zstd-dev 	; 		cd /usr/src/postgresql; 	awk '$1 == "#define" && $2 == "DEFAULT_PGSOCKET_DIR" && $3 == "\"/tmp\"" { $3 = "\"/run/postgresql\""; print; next } { print }' src/include/pg_config_manual.h > src/include/pg_config_manual.h.new; 	grep '/run/postgresql' src/include/pg_config_manual.h.new; 	mv src/include/pg_config_manual.h.new src/include/pg_config_manual.h; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 		export LLVM_CONFIG="/usr/lib/llvm22/bin/llvm-config"; 	export CLANG=clang-22; 		./configure 		--enable-option-checking=fatal 		--build="$gnuArch" 		--enable-integer-datetimes 		--enable-tap-tests 		--disable-rpath 		--with-uuid=e2fs 		--with-pgport=5432 		--with-system-tzdata=/usr/share/zoneinfo 		--prefix=/usr/local 		--with-includes=/usr/local/include 		--with-libraries=/usr/local/lib 		--with-gssapi 		--with-icu 		--with-ldap 		--with-libxml 		--with-libxslt 		--with-llvm 		--with-lz4 		--with-openssl 		--with-perl 		--with-python 		--with-tcl 		--with-zstd 	; 	make -j "$(nproc)" world-bin; 	make install-world-bin; 	make -C contrib install; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 			| grep -v -e perl -e python -e tcl 	)"; 	apk add --no-cache --virtual .postgresql-rundeps 		$runDeps 		bash 		tzdata 		zstd 		icu-data-full 		$([ "$(apk --print-arch)" != 'ppc64le' ] && echo 'nss_wrapper') 	; 	apk del --no-network .build-deps; 	cd /; 	rm -rf 		/usr/src/postgresql 		/usr/local/share/doc 		/usr/local/share/man 	; 		postgres --version # buildkit
# Tue, 08 Dec 2026 01:49:37 GMT
RUN set -eux; 	cp -v /usr/local/share/postgresql/postgresql.conf.sample /usr/local/share/postgresql/postgresql.conf.sample.orig; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/local/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/local/share/postgresql/postgresql.conf.sample # buildkit
# Tue, 08 Dec 2026 01:49:37 GMT
ENV PGDATA=/var/lib/postgresql/data
# Tue, 08 Dec 2026 01:49:37 GMT
RUN install --verbose --directory --owner postgres --group postgres --mode 1777 "$PGDATA" # buildkit
# Tue, 08 Dec 2026 01:49:37 GMT
VOLUME [/var/lib/postgresql/data]
# Tue, 08 Dec 2026 01:49:37 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 01:49:37 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Tue, 08 Dec 2026 01:49:37 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 01:49:37 GMT
STOPSIGNAL SIGINT
# Tue, 08 Dec 2026 01:49:37 GMT
EXPOSE map[5432/tcp:{}]
# Tue, 08 Dec 2026 01:49:37 GMT
CMD ["postgres"]
```

-	Layers:
	-	`sha256:65a28aac190acedef9641ef1fe0a534d87761f771c07944b54d40fcab2536913`  
		Last Modified: Thu, 05 Nov 2026 18:00:41 GMT  
		Size: 3.3 MB (3267733 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fb2922b17a830d55c901fd3f8a805886a9c0f95909dc1081fc7d45dee64bcb8c`  
		Last Modified: Tue, 08 Dec 2026 01:49:51 GMT  
		Size: 997.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c1886dd45f5900079a6b2623881541623aebc8598ed19172216269eed94bd961`  
		Last Modified: Tue, 08 Dec 2026 01:49:51 GMT  
		Size: 865.4 KB (865414 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1951bdc5aeaadda5b9bb90b3607eb44cfb340f37fb7b14604e885852e914282d`  
		Last Modified: Tue, 08 Dec 2026 01:49:51 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2883dbc15de862d1f8074486fe3cde562151bcbc1d0a109d2725b8a719cb5d3b`  
		Last Modified: Tue, 08 Dec 2026 01:49:54 GMT  
		Size: 107.5 MB (107522299 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:af3ba2b633a528c3cae7030cefbbcb0af68d6614ccd2aa1e0b65921028f14742`  
		Last Modified: Tue, 08 Dec 2026 01:49:52 GMT  
		Size: 10.0 KB (9998 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:527b37628ad4780e39a15b99e62afb29e6fea1e6e01f42e8fe93d6e0b3a23e51`  
		Last Modified: Tue, 08 Dec 2026 01:49:53 GMT  
		Size: 169.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dca14684fc01250fb07bcae5c2e61edc8bfedc14b4274f3e902f2d828d26dbd0`  
		Last Modified: Tue, 08 Dec 2026 01:49:53 GMT  
		Size: 6.1 KB (6102 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6e0968c2b0af79d9f617e573cc9e274df7a213fc36322b1f92fac4bcd6d0cf18`  
		Last Modified: Tue, 08 Dec 2026 01:49:54 GMT  
		Size: 183.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:17-alpine3.24` - unknown; unknown

```console
$ docker pull postgres@sha256:1e2c9cb032b2e4ad5f455af85b960f3bb01528e3d70e718134b9460a874b163e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **636.1 KB (636131 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0ac8c3a43d9de8706dc5242d8967a30cc9bcbbe30aaed243ec83ff51acab603e`

```dockerfile
```

-	Layers:
	-	`sha256:2245460afe8f15dd27d3b3d6a8659d20d5924767c2bd46cfa775afdcbff25bf2`  
		Last Modified: Tue, 08 Dec 2026 01:49:51 GMT  
		Size: 596.8 KB (596790 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:02927bbcf9496d389d2da9e93708233b1045658a3942f542322bbe447c00aa96`  
		Last Modified: Tue, 08 Dec 2026 01:49:51 GMT  
		Size: 39.3 KB (39341 bytes)  
		MIME: application/vnd.in-toto+json

### `postgres:17-alpine3.24` - linux; arm64 variant v8

```console
$ docker pull postgres@sha256:091d23f514205f04077b90aa708360b90a0f94cabf6324e5c421bf7dc7a31ac5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **120.7 MB (120678740 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0d7aa0dfc3eff15a06ef791f1b998d694193234462f276866fa8c1004ea842fc`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["postgres"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:31 GMT
ADD alpine-minirootfs-3.24.4-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:31 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 01:22:35 GMT
RUN set -eux; 	addgroup -g 70 -S postgres; 	adduser -u 70 -S -D -G postgres -H -h /var/lib/postgresql -s /bin/sh postgres; 		install --verbose --directory --owner postgres --group postgres --mode 1777 /var/lib/postgresql; 		install --verbose --directory --owner postgres --group postgres --mode 3777 /run/postgresql # buildkit
# Tue, 08 Dec 2026 01:22:39 GMT
ENV GOSU_VERSION=1.20
# Tue, 08 Dec 2026 01:22:39 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 01:22:39 GMT
ENV LANG=en_US.utf8
# Tue, 08 Dec 2026 01:22:39 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Tue, 08 Dec 2026 01:22:39 GMT
ENV PG_MAJOR=17
# Tue, 08 Dec 2026 01:22:39 GMT
ENV PG_VERSION=17.12
# Tue, 08 Dec 2026 01:22:39 GMT
ENV PG_SHA256=9cf136a703d8ee2f83465c43be4e9e8e7930c82b0bfba13be7e2537be769ac55
# Tue, 08 Dec 2026 01:22:39 GMT
ENV DOCKER_PG_LLVM_DEPS=llvm22-dev 		clang22
# Tue, 08 Dec 2026 01:25:12 GMT
RUN set -eux; 		wget -O postgresql.tar.bz2 "https://ftp.postgresql.org/pub/source/v$PG_VERSION/postgresql-$PG_VERSION.tar.bz2"; 	echo "$PG_SHA256 *postgresql.tar.bz2" | sha256sum -c -; 	mkdir -p /usr/src/postgresql; 	tar 		--extract 		--file postgresql.tar.bz2 		--directory /usr/src/postgresql 		--strip-components 1 	; 	rm postgresql.tar.bz2; 		apk add --no-cache --virtual .build-deps 		$DOCKER_PG_LLVM_DEPS 		bison 		coreutils 		dpkg-dev dpkg 		flex 		g++ 		gcc 		krb5-dev 		libc-dev 		libedit-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		openldap-dev 		openssl-dev 		perl-dev 		perl-ipc-run 		perl-utils 		python3-dev 		tcl-dev 		util-linux-dev 		zlib-dev 		icu-dev 		lz4-dev 		zstd-dev 	; 		cd /usr/src/postgresql; 	awk '$1 == "#define" && $2 == "DEFAULT_PGSOCKET_DIR" && $3 == "\"/tmp\"" { $3 = "\"/run/postgresql\""; print; next } { print }' src/include/pg_config_manual.h > src/include/pg_config_manual.h.new; 	grep '/run/postgresql' src/include/pg_config_manual.h.new; 	mv src/include/pg_config_manual.h.new src/include/pg_config_manual.h; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 		export LLVM_CONFIG="/usr/lib/llvm22/bin/llvm-config"; 	export CLANG=clang-22; 		./configure 		--enable-option-checking=fatal 		--build="$gnuArch" 		--enable-integer-datetimes 		--enable-tap-tests 		--disable-rpath 		--with-uuid=e2fs 		--with-pgport=5432 		--with-system-tzdata=/usr/share/zoneinfo 		--prefix=/usr/local 		--with-includes=/usr/local/include 		--with-libraries=/usr/local/lib 		--with-gssapi 		--with-icu 		--with-ldap 		--with-libxml 		--with-libxslt 		--with-llvm 		--with-lz4 		--with-openssl 		--with-perl 		--with-python 		--with-tcl 		--with-zstd 	; 	make -j "$(nproc)" world-bin; 	make install-world-bin; 	make -C contrib install; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 			| grep -v -e perl -e python -e tcl 	)"; 	apk add --no-cache --virtual .postgresql-rundeps 		$runDeps 		bash 		tzdata 		zstd 		icu-data-full 		$([ "$(apk --print-arch)" != 'ppc64le' ] && echo 'nss_wrapper') 	; 	apk del --no-network .build-deps; 	cd /; 	rm -rf 		/usr/src/postgresql 		/usr/local/share/doc 		/usr/local/share/man 	; 		postgres --version # buildkit
# Tue, 08 Dec 2026 01:25:12 GMT
RUN set -eux; 	cp -v /usr/local/share/postgresql/postgresql.conf.sample /usr/local/share/postgresql/postgresql.conf.sample.orig; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/local/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/local/share/postgresql/postgresql.conf.sample # buildkit
# Tue, 08 Dec 2026 01:25:12 GMT
ENV PGDATA=/var/lib/postgresql/data
# Tue, 08 Dec 2026 01:25:12 GMT
RUN install --verbose --directory --owner postgres --group postgres --mode 1777 "$PGDATA" # buildkit
# Tue, 08 Dec 2026 01:25:12 GMT
VOLUME [/var/lib/postgresql/data]
# Tue, 08 Dec 2026 01:25:12 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 01:25:12 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Tue, 08 Dec 2026 01:25:12 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 01:25:12 GMT
STOPSIGNAL SIGINT
# Tue, 08 Dec 2026 01:25:12 GMT
EXPOSE map[5432/tcp:{}]
# Tue, 08 Dec 2026 01:25:12 GMT
CMD ["postgres"]
```

-	Layers:
	-	`sha256:b90627b8f4292fd3cb63f0f27f0b11c37f04ba88ef3b78d4948ea0ace18c85e9`  
		Last Modified: Thu, 05 Nov 2026 18:00:38 GMT  
		Size: 4.2 MB (4190595 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2e4e6ca3539fc697ebbff6e81d9a75b116fa8422c8d129fae5846c5f0bdeebac`  
		Last Modified: Tue, 08 Dec 2026 01:25:28 GMT  
		Size: 996.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:38e05113024060b86ab61cf754f8352b60849742b54fbeaee1d13d765d94ff75`  
		Last Modified: Tue, 08 Dec 2026 01:25:28 GMT  
		Size: 852.8 KB (852810 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7e17f799185376effebfddff4180dabfa9261d98cab77dd76b76906830194269`  
		Last Modified: Tue, 08 Dec 2026 01:25:07 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24b41afe8fe0f97050291fd16713b0f0d9b481aeb48933d21f19ed10d0d3040b`  
		Last Modified: Tue, 08 Dec 2026 01:25:31 GMT  
		Size: 115.6 MB (115617761 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e6a5dc992fb393f56b4309ff7f92f5f588d42336442745c2bb47414804b61ce4`  
		Last Modified: Tue, 08 Dec 2026 01:25:28 GMT  
		Size: 10.0 KB (10001 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:623b021a5e78e1c2ec60d465a92dc8e2321a85cd6a153b475c746e80a91fbc3f`  
		Last Modified: Tue, 08 Dec 2026 01:25:29 GMT  
		Size: 171.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:142e8207ddddd5599ace1c1990a14d96a5bf932bba83f387ab25bd4b3e5933c3`  
		Last Modified: Tue, 08 Dec 2026 01:25:29 GMT  
		Size: 6.1 KB (6107 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2ade1ff1f9337a613cc0dfe419d7cf5febfc51148b557d2efa1d88cc0ad5641b`  
		Last Modified: Tue, 08 Dec 2026 01:25:29 GMT  
		Size: 183.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:17-alpine3.24` - unknown; unknown

```console
$ docker pull postgres@sha256:1f7a2d0c323e1ab897342b3b054b153d43834c393e432fa05d58b57b22cfa0d2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **636.2 KB (636175 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bcc3e4af595ea60ae20742f8f54f0a60e6e86984fe12f72274201358c5bfbd88`

```dockerfile
```

-	Layers:
	-	`sha256:266b16d6969c9ad47263810c122b85616e5aea8856a78efc0f629854e83189ac`  
		Last Modified: Tue, 08 Dec 2026 01:25:28 GMT  
		Size: 596.8 KB (596802 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4f532183d6dca37581459cda061b60b9fbff2f5bb636948074bb216b40056bb0`  
		Last Modified: Tue, 08 Dec 2026 01:25:28 GMT  
		Size: 39.4 KB (39373 bytes)  
		MIME: application/vnd.in-toto+json

### `postgres:17-alpine3.24` - linux; 386

```console
$ docker pull postgres@sha256:5fa4cb1d099858be419cf5102a9c754cd896509c85d1a8948e7963e00287ca8b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **129.2 MB (129224681 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a2231f82e9b5e0c58e21fe9c2331f623b434aab450d504bf3ac5225b3710d4a7`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["postgres"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:36 GMT
ADD alpine-minirootfs-3.24.4-x86.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:36 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 01:23:58 GMT
RUN set -eux; 	addgroup -g 70 -S postgres; 	adduser -u 70 -S -D -G postgres -H -h /var/lib/postgresql -s /bin/sh postgres; 		install --verbose --directory --owner postgres --group postgres --mode 1777 /var/lib/postgresql; 		install --verbose --directory --owner postgres --group postgres --mode 3777 /run/postgresql # buildkit
# Tue, 08 Dec 2026 01:24:01 GMT
ENV GOSU_VERSION=1.20
# Tue, 08 Dec 2026 01:24:01 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Tue, 08 Dec 2026 01:24:01 GMT
ENV LANG=en_US.utf8
# Tue, 08 Dec 2026 01:24:01 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Tue, 08 Dec 2026 01:24:01 GMT
ENV PG_MAJOR=17
# Tue, 08 Dec 2026 01:24:01 GMT
ENV PG_VERSION=17.12
# Tue, 08 Dec 2026 01:24:01 GMT
ENV PG_SHA256=9cf136a703d8ee2f83465c43be4e9e8e7930c82b0bfba13be7e2537be769ac55
# Tue, 08 Dec 2026 01:24:01 GMT
ENV DOCKER_PG_LLVM_DEPS=llvm22-dev 		clang22
# Tue, 08 Dec 2026 01:26:59 GMT
RUN set -eux; 		wget -O postgresql.tar.bz2 "https://ftp.postgresql.org/pub/source/v$PG_VERSION/postgresql-$PG_VERSION.tar.bz2"; 	echo "$PG_SHA256 *postgresql.tar.bz2" | sha256sum -c -; 	mkdir -p /usr/src/postgresql; 	tar 		--extract 		--file postgresql.tar.bz2 		--directory /usr/src/postgresql 		--strip-components 1 	; 	rm postgresql.tar.bz2; 		apk add --no-cache --virtual .build-deps 		$DOCKER_PG_LLVM_DEPS 		bison 		coreutils 		dpkg-dev dpkg 		flex 		g++ 		gcc 		krb5-dev 		libc-dev 		libedit-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		openldap-dev 		openssl-dev 		perl-dev 		perl-ipc-run 		perl-utils 		python3-dev 		tcl-dev 		util-linux-dev 		zlib-dev 		icu-dev 		lz4-dev 		zstd-dev 	; 		cd /usr/src/postgresql; 	awk '$1 == "#define" && $2 == "DEFAULT_PGSOCKET_DIR" && $3 == "\"/tmp\"" { $3 = "\"/run/postgresql\""; print; next } { print }' src/include/pg_config_manual.h > src/include/pg_config_manual.h.new; 	grep '/run/postgresql' src/include/pg_config_manual.h.new; 	mv src/include/pg_config_manual.h.new src/include/pg_config_manual.h; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 		export LLVM_CONFIG="/usr/lib/llvm22/bin/llvm-config"; 	export CLANG=clang-22; 		./configure 		--enable-option-checking=fatal 		--build="$gnuArch" 		--enable-integer-datetimes 		--enable-tap-tests 		--disable-rpath 		--with-uuid=e2fs 		--with-pgport=5432 		--with-system-tzdata=/usr/share/zoneinfo 		--prefix=/usr/local 		--with-includes=/usr/local/include 		--with-libraries=/usr/local/lib 		--with-gssapi 		--with-icu 		--with-ldap 		--with-libxml 		--with-libxslt 		--with-llvm 		--with-lz4 		--with-openssl 		--with-perl 		--with-python 		--with-tcl 		--with-zstd 	; 	make -j "$(nproc)" world-bin; 	make install-world-bin; 	make -C contrib install; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 			| grep -v -e perl -e python -e tcl 	)"; 	apk add --no-cache --virtual .postgresql-rundeps 		$runDeps 		bash 		tzdata 		zstd 		icu-data-full 		$([ "$(apk --print-arch)" != 'ppc64le' ] && echo 'nss_wrapper') 	; 	apk del --no-network .build-deps; 	cd /; 	rm -rf 		/usr/src/postgresql 		/usr/local/share/doc 		/usr/local/share/man 	; 		postgres --version # buildkit
# Tue, 08 Dec 2026 01:27:00 GMT
RUN set -eux; 	cp -v /usr/local/share/postgresql/postgresql.conf.sample /usr/local/share/postgresql/postgresql.conf.sample.orig; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/local/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/local/share/postgresql/postgresql.conf.sample # buildkit
# Tue, 08 Dec 2026 01:27:00 GMT
ENV PGDATA=/var/lib/postgresql/data
# Tue, 08 Dec 2026 01:27:00 GMT
RUN install --verbose --directory --owner postgres --group postgres --mode 1777 "$PGDATA" # buildkit
# Tue, 08 Dec 2026 01:27:00 GMT
VOLUME [/var/lib/postgresql/data]
# Tue, 08 Dec 2026 01:27:00 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 01:27:00 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Tue, 08 Dec 2026 01:27:00 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 01:27:00 GMT
STOPSIGNAL SIGINT
# Tue, 08 Dec 2026 01:27:00 GMT
EXPOSE map[5432/tcp:{}]
# Tue, 08 Dec 2026 01:27:00 GMT
CMD ["postgres"]
```

-	Layers:
	-	`sha256:06411751d8457a2918efa7465118355ef368f933fb66e52d872db258f1e92e7e`  
		Last Modified: Thu, 05 Nov 2026 18:00:44 GMT  
		Size: 3.7 MB (3680361 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d07a2b244e8d7ce0b34e74e1a8b8954b39a194571ba00a6042615ef97c815df1`  
		Last Modified: Tue, 08 Dec 2026 01:27:18 GMT  
		Size: 994.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9aa005e22654900eb59f42c152b38bdf78d4d6fda68f0cbbdc37be40c2d0182c`  
		Last Modified: Tue, 08 Dec 2026 01:27:18 GMT  
		Size: 869.8 KB (869812 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8fb8c6c1c0b3a2f57a81f7179fed176d4b6a94044e10c17d5e985884e0e5ca5b`  
		Last Modified: Tue, 08 Dec 2026 01:27:18 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e752615318b1e5a618a2a365d845e5537b4561f94613e13ddf667ca4fdc9bccb`  
		Last Modified: Tue, 08 Dec 2026 01:27:21 GMT  
		Size: 124.7 MB (124656933 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:919cf0b7af87c1739c38ab97473d6b754a102c6c5aa5dab760c1d5d4c28739c3`  
		Last Modified: Tue, 08 Dec 2026 01:27:19 GMT  
		Size: 10.0 KB (10002 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:77d1bc0e07232391f06a4f63492a201bf1ab9336aaf3bb144bb8c1e6a7b7ae2b`  
		Last Modified: Tue, 08 Dec 2026 01:27:19 GMT  
		Size: 171.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d621a260b646ec394f61a0f2cf25e3d1ad09cd8448b3063cc1e356c45a085a61`  
		Last Modified: Tue, 08 Dec 2026 01:27:19 GMT  
		Size: 6.1 KB (6107 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:649204e9991793aaf7c57d3db734268ef73c94a8c01754eb6ca9087210b7445d`  
		Last Modified: Tue, 08 Dec 2026 01:27:20 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:17-alpine3.24` - unknown; unknown

```console
$ docker pull postgres@sha256:66face1310bb780954fed5290b440cf5aac0652cbbc44fb0aa8d1951e5d905c2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **636.6 KB (636574 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a5bc901dcf7d1fb23c37e47d9d107d040848fac82448f6ccc93342727e26b82d`

```dockerfile
```

-	Layers:
	-	`sha256:8690e33145317ca8994a4aca7c4e232c65279dda1b3253c1a63198c0ecb5c56b`  
		Last Modified: Tue, 08 Dec 2026 01:27:18 GMT  
		Size: 597.4 KB (597405 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:04e45e8226c58b090f1511229147284b4b76c64c86997ad738a7a31d941cc5c4`  
		Last Modified: Tue, 08 Dec 2026 01:27:18 GMT  
		Size: 39.2 KB (39169 bytes)  
		MIME: application/vnd.in-toto+json

### `postgres:17-alpine3.24` - linux; ppc64le

```console
$ docker pull postgres@sha256:250d9bbced448631590d5cde808891906450aa95b180b5b1957e9b25ec63c125
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **120.2 MB (120158229 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d3f8c394f440529078b07f03c77fb189557a62da0d5f46f44136432a1c1a578a`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["postgres"]`

```dockerfile
# Thu, 05 Nov 2026 20:43:48 GMT
ADD alpine-minirootfs-3.24.4-ppc64le.tar.gz / # buildkit
# Thu, 05 Nov 2026 20:43:48 GMT
CMD ["/bin/sh"]
# Wed, 18 Nov 2026 21:29:44 GMT
RUN set -eux; 	addgroup -g 70 -S postgres; 	adduser -u 70 -S -D -G postgres -H -h /var/lib/postgresql -s /bin/sh postgres; 		install --verbose --directory --owner postgres --group postgres --mode 1777 /var/lib/postgresql; 		install --verbose --directory --owner postgres --group postgres --mode 3777 /run/postgresql # buildkit
# Wed, 18 Nov 2026 21:29:48 GMT
ENV GOSU_VERSION=1.20
# Wed, 18 Nov 2026 21:29:48 GMT
RUN set -eux; 		apk add --no-cache --virtual .gosu-deps 		ca-certificates 		dpkg 		gnupg 	; 		dpkgArch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	wget -O /usr/local/bin/gosu "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch"; 	wget -O /usr/local/bin/gosu.asc "https://github.com/tianon/gosu/releases/download/$GOSU_VERSION/gosu-$dpkgArch.asc"; 		export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys B42F6819007F00F88E364FD4036A9C25BF357DD4; 	gpg --batch --verify /usr/local/bin/gosu.asc /usr/local/bin/gosu; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/gosu.asc; 		apk del --no-network .gosu-deps; 		chmod +x /usr/local/bin/gosu; 	gosu --version; 	gosu nobody true # buildkit
# Wed, 18 Nov 2026 21:29:48 GMT
ENV LANG=en_US.utf8
# Wed, 18 Nov 2026 21:29:48 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Wed, 18 Nov 2026 21:29:48 GMT
ENV PG_MAJOR=17
# Wed, 18 Nov 2026 21:29:48 GMT
ENV PG_VERSION=17.12
# Wed, 18 Nov 2026 21:29:48 GMT
ENV PG_SHA256=9cf136a703d8ee2f83465c43be4e9e8e7930c82b0bfba13be7e2537be769ac55
# Wed, 18 Nov 2026 21:29:48 GMT
ENV DOCKER_PG_LLVM_DEPS=llvm21-dev 		clang21
# Wed, 18 Nov 2026 21:54:05 GMT
RUN set -eux; 		wget -O postgresql.tar.bz2 "https://ftp.postgresql.org/pub/source/v$PG_VERSION/postgresql-$PG_VERSION.tar.bz2"; 	echo "$PG_SHA256 *postgresql.tar.bz2" | sha256sum -c -; 	mkdir -p /usr/src/postgresql; 	tar 		--extract 		--file postgresql.tar.bz2 		--directory /usr/src/postgresql 		--strip-components 1 	; 	rm postgresql.tar.bz2; 		apk add --no-cache --virtual .build-deps 		$DOCKER_PG_LLVM_DEPS 		bison 		coreutils 		dpkg-dev dpkg 		flex 		g++ 		gcc 		krb5-dev 		libc-dev 		libedit-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		openldap-dev 		openssl-dev 		perl-dev 		perl-ipc-run 		perl-utils 		python3-dev 		tcl-dev 		util-linux-dev 		zlib-dev 		icu-dev 		lz4-dev 		zstd-dev 	; 		cd /usr/src/postgresql; 	awk '$1 == "#define" && $2 == "DEFAULT_PGSOCKET_DIR" && $3 == "\"/tmp\"" { $3 = "\"/run/postgresql\""; print; next } { print }' src/include/pg_config_manual.h > src/include/pg_config_manual.h.new; 	grep '/run/postgresql' src/include/pg_config_manual.h.new; 	mv src/include/pg_config_manual.h.new src/include/pg_config_manual.h; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 		export LLVM_CONFIG="/usr/lib/llvm21/bin/llvm-config"; 	export CLANG=clang-21; 		./configure 		--enable-option-checking=fatal 		--build="$gnuArch" 		--enable-integer-datetimes 		--enable-tap-tests 		--disable-rpath 		--with-uuid=e2fs 		--with-pgport=5432 		--with-system-tzdata=/usr/share/zoneinfo 		--prefix=/usr/local 		--with-includes=/usr/local/include 		--with-libraries=/usr/local/lib 		--with-gssapi 		--with-icu 		--with-ldap 		--with-libxml 		--with-libxslt 		--with-llvm 		--with-lz4 		--with-openssl 		--with-perl 		--with-python 		--with-tcl 		--with-zstd 	; 	make -j "$(nproc)" world-bin; 	make install-world-bin; 	make -C contrib install; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 			| grep -v -e perl -e python -e tcl 	)"; 	apk add --no-cache --virtual .postgresql-rundeps 		$runDeps 		bash 		tzdata 		zstd 		icu-data-full 		$([ "$(apk --print-arch)" != 'ppc64le' ] && echo 'nss_wrapper') 	; 	apk del --no-network .build-deps; 	cd /; 	rm -rf 		/usr/src/postgresql 		/usr/local/share/doc 		/usr/local/share/man 	; 		postgres --version # buildkit
# Wed, 18 Nov 2026 21:54:06 GMT
RUN set -eux; 	cp -v /usr/local/share/postgresql/postgresql.conf.sample /usr/local/share/postgresql/postgresql.conf.sample.orig; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/local/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/local/share/postgresql/postgresql.conf.sample # buildkit
# Wed, 18 Nov 2026 21:54:06 GMT
ENV PGDATA=/var/lib/postgresql/data
# Wed, 18 Nov 2026 21:54:06 GMT
RUN install --verbose --directory --owner postgres --group postgres --mode 1777 "$PGDATA" # buildkit
# Wed, 18 Nov 2026 21:54:06 GMT
VOLUME [/var/lib/postgresql/data]
# Wed, 18 Nov 2026 21:54:07 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Wed, 18 Nov 2026 21:54:08 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Wed, 18 Nov 2026 21:54:08 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 18 Nov 2026 21:54:08 GMT
STOPSIGNAL SIGINT
# Wed, 18 Nov 2026 21:54:08 GMT
EXPOSE map[5432/tcp:{}]
# Wed, 18 Nov 2026 21:54:08 GMT
CMD ["postgres"]
```

-	Layers:
	-	`sha256:63173c91ecfa1a1b450c7163702444fba0c00b8e569a0f194cae56e03a995608`  
		Last Modified: Thu, 05 Nov 2026 20:43:59 GMT  
		Size: 3.8 MB (3821920 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2440b9e7921eacc8bb45520cac21c5ea14a4e576497cd9e8ec76c71edc18dbff`  
		Last Modified: Wed, 18 Nov 2026 21:35:37 GMT  
		Size: 994.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8d5f5e1c58ec6e5c7595372b790aedb97235afb3bf004c060e843cef1a1fbfa3`  
		Last Modified: Wed, 18 Nov 2026 21:35:37 GMT  
		Size: 858.0 KB (857995 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fdf0ff4e4a9b5bae262214937ee4bf4b9d1f10259dbcdbe92061ad5fd7a41c48`  
		Last Modified: Wed, 18 Nov 2026 21:35:37 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7c8b6160cce6c4ec3869aa6b9205f8c5dbed2506a6e0d79d74c1271dc4f2b62f`  
		Last Modified: Wed, 18 Nov 2026 21:55:01 GMT  
		Size: 115.5 MB (115460743 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7c22e18b902c14646d99157311c6fa633087dcd3e6c59f2dd8e405d8d143aa9a`  
		Last Modified: Wed, 18 Nov 2026 21:54:59 GMT  
		Size: 10.0 KB (10003 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ae391ecc302b5e84d268d1075e736006cc49adb8d4dc2b12da29a09125060ecc`  
		Last Modified: Wed, 18 Nov 2026 21:54:58 GMT  
		Size: 170.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c8c5f7bbe29ec053a124ad2769121dae07c9642475f1574b422e6434ca5b1c56`  
		Last Modified: Wed, 18 Nov 2026 21:54:58 GMT  
		Size: 6.1 KB (6102 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c5defddb438dc457496e3a7a1a8bcfa8352470b23d2f6296e79a880d81d60447`  
		Last Modified: Wed, 18 Nov 2026 21:55:00 GMT  
		Size: 186.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:17-alpine3.24` - unknown; unknown

```console
$ docker pull postgres@sha256:856f3aaff060c91f271c23cdb05b0a3af09efc81561115230e1c6b1d6c5f1f65
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **635.6 KB (635650 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e04a92bc5d99252ff3f8e22728ca5920c37834412b3cee814b527548a5dc928a`

```dockerfile
```

-	Layers:
	-	`sha256:6818c49d8caf24fdb077b50120889af199933c975895a529dda2b29fc1ce9a06`  
		Last Modified: Wed, 18 Nov 2026 21:54:58 GMT  
		Size: 595.8 KB (595757 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:46866b9e98e70f5a3f7ed496189c0414a3bf663704e5967400ac3bef97779878`  
		Last Modified: Wed, 18 Nov 2026 21:54:58 GMT  
		Size: 39.9 KB (39893 bytes)  
		MIME: application/vnd.in-toto+json

### `postgres:17-alpine3.24` - linux; riscv64

```console
$ docker pull postgres@sha256:fd0a0314aef8a3fac496c288b83ce405d7ef0b81d4e96ec558d963a0034c101f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **121.7 MB (121742343 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:93269699b8abaa1207c3809300df2ac7298dcf21259a664c175866382e38aea9`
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
# Sat, 21 Nov 2026 14:21:25 GMT
RUN mkdir /docker-entrypoint-initdb.d # buildkit
# Sat, 21 Nov 2026 14:21:25 GMT
ENV PG_MAJOR=17
# Sat, 21 Nov 2026 14:21:25 GMT
ENV PG_VERSION=17.12
# Sat, 21 Nov 2026 14:21:25 GMT
ENV PG_SHA256=9cf136a703d8ee2f83465c43be4e9e8e7930c82b0bfba13be7e2537be769ac55
# Sat, 21 Nov 2026 14:21:25 GMT
ENV DOCKER_PG_LLVM_DEPS=llvm21-dev 		clang21
# Sat, 21 Nov 2026 19:37:48 GMT
RUN set -eux; 		wget -O postgresql.tar.bz2 "https://ftp.postgresql.org/pub/source/v$PG_VERSION/postgresql-$PG_VERSION.tar.bz2"; 	echo "$PG_SHA256 *postgresql.tar.bz2" | sha256sum -c -; 	mkdir -p /usr/src/postgresql; 	tar 		--extract 		--file postgresql.tar.bz2 		--directory /usr/src/postgresql 		--strip-components 1 	; 	rm postgresql.tar.bz2; 		apk add --no-cache --virtual .build-deps 		$DOCKER_PG_LLVM_DEPS 		bison 		coreutils 		dpkg-dev dpkg 		flex 		g++ 		gcc 		krb5-dev 		libc-dev 		libedit-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		openldap-dev 		openssl-dev 		perl-dev 		perl-ipc-run 		perl-utils 		python3-dev 		tcl-dev 		util-linux-dev 		zlib-dev 		icu-dev 		lz4-dev 		zstd-dev 	; 		cd /usr/src/postgresql; 	awk '$1 == "#define" && $2 == "DEFAULT_PGSOCKET_DIR" && $3 == "\"/tmp\"" { $3 = "\"/run/postgresql\""; print; next } { print }' src/include/pg_config_manual.h > src/include/pg_config_manual.h.new; 	grep '/run/postgresql' src/include/pg_config_manual.h.new; 	mv src/include/pg_config_manual.h.new src/include/pg_config_manual.h; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 		export LLVM_CONFIG="/usr/lib/llvm21/bin/llvm-config"; 	export CLANG=clang-21; 		./configure 		--enable-option-checking=fatal 		--build="$gnuArch" 		--enable-integer-datetimes 		--enable-tap-tests 		--disable-rpath 		--with-uuid=e2fs 		--with-pgport=5432 		--with-system-tzdata=/usr/share/zoneinfo 		--prefix=/usr/local 		--with-includes=/usr/local/include 		--with-libraries=/usr/local/lib 		--with-gssapi 		--with-icu 		--with-ldap 		--with-libxml 		--with-libxslt 		--with-llvm 		--with-lz4 		--with-openssl 		--with-perl 		--with-python 		--with-tcl 		--with-zstd 	; 	make -j "$(nproc)" world-bin; 	make install-world-bin; 	make -C contrib install; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 			| grep -v -e perl -e python -e tcl 	)"; 	apk add --no-cache --virtual .postgresql-rundeps 		$runDeps 		bash 		tzdata 		zstd 		icu-data-full 		$([ "$(apk --print-arch)" != 'ppc64le' ] && echo 'nss_wrapper') 	; 	apk del --no-network .build-deps; 	cd /; 	rm -rf 		/usr/src/postgresql 		/usr/local/share/doc 		/usr/local/share/man 	; 		postgres --version # buildkit
# Sat, 21 Nov 2026 19:37:49 GMT
RUN set -eux; 	cp -v /usr/local/share/postgresql/postgresql.conf.sample /usr/local/share/postgresql/postgresql.conf.sample.orig; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/local/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/local/share/postgresql/postgresql.conf.sample # buildkit
# Sat, 21 Nov 2026 19:37:49 GMT
ENV PGDATA=/var/lib/postgresql/data
# Sat, 21 Nov 2026 19:37:49 GMT
RUN install --verbose --directory --owner postgres --group postgres --mode 1777 "$PGDATA" # buildkit
# Sat, 21 Nov 2026 19:37:49 GMT
VOLUME [/var/lib/postgresql/data]
# Sat, 21 Nov 2026 19:37:49 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Sat, 21 Nov 2026 19:37:50 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Sat, 21 Nov 2026 19:37:50 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 21 Nov 2026 19:37:50 GMT
STOPSIGNAL SIGINT
# Sat, 21 Nov 2026 19:37:50 GMT
EXPOSE map[5432/tcp:{}]
# Sat, 21 Nov 2026 19:37:50 GMT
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
	-	`sha256:5f83ed94146ada98d5516f51fd6b39e77cdfdd170b0a7b2e5a41ad9a61c86e67`  
		Last Modified: Sat, 21 Nov 2026 15:18:33 GMT  
		Size: 116.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ff0409ca60160f8141ecb16e4f52e86dff918400566a9cbce9badd6b90d1c62a`  
		Last Modified: Sat, 21 Nov 2026 19:41:14 GMT  
		Size: 117.3 MB (117298645 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9ffb274094c6f3d7e905f6a9a6818e304365243cf9e0ce52ecc2387896f2ce32`  
		Last Modified: Sat, 21 Nov 2026 19:40:57 GMT  
		Size: 10.0 KB (10005 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:33f873cbd5d75523ecba1577da5143749dcc22f3eb6af05f55013f014bd34ea1`  
		Last Modified: Sat, 21 Nov 2026 19:40:57 GMT  
		Size: 171.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d40d12b396a771679b4772c669484b403f4d212229034924814d8892a9eb590c`  
		Last Modified: Sat, 21 Nov 2026 19:40:57 GMT  
		Size: 6.1 KB (6109 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:03fcc9a1bb342d3dac1102e32c508336824b5a6ac6a7c7dd8d858c9541fc29f8`  
		Last Modified: Sat, 21 Nov 2026 19:40:58 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:17-alpine3.24` - unknown; unknown

```console
$ docker pull postgres@sha256:d40213e129813985f3566fbb67ed5c37d0382ceada38dcb09c23d2857e7fc46b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **637.3 KB (637308 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2cec76de4ffba2c10f0cc96a3848517bc3242cac56a3dde045f8746aeadc24bb`

```dockerfile
```

-	Layers:
	-	`sha256:62f8bd230dde87693d43fd48a46ffb53ea109b8672152f3f0811140a5c9e475d`  
		Last Modified: Sat, 21 Nov 2026 19:40:57 GMT  
		Size: 597.4 KB (597415 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:186311fc4e3de5457f591dbe6f748cac83db72e64980fa3cee8251e8ec5fb797`  
		Last Modified: Sat, 21 Nov 2026 19:40:57 GMT  
		Size: 39.9 KB (39893 bytes)  
		MIME: application/vnd.in-toto+json

### `postgres:17-alpine3.24` - linux; s390x

```console
$ docker pull postgres@sha256:442810cff81cb405aa7cbdc4a3b8ef6577bc087f9a5a972765b7c42245ba7937
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **128.7 MB (128699218 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:14a092aa7dc0370522f6b1417e6fe04d13c6fcffc1ada35c4f46d6ec4e6f051f`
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
ENV PG_MAJOR=17
# Tue, 08 Dec 2026 02:02:20 GMT
ENV PG_VERSION=17.12
# Tue, 08 Dec 2026 02:02:20 GMT
ENV PG_SHA256=9cf136a703d8ee2f83465c43be4e9e8e7930c82b0bfba13be7e2537be769ac55
# Tue, 08 Dec 2026 02:02:20 GMT
ENV DOCKER_PG_LLVM_DEPS=llvm22-dev 		clang22
# Tue, 08 Dec 2026 02:15:48 GMT
RUN set -eux; 		wget -O postgresql.tar.bz2 "https://ftp.postgresql.org/pub/source/v$PG_VERSION/postgresql-$PG_VERSION.tar.bz2"; 	echo "$PG_SHA256 *postgresql.tar.bz2" | sha256sum -c -; 	mkdir -p /usr/src/postgresql; 	tar 		--extract 		--file postgresql.tar.bz2 		--directory /usr/src/postgresql 		--strip-components 1 	; 	rm postgresql.tar.bz2; 		apk add --no-cache --virtual .build-deps 		$DOCKER_PG_LLVM_DEPS 		bison 		coreutils 		dpkg-dev dpkg 		flex 		g++ 		gcc 		krb5-dev 		libc-dev 		libedit-dev 		libxml2-dev 		libxslt-dev 		linux-headers 		make 		openldap-dev 		openssl-dev 		perl-dev 		perl-ipc-run 		perl-utils 		python3-dev 		tcl-dev 		util-linux-dev 		zlib-dev 		icu-dev 		lz4-dev 		zstd-dev 	; 		cd /usr/src/postgresql; 	awk '$1 == "#define" && $2 == "DEFAULT_PGSOCKET_DIR" && $3 == "\"/tmp\"" { $3 = "\"/run/postgresql\""; print; next } { print }' src/include/pg_config_manual.h > src/include/pg_config_manual.h.new; 	grep '/run/postgresql' src/include/pg_config_manual.h.new; 	mv src/include/pg_config_manual.h.new src/include/pg_config_manual.h; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 		export LLVM_CONFIG="/usr/lib/llvm22/bin/llvm-config"; 	export CLANG=clang-22; 		./configure 		--enable-option-checking=fatal 		--build="$gnuArch" 		--enable-integer-datetimes 		--enable-tap-tests 		--disable-rpath 		--with-uuid=e2fs 		--with-pgport=5432 		--with-system-tzdata=/usr/share/zoneinfo 		--prefix=/usr/local 		--with-includes=/usr/local/include 		--with-libraries=/usr/local/lib 		--with-gssapi 		--with-icu 		--with-ldap 		--with-libxml 		--with-libxslt 		--with-llvm 		--with-lz4 		--with-openssl 		--with-perl 		--with-python 		--with-tcl 		--with-zstd 	; 	make -j "$(nproc)" world-bin; 	make install-world-bin; 	make -C contrib install; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 			| grep -v -e perl -e python -e tcl 	)"; 	apk add --no-cache --virtual .postgresql-rundeps 		$runDeps 		bash 		tzdata 		zstd 		icu-data-full 		$([ "$(apk --print-arch)" != 'ppc64le' ] && echo 'nss_wrapper') 	; 	apk del --no-network .build-deps; 	cd /; 	rm -rf 		/usr/src/postgresql 		/usr/local/share/doc 		/usr/local/share/man 	; 		postgres --version # buildkit
# Tue, 08 Dec 2026 02:15:49 GMT
RUN set -eux; 	cp -v /usr/local/share/postgresql/postgresql.conf.sample /usr/local/share/postgresql/postgresql.conf.sample.orig; 	sed -ri "s!^#?(listen_addresses)\s*=\s*\S+.*!\1 = '*'!" /usr/local/share/postgresql/postgresql.conf.sample; 	grep -F "listen_addresses = '*'" /usr/local/share/postgresql/postgresql.conf.sample # buildkit
# Tue, 08 Dec 2026 02:15:49 GMT
ENV PGDATA=/var/lib/postgresql/data
# Tue, 08 Dec 2026 02:15:51 GMT
RUN install --verbose --directory --owner postgres --group postgres --mode 1777 "$PGDATA" # buildkit
# Tue, 08 Dec 2026 02:15:51 GMT
VOLUME [/var/lib/postgresql/data]
# Tue, 08 Dec 2026 02:15:51 GMT
COPY docker-entrypoint.sh docker-ensure-initdb.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 02:15:52 GMT
RUN ln -sT docker-ensure-initdb.sh /usr/local/bin/docker-enforce-initdb.sh # buildkit
# Tue, 08 Dec 2026 02:15:52 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 02:15:52 GMT
STOPSIGNAL SIGINT
# Tue, 08 Dec 2026 02:15:52 GMT
EXPOSE map[5432/tcp:{}]
# Tue, 08 Dec 2026 02:15:52 GMT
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
	-	`sha256:f13d3e8182c69c12b5b0f2dbf96a0b41922c3d7c37c9d0c1d5ec238ea47dfcb9`  
		Last Modified: Tue, 08 Dec 2026 02:16:48 GMT  
		Size: 124.1 MB (124085623 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a87f779ef40af6d50933a4c933298abc74aa9d7b326bfeac2fb4c3f756805ac0`  
		Last Modified: Tue, 08 Dec 2026 02:16:43 GMT  
		Size: 10.0 KB (10007 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0f75a90d58b08560b3e98b058ba96aa535e47bf27b490f6bbe7246da74b2fae4`  
		Last Modified: Tue, 08 Dec 2026 02:16:43 GMT  
		Size: 171.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f6ba44ad27dacbc19c84b39940c13b12a5ed28bdc8657c5615b50af3a2b384cc`  
		Last Modified: Tue, 08 Dec 2026 02:16:43 GMT  
		Size: 6.1 KB (6107 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b7e270d6e12e325f0da8cc31fe42cff66e1689dc3e81f2ef3a42efc973b80652`  
		Last Modified: Tue, 08 Dec 2026 02:16:44 GMT  
		Size: 185.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `postgres:17-alpine3.24` - unknown; unknown

```console
$ docker pull postgres@sha256:be2d4f59daa4320c14b0da5c6659535fc33052ac2770dbee553c163495208ea4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **636.0 KB (635972 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e8b73677287e59bfcca9c65e756bf30e23e3db686120d69ab2f5b94fb8cbcbcf`

```dockerfile
```

-	Layers:
	-	`sha256:31619c532c9e363e20fdfc087dff9fc0aae08de5d3ca7e877199546f5a958a7a`  
		Last Modified: Tue, 08 Dec 2026 02:16:43 GMT  
		Size: 596.8 KB (596769 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7b85578347c3cea22483a353995639d0175a1a7f7e732f70f833e48af2896311`  
		Last Modified: Tue, 08 Dec 2026 02:16:43 GMT  
		Size: 39.2 KB (39203 bytes)  
		MIME: application/vnd.in-toto+json
