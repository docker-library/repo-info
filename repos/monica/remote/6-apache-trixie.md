## `monica:6-apache-trixie`

```console
$ docker pull monica@sha256:7406dbffd9603d76ace36c85970a84ea8c8421ebadc5e063101351206de3c97a
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 16
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v5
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

### `monica:6-apache-trixie` - linux; amd64

```console
$ docker pull monica@sha256:203a96846b1d0f7a5878ea4cbbd06f0ab4c0ce8fef9288290663f4e961ec21e9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **410.4 MB (410422747 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2e3b40582bc90e66b3d4b56e8d483eaa0d7db380465322e65762db60b4078bc9`
-	Entrypoint: `["entrypoint.sh"]`
-	Default Command: `["apache2-foreground"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:19:51 GMT
RUN set -eux; 	{ 		echo 'Package: php*'; 		echo 'Pin: release *'; 		echo 'Pin-Priority: -1'; 	} > /etc/apt/preferences.d/no-debian-php # buildkit
# Sat, 19 Dec 2026 02:20:08 GMT
ENV PHPIZE_DEPS=autoconf 		dpkg-dev 		file 		g++ 		gcc 		libc-dev 		make 		pkgconf 		re2c
# Sat, 19 Dec 2026 02:20:08 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		$PHPIZE_DEPS 		ca-certificates 		curl 		xz-utils 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 02:20:08 GMT
ENV PHP_INI_DIR=/usr/local/etc/php
# Sat, 19 Dec 2026 02:20:08 GMT
RUN set -eux; 	mkdir -p "$PHP_INI_DIR/conf.d"; 	[ ! -d /var/www/html ]; 	mkdir -p /var/www/html; 	chown www-data:www-data /var/www/html; 	chmod 1777 /var/www/html # buildkit
# Sat, 19 Dec 2026 02:20:08 GMT
ENV APACHE_CONFDIR=/etc/apache2
# Sat, 19 Dec 2026 02:20:08 GMT
ENV APACHE_ENVVARS=/etc/apache2/envvars
# Sat, 19 Dec 2026 02:20:14 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends apache2; 	apt-get dist-clean; 		sed -ri 's/^export ([^=]+)=(.*)$/: ${\1:=\2}\nexport \1/' "$APACHE_ENVVARS"; 		. "$APACHE_ENVVARS"; 	for dir in 		"$APACHE_LOCK_DIR" 		"$APACHE_RUN_DIR" 		"$APACHE_LOG_DIR" 		"$APACHE_RUN_DIR/socks" 	; do 		rm -rvf "$dir"; 		mkdir -p "$dir"; 		chown "$APACHE_RUN_USER:$APACHE_RUN_GROUP" "$dir"; 		chmod 1777 "$dir"; 	done; 		rm -rvf /var/www/html/*; 		ln -sfT /dev/stderr "$APACHE_LOG_DIR/error.log"; 	ln -sfT /dev/stdout "$APACHE_LOG_DIR/access.log"; 	ln -sfT /dev/stdout "$APACHE_LOG_DIR/other_vhosts_access.log"; 	chown -R --no-dereference "$APACHE_RUN_USER:$APACHE_RUN_GROUP" "$APACHE_LOG_DIR" # buildkit
# Sat, 19 Dec 2026 02:20:14 GMT
RUN a2dismod mpm_event && a2enmod mpm_prefork # buildkit
# Sat, 19 Dec 2026 02:20:14 GMT
RUN { 		echo '<FilesMatch \.php$>'; 		echo '\tSetHandler application/x-httpd-php'; 		echo '</FilesMatch>'; 		echo; 		echo 'DirectoryIndex disabled'; 		echo 'DirectoryIndex index.php index.html'; 		echo; 		echo '<Directory /var/www/>'; 		echo '\tOptions -Indexes'; 		echo '\tAllowOverride All'; 		echo '</Directory>'; 	} | tee "$APACHE_CONFDIR/conf-available/docker-php.conf" 	&& a2enconf docker-php # buildkit
# Sat, 19 Dec 2026 02:20:14 GMT
ENV PHP_CFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Sat, 19 Dec 2026 02:20:14 GMT
ENV PHP_CPPFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Sat, 19 Dec 2026 02:20:14 GMT
ENV PHP_LDFLAGS=-Wl,-O1 -pie
# Sat, 19 Dec 2026 02:20:14 GMT
ENV GPG_KEYS=1198C0117593497A5EC5C199286AF1F9897469DC 49D9AF6BC72A80D6691719C8AA23F5BE9C7097D4 D95C03BC702BE9515344AE3374E44BC9067701A5
# Sat, 19 Dec 2026 02:20:14 GMT
ENV PHP_VERSION=8.5.14
# Sat, 19 Dec 2026 02:20:14 GMT
ENV PHP_URL=https://www.php.net/distributions/php-8.5.14.tar.xz PHP_ASC_URL=https://www.php.net/distributions/php-8.5.14.tar.xz.asc
# Sat, 19 Dec 2026 02:20:14 GMT
ENV PHP_SHA256=1aa2b57cb65747377cb76c54c21780b6fb5b1906af431f8e2812e5ab3435e17e
# Sat, 19 Dec 2026 02:20:22 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends gnupg; 	apt-get dist-clean; 		mkdir -p /usr/src; 	cd /usr/src; 		curl -fsSL -o php.tar.xz "$PHP_URL"; 		if [ -n "$PHP_SHA256" ]; then 		echo "$PHP_SHA256 *php.tar.xz" | sha256sum -c -; 	fi; 		curl -fsSL -o php.tar.xz.asc "$PHP_ASC_URL"; 	export GNUPGHOME="$(mktemp -d)"; 	for key in $GPG_KEYS; do 		gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	done; 	gpg --batch --verify php.tar.xz.asc php.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false # buildkit
# Sat, 19 Dec 2026 02:20:22 GMT
COPY docker-php-source /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:23:11 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		apache2-dev 		libargon2-dev 		libcurl4-openssl-dev 		libonig-dev 		libreadline-dev 		libsodium-dev 		libsqlite3-dev 		libssl-dev 		libxml2-dev 		zlib1g-dev 	; 		export 		CFLAGS="$PHP_CFLAGS" 		CPPFLAGS="$PHP_CPPFLAGS" 		LDFLAGS="$PHP_LDFLAGS" 		PHP_BUILD_PROVIDER='https://github.com/docker-library/php' 		PHP_UNAME='Linux - Docker' 	; 	docker-php-source extract; 	cd /usr/src/php; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	debMultiarch="$(dpkg-architecture --query DEB_BUILD_MULTIARCH)"; 	if [ ! -d /usr/include/curl ]; then 		ln -sT "/usr/include/$debMultiarch/curl" /usr/local/include/curl; 	fi; 	case "$gnuArch" in 		'i686-linux-'*) 			export 				CFLAGS="$CFLAGS -msse2 -mfpmath=sse" 				CPPFLAGS="$CPPFLAGS -msse2 -mfpmath=sse" 			; 			;; 	esac; 	test "$PHP_INI_DIR" != "${PHP_INI_DIR%/php}"; 	./configure 		--build="$gnuArch" 		--sysconfdir="${PHP_INI_DIR%/php}" 		--with-config-file-path="$PHP_INI_DIR" 		--with-config-file-scan-dir="$PHP_INI_DIR/conf.d" 				--enable-option-checking=fatal 				--with-mhash 				--with-pic 				--enable-mbstring 		--enable-mysqlnd 		--with-password-argon2 		--with-sodium=shared 		--with-pdo-sqlite=/usr 		--with-sqlite3=/usr 				--with-curl 		--with-iconv 		--with-openssl 		--with-readline 		--with-zlib 				--disable-phpdbg 				--with-pear 				--with-libdir="lib/$debMultiarch" 				--disable-cgi 				--with-apxs2 	; 	make -j "$(nproc)"; 	find -type f -name '*.a' -delete; 	make install; 	find 		/usr/local 		-type f 		-perm '/0111' 		-exec sh -euxc ' 			strip --strip-all "$@" || : 		' -- '{}' + 	; 	make clean; 		cp -v php.ini-* "$PHP_INI_DIR/"; 		cd /; 	docker-php-source delete; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -rt dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		pecl update-channels; 	rm -rf /tmp/pear ~/.pearrc; 		php --version # buildkit
# Sat, 19 Dec 2026 02:23:11 GMT
COPY docker-php-ext-* docker-php-entrypoint /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:23:11 GMT
RUN docker-php-ext-enable sodium # buildkit
# Sat, 19 Dec 2026 02:23:11 GMT
ENTRYPOINT ["docker-php-entrypoint"]
# Sat, 19 Dec 2026 02:23:11 GMT
STOPSIGNAL SIGWINCH
# Sat, 19 Dec 2026 02:23:11 GMT
COPY apache2-foreground /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:23:11 GMT
WORKDIR /var/www/html
# Sat, 19 Dec 2026 02:23:11 GMT
EXPOSE map[80/tcp:{}]
# Sat, 19 Dec 2026 02:23:11 GMT
CMD ["apache2-foreground"]
# Sat, 26 Dec 2026 22:56:56 GMT
LABEL org.opencontainers.image.authors=Alexis Saettler <alexis@saettler.org> org.opencontainers.image.title=MonicaHQ, the Personal Relationship Manager org.opencontainers.image.description=This is MonicaHQ, your personal memory! MonicaHQ is like a CRM but for the friends, family, and acquaintances around you. org.opencontainers.image.url=https://monicahq.com org.opencontainers.image.source=https://github.com/monicahq/docker org.opencontainers.image.vendor=Monica
# Sat, 26 Dec 2026 22:56:56 GMT
RUN set -eux;         savedAptMark="$(apt-mark showmanual)";         apt-get update;     apt-get install -y --no-install-recommends         libcurl4-openssl-dev         libfreetype6-dev         libgmp-dev         libicu-dev         libjpeg62-turbo-dev         liblz4-dev         libmemcached-dev         libpng-dev         libpq-dev         libssl-dev         libtool         libwebp-dev         libxml2-dev         libzip-dev         unzip     ;         debMultiarch="$(dpkg-architecture --query DEB_BUILD_MULTIARCH)";     if [ ! -e /usr/include/gmp.h ]; then ln -s /usr/include/$debMultiarch/gmp.h /usr/include/gmp.h; fi;    docker-php-ext-configure intl;     docker-php-ext-configure gd --with-jpeg --with-freetype --with-webp;     docker-php-ext-configure gmp;     docker-php-ext-install -j$(nproc)         bcmath         intl         gd         gmp         mysqli         pdo_mysql         pdo_pgsql         soap         zip     ; 	curl -fsSL https://github.com/php/pie/releases/download/1.6.4/pie.phar -o /tmp/pie.phar; 	echo '16e87b4e3870dc3045690afaf0b6833dab4af23b418cebd121aedb96ffe1946d /tmp/pie.phar' | sha256sum --strict --check -;         php /tmp/pie.phar install --no-cache         apcu/apcu:5.2.0         igbinary/igbinary:3.2.17RC1         php-memcached/php-memcached:3.4.0         --enable-memcached-igbinary         phpredis/phpredis:6.3.0         --enable-redis-igbinary --enable-redis-zstd --enable-redis-lz4 --with-liblz4=/usr     ;     rm -f /tmp/pie.phar;     docker-php-ext-enable         apcu         igbinary         memcached         redis     ;         apt-mark auto '.*' > /dev/null;     apt-mark manual $savedAptMark;     ldd "$(php -r 'echo ini_get("extension_dir");')"/*.so 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }'         | sort -u         | xargs -r dpkg-query --search         | cut -d: -f1         | sort -u         | xargs -rt apt-mark manual;         apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false;     apt-get distclean # buildkit
# Sat, 26 Dec 2026 22:56:56 GMT
ENV PHP_OPCACHE_VALIDATE_TIMESTAMPS=0 PHP_OPCACHE_MAX_ACCELERATED_FILES=20000 PHP_OPCACHE_MEMORY_CONSUMPTION=192 PHP_OPCACHE_MAX_WASTED_PERCENTAGE=10
# Sat, 26 Dec 2026 22:56:56 GMT
ENV PHP_MEMORY_LIMIT=512M PHP_UPLOAD_LIMIT=512M
# Sat, 26 Dec 2026 22:56:56 GMT
RUN set -eux;         {         echo '[opcache]';         echo 'opcache.enable=1';         echo 'opcache.revalidate_freq=0';         echo 'opcache.validate_timestamps=${PHP_OPCACHE_VALIDATE_TIMESTAMPS}';         echo 'opcache.max_accelerated_files=${PHP_OPCACHE_MAX_ACCELERATED_FILES}';         echo 'opcache.memory_consumption=${PHP_OPCACHE_MEMORY_CONSUMPTION}';         echo 'opcache.max_wasted_percentage=${PHP_OPCACHE_MAX_WASTED_PERCENTAGE}';         echo 'opcache.interned_strings_buffer=16';         echo 'opcache.fast_shutdown=1';     } > ${PHP_INI_DIR}/conf.d/opcache-recommended.ini;         echo 'apc.enable_cli=1' >> ${PHP_INI_DIR}/conf.d/docker-php-ext-apcu.ini;         {         echo 'apc.serializer=igbinary';         echo 'session.serialize_handler=igbinary';         echo 'session.upload_progress.enabled=0';     } >> "${PHP_INI_DIR}/conf.d/docker-php-ext-igbinary.ini";         {         echo 'memory_limit=${PHP_MEMORY_LIMIT}';         echo 'upload_max_filesize=${PHP_UPLOAD_LIMIT}';         echo 'post_max_size=${PHP_UPLOAD_LIMIT}';     } > ${PHP_INI_DIR}/conf.d/limits.ini; # buildkit
# Sat, 26 Dec 2026 22:56:57 GMT
RUN set -eux;         a2enmod headers rewrite remoteip;     {         echo RemoteIPHeader X-Real-IP;         echo RemoteIPTrustedProxy 10.0.0.0/8;         echo RemoteIPTrustedProxy 172.16.0.0/12;         echo RemoteIPTrustedProxy 192.168.0.0/16;     } > ${APACHE_CONFDIR}/conf-available/remoteip.conf;     a2enconf remoteip # buildkit
# Sat, 26 Dec 2026 22:56:57 GMT
ENV APACHE_BODY_LIMIT=1073741824
# Sat, 26 Dec 2026 22:56:57 GMT
RUN set -eux;         {         echo 'LimitRequestBody ${APACHE_BODY_LIMIT}';     } > ${APACHE_CONFDIR}/conf-available/apache-limits.conf;     a2enconf apache-limits # buildkit
# Sat, 26 Dec 2026 22:56:57 GMT
RUN set -eux;         APACHE_DOCUMENT_ROOT=/var/www/html/public;     sed -ri -e "s!/var/www/html!${APACHE_DOCUMENT_ROOT}!g" ${APACHE_CONFDIR}/sites-available/*.conf;     sed -ri -e "s!/var/www/!${APACHE_DOCUMENT_ROOT}!g" ${APACHE_CONFDIR}/apache2.conf ${APACHE_CONFDIR}/conf-available/*.conf # buildkit
# Sat, 26 Dec 2026 22:56:57 GMT
COPY entrypoint.sh queue.sh cron.sh /usr/local/bin/ # buildkit
# Sat, 26 Dec 2026 22:56:57 GMT
COPY --chown=www-data:www-data env.production .env # buildkit
# Sat, 26 Dec 2026 22:56:57 GMT
WORKDIR /var/www/html
# Sat, 26 Dec 2026 22:56:57 GMT
ENV MONICA_VERSION=v6.0.0-preview.3
# Sat, 26 Dec 2026 22:56:57 GMT
LABEL org.opencontainers.image.revision=30ba3fba668a0ffcf184dbbdc113ad9a4f997f23 org.opencontainers.image.version=v6.0.0-preview.3
# Sat, 26 Dec 2026 22:57:21 GMT
RUN set -eux;         fetchDeps="         gnupg         dirmngr     ";     apt-get update;     apt-get install -y --no-install-recommends $fetchDeps;         for ext in tar.bz2 tar.bz2.asc; do         curl -fsSL -o monica-${MONICA_VERSION}.$ext "https://github.com/monicahq/monica/releases/download/${MONICA_VERSION}/monica-${MONICA_VERSION}.$ext";     done;         GPGKEY='BDAB0D0D36A00466A2964E85DE15667131EA6018';     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$GPGKEY";     gpg --batch --verify monica-${MONICA_VERSION}.tar.bz2.asc monica-${MONICA_VERSION}.tar.bz2;         tar -xf monica-${MONICA_VERSION}.tar.bz2 -C /var/www/html --strip-components=1 --no-same-owner;     chown --recursive www-data:www-data storage bootstrap/cache;     ln -s $(pwd)/storage/app/public public/storage;         gpgconf --kill all;     rm -rf "$GNUPGHOME" monica-${MONICA_VERSION}.tar.bz2 monica-${MONICA_VERSION}.tar.bz2.asc;         apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false $fetchDeps;     apt-get distclean # buildkit
# Sat, 26 Dec 2026 22:57:21 GMT
USER www-data
# Sat, 26 Dec 2026 22:57:21 GMT
ENTRYPOINT ["entrypoint.sh"]
# Sat, 26 Dec 2026 22:57:21 GMT
CMD ["apache2-foreground"]
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5b4084a98d61bcc62fecb9f0fe2e746ce1f88d1ffa04d61b424b82857651eb18`  
		Last Modified: Sat, 19 Dec 2026 02:23:34 GMT  
		Size: 226.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ea9f15724f75a0baeca57944d5ee0520bc5a0b0945d74ed054e0d5229dafb087`  
		Last Modified: Sat, 19 Dec 2026 02:23:37 GMT  
		Size: 117.8 MB (117798061 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:34ceb9d9633dbd84995dc44a78a8d0797f5aa9e7c66b1a95cca98a9c268bd6c0`  
		Last Modified: Sat, 19 Dec 2026 02:23:34 GMT  
		Size: 223.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8ee017f84ab3d20ac770d80f971fc31350eb69452fe8bbb05fe64e6df20efabc`  
		Last Modified: Sat, 19 Dec 2026 02:23:34 GMT  
		Size: 4.3 MB (4262391 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1eeb3a98b6cb85c94acc8a5818eb329e9ea7c4a45f3d908b9697bde3c1c54628`  
		Last Modified: Sat, 19 Dec 2026 02:23:35 GMT  
		Size: 429.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3c575af08b3a93c20e8abf946788a4b0658b518d4dbde5cbe4d2f5d282bafaa3`  
		Last Modified: Sat, 19 Dec 2026 02:23:35 GMT  
		Size: 481.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fb40a5a0efa1102e8a0ad555e231b072770427f556e30a2279221576f97e8fbd`  
		Last Modified: Sat, 19 Dec 2026 02:23:36 GMT  
		Size: 14.8 MB (14847794 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a40ea8d88fd7c0421a97815b197cc35b87bdb9fb626426fe917a8a0f2c08ab94`  
		Last Modified: Sat, 19 Dec 2026 02:23:36 GMT  
		Size: 489.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b8673fe22827200df1cc63201d495ea7049d354c93809ff3e7ade9b67d96eb3a`  
		Last Modified: Sat, 19 Dec 2026 02:23:37 GMT  
		Size: 15.3 MB (15272584 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e79db5a59eac6e6f528afb224278685877e82c95cd4107ee1082361c10e63bd4`  
		Last Modified: Sat, 19 Dec 2026 02:23:37 GMT  
		Size: 2.5 KB (2459 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:18ef20b3326810b11d1667465edfd6d4cfc1554b4fbf4cd3a3280f536f95e639`  
		Last Modified: Sat, 19 Dec 2026 02:23:38 GMT  
		Size: 247.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9fe1f0ec6f7d96e5d14e5a2188e3f4d1173dfadacf5837a5324bc7cb633411fe`  
		Last Modified: Sat, 19 Dec 2026 02:23:38 GMT  
		Size: 891.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3317207fd0840c881f264c65448f945bb27d10f4692b05ba60478180b3bce814`  
		Last Modified: Sat, 26 Dec 2026 22:57:34 GMT  
		Size: 19.6 MB (19563544 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2fa808b57c372e40cb9bac565230c0a5c6e7aabf91ad01b83c804a06b36cabbc`  
		Last Modified: Sat, 26 Dec 2026 22:57:34 GMT  
		Size: 663.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d49aac9dddd7df3df9f5f280c84c03c22af80f460452a560ddcddbb9a932f1f1`  
		Last Modified: Sat, 26 Dec 2026 22:57:34 GMT  
		Size: 576.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:09d5d6b24f446456d9155f7b32d9d3ddd32e3f5296995db25edf43883d6950e5`  
		Last Modified: Sat, 26 Dec 2026 22:57:34 GMT  
		Size: 402.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7ccd10deba27c3b8203f2f9e61ccba3fc7c6991a326a8a2a0d394c281c841f6e`  
		Last Modified: Sat, 26 Dec 2026 22:57:35 GMT  
		Size: 7.6 KB (7636 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:84d940187476193bc3abc1ba685ccf756a95e590e475c41a9b1702c6a692604c`  
		Last Modified: Sat, 26 Dec 2026 22:57:35 GMT  
		Size: 972.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a2bb5a28f8b57e392a0b132d273c6be77b1a31b78f65f39f090e2cfbb06b9944`  
		Last Modified: Sat, 26 Dec 2026 22:57:35 GMT  
		Size: 431.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f423400b91ebba889743ff6082846a2a1b43638a64bf0795c37eda599b3e2a05`  
		Last Modified: Sat, 26 Dec 2026 22:57:40 GMT  
		Size: 208.7 MB (208732369 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `monica:6-apache-trixie` - unknown; unknown

```console
$ docker pull monica@sha256:d13f1f38c5e01cc8a7f1c63becf5e66f43fdbb73cf81f8024f496e0d42402aa7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **66.8 KB (66808 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3a86ec5ddf47016d0ff06836633c983f92889cce94b756e9a394af9e697f91be`

```dockerfile
```

-	Layers:
	-	`sha256:2b2eab0747dd57acc38fa224438ce5d3aab9a1707044f01c989607164809f32e`  
		Last Modified: Sat, 26 Dec 2026 22:57:33 GMT  
		Size: 66.8 KB (66808 bytes)  
		MIME: application/vnd.in-toto+json

### `monica:6-apache-trixie` - linux; arm variant v5

```console
$ docker pull monica@sha256:5496cda0bc2243f2924b93ec402e5433cbc05325419255c329c59902d374d9bb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **382.9 MB (382879687 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ba7f59a4f8d63cb8cc13982d238d67242cffecb94bae3c5a33a72b6395f9db21`
-	Entrypoint: `["entrypoint.sh"]`
-	Default Command: `["apache2-foreground"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armel' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:18:32 GMT
RUN set -eux; 	{ 		echo 'Package: php*'; 		echo 'Pin: release *'; 		echo 'Pin-Priority: -1'; 	} > /etc/apt/preferences.d/no-debian-php # buildkit
# Sat, 19 Dec 2026 02:18:55 GMT
ENV PHPIZE_DEPS=autoconf 		dpkg-dev 		file 		g++ 		gcc 		libc-dev 		make 		pkgconf 		re2c
# Sat, 19 Dec 2026 02:18:55 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		$PHPIZE_DEPS 		ca-certificates 		curl 		xz-utils 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 02:18:55 GMT
ENV PHP_INI_DIR=/usr/local/etc/php
# Sat, 19 Dec 2026 02:18:55 GMT
RUN set -eux; 	mkdir -p "$PHP_INI_DIR/conf.d"; 	[ ! -d /var/www/html ]; 	mkdir -p /var/www/html; 	chown www-data:www-data /var/www/html; 	chmod 1777 /var/www/html # buildkit
# Sat, 19 Dec 2026 02:18:55 GMT
ENV APACHE_CONFDIR=/etc/apache2
# Sat, 19 Dec 2026 02:18:55 GMT
ENV APACHE_ENVVARS=/etc/apache2/envvars
# Sat, 19 Dec 2026 02:19:04 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends apache2; 	apt-get dist-clean; 		sed -ri 's/^export ([^=]+)=(.*)$/: ${\1:=\2}\nexport \1/' "$APACHE_ENVVARS"; 		. "$APACHE_ENVVARS"; 	for dir in 		"$APACHE_LOCK_DIR" 		"$APACHE_RUN_DIR" 		"$APACHE_LOG_DIR" 		"$APACHE_RUN_DIR/socks" 	; do 		rm -rvf "$dir"; 		mkdir -p "$dir"; 		chown "$APACHE_RUN_USER:$APACHE_RUN_GROUP" "$dir"; 		chmod 1777 "$dir"; 	done; 		rm -rvf /var/www/html/*; 		ln -sfT /dev/stderr "$APACHE_LOG_DIR/error.log"; 	ln -sfT /dev/stdout "$APACHE_LOG_DIR/access.log"; 	ln -sfT /dev/stdout "$APACHE_LOG_DIR/other_vhosts_access.log"; 	chown -R --no-dereference "$APACHE_RUN_USER:$APACHE_RUN_GROUP" "$APACHE_LOG_DIR" # buildkit
# Sat, 19 Dec 2026 02:19:04 GMT
RUN a2dismod mpm_event && a2enmod mpm_prefork # buildkit
# Sat, 19 Dec 2026 02:19:05 GMT
RUN { 		echo '<FilesMatch \.php$>'; 		echo '\tSetHandler application/x-httpd-php'; 		echo '</FilesMatch>'; 		echo; 		echo 'DirectoryIndex disabled'; 		echo 'DirectoryIndex index.php index.html'; 		echo; 		echo '<Directory /var/www/>'; 		echo '\tOptions -Indexes'; 		echo '\tAllowOverride All'; 		echo '</Directory>'; 	} | tee "$APACHE_CONFDIR/conf-available/docker-php.conf" 	&& a2enconf docker-php # buildkit
# Sat, 19 Dec 2026 02:19:05 GMT
ENV PHP_CFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Sat, 19 Dec 2026 02:19:05 GMT
ENV PHP_CPPFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Sat, 19 Dec 2026 02:19:05 GMT
ENV PHP_LDFLAGS=-Wl,-O1 -pie
# Sat, 19 Dec 2026 02:19:05 GMT
ENV GPG_KEYS=1198C0117593497A5EC5C199286AF1F9897469DC 49D9AF6BC72A80D6691719C8AA23F5BE9C7097D4 D95C03BC702BE9515344AE3374E44BC9067701A5
# Sat, 19 Dec 2026 02:19:05 GMT
ENV PHP_VERSION=8.5.14
# Sat, 19 Dec 2026 02:19:05 GMT
ENV PHP_URL=https://www.php.net/distributions/php-8.5.14.tar.xz PHP_ASC_URL=https://www.php.net/distributions/php-8.5.14.tar.xz.asc
# Sat, 19 Dec 2026 02:19:05 GMT
ENV PHP_SHA256=1aa2b57cb65747377cb76c54c21780b6fb5b1906af431f8e2812e5ab3435e17e
# Sat, 19 Dec 2026 02:19:17 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends gnupg; 	apt-get dist-clean; 		mkdir -p /usr/src; 	cd /usr/src; 		curl -fsSL -o php.tar.xz "$PHP_URL"; 		if [ -n "$PHP_SHA256" ]; then 		echo "$PHP_SHA256 *php.tar.xz" | sha256sum -c -; 	fi; 		curl -fsSL -o php.tar.xz.asc "$PHP_ASC_URL"; 	export GNUPGHOME="$(mktemp -d)"; 	for key in $GPG_KEYS; do 		gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	done; 	gpg --batch --verify php.tar.xz.asc php.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false # buildkit
# Sat, 19 Dec 2026 02:19:17 GMT
COPY docker-php-source /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:22:44 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		apache2-dev 		libargon2-dev 		libcurl4-openssl-dev 		libonig-dev 		libreadline-dev 		libsodium-dev 		libsqlite3-dev 		libssl-dev 		libxml2-dev 		zlib1g-dev 	; 		export 		CFLAGS="$PHP_CFLAGS" 		CPPFLAGS="$PHP_CPPFLAGS" 		LDFLAGS="$PHP_LDFLAGS" 		PHP_BUILD_PROVIDER='https://github.com/docker-library/php' 		PHP_UNAME='Linux - Docker' 	; 	docker-php-source extract; 	cd /usr/src/php; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	debMultiarch="$(dpkg-architecture --query DEB_BUILD_MULTIARCH)"; 	if [ ! -d /usr/include/curl ]; then 		ln -sT "/usr/include/$debMultiarch/curl" /usr/local/include/curl; 	fi; 	case "$gnuArch" in 		'i686-linux-'*) 			export 				CFLAGS="$CFLAGS -msse2 -mfpmath=sse" 				CPPFLAGS="$CPPFLAGS -msse2 -mfpmath=sse" 			; 			;; 	esac; 	test "$PHP_INI_DIR" != "${PHP_INI_DIR%/php}"; 	./configure 		--build="$gnuArch" 		--sysconfdir="${PHP_INI_DIR%/php}" 		--with-config-file-path="$PHP_INI_DIR" 		--with-config-file-scan-dir="$PHP_INI_DIR/conf.d" 				--enable-option-checking=fatal 				--with-mhash 				--with-pic 				--enable-mbstring 		--enable-mysqlnd 		--with-password-argon2 		--with-sodium=shared 		--with-pdo-sqlite=/usr 		--with-sqlite3=/usr 				--with-curl 		--with-iconv 		--with-openssl 		--with-readline 		--with-zlib 				--disable-phpdbg 				--with-pear 				--with-libdir="lib/$debMultiarch" 				--disable-cgi 				--with-apxs2 	; 	make -j "$(nproc)"; 	find -type f -name '*.a' -delete; 	make install; 	find 		/usr/local 		-type f 		-perm '/0111' 		-exec sh -euxc ' 			strip --strip-all "$@" || : 		' -- '{}' + 	; 	make clean; 		cp -v php.ini-* "$PHP_INI_DIR/"; 		cd /; 	docker-php-source delete; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -rt dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		pecl update-channels; 	rm -rf /tmp/pear ~/.pearrc; 		php --version # buildkit
# Sat, 19 Dec 2026 02:22:44 GMT
COPY docker-php-ext-* docker-php-entrypoint /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:22:44 GMT
RUN docker-php-ext-enable sodium # buildkit
# Sat, 19 Dec 2026 02:22:44 GMT
ENTRYPOINT ["docker-php-entrypoint"]
# Sat, 19 Dec 2026 02:22:44 GMT
STOPSIGNAL SIGWINCH
# Sat, 19 Dec 2026 02:22:44 GMT
COPY apache2-foreground /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:22:44 GMT
WORKDIR /var/www/html
# Sat, 19 Dec 2026 02:22:44 GMT
EXPOSE map[80/tcp:{}]
# Sat, 19 Dec 2026 02:22:44 GMT
CMD ["apache2-foreground"]
# Sat, 26 Dec 2026 22:48:12 GMT
LABEL org.opencontainers.image.authors=Alexis Saettler <alexis@saettler.org> org.opencontainers.image.title=MonicaHQ, the Personal Relationship Manager org.opencontainers.image.description=This is MonicaHQ, your personal memory! MonicaHQ is like a CRM but for the friends, family, and acquaintances around you. org.opencontainers.image.url=https://monicahq.com org.opencontainers.image.source=https://github.com/monicahq/docker org.opencontainers.image.vendor=Monica
# Sat, 26 Dec 2026 22:48:12 GMT
RUN set -eux;         savedAptMark="$(apt-mark showmanual)";         apt-get update;     apt-get install -y --no-install-recommends         libcurl4-openssl-dev         libfreetype6-dev         libgmp-dev         libicu-dev         libjpeg62-turbo-dev         liblz4-dev         libmemcached-dev         libpng-dev         libpq-dev         libssl-dev         libtool         libwebp-dev         libxml2-dev         libzip-dev         unzip     ;         debMultiarch="$(dpkg-architecture --query DEB_BUILD_MULTIARCH)";     if [ ! -e /usr/include/gmp.h ]; then ln -s /usr/include/$debMultiarch/gmp.h /usr/include/gmp.h; fi;    docker-php-ext-configure intl;     docker-php-ext-configure gd --with-jpeg --with-freetype --with-webp;     docker-php-ext-configure gmp;     docker-php-ext-install -j$(nproc)         bcmath         intl         gd         gmp         mysqli         pdo_mysql         pdo_pgsql         soap         zip     ; 	curl -fsSL https://github.com/php/pie/releases/download/1.6.4/pie.phar -o /tmp/pie.phar; 	echo '16e87b4e3870dc3045690afaf0b6833dab4af23b418cebd121aedb96ffe1946d /tmp/pie.phar' | sha256sum --strict --check -;         php /tmp/pie.phar install --no-cache         apcu/apcu:5.2.0         igbinary/igbinary:3.2.17RC1         php-memcached/php-memcached:3.4.0         --enable-memcached-igbinary         phpredis/phpredis:6.3.0         --enable-redis-igbinary --enable-redis-zstd --enable-redis-lz4 --with-liblz4=/usr     ;     rm -f /tmp/pie.phar;     docker-php-ext-enable         apcu         igbinary         memcached         redis     ;         apt-mark auto '.*' > /dev/null;     apt-mark manual $savedAptMark;     ldd "$(php -r 'echo ini_get("extension_dir");')"/*.so 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }'         | sort -u         | xargs -r dpkg-query --search         | cut -d: -f1         | sort -u         | xargs -rt apt-mark manual;         apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false;     apt-get distclean # buildkit
# Sat, 26 Dec 2026 22:48:12 GMT
ENV PHP_OPCACHE_VALIDATE_TIMESTAMPS=0 PHP_OPCACHE_MAX_ACCELERATED_FILES=20000 PHP_OPCACHE_MEMORY_CONSUMPTION=192 PHP_OPCACHE_MAX_WASTED_PERCENTAGE=10
# Sat, 26 Dec 2026 22:48:12 GMT
ENV PHP_MEMORY_LIMIT=512M PHP_UPLOAD_LIMIT=512M
# Sat, 26 Dec 2026 22:48:12 GMT
RUN set -eux;         {         echo '[opcache]';         echo 'opcache.enable=1';         echo 'opcache.revalidate_freq=0';         echo 'opcache.validate_timestamps=${PHP_OPCACHE_VALIDATE_TIMESTAMPS}';         echo 'opcache.max_accelerated_files=${PHP_OPCACHE_MAX_ACCELERATED_FILES}';         echo 'opcache.memory_consumption=${PHP_OPCACHE_MEMORY_CONSUMPTION}';         echo 'opcache.max_wasted_percentage=${PHP_OPCACHE_MAX_WASTED_PERCENTAGE}';         echo 'opcache.interned_strings_buffer=16';         echo 'opcache.fast_shutdown=1';     } > ${PHP_INI_DIR}/conf.d/opcache-recommended.ini;         echo 'apc.enable_cli=1' >> ${PHP_INI_DIR}/conf.d/docker-php-ext-apcu.ini;         {         echo 'apc.serializer=igbinary';         echo 'session.serialize_handler=igbinary';         echo 'session.upload_progress.enabled=0';     } >> "${PHP_INI_DIR}/conf.d/docker-php-ext-igbinary.ini";         {         echo 'memory_limit=${PHP_MEMORY_LIMIT}';         echo 'upload_max_filesize=${PHP_UPLOAD_LIMIT}';         echo 'post_max_size=${PHP_UPLOAD_LIMIT}';     } > ${PHP_INI_DIR}/conf.d/limits.ini; # buildkit
# Sat, 26 Dec 2026 22:48:13 GMT
RUN set -eux;         a2enmod headers rewrite remoteip;     {         echo RemoteIPHeader X-Real-IP;         echo RemoteIPTrustedProxy 10.0.0.0/8;         echo RemoteIPTrustedProxy 172.16.0.0/12;         echo RemoteIPTrustedProxy 192.168.0.0/16;     } > ${APACHE_CONFDIR}/conf-available/remoteip.conf;     a2enconf remoteip # buildkit
# Sat, 26 Dec 2026 22:48:13 GMT
ENV APACHE_BODY_LIMIT=1073741824
# Sat, 26 Dec 2026 22:48:13 GMT
RUN set -eux;         {         echo 'LimitRequestBody ${APACHE_BODY_LIMIT}';     } > ${APACHE_CONFDIR}/conf-available/apache-limits.conf;     a2enconf apache-limits # buildkit
# Sat, 26 Dec 2026 22:48:13 GMT
RUN set -eux;         APACHE_DOCUMENT_ROOT=/var/www/html/public;     sed -ri -e "s!/var/www/html!${APACHE_DOCUMENT_ROOT}!g" ${APACHE_CONFDIR}/sites-available/*.conf;     sed -ri -e "s!/var/www/!${APACHE_DOCUMENT_ROOT}!g" ${APACHE_CONFDIR}/apache2.conf ${APACHE_CONFDIR}/conf-available/*.conf # buildkit
# Sat, 26 Dec 2026 22:48:13 GMT
COPY entrypoint.sh queue.sh cron.sh /usr/local/bin/ # buildkit
# Sat, 26 Dec 2026 22:48:13 GMT
COPY --chown=www-data:www-data env.production .env # buildkit
# Sat, 26 Dec 2026 22:48:13 GMT
WORKDIR /var/www/html
# Sat, 26 Dec 2026 22:48:13 GMT
ENV MONICA_VERSION=v6.0.0-preview.3
# Sat, 26 Dec 2026 22:48:13 GMT
LABEL org.opencontainers.image.revision=30ba3fba668a0ffcf184dbbdc113ad9a4f997f23 org.opencontainers.image.version=v6.0.0-preview.3
# Sat, 26 Dec 2026 22:48:50 GMT
RUN set -eux;         fetchDeps="         gnupg         dirmngr     ";     apt-get update;     apt-get install -y --no-install-recommends $fetchDeps;         for ext in tar.bz2 tar.bz2.asc; do         curl -fsSL -o monica-${MONICA_VERSION}.$ext "https://github.com/monicahq/monica/releases/download/${MONICA_VERSION}/monica-${MONICA_VERSION}.$ext";     done;         GPGKEY='BDAB0D0D36A00466A2964E85DE15667131EA6018';     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$GPGKEY";     gpg --batch --verify monica-${MONICA_VERSION}.tar.bz2.asc monica-${MONICA_VERSION}.tar.bz2;         tar -xf monica-${MONICA_VERSION}.tar.bz2 -C /var/www/html --strip-components=1 --no-same-owner;     chown --recursive www-data:www-data storage bootstrap/cache;     ln -s $(pwd)/storage/app/public public/storage;         gpgconf --kill all;     rm -rf "$GNUPGHOME" monica-${MONICA_VERSION}.tar.bz2 monica-${MONICA_VERSION}.tar.bz2.asc;         apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false $fetchDeps;     apt-get distclean # buildkit
# Sat, 26 Dec 2026 22:48:50 GMT
USER www-data
# Sat, 26 Dec 2026 22:48:50 GMT
ENTRYPOINT ["entrypoint.sh"]
# Sat, 26 Dec 2026 22:48:50 GMT
CMD ["apache2-foreground"]
```

-	Layers:
	-	`sha256:3d0dabce55fb6fcd7ffd88ac78361d9c054eb1f9df99ca2b138f247463822874`  
		Last Modified: Sat, 19 Dec 2026 01:14:59 GMT  
		Size: 28.1 MB (28096397 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:43d40c25fe7e545b103d8d45f1bc5c72b54dbb74c0d4735fedf3643f8de6545d`  
		Last Modified: Sat, 19 Dec 2026 02:23:05 GMT  
		Size: 224.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:23136fbee18f6caee6ec73b95782eab6506e2fc4fb5752ca92a256f1db3bd1bb`  
		Last Modified: Sat, 19 Dec 2026 02:23:08 GMT  
		Size: 94.8 MB (94844587 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aad7ef4f295dc862334a9f5b81d7c624b7d6b7be035056b46231de4fbedc4bc9`  
		Last Modified: Sat, 19 Dec 2026 02:22:45 GMT  
		Size: 225.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6cb4b5e45e08b21442761f9ecc6c9dda80bf9132673998e390da2cd82e3dd917`  
		Last Modified: Sat, 19 Dec 2026 02:23:05 GMT  
		Size: 4.1 MB (4116440 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c1a895ac368331cb6862b6fa92c85544bd5d5e3bc2c7aae26c9049f547fa940b`  
		Last Modified: Sat, 19 Dec 2026 02:23:06 GMT  
		Size: 428.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2f57ed75b88cd130d903d40c1c71c532c3980135c3557ed98af52fbc1c922f14`  
		Last Modified: Sat, 19 Dec 2026 02:23:06 GMT  
		Size: 485.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c3c424dcbdb819c3da0a79e5facf36f84eed3badd9497c69ed638868be1514c5`  
		Last Modified: Sat, 19 Dec 2026 02:23:07 GMT  
		Size: 14.8 MB (14844667 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98939868854e357e72087cca94c411ec36632b4b6f20c145b231f9c75c7f85e0`  
		Last Modified: Sat, 19 Dec 2026 02:23:07 GMT  
		Size: 489.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4d69cfb73adb469c0f9d3daf3340e8e42f3c3cd4b4852531a06f59b9833343e6`  
		Last Modified: Sat, 19 Dec 2026 02:23:08 GMT  
		Size: 13.3 MB (13322830 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7fb857a332c8c4f9de2208e010705b96ba0aecee8aee552a03cf2ac0a494bc07`  
		Last Modified: Sat, 19 Dec 2026 02:23:08 GMT  
		Size: 2.5 KB (2459 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c778270a5d904cf1997f9a0e949bfefc04a8888db9569ec647bede3a526b4f8c`  
		Last Modified: Sat, 19 Dec 2026 02:23:09 GMT  
		Size: 247.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c20aaf0488a6b7823a22a19312eef1c970cc51fb40e1fe695e6689b9d4a02103`  
		Last Modified: Sat, 19 Dec 2026 02:23:09 GMT  
		Size: 890.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:da67621460a5514e33e1183a66b376f206516ad28558a763b49070c03dc41507`  
		Last Modified: Sat, 26 Dec 2026 22:49:06 GMT  
		Size: 18.9 MB (18909977 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fe52890c9ae069bfa867514e82bf18d659b14908fc0706fac6844a08208ab082`  
		Last Modified: Sat, 26 Dec 2026 22:49:06 GMT  
		Size: 661.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f2b6f8e35ee08fc39f9ae5f43ffd34be3c7e4ec239ad36f7e197a05fcfaefa0`  
		Last Modified: Sat, 26 Dec 2026 22:49:06 GMT  
		Size: 590.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:52cb76322924184cc49495f3ffb8d21e75e8c33ae04b3c4864ccb22f60ec6362`  
		Last Modified: Sat, 26 Dec 2026 22:49:06 GMT  
		Size: 403.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:55b3ec383898450554cbee03d7f772232c97d487f0c9f938ce22896a7b8adaa8`  
		Last Modified: Sat, 26 Dec 2026 22:49:07 GMT  
		Size: 7.6 KB (7634 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dbbcfb79f848a11fa1705b82a44b773764842861793b07b93d79bc21c886ff82`  
		Last Modified: Sat, 26 Dec 2026 22:49:07 GMT  
		Size: 969.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9875a587d4c58fd1ad00df33e00d67cddae17747fe63c31f0fef9966f022a523`  
		Last Modified: Sat, 26 Dec 2026 22:49:07 GMT  
		Size: 430.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ca8241f7e7824c013a0605b34516db5b0aa041e2b0194f7cb924adaa556733bd`  
		Last Modified: Sat, 26 Dec 2026 22:49:12 GMT  
		Size: 208.7 MB (208728591 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `monica:6-apache-trixie` - unknown; unknown

```console
$ docker pull monica@sha256:e67e8218ac85dcc29ae43b28f226d917104bb2f0445350d525c6516ffa2abfd6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **67.0 KB (66975 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:58ce2d8e418cf6922f9cf6f7f76aca87a77b34953fe767d9ac5c0cf63b2c1fa8`

```dockerfile
```

-	Layers:
	-	`sha256:8a0091ce1d0c04fa22186450fdd15758cb527b87a18c1a5d8aad13e17b4cd0df`  
		Last Modified: Sat, 26 Dec 2026 22:49:06 GMT  
		Size: 67.0 KB (66975 bytes)  
		MIME: application/vnd.in-toto+json

### `monica:6-apache-trixie` - linux; arm variant v7

```console
$ docker pull monica@sha256:c395d543790208eff35eec5e3880bd44bd848db47e57646d2d32f1f440922b59
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **371.2 MB (371198221 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4b44003c97f2fb4b26ea2b140d7fb8740e0b11bab759718ca96aef0712c90e4e`
-	Entrypoint: `["entrypoint.sh"]`
-	Default Command: `["apache2-foreground"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:31:20 GMT
RUN set -eux; 	{ 		echo 'Package: php*'; 		echo 'Pin: release *'; 		echo 'Pin-Priority: -1'; 	} > /etc/apt/preferences.d/no-debian-php # buildkit
# Sat, 19 Dec 2026 02:31:38 GMT
ENV PHPIZE_DEPS=autoconf 		dpkg-dev 		file 		g++ 		gcc 		libc-dev 		make 		pkgconf 		re2c
# Sat, 19 Dec 2026 02:31:38 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		$PHPIZE_DEPS 		ca-certificates 		curl 		xz-utils 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 02:31:38 GMT
ENV PHP_INI_DIR=/usr/local/etc/php
# Sat, 19 Dec 2026 02:31:38 GMT
RUN set -eux; 	mkdir -p "$PHP_INI_DIR/conf.d"; 	[ ! -d /var/www/html ]; 	mkdir -p /var/www/html; 	chown www-data:www-data /var/www/html; 	chmod 1777 /var/www/html # buildkit
# Sat, 19 Dec 2026 02:31:38 GMT
ENV APACHE_CONFDIR=/etc/apache2
# Sat, 19 Dec 2026 02:31:38 GMT
ENV APACHE_ENVVARS=/etc/apache2/envvars
# Sat, 19 Dec 2026 02:31:45 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends apache2; 	apt-get dist-clean; 		sed -ri 's/^export ([^=]+)=(.*)$/: ${\1:=\2}\nexport \1/' "$APACHE_ENVVARS"; 		. "$APACHE_ENVVARS"; 	for dir in 		"$APACHE_LOCK_DIR" 		"$APACHE_RUN_DIR" 		"$APACHE_LOG_DIR" 		"$APACHE_RUN_DIR/socks" 	; do 		rm -rvf "$dir"; 		mkdir -p "$dir"; 		chown "$APACHE_RUN_USER:$APACHE_RUN_GROUP" "$dir"; 		chmod 1777 "$dir"; 	done; 		rm -rvf /var/www/html/*; 		ln -sfT /dev/stderr "$APACHE_LOG_DIR/error.log"; 	ln -sfT /dev/stdout "$APACHE_LOG_DIR/access.log"; 	ln -sfT /dev/stdout "$APACHE_LOG_DIR/other_vhosts_access.log"; 	chown -R --no-dereference "$APACHE_RUN_USER:$APACHE_RUN_GROUP" "$APACHE_LOG_DIR" # buildkit
# Sat, 19 Dec 2026 02:31:45 GMT
RUN a2dismod mpm_event && a2enmod mpm_prefork # buildkit
# Sat, 19 Dec 2026 02:31:46 GMT
RUN { 		echo '<FilesMatch \.php$>'; 		echo '\tSetHandler application/x-httpd-php'; 		echo '</FilesMatch>'; 		echo; 		echo 'DirectoryIndex disabled'; 		echo 'DirectoryIndex index.php index.html'; 		echo; 		echo '<Directory /var/www/>'; 		echo '\tOptions -Indexes'; 		echo '\tAllowOverride All'; 		echo '</Directory>'; 	} | tee "$APACHE_CONFDIR/conf-available/docker-php.conf" 	&& a2enconf docker-php # buildkit
# Sat, 19 Dec 2026 02:31:46 GMT
ENV PHP_CFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Sat, 19 Dec 2026 02:31:46 GMT
ENV PHP_CPPFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Sat, 19 Dec 2026 02:31:46 GMT
ENV PHP_LDFLAGS=-Wl,-O1 -pie
# Sat, 19 Dec 2026 02:31:46 GMT
ENV GPG_KEYS=1198C0117593497A5EC5C199286AF1F9897469DC 49D9AF6BC72A80D6691719C8AA23F5BE9C7097D4 D95C03BC702BE9515344AE3374E44BC9067701A5
# Sat, 19 Dec 2026 02:31:46 GMT
ENV PHP_VERSION=8.5.14
# Sat, 19 Dec 2026 02:31:46 GMT
ENV PHP_URL=https://www.php.net/distributions/php-8.5.14.tar.xz PHP_ASC_URL=https://www.php.net/distributions/php-8.5.14.tar.xz.asc
# Sat, 19 Dec 2026 02:31:46 GMT
ENV PHP_SHA256=1aa2b57cb65747377cb76c54c21780b6fb5b1906af431f8e2812e5ab3435e17e
# Sat, 19 Dec 2026 02:31:55 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends gnupg; 	apt-get dist-clean; 		mkdir -p /usr/src; 	cd /usr/src; 		curl -fsSL -o php.tar.xz "$PHP_URL"; 		if [ -n "$PHP_SHA256" ]; then 		echo "$PHP_SHA256 *php.tar.xz" | sha256sum -c -; 	fi; 		curl -fsSL -o php.tar.xz.asc "$PHP_ASC_URL"; 	export GNUPGHOME="$(mktemp -d)"; 	for key in $GPG_KEYS; do 		gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	done; 	gpg --batch --verify php.tar.xz.asc php.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false # buildkit
# Sat, 19 Dec 2026 02:31:56 GMT
COPY docker-php-source /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:34:59 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		apache2-dev 		libargon2-dev 		libcurl4-openssl-dev 		libonig-dev 		libreadline-dev 		libsodium-dev 		libsqlite3-dev 		libssl-dev 		libxml2-dev 		zlib1g-dev 	; 		export 		CFLAGS="$PHP_CFLAGS" 		CPPFLAGS="$PHP_CPPFLAGS" 		LDFLAGS="$PHP_LDFLAGS" 		PHP_BUILD_PROVIDER='https://github.com/docker-library/php' 		PHP_UNAME='Linux - Docker' 	; 	docker-php-source extract; 	cd /usr/src/php; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	debMultiarch="$(dpkg-architecture --query DEB_BUILD_MULTIARCH)"; 	if [ ! -d /usr/include/curl ]; then 		ln -sT "/usr/include/$debMultiarch/curl" /usr/local/include/curl; 	fi; 	case "$gnuArch" in 		'i686-linux-'*) 			export 				CFLAGS="$CFLAGS -msse2 -mfpmath=sse" 				CPPFLAGS="$CPPFLAGS -msse2 -mfpmath=sse" 			; 			;; 	esac; 	test "$PHP_INI_DIR" != "${PHP_INI_DIR%/php}"; 	./configure 		--build="$gnuArch" 		--sysconfdir="${PHP_INI_DIR%/php}" 		--with-config-file-path="$PHP_INI_DIR" 		--with-config-file-scan-dir="$PHP_INI_DIR/conf.d" 				--enable-option-checking=fatal 				--with-mhash 				--with-pic 				--enable-mbstring 		--enable-mysqlnd 		--with-password-argon2 		--with-sodium=shared 		--with-pdo-sqlite=/usr 		--with-sqlite3=/usr 				--with-curl 		--with-iconv 		--with-openssl 		--with-readline 		--with-zlib 				--disable-phpdbg 				--with-pear 				--with-libdir="lib/$debMultiarch" 				--disable-cgi 				--with-apxs2 	; 	make -j "$(nproc)"; 	find -type f -name '*.a' -delete; 	make install; 	find 		/usr/local 		-type f 		-perm '/0111' 		-exec sh -euxc ' 			strip --strip-all "$@" || : 		' -- '{}' + 	; 	make clean; 		cp -v php.ini-* "$PHP_INI_DIR/"; 		cd /; 	docker-php-source delete; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -rt dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		pecl update-channels; 	rm -rf /tmp/pear ~/.pearrc; 		php --version # buildkit
# Sat, 19 Dec 2026 02:34:59 GMT
COPY docker-php-ext-* docker-php-entrypoint /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:34:59 GMT
RUN docker-php-ext-enable sodium # buildkit
# Sat, 19 Dec 2026 02:34:59 GMT
ENTRYPOINT ["docker-php-entrypoint"]
# Sat, 19 Dec 2026 02:34:59 GMT
STOPSIGNAL SIGWINCH
# Sat, 19 Dec 2026 02:34:59 GMT
COPY apache2-foreground /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:34:59 GMT
WORKDIR /var/www/html
# Sat, 19 Dec 2026 02:34:59 GMT
EXPOSE map[80/tcp:{}]
# Sat, 19 Dec 2026 02:34:59 GMT
CMD ["apache2-foreground"]
# Sat, 26 Dec 2026 22:48:05 GMT
LABEL org.opencontainers.image.authors=Alexis Saettler <alexis@saettler.org> org.opencontainers.image.title=MonicaHQ, the Personal Relationship Manager org.opencontainers.image.description=This is MonicaHQ, your personal memory! MonicaHQ is like a CRM but for the friends, family, and acquaintances around you. org.opencontainers.image.url=https://monicahq.com org.opencontainers.image.source=https://github.com/monicahq/docker org.opencontainers.image.vendor=Monica
# Sat, 26 Dec 2026 22:48:05 GMT
RUN set -eux;         savedAptMark="$(apt-mark showmanual)";         apt-get update;     apt-get install -y --no-install-recommends         libcurl4-openssl-dev         libfreetype6-dev         libgmp-dev         libicu-dev         libjpeg62-turbo-dev         liblz4-dev         libmemcached-dev         libpng-dev         libpq-dev         libssl-dev         libtool         libwebp-dev         libxml2-dev         libzip-dev         unzip     ;         debMultiarch="$(dpkg-architecture --query DEB_BUILD_MULTIARCH)";     if [ ! -e /usr/include/gmp.h ]; then ln -s /usr/include/$debMultiarch/gmp.h /usr/include/gmp.h; fi;    docker-php-ext-configure intl;     docker-php-ext-configure gd --with-jpeg --with-freetype --with-webp;     docker-php-ext-configure gmp;     docker-php-ext-install -j$(nproc)         bcmath         intl         gd         gmp         mysqli         pdo_mysql         pdo_pgsql         soap         zip     ; 	curl -fsSL https://github.com/php/pie/releases/download/1.6.4/pie.phar -o /tmp/pie.phar; 	echo '16e87b4e3870dc3045690afaf0b6833dab4af23b418cebd121aedb96ffe1946d /tmp/pie.phar' | sha256sum --strict --check -;         php /tmp/pie.phar install --no-cache         apcu/apcu:5.2.0         igbinary/igbinary:3.2.17RC1         php-memcached/php-memcached:3.4.0         --enable-memcached-igbinary         phpredis/phpredis:6.3.0         --enable-redis-igbinary --enable-redis-zstd --enable-redis-lz4 --with-liblz4=/usr     ;     rm -f /tmp/pie.phar;     docker-php-ext-enable         apcu         igbinary         memcached         redis     ;         apt-mark auto '.*' > /dev/null;     apt-mark manual $savedAptMark;     ldd "$(php -r 'echo ini_get("extension_dir");')"/*.so 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }'         | sort -u         | xargs -r dpkg-query --search         | cut -d: -f1         | sort -u         | xargs -rt apt-mark manual;         apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false;     apt-get distclean # buildkit
# Sat, 26 Dec 2026 22:48:05 GMT
ENV PHP_OPCACHE_VALIDATE_TIMESTAMPS=0 PHP_OPCACHE_MAX_ACCELERATED_FILES=20000 PHP_OPCACHE_MEMORY_CONSUMPTION=192 PHP_OPCACHE_MAX_WASTED_PERCENTAGE=10
# Sat, 26 Dec 2026 22:48:05 GMT
ENV PHP_MEMORY_LIMIT=512M PHP_UPLOAD_LIMIT=512M
# Sat, 26 Dec 2026 22:48:05 GMT
RUN set -eux;         {         echo '[opcache]';         echo 'opcache.enable=1';         echo 'opcache.revalidate_freq=0';         echo 'opcache.validate_timestamps=${PHP_OPCACHE_VALIDATE_TIMESTAMPS}';         echo 'opcache.max_accelerated_files=${PHP_OPCACHE_MAX_ACCELERATED_FILES}';         echo 'opcache.memory_consumption=${PHP_OPCACHE_MEMORY_CONSUMPTION}';         echo 'opcache.max_wasted_percentage=${PHP_OPCACHE_MAX_WASTED_PERCENTAGE}';         echo 'opcache.interned_strings_buffer=16';         echo 'opcache.fast_shutdown=1';     } > ${PHP_INI_DIR}/conf.d/opcache-recommended.ini;         echo 'apc.enable_cli=1' >> ${PHP_INI_DIR}/conf.d/docker-php-ext-apcu.ini;         {         echo 'apc.serializer=igbinary';         echo 'session.serialize_handler=igbinary';         echo 'session.upload_progress.enabled=0';     } >> "${PHP_INI_DIR}/conf.d/docker-php-ext-igbinary.ini";         {         echo 'memory_limit=${PHP_MEMORY_LIMIT}';         echo 'upload_max_filesize=${PHP_UPLOAD_LIMIT}';         echo 'post_max_size=${PHP_UPLOAD_LIMIT}';     } > ${PHP_INI_DIR}/conf.d/limits.ini; # buildkit
# Sat, 26 Dec 2026 22:48:05 GMT
RUN set -eux;         a2enmod headers rewrite remoteip;     {         echo RemoteIPHeader X-Real-IP;         echo RemoteIPTrustedProxy 10.0.0.0/8;         echo RemoteIPTrustedProxy 172.16.0.0/12;         echo RemoteIPTrustedProxy 192.168.0.0/16;     } > ${APACHE_CONFDIR}/conf-available/remoteip.conf;     a2enconf remoteip # buildkit
# Sat, 26 Dec 2026 22:48:05 GMT
ENV APACHE_BODY_LIMIT=1073741824
# Sat, 26 Dec 2026 22:48:05 GMT
RUN set -eux;         {         echo 'LimitRequestBody ${APACHE_BODY_LIMIT}';     } > ${APACHE_CONFDIR}/conf-available/apache-limits.conf;     a2enconf apache-limits # buildkit
# Sat, 26 Dec 2026 22:48:05 GMT
RUN set -eux;         APACHE_DOCUMENT_ROOT=/var/www/html/public;     sed -ri -e "s!/var/www/html!${APACHE_DOCUMENT_ROOT}!g" ${APACHE_CONFDIR}/sites-available/*.conf;     sed -ri -e "s!/var/www/!${APACHE_DOCUMENT_ROOT}!g" ${APACHE_CONFDIR}/apache2.conf ${APACHE_CONFDIR}/conf-available/*.conf # buildkit
# Sat, 26 Dec 2026 22:48:05 GMT
COPY entrypoint.sh queue.sh cron.sh /usr/local/bin/ # buildkit
# Sat, 26 Dec 2026 22:48:05 GMT
COPY --chown=www-data:www-data env.production .env # buildkit
# Sat, 26 Dec 2026 22:48:05 GMT
WORKDIR /var/www/html
# Sat, 26 Dec 2026 22:48:05 GMT
ENV MONICA_VERSION=v6.0.0-preview.3
# Sat, 26 Dec 2026 22:48:05 GMT
LABEL org.opencontainers.image.revision=30ba3fba668a0ffcf184dbbdc113ad9a4f997f23 org.opencontainers.image.version=v6.0.0-preview.3
# Sat, 26 Dec 2026 22:48:42 GMT
RUN set -eux;         fetchDeps="         gnupg         dirmngr     ";     apt-get update;     apt-get install -y --no-install-recommends $fetchDeps;         for ext in tar.bz2 tar.bz2.asc; do         curl -fsSL -o monica-${MONICA_VERSION}.$ext "https://github.com/monicahq/monica/releases/download/${MONICA_VERSION}/monica-${MONICA_VERSION}.$ext";     done;         GPGKEY='BDAB0D0D36A00466A2964E85DE15667131EA6018';     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$GPGKEY";     gpg --batch --verify monica-${MONICA_VERSION}.tar.bz2.asc monica-${MONICA_VERSION}.tar.bz2;         tar -xf monica-${MONICA_VERSION}.tar.bz2 -C /var/www/html --strip-components=1 --no-same-owner;     chown --recursive www-data:www-data storage bootstrap/cache;     ln -s $(pwd)/storage/app/public public/storage;         gpgconf --kill all;     rm -rf "$GNUPGHOME" monica-${MONICA_VERSION}.tar.bz2 monica-${MONICA_VERSION}.tar.bz2.asc;         apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false $fetchDeps;     apt-get distclean # buildkit
# Sat, 26 Dec 2026 22:48:42 GMT
USER www-data
# Sat, 26 Dec 2026 22:48:42 GMT
ENTRYPOINT ["entrypoint.sh"]
# Sat, 26 Dec 2026 22:48:42 GMT
CMD ["apache2-foreground"]
```

-	Layers:
	-	`sha256:67ddc0e63a62f9370b2107407107cd4b1bc90be9db4d27a74cd0283f1beac1d2`  
		Last Modified: Sat, 19 Dec 2026 01:15:40 GMT  
		Size: 26.3 MB (26348740 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cc2fc31e26c2069ab4181650819b14be83a5a6de2b41c2fab1371b3ef12b8903`  
		Last Modified: Sat, 19 Dec 2026 02:35:18 GMT  
		Size: 226.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f57c0e24965b42c46a4ac0571a3f3f7e3f7bcfa5243b076f5faf306be892a4ae`  
		Last Modified: Sat, 19 Dec 2026 02:35:20 GMT  
		Size: 86.2 MB (86218796 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ba1068c48914c9ded5789c4d672836cc6a6e947bfbeb6c1e0b5df9e331191cdf`  
		Last Modified: Sat, 19 Dec 2026 02:35:18 GMT  
		Size: 223.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:77fc238f5f08bb8b6a4a222106437e37892c67cef384e498d614849b5caeacac`  
		Last Modified: Sat, 19 Dec 2026 02:35:19 GMT  
		Size: 3.8 MB (3782553 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aa2ccae61f3ba4f9cff56ab15b3a8c6549317e7b00737ea2b44490749e879209`  
		Last Modified: Sat, 19 Dec 2026 02:35:20 GMT  
		Size: 427.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98ba8a67c7a16e87239ad2903c15a36e0fa3dcfbe71375afb3fc8c30555220d9`  
		Last Modified: Sat, 19 Dec 2026 02:35:20 GMT  
		Size: 486.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c8bf7eab3528dfcb916be4de5d38b85b6aa97cff5da307eb6237f884bf22454c`  
		Last Modified: Sat, 19 Dec 2026 02:35:20 GMT  
		Size: 14.8 MB (14844746 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9d56ac6d4be5b5628960c988d8bf12307a49ea97b3d2e004f79f5315967aab0`  
		Last Modified: Sat, 19 Dec 2026 02:35:21 GMT  
		Size: 489.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bd45c23474a671d3b93d07ec90c9961e819002c5e6aadcb2b4c2fb77db500999`  
		Last Modified: Sat, 19 Dec 2026 02:35:21 GMT  
		Size: 12.7 MB (12696403 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8dd45f54198ef924e2187b9d26cf71585cc85b0df3f6735c991f905835b7be97`  
		Last Modified: Sat, 19 Dec 2026 02:35:21 GMT  
		Size: 2.5 KB (2458 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f645718fc23c89764e9e201f48f3cb1d33c1a9e2f23eb109ff649b6a0d95accd`  
		Last Modified: Sat, 19 Dec 2026 02:35:22 GMT  
		Size: 240.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:52d6fc07ac64dc53994fa4b8598b42fe772582065bb597b83fc43b532d90ac07`  
		Last Modified: Sat, 19 Dec 2026 02:35:22 GMT  
		Size: 889.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:19a70073b8b036362dd986389a4adf521192e8e7ffa47816bfcb7f429f6e97de`  
		Last Modified: Sat, 26 Dec 2026 22:48:59 GMT  
		Size: 18.6 MB (18561991 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:632549f4c83563fbe37f73ce58a1e4044dc72d4a817f6fbbe7e67da80feb5398`  
		Last Modified: Sat, 26 Dec 2026 22:48:58 GMT  
		Size: 658.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:846908bc2d82e440c14c491e7df5ad09eb1cd2769d91a2dd984bda461007126a`  
		Last Modified: Sat, 26 Dec 2026 22:48:58 GMT  
		Size: 577.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:efa5c5f72e26740bb7171a9cdfe1ee29cfa77c441218ce3f2d94729d699dfb52`  
		Last Modified: Sat, 26 Dec 2026 22:48:58 GMT  
		Size: 403.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8cc3e702ece383b86f1b142eea152c200d3a7180c88542ce3d07197bf53a90a3`  
		Last Modified: Sat, 26 Dec 2026 22:48:59 GMT  
		Size: 7.6 KB (7634 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6be24a358bb3f2928388f00b70a3c1e8c2b785cbbbf82a7cfc3238308909fb4a`  
		Last Modified: Sat, 26 Dec 2026 22:48:59 GMT  
		Size: 969.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:99cf728c69e8e700da0a438186563f09adedfb6167b991a7eb07d2897bb77997`  
		Last Modified: Sat, 26 Dec 2026 22:48:59 GMT  
		Size: 431.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e8c83513e0221c66246a1131b8e08bead92e314377f8bd8985420b1b9e962429`  
		Last Modified: Sat, 26 Dec 2026 22:49:04 GMT  
		Size: 208.7 MB (208728818 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `monica:6-apache-trixie` - unknown; unknown

```console
$ docker pull monica@sha256:e7d210da4c837d52aec9dc576023163d7fc2011869cd5c7c9f80cf7cd8e6d1a7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **67.0 KB (66976 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:71bf72f2db1aa3f4db528ba40916d01a63f36b004b550c26148c482a4405d87a`

```dockerfile
```

-	Layers:
	-	`sha256:a9e7f84c525fc58e0cc30d22ca86ac10517df7a04de5f650dca090dda22f0771`  
		Last Modified: Sat, 26 Dec 2026 22:48:58 GMT  
		Size: 67.0 KB (66976 bytes)  
		MIME: application/vnd.in-toto+json

### `monica:6-apache-trixie` - linux; arm64 variant v8

```console
$ docker pull monica@sha256:7c69dcf1bbc700fd541da5713adbf7ade110c38dcfec93b012a868b56e297bca
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **402.6 MB (402626469 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:84cab1c51571ffe3b0b80398a1200e3ccaefd3917a9d2c6a8e7582ba3269e5f7`
-	Entrypoint: `["entrypoint.sh"]`
-	Default Command: `["apache2-foreground"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:21:42 GMT
RUN set -eux; 	{ 		echo 'Package: php*'; 		echo 'Pin: release *'; 		echo 'Pin-Priority: -1'; 	} > /etc/apt/preferences.d/no-debian-php # buildkit
# Sat, 19 Dec 2026 02:21:59 GMT
ENV PHPIZE_DEPS=autoconf 		dpkg-dev 		file 		g++ 		gcc 		libc-dev 		make 		pkgconf 		re2c
# Sat, 19 Dec 2026 02:21:59 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		$PHPIZE_DEPS 		ca-certificates 		curl 		xz-utils 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 02:21:59 GMT
ENV PHP_INI_DIR=/usr/local/etc/php
# Sat, 19 Dec 2026 02:21:59 GMT
RUN set -eux; 	mkdir -p "$PHP_INI_DIR/conf.d"; 	[ ! -d /var/www/html ]; 	mkdir -p /var/www/html; 	chown www-data:www-data /var/www/html; 	chmod 1777 /var/www/html # buildkit
# Sat, 19 Dec 2026 02:21:59 GMT
ENV APACHE_CONFDIR=/etc/apache2
# Sat, 19 Dec 2026 02:21:59 GMT
ENV APACHE_ENVVARS=/etc/apache2/envvars
# Sat, 19 Dec 2026 02:22:06 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends apache2; 	apt-get dist-clean; 		sed -ri 's/^export ([^=]+)=(.*)$/: ${\1:=\2}\nexport \1/' "$APACHE_ENVVARS"; 		. "$APACHE_ENVVARS"; 	for dir in 		"$APACHE_LOCK_DIR" 		"$APACHE_RUN_DIR" 		"$APACHE_LOG_DIR" 		"$APACHE_RUN_DIR/socks" 	; do 		rm -rvf "$dir"; 		mkdir -p "$dir"; 		chown "$APACHE_RUN_USER:$APACHE_RUN_GROUP" "$dir"; 		chmod 1777 "$dir"; 	done; 		rm -rvf /var/www/html/*; 		ln -sfT /dev/stderr "$APACHE_LOG_DIR/error.log"; 	ln -sfT /dev/stdout "$APACHE_LOG_DIR/access.log"; 	ln -sfT /dev/stdout "$APACHE_LOG_DIR/other_vhosts_access.log"; 	chown -R --no-dereference "$APACHE_RUN_USER:$APACHE_RUN_GROUP" "$APACHE_LOG_DIR" # buildkit
# Sat, 19 Dec 2026 02:22:07 GMT
RUN a2dismod mpm_event && a2enmod mpm_prefork # buildkit
# Sat, 19 Dec 2026 02:22:07 GMT
RUN { 		echo '<FilesMatch \.php$>'; 		echo '\tSetHandler application/x-httpd-php'; 		echo '</FilesMatch>'; 		echo; 		echo 'DirectoryIndex disabled'; 		echo 'DirectoryIndex index.php index.html'; 		echo; 		echo '<Directory /var/www/>'; 		echo '\tOptions -Indexes'; 		echo '\tAllowOverride All'; 		echo '</Directory>'; 	} | tee "$APACHE_CONFDIR/conf-available/docker-php.conf" 	&& a2enconf docker-php # buildkit
# Sat, 19 Dec 2026 02:22:07 GMT
ENV PHP_CFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Sat, 19 Dec 2026 02:22:07 GMT
ENV PHP_CPPFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Sat, 19 Dec 2026 02:22:07 GMT
ENV PHP_LDFLAGS=-Wl,-O1 -pie
# Sat, 19 Dec 2026 02:22:07 GMT
ENV GPG_KEYS=1198C0117593497A5EC5C199286AF1F9897469DC 49D9AF6BC72A80D6691719C8AA23F5BE9C7097D4 D95C03BC702BE9515344AE3374E44BC9067701A5
# Sat, 19 Dec 2026 02:22:07 GMT
ENV PHP_VERSION=8.5.14
# Sat, 19 Dec 2026 02:22:07 GMT
ENV PHP_URL=https://www.php.net/distributions/php-8.5.14.tar.xz PHP_ASC_URL=https://www.php.net/distributions/php-8.5.14.tar.xz.asc
# Sat, 19 Dec 2026 02:22:07 GMT
ENV PHP_SHA256=1aa2b57cb65747377cb76c54c21780b6fb5b1906af431f8e2812e5ab3435e17e
# Sat, 19 Dec 2026 02:22:15 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends gnupg; 	apt-get dist-clean; 		mkdir -p /usr/src; 	cd /usr/src; 		curl -fsSL -o php.tar.xz "$PHP_URL"; 		if [ -n "$PHP_SHA256" ]; then 		echo "$PHP_SHA256 *php.tar.xz" | sha256sum -c -; 	fi; 		curl -fsSL -o php.tar.xz.asc "$PHP_ASC_URL"; 	export GNUPGHOME="$(mktemp -d)"; 	for key in $GPG_KEYS; do 		gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	done; 	gpg --batch --verify php.tar.xz.asc php.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false # buildkit
# Sat, 19 Dec 2026 02:22:15 GMT
COPY docker-php-source /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:25:35 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		apache2-dev 		libargon2-dev 		libcurl4-openssl-dev 		libonig-dev 		libreadline-dev 		libsodium-dev 		libsqlite3-dev 		libssl-dev 		libxml2-dev 		zlib1g-dev 	; 		export 		CFLAGS="$PHP_CFLAGS" 		CPPFLAGS="$PHP_CPPFLAGS" 		LDFLAGS="$PHP_LDFLAGS" 		PHP_BUILD_PROVIDER='https://github.com/docker-library/php' 		PHP_UNAME='Linux - Docker' 	; 	docker-php-source extract; 	cd /usr/src/php; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	debMultiarch="$(dpkg-architecture --query DEB_BUILD_MULTIARCH)"; 	if [ ! -d /usr/include/curl ]; then 		ln -sT "/usr/include/$debMultiarch/curl" /usr/local/include/curl; 	fi; 	case "$gnuArch" in 		'i686-linux-'*) 			export 				CFLAGS="$CFLAGS -msse2 -mfpmath=sse" 				CPPFLAGS="$CPPFLAGS -msse2 -mfpmath=sse" 			; 			;; 	esac; 	test "$PHP_INI_DIR" != "${PHP_INI_DIR%/php}"; 	./configure 		--build="$gnuArch" 		--sysconfdir="${PHP_INI_DIR%/php}" 		--with-config-file-path="$PHP_INI_DIR" 		--with-config-file-scan-dir="$PHP_INI_DIR/conf.d" 				--enable-option-checking=fatal 				--with-mhash 				--with-pic 				--enable-mbstring 		--enable-mysqlnd 		--with-password-argon2 		--with-sodium=shared 		--with-pdo-sqlite=/usr 		--with-sqlite3=/usr 				--with-curl 		--with-iconv 		--with-openssl 		--with-readline 		--with-zlib 				--disable-phpdbg 				--with-pear 				--with-libdir="lib/$debMultiarch" 				--disable-cgi 				--with-apxs2 	; 	make -j "$(nproc)"; 	find -type f -name '*.a' -delete; 	make install; 	find 		/usr/local 		-type f 		-perm '/0111' 		-exec sh -euxc ' 			strip --strip-all "$@" || : 		' -- '{}' + 	; 	make clean; 		cp -v php.ini-* "$PHP_INI_DIR/"; 		cd /; 	docker-php-source delete; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -rt dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		pecl update-channels; 	rm -rf /tmp/pear ~/.pearrc; 		php --version # buildkit
# Sat, 19 Dec 2026 02:25:35 GMT
COPY docker-php-ext-* docker-php-entrypoint /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:25:35 GMT
RUN docker-php-ext-enable sodium # buildkit
# Sat, 19 Dec 2026 02:25:35 GMT
ENTRYPOINT ["docker-php-entrypoint"]
# Sat, 19 Dec 2026 02:25:35 GMT
STOPSIGNAL SIGWINCH
# Sat, 19 Dec 2026 02:25:35 GMT
COPY apache2-foreground /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:25:35 GMT
WORKDIR /var/www/html
# Sat, 19 Dec 2026 02:25:35 GMT
EXPOSE map[80/tcp:{}]
# Sat, 19 Dec 2026 02:25:35 GMT
CMD ["apache2-foreground"]
# Sat, 26 Dec 2026 22:57:34 GMT
LABEL org.opencontainers.image.authors=Alexis Saettler <alexis@saettler.org> org.opencontainers.image.title=MonicaHQ, the Personal Relationship Manager org.opencontainers.image.description=This is MonicaHQ, your personal memory! MonicaHQ is like a CRM but for the friends, family, and acquaintances around you. org.opencontainers.image.url=https://monicahq.com org.opencontainers.image.source=https://github.com/monicahq/docker org.opencontainers.image.vendor=Monica
# Sat, 26 Dec 2026 22:57:34 GMT
RUN set -eux;         savedAptMark="$(apt-mark showmanual)";         apt-get update;     apt-get install -y --no-install-recommends         libcurl4-openssl-dev         libfreetype6-dev         libgmp-dev         libicu-dev         libjpeg62-turbo-dev         liblz4-dev         libmemcached-dev         libpng-dev         libpq-dev         libssl-dev         libtool         libwebp-dev         libxml2-dev         libzip-dev         unzip     ;         debMultiarch="$(dpkg-architecture --query DEB_BUILD_MULTIARCH)";     if [ ! -e /usr/include/gmp.h ]; then ln -s /usr/include/$debMultiarch/gmp.h /usr/include/gmp.h; fi;    docker-php-ext-configure intl;     docker-php-ext-configure gd --with-jpeg --with-freetype --with-webp;     docker-php-ext-configure gmp;     docker-php-ext-install -j$(nproc)         bcmath         intl         gd         gmp         mysqli         pdo_mysql         pdo_pgsql         soap         zip     ; 	curl -fsSL https://github.com/php/pie/releases/download/1.6.4/pie.phar -o /tmp/pie.phar; 	echo '16e87b4e3870dc3045690afaf0b6833dab4af23b418cebd121aedb96ffe1946d /tmp/pie.phar' | sha256sum --strict --check -;         php /tmp/pie.phar install --no-cache         apcu/apcu:5.2.0         igbinary/igbinary:3.2.17RC1         php-memcached/php-memcached:3.4.0         --enable-memcached-igbinary         phpredis/phpredis:6.3.0         --enable-redis-igbinary --enable-redis-zstd --enable-redis-lz4 --with-liblz4=/usr     ;     rm -f /tmp/pie.phar;     docker-php-ext-enable         apcu         igbinary         memcached         redis     ;         apt-mark auto '.*' > /dev/null;     apt-mark manual $savedAptMark;     ldd "$(php -r 'echo ini_get("extension_dir");')"/*.so 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }'         | sort -u         | xargs -r dpkg-query --search         | cut -d: -f1         | sort -u         | xargs -rt apt-mark manual;         apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false;     apt-get distclean # buildkit
# Sat, 26 Dec 2026 22:57:34 GMT
ENV PHP_OPCACHE_VALIDATE_TIMESTAMPS=0 PHP_OPCACHE_MAX_ACCELERATED_FILES=20000 PHP_OPCACHE_MEMORY_CONSUMPTION=192 PHP_OPCACHE_MAX_WASTED_PERCENTAGE=10
# Sat, 26 Dec 2026 22:57:34 GMT
ENV PHP_MEMORY_LIMIT=512M PHP_UPLOAD_LIMIT=512M
# Sat, 26 Dec 2026 22:57:34 GMT
RUN set -eux;         {         echo '[opcache]';         echo 'opcache.enable=1';         echo 'opcache.revalidate_freq=0';         echo 'opcache.validate_timestamps=${PHP_OPCACHE_VALIDATE_TIMESTAMPS}';         echo 'opcache.max_accelerated_files=${PHP_OPCACHE_MAX_ACCELERATED_FILES}';         echo 'opcache.memory_consumption=${PHP_OPCACHE_MEMORY_CONSUMPTION}';         echo 'opcache.max_wasted_percentage=${PHP_OPCACHE_MAX_WASTED_PERCENTAGE}';         echo 'opcache.interned_strings_buffer=16';         echo 'opcache.fast_shutdown=1';     } > ${PHP_INI_DIR}/conf.d/opcache-recommended.ini;         echo 'apc.enable_cli=1' >> ${PHP_INI_DIR}/conf.d/docker-php-ext-apcu.ini;         {         echo 'apc.serializer=igbinary';         echo 'session.serialize_handler=igbinary';         echo 'session.upload_progress.enabled=0';     } >> "${PHP_INI_DIR}/conf.d/docker-php-ext-igbinary.ini";         {         echo 'memory_limit=${PHP_MEMORY_LIMIT}';         echo 'upload_max_filesize=${PHP_UPLOAD_LIMIT}';         echo 'post_max_size=${PHP_UPLOAD_LIMIT}';     } > ${PHP_INI_DIR}/conf.d/limits.ini; # buildkit
# Sat, 26 Dec 2026 22:57:35 GMT
RUN set -eux;         a2enmod headers rewrite remoteip;     {         echo RemoteIPHeader X-Real-IP;         echo RemoteIPTrustedProxy 10.0.0.0/8;         echo RemoteIPTrustedProxy 172.16.0.0/12;         echo RemoteIPTrustedProxy 192.168.0.0/16;     } > ${APACHE_CONFDIR}/conf-available/remoteip.conf;     a2enconf remoteip # buildkit
# Sat, 26 Dec 2026 22:57:35 GMT
ENV APACHE_BODY_LIMIT=1073741824
# Sat, 26 Dec 2026 22:57:35 GMT
RUN set -eux;         {         echo 'LimitRequestBody ${APACHE_BODY_LIMIT}';     } > ${APACHE_CONFDIR}/conf-available/apache-limits.conf;     a2enconf apache-limits # buildkit
# Sat, 26 Dec 2026 22:57:35 GMT
RUN set -eux;         APACHE_DOCUMENT_ROOT=/var/www/html/public;     sed -ri -e "s!/var/www/html!${APACHE_DOCUMENT_ROOT}!g" ${APACHE_CONFDIR}/sites-available/*.conf;     sed -ri -e "s!/var/www/!${APACHE_DOCUMENT_ROOT}!g" ${APACHE_CONFDIR}/apache2.conf ${APACHE_CONFDIR}/conf-available/*.conf # buildkit
# Sat, 26 Dec 2026 22:57:35 GMT
COPY entrypoint.sh queue.sh cron.sh /usr/local/bin/ # buildkit
# Sat, 26 Dec 2026 22:57:35 GMT
COPY --chown=www-data:www-data env.production .env # buildkit
# Sat, 26 Dec 2026 22:57:35 GMT
WORKDIR /var/www/html
# Sat, 26 Dec 2026 22:57:35 GMT
ENV MONICA_VERSION=v6.0.0-preview.3
# Sat, 26 Dec 2026 22:57:35 GMT
LABEL org.opencontainers.image.revision=30ba3fba668a0ffcf184dbbdc113ad9a4f997f23 org.opencontainers.image.version=v6.0.0-preview.3
# Sat, 26 Dec 2026 22:58:02 GMT
RUN set -eux;         fetchDeps="         gnupg         dirmngr     ";     apt-get update;     apt-get install -y --no-install-recommends $fetchDeps;         for ext in tar.bz2 tar.bz2.asc; do         curl -fsSL -o monica-${MONICA_VERSION}.$ext "https://github.com/monicahq/monica/releases/download/${MONICA_VERSION}/monica-${MONICA_VERSION}.$ext";     done;         GPGKEY='BDAB0D0D36A00466A2964E85DE15667131EA6018';     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$GPGKEY";     gpg --batch --verify monica-${MONICA_VERSION}.tar.bz2.asc monica-${MONICA_VERSION}.tar.bz2;         tar -xf monica-${MONICA_VERSION}.tar.bz2 -C /var/www/html --strip-components=1 --no-same-owner;     chown --recursive www-data:www-data storage bootstrap/cache;     ln -s $(pwd)/storage/app/public public/storage;         gpgconf --kill all;     rm -rf "$GNUPGHOME" monica-${MONICA_VERSION}.tar.bz2 monica-${MONICA_VERSION}.tar.bz2.asc;         apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false $fetchDeps;     apt-get distclean # buildkit
# Sat, 26 Dec 2026 22:58:02 GMT
USER www-data
# Sat, 26 Dec 2026 22:58:02 GMT
ENTRYPOINT ["entrypoint.sh"]
# Sat, 26 Dec 2026 22:58:02 GMT
CMD ["apache2-foreground"]
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:10833f07aabf1d05464e9c8cca21faf982c88a5d6b259901c4e614c6b94dc231`  
		Last Modified: Sat, 19 Dec 2026 02:25:58 GMT  
		Size: 225.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7766973cc672939dbcef6abeb9c2cb6bde52a9c3bf1116f0aae792fd277bd50f`  
		Last Modified: Sat, 19 Dec 2026 02:26:02 GMT  
		Size: 110.1 MB (110139271 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:34917f89ebcd0744668b510431b00876f3b5b39e854ff5e61546bfe388f2bb06`  
		Last Modified: Sat, 19 Dec 2026 02:25:58 GMT  
		Size: 223.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6914ef2580c7539aa4939f31536f970f328c2b23dc0724ccb7cbd208f3161ddc`  
		Last Modified: Sat, 19 Dec 2026 02:25:59 GMT  
		Size: 4.3 MB (4338982 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e504545ca2e1440ee8a24455f42ec461ac199fe7ed6bfcaf2ab139d686fc92a5`  
		Last Modified: Sat, 19 Dec 2026 02:26:00 GMT  
		Size: 432.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:789c1219df7ed82d4c3a755bf681a6ef077428fced24003151a3822e2c6be42f`  
		Last Modified: Sat, 19 Dec 2026 02:26:00 GMT  
		Size: 489.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:71d81be54d535c2fa08724a3fcc98dfe2db05caeeb00f29edd28d8f5a9688ce4`  
		Last Modified: Sat, 19 Dec 2026 02:26:01 GMT  
		Size: 14.8 MB (14847081 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1ead25051e227e2cf6ae2da25cf905e60020ea39737512c58bf617da8b918dae`  
		Last Modified: Sat, 19 Dec 2026 02:26:01 GMT  
		Size: 487.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1b10d725f6c7caaa58cbe43c73ec0b694ba1455571c6868d0c6747ffa831bed3`  
		Last Modified: Sat, 19 Dec 2026 02:26:01 GMT  
		Size: 14.8 MB (14840357 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:69434146b3f6ff667ebf8e06e627f202114ff55df958752488ce81837240b0fe`  
		Last Modified: Sat, 19 Dec 2026 02:26:02 GMT  
		Size: 2.5 KB (2459 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:71a7bdcf34febb27342fe1788e5b154afa92b4d2a2532b1da9823e0d8796b04a`  
		Last Modified: Sat, 19 Dec 2026 02:26:02 GMT  
		Size: 246.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0c3f1882dafe6a7c4acc4bf2e8b21dba1467e79ec8b3ccb2b29c29bd2cae03a8`  
		Last Modified: Sat, 19 Dec 2026 02:26:03 GMT  
		Size: 890.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eb4cb720512a1485744d1b55424dcc49fe815129d8612af78fae037f27fa1545`  
		Last Modified: Sat, 26 Dec 2026 22:58:19 GMT  
		Size: 19.4 MB (19428862 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:808258bf8ff4002c26fac79ca2b6e330ddd6aa0e2b01f40b925ec17675e7f674`  
		Last Modified: Sat, 26 Dec 2026 22:58:19 GMT  
		Size: 660.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ca34887e9da9c035820fdbd1819b2ef643edc15f52d1bbccd15634141b63c87d`  
		Last Modified: Sat, 26 Dec 2026 22:58:19 GMT  
		Size: 574.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8ae0f691bb9120f28316ab040c04a35672f077fd74b9417790b7bbd27fb576d1`  
		Last Modified: Sat, 26 Dec 2026 22:58:19 GMT  
		Size: 400.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:23ca5ce431fee42a6bda046b29aa5771e9050d0068e6e166647e3f9540503cbc`  
		Last Modified: Sat, 26 Dec 2026 22:58:20 GMT  
		Size: 7.6 KB (7637 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5694d14dddf735d779c25d33511fc3af936bba4f52ffb364a0b94474e69c96c1`  
		Last Modified: Sat, 26 Dec 2026 22:58:20 GMT  
		Size: 971.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:029f9741b84e6da0215611f910c2caa76d42c90bc43c3671c6517430e284b7cd`  
		Last Modified: Sat, 26 Dec 2026 22:58:20 GMT  
		Size: 429.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:db60a9b58ae98bac33d6d7c2727aea21a0c56544102d75343129354c7bde8f69`  
		Last Modified: Sat, 26 Dec 2026 22:58:25 GMT  
		Size: 208.7 MB (208731439 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `monica:6-apache-trixie` - unknown; unknown

```console
$ docker pull monica@sha256:c28db35487454580ce2f8c2e3b118b0dc028575b70136ca8076ca62310d60987
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **67.0 KB (67036 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7145db8bf2ec02492676cd5b07e1051500ffa505e0e8e906bb6c61db113f2191`

```dockerfile
```

-	Layers:
	-	`sha256:cd283964d0a77abe104f9d202cd74784c7b894422491420518247d7ca605519c`  
		Last Modified: Sat, 26 Dec 2026 22:58:18 GMT  
		Size: 67.0 KB (67036 bytes)  
		MIME: application/vnd.in-toto+json

### `monica:6-apache-trixie` - linux; 386

```console
$ docker pull monica@sha256:d7406fe4bceabf279ba2b7cbe2d6785b33c12da05fe35c25a2730e1173011184
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **411.1 MB (411138842 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:38cdf6c11d100073bbc9709524dbd6dc93d1da9b41c7fec2194c59c7faa83121`
-	Entrypoint: `["entrypoint.sh"]`
-	Default Command: `["apache2-foreground"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:15:56 GMT
RUN set -eux; 	{ 		echo 'Package: php*'; 		echo 'Pin: release *'; 		echo 'Pin-Priority: -1'; 	} > /etc/apt/preferences.d/no-debian-php # buildkit
# Sat, 19 Dec 2026 02:16:15 GMT
ENV PHPIZE_DEPS=autoconf 		dpkg-dev 		file 		g++ 		gcc 		libc-dev 		make 		pkgconf 		re2c
# Sat, 19 Dec 2026 02:16:15 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		$PHPIZE_DEPS 		ca-certificates 		curl 		xz-utils 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 02:16:15 GMT
ENV PHP_INI_DIR=/usr/local/etc/php
# Sat, 19 Dec 2026 02:16:15 GMT
RUN set -eux; 	mkdir -p "$PHP_INI_DIR/conf.d"; 	[ ! -d /var/www/html ]; 	mkdir -p /var/www/html; 	chown www-data:www-data /var/www/html; 	chmod 1777 /var/www/html # buildkit
# Sat, 19 Dec 2026 02:16:15 GMT
ENV APACHE_CONFDIR=/etc/apache2
# Sat, 19 Dec 2026 02:16:15 GMT
ENV APACHE_ENVVARS=/etc/apache2/envvars
# Sat, 19 Dec 2026 02:20:03 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends apache2; 	apt-get dist-clean; 		sed -ri 's/^export ([^=]+)=(.*)$/: ${\1:=\2}\nexport \1/' "$APACHE_ENVVARS"; 		. "$APACHE_ENVVARS"; 	for dir in 		"$APACHE_LOCK_DIR" 		"$APACHE_RUN_DIR" 		"$APACHE_LOG_DIR" 		"$APACHE_RUN_DIR/socks" 	; do 		rm -rvf "$dir"; 		mkdir -p "$dir"; 		chown "$APACHE_RUN_USER:$APACHE_RUN_GROUP" "$dir"; 		chmod 1777 "$dir"; 	done; 		rm -rvf /var/www/html/*; 		ln -sfT /dev/stderr "$APACHE_LOG_DIR/error.log"; 	ln -sfT /dev/stdout "$APACHE_LOG_DIR/access.log"; 	ln -sfT /dev/stdout "$APACHE_LOG_DIR/other_vhosts_access.log"; 	chown -R --no-dereference "$APACHE_RUN_USER:$APACHE_RUN_GROUP" "$APACHE_LOG_DIR" # buildkit
# Sat, 19 Dec 2026 02:20:03 GMT
RUN a2dismod mpm_event && a2enmod mpm_prefork # buildkit
# Sat, 19 Dec 2026 02:20:03 GMT
RUN { 		echo '<FilesMatch \.php$>'; 		echo '\tSetHandler application/x-httpd-php'; 		echo '</FilesMatch>'; 		echo; 		echo 'DirectoryIndex disabled'; 		echo 'DirectoryIndex index.php index.html'; 		echo; 		echo '<Directory /var/www/>'; 		echo '\tOptions -Indexes'; 		echo '\tAllowOverride All'; 		echo '</Directory>'; 	} | tee "$APACHE_CONFDIR/conf-available/docker-php.conf" 	&& a2enconf docker-php # buildkit
# Sat, 19 Dec 2026 02:20:03 GMT
ENV PHP_CFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Sat, 19 Dec 2026 02:20:03 GMT
ENV PHP_CPPFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Sat, 19 Dec 2026 02:20:03 GMT
ENV PHP_LDFLAGS=-Wl,-O1 -pie
# Sat, 19 Dec 2026 02:20:03 GMT
ENV GPG_KEYS=1198C0117593497A5EC5C199286AF1F9897469DC 49D9AF6BC72A80D6691719C8AA23F5BE9C7097D4 D95C03BC702BE9515344AE3374E44BC9067701A5
# Sat, 19 Dec 2026 02:20:03 GMT
ENV PHP_VERSION=8.5.14
# Sat, 19 Dec 2026 02:20:03 GMT
ENV PHP_URL=https://www.php.net/distributions/php-8.5.14.tar.xz PHP_ASC_URL=https://www.php.net/distributions/php-8.5.14.tar.xz.asc
# Sat, 19 Dec 2026 02:20:03 GMT
ENV PHP_SHA256=1aa2b57cb65747377cb76c54c21780b6fb5b1906af431f8e2812e5ab3435e17e
# Sat, 19 Dec 2026 02:20:12 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends gnupg; 	apt-get dist-clean; 		mkdir -p /usr/src; 	cd /usr/src; 		curl -fsSL -o php.tar.xz "$PHP_URL"; 		if [ -n "$PHP_SHA256" ]; then 		echo "$PHP_SHA256 *php.tar.xz" | sha256sum -c -; 	fi; 		curl -fsSL -o php.tar.xz.asc "$PHP_ASC_URL"; 	export GNUPGHOME="$(mktemp -d)"; 	for key in $GPG_KEYS; do 		gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	done; 	gpg --batch --verify php.tar.xz.asc php.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false # buildkit
# Sat, 19 Dec 2026 02:20:12 GMT
COPY docker-php-source /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:23:22 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		apache2-dev 		libargon2-dev 		libcurl4-openssl-dev 		libonig-dev 		libreadline-dev 		libsodium-dev 		libsqlite3-dev 		libssl-dev 		libxml2-dev 		zlib1g-dev 	; 		export 		CFLAGS="$PHP_CFLAGS" 		CPPFLAGS="$PHP_CPPFLAGS" 		LDFLAGS="$PHP_LDFLAGS" 		PHP_BUILD_PROVIDER='https://github.com/docker-library/php' 		PHP_UNAME='Linux - Docker' 	; 	docker-php-source extract; 	cd /usr/src/php; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	debMultiarch="$(dpkg-architecture --query DEB_BUILD_MULTIARCH)"; 	if [ ! -d /usr/include/curl ]; then 		ln -sT "/usr/include/$debMultiarch/curl" /usr/local/include/curl; 	fi; 	case "$gnuArch" in 		'i686-linux-'*) 			export 				CFLAGS="$CFLAGS -msse2 -mfpmath=sse" 				CPPFLAGS="$CPPFLAGS -msse2 -mfpmath=sse" 			; 			;; 	esac; 	test "$PHP_INI_DIR" != "${PHP_INI_DIR%/php}"; 	./configure 		--build="$gnuArch" 		--sysconfdir="${PHP_INI_DIR%/php}" 		--with-config-file-path="$PHP_INI_DIR" 		--with-config-file-scan-dir="$PHP_INI_DIR/conf.d" 				--enable-option-checking=fatal 				--with-mhash 				--with-pic 				--enable-mbstring 		--enable-mysqlnd 		--with-password-argon2 		--with-sodium=shared 		--with-pdo-sqlite=/usr 		--with-sqlite3=/usr 				--with-curl 		--with-iconv 		--with-openssl 		--with-readline 		--with-zlib 				--disable-phpdbg 				--with-pear 				--with-libdir="lib/$debMultiarch" 				--disable-cgi 				--with-apxs2 	; 	make -j "$(nproc)"; 	find -type f -name '*.a' -delete; 	make install; 	find 		/usr/local 		-type f 		-perm '/0111' 		-exec sh -euxc ' 			strip --strip-all "$@" || : 		' -- '{}' + 	; 	make clean; 		cp -v php.ini-* "$PHP_INI_DIR/"; 		cd /; 	docker-php-source delete; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -rt dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		pecl update-channels; 	rm -rf /tmp/pear ~/.pearrc; 		php --version # buildkit
# Sat, 19 Dec 2026 02:23:22 GMT
COPY docker-php-ext-* docker-php-entrypoint /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:23:22 GMT
RUN docker-php-ext-enable sodium # buildkit
# Sat, 19 Dec 2026 02:23:22 GMT
ENTRYPOINT ["docker-php-entrypoint"]
# Sat, 19 Dec 2026 02:23:22 GMT
STOPSIGNAL SIGWINCH
# Sat, 19 Dec 2026 02:23:22 GMT
COPY apache2-foreground /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:23:22 GMT
WORKDIR /var/www/html
# Sat, 19 Dec 2026 02:23:22 GMT
EXPOSE map[80/tcp:{}]
# Sat, 19 Dec 2026 02:23:22 GMT
CMD ["apache2-foreground"]
# Sat, 26 Dec 2026 22:47:21 GMT
LABEL org.opencontainers.image.authors=Alexis Saettler <alexis@saettler.org> org.opencontainers.image.title=MonicaHQ, the Personal Relationship Manager org.opencontainers.image.description=This is MonicaHQ, your personal memory! MonicaHQ is like a CRM but for the friends, family, and acquaintances around you. org.opencontainers.image.url=https://monicahq.com org.opencontainers.image.source=https://github.com/monicahq/docker org.opencontainers.image.vendor=Monica
# Sat, 26 Dec 2026 22:47:21 GMT
RUN set -eux;         savedAptMark="$(apt-mark showmanual)";         apt-get update;     apt-get install -y --no-install-recommends         libcurl4-openssl-dev         libfreetype6-dev         libgmp-dev         libicu-dev         libjpeg62-turbo-dev         liblz4-dev         libmemcached-dev         libpng-dev         libpq-dev         libssl-dev         libtool         libwebp-dev         libxml2-dev         libzip-dev         unzip     ;         debMultiarch="$(dpkg-architecture --query DEB_BUILD_MULTIARCH)";     if [ ! -e /usr/include/gmp.h ]; then ln -s /usr/include/$debMultiarch/gmp.h /usr/include/gmp.h; fi;    docker-php-ext-configure intl;     docker-php-ext-configure gd --with-jpeg --with-freetype --with-webp;     docker-php-ext-configure gmp;     docker-php-ext-install -j$(nproc)         bcmath         intl         gd         gmp         mysqli         pdo_mysql         pdo_pgsql         soap         zip     ; 	curl -fsSL https://github.com/php/pie/releases/download/1.6.4/pie.phar -o /tmp/pie.phar; 	echo '16e87b4e3870dc3045690afaf0b6833dab4af23b418cebd121aedb96ffe1946d /tmp/pie.phar' | sha256sum --strict --check -;         php /tmp/pie.phar install --no-cache         apcu/apcu:5.2.0         igbinary/igbinary:3.2.17RC1         php-memcached/php-memcached:3.4.0         --enable-memcached-igbinary         phpredis/phpredis:6.3.0         --enable-redis-igbinary --enable-redis-zstd --enable-redis-lz4 --with-liblz4=/usr     ;     rm -f /tmp/pie.phar;     docker-php-ext-enable         apcu         igbinary         memcached         redis     ;         apt-mark auto '.*' > /dev/null;     apt-mark manual $savedAptMark;     ldd "$(php -r 'echo ini_get("extension_dir");')"/*.so 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }'         | sort -u         | xargs -r dpkg-query --search         | cut -d: -f1         | sort -u         | xargs -rt apt-mark manual;         apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false;     apt-get distclean # buildkit
# Sat, 26 Dec 2026 22:47:21 GMT
ENV PHP_OPCACHE_VALIDATE_TIMESTAMPS=0 PHP_OPCACHE_MAX_ACCELERATED_FILES=20000 PHP_OPCACHE_MEMORY_CONSUMPTION=192 PHP_OPCACHE_MAX_WASTED_PERCENTAGE=10
# Sat, 26 Dec 2026 22:47:21 GMT
ENV PHP_MEMORY_LIMIT=512M PHP_UPLOAD_LIMIT=512M
# Sat, 26 Dec 2026 22:47:21 GMT
RUN set -eux;         {         echo '[opcache]';         echo 'opcache.enable=1';         echo 'opcache.revalidate_freq=0';         echo 'opcache.validate_timestamps=${PHP_OPCACHE_VALIDATE_TIMESTAMPS}';         echo 'opcache.max_accelerated_files=${PHP_OPCACHE_MAX_ACCELERATED_FILES}';         echo 'opcache.memory_consumption=${PHP_OPCACHE_MEMORY_CONSUMPTION}';         echo 'opcache.max_wasted_percentage=${PHP_OPCACHE_MAX_WASTED_PERCENTAGE}';         echo 'opcache.interned_strings_buffer=16';         echo 'opcache.fast_shutdown=1';     } > ${PHP_INI_DIR}/conf.d/opcache-recommended.ini;         echo 'apc.enable_cli=1' >> ${PHP_INI_DIR}/conf.d/docker-php-ext-apcu.ini;         {         echo 'apc.serializer=igbinary';         echo 'session.serialize_handler=igbinary';         echo 'session.upload_progress.enabled=0';     } >> "${PHP_INI_DIR}/conf.d/docker-php-ext-igbinary.ini";         {         echo 'memory_limit=${PHP_MEMORY_LIMIT}';         echo 'upload_max_filesize=${PHP_UPLOAD_LIMIT}';         echo 'post_max_size=${PHP_UPLOAD_LIMIT}';     } > ${PHP_INI_DIR}/conf.d/limits.ini; # buildkit
# Sat, 26 Dec 2026 22:47:21 GMT
RUN set -eux;         a2enmod headers rewrite remoteip;     {         echo RemoteIPHeader X-Real-IP;         echo RemoteIPTrustedProxy 10.0.0.0/8;         echo RemoteIPTrustedProxy 172.16.0.0/12;         echo RemoteIPTrustedProxy 192.168.0.0/16;     } > ${APACHE_CONFDIR}/conf-available/remoteip.conf;     a2enconf remoteip # buildkit
# Sat, 26 Dec 2026 22:47:21 GMT
ENV APACHE_BODY_LIMIT=1073741824
# Sat, 26 Dec 2026 22:47:21 GMT
RUN set -eux;         {         echo 'LimitRequestBody ${APACHE_BODY_LIMIT}';     } > ${APACHE_CONFDIR}/conf-available/apache-limits.conf;     a2enconf apache-limits # buildkit
# Sat, 26 Dec 2026 22:47:21 GMT
RUN set -eux;         APACHE_DOCUMENT_ROOT=/var/www/html/public;     sed -ri -e "s!/var/www/html!${APACHE_DOCUMENT_ROOT}!g" ${APACHE_CONFDIR}/sites-available/*.conf;     sed -ri -e "s!/var/www/!${APACHE_DOCUMENT_ROOT}!g" ${APACHE_CONFDIR}/apache2.conf ${APACHE_CONFDIR}/conf-available/*.conf # buildkit
# Sat, 26 Dec 2026 22:47:21 GMT
COPY entrypoint.sh queue.sh cron.sh /usr/local/bin/ # buildkit
# Sat, 26 Dec 2026 22:47:21 GMT
COPY --chown=www-data:www-data env.production .env # buildkit
# Sat, 26 Dec 2026 22:47:22 GMT
WORKDIR /var/www/html
# Sat, 26 Dec 2026 22:47:22 GMT
ENV MONICA_VERSION=v6.0.0-preview.3
# Sat, 26 Dec 2026 22:47:22 GMT
LABEL org.opencontainers.image.revision=30ba3fba668a0ffcf184dbbdc113ad9a4f997f23 org.opencontainers.image.version=v6.0.0-preview.3
# Sat, 26 Dec 2026 22:47:55 GMT
RUN set -eux;         fetchDeps="         gnupg         dirmngr     ";     apt-get update;     apt-get install -y --no-install-recommends $fetchDeps;         for ext in tar.bz2 tar.bz2.asc; do         curl -fsSL -o monica-${MONICA_VERSION}.$ext "https://github.com/monicahq/monica/releases/download/${MONICA_VERSION}/monica-${MONICA_VERSION}.$ext";     done;         GPGKEY='BDAB0D0D36A00466A2964E85DE15667131EA6018';     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$GPGKEY";     gpg --batch --verify monica-${MONICA_VERSION}.tar.bz2.asc monica-${MONICA_VERSION}.tar.bz2;         tar -xf monica-${MONICA_VERSION}.tar.bz2 -C /var/www/html --strip-components=1 --no-same-owner;     chown --recursive www-data:www-data storage bootstrap/cache;     ln -s $(pwd)/storage/app/public public/storage;         gpgconf --kill all;     rm -rf "$GNUPGHOME" monica-${MONICA_VERSION}.tar.bz2 monica-${MONICA_VERSION}.tar.bz2.asc;         apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false $fetchDeps;     apt-get distclean # buildkit
# Sat, 26 Dec 2026 22:47:55 GMT
USER www-data
# Sat, 26 Dec 2026 22:47:55 GMT
ENTRYPOINT ["entrypoint.sh"]
# Sat, 26 Dec 2026 22:47:55 GMT
CMD ["apache2-foreground"]
```

-	Layers:
	-	`sha256:fa3b425bceec8c30f26c22d8a5db7c56ee56338a3482a586601cac5c53df26c6`  
		Last Modified: Sat, 19 Dec 2026 01:16:48 GMT  
		Size: 31.4 MB (31445065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4bf0141bea8a9d7b5c76dc5c030b05bd5765f14303dac9c2d65212588ebefb87`  
		Last Modified: Sat, 19 Dec 2026 02:19:46 GMT  
		Size: 225.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ca2e5911f66938927f6c26706a45fa0be84970c97f42b172a3f2b53757b0edb9`  
		Last Modified: Sat, 19 Dec 2026 02:19:50 GMT  
		Size: 116.1 MB (116098580 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d18a972f7f7a193d3955bb1ca0ffb7943223c260d3fc535c5770f9e28f526f36`  
		Last Modified: Sat, 19 Dec 2026 02:19:46 GMT  
		Size: 226.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:47f443e19801a8bb5a7d1d9f388d38f4b70c6c7d372d5d0e30e90d05ca722506`  
		Last Modified: Sat, 19 Dec 2026 02:23:35 GMT  
		Size: 4.5 MB (4498593 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ba4c237d353000d9de42e68c5c0d4b2d65eebc5445bd3745c5efd10f57ec30fc`  
		Last Modified: Sat, 19 Dec 2026 02:23:34 GMT  
		Size: 430.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f5118df20b2dc63ee40c3a1f5af87d7d5e111f642e0c540b3f52ca155e1a9ee2`  
		Last Modified: Sat, 19 Dec 2026 02:23:34 GMT  
		Size: 483.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:76f4b204f1e3a4079d270b963d9ad10225d060935e38b06429ebedb4a7678bcb`  
		Last Modified: Sat, 19 Dec 2026 02:23:35 GMT  
		Size: 14.8 MB (14846480 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9e11c5790e2b9e2280b6395d26206d661dc4ad14433f309e12a3124f14cc3e9a`  
		Last Modified: Sat, 19 Dec 2026 02:23:35 GMT  
		Size: 487.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:44e7ac0f411ca419a6f0800b03aeb5e8c3206dc5a493f7ea4e32b4488c6b3a3e`  
		Last Modified: Sat, 19 Dec 2026 02:23:36 GMT  
		Size: 15.7 MB (15718099 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cbe1ce4331db532c185c712074dd4c1aa70d73d444837a3c9df290a5269aa9b2`  
		Last Modified: Sat, 19 Dec 2026 02:23:36 GMT  
		Size: 2.5 KB (2460 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5d0f0e1db45e91d1104ffac523686134e15c53fa8986baccee0b633dff6ecae1`  
		Last Modified: Sat, 19 Dec 2026 02:23:36 GMT  
		Size: 247.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a345398000afe1810f35b9376d6876c86c2d7550b94ea4d388abe1300c0ad7f6`  
		Last Modified: Sat, 19 Dec 2026 02:23:37 GMT  
		Size: 891.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8954732817b8824342df63f6b3808a5561dcc76c73d538f3b21e73a097bde957`  
		Last Modified: Sat, 26 Dec 2026 22:48:10 GMT  
		Size: 19.8 MB (19786052 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9eb826eaaa53a9b944cc56b871aa3278fa78484c7af9b97738a24b5402b4181f`  
		Last Modified: Sat, 26 Dec 2026 22:48:09 GMT  
		Size: 659.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c9eccdefd71641c14e5d83013fe937feae4724f74b597a635e387cb4d420d619`  
		Last Modified: Sat, 26 Dec 2026 22:48:09 GMT  
		Size: 578.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e6f4c9683b2dd125cf1ebfa5a36792d40b23b76ea9f015aff28ed8fba5ef5155`  
		Last Modified: Sat, 26 Dec 2026 22:48:09 GMT  
		Size: 406.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b82d6138ed35db6fb578d0faf04a8b2780e384e79464daf47baae57a0669ab0f`  
		Last Modified: Sat, 26 Dec 2026 22:48:10 GMT  
		Size: 7.6 KB (7635 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:43789ac567a7ef1b5b4f984011ed314eb619c21f9492487f1963e14cbc7af67e`  
		Last Modified: Sat, 26 Dec 2026 22:48:10 GMT  
		Size: 971.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:706e52b2266212a7f8dac334086bdba40970f9c0bddd361766e5f84146836e9f`  
		Last Modified: Sat, 26 Dec 2026 22:48:10 GMT  
		Size: 431.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:95656aa0f3a22640f4d3ce3b337b2b90df45c1555547bc25ae1fe9186fa07f51`  
		Last Modified: Sat, 26 Dec 2026 22:48:15 GMT  
		Size: 208.7 MB (208729780 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `monica:6-apache-trixie` - unknown; unknown

```console
$ docker pull monica@sha256:d32dc0e22073fa56d762d87fe546522ca817b5d802c27bbd65cd7b21cfa50bde
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **66.7 KB (66747 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ac9cb58a2555bb89b014fc2d4a234a08d21a81717ab31ba130f75ab9a3095a72`

```dockerfile
```

-	Layers:
	-	`sha256:dbc47832e6f491cb6b880eca0fff394e429cef1c22ac290eae5fff5b04636006`  
		Last Modified: Sat, 26 Dec 2026 22:48:09 GMT  
		Size: 66.7 KB (66747 bytes)  
		MIME: application/vnd.in-toto+json

### `monica:6-apache-trixie` - linux; ppc64le

```console
$ docker pull monica@sha256:ff8ebf1f35ffa4154d883f4c64193bd0edb5bbcc28324e708243361c91b7c83e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **407.3 MB (407341978 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4bf9ca42ce7f6a4ca01dabb75ea061df602ffd94c26dc4780db7f9e77067fc25`
-	Entrypoint: `["entrypoint.sh"]`
-	Default Command: `["apache2-foreground"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:42:51 GMT
RUN set -eux; 	{ 		echo 'Package: php*'; 		echo 'Pin: release *'; 		echo 'Pin-Priority: -1'; 	} > /etc/apt/preferences.d/no-debian-php # buildkit
# Sat, 19 Dec 2026 02:43:34 GMT
ENV PHPIZE_DEPS=autoconf 		dpkg-dev 		file 		g++ 		gcc 		libc-dev 		make 		pkgconf 		re2c
# Sat, 19 Dec 2026 02:43:34 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		$PHPIZE_DEPS 		ca-certificates 		curl 		xz-utils 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 02:43:34 GMT
ENV PHP_INI_DIR=/usr/local/etc/php
# Sat, 19 Dec 2026 02:43:34 GMT
RUN set -eux; 	mkdir -p "$PHP_INI_DIR/conf.d"; 	[ ! -d /var/www/html ]; 	mkdir -p /var/www/html; 	chown www-data:www-data /var/www/html; 	chmod 1777 /var/www/html # buildkit
# Sat, 19 Dec 2026 02:43:34 GMT
ENV APACHE_CONFDIR=/etc/apache2
# Sat, 19 Dec 2026 02:43:34 GMT
ENV APACHE_ENVVARS=/etc/apache2/envvars
# Sat, 19 Dec 2026 02:45:16 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends apache2; 	apt-get dist-clean; 		sed -ri 's/^export ([^=]+)=(.*)$/: ${\1:=\2}\nexport \1/' "$APACHE_ENVVARS"; 		. "$APACHE_ENVVARS"; 	for dir in 		"$APACHE_LOCK_DIR" 		"$APACHE_RUN_DIR" 		"$APACHE_LOG_DIR" 		"$APACHE_RUN_DIR/socks" 	; do 		rm -rvf "$dir"; 		mkdir -p "$dir"; 		chown "$APACHE_RUN_USER:$APACHE_RUN_GROUP" "$dir"; 		chmod 1777 "$dir"; 	done; 		rm -rvf /var/www/html/*; 		ln -sfT /dev/stderr "$APACHE_LOG_DIR/error.log"; 	ln -sfT /dev/stdout "$APACHE_LOG_DIR/access.log"; 	ln -sfT /dev/stdout "$APACHE_LOG_DIR/other_vhosts_access.log"; 	chown -R --no-dereference "$APACHE_RUN_USER:$APACHE_RUN_GROUP" "$APACHE_LOG_DIR" # buildkit
# Sat, 19 Dec 2026 02:45:17 GMT
RUN a2dismod mpm_event && a2enmod mpm_prefork # buildkit
# Sat, 19 Dec 2026 02:45:17 GMT
RUN { 		echo '<FilesMatch \.php$>'; 		echo '\tSetHandler application/x-httpd-php'; 		echo '</FilesMatch>'; 		echo; 		echo 'DirectoryIndex disabled'; 		echo 'DirectoryIndex index.php index.html'; 		echo; 		echo '<Directory /var/www/>'; 		echo '\tOptions -Indexes'; 		echo '\tAllowOverride All'; 		echo '</Directory>'; 	} | tee "$APACHE_CONFDIR/conf-available/docker-php.conf" 	&& a2enconf docker-php # buildkit
# Sat, 19 Dec 2026 02:45:17 GMT
ENV PHP_CFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Sat, 19 Dec 2026 02:45:17 GMT
ENV PHP_CPPFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Sat, 19 Dec 2026 02:45:17 GMT
ENV PHP_LDFLAGS=-Wl,-O1 -pie
# Sat, 19 Dec 2026 02:45:17 GMT
ENV GPG_KEYS=1198C0117593497A5EC5C199286AF1F9897469DC 49D9AF6BC72A80D6691719C8AA23F5BE9C7097D4 D95C03BC702BE9515344AE3374E44BC9067701A5
# Sat, 19 Dec 2026 02:45:17 GMT
ENV PHP_VERSION=8.5.14
# Sat, 19 Dec 2026 02:45:17 GMT
ENV PHP_URL=https://www.php.net/distributions/php-8.5.14.tar.xz PHP_ASC_URL=https://www.php.net/distributions/php-8.5.14.tar.xz.asc
# Sat, 19 Dec 2026 02:45:17 GMT
ENV PHP_SHA256=1aa2b57cb65747377cb76c54c21780b6fb5b1906af431f8e2812e5ab3435e17e
# Sat, 19 Dec 2026 03:04:09 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends gnupg; 	apt-get dist-clean; 		mkdir -p /usr/src; 	cd /usr/src; 		curl -fsSL -o php.tar.xz "$PHP_URL"; 		if [ -n "$PHP_SHA256" ]; then 		echo "$PHP_SHA256 *php.tar.xz" | sha256sum -c -; 	fi; 		curl -fsSL -o php.tar.xz.asc "$PHP_ASC_URL"; 	export GNUPGHOME="$(mktemp -d)"; 	for key in $GPG_KEYS; do 		gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	done; 	gpg --batch --verify php.tar.xz.asc php.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false # buildkit
# Sat, 19 Dec 2026 03:04:09 GMT
COPY docker-php-source /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 03:08:41 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		apache2-dev 		libargon2-dev 		libcurl4-openssl-dev 		libonig-dev 		libreadline-dev 		libsodium-dev 		libsqlite3-dev 		libssl-dev 		libxml2-dev 		zlib1g-dev 	; 		export 		CFLAGS="$PHP_CFLAGS" 		CPPFLAGS="$PHP_CPPFLAGS" 		LDFLAGS="$PHP_LDFLAGS" 		PHP_BUILD_PROVIDER='https://github.com/docker-library/php' 		PHP_UNAME='Linux - Docker' 	; 	docker-php-source extract; 	cd /usr/src/php; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	debMultiarch="$(dpkg-architecture --query DEB_BUILD_MULTIARCH)"; 	if [ ! -d /usr/include/curl ]; then 		ln -sT "/usr/include/$debMultiarch/curl" /usr/local/include/curl; 	fi; 	case "$gnuArch" in 		'i686-linux-'*) 			export 				CFLAGS="$CFLAGS -msse2 -mfpmath=sse" 				CPPFLAGS="$CPPFLAGS -msse2 -mfpmath=sse" 			; 			;; 	esac; 	test "$PHP_INI_DIR" != "${PHP_INI_DIR%/php}"; 	./configure 		--build="$gnuArch" 		--sysconfdir="${PHP_INI_DIR%/php}" 		--with-config-file-path="$PHP_INI_DIR" 		--with-config-file-scan-dir="$PHP_INI_DIR/conf.d" 				--enable-option-checking=fatal 				--with-mhash 				--with-pic 				--enable-mbstring 		--enable-mysqlnd 		--with-password-argon2 		--with-sodium=shared 		--with-pdo-sqlite=/usr 		--with-sqlite3=/usr 				--with-curl 		--with-iconv 		--with-openssl 		--with-readline 		--with-zlib 				--disable-phpdbg 				--with-pear 				--with-libdir="lib/$debMultiarch" 				--disable-cgi 				--with-apxs2 	; 	make -j "$(nproc)"; 	find -type f -name '*.a' -delete; 	make install; 	find 		/usr/local 		-type f 		-perm '/0111' 		-exec sh -euxc ' 			strip --strip-all "$@" || : 		' -- '{}' + 	; 	make clean; 		cp -v php.ini-* "$PHP_INI_DIR/"; 		cd /; 	docker-php-source delete; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -rt dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		pecl update-channels; 	rm -rf /tmp/pear ~/.pearrc; 		php --version # buildkit
# Sat, 19 Dec 2026 03:08:41 GMT
COPY docker-php-ext-* docker-php-entrypoint /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 03:08:41 GMT
RUN docker-php-ext-enable sodium # buildkit
# Sat, 19 Dec 2026 03:08:41 GMT
ENTRYPOINT ["docker-php-entrypoint"]
# Sat, 19 Dec 2026 03:08:41 GMT
STOPSIGNAL SIGWINCH
# Sat, 19 Dec 2026 03:08:42 GMT
COPY apache2-foreground /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 03:08:42 GMT
WORKDIR /var/www/html
# Sat, 19 Dec 2026 03:08:42 GMT
EXPOSE map[80/tcp:{}]
# Sat, 19 Dec 2026 03:08:42 GMT
CMD ["apache2-foreground"]
# Sat, 26 Dec 2026 22:48:23 GMT
LABEL org.opencontainers.image.authors=Alexis Saettler <alexis@saettler.org> org.opencontainers.image.title=MonicaHQ, the Personal Relationship Manager org.opencontainers.image.description=This is MonicaHQ, your personal memory! MonicaHQ is like a CRM but for the friends, family, and acquaintances around you. org.opencontainers.image.url=https://monicahq.com org.opencontainers.image.source=https://github.com/monicahq/docker org.opencontainers.image.vendor=Monica
# Sat, 26 Dec 2026 22:48:23 GMT
RUN set -eux;         savedAptMark="$(apt-mark showmanual)";         apt-get update;     apt-get install -y --no-install-recommends         libcurl4-openssl-dev         libfreetype6-dev         libgmp-dev         libicu-dev         libjpeg62-turbo-dev         liblz4-dev         libmemcached-dev         libpng-dev         libpq-dev         libssl-dev         libtool         libwebp-dev         libxml2-dev         libzip-dev         unzip     ;         debMultiarch="$(dpkg-architecture --query DEB_BUILD_MULTIARCH)";     if [ ! -e /usr/include/gmp.h ]; then ln -s /usr/include/$debMultiarch/gmp.h /usr/include/gmp.h; fi;    docker-php-ext-configure intl;     docker-php-ext-configure gd --with-jpeg --with-freetype --with-webp;     docker-php-ext-configure gmp;     docker-php-ext-install -j$(nproc)         bcmath         intl         gd         gmp         mysqli         pdo_mysql         pdo_pgsql         soap         zip     ; 	curl -fsSL https://github.com/php/pie/releases/download/1.6.4/pie.phar -o /tmp/pie.phar; 	echo '16e87b4e3870dc3045690afaf0b6833dab4af23b418cebd121aedb96ffe1946d /tmp/pie.phar' | sha256sum --strict --check -;         php /tmp/pie.phar install --no-cache         apcu/apcu:5.2.0         igbinary/igbinary:3.2.17RC1         php-memcached/php-memcached:3.4.0         --enable-memcached-igbinary         phpredis/phpredis:6.3.0         --enable-redis-igbinary --enable-redis-zstd --enable-redis-lz4 --with-liblz4=/usr     ;     rm -f /tmp/pie.phar;     docker-php-ext-enable         apcu         igbinary         memcached         redis     ;         apt-mark auto '.*' > /dev/null;     apt-mark manual $savedAptMark;     ldd "$(php -r 'echo ini_get("extension_dir");')"/*.so 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }'         | sort -u         | xargs -r dpkg-query --search         | cut -d: -f1         | sort -u         | xargs -rt apt-mark manual;         apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false;     apt-get distclean # buildkit
# Sat, 26 Dec 2026 22:48:23 GMT
ENV PHP_OPCACHE_VALIDATE_TIMESTAMPS=0 PHP_OPCACHE_MAX_ACCELERATED_FILES=20000 PHP_OPCACHE_MEMORY_CONSUMPTION=192 PHP_OPCACHE_MAX_WASTED_PERCENTAGE=10
# Sat, 26 Dec 2026 22:48:23 GMT
ENV PHP_MEMORY_LIMIT=512M PHP_UPLOAD_LIMIT=512M
# Sat, 26 Dec 2026 22:48:23 GMT
RUN set -eux;         {         echo '[opcache]';         echo 'opcache.enable=1';         echo 'opcache.revalidate_freq=0';         echo 'opcache.validate_timestamps=${PHP_OPCACHE_VALIDATE_TIMESTAMPS}';         echo 'opcache.max_accelerated_files=${PHP_OPCACHE_MAX_ACCELERATED_FILES}';         echo 'opcache.memory_consumption=${PHP_OPCACHE_MEMORY_CONSUMPTION}';         echo 'opcache.max_wasted_percentage=${PHP_OPCACHE_MAX_WASTED_PERCENTAGE}';         echo 'opcache.interned_strings_buffer=16';         echo 'opcache.fast_shutdown=1';     } > ${PHP_INI_DIR}/conf.d/opcache-recommended.ini;         echo 'apc.enable_cli=1' >> ${PHP_INI_DIR}/conf.d/docker-php-ext-apcu.ini;         {         echo 'apc.serializer=igbinary';         echo 'session.serialize_handler=igbinary';         echo 'session.upload_progress.enabled=0';     } >> "${PHP_INI_DIR}/conf.d/docker-php-ext-igbinary.ini";         {         echo 'memory_limit=${PHP_MEMORY_LIMIT}';         echo 'upload_max_filesize=${PHP_UPLOAD_LIMIT}';         echo 'post_max_size=${PHP_UPLOAD_LIMIT}';     } > ${PHP_INI_DIR}/conf.d/limits.ini; # buildkit
# Sat, 26 Dec 2026 22:48:23 GMT
RUN set -eux;         a2enmod headers rewrite remoteip;     {         echo RemoteIPHeader X-Real-IP;         echo RemoteIPTrustedProxy 10.0.0.0/8;         echo RemoteIPTrustedProxy 172.16.0.0/12;         echo RemoteIPTrustedProxy 192.168.0.0/16;     } > ${APACHE_CONFDIR}/conf-available/remoteip.conf;     a2enconf remoteip # buildkit
# Sat, 26 Dec 2026 22:48:23 GMT
ENV APACHE_BODY_LIMIT=1073741824
# Sat, 26 Dec 2026 22:48:24 GMT
RUN set -eux;         {         echo 'LimitRequestBody ${APACHE_BODY_LIMIT}';     } > ${APACHE_CONFDIR}/conf-available/apache-limits.conf;     a2enconf apache-limits # buildkit
# Sat, 26 Dec 2026 22:48:24 GMT
RUN set -eux;         APACHE_DOCUMENT_ROOT=/var/www/html/public;     sed -ri -e "s!/var/www/html!${APACHE_DOCUMENT_ROOT}!g" ${APACHE_CONFDIR}/sites-available/*.conf;     sed -ri -e "s!/var/www/!${APACHE_DOCUMENT_ROOT}!g" ${APACHE_CONFDIR}/apache2.conf ${APACHE_CONFDIR}/conf-available/*.conf # buildkit
# Sat, 26 Dec 2026 22:48:25 GMT
COPY entrypoint.sh queue.sh cron.sh /usr/local/bin/ # buildkit
# Sat, 26 Dec 2026 22:48:25 GMT
COPY --chown=www-data:www-data env.production .env # buildkit
# Sat, 26 Dec 2026 22:48:25 GMT
WORKDIR /var/www/html
# Sat, 26 Dec 2026 22:48:25 GMT
ENV MONICA_VERSION=v6.0.0-preview.3
# Sat, 26 Dec 2026 22:48:25 GMT
LABEL org.opencontainers.image.revision=30ba3fba668a0ffcf184dbbdc113ad9a4f997f23 org.opencontainers.image.version=v6.0.0-preview.3
# Sat, 26 Dec 2026 22:49:23 GMT
RUN set -eux;         fetchDeps="         gnupg         dirmngr     ";     apt-get update;     apt-get install -y --no-install-recommends $fetchDeps;         for ext in tar.bz2 tar.bz2.asc; do         curl -fsSL -o monica-${MONICA_VERSION}.$ext "https://github.com/monicahq/monica/releases/download/${MONICA_VERSION}/monica-${MONICA_VERSION}.$ext";     done;         GPGKEY='BDAB0D0D36A00466A2964E85DE15667131EA6018';     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$GPGKEY";     gpg --batch --verify monica-${MONICA_VERSION}.tar.bz2.asc monica-${MONICA_VERSION}.tar.bz2;         tar -xf monica-${MONICA_VERSION}.tar.bz2 -C /var/www/html --strip-components=1 --no-same-owner;     chown --recursive www-data:www-data storage bootstrap/cache;     ln -s $(pwd)/storage/app/public public/storage;         gpgconf --kill all;     rm -rf "$GNUPGHOME" monica-${MONICA_VERSION}.tar.bz2 monica-${MONICA_VERSION}.tar.bz2.asc;         apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false $fetchDeps;     apt-get distclean # buildkit
# Sat, 26 Dec 2026 22:49:23 GMT
USER www-data
# Sat, 26 Dec 2026 22:49:23 GMT
ENTRYPOINT ["entrypoint.sh"]
# Sat, 26 Dec 2026 22:49:23 GMT
CMD ["apache2-foreground"]
```

-	Layers:
	-	`sha256:a00ffc9f1441bd3e97b65fb4fe3c14a6963af981adf5b5b920791a131eb2384a`  
		Last Modified: Sat, 19 Dec 2026 01:18:24 GMT  
		Size: 33.7 MB (33738339 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7ee97b398df52122e920ec9b6deaf27ee833b32bf07cce9bc398bc413b89d834`  
		Last Modified: Sat, 19 Dec 2026 02:48:42 GMT  
		Size: 223.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1b6908a9255369c04ae069b850f331a793581f5d9e274d0c9808ecc9987c5c96`  
		Last Modified: Sat, 19 Dec 2026 02:48:45 GMT  
		Size: 109.6 MB (109572583 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:075f0eb193ee0671e3d50287aa2dd9c4bb69a5b0cd262e3d02b69335add49fda`  
		Last Modified: Sat, 19 Dec 2026 02:48:42 GMT  
		Size: 226.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f69845763f8981adf4b1f4b1b32a78810395cf35f1d8dc0b0467576b5876e8b6`  
		Last Modified: Sat, 19 Dec 2026 02:50:23 GMT  
		Size: 4.9 MB (4919428 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48e2d5fa1731f9f6e457e7bcad742ee847c93e6ad4f3a33b9ed4beb75e467328`  
		Last Modified: Sat, 19 Dec 2026 02:50:23 GMT  
		Size: 431.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d393ce86ad2be943d81ae1498ffdd2180fca4bc0b5c466e90fd07f0e681cb311`  
		Last Modified: Sat, 19 Dec 2026 02:50:23 GMT  
		Size: 488.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5312a5aa055a905d8ba39ae87f2d9570a590e3e52b3829aff27f7d0a5350c281`  
		Last Modified: Sat, 19 Dec 2026 03:09:11 GMT  
		Size: 14.9 MB (14854011 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:69c4852a27b10ac414ca8bfda60bae890ce2a3099b918ec35449c0a1877381d0`  
		Last Modified: Sat, 19 Dec 2026 03:09:10 GMT  
		Size: 486.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ca3b99d0a3fcf4853a5291f5508d2116797d4f28bd82191278e7078f5c91dc50`  
		Last Modified: Sat, 19 Dec 2026 03:09:11 GMT  
		Size: 15.3 MB (15262986 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:93d5efb75504d0ee68dd794e7126b13d3466364eac60988958cb58db16b88798`  
		Last Modified: Sat, 19 Dec 2026 03:09:10 GMT  
		Size: 2.5 KB (2458 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dc32782d00d8a28b5fe4a32bb7554c035f65798aa73dffda529b91e6a3139224`  
		Last Modified: Sat, 19 Dec 2026 03:09:12 GMT  
		Size: 247.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f452d18593ef47174b7e0d8a92d38529eb43c253c09c934ac35ede3f22bea0de`  
		Last Modified: Sat, 19 Dec 2026 03:09:12 GMT  
		Size: 890.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1926dd095af7b8a6d5de1c34f338d8dd92bc01157c25ab9c69e349072a5fcbfc`  
		Last Modified: Sat, 26 Dec 2026 22:49:57 GMT  
		Size: 20.2 MB (20247336 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7deb6300bb6d6c0ca6fed6c3e9d5ab4fb031a215afb4450b3d8dd96932ab97c1`  
		Last Modified: Sat, 26 Dec 2026 22:49:57 GMT  
		Size: 663.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f65104ec3661c3f067c4eeda43f1007287934e726a0dcd9e6815d3d1782924e3`  
		Last Modified: Sat, 26 Dec 2026 22:49:57 GMT  
		Size: 578.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dc260c3e740d59fe6a1ac03720c2f74d5bd992301a35957668d614dd7f7b97c5`  
		Last Modified: Sat, 26 Dec 2026 22:49:57 GMT  
		Size: 405.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:18c2903d9115c1bbec4708dc5be7519ae0cc43311eb74ecc846989a83e4d1536`  
		Last Modified: Sat, 26 Dec 2026 22:49:58 GMT  
		Size: 7.6 KB (7635 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0dc93680401c8a4c7781f6c7759911477b74298fb4e79552a615fa51ad8fe09e`  
		Last Modified: Sat, 26 Dec 2026 22:49:58 GMT  
		Size: 971.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1acbbe4e2504ab721d1cf7b8dad8b7c6da7a1f7d143bd4789f71985cd4a16060`  
		Last Modified: Sat, 26 Dec 2026 22:49:58 GMT  
		Size: 431.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2d55d1f3702615d9db8b58fa1a488501693b653b9b72e6d5980adf2c2488009f`  
		Last Modified: Sat, 26 Dec 2026 22:50:03 GMT  
		Size: 208.7 MB (208731099 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `monica:6-apache-trixie` - unknown; unknown

```console
$ docker pull monica@sha256:9508ccea5588b49c3359999e0aa824407a60e2359f9d5e2bae736502c09de268
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **66.9 KB (66886 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1b4341229c7d4e69860c3820bdc41472d2c18fc5e034265af2b66abedbe073bd`

```dockerfile
```

-	Layers:
	-	`sha256:d9c415efb6f84736d604c65e54964a7edb21f3806b970c29a82fdb4972cd3557`  
		Last Modified: Sat, 26 Dec 2026 22:49:56 GMT  
		Size: 66.9 KB (66886 bytes)  
		MIME: application/vnd.in-toto+json

### `monica:6-apache-trixie` - linux; riscv64

```console
$ docker pull monica@sha256:86b4a89c943d7007640aa4f30eba03ab953b8b64041a693fba81803f21316233
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **436.1 MB (436068788 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7f090e9bebf354770f396f0b3b485155429554de860f734c9a690bce34735726`
-	Entrypoint: `["entrypoint.sh"]`
-	Default Command: `["apache2-foreground"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'trixie' '@1797552000'
# Mon, 21 Dec 2026 18:00:19 GMT
RUN set -eux; 	{ 		echo 'Package: php*'; 		echo 'Pin: release *'; 		echo 'Pin-Priority: -1'; 	} > /etc/apt/preferences.d/no-debian-php # buildkit
# Mon, 21 Dec 2026 18:02:39 GMT
ENV PHPIZE_DEPS=autoconf 		dpkg-dev 		file 		g++ 		gcc 		libc-dev 		make 		pkgconf 		re2c
# Mon, 21 Dec 2026 18:02:39 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		$PHPIZE_DEPS 		ca-certificates 		curl 		xz-utils 	; 	apt-get dist-clean # buildkit
# Mon, 21 Dec 2026 18:02:39 GMT
ENV PHP_INI_DIR=/usr/local/etc/php
# Mon, 21 Dec 2026 18:02:40 GMT
RUN set -eux; 	mkdir -p "$PHP_INI_DIR/conf.d"; 	[ ! -d /var/www/html ]; 	mkdir -p /var/www/html; 	chown www-data:www-data /var/www/html; 	chmod 1777 /var/www/html # buildkit
# Mon, 21 Dec 2026 18:02:40 GMT
ENV APACHE_CONFDIR=/etc/apache2
# Mon, 21 Dec 2026 18:02:40 GMT
ENV APACHE_ENVVARS=/etc/apache2/envvars
# Mon, 21 Dec 2026 19:08:29 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends apache2; 	apt-get dist-clean; 		sed -ri 's/^export ([^=]+)=(.*)$/: ${\1:=\2}\nexport \1/' "$APACHE_ENVVARS"; 		. "$APACHE_ENVVARS"; 	for dir in 		"$APACHE_LOCK_DIR" 		"$APACHE_RUN_DIR" 		"$APACHE_LOG_DIR" 		"$APACHE_RUN_DIR/socks" 	; do 		rm -rvf "$dir"; 		mkdir -p "$dir"; 		chown "$APACHE_RUN_USER:$APACHE_RUN_GROUP" "$dir"; 		chmod 1777 "$dir"; 	done; 		rm -rvf /var/www/html/*; 		ln -sfT /dev/stderr "$APACHE_LOG_DIR/error.log"; 	ln -sfT /dev/stdout "$APACHE_LOG_DIR/access.log"; 	ln -sfT /dev/stdout "$APACHE_LOG_DIR/other_vhosts_access.log"; 	chown -R --no-dereference "$APACHE_RUN_USER:$APACHE_RUN_GROUP" "$APACHE_LOG_DIR" # buildkit
# Mon, 21 Dec 2026 19:08:30 GMT
RUN a2dismod mpm_event && a2enmod mpm_prefork # buildkit
# Mon, 21 Dec 2026 19:08:31 GMT
RUN { 		echo '<FilesMatch \.php$>'; 		echo '\tSetHandler application/x-httpd-php'; 		echo '</FilesMatch>'; 		echo; 		echo 'DirectoryIndex disabled'; 		echo 'DirectoryIndex index.php index.html'; 		echo; 		echo '<Directory /var/www/>'; 		echo '\tOptions -Indexes'; 		echo '\tAllowOverride All'; 		echo '</Directory>'; 	} | tee "$APACHE_CONFDIR/conf-available/docker-php.conf" 	&& a2enconf docker-php # buildkit
# Mon, 21 Dec 2026 19:08:31 GMT
ENV PHP_CFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Mon, 21 Dec 2026 19:08:31 GMT
ENV PHP_CPPFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Mon, 21 Dec 2026 19:08:31 GMT
ENV PHP_LDFLAGS=-Wl,-O1 -pie
# Mon, 21 Dec 2026 19:08:31 GMT
ENV GPG_KEYS=1198C0117593497A5EC5C199286AF1F9897469DC 49D9AF6BC72A80D6691719C8AA23F5BE9C7097D4 D95C03BC702BE9515344AE3374E44BC9067701A5
# Mon, 21 Dec 2026 19:08:31 GMT
ENV PHP_VERSION=8.5.14
# Mon, 21 Dec 2026 19:08:31 GMT
ENV PHP_URL=https://www.php.net/distributions/php-8.5.14.tar.xz PHP_ASC_URL=https://www.php.net/distributions/php-8.5.14.tar.xz.asc
# Mon, 21 Dec 2026 19:08:31 GMT
ENV PHP_SHA256=1aa2b57cb65747377cb76c54c21780b6fb5b1906af431f8e2812e5ab3435e17e
# Mon, 21 Dec 2026 22:09:31 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends gnupg; 	apt-get dist-clean; 		mkdir -p /usr/src; 	cd /usr/src; 		curl -fsSL -o php.tar.xz "$PHP_URL"; 		if [ -n "$PHP_SHA256" ]; then 		echo "$PHP_SHA256 *php.tar.xz" | sha256sum -c -; 	fi; 		curl -fsSL -o php.tar.xz.asc "$PHP_ASC_URL"; 	export GNUPGHOME="$(mktemp -d)"; 	for key in $GPG_KEYS; do 		gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	done; 	gpg --batch --verify php.tar.xz.asc php.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false # buildkit
# Mon, 21 Dec 2026 22:09:31 GMT
COPY docker-php-source /usr/local/bin/ # buildkit
# Mon, 21 Dec 2026 23:10:59 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		apache2-dev 		libargon2-dev 		libcurl4-openssl-dev 		libonig-dev 		libreadline-dev 		libsodium-dev 		libsqlite3-dev 		libssl-dev 		libxml2-dev 		zlib1g-dev 	; 		export 		CFLAGS="$PHP_CFLAGS" 		CPPFLAGS="$PHP_CPPFLAGS" 		LDFLAGS="$PHP_LDFLAGS" 		PHP_BUILD_PROVIDER='https://github.com/docker-library/php' 		PHP_UNAME='Linux - Docker' 	; 	docker-php-source extract; 	cd /usr/src/php; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	debMultiarch="$(dpkg-architecture --query DEB_BUILD_MULTIARCH)"; 	if [ ! -d /usr/include/curl ]; then 		ln -sT "/usr/include/$debMultiarch/curl" /usr/local/include/curl; 	fi; 	case "$gnuArch" in 		'i686-linux-'*) 			export 				CFLAGS="$CFLAGS -msse2 -mfpmath=sse" 				CPPFLAGS="$CPPFLAGS -msse2 -mfpmath=sse" 			; 			;; 	esac; 	test "$PHP_INI_DIR" != "${PHP_INI_DIR%/php}"; 	./configure 		--build="$gnuArch" 		--sysconfdir="${PHP_INI_DIR%/php}" 		--with-config-file-path="$PHP_INI_DIR" 		--with-config-file-scan-dir="$PHP_INI_DIR/conf.d" 				--enable-option-checking=fatal 				--with-mhash 				--with-pic 				--enable-mbstring 		--enable-mysqlnd 		--with-password-argon2 		--with-sodium=shared 		--with-pdo-sqlite=/usr 		--with-sqlite3=/usr 				--with-curl 		--with-iconv 		--with-openssl 		--with-readline 		--with-zlib 				--disable-phpdbg 				--with-pear 				--with-libdir="lib/$debMultiarch" 				--disable-cgi 				--with-apxs2 	; 	make -j "$(nproc)"; 	find -type f -name '*.a' -delete; 	make install; 	find 		/usr/local 		-type f 		-perm '/0111' 		-exec sh -euxc ' 			strip --strip-all "$@" || : 		' -- '{}' + 	; 	make clean; 		cp -v php.ini-* "$PHP_INI_DIR/"; 		cd /; 	docker-php-source delete; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -rt dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		pecl update-channels; 	rm -rf /tmp/pear ~/.pearrc; 		php --version # buildkit
# Mon, 21 Dec 2026 23:10:59 GMT
COPY docker-php-ext-* docker-php-entrypoint /usr/local/bin/ # buildkit
# Mon, 21 Dec 2026 23:11:00 GMT
RUN docker-php-ext-enable sodium # buildkit
# Mon, 21 Dec 2026 23:11:00 GMT
ENTRYPOINT ["docker-php-entrypoint"]
# Mon, 21 Dec 2026 23:11:00 GMT
STOPSIGNAL SIGWINCH
# Mon, 21 Dec 2026 23:11:00 GMT
COPY apache2-foreground /usr/local/bin/ # buildkit
# Mon, 21 Dec 2026 23:11:00 GMT
WORKDIR /var/www/html
# Mon, 21 Dec 2026 23:11:00 GMT
EXPOSE map[80/tcp:{}]
# Mon, 21 Dec 2026 23:11:00 GMT
CMD ["apache2-foreground"]
# Sun, 27 Dec 2026 22:16:10 GMT
LABEL org.opencontainers.image.authors=Alexis Saettler <alexis@saettler.org> org.opencontainers.image.title=MonicaHQ, the Personal Relationship Manager org.opencontainers.image.description=This is MonicaHQ, your personal memory! MonicaHQ is like a CRM but for the friends, family, and acquaintances around you. org.opencontainers.image.url=https://monicahq.com org.opencontainers.image.source=https://github.com/monicahq/docker org.opencontainers.image.vendor=Monica
# Sun, 27 Dec 2026 22:16:10 GMT
RUN set -eux;         savedAptMark="$(apt-mark showmanual)";         apt-get update;     apt-get install -y --no-install-recommends         libcurl4-openssl-dev         libfreetype6-dev         libgmp-dev         libicu-dev         libjpeg62-turbo-dev         liblz4-dev         libmemcached-dev         libpng-dev         libpq-dev         libssl-dev         libtool         libwebp-dev         libxml2-dev         libzip-dev         unzip     ;         debMultiarch="$(dpkg-architecture --query DEB_BUILD_MULTIARCH)";     if [ ! -e /usr/include/gmp.h ]; then ln -s /usr/include/$debMultiarch/gmp.h /usr/include/gmp.h; fi;    docker-php-ext-configure intl;     docker-php-ext-configure gd --with-jpeg --with-freetype --with-webp;     docker-php-ext-configure gmp;     docker-php-ext-install -j$(nproc)         bcmath         intl         gd         gmp         mysqli         pdo_mysql         pdo_pgsql         soap         zip     ; 	curl -fsSL https://github.com/php/pie/releases/download/1.6.4/pie.phar -o /tmp/pie.phar; 	echo '16e87b4e3870dc3045690afaf0b6833dab4af23b418cebd121aedb96ffe1946d /tmp/pie.phar' | sha256sum --strict --check -;         php /tmp/pie.phar install --no-cache         apcu/apcu:5.2.0         igbinary/igbinary:3.2.17RC1         php-memcached/php-memcached:3.4.0         --enable-memcached-igbinary         phpredis/phpredis:6.3.0         --enable-redis-igbinary --enable-redis-zstd --enable-redis-lz4 --with-liblz4=/usr     ;     rm -f /tmp/pie.phar;     docker-php-ext-enable         apcu         igbinary         memcached         redis     ;         apt-mark auto '.*' > /dev/null;     apt-mark manual $savedAptMark;     ldd "$(php -r 'echo ini_get("extension_dir");')"/*.so 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }'         | sort -u         | xargs -r dpkg-query --search         | cut -d: -f1         | sort -u         | xargs -rt apt-mark manual;         apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false;     apt-get distclean # buildkit
# Sun, 27 Dec 2026 22:16:10 GMT
ENV PHP_OPCACHE_VALIDATE_TIMESTAMPS=0 PHP_OPCACHE_MAX_ACCELERATED_FILES=20000 PHP_OPCACHE_MEMORY_CONSUMPTION=192 PHP_OPCACHE_MAX_WASTED_PERCENTAGE=10
# Sun, 27 Dec 2026 22:16:10 GMT
ENV PHP_MEMORY_LIMIT=512M PHP_UPLOAD_LIMIT=512M
# Sun, 27 Dec 2026 22:16:10 GMT
RUN set -eux;         {         echo '[opcache]';         echo 'opcache.enable=1';         echo 'opcache.revalidate_freq=0';         echo 'opcache.validate_timestamps=${PHP_OPCACHE_VALIDATE_TIMESTAMPS}';         echo 'opcache.max_accelerated_files=${PHP_OPCACHE_MAX_ACCELERATED_FILES}';         echo 'opcache.memory_consumption=${PHP_OPCACHE_MEMORY_CONSUMPTION}';         echo 'opcache.max_wasted_percentage=${PHP_OPCACHE_MAX_WASTED_PERCENTAGE}';         echo 'opcache.interned_strings_buffer=16';         echo 'opcache.fast_shutdown=1';     } > ${PHP_INI_DIR}/conf.d/opcache-recommended.ini;         echo 'apc.enable_cli=1' >> ${PHP_INI_DIR}/conf.d/docker-php-ext-apcu.ini;         {         echo 'apc.serializer=igbinary';         echo 'session.serialize_handler=igbinary';         echo 'session.upload_progress.enabled=0';     } >> "${PHP_INI_DIR}/conf.d/docker-php-ext-igbinary.ini";         {         echo 'memory_limit=${PHP_MEMORY_LIMIT}';         echo 'upload_max_filesize=${PHP_UPLOAD_LIMIT}';         echo 'post_max_size=${PHP_UPLOAD_LIMIT}';     } > ${PHP_INI_DIR}/conf.d/limits.ini; # buildkit
# Sun, 27 Dec 2026 22:16:11 GMT
RUN set -eux;         a2enmod headers rewrite remoteip;     {         echo RemoteIPHeader X-Real-IP;         echo RemoteIPTrustedProxy 10.0.0.0/8;         echo RemoteIPTrustedProxy 172.16.0.0/12;         echo RemoteIPTrustedProxy 192.168.0.0/16;     } > ${APACHE_CONFDIR}/conf-available/remoteip.conf;     a2enconf remoteip # buildkit
# Sun, 27 Dec 2026 22:16:11 GMT
ENV APACHE_BODY_LIMIT=1073741824
# Sun, 27 Dec 2026 22:16:12 GMT
RUN set -eux;         {         echo 'LimitRequestBody ${APACHE_BODY_LIMIT}';     } > ${APACHE_CONFDIR}/conf-available/apache-limits.conf;     a2enconf apache-limits # buildkit
# Sun, 27 Dec 2026 22:16:12 GMT
RUN set -eux;         APACHE_DOCUMENT_ROOT=/var/www/html/public;     sed -ri -e "s!/var/www/html!${APACHE_DOCUMENT_ROOT}!g" ${APACHE_CONFDIR}/sites-available/*.conf;     sed -ri -e "s!/var/www/!${APACHE_DOCUMENT_ROOT}!g" ${APACHE_CONFDIR}/apache2.conf ${APACHE_CONFDIR}/conf-available/*.conf # buildkit
# Sun, 27 Dec 2026 22:16:12 GMT
COPY entrypoint.sh queue.sh cron.sh /usr/local/bin/ # buildkit
# Sun, 27 Dec 2026 22:16:13 GMT
COPY --chown=www-data:www-data env.production .env # buildkit
# Sun, 27 Dec 2026 22:16:13 GMT
WORKDIR /var/www/html
# Sun, 27 Dec 2026 22:16:13 GMT
ENV MONICA_VERSION=v6.0.0-preview.3
# Sun, 27 Dec 2026 22:16:13 GMT
LABEL org.opencontainers.image.revision=30ba3fba668a0ffcf184dbbdc113ad9a4f997f23 org.opencontainers.image.version=v6.0.0-preview.3
# Sun, 27 Dec 2026 22:19:49 GMT
RUN set -eux;         fetchDeps="         gnupg         dirmngr     ";     apt-get update;     apt-get install -y --no-install-recommends $fetchDeps;         for ext in tar.bz2 tar.bz2.asc; do         curl -fsSL -o monica-${MONICA_VERSION}.$ext "https://github.com/monicahq/monica/releases/download/${MONICA_VERSION}/monica-${MONICA_VERSION}.$ext";     done;         GPGKEY='BDAB0D0D36A00466A2964E85DE15667131EA6018';     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$GPGKEY";     gpg --batch --verify monica-${MONICA_VERSION}.tar.bz2.asc monica-${MONICA_VERSION}.tar.bz2;         tar -xf monica-${MONICA_VERSION}.tar.bz2 -C /var/www/html --strip-components=1 --no-same-owner;     chown --recursive www-data:www-data storage bootstrap/cache;     ln -s $(pwd)/storage/app/public public/storage;         gpgconf --kill all;     rm -rf "$GNUPGHOME" monica-${MONICA_VERSION}.tar.bz2 monica-${MONICA_VERSION}.tar.bz2.asc;         apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false $fetchDeps;     apt-get distclean # buildkit
# Sun, 27 Dec 2026 22:19:49 GMT
USER www-data
# Sun, 27 Dec 2026 22:19:49 GMT
ENTRYPOINT ["entrypoint.sh"]
# Sun, 27 Dec 2026 22:19:49 GMT
CMD ["apache2-foreground"]
```

-	Layers:
	-	`sha256:362dad510b7f6181c39890e4ed5b0d8bd028eb7bcd74c82a1c9cbf8aa5d964e7`  
		Last Modified: Sun, 20 Dec 2026 19:07:14 GMT  
		Size: 28.4 MB (28421088 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2e2456c3217e3de52cfc6fd9cc256a9b840cdc4aa3aa2b7eff6ebbf5d8c2cdbb`  
		Last Modified: Mon, 21 Dec 2026 19:06:17 GMT  
		Size: 225.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:154d568c87358191921127dc2240d3c04e5491f2c67768d6bbf8f1d95dde050a`  
		Last Modified: Mon, 21 Dec 2026 19:06:45 GMT  
		Size: 146.5 MB (146537221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e5f1928c6e6850afad656d5dd647db117fde5a81576b8a242778fa01fbc157e2`  
		Last Modified: Mon, 21 Dec 2026 19:06:17 GMT  
		Size: 225.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:64e932e91612080e75789c65aa8d6572d69245e663b6ef44b6696cf6d759b440`  
		Last Modified: Mon, 21 Dec 2026 23:15:00 GMT  
		Size: 4.1 MB (4066235 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0ccec7b8a3ea5a480de79dfa29a70f86cec7d82b1cea9d351c4166ed8959ebc1`  
		Last Modified: Mon, 21 Dec 2026 23:14:59 GMT  
		Size: 436.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:72997106408ef722d0aed5da714fbc380c5d0686a6689038c9d2b55775889dfa`  
		Last Modified: Mon, 21 Dec 2026 23:14:59 GMT  
		Size: 489.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0005ba7cf927813026f61e814e7b612b558fcf61c3b448a900325517d832ad33`  
		Last Modified: Mon, 21 Dec 2026 23:15:04 GMT  
		Size: 14.9 MB (14861805 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:46a6ac1c20657d6868350272fc5da6d8d96d09c65a1840c9ab2c0c25f00396d7`  
		Last Modified: Mon, 21 Dec 2026 23:15:01 GMT  
		Size: 488.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1389840b2e6f96aef5370797b7dab58ca4c4f7d65b003da9fd0f111b790bcf44`  
		Last Modified: Mon, 21 Dec 2026 23:15:04 GMT  
		Size: 14.2 MB (14173559 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:866d0aabba7368eb0c5b120219df9069fa423634585312f59b0b38254087bdfd`  
		Last Modified: Mon, 21 Dec 2026 23:15:03 GMT  
		Size: 2.5 KB (2463 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:03787ba8318ead6d853463ab4b82d16bee77dd0a1e0e2d74a5094e4094495d6d`  
		Last Modified: Mon, 21 Dec 2026 23:15:03 GMT  
		Size: 247.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:87eb4b1b1dc798593ebecb0078b6fbe2a7fdf11028da38febfb79050bca589f0`  
		Last Modified: Mon, 21 Dec 2026 23:15:04 GMT  
		Size: 891.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6203195f5f87e584c045923e0e73c9dee5fcc0e55b75f058335f7930da2c3736`  
		Last Modified: Sun, 27 Dec 2026 22:23:51 GMT  
		Size: 19.3 MB (19261445 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:295bb085b0a6e5618717db26ba370fa316ff7a2df8d90837bbb3748f9d16c370`  
		Last Modified: Sun, 27 Dec 2026 22:23:48 GMT  
		Size: 662.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:09a3f5b598fb94ae50afe10422986564cd5dcb725b2e88c6e252563ec64c3f34`  
		Last Modified: Sun, 27 Dec 2026 22:23:48 GMT  
		Size: 583.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5b97bf5ab98080469ba6f87adfc5b88f1cdaafd5cbd712692c12216464891834`  
		Last Modified: Sun, 27 Dec 2026 22:23:48 GMT  
		Size: 408.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3bf0dcbb2ed0607a2b6354fa73a2ea41adf491ce7683ed3b321006f52cafd8f5`  
		Last Modified: Sun, 27 Dec 2026 22:23:50 GMT  
		Size: 7.6 KB (7636 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:334a1c185a05bf48ce8fef02f96d41e639172aed800f6c78c7dcd42334dab1c6`  
		Last Modified: Sun, 27 Dec 2026 22:23:50 GMT  
		Size: 972.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5f46ec07f75e8e8e69f85a78f43f4ebfe082144ddaec65cd3697a1775adeb526`  
		Last Modified: Sun, 27 Dec 2026 22:23:50 GMT  
		Size: 430.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:132b9a2df0953ea88a3ffc898e35cd36147763db2e707288a7dd9948a5042edd`  
		Last Modified: Sun, 27 Dec 2026 22:24:22 GMT  
		Size: 208.7 MB (208731216 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `monica:6-apache-trixie` - unknown; unknown

```console
$ docker pull monica@sha256:bf941f1e5ad39cdc094cb9603c5aad9915785c80ac8bcbb4e4971eb9765375be
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **66.9 KB (66887 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:65901631188074658df9cafcb297bf77c23414e1ba175574df04d65d9c77cdce`

```dockerfile
```

-	Layers:
	-	`sha256:605246e476322a542cacef3e5cb8a66e3d113d5ad762a4b7c1e6d91f63c5323f`  
		Last Modified: Sun, 27 Dec 2026 22:23:48 GMT  
		Size: 66.9 KB (66887 bytes)  
		MIME: application/vnd.in-toto+json

### `monica:6-apache-trixie` - linux; s390x

```console
$ docker pull monica@sha256:cbdd999c55c3fd29de588efb69b661c9b1610cee2229fe4623596ee671dd9e27
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **384.7 MB (384667707 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cc88f6d052f084c02807f6135907037449d63edb0ad35c3e5ee841341d529534`
-	Entrypoint: `["entrypoint.sh"]`
-	Default Command: `["apache2-foreground"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:18:25 GMT
RUN set -eux; 	{ 		echo 'Package: php*'; 		echo 'Pin: release *'; 		echo 'Pin-Priority: -1'; 	} > /etc/apt/preferences.d/no-debian-php # buildkit
# Sat, 19 Dec 2026 02:18:42 GMT
ENV PHPIZE_DEPS=autoconf 		dpkg-dev 		file 		g++ 		gcc 		libc-dev 		make 		pkgconf 		re2c
# Sat, 19 Dec 2026 02:18:42 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		$PHPIZE_DEPS 		ca-certificates 		curl 		xz-utils 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 02:18:42 GMT
ENV PHP_INI_DIR=/usr/local/etc/php
# Sat, 19 Dec 2026 02:18:42 GMT
RUN set -eux; 	mkdir -p "$PHP_INI_DIR/conf.d"; 	[ ! -d /var/www/html ]; 	mkdir -p /var/www/html; 	chown www-data:www-data /var/www/html; 	chmod 1777 /var/www/html # buildkit
# Sat, 19 Dec 2026 02:18:42 GMT
ENV APACHE_CONFDIR=/etc/apache2
# Sat, 19 Dec 2026 02:18:42 GMT
ENV APACHE_ENVVARS=/etc/apache2/envvars
# Sat, 19 Dec 2026 02:30:04 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends apache2; 	apt-get dist-clean; 		sed -ri 's/^export ([^=]+)=(.*)$/: ${\1:=\2}\nexport \1/' "$APACHE_ENVVARS"; 		. "$APACHE_ENVVARS"; 	for dir in 		"$APACHE_LOCK_DIR" 		"$APACHE_RUN_DIR" 		"$APACHE_LOG_DIR" 		"$APACHE_RUN_DIR/socks" 	; do 		rm -rvf "$dir"; 		mkdir -p "$dir"; 		chown "$APACHE_RUN_USER:$APACHE_RUN_GROUP" "$dir"; 		chmod 1777 "$dir"; 	done; 		rm -rvf /var/www/html/*; 		ln -sfT /dev/stderr "$APACHE_LOG_DIR/error.log"; 	ln -sfT /dev/stdout "$APACHE_LOG_DIR/access.log"; 	ln -sfT /dev/stdout "$APACHE_LOG_DIR/other_vhosts_access.log"; 	chown -R --no-dereference "$APACHE_RUN_USER:$APACHE_RUN_GROUP" "$APACHE_LOG_DIR" # buildkit
# Sat, 19 Dec 2026 02:30:05 GMT
RUN a2dismod mpm_event && a2enmod mpm_prefork # buildkit
# Sat, 19 Dec 2026 02:30:07 GMT
RUN { 		echo '<FilesMatch \.php$>'; 		echo '\tSetHandler application/x-httpd-php'; 		echo '</FilesMatch>'; 		echo; 		echo 'DirectoryIndex disabled'; 		echo 'DirectoryIndex index.php index.html'; 		echo; 		echo '<Directory /var/www/>'; 		echo '\tOptions -Indexes'; 		echo '\tAllowOverride All'; 		echo '</Directory>'; 	} | tee "$APACHE_CONFDIR/conf-available/docker-php.conf" 	&& a2enconf docker-php # buildkit
# Sat, 19 Dec 2026 02:30:07 GMT
ENV PHP_CFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Sat, 19 Dec 2026 02:30:07 GMT
ENV PHP_CPPFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Sat, 19 Dec 2026 02:30:07 GMT
ENV PHP_LDFLAGS=-Wl,-O1 -pie
# Sat, 19 Dec 2026 02:30:07 GMT
ENV GPG_KEYS=1198C0117593497A5EC5C199286AF1F9897469DC 49D9AF6BC72A80D6691719C8AA23F5BE9C7097D4 D95C03BC702BE9515344AE3374E44BC9067701A5
# Sat, 19 Dec 2026 02:30:07 GMT
ENV PHP_VERSION=8.5.14
# Sat, 19 Dec 2026 02:30:07 GMT
ENV PHP_URL=https://www.php.net/distributions/php-8.5.14.tar.xz PHP_ASC_URL=https://www.php.net/distributions/php-8.5.14.tar.xz.asc
# Sat, 19 Dec 2026 02:30:07 GMT
ENV PHP_SHA256=1aa2b57cb65747377cb76c54c21780b6fb5b1906af431f8e2812e5ab3435e17e
# Sat, 19 Dec 2026 02:30:36 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends gnupg; 	apt-get dist-clean; 		mkdir -p /usr/src; 	cd /usr/src; 		curl -fsSL -o php.tar.xz "$PHP_URL"; 		if [ -n "$PHP_SHA256" ]; then 		echo "$PHP_SHA256 *php.tar.xz" | sha256sum -c -; 	fi; 		curl -fsSL -o php.tar.xz.asc "$PHP_ASC_URL"; 	export GNUPGHOME="$(mktemp -d)"; 	for key in $GPG_KEYS; do 		gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	done; 	gpg --batch --verify php.tar.xz.asc php.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false # buildkit
# Sat, 19 Dec 2026 02:30:36 GMT
COPY docker-php-source /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:37:06 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		apache2-dev 		libargon2-dev 		libcurl4-openssl-dev 		libonig-dev 		libreadline-dev 		libsodium-dev 		libsqlite3-dev 		libssl-dev 		libxml2-dev 		zlib1g-dev 	; 		export 		CFLAGS="$PHP_CFLAGS" 		CPPFLAGS="$PHP_CPPFLAGS" 		LDFLAGS="$PHP_LDFLAGS" 		PHP_BUILD_PROVIDER='https://github.com/docker-library/php' 		PHP_UNAME='Linux - Docker' 	; 	docker-php-source extract; 	cd /usr/src/php; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	debMultiarch="$(dpkg-architecture --query DEB_BUILD_MULTIARCH)"; 	if [ ! -d /usr/include/curl ]; then 		ln -sT "/usr/include/$debMultiarch/curl" /usr/local/include/curl; 	fi; 	case "$gnuArch" in 		'i686-linux-'*) 			export 				CFLAGS="$CFLAGS -msse2 -mfpmath=sse" 				CPPFLAGS="$CPPFLAGS -msse2 -mfpmath=sse" 			; 			;; 	esac; 	test "$PHP_INI_DIR" != "${PHP_INI_DIR%/php}"; 	./configure 		--build="$gnuArch" 		--sysconfdir="${PHP_INI_DIR%/php}" 		--with-config-file-path="$PHP_INI_DIR" 		--with-config-file-scan-dir="$PHP_INI_DIR/conf.d" 				--enable-option-checking=fatal 				--with-mhash 				--with-pic 				--enable-mbstring 		--enable-mysqlnd 		--with-password-argon2 		--with-sodium=shared 		--with-pdo-sqlite=/usr 		--with-sqlite3=/usr 				--with-curl 		--with-iconv 		--with-openssl 		--with-readline 		--with-zlib 				--disable-phpdbg 				--with-pear 				--with-libdir="lib/$debMultiarch" 				--disable-cgi 				--with-apxs2 	; 	make -j "$(nproc)"; 	find -type f -name '*.a' -delete; 	make install; 	find 		/usr/local 		-type f 		-perm '/0111' 		-exec sh -euxc ' 			strip --strip-all "$@" || : 		' -- '{}' + 	; 	make clean; 		cp -v php.ini-* "$PHP_INI_DIR/"; 		cd /; 	docker-php-source delete; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -rt dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		pecl update-channels; 	rm -rf /tmp/pear ~/.pearrc; 		php --version # buildkit
# Sat, 19 Dec 2026 02:37:07 GMT
COPY docker-php-ext-* docker-php-entrypoint /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:37:08 GMT
RUN docker-php-ext-enable sodium # buildkit
# Sat, 19 Dec 2026 02:37:08 GMT
ENTRYPOINT ["docker-php-entrypoint"]
# Sat, 19 Dec 2026 02:37:08 GMT
STOPSIGNAL SIGWINCH
# Sat, 19 Dec 2026 02:37:08 GMT
COPY apache2-foreground /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:37:08 GMT
WORKDIR /var/www/html
# Sat, 19 Dec 2026 02:37:08 GMT
EXPOSE map[80/tcp:{}]
# Sat, 19 Dec 2026 02:37:08 GMT
CMD ["apache2-foreground"]
# Sat, 26 Dec 2026 22:49:10 GMT
LABEL org.opencontainers.image.authors=Alexis Saettler <alexis@saettler.org> org.opencontainers.image.title=MonicaHQ, the Personal Relationship Manager org.opencontainers.image.description=This is MonicaHQ, your personal memory! MonicaHQ is like a CRM but for the friends, family, and acquaintances around you. org.opencontainers.image.url=https://monicahq.com org.opencontainers.image.source=https://github.com/monicahq/docker org.opencontainers.image.vendor=Monica
# Sat, 26 Dec 2026 22:49:10 GMT
RUN set -eux;         savedAptMark="$(apt-mark showmanual)";         apt-get update;     apt-get install -y --no-install-recommends         libcurl4-openssl-dev         libfreetype6-dev         libgmp-dev         libicu-dev         libjpeg62-turbo-dev         liblz4-dev         libmemcached-dev         libpng-dev         libpq-dev         libssl-dev         libtool         libwebp-dev         libxml2-dev         libzip-dev         unzip     ;         debMultiarch="$(dpkg-architecture --query DEB_BUILD_MULTIARCH)";     if [ ! -e /usr/include/gmp.h ]; then ln -s /usr/include/$debMultiarch/gmp.h /usr/include/gmp.h; fi;    docker-php-ext-configure intl;     docker-php-ext-configure gd --with-jpeg --with-freetype --with-webp;     docker-php-ext-configure gmp;     docker-php-ext-install -j$(nproc)         bcmath         intl         gd         gmp         mysqli         pdo_mysql         pdo_pgsql         soap         zip     ; 	curl -fsSL https://github.com/php/pie/releases/download/1.6.4/pie.phar -o /tmp/pie.phar; 	echo '16e87b4e3870dc3045690afaf0b6833dab4af23b418cebd121aedb96ffe1946d /tmp/pie.phar' | sha256sum --strict --check -;         php /tmp/pie.phar install --no-cache         apcu/apcu:5.2.0         igbinary/igbinary:3.2.17RC1         php-memcached/php-memcached:3.4.0         --enable-memcached-igbinary         phpredis/phpredis:6.3.0         --enable-redis-igbinary --enable-redis-zstd --enable-redis-lz4 --with-liblz4=/usr     ;     rm -f /tmp/pie.phar;     docker-php-ext-enable         apcu         igbinary         memcached         redis     ;         apt-mark auto '.*' > /dev/null;     apt-mark manual $savedAptMark;     ldd "$(php -r 'echo ini_get("extension_dir");')"/*.so 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }'         | sort -u         | xargs -r dpkg-query --search         | cut -d: -f1         | sort -u         | xargs -rt apt-mark manual;         apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false;     apt-get distclean # buildkit
# Sat, 26 Dec 2026 22:49:10 GMT
ENV PHP_OPCACHE_VALIDATE_TIMESTAMPS=0 PHP_OPCACHE_MAX_ACCELERATED_FILES=20000 PHP_OPCACHE_MEMORY_CONSUMPTION=192 PHP_OPCACHE_MAX_WASTED_PERCENTAGE=10
# Sat, 26 Dec 2026 22:49:10 GMT
ENV PHP_MEMORY_LIMIT=512M PHP_UPLOAD_LIMIT=512M
# Sat, 26 Dec 2026 22:49:10 GMT
RUN set -eux;         {         echo '[opcache]';         echo 'opcache.enable=1';         echo 'opcache.revalidate_freq=0';         echo 'opcache.validate_timestamps=${PHP_OPCACHE_VALIDATE_TIMESTAMPS}';         echo 'opcache.max_accelerated_files=${PHP_OPCACHE_MAX_ACCELERATED_FILES}';         echo 'opcache.memory_consumption=${PHP_OPCACHE_MEMORY_CONSUMPTION}';         echo 'opcache.max_wasted_percentage=${PHP_OPCACHE_MAX_WASTED_PERCENTAGE}';         echo 'opcache.interned_strings_buffer=16';         echo 'opcache.fast_shutdown=1';     } > ${PHP_INI_DIR}/conf.d/opcache-recommended.ini;         echo 'apc.enable_cli=1' >> ${PHP_INI_DIR}/conf.d/docker-php-ext-apcu.ini;         {         echo 'apc.serializer=igbinary';         echo 'session.serialize_handler=igbinary';         echo 'session.upload_progress.enabled=0';     } >> "${PHP_INI_DIR}/conf.d/docker-php-ext-igbinary.ini";         {         echo 'memory_limit=${PHP_MEMORY_LIMIT}';         echo 'upload_max_filesize=${PHP_UPLOAD_LIMIT}';         echo 'post_max_size=${PHP_UPLOAD_LIMIT}';     } > ${PHP_INI_DIR}/conf.d/limits.ini; # buildkit
# Sat, 26 Dec 2026 22:49:10 GMT
RUN set -eux;         a2enmod headers rewrite remoteip;     {         echo RemoteIPHeader X-Real-IP;         echo RemoteIPTrustedProxy 10.0.0.0/8;         echo RemoteIPTrustedProxy 172.16.0.0/12;         echo RemoteIPTrustedProxy 192.168.0.0/16;     } > ${APACHE_CONFDIR}/conf-available/remoteip.conf;     a2enconf remoteip # buildkit
# Sat, 26 Dec 2026 22:49:10 GMT
ENV APACHE_BODY_LIMIT=1073741824
# Sat, 26 Dec 2026 22:49:10 GMT
RUN set -eux;         {         echo 'LimitRequestBody ${APACHE_BODY_LIMIT}';     } > ${APACHE_CONFDIR}/conf-available/apache-limits.conf;     a2enconf apache-limits # buildkit
# Sat, 26 Dec 2026 22:49:10 GMT
RUN set -eux;         APACHE_DOCUMENT_ROOT=/var/www/html/public;     sed -ri -e "s!/var/www/html!${APACHE_DOCUMENT_ROOT}!g" ${APACHE_CONFDIR}/sites-available/*.conf;     sed -ri -e "s!/var/www/!${APACHE_DOCUMENT_ROOT}!g" ${APACHE_CONFDIR}/apache2.conf ${APACHE_CONFDIR}/conf-available/*.conf # buildkit
# Sat, 26 Dec 2026 22:49:10 GMT
COPY entrypoint.sh queue.sh cron.sh /usr/local/bin/ # buildkit
# Sat, 26 Dec 2026 22:49:10 GMT
COPY --chown=www-data:www-data env.production .env # buildkit
# Sat, 26 Dec 2026 22:49:10 GMT
WORKDIR /var/www/html
# Sat, 26 Dec 2026 22:49:10 GMT
ENV MONICA_VERSION=v6.0.0-preview.3
# Sat, 26 Dec 2026 22:49:10 GMT
LABEL org.opencontainers.image.revision=30ba3fba668a0ffcf184dbbdc113ad9a4f997f23 org.opencontainers.image.version=v6.0.0-preview.3
# Sat, 26 Dec 2026 22:49:31 GMT
RUN set -eux;         fetchDeps="         gnupg         dirmngr     ";     apt-get update;     apt-get install -y --no-install-recommends $fetchDeps;         for ext in tar.bz2 tar.bz2.asc; do         curl -fsSL -o monica-${MONICA_VERSION}.$ext "https://github.com/monicahq/monica/releases/download/${MONICA_VERSION}/monica-${MONICA_VERSION}.$ext";     done;         GPGKEY='BDAB0D0D36A00466A2964E85DE15667131EA6018';     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$GPGKEY";     gpg --batch --verify monica-${MONICA_VERSION}.tar.bz2.asc monica-${MONICA_VERSION}.tar.bz2;         tar -xf monica-${MONICA_VERSION}.tar.bz2 -C /var/www/html --strip-components=1 --no-same-owner;     chown --recursive www-data:www-data storage bootstrap/cache;     ln -s $(pwd)/storage/app/public public/storage;         gpgconf --kill all;     rm -rf "$GNUPGHOME" monica-${MONICA_VERSION}.tar.bz2 monica-${MONICA_VERSION}.tar.bz2.asc;         apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false $fetchDeps;     apt-get distclean # buildkit
# Sat, 26 Dec 2026 22:49:31 GMT
USER www-data
# Sat, 26 Dec 2026 22:49:31 GMT
ENTRYPOINT ["entrypoint.sh"]
# Sat, 26 Dec 2026 22:49:31 GMT
CMD ["apache2-foreground"]
```

-	Layers:
	-	`sha256:f125d8b13baf3a55a16153639c3289f9c3c054b56d62c9ffad887c39f55b6ce5`  
		Last Modified: Sat, 19 Dec 2026 01:16:26 GMT  
		Size: 30.0 MB (29994235 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a70d7967c5e549d87fe49c6c2c7a4c54c7c21a51eb212324134565b8ba734fdb`  
		Last Modified: Sat, 19 Dec 2026 02:22:51 GMT  
		Size: 225.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:992e420846dbeebaeda9ddd7fb268ceba396b81d9349a4ed3457d784e55cafcb`  
		Last Modified: Sat, 19 Dec 2026 02:22:53 GMT  
		Size: 92.5 MB (92530642 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:37bec94199b55f9ee08b058b88480f0abdb0cfee9ff0910756b5e25bdd228871`  
		Last Modified: Sat, 19 Dec 2026 02:22:50 GMT  
		Size: 225.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b15476d34082793330dd9a850957eee5fdb217e0f9920fb68adf90c14bd2ed77`  
		Last Modified: Sat, 19 Dec 2026 02:37:45 GMT  
		Size: 4.4 MB (4360117 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0497e644661239af0050c7b6b57851cfa5981dd7fddf2050ba931284171d9c79`  
		Last Modified: Sat, 19 Dec 2026 02:37:45 GMT  
		Size: 434.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4e3f65f31285051d40a658155a391ef2f5a92f48ab36f0b0c7725fd7cdcf1f62`  
		Last Modified: Sat, 19 Dec 2026 02:37:45 GMT  
		Size: 490.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a25b2f63584f5cb48fd0439d0f23c1a3aceb85d06d850cc3d1d0e7d837deb2f7`  
		Last Modified: Sat, 19 Dec 2026 02:37:45 GMT  
		Size: 14.8 MB (14846057 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9249aad703652f7adbb7dfde463df979fd025f99f7762ba8dae277ed16e6693`  
		Last Modified: Sat, 19 Dec 2026 02:37:46 GMT  
		Size: 489.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1e921a7ff96f72aacaa699e2eaea9e0f298035d3be60f07eb2af6c4db0f82987`  
		Last Modified: Sat, 19 Dec 2026 02:37:46 GMT  
		Size: 14.5 MB (14542677 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8d202c13837508041726b5c5d454355a4a339aaf971d1839314369eed5763ce2`  
		Last Modified: Sat, 19 Dec 2026 02:37:46 GMT  
		Size: 2.5 KB (2462 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0b2c34fdfac20c2598ca1139aa58c6dd8e21ad9f28bb998c85abd6cf0c9106fe`  
		Last Modified: Sat, 19 Dec 2026 02:37:47 GMT  
		Size: 243.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2dc1a959a78b13f13a13fe1c55a65dd0d419bba67014ea84b4ebdb97fc833bcf`  
		Last Modified: Sat, 19 Dec 2026 02:37:47 GMT  
		Size: 893.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1066dc70e7bdce2bc15ce7bea04b67007dd1e785d85ebc29ce7a67c4813ae11f`  
		Last Modified: Sat, 26 Dec 2026 22:49:51 GMT  
		Size: 19.6 MB (19647770 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a7f279a7a1550b524b37752ef8b590b9bdc612cb82e57ec1d74058c479c846c0`  
		Last Modified: Sat, 26 Dec 2026 22:49:51 GMT  
		Size: 659.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:14dd8581b2a88b162905f1b90a888cdfd9117904379540162578f7b330d0413e`  
		Last Modified: Sat, 26 Dec 2026 22:49:51 GMT  
		Size: 580.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9d0ab9ff1493e9599ee9c5440ef0692780031d80658356628ff7221b70595be8`  
		Last Modified: Sat, 26 Dec 2026 22:49:51 GMT  
		Size: 406.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b18069e9a63f569e7de40cd334f97b67ca3705c4a53c8ab1472fc72aeee0d884`  
		Last Modified: Sat, 26 Dec 2026 22:49:52 GMT  
		Size: 7.6 KB (7634 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2a49a4df0dd5e60cf3c70dc3d0d1f51c02dcf404cffdd529d4a0e069aefda383`  
		Last Modified: Sat, 26 Dec 2026 22:49:52 GMT  
		Size: 971.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0fe6506e6c5b7dbfa1bbdbc917a90ab084645e700f6faad42d64a110feaec01b`  
		Last Modified: Sat, 26 Dec 2026 22:49:52 GMT  
		Size: 431.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4afc1ade6cf1010992119c1f422117e84d47c3d670ec4b14943e96fa63bcd1c5`  
		Last Modified: Sat, 26 Dec 2026 22:49:56 GMT  
		Size: 208.7 MB (208730003 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `monica:6-apache-trixie` - unknown; unknown

```console
$ docker pull monica@sha256:c55b0f4135a293188f760d6e19c3a97f1ee17cc412b924c991af9e3076bfbc0a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **66.8 KB (66799 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:68c5e3f7cefa559538a03fe962cb7a7805391e432c0dc320fbfa60650324b09f`

```dockerfile
```

-	Layers:
	-	`sha256:f8581976a9786e4254b6ded3e26e2926e87e55f3eeae89cd6f6b6a509998071e`  
		Last Modified: Sat, 26 Dec 2026 22:49:51 GMT  
		Size: 66.8 KB (66799 bytes)  
		MIME: application/vnd.in-toto+json
