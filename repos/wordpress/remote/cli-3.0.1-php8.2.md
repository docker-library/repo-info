## `wordpress:cli-3.0.1-php8.2`

```console
$ docker pull wordpress@sha256:bfab5716801f58450a2eac216df393e21a00f3ff7f9253f535b5ea037f7e8deb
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

### `wordpress:cli-3.0.1-php8.2` - linux; amd64

```console
$ docker pull wordpress@sha256:9483195e3da75e8f6ae610e5f2c40f337476dec98b95766ab905e845dcafc860
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **68.7 MB (68689274 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bdf1e745899c1c751d1fa791e88510cfd57edcb181771066df627cfe79347d1e`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["wp","shell"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:48 GMT
ADD alpine-minirootfs-3.25.1-x86_64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:48 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:15:02 GMT
ENV PHPIZE_DEPS=autoconf 		dpkg-dev dpkg 		file 		g++ 		gcc 		libc-dev 		make 		pkgconf 		re2c
# Wed, 16 Dec 2026 02:15:02 GMT
RUN apk add --no-cache 		ca-certificates 		curl 		openssl 		tar 		xz # buildkit
# Wed, 16 Dec 2026 02:15:02 GMT
RUN set -eux; 	adduser -u 82 -D -S -G www-data www-data # buildkit
# Wed, 16 Dec 2026 02:15:02 GMT
ENV PHP_INI_DIR=/usr/local/etc/php
# Wed, 16 Dec 2026 02:15:02 GMT
RUN set -eux; 	mkdir -p "$PHP_INI_DIR/conf.d"; 	[ ! -d /var/www/html ]; 	mkdir -p /var/www/html; 	chown www-data:www-data /var/www/html; 	chmod 1777 /var/www/html # buildkit
# Wed, 16 Dec 2026 02:15:02 GMT
ENV PHP_CFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Wed, 16 Dec 2026 02:15:02 GMT
ENV PHP_CPPFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Wed, 16 Dec 2026 02:15:02 GMT
ENV PHP_LDFLAGS=-Wl,-O1 -pie
# Wed, 16 Dec 2026 02:15:02 GMT
ENV GPG_KEYS=39B641343D8C104B2B146DC3F9C39DC0B9698544 E60913E4DF209907D8E30D96659A97C9CF2A795A 1198C0117593497A5EC5C199286AF1F9897469DC
# Wed, 16 Dec 2026 02:15:02 GMT
ENV PHP_VERSION=8.2.36
# Wed, 16 Dec 2026 02:15:02 GMT
ENV PHP_URL=https://www.php.net/distributions/php-8.2.36.tar.xz PHP_ASC_URL=https://www.php.net/distributions/php-8.2.36.tar.xz.asc
# Wed, 16 Dec 2026 02:15:02 GMT
ENV PHP_SHA256=df50a00d2b453096608bf2bd98a9fab9a3df8678a77b93011b65c3cfe9a018fa
# Wed, 16 Dec 2026 02:21:48 GMT
RUN set -eux; 		apk add --no-cache --virtual .fetch-deps gnupg; 		mkdir -p /usr/src; 	cd /usr/src; 		curl -fsSL -o php.tar.xz "$PHP_URL"; 		if [ -n "$PHP_SHA256" ]; then 		echo "$PHP_SHA256 *php.tar.xz" | sha256sum -c -; 	fi; 		curl -fsSL -o php.tar.xz.asc "$PHP_ASC_URL"; 	export GNUPGHOME="$(mktemp -d)"; 	for key in $GPG_KEYS; do 		gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	done; 	gpg --batch --verify php.tar.xz.asc php.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		apk del --no-network .fetch-deps # buildkit
# Wed, 16 Dec 2026 02:21:48 GMT
COPY docker-php-source /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 02:24:25 GMT
RUN set -eux; 	apk add --no-cache --virtual .build-deps 		$PHPIZE_DEPS 		argon2-dev 		coreutils 		curl-dev 		gnu-libiconv-dev 		libsodium-dev 		libxml2-dev 		linux-headers 		oniguruma-dev 		openssl-dev 		readline-dev 		sqlite-dev 	; 		rm -vf /usr/include/iconv.h; 		export 		CFLAGS="$PHP_CFLAGS" 		CPPFLAGS="$PHP_CPPFLAGS" 		LDFLAGS="$PHP_LDFLAGS" 		PHP_BUILD_PROVIDER='https://github.com/docker-library/php' 		PHP_UNAME='Linux - Docker' 	; 	docker-php-source extract; 	cd /usr/src/php; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		'i686-linux-'*) 			export 				CFLAGS="$CFLAGS -msse2 -mfpmath=sse" 				CPPFLAGS="$CPPFLAGS -msse2 -mfpmath=sse" 			; 			;; 	esac; 	test "$PHP_INI_DIR" != "${PHP_INI_DIR%/php}"; 	./configure 		--build="$gnuArch" 		--sysconfdir="${PHP_INI_DIR%/php}" 		--with-config-file-path="$PHP_INI_DIR" 		--with-config-file-scan-dir="$PHP_INI_DIR/conf.d" 				--enable-option-checking=fatal 				--with-mhash 				--with-pic 				--enable-mbstring 		--enable-mysqlnd 		--with-password-argon2 		--with-sodium=shared 		--with-pdo-sqlite=/usr 		--with-sqlite3=/usr 				--with-curl 		--with-iconv=/usr 		--with-openssl 		--with-readline 		--with-zlib 				--enable-phpdbg 		--enable-phpdbg-readline 				--with-pear 				$(test "$gnuArch" = 'riscv64-linux-musl' && echo '--without-pcre-jit') 	; 	make -j "$(nproc)"; 	find -type f -name '*.a' -delete; 	make install; 	find 		/usr/local 		-type f 		-perm '/0111' 		-exec sh -euxc ' 			strip --strip-all "$@" || : 		' -- '{}' + 	; 	make clean; 		cp -v php.ini-* "$PHP_INI_DIR/"; 		cd /; 	docker-php-source delete; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-cache $runDeps; 		apk del --no-network .build-deps; 		pecl update-channels; 	rm -rf /tmp/pear ~/.pearrc; 		php --version # buildkit
# Wed, 16 Dec 2026 02:24:25 GMT
COPY docker-php-ext-* docker-php-entrypoint /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 02:24:26 GMT
RUN docker-php-ext-enable opcache # buildkit
# Wed, 16 Dec 2026 02:24:26 GMT
RUN docker-php-ext-enable sodium # buildkit
# Wed, 16 Dec 2026 02:24:26 GMT
ENTRYPOINT ["docker-php-entrypoint"]
# Wed, 16 Dec 2026 02:24:26 GMT
CMD ["php" "-a"]
# Wed, 16 Dec 2026 03:15:35 GMT
RUN apk add --no-cache 		bash 		less 		mysql-client # buildkit
# Wed, 16 Dec 2026 03:15:35 GMT
RUN set -ex; 	mkdir -p /var/www/html; 	chown -R www-data:www-data /var/www/html # buildkit
# Wed, 16 Dec 2026 03:15:35 GMT
WORKDIR /var/www/html
# Wed, 16 Dec 2026 03:16:21 GMT
RUN set -ex; 		apk add --no-cache --virtual .build-deps 		$PHPIZE_DEPS 		freetype-dev 		icu-dev 		imagemagick-dev libheif-dev 		libavif-dev 		libjpeg-turbo-dev 		libpng-dev 		libwebp-dev 		libzip-dev 	; 		docker-php-ext-configure gd 		--with-avif 		--with-freetype 		--with-jpeg 		--with-webp 	; 	docker-php-ext-install -j "$(nproc)" 		bcmath 		exif 		gd 		intl 		mysqli 		zip 	; 	pecl install imagick-3.8.1; 	docker-php-ext-enable imagick; 	rm -r /tmp/pear; 		out="$(php -r 'exit(0);')"; 	[ -z "$out" ]; 	err="$(php -r 'exit(0);' 3>&1 1>&2 2>&3)"; 	[ -z "$err" ]; 		extDir="$(php -r 'echo ini_get("extension_dir");')"; 	[ -d "$extDir" ]; 	runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive "$extDir" 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .wordpress-phpexts-rundeps $runDeps; 	apk del --no-network .build-deps; 		! { ldd "$extDir"/*.so | grep 'not found'; }; 	err="$(php --version 3>&1 1>&2 2>&3)"; 	[ -z "$err" ] # buildkit
# Wed, 16 Dec 2026 03:16:21 GMT
RUN set -eux; 	{ 		echo 'error_reporting = E_ERROR | E_WARNING | E_PARSE | E_CORE_ERROR | E_CORE_WARNING | E_COMPILE_ERROR | E_COMPILE_WARNING | E_RECOVERABLE_ERROR'; 		echo 'display_errors = Off'; 		echo 'display_startup_errors = Off'; 		echo 'log_errors = On'; 		echo 'error_log = /dev/stderr'; 		echo 'log_errors_max_len = 1024'; 		echo 'ignore_repeated_errors = On'; 		echo 'ignore_repeated_source = Off'; 		echo 'html_errors = Off'; 	} > "$PHP_INI_DIR/conf.d/error-logging.ini" # buildkit
# Wed, 16 Dec 2026 03:16:23 GMT
ENV WORDPRESS_CLI_GPG_KEY=63AF7AA15067C05616FDDD88A3A2E8F226F0BC06
# Wed, 16 Dec 2026 03:16:23 GMT
ENV WORDPRESS_CLI_VERSION=3.0.1
# Wed, 16 Dec 2026 03:16:23 GMT
ENV WORDPRESS_CLI_SHA512=1483f4d6e463633adf961044b8dee3d231e74a5b44351cc37705ae42d48314262bd8f026218347211fab8b515d270f678d9665b97359de90c050403c70b6b66d
# Wed, 16 Dec 2026 03:16:23 GMT
RUN set -ex; 		apk add --no-cache --virtual .fetch-deps 		gnupg 	; 		curl -o /usr/local/bin/wp.gpg -fL "https://github.com/wp-cli/wp-cli/releases/download/v${WORDPRESS_CLI_VERSION}/wp-cli-${WORDPRESS_CLI_VERSION}.phar.gpg"; 		GNUPGHOME="$(mktemp -d)"; export GNUPGHOME; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$WORDPRESS_CLI_GPG_KEY"; 	gpg --batch --decrypt --output /usr/local/bin/wp /usr/local/bin/wp.gpg; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/wp.gpg; unset GNUPGHOME; 		echo "$WORDPRESS_CLI_SHA512 */usr/local/bin/wp" | sha512sum -c -; 	chmod +x /usr/local/bin/wp; 		apk del --no-network .fetch-deps; 		wp --allow-root --version # buildkit
# Wed, 16 Dec 2026 03:16:23 GMT
VOLUME [/var/www/html]
# Wed, 16 Dec 2026 03:16:23 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 03:16:23 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 03:16:23 GMT
USER www-data
# Wed, 16 Dec 2026 03:16:23 GMT
CMD ["wp" "shell"]
```

-	Layers:
	-	`sha256:da0a1c98e295b19bf90c5840431e659b00b7b814a34fb0f154b38040131cf2a1`  
		Last Modified: Wed, 16 Dec 2026 01:13:55 GMT  
		Size: 3.9 MB (3873817 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5a47e0e478857b7c45ec3a7a013bfc9baee9f7a4b22b7b399088f760e3c00742`  
		Last Modified: Wed, 16 Dec 2026 02:18:14 GMT  
		Size: 3.5 MB (3477603 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c08eb52b92a613fc013f9d17ae23ecdd1ae27abc4063617d53fab0cb4617cb3c`  
		Last Modified: Wed, 16 Dec 2026 02:18:14 GMT  
		Size: 946.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:28d14b7a8a8752b5aecee823c211af54433919a766e99437059d191b47dbdfb6`  
		Last Modified: Wed, 16 Dec 2026 02:18:14 GMT  
		Size: 215.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6c39c2519460e07282deaec16a0dd5244d6a3cf647f1f1ad954ea9bd9105a81f`  
		Last Modified: Wed, 16 Dec 2026 02:24:34 GMT  
		Size: 12.3 MB (12252965 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b087b89c80f8c8ffa0802f26c6af2974a95cd54ccb4116200b529b23371f1a2c`  
		Last Modified: Wed, 16 Dec 2026 02:24:34 GMT  
		Size: 489.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:751e50c51504568154a631b7791c6cc4f6901bc053607a81185f37539938b52d`  
		Last Modified: Wed, 16 Dec 2026 02:24:34 GMT  
		Size: 17.3 MB (17334248 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:10a0638439eb30adf8cf9f78a1f09578bc976940e7b8169ede4f7b0cdcb4e116`  
		Last Modified: Wed, 16 Dec 2026 02:24:34 GMT  
		Size: 2.4 KB (2445 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:556d13212e1c0de4ed8a5956f94103e6822e3d0d56ec0b45de610ff064a7b849`  
		Last Modified: Wed, 16 Dec 2026 02:24:35 GMT  
		Size: 22.4 KB (22372 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:602b5e500581e63ef1f8f37693ee2c8063d3e7defcbc56ad7f925369741022cf`  
		Last Modified: Wed, 16 Dec 2026 02:24:35 GMT  
		Size: 22.4 KB (22377 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:050a7d77447dcd792257dc5ffda89fc6dba701437770601cb97662e9fde44c47`  
		Last Modified: Wed, 16 Dec 2026 03:16:34 GMT  
		Size: 11.8 MB (11784897 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3fe8dda53dc48a1d6bad2d2fb03effb0757bc67f05d241d4e593e9613ed298b0`  
		Last Modified: Wed, 16 Dec 2026 03:16:34 GMT  
		Size: 18.6 MB (18642063 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2ac3d14332174899f3317e5312039cbc03fd2c9ea37d42e33290190960d12587`  
		Last Modified: Wed, 16 Dec 2026 03:16:34 GMT  
		Size: 387.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2059c6d1377fb65149d6fbb708f70840377ba3ad30a0714a615eca493fcf2518`  
		Last Modified: Wed, 16 Dec 2026 03:16:34 GMT  
		Size: 1.3 MB (1273983 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cd45dd87b6074062d424b5fb9019d2ce9268b8601ef5ed5e8f25453f3b00bc27`  
		Last Modified: Wed, 16 Dec 2026 03:16:35 GMT  
		Size: 403.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `wordpress:cli-3.0.1-php8.2` - unknown; unknown

```console
$ docker pull wordpress@sha256:f538cad35a45b049c292b5756f24491c2ffe63b0851e482c464e5f58a8dee5e0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **697.0 KB (696984 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c6a9b5e54cd10da8be4ecc1d249606ee394e63045d941735b61c3aadbdc73b9c`

```dockerfile
```

-	Layers:
	-	`sha256:a65f135b8712394c91f775ddef087bafd51559bda33811d34d4adfd469726f1d`  
		Last Modified: Wed, 16 Dec 2026 03:16:33 GMT  
		Size: 654.9 KB (654887 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1761a16b7c963507e43b6c49db6089b4e2da10926b2ccdb6efccd321d22ad262`  
		Last Modified: Wed, 16 Dec 2026 03:16:33 GMT  
		Size: 42.1 KB (42097 bytes)  
		MIME: application/vnd.in-toto+json

### `wordpress:cli-3.0.1-php8.2` - linux; arm variant v6

```console
$ docker pull wordpress@sha256:72bd12cf463b7c2a22bc54f7dd0fd83b3742f5795f3d67dfd23dee0035c88da5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **62.9 MB (62903790 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1bc45c226aa9ffe885181cf89cbf7ae88e042912f146ca866529579b57d7e640`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["wp","shell"]`

```dockerfile
# Wed, 16 Dec 2026 01:15:08 GMT
ADD alpine-minirootfs-3.25.1-armhf.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:15:08 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:20:47 GMT
ENV PHPIZE_DEPS=autoconf 		dpkg-dev dpkg 		file 		g++ 		gcc 		libc-dev 		make 		pkgconf 		re2c
# Wed, 16 Dec 2026 02:20:47 GMT
RUN apk add --no-cache 		ca-certificates 		curl 		openssl 		tar 		xz # buildkit
# Wed, 16 Dec 2026 02:20:48 GMT
RUN set -eux; 	adduser -u 82 -D -S -G www-data www-data # buildkit
# Wed, 16 Dec 2026 02:20:48 GMT
ENV PHP_INI_DIR=/usr/local/etc/php
# Wed, 16 Dec 2026 02:20:48 GMT
RUN set -eux; 	mkdir -p "$PHP_INI_DIR/conf.d"; 	[ ! -d /var/www/html ]; 	mkdir -p /var/www/html; 	chown www-data:www-data /var/www/html; 	chmod 1777 /var/www/html # buildkit
# Wed, 16 Dec 2026 02:20:48 GMT
ENV PHP_CFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Wed, 16 Dec 2026 02:20:48 GMT
ENV PHP_CPPFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Wed, 16 Dec 2026 02:20:48 GMT
ENV PHP_LDFLAGS=-Wl,-O1 -pie
# Wed, 16 Dec 2026 02:20:48 GMT
ENV GPG_KEYS=39B641343D8C104B2B146DC3F9C39DC0B9698544 E60913E4DF209907D8E30D96659A97C9CF2A795A 1198C0117593497A5EC5C199286AF1F9897469DC
# Wed, 16 Dec 2026 02:20:48 GMT
ENV PHP_VERSION=8.2.36
# Wed, 16 Dec 2026 02:20:48 GMT
ENV PHP_URL=https://www.php.net/distributions/php-8.2.36.tar.xz PHP_ASC_URL=https://www.php.net/distributions/php-8.2.36.tar.xz.asc
# Wed, 16 Dec 2026 02:20:48 GMT
ENV PHP_SHA256=df50a00d2b453096608bf2bd98a9fab9a3df8678a77b93011b65c3cfe9a018fa
# Wed, 16 Dec 2026 02:31:10 GMT
RUN set -eux; 		apk add --no-cache --virtual .fetch-deps gnupg; 		mkdir -p /usr/src; 	cd /usr/src; 		curl -fsSL -o php.tar.xz "$PHP_URL"; 		if [ -n "$PHP_SHA256" ]; then 		echo "$PHP_SHA256 *php.tar.xz" | sha256sum -c -; 	fi; 		curl -fsSL -o php.tar.xz.asc "$PHP_ASC_URL"; 	export GNUPGHOME="$(mktemp -d)"; 	for key in $GPG_KEYS; do 		gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	done; 	gpg --batch --verify php.tar.xz.asc php.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		apk del --no-network .fetch-deps # buildkit
# Wed, 16 Dec 2026 02:31:10 GMT
COPY docker-php-source /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 02:33:57 GMT
RUN set -eux; 	apk add --no-cache --virtual .build-deps 		$PHPIZE_DEPS 		argon2-dev 		coreutils 		curl-dev 		gnu-libiconv-dev 		libsodium-dev 		libxml2-dev 		linux-headers 		oniguruma-dev 		openssl-dev 		readline-dev 		sqlite-dev 	; 		rm -vf /usr/include/iconv.h; 		export 		CFLAGS="$PHP_CFLAGS" 		CPPFLAGS="$PHP_CPPFLAGS" 		LDFLAGS="$PHP_LDFLAGS" 		PHP_BUILD_PROVIDER='https://github.com/docker-library/php' 		PHP_UNAME='Linux - Docker' 	; 	docker-php-source extract; 	cd /usr/src/php; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		'i686-linux-'*) 			export 				CFLAGS="$CFLAGS -msse2 -mfpmath=sse" 				CPPFLAGS="$CPPFLAGS -msse2 -mfpmath=sse" 			; 			;; 	esac; 	test "$PHP_INI_DIR" != "${PHP_INI_DIR%/php}"; 	./configure 		--build="$gnuArch" 		--sysconfdir="${PHP_INI_DIR%/php}" 		--with-config-file-path="$PHP_INI_DIR" 		--with-config-file-scan-dir="$PHP_INI_DIR/conf.d" 				--enable-option-checking=fatal 				--with-mhash 				--with-pic 				--enable-mbstring 		--enable-mysqlnd 		--with-password-argon2 		--with-sodium=shared 		--with-pdo-sqlite=/usr 		--with-sqlite3=/usr 				--with-curl 		--with-iconv=/usr 		--with-openssl 		--with-readline 		--with-zlib 				--enable-phpdbg 		--enable-phpdbg-readline 				--with-pear 				$(test "$gnuArch" = 'riscv64-linux-musl' && echo '--without-pcre-jit') 	; 	make -j "$(nproc)"; 	find -type f -name '*.a' -delete; 	make install; 	find 		/usr/local 		-type f 		-perm '/0111' 		-exec sh -euxc ' 			strip --strip-all "$@" || : 		' -- '{}' + 	; 	make clean; 		cp -v php.ini-* "$PHP_INI_DIR/"; 		cd /; 	docker-php-source delete; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-cache $runDeps; 		apk del --no-network .build-deps; 		pecl update-channels; 	rm -rf /tmp/pear ~/.pearrc; 		php --version # buildkit
# Wed, 16 Dec 2026 02:33:57 GMT
COPY docker-php-ext-* docker-php-entrypoint /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 02:33:58 GMT
RUN docker-php-ext-enable opcache # buildkit
# Wed, 16 Dec 2026 02:33:58 GMT
RUN docker-php-ext-enable sodium # buildkit
# Wed, 16 Dec 2026 02:33:58 GMT
ENTRYPOINT ["docker-php-entrypoint"]
# Wed, 16 Dec 2026 02:33:58 GMT
CMD ["php" "-a"]
# Wed, 16 Dec 2026 03:19:39 GMT
RUN apk add --no-cache 		bash 		less 		mysql-client # buildkit
# Wed, 16 Dec 2026 03:19:39 GMT
RUN set -ex; 	mkdir -p /var/www/html; 	chown -R www-data:www-data /var/www/html # buildkit
# Wed, 16 Dec 2026 03:19:39 GMT
WORKDIR /var/www/html
# Wed, 16 Dec 2026 03:21:06 GMT
RUN set -ex; 		apk add --no-cache --virtual .build-deps 		$PHPIZE_DEPS 		freetype-dev 		icu-dev 		imagemagick-dev libheif-dev 		libavif-dev 		libjpeg-turbo-dev 		libpng-dev 		libwebp-dev 		libzip-dev 	; 		docker-php-ext-configure gd 		--with-avif 		--with-freetype 		--with-jpeg 		--with-webp 	; 	docker-php-ext-install -j "$(nproc)" 		bcmath 		exif 		gd 		intl 		mysqli 		zip 	; 	pecl install imagick-3.8.1; 	docker-php-ext-enable imagick; 	rm -r /tmp/pear; 		out="$(php -r 'exit(0);')"; 	[ -z "$out" ]; 	err="$(php -r 'exit(0);' 3>&1 1>&2 2>&3)"; 	[ -z "$err" ]; 		extDir="$(php -r 'echo ini_get("extension_dir");')"; 	[ -d "$extDir" ]; 	runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive "$extDir" 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .wordpress-phpexts-rundeps $runDeps; 	apk del --no-network .build-deps; 		! { ldd "$extDir"/*.so | grep 'not found'; }; 	err="$(php --version 3>&1 1>&2 2>&3)"; 	[ -z "$err" ] # buildkit
# Wed, 16 Dec 2026 03:21:07 GMT
RUN set -eux; 	{ 		echo 'error_reporting = E_ERROR | E_WARNING | E_PARSE | E_CORE_ERROR | E_CORE_WARNING | E_COMPILE_ERROR | E_COMPILE_WARNING | E_RECOVERABLE_ERROR'; 		echo 'display_errors = Off'; 		echo 'display_startup_errors = Off'; 		echo 'log_errors = On'; 		echo 'error_log = /dev/stderr'; 		echo 'log_errors_max_len = 1024'; 		echo 'ignore_repeated_errors = On'; 		echo 'ignore_repeated_source = Off'; 		echo 'html_errors = Off'; 	} > "$PHP_INI_DIR/conf.d/error-logging.ini" # buildkit
# Wed, 16 Dec 2026 03:21:10 GMT
ENV WORDPRESS_CLI_GPG_KEY=63AF7AA15067C05616FDDD88A3A2E8F226F0BC06
# Wed, 16 Dec 2026 03:21:10 GMT
ENV WORDPRESS_CLI_VERSION=3.0.1
# Wed, 16 Dec 2026 03:21:10 GMT
ENV WORDPRESS_CLI_SHA512=1483f4d6e463633adf961044b8dee3d231e74a5b44351cc37705ae42d48314262bd8f026218347211fab8b515d270f678d9665b97359de90c050403c70b6b66d
# Wed, 16 Dec 2026 03:21:10 GMT
RUN set -ex; 		apk add --no-cache --virtual .fetch-deps 		gnupg 	; 		curl -o /usr/local/bin/wp.gpg -fL "https://github.com/wp-cli/wp-cli/releases/download/v${WORDPRESS_CLI_VERSION}/wp-cli-${WORDPRESS_CLI_VERSION}.phar.gpg"; 		GNUPGHOME="$(mktemp -d)"; export GNUPGHOME; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$WORDPRESS_CLI_GPG_KEY"; 	gpg --batch --decrypt --output /usr/local/bin/wp /usr/local/bin/wp.gpg; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/wp.gpg; unset GNUPGHOME; 		echo "$WORDPRESS_CLI_SHA512 */usr/local/bin/wp" | sha512sum -c -; 	chmod +x /usr/local/bin/wp; 		apk del --no-network .fetch-deps; 		wp --allow-root --version # buildkit
# Wed, 16 Dec 2026 03:21:10 GMT
VOLUME [/var/www/html]
# Wed, 16 Dec 2026 03:21:10 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 03:21:10 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 03:21:10 GMT
USER www-data
# Wed, 16 Dec 2026 03:21:10 GMT
CMD ["wp" "shell"]
```

-	Layers:
	-	`sha256:c01322409eab2e036e8646c236c2b9a2f9ab5dd6882d3c5a42b5ba01899ce7f0`  
		Last Modified: Wed, 16 Dec 2026 01:15:12 GMT  
		Size: 3.6 MB (3579435 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1d9b37314307a1a4d21d456808a0d7a9fa5959efe88fe56914d76eb99b1b412c`  
		Last Modified: Wed, 16 Dec 2026 02:34:04 GMT  
		Size: 3.4 MB (3440243 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:30901db7a75df0bfba7218454ac7dd5e4eb83e6e5b25a1f05e0b264f9ebd79b4`  
		Last Modified: Wed, 16 Dec 2026 02:34:04 GMT  
		Size: 941.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:27e8be29aec5f87758b44f77f56500c9441e80b6fc05e0f969231b059c6289b0`  
		Last Modified: Wed, 16 Dec 2026 02:34:04 GMT  
		Size: 222.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5d6f426d9edb8515b930d3a5fd4b1f9f750a9c635044609f4acc37f82fbeee72`  
		Last Modified: Wed, 16 Dec 2026 02:34:04 GMT  
		Size: 12.3 MB (12252975 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8db1c25899d0914bdf913af890530cf67654cbf43f03a06190cf709caa3552c9`  
		Last Modified: Wed, 16 Dec 2026 02:34:05 GMT  
		Size: 487.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7858014145fc63ca0d8f1f857601bff8976bfe0c5d8434c0a10937f75c6b1e1f`  
		Last Modified: Wed, 16 Dec 2026 02:34:05 GMT  
		Size: 15.7 MB (15744662 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:57e6fad9e2411db3d51caff760abcccdebe49cbb346abf0f3a92f37694951c22`  
		Last Modified: Wed, 16 Dec 2026 02:34:05 GMT  
		Size: 2.4 KB (2449 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:78a57957c774559b37860a335d596febf8ba5b0ca6298ba348e93520ef40e755`  
		Last Modified: Wed, 16 Dec 2026 02:34:06 GMT  
		Size: 22.2 KB (22159 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f394e1e1c6cd20f1fe5e23f589c940ac9764f26d1de7127eee8027deb6d5fa9d`  
		Last Modified: Wed, 16 Dec 2026 02:34:06 GMT  
		Size: 22.2 KB (22170 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:43b6b965d9d412a8d77483e827430e36da6b4484ca85ef32e91cff323d8376f5`  
		Last Modified: Wed, 16 Dec 2026 03:21:15 GMT  
		Size: 11.4 MB (11379412 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ef0bc0c1e017416799f6c91f206edf09e669193919b9dbe5f5fa5215f93c95df`  
		Last Modified: Wed, 16 Dec 2026 03:21:15 GMT  
		Size: 15.2 MB (15183810 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6ca250b1125030953ccbcaa8c8bf8da518ed21c4971ed29bc1de36a682f8871d`  
		Last Modified: Wed, 16 Dec 2026 03:21:15 GMT  
		Size: 390.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7c7ee2982ba22b25a84ea90512fdbd02079cad8eacc052beb730c751e4587d7c`  
		Last Modified: Wed, 16 Dec 2026 03:21:15 GMT  
		Size: 1.3 MB (1273965 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f6a7523ecc251782b5748c742330437a7d906c811b407e8a6b9b21b590b2ff42`  
		Last Modified: Wed, 16 Dec 2026 03:21:16 GMT  
		Size: 406.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `wordpress:cli-3.0.1-php8.2` - unknown; unknown

```console
$ docker pull wordpress@sha256:bd5a7c38111b5260b50400bc48b71bb157e6ee6163161882198444fbc4655535
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **42.0 KB (42014 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2fede9b162d813deffccf4abf6a52be82b1143657597d7a4182ca4e445fd5cef`

```dockerfile
```

-	Layers:
	-	`sha256:6557e63992650d798f4b89774c7d85ea07585c4e0b82f1082e3e162bcba1c909`  
		Last Modified: Wed, 16 Dec 2026 03:21:15 GMT  
		Size: 42.0 KB (42014 bytes)  
		MIME: application/vnd.in-toto+json

### `wordpress:cli-3.0.1-php8.2` - linux; arm variant v7

```console
$ docker pull wordpress@sha256:7dda94e35084b9c4b620e7a178d7a5bad015dddbd388d57bde714a49e16d94bd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **61.6 MB (61626830 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:880b4d03bac8e03ab2b673982782701a1f273a1ae7d4b76d57df76b47f4b024f`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["wp","shell"]`

```dockerfile
# Wed, 16 Dec 2026 01:25:59 GMT
ADD alpine-minirootfs-3.25.1-armv7.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:25:59 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:18:50 GMT
ENV PHPIZE_DEPS=autoconf 		dpkg-dev dpkg 		file 		g++ 		gcc 		libc-dev 		make 		pkgconf 		re2c
# Wed, 16 Dec 2026 02:18:50 GMT
RUN apk add --no-cache 		ca-certificates 		curl 		openssl 		tar 		xz # buildkit
# Wed, 16 Dec 2026 02:18:50 GMT
RUN set -eux; 	adduser -u 82 -D -S -G www-data www-data # buildkit
# Wed, 16 Dec 2026 02:18:50 GMT
ENV PHP_INI_DIR=/usr/local/etc/php
# Wed, 16 Dec 2026 02:18:50 GMT
RUN set -eux; 	mkdir -p "$PHP_INI_DIR/conf.d"; 	[ ! -d /var/www/html ]; 	mkdir -p /var/www/html; 	chown www-data:www-data /var/www/html; 	chmod 1777 /var/www/html # buildkit
# Wed, 16 Dec 2026 02:18:50 GMT
ENV PHP_CFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Wed, 16 Dec 2026 02:18:50 GMT
ENV PHP_CPPFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Wed, 16 Dec 2026 02:18:50 GMT
ENV PHP_LDFLAGS=-Wl,-O1 -pie
# Wed, 16 Dec 2026 02:18:50 GMT
ENV GPG_KEYS=39B641343D8C104B2B146DC3F9C39DC0B9698544 E60913E4DF209907D8E30D96659A97C9CF2A795A 1198C0117593497A5EC5C199286AF1F9897469DC
# Wed, 16 Dec 2026 02:18:50 GMT
ENV PHP_VERSION=8.2.36
# Wed, 16 Dec 2026 02:18:50 GMT
ENV PHP_URL=https://www.php.net/distributions/php-8.2.36.tar.xz PHP_ASC_URL=https://www.php.net/distributions/php-8.2.36.tar.xz.asc
# Wed, 16 Dec 2026 02:18:50 GMT
ENV PHP_SHA256=df50a00d2b453096608bf2bd98a9fab9a3df8678a77b93011b65c3cfe9a018fa
# Wed, 16 Dec 2026 02:29:46 GMT
RUN set -eux; 		apk add --no-cache --virtual .fetch-deps gnupg; 		mkdir -p /usr/src; 	cd /usr/src; 		curl -fsSL -o php.tar.xz "$PHP_URL"; 		if [ -n "$PHP_SHA256" ]; then 		echo "$PHP_SHA256 *php.tar.xz" | sha256sum -c -; 	fi; 		curl -fsSL -o php.tar.xz.asc "$PHP_ASC_URL"; 	export GNUPGHOME="$(mktemp -d)"; 	for key in $GPG_KEYS; do 		gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	done; 	gpg --batch --verify php.tar.xz.asc php.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		apk del --no-network .fetch-deps # buildkit
# Wed, 16 Dec 2026 02:29:46 GMT
COPY docker-php-source /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 02:32:32 GMT
RUN set -eux; 	apk add --no-cache --virtual .build-deps 		$PHPIZE_DEPS 		argon2-dev 		coreutils 		curl-dev 		gnu-libiconv-dev 		libsodium-dev 		libxml2-dev 		linux-headers 		oniguruma-dev 		openssl-dev 		readline-dev 		sqlite-dev 	; 		rm -vf /usr/include/iconv.h; 		export 		CFLAGS="$PHP_CFLAGS" 		CPPFLAGS="$PHP_CPPFLAGS" 		LDFLAGS="$PHP_LDFLAGS" 		PHP_BUILD_PROVIDER='https://github.com/docker-library/php' 		PHP_UNAME='Linux - Docker' 	; 	docker-php-source extract; 	cd /usr/src/php; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		'i686-linux-'*) 			export 				CFLAGS="$CFLAGS -msse2 -mfpmath=sse" 				CPPFLAGS="$CPPFLAGS -msse2 -mfpmath=sse" 			; 			;; 	esac; 	test "$PHP_INI_DIR" != "${PHP_INI_DIR%/php}"; 	./configure 		--build="$gnuArch" 		--sysconfdir="${PHP_INI_DIR%/php}" 		--with-config-file-path="$PHP_INI_DIR" 		--with-config-file-scan-dir="$PHP_INI_DIR/conf.d" 				--enable-option-checking=fatal 				--with-mhash 				--with-pic 				--enable-mbstring 		--enable-mysqlnd 		--with-password-argon2 		--with-sodium=shared 		--with-pdo-sqlite=/usr 		--with-sqlite3=/usr 				--with-curl 		--with-iconv=/usr 		--with-openssl 		--with-readline 		--with-zlib 				--enable-phpdbg 		--enable-phpdbg-readline 				--with-pear 				$(test "$gnuArch" = 'riscv64-linux-musl' && echo '--without-pcre-jit') 	; 	make -j "$(nproc)"; 	find -type f -name '*.a' -delete; 	make install; 	find 		/usr/local 		-type f 		-perm '/0111' 		-exec sh -euxc ' 			strip --strip-all "$@" || : 		' -- '{}' + 	; 	make clean; 		cp -v php.ini-* "$PHP_INI_DIR/"; 		cd /; 	docker-php-source delete; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-cache $runDeps; 		apk del --no-network .build-deps; 		pecl update-channels; 	rm -rf /tmp/pear ~/.pearrc; 		php --version # buildkit
# Wed, 16 Dec 2026 02:32:33 GMT
COPY docker-php-ext-* docker-php-entrypoint /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 02:32:33 GMT
RUN docker-php-ext-enable opcache # buildkit
# Wed, 16 Dec 2026 02:32:34 GMT
RUN docker-php-ext-enable sodium # buildkit
# Wed, 16 Dec 2026 02:32:34 GMT
ENTRYPOINT ["docker-php-entrypoint"]
# Wed, 16 Dec 2026 02:32:34 GMT
CMD ["php" "-a"]
# Wed, 16 Dec 2026 03:26:21 GMT
RUN apk add --no-cache 		bash 		less 		mysql-client # buildkit
# Wed, 16 Dec 2026 03:26:21 GMT
RUN set -ex; 	mkdir -p /var/www/html; 	chown -R www-data:www-data /var/www/html # buildkit
# Wed, 16 Dec 2026 03:26:21 GMT
WORKDIR /var/www/html
# Wed, 16 Dec 2026 03:27:30 GMT
RUN set -ex; 		apk add --no-cache --virtual .build-deps 		$PHPIZE_DEPS 		freetype-dev 		icu-dev 		imagemagick-dev libheif-dev 		libavif-dev 		libjpeg-turbo-dev 		libpng-dev 		libwebp-dev 		libzip-dev 	; 		docker-php-ext-configure gd 		--with-avif 		--with-freetype 		--with-jpeg 		--with-webp 	; 	docker-php-ext-install -j "$(nproc)" 		bcmath 		exif 		gd 		intl 		mysqli 		zip 	; 	pecl install imagick-3.8.1; 	docker-php-ext-enable imagick; 	rm -r /tmp/pear; 		out="$(php -r 'exit(0);')"; 	[ -z "$out" ]; 	err="$(php -r 'exit(0);' 3>&1 1>&2 2>&3)"; 	[ -z "$err" ]; 		extDir="$(php -r 'echo ini_get("extension_dir");')"; 	[ -d "$extDir" ]; 	runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive "$extDir" 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .wordpress-phpexts-rundeps $runDeps; 	apk del --no-network .build-deps; 		! { ldd "$extDir"/*.so | grep 'not found'; }; 	err="$(php --version 3>&1 1>&2 2>&3)"; 	[ -z "$err" ] # buildkit
# Wed, 16 Dec 2026 03:27:31 GMT
RUN set -eux; 	{ 		echo 'error_reporting = E_ERROR | E_WARNING | E_PARSE | E_CORE_ERROR | E_CORE_WARNING | E_COMPILE_ERROR | E_COMPILE_WARNING | E_RECOVERABLE_ERROR'; 		echo 'display_errors = Off'; 		echo 'display_startup_errors = Off'; 		echo 'log_errors = On'; 		echo 'error_log = /dev/stderr'; 		echo 'log_errors_max_len = 1024'; 		echo 'ignore_repeated_errors = On'; 		echo 'ignore_repeated_source = Off'; 		echo 'html_errors = Off'; 	} > "$PHP_INI_DIR/conf.d/error-logging.ini" # buildkit
# Wed, 16 Dec 2026 03:27:33 GMT
ENV WORDPRESS_CLI_GPG_KEY=63AF7AA15067C05616FDDD88A3A2E8F226F0BC06
# Wed, 16 Dec 2026 03:27:33 GMT
ENV WORDPRESS_CLI_VERSION=3.0.1
# Wed, 16 Dec 2026 03:27:33 GMT
ENV WORDPRESS_CLI_SHA512=1483f4d6e463633adf961044b8dee3d231e74a5b44351cc37705ae42d48314262bd8f026218347211fab8b515d270f678d9665b97359de90c050403c70b6b66d
# Wed, 16 Dec 2026 03:27:33 GMT
RUN set -ex; 		apk add --no-cache --virtual .fetch-deps 		gnupg 	; 		curl -o /usr/local/bin/wp.gpg -fL "https://github.com/wp-cli/wp-cli/releases/download/v${WORDPRESS_CLI_VERSION}/wp-cli-${WORDPRESS_CLI_VERSION}.phar.gpg"; 		GNUPGHOME="$(mktemp -d)"; export GNUPGHOME; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$WORDPRESS_CLI_GPG_KEY"; 	gpg --batch --decrypt --output /usr/local/bin/wp /usr/local/bin/wp.gpg; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/wp.gpg; unset GNUPGHOME; 		echo "$WORDPRESS_CLI_SHA512 */usr/local/bin/wp" | sha512sum -c -; 	chmod +x /usr/local/bin/wp; 		apk del --no-network .fetch-deps; 		wp --allow-root --version # buildkit
# Wed, 16 Dec 2026 03:27:33 GMT
VOLUME [/var/www/html]
# Wed, 16 Dec 2026 03:27:33 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 03:27:33 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 03:27:33 GMT
USER www-data
# Wed, 16 Dec 2026 03:27:33 GMT
CMD ["wp" "shell"]
```

-	Layers:
	-	`sha256:1e82f38c7010c64cedf5e9035ebf9cb0d2a8636a840a1a5b8eb1d4ccbab3bbb4`  
		Last Modified: Wed, 16 Dec 2026 01:26:04 GMT  
		Size: 3.3 MB (3286528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9fee68a662dd9f30b2da54c3fe175c9079367dd53f38293704382fc1f2bf09c5`  
		Last Modified: Wed, 16 Dec 2026 02:22:12 GMT  
		Size: 3.2 MB (3246692 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d6f2278f070ec8997fa79c942f6de4c97b5f2ecd050e52869be8c23682a0059b`  
		Last Modified: Wed, 16 Dec 2026 02:22:11 GMT  
		Size: 945.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ad7842055804286cbc9bdd3ae1e1ea0fa6e9b6b841156d5066170f533f584eb9`  
		Last Modified: Wed, 16 Dec 2026 02:22:12 GMT  
		Size: 214.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:78616b98ef468a52a4574d486ed7659d4a23ec89a8cd69dfbcd365b2e145ca32`  
		Last Modified: Wed, 16 Dec 2026 02:32:41 GMT  
		Size: 12.3 MB (12252969 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dc1e24e502487daf6540fab563c875a046af7c7436d333ffe348933c70f21283`  
		Last Modified: Wed, 16 Dec 2026 02:32:41 GMT  
		Size: 491.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0ffd36fda658b948d9472df7705f57d8c31163a20ca1678bba74dcf49a363f6c`  
		Last Modified: Wed, 16 Dec 2026 02:32:42 GMT  
		Size: 14.8 MB (14795233 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b3edc067010e3fa60adbe78ecfffdd70c86f54d423c078ad63cc94bc059de627`  
		Last Modified: Wed, 16 Dec 2026 02:32:41 GMT  
		Size: 2.5 KB (2450 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9ad4cfb3e16191488890f117560f2afa0e260d11d625f62ace4ee1e37721f98f`  
		Last Modified: Wed, 16 Dec 2026 02:32:42 GMT  
		Size: 22.2 KB (22170 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0c73d22403911bca84241a505d1e2e8ca3a8a00bc01d281100ef5cef1094a617`  
		Last Modified: Wed, 16 Dec 2026 02:32:42 GMT  
		Size: 22.2 KB (22186 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9380d9fcc6cd58e8ac96b0e551d3650ed3252d06e92b18a8f2dd1187ddb6d43c`  
		Last Modified: Wed, 16 Dec 2026 03:27:41 GMT  
		Size: 11.0 MB (11046079 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:53fc1607ffc51cdc5bb6061dd53ec716189a6fd8cc00bc3c951c4d1327c18e53`  
		Last Modified: Wed, 16 Dec 2026 03:27:41 GMT  
		Size: 15.7 MB (15676059 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6ed753f61aebaa9493cb77075ede8d761f92c6d7de23d9b0f3920456c0c323c5`  
		Last Modified: Wed, 16 Dec 2026 03:27:41 GMT  
		Size: 389.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9dd1785e9f11aac986117077a1abf9b8222f1c78d28c59c8ea5e662febbf7a94`  
		Last Modified: Wed, 16 Dec 2026 03:27:41 GMT  
		Size: 1.3 MB (1273956 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7ebff591b1b4d2b3333386af27e1363e3d0b69e3af388445a3928cefbaf32b20`  
		Last Modified: Wed, 16 Dec 2026 03:27:42 GMT  
		Size: 405.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `wordpress:cli-3.0.1-php8.2` - unknown; unknown

```console
$ docker pull wordpress@sha256:fd279fb5b2593c625b1c2e0089cfae40fd6879dcd5ede3a62530064c60d0d6d6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **695.1 KB (695128 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6bab8992cab67bf1d9eea7fbb929539264c58daafe8d87659c614639d349e811`

```dockerfile
```

-	Layers:
	-	`sha256:fe2841627a08cc58c1a74d51b801f905a9fe22eae1c22abc09700151da4500a0`  
		Last Modified: Wed, 16 Dec 2026 03:27:40 GMT  
		Size: 652.9 KB (652900 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7a4fd69127b39ebe779b03302c655f9b23b3f0520766ea27f7ff551bbbd9e17d`  
		Last Modified: Wed, 16 Dec 2026 03:27:40 GMT  
		Size: 42.2 KB (42228 bytes)  
		MIME: application/vnd.in-toto+json

### `wordpress:cli-3.0.1-php8.2` - linux; arm64 variant v8

```console
$ docker pull wordpress@sha256:13bf397f5623aac51356d06d196308c282fa660e630a9220d6b52f5689e4e038
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **67.8 MB (67772092 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dcb07339c37c55f7cb5503472d1f4fad864f530e7d09ba69cc6d9136a153bec4`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["wp","shell"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:42 GMT
ADD alpine-minirootfs-3.25.1-aarch64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:42 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 02:14:15 GMT
ENV PHPIZE_DEPS=autoconf 		dpkg-dev dpkg 		file 		g++ 		gcc 		libc-dev 		make 		pkgconf 		re2c
# Wed, 16 Dec 2026 02:14:15 GMT
RUN apk add --no-cache 		ca-certificates 		curl 		openssl 		tar 		xz # buildkit
# Wed, 16 Dec 2026 02:14:15 GMT
RUN set -eux; 	adduser -u 82 -D -S -G www-data www-data # buildkit
# Wed, 16 Dec 2026 02:14:15 GMT
ENV PHP_INI_DIR=/usr/local/etc/php
# Wed, 16 Dec 2026 02:14:16 GMT
RUN set -eux; 	mkdir -p "$PHP_INI_DIR/conf.d"; 	[ ! -d /var/www/html ]; 	mkdir -p /var/www/html; 	chown www-data:www-data /var/www/html; 	chmod 1777 /var/www/html # buildkit
# Wed, 16 Dec 2026 02:14:16 GMT
ENV PHP_CFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Wed, 16 Dec 2026 02:14:16 GMT
ENV PHP_CPPFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Wed, 16 Dec 2026 02:14:16 GMT
ENV PHP_LDFLAGS=-Wl,-O1 -pie
# Wed, 16 Dec 2026 02:14:16 GMT
ENV GPG_KEYS=39B641343D8C104B2B146DC3F9C39DC0B9698544 E60913E4DF209907D8E30D96659A97C9CF2A795A 1198C0117593497A5EC5C199286AF1F9897469DC
# Wed, 16 Dec 2026 02:14:16 GMT
ENV PHP_VERSION=8.2.36
# Wed, 16 Dec 2026 02:14:16 GMT
ENV PHP_URL=https://www.php.net/distributions/php-8.2.36.tar.xz PHP_ASC_URL=https://www.php.net/distributions/php-8.2.36.tar.xz.asc
# Wed, 16 Dec 2026 02:14:16 GMT
ENV PHP_SHA256=df50a00d2b453096608bf2bd98a9fab9a3df8678a77b93011b65c3cfe9a018fa
# Wed, 16 Dec 2026 02:21:31 GMT
RUN set -eux; 		apk add --no-cache --virtual .fetch-deps gnupg; 		mkdir -p /usr/src; 	cd /usr/src; 		curl -fsSL -o php.tar.xz "$PHP_URL"; 		if [ -n "$PHP_SHA256" ]; then 		echo "$PHP_SHA256 *php.tar.xz" | sha256sum -c -; 	fi; 		curl -fsSL -o php.tar.xz.asc "$PHP_ASC_URL"; 	export GNUPGHOME="$(mktemp -d)"; 	for key in $GPG_KEYS; do 		gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	done; 	gpg --batch --verify php.tar.xz.asc php.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		apk del --no-network .fetch-deps # buildkit
# Wed, 16 Dec 2026 02:21:31 GMT
COPY docker-php-source /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 02:25:23 GMT
RUN set -eux; 	apk add --no-cache --virtual .build-deps 		$PHPIZE_DEPS 		argon2-dev 		coreutils 		curl-dev 		gnu-libiconv-dev 		libsodium-dev 		libxml2-dev 		linux-headers 		oniguruma-dev 		openssl-dev 		readline-dev 		sqlite-dev 	; 		rm -vf /usr/include/iconv.h; 		export 		CFLAGS="$PHP_CFLAGS" 		CPPFLAGS="$PHP_CPPFLAGS" 		LDFLAGS="$PHP_LDFLAGS" 		PHP_BUILD_PROVIDER='https://github.com/docker-library/php' 		PHP_UNAME='Linux - Docker' 	; 	docker-php-source extract; 	cd /usr/src/php; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		'i686-linux-'*) 			export 				CFLAGS="$CFLAGS -msse2 -mfpmath=sse" 				CPPFLAGS="$CPPFLAGS -msse2 -mfpmath=sse" 			; 			;; 	esac; 	test "$PHP_INI_DIR" != "${PHP_INI_DIR%/php}"; 	./configure 		--build="$gnuArch" 		--sysconfdir="${PHP_INI_DIR%/php}" 		--with-config-file-path="$PHP_INI_DIR" 		--with-config-file-scan-dir="$PHP_INI_DIR/conf.d" 				--enable-option-checking=fatal 				--with-mhash 				--with-pic 				--enable-mbstring 		--enable-mysqlnd 		--with-password-argon2 		--with-sodium=shared 		--with-pdo-sqlite=/usr 		--with-sqlite3=/usr 				--with-curl 		--with-iconv=/usr 		--with-openssl 		--with-readline 		--with-zlib 				--enable-phpdbg 		--enable-phpdbg-readline 				--with-pear 				$(test "$gnuArch" = 'riscv64-linux-musl' && echo '--without-pcre-jit') 	; 	make -j "$(nproc)"; 	find -type f -name '*.a' -delete; 	make install; 	find 		/usr/local 		-type f 		-perm '/0111' 		-exec sh -euxc ' 			strip --strip-all "$@" || : 		' -- '{}' + 	; 	make clean; 		cp -v php.ini-* "$PHP_INI_DIR/"; 		cd /; 	docker-php-source delete; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-cache $runDeps; 		apk del --no-network .build-deps; 		pecl update-channels; 	rm -rf /tmp/pear ~/.pearrc; 		php --version # buildkit
# Wed, 16 Dec 2026 02:25:23 GMT
COPY docker-php-ext-* docker-php-entrypoint /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 02:25:24 GMT
RUN docker-php-ext-enable opcache # buildkit
# Wed, 16 Dec 2026 02:25:24 GMT
RUN docker-php-ext-enable sodium # buildkit
# Wed, 16 Dec 2026 02:25:24 GMT
ENTRYPOINT ["docker-php-entrypoint"]
# Wed, 16 Dec 2026 02:25:24 GMT
CMD ["php" "-a"]
# Wed, 16 Dec 2026 03:47:25 GMT
RUN apk add --no-cache 		bash 		less 		mysql-client # buildkit
# Wed, 16 Dec 2026 03:47:25 GMT
RUN set -ex; 	mkdir -p /var/www/html; 	chown -R www-data:www-data /var/www/html # buildkit
# Wed, 16 Dec 2026 03:47:25 GMT
WORKDIR /var/www/html
# Wed, 16 Dec 2026 03:48:17 GMT
RUN set -ex; 		apk add --no-cache --virtual .build-deps 		$PHPIZE_DEPS 		freetype-dev 		icu-dev 		imagemagick-dev libheif-dev 		libavif-dev 		libjpeg-turbo-dev 		libpng-dev 		libwebp-dev 		libzip-dev 	; 		docker-php-ext-configure gd 		--with-avif 		--with-freetype 		--with-jpeg 		--with-webp 	; 	docker-php-ext-install -j "$(nproc)" 		bcmath 		exif 		gd 		intl 		mysqli 		zip 	; 	pecl install imagick-3.8.1; 	docker-php-ext-enable imagick; 	rm -r /tmp/pear; 		out="$(php -r 'exit(0);')"; 	[ -z "$out" ]; 	err="$(php -r 'exit(0);' 3>&1 1>&2 2>&3)"; 	[ -z "$err" ]; 		extDir="$(php -r 'echo ini_get("extension_dir");')"; 	[ -d "$extDir" ]; 	runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive "$extDir" 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .wordpress-phpexts-rundeps $runDeps; 	apk del --no-network .build-deps; 		! { ldd "$extDir"/*.so | grep 'not found'; }; 	err="$(php --version 3>&1 1>&2 2>&3)"; 	[ -z "$err" ] # buildkit
# Wed, 16 Dec 2026 03:48:17 GMT
RUN set -eux; 	{ 		echo 'error_reporting = E_ERROR | E_WARNING | E_PARSE | E_CORE_ERROR | E_CORE_WARNING | E_COMPILE_ERROR | E_COMPILE_WARNING | E_RECOVERABLE_ERROR'; 		echo 'display_errors = Off'; 		echo 'display_startup_errors = Off'; 		echo 'log_errors = On'; 		echo 'error_log = /dev/stderr'; 		echo 'log_errors_max_len = 1024'; 		echo 'ignore_repeated_errors = On'; 		echo 'ignore_repeated_source = Off'; 		echo 'html_errors = Off'; 	} > "$PHP_INI_DIR/conf.d/error-logging.ini" # buildkit
# Wed, 16 Dec 2026 03:48:20 GMT
ENV WORDPRESS_CLI_GPG_KEY=63AF7AA15067C05616FDDD88A3A2E8F226F0BC06
# Wed, 16 Dec 2026 03:48:20 GMT
ENV WORDPRESS_CLI_VERSION=3.0.1
# Wed, 16 Dec 2026 03:48:20 GMT
ENV WORDPRESS_CLI_SHA512=1483f4d6e463633adf961044b8dee3d231e74a5b44351cc37705ae42d48314262bd8f026218347211fab8b515d270f678d9665b97359de90c050403c70b6b66d
# Wed, 16 Dec 2026 03:48:20 GMT
RUN set -ex; 		apk add --no-cache --virtual .fetch-deps 		gnupg 	; 		curl -o /usr/local/bin/wp.gpg -fL "https://github.com/wp-cli/wp-cli/releases/download/v${WORDPRESS_CLI_VERSION}/wp-cli-${WORDPRESS_CLI_VERSION}.phar.gpg"; 		GNUPGHOME="$(mktemp -d)"; export GNUPGHOME; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$WORDPRESS_CLI_GPG_KEY"; 	gpg --batch --decrypt --output /usr/local/bin/wp /usr/local/bin/wp.gpg; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/wp.gpg; unset GNUPGHOME; 		echo "$WORDPRESS_CLI_SHA512 */usr/local/bin/wp" | sha512sum -c -; 	chmod +x /usr/local/bin/wp; 		apk del --no-network .fetch-deps; 		wp --allow-root --version # buildkit
# Wed, 16 Dec 2026 03:48:20 GMT
VOLUME [/var/www/html]
# Wed, 16 Dec 2026 03:48:20 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 03:48:20 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 03:48:20 GMT
USER www-data
# Wed, 16 Dec 2026 03:48:20 GMT
CMD ["wp" "shell"]
```

-	Layers:
	-	`sha256:a41bd753a09b7ed72d1914aefb9f61000832301f2027d58baee9489242c1d0cb`  
		Last Modified: Wed, 16 Dec 2026 01:13:48 GMT  
		Size: 4.2 MB (4209212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6fd2fafa65029e8c7ed0ebc583e324606c4c03e4b0a1cacabf0bb56dfd23e3ad`  
		Last Modified: Wed, 16 Dec 2026 02:17:39 GMT  
		Size: 3.5 MB (3490868 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c42869411ae5f6efa7e52289b569bdbef366b4d5c43d02eb49667e153b721a12`  
		Last Modified: Wed, 16 Dec 2026 02:17:38 GMT  
		Size: 944.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:af8bb542baa73b9abd26c7242263ae1aeaaffe838d6684783d021ccedaebfd19`  
		Last Modified: Wed, 16 Dec 2026 02:17:38 GMT  
		Size: 220.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2aaef19a1e421e0f17fb3126235f76cdf94ef65059a502eca64db5a3e03beaff`  
		Last Modified: Wed, 16 Dec 2026 02:25:32 GMT  
		Size: 12.3 MB (12252976 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d2c7522bc06b9be29217f16bc1a33df2870d022c4d27fb9f04b0da9227c9f082`  
		Last Modified: Wed, 16 Dec 2026 02:25:31 GMT  
		Size: 488.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7e10b30e2d6f186389926bdd11c24482883c4cb08b9355e34248a170905e7284`  
		Last Modified: Wed, 16 Dec 2026 02:25:32 GMT  
		Size: 17.1 MB (17113356 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4d17e1cdd6b1b889f7a5e047aecc3b9e627d0e0bd199017b3e439ebfc25d451d`  
		Last Modified: Wed, 16 Dec 2026 02:25:31 GMT  
		Size: 2.5 KB (2450 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b081d4a79b44757799668cacaa3104eb58b935e6a371247c843514319f0aaaec`  
		Last Modified: Wed, 16 Dec 2026 02:25:32 GMT  
		Size: 22.2 KB (22204 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2bc2d7942035065d56847c0486ea6e661224c50312897ba4e69163742f39a493`  
		Last Modified: Wed, 16 Dec 2026 02:25:33 GMT  
		Size: 22.2 KB (22211 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5b44ae348b67760accce0ac9a709640f70584e32caa88ac104259e1350ab5d20`  
		Last Modified: Wed, 16 Dec 2026 03:48:28 GMT  
		Size: 11.7 MB (11707927 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b3d9efc436b641487498338ceddde018dcdc765e62def3b9b67fb21d69b97411`  
		Last Modified: Wed, 16 Dec 2026 03:48:28 GMT  
		Size: 17.7 MB (17674413 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7eeb6f391a965088849b9db3ce8f318cbe4dae6271039a44657062906fd46ff8`  
		Last Modified: Wed, 16 Dec 2026 03:48:28 GMT  
		Size: 388.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e4b333c4c34777bd52cf4e0a30c638bd046c78ca5b04794793f85878450e6e6e`  
		Last Modified: Wed, 16 Dec 2026 03:48:28 GMT  
		Size: 1.3 MB (1273966 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:45599c35d620bfec0a0a08ecf9f78b65bcdb774ab7742134c6a1a725db15627d`  
		Last Modified: Wed, 16 Dec 2026 03:48:29 GMT  
		Size: 405.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `wordpress:cli-3.0.1-php8.2` - unknown; unknown

```console
$ docker pull wordpress@sha256:c17642fc4ced0feee9959163ea187ef54fa5596d8679483fe402af51337a3bc2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **695.4 KB (695373 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:785f6d897bc3626e69ce57f242a6da8df8216923c853d0de2498751fd1d92286`

```dockerfile
```

-	Layers:
	-	`sha256:d56a52ffdca6a8cdb45cee78401153e1ab7fa530706179bf69a9a04e95f4d2ca`  
		Last Modified: Wed, 16 Dec 2026 03:48:27 GMT  
		Size: 653.1 KB (653112 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:97e2dc5cc8eb4387ae19cb7d5ddb52cb1c9357b13c756769412a3b8790119cb5`  
		Last Modified: Wed, 16 Dec 2026 03:48:27 GMT  
		Size: 42.3 KB (42261 bytes)  
		MIME: application/vnd.in-toto+json

### `wordpress:cli-3.0.1-php8.2` - linux; 386

```console
$ docker pull wordpress@sha256:3e6055187cc73eeb8fbcb44d74f834b10cdc0a39e4009b8c6f488d5862d89ca8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **68.1 MB (68119591 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9df1d6abf98a059297dfe7f00f49781058b03a25ae538220853d903097a96d19`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["wp","shell"]`

```dockerfile
# Wed, 16 Dec 2026 01:12:37 GMT
ADD alpine-minirootfs-3.25.1-x86.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:12:37 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 01:18:06 GMT
ENV PHPIZE_DEPS=autoconf 		dpkg-dev dpkg 		file 		g++ 		gcc 		libc-dev 		make 		pkgconf 		re2c
# Wed, 16 Dec 2026 01:18:06 GMT
RUN apk add --no-cache 		ca-certificates 		curl 		openssl 		tar 		xz # buildkit
# Wed, 16 Dec 2026 01:18:06 GMT
RUN set -eux; 	adduser -u 82 -D -S -G www-data www-data # buildkit
# Wed, 16 Dec 2026 01:18:06 GMT
ENV PHP_INI_DIR=/usr/local/etc/php
# Wed, 16 Dec 2026 01:18:06 GMT
RUN set -eux; 	mkdir -p "$PHP_INI_DIR/conf.d"; 	[ ! -d /var/www/html ]; 	mkdir -p /var/www/html; 	chown www-data:www-data /var/www/html; 	chmod 1777 /var/www/html # buildkit
# Wed, 16 Dec 2026 01:18:06 GMT
ENV PHP_CFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Wed, 16 Dec 2026 01:18:06 GMT
ENV PHP_CPPFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Wed, 16 Dec 2026 01:18:06 GMT
ENV PHP_LDFLAGS=-Wl,-O1 -pie
# Wed, 16 Dec 2026 01:18:06 GMT
ENV GPG_KEYS=39B641343D8C104B2B146DC3F9C39DC0B9698544 E60913E4DF209907D8E30D96659A97C9CF2A795A 1198C0117593497A5EC5C199286AF1F9897469DC
# Wed, 16 Dec 2026 01:18:06 GMT
ENV PHP_VERSION=8.2.36
# Wed, 16 Dec 2026 01:18:06 GMT
ENV PHP_URL=https://www.php.net/distributions/php-8.2.36.tar.xz PHP_ASC_URL=https://www.php.net/distributions/php-8.2.36.tar.xz.asc
# Wed, 16 Dec 2026 01:18:06 GMT
ENV PHP_SHA256=df50a00d2b453096608bf2bd98a9fab9a3df8678a77b93011b65c3cfe9a018fa
# Wed, 16 Dec 2026 01:26:24 GMT
RUN set -eux; 		apk add --no-cache --virtual .fetch-deps gnupg; 		mkdir -p /usr/src; 	cd /usr/src; 		curl -fsSL -o php.tar.xz "$PHP_URL"; 		if [ -n "$PHP_SHA256" ]; then 		echo "$PHP_SHA256 *php.tar.xz" | sha256sum -c -; 	fi; 		curl -fsSL -o php.tar.xz.asc "$PHP_ASC_URL"; 	export GNUPGHOME="$(mktemp -d)"; 	for key in $GPG_KEYS; do 		gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	done; 	gpg --batch --verify php.tar.xz.asc php.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		apk del --no-network .fetch-deps # buildkit
# Wed, 16 Dec 2026 01:26:25 GMT
COPY docker-php-source /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 01:29:09 GMT
RUN set -eux; 	apk add --no-cache --virtual .build-deps 		$PHPIZE_DEPS 		argon2-dev 		coreutils 		curl-dev 		gnu-libiconv-dev 		libsodium-dev 		libxml2-dev 		linux-headers 		oniguruma-dev 		openssl-dev 		readline-dev 		sqlite-dev 	; 		rm -vf /usr/include/iconv.h; 		export 		CFLAGS="$PHP_CFLAGS" 		CPPFLAGS="$PHP_CPPFLAGS" 		LDFLAGS="$PHP_LDFLAGS" 		PHP_BUILD_PROVIDER='https://github.com/docker-library/php' 		PHP_UNAME='Linux - Docker' 	; 	docker-php-source extract; 	cd /usr/src/php; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		'i686-linux-'*) 			export 				CFLAGS="$CFLAGS -msse2 -mfpmath=sse" 				CPPFLAGS="$CPPFLAGS -msse2 -mfpmath=sse" 			; 			;; 	esac; 	test "$PHP_INI_DIR" != "${PHP_INI_DIR%/php}"; 	./configure 		--build="$gnuArch" 		--sysconfdir="${PHP_INI_DIR%/php}" 		--with-config-file-path="$PHP_INI_DIR" 		--with-config-file-scan-dir="$PHP_INI_DIR/conf.d" 				--enable-option-checking=fatal 				--with-mhash 				--with-pic 				--enable-mbstring 		--enable-mysqlnd 		--with-password-argon2 		--with-sodium=shared 		--with-pdo-sqlite=/usr 		--with-sqlite3=/usr 				--with-curl 		--with-iconv=/usr 		--with-openssl 		--with-readline 		--with-zlib 				--enable-phpdbg 		--enable-phpdbg-readline 				--with-pear 				$(test "$gnuArch" = 'riscv64-linux-musl' && echo '--without-pcre-jit') 	; 	make -j "$(nproc)"; 	find -type f -name '*.a' -delete; 	make install; 	find 		/usr/local 		-type f 		-perm '/0111' 		-exec sh -euxc ' 			strip --strip-all "$@" || : 		' -- '{}' + 	; 	make clean; 		cp -v php.ini-* "$PHP_INI_DIR/"; 		cd /; 	docker-php-source delete; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-cache $runDeps; 		apk del --no-network .build-deps; 		pecl update-channels; 	rm -rf /tmp/pear ~/.pearrc; 		php --version # buildkit
# Wed, 16 Dec 2026 01:29:09 GMT
COPY docker-php-ext-* docker-php-entrypoint /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 01:29:09 GMT
RUN docker-php-ext-enable opcache # buildkit
# Wed, 16 Dec 2026 01:29:10 GMT
RUN docker-php-ext-enable sodium # buildkit
# Wed, 16 Dec 2026 01:29:10 GMT
ENTRYPOINT ["docker-php-entrypoint"]
# Wed, 16 Dec 2026 01:29:10 GMT
CMD ["php" "-a"]
# Wed, 16 Dec 2026 02:12:04 GMT
RUN apk add --no-cache 		bash 		less 		mysql-client # buildkit
# Wed, 16 Dec 2026 02:12:04 GMT
RUN set -ex; 	mkdir -p /var/www/html; 	chown -R www-data:www-data /var/www/html # buildkit
# Wed, 16 Dec 2026 02:12:04 GMT
WORKDIR /var/www/html
# Wed, 16 Dec 2026 02:12:53 GMT
RUN set -ex; 		apk add --no-cache --virtual .build-deps 		$PHPIZE_DEPS 		freetype-dev 		icu-dev 		imagemagick-dev libheif-dev 		libavif-dev 		libjpeg-turbo-dev 		libpng-dev 		libwebp-dev 		libzip-dev 	; 		docker-php-ext-configure gd 		--with-avif 		--with-freetype 		--with-jpeg 		--with-webp 	; 	docker-php-ext-install -j "$(nproc)" 		bcmath 		exif 		gd 		intl 		mysqli 		zip 	; 	pecl install imagick-3.8.1; 	docker-php-ext-enable imagick; 	rm -r /tmp/pear; 		out="$(php -r 'exit(0);')"; 	[ -z "$out" ]; 	err="$(php -r 'exit(0);' 3>&1 1>&2 2>&3)"; 	[ -z "$err" ]; 		extDir="$(php -r 'echo ini_get("extension_dir");')"; 	[ -d "$extDir" ]; 	runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive "$extDir" 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .wordpress-phpexts-rundeps $runDeps; 	apk del --no-network .build-deps; 		! { ldd "$extDir"/*.so | grep 'not found'; }; 	err="$(php --version 3>&1 1>&2 2>&3)"; 	[ -z "$err" ] # buildkit
# Wed, 16 Dec 2026 02:12:53 GMT
RUN set -eux; 	{ 		echo 'error_reporting = E_ERROR | E_WARNING | E_PARSE | E_CORE_ERROR | E_CORE_WARNING | E_COMPILE_ERROR | E_COMPILE_WARNING | E_RECOVERABLE_ERROR'; 		echo 'display_errors = Off'; 		echo 'display_startup_errors = Off'; 		echo 'log_errors = On'; 		echo 'error_log = /dev/stderr'; 		echo 'log_errors_max_len = 1024'; 		echo 'ignore_repeated_errors = On'; 		echo 'ignore_repeated_source = Off'; 		echo 'html_errors = Off'; 	} > "$PHP_INI_DIR/conf.d/error-logging.ini" # buildkit
# Wed, 16 Dec 2026 02:12:56 GMT
ENV WORDPRESS_CLI_GPG_KEY=63AF7AA15067C05616FDDD88A3A2E8F226F0BC06
# Wed, 16 Dec 2026 02:12:56 GMT
ENV WORDPRESS_CLI_VERSION=3.0.1
# Wed, 16 Dec 2026 02:12:56 GMT
ENV WORDPRESS_CLI_SHA512=1483f4d6e463633adf961044b8dee3d231e74a5b44351cc37705ae42d48314262bd8f026218347211fab8b515d270f678d9665b97359de90c050403c70b6b66d
# Wed, 16 Dec 2026 02:12:56 GMT
RUN set -ex; 		apk add --no-cache --virtual .fetch-deps 		gnupg 	; 		curl -o /usr/local/bin/wp.gpg -fL "https://github.com/wp-cli/wp-cli/releases/download/v${WORDPRESS_CLI_VERSION}/wp-cli-${WORDPRESS_CLI_VERSION}.phar.gpg"; 		GNUPGHOME="$(mktemp -d)"; export GNUPGHOME; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$WORDPRESS_CLI_GPG_KEY"; 	gpg --batch --decrypt --output /usr/local/bin/wp /usr/local/bin/wp.gpg; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/wp.gpg; unset GNUPGHOME; 		echo "$WORDPRESS_CLI_SHA512 */usr/local/bin/wp" | sha512sum -c -; 	chmod +x /usr/local/bin/wp; 		apk del --no-network .fetch-deps; 		wp --allow-root --version # buildkit
# Wed, 16 Dec 2026 02:12:56 GMT
VOLUME [/var/www/html]
# Wed, 16 Dec 2026 02:12:56 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 02:12:56 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 02:12:56 GMT
USER www-data
# Wed, 16 Dec 2026 02:12:56 GMT
CMD ["wp" "shell"]
```

-	Layers:
	-	`sha256:8d55b18cae02c445238bb1368423f924a6b74b9e8568a68f85e1f460fa651d67`  
		Last Modified: Wed, 16 Dec 2026 01:12:42 GMT  
		Size: 3.7 MB (3696229 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4d883cea6edc4aad9480dc4c35ed48a28188ccfdb56e0351b542597c93ca1810`  
		Last Modified: Wed, 16 Dec 2026 01:22:45 GMT  
		Size: 3.5 MB (3519292 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e33d3f3c61383ac35d18d70b2874bd638c9763807e604c585d5965667ad0fb8a`  
		Last Modified: Wed, 16 Dec 2026 01:22:44 GMT  
		Size: 945.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a830617ca1fe17e0e2be339966d0691b37c536a4a8ee337f8d4708277b4d6bff`  
		Last Modified: Wed, 16 Dec 2026 01:22:44 GMT  
		Size: 217.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:790cd9a385a532fb175eae6730040a1a5d46b57dfa72b42fc4a6e10828fc864b`  
		Last Modified: Wed, 16 Dec 2026 01:29:17 GMT  
		Size: 12.3 MB (12252950 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:622d9ad25b9de72f99fc07aa29371ed097b95ffe4bbf1418aebc13cbbff52802`  
		Last Modified: Wed, 16 Dec 2026 01:29:16 GMT  
		Size: 492.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0c1078e2b8ebe62d66f2c9b48753ada878cf5180c4062ea8f71be5d4e8ce66ff`  
		Last Modified: Wed, 16 Dec 2026 01:29:17 GMT  
		Size: 17.7 MB (17736048 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:77d5f4696189be0b16bf88f75f8e60715e402cd1cb3498d4e2d2eff32b00e6a2`  
		Last Modified: Wed, 16 Dec 2026 01:29:16 GMT  
		Size: 2.4 KB (2448 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5d65ca50368edabb373d0e71b96f203b508003865be1c61102c3eeeff38dc7c8`  
		Last Modified: Wed, 16 Dec 2026 01:29:17 GMT  
		Size: 22.4 KB (22376 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:88758a92effdb77fdbe7f210ac895aebf6b4fe329158d69f5e8f8ad1f784c6cc`  
		Last Modified: Wed, 16 Dec 2026 01:29:17 GMT  
		Size: 22.4 KB (22389 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:733d11f88af218249d77d63a6705cd290787fe396fa5025866c95a7cadb9ba49`  
		Last Modified: Wed, 16 Dec 2026 02:13:05 GMT  
		Size: 11.9 MB (11930651 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9ca9d7d7f473868b5cb678453ba69e26b6cd8d30bcd9b2d5dd2308984e4c6d12`  
		Last Modified: Wed, 16 Dec 2026 02:13:05 GMT  
		Size: 17.7 MB (17660759 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:88dd86d9d51cd7bdda7945f09f0838f9716f33df050734861d78a16d54f262b8`  
		Last Modified: Wed, 16 Dec 2026 02:13:05 GMT  
		Size: 385.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:21d199a50b277f214d2d39bb9373c94183ae79e3be40411537616c3799452f3a`  
		Last Modified: Wed, 16 Dec 2026 02:13:05 GMT  
		Size: 1.3 MB (1273940 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4d293df16bafe9489b5b9f70a5275de89ad09ff9dcb0dab6b9bbeb43f395f57a`  
		Last Modified: Wed, 16 Dec 2026 02:13:06 GMT  
		Size: 406.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `wordpress:cli-3.0.1-php8.2` - unknown; unknown

```console
$ docker pull wordpress@sha256:cc167dc2945156fc37f19e67a7ba40767962e18068c20dfefddd6ea31991d123
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **696.6 KB (696631 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:14f69f322fe213fd99469f9c4d82e02a0340067220150cf96edbbc4780c17db8`

```dockerfile
```

-	Layers:
	-	`sha256:b412492197f09db032f900f926823a164b772d71f5752345969a9eebe35c0d71`  
		Last Modified: Wed, 16 Dec 2026 02:13:05 GMT  
		Size: 654.6 KB (654574 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b347c8e920034e40b4cb0fce70c92a9522d000943ae5640e5e4acc9c27aefc1a`  
		Last Modified: Wed, 16 Dec 2026 02:13:05 GMT  
		Size: 42.1 KB (42057 bytes)  
		MIME: application/vnd.in-toto+json

### `wordpress:cli-3.0.1-php8.2` - linux; ppc64le

```console
$ docker pull wordpress@sha256:61fb80b1d5258ba955e86778c37a2a8733c324c06295b5ac47dcb4b98f4b8aae
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **70.2 MB (70241717 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:91637fd1be5ab12bc9dfd1bb1105a905f9e63b607f04a5ab75e2b330febf966b`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["wp","shell"]`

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
ENV GPG_KEYS=39B641343D8C104B2B146DC3F9C39DC0B9698544 E60913E4DF209907D8E30D96659A97C9CF2A795A 1198C0117593497A5EC5C199286AF1F9897469DC
# Wed, 16 Dec 2026 02:32:23 GMT
ENV PHP_VERSION=8.2.36
# Wed, 16 Dec 2026 02:32:23 GMT
ENV PHP_URL=https://www.php.net/distributions/php-8.2.36.tar.xz PHP_ASC_URL=https://www.php.net/distributions/php-8.2.36.tar.xz.asc
# Wed, 16 Dec 2026 02:32:23 GMT
ENV PHP_SHA256=df50a00d2b453096608bf2bd98a9fab9a3df8678a77b93011b65c3cfe9a018fa
# Wed, 16 Dec 2026 03:34:03 GMT
RUN set -eux; 		apk add --no-cache --virtual .fetch-deps gnupg; 		mkdir -p /usr/src; 	cd /usr/src; 		curl -fsSL -o php.tar.xz "$PHP_URL"; 		if [ -n "$PHP_SHA256" ]; then 		echo "$PHP_SHA256 *php.tar.xz" | sha256sum -c -; 	fi; 		curl -fsSL -o php.tar.xz.asc "$PHP_ASC_URL"; 	export GNUPGHOME="$(mktemp -d)"; 	for key in $GPG_KEYS; do 		gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	done; 	gpg --batch --verify php.tar.xz.asc php.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		apk del --no-network .fetch-deps # buildkit
# Wed, 16 Dec 2026 03:34:04 GMT
COPY docker-php-source /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 03:38:29 GMT
RUN set -eux; 	apk add --no-cache --virtual .build-deps 		$PHPIZE_DEPS 		argon2-dev 		coreutils 		curl-dev 		gnu-libiconv-dev 		libsodium-dev 		libxml2-dev 		linux-headers 		oniguruma-dev 		openssl-dev 		readline-dev 		sqlite-dev 	; 		rm -vf /usr/include/iconv.h; 		export 		CFLAGS="$PHP_CFLAGS" 		CPPFLAGS="$PHP_CPPFLAGS" 		LDFLAGS="$PHP_LDFLAGS" 		PHP_BUILD_PROVIDER='https://github.com/docker-library/php' 		PHP_UNAME='Linux - Docker' 	; 	docker-php-source extract; 	cd /usr/src/php; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		'i686-linux-'*) 			export 				CFLAGS="$CFLAGS -msse2 -mfpmath=sse" 				CPPFLAGS="$CPPFLAGS -msse2 -mfpmath=sse" 			; 			;; 	esac; 	test "$PHP_INI_DIR" != "${PHP_INI_DIR%/php}"; 	./configure 		--build="$gnuArch" 		--sysconfdir="${PHP_INI_DIR%/php}" 		--with-config-file-path="$PHP_INI_DIR" 		--with-config-file-scan-dir="$PHP_INI_DIR/conf.d" 				--enable-option-checking=fatal 				--with-mhash 				--with-pic 				--enable-mbstring 		--enable-mysqlnd 		--with-password-argon2 		--with-sodium=shared 		--with-pdo-sqlite=/usr 		--with-sqlite3=/usr 				--with-curl 		--with-iconv=/usr 		--with-openssl 		--with-readline 		--with-zlib 				--enable-phpdbg 		--enable-phpdbg-readline 				--with-pear 				$(test "$gnuArch" = 'riscv64-linux-musl' && echo '--without-pcre-jit') 	; 	make -j "$(nproc)"; 	find -type f -name '*.a' -delete; 	make install; 	find 		/usr/local 		-type f 		-perm '/0111' 		-exec sh -euxc ' 			strip --strip-all "$@" || : 		' -- '{}' + 	; 	make clean; 		cp -v php.ini-* "$PHP_INI_DIR/"; 		cd /; 	docker-php-source delete; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-cache $runDeps; 		apk del --no-network .build-deps; 		pecl update-channels; 	rm -rf /tmp/pear ~/.pearrc; 		php --version # buildkit
# Wed, 16 Dec 2026 03:38:29 GMT
COPY docker-php-ext-* docker-php-entrypoint /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 03:38:30 GMT
RUN docker-php-ext-enable opcache # buildkit
# Wed, 16 Dec 2026 03:38:32 GMT
RUN docker-php-ext-enable sodium # buildkit
# Wed, 16 Dec 2026 03:38:32 GMT
ENTRYPOINT ["docker-php-entrypoint"]
# Wed, 16 Dec 2026 03:38:32 GMT
CMD ["php" "-a"]
# Wed, 16 Dec 2026 07:08:41 GMT
RUN apk add --no-cache 		bash 		less 		mysql-client # buildkit
# Wed, 16 Dec 2026 07:08:41 GMT
RUN set -ex; 	mkdir -p /var/www/html; 	chown -R www-data:www-data /var/www/html # buildkit
# Wed, 16 Dec 2026 07:08:42 GMT
WORKDIR /var/www/html
# Wed, 16 Dec 2026 07:10:23 GMT
RUN set -ex; 		apk add --no-cache --virtual .build-deps 		$PHPIZE_DEPS 		freetype-dev 		icu-dev 		imagemagick-dev libheif-dev 		libavif-dev 		libjpeg-turbo-dev 		libpng-dev 		libwebp-dev 		libzip-dev 	; 		docker-php-ext-configure gd 		--with-avif 		--with-freetype 		--with-jpeg 		--with-webp 	; 	docker-php-ext-install -j "$(nproc)" 		bcmath 		exif 		gd 		intl 		mysqli 		zip 	; 	pecl install imagick-3.8.1; 	docker-php-ext-enable imagick; 	rm -r /tmp/pear; 		out="$(php -r 'exit(0);')"; 	[ -z "$out" ]; 	err="$(php -r 'exit(0);' 3>&1 1>&2 2>&3)"; 	[ -z "$err" ]; 		extDir="$(php -r 'echo ini_get("extension_dir");')"; 	[ -d "$extDir" ]; 	runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive "$extDir" 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .wordpress-phpexts-rundeps $runDeps; 	apk del --no-network .build-deps; 		! { ldd "$extDir"/*.so | grep 'not found'; }; 	err="$(php --version 3>&1 1>&2 2>&3)"; 	[ -z "$err" ] # buildkit
# Wed, 16 Dec 2026 07:10:23 GMT
RUN set -eux; 	{ 		echo 'error_reporting = E_ERROR | E_WARNING | E_PARSE | E_CORE_ERROR | E_CORE_WARNING | E_COMPILE_ERROR | E_COMPILE_WARNING | E_RECOVERABLE_ERROR'; 		echo 'display_errors = Off'; 		echo 'display_startup_errors = Off'; 		echo 'log_errors = On'; 		echo 'error_log = /dev/stderr'; 		echo 'log_errors_max_len = 1024'; 		echo 'ignore_repeated_errors = On'; 		echo 'ignore_repeated_source = Off'; 		echo 'html_errors = Off'; 	} > "$PHP_INI_DIR/conf.d/error-logging.ini" # buildkit
# Wed, 16 Dec 2026 07:10:27 GMT
ENV WORDPRESS_CLI_GPG_KEY=63AF7AA15067C05616FDDD88A3A2E8F226F0BC06
# Wed, 16 Dec 2026 07:10:27 GMT
ENV WORDPRESS_CLI_VERSION=3.0.1
# Wed, 16 Dec 2026 07:10:27 GMT
ENV WORDPRESS_CLI_SHA512=1483f4d6e463633adf961044b8dee3d231e74a5b44351cc37705ae42d48314262bd8f026218347211fab8b515d270f678d9665b97359de90c050403c70b6b66d
# Wed, 16 Dec 2026 07:10:27 GMT
RUN set -ex; 		apk add --no-cache --virtual .fetch-deps 		gnupg 	; 		curl -o /usr/local/bin/wp.gpg -fL "https://github.com/wp-cli/wp-cli/releases/download/v${WORDPRESS_CLI_VERSION}/wp-cli-${WORDPRESS_CLI_VERSION}.phar.gpg"; 		GNUPGHOME="$(mktemp -d)"; export GNUPGHOME; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$WORDPRESS_CLI_GPG_KEY"; 	gpg --batch --decrypt --output /usr/local/bin/wp /usr/local/bin/wp.gpg; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/wp.gpg; unset GNUPGHOME; 		echo "$WORDPRESS_CLI_SHA512 */usr/local/bin/wp" | sha512sum -c -; 	chmod +x /usr/local/bin/wp; 		apk del --no-network .fetch-deps; 		wp --allow-root --version # buildkit
# Wed, 16 Dec 2026 07:10:27 GMT
VOLUME [/var/www/html]
# Wed, 16 Dec 2026 07:10:28 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 07:10:28 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 07:10:28 GMT
USER www-data
# Wed, 16 Dec 2026 07:10:28 GMT
CMD ["wp" "shell"]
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
	-	`sha256:0eef5ed2d08cee6f1ae5db9a67ccd487dc52f65e790886fd1d3a140804d4dd8d`  
		Last Modified: Wed, 16 Dec 2026 03:38:51 GMT  
		Size: 12.3 MB (12252965 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d6d8b27c223fedbf9727d512a0b5146f61a93be3e91f9ac28775d57cccdfac33`  
		Last Modified: Wed, 16 Dec 2026 03:38:50 GMT  
		Size: 492.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6c666846ef4a8ec4200a7b0e5410704258aca60d3ec82214a964b6bc2f2c6d25`  
		Last Modified: Wed, 16 Dec 2026 03:38:51 GMT  
		Size: 18.3 MB (18294769 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a40f65d019965609c51ea9a8ce71afdc102c2e6feb45c6b8910a62c14d73a978`  
		Last Modified: Wed, 16 Dec 2026 03:38:50 GMT  
		Size: 2.5 KB (2450 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:59daf07b75d45462493ea9ad408979a07247b8d45bb110aa189c671c30736502`  
		Last Modified: Wed, 16 Dec 2026 03:38:52 GMT  
		Size: 22.2 KB (22203 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4b7abc32f946ec1c56c217ab66546f3e72a89fc0e642f8cf9f074122a12588a3`  
		Last Modified: Wed, 16 Dec 2026 03:38:52 GMT  
		Size: 22.2 KB (22222 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e7b08c3d984a3b986128b87c76bc2e601f00a08094746bc7c804ce3c3836d2cf`  
		Last Modified: Wed, 16 Dec 2026 07:10:45 GMT  
		Size: 12.4 MB (12449301 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:63da372ec27a66be91251d65ae8b049f8d8c7585520c1ff91a6f8571a19cc709`  
		Last Modified: Wed, 16 Dec 2026 07:10:45 GMT  
		Size: 18.4 MB (18424264 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:84d9f13136904b0d2364539f14fb0295b4942578f499aed2401890eb398dcf12`  
		Last Modified: Wed, 16 Dec 2026 07:10:45 GMT  
		Size: 389.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:71171f63f1d14a2b057004e4cfa4771d547284340372768ca9d890139f137fb9`  
		Last Modified: Wed, 16 Dec 2026 07:10:45 GMT  
		Size: 1.3 MB (1273986 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1906ae2bdf69997b693dc605f98225cca945ce3f33a06319987f33e6030862da`  
		Last Modified: Wed, 16 Dec 2026 07:10:46 GMT  
		Size: 406.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `wordpress:cli-3.0.1-php8.2` - unknown; unknown

```console
$ docker pull wordpress@sha256:1070f18cba5bb178a56374b180a614950eef1bc76b8e58e5172cbc81c55f9d3b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **695.2 KB (695238 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f164cd7f096e2b5dd3d66837cf0eb5d04b1c5938a0bcbc7cb95a6441a2bb052a`

```dockerfile
```

-	Layers:
	-	`sha256:f100ad656053910500bc4b52901d6c2ca8f51e0f1fb6339191f03c89190b3c22`  
		Last Modified: Wed, 16 Dec 2026 07:10:44 GMT  
		Size: 653.1 KB (653089 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:efcc1c661a0d7d0651f7e8a88882097f658359be3611131705d14da34bc6e360`  
		Last Modified: Wed, 16 Dec 2026 07:10:44 GMT  
		Size: 42.1 KB (42149 bytes)  
		MIME: application/vnd.in-toto+json

### `wordpress:cli-3.0.1-php8.2` - linux; riscv64

```console
$ docker pull wordpress@sha256:9348122cac3d7c7f809c94392be2f4c936ea37dd2e74d27b4935d97efc4ede3b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **65.2 MB (65150436 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a7c8a87aa8560b93fa5877e172d716262143bc51c23c9bfce14a7f58d1b70605`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["wp","shell"]`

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
ENV GPG_KEYS=39B641343D8C104B2B146DC3F9C39DC0B9698544 E60913E4DF209907D8E30D96659A97C9CF2A795A 1198C0117593497A5EC5C199286AF1F9897469DC
# Tue, 08 Dec 2026 05:06:28 GMT
ENV PHP_VERSION=8.2.36
# Tue, 08 Dec 2026 05:06:28 GMT
ENV PHP_URL=https://www.php.net/distributions/php-8.2.36.tar.xz PHP_ASC_URL=https://www.php.net/distributions/php-8.2.36.tar.xz.asc
# Tue, 08 Dec 2026 05:06:28 GMT
ENV PHP_SHA256=df50a00d2b453096608bf2bd98a9fab9a3df8678a77b93011b65c3cfe9a018fa
# Thu, 10 Dec 2026 10:18:54 GMT
RUN set -eux; 		apk add --no-cache --virtual .fetch-deps gnupg; 		mkdir -p /usr/src; 	cd /usr/src; 		curl -fsSL -o php.tar.xz "$PHP_URL"; 		if [ -n "$PHP_SHA256" ]; then 		echo "$PHP_SHA256 *php.tar.xz" | sha256sum -c -; 	fi; 		curl -fsSL -o php.tar.xz.asc "$PHP_ASC_URL"; 	export GNUPGHOME="$(mktemp -d)"; 	for key in $GPG_KEYS; do 		gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	done; 	gpg --batch --verify php.tar.xz.asc php.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		apk del --no-network .fetch-deps # buildkit
# Thu, 10 Dec 2026 10:18:54 GMT
COPY docker-php-source /usr/local/bin/ # buildkit
# Thu, 10 Dec 2026 11:07:44 GMT
RUN set -eux; 	apk add --no-cache --virtual .build-deps 		$PHPIZE_DEPS 		argon2-dev 		coreutils 		curl-dev 		gnu-libiconv-dev 		libsodium-dev 		libxml2-dev 		linux-headers 		oniguruma-dev 		openssl-dev 		readline-dev 		sqlite-dev 	; 		rm -vf /usr/include/iconv.h; 		export 		CFLAGS="$PHP_CFLAGS" 		CPPFLAGS="$PHP_CPPFLAGS" 		LDFLAGS="$PHP_LDFLAGS" 		PHP_BUILD_PROVIDER='https://github.com/docker-library/php' 		PHP_UNAME='Linux - Docker' 	; 	docker-php-source extract; 	cd /usr/src/php; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		'i686-linux-'*) 			export 				CFLAGS="$CFLAGS -msse2 -mfpmath=sse" 				CPPFLAGS="$CPPFLAGS -msse2 -mfpmath=sse" 			; 			;; 	esac; 	test "$PHP_INI_DIR" != "${PHP_INI_DIR%/php}"; 	./configure 		--build="$gnuArch" 		--sysconfdir="${PHP_INI_DIR%/php}" 		--with-config-file-path="$PHP_INI_DIR" 		--with-config-file-scan-dir="$PHP_INI_DIR/conf.d" 				--enable-option-checking=fatal 				--with-mhash 				--with-pic 				--enable-mbstring 		--enable-mysqlnd 		--with-password-argon2 		--with-sodium=shared 		--with-pdo-sqlite=/usr 		--with-sqlite3=/usr 				--with-curl 		--with-iconv=/usr 		--with-openssl 		--with-readline 		--with-zlib 				--enable-phpdbg 		--enable-phpdbg-readline 				--with-pear 				$(test "$gnuArch" = 'riscv64-linux-musl' && echo '--without-pcre-jit') 	; 	make -j "$(nproc)"; 	find -type f -name '*.a' -delete; 	make install; 	find 		/usr/local 		-type f 		-perm '/0111' 		-exec sh -euxc ' 			strip --strip-all "$@" || : 		' -- '{}' + 	; 	make clean; 		cp -v php.ini-* "$PHP_INI_DIR/"; 		cd /; 	docker-php-source delete; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-cache $runDeps; 		apk del --no-network .build-deps; 		pecl update-channels; 	rm -rf /tmp/pear ~/.pearrc; 		php --version # buildkit
# Thu, 10 Dec 2026 11:07:45 GMT
COPY docker-php-ext-* docker-php-entrypoint /usr/local/bin/ # buildkit
# Thu, 10 Dec 2026 11:07:49 GMT
RUN docker-php-ext-enable opcache # buildkit
# Thu, 10 Dec 2026 11:07:54 GMT
RUN docker-php-ext-enable sodium # buildkit
# Thu, 10 Dec 2026 11:07:54 GMT
ENTRYPOINT ["docker-php-entrypoint"]
# Thu, 10 Dec 2026 11:07:54 GMT
CMD ["php" "-a"]
# Sat, 12 Dec 2026 14:42:29 GMT
RUN apk add --no-cache 		bash 		less 		mysql-client # buildkit
# Sat, 12 Dec 2026 14:42:29 GMT
RUN set -ex; 	mkdir -p /var/www/html; 	chown -R www-data:www-data /var/www/html # buildkit
# Sat, 12 Dec 2026 14:42:29 GMT
WORKDIR /var/www/html
# Sat, 12 Dec 2026 14:56:19 GMT
RUN set -ex; 		apk add --no-cache --virtual .build-deps 		$PHPIZE_DEPS 		freetype-dev 		icu-dev 		imagemagick-dev libheif-dev 		libavif-dev 		libjpeg-turbo-dev 		libpng-dev 		libwebp-dev 		libzip-dev 	; 		docker-php-ext-configure gd 		--with-avif 		--with-freetype 		--with-jpeg 		--with-webp 	; 	docker-php-ext-install -j "$(nproc)" 		bcmath 		exif 		gd 		intl 		mysqli 		zip 	; 	pecl install imagick-3.8.1; 	docker-php-ext-enable imagick; 	rm -r /tmp/pear; 		out="$(php -r 'exit(0);')"; 	[ -z "$out" ]; 	err="$(php -r 'exit(0);' 3>&1 1>&2 2>&3)"; 	[ -z "$err" ]; 		extDir="$(php -r 'echo ini_get("extension_dir");')"; 	[ -d "$extDir" ]; 	runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive "$extDir" 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .wordpress-phpexts-rundeps $runDeps; 	apk del --no-network .build-deps; 		! { ldd "$extDir"/*.so | grep 'not found'; }; 	err="$(php --version 3>&1 1>&2 2>&3)"; 	[ -z "$err" ] # buildkit
# Sat, 12 Dec 2026 14:56:20 GMT
RUN set -eux; 	{ 		echo 'error_reporting = E_ERROR | E_WARNING | E_PARSE | E_CORE_ERROR | E_CORE_WARNING | E_COMPILE_ERROR | E_COMPILE_WARNING | E_RECOVERABLE_ERROR'; 		echo 'display_errors = Off'; 		echo 'display_startup_errors = Off'; 		echo 'log_errors = On'; 		echo 'error_log = /dev/stderr'; 		echo 'log_errors_max_len = 1024'; 		echo 'ignore_repeated_errors = On'; 		echo 'ignore_repeated_source = Off'; 		echo 'html_errors = Off'; 	} > "$PHP_INI_DIR/conf.d/error-logging.ini" # buildkit
# Sat, 12 Dec 2026 14:56:30 GMT
ENV WORDPRESS_CLI_GPG_KEY=63AF7AA15067C05616FDDD88A3A2E8F226F0BC06
# Sat, 12 Dec 2026 14:56:30 GMT
ENV WORDPRESS_CLI_VERSION=3.0.1
# Sat, 12 Dec 2026 14:56:30 GMT
ENV WORDPRESS_CLI_SHA512=1483f4d6e463633adf961044b8dee3d231e74a5b44351cc37705ae42d48314262bd8f026218347211fab8b515d270f678d9665b97359de90c050403c70b6b66d
# Sat, 12 Dec 2026 14:56:30 GMT
RUN set -ex; 		apk add --no-cache --virtual .fetch-deps 		gnupg 	; 		curl -o /usr/local/bin/wp.gpg -fL "https://github.com/wp-cli/wp-cli/releases/download/v${WORDPRESS_CLI_VERSION}/wp-cli-${WORDPRESS_CLI_VERSION}.phar.gpg"; 		GNUPGHOME="$(mktemp -d)"; export GNUPGHOME; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$WORDPRESS_CLI_GPG_KEY"; 	gpg --batch --decrypt --output /usr/local/bin/wp /usr/local/bin/wp.gpg; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/wp.gpg; unset GNUPGHOME; 		echo "$WORDPRESS_CLI_SHA512 */usr/local/bin/wp" | sha512sum -c -; 	chmod +x /usr/local/bin/wp; 		apk del --no-network .fetch-deps; 		wp --allow-root --version # buildkit
# Sat, 12 Dec 2026 14:56:30 GMT
VOLUME [/var/www/html]
# Sat, 12 Dec 2026 14:56:31 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 12 Dec 2026 14:56:31 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 12 Dec 2026 14:56:31 GMT
USER www-data
# Sat, 12 Dec 2026 14:56:31 GMT
CMD ["wp" "shell"]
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
	-	`sha256:52e51443f1378770a26fe8455e98045ad4dd5a16d3438c4ee5d26f4cf0a7438e`  
		Last Modified: Thu, 10 Dec 2026 11:08:52 GMT  
		Size: 12.3 MB (12253002 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b94fa41596920e90b2dd29c8defc6474fb4c68edeae8fc3b61d8ae009968c967`  
		Last Modified: Thu, 10 Dec 2026 11:08:49 GMT  
		Size: 495.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:28166a0c8cea02a44468277f43e2a2cce1da0a13bca4e6f4d91a276ce2a38ec2`  
		Last Modified: Thu, 10 Dec 2026 11:08:53 GMT  
		Size: 16.4 MB (16407961 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:53795970bb49158d57773dee599a922592f694e5b2f70f94a5cb9c7f7deb9b9d`  
		Last Modified: Thu, 10 Dec 2026 11:08:49 GMT  
		Size: 2.5 KB (2453 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:459f89fd0d533c7bb246fe4efec1e6dbece9071aa180a2b6571e0d45af5c58cc`  
		Last Modified: Thu, 10 Dec 2026 11:08:51 GMT  
		Size: 22.2 KB (22210 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4bd22af2d97fc7306a1353a1ab7a999318e5ba880ffd186fd3f61781152761b8`  
		Last Modified: Thu, 10 Dec 2026 11:08:51 GMT  
		Size: 22.2 KB (22227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b40e7de74d017a22be84e089aa3d2ecefbe125b821107260543c4c1d2f81d2d7`  
		Last Modified: Sat, 12 Dec 2026 14:57:52 GMT  
		Size: 12.2 MB (12209253 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4d134ffac257b9b461a3d8b6fc3d3a34f82673aba62f056946d7453dc14de00e`  
		Last Modified: Sat, 12 Dec 2026 14:57:53 GMT  
		Size: 15.7 MB (15747998 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d9f4d516bf6b329ffc749b26627f307f07df545a9f2d6f815e1a18202e1fcaba`  
		Last Modified: Sat, 12 Dec 2026 14:57:48 GMT  
		Size: 389.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9be24b3d8a46aedb30d781f15061a6cf2177dba4c7db12bc98cbea1434f29583`  
		Last Modified: Sat, 12 Dec 2026 14:57:49 GMT  
		Size: 1.3 MB (1274028 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3787da5c6da70f0e768b70b9d052ae076ad38c542dc5960e9dc7a32a53b69536`  
		Last Modified: Sat, 12 Dec 2026 14:57:50 GMT  
		Size: 408.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `wordpress:cli-3.0.1-php8.2` - unknown; unknown

```console
$ docker pull wordpress@sha256:80f280c01f2590073ba294a11c021129121bc94d04ca281d0a0baf0c1ac6e408
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **662.8 KB (662776 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:44eb7919501045daa88c44aa5a46ad595903e5a2d6bf3610ae632bd40cccd1e8`

```dockerfile
```

-	Layers:
	-	`sha256:112ecf4f5379a59e7cbc22b119090e7410a91d388e9ca4a277a8406f6d847e0e`  
		Last Modified: Sat, 12 Dec 2026 14:57:48 GMT  
		Size: 620.6 KB (620628 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f09bace0b06a05fb6267267e5dd127e805faa11619b226de6cc15d8a9f6d15b8`  
		Last Modified: Sat, 12 Dec 2026 14:57:48 GMT  
		Size: 42.1 KB (42148 bytes)  
		MIME: application/vnd.in-toto+json

### `wordpress:cli-3.0.1-php8.2` - linux; s390x

```console
$ docker pull wordpress@sha256:b56576d29be1b1e68797d87df2c1fbb4648c70d265a5dbe1102ad83c0b1f22e3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **69.2 MB (69243542 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b7fe804696315da8b85163c90f0b371918741e06c2d127bb1cc706ffc5c4e0b4`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["wp","shell"]`

```dockerfile
# Wed, 16 Dec 2026 02:15:35 GMT
ADD alpine-minirootfs-3.25.1-s390x.tar.gz / # buildkit
# Wed, 16 Dec 2026 02:15:35 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 03:23:54 GMT
ENV PHPIZE_DEPS=autoconf 		dpkg-dev dpkg 		file 		g++ 		gcc 		libc-dev 		make 		pkgconf 		re2c
# Wed, 16 Dec 2026 03:23:54 GMT
RUN apk add --no-cache 		ca-certificates 		curl 		openssl 		tar 		xz # buildkit
# Wed, 16 Dec 2026 03:23:54 GMT
RUN set -eux; 	adduser -u 82 -D -S -G www-data www-data # buildkit
# Wed, 16 Dec 2026 03:23:54 GMT
ENV PHP_INI_DIR=/usr/local/etc/php
# Wed, 16 Dec 2026 03:23:54 GMT
RUN set -eux; 	mkdir -p "$PHP_INI_DIR/conf.d"; 	[ ! -d /var/www/html ]; 	mkdir -p /var/www/html; 	chown www-data:www-data /var/www/html; 	chmod 1777 /var/www/html # buildkit
# Wed, 16 Dec 2026 03:23:54 GMT
ENV PHP_CFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Wed, 16 Dec 2026 03:23:54 GMT
ENV PHP_CPPFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Wed, 16 Dec 2026 03:23:54 GMT
ENV PHP_LDFLAGS=-Wl,-O1 -pie
# Wed, 16 Dec 2026 03:23:54 GMT
ENV GPG_KEYS=39B641343D8C104B2B146DC3F9C39DC0B9698544 E60913E4DF209907D8E30D96659A97C9CF2A795A 1198C0117593497A5EC5C199286AF1F9897469DC
# Wed, 16 Dec 2026 03:23:54 GMT
ENV PHP_VERSION=8.2.36
# Wed, 16 Dec 2026 03:23:54 GMT
ENV PHP_URL=https://www.php.net/distributions/php-8.2.36.tar.xz PHP_ASC_URL=https://www.php.net/distributions/php-8.2.36.tar.xz.asc
# Wed, 16 Dec 2026 03:23:54 GMT
ENV PHP_SHA256=df50a00d2b453096608bf2bd98a9fab9a3df8678a77b93011b65c3cfe9a018fa
# Wed, 16 Dec 2026 03:49:33 GMT
RUN set -eux; 		apk add --no-cache --virtual .fetch-deps gnupg; 		mkdir -p /usr/src; 	cd /usr/src; 		curl -fsSL -o php.tar.xz "$PHP_URL"; 		if [ -n "$PHP_SHA256" ]; then 		echo "$PHP_SHA256 *php.tar.xz" | sha256sum -c -; 	fi; 		curl -fsSL -o php.tar.xz.asc "$PHP_ASC_URL"; 	export GNUPGHOME="$(mktemp -d)"; 	for key in $GPG_KEYS; do 		gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	done; 	gpg --batch --verify php.tar.xz.asc php.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		apk del --no-network .fetch-deps # buildkit
# Wed, 16 Dec 2026 03:49:33 GMT
COPY docker-php-source /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 03:53:01 GMT
RUN set -eux; 	apk add --no-cache --virtual .build-deps 		$PHPIZE_DEPS 		argon2-dev 		coreutils 		curl-dev 		gnu-libiconv-dev 		libsodium-dev 		libxml2-dev 		linux-headers 		oniguruma-dev 		openssl-dev 		readline-dev 		sqlite-dev 	; 		rm -vf /usr/include/iconv.h; 		export 		CFLAGS="$PHP_CFLAGS" 		CPPFLAGS="$PHP_CPPFLAGS" 		LDFLAGS="$PHP_LDFLAGS" 		PHP_BUILD_PROVIDER='https://github.com/docker-library/php' 		PHP_UNAME='Linux - Docker' 	; 	docker-php-source extract; 	cd /usr/src/php; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		'i686-linux-'*) 			export 				CFLAGS="$CFLAGS -msse2 -mfpmath=sse" 				CPPFLAGS="$CPPFLAGS -msse2 -mfpmath=sse" 			; 			;; 	esac; 	test "$PHP_INI_DIR" != "${PHP_INI_DIR%/php}"; 	./configure 		--build="$gnuArch" 		--sysconfdir="${PHP_INI_DIR%/php}" 		--with-config-file-path="$PHP_INI_DIR" 		--with-config-file-scan-dir="$PHP_INI_DIR/conf.d" 				--enable-option-checking=fatal 				--with-mhash 				--with-pic 				--enable-mbstring 		--enable-mysqlnd 		--with-password-argon2 		--with-sodium=shared 		--with-pdo-sqlite=/usr 		--with-sqlite3=/usr 				--with-curl 		--with-iconv=/usr 		--with-openssl 		--with-readline 		--with-zlib 				--enable-phpdbg 		--enable-phpdbg-readline 				--with-pear 				$(test "$gnuArch" = 'riscv64-linux-musl' && echo '--without-pcre-jit') 	; 	make -j "$(nproc)"; 	find -type f -name '*.a' -delete; 	make install; 	find 		/usr/local 		-type f 		-perm '/0111' 		-exec sh -euxc ' 			strip --strip-all "$@" || : 		' -- '{}' + 	; 	make clean; 		cp -v php.ini-* "$PHP_INI_DIR/"; 		cd /; 	docker-php-source delete; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-cache $runDeps; 		apk del --no-network .build-deps; 		pecl update-channels; 	rm -rf /tmp/pear ~/.pearrc; 		php --version # buildkit
# Wed, 16 Dec 2026 03:53:02 GMT
COPY docker-php-ext-* docker-php-entrypoint /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 03:53:03 GMT
RUN docker-php-ext-enable opcache # buildkit
# Wed, 16 Dec 2026 03:53:03 GMT
RUN docker-php-ext-enable sodium # buildkit
# Wed, 16 Dec 2026 03:53:03 GMT
ENTRYPOINT ["docker-php-entrypoint"]
# Wed, 16 Dec 2026 03:53:03 GMT
CMD ["php" "-a"]
# Wed, 16 Dec 2026 05:21:39 GMT
RUN apk add --no-cache 		bash 		less 		mysql-client # buildkit
# Wed, 16 Dec 2026 05:21:39 GMT
RUN set -ex; 	mkdir -p /var/www/html; 	chown -R www-data:www-data /var/www/html # buildkit
# Wed, 16 Dec 2026 05:21:39 GMT
WORKDIR /var/www/html
# Wed, 16 Dec 2026 05:22:30 GMT
RUN set -ex; 		apk add --no-cache --virtual .build-deps 		$PHPIZE_DEPS 		freetype-dev 		icu-dev 		imagemagick-dev libheif-dev 		libavif-dev 		libjpeg-turbo-dev 		libpng-dev 		libwebp-dev 		libzip-dev 	; 		docker-php-ext-configure gd 		--with-avif 		--with-freetype 		--with-jpeg 		--with-webp 	; 	docker-php-ext-install -j "$(nproc)" 		bcmath 		exif 		gd 		intl 		mysqli 		zip 	; 	pecl install imagick-3.8.1; 	docker-php-ext-enable imagick; 	rm -r /tmp/pear; 		out="$(php -r 'exit(0);')"; 	[ -z "$out" ]; 	err="$(php -r 'exit(0);' 3>&1 1>&2 2>&3)"; 	[ -z "$err" ]; 		extDir="$(php -r 'echo ini_get("extension_dir");')"; 	[ -d "$extDir" ]; 	runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive "$extDir" 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .wordpress-phpexts-rundeps $runDeps; 	apk del --no-network .build-deps; 		! { ldd "$extDir"/*.so | grep 'not found'; }; 	err="$(php --version 3>&1 1>&2 2>&3)"; 	[ -z "$err" ] # buildkit
# Wed, 16 Dec 2026 05:22:30 GMT
RUN set -eux; 	{ 		echo 'error_reporting = E_ERROR | E_WARNING | E_PARSE | E_CORE_ERROR | E_CORE_WARNING | E_COMPILE_ERROR | E_COMPILE_WARNING | E_RECOVERABLE_ERROR'; 		echo 'display_errors = Off'; 		echo 'display_startup_errors = Off'; 		echo 'log_errors = On'; 		echo 'error_log = /dev/stderr'; 		echo 'log_errors_max_len = 1024'; 		echo 'ignore_repeated_errors = On'; 		echo 'ignore_repeated_source = Off'; 		echo 'html_errors = Off'; 	} > "$PHP_INI_DIR/conf.d/error-logging.ini" # buildkit
# Wed, 16 Dec 2026 05:22:32 GMT
ENV WORDPRESS_CLI_GPG_KEY=63AF7AA15067C05616FDDD88A3A2E8F226F0BC06
# Wed, 16 Dec 2026 05:22:32 GMT
ENV WORDPRESS_CLI_VERSION=3.0.1
# Wed, 16 Dec 2026 05:22:32 GMT
ENV WORDPRESS_CLI_SHA512=1483f4d6e463633adf961044b8dee3d231e74a5b44351cc37705ae42d48314262bd8f026218347211fab8b515d270f678d9665b97359de90c050403c70b6b66d
# Wed, 16 Dec 2026 05:22:32 GMT
RUN set -ex; 		apk add --no-cache --virtual .fetch-deps 		gnupg 	; 		curl -o /usr/local/bin/wp.gpg -fL "https://github.com/wp-cli/wp-cli/releases/download/v${WORDPRESS_CLI_VERSION}/wp-cli-${WORDPRESS_CLI_VERSION}.phar.gpg"; 		GNUPGHOME="$(mktemp -d)"; export GNUPGHOME; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$WORDPRESS_CLI_GPG_KEY"; 	gpg --batch --decrypt --output /usr/local/bin/wp /usr/local/bin/wp.gpg; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/wp.gpg; unset GNUPGHOME; 		echo "$WORDPRESS_CLI_SHA512 */usr/local/bin/wp" | sha512sum -c -; 	chmod +x /usr/local/bin/wp; 		apk del --no-network .fetch-deps; 		wp --allow-root --version # buildkit
# Wed, 16 Dec 2026 05:22:32 GMT
VOLUME [/var/www/html]
# Wed, 16 Dec 2026 05:22:32 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 05:22:32 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 05:22:32 GMT
USER www-data
# Wed, 16 Dec 2026 05:22:32 GMT
CMD ["wp" "shell"]
```

-	Layers:
	-	`sha256:15783d4c87e5d41f0ea054b413517fb28d6f042d5ac99a8bc085e8977891c600`  
		Last Modified: Wed, 16 Dec 2026 02:15:54 GMT  
		Size: 3.7 MB (3733046 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6050794ba5cb87765516c9fd56b900cb9e43072adf41c9e563255b334b381bf5`  
		Last Modified: Wed, 16 Dec 2026 03:29:14 GMT  
		Size: 3.7 MB (3678106 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:91a50ef39acb23a4a6e89e7c22fda9a332dc754d7d82ce1d0a9fc5c82bee720a`  
		Last Modified: Wed, 16 Dec 2026 03:29:14 GMT  
		Size: 944.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:be61d51ce7f66179d18bcb8c9f43b9583f43beed884508ecfb0d489d735fcd7b`  
		Last Modified: Wed, 16 Dec 2026 03:29:14 GMT  
		Size: 220.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:edc740afb9885f2c92723ec3c62fe487b84387d244ee069b2cf3c315a761c9ee`  
		Last Modified: Wed, 16 Dec 2026 03:53:17 GMT  
		Size: 12.3 MB (12252951 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fdd6420d56e4247223d0259ea03e5133935b2c837fad16c34debba343b0bced3`  
		Last Modified: Wed, 16 Dec 2026 03:53:17 GMT  
		Size: 488.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6bac37e2eed33bf42ae07f9fcd56bbfe9a13a464a0ac91926125280192eb5762`  
		Last Modified: Wed, 16 Dec 2026 03:53:17 GMT  
		Size: 17.3 MB (17292927 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cf82dbfbebff294a1352a242fff0fcfeaefd89050b69d6a4e986c8e35100f7c5`  
		Last Modified: Wed, 16 Dec 2026 03:53:17 GMT  
		Size: 2.4 KB (2448 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8a7ea8877b6ecf00512527ed6b78e67bab63d5dfe689c074ac641a360326d056`  
		Last Modified: Wed, 16 Dec 2026 03:53:18 GMT  
		Size: 22.2 KB (22165 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:31248ddd61b6cf78880ae4fd03007132a1fc8c1b7f0428cfdbdd5182e2775822`  
		Last Modified: Wed, 16 Dec 2026 03:53:18 GMT  
		Size: 22.2 KB (22173 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6b4d1d3d9e2456f0cd740897a49094ca7e837f9ca4e081d70821cf0d664e5a21`  
		Last Modified: Wed, 16 Dec 2026 05:22:46 GMT  
		Size: 13.2 MB (13211110 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5a21df0b44fe13561fadd870bfcfb4dd672417ba206cd1f8353dc9082984f9c2`  
		Last Modified: Wed, 16 Dec 2026 05:22:46 GMT  
		Size: 17.8 MB (17752177 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ddb463c118e2a7d5bd94929a27eaee2953bc760a2ed26d00abf4c5c7661f4e83`  
		Last Modified: Wed, 16 Dec 2026 05:22:46 GMT  
		Size: 387.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8e80ce6c293d96a21a55864177d2abc6a758e0b56886aff5c7dc2f666058b285`  
		Last Modified: Wed, 16 Dec 2026 05:22:46 GMT  
		Size: 1.3 MB (1273929 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ea9bc9e42f87ac80c9366299ccb772b3c81f266d556f08dcc548dc40d507469e`  
		Last Modified: Wed, 16 Dec 2026 05:22:47 GMT  
		Size: 407.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `wordpress:cli-3.0.1-php8.2` - unknown; unknown

```console
$ docker pull wordpress@sha256:45cfdfe994aa271056b3ff6d195f9c9a8d8a0a34fd92743a573d4e4356f981c5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **695.0 KB (694960 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4e2bdeef274b7acfa93c40976e5304bfcd747d8118a856530ad479fec8253a9e`

```dockerfile
```

-	Layers:
	-	`sha256:5e5f7f65fea879a7c122ec8109addbbdb443f076d3362bc0c382207c4be1a884`  
		Last Modified: Wed, 16 Dec 2026 05:22:46 GMT  
		Size: 652.9 KB (652863 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b174d951ff0842c55ccea92956c24d3a67ef2004dff5ff03fe22be5c6650d015`  
		Last Modified: Wed, 16 Dec 2026 05:22:46 GMT  
		Size: 42.1 KB (42097 bytes)  
		MIME: application/vnd.in-toto+json
