## `drupal:10-apache-bookworm`

```console
$ docker pull drupal@sha256:367a2027cb7cfcf3bab22992b20e08e959c06912b34cfda11b329fc43d65510f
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

### `drupal:10-apache-bookworm` - linux; amd64

```console
$ docker pull drupal@sha256:e948a09f376105f8798740dc3aa0a941cf1b6ecda4bdaadfa96bf5080a72b36e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **213.2 MB (213238789 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:efc1198228f2e0c218a1640d58cacb103fb01c569e1da67b10bcf5c905b9222c`
-	Entrypoint: `["docker-php-entrypoint"]`
-	Default Command: `["apache2-foreground"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:25:10 GMT
RUN set -eux; 	{ 		echo 'Package: php*'; 		echo 'Pin: release *'; 		echo 'Pin-Priority: -1'; 	} > /etc/apt/preferences.d/no-debian-php # buildkit
# Sat, 19 Dec 2026 02:25:24 GMT
ENV PHPIZE_DEPS=autoconf 		dpkg-dev 		file 		g++ 		gcc 		libc-dev 		make 		pkgconf 		re2c
# Sat, 19 Dec 2026 02:25:24 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		$PHPIZE_DEPS 		ca-certificates 		curl 		xz-utils 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:25:24 GMT
ENV PHP_INI_DIR=/usr/local/etc/php
# Sat, 19 Dec 2026 02:25:24 GMT
RUN set -eux; 	mkdir -p "$PHP_INI_DIR/conf.d"; 	[ ! -d /var/www/html ]; 	mkdir -p /var/www/html; 	chown www-data:www-data /var/www/html; 	chmod 1777 /var/www/html # buildkit
# Sat, 19 Dec 2026 02:25:24 GMT
ENV APACHE_CONFDIR=/etc/apache2
# Sat, 19 Dec 2026 02:25:24 GMT
ENV APACHE_ENVVARS=/etc/apache2/envvars
# Sat, 19 Dec 2026 02:25:30 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends apache2; 	rm -rf /var/lib/apt/lists/*; 		sed -ri 's/^export ([^=]+)=(.*)$/: ${\1:=\2}\nexport \1/' "$APACHE_ENVVARS"; 		. "$APACHE_ENVVARS"; 	for dir in 		"$APACHE_LOCK_DIR" 		"$APACHE_RUN_DIR" 		"$APACHE_LOG_DIR" 		"$APACHE_RUN_DIR/socks" 	; do 		rm -rvf "$dir"; 		mkdir -p "$dir"; 		chown "$APACHE_RUN_USER:$APACHE_RUN_GROUP" "$dir"; 		chmod 1777 "$dir"; 	done; 		rm -rvf /var/www/html/*; 		ln -sfT /dev/stderr "$APACHE_LOG_DIR/error.log"; 	ln -sfT /dev/stdout "$APACHE_LOG_DIR/access.log"; 	ln -sfT /dev/stdout "$APACHE_LOG_DIR/other_vhosts_access.log"; 	chown -R --no-dereference "$APACHE_RUN_USER:$APACHE_RUN_GROUP" "$APACHE_LOG_DIR" # buildkit
# Sat, 19 Dec 2026 02:25:30 GMT
RUN a2dismod mpm_event && a2enmod mpm_prefork # buildkit
# Sat, 19 Dec 2026 02:25:30 GMT
RUN { 		echo '<FilesMatch \.php$>'; 		echo '\tSetHandler application/x-httpd-php'; 		echo '</FilesMatch>'; 		echo; 		echo 'DirectoryIndex disabled'; 		echo 'DirectoryIndex index.php index.html'; 		echo; 		echo '<Directory /var/www/>'; 		echo '\tOptions -Indexes'; 		echo '\tAllowOverride All'; 		echo '</Directory>'; 	} | tee "$APACHE_CONFDIR/conf-available/docker-php.conf" 	&& a2enconf docker-php # buildkit
# Sat, 19 Dec 2026 02:25:30 GMT
ENV PHP_CFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Sat, 19 Dec 2026 02:25:30 GMT
ENV PHP_CPPFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Sat, 19 Dec 2026 02:25:30 GMT
ENV PHP_LDFLAGS=-Wl,-O1 -pie
# Sat, 19 Dec 2026 02:25:30 GMT
ENV GPG_KEYS=AFD8691FDAEDF03BDF6E460563F15A9B715376CA 9D7F99A0CB8F05C8A6958D6256A97AF7600A39A6 0616E93D95AF471243E26761770426E17EBBB3DD
# Sat, 19 Dec 2026 02:25:30 GMT
ENV PHP_VERSION=8.4.29
# Sat, 19 Dec 2026 02:25:30 GMT
ENV PHP_URL=https://www.php.net/distributions/php-8.4.29.tar.xz PHP_ASC_URL=https://www.php.net/distributions/php-8.4.29.tar.xz.asc
# Sat, 19 Dec 2026 02:25:30 GMT
ENV PHP_SHA256=f9b561a9990affaf48d0bec376a6b8c15c3324db0eac178b2a90a31bd285db47
# Sat, 19 Dec 2026 02:25:37 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends gnupg; 	rm -rf /var/lib/apt/lists/*; 		mkdir -p /usr/src; 	cd /usr/src; 		curl -fsSL -o php.tar.xz "$PHP_URL"; 		if [ -n "$PHP_SHA256" ]; then 		echo "$PHP_SHA256 *php.tar.xz" | sha256sum -c -; 	fi; 		curl -fsSL -o php.tar.xz.asc "$PHP_ASC_URL"; 	export GNUPGHOME="$(mktemp -d)"; 	for key in $GPG_KEYS; do 		gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	done; 	gpg --batch --verify php.tar.xz.asc php.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false # buildkit
# Sat, 19 Dec 2026 02:25:37 GMT
COPY docker-php-source /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:28:06 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		apache2-dev 		libargon2-dev 		libcurl4-openssl-dev 		libonig-dev 		libreadline-dev 		libsodium-dev 		libsqlite3-dev 		libssl-dev 		libxml2-dev 		zlib1g-dev 	; 		export 		CFLAGS="$PHP_CFLAGS" 		CPPFLAGS="$PHP_CPPFLAGS" 		LDFLAGS="$PHP_LDFLAGS" 		PHP_BUILD_PROVIDER='https://github.com/docker-library/php' 		PHP_UNAME='Linux - Docker' 	; 	docker-php-source extract; 	cd /usr/src/php; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	debMultiarch="$(dpkg-architecture --query DEB_BUILD_MULTIARCH)"; 	if [ ! -d /usr/include/curl ]; then 		ln -sT "/usr/include/$debMultiarch/curl" /usr/local/include/curl; 	fi; 	case "$gnuArch" in 		'i686-linux-'*) 			export 				CFLAGS="$CFLAGS -msse2 -mfpmath=sse" 				CPPFLAGS="$CPPFLAGS -msse2 -mfpmath=sse" 			; 			;; 	esac; 	test "$PHP_INI_DIR" != "${PHP_INI_DIR%/php}"; 	./configure 		--build="$gnuArch" 		--sysconfdir="${PHP_INI_DIR%/php}" 		--with-config-file-path="$PHP_INI_DIR" 		--with-config-file-scan-dir="$PHP_INI_DIR/conf.d" 				--enable-option-checking=fatal 				--with-mhash 				--with-pic 				--enable-mbstring 		--enable-mysqlnd 		--with-password-argon2 		--with-sodium=shared 		--with-pdo-sqlite=/usr 		--with-sqlite3=/usr 				--with-curl 		--with-iconv 		--with-openssl 		--with-readline 		--with-zlib 				--disable-phpdbg 				--with-pear 				--with-libdir="lib/$debMultiarch" 				--disable-cgi 				--with-apxs2 	; 	make -j "$(nproc)"; 	find -type f -name '*.a' -delete; 	make install; 	find 		/usr/local 		-type f 		-perm '/0111' 		-exec sh -euxc ' 			strip --strip-all "$@" || : 		' -- '{}' + 	; 	make clean; 		cp -v php.ini-* "$PHP_INI_DIR/"; 		cd /; 	docker-php-source delete; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -rt dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		pecl update-channels; 	rm -rf /tmp/pear ~/.pearrc; 		php --version # buildkit
# Sat, 19 Dec 2026 02:28:06 GMT
COPY docker-php-ext-* docker-php-entrypoint /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:28:06 GMT
RUN docker-php-ext-enable opcache # buildkit
# Sat, 19 Dec 2026 02:28:06 GMT
RUN docker-php-ext-enable sodium # buildkit
# Sat, 19 Dec 2026 02:28:06 GMT
ENTRYPOINT ["docker-php-entrypoint"]
# Sat, 19 Dec 2026 02:28:06 GMT
STOPSIGNAL SIGWINCH
# Sat, 19 Dec 2026 02:28:06 GMT
COPY apache2-foreground /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:28:06 GMT
WORKDIR /var/www/html
# Sat, 19 Dec 2026 02:28:06 GMT
EXPOSE map[80/tcp:{}]
# Sat, 19 Dec 2026 02:28:06 GMT
CMD ["apache2-foreground"]
# Sat, 19 Dec 2026 03:30:18 GMT
RUN set -eux; 		if command -v a2enmod; then 		a2enmod expires rewrite; 	fi; 		savedAptMark="$(apt-mark showmanual)"; 		apt-get update; 	apt-get install -y --no-install-recommends 		libavif-dev 		libfreetype6-dev 		libjpeg-dev 		libpng-dev 		libpq-dev 		libwebp-dev 		libzip-dev 	; 		docker-php-ext-configure gd 		--with-avif 		--with-freetype 		--with-jpeg=/usr 		--with-webp 	; 		docker-php-ext-install -j "$(nproc)" 		gd 		pdo_mysql 		pdo_pgsql 		zip 	; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	ldd "$(php -r 'echo ini_get("extension_dir");')"/*.so 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query -S 		| cut -d: -f1 		| sort -u 		| xargs -rt apt-mark manual; 		apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:30:18 GMT
RUN { 		echo 'opcache.memory_consumption=128'; 		echo 'opcache.interned_strings_buffer=8'; 		echo 'opcache.max_accelerated_files=4000'; 		echo 'opcache.revalidate_freq=60'; 	} > /usr/local/etc/php/conf.d/opcache-recommended.ini # buildkit
# Sat, 19 Dec 2026 03:30:18 GMT
RUN { 		echo 'output_buffering=true'; 	} > /usr/local/etc/php/conf.d/docker-php-drupal-recommended.ini # buildkit
# Sat, 19 Dec 2026 03:30:18 GMT
COPY /usr/bin/composer /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 03:30:18 GMT
ENV DRUPAL_VERSION=10.6.24
# Sat, 19 Dec 2026 03:30:18 GMT
ENV COMPOSER_ALLOW_SUPERUSER=1
# Sat, 19 Dec 2026 03:30:18 GMT
WORKDIR /opt/drupal
# Sat, 19 Dec 2026 03:30:23 GMT
RUN set -eux; 	export COMPOSER_HOME="$(mktemp -d)"; 	composer create-project --no-interaction "drupal/recommended-project:$DRUPAL_VERSION" ./; 	composer check-platform-reqs; 	chown -R www-data:www-data web/sites web/modules web/themes; 	rmdir /var/www/html; 	ln -sf /opt/drupal/web /var/www/html; 	rm -rf "$COMPOSER_HOME" # buildkit
# Sat, 19 Dec 2026 03:30:23 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/opt/drupal/vendor/bin
```

-	Layers:
	-	`sha256:4f533ded413922a274cb1da49863b31e97ccade8007d1238b7644a7534bc3200`  
		Last Modified: Sat, 19 Dec 2026 01:16:14 GMT  
		Size: 28.3 MB (28253783 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a95c8ddf7d019c417e15dd0959347e71fb9091ca13493c48326b6da993d40b3b`  
		Last Modified: Sat, 19 Dec 2026 02:28:27 GMT  
		Size: 225.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:835bf3a33bbd9edac281c1e3cde25eb14654344ad0d44755bcff549a6bf34cb8`  
		Last Modified: Sat, 19 Dec 2026 02:28:30 GMT  
		Size: 104.2 MB (104155836 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0a9b4fb82a1391ca7343e2ee8b91c0d671874851eec458fb526236477ae8c317`  
		Last Modified: Sat, 19 Dec 2026 02:28:27 GMT  
		Size: 223.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8ea3fe720c074668eb2b2addd44cf6cf41e341389f3977d6f7431a12d2f111bf`  
		Last Modified: Sat, 19 Dec 2026 02:28:28 GMT  
		Size: 20.2 MB (20168887 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5b2e529b07940efb089c7c8f6196c91e050789190f6d811ec22ce55794a43b7a`  
		Last Modified: Sat, 19 Dec 2026 02:28:28 GMT  
		Size: 430.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a3a0cf888b178db1767070a9ac5e5ee3b761464dcf40749e817226f01e7c5de2`  
		Last Modified: Sat, 19 Dec 2026 02:28:29 GMT  
		Size: 483.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:20807afd2ffea6f61f6961f0e435eaac2ba3ef5fcd291ab6593aa2216ad9460c`  
		Last Modified: Sat, 19 Dec 2026 02:28:30 GMT  
		Size: 14.1 MB (14112323 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b5e9928d7692a0eb5ebd6d38f3ff9bac877e72dcdc31f32068238d7008ce40ea`  
		Last Modified: Sat, 19 Dec 2026 02:28:30 GMT  
		Size: 489.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d5b6865eba6f59dcef8bfa521e721017fc392cbe959ce66854570736fceee6be`  
		Last Modified: Sat, 19 Dec 2026 02:28:30 GMT  
		Size: 13.7 MB (13749379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8e2e487aee69e8d81abf53aa13c8b3185653c7992264c29946b663e646d061e5`  
		Last Modified: Sat, 19 Dec 2026 02:28:31 GMT  
		Size: 2.5 KB (2459 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:38aa4f49457869f2aaa2c1c9b096fa75f1f2a2035c259bac28e302249fc14185`  
		Last Modified: Sat, 19 Dec 2026 02:28:31 GMT  
		Size: 251.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:465aefc920ad1b06c09271eb43f65454b00b7d7d6c6ce0c65666a13d23715acb`  
		Last Modified: Sat, 19 Dec 2026 02:28:31 GMT  
		Size: 246.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:828d603e601847a5a6678496902bea71410731291df4c61bb1227cf882e2a68c`  
		Last Modified: Sat, 19 Dec 2026 02:28:32 GMT  
		Size: 891.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f0d2c67af839d67c792e5fea3cab87d0eeeed9e53155968b2daf656df42594e1`  
		Last Modified: Sat, 19 Dec 2026 03:31:24 GMT  
		Size: 9.7 MB (9719722 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3d2fdfcaf18a6c7fadfac18a4a207b56790cc3b27074796f4bbe342d9616976c`  
		Last Modified: Sat, 19 Dec 2026 03:31:23 GMT  
		Size: 313.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4cdf2bb70532b6ed0cbdb134fad7686aef91ce70d5c74ec338037152670bff2d`  
		Last Modified: Sat, 19 Dec 2026 03:31:23 GMT  
		Size: 257.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6b78fd73e980c71c76e13659e2c6f82b94e65e394674b2ca86c52c6e55e3034c`  
		Last Modified: Sat, 19 Dec 2026 03:31:23 GMT  
		Size: 882.1 KB (882084 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c47009f5c07441c5f61d9e654baf0e0432b0c41994f438d650f74df3fccd687c`  
		Last Modified: Sat, 19 Dec 2026 03:31:24 GMT  
		Size: 115.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:21b16652bdc5df2e869048af2ef02c5d7848714d52282ca78593baaca9273603`  
		Last Modified: Sat, 19 Dec 2026 03:31:25 GMT  
		Size: 22.2 MB (22190361 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `drupal:10-apache-bookworm` - unknown; unknown

```console
$ docker pull drupal@sha256:b2793ec6455d8b16fe1f21bb4b7270ff3881e29c9b083a50a144b8772c28a699
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.3 MB (7294593 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6ccb46a959c418fd5eab242ae9b59f8eaa8a0717f572ed81032ba51057156a3c`

```dockerfile
```

-	Layers:
	-	`sha256:651bedcfb1d35f939f7fce7131397c2323b21763a71d66ce0219dee6cbe20559`  
		Last Modified: Sat, 19 Dec 2026 03:31:23 GMT  
		Size: 7.3 MB (7251152 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:62a3092be73037b43f37cfccfcc2e90719ad21ee1471082cb9a8d91bf177e4df`  
		Last Modified: Sat, 19 Dec 2026 03:31:23 GMT  
		Size: 43.4 KB (43441 bytes)  
		MIME: application/vnd.in-toto+json

### `drupal:10-apache-bookworm` - linux; arm variant v7

```console
$ docker pull drupal@sha256:709b698a59462be84e6b16e78f6a89c714b81f006f1ff2143395a7b4df7ea61a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **174.1 MB (174130104 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cb7b145c677c7f67aee5a293fa311daf5d9f00accfb4f48ce65cd5ab1835dac9`
-	Entrypoint: `["docker-php-entrypoint"]`
-	Default Command: `["apache2-foreground"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:30:46 GMT
RUN set -eux; 	{ 		echo 'Package: php*'; 		echo 'Pin: release *'; 		echo 'Pin-Priority: -1'; 	} > /etc/apt/preferences.d/no-debian-php # buildkit
# Sat, 19 Dec 2026 02:31:01 GMT
ENV PHPIZE_DEPS=autoconf 		dpkg-dev 		file 		g++ 		gcc 		libc-dev 		make 		pkgconf 		re2c
# Sat, 19 Dec 2026 02:31:01 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		$PHPIZE_DEPS 		ca-certificates 		curl 		xz-utils 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:31:01 GMT
ENV PHP_INI_DIR=/usr/local/etc/php
# Sat, 19 Dec 2026 02:31:01 GMT
RUN set -eux; 	mkdir -p "$PHP_INI_DIR/conf.d"; 	[ ! -d /var/www/html ]; 	mkdir -p /var/www/html; 	chown www-data:www-data /var/www/html; 	chmod 1777 /var/www/html # buildkit
# Sat, 19 Dec 2026 02:31:01 GMT
ENV APACHE_CONFDIR=/etc/apache2
# Sat, 19 Dec 2026 02:31:01 GMT
ENV APACHE_ENVVARS=/etc/apache2/envvars
# Sat, 19 Dec 2026 02:44:23 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends apache2; 	rm -rf /var/lib/apt/lists/*; 		sed -ri 's/^export ([^=]+)=(.*)$/: ${\1:=\2}\nexport \1/' "$APACHE_ENVVARS"; 		. "$APACHE_ENVVARS"; 	for dir in 		"$APACHE_LOCK_DIR" 		"$APACHE_RUN_DIR" 		"$APACHE_LOG_DIR" 		"$APACHE_RUN_DIR/socks" 	; do 		rm -rvf "$dir"; 		mkdir -p "$dir"; 		chown "$APACHE_RUN_USER:$APACHE_RUN_GROUP" "$dir"; 		chmod 1777 "$dir"; 	done; 		rm -rvf /var/www/html/*; 		ln -sfT /dev/stderr "$APACHE_LOG_DIR/error.log"; 	ln -sfT /dev/stdout "$APACHE_LOG_DIR/access.log"; 	ln -sfT /dev/stdout "$APACHE_LOG_DIR/other_vhosts_access.log"; 	chown -R --no-dereference "$APACHE_RUN_USER:$APACHE_RUN_GROUP" "$APACHE_LOG_DIR" # buildkit
# Sat, 19 Dec 2026 02:44:23 GMT
RUN a2dismod mpm_event && a2enmod mpm_prefork # buildkit
# Sat, 19 Dec 2026 02:44:23 GMT
RUN { 		echo '<FilesMatch \.php$>'; 		echo '\tSetHandler application/x-httpd-php'; 		echo '</FilesMatch>'; 		echo; 		echo 'DirectoryIndex disabled'; 		echo 'DirectoryIndex index.php index.html'; 		echo; 		echo '<Directory /var/www/>'; 		echo '\tOptions -Indexes'; 		echo '\tAllowOverride All'; 		echo '</Directory>'; 	} | tee "$APACHE_CONFDIR/conf-available/docker-php.conf" 	&& a2enconf docker-php # buildkit
# Sat, 19 Dec 2026 02:44:23 GMT
ENV PHP_CFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Sat, 19 Dec 2026 02:44:23 GMT
ENV PHP_CPPFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Sat, 19 Dec 2026 02:44:23 GMT
ENV PHP_LDFLAGS=-Wl,-O1 -pie
# Sat, 19 Dec 2026 02:44:23 GMT
ENV GPG_KEYS=AFD8691FDAEDF03BDF6E460563F15A9B715376CA 9D7F99A0CB8F05C8A6958D6256A97AF7600A39A6 0616E93D95AF471243E26761770426E17EBBB3DD
# Sat, 19 Dec 2026 02:44:23 GMT
ENV PHP_VERSION=8.4.29
# Sat, 19 Dec 2026 02:44:23 GMT
ENV PHP_URL=https://www.php.net/distributions/php-8.4.29.tar.xz PHP_ASC_URL=https://www.php.net/distributions/php-8.4.29.tar.xz.asc
# Sat, 19 Dec 2026 02:44:23 GMT
ENV PHP_SHA256=f9b561a9990affaf48d0bec376a6b8c15c3324db0eac178b2a90a31bd285db47
# Sat, 19 Dec 2026 02:44:32 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends gnupg; 	rm -rf /var/lib/apt/lists/*; 		mkdir -p /usr/src; 	cd /usr/src; 		curl -fsSL -o php.tar.xz "$PHP_URL"; 		if [ -n "$PHP_SHA256" ]; then 		echo "$PHP_SHA256 *php.tar.xz" | sha256sum -c -; 	fi; 		curl -fsSL -o php.tar.xz.asc "$PHP_ASC_URL"; 	export GNUPGHOME="$(mktemp -d)"; 	for key in $GPG_KEYS; do 		gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	done; 	gpg --batch --verify php.tar.xz.asc php.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false # buildkit
# Sat, 19 Dec 2026 02:44:32 GMT
COPY docker-php-source /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:47:21 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		apache2-dev 		libargon2-dev 		libcurl4-openssl-dev 		libonig-dev 		libreadline-dev 		libsodium-dev 		libsqlite3-dev 		libssl-dev 		libxml2-dev 		zlib1g-dev 	; 		export 		CFLAGS="$PHP_CFLAGS" 		CPPFLAGS="$PHP_CPPFLAGS" 		LDFLAGS="$PHP_LDFLAGS" 		PHP_BUILD_PROVIDER='https://github.com/docker-library/php' 		PHP_UNAME='Linux - Docker' 	; 	docker-php-source extract; 	cd /usr/src/php; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	debMultiarch="$(dpkg-architecture --query DEB_BUILD_MULTIARCH)"; 	if [ ! -d /usr/include/curl ]; then 		ln -sT "/usr/include/$debMultiarch/curl" /usr/local/include/curl; 	fi; 	case "$gnuArch" in 		'i686-linux-'*) 			export 				CFLAGS="$CFLAGS -msse2 -mfpmath=sse" 				CPPFLAGS="$CPPFLAGS -msse2 -mfpmath=sse" 			; 			;; 	esac; 	test "$PHP_INI_DIR" != "${PHP_INI_DIR%/php}"; 	./configure 		--build="$gnuArch" 		--sysconfdir="${PHP_INI_DIR%/php}" 		--with-config-file-path="$PHP_INI_DIR" 		--with-config-file-scan-dir="$PHP_INI_DIR/conf.d" 				--enable-option-checking=fatal 				--with-mhash 				--with-pic 				--enable-mbstring 		--enable-mysqlnd 		--with-password-argon2 		--with-sodium=shared 		--with-pdo-sqlite=/usr 		--with-sqlite3=/usr 				--with-curl 		--with-iconv 		--with-openssl 		--with-readline 		--with-zlib 				--disable-phpdbg 				--with-pear 				--with-libdir="lib/$debMultiarch" 				--disable-cgi 				--with-apxs2 	; 	make -j "$(nproc)"; 	find -type f -name '*.a' -delete; 	make install; 	find 		/usr/local 		-type f 		-perm '/0111' 		-exec sh -euxc ' 			strip --strip-all "$@" || : 		' -- '{}' + 	; 	make clean; 		cp -v php.ini-* "$PHP_INI_DIR/"; 		cd /; 	docker-php-source delete; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -rt dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		pecl update-channels; 	rm -rf /tmp/pear ~/.pearrc; 		php --version # buildkit
# Sat, 19 Dec 2026 02:47:21 GMT
COPY docker-php-ext-* docker-php-entrypoint /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:47:21 GMT
RUN docker-php-ext-enable opcache # buildkit
# Sat, 19 Dec 2026 02:47:21 GMT
RUN docker-php-ext-enable sodium # buildkit
# Sat, 19 Dec 2026 02:47:21 GMT
ENTRYPOINT ["docker-php-entrypoint"]
# Sat, 19 Dec 2026 02:47:21 GMT
STOPSIGNAL SIGWINCH
# Sat, 19 Dec 2026 02:47:21 GMT
COPY apache2-foreground /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:47:21 GMT
WORKDIR /var/www/html
# Sat, 19 Dec 2026 02:47:21 GMT
EXPOSE map[80/tcp:{}]
# Sat, 19 Dec 2026 02:47:21 GMT
CMD ["apache2-foreground"]
# Sat, 19 Dec 2026 04:28:38 GMT
RUN set -eux; 		if command -v a2enmod; then 		a2enmod expires rewrite; 	fi; 		savedAptMark="$(apt-mark showmanual)"; 		apt-get update; 	apt-get install -y --no-install-recommends 		libavif-dev 		libfreetype6-dev 		libjpeg-dev 		libpng-dev 		libpq-dev 		libwebp-dev 		libzip-dev 	; 		docker-php-ext-configure gd 		--with-avif 		--with-freetype 		--with-jpeg=/usr 		--with-webp 	; 		docker-php-ext-install -j "$(nproc)" 		gd 		pdo_mysql 		pdo_pgsql 		zip 	; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	ldd "$(php -r 'echo ini_get("extension_dir");')"/*.so 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query -S 		| cut -d: -f1 		| sort -u 		| xargs -rt apt-mark manual; 		apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 04:28:38 GMT
RUN { 		echo 'opcache.memory_consumption=128'; 		echo 'opcache.interned_strings_buffer=8'; 		echo 'opcache.max_accelerated_files=4000'; 		echo 'opcache.revalidate_freq=60'; 	} > /usr/local/etc/php/conf.d/opcache-recommended.ini # buildkit
# Sat, 19 Dec 2026 04:28:38 GMT
RUN { 		echo 'output_buffering=true'; 	} > /usr/local/etc/php/conf.d/docker-php-drupal-recommended.ini # buildkit
# Sat, 19 Dec 2026 04:28:39 GMT
COPY /usr/bin/composer /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 04:28:39 GMT
ENV DRUPAL_VERSION=10.6.24
# Sat, 19 Dec 2026 04:28:39 GMT
ENV COMPOSER_ALLOW_SUPERUSER=1
# Sat, 19 Dec 2026 04:28:39 GMT
WORKDIR /opt/drupal
# Sat, 19 Dec 2026 04:28:46 GMT
RUN set -eux; 	export COMPOSER_HOME="$(mktemp -d)"; 	composer create-project --no-interaction "drupal/recommended-project:$DRUPAL_VERSION" ./; 	composer check-platform-reqs; 	chown -R www-data:www-data web/sites web/modules web/themes; 	rmdir /var/www/html; 	ln -sf /opt/drupal/web /var/www/html; 	rm -rf "$COMPOSER_HOME" # buildkit
# Sat, 19 Dec 2026 04:28:46 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/opt/drupal/vendor/bin
```

-	Layers:
	-	`sha256:a126e0a0ce2b104ead657bb5f53a33d62e864479a04749d8b19c47b0d5aaceb9`  
		Last Modified: Sat, 19 Dec 2026 01:15:04 GMT  
		Size: 24.0 MB (23965348 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:21698a533e879e0d11c7dd75bb2059c86098072ef2418afc7db1dd8311614f99`  
		Last Modified: Sat, 19 Dec 2026 02:34:00 GMT  
		Size: 225.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:263641b227bf09736b0d9bdb623f13e629e6d32d83372add0dbf865f97f2846c`  
		Last Modified: Sat, 19 Dec 2026 02:34:03 GMT  
		Size: 76.0 MB (75978960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5a26cb63e8a194c50ba85cc152684c1cc0602b5deccf4202af2100321453bfb9`  
		Last Modified: Sat, 19 Dec 2026 02:34:00 GMT  
		Size: 223.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:17411d657246fc1c354441b7abdd6009e434da9e36aa4cec579df61ba8c73533`  
		Last Modified: Sat, 19 Dec 2026 02:47:35 GMT  
		Size: 18.9 MB (18893173 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:25c525681b8725f5dfd513de2da2d127ddce58b326f48c1d6188fd97338f03ad`  
		Last Modified: Sat, 19 Dec 2026 02:47:34 GMT  
		Size: 432.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d2a3551716c3364b50a02b96b59ebe84c5814de31f7840282483cdeae324301d`  
		Last Modified: Sat, 19 Dec 2026 02:47:34 GMT  
		Size: 486.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:457041e6db51b7c60a4f376e4b97d9fb4d338ad118ad4cfc890c47b480aa7a60`  
		Last Modified: Sat, 19 Dec 2026 02:47:35 GMT  
		Size: 14.1 MB (14110407 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:377f8e7ca3a5f4533fb3ac7926530e827bd62e16d8c11527cd4a72e08767fb02`  
		Last Modified: Sat, 19 Dec 2026 02:47:35 GMT  
		Size: 487.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bd1e7fc3e01d913856abc76e741465cff59371b6969d29c44a658f66f3f6444f`  
		Last Modified: Sat, 19 Dec 2026 02:47:36 GMT  
		Size: 11.8 MB (11767555 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3ecf02fa313982a500c406bf0f1d27acaf91bc1745941dd7af059b4c3a09c56b`  
		Last Modified: Sat, 19 Dec 2026 02:47:36 GMT  
		Size: 2.5 KB (2459 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f630d8f1e28211502dc79469401ed7d5b3946d320b3e01ffe3ddd9c5f6149c1`  
		Last Modified: Sat, 19 Dec 2026 02:47:36 GMT  
		Size: 251.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7cf65fbeb399f6fc757eeda03b173c3754ad6d1bec5ede7e2901e2fac8f64f24`  
		Last Modified: Sat, 19 Dec 2026 02:47:37 GMT  
		Size: 245.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:78d7491cc392d1bcd1dad413ae6e5955940306dea0ed34011183c1d265b08117`  
		Last Modified: Sat, 19 Dec 2026 02:47:37 GMT  
		Size: 892.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c26deff8712178070a957e8812097db42c825b34bfa3c3a2aab35981c53bc241`  
		Last Modified: Sat, 19 Dec 2026 04:30:02 GMT  
		Size: 6.3 MB (6335694 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:074d8e41ccaafe63deb50f5ba999ee499071b86b05a78029b17a684d3d0416d3`  
		Last Modified: Sat, 19 Dec 2026 04:30:03 GMT  
		Size: 313.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4d9dcf3690a8f1d3cef8ac47f51feedcf854b34176de4ccd0ed0c90e4a7d0a99`  
		Last Modified: Sat, 19 Dec 2026 04:30:03 GMT  
		Size: 258.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:188eee3e2278ef61880ea0ea4ade7bfbc5a2e3f6115d94944caabb38fd2cc0b1`  
		Last Modified: Sat, 19 Dec 2026 04:30:03 GMT  
		Size: 882.1 KB (882085 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:da75b22ba15b2d08b4eeacf01a595f28877faf92c40f6ac20b9e9286a17882b2`  
		Last Modified: Sat, 19 Dec 2026 04:30:04 GMT  
		Size: 115.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5caea676dbed8dc589837d0e5b73f28709954ceb308466eaac36d48a34bb2bbb`  
		Last Modified: Sat, 19 Dec 2026 04:30:04 GMT  
		Size: 22.2 MB (22190464 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `drupal:10-apache-bookworm` - unknown; unknown

```console
$ docker pull drupal@sha256:3dfa776897778d98b865bbcddbb8683564dc9a4662cb62f72f8ff6fe821bda96
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.1 MB (7100437 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8c7855544dc517b9118af3bd89edfe65666ad0d19649ac7808ca1a152172f67f`

```dockerfile
```

-	Layers:
	-	`sha256:a84bfad4de660b4cb1d286f3b7d2364dc2e70fe0affe9c8be5105d5d6bbdc541`  
		Last Modified: Sat, 19 Dec 2026 04:30:02 GMT  
		Size: 7.1 MB (7056846 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f614512ea726e256231da6b4bb29e3ecc2cfc1cdb5918893a861ef3816cf9562`  
		Last Modified: Sat, 19 Dec 2026 04:30:02 GMT  
		Size: 43.6 KB (43591 bytes)  
		MIME: application/vnd.in-toto+json

### `drupal:10-apache-bookworm` - linux; arm64 variant v8

```console
$ docker pull drupal@sha256:a8b0fec860f755bfb46cbc883f38339c8dcbf7739609fd1903147b1c927e819a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **204.5 MB (204528689 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:74140aff9818351cc0765f4bc5db5db9ac2bb349931518906ed7ac34f1078356`
-	Entrypoint: `["docker-php-entrypoint"]`
-	Default Command: `["apache2-foreground"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:19:34 GMT
RUN set -eux; 	{ 		echo 'Package: php*'; 		echo 'Pin: release *'; 		echo 'Pin-Priority: -1'; 	} > /etc/apt/preferences.d/no-debian-php # buildkit
# Sat, 19 Dec 2026 02:19:48 GMT
ENV PHPIZE_DEPS=autoconf 		dpkg-dev 		file 		g++ 		gcc 		libc-dev 		make 		pkgconf 		re2c
# Sat, 19 Dec 2026 02:19:48 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		$PHPIZE_DEPS 		ca-certificates 		curl 		xz-utils 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:19:48 GMT
ENV PHP_INI_DIR=/usr/local/etc/php
# Sat, 19 Dec 2026 02:19:48 GMT
RUN set -eux; 	mkdir -p "$PHP_INI_DIR/conf.d"; 	[ ! -d /var/www/html ]; 	mkdir -p /var/www/html; 	chown www-data:www-data /var/www/html; 	chmod 1777 /var/www/html # buildkit
# Sat, 19 Dec 2026 02:19:48 GMT
ENV APACHE_CONFDIR=/etc/apache2
# Sat, 19 Dec 2026 02:19:48 GMT
ENV APACHE_ENVVARS=/etc/apache2/envvars
# Sat, 19 Dec 2026 02:19:54 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends apache2; 	rm -rf /var/lib/apt/lists/*; 		sed -ri 's/^export ([^=]+)=(.*)$/: ${\1:=\2}\nexport \1/' "$APACHE_ENVVARS"; 		. "$APACHE_ENVVARS"; 	for dir in 		"$APACHE_LOCK_DIR" 		"$APACHE_RUN_DIR" 		"$APACHE_LOG_DIR" 		"$APACHE_RUN_DIR/socks" 	; do 		rm -rvf "$dir"; 		mkdir -p "$dir"; 		chown "$APACHE_RUN_USER:$APACHE_RUN_GROUP" "$dir"; 		chmod 1777 "$dir"; 	done; 		rm -rvf /var/www/html/*; 		ln -sfT /dev/stderr "$APACHE_LOG_DIR/error.log"; 	ln -sfT /dev/stdout "$APACHE_LOG_DIR/access.log"; 	ln -sfT /dev/stdout "$APACHE_LOG_DIR/other_vhosts_access.log"; 	chown -R --no-dereference "$APACHE_RUN_USER:$APACHE_RUN_GROUP" "$APACHE_LOG_DIR" # buildkit
# Sat, 19 Dec 2026 02:19:54 GMT
RUN a2dismod mpm_event && a2enmod mpm_prefork # buildkit
# Sat, 19 Dec 2026 02:19:54 GMT
RUN { 		echo '<FilesMatch \.php$>'; 		echo '\tSetHandler application/x-httpd-php'; 		echo '</FilesMatch>'; 		echo; 		echo 'DirectoryIndex disabled'; 		echo 'DirectoryIndex index.php index.html'; 		echo; 		echo '<Directory /var/www/>'; 		echo '\tOptions -Indexes'; 		echo '\tAllowOverride All'; 		echo '</Directory>'; 	} | tee "$APACHE_CONFDIR/conf-available/docker-php.conf" 	&& a2enconf docker-php # buildkit
# Sat, 19 Dec 2026 02:19:54 GMT
ENV PHP_CFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Sat, 19 Dec 2026 02:19:54 GMT
ENV PHP_CPPFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Sat, 19 Dec 2026 02:19:54 GMT
ENV PHP_LDFLAGS=-Wl,-O1 -pie
# Sat, 19 Dec 2026 02:19:54 GMT
ENV GPG_KEYS=AFD8691FDAEDF03BDF6E460563F15A9B715376CA 9D7F99A0CB8F05C8A6958D6256A97AF7600A39A6 0616E93D95AF471243E26761770426E17EBBB3DD
# Sat, 19 Dec 2026 02:19:54 GMT
ENV PHP_VERSION=8.4.29
# Sat, 19 Dec 2026 02:19:54 GMT
ENV PHP_URL=https://www.php.net/distributions/php-8.4.29.tar.xz PHP_ASC_URL=https://www.php.net/distributions/php-8.4.29.tar.xz.asc
# Sat, 19 Dec 2026 02:19:54 GMT
ENV PHP_SHA256=f9b561a9990affaf48d0bec376a6b8c15c3324db0eac178b2a90a31bd285db47
# Sat, 19 Dec 2026 02:26:59 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends gnupg; 	rm -rf /var/lib/apt/lists/*; 		mkdir -p /usr/src; 	cd /usr/src; 		curl -fsSL -o php.tar.xz "$PHP_URL"; 		if [ -n "$PHP_SHA256" ]; then 		echo "$PHP_SHA256 *php.tar.xz" | sha256sum -c -; 	fi; 		curl -fsSL -o php.tar.xz.asc "$PHP_ASC_URL"; 	export GNUPGHOME="$(mktemp -d)"; 	for key in $GPG_KEYS; do 		gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	done; 	gpg --batch --verify php.tar.xz.asc php.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false # buildkit
# Sat, 19 Dec 2026 02:26:59 GMT
COPY docker-php-source /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:29:49 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		apache2-dev 		libargon2-dev 		libcurl4-openssl-dev 		libonig-dev 		libreadline-dev 		libsodium-dev 		libsqlite3-dev 		libssl-dev 		libxml2-dev 		zlib1g-dev 	; 		export 		CFLAGS="$PHP_CFLAGS" 		CPPFLAGS="$PHP_CPPFLAGS" 		LDFLAGS="$PHP_LDFLAGS" 		PHP_BUILD_PROVIDER='https://github.com/docker-library/php' 		PHP_UNAME='Linux - Docker' 	; 	docker-php-source extract; 	cd /usr/src/php; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	debMultiarch="$(dpkg-architecture --query DEB_BUILD_MULTIARCH)"; 	if [ ! -d /usr/include/curl ]; then 		ln -sT "/usr/include/$debMultiarch/curl" /usr/local/include/curl; 	fi; 	case "$gnuArch" in 		'i686-linux-'*) 			export 				CFLAGS="$CFLAGS -msse2 -mfpmath=sse" 				CPPFLAGS="$CPPFLAGS -msse2 -mfpmath=sse" 			; 			;; 	esac; 	test "$PHP_INI_DIR" != "${PHP_INI_DIR%/php}"; 	./configure 		--build="$gnuArch" 		--sysconfdir="${PHP_INI_DIR%/php}" 		--with-config-file-path="$PHP_INI_DIR" 		--with-config-file-scan-dir="$PHP_INI_DIR/conf.d" 				--enable-option-checking=fatal 				--with-mhash 				--with-pic 				--enable-mbstring 		--enable-mysqlnd 		--with-password-argon2 		--with-sodium=shared 		--with-pdo-sqlite=/usr 		--with-sqlite3=/usr 				--with-curl 		--with-iconv 		--with-openssl 		--with-readline 		--with-zlib 				--disable-phpdbg 				--with-pear 				--with-libdir="lib/$debMultiarch" 				--disable-cgi 				--with-apxs2 	; 	make -j "$(nproc)"; 	find -type f -name '*.a' -delete; 	make install; 	find 		/usr/local 		-type f 		-perm '/0111' 		-exec sh -euxc ' 			strip --strip-all "$@" || : 		' -- '{}' + 	; 	make clean; 		cp -v php.ini-* "$PHP_INI_DIR/"; 		cd /; 	docker-php-source delete; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -rt dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		pecl update-channels; 	rm -rf /tmp/pear ~/.pearrc; 		php --version # buildkit
# Sat, 19 Dec 2026 02:29:49 GMT
COPY docker-php-ext-* docker-php-entrypoint /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:29:50 GMT
RUN docker-php-ext-enable opcache # buildkit
# Sat, 19 Dec 2026 02:29:50 GMT
RUN docker-php-ext-enable sodium # buildkit
# Sat, 19 Dec 2026 02:29:50 GMT
ENTRYPOINT ["docker-php-entrypoint"]
# Sat, 19 Dec 2026 02:29:50 GMT
STOPSIGNAL SIGWINCH
# Sat, 19 Dec 2026 02:29:50 GMT
COPY apache2-foreground /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:29:50 GMT
WORKDIR /var/www/html
# Sat, 19 Dec 2026 02:29:50 GMT
EXPOSE map[80/tcp:{}]
# Sat, 19 Dec 2026 02:29:50 GMT
CMD ["apache2-foreground"]
# Sat, 19 Dec 2026 03:41:10 GMT
RUN set -eux; 		if command -v a2enmod; then 		a2enmod expires rewrite; 	fi; 		savedAptMark="$(apt-mark showmanual)"; 		apt-get update; 	apt-get install -y --no-install-recommends 		libavif-dev 		libfreetype6-dev 		libjpeg-dev 		libpng-dev 		libpq-dev 		libwebp-dev 		libzip-dev 	; 		docker-php-ext-configure gd 		--with-avif 		--with-freetype 		--with-jpeg=/usr 		--with-webp 	; 		docker-php-ext-install -j "$(nproc)" 		gd 		pdo_mysql 		pdo_pgsql 		zip 	; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	ldd "$(php -r 'echo ini_get("extension_dir");')"/*.so 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query -S 		| cut -d: -f1 		| sort -u 		| xargs -rt apt-mark manual; 		apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:41:10 GMT
RUN { 		echo 'opcache.memory_consumption=128'; 		echo 'opcache.interned_strings_buffer=8'; 		echo 'opcache.max_accelerated_files=4000'; 		echo 'opcache.revalidate_freq=60'; 	} > /usr/local/etc/php/conf.d/opcache-recommended.ini # buildkit
# Sat, 19 Dec 2026 03:41:11 GMT
RUN { 		echo 'output_buffering=true'; 	} > /usr/local/etc/php/conf.d/docker-php-drupal-recommended.ini # buildkit
# Sat, 19 Dec 2026 03:41:11 GMT
COPY /usr/bin/composer /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 03:41:11 GMT
ENV DRUPAL_VERSION=10.6.24
# Sat, 19 Dec 2026 03:41:11 GMT
ENV COMPOSER_ALLOW_SUPERUSER=1
# Sat, 19 Dec 2026 03:41:11 GMT
WORKDIR /opt/drupal
# Sat, 19 Dec 2026 03:41:17 GMT
RUN set -eux; 	export COMPOSER_HOME="$(mktemp -d)"; 	composer create-project --no-interaction "drupal/recommended-project:$DRUPAL_VERSION" ./; 	composer check-platform-reqs; 	chown -R www-data:www-data web/sites web/modules web/themes; 	rmdir /var/www/html; 	ln -sf /opt/drupal/web /var/www/html; 	rm -rf "$COMPOSER_HOME" # buildkit
# Sat, 19 Dec 2026 03:41:17 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/opt/drupal/vendor/bin
```

-	Layers:
	-	`sha256:e8aec582d9747d2837a39db4c7b4a443b1e28562159b1ad600f6237f25b83900`  
		Last Modified: Sat, 19 Dec 2026 01:15:56 GMT  
		Size: 28.2 MB (28154115 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6ea9b5167962ee310287220684ed24a63bc66ae96dec58891ec66f3eef67679b`  
		Last Modified: Sat, 19 Dec 2026 02:23:12 GMT  
		Size: 225.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1f2269fa23e1bcca2f28a4a3e2581933ee1ce505b9429039112cbc6f16776583`  
		Last Modified: Sat, 19 Dec 2026 02:23:15 GMT  
		Size: 98.0 MB (98005999 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:edaa7b9da88f6e0620789bff55bd0f7d457a578f50bfb6cca0df706c0ca3baf0`  
		Last Modified: Sat, 19 Dec 2026 02:23:12 GMT  
		Size: 222.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a3781122c5dcb5f7244715ef2dd36e04306e661ac6a93578c0dcab3f90800826`  
		Last Modified: Sat, 19 Dec 2026 02:23:13 GMT  
		Size: 20.2 MB (20194635 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ba1b3173fd1feb0fc1f732e12319d4cb7e119d2eb1411bc978d5cc530d96da15`  
		Last Modified: Sat, 19 Dec 2026 02:23:13 GMT  
		Size: 431.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f56a95d831a747c7a032ffae994bb84e85b66f0b026506666f40c3ba912dd336`  
		Last Modified: Sat, 19 Dec 2026 02:23:13 GMT  
		Size: 482.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4247a5893e3d55a9df12b82edb11713b35c877254a08873113dc90c602c7a6c9`  
		Last Modified: Sat, 19 Dec 2026 02:30:03 GMT  
		Size: 14.1 MB (14112032 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dcb348d4eac991d1a117c6d3161300556510fdfa60bc00051d2ce3935236ad47`  
		Last Modified: Sat, 19 Dec 2026 02:30:02 GMT  
		Size: 486.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:25a56ee5804131f474a01daf73a527f4c48e2f2d22e397b957e461f6375efc6d`  
		Last Modified: Sat, 19 Dec 2026 02:30:03 GMT  
		Size: 13.4 MB (13371032 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a3dd5d641502f4a8d2cfcd4e3d6ecd34b1468211dbfb3e6f92f30f29122f56ac`  
		Last Modified: Sat, 19 Dec 2026 02:30:02 GMT  
		Size: 2.5 KB (2460 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fbd3177ffeca3cbffb72bbc251ccdc90cec12d9d9087a82c787080530d4e2c31`  
		Last Modified: Sat, 19 Dec 2026 02:30:03 GMT  
		Size: 247.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98fa4e834233448a7f40910fc12656ce1e908c8b13c7fb690fd1bbe3e3ad653a`  
		Last Modified: Sat, 19 Dec 2026 02:30:04 GMT  
		Size: 242.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f4376612003d6e5ca60f54e8d4ccc7d1154a5834453c5da0c5707c60072811a5`  
		Last Modified: Sat, 19 Dec 2026 02:30:04 GMT  
		Size: 891.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c723cf1cc9aa60070289eef05ea9be08ed957ef216fef87d56c8b900513bd92f`  
		Last Modified: Sat, 19 Dec 2026 03:42:35 GMT  
		Size: 7.6 MB (7611876 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:006c439525c13337a4e435a6b3d95b855b1e543491604f40f35b884350b53396`  
		Last Modified: Sat, 19 Dec 2026 03:42:35 GMT  
		Size: 310.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:44a574d485529447309328bca6038ff74f801c1ad811c05a3bf5179ac5ec55c4`  
		Last Modified: Sat, 19 Dec 2026 03:42:35 GMT  
		Size: 256.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9517e2dfbd88b619899b261974ae19c51f4b8f0d3419136d404764f663c6f358`  
		Last Modified: Sat, 19 Dec 2026 03:42:35 GMT  
		Size: 882.1 KB (882090 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f5d78d40898adca8ac3b3fe3b85c3c39c5309da2e56375ce9d376b7e49ee926`  
		Last Modified: Sat, 19 Dec 2026 03:42:36 GMT  
		Size: 114.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fe553b10fe206a8523450d5c0bd6f1b1448fb8f3640302505415b7ab65a4b615`  
		Last Modified: Sat, 19 Dec 2026 03:42:36 GMT  
		Size: 22.2 MB (22190512 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `drupal:10-apache-bookworm` - unknown; unknown

```console
$ docker pull drupal@sha256:23c6067f3b4ebfbbbf31f009583817635c14444c53b323137a7aad65b675eb75
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.3 MB (7323294 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:89f2603aacced40eddd1ec42c80783bab9f151e0faa07757dab58d41dd2cb432`

```dockerfile
```

-	Layers:
	-	`sha256:d2b4588525274fc3af8ee8fad3afb0b03e4d44a3955857778acf20da34720cb7`  
		Last Modified: Sat, 19 Dec 2026 03:42:35 GMT  
		Size: 7.3 MB (7279661 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:bb31fa16d72d44ec887d22bb967ec204243ac959917ad85871ae614dc6f020f7`  
		Last Modified: Sat, 19 Dec 2026 03:42:34 GMT  
		Size: 43.6 KB (43633 bytes)  
		MIME: application/vnd.in-toto+json

### `drupal:10-apache-bookworm` - linux; 386

```console
$ docker pull drupal@sha256:f60d2bfcc9d8c49e25685c1b88a2610d6cdffa00d5b9dbb9881aaf07c5c61b7a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **209.2 MB (209172114 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:40f1db168e3807cab6e9e1c6653941b8b47b6a247d9d9db84d18f0a323a02616`
-	Entrypoint: `["docker-php-entrypoint"]`
-	Default Command: `["apache2-foreground"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:16:37 GMT
RUN set -eux; 	{ 		echo 'Package: php*'; 		echo 'Pin: release *'; 		echo 'Pin-Priority: -1'; 	} > /etc/apt/preferences.d/no-debian-php # buildkit
# Sat, 19 Dec 2026 02:16:53 GMT
ENV PHPIZE_DEPS=autoconf 		dpkg-dev 		file 		g++ 		gcc 		libc-dev 		make 		pkgconf 		re2c
# Sat, 19 Dec 2026 02:16:53 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		$PHPIZE_DEPS 		ca-certificates 		curl 		xz-utils 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:16:53 GMT
ENV PHP_INI_DIR=/usr/local/etc/php
# Sat, 19 Dec 2026 02:16:53 GMT
RUN set -eux; 	mkdir -p "$PHP_INI_DIR/conf.d"; 	[ ! -d /var/www/html ]; 	mkdir -p /var/www/html; 	chown www-data:www-data /var/www/html; 	chmod 1777 /var/www/html # buildkit
# Sat, 19 Dec 2026 02:16:53 GMT
ENV APACHE_CONFDIR=/etc/apache2
# Sat, 19 Dec 2026 02:16:53 GMT
ENV APACHE_ENVVARS=/etc/apache2/envvars
# Sat, 19 Dec 2026 02:17:01 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends apache2; 	rm -rf /var/lib/apt/lists/*; 		sed -ri 's/^export ([^=]+)=(.*)$/: ${\1:=\2}\nexport \1/' "$APACHE_ENVVARS"; 		. "$APACHE_ENVVARS"; 	for dir in 		"$APACHE_LOCK_DIR" 		"$APACHE_RUN_DIR" 		"$APACHE_LOG_DIR" 		"$APACHE_RUN_DIR/socks" 	; do 		rm -rvf "$dir"; 		mkdir -p "$dir"; 		chown "$APACHE_RUN_USER:$APACHE_RUN_GROUP" "$dir"; 		chmod 1777 "$dir"; 	done; 		rm -rvf /var/www/html/*; 		ln -sfT /dev/stderr "$APACHE_LOG_DIR/error.log"; 	ln -sfT /dev/stdout "$APACHE_LOG_DIR/access.log"; 	ln -sfT /dev/stdout "$APACHE_LOG_DIR/other_vhosts_access.log"; 	chown -R --no-dereference "$APACHE_RUN_USER:$APACHE_RUN_GROUP" "$APACHE_LOG_DIR" # buildkit
# Sat, 19 Dec 2026 02:17:01 GMT
RUN a2dismod mpm_event && a2enmod mpm_prefork # buildkit
# Sat, 19 Dec 2026 02:17:01 GMT
RUN { 		echo '<FilesMatch \.php$>'; 		echo '\tSetHandler application/x-httpd-php'; 		echo '</FilesMatch>'; 		echo; 		echo 'DirectoryIndex disabled'; 		echo 'DirectoryIndex index.php index.html'; 		echo; 		echo '<Directory /var/www/>'; 		echo '\tOptions -Indexes'; 		echo '\tAllowOverride All'; 		echo '</Directory>'; 	} | tee "$APACHE_CONFDIR/conf-available/docker-php.conf" 	&& a2enconf docker-php # buildkit
# Sat, 19 Dec 2026 02:17:01 GMT
ENV PHP_CFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Sat, 19 Dec 2026 02:17:01 GMT
ENV PHP_CPPFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Sat, 19 Dec 2026 02:17:01 GMT
ENV PHP_LDFLAGS=-Wl,-O1 -pie
# Sat, 19 Dec 2026 02:17:01 GMT
ENV GPG_KEYS=AFD8691FDAEDF03BDF6E460563F15A9B715376CA 9D7F99A0CB8F05C8A6958D6256A97AF7600A39A6 0616E93D95AF471243E26761770426E17EBBB3DD
# Sat, 19 Dec 2026 02:17:01 GMT
ENV PHP_VERSION=8.4.29
# Sat, 19 Dec 2026 02:17:01 GMT
ENV PHP_URL=https://www.php.net/distributions/php-8.4.29.tar.xz PHP_ASC_URL=https://www.php.net/distributions/php-8.4.29.tar.xz.asc
# Sat, 19 Dec 2026 02:17:01 GMT
ENV PHP_SHA256=f9b561a9990affaf48d0bec376a6b8c15c3324db0eac178b2a90a31bd285db47
# Sat, 19 Dec 2026 02:24:27 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends gnupg; 	rm -rf /var/lib/apt/lists/*; 		mkdir -p /usr/src; 	cd /usr/src; 		curl -fsSL -o php.tar.xz "$PHP_URL"; 		if [ -n "$PHP_SHA256" ]; then 		echo "$PHP_SHA256 *php.tar.xz" | sha256sum -c -; 	fi; 		curl -fsSL -o php.tar.xz.asc "$PHP_ASC_URL"; 	export GNUPGHOME="$(mktemp -d)"; 	for key in $GPG_KEYS; do 		gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	done; 	gpg --batch --verify php.tar.xz.asc php.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false # buildkit
# Sat, 19 Dec 2026 02:24:27 GMT
COPY docker-php-source /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:27:21 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		apache2-dev 		libargon2-dev 		libcurl4-openssl-dev 		libonig-dev 		libreadline-dev 		libsodium-dev 		libsqlite3-dev 		libssl-dev 		libxml2-dev 		zlib1g-dev 	; 		export 		CFLAGS="$PHP_CFLAGS" 		CPPFLAGS="$PHP_CPPFLAGS" 		LDFLAGS="$PHP_LDFLAGS" 		PHP_BUILD_PROVIDER='https://github.com/docker-library/php' 		PHP_UNAME='Linux - Docker' 	; 	docker-php-source extract; 	cd /usr/src/php; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	debMultiarch="$(dpkg-architecture --query DEB_BUILD_MULTIARCH)"; 	if [ ! -d /usr/include/curl ]; then 		ln -sT "/usr/include/$debMultiarch/curl" /usr/local/include/curl; 	fi; 	case "$gnuArch" in 		'i686-linux-'*) 			export 				CFLAGS="$CFLAGS -msse2 -mfpmath=sse" 				CPPFLAGS="$CPPFLAGS -msse2 -mfpmath=sse" 			; 			;; 	esac; 	test "$PHP_INI_DIR" != "${PHP_INI_DIR%/php}"; 	./configure 		--build="$gnuArch" 		--sysconfdir="${PHP_INI_DIR%/php}" 		--with-config-file-path="$PHP_INI_DIR" 		--with-config-file-scan-dir="$PHP_INI_DIR/conf.d" 				--enable-option-checking=fatal 				--with-mhash 				--with-pic 				--enable-mbstring 		--enable-mysqlnd 		--with-password-argon2 		--with-sodium=shared 		--with-pdo-sqlite=/usr 		--with-sqlite3=/usr 				--with-curl 		--with-iconv 		--with-openssl 		--with-readline 		--with-zlib 				--disable-phpdbg 				--with-pear 				--with-libdir="lib/$debMultiarch" 				--disable-cgi 				--with-apxs2 	; 	make -j "$(nproc)"; 	find -type f -name '*.a' -delete; 	make install; 	find 		/usr/local 		-type f 		-perm '/0111' 		-exec sh -euxc ' 			strip --strip-all "$@" || : 		' -- '{}' + 	; 	make clean; 		cp -v php.ini-* "$PHP_INI_DIR/"; 		cd /; 	docker-php-source delete; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -rt dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		pecl update-channels; 	rm -rf /tmp/pear ~/.pearrc; 		php --version # buildkit
# Sat, 19 Dec 2026 02:27:21 GMT
COPY docker-php-ext-* docker-php-entrypoint /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:27:21 GMT
RUN docker-php-ext-enable opcache # buildkit
# Sat, 19 Dec 2026 02:27:21 GMT
RUN docker-php-ext-enable sodium # buildkit
# Sat, 19 Dec 2026 02:27:21 GMT
ENTRYPOINT ["docker-php-entrypoint"]
# Sat, 19 Dec 2026 02:27:21 GMT
STOPSIGNAL SIGWINCH
# Sat, 19 Dec 2026 02:27:21 GMT
COPY apache2-foreground /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:27:21 GMT
WORKDIR /var/www/html
# Sat, 19 Dec 2026 02:27:21 GMT
EXPOSE map[80/tcp:{}]
# Sat, 19 Dec 2026 02:27:21 GMT
CMD ["apache2-foreground"]
# Sat, 19 Dec 2026 03:27:18 GMT
RUN set -eux; 		if command -v a2enmod; then 		a2enmod expires rewrite; 	fi; 		savedAptMark="$(apt-mark showmanual)"; 		apt-get update; 	apt-get install -y --no-install-recommends 		libavif-dev 		libfreetype6-dev 		libjpeg-dev 		libpng-dev 		libpq-dev 		libwebp-dev 		libzip-dev 	; 		docker-php-ext-configure gd 		--with-avif 		--with-freetype 		--with-jpeg=/usr 		--with-webp 	; 		docker-php-ext-install -j "$(nproc)" 		gd 		pdo_mysql 		pdo_pgsql 		zip 	; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	ldd "$(php -r 'echo ini_get("extension_dir");')"/*.so 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query -S 		| cut -d: -f1 		| sort -u 		| xargs -rt apt-mark manual; 		apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:27:18 GMT
RUN { 		echo 'opcache.memory_consumption=128'; 		echo 'opcache.interned_strings_buffer=8'; 		echo 'opcache.max_accelerated_files=4000'; 		echo 'opcache.revalidate_freq=60'; 	} > /usr/local/etc/php/conf.d/opcache-recommended.ini # buildkit
# Sat, 19 Dec 2026 03:27:18 GMT
RUN { 		echo 'output_buffering=true'; 	} > /usr/local/etc/php/conf.d/docker-php-drupal-recommended.ini # buildkit
# Sat, 19 Dec 2026 03:27:18 GMT
COPY /usr/bin/composer /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 03:27:18 GMT
ENV DRUPAL_VERSION=10.6.24
# Sat, 19 Dec 2026 03:27:18 GMT
ENV COMPOSER_ALLOW_SUPERUSER=1
# Sat, 19 Dec 2026 03:27:18 GMT
WORKDIR /opt/drupal
# Sat, 19 Dec 2026 03:27:24 GMT
RUN set -eux; 	export COMPOSER_HOME="$(mktemp -d)"; 	composer create-project --no-interaction "drupal/recommended-project:$DRUPAL_VERSION" ./; 	composer check-platform-reqs; 	chown -R www-data:www-data web/sites web/modules web/themes; 	rmdir /var/www/html; 	ln -sf /opt/drupal/web /var/www/html; 	rm -rf "$COMPOSER_HOME" # buildkit
# Sat, 19 Dec 2026 03:27:24 GMT
ENV PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/opt/drupal/vendor/bin
```

-	Layers:
	-	`sha256:ce502e81c411fea7dc8dc984a1aa077481403e8bf74efaf5e9f0ce2b6882a5f3`  
		Last Modified: Sat, 19 Dec 2026 01:16:22 GMT  
		Size: 29.2 MB (29242517 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fb9ab592cfdfac205df506a42e82baff0be9d5673d52d5d03edd956d9b5db618`  
		Last Modified: Sat, 19 Dec 2026 02:20:13 GMT  
		Size: 225.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:049dda3d55d5496528db0305d96adcea33365b0dce91249e8f8fcf132a5e8c6d`  
		Last Modified: Sat, 19 Dec 2026 02:20:40 GMT  
		Size: 101.4 MB (101355071 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5d7d54d2ef1368d216e52c6296ed86f8f36856b72b3e503967eb8b42cd2a1aef`  
		Last Modified: Sat, 19 Dec 2026 02:20:37 GMT  
		Size: 223.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cfd043e6a746e2c7393df86c0a2232b71d8d617282bb899e4794682058cc895d`  
		Last Modified: Sat, 19 Dec 2026 02:20:38 GMT  
		Size: 20.7 MB (20686737 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f35e88efa5bdc49d2ff646d35543d397ee9b1d8a28ee2515cee8f206d604d59a`  
		Last Modified: Sat, 19 Dec 2026 02:20:37 GMT  
		Size: 428.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e6241a3ded85222fcfc63a5dbd80738b32dfe3a4f5149f421aaa8f66fc1dd324`  
		Last Modified: Sat, 19 Dec 2026 02:20:38 GMT  
		Size: 482.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f14a47b9f1f10121e4f29a89dc43ccae809dd8d4b35c14232a106b8df5da315d`  
		Last Modified: Sat, 19 Dec 2026 02:27:34 GMT  
		Size: 14.1 MB (14111490 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a672e8d98fe0f285540a9bccbe600866505229fe62ea723ff4acb26ecde51caf`  
		Last Modified: Sat, 19 Dec 2026 02:27:34 GMT  
		Size: 486.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:07fa4f69c766ee451da0222874538ac2d597a8cf13aeec00d0177ba0522f511b`  
		Last Modified: Sat, 19 Dec 2026 02:27:34 GMT  
		Size: 14.1 MB (14134789 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b5437dcbcc003a4f5ecb3e09a231d21aa1eb4ba73ab1ead86ee07d004f3ce887`  
		Last Modified: Sat, 19 Dec 2026 02:27:33 GMT  
		Size: 2.5 KB (2460 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ee45ba64ce8cf1adb3b6822fec018ad6d9835e18a0cba7db83f7fffaaa647a6b`  
		Last Modified: Sat, 19 Dec 2026 02:27:34 GMT  
		Size: 247.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:25258ae4276e07c061a179223fafeb7b8b59df368a5d4162bc0da82952418c29`  
		Last Modified: Sat, 19 Dec 2026 02:27:35 GMT  
		Size: 243.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ad52b53c6940a3e0f861c80467e322612705be03445d9e6a8fed3bb5d5afa505`  
		Last Modified: Sat, 19 Dec 2026 02:27:35 GMT  
		Size: 889.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:93b429a6816738018f23d6351902f4e48f781acc47572d859ccbdbedd75ad998`  
		Last Modified: Sat, 19 Dec 2026 03:28:26 GMT  
		Size: 6.6 MB (6562530 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:70da73d3e87b98ee43ce25f25f1f95be59c0c5b86b7f2ab66379086f5f23f804`  
		Last Modified: Sat, 19 Dec 2026 03:28:26 GMT  
		Size: 311.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:093b8685ecb106d913c61d969a9f791dd1ba84c33808a75a61bd545869941f4f`  
		Last Modified: Sat, 19 Dec 2026 03:28:26 GMT  
		Size: 255.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f7bdd8cdf3f3b7bca3d20b353be1f9eff7bac592e6b58b2040cbc431dffbe2da`  
		Last Modified: Sat, 19 Dec 2026 03:28:26 GMT  
		Size: 882.1 KB (882085 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:65ea520b796a1a5d02d8ba30c584f19bdf29759d5807fedf399434bfa55a5e71`  
		Last Modified: Sat, 19 Dec 2026 03:28:27 GMT  
		Size: 115.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aafe09befcd2ec985d072f5d15c7ed95b55369dd333b00861814b851744c4857`  
		Last Modified: Sat, 19 Dec 2026 03:28:28 GMT  
		Size: 22.2 MB (22190499 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `drupal:10-apache-bookworm` - unknown; unknown

```console
$ docker pull drupal@sha256:19e6f52c1335d11a9a2c729dd72ad728571b06bc5199bc588ac35ada8efb2951
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.3 MB (7264428 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fcd63aae5adaf78adf40b7e9c122dc0dc25e454070b77f8ba474bc35556a4030`

```dockerfile
```

-	Layers:
	-	`sha256:dec5f46a0e65505a44185b7afb47b61c05b8b2f4e27319d7a47bfcd084697951`  
		Last Modified: Sat, 19 Dec 2026 03:28:26 GMT  
		Size: 7.2 MB (7221042 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a03cc1831f3e398bfe3088257d5f47eac7d215214c0eed9a3563f02e0c78d3f0`  
		Last Modified: Sat, 19 Dec 2026 03:28:26 GMT  
		Size: 43.4 KB (43386 bytes)  
		MIME: application/vnd.in-toto+json

### `drupal:10-apache-bookworm` - linux; ppc64le

```console
$ docker pull drupal@sha256:000099af9f3b19d88969bb526c8b3a15309d103f2fb8fd83c1adb9df9c4f4d4c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **226.3 MB (226303987 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dad04e51c87bdd32e4835104712aedeb75e25fcf3c834537e30647e7fbc912a8`
-	Entrypoint: `["docker-php-entrypoint"]`
-	Default Command: `["apache2-foreground"]`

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
ENV APACHE_CONFDIR=/etc/apache2
# Thu, 17 Dec 2026 14:58:10 GMT
ENV APACHE_ENVVARS=/etc/apache2/envvars
# Thu, 17 Dec 2026 14:58:31 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends apache2; 	rm -rf /var/lib/apt/lists/*; 		sed -ri 's/^export ([^=]+)=(.*)$/: ${\1:=\2}\nexport \1/' "$APACHE_ENVVARS"; 		. "$APACHE_ENVVARS"; 	for dir in 		"$APACHE_LOCK_DIR" 		"$APACHE_RUN_DIR" 		"$APACHE_LOG_DIR" 		"$APACHE_RUN_DIR/socks" 	; do 		rm -rvf "$dir"; 		mkdir -p "$dir"; 		chown "$APACHE_RUN_USER:$APACHE_RUN_GROUP" "$dir"; 		chmod 1777 "$dir"; 	done; 		rm -rvf /var/www/html/*; 		ln -sfT /dev/stderr "$APACHE_LOG_DIR/error.log"; 	ln -sfT /dev/stdout "$APACHE_LOG_DIR/access.log"; 	ln -sfT /dev/stdout "$APACHE_LOG_DIR/other_vhosts_access.log"; 	chown -R --no-dereference "$APACHE_RUN_USER:$APACHE_RUN_GROUP" "$APACHE_LOG_DIR" # buildkit
# Thu, 17 Dec 2026 14:58:32 GMT
RUN a2dismod mpm_event && a2enmod mpm_prefork # buildkit
# Thu, 17 Dec 2026 14:58:33 GMT
RUN { 		echo '<FilesMatch \.php$>'; 		echo '\tSetHandler application/x-httpd-php'; 		echo '</FilesMatch>'; 		echo; 		echo 'DirectoryIndex disabled'; 		echo 'DirectoryIndex index.php index.html'; 		echo; 		echo '<Directory /var/www/>'; 		echo '\tOptions -Indexes'; 		echo '\tAllowOverride All'; 		echo '</Directory>'; 	} | tee "$APACHE_CONFDIR/conf-available/docker-php.conf" 	&& a2enconf docker-php # buildkit
# Thu, 17 Dec 2026 14:58:33 GMT
ENV PHP_CFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Thu, 17 Dec 2026 14:58:33 GMT
ENV PHP_CPPFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Thu, 17 Dec 2026 14:58:33 GMT
ENV PHP_LDFLAGS=-Wl,-O1 -pie
# Thu, 17 Dec 2026 14:58:33 GMT
ENV GPG_KEYS=AFD8691FDAEDF03BDF6E460563F15A9B715376CA 9D7F99A0CB8F05C8A6958D6256A97AF7600A39A6 0616E93D95AF471243E26761770426E17EBBB3DD
# Thu, 17 Dec 2026 14:58:33 GMT
ENV PHP_VERSION=8.4.29
# Thu, 17 Dec 2026 14:58:33 GMT
ENV PHP_URL=https://www.php.net/distributions/php-8.4.29.tar.xz PHP_ASC_URL=https://www.php.net/distributions/php-8.4.29.tar.xz.asc
# Thu, 17 Dec 2026 14:58:33 GMT
ENV PHP_SHA256=f9b561a9990affaf48d0bec376a6b8c15c3324db0eac178b2a90a31bd285db47
# Thu, 17 Dec 2026 16:49:59 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends gnupg; 	rm -rf /var/lib/apt/lists/*; 		mkdir -p /usr/src; 	cd /usr/src; 		curl -fsSL -o php.tar.xz "$PHP_URL"; 		if [ -n "$PHP_SHA256" ]; then 		echo "$PHP_SHA256 *php.tar.xz" | sha256sum -c -; 	fi; 		curl -fsSL -o php.tar.xz.asc "$PHP_ASC_URL"; 	export GNUPGHOME="$(mktemp -d)"; 	for key in $GPG_KEYS; do 		gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	done; 	gpg --batch --verify php.tar.xz.asc php.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false # buildkit
# Thu, 17 Dec 2026 16:50:00 GMT
COPY docker-php-source /usr/local/bin/ # buildkit
# Thu, 17 Dec 2026 16:56:51 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		apache2-dev 		libargon2-dev 		libcurl4-openssl-dev 		libonig-dev 		libreadline-dev 		libsodium-dev 		libsqlite3-dev 		libssl-dev 		libxml2-dev 		zlib1g-dev 	; 		export 		CFLAGS="$PHP_CFLAGS" 		CPPFLAGS="$PHP_CPPFLAGS" 		LDFLAGS="$PHP_LDFLAGS" 		PHP_BUILD_PROVIDER='https://github.com/docker-library/php' 		PHP_UNAME='Linux - Docker' 	; 	docker-php-source extract; 	cd /usr/src/php; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	debMultiarch="$(dpkg-architecture --query DEB_BUILD_MULTIARCH)"; 	if [ ! -d /usr/include/curl ]; then 		ln -sT "/usr/include/$debMultiarch/curl" /usr/local/include/curl; 	fi; 	case "$gnuArch" in 		'i686-linux-'*) 			export 				CFLAGS="$CFLAGS -msse2 -mfpmath=sse" 				CPPFLAGS="$CPPFLAGS -msse2 -mfpmath=sse" 			; 			;; 	esac; 	test "$PHP_INI_DIR" != "${PHP_INI_DIR%/php}"; 	./configure 		--build="$gnuArch" 		--sysconfdir="${PHP_INI_DIR%/php}" 		--with-config-file-path="$PHP_INI_DIR" 		--with-config-file-scan-dir="$PHP_INI_DIR/conf.d" 				--enable-option-checking=fatal 				--with-mhash 				--with-pic 				--enable-mbstring 		--enable-mysqlnd 		--with-password-argon2 		--with-sodium=shared 		--with-pdo-sqlite=/usr 		--with-sqlite3=/usr 				--with-curl 		--with-iconv 		--with-openssl 		--with-readline 		--with-zlib 				--disable-phpdbg 				--with-pear 				--with-libdir="lib/$debMultiarch" 				--disable-cgi 				--with-apxs2 	; 	make -j "$(nproc)"; 	find -type f -name '*.a' -delete; 	make install; 	find 		/usr/local 		-type f 		-perm '/0111' 		-exec sh -euxc ' 			strip --strip-all "$@" || : 		' -- '{}' + 	; 	make clean; 		cp -v php.ini-* "$PHP_INI_DIR/"; 		cd /; 	docker-php-source delete; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -rt dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		pecl update-channels; 	rm -rf /tmp/pear ~/.pearrc; 		php --version # buildkit
# Thu, 17 Dec 2026 16:56:51 GMT
COPY docker-php-ext-* docker-php-entrypoint /usr/local/bin/ # buildkit
# Thu, 17 Dec 2026 16:56:52 GMT
RUN docker-php-ext-enable opcache # buildkit
# Thu, 17 Dec 2026 16:56:52 GMT
RUN docker-php-ext-enable sodium # buildkit
# Thu, 17 Dec 2026 16:56:52 GMT
ENTRYPOINT ["docker-php-entrypoint"]
# Thu, 17 Dec 2026 16:56:52 GMT
STOPSIGNAL SIGWINCH
# Thu, 17 Dec 2026 16:56:53 GMT
COPY apache2-foreground /usr/local/bin/ # buildkit
# Thu, 17 Dec 2026 16:56:53 GMT
WORKDIR /var/www/html
# Thu, 17 Dec 2026 16:56:53 GMT
EXPOSE map[80/tcp:{}]
# Thu, 17 Dec 2026 16:56:53 GMT
CMD ["apache2-foreground"]
# Fri, 18 Dec 2026 23:14:17 GMT
RUN set -eux; 		if command -v a2enmod; then 		a2enmod expires rewrite; 	fi; 		savedAptMark="$(apt-mark showmanual)"; 		apt-get update; 	apt-get install -y --no-install-recommends 		libavif-dev 		libfreetype6-dev 		libjpeg-dev 		libpng-dev 		libpq-dev 		libwebp-dev 		libzip-dev 	; 		docker-php-ext-configure gd 		--with-avif 		--with-freetype 		--with-jpeg=/usr 		--with-webp 	; 		docker-php-ext-install -j "$(nproc)" 		gd 		pdo_mysql 		pdo_pgsql 		zip 	; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	ldd "$(php -r 'echo ini_get("extension_dir");')"/*.so 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query -S 		| cut -d: -f1 		| sort -u 		| xargs -rt apt-mark manual; 		apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 18 Dec 2026 23:14:17 GMT
RUN { 		echo 'opcache.memory_consumption=128'; 		echo 'opcache.interned_strings_buffer=8'; 		echo 'opcache.max_accelerated_files=4000'; 		echo 'opcache.revalidate_freq=60'; 	} > /usr/local/etc/php/conf.d/opcache-recommended.ini # buildkit
# Fri, 18 Dec 2026 23:14:17 GMT
RUN { 		echo 'output_buffering=true'; 	} > /usr/local/etc/php/conf.d/docker-php-drupal-recommended.ini # buildkit
# Fri, 18 Dec 2026 23:14:18 GMT
COPY /usr/bin/composer /usr/local/bin/ # buildkit
# Fri, 18 Dec 2026 23:14:18 GMT
ENV DRUPAL_VERSION=10.6.24
# Fri, 18 Dec 2026 23:14:18 GMT
ENV COMPOSER_ALLOW_SUPERUSER=1
# Fri, 18 Dec 2026 23:14:18 GMT
WORKDIR /opt/drupal
# Fri, 18 Dec 2026 23:46:37 GMT
RUN set -eux; 	export COMPOSER_HOME="$(mktemp -d)"; 	composer create-project --no-interaction "drupal/recommended-project:$DRUPAL_VERSION" ./; 	composer check-platform-reqs; 	chown -R www-data:www-data web/sites web/modules web/themes; 	rmdir /var/www/html; 	ln -sf /opt/drupal/web /var/www/html; 	rm -rf "$COMPOSER_HOME" # buildkit
# Fri, 18 Dec 2026 23:46:37 GMT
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
	-	`sha256:ca373618af942ba9804f56ff6c5915f176fff1592df6315f000cfbe65799d9ef`  
		Last Modified: Thu, 17 Dec 2026 15:06:09 GMT  
		Size: 21.4 MB (21351248 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:52bc78bf855318fbcfb1dcef9fa8a5e25ec846671b80153985edcf0ac29291f9`  
		Last Modified: Thu, 17 Dec 2026 15:06:07 GMT  
		Size: 437.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cbb1ac2dfcc876b0e89d78841d008f35d2b0240886d002a3774749c0f0476b17`  
		Last Modified: Thu, 17 Dec 2026 15:06:08 GMT  
		Size: 488.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3204529752549ad95127e15ff6f7524d7eaa968eeda96324e292582f0da04639`  
		Last Modified: Thu, 17 Dec 2026 16:57:29 GMT  
		Size: 14.1 MB (14112148 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1dc73b7a09df4e53d0df305d5ada2fc577afb03a705ade2db462a620995d7ed7`  
		Last Modified: Thu, 17 Dec 2026 16:57:28 GMT  
		Size: 485.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f1d6eef454f6cc9d0d5471fdcf58c17042a1c813f10fb7fd125d13767e0d6e17`  
		Last Modified: Thu, 17 Dec 2026 16:57:29 GMT  
		Size: 17.4 MB (17439599 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9fbcd45ebc83fc5fb447f1639b7d3f6afcd5b6cd2546ff949ecbce3c90bc27a2`  
		Last Modified: Thu, 17 Dec 2026 16:57:29 GMT  
		Size: 2.5 KB (2460 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5fb8c95fe2d9aaac99aa5b7fed1767c6658771220a6e2a67055ed08315c8ec42`  
		Last Modified: Thu, 17 Dec 2026 16:57:30 GMT  
		Size: 251.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:94f34117f5908d38f78d45e00b70667dccd8dd663f9eefec28177fe6a0df811d`  
		Last Modified: Thu, 17 Dec 2026 16:57:30 GMT  
		Size: 246.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5ee926195f36c4e2b06b4aecc96f30831d60f930bea727cece7bf387ecd05686`  
		Last Modified: Thu, 17 Dec 2026 16:57:31 GMT  
		Size: 890.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1b6f543deab819257fcbf474c6e436e1bae711635d6fa2f4705a7e07df8ba4a8`  
		Last Modified: Fri, 18 Dec 2026 23:16:59 GMT  
		Size: 8.2 MB (8236047 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2a7b19fdb97107bce8eeca057f74647fb9c6b0fe8d6f2986bf6e464b4294678d`  
		Last Modified: Fri, 18 Dec 2026 23:16:58 GMT  
		Size: 315.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:355e322757eb9a4f9135e91f994d6f0a2902af2f6468c38f0f10e99b2954b63a`  
		Last Modified: Fri, 18 Dec 2026 23:16:58 GMT  
		Size: 259.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cba62ea8098f0870974b76b4069f61cabf466bff34919c7a31cc759b86f67db2`  
		Last Modified: Fri, 18 Dec 2026 23:16:58 GMT  
		Size: 882.1 KB (882083 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:87ff17aa9ff64476959d526d79a5ce7695bd9db2a49e2f3b731589153c18f0a4`  
		Last Modified: Fri, 18 Dec 2026 23:16:59 GMT  
		Size: 115.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c8d18dac2cacb6aaaf5921ef70c602b033a283b24e7cbbf7c11dae8731ed4b48`  
		Last Modified: Fri, 18 Dec 2026 23:48:53 GMT  
		Size: 22.2 MB (22190493 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `drupal:10-apache-bookworm` - unknown; unknown

```console
$ docker pull drupal@sha256:b4c7dd5ad01411b2b73a715c2ce7793f195f30a348a28789107a2456c555a78b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.3 MB (7270741 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:19f470e26da03296f27bbbae18af9b92e83b6552592b65ae61cece384b04f99e`

```dockerfile
```

-	Layers:
	-	`sha256:f4bfc4c83c45f6c5c4fa0775585f3028cdc4e934a539ee5c7f7b9e524c73660f`  
		Last Modified: Fri, 18 Dec 2026 23:48:52 GMT  
		Size: 7.2 MB (7227228 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:00f54890cb156cbbf21652351eaf239f89bb8623aac1cb18697fc5b70d2454f0`  
		Last Modified: Fri, 18 Dec 2026 23:48:52 GMT  
		Size: 43.5 KB (43513 bytes)  
		MIME: application/vnd.in-toto+json
