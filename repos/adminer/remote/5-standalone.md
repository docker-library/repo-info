## `adminer:5-standalone`

```console
$ docker pull adminer@sha256:8d1f14405e07e7e2e7ace756c28bdafbfa9abe0f16ebc1a39277ff592f7705b1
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

### `adminer:5-standalone` - linux; amd64

```console
$ docker pull adminer@sha256:0659ba7e59f12d3533c3350cee617dcac91cfb5715a42727a1a2d12a7f26c57a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **43.9 MB (43927837 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:32ac299147d62e0bdd6d6891aa6219f7c18e83c9065bb4e53008e4fd3345dab2`
-	Entrypoint: `["entrypoint.sh","docker-php-entrypoint"]`
-	Default Command: `["php","-S","[::]:8080","-t","\/var\/www\/html"]`

```dockerfile
# Fri, 04 Dec 2026 01:25:37 GMT
ADD alpine-minirootfs-3.25.0-x86_64.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:25:37 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 01:00:59 GMT
ENV PHPIZE_DEPS=autoconf 		dpkg-dev dpkg 		file 		g++ 		gcc 		libc-dev 		make 		pkgconf 		re2c
# Tue, 08 Dec 2026 01:00:59 GMT
RUN apk add --no-cache 		ca-certificates 		curl 		openssl 		tar 		xz # buildkit
# Tue, 08 Dec 2026 01:00:59 GMT
RUN set -eux; 	adduser -u 82 -D -S -G www-data www-data # buildkit
# Tue, 08 Dec 2026 01:00:59 GMT
ENV PHP_INI_DIR=/usr/local/etc/php
# Tue, 08 Dec 2026 01:01:00 GMT
RUN set -eux; 	mkdir -p "$PHP_INI_DIR/conf.d"; 	[ ! -d /var/www/html ]; 	mkdir -p /var/www/html; 	chown www-data:www-data /var/www/html; 	chmod 1777 /var/www/html # buildkit
# Tue, 08 Dec 2026 01:01:00 GMT
ENV PHP_CFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Tue, 08 Dec 2026 01:01:00 GMT
ENV PHP_CPPFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Tue, 08 Dec 2026 01:01:00 GMT
ENV PHP_LDFLAGS=-Wl,-O1 -pie
# Tue, 08 Dec 2026 01:01:00 GMT
ENV GPG_KEYS=AFD8691FDAEDF03BDF6E460563F15A9B715376CA 9D7F99A0CB8F05C8A6958D6256A97AF7600A39A6 0616E93D95AF471243E26761770426E17EBBB3DD
# Tue, 08 Dec 2026 01:01:00 GMT
ENV PHP_VERSION=8.4.28
# Tue, 08 Dec 2026 01:01:00 GMT
ENV PHP_URL=https://www.php.net/distributions/php-8.4.28.tar.xz PHP_ASC_URL=https://www.php.net/distributions/php-8.4.28.tar.xz.asc
# Tue, 08 Dec 2026 01:01:00 GMT
ENV PHP_SHA256=0c8ec360e5dd8154f270b2fd50cd44ecc824e6ee39c85f911312b80d4daecd72
# Tue, 08 Dec 2026 01:12:45 GMT
RUN set -eux; 		apk add --no-cache --virtual .fetch-deps gnupg; 		mkdir -p /usr/src; 	cd /usr/src; 		curl -fsSL -o php.tar.xz "$PHP_URL"; 		if [ -n "$PHP_SHA256" ]; then 		echo "$PHP_SHA256 *php.tar.xz" | sha256sum -c -; 	fi; 		curl -fsSL -o php.tar.xz.asc "$PHP_ASC_URL"; 	export GNUPGHOME="$(mktemp -d)"; 	for key in $GPG_KEYS; do 		gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	done; 	gpg --batch --verify php.tar.xz.asc php.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		apk del --no-network .fetch-deps # buildkit
# Tue, 08 Dec 2026 01:12:45 GMT
COPY docker-php-source /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 01:16:03 GMT
RUN set -eux; 	apk add --no-cache --virtual .build-deps 		$PHPIZE_DEPS 		argon2-dev 		coreutils 		curl-dev 		gnu-libiconv-dev 		libsodium-dev 		libxml2-dev 		linux-headers 		oniguruma-dev 		openssl-dev 		readline-dev 		sqlite-dev 	; 		rm -vf /usr/include/iconv.h; 		export 		CFLAGS="$PHP_CFLAGS" 		CPPFLAGS="$PHP_CPPFLAGS" 		LDFLAGS="$PHP_LDFLAGS" 		PHP_BUILD_PROVIDER='https://github.com/docker-library/php' 		PHP_UNAME='Linux - Docker' 	; 	docker-php-source extract; 	cd /usr/src/php; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		'i686-linux-'*) 			export 				CFLAGS="$CFLAGS -msse2 -mfpmath=sse" 				CPPFLAGS="$CPPFLAGS -msse2 -mfpmath=sse" 			; 			;; 	esac; 	test "$PHP_INI_DIR" != "${PHP_INI_DIR%/php}"; 	./configure 		--build="$gnuArch" 		--sysconfdir="${PHP_INI_DIR%/php}" 		--with-config-file-path="$PHP_INI_DIR" 		--with-config-file-scan-dir="$PHP_INI_DIR/conf.d" 				--enable-option-checking=fatal 				--with-mhash 				--with-pic 				--enable-mbstring 		--enable-mysqlnd 		--with-password-argon2 		--with-sodium=shared 		--with-pdo-sqlite=/usr 		--with-sqlite3=/usr 				--with-curl 		--with-iconv=/usr 		--with-openssl 		--with-readline 		--with-zlib 				--enable-phpdbg 		--enable-phpdbg-readline 				--with-pear 			; 	make -j "$(nproc)"; 	find -type f -name '*.a' -delete; 	make install; 	find 		/usr/local 		-type f 		-perm '/0111' 		-exec sh -euxc ' 			strip --strip-all "$@" || : 		' -- '{}' + 	; 	make clean; 		cp -v php.ini-* "$PHP_INI_DIR/"; 		cd /; 	docker-php-source delete; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-cache $runDeps; 		apk del --no-network .build-deps; 		pecl update-channels; 	rm -rf /tmp/pear ~/.pearrc; 		php --version # buildkit
# Tue, 08 Dec 2026 01:16:03 GMT
COPY docker-php-ext-* docker-php-entrypoint /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 01:16:04 GMT
RUN docker-php-ext-enable opcache # buildkit
# Tue, 08 Dec 2026 01:16:04 GMT
RUN docker-php-ext-enable sodium # buildkit
# Tue, 08 Dec 2026 01:16:04 GMT
ENTRYPOINT ["docker-php-entrypoint"]
# Tue, 08 Dec 2026 01:16:04 GMT
CMD ["php" "-a"]
# Tue, 08 Dec 2026 01:23:26 GMT
RUN echo "upload_max_filesize = 128M" >> /usr/local/etc/php/conf.d/0-upload_large_dumps.ini &&	echo "post_max_size = 128M" >> /usr/local/etc/php/conf.d/0-upload_large_dumps.ini &&	echo "memory_limit = 1G" >> /usr/local/etc/php/conf.d/0-upload_large_dumps.ini &&	echo "max_execution_time = 600" >> /usr/local/etc/php/conf.d/0-upload_large_dumps.ini &&	echo "max_input_vars = 5000" >> /usr/local/etc/php/conf.d/0-upload_large_dumps.ini # buildkit
# Tue, 08 Dec 2026 01:23:26 GMT
STOPSIGNAL SIGINT
# Tue, 08 Dec 2026 01:23:26 GMT
RUN addgroup -S adminer &&	adduser -S -G adminer adminer &&	mkdir -p /var/www/html &&	mkdir /var/www/html/plugins-enabled &&	chown -R adminer:adminer /var/www/html # buildkit
# Tue, 08 Dec 2026 01:23:26 GMT
WORKDIR /var/www/html
# Tue, 08 Dec 2026 01:23:50 GMT
RUN set -x &&	apk add --no-cache --virtual .build-deps 	postgresql-dev 	sqlite-dev 	unixodbc-dev 	freetds-dev &&	docker-php-ext-configure pdo_odbc --with-pdo-odbc=unixODBC,/usr &&	docker-php-ext-install 	mysqli 	pdo_pgsql 	pdo_sqlite 	pdo_odbc 	pdo_dblib &&	runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local/lib/php/extensions 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)" &&	apk add --no-cache --virtual .phpexts-rundeps $runDeps &&	apk del --no-network .build-deps # buildkit
# Tue, 08 Dec 2026 01:23:50 GMT
COPY *.php /var/www/html/ # buildkit
# Tue, 08 Dec 2026 01:23:50 GMT
ENV ADMINER_VERSION=5.5.1
# Tue, 08 Dec 2026 01:23:50 GMT
ENV ADMINER_DOWNLOAD_SHA256=f2c70c6403a042d554be1dd8d69b6f6270a97e5b40d2fb7626f46aad821e9a18
# Tue, 08 Dec 2026 01:23:50 GMT
ENV ADMINER_SRC_DOWNLOAD_SHA256=dfac9604fc044e0856fbcacd587db9540df4e67d53a180377f51b9a228d7b136
# Tue, 08 Dec 2026 01:23:51 GMT
RUN set -x &&	curl -fsSL https://github.com/vrana/adminer/releases/download/v$ADMINER_VERSION/adminer-$ADMINER_VERSION.php -o adminer.php &&	echo "$ADMINER_DOWNLOAD_SHA256  adminer.php" |sha256sum -c - &&	curl -fsSL https://github.com/vrana/adminer/archive/v$ADMINER_VERSION.tar.gz -o source.tar.gz &&	echo "$ADMINER_SRC_DOWNLOAD_SHA256  source.tar.gz" |sha256sum -c - &&	tar xzf source.tar.gz --strip-components=1 "adminer-$ADMINER_VERSION/designs/" "adminer-$ADMINER_VERSION/plugins/" &&	rm source.tar.gz # buildkit
# Tue, 08 Dec 2026 01:23:51 GMT
COPY entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 01:23:51 GMT
ENTRYPOINT ["entrypoint.sh" "docker-php-entrypoint"]
# Tue, 08 Dec 2026 01:23:51 GMT
USER adminer
# Tue, 08 Dec 2026 01:23:51 GMT
CMD ["php" "-S" "[::]:8080" "-t" "/var/www/html"]
# Tue, 08 Dec 2026 01:23:51 GMT
EXPOSE map[8080/tcp:{}]
```

-	Layers:
	-	`sha256:916b0eb93fdee80c2fba4dbe91e5d1bec47c7d8424a3a15ad7f7526b3032a30b`  
		Last Modified: Fri, 04 Dec 2026 01:25:41 GMT  
		Size: 3.9 MB (3870084 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:61fa6f7033db18fad05be2834ef92e1481e4e50f53975dcc2fdf17827bbe04ff`  
		Last Modified: Tue, 08 Dec 2026 01:05:25 GMT  
		Size: 3.5 MB (3469759 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:830b411013c09f81c8b6a72f3edfa2772ffadd3eaab3c3b6ab27dd47691b8ac8`  
		Last Modified: Tue, 08 Dec 2026 01:05:25 GMT  
		Size: 947.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0da6315cc65891a22a79fcac4f39621ef02485937b2c0b51eb4623daa16f4e49`  
		Last Modified: Tue, 08 Dec 2026 01:05:25 GMT  
		Size: 222.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ba5d0c8075d5db2b808387745f6b52d9cd7e35d27adbdee08fa412370ad40ccd`  
		Last Modified: Tue, 08 Dec 2026 01:16:12 GMT  
		Size: 13.9 MB (13934077 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2e77f720f64b1d3d737681e43927a605ed3a8e0c88a8b77bece4584f30dc214f`  
		Last Modified: Tue, 08 Dec 2026 01:16:11 GMT  
		Size: 490.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:87babdb37cde211370a53821f8074a9c05b0cabc6074fece4f3f874ea0054c00`  
		Last Modified: Tue, 08 Dec 2026 01:16:12 GMT  
		Size: 20.5 MB (20534572 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e1db9914e9b25d136e5b519e6b7a588dd53e645c3100b1fb6e6e0346c4382d8d`  
		Last Modified: Tue, 08 Dec 2026 01:16:11 GMT  
		Size: 2.4 KB (2448 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f70b18b8d1827032cac5fe27df5fca702004e1953f065871b21802d2ffe5c9e1`  
		Last Modified: Tue, 08 Dec 2026 01:16:12 GMT  
		Size: 22.4 KB (22366 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f4a40596a3d6af59d8a38f41128851ca8c4c78df68c2dd7fbbd11d38922994dc`  
		Last Modified: Tue, 08 Dec 2026 01:16:12 GMT  
		Size: 22.4 KB (22377 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:58280a19f379fea7fad214a26cc56cdabf53a608e7f024d3e5597778317f5b46`  
		Last Modified: Tue, 08 Dec 2026 01:23:55 GMT  
		Size: 303.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9f2366faaa82c4f51b004bb6151b44f05a9e1839a1f1ecde19f5351bad21c2ac`  
		Last Modified: Tue, 08 Dec 2026 01:23:55 GMT  
		Size: 1.1 KB (1051 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e052f539805d1e9133b3e38c4dc8cace19fa8ad3050a2d0111eac82dedd0aeff`  
		Last Modified: Tue, 08 Dec 2026 01:23:55 GMT  
		Size: 1.5 MB (1468696 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:17c369bb75b08ccad1fa3707b6041a5303335b4856bf515d42b7924ec63a60c2`  
		Last Modified: Tue, 08 Dec 2026 01:23:55 GMT  
		Size: 1.8 KB (1768 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fb9aa763e5a3d5b05344f3152f7e0ed017beba95799b0e7df8080f4fd77ea9f7`  
		Last Modified: Tue, 08 Dec 2026 01:23:56 GMT  
		Size: 598.2 KB (598155 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1aef0c48a0bb9e8cb96fcf1a5d263b62cc9c1a66e614bd3d8f30ca6191a6569f`  
		Last Modified: Tue, 08 Dec 2026 01:23:56 GMT  
		Size: 490.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `adminer:5-standalone` - unknown; unknown

```console
$ docker pull adminer@sha256:a8dda566ddbb7f29850a9a67ea848a7f2ec1db3850888f7e3feac6020e73bc0c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **35.3 KB (35253 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5785ada2456ccbabadbfbeeac4efcb84323f1a8e7277067bef3d8448e4796956`

```dockerfile
```

-	Layers:
	-	`sha256:ff98898f64adfca22f9b58acaaa812eb1347e7db3039dc31b67e323da62b28d3`  
		Last Modified: Tue, 08 Dec 2026 01:23:55 GMT  
		Size: 35.3 KB (35253 bytes)  
		MIME: application/vnd.in-toto+json

### `adminer:5-standalone` - linux; arm variant v6

```console
$ docker pull adminer@sha256:59cb66ba4c6a34b41446b4cd04b3470ccf15a49a5bb04035b7005e558e21d481
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **41.6 MB (41605619 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:28205be2014204d8bae7760308379e0d044a2ccaef945b3469241f91f43368ca`
-	Entrypoint: `["entrypoint.sh","docker-php-entrypoint"]`
-	Default Command: `["php","-S","[::]:8080","-t","\/var\/www\/html"]`

```dockerfile
# Fri, 04 Dec 2026 01:22:38 GMT
ADD alpine-minirootfs-3.25.0-armhf.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:22:38 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 00:56:58 GMT
ENV PHPIZE_DEPS=autoconf 		dpkg-dev dpkg 		file 		g++ 		gcc 		libc-dev 		make 		pkgconf 		re2c
# Tue, 08 Dec 2026 00:56:58 GMT
RUN apk add --no-cache 		ca-certificates 		curl 		openssl 		tar 		xz # buildkit
# Tue, 08 Dec 2026 00:56:58 GMT
RUN set -eux; 	adduser -u 82 -D -S -G www-data www-data # buildkit
# Tue, 08 Dec 2026 00:56:58 GMT
ENV PHP_INI_DIR=/usr/local/etc/php
# Tue, 08 Dec 2026 00:56:58 GMT
RUN set -eux; 	mkdir -p "$PHP_INI_DIR/conf.d"; 	[ ! -d /var/www/html ]; 	mkdir -p /var/www/html; 	chown www-data:www-data /var/www/html; 	chmod 1777 /var/www/html # buildkit
# Tue, 08 Dec 2026 00:56:58 GMT
ENV PHP_CFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Tue, 08 Dec 2026 00:56:58 GMT
ENV PHP_CPPFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Tue, 08 Dec 2026 00:56:58 GMT
ENV PHP_LDFLAGS=-Wl,-O1 -pie
# Tue, 08 Dec 2026 00:56:58 GMT
ENV GPG_KEYS=AFD8691FDAEDF03BDF6E460563F15A9B715376CA 9D7F99A0CB8F05C8A6958D6256A97AF7600A39A6 0616E93D95AF471243E26761770426E17EBBB3DD
# Tue, 08 Dec 2026 00:56:58 GMT
ENV PHP_VERSION=8.4.28
# Tue, 08 Dec 2026 00:56:58 GMT
ENV PHP_URL=https://www.php.net/distributions/php-8.4.28.tar.xz PHP_ASC_URL=https://www.php.net/distributions/php-8.4.28.tar.xz.asc
# Tue, 08 Dec 2026 00:56:58 GMT
ENV PHP_SHA256=0c8ec360e5dd8154f270b2fd50cd44ecc824e6ee39c85f911312b80d4daecd72
# Tue, 08 Dec 2026 01:18:21 GMT
RUN set -eux; 		apk add --no-cache --virtual .fetch-deps gnupg; 		mkdir -p /usr/src; 	cd /usr/src; 		curl -fsSL -o php.tar.xz "$PHP_URL"; 		if [ -n "$PHP_SHA256" ]; then 		echo "$PHP_SHA256 *php.tar.xz" | sha256sum -c -; 	fi; 		curl -fsSL -o php.tar.xz.asc "$PHP_ASC_URL"; 	export GNUPGHOME="$(mktemp -d)"; 	for key in $GPG_KEYS; do 		gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	done; 	gpg --batch --verify php.tar.xz.asc php.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		apk del --no-network .fetch-deps # buildkit
# Tue, 08 Dec 2026 01:18:21 GMT
COPY docker-php-source /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 01:21:27 GMT
RUN set -eux; 	apk add --no-cache --virtual .build-deps 		$PHPIZE_DEPS 		argon2-dev 		coreutils 		curl-dev 		gnu-libiconv-dev 		libsodium-dev 		libxml2-dev 		linux-headers 		oniguruma-dev 		openssl-dev 		readline-dev 		sqlite-dev 	; 		rm -vf /usr/include/iconv.h; 		export 		CFLAGS="$PHP_CFLAGS" 		CPPFLAGS="$PHP_CPPFLAGS" 		LDFLAGS="$PHP_LDFLAGS" 		PHP_BUILD_PROVIDER='https://github.com/docker-library/php' 		PHP_UNAME='Linux - Docker' 	; 	docker-php-source extract; 	cd /usr/src/php; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		'i686-linux-'*) 			export 				CFLAGS="$CFLAGS -msse2 -mfpmath=sse" 				CPPFLAGS="$CPPFLAGS -msse2 -mfpmath=sse" 			; 			;; 	esac; 	test "$PHP_INI_DIR" != "${PHP_INI_DIR%/php}"; 	./configure 		--build="$gnuArch" 		--sysconfdir="${PHP_INI_DIR%/php}" 		--with-config-file-path="$PHP_INI_DIR" 		--with-config-file-scan-dir="$PHP_INI_DIR/conf.d" 				--enable-option-checking=fatal 				--with-mhash 				--with-pic 				--enable-mbstring 		--enable-mysqlnd 		--with-password-argon2 		--with-sodium=shared 		--with-pdo-sqlite=/usr 		--with-sqlite3=/usr 				--with-curl 		--with-iconv=/usr 		--with-openssl 		--with-readline 		--with-zlib 				--enable-phpdbg 		--enable-phpdbg-readline 				--with-pear 			; 	make -j "$(nproc)"; 	find -type f -name '*.a' -delete; 	make install; 	find 		/usr/local 		-type f 		-perm '/0111' 		-exec sh -euxc ' 			strip --strip-all "$@" || : 		' -- '{}' + 	; 	make clean; 		cp -v php.ini-* "$PHP_INI_DIR/"; 		cd /; 	docker-php-source delete; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-cache $runDeps; 		apk del --no-network .build-deps; 		pecl update-channels; 	rm -rf /tmp/pear ~/.pearrc; 		php --version # buildkit
# Tue, 08 Dec 2026 01:21:27 GMT
COPY docker-php-ext-* docker-php-entrypoint /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 01:21:28 GMT
RUN docker-php-ext-enable opcache # buildkit
# Tue, 08 Dec 2026 01:21:29 GMT
RUN docker-php-ext-enable sodium # buildkit
# Tue, 08 Dec 2026 01:21:29 GMT
ENTRYPOINT ["docker-php-entrypoint"]
# Tue, 08 Dec 2026 01:21:29 GMT
CMD ["php" "-a"]
# Tue, 08 Dec 2026 02:17:45 GMT
RUN echo "upload_max_filesize = 128M" >> /usr/local/etc/php/conf.d/0-upload_large_dumps.ini &&	echo "post_max_size = 128M" >> /usr/local/etc/php/conf.d/0-upload_large_dumps.ini &&	echo "memory_limit = 1G" >> /usr/local/etc/php/conf.d/0-upload_large_dumps.ini &&	echo "max_execution_time = 600" >> /usr/local/etc/php/conf.d/0-upload_large_dumps.ini &&	echo "max_input_vars = 5000" >> /usr/local/etc/php/conf.d/0-upload_large_dumps.ini # buildkit
# Tue, 08 Dec 2026 02:17:46 GMT
STOPSIGNAL SIGINT
# Tue, 08 Dec 2026 02:17:46 GMT
RUN addgroup -S adminer &&	adduser -S -G adminer adminer &&	mkdir -p /var/www/html &&	mkdir /var/www/html/plugins-enabled &&	chown -R adminer:adminer /var/www/html # buildkit
# Tue, 08 Dec 2026 02:17:46 GMT
WORKDIR /var/www/html
# Tue, 08 Dec 2026 02:18:27 GMT
RUN set -x &&	apk add --no-cache --virtual .build-deps 	postgresql-dev 	sqlite-dev 	unixodbc-dev 	freetds-dev &&	docker-php-ext-configure pdo_odbc --with-pdo-odbc=unixODBC,/usr &&	docker-php-ext-install 	mysqli 	pdo_pgsql 	pdo_sqlite 	pdo_odbc 	pdo_dblib &&	runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local/lib/php/extensions 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)" &&	apk add --no-cache --virtual .phpexts-rundeps $runDeps &&	apk del --no-network .build-deps # buildkit
# Tue, 08 Dec 2026 02:18:27 GMT
COPY *.php /var/www/html/ # buildkit
# Tue, 08 Dec 2026 02:18:27 GMT
ENV ADMINER_VERSION=5.5.1
# Tue, 08 Dec 2026 02:18:27 GMT
ENV ADMINER_DOWNLOAD_SHA256=f2c70c6403a042d554be1dd8d69b6f6270a97e5b40d2fb7626f46aad821e9a18
# Tue, 08 Dec 2026 02:18:27 GMT
ENV ADMINER_SRC_DOWNLOAD_SHA256=dfac9604fc044e0856fbcacd587db9540df4e67d53a180377f51b9a228d7b136
# Tue, 08 Dec 2026 02:18:27 GMT
RUN set -x &&	curl -fsSL https://github.com/vrana/adminer/releases/download/v$ADMINER_VERSION/adminer-$ADMINER_VERSION.php -o adminer.php &&	echo "$ADMINER_DOWNLOAD_SHA256  adminer.php" |sha256sum -c - &&	curl -fsSL https://github.com/vrana/adminer/archive/v$ADMINER_VERSION.tar.gz -o source.tar.gz &&	echo "$ADMINER_SRC_DOWNLOAD_SHA256  source.tar.gz" |sha256sum -c - &&	tar xzf source.tar.gz --strip-components=1 "adminer-$ADMINER_VERSION/designs/" "adminer-$ADMINER_VERSION/plugins/" &&	rm source.tar.gz # buildkit
# Tue, 08 Dec 2026 02:18:28 GMT
COPY entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 02:18:28 GMT
ENTRYPOINT ["entrypoint.sh" "docker-php-entrypoint"]
# Tue, 08 Dec 2026 02:18:28 GMT
USER adminer
# Tue, 08 Dec 2026 02:18:28 GMT
CMD ["php" "-S" "[::]:8080" "-t" "/var/www/html"]
# Tue, 08 Dec 2026 02:18:28 GMT
EXPOSE map[8080/tcp:{}]
```

-	Layers:
	-	`sha256:7826fd8f57d624bd9b2c5e0fc03978dd2a7b652f7faa676b6e31f9c9e5e50bc8`  
		Last Modified: Fri, 04 Dec 2026 01:22:42 GMT  
		Size: 3.6 MB (3578204 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:97e613b796fc3e0acd716023eb135532cf97146cd8370d2ffd8de18a19e9f8e7`  
		Last Modified: Tue, 08 Dec 2026 01:10:58 GMT  
		Size: 3.4 MB (3432868 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ef5e191b1adacf70416e82ad94e4a15a6732b0b9016fc3b60f80b3fe74c9fdf4`  
		Last Modified: Tue, 08 Dec 2026 01:10:58 GMT  
		Size: 945.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2d759bc36798cd5535ded234cae0deeacb2b8d7e06257e76bc42c4a4c5481cc1`  
		Last Modified: Tue, 08 Dec 2026 01:10:58 GMT  
		Size: 214.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:866d1bfe3461d2ab12cb18962f857081303aadd6ba75db25c3a382330dc757f0`  
		Last Modified: Tue, 08 Dec 2026 01:21:35 GMT  
		Size: 13.9 MB (13934091 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a7c0c650726d7014e7108e82d62829361eddf82621b669e493a4f192957d86dd`  
		Last Modified: Tue, 08 Dec 2026 01:21:34 GMT  
		Size: 488.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3f7a5e88b83b442d7fcbce129179735863b6aaa51202e8ee32c3b74fb134241c`  
		Last Modified: Tue, 08 Dec 2026 01:21:35 GMT  
		Size: 18.5 MB (18544875 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6c6a47cac0229c1e2da32b90225df1ac5fb96a6cc9dc60a73647926b95f44d2e`  
		Last Modified: Tue, 08 Dec 2026 01:21:34 GMT  
		Size: 2.4 KB (2448 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d39e0d7dddbe3b68463a7fc05661410626f11f369fe76bba68b3dc1cfdb67fa5`  
		Last Modified: Tue, 08 Dec 2026 01:21:35 GMT  
		Size: 22.2 KB (22163 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48cb6b6c533f3ac785822d4fcbcb62dbd2a01aee32b2999ca6c293df202d68bc`  
		Last Modified: Tue, 08 Dec 2026 01:21:35 GMT  
		Size: 22.2 KB (22178 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3a881ebf07fb4628057b36d5bcaba1804830cef00e2dba37f0238a70ec8edb08`  
		Last Modified: Tue, 08 Dec 2026 02:18:32 GMT  
		Size: 306.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1304432a49ea5dd9f5d6b955e09a0ac1e733378105e6df2f07f2041710ce17fc`  
		Last Modified: Tue, 08 Dec 2026 02:18:32 GMT  
		Size: 1.0 KB (1048 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:29ea07e5e16454a0617b6f0262a31b469c1ebf847a1bdcaa021bd8d8663151ae`  
		Last Modified: Tue, 08 Dec 2026 02:18:32 GMT  
		Size: 1.5 MB (1465353 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:74ca6b9dcd486300f4266e2f5633628653a74ca1c75f6197d7c41affed45e3bd`  
		Last Modified: Tue, 08 Dec 2026 02:18:32 GMT  
		Size: 1.8 KB (1765 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2006dc9498bf5cffca843bc1b84b78e8a5a2737f92118d8d02e460788c7623ee`  
		Last Modified: Tue, 08 Dec 2026 02:18:33 GMT  
		Size: 598.2 KB (598152 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:70ec9349a8dc49922ef24565ef8907277764fa14732c5e1818cea5512a0d7515`  
		Last Modified: Tue, 08 Dec 2026 02:18:33 GMT  
		Size: 489.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `adminer:5-standalone` - unknown; unknown

```console
$ docker pull adminer@sha256:12f1776198c90fb91a52b5d8ff2f4ec7f3dc148ec2b6b0195623c4a2692c8e45
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **35.4 KB (35372 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7b504b0439a90ecb14edba7d2b802898d471287152f7b67b8ae444503340a956`

```dockerfile
```

-	Layers:
	-	`sha256:1f49e61fdf0cd3177d580047d8265c43dd609d57f5de57ed25710d1477a75e02`  
		Last Modified: Tue, 08 Dec 2026 02:18:31 GMT  
		Size: 35.4 KB (35372 bytes)  
		MIME: application/vnd.in-toto+json

### `adminer:5-standalone` - linux; arm variant v7

```console
$ docker pull adminer@sha256:ddeab8edc06f4804abc9176fd5a245c4301f896f4e510b3aa56c1084de750ac1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **39.9 MB (39894599 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6b9cfd196302915375df218302baa63275c95cbdd9a00b7eb885188ec8ed13d9`
-	Entrypoint: `["entrypoint.sh","docker-php-entrypoint"]`
-	Default Command: `["php","-S","[::]:8080","-t","\/var\/www\/html"]`

```dockerfile
# Fri, 04 Dec 2026 01:22:24 GMT
ADD alpine-minirootfs-3.25.0-armv7.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:22:24 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 01:04:00 GMT
ENV PHPIZE_DEPS=autoconf 		dpkg-dev dpkg 		file 		g++ 		gcc 		libc-dev 		make 		pkgconf 		re2c
# Tue, 08 Dec 2026 01:04:00 GMT
RUN apk add --no-cache 		ca-certificates 		curl 		openssl 		tar 		xz # buildkit
# Tue, 08 Dec 2026 01:04:00 GMT
RUN set -eux; 	adduser -u 82 -D -S -G www-data www-data # buildkit
# Tue, 08 Dec 2026 01:04:00 GMT
ENV PHP_INI_DIR=/usr/local/etc/php
# Tue, 08 Dec 2026 01:04:00 GMT
RUN set -eux; 	mkdir -p "$PHP_INI_DIR/conf.d"; 	[ ! -d /var/www/html ]; 	mkdir -p /var/www/html; 	chown www-data:www-data /var/www/html; 	chmod 1777 /var/www/html # buildkit
# Tue, 08 Dec 2026 01:04:00 GMT
ENV PHP_CFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Tue, 08 Dec 2026 01:04:00 GMT
ENV PHP_CPPFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Tue, 08 Dec 2026 01:04:00 GMT
ENV PHP_LDFLAGS=-Wl,-O1 -pie
# Tue, 08 Dec 2026 01:04:00 GMT
ENV GPG_KEYS=AFD8691FDAEDF03BDF6E460563F15A9B715376CA 9D7F99A0CB8F05C8A6958D6256A97AF7600A39A6 0616E93D95AF471243E26761770426E17EBBB3DD
# Tue, 08 Dec 2026 01:04:00 GMT
ENV PHP_VERSION=8.4.28
# Tue, 08 Dec 2026 01:04:00 GMT
ENV PHP_URL=https://www.php.net/distributions/php-8.4.28.tar.xz PHP_ASC_URL=https://www.php.net/distributions/php-8.4.28.tar.xz.asc
# Tue, 08 Dec 2026 01:04:00 GMT
ENV PHP_SHA256=0c8ec360e5dd8154f270b2fd50cd44ecc824e6ee39c85f911312b80d4daecd72
# Tue, 08 Dec 2026 01:28:43 GMT
RUN set -eux; 		apk add --no-cache --virtual .fetch-deps gnupg; 		mkdir -p /usr/src; 	cd /usr/src; 		curl -fsSL -o php.tar.xz "$PHP_URL"; 		if [ -n "$PHP_SHA256" ]; then 		echo "$PHP_SHA256 *php.tar.xz" | sha256sum -c -; 	fi; 		curl -fsSL -o php.tar.xz.asc "$PHP_ASC_URL"; 	export GNUPGHOME="$(mktemp -d)"; 	for key in $GPG_KEYS; do 		gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	done; 	gpg --batch --verify php.tar.xz.asc php.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		apk del --no-network .fetch-deps # buildkit
# Tue, 08 Dec 2026 01:28:43 GMT
COPY docker-php-source /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 01:31:47 GMT
RUN set -eux; 	apk add --no-cache --virtual .build-deps 		$PHPIZE_DEPS 		argon2-dev 		coreutils 		curl-dev 		gnu-libiconv-dev 		libsodium-dev 		libxml2-dev 		linux-headers 		oniguruma-dev 		openssl-dev 		readline-dev 		sqlite-dev 	; 		rm -vf /usr/include/iconv.h; 		export 		CFLAGS="$PHP_CFLAGS" 		CPPFLAGS="$PHP_CPPFLAGS" 		LDFLAGS="$PHP_LDFLAGS" 		PHP_BUILD_PROVIDER='https://github.com/docker-library/php' 		PHP_UNAME='Linux - Docker' 	; 	docker-php-source extract; 	cd /usr/src/php; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		'i686-linux-'*) 			export 				CFLAGS="$CFLAGS -msse2 -mfpmath=sse" 				CPPFLAGS="$CPPFLAGS -msse2 -mfpmath=sse" 			; 			;; 	esac; 	test "$PHP_INI_DIR" != "${PHP_INI_DIR%/php}"; 	./configure 		--build="$gnuArch" 		--sysconfdir="${PHP_INI_DIR%/php}" 		--with-config-file-path="$PHP_INI_DIR" 		--with-config-file-scan-dir="$PHP_INI_DIR/conf.d" 				--enable-option-checking=fatal 				--with-mhash 				--with-pic 				--enable-mbstring 		--enable-mysqlnd 		--with-password-argon2 		--with-sodium=shared 		--with-pdo-sqlite=/usr 		--with-sqlite3=/usr 				--with-curl 		--with-iconv=/usr 		--with-openssl 		--with-readline 		--with-zlib 				--enable-phpdbg 		--enable-phpdbg-readline 				--with-pear 			; 	make -j "$(nproc)"; 	find -type f -name '*.a' -delete; 	make install; 	find 		/usr/local 		-type f 		-perm '/0111' 		-exec sh -euxc ' 			strip --strip-all "$@" || : 		' -- '{}' + 	; 	make clean; 		cp -v php.ini-* "$PHP_INI_DIR/"; 		cd /; 	docker-php-source delete; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-cache $runDeps; 		apk del --no-network .build-deps; 		pecl update-channels; 	rm -rf /tmp/pear ~/.pearrc; 		php --version # buildkit
# Tue, 08 Dec 2026 01:31:47 GMT
COPY docker-php-ext-* docker-php-entrypoint /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 01:31:48 GMT
RUN docker-php-ext-enable opcache # buildkit
# Tue, 08 Dec 2026 01:31:49 GMT
RUN docker-php-ext-enable sodium # buildkit
# Tue, 08 Dec 2026 01:31:49 GMT
ENTRYPOINT ["docker-php-entrypoint"]
# Tue, 08 Dec 2026 01:31:49 GMT
CMD ["php" "-a"]
# Tue, 08 Dec 2026 02:18:41 GMT
RUN echo "upload_max_filesize = 128M" >> /usr/local/etc/php/conf.d/0-upload_large_dumps.ini &&	echo "post_max_size = 128M" >> /usr/local/etc/php/conf.d/0-upload_large_dumps.ini &&	echo "memory_limit = 1G" >> /usr/local/etc/php/conf.d/0-upload_large_dumps.ini &&	echo "max_execution_time = 600" >> /usr/local/etc/php/conf.d/0-upload_large_dumps.ini &&	echo "max_input_vars = 5000" >> /usr/local/etc/php/conf.d/0-upload_large_dumps.ini # buildkit
# Tue, 08 Dec 2026 02:18:41 GMT
STOPSIGNAL SIGINT
# Tue, 08 Dec 2026 02:18:41 GMT
RUN addgroup -S adminer &&	adduser -S -G adminer adminer &&	mkdir -p /var/www/html &&	mkdir /var/www/html/plugins-enabled &&	chown -R adminer:adminer /var/www/html # buildkit
# Tue, 08 Dec 2026 02:18:41 GMT
WORKDIR /var/www/html
# Tue, 08 Dec 2026 02:19:15 GMT
RUN set -x &&	apk add --no-cache --virtual .build-deps 	postgresql-dev 	sqlite-dev 	unixodbc-dev 	freetds-dev &&	docker-php-ext-configure pdo_odbc --with-pdo-odbc=unixODBC,/usr &&	docker-php-ext-install 	mysqli 	pdo_pgsql 	pdo_sqlite 	pdo_odbc 	pdo_dblib &&	runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local/lib/php/extensions 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)" &&	apk add --no-cache --virtual .phpexts-rundeps $runDeps &&	apk del --no-network .build-deps # buildkit
# Tue, 08 Dec 2026 02:19:15 GMT
COPY *.php /var/www/html/ # buildkit
# Tue, 08 Dec 2026 02:19:15 GMT
ENV ADMINER_VERSION=5.5.1
# Tue, 08 Dec 2026 02:19:15 GMT
ENV ADMINER_DOWNLOAD_SHA256=f2c70c6403a042d554be1dd8d69b6f6270a97e5b40d2fb7626f46aad821e9a18
# Tue, 08 Dec 2026 02:19:15 GMT
ENV ADMINER_SRC_DOWNLOAD_SHA256=dfac9604fc044e0856fbcacd587db9540df4e67d53a180377f51b9a228d7b136
# Tue, 08 Dec 2026 02:19:16 GMT
RUN set -x &&	curl -fsSL https://github.com/vrana/adminer/releases/download/v$ADMINER_VERSION/adminer-$ADMINER_VERSION.php -o adminer.php &&	echo "$ADMINER_DOWNLOAD_SHA256  adminer.php" |sha256sum -c - &&	curl -fsSL https://github.com/vrana/adminer/archive/v$ADMINER_VERSION.tar.gz -o source.tar.gz &&	echo "$ADMINER_SRC_DOWNLOAD_SHA256  source.tar.gz" |sha256sum -c - &&	tar xzf source.tar.gz --strip-components=1 "adminer-$ADMINER_VERSION/designs/" "adminer-$ADMINER_VERSION/plugins/" &&	rm source.tar.gz # buildkit
# Tue, 08 Dec 2026 02:19:16 GMT
COPY entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 02:19:16 GMT
ENTRYPOINT ["entrypoint.sh" "docker-php-entrypoint"]
# Tue, 08 Dec 2026 02:19:16 GMT
USER adminer
# Tue, 08 Dec 2026 02:19:16 GMT
CMD ["php" "-S" "[::]:8080" "-t" "/var/www/html"]
# Tue, 08 Dec 2026 02:19:16 GMT
EXPOSE map[8080/tcp:{}]
```

-	Layers:
	-	`sha256:b03a6a637b37a567a0d97c6b3fed751c70b3c6dc182c96db1d99698bafa93463`  
		Last Modified: Fri, 04 Dec 2026 01:22:30 GMT  
		Size: 3.3 MB (3285517 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:204110f346e77da2cbb1a6cda95f5a43f190db04f4c4b99093b9633294d9c29a`  
		Last Modified: Tue, 08 Dec 2026 01:07:19 GMT  
		Size: 3.2 MB (3239533 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c85623d4ea8ebed6be2206fcc44ea512c829830abda0e750b8f001efe8af0f78`  
		Last Modified: Tue, 08 Dec 2026 01:07:19 GMT  
		Size: 945.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f4e0e46a27b9d2b038c71351a90243162bd96d4079e6bd9050d59fe3d3ba4af9`  
		Last Modified: Tue, 08 Dec 2026 01:07:19 GMT  
		Size: 217.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cc26ea5c6212a20a813d3883cdebcec95b8f1013ae0f5d907ac6a5fee7a17269`  
		Last Modified: Tue, 08 Dec 2026 01:31:56 GMT  
		Size: 13.9 MB (13934093 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f5f7c966b9fa46e9ad2b382c7cfc5668f69089fd0777637381a985fa731fade1`  
		Last Modified: Tue, 08 Dec 2026 01:31:55 GMT  
		Size: 487.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b8b82837a7622338240e0f3a650f061767eca60588aea5f885b5b59044db0635`  
		Last Modified: Tue, 08 Dec 2026 01:31:56 GMT  
		Size: 17.5 MB (17470640 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:56756719fabc2fec72bcd024b30a14a0274d79a250181c844972500ec90169fc`  
		Last Modified: Tue, 08 Dec 2026 01:31:55 GMT  
		Size: 2.5 KB (2450 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f10adea2fedab4b3776bae6de527532241785d512932d1aa1e371a064712e9af`  
		Last Modified: Tue, 08 Dec 2026 01:31:57 GMT  
		Size: 22.2 KB (22172 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6a56129879d887ef6878ffceb3be37e085476bfd56a51d3214e2bf0d90425f29`  
		Last Modified: Tue, 08 Dec 2026 01:31:57 GMT  
		Size: 22.2 KB (22186 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e9af244e79e52351010473f0ee6fe69814c59d8bd6f96b39e07cf57d61a0e71e`  
		Last Modified: Tue, 08 Dec 2026 02:19:20 GMT  
		Size: 304.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a9ef614c4dee5fcc0cbb573c17d1613bce340ca9d96e2d06169d79a8d688743b`  
		Last Modified: Tue, 08 Dec 2026 02:19:20 GMT  
		Size: 1.1 KB (1050 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a5cab79d87c5e3a0503d04ac74add9cb6605ae91f71edd1725899f7467f28712`  
		Last Modified: Tue, 08 Dec 2026 02:19:20 GMT  
		Size: 1.3 MB (1314565 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6133153cbe804e3a493ba76d366196b5a0af2a06395a331480e36c00ccddf377`  
		Last Modified: Tue, 08 Dec 2026 02:19:20 GMT  
		Size: 1.8 KB (1767 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ef0cd37231d5335e7040ed19878b1795b71748f263cf051067505f87a0194ca9`  
		Last Modified: Tue, 08 Dec 2026 02:19:21 GMT  
		Size: 598.1 KB (598150 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b5a7e15596f9793cdfc56d242d23b96496e279f1c06150a97b3560f31455c398`  
		Last Modified: Tue, 08 Dec 2026 02:19:21 GMT  
		Size: 491.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `adminer:5-standalone` - unknown; unknown

```console
$ docker pull adminer@sha256:7fcb534d1005712a31f85c3f93738ba1385cc5af60741272ebd6c4193049944c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **35.4 KB (35372 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5ade8c63504295ae3a52946e93a3ff539f71401c5a0a37b92fda3cb304f23742`

```dockerfile
```

-	Layers:
	-	`sha256:3227c0464d6ae8b9004227933a82279f117417ce3a228d2521c7630eddb1a5d2`  
		Last Modified: Tue, 08 Dec 2026 02:19:20 GMT  
		Size: 35.4 KB (35372 bytes)  
		MIME: application/vnd.in-toto+json

### `adminer:5-standalone` - linux; arm64 variant v8

```console
$ docker pull adminer@sha256:6a2929effc0902a9026edaa34e4e7e5abb149520594cdda1948e0a10c2eaa976
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **43.7 MB (43675451 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:95f9af22e16754917e256eda9d8d24add4efea22cc6f8d0cc8c35e7bdc74d271`
-	Entrypoint: `["entrypoint.sh","docker-php-entrypoint"]`
-	Default Command: `["php","-S","[::]:8080","-t","\/var\/www\/html"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:42 GMT
ADD alpine-minirootfs-3.25.1-aarch64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:42 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:15:02 GMT
ENV PHPIZE_DEPS=autoconf 		dpkg-dev dpkg 		file 		g++ 		gcc 		libc-dev 		make 		pkgconf 		re2c
# Wed, 16 Dec 2026 02:15:02 GMT
RUN apk add --no-cache 		ca-certificates 		curl 		openssl 		tar 		xz # buildkit
# Wed, 16 Dec 2026 02:15:02 GMT
RUN set -eux; 	adduser -u 82 -D -S -G www-data www-data # buildkit
# Wed, 16 Dec 2026 02:15:02 GMT
ENV PHP_INI_DIR=/usr/local/etc/php
# Wed, 16 Dec 2026 02:15:03 GMT
RUN set -eux; 	mkdir -p "$PHP_INI_DIR/conf.d"; 	[ ! -d /var/www/html ]; 	mkdir -p /var/www/html; 	chown www-data:www-data /var/www/html; 	chmod 1777 /var/www/html # buildkit
# Wed, 16 Dec 2026 02:15:03 GMT
ENV PHP_CFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Wed, 16 Dec 2026 02:15:03 GMT
ENV PHP_CPPFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Wed, 16 Dec 2026 02:15:03 GMT
ENV PHP_LDFLAGS=-Wl,-O1 -pie
# Wed, 16 Dec 2026 02:15:03 GMT
ENV GPG_KEYS=AFD8691FDAEDF03BDF6E460563F15A9B715376CA 9D7F99A0CB8F05C8A6958D6256A97AF7600A39A6 0616E93D95AF471243E26761770426E17EBBB3DD
# Wed, 16 Dec 2026 02:15:03 GMT
ENV PHP_VERSION=8.4.28
# Wed, 16 Dec 2026 02:15:03 GMT
ENV PHP_URL=https://www.php.net/distributions/php-8.4.28.tar.xz PHP_ASC_URL=https://www.php.net/distributions/php-8.4.28.tar.xz.asc
# Wed, 16 Dec 2026 02:15:03 GMT
ENV PHP_SHA256=0c8ec360e5dd8154f270b2fd50cd44ecc824e6ee39c85f911312b80d4daecd72
# Wed, 16 Dec 2026 02:18:38 GMT
RUN set -eux; 		apk add --no-cache --virtual .fetch-deps gnupg; 		mkdir -p /usr/src; 	cd /usr/src; 		curl -fsSL -o php.tar.xz "$PHP_URL"; 		if [ -n "$PHP_SHA256" ]; then 		echo "$PHP_SHA256 *php.tar.xz" | sha256sum -c -; 	fi; 		curl -fsSL -o php.tar.xz.asc "$PHP_ASC_URL"; 	export GNUPGHOME="$(mktemp -d)"; 	for key in $GPG_KEYS; do 		gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	done; 	gpg --batch --verify php.tar.xz.asc php.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		apk del --no-network .fetch-deps # buildkit
# Wed, 16 Dec 2026 02:18:38 GMT
COPY docker-php-source /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 02:21:52 GMT
RUN set -eux; 	apk add --no-cache --virtual .build-deps 		$PHPIZE_DEPS 		argon2-dev 		coreutils 		curl-dev 		gnu-libiconv-dev 		libsodium-dev 		libxml2-dev 		linux-headers 		oniguruma-dev 		openssl-dev 		readline-dev 		sqlite-dev 	; 		rm -vf /usr/include/iconv.h; 		export 		CFLAGS="$PHP_CFLAGS" 		CPPFLAGS="$PHP_CPPFLAGS" 		LDFLAGS="$PHP_LDFLAGS" 		PHP_BUILD_PROVIDER='https://github.com/docker-library/php' 		PHP_UNAME='Linux - Docker' 	; 	docker-php-source extract; 	cd /usr/src/php; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		'i686-linux-'*) 			export 				CFLAGS="$CFLAGS -msse2 -mfpmath=sse" 				CPPFLAGS="$CPPFLAGS -msse2 -mfpmath=sse" 			; 			;; 	esac; 	test "$PHP_INI_DIR" != "${PHP_INI_DIR%/php}"; 	./configure 		--build="$gnuArch" 		--sysconfdir="${PHP_INI_DIR%/php}" 		--with-config-file-path="$PHP_INI_DIR" 		--with-config-file-scan-dir="$PHP_INI_DIR/conf.d" 				--enable-option-checking=fatal 				--with-mhash 				--with-pic 				--enable-mbstring 		--enable-mysqlnd 		--with-password-argon2 		--with-sodium=shared 		--with-pdo-sqlite=/usr 		--with-sqlite3=/usr 				--with-curl 		--with-iconv=/usr 		--with-openssl 		--with-readline 		--with-zlib 				--enable-phpdbg 		--enable-phpdbg-readline 				--with-pear 			; 	make -j "$(nproc)"; 	find -type f -name '*.a' -delete; 	make install; 	find 		/usr/local 		-type f 		-perm '/0111' 		-exec sh -euxc ' 			strip --strip-all "$@" || : 		' -- '{}' + 	; 	make clean; 		cp -v php.ini-* "$PHP_INI_DIR/"; 		cd /; 	docker-php-source delete; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-cache $runDeps; 		apk del --no-network .build-deps; 		pecl update-channels; 	rm -rf /tmp/pear ~/.pearrc; 		php --version # buildkit
# Wed, 16 Dec 2026 02:21:52 GMT
COPY docker-php-ext-* docker-php-entrypoint /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 02:21:55 GMT
RUN docker-php-ext-enable opcache # buildkit
# Wed, 16 Dec 2026 02:21:55 GMT
RUN docker-php-ext-enable sodium # buildkit
# Wed, 16 Dec 2026 02:21:55 GMT
ENTRYPOINT ["docker-php-entrypoint"]
# Wed, 16 Dec 2026 02:21:55 GMT
CMD ["php" "-a"]
# Wed, 16 Dec 2026 03:48:45 GMT
RUN echo "upload_max_filesize = 128M" >> /usr/local/etc/php/conf.d/0-upload_large_dumps.ini &&	echo "post_max_size = 128M" >> /usr/local/etc/php/conf.d/0-upload_large_dumps.ini &&	echo "memory_limit = 1G" >> /usr/local/etc/php/conf.d/0-upload_large_dumps.ini &&	echo "max_execution_time = 600" >> /usr/local/etc/php/conf.d/0-upload_large_dumps.ini &&	echo "max_input_vars = 5000" >> /usr/local/etc/php/conf.d/0-upload_large_dumps.ini # buildkit
# Wed, 16 Dec 2026 03:48:45 GMT
STOPSIGNAL SIGINT
# Wed, 16 Dec 2026 03:48:45 GMT
RUN addgroup -S adminer &&	adduser -S -G adminer adminer &&	mkdir -p /var/www/html &&	mkdir /var/www/html/plugins-enabled &&	chown -R adminer:adminer /var/www/html # buildkit
# Wed, 16 Dec 2026 03:48:45 GMT
WORKDIR /var/www/html
# Wed, 16 Dec 2026 03:49:21 GMT
RUN set -x &&	apk add --no-cache --virtual .build-deps 	postgresql-dev 	sqlite-dev 	unixodbc-dev 	freetds-dev &&	docker-php-ext-configure pdo_odbc --with-pdo-odbc=unixODBC,/usr &&	docker-php-ext-install 	mysqli 	pdo_pgsql 	pdo_sqlite 	pdo_odbc 	pdo_dblib &&	runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local/lib/php/extensions 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)" &&	apk add --no-cache --virtual .phpexts-rundeps $runDeps &&	apk del --no-network .build-deps # buildkit
# Wed, 16 Dec 2026 03:49:21 GMT
COPY *.php /var/www/html/ # buildkit
# Wed, 16 Dec 2026 03:49:21 GMT
ENV ADMINER_VERSION=5.5.1
# Wed, 16 Dec 2026 03:49:21 GMT
ENV ADMINER_DOWNLOAD_SHA256=f2c70c6403a042d554be1dd8d69b6f6270a97e5b40d2fb7626f46aad821e9a18
# Wed, 16 Dec 2026 03:49:21 GMT
ENV ADMINER_SRC_DOWNLOAD_SHA256=dfac9604fc044e0856fbcacd587db9540df4e67d53a180377f51b9a228d7b136
# Wed, 16 Dec 2026 03:49:24 GMT
RUN set -x &&	curl -fsSL https://github.com/vrana/adminer/releases/download/v$ADMINER_VERSION/adminer-$ADMINER_VERSION.php -o adminer.php &&	echo "$ADMINER_DOWNLOAD_SHA256  adminer.php" |sha256sum -c - &&	curl -fsSL https://github.com/vrana/adminer/archive/v$ADMINER_VERSION.tar.gz -o source.tar.gz &&	echo "$ADMINER_SRC_DOWNLOAD_SHA256  source.tar.gz" |sha256sum -c - &&	tar xzf source.tar.gz --strip-components=1 "adminer-$ADMINER_VERSION/designs/" "adminer-$ADMINER_VERSION/plugins/" &&	rm source.tar.gz # buildkit
# Wed, 16 Dec 2026 03:49:24 GMT
COPY entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 03:49:24 GMT
ENTRYPOINT ["entrypoint.sh" "docker-php-entrypoint"]
# Wed, 16 Dec 2026 03:49:24 GMT
USER adminer
# Wed, 16 Dec 2026 03:49:24 GMT
CMD ["php" "-S" "[::]:8080" "-t" "/var/www/html"]
# Wed, 16 Dec 2026 03:49:24 GMT
EXPOSE map[8080/tcp:{}]
```

-	Layers:
	-	`sha256:a41bd753a09b7ed72d1914aefb9f61000832301f2027d58baee9489242c1d0cb`  
		Last Modified: Wed, 16 Dec 2026 01:13:48 GMT  
		Size: 4.2 MB (4209212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:078647be8b45891849ddd1d8c1e2432756d1388a4d38062e66f50438292c3116`  
		Last Modified: Wed, 16 Dec 2026 02:18:25 GMT  
		Size: 3.5 MB (3490855 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:acc2a0b867158855e6795521388ec05997d24c86ca4d6da001e13faff6f92097`  
		Last Modified: Wed, 16 Dec 2026 02:18:25 GMT  
		Size: 947.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:87627f59c1a63df9dc9a8b817278553d3febec4b5a3a7ca3990f022d1ea60cbe`  
		Last Modified: Wed, 16 Dec 2026 02:18:25 GMT  
		Size: 223.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1a95da8d345b13cdec3069c4053c3e4c293efe9f74a40fad464b2deadc1f905e`  
		Last Modified: Wed, 16 Dec 2026 02:22:03 GMT  
		Size: 13.9 MB (13934088 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e082ad441fe15425c96a2ac022864bda119a1ac1aaae815945eb9c30a6242204`  
		Last Modified: Wed, 16 Dec 2026 02:22:03 GMT  
		Size: 488.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3d40b724615d8f680658ed65720aa9e1ea435194288923c91a59455fb938dd85`  
		Last Modified: Wed, 16 Dec 2026 02:22:03 GMT  
		Size: 19.9 MB (19910067 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1d8a58a383369868da9f3f5e54791e9de28aa3d50cc7e083fcd6d7254dcd52a1`  
		Last Modified: Wed, 16 Dec 2026 02:22:03 GMT  
		Size: 2.4 KB (2443 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ea46f36bac419bf1541daee6ca73b5981972495af7356b9cb9612812d54ba087`  
		Last Modified: Wed, 16 Dec 2026 02:22:04 GMT  
		Size: 22.2 KB (22196 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f4f6317e0468f517ac2b99649db52f71f0a66a02fc8ce392402432f43bdc0eb7`  
		Last Modified: Wed, 16 Dec 2026 02:22:04 GMT  
		Size: 22.2 KB (22212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a2b99596409ef7cbe05e396e381a12c842cadb77279e5d69cedd4616f0b8e918`  
		Last Modified: Wed, 16 Dec 2026 03:49:28 GMT  
		Size: 305.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:08eb35457c0bbc908099caa94c45338a8ceabe1f3ce6bb8a9838e058ca743cd8`  
		Last Modified: Wed, 16 Dec 2026 03:49:28 GMT  
		Size: 1.1 KB (1054 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9ed4f4d762c09273ef2dcb97d8fe95d313c096d8e01f2b7e3c49643a7f65b4b8`  
		Last Modified: Wed, 16 Dec 2026 03:49:28 GMT  
		Size: 1.5 MB (1480912 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:06de077fe5b4a0b573cef8ef76dad9359a468f04ab82f9ee6e933dcba6274544`  
		Last Modified: Wed, 16 Dec 2026 03:49:28 GMT  
		Size: 1.8 KB (1769 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a22ae449f93042ed143fbb8e2bf201db5d3ad4fbb38d031a69ad3a5c1bf5897a`  
		Last Modified: Wed, 16 Dec 2026 03:49:29 GMT  
		Size: 598.2 KB (598156 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ef9f173ed7f36814ceaff45154cd6efac63ca3bf11957c63d8014a258060ace5`  
		Last Modified: Wed, 16 Dec 2026 03:49:29 GMT  
		Size: 492.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `adminer:5-standalone` - unknown; unknown

```console
$ docker pull adminer@sha256:600de78f84da5c558dfd201d41c618d4a0cda03f508aedde024e13e757ce7a32
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **35.4 KB (35402 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6411d351f4a75f546c11dd1a02a5cb4cb5a14a87465bbde27747b4538eb43aed`

```dockerfile
```

-	Layers:
	-	`sha256:66a6cb2543187b983d973f0cd50860d935d8fcab5acdf7e44056700a265c7377`  
		Last Modified: Wed, 16 Dec 2026 03:49:28 GMT  
		Size: 35.4 KB (35402 bytes)  
		MIME: application/vnd.in-toto+json

### `adminer:5-standalone` - linux; 386

```console
$ docker pull adminer@sha256:cf84255b1db33ab7333018751e51403fd74cc01d024b6a4b8d9501adfad218b1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **44.3 MB (44277809 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:aa904705db57592afd4790d1b3f33e4b5bd0dec3f13ea7c9c5f2c246d237b85c`
-	Entrypoint: `["entrypoint.sh","docker-php-entrypoint"]`
-	Default Command: `["php","-S","[::]:8080","-t","\/var\/www\/html"]`

```dockerfile
# Wed, 16 Dec 2026 01:12:37 GMT
ADD alpine-minirootfs-3.25.1-x86.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:12:37 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 01:21:34 GMT
ENV PHPIZE_DEPS=autoconf 		dpkg-dev dpkg 		file 		g++ 		gcc 		libc-dev 		make 		pkgconf 		re2c
# Wed, 16 Dec 2026 01:21:34 GMT
RUN apk add --no-cache 		ca-certificates 		curl 		openssl 		tar 		xz # buildkit
# Wed, 16 Dec 2026 01:21:35 GMT
RUN set -eux; 	adduser -u 82 -D -S -G www-data www-data # buildkit
# Wed, 16 Dec 2026 01:21:35 GMT
ENV PHP_INI_DIR=/usr/local/etc/php
# Wed, 16 Dec 2026 01:21:35 GMT
RUN set -eux; 	mkdir -p "$PHP_INI_DIR/conf.d"; 	[ ! -d /var/www/html ]; 	mkdir -p /var/www/html; 	chown www-data:www-data /var/www/html; 	chmod 1777 /var/www/html # buildkit
# Wed, 16 Dec 2026 01:21:35 GMT
ENV PHP_CFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Wed, 16 Dec 2026 01:21:35 GMT
ENV PHP_CPPFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Wed, 16 Dec 2026 01:21:35 GMT
ENV PHP_LDFLAGS=-Wl,-O1 -pie
# Wed, 16 Dec 2026 01:21:35 GMT
ENV GPG_KEYS=AFD8691FDAEDF03BDF6E460563F15A9B715376CA 9D7F99A0CB8F05C8A6958D6256A97AF7600A39A6 0616E93D95AF471243E26761770426E17EBBB3DD
# Wed, 16 Dec 2026 01:21:35 GMT
ENV PHP_VERSION=8.4.28
# Wed, 16 Dec 2026 01:21:35 GMT
ENV PHP_URL=https://www.php.net/distributions/php-8.4.28.tar.xz PHP_ASC_URL=https://www.php.net/distributions/php-8.4.28.tar.xz.asc
# Wed, 16 Dec 2026 01:21:35 GMT
ENV PHP_SHA256=0c8ec360e5dd8154f270b2fd50cd44ecc824e6ee39c85f911312b80d4daecd72
# Wed, 16 Dec 2026 01:25:15 GMT
RUN set -eux; 		apk add --no-cache --virtual .fetch-deps gnupg; 		mkdir -p /usr/src; 	cd /usr/src; 		curl -fsSL -o php.tar.xz "$PHP_URL"; 		if [ -n "$PHP_SHA256" ]; then 		echo "$PHP_SHA256 *php.tar.xz" | sha256sum -c -; 	fi; 		curl -fsSL -o php.tar.xz.asc "$PHP_ASC_URL"; 	export GNUPGHOME="$(mktemp -d)"; 	for key in $GPG_KEYS; do 		gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	done; 	gpg --batch --verify php.tar.xz.asc php.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		apk del --no-network .fetch-deps # buildkit
# Wed, 16 Dec 2026 01:25:15 GMT
COPY docker-php-source /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 01:28:21 GMT
RUN set -eux; 	apk add --no-cache --virtual .build-deps 		$PHPIZE_DEPS 		argon2-dev 		coreutils 		curl-dev 		gnu-libiconv-dev 		libsodium-dev 		libxml2-dev 		linux-headers 		oniguruma-dev 		openssl-dev 		readline-dev 		sqlite-dev 	; 		rm -vf /usr/include/iconv.h; 		export 		CFLAGS="$PHP_CFLAGS" 		CPPFLAGS="$PHP_CPPFLAGS" 		LDFLAGS="$PHP_LDFLAGS" 		PHP_BUILD_PROVIDER='https://github.com/docker-library/php' 		PHP_UNAME='Linux - Docker' 	; 	docker-php-source extract; 	cd /usr/src/php; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		'i686-linux-'*) 			export 				CFLAGS="$CFLAGS -msse2 -mfpmath=sse" 				CPPFLAGS="$CPPFLAGS -msse2 -mfpmath=sse" 			; 			;; 	esac; 	test "$PHP_INI_DIR" != "${PHP_INI_DIR%/php}"; 	./configure 		--build="$gnuArch" 		--sysconfdir="${PHP_INI_DIR%/php}" 		--with-config-file-path="$PHP_INI_DIR" 		--with-config-file-scan-dir="$PHP_INI_DIR/conf.d" 				--enable-option-checking=fatal 				--with-mhash 				--with-pic 				--enable-mbstring 		--enable-mysqlnd 		--with-password-argon2 		--with-sodium=shared 		--with-pdo-sqlite=/usr 		--with-sqlite3=/usr 				--with-curl 		--with-iconv=/usr 		--with-openssl 		--with-readline 		--with-zlib 				--enable-phpdbg 		--enable-phpdbg-readline 				--with-pear 			; 	make -j "$(nproc)"; 	find -type f -name '*.a' -delete; 	make install; 	find 		/usr/local 		-type f 		-perm '/0111' 		-exec sh -euxc ' 			strip --strip-all "$@" || : 		' -- '{}' + 	; 	make clean; 		cp -v php.ini-* "$PHP_INI_DIR/"; 		cd /; 	docker-php-source delete; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-cache $runDeps; 		apk del --no-network .build-deps; 		pecl update-channels; 	rm -rf /tmp/pear ~/.pearrc; 		php --version # buildkit
# Wed, 16 Dec 2026 01:28:21 GMT
COPY docker-php-ext-* docker-php-entrypoint /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 01:28:22 GMT
RUN docker-php-ext-enable opcache # buildkit
# Wed, 16 Dec 2026 01:28:22 GMT
RUN docker-php-ext-enable sodium # buildkit
# Wed, 16 Dec 2026 01:28:22 GMT
ENTRYPOINT ["docker-php-entrypoint"]
# Wed, 16 Dec 2026 01:28:22 GMT
CMD ["php" "-a"]
# Wed, 16 Dec 2026 02:13:17 GMT
RUN echo "upload_max_filesize = 128M" >> /usr/local/etc/php/conf.d/0-upload_large_dumps.ini &&	echo "post_max_size = 128M" >> /usr/local/etc/php/conf.d/0-upload_large_dumps.ini &&	echo "memory_limit = 1G" >> /usr/local/etc/php/conf.d/0-upload_large_dumps.ini &&	echo "max_execution_time = 600" >> /usr/local/etc/php/conf.d/0-upload_large_dumps.ini &&	echo "max_input_vars = 5000" >> /usr/local/etc/php/conf.d/0-upload_large_dumps.ini # buildkit
# Wed, 16 Dec 2026 02:13:17 GMT
STOPSIGNAL SIGINT
# Wed, 16 Dec 2026 02:13:17 GMT
RUN addgroup -S adminer &&	adduser -S -G adminer adminer &&	mkdir -p /var/www/html &&	mkdir /var/www/html/plugins-enabled &&	chown -R adminer:adminer /var/www/html # buildkit
# Wed, 16 Dec 2026 02:13:17 GMT
WORKDIR /var/www/html
# Wed, 16 Dec 2026 02:13:44 GMT
RUN set -x &&	apk add --no-cache --virtual .build-deps 	postgresql-dev 	sqlite-dev 	unixodbc-dev 	freetds-dev &&	docker-php-ext-configure pdo_odbc --with-pdo-odbc=unixODBC,/usr &&	docker-php-ext-install 	mysqli 	pdo_pgsql 	pdo_sqlite 	pdo_odbc 	pdo_dblib &&	runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local/lib/php/extensions 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)" &&	apk add --no-cache --virtual .phpexts-rundeps $runDeps &&	apk del --no-network .build-deps # buildkit
# Wed, 16 Dec 2026 02:13:44 GMT
COPY *.php /var/www/html/ # buildkit
# Wed, 16 Dec 2026 02:13:44 GMT
ENV ADMINER_VERSION=5.5.1
# Wed, 16 Dec 2026 02:13:44 GMT
ENV ADMINER_DOWNLOAD_SHA256=f2c70c6403a042d554be1dd8d69b6f6270a97e5b40d2fb7626f46aad821e9a18
# Wed, 16 Dec 2026 02:13:44 GMT
ENV ADMINER_SRC_DOWNLOAD_SHA256=dfac9604fc044e0856fbcacd587db9540df4e67d53a180377f51b9a228d7b136
# Wed, 16 Dec 2026 02:13:45 GMT
RUN set -x &&	curl -fsSL https://github.com/vrana/adminer/releases/download/v$ADMINER_VERSION/adminer-$ADMINER_VERSION.php -o adminer.php &&	echo "$ADMINER_DOWNLOAD_SHA256  adminer.php" |sha256sum -c - &&	curl -fsSL https://github.com/vrana/adminer/archive/v$ADMINER_VERSION.tar.gz -o source.tar.gz &&	echo "$ADMINER_SRC_DOWNLOAD_SHA256  source.tar.gz" |sha256sum -c - &&	tar xzf source.tar.gz --strip-components=1 "adminer-$ADMINER_VERSION/designs/" "adminer-$ADMINER_VERSION/plugins/" &&	rm source.tar.gz # buildkit
# Wed, 16 Dec 2026 02:13:45 GMT
COPY entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 02:13:45 GMT
ENTRYPOINT ["entrypoint.sh" "docker-php-entrypoint"]
# Wed, 16 Dec 2026 02:13:45 GMT
USER adminer
# Wed, 16 Dec 2026 02:13:45 GMT
CMD ["php" "-S" "[::]:8080" "-t" "/var/www/html"]
# Wed, 16 Dec 2026 02:13:45 GMT
EXPOSE map[8080/tcp:{}]
```

-	Layers:
	-	`sha256:8d55b18cae02c445238bb1368423f924a6b74b9e8568a68f85e1f460fa651d67`  
		Last Modified: Wed, 16 Dec 2026 01:12:42 GMT  
		Size: 3.7 MB (3696229 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fb276eb0e91699c7bd73882f623e2e82caed01c962c95e3c83247289753b37e3`  
		Last Modified: Wed, 16 Dec 2026 01:25:02 GMT  
		Size: 3.5 MB (3519241 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fe0a02aaf9bb57161ef9a3e2185dfe4f1143e5a77101cf4a7cccea7ed6d9079b`  
		Last Modified: Wed, 16 Dec 2026 01:25:01 GMT  
		Size: 944.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bdcebac732a8055c70fc6e065ef7c14f3a5375f9be87b73bbe852abf194d7106`  
		Last Modified: Wed, 16 Dec 2026 01:25:02 GMT  
		Size: 221.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e43d58af94c03cb1618dc62e9cf2b37489f57dab337f1a40e6d3d181ddbdb132`  
		Last Modified: Wed, 16 Dec 2026 01:28:30 GMT  
		Size: 13.9 MB (13934071 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:72c3397278bb0a6b6ef1fce647cd60e3aae1f8ca6ac4466d4fef2c59825a4ba5`  
		Last Modified: Wed, 16 Dec 2026 01:28:29 GMT  
		Size: 492.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2b0e8a43e188f2d3c4db6da19de0b438f14f1d5b79b26ba01951ea6f55dddd7b`  
		Last Modified: Wed, 16 Dec 2026 01:28:31 GMT  
		Size: 21.0 MB (20980179 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2f5b43921f35782a265a9245ab30a40eb76d8726dcbd459366fcf12a9dcec154`  
		Last Modified: Wed, 16 Dec 2026 01:28:29 GMT  
		Size: 2.4 KB (2443 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fe79252df7a0d49816856f4cade9d98267a9690e918d15bbd0f6893dda84ebf9`  
		Last Modified: Wed, 16 Dec 2026 01:28:31 GMT  
		Size: 22.4 KB (22386 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5e7efb01f5c74671b72a3710cf0198ac0f69dea83a1663a886abeff0db40d6a2`  
		Last Modified: Wed, 16 Dec 2026 01:28:31 GMT  
		Size: 22.4 KB (22396 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:64dbc8c68ca8df79aa9ec81d1d4eb274a91e9665922cdbfc7369b0d30228ae11`  
		Last Modified: Wed, 16 Dec 2026 02:13:49 GMT  
		Size: 304.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a9e9dbc22193f8b3e7a85f1877f92c1115d13f95b050fc7f3a824bf95b7aec6f`  
		Last Modified: Wed, 16 Dec 2026 02:13:49 GMT  
		Size: 1.1 KB (1050 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ca5124982f86669b1873598e979d05da7aaee1791c41d5e6572ec3f7f1826358`  
		Last Modified: Wed, 16 Dec 2026 02:13:50 GMT  
		Size: 1.5 MB (1497409 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1807e4bbd2b1890ed76befea1f0a5cac0063eb740b763f24a3359e28644e4e8a`  
		Last Modified: Wed, 16 Dec 2026 02:13:50 GMT  
		Size: 1.8 KB (1770 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fcb3f99f90f2b37951b94e71b6b8ac35812b5021549a142059febabe6d0c9ed3`  
		Last Modified: Wed, 16 Dec 2026 02:13:51 GMT  
		Size: 598.2 KB (598154 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cba3c9692644a724d810a20487bf3a2923fb80ba1d0dcc8adfc1f1952b02280b`  
		Last Modified: Wed, 16 Dec 2026 02:13:51 GMT  
		Size: 488.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `adminer:5-standalone` - unknown; unknown

```console
$ docker pull adminer@sha256:d34fdf306982df9c8acbc9055274306af21543b4cac8cc4d6c641e4f5c841edb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **35.2 KB (35215 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:771ff3ffaa1715eb180217389dd82b06d4dd8c6f05ab583c7f99648fc917ef43`

```dockerfile
```

-	Layers:
	-	`sha256:a59cd9ed025344eac208d781b7a6efcb21c01b5fd2a90d84c047b55ee00a0a6b`  
		Last Modified: Wed, 16 Dec 2026 02:13:49 GMT  
		Size: 35.2 KB (35215 bytes)  
		MIME: application/vnd.in-toto+json

### `adminer:5-standalone` - linux; ppc64le

```console
$ docker pull adminer@sha256:14588e9ab6bc340231f1444d62319782aa88ec941af2c064850e0e826c3d1dc7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **45.2 MB (45179849 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5284c7e5af2d0a0157f705de6cece6d1a67bcd6ffb61474d9e23f0963e08c316`
-	Entrypoint: `["entrypoint.sh","docker-php-entrypoint"]`
-	Default Command: `["php","-S","[::]:8080","-t","\/var\/www\/html"]`

```dockerfile
# Fri, 04 Dec 2026 01:46:28 GMT
ADD alpine-minirootfs-3.25.0-ppc64le.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:46:28 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 01:18:43 GMT
ENV PHPIZE_DEPS=autoconf 		dpkg-dev dpkg 		file 		g++ 		gcc 		libc-dev 		make 		pkgconf 		re2c
# Tue, 08 Dec 2026 01:18:43 GMT
RUN apk add --no-cache 		ca-certificates 		curl 		openssl 		tar 		xz # buildkit
# Tue, 08 Dec 2026 01:18:44 GMT
RUN set -eux; 	adduser -u 82 -D -S -G www-data www-data # buildkit
# Tue, 08 Dec 2026 01:18:44 GMT
ENV PHP_INI_DIR=/usr/local/etc/php
# Tue, 08 Dec 2026 01:18:45 GMT
RUN set -eux; 	mkdir -p "$PHP_INI_DIR/conf.d"; 	[ ! -d /var/www/html ]; 	mkdir -p /var/www/html; 	chown www-data:www-data /var/www/html; 	chmod 1777 /var/www/html # buildkit
# Tue, 08 Dec 2026 01:18:45 GMT
ENV PHP_CFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Tue, 08 Dec 2026 01:18:45 GMT
ENV PHP_CPPFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Tue, 08 Dec 2026 01:18:45 GMT
ENV PHP_LDFLAGS=-Wl,-O1 -pie
# Tue, 08 Dec 2026 01:18:45 GMT
ENV GPG_KEYS=AFD8691FDAEDF03BDF6E460563F15A9B715376CA 9D7F99A0CB8F05C8A6958D6256A97AF7600A39A6 0616E93D95AF471243E26761770426E17EBBB3DD
# Tue, 08 Dec 2026 01:18:45 GMT
ENV PHP_VERSION=8.4.28
# Tue, 08 Dec 2026 01:18:45 GMT
ENV PHP_URL=https://www.php.net/distributions/php-8.4.28.tar.xz PHP_ASC_URL=https://www.php.net/distributions/php-8.4.28.tar.xz.asc
# Tue, 08 Dec 2026 01:18:45 GMT
ENV PHP_SHA256=0c8ec360e5dd8154f270b2fd50cd44ecc824e6ee39c85f911312b80d4daecd72
# Tue, 08 Dec 2026 03:21:14 GMT
RUN set -eux; 		apk add --no-cache --virtual .fetch-deps gnupg; 		mkdir -p /usr/src; 	cd /usr/src; 		curl -fsSL -o php.tar.xz "$PHP_URL"; 		if [ -n "$PHP_SHA256" ]; then 		echo "$PHP_SHA256 *php.tar.xz" | sha256sum -c -; 	fi; 		curl -fsSL -o php.tar.xz.asc "$PHP_ASC_URL"; 	export GNUPGHOME="$(mktemp -d)"; 	for key in $GPG_KEYS; do 		gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	done; 	gpg --batch --verify php.tar.xz.asc php.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		apk del --no-network .fetch-deps # buildkit
# Tue, 08 Dec 2026 03:21:16 GMT
COPY docker-php-source /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 03:27:06 GMT
RUN set -eux; 	apk add --no-cache --virtual .build-deps 		$PHPIZE_DEPS 		argon2-dev 		coreutils 		curl-dev 		gnu-libiconv-dev 		libsodium-dev 		libxml2-dev 		linux-headers 		oniguruma-dev 		openssl-dev 		readline-dev 		sqlite-dev 	; 		rm -vf /usr/include/iconv.h; 		export 		CFLAGS="$PHP_CFLAGS" 		CPPFLAGS="$PHP_CPPFLAGS" 		LDFLAGS="$PHP_LDFLAGS" 		PHP_BUILD_PROVIDER='https://github.com/docker-library/php' 		PHP_UNAME='Linux - Docker' 	; 	docker-php-source extract; 	cd /usr/src/php; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		'i686-linux-'*) 			export 				CFLAGS="$CFLAGS -msse2 -mfpmath=sse" 				CPPFLAGS="$CPPFLAGS -msse2 -mfpmath=sse" 			; 			;; 	esac; 	test "$PHP_INI_DIR" != "${PHP_INI_DIR%/php}"; 	./configure 		--build="$gnuArch" 		--sysconfdir="${PHP_INI_DIR%/php}" 		--with-config-file-path="$PHP_INI_DIR" 		--with-config-file-scan-dir="$PHP_INI_DIR/conf.d" 				--enable-option-checking=fatal 				--with-mhash 				--with-pic 				--enable-mbstring 		--enable-mysqlnd 		--with-password-argon2 		--with-sodium=shared 		--with-pdo-sqlite=/usr 		--with-sqlite3=/usr 				--with-curl 		--with-iconv=/usr 		--with-openssl 		--with-readline 		--with-zlib 				--enable-phpdbg 		--enable-phpdbg-readline 				--with-pear 			; 	make -j "$(nproc)"; 	find -type f -name '*.a' -delete; 	make install; 	find 		/usr/local 		-type f 		-perm '/0111' 		-exec sh -euxc ' 			strip --strip-all "$@" || : 		' -- '{}' + 	; 	make clean; 		cp -v php.ini-* "$PHP_INI_DIR/"; 		cd /; 	docker-php-source delete; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-cache $runDeps; 		apk del --no-network .build-deps; 		pecl update-channels; 	rm -rf /tmp/pear ~/.pearrc; 		php --version # buildkit
# Tue, 08 Dec 2026 03:27:06 GMT
COPY docker-php-ext-* docker-php-entrypoint /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 03:27:08 GMT
RUN docker-php-ext-enable opcache # buildkit
# Tue, 08 Dec 2026 03:27:09 GMT
RUN docker-php-ext-enable sodium # buildkit
# Tue, 08 Dec 2026 03:27:09 GMT
ENTRYPOINT ["docker-php-entrypoint"]
# Tue, 08 Dec 2026 03:27:09 GMT
CMD ["php" "-a"]
# Tue, 08 Dec 2026 05:48:56 GMT
RUN echo "upload_max_filesize = 128M" >> /usr/local/etc/php/conf.d/0-upload_large_dumps.ini &&	echo "post_max_size = 128M" >> /usr/local/etc/php/conf.d/0-upload_large_dumps.ini &&	echo "memory_limit = 1G" >> /usr/local/etc/php/conf.d/0-upload_large_dumps.ini &&	echo "max_execution_time = 600" >> /usr/local/etc/php/conf.d/0-upload_large_dumps.ini &&	echo "max_input_vars = 5000" >> /usr/local/etc/php/conf.d/0-upload_large_dumps.ini # buildkit
# Tue, 08 Dec 2026 05:48:56 GMT
STOPSIGNAL SIGINT
# Tue, 08 Dec 2026 05:48:56 GMT
RUN addgroup -S adminer &&	adduser -S -G adminer adminer &&	mkdir -p /var/www/html &&	mkdir /var/www/html/plugins-enabled &&	chown -R adminer:adminer /var/www/html # buildkit
# Tue, 08 Dec 2026 05:48:57 GMT
WORKDIR /var/www/html
# Tue, 08 Dec 2026 05:49:58 GMT
RUN set -x &&	apk add --no-cache --virtual .build-deps 	postgresql-dev 	sqlite-dev 	unixodbc-dev 	freetds-dev &&	docker-php-ext-configure pdo_odbc --with-pdo-odbc=unixODBC,/usr &&	docker-php-ext-install 	mysqli 	pdo_pgsql 	pdo_sqlite 	pdo_odbc 	pdo_dblib &&	runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local/lib/php/extensions 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)" &&	apk add --no-cache --virtual .phpexts-rundeps $runDeps &&	apk del --no-network .build-deps # buildkit
# Tue, 08 Dec 2026 05:50:00 GMT
COPY *.php /var/www/html/ # buildkit
# Tue, 08 Dec 2026 05:50:00 GMT
ENV ADMINER_VERSION=5.5.1
# Tue, 08 Dec 2026 05:50:00 GMT
ENV ADMINER_DOWNLOAD_SHA256=f2c70c6403a042d554be1dd8d69b6f6270a97e5b40d2fb7626f46aad821e9a18
# Tue, 08 Dec 2026 05:50:00 GMT
ENV ADMINER_SRC_DOWNLOAD_SHA256=dfac9604fc044e0856fbcacd587db9540df4e67d53a180377f51b9a228d7b136
# Tue, 08 Dec 2026 05:50:02 GMT
RUN set -x &&	curl -fsSL https://github.com/vrana/adminer/releases/download/v$ADMINER_VERSION/adminer-$ADMINER_VERSION.php -o adminer.php &&	echo "$ADMINER_DOWNLOAD_SHA256  adminer.php" |sha256sum -c - &&	curl -fsSL https://github.com/vrana/adminer/archive/v$ADMINER_VERSION.tar.gz -o source.tar.gz &&	echo "$ADMINER_SRC_DOWNLOAD_SHA256  source.tar.gz" |sha256sum -c - &&	tar xzf source.tar.gz --strip-components=1 "adminer-$ADMINER_VERSION/designs/" "adminer-$ADMINER_VERSION/plugins/" &&	rm source.tar.gz # buildkit
# Tue, 08 Dec 2026 05:50:03 GMT
COPY entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 05:50:03 GMT
ENTRYPOINT ["entrypoint.sh" "docker-php-entrypoint"]
# Tue, 08 Dec 2026 05:50:03 GMT
USER adminer
# Tue, 08 Dec 2026 05:50:03 GMT
CMD ["php" "-S" "[::]:8080" "-t" "/var/www/html"]
# Tue, 08 Dec 2026 05:50:03 GMT
EXPOSE map[8080/tcp:{}]
```

-	Layers:
	-	`sha256:27566861a3922d00c54c643ab0ecde690b5e51cfc5481300eed1d56fdbc4a6d9`  
		Last Modified: Fri, 04 Dec 2026 01:46:40 GMT  
		Size: 3.8 MB (3837217 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:84449c19cfa47530228c5b6ac44202b5d9ad39982ff3257e62b51d49f884f1eb`  
		Last Modified: Tue, 08 Dec 2026 01:24:56 GMT  
		Size: 3.6 MB (3648293 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:79264eb5f03c4544d4fe9ba5fc3693060bab6fbd037e09eeb705e594f07435a2`  
		Last Modified: Tue, 08 Dec 2026 01:24:56 GMT  
		Size: 947.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e0fedd3cf78b01e157cc198d0431e6bb63fb3299c0ae66593d3f165a3fb2485a`  
		Last Modified: Tue, 08 Dec 2026 01:24:56 GMT  
		Size: 222.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9a2f90d10f49a276bb4dd0754a9ecf6eb719fad3ca17e60e5eb6c512f08ba9ed`  
		Last Modified: Tue, 08 Dec 2026 03:27:26 GMT  
		Size: 13.9 MB (13934072 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f22b446a9356275cc783e3517511109cbd7d7a2259f6a5efb8077137b5c71dfd`  
		Last Modified: Tue, 08 Dec 2026 03:27:26 GMT  
		Size: 492.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:33998b055aa6f9245e5823ee7401923fe875c4b3b7e6c369ef27b36dac08168a`  
		Last Modified: Tue, 08 Dec 2026 03:27:27 GMT  
		Size: 21.6 MB (21568055 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8c4498894122bf6481b443d1a243831cd725a75fab21ca32f8403e0f7c5bb51d`  
		Last Modified: Tue, 08 Dec 2026 03:27:26 GMT  
		Size: 2.5 KB (2452 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6df3e908b8eee3152a298f52db1619ee4e79e08d7acbfb6d737544be341280e8`  
		Last Modified: Tue, 08 Dec 2026 03:27:27 GMT  
		Size: 22.2 KB (22194 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e112e109484b0790a6e4cafbf13a0cc5ed5ba09084775210264d1ddffacc1cc7`  
		Last Modified: Tue, 08 Dec 2026 03:27:27 GMT  
		Size: 22.2 KB (22211 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ce253c74f8b0f01f61ea2fafc0b3e29d1b9c797cb2e785a8082047cab6a94b3d`  
		Last Modified: Tue, 08 Dec 2026 05:50:09 GMT  
		Size: 306.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d82efd3157ebe61888d40e521ecf8d409658c5fe4378d2bb64b8d80678f03954`  
		Last Modified: Tue, 08 Dec 2026 05:50:09 GMT  
		Size: 1.1 KB (1050 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0eae39641a3bc29a3b471a92cb6955821e1031c707821d2c55013e6c48968d77`  
		Last Modified: Tue, 08 Dec 2026 05:50:09 GMT  
		Size: 1.5 MB (1541885 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e788e219cea95938b962f7010147a837c7773d24e20da5a970c2bc2ecd255b31`  
		Last Modified: Tue, 08 Dec 2026 05:50:09 GMT  
		Size: 1.8 KB (1770 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f927cbdb6b96211ad019f55250200bcc4f5c0aee915f0e45a0b08614c41d1fef`  
		Last Modified: Tue, 08 Dec 2026 05:50:10 GMT  
		Size: 598.2 KB (598156 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d751b4ead60aae3242d2bbff32eddc90b9a25db6cf99c859148f53f4fd57b072`  
		Last Modified: Tue, 08 Dec 2026 05:50:10 GMT  
		Size: 495.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `adminer:5-standalone` - unknown; unknown

```console
$ docker pull adminer@sha256:64841d484cecfcb3360c4d5e49aec8f87c4ec52bbb6b526101316abf37970cf8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **35.3 KB (35303 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6d0dbcbf27e58281269b7fb92d5bbaf8eeb21a74ca9126f21c02e2d3e150dfed`

```dockerfile
```

-	Layers:
	-	`sha256:f858738685b4109bca8b237cc83cf46c685acb27aba2e333d0e6c3930d980ea8`  
		Last Modified: Tue, 08 Dec 2026 05:50:09 GMT  
		Size: 35.3 KB (35303 bytes)  
		MIME: application/vnd.in-toto+json

### `adminer:5-standalone` - linux; riscv64

```console
$ docker pull adminer@sha256:589db8d2f79a9a9a221b06aa5e82b5f1d9b7c38f9e996f223ccbfc4567c01250
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **43.0 MB (43022042 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7ec6aea2d8d59f09ef4f928c6e61c9276da90e94c01b5aa55d9439ceda1c36b7`
-	Entrypoint: `["entrypoint.sh","docker-php-entrypoint"]`
-	Default Command: `["php","-S","[::]:8080","-t","\/var\/www\/html"]`

```dockerfile
# Fri, 04 Dec 2026 03:17:46 GMT
ADD alpine-minirootfs-3.25.0-riscv64.tar.gz / # buildkit
# Fri, 04 Dec 2026 03:17:46 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 05:06:27 GMT
ENV PHPIZE_DEPS=autoconf 		dpkg-dev dpkg 		file 		g++ 		gcc 		libc-dev 		make 		pkgconf 		re2c
# Tue, 08 Dec 2026 05:06:27 GMT
RUN apk add --no-cache 		ca-certificates 		curl 		openssl 		tar 		xz # buildkit
# Tue, 08 Dec 2026 05:06:28 GMT
RUN set -eux; 	adduser -u 82 -D -S -G www-data www-data # buildkit
# Tue, 08 Dec 2026 05:06:28 GMT
ENV PHP_INI_DIR=/usr/local/etc/php
# Tue, 08 Dec 2026 05:06:28 GMT
RUN set -eux; 	mkdir -p "$PHP_INI_DIR/conf.d"; 	[ ! -d /var/www/html ]; 	mkdir -p /var/www/html; 	chown www-data:www-data /var/www/html; 	chmod 1777 /var/www/html # buildkit
# Tue, 08 Dec 2026 05:06:28 GMT
ENV PHP_CFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Tue, 08 Dec 2026 05:06:28 GMT
ENV PHP_CPPFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Tue, 08 Dec 2026 05:06:28 GMT
ENV PHP_LDFLAGS=-Wl,-O1 -pie
# Tue, 08 Dec 2026 05:06:28 GMT
ENV GPG_KEYS=AFD8691FDAEDF03BDF6E460563F15A9B715376CA 9D7F99A0CB8F05C8A6958D6256A97AF7600A39A6 0616E93D95AF471243E26761770426E17EBBB3DD
# Tue, 08 Dec 2026 05:06:28 GMT
ENV PHP_VERSION=8.4.28
# Tue, 08 Dec 2026 05:06:28 GMT
ENV PHP_URL=https://www.php.net/distributions/php-8.4.28.tar.xz PHP_ASC_URL=https://www.php.net/distributions/php-8.4.28.tar.xz.asc
# Tue, 08 Dec 2026 05:06:28 GMT
ENV PHP_SHA256=0c8ec360e5dd8154f270b2fd50cd44ecc824e6ee39c85f911312b80d4daecd72
# Wed, 09 Dec 2026 15:51:42 GMT
RUN set -eux; 		apk add --no-cache --virtual .fetch-deps gnupg; 		mkdir -p /usr/src; 	cd /usr/src; 		curl -fsSL -o php.tar.xz "$PHP_URL"; 		if [ -n "$PHP_SHA256" ]; then 		echo "$PHP_SHA256 *php.tar.xz" | sha256sum -c -; 	fi; 		curl -fsSL -o php.tar.xz.asc "$PHP_ASC_URL"; 	export GNUPGHOME="$(mktemp -d)"; 	for key in $GPG_KEYS; do 		gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	done; 	gpg --batch --verify php.tar.xz.asc php.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		apk del --no-network .fetch-deps # buildkit
# Wed, 09 Dec 2026 15:51:42 GMT
COPY docker-php-source /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 16:53:02 GMT
RUN set -eux; 	apk add --no-cache --virtual .build-deps 		$PHPIZE_DEPS 		argon2-dev 		coreutils 		curl-dev 		gnu-libiconv-dev 		libsodium-dev 		libxml2-dev 		linux-headers 		oniguruma-dev 		openssl-dev 		readline-dev 		sqlite-dev 	; 		rm -vf /usr/include/iconv.h; 		export 		CFLAGS="$PHP_CFLAGS" 		CPPFLAGS="$PHP_CPPFLAGS" 		LDFLAGS="$PHP_LDFLAGS" 		PHP_BUILD_PROVIDER='https://github.com/docker-library/php' 		PHP_UNAME='Linux - Docker' 	; 	docker-php-source extract; 	cd /usr/src/php; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		'i686-linux-'*) 			export 				CFLAGS="$CFLAGS -msse2 -mfpmath=sse" 				CPPFLAGS="$CPPFLAGS -msse2 -mfpmath=sse" 			; 			;; 	esac; 	test "$PHP_INI_DIR" != "${PHP_INI_DIR%/php}"; 	./configure 		--build="$gnuArch" 		--sysconfdir="${PHP_INI_DIR%/php}" 		--with-config-file-path="$PHP_INI_DIR" 		--with-config-file-scan-dir="$PHP_INI_DIR/conf.d" 				--enable-option-checking=fatal 				--with-mhash 				--with-pic 				--enable-mbstring 		--enable-mysqlnd 		--with-password-argon2 		--with-sodium=shared 		--with-pdo-sqlite=/usr 		--with-sqlite3=/usr 				--with-curl 		--with-iconv=/usr 		--with-openssl 		--with-readline 		--with-zlib 				--enable-phpdbg 		--enable-phpdbg-readline 				--with-pear 			; 	make -j "$(nproc)"; 	find -type f -name '*.a' -delete; 	make install; 	find 		/usr/local 		-type f 		-perm '/0111' 		-exec sh -euxc ' 			strip --strip-all "$@" || : 		' -- '{}' + 	; 	make clean; 		cp -v php.ini-* "$PHP_INI_DIR/"; 		cd /; 	docker-php-source delete; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-cache $runDeps; 		apk del --no-network .build-deps; 		pecl update-channels; 	rm -rf /tmp/pear ~/.pearrc; 		php --version # buildkit
# Wed, 09 Dec 2026 16:53:02 GMT
COPY docker-php-ext-* docker-php-entrypoint /usr/local/bin/ # buildkit
# Wed, 09 Dec 2026 16:53:06 GMT
RUN docker-php-ext-enable opcache # buildkit
# Wed, 09 Dec 2026 16:53:11 GMT
RUN docker-php-ext-enable sodium # buildkit
# Wed, 09 Dec 2026 16:53:11 GMT
ENTRYPOINT ["docker-php-entrypoint"]
# Wed, 09 Dec 2026 16:53:11 GMT
CMD ["php" "-a"]
# Fri, 11 Dec 2026 06:48:36 GMT
RUN echo "upload_max_filesize = 128M" >> /usr/local/etc/php/conf.d/0-upload_large_dumps.ini &&	echo "post_max_size = 128M" >> /usr/local/etc/php/conf.d/0-upload_large_dumps.ini &&	echo "memory_limit = 1G" >> /usr/local/etc/php/conf.d/0-upload_large_dumps.ini &&	echo "max_execution_time = 600" >> /usr/local/etc/php/conf.d/0-upload_large_dumps.ini &&	echo "max_input_vars = 5000" >> /usr/local/etc/php/conf.d/0-upload_large_dumps.ini # buildkit
# Fri, 11 Dec 2026 06:48:36 GMT
STOPSIGNAL SIGINT
# Fri, 11 Dec 2026 06:48:36 GMT
RUN addgroup -S adminer &&	adduser -S -G adminer adminer &&	mkdir -p /var/www/html &&	mkdir /var/www/html/plugins-enabled &&	chown -R adminer:adminer /var/www/html # buildkit
# Fri, 11 Dec 2026 06:48:36 GMT
WORKDIR /var/www/html
# Fri, 11 Dec 2026 06:54:19 GMT
RUN set -x &&	apk add --no-cache --virtual .build-deps 	postgresql-dev 	sqlite-dev 	unixodbc-dev 	freetds-dev &&	docker-php-ext-configure pdo_odbc --with-pdo-odbc=unixODBC,/usr &&	docker-php-ext-install 	mysqli 	pdo_pgsql 	pdo_sqlite 	pdo_odbc 	pdo_dblib &&	runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local/lib/php/extensions 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)" &&	apk add --no-cache --virtual .phpexts-rundeps $runDeps &&	apk del --no-network .build-deps # buildkit
# Fri, 11 Dec 2026 06:54:20 GMT
COPY *.php /var/www/html/ # buildkit
# Fri, 11 Dec 2026 06:54:20 GMT
ENV ADMINER_VERSION=5.5.1
# Fri, 11 Dec 2026 06:54:20 GMT
ENV ADMINER_DOWNLOAD_SHA256=f2c70c6403a042d554be1dd8d69b6f6270a97e5b40d2fb7626f46aad821e9a18
# Fri, 11 Dec 2026 06:54:20 GMT
ENV ADMINER_SRC_DOWNLOAD_SHA256=dfac9604fc044e0856fbcacd587db9540df4e67d53a180377f51b9a228d7b136
# Fri, 11 Dec 2026 06:54:22 GMT
RUN set -x &&	curl -fsSL https://github.com/vrana/adminer/releases/download/v$ADMINER_VERSION/adminer-$ADMINER_VERSION.php -o adminer.php &&	echo "$ADMINER_DOWNLOAD_SHA256  adminer.php" |sha256sum -c - &&	curl -fsSL https://github.com/vrana/adminer/archive/v$ADMINER_VERSION.tar.gz -o source.tar.gz &&	echo "$ADMINER_SRC_DOWNLOAD_SHA256  source.tar.gz" |sha256sum -c - &&	tar xzf source.tar.gz --strip-components=1 "adminer-$ADMINER_VERSION/designs/" "adminer-$ADMINER_VERSION/plugins/" &&	rm source.tar.gz # buildkit
# Fri, 11 Dec 2026 06:54:22 GMT
COPY entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 11 Dec 2026 06:54:22 GMT
ENTRYPOINT ["entrypoint.sh" "docker-php-entrypoint"]
# Fri, 11 Dec 2026 06:54:22 GMT
USER adminer
# Fri, 11 Dec 2026 06:54:22 GMT
CMD ["php" "-S" "[::]:8080" "-t" "/var/www/html"]
# Fri, 11 Dec 2026 06:54:22 GMT
EXPOSE map[8080/tcp:{}]
```

-	Layers:
	-	`sha256:0d1701ffbb80f163afe2631dd823ed5785e7db0144464aaf85b3838326ae8d5b`  
		Last Modified: Fri, 04 Dec 2026 03:18:21 GMT  
		Size: 3.6 MB (3595988 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e6c6dab1f4240f0633cdad19692e3a88262b98aed40abbb07be1a60c551aae9a`  
		Last Modified: Tue, 08 Dec 2026 06:11:26 GMT  
		Size: 3.6 MB (3612795 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a81539609d003e975f3f482072fc1724b87ac3789553532c301c6adbda4c3eb5`  
		Last Modified: Tue, 08 Dec 2026 06:11:26 GMT  
		Size: 945.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:09917caacc81c6d97568ff2d6deeb0b5f4451577d4cc5eb0cc685a87c50e11d8`  
		Last Modified: Tue, 08 Dec 2026 06:11:26 GMT  
		Size: 220.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5d5bc4dc4fc90b47e55d8b82ee68f0cc426e5716b645998384af95d47364d1e3`  
		Last Modified: Wed, 09 Dec 2026 16:54:16 GMT  
		Size: 13.9 MB (13934119 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ca38e07efe7fb5a863fc7a06acf05aee9038a6a4c1946f8dac90c8b52bc9fe5e`  
		Last Modified: Wed, 09 Dec 2026 16:54:12 GMT  
		Size: 496.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3005380c0595c2de3b0a5e865991ac0de2bdc775c94f98b55067121a00346120`  
		Last Modified: Wed, 09 Dec 2026 16:54:17 GMT  
		Size: 19.7 MB (19737442 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:308ab58e495d2fc5c5a36f3fb255da29374a099b584d29fcd269dae8b66ddafc`  
		Last Modified: Wed, 09 Dec 2026 16:54:12 GMT  
		Size: 2.5 KB (2452 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8d4a180909b549f288e312912001ce13d4ccc56e589490339573962507536707`  
		Last Modified: Wed, 09 Dec 2026 16:54:14 GMT  
		Size: 22.2 KB (22212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f90356e63d1fc1388a2d754184873abb14cfa3076bb3b616ad4a8457be584cc4`  
		Last Modified: Wed, 09 Dec 2026 16:54:14 GMT  
		Size: 22.2 KB (22232 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c77abc5670f1c9a9c33da87649095d30393456ec42aa53e551bcb472533744d4`  
		Last Modified: Fri, 11 Dec 2026 06:54:37 GMT  
		Size: 308.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fcc20f6e12132edfc31e055fa97bf062cf8c65f33efeae8e69e107702c6a638f`  
		Last Modified: Fri, 11 Dec 2026 06:54:37 GMT  
		Size: 1.1 KB (1051 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4bfb2eae34d64e0ecec340c1a1b0088e2221e28b7d6ab34a92d6ab2370badcc2`  
		Last Modified: Fri, 11 Dec 2026 06:54:37 GMT  
		Size: 1.5 MB (1491331 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e36d6f7da579c91b1735befcbe5f7a6b65923bf3089ca5a2da71b65eb9b3cd31`  
		Last Modified: Fri, 11 Dec 2026 06:54:37 GMT  
		Size: 1.8 KB (1770 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:db5efbf8d41b6ff6decf8a8221493ef27294efa4d6d3c7447e6ec273d7d58be3`  
		Last Modified: Fri, 11 Dec 2026 06:54:38 GMT  
		Size: 598.2 KB (598154 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3ff9031589685ef75dd12bf44ad62c366b705484c290dcb0773cf6401595dfc9`  
		Last Modified: Fri, 11 Dec 2026 06:54:38 GMT  
		Size: 495.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `adminer:5-standalone` - unknown; unknown

```console
$ docker pull adminer@sha256:db257c5601df2bf02ba0e576d70c127ef264caab85b09459a1daad5d9fb821ec
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **35.3 KB (35303 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c3eb190458be481fa746775e835886afd7d9beec836acb8132173c9436708916`

```dockerfile
```

-	Layers:
	-	`sha256:603ec27ec9552e0e657d175be1a3136bd9a3ba5a8b7124ae937e8d92b79123f2`  
		Last Modified: Fri, 11 Dec 2026 06:54:37 GMT  
		Size: 35.3 KB (35303 bytes)  
		MIME: application/vnd.in-toto+json

### `adminer:5-standalone` - linux; s390x

```console
$ docker pull adminer@sha256:f82b56e68c252462dc4e67ecb8fba9a361c94df2594d660daba6310b7ab9f93b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **43.9 MB (43885136 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f73c166b4be874df0ba56362edcf6a5a59a893633c52b3ccee6d40c869f58880`
-	Entrypoint: `["entrypoint.sh","docker-php-entrypoint"]`
-	Default Command: `["php","-S","[::]:8080","-t","\/var\/www\/html"]`

```dockerfile
# Fri, 04 Dec 2026 02:02:01 GMT
ADD alpine-minirootfs-3.25.0-s390x.tar.gz / # buildkit
# Fri, 04 Dec 2026 02:02:01 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 01:00:08 GMT
ENV PHPIZE_DEPS=autoconf 		dpkg-dev dpkg 		file 		g++ 		gcc 		libc-dev 		make 		pkgconf 		re2c
# Tue, 08 Dec 2026 01:00:08 GMT
RUN apk add --no-cache 		ca-certificates 		curl 		openssl 		tar 		xz # buildkit
# Tue, 08 Dec 2026 01:00:08 GMT
RUN set -eux; 	adduser -u 82 -D -S -G www-data www-data # buildkit
# Tue, 08 Dec 2026 01:00:08 GMT
ENV PHP_INI_DIR=/usr/local/etc/php
# Tue, 08 Dec 2026 01:00:08 GMT
RUN set -eux; 	mkdir -p "$PHP_INI_DIR/conf.d"; 	[ ! -d /var/www/html ]; 	mkdir -p /var/www/html; 	chown www-data:www-data /var/www/html; 	chmod 1777 /var/www/html # buildkit
# Tue, 08 Dec 2026 01:00:08 GMT
ENV PHP_CFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Tue, 08 Dec 2026 01:00:08 GMT
ENV PHP_CPPFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Tue, 08 Dec 2026 01:00:08 GMT
ENV PHP_LDFLAGS=-Wl,-O1 -pie
# Tue, 08 Dec 2026 01:00:08 GMT
ENV GPG_KEYS=AFD8691FDAEDF03BDF6E460563F15A9B715376CA 9D7F99A0CB8F05C8A6958D6256A97AF7600A39A6 0616E93D95AF471243E26761770426E17EBBB3DD
# Tue, 08 Dec 2026 01:00:08 GMT
ENV PHP_VERSION=8.4.28
# Tue, 08 Dec 2026 01:00:08 GMT
ENV PHP_URL=https://www.php.net/distributions/php-8.4.28.tar.xz PHP_ASC_URL=https://www.php.net/distributions/php-8.4.28.tar.xz.asc
# Tue, 08 Dec 2026 01:00:08 GMT
ENV PHP_SHA256=0c8ec360e5dd8154f270b2fd50cd44ecc824e6ee39c85f911312b80d4daecd72
# Tue, 08 Dec 2026 01:41:39 GMT
RUN set -eux; 		apk add --no-cache --virtual .fetch-deps gnupg; 		mkdir -p /usr/src; 	cd /usr/src; 		curl -fsSL -o php.tar.xz "$PHP_URL"; 		if [ -n "$PHP_SHA256" ]; then 		echo "$PHP_SHA256 *php.tar.xz" | sha256sum -c -; 	fi; 		curl -fsSL -o php.tar.xz.asc "$PHP_ASC_URL"; 	export GNUPGHOME="$(mktemp -d)"; 	for key in $GPG_KEYS; do 		gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	done; 	gpg --batch --verify php.tar.xz.asc php.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		apk del --no-network .fetch-deps # buildkit
# Tue, 08 Dec 2026 01:41:40 GMT
COPY docker-php-source /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 01:46:05 GMT
RUN set -eux; 	apk add --no-cache --virtual .build-deps 		$PHPIZE_DEPS 		argon2-dev 		coreutils 		curl-dev 		gnu-libiconv-dev 		libsodium-dev 		libxml2-dev 		linux-headers 		oniguruma-dev 		openssl-dev 		readline-dev 		sqlite-dev 	; 		rm -vf /usr/include/iconv.h; 		export 		CFLAGS="$PHP_CFLAGS" 		CPPFLAGS="$PHP_CPPFLAGS" 		LDFLAGS="$PHP_LDFLAGS" 		PHP_BUILD_PROVIDER='https://github.com/docker-library/php' 		PHP_UNAME='Linux - Docker' 	; 	docker-php-source extract; 	cd /usr/src/php; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		'i686-linux-'*) 			export 				CFLAGS="$CFLAGS -msse2 -mfpmath=sse" 				CPPFLAGS="$CPPFLAGS -msse2 -mfpmath=sse" 			; 			;; 	esac; 	test "$PHP_INI_DIR" != "${PHP_INI_DIR%/php}"; 	./configure 		--build="$gnuArch" 		--sysconfdir="${PHP_INI_DIR%/php}" 		--with-config-file-path="$PHP_INI_DIR" 		--with-config-file-scan-dir="$PHP_INI_DIR/conf.d" 				--enable-option-checking=fatal 				--with-mhash 				--with-pic 				--enable-mbstring 		--enable-mysqlnd 		--with-password-argon2 		--with-sodium=shared 		--with-pdo-sqlite=/usr 		--with-sqlite3=/usr 				--with-curl 		--with-iconv=/usr 		--with-openssl 		--with-readline 		--with-zlib 				--enable-phpdbg 		--enable-phpdbg-readline 				--with-pear 			; 	make -j "$(nproc)"; 	find -type f -name '*.a' -delete; 	make install; 	find 		/usr/local 		-type f 		-perm '/0111' 		-exec sh -euxc ' 			strip --strip-all "$@" || : 		' -- '{}' + 	; 	make clean; 		cp -v php.ini-* "$PHP_INI_DIR/"; 		cd /; 	docker-php-source delete; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-cache $runDeps; 		apk del --no-network .build-deps; 		pecl update-channels; 	rm -rf /tmp/pear ~/.pearrc; 		php --version # buildkit
# Tue, 08 Dec 2026 01:46:07 GMT
COPY docker-php-ext-* docker-php-entrypoint /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 01:46:10 GMT
RUN docker-php-ext-enable opcache # buildkit
# Tue, 08 Dec 2026 01:46:13 GMT
RUN docker-php-ext-enable sodium # buildkit
# Tue, 08 Dec 2026 01:46:13 GMT
ENTRYPOINT ["docker-php-entrypoint"]
# Tue, 08 Dec 2026 01:46:13 GMT
CMD ["php" "-a"]
# Tue, 08 Dec 2026 02:55:24 GMT
RUN echo "upload_max_filesize = 128M" >> /usr/local/etc/php/conf.d/0-upload_large_dumps.ini &&	echo "post_max_size = 128M" >> /usr/local/etc/php/conf.d/0-upload_large_dumps.ini &&	echo "memory_limit = 1G" >> /usr/local/etc/php/conf.d/0-upload_large_dumps.ini &&	echo "max_execution_time = 600" >> /usr/local/etc/php/conf.d/0-upload_large_dumps.ini &&	echo "max_input_vars = 5000" >> /usr/local/etc/php/conf.d/0-upload_large_dumps.ini # buildkit
# Tue, 08 Dec 2026 02:55:27 GMT
STOPSIGNAL SIGINT
# Tue, 08 Dec 2026 02:55:27 GMT
RUN addgroup -S adminer &&	adduser -S -G adminer adminer &&	mkdir -p /var/www/html &&	mkdir /var/www/html/plugins-enabled &&	chown -R adminer:adminer /var/www/html # buildkit
# Tue, 08 Dec 2026 02:55:29 GMT
WORKDIR /var/www/html
# Tue, 08 Dec 2026 02:56:28 GMT
RUN set -x &&	apk add --no-cache --virtual .build-deps 	postgresql-dev 	sqlite-dev 	unixodbc-dev 	freetds-dev &&	docker-php-ext-configure pdo_odbc --with-pdo-odbc=unixODBC,/usr &&	docker-php-ext-install 	mysqli 	pdo_pgsql 	pdo_sqlite 	pdo_odbc 	pdo_dblib &&	runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local/lib/php/extensions 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)" &&	apk add --no-cache --virtual .phpexts-rundeps $runDeps &&	apk del --no-network .build-deps # buildkit
# Tue, 08 Dec 2026 02:56:30 GMT
COPY *.php /var/www/html/ # buildkit
# Tue, 08 Dec 2026 02:56:30 GMT
ENV ADMINER_VERSION=5.5.1
# Tue, 08 Dec 2026 02:56:30 GMT
ENV ADMINER_DOWNLOAD_SHA256=f2c70c6403a042d554be1dd8d69b6f6270a97e5b40d2fb7626f46aad821e9a18
# Tue, 08 Dec 2026 02:56:30 GMT
ENV ADMINER_SRC_DOWNLOAD_SHA256=dfac9604fc044e0856fbcacd587db9540df4e67d53a180377f51b9a228d7b136
# Tue, 08 Dec 2026 02:56:33 GMT
RUN set -x &&	curl -fsSL https://github.com/vrana/adminer/releases/download/v$ADMINER_VERSION/adminer-$ADMINER_VERSION.php -o adminer.php &&	echo "$ADMINER_DOWNLOAD_SHA256  adminer.php" |sha256sum -c - &&	curl -fsSL https://github.com/vrana/adminer/archive/v$ADMINER_VERSION.tar.gz -o source.tar.gz &&	echo "$ADMINER_SRC_DOWNLOAD_SHA256  source.tar.gz" |sha256sum -c - &&	tar xzf source.tar.gz --strip-components=1 "adminer-$ADMINER_VERSION/designs/" "adminer-$ADMINER_VERSION/plugins/" &&	rm source.tar.gz # buildkit
# Tue, 08 Dec 2026 02:56:34 GMT
COPY entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 02:56:34 GMT
ENTRYPOINT ["entrypoint.sh" "docker-php-entrypoint"]
# Tue, 08 Dec 2026 02:56:34 GMT
USER adminer
# Tue, 08 Dec 2026 02:56:34 GMT
CMD ["php" "-S" "[::]:8080" "-t" "/var/www/html"]
# Tue, 08 Dec 2026 02:56:34 GMT
EXPOSE map[8080/tcp:{}]
```

-	Layers:
	-	`sha256:678dd8ae712dc370f8fc08deb563042dd55cacf36703086c9c76cd928e23b4f2`  
		Last Modified: Fri, 04 Dec 2026 02:02:55 GMT  
		Size: 3.7 MB (3729409 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9557ce27f7cbafba5eabaa81146c7a8863c8499ddc99eee02819a79f0022047`  
		Last Modified: Tue, 08 Dec 2026 01:04:33 GMT  
		Size: 3.7 MB (3664015 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ba3174b09f4bcb822cb76654c9768ab6ee81edc3a994938801cfb2615530ccc1`  
		Last Modified: Tue, 08 Dec 2026 01:04:33 GMT  
		Size: 946.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c12b3c16f004a49ac31e9376878dc810b57b6be9ad263dd33bab8b1159fbac85`  
		Last Modified: Tue, 08 Dec 2026 01:04:33 GMT  
		Size: 215.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8c9bbfdb57d89e9e01324c0af77f756162f429c8c136418bc73165d5b81d9b28`  
		Last Modified: Tue, 08 Dec 2026 01:46:50 GMT  
		Size: 13.9 MB (13934075 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4305df7f89d5b084187b5f0fc1b90fa22446b64d560adcbe715aadb58cc107de`  
		Last Modified: Tue, 08 Dec 2026 01:46:47 GMT  
		Size: 489.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2dd9bff434ac0fdf8449cdb2e5488a701aa9096bc3774be6059e1bc697cc5e6d`  
		Last Modified: Tue, 08 Dec 2026 01:46:50 GMT  
		Size: 20.4 MB (20372177 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:62f3c20ad487a1072ba79e5adadfaaa4be3f97881cb4117bb506815741c4c2b8`  
		Last Modified: Tue, 08 Dec 2026 01:46:47 GMT  
		Size: 2.4 KB (2448 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7a3860f070eceddb4b8a734cc8227b19adbf36ea554fb8ce7870dc76e0365d98`  
		Last Modified: Tue, 08 Dec 2026 01:46:51 GMT  
		Size: 22.2 KB (22169 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:907a15b6d1864e70ffdbf458631c39e40d0ea4aab46567d156eeabe78b8d4fc1`  
		Last Modified: Tue, 08 Dec 2026 01:46:50 GMT  
		Size: 22.2 KB (22191 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:356b755d722293f29f30d5748bfad6f12d25ff27ec5bb47e49ef231d182e4027`  
		Last Modified: Tue, 08 Dec 2026 02:57:06 GMT  
		Size: 307.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:11e7aa78b27d00fcc2e5bb4fe22f3da8e11702182076e5845fa4422bc12ae964`  
		Last Modified: Tue, 08 Dec 2026 02:57:06 GMT  
		Size: 1.1 KB (1052 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8a46e9572962958faeeba0a5a9e4dbbfbbb276a6d51019a39488d34073f7cd72`  
		Last Modified: Tue, 08 Dec 2026 02:57:06 GMT  
		Size: 1.5 MB (1535194 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bbf918e7a07fafffee2cdcf484c2ad7ae33234719609a766192cdd24234066d4`  
		Last Modified: Tue, 08 Dec 2026 02:57:06 GMT  
		Size: 1.8 KB (1770 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5e43a2e1a02a6247e20f91f36ed673153e11d484de2b0218e5d04583766d2903`  
		Last Modified: Tue, 08 Dec 2026 02:57:07 GMT  
		Size: 598.2 KB (598155 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2e45bed96a084db71718876132bc7a6dd7d92fe3d5073258ee69548f8d96a072`  
		Last Modified: Tue, 08 Dec 2026 02:57:07 GMT  
		Size: 492.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `adminer:5-standalone` - unknown; unknown

```console
$ docker pull adminer@sha256:3c87defbfd7bf4fd6c7d0c0be4b8969402292585a74ed1247d3b88d519e91d20
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **35.3 KB (35252 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9368640bcd1fbd2d1429a3efac9fa678b0c20551cc15988556f3353b98b371a7`

```dockerfile
```

-	Layers:
	-	`sha256:9d8b5666e6cbbae01ea2ebab38f616e2a37a26d2c70919be5a96fefe7020cf8e`  
		Last Modified: Tue, 08 Dec 2026 02:57:06 GMT  
		Size: 35.3 KB (35252 bytes)  
		MIME: application/vnd.in-toto+json
