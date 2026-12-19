## `monica:6-apache-trixie`

```console
$ docker pull monica@sha256:c0e11fa4f57bc41332de1731492e2dc275db5aab858ca5f76f8f0d913d3cc607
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
$ docker pull monica@sha256:a795727d27e6f80dea0ddc62c4ccc912ca0fd280e22fa1ef88f375cedc2cb839
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **235.0 MB (235007322 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b9797025a4d6a61dbb2859773482b74f8da4413a2c43959020a31713699f5080`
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
# Sat, 19 Dec 2026 03:39:59 GMT
LABEL org.opencontainers.image.authors=Alexis Saettler <alexis@saettler.org> org.opencontainers.image.title=MonicaHQ, the Personal Relationship Manager org.opencontainers.image.description=This is MonicaHQ, your personal memory! MonicaHQ is like a CRM but for the friends, family, and acquaintances around you. org.opencontainers.image.url=https://monicahq.com org.opencontainers.image.source=https://github.com/monicahq/docker org.opencontainers.image.vendor=Monica
# Sat, 19 Dec 2026 03:39:59 GMT
RUN set -eux;         savedAptMark="$(apt-mark showmanual)";         apt-get update;     apt-get install -y --no-install-recommends         libcurl4-openssl-dev         libfreetype6-dev         libgmp-dev         libicu-dev         libjpeg62-turbo-dev         liblz4-dev         libmemcached-dev         libpng-dev         libpq-dev         libssl-dev         libtool         libwebp-dev         libxml2-dev         libzip-dev         unzip     ;         debMultiarch="$(dpkg-architecture --query DEB_BUILD_MULTIARCH)";     if [ ! -e /usr/include/gmp.h ]; then ln -s /usr/include/$debMultiarch/gmp.h /usr/include/gmp.h; fi;    docker-php-ext-configure intl;     docker-php-ext-configure gd --with-jpeg --with-freetype --with-webp;     docker-php-ext-configure gmp;     docker-php-ext-install -j$(nproc)         bcmath         intl         gd         gmp         mysqli         pdo_mysql         pdo_pgsql         soap         zip     ; 	curl -fsSL https://github.com/php/pie/releases/download/1.6.4/pie.phar -o /tmp/pie.phar; 	echo '16e87b4e3870dc3045690afaf0b6833dab4af23b418cebd121aedb96ffe1946d /tmp/pie.phar' | sha256sum --strict --check -;         php /tmp/pie.phar install --no-cache         apcu/apcu:5.1.28         php-memcached/php-memcached:3.4.0         phpredis/phpredis:6.3.0         --enable-redis-zstd --enable-redis-lz4 --with-liblz4=/usr     ;     rm -f /tmp/pie.phar;     docker-php-ext-enable         apcu         memcached         redis     ;         apt-mark auto '.*' > /dev/null;     apt-mark manual $savedAptMark;     ldd "$(php -r 'echo ini_get("extension_dir");')"/*.so 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }'         | sort -u         | xargs -r dpkg-query --search         | cut -d: -f1         | sort -u         | xargs -rt apt-mark manual;         apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false;     apt-get distclean # buildkit
# Sat, 19 Dec 2026 03:39:59 GMT
ENV PHP_OPCACHE_VALIDATE_TIMESTAMPS=0 PHP_OPCACHE_MAX_ACCELERATED_FILES=20000 PHP_OPCACHE_MEMORY_CONSUMPTION=192 PHP_OPCACHE_MAX_WASTED_PERCENTAGE=10
# Sat, 19 Dec 2026 03:39:59 GMT
ENV PHP_MEMORY_LIMIT=512M PHP_UPLOAD_LIMIT=512M
# Sat, 19 Dec 2026 03:40:00 GMT
RUN set -eux;         {         echo '[opcache]';         echo 'opcache.enable=1';         echo 'opcache.revalidate_freq=0';         echo 'opcache.validate_timestamps=${PHP_OPCACHE_VALIDATE_TIMESTAMPS}';         echo 'opcache.max_accelerated_files=${PHP_OPCACHE_MAX_ACCELERATED_FILES}';         echo 'opcache.memory_consumption=${PHP_OPCACHE_MEMORY_CONSUMPTION}';         echo 'opcache.max_wasted_percentage=${PHP_OPCACHE_MAX_WASTED_PERCENTAGE}';         echo 'opcache.interned_strings_buffer=16';         echo 'opcache.fast_shutdown=1';     } > ${PHP_INI_DIR}/conf.d/opcache-recommended.ini;         echo 'apc.enable_cli=1' >> ${PHP_INI_DIR}/conf.d/docker-php-ext-apcu.ini;         {         echo 'memory_limit=${PHP_MEMORY_LIMIT}';         echo 'upload_max_filesize=${PHP_UPLOAD_LIMIT}';         echo 'post_max_size=${PHP_UPLOAD_LIMIT}';     } > ${PHP_INI_DIR}/conf.d/limits.ini; # buildkit
# Sat, 19 Dec 2026 03:40:00 GMT
RUN set -eux;         a2enmod headers rewrite remoteip;     {         echo RemoteIPHeader X-Real-IP;         echo RemoteIPTrustedProxy 10.0.0.0/8;         echo RemoteIPTrustedProxy 172.16.0.0/12;         echo RemoteIPTrustedProxy 192.168.0.0/16;     } > ${APACHE_CONFDIR}/conf-available/remoteip.conf;     a2enconf remoteip # buildkit
# Sat, 19 Dec 2026 03:40:00 GMT
ENV APACHE_BODY_LIMIT=1073741824
# Sat, 19 Dec 2026 03:40:00 GMT
RUN set -eux;         {         echo 'LimitRequestBody ${APACHE_BODY_LIMIT}';     } > ${APACHE_CONFDIR}/conf-available/apache-limits.conf;     a2enconf apache-limits # buildkit
# Sat, 19 Dec 2026 03:40:00 GMT
RUN set -eux;         APACHE_DOCUMENT_ROOT=/var/www/html/public;     sed -ri -e "s!/var/www/html!${APACHE_DOCUMENT_ROOT}!g" ${APACHE_CONFDIR}/sites-available/*.conf;     sed -ri -e "s!/var/www/!${APACHE_DOCUMENT_ROOT}!g" ${APACHE_CONFDIR}/apache2.conf ${APACHE_CONFDIR}/conf-available/*.conf # buildkit
# Sat, 19 Dec 2026 03:40:00 GMT
COPY entrypoint.sh queue.sh cron.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 03:40:00 GMT
COPY --chown=www-data:www-data env.production .env # buildkit
# Sat, 19 Dec 2026 03:40:00 GMT
WORKDIR /var/www/html
# Sat, 19 Dec 2026 03:40:00 GMT
ENV MONICA_VERSION=v6.0.0-preview.2
# Sat, 19 Dec 2026 03:40:00 GMT
LABEL org.opencontainers.image.revision=1ee9cabc506de8192280ed9bd4e738955c49aa8f org.opencontainers.image.version=v6.0.0-preview.2
# Sat, 19 Dec 2026 03:40:12 GMT
RUN set -eux;         fetchDeps="         gnupg         dirmngr     ";     apt-get update;     apt-get install -y --no-install-recommends $fetchDeps;         for ext in tar.bz2 tar.bz2.asc; do         curl -fsSL -o monica-${MONICA_VERSION}.$ext "https://github.com/monicahq/monica/releases/download/${MONICA_VERSION}/monica-${MONICA_VERSION}.$ext";     done;         GPGKEY='BDAB0D0D36A00466A2964E85DE15667131EA6018';     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$GPGKEY";     gpg --batch --verify monica-${MONICA_VERSION}.tar.bz2.asc monica-${MONICA_VERSION}.tar.bz2;         tar -xf monica-${MONICA_VERSION}.tar.bz2 -C /var/www/html --strip-components=1 --no-same-owner;     chown --recursive www-data:www-data storage bootstrap/cache;     ln -s $(pwd)/storage/app/public public/storage;         gpgconf --kill all;     rm -rf "$GNUPGHOME" monica-${MONICA_VERSION}.tar.bz2 monica-${MONICA_VERSION}.tar.bz2.asc;         apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false $fetchDeps;     apt-get distclean # buildkit
# Sat, 19 Dec 2026 03:40:12 GMT
USER www-data
# Sat, 19 Dec 2026 03:40:12 GMT
ENTRYPOINT ["entrypoint.sh"]
# Sat, 19 Dec 2026 03:40:12 GMT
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
	-	`sha256:fc68b902fe5da76017f3853972fd19316c9c85f28724dea4c482cabbc1f84c95`  
		Last Modified: Sat, 19 Dec 2026 03:40:22 GMT  
		Size: 19.4 MB (19373847 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4704446a72dd6ae62a9ff3098ad34bb09dcfe02a1c2298b6617bf158b2710e9a`  
		Last Modified: Sat, 19 Dec 2026 03:40:21 GMT  
		Size: 588.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2d8a7873a9574438368a7bc694d24d321ad0c1dd5fab38f671aff55fa9a2562c`  
		Last Modified: Sat, 19 Dec 2026 03:40:21 GMT  
		Size: 572.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3de5c8fb7887800825c18be2441a21db64df259ad156c8090bdb825774e6e228`  
		Last Modified: Sat, 19 Dec 2026 03:40:21 GMT  
		Size: 398.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0ad7038b99d5bdd06657b1a9d020ecc91a12bc42f3a7d2d33d1b908a094537b8`  
		Last Modified: Sat, 19 Dec 2026 03:40:22 GMT  
		Size: 7.6 KB (7635 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b10b68c2b86e9eb361c2120d87e5b280929d7bdf3fd9a420070f15b295f371bc`  
		Last Modified: Sat, 19 Dec 2026 03:40:22 GMT  
		Size: 1.4 KB (1446 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9a1657942c3b9d9b2f7d996ec4e2105524336e97516309815633ffb0ca94cce1`  
		Last Modified: Sat, 19 Dec 2026 03:40:22 GMT  
		Size: 428.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1e6ed711ebd659de9e38cc8393326e1354d32e8cd557643435ef61e97dd03d50`  
		Last Modified: Sat, 19 Dec 2026 03:40:24 GMT  
		Size: 33.5 MB (33506254 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `monica:6-apache-trixie` - unknown; unknown

```console
$ docker pull monica@sha256:1d1935c68f96ff68e9b844e9f017b7d9569effb3bf65c40b47d55302a1a1d5fc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **65.6 KB (65641 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:84ab0ae91c51133dae6c42cf3305f1263dc7682e22b6a7f3d59ce93ec5a1f91c`

```dockerfile
```

-	Layers:
	-	`sha256:2692793901ee8faee5a7d5b90b3d9c18aedbb8e5c2b6b9139427c35e2014ed81`  
		Last Modified: Sat, 19 Dec 2026 03:40:21 GMT  
		Size: 65.6 KB (65641 bytes)  
		MIME: application/vnd.in-toto+json

### `monica:6-apache-trixie` - linux; arm variant v5

```console
$ docker pull monica@sha256:de3d57212758e1088fa8f98500bd5641227ee13b4a7e1d057154002dca87eae8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **207.5 MB (207483639 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8cd69aa6e91d163957d52eedb3dfd7a40352f924dd26a7309e1e21ac18e72b55`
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
# Sat, 19 Dec 2026 04:17:50 GMT
LABEL org.opencontainers.image.authors=Alexis Saettler <alexis@saettler.org> org.opencontainers.image.title=MonicaHQ, the Personal Relationship Manager org.opencontainers.image.description=This is MonicaHQ, your personal memory! MonicaHQ is like a CRM but for the friends, family, and acquaintances around you. org.opencontainers.image.url=https://monicahq.com org.opencontainers.image.source=https://github.com/monicahq/docker org.opencontainers.image.vendor=Monica
# Sat, 19 Dec 2026 04:17:50 GMT
RUN set -eux;         savedAptMark="$(apt-mark showmanual)";         apt-get update;     apt-get install -y --no-install-recommends         libcurl4-openssl-dev         libfreetype6-dev         libgmp-dev         libicu-dev         libjpeg62-turbo-dev         liblz4-dev         libmemcached-dev         libpng-dev         libpq-dev         libssl-dev         libtool         libwebp-dev         libxml2-dev         libzip-dev         unzip     ;         debMultiarch="$(dpkg-architecture --query DEB_BUILD_MULTIARCH)";     if [ ! -e /usr/include/gmp.h ]; then ln -s /usr/include/$debMultiarch/gmp.h /usr/include/gmp.h; fi;    docker-php-ext-configure intl;     docker-php-ext-configure gd --with-jpeg --with-freetype --with-webp;     docker-php-ext-configure gmp;     docker-php-ext-install -j$(nproc)         bcmath         intl         gd         gmp         mysqli         pdo_mysql         pdo_pgsql         soap         zip     ; 	curl -fsSL https://github.com/php/pie/releases/download/1.6.4/pie.phar -o /tmp/pie.phar; 	echo '16e87b4e3870dc3045690afaf0b6833dab4af23b418cebd121aedb96ffe1946d /tmp/pie.phar' | sha256sum --strict --check -;         php /tmp/pie.phar install --no-cache         apcu/apcu:5.1.28         php-memcached/php-memcached:3.4.0         phpredis/phpredis:6.3.0         --enable-redis-zstd --enable-redis-lz4 --with-liblz4=/usr     ;     rm -f /tmp/pie.phar;     docker-php-ext-enable         apcu         memcached         redis     ;         apt-mark auto '.*' > /dev/null;     apt-mark manual $savedAptMark;     ldd "$(php -r 'echo ini_get("extension_dir");')"/*.so 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }'         | sort -u         | xargs -r dpkg-query --search         | cut -d: -f1         | sort -u         | xargs -rt apt-mark manual;         apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false;     apt-get distclean # buildkit
# Sat, 19 Dec 2026 04:17:50 GMT
ENV PHP_OPCACHE_VALIDATE_TIMESTAMPS=0 PHP_OPCACHE_MAX_ACCELERATED_FILES=20000 PHP_OPCACHE_MEMORY_CONSUMPTION=192 PHP_OPCACHE_MAX_WASTED_PERCENTAGE=10
# Sat, 19 Dec 2026 04:17:50 GMT
ENV PHP_MEMORY_LIMIT=512M PHP_UPLOAD_LIMIT=512M
# Sat, 19 Dec 2026 04:17:50 GMT
RUN set -eux;         {         echo '[opcache]';         echo 'opcache.enable=1';         echo 'opcache.revalidate_freq=0';         echo 'opcache.validate_timestamps=${PHP_OPCACHE_VALIDATE_TIMESTAMPS}';         echo 'opcache.max_accelerated_files=${PHP_OPCACHE_MAX_ACCELERATED_FILES}';         echo 'opcache.memory_consumption=${PHP_OPCACHE_MEMORY_CONSUMPTION}';         echo 'opcache.max_wasted_percentage=${PHP_OPCACHE_MAX_WASTED_PERCENTAGE}';         echo 'opcache.interned_strings_buffer=16';         echo 'opcache.fast_shutdown=1';     } > ${PHP_INI_DIR}/conf.d/opcache-recommended.ini;         echo 'apc.enable_cli=1' >> ${PHP_INI_DIR}/conf.d/docker-php-ext-apcu.ini;         {         echo 'memory_limit=${PHP_MEMORY_LIMIT}';         echo 'upload_max_filesize=${PHP_UPLOAD_LIMIT}';         echo 'post_max_size=${PHP_UPLOAD_LIMIT}';     } > ${PHP_INI_DIR}/conf.d/limits.ini; # buildkit
# Sat, 19 Dec 2026 04:17:50 GMT
RUN set -eux;         a2enmod headers rewrite remoteip;     {         echo RemoteIPHeader X-Real-IP;         echo RemoteIPTrustedProxy 10.0.0.0/8;         echo RemoteIPTrustedProxy 172.16.0.0/12;         echo RemoteIPTrustedProxy 192.168.0.0/16;     } > ${APACHE_CONFDIR}/conf-available/remoteip.conf;     a2enconf remoteip # buildkit
# Sat, 19 Dec 2026 04:17:50 GMT
ENV APACHE_BODY_LIMIT=1073741824
# Sat, 19 Dec 2026 04:17:51 GMT
RUN set -eux;         {         echo 'LimitRequestBody ${APACHE_BODY_LIMIT}';     } > ${APACHE_CONFDIR}/conf-available/apache-limits.conf;     a2enconf apache-limits # buildkit
# Sat, 19 Dec 2026 04:17:51 GMT
RUN set -eux;         APACHE_DOCUMENT_ROOT=/var/www/html/public;     sed -ri -e "s!/var/www/html!${APACHE_DOCUMENT_ROOT}!g" ${APACHE_CONFDIR}/sites-available/*.conf;     sed -ri -e "s!/var/www/!${APACHE_DOCUMENT_ROOT}!g" ${APACHE_CONFDIR}/apache2.conf ${APACHE_CONFDIR}/conf-available/*.conf # buildkit
# Sat, 19 Dec 2026 04:17:51 GMT
COPY entrypoint.sh queue.sh cron.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 04:17:51 GMT
COPY --chown=www-data:www-data env.production .env # buildkit
# Sat, 19 Dec 2026 04:17:51 GMT
WORKDIR /var/www/html
# Sat, 19 Dec 2026 04:17:51 GMT
ENV MONICA_VERSION=v6.0.0-preview.2
# Sat, 19 Dec 2026 04:17:51 GMT
LABEL org.opencontainers.image.revision=1ee9cabc506de8192280ed9bd4e738955c49aa8f org.opencontainers.image.version=v6.0.0-preview.2
# Sat, 19 Dec 2026 04:18:10 GMT
RUN set -eux;         fetchDeps="         gnupg         dirmngr     ";     apt-get update;     apt-get install -y --no-install-recommends $fetchDeps;         for ext in tar.bz2 tar.bz2.asc; do         curl -fsSL -o monica-${MONICA_VERSION}.$ext "https://github.com/monicahq/monica/releases/download/${MONICA_VERSION}/monica-${MONICA_VERSION}.$ext";     done;         GPGKEY='BDAB0D0D36A00466A2964E85DE15667131EA6018';     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$GPGKEY";     gpg --batch --verify monica-${MONICA_VERSION}.tar.bz2.asc monica-${MONICA_VERSION}.tar.bz2;         tar -xf monica-${MONICA_VERSION}.tar.bz2 -C /var/www/html --strip-components=1 --no-same-owner;     chown --recursive www-data:www-data storage bootstrap/cache;     ln -s $(pwd)/storage/app/public public/storage;         gpgconf --kill all;     rm -rf "$GNUPGHOME" monica-${MONICA_VERSION}.tar.bz2 monica-${MONICA_VERSION}.tar.bz2.asc;         apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false $fetchDeps;     apt-get distclean # buildkit
# Sat, 19 Dec 2026 04:18:10 GMT
USER www-data
# Sat, 19 Dec 2026 04:18:10 GMT
ENTRYPOINT ["entrypoint.sh"]
# Sat, 19 Dec 2026 04:18:10 GMT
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
	-	`sha256:7e3ff655443d8c8fee4a48ba417d7088561e49e2db3a65630e52c82a57ca3c8a`  
		Last Modified: Sat, 19 Dec 2026 04:18:20 GMT  
		Size: 18.7 MB (18738065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eca388a142d788a14fa427d821c9c8bb5416148857246b72340e4c07de1b490f`  
		Last Modified: Sat, 19 Dec 2026 04:18:20 GMT  
		Size: 589.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:caa3c8b52d86dee01d6b267bd52d29a3bf699817a6a30ed76c989d458efccd92`  
		Last Modified: Sat, 19 Dec 2026 04:18:20 GMT  
		Size: 578.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1399602f17c0a9c80797598bd6ac40278931707a3b99ffc483d9fa85af4db217`  
		Last Modified: Sat, 19 Dec 2026 04:18:20 GMT  
		Size: 405.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b211707c783e89ec735988076e92b502fef797a455c96e744c6377c4a1b24786`  
		Last Modified: Sat, 19 Dec 2026 04:18:21 GMT  
		Size: 7.6 KB (7633 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6763de3adb62aa1bf9aa786d6cb465443addc013b61bc93cec0d825948d9ace8`  
		Last Modified: Sat, 19 Dec 2026 04:18:21 GMT  
		Size: 1.4 KB (1444 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c4c18907c47d16e328a2692cf348b43828c713eff763aca1c2114229523be903`  
		Last Modified: Sat, 19 Dec 2026 04:18:21 GMT  
		Size: 431.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cfe89242839f4dfbcba3980ac788ea3eb88c78e959cca14dec57eb5fc3f8b14d`  
		Last Modified: Sat, 19 Dec 2026 04:18:22 GMT  
		Size: 33.5 MB (33504062 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `monica:6-apache-trixie` - unknown; unknown

```console
$ docker pull monica@sha256:d325a599e748d53d74bcbf689193448a0094b00219de527d5e81c895ae64ade2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **65.8 KB (65808 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:77f93f8fad5012e5311f204c411d38485a2c5bcea6b01f06272bf1dd9e483440`

```dockerfile
```

-	Layers:
	-	`sha256:e35ea6209857177bfafb377d6b23dd5ac24606c58373f364cf378c45f2e4db57`  
		Last Modified: Sat, 19 Dec 2026 04:18:19 GMT  
		Size: 65.8 KB (65808 bytes)  
		MIME: application/vnd.in-toto+json

### `monica:6-apache-trixie` - linux; arm variant v7

```console
$ docker pull monica@sha256:943030bc68fb0741a264d9692454b7f58edf62a021b950fcd7897c62ac8252b8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **195.8 MB (195796475 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5e37e6fc9086434ef9d71a35d2e1b470d5e34dc3a8c83d7e1d37229f256d49dd`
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
# Sat, 19 Dec 2026 04:40:11 GMT
LABEL org.opencontainers.image.authors=Alexis Saettler <alexis@saettler.org> org.opencontainers.image.title=MonicaHQ, the Personal Relationship Manager org.opencontainers.image.description=This is MonicaHQ, your personal memory! MonicaHQ is like a CRM but for the friends, family, and acquaintances around you. org.opencontainers.image.url=https://monicahq.com org.opencontainers.image.source=https://github.com/monicahq/docker org.opencontainers.image.vendor=Monica
# Sat, 19 Dec 2026 04:40:11 GMT
RUN set -eux;         savedAptMark="$(apt-mark showmanual)";         apt-get update;     apt-get install -y --no-install-recommends         libcurl4-openssl-dev         libfreetype6-dev         libgmp-dev         libicu-dev         libjpeg62-turbo-dev         liblz4-dev         libmemcached-dev         libpng-dev         libpq-dev         libssl-dev         libtool         libwebp-dev         libxml2-dev         libzip-dev         unzip     ;         debMultiarch="$(dpkg-architecture --query DEB_BUILD_MULTIARCH)";     if [ ! -e /usr/include/gmp.h ]; then ln -s /usr/include/$debMultiarch/gmp.h /usr/include/gmp.h; fi;    docker-php-ext-configure intl;     docker-php-ext-configure gd --with-jpeg --with-freetype --with-webp;     docker-php-ext-configure gmp;     docker-php-ext-install -j$(nproc)         bcmath         intl         gd         gmp         mysqli         pdo_mysql         pdo_pgsql         soap         zip     ; 	curl -fsSL https://github.com/php/pie/releases/download/1.6.4/pie.phar -o /tmp/pie.phar; 	echo '16e87b4e3870dc3045690afaf0b6833dab4af23b418cebd121aedb96ffe1946d /tmp/pie.phar' | sha256sum --strict --check -;         php /tmp/pie.phar install --no-cache         apcu/apcu:5.1.28         php-memcached/php-memcached:3.4.0         phpredis/phpredis:6.3.0         --enable-redis-zstd --enable-redis-lz4 --with-liblz4=/usr     ;     rm -f /tmp/pie.phar;     docker-php-ext-enable         apcu         memcached         redis     ;         apt-mark auto '.*' > /dev/null;     apt-mark manual $savedAptMark;     ldd "$(php -r 'echo ini_get("extension_dir");')"/*.so 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }'         | sort -u         | xargs -r dpkg-query --search         | cut -d: -f1         | sort -u         | xargs -rt apt-mark manual;         apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false;     apt-get distclean # buildkit
# Sat, 19 Dec 2026 04:40:11 GMT
ENV PHP_OPCACHE_VALIDATE_TIMESTAMPS=0 PHP_OPCACHE_MAX_ACCELERATED_FILES=20000 PHP_OPCACHE_MEMORY_CONSUMPTION=192 PHP_OPCACHE_MAX_WASTED_PERCENTAGE=10
# Sat, 19 Dec 2026 04:40:11 GMT
ENV PHP_MEMORY_LIMIT=512M PHP_UPLOAD_LIMIT=512M
# Sat, 19 Dec 2026 04:40:11 GMT
RUN set -eux;         {         echo '[opcache]';         echo 'opcache.enable=1';         echo 'opcache.revalidate_freq=0';         echo 'opcache.validate_timestamps=${PHP_OPCACHE_VALIDATE_TIMESTAMPS}';         echo 'opcache.max_accelerated_files=${PHP_OPCACHE_MAX_ACCELERATED_FILES}';         echo 'opcache.memory_consumption=${PHP_OPCACHE_MEMORY_CONSUMPTION}';         echo 'opcache.max_wasted_percentage=${PHP_OPCACHE_MAX_WASTED_PERCENTAGE}';         echo 'opcache.interned_strings_buffer=16';         echo 'opcache.fast_shutdown=1';     } > ${PHP_INI_DIR}/conf.d/opcache-recommended.ini;         echo 'apc.enable_cli=1' >> ${PHP_INI_DIR}/conf.d/docker-php-ext-apcu.ini;         {         echo 'memory_limit=${PHP_MEMORY_LIMIT}';         echo 'upload_max_filesize=${PHP_UPLOAD_LIMIT}';         echo 'post_max_size=${PHP_UPLOAD_LIMIT}';     } > ${PHP_INI_DIR}/conf.d/limits.ini; # buildkit
# Sat, 19 Dec 2026 04:40:11 GMT
RUN set -eux;         a2enmod headers rewrite remoteip;     {         echo RemoteIPHeader X-Real-IP;         echo RemoteIPTrustedProxy 10.0.0.0/8;         echo RemoteIPTrustedProxy 172.16.0.0/12;         echo RemoteIPTrustedProxy 192.168.0.0/16;     } > ${APACHE_CONFDIR}/conf-available/remoteip.conf;     a2enconf remoteip # buildkit
# Sat, 19 Dec 2026 04:40:11 GMT
ENV APACHE_BODY_LIMIT=1073741824
# Sat, 19 Dec 2026 04:40:11 GMT
RUN set -eux;         {         echo 'LimitRequestBody ${APACHE_BODY_LIMIT}';     } > ${APACHE_CONFDIR}/conf-available/apache-limits.conf;     a2enconf apache-limits # buildkit
# Sat, 19 Dec 2026 04:40:11 GMT
RUN set -eux;         APACHE_DOCUMENT_ROOT=/var/www/html/public;     sed -ri -e "s!/var/www/html!${APACHE_DOCUMENT_ROOT}!g" ${APACHE_CONFDIR}/sites-available/*.conf;     sed -ri -e "s!/var/www/!${APACHE_DOCUMENT_ROOT}!g" ${APACHE_CONFDIR}/apache2.conf ${APACHE_CONFDIR}/conf-available/*.conf # buildkit
# Sat, 19 Dec 2026 04:40:11 GMT
COPY entrypoint.sh queue.sh cron.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 04:40:11 GMT
COPY --chown=www-data:www-data env.production .env # buildkit
# Sat, 19 Dec 2026 04:40:11 GMT
WORKDIR /var/www/html
# Sat, 19 Dec 2026 04:40:11 GMT
ENV MONICA_VERSION=v6.0.0-preview.2
# Sat, 19 Dec 2026 04:40:11 GMT
LABEL org.opencontainers.image.revision=1ee9cabc506de8192280ed9bd4e738955c49aa8f org.opencontainers.image.version=v6.0.0-preview.2
# Sat, 19 Dec 2026 04:40:28 GMT
RUN set -eux;         fetchDeps="         gnupg         dirmngr     ";     apt-get update;     apt-get install -y --no-install-recommends $fetchDeps;         for ext in tar.bz2 tar.bz2.asc; do         curl -fsSL -o monica-${MONICA_VERSION}.$ext "https://github.com/monicahq/monica/releases/download/${MONICA_VERSION}/monica-${MONICA_VERSION}.$ext";     done;         GPGKEY='BDAB0D0D36A00466A2964E85DE15667131EA6018';     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$GPGKEY";     gpg --batch --verify monica-${MONICA_VERSION}.tar.bz2.asc monica-${MONICA_VERSION}.tar.bz2;         tar -xf monica-${MONICA_VERSION}.tar.bz2 -C /var/www/html --strip-components=1 --no-same-owner;     chown --recursive www-data:www-data storage bootstrap/cache;     ln -s $(pwd)/storage/app/public public/storage;         gpgconf --kill all;     rm -rf "$GNUPGHOME" monica-${MONICA_VERSION}.tar.bz2 monica-${MONICA_VERSION}.tar.bz2.asc;         apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false $fetchDeps;     apt-get distclean # buildkit
# Sat, 19 Dec 2026 04:40:28 GMT
USER www-data
# Sat, 19 Dec 2026 04:40:28 GMT
ENTRYPOINT ["entrypoint.sh"]
# Sat, 19 Dec 2026 04:40:28 GMT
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
	-	`sha256:9732f6da1e7136d8feb177b64a2f35d916eff93fce586be4f20409b9403a0842`  
		Last Modified: Sat, 19 Dec 2026 04:40:38 GMT  
		Size: 18.4 MB (18384527 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7707240e68a998876f2948d088af2418c3294b4de16e7dc6428c0f1e08ed3682`  
		Last Modified: Sat, 19 Dec 2026 04:40:37 GMT  
		Size: 584.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c427eacefc7a11dd61de030a8dc5ef58af64e5a9ffce96bba4b57685ee1d3f5d`  
		Last Modified: Sat, 19 Dec 2026 04:40:38 GMT  
		Size: 575.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c5f2b1175579deeb1b950ec740625364443442e09ef5c85d4043b08754450976`  
		Last Modified: Sat, 19 Dec 2026 04:40:38 GMT  
		Size: 402.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:943ee146221f67540bfd9233d72c1ba42b9a0f9efb88a61083bde18ca7efbddb`  
		Last Modified: Sat, 19 Dec 2026 04:40:38 GMT  
		Size: 7.6 KB (7636 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3565e4b59c32584ae277778658c39e4c957b10f74df081ed5d106f7d7a07e6d6`  
		Last Modified: Sat, 19 Dec 2026 04:40:39 GMT  
		Size: 1.4 KB (1445 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:69459a52fca55d47a5984c4fd5e987a301be432f9c585a99024d482489af8d70`  
		Last Modified: Sat, 19 Dec 2026 04:40:39 GMT  
		Size: 431.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:488aa418d1b48b8da79b16de9854e99c7c019a8552700315499da48e623785cc`  
		Last Modified: Sat, 19 Dec 2026 04:40:40 GMT  
		Size: 33.5 MB (33504135 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `monica:6-apache-trixie` - unknown; unknown

```console
$ docker pull monica@sha256:a9cff5b5d8b59b3d10c984a69509ce00a9f6c42c1b054590f939b059c1eecd17
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **65.8 KB (65808 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e765209373618459000686a078d32bf9956d59461a66515f533e99aa4bdb706f`

```dockerfile
```

-	Layers:
	-	`sha256:96f35a3a4713b5235f9c090a533db0ef90f89f3c3448d64c5219a6273b18872b`  
		Last Modified: Sat, 19 Dec 2026 04:40:37 GMT  
		Size: 65.8 KB (65808 bytes)  
		MIME: application/vnd.in-toto+json

### `monica:6-apache-trixie` - linux; arm64 variant v8

```console
$ docker pull monica@sha256:e67c96afd5290ba58afdc27377a9baaa39671b1eea0d44e20abca6150b9df84e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **227.2 MB (227207203 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ae56609cadb475cd9f4d6e72210f47f02744eb5ee9888dc92de50b354ab4bbb8`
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
# Sat, 19 Dec 2026 03:52:42 GMT
LABEL org.opencontainers.image.authors=Alexis Saettler <alexis@saettler.org> org.opencontainers.image.title=MonicaHQ, the Personal Relationship Manager org.opencontainers.image.description=This is MonicaHQ, your personal memory! MonicaHQ is like a CRM but for the friends, family, and acquaintances around you. org.opencontainers.image.url=https://monicahq.com org.opencontainers.image.source=https://github.com/monicahq/docker org.opencontainers.image.vendor=Monica
# Sat, 19 Dec 2026 03:52:42 GMT
RUN set -eux;         savedAptMark="$(apt-mark showmanual)";         apt-get update;     apt-get install -y --no-install-recommends         libcurl4-openssl-dev         libfreetype6-dev         libgmp-dev         libicu-dev         libjpeg62-turbo-dev         liblz4-dev         libmemcached-dev         libpng-dev         libpq-dev         libssl-dev         libtool         libwebp-dev         libxml2-dev         libzip-dev         unzip     ;         debMultiarch="$(dpkg-architecture --query DEB_BUILD_MULTIARCH)";     if [ ! -e /usr/include/gmp.h ]; then ln -s /usr/include/$debMultiarch/gmp.h /usr/include/gmp.h; fi;    docker-php-ext-configure intl;     docker-php-ext-configure gd --with-jpeg --with-freetype --with-webp;     docker-php-ext-configure gmp;     docker-php-ext-install -j$(nproc)         bcmath         intl         gd         gmp         mysqli         pdo_mysql         pdo_pgsql         soap         zip     ; 	curl -fsSL https://github.com/php/pie/releases/download/1.6.4/pie.phar -o /tmp/pie.phar; 	echo '16e87b4e3870dc3045690afaf0b6833dab4af23b418cebd121aedb96ffe1946d /tmp/pie.phar' | sha256sum --strict --check -;         php /tmp/pie.phar install --no-cache         apcu/apcu:5.1.28         php-memcached/php-memcached:3.4.0         phpredis/phpredis:6.3.0         --enable-redis-zstd --enable-redis-lz4 --with-liblz4=/usr     ;     rm -f /tmp/pie.phar;     docker-php-ext-enable         apcu         memcached         redis     ;         apt-mark auto '.*' > /dev/null;     apt-mark manual $savedAptMark;     ldd "$(php -r 'echo ini_get("extension_dir");')"/*.so 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }'         | sort -u         | xargs -r dpkg-query --search         | cut -d: -f1         | sort -u         | xargs -rt apt-mark manual;         apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false;     apt-get distclean # buildkit
# Sat, 19 Dec 2026 03:52:42 GMT
ENV PHP_OPCACHE_VALIDATE_TIMESTAMPS=0 PHP_OPCACHE_MAX_ACCELERATED_FILES=20000 PHP_OPCACHE_MEMORY_CONSUMPTION=192 PHP_OPCACHE_MAX_WASTED_PERCENTAGE=10
# Sat, 19 Dec 2026 03:52:42 GMT
ENV PHP_MEMORY_LIMIT=512M PHP_UPLOAD_LIMIT=512M
# Sat, 19 Dec 2026 03:52:42 GMT
RUN set -eux;         {         echo '[opcache]';         echo 'opcache.enable=1';         echo 'opcache.revalidate_freq=0';         echo 'opcache.validate_timestamps=${PHP_OPCACHE_VALIDATE_TIMESTAMPS}';         echo 'opcache.max_accelerated_files=${PHP_OPCACHE_MAX_ACCELERATED_FILES}';         echo 'opcache.memory_consumption=${PHP_OPCACHE_MEMORY_CONSUMPTION}';         echo 'opcache.max_wasted_percentage=${PHP_OPCACHE_MAX_WASTED_PERCENTAGE}';         echo 'opcache.interned_strings_buffer=16';         echo 'opcache.fast_shutdown=1';     } > ${PHP_INI_DIR}/conf.d/opcache-recommended.ini;         echo 'apc.enable_cli=1' >> ${PHP_INI_DIR}/conf.d/docker-php-ext-apcu.ini;         {         echo 'memory_limit=${PHP_MEMORY_LIMIT}';         echo 'upload_max_filesize=${PHP_UPLOAD_LIMIT}';         echo 'post_max_size=${PHP_UPLOAD_LIMIT}';     } > ${PHP_INI_DIR}/conf.d/limits.ini; # buildkit
# Sat, 19 Dec 2026 03:52:42 GMT
RUN set -eux;         a2enmod headers rewrite remoteip;     {         echo RemoteIPHeader X-Real-IP;         echo RemoteIPTrustedProxy 10.0.0.0/8;         echo RemoteIPTrustedProxy 172.16.0.0/12;         echo RemoteIPTrustedProxy 192.168.0.0/16;     } > ${APACHE_CONFDIR}/conf-available/remoteip.conf;     a2enconf remoteip # buildkit
# Sat, 19 Dec 2026 03:52:42 GMT
ENV APACHE_BODY_LIMIT=1073741824
# Sat, 19 Dec 2026 03:52:42 GMT
RUN set -eux;         {         echo 'LimitRequestBody ${APACHE_BODY_LIMIT}';     } > ${APACHE_CONFDIR}/conf-available/apache-limits.conf;     a2enconf apache-limits # buildkit
# Sat, 19 Dec 2026 03:52:42 GMT
RUN set -eux;         APACHE_DOCUMENT_ROOT=/var/www/html/public;     sed -ri -e "s!/var/www/html!${APACHE_DOCUMENT_ROOT}!g" ${APACHE_CONFDIR}/sites-available/*.conf;     sed -ri -e "s!/var/www/!${APACHE_DOCUMENT_ROOT}!g" ${APACHE_CONFDIR}/apache2.conf ${APACHE_CONFDIR}/conf-available/*.conf # buildkit
# Sat, 19 Dec 2026 03:52:42 GMT
COPY entrypoint.sh queue.sh cron.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 03:52:42 GMT
COPY --chown=www-data:www-data env.production .env # buildkit
# Sat, 19 Dec 2026 03:52:42 GMT
WORKDIR /var/www/html
# Sat, 19 Dec 2026 03:52:42 GMT
ENV MONICA_VERSION=v6.0.0-preview.2
# Sat, 19 Dec 2026 03:52:42 GMT
LABEL org.opencontainers.image.revision=1ee9cabc506de8192280ed9bd4e738955c49aa8f org.opencontainers.image.version=v6.0.0-preview.2
# Sat, 19 Dec 2026 03:52:56 GMT
RUN set -eux;         fetchDeps="         gnupg         dirmngr     ";     apt-get update;     apt-get install -y --no-install-recommends $fetchDeps;         for ext in tar.bz2 tar.bz2.asc; do         curl -fsSL -o monica-${MONICA_VERSION}.$ext "https://github.com/monicahq/monica/releases/download/${MONICA_VERSION}/monica-${MONICA_VERSION}.$ext";     done;         GPGKEY='BDAB0D0D36A00466A2964E85DE15667131EA6018';     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$GPGKEY";     gpg --batch --verify monica-${MONICA_VERSION}.tar.bz2.asc monica-${MONICA_VERSION}.tar.bz2;         tar -xf monica-${MONICA_VERSION}.tar.bz2 -C /var/www/html --strip-components=1 --no-same-owner;     chown --recursive www-data:www-data storage bootstrap/cache;     ln -s $(pwd)/storage/app/public public/storage;         gpgconf --kill all;     rm -rf "$GNUPGHOME" monica-${MONICA_VERSION}.tar.bz2 monica-${MONICA_VERSION}.tar.bz2.asc;         apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false $fetchDeps;     apt-get distclean # buildkit
# Sat, 19 Dec 2026 03:52:56 GMT
USER www-data
# Sat, 19 Dec 2026 03:52:56 GMT
ENTRYPOINT ["entrypoint.sh"]
# Sat, 19 Dec 2026 03:52:56 GMT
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
	-	`sha256:32103bc319e9989f2a8fb90186917c640ccfceb3353aca82aa2bce7a516dc43f`  
		Last Modified: Sat, 19 Dec 2026 03:53:07 GMT  
		Size: 19.2 MB (19234881 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f99d521d372f82232e8e3e3967c7743516bb203ea33596ef4657676b9b7adb4e`  
		Last Modified: Sat, 19 Dec 2026 03:53:06 GMT  
		Size: 590.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7819e7cd7ad52644dfd6ee7ecc8a3bccc1e33b3ad34c7ee52914058d9ab43253`  
		Last Modified: Sat, 19 Dec 2026 03:53:06 GMT  
		Size: 576.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6ce015bf1eab55fb9f6f3c44343de783a3fe1f2f4ca322f8796c6662b1dca952`  
		Last Modified: Sat, 19 Dec 2026 03:53:06 GMT  
		Size: 402.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ab07ba477e0c25f6a5e55cca42a5584c9ebce31f19c2ffe0266006c50ffb3c95`  
		Last Modified: Sat, 19 Dec 2026 03:53:07 GMT  
		Size: 7.6 KB (7634 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dd6419bcf81dd9250e480d9d195023006e2cc29f815ba4bdc83426c46f7a9b33`  
		Last Modified: Sat, 19 Dec 2026 03:53:07 GMT  
		Size: 1.4 KB (1446 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8473665adf5846ae128eebc942970981a9cbb3e3d9f55231a6503b1b7cf6f934`  
		Last Modified: Sat, 19 Dec 2026 03:53:07 GMT  
		Size: 430.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fbd8dfa1e86c002edbc9eb74840f383d994a6320c5093f57f35989334f764567`  
		Last Modified: Sat, 19 Dec 2026 03:53:09 GMT  
		Size: 33.5 MB (33505747 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `monica:6-apache-trixie` - unknown; unknown

```console
$ docker pull monica@sha256:df80291c70ff1b07515f698ecd87f8dd4f9db33558125cf93e0efab49491c01f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **65.9 KB (65868 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:13f8932fbd52246459fded18698ef3f4dee517ed1c9c2e4e1be9cd139c3170f0`

```dockerfile
```

-	Layers:
	-	`sha256:21f18e9a8c439a500b9966e8f38f09cd5c6b36d281ede0849e572aedb3c1920e`  
		Last Modified: Sat, 19 Dec 2026 03:53:06 GMT  
		Size: 65.9 KB (65868 bytes)  
		MIME: application/vnd.in-toto+json

### `monica:6-apache-trixie` - linux; 386

```console
$ docker pull monica@sha256:992bd44c7d8af428ccc7eebb4e3391bce8b90213f3642233d056da8e2b032849
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **235.7 MB (235739741 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6be105eba0ee5257a9b995bc25607620407c9c0dbcf7271cefd3d44077240d85`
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
# Sat, 19 Dec 2026 03:37:00 GMT
LABEL org.opencontainers.image.authors=Alexis Saettler <alexis@saettler.org> org.opencontainers.image.title=MonicaHQ, the Personal Relationship Manager org.opencontainers.image.description=This is MonicaHQ, your personal memory! MonicaHQ is like a CRM but for the friends, family, and acquaintances around you. org.opencontainers.image.url=https://monicahq.com org.opencontainers.image.source=https://github.com/monicahq/docker org.opencontainers.image.vendor=Monica
# Sat, 19 Dec 2026 03:37:00 GMT
RUN set -eux;         savedAptMark="$(apt-mark showmanual)";         apt-get update;     apt-get install -y --no-install-recommends         libcurl4-openssl-dev         libfreetype6-dev         libgmp-dev         libicu-dev         libjpeg62-turbo-dev         liblz4-dev         libmemcached-dev         libpng-dev         libpq-dev         libssl-dev         libtool         libwebp-dev         libxml2-dev         libzip-dev         unzip     ;         debMultiarch="$(dpkg-architecture --query DEB_BUILD_MULTIARCH)";     if [ ! -e /usr/include/gmp.h ]; then ln -s /usr/include/$debMultiarch/gmp.h /usr/include/gmp.h; fi;    docker-php-ext-configure intl;     docker-php-ext-configure gd --with-jpeg --with-freetype --with-webp;     docker-php-ext-configure gmp;     docker-php-ext-install -j$(nproc)         bcmath         intl         gd         gmp         mysqli         pdo_mysql         pdo_pgsql         soap         zip     ; 	curl -fsSL https://github.com/php/pie/releases/download/1.6.4/pie.phar -o /tmp/pie.phar; 	echo '16e87b4e3870dc3045690afaf0b6833dab4af23b418cebd121aedb96ffe1946d /tmp/pie.phar' | sha256sum --strict --check -;         php /tmp/pie.phar install --no-cache         apcu/apcu:5.1.28         php-memcached/php-memcached:3.4.0         phpredis/phpredis:6.3.0         --enable-redis-zstd --enable-redis-lz4 --with-liblz4=/usr     ;     rm -f /tmp/pie.phar;     docker-php-ext-enable         apcu         memcached         redis     ;         apt-mark auto '.*' > /dev/null;     apt-mark manual $savedAptMark;     ldd "$(php -r 'echo ini_get("extension_dir");')"/*.so 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }'         | sort -u         | xargs -r dpkg-query --search         | cut -d: -f1         | sort -u         | xargs -rt apt-mark manual;         apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false;     apt-get distclean # buildkit
# Sat, 19 Dec 2026 03:37:00 GMT
ENV PHP_OPCACHE_VALIDATE_TIMESTAMPS=0 PHP_OPCACHE_MAX_ACCELERATED_FILES=20000 PHP_OPCACHE_MEMORY_CONSUMPTION=192 PHP_OPCACHE_MAX_WASTED_PERCENTAGE=10
# Sat, 19 Dec 2026 03:37:00 GMT
ENV PHP_MEMORY_LIMIT=512M PHP_UPLOAD_LIMIT=512M
# Sat, 19 Dec 2026 03:37:01 GMT
RUN set -eux;         {         echo '[opcache]';         echo 'opcache.enable=1';         echo 'opcache.revalidate_freq=0';         echo 'opcache.validate_timestamps=${PHP_OPCACHE_VALIDATE_TIMESTAMPS}';         echo 'opcache.max_accelerated_files=${PHP_OPCACHE_MAX_ACCELERATED_FILES}';         echo 'opcache.memory_consumption=${PHP_OPCACHE_MEMORY_CONSUMPTION}';         echo 'opcache.max_wasted_percentage=${PHP_OPCACHE_MAX_WASTED_PERCENTAGE}';         echo 'opcache.interned_strings_buffer=16';         echo 'opcache.fast_shutdown=1';     } > ${PHP_INI_DIR}/conf.d/opcache-recommended.ini;         echo 'apc.enable_cli=1' >> ${PHP_INI_DIR}/conf.d/docker-php-ext-apcu.ini;         {         echo 'memory_limit=${PHP_MEMORY_LIMIT}';         echo 'upload_max_filesize=${PHP_UPLOAD_LIMIT}';         echo 'post_max_size=${PHP_UPLOAD_LIMIT}';     } > ${PHP_INI_DIR}/conf.d/limits.ini; # buildkit
# Sat, 19 Dec 2026 03:37:01 GMT
RUN set -eux;         a2enmod headers rewrite remoteip;     {         echo RemoteIPHeader X-Real-IP;         echo RemoteIPTrustedProxy 10.0.0.0/8;         echo RemoteIPTrustedProxy 172.16.0.0/12;         echo RemoteIPTrustedProxy 192.168.0.0/16;     } > ${APACHE_CONFDIR}/conf-available/remoteip.conf;     a2enconf remoteip # buildkit
# Sat, 19 Dec 2026 03:37:01 GMT
ENV APACHE_BODY_LIMIT=1073741824
# Sat, 19 Dec 2026 03:37:01 GMT
RUN set -eux;         {         echo 'LimitRequestBody ${APACHE_BODY_LIMIT}';     } > ${APACHE_CONFDIR}/conf-available/apache-limits.conf;     a2enconf apache-limits # buildkit
# Sat, 19 Dec 2026 03:37:01 GMT
RUN set -eux;         APACHE_DOCUMENT_ROOT=/var/www/html/public;     sed -ri -e "s!/var/www/html!${APACHE_DOCUMENT_ROOT}!g" ${APACHE_CONFDIR}/sites-available/*.conf;     sed -ri -e "s!/var/www/!${APACHE_DOCUMENT_ROOT}!g" ${APACHE_CONFDIR}/apache2.conf ${APACHE_CONFDIR}/conf-available/*.conf # buildkit
# Sat, 19 Dec 2026 03:37:01 GMT
COPY entrypoint.sh queue.sh cron.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 03:37:01 GMT
COPY --chown=www-data:www-data env.production .env # buildkit
# Sat, 19 Dec 2026 03:37:01 GMT
WORKDIR /var/www/html
# Sat, 19 Dec 2026 03:37:01 GMT
ENV MONICA_VERSION=v6.0.0-preview.2
# Sat, 19 Dec 2026 03:37:01 GMT
LABEL org.opencontainers.image.revision=1ee9cabc506de8192280ed9bd4e738955c49aa8f org.opencontainers.image.version=v6.0.0-preview.2
# Sat, 19 Dec 2026 03:37:16 GMT
RUN set -eux;         fetchDeps="         gnupg         dirmngr     ";     apt-get update;     apt-get install -y --no-install-recommends $fetchDeps;         for ext in tar.bz2 tar.bz2.asc; do         curl -fsSL -o monica-${MONICA_VERSION}.$ext "https://github.com/monicahq/monica/releases/download/${MONICA_VERSION}/monica-${MONICA_VERSION}.$ext";     done;         GPGKEY='BDAB0D0D36A00466A2964E85DE15667131EA6018';     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$GPGKEY";     gpg --batch --verify monica-${MONICA_VERSION}.tar.bz2.asc monica-${MONICA_VERSION}.tar.bz2;         tar -xf monica-${MONICA_VERSION}.tar.bz2 -C /var/www/html --strip-components=1 --no-same-owner;     chown --recursive www-data:www-data storage bootstrap/cache;     ln -s $(pwd)/storage/app/public public/storage;         gpgconf --kill all;     rm -rf "$GNUPGHOME" monica-${MONICA_VERSION}.tar.bz2 monica-${MONICA_VERSION}.tar.bz2.asc;         apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false $fetchDeps;     apt-get distclean # buildkit
# Sat, 19 Dec 2026 03:37:16 GMT
USER www-data
# Sat, 19 Dec 2026 03:37:16 GMT
ENTRYPOINT ["entrypoint.sh"]
# Sat, 19 Dec 2026 03:37:16 GMT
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
	-	`sha256:36fa996330748102b68e5c44ea6fa201d4273955d11eac5c7dbf82674a7e3223`  
		Last Modified: Sat, 19 Dec 2026 03:37:26 GMT  
		Size: 19.6 MB (19611042 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fd29df1c8875c6cfb9a37479811c6c4e0c5d2adae512b66868ed1c65c03aea85`  
		Last Modified: Sat, 19 Dec 2026 03:37:25 GMT  
		Size: 588.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:37961a2e3e654e0ef5719e6de6426256bbfb43d7c05932a24e8279a626788b3a`  
		Last Modified: Sat, 19 Dec 2026 03:37:25 GMT  
		Size: 574.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:268ec4034279b0fb0baa4afc973cf93f894a7a61c40b5de6ccb4308520a72f76`  
		Last Modified: Sat, 19 Dec 2026 03:37:25 GMT  
		Size: 403.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:16f6ab9d4eff8aa7099fc1720098c64221b7f65dbe9c7f7096387d5b614b449d`  
		Last Modified: Sat, 19 Dec 2026 03:37:27 GMT  
		Size: 7.6 KB (7634 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a4993a3908fb80c690cb0ab9c3ff544c2518b44c81c3a53f30fcb29fdaa20baf`  
		Last Modified: Sat, 19 Dec 2026 03:37:27 GMT  
		Size: 1.4 KB (1445 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c3e4e6342122b3bf30254086eee29ca683721b80925f8a6dc0469e1454868429`  
		Last Modified: Sat, 19 Dec 2026 03:37:27 GMT  
		Size: 429.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b3fec978017811569bfa189947fac75001a3f7c54fd4c78022e35f0b4840f3ec`  
		Last Modified: Sat, 19 Dec 2026 03:37:28 GMT  
		Size: 33.5 MB (33505296 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `monica:6-apache-trixie` - unknown; unknown

```console
$ docker pull monica@sha256:f0b342b63efab2ec27b9f206553bead65e64e1934025d4f3b5a1d1d395df41fd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **65.6 KB (65578 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a70a2225c366d13d18f237bb23c9301991f53b410630476c4c945149a3904e2e`

```dockerfile
```

-	Layers:
	-	`sha256:06d7a88f6cdb84cdd895a9f190896c4157a126b7cbf25876a6791f947336fc11`  
		Last Modified: Sat, 19 Dec 2026 03:37:25 GMT  
		Size: 65.6 KB (65578 bytes)  
		MIME: application/vnd.in-toto+json

### `monica:6-apache-trixie` - linux; ppc64le

```console
$ docker pull monica@sha256:4dbfc49afa76f69c076d92147b945a796300176dab3126e47fb26eaf0024a01e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **231.9 MB (231918283 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:10e626ce98bbc119f903bd4630cbe7101909c669583b1411cd97ab6254961d0d`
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
# Sat, 19 Dec 2026 13:46:54 GMT
LABEL org.opencontainers.image.authors=Alexis Saettler <alexis@saettler.org> org.opencontainers.image.title=MonicaHQ, the Personal Relationship Manager org.opencontainers.image.description=This is MonicaHQ, your personal memory! MonicaHQ is like a CRM but for the friends, family, and acquaintances around you. org.opencontainers.image.url=https://monicahq.com org.opencontainers.image.source=https://github.com/monicahq/docker org.opencontainers.image.vendor=Monica
# Sat, 19 Dec 2026 13:46:54 GMT
RUN set -eux;         savedAptMark="$(apt-mark showmanual)";         apt-get update;     apt-get install -y --no-install-recommends         libcurl4-openssl-dev         libfreetype6-dev         libgmp-dev         libicu-dev         libjpeg62-turbo-dev         liblz4-dev         libmemcached-dev         libpng-dev         libpq-dev         libssl-dev         libtool         libwebp-dev         libxml2-dev         libzip-dev         unzip     ;         debMultiarch="$(dpkg-architecture --query DEB_BUILD_MULTIARCH)";     if [ ! -e /usr/include/gmp.h ]; then ln -s /usr/include/$debMultiarch/gmp.h /usr/include/gmp.h; fi;    docker-php-ext-configure intl;     docker-php-ext-configure gd --with-jpeg --with-freetype --with-webp;     docker-php-ext-configure gmp;     docker-php-ext-install -j$(nproc)         bcmath         intl         gd         gmp         mysqli         pdo_mysql         pdo_pgsql         soap         zip     ; 	curl -fsSL https://github.com/php/pie/releases/download/1.6.4/pie.phar -o /tmp/pie.phar; 	echo '16e87b4e3870dc3045690afaf0b6833dab4af23b418cebd121aedb96ffe1946d /tmp/pie.phar' | sha256sum --strict --check -;         php /tmp/pie.phar install --no-cache         apcu/apcu:5.1.28         php-memcached/php-memcached:3.4.0         phpredis/phpredis:6.3.0         --enable-redis-zstd --enable-redis-lz4 --with-liblz4=/usr     ;     rm -f /tmp/pie.phar;     docker-php-ext-enable         apcu         memcached         redis     ;         apt-mark auto '.*' > /dev/null;     apt-mark manual $savedAptMark;     ldd "$(php -r 'echo ini_get("extension_dir");')"/*.so 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }'         | sort -u         | xargs -r dpkg-query --search         | cut -d: -f1         | sort -u         | xargs -rt apt-mark manual;         apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false;     apt-get distclean # buildkit
# Sat, 19 Dec 2026 13:46:54 GMT
ENV PHP_OPCACHE_VALIDATE_TIMESTAMPS=0 PHP_OPCACHE_MAX_ACCELERATED_FILES=20000 PHP_OPCACHE_MEMORY_CONSUMPTION=192 PHP_OPCACHE_MAX_WASTED_PERCENTAGE=10
# Sat, 19 Dec 2026 13:46:54 GMT
ENV PHP_MEMORY_LIMIT=512M PHP_UPLOAD_LIMIT=512M
# Sat, 19 Dec 2026 13:46:55 GMT
RUN set -eux;         {         echo '[opcache]';         echo 'opcache.enable=1';         echo 'opcache.revalidate_freq=0';         echo 'opcache.validate_timestamps=${PHP_OPCACHE_VALIDATE_TIMESTAMPS}';         echo 'opcache.max_accelerated_files=${PHP_OPCACHE_MAX_ACCELERATED_FILES}';         echo 'opcache.memory_consumption=${PHP_OPCACHE_MEMORY_CONSUMPTION}';         echo 'opcache.max_wasted_percentage=${PHP_OPCACHE_MAX_WASTED_PERCENTAGE}';         echo 'opcache.interned_strings_buffer=16';         echo 'opcache.fast_shutdown=1';     } > ${PHP_INI_DIR}/conf.d/opcache-recommended.ini;         echo 'apc.enable_cli=1' >> ${PHP_INI_DIR}/conf.d/docker-php-ext-apcu.ini;         {         echo 'memory_limit=${PHP_MEMORY_LIMIT}';         echo 'upload_max_filesize=${PHP_UPLOAD_LIMIT}';         echo 'post_max_size=${PHP_UPLOAD_LIMIT}';     } > ${PHP_INI_DIR}/conf.d/limits.ini; # buildkit
# Sat, 19 Dec 2026 13:46:56 GMT
RUN set -eux;         a2enmod headers rewrite remoteip;     {         echo RemoteIPHeader X-Real-IP;         echo RemoteIPTrustedProxy 10.0.0.0/8;         echo RemoteIPTrustedProxy 172.16.0.0/12;         echo RemoteIPTrustedProxy 192.168.0.0/16;     } > ${APACHE_CONFDIR}/conf-available/remoteip.conf;     a2enconf remoteip # buildkit
# Sat, 19 Dec 2026 13:46:56 GMT
ENV APACHE_BODY_LIMIT=1073741824
# Sat, 19 Dec 2026 13:46:56 GMT
RUN set -eux;         {         echo 'LimitRequestBody ${APACHE_BODY_LIMIT}';     } > ${APACHE_CONFDIR}/conf-available/apache-limits.conf;     a2enconf apache-limits # buildkit
# Sat, 19 Dec 2026 13:46:56 GMT
RUN set -eux;         APACHE_DOCUMENT_ROOT=/var/www/html/public;     sed -ri -e "s!/var/www/html!${APACHE_DOCUMENT_ROOT}!g" ${APACHE_CONFDIR}/sites-available/*.conf;     sed -ri -e "s!/var/www/!${APACHE_DOCUMENT_ROOT}!g" ${APACHE_CONFDIR}/apache2.conf ${APACHE_CONFDIR}/conf-available/*.conf # buildkit
# Sat, 19 Dec 2026 13:46:57 GMT
COPY entrypoint.sh queue.sh cron.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 13:46:57 GMT
COPY --chown=www-data:www-data env.production .env # buildkit
# Sat, 19 Dec 2026 13:46:59 GMT
WORKDIR /var/www/html
# Sat, 19 Dec 2026 13:46:59 GMT
ENV MONICA_VERSION=v6.0.0-preview.2
# Sat, 19 Dec 2026 13:46:59 GMT
LABEL org.opencontainers.image.revision=1ee9cabc506de8192280ed9bd4e738955c49aa8f org.opencontainers.image.version=v6.0.0-preview.2
# Sat, 19 Dec 2026 13:47:28 GMT
RUN set -eux;         fetchDeps="         gnupg         dirmngr     ";     apt-get update;     apt-get install -y --no-install-recommends $fetchDeps;         for ext in tar.bz2 tar.bz2.asc; do         curl -fsSL -o monica-${MONICA_VERSION}.$ext "https://github.com/monicahq/monica/releases/download/${MONICA_VERSION}/monica-${MONICA_VERSION}.$ext";     done;         GPGKEY='BDAB0D0D36A00466A2964E85DE15667131EA6018';     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$GPGKEY";     gpg --batch --verify monica-${MONICA_VERSION}.tar.bz2.asc monica-${MONICA_VERSION}.tar.bz2;         tar -xf monica-${MONICA_VERSION}.tar.bz2 -C /var/www/html --strip-components=1 --no-same-owner;     chown --recursive www-data:www-data storage bootstrap/cache;     ln -s $(pwd)/storage/app/public public/storage;         gpgconf --kill all;     rm -rf "$GNUPGHOME" monica-${MONICA_VERSION}.tar.bz2 monica-${MONICA_VERSION}.tar.bz2.asc;         apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false $fetchDeps;     apt-get distclean # buildkit
# Sat, 19 Dec 2026 13:47:28 GMT
USER www-data
# Sat, 19 Dec 2026 13:47:28 GMT
ENTRYPOINT ["entrypoint.sh"]
# Sat, 19 Dec 2026 13:47:28 GMT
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
	-	`sha256:01cd845a43cd18b53d8845c51e0ff67554e9fa9cf4aeeb2962b295fa974537bf`  
		Last Modified: Sat, 19 Dec 2026 13:47:51 GMT  
		Size: 20.0 MB (20048702 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:61b0b46da2f52d71607ae6d9bcf9d2ed8dad3e15ff7fb833327b87c599fc78a0`  
		Last Modified: Sat, 19 Dec 2026 13:47:50 GMT  
		Size: 589.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:79cc0887b11f156d80097d72bd3c0fd6b28ee098c17dc81205fb5b61d85988db`  
		Last Modified: Sat, 19 Dec 2026 13:47:50 GMT  
		Size: 576.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:805ee58771155e35cd19f46f0e0ba98cb9dce95bfcafc31b44a6e443a6af0f48`  
		Last Modified: Sat, 19 Dec 2026 13:47:50 GMT  
		Size: 404.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:27f9f8752338220ee6974e014f32f3fd46644e7688ed574ed4ecd556df6233ef`  
		Last Modified: Sat, 19 Dec 2026 13:47:51 GMT  
		Size: 7.6 KB (7634 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f0d4907b577eb7567c96514ba0a733641d11736839c8a3d5b2792766e25d34e3`  
		Last Modified: Sat, 19 Dec 2026 13:47:51 GMT  
		Size: 1.4 KB (1449 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:71962855c7bc9a6456ee9a636012bb374815ad4fc5b87ca4db5fa718b52133da`  
		Last Modified: Sat, 19 Dec 2026 13:47:51 GMT  
		Size: 431.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:564d5cd14baa925737c4b932fd883cd8d6527133657a11f67755ca5cc0a2625c`  
		Last Modified: Sat, 19 Dec 2026 13:47:53 GMT  
		Size: 33.5 MB (33505638 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `monica:6-apache-trixie` - unknown; unknown

```console
$ docker pull monica@sha256:28b2b1641f05d092634aa8f55a6569fabce69017a72726a28a03a76626f47f9b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **65.7 KB (65719 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fc2fe6bceb70bd0f71b3d762f9c6400ba1da797c40f969c65b72cc7a24a7d705`

```dockerfile
```

-	Layers:
	-	`sha256:c64ae1790aa28814e997ef869e5f6cdff2f93606a148fc9415fdb16f4f853fb5`  
		Last Modified: Sat, 19 Dec 2026 13:47:50 GMT  
		Size: 65.7 KB (65719 bytes)  
		MIME: application/vnd.in-toto+json

### `monica:6-apache-trixie` - linux; riscv64

```console
$ docker pull monica@sha256:00d5304f0811910c0d22be03ec1b263787077d12e7910d97bf14609581f4df52
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **264.0 MB (263984843 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:498f05789c1ed34ca9c6b58af20a75c511a68fb4a755c3bfe4c690a963b4dc99`
-	Entrypoint: `["entrypoint.sh"]`
-	Default Command: `["apache2-foreground"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'trixie' '@1795392000'
# Wed, 25 Nov 2026 13:03:46 GMT
RUN set -eux; 	{ 		echo 'Package: php*'; 		echo 'Pin: release *'; 		echo 'Pin-Priority: -1'; 	} > /etc/apt/preferences.d/no-debian-php # buildkit
# Wed, 25 Nov 2026 13:06:02 GMT
ENV PHPIZE_DEPS=autoconf 		dpkg-dev 		file 		g++ 		gcc 		libc-dev 		make 		pkg-config 		re2c
# Wed, 25 Nov 2026 13:06:02 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		$PHPIZE_DEPS 		ca-certificates 		curl 		xz-utils 	; 	apt-get dist-clean # buildkit
# Wed, 25 Nov 2026 13:06:02 GMT
ENV PHP_INI_DIR=/usr/local/etc/php
# Wed, 25 Nov 2026 13:06:02 GMT
RUN set -eux; 	mkdir -p "$PHP_INI_DIR/conf.d"; 	[ ! -d /var/www/html ]; 	mkdir -p /var/www/html; 	chown www-data:www-data /var/www/html; 	chmod 1777 /var/www/html # buildkit
# Wed, 25 Nov 2026 13:06:02 GMT
ENV APACHE_CONFDIR=/etc/apache2
# Wed, 25 Nov 2026 13:06:02 GMT
ENV APACHE_ENVVARS=/etc/apache2/envvars
# Wed, 25 Nov 2026 14:12:11 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends apache2; 	apt-get dist-clean; 		sed -ri 's/^export ([^=]+)=(.*)$/: ${\1:=\2}\nexport \1/' "$APACHE_ENVVARS"; 		. "$APACHE_ENVVARS"; 	for dir in 		"$APACHE_LOCK_DIR" 		"$APACHE_RUN_DIR" 		"$APACHE_LOG_DIR" 		"$APACHE_RUN_DIR/socks" 	; do 		rm -rvf "$dir"; 		mkdir -p "$dir"; 		chown "$APACHE_RUN_USER:$APACHE_RUN_GROUP" "$dir"; 		chmod 1777 "$dir"; 	done; 		rm -rvf /var/www/html/*; 		ln -sfT /dev/stderr "$APACHE_LOG_DIR/error.log"; 	ln -sfT /dev/stdout "$APACHE_LOG_DIR/access.log"; 	ln -sfT /dev/stdout "$APACHE_LOG_DIR/other_vhosts_access.log"; 	chown -R --no-dereference "$APACHE_RUN_USER:$APACHE_RUN_GROUP" "$APACHE_LOG_DIR" # buildkit
# Wed, 25 Nov 2026 14:12:12 GMT
RUN a2dismod mpm_event && a2enmod mpm_prefork # buildkit
# Wed, 25 Nov 2026 14:12:13 GMT
RUN { 		echo '<FilesMatch \.php$>'; 		echo '\tSetHandler application/x-httpd-php'; 		echo '</FilesMatch>'; 		echo; 		echo 'DirectoryIndex disabled'; 		echo 'DirectoryIndex index.php index.html'; 		echo; 		echo '<Directory /var/www/>'; 		echo '\tOptions -Indexes'; 		echo '\tAllowOverride All'; 		echo '</Directory>'; 	} | tee "$APACHE_CONFDIR/conf-available/docker-php.conf" 	&& a2enconf docker-php # buildkit
# Wed, 25 Nov 2026 14:12:13 GMT
ENV PHP_CFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Wed, 25 Nov 2026 14:12:13 GMT
ENV PHP_CPPFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Wed, 25 Nov 2026 14:12:13 GMT
ENV PHP_LDFLAGS=-Wl,-O1 -pie
# Wed, 25 Nov 2026 14:12:13 GMT
ENV GPG_KEYS=1198C0117593497A5EC5C199286AF1F9897469DC 49D9AF6BC72A80D6691719C8AA23F5BE9C7097D4 D95C03BC702BE9515344AE3374E44BC9067701A5
# Wed, 25 Nov 2026 14:12:13 GMT
ENV PHP_VERSION=8.5.13
# Wed, 25 Nov 2026 14:12:13 GMT
ENV PHP_URL=https://www.php.net/distributions/php-8.5.13.tar.xz PHP_ASC_URL=https://www.php.net/distributions/php-8.5.13.tar.xz.asc
# Wed, 25 Nov 2026 14:12:13 GMT
ENV PHP_SHA256=607602acaf0c3061818e9916ec44a058e8b3d43959a83862b9cd3ec7bf5b785f
# Wed, 25 Nov 2026 17:19:55 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends gnupg; 	apt-get dist-clean; 		mkdir -p /usr/src; 	cd /usr/src; 		curl -fsSL -o php.tar.xz "$PHP_URL"; 		if [ -n "$PHP_SHA256" ]; then 		echo "$PHP_SHA256 *php.tar.xz" | sha256sum -c -; 	fi; 		curl -fsSL -o php.tar.xz.asc "$PHP_ASC_URL"; 	export GNUPGHOME="$(mktemp -d)"; 	for key in $GPG_KEYS; do 		gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	done; 	gpg --batch --verify php.tar.xz.asc php.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false # buildkit
# Wed, 25 Nov 2026 17:19:55 GMT
COPY docker-php-source /usr/local/bin/ # buildkit
# Wed, 25 Nov 2026 19:01:48 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		apache2-dev 		libargon2-dev 		libcurl4-openssl-dev 		libonig-dev 		libreadline-dev 		libsodium-dev 		libsqlite3-dev 		libssl-dev 		libxml2-dev 		zlib1g-dev 	; 		export 		CFLAGS="$PHP_CFLAGS" 		CPPFLAGS="$PHP_CPPFLAGS" 		LDFLAGS="$PHP_LDFLAGS" 		PHP_BUILD_PROVIDER='https://github.com/docker-library/php' 		PHP_UNAME='Linux - Docker' 	; 	docker-php-source extract; 	cd /usr/src/php; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	debMultiarch="$(dpkg-architecture --query DEB_BUILD_MULTIARCH)"; 	if [ ! -d /usr/include/curl ]; then 		ln -sT "/usr/include/$debMultiarch/curl" /usr/local/include/curl; 	fi; 	case "$gnuArch" in 		'i686-linux-'*) 			export 				CFLAGS="$CFLAGS -msse2 -mfpmath=sse" 				CPPFLAGS="$CPPFLAGS -msse2 -mfpmath=sse" 			; 			;; 	esac; 	test "$PHP_INI_DIR" != "${PHP_INI_DIR%/php}"; 	./configure 		--build="$gnuArch" 		--sysconfdir="${PHP_INI_DIR%/php}" 		--with-config-file-path="$PHP_INI_DIR" 		--with-config-file-scan-dir="$PHP_INI_DIR/conf.d" 				--enable-option-checking=fatal 				--with-mhash 				--with-pic 				--enable-mbstring 		--enable-mysqlnd 		--with-password-argon2 		--with-sodium=shared 		--with-pdo-sqlite=/usr 		--with-sqlite3=/usr 				--with-curl 		--with-iconv 		--with-openssl 		--with-readline 		--with-zlib 				--disable-phpdbg 				--with-pear 				--with-libdir="lib/$debMultiarch" 				--disable-cgi 				--with-apxs2 	; 	make -j "$(nproc)"; 	find -type f -name '*.a' -delete; 	make install; 	find 		/usr/local 		-type f 		-perm '/0111' 		-exec sh -euxc ' 			strip --strip-all "$@" || : 		' -- '{}' + 	; 	make clean; 		cp -v php.ini-* "$PHP_INI_DIR/"; 		cd /; 	docker-php-source delete; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -rt dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		pecl update-channels; 	rm -rf /tmp/pear ~/.pearrc; 		php --version # buildkit
# Wed, 25 Nov 2026 19:01:48 GMT
COPY docker-php-ext-* docker-php-entrypoint /usr/local/bin/ # buildkit
# Wed, 25 Nov 2026 19:01:49 GMT
RUN docker-php-ext-enable sodium # buildkit
# Wed, 25 Nov 2026 19:01:49 GMT
ENTRYPOINT ["docker-php-entrypoint"]
# Wed, 25 Nov 2026 19:01:49 GMT
STOPSIGNAL SIGWINCH
# Wed, 25 Nov 2026 19:01:49 GMT
COPY apache2-foreground /usr/local/bin/ # buildkit
# Wed, 25 Nov 2026 19:01:49 GMT
WORKDIR /var/www/html
# Wed, 25 Nov 2026 19:01:49 GMT
EXPOSE map[80/tcp:{}]
# Wed, 25 Nov 2026 19:01:49 GMT
CMD ["apache2-foreground"]
# Tue, 15 Dec 2026 23:23:53 GMT
LABEL org.opencontainers.image.authors=Alexis Saettler <alexis@saettler.org> org.opencontainers.image.title=MonicaHQ, the Personal Relationship Manager org.opencontainers.image.description=This is MonicaHQ, your personal memory! MonicaHQ is like a CRM but for the friends, family, and acquaintances around you. org.opencontainers.image.url=https://monicahq.com org.opencontainers.image.source=https://github.com/monicahq/docker org.opencontainers.image.vendor=Monica
# Tue, 15 Dec 2026 23:23:53 GMT
RUN set -eux;         savedAptMark="$(apt-mark showmanual)";         apt-get update;     apt-get install -y --no-install-recommends         libcurl4-openssl-dev         libfreetype6-dev         libgmp-dev         libicu-dev         libjpeg62-turbo-dev         liblz4-dev         libmemcached-dev         libpng-dev         libpq-dev         libssl-dev         libtool         libwebp-dev         libxml2-dev         libzip-dev         unzip     ;         debMultiarch="$(dpkg-architecture --query DEB_BUILD_MULTIARCH)";     if [ ! -e /usr/include/gmp.h ]; then ln -s /usr/include/$debMultiarch/gmp.h /usr/include/gmp.h; fi;    docker-php-ext-configure intl;     docker-php-ext-configure gd --with-jpeg --with-freetype --with-webp;     docker-php-ext-configure gmp;     docker-php-ext-install -j$(nproc)         bcmath         intl         gd         gmp         mysqli         pdo_mysql         pdo_pgsql         soap         zip     ; 	curl -fsSL https://github.com/php/pie/releases/download/1.6.4/pie.phar -o /tmp/pie.phar; 	echo '16e87b4e3870dc3045690afaf0b6833dab4af23b418cebd121aedb96ffe1946d /tmp/pie.phar' | sha256sum --strict --check -;         php /tmp/pie.phar install --no-cache         apcu/apcu:5.1.28         php-memcached/php-memcached:3.4.0         phpredis/phpredis:6.3.0         --enable-redis-zstd --enable-redis-lz4 --with-liblz4=/usr     ;     rm -f /tmp/pie.phar;     docker-php-ext-enable         apcu         memcached         redis     ;         apt-mark auto '.*' > /dev/null;     apt-mark manual $savedAptMark;     ldd "$(php -r 'echo ini_get("extension_dir");')"/*.so 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }'         | sort -u         | xargs -r dpkg-query --search         | cut -d: -f1         | sort -u         | xargs -rt apt-mark manual;         apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false;     apt-get distclean # buildkit
# Tue, 15 Dec 2026 23:23:53 GMT
ENV PHP_OPCACHE_VALIDATE_TIMESTAMPS=0 PHP_OPCACHE_MAX_ACCELERATED_FILES=20000 PHP_OPCACHE_MEMORY_CONSUMPTION=192 PHP_OPCACHE_MAX_WASTED_PERCENTAGE=10
# Tue, 15 Dec 2026 23:23:53 GMT
ENV PHP_MEMORY_LIMIT=512M PHP_UPLOAD_LIMIT=512M
# Tue, 15 Dec 2026 23:23:54 GMT
RUN set -eux;         {         echo '[opcache]';         echo 'opcache.enable=1';         echo 'opcache.revalidate_freq=0';         echo 'opcache.validate_timestamps=${PHP_OPCACHE_VALIDATE_TIMESTAMPS}';         echo 'opcache.max_accelerated_files=${PHP_OPCACHE_MAX_ACCELERATED_FILES}';         echo 'opcache.memory_consumption=${PHP_OPCACHE_MEMORY_CONSUMPTION}';         echo 'opcache.max_wasted_percentage=${PHP_OPCACHE_MAX_WASTED_PERCENTAGE}';         echo 'opcache.interned_strings_buffer=16';         echo 'opcache.fast_shutdown=1';     } > ${PHP_INI_DIR}/conf.d/opcache-recommended.ini;         echo 'apc.enable_cli=1' >> ${PHP_INI_DIR}/conf.d/docker-php-ext-apcu.ini;         {         echo 'memory_limit=${PHP_MEMORY_LIMIT}';         echo 'upload_max_filesize=${PHP_UPLOAD_LIMIT}';         echo 'post_max_size=${PHP_UPLOAD_LIMIT}';     } > ${PHP_INI_DIR}/conf.d/limits.ini; # buildkit
# Tue, 15 Dec 2026 23:23:55 GMT
RUN set -eux;         a2enmod headers rewrite remoteip;     {         echo RemoteIPHeader X-Real-IP;         echo RemoteIPTrustedProxy 10.0.0.0/8;         echo RemoteIPTrustedProxy 172.16.0.0/12;         echo RemoteIPTrustedProxy 192.168.0.0/16;     } > ${APACHE_CONFDIR}/conf-available/remoteip.conf;     a2enconf remoteip # buildkit
# Tue, 15 Dec 2026 23:23:55 GMT
ENV APACHE_BODY_LIMIT=1073741824
# Tue, 15 Dec 2026 23:23:55 GMT
RUN set -eux;         {         echo 'LimitRequestBody ${APACHE_BODY_LIMIT}';     } > ${APACHE_CONFDIR}/conf-available/apache-limits.conf;     a2enconf apache-limits # buildkit
# Tue, 15 Dec 2026 23:23:56 GMT
RUN set -eux;         APACHE_DOCUMENT_ROOT=/var/www/html/public;     sed -ri -e "s!/var/www/html!${APACHE_DOCUMENT_ROOT}!g" ${APACHE_CONFDIR}/sites-available/*.conf;     sed -ri -e "s!/var/www/!${APACHE_DOCUMENT_ROOT}!g" ${APACHE_CONFDIR}/apache2.conf ${APACHE_CONFDIR}/conf-available/*.conf # buildkit
# Tue, 15 Dec 2026 23:23:56 GMT
COPY entrypoint.sh queue.sh cron.sh /usr/local/bin/ # buildkit
# Tue, 15 Dec 2026 23:23:56 GMT
COPY --chown=www-data:www-data env.production .env # buildkit
# Tue, 15 Dec 2026 23:23:56 GMT
WORKDIR /var/www/html
# Tue, 15 Dec 2026 23:23:56 GMT
ENV MONICA_VERSION=v6.0.0-preview.2
# Tue, 15 Dec 2026 23:23:56 GMT
LABEL org.opencontainers.image.revision=1ee9cabc506de8192280ed9bd4e738955c49aa8f org.opencontainers.image.version=v6.0.0-preview.2
# Tue, 15 Dec 2026 23:25:54 GMT
RUN set -eux;         fetchDeps="         gnupg         dirmngr     ";     apt-get update;     apt-get install -y --no-install-recommends $fetchDeps;         for ext in tar.bz2 tar.bz2.asc; do         curl -fsSL -o monica-${MONICA_VERSION}.$ext "https://github.com/monicahq/monica/releases/download/${MONICA_VERSION}/monica-${MONICA_VERSION}.$ext";     done;         GPGKEY='BDAB0D0D36A00466A2964E85DE15667131EA6018';     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$GPGKEY";     gpg --batch --verify monica-${MONICA_VERSION}.tar.bz2.asc monica-${MONICA_VERSION}.tar.bz2;         tar -xf monica-${MONICA_VERSION}.tar.bz2 -C /var/www/html --strip-components=1 --no-same-owner;     chown --recursive www-data:www-data storage bootstrap/cache;     ln -s $(pwd)/storage/app/public public/storage;         gpgconf --kill all;     rm -rf "$GNUPGHOME" monica-${MONICA_VERSION}.tar.bz2 monica-${MONICA_VERSION}.tar.bz2.asc;         apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false $fetchDeps;     apt-get distclean # buildkit
# Tue, 15 Dec 2026 23:25:54 GMT
USER www-data
# Tue, 15 Dec 2026 23:25:54 GMT
ENTRYPOINT ["entrypoint.sh"]
# Tue, 15 Dec 2026 23:25:54 GMT
CMD ["apache2-foreground"]
```

-	Layers:
	-	`sha256:b07b5cc48f273ac97ec9a206cde2c52bcddea72c7c92bb45fdccce25449d7ee7`  
		Last Modified: Tue, 24 Nov 2026 03:57:16 GMT  
		Size: 28.3 MB (28333648 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d91eb981df36f45338ac7031843b35d696924c723517326d0c72697782ee2d47`  
		Last Modified: Wed, 25 Nov 2026 14:10:04 GMT  
		Size: 225.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:07d07ff3f2a4fd0435bd27abf1b19cff461fcbe3f0c8b7d6b5bfd8fc26bfcc3a`  
		Last Modified: Wed, 25 Nov 2026 14:10:31 GMT  
		Size: 146.6 MB (146578620 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c4a8944dc08e20a1eaa23fa454c917a62e1783061209c977402bb00a90cc3126`  
		Last Modified: Wed, 25 Nov 2026 14:10:04 GMT  
		Size: 225.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f40168b9d214269bbbe2d04c64dae5c3b17620479c82e589f70dc93103d7f533`  
		Last Modified: Wed, 25 Nov 2026 15:12:55 GMT  
		Size: 4.1 MB (4056722 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5903dfbd5d7418ae5843af808fba6b6e70b9b35ae1f37b1a429931e0d2ed8366`  
		Last Modified: Wed, 25 Nov 2026 15:12:54 GMT  
		Size: 438.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0085f0157e6be3ca9971ac6abb3ae6d1de0e5d5737cf9125d1db062d145c9b84`  
		Last Modified: Wed, 25 Nov 2026 15:12:54 GMT  
		Size: 488.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:18f813bfbd326cbc388385ffcb7056ecbdd87bcc0ade78dc14215e020b6f8545`  
		Last Modified: Wed, 25 Nov 2026 22:18:46 GMT  
		Size: 14.8 MB (14781803 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c8e9d47a732113751608c11c1f0b5466980783f14c51eb19a262ab5db2d63896`  
		Last Modified: Wed, 25 Nov 2026 22:18:41 GMT  
		Size: 486.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c0254e26cd528c83a93a28d7d967f814d4e00fc322bd3201fc387ab93f5419b1`  
		Last Modified: Wed, 25 Nov 2026 22:18:46 GMT  
		Size: 14.6 MB (14577232 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8613591f1b2ab94ccd0e0fc072968e091812eb0db812025ad33464a70f6ef8b1`  
		Last Modified: Wed, 25 Nov 2026 22:18:41 GMT  
		Size: 2.5 KB (2461 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:837de71b4b5cc8cb045f1bb5ebaccb5716cf80421a0eea5647b5b53661c513e5`  
		Last Modified: Wed, 25 Nov 2026 22:18:43 GMT  
		Size: 245.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:72e5f2f192e58fe1bffce8af1bf027b782afc7caa34d1334335da1b1676d7374`  
		Last Modified: Wed, 25 Nov 2026 22:18:44 GMT  
		Size: 891.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4780221a26167de83c6330bd85bd8d439a50ab29d56c9815d5cf80959cda45f9`  
		Last Modified: Tue, 15 Dec 2026 23:27:57 GMT  
		Size: 22.1 MB (22133275 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a19373cc481b9d03e89f7a05c656004474a5287f09a7bb3c551ea1cb47cc7975`  
		Last Modified: Tue, 15 Dec 2026 23:27:53 GMT  
		Size: 590.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:185e628367cdb2ebfc8058100e1ad1152a63358ee8611d567dadfde7bdeeceaa`  
		Last Modified: Tue, 15 Dec 2026 23:27:53 GMT  
		Size: 594.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:84be1f4875857885f7f7a9e0340f8af9305beca556971d4c33c8d35788c0449c`  
		Last Modified: Tue, 15 Dec 2026 23:27:53 GMT  
		Size: 406.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:427425daf5eaa0f3ab1916f03fbeba186050ba1f98953e5f12d9df3741a6c0c8`  
		Last Modified: Tue, 15 Dec 2026 23:27:54 GMT  
		Size: 7.6 KB (7634 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1ab350feae017abdf95b55db2f975bd3ed5bbe7a935a71fd1f5052ce1a6287dc`  
		Last Modified: Tue, 15 Dec 2026 23:27:54 GMT  
		Size: 1.4 KB (1449 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:51402c9a6baf098e49ba0301c4de6e85f03f4ce8a8b3d6fbfc1389e4f522f53d`  
		Last Modified: Tue, 15 Dec 2026 23:27:54 GMT  
		Size: 431.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9426193db1565ed25697925fdceb8fcc7c4c57a72ac15bc40abd87327ed51906`  
		Last Modified: Tue, 15 Dec 2026 23:28:01 GMT  
		Size: 33.5 MB (33506916 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `monica:6-apache-trixie` - unknown; unknown

```console
$ docker pull monica@sha256:497d8c59b82b24dfe34fef88e78205556639a4c290c72c56497493f12c49ac30
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **65.7 KB (65737 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8f5113042d17b1645796c9355a2578e9a4ca932316270e2461c9750cfc19ad13`

```dockerfile
```

-	Layers:
	-	`sha256:ed6a31b690bdcb1ecffcfd6b4378a5b9b641d6e7a80bda419127a78645b57e14`  
		Last Modified: Tue, 15 Dec 2026 23:27:52 GMT  
		Size: 65.7 KB (65737 bytes)  
		MIME: application/vnd.in-toto+json

### `monica:6-apache-trixie` - linux; s390x

```console
$ docker pull monica@sha256:033b3978d838a0b64303169beab558397559aaf3ad49cca502c406a65beffea0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **209.3 MB (209254633 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d5ce76e2be1b95b96e48d50eb5c1f34c900479a77ad47b38714d2189063db7a0`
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
# Sat, 19 Dec 2026 04:51:04 GMT
LABEL org.opencontainers.image.authors=Alexis Saettler <alexis@saettler.org> org.opencontainers.image.title=MonicaHQ, the Personal Relationship Manager org.opencontainers.image.description=This is MonicaHQ, your personal memory! MonicaHQ is like a CRM but for the friends, family, and acquaintances around you. org.opencontainers.image.url=https://monicahq.com org.opencontainers.image.source=https://github.com/monicahq/docker org.opencontainers.image.vendor=Monica
# Sat, 19 Dec 2026 04:51:04 GMT
RUN set -eux;         savedAptMark="$(apt-mark showmanual)";         apt-get update;     apt-get install -y --no-install-recommends         libcurl4-openssl-dev         libfreetype6-dev         libgmp-dev         libicu-dev         libjpeg62-turbo-dev         liblz4-dev         libmemcached-dev         libpng-dev         libpq-dev         libssl-dev         libtool         libwebp-dev         libxml2-dev         libzip-dev         unzip     ;         debMultiarch="$(dpkg-architecture --query DEB_BUILD_MULTIARCH)";     if [ ! -e /usr/include/gmp.h ]; then ln -s /usr/include/$debMultiarch/gmp.h /usr/include/gmp.h; fi;    docker-php-ext-configure intl;     docker-php-ext-configure gd --with-jpeg --with-freetype --with-webp;     docker-php-ext-configure gmp;     docker-php-ext-install -j$(nproc)         bcmath         intl         gd         gmp         mysqli         pdo_mysql         pdo_pgsql         soap         zip     ; 	curl -fsSL https://github.com/php/pie/releases/download/1.6.4/pie.phar -o /tmp/pie.phar; 	echo '16e87b4e3870dc3045690afaf0b6833dab4af23b418cebd121aedb96ffe1946d /tmp/pie.phar' | sha256sum --strict --check -;         php /tmp/pie.phar install --no-cache         apcu/apcu:5.1.28         php-memcached/php-memcached:3.4.0         phpredis/phpredis:6.3.0         --enable-redis-zstd --enable-redis-lz4 --with-liblz4=/usr     ;     rm -f /tmp/pie.phar;     docker-php-ext-enable         apcu         memcached         redis     ;         apt-mark auto '.*' > /dev/null;     apt-mark manual $savedAptMark;     ldd "$(php -r 'echo ini_get("extension_dir");')"/*.so 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }'         | sort -u         | xargs -r dpkg-query --search         | cut -d: -f1         | sort -u         | xargs -rt apt-mark manual;         apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false;     apt-get distclean # buildkit
# Sat, 19 Dec 2026 04:51:04 GMT
ENV PHP_OPCACHE_VALIDATE_TIMESTAMPS=0 PHP_OPCACHE_MAX_ACCELERATED_FILES=20000 PHP_OPCACHE_MEMORY_CONSUMPTION=192 PHP_OPCACHE_MAX_WASTED_PERCENTAGE=10
# Sat, 19 Dec 2026 04:51:04 GMT
ENV PHP_MEMORY_LIMIT=512M PHP_UPLOAD_LIMIT=512M
# Sat, 19 Dec 2026 04:51:05 GMT
RUN set -eux;         {         echo '[opcache]';         echo 'opcache.enable=1';         echo 'opcache.revalidate_freq=0';         echo 'opcache.validate_timestamps=${PHP_OPCACHE_VALIDATE_TIMESTAMPS}';         echo 'opcache.max_accelerated_files=${PHP_OPCACHE_MAX_ACCELERATED_FILES}';         echo 'opcache.memory_consumption=${PHP_OPCACHE_MEMORY_CONSUMPTION}';         echo 'opcache.max_wasted_percentage=${PHP_OPCACHE_MAX_WASTED_PERCENTAGE}';         echo 'opcache.interned_strings_buffer=16';         echo 'opcache.fast_shutdown=1';     } > ${PHP_INI_DIR}/conf.d/opcache-recommended.ini;         echo 'apc.enable_cli=1' >> ${PHP_INI_DIR}/conf.d/docker-php-ext-apcu.ini;         {         echo 'memory_limit=${PHP_MEMORY_LIMIT}';         echo 'upload_max_filesize=${PHP_UPLOAD_LIMIT}';         echo 'post_max_size=${PHP_UPLOAD_LIMIT}';     } > ${PHP_INI_DIR}/conf.d/limits.ini; # buildkit
# Sat, 19 Dec 2026 04:51:05 GMT
RUN set -eux;         a2enmod headers rewrite remoteip;     {         echo RemoteIPHeader X-Real-IP;         echo RemoteIPTrustedProxy 10.0.0.0/8;         echo RemoteIPTrustedProxy 172.16.0.0/12;         echo RemoteIPTrustedProxy 192.168.0.0/16;     } > ${APACHE_CONFDIR}/conf-available/remoteip.conf;     a2enconf remoteip # buildkit
# Sat, 19 Dec 2026 04:51:05 GMT
ENV APACHE_BODY_LIMIT=1073741824
# Sat, 19 Dec 2026 04:51:05 GMT
RUN set -eux;         {         echo 'LimitRequestBody ${APACHE_BODY_LIMIT}';     } > ${APACHE_CONFDIR}/conf-available/apache-limits.conf;     a2enconf apache-limits # buildkit
# Sat, 19 Dec 2026 04:51:05 GMT
RUN set -eux;         APACHE_DOCUMENT_ROOT=/var/www/html/public;     sed -ri -e "s!/var/www/html!${APACHE_DOCUMENT_ROOT}!g" ${APACHE_CONFDIR}/sites-available/*.conf;     sed -ri -e "s!/var/www/!${APACHE_DOCUMENT_ROOT}!g" ${APACHE_CONFDIR}/apache2.conf ${APACHE_CONFDIR}/conf-available/*.conf # buildkit
# Sat, 19 Dec 2026 04:51:05 GMT
COPY entrypoint.sh queue.sh cron.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 04:51:06 GMT
COPY --chown=www-data:www-data env.production .env # buildkit
# Sat, 19 Dec 2026 04:51:06 GMT
WORKDIR /var/www/html
# Sat, 19 Dec 2026 04:51:06 GMT
ENV MONICA_VERSION=v6.0.0-preview.2
# Sat, 19 Dec 2026 04:51:06 GMT
LABEL org.opencontainers.image.revision=1ee9cabc506de8192280ed9bd4e738955c49aa8f org.opencontainers.image.version=v6.0.0-preview.2
# Sat, 19 Dec 2026 04:51:21 GMT
RUN set -eux;         fetchDeps="         gnupg         dirmngr     ";     apt-get update;     apt-get install -y --no-install-recommends $fetchDeps;         for ext in tar.bz2 tar.bz2.asc; do         curl -fsSL -o monica-${MONICA_VERSION}.$ext "https://github.com/monicahq/monica/releases/download/${MONICA_VERSION}/monica-${MONICA_VERSION}.$ext";     done;         GPGKEY='BDAB0D0D36A00466A2964E85DE15667131EA6018';     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver hkps://keys.openpgp.org --recv-keys "$GPGKEY";     gpg --batch --verify monica-${MONICA_VERSION}.tar.bz2.asc monica-${MONICA_VERSION}.tar.bz2;         tar -xf monica-${MONICA_VERSION}.tar.bz2 -C /var/www/html --strip-components=1 --no-same-owner;     chown --recursive www-data:www-data storage bootstrap/cache;     ln -s $(pwd)/storage/app/public public/storage;         gpgconf --kill all;     rm -rf "$GNUPGHOME" monica-${MONICA_VERSION}.tar.bz2 monica-${MONICA_VERSION}.tar.bz2.asc;         apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false $fetchDeps;     apt-get distclean # buildkit
# Sat, 19 Dec 2026 04:51:21 GMT
USER www-data
# Sat, 19 Dec 2026 04:51:21 GMT
ENTRYPOINT ["entrypoint.sh"]
# Sat, 19 Dec 2026 04:51:21 GMT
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
	-	`sha256:be2abd01d27738e8666c0f24220fae0bb8161bfc89d4711111fc2f1637d54387`  
		Last Modified: Sat, 19 Dec 2026 04:51:38 GMT  
		Size: 19.5 MB (19458725 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:39d902f09dc2b9c91ee0c38eb25e41b6a683c5f0af21917d0efa93daffa8e4df`  
		Last Modified: Sat, 19 Dec 2026 04:51:37 GMT  
		Size: 589.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0d1630bcfdf9397a12aebe38913dfcae596ff602ef472c94b4e59aabbef78479`  
		Last Modified: Sat, 19 Dec 2026 04:51:37 GMT  
		Size: 579.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bc026bc0ab1a014bcb301160ecc41723a097af9b1657ad2554ba4908938d4a08`  
		Last Modified: Sat, 19 Dec 2026 04:51:37 GMT  
		Size: 405.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cf958f5f9e316360ee6d44490de569ca96b8498b8af761d49479f48675f70ba1`  
		Last Modified: Sat, 19 Dec 2026 04:51:38 GMT  
		Size: 7.6 KB (7636 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6c556dc61aeca19b9c2193e9ac48898e35c050becf4ba1bef2e29d41ea73ab55`  
		Last Modified: Sat, 19 Dec 2026 04:51:38 GMT  
		Size: 1.4 KB (1447 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b5425b563fa5cd01c2e48c0d2a058270cdcc3fe4b0c6e195ab1691a7a4b7ad51`  
		Last Modified: Sat, 19 Dec 2026 04:51:38 GMT  
		Size: 431.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3e4c444bdecacf653c5e6856ce3b939b042c1839c73de69ecd603244723ab47e`  
		Last Modified: Sat, 19 Dec 2026 04:51:40 GMT  
		Size: 33.5 MB (33505568 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `monica:6-apache-trixie` - unknown; unknown

```console
$ docker pull monica@sha256:8e0b39e91892b0476eb58900770e45aac9f94d5e59a5b48048dd0fcab7259b67
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **65.6 KB (65631 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bd16bf3400fd0eb7ca37ff3a1b4482740abc5f70b49f73a161dde7af3b4d5f58`

```dockerfile
```

-	Layers:
	-	`sha256:faf2936dc25552e2c575ffa3d3f3c97c6aa337d55ce9ffbaa6bf71b6798a3c6d`  
		Last Modified: Sat, 19 Dec 2026 04:51:37 GMT  
		Size: 65.6 KB (65631 bytes)  
		MIME: application/vnd.in-toto+json
