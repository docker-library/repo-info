## `wordpress:cli-3.0.1-php8.4`

```console
$ docker pull wordpress@sha256:583a4853bb8e40486148149051eec4b6b8ce91728feee6a8951de151449f0871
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

### `wordpress:cli-3.0.1-php8.4` - linux; amd64

```console
$ docker pull wordpress@sha256:53b329ce56292cc55765dfc1eb28e11e2a7e42446e9cd255cd26f53e09547405
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **73.7 MB (73739347 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bb8c9350d09188b37692041f24c9ab167e258db646b7f29732b61f2b23a04b67`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["wp","shell"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:48 GMT
ADD alpine-minirootfs-3.25.1-x86_64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:48 GMT
CMD ["/bin/sh"]
# Thu, 17 Dec 2026 14:48:09 GMT
ENV PHPIZE_DEPS=autoconf 		dpkg-dev dpkg 		file 		g++ 		gcc 		libc-dev 		make 		pkgconf 		re2c
# Thu, 17 Dec 2026 14:48:09 GMT
RUN apk add --no-cache 		ca-certificates 		curl 		openssl 		tar 		xz # buildkit
# Thu, 17 Dec 2026 14:48:09 GMT
RUN set -eux; 	adduser -u 82 -D -S -G www-data www-data # buildkit
# Thu, 17 Dec 2026 14:48:09 GMT
ENV PHP_INI_DIR=/usr/local/etc/php
# Thu, 17 Dec 2026 14:48:09 GMT
RUN set -eux; 	mkdir -p "$PHP_INI_DIR/conf.d"; 	[ ! -d /var/www/html ]; 	mkdir -p /var/www/html; 	chown www-data:www-data /var/www/html; 	chmod 1777 /var/www/html # buildkit
# Thu, 17 Dec 2026 14:48:09 GMT
ENV PHP_CFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Thu, 17 Dec 2026 14:48:09 GMT
ENV PHP_CPPFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Thu, 17 Dec 2026 14:48:09 GMT
ENV PHP_LDFLAGS=-Wl,-O1 -pie
# Thu, 17 Dec 2026 14:48:09 GMT
ENV GPG_KEYS=AFD8691FDAEDF03BDF6E460563F15A9B715376CA 9D7F99A0CB8F05C8A6958D6256A97AF7600A39A6 0616E93D95AF471243E26761770426E17EBBB3DD
# Thu, 17 Dec 2026 14:48:09 GMT
ENV PHP_VERSION=8.4.29
# Thu, 17 Dec 2026 14:48:09 GMT
ENV PHP_URL=https://www.php.net/distributions/php-8.4.29.tar.xz PHP_ASC_URL=https://www.php.net/distributions/php-8.4.29.tar.xz.asc
# Thu, 17 Dec 2026 14:48:09 GMT
ENV PHP_SHA256=f9b561a9990affaf48d0bec376a6b8c15c3324db0eac178b2a90a31bd285db47
# Thu, 17 Dec 2026 14:51:48 GMT
RUN set -eux; 		apk add --no-cache --virtual .fetch-deps gnupg; 		mkdir -p /usr/src; 	cd /usr/src; 		curl -fsSL -o php.tar.xz "$PHP_URL"; 		if [ -n "$PHP_SHA256" ]; then 		echo "$PHP_SHA256 *php.tar.xz" | sha256sum -c -; 	fi; 		curl -fsSL -o php.tar.xz.asc "$PHP_ASC_URL"; 	export GNUPGHOME="$(mktemp -d)"; 	for key in $GPG_KEYS; do 		gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	done; 	gpg --batch --verify php.tar.xz.asc php.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		apk del --no-network .fetch-deps # buildkit
# Thu, 17 Dec 2026 14:51:48 GMT
COPY docker-php-source /usr/local/bin/ # buildkit
# Thu, 17 Dec 2026 14:54:39 GMT
RUN set -eux; 	apk add --no-cache --virtual .build-deps 		$PHPIZE_DEPS 		argon2-dev 		coreutils 		curl-dev 		gnu-libiconv-dev 		libsodium-dev 		libxml2-dev 		linux-headers 		oniguruma-dev 		openssl-dev 		readline-dev 		sqlite-dev 	; 		rm -vf /usr/include/iconv.h; 		export 		CFLAGS="$PHP_CFLAGS" 		CPPFLAGS="$PHP_CPPFLAGS" 		LDFLAGS="$PHP_LDFLAGS" 		PHP_BUILD_PROVIDER='https://github.com/docker-library/php' 		PHP_UNAME='Linux - Docker' 	; 	docker-php-source extract; 	cd /usr/src/php; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		'i686-linux-'*) 			export 				CFLAGS="$CFLAGS -msse2 -mfpmath=sse" 				CPPFLAGS="$CPPFLAGS -msse2 -mfpmath=sse" 			; 			;; 	esac; 	test "$PHP_INI_DIR" != "${PHP_INI_DIR%/php}"; 	./configure 		--build="$gnuArch" 		--sysconfdir="${PHP_INI_DIR%/php}" 		--with-config-file-path="$PHP_INI_DIR" 		--with-config-file-scan-dir="$PHP_INI_DIR/conf.d" 				--enable-option-checking=fatal 				--with-mhash 				--with-pic 				--enable-mbstring 		--enable-mysqlnd 		--with-password-argon2 		--with-sodium=shared 		--with-pdo-sqlite=/usr 		--with-sqlite3=/usr 				--with-curl 		--with-iconv=/usr 		--with-openssl 		--with-readline 		--with-zlib 				--enable-phpdbg 		--enable-phpdbg-readline 				--with-pear 			; 	make -j "$(nproc)"; 	find -type f -name '*.a' -delete; 	make install; 	find 		/usr/local 		-type f 		-perm '/0111' 		-exec sh -euxc ' 			strip --strip-all "$@" || : 		' -- '{}' + 	; 	make clean; 		cp -v php.ini-* "$PHP_INI_DIR/"; 		cd /; 	docker-php-source delete; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-cache $runDeps; 		apk del --no-network .build-deps; 		pecl update-channels; 	rm -rf /tmp/pear ~/.pearrc; 		php --version # buildkit
# Thu, 17 Dec 2026 14:54:39 GMT
COPY docker-php-ext-* docker-php-entrypoint /usr/local/bin/ # buildkit
# Thu, 17 Dec 2026 14:54:39 GMT
RUN docker-php-ext-enable opcache # buildkit
# Thu, 17 Dec 2026 14:54:40 GMT
RUN docker-php-ext-enable sodium # buildkit
# Thu, 17 Dec 2026 14:54:40 GMT
ENTRYPOINT ["docker-php-entrypoint"]
# Thu, 17 Dec 2026 14:54:40 GMT
CMD ["php" "-a"]
# Thu, 17 Dec 2026 15:18:18 GMT
RUN apk add --no-cache 		bash 		less 		mysql-client # buildkit
# Thu, 17 Dec 2026 15:18:18 GMT
RUN set -ex; 	mkdir -p /var/www/html; 	chown -R www-data:www-data /var/www/html # buildkit
# Thu, 17 Dec 2026 15:18:18 GMT
WORKDIR /var/www/html
# Thu, 17 Dec 2026 15:19:05 GMT
RUN set -ex; 		apk add --no-cache --virtual .build-deps 		$PHPIZE_DEPS 		freetype-dev 		icu-dev 		imagemagick-dev libheif-dev 		libavif-dev 		libjpeg-turbo-dev 		libpng-dev 		libwebp-dev 		libzip-dev 	; 		docker-php-ext-configure gd 		--with-avif 		--with-freetype 		--with-jpeg 		--with-webp 	; 	docker-php-ext-install -j "$(nproc)" 		bcmath 		exif 		gd 		intl 		mysqli 		zip 	; 	pecl install imagick-3.8.1; 	docker-php-ext-enable imagick; 	rm -r /tmp/pear; 		out="$(php -r 'exit(0);')"; 	[ -z "$out" ]; 	err="$(php -r 'exit(0);' 3>&1 1>&2 2>&3)"; 	[ -z "$err" ]; 		extDir="$(php -r 'echo ini_get("extension_dir");')"; 	[ -d "$extDir" ]; 	runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive "$extDir" 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .wordpress-phpexts-rundeps $runDeps; 	apk del --no-network .build-deps; 		! { ldd "$extDir"/*.so | grep 'not found'; }; 	err="$(php --version 3>&1 1>&2 2>&3)"; 	[ -z "$err" ] # buildkit
# Thu, 17 Dec 2026 15:19:05 GMT
RUN set -eux; 	{ 		echo 'error_reporting = E_ERROR | E_WARNING | E_PARSE | E_CORE_ERROR | E_CORE_WARNING | E_COMPILE_ERROR | E_COMPILE_WARNING | E_RECOVERABLE_ERROR'; 		echo 'display_errors = Off'; 		echo 'display_startup_errors = Off'; 		echo 'log_errors = On'; 		echo 'error_log = /dev/stderr'; 		echo 'log_errors_max_len = 1024'; 		echo 'ignore_repeated_errors = On'; 		echo 'ignore_repeated_source = Off'; 		echo 'html_errors = Off'; 	} > "$PHP_INI_DIR/conf.d/error-logging.ini" # buildkit
# Thu, 17 Dec 2026 15:19:07 GMT
ENV WORDPRESS_CLI_GPG_KEY=63AF7AA15067C05616FDDD88A3A2E8F226F0BC06
# Thu, 17 Dec 2026 15:19:07 GMT
ENV WORDPRESS_CLI_VERSION=3.0.1
# Thu, 17 Dec 2026 15:19:07 GMT
ENV WORDPRESS_CLI_SHA512=1483f4d6e463633adf961044b8dee3d231e74a5b44351cc37705ae42d48314262bd8f026218347211fab8b515d270f678d9665b97359de90c050403c70b6b66d
# Thu, 17 Dec 2026 15:19:07 GMT
RUN set -ex; 		apk add --no-cache --virtual .fetch-deps 		gnupg 	; 		curl -o /usr/local/bin/wp.gpg -fL "https://github.com/wp-cli/wp-cli/releases/download/v${WORDPRESS_CLI_VERSION}/wp-cli-${WORDPRESS_CLI_VERSION}.phar.gpg"; 		GNUPGHOME="$(mktemp -d)"; export GNUPGHOME; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$WORDPRESS_CLI_GPG_KEY"; 	gpg --batch --decrypt --output /usr/local/bin/wp /usr/local/bin/wp.gpg; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/wp.gpg; unset GNUPGHOME; 		echo "$WORDPRESS_CLI_SHA512 */usr/local/bin/wp" | sha512sum -c -; 	chmod +x /usr/local/bin/wp; 		apk del --no-network .fetch-deps; 		wp --allow-root --version # buildkit
# Thu, 17 Dec 2026 15:19:07 GMT
VOLUME [/var/www/html]
# Thu, 17 Dec 2026 15:19:07 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 17 Dec 2026 15:19:07 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 17 Dec 2026 15:19:07 GMT
USER www-data
# Thu, 17 Dec 2026 15:19:07 GMT
CMD ["wp" "shell"]
```

-	Layers:
	-	`sha256:da0a1c98e295b19bf90c5840431e659b00b7b814a34fb0f154b38040131cf2a1`  
		Last Modified: Wed, 16 Dec 2026 01:13:55 GMT  
		Size: 3.9 MB (3873817 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ed6c52c37c3906fbc4e5da9fff23170ebd3e5f12198d31ae7d24f3b4b03cf71f`  
		Last Modified: Thu, 17 Dec 2026 14:51:37 GMT  
		Size: 3.5 MB (3477628 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e3f66a5c043878e9c919d1ce8174a1ea7d47d9c5336e2c22f8bd95828d0c95af`  
		Last Modified: Thu, 17 Dec 2026 14:51:37 GMT  
		Size: 946.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:187598072b19aea7831dea4857028723bcd33e31345c23affc1c0119a638de1c`  
		Last Modified: Thu, 17 Dec 2026 14:51:37 GMT  
		Size: 216.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1296944eafdfa87341151457c33c49cb9c78367a409d72a68a7b5667ad2ab9c0`  
		Last Modified: Thu, 17 Dec 2026 14:54:48 GMT  
		Size: 14.0 MB (14006443 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bd52e67e39c5f0c082f44a7222bec7b2da6bc74cc3c321a6a7b1bee2df4ca2f6`  
		Last Modified: Thu, 17 Dec 2026 14:54:47 GMT  
		Size: 487.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bd8b19883f43235f4ae0e8a4aa1963c73601a38f35a9309c15af9ee8a6940c02`  
		Last Modified: Thu, 17 Dec 2026 14:54:48 GMT  
		Size: 20.6 MB (20552110 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2230e46f37cd88c9e29f5a5e84c75e79408edfdc380bb02ddf433a3ed3afd50b`  
		Last Modified: Thu, 17 Dec 2026 14:54:47 GMT  
		Size: 2.4 KB (2446 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:03536ae2095fe9741bd4c3fa1fdfbc9801b2cfeedfa68ccb4b0b92a7857737f5`  
		Last Modified: Thu, 17 Dec 2026 14:54:48 GMT  
		Size: 22.4 KB (22372 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5bc6edd8ceefb83aa089e59a4ddc15bd9eb148fa1f8c4a842c9c79149855e58f`  
		Last Modified: Thu, 17 Dec 2026 14:54:48 GMT  
		Size: 22.4 KB (22394 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e142e173a143a730ba77057b96ceedaf86d2010cf64f5d2cd5da0bda3d1f9ef4`  
		Last Modified: Thu, 17 Dec 2026 15:19:17 GMT  
		Size: 11.8 MB (11784907 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aa93c4306ec9a7e300a9c4380e4e1e95f384820b281c7ff0f2e89b0d0683c170`  
		Last Modified: Thu, 17 Dec 2026 15:19:17 GMT  
		Size: 18.7 MB (18720738 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:66bc138581e6f6446350773535349305ec9adc21969e14b79be0d0bcaffe24a9`  
		Last Modified: Thu, 17 Dec 2026 15:19:16 GMT  
		Size: 383.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e83ad523ae5acb8f39eeb3f6cdc1d4b2a49afffcc4c5d0a401653281e5ef75f2`  
		Last Modified: Thu, 17 Dec 2026 15:19:16 GMT  
		Size: 1.3 MB (1273993 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ca3ce274861343dc0b31b95de186e84af5cdcce220a232c265552f96dca35325`  
		Last Modified: Thu, 17 Dec 2026 15:19:17 GMT  
		Size: 403.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `wordpress:cli-3.0.1-php8.4` - unknown; unknown

```console
$ docker pull wordpress@sha256:da962312dde1e795ec59483871d21d3735d8430f78807d05c15b2bd1456f6d33
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **697.0 KB (696984 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1011b41d3e8d4903b5f6ef58871faabebbdba6ec9b042613c07082508bc457bb`

```dockerfile
```

-	Layers:
	-	`sha256:acdf500234b93c0697f5ede622f0a46c6c215b6e9a5380b2a31c22760587b53d`  
		Last Modified: Thu, 17 Dec 2026 15:19:16 GMT  
		Size: 654.9 KB (654887 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6ca788e5f0a5dbb4cf0a31b46d0dc71c05c4d61b458420b34c1488f97f055edd`  
		Last Modified: Thu, 17 Dec 2026 15:19:16 GMT  
		Size: 42.1 KB (42097 bytes)  
		MIME: application/vnd.in-toto+json

### `wordpress:cli-3.0.1-php8.4` - linux; arm variant v6

```console
$ docker pull wordpress@sha256:75901e99efe2dc720a2dba7e82a5d285ef1241a2f45ba27cedfc836c416c6ddb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **67.5 MB (67517596 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1e681c6eac97a6c216ddab2961f26a82224c7db22919ed0144e561f6416f0c5f`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["wp","shell"]`

```dockerfile
# Wed, 16 Dec 2026 01:15:08 GMT
ADD alpine-minirootfs-3.25.1-armhf.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:15:08 GMT
CMD ["/bin/sh"]
# Thu, 17 Dec 2026 14:55:02 GMT
ENV PHPIZE_DEPS=autoconf 		dpkg-dev dpkg 		file 		g++ 		gcc 		libc-dev 		make 		pkgconf 		re2c
# Thu, 17 Dec 2026 14:55:02 GMT
RUN apk add --no-cache 		ca-certificates 		curl 		openssl 		tar 		xz # buildkit
# Thu, 17 Dec 2026 14:55:02 GMT
RUN set -eux; 	adduser -u 82 -D -S -G www-data www-data # buildkit
# Thu, 17 Dec 2026 14:55:02 GMT
ENV PHP_INI_DIR=/usr/local/etc/php
# Thu, 17 Dec 2026 14:55:02 GMT
RUN set -eux; 	mkdir -p "$PHP_INI_DIR/conf.d"; 	[ ! -d /var/www/html ]; 	mkdir -p /var/www/html; 	chown www-data:www-data /var/www/html; 	chmod 1777 /var/www/html # buildkit
# Thu, 17 Dec 2026 14:55:02 GMT
ENV PHP_CFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Thu, 17 Dec 2026 14:55:02 GMT
ENV PHP_CPPFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Thu, 17 Dec 2026 14:55:02 GMT
ENV PHP_LDFLAGS=-Wl,-O1 -pie
# Thu, 17 Dec 2026 14:55:02 GMT
ENV GPG_KEYS=AFD8691FDAEDF03BDF6E460563F15A9B715376CA 9D7F99A0CB8F05C8A6958D6256A97AF7600A39A6 0616E93D95AF471243E26761770426E17EBBB3DD
# Thu, 17 Dec 2026 14:55:02 GMT
ENV PHP_VERSION=8.4.29
# Thu, 17 Dec 2026 14:55:02 GMT
ENV PHP_URL=https://www.php.net/distributions/php-8.4.29.tar.xz PHP_ASC_URL=https://www.php.net/distributions/php-8.4.29.tar.xz.asc
# Thu, 17 Dec 2026 14:55:02 GMT
ENV PHP_SHA256=f9b561a9990affaf48d0bec376a6b8c15c3324db0eac178b2a90a31bd285db47
# Thu, 17 Dec 2026 14:55:06 GMT
RUN set -eux; 		apk add --no-cache --virtual .fetch-deps gnupg; 		mkdir -p /usr/src; 	cd /usr/src; 		curl -fsSL -o php.tar.xz "$PHP_URL"; 		if [ -n "$PHP_SHA256" ]; then 		echo "$PHP_SHA256 *php.tar.xz" | sha256sum -c -; 	fi; 		curl -fsSL -o php.tar.xz.asc "$PHP_ASC_URL"; 	export GNUPGHOME="$(mktemp -d)"; 	for key in $GPG_KEYS; do 		gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	done; 	gpg --batch --verify php.tar.xz.asc php.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		apk del --no-network .fetch-deps # buildkit
# Thu, 17 Dec 2026 14:55:06 GMT
COPY docker-php-source /usr/local/bin/ # buildkit
# Thu, 17 Dec 2026 14:58:06 GMT
RUN set -eux; 	apk add --no-cache --virtual .build-deps 		$PHPIZE_DEPS 		argon2-dev 		coreutils 		curl-dev 		gnu-libiconv-dev 		libsodium-dev 		libxml2-dev 		linux-headers 		oniguruma-dev 		openssl-dev 		readline-dev 		sqlite-dev 	; 		rm -vf /usr/include/iconv.h; 		export 		CFLAGS="$PHP_CFLAGS" 		CPPFLAGS="$PHP_CPPFLAGS" 		LDFLAGS="$PHP_LDFLAGS" 		PHP_BUILD_PROVIDER='https://github.com/docker-library/php' 		PHP_UNAME='Linux - Docker' 	; 	docker-php-source extract; 	cd /usr/src/php; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		'i686-linux-'*) 			export 				CFLAGS="$CFLAGS -msse2 -mfpmath=sse" 				CPPFLAGS="$CPPFLAGS -msse2 -mfpmath=sse" 			; 			;; 	esac; 	test "$PHP_INI_DIR" != "${PHP_INI_DIR%/php}"; 	./configure 		--build="$gnuArch" 		--sysconfdir="${PHP_INI_DIR%/php}" 		--with-config-file-path="$PHP_INI_DIR" 		--with-config-file-scan-dir="$PHP_INI_DIR/conf.d" 				--enable-option-checking=fatal 				--with-mhash 				--with-pic 				--enable-mbstring 		--enable-mysqlnd 		--with-password-argon2 		--with-sodium=shared 		--with-pdo-sqlite=/usr 		--with-sqlite3=/usr 				--with-curl 		--with-iconv=/usr 		--with-openssl 		--with-readline 		--with-zlib 				--enable-phpdbg 		--enable-phpdbg-readline 				--with-pear 			; 	make -j "$(nproc)"; 	find -type f -name '*.a' -delete; 	make install; 	find 		/usr/local 		-type f 		-perm '/0111' 		-exec sh -euxc ' 			strip --strip-all "$@" || : 		' -- '{}' + 	; 	make clean; 		cp -v php.ini-* "$PHP_INI_DIR/"; 		cd /; 	docker-php-source delete; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-cache $runDeps; 		apk del --no-network .build-deps; 		pecl update-channels; 	rm -rf /tmp/pear ~/.pearrc; 		php --version # buildkit
# Thu, 17 Dec 2026 14:58:06 GMT
COPY docker-php-ext-* docker-php-entrypoint /usr/local/bin/ # buildkit
# Thu, 17 Dec 2026 14:58:07 GMT
RUN docker-php-ext-enable opcache # buildkit
# Thu, 17 Dec 2026 14:58:07 GMT
RUN docker-php-ext-enable sodium # buildkit
# Thu, 17 Dec 2026 14:58:07 GMT
ENTRYPOINT ["docker-php-entrypoint"]
# Thu, 17 Dec 2026 14:58:07 GMT
CMD ["php" "-a"]
# Thu, 17 Dec 2026 15:34:37 GMT
RUN apk add --no-cache 		bash 		less 		mysql-client # buildkit
# Thu, 17 Dec 2026 15:34:38 GMT
RUN set -ex; 	mkdir -p /var/www/html; 	chown -R www-data:www-data /var/www/html # buildkit
# Thu, 17 Dec 2026 15:34:38 GMT
WORKDIR /var/www/html
# Thu, 17 Dec 2026 15:35:58 GMT
RUN set -ex; 		apk add --no-cache --virtual .build-deps 		$PHPIZE_DEPS 		freetype-dev 		icu-dev 		imagemagick-dev libheif-dev 		libavif-dev 		libjpeg-turbo-dev 		libpng-dev 		libwebp-dev 		libzip-dev 	; 		docker-php-ext-configure gd 		--with-avif 		--with-freetype 		--with-jpeg 		--with-webp 	; 	docker-php-ext-install -j "$(nproc)" 		bcmath 		exif 		gd 		intl 		mysqli 		zip 	; 	pecl install imagick-3.8.1; 	docker-php-ext-enable imagick; 	rm -r /tmp/pear; 		out="$(php -r 'exit(0);')"; 	[ -z "$out" ]; 	err="$(php -r 'exit(0);' 3>&1 1>&2 2>&3)"; 	[ -z "$err" ]; 		extDir="$(php -r 'echo ini_get("extension_dir");')"; 	[ -d "$extDir" ]; 	runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive "$extDir" 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .wordpress-phpexts-rundeps $runDeps; 	apk del --no-network .build-deps; 		! { ldd "$extDir"/*.so | grep 'not found'; }; 	err="$(php --version 3>&1 1>&2 2>&3)"; 	[ -z "$err" ] # buildkit
# Thu, 17 Dec 2026 15:35:58 GMT
RUN set -eux; 	{ 		echo 'error_reporting = E_ERROR | E_WARNING | E_PARSE | E_CORE_ERROR | E_CORE_WARNING | E_COMPILE_ERROR | E_COMPILE_WARNING | E_RECOVERABLE_ERROR'; 		echo 'display_errors = Off'; 		echo 'display_startup_errors = Off'; 		echo 'log_errors = On'; 		echo 'error_log = /dev/stderr'; 		echo 'log_errors_max_len = 1024'; 		echo 'ignore_repeated_errors = On'; 		echo 'ignore_repeated_source = Off'; 		echo 'html_errors = Off'; 	} > "$PHP_INI_DIR/conf.d/error-logging.ini" # buildkit
# Thu, 17 Dec 2026 15:36:01 GMT
ENV WORDPRESS_CLI_GPG_KEY=63AF7AA15067C05616FDDD88A3A2E8F226F0BC06
# Thu, 17 Dec 2026 15:36:01 GMT
ENV WORDPRESS_CLI_VERSION=3.0.1
# Thu, 17 Dec 2026 15:36:01 GMT
ENV WORDPRESS_CLI_SHA512=1483f4d6e463633adf961044b8dee3d231e74a5b44351cc37705ae42d48314262bd8f026218347211fab8b515d270f678d9665b97359de90c050403c70b6b66d
# Thu, 17 Dec 2026 15:36:01 GMT
RUN set -ex; 		apk add --no-cache --virtual .fetch-deps 		gnupg 	; 		curl -o /usr/local/bin/wp.gpg -fL "https://github.com/wp-cli/wp-cli/releases/download/v${WORDPRESS_CLI_VERSION}/wp-cli-${WORDPRESS_CLI_VERSION}.phar.gpg"; 		GNUPGHOME="$(mktemp -d)"; export GNUPGHOME; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$WORDPRESS_CLI_GPG_KEY"; 	gpg --batch --decrypt --output /usr/local/bin/wp /usr/local/bin/wp.gpg; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/wp.gpg; unset GNUPGHOME; 		echo "$WORDPRESS_CLI_SHA512 */usr/local/bin/wp" | sha512sum -c -; 	chmod +x /usr/local/bin/wp; 		apk del --no-network .fetch-deps; 		wp --allow-root --version # buildkit
# Thu, 17 Dec 2026 15:36:01 GMT
VOLUME [/var/www/html]
# Thu, 17 Dec 2026 15:36:01 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 17 Dec 2026 15:36:01 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 17 Dec 2026 15:36:01 GMT
USER www-data
# Thu, 17 Dec 2026 15:36:01 GMT
CMD ["wp" "shell"]
```

-	Layers:
	-	`sha256:c01322409eab2e036e8646c236c2b9a2f9ab5dd6882d3c5a42b5ba01899ce7f0`  
		Last Modified: Wed, 16 Dec 2026 01:15:12 GMT  
		Size: 3.6 MB (3579435 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e6f962a008c645d3527585f8ed0ef925315f535e8d162384d593f460472f0c81`  
		Last Modified: Thu, 17 Dec 2026 14:58:14 GMT  
		Size: 3.4 MB (3440239 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cdef96d1552c2d4d33aa7fafc6acc0996bb5f547f089b1ecffcfe17bab4c4bca`  
		Last Modified: Thu, 17 Dec 2026 14:58:14 GMT  
		Size: 944.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:20f2d8842f5505fd833f06d82a825a420b16b6a39606518ea3304fbb7aba362a`  
		Last Modified: Thu, 17 Dec 2026 14:58:14 GMT  
		Size: 217.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:87b5fad1bd527000fcd89a1315239c26197e8cce651560f5376613eccd02c563`  
		Last Modified: Thu, 17 Dec 2026 14:58:14 GMT  
		Size: 14.0 MB (14006460 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:41bee4b8df01dbb27631e80b67c88462f1af291ad8b51330877d6fccfb85619f`  
		Last Modified: Thu, 17 Dec 2026 14:58:15 GMT  
		Size: 488.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a415cbf9f501c658625031ab9a53da7456b769d58c18f94fdc4e199634f06d21`  
		Last Modified: Thu, 17 Dec 2026 14:58:15 GMT  
		Size: 18.6 MB (18551232 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:03b98107d93867aa9dced7ec0969369773eee561433c1b836b50eb4893783693`  
		Last Modified: Thu, 17 Dec 2026 14:58:15 GMT  
		Size: 2.4 KB (2449 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:36121374dd4cfcb1a22a1758592cad003d0cf2b2eede7d368f3b45df1f29c337`  
		Last Modified: Thu, 17 Dec 2026 14:58:15 GMT  
		Size: 22.2 KB (22161 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7d1fc7ac28503aa8da74d2a3037673b9ed558b6bc72474c5b943a5ffbd1825fe`  
		Last Modified: Thu, 17 Dec 2026 14:58:16 GMT  
		Size: 22.2 KB (22173 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0509f7d35bb8babd24b1e68895f979d8455bb1a73d401d9bc662031c2f49dfed`  
		Last Modified: Thu, 17 Dec 2026 15:36:06 GMT  
		Size: 11.4 MB (11379552 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:088cbfb96deb2a28ff0b7e166366fef89580f01d3188e19ec845174dcfccc87c`  
		Last Modified: Thu, 17 Dec 2026 15:36:07 GMT  
		Size: 15.2 MB (15237422 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f3ecb267596a11e33154144a846db5b597e9a6a18f97cd44ffb3d19f99e907ab`  
		Last Modified: Thu, 17 Dec 2026 15:36:06 GMT  
		Size: 387.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:20d7fe82eaa3e49b63df968e7c7240e7fb2f4abde5c1e613bd2b162504e5beb8`  
		Last Modified: Thu, 17 Dec 2026 15:36:06 GMT  
		Size: 1.3 MB (1273967 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8d14434378df4c7a1815937bb3339533897575be67df66103b9f562f488d30ad`  
		Last Modified: Thu, 17 Dec 2026 15:36:07 GMT  
		Size: 406.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `wordpress:cli-3.0.1-php8.4` - unknown; unknown

```console
$ docker pull wordpress@sha256:7f13199a3d611109064a0a8704de89be71dcb872d9269f1cb2fe2b634f5d51b9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **42.0 KB (42014 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e56c15aa308c96d8970e47051657f545b24a3a541cf0b7794a92263e46e156ab`

```dockerfile
```

-	Layers:
	-	`sha256:94a0fa35c679aae3d79b87169ced5a2ee6d73da56887dc5532514703933b9e04`  
		Last Modified: Thu, 17 Dec 2026 15:36:06 GMT  
		Size: 42.0 KB (42014 bytes)  
		MIME: application/vnd.in-toto+json

### `wordpress:cli-3.0.1-php8.4` - linux; arm variant v7

```console
$ docker pull wordpress@sha256:368790e92df3ee331f64124c0c9e68ae9d86d84ee8c609273afbaa8a45470cf6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **66.1 MB (66117263 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a1d89d651cca7d9dc2dc059f849e6c9f5ce3f75ed131e88dbb5e83174b4ecfeb`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["wp","shell"]`

```dockerfile
# Wed, 16 Dec 2026 01:25:59 GMT
ADD alpine-minirootfs-3.25.1-armv7.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:25:59 GMT
CMD ["/bin/sh"]
# Thu, 17 Dec 2026 15:02:37 GMT
ENV PHPIZE_DEPS=autoconf 		dpkg-dev dpkg 		file 		g++ 		gcc 		libc-dev 		make 		pkgconf 		re2c
# Thu, 17 Dec 2026 15:02:37 GMT
RUN apk add --no-cache 		ca-certificates 		curl 		openssl 		tar 		xz # buildkit
# Thu, 17 Dec 2026 15:02:37 GMT
RUN set -eux; 	adduser -u 82 -D -S -G www-data www-data # buildkit
# Thu, 17 Dec 2026 15:02:37 GMT
ENV PHP_INI_DIR=/usr/local/etc/php
# Thu, 17 Dec 2026 15:02:37 GMT
RUN set -eux; 	mkdir -p "$PHP_INI_DIR/conf.d"; 	[ ! -d /var/www/html ]; 	mkdir -p /var/www/html; 	chown www-data:www-data /var/www/html; 	chmod 1777 /var/www/html # buildkit
# Thu, 17 Dec 2026 15:02:37 GMT
ENV PHP_CFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Thu, 17 Dec 2026 15:02:37 GMT
ENV PHP_CPPFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Thu, 17 Dec 2026 15:02:37 GMT
ENV PHP_LDFLAGS=-Wl,-O1 -pie
# Thu, 17 Dec 2026 15:02:37 GMT
ENV GPG_KEYS=AFD8691FDAEDF03BDF6E460563F15A9B715376CA 9D7F99A0CB8F05C8A6958D6256A97AF7600A39A6 0616E93D95AF471243E26761770426E17EBBB3DD
# Thu, 17 Dec 2026 15:02:37 GMT
ENV PHP_VERSION=8.4.29
# Thu, 17 Dec 2026 15:02:37 GMT
ENV PHP_URL=https://www.php.net/distributions/php-8.4.29.tar.xz PHP_ASC_URL=https://www.php.net/distributions/php-8.4.29.tar.xz.asc
# Thu, 17 Dec 2026 15:02:37 GMT
ENV PHP_SHA256=f9b561a9990affaf48d0bec376a6b8c15c3324db0eac178b2a90a31bd285db47
# Thu, 17 Dec 2026 15:09:41 GMT
RUN set -eux; 		apk add --no-cache --virtual .fetch-deps gnupg; 		mkdir -p /usr/src; 	cd /usr/src; 		curl -fsSL -o php.tar.xz "$PHP_URL"; 		if [ -n "$PHP_SHA256" ]; then 		echo "$PHP_SHA256 *php.tar.xz" | sha256sum -c -; 	fi; 		curl -fsSL -o php.tar.xz.asc "$PHP_ASC_URL"; 	export GNUPGHOME="$(mktemp -d)"; 	for key in $GPG_KEYS; do 		gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	done; 	gpg --batch --verify php.tar.xz.asc php.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		apk del --no-network .fetch-deps # buildkit
# Thu, 17 Dec 2026 15:09:41 GMT
COPY docker-php-source /usr/local/bin/ # buildkit
# Thu, 17 Dec 2026 15:12:49 GMT
RUN set -eux; 	apk add --no-cache --virtual .build-deps 		$PHPIZE_DEPS 		argon2-dev 		coreutils 		curl-dev 		gnu-libiconv-dev 		libsodium-dev 		libxml2-dev 		linux-headers 		oniguruma-dev 		openssl-dev 		readline-dev 		sqlite-dev 	; 		rm -vf /usr/include/iconv.h; 		export 		CFLAGS="$PHP_CFLAGS" 		CPPFLAGS="$PHP_CPPFLAGS" 		LDFLAGS="$PHP_LDFLAGS" 		PHP_BUILD_PROVIDER='https://github.com/docker-library/php' 		PHP_UNAME='Linux - Docker' 	; 	docker-php-source extract; 	cd /usr/src/php; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		'i686-linux-'*) 			export 				CFLAGS="$CFLAGS -msse2 -mfpmath=sse" 				CPPFLAGS="$CPPFLAGS -msse2 -mfpmath=sse" 			; 			;; 	esac; 	test "$PHP_INI_DIR" != "${PHP_INI_DIR%/php}"; 	./configure 		--build="$gnuArch" 		--sysconfdir="${PHP_INI_DIR%/php}" 		--with-config-file-path="$PHP_INI_DIR" 		--with-config-file-scan-dir="$PHP_INI_DIR/conf.d" 				--enable-option-checking=fatal 				--with-mhash 				--with-pic 				--enable-mbstring 		--enable-mysqlnd 		--with-password-argon2 		--with-sodium=shared 		--with-pdo-sqlite=/usr 		--with-sqlite3=/usr 				--with-curl 		--with-iconv=/usr 		--with-openssl 		--with-readline 		--with-zlib 				--enable-phpdbg 		--enable-phpdbg-readline 				--with-pear 			; 	make -j "$(nproc)"; 	find -type f -name '*.a' -delete; 	make install; 	find 		/usr/local 		-type f 		-perm '/0111' 		-exec sh -euxc ' 			strip --strip-all "$@" || : 		' -- '{}' + 	; 	make clean; 		cp -v php.ini-* "$PHP_INI_DIR/"; 		cd /; 	docker-php-source delete; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-cache $runDeps; 		apk del --no-network .build-deps; 		pecl update-channels; 	rm -rf /tmp/pear ~/.pearrc; 		php --version # buildkit
# Thu, 17 Dec 2026 15:12:49 GMT
COPY docker-php-ext-* docker-php-entrypoint /usr/local/bin/ # buildkit
# Thu, 17 Dec 2026 15:12:50 GMT
RUN docker-php-ext-enable opcache # buildkit
# Thu, 17 Dec 2026 15:12:51 GMT
RUN docker-php-ext-enable sodium # buildkit
# Thu, 17 Dec 2026 15:12:51 GMT
ENTRYPOINT ["docker-php-entrypoint"]
# Thu, 17 Dec 2026 15:12:51 GMT
CMD ["php" "-a"]
# Thu, 17 Dec 2026 16:29:45 GMT
RUN apk add --no-cache 		bash 		less 		mysql-client # buildkit
# Thu, 17 Dec 2026 16:29:45 GMT
RUN set -ex; 	mkdir -p /var/www/html; 	chown -R www-data:www-data /var/www/html # buildkit
# Thu, 17 Dec 2026 16:29:45 GMT
WORKDIR /var/www/html
# Thu, 17 Dec 2026 16:31:09 GMT
RUN set -ex; 		apk add --no-cache --virtual .build-deps 		$PHPIZE_DEPS 		freetype-dev 		icu-dev 		imagemagick-dev libheif-dev 		libavif-dev 		libjpeg-turbo-dev 		libpng-dev 		libwebp-dev 		libzip-dev 	; 		docker-php-ext-configure gd 		--with-avif 		--with-freetype 		--with-jpeg 		--with-webp 	; 	docker-php-ext-install -j "$(nproc)" 		bcmath 		exif 		gd 		intl 		mysqli 		zip 	; 	pecl install imagick-3.8.1; 	docker-php-ext-enable imagick; 	rm -r /tmp/pear; 		out="$(php -r 'exit(0);')"; 	[ -z "$out" ]; 	err="$(php -r 'exit(0);' 3>&1 1>&2 2>&3)"; 	[ -z "$err" ]; 		extDir="$(php -r 'echo ini_get("extension_dir");')"; 	[ -d "$extDir" ]; 	runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive "$extDir" 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .wordpress-phpexts-rundeps $runDeps; 	apk del --no-network .build-deps; 		! { ldd "$extDir"/*.so | grep 'not found'; }; 	err="$(php --version 3>&1 1>&2 2>&3)"; 	[ -z "$err" ] # buildkit
# Thu, 17 Dec 2026 16:31:09 GMT
RUN set -eux; 	{ 		echo 'error_reporting = E_ERROR | E_WARNING | E_PARSE | E_CORE_ERROR | E_CORE_WARNING | E_COMPILE_ERROR | E_COMPILE_WARNING | E_RECOVERABLE_ERROR'; 		echo 'display_errors = Off'; 		echo 'display_startup_errors = Off'; 		echo 'log_errors = On'; 		echo 'error_log = /dev/stderr'; 		echo 'log_errors_max_len = 1024'; 		echo 'ignore_repeated_errors = On'; 		echo 'ignore_repeated_source = Off'; 		echo 'html_errors = Off'; 	} > "$PHP_INI_DIR/conf.d/error-logging.ini" # buildkit
# Thu, 17 Dec 2026 16:31:12 GMT
ENV WORDPRESS_CLI_GPG_KEY=63AF7AA15067C05616FDDD88A3A2E8F226F0BC06
# Thu, 17 Dec 2026 16:31:12 GMT
ENV WORDPRESS_CLI_VERSION=3.0.1
# Thu, 17 Dec 2026 16:31:12 GMT
ENV WORDPRESS_CLI_SHA512=1483f4d6e463633adf961044b8dee3d231e74a5b44351cc37705ae42d48314262bd8f026218347211fab8b515d270f678d9665b97359de90c050403c70b6b66d
# Thu, 17 Dec 2026 16:31:12 GMT
RUN set -ex; 		apk add --no-cache --virtual .fetch-deps 		gnupg 	; 		curl -o /usr/local/bin/wp.gpg -fL "https://github.com/wp-cli/wp-cli/releases/download/v${WORDPRESS_CLI_VERSION}/wp-cli-${WORDPRESS_CLI_VERSION}.phar.gpg"; 		GNUPGHOME="$(mktemp -d)"; export GNUPGHOME; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$WORDPRESS_CLI_GPG_KEY"; 	gpg --batch --decrypt --output /usr/local/bin/wp /usr/local/bin/wp.gpg; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/wp.gpg; unset GNUPGHOME; 		echo "$WORDPRESS_CLI_SHA512 */usr/local/bin/wp" | sha512sum -c -; 	chmod +x /usr/local/bin/wp; 		apk del --no-network .fetch-deps; 		wp --allow-root --version # buildkit
# Thu, 17 Dec 2026 16:31:12 GMT
VOLUME [/var/www/html]
# Thu, 17 Dec 2026 16:31:12 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 17 Dec 2026 16:31:12 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 17 Dec 2026 16:31:12 GMT
USER www-data
# Thu, 17 Dec 2026 16:31:12 GMT
CMD ["wp" "shell"]
```

-	Layers:
	-	`sha256:1e82f38c7010c64cedf5e9035ebf9cb0d2a8636a840a1a5b8eb1d4ccbab3bbb4`  
		Last Modified: Wed, 16 Dec 2026 01:26:04 GMT  
		Size: 3.3 MB (3286528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:23ef60781151dce79e8a5eb039acd5d70fe6da525f6786ec78bdc722f8638f73`  
		Last Modified: Thu, 17 Dec 2026 15:06:05 GMT  
		Size: 3.2 MB (3246683 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:02e518db9c39143dd62cb7fc4f750a5181d8ab60721b7f11ea852277ec1d74ad`  
		Last Modified: Thu, 17 Dec 2026 15:06:04 GMT  
		Size: 945.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:177b2b4b291a0fa6ea5d443b94ce6940a95e1a8ca0323cfda3cb799430339639`  
		Last Modified: Thu, 17 Dec 2026 15:06:04 GMT  
		Size: 217.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e41e4772c96097a354e4b28277b8d5dcda675fbca4bdf9b519e480451bbee7f7`  
		Last Modified: Thu, 17 Dec 2026 15:12:58 GMT  
		Size: 14.0 MB (14006462 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b5e712b1709bffb218a7d3e28d44d873933cae1071100cd703dcd58f54b3d339`  
		Last Modified: Thu, 17 Dec 2026 15:12:58 GMT  
		Size: 489.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:88b4a78e677cb8e8debdf32e3f0746264420ca48e3440d22e60b14199b6e98e2`  
		Last Modified: Thu, 17 Dec 2026 15:12:58 GMT  
		Size: 17.5 MB (17490663 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:39b35add24e78ef0e0f3662a34e667c161aaab27e5ea2ba0dca02ccff3c677e1`  
		Last Modified: Thu, 17 Dec 2026 15:12:58 GMT  
		Size: 2.4 KB (2444 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:88781b4da749d565ccb649f69c8059da95ede85a92b3693832fca999a44cefbe`  
		Last Modified: Thu, 17 Dec 2026 15:12:59 GMT  
		Size: 22.2 KB (22177 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:abc28c3e614941903bf42af78e0e3861cf079860020f5d75a863eacd048ed423`  
		Last Modified: Thu, 17 Dec 2026 15:12:59 GMT  
		Size: 22.2 KB (22189 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f573d3740e22e07691eee57fb8952e1148598a4782aade4f8381659aee167ee1`  
		Last Modified: Thu, 17 Dec 2026 16:31:20 GMT  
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
	-	`sha256:7cc19958f4d8234b65f64af3bc5f9fafeeb2cba74e48585ce39b1b45ef265e1e`  
		Last Modified: Thu, 17 Dec 2026 16:31:20 GMT  
		Size: 15.7 MB (15717564 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b13df52c2fd2a270c502a50e7fa8d0ef0cb16a32920c39d358947299c8bb7da9`  
		Last Modified: Thu, 17 Dec 2026 16:31:20 GMT  
		Size: 388.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:716221160233c49aaf94983071aa172518b23b2b6deca97ddae763cf772571ba`  
		Last Modified: Thu, 17 Dec 2026 16:31:20 GMT  
		Size: 1.3 MB (1273964 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8ed1145a87452ce49e562ba72fcd9ed89de90208910f2810ac0d83ca7d4da695`  
		Last Modified: Thu, 17 Dec 2026 16:31:21 GMT  
		Size: 407.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `wordpress:cli-3.0.1-php8.4` - unknown; unknown

```console
$ docker pull wordpress@sha256:81e654656d03c1bc0a476e0dddf7334f2b7d2fb49a034024a74adaabc4f99506
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **695.1 KB (695129 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7725d45a90681ccb300718157655c72fdc67535c3766896cd03551276395d021`

```dockerfile
```

-	Layers:
	-	`sha256:fc65a524a99909d27a8cf185fa6f9077a032dcdd52e3ff196e3bf3eab9ff6310`  
		Last Modified: Thu, 17 Dec 2026 16:31:20 GMT  
		Size: 652.9 KB (652900 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:826e2f9330677f911af79e62e2ee98e4cc0ff9907d68ebe5620ddd5137310a6c`  
		Last Modified: Thu, 17 Dec 2026 16:31:20 GMT  
		Size: 42.2 KB (42229 bytes)  
		MIME: application/vnd.in-toto+json

### `wordpress:cli-3.0.1-php8.4` - linux; arm64 variant v8

```console
$ docker pull wordpress@sha256:6c6ada9306380468f963cf7409f2a09abcc25c85cf5cc56a8355143e48be4461
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **72.4 MB (72379776 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d4437febba1b8beb3500b9b0c51f4fbbf359548b2094803d4be38ede001df7f6`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["wp","shell"]`

```dockerfile
# Wed, 16 Dec 2026 01:13:42 GMT
ADD alpine-minirootfs-3.25.1-aarch64.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:13:42 GMT
CMD ["/bin/sh"]
# Thu, 17 Dec 2026 14:52:08 GMT
ENV PHPIZE_DEPS=autoconf 		dpkg-dev dpkg 		file 		g++ 		gcc 		libc-dev 		make 		pkgconf 		re2c
# Thu, 17 Dec 2026 14:52:08 GMT
RUN apk add --no-cache 		ca-certificates 		curl 		openssl 		tar 		xz # buildkit
# Thu, 17 Dec 2026 14:52:08 GMT
RUN set -eux; 	adduser -u 82 -D -S -G www-data www-data # buildkit
# Thu, 17 Dec 2026 14:52:08 GMT
ENV PHP_INI_DIR=/usr/local/etc/php
# Thu, 17 Dec 2026 14:52:08 GMT
RUN set -eux; 	mkdir -p "$PHP_INI_DIR/conf.d"; 	[ ! -d /var/www/html ]; 	mkdir -p /var/www/html; 	chown www-data:www-data /var/www/html; 	chmod 1777 /var/www/html # buildkit
# Thu, 17 Dec 2026 14:52:08 GMT
ENV PHP_CFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Thu, 17 Dec 2026 14:52:08 GMT
ENV PHP_CPPFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Thu, 17 Dec 2026 14:52:08 GMT
ENV PHP_LDFLAGS=-Wl,-O1 -pie
# Thu, 17 Dec 2026 14:52:08 GMT
ENV GPG_KEYS=AFD8691FDAEDF03BDF6E460563F15A9B715376CA 9D7F99A0CB8F05C8A6958D6256A97AF7600A39A6 0616E93D95AF471243E26761770426E17EBBB3DD
# Thu, 17 Dec 2026 14:52:08 GMT
ENV PHP_VERSION=8.4.29
# Thu, 17 Dec 2026 14:52:08 GMT
ENV PHP_URL=https://www.php.net/distributions/php-8.4.29.tar.xz PHP_ASC_URL=https://www.php.net/distributions/php-8.4.29.tar.xz.asc
# Thu, 17 Dec 2026 14:52:08 GMT
ENV PHP_SHA256=f9b561a9990affaf48d0bec376a6b8c15c3324db0eac178b2a90a31bd285db47
# Thu, 17 Dec 2026 14:52:12 GMT
RUN set -eux; 		apk add --no-cache --virtual .fetch-deps gnupg; 		mkdir -p /usr/src; 	cd /usr/src; 		curl -fsSL -o php.tar.xz "$PHP_URL"; 		if [ -n "$PHP_SHA256" ]; then 		echo "$PHP_SHA256 *php.tar.xz" | sha256sum -c -; 	fi; 		curl -fsSL -o php.tar.xz.asc "$PHP_ASC_URL"; 	export GNUPGHOME="$(mktemp -d)"; 	for key in $GPG_KEYS; do 		gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	done; 	gpg --batch --verify php.tar.xz.asc php.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		apk del --no-network .fetch-deps # buildkit
# Thu, 17 Dec 2026 14:52:12 GMT
COPY docker-php-source /usr/local/bin/ # buildkit
# Thu, 17 Dec 2026 14:55:28 GMT
RUN set -eux; 	apk add --no-cache --virtual .build-deps 		$PHPIZE_DEPS 		argon2-dev 		coreutils 		curl-dev 		gnu-libiconv-dev 		libsodium-dev 		libxml2-dev 		linux-headers 		oniguruma-dev 		openssl-dev 		readline-dev 		sqlite-dev 	; 		rm -vf /usr/include/iconv.h; 		export 		CFLAGS="$PHP_CFLAGS" 		CPPFLAGS="$PHP_CPPFLAGS" 		LDFLAGS="$PHP_LDFLAGS" 		PHP_BUILD_PROVIDER='https://github.com/docker-library/php' 		PHP_UNAME='Linux - Docker' 	; 	docker-php-source extract; 	cd /usr/src/php; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		'i686-linux-'*) 			export 				CFLAGS="$CFLAGS -msse2 -mfpmath=sse" 				CPPFLAGS="$CPPFLAGS -msse2 -mfpmath=sse" 			; 			;; 	esac; 	test "$PHP_INI_DIR" != "${PHP_INI_DIR%/php}"; 	./configure 		--build="$gnuArch" 		--sysconfdir="${PHP_INI_DIR%/php}" 		--with-config-file-path="$PHP_INI_DIR" 		--with-config-file-scan-dir="$PHP_INI_DIR/conf.d" 				--enable-option-checking=fatal 				--with-mhash 				--with-pic 				--enable-mbstring 		--enable-mysqlnd 		--with-password-argon2 		--with-sodium=shared 		--with-pdo-sqlite=/usr 		--with-sqlite3=/usr 				--with-curl 		--with-iconv=/usr 		--with-openssl 		--with-readline 		--with-zlib 				--enable-phpdbg 		--enable-phpdbg-readline 				--with-pear 			; 	make -j "$(nproc)"; 	find -type f -name '*.a' -delete; 	make install; 	find 		/usr/local 		-type f 		-perm '/0111' 		-exec sh -euxc ' 			strip --strip-all "$@" || : 		' -- '{}' + 	; 	make clean; 		cp -v php.ini-* "$PHP_INI_DIR/"; 		cd /; 	docker-php-source delete; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-cache $runDeps; 		apk del --no-network .build-deps; 		pecl update-channels; 	rm -rf /tmp/pear ~/.pearrc; 		php --version # buildkit
# Thu, 17 Dec 2026 14:55:28 GMT
COPY docker-php-ext-* docker-php-entrypoint /usr/local/bin/ # buildkit
# Thu, 17 Dec 2026 14:55:28 GMT
RUN docker-php-ext-enable opcache # buildkit
# Thu, 17 Dec 2026 14:55:29 GMT
RUN docker-php-ext-enable sodium # buildkit
# Thu, 17 Dec 2026 14:55:29 GMT
ENTRYPOINT ["docker-php-entrypoint"]
# Thu, 17 Dec 2026 14:55:29 GMT
CMD ["php" "-a"]
# Thu, 17 Dec 2026 15:14:39 GMT
RUN apk add --no-cache 		bash 		less 		mysql-client # buildkit
# Thu, 17 Dec 2026 15:14:40 GMT
RUN set -ex; 	mkdir -p /var/www/html; 	chown -R www-data:www-data /var/www/html # buildkit
# Thu, 17 Dec 2026 15:14:40 GMT
WORKDIR /var/www/html
# Thu, 17 Dec 2026 15:15:36 GMT
RUN set -ex; 		apk add --no-cache --virtual .build-deps 		$PHPIZE_DEPS 		freetype-dev 		icu-dev 		imagemagick-dev libheif-dev 		libavif-dev 		libjpeg-turbo-dev 		libpng-dev 		libwebp-dev 		libzip-dev 	; 		docker-php-ext-configure gd 		--with-avif 		--with-freetype 		--with-jpeg 		--with-webp 	; 	docker-php-ext-install -j "$(nproc)" 		bcmath 		exif 		gd 		intl 		mysqli 		zip 	; 	pecl install imagick-3.8.1; 	docker-php-ext-enable imagick; 	rm -r /tmp/pear; 		out="$(php -r 'exit(0);')"; 	[ -z "$out" ]; 	err="$(php -r 'exit(0);' 3>&1 1>&2 2>&3)"; 	[ -z "$err" ]; 		extDir="$(php -r 'echo ini_get("extension_dir");')"; 	[ -d "$extDir" ]; 	runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive "$extDir" 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .wordpress-phpexts-rundeps $runDeps; 	apk del --no-network .build-deps; 		! { ldd "$extDir"/*.so | grep 'not found'; }; 	err="$(php --version 3>&1 1>&2 2>&3)"; 	[ -z "$err" ] # buildkit
# Thu, 17 Dec 2026 15:15:36 GMT
RUN set -eux; 	{ 		echo 'error_reporting = E_ERROR | E_WARNING | E_PARSE | E_CORE_ERROR | E_CORE_WARNING | E_COMPILE_ERROR | E_COMPILE_WARNING | E_RECOVERABLE_ERROR'; 		echo 'display_errors = Off'; 		echo 'display_startup_errors = Off'; 		echo 'log_errors = On'; 		echo 'error_log = /dev/stderr'; 		echo 'log_errors_max_len = 1024'; 		echo 'ignore_repeated_errors = On'; 		echo 'ignore_repeated_source = Off'; 		echo 'html_errors = Off'; 	} > "$PHP_INI_DIR/conf.d/error-logging.ini" # buildkit
# Thu, 17 Dec 2026 15:15:38 GMT
ENV WORDPRESS_CLI_GPG_KEY=63AF7AA15067C05616FDDD88A3A2E8F226F0BC06
# Thu, 17 Dec 2026 15:15:38 GMT
ENV WORDPRESS_CLI_VERSION=3.0.1
# Thu, 17 Dec 2026 15:15:38 GMT
ENV WORDPRESS_CLI_SHA512=1483f4d6e463633adf961044b8dee3d231e74a5b44351cc37705ae42d48314262bd8f026218347211fab8b515d270f678d9665b97359de90c050403c70b6b66d
# Thu, 17 Dec 2026 15:15:38 GMT
RUN set -ex; 		apk add --no-cache --virtual .fetch-deps 		gnupg 	; 		curl -o /usr/local/bin/wp.gpg -fL "https://github.com/wp-cli/wp-cli/releases/download/v${WORDPRESS_CLI_VERSION}/wp-cli-${WORDPRESS_CLI_VERSION}.phar.gpg"; 		GNUPGHOME="$(mktemp -d)"; export GNUPGHOME; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$WORDPRESS_CLI_GPG_KEY"; 	gpg --batch --decrypt --output /usr/local/bin/wp /usr/local/bin/wp.gpg; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/wp.gpg; unset GNUPGHOME; 		echo "$WORDPRESS_CLI_SHA512 */usr/local/bin/wp" | sha512sum -c -; 	chmod +x /usr/local/bin/wp; 		apk del --no-network .fetch-deps; 		wp --allow-root --version # buildkit
# Thu, 17 Dec 2026 15:15:38 GMT
VOLUME [/var/www/html]
# Thu, 17 Dec 2026 15:15:38 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 17 Dec 2026 15:15:38 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 17 Dec 2026 15:15:38 GMT
USER www-data
# Thu, 17 Dec 2026 15:15:38 GMT
CMD ["wp" "shell"]
```

-	Layers:
	-	`sha256:a41bd753a09b7ed72d1914aefb9f61000832301f2027d58baee9489242c1d0cb`  
		Last Modified: Wed, 16 Dec 2026 01:13:48 GMT  
		Size: 4.2 MB (4209212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d1f30d138158a8e54edfa21d42f252970739ecbfbd77e14a3f5c6455eba9b187`  
		Last Modified: Thu, 17 Dec 2026 14:55:37 GMT  
		Size: 3.5 MB (3490881 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0a330d829471cf940dafe6c003bda05038dcc5adbf7d09d0dd143b9fda854bd3`  
		Last Modified: Thu, 17 Dec 2026 14:55:36 GMT  
		Size: 945.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b69c166b79dab5cf858e0b4bfa082fd87b0e27f8ffed1df99255eb7984c33cf1`  
		Last Modified: Thu, 17 Dec 2026 14:55:36 GMT  
		Size: 217.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6264656804cf776ee8adf6885d16d4056fc3a1b61172eb64e8fa4b5d622d92c9`  
		Last Modified: Thu, 17 Dec 2026 14:55:37 GMT  
		Size: 14.0 MB (14006455 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:464a3bb0bc23873cfaffd99c44ae21738b8b5798ecdbe5cdf736b05513c3f06f`  
		Last Modified: Thu, 17 Dec 2026 14:55:37 GMT  
		Size: 487.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a6248316da3d8325a479b950d60f8a421c755d0edb67328adab956c90747925e`  
		Last Modified: Thu, 17 Dec 2026 14:55:38 GMT  
		Size: 19.9 MB (19923938 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0c767f185c60c5d13bbbde68e46a3fa6b5521b783b411e7991d2f6113393f866`  
		Last Modified: Thu, 17 Dec 2026 14:55:38 GMT  
		Size: 2.4 KB (2448 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:01f16c04af6f979d1bb9db0c85fb728a4ca97ef4ab0772024d6e772e88d088ff`  
		Last Modified: Thu, 17 Dec 2026 14:55:38 GMT  
		Size: 22.2 KB (22188 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2559e618fe7a77d026c1a9c6e571c952be197d21678edc6481f34e92e5f666f8`  
		Last Modified: Thu, 17 Dec 2026 14:55:39 GMT  
		Size: 22.2 KB (22208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ce4f0b0a4c527ac5789cbd8be179afd42e351e6d31e1a8395e6bd316bf72eeb0`  
		Last Modified: Thu, 17 Dec 2026 15:15:47 GMT  
		Size: 11.7 MB (11707861 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:29f994be115b837c68370d76d8d26e09dda21a2fbfa9fb15b6df64b069c88758`  
		Last Modified: Thu, 17 Dec 2026 15:15:48 GMT  
		Size: 17.7 MB (17718138 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9ec1792dc73161740c50fc4c98ff7013eb371d948f2e8e7546b9dbd91b6548b6`  
		Last Modified: Thu, 17 Dec 2026 15:15:47 GMT  
		Size: 382.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:58ac35f58706fc61d42947eeb1299c37506eefa87684d78e7f2abd73341aa355`  
		Last Modified: Thu, 17 Dec 2026 15:15:47 GMT  
		Size: 1.3 MB (1273949 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:df4bd41cc0db15c3a663c14c577a97efc69675f1d3e7419059d1f68452d4e3c2`  
		Last Modified: Thu, 17 Dec 2026 15:15:48 GMT  
		Size: 403.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `wordpress:cli-3.0.1-php8.4` - unknown; unknown

```console
$ docker pull wordpress@sha256:25d4dfa2c47e5412b68546e39e0671e7d33152b378869db767ec9baaba6ba433
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **695.4 KB (695373 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bf28b011420b0e90dd650d9b2b22698267b0eb09c2ac493c25c23ee6afc6c60c`

```dockerfile
```

-	Layers:
	-	`sha256:e811be78780dbaa5d6d0555db121c225adfee7a58d3c8eb1cf37e8ea412fa336`  
		Last Modified: Thu, 17 Dec 2026 15:15:47 GMT  
		Size: 653.1 KB (653112 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a0e864d14c560dcb44f2a5560cca0574cbbba9c95030fca89e77d6eed000928f`  
		Last Modified: Thu, 17 Dec 2026 15:15:47 GMT  
		Size: 42.3 KB (42261 bytes)  
		MIME: application/vnd.in-toto+json

### `wordpress:cli-3.0.1-php8.4` - linux; 386

```console
$ docker pull wordpress@sha256:9e9e34f45bfb08cba9c29277c2362540cabce8626ecbfb476831b9c8851f4b58
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **73.2 MB (73212874 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fafd46062da200c247f0db34798bf3444dd9c404b4ecd64ba8f678699283862a`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["wp","shell"]`

```dockerfile
# Wed, 16 Dec 2026 01:12:37 GMT
ADD alpine-minirootfs-3.25.1-x86.tar.gz / # buildkit
# Wed, 16 Dec 2026 01:12:37 GMT
CMD ["/bin/sh"]
# Thu, 17 Dec 2026 14:53:30 GMT
ENV PHPIZE_DEPS=autoconf 		dpkg-dev dpkg 		file 		g++ 		gcc 		libc-dev 		make 		pkgconf 		re2c
# Thu, 17 Dec 2026 14:53:30 GMT
RUN apk add --no-cache 		ca-certificates 		curl 		openssl 		tar 		xz # buildkit
# Thu, 17 Dec 2026 14:53:30 GMT
RUN set -eux; 	adduser -u 82 -D -S -G www-data www-data # buildkit
# Thu, 17 Dec 2026 14:53:30 GMT
ENV PHP_INI_DIR=/usr/local/etc/php
# Thu, 17 Dec 2026 14:53:30 GMT
RUN set -eux; 	mkdir -p "$PHP_INI_DIR/conf.d"; 	[ ! -d /var/www/html ]; 	mkdir -p /var/www/html; 	chown www-data:www-data /var/www/html; 	chmod 1777 /var/www/html # buildkit
# Thu, 17 Dec 2026 14:53:30 GMT
ENV PHP_CFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Thu, 17 Dec 2026 14:53:30 GMT
ENV PHP_CPPFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Thu, 17 Dec 2026 14:53:30 GMT
ENV PHP_LDFLAGS=-Wl,-O1 -pie
# Thu, 17 Dec 2026 14:53:30 GMT
ENV GPG_KEYS=AFD8691FDAEDF03BDF6E460563F15A9B715376CA 9D7F99A0CB8F05C8A6958D6256A97AF7600A39A6 0616E93D95AF471243E26761770426E17EBBB3DD
# Thu, 17 Dec 2026 14:53:30 GMT
ENV PHP_VERSION=8.4.29
# Thu, 17 Dec 2026 14:53:30 GMT
ENV PHP_URL=https://www.php.net/distributions/php-8.4.29.tar.xz PHP_ASC_URL=https://www.php.net/distributions/php-8.4.29.tar.xz.asc
# Thu, 17 Dec 2026 14:53:30 GMT
ENV PHP_SHA256=f9b561a9990affaf48d0bec376a6b8c15c3324db0eac178b2a90a31bd285db47
# Thu, 17 Dec 2026 14:53:35 GMT
RUN set -eux; 		apk add --no-cache --virtual .fetch-deps gnupg; 		mkdir -p /usr/src; 	cd /usr/src; 		curl -fsSL -o php.tar.xz "$PHP_URL"; 		if [ -n "$PHP_SHA256" ]; then 		echo "$PHP_SHA256 *php.tar.xz" | sha256sum -c -; 	fi; 		curl -fsSL -o php.tar.xz.asc "$PHP_ASC_URL"; 	export GNUPGHOME="$(mktemp -d)"; 	for key in $GPG_KEYS; do 		gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	done; 	gpg --batch --verify php.tar.xz.asc php.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		apk del --no-network .fetch-deps # buildkit
# Thu, 17 Dec 2026 14:53:35 GMT
COPY docker-php-source /usr/local/bin/ # buildkit
# Thu, 17 Dec 2026 14:57:04 GMT
RUN set -eux; 	apk add --no-cache --virtual .build-deps 		$PHPIZE_DEPS 		argon2-dev 		coreutils 		curl-dev 		gnu-libiconv-dev 		libsodium-dev 		libxml2-dev 		linux-headers 		oniguruma-dev 		openssl-dev 		readline-dev 		sqlite-dev 	; 		rm -vf /usr/include/iconv.h; 		export 		CFLAGS="$PHP_CFLAGS" 		CPPFLAGS="$PHP_CPPFLAGS" 		LDFLAGS="$PHP_LDFLAGS" 		PHP_BUILD_PROVIDER='https://github.com/docker-library/php' 		PHP_UNAME='Linux - Docker' 	; 	docker-php-source extract; 	cd /usr/src/php; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		'i686-linux-'*) 			export 				CFLAGS="$CFLAGS -msse2 -mfpmath=sse" 				CPPFLAGS="$CPPFLAGS -msse2 -mfpmath=sse" 			; 			;; 	esac; 	test "$PHP_INI_DIR" != "${PHP_INI_DIR%/php}"; 	./configure 		--build="$gnuArch" 		--sysconfdir="${PHP_INI_DIR%/php}" 		--with-config-file-path="$PHP_INI_DIR" 		--with-config-file-scan-dir="$PHP_INI_DIR/conf.d" 				--enable-option-checking=fatal 				--with-mhash 				--with-pic 				--enable-mbstring 		--enable-mysqlnd 		--with-password-argon2 		--with-sodium=shared 		--with-pdo-sqlite=/usr 		--with-sqlite3=/usr 				--with-curl 		--with-iconv=/usr 		--with-openssl 		--with-readline 		--with-zlib 				--enable-phpdbg 		--enable-phpdbg-readline 				--with-pear 			; 	make -j "$(nproc)"; 	find -type f -name '*.a' -delete; 	make install; 	find 		/usr/local 		-type f 		-perm '/0111' 		-exec sh -euxc ' 			strip --strip-all "$@" || : 		' -- '{}' + 	; 	make clean; 		cp -v php.ini-* "$PHP_INI_DIR/"; 		cd /; 	docker-php-source delete; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-cache $runDeps; 		apk del --no-network .build-deps; 		pecl update-channels; 	rm -rf /tmp/pear ~/.pearrc; 		php --version # buildkit
# Thu, 17 Dec 2026 14:57:04 GMT
COPY docker-php-ext-* docker-php-entrypoint /usr/local/bin/ # buildkit
# Thu, 17 Dec 2026 14:57:04 GMT
RUN docker-php-ext-enable opcache # buildkit
# Thu, 17 Dec 2026 14:57:05 GMT
RUN docker-php-ext-enable sodium # buildkit
# Thu, 17 Dec 2026 14:57:05 GMT
ENTRYPOINT ["docker-php-entrypoint"]
# Thu, 17 Dec 2026 14:57:05 GMT
CMD ["php" "-a"]
# Thu, 17 Dec 2026 15:13:42 GMT
RUN apk add --no-cache 		bash 		less 		mysql-client # buildkit
# Thu, 17 Dec 2026 15:13:42 GMT
RUN set -ex; 	mkdir -p /var/www/html; 	chown -R www-data:www-data /var/www/html # buildkit
# Thu, 17 Dec 2026 15:13:42 GMT
WORKDIR /var/www/html
# Thu, 17 Dec 2026 15:14:30 GMT
RUN set -ex; 		apk add --no-cache --virtual .build-deps 		$PHPIZE_DEPS 		freetype-dev 		icu-dev 		imagemagick-dev libheif-dev 		libavif-dev 		libjpeg-turbo-dev 		libpng-dev 		libwebp-dev 		libzip-dev 	; 		docker-php-ext-configure gd 		--with-avif 		--with-freetype 		--with-jpeg 		--with-webp 	; 	docker-php-ext-install -j "$(nproc)" 		bcmath 		exif 		gd 		intl 		mysqli 		zip 	; 	pecl install imagick-3.8.1; 	docker-php-ext-enable imagick; 	rm -r /tmp/pear; 		out="$(php -r 'exit(0);')"; 	[ -z "$out" ]; 	err="$(php -r 'exit(0);' 3>&1 1>&2 2>&3)"; 	[ -z "$err" ]; 		extDir="$(php -r 'echo ini_get("extension_dir");')"; 	[ -d "$extDir" ]; 	runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive "$extDir" 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .wordpress-phpexts-rundeps $runDeps; 	apk del --no-network .build-deps; 		! { ldd "$extDir"/*.so | grep 'not found'; }; 	err="$(php --version 3>&1 1>&2 2>&3)"; 	[ -z "$err" ] # buildkit
# Thu, 17 Dec 2026 15:14:31 GMT
RUN set -eux; 	{ 		echo 'error_reporting = E_ERROR | E_WARNING | E_PARSE | E_CORE_ERROR | E_CORE_WARNING | E_COMPILE_ERROR | E_COMPILE_WARNING | E_RECOVERABLE_ERROR'; 		echo 'display_errors = Off'; 		echo 'display_startup_errors = Off'; 		echo 'log_errors = On'; 		echo 'error_log = /dev/stderr'; 		echo 'log_errors_max_len = 1024'; 		echo 'ignore_repeated_errors = On'; 		echo 'ignore_repeated_source = Off'; 		echo 'html_errors = Off'; 	} > "$PHP_INI_DIR/conf.d/error-logging.ini" # buildkit
# Thu, 17 Dec 2026 15:14:33 GMT
ENV WORDPRESS_CLI_GPG_KEY=63AF7AA15067C05616FDDD88A3A2E8F226F0BC06
# Thu, 17 Dec 2026 15:14:33 GMT
ENV WORDPRESS_CLI_VERSION=3.0.1
# Thu, 17 Dec 2026 15:14:33 GMT
ENV WORDPRESS_CLI_SHA512=1483f4d6e463633adf961044b8dee3d231e74a5b44351cc37705ae42d48314262bd8f026218347211fab8b515d270f678d9665b97359de90c050403c70b6b66d
# Thu, 17 Dec 2026 15:14:33 GMT
RUN set -ex; 		apk add --no-cache --virtual .fetch-deps 		gnupg 	; 		curl -o /usr/local/bin/wp.gpg -fL "https://github.com/wp-cli/wp-cli/releases/download/v${WORDPRESS_CLI_VERSION}/wp-cli-${WORDPRESS_CLI_VERSION}.phar.gpg"; 		GNUPGHOME="$(mktemp -d)"; export GNUPGHOME; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$WORDPRESS_CLI_GPG_KEY"; 	gpg --batch --decrypt --output /usr/local/bin/wp /usr/local/bin/wp.gpg; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/wp.gpg; unset GNUPGHOME; 		echo "$WORDPRESS_CLI_SHA512 */usr/local/bin/wp" | sha512sum -c -; 	chmod +x /usr/local/bin/wp; 		apk del --no-network .fetch-deps; 		wp --allow-root --version # buildkit
# Thu, 17 Dec 2026 15:14:33 GMT
VOLUME [/var/www/html]
# Thu, 17 Dec 2026 15:14:33 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 17 Dec 2026 15:14:33 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 17 Dec 2026 15:14:33 GMT
USER www-data
# Thu, 17 Dec 2026 15:14:33 GMT
CMD ["wp" "shell"]
```

-	Layers:
	-	`sha256:8d55b18cae02c445238bb1368423f924a6b74b9e8568a68f85e1f460fa651d67`  
		Last Modified: Wed, 16 Dec 2026 01:12:42 GMT  
		Size: 3.7 MB (3696229 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2680dadfa5b8674eed9b8fa4633e254bb1d4b5423d49c20d5bffb9246ad5bdc8`  
		Last Modified: Thu, 17 Dec 2026 14:56:56 GMT  
		Size: 3.5 MB (3519297 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f5ff4c0440382af9cd0fc42239821d03b7d578df92acaaa79ccf0efd00ade390`  
		Last Modified: Thu, 17 Dec 2026 14:56:56 GMT  
		Size: 943.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:86b7d1c75b538ca92cc51906ce804d8b437fc8fe8d54fccf1f34192c1b8a3c46`  
		Last Modified: Thu, 17 Dec 2026 14:56:56 GMT  
		Size: 214.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d3129bef27958b7b72f16a4c2e4c99d4fa3300f2bb866fb2f0b4f6179da14757`  
		Last Modified: Thu, 17 Dec 2026 14:57:13 GMT  
		Size: 14.0 MB (14006443 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:11e8b93fa068a883f7b831fe3dbf705b351fe433e432e86c376fe19ee336551b`  
		Last Modified: Thu, 17 Dec 2026 14:57:13 GMT  
		Size: 486.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2f5b76bac64f7bf04e68dea019d081cf42fdb412d50b46a633bd1cf41eb6ddad`  
		Last Modified: Thu, 17 Dec 2026 14:57:14 GMT  
		Size: 21.0 MB (21004643 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8ddaee61c49759906e06d6ab1e92b45ca3cdbfe446c1f3fbb0d18e8c1d043846`  
		Last Modified: Thu, 17 Dec 2026 14:57:13 GMT  
		Size: 2.4 KB (2448 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:076ecb251916443b94c58a80fda0e47555fb443cb18f431eae31d20032bfc4c0`  
		Last Modified: Thu, 17 Dec 2026 14:57:14 GMT  
		Size: 22.4 KB (22380 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6182e0f87fe6833274001843519f660cda023e889b6569654342d9be17bf9aef`  
		Last Modified: Thu, 17 Dec 2026 14:57:14 GMT  
		Size: 22.4 KB (22397 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ff0482bff0534b5e9901d100eb712962d92001d32bb28260fb8c86a6c50a3e2b`  
		Last Modified: Thu, 17 Dec 2026 15:14:42 GMT  
		Size: 11.9 MB (11930657 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:939a8a2208b934d18e783edc442be6bc70c27d5a88ba160bef31a696a647a27a`  
		Last Modified: Thu, 17 Dec 2026 15:14:42 GMT  
		Size: 17.7 MB (17731926 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:628f6320c7438095c0fd6f7e37a5aad0ca75aebaddd367838d0a3d57a5297e63`  
		Last Modified: Thu, 17 Dec 2026 15:14:41 GMT  
		Size: 390.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fe44c148e652c25e79144ed6d8b549965629f21a23bbef4fa6eebf5ba528430a`  
		Last Modified: Thu, 17 Dec 2026 15:14:42 GMT  
		Size: 1.3 MB (1273951 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f19d470f13e14366184d1b2198696758c81ae0d3d6b27dabf78936ddf504d407`  
		Last Modified: Thu, 17 Dec 2026 15:14:43 GMT  
		Size: 406.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `wordpress:cli-3.0.1-php8.4` - unknown; unknown

```console
$ docker pull wordpress@sha256:2492d17a56d4625f8d7357c3ca0988ba7180f0ca405dff79124de87a76c08678
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **696.6 KB (696631 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:df642f11c0bfaebc90720f613ad0bc69a8c13c6b35683cb37b289e735fa17d01`

```dockerfile
```

-	Layers:
	-	`sha256:a5564950819b1f8e134222476ebdf9410e3d24528bf2e690005128c22a36d10c`  
		Last Modified: Thu, 17 Dec 2026 15:14:41 GMT  
		Size: 654.6 KB (654574 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7eabcf8b768797099f17cc22401ff070fb7de69d37d77b2f6e1cfd7812527d66`  
		Last Modified: Thu, 17 Dec 2026 15:14:41 GMT  
		Size: 42.1 KB (42057 bytes)  
		MIME: application/vnd.in-toto+json

### `wordpress:cli-3.0.1-php8.4` - linux; ppc64le

```console
$ docker pull wordpress@sha256:92540fa99428cc5fd71e4549e7a9ad1af631d334d3ebfadcb302c6c39774053a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **75.2 MB (75245992 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:62d86f721bd0b892ff6a04bdc4b190b3b6c28b810a1b2a963b2f5cac875d1023`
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
ENV GPG_KEYS=AFD8691FDAEDF03BDF6E460563F15A9B715376CA 9D7F99A0CB8F05C8A6958D6256A97AF7600A39A6 0616E93D95AF471243E26761770426E17EBBB3DD
# Wed, 16 Dec 2026 02:32:23 GMT
ENV PHP_VERSION=8.4.28
# Wed, 16 Dec 2026 02:32:23 GMT
ENV PHP_URL=https://www.php.net/distributions/php-8.4.28.tar.xz PHP_ASC_URL=https://www.php.net/distributions/php-8.4.28.tar.xz.asc
# Wed, 16 Dec 2026 02:32:23 GMT
ENV PHP_SHA256=0c8ec360e5dd8154f270b2fd50cd44ecc824e6ee39c85f911312b80d4daecd72
# Wed, 16 Dec 2026 03:16:04 GMT
RUN set -eux; 		apk add --no-cache --virtual .fetch-deps gnupg; 		mkdir -p /usr/src; 	cd /usr/src; 		curl -fsSL -o php.tar.xz "$PHP_URL"; 		if [ -n "$PHP_SHA256" ]; then 		echo "$PHP_SHA256 *php.tar.xz" | sha256sum -c -; 	fi; 		curl -fsSL -o php.tar.xz.asc "$PHP_ASC_URL"; 	export GNUPGHOME="$(mktemp -d)"; 	for key in $GPG_KEYS; do 		gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	done; 	gpg --batch --verify php.tar.xz.asc php.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		apk del --no-network .fetch-deps # buildkit
# Wed, 16 Dec 2026 03:16:04 GMT
COPY docker-php-source /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 03:21:15 GMT
RUN set -eux; 	apk add --no-cache --virtual .build-deps 		$PHPIZE_DEPS 		argon2-dev 		coreutils 		curl-dev 		gnu-libiconv-dev 		libsodium-dev 		libxml2-dev 		linux-headers 		oniguruma-dev 		openssl-dev 		readline-dev 		sqlite-dev 	; 		rm -vf /usr/include/iconv.h; 		export 		CFLAGS="$PHP_CFLAGS" 		CPPFLAGS="$PHP_CPPFLAGS" 		LDFLAGS="$PHP_LDFLAGS" 		PHP_BUILD_PROVIDER='https://github.com/docker-library/php' 		PHP_UNAME='Linux - Docker' 	; 	docker-php-source extract; 	cd /usr/src/php; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		'i686-linux-'*) 			export 				CFLAGS="$CFLAGS -msse2 -mfpmath=sse" 				CPPFLAGS="$CPPFLAGS -msse2 -mfpmath=sse" 			; 			;; 	esac; 	test "$PHP_INI_DIR" != "${PHP_INI_DIR%/php}"; 	./configure 		--build="$gnuArch" 		--sysconfdir="${PHP_INI_DIR%/php}" 		--with-config-file-path="$PHP_INI_DIR" 		--with-config-file-scan-dir="$PHP_INI_DIR/conf.d" 				--enable-option-checking=fatal 				--with-mhash 				--with-pic 				--enable-mbstring 		--enable-mysqlnd 		--with-password-argon2 		--with-sodium=shared 		--with-pdo-sqlite=/usr 		--with-sqlite3=/usr 				--with-curl 		--with-iconv=/usr 		--with-openssl 		--with-readline 		--with-zlib 				--enable-phpdbg 		--enable-phpdbg-readline 				--with-pear 			; 	make -j "$(nproc)"; 	find -type f -name '*.a' -delete; 	make install; 	find 		/usr/local 		-type f 		-perm '/0111' 		-exec sh -euxc ' 			strip --strip-all "$@" || : 		' -- '{}' + 	; 	make clean; 		cp -v php.ini-* "$PHP_INI_DIR/"; 		cd /; 	docker-php-source delete; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-cache $runDeps; 		apk del --no-network .build-deps; 		pecl update-channels; 	rm -rf /tmp/pear ~/.pearrc; 		php --version # buildkit
# Wed, 16 Dec 2026 03:21:15 GMT
COPY docker-php-ext-* docker-php-entrypoint /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 03:21:17 GMT
RUN docker-php-ext-enable opcache # buildkit
# Wed, 16 Dec 2026 03:21:19 GMT
RUN docker-php-ext-enable sodium # buildkit
# Wed, 16 Dec 2026 03:21:19 GMT
ENTRYPOINT ["docker-php-entrypoint"]
# Wed, 16 Dec 2026 03:21:19 GMT
CMD ["php" "-a"]
# Wed, 16 Dec 2026 07:11:05 GMT
RUN apk add --no-cache 		bash 		less 		mysql-client # buildkit
# Wed, 16 Dec 2026 07:11:05 GMT
RUN set -ex; 	mkdir -p /var/www/html; 	chown -R www-data:www-data /var/www/html # buildkit
# Wed, 16 Dec 2026 07:11:06 GMT
WORKDIR /var/www/html
# Wed, 16 Dec 2026 07:12:54 GMT
RUN set -ex; 		apk add --no-cache --virtual .build-deps 		$PHPIZE_DEPS 		freetype-dev 		icu-dev 		imagemagick-dev libheif-dev 		libavif-dev 		libjpeg-turbo-dev 		libpng-dev 		libwebp-dev 		libzip-dev 	; 		docker-php-ext-configure gd 		--with-avif 		--with-freetype 		--with-jpeg 		--with-webp 	; 	docker-php-ext-install -j "$(nproc)" 		bcmath 		exif 		gd 		intl 		mysqli 		zip 	; 	pecl install imagick-3.8.1; 	docker-php-ext-enable imagick; 	rm -r /tmp/pear; 		out="$(php -r 'exit(0);')"; 	[ -z "$out" ]; 	err="$(php -r 'exit(0);' 3>&1 1>&2 2>&3)"; 	[ -z "$err" ]; 		extDir="$(php -r 'echo ini_get("extension_dir");')"; 	[ -d "$extDir" ]; 	runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive "$extDir" 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .wordpress-phpexts-rundeps $runDeps; 	apk del --no-network .build-deps; 		! { ldd "$extDir"/*.so | grep 'not found'; }; 	err="$(php --version 3>&1 1>&2 2>&3)"; 	[ -z "$err" ] # buildkit
# Wed, 16 Dec 2026 07:12:55 GMT
RUN set -eux; 	{ 		echo 'error_reporting = E_ERROR | E_WARNING | E_PARSE | E_CORE_ERROR | E_CORE_WARNING | E_COMPILE_ERROR | E_COMPILE_WARNING | E_RECOVERABLE_ERROR'; 		echo 'display_errors = Off'; 		echo 'display_startup_errors = Off'; 		echo 'log_errors = On'; 		echo 'error_log = /dev/stderr'; 		echo 'log_errors_max_len = 1024'; 		echo 'ignore_repeated_errors = On'; 		echo 'ignore_repeated_source = Off'; 		echo 'html_errors = Off'; 	} > "$PHP_INI_DIR/conf.d/error-logging.ini" # buildkit
# Wed, 16 Dec 2026 07:12:59 GMT
ENV WORDPRESS_CLI_GPG_KEY=63AF7AA15067C05616FDDD88A3A2E8F226F0BC06
# Wed, 16 Dec 2026 07:12:59 GMT
ENV WORDPRESS_CLI_VERSION=3.0.1
# Wed, 16 Dec 2026 07:12:59 GMT
ENV WORDPRESS_CLI_SHA512=1483f4d6e463633adf961044b8dee3d231e74a5b44351cc37705ae42d48314262bd8f026218347211fab8b515d270f678d9665b97359de90c050403c70b6b66d
# Wed, 16 Dec 2026 07:12:59 GMT
RUN set -ex; 		apk add --no-cache --virtual .fetch-deps 		gnupg 	; 		curl -o /usr/local/bin/wp.gpg -fL "https://github.com/wp-cli/wp-cli/releases/download/v${WORDPRESS_CLI_VERSION}/wp-cli-${WORDPRESS_CLI_VERSION}.phar.gpg"; 		GNUPGHOME="$(mktemp -d)"; export GNUPGHOME; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$WORDPRESS_CLI_GPG_KEY"; 	gpg --batch --decrypt --output /usr/local/bin/wp /usr/local/bin/wp.gpg; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/wp.gpg; unset GNUPGHOME; 		echo "$WORDPRESS_CLI_SHA512 */usr/local/bin/wp" | sha512sum -c -; 	chmod +x /usr/local/bin/wp; 		apk del --no-network .fetch-deps; 		wp --allow-root --version # buildkit
# Wed, 16 Dec 2026 07:12:59 GMT
VOLUME [/var/www/html]
# Wed, 16 Dec 2026 07:13:00 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 16 Dec 2026 07:13:00 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 16 Dec 2026 07:13:00 GMT
USER www-data
# Wed, 16 Dec 2026 07:13:00 GMT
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
	-	`sha256:513a8f6b604aaad9c05b8bf22aadfc5c5ade223be6f24b0a91bd3d256a3f55eb`  
		Last Modified: Wed, 16 Dec 2026 03:21:40 GMT  
		Size: 13.9 MB (13934076 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1ccd6850a5bdefd170137f2a4c73db0424db998ac6ddcde9fe2611870ed48230`  
		Last Modified: Wed, 16 Dec 2026 03:21:40 GMT  
		Size: 490.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:360c2938910c24db5ddcaaec2d9b39e98e6eff02615fb638a9ff11ff20271374`  
		Last Modified: Wed, 16 Dec 2026 03:21:41 GMT  
		Size: 21.6 MB (21568070 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3fafc5e2e793045624069f0fbaec36555fef1b43e52b68aacca246b8d2095a02`  
		Last Modified: Wed, 16 Dec 2026 03:21:40 GMT  
		Size: 2.4 KB (2447 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dbc979e91bf54a32c244cd30fe2bb87e998daafcf50f6b969a204c31c1fddcf5`  
		Last Modified: Wed, 16 Dec 2026 03:21:41 GMT  
		Size: 22.2 KB (22204 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:496980c064972fc18abd3a46e620c189a655c862c9e3857c77131d62a1bc16ba`  
		Last Modified: Wed, 16 Dec 2026 03:21:41 GMT  
		Size: 22.2 KB (22223 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5ff1c85701df9ffb0c870de0e6f6b81f5d66d9d3f415db0317df7766614e686e`  
		Last Modified: Wed, 16 Dec 2026 07:13:18 GMT  
		Size: 12.4 MB (12449294 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:28345c2fe00b80b6c5ec2e1aa0bb7d02f69957f0e551e47bfb82c38ad7256b12`  
		Last Modified: Wed, 16 Dec 2026 07:13:18 GMT  
		Size: 18.5 MB (18474132 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:74a3fb7c72d6a0042870545518580fc3d490f1c905191887126b3e4444986457`  
		Last Modified: Wed, 16 Dec 2026 07:13:18 GMT  
		Size: 390.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3b7ea271ddfb5a9b63ad7a4a2bb163153bac75549798650f3d1d41638fcefb0b`  
		Last Modified: Wed, 16 Dec 2026 07:13:18 GMT  
		Size: 1.3 MB (1273991 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2d3a2c1014a2a36c69df40a3d78b0f7158cb0145a874857916cde717cf87dcb7`  
		Last Modified: Wed, 16 Dec 2026 07:13:19 GMT  
		Size: 405.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `wordpress:cli-3.0.1-php8.4` - unknown; unknown

```console
$ docker pull wordpress@sha256:e128330d4f9fb41ad879a65e2bf466fda51ee93a45fcbd2cd0cf43248a9f2e47
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **695.2 KB (695238 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c23cfa1a776f8dd03a1af149e70c3547c77deb887ac499662e17c458ff84337d`

```dockerfile
```

-	Layers:
	-	`sha256:f4f32432ae6856b261bebe907c2594db7880b84149682e719d5284f5b8450449`  
		Last Modified: Wed, 16 Dec 2026 07:13:18 GMT  
		Size: 653.1 KB (653089 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:50b3aa723c266a8f229f595e6b9a7e03e48ff3ea456c5c1f3a5690bf843be440`  
		Last Modified: Wed, 16 Dec 2026 07:13:17 GMT  
		Size: 42.1 KB (42149 bytes)  
		MIME: application/vnd.in-toto+json

### `wordpress:cli-3.0.1-php8.4` - linux; riscv64

```console
$ docker pull wordpress@sha256:886f3fd9983f4f5268bb3bdfc474d58fa21b1522ccd640d7bceb05cdd3409ef9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **70.2 MB (70165890 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:29e8678a70c9077faed83505d4b25a9dade97d0918ff93da5136cd71e32609c1`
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
# Fri, 11 Dec 2026 05:16:52 GMT
RUN apk add --no-cache 		bash 		less 		mysql-client # buildkit
# Fri, 11 Dec 2026 05:16:53 GMT
RUN set -ex; 	mkdir -p /var/www/html; 	chown -R www-data:www-data /var/www/html # buildkit
# Fri, 11 Dec 2026 05:16:53 GMT
WORKDIR /var/www/html
# Fri, 11 Dec 2026 05:33:30 GMT
RUN set -ex; 		apk add --no-cache --virtual .build-deps 		$PHPIZE_DEPS 		freetype-dev 		icu-dev 		imagemagick-dev libheif-dev 		libavif-dev 		libjpeg-turbo-dev 		libpng-dev 		libwebp-dev 		libzip-dev 	; 		docker-php-ext-configure gd 		--with-avif 		--with-freetype 		--with-jpeg 		--with-webp 	; 	docker-php-ext-install -j "$(nproc)" 		bcmath 		exif 		gd 		intl 		mysqli 		zip 	; 	pecl install imagick-3.8.1; 	docker-php-ext-enable imagick; 	rm -r /tmp/pear; 		out="$(php -r 'exit(0);')"; 	[ -z "$out" ]; 	err="$(php -r 'exit(0);' 3>&1 1>&2 2>&3)"; 	[ -z "$err" ]; 		extDir="$(php -r 'echo ini_get("extension_dir");')"; 	[ -d "$extDir" ]; 	runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive "$extDir" 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .wordpress-phpexts-rundeps $runDeps; 	apk del --no-network .build-deps; 		! { ldd "$extDir"/*.so | grep 'not found'; }; 	err="$(php --version 3>&1 1>&2 2>&3)"; 	[ -z "$err" ] # buildkit
# Fri, 11 Dec 2026 05:33:30 GMT
RUN set -eux; 	{ 		echo 'error_reporting = E_ERROR | E_WARNING | E_PARSE | E_CORE_ERROR | E_CORE_WARNING | E_COMPILE_ERROR | E_COMPILE_WARNING | E_RECOVERABLE_ERROR'; 		echo 'display_errors = Off'; 		echo 'display_startup_errors = Off'; 		echo 'log_errors = On'; 		echo 'error_log = /dev/stderr'; 		echo 'log_errors_max_len = 1024'; 		echo 'ignore_repeated_errors = On'; 		echo 'ignore_repeated_source = Off'; 		echo 'html_errors = Off'; 	} > "$PHP_INI_DIR/conf.d/error-logging.ini" # buildkit
# Fri, 11 Dec 2026 05:33:41 GMT
ENV WORDPRESS_CLI_GPG_KEY=63AF7AA15067C05616FDDD88A3A2E8F226F0BC06
# Fri, 11 Dec 2026 05:33:41 GMT
ENV WORDPRESS_CLI_VERSION=3.0.1
# Fri, 11 Dec 2026 05:33:41 GMT
ENV WORDPRESS_CLI_SHA512=1483f4d6e463633adf961044b8dee3d231e74a5b44351cc37705ae42d48314262bd8f026218347211fab8b515d270f678d9665b97359de90c050403c70b6b66d
# Fri, 11 Dec 2026 05:33:41 GMT
RUN set -ex; 		apk add --no-cache --virtual .fetch-deps 		gnupg 	; 		curl -o /usr/local/bin/wp.gpg -fL "https://github.com/wp-cli/wp-cli/releases/download/v${WORDPRESS_CLI_VERSION}/wp-cli-${WORDPRESS_CLI_VERSION}.phar.gpg"; 		GNUPGHOME="$(mktemp -d)"; export GNUPGHOME; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$WORDPRESS_CLI_GPG_KEY"; 	gpg --batch --decrypt --output /usr/local/bin/wp /usr/local/bin/wp.gpg; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/wp.gpg; unset GNUPGHOME; 		echo "$WORDPRESS_CLI_SHA512 */usr/local/bin/wp" | sha512sum -c -; 	chmod +x /usr/local/bin/wp; 		apk del --no-network .fetch-deps; 		wp --allow-root --version # buildkit
# Fri, 11 Dec 2026 05:33:41 GMT
VOLUME [/var/www/html]
# Fri, 11 Dec 2026 05:33:41 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 11 Dec 2026 05:33:41 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 11 Dec 2026 05:33:41 GMT
USER www-data
# Fri, 11 Dec 2026 05:33:41 GMT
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
	-	`sha256:2046900c560db40afda8515737b13a971a5c518df7b31e97e6dc69854221a526`  
		Last Modified: Fri, 11 Dec 2026 05:35:07 GMT  
		Size: 12.2 MB (12209296 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:056bca3623023c4cf8730d5fea3382a96e6b23602795a34ca58f9cab10211fca`  
		Last Modified: Fri, 11 Dec 2026 05:35:08 GMT  
		Size: 15.8 MB (15752799 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:37487c9d0ced43f88e10806dad4e52dd755e4450e017ca06d7baa89f1bb3d3d5`  
		Last Modified: Fri, 11 Dec 2026 05:35:04 GMT  
		Size: 392.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1bcbb1fb9a32c0277032bdcea7c958172226c5ccba1cdd5d1c06c7a5209e07c3`  
		Last Modified: Fri, 11 Dec 2026 05:35:05 GMT  
		Size: 1.3 MB (1274030 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d26c2aa19de2d581baefc519ce69f80d7e747a8314f5947f4360528cb9eb8f67`  
		Last Modified: Fri, 11 Dec 2026 05:35:06 GMT  
		Size: 408.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `wordpress:cli-3.0.1-php8.4` - unknown; unknown

```console
$ docker pull wordpress@sha256:81d34fc5d6a99999ad27d6975d5a03897cfda02c348b1f2b51b53f1b07e7b64f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **662.8 KB (662777 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f197fff5de39b143c9aa77e2fa87d6d1ae6c7e3c5ba96a99467dbc6b49b4ca65`

```dockerfile
```

-	Layers:
	-	`sha256:a5c534486076ea94092f6d161247c886ff1f2ab957acb4282d3e956ab14beb7d`  
		Last Modified: Fri, 11 Dec 2026 05:35:04 GMT  
		Size: 620.6 KB (620628 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a1b6bea366ddb173838e4690c4f4ce6229328f8b13eaf08ade72fc7ff9a38653`  
		Last Modified: Fri, 11 Dec 2026 05:35:04 GMT  
		Size: 42.1 KB (42149 bytes)  
		MIME: application/vnd.in-toto+json

### `wordpress:cli-3.0.1-php8.4` - linux; s390x

```console
$ docker pull wordpress@sha256:92b12e3c562fc485aa5bd6b442999d76f7790edd6e24746b2950efe89608f7dd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **74.2 MB (74163049 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:025cc0b6a72a5b435b49bc7b73aa848e2a8e563ff4e7f7db8d26b5e087308a36`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["wp","shell"]`

```dockerfile
# Wed, 16 Dec 2026 02:15:35 GMT
ADD alpine-minirootfs-3.25.1-s390x.tar.gz / # buildkit
# Wed, 16 Dec 2026 02:15:35 GMT
CMD ["/bin/sh"]
# Wed, 16 Dec 2026 03:23:46 GMT
ENV PHPIZE_DEPS=autoconf 		dpkg-dev dpkg 		file 		g++ 		gcc 		libc-dev 		make 		pkgconf 		re2c
# Wed, 16 Dec 2026 03:23:46 GMT
RUN apk add --no-cache 		ca-certificates 		curl 		openssl 		tar 		xz # buildkit
# Wed, 16 Dec 2026 03:23:47 GMT
RUN set -eux; 	adduser -u 82 -D -S -G www-data www-data # buildkit
# Wed, 16 Dec 2026 03:23:47 GMT
ENV PHP_INI_DIR=/usr/local/etc/php
# Wed, 16 Dec 2026 03:23:47 GMT
RUN set -eux; 	mkdir -p "$PHP_INI_DIR/conf.d"; 	[ ! -d /var/www/html ]; 	mkdir -p /var/www/html; 	chown www-data:www-data /var/www/html; 	chmod 1777 /var/www/html # buildkit
# Wed, 16 Dec 2026 03:23:47 GMT
ENV PHP_CFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Wed, 16 Dec 2026 03:23:47 GMT
ENV PHP_CPPFLAGS=-fstack-protector-strong -fpic -fpie -O2 -D_LARGEFILE_SOURCE -D_FILE_OFFSET_BITS=64
# Wed, 16 Dec 2026 03:23:47 GMT
ENV PHP_LDFLAGS=-Wl,-O1 -pie
# Wed, 16 Dec 2026 03:23:47 GMT
ENV GPG_KEYS=AFD8691FDAEDF03BDF6E460563F15A9B715376CA 9D7F99A0CB8F05C8A6958D6256A97AF7600A39A6 0616E93D95AF471243E26761770426E17EBBB3DD
# Wed, 16 Dec 2026 03:23:47 GMT
ENV PHP_VERSION=8.4.29
# Wed, 16 Dec 2026 03:23:47 GMT
ENV PHP_URL=https://www.php.net/distributions/php-8.4.29.tar.xz PHP_ASC_URL=https://www.php.net/distributions/php-8.4.29.tar.xz.asc
# Wed, 16 Dec 2026 03:23:47 GMT
ENV PHP_SHA256=f9b561a9990affaf48d0bec376a6b8c15c3324db0eac178b2a90a31bd285db47
# Thu, 17 Dec 2026 15:10:16 GMT
RUN set -eux; 		apk add --no-cache --virtual .fetch-deps gnupg; 		mkdir -p /usr/src; 	cd /usr/src; 		curl -fsSL -o php.tar.xz "$PHP_URL"; 		if [ -n "$PHP_SHA256" ]; then 		echo "$PHP_SHA256 *php.tar.xz" | sha256sum -c -; 	fi; 		curl -fsSL -o php.tar.xz.asc "$PHP_ASC_URL"; 	export GNUPGHOME="$(mktemp -d)"; 	for key in $GPG_KEYS; do 		gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$key"; 	done; 	gpg --batch --verify php.tar.xz.asc php.tar.xz; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME"; 		apk del --no-network .fetch-deps # buildkit
# Thu, 17 Dec 2026 15:10:16 GMT
COPY docker-php-source /usr/local/bin/ # buildkit
# Thu, 17 Dec 2026 15:15:18 GMT
RUN set -eux; 	apk add --no-cache --virtual .build-deps 		$PHPIZE_DEPS 		argon2-dev 		coreutils 		curl-dev 		gnu-libiconv-dev 		libsodium-dev 		libxml2-dev 		linux-headers 		oniguruma-dev 		openssl-dev 		readline-dev 		sqlite-dev 	; 		rm -vf /usr/include/iconv.h; 		export 		CFLAGS="$PHP_CFLAGS" 		CPPFLAGS="$PHP_CPPFLAGS" 		LDFLAGS="$PHP_LDFLAGS" 		PHP_BUILD_PROVIDER='https://github.com/docker-library/php' 		PHP_UNAME='Linux - Docker' 	; 	docker-php-source extract; 	cd /usr/src/php; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	case "$gnuArch" in 		'i686-linux-'*) 			export 				CFLAGS="$CFLAGS -msse2 -mfpmath=sse" 				CPPFLAGS="$CPPFLAGS -msse2 -mfpmath=sse" 			; 			;; 	esac; 	test "$PHP_INI_DIR" != "${PHP_INI_DIR%/php}"; 	./configure 		--build="$gnuArch" 		--sysconfdir="${PHP_INI_DIR%/php}" 		--with-config-file-path="$PHP_INI_DIR" 		--with-config-file-scan-dir="$PHP_INI_DIR/conf.d" 				--enable-option-checking=fatal 				--with-mhash 				--with-pic 				--enable-mbstring 		--enable-mysqlnd 		--with-password-argon2 		--with-sodium=shared 		--with-pdo-sqlite=/usr 		--with-sqlite3=/usr 				--with-curl 		--with-iconv=/usr 		--with-openssl 		--with-readline 		--with-zlib 				--enable-phpdbg 		--enable-phpdbg-readline 				--with-pear 			; 	make -j "$(nproc)"; 	find -type f -name '*.a' -delete; 	make install; 	find 		/usr/local 		-type f 		-perm '/0111' 		-exec sh -euxc ' 			strip --strip-all "$@" || : 		' -- '{}' + 	; 	make clean; 		cp -v php.ini-* "$PHP_INI_DIR/"; 		cd /; 	docker-php-source delete; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-cache $runDeps; 		apk del --no-network .build-deps; 		pecl update-channels; 	rm -rf /tmp/pear ~/.pearrc; 		php --version # buildkit
# Thu, 17 Dec 2026 15:15:19 GMT
COPY docker-php-ext-* docker-php-entrypoint /usr/local/bin/ # buildkit
# Thu, 17 Dec 2026 15:15:20 GMT
RUN docker-php-ext-enable opcache # buildkit
# Thu, 17 Dec 2026 15:15:21 GMT
RUN docker-php-ext-enable sodium # buildkit
# Thu, 17 Dec 2026 15:15:21 GMT
ENTRYPOINT ["docker-php-entrypoint"]
# Thu, 17 Dec 2026 15:15:21 GMT
CMD ["php" "-a"]
# Thu, 17 Dec 2026 15:52:56 GMT
RUN apk add --no-cache 		bash 		less 		mysql-client # buildkit
# Thu, 17 Dec 2026 15:52:56 GMT
RUN set -ex; 	mkdir -p /var/www/html; 	chown -R www-data:www-data /var/www/html # buildkit
# Thu, 17 Dec 2026 15:52:56 GMT
WORKDIR /var/www/html
# Thu, 17 Dec 2026 15:53:51 GMT
RUN set -ex; 		apk add --no-cache --virtual .build-deps 		$PHPIZE_DEPS 		freetype-dev 		icu-dev 		imagemagick-dev libheif-dev 		libavif-dev 		libjpeg-turbo-dev 		libpng-dev 		libwebp-dev 		libzip-dev 	; 		docker-php-ext-configure gd 		--with-avif 		--with-freetype 		--with-jpeg 		--with-webp 	; 	docker-php-ext-install -j "$(nproc)" 		bcmath 		exif 		gd 		intl 		mysqli 		zip 	; 	pecl install imagick-3.8.1; 	docker-php-ext-enable imagick; 	rm -r /tmp/pear; 		out="$(php -r 'exit(0);')"; 	[ -z "$out" ]; 	err="$(php -r 'exit(0);' 3>&1 1>&2 2>&3)"; 	[ -z "$err" ]; 		extDir="$(php -r 'echo ini_get("extension_dir");')"; 	[ -d "$extDir" ]; 	runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive "$extDir" 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .wordpress-phpexts-rundeps $runDeps; 	apk del --no-network .build-deps; 		! { ldd "$extDir"/*.so | grep 'not found'; }; 	err="$(php --version 3>&1 1>&2 2>&3)"; 	[ -z "$err" ] # buildkit
# Thu, 17 Dec 2026 15:53:51 GMT
RUN set -eux; 	{ 		echo 'error_reporting = E_ERROR | E_WARNING | E_PARSE | E_CORE_ERROR | E_CORE_WARNING | E_COMPILE_ERROR | E_COMPILE_WARNING | E_RECOVERABLE_ERROR'; 		echo 'display_errors = Off'; 		echo 'display_startup_errors = Off'; 		echo 'log_errors = On'; 		echo 'error_log = /dev/stderr'; 		echo 'log_errors_max_len = 1024'; 		echo 'ignore_repeated_errors = On'; 		echo 'ignore_repeated_source = Off'; 		echo 'html_errors = Off'; 	} > "$PHP_INI_DIR/conf.d/error-logging.ini" # buildkit
# Thu, 17 Dec 2026 15:53:54 GMT
ENV WORDPRESS_CLI_GPG_KEY=63AF7AA15067C05616FDDD88A3A2E8F226F0BC06
# Thu, 17 Dec 2026 15:53:54 GMT
ENV WORDPRESS_CLI_VERSION=3.0.1
# Thu, 17 Dec 2026 15:53:54 GMT
ENV WORDPRESS_CLI_SHA512=1483f4d6e463633adf961044b8dee3d231e74a5b44351cc37705ae42d48314262bd8f026218347211fab8b515d270f678d9665b97359de90c050403c70b6b66d
# Thu, 17 Dec 2026 15:53:54 GMT
RUN set -ex; 		apk add --no-cache --virtual .fetch-deps 		gnupg 	; 		curl -o /usr/local/bin/wp.gpg -fL "https://github.com/wp-cli/wp-cli/releases/download/v${WORDPRESS_CLI_VERSION}/wp-cli-${WORDPRESS_CLI_VERSION}.phar.gpg"; 		GNUPGHOME="$(mktemp -d)"; export GNUPGHOME; 	gpg --batch --keyserver keyserver.ubuntu.com --recv-keys "$WORDPRESS_CLI_GPG_KEY"; 	gpg --batch --decrypt --output /usr/local/bin/wp /usr/local/bin/wp.gpg; 	gpgconf --kill all; 	rm -rf "$GNUPGHOME" /usr/local/bin/wp.gpg; unset GNUPGHOME; 		echo "$WORDPRESS_CLI_SHA512 */usr/local/bin/wp" | sha512sum -c -; 	chmod +x /usr/local/bin/wp; 		apk del --no-network .fetch-deps; 		wp --allow-root --version # buildkit
# Thu, 17 Dec 2026 15:53:54 GMT
VOLUME [/var/www/html]
# Thu, 17 Dec 2026 15:53:54 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 17 Dec 2026 15:53:54 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 17 Dec 2026 15:53:54 GMT
USER www-data
# Thu, 17 Dec 2026 15:53:54 GMT
CMD ["wp" "shell"]
```

-	Layers:
	-	`sha256:15783d4c87e5d41f0ea054b413517fb28d6f042d5ac99a8bc085e8977891c600`  
		Last Modified: Wed, 16 Dec 2026 02:15:54 GMT  
		Size: 3.7 MB (3733046 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2e3b70b39960483a2a09ae441601a583e138c7811f90567417e2316ce3e01fe3`  
		Last Modified: Wed, 16 Dec 2026 03:27:51 GMT  
		Size: 3.7 MB (3678120 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f769030b1c82b10d0370c3b231f4e735e6a2b1ea3697f7fcf0ee3d805f54a3d5`  
		Last Modified: Wed, 16 Dec 2026 03:27:50 GMT  
		Size: 946.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:30a026c175c17c5ea7b3350cf334b8e19a3e5ebcb43782842b494415a0bdebe8`  
		Last Modified: Wed, 16 Dec 2026 03:27:50 GMT  
		Size: 220.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fad0cb636740885c3d623588cf40c3609ca5ea770c7fdb5c11724eea50cabc3e`  
		Last Modified: Thu, 17 Dec 2026 15:15:40 GMT  
		Size: 14.0 MB (14006452 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1a26e3ebc8d3e9b9a412d073c59ee6e5972916c219dc529ddf0b658de96db2e4`  
		Last Modified: Thu, 17 Dec 2026 15:15:39 GMT  
		Size: 493.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9d38f268e4316e74f24f2fa0e3218250ef04f1987cc8baf21057343888b2c0ef`  
		Last Modified: Thu, 17 Dec 2026 15:15:41 GMT  
		Size: 20.4 MB (20388520 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0b6f6728a82174c46dd6e4bc00bfc03a96af246ca8a2f1c6fd16920ae9e66be9`  
		Last Modified: Thu, 17 Dec 2026 15:15:39 GMT  
		Size: 2.4 KB (2449 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:53f9240112361f1f350d95774366144fb47da4ec8daddf984a8e51157b88593f`  
		Last Modified: Thu, 17 Dec 2026 15:15:41 GMT  
		Size: 22.2 KB (22179 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:833ab53705bf6b6a2d1587cce2e7c4a7ad807459ab1dc1eedd6a1fa1519ef193`  
		Last Modified: Thu, 17 Dec 2026 15:15:41 GMT  
		Size: 22.2 KB (22199 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8ae30e6ed0243afd2613b7d45821fd875cc8e77ccff388e15818645388734971`  
		Last Modified: Thu, 17 Dec 2026 15:54:08 GMT  
		Size: 13.2 MB (13211212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b7ec841d9107147ffa7a9fd103093162e7cd3da23946967be1890ed766a43362`  
		Last Modified: Thu, 17 Dec 2026 15:54:08 GMT  
		Size: 17.8 MB (17822410 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bc5057770c9ad3c2369a399bb9daf4f279797b2b1a0089f15be4ce0281b2ad54`  
		Last Modified: Thu, 17 Dec 2026 15:54:07 GMT  
		Size: 390.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ca693d93749edc74ab6ad686046c8e688a0f846e51804b610058d7f2d6675fa0`  
		Last Modified: Thu, 17 Dec 2026 15:54:07 GMT  
		Size: 1.3 MB (1273942 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6b2673e4e45d971fdb2bf7e7f603e3b1f4094c0ea13ea0c3722105fd59ad8509`  
		Last Modified: Thu, 17 Dec 2026 15:54:08 GMT  
		Size: 407.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `wordpress:cli-3.0.1-php8.4` - unknown; unknown

```console
$ docker pull wordpress@sha256:e17efb314a44a4e117b2a3e139ef0c155077deb391d26145e5b20acd6c43874b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **695.0 KB (694960 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:df6bb77f4490c5cc3f36ee8e7d60d2888706e072c7823639f276432ca4be31e8`

```dockerfile
```

-	Layers:
	-	`sha256:db7f5f3592c3dfaa7e1cb4fca18c200451bb88982dbcddb7851f785df8d3235b`  
		Last Modified: Thu, 17 Dec 2026 15:54:07 GMT  
		Size: 652.9 KB (652863 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:89468e203e7e4c7060ecaacee432eef36fe16fbe4fb4c6da78f9eb465767cfa5`  
		Last Modified: Thu, 17 Dec 2026 15:54:07 GMT  
		Size: 42.1 KB (42097 bytes)  
		MIME: application/vnd.in-toto+json
