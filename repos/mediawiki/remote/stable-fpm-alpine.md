## `mediawiki:stable-fpm-alpine`

```console
$ docker pull mediawiki@sha256:a5a3f3c044ab95a8a73e98c6f8a6b35b3940b2c5ae546812c3e147ef0f7f1bad
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 12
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

### `mediawiki:stable-fpm-alpine` - linux; amd64

```console
$ docker pull mediawiki@sha256:58452ffddadc0f1e94b5244dfb83858105dcd4a5cb393d4a22adfa8e5e128499
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **174.4 MB (174356458 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1fdfa4fb75478c41f317b1fdd487e687a8eaaea73dac22c2540f9828b8775fea`
-	Entrypoint: `["docker-php-entrypoint"]`
-	Default Command: `["php-fpm"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:48 GMT
ADD alpine-minirootfs-3.25.1-x86_64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:48 GMT
CMD ["/bin/sh"]
# Thu, 17 Dec 2026 14:43:34 GMT
ENV PHPIZE_DEPS=autoconf 		dpkg-dev dpkg 		file 		g++ 		gcc 		libc-dev 		make 		pkgconf 		re2c
# Thu, 17 Dec 2026 14:43:34 GMT
RUN apk add --no-cache 		ca-certificates 		curl 		openssl 		tar 		xz # buildkit
# Thu, 17 Dec 2026 14:43:34 GMT
RUN set -eux; 	adduser -u 82 -D -S -G www-data www-data # buildkit
# Thu, 17 Dec 2026 14:43:34 GMT
ENV PHP_INI_DIR=/usr/local/etc/php
# Thu, 17 Dec 2026 14:43:34 GMT
RUN set -eux; 	mkdir -p "$PHP_INI_DIR/conf.d"; 	[ ! -d /var/www/html ]; 	mkdir -p /var/www/html; 	chown www-data:www-data /var/www/html; 	chmod 1777 /var/www/html # buildkit
# Thu, 17 Dec 2026 14:43:34 GMT
ENV PHP_CFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Thu, 17 Dec 2026 14:43:34 GMT
ENV PHP_CPPFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Thu, 17 Dec 2026 14:43:34 GMT
ENV PHP_LDFLAGS=-Wl,-O1 -pie
# Thu, 17 Dec 2026 14:43:34 GMT
ENV GPG_KEYS=1198C0117593497A5EC5C199286AF1F9897469DC C28D937575603EB4ABB725861C0779DC5C0A9DE4 AFD8691FDAEDF03BDF6E460563F15A9B715376CA
# Thu, 17 Dec 2026 14:43:34 GMT
ENV PHP_VERSION=8.3.38
# Thu, 17 Dec 2026 14:43:34 GMT
ENV PHP_URL=https://www.php.net/distributions/php-8.3.38.tar.xz PHP_ASC_URL=https://www.php.net/distributions/php-8.3.38.tar.xz.asc
# Thu, 17 Dec 2026 14:43:34 GMT
ENV PHP_SHA256=c66ae4a604629c44af9a702a60961053cbc989c3b1796c5d8f525a5a8f0ea415
# Thu, 17 Dec 2026 14:57:01 GMT
RUN set -eux; 		apk add --no-cache --virtual .fetch-deps gnupg; 		mkdir -p /usr/src; 	cd /usr/src; 		curl -fsSL -o php.tar.xz "$PHP_URL"; 		if [ -n "$PHP_SHA256" ]; then 		echo "$PHP_SHA256 *php.tar.xz" | sha256sum -c -; 	fi; 		curl -fsSL -o php.tar.xz.asc "$PHP_ASC_URL"; 	export GNUPGHOME="$(mktemp -d)"; 	for key in $GPG_KEYS; do 		gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	done; 	gpg --batch --verify php.tar.xz.asc php.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		apk del --no-network .fetch-deps # buildkit
# Thu, 17 Dec 2026 14:57:01 GMT
COPY docker-php-source /usr/local/bin/ # buildkit
# Thu, 17 Dec 2026 14:59:31 GMT
RUN set -eux; 	apk add --no-cache --virtual .build-deps 		$PHPIZE_DEPS 		argon2-dev 		coreutils 		curl-dev 		gnu-libiconv-dev 		libsodium-dev 		libxml2-dev 		linux-headers 		oniguruma-dev 		openssl-dev 		readline-dev 		sqlite-dev 	; 		rm -vf /usr/include/iconv.h; 		export 		CFLAGS="$PHP_CFLAGS" 		CPPFLAGS="$PHP_CPPFLAGS" 		LDFLAGS="$PHP_LDFLAGS" 		PHP_BUILD_PROVIDER='https://github.com/docker-library/php' 		PHP_UNAME='Linux - Docker' 	; 	docker-php-source extract; 	cd /usr/src/php; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		'i686-linux-'*) 			export 				CFLAGS="$CFLAGS -msse2 -mfpmath=sse" 				CPPFLAGS="$CPPFLAGS -msse2 -mfpmath=sse" 			; 			;; 	esac; 	test "$PHP_INI_DIR" != "${PHP_INI_DIR%/php}"; 	./configure 		--build="$gnuArch" 		--sysconfdir="${PHP_INI_DIR%/php}" 		--with-config-file-path="$PHP_INI_DIR" 		--with-config-file-scan-dir="$PHP_INI_DIR/conf.d" 				--enable-option-checking=fatal 				--with-mhash 				--with-pic 				--enable-mbstring 		--enable-mysqlnd 		--with-password-argon2 		--with-sodium=shared 		--with-pdo-sqlite=/usr 		--with-sqlite3=/usr 				--with-curl 		--with-iconv=/usr 		--with-openssl 		--with-readline 		--with-zlib 				--disable-phpdbg 				--with-pear 						--disable-cgi 				--enable-fpm 		--with-fpm-user=www-data 		--with-fpm-group=www-data 	; 	make -j "$(nproc)"; 	find -type f -name '*.a' -delete; 	make install; 	find 		/usr/local 		-type f 		-perm '/0111' 		-exec sh -euxc ' 			strip --strip-all "$@" || : 		' -- '{}' + 	; 	make clean; 		cp -v php.ini-* "$PHP_INI_DIR/"; 		cd /; 	docker-php-source delete; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-cache $runDeps; 		apk del --no-network .build-deps; 		pecl update-channels; 	rm -rf /tmp/pear ~/.pearrc; 		php --version # buildkit
# Thu, 17 Dec 2026 14:59:31 GMT
COPY docker-php-ext-* docker-php-entrypoint /usr/local/bin/ # buildkit
# Thu, 17 Dec 2026 14:59:32 GMT
RUN docker-php-ext-enable opcache # buildkit
# Thu, 17 Dec 2026 14:59:32 GMT
RUN docker-php-ext-enable sodium # buildkit
# Thu, 17 Dec 2026 14:59:32 GMT
ENTRYPOINT ["docker-php-entrypoint"]
# Thu, 17 Dec 2026 14:59:32 GMT
WORKDIR /var/www/html
# Thu, 17 Dec 2026 14:59:32 GMT
RUN set -eux; 	cd "${PHP_INI_DIR%/php}"; 		cp -v php-fpm.conf.default php-fpm.conf; 	cp -v php-fpm.d/www.conf.default php-fpm.d/www.conf; 		grep -E '^listen = 127.0.0.1:9000' php-fpm.d/www.conf; 	sed -ri 's/^(listen = 127.0.0.1:9000)/;\1/' php-fpm.d/www.conf; 	grep -E '^;listen = 127.0.0.1:9000' php-fpm.d/www.conf; 		{ 		echo '[global]'; 		echo 'error_log = /proc/self/fd/2'; 		echo; echo '; https://github.com/docker-library/php/pull/725#issuecomment-443540114'; echo 'log_limit = 8192'; 		echo; 		echo '[www]'; 		echo '; php-fpm closes STDOUT on startup, so sending logs to /proc/self/fd/1 does not work.'; 		echo '; https://bugs.php.net/bug.php?id=73886'; 		echo 'access.log = /proc/self/fd/2'; 		echo; 		echo 'clear_env = no'; 		echo; 		echo '; Ensure worker stdout and stderr are sent to the main error log.'; 		echo 'catch_workers_output = yes'; 		echo 'decorate_workers_output = no'; 		echo; 		echo '; default listen address for easy override in later php-fpm.d/*.conf files'; 		echo 'listen = 9000'; 	} | tee php-fpm.d/docker.conf; 	{ 		echo '[global]'; 		echo 'daemonize = no'; 		echo; 		echo '; the [www] ini section below is for backwards compatibility and will be removed in 8.6+'; 		echo '[www]'; 	} | tee php-fpm.d/zz-docker.conf; 	mkdir -p "$PHP_INI_DIR/conf.d"; 	{ 		echo '; https://github.com/docker-library/php/issues/878#issuecomment-938595965'; 		echo 'fastcgi.logging = Off'; 	} > "$PHP_INI_DIR/conf.d/docker-fpm.ini" # buildkit
# Thu, 17 Dec 2026 14:59:32 GMT
STOPSIGNAL SIGQUIT
# Thu, 17 Dec 2026 14:59:32 GMT
EXPOSE map[9000/tcp:{}]
# Thu, 17 Dec 2026 14:59:32 GMT
CMD ["php-fpm"]
# Sat, 26 Dec 2026 22:50:50 GMT
RUN set -eux; 		apk add --no-cache 		git 		imagemagick 		python3 	; # buildkit
# Sat, 26 Dec 2026 22:51:59 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		$PHPIZE_DEPS 		icu-dev 		lua5.1-dev 		oniguruma-dev 		unzip 	; 		docker-php-ext-install -j "$(nproc)" 		calendar 		intl 		mbstring 		mysqli 		opcache 	; 		curl -fsSL https://github.com/php/pie/releases/download/1.6.1/pie.phar -o /tmp/pie.phar; 	echo 'e99400532e25cd3b65cb7b6688df93c9296a689f01bb0a4471869a3cbbac83ba /tmp/pie.phar' | sha256sum -c -;                 php /tmp/pie.phar install --no-cache                 apcu/apcu:5.2.0                 wikimedia/luasandbox:4.1.4;         rm -f /tmp/pie.phar; 	docker-php-ext-enable 		apcu 		luasandbox 	; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local/lib/php/extensions 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .mediawiki-phpext-rundeps $runDeps; 	apk del --no-network .build-deps # buildkit
# Sat, 26 Dec 2026 22:51:59 GMT
RUN { 		echo 'opcache.memory_consumption=128'; 		echo 'opcache.interned_strings_buffer=8'; 		echo 'opcache.max_accelerated_files=4000'; 		echo 'opcache.revalidate_freq=60'; 		echo 'opcache.fast_shutdown=1'; 	} > /usr/local/etc/php/conf.d/opcache-recommended.ini # buildkit
# Sat, 26 Dec 2026 22:51:59 GMT
RUN set -eux; 	mkdir -p /var/www/data; 	chown -R www-data:www-data /var/www/data # buildkit
# Sat, 26 Dec 2026 22:52:16 GMT
ENV MEDIAWIKI_MAJOR_VERSION=1.47
# Sat, 26 Dec 2026 22:52:16 GMT
ENV MEDIAWIKI_VERSION=1.47.2
# Sat, 26 Dec 2026 22:52:16 GMT
RUN set -eux; 	apk add --no-cache --virtual .fetch-deps 		bzip2 		gnupg 	; 		curl -fSL "https://releases.wikimedia.org/mediawiki/${MEDIAWIKI_MAJOR_VERSION}/mediawiki-${MEDIAWIKI_VERSION}.tar.gz" -o mediawiki.tar.gz; 	curl -fSL "https://releases.wikimedia.org/mediawiki/${MEDIAWIKI_MAJOR_VERSION}/mediawiki-${MEDIAWIKI_VERSION}.tar.gz.sig" -o mediawiki.tar.gz.sig; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 		D7D6767D135A514BEB86E9BA75682B08E8A3FEC4 		441276E9CCD15F44F6D97D18C119E1A64D70938E 		F7F780D82EBFB8A56556E7EE82403E59F9F8CD79 		1D98867E82982C8FE0ABC25F9B69B3109D3BB7B0 		E059C034E7A430583C252F4AA8F734246D73B586 		28F0A2111D0356C957F216D37633A61EAF85FFF4 		7759DE19A22260232F251342FC4D45E75D14112B 		F64EBF5F20996AB514F198A873F146FECF9D333C 		8BDE2BFEFA6A7C45C3DE3938752BB44798547827 	; 	gpg --batch --verify mediawiki.tar.gz.sig mediawiki.tar.gz; 	tar -x --strip-components=1 -f mediawiki.tar.gz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" mediawiki.tar.gz.sig mediawiki.tar.gz; 	chown -R www-data:www-data extensions skins cache images; 		apk del --no-network .fetch-deps # buildkit
# Sat, 26 Dec 2026 22:52:16 GMT
CMD ["php-fpm"]
```

-	Layers:
	-	`sha256:da0a1c98e295b19bf90c5840431e659b00b7b814a34fb0f154b38040131cf2a1`  
		Last Modified: Wed, 16 Dec 2026 01:13:55 GMT  
		Size: 3.9 MB (3873817 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:deadcad7b0141e4a111f77759b6f1b0ac724755f16a82341d8deed195a6e7116`  
		Last Modified: Thu, 17 Dec 2026 14:47:28 GMT  
		Size: 3.5 MB (3477625 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:46ba2f5690d4557c7e86f9d66a076a27da3764c5539d72f3806514f680fdc90e`  
		Last Modified: Thu, 17 Dec 2026 14:47:27 GMT  
		Size: 944.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e850983ea7ad103c1dafe3cc86c713f1dceee1e8c64ec83f0c70826594664967`  
		Last Modified: Thu, 17 Dec 2026 14:47:28 GMT  
		Size: 217.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:56110e3b8b2c639d311c9bb74f85ffd3756b63e10bd96336f158613c1b74a80f`  
		Last Modified: Thu, 17 Dec 2026 14:59:39 GMT  
		Size: 12.7 MB (12724811 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e2d3be41a0cb7b64468ba3743aad656589d9a7baa61b9948aef3013535f18a0b`  
		Last Modified: Thu, 17 Dec 2026 14:59:39 GMT  
		Size: 490.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0884d00cd886c5c72d4e8f2237a6b07188fa61a900d8b13c3e076228795bc353`  
		Last Modified: Thu, 17 Dec 2026 14:59:39 GMT  
		Size: 13.5 MB (13483536 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:35f32175a9510892bc260eb00a5e71f0a5ab395662fc54da9f9c745b194642f0`  
		Last Modified: Thu, 17 Dec 2026 14:59:39 GMT  
		Size: 2.4 KB (2448 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d32cd60e9c7f3687415c7f12a592188eacbd722105307799514c85c744d374dd`  
		Last Modified: Thu, 17 Dec 2026 14:59:40 GMT  
		Size: 22.4 KB (22380 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ac160a39bdebdcfc9002af50b718f9ab41ecf293740f663d80b6f1408430fe41`  
		Last Modified: Thu, 17 Dec 2026 14:59:40 GMT  
		Size: 22.4 KB (22394 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2c14d97556558752428f5f08452ce5cfa3a4d6145b9abca4ace95d07639fcbf1`  
		Last Modified: Thu, 17 Dec 2026 14:59:40 GMT  
		Size: 9.2 KB (9249 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:abae6bf8b14873fe7aa8aef21c9a30572f1e9b0378e3eb9d9db4ce7db42304a4`  
		Last Modified: Sat, 26 Dec 2026 22:52:35 GMT  
		Size: 28.5 MB (28504717 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9ce3ada85f56528464958900f049a23c3cc430b2b13e95dd31b489ef53b4d84f`  
		Last Modified: Sat, 26 Dec 2026 22:52:35 GMT  
		Size: 5.1 MB (5079182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b7ea665575d558ea81dcd989db0b6e7f25a3b3fffce4e60c495913866cd8284f`  
		Last Modified: Sat, 26 Dec 2026 22:52:34 GMT  
		Size: 323.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:42076da7405b01a2a10231c7297e03f389248c6ee88c7fe7f2edd9a1c9c4ed3e`  
		Last Modified: Sat, 26 Dec 2026 22:52:34 GMT  
		Size: 140.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4812fa72eb64d872babeb61cacf4943738775ecee3ab65447073487ccbf94e43`  
		Last Modified: Sat, 26 Dec 2026 22:52:38 GMT  
		Size: 107.2 MB (107154153 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mediawiki:stable-fpm-alpine` - unknown; unknown

```console
$ docker pull mediawiki@sha256:d68de489b68cd85ec0c63f585a139cfdc836e66190ab61b7a17da0bb9ab40a2b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **35.5 KB (35492 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b05e1e29d4ea488340e1431b6a94ea9c205b848d25d50ef44b7e83b509eaeeb1`

```dockerfile
```

-	Layers:
	-	`sha256:a0e6ff9c1ec1483ea2acc2cc88f63bc74ff7b985cb6f93473a32996ee96bda93`  
		Last Modified: Sat, 26 Dec 2026 22:52:34 GMT  
		Size: 35.5 KB (35492 bytes)  
		MIME: application/vnd.in-toto+json

### `mediawiki:stable-fpm-alpine` - linux; arm variant v6

```console
$ docker pull mediawiki@sha256:c3ee5d3510543868d9687532c45d7e0897cda5b45eccea07cbaef20514e8d6c6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **171.4 MB (171378925 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:793337a9ffe05f7e37f9a964121944f570581b7c9e566c803630b73863c0da1e`
-	Entrypoint: `["docker-php-entrypoint"]`
-	Default Command: `["php-fpm"]`

```dockerfile
# Wed, 16 Dec 2026 01:15:08 GMT
ADD alpine-minirootfs-3.25.1-armhf.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:15:08 GMT
CMD ["/bin/sh"]
# Thu, 17 Dec 2026 14:40:27 GMT
ENV PHPIZE_DEPS=autoconf 		dpkg-dev dpkg 		file 		g++ 		gcc 		libc-dev 		make 		pkgconf 		re2c
# Thu, 17 Dec 2026 14:40:27 GMT
RUN apk add --no-cache 		ca-certificates 		curl 		openssl 		tar 		xz # buildkit
# Thu, 17 Dec 2026 14:40:27 GMT
RUN set -eux; 	adduser -u 82 -D -S -G www-data www-data # buildkit
# Thu, 17 Dec 2026 14:40:27 GMT
ENV PHP_INI_DIR=/usr/local/etc/php
# Thu, 17 Dec 2026 14:40:27 GMT
RUN set -eux; 	mkdir -p "$PHP_INI_DIR/conf.d"; 	[ ! -d /var/www/html ]; 	mkdir -p /var/www/html; 	chown www-data:www-data /var/www/html; 	chmod 1777 /var/www/html # buildkit
# Thu, 17 Dec 2026 14:40:27 GMT
ENV PHP_CFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Thu, 17 Dec 2026 14:40:27 GMT
ENV PHP_CPPFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Thu, 17 Dec 2026 14:40:27 GMT
ENV PHP_LDFLAGS=-Wl,-O1 -pie
# Thu, 17 Dec 2026 14:40:27 GMT
ENV GPG_KEYS=1198C0117593497A5EC5C199286AF1F9897469DC C28D937575603EB4ABB725861C0779DC5C0A9DE4 AFD8691FDAEDF03BDF6E460563F15A9B715376CA
# Thu, 17 Dec 2026 14:40:27 GMT
ENV PHP_VERSION=8.3.38
# Thu, 17 Dec 2026 14:40:27 GMT
ENV PHP_URL=https://www.php.net/distributions/php-8.3.38.tar.xz PHP_ASC_URL=https://www.php.net/distributions/php-8.3.38.tar.xz.asc
# Thu, 17 Dec 2026 14:40:27 GMT
ENV PHP_SHA256=c66ae4a604629c44af9a702a60961053cbc989c3b1796c5d8f525a5a8f0ea415
# Thu, 17 Dec 2026 15:00:51 GMT
RUN set -eux; 		apk add --no-cache --virtual .fetch-deps gnupg; 		mkdir -p /usr/src; 	cd /usr/src; 		curl -fsSL -o php.tar.xz "$PHP_URL"; 		if [ -n "$PHP_SHA256" ]; then 		echo "$PHP_SHA256 *php.tar.xz" | sha256sum -c -; 	fi; 		curl -fsSL -o php.tar.xz.asc "$PHP_ASC_URL"; 	export GNUPGHOME="$(mktemp -d)"; 	for key in $GPG_KEYS; do 		gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	done; 	gpg --batch --verify php.tar.xz.asc php.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		apk del --no-network .fetch-deps # buildkit
# Thu, 17 Dec 2026 15:00:51 GMT
COPY docker-php-source /usr/local/bin/ # buildkit
# Thu, 17 Dec 2026 15:03:39 GMT
RUN set -eux; 	apk add --no-cache --virtual .build-deps 		$PHPIZE_DEPS 		argon2-dev 		coreutils 		curl-dev 		gnu-libiconv-dev 		libsodium-dev 		libxml2-dev 		linux-headers 		oniguruma-dev 		openssl-dev 		readline-dev 		sqlite-dev 	; 		rm -vf /usr/include/iconv.h; 		export 		CFLAGS="$PHP_CFLAGS" 		CPPFLAGS="$PHP_CPPFLAGS" 		LDFLAGS="$PHP_LDFLAGS" 		PHP_BUILD_PROVIDER='https://github.com/docker-library/php' 		PHP_UNAME='Linux - Docker' 	; 	docker-php-source extract; 	cd /usr/src/php; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		'i686-linux-'*) 			export 				CFLAGS="$CFLAGS -msse2 -mfpmath=sse" 				CPPFLAGS="$CPPFLAGS -msse2 -mfpmath=sse" 			; 			;; 	esac; 	test "$PHP_INI_DIR" != "${PHP_INI_DIR%/php}"; 	./configure 		--build="$gnuArch" 		--sysconfdir="${PHP_INI_DIR%/php}" 		--with-config-file-path="$PHP_INI_DIR" 		--with-config-file-scan-dir="$PHP_INI_DIR/conf.d" 				--enable-option-checking=fatal 				--with-mhash 				--with-pic 				--enable-mbstring 		--enable-mysqlnd 		--with-password-argon2 		--with-sodium=shared 		--with-pdo-sqlite=/usr 		--with-sqlite3=/usr 				--with-curl 		--with-iconv=/usr 		--with-openssl 		--with-readline 		--with-zlib 				--disable-phpdbg 				--with-pear 						--disable-cgi 				--enable-fpm 		--with-fpm-user=www-data 		--with-fpm-group=www-data 	; 	make -j "$(nproc)"; 	find -type f -name '*.a' -delete; 	make install; 	find 		/usr/local 		-type f 		-perm '/0111' 		-exec sh -euxc ' 			strip --strip-all "$@" || : 		' -- '{}' + 	; 	make clean; 		cp -v php.ini-* "$PHP_INI_DIR/"; 		cd /; 	docker-php-source delete; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-cache $runDeps; 		apk del --no-network .build-deps; 		pecl update-channels; 	rm -rf /tmp/pear ~/.pearrc; 		php --version # buildkit
# Thu, 17 Dec 2026 15:03:39 GMT
COPY docker-php-ext-* docker-php-entrypoint /usr/local/bin/ # buildkit
# Thu, 17 Dec 2026 15:03:39 GMT
RUN docker-php-ext-enable opcache # buildkit
# Thu, 17 Dec 2026 15:03:40 GMT
RUN docker-php-ext-enable sodium # buildkit
# Thu, 17 Dec 2026 15:03:40 GMT
ENTRYPOINT ["docker-php-entrypoint"]
# Thu, 17 Dec 2026 15:03:40 GMT
WORKDIR /var/www/html
# Thu, 17 Dec 2026 15:03:40 GMT
RUN set -eux; 	cd "${PHP_INI_DIR%/php}"; 		cp -v php-fpm.conf.default php-fpm.conf; 	cp -v php-fpm.d/www.conf.default php-fpm.d/www.conf; 		grep -E '^listen = 127.0.0.1:9000' php-fpm.d/www.conf; 	sed -ri 's/^(listen = 127.0.0.1:9000)/;\1/' php-fpm.d/www.conf; 	grep -E '^;listen = 127.0.0.1:9000' php-fpm.d/www.conf; 		{ 		echo '[global]'; 		echo 'error_log = /proc/self/fd/2'; 		echo; echo '; https://github.com/docker-library/php/pull/725#issuecomment-443540114'; echo 'log_limit = 8192'; 		echo; 		echo '[www]'; 		echo '; php-fpm closes STDOUT on startup, so sending logs to /proc/self/fd/1 does not work.'; 		echo '; https://bugs.php.net/bug.php?id=73886'; 		echo 'access.log = /proc/self/fd/2'; 		echo; 		echo 'clear_env = no'; 		echo; 		echo '; Ensure worker stdout and stderr are sent to the main error log.'; 		echo 'catch_workers_output = yes'; 		echo 'decorate_workers_output = no'; 		echo; 		echo '; default listen address for easy override in later php-fpm.d/*.conf files'; 		echo 'listen = 9000'; 	} | tee php-fpm.d/docker.conf; 	{ 		echo '[global]'; 		echo 'daemonize = no'; 		echo; 		echo '; the [www] ini section below is for backwards compatibility and will be removed in 8.6+'; 		echo '[www]'; 	} | tee php-fpm.d/zz-docker.conf; 	mkdir -p "$PHP_INI_DIR/conf.d"; 	{ 		echo '; https://github.com/docker-library/php/issues/878#issuecomment-938595965'; 		echo 'fastcgi.logging = Off'; 	} > "$PHP_INI_DIR/conf.d/docker-fpm.ini" # buildkit
# Thu, 17 Dec 2026 15:03:40 GMT
STOPSIGNAL SIGQUIT
# Thu, 17 Dec 2026 15:03:40 GMT
EXPOSE map[9000/tcp:{}]
# Thu, 17 Dec 2026 15:03:40 GMT
CMD ["php-fpm"]
# Sat, 26 Dec 2026 22:58:44 GMT
RUN set -eux; 		apk add --no-cache 		git 		imagemagick 		python3 	; # buildkit
# Sat, 26 Dec 2026 22:59:49 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		$PHPIZE_DEPS 		icu-dev 		lua5.1-dev 		oniguruma-dev 		unzip 	; 		docker-php-ext-install -j "$(nproc)" 		calendar 		intl 		mbstring 		mysqli 		opcache 	; 		curl -fsSL https://github.com/php/pie/releases/download/1.6.1/pie.phar -o /tmp/pie.phar; 	echo 'e99400532e25cd3b65cb7b6688df93c9296a689f01bb0a4471869a3cbbac83ba /tmp/pie.phar' | sha256sum -c -;                 php /tmp/pie.phar install --no-cache                 apcu/apcu:5.2.0                 wikimedia/luasandbox:4.1.4;         rm -f /tmp/pie.phar; 	docker-php-ext-enable 		apcu 		luasandbox 	; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local/lib/php/extensions 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .mediawiki-phpext-rundeps $runDeps; 	apk del --no-network .build-deps # buildkit
# Sat, 26 Dec 2026 22:59:49 GMT
RUN { 		echo 'opcache.memory_consumption=128'; 		echo 'opcache.interned_strings_buffer=8'; 		echo 'opcache.max_accelerated_files=4000'; 		echo 'opcache.revalidate_freq=60'; 		echo 'opcache.fast_shutdown=1'; 	} > /usr/local/etc/php/conf.d/opcache-recommended.ini # buildkit
# Sat, 26 Dec 2026 22:59:49 GMT
RUN set -eux; 	mkdir -p /var/www/data; 	chown -R www-data:www-data /var/www/data # buildkit
# Sat, 26 Dec 2026 23:00:08 GMT
ENV MEDIAWIKI_MAJOR_VERSION=1.47
# Sat, 26 Dec 2026 23:00:08 GMT
ENV MEDIAWIKI_VERSION=1.47.2
# Sat, 26 Dec 2026 23:00:08 GMT
RUN set -eux; 	apk add --no-cache --virtual .fetch-deps 		bzip2 		gnupg 	; 		curl -fSL "https://releases.wikimedia.org/mediawiki/${MEDIAWIKI_MAJOR_VERSION}/mediawiki-${MEDIAWIKI_VERSION}.tar.gz" -o mediawiki.tar.gz; 	curl -fSL "https://releases.wikimedia.org/mediawiki/${MEDIAWIKI_MAJOR_VERSION}/mediawiki-${MEDIAWIKI_VERSION}.tar.gz.sig" -o mediawiki.tar.gz.sig; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 		D7D6767D135A514BEB86E9BA75682B08E8A3FEC4 		441276E9CCD15F44F6D97D18C119E1A64D70938E 		F7F780D82EBFB8A56556E7EE82403E59F9F8CD79 		1D98867E82982C8FE0ABC25F9B69B3109D3BB7B0 		E059C034E7A430583C252F4AA8F734246D73B586 		28F0A2111D0356C957F216D37633A61EAF85FFF4 		7759DE19A22260232F251342FC4D45E75D14112B 		F64EBF5F20996AB514F198A873F146FECF9D333C 		8BDE2BFEFA6A7C45C3DE3938752BB44798547827 	; 	gpg --batch --verify mediawiki.tar.gz.sig mediawiki.tar.gz; 	tar -x --strip-components=1 -f mediawiki.tar.gz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" mediawiki.tar.gz.sig mediawiki.tar.gz; 	chown -R www-data:www-data extensions skins cache images; 		apk del --no-network .fetch-deps # buildkit
# Sat, 26 Dec 2026 23:00:08 GMT
CMD ["php-fpm"]
```

-	Layers:
	-	`sha256:c01322409eab2e036e8646c236c2b9a2f9ab5dd6882d3c5a42b5ba01899ce7f0`  
		Last Modified: Wed, 16 Dec 2026 01:15:12 GMT  
		Size: 3.6 MB (3579435 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:18f50f891adb538324897a6f722fc307b5837135c035570be0c256b63c3d83d5`  
		Last Modified: Thu, 17 Dec 2026 15:03:46 GMT  
		Size: 3.4 MB (3440261 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e2298daf88a3b827eb37f2d03e58480b4be9abc59991f819219b6641ea8cbd47`  
		Last Modified: Thu, 17 Dec 2026 15:03:46 GMT  
		Size: 947.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7775380d8cfbbc6daa89ad8fa70550dfed6e42ff0b35f5c72e0047c5bde2f542`  
		Last Modified: Thu, 17 Dec 2026 15:03:45 GMT  
		Size: 217.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b441257fb14d10c9e654f27b7b5c791f0b200bbd482df760d6d8b6dec1ab97e8`  
		Last Modified: Thu, 17 Dec 2026 15:03:46 GMT  
		Size: 12.7 MB (12724821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eba570cc460bc5f91e90eca3ca90a788c0e2416f061808e820ff5fa1e90eea24`  
		Last Modified: Thu, 17 Dec 2026 15:03:47 GMT  
		Size: 490.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1c71af497168b4f9f0c0ac20915f85d5e0017053dd67301c63ab871a5a9478de`  
		Last Modified: Thu, 17 Dec 2026 15:03:47 GMT  
		Size: 12.2 MB (12216905 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b48db8ff5ac174f0fd2b14de2d7be91e1f43978aada2a6534ab5d798cd0e78ed`  
		Last Modified: Thu, 17 Dec 2026 15:03:47 GMT  
		Size: 2.4 KB (2449 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5c2a324543cc92096b68c903c0d5e86e624af32ebce41ecc6a1842533b5ad8ce`  
		Last Modified: Thu, 17 Dec 2026 15:03:47 GMT  
		Size: 22.2 KB (22157 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:82e1e62a9aa05d4b2cf42b19f940885ce8e1fd3340edf7373bd6bca274f464de`  
		Last Modified: Thu, 17 Dec 2026 15:03:48 GMT  
		Size: 22.2 KB (22177 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3f0413e33371ba253fe1a8a451fc59faf95c4ba16ef65649a7a17ca295f2f543`  
		Last Modified: Thu, 17 Dec 2026 15:03:48 GMT  
		Size: 9.3 KB (9251 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d16b622b17e66f106bc5e4e238a394905fea2bef14b7fcb7afc15ba26a65ebc0`  
		Last Modified: Sat, 26 Dec 2026 23:00:29 GMT  
		Size: 27.6 MB (27643043 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:923f07fb530cd83d4feb3a6da4790591c8360809df4643c7a936f82cb0a15c6c`  
		Last Modified: Sat, 26 Dec 2026 23:00:27 GMT  
		Size: 4.6 MB (4561615 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dd7f053fd1a217314027be9de29a7c13b30fb18b785a9734a07ce4b838913e48`  
		Last Modified: Sat, 26 Dec 2026 23:00:27 GMT  
		Size: 324.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7c93450549a26994125bef4b581e2f41fe9102482950d9f682de9d781130d53d`  
		Last Modified: Sat, 26 Dec 2026 23:00:27 GMT  
		Size: 140.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aacaef3af7e390f50a7646ab2b82872b082c9a038b54ed2ec7d90a66505da21c`  
		Last Modified: Sat, 26 Dec 2026 23:01:23 GMT  
		Size: 107.2 MB (107154661 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mediawiki:stable-fpm-alpine` - unknown; unknown

```console
$ docker pull mediawiki@sha256:5f884f6c01fd0a47c98314d08602451d4eb03bc3435d1e7edc36b35544983769
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **35.6 KB (35624 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b959d1357e406b44bddb023236074c865c5d3287a9e5032b9e5edb05fb131d14`

```dockerfile
```

-	Layers:
	-	`sha256:7d43a1eaa2f30aee6ba709f213f7612d1f4c97fb3cef5d853d8da27d362d1160`  
		Last Modified: Sat, 26 Dec 2026 23:00:27 GMT  
		Size: 35.6 KB (35624 bytes)  
		MIME: application/vnd.in-toto+json

### `mediawiki:stable-fpm-alpine` - linux; arm variant v7

```console
$ docker pull mediawiki@sha256:9bf2b3610d1c21982db5f8c95fde69fce0c225c38e04e02aa1cd1baf7258760f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **168.8 MB (168812370 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:50ae841e46f5fa1080b614a39180145a55dfbcaf786a509a632441222fbdd913`
-	Entrypoint: `["docker-php-entrypoint"]`
-	Default Command: `["php-fpm"]`

```dockerfile
# Wed, 16 Dec 2026 01:25:59 GMT
ADD alpine-minirootfs-3.25.1-armv7.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:25:59 GMT
CMD ["/bin/sh"]
# Thu, 17 Dec 2026 14:50:21 GMT
ENV PHPIZE_DEPS=autoconf 		dpkg-dev dpkg 		file 		g++ 		gcc 		libc-dev 		make 		pkgconf 		re2c
# Thu, 17 Dec 2026 14:50:21 GMT
RUN apk add --no-cache 		ca-certificates 		curl 		openssl 		tar 		xz # buildkit
# Thu, 17 Dec 2026 14:50:21 GMT
RUN set -eux; 	adduser -u 82 -D -S -G www-data www-data # buildkit
# Thu, 17 Dec 2026 14:50:21 GMT
ENV PHP_INI_DIR=/usr/local/etc/php
# Thu, 17 Dec 2026 14:50:21 GMT
RUN set -eux; 	mkdir -p "$PHP_INI_DIR/conf.d"; 	[ ! -d /var/www/html ]; 	mkdir -p /var/www/html; 	chown www-data:www-data /var/www/html; 	chmod 1777 /var/www/html # buildkit
# Thu, 17 Dec 2026 14:50:21 GMT
ENV PHP_CFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Thu, 17 Dec 2026 14:50:21 GMT
ENV PHP_CPPFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Thu, 17 Dec 2026 14:50:21 GMT
ENV PHP_LDFLAGS=-Wl,-O1 -pie
# Thu, 17 Dec 2026 14:50:21 GMT
ENV GPG_KEYS=1198C0117593497A5EC5C199286AF1F9897469DC C28D937575603EB4ABB725861C0779DC5C0A9DE4 AFD8691FDAEDF03BDF6E460563F15A9B715376CA
# Thu, 17 Dec 2026 14:50:21 GMT
ENV PHP_VERSION=8.3.38
# Thu, 17 Dec 2026 14:50:21 GMT
ENV PHP_URL=https://www.php.net/distributions/php-8.3.38.tar.xz PHP_ASC_URL=https://www.php.net/distributions/php-8.3.38.tar.xz.asc
# Thu, 17 Dec 2026 14:50:21 GMT
ENV PHP_SHA256=c66ae4a604629c44af9a702a60961053cbc989c3b1796c5d8f525a5a8f0ea415
# Thu, 17 Dec 2026 15:15:13 GMT
RUN set -eux; 		apk add --no-cache --virtual .fetch-deps gnupg; 		mkdir -p /usr/src; 	cd /usr/src; 		curl -fsSL -o php.tar.xz "$PHP_URL"; 		if [ -n "$PHP_SHA256" ]; then 		echo "$PHP_SHA256 *php.tar.xz" | sha256sum -c -; 	fi; 		curl -fsSL -o php.tar.xz.asc "$PHP_ASC_URL"; 	export GNUPGHOME="$(mktemp -d)"; 	for key in $GPG_KEYS; do 		gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	done; 	gpg --batch --verify php.tar.xz.asc php.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		apk del --no-network .fetch-deps # buildkit
# Thu, 17 Dec 2026 15:15:13 GMT
COPY docker-php-source /usr/local/bin/ # buildkit
# Thu, 17 Dec 2026 15:18:01 GMT
RUN set -eux; 	apk add --no-cache --virtual .build-deps 		$PHPIZE_DEPS 		argon2-dev 		coreutils 		curl-dev 		gnu-libiconv-dev 		libsodium-dev 		libxml2-dev 		linux-headers 		oniguruma-dev 		openssl-dev 		readline-dev 		sqlite-dev 	; 		rm -vf /usr/include/iconv.h; 		export 		CFLAGS="$PHP_CFLAGS" 		CPPFLAGS="$PHP_CPPFLAGS" 		LDFLAGS="$PHP_LDFLAGS" 		PHP_BUILD_PROVIDER='https://github.com/docker-library/php' 		PHP_UNAME='Linux - Docker' 	; 	docker-php-source extract; 	cd /usr/src/php; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		'i686-linux-'*) 			export 				CFLAGS="$CFLAGS -msse2 -mfpmath=sse" 				CPPFLAGS="$CPPFLAGS -msse2 -mfpmath=sse" 			; 			;; 	esac; 	test "$PHP_INI_DIR" != "${PHP_INI_DIR%/php}"; 	./configure 		--build="$gnuArch" 		--sysconfdir="${PHP_INI_DIR%/php}" 		--with-config-file-path="$PHP_INI_DIR" 		--with-config-file-scan-dir="$PHP_INI_DIR/conf.d" 				--enable-option-checking=fatal 				--with-mhash 				--with-pic 				--enable-mbstring 		--enable-mysqlnd 		--with-password-argon2 		--with-sodium=shared 		--with-pdo-sqlite=/usr 		--with-sqlite3=/usr 				--with-curl 		--with-iconv=/usr 		--with-openssl 		--with-readline 		--with-zlib 				--disable-phpdbg 				--with-pear 						--disable-cgi 				--enable-fpm 		--with-fpm-user=www-data 		--with-fpm-group=www-data 	; 	make -j "$(nproc)"; 	find -type f -name '*.a' -delete; 	make install; 	find 		/usr/local 		-type f 		-perm '/0111' 		-exec sh -euxc ' 			strip --strip-all "$@" || : 		' -- '{}' + 	; 	make clean; 		cp -v php.ini-* "$PHP_INI_DIR/"; 		cd /; 	docker-php-source delete; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-cache $runDeps; 		apk del --no-network .build-deps; 		pecl update-channels; 	rm -rf /tmp/pear ~/.pearrc; 		php --version # buildkit
# Thu, 17 Dec 2026 15:18:01 GMT
COPY docker-php-ext-* docker-php-entrypoint /usr/local/bin/ # buildkit
# Thu, 17 Dec 2026 15:18:02 GMT
RUN docker-php-ext-enable opcache # buildkit
# Thu, 17 Dec 2026 15:18:02 GMT
RUN docker-php-ext-enable sodium # buildkit
# Thu, 17 Dec 2026 15:18:02 GMT
ENTRYPOINT ["docker-php-entrypoint"]
# Thu, 17 Dec 2026 15:18:02 GMT
WORKDIR /var/www/html
# Thu, 17 Dec 2026 15:18:02 GMT
RUN set -eux; 	cd "${PHP_INI_DIR%/php}"; 		cp -v php-fpm.conf.default php-fpm.conf; 	cp -v php-fpm.d/www.conf.default php-fpm.d/www.conf; 		grep -E '^listen = 127.0.0.1:9000' php-fpm.d/www.conf; 	sed -ri 's/^(listen = 127.0.0.1:9000)/;\1/' php-fpm.d/www.conf; 	grep -E '^;listen = 127.0.0.1:9000' php-fpm.d/www.conf; 		{ 		echo '[global]'; 		echo 'error_log = /proc/self/fd/2'; 		echo; echo '; https://github.com/docker-library/php/pull/725#issuecomment-443540114'; echo 'log_limit = 8192'; 		echo; 		echo '[www]'; 		echo '; php-fpm closes STDOUT on startup, so sending logs to /proc/self/fd/1 does not work.'; 		echo '; https://bugs.php.net/bug.php?id=73886'; 		echo 'access.log = /proc/self/fd/2'; 		echo; 		echo 'clear_env = no'; 		echo; 		echo '; Ensure worker stdout and stderr are sent to the main error log.'; 		echo 'catch_workers_output = yes'; 		echo 'decorate_workers_output = no'; 		echo; 		echo '; default listen address for easy override in later php-fpm.d/*.conf files'; 		echo 'listen = 9000'; 	} | tee php-fpm.d/docker.conf; 	{ 		echo '[global]'; 		echo 'daemonize = no'; 		echo; 		echo '; the [www] ini section below is for backwards compatibility and will be removed in 8.6+'; 		echo '[www]'; 	} | tee php-fpm.d/zz-docker.conf; 	mkdir -p "$PHP_INI_DIR/conf.d"; 	{ 		echo '; https://github.com/docker-library/php/issues/878#issuecomment-938595965'; 		echo 'fastcgi.logging = Off'; 	} > "$PHP_INI_DIR/conf.d/docker-fpm.ini" # buildkit
# Thu, 17 Dec 2026 15:18:02 GMT
STOPSIGNAL SIGQUIT
# Thu, 17 Dec 2026 15:18:02 GMT
EXPOSE map[9000/tcp:{}]
# Thu, 17 Dec 2026 15:18:02 GMT
CMD ["php-fpm"]
# Sat, 26 Dec 2026 22:52:34 GMT
RUN set -eux; 		apk add --no-cache 		git 		imagemagick 		python3 	; # buildkit
# Sat, 26 Dec 2026 22:53:40 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		$PHPIZE_DEPS 		icu-dev 		lua5.1-dev 		oniguruma-dev 		unzip 	; 		docker-php-ext-install -j "$(nproc)" 		calendar 		intl 		mbstring 		mysqli 		opcache 	; 		curl -fsSL https://github.com/php/pie/releases/download/1.6.1/pie.phar -o /tmp/pie.phar; 	echo 'e99400532e25cd3b65cb7b6688df93c9296a689f01bb0a4471869a3cbbac83ba /tmp/pie.phar' | sha256sum -c -;                 php /tmp/pie.phar install --no-cache                 apcu/apcu:5.2.0                 wikimedia/luasandbox:4.1.4;         rm -f /tmp/pie.phar; 	docker-php-ext-enable 		apcu 		luasandbox 	; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local/lib/php/extensions 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .mediawiki-phpext-rundeps $runDeps; 	apk del --no-network .build-deps # buildkit
# Sat, 26 Dec 2026 22:53:40 GMT
RUN { 		echo 'opcache.memory_consumption=128'; 		echo 'opcache.interned_strings_buffer=8'; 		echo 'opcache.max_accelerated_files=4000'; 		echo 'opcache.revalidate_freq=60'; 		echo 'opcache.fast_shutdown=1'; 	} > /usr/local/etc/php/conf.d/opcache-recommended.ini # buildkit
# Sat, 26 Dec 2026 22:53:40 GMT
RUN set -eux; 	mkdir -p /var/www/data; 	chown -R www-data:www-data /var/www/data # buildkit
# Sat, 26 Dec 2026 22:53:59 GMT
ENV MEDIAWIKI_MAJOR_VERSION=1.47
# Sat, 26 Dec 2026 22:53:59 GMT
ENV MEDIAWIKI_VERSION=1.47.2
# Sat, 26 Dec 2026 22:53:59 GMT
RUN set -eux; 	apk add --no-cache --virtual .fetch-deps 		bzip2 		gnupg 	; 		curl -fSL "https://releases.wikimedia.org/mediawiki/${MEDIAWIKI_MAJOR_VERSION}/mediawiki-${MEDIAWIKI_VERSION}.tar.gz" -o mediawiki.tar.gz; 	curl -fSL "https://releases.wikimedia.org/mediawiki/${MEDIAWIKI_MAJOR_VERSION}/mediawiki-${MEDIAWIKI_VERSION}.tar.gz.sig" -o mediawiki.tar.gz.sig; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 		D7D6767D135A514BEB86E9BA75682B08E8A3FEC4 		441276E9CCD15F44F6D97D18C119E1A64D70938E 		F7F780D82EBFB8A56556E7EE82403E59F9F8CD79 		1D98867E82982C8FE0ABC25F9B69B3109D3BB7B0 		E059C034E7A430583C252F4AA8F734246D73B586 		28F0A2111D0356C957F216D37633A61EAF85FFF4 		7759DE19A22260232F251342FC4D45E75D14112B 		F64EBF5F20996AB514F198A873F146FECF9D333C 		8BDE2BFEFA6A7C45C3DE3938752BB44798547827 	; 	gpg --batch --verify mediawiki.tar.gz.sig mediawiki.tar.gz; 	tar -x --strip-components=1 -f mediawiki.tar.gz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" mediawiki.tar.gz.sig mediawiki.tar.gz; 	chown -R www-data:www-data extensions skins cache images; 		apk del --no-network .fetch-deps # buildkit
# Sat, 26 Dec 2026 22:53:59 GMT
CMD ["php-fpm"]
```

-	Layers:
	-	`sha256:1e82f38c7010c64cedf5e9035ebf9cb0d2a8636a840a1a5b8eb1d4ccbab3bbb4`  
		Last Modified: Wed, 16 Dec 2026 01:26:04 GMT  
		Size: 3.3 MB (3286528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1a1581b28c66af6179552d03968e302423f6f8656a8e6b1a081084eaaffcff32`  
		Last Modified: Thu, 17 Dec 2026 14:53:42 GMT  
		Size: 3.2 MB (3246692 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eaa6a15d4a6222af327000241328c924483b7248d715fc2a0fbd9a1966888167`  
		Last Modified: Thu, 17 Dec 2026 14:53:42 GMT  
		Size: 944.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:14a18ee6f52a8b362ee8c9b25581672c638fb59537608d041784eb0d80819d47`  
		Last Modified: Thu, 17 Dec 2026 14:53:42 GMT  
		Size: 222.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1880a2f0ee722063fd66638bb860c5be9e87deb715ee04d4996039bcea044935`  
		Last Modified: Thu, 17 Dec 2026 15:18:10 GMT  
		Size: 12.7 MB (12724820 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cdfe7f704908bc7453a0f8adf245ecfc7869851f9b0401e43212c2f21c80472c`  
		Last Modified: Thu, 17 Dec 2026 15:18:09 GMT  
		Size: 489.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:293d47c5b1de6e6fda8e1a97ef1a83498f0c9c8e8c0b6ed8157754f597627387`  
		Last Modified: Thu, 17 Dec 2026 15:18:10 GMT  
		Size: 11.5 MB (11496401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ec4b370cbd02699d4b4965552e1410751d9fcec9749b587564762806a0e56f6e`  
		Last Modified: Thu, 17 Dec 2026 15:18:09 GMT  
		Size: 2.4 KB (2447 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1c627be833ca9c22dcd520c5d14d33410ceb630ead226e41e106fa540c570c80`  
		Last Modified: Thu, 17 Dec 2026 15:18:10 GMT  
		Size: 22.2 KB (22178 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98c64f8178350f250a89909deaf6287998e139e713e628c1e67a60781ea5e856`  
		Last Modified: Thu, 17 Dec 2026 15:18:10 GMT  
		Size: 22.2 KB (22186 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:65bace3bdcee88c538912864118506b33ccafcd1b2999d3755b5d7d66a3bafee`  
		Last Modified: Thu, 17 Dec 2026 15:18:11 GMT  
		Size: 9.2 KB (9250 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d8a2c4d32ec90ca8a4bb1a550e0dddf09363fbf7ea8c68d96e9259c97d15480a`  
		Last Modified: Sat, 26 Dec 2026 22:54:19 GMT  
		Size: 26.2 MB (26199989 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4088f82f7acf9db7544fd5c11259a5e3a22a6cab251147ecff5d59666f5b4922`  
		Last Modified: Sat, 26 Dec 2026 22:54:18 GMT  
		Size: 4.6 MB (4645163 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:32c91b0f91f943cc9c845e65cfb9257e4e5fe9da1f4374cc414580821a32c036`  
		Last Modified: Sat, 26 Dec 2026 22:54:18 GMT  
		Size: 324.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:77d3d706ace9a4a269ab2aa3d0a8b569ec5d366271b9f72c434a35bd490a48af`  
		Last Modified: Sat, 26 Dec 2026 22:54:18 GMT  
		Size: 140.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a5a9482db651f5e716bf753fa5bbc07d588992a5b698d128799773114a79cbd9`  
		Last Modified: Sat, 26 Dec 2026 22:54:21 GMT  
		Size: 107.2 MB (107154565 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mediawiki:stable-fpm-alpine` - unknown; unknown

```console
$ docker pull mediawiki@sha256:f734352059e3897c62703058972ceeb34b00055b38b89a71fbedf672db0cf398
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **35.6 KB (35624 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:daa29eff109255a86fe3ee30b5ea0548b4b215b9f05469cbc3cf338367b61aee`

```dockerfile
```

-	Layers:
	-	`sha256:5fcf9b79546317122c14a6ebb7b2da097c893d19cd8cb888caf2aec2f674cc8b`  
		Last Modified: Sat, 26 Dec 2026 22:54:18 GMT  
		Size: 35.6 KB (35624 bytes)  
		MIME: application/vnd.in-toto+json

### `mediawiki:stable-fpm-alpine` - linux; arm64 variant v8

```console
$ docker pull mediawiki@sha256:03e760f0b7b11c56c11da4e69e7dd06acdbd7197fdfca1daab8f242b99419969
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **174.4 MB (174408254 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e335ef1314aa8143b58fd82be070af74a277e336e96abae2b60817252fdd11fe`
-	Entrypoint: `["docker-php-entrypoint"]`
-	Default Command: `["php-fpm"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:42 GMT
ADD alpine-minirootfs-3.25.1-aarch64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:42 GMT
CMD ["/bin/sh"]
# Thu, 17 Dec 2026 14:44:07 GMT
ENV PHPIZE_DEPS=autoconf 		dpkg-dev dpkg 		file 		g++ 		gcc 		libc-dev 		make 		pkgconf 		re2c
# Thu, 17 Dec 2026 14:44:07 GMT
RUN apk add --no-cache 		ca-certificates 		curl 		openssl 		tar 		xz # buildkit
# Thu, 17 Dec 2026 14:44:07 GMT
RUN set -eux; 	adduser -u 82 -D -S -G www-data www-data # buildkit
# Thu, 17 Dec 2026 14:44:07 GMT
ENV PHP_INI_DIR=/usr/local/etc/php
# Thu, 17 Dec 2026 14:44:07 GMT
RUN set -eux; 	mkdir -p "$PHP_INI_DIR/conf.d"; 	[ ! -d /var/www/html ]; 	mkdir -p /var/www/html; 	chown www-data:www-data /var/www/html; 	chmod 1777 /var/www/html # buildkit
# Thu, 17 Dec 2026 14:44:07 GMT
ENV PHP_CFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Thu, 17 Dec 2026 14:44:07 GMT
ENV PHP_CPPFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Thu, 17 Dec 2026 14:44:07 GMT
ENV PHP_LDFLAGS=-Wl,-O1 -pie
# Thu, 17 Dec 2026 14:44:07 GMT
ENV GPG_KEYS=1198C0117593497A5EC5C199286AF1F9897469DC C28D937575603EB4ABB725861C0779DC5C0A9DE4 AFD8691FDAEDF03BDF6E460563F15A9B715376CA
# Thu, 17 Dec 2026 14:44:07 GMT
ENV PHP_VERSION=8.3.38
# Thu, 17 Dec 2026 14:44:07 GMT
ENV PHP_URL=https://www.php.net/distributions/php-8.3.38.tar.xz PHP_ASC_URL=https://www.php.net/distributions/php-8.3.38.tar.xz.asc
# Thu, 17 Dec 2026 14:44:07 GMT
ENV PHP_SHA256=c66ae4a604629c44af9a702a60961053cbc989c3b1796c5d8f525a5a8f0ea415
# Thu, 17 Dec 2026 14:59:03 GMT
RUN set -eux; 		apk add --no-cache --virtual .fetch-deps gnupg; 		mkdir -p /usr/src; 	cd /usr/src; 		curl -fsSL -o php.tar.xz "$PHP_URL"; 		if [ -n "$PHP_SHA256" ]; then 		echo "$PHP_SHA256 *php.tar.xz" | sha256sum -c -; 	fi; 		curl -fsSL -o php.tar.xz.asc "$PHP_ASC_URL"; 	export GNUPGHOME="$(mktemp -d)"; 	for key in $GPG_KEYS; do 		gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	done; 	gpg --batch --verify php.tar.xz.asc php.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		apk del --no-network .fetch-deps # buildkit
# Thu, 17 Dec 2026 14:59:03 GMT
COPY docker-php-source /usr/local/bin/ # buildkit
# Thu, 17 Dec 2026 15:03:11 GMT
RUN set -eux; 	apk add --no-cache --virtual .build-deps 		$PHPIZE_DEPS 		argon2-dev 		coreutils 		curl-dev 		gnu-libiconv-dev 		libsodium-dev 		libxml2-dev 		linux-headers 		oniguruma-dev 		openssl-dev 		readline-dev 		sqlite-dev 	; 		rm -vf /usr/include/iconv.h; 		export 		CFLAGS="$PHP_CFLAGS" 		CPPFLAGS="$PHP_CPPFLAGS" 		LDFLAGS="$PHP_LDFLAGS" 		PHP_BUILD_PROVIDER='https://github.com/docker-library/php' 		PHP_UNAME='Linux - Docker' 	; 	docker-php-source extract; 	cd /usr/src/php; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		'i686-linux-'*) 			export 				CFLAGS="$CFLAGS -msse2 -mfpmath=sse" 				CPPFLAGS="$CPPFLAGS -msse2 -mfpmath=sse" 			; 			;; 	esac; 	test "$PHP_INI_DIR" != "${PHP_INI_DIR%/php}"; 	./configure 		--build="$gnuArch" 		--sysconfdir="${PHP_INI_DIR%/php}" 		--with-config-file-path="$PHP_INI_DIR" 		--with-config-file-scan-dir="$PHP_INI_DIR/conf.d" 				--enable-option-checking=fatal 				--with-mhash 				--with-pic 				--enable-mbstring 		--enable-mysqlnd 		--with-password-argon2 		--with-sodium=shared 		--with-pdo-sqlite=/usr 		--with-sqlite3=/usr 				--with-curl 		--with-iconv=/usr 		--with-openssl 		--with-readline 		--with-zlib 				--disable-phpdbg 				--with-pear 						--disable-cgi 				--enable-fpm 		--with-fpm-user=www-data 		--with-fpm-group=www-data 	; 	make -j "$(nproc)"; 	find -type f -name '*.a' -delete; 	make install; 	find 		/usr/local 		-type f 		-perm '/0111' 		-exec sh -euxc ' 			strip --strip-all "$@" || : 		' -- '{}' + 	; 	make clean; 		cp -v php.ini-* "$PHP_INI_DIR/"; 		cd /; 	docker-php-source delete; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-cache $runDeps; 		apk del --no-network .build-deps; 		pecl update-channels; 	rm -rf /tmp/pear ~/.pearrc; 		php --version # buildkit
# Thu, 17 Dec 2026 15:03:11 GMT
COPY docker-php-ext-* docker-php-entrypoint /usr/local/bin/ # buildkit
# Thu, 17 Dec 2026 15:03:12 GMT
RUN docker-php-ext-enable opcache # buildkit
# Thu, 17 Dec 2026 15:03:12 GMT
RUN docker-php-ext-enable sodium # buildkit
# Thu, 17 Dec 2026 15:03:12 GMT
ENTRYPOINT ["docker-php-entrypoint"]
# Thu, 17 Dec 2026 15:03:12 GMT
WORKDIR /var/www/html
# Thu, 17 Dec 2026 15:03:13 GMT
RUN set -eux; 	cd "${PHP_INI_DIR%/php}"; 		cp -v php-fpm.conf.default php-fpm.conf; 	cp -v php-fpm.d/www.conf.default php-fpm.d/www.conf; 		grep -E '^listen = 127.0.0.1:9000' php-fpm.d/www.conf; 	sed -ri 's/^(listen = 127.0.0.1:9000)/;\1/' php-fpm.d/www.conf; 	grep -E '^;listen = 127.0.0.1:9000' php-fpm.d/www.conf; 		{ 		echo '[global]'; 		echo 'error_log = /proc/self/fd/2'; 		echo; echo '; https://github.com/docker-library/php/pull/725#issuecomment-443540114'; echo 'log_limit = 8192'; 		echo; 		echo '[www]'; 		echo '; php-fpm closes STDOUT on startup, so sending logs to /proc/self/fd/1 does not work.'; 		echo '; https://bugs.php.net/bug.php?id=73886'; 		echo 'access.log = /proc/self/fd/2'; 		echo; 		echo 'clear_env = no'; 		echo; 		echo '; Ensure worker stdout and stderr are sent to the main error log.'; 		echo 'catch_workers_output = yes'; 		echo 'decorate_workers_output = no'; 		echo; 		echo '; default listen address for easy override in later php-fpm.d/*.conf files'; 		echo 'listen = 9000'; 	} | tee php-fpm.d/docker.conf; 	{ 		echo '[global]'; 		echo 'daemonize = no'; 		echo; 		echo '; the [www] ini section below is for backwards compatibility and will be removed in 8.6+'; 		echo '[www]'; 	} | tee php-fpm.d/zz-docker.conf; 	mkdir -p "$PHP_INI_DIR/conf.d"; 	{ 		echo '; https://github.com/docker-library/php/issues/878#issuecomment-938595965'; 		echo 'fastcgi.logging = Off'; 	} > "$PHP_INI_DIR/conf.d/docker-fpm.ini" # buildkit
# Thu, 17 Dec 2026 15:03:13 GMT
STOPSIGNAL SIGQUIT
# Thu, 17 Dec 2026 15:03:13 GMT
EXPOSE map[9000/tcp:{}]
# Thu, 17 Dec 2026 15:03:13 GMT
CMD ["php-fpm"]
# Sat, 26 Dec 2026 22:51:04 GMT
RUN set -eux; 		apk add --no-cache 		git 		imagemagick 		python3 	; # buildkit
# Sat, 26 Dec 2026 22:52:54 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		$PHPIZE_DEPS 		icu-dev 		lua5.1-dev 		oniguruma-dev 		unzip 	; 		docker-php-ext-install -j "$(nproc)" 		calendar 		intl 		mbstring 		mysqli 		opcache 	; 		curl -fsSL https://github.com/php/pie/releases/download/1.6.1/pie.phar -o /tmp/pie.phar; 	echo 'e99400532e25cd3b65cb7b6688df93c9296a689f01bb0a4471869a3cbbac83ba /tmp/pie.phar' | sha256sum -c -;                 php /tmp/pie.phar install --no-cache                 apcu/apcu:5.2.0                 wikimedia/luasandbox:4.1.4;         rm -f /tmp/pie.phar; 	docker-php-ext-enable 		apcu 		luasandbox 	; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local/lib/php/extensions 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .mediawiki-phpext-rundeps $runDeps; 	apk del --no-network .build-deps # buildkit
# Sat, 26 Dec 2026 22:52:54 GMT
RUN { 		echo 'opcache.memory_consumption=128'; 		echo 'opcache.interned_strings_buffer=8'; 		echo 'opcache.max_accelerated_files=4000'; 		echo 'opcache.revalidate_freq=60'; 		echo 'opcache.fast_shutdown=1'; 	} > /usr/local/etc/php/conf.d/opcache-recommended.ini # buildkit
# Sat, 26 Dec 2026 22:52:55 GMT
RUN set -eux; 	mkdir -p /var/www/data; 	chown -R www-data:www-data /var/www/data # buildkit
# Sat, 26 Dec 2026 22:53:12 GMT
ENV MEDIAWIKI_MAJOR_VERSION=1.47
# Sat, 26 Dec 2026 22:53:12 GMT
ENV MEDIAWIKI_VERSION=1.47.2
# Sat, 26 Dec 2026 22:53:12 GMT
RUN set -eux; 	apk add --no-cache --virtual .fetch-deps 		bzip2 		gnupg 	; 		curl -fSL "https://releases.wikimedia.org/mediawiki/${MEDIAWIKI_MAJOR_VERSION}/mediawiki-${MEDIAWIKI_VERSION}.tar.gz" -o mediawiki.tar.gz; 	curl -fSL "https://releases.wikimedia.org/mediawiki/${MEDIAWIKI_MAJOR_VERSION}/mediawiki-${MEDIAWIKI_VERSION}.tar.gz.sig" -o mediawiki.tar.gz.sig; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 		D7D6767D135A514BEB86E9BA75682B08E8A3FEC4 		441276E9CCD15F44F6D97D18C119E1A64D70938E 		F7F780D82EBFB8A56556E7EE82403E59F9F8CD79 		1D98867E82982C8FE0ABC25F9B69B3109D3BB7B0 		E059C034E7A430583C252F4AA8F734246D73B586 		28F0A2111D0356C957F216D37633A61EAF85FFF4 		7759DE19A22260232F251342FC4D45E75D14112B 		F64EBF5F20996AB514F198A873F146FECF9D333C 		8BDE2BFEFA6A7C45C3DE3938752BB44798547827 	; 	gpg --batch --verify mediawiki.tar.gz.sig mediawiki.tar.gz; 	tar -x --strip-components=1 -f mediawiki.tar.gz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" mediawiki.tar.gz.sig mediawiki.tar.gz; 	chown -R www-data:www-data extensions skins cache images; 		apk del --no-network .fetch-deps # buildkit
# Sat, 26 Dec 2026 22:53:12 GMT
CMD ["php-fpm"]
```

-	Layers:
	-	`sha256:a41bd753a09b7ed72d1914aefb9f61000832301f2027d58baee9489242c1d0cb`  
		Last Modified: Wed, 16 Dec 2026 01:13:48 GMT  
		Size: 4.2 MB (4209212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ac1ef59cef19b48a7b6142dffa9d35e769e8e672f5af4101f867db90c948f5f6`  
		Last Modified: Thu, 17 Dec 2026 14:47:28 GMT  
		Size: 3.5 MB (3490872 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4c754a0a215d226e09517c45e6511ea1c886d3edef427762ef1ae626ced79ef1`  
		Last Modified: Thu, 17 Dec 2026 14:47:28 GMT  
		Size: 945.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6957ef8ca989c0373c4b0b6d541109d459e0013b4e0852f38587840e6a26264b`  
		Last Modified: Thu, 17 Dec 2026 14:47:28 GMT  
		Size: 216.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5bffc6deb734808e8931bda937cce37ad6da2765aecee476392b56fb7036f38b`  
		Last Modified: Thu, 17 Dec 2026 15:03:20 GMT  
		Size: 12.7 MB (12724813 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c76a3e352a0f986dc8006026820e27a5d9ce2fa118fb8a2c35d9fe4286c04b78`  
		Last Modified: Thu, 17 Dec 2026 15:03:19 GMT  
		Size: 489.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5bcf7b5ecfb5678adf722f42da81d9358f321abb84e91d30fca18df8ca20faa4`  
		Last Modified: Thu, 17 Dec 2026 15:03:20 GMT  
		Size: 13.4 MB (13389271 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a7f5b6f85a1793bb705811fa08e3ea3ba3e9e7dbc4a87e2c5813455114b1525a`  
		Last Modified: Thu, 17 Dec 2026 15:03:19 GMT  
		Size: 2.4 KB (2448 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:93e6b4f3be780d71b6531d66311fd85b1cb729035cd01fab6ff62a7beed45886`  
		Last Modified: Thu, 17 Dec 2026 15:03:20 GMT  
		Size: 22.2 KB (22203 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7360b8341ed9e037b885f9912a419ebc37b197a667aea7a05f735a34e516f719`  
		Last Modified: Thu, 17 Dec 2026 15:03:20 GMT  
		Size: 22.2 KB (22208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:92704c75d154c2418fdb545093ea5583385036fc2fb1860b8a547e528c9c8a02`  
		Last Modified: Thu, 17 Dec 2026 15:03:21 GMT  
		Size: 9.2 KB (9249 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:39a9109426afbb0c37c184265b59c20e6086d32ab062785980c7eb11c5d3f2b5`  
		Last Modified: Sat, 26 Dec 2026 22:53:32 GMT  
		Size: 28.0 MB (28021835 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b4259969c1ab660289a1505130052dd3f94471ad6e4fa6e8797a693956bff488`  
		Last Modified: Sat, 26 Dec 2026 22:53:31 GMT  
		Size: 5.4 MB (5359539 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:544d965955a1f3f2c26787278dfffaebe194e0b55d165fbf381a48f4bf0ee388`  
		Last Modified: Sat, 26 Dec 2026 22:53:31 GMT  
		Size: 324.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4ba28b079f0e779a285803fb295ca30e0df189f32777413f270f74a6ff1b86c0`  
		Last Modified: Sat, 26 Dec 2026 22:53:31 GMT  
		Size: 139.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c21910e7652e601a8a429e9b522d7a9e8977f4d4a6f38e7bc80157216fe2d346`  
		Last Modified: Sat, 26 Dec 2026 22:53:34 GMT  
		Size: 107.2 MB (107154459 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mediawiki:stable-fpm-alpine` - unknown; unknown

```console
$ docker pull mediawiki@sha256:1647656c59b418b0433e18eed16d731448648c14f90f81d6b5134adb883d4a09
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **35.7 KB (35656 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ada7b3c06ef4f751e66f72bb1988a001acc7e9cfc0914f988ade81f30ff8c9d0`

```dockerfile
```

-	Layers:
	-	`sha256:40d2f4ba55e40e9186f9c55958b5e0ae85d3870310a949ecf5a69fadb7ca6a7a`  
		Last Modified: Sat, 26 Dec 2026 22:53:30 GMT  
		Size: 35.7 KB (35656 bytes)  
		MIME: application/vnd.in-toto+json

### `mediawiki:stable-fpm-alpine` - linux; 386

```console
$ docker pull mediawiki@sha256:4551a06439afd4c251d92ec41274c171cbd8829dd7f0b599d30671368b9b6fa4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **175.4 MB (175367703 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7938714373f3008254aed460a28aa94a6ea25cad829916f04e1b535700b3ea77`
-	Entrypoint: `["docker-php-entrypoint"]`
-	Default Command: `["php-fpm"]`

```dockerfile
# Wed, 16 Dec 2026 01:12:37 GMT
ADD alpine-minirootfs-3.25.1-x86.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:12:37 GMT
CMD ["/bin/sh"]
# Thu, 17 Dec 2026 14:58:51 GMT
ENV PHPIZE_DEPS=autoconf 		dpkg-dev dpkg 		file 		g++ 		gcc 		libc-dev 		make 		pkgconf 		re2c
# Thu, 17 Dec 2026 14:58:51 GMT
RUN apk add --no-cache 		ca-certificates 		curl 		openssl 		tar 		xz # buildkit
# Thu, 17 Dec 2026 14:58:51 GMT
RUN set -eux; 	adduser -u 82 -D -S -G www-data www-data # buildkit
# Thu, 17 Dec 2026 14:58:51 GMT
ENV PHP_INI_DIR=/usr/local/etc/php
# Thu, 17 Dec 2026 14:58:51 GMT
RUN set -eux; 	mkdir -p "$PHP_INI_DIR/conf.d"; 	[ ! -d /var/www/html ]; 	mkdir -p /var/www/html; 	chown www-data:www-data /var/www/html; 	chmod 1777 /var/www/html # buildkit
# Thu, 17 Dec 2026 14:58:51 GMT
ENV PHP_CFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Thu, 17 Dec 2026 14:58:51 GMT
ENV PHP_CPPFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Thu, 17 Dec 2026 14:58:51 GMT
ENV PHP_LDFLAGS=-Wl,-O1 -pie
# Thu, 17 Dec 2026 14:58:51 GMT
ENV GPG_KEYS=1198C0117593497A5EC5C199286AF1F9897469DC C28D937575603EB4ABB725861C0779DC5C0A9DE4 AFD8691FDAEDF03BDF6E460563F15A9B715376CA
# Thu, 17 Dec 2026 14:58:51 GMT
ENV PHP_VERSION=8.3.38
# Thu, 17 Dec 2026 14:58:51 GMT
ENV PHP_URL=https://www.php.net/distributions/php-8.3.38.tar.xz PHP_ASC_URL=https://www.php.net/distributions/php-8.3.38.tar.xz.asc
# Thu, 17 Dec 2026 14:58:51 GMT
ENV PHP_SHA256=c66ae4a604629c44af9a702a60961053cbc989c3b1796c5d8f525a5a8f0ea415
# Thu, 17 Dec 2026 14:58:55 GMT
RUN set -eux; 		apk add --no-cache --virtual .fetch-deps gnupg; 		mkdir -p /usr/src; 	cd /usr/src; 		curl -fsSL -o php.tar.xz "$PHP_URL"; 		if [ -n "$PHP_SHA256" ]; then 		echo "$PHP_SHA256 *php.tar.xz" | sha256sum -c -; 	fi; 		curl -fsSL -o php.tar.xz.asc "$PHP_ASC_URL"; 	export GNUPGHOME="$(mktemp -d)"; 	for key in $GPG_KEYS; do 		gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	done; 	gpg --batch --verify php.tar.xz.asc php.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		apk del --no-network .fetch-deps # buildkit
# Thu, 17 Dec 2026 14:58:55 GMT
COPY docker-php-source /usr/local/bin/ # buildkit
# Thu, 17 Dec 2026 15:01:31 GMT
RUN set -eux; 	apk add --no-cache --virtual .build-deps 		$PHPIZE_DEPS 		argon2-dev 		coreutils 		curl-dev 		gnu-libiconv-dev 		libsodium-dev 		libxml2-dev 		linux-headers 		oniguruma-dev 		openssl-dev 		readline-dev 		sqlite-dev 	; 		rm -vf /usr/include/iconv.h; 		export 		CFLAGS="$PHP_CFLAGS" 		CPPFLAGS="$PHP_CPPFLAGS" 		LDFLAGS="$PHP_LDFLAGS" 		PHP_BUILD_PROVIDER='https://github.com/docker-library/php' 		PHP_UNAME='Linux - Docker' 	; 	docker-php-source extract; 	cd /usr/src/php; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		'i686-linux-'*) 			export 				CFLAGS="$CFLAGS -msse2 -mfpmath=sse" 				CPPFLAGS="$CPPFLAGS -msse2 -mfpmath=sse" 			; 			;; 	esac; 	test "$PHP_INI_DIR" != "${PHP_INI_DIR%/php}"; 	./configure 		--build="$gnuArch" 		--sysconfdir="${PHP_INI_DIR%/php}" 		--with-config-file-path="$PHP_INI_DIR" 		--with-config-file-scan-dir="$PHP_INI_DIR/conf.d" 				--enable-option-checking=fatal 				--with-mhash 				--with-pic 				--enable-mbstring 		--enable-mysqlnd 		--with-password-argon2 		--with-sodium=shared 		--with-pdo-sqlite=/usr 		--with-sqlite3=/usr 				--with-curl 		--with-iconv=/usr 		--with-openssl 		--with-readline 		--with-zlib 				--disable-phpdbg 				--with-pear 						--disable-cgi 				--enable-fpm 		--with-fpm-user=www-data 		--with-fpm-group=www-data 	; 	make -j "$(nproc)"; 	find -type f -name '*.a' -delete; 	make install; 	find 		/usr/local 		-type f 		-perm '/0111' 		-exec sh -euxc ' 			strip --strip-all "$@" || : 		' -- '{}' + 	; 	make clean; 		cp -v php.ini-* "$PHP_INI_DIR/"; 		cd /; 	docker-php-source delete; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-cache $runDeps; 		apk del --no-network .build-deps; 		pecl update-channels; 	rm -rf /tmp/pear ~/.pearrc; 		php --version # buildkit
# Thu, 17 Dec 2026 15:01:31 GMT
COPY docker-php-ext-* docker-php-entrypoint /usr/local/bin/ # buildkit
# Thu, 17 Dec 2026 15:01:32 GMT
RUN docker-php-ext-enable opcache # buildkit
# Thu, 17 Dec 2026 15:01:32 GMT
RUN docker-php-ext-enable sodium # buildkit
# Thu, 17 Dec 2026 15:01:32 GMT
ENTRYPOINT ["docker-php-entrypoint"]
# Thu, 17 Dec 2026 15:01:32 GMT
WORKDIR /var/www/html
# Thu, 17 Dec 2026 15:01:32 GMT
RUN set -eux; 	cd "${PHP_INI_DIR%/php}"; 		cp -v php-fpm.conf.default php-fpm.conf; 	cp -v php-fpm.d/www.conf.default php-fpm.d/www.conf; 		grep -E '^listen = 127.0.0.1:9000' php-fpm.d/www.conf; 	sed -ri 's/^(listen = 127.0.0.1:9000)/;\1/' php-fpm.d/www.conf; 	grep -E '^;listen = 127.0.0.1:9000' php-fpm.d/www.conf; 		{ 		echo '[global]'; 		echo 'error_log = /proc/self/fd/2'; 		echo; echo '; https://github.com/docker-library/php/pull/725#issuecomment-443540114'; echo 'log_limit = 8192'; 		echo; 		echo '[www]'; 		echo '; php-fpm closes STDOUT on startup, so sending logs to /proc/self/fd/1 does not work.'; 		echo '; https://bugs.php.net/bug.php?id=73886'; 		echo 'access.log = /proc/self/fd/2'; 		echo; 		echo 'clear_env = no'; 		echo; 		echo '; Ensure worker stdout and stderr are sent to the main error log.'; 		echo 'catch_workers_output = yes'; 		echo 'decorate_workers_output = no'; 		echo; 		echo '; default listen address for easy override in later php-fpm.d/*.conf files'; 		echo 'listen = 9000'; 	} | tee php-fpm.d/docker.conf; 	{ 		echo '[global]'; 		echo 'daemonize = no'; 		echo; 		echo '; the [www] ini section below is for backwards compatibility and will be removed in 8.6+'; 		echo '[www]'; 	} | tee php-fpm.d/zz-docker.conf; 	mkdir -p "$PHP_INI_DIR/conf.d"; 	{ 		echo '; https://github.com/docker-library/php/issues/878#issuecomment-938595965'; 		echo 'fastcgi.logging = Off'; 	} > "$PHP_INI_DIR/conf.d/docker-fpm.ini" # buildkit
# Thu, 17 Dec 2026 15:01:32 GMT
STOPSIGNAL SIGQUIT
# Thu, 17 Dec 2026 15:01:32 GMT
EXPOSE map[9000/tcp:{}]
# Thu, 17 Dec 2026 15:01:32 GMT
CMD ["php-fpm"]
# Sat, 26 Dec 2026 22:51:15 GMT
RUN set -eux; 		apk add --no-cache 		git 		imagemagick 		python3 	; # buildkit
# Sat, 26 Dec 2026 22:52:19 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		$PHPIZE_DEPS 		icu-dev 		lua5.1-dev 		oniguruma-dev 		unzip 	; 		docker-php-ext-install -j "$(nproc)" 		calendar 		intl 		mbstring 		mysqli 		opcache 	; 		curl -fsSL https://github.com/php/pie/releases/download/1.6.1/pie.phar -o /tmp/pie.phar; 	echo 'e99400532e25cd3b65cb7b6688df93c9296a689f01bb0a4471869a3cbbac83ba /tmp/pie.phar' | sha256sum -c -;                 php /tmp/pie.phar install --no-cache                 apcu/apcu:5.2.0                 wikimedia/luasandbox:4.1.4;         rm -f /tmp/pie.phar; 	docker-php-ext-enable 		apcu 		luasandbox 	; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local/lib/php/extensions 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .mediawiki-phpext-rundeps $runDeps; 	apk del --no-network .build-deps # buildkit
# Sat, 26 Dec 2026 22:52:19 GMT
RUN { 		echo 'opcache.memory_consumption=128'; 		echo 'opcache.interned_strings_buffer=8'; 		echo 'opcache.max_accelerated_files=4000'; 		echo 'opcache.revalidate_freq=60'; 		echo 'opcache.fast_shutdown=1'; 	} > /usr/local/etc/php/conf.d/opcache-recommended.ini # buildkit
# Sat, 26 Dec 2026 22:52:19 GMT
RUN set -eux; 	mkdir -p /var/www/data; 	chown -R www-data:www-data /var/www/data # buildkit
# Sat, 26 Dec 2026 22:52:37 GMT
ENV MEDIAWIKI_MAJOR_VERSION=1.47
# Sat, 26 Dec 2026 22:52:37 GMT
ENV MEDIAWIKI_VERSION=1.47.2
# Sat, 26 Dec 2026 22:52:37 GMT
RUN set -eux; 	apk add --no-cache --virtual .fetch-deps 		bzip2 		gnupg 	; 		curl -fSL "https://releases.wikimedia.org/mediawiki/${MEDIAWIKI_MAJOR_VERSION}/mediawiki-${MEDIAWIKI_VERSION}.tar.gz" -o mediawiki.tar.gz; 	curl -fSL "https://releases.wikimedia.org/mediawiki/${MEDIAWIKI_MAJOR_VERSION}/mediawiki-${MEDIAWIKI_VERSION}.tar.gz.sig" -o mediawiki.tar.gz.sig; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 		D7D6767D135A514BEB86E9BA75682B08E8A3FEC4 		441276E9CCD15F44F6D97D18C119E1A64D70938E 		F7F780D82EBFB8A56556E7EE82403E59F9F8CD79 		1D98867E82982C8FE0ABC25F9B69B3109D3BB7B0 		E059C034E7A430583C252F4AA8F734246D73B586 		28F0A2111D0356C957F216D37633A61EAF85FFF4 		7759DE19A22260232F251342FC4D45E75D14112B 		F64EBF5F20996AB514F198A873F146FECF9D333C 		8BDE2BFEFA6A7C45C3DE3938752BB44798547827 	; 	gpg --batch --verify mediawiki.tar.gz.sig mediawiki.tar.gz; 	tar -x --strip-components=1 -f mediawiki.tar.gz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" mediawiki.tar.gz.sig mediawiki.tar.gz; 	chown -R www-data:www-data extensions skins cache images; 		apk del --no-network .fetch-deps # buildkit
# Sat, 26 Dec 2026 22:52:37 GMT
CMD ["php-fpm"]
```

-	Layers:
	-	`sha256:8d55b18cae02c445238bb1368423f924a6b74b9e8568a68f85e1f460fa651d67`  
		Last Modified: Wed, 16 Dec 2026 01:12:42 GMT  
		Size: 3.7 MB (3696229 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a0aa2ea16bcbde92f26111c81f68ed1be1fd0adc51a555f56306bd94b1703f04`  
		Last Modified: Thu, 17 Dec 2026 15:01:39 GMT  
		Size: 3.5 MB (3519281 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9e11a91b2e6658b4305142e7f019489a3d2275ae0f6a2b91c06e5f4f84658471`  
		Last Modified: Thu, 17 Dec 2026 15:01:39 GMT  
		Size: 944.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ee8eb0887dbd1ce04e565a799cdfa1a677890289e576b8573bb684919e6c382c`  
		Last Modified: Thu, 17 Dec 2026 15:01:39 GMT  
		Size: 223.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dca31ed9a30b8cace756bd986db104bedd58f0df6da668f5da9d45ea6c926278`  
		Last Modified: Thu, 17 Dec 2026 15:01:40 GMT  
		Size: 12.7 MB (12724797 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ee2306394bd426f015cd26ce7a7d73c9ae0ac66780a5ff49555f7ce54aee96a8`  
		Last Modified: Thu, 17 Dec 2026 15:01:41 GMT  
		Size: 487.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f0a1edc2af7b7bdbddb503da8c5bacd0027a6272abfd31f05d20986f33656c1c`  
		Last Modified: Thu, 17 Dec 2026 15:01:41 GMT  
		Size: 13.8 MB (13775914 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:53697c12331e375a3289f1cf643d9c6e831566ab32ecf5d017a1b550a3f88961`  
		Last Modified: Thu, 17 Dec 2026 15:01:41 GMT  
		Size: 2.4 KB (2449 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ed84817cf9bd460fc88634e6b724a8a6a4620bffd4ee73fa1a2eab92f40c5e62`  
		Last Modified: Thu, 17 Dec 2026 15:01:41 GMT  
		Size: 22.4 KB (22386 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f6099bcfb3680b81acbff24432573f16caa99272a20e1da346abb3436f131b64`  
		Last Modified: Thu, 17 Dec 2026 15:01:42 GMT  
		Size: 22.4 KB (22393 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c7724ad881498c8acea84cd2da5cf5c525d1e49a4495ca1512c4bf99ac624fda`  
		Last Modified: Thu, 17 Dec 2026 15:01:42 GMT  
		Size: 9.2 KB (9250 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ff30b4c009e98c97a6e4438874f091b1b020f136d29fd4f06488511e8a88dbee`  
		Last Modified: Sat, 26 Dec 2026 22:52:57 GMT  
		Size: 29.2 MB (29226256 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2a4f3ea954899c3fdd4b8e5650c26ecd95fa9f891402fc3d3173b430e0e7810e`  
		Last Modified: Sat, 26 Dec 2026 22:52:56 GMT  
		Size: 5.2 MB (5211738 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d2246d65313bd91068b4780c54cf52636d584ec6e42066317824a15233d539d0`  
		Last Modified: Sat, 26 Dec 2026 22:52:56 GMT  
		Size: 322.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:671ffe35fa2a4f8eda7d497da372a72b0a226c41e815723e9b2ef0c673486df5`  
		Last Modified: Sat, 26 Dec 2026 22:52:56 GMT  
		Size: 140.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:343834215d4021e8bb3cf27fef08e1dceb0de7405cc426e2042cf8a319b6ac4b`  
		Last Modified: Sat, 26 Dec 2026 22:52:59 GMT  
		Size: 107.2 MB (107154862 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mediawiki:stable-fpm-alpine` - unknown; unknown

```console
$ docker pull mediawiki@sha256:aa3dd27a3f922b1642c45b64c1b68a3fd359f22aed543c6b6432c3dd35fae393
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **35.5 KB (35451 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b3d62cf8156d815f332441b1b239b136af538805ed87eb92c77b63742d603787`

```dockerfile
```

-	Layers:
	-	`sha256:f0fe26ae22bdf64d15a916917350837d69784ee53d2e12f26841b5a100fbbf4e`  
		Last Modified: Sat, 26 Dec 2026 22:52:56 GMT  
		Size: 35.5 KB (35451 bytes)  
		MIME: application/vnd.in-toto+json

### `mediawiki:stable-fpm-alpine` - linux; ppc64le

```console
$ docker pull mediawiki@sha256:915440c546317d6872744f7de52fbe9389e276e97ad23f2bba57cd2fa01e6b50
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **176.2 MB (176245629 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cd7f6d2bc8cafd3b69d71b1b6392eda10c35f78663c14d8c388a51816e275fb3`
-	Entrypoint: `["docker-php-entrypoint"]`
-	Default Command: `["php-fpm"]`

```dockerfile
# Wed, 16 Dec 2026 01:26:28 GMT
ADD alpine-minirootfs-3.25.1-ppc64le.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:26:28 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:32:22 GMT
ENV PHPIZE_DEPS=autoconf 		dpkg-dev dpkg 		file 		g++ 		gcc 		libc-dev 		make 		pkgconf 		re2c
# Wed, 16 Dec 2026 02:32:22 GMT
RUN apk add --no-cache 		ca-certificates 		curl 		openssl 		tar 		xz # buildkit
# Wed, 16 Dec 2026 02:32:22 GMT
RUN set -eux; 	adduser -u 82 -D -S -G www-data www-data # buildkit
# Wed, 16 Dec 2026 02:32:22 GMT
ENV PHP_INI_DIR=/usr/local/etc/php
# Wed, 16 Dec 2026 02:32:23 GMT
RUN set -eux; 	mkdir -p "$PHP_INI_DIR/conf.d"; 	[ ! -d /var/www/html ]; 	mkdir -p /var/www/html; 	chown www-data:www-data /var/www/html; 	chmod 1777 /var/www/html # buildkit
# Wed, 16 Dec 2026 02:32:23 GMT
ENV PHP_CFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Wed, 16 Dec 2026 02:32:23 GMT
ENV PHP_CPPFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Wed, 16 Dec 2026 02:32:23 GMT
ENV PHP_LDFLAGS=-Wl,-O1 -pie
# Wed, 16 Dec 2026 02:32:23 GMT
ENV GPG_KEYS=1198C0117593497A5EC5C199286AF1F9897469DC C28D937575603EB4ABB725861C0779DC5C0A9DE4 AFD8691FDAEDF03BDF6E460563F15A9B715376CA
# Wed, 16 Dec 2026 02:32:23 GMT
ENV PHP_VERSION=8.3.38
# Wed, 16 Dec 2026 02:32:23 GMT
ENV PHP_URL=https://www.php.net/distributions/php-8.3.38.tar.xz PHP_ASC_URL=https://www.php.net/distributions/php-8.3.38.tar.xz.asc
# Wed, 16 Dec 2026 02:32:23 GMT
ENV PHP_SHA256=c66ae4a604629c44af9a702a60961053cbc989c3b1796c5d8f525a5a8f0ea415
# Thu, 17 Dec 2026 17:53:05 GMT
RUN set -eux; 		apk add --no-cache --virtual .fetch-deps gnupg; 		mkdir -p /usr/src; 	cd /usr/src; 		curl -fsSL -o php.tar.xz "$PHP_URL"; 		if [ -n "$PHP_SHA256" ]; then 		echo "$PHP_SHA256 *php.tar.xz" | sha256sum -c -; 	fi; 		curl -fsSL -o php.tar.xz.asc "$PHP_ASC_URL"; 	export GNUPGHOME="$(mktemp -d)"; 	for key in $GPG_KEYS; do 		gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	done; 	gpg --batch --verify php.tar.xz.asc php.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		apk del --no-network .fetch-deps # buildkit
# Thu, 17 Dec 2026 17:53:06 GMT
COPY docker-php-source /usr/local/bin/ # buildkit
# Thu, 17 Dec 2026 17:59:19 GMT
RUN set -eux; 	apk add --no-cache --virtual .build-deps 		$PHPIZE_DEPS 		argon2-dev 		coreutils 		curl-dev 		gnu-libiconv-dev 		libsodium-dev 		libxml2-dev 		linux-headers 		oniguruma-dev 		openssl-dev 		readline-dev 		sqlite-dev 	; 		rm -vf /usr/include/iconv.h; 		export 		CFLAGS="$PHP_CFLAGS" 		CPPFLAGS="$PHP_CPPFLAGS" 		LDFLAGS="$PHP_LDFLAGS" 		PHP_BUILD_PROVIDER='https://github.com/docker-library/php' 		PHP_UNAME='Linux - Docker' 	; 	docker-php-source extract; 	cd /usr/src/php; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		'i686-linux-'*) 			export 				CFLAGS="$CFLAGS -msse2 -mfpmath=sse" 				CPPFLAGS="$CPPFLAGS -msse2 -mfpmath=sse" 			; 			;; 	esac; 	test "$PHP_INI_DIR" != "${PHP_INI_DIR%/php}"; 	./configure 		--build="$gnuArch" 		--sysconfdir="${PHP_INI_DIR%/php}" 		--with-config-file-path="$PHP_INI_DIR" 		--with-config-file-scan-dir="$PHP_INI_DIR/conf.d" 				--enable-option-checking=fatal 				--with-mhash 				--with-pic 				--enable-mbstring 		--enable-mysqlnd 		--with-password-argon2 		--with-sodium=shared 		--with-pdo-sqlite=/usr 		--with-sqlite3=/usr 				--with-curl 		--with-iconv=/usr 		--with-openssl 		--with-readline 		--with-zlib 				--disable-phpdbg 				--with-pear 						--disable-cgi 				--enable-fpm 		--with-fpm-user=www-data 		--with-fpm-group=www-data 	; 	make -j "$(nproc)"; 	find -type f -name '*.a' -delete; 	make install; 	find 		/usr/local 		-type f 		-perm '/0111' 		-exec sh -euxc ' 			strip --strip-all "$@" || : 		' -- '{}' + 	; 	make clean; 		cp -v php.ini-* "$PHP_INI_DIR/"; 		cd /; 	docker-php-source delete; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-cache $runDeps; 		apk del --no-network .build-deps; 		pecl update-channels; 	rm -rf /tmp/pear ~/.pearrc; 		php --version # buildkit
# Thu, 17 Dec 2026 17:59:19 GMT
COPY docker-php-ext-* docker-php-entrypoint /usr/local/bin/ # buildkit
# Thu, 17 Dec 2026 17:59:21 GMT
RUN docker-php-ext-enable opcache # buildkit
# Thu, 17 Dec 2026 17:59:25 GMT
RUN docker-php-ext-enable sodium # buildkit
# Thu, 17 Dec 2026 17:59:25 GMT
ENTRYPOINT ["docker-php-entrypoint"]
# Thu, 17 Dec 2026 17:59:26 GMT
WORKDIR /var/www/html
# Thu, 17 Dec 2026 17:59:26 GMT
RUN set -eux; 	cd "${PHP_INI_DIR%/php}"; 		cp -v php-fpm.conf.default php-fpm.conf; 	cp -v php-fpm.d/www.conf.default php-fpm.d/www.conf; 		grep -E '^listen = 127.0.0.1:9000' php-fpm.d/www.conf; 	sed -ri 's/^(listen = 127.0.0.1:9000)/;\1/' php-fpm.d/www.conf; 	grep -E '^;listen = 127.0.0.1:9000' php-fpm.d/www.conf; 		{ 		echo '[global]'; 		echo 'error_log = /proc/self/fd/2'; 		echo; echo '; https://github.com/docker-library/php/pull/725#issuecomment-443540114'; echo 'log_limit = 8192'; 		echo; 		echo '[www]'; 		echo '; php-fpm closes STDOUT on startup, so sending logs to /proc/self/fd/1 does not work.'; 		echo '; https://bugs.php.net/bug.php?id=73886'; 		echo 'access.log = /proc/self/fd/2'; 		echo; 		echo 'clear_env = no'; 		echo; 		echo '; Ensure worker stdout and stderr are sent to the main error log.'; 		echo 'catch_workers_output = yes'; 		echo 'decorate_workers_output = no'; 		echo; 		echo '; default listen address for easy override in later php-fpm.d/*.conf files'; 		echo 'listen = 9000'; 	} | tee php-fpm.d/docker.conf; 	{ 		echo '[global]'; 		echo 'daemonize = no'; 		echo; 		echo '; the [www] ini section below is for backwards compatibility and will be removed in 8.6+'; 		echo '[www]'; 	} | tee php-fpm.d/zz-docker.conf; 	mkdir -p "$PHP_INI_DIR/conf.d"; 	{ 		echo '; https://github.com/docker-library/php/issues/878#issuecomment-938595965'; 		echo 'fastcgi.logging = Off'; 	} > "$PHP_INI_DIR/conf.d/docker-fpm.ini" # buildkit
# Thu, 17 Dec 2026 17:59:26 GMT
STOPSIGNAL SIGQUIT
# Thu, 17 Dec 2026 17:59:26 GMT
EXPOSE map[9000/tcp:{}]
# Thu, 17 Dec 2026 17:59:26 GMT
CMD ["php-fpm"]
# Sat, 26 Dec 2026 23:00:00 GMT
RUN set -eux; 		apk add --no-cache 		git 		imagemagick 		python3 	; # buildkit
# Sat, 26 Dec 2026 23:01:36 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		$PHPIZE_DEPS 		icu-dev 		lua5.1-dev 		oniguruma-dev 		unzip 	; 		docker-php-ext-install -j "$(nproc)" 		calendar 		intl 		mbstring 		mysqli 		opcache 	; 		curl -fsSL https://github.com/php/pie/releases/download/1.6.1/pie.phar -o /tmp/pie.phar; 	echo 'e99400532e25cd3b65cb7b6688df93c9296a689f01bb0a4471869a3cbbac83ba /tmp/pie.phar' | sha256sum -c -;                 php /tmp/pie.phar install --no-cache                 apcu/apcu:5.2.0                 wikimedia/luasandbox:4.1.4;         rm -f /tmp/pie.phar; 	docker-php-ext-enable 		apcu 		luasandbox 	; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local/lib/php/extensions 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .mediawiki-phpext-rundeps $runDeps; 	apk del --no-network .build-deps # buildkit
# Sat, 26 Dec 2026 23:01:36 GMT
RUN { 		echo 'opcache.memory_consumption=128'; 		echo 'opcache.interned_strings_buffer=8'; 		echo 'opcache.max_accelerated_files=4000'; 		echo 'opcache.revalidate_freq=60'; 		echo 'opcache.fast_shutdown=1'; 	} > /usr/local/etc/php/conf.d/opcache-recommended.ini # buildkit
# Sat, 26 Dec 2026 23:01:37 GMT
RUN set -eux; 	mkdir -p /var/www/data; 	chown -R www-data:www-data /var/www/data # buildkit
# Sat, 26 Dec 2026 23:02:04 GMT
ENV MEDIAWIKI_MAJOR_VERSION=1.47
# Sat, 26 Dec 2026 23:02:04 GMT
ENV MEDIAWIKI_VERSION=1.47.2
# Sat, 26 Dec 2026 23:02:04 GMT
RUN set -eux; 	apk add --no-cache --virtual .fetch-deps 		bzip2 		gnupg 	; 		curl -fSL "https://releases.wikimedia.org/mediawiki/${MEDIAWIKI_MAJOR_VERSION}/mediawiki-${MEDIAWIKI_VERSION}.tar.gz" -o mediawiki.tar.gz; 	curl -fSL "https://releases.wikimedia.org/mediawiki/${MEDIAWIKI_MAJOR_VERSION}/mediawiki-${MEDIAWIKI_VERSION}.tar.gz.sig" -o mediawiki.tar.gz.sig; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 		D7D6767D135A514BEB86E9BA75682B08E8A3FEC4 		441276E9CCD15F44F6D97D18C119E1A64D70938E 		F7F780D82EBFB8A56556E7EE82403E59F9F8CD79 		1D98867E82982C8FE0ABC25F9B69B3109D3BB7B0 		E059C034E7A430583C252F4AA8F734246D73B586 		28F0A2111D0356C957F216D37633A61EAF85FFF4 		7759DE19A22260232F251342FC4D45E75D14112B 		F64EBF5F20996AB514F198A873F146FECF9D333C 		8BDE2BFEFA6A7C45C3DE3938752BB44798547827 	; 	gpg --batch --verify mediawiki.tar.gz.sig mediawiki.tar.gz; 	tar -x --strip-components=1 -f mediawiki.tar.gz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" mediawiki.tar.gz.sig mediawiki.tar.gz; 	chown -R www-data:www-data extensions skins cache images; 		apk del --no-network .fetch-deps # buildkit
# Sat, 26 Dec 2026 23:02:04 GMT
CMD ["php-fpm"]
```

-	Layers:
	-	`sha256:7d45215827e4f54f84a7b15819e1a0c24cf6f91b8a64460e75da22a804d96ed4`  
		Last Modified: Wed, 16 Dec 2026 01:26:47 GMT  
		Size: 3.8 MB (3838581 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f8a89ac158844a5dadc17327f550a80bce79b123e5baf22dfaeb906e273c6b83`  
		Last Modified: Wed, 16 Dec 2026 02:37:07 GMT  
		Size: 3.7 MB (3658461 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:db0c8172de3f007b0785eb69fb9dcc4e859c4c75eae330f3a8231cbb83cd4573`  
		Last Modified: Wed, 16 Dec 2026 02:37:07 GMT  
		Size: 942.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5fa50028ab23ea982d53e4a7c588a58fe570ff2593538d8f03adc4a25f12d19c`  
		Last Modified: Wed, 16 Dec 2026 02:37:07 GMT  
		Size: 222.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98991e3bcc84e622fb63940b7f2272f92faa295a2087b809008a86b29e3ba276`  
		Last Modified: Thu, 17 Dec 2026 17:58:15 GMT  
		Size: 12.7 MB (12724818 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0aecf9e5be017f733b16e847252f85f64eae1962513972e59cd09b3a4c4acc9d`  
		Last Modified: Thu, 17 Dec 2026 17:58:14 GMT  
		Size: 494.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6f6cae89194854b513355c4848477fee46ad844f44dcba536d1bfca06022beba`  
		Last Modified: Thu, 17 Dec 2026 17:59:44 GMT  
		Size: 14.1 MB (14059532 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8d91c699e56e6b960dd5e1bbbaddfb736af8fd143ab8fcee044b8c78bb3e381a`  
		Last Modified: Thu, 17 Dec 2026 17:59:43 GMT  
		Size: 2.5 KB (2451 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0423d52ae74772cc892a59f23ddc0105b7ab1358833c0b7215c94f63ed0d824f`  
		Last Modified: Thu, 17 Dec 2026 17:59:43 GMT  
		Size: 22.2 KB (22211 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:866177e70d1ef2fecb53f1758495b3959c1b8f9304ccaf443d83aa07f7f24961`  
		Last Modified: Thu, 17 Dec 2026 17:59:43 GMT  
		Size: 22.2 KB (22226 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fe5cc72fd556dcd06ae289b36cb1754b9d1ed7eec5492f1864a39c1a5c9554b0`  
		Last Modified: Thu, 17 Dec 2026 17:59:45 GMT  
		Size: 9.3 KB (9251 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b7d29f8ea76447f6840d53dc44ef17312ddf3a5c6e42901870c844604e41b39c`  
		Last Modified: Sat, 26 Dec 2026 23:02:44 GMT  
		Size: 29.8 MB (29823557 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:571896c7115b2e465f8576299c015409024112940544a294a6fcb2c1eb24a846`  
		Last Modified: Sat, 26 Dec 2026 23:02:43 GMT  
		Size: 4.9 MB (4927419 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3667a4bb593b899c63282b5995e7e5e0e7368b12fbc5dbd5d70c3d585761f08c`  
		Last Modified: Sat, 26 Dec 2026 23:02:43 GMT  
		Size: 323.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:36b37f2aeab37c6ca26507f126f4bf4fec556e60259dff4f02fef07096ef032c`  
		Last Modified: Sat, 26 Dec 2026 23:02:43 GMT  
		Size: 140.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fe22cd335a57fd428b9ee519bebeb7fdc3459e2d92ef2345d26d3b991e2e81f8`  
		Last Modified: Sat, 26 Dec 2026 23:02:47 GMT  
		Size: 107.2 MB (107154969 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mediawiki:stable-fpm-alpine` - unknown; unknown

```console
$ docker pull mediawiki@sha256:28c855656e53824f5340511d43649403a39582c53dab4599ad14baf97d525482
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **35.5 KB (35544 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:94b4d22b842b04f55463ebd0fd5e76aa2cb01992196e3059367dca848332c8ad`

```dockerfile
```

-	Layers:
	-	`sha256:85850cdaa364fe83114167d564038864512c2419dfbb4934f872d45f74e56d96`  
		Last Modified: Sat, 26 Dec 2026 23:02:42 GMT  
		Size: 35.5 KB (35544 bytes)  
		MIME: application/vnd.in-toto+json
