## `mediawiki:latest`

```console
$ docker pull mediawiki@sha256:1174e2507d95d4435746a9e75b6df3e830032142478a0d7705dfd67d3905d837
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 12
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

### `mediawiki:latest` - linux; amd64

```console
$ docker pull mediawiki@sha256:4c689079919c566c6356d526cacf3495605b22889b1ec230f7bcecf06c7ef27d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **355.1 MB (355059664 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f7c290a3905b2bf6677d1eea9d944f1fb94eb4b824e63fa2f6f39ae9f6666879`
-	Entrypoint: `["docker-php-entrypoint"]`
-	Default Command: `["apache2-foreground"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:28:07 GMT
RUN set -eux; 	{ 		echo 'Package: php*'; 		echo 'Pin: release *'; 		echo 'Pin-Priority: -1'; 	} > /etc/apt/preferences.d/no-debian-php # buildkit
# Sat, 19 Dec 2026 02:28:24 GMT
ENV PHPIZE_DEPS=autoconf 		dpkg-dev 		file 		g++ 		gcc 		libc-dev 		make 		pkgconf 		re2c
# Sat, 19 Dec 2026 02:28:24 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		$PHPIZE_DEPS 		ca-certificates 		curl 		xz-utils 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 02:28:24 GMT
ENV PHP_INI_DIR=/usr/local/etc/php
# Sat, 19 Dec 2026 02:28:25 GMT
RUN set -eux; 	mkdir -p "$PHP_INI_DIR/conf.d"; 	[ ! -d /var/www/html ]; 	mkdir -p /var/www/html; 	chown www-data:www-data /var/www/html; 	chmod 1777 /var/www/html # buildkit
# Sat, 19 Dec 2026 02:28:25 GMT
ENV APACHE_CONFDIR=/etc/apache2
# Sat, 19 Dec 2026 02:28:25 GMT
ENV APACHE_ENVVARS=/etc/apache2/envvars
# Sat, 19 Dec 2026 02:39:11 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends apache2; 	apt-get dist-clean; 		sed -ri 's/^export ([^=]+)=(.*)$/: ${\1:=\2}\nexport \1/' "$APACHE_ENVVARS"; 		. "$APACHE_ENVVARS"; 	for dir in 		"$APACHE_LOCK_DIR" 		"$APACHE_RUN_DIR" 		"$APACHE_LOG_DIR" 		"$APACHE_RUN_DIR/socks" 	; do 		rm -rvf "$dir"; 		mkdir -p "$dir"; 		chown "$APACHE_RUN_USER:$APACHE_RUN_GROUP" "$dir"; 		chmod 1777 "$dir"; 	done; 		rm -rvf /var/www/html/*; 		ln -sfT /dev/stderr "$APACHE_LOG_DIR/error.log"; 	ln -sfT /dev/stdout "$APACHE_LOG_DIR/access.log"; 	ln -sfT /dev/stdout "$APACHE_LOG_DIR/other_vhosts_access.log"; 	chown -R --no-dereference "$APACHE_RUN_USER:$APACHE_RUN_GROUP" "$APACHE_LOG_DIR" # buildkit
# Sat, 19 Dec 2026 02:39:12 GMT
RUN a2dismod mpm_event && a2enmod mpm_prefork # buildkit
# Sat, 19 Dec 2026 02:39:12 GMT
RUN { 		echo '<FilesMatch \.php$>'; 		echo '\tSetHandler application/x-httpd-php'; 		echo '</FilesMatch>'; 		echo; 		echo 'DirectoryIndex disabled'; 		echo 'DirectoryIndex index.php index.html'; 		echo; 		echo '<Directory /var/www/>'; 		echo '\tOptions -Indexes'; 		echo '\tAllowOverride All'; 		echo '</Directory>'; 	} | tee "$APACHE_CONFDIR/conf-available/docker-php.conf" 	&& a2enconf docker-php # buildkit
# Sat, 19 Dec 2026 02:39:12 GMT
ENV PHP_CFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Sat, 19 Dec 2026 02:39:12 GMT
ENV PHP_CPPFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Sat, 19 Dec 2026 02:39:12 GMT
ENV PHP_LDFLAGS=-Wl,-O1 -pie
# Sat, 19 Dec 2026 02:39:12 GMT
ENV GPG_KEYS=1198C0117593497A5EC5C199286AF1F9897469DC C28D937575603EB4ABB725861C0779DC5C0A9DE4 AFD8691FDAEDF03BDF6E460563F15A9B715376CA
# Sat, 19 Dec 2026 02:39:12 GMT
ENV PHP_VERSION=8.3.38
# Sat, 19 Dec 2026 02:39:12 GMT
ENV PHP_URL=https://www.php.net/distributions/php-8.3.38.tar.xz PHP_ASC_URL=https://www.php.net/distributions/php-8.3.38.tar.xz.asc
# Sat, 19 Dec 2026 02:39:12 GMT
ENV PHP_SHA256=c66ae4a604629c44af9a702a60961053cbc989c3b1796c5d8f525a5a8f0ea415
# Sat, 19 Dec 2026 02:39:19 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends gnupg; 	apt-get dist-clean; 		mkdir -p /usr/src; 	cd /usr/src; 		curl -fsSL -o php.tar.xz "$PHP_URL"; 		if [ -n "$PHP_SHA256" ]; then 		echo "$PHP_SHA256 *php.tar.xz" | sha256sum -c -; 	fi; 		curl -fsSL -o php.tar.xz.asc "$PHP_ASC_URL"; 	export GNUPGHOME="$(mktemp -d)"; 	for key in $GPG_KEYS; do 		gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	done; 	gpg --batch --verify php.tar.xz.asc php.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false # buildkit
# Sat, 19 Dec 2026 02:39:19 GMT
COPY docker-php-source /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:41:39 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		apache2-dev 		libargon2-dev 		libcurl4-openssl-dev 		libonig-dev 		libreadline-dev 		libsodium-dev 		libsqlite3-dev 		libssl-dev 		libxml2-dev 		zlib1g-dev 	; 		export 		CFLAGS="$PHP_CFLAGS" 		CPPFLAGS="$PHP_CPPFLAGS" 		LDFLAGS="$PHP_LDFLAGS" 		PHP_BUILD_PROVIDER='https://github.com/docker-library/php' 		PHP_UNAME='Linux - Docker' 	; 	docker-php-source extract; 	cd /usr/src/php; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	debMultiarch="$(dpkg-architecture --query DEB_BUILD_MULTIARCH)"; 	if [ ! -d /usr/include/curl ]; then 		ln -sT "/usr/include/$debMultiarch/curl" /usr/local/include/curl; 	fi; 	case "$gnuArch" in 		'i686-linux-'*) 			export 				CFLAGS="$CFLAGS -msse2 -mfpmath=sse" 				CPPFLAGS="$CPPFLAGS -msse2 -mfpmath=sse" 			; 			;; 	esac; 	test "$PHP_INI_DIR" != "${PHP_INI_DIR%/php}"; 	./configure 		--build="$gnuArch" 		--sysconfdir="${PHP_INI_DIR%/php}" 		--with-config-file-path="$PHP_INI_DIR" 		--with-config-file-scan-dir="$PHP_INI_DIR/conf.d" 				--enable-option-checking=fatal 				--with-mhash 				--with-pic 				--enable-mbstring 		--enable-mysqlnd 		--with-password-argon2 		--with-sodium=shared 		--with-pdo-sqlite=/usr 		--with-sqlite3=/usr 				--with-curl 		--with-iconv 		--with-openssl 		--with-readline 		--with-zlib 				--disable-phpdbg 				--with-pear 				--with-libdir="lib/$debMultiarch" 				--disable-cgi 				--with-apxs2 	; 	make -j "$(nproc)"; 	find -type f -name '*.a' -delete; 	make install; 	find 		/usr/local 		-type f 		-perm '/0111' 		-exec sh -euxc ' 			strip --strip-all "$@" || : 		' -- '{}' + 	; 	make clean; 		cp -v php.ini-* "$PHP_INI_DIR/"; 		cd /; 	docker-php-source delete; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -rt dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		pecl update-channels; 	rm -rf /tmp/pear ~/.pearrc; 		php --version # buildkit
# Sat, 19 Dec 2026 02:41:39 GMT
COPY docker-php-ext-* docker-php-entrypoint /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:41:39 GMT
RUN docker-php-ext-enable opcache # buildkit
# Sat, 19 Dec 2026 02:41:39 GMT
RUN docker-php-ext-enable sodium # buildkit
# Sat, 19 Dec 2026 02:41:39 GMT
ENTRYPOINT ["docker-php-entrypoint"]
# Sat, 19 Dec 2026 02:41:39 GMT
STOPSIGNAL SIGWINCH
# Sat, 19 Dec 2026 02:41:39 GMT
COPY apache2-foreground /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:41:39 GMT
WORKDIR /var/www/html
# Sat, 19 Dec 2026 02:41:39 GMT
EXPOSE map[80/tcp:{}]
# Sat, 19 Dec 2026 02:41:39 GMT
CMD ["apache2-foreground"]
# Sat, 19 Dec 2026 03:36:41 GMT
RUN set -eux; 		apt-get update; 	apt-get install -y --no-install-recommends 		git 		librsvg2-bin 		imagemagick 		python3 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:37:41 GMT
RUN set -eux; 	export DEBIAN_FRONTEND="noninteractive"; 		savedAptMark="$(apt-mark showmanual)"; 		apt-get update; 	apt-get install -y --no-install-recommends 		libicu-dev 		libonig-dev 		liblua5.1-0-dev 		libtool 		unzip 	; 		docker-php-ext-install -j "$(nproc)" 		calendar 		intl 		mbstring 		mysqli 		opcache 	; 		curl -fsSL https://github.com/php/pie/releases/download/1.6.1/pie.phar -o /tmp/pie.phar; 	echo 'e99400532e25cd3b65cb7b6688df93c9296a689f01bb0a4471869a3cbbac83ba /tmp/pie.phar' | sha256sum -c -; 		php /tmp/pie.phar install --no-cache 		apcu/apcu:5.1.28 		wikimedia/luasandbox:4.1.4; 	rm -f /tmp/pie.phar; 	docker-php-ext-enable 		apcu 		luasandbox 	; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	ldd "$(php -r 'echo ini_get("extension_dir");')"/*.so 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -rt apt-mark manual; 		apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:37:41 GMT
RUN set -eux; 	a2enmod rewrite; 	{ 		echo "<Directory /var/www/html>"; 		echo "  RewriteEngine On"; 		echo "  RewriteCond %{REQUEST_FILENAME} !-f"; 		echo "  RewriteCond %{REQUEST_FILENAME} !-d"; 		echo "  RewriteRule ^ %{DOCUMENT_ROOT}/index.php [L]"; 		echo "</Directory>"; 	} > "$APACHE_CONFDIR/conf-available/short-url.conf"; 	a2enconf short-url # buildkit
# Sat, 19 Dec 2026 03:37:41 GMT
RUN sed -i "s/<\/VirtualHost>/\tAllowEncodedSlashes NoDecode\n<\/VirtualHost>/" "$APACHE_CONFDIR/sites-available/000-default.conf" # buildkit
# Sat, 19 Dec 2026 03:37:41 GMT
RUN { 		echo 'opcache.memory_consumption=128'; 		echo 'opcache.interned_strings_buffer=8'; 		echo 'opcache.max_accelerated_files=4000'; 		echo 'opcache.revalidate_freq=60'; 	} > /usr/local/etc/php/conf.d/opcache-recommended.ini # buildkit
# Sat, 19 Dec 2026 03:37:41 GMT
RUN set -eux; 	mkdir -p /var/www/data; 	chown -R www-data:www-data /var/www/data # buildkit
# Sat, 19 Dec 2026 03:38:03 GMT
ENV MEDIAWIKI_MAJOR_VERSION=1.47
# Sat, 19 Dec 2026 03:38:03 GMT
ENV MEDIAWIKI_VERSION=1.47.1
# Sat, 19 Dec 2026 03:38:03 GMT
RUN set -eux; 	fetchDeps=" 		gnupg 		dirmngr 	"; 	apt-get update; 	apt-get install -y --no-install-recommends $fetchDeps; 		curl -fSL "https://releases.wikimedia.org/mediawiki/${MEDIAWIKI_MAJOR_VERSION}/mediawiki-${MEDIAWIKI_VERSION}.tar.gz" -o mediawiki.tar.gz; 	curl -fSL "https://releases.wikimedia.org/mediawiki/${MEDIAWIKI_MAJOR_VERSION}/mediawiki-${MEDIAWIKI_VERSION}.tar.gz.sig" -o mediawiki.tar.gz.sig; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 		D7D6767D135A514BEB86E9BA75682B08E8A3FEC4 		441276E9CCD15F44F6D97D18C119E1A64D70938E 		F7F780D82EBFB8A56556E7EE82403E59F9F8CD79 		1D98867E82982C8FE0ABC25F9B69B3109D3BB7B0 		E059C034E7A430583C252F4AA8F734246D73B586 		28F0A2111D0356C957F216D37633A61EAF85FFF4 		7759DE19A22260232F251342FC4D45E75D14112B 		F64EBF5F20996AB514F198A873F146FECF9D333C 		8BDE2BFEFA6A7C45C3DE3938752BB44798547827 	; 	gpg --batch --verify mediawiki.tar.gz.sig mediawiki.tar.gz; 	tar -x --strip-components=1 -f mediawiki.tar.gz; 	gpgconf --kill all; 	rm -r "$GNUPGHOME" mediawiki.tar.gz.sig mediawiki.tar.gz; 	chown -R www-data:www-data extensions skins cache images; 		apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false $fetchDeps; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:38:03 GMT
CMD ["apache2-foreground"]
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:034ed71cfa901c4688a18eb904ea75f101f2980915579d0615cce75fd2775432`  
		Last Modified: Sat, 19 Dec 2026 02:31:01 GMT  
		Size: 225.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8ee4fb6efed39acbfd9b48dfdc48fee9f8efec3a9f2433e8030f7dfae1f58f10`  
		Last Modified: Sat, 19 Dec 2026 02:31:05 GMT  
		Size: 117.8 MB (117798140 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:546185a387dabba1d08ba8431220b4dfb26a04ed35209fd1ac1764c87ec2c0bc`  
		Last Modified: Sat, 19 Dec 2026 02:31:01 GMT  
		Size: 226.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:43cdf1ea79712cdf108bed6c4d258bbcb6be91c8aa382a9a44076d01028cf56a`  
		Last Modified: Sat, 19 Dec 2026 02:41:51 GMT  
		Size: 4.3 MB (4262303 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c0283b3cb57c914819561b192ce2a0b7c05f0d1fed014d51cda9e6f97f4b7054`  
		Last Modified: Sat, 19 Dec 2026 02:41:50 GMT  
		Size: 439.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eebf671e0be02e5036286244e2845fcb5df2d5b635c2d74e9eefa3cafb723b35`  
		Last Modified: Sat, 19 Dec 2026 02:41:50 GMT  
		Size: 488.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:51b982dcdee49fd987bc9ee6f7b1b50291236d5a5890fcf8ab2e2e616e5eec23`  
		Last Modified: Sat, 19 Dec 2026 02:41:51 GMT  
		Size: 12.9 MB (12868480 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f889ccf5f546a465683cd9cc8bf59443e4208572eca2890f8abfa5f2bda1b9cf`  
		Last Modified: Sat, 19 Dec 2026 02:41:51 GMT  
		Size: 487.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5359d3a1a03ad75d30b9542d71b6992a0cd106e15a1475c90650f43eb550f816`  
		Last Modified: Sat, 19 Dec 2026 02:41:52 GMT  
		Size: 11.8 MB (11774304 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1dd7bc401bae5029697d0de4bd698bce78371b84c98eab2a2ae352af51be8abc`  
		Last Modified: Sat, 19 Dec 2026 02:41:52 GMT  
		Size: 2.5 KB (2459 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:97f73f3c16f8db6cdcdf7559f8d7717fa3a540253548e3c3a961901c11cd1f82`  
		Last Modified: Sat, 19 Dec 2026 02:41:52 GMT  
		Size: 247.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:12c41abcdd34efc7d3b7fc86dcfa6a60ea9977c1cef12c7bbe18708cb1249153`  
		Last Modified: Sat, 19 Dec 2026 02:41:53 GMT  
		Size: 241.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:28dbb1d608c81c87b88f9b94a0b1cb882744e2b6c12e3b769d67841473f6a861`  
		Last Modified: Sat, 19 Dec 2026 02:41:53 GMT  
		Size: 888.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8d8e6c4e87cf00ad4cea978ff029784d8d2f852c595ef3af6f7a3d37951ced24`  
		Last Modified: Sat, 19 Dec 2026 03:38:24 GMT  
		Size: 53.4 MB (53445816 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a741f664b0f65dc7c7e6aca36da607ed2433041bcd38082f823c85a457e9f2eb`  
		Last Modified: Sat, 19 Dec 2026 03:38:22 GMT  
		Size: 17.8 MB (17764979 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:90bc1c2f70288c6506dd093ad5d1b8564560b698ee72c93af89ba23799b49c8a`  
		Last Modified: Sat, 19 Dec 2026 03:38:22 GMT  
		Size: 577.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:58e484b03d1b43dc47835e55e2f165c645c1566135e7c9f79afab0cd52d1448d`  
		Last Modified: Sat, 19 Dec 2026 03:38:22 GMT  
		Size: 904.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f8d77e4e599680a89e899fd671fe7a0d8bd98d4d6cb1cf6ce3263846ae916b0c`  
		Last Modified: Sat, 19 Dec 2026 03:38:23 GMT  
		Size: 311.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:64b6d6aa0b409cf20df3c4f9a60edd70c34a50e0611011d4f633dbd0401e1f52`  
		Last Modified: Sat, 19 Dec 2026 03:38:23 GMT  
		Size: 138.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ff591cfd6b3b9433b816ad2e6b1661f3b141acac62155055da592a9b399d76ed`  
		Last Modified: Sat, 19 Dec 2026 03:38:27 GMT  
		Size: 107.2 MB (107208165 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mediawiki:latest` - unknown; unknown

```console
$ docker pull mediawiki@sha256:1569ce86df5f9cd0b79e3c56f4d8a1a143d122266d4fd8466628fd545e8d0217
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **51.5 KB (51515 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8c3987dfb408c5cca77beeeb5786398332604f1668d2640703e5fd9b5c0eb6b7`

```dockerfile
```

-	Layers:
	-	`sha256:56a59b63eb0d75cef3909b152c0360eac497d0ca6cbec1287a8ac9309898d8e5`  
		Last Modified: Sat, 19 Dec 2026 03:38:21 GMT  
		Size: 51.5 KB (51515 bytes)  
		MIME: application/vnd.in-toto+json

### `mediawiki:latest` - linux; arm variant v5

```console
$ docker pull mediawiki@sha256:2a4442fc9eb1e0ab954d559a72651b0ba5b28df1a8201a15aa6ad03da3ac6e80
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **334.1 MB (334111322 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6e177d74485bd37794b60544b1e10f4c96607bcbb8c4b9f683255c83f9a9b71b`
-	Entrypoint: `["docker-php-entrypoint"]`
-	Default Command: `["apache2-foreground"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armel' out/ 'trixie' '@1795392000'
# Thu, 17 Dec 2026 14:40:30 GMT
RUN set -eux; 	{ 		echo 'Package: php*'; 		echo 'Pin: release *'; 		echo 'Pin-Priority: -1'; 	} > /etc/apt/preferences.d/no-debian-php # buildkit
# Thu, 17 Dec 2026 14:40:54 GMT
ENV PHPIZE_DEPS=autoconf 		dpkg-dev 		file 		g++ 		gcc 		libc-dev 		make 		pkgconf 		re2c
# Thu, 17 Dec 2026 14:40:54 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		$PHPIZE_DEPS 		ca-certificates 		curl 		xz-utils 	; 	apt-get dist-clean # buildkit
# Thu, 17 Dec 2026 14:40:54 GMT
ENV PHP_INI_DIR=/usr/local/etc/php
# Thu, 17 Dec 2026 14:40:54 GMT
RUN set -eux; 	mkdir -p "$PHP_INI_DIR/conf.d"; 	[ ! -d /var/www/html ]; 	mkdir -p /var/www/html; 	chown www-data:www-data /var/www/html; 	chmod 1777 /var/www/html # buildkit
# Thu, 17 Dec 2026 14:40:54 GMT
ENV APACHE_CONFDIR=/etc/apache2
# Thu, 17 Dec 2026 14:40:54 GMT
ENV APACHE_ENVVARS=/etc/apache2/envvars
# Thu, 17 Dec 2026 14:48:43 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends apache2; 	apt-get dist-clean; 		sed -ri 's/^export ([^=]+)=(.*)$/: ${\1:=\2}\nexport \1/' "$APACHE_ENVVARS"; 		. "$APACHE_ENVVARS"; 	for dir in 		"$APACHE_LOCK_DIR" 		"$APACHE_RUN_DIR" 		"$APACHE_LOG_DIR" 		"$APACHE_RUN_DIR/socks" 	; do 		rm -rvf "$dir"; 		mkdir -p "$dir"; 		chown "$APACHE_RUN_USER:$APACHE_RUN_GROUP" "$dir"; 		chmod 1777 "$dir"; 	done; 		rm -rvf /var/www/html/*; 		ln -sfT /dev/stderr "$APACHE_LOG_DIR/error.log"; 	ln -sfT /dev/stdout "$APACHE_LOG_DIR/access.log"; 	ln -sfT /dev/stdout "$APACHE_LOG_DIR/other_vhosts_access.log"; 	chown -R --no-dereference "$APACHE_RUN_USER:$APACHE_RUN_GROUP" "$APACHE_LOG_DIR" # buildkit
# Thu, 17 Dec 2026 14:48:43 GMT
RUN a2dismod mpm_event && a2enmod mpm_prefork # buildkit
# Thu, 17 Dec 2026 14:48:43 GMT
RUN { 		echo '<FilesMatch \.php$>'; 		echo '\tSetHandler application/x-httpd-php'; 		echo '</FilesMatch>'; 		echo; 		echo 'DirectoryIndex disabled'; 		echo 'DirectoryIndex index.php index.html'; 		echo; 		echo '<Directory /var/www/>'; 		echo '\tOptions -Indexes'; 		echo '\tAllowOverride All'; 		echo '</Directory>'; 	} | tee "$APACHE_CONFDIR/conf-available/docker-php.conf" 	&& a2enconf docker-php # buildkit
# Thu, 17 Dec 2026 14:48:43 GMT
ENV PHP_CFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Thu, 17 Dec 2026 14:48:43 GMT
ENV PHP_CPPFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Thu, 17 Dec 2026 14:48:43 GMT
ENV PHP_LDFLAGS=-Wl,-O1 -pie
# Thu, 17 Dec 2026 14:48:43 GMT
ENV GPG_KEYS=1198C0117593497A5EC5C199286AF1F9897469DC C28D937575603EB4ABB725861C0779DC5C0A9DE4 AFD8691FDAEDF03BDF6E460563F15A9B715376CA
# Thu, 17 Dec 2026 14:48:43 GMT
ENV PHP_VERSION=8.3.38
# Thu, 17 Dec 2026 14:48:43 GMT
ENV PHP_URL=https://www.php.net/distributions/php-8.3.38.tar.xz PHP_ASC_URL=https://www.php.net/distributions/php-8.3.38.tar.xz.asc
# Thu, 17 Dec 2026 14:48:43 GMT
ENV PHP_SHA256=c66ae4a604629c44af9a702a60961053cbc989c3b1796c5d8f525a5a8f0ea415
# Thu, 17 Dec 2026 14:52:50 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends gnupg; 	apt-get dist-clean; 		mkdir -p /usr/src; 	cd /usr/src; 		curl -fsSL -o php.tar.xz "$PHP_URL"; 		if [ -n "$PHP_SHA256" ]; then 		echo "$PHP_SHA256 *php.tar.xz" | sha256sum -c -; 	fi; 		curl -fsSL -o php.tar.xz.asc "$PHP_ASC_URL"; 	export GNUPGHOME="$(mktemp -d)"; 	for key in $GPG_KEYS; do 		gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	done; 	gpg --batch --verify php.tar.xz.asc php.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false # buildkit
# Thu, 17 Dec 2026 14:52:50 GMT
COPY docker-php-source /usr/local/bin/ # buildkit
# Thu, 17 Dec 2026 14:55:55 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		apache2-dev 		libargon2-dev 		libcurl4-openssl-dev 		libonig-dev 		libreadline-dev 		libsodium-dev 		libsqlite3-dev 		libssl-dev 		libxml2-dev 		zlib1g-dev 	; 		export 		CFLAGS="$PHP_CFLAGS" 		CPPFLAGS="$PHP_CPPFLAGS" 		LDFLAGS="$PHP_LDFLAGS" 		PHP_BUILD_PROVIDER='https://github.com/docker-library/php' 		PHP_UNAME='Linux - Docker' 	; 	docker-php-source extract; 	cd /usr/src/php; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	debMultiarch="$(dpkg-architecture --query DEB_BUILD_MULTIARCH)"; 	if [ ! -d /usr/include/curl ]; then 		ln -sT "/usr/include/$debMultiarch/curl" /usr/local/include/curl; 	fi; 	case "$gnuArch" in 		'i686-linux-'*) 			export 				CFLAGS="$CFLAGS -msse2 -mfpmath=sse" 				CPPFLAGS="$CPPFLAGS -msse2 -mfpmath=sse" 			; 			;; 	esac; 	test "$PHP_INI_DIR" != "${PHP_INI_DIR%/php}"; 	./configure 		--build="$gnuArch" 		--sysconfdir="${PHP_INI_DIR%/php}" 		--with-config-file-path="$PHP_INI_DIR" 		--with-config-file-scan-dir="$PHP_INI_DIR/conf.d" 				--enable-option-checking=fatal 				--with-mhash 				--with-pic 				--enable-mbstring 		--enable-mysqlnd 		--with-password-argon2 		--with-sodium=shared 		--with-pdo-sqlite=/usr 		--with-sqlite3=/usr 				--with-curl 		--with-iconv 		--with-openssl 		--with-readline 		--with-zlib 				--disable-phpdbg 				--with-pear 				--with-libdir="lib/$debMultiarch" 				--disable-cgi 				--with-apxs2 	; 	make -j "$(nproc)"; 	find -type f -name '*.a' -delete; 	make install; 	find 		/usr/local 		-type f 		-perm '/0111' 		-exec sh -euxc ' 			strip --strip-all "$@" || : 		' -- '{}' + 	; 	make clean; 		cp -v php.ini-* "$PHP_INI_DIR/"; 		cd /; 	docker-php-source delete; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -rt dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		pecl update-channels; 	rm -rf /tmp/pear ~/.pearrc; 		php --version # buildkit
# Thu, 17 Dec 2026 14:55:55 GMT
COPY docker-php-ext-* docker-php-entrypoint /usr/local/bin/ # buildkit
# Thu, 17 Dec 2026 14:55:55 GMT
RUN docker-php-ext-enable opcache # buildkit
# Thu, 17 Dec 2026 14:55:55 GMT
RUN docker-php-ext-enable sodium # buildkit
# Thu, 17 Dec 2026 14:55:55 GMT
ENTRYPOINT ["docker-php-entrypoint"]
# Thu, 17 Dec 2026 14:55:55 GMT
STOPSIGNAL SIGWINCH
# Thu, 17 Dec 2026 14:55:55 GMT
COPY apache2-foreground /usr/local/bin/ # buildkit
# Thu, 17 Dec 2026 14:55:55 GMT
WORKDIR /var/www/html
# Thu, 17 Dec 2026 14:55:55 GMT
EXPOSE map[80/tcp:{}]
# Thu, 17 Dec 2026 14:55:55 GMT
CMD ["apache2-foreground"]
# Thu, 17 Dec 2026 15:32:48 GMT
RUN set -eux; 		apt-get update; 	apt-get install -y --no-install-recommends 		git 		librsvg2-bin 		imagemagick 		python3 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 17 Dec 2026 15:33:58 GMT
RUN set -eux; 	export DEBIAN_FRONTEND="noninteractive"; 		savedAptMark="$(apt-mark showmanual)"; 		apt-get update; 	apt-get install -y --no-install-recommends 		libicu-dev 		libonig-dev 		liblua5.1-0-dev 		libtool 		unzip 	; 		docker-php-ext-install -j "$(nproc)" 		calendar 		intl 		mbstring 		mysqli 		opcache 	; 		curl -fsSL https://github.com/php/pie/releases/download/1.6.1/pie.phar -o /tmp/pie.phar; 	echo 'e99400532e25cd3b65cb7b6688df93c9296a689f01bb0a4471869a3cbbac83ba /tmp/pie.phar' | sha256sum -c -; 		php /tmp/pie.phar install --no-cache 		apcu/apcu:5.1.28 		wikimedia/luasandbox:4.1.4; 	rm -f /tmp/pie.phar; 	docker-php-ext-enable 		apcu 		luasandbox 	; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	ldd "$(php -r 'echo ini_get("extension_dir");')"/*.so 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -rt apt-mark manual; 		apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 17 Dec 2026 15:33:59 GMT
RUN set -eux; 	a2enmod rewrite; 	{ 		echo "<Directory /var/www/html>"; 		echo "  RewriteEngine On"; 		echo "  RewriteCond %{REQUEST_FILENAME} !-f"; 		echo "  RewriteCond %{REQUEST_FILENAME} !-d"; 		echo "  RewriteRule ^ %{DOCUMENT_ROOT}/index.php [L]"; 		echo "</Directory>"; 	} > "$APACHE_CONFDIR/conf-available/short-url.conf"; 	a2enconf short-url # buildkit
# Thu, 17 Dec 2026 15:33:59 GMT
RUN sed -i "s/<\/VirtualHost>/\tAllowEncodedSlashes NoDecode\n<\/VirtualHost>/" "$APACHE_CONFDIR/sites-available/000-default.conf" # buildkit
# Thu, 17 Dec 2026 15:33:59 GMT
RUN { 		echo 'opcache.memory_consumption=128'; 		echo 'opcache.interned_strings_buffer=8'; 		echo 'opcache.max_accelerated_files=4000'; 		echo 'opcache.revalidate_freq=60'; 	} > /usr/local/etc/php/conf.d/opcache-recommended.ini # buildkit
# Thu, 17 Dec 2026 15:33:59 GMT
RUN set -eux; 	mkdir -p /var/www/data; 	chown -R www-data:www-data /var/www/data # buildkit
# Thu, 17 Dec 2026 15:34:26 GMT
ENV MEDIAWIKI_MAJOR_VERSION=1.47
# Thu, 17 Dec 2026 15:34:26 GMT
ENV MEDIAWIKI_VERSION=1.47.1
# Thu, 17 Dec 2026 15:34:26 GMT
RUN set -eux; 	fetchDeps=" 		gnupg 		dirmngr 	"; 	apt-get update; 	apt-get install -y --no-install-recommends $fetchDeps; 		curl -fSL "https://releases.wikimedia.org/mediawiki/${MEDIAWIKI_MAJOR_VERSION}/mediawiki-${MEDIAWIKI_VERSION}.tar.gz" -o mediawiki.tar.gz; 	curl -fSL "https://releases.wikimedia.org/mediawiki/${MEDIAWIKI_MAJOR_VERSION}/mediawiki-${MEDIAWIKI_VERSION}.tar.gz.sig" -o mediawiki.tar.gz.sig; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 		D7D6767D135A514BEB86E9BA75682B08E8A3FEC4 		441276E9CCD15F44F6D97D18C119E1A64D70938E 		F7F780D82EBFB8A56556E7EE82403E59F9F8CD79 		1D98867E82982C8FE0ABC25F9B69B3109D3BB7B0 		E059C034E7A430583C252F4AA8F734246D73B586 		28F0A2111D0356C957F216D37633A61EAF85FFF4 		7759DE19A22260232F251342FC4D45E75D14112B 		F64EBF5F20996AB514F198A873F146FECF9D333C 		8BDE2BFEFA6A7C45C3DE3938752BB44798547827 	; 	gpg --batch --verify mediawiki.tar.gz.sig mediawiki.tar.gz; 	tar -x --strip-components=1 -f mediawiki.tar.gz; 	gpgconf --kill all; 	rm -r "$GNUPGHOME" mediawiki.tar.gz.sig mediawiki.tar.gz; 	chown -R www-data:www-data extensions skins cache images; 		apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false $fetchDeps; 	rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 17 Dec 2026 15:34:26 GMT
CMD ["apache2-foreground"]
```

-	Layers:
	-	`sha256:f6fba286691ca1912507e9abe69b4f333f067bb9769520ed16554fd664c33962`  
		Last Modified: Tue, 24 Nov 2026 03:40:21 GMT  
		Size: 28.0 MB (28008785 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:56f9897635d627cffd3fb9794831d6070c640c8cc7e51f127da76203fc6768ef`  
		Last Modified: Thu, 17 Dec 2026 14:44:31 GMT  
		Size: 226.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d048697f7bbc771e09e8c0627a7f87cc9efb5552974d5de67303b479f1eafe12`  
		Last Modified: Thu, 17 Dec 2026 14:44:34 GMT  
		Size: 103.0 MB (102950581 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2611a32d9e160778b4b23995e6422cb563a0575dac3b368f3c736b54c4191680`  
		Last Modified: Thu, 17 Dec 2026 14:43:58 GMT  
		Size: 223.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:25aba88070e908ffc7a2aee054d7a08d6222a93a1f6547407ecc6f7a9f29aa85`  
		Last Modified: Thu, 17 Dec 2026 14:52:29 GMT  
		Size: 4.1 MB (4116948 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5a04cf4a9b2f89cdb24c2027dde626e532ee5d73ccaf51e138b30ddad0c03a04`  
		Last Modified: Thu, 17 Dec 2026 14:52:29 GMT  
		Size: 430.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:375e5566527416f1275b80d7ef019f4a4dee8daf09ff39516ccc0b9364e293c1`  
		Last Modified: Thu, 17 Dec 2026 14:52:29 GMT  
		Size: 484.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0a573183cf1929e8229320b1cfc5bee54ff14dc3fbb6db90ed5803efb81e0b87`  
		Last Modified: Thu, 17 Dec 2026 14:56:08 GMT  
		Size: 12.9 MB (12881436 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5d4f78d773d4d44bf70ca446272938dde2f3cd38c84fc8888bede3eb75988d67`  
		Last Modified: Thu, 17 Dec 2026 14:56:08 GMT  
		Size: 488.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f7b9536ae5652181ea813c3a6cc49e9354f7cf02e4f471dc7318629c58399d6a`  
		Last Modified: Thu, 17 Dec 2026 14:56:08 GMT  
		Size: 11.0 MB (11008927 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:50d0d9a4bec261142ca247bf1dcf9ae37673979b05cd08e5fff0de1839b42bf9`  
		Last Modified: Thu, 17 Dec 2026 14:56:08 GMT  
		Size: 2.5 KB (2462 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:35e0fe2d8fe746d4235df21b2daf037a62784fc1b064a0897c003425e5f1e3d8`  
		Last Modified: Thu, 17 Dec 2026 14:56:09 GMT  
		Size: 252.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f9e09a67ebdc955d85c09eb42c0a5b0f1bf50513f54ed2f3d0328c03ecd7c76a`  
		Last Modified: Thu, 17 Dec 2026 14:56:09 GMT  
		Size: 247.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e917e18669b95569a643f90ec97388b5ca023f665c5d54df2e25431757cc1bde`  
		Last Modified: Thu, 17 Dec 2026 14:56:09 GMT  
		Size: 892.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7366592db094883a9d0a327e908c5465edc2a228ffac39caa784787965979111`  
		Last Modified: Thu, 17 Dec 2026 15:34:47 GMT  
		Size: 50.9 MB (50930822 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f9accb25c078a9a02d0dae8b3f856010ea500f2b0f1e5ce0fb4898363147a976`  
		Last Modified: Thu, 17 Dec 2026 15:34:47 GMT  
		Size: 17.0 MB (16996908 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e34b55320c4182f3a83c2edf979f89dddcadeb3a632c22ee49c3cab9602c405f`  
		Last Modified: Thu, 17 Dec 2026 15:34:46 GMT  
		Size: 575.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:335b67b3e737627ffd2659829595dbb6a53d797033152cf9ba24107a715eea57`  
		Last Modified: Thu, 17 Dec 2026 15:34:46 GMT  
		Size: 905.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9575f6943a39a53ede412f14931eb51c42fe81c4eaf73f621a0207b647204322`  
		Last Modified: Thu, 17 Dec 2026 15:34:47 GMT  
		Size: 316.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d32ed53d25622f2dfd6046ca145ce47017e9c6f53a3ac2a97c2b927fb626499c`  
		Last Modified: Thu, 17 Dec 2026 15:34:47 GMT  
		Size: 139.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:37c979dc2254dcae008bb6d71f84876ebff9eabb0316a3c31de68bf1b2b0ae29`  
		Last Modified: Thu, 17 Dec 2026 15:34:50 GMT  
		Size: 107.2 MB (107209244 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mediawiki:latest` - unknown; unknown

```console
$ docker pull mediawiki@sha256:2a43ae40a16c4485c1be1a695fe9cd1bb90f26c79498ed466914d8effeae8bca
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **51.7 KB (51681 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:91a270ceec79e7029e8481b38fbc6ce68089d0799880c302fcd7d4141a5e6df5`

```dockerfile
```

-	Layers:
	-	`sha256:43c9a894d691aa3bf75f7816120f39cf5d3e522ca4b198e508b5d91590048e6f`  
		Last Modified: Thu, 17 Dec 2026 15:34:46 GMT  
		Size: 51.7 KB (51681 bytes)  
		MIME: application/vnd.in-toto+json

### `mediawiki:latest` - linux; arm variant v7

```console
$ docker pull mediawiki@sha256:45531c1274d33d5acedaab2990d3112ffc88aeebd889d99e772a95dfc9210150
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **310.4 MB (310354820 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5f4d30f8e84db513f3350ec58e773e95d23af8fffd88eac37c74b6d954fcd9a4`
-	Entrypoint: `["docker-php-entrypoint"]`
-	Default Command: `["apache2-foreground"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:46:17 GMT
RUN set -eux; 	{ 		echo 'Package: php*'; 		echo 'Pin: release *'; 		echo 'Pin-Priority: -1'; 	} > /etc/apt/preferences.d/no-debian-php # buildkit
# Sat, 19 Dec 2026 02:46:38 GMT
ENV PHPIZE_DEPS=autoconf 		dpkg-dev 		file 		g++ 		gcc 		libc-dev 		make 		pkgconf 		re2c
# Sat, 19 Dec 2026 02:46:38 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		$PHPIZE_DEPS 		ca-certificates 		curl 		xz-utils 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 02:46:38 GMT
ENV PHP_INI_DIR=/usr/local/etc/php
# Sat, 19 Dec 2026 02:46:38 GMT
RUN set -eux; 	mkdir -p "$PHP_INI_DIR/conf.d"; 	[ ! -d /var/www/html ]; 	mkdir -p /var/www/html; 	chown www-data:www-data /var/www/html; 	chmod 1777 /var/www/html # buildkit
# Sat, 19 Dec 2026 02:46:38 GMT
ENV APACHE_CONFDIR=/etc/apache2
# Sat, 19 Dec 2026 02:46:38 GMT
ENV APACHE_ENVVARS=/etc/apache2/envvars
# Sat, 19 Dec 2026 02:46:46 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends apache2; 	apt-get dist-clean; 		sed -ri 's/^export ([^=]+)=(.*)$/: ${\1:=\2}\nexport \1/' "$APACHE_ENVVARS"; 		. "$APACHE_ENVVARS"; 	for dir in 		"$APACHE_LOCK_DIR" 		"$APACHE_RUN_DIR" 		"$APACHE_LOG_DIR" 		"$APACHE_RUN_DIR/socks" 	; do 		rm -rvf "$dir"; 		mkdir -p "$dir"; 		chown "$APACHE_RUN_USER:$APACHE_RUN_GROUP" "$dir"; 		chmod 1777 "$dir"; 	done; 		rm -rvf /var/www/html/*; 		ln -sfT /dev/stderr "$APACHE_LOG_DIR/error.log"; 	ln -sfT /dev/stdout "$APACHE_LOG_DIR/access.log"; 	ln -sfT /dev/stdout "$APACHE_LOG_DIR/other_vhosts_access.log"; 	chown -R --no-dereference "$APACHE_RUN_USER:$APACHE_RUN_GROUP" "$APACHE_LOG_DIR" # buildkit
# Sat, 19 Dec 2026 02:46:46 GMT
RUN a2dismod mpm_event && a2enmod mpm_prefork # buildkit
# Sat, 19 Dec 2026 02:46:46 GMT
RUN { 		echo '<FilesMatch \.php$>'; 		echo '\tSetHandler application/x-httpd-php'; 		echo '</FilesMatch>'; 		echo; 		echo 'DirectoryIndex disabled'; 		echo 'DirectoryIndex index.php index.html'; 		echo; 		echo '<Directory /var/www/>'; 		echo '\tOptions -Indexes'; 		echo '\tAllowOverride All'; 		echo '</Directory>'; 	} | tee "$APACHE_CONFDIR/conf-available/docker-php.conf" 	&& a2enconf docker-php # buildkit
# Sat, 19 Dec 2026 02:46:46 GMT
ENV PHP_CFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Sat, 19 Dec 2026 02:46:46 GMT
ENV PHP_CPPFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Sat, 19 Dec 2026 02:46:46 GMT
ENV PHP_LDFLAGS=-Wl,-O1 -pie
# Sat, 19 Dec 2026 02:46:46 GMT
ENV GPG_KEYS=1198C0117593497A5EC5C199286AF1F9897469DC C28D937575603EB4ABB725861C0779DC5C0A9DE4 AFD8691FDAEDF03BDF6E460563F15A9B715376CA
# Sat, 19 Dec 2026 02:46:46 GMT
ENV PHP_VERSION=8.3.38
# Sat, 19 Dec 2026 02:46:46 GMT
ENV PHP_URL=https://www.php.net/distributions/php-8.3.38.tar.xz PHP_ASC_URL=https://www.php.net/distributions/php-8.3.38.tar.xz.asc
# Sat, 19 Dec 2026 02:46:46 GMT
ENV PHP_SHA256=c66ae4a604629c44af9a702a60961053cbc989c3b1796c5d8f525a5a8f0ea415
# Sat, 19 Dec 2026 02:46:57 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends gnupg; 	apt-get dist-clean; 		mkdir -p /usr/src; 	cd /usr/src; 		curl -fsSL -o php.tar.xz "$PHP_URL"; 		if [ -n "$PHP_SHA256" ]; then 		echo "$PHP_SHA256 *php.tar.xz" | sha256sum -c -; 	fi; 		curl -fsSL -o php.tar.xz.asc "$PHP_ASC_URL"; 	export GNUPGHOME="$(mktemp -d)"; 	for key in $GPG_KEYS; do 		gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	done; 	gpg --batch --verify php.tar.xz.asc php.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false # buildkit
# Sat, 19 Dec 2026 02:46:57 GMT
COPY docker-php-source /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:49:40 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		apache2-dev 		libargon2-dev 		libcurl4-openssl-dev 		libonig-dev 		libreadline-dev 		libsodium-dev 		libsqlite3-dev 		libssl-dev 		libxml2-dev 		zlib1g-dev 	; 		export 		CFLAGS="$PHP_CFLAGS" 		CPPFLAGS="$PHP_CPPFLAGS" 		LDFLAGS="$PHP_LDFLAGS" 		PHP_BUILD_PROVIDER='https://github.com/docker-library/php' 		PHP_UNAME='Linux - Docker' 	; 	docker-php-source extract; 	cd /usr/src/php; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	debMultiarch="$(dpkg-architecture --query DEB_BUILD_MULTIARCH)"; 	if [ ! -d /usr/include/curl ]; then 		ln -sT "/usr/include/$debMultiarch/curl" /usr/local/include/curl; 	fi; 	case "$gnuArch" in 		'i686-linux-'*) 			export 				CFLAGS="$CFLAGS -msse2 -mfpmath=sse" 				CPPFLAGS="$CPPFLAGS -msse2 -mfpmath=sse" 			; 			;; 	esac; 	test "$PHP_INI_DIR" != "${PHP_INI_DIR%/php}"; 	./configure 		--build="$gnuArch" 		--sysconfdir="${PHP_INI_DIR%/php}" 		--with-config-file-path="$PHP_INI_DIR" 		--with-config-file-scan-dir="$PHP_INI_DIR/conf.d" 				--enable-option-checking=fatal 				--with-mhash 				--with-pic 				--enable-mbstring 		--enable-mysqlnd 		--with-password-argon2 		--with-sodium=shared 		--with-pdo-sqlite=/usr 		--with-sqlite3=/usr 				--with-curl 		--with-iconv 		--with-openssl 		--with-readline 		--with-zlib 				--disable-phpdbg 				--with-pear 				--with-libdir="lib/$debMultiarch" 				--disable-cgi 				--with-apxs2 	; 	make -j "$(nproc)"; 	find -type f -name '*.a' -delete; 	make install; 	find 		/usr/local 		-type f 		-perm '/0111' 		-exec sh -euxc ' 			strip --strip-all "$@" || : 		' -- '{}' + 	; 	make clean; 		cp -v php.ini-* "$PHP_INI_DIR/"; 		cd /; 	docker-php-source delete; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -rt dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		pecl update-channels; 	rm -rf /tmp/pear ~/.pearrc; 		php --version # buildkit
# Sat, 19 Dec 2026 02:49:41 GMT
COPY docker-php-ext-* docker-php-entrypoint /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:49:41 GMT
RUN docker-php-ext-enable opcache # buildkit
# Sat, 19 Dec 2026 02:49:41 GMT
RUN docker-php-ext-enable sodium # buildkit
# Sat, 19 Dec 2026 02:49:41 GMT
ENTRYPOINT ["docker-php-entrypoint"]
# Sat, 19 Dec 2026 02:49:41 GMT
STOPSIGNAL SIGWINCH
# Sat, 19 Dec 2026 02:49:41 GMT
COPY apache2-foreground /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:49:41 GMT
WORKDIR /var/www/html
# Sat, 19 Dec 2026 02:49:41 GMT
EXPOSE map[80/tcp:{}]
# Sat, 19 Dec 2026 02:49:41 GMT
CMD ["apache2-foreground"]
# Sat, 19 Dec 2026 04:35:43 GMT
RUN set -eux; 		apt-get update; 	apt-get install -y --no-install-recommends 		git 		librsvg2-bin 		imagemagick 		python3 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 04:36:51 GMT
RUN set -eux; 	export DEBIAN_FRONTEND="noninteractive"; 		savedAptMark="$(apt-mark showmanual)"; 		apt-get update; 	apt-get install -y --no-install-recommends 		libicu-dev 		libonig-dev 		liblua5.1-0-dev 		libtool 		unzip 	; 		docker-php-ext-install -j "$(nproc)" 		calendar 		intl 		mbstring 		mysqli 		opcache 	; 		curl -fsSL https://github.com/php/pie/releases/download/1.6.1/pie.phar -o /tmp/pie.phar; 	echo 'e99400532e25cd3b65cb7b6688df93c9296a689f01bb0a4471869a3cbbac83ba /tmp/pie.phar' | sha256sum -c -; 		php /tmp/pie.phar install --no-cache 		apcu/apcu:5.1.28 		wikimedia/luasandbox:4.1.4; 	rm -f /tmp/pie.phar; 	docker-php-ext-enable 		apcu 		luasandbox 	; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	ldd "$(php -r 'echo ini_get("extension_dir");')"/*.so 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -rt apt-mark manual; 		apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 04:36:51 GMT
RUN set -eux; 	a2enmod rewrite; 	{ 		echo "<Directory /var/www/html>"; 		echo "  RewriteEngine On"; 		echo "  RewriteCond %{REQUEST_FILENAME} !-f"; 		echo "  RewriteCond %{REQUEST_FILENAME} !-d"; 		echo "  RewriteRule ^ %{DOCUMENT_ROOT}/index.php [L]"; 		echo "</Directory>"; 	} > "$APACHE_CONFDIR/conf-available/short-url.conf"; 	a2enconf short-url # buildkit
# Sat, 19 Dec 2026 04:36:51 GMT
RUN sed -i "s/<\/VirtualHost>/\tAllowEncodedSlashes NoDecode\n<\/VirtualHost>/" "$APACHE_CONFDIR/sites-available/000-default.conf" # buildkit
# Sat, 19 Dec 2026 04:36:51 GMT
RUN { 		echo 'opcache.memory_consumption=128'; 		echo 'opcache.interned_strings_buffer=8'; 		echo 'opcache.max_accelerated_files=4000'; 		echo 'opcache.revalidate_freq=60'; 	} > /usr/local/etc/php/conf.d/opcache-recommended.ini # buildkit
# Sat, 19 Dec 2026 04:36:51 GMT
RUN set -eux; 	mkdir -p /var/www/data; 	chown -R www-data:www-data /var/www/data # buildkit
# Sat, 19 Dec 2026 04:37:16 GMT
ENV MEDIAWIKI_MAJOR_VERSION=1.47
# Sat, 19 Dec 2026 04:37:16 GMT
ENV MEDIAWIKI_VERSION=1.47.1
# Sat, 19 Dec 2026 04:37:16 GMT
RUN set -eux; 	fetchDeps=" 		gnupg 		dirmngr 	"; 	apt-get update; 	apt-get install -y --no-install-recommends $fetchDeps; 		curl -fSL "https://releases.wikimedia.org/mediawiki/${MEDIAWIKI_MAJOR_VERSION}/mediawiki-${MEDIAWIKI_VERSION}.tar.gz" -o mediawiki.tar.gz; 	curl -fSL "https://releases.wikimedia.org/mediawiki/${MEDIAWIKI_MAJOR_VERSION}/mediawiki-${MEDIAWIKI_VERSION}.tar.gz.sig" -o mediawiki.tar.gz.sig; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 		D7D6767D135A514BEB86E9BA75682B08E8A3FEC4 		441276E9CCD15F44F6D97D18C119E1A64D70938E 		F7F780D82EBFB8A56556E7EE82403E59F9F8CD79 		1D98867E82982C8FE0ABC25F9B69B3109D3BB7B0 		E059C034E7A430583C252F4AA8F734246D73B586 		28F0A2111D0356C957F216D37633A61EAF85FFF4 		7759DE19A22260232F251342FC4D45E75D14112B 		F64EBF5F20996AB514F198A873F146FECF9D333C 		8BDE2BFEFA6A7C45C3DE3938752BB44798547827 	; 	gpg --batch --verify mediawiki.tar.gz.sig mediawiki.tar.gz; 	tar -x --strip-components=1 -f mediawiki.tar.gz; 	gpgconf --kill all; 	rm -r "$GNUPGHOME" mediawiki.tar.gz.sig mediawiki.tar.gz; 	chown -R www-data:www-data extensions skins cache images; 		apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false $fetchDeps; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 04:37:16 GMT
CMD ["apache2-foreground"]
```

-	Layers:
	-	`sha256:67ddc0e63a62f9370b2107407107cd4b1bc90be9db4d27a74cd0283f1beac1d2`  
		Last Modified: Sat, 19 Dec 2026 01:15:40 GMT  
		Size: 26.3 MB (26348740 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ed62c3103aeb5f021033118da1e12cc70cf4c452bfcf4b2f84b25c0a2c1fe78a`  
		Last Modified: Sat, 19 Dec 2026 02:50:00 GMT  
		Size: 223.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:20834a1af7303832fa86df1b17d13efac1f1eb972d18f344b6f9368f8194c2c7`  
		Last Modified: Sat, 19 Dec 2026 02:50:03 GMT  
		Size: 86.2 MB (86217939 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a6d80ee6884e355e05b2d0a17279e9d3a71077639e45631e324f717ff2d65d61`  
		Last Modified: Sat, 19 Dec 2026 02:50:00 GMT  
		Size: 223.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d0e31798bc74ba9cdf2e6acaf86d4cb40badb0a0418251396eb27a8904ed35c6`  
		Last Modified: Sat, 19 Dec 2026 02:50:00 GMT  
		Size: 3.8 MB (3782569 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dc0e7fd7b98a341d1a9bc2f3a27afe5a758b763fc58c065cb1469fe2cbdb9c28`  
		Last Modified: Sat, 19 Dec 2026 02:50:01 GMT  
		Size: 429.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7a238c8dc6b28db89aa0cfc5e92b6b228046f15cb98a0a3f8ba10a16158946ee`  
		Last Modified: Sat, 19 Dec 2026 02:50:01 GMT  
		Size: 483.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:02a3f5cc65c22826061b605fad0ca58925abf278d26db9cb37172f3bb401418d`  
		Last Modified: Sat, 19 Dec 2026 02:50:02 GMT  
		Size: 12.9 MB (12866044 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9b87ae4ae5a718b44247e7719f24d5bdcc974caebdc23cc52ce8984517b691a`  
		Last Modified: Sat, 19 Dec 2026 02:50:02 GMT  
		Size: 490.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4fd04b484ffb1eefbcaae663a4b7161b168f4eea445ea8b63d18961ed503c405`  
		Last Modified: Sat, 19 Dec 2026 02:50:03 GMT  
		Size: 10.1 MB (10117441 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:843509d4df6cb0c9e0ae3c097eef5afa960f6b111612280e7e6687852b83150c`  
		Last Modified: Sat, 19 Dec 2026 02:50:04 GMT  
		Size: 2.5 KB (2461 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c2ce50cbf9ad366e8498acf408bbcebd74b3481ac39b8e19d2813bb755e5651c`  
		Last Modified: Sat, 19 Dec 2026 02:50:04 GMT  
		Size: 251.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:739f450d41f730ee64fdf03a80f24622146d6420d6292cc78611f80a89f96a9c`  
		Last Modified: Sat, 19 Dec 2026 02:50:04 GMT  
		Size: 244.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:736a00ad38fc33f786fdae908b1791c9d6629bd018804ec691e587b8ead6ff59`  
		Last Modified: Sat, 19 Dec 2026 02:50:04 GMT  
		Size: 891.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:79fde499b95bf3720b90e5ec676aa15dc90443f08f8242ad19f94443f7e84088`  
		Last Modified: Sat, 19 Dec 2026 04:37:37 GMT  
		Size: 47.1 MB (47055115 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fad9f10e85994338faac098c7fe403148b06fa32c51d92d134be5b9d57283513`  
		Last Modified: Sat, 19 Dec 2026 04:37:36 GMT  
		Size: 16.7 MB (16748854 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4052c2c1854aca0f83dde73ed02ac3f67741f31011305334ea880706ce92ad71`  
		Last Modified: Sat, 19 Dec 2026 04:37:36 GMT  
		Size: 572.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e40beede82031324c09b27592af7fb0f50224344397f0d9f7e4ccc675fbd1e25`  
		Last Modified: Sat, 19 Dec 2026 04:37:36 GMT  
		Size: 905.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:02aecdeb9e13fa9fd912d2a390a0af9fb27423762cc8d1f1811a90fc24210c6d`  
		Last Modified: Sat, 19 Dec 2026 04:37:37 GMT  
		Size: 314.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:129020c3d218baeb2b6ac1ae1ca0ce6714455368a7c6252fc94e8e26e0a9d2e9`  
		Last Modified: Sat, 19 Dec 2026 04:37:37 GMT  
		Size: 139.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4731b7cd24661628e27b9527f78d91f3d4d5632b2bc85a373addde966a8b2d2e`  
		Last Modified: Sat, 19 Dec 2026 04:37:40 GMT  
		Size: 107.2 MB (107210461 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mediawiki:latest` - unknown; unknown

```console
$ docker pull mediawiki@sha256:5fb84f2c83cb2f789aba41969916c992204482808235908e6ceb054183a10848
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **51.7 KB (51673 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:837530a8f5ff1120c8e914dede5cb56c2bd19954fbc1dab72f1f96f91be69e49`

```dockerfile
```

-	Layers:
	-	`sha256:8a955addf386d349075be6b64b61c2960c6b16a2fd49f1320df179a294f10ba0`  
		Last Modified: Sat, 19 Dec 2026 04:37:35 GMT  
		Size: 51.7 KB (51673 bytes)  
		MIME: application/vnd.in-toto+json

### `mediawiki:latest` - linux; arm64 variant v8

```console
$ docker pull mediawiki@sha256:7c15ba88b6f4c3c30113dd28f71bffd72296dbd38a45b1f6171265595db5c278
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **346.6 MB (346578422 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3815bc71bff6f9ce370f8c029b476c176cd4794f8b2f4612478f26ae410b894a`
-	Entrypoint: `["docker-php-entrypoint"]`
-	Default Command: `["apache2-foreground"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:22:59 GMT
RUN set -eux; 	{ 		echo 'Package: php*'; 		echo 'Pin: release *'; 		echo 'Pin-Priority: -1'; 	} > /etc/apt/preferences.d/no-debian-php # buildkit
# Sat, 19 Dec 2026 02:23:18 GMT
ENV PHPIZE_DEPS=autoconf 		dpkg-dev 		file 		g++ 		gcc 		libc-dev 		make 		pkgconf 		re2c
# Sat, 19 Dec 2026 02:23:18 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		$PHPIZE_DEPS 		ca-certificates 		curl 		xz-utils 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 02:23:18 GMT
ENV PHP_INI_DIR=/usr/local/etc/php
# Sat, 19 Dec 2026 02:23:18 GMT
RUN set -eux; 	mkdir -p "$PHP_INI_DIR/conf.d"; 	[ ! -d /var/www/html ]; 	mkdir -p /var/www/html; 	chown www-data:www-data /var/www/html; 	chmod 1777 /var/www/html # buildkit
# Sat, 19 Dec 2026 02:23:18 GMT
ENV APACHE_CONFDIR=/etc/apache2
# Sat, 19 Dec 2026 02:23:18 GMT
ENV APACHE_ENVVARS=/etc/apache2/envvars
# Sat, 19 Dec 2026 02:27:21 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends apache2; 	apt-get dist-clean; 		sed -ri 's/^export ([^=]+)=(.*)$/: ${\1:=\2}\nexport \1/' "$APACHE_ENVVARS"; 		. "$APACHE_ENVVARS"; 	for dir in 		"$APACHE_LOCK_DIR" 		"$APACHE_RUN_DIR" 		"$APACHE_LOG_DIR" 		"$APACHE_RUN_DIR/socks" 	; do 		rm -rvf "$dir"; 		mkdir -p "$dir"; 		chown "$APACHE_RUN_USER:$APACHE_RUN_GROUP" "$dir"; 		chmod 1777 "$dir"; 	done; 		rm -rvf /var/www/html/*; 		ln -sfT /dev/stderr "$APACHE_LOG_DIR/error.log"; 	ln -sfT /dev/stdout "$APACHE_LOG_DIR/access.log"; 	ln -sfT /dev/stdout "$APACHE_LOG_DIR/other_vhosts_access.log"; 	chown -R --no-dereference "$APACHE_RUN_USER:$APACHE_RUN_GROUP" "$APACHE_LOG_DIR" # buildkit
# Sat, 19 Dec 2026 02:27:21 GMT
RUN a2dismod mpm_event && a2enmod mpm_prefork # buildkit
# Sat, 19 Dec 2026 02:27:21 GMT
RUN { 		echo '<FilesMatch \.php$>'; 		echo '\tSetHandler application/x-httpd-php'; 		echo '</FilesMatch>'; 		echo; 		echo 'DirectoryIndex disabled'; 		echo 'DirectoryIndex index.php index.html'; 		echo; 		echo '<Directory /var/www/>'; 		echo '\tOptions -Indexes'; 		echo '\tAllowOverride All'; 		echo '</Directory>'; 	} | tee "$APACHE_CONFDIR/conf-available/docker-php.conf" 	&& a2enconf docker-php # buildkit
# Sat, 19 Dec 2026 02:27:21 GMT
ENV PHP_CFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Sat, 19 Dec 2026 02:27:21 GMT
ENV PHP_CPPFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Sat, 19 Dec 2026 02:27:21 GMT
ENV PHP_LDFLAGS=-Wl,-O1 -pie
# Sat, 19 Dec 2026 02:27:21 GMT
ENV GPG_KEYS=1198C0117593497A5EC5C199286AF1F9897469DC C28D937575603EB4ABB725861C0779DC5C0A9DE4 AFD8691FDAEDF03BDF6E460563F15A9B715376CA
# Sat, 19 Dec 2026 02:27:21 GMT
ENV PHP_VERSION=8.3.38
# Sat, 19 Dec 2026 02:27:21 GMT
ENV PHP_URL=https://www.php.net/distributions/php-8.3.38.tar.xz PHP_ASC_URL=https://www.php.net/distributions/php-8.3.38.tar.xz.asc
# Sat, 19 Dec 2026 02:27:21 GMT
ENV PHP_SHA256=c66ae4a604629c44af9a702a60961053cbc989c3b1796c5d8f525a5a8f0ea415
# Sat, 19 Dec 2026 02:27:30 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends gnupg; 	apt-get dist-clean; 		mkdir -p /usr/src; 	cd /usr/src; 		curl -fsSL -o php.tar.xz "$PHP_URL"; 		if [ -n "$PHP_SHA256" ]; then 		echo "$PHP_SHA256 *php.tar.xz" | sha256sum -c -; 	fi; 		curl -fsSL -o php.tar.xz.asc "$PHP_ASC_URL"; 	export GNUPGHOME="$(mktemp -d)"; 	for key in $GPG_KEYS; do 		gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	done; 	gpg --batch --verify php.tar.xz.asc php.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false # buildkit
# Sat, 19 Dec 2026 02:27:31 GMT
COPY docker-php-source /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:31:25 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		apache2-dev 		libargon2-dev 		libcurl4-openssl-dev 		libonig-dev 		libreadline-dev 		libsodium-dev 		libsqlite3-dev 		libssl-dev 		libxml2-dev 		zlib1g-dev 	; 		export 		CFLAGS="$PHP_CFLAGS" 		CPPFLAGS="$PHP_CPPFLAGS" 		LDFLAGS="$PHP_LDFLAGS" 		PHP_BUILD_PROVIDER='https://github.com/docker-library/php' 		PHP_UNAME='Linux - Docker' 	; 	docker-php-source extract; 	cd /usr/src/php; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	debMultiarch="$(dpkg-architecture --query DEB_BUILD_MULTIARCH)"; 	if [ ! -d /usr/include/curl ]; then 		ln -sT "/usr/include/$debMultiarch/curl" /usr/local/include/curl; 	fi; 	case "$gnuArch" in 		'i686-linux-'*) 			export 				CFLAGS="$CFLAGS -msse2 -mfpmath=sse" 				CPPFLAGS="$CPPFLAGS -msse2 -mfpmath=sse" 			; 			;; 	esac; 	test "$PHP_INI_DIR" != "${PHP_INI_DIR%/php}"; 	./configure 		--build="$gnuArch" 		--sysconfdir="${PHP_INI_DIR%/php}" 		--with-config-file-path="$PHP_INI_DIR" 		--with-config-file-scan-dir="$PHP_INI_DIR/conf.d" 				--enable-option-checking=fatal 				--with-mhash 				--with-pic 				--enable-mbstring 		--enable-mysqlnd 		--with-password-argon2 		--with-sodium=shared 		--with-pdo-sqlite=/usr 		--with-sqlite3=/usr 				--with-curl 		--with-iconv 		--with-openssl 		--with-readline 		--with-zlib 				--disable-phpdbg 				--with-pear 				--with-libdir="lib/$debMultiarch" 				--disable-cgi 				--with-apxs2 	; 	make -j "$(nproc)"; 	find -type f -name '*.a' -delete; 	make install; 	find 		/usr/local 		-type f 		-perm '/0111' 		-exec sh -euxc ' 			strip --strip-all "$@" || : 		' -- '{}' + 	; 	make clean; 		cp -v php.ini-* "$PHP_INI_DIR/"; 		cd /; 	docker-php-source delete; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -rt dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		pecl update-channels; 	rm -rf /tmp/pear ~/.pearrc; 		php --version # buildkit
# Sat, 19 Dec 2026 02:31:25 GMT
COPY docker-php-ext-* docker-php-entrypoint /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:31:25 GMT
RUN docker-php-ext-enable opcache # buildkit
# Sat, 19 Dec 2026 02:31:25 GMT
RUN docker-php-ext-enable sodium # buildkit
# Sat, 19 Dec 2026 02:31:25 GMT
ENTRYPOINT ["docker-php-entrypoint"]
# Sat, 19 Dec 2026 02:31:25 GMT
STOPSIGNAL SIGWINCH
# Sat, 19 Dec 2026 02:31:25 GMT
COPY apache2-foreground /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:31:25 GMT
WORKDIR /var/www/html
# Sat, 19 Dec 2026 02:31:25 GMT
EXPOSE map[80/tcp:{}]
# Sat, 19 Dec 2026 02:31:25 GMT
CMD ["apache2-foreground"]
# Sat, 19 Dec 2026 03:48:11 GMT
RUN set -eux; 		apt-get update; 	apt-get install -y --no-install-recommends 		git 		librsvg2-bin 		imagemagick 		python3 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:49:55 GMT
RUN set -eux; 	export DEBIAN_FRONTEND="noninteractive"; 		savedAptMark="$(apt-mark showmanual)"; 		apt-get update; 	apt-get install -y --no-install-recommends 		libicu-dev 		libonig-dev 		liblua5.1-0-dev 		libtool 		unzip 	; 		docker-php-ext-install -j "$(nproc)" 		calendar 		intl 		mbstring 		mysqli 		opcache 	; 		curl -fsSL https://github.com/php/pie/releases/download/1.6.1/pie.phar -o /tmp/pie.phar; 	echo 'e99400532e25cd3b65cb7b6688df93c9296a689f01bb0a4471869a3cbbac83ba /tmp/pie.phar' | sha256sum -c -; 		php /tmp/pie.phar install --no-cache 		apcu/apcu:5.1.28 		wikimedia/luasandbox:4.1.4; 	rm -f /tmp/pie.phar; 	docker-php-ext-enable 		apcu 		luasandbox 	; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	ldd "$(php -r 'echo ini_get("extension_dir");')"/*.so 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -rt apt-mark manual; 		apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:49:55 GMT
RUN set -eux; 	a2enmod rewrite; 	{ 		echo "<Directory /var/www/html>"; 		echo "  RewriteEngine On"; 		echo "  RewriteCond %{REQUEST_FILENAME} !-f"; 		echo "  RewriteCond %{REQUEST_FILENAME} !-d"; 		echo "  RewriteRule ^ %{DOCUMENT_ROOT}/index.php [L]"; 		echo "</Directory>"; 	} > "$APACHE_CONFDIR/conf-available/short-url.conf"; 	a2enconf short-url # buildkit
# Sat, 19 Dec 2026 03:49:55 GMT
RUN sed -i "s/<\/VirtualHost>/\tAllowEncodedSlashes NoDecode\n<\/VirtualHost>/" "$APACHE_CONFDIR/sites-available/000-default.conf" # buildkit
# Sat, 19 Dec 2026 03:49:55 GMT
RUN { 		echo 'opcache.memory_consumption=128'; 		echo 'opcache.interned_strings_buffer=8'; 		echo 'opcache.max_accelerated_files=4000'; 		echo 'opcache.revalidate_freq=60'; 	} > /usr/local/etc/php/conf.d/opcache-recommended.ini # buildkit
# Sat, 19 Dec 2026 03:49:56 GMT
RUN set -eux; 	mkdir -p /var/www/data; 	chown -R www-data:www-data /var/www/data # buildkit
# Sat, 19 Dec 2026 03:50:18 GMT
ENV MEDIAWIKI_MAJOR_VERSION=1.47
# Sat, 19 Dec 2026 03:50:18 GMT
ENV MEDIAWIKI_VERSION=1.47.1
# Sat, 19 Dec 2026 03:50:18 GMT
RUN set -eux; 	fetchDeps=" 		gnupg 		dirmngr 	"; 	apt-get update; 	apt-get install -y --no-install-recommends $fetchDeps; 		curl -fSL "https://releases.wikimedia.org/mediawiki/${MEDIAWIKI_MAJOR_VERSION}/mediawiki-${MEDIAWIKI_VERSION}.tar.gz" -o mediawiki.tar.gz; 	curl -fSL "https://releases.wikimedia.org/mediawiki/${MEDIAWIKI_MAJOR_VERSION}/mediawiki-${MEDIAWIKI_VERSION}.tar.gz.sig" -o mediawiki.tar.gz.sig; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 		D7D6767D135A514BEB86E9BA75682B08E8A3FEC4 		441276E9CCD15F44F6D97D18C119E1A64D70938E 		F7F780D82EBFB8A56556E7EE82403E59F9F8CD79 		1D98867E82982C8FE0ABC25F9B69B3109D3BB7B0 		E059C034E7A430583C252F4AA8F734246D73B586 		28F0A2111D0356C957F216D37633A61EAF85FFF4 		7759DE19A22260232F251342FC4D45E75D14112B 		F64EBF5F20996AB514F198A873F146FECF9D333C 		8BDE2BFEFA6A7C45C3DE3938752BB44798547827 	; 	gpg --batch --verify mediawiki.tar.gz.sig mediawiki.tar.gz; 	tar -x --strip-components=1 -f mediawiki.tar.gz; 	gpgconf --kill all; 	rm -r "$GNUPGHOME" mediawiki.tar.gz.sig mediawiki.tar.gz; 	chown -R www-data:www-data extensions skins cache images; 		apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false $fetchDeps; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:50:18 GMT
CMD ["apache2-foreground"]
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48053bbe806bea067eba2e81530e982d88d79e0e4f3cc99e48b6873a71ea089d`  
		Last Modified: Sat, 19 Dec 2026 02:27:05 GMT  
		Size: 225.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a6edc35878fdae0c0b90d321941dc38d7330fae7b876d445ada1f8863b9426fa`  
		Last Modified: Sat, 19 Dec 2026 02:27:09 GMT  
		Size: 110.1 MB (110139236 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:285759aead1a84745d0b81c433ff55a41b72fbe417499d6a9b4abda778af40c7`  
		Last Modified: Sat, 19 Dec 2026 02:27:05 GMT  
		Size: 225.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:975ee7c1f420aafe7d3926451c88e22a044731279688ce3f45669583e505747f`  
		Last Modified: Sat, 19 Dec 2026 02:31:38 GMT  
		Size: 4.3 MB (4338931 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e0f1a16ac0b3dcf19b0f6f7c4e37e8b2bc17e6fc38c1d181fea4aeb242d7d7bd`  
		Last Modified: Sat, 19 Dec 2026 02:31:38 GMT  
		Size: 428.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e3b5b15de2e950725289af72951beb189288977f21375c4820a9f794ab51606f`  
		Last Modified: Sat, 19 Dec 2026 02:31:38 GMT  
		Size: 481.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f220ab15d24422d546d117412e6fe9c180eb9e0a5673455b2fa8053c6d7e5bd`  
		Last Modified: Sat, 19 Dec 2026 02:31:39 GMT  
		Size: 12.9 MB (12867967 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f16c9c5258c61ec2efa436d5cc092f69aa8ac84d2e6e9dae4c4e4f280c654f3c`  
		Last Modified: Sat, 19 Dec 2026 02:31:39 GMT  
		Size: 485.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ac2af06a2e7bacd6321cdcd7d38206db8dcd3d17e552ed4793f6a054714ad474`  
		Last Modified: Sat, 19 Dec 2026 02:31:40 GMT  
		Size: 11.8 MB (11797058 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dee3cef465e9bb60f4b4855f1c02ce95e9a82dac6c7e55416de9d3458a78a3c1`  
		Last Modified: Sat, 19 Dec 2026 02:31:40 GMT  
		Size: 2.5 KB (2460 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8b9f2389f28ecfc5e5bdbd4334f90e5c128da4855c3f93fc41c1ef5d4efc6f37`  
		Last Modified: Sat, 19 Dec 2026 02:31:40 GMT  
		Size: 250.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3ce9dd487f19d97c5e7003564aeb0e39733a5df822314c20c80e703b8518b951`  
		Last Modified: Sat, 19 Dec 2026 02:31:40 GMT  
		Size: 244.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1378c986c3fce5f710be111e41de978e663dccbcf5029ee6f7ec81281277ab7b`  
		Last Modified: Sat, 19 Dec 2026 02:31:41 GMT  
		Size: 890.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a944b271c9010359faab2ee4d166e853def80a74a5ebfa14a88608f027253492`  
		Last Modified: Sat, 19 Dec 2026 03:50:39 GMT  
		Size: 52.0 MB (51959077 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fadc63a57122c262e22d8acbc549a9cf0634b04797b322c19f5172ce85678f2b`  
		Last Modified: Sat, 19 Dec 2026 03:50:38 GMT  
		Size: 18.0 MB (17975917 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:be9a86db85c431dae8338fe0ee49deb0a3c9a30dc1bccdca3a44823c7903ca41`  
		Last Modified: Sat, 19 Dec 2026 03:50:37 GMT  
		Size: 575.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:34504a7d397d52599119d2d4158ffa898ce3e560d7da01c79bae7502c763aaa8`  
		Last Modified: Sat, 19 Dec 2026 03:50:37 GMT  
		Size: 904.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ddaa2d46985609ff1a306d0edd3c04ac94eb28c03349265ed6907487f0bde86c`  
		Last Modified: Sat, 19 Dec 2026 03:50:38 GMT  
		Size: 312.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:57164a44dfb036ff748932e56f2888c9addd49c90c658e2342ac15dc1781092e`  
		Last Modified: Sat, 19 Dec 2026 03:50:39 GMT  
		Size: 138.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:976f62e074393ef3c419f870b2d56d9f7ad2f01d840592fafa1fc630e9ed5c26`  
		Last Modified: Sat, 19 Dec 2026 03:50:42 GMT  
		Size: 107.2 MB (107208296 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mediawiki:latest` - unknown; unknown

```console
$ docker pull mediawiki@sha256:17b95adbab71ac2b84c6ec1404b5bf1a569594bcaec1812ea3305c324e021c65
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **51.7 KB (51721 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7be344f7fcb0a47e93f2980a3311b4514ad95ebd3644f7cda54721c923453289`

```dockerfile
```

-	Layers:
	-	`sha256:e542f9872718213639d35dd0fd7350794599d89e1231a80ba962297cb94a8472`  
		Last Modified: Sat, 19 Dec 2026 03:50:37 GMT  
		Size: 51.7 KB (51721 bytes)  
		MIME: application/vnd.in-toto+json

### `mediawiki:latest` - linux; 386

```console
$ docker pull mediawiki@sha256:c69cec504565d21c70bcc62fdb2f4a7dfabf31a0d9d84bb90a28df7a806aa009
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **358.1 MB (358101524 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2709d0ebceb9f334162497bb7f78c9be5212945fa70da6a899acc4d8794be2d4`
-	Entrypoint: `["docker-php-entrypoint"]`
-	Default Command: `["apache2-foreground"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:13:05 GMT
RUN set -eux; 	{ 		echo 'Package: php*'; 		echo 'Pin: release *'; 		echo 'Pin-Priority: -1'; 	} > /etc/apt/preferences.d/no-debian-php # buildkit
# Sat, 19 Dec 2026 02:13:26 GMT
ENV PHPIZE_DEPS=autoconf 		dpkg-dev 		file 		g++ 		gcc 		libc-dev 		make 		pkgconf 		re2c
# Sat, 19 Dec 2026 02:13:26 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		$PHPIZE_DEPS 		ca-certificates 		curl 		xz-utils 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 02:13:26 GMT
ENV PHP_INI_DIR=/usr/local/etc/php
# Sat, 19 Dec 2026 02:13:26 GMT
RUN set -eux; 	mkdir -p "$PHP_INI_DIR/conf.d"; 	[ ! -d /var/www/html ]; 	mkdir -p /var/www/html; 	chown www-data:www-data /var/www/html; 	chmod 1777 /var/www/html # buildkit
# Sat, 19 Dec 2026 02:13:26 GMT
ENV APACHE_CONFDIR=/etc/apache2
# Sat, 19 Dec 2026 02:13:26 GMT
ENV APACHE_ENVVARS=/etc/apache2/envvars
# Sat, 19 Dec 2026 02:25:23 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends apache2; 	apt-get dist-clean; 		sed -ri 's/^export ([^=]+)=(.*)$/: ${\1:=\2}\nexport \1/' "$APACHE_ENVVARS"; 		. "$APACHE_ENVVARS"; 	for dir in 		"$APACHE_LOCK_DIR" 		"$APACHE_RUN_DIR" 		"$APACHE_LOG_DIR" 		"$APACHE_RUN_DIR/socks" 	; do 		rm -rvf "$dir"; 		mkdir -p "$dir"; 		chown "$APACHE_RUN_USER:$APACHE_RUN_GROUP" "$dir"; 		chmod 1777 "$dir"; 	done; 		rm -rvf /var/www/html/*; 		ln -sfT /dev/stderr "$APACHE_LOG_DIR/error.log"; 	ln -sfT /dev/stdout "$APACHE_LOG_DIR/access.log"; 	ln -sfT /dev/stdout "$APACHE_LOG_DIR/other_vhosts_access.log"; 	chown -R --no-dereference "$APACHE_RUN_USER:$APACHE_RUN_GROUP" "$APACHE_LOG_DIR" # buildkit
# Sat, 19 Dec 2026 02:25:23 GMT
RUN a2dismod mpm_event && a2enmod mpm_prefork # buildkit
# Sat, 19 Dec 2026 02:25:23 GMT
RUN { 		echo '<FilesMatch \.php$>'; 		echo '\tSetHandler application/x-httpd-php'; 		echo '</FilesMatch>'; 		echo; 		echo 'DirectoryIndex disabled'; 		echo 'DirectoryIndex index.php index.html'; 		echo; 		echo '<Directory /var/www/>'; 		echo '\tOptions -Indexes'; 		echo '\tAllowOverride All'; 		echo '</Directory>'; 	} | tee "$APACHE_CONFDIR/conf-available/docker-php.conf" 	&& a2enconf docker-php # buildkit
# Sat, 19 Dec 2026 02:25:23 GMT
ENV PHP_CFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Sat, 19 Dec 2026 02:25:23 GMT
ENV PHP_CPPFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Sat, 19 Dec 2026 02:25:23 GMT
ENV PHP_LDFLAGS=-Wl,-O1 -pie
# Sat, 19 Dec 2026 02:25:23 GMT
ENV GPG_KEYS=1198C0117593497A5EC5C199286AF1F9897469DC C28D937575603EB4ABB725861C0779DC5C0A9DE4 AFD8691FDAEDF03BDF6E460563F15A9B715376CA
# Sat, 19 Dec 2026 02:25:23 GMT
ENV PHP_VERSION=8.3.38
# Sat, 19 Dec 2026 02:25:23 GMT
ENV PHP_URL=https://www.php.net/distributions/php-8.3.38.tar.xz PHP_ASC_URL=https://www.php.net/distributions/php-8.3.38.tar.xz.asc
# Sat, 19 Dec 2026 02:25:23 GMT
ENV PHP_SHA256=c66ae4a604629c44af9a702a60961053cbc989c3b1796c5d8f525a5a8f0ea415
# Sat, 19 Dec 2026 02:25:33 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends gnupg; 	apt-get dist-clean; 		mkdir -p /usr/src; 	cd /usr/src; 		curl -fsSL -o php.tar.xz "$PHP_URL"; 		if [ -n "$PHP_SHA256" ]; then 		echo "$PHP_SHA256 *php.tar.xz" | sha256sum -c -; 	fi; 		curl -fsSL -o php.tar.xz.asc "$PHP_ASC_URL"; 	export GNUPGHOME="$(mktemp -d)"; 	for key in $GPG_KEYS; do 		gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	done; 	gpg --batch --verify php.tar.xz.asc php.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false # buildkit
# Sat, 19 Dec 2026 02:25:33 GMT
COPY docker-php-source /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:28:37 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		apache2-dev 		libargon2-dev 		libcurl4-openssl-dev 		libonig-dev 		libreadline-dev 		libsodium-dev 		libsqlite3-dev 		libssl-dev 		libxml2-dev 		zlib1g-dev 	; 		export 		CFLAGS="$PHP_CFLAGS" 		CPPFLAGS="$PHP_CPPFLAGS" 		LDFLAGS="$PHP_LDFLAGS" 		PHP_BUILD_PROVIDER='https://github.com/docker-library/php' 		PHP_UNAME='Linux - Docker' 	; 	docker-php-source extract; 	cd /usr/src/php; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	debMultiarch="$(dpkg-architecture --query DEB_BUILD_MULTIARCH)"; 	if [ ! -d /usr/include/curl ]; then 		ln -sT "/usr/include/$debMultiarch/curl" /usr/local/include/curl; 	fi; 	case "$gnuArch" in 		'i686-linux-'*) 			export 				CFLAGS="$CFLAGS -msse2 -mfpmath=sse" 				CPPFLAGS="$CPPFLAGS -msse2 -mfpmath=sse" 			; 			;; 	esac; 	test "$PHP_INI_DIR" != "${PHP_INI_DIR%/php}"; 	./configure 		--build="$gnuArch" 		--sysconfdir="${PHP_INI_DIR%/php}" 		--with-config-file-path="$PHP_INI_DIR" 		--with-config-file-scan-dir="$PHP_INI_DIR/conf.d" 				--enable-option-checking=fatal 				--with-mhash 				--with-pic 				--enable-mbstring 		--enable-mysqlnd 		--with-password-argon2 		--with-sodium=shared 		--with-pdo-sqlite=/usr 		--with-sqlite3=/usr 				--with-curl 		--with-iconv 		--with-openssl 		--with-readline 		--with-zlib 				--disable-phpdbg 				--with-pear 				--with-libdir="lib/$debMultiarch" 				--disable-cgi 				--with-apxs2 	; 	make -j "$(nproc)"; 	find -type f -name '*.a' -delete; 	make install; 	find 		/usr/local 		-type f 		-perm '/0111' 		-exec sh -euxc ' 			strip --strip-all "$@" || : 		' -- '{}' + 	; 	make clean; 		cp -v php.ini-* "$PHP_INI_DIR/"; 		cd /; 	docker-php-source delete; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -rt dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		pecl update-channels; 	rm -rf /tmp/pear ~/.pearrc; 		php --version # buildkit
# Sat, 19 Dec 2026 02:28:37 GMT
COPY docker-php-ext-* docker-php-entrypoint /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:28:37 GMT
RUN docker-php-ext-enable opcache # buildkit
# Sat, 19 Dec 2026 02:28:38 GMT
RUN docker-php-ext-enable sodium # buildkit
# Sat, 19 Dec 2026 02:28:38 GMT
ENTRYPOINT ["docker-php-entrypoint"]
# Sat, 19 Dec 2026 02:28:38 GMT
STOPSIGNAL SIGWINCH
# Sat, 19 Dec 2026 02:28:38 GMT
COPY apache2-foreground /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:28:38 GMT
WORKDIR /var/www/html
# Sat, 19 Dec 2026 02:28:38 GMT
EXPOSE map[80/tcp:{}]
# Sat, 19 Dec 2026 02:28:38 GMT
CMD ["apache2-foreground"]
# Sat, 19 Dec 2026 03:33:25 GMT
RUN set -eux; 		apt-get update; 	apt-get install -y --no-install-recommends 		git 		librsvg2-bin 		imagemagick 		python3 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:34:29 GMT
RUN set -eux; 	export DEBIAN_FRONTEND="noninteractive"; 		savedAptMark="$(apt-mark showmanual)"; 		apt-get update; 	apt-get install -y --no-install-recommends 		libicu-dev 		libonig-dev 		liblua5.1-0-dev 		libtool 		unzip 	; 		docker-php-ext-install -j "$(nproc)" 		calendar 		intl 		mbstring 		mysqli 		opcache 	; 		curl -fsSL https://github.com/php/pie/releases/download/1.6.1/pie.phar -o /tmp/pie.phar; 	echo 'e99400532e25cd3b65cb7b6688df93c9296a689f01bb0a4471869a3cbbac83ba /tmp/pie.phar' | sha256sum -c -; 		php /tmp/pie.phar install --no-cache 		apcu/apcu:5.1.28 		wikimedia/luasandbox:4.1.4; 	rm -f /tmp/pie.phar; 	docker-php-ext-enable 		apcu 		luasandbox 	; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	ldd "$(php -r 'echo ini_get("extension_dir");')"/*.so 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -rt apt-mark manual; 		apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:34:29 GMT
RUN set -eux; 	a2enmod rewrite; 	{ 		echo "<Directory /var/www/html>"; 		echo "  RewriteEngine On"; 		echo "  RewriteCond %{REQUEST_FILENAME} !-f"; 		echo "  RewriteCond %{REQUEST_FILENAME} !-d"; 		echo "  RewriteRule ^ %{DOCUMENT_ROOT}/index.php [L]"; 		echo "</Directory>"; 	} > "$APACHE_CONFDIR/conf-available/short-url.conf"; 	a2enconf short-url # buildkit
# Sat, 19 Dec 2026 03:34:29 GMT
RUN sed -i "s/<\/VirtualHost>/\tAllowEncodedSlashes NoDecode\n<\/VirtualHost>/" "$APACHE_CONFDIR/sites-available/000-default.conf" # buildkit
# Sat, 19 Dec 2026 03:34:29 GMT
RUN { 		echo 'opcache.memory_consumption=128'; 		echo 'opcache.interned_strings_buffer=8'; 		echo 'opcache.max_accelerated_files=4000'; 		echo 'opcache.revalidate_freq=60'; 	} > /usr/local/etc/php/conf.d/opcache-recommended.ini # buildkit
# Sat, 19 Dec 2026 03:34:29 GMT
RUN set -eux; 	mkdir -p /var/www/data; 	chown -R www-data:www-data /var/www/data # buildkit
# Sat, 19 Dec 2026 03:34:51 GMT
ENV MEDIAWIKI_MAJOR_VERSION=1.47
# Sat, 19 Dec 2026 03:34:51 GMT
ENV MEDIAWIKI_VERSION=1.47.1
# Sat, 19 Dec 2026 03:34:51 GMT
RUN set -eux; 	fetchDeps=" 		gnupg 		dirmngr 	"; 	apt-get update; 	apt-get install -y --no-install-recommends $fetchDeps; 		curl -fSL "https://releases.wikimedia.org/mediawiki/${MEDIAWIKI_MAJOR_VERSION}/mediawiki-${MEDIAWIKI_VERSION}.tar.gz" -o mediawiki.tar.gz; 	curl -fSL "https://releases.wikimedia.org/mediawiki/${MEDIAWIKI_MAJOR_VERSION}/mediawiki-${MEDIAWIKI_VERSION}.tar.gz.sig" -o mediawiki.tar.gz.sig; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 		D7D6767D135A514BEB86E9BA75682B08E8A3FEC4 		441276E9CCD15F44F6D97D18C119E1A64D70938E 		F7F780D82EBFB8A56556E7EE82403E59F9F8CD79 		1D98867E82982C8FE0ABC25F9B69B3109D3BB7B0 		E059C034E7A430583C252F4AA8F734246D73B586 		28F0A2111D0356C957F216D37633A61EAF85FFF4 		7759DE19A22260232F251342FC4D45E75D14112B 		F64EBF5F20996AB514F198A873F146FECF9D333C 		8BDE2BFEFA6A7C45C3DE3938752BB44798547827 	; 	gpg --batch --verify mediawiki.tar.gz.sig mediawiki.tar.gz; 	tar -x --strip-components=1 -f mediawiki.tar.gz; 	gpgconf --kill all; 	rm -r "$GNUPGHOME" mediawiki.tar.gz.sig mediawiki.tar.gz; 	chown -R www-data:www-data extensions skins cache images; 		apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false $fetchDeps; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:34:51 GMT
CMD ["apache2-foreground"]
```

-	Layers:
	-	`sha256:fa3b425bceec8c30f26c22d8a5db7c56ee56338a3482a586601cac5c53df26c6`  
		Last Modified: Sat, 19 Dec 2026 01:16:48 GMT  
		Size: 31.4 MB (31445065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:db03e9f998777426e34789d5855e141d63757d6a6d3ffb7cbddd03eb8819c670`  
		Last Modified: Sat, 19 Dec 2026 02:17:25 GMT  
		Size: 225.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aa263c3f70cdb4f95df0a058d97b44b078d118336de331f460e73f10a9817f4f`  
		Last Modified: Sat, 19 Dec 2026 02:17:28 GMT  
		Size: 116.1 MB (116099333 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ef378ff57d96385e63ae8170830711ad73bbac0c176f7a06e97d27f87e020c22`  
		Last Modified: Sat, 19 Dec 2026 02:17:25 GMT  
		Size: 222.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7b167c9aff3bec6d18779abce1d8983c293b9237bac23eaa50aa1416cebac62a`  
		Last Modified: Sat, 19 Dec 2026 02:28:51 GMT  
		Size: 4.5 MB (4498627 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:76e1f51395a8f09dd03891f9ff934701e0369291c2719d59c2996c3ddc125174`  
		Last Modified: Sat, 19 Dec 2026 02:28:50 GMT  
		Size: 434.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a108185098a853b8eba4c034e54072a5f67eca10c2246270066ec8ccc240ed02`  
		Last Modified: Sat, 19 Dec 2026 02:28:50 GMT  
		Size: 485.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d4b47b9fc40ba3113297d223bd3c0da07ecfee95861ecd41e60b6682b6f51172`  
		Last Modified: Sat, 19 Dec 2026 02:28:51 GMT  
		Size: 12.9 MB (12867491 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:420075c5fb19d53d59d3f8ccd88df2743654801d79b8382472560e109d9dafac`  
		Last Modified: Sat, 19 Dec 2026 02:28:52 GMT  
		Size: 486.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8d561caa571bda712bd7986a419d2c9d2de779ea3d40609357c7a467eecadf29`  
		Last Modified: Sat, 19 Dec 2026 02:28:52 GMT  
		Size: 12.1 MB (12062278 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b557a6f969c5105cf09f2a3dd0add97320ef05e82f0e3dd4bf2248d37d696079`  
		Last Modified: Sat, 19 Dec 2026 02:28:52 GMT  
		Size: 2.5 KB (2460 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7778b423044016960fa1b443c319733e3f690dd4128d0a69ab418bee0c66acde`  
		Last Modified: Sat, 19 Dec 2026 02:28:52 GMT  
		Size: 250.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c7038fb9b92fb64ab2d8a6ff6545511b5ad6bfad690786c237bb68ef6ce32b6b`  
		Last Modified: Sat, 19 Dec 2026 02:28:53 GMT  
		Size: 245.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7aa4fa13b8e80a4ec1177c7e3d4f62b2b7824a2c56a4e4a8ceb454cd2ac1bf87`  
		Last Modified: Sat, 19 Dec 2026 02:28:53 GMT  
		Size: 890.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e83eaf4fde22c1431f5964c88a1e5418529dcf7d1ca17728af29733d535a7884`  
		Last Modified: Sat, 19 Dec 2026 03:35:10 GMT  
		Size: 55.9 MB (55938285 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:13626898f52f9b27d369401b238576b278e1b3efa9928db1b687b5e7592c0f7a`  
		Last Modified: Sat, 19 Dec 2026 03:35:09 GMT  
		Size: 18.0 MB (17974064 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3e2ad8c5a63f41d82b07204a09cb13aced5248589730d526e4ff110130c76991`  
		Last Modified: Sat, 19 Dec 2026 03:35:08 GMT  
		Size: 579.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5d38f66ce974e33e92638b25692b5923d93309328e99f9d2c356bccef24cb561`  
		Last Modified: Sat, 19 Dec 2026 03:35:08 GMT  
		Size: 904.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:178258ac0b6dd3d17536a98094f6d2775f7251c30ca3549cde911b21a812d12a`  
		Last Modified: Sat, 19 Dec 2026 03:35:09 GMT  
		Size: 313.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:642ed99442864e402b8aa54ea973f33d4eebba8808577d20f5adda8f6c5a6407`  
		Last Modified: Sat, 19 Dec 2026 03:35:10 GMT  
		Size: 138.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0cd16698b5e86929726994f944323353e67eea010c9c45b09cdfe0999dfc74cd`  
		Last Modified: Sat, 19 Dec 2026 03:35:13 GMT  
		Size: 107.2 MB (107208718 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mediawiki:latest` - unknown; unknown

```console
$ docker pull mediawiki@sha256:e9a845d499d33441f87b756d01a721db7a2ece9e0d273d567a513a08fb870433
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **51.5 KB (51466 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f825f73a26abda7c6d6ee28f8d1d4a15c31dcce89e01c27156e452b1bee11d03`

```dockerfile
```

-	Layers:
	-	`sha256:dcd94c0a2a57c5fbdc6ea356531cd89a36b297fb3303d9481d01feec9789b584`  
		Last Modified: Sat, 19 Dec 2026 03:35:08 GMT  
		Size: 51.5 KB (51466 bytes)  
		MIME: application/vnd.in-toto+json

### `mediawiki:latest` - linux; ppc64le

```console
$ docker pull mediawiki@sha256:e663d3e0fef3b03dc0118a3dee143a80806f4582176f9a0d7e0de620c2a4ea5b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **367.5 MB (367478446 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:577e5809f9ede1719a6be7edad094dd8f6481d2a39da1c7414befc94d09a4643`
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
ENV GPG_KEYS=1198C0117593497A5EC5C199286AF1F9897469DC C28D937575603EB4ABB725861C0779DC5C0A9DE4 AFD8691FDAEDF03BDF6E460563F15A9B715376CA
# Thu, 17 Dec 2026 14:41:09 GMT
ENV PHP_VERSION=8.3.38
# Thu, 17 Dec 2026 14:41:09 GMT
ENV PHP_URL=https://www.php.net/distributions/php-8.3.38.tar.xz PHP_ASC_URL=https://www.php.net/distributions/php-8.3.38.tar.xz.asc
# Thu, 17 Dec 2026 14:41:09 GMT
ENV PHP_SHA256=c66ae4a604629c44af9a702a60961053cbc989c3b1796c5d8f525a5a8f0ea415
# Thu, 17 Dec 2026 17:28:20 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends gnupg; 	apt-get dist-clean; 		mkdir -p /usr/src; 	cd /usr/src; 		curl -fsSL -o php.tar.xz "$PHP_URL"; 		if [ -n "$PHP_SHA256" ]; then 		echo "$PHP_SHA256 *php.tar.xz" | sha256sum -c -; 	fi; 		curl -fsSL -o php.tar.xz.asc "$PHP_ASC_URL"; 	export GNUPGHOME="$(mktemp -d)"; 	for key in $GPG_KEYS; do 		gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	done; 	gpg --batch --verify php.tar.xz.asc php.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false # buildkit
# Thu, 17 Dec 2026 17:28:21 GMT
COPY docker-php-source /usr/local/bin/ # buildkit
# Thu, 17 Dec 2026 17:34:19 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		apache2-dev 		libargon2-dev 		libcurl4-openssl-dev 		libonig-dev 		libreadline-dev 		libsodium-dev 		libsqlite3-dev 		libssl-dev 		libxml2-dev 		zlib1g-dev 	; 		export 		CFLAGS="$PHP_CFLAGS" 		CPPFLAGS="$PHP_CPPFLAGS" 		LDFLAGS="$PHP_LDFLAGS" 		PHP_BUILD_PROVIDER='https://github.com/docker-library/php' 		PHP_UNAME='Linux - Docker' 	; 	docker-php-source extract; 	cd /usr/src/php; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	debMultiarch="$(dpkg-architecture --query DEB_BUILD_MULTIARCH)"; 	if [ ! -d /usr/include/curl ]; then 		ln -sT "/usr/include/$debMultiarch/curl" /usr/local/include/curl; 	fi; 	case "$gnuArch" in 		'i686-linux-'*) 			export 				CFLAGS="$CFLAGS -msse2 -mfpmath=sse" 				CPPFLAGS="$CPPFLAGS -msse2 -mfpmath=sse" 			; 			;; 	esac; 	test "$PHP_INI_DIR" != "${PHP_INI_DIR%/php}"; 	./configure 		--build="$gnuArch" 		--sysconfdir="${PHP_INI_DIR%/php}" 		--with-config-file-path="$PHP_INI_DIR" 		--with-config-file-scan-dir="$PHP_INI_DIR/conf.d" 				--enable-option-checking=fatal 				--with-mhash 				--with-pic 				--enable-mbstring 		--enable-mysqlnd 		--with-password-argon2 		--with-sodium=shared 		--with-pdo-sqlite=/usr 		--with-sqlite3=/usr 				--with-curl 		--with-iconv 		--with-openssl 		--with-readline 		--with-zlib 				--disable-phpdbg 				--with-pear 				--with-libdir="lib/$debMultiarch" 				--disable-cgi 				--with-apxs2 	; 	make -j "$(nproc)"; 	find -type f -name '*.a' -delete; 	make install; 	find 		/usr/local 		-type f 		-perm '/0111' 		-exec sh -euxc ' 			strip --strip-all "$@" || : 		' -- '{}' + 	; 	make clean; 		cp -v php.ini-* "$PHP_INI_DIR/"; 		cd /; 	docker-php-source delete; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -rt dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		pecl update-channels; 	rm -rf /tmp/pear ~/.pearrc; 		php --version # buildkit
# Thu, 17 Dec 2026 17:34:20 GMT
COPY docker-php-ext-* docker-php-entrypoint /usr/local/bin/ # buildkit
# Thu, 17 Dec 2026 17:34:21 GMT
RUN docker-php-ext-enable opcache # buildkit
# Thu, 17 Dec 2026 17:34:22 GMT
RUN docker-php-ext-enable sodium # buildkit
# Thu, 17 Dec 2026 17:34:22 GMT
ENTRYPOINT ["docker-php-entrypoint"]
# Thu, 17 Dec 2026 17:34:22 GMT
STOPSIGNAL SIGWINCH
# Thu, 17 Dec 2026 17:34:22 GMT
COPY apache2-foreground /usr/local/bin/ # buildkit
# Thu, 17 Dec 2026 17:34:22 GMT
WORKDIR /var/www/html
# Thu, 17 Dec 2026 17:34:22 GMT
EXPOSE map[80/tcp:{}]
# Thu, 17 Dec 2026 17:34:22 GMT
CMD ["apache2-foreground"]
# Thu, 17 Dec 2026 21:00:02 GMT
RUN set -eux; 		apt-get update; 	apt-get install -y --no-install-recommends 		git 		librsvg2-bin 		imagemagick 		python3 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 17 Dec 2026 21:02:45 GMT
RUN set -eux; 	export DEBIAN_FRONTEND="noninteractive"; 		savedAptMark="$(apt-mark showmanual)"; 		apt-get update; 	apt-get install -y --no-install-recommends 		libicu-dev 		libonig-dev 		liblua5.1-0-dev 		libtool 		unzip 	; 		docker-php-ext-install -j "$(nproc)" 		calendar 		intl 		mbstring 		mysqli 		opcache 	; 		curl -fsSL https://github.com/php/pie/releases/download/1.6.1/pie.phar -o /tmp/pie.phar; 	echo 'e99400532e25cd3b65cb7b6688df93c9296a689f01bb0a4471869a3cbbac83ba /tmp/pie.phar' | sha256sum -c -; 		php /tmp/pie.phar install --no-cache 		apcu/apcu:5.1.28 		wikimedia/luasandbox:4.1.4; 	rm -f /tmp/pie.phar; 	docker-php-ext-enable 		apcu 		luasandbox 	; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	ldd "$(php -r 'echo ini_get("extension_dir");')"/*.so 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -rt apt-mark manual; 		apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 17 Dec 2026 21:02:46 GMT
RUN set -eux; 	a2enmod rewrite; 	{ 		echo "<Directory /var/www/html>"; 		echo "  RewriteEngine On"; 		echo "  RewriteCond %{REQUEST_FILENAME} !-f"; 		echo "  RewriteCond %{REQUEST_FILENAME} !-d"; 		echo "  RewriteRule ^ %{DOCUMENT_ROOT}/index.php [L]"; 		echo "</Directory>"; 	} > "$APACHE_CONFDIR/conf-available/short-url.conf"; 	a2enconf short-url # buildkit
# Thu, 17 Dec 2026 21:02:46 GMT
RUN sed -i "s/<\/VirtualHost>/\tAllowEncodedSlashes NoDecode\n<\/VirtualHost>/" "$APACHE_CONFDIR/sites-available/000-default.conf" # buildkit
# Thu, 17 Dec 2026 21:02:47 GMT
RUN { 		echo 'opcache.memory_consumption=128'; 		echo 'opcache.interned_strings_buffer=8'; 		echo 'opcache.max_accelerated_files=4000'; 		echo 'opcache.revalidate_freq=60'; 	} > /usr/local/etc/php/conf.d/opcache-recommended.ini # buildkit
# Thu, 17 Dec 2026 21:02:47 GMT
RUN set -eux; 	mkdir -p /var/www/data; 	chown -R www-data:www-data /var/www/data # buildkit
# Thu, 17 Dec 2026 21:03:32 GMT
ENV MEDIAWIKI_MAJOR_VERSION=1.47
# Thu, 17 Dec 2026 21:03:32 GMT
ENV MEDIAWIKI_VERSION=1.47.1
# Thu, 17 Dec 2026 21:03:32 GMT
RUN set -eux; 	fetchDeps=" 		gnupg 		dirmngr 	"; 	apt-get update; 	apt-get install -y --no-install-recommends $fetchDeps; 		curl -fSL "https://releases.wikimedia.org/mediawiki/${MEDIAWIKI_MAJOR_VERSION}/mediawiki-${MEDIAWIKI_VERSION}.tar.gz" -o mediawiki.tar.gz; 	curl -fSL "https://releases.wikimedia.org/mediawiki/${MEDIAWIKI_MAJOR_VERSION}/mediawiki-${MEDIAWIKI_VERSION}.tar.gz.sig" -o mediawiki.tar.gz.sig; 	export GNUPGHOME="$(mktemp -d)"; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 		D7D6767D135A514BEB86E9BA75682B08E8A3FEC4 		441276E9CCD15F44F6D97D18C119E1A64D70938E 		F7F780D82EBFB8A56556E7EE82403E59F9F8CD79 		1D98867E82982C8FE0ABC25F9B69B3109D3BB7B0 		E059C034E7A430583C252F4AA8F734246D73B586 		28F0A2111D0356C957F216D37633A61EAF85FFF4 		7759DE19A22260232F251342FC4D45E75D14112B 		F64EBF5F20996AB514F198A873F146FECF9D333C 		8BDE2BFEFA6A7C45C3DE3938752BB44798547827 	; 	gpg --batch --verify mediawiki.tar.gz.sig mediawiki.tar.gz; 	tar -x --strip-components=1 -f mediawiki.tar.gz; 	gpgconf --kill all; 	rm -r "$GNUPGHOME" mediawiki.tar.gz.sig mediawiki.tar.gz; 	chown -R www-data:www-data extensions skins cache images; 		apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false $fetchDeps; 	rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 17 Dec 2026 21:03:32 GMT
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
	-	`sha256:a3b4e6aac12ea7c156e6d02b2ab7f02f3a65bc9f749b2af176bb3ba4a1a54cdd`  
		Last Modified: Thu, 17 Dec 2026 17:35:02 GMT  
		Size: 12.9 MB (12883090 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f82eaadd89f1db4a6c56cc52a58c30e0631953f101a33f331681893f7c3d2d2b`  
		Last Modified: Thu, 17 Dec 2026 17:35:01 GMT  
		Size: 485.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f5e600111c2f40be5791566be10a2cd11c224fe40a2447910466eca389986210`  
		Last Modified: Thu, 17 Dec 2026 17:35:02 GMT  
		Size: 12.6 MB (12602014 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d53ac8d8028aec9ca6a6ebe0b439c874b48652a470e0269d22b96c9be4bd400d`  
		Last Modified: Thu, 17 Dec 2026 17:35:01 GMT  
		Size: 2.5 KB (2461 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a37320eafb70039ccc7faa382cb1a1d1c73aedee3e6041eaff677212c8a2410d`  
		Last Modified: Thu, 17 Dec 2026 17:35:02 GMT  
		Size: 251.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7b18be5d3bc9ea20ccb3067e420a2fb0ab1df2c37f89bcd8144fa4206da36cd7`  
		Last Modified: Thu, 17 Dec 2026 17:35:02 GMT  
		Size: 245.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:478361b3c5fb91661521f1f8bfb92ded2a262cbef7dd6c6c812f054caf0ce705`  
		Last Modified: Thu, 17 Dec 2026 17:35:03 GMT  
		Size: 892.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9b91871df793e0d9a81ac3744a7c9bf22afec41ca79d46f5b028d2d83ccbb835`  
		Last Modified: Thu, 17 Dec 2026 21:04:22 GMT  
		Size: 58.8 MB (58778702 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8d6f14aa04c58eda3f7ea454203ddf731fdb8184eae24da96cb2de583c89b607`  
		Last Modified: Thu, 17 Dec 2026 21:04:21 GMT  
		Size: 17.9 MB (17876922 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:31fe6ef9a55d22df35f68811d9badb092f1cda5ea65f8d6865213366f36f89a5`  
		Last Modified: Thu, 17 Dec 2026 21:04:20 GMT  
		Size: 584.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fdf2d5497b292cb6c9a2dc517dee68f851ed1ad3091a63aa05d6e6fc035e43f0`  
		Last Modified: Thu, 17 Dec 2026 21:04:20 GMT  
		Size: 906.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d5f3bfee7180bb3ecfbd5ddbdcff77afbb402913165d29c8bdebc25adab02961`  
		Last Modified: Thu, 17 Dec 2026 21:04:21 GMT  
		Size: 315.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cf31ac165f56c6163403e83a9f95c924a88dc5d55bab5601b7b06b9a00f7b5ab`  
		Last Modified: Thu, 17 Dec 2026 21:04:22 GMT  
		Size: 139.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:de109473c843e702e557944b57a0557265d89219726be0327aa27fb8b4a72fee`  
		Last Modified: Thu, 17 Dec 2026 21:04:25 GMT  
		Size: 107.2 MB (107207852 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `mediawiki:latest` - unknown; unknown

```console
$ docker pull mediawiki@sha256:5e84ad4eb05ffd38ea1f8961a2ec35eccfed0de78683ce970d4cd2d142896dac
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **51.6 KB (51576 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c3422f9cf1db962b8f49dde7750ac18b7c1a72e272badb4fe201692a47be5de0`

```dockerfile
```

-	Layers:
	-	`sha256:0194b869d551bb34be6c759d25d83135190edfc22c9fc82d6e73f7a662164924`  
		Last Modified: Thu, 17 Dec 2026 21:04:20 GMT  
		Size: 51.6 KB (51576 bytes)  
		MIME: application/vnd.in-toto+json
