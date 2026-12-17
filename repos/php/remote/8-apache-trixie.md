## `php:8-apache-trixie`

```console
$ docker pull php@sha256:80f410839506c2233659b991cf9554c3c71154e0335279590f9f29b4080f6df6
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

### `php:8-apache-trixie` - linux; amd64

```console
$ docker pull php@sha256:4f428c1a26f3ff60a0d696533c3d8a0a9c490b357bb8bc3df7997f78b44b97b9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **190.7 MB (190680011 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1d8977ed56ecfc658c3b35e73b73f02d4fd0be97500bf255f20830bf2754a60a`
-	Entrypoint: `["docker-php-entrypoint"]`
-	Default Command: `["apache2-foreground"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Thu, 17 Dec 2026 14:40:29 GMT
RUN set -eux; 	{ 		echo 'Package: php*'; 		echo 'Pin: release *'; 		echo 'Pin-Priority: -1'; 	} > /etc/apt/preferences.d/no-debian-php # buildkit
# Thu, 17 Dec 2026 14:40:47 GMT
ENV PHPIZE_DEPS=autoconf 		dpkg-dev 		file 		g++ 		gcc 		libc-dev 		make 		pkgconf 		re2c
# Thu, 17 Dec 2026 14:40:47 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		$PHPIZE_DEPS 		ca-certificates 		curl 		xz-utils 	; 	apt-get dist-clean # buildkit
# Thu, 17 Dec 2026 14:40:47 GMT
ENV PHP_INI_DIR=/usr/local/etc/php
# Thu, 17 Dec 2026 14:40:47 GMT
RUN set -eux; 	mkdir -p "$PHP_INI_DIR/conf.d"; 	[ ! -d /var/www/html ]; 	mkdir -p /var/www/html; 	chown www-data:www-data /var/www/html; 	chmod 1777 /var/www/html # buildkit
# Thu, 17 Dec 2026 14:40:47 GMT
ENV APACHE_CONFDIR=/etc/apache2
# Thu, 17 Dec 2026 14:40:47 GMT
ENV APACHE_ENVVARS=/etc/apache2/envvars
# Thu, 17 Dec 2026 14:40:52 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends apache2; 	apt-get dist-clean; 		sed -ri 's/^export ([^=]+)=(.*)$/: ${\1:=\2}\nexport \1/' "$APACHE_ENVVARS"; 		. "$APACHE_ENVVARS"; 	for dir in 		"$APACHE_LOCK_DIR" 		"$APACHE_RUN_DIR" 		"$APACHE_LOG_DIR" 		"$APACHE_RUN_DIR/socks" 	; do 		rm -rvf "$dir"; 		mkdir -p "$dir"; 		chown "$APACHE_RUN_USER:$APACHE_RUN_GROUP" "$dir"; 		chmod 1777 "$dir"; 	done; 		rm -rvf /var/www/html/*; 		ln -sfT /dev/stderr "$APACHE_LOG_DIR/error.log"; 	ln -sfT /dev/stdout "$APACHE_LOG_DIR/access.log"; 	ln -sfT /dev/stdout "$APACHE_LOG_DIR/other_vhosts_access.log"; 	chown -R --no-dereference "$APACHE_RUN_USER:$APACHE_RUN_GROUP" "$APACHE_LOG_DIR" # buildkit
# Thu, 17 Dec 2026 14:40:52 GMT
RUN a2dismod mpm_event && a2enmod mpm_prefork # buildkit
# Thu, 17 Dec 2026 14:40:52 GMT
RUN { 		echo '<FilesMatch \.php$>'; 		echo '\tSetHandler application/x-httpd-php'; 		echo '</FilesMatch>'; 		echo; 		echo 'DirectoryIndex disabled'; 		echo 'DirectoryIndex index.php index.html'; 		echo; 		echo '<Directory /var/www/>'; 		echo '\tOptions -Indexes'; 		echo '\tAllowOverride All'; 		echo '</Directory>'; 	} | tee "$APACHE_CONFDIR/conf-available/docker-php.conf" 	&& a2enconf docker-php # buildkit
# Thu, 17 Dec 2026 14:40:52 GMT
ENV PHP_CFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Thu, 17 Dec 2026 14:40:52 GMT
ENV PHP_CPPFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Thu, 17 Dec 2026 14:40:52 GMT
ENV PHP_LDFLAGS=-Wl,-O1 -pie
# Thu, 17 Dec 2026 14:40:52 GMT
ENV GPG_KEYS=D95C03BC702BE9515344AE3374E44BC9067701A5 016895DE9A475111D537A6E69134FF30BC5A99B5 5CFF17B64DC1C244F5D0EAC3E43535E2EB19010E
# Thu, 17 Dec 2026 14:40:52 GMT
ENV PHP_VERSION=8.6.1
# Thu, 17 Dec 2026 14:40:52 GMT
ENV PHP_URL=https://www.php.net/distributions/php-8.6.1.tar.xz PHP_ASC_URL=https://www.php.net/distributions/php-8.6.1.tar.xz.asc
# Thu, 17 Dec 2026 14:40:52 GMT
ENV PHP_SHA256=0f10e14e6ba8727db99623ec63f71db63f7057bb64553b6da5b6332673cb95dd
# Thu, 17 Dec 2026 14:40:59 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends gnupg; 	apt-get dist-clean; 		mkdir -p /usr/src; 	cd /usr/src; 		curl -fsSL -o php.tar.xz "$PHP_URL"; 		if [ -n "$PHP_SHA256" ]; then 		echo "$PHP_SHA256 *php.tar.xz" | sha256sum -c -; 	fi; 		curl -fsSL -o php.tar.xz.asc "$PHP_ASC_URL"; 	export GNUPGHOME="$(mktemp -d)"; 	for key in $GPG_KEYS; do 		gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	done; 	gpg --batch --verify php.tar.xz.asc php.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false # buildkit
# Thu, 17 Dec 2026 14:40:59 GMT
COPY docker-php-source /usr/local/bin/ # buildkit
# Thu, 17 Dec 2026 14:43:18 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		apache2-dev 		libargon2-dev 		libcurl4-openssl-dev 		libreadline-dev 		libsodium-dev 		libsqlite3-dev 		libssl-dev 		libxml2-dev 		zlib1g-dev 	; 		export 		CFLAGS="$PHP_CFLAGS" 		CPPFLAGS="$PHP_CPPFLAGS" 		LDFLAGS="$PHP_LDFLAGS" 		PHP_BUILD_PROVIDER='https://github.com/docker-library/php' 		PHP_UNAME='Linux - Docker' 	; 	docker-php-source extract; 	cd /usr/src/php; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	debMultiarch="$(dpkg-architecture --query DEB_BUILD_MULTIARCH)"; 	if [ ! -d /usr/include/curl ]; then 		ln -sT "/usr/include/$debMultiarch/curl" /usr/local/include/curl; 	fi; 	case "$gnuArch" in 		'i686-linux-'*) 			export 				CFLAGS="$CFLAGS -msse2 -mfpmath=sse" 				CPPFLAGS="$CPPFLAGS -msse2 -mfpmath=sse" 			; 			;; 	esac; 	test "$PHP_INI_DIR" != "${PHP_INI_DIR%/php}"; 	./configure 		--build="$gnuArch" 		--sysconfdir="${PHP_INI_DIR%/php}" 		--with-config-file-path="$PHP_INI_DIR" 		--with-config-file-scan-dir="$PHP_INI_DIR/conf.d" 				--enable-option-checking=fatal 				--with-mhash 				--enable-pic 				--enable-mysqlnd 		--with-password-argon2 		--with-sodium=shared 		--with-pdo-sqlite=/usr 		--with-sqlite3=/usr 				--with-curl 		--with-iconv 		--with-openssl 		--with-readline 		--with-zlib 				--disable-phpdbg 				--with-libdir="lib/$debMultiarch" 				--disable-cgi 				--with-apxs2 				--enable-zts 		--disable-zend-signals 	; 	make -j "$(nproc)"; 	find -type f -name '*.a' -delete; 	make install; 	find 		/usr/local 		-type f 		-perm '/0111' 		-exec sh -euxc ' 			strip --strip-all "$@" || : 		' -- '{}' + 	; 	make clean; 		cp -v php.ini-* "$PHP_INI_DIR/"; 		cd /; 	docker-php-source delete; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -rt dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		php --version # buildkit
# Thu, 17 Dec 2026 14:43:19 GMT
COPY docker-php-ext-* docker-php-entrypoint /usr/local/bin/ # buildkit
# Thu, 17 Dec 2026 14:43:19 GMT
RUN docker-php-ext-enable sodium # buildkit
# Thu, 17 Dec 2026 14:43:19 GMT
ENTRYPOINT ["docker-php-entrypoint"]
# Thu, 17 Dec 2026 14:43:19 GMT
STOPSIGNAL SIGWINCH
# Thu, 17 Dec 2026 14:43:19 GMT
COPY apache2-foreground /usr/local/bin/ # buildkit
# Thu, 17 Dec 2026 14:43:19 GMT
WORKDIR /var/www/html
# Thu, 17 Dec 2026 14:43:19 GMT
EXPOSE map[80/tcp:{}]
# Thu, 17 Dec 2026 14:43:19 GMT
CMD ["apache2-foreground"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:88d66d55cde519a97e9810d975d82bc4f8158e217d8979fb6875b0bb3cb09b2e`  
		Last Modified: Thu, 17 Dec 2026 14:43:41 GMT  
		Size: 226.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4cfaa1087e00bbfcf93354be568a702c2be9cf5f48bad6173e6b471f2d438080`  
		Last Modified: Thu, 17 Dec 2026 14:43:44 GMT  
		Size: 126.7 MB (126737656 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5e573043c1af740cf30752f10cadab54dbbc979e03e87a8b9d2038837459ccac`  
		Last Modified: Thu, 17 Dec 2026 14:43:41 GMT  
		Size: 225.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0f84bb32b51fd19f3c13f4c978a19d0d1ae6ec17ecd884a87aa02c1f5a96902e`  
		Last Modified: Thu, 17 Dec 2026 14:43:41 GMT  
		Size: 4.3 MB (4262917 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0cc3857b92b4fd58b6ef6f00dcee03e752d669c90915f6b5806d3e6ad2c7e4d6`  
		Last Modified: Thu, 17 Dec 2026 14:43:42 GMT  
		Size: 430.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:026a33d75ea168a2bcf1147bce6d628f84bb83612dcef1816c201139268c362f`  
		Last Modified: Thu, 17 Dec 2026 14:43:43 GMT  
		Size: 483.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7e5bc96019c6ae1bed261d3a5197a7f584f4ea9b9512e48095b6fb2a3ea2c844`  
		Last Modified: Thu, 17 Dec 2026 14:43:43 GMT  
		Size: 15.4 MB (15412359 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:79c2984578560a079e99c07b4215eefd423c503a9881df4bde3a56a0236bde8e`  
		Last Modified: Thu, 17 Dec 2026 14:43:43 GMT  
		Size: 486.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:424487a8e288c52245817869a496c99549c33d5426eab5edf56ac799a4aa2c07`  
		Last Modified: Thu, 17 Dec 2026 14:43:44 GMT  
		Size: 14.4 MB (14419415 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0c13e9de87b12012e6b9422f8e897055f253446404c6252fbaa25e425fcd7259`  
		Last Modified: Thu, 17 Dec 2026 14:43:44 GMT  
		Size: 2.5 KB (2462 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bdb975e29ee219be2b18cd0523507d1a00f2b615df22c563676cbb2480f4b3ed`  
		Last Modified: Thu, 17 Dec 2026 14:43:45 GMT  
		Size: 247.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c8139847c2f24279a0819858716a3e089e0dcadc7425e6b879cc2342aa5b313f`  
		Last Modified: Thu, 17 Dec 2026 14:43:45 GMT  
		Size: 891.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `php:8-apache-trixie` - unknown; unknown

```console
$ docker pull php@sha256:9163cddbc6f6f534d12cbb374b40f9b07b754975e77c41d0ecf3a5bf9675ddf0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.3 MB (7339242 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ad2f8a40cd73184588543b786daae16eaa27946ccf89ff715c3cd6ab8ac67127`

```dockerfile
```

-	Layers:
	-	`sha256:77538c6b6ec03420f4c9ab804b0a06c138c2afc461f8e060f083362a7fee491a`  
		Last Modified: Thu, 17 Dec 2026 14:43:41 GMT  
		Size: 7.3 MB (7278983 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ab6cce33e5e88442ac5a644daea39fd6586c6a9c082230c318efa265965b7120`  
		Last Modified: Thu, 17 Dec 2026 14:43:41 GMT  
		Size: 60.3 KB (60259 bytes)  
		MIME: application/vnd.in-toto+json

### `php:8-apache-trixie` - linux; arm variant v5

```console
$ docker pull php@sha256:e8f3bb67b0037a584db34870c36c14bfb3b37f79c294346dcaffa2ebe8b1fe78
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **162.7 MB (162725627 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ad87bac7bdb977506a951d58c385da327fb066406c830232043e5120d7bc138d`
-	Entrypoint: `["docker-php-entrypoint"]`
-	Default Command: `["apache2-foreground"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armel' out/ 'trixie' '@1795392000'
# Thu, 17 Dec 2026 14:40:17 GMT
RUN set -eux; 	{ 		echo 'Package: php*'; 		echo 'Pin: release *'; 		echo 'Pin-Priority: -1'; 	} > /etc/apt/preferences.d/no-debian-php # buildkit
# Thu, 17 Dec 2026 14:40:46 GMT
ENV PHPIZE_DEPS=autoconf 		dpkg-dev 		file 		g++ 		gcc 		libc-dev 		make 		pkgconf 		re2c
# Thu, 17 Dec 2026 14:40:46 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		$PHPIZE_DEPS 		ca-certificates 		curl 		xz-utils 	; 	apt-get dist-clean # buildkit
# Thu, 17 Dec 2026 14:40:46 GMT
ENV PHP_INI_DIR=/usr/local/etc/php
# Thu, 17 Dec 2026 14:40:46 GMT
RUN set -eux; 	mkdir -p "$PHP_INI_DIR/conf.d"; 	[ ! -d /var/www/html ]; 	mkdir -p /var/www/html; 	chown www-data:www-data /var/www/html; 	chmod 1777 /var/www/html # buildkit
# Thu, 17 Dec 2026 14:40:46 GMT
ENV APACHE_CONFDIR=/etc/apache2
# Thu, 17 Dec 2026 14:40:46 GMT
ENV APACHE_ENVVARS=/etc/apache2/envvars
# Thu, 17 Dec 2026 14:40:57 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends apache2; 	apt-get dist-clean; 		sed -ri 's/^export ([^=]+)=(.*)$/: ${\1:=\2}\nexport \1/' "$APACHE_ENVVARS"; 		. "$APACHE_ENVVARS"; 	for dir in 		"$APACHE_LOCK_DIR" 		"$APACHE_RUN_DIR" 		"$APACHE_LOG_DIR" 		"$APACHE_RUN_DIR/socks" 	; do 		rm -rvf "$dir"; 		mkdir -p "$dir"; 		chown "$APACHE_RUN_USER:$APACHE_RUN_GROUP" "$dir"; 		chmod 1777 "$dir"; 	done; 		rm -rvf /var/www/html/*; 		ln -sfT /dev/stderr "$APACHE_LOG_DIR/error.log"; 	ln -sfT /dev/stdout "$APACHE_LOG_DIR/access.log"; 	ln -sfT /dev/stdout "$APACHE_LOG_DIR/other_vhosts_access.log"; 	chown -R --no-dereference "$APACHE_RUN_USER:$APACHE_RUN_GROUP" "$APACHE_LOG_DIR" # buildkit
# Thu, 17 Dec 2026 14:40:58 GMT
RUN a2dismod mpm_event && a2enmod mpm_prefork # buildkit
# Thu, 17 Dec 2026 14:40:58 GMT
RUN { 		echo '<FilesMatch \.php$>'; 		echo '\tSetHandler application/x-httpd-php'; 		echo '</FilesMatch>'; 		echo; 		echo 'DirectoryIndex disabled'; 		echo 'DirectoryIndex index.php index.html'; 		echo; 		echo '<Directory /var/www/>'; 		echo '\tOptions -Indexes'; 		echo '\tAllowOverride All'; 		echo '</Directory>'; 	} | tee "$APACHE_CONFDIR/conf-available/docker-php.conf" 	&& a2enconf docker-php # buildkit
# Thu, 17 Dec 2026 14:40:58 GMT
ENV PHP_CFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Thu, 17 Dec 2026 14:40:58 GMT
ENV PHP_CPPFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Thu, 17 Dec 2026 14:40:58 GMT
ENV PHP_LDFLAGS=-Wl,-O1 -pie
# Thu, 17 Dec 2026 14:40:58 GMT
ENV GPG_KEYS=D95C03BC702BE9515344AE3374E44BC9067701A5 016895DE9A475111D537A6E69134FF30BC5A99B5 5CFF17B64DC1C244F5D0EAC3E43535E2EB19010E
# Thu, 17 Dec 2026 14:40:58 GMT
ENV PHP_VERSION=8.6.1
# Thu, 17 Dec 2026 14:40:58 GMT
ENV PHP_URL=https://www.php.net/distributions/php-8.6.1.tar.xz PHP_ASC_URL=https://www.php.net/distributions/php-8.6.1.tar.xz.asc
# Thu, 17 Dec 2026 14:40:58 GMT
ENV PHP_SHA256=0f10e14e6ba8727db99623ec63f71db63f7057bb64553b6da5b6332673cb95dd
# Thu, 17 Dec 2026 14:41:10 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends gnupg; 	apt-get dist-clean; 		mkdir -p /usr/src; 	cd /usr/src; 		curl -fsSL -o php.tar.xz "$PHP_URL"; 		if [ -n "$PHP_SHA256" ]; then 		echo "$PHP_SHA256 *php.tar.xz" | sha256sum -c -; 	fi; 		curl -fsSL -o php.tar.xz.asc "$PHP_ASC_URL"; 	export GNUPGHOME="$(mktemp -d)"; 	for key in $GPG_KEYS; do 		gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	done; 	gpg --batch --verify php.tar.xz.asc php.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false # buildkit
# Thu, 17 Dec 2026 14:41:10 GMT
COPY docker-php-source /usr/local/bin/ # buildkit
# Thu, 17 Dec 2026 14:44:17 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		apache2-dev 		libargon2-dev 		libcurl4-openssl-dev 		libreadline-dev 		libsodium-dev 		libsqlite3-dev 		libssl-dev 		libxml2-dev 		zlib1g-dev 	; 		export 		CFLAGS="$PHP_CFLAGS" 		CPPFLAGS="$PHP_CPPFLAGS" 		LDFLAGS="$PHP_LDFLAGS" 		PHP_BUILD_PROVIDER='https://github.com/docker-library/php' 		PHP_UNAME='Linux - Docker' 	; 	docker-php-source extract; 	cd /usr/src/php; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	debMultiarch="$(dpkg-architecture --query DEB_BUILD_MULTIARCH)"; 	if [ ! -d /usr/include/curl ]; then 		ln -sT "/usr/include/$debMultiarch/curl" /usr/local/include/curl; 	fi; 	case "$gnuArch" in 		'i686-linux-'*) 			export 				CFLAGS="$CFLAGS -msse2 -mfpmath=sse" 				CPPFLAGS="$CPPFLAGS -msse2 -mfpmath=sse" 			; 			;; 	esac; 	test "$PHP_INI_DIR" != "${PHP_INI_DIR%/php}"; 	./configure 		--build="$gnuArch" 		--sysconfdir="${PHP_INI_DIR%/php}" 		--with-config-file-path="$PHP_INI_DIR" 		--with-config-file-scan-dir="$PHP_INI_DIR/conf.d" 				--enable-option-checking=fatal 				--with-mhash 				--enable-pic 				--enable-mysqlnd 		--with-password-argon2 		--with-sodium=shared 		--with-pdo-sqlite=/usr 		--with-sqlite3=/usr 				--with-curl 		--with-iconv 		--with-openssl 		--with-readline 		--with-zlib 				--disable-phpdbg 				--with-libdir="lib/$debMultiarch" 				--disable-cgi 				--with-apxs2 				--enable-zts 		--disable-zend-signals 	; 	make -j "$(nproc)"; 	find -type f -name '*.a' -delete; 	make install; 	find 		/usr/local 		-type f 		-perm '/0111' 		-exec sh -euxc ' 			strip --strip-all "$@" || : 		' -- '{}' + 	; 	make clean; 		cp -v php.ini-* "$PHP_INI_DIR/"; 		cd /; 	docker-php-source delete; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -rt dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		php --version # buildkit
# Thu, 17 Dec 2026 14:44:17 GMT
COPY docker-php-ext-* docker-php-entrypoint /usr/local/bin/ # buildkit
# Thu, 17 Dec 2026 14:44:17 GMT
RUN docker-php-ext-enable sodium # buildkit
# Thu, 17 Dec 2026 14:44:17 GMT
ENTRYPOINT ["docker-php-entrypoint"]
# Thu, 17 Dec 2026 14:44:17 GMT
STOPSIGNAL SIGWINCH
# Thu, 17 Dec 2026 14:44:17 GMT
COPY apache2-foreground /usr/local/bin/ # buildkit
# Thu, 17 Dec 2026 14:44:17 GMT
WORKDIR /var/www/html
# Thu, 17 Dec 2026 14:44:17 GMT
EXPOSE map[80/tcp:{}]
# Thu, 17 Dec 2026 14:44:17 GMT
CMD ["apache2-foreground"]
```

-	Layers:
	-	`sha256:f6fba286691ca1912507e9abe69b4f333f067bb9769520ed16554fd664c33962`  
		Last Modified: Tue, 24 Nov 2026 03:40:21 GMT  
		Size: 28.0 MB (28008785 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:abb35143c64f19ad1a3b014f9920dae3988a378ccf566c16ae0c7ca1202b5b99`  
		Last Modified: Thu, 17 Dec 2026 14:44:24 GMT  
		Size: 226.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:317a5b8beb846933391119b7b491a20e3c3cc8f5172aa8f2e862c94c9cc8a1ac`  
		Last Modified: Thu, 17 Dec 2026 14:44:42 GMT  
		Size: 103.0 MB (102950552 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8edb893f95c300c34ce3026ff8560c4d07e2cc0fe2f173d434158567036436b2`  
		Last Modified: Thu, 17 Dec 2026 14:44:24 GMT  
		Size: 222.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d914b59ed20191dd5cecfe6d2b4645ed280b58979782fe8e7e455f7f3d405306`  
		Last Modified: Thu, 17 Dec 2026 14:44:40 GMT  
		Size: 4.1 MB (4116957 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6012a6244911bce2f06e77a442e8f046f88280f31abe2537710c53613ebbaffd`  
		Last Modified: Thu, 17 Dec 2026 14:44:39 GMT  
		Size: 431.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:321ebb49fd638583be998615890e206a76e25ca3beab24521b0ae3580704f0a5`  
		Last Modified: Thu, 17 Dec 2026 14:44:39 GMT  
		Size: 486.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9fdc0eed542448bc9b63315c004860d2f90d16dff04ca7226a6edfd79319911a`  
		Last Modified: Thu, 17 Dec 2026 14:44:41 GMT  
		Size: 15.4 MB (15409892 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d553665e36829639d5e5c2680f9657ce41b4dc5ffa22952dfc6b934eb1fcd607`  
		Last Modified: Thu, 17 Dec 2026 14:44:41 GMT  
		Size: 487.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8fdb5c77c13c72e73e8d5df0d2346675c9448c18dc63856d27d07d148575cad5`  
		Last Modified: Thu, 17 Dec 2026 14:44:42 GMT  
		Size: 12.2 MB (12233960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4dfd7dc1eeb76061fcd2c01196fcc82964f7145f6151b347a95ef2446b86923a`  
		Last Modified: Thu, 17 Dec 2026 14:44:42 GMT  
		Size: 2.5 KB (2461 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6852fbd00096f6fbde5d500d57fd10bdb0078b1fa44f85801130729954403d1f`  
		Last Modified: Thu, 17 Dec 2026 14:44:43 GMT  
		Size: 246.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:828b7ccc77f562d7559169fb1ceba7b665a9afed76293fc42dcf689103efa834`  
		Last Modified: Thu, 17 Dec 2026 14:44:43 GMT  
		Size: 890.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `php:8-apache-trixie` - unknown; unknown

```console
$ docker pull php@sha256:557bb0565aa899c9f777c3e9757a1ae170c63778c59c34604ffab417ac6ace6b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.1 MB (7129720 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a3617c88efe8365ed468d258d74f9391c3668b290028ba771a1fefa490e400bd`

```dockerfile
```

-	Layers:
	-	`sha256:ed4496e75442374ec4f6ce6c7bb82150a2d264deedf993197499807aa77a904f`  
		Last Modified: Thu, 17 Dec 2026 14:44:40 GMT  
		Size: 7.1 MB (7069246 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:dc54dc8831d87dfafddea2c18a5425cba411e8d7adc1e3a426e6227e64be5579`  
		Last Modified: Thu, 17 Dec 2026 14:44:39 GMT  
		Size: 60.5 KB (60474 bytes)  
		MIME: application/vnd.in-toto+json

### `php:8-apache-trixie` - linux; arm variant v7

```console
$ docker pull php@sha256:2f46bc7c4dbd75fc77eba1f981d14be660e83c3060f173d1aaa1ed3193651218
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **150.8 MB (150824665 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:aa31e7de9e75d04e561c227eaf56c7eeeb367eab715bbd8a48d4a796fd55bea6`
-	Entrypoint: `["docker-php-entrypoint"]`
-	Default Command: `["apache2-foreground"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1795392000'
# Thu, 17 Dec 2026 14:40:39 GMT
RUN set -eux; 	{ 		echo 'Package: php*'; 		echo 'Pin: release *'; 		echo 'Pin-Priority: -1'; 	} > /etc/apt/preferences.d/no-debian-php # buildkit
# Thu, 17 Dec 2026 14:40:59 GMT
ENV PHPIZE_DEPS=autoconf 		dpkg-dev 		file 		g++ 		gcc 		libc-dev 		make 		pkgconf 		re2c
# Thu, 17 Dec 2026 14:40:59 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		$PHPIZE_DEPS 		ca-certificates 		curl 		xz-utils 	; 	apt-get dist-clean # buildkit
# Thu, 17 Dec 2026 14:40:59 GMT
ENV PHP_INI_DIR=/usr/local/etc/php
# Thu, 17 Dec 2026 14:40:59 GMT
RUN set -eux; 	mkdir -p "$PHP_INI_DIR/conf.d"; 	[ ! -d /var/www/html ]; 	mkdir -p /var/www/html; 	chown www-data:www-data /var/www/html; 	chmod 1777 /var/www/html # buildkit
# Thu, 17 Dec 2026 14:40:59 GMT
ENV APACHE_CONFDIR=/etc/apache2
# Thu, 17 Dec 2026 14:40:59 GMT
ENV APACHE_ENVVARS=/etc/apache2/envvars
# Thu, 17 Dec 2026 14:41:07 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends apache2; 	apt-get dist-clean; 		sed -ri 's/^export ([^=]+)=(.*)$/: ${\1:=\2}\nexport \1/' "$APACHE_ENVVARS"; 		. "$APACHE_ENVVARS"; 	for dir in 		"$APACHE_LOCK_DIR" 		"$APACHE_RUN_DIR" 		"$APACHE_LOG_DIR" 		"$APACHE_RUN_DIR/socks" 	; do 		rm -rvf "$dir"; 		mkdir -p "$dir"; 		chown "$APACHE_RUN_USER:$APACHE_RUN_GROUP" "$dir"; 		chmod 1777 "$dir"; 	done; 		rm -rvf /var/www/html/*; 		ln -sfT /dev/stderr "$APACHE_LOG_DIR/error.log"; 	ln -sfT /dev/stdout "$APACHE_LOG_DIR/access.log"; 	ln -sfT /dev/stdout "$APACHE_LOG_DIR/other_vhosts_access.log"; 	chown -R --no-dereference "$APACHE_RUN_USER:$APACHE_RUN_GROUP" "$APACHE_LOG_DIR" # buildkit
# Thu, 17 Dec 2026 14:41:07 GMT
RUN a2dismod mpm_event && a2enmod mpm_prefork # buildkit
# Thu, 17 Dec 2026 14:41:07 GMT
RUN { 		echo '<FilesMatch \.php$>'; 		echo '\tSetHandler application/x-httpd-php'; 		echo '</FilesMatch>'; 		echo; 		echo 'DirectoryIndex disabled'; 		echo 'DirectoryIndex index.php index.html'; 		echo; 		echo '<Directory /var/www/>'; 		echo '\tOptions -Indexes'; 		echo '\tAllowOverride All'; 		echo '</Directory>'; 	} | tee "$APACHE_CONFDIR/conf-available/docker-php.conf" 	&& a2enconf docker-php # buildkit
# Thu, 17 Dec 2026 14:41:07 GMT
ENV PHP_CFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Thu, 17 Dec 2026 14:41:07 GMT
ENV PHP_CPPFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Thu, 17 Dec 2026 14:41:07 GMT
ENV PHP_LDFLAGS=-Wl,-O1 -pie
# Thu, 17 Dec 2026 14:41:07 GMT
ENV GPG_KEYS=D95C03BC702BE9515344AE3374E44BC9067701A5 016895DE9A475111D537A6E69134FF30BC5A99B5 5CFF17B64DC1C244F5D0EAC3E43535E2EB19010E
# Thu, 17 Dec 2026 14:41:07 GMT
ENV PHP_VERSION=8.6.1
# Thu, 17 Dec 2026 14:41:07 GMT
ENV PHP_URL=https://www.php.net/distributions/php-8.6.1.tar.xz PHP_ASC_URL=https://www.php.net/distributions/php-8.6.1.tar.xz.asc
# Thu, 17 Dec 2026 14:41:07 GMT
ENV PHP_SHA256=0f10e14e6ba8727db99623ec63f71db63f7057bb64553b6da5b6332673cb95dd
# Thu, 17 Dec 2026 14:41:17 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends gnupg; 	apt-get dist-clean; 		mkdir -p /usr/src; 	cd /usr/src; 		curl -fsSL -o php.tar.xz "$PHP_URL"; 		if [ -n "$PHP_SHA256" ]; then 		echo "$PHP_SHA256 *php.tar.xz" | sha256sum -c -; 	fi; 		curl -fsSL -o php.tar.xz.asc "$PHP_ASC_URL"; 	export GNUPGHOME="$(mktemp -d)"; 	for key in $GPG_KEYS; do 		gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	done; 	gpg --batch --verify php.tar.xz.asc php.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false # buildkit
# Thu, 17 Dec 2026 14:41:17 GMT
COPY docker-php-source /usr/local/bin/ # buildkit
# Thu, 17 Dec 2026 14:44:02 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		apache2-dev 		libargon2-dev 		libcurl4-openssl-dev 		libreadline-dev 		libsodium-dev 		libsqlite3-dev 		libssl-dev 		libxml2-dev 		zlib1g-dev 	; 		export 		CFLAGS="$PHP_CFLAGS" 		CPPFLAGS="$PHP_CPPFLAGS" 		LDFLAGS="$PHP_LDFLAGS" 		PHP_BUILD_PROVIDER='https://github.com/docker-library/php' 		PHP_UNAME='Linux - Docker' 	; 	docker-php-source extract; 	cd /usr/src/php; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	debMultiarch="$(dpkg-architecture --query DEB_BUILD_MULTIARCH)"; 	if [ ! -d /usr/include/curl ]; then 		ln -sT "/usr/include/$debMultiarch/curl" /usr/local/include/curl; 	fi; 	case "$gnuArch" in 		'i686-linux-'*) 			export 				CFLAGS="$CFLAGS -msse2 -mfpmath=sse" 				CPPFLAGS="$CPPFLAGS -msse2 -mfpmath=sse" 			; 			;; 	esac; 	test "$PHP_INI_DIR" != "${PHP_INI_DIR%/php}"; 	./configure 		--build="$gnuArch" 		--sysconfdir="${PHP_INI_DIR%/php}" 		--with-config-file-path="$PHP_INI_DIR" 		--with-config-file-scan-dir="$PHP_INI_DIR/conf.d" 				--enable-option-checking=fatal 				--with-mhash 				--enable-pic 				--enable-mysqlnd 		--with-password-argon2 		--with-sodium=shared 		--with-pdo-sqlite=/usr 		--with-sqlite3=/usr 				--with-curl 		--with-iconv 		--with-openssl 		--with-readline 		--with-zlib 				--disable-phpdbg 				--with-libdir="lib/$debMultiarch" 				--disable-cgi 				--with-apxs2 				--enable-zts 		--disable-zend-signals 	; 	make -j "$(nproc)"; 	find -type f -name '*.a' -delete; 	make install; 	find 		/usr/local 		-type f 		-perm '/0111' 		-exec sh -euxc ' 			strip --strip-all "$@" || : 		' -- '{}' + 	; 	make clean; 		cp -v php.ini-* "$PHP_INI_DIR/"; 		cd /; 	docker-php-source delete; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -rt dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		php --version # buildkit
# Thu, 17 Dec 2026 14:44:02 GMT
COPY docker-php-ext-* docker-php-entrypoint /usr/local/bin/ # buildkit
# Thu, 17 Dec 2026 14:44:02 GMT
RUN docker-php-ext-enable sodium # buildkit
# Thu, 17 Dec 2026 14:44:02 GMT
ENTRYPOINT ["docker-php-entrypoint"]
# Thu, 17 Dec 2026 14:44:02 GMT
STOPSIGNAL SIGWINCH
# Thu, 17 Dec 2026 14:44:02 GMT
COPY apache2-foreground /usr/local/bin/ # buildkit
# Thu, 17 Dec 2026 14:44:02 GMT
WORKDIR /var/www/html
# Thu, 17 Dec 2026 14:44:02 GMT
EXPOSE map[80/tcp:{}]
# Thu, 17 Dec 2026 14:44:02 GMT
CMD ["apache2-foreground"]
```

-	Layers:
	-	`sha256:c720f3b38fb800619bf9fa0d867869c69ddd3a3f80e5316158c99a0cbe84f60f`  
		Last Modified: Tue, 24 Nov 2026 03:40:47 GMT  
		Size: 26.3 MB (26262460 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:07dc0ac81e5d228e4f0b8abcc2807244bb8cb941475ac685b1c8912b3d48c5d1`  
		Last Modified: Thu, 17 Dec 2026 14:44:22 GMT  
		Size: 225.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:12ec2cf36cd4384a0ff9fd7a8a6abb894b019238a5d3013685c3db42a695aa02`  
		Last Modified: Thu, 17 Dec 2026 14:44:24 GMT  
		Size: 93.8 MB (93776851 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:66a5150fd410c74b853373f694c5e1f8ad8c2df97ce5e7c49900bf4a268330e3`  
		Last Modified: Thu, 17 Dec 2026 14:44:22 GMT  
		Size: 223.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:75831650a69e32dd0f3fcaf2f0dc749c1fc527d3b1ed218b6ba89a51e4e0a0e8`  
		Last Modified: Thu, 17 Dec 2026 14:44:22 GMT  
		Size: 3.8 MB (3783144 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f7cf282d75fd56a4b9d84f9878b9b30243ee70578a4250e79b489388fdbf5854`  
		Last Modified: Thu, 17 Dec 2026 14:44:23 GMT  
		Size: 431.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0a81ab2e4ceb5fdb56d88538c547d922021aee163ed0c408dd6f9d8df6fb9023`  
		Last Modified: Thu, 17 Dec 2026 14:44:23 GMT  
		Size: 483.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0843a98bcc5fa042b3be074e3b0a1447dc88c40664a3e8bde9554c5afd33448b`  
		Last Modified: Thu, 17 Dec 2026 14:44:24 GMT  
		Size: 15.4 MB (15410109 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:25b5d646ebdada1c4c68049645fb85b48865fca3e21fb062e5b3b5dbd60936ef`  
		Last Modified: Thu, 17 Dec 2026 14:44:24 GMT  
		Size: 487.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f1d770b014d890b85ee7371b97070a2b7220f5c32933f198e5f5ac9bf70dc1ef`  
		Last Modified: Thu, 17 Dec 2026 14:44:25 GMT  
		Size: 11.6 MB (11586618 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3b1374e7f0dbfb80c7f79870b0dafee978e38cd0d926adb7e05785889c6e568a`  
		Last Modified: Thu, 17 Dec 2026 14:44:25 GMT  
		Size: 2.5 KB (2462 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bb65ebdfeecdb838193e2e1ab95d614772feb19afa1f406d61a0884acb4b0929`  
		Last Modified: Thu, 17 Dec 2026 14:44:25 GMT  
		Size: 249.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4a1c1455af028f1267e4af2789840dcb3d99e864262bf30293d7e14a503081af`  
		Last Modified: Thu, 17 Dec 2026 14:44:26 GMT  
		Size: 891.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `php:8-apache-trixie` - unknown; unknown

```console
$ docker pull php@sha256:9a9f4364da84047bb36a83462af195b20f6cdcd665b5f22fe97bfaab083015bc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.1 MB (7133706 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d1e5e0dfbb914a9e43a62bfc5b15dff6a071014fb9313977532080051cfbe51f`

```dockerfile
```

-	Layers:
	-	`sha256:32d744a33a3b2922106ea1c4f24a870a10eadb558518cd14d2c06b0ee7c33436`  
		Last Modified: Thu, 17 Dec 2026 14:44:22 GMT  
		Size: 7.1 MB (7073244 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:29f7eaf16397ac041359587b7a724155cd1e2996092e72b9d2efcd55d0bc7e95`  
		Last Modified: Thu, 17 Dec 2026 14:44:22 GMT  
		Size: 60.5 KB (60462 bytes)  
		MIME: application/vnd.in-toto+json

### `php:8-apache-trixie` - linux; arm64 variant v8

```console
$ docker pull php@sha256:e2fd53812cbca71bef78d223d0c3f92e507b9942d1d1f5dc6e37cc77aa8c7712
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **183.2 MB (183197391 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:74ef5d9fd8efc751827e670c3c242663b3f41ee67ffe0b6a9b261734f6bc8ba5`
-	Entrypoint: `["docker-php-entrypoint"]`
-	Default Command: `["apache2-foreground"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Thu, 17 Dec 2026 14:40:31 GMT
RUN set -eux; 	{ 		echo 'Package: php*'; 		echo 'Pin: release *'; 		echo 'Pin-Priority: -1'; 	} > /etc/apt/preferences.d/no-debian-php # buildkit
# Thu, 17 Dec 2026 14:40:50 GMT
ENV PHPIZE_DEPS=autoconf 		dpkg-dev 		file 		g++ 		gcc 		libc-dev 		make 		pkgconf 		re2c
# Thu, 17 Dec 2026 14:40:50 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		$PHPIZE_DEPS 		ca-certificates 		curl 		xz-utils 	; 	apt-get dist-clean # buildkit
# Thu, 17 Dec 2026 14:40:50 GMT
ENV PHP_INI_DIR=/usr/local/etc/php
# Thu, 17 Dec 2026 14:40:50 GMT
RUN set -eux; 	mkdir -p "$PHP_INI_DIR/conf.d"; 	[ ! -d /var/www/html ]; 	mkdir -p /var/www/html; 	chown www-data:www-data /var/www/html; 	chmod 1777 /var/www/html # buildkit
# Thu, 17 Dec 2026 14:40:50 GMT
ENV APACHE_CONFDIR=/etc/apache2
# Thu, 17 Dec 2026 14:40:50 GMT
ENV APACHE_ENVVARS=/etc/apache2/envvars
# Thu, 17 Dec 2026 14:40:56 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends apache2; 	apt-get dist-clean; 		sed -ri 's/^export ([^=]+)=(.*)$/: ${\1:=\2}\nexport \1/' "$APACHE_ENVVARS"; 		. "$APACHE_ENVVARS"; 	for dir in 		"$APACHE_LOCK_DIR" 		"$APACHE_RUN_DIR" 		"$APACHE_LOG_DIR" 		"$APACHE_RUN_DIR/socks" 	; do 		rm -rvf "$dir"; 		mkdir -p "$dir"; 		chown "$APACHE_RUN_USER:$APACHE_RUN_GROUP" "$dir"; 		chmod 1777 "$dir"; 	done; 		rm -rvf /var/www/html/*; 		ln -sfT /dev/stderr "$APACHE_LOG_DIR/error.log"; 	ln -sfT /dev/stdout "$APACHE_LOG_DIR/access.log"; 	ln -sfT /dev/stdout "$APACHE_LOG_DIR/other_vhosts_access.log"; 	chown -R --no-dereference "$APACHE_RUN_USER:$APACHE_RUN_GROUP" "$APACHE_LOG_DIR" # buildkit
# Thu, 17 Dec 2026 14:40:56 GMT
RUN a2dismod mpm_event && a2enmod mpm_prefork # buildkit
# Thu, 17 Dec 2026 14:40:56 GMT
RUN { 		echo '<FilesMatch \.php$>'; 		echo '\tSetHandler application/x-httpd-php'; 		echo '</FilesMatch>'; 		echo; 		echo 'DirectoryIndex disabled'; 		echo 'DirectoryIndex index.php index.html'; 		echo; 		echo '<Directory /var/www/>'; 		echo '\tOptions -Indexes'; 		echo '\tAllowOverride All'; 		echo '</Directory>'; 	} | tee "$APACHE_CONFDIR/conf-available/docker-php.conf" 	&& a2enconf docker-php # buildkit
# Thu, 17 Dec 2026 14:40:56 GMT
ENV PHP_CFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Thu, 17 Dec 2026 14:40:56 GMT
ENV PHP_CPPFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Thu, 17 Dec 2026 14:40:56 GMT
ENV PHP_LDFLAGS=-Wl,-O1 -pie
# Thu, 17 Dec 2026 14:40:56 GMT
ENV GPG_KEYS=D95C03BC702BE9515344AE3374E44BC9067701A5 016895DE9A475111D537A6E69134FF30BC5A99B5 5CFF17B64DC1C244F5D0EAC3E43535E2EB19010E
# Thu, 17 Dec 2026 14:40:56 GMT
ENV PHP_VERSION=8.6.1
# Thu, 17 Dec 2026 14:40:56 GMT
ENV PHP_URL=https://www.php.net/distributions/php-8.6.1.tar.xz PHP_ASC_URL=https://www.php.net/distributions/php-8.6.1.tar.xz.asc
# Thu, 17 Dec 2026 14:40:56 GMT
ENV PHP_SHA256=0f10e14e6ba8727db99623ec63f71db63f7057bb64553b6da5b6332673cb95dd
# Thu, 17 Dec 2026 14:41:04 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends gnupg; 	apt-get dist-clean; 		mkdir -p /usr/src; 	cd /usr/src; 		curl -fsSL -o php.tar.xz "$PHP_URL"; 		if [ -n "$PHP_SHA256" ]; then 		echo "$PHP_SHA256 *php.tar.xz" | sha256sum -c -; 	fi; 		curl -fsSL -o php.tar.xz.asc "$PHP_ASC_URL"; 	export GNUPGHOME="$(mktemp -d)"; 	for key in $GPG_KEYS; do 		gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	done; 	gpg --batch --verify php.tar.xz.asc php.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false # buildkit
# Thu, 17 Dec 2026 14:41:04 GMT
COPY docker-php-source /usr/local/bin/ # buildkit
# Thu, 17 Dec 2026 14:43:59 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		apache2-dev 		libargon2-dev 		libcurl4-openssl-dev 		libreadline-dev 		libsodium-dev 		libsqlite3-dev 		libssl-dev 		libxml2-dev 		zlib1g-dev 	; 		export 		CFLAGS="$PHP_CFLAGS" 		CPPFLAGS="$PHP_CPPFLAGS" 		LDFLAGS="$PHP_LDFLAGS" 		PHP_BUILD_PROVIDER='https://github.com/docker-library/php' 		PHP_UNAME='Linux - Docker' 	; 	docker-php-source extract; 	cd /usr/src/php; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	debMultiarch="$(dpkg-architecture --query DEB_BUILD_MULTIARCH)"; 	if [ ! -d /usr/include/curl ]; then 		ln -sT "/usr/include/$debMultiarch/curl" /usr/local/include/curl; 	fi; 	case "$gnuArch" in 		'i686-linux-'*) 			export 				CFLAGS="$CFLAGS -msse2 -mfpmath=sse" 				CPPFLAGS="$CPPFLAGS -msse2 -mfpmath=sse" 			; 			;; 	esac; 	test "$PHP_INI_DIR" != "${PHP_INI_DIR%/php}"; 	./configure 		--build="$gnuArch" 		--sysconfdir="${PHP_INI_DIR%/php}" 		--with-config-file-path="$PHP_INI_DIR" 		--with-config-file-scan-dir="$PHP_INI_DIR/conf.d" 				--enable-option-checking=fatal 				--with-mhash 				--enable-pic 				--enable-mysqlnd 		--with-password-argon2 		--with-sodium=shared 		--with-pdo-sqlite=/usr 		--with-sqlite3=/usr 				--with-curl 		--with-iconv 		--with-openssl 		--with-readline 		--with-zlib 				--disable-phpdbg 				--with-libdir="lib/$debMultiarch" 				--disable-cgi 				--with-apxs2 				--enable-zts 		--disable-zend-signals 	; 	make -j "$(nproc)"; 	find -type f -name '*.a' -delete; 	make install; 	find 		/usr/local 		-type f 		-perm '/0111' 		-exec sh -euxc ' 			strip --strip-all "$@" || : 		' -- '{}' + 	; 	make clean; 		cp -v php.ini-* "$PHP_INI_DIR/"; 		cd /; 	docker-php-source delete; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -rt dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		php --version # buildkit
# Thu, 17 Dec 2026 14:43:59 GMT
COPY docker-php-ext-* docker-php-entrypoint /usr/local/bin/ # buildkit
# Thu, 17 Dec 2026 14:44:00 GMT
RUN docker-php-ext-enable sodium # buildkit
# Thu, 17 Dec 2026 14:44:00 GMT
ENTRYPOINT ["docker-php-entrypoint"]
# Thu, 17 Dec 2026 14:44:00 GMT
STOPSIGNAL SIGWINCH
# Thu, 17 Dec 2026 14:44:00 GMT
COPY apache2-foreground /usr/local/bin/ # buildkit
# Thu, 17 Dec 2026 14:44:00 GMT
WORKDIR /var/www/html
# Thu, 17 Dec 2026 14:44:00 GMT
EXPOSE map[80/tcp:{}]
# Thu, 17 Dec 2026 14:44:00 GMT
CMD ["apache2-foreground"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:468cb95967194ae9e4effcf0f42add6029ce1b3f1b39457e71a8aab1f3cac307`  
		Last Modified: Thu, 17 Dec 2026 14:44:22 GMT  
		Size: 225.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2f1d50f2d680d0783b31a28783381c9c4b230b4a52592d36eb26ebee3a86f222`  
		Last Modified: Thu, 17 Dec 2026 14:44:26 GMT  
		Size: 119.5 MB (119489127 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b3db612bdb0e519b7aa4c4de50ac64c8bf7900519b0bde66fc26f3f16750ea01`  
		Last Modified: Thu, 17 Dec 2026 14:44:22 GMT  
		Size: 225.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ad249ba0bc2e03e256ab1d3907f01bccdae42dbbed0764c384c205749f94d5bd`  
		Last Modified: Thu, 17 Dec 2026 14:44:23 GMT  
		Size: 4.3 MB (4339393 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:367899d5f4946dddae1278adb9cea3b477f7fcfb8cf1283f78f3ce0fc485f0a4`  
		Last Modified: Thu, 17 Dec 2026 14:44:24 GMT  
		Size: 431.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:59ce5fa848e07adeb28e836dae01025ecc6fce67930b86b72d208a80b921e144`  
		Last Modified: Thu, 17 Dec 2026 14:44:24 GMT  
		Size: 483.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bee5347cad05a2e0838044287c1a53b778e5efb5db5cf6440f4dd68766c20134`  
		Last Modified: Thu, 17 Dec 2026 14:44:25 GMT  
		Size: 15.4 MB (15411759 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fbcfa202a48f04cb477dbfe0aa4ab4e07ea748deed1438be0432e4b4f84b78c5`  
		Last Modified: Thu, 17 Dec 2026 14:44:25 GMT  
		Size: 486.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:09f044e46873bde65f50518679c0892b23a1ce1a8ed5966d174c0a77a78acd7b`  
		Last Modified: Thu, 17 Dec 2026 14:44:25 GMT  
		Size: 13.8 MB (13753596 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b1c3cfed4ec07b29c370728c0e3bfd55f734013f2562661e5893425cf57a9e4d`  
		Last Modified: Thu, 17 Dec 2026 14:44:26 GMT  
		Size: 2.5 KB (2461 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:389179655f63cea02f26665c2913be8fcc647a536f77a57fbe92b5ce9df221f1`  
		Last Modified: Thu, 17 Dec 2026 14:44:26 GMT  
		Size: 248.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cc6f3d54502aa7e29a8eefb62c86539648bc944ed3b51abee8625fc7dba1fc72`  
		Last Modified: Thu, 17 Dec 2026 14:44:27 GMT  
		Size: 891.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `php:8-apache-trixie` - unknown; unknown

```console
$ docker pull php@sha256:027d8a257476b76eccb57a92d9a0caf608074fd5c520fbaba858b689d1cd7d5d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.4 MB (7435339 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a5182cb8714feacb4a609ff0e7c3b51293bca7c74c86afbaf895c314407a13e8`

```dockerfile
```

-	Layers:
	-	`sha256:e724bbaf1a77a7755cc41ff6b677f6daeb9b2f139f96de9c94310fbf0ef0f389`  
		Last Modified: Thu, 17 Dec 2026 14:44:23 GMT  
		Size: 7.4 MB (7374808 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a43f5606b5f234ce1109d9ec690a1e62b01af6c754977eeb1e4a7b1943797d16`  
		Last Modified: Thu, 17 Dec 2026 14:44:23 GMT  
		Size: 60.5 KB (60531 bytes)  
		MIME: application/vnd.in-toto+json

### `php:8-apache-trixie` - linux; 386

```console
$ docker pull php@sha256:1f331384231eb3247f93c2a61c7957da90275d3a0416a4ef80f5f6d4c08bfa34
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **190.8 MB (190784063 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:63ec19efc9f768a6486cb392024ccf9be22ff4ec989dc19b7a764e17ba273bc4`
-	Entrypoint: `["docker-php-entrypoint"]`
-	Default Command: `["apache2-foreground"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1795392000'
# Thu, 17 Dec 2026 14:40:49 GMT
RUN set -eux; 	{ 		echo 'Package: php*'; 		echo 'Pin: release *'; 		echo 'Pin-Priority: -1'; 	} > /etc/apt/preferences.d/no-debian-php # buildkit
# Thu, 17 Dec 2026 14:41:08 GMT
ENV PHPIZE_DEPS=autoconf 		dpkg-dev 		file 		g++ 		gcc 		libc-dev 		make 		pkgconf 		re2c
# Thu, 17 Dec 2026 14:41:08 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		$PHPIZE_DEPS 		ca-certificates 		curl 		xz-utils 	; 	apt-get dist-clean # buildkit
# Thu, 17 Dec 2026 14:41:08 GMT
ENV PHP_INI_DIR=/usr/local/etc/php
# Thu, 17 Dec 2026 14:41:08 GMT
RUN set -eux; 	mkdir -p "$PHP_INI_DIR/conf.d"; 	[ ! -d /var/www/html ]; 	mkdir -p /var/www/html; 	chown www-data:www-data /var/www/html; 	chmod 1777 /var/www/html # buildkit
# Thu, 17 Dec 2026 14:41:08 GMT
ENV APACHE_CONFDIR=/etc/apache2
# Thu, 17 Dec 2026 14:41:08 GMT
ENV APACHE_ENVVARS=/etc/apache2/envvars
# Thu, 17 Dec 2026 14:41:14 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends apache2; 	apt-get dist-clean; 		sed -ri 's/^export ([^=]+)=(.*)$/: ${\1:=\2}\nexport \1/' "$APACHE_ENVVARS"; 		. "$APACHE_ENVVARS"; 	for dir in 		"$APACHE_LOCK_DIR" 		"$APACHE_RUN_DIR" 		"$APACHE_LOG_DIR" 		"$APACHE_RUN_DIR/socks" 	; do 		rm -rvf "$dir"; 		mkdir -p "$dir"; 		chown "$APACHE_RUN_USER:$APACHE_RUN_GROUP" "$dir"; 		chmod 1777 "$dir"; 	done; 		rm -rvf /var/www/html/*; 		ln -sfT /dev/stderr "$APACHE_LOG_DIR/error.log"; 	ln -sfT /dev/stdout "$APACHE_LOG_DIR/access.log"; 	ln -sfT /dev/stdout "$APACHE_LOG_DIR/other_vhosts_access.log"; 	chown -R --no-dereference "$APACHE_RUN_USER:$APACHE_RUN_GROUP" "$APACHE_LOG_DIR" # buildkit
# Thu, 17 Dec 2026 14:41:14 GMT
RUN a2dismod mpm_event && a2enmod mpm_prefork # buildkit
# Thu, 17 Dec 2026 14:41:14 GMT
RUN { 		echo '<FilesMatch \.php$>'; 		echo '\tSetHandler application/x-httpd-php'; 		echo '</FilesMatch>'; 		echo; 		echo 'DirectoryIndex disabled'; 		echo 'DirectoryIndex index.php index.html'; 		echo; 		echo '<Directory /var/www/>'; 		echo '\tOptions -Indexes'; 		echo '\tAllowOverride All'; 		echo '</Directory>'; 	} | tee "$APACHE_CONFDIR/conf-available/docker-php.conf" 	&& a2enconf docker-php # buildkit
# Thu, 17 Dec 2026 14:41:14 GMT
ENV PHP_CFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Thu, 17 Dec 2026 14:41:14 GMT
ENV PHP_CPPFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Thu, 17 Dec 2026 14:41:14 GMT
ENV PHP_LDFLAGS=-Wl,-O1 -pie
# Thu, 17 Dec 2026 14:41:14 GMT
ENV GPG_KEYS=D95C03BC702BE9515344AE3374E44BC9067701A5 016895DE9A475111D537A6E69134FF30BC5A99B5 5CFF17B64DC1C244F5D0EAC3E43535E2EB19010E
# Thu, 17 Dec 2026 14:41:14 GMT
ENV PHP_VERSION=8.6.1
# Thu, 17 Dec 2026 14:41:14 GMT
ENV PHP_URL=https://www.php.net/distributions/php-8.6.1.tar.xz PHP_ASC_URL=https://www.php.net/distributions/php-8.6.1.tar.xz.asc
# Thu, 17 Dec 2026 14:41:14 GMT
ENV PHP_SHA256=0f10e14e6ba8727db99623ec63f71db63f7057bb64553b6da5b6332673cb95dd
# Thu, 17 Dec 2026 14:41:23 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends gnupg; 	apt-get dist-clean; 		mkdir -p /usr/src; 	cd /usr/src; 		curl -fsSL -o php.tar.xz "$PHP_URL"; 		if [ -n "$PHP_SHA256" ]; then 		echo "$PHP_SHA256 *php.tar.xz" | sha256sum -c -; 	fi; 		curl -fsSL -o php.tar.xz.asc "$PHP_ASC_URL"; 	export GNUPGHOME="$(mktemp -d)"; 	for key in $GPG_KEYS; do 		gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	done; 	gpg --batch --verify php.tar.xz.asc php.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false # buildkit
# Thu, 17 Dec 2026 14:41:23 GMT
COPY docker-php-source /usr/local/bin/ # buildkit
# Thu, 17 Dec 2026 14:44:26 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		apache2-dev 		libargon2-dev 		libcurl4-openssl-dev 		libreadline-dev 		libsodium-dev 		libsqlite3-dev 		libssl-dev 		libxml2-dev 		zlib1g-dev 	; 		export 		CFLAGS="$PHP_CFLAGS" 		CPPFLAGS="$PHP_CPPFLAGS" 		LDFLAGS="$PHP_LDFLAGS" 		PHP_BUILD_PROVIDER='https://github.com/docker-library/php' 		PHP_UNAME='Linux - Docker' 	; 	docker-php-source extract; 	cd /usr/src/php; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	debMultiarch="$(dpkg-architecture --query DEB_BUILD_MULTIARCH)"; 	if [ ! -d /usr/include/curl ]; then 		ln -sT "/usr/include/$debMultiarch/curl" /usr/local/include/curl; 	fi; 	case "$gnuArch" in 		'i686-linux-'*) 			export 				CFLAGS="$CFLAGS -msse2 -mfpmath=sse" 				CPPFLAGS="$CPPFLAGS -msse2 -mfpmath=sse" 			; 			;; 	esac; 	test "$PHP_INI_DIR" != "${PHP_INI_DIR%/php}"; 	./configure 		--build="$gnuArch" 		--sysconfdir="${PHP_INI_DIR%/php}" 		--with-config-file-path="$PHP_INI_DIR" 		--with-config-file-scan-dir="$PHP_INI_DIR/conf.d" 				--enable-option-checking=fatal 				--with-mhash 				--enable-pic 				--enable-mysqlnd 		--with-password-argon2 		--with-sodium=shared 		--with-pdo-sqlite=/usr 		--with-sqlite3=/usr 				--with-curl 		--with-iconv 		--with-openssl 		--with-readline 		--with-zlib 				--disable-phpdbg 				--with-libdir="lib/$debMultiarch" 				--disable-cgi 				--with-apxs2 				--enable-zts 		--disable-zend-signals 	; 	make -j "$(nproc)"; 	find -type f -name '*.a' -delete; 	make install; 	find 		/usr/local 		-type f 		-perm '/0111' 		-exec sh -euxc ' 			strip --strip-all "$@" || : 		' -- '{}' + 	; 	make clean; 		cp -v php.ini-* "$PHP_INI_DIR/"; 		cd /; 	docker-php-source delete; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -rt dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		php --version # buildkit
# Thu, 17 Dec 2026 14:44:26 GMT
COPY docker-php-ext-* docker-php-entrypoint /usr/local/bin/ # buildkit
# Thu, 17 Dec 2026 14:44:26 GMT
RUN docker-php-ext-enable sodium # buildkit
# Thu, 17 Dec 2026 14:44:26 GMT
ENTRYPOINT ["docker-php-entrypoint"]
# Thu, 17 Dec 2026 14:44:26 GMT
STOPSIGNAL SIGWINCH
# Thu, 17 Dec 2026 14:44:26 GMT
COPY apache2-foreground /usr/local/bin/ # buildkit
# Thu, 17 Dec 2026 14:44:26 GMT
WORKDIR /var/www/html
# Thu, 17 Dec 2026 14:44:26 GMT
EXPOSE map[80/tcp:{}]
# Thu, 17 Dec 2026 14:44:26 GMT
CMD ["apache2-foreground"]
```

-	Layers:
	-	`sha256:7fb9e5f471a439ab129e9fe258623bccb6c4da1d0313890202b55fd6b5839533`  
		Last Modified: Tue, 24 Nov 2026 03:40:30 GMT  
		Size: 31.4 MB (31357919 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:267ce6653e89369ab50f2375581c202ce4a581931e719811f35321fe1d1c7be2`  
		Last Modified: Thu, 17 Dec 2026 14:44:48 GMT  
		Size: 225.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:91f94c9d23fa55ed6f0fd41b36038dbf5b0fe4e9c71800f5952ddb5033500837`  
		Last Modified: Thu, 17 Dec 2026 14:44:52 GMT  
		Size: 124.6 MB (124578492 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b886fa8bbc7b6902c2995fc7b65409e0f93102d7466cf42bf0b37bf42a4052dc`  
		Last Modified: Thu, 17 Dec 2026 14:44:48 GMT  
		Size: 223.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0f8a92d35bfb7cd08d01aa822d318f94b0e51de2933d7c27f3186bd76e1fa946`  
		Last Modified: Thu, 17 Dec 2026 14:44:48 GMT  
		Size: 4.5 MB (4499153 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3537b9916c493355caefaaef853dbf05e0a709dced752926092540c109b7ca3b`  
		Last Modified: Thu, 17 Dec 2026 14:44:49 GMT  
		Size: 429.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7835425385205060a06cf6b48aa89135eb1173e14f8743b404e2d271e6b68163`  
		Last Modified: Thu, 17 Dec 2026 14:44:49 GMT  
		Size: 480.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:872144e0d71c239519027c50f786e199d08f2769c356be3b900e7785f29fa7c2`  
		Last Modified: Thu, 17 Dec 2026 14:44:51 GMT  
		Size: 15.4 MB (15411338 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7f7ddda358ab6d594e0d194df98ecba5e301729ebc320e7c9282273921622ac3`  
		Last Modified: Thu, 17 Dec 2026 14:44:50 GMT  
		Size: 486.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:17e9f75063cb61fdb25ba248a7b73c64dcecac7ca9311cf61edb8846e468ff8b`  
		Last Modified: Thu, 17 Dec 2026 14:44:51 GMT  
		Size: 14.9 MB (14931684 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e952aca313d2e69212a836241266b51c1774fe3950fccdeb86c72b4bfe5fa5df`  
		Last Modified: Thu, 17 Dec 2026 14:44:52 GMT  
		Size: 2.5 KB (2462 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bef6f094d5b5d05781d4afba31d634dcbc09eb725ac7c19c9d4996d0c5123009`  
		Last Modified: Thu, 17 Dec 2026 14:44:52 GMT  
		Size: 248.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b03a515d7bfb225e963ec323d152d2f94f591976277e316fcc2d0e3ed6e581f2`  
		Last Modified: Thu, 17 Dec 2026 14:44:53 GMT  
		Size: 892.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `php:8-apache-trixie` - unknown; unknown

```console
$ docker pull php@sha256:7c0ad5bc489558290c17dab049fca3b4222aa2488f8d6579a87f6322fa157f99
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.3 MB (7308086 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:895915d29dac0dbf11d2f9b97b4a01f1db0e6e6628a5c8802392dca243537fe4`

```dockerfile
```

-	Layers:
	-	`sha256:7a38c80318f614681be13d3b3711e56a74f9c413483a84ef9921759cf299ee9d`  
		Last Modified: Thu, 17 Dec 2026 14:44:48 GMT  
		Size: 7.2 MB (7247895 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4c2ddd6745c5cb56b8641a49536f6957363f68afc738c76268b68c567a49b7b4`  
		Last Modified: Thu, 17 Dec 2026 14:44:48 GMT  
		Size: 60.2 KB (60191 bytes)  
		MIME: application/vnd.in-toto+json

### `php:8-apache-trixie` - linux; ppc64le

```console
$ docker pull php@sha256:a1a149887ad407514710076a229bea5337e862acc3e3f2730ea29f474a484164
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **187.7 MB (187651633 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1627fada4d261d6b3ba0eab6e2ab160c816306d82db3bb31c15ca1b599e4fd90`
-	Entrypoint: `["docker-php-entrypoint"]`
-	Default Command: `["apache2-foreground"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 04:45:01 GMT
RUN set -eux; 	{ 		echo 'Package: php*'; 		echo 'Pin: release *'; 		echo 'Pin-Priority: -1'; 	} > /etc/apt/preferences.d/no-debian-php # buildkit
# Thu, 17 Dec 2026 14:40:43 GMT
ENV PHPIZE_DEPS=autoconf 		dpkg-dev 		file 		g++ 		gcc 		libc-dev 		make 		pkgconf 		re2c
# Thu, 17 Dec 2026 14:40:43 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		$PHPIZE_DEPS 		ca-certificates 		curl 		xz-utils 	; 	apt-get dist-clean # buildkit
# Thu, 17 Dec 2026 14:40:43 GMT
ENV PHP_INI_DIR=/usr/local/etc/php
# Thu, 17 Dec 2026 14:40:44 GMT
RUN set -eux; 	mkdir -p "$PHP_INI_DIR/conf.d"; 	[ ! -d /var/www/html ]; 	mkdir -p /var/www/html; 	chown www-data:www-data /var/www/html; 	chmod 1777 /var/www/html # buildkit
# Thu, 17 Dec 2026 14:40:44 GMT
ENV APACHE_CONFDIR=/etc/apache2
# Thu, 17 Dec 2026 14:40:44 GMT
ENV APACHE_ENVVARS=/etc/apache2/envvars
# Thu, 17 Dec 2026 14:41:07 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends apache2; 	apt-get dist-clean; 		sed -ri 's/^export ([^=]+)=(.*)$/: ${\1:=\2}\nexport \1/' "$APACHE_ENVVARS"; 		. "$APACHE_ENVVARS"; 	for dir in 		"$APACHE_LOCK_DIR" 		"$APACHE_RUN_DIR" 		"$APACHE_LOG_DIR" 		"$APACHE_RUN_DIR/socks" 	; do 		rm -rvf "$dir"; 		mkdir -p "$dir"; 		chown "$APACHE_RUN_USER:$APACHE_RUN_GROUP" "$dir"; 		chmod 1777 "$dir"; 	done; 		rm -rvf /var/www/html/*; 		ln -sfT /dev/stderr "$APACHE_LOG_DIR/error.log"; 	ln -sfT /dev/stdout "$APACHE_LOG_DIR/access.log"; 	ln -sfT /dev/stdout "$APACHE_LOG_DIR/other_vhosts_access.log"; 	chown -R --no-dereference "$APACHE_RUN_USER:$APACHE_RUN_GROUP" "$APACHE_LOG_DIR" # buildkit
# Thu, 17 Dec 2026 14:41:08 GMT
RUN a2dismod mpm_event && a2enmod mpm_prefork # buildkit
# Thu, 17 Dec 2026 14:41:09 GMT
RUN { 		echo '<FilesMatch \.php$>'; 		echo '\tSetHandler application/x-httpd-php'; 		echo '</FilesMatch>'; 		echo; 		echo 'DirectoryIndex disabled'; 		echo 'DirectoryIndex index.php index.html'; 		echo; 		echo '<Directory /var/www/>'; 		echo '\tOptions -Indexes'; 		echo '\tAllowOverride All'; 		echo '</Directory>'; 	} | tee "$APACHE_CONFDIR/conf-available/docker-php.conf" 	&& a2enconf docker-php # buildkit
# Thu, 17 Dec 2026 14:41:09 GMT
ENV PHP_CFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Thu, 17 Dec 2026 14:41:09 GMT
ENV PHP_CPPFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Thu, 17 Dec 2026 14:41:09 GMT
ENV PHP_LDFLAGS=-Wl,-O1 -pie
# Thu, 17 Dec 2026 14:41:09 GMT
ENV GPG_KEYS=D95C03BC702BE9515344AE3374E44BC9067701A5 016895DE9A475111D537A6E69134FF30BC5A99B5 5CFF17B64DC1C244F5D0EAC3E43535E2EB19010E
# Thu, 17 Dec 2026 14:41:09 GMT
ENV PHP_VERSION=8.6.1
# Thu, 17 Dec 2026 14:41:09 GMT
ENV PHP_URL=https://www.php.net/distributions/php-8.6.1.tar.xz PHP_ASC_URL=https://www.php.net/distributions/php-8.6.1.tar.xz.asc
# Thu, 17 Dec 2026 14:41:09 GMT
ENV PHP_SHA256=0f10e14e6ba8727db99623ec63f71db63f7057bb64553b6da5b6332673cb95dd
# Thu, 17 Dec 2026 14:41:39 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends gnupg; 	apt-get dist-clean; 		mkdir -p /usr/src; 	cd /usr/src; 		curl -fsSL -o php.tar.xz "$PHP_URL"; 		if [ -n "$PHP_SHA256" ]; then 		echo "$PHP_SHA256 *php.tar.xz" | sha256sum -c -; 	fi; 		curl -fsSL -o php.tar.xz.asc "$PHP_ASC_URL"; 	export GNUPGHOME="$(mktemp -d)"; 	for key in $GPG_KEYS; do 		gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	done; 	gpg --batch --verify php.tar.xz.asc php.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false # buildkit
# Thu, 17 Dec 2026 14:41:40 GMT
COPY docker-php-source /usr/local/bin/ # buildkit
# Thu, 17 Dec 2026 14:48:26 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		apache2-dev 		libargon2-dev 		libcurl4-openssl-dev 		libreadline-dev 		libsodium-dev 		libsqlite3-dev 		libssl-dev 		libxml2-dev 		zlib1g-dev 	; 		export 		CFLAGS="$PHP_CFLAGS" 		CPPFLAGS="$PHP_CPPFLAGS" 		LDFLAGS="$PHP_LDFLAGS" 		PHP_BUILD_PROVIDER='https://github.com/docker-library/php' 		PHP_UNAME='Linux - Docker' 	; 	docker-php-source extract; 	cd /usr/src/php; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	debMultiarch="$(dpkg-architecture --query DEB_BUILD_MULTIARCH)"; 	if [ ! -d /usr/include/curl ]; then 		ln -sT "/usr/include/$debMultiarch/curl" /usr/local/include/curl; 	fi; 	case "$gnuArch" in 		'i686-linux-'*) 			export 				CFLAGS="$CFLAGS -msse2 -mfpmath=sse" 				CPPFLAGS="$CPPFLAGS -msse2 -mfpmath=sse" 			; 			;; 	esac; 	test "$PHP_INI_DIR" != "${PHP_INI_DIR%/php}"; 	./configure 		--build="$gnuArch" 		--sysconfdir="${PHP_INI_DIR%/php}" 		--with-config-file-path="$PHP_INI_DIR" 		--with-config-file-scan-dir="$PHP_INI_DIR/conf.d" 				--enable-option-checking=fatal 				--with-mhash 				--enable-pic 				--enable-mysqlnd 		--with-password-argon2 		--with-sodium=shared 		--with-pdo-sqlite=/usr 		--with-sqlite3=/usr 				--with-curl 		--with-iconv 		--with-openssl 		--with-readline 		--with-zlib 				--disable-phpdbg 				--with-libdir="lib/$debMultiarch" 				--disable-cgi 				--with-apxs2 				--enable-zts 		--disable-zend-signals 	; 	make -j "$(nproc)"; 	find -type f -name '*.a' -delete; 	make install; 	find 		/usr/local 		-type f 		-perm '/0111' 		-exec sh -euxc ' 			strip --strip-all "$@" || : 		' -- '{}' + 	; 	make clean; 		cp -v php.ini-* "$PHP_INI_DIR/"; 		cd /; 	docker-php-source delete; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -rt dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		php --version # buildkit
# Thu, 17 Dec 2026 14:48:27 GMT
COPY docker-php-ext-* docker-php-entrypoint /usr/local/bin/ # buildkit
# Thu, 17 Dec 2026 14:48:27 GMT
RUN docker-php-ext-enable sodium # buildkit
# Thu, 17 Dec 2026 14:48:27 GMT
ENTRYPOINT ["docker-php-entrypoint"]
# Thu, 17 Dec 2026 14:48:27 GMT
STOPSIGNAL SIGWINCH
# Thu, 17 Dec 2026 14:48:27 GMT
COPY apache2-foreground /usr/local/bin/ # buildkit
# Thu, 17 Dec 2026 14:48:27 GMT
WORKDIR /var/www/html
# Thu, 17 Dec 2026 14:48:27 GMT
EXPOSE map[80/tcp:{}]
# Thu, 17 Dec 2026 14:48:27 GMT
CMD ["apache2-foreground"]
```

-	Layers:
	-	`sha256:6d599ee149161123db04af161af351247dbcd557ec08f78d82de0c89b6844f6c`  
		Last Modified: Tue, 24 Nov 2026 03:42:42 GMT  
		Size: 33.7 MB (33652639 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5f8f5ce7d31213d5f9c5607f76270fc6ef86556267bebb4755a23a5aebf877e8`  
		Last Modified: Tue, 24 Nov 2026 04:50:43 GMT  
		Size: 222.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d6a847bd7255711085055d9c279aab72a4aa74723c1fc03b5aaa27ace8890082`  
		Last Modified: Thu, 17 Dec 2026 14:49:16 GMT  
		Size: 119.5 MB (119549497 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ab73c2b79cca66090626661fb46e2700fa1a965b79a6fee4b48a17c928a0909a`  
		Last Modified: Thu, 17 Dec 2026 14:49:12 GMT  
		Size: 225.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:63bacf3c380d5edefb98fbc78c1e35895231631db3710215b5c6be44eae79750`  
		Last Modified: Thu, 17 Dec 2026 14:49:12 GMT  
		Size: 4.9 MB (4920053 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d6b70416a96aac2a4c88f1a65838182c58798360b62c27802c0b74565863b26f`  
		Last Modified: Thu, 17 Dec 2026 14:49:12 GMT  
		Size: 434.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:743a1b8c7bd3235b2d1890d304bcb76acc42bd96a5a58a7333f8b0552fd5437e`  
		Last Modified: Thu, 17 Dec 2026 14:49:13 GMT  
		Size: 486.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cf60545b32a081e602a22f8c76533e478a8a272577667d2aa839a7919faa68cf`  
		Last Modified: Thu, 17 Dec 2026 14:49:14 GMT  
		Size: 15.4 MB (15411573 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:62e476b19cddfabc7dd84ecf52f9fe3f555c223a4c8a346aac509d2fe185eccd`  
		Last Modified: Thu, 17 Dec 2026 14:49:14 GMT  
		Size: 489.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1d0ae21be57791b1a30cc90ae3a5fda5ede75356ac9bcc766a5baa27b8c1ab95`  
		Last Modified: Thu, 17 Dec 2026 14:49:15 GMT  
		Size: 14.1 MB (14112381 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:62d4d8384dc53e3467405ecc6b3a487f7902acba0a81ce92b4371df32285edbe`  
		Last Modified: Thu, 17 Dec 2026 14:49:15 GMT  
		Size: 2.5 KB (2462 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:792fe5782042b94b96abc36e897fc284ae4f3cf075ff864ce2e21ac28936c945`  
		Last Modified: Thu, 17 Dec 2026 14:49:15 GMT  
		Size: 249.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:406d42e742c21f7ac3045294bab3309e4ed67c0f254990b889e5d78db2bd0dc9`  
		Last Modified: Thu, 17 Dec 2026 14:49:16 GMT  
		Size: 891.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `php:8-apache-trixie` - unknown; unknown

```console
$ docker pull php@sha256:9d17bc68053443eb700b5b9e0fd627ed5773443a720c17bc95348ecdbfb63d44
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.3 MB (7336235 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:db32b4ac043ed0c3a1330ccf5f363d2f5153f13aa96c3534c6e626e45f5bdb30`

```dockerfile
```

-	Layers:
	-	`sha256:39fbb0362c2116b1cbe1ea5f1410f8b146d55f656f8d38dec5aa97c0a6bf3788`  
		Last Modified: Thu, 17 Dec 2026 14:49:12 GMT  
		Size: 7.3 MB (7275892 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:936468da5ab1016f807d36e4c5d147b23b250c61e4ff0d1ae989d36c222b7461`  
		Last Modified: Thu, 17 Dec 2026 14:49:12 GMT  
		Size: 60.3 KB (60343 bytes)  
		MIME: application/vnd.in-toto+json

### `php:8-apache-trixie` - linux; riscv64

```console
$ docker pull php@sha256:75cbc647b7f35758cbb66d5917ec93648e9da714e32a138a5554c9f4fd694d0b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **207.4 MB (207411235 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:60d869728d7e467185f8361eea040360b6e9f20fcb8588ea1f9678f829cb1a05`
-	Entrypoint: `["docker-php-entrypoint"]`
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
ENV GPG_KEYS=D95C03BC702BE9515344AE3374E44BC9067701A5 016895DE9A475111D537A6E69134FF30BC5A99B5 5CFF17B64DC1C244F5D0EAC3E43535E2EB19010E
# Wed, 25 Nov 2026 14:12:13 GMT
ENV PHP_VERSION=8.6.0
# Wed, 25 Nov 2026 14:12:13 GMT
ENV PHP_URL=https://www.php.net/distributions/php-8.6.0.tar.xz PHP_ASC_URL=https://www.php.net/distributions/php-8.6.0.tar.xz.asc
# Wed, 25 Nov 2026 14:12:13 GMT
ENV PHP_SHA256=5f84beaa3d763aee1e4feed99bf54ec692c383b322e25626807b589238c3a087
# Wed, 25 Nov 2026 14:13:21 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends gnupg; 	apt-get dist-clean; 		mkdir -p /usr/src; 	cd /usr/src; 		curl -fsSL -o php.tar.xz "$PHP_URL"; 		if [ -n "$PHP_SHA256" ]; then 		echo "$PHP_SHA256 *php.tar.xz" | sha256sum -c -; 	fi; 		curl -fsSL -o php.tar.xz.asc "$PHP_ASC_URL"; 	export GNUPGHOME="$(mktemp -d)"; 	for key in $GPG_KEYS; do 		gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	done; 	gpg --batch --verify php.tar.xz.asc php.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false # buildkit
# Wed, 25 Nov 2026 14:13:21 GMT
COPY docker-php-source /usr/local/bin/ # buildkit
# Wed, 25 Nov 2026 15:09:38 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		apache2-dev 		libargon2-dev 		libcurl4-openssl-dev 		libreadline-dev 		libsodium-dev 		libsqlite3-dev 		libssl-dev 		libxml2-dev 		zlib1g-dev 	; 		export 		CFLAGS="$PHP_CFLAGS" 		CPPFLAGS="$PHP_CPPFLAGS" 		LDFLAGS="$PHP_LDFLAGS" 		PHP_BUILD_PROVIDER='https://github.com/docker-library/php' 		PHP_UNAME='Linux - Docker' 	; 	docker-php-source extract; 	cd /usr/src/php; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	debMultiarch="$(dpkg-architecture --query DEB_BUILD_MULTIARCH)"; 	if [ ! -d /usr/include/curl ]; then 		ln -sT "/usr/include/$debMultiarch/curl" /usr/local/include/curl; 	fi; 	case "$gnuArch" in 		'i686-linux-'*) 			export 				CFLAGS="$CFLAGS -msse2 -mfpmath=sse" 				CPPFLAGS="$CPPFLAGS -msse2 -mfpmath=sse" 			; 			;; 	esac; 	test "$PHP_INI_DIR" != "${PHP_INI_DIR%/php}"; 	./configure 		--build="$gnuArch" 		--sysconfdir="${PHP_INI_DIR%/php}" 		--with-config-file-path="$PHP_INI_DIR" 		--with-config-file-scan-dir="$PHP_INI_DIR/conf.d" 				--enable-option-checking=fatal 				--with-mhash 				--enable-pic 				--enable-mysqlnd 		--with-password-argon2 		--with-sodium=shared 		--with-pdo-sqlite=/usr 		--with-sqlite3=/usr 				--with-curl 		--with-iconv 		--with-openssl 		--with-readline 		--with-zlib 				--disable-phpdbg 				--with-libdir="lib/$debMultiarch" 				--disable-cgi 				--with-apxs2 				--enable-zts 		--disable-zend-signals 	; 	make -j "$(nproc)"; 	find -type f -name '*.a' -delete; 	make install; 	find 		/usr/local 		-type f 		-perm '/0111' 		-exec sh -euxc ' 			strip --strip-all "$@" || : 		' -- '{}' + 	; 	make clean; 		cp -v php.ini-* "$PHP_INI_DIR/"; 		cd /; 	docker-php-source delete; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -rt dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		php --version # buildkit
# Wed, 25 Nov 2026 15:09:39 GMT
COPY docker-php-ext-* docker-php-entrypoint /usr/local/bin/ # buildkit
# Wed, 25 Nov 2026 15:09:39 GMT
RUN docker-php-ext-enable sodium # buildkit
# Wed, 25 Nov 2026 15:09:39 GMT
ENTRYPOINT ["docker-php-entrypoint"]
# Wed, 25 Nov 2026 15:09:39 GMT
STOPSIGNAL SIGWINCH
# Wed, 25 Nov 2026 15:09:40 GMT
COPY apache2-foreground /usr/local/bin/ # buildkit
# Wed, 25 Nov 2026 15:09:40 GMT
WORKDIR /var/www/html
# Wed, 25 Nov 2026 15:09:40 GMT
EXPOSE map[80/tcp:{}]
# Wed, 25 Nov 2026 15:09:40 GMT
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
	-	`sha256:73e7360886d8910595085b46b89fd2c0d0c75661eddc3633011e52b779b0eda6`  
		Last Modified: Wed, 25 Nov 2026 15:12:59 GMT  
		Size: 15.3 MB (15313593 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ad856622857dec165b7c85b30bf02276d3dad282ff447feedb19ae12fe15e91a`  
		Last Modified: Wed, 25 Nov 2026 15:12:56 GMT  
		Size: 487.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a6a82ee300bcba150beb66fcbad7c144e632bab22a2c39c01eb7f5eb925c0d1c`  
		Last Modified: Wed, 25 Nov 2026 15:12:59 GMT  
		Size: 13.1 MB (13123151 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a28bd2e50aee1fe376e767c3cce328a6d107f509790db775c4d80e26757429a6`  
		Last Modified: Wed, 25 Nov 2026 15:12:57 GMT  
		Size: 2.5 KB (2464 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cb6a2e35e2fc8c376fbae5722433cd2e4efefebf0561d9954c953854558cd0d7`  
		Last Modified: Wed, 25 Nov 2026 15:12:58 GMT  
		Size: 249.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4953dc2c5df8f6d7f88c6209ea8066a4f2a0542eccd99e9093d74ce61dfb44be`  
		Last Modified: Wed, 25 Nov 2026 15:12:59 GMT  
		Size: 893.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `php:8-apache-trixie` - unknown; unknown

```console
$ docker pull php@sha256:73fefab50c3fb3a13e03771ca9434e4b3e03c301b9680b01f8d5dba786df02cc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.3 MB (7340106 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:84d446c25d4d45e3b20dfe65f51cd79c702d379701dcfb07512825b1844822a3`

```dockerfile
```

-	Layers:
	-	`sha256:134b44f6eec7c7b6aa01ad907ba3d1954cab62cbfadf91d6352363b0738f2024`  
		Last Modified: Wed, 25 Nov 2026 15:12:56 GMT  
		Size: 7.3 MB (7279735 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b41da32d2d7057b3a15c071886c095ced1e3db601137e38df9ea9a1ad8ece123`  
		Last Modified: Wed, 25 Nov 2026 15:12:53 GMT  
		Size: 60.4 KB (60371 bytes)  
		MIME: application/vnd.in-toto+json

### `php:8-apache-trixie` - linux; s390x

```console
$ docker pull php@sha256:8eb0453e44fc348552a7f51f0be39a919155cfa39cb85c9ba42e8e7b08748152
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **163.6 MB (163569031 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3a3435f866f51888a4b864c48de9e94213f52ef5fb4f7fdf8af93535b22cb322`
-	Entrypoint: `["docker-php-entrypoint"]`
-	Default Command: `["apache2-foreground"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 04:18:31 GMT
RUN set -eux; 	{ 		echo 'Package: php*'; 		echo 'Pin: release *'; 		echo 'Pin-Priority: -1'; 	} > /etc/apt/preferences.d/no-debian-php # buildkit
# Thu, 17 Dec 2026 14:39:41 GMT
ENV PHPIZE_DEPS=autoconf 		dpkg-dev 		file 		g++ 		gcc 		libc-dev 		make 		pkgconf 		re2c
# Thu, 17 Dec 2026 14:39:41 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		$PHPIZE_DEPS 		ca-certificates 		curl 		xz-utils 	; 	apt-get dist-clean # buildkit
# Thu, 17 Dec 2026 14:39:41 GMT
ENV PHP_INI_DIR=/usr/local/etc/php
# Thu, 17 Dec 2026 14:39:42 GMT
RUN set -eux; 	mkdir -p "$PHP_INI_DIR/conf.d"; 	[ ! -d /var/www/html ]; 	mkdir -p /var/www/html; 	chown www-data:www-data /var/www/html; 	chmod 1777 /var/www/html # buildkit
# Thu, 17 Dec 2026 14:39:42 GMT
ENV APACHE_CONFDIR=/etc/apache2
# Thu, 17 Dec 2026 14:39:42 GMT
ENV APACHE_ENVVARS=/etc/apache2/envvars
# Thu, 17 Dec 2026 14:39:50 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends apache2; 	apt-get dist-clean; 		sed -ri 's/^export ([^=]+)=(.*)$/: ${\1:=\2}\nexport \1/' "$APACHE_ENVVARS"; 		. "$APACHE_ENVVARS"; 	for dir in 		"$APACHE_LOCK_DIR" 		"$APACHE_RUN_DIR" 		"$APACHE_LOG_DIR" 		"$APACHE_RUN_DIR/socks" 	; do 		rm -rvf "$dir"; 		mkdir -p "$dir"; 		chown "$APACHE_RUN_USER:$APACHE_RUN_GROUP" "$dir"; 		chmod 1777 "$dir"; 	done; 		rm -rvf /var/www/html/*; 		ln -sfT /dev/stderr "$APACHE_LOG_DIR/error.log"; 	ln -sfT /dev/stdout "$APACHE_LOG_DIR/access.log"; 	ln -sfT /dev/stdout "$APACHE_LOG_DIR/other_vhosts_access.log"; 	chown -R --no-dereference "$APACHE_RUN_USER:$APACHE_RUN_GROUP" "$APACHE_LOG_DIR" # buildkit
# Thu, 17 Dec 2026 14:39:50 GMT
RUN a2dismod mpm_event && a2enmod mpm_prefork # buildkit
# Thu, 17 Dec 2026 14:39:50 GMT
RUN { 		echo '<FilesMatch \.php$>'; 		echo '\tSetHandler application/x-httpd-php'; 		echo '</FilesMatch>'; 		echo; 		echo 'DirectoryIndex disabled'; 		echo 'DirectoryIndex index.php index.html'; 		echo; 		echo '<Directory /var/www/>'; 		echo '\tOptions -Indexes'; 		echo '\tAllowOverride All'; 		echo '</Directory>'; 	} | tee "$APACHE_CONFDIR/conf-available/docker-php.conf" 	&& a2enconf docker-php # buildkit
# Thu, 17 Dec 2026 14:39:50 GMT
ENV PHP_CFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Thu, 17 Dec 2026 14:39:50 GMT
ENV PHP_CPPFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Thu, 17 Dec 2026 14:39:50 GMT
ENV PHP_LDFLAGS=-Wl,-O1 -pie
# Thu, 17 Dec 2026 14:39:50 GMT
ENV GPG_KEYS=D95C03BC702BE9515344AE3374E44BC9067701A5 016895DE9A475111D537A6E69134FF30BC5A99B5 5CFF17B64DC1C244F5D0EAC3E43535E2EB19010E
# Thu, 17 Dec 2026 14:39:50 GMT
ENV PHP_VERSION=8.6.1
# Thu, 17 Dec 2026 14:39:50 GMT
ENV PHP_URL=https://www.php.net/distributions/php-8.6.1.tar.xz PHP_ASC_URL=https://www.php.net/distributions/php-8.6.1.tar.xz.asc
# Thu, 17 Dec 2026 14:39:50 GMT
ENV PHP_SHA256=0f10e14e6ba8727db99623ec63f71db63f7057bb64553b6da5b6332673cb95dd
# Thu, 17 Dec 2026 14:39:58 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends gnupg; 	apt-get dist-clean; 		mkdir -p /usr/src; 	cd /usr/src; 		curl -fsSL -o php.tar.xz "$PHP_URL"; 		if [ -n "$PHP_SHA256" ]; then 		echo "$PHP_SHA256 *php.tar.xz" | sha256sum -c -; 	fi; 		curl -fsSL -o php.tar.xz.asc "$PHP_ASC_URL"; 	export GNUPGHOME="$(mktemp -d)"; 	for key in $GPG_KEYS; do 		gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	done; 	gpg --batch --verify php.tar.xz.asc php.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false # buildkit
# Thu, 17 Dec 2026 14:39:58 GMT
COPY docker-php-source /usr/local/bin/ # buildkit
# Thu, 17 Dec 2026 14:43:59 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		apache2-dev 		libargon2-dev 		libcurl4-openssl-dev 		libreadline-dev 		libsodium-dev 		libsqlite3-dev 		libssl-dev 		libxml2-dev 		zlib1g-dev 	; 		export 		CFLAGS="$PHP_CFLAGS" 		CPPFLAGS="$PHP_CPPFLAGS" 		LDFLAGS="$PHP_LDFLAGS" 		PHP_BUILD_PROVIDER='https://github.com/docker-library/php' 		PHP_UNAME='Linux - Docker' 	; 	docker-php-source extract; 	cd /usr/src/php; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	debMultiarch="$(dpkg-architecture --query DEB_BUILD_MULTIARCH)"; 	if [ ! -d /usr/include/curl ]; then 		ln -sT "/usr/include/$debMultiarch/curl" /usr/local/include/curl; 	fi; 	case "$gnuArch" in 		'i686-linux-'*) 			export 				CFLAGS="$CFLAGS -msse2 -mfpmath=sse" 				CPPFLAGS="$CPPFLAGS -msse2 -mfpmath=sse" 			; 			;; 	esac; 	test "$PHP_INI_DIR" != "${PHP_INI_DIR%/php}"; 	./configure 		--build="$gnuArch" 		--sysconfdir="${PHP_INI_DIR%/php}" 		--with-config-file-path="$PHP_INI_DIR" 		--with-config-file-scan-dir="$PHP_INI_DIR/conf.d" 				--enable-option-checking=fatal 				--with-mhash 				--enable-pic 				--enable-mysqlnd 		--with-password-argon2 		--with-sodium=shared 		--with-pdo-sqlite=/usr 		--with-sqlite3=/usr 				--with-curl 		--with-iconv 		--with-openssl 		--with-readline 		--with-zlib 				--disable-phpdbg 				--with-libdir="lib/$debMultiarch" 				--disable-cgi 				--with-apxs2 				--enable-zts 		--disable-zend-signals 	; 	make -j "$(nproc)"; 	find -type f -name '*.a' -delete; 	make install; 	find 		/usr/local 		-type f 		-perm '/0111' 		-exec sh -euxc ' 			strip --strip-all "$@" || : 		' -- '{}' + 	; 	make clean; 		cp -v php.ini-* "$PHP_INI_DIR/"; 		cd /; 	docker-php-source delete; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -rt dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		php --version # buildkit
# Thu, 17 Dec 2026 14:43:59 GMT
COPY docker-php-ext-* docker-php-entrypoint /usr/local/bin/ # buildkit
# Thu, 17 Dec 2026 14:43:59 GMT
RUN docker-php-ext-enable sodium # buildkit
# Thu, 17 Dec 2026 14:43:59 GMT
ENTRYPOINT ["docker-php-entrypoint"]
# Thu, 17 Dec 2026 14:43:59 GMT
STOPSIGNAL SIGWINCH
# Thu, 17 Dec 2026 14:43:59 GMT
COPY apache2-foreground /usr/local/bin/ # buildkit
# Thu, 17 Dec 2026 14:43:59 GMT
WORKDIR /var/www/html
# Thu, 17 Dec 2026 14:43:59 GMT
EXPOSE map[80/tcp:{}]
# Thu, 17 Dec 2026 14:43:59 GMT
CMD ["apache2-foreground"]
```

-	Layers:
	-	`sha256:91ebccdf019d96a72e787fff6138b9e04ff9a7ff70e743fc708f540300557922`  
		Last Modified: Tue, 24 Nov 2026 03:40:01 GMT  
		Size: 29.9 MB (29910026 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6a6bfd27867ac5802021565697ab0897467504e4a65b9f929f99273bacf2f6bf`  
		Last Modified: Tue, 24 Nov 2026 04:21:56 GMT  
		Size: 224.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a5fe12a78e36043cc09c069c304ce0dd55130cfccaca01b5cd2fc9a093401cc0`  
		Last Modified: Thu, 17 Dec 2026 14:44:13 GMT  
		Size: 100.4 MB (100397263 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7978c669102a9a778a92376f421b679a8c516f50bc9714adb736c6771bdf77a9`  
		Last Modified: Thu, 17 Dec 2026 14:44:10 GMT  
		Size: 225.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1b781926ab9f9e2123fa2a5c2f4f34f8389efb92abf629453a58773795998936`  
		Last Modified: Thu, 17 Dec 2026 14:44:23 GMT  
		Size: 4.4 MB (4360354 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b3456be7ba0d1cd5e5c22878a4cc3f97ba19a715b494dd089c9ac6e91031eaa4`  
		Last Modified: Thu, 17 Dec 2026 14:44:22 GMT  
		Size: 427.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:081f6a746211bba66d14d328f3f48efb78a73de052269b49c82ad6b45d585dea`  
		Last Modified: Thu, 17 Dec 2026 14:44:22 GMT  
		Size: 483.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3962c9d0b4ba615711b4fa92a8d2297493b1df0e58cd657f6b1873c6b93157d7`  
		Last Modified: Thu, 17 Dec 2026 14:44:23 GMT  
		Size: 15.4 MB (15410745 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e9c8179290dba3be58123fd7442cdc29c31a474b025c1b3c01dbcaeba589279d`  
		Last Modified: Thu, 17 Dec 2026 14:44:23 GMT  
		Size: 485.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ab86164df0220f4e8165feb24f94eb96582a91251923364c82c0682f2b73c585`  
		Last Modified: Thu, 17 Dec 2026 14:44:24 GMT  
		Size: 13.5 MB (13485171 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6273bc1173bf042addf2e85924e8637f4d72c90eb5aca13f4621542ae67bc9ef`  
		Last Modified: Thu, 17 Dec 2026 14:44:24 GMT  
		Size: 2.5 KB (2459 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3dcb99e9541b08d9cae552fd04758a2610f8ad88e3a4ca843876fb625c6d9832`  
		Last Modified: Thu, 17 Dec 2026 14:44:24 GMT  
		Size: 247.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:234fb68f31d36459b77f1e26fa8d00760b4ff723e929a41ccd6931dca0b3ba33`  
		Last Modified: Thu, 17 Dec 2026 14:44:24 GMT  
		Size: 890.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `php:8-apache-trixie` - unknown; unknown

```console
$ docker pull php@sha256:e748eec4c245478110b3face6c4f4f0306003f9e5e9522355d1a83523fcdfe2a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.1 MB (7148475 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ba77b76d79758a354a1ad8e8bd209b2ba6ff66bfa10c2b733da9647344728f2a`

```dockerfile
```

-	Layers:
	-	`sha256:90c2669d639396053747bcd234fa1a8289f059db302f9ddae79e61d071943065`  
		Last Modified: Thu, 17 Dec 2026 14:44:23 GMT  
		Size: 7.1 MB (7088216 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7e47c145f8244e6d7775287b20c7c16c4c2b9f2652d4b71dc49c411b2de662ef`  
		Last Modified: Thu, 17 Dec 2026 14:44:22 GMT  
		Size: 60.3 KB (60259 bytes)  
		MIME: application/vnd.in-toto+json
