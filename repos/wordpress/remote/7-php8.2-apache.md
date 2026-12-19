## `wordpress:7-php8.2-apache`

```console
$ docker pull wordpress@sha256:3069b8003d8390604df8d077c47483a9426458f62bd7d4b99563d89276a06549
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

### `wordpress:7-php8.2-apache` - linux; amd64

```console
$ docker pull wordpress@sha256:f094b54fa395f37516532c0d3e52d212a2522fbc7f1f7055d6936d388cfc4ecf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **281.5 MB (281512415 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e1e18e66d4e2e184ba612c6e2b728ac5de83a1d49a1c9102c6637e9a8563bcd3`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["apache2-foreground"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:18:42 GMT
RUN set -eux; 	{ 		echo 'Package: php*'; 		echo 'Pin: release *'; 		echo 'Pin-Priority: -1'; 	} > /etc/apt/preferences.d/no-debian-php # buildkit
# Sat, 19 Dec 2026 02:18:58 GMT
ENV PHPIZE_DEPS=autoconf 		dpkg-dev 		file 		g++ 		gcc 		libc-dev 		make 		pkgconf 		re2c
# Sat, 19 Dec 2026 02:18:58 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		$PHPIZE_DEPS 		ca-certificates 		curl 		xz-utils 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 02:18:58 GMT
ENV PHP_INI_DIR=/usr/local/etc/php
# Sat, 19 Dec 2026 02:18:58 GMT
RUN set -eux; 	mkdir -p "$PHP_INI_DIR/conf.d"; 	[ ! -d /var/www/html ]; 	mkdir -p /var/www/html; 	chown www-data:www-data /var/www/html; 	chmod 1777 /var/www/html # buildkit
# Sat, 19 Dec 2026 02:18:58 GMT
ENV APACHE_CONFDIR=/etc/apache2
# Sat, 19 Dec 2026 02:18:58 GMT
ENV APACHE_ENVVARS=/etc/apache2/envvars
# Sat, 19 Dec 2026 02:19:03 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends apache2; 	apt-get dist-clean; 		sed -ri 's/^export ([^=]+)=(.*)$/: ${\1:=\2}\nexport \1/' "$APACHE_ENVVARS"; 		. "$APACHE_ENVVARS"; 	for dir in 		"$APACHE_LOCK_DIR" 		"$APACHE_RUN_DIR" 		"$APACHE_LOG_DIR" 		"$APACHE_RUN_DIR/socks" 	; do 		rm -rvf "$dir"; 		mkdir -p "$dir"; 		chown "$APACHE_RUN_USER:$APACHE_RUN_GROUP" "$dir"; 		chmod 1777 "$dir"; 	done; 		rm -rvf /var/www/html/*; 		ln -sfT /dev/stderr "$APACHE_LOG_DIR/error.log"; 	ln -sfT /dev/stdout "$APACHE_LOG_DIR/access.log"; 	ln -sfT /dev/stdout "$APACHE_LOG_DIR/other_vhosts_access.log"; 	chown -R --no-dereference "$APACHE_RUN_USER:$APACHE_RUN_GROUP" "$APACHE_LOG_DIR" # buildkit
# Sat, 19 Dec 2026 02:19:04 GMT
RUN a2dismod mpm_event && a2enmod mpm_prefork # buildkit
# Sat, 19 Dec 2026 02:19:04 GMT
RUN { 		echo '<FilesMatch \.php$>'; 		echo '\tSetHandler application/x-httpd-php'; 		echo '</FilesMatch>'; 		echo; 		echo 'DirectoryIndex disabled'; 		echo 'DirectoryIndex index.php index.html'; 		echo; 		echo '<Directory /var/www/>'; 		echo '\tOptions -Indexes'; 		echo '\tAllowOverride All'; 		echo '</Directory>'; 	} | tee "$APACHE_CONFDIR/conf-available/docker-php.conf" 	&& a2enconf docker-php # buildkit
# Sat, 19 Dec 2026 02:19:04 GMT
ENV PHP_CFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Sat, 19 Dec 2026 02:19:04 GMT
ENV PHP_CPPFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Sat, 19 Dec 2026 02:19:04 GMT
ENV PHP_LDFLAGS=-Wl,-O1 -pie
# Sat, 19 Dec 2026 02:19:04 GMT
ENV GPG_KEYS=39B641343D8C104B2B146DC3F9C39DC0B9698544 E60913E4DF209907D8E30D96659A97C9CF2A795A 1198C0117593497A5EC5C199286AF1F9897469DC
# Sat, 19 Dec 2026 02:19:04 GMT
ENV PHP_VERSION=8.2.37
# Sat, 19 Dec 2026 02:19:04 GMT
ENV PHP_URL=https://www.php.net/distributions/php-8.2.37.tar.xz PHP_ASC_URL=https://www.php.net/distributions/php-8.2.37.tar.xz.asc
# Sat, 19 Dec 2026 02:19:04 GMT
ENV PHP_SHA256=aa378de49f461ec66f17e9f6ed6df755452744680fad67275df60e70b40c4263
# Sat, 19 Dec 2026 02:28:19 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends gnupg; 	apt-get dist-clean; 		mkdir -p /usr/src; 	cd /usr/src; 		curl -fsSL -o php.tar.xz "$PHP_URL"; 		if [ -n "$PHP_SHA256" ]; then 		echo "$PHP_SHA256 *php.tar.xz" | sha256sum -c -; 	fi; 		curl -fsSL -o php.tar.xz.asc "$PHP_ASC_URL"; 	export GNUPGHOME="$(mktemp -d)"; 	for key in $GPG_KEYS; do 		gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	done; 	gpg --batch --verify php.tar.xz.asc php.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false # buildkit
# Sat, 19 Dec 2026 02:28:19 GMT
COPY docker-php-source /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:30:38 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		apache2-dev 		libargon2-dev 		libcurl4-openssl-dev 		libonig-dev 		libreadline-dev 		libsodium-dev 		libsqlite3-dev 		libssl-dev 		libxml2-dev 		zlib1g-dev 	; 		export 		CFLAGS="$PHP_CFLAGS" 		CPPFLAGS="$PHP_CPPFLAGS" 		LDFLAGS="$PHP_LDFLAGS" 		PHP_BUILD_PROVIDER='https://github.com/docker-library/php' 		PHP_UNAME='Linux - Docker' 	; 	docker-php-source extract; 	cd /usr/src/php; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	debMultiarch="$(dpkg-architecture --query DEB_BUILD_MULTIARCH)"; 	if [ ! -d /usr/include/curl ]; then 		ln -sT "/usr/include/$debMultiarch/curl" /usr/local/include/curl; 	fi; 	case "$gnuArch" in 		'i686-linux-'*) 			export 				CFLAGS="$CFLAGS -msse2 -mfpmath=sse" 				CPPFLAGS="$CPPFLAGS -msse2 -mfpmath=sse" 			; 			;; 	esac; 	test "$PHP_INI_DIR" != "${PHP_INI_DIR%/php}"; 	./configure 		--build="$gnuArch" 		--sysconfdir="${PHP_INI_DIR%/php}" 		--with-config-file-path="$PHP_INI_DIR" 		--with-config-file-scan-dir="$PHP_INI_DIR/conf.d" 				--enable-option-checking=fatal 				--with-mhash 				--with-pic 				--enable-mbstring 		--enable-mysqlnd 		--with-password-argon2 		--with-sodium=shared 		--with-pdo-sqlite=/usr 		--with-sqlite3=/usr 				--with-curl 		--with-iconv 		--with-openssl 		--with-readline 		--with-zlib 				--disable-phpdbg 				--with-pear 				$(test "$gnuArch" = 'riscv64-linux-gnu' && echo '--without-pcre-jit') 		--with-libdir="lib/$debMultiarch" 				--disable-cgi 				--with-apxs2 	; 	make -j "$(nproc)"; 	find -type f -name '*.a' -delete; 	make install; 	find 		/usr/local 		-type f 		-perm '/0111' 		-exec sh -euxc ' 			strip --strip-all "$@" || : 		' -- '{}' + 	; 	make clean; 		cp -v php.ini-* "$PHP_INI_DIR/"; 		cd /; 	docker-php-source delete; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -rt dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		pecl update-channels; 	rm -rf /tmp/pear ~/.pearrc; 		php --version # buildkit
# Sat, 19 Dec 2026 02:30:38 GMT
COPY docker-php-ext-* docker-php-entrypoint /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:30:38 GMT
RUN docker-php-ext-enable opcache # buildkit
# Sat, 19 Dec 2026 02:30:38 GMT
RUN docker-php-ext-enable sodium # buildkit
# Sat, 19 Dec 2026 02:30:38 GMT
ENTRYPOINT ["docker-php-entrypoint"]
# Sat, 19 Dec 2026 02:30:38 GMT
STOPSIGNAL SIGWINCH
# Sat, 19 Dec 2026 02:30:38 GMT
COPY apache2-foreground /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:30:38 GMT
WORKDIR /var/www/html
# Sat, 19 Dec 2026 02:30:38 GMT
EXPOSE map[80/tcp:{}]
# Sat, 19 Dec 2026 02:30:38 GMT
CMD ["apache2-foreground"]
# Sat, 19 Dec 2026 03:24:27 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ghostscript 		libheif-plugin-aomenc 		libheif-plugin-x265 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:25:46 GMT
RUN set -ex; 		savedAptMark="$(apt-mark showmanual)"; 		apt-get update; 	apt-get install -y --no-install-recommends 		libavif-dev 		libfreetype6-dev 		libicu-dev 		libjpeg-dev 		libmagickwand-dev 		libpng-dev 		libwebp-dev 		libzip-dev 	; 		docker-php-ext-configure gd 		--with-avif 		--with-freetype 		--with-jpeg 		--with-webp 	; 	docker-php-ext-install -j "$(nproc)" 		bcmath 		exif 		gd 		intl 		mysqli 		zip 	; 	pecl install imagick-3.8.1; 	docker-php-ext-enable imagick; 	rm -r /tmp/pear; 		out="$(php -r 'exit(0);')"; 	[ -z "$out" ]; 	err="$(php -r 'exit(0);' 3>&1 1>&2 2>&3)"; 	[ -z "$err" ]; 		extDir="$(php -r 'echo ini_get("extension_dir");')"; 	[ -d "$extDir" ]; 	apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	ldd "$extDir"/*.so 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -rt apt-mark manual; 		apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		! { ldd "$extDir"/*.so | grep 'not found'; }; 	err="$(php --version 3>&1 1>&2 2>&3)"; 	[ -z "$err" ] # buildkit
# Sat, 19 Dec 2026 03:25:46 GMT
RUN set -eux; 	{ 		echo 'opcache.memory_consumption=128'; 		echo 'opcache.interned_strings_buffer=8'; 		echo 'opcache.max_accelerated_files=4000'; 		echo 'opcache.revalidate_freq=2'; 	} > "$PHP_INI_DIR/conf.d/opcache-recommended.ini" # buildkit
# Sat, 19 Dec 2026 03:25:46 GMT
RUN set -eux; 	{ 		echo 'error_reporting = E_ERROR | E_WARNING | E_PARSE | E_CORE_ERROR | E_CORE_WARNING | E_COMPILE_ERROR | E_COMPILE_WARNING | E_RECOVERABLE_ERROR'; 		echo 'display_errors = Off'; 		echo 'display_startup_errors = Off'; 		echo 'log_errors = On'; 		echo 'error_log = /dev/stderr'; 		echo 'log_errors_max_len = 1024'; 		echo 'ignore_repeated_errors = On'; 		echo 'ignore_repeated_source = Off'; 		echo 'html_errors = Off'; 	} > "$PHP_INI_DIR/conf.d/error-logging.ini" # buildkit
# Sat, 19 Dec 2026 03:25:46 GMT
RUN set -eux; 	a2enmod rewrite expires; 		a2enmod remoteip; 	{ 		echo 'RemoteIPHeader X-Forwarded-For'; 		echo 'RemoteIPInternalProxy 10.0.0.0/8'; 		echo 'RemoteIPInternalProxy 172.16.0.0/12'; 		echo 'RemoteIPInternalProxy 192.168.0.0/16'; 		echo 'RemoteIPInternalProxy 169.254.0.0/16'; 		echo 'RemoteIPInternalProxy 127.0.0.0/8'; 	} > /etc/apache2/conf-available/remoteip.conf; 	a2enconf remoteip; 	find /etc/apache2 -type f -name '*.conf' -exec sed -ri 's/([[:space:]]*LogFormat[[:space:]]+"[^"]*)%h([^"]*")/\1%a\2/g' '{}' + # buildkit
# Sat, 19 Dec 2026 03:25:49 GMT
RUN set -eux; 	version='7.2'; 	sha1='c637150bf7f49be7027514ba96cc3ff5389caf40'; 		curl -o wordpress.tar.gz -fL "https://wordpress.org/wordpress-$version.tar.gz"; 	echo "$sha1 *wordpress.tar.gz" | sha1sum -c -; 		tar -xzf wordpress.tar.gz -C /usr/src/; 	rm wordpress.tar.gz; 		[ ! -e /usr/src/wordpress/.htaccess ]; 	{ 		echo '# BEGIN WordPress'; 		echo ''; 		echo 'RewriteEngine On'; 		echo 'RewriteRule .* - [E=HTTP_AUTHORIZATION:%{HTTP:Authorization}]'; 		echo 'RewriteBase /'; 		echo 'RewriteRule ^index\.php$ - [L]'; 		echo 'RewriteCond %{REQUEST_FILENAME} !-f'; 		echo 'RewriteCond %{REQUEST_FILENAME} !-d'; 		echo 'RewriteRule . /index.php [L]'; 		echo ''; 		echo '# END WordPress'; 	} > /usr/src/wordpress/.htaccess; 		chown -R www-data:www-data /usr/src/wordpress; 	mkdir wp-content; 	for dir in /usr/src/wordpress/wp-content/*/ cache; do 		dir="$(basename "${dir%/}")"; 		mkdir "wp-content/$dir"; 	done; 	chown -R www-data:www-data wp-content; 	chmod -R 1777 wp-content # buildkit
# Sat, 19 Dec 2026 03:25:49 GMT
VOLUME [/var/www/html]
# Sat, 19 Dec 2026 03:25:49 GMT
COPY --chown=www-data:www-data wp-config-docker.php /usr/src/wordpress/ # buildkit
# Sat, 19 Dec 2026 03:25:49 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 03:25:49 GMT
RUN ln -svfT docker-entrypoint.sh /usr/local/bin/docker-ensure-installed.sh # buildkit
# Sat, 19 Dec 2026 03:25:49 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 03:25:49 GMT
CMD ["apache2-foreground"]
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3c1efb9d82ee82b1eaac60f825e3a4fa6d0f58f870632fd9222d815a0c76c0d7`  
		Last Modified: Sat, 19 Dec 2026 02:21:55 GMT  
		Size: 225.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:82db5416ec0ee2748e7524e4579aff2d03151d128caac492c0338680d40f2f87`  
		Last Modified: Sat, 19 Dec 2026 02:21:58 GMT  
		Size: 117.8 MB (117798139 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b456e1bfbbcef6ce12daba4d0a5d885619d878e8b2d5d439d89006eeee27ac0e`  
		Last Modified: Sat, 19 Dec 2026 02:21:55 GMT  
		Size: 226.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:afe5d795af26d0895cce706f09d81c116a4aaa996c2295cac75dced37fa36840`  
		Last Modified: Sat, 19 Dec 2026 02:21:55 GMT  
		Size: 4.3 MB (4262334 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:76bde212cd43c9580d38f2f55ac52efef95121081a322dbd6fe69afef5af08e1`  
		Last Modified: Sat, 19 Dec 2026 02:21:56 GMT  
		Size: 431.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e456639255e1fa4dd94a73cca42574cd94befb822252cbeb1b9d8f9c662774fb`  
		Last Modified: Sat, 19 Dec 2026 02:21:56 GMT  
		Size: 486.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cc506e0f0fa1a6a5976676ec6f27f6803ccf1621379450007ffbc282053c6d65`  
		Last Modified: Sat, 19 Dec 2026 02:30:50 GMT  
		Size: 12.4 MB (12422066 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:35fce62a25be63c86595fbaa3b1fded6b7f1c4d52a7929f2b2180bb2d1815032`  
		Last Modified: Sat, 19 Dec 2026 02:30:49 GMT  
		Size: 486.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:205e5419b75e294c59370a38f096ee0bfd04e9c0b008188f2baca93d9bef22fe`  
		Last Modified: Sat, 19 Dec 2026 02:30:50 GMT  
		Size: 11.5 MB (11516595 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0a6029673b8303452768c3646f1ec08853a50d068a72326d1bad6e894ec3b29e`  
		Last Modified: Sat, 19 Dec 2026 02:30:50 GMT  
		Size: 2.5 KB (2459 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7257af1b19f55863fad648aec41a96ba6b26b419f91056b2787538a0ef6d4f4a`  
		Last Modified: Sat, 19 Dec 2026 02:30:51 GMT  
		Size: 247.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6c41ec5d25cbf57114caabf4af1d05df76ca29784fcc0a82406fe762501ed85c`  
		Last Modified: Sat, 19 Dec 2026 02:30:51 GMT  
		Size: 240.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6213b0ac87f49e5471522bf3a799318c9aa41c7701ee6fed7b48e0fa83035f74`  
		Last Modified: Sat, 19 Dec 2026 02:30:51 GMT  
		Size: 890.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9ecba5de9f4c009632b4c84f228ae65049a5db638997aba671fd33b5cb29d8e0`  
		Last Modified: Sat, 19 Dec 2026 03:26:11 GMT  
		Size: 33.5 MB (33471588 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8fa8f3d3f347d1a306c20bed9fd277d4d417b7c9ef14433b69192a60a887881b`  
		Last Modified: Sat, 19 Dec 2026 03:26:11 GMT  
		Size: 30.0 MB (29957523 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0b00f3b921130d1f57946dfd1578d2265120c59dcccb2cff39997e9503d5a00f`  
		Last Modified: Sat, 19 Dec 2026 03:26:10 GMT  
		Size: 310.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:561ceebf7532c34ae7f8ca48d203cda526c336fa7f4190c76ee92f62e592e1db`  
		Last Modified: Sat, 19 Dec 2026 03:26:10 GMT  
		Size: 389.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2e5ac3929378063a3df5e515818f96f0621c889b9b0148b9bc909bb8ec5f075b`  
		Last Modified: Sat, 19 Dec 2026 03:26:11 GMT  
		Size: 18.8 KB (18797 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f00b016d1c4bb770c13a926e933872726696f653dfdaaf35cb69600b94c85925`  
		Last Modified: Sat, 19 Dec 2026 03:26:12 GMT  
		Size: 42.1 MB (42124736 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c9c6db4150d156df277c82e94650ce6bb96e0c65368dc927ee5a536d8e44b40a`  
		Last Modified: Sat, 19 Dec 2026 03:26:12 GMT  
		Size: 2.4 KB (2441 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cc8fbc1b1e235db61509325d4fe5473fb72373b4973f7da5dda2fa8d82fe1241`  
		Last Modified: Sat, 19 Dec 2026 03:26:13 GMT  
		Size: 1.8 KB (1765 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2f2dc0264e13f8bbd841fbb9de88b92d06b554d209a96997493727c47ddb6742`  
		Last Modified: Sat, 19 Dec 2026 03:26:13 GMT  
		Size: 195.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `wordpress:7-php8.2-apache` - unknown; unknown

```console
$ docker pull wordpress@sha256:a6fa87a06d38efe82f7669600da4370edcb991b17660994e6ae1b9b9075fdcf1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.8 MB (8845757 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:18781478225522bc159ca7907a30fd3e6d5f2f7405fa7fdef3fa4c9a7dd81307`

```dockerfile
```

-	Layers:
	-	`sha256:80beffce2ffef4469f157e23bdba5396ba974fdbb36425c598903381a2e70ebc`  
		Last Modified: Sat, 19 Dec 2026 03:26:10 GMT  
		Size: 8.8 MB (8780003 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:51de1d748d865b25c0460f1b1a3162faa2352207a0a4592efca4c6857f8f7c91`  
		Last Modified: Sat, 19 Dec 2026 03:26:09 GMT  
		Size: 65.8 KB (65754 bytes)  
		MIME: application/vnd.in-toto+json

### `wordpress:7-php8.2-apache` - linux; arm variant v5

```console
$ docker pull wordpress@sha256:a24499fc9945c3b7a0d06132af3ec09d7adc8d275bf2311c5f081a9f1a2bff32
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **250.0 MB (249985425 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:045272bcb49b9f48e450c0a6dc3a6be8e7e2d831fa87dd8256ce05894cfe8c06`
-	Entrypoint: `["docker-entrypoint.sh"]`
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
ENV GPG_KEYS=39B641343D8C104B2B146DC3F9C39DC0B9698544 E60913E4DF209907D8E30D96659A97C9CF2A795A 1198C0117593497A5EC5C199286AF1F9897469DC
# Sat, 19 Dec 2026 02:19:05 GMT
ENV PHP_VERSION=8.2.37
# Sat, 19 Dec 2026 02:19:05 GMT
ENV PHP_URL=https://www.php.net/distributions/php-8.2.37.tar.xz PHP_ASC_URL=https://www.php.net/distributions/php-8.2.37.tar.xz.asc
# Sat, 19 Dec 2026 02:19:05 GMT
ENV PHP_SHA256=aa378de49f461ec66f17e9f6ed6df755452744680fad67275df60e70b40c4263
# Sat, 19 Dec 2026 02:28:00 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends gnupg; 	apt-get dist-clean; 		mkdir -p /usr/src; 	cd /usr/src; 		curl -fsSL -o php.tar.xz "$PHP_URL"; 		if [ -n "$PHP_SHA256" ]; then 		echo "$PHP_SHA256 *php.tar.xz" | sha256sum -c -; 	fi; 		curl -fsSL -o php.tar.xz.asc "$PHP_ASC_URL"; 	export GNUPGHOME="$(mktemp -d)"; 	for key in $GPG_KEYS; do 		gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	done; 	gpg --batch --verify php.tar.xz.asc php.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false # buildkit
# Sat, 19 Dec 2026 02:28:00 GMT
COPY docker-php-source /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:30:58 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		apache2-dev 		libargon2-dev 		libcurl4-openssl-dev 		libonig-dev 		libreadline-dev 		libsodium-dev 		libsqlite3-dev 		libssl-dev 		libxml2-dev 		zlib1g-dev 	; 		export 		CFLAGS="$PHP_CFLAGS" 		CPPFLAGS="$PHP_CPPFLAGS" 		LDFLAGS="$PHP_LDFLAGS" 		PHP_BUILD_PROVIDER='https://github.com/docker-library/php' 		PHP_UNAME='Linux - Docker' 	; 	docker-php-source extract; 	cd /usr/src/php; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	debMultiarch="$(dpkg-architecture --query DEB_BUILD_MULTIARCH)"; 	if [ ! -d /usr/include/curl ]; then 		ln -sT "/usr/include/$debMultiarch/curl" /usr/local/include/curl; 	fi; 	case "$gnuArch" in 		'i686-linux-'*) 			export 				CFLAGS="$CFLAGS -msse2 -mfpmath=sse" 				CPPFLAGS="$CPPFLAGS -msse2 -mfpmath=sse" 			; 			;; 	esac; 	test "$PHP_INI_DIR" != "${PHP_INI_DIR%/php}"; 	./configure 		--build="$gnuArch" 		--sysconfdir="${PHP_INI_DIR%/php}" 		--with-config-file-path="$PHP_INI_DIR" 		--with-config-file-scan-dir="$PHP_INI_DIR/conf.d" 				--enable-option-checking=fatal 				--with-mhash 				--with-pic 				--enable-mbstring 		--enable-mysqlnd 		--with-password-argon2 		--with-sodium=shared 		--with-pdo-sqlite=/usr 		--with-sqlite3=/usr 				--with-curl 		--with-iconv 		--with-openssl 		--with-readline 		--with-zlib 				--disable-phpdbg 				--with-pear 				$(test "$gnuArch" = 'riscv64-linux-gnu' && echo '--without-pcre-jit') 		--with-libdir="lib/$debMultiarch" 				--disable-cgi 				--with-apxs2 	; 	make -j "$(nproc)"; 	find -type f -name '*.a' -delete; 	make install; 	find 		/usr/local 		-type f 		-perm '/0111' 		-exec sh -euxc ' 			strip --strip-all "$@" || : 		' -- '{}' + 	; 	make clean; 		cp -v php.ini-* "$PHP_INI_DIR/"; 		cd /; 	docker-php-source delete; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -rt dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		pecl update-channels; 	rm -rf /tmp/pear ~/.pearrc; 		php --version # buildkit
# Sat, 19 Dec 2026 02:30:58 GMT
COPY docker-php-ext-* docker-php-entrypoint /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:30:58 GMT
RUN docker-php-ext-enable opcache # buildkit
# Sat, 19 Dec 2026 02:30:58 GMT
RUN docker-php-ext-enable sodium # buildkit
# Sat, 19 Dec 2026 02:30:58 GMT
ENTRYPOINT ["docker-php-entrypoint"]
# Sat, 19 Dec 2026 02:30:58 GMT
STOPSIGNAL SIGWINCH
# Sat, 19 Dec 2026 02:30:58 GMT
COPY apache2-foreground /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:30:58 GMT
WORKDIR /var/www/html
# Sat, 19 Dec 2026 02:30:58 GMT
EXPOSE map[80/tcp:{}]
# Sat, 19 Dec 2026 02:30:58 GMT
CMD ["apache2-foreground"]
# Sat, 19 Dec 2026 04:00:19 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ghostscript 		libheif-plugin-aomenc 		libheif-plugin-x265 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 04:02:19 GMT
RUN set -ex; 		savedAptMark="$(apt-mark showmanual)"; 		apt-get update; 	apt-get install -y --no-install-recommends 		libavif-dev 		libfreetype6-dev 		libicu-dev 		libjpeg-dev 		libmagickwand-dev 		libpng-dev 		libwebp-dev 		libzip-dev 	; 		docker-php-ext-configure gd 		--with-avif 		--with-freetype 		--with-jpeg 		--with-webp 	; 	docker-php-ext-install -j "$(nproc)" 		bcmath 		exif 		gd 		intl 		mysqli 		zip 	; 	pecl install imagick-3.8.1; 	docker-php-ext-enable imagick; 	rm -r /tmp/pear; 		out="$(php -r 'exit(0);')"; 	[ -z "$out" ]; 	err="$(php -r 'exit(0);' 3>&1 1>&2 2>&3)"; 	[ -z "$err" ]; 		extDir="$(php -r 'echo ini_get("extension_dir");')"; 	[ -d "$extDir" ]; 	apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	ldd "$extDir"/*.so 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -rt apt-mark manual; 		apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		! { ldd "$extDir"/*.so | grep 'not found'; }; 	err="$(php --version 3>&1 1>&2 2>&3)"; 	[ -z "$err" ] # buildkit
# Sat, 19 Dec 2026 04:02:19 GMT
RUN set -eux; 	{ 		echo 'opcache.memory_consumption=128'; 		echo 'opcache.interned_strings_buffer=8'; 		echo 'opcache.max_accelerated_files=4000'; 		echo 'opcache.revalidate_freq=2'; 	} > "$PHP_INI_DIR/conf.d/opcache-recommended.ini" # buildkit
# Sat, 19 Dec 2026 04:02:19 GMT
RUN set -eux; 	{ 		echo 'error_reporting = E_ERROR | E_WARNING | E_PARSE | E_CORE_ERROR | E_CORE_WARNING | E_COMPILE_ERROR | E_COMPILE_WARNING | E_RECOVERABLE_ERROR'; 		echo 'display_errors = Off'; 		echo 'display_startup_errors = Off'; 		echo 'log_errors = On'; 		echo 'error_log = /dev/stderr'; 		echo 'log_errors_max_len = 1024'; 		echo 'ignore_repeated_errors = On'; 		echo 'ignore_repeated_source = Off'; 		echo 'html_errors = Off'; 	} > "$PHP_INI_DIR/conf.d/error-logging.ini" # buildkit
# Sat, 19 Dec 2026 04:02:19 GMT
RUN set -eux; 	a2enmod rewrite expires; 		a2enmod remoteip; 	{ 		echo 'RemoteIPHeader X-Forwarded-For'; 		echo 'RemoteIPInternalProxy 10.0.0.0/8'; 		echo 'RemoteIPInternalProxy 172.16.0.0/12'; 		echo 'RemoteIPInternalProxy 192.168.0.0/16'; 		echo 'RemoteIPInternalProxy 169.254.0.0/16'; 		echo 'RemoteIPInternalProxy 127.0.0.0/8'; 	} > /etc/apache2/conf-available/remoteip.conf; 	a2enconf remoteip; 	find /etc/apache2 -type f -name '*.conf' -exec sed -ri 's/([[:space:]]*LogFormat[[:space:]]+"[^"]*)%h([^"]*")/\1%a\2/g' '{}' + # buildkit
# Sat, 19 Dec 2026 04:02:22 GMT
RUN set -eux; 	version='7.2'; 	sha1='c637150bf7f49be7027514ba96cc3ff5389caf40'; 		curl -o wordpress.tar.gz -fL "https://wordpress.org/wordpress-$version.tar.gz"; 	echo "$sha1 *wordpress.tar.gz" | sha1sum -c -; 		tar -xzf wordpress.tar.gz -C /usr/src/; 	rm wordpress.tar.gz; 		[ ! -e /usr/src/wordpress/.htaccess ]; 	{ 		echo '# BEGIN WordPress'; 		echo ''; 		echo 'RewriteEngine On'; 		echo 'RewriteRule .* - [E=HTTP_AUTHORIZATION:%{HTTP:Authorization}]'; 		echo 'RewriteBase /'; 		echo 'RewriteRule ^index\.php$ - [L]'; 		echo 'RewriteCond %{REQUEST_FILENAME} !-f'; 		echo 'RewriteCond %{REQUEST_FILENAME} !-d'; 		echo 'RewriteRule . /index.php [L]'; 		echo ''; 		echo '# END WordPress'; 	} > /usr/src/wordpress/.htaccess; 		chown -R www-data:www-data /usr/src/wordpress; 	mkdir wp-content; 	for dir in /usr/src/wordpress/wp-content/*/ cache; do 		dir="$(basename "${dir%/}")"; 		mkdir "wp-content/$dir"; 	done; 	chown -R www-data:www-data wp-content; 	chmod -R 1777 wp-content # buildkit
# Sat, 19 Dec 2026 04:02:22 GMT
VOLUME [/var/www/html]
# Sat, 19 Dec 2026 04:02:22 GMT
COPY --chown=www-data:www-data wp-config-docker.php /usr/src/wordpress/ # buildkit
# Sat, 19 Dec 2026 04:02:22 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 04:02:22 GMT
RUN ln -svfT docker-entrypoint.sh /usr/local/bin/docker-ensure-installed.sh # buildkit
# Sat, 19 Dec 2026 04:02:22 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 04:02:22 GMT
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
	-	`sha256:e37b6248bd7a7e1189b03bc4f4124206b61a9623dcfa1a87d9e11899066b129b`  
		Last Modified: Sat, 19 Dec 2026 02:31:11 GMT  
		Size: 12.4 MB (12418982 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8367e980e501ff3647d0374c23dc3311e704e93f3a1cfdb9ab2ffc10e4ab93bb`  
		Last Modified: Sat, 19 Dec 2026 02:31:10 GMT  
		Size: 488.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:929865be0baefee05f4f53525eeb6faaeea723c177ad225f522169b49a0586bc`  
		Last Modified: Sat, 19 Dec 2026 02:31:11 GMT  
		Size: 10.4 MB (10420541 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c6bcaf3a8c1f9e0427271a099d63a93875ea488ad20fc41a75e56f59a18d492d`  
		Last Modified: Sat, 19 Dec 2026 02:31:10 GMT  
		Size: 2.5 KB (2458 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e2856f9e14b94222f99160f0d46f0eacd3b16c7d5a4ecdeb0f12e31f4e016b0d`  
		Last Modified: Sat, 19 Dec 2026 02:31:12 GMT  
		Size: 248.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f3be4db7c10412f3b29e3704e08fa6f61e04c09796d3804c85d45ed8c9582bfa`  
		Last Modified: Sat, 19 Dec 2026 02:31:12 GMT  
		Size: 244.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c3c1aba545be4ef99e6265b3cdb35fd9f0651ac58ebd7bc646b71693c0454c85`  
		Last Modified: Sat, 19 Dec 2026 02:31:12 GMT  
		Size: 891.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cc03f376760a1da551c6123a3a33c93fce7f176c5ea71a78b8fdd40fc7013eec`  
		Last Modified: Sat, 19 Dec 2026 04:02:41 GMT  
		Size: 30.6 MB (30594441 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:494632aa0f840051cbf93265e5d65cc21b6e8739226e1f1cf79aa4be1c595189`  
		Last Modified: Sat, 19 Dec 2026 04:02:41 GMT  
		Size: 27.3 MB (27339666 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9ba6ee99937aa94113ee8494c22c8ff850005cd03b5a2e76aefff08fd8ae4414`  
		Last Modified: Sat, 19 Dec 2026 04:02:40 GMT  
		Size: 311.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:76ba37605f0bb822a80af6cb5c72439b1d8cd888238c90839d5720e13ac2a29b`  
		Last Modified: Sat, 19 Dec 2026 04:02:40 GMT  
		Size: 390.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b888a79aabb45ea1e7e075a06b23e45b4473558c94ce2216952edaf8f2737b10`  
		Last Modified: Sat, 19 Dec 2026 04:02:41 GMT  
		Size: 18.8 KB (18798 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:62ee1a7778817a302138447e14282193b0870566a56121256ecc63ad7108d8b8`  
		Last Modified: Sat, 19 Dec 2026 04:02:43 GMT  
		Size: 42.1 MB (42124747 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:af9e85e0de1b1d124ed32199a7747602b850d588c7863d323b56ec7e675d97d7`  
		Last Modified: Sat, 19 Dec 2026 04:02:43 GMT  
		Size: 2.4 KB (2440 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e1a6fcdc981ac9cfd6657fbb8431b8a2e8f8883b9f36f26aac44a2c8f37d3afe`  
		Last Modified: Sat, 19 Dec 2026 04:02:43 GMT  
		Size: 1.8 KB (1767 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7897911bcd7edd869442a1c48bde3cedbf83934b9bd681ac2ff57f9ea97d092d`  
		Last Modified: Sat, 19 Dec 2026 04:02:43 GMT  
		Size: 195.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `wordpress:7-php8.2-apache` - unknown; unknown

```console
$ docker pull wordpress@sha256:af17120b63896785c9d2cc899f7752476e1c6c3e94c24b54a318138a15e90888
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.6 MB (8630063 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0daa9140f84354f168a9fd6b785a185e46f06881a87498959ed85968a7ce2252`

```dockerfile
```

-	Layers:
	-	`sha256:25719e56d144de69e8fc502503714cc926f2acc0e5e70f9f2abe485907389f87`  
		Last Modified: Sat, 19 Dec 2026 04:02:40 GMT  
		Size: 8.6 MB (8564129 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f769366f2cbd0e58e4c9b282828bfee562d88fab290144f5518d851ac9bf1199`  
		Last Modified: Sat, 19 Dec 2026 04:02:40 GMT  
		Size: 65.9 KB (65934 bytes)  
		MIME: application/vnd.in-toto+json

### `wordpress:7-php8.2-apache` - linux; arm variant v7

```console
$ docker pull wordpress@sha256:78b8b4d5ef805241ff8faa96477acd33203c876f06017f42f1820d536b32d5b9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **236.0 MB (236014939 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2264e4391b5a91cc01a45a3915f2a3074b4ae779bf3ddf4579337d2eaf74e111`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["apache2-foreground"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:31:00 GMT
RUN set -eux; 	{ 		echo 'Package: php*'; 		echo 'Pin: release *'; 		echo 'Pin-Priority: -1'; 	} > /etc/apt/preferences.d/no-debian-php # buildkit
# Sat, 19 Dec 2026 02:31:21 GMT
ENV PHPIZE_DEPS=autoconf 		dpkg-dev 		file 		g++ 		gcc 		libc-dev 		make 		pkgconf 		re2c
# Sat, 19 Dec 2026 02:31:21 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		$PHPIZE_DEPS 		ca-certificates 		curl 		xz-utils 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 02:31:21 GMT
ENV PHP_INI_DIR=/usr/local/etc/php
# Sat, 19 Dec 2026 02:31:21 GMT
RUN set -eux; 	mkdir -p "$PHP_INI_DIR/conf.d"; 	[ ! -d /var/www/html ]; 	mkdir -p /var/www/html; 	chown www-data:www-data /var/www/html; 	chmod 1777 /var/www/html # buildkit
# Sat, 19 Dec 2026 02:31:21 GMT
ENV APACHE_CONFDIR=/etc/apache2
# Sat, 19 Dec 2026 02:31:21 GMT
ENV APACHE_ENVVARS=/etc/apache2/envvars
# Sat, 19 Dec 2026 02:54:30 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends apache2; 	apt-get dist-clean; 		sed -ri 's/^export ([^=]+)=(.*)$/: ${\1:=\2}\nexport \1/' "$APACHE_ENVVARS"; 		. "$APACHE_ENVVARS"; 	for dir in 		"$APACHE_LOCK_DIR" 		"$APACHE_RUN_DIR" 		"$APACHE_LOG_DIR" 		"$APACHE_RUN_DIR/socks" 	; do 		rm -rvf "$dir"; 		mkdir -p "$dir"; 		chown "$APACHE_RUN_USER:$APACHE_RUN_GROUP" "$dir"; 		chmod 1777 "$dir"; 	done; 		rm -rvf /var/www/html/*; 		ln -sfT /dev/stderr "$APACHE_LOG_DIR/error.log"; 	ln -sfT /dev/stdout "$APACHE_LOG_DIR/access.log"; 	ln -sfT /dev/stdout "$APACHE_LOG_DIR/other_vhosts_access.log"; 	chown -R --no-dereference "$APACHE_RUN_USER:$APACHE_RUN_GROUP" "$APACHE_LOG_DIR" # buildkit
# Sat, 19 Dec 2026 02:54:31 GMT
RUN a2dismod mpm_event && a2enmod mpm_prefork # buildkit
# Sat, 19 Dec 2026 02:54:31 GMT
RUN { 		echo '<FilesMatch \.php$>'; 		echo '\tSetHandler application/x-httpd-php'; 		echo '</FilesMatch>'; 		echo; 		echo 'DirectoryIndex disabled'; 		echo 'DirectoryIndex index.php index.html'; 		echo; 		echo '<Directory /var/www/>'; 		echo '\tOptions -Indexes'; 		echo '\tAllowOverride All'; 		echo '</Directory>'; 	} | tee "$APACHE_CONFDIR/conf-available/docker-php.conf" 	&& a2enconf docker-php # buildkit
# Sat, 19 Dec 2026 02:54:31 GMT
ENV PHP_CFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Sat, 19 Dec 2026 02:54:31 GMT
ENV PHP_CPPFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Sat, 19 Dec 2026 02:54:31 GMT
ENV PHP_LDFLAGS=-Wl,-O1 -pie
# Sat, 19 Dec 2026 02:54:31 GMT
ENV GPG_KEYS=39B641343D8C104B2B146DC3F9C39DC0B9698544 E60913E4DF209907D8E30D96659A97C9CF2A795A 1198C0117593497A5EC5C199286AF1F9897469DC
# Sat, 19 Dec 2026 02:54:31 GMT
ENV PHP_VERSION=8.2.37
# Sat, 19 Dec 2026 02:54:31 GMT
ENV PHP_URL=https://www.php.net/distributions/php-8.2.37.tar.xz PHP_ASC_URL=https://www.php.net/distributions/php-8.2.37.tar.xz.asc
# Sat, 19 Dec 2026 02:54:31 GMT
ENV PHP_SHA256=aa378de49f461ec66f17e9f6ed6df755452744680fad67275df60e70b40c4263
# Sat, 19 Dec 2026 02:54:41 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends gnupg; 	apt-get dist-clean; 		mkdir -p /usr/src; 	cd /usr/src; 		curl -fsSL -o php.tar.xz "$PHP_URL"; 		if [ -n "$PHP_SHA256" ]; then 		echo "$PHP_SHA256 *php.tar.xz" | sha256sum -c -; 	fi; 		curl -fsSL -o php.tar.xz.asc "$PHP_ASC_URL"; 	export GNUPGHOME="$(mktemp -d)"; 	for key in $GPG_KEYS; do 		gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	done; 	gpg --batch --verify php.tar.xz.asc php.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false # buildkit
# Sat, 19 Dec 2026 02:54:41 GMT
COPY docker-php-source /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:57:24 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		apache2-dev 		libargon2-dev 		libcurl4-openssl-dev 		libonig-dev 		libreadline-dev 		libsodium-dev 		libsqlite3-dev 		libssl-dev 		libxml2-dev 		zlib1g-dev 	; 		export 		CFLAGS="$PHP_CFLAGS" 		CPPFLAGS="$PHP_CPPFLAGS" 		LDFLAGS="$PHP_LDFLAGS" 		PHP_BUILD_PROVIDER='https://github.com/docker-library/php' 		PHP_UNAME='Linux - Docker' 	; 	docker-php-source extract; 	cd /usr/src/php; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	debMultiarch="$(dpkg-architecture --query DEB_BUILD_MULTIARCH)"; 	if [ ! -d /usr/include/curl ]; then 		ln -sT "/usr/include/$debMultiarch/curl" /usr/local/include/curl; 	fi; 	case "$gnuArch" in 		'i686-linux-'*) 			export 				CFLAGS="$CFLAGS -msse2 -mfpmath=sse" 				CPPFLAGS="$CPPFLAGS -msse2 -mfpmath=sse" 			; 			;; 	esac; 	test "$PHP_INI_DIR" != "${PHP_INI_DIR%/php}"; 	./configure 		--build="$gnuArch" 		--sysconfdir="${PHP_INI_DIR%/php}" 		--with-config-file-path="$PHP_INI_DIR" 		--with-config-file-scan-dir="$PHP_INI_DIR/conf.d" 				--enable-option-checking=fatal 				--with-mhash 				--with-pic 				--enable-mbstring 		--enable-mysqlnd 		--with-password-argon2 		--with-sodium=shared 		--with-pdo-sqlite=/usr 		--with-sqlite3=/usr 				--with-curl 		--with-iconv 		--with-openssl 		--with-readline 		--with-zlib 				--disable-phpdbg 				--with-pear 				$(test "$gnuArch" = 'riscv64-linux-gnu' && echo '--without-pcre-jit') 		--with-libdir="lib/$debMultiarch" 				--disable-cgi 				--with-apxs2 	; 	make -j "$(nproc)"; 	find -type f -name '*.a' -delete; 	make install; 	find 		/usr/local 		-type f 		-perm '/0111' 		-exec sh -euxc ' 			strip --strip-all "$@" || : 		' -- '{}' + 	; 	make clean; 		cp -v php.ini-* "$PHP_INI_DIR/"; 		cd /; 	docker-php-source delete; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -rt dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		pecl update-channels; 	rm -rf /tmp/pear ~/.pearrc; 		php --version # buildkit
# Sat, 19 Dec 2026 02:57:24 GMT
COPY docker-php-ext-* docker-php-entrypoint /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:57:24 GMT
RUN docker-php-ext-enable opcache # buildkit
# Sat, 19 Dec 2026 02:57:24 GMT
RUN docker-php-ext-enable sodium # buildkit
# Sat, 19 Dec 2026 02:57:24 GMT
ENTRYPOINT ["docker-php-entrypoint"]
# Sat, 19 Dec 2026 02:57:24 GMT
STOPSIGNAL SIGWINCH
# Sat, 19 Dec 2026 02:57:24 GMT
COPY apache2-foreground /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:57:24 GMT
WORKDIR /var/www/html
# Sat, 19 Dec 2026 02:57:24 GMT
EXPOSE map[80/tcp:{}]
# Sat, 19 Dec 2026 02:57:24 GMT
CMD ["apache2-foreground"]
# Sat, 19 Dec 2026 04:12:49 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ghostscript 		libheif-plugin-aomenc 		libheif-plugin-x265 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 04:14:35 GMT
RUN set -ex; 		savedAptMark="$(apt-mark showmanual)"; 		apt-get update; 	apt-get install -y --no-install-recommends 		libavif-dev 		libfreetype6-dev 		libicu-dev 		libjpeg-dev 		libmagickwand-dev 		libpng-dev 		libwebp-dev 		libzip-dev 	; 		docker-php-ext-configure gd 		--with-avif 		--with-freetype 		--with-jpeg 		--with-webp 	; 	docker-php-ext-install -j "$(nproc)" 		bcmath 		exif 		gd 		intl 		mysqli 		zip 	; 	pecl install imagick-3.8.1; 	docker-php-ext-enable imagick; 	rm -r /tmp/pear; 		out="$(php -r 'exit(0);')"; 	[ -z "$out" ]; 	err="$(php -r 'exit(0);' 3>&1 1>&2 2>&3)"; 	[ -z "$err" ]; 		extDir="$(php -r 'echo ini_get("extension_dir");')"; 	[ -d "$extDir" ]; 	apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	ldd "$extDir"/*.so 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -rt apt-mark manual; 		apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		! { ldd "$extDir"/*.so | grep 'not found'; }; 	err="$(php --version 3>&1 1>&2 2>&3)"; 	[ -z "$err" ] # buildkit
# Sat, 19 Dec 2026 04:14:35 GMT
RUN set -eux; 	{ 		echo 'opcache.memory_consumption=128'; 		echo 'opcache.interned_strings_buffer=8'; 		echo 'opcache.max_accelerated_files=4000'; 		echo 'opcache.revalidate_freq=2'; 	} > "$PHP_INI_DIR/conf.d/opcache-recommended.ini" # buildkit
# Sat, 19 Dec 2026 04:14:36 GMT
RUN set -eux; 	{ 		echo 'error_reporting = E_ERROR | E_WARNING | E_PARSE | E_CORE_ERROR | E_CORE_WARNING | E_COMPILE_ERROR | E_COMPILE_WARNING | E_RECOVERABLE_ERROR'; 		echo 'display_errors = Off'; 		echo 'display_startup_errors = Off'; 		echo 'log_errors = On'; 		echo 'error_log = /dev/stderr'; 		echo 'log_errors_max_len = 1024'; 		echo 'ignore_repeated_errors = On'; 		echo 'ignore_repeated_source = Off'; 		echo 'html_errors = Off'; 	} > "$PHP_INI_DIR/conf.d/error-logging.ini" # buildkit
# Sat, 19 Dec 2026 04:14:36 GMT
RUN set -eux; 	a2enmod rewrite expires; 		a2enmod remoteip; 	{ 		echo 'RemoteIPHeader X-Forwarded-For'; 		echo 'RemoteIPInternalProxy 10.0.0.0/8'; 		echo 'RemoteIPInternalProxy 172.16.0.0/12'; 		echo 'RemoteIPInternalProxy 192.168.0.0/16'; 		echo 'RemoteIPInternalProxy 169.254.0.0/16'; 		echo 'RemoteIPInternalProxy 127.0.0.0/8'; 	} > /etc/apache2/conf-available/remoteip.conf; 	a2enconf remoteip; 	find /etc/apache2 -type f -name '*.conf' -exec sed -ri 's/([[:space:]]*LogFormat[[:space:]]+"[^"]*)%h([^"]*")/\1%a\2/g' '{}' + # buildkit
# Sat, 19 Dec 2026 04:14:39 GMT
RUN set -eux; 	version='7.2'; 	sha1='c637150bf7f49be7027514ba96cc3ff5389caf40'; 		curl -o wordpress.tar.gz -fL "https://wordpress.org/wordpress-$version.tar.gz"; 	echo "$sha1 *wordpress.tar.gz" | sha1sum -c -; 		tar -xzf wordpress.tar.gz -C /usr/src/; 	rm wordpress.tar.gz; 		[ ! -e /usr/src/wordpress/.htaccess ]; 	{ 		echo '# BEGIN WordPress'; 		echo ''; 		echo 'RewriteEngine On'; 		echo 'RewriteRule .* - [E=HTTP_AUTHORIZATION:%{HTTP:Authorization}]'; 		echo 'RewriteBase /'; 		echo 'RewriteRule ^index\.php$ - [L]'; 		echo 'RewriteCond %{REQUEST_FILENAME} !-f'; 		echo 'RewriteCond %{REQUEST_FILENAME} !-d'; 		echo 'RewriteRule . /index.php [L]'; 		echo ''; 		echo '# END WordPress'; 	} > /usr/src/wordpress/.htaccess; 		chown -R www-data:www-data /usr/src/wordpress; 	mkdir wp-content; 	for dir in /usr/src/wordpress/wp-content/*/ cache; do 		dir="$(basename "${dir%/}")"; 		mkdir "wp-content/$dir"; 	done; 	chown -R www-data:www-data wp-content; 	chmod -R 1777 wp-content # buildkit
# Sat, 19 Dec 2026 04:14:39 GMT
VOLUME [/var/www/html]
# Sat, 19 Dec 2026 04:14:39 GMT
COPY --chown=www-data:www-data wp-config-docker.php /usr/src/wordpress/ # buildkit
# Sat, 19 Dec 2026 04:14:39 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 04:14:39 GMT
RUN ln -svfT docker-entrypoint.sh /usr/local/bin/docker-ensure-installed.sh # buildkit
# Sat, 19 Dec 2026 04:14:39 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 04:14:39 GMT
CMD ["apache2-foreground"]
```

-	Layers:
	-	`sha256:67ddc0e63a62f9370b2107407107cd4b1bc90be9db4d27a74cd0283f1beac1d2`  
		Last Modified: Sat, 19 Dec 2026 01:15:40 GMT  
		Size: 26.3 MB (26348740 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5c7878165434c4e1ce028600c8065c7b19c508433c411eb7edc78da05865274f`  
		Last Modified: Sat, 19 Dec 2026 02:34:49 GMT  
		Size: 225.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c3a3287424b568433ba5fafcd91ec31a156b1661f8a5b5f0408d7db629b2b9b8`  
		Last Modified: Sat, 19 Dec 2026 02:34:51 GMT  
		Size: 86.2 MB (86218139 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:81c63d0f5f49cc79b149393dccd84649217686c733fbc1206f2c627e70d6ef86`  
		Last Modified: Sat, 19 Dec 2026 02:34:48 GMT  
		Size: 222.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4972ed23577ff90c7434e71567bcfd59c035879cf719555939fb1ff1ef3a22dd`  
		Last Modified: Sat, 19 Dec 2026 02:57:37 GMT  
		Size: 3.8 MB (3790286 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d4ddad338a4c435d0c3ab5704ad64dffea42958183f68c472ecc96574f28ce7b`  
		Last Modified: Sat, 19 Dec 2026 02:57:37 GMT  
		Size: 438.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2b1261b2e7f7e97c466b1c635b2899bacae37b2291082427e1471978efa184c8`  
		Last Modified: Sat, 19 Dec 2026 02:57:37 GMT  
		Size: 489.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b1a1211c28947ad7045432e841c2ece64c36a2c4788b8548cc0f7a34df2bdb61`  
		Last Modified: Sat, 19 Dec 2026 02:57:37 GMT  
		Size: 12.4 MB (12419138 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e7eaed3c66afe2332e5478952bfb3e377814f8630911c793c9c1a78d6b9327aa`  
		Last Modified: Sat, 19 Dec 2026 02:57:38 GMT  
		Size: 486.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:608ec7a997625ec43b281794e9ed0d6928c1773d134fb834c36db568ebfdb27f`  
		Last Modified: Sat, 19 Dec 2026 02:57:38 GMT  
		Size: 9.9 MB (9887772 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2f7165a267aebbfbf2e2b70de6f8dccb0358282dfc7c7b9d1577a2793371aee2`  
		Last Modified: Sat, 19 Dec 2026 02:57:38 GMT  
		Size: 2.5 KB (2458 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1fa0eaa098829901e847e8b7ebfbe9cdaa2ac3e6ea96822c1ed80a08841f0ce4`  
		Last Modified: Sat, 19 Dec 2026 02:57:39 GMT  
		Size: 250.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:74b48c305792ce7364f9c09bff35a9beac5309b117c9d326850c6e858cffca44`  
		Last Modified: Sat, 19 Dec 2026 02:57:39 GMT  
		Size: 245.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eb8775ad53adfa7dc565e029adc8e95f4bd212703eaf2ee074c0757fc57e98ac`  
		Last Modified: Sat, 19 Dec 2026 02:57:39 GMT  
		Size: 889.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d608f8cbdcea17cc2b488c47d8755e86f178a61f13d3394d045fba03a3f3a9c2`  
		Last Modified: Sat, 19 Dec 2026 04:14:59 GMT  
		Size: 29.4 MB (29446544 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a968d20003f93d30e9e783be19ee9486bbf8999dd594c7896e154bba3321d19a`  
		Last Modified: Sat, 19 Dec 2026 04:14:59 GMT  
		Size: 25.7 MB (25749916 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ff9331e665170fc4c7266a0a170f6c8048e0c3003a6dad90f9b1ed8904e7c32a`  
		Last Modified: Sat, 19 Dec 2026 04:14:57 GMT  
		Size: 312.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d01ca61627091f81ef373a1bc69674fa94104a97b73132dc7c212d5b52ff8d33`  
		Last Modified: Sat, 19 Dec 2026 04:14:57 GMT  
		Size: 391.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:933ccd36b05aedf883869dee4a48b300db75899cba4737067da29805efcc84a4`  
		Last Modified: Sat, 19 Dec 2026 04:14:59 GMT  
		Size: 18.8 KB (18799 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:689f6fa37711a8c4954a70e235b8b24d4f1a30e5f95eda81d0e5195604aaeed4`  
		Last Modified: Sat, 19 Dec 2026 04:15:00 GMT  
		Size: 42.1 MB (42124767 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eca64cf805eef67a86d3dd69aedbdd96036fb1877dda2ba6819144627b0cf300`  
		Last Modified: Sat, 19 Dec 2026 04:15:00 GMT  
		Size: 2.4 KB (2440 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:76459c194da2528f96502fe5454b4d9f9fc85a1fddb5cc1d27c2850612d011ea`  
		Last Modified: Sat, 19 Dec 2026 04:15:00 GMT  
		Size: 1.8 KB (1767 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:55ef58f4d5d809f7b35ed3f9901e4fd2c1eedb9a9dcd3406ebd5a22ed1d1e446`  
		Last Modified: Sat, 19 Dec 2026 04:15:00 GMT  
		Size: 194.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `wordpress:7-php8.2-apache` - unknown; unknown

```console
$ docker pull wordpress@sha256:772de34fd104cbe370727e20bda3a78f4d2f1990b55f71b1b7d3e622cf2ca315
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.6 MB (8634889 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f2ef3a25a90cb4f93100b754308fdbada2a04810586ac9b1416e51a023f154c6`

```dockerfile
```

-	Layers:
	-	`sha256:57f13a5e513c711e4943eb22b4eaa44132cd258d6910e3ba548a77e5e00aea09`  
		Last Modified: Sat, 19 Dec 2026 04:14:57 GMT  
		Size: 8.6 MB (8568965 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d29475969cd3d3189d2a74667d7f225aa07ebb59f5a0ee73e3e633a508071512`  
		Last Modified: Sat, 19 Dec 2026 04:14:57 GMT  
		Size: 65.9 KB (65924 bytes)  
		MIME: application/vnd.in-toto+json

### `wordpress:7-php8.2-apache` - linux; arm64 variant v8

```console
$ docker pull wordpress@sha256:894a48d567cef69b965b73dd3ad228745bc6a7170b0301246ceaeac4f7f43880
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **274.1 MB (274088942 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c5d74be61be6c4d2ee59d7501b20b01c68b404d377ff539d56519e6b974b65ef`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["apache2-foreground"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:18:55 GMT
RUN set -eux; 	{ 		echo 'Package: php*'; 		echo 'Pin: release *'; 		echo 'Pin-Priority: -1'; 	} > /etc/apt/preferences.d/no-debian-php # buildkit
# Sat, 19 Dec 2026 02:19:13 GMT
ENV PHPIZE_DEPS=autoconf 		dpkg-dev 		file 		g++ 		gcc 		libc-dev 		make 		pkgconf 		re2c
# Sat, 19 Dec 2026 02:19:13 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		$PHPIZE_DEPS 		ca-certificates 		curl 		xz-utils 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 02:19:13 GMT
ENV PHP_INI_DIR=/usr/local/etc/php
# Sat, 19 Dec 2026 02:19:13 GMT
RUN set -eux; 	mkdir -p "$PHP_INI_DIR/conf.d"; 	[ ! -d /var/www/html ]; 	mkdir -p /var/www/html; 	chown www-data:www-data /var/www/html; 	chmod 1777 /var/www/html # buildkit
# Sat, 19 Dec 2026 02:19:13 GMT
ENV APACHE_CONFDIR=/etc/apache2
# Sat, 19 Dec 2026 02:19:13 GMT
ENV APACHE_ENVVARS=/etc/apache2/envvars
# Sat, 19 Dec 2026 02:19:19 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends apache2; 	apt-get dist-clean; 		sed -ri 's/^export ([^=]+)=(.*)$/: ${\1:=\2}\nexport \1/' "$APACHE_ENVVARS"; 		. "$APACHE_ENVVARS"; 	for dir in 		"$APACHE_LOCK_DIR" 		"$APACHE_RUN_DIR" 		"$APACHE_LOG_DIR" 		"$APACHE_RUN_DIR/socks" 	; do 		rm -rvf "$dir"; 		mkdir -p "$dir"; 		chown "$APACHE_RUN_USER:$APACHE_RUN_GROUP" "$dir"; 		chmod 1777 "$dir"; 	done; 		rm -rvf /var/www/html/*; 		ln -sfT /dev/stderr "$APACHE_LOG_DIR/error.log"; 	ln -sfT /dev/stdout "$APACHE_LOG_DIR/access.log"; 	ln -sfT /dev/stdout "$APACHE_LOG_DIR/other_vhosts_access.log"; 	chown -R --no-dereference "$APACHE_RUN_USER:$APACHE_RUN_GROUP" "$APACHE_LOG_DIR" # buildkit
# Sat, 19 Dec 2026 02:19:19 GMT
RUN a2dismod mpm_event && a2enmod mpm_prefork # buildkit
# Sat, 19 Dec 2026 02:19:20 GMT
RUN { 		echo '<FilesMatch \.php$>'; 		echo '\tSetHandler application/x-httpd-php'; 		echo '</FilesMatch>'; 		echo; 		echo 'DirectoryIndex disabled'; 		echo 'DirectoryIndex index.php index.html'; 		echo; 		echo '<Directory /var/www/>'; 		echo '\tOptions -Indexes'; 		echo '\tAllowOverride All'; 		echo '</Directory>'; 	} | tee "$APACHE_CONFDIR/conf-available/docker-php.conf" 	&& a2enconf docker-php # buildkit
# Sat, 19 Dec 2026 02:19:20 GMT
ENV PHP_CFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Sat, 19 Dec 2026 02:19:20 GMT
ENV PHP_CPPFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Sat, 19 Dec 2026 02:19:20 GMT
ENV PHP_LDFLAGS=-Wl,-O1 -pie
# Sat, 19 Dec 2026 02:19:20 GMT
ENV GPG_KEYS=39B641343D8C104B2B146DC3F9C39DC0B9698544 E60913E4DF209907D8E30D96659A97C9CF2A795A 1198C0117593497A5EC5C199286AF1F9897469DC
# Sat, 19 Dec 2026 02:19:20 GMT
ENV PHP_VERSION=8.2.37
# Sat, 19 Dec 2026 02:19:20 GMT
ENV PHP_URL=https://www.php.net/distributions/php-8.2.37.tar.xz PHP_ASC_URL=https://www.php.net/distributions/php-8.2.37.tar.xz.asc
# Sat, 19 Dec 2026 02:19:20 GMT
ENV PHP_SHA256=aa378de49f461ec66f17e9f6ed6df755452744680fad67275df60e70b40c4263
# Sat, 19 Dec 2026 02:30:35 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends gnupg; 	apt-get dist-clean; 		mkdir -p /usr/src; 	cd /usr/src; 		curl -fsSL -o php.tar.xz "$PHP_URL"; 		if [ -n "$PHP_SHA256" ]; then 		echo "$PHP_SHA256 *php.tar.xz" | sha256sum -c -; 	fi; 		curl -fsSL -o php.tar.xz.asc "$PHP_ASC_URL"; 	export GNUPGHOME="$(mktemp -d)"; 	for key in $GPG_KEYS; do 		gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	done; 	gpg --batch --verify php.tar.xz.asc php.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false # buildkit
# Sat, 19 Dec 2026 02:30:35 GMT
COPY docker-php-source /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:34:13 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		apache2-dev 		libargon2-dev 		libcurl4-openssl-dev 		libonig-dev 		libreadline-dev 		libsodium-dev 		libsqlite3-dev 		libssl-dev 		libxml2-dev 		zlib1g-dev 	; 		export 		CFLAGS="$PHP_CFLAGS" 		CPPFLAGS="$PHP_CPPFLAGS" 		LDFLAGS="$PHP_LDFLAGS" 		PHP_BUILD_PROVIDER='https://github.com/docker-library/php' 		PHP_UNAME='Linux - Docker' 	; 	docker-php-source extract; 	cd /usr/src/php; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	debMultiarch="$(dpkg-architecture --query DEB_BUILD_MULTIARCH)"; 	if [ ! -d /usr/include/curl ]; then 		ln -sT "/usr/include/$debMultiarch/curl" /usr/local/include/curl; 	fi; 	case "$gnuArch" in 		'i686-linux-'*) 			export 				CFLAGS="$CFLAGS -msse2 -mfpmath=sse" 				CPPFLAGS="$CPPFLAGS -msse2 -mfpmath=sse" 			; 			;; 	esac; 	test "$PHP_INI_DIR" != "${PHP_INI_DIR%/php}"; 	./configure 		--build="$gnuArch" 		--sysconfdir="${PHP_INI_DIR%/php}" 		--with-config-file-path="$PHP_INI_DIR" 		--with-config-file-scan-dir="$PHP_INI_DIR/conf.d" 				--enable-option-checking=fatal 				--with-mhash 				--with-pic 				--enable-mbstring 		--enable-mysqlnd 		--with-password-argon2 		--with-sodium=shared 		--with-pdo-sqlite=/usr 		--with-sqlite3=/usr 				--with-curl 		--with-iconv 		--with-openssl 		--with-readline 		--with-zlib 				--disable-phpdbg 				--with-pear 				$(test "$gnuArch" = 'riscv64-linux-gnu' && echo '--without-pcre-jit') 		--with-libdir="lib/$debMultiarch" 				--disable-cgi 				--with-apxs2 	; 	make -j "$(nproc)"; 	find -type f -name '*.a' -delete; 	make install; 	find 		/usr/local 		-type f 		-perm '/0111' 		-exec sh -euxc ' 			strip --strip-all "$@" || : 		' -- '{}' + 	; 	make clean; 		cp -v php.ini-* "$PHP_INI_DIR/"; 		cd /; 	docker-php-source delete; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -rt dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		pecl update-channels; 	rm -rf /tmp/pear ~/.pearrc; 		php --version # buildkit
# Sat, 19 Dec 2026 02:34:13 GMT
COPY docker-php-ext-* docker-php-entrypoint /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:34:14 GMT
RUN docker-php-ext-enable opcache # buildkit
# Sat, 19 Dec 2026 02:34:14 GMT
RUN docker-php-ext-enable sodium # buildkit
# Sat, 19 Dec 2026 02:34:14 GMT
ENTRYPOINT ["docker-php-entrypoint"]
# Sat, 19 Dec 2026 02:34:14 GMT
STOPSIGNAL SIGWINCH
# Sat, 19 Dec 2026 02:34:14 GMT
COPY apache2-foreground /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:34:14 GMT
WORKDIR /var/www/html
# Sat, 19 Dec 2026 02:34:14 GMT
EXPOSE map[80/tcp:{}]
# Sat, 19 Dec 2026 02:34:14 GMT
CMD ["apache2-foreground"]
# Sat, 19 Dec 2026 03:32:56 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ghostscript 		libheif-plugin-aomenc 		libheif-plugin-x265 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:34:28 GMT
RUN set -ex; 		savedAptMark="$(apt-mark showmanual)"; 		apt-get update; 	apt-get install -y --no-install-recommends 		libavif-dev 		libfreetype6-dev 		libicu-dev 		libjpeg-dev 		libmagickwand-dev 		libpng-dev 		libwebp-dev 		libzip-dev 	; 		docker-php-ext-configure gd 		--with-avif 		--with-freetype 		--with-jpeg 		--with-webp 	; 	docker-php-ext-install -j "$(nproc)" 		bcmath 		exif 		gd 		intl 		mysqli 		zip 	; 	pecl install imagick-3.8.1; 	docker-php-ext-enable imagick; 	rm -r /tmp/pear; 		out="$(php -r 'exit(0);')"; 	[ -z "$out" ]; 	err="$(php -r 'exit(0);' 3>&1 1>&2 2>&3)"; 	[ -z "$err" ]; 		extDir="$(php -r 'echo ini_get("extension_dir");')"; 	[ -d "$extDir" ]; 	apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	ldd "$extDir"/*.so 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -rt apt-mark manual; 		apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		! { ldd "$extDir"/*.so | grep 'not found'; }; 	err="$(php --version 3>&1 1>&2 2>&3)"; 	[ -z "$err" ] # buildkit
# Sat, 19 Dec 2026 03:34:28 GMT
RUN set -eux; 	{ 		echo 'opcache.memory_consumption=128'; 		echo 'opcache.interned_strings_buffer=8'; 		echo 'opcache.max_accelerated_files=4000'; 		echo 'opcache.revalidate_freq=2'; 	} > "$PHP_INI_DIR/conf.d/opcache-recommended.ini" # buildkit
# Sat, 19 Dec 2026 03:34:29 GMT
RUN set -eux; 	{ 		echo 'error_reporting = E_ERROR | E_WARNING | E_PARSE | E_CORE_ERROR | E_CORE_WARNING | E_COMPILE_ERROR | E_COMPILE_WARNING | E_RECOVERABLE_ERROR'; 		echo 'display_errors = Off'; 		echo 'display_startup_errors = Off'; 		echo 'log_errors = On'; 		echo 'error_log = /dev/stderr'; 		echo 'log_errors_max_len = 1024'; 		echo 'ignore_repeated_errors = On'; 		echo 'ignore_repeated_source = Off'; 		echo 'html_errors = Off'; 	} > "$PHP_INI_DIR/conf.d/error-logging.ini" # buildkit
# Sat, 19 Dec 2026 03:34:29 GMT
RUN set -eux; 	a2enmod rewrite expires; 		a2enmod remoteip; 	{ 		echo 'RemoteIPHeader X-Forwarded-For'; 		echo 'RemoteIPInternalProxy 10.0.0.0/8'; 		echo 'RemoteIPInternalProxy 172.16.0.0/12'; 		echo 'RemoteIPInternalProxy 192.168.0.0/16'; 		echo 'RemoteIPInternalProxy 169.254.0.0/16'; 		echo 'RemoteIPInternalProxy 127.0.0.0/8'; 	} > /etc/apache2/conf-available/remoteip.conf; 	a2enconf remoteip; 	find /etc/apache2 -type f -name '*.conf' -exec sed -ri 's/([[:space:]]*LogFormat[[:space:]]+"[^"]*)%h([^"]*")/\1%a\2/g' '{}' + # buildkit
# Sat, 19 Dec 2026 03:34:32 GMT
RUN set -eux; 	version='7.2'; 	sha1='c637150bf7f49be7027514ba96cc3ff5389caf40'; 		curl -o wordpress.tar.gz -fL "https://wordpress.org/wordpress-$version.tar.gz"; 	echo "$sha1 *wordpress.tar.gz" | sha1sum -c -; 		tar -xzf wordpress.tar.gz -C /usr/src/; 	rm wordpress.tar.gz; 		[ ! -e /usr/src/wordpress/.htaccess ]; 	{ 		echo '# BEGIN WordPress'; 		echo ''; 		echo 'RewriteEngine On'; 		echo 'RewriteRule .* - [E=HTTP_AUTHORIZATION:%{HTTP:Authorization}]'; 		echo 'RewriteBase /'; 		echo 'RewriteRule ^index\.php$ - [L]'; 		echo 'RewriteCond %{REQUEST_FILENAME} !-f'; 		echo 'RewriteCond %{REQUEST_FILENAME} !-d'; 		echo 'RewriteRule . /index.php [L]'; 		echo ''; 		echo '# END WordPress'; 	} > /usr/src/wordpress/.htaccess; 		chown -R www-data:www-data /usr/src/wordpress; 	mkdir wp-content; 	for dir in /usr/src/wordpress/wp-content/*/ cache; do 		dir="$(basename "${dir%/}")"; 		mkdir "wp-content/$dir"; 	done; 	chown -R www-data:www-data wp-content; 	chmod -R 1777 wp-content # buildkit
# Sat, 19 Dec 2026 03:34:32 GMT
VOLUME [/var/www/html]
# Sat, 19 Dec 2026 03:34:32 GMT
COPY --chown=www-data:www-data wp-config-docker.php /usr/src/wordpress/ # buildkit
# Sat, 19 Dec 2026 03:34:32 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 03:34:32 GMT
RUN ln -svfT docker-entrypoint.sh /usr/local/bin/docker-ensure-installed.sh # buildkit
# Sat, 19 Dec 2026 03:34:32 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 03:34:32 GMT
CMD ["apache2-foreground"]
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1cdc7dd46d8cbd47db5ba186ba3c1b64cfe4ced8ed68e3e52e9e9811eb7ef667`  
		Last Modified: Sat, 19 Dec 2026 02:22:57 GMT  
		Size: 225.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a8a4b0fa31a1346555c3b9384f57ebc268740ce8943544e0dd5b80d63d67920a`  
		Last Modified: Sat, 19 Dec 2026 02:23:01 GMT  
		Size: 110.1 MB (110139251 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3d9dd695b321b7f1c2c030c13109a390a26041e129db81eaccee1f42c1ff0883`  
		Last Modified: Sat, 19 Dec 2026 02:22:57 GMT  
		Size: 223.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:14288d3c038f77659f1403e1433d6cf1495bb44e29e6d5ef5604240bb994b44a`  
		Last Modified: Sat, 19 Dec 2026 02:22:58 GMT  
		Size: 4.3 MB (4338961 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2991ea167b8a04f55972de79d3d36f65672343e9681cf91beed050ff37b67636`  
		Last Modified: Sat, 19 Dec 2026 02:22:59 GMT  
		Size: 427.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4304e025ecc961de6d42035272e181133bfd01b4ea8906a0596070ac303a1f87`  
		Last Modified: Sat, 19 Dec 2026 02:22:59 GMT  
		Size: 486.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:692a45867ec1d9cd7446ee5a3e8f27510fd415ed3b556e1cd541cb3bdbcab784`  
		Last Modified: Sat, 19 Dec 2026 02:34:27 GMT  
		Size: 12.4 MB (12421370 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b38f4f867a904d96b5472aa109e7a9f73af81c823db8740f708bf2dd56faf2c0`  
		Last Modified: Sat, 19 Dec 2026 02:34:27 GMT  
		Size: 485.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3f482fea8513ea671a2e9e3182bd782af0372e8a86b37a50c168c563ef03eb0a`  
		Last Modified: Sat, 19 Dec 2026 02:34:27 GMT  
		Size: 11.5 MB (11543718 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:db056003f7efc342e188694b9a8170e75a4a81914662db7974762a4b524ae47d`  
		Last Modified: Sat, 19 Dec 2026 02:34:27 GMT  
		Size: 2.5 KB (2459 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bcf6f2224e519f1557b4fabf4ad991a119f958d03fb0cd9a020fa1a9d780bf1a`  
		Last Modified: Sat, 19 Dec 2026 02:34:28 GMT  
		Size: 250.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b4594f0fde9387ae900debdd60003a05fa10b041c3e498781e05d7751ac57162`  
		Last Modified: Sat, 19 Dec 2026 02:34:28 GMT  
		Size: 245.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:27885d31bd73b4905edabc4c57a0fade1c7056c5d871cf2a66a50ab0ede93e9b`  
		Last Modified: Sat, 19 Dec 2026 02:34:29 GMT  
		Size: 889.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a500d6a32d16a774972168d5ec8914a44a8c00f4272855d845f3206abd56f566`  
		Last Modified: Sat, 19 Dec 2026 03:34:53 GMT  
		Size: 34.9 MB (34928727 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:249f06ea078403714ac9bf5221347fbbc8aa1f52aa4ed756e957291bfa99ff8a`  
		Last Modified: Sat, 19 Dec 2026 03:34:53 GMT  
		Size: 28.3 MB (28278282 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3104fefec21cc708c15470b82d224b0869480b26b63b57a9260d13b121b69daf`  
		Last Modified: Sat, 19 Dec 2026 03:34:52 GMT  
		Size: 310.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f88b91d65dc6e632afae9af88c9fc59087394eb41cae3b8126d6bf3cca7059fa`  
		Last Modified: Sat, 19 Dec 2026 03:34:52 GMT  
		Size: 388.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:46fa8de1de3a00f971c6ba017ef3c0990218b987276e2167c104fb27d7209fbc`  
		Last Modified: Sat, 19 Dec 2026 03:34:53 GMT  
		Size: 18.8 KB (18796 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:75282ec823deb20767039c2dcb94e3bc9de92aa4143d22310a2be5cb669e9c11`  
		Last Modified: Sat, 19 Dec 2026 03:34:54 GMT  
		Size: 42.1 MB (42124726 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a82be008594d0f196720ce54ec5b65c2a450a099e27f9574e6a701cbe2e51b61`  
		Last Modified: Sat, 19 Dec 2026 03:34:54 GMT  
		Size: 2.4 KB (2440 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6326c1617a33c101e8c1685ff07414da27d642cc374ed6b8483090951a1b12b1`  
		Last Modified: Sat, 19 Dec 2026 03:34:54 GMT  
		Size: 1.8 KB (1766 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4fa8a54405bd5563f4738e56986d9cc46f4693d9c36a2224ace2ae6fa7ee4d29`  
		Last Modified: Sat, 19 Dec 2026 03:34:55 GMT  
		Size: 195.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `wordpress:7-php8.2-apache` - unknown; unknown

```console
$ docker pull wordpress@sha256:da88a6abb3987dbe15e2e3785266ef19d334d47a017cc41c55dbd69b839d35fe
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.9 MB (8940967 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:15cde5415dd65d989a0a316cfe5c012e233eb17f859bc4d024cde2c63b0d3c53`

```dockerfile
```

-	Layers:
	-	`sha256:4f6445a7108b1a376ecb82ea9874369ca9bf0bdeb627aa65c9d78e9a2173b7f4`  
		Last Modified: Sat, 19 Dec 2026 03:34:52 GMT  
		Size: 8.9 MB (8874971 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e4402187b19175e14dca97e1c7f799778ba83b692daa85848978b003f52e3fed`  
		Last Modified: Sat, 19 Dec 2026 03:34:52 GMT  
		Size: 66.0 KB (65996 bytes)  
		MIME: application/vnd.in-toto+json

### `wordpress:7-php8.2-apache` - linux; 386

```console
$ docker pull wordpress@sha256:92a07872046d5a9a710bb967e64cf9f249454e0526cf0faa1067481eee8c71df
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **279.4 MB (279397461 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cc607692c185f52a405bf846e66da4a8fb5aff6639d5c6398af03691145f6383`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["apache2-foreground"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:20:22 GMT
RUN set -eux; 	{ 		echo 'Package: php*'; 		echo 'Pin: release *'; 		echo 'Pin-Priority: -1'; 	} > /etc/apt/preferences.d/no-debian-php # buildkit
# Sat, 19 Dec 2026 02:20:41 GMT
ENV PHPIZE_DEPS=autoconf 		dpkg-dev 		file 		g++ 		gcc 		libc-dev 		make 		pkgconf 		re2c
# Sat, 19 Dec 2026 02:20:41 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		$PHPIZE_DEPS 		ca-certificates 		curl 		xz-utils 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 02:20:41 GMT
ENV PHP_INI_DIR=/usr/local/etc/php
# Sat, 19 Dec 2026 02:20:41 GMT
RUN set -eux; 	mkdir -p "$PHP_INI_DIR/conf.d"; 	[ ! -d /var/www/html ]; 	mkdir -p /var/www/html; 	chown www-data:www-data /var/www/html; 	chmod 1777 /var/www/html # buildkit
# Sat, 19 Dec 2026 02:20:41 GMT
ENV APACHE_CONFDIR=/etc/apache2
# Sat, 19 Dec 2026 02:20:41 GMT
ENV APACHE_ENVVARS=/etc/apache2/envvars
# Sat, 19 Dec 2026 02:28:09 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends apache2; 	apt-get dist-clean; 		sed -ri 's/^export ([^=]+)=(.*)$/: ${\1:=\2}\nexport \1/' "$APACHE_ENVVARS"; 		. "$APACHE_ENVVARS"; 	for dir in 		"$APACHE_LOCK_DIR" 		"$APACHE_RUN_DIR" 		"$APACHE_LOG_DIR" 		"$APACHE_RUN_DIR/socks" 	; do 		rm -rvf "$dir"; 		mkdir -p "$dir"; 		chown "$APACHE_RUN_USER:$APACHE_RUN_GROUP" "$dir"; 		chmod 1777 "$dir"; 	done; 		rm -rvf /var/www/html/*; 		ln -sfT /dev/stderr "$APACHE_LOG_DIR/error.log"; 	ln -sfT /dev/stdout "$APACHE_LOG_DIR/access.log"; 	ln -sfT /dev/stdout "$APACHE_LOG_DIR/other_vhosts_access.log"; 	chown -R --no-dereference "$APACHE_RUN_USER:$APACHE_RUN_GROUP" "$APACHE_LOG_DIR" # buildkit
# Sat, 19 Dec 2026 02:28:09 GMT
RUN a2dismod mpm_event && a2enmod mpm_prefork # buildkit
# Sat, 19 Dec 2026 02:28:09 GMT
RUN { 		echo '<FilesMatch \.php$>'; 		echo '\tSetHandler application/x-httpd-php'; 		echo '</FilesMatch>'; 		echo; 		echo 'DirectoryIndex disabled'; 		echo 'DirectoryIndex index.php index.html'; 		echo; 		echo '<Directory /var/www/>'; 		echo '\tOptions -Indexes'; 		echo '\tAllowOverride All'; 		echo '</Directory>'; 	} | tee "$APACHE_CONFDIR/conf-available/docker-php.conf" 	&& a2enconf docker-php # buildkit
# Sat, 19 Dec 2026 02:28:09 GMT
ENV PHP_CFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Sat, 19 Dec 2026 02:28:09 GMT
ENV PHP_CPPFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Sat, 19 Dec 2026 02:28:09 GMT
ENV PHP_LDFLAGS=-Wl,-O1 -pie
# Sat, 19 Dec 2026 02:28:09 GMT
ENV GPG_KEYS=39B641343D8C104B2B146DC3F9C39DC0B9698544 E60913E4DF209907D8E30D96659A97C9CF2A795A 1198C0117593497A5EC5C199286AF1F9897469DC
# Sat, 19 Dec 2026 02:28:09 GMT
ENV PHP_VERSION=8.2.37
# Sat, 19 Dec 2026 02:28:09 GMT
ENV PHP_URL=https://www.php.net/distributions/php-8.2.37.tar.xz PHP_ASC_URL=https://www.php.net/distributions/php-8.2.37.tar.xz.asc
# Sat, 19 Dec 2026 02:28:09 GMT
ENV PHP_SHA256=aa378de49f461ec66f17e9f6ed6df755452744680fad67275df60e70b40c4263
# Sat, 19 Dec 2026 02:28:18 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends gnupg; 	apt-get dist-clean; 		mkdir -p /usr/src; 	cd /usr/src; 		curl -fsSL -o php.tar.xz "$PHP_URL"; 		if [ -n "$PHP_SHA256" ]; then 		echo "$PHP_SHA256 *php.tar.xz" | sha256sum -c -; 	fi; 		curl -fsSL -o php.tar.xz.asc "$PHP_ASC_URL"; 	export GNUPGHOME="$(mktemp -d)"; 	for key in $GPG_KEYS; do 		gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	done; 	gpg --batch --verify php.tar.xz.asc php.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false # buildkit
# Sat, 19 Dec 2026 02:28:18 GMT
COPY docker-php-source /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:31:13 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		apache2-dev 		libargon2-dev 		libcurl4-openssl-dev 		libonig-dev 		libreadline-dev 		libsodium-dev 		libsqlite3-dev 		libssl-dev 		libxml2-dev 		zlib1g-dev 	; 		export 		CFLAGS="$PHP_CFLAGS" 		CPPFLAGS="$PHP_CPPFLAGS" 		LDFLAGS="$PHP_LDFLAGS" 		PHP_BUILD_PROVIDER='https://github.com/docker-library/php' 		PHP_UNAME='Linux - Docker' 	; 	docker-php-source extract; 	cd /usr/src/php; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	debMultiarch="$(dpkg-architecture --query DEB_BUILD_MULTIARCH)"; 	if [ ! -d /usr/include/curl ]; then 		ln -sT "/usr/include/$debMultiarch/curl" /usr/local/include/curl; 	fi; 	case "$gnuArch" in 		'i686-linux-'*) 			export 				CFLAGS="$CFLAGS -msse2 -mfpmath=sse" 				CPPFLAGS="$CPPFLAGS -msse2 -mfpmath=sse" 			; 			;; 	esac; 	test "$PHP_INI_DIR" != "${PHP_INI_DIR%/php}"; 	./configure 		--build="$gnuArch" 		--sysconfdir="${PHP_INI_DIR%/php}" 		--with-config-file-path="$PHP_INI_DIR" 		--with-config-file-scan-dir="$PHP_INI_DIR/conf.d" 				--enable-option-checking=fatal 				--with-mhash 				--with-pic 				--enable-mbstring 		--enable-mysqlnd 		--with-password-argon2 		--with-sodium=shared 		--with-pdo-sqlite=/usr 		--with-sqlite3=/usr 				--with-curl 		--with-iconv 		--with-openssl 		--with-readline 		--with-zlib 				--disable-phpdbg 				--with-pear 				$(test "$gnuArch" = 'riscv64-linux-gnu' && echo '--without-pcre-jit') 		--with-libdir="lib/$debMultiarch" 				--disable-cgi 				--with-apxs2 	; 	make -j "$(nproc)"; 	find -type f -name '*.a' -delete; 	make install; 	find 		/usr/local 		-type f 		-perm '/0111' 		-exec sh -euxc ' 			strip --strip-all "$@" || : 		' -- '{}' + 	; 	make clean; 		cp -v php.ini-* "$PHP_INI_DIR/"; 		cd /; 	docker-php-source delete; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -rt dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		pecl update-channels; 	rm -rf /tmp/pear ~/.pearrc; 		php --version # buildkit
# Sat, 19 Dec 2026 02:31:13 GMT
COPY docker-php-ext-* docker-php-entrypoint /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:31:13 GMT
RUN docker-php-ext-enable opcache # buildkit
# Sat, 19 Dec 2026 02:31:13 GMT
RUN docker-php-ext-enable sodium # buildkit
# Sat, 19 Dec 2026 02:31:13 GMT
ENTRYPOINT ["docker-php-entrypoint"]
# Sat, 19 Dec 2026 02:31:13 GMT
STOPSIGNAL SIGWINCH
# Sat, 19 Dec 2026 02:31:13 GMT
COPY apache2-foreground /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:31:13 GMT
WORKDIR /var/www/html
# Sat, 19 Dec 2026 02:31:13 GMT
EXPOSE map[80/tcp:{}]
# Sat, 19 Dec 2026 02:31:13 GMT
CMD ["apache2-foreground"]
# Sat, 19 Dec 2026 03:19:04 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ghostscript 		libheif-plugin-aomenc 		libheif-plugin-x265 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:20:41 GMT
RUN set -ex; 		savedAptMark="$(apt-mark showmanual)"; 		apt-get update; 	apt-get install -y --no-install-recommends 		libavif-dev 		libfreetype6-dev 		libicu-dev 		libjpeg-dev 		libmagickwand-dev 		libpng-dev 		libwebp-dev 		libzip-dev 	; 		docker-php-ext-configure gd 		--with-avif 		--with-freetype 		--with-jpeg 		--with-webp 	; 	docker-php-ext-install -j "$(nproc)" 		bcmath 		exif 		gd 		intl 		mysqli 		zip 	; 	pecl install imagick-3.8.1; 	docker-php-ext-enable imagick; 	rm -r /tmp/pear; 		out="$(php -r 'exit(0);')"; 	[ -z "$out" ]; 	err="$(php -r 'exit(0);' 3>&1 1>&2 2>&3)"; 	[ -z "$err" ]; 		extDir="$(php -r 'echo ini_get("extension_dir");')"; 	[ -d "$extDir" ]; 	apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	ldd "$extDir"/*.so 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -rt apt-mark manual; 		apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		! { ldd "$extDir"/*.so | grep 'not found'; }; 	err="$(php --version 3>&1 1>&2 2>&3)"; 	[ -z "$err" ] # buildkit
# Sat, 19 Dec 2026 03:20:41 GMT
RUN set -eux; 	{ 		echo 'opcache.memory_consumption=128'; 		echo 'opcache.interned_strings_buffer=8'; 		echo 'opcache.max_accelerated_files=4000'; 		echo 'opcache.revalidate_freq=2'; 	} > "$PHP_INI_DIR/conf.d/opcache-recommended.ini" # buildkit
# Sat, 19 Dec 2026 03:20:41 GMT
RUN set -eux; 	{ 		echo 'error_reporting = E_ERROR | E_WARNING | E_PARSE | E_CORE_ERROR | E_CORE_WARNING | E_COMPILE_ERROR | E_COMPILE_WARNING | E_RECOVERABLE_ERROR'; 		echo 'display_errors = Off'; 		echo 'display_startup_errors = Off'; 		echo 'log_errors = On'; 		echo 'error_log = /dev/stderr'; 		echo 'log_errors_max_len = 1024'; 		echo 'ignore_repeated_errors = On'; 		echo 'ignore_repeated_source = Off'; 		echo 'html_errors = Off'; 	} > "$PHP_INI_DIR/conf.d/error-logging.ini" # buildkit
# Sat, 19 Dec 2026 03:20:41 GMT
RUN set -eux; 	a2enmod rewrite expires; 		a2enmod remoteip; 	{ 		echo 'RemoteIPHeader X-Forwarded-For'; 		echo 'RemoteIPInternalProxy 10.0.0.0/8'; 		echo 'RemoteIPInternalProxy 172.16.0.0/12'; 		echo 'RemoteIPInternalProxy 192.168.0.0/16'; 		echo 'RemoteIPInternalProxy 169.254.0.0/16'; 		echo 'RemoteIPInternalProxy 127.0.0.0/8'; 	} > /etc/apache2/conf-available/remoteip.conf; 	a2enconf remoteip; 	find /etc/apache2 -type f -name '*.conf' -exec sed -ri 's/([[:space:]]*LogFormat[[:space:]]+"[^"]*)%h([^"]*")/\1%a\2/g' '{}' + # buildkit
# Sat, 19 Dec 2026 03:20:44 GMT
RUN set -eux; 	version='7.2'; 	sha1='c637150bf7f49be7027514ba96cc3ff5389caf40'; 		curl -o wordpress.tar.gz -fL "https://wordpress.org/wordpress-$version.tar.gz"; 	echo "$sha1 *wordpress.tar.gz" | sha1sum -c -; 		tar -xzf wordpress.tar.gz -C /usr/src/; 	rm wordpress.tar.gz; 		[ ! -e /usr/src/wordpress/.htaccess ]; 	{ 		echo '# BEGIN WordPress'; 		echo ''; 		echo 'RewriteEngine On'; 		echo 'RewriteRule .* - [E=HTTP_AUTHORIZATION:%{HTTP:Authorization}]'; 		echo 'RewriteBase /'; 		echo 'RewriteRule ^index\.php$ - [L]'; 		echo 'RewriteCond %{REQUEST_FILENAME} !-f'; 		echo 'RewriteCond %{REQUEST_FILENAME} !-d'; 		echo 'RewriteRule . /index.php [L]'; 		echo ''; 		echo '# END WordPress'; 	} > /usr/src/wordpress/.htaccess; 		chown -R www-data:www-data /usr/src/wordpress; 	mkdir wp-content; 	for dir in /usr/src/wordpress/wp-content/*/ cache; do 		dir="$(basename "${dir%/}")"; 		mkdir "wp-content/$dir"; 	done; 	chown -R www-data:www-data wp-content; 	chmod -R 1777 wp-content # buildkit
# Sat, 19 Dec 2026 03:20:44 GMT
VOLUME [/var/www/html]
# Sat, 19 Dec 2026 03:20:44 GMT
COPY --chown=www-data:www-data wp-config-docker.php /usr/src/wordpress/ # buildkit
# Sat, 19 Dec 2026 03:20:44 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 03:20:44 GMT
RUN ln -svfT docker-entrypoint.sh /usr/local/bin/docker-ensure-installed.sh # buildkit
# Sat, 19 Dec 2026 03:20:44 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 03:20:44 GMT
CMD ["apache2-foreground"]
```

-	Layers:
	-	`sha256:fa3b425bceec8c30f26c22d8a5db7c56ee56338a3482a586601cac5c53df26c6`  
		Last Modified: Sat, 19 Dec 2026 01:16:48 GMT  
		Size: 31.4 MB (31445065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5cc3131dc9a15b4e622672e84382e7685b7a37ad6f8d8c329f479a2f51b649ee`  
		Last Modified: Sat, 19 Dec 2026 02:24:30 GMT  
		Size: 225.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9f39ff7081302240e695bd72eedaf6ffcb762498793d799dd2614a07b3c976be`  
		Last Modified: Sat, 19 Dec 2026 02:24:37 GMT  
		Size: 116.1 MB (116098598 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b2d80729e44913231505ad7d906dfd2cb6321729ac91894231dbce2072d35593`  
		Last Modified: Sat, 19 Dec 2026 02:24:30 GMT  
		Size: 223.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6e6a0ccad159f00db35706fbe2d4035a35cf20475da3c0b42800fb03f89199b5`  
		Last Modified: Sat, 19 Dec 2026 02:31:26 GMT  
		Size: 4.5 MB (4498609 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:42faadc58cf50e73e5c6546b1bf534e65558966b07ad3cfa7069dcb95d67b941`  
		Last Modified: Sat, 19 Dec 2026 02:31:25 GMT  
		Size: 433.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ab65316a715669965504248d1e8d1d3dcd3e40ca14931abe1216fdca60c682f2`  
		Last Modified: Sat, 19 Dec 2026 02:31:25 GMT  
		Size: 484.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:200f499e3ccbf9f6e3f475f9e890dd649a93e7cc63a5fe46855c6f5534684e29`  
		Last Modified: Sat, 19 Dec 2026 02:31:26 GMT  
		Size: 12.4 MB (12420754 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ca687f7c875ec936a9d082f6eca553ecdbfc4becca24e0e89ef75510464610c1`  
		Last Modified: Sat, 19 Dec 2026 02:31:26 GMT  
		Size: 488.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:00b85b25aaf7f5a825d7e24c1173f5e842c522293a0a3774e7c85eeaeaae27f1`  
		Last Modified: Sat, 19 Dec 2026 02:31:27 GMT  
		Size: 11.8 MB (11806210 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:df92c5321225e37028cf7f2b011eb077b59ada2854e1b87713cf0e2167c29d13`  
		Last Modified: Sat, 19 Dec 2026 02:31:27 GMT  
		Size: 2.5 KB (2457 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:677f2d8b8da7e25ad2c5af1ad45091da7b896f2a37b536773733851503e57fc1`  
		Last Modified: Sat, 19 Dec 2026 02:31:27 GMT  
		Size: 252.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:077b83a244ec36ac76a3939cdef3bf2dae87f1d01c46012dfd70c1081599a4a2`  
		Last Modified: Sat, 19 Dec 2026 02:31:28 GMT  
		Size: 247.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8fad0b1f7a55429c8daf2df2e3f98344174e3945c327660775d714da3fea4784`  
		Last Modified: Sat, 19 Dec 2026 02:31:28 GMT  
		Size: 889.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f3ed7a26fa157f00a90b9933975a76dcdaa74a493077bfe0533e06565b0e1b2b`  
		Last Modified: Sat, 19 Dec 2026 03:21:05 GMT  
		Size: 33.0 MB (32953702 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1e06373956ca3ad8de0bd54ad43c6a265ad52d2f312d549143c650ef82a34a0c`  
		Last Modified: Sat, 19 Dec 2026 03:21:05 GMT  
		Size: 28.0 MB (28020123 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6d53fd1a0d4d294eb5a5be02ecc26c8894ee8c7ae7b1899b4b70e03da961c92c`  
		Last Modified: Sat, 19 Dec 2026 03:21:04 GMT  
		Size: 314.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:df4f1f1eab92b27993246bfd225f6e0063ef3028ce4fede59409fbd402233f9a`  
		Last Modified: Sat, 19 Dec 2026 03:21:04 GMT  
		Size: 391.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:beeacf396a1e0ff4a4aec11dd6e4dcf7e335ffe56b4eeea8296ed17c8a47da30`  
		Last Modified: Sat, 19 Dec 2026 03:21:05 GMT  
		Size: 18.8 KB (18794 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7e2c96100ffc5d39fb1c8f47757bee51ee0a15a9dd496685c0cc833b450742cf`  
		Last Modified: Sat, 19 Dec 2026 03:21:06 GMT  
		Size: 42.1 MB (42124768 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a4510f644b9c70acfb3d121aeb48dcbd611485d459081e99b2ccf0ad1206c41e`  
		Last Modified: Sat, 19 Dec 2026 03:21:06 GMT  
		Size: 2.4 KB (2440 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:870c47b3057140da0685e21952135457bc67c0bda1ae432e3df4809e4830867a`  
		Last Modified: Sat, 19 Dec 2026 03:21:06 GMT  
		Size: 1.8 KB (1767 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9aff20ef751c766dad101cc695ae69a67f297d08b0a8c7975f5010972c81345e`  
		Last Modified: Sat, 19 Dec 2026 03:21:06 GMT  
		Size: 196.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `wordpress:7-php8.2-apache` - unknown; unknown

```console
$ docker pull wordpress@sha256:c6adebb43c2926ecd6326ec91ce9b80cad7f3a33911c6d8af2e442e5c389c275
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.8 MB (8813696 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4323c3f3c4b03ac0f6782ed20ad1417cb3271bccdea8fca0680370a750c565b4`

```dockerfile
```

-	Layers:
	-	`sha256:ad1b47755658350fa88bb60d6e86497d5cb8b03836f1b8eb6b4366178fe66351`  
		Last Modified: Sat, 19 Dec 2026 03:21:04 GMT  
		Size: 8.7 MB (8748006 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c67cf3cc63860317f03478dd6f45a4fec1926cc7be763ea358d1c2780f081238`  
		Last Modified: Sat, 19 Dec 2026 03:21:03 GMT  
		Size: 65.7 KB (65690 bytes)  
		MIME: application/vnd.in-toto+json

### `wordpress:7-php8.2-apache` - linux; ppc64le

```console
$ docker pull wordpress@sha256:747f0476d5f380e45bd2614ab8db47cd374481b5a0da70e7a6e14d60f990efd8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **277.5 MB (277501252 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:862c5dbcd31a94a40fe3de0eebdba59430d49e0e9832f7bb5dcdbd0ffb94ae2a`
-	Entrypoint: `["docker-entrypoint.sh"]`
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
ENV GPG_KEYS=39B641343D8C104B2B146DC3F9C39DC0B9698544 E60913E4DF209907D8E30D96659A97C9CF2A795A 1198C0117593497A5EC5C199286AF1F9897469DC
# Sat, 19 Dec 2026 02:45:17 GMT
ENV PHP_VERSION=8.2.37
# Sat, 19 Dec 2026 02:45:17 GMT
ENV PHP_URL=https://www.php.net/distributions/php-8.2.37.tar.xz PHP_ASC_URL=https://www.php.net/distributions/php-8.2.37.tar.xz.asc
# Sat, 19 Dec 2026 02:45:17 GMT
ENV PHP_SHA256=aa378de49f461ec66f17e9f6ed6df755452744680fad67275df60e70b40c4263
# Sat, 19 Dec 2026 04:06:28 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends gnupg; 	apt-get dist-clean; 		mkdir -p /usr/src; 	cd /usr/src; 		curl -fsSL -o php.tar.xz "$PHP_URL"; 		if [ -n "$PHP_SHA256" ]; then 		echo "$PHP_SHA256 *php.tar.xz" | sha256sum -c -; 	fi; 		curl -fsSL -o php.tar.xz.asc "$PHP_ASC_URL"; 	export GNUPGHOME="$(mktemp -d)"; 	for key in $GPG_KEYS; do 		gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	done; 	gpg --batch --verify php.tar.xz.asc php.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false # buildkit
# Sat, 19 Dec 2026 04:06:28 GMT
COPY docker-php-source /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 04:10:54 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		apache2-dev 		libargon2-dev 		libcurl4-openssl-dev 		libonig-dev 		libreadline-dev 		libsodium-dev 		libsqlite3-dev 		libssl-dev 		libxml2-dev 		zlib1g-dev 	; 		export 		CFLAGS="$PHP_CFLAGS" 		CPPFLAGS="$PHP_CPPFLAGS" 		LDFLAGS="$PHP_LDFLAGS" 		PHP_BUILD_PROVIDER='https://github.com/docker-library/php' 		PHP_UNAME='Linux - Docker' 	; 	docker-php-source extract; 	cd /usr/src/php; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	debMultiarch="$(dpkg-architecture --query DEB_BUILD_MULTIARCH)"; 	if [ ! -d /usr/include/curl ]; then 		ln -sT "/usr/include/$debMultiarch/curl" /usr/local/include/curl; 	fi; 	case "$gnuArch" in 		'i686-linux-'*) 			export 				CFLAGS="$CFLAGS -msse2 -mfpmath=sse" 				CPPFLAGS="$CPPFLAGS -msse2 -mfpmath=sse" 			; 			;; 	esac; 	test "$PHP_INI_DIR" != "${PHP_INI_DIR%/php}"; 	./configure 		--build="$gnuArch" 		--sysconfdir="${PHP_INI_DIR%/php}" 		--with-config-file-path="$PHP_INI_DIR" 		--with-config-file-scan-dir="$PHP_INI_DIR/conf.d" 				--enable-option-checking=fatal 				--with-mhash 				--with-pic 				--enable-mbstring 		--enable-mysqlnd 		--with-password-argon2 		--with-sodium=shared 		--with-pdo-sqlite=/usr 		--with-sqlite3=/usr 				--with-curl 		--with-iconv 		--with-openssl 		--with-readline 		--with-zlib 				--disable-phpdbg 				--with-pear 				$(test "$gnuArch" = 'riscv64-linux-gnu' && echo '--without-pcre-jit') 		--with-libdir="lib/$debMultiarch" 				--disable-cgi 				--with-apxs2 	; 	make -j "$(nproc)"; 	find -type f -name '*.a' -delete; 	make install; 	find 		/usr/local 		-type f 		-perm '/0111' 		-exec sh -euxc ' 			strip --strip-all "$@" || : 		' -- '{}' + 	; 	make clean; 		cp -v php.ini-* "$PHP_INI_DIR/"; 		cd /; 	docker-php-source delete; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -rt dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		pecl update-channels; 	rm -rf /tmp/pear ~/.pearrc; 		php --version # buildkit
# Sat, 19 Dec 2026 04:10:54 GMT
COPY docker-php-ext-* docker-php-entrypoint /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 04:10:54 GMT
RUN docker-php-ext-enable opcache # buildkit
# Sat, 19 Dec 2026 04:10:55 GMT
RUN docker-php-ext-enable sodium # buildkit
# Sat, 19 Dec 2026 04:10:55 GMT
ENTRYPOINT ["docker-php-entrypoint"]
# Sat, 19 Dec 2026 04:10:55 GMT
STOPSIGNAL SIGWINCH
# Sat, 19 Dec 2026 04:10:55 GMT
COPY apache2-foreground /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 04:10:56 GMT
WORKDIR /var/www/html
# Sat, 19 Dec 2026 04:10:56 GMT
EXPOSE map[80/tcp:{}]
# Sat, 19 Dec 2026 04:10:56 GMT
CMD ["apache2-foreground"]
# Sat, 19 Dec 2026 11:22:59 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ghostscript 		libheif-plugin-aomenc 		libheif-plugin-x265 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 11:26:34 GMT
RUN set -ex; 		savedAptMark="$(apt-mark showmanual)"; 		apt-get update; 	apt-get install -y --no-install-recommends 		libavif-dev 		libfreetype6-dev 		libicu-dev 		libjpeg-dev 		libmagickwand-dev 		libpng-dev 		libwebp-dev 		libzip-dev 	; 		docker-php-ext-configure gd 		--with-avif 		--with-freetype 		--with-jpeg 		--with-webp 	; 	docker-php-ext-install -j "$(nproc)" 		bcmath 		exif 		gd 		intl 		mysqli 		zip 	; 	pecl install imagick-3.8.1; 	docker-php-ext-enable imagick; 	rm -r /tmp/pear; 		out="$(php -r 'exit(0);')"; 	[ -z "$out" ]; 	err="$(php -r 'exit(0);' 3>&1 1>&2 2>&3)"; 	[ -z "$err" ]; 		extDir="$(php -r 'echo ini_get("extension_dir");')"; 	[ -d "$extDir" ]; 	apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	ldd "$extDir"/*.so 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -rt apt-mark manual; 		apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		! { ldd "$extDir"/*.so | grep 'not found'; }; 	err="$(php --version 3>&1 1>&2 2>&3)"; 	[ -z "$err" ] # buildkit
# Sat, 19 Dec 2026 11:26:34 GMT
RUN set -eux; 	{ 		echo 'opcache.memory_consumption=128'; 		echo 'opcache.interned_strings_buffer=8'; 		echo 'opcache.max_accelerated_files=4000'; 		echo 'opcache.revalidate_freq=2'; 	} > "$PHP_INI_DIR/conf.d/opcache-recommended.ini" # buildkit
# Sat, 19 Dec 2026 11:26:35 GMT
RUN set -eux; 	{ 		echo 'error_reporting = E_ERROR | E_WARNING | E_PARSE | E_CORE_ERROR | E_CORE_WARNING | E_COMPILE_ERROR | E_COMPILE_WARNING | E_RECOVERABLE_ERROR'; 		echo 'display_errors = Off'; 		echo 'display_startup_errors = Off'; 		echo 'log_errors = On'; 		echo 'error_log = /dev/stderr'; 		echo 'log_errors_max_len = 1024'; 		echo 'ignore_repeated_errors = On'; 		echo 'ignore_repeated_source = Off'; 		echo 'html_errors = Off'; 	} > "$PHP_INI_DIR/conf.d/error-logging.ini" # buildkit
# Sat, 19 Dec 2026 11:26:36 GMT
RUN set -eux; 	a2enmod rewrite expires; 		a2enmod remoteip; 	{ 		echo 'RemoteIPHeader X-Forwarded-For'; 		echo 'RemoteIPInternalProxy 10.0.0.0/8'; 		echo 'RemoteIPInternalProxy 172.16.0.0/12'; 		echo 'RemoteIPInternalProxy 192.168.0.0/16'; 		echo 'RemoteIPInternalProxy 169.254.0.0/16'; 		echo 'RemoteIPInternalProxy 127.0.0.0/8'; 	} > /etc/apache2/conf-available/remoteip.conf; 	a2enconf remoteip; 	find /etc/apache2 -type f -name '*.conf' -exec sed -ri 's/([[:space:]]*LogFormat[[:space:]]+"[^"]*)%h([^"]*")/\1%a\2/g' '{}' + # buildkit
# Sat, 19 Dec 2026 11:26:40 GMT
RUN set -eux; 	version='7.2'; 	sha1='c637150bf7f49be7027514ba96cc3ff5389caf40'; 		curl -o wordpress.tar.gz -fL "https://wordpress.org/wordpress-$version.tar.gz"; 	echo "$sha1 *wordpress.tar.gz" | sha1sum -c -; 		tar -xzf wordpress.tar.gz -C /usr/src/; 	rm wordpress.tar.gz; 		[ ! -e /usr/src/wordpress/.htaccess ]; 	{ 		echo '# BEGIN WordPress'; 		echo ''; 		echo 'RewriteEngine On'; 		echo 'RewriteRule .* - [E=HTTP_AUTHORIZATION:%{HTTP:Authorization}]'; 		echo 'RewriteBase /'; 		echo 'RewriteRule ^index\.php$ - [L]'; 		echo 'RewriteCond %{REQUEST_FILENAME} !-f'; 		echo 'RewriteCond %{REQUEST_FILENAME} !-d'; 		echo 'RewriteRule . /index.php [L]'; 		echo ''; 		echo '# END WordPress'; 	} > /usr/src/wordpress/.htaccess; 		chown -R www-data:www-data /usr/src/wordpress; 	mkdir wp-content; 	for dir in /usr/src/wordpress/wp-content/*/ cache; do 		dir="$(basename "${dir%/}")"; 		mkdir "wp-content/$dir"; 	done; 	chown -R www-data:www-data wp-content; 	chmod -R 1777 wp-content # buildkit
# Sat, 19 Dec 2026 11:26:40 GMT
VOLUME [/var/www/html]
# Sat, 19 Dec 2026 11:26:40 GMT
COPY --chown=www-data:www-data wp-config-docker.php /usr/src/wordpress/ # buildkit
# Sat, 19 Dec 2026 11:26:42 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 11:26:44 GMT
RUN ln -svfT docker-entrypoint.sh /usr/local/bin/docker-ensure-installed.sh # buildkit
# Sat, 19 Dec 2026 11:26:44 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 11:26:44 GMT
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
	-	`sha256:af5c71d48f80b58849dc1318eea8a7c7910987266fff4c6b2038f7c4f04e76ee`  
		Last Modified: Sat, 19 Dec 2026 04:11:24 GMT  
		Size: 12.4 MB (12428292 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:39fb221ed3605e5985b9d7a8b0a422531f53d5b531a92ab21697cb5a57c4728e`  
		Last Modified: Sat, 19 Dec 2026 04:11:23 GMT  
		Size: 488.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:73dddd3e83a508df6e8993b1c7eb6041766dfd92334d1ee7283361ccc9143f6d`  
		Last Modified: Sat, 19 Dec 2026 04:11:24 GMT  
		Size: 11.9 MB (11932717 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c2a99abae16a9d3471ea8254fa088217489ad592fb5fddd48b2427af73e89141`  
		Last Modified: Sat, 19 Dec 2026 04:11:23 GMT  
		Size: 2.5 KB (2458 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ec3f4e0a79af73039c750a183267b33967046bf7c9d27fe68710a7de9f77d20f`  
		Last Modified: Sat, 19 Dec 2026 04:11:25 GMT  
		Size: 249.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3c10256a164878dd95d0413ea4c07f2b9956aa540a335a79012ac8e6c2bc1d37`  
		Last Modified: Sat, 19 Dec 2026 04:11:25 GMT  
		Size: 245.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:599ec6f490532e7a10bf4a605090f0f29403b6bb9d46642d6477ef45e1e45301`  
		Last Modified: Sat, 19 Dec 2026 04:11:25 GMT  
		Size: 887.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f58dfca147b06c6c45463eaf4909b2fabf66adaf073fd466f84eee3a5c5321e2`  
		Last Modified: Sat, 19 Dec 2026 11:27:34 GMT  
		Size: 33.5 MB (33494671 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:804c2e84c4f104e3a3587663757fb2cb54c22053333f9c48ef73ee06d48b64ae`  
		Last Modified: Sat, 19 Dec 2026 11:27:34 GMT  
		Size: 29.3 MB (29260800 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f36aa05ae1a18980e0c751f54ef905c68d89a7869a605a7d061762130953e7e5`  
		Last Modified: Sat, 19 Dec 2026 11:27:32 GMT  
		Size: 312.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a8c3a8c56d7868f95ee18e9dd02fa63f43802ced86c715f5fafca1c8aca7d673`  
		Last Modified: Sat, 19 Dec 2026 11:27:32 GMT  
		Size: 392.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dd6533648e37ff121a58ecc2bc5cbb0de135932024d43e379616f166db69bbb6`  
		Last Modified: Sat, 19 Dec 2026 11:27:34 GMT  
		Size: 18.8 KB (18823 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5563f2cb64f76a65e19b7d3f1710ceb0ee1f3f037d692071606670c67718c13d`  
		Last Modified: Sat, 19 Dec 2026 11:27:35 GMT  
		Size: 42.1 MB (42124768 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b7d6308fa1577f9bc4dc3d6ba1d0b9ecb7443da5d79fdc5bb00518d2b4871a24`  
		Last Modified: Sat, 19 Dec 2026 11:27:35 GMT  
		Size: 2.4 KB (2440 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:efa936bc4795b2d21a5aff6901902ded5f78b88e15b9e1027663306f07f4595c`  
		Last Modified: Sat, 19 Dec 2026 11:27:35 GMT  
		Size: 1.8 KB (1764 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ccc83710909ae14d1fb2e90ddefd96b87a9b7193058650ecc257cb5660244146`  
		Last Modified: Sat, 19 Dec 2026 11:27:35 GMT  
		Size: 196.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `wordpress:7-php8.2-apache` - unknown; unknown

```console
$ docker pull wordpress@sha256:6b8e748725d421e4032fae3acabbec7fd6323537a85d990d7aabb96c8d24bc7e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.8 MB (8843935 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4e48f9fbb55b5ee948a2b8f8529674f2e9da84fbdffb98cd5a6b07c17130fe0b`

```dockerfile
```

-	Layers:
	-	`sha256:abfb49213077f0f858c9f3b5db54f1e9aaa42832af70988d9ed40acf7f203b2a`  
		Last Modified: Sat, 19 Dec 2026 11:27:32 GMT  
		Size: 8.8 MB (8778101 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:00779c467a2a906c23f8fe403039860a0ea193fd046d21330792e4b3f1e2c5a0`  
		Last Modified: Sat, 19 Dec 2026 11:27:32 GMT  
		Size: 65.8 KB (65834 bytes)  
		MIME: application/vnd.in-toto+json

### `wordpress:7-php8.2-apache` - linux; riscv64

```console
$ docker pull wordpress@sha256:c03d3135541cbff805b4ac9289a1f07624bf894b0c727fce4aec881491ee617c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **302.5 MB (302456858 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d0da3dc1760e028ae9fa85d5c09dfa4d55d2399172ff0cd2a68e068b8f30283c`
-	Entrypoint: `["docker-entrypoint.sh"]`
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
ENV GPG_KEYS=39B641343D8C104B2B146DC3F9C39DC0B9698544 E60913E4DF209907D8E30D96659A97C9CF2A795A 1198C0117593497A5EC5C199286AF1F9897469DC
# Wed, 25 Nov 2026 14:12:13 GMT
ENV PHP_VERSION=8.2.36
# Wed, 25 Nov 2026 14:12:13 GMT
ENV PHP_URL=https://www.php.net/distributions/php-8.2.36.tar.xz PHP_ASC_URL=https://www.php.net/distributions/php-8.2.36.tar.xz.asc
# Wed, 25 Nov 2026 14:12:13 GMT
ENV PHP_SHA256=df50a00d2b453096608bf2bd98a9fab9a3df8678a77b93011b65c3cfe9a018fa
# Thu, 26 Nov 2026 08:35:44 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends gnupg; 	apt-get dist-clean; 		mkdir -p /usr/src; 	cd /usr/src; 		curl -fsSL -o php.tar.xz "$PHP_URL"; 		if [ -n "$PHP_SHA256" ]; then 		echo "$PHP_SHA256 *php.tar.xz" | sha256sum -c -; 	fi; 		curl -fsSL -o php.tar.xz.asc "$PHP_ASC_URL"; 	export GNUPGHOME="$(mktemp -d)"; 	for key in $GPG_KEYS; do 		gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	done; 	gpg --batch --verify php.tar.xz.asc php.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false # buildkit
# Thu, 26 Nov 2026 08:35:44 GMT
COPY docker-php-source /usr/local/bin/ # buildkit
# Thu, 26 Nov 2026 09:23:58 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		apache2-dev 		libargon2-dev 		libcurl4-openssl-dev 		libonig-dev 		libreadline-dev 		libsodium-dev 		libsqlite3-dev 		libssl-dev 		libxml2-dev 		zlib1g-dev 	; 		export 		CFLAGS="$PHP_CFLAGS" 		CPPFLAGS="$PHP_CPPFLAGS" 		LDFLAGS="$PHP_LDFLAGS" 		PHP_BUILD_PROVIDER='https://github.com/docker-library/php' 		PHP_UNAME='Linux - Docker' 	; 	docker-php-source extract; 	cd /usr/src/php; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	debMultiarch="$(dpkg-architecture --query DEB_BUILD_MULTIARCH)"; 	if [ ! -d /usr/include/curl ]; then 		ln -sT "/usr/include/$debMultiarch/curl" /usr/local/include/curl; 	fi; 	case "$gnuArch" in 		'i686-linux-'*) 			export 				CFLAGS="$CFLAGS -msse2 -mfpmath=sse" 				CPPFLAGS="$CPPFLAGS -msse2 -mfpmath=sse" 			; 			;; 	esac; 	test "$PHP_INI_DIR" != "${PHP_INI_DIR%/php}"; 	./configure 		--build="$gnuArch" 		--sysconfdir="${PHP_INI_DIR%/php}" 		--with-config-file-path="$PHP_INI_DIR" 		--with-config-file-scan-dir="$PHP_INI_DIR/conf.d" 				--enable-option-checking=fatal 				--with-mhash 				--with-pic 				--enable-mbstring 		--enable-mysqlnd 		--with-password-argon2 		--with-sodium=shared 		--with-pdo-sqlite=/usr 		--with-sqlite3=/usr 				--with-curl 		--with-iconv 		--with-openssl 		--with-readline 		--with-zlib 				--disable-phpdbg 				--with-pear 				$(test "$gnuArch" = 'riscv64-linux-gnu' && echo '--without-pcre-jit') 		--with-libdir="lib/$debMultiarch" 				--disable-cgi 				--with-apxs2 	; 	make -j "$(nproc)"; 	find -type f -name '*.a' -delete; 	make install; 	find 		/usr/local 		-type f 		-perm '/0111' 		-exec sh -euxc ' 			strip --strip-all "$@" || : 		' -- '{}' + 	; 	make clean; 		cp -v php.ini-* "$PHP_INI_DIR/"; 		cd /; 	docker-php-source delete; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -rt dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		pecl update-channels; 	rm -rf /tmp/pear ~/.pearrc; 		php --version # buildkit
# Thu, 26 Nov 2026 09:23:58 GMT
COPY docker-php-ext-* docker-php-entrypoint /usr/local/bin/ # buildkit
# Thu, 26 Nov 2026 09:23:59 GMT
RUN docker-php-ext-enable opcache # buildkit
# Thu, 26 Nov 2026 09:23:59 GMT
RUN docker-php-ext-enable sodium # buildkit
# Thu, 26 Nov 2026 09:23:59 GMT
ENTRYPOINT ["docker-php-entrypoint"]
# Thu, 26 Nov 2026 09:23:59 GMT
STOPSIGNAL SIGWINCH
# Thu, 26 Nov 2026 09:23:59 GMT
COPY apache2-foreground /usr/local/bin/ # buildkit
# Thu, 26 Nov 2026 09:24:00 GMT
WORKDIR /var/www/html
# Thu, 26 Nov 2026 09:24:00 GMT
EXPOSE map[80/tcp:{}]
# Thu, 26 Nov 2026 09:24:00 GMT
CMD ["apache2-foreground"]
# Sun, 29 Nov 2026 08:55:37 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ghostscript 		libheif-plugin-aomenc 		libheif-plugin-x265 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sun, 29 Nov 2026 09:13:16 GMT
RUN set -ex; 		savedAptMark="$(apt-mark showmanual)"; 		apt-get update; 	apt-get install -y --no-install-recommends 		libavif-dev 		libfreetype6-dev 		libicu-dev 		libjpeg-dev 		libmagickwand-dev 		libpng-dev 		libwebp-dev 		libzip-dev 	; 		docker-php-ext-configure gd 		--with-avif 		--with-freetype 		--with-jpeg 		--with-webp 	; 	docker-php-ext-install -j "$(nproc)" 		bcmath 		exif 		gd 		intl 		mysqli 		zip 	; 	pecl install imagick-3.8.1; 	docker-php-ext-enable imagick; 	rm -r /tmp/pear; 		out="$(php -r 'exit(0);')"; 	[ -z "$out" ]; 	err="$(php -r 'exit(0);' 3>&1 1>&2 2>&3)"; 	[ -z "$err" ]; 		extDir="$(php -r 'echo ini_get("extension_dir");')"; 	[ -d "$extDir" ]; 	apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	ldd "$extDir"/*.so 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -rt apt-mark manual; 		apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		! { ldd "$extDir"/*.so | grep 'not found'; }; 	err="$(php --version 3>&1 1>&2 2>&3)"; 	[ -z "$err" ] # buildkit
# Sun, 29 Nov 2026 09:13:17 GMT
RUN set -eux; 	{ 		echo 'opcache.memory_consumption=128'; 		echo 'opcache.interned_strings_buffer=8'; 		echo 'opcache.max_accelerated_files=4000'; 		echo 'opcache.revalidate_freq=2'; 	} > "$PHP_INI_DIR/conf.d/opcache-recommended.ini" # buildkit
# Sun, 29 Nov 2026 09:13:17 GMT
RUN set -eux; 	{ 		echo 'error_reporting = E_ERROR | E_WARNING | E_PARSE | E_CORE_ERROR | E_CORE_WARNING | E_COMPILE_ERROR | E_COMPILE_WARNING | E_RECOVERABLE_ERROR'; 		echo 'display_errors = Off'; 		echo 'display_startup_errors = Off'; 		echo 'log_errors = On'; 		echo 'error_log = /dev/stderr'; 		echo 'log_errors_max_len = 1024'; 		echo 'ignore_repeated_errors = On'; 		echo 'ignore_repeated_source = Off'; 		echo 'html_errors = Off'; 	} > "$PHP_INI_DIR/conf.d/error-logging.ini" # buildkit
# Sun, 29 Nov 2026 09:13:18 GMT
RUN set -eux; 	a2enmod rewrite expires; 		a2enmod remoteip; 	{ 		echo 'RemoteIPHeader X-Forwarded-For'; 		echo 'RemoteIPInternalProxy 10.0.0.0/8'; 		echo 'RemoteIPInternalProxy 172.16.0.0/12'; 		echo 'RemoteIPInternalProxy 192.168.0.0/16'; 		echo 'RemoteIPInternalProxy 169.254.0.0/16'; 		echo 'RemoteIPInternalProxy 127.0.0.0/8'; 	} > /etc/apache2/conf-available/remoteip.conf; 	a2enconf remoteip; 	find /etc/apache2 -type f -name '*.conf' -exec sed -ri 's/([[:space:]]*LogFormat[[:space:]]+"[^"]*)%h([^"]*")/\1%a\2/g' '{}' + # buildkit
# Fri, 11 Dec 2026 03:27:15 GMT
RUN set -eux; 	version='7.2'; 	sha1='c637150bf7f49be7027514ba96cc3ff5389caf40'; 		curl -o wordpress.tar.gz -fL "https://wordpress.org/wordpress-$version.tar.gz"; 	echo "$sha1 *wordpress.tar.gz" | sha1sum -c -; 		tar -xzf wordpress.tar.gz -C /usr/src/; 	rm wordpress.tar.gz; 		[ ! -e /usr/src/wordpress/.htaccess ]; 	{ 		echo '# BEGIN WordPress'; 		echo ''; 		echo 'RewriteEngine On'; 		echo 'RewriteRule .* - [E=HTTP_AUTHORIZATION:%{HTTP:Authorization}]'; 		echo 'RewriteBase /'; 		echo 'RewriteRule ^index\.php$ - [L]'; 		echo 'RewriteCond %{REQUEST_FILENAME} !-f'; 		echo 'RewriteCond %{REQUEST_FILENAME} !-d'; 		echo 'RewriteRule . /index.php [L]'; 		echo ''; 		echo '# END WordPress'; 	} > /usr/src/wordpress/.htaccess; 		chown -R www-data:www-data /usr/src/wordpress; 	mkdir wp-content; 	for dir in /usr/src/wordpress/wp-content/*/ cache; do 		dir="$(basename "${dir%/}")"; 		mkdir "wp-content/$dir"; 	done; 	chown -R www-data:www-data wp-content; 	chmod -R 1777 wp-content # buildkit
# Fri, 11 Dec 2026 03:27:16 GMT
VOLUME [/var/www/html]
# Fri, 11 Dec 2026 03:27:16 GMT
COPY --chown=www-data:www-data wp-config-docker.php /usr/src/wordpress/ # buildkit
# Fri, 11 Dec 2026 03:27:16 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 11 Dec 2026 03:27:16 GMT
RUN ln -svfT docker-entrypoint.sh /usr/local/bin/docker-ensure-installed.sh # buildkit
# Fri, 11 Dec 2026 03:27:16 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 11 Dec 2026 03:27:16 GMT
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
	-	`sha256:8878354f3cf08a00bf15fbc9a3f5ba19540f1bab49cdffad0a0b072f22a269b3`  
		Last Modified: Thu, 26 Nov 2026 09:27:10 GMT  
		Size: 12.4 MB (12410488 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b3e763a75a6011456c5bf611c943ca78f19e73674ac575638ebff2b302b34ab9`  
		Last Modified: Thu, 26 Nov 2026 09:27:06 GMT  
		Size: 486.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2055b68977ec91bda05c7cf0b2c9a9902b18d4fdd06f5e591c0ffe6237308f1e`  
		Last Modified: Thu, 26 Nov 2026 09:27:10 GMT  
		Size: 11.3 MB (11261434 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f19975339558009cb96ec56fd704689b46e214d1c70a0267822e49ed726f05d9`  
		Last Modified: Thu, 26 Nov 2026 09:27:05 GMT  
		Size: 2.5 KB (2464 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fa2fa30d801295d7b3a1c293f5d642761f1fd8653de6ca96f9e7a69314d54cb7`  
		Last Modified: Thu, 26 Nov 2026 09:27:08 GMT  
		Size: 251.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0f94be7100108b7c22bb90cc140ce4354800be11cab59250939fdc990d337fec`  
		Last Modified: Thu, 26 Nov 2026 09:27:08 GMT  
		Size: 246.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f4251d8ca32316fe0bc4dd397b547a07ddef1cfe6ced6f8ee6d6cd5060869fe`  
		Last Modified: Thu, 26 Nov 2026 09:27:10 GMT  
		Size: 893.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b4bc0ee495124e6ba7dccfaacc271c66ffdfa6b5c56e9e2599ddc2975b2da7c6`  
		Last Modified: Sun, 29 Nov 2026 09:18:33 GMT  
		Size: 31.0 MB (30964948 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aee1847b55c1b50ef87177f721c81390f0a07a8d6a7e0f343c75acd8b4e8284e`  
		Last Modified: Sun, 29 Nov 2026 09:18:32 GMT  
		Size: 26.7 MB (26696596 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2e27111af7ca1f34a355c5a493dc7c0a342537df0708d685392c5baa5b701ae9`  
		Last Modified: Sun, 29 Nov 2026 09:18:21 GMT  
		Size: 313.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d272569abc7e03a39b97d13c34c16e6406da358803374445bf9e177264005d53`  
		Last Modified: Sun, 29 Nov 2026 09:18:21 GMT  
		Size: 392.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6d2bbf18a99f60365f13e3522da607aae6adde7e3c14728946e6e4a6026ee8cf`  
		Last Modified: Sun, 29 Nov 2026 09:18:23 GMT  
		Size: 18.8 KB (18803 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:51601971dd6e1918618e8af9297c227b504e5b2b9e950e35fa9cab1a3c214051`  
		Last Modified: Fri, 11 Dec 2026 03:32:23 GMT  
		Size: 42.1 MB (42124751 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a4bda9536fdd9adfa289b1b92eecb8b8d5418c79caecdebf33a8cc4a8857f8b6`  
		Last Modified: Fri, 11 Dec 2026 03:32:16 GMT  
		Size: 2.4 KB (2437 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f33ce7fa9cc6c37e7782bc318e9c4af9f43e52fd2f1b64d2d2bf59acc099aae3`  
		Last Modified: Fri, 11 Dec 2026 03:32:16 GMT  
		Size: 1.8 KB (1763 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1e6eacab57f622f17a20029cf3c0a988d69f54d67552e97eb70405b40cefae74`  
		Last Modified: Fri, 11 Dec 2026 03:32:16 GMT  
		Size: 195.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `wordpress:7-php8.2-apache` - unknown; unknown

```console
$ docker pull wordpress@sha256:701f8b92ee6074e5c33c997955c268fa6e78ab2c53d3f8983d701c29eb5264d8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.8 MB (8833554 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:16140d4a1de2e50c28ac2909e123bfdbc5b3f928a5361b3b2bd95af4f19e1fc8`

```dockerfile
```

-	Layers:
	-	`sha256:14fc799c4f0f69693894acba8aa03ae9259f64df9f2d24d55ac4dc2cbf1c4cc6`  
		Last Modified: Fri, 11 Dec 2026 03:32:17 GMT  
		Size: 8.8 MB (8767699 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0fd8ae2a26db9350f478cb437564dd60920876929d1833690eb05b42146d23ea`  
		Last Modified: Fri, 11 Dec 2026 03:32:15 GMT  
		Size: 65.9 KB (65855 bytes)  
		MIME: application/vnd.in-toto+json

### `wordpress:7-php8.2-apache` - linux; s390x

```console
$ docker pull wordpress@sha256:9db430fb4b2ae05480e143aa769b93fdccc5f558bd1cc3ba120aae87cac2b71b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **252.1 MB (252106514 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ce91b444f1ec3512be029f21d01638328d44b2ef26712039bb27504a970f4f0e`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["apache2-foreground"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:19:46 GMT
RUN set -eux; 	{ 		echo 'Package: php*'; 		echo 'Pin: release *'; 		echo 'Pin-Priority: -1'; 	} > /etc/apt/preferences.d/no-debian-php # buildkit
# Sat, 19 Dec 2026 02:20:02 GMT
ENV PHPIZE_DEPS=autoconf 		dpkg-dev 		file 		g++ 		gcc 		libc-dev 		make 		pkgconf 		re2c
# Sat, 19 Dec 2026 02:20:02 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		$PHPIZE_DEPS 		ca-certificates 		curl 		xz-utils 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 02:20:02 GMT
ENV PHP_INI_DIR=/usr/local/etc/php
# Sat, 19 Dec 2026 02:20:02 GMT
RUN set -eux; 	mkdir -p "$PHP_INI_DIR/conf.d"; 	[ ! -d /var/www/html ]; 	mkdir -p /var/www/html; 	chown www-data:www-data /var/www/html; 	chmod 1777 /var/www/html # buildkit
# Sat, 19 Dec 2026 02:20:02 GMT
ENV APACHE_CONFDIR=/etc/apache2
# Sat, 19 Dec 2026 02:20:02 GMT
ENV APACHE_ENVVARS=/etc/apache2/envvars
# Sat, 19 Dec 2026 02:20:09 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends apache2; 	apt-get dist-clean; 		sed -ri 's/^export ([^=]+)=(.*)$/: ${\1:=\2}\nexport \1/' "$APACHE_ENVVARS"; 		. "$APACHE_ENVVARS"; 	for dir in 		"$APACHE_LOCK_DIR" 		"$APACHE_RUN_DIR" 		"$APACHE_LOG_DIR" 		"$APACHE_RUN_DIR/socks" 	; do 		rm -rvf "$dir"; 		mkdir -p "$dir"; 		chown "$APACHE_RUN_USER:$APACHE_RUN_GROUP" "$dir"; 		chmod 1777 "$dir"; 	done; 		rm -rvf /var/www/html/*; 		ln -sfT /dev/stderr "$APACHE_LOG_DIR/error.log"; 	ln -sfT /dev/stdout "$APACHE_LOG_DIR/access.log"; 	ln -sfT /dev/stdout "$APACHE_LOG_DIR/other_vhosts_access.log"; 	chown -R --no-dereference "$APACHE_RUN_USER:$APACHE_RUN_GROUP" "$APACHE_LOG_DIR" # buildkit
# Sat, 19 Dec 2026 02:20:09 GMT
RUN a2dismod mpm_event && a2enmod mpm_prefork # buildkit
# Sat, 19 Dec 2026 02:20:10 GMT
RUN { 		echo '<FilesMatch \.php$>'; 		echo '\tSetHandler application/x-httpd-php'; 		echo '</FilesMatch>'; 		echo; 		echo 'DirectoryIndex disabled'; 		echo 'DirectoryIndex index.php index.html'; 		echo; 		echo '<Directory /var/www/>'; 		echo '\tOptions -Indexes'; 		echo '\tAllowOverride All'; 		echo '</Directory>'; 	} | tee "$APACHE_CONFDIR/conf-available/docker-php.conf" 	&& a2enconf docker-php # buildkit
# Sat, 19 Dec 2026 02:20:10 GMT
ENV PHP_CFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Sat, 19 Dec 2026 02:20:10 GMT
ENV PHP_CPPFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Sat, 19 Dec 2026 02:20:10 GMT
ENV PHP_LDFLAGS=-Wl,-O1 -pie
# Sat, 19 Dec 2026 02:20:10 GMT
ENV GPG_KEYS=39B641343D8C104B2B146DC3F9C39DC0B9698544 E60913E4DF209907D8E30D96659A97C9CF2A795A 1198C0117593497A5EC5C199286AF1F9897469DC
# Sat, 19 Dec 2026 02:20:10 GMT
ENV PHP_VERSION=8.2.37
# Sat, 19 Dec 2026 02:20:10 GMT
ENV PHP_URL=https://www.php.net/distributions/php-8.2.37.tar.xz PHP_ASC_URL=https://www.php.net/distributions/php-8.2.37.tar.xz.asc
# Sat, 19 Dec 2026 02:20:10 GMT
ENV PHP_SHA256=aa378de49f461ec66f17e9f6ed6df755452744680fad67275df60e70b40c4263
# Sat, 19 Dec 2026 02:52:38 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends gnupg; 	apt-get dist-clean; 		mkdir -p /usr/src; 	cd /usr/src; 		curl -fsSL -o php.tar.xz "$PHP_URL"; 		if [ -n "$PHP_SHA256" ]; then 		echo "$PHP_SHA256 *php.tar.xz" | sha256sum -c -; 	fi; 		curl -fsSL -o php.tar.xz.asc "$PHP_ASC_URL"; 	export GNUPGHOME="$(mktemp -d)"; 	for key in $GPG_KEYS; do 		gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	done; 	gpg --batch --verify php.tar.xz.asc php.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false # buildkit
# Sat, 19 Dec 2026 02:52:39 GMT
COPY docker-php-source /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:55:57 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		apache2-dev 		libargon2-dev 		libcurl4-openssl-dev 		libonig-dev 		libreadline-dev 		libsodium-dev 		libsqlite3-dev 		libssl-dev 		libxml2-dev 		zlib1g-dev 	; 		export 		CFLAGS="$PHP_CFLAGS" 		CPPFLAGS="$PHP_CPPFLAGS" 		LDFLAGS="$PHP_LDFLAGS" 		PHP_BUILD_PROVIDER='https://github.com/docker-library/php' 		PHP_UNAME='Linux - Docker' 	; 	docker-php-source extract; 	cd /usr/src/php; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	debMultiarch="$(dpkg-architecture --query DEB_BUILD_MULTIARCH)"; 	if [ ! -d /usr/include/curl ]; then 		ln -sT "/usr/include/$debMultiarch/curl" /usr/local/include/curl; 	fi; 	case "$gnuArch" in 		'i686-linux-'*) 			export 				CFLAGS="$CFLAGS -msse2 -mfpmath=sse" 				CPPFLAGS="$CPPFLAGS -msse2 -mfpmath=sse" 			; 			;; 	esac; 	test "$PHP_INI_DIR" != "${PHP_INI_DIR%/php}"; 	./configure 		--build="$gnuArch" 		--sysconfdir="${PHP_INI_DIR%/php}" 		--with-config-file-path="$PHP_INI_DIR" 		--with-config-file-scan-dir="$PHP_INI_DIR/conf.d" 				--enable-option-checking=fatal 				--with-mhash 				--with-pic 				--enable-mbstring 		--enable-mysqlnd 		--with-password-argon2 		--with-sodium=shared 		--with-pdo-sqlite=/usr 		--with-sqlite3=/usr 				--with-curl 		--with-iconv 		--with-openssl 		--with-readline 		--with-zlib 				--disable-phpdbg 				--with-pear 				$(test "$gnuArch" = 'riscv64-linux-gnu' && echo '--without-pcre-jit') 		--with-libdir="lib/$debMultiarch" 				--disable-cgi 				--with-apxs2 	; 	make -j "$(nproc)"; 	find -type f -name '*.a' -delete; 	make install; 	find 		/usr/local 		-type f 		-perm '/0111' 		-exec sh -euxc ' 			strip --strip-all "$@" || : 		' -- '{}' + 	; 	make clean; 		cp -v php.ini-* "$PHP_INI_DIR/"; 		cd /; 	docker-php-source delete; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -rt dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		pecl update-channels; 	rm -rf /tmp/pear ~/.pearrc; 		php --version # buildkit
# Sat, 19 Dec 2026 02:55:57 GMT
COPY docker-php-ext-* docker-php-entrypoint /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:55:58 GMT
RUN docker-php-ext-enable opcache # buildkit
# Sat, 19 Dec 2026 02:55:58 GMT
RUN docker-php-ext-enable sodium # buildkit
# Sat, 19 Dec 2026 02:55:58 GMT
ENTRYPOINT ["docker-php-entrypoint"]
# Sat, 19 Dec 2026 02:55:58 GMT
STOPSIGNAL SIGWINCH
# Sat, 19 Dec 2026 02:55:59 GMT
COPY apache2-foreground /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:55:59 GMT
WORKDIR /var/www/html
# Sat, 19 Dec 2026 02:55:59 GMT
EXPOSE map[80/tcp:{}]
# Sat, 19 Dec 2026 02:55:59 GMT
CMD ["apache2-foreground"]
# Sat, 19 Dec 2026 04:15:43 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ghostscript 		libheif-plugin-aomenc 		libheif-plugin-x265 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 04:17:39 GMT
RUN set -ex; 		savedAptMark="$(apt-mark showmanual)"; 		apt-get update; 	apt-get install -y --no-install-recommends 		libavif-dev 		libfreetype6-dev 		libicu-dev 		libjpeg-dev 		libmagickwand-dev 		libpng-dev 		libwebp-dev 		libzip-dev 	; 		docker-php-ext-configure gd 		--with-avif 		--with-freetype 		--with-jpeg 		--with-webp 	; 	docker-php-ext-install -j "$(nproc)" 		bcmath 		exif 		gd 		intl 		mysqli 		zip 	; 	pecl install imagick-3.8.1; 	docker-php-ext-enable imagick; 	rm -r /tmp/pear; 		out="$(php -r 'exit(0);')"; 	[ -z "$out" ]; 	err="$(php -r 'exit(0);' 3>&1 1>&2 2>&3)"; 	[ -z "$err" ]; 		extDir="$(php -r 'echo ini_get("extension_dir");')"; 	[ -d "$extDir" ]; 	apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	ldd "$extDir"/*.so 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -rt apt-mark manual; 		apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		! { ldd "$extDir"/*.so | grep 'not found'; }; 	err="$(php --version 3>&1 1>&2 2>&3)"; 	[ -z "$err" ] # buildkit
# Sat, 19 Dec 2026 04:17:40 GMT
RUN set -eux; 	{ 		echo 'opcache.memory_consumption=128'; 		echo 'opcache.interned_strings_buffer=8'; 		echo 'opcache.max_accelerated_files=4000'; 		echo 'opcache.revalidate_freq=2'; 	} > "$PHP_INI_DIR/conf.d/opcache-recommended.ini" # buildkit
# Sat, 19 Dec 2026 04:17:40 GMT
RUN set -eux; 	{ 		echo 'error_reporting = E_ERROR | E_WARNING | E_PARSE | E_CORE_ERROR | E_CORE_WARNING | E_COMPILE_ERROR | E_COMPILE_WARNING | E_RECOVERABLE_ERROR'; 		echo 'display_errors = Off'; 		echo 'display_startup_errors = Off'; 		echo 'log_errors = On'; 		echo 'error_log = /dev/stderr'; 		echo 'log_errors_max_len = 1024'; 		echo 'ignore_repeated_errors = On'; 		echo 'ignore_repeated_source = Off'; 		echo 'html_errors = Off'; 	} > "$PHP_INI_DIR/conf.d/error-logging.ini" # buildkit
# Sat, 19 Dec 2026 04:17:40 GMT
RUN set -eux; 	a2enmod rewrite expires; 		a2enmod remoteip; 	{ 		echo 'RemoteIPHeader X-Forwarded-For'; 		echo 'RemoteIPInternalProxy 10.0.0.0/8'; 		echo 'RemoteIPInternalProxy 172.16.0.0/12'; 		echo 'RemoteIPInternalProxy 192.168.0.0/16'; 		echo 'RemoteIPInternalProxy 169.254.0.0/16'; 		echo 'RemoteIPInternalProxy 127.0.0.0/8'; 	} > /etc/apache2/conf-available/remoteip.conf; 	a2enconf remoteip; 	find /etc/apache2 -type f -name '*.conf' -exec sed -ri 's/([[:space:]]*LogFormat[[:space:]]+"[^"]*)%h([^"]*")/\1%a\2/g' '{}' + # buildkit
# Sat, 19 Dec 2026 04:17:42 GMT
RUN set -eux; 	version='7.2'; 	sha1='c637150bf7f49be7027514ba96cc3ff5389caf40'; 		curl -o wordpress.tar.gz -fL "https://wordpress.org/wordpress-$version.tar.gz"; 	echo "$sha1 *wordpress.tar.gz" | sha1sum -c -; 		tar -xzf wordpress.tar.gz -C /usr/src/; 	rm wordpress.tar.gz; 		[ ! -e /usr/src/wordpress/.htaccess ]; 	{ 		echo '# BEGIN WordPress'; 		echo ''; 		echo 'RewriteEngine On'; 		echo 'RewriteRule .* - [E=HTTP_AUTHORIZATION:%{HTTP:Authorization}]'; 		echo 'RewriteBase /'; 		echo 'RewriteRule ^index\.php$ - [L]'; 		echo 'RewriteCond %{REQUEST_FILENAME} !-f'; 		echo 'RewriteCond %{REQUEST_FILENAME} !-d'; 		echo 'RewriteRule . /index.php [L]'; 		echo ''; 		echo '# END WordPress'; 	} > /usr/src/wordpress/.htaccess; 		chown -R www-data:www-data /usr/src/wordpress; 	mkdir wp-content; 	for dir in /usr/src/wordpress/wp-content/*/ cache; do 		dir="$(basename "${dir%/}")"; 		mkdir "wp-content/$dir"; 	done; 	chown -R www-data:www-data wp-content; 	chmod -R 1777 wp-content # buildkit
# Sat, 19 Dec 2026 04:17:43 GMT
VOLUME [/var/www/html]
# Sat, 19 Dec 2026 04:17:43 GMT
COPY --chown=www-data:www-data wp-config-docker.php /usr/src/wordpress/ # buildkit
# Sat, 19 Dec 2026 04:17:43 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 04:17:43 GMT
RUN ln -svfT docker-entrypoint.sh /usr/local/bin/docker-ensure-installed.sh # buildkit
# Sat, 19 Dec 2026 04:17:43 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 04:17:43 GMT
CMD ["apache2-foreground"]
```

-	Layers:
	-	`sha256:f125d8b13baf3a55a16153639c3289f9c3c054b56d62c9ffad887c39f55b6ce5`  
		Last Modified: Sat, 19 Dec 2026 01:16:26 GMT  
		Size: 30.0 MB (29994235 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f456ec187c3a752954882a05197f9b2a3c09a6a737080babcdde1c499a495a14`  
		Last Modified: Sat, 19 Dec 2026 02:23:04 GMT  
		Size: 226.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:679a98631d161e67cf3df130b28df8ee24cf8ce2937b778758fda5f8e9d280d5`  
		Last Modified: Sat, 19 Dec 2026 02:24:55 GMT  
		Size: 92.5 MB (92530673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e158f9dc215c6d117f6f4de313571cd65e6080fd39138ef6688ebc26f3f38e64`  
		Last Modified: Sat, 19 Dec 2026 02:23:04 GMT  
		Size: 224.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:35769d814565a76894d08124b376335a41b1552f48cb94a1baec8800123d0de4`  
		Last Modified: Sat, 19 Dec 2026 02:24:54 GMT  
		Size: 4.4 MB (4359845 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9568d688461eefaab94822f6a3a66791cf2969477916cd01843115253ba8428a`  
		Last Modified: Sat, 19 Dec 2026 02:24:54 GMT  
		Size: 429.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e32fe131160f7d0b29327a618d93d046ea6ffa44d63b848ecbb6f1c2f72f0bf3`  
		Last Modified: Sat, 19 Dec 2026 02:24:54 GMT  
		Size: 489.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2bad7bcca6b7efbf3b70aa29139e5054add6c3b4be070af127707e6d2e10c7e2`  
		Last Modified: Sat, 19 Dec 2026 02:56:22 GMT  
		Size: 12.4 MB (12427650 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:921c2af152ac29532a9995b4e92874a22a56caf2878fa6044b6fbbad73c4691d`  
		Last Modified: Sat, 19 Dec 2026 02:56:22 GMT  
		Size: 486.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6a4677bfba442c30075384e1777970cb53d862d55fc4cd16bb7340d634cb1990`  
		Last Modified: Sat, 19 Dec 2026 02:56:22 GMT  
		Size: 11.4 MB (11390062 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f814745affb3377c8f25e501af1621b8de73b3a2135a112c90f3817737bd7baa`  
		Last Modified: Sat, 19 Dec 2026 02:56:22 GMT  
		Size: 2.5 KB (2459 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:66c692408628def5a6f7f21146098df48a1ee30b7f1e03fc412b744c3575037d`  
		Last Modified: Sat, 19 Dec 2026 02:56:23 GMT  
		Size: 249.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3b62c37847d7e69fabf3cfc9e61970b6d185ce06aa219edce14350ccbe7d8edd`  
		Last Modified: Sat, 19 Dec 2026 02:56:23 GMT  
		Size: 245.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0a5f21a0d683ac3e66517dacc6aa82e46db938022731f75b4b94ea58fe8956c3`  
		Last Modified: Sat, 19 Dec 2026 02:56:23 GMT  
		Size: 890.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3685a9703180b0dc6ec537dd123ea34d21b74e38d8d9769148d1823d2c3bf9d6`  
		Last Modified: Sat, 19 Dec 2026 04:18:15 GMT  
		Size: 31.9 MB (31906526 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:01e12765789d3b967fb128ae09427cb2a75ea71c7d09c376a2f98faab7946bc6`  
		Last Modified: Sat, 19 Dec 2026 04:18:15 GMT  
		Size: 27.3 MB (27343140 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e0b4752adbbd2facb996d8e58ac64f17505f327c41c0a3900d191050d960dcb6`  
		Last Modified: Sat, 19 Dec 2026 04:18:14 GMT  
		Size: 313.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:774885bfbab5698cb7ba324549a609743b249e1577c9e92356cb852982c225b7`  
		Last Modified: Sat, 19 Dec 2026 04:18:14 GMT  
		Size: 390.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:50359a55b7040b6a8853355cb6d8094eb98e594da2c4d4901dd0999aa6de9ab2`  
		Last Modified: Sat, 19 Dec 2026 04:18:15 GMT  
		Size: 18.8 KB (18796 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:76820dcc63af827c98becf86258b1a89017b2af34ed1ad0346faac2c9cfc83cf`  
		Last Modified: Sat, 19 Dec 2026 04:18:16 GMT  
		Size: 42.1 MB (42124753 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:481aaf328c16f198559f3a913d25d52dc9df7dd0b8abeac810f145aa5b92a62f`  
		Last Modified: Sat, 19 Dec 2026 04:18:16 GMT  
		Size: 2.4 KB (2438 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:03f168c4978c8438806674f44ec61eb770db38015bced90c536b2aec95fef3bc`  
		Last Modified: Sat, 19 Dec 2026 04:18:16 GMT  
		Size: 1.8 KB (1767 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2b5d713fdef206527027f9a27b58fe4c45c59473915073eea39ff55d569b7826`  
		Last Modified: Sat, 19 Dec 2026 04:18:16 GMT  
		Size: 197.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `wordpress:7-php8.2-apache` - unknown; unknown

```console
$ docker pull wordpress@sha256:7228017e7364b64b33ee0e59c3ccfbd6d0be4b6d7c542b578150729939ff027b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.6 MB (8557800 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e31175840e4e326979f3562d4734114e25dab08fe5fb0a5fa262732314763655`

```dockerfile
```

-	Layers:
	-	`sha256:2d177825e1571c75b847e35e336c6027e52ef10737e8ba3061480942f7f72c48`  
		Last Modified: Sat, 19 Dec 2026 04:18:14 GMT  
		Size: 8.5 MB (8492056 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:20f9416913b64b90afbfc6926579946c89329976c153a46cbabd2ebf56d5e1f0`  
		Last Modified: Sat, 19 Dec 2026 04:18:14 GMT  
		Size: 65.7 KB (65744 bytes)  
		MIME: application/vnd.in-toto+json
