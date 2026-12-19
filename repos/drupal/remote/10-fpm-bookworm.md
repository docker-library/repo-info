## `drupal:10-fpm-bookworm`

```console
$ docker pull drupal@sha256:2bcd5d28344bf39f7c9cd3e1dd514eb0d04dcb5f35df5f1234cc85c82402bea4
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 10
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `drupal:10-fpm-bookworm` - linux; amd64

```console
$ docker pull drupal@sha256:0542eb56ac76f4115e09af78d8c836a2135ecaff4cafaeaec63e9765813c159e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **209.1 MB (209132009 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5870ab6bf279e6ccfffaf00606108ae88ae3f646d9e7223ca11a516a112c05a4`
-	Entrypoint: `["docker-php-entrypoint"]`
-	Default Command: `["php-fpm"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:19:36 GMT
RUN set -eux; 	{ 		echo 'Package: php*'; 		echo 'Pin: release *'; 		echo 'Pin-Priority: -1'; 	} > /etc/apt/preferences.d/no-debian-php # buildkit
# Sat, 19 Dec 2026 02:19:49 GMT
ENV PHPIZE_DEPS=autoconf 		dpkg-dev 		file 		g++ 		gcc 		libc-dev 		make 		pkgconf 		re2c
# Sat, 19 Dec 2026 02:19:49 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		$PHPIZE_DEPS 		ca-certificates 		curl 		xz-utils 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:19:49 GMT
ENV PHP_INI_DIR=/usr/local/etc/php
# Sat, 19 Dec 2026 02:19:49 GMT
RUN set -eux; 	mkdir -p "$PHP_INI_DIR/conf.d"; 	[ ! -d /var/www/html ]; 	mkdir -p /var/www/html; 	chown www-data:www-data /var/www/html; 	chmod 1777 /var/www/html # buildkit
# Sat, 19 Dec 2026 02:19:49 GMT
ENV PHP_CFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Sat, 19 Dec 2026 02:19:49 GMT
ENV PHP_CPPFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Sat, 19 Dec 2026 02:19:49 GMT
ENV PHP_LDFLAGS=-Wl,-O1 -pie
# Sat, 19 Dec 2026 02:19:49 GMT
ENV GPG_KEYS=AFD8691FDAEDF03BDF6E460563F15A9B715376CA 9D7F99A0CB8F05C8A6958D6256A97AF7600A39A6 0616E93D95AF471243E26761770426E17EBBB3DD
# Sat, 19 Dec 2026 02:19:49 GMT
ENV PHP_VERSION=8.4.29
# Sat, 19 Dec 2026 02:19:49 GMT
ENV PHP_URL=https://www.php.net/distributions/php-8.4.29.tar.xz PHP_ASC_URL=https://www.php.net/distributions/php-8.4.29.tar.xz.asc
# Sat, 19 Dec 2026 02:19:49 GMT
ENV PHP_SHA256=f9b561a9990affaf48d0bec376a6b8c15c3324db0eac178b2a90a31bd285db47
# Sat, 19 Dec 2026 02:25:28 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends gnupg; 	rm -rf /var/lib/apt/lists/*; 		mkdir -p /usr/src; 	cd /usr/src; 		curl -fsSL -o php.tar.xz "$PHP_URL"; 		if [ -n "$PHP_SHA256" ]; then 		echo "$PHP_SHA256 *php.tar.xz" | sha256sum -c -; 	fi; 		curl -fsSL -o php.tar.xz.asc "$PHP_ASC_URL"; 	export GNUPGHOME="$(mktemp -d)"; 	for key in $GPG_KEYS; do 		gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	done; 	gpg --batch --verify php.tar.xz.asc php.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false # buildkit
# Sat, 19 Dec 2026 02:25:28 GMT
COPY docker-php-source /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:27:46 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		libargon2-dev 		libcurl4-openssl-dev 		libonig-dev 		libreadline-dev 		libsodium-dev 		libsqlite3-dev 		libssl-dev 		libxml2-dev 		zlib1g-dev 	; 		export 		CFLAGS="$PHP_CFLAGS" 		CPPFLAGS="$PHP_CPPFLAGS" 		LDFLAGS="$PHP_LDFLAGS" 		PHP_BUILD_PROVIDER='https://github.com/docker-library/php' 		PHP_UNAME='Linux - Docker' 	; 	docker-php-source extract; 	cd /usr/src/php; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	debMultiarch="$(dpkg-architecture --query DEB_BUILD_MULTIARCH)"; 	if [ ! -d /usr/include/curl ]; then 		ln -sT "/usr/include/$debMultiarch/curl" /usr/local/include/curl; 	fi; 	case "$gnuArch" in 		'i686-linux-'*) 			export 				CFLAGS="$CFLAGS -msse2 -mfpmath=sse" 				CPPFLAGS="$CPPFLAGS -msse2 -mfpmath=sse" 			; 			;; 	esac; 	test "$PHP_INI_DIR" != "${PHP_INI_DIR%/php}"; 	./configure 		--build="$gnuArch" 		--sysconfdir="${PHP_INI_DIR%/php}" 		--with-config-file-path="$PHP_INI_DIR" 		--with-config-file-scan-dir="$PHP_INI_DIR/conf.d" 				--enable-option-checking=fatal 				--with-mhash 				--with-pic 				--enable-mbstring 		--enable-mysqlnd 		--with-password-argon2 		--with-sodium=shared 		--with-pdo-sqlite=/usr 		--with-sqlite3=/usr 				--with-curl 		--with-iconv 		--with-openssl 		--with-readline 		--with-zlib 				--disable-phpdbg 				--with-pear 				--with-libdir="lib/$debMultiarch" 				--disable-cgi 				--enable-fpm 		--with-fpm-user=www-data 		--with-fpm-group=www-data 	; 	make -j "$(nproc)"; 	find -type f -name '*.a' -delete; 	make install; 	find 		/usr/local 		-type f 		-perm '/0111' 		-exec sh -euxc ' 			strip --strip-all "$@" || : 		' -- '{}' + 	; 	make clean; 		cp -v php.ini-* "$PHP_INI_DIR/"; 		cd /; 	docker-php-source delete; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -rt dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		pecl update-channels; 	rm -rf /tmp/pear ~/.pearrc; 		php --version # buildkit
# Sat, 19 Dec 2026 02:27:46 GMT
COPY docker-php-ext-* docker-php-entrypoint /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:27:46 GMT
RUN docker-php-ext-enable opcache # buildkit
# Sat, 19 Dec 2026 02:27:47 GMT
RUN docker-php-ext-enable sodium # buildkit
# Sat, 19 Dec 2026 02:27:47 GMT
ENTRYPOINT ["docker-php-entrypoint"]
# Sat, 19 Dec 2026 02:27:47 GMT
WORKDIR /var/www/html
# Sat, 19 Dec 2026 02:27:47 GMT
RUN set -eux; 	cd "${PHP_INI_DIR%/php}"; 		cp -v php-fpm.conf.default php-fpm.conf; 	cp -v php-fpm.d/www.conf.default php-fpm.d/www.conf; 		grep -E '^listen = 127.0.0.1:9000' php-fpm.d/www.conf; 	sed -ri 's/^(listen = 127.0.0.1:9000)/;\1/' php-fpm.d/www.conf; 	grep -E '^;listen = 127.0.0.1:9000' php-fpm.d/www.conf; 		{ 		echo '[global]'; 		echo 'error_log = /proc/self/fd/2'; 		echo; echo '; https://github.com/docker-library/php/pull/725#issuecomment-443540114'; echo 'log_limit = 8192'; 		echo; 		echo '[www]'; 		echo '; php-fpm closes STDOUT on startup, so sending logs to /proc/self/fd/1 does not work.'; 		echo '; https://bugs.php.net/bug.php?id=73886'; 		echo 'access.log = /proc/self/fd/2'; 		echo; 		echo 'clear_env = no'; 		echo; 		echo '; Ensure worker stdout and stderr are sent to the main error log.'; 		echo 'catch_workers_output = yes'; 		echo 'decorate_workers_output = no'; 		echo; 		echo '; default listen address for easy override in later php-fpm.d/*.conf files'; 		echo 'listen = 9000'; 	} | tee php-fpm.d/docker.conf; 	{ 		echo '[global]'; 		echo 'daemonize = no'; 		echo; 		echo '; the [www] ini section below is for backwards compatibility and will be removed in 8.6+'; 		echo '[www]'; 	} | tee php-fpm.d/zz-docker.conf; 	mkdir -p "$PHP_INI_DIR/conf.d"; 	{ 		echo '; https://github.com/docker-library/php/issues/878#issuecomment-938595965'; 		echo 'fastcgi.logging = Off'; 	} > "$PHP_INI_DIR/conf.d/docker-fpm.ini" # buildkit
# Sat, 19 Dec 2026 02:27:47 GMT
STOPSIGNAL SIGQUIT
# Sat, 19 Dec 2026 02:27:47 GMT
EXPOSE map[9000/tcp:{}]
# Sat, 19 Dec 2026 02:27:47 GMT
CMD ["php-fpm"]
# Sat, 19 Dec 2026 03:30:28 GMT
RUN set -eux; 		if command -v a2enmod; then 		a2enmod expires rewrite; 	fi; 		savedAptMark="$(apt-mark showmanual)"; 		apt-get update; 	apt-get install -y --no-install-recommends 		libavif-dev 		libfreetype6-dev 		libjpeg-dev 		libpng-dev 		libpq-dev 		libwebp-dev 		libzip-dev 	; 		docker-php-ext-configure gd 		--with-avif 		--with-freetype 		--with-jpeg=/usr 		--with-webp 	; 		docker-php-ext-install -j "$(nproc)" 		gd 		pdo_mysql 		pdo_pgsql 		zip 	; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	ldd "$(php -r 'echo ini_get("extension_dir");')"/*.so 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query -S 		| cut -d: -f1 		| sort -u 		| xargs -rt apt-mark manual; 		apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:30:28 GMT
RUN { 		echo 'opcache.memory_consumption=128'; 		echo 'opcache.interned_strings_buffer=8'; 		echo 'opcache.max_accelerated_files=4000'; 		echo 'opcache.revalidate_freq=60'; 	} > /usr/local/etc/php/conf.d/opcache-recommended.ini # buildkit
# Sat, 19 Dec 2026 03:30:28 GMT
COPY /usr/bin/composer /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 03:30:28 GMT
ENV DRUPAL_VERSION=10.6.24
# Sat, 19 Dec 2026 03:30:28 GMT
ENV COMPOSER_ALLOW_SUPERUSER=1
# Sat, 19 Dec 2026 03:30:28 GMT
WORKDIR /opt/drupal
# Sat, 19 Dec 2026 03:30:34 GMT
RUN set -eux; 	export COMPOSER_HOME="$(mktemp -d)"; 	composer create-project --no-interaction "drupal/recommended-project:$DRUPAL_VERSION" ./; 	composer check-platform-reqs; 	chown -R www-data:www-data web/sites web/modules web/themes; 	rmdir /var/www/html; 	ln -sf /opt/drupal/web /var/www/html; 	rm -rf "$COMPOSER_HOME" # buildkit
# Sat, 19 Dec 2026 03:30:34 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/opt/drupal/vendor/bin
```

-	Layers:
	-	`sha256:4f533ded413922a274cb1da49863b31e97ccade8007d1238b7644a7534bc3200`  
		Last Modified: Sat, 19 Dec 2026 01:16:14 GMT  
		Size: 28.3 MB (28253783 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2dab50373c1900cdc4ee42f144e86aa888c70260d4234b57f9e86fd98df55790`  
		Last Modified: Sat, 19 Dec 2026 02:22:22 GMT  
		Size: 224.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c77b9311b40d34ef1c2dd74f12cad572b5bcd0af980f25e580cf12f498548199`  
		Last Modified: Sat, 19 Dec 2026 02:22:26 GMT  
		Size: 104.2 MB (104156265 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eaccbdae29a5d247a9c5db4a488147244d2a67eeb9312d6c292c46ecb453337c`  
		Last Modified: Sat, 19 Dec 2026 02:22:22 GMT  
		Size: 226.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9e4ea1d433770878eb4383b64a1478fe44b3718f332e3c10a0e462fbcf8395b5`  
		Last Modified: Sat, 19 Dec 2026 02:27:59 GMT  
		Size: 14.1 MB (14093383 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6438bb6d031b6c346166232fde067c21bec514e9d8bcf6bac5c0da32af4a8344`  
		Last Modified: Sat, 19 Dec 2026 02:27:59 GMT  
		Size: 486.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3f5ed51f7d7621d2546df43abf9cd236827d2da590a84ad426ccc189c58648e9`  
		Last Modified: Sat, 19 Dec 2026 02:28:00 GMT  
		Size: 29.8 MB (29846320 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cd2aa7a74d711e06186de5c5ade9a062ee014eb86dee450b32297d3e7e8a0925`  
		Last Modified: Sat, 19 Dec 2026 02:27:59 GMT  
		Size: 2.5 KB (2451 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:210223ac04930250445b5e0d98e4209beb751841d3b07f6b752c063b10677e40`  
		Last Modified: Sat, 19 Dec 2026 02:28:00 GMT  
		Size: 248.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f4dea84ab71fa1abb0f940ca47f809d8cdfebeec24842cc300da8f80bf560a88`  
		Last Modified: Sat, 19 Dec 2026 02:28:00 GMT  
		Size: 242.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ac02da3a9b9d7f92236484cc8f6f4f1f67debc0ce574ca7bc061331ca79add96`  
		Last Modified: Sat, 19 Dec 2026 02:28:01 GMT  
		Size: 9.3 KB (9267 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b018b08351ac506934c821aa9eb5884ad967eda807de465b3292614f301f63a8`  
		Last Modified: Sat, 19 Dec 2026 03:31:37 GMT  
		Size: 9.7 MB (9696152 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b868e2fefb92a26f9fd206b82581ef1b19dcd61116e0be3edcaac9066f65c3ae`  
		Last Modified: Sat, 19 Dec 2026 03:31:37 GMT  
		Size: 313.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1423663d33f4ec0e8cb262569afb64f8a1a08bbfb6c80d5eb1504d30975f1712`  
		Last Modified: Sat, 19 Dec 2026 03:31:37 GMT  
		Size: 882.1 KB (882085 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7615d11f2cf0ac5f7464981cff12035d9d82885b268f013f3b4f5a44516caa5b`  
		Last Modified: Sat, 19 Dec 2026 03:31:37 GMT  
		Size: 113.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24e0e9b99793005764facb40a8aaff9d8fd398f6da3f971f9fa808e805d82fbd`  
		Last Modified: Sat, 19 Dec 2026 03:31:39 GMT  
		Size: 22.2 MB (22190419 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `drupal:10-fpm-bookworm` - unknown; unknown

```console
$ docker pull drupal@sha256:9bff2cb62ae6d770f40ae241ebc0a09eed05e77c8249d88154258c0b76515706
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.8 MB (6751365 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8abec7f1e81a0e31bfed7cb93d80e1c54b9c680e7457e0eb710dd67e9af4c26d`

```dockerfile
```

-	Layers:
	-	`sha256:925553059c64ab1cbb598b626a874ad580539e35869983b854475a2e2153cfec`  
		Last Modified: Sat, 19 Dec 2026 03:31:37 GMT  
		Size: 6.7 MB (6716098 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5682968cf677ad9f9c645b410a64670b44a8d4d00a5593fabd11ffeb08891244`  
		Last Modified: Sat, 19 Dec 2026 03:31:37 GMT  
		Size: 35.3 KB (35267 bytes)  
		MIME: application/vnd.in-toto+json

### `drupal:10-fpm-bookworm` - linux; arm variant v7

```console
$ docker pull drupal@sha256:0cfabffb7fc10def8e6bc6b3baa153bc52bb64964029da98dbaf04edc67875cd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **175.1 MB (175093367 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:552bed0b69e33254d7ccaa559d0b1a633b1c4346d0370b6e23f39f5ad8efdb77`
-	Entrypoint: `["docker-php-entrypoint"]`
-	Default Command: `["php-fpm"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'bookworm' '@1795392000'
# Thu, 17 Dec 2026 15:01:43 GMT
RUN set -eux; 	{ 		echo 'Package: php*'; 		echo 'Pin: release *'; 		echo 'Pin-Priority: -1'; 	} > /etc/apt/preferences.d/no-debian-php # buildkit
# Thu, 17 Dec 2026 15:02:03 GMT
ENV PHPIZE_DEPS=autoconf 		dpkg-dev 		file 		g++ 		gcc 		libc-dev 		make 		pkgconf 		re2c
# Thu, 17 Dec 2026 15:02:03 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		$PHPIZE_DEPS 		ca-certificates 		curl 		xz-utils 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 17 Dec 2026 15:02:03 GMT
ENV PHP_INI_DIR=/usr/local/etc/php
# Thu, 17 Dec 2026 15:02:03 GMT
RUN set -eux; 	mkdir -p "$PHP_INI_DIR/conf.d"; 	[ ! -d /var/www/html ]; 	mkdir -p /var/www/html; 	chown www-data:www-data /var/www/html; 	chmod 1777 /var/www/html # buildkit
# Thu, 17 Dec 2026 15:02:03 GMT
ENV PHP_CFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Thu, 17 Dec 2026 15:02:03 GMT
ENV PHP_CPPFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Thu, 17 Dec 2026 15:02:03 GMT
ENV PHP_LDFLAGS=-Wl,-O1 -pie
# Thu, 17 Dec 2026 15:02:03 GMT
ENV GPG_KEYS=AFD8691FDAEDF03BDF6E460563F15A9B715376CA 9D7F99A0CB8F05C8A6958D6256A97AF7600A39A6 0616E93D95AF471243E26761770426E17EBBB3DD
# Thu, 17 Dec 2026 15:02:03 GMT
ENV PHP_VERSION=8.4.29
# Thu, 17 Dec 2026 15:02:03 GMT
ENV PHP_URL=https://www.php.net/distributions/php-8.4.29.tar.xz PHP_ASC_URL=https://www.php.net/distributions/php-8.4.29.tar.xz.asc
# Thu, 17 Dec 2026 15:02:03 GMT
ENV PHP_SHA256=f9b561a9990affaf48d0bec376a6b8c15c3324db0eac178b2a90a31bd285db47
# Thu, 17 Dec 2026 15:09:22 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends gnupg; 	rm -rf /var/lib/apt/lists/*; 		mkdir -p /usr/src; 	cd /usr/src; 		curl -fsSL -o php.tar.xz "$PHP_URL"; 		if [ -n "$PHP_SHA256" ]; then 		echo "$PHP_SHA256 *php.tar.xz" | sha256sum -c -; 	fi; 		curl -fsSL -o php.tar.xz.asc "$PHP_ASC_URL"; 	export GNUPGHOME="$(mktemp -d)"; 	for key in $GPG_KEYS; do 		gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	done; 	gpg --batch --verify php.tar.xz.asc php.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false # buildkit
# Thu, 17 Dec 2026 15:09:22 GMT
COPY docker-php-source /usr/local/bin/ # buildkit
# Thu, 17 Dec 2026 15:12:05 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		libargon2-dev 		libcurl4-openssl-dev 		libonig-dev 		libreadline-dev 		libsodium-dev 		libsqlite3-dev 		libssl-dev 		libxml2-dev 		zlib1g-dev 	; 		export 		CFLAGS="$PHP_CFLAGS" 		CPPFLAGS="$PHP_CPPFLAGS" 		LDFLAGS="$PHP_LDFLAGS" 		PHP_BUILD_PROVIDER='https://github.com/docker-library/php' 		PHP_UNAME='Linux - Docker' 	; 	docker-php-source extract; 	cd /usr/src/php; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	debMultiarch="$(dpkg-architecture --query DEB_BUILD_MULTIARCH)"; 	if [ ! -d /usr/include/curl ]; then 		ln -sT "/usr/include/$debMultiarch/curl" /usr/local/include/curl; 	fi; 	case "$gnuArch" in 		'i686-linux-'*) 			export 				CFLAGS="$CFLAGS -msse2 -mfpmath=sse" 				CPPFLAGS="$CPPFLAGS -msse2 -mfpmath=sse" 			; 			;; 	esac; 	test "$PHP_INI_DIR" != "${PHP_INI_DIR%/php}"; 	./configure 		--build="$gnuArch" 		--sysconfdir="${PHP_INI_DIR%/php}" 		--with-config-file-path="$PHP_INI_DIR" 		--with-config-file-scan-dir="$PHP_INI_DIR/conf.d" 				--enable-option-checking=fatal 				--with-mhash 				--with-pic 				--enable-mbstring 		--enable-mysqlnd 		--with-password-argon2 		--with-sodium=shared 		--with-pdo-sqlite=/usr 		--with-sqlite3=/usr 				--with-curl 		--with-iconv 		--with-openssl 		--with-readline 		--with-zlib 				--disable-phpdbg 				--with-pear 				--with-libdir="lib/$debMultiarch" 				--disable-cgi 				--enable-fpm 		--with-fpm-user=www-data 		--with-fpm-group=www-data 	; 	make -j "$(nproc)"; 	find -type f -name '*.a' -delete; 	make install; 	find 		/usr/local 		-type f 		-perm '/0111' 		-exec sh -euxc ' 			strip --strip-all "$@" || : 		' -- '{}' + 	; 	make clean; 		cp -v php.ini-* "$PHP_INI_DIR/"; 		cd /; 	docker-php-source delete; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -rt dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		pecl update-channels; 	rm -rf /tmp/pear ~/.pearrc; 		php --version # buildkit
# Thu, 17 Dec 2026 15:12:05 GMT
COPY docker-php-ext-* docker-php-entrypoint /usr/local/bin/ # buildkit
# Thu, 17 Dec 2026 15:12:05 GMT
RUN docker-php-ext-enable opcache # buildkit
# Thu, 17 Dec 2026 15:12:06 GMT
RUN docker-php-ext-enable sodium # buildkit
# Thu, 17 Dec 2026 15:12:06 GMT
ENTRYPOINT ["docker-php-entrypoint"]
# Thu, 17 Dec 2026 15:12:06 GMT
WORKDIR /var/www/html
# Thu, 17 Dec 2026 15:12:06 GMT
RUN set -eux; 	cd "${PHP_INI_DIR%/php}"; 		cp -v php-fpm.conf.default php-fpm.conf; 	cp -v php-fpm.d/www.conf.default php-fpm.d/www.conf; 		grep -E '^listen = 127.0.0.1:9000' php-fpm.d/www.conf; 	sed -ri 's/^(listen = 127.0.0.1:9000)/;\1/' php-fpm.d/www.conf; 	grep -E '^;listen = 127.0.0.1:9000' php-fpm.d/www.conf; 		{ 		echo '[global]'; 		echo 'error_log = /proc/self/fd/2'; 		echo; echo '; https://github.com/docker-library/php/pull/725#issuecomment-443540114'; echo 'log_limit = 8192'; 		echo; 		echo '[www]'; 		echo '; php-fpm closes STDOUT on startup, so sending logs to /proc/self/fd/1 does not work.'; 		echo '; https://bugs.php.net/bug.php?id=73886'; 		echo 'access.log = /proc/self/fd/2'; 		echo; 		echo 'clear_env = no'; 		echo; 		echo '; Ensure worker stdout and stderr are sent to the main error log.'; 		echo 'catch_workers_output = yes'; 		echo 'decorate_workers_output = no'; 		echo; 		echo '; default listen address for easy override in later php-fpm.d/*.conf files'; 		echo 'listen = 9000'; 	} | tee php-fpm.d/docker.conf; 	{ 		echo '[global]'; 		echo 'daemonize = no'; 		echo; 		echo '; the [www] ini section below is for backwards compatibility and will be removed in 8.6+'; 		echo '[www]'; 	} | tee php-fpm.d/zz-docker.conf; 	mkdir -p "$PHP_INI_DIR/conf.d"; 	{ 		echo '; https://github.com/docker-library/php/issues/878#issuecomment-938595965'; 		echo 'fastcgi.logging = Off'; 	} > "$PHP_INI_DIR/conf.d/docker-fpm.ini" # buildkit
# Thu, 17 Dec 2026 15:12:06 GMT
STOPSIGNAL SIGQUIT
# Thu, 17 Dec 2026 15:12:06 GMT
EXPOSE map[9000/tcp:{}]
# Thu, 17 Dec 2026 15:12:06 GMT
CMD ["php-fpm"]
# Fri, 18 Dec 2026 23:03:47 GMT
RUN set -eux; 		if command -v a2enmod; then 		a2enmod expires rewrite; 	fi; 		savedAptMark="$(apt-mark showmanual)"; 		apt-get update; 	apt-get install -y --no-install-recommends 		libavif-dev 		libfreetype6-dev 		libjpeg-dev 		libpng-dev 		libpq-dev 		libwebp-dev 		libzip-dev 	; 		docker-php-ext-configure gd 		--with-avif 		--with-freetype 		--with-jpeg=/usr 		--with-webp 	; 		docker-php-ext-install -j "$(nproc)" 		gd 		pdo_mysql 		pdo_pgsql 		zip 	; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	ldd "$(php -r 'echo ini_get("extension_dir");')"/*.so 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query -S 		| cut -d: -f1 		| sort -u 		| xargs -rt apt-mark manual; 		apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 18 Dec 2026 23:03:48 GMT
RUN { 		echo 'opcache.memory_consumption=128'; 		echo 'opcache.interned_strings_buffer=8'; 		echo 'opcache.max_accelerated_files=4000'; 		echo 'opcache.revalidate_freq=60'; 	} > /usr/local/etc/php/conf.d/opcache-recommended.ini # buildkit
# Fri, 18 Dec 2026 23:03:48 GMT
COPY /usr/bin/composer /usr/local/bin/ # buildkit
# Fri, 18 Dec 2026 23:03:48 GMT
ENV DRUPAL_VERSION=10.6.24
# Fri, 18 Dec 2026 23:03:48 GMT
ENV COMPOSER_ALLOW_SUPERUSER=1
# Fri, 18 Dec 2026 23:03:48 GMT
WORKDIR /opt/drupal
# Fri, 18 Dec 2026 23:05:30 GMT
RUN set -eux; 	export COMPOSER_HOME="$(mktemp -d)"; 	composer create-project --no-interaction "drupal/recommended-project:$DRUPAL_VERSION" ./; 	composer check-platform-reqs; 	chown -R www-data:www-data web/sites web/modules web/themes; 	rmdir /var/www/html; 	ln -sf /opt/drupal/web /var/www/html; 	rm -rf "$COMPOSER_HOME" # buildkit
# Fri, 18 Dec 2026 23:05:30 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/opt/drupal/vendor/bin
```

-	Layers:
	-	`sha256:dbe4636f037e07987ed4c9269c75a4aa8678e0b031a1905bc2239bdd57cdf136`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 24.0 MB (23961330 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f6934c4cb5c2a54c2d86e06acd75120293fcb31c44403b101e3498657ca39b4a`  
		Last Modified: Thu, 17 Dec 2026 15:05:20 GMT  
		Size: 226.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:97723d40045a2a248bd2562c691f5452f98790020bbe2e2e348e236b78128779`  
		Last Modified: Thu, 17 Dec 2026 15:05:23 GMT  
		Size: 80.5 MB (80538089 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:89f8531ff63268c34ce401917026089ecf63836c1de0d3087332b8a56ecf30e5`  
		Last Modified: Thu, 17 Dec 2026 15:05:20 GMT  
		Size: 225.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9842893959815c7ade1a02b765979774e3270e56570c996353b52721e223360f`  
		Last Modified: Thu, 17 Dec 2026 15:12:20 GMT  
		Size: 14.1 MB (14091867 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c4e75df0db8303446dc8be096d2779af080e96d58c92a9ed338529a7a630d69f`  
		Last Modified: Thu, 17 Dec 2026 15:12:19 GMT  
		Size: 487.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:019d7e4d7fa47f6cace07e685206afb552afa62a1a0a959abfb7860654b42857`  
		Last Modified: Thu, 17 Dec 2026 15:12:20 GMT  
		Size: 27.1 MB (27102923 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:67bb7d50c40af03027cb261a4d7fcc108111e5ff6d05064b0e60302f40de3645`  
		Last Modified: Thu, 17 Dec 2026 15:12:19 GMT  
		Size: 2.5 KB (2453 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c29109327c972c53528251f93fdaa71e6496acf00e07100f9860cbb01eb86bbe`  
		Last Modified: Thu, 17 Dec 2026 15:12:20 GMT  
		Size: 251.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ddfee2c170fadc6d863db98dc0175f80979813d16e31b65216c2716361949a24`  
		Last Modified: Thu, 17 Dec 2026 15:12:20 GMT  
		Size: 246.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5eb793e0c707144bd75740bc8e7cea5e3dcc14821d42f4dd0d5b8d1faa7ea5a6`  
		Last Modified: Thu, 17 Dec 2026 15:12:21 GMT  
		Size: 9.3 KB (9270 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e4fc259c18d1761adb6ce4cb855e35bfe496bcf7c52a5ea4325310fa5bd65066`  
		Last Modified: Fri, 18 Dec 2026 23:05:14 GMT  
		Size: 6.3 MB (6312896 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8b11659d659b24146e8c0c5153c30662da80ef435e5f5883e8b553174f269c7a`  
		Last Modified: Fri, 18 Dec 2026 23:05:14 GMT  
		Size: 318.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0a02a5f9aea7dc218543e9cdea2b1c928fb5b35ade88877897e04ed0dbfc6ae9`  
		Last Modified: Fri, 18 Dec 2026 23:05:14 GMT  
		Size: 882.1 KB (882090 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1e04c31d1830dc9a28c30c68fb48db8d4cd3791e42c03f2603a9488228f2e7d1`  
		Last Modified: Fri, 18 Dec 2026 23:05:14 GMT  
		Size: 114.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:74c41be9ebe9683e793380f32febad9e85265459235ace1bb86c5c43f8016e09`  
		Last Modified: Fri, 18 Dec 2026 23:06:44 GMT  
		Size: 22.2 MB (22190550 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `drupal:10-fpm-bookworm` - unknown; unknown

```console
$ docker pull drupal@sha256:6579a4048b9558a8e53c2fe8a7a03c178fcd896905153f8e377ed681dcb42885
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.6 MB (6557097 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fe272f5694144623a341eae90e43c7f347db326fda6fc9ac2be37a2431ad4fd0`

```dockerfile
```

-	Layers:
	-	`sha256:5be8379575593fa57b77b24d12f6ed3979af47bd0311d07bc50e180ac5ef7426`  
		Last Modified: Fri, 18 Dec 2026 23:06:43 GMT  
		Size: 6.5 MB (6521692 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6d24158640b2e8a8700cceb0fef9a0ffd68983f86bb409901419baf5e573c3cd`  
		Last Modified: Fri, 18 Dec 2026 23:06:43 GMT  
		Size: 35.4 KB (35405 bytes)  
		MIME: application/vnd.in-toto+json

### `drupal:10-fpm-bookworm` - linux; arm64 variant v8

```console
$ docker pull drupal@sha256:048ce1f2bc3d2f123ebcd3cf047c152af580614a1664281ee5fd2b3d724e9289
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **200.4 MB (200399477 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:178f0f03e58f618a48410919e8b6786e470e7641891a3ed74303df9a80333eb2`
-	Entrypoint: `["docker-php-entrypoint"]`
-	Default Command: `["php-fpm"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:23:00 GMT
RUN set -eux; 	{ 		echo 'Package: php*'; 		echo 'Pin: release *'; 		echo 'Pin-Priority: -1'; 	} > /etc/apt/preferences.d/no-debian-php # buildkit
# Sat, 19 Dec 2026 02:23:17 GMT
ENV PHPIZE_DEPS=autoconf 		dpkg-dev 		file 		g++ 		gcc 		libc-dev 		make 		pkgconf 		re2c
# Sat, 19 Dec 2026 02:23:17 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		$PHPIZE_DEPS 		ca-certificates 		curl 		xz-utils 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:23:17 GMT
ENV PHP_INI_DIR=/usr/local/etc/php
# Sat, 19 Dec 2026 02:23:17 GMT
RUN set -eux; 	mkdir -p "$PHP_INI_DIR/conf.d"; 	[ ! -d /var/www/html ]; 	mkdir -p /var/www/html; 	chown www-data:www-data /var/www/html; 	chmod 1777 /var/www/html # buildkit
# Sat, 19 Dec 2026 02:23:17 GMT
ENV PHP_CFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Sat, 19 Dec 2026 02:23:17 GMT
ENV PHP_CPPFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Sat, 19 Dec 2026 02:23:17 GMT
ENV PHP_LDFLAGS=-Wl,-O1 -pie
# Sat, 19 Dec 2026 02:23:17 GMT
ENV GPG_KEYS=AFD8691FDAEDF03BDF6E460563F15A9B715376CA 9D7F99A0CB8F05C8A6958D6256A97AF7600A39A6 0616E93D95AF471243E26761770426E17EBBB3DD
# Sat, 19 Dec 2026 02:23:17 GMT
ENV PHP_VERSION=8.4.29
# Sat, 19 Dec 2026 02:23:17 GMT
ENV PHP_URL=https://www.php.net/distributions/php-8.4.29.tar.xz PHP_ASC_URL=https://www.php.net/distributions/php-8.4.29.tar.xz.asc
# Sat, 19 Dec 2026 02:23:17 GMT
ENV PHP_SHA256=f9b561a9990affaf48d0bec376a6b8c15c3324db0eac178b2a90a31bd285db47
# Sat, 19 Dec 2026 02:27:05 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends gnupg; 	rm -rf /var/lib/apt/lists/*; 		mkdir -p /usr/src; 	cd /usr/src; 		curl -fsSL -o php.tar.xz "$PHP_URL"; 		if [ -n "$PHP_SHA256" ]; then 		echo "$PHP_SHA256 *php.tar.xz" | sha256sum -c -; 	fi; 		curl -fsSL -o php.tar.xz.asc "$PHP_ASC_URL"; 	export GNUPGHOME="$(mktemp -d)"; 	for key in $GPG_KEYS; do 		gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	done; 	gpg --batch --verify php.tar.xz.asc php.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false # buildkit
# Sat, 19 Dec 2026 02:27:05 GMT
COPY docker-php-source /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:29:59 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		libargon2-dev 		libcurl4-openssl-dev 		libonig-dev 		libreadline-dev 		libsodium-dev 		libsqlite3-dev 		libssl-dev 		libxml2-dev 		zlib1g-dev 	; 		export 		CFLAGS="$PHP_CFLAGS" 		CPPFLAGS="$PHP_CPPFLAGS" 		LDFLAGS="$PHP_LDFLAGS" 		PHP_BUILD_PROVIDER='https://github.com/docker-library/php' 		PHP_UNAME='Linux - Docker' 	; 	docker-php-source extract; 	cd /usr/src/php; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	debMultiarch="$(dpkg-architecture --query DEB_BUILD_MULTIARCH)"; 	if [ ! -d /usr/include/curl ]; then 		ln -sT "/usr/include/$debMultiarch/curl" /usr/local/include/curl; 	fi; 	case "$gnuArch" in 		'i686-linux-'*) 			export 				CFLAGS="$CFLAGS -msse2 -mfpmath=sse" 				CPPFLAGS="$CPPFLAGS -msse2 -mfpmath=sse" 			; 			;; 	esac; 	test "$PHP_INI_DIR" != "${PHP_INI_DIR%/php}"; 	./configure 		--build="$gnuArch" 		--sysconfdir="${PHP_INI_DIR%/php}" 		--with-config-file-path="$PHP_INI_DIR" 		--with-config-file-scan-dir="$PHP_INI_DIR/conf.d" 				--enable-option-checking=fatal 				--with-mhash 				--with-pic 				--enable-mbstring 		--enable-mysqlnd 		--with-password-argon2 		--with-sodium=shared 		--with-pdo-sqlite=/usr 		--with-sqlite3=/usr 				--with-curl 		--with-iconv 		--with-openssl 		--with-readline 		--with-zlib 				--disable-phpdbg 				--with-pear 				--with-libdir="lib/$debMultiarch" 				--disable-cgi 				--enable-fpm 		--with-fpm-user=www-data 		--with-fpm-group=www-data 	; 	make -j "$(nproc)"; 	find -type f -name '*.a' -delete; 	make install; 	find 		/usr/local 		-type f 		-perm '/0111' 		-exec sh -euxc ' 			strip --strip-all "$@" || : 		' -- '{}' + 	; 	make clean; 		cp -v php.ini-* "$PHP_INI_DIR/"; 		cd /; 	docker-php-source delete; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -rt dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		pecl update-channels; 	rm -rf /tmp/pear ~/.pearrc; 		php --version # buildkit
# Sat, 19 Dec 2026 02:29:59 GMT
COPY docker-php-ext-* docker-php-entrypoint /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:30:00 GMT
RUN docker-php-ext-enable opcache # buildkit
# Sat, 19 Dec 2026 02:30:00 GMT
RUN docker-php-ext-enable sodium # buildkit
# Sat, 19 Dec 2026 02:30:00 GMT
ENTRYPOINT ["docker-php-entrypoint"]
# Sat, 19 Dec 2026 02:30:00 GMT
WORKDIR /var/www/html
# Sat, 19 Dec 2026 02:30:00 GMT
RUN set -eux; 	cd "${PHP_INI_DIR%/php}"; 		cp -v php-fpm.conf.default php-fpm.conf; 	cp -v php-fpm.d/www.conf.default php-fpm.d/www.conf; 		grep -E '^listen = 127.0.0.1:9000' php-fpm.d/www.conf; 	sed -ri 's/^(listen = 127.0.0.1:9000)/;\1/' php-fpm.d/www.conf; 	grep -E '^;listen = 127.0.0.1:9000' php-fpm.d/www.conf; 		{ 		echo '[global]'; 		echo 'error_log = /proc/self/fd/2'; 		echo; echo '; https://github.com/docker-library/php/pull/725#issuecomment-443540114'; echo 'log_limit = 8192'; 		echo; 		echo '[www]'; 		echo '; php-fpm closes STDOUT on startup, so sending logs to /proc/self/fd/1 does not work.'; 		echo '; https://bugs.php.net/bug.php?id=73886'; 		echo 'access.log = /proc/self/fd/2'; 		echo; 		echo 'clear_env = no'; 		echo; 		echo '; Ensure worker stdout and stderr are sent to the main error log.'; 		echo 'catch_workers_output = yes'; 		echo 'decorate_workers_output = no'; 		echo; 		echo '; default listen address for easy override in later php-fpm.d/*.conf files'; 		echo 'listen = 9000'; 	} | tee php-fpm.d/docker.conf; 	{ 		echo '[global]'; 		echo 'daemonize = no'; 		echo; 		echo '; the [www] ini section below is for backwards compatibility and will be removed in 8.6+'; 		echo '[www]'; 	} | tee php-fpm.d/zz-docker.conf; 	mkdir -p "$PHP_INI_DIR/conf.d"; 	{ 		echo '; https://github.com/docker-library/php/issues/878#issuecomment-938595965'; 		echo 'fastcgi.logging = Off'; 	} > "$PHP_INI_DIR/conf.d/docker-fpm.ini" # buildkit
# Sat, 19 Dec 2026 02:30:00 GMT
STOPSIGNAL SIGQUIT
# Sat, 19 Dec 2026 02:30:00 GMT
EXPOSE map[9000/tcp:{}]
# Sat, 19 Dec 2026 02:30:00 GMT
CMD ["php-fpm"]
# Sat, 19 Dec 2026 03:41:14 GMT
RUN set -eux; 		if command -v a2enmod; then 		a2enmod expires rewrite; 	fi; 		savedAptMark="$(apt-mark showmanual)"; 		apt-get update; 	apt-get install -y --no-install-recommends 		libavif-dev 		libfreetype6-dev 		libjpeg-dev 		libpng-dev 		libpq-dev 		libwebp-dev 		libzip-dev 	; 		docker-php-ext-configure gd 		--with-avif 		--with-freetype 		--with-jpeg=/usr 		--with-webp 	; 		docker-php-ext-install -j "$(nproc)" 		gd 		pdo_mysql 		pdo_pgsql 		zip 	; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	ldd "$(php -r 'echo ini_get("extension_dir");')"/*.so 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query -S 		| cut -d: -f1 		| sort -u 		| xargs -rt apt-mark manual; 		apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:41:14 GMT
RUN { 		echo 'opcache.memory_consumption=128'; 		echo 'opcache.interned_strings_buffer=8'; 		echo 'opcache.max_accelerated_files=4000'; 		echo 'opcache.revalidate_freq=60'; 	} > /usr/local/etc/php/conf.d/opcache-recommended.ini # buildkit
# Sat, 19 Dec 2026 03:41:14 GMT
COPY /usr/bin/composer /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 03:41:14 GMT
ENV DRUPAL_VERSION=10.6.24
# Sat, 19 Dec 2026 03:41:14 GMT
ENV COMPOSER_ALLOW_SUPERUSER=1
# Sat, 19 Dec 2026 03:41:14 GMT
WORKDIR /opt/drupal
# Sat, 19 Dec 2026 03:41:21 GMT
RUN set -eux; 	export COMPOSER_HOME="$(mktemp -d)"; 	composer create-project --no-interaction "drupal/recommended-project:$DRUPAL_VERSION" ./; 	composer check-platform-reqs; 	chown -R www-data:www-data web/sites web/modules web/themes; 	rmdir /var/www/html; 	ln -sf /opt/drupal/web /var/www/html; 	rm -rf "$COMPOSER_HOME" # buildkit
# Sat, 19 Dec 2026 03:41:21 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/opt/drupal/vendor/bin
```

-	Layers:
	-	`sha256:e8aec582d9747d2837a39db4c7b4a443b1e28562159b1ad600f6237f25b83900`  
		Last Modified: Sat, 19 Dec 2026 01:15:56 GMT  
		Size: 28.2 MB (28154115 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4fa24fc08f2635c58cbe676298dfbb994f8e55e00f2c09389625c0cf76361aaa`  
		Last Modified: Sat, 19 Dec 2026 02:26:33 GMT  
		Size: 225.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7edb0019789844b2d5af3e9b7cacf7229cb2406212faaf4c70b29d985ac05998`  
		Last Modified: Sat, 19 Dec 2026 02:26:51 GMT  
		Size: 98.0 MB (98005834 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6b3c5cfd0c3723d418aa99d9d45590645ff78a724da001fae4fedd309d4f0d5a`  
		Last Modified: Sat, 19 Dec 2026 02:26:33 GMT  
		Size: 226.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c9e20c45db394c8106612d52e53fb62dd4ebd32a3c7f6ce31f2a0e0a177cd537`  
		Last Modified: Sat, 19 Dec 2026 02:30:14 GMT  
		Size: 14.1 MB (14093162 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d6f6fc119225a468e2d930622e5d952afd51bc81c11408aa272b247721876295`  
		Last Modified: Sat, 19 Dec 2026 02:30:14 GMT  
		Size: 486.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9a6695f04752172c16c59113a17f33026909185e2bccc8586a8bf28ec73f2848`  
		Last Modified: Sat, 19 Dec 2026 02:30:15 GMT  
		Size: 29.5 MB (29471595 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ea43918291ea12ca049a3322fe253f7d869082f45a2c7d924f4a530a3858893d`  
		Last Modified: Sat, 19 Dec 2026 02:30:14 GMT  
		Size: 2.5 KB (2454 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:37397a20ae12f2d144746d2bc637e7e4685dcbbde64fc0ca17e9ab1c2908acb8`  
		Last Modified: Sat, 19 Dec 2026 02:30:15 GMT  
		Size: 251.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:920e0bdcf5ce491d63256eeec3e72a1cfbe37225ad85bde29297429351baf8ef`  
		Last Modified: Sat, 19 Dec 2026 02:30:15 GMT  
		Size: 246.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:867c533259909cadc136d7199655a84dc33e8b59f6ebff0adc9321f0c3bfcf24`  
		Last Modified: Sat, 19 Dec 2026 02:30:16 GMT  
		Size: 9.3 KB (9263 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4999ad8cb53ec57735a4cbd1ab3cd7019ae51868592470df001a7a26845a92e5`  
		Last Modified: Sat, 19 Dec 2026 03:42:36 GMT  
		Size: 7.6 MB (7588567 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:88e26590ad779e786f29fdf04b91692c7531773538827c48b83b168eaaa68e5d`  
		Last Modified: Sat, 19 Dec 2026 03:42:36 GMT  
		Size: 315.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8030ed7982be8a6b56ba364ff61c9cff97d2fb055aa3f22cf51cd87a40699d6f`  
		Last Modified: Sat, 19 Dec 2026 03:42:36 GMT  
		Size: 882.1 KB (882085 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ede25998a21a0bec2a7ca5183500b72c9b24bcafb86d970d89767037f4d183b8`  
		Last Modified: Sat, 19 Dec 2026 03:42:36 GMT  
		Size: 114.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3eba51fcc2a5cc1bdc485d49287d59749df62f8b93a16af543c2a6ad8a500e00`  
		Last Modified: Sat, 19 Dec 2026 03:42:38 GMT  
		Size: 22.2 MB (22190507 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `drupal:10-fpm-bookworm` - unknown; unknown

```console
$ docker pull drupal@sha256:8a4412fc8769a3c2c7d59dbc300cf4aa85d043fb446335109d42c169e8a5c29a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.8 MB (6780036 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0f6427ca37434f8b858ce5fa481465a57be8162ecc6a9a6452b8b7667751b7c7`

```dockerfile
```

-	Layers:
	-	`sha256:ed2be8816c070acc4a2b753398f9f8557377fbf09539771e754fa9a53806288c`  
		Last Modified: Sat, 19 Dec 2026 03:42:36 GMT  
		Size: 6.7 MB (6744591 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:119ef48b61782b62ed4a7d68277fa0493a2915ec03b685e03470cfa67cef5e82`  
		Last Modified: Sat, 19 Dec 2026 03:42:36 GMT  
		Size: 35.4 KB (35445 bytes)  
		MIME: application/vnd.in-toto+json

### `drupal:10-fpm-bookworm` - linux; 386

```console
$ docker pull drupal@sha256:e68d3f731b97698a98f84828525b8278d5ff70ea48c2107d523364f44cf0da8d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **204.8 MB (204840777 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bff249321417116136ce4a17d974a978e5afe0a86c0f97372785ced6c3b1f621`
-	Entrypoint: `["docker-php-entrypoint"]`
-	Default Command: `["php-fpm"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:20:33 GMT
RUN set -eux; 	{ 		echo 'Package: php*'; 		echo 'Pin: release *'; 		echo 'Pin-Priority: -1'; 	} > /etc/apt/preferences.d/no-debian-php # buildkit
# Sat, 19 Dec 2026 02:20:51 GMT
ENV PHPIZE_DEPS=autoconf 		dpkg-dev 		file 		g++ 		gcc 		libc-dev 		make 		pkgconf 		re2c
# Sat, 19 Dec 2026 02:20:51 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		$PHPIZE_DEPS 		ca-certificates 		curl 		xz-utils 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:20:51 GMT
ENV PHP_INI_DIR=/usr/local/etc/php
# Sat, 19 Dec 2026 02:20:51 GMT
RUN set -eux; 	mkdir -p "$PHP_INI_DIR/conf.d"; 	[ ! -d /var/www/html ]; 	mkdir -p /var/www/html; 	chown www-data:www-data /var/www/html; 	chmod 1777 /var/www/html # buildkit
# Sat, 19 Dec 2026 02:20:51 GMT
ENV PHP_CFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Sat, 19 Dec 2026 02:20:51 GMT
ENV PHP_CPPFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Sat, 19 Dec 2026 02:20:51 GMT
ENV PHP_LDFLAGS=-Wl,-O1 -pie
# Sat, 19 Dec 2026 02:20:51 GMT
ENV GPG_KEYS=AFD8691FDAEDF03BDF6E460563F15A9B715376CA 9D7F99A0CB8F05C8A6958D6256A97AF7600A39A6 0616E93D95AF471243E26761770426E17EBBB3DD
# Sat, 19 Dec 2026 02:20:51 GMT
ENV PHP_VERSION=8.4.29
# Sat, 19 Dec 2026 02:20:51 GMT
ENV PHP_URL=https://www.php.net/distributions/php-8.4.29.tar.xz PHP_ASC_URL=https://www.php.net/distributions/php-8.4.29.tar.xz.asc
# Sat, 19 Dec 2026 02:20:51 GMT
ENV PHP_SHA256=f9b561a9990affaf48d0bec376a6b8c15c3324db0eac178b2a90a31bd285db47
# Sat, 19 Dec 2026 02:24:37 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends gnupg; 	rm -rf /var/lib/apt/lists/*; 		mkdir -p /usr/src; 	cd /usr/src; 		curl -fsSL -o php.tar.xz "$PHP_URL"; 		if [ -n "$PHP_SHA256" ]; then 		echo "$PHP_SHA256 *php.tar.xz" | sha256sum -c -; 	fi; 		curl -fsSL -o php.tar.xz.asc "$PHP_ASC_URL"; 	export GNUPGHOME="$(mktemp -d)"; 	for key in $GPG_KEYS; do 		gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	done; 	gpg --batch --verify php.tar.xz.asc php.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false # buildkit
# Sat, 19 Dec 2026 02:24:37 GMT
COPY docker-php-source /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:27:26 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		libargon2-dev 		libcurl4-openssl-dev 		libonig-dev 		libreadline-dev 		libsodium-dev 		libsqlite3-dev 		libssl-dev 		libxml2-dev 		zlib1g-dev 	; 		export 		CFLAGS="$PHP_CFLAGS" 		CPPFLAGS="$PHP_CPPFLAGS" 		LDFLAGS="$PHP_LDFLAGS" 		PHP_BUILD_PROVIDER='https://github.com/docker-library/php' 		PHP_UNAME='Linux - Docker' 	; 	docker-php-source extract; 	cd /usr/src/php; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	debMultiarch="$(dpkg-architecture --query DEB_BUILD_MULTIARCH)"; 	if [ ! -d /usr/include/curl ]; then 		ln -sT "/usr/include/$debMultiarch/curl" /usr/local/include/curl; 	fi; 	case "$gnuArch" in 		'i686-linux-'*) 			export 				CFLAGS="$CFLAGS -msse2 -mfpmath=sse" 				CPPFLAGS="$CPPFLAGS -msse2 -mfpmath=sse" 			; 			;; 	esac; 	test "$PHP_INI_DIR" != "${PHP_INI_DIR%/php}"; 	./configure 		--build="$gnuArch" 		--sysconfdir="${PHP_INI_DIR%/php}" 		--with-config-file-path="$PHP_INI_DIR" 		--with-config-file-scan-dir="$PHP_INI_DIR/conf.d" 				--enable-option-checking=fatal 				--with-mhash 				--with-pic 				--enable-mbstring 		--enable-mysqlnd 		--with-password-argon2 		--with-sodium=shared 		--with-pdo-sqlite=/usr 		--with-sqlite3=/usr 				--with-curl 		--with-iconv 		--with-openssl 		--with-readline 		--with-zlib 				--disable-phpdbg 				--with-pear 				--with-libdir="lib/$debMultiarch" 				--disable-cgi 				--enable-fpm 		--with-fpm-user=www-data 		--with-fpm-group=www-data 	; 	make -j "$(nproc)"; 	find -type f -name '*.a' -delete; 	make install; 	find 		/usr/local 		-type f 		-perm '/0111' 		-exec sh -euxc ' 			strip --strip-all "$@" || : 		' -- '{}' + 	; 	make clean; 		cp -v php.ini-* "$PHP_INI_DIR/"; 		cd /; 	docker-php-source delete; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -rt dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		pecl update-channels; 	rm -rf /tmp/pear ~/.pearrc; 		php --version # buildkit
# Sat, 19 Dec 2026 02:27:26 GMT
COPY docker-php-ext-* docker-php-entrypoint /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:27:26 GMT
RUN docker-php-ext-enable opcache # buildkit
# Sat, 19 Dec 2026 02:27:26 GMT
RUN docker-php-ext-enable sodium # buildkit
# Sat, 19 Dec 2026 02:27:26 GMT
ENTRYPOINT ["docker-php-entrypoint"]
# Sat, 19 Dec 2026 02:27:26 GMT
WORKDIR /var/www/html
# Sat, 19 Dec 2026 02:27:26 GMT
RUN set -eux; 	cd "${PHP_INI_DIR%/php}"; 		cp -v php-fpm.conf.default php-fpm.conf; 	cp -v php-fpm.d/www.conf.default php-fpm.d/www.conf; 		grep -E '^listen = 127.0.0.1:9000' php-fpm.d/www.conf; 	sed -ri 's/^(listen = 127.0.0.1:9000)/;\1/' php-fpm.d/www.conf; 	grep -E '^;listen = 127.0.0.1:9000' php-fpm.d/www.conf; 		{ 		echo '[global]'; 		echo 'error_log = /proc/self/fd/2'; 		echo; echo '; https://github.com/docker-library/php/pull/725#issuecomment-443540114'; echo 'log_limit = 8192'; 		echo; 		echo '[www]'; 		echo '; php-fpm closes STDOUT on startup, so sending logs to /proc/self/fd/1 does not work.'; 		echo '; https://bugs.php.net/bug.php?id=73886'; 		echo 'access.log = /proc/self/fd/2'; 		echo; 		echo 'clear_env = no'; 		echo; 		echo '; Ensure worker stdout and stderr are sent to the main error log.'; 		echo 'catch_workers_output = yes'; 		echo 'decorate_workers_output = no'; 		echo; 		echo '; default listen address for easy override in later php-fpm.d/*.conf files'; 		echo 'listen = 9000'; 	} | tee php-fpm.d/docker.conf; 	{ 		echo '[global]'; 		echo 'daemonize = no'; 		echo; 		echo '; the [www] ini section below is for backwards compatibility and will be removed in 8.6+'; 		echo '[www]'; 	} | tee php-fpm.d/zz-docker.conf; 	mkdir -p "$PHP_INI_DIR/conf.d"; 	{ 		echo '; https://github.com/docker-library/php/issues/878#issuecomment-938595965'; 		echo 'fastcgi.logging = Off'; 	} > "$PHP_INI_DIR/conf.d/docker-fpm.ini" # buildkit
# Sat, 19 Dec 2026 02:27:26 GMT
STOPSIGNAL SIGQUIT
# Sat, 19 Dec 2026 02:27:26 GMT
EXPOSE map[9000/tcp:{}]
# Sat, 19 Dec 2026 02:27:26 GMT
CMD ["php-fpm"]
# Sat, 19 Dec 2026 03:27:32 GMT
RUN set -eux; 		if command -v a2enmod; then 		a2enmod expires rewrite; 	fi; 		savedAptMark="$(apt-mark showmanual)"; 		apt-get update; 	apt-get install -y --no-install-recommends 		libavif-dev 		libfreetype6-dev 		libjpeg-dev 		libpng-dev 		libpq-dev 		libwebp-dev 		libzip-dev 	; 		docker-php-ext-configure gd 		--with-avif 		--with-freetype 		--with-jpeg=/usr 		--with-webp 	; 		docker-php-ext-install -j "$(nproc)" 		gd 		pdo_mysql 		pdo_pgsql 		zip 	; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	ldd "$(php -r 'echo ini_get("extension_dir");')"/*.so 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query -S 		| cut -d: -f1 		| sort -u 		| xargs -rt apt-mark manual; 		apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:27:32 GMT
RUN { 		echo 'opcache.memory_consumption=128'; 		echo 'opcache.interned_strings_buffer=8'; 		echo 'opcache.max_accelerated_files=4000'; 		echo 'opcache.revalidate_freq=60'; 	} > /usr/local/etc/php/conf.d/opcache-recommended.ini # buildkit
# Sat, 19 Dec 2026 03:27:32 GMT
COPY /usr/bin/composer /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 03:27:32 GMT
ENV DRUPAL_VERSION=10.6.24
# Sat, 19 Dec 2026 03:27:32 GMT
ENV COMPOSER_ALLOW_SUPERUSER=1
# Sat, 19 Dec 2026 03:27:32 GMT
WORKDIR /opt/drupal
# Sat, 19 Dec 2026 03:27:38 GMT
RUN set -eux; 	export COMPOSER_HOME="$(mktemp -d)"; 	composer create-project --no-interaction "drupal/recommended-project:$DRUPAL_VERSION" ./; 	composer check-platform-reqs; 	chown -R www-data:www-data web/sites web/modules web/themes; 	rmdir /var/www/html; 	ln -sf /opt/drupal/web /var/www/html; 	rm -rf "$COMPOSER_HOME" # buildkit
# Sat, 19 Dec 2026 03:27:38 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/opt/drupal/vendor/bin
```

-	Layers:
	-	`sha256:ce502e81c411fea7dc8dc984a1aa077481403e8bf74efaf5e9f0ce2b6882a5f3`  
		Last Modified: Sat, 19 Dec 2026 01:16:22 GMT  
		Size: 29.2 MB (29242517 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:adbe4cef8114afbbaf7344ab4a0d36298e536eb3469793d83ab7884c86008e87`  
		Last Modified: Sat, 19 Dec 2026 02:24:20 GMT  
		Size: 225.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1a666251ad2846426870fa80f0e62bc16b4850f80c1035183344bdb0d5fc0eed`  
		Last Modified: Sat, 19 Dec 2026 02:24:23 GMT  
		Size: 101.4 MB (101354662 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c5f3d5de8a14dc70614998c496a516aacfc45d456b3e12c2b9799c010a3e0933`  
		Last Modified: Sat, 19 Dec 2026 02:24:20 GMT  
		Size: 223.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e81840d46a622512761ddc0fa2bdc94e792428a320c74eda6ff248d2eead7d15`  
		Last Modified: Sat, 19 Dec 2026 02:27:40 GMT  
		Size: 14.1 MB (14092537 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:89fed6257db74c2305b5774cb1c4f4ed963eb7e97466688077b2dfb765a1a87d`  
		Last Modified: Sat, 19 Dec 2026 02:27:39 GMT  
		Size: 486.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9e624518cc8175e5af26777112334472666d67f620e1c3e5dbfdacf2aa6736a4`  
		Last Modified: Sat, 19 Dec 2026 02:27:40 GMT  
		Size: 30.5 MB (30525661 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4ef7ba3a3cb4f51fb7f0e170d1d2ee2b14f601ef22e9fead6271207c7c1d71ce`  
		Last Modified: Sat, 19 Dec 2026 02:27:39 GMT  
		Size: 2.5 KB (2451 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1807e64276d842d27a6c271349062701c4afbf7f62deaaa425bc857c5cbdde35`  
		Last Modified: Sat, 19 Dec 2026 02:27:40 GMT  
		Size: 249.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6e0446dcea93352674d1f872e9adc65ba64b2d27359f0f9a061016fa959ab9f3`  
		Last Modified: Sat, 19 Dec 2026 02:27:40 GMT  
		Size: 244.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2718a7cabdfd95f35f508cc1e2a62d32245005444d562b3d59b8d8026bbcc25c`  
		Last Modified: Sat, 19 Dec 2026 02:27:41 GMT  
		Size: 9.3 KB (9265 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5ad1b41e2df3bd82342d5f8922c95fe0efcddcbe6d130f8ba5c2ac9519cb8360`  
		Last Modified: Sat, 19 Dec 2026 03:28:44 GMT  
		Size: 6.5 MB (6539235 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:90f13894de360a7523c7ed7663dc88acddfaf7b7be768dfc299da2f3559e6618`  
		Last Modified: Sat, 19 Dec 2026 03:28:44 GMT  
		Size: 312.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:129f2a48e6f3d983f968348e63fb9eb1adefe57fd32b3a31c87c950a6cfdc960`  
		Last Modified: Sat, 19 Dec 2026 03:28:44 GMT  
		Size: 882.1 KB (882084 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:79be9c2a8f7ed9c3cdc38aa4db8f6593e0ed09d42fc44eae9c9ec4f72d777b0d`  
		Last Modified: Sat, 19 Dec 2026 03:28:44 GMT  
		Size: 114.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:00f9cb13da359c998ff149532265a333bf1e153f62773340e71c6adc59cad635`  
		Last Modified: Sat, 19 Dec 2026 03:28:45 GMT  
		Size: 22.2 MB (22190480 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `drupal:10-fpm-bookworm` - unknown; unknown

```console
$ docker pull drupal@sha256:265dd53d3febef23153699c866e7d44bb325f4ddf23222d6bec36fafe95160a2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.7 MB (6721250 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9615b198ebc39e7d9677f0e175d9fd12d3ad92af6829e5e224eeec9ae94f5532`

```dockerfile
```

-	Layers:
	-	`sha256:294b6e56e2feed56da7b7d06df172d23966e25e28eb1e3198fbc8e1143695b17`  
		Last Modified: Sat, 19 Dec 2026 03:28:44 GMT  
		Size: 6.7 MB (6686036 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7b130ed3a8fc0a5742e8bfd353f397a7f9553a3d0a7273665d735a671facedc1`  
		Last Modified: Sat, 19 Dec 2026 03:28:43 GMT  
		Size: 35.2 KB (35214 bytes)  
		MIME: application/vnd.in-toto+json

### `drupal:10-fpm-bookworm` - linux; ppc64le

```console
$ docker pull drupal@sha256:cbb1c974fea9ee425cafe1fe4551b262dbd85cb159e825047d798d58d6c33a41
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **218.5 MB (218466781 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ac1b22ad8544aae27e4b05dadf2a77749915341e02b42fa4d0f3b2e594f803af`
-	Entrypoint: `["docker-php-entrypoint"]`
-	Default Command: `["php-fpm"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 04:52:47 GMT
RUN set -eux; 	{ 		echo 'Package: php*'; 		echo 'Pin: release *'; 		echo 'Pin-Priority: -1'; 	} > /etc/apt/preferences.d/no-debian-php # buildkit
# Thu, 17 Dec 2026 14:58:09 GMT
ENV PHPIZE_DEPS=autoconf 		dpkg-dev 		file 		g++ 		gcc 		libc-dev 		make 		pkgconf 		re2c
# Thu, 17 Dec 2026 14:58:09 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		$PHPIZE_DEPS 		ca-certificates 		curl 		xz-utils 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 17 Dec 2026 14:58:09 GMT
ENV PHP_INI_DIR=/usr/local/etc/php
# Thu, 17 Dec 2026 14:58:10 GMT
RUN set -eux; 	mkdir -p "$PHP_INI_DIR/conf.d"; 	[ ! -d /var/www/html ]; 	mkdir -p /var/www/html; 	chown www-data:www-data /var/www/html; 	chmod 1777 /var/www/html # buildkit
# Thu, 17 Dec 2026 14:58:10 GMT
ENV PHP_CFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Thu, 17 Dec 2026 14:58:10 GMT
ENV PHP_CPPFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Thu, 17 Dec 2026 14:58:10 GMT
ENV PHP_LDFLAGS=-Wl,-O1 -pie
# Thu, 17 Dec 2026 14:58:10 GMT
ENV GPG_KEYS=AFD8691FDAEDF03BDF6E460563F15A9B715376CA 9D7F99A0CB8F05C8A6958D6256A97AF7600A39A6 0616E93D95AF471243E26761770426E17EBBB3DD
# Thu, 17 Dec 2026 14:58:10 GMT
ENV PHP_VERSION=8.4.29
# Thu, 17 Dec 2026 14:58:10 GMT
ENV PHP_URL=https://www.php.net/distributions/php-8.4.29.tar.xz PHP_ASC_URL=https://www.php.net/distributions/php-8.4.29.tar.xz.asc
# Thu, 17 Dec 2026 14:58:10 GMT
ENV PHP_SHA256=f9b561a9990affaf48d0bec376a6b8c15c3324db0eac178b2a90a31bd285db47
# Thu, 17 Dec 2026 16:49:18 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends gnupg; 	rm -rf /var/lib/apt/lists/*; 		mkdir -p /usr/src; 	cd /usr/src; 		curl -fsSL -o php.tar.xz "$PHP_URL"; 		if [ -n "$PHP_SHA256" ]; then 		echo "$PHP_SHA256 *php.tar.xz" | sha256sum -c -; 	fi; 		curl -fsSL -o php.tar.xz.asc "$PHP_ASC_URL"; 	export GNUPGHOME="$(mktemp -d)"; 	for key in $GPG_KEYS; do 		gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	done; 	gpg --batch --verify php.tar.xz.asc php.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false # buildkit
# Thu, 17 Dec 2026 16:49:19 GMT
COPY docker-php-source /usr/local/bin/ # buildkit
# Thu, 17 Dec 2026 17:02:49 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		libargon2-dev 		libcurl4-openssl-dev 		libonig-dev 		libreadline-dev 		libsodium-dev 		libsqlite3-dev 		libssl-dev 		libxml2-dev 		zlib1g-dev 	; 		export 		CFLAGS="$PHP_CFLAGS" 		CPPFLAGS="$PHP_CPPFLAGS" 		LDFLAGS="$PHP_LDFLAGS" 		PHP_BUILD_PROVIDER='https://github.com/docker-library/php' 		PHP_UNAME='Linux - Docker' 	; 	docker-php-source extract; 	cd /usr/src/php; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	debMultiarch="$(dpkg-architecture --query DEB_BUILD_MULTIARCH)"; 	if [ ! -d /usr/include/curl ]; then 		ln -sT "/usr/include/$debMultiarch/curl" /usr/local/include/curl; 	fi; 	case "$gnuArch" in 		'i686-linux-'*) 			export 				CFLAGS="$CFLAGS -msse2 -mfpmath=sse" 				CPPFLAGS="$CPPFLAGS -msse2 -mfpmath=sse" 			; 			;; 	esac; 	test "$PHP_INI_DIR" != "${PHP_INI_DIR%/php}"; 	./configure 		--build="$gnuArch" 		--sysconfdir="${PHP_INI_DIR%/php}" 		--with-config-file-path="$PHP_INI_DIR" 		--with-config-file-scan-dir="$PHP_INI_DIR/conf.d" 				--enable-option-checking=fatal 				--with-mhash 				--with-pic 				--enable-mbstring 		--enable-mysqlnd 		--with-password-argon2 		--with-sodium=shared 		--with-pdo-sqlite=/usr 		--with-sqlite3=/usr 				--with-curl 		--with-iconv 		--with-openssl 		--with-readline 		--with-zlib 				--disable-phpdbg 				--with-pear 				--with-libdir="lib/$debMultiarch" 				--disable-cgi 				--enable-fpm 		--with-fpm-user=www-data 		--with-fpm-group=www-data 	; 	make -j "$(nproc)"; 	find -type f -name '*.a' -delete; 	make install; 	find 		/usr/local 		-type f 		-perm '/0111' 		-exec sh -euxc ' 			strip --strip-all "$@" || : 		' -- '{}' + 	; 	make clean; 		cp -v php.ini-* "$PHP_INI_DIR/"; 		cd /; 	docker-php-source delete; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -rt dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		pecl update-channels; 	rm -rf /tmp/pear ~/.pearrc; 		php --version # buildkit
# Thu, 17 Dec 2026 17:02:49 GMT
COPY docker-php-ext-* docker-php-entrypoint /usr/local/bin/ # buildkit
# Thu, 17 Dec 2026 17:02:50 GMT
RUN docker-php-ext-enable opcache # buildkit
# Thu, 17 Dec 2026 17:02:50 GMT
RUN docker-php-ext-enable sodium # buildkit
# Thu, 17 Dec 2026 17:02:50 GMT
ENTRYPOINT ["docker-php-entrypoint"]
# Thu, 17 Dec 2026 17:02:50 GMT
WORKDIR /var/www/html
# Thu, 17 Dec 2026 17:02:51 GMT
RUN set -eux; 	cd "${PHP_INI_DIR%/php}"; 		cp -v php-fpm.conf.default php-fpm.conf; 	cp -v php-fpm.d/www.conf.default php-fpm.d/www.conf; 		grep -E '^listen = 127.0.0.1:9000' php-fpm.d/www.conf; 	sed -ri 's/^(listen = 127.0.0.1:9000)/;\1/' php-fpm.d/www.conf; 	grep -E '^;listen = 127.0.0.1:9000' php-fpm.d/www.conf; 		{ 		echo '[global]'; 		echo 'error_log = /proc/self/fd/2'; 		echo; echo '; https://github.com/docker-library/php/pull/725#issuecomment-443540114'; echo 'log_limit = 8192'; 		echo; 		echo '[www]'; 		echo '; php-fpm closes STDOUT on startup, so sending logs to /proc/self/fd/1 does not work.'; 		echo '; https://bugs.php.net/bug.php?id=73886'; 		echo 'access.log = /proc/self/fd/2'; 		echo; 		echo 'clear_env = no'; 		echo; 		echo '; Ensure worker stdout and stderr are sent to the main error log.'; 		echo 'catch_workers_output = yes'; 		echo 'decorate_workers_output = no'; 		echo; 		echo '; default listen address for easy override in later php-fpm.d/*.conf files'; 		echo 'listen = 9000'; 	} | tee php-fpm.d/docker.conf; 	{ 		echo '[global]'; 		echo 'daemonize = no'; 		echo; 		echo '; the [www] ini section below is for backwards compatibility and will be removed in 8.6+'; 		echo '[www]'; 	} | tee php-fpm.d/zz-docker.conf; 	mkdir -p "$PHP_INI_DIR/conf.d"; 	{ 		echo '; https://github.com/docker-library/php/issues/878#issuecomment-938595965'; 		echo 'fastcgi.logging = Off'; 	} > "$PHP_INI_DIR/conf.d/docker-fpm.ini" # buildkit
# Thu, 17 Dec 2026 17:02:51 GMT
STOPSIGNAL SIGQUIT
# Thu, 17 Dec 2026 17:02:51 GMT
EXPOSE map[9000/tcp:{}]
# Thu, 17 Dec 2026 17:02:51 GMT
CMD ["php-fpm"]
# Fri, 18 Dec 2026 23:14:24 GMT
RUN set -eux; 		if command -v a2enmod; then 		a2enmod expires rewrite; 	fi; 		savedAptMark="$(apt-mark showmanual)"; 		apt-get update; 	apt-get install -y --no-install-recommends 		libavif-dev 		libfreetype6-dev 		libjpeg-dev 		libpng-dev 		libpq-dev 		libwebp-dev 		libzip-dev 	; 		docker-php-ext-configure gd 		--with-avif 		--with-freetype 		--with-jpeg=/usr 		--with-webp 	; 		docker-php-ext-install -j "$(nproc)" 		gd 		pdo_mysql 		pdo_pgsql 		zip 	; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	ldd "$(php -r 'echo ini_get("extension_dir");')"/*.so 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query -S 		| cut -d: -f1 		| sort -u 		| xargs -rt apt-mark manual; 		apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 18 Dec 2026 23:14:25 GMT
RUN { 		echo 'opcache.memory_consumption=128'; 		echo 'opcache.interned_strings_buffer=8'; 		echo 'opcache.max_accelerated_files=4000'; 		echo 'opcache.revalidate_freq=60'; 	} > /usr/local/etc/php/conf.d/opcache-recommended.ini # buildkit
# Fri, 18 Dec 2026 23:14:25 GMT
COPY /usr/bin/composer /usr/local/bin/ # buildkit
# Fri, 18 Dec 2026 23:14:25 GMT
ENV DRUPAL_VERSION=10.6.24
# Fri, 18 Dec 2026 23:14:25 GMT
ENV COMPOSER_ALLOW_SUPERUSER=1
# Fri, 18 Dec 2026 23:14:25 GMT
WORKDIR /opt/drupal
# Fri, 18 Dec 2026 23:49:17 GMT
RUN set -eux; 	export COMPOSER_HOME="$(mktemp -d)"; 	composer create-project --no-interaction "drupal/recommended-project:$DRUPAL_VERSION" ./; 	composer check-platform-reqs; 	chown -R www-data:www-data web/sites web/modules web/themes; 	rmdir /var/www/html; 	ln -sf /opt/drupal/web /var/www/html; 	rm -rf "$COMPOSER_HOME" # buildkit
# Fri, 18 Dec 2026 23:49:17 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/opt/drupal/vendor/bin
```

-	Layers:
	-	`sha256:a6a60ee161e1a240cbcc7442cf284ad6d493b1dd2b14668095ddc44fbce029cc`  
		Last Modified: Tue, 24 Nov 2026 03:39:18 GMT  
		Size: 32.1 MB (32093504 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dbf68ee059231bc8db8359f1d1bef7e40525b74d0c275f419ff1ad8ebfcc098e`  
		Last Modified: Tue, 24 Nov 2026 04:58:22 GMT  
		Size: 225.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c7187e69f5ecde845ce6f48b2da4e4f271f133d95ca1e339d43a9893d8a52087`  
		Last Modified: Thu, 17 Dec 2026 15:06:02 GMT  
		Size: 110.0 MB (109992439 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5b9fa738156bb9874bebe6490684de96d5b5b27d3c3e38236a705001f2044ed8`  
		Last Modified: Thu, 17 Dec 2026 15:05:58 GMT  
		Size: 223.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d23c1784d233e65d09f31581b57e49df67183e3a75b73b29ccbd84e71957f813`  
		Last Modified: Thu, 17 Dec 2026 16:56:30 GMT  
		Size: 14.1 MB (14093162 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bdbf0df649f31845ac12433d862fbdb1cf0dc266ee936fe91eafd78ef194f4d1`  
		Last Modified: Thu, 17 Dec 2026 16:56:29 GMT  
		Size: 484.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ad83c06e069fdcd7ed430718d65d289116635208229ec11ff3b32228225dc580`  
		Last Modified: Thu, 17 Dec 2026 17:03:25 GMT  
		Size: 31.0 MB (30990152 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1a1b7571a31e1d782d2000bd53d37c29e1d0f6660d2d4e0f82b00355d3ce0edf`  
		Last Modified: Thu, 17 Dec 2026 17:03:24 GMT  
		Size: 2.5 KB (2453 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c865c653d07d8185ebe5421265d9c90a69b66e1744f4468a1402b8cd6860cc64`  
		Last Modified: Thu, 17 Dec 2026 17:03:24 GMT  
		Size: 250.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aa02076e50f2a60f51fdc88ed09f826ec065f3181b55f080a8c6a446c1e943ee`  
		Last Modified: Thu, 17 Dec 2026 17:03:24 GMT  
		Size: 246.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5630c868a0f1c35821f68bb233c7162f9fac3062d32386ac3af69210b35e6d9e`  
		Last Modified: Thu, 17 Dec 2026 17:03:25 GMT  
		Size: 9.3 KB (9266 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d2e5e67b0c40e905e4b6bc1f692a33c4ad0cc5961569ea1752188b5539ae1fc9`  
		Last Modified: Fri, 18 Dec 2026 23:17:06 GMT  
		Size: 8.2 MB (8211342 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:71e2dd7973f2de292f7e31b2e77e830585b9521514deb2959732b37e54fa7221`  
		Last Modified: Fri, 18 Dec 2026 23:17:06 GMT  
		Size: 317.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a74e7ef6ae4788e0b910562e51c9a06a5ebe5801f9aeb9e530aff6aa9e432aa4`  
		Last Modified: Fri, 18 Dec 2026 23:17:06 GMT  
		Size: 882.1 KB (882089 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e708e45822feb407d6224cdbe5b466f0aaf1d72c4613700ca59306043a95523a`  
		Last Modified: Fri, 18 Dec 2026 23:17:06 GMT  
		Size: 115.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24315025d7545dc603f4b0a4d9b8319869d92708c845dbb3fadff60d4b8dfff3`  
		Last Modified: Fri, 18 Dec 2026 23:51:32 GMT  
		Size: 22.2 MB (22190482 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `drupal:10-fpm-bookworm` - unknown; unknown

```console
$ docker pull drupal@sha256:16733ef39cb44d78caff99900082e8be5e2d5eb1dda06440658f5388ed31958d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **6.7 MB (6727367 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:491a33f09a977d00775e7466d6f5e30e8c573b203f45ab2b6ca8377ae9da4697`

```dockerfile
```

-	Layers:
	-	`sha256:3c0b362af822debb9c564a5fd172aef004e0d75e5f113b5533b76645f78234a3`  
		Last Modified: Fri, 18 Dec 2026 23:51:32 GMT  
		Size: 6.7 MB (6692030 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e03c8bb171e348f630b94d821d2c5c9cd24f9c414ddde223b88664eca4c71fb9`  
		Last Modified: Fri, 18 Dec 2026 23:51:31 GMT  
		Size: 35.3 KB (35337 bytes)  
		MIME: application/vnd.in-toto+json
