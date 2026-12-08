## `redis:8-bookworm`

```console
$ docker pull redis@sha256:6958cfe3442d4b115602fcba225504639ce0044f8839dd7f0923220ce9acfc15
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

### `redis:8-bookworm` - linux; amd64

```console
$ docker pull redis@sha256:89e28247467b79f2ccfd17927970b384dd86ea6e56743cab16515dac41521300
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **52.9 MB (52924053 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ee7cb468441d165253a10c515071c6b92494679097736b9e3aa364d6f6bc772d`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["redis-server"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Tue, 08 Dec 2026 18:11:14 GMT
RUN set -eux; 	groupadd -r -g 999 redis; 	useradd -r -g redis -u 999 redis # buildkit
# Tue, 08 Dec 2026 18:11:16 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		tzdata 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 08 Dec 2026 18:18:35 GMT
ENV REDIS_VERSION=8.2.13
# Tue, 08 Dec 2026 18:18:35 GMT
ARG REDIS_DOWNLOAD_URL=https://github.com/redis/redis/archive/refs/tags/8.2.13.tar.gz
# Tue, 08 Dec 2026 18:18:35 GMT
ARG REDIS_DOWNLOAD_SHA=7d5a9f71bd052e4657daa911f8fe18fc18bbeaad4e4b0481870d5fd9dd36aa2a
# Tue, 08 Dec 2026 18:18:35 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/archive/refs/tags/8.2.13.tar.gz REDIS_DOWNLOAD_SHA=7d5a9f71bd052e4657daa911f8fe18fc18bbeaad4e4b0481870d5fd9dd36aa2a
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		wget 		dpkg-dev 		gcc 		g++ 		libc6-dev 		libssl-dev 		make; 		arch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	case "$arch" in 		'amd64') export BUILD_WITH_MODULES=yes; export INSTALL_RUST_TOOLCHAIN=yes; export DISABLE_WERRORS=yes ;; 		'arm64') export BUILD_WITH_MODULES=yes; export INSTALL_RUST_TOOLCHAIN=yes; export DISABLE_WERRORS=yes ;; 		*) echo >&2 "Modules are NOT supported! unsupported architecture: '$arch'"; export BUILD_WITH_MODULES=no ;; 	esac; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		apt-get install -y --no-install-recommends 			git 			cmake 			python3 			python3-pip 			python3-venv 			python3-dev 			unzip 			rsync 			clang 			automake 			autoconf 			libtool 			g++; 	fi; 		rm -rf /var/lib/apt/lists/*; 		wget -O redis.tar.gz "$REDIS_DOWNLOAD_URL"; 	echo "$REDIS_DOWNLOAD_SHA *redis.tar.gz" | sha256sum -c -; 	mkdir -p /usr/src/redis; 	tar -xzf redis.tar.gz -C /usr/src/redis --strip-components=1; 	rm redis.tar.gz; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *1 *,.*[)],$' /usr/src/redis/src/config.c; 	sed -ri 's!^( *createBoolConfig[(]"protected-mode",.*, *)1( *,.*[)],)$!\10\2!' /usr/src/redis/src/config.c; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *0 *,.*[)],$' /usr/src/redis/src/config.c; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	extraJemallocConfigureFlags="--build=$gnuArch"; 	case "${arch##*-}" in 		amd64 | i386 | x32) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=12" ;; 		*) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=16" ;; 	esac; 	extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-hugepage=21"; 	grep -F 'cd jemalloc && ./configure ' /usr/src/redis/deps/Makefile; 	sed -ri 's!cd jemalloc && ./configure !&'"$extraJemallocConfigureFlags"' !' /usr/src/redis/deps/Makefile; 	grep -F "cd jemalloc && ./configure $extraJemallocConfigureFlags " /usr/src/redis/deps/Makefile; 		export BUILD_TLS=yes; 	make -C /usr/src/redis -j "$(nproc)" all; 	make -C /usr/src/redis install; 	make -C /usr/src/redis distclean; 	rm -r /usr/src/redis; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/cache/debconf/*; 		redis-cli --version; 	redis-server --version # buildkit
# Tue, 08 Dec 2026 18:18:35 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/archive/refs/tags/8.2.13.tar.gz REDIS_DOWNLOAD_SHA=7d5a9f71bd052e4657daa911f8fe18fc18bbeaad4e4b0481870d5fd9dd36aa2a
RUN mkdir /data && chown redis:redis /data # buildkit
# Tue, 08 Dec 2026 18:18:35 GMT
VOLUME [/data]
# Tue, 08 Dec 2026 18:18:35 GMT
WORKDIR /data
# Tue, 08 Dec 2026 18:18:35 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 18:18:35 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 18:18:35 GMT
EXPOSE map[6379/tcp:{}]
# Tue, 08 Dec 2026 18:18:35 GMT
CMD ["redis-server"]
```

-	Layers:
	-	`sha256:b1dd3d113aab1041fd80cc61d9db7ffbc058f756bf46fc149a0d9aa8b85935f4`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 28.2 MB (28247960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8a6339965789f6841ff5d8a3b25ec38a0dd8a7fd83030c4452a56afa07327bd7`  
		Last Modified: Tue, 08 Dec 2026 18:18:46 GMT  
		Size: 1.1 KB (1101 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f27b792f68153cef2832d5ee110ace6062e8bf32a2cad57c2fb947eba5b0f44e`  
		Last Modified: Tue, 08 Dec 2026 18:18:46 GMT  
		Size: 873.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5360d5a64cd15c14cec77e59efba0d5d74883de2885b16c3ed574e3ad1508fba`  
		Last Modified: Tue, 08 Dec 2026 18:18:47 GMT  
		Size: 24.7 MB (24671805 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9fd088b7ba1ffb8e26f91c8a556a5eed63a0f54c3ff807ab4ec584f1f7f5b3bc`  
		Last Modified: Tue, 08 Dec 2026 18:18:46 GMT  
		Size: 97.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:74b3eaea72e8812d1f7311d8ea499d294038a65ff9d24c93ae443c09d63e0157`  
		Last Modified: Tue, 08 Dec 2026 18:18:48 GMT  
		Size: 2.2 KB (2185 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `redis:8-bookworm` - unknown; unknown

```console
$ docker pull redis@sha256:8d1d489fd10577d7387300ac1ef7f303217aace215606e98c83809dc9e69e24a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2400928 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:663972a908503c869743d57e0b9527597a3e1f4f1c5fbefbcc6c4ede6826f8c6`

```dockerfile
```

-	Layers:
	-	`sha256:df4bb5a6a3a2b60ef757f58c743ccc215819933656b38fe57661d0a583bca752`  
		Last Modified: Tue, 08 Dec 2026 18:18:46 GMT  
		Size: 2.4 MB (2373204 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:02a2c18890735f6f892ca20d9be57a2a9956b1d51928cb433f6ac64eba41f797`  
		Last Modified: Tue, 08 Dec 2026 18:18:46 GMT  
		Size: 27.7 KB (27724 bytes)  
		MIME: application/vnd.in-toto+json

### `redis:8-bookworm` - linux; arm variant v7

```console
$ docker pull redis@sha256:f16f80bc7c89b2a4bd8d7db570ca678447291e28fd91fc6fb6b77c725efa7cb3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **39.0 MB (38974757 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:388e7e612dd46afa5a33ceb1efd3d037a2afd35423c2a909ba393db7e8f5b5a4`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["redis-server"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'bookworm' '@1795392000'
# Tue, 08 Dec 2026 18:07:29 GMT
RUN set -eux; 	groupadd -r -g 999 redis; 	useradd -r -g redis -u 999 redis # buildkit
# Tue, 08 Dec 2026 18:07:32 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		tzdata 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 08 Dec 2026 18:08:27 GMT
ENV REDIS_VERSION=8.2.13
# Tue, 08 Dec 2026 18:08:27 GMT
ARG REDIS_DOWNLOAD_URL=https://github.com/redis/redis/archive/refs/tags/8.2.13.tar.gz
# Tue, 08 Dec 2026 18:08:27 GMT
ARG REDIS_DOWNLOAD_SHA=7d5a9f71bd052e4657daa911f8fe18fc18bbeaad4e4b0481870d5fd9dd36aa2a
# Tue, 08 Dec 2026 18:08:27 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/archive/refs/tags/8.2.13.tar.gz REDIS_DOWNLOAD_SHA=7d5a9f71bd052e4657daa911f8fe18fc18bbeaad4e4b0481870d5fd9dd36aa2a
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		wget 		dpkg-dev 		gcc 		g++ 		libc6-dev 		libssl-dev 		make; 		arch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	case "$arch" in 		'amd64') export BUILD_WITH_MODULES=yes; export INSTALL_RUST_TOOLCHAIN=yes; export DISABLE_WERRORS=yes ;; 		'arm64') export BUILD_WITH_MODULES=yes; export INSTALL_RUST_TOOLCHAIN=yes; export DISABLE_WERRORS=yes ;; 		*) echo >&2 "Modules are NOT supported! unsupported architecture: '$arch'"; export BUILD_WITH_MODULES=no ;; 	esac; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		apt-get install -y --no-install-recommends 			git 			cmake 			python3 			python3-pip 			python3-venv 			python3-dev 			unzip 			rsync 			clang 			automake 			autoconf 			libtool 			g++; 	fi; 		rm -rf /var/lib/apt/lists/*; 		wget -O redis.tar.gz "$REDIS_DOWNLOAD_URL"; 	echo "$REDIS_DOWNLOAD_SHA *redis.tar.gz" | sha256sum -c -; 	mkdir -p /usr/src/redis; 	tar -xzf redis.tar.gz -C /usr/src/redis --strip-components=1; 	rm redis.tar.gz; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *1 *,.*[)],$' /usr/src/redis/src/config.c; 	sed -ri 's!^( *createBoolConfig[(]"protected-mode",.*, *)1( *,.*[)],)$!\10\2!' /usr/src/redis/src/config.c; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *0 *,.*[)],$' /usr/src/redis/src/config.c; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	extraJemallocConfigureFlags="--build=$gnuArch"; 	case "${arch##*-}" in 		amd64 | i386 | x32) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=12" ;; 		*) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=16" ;; 	esac; 	extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-hugepage=21"; 	grep -F 'cd jemalloc && ./configure ' /usr/src/redis/deps/Makefile; 	sed -ri 's!cd jemalloc && ./configure !&'"$extraJemallocConfigureFlags"' !' /usr/src/redis/deps/Makefile; 	grep -F "cd jemalloc && ./configure $extraJemallocConfigureFlags " /usr/src/redis/deps/Makefile; 		export BUILD_TLS=yes; 	make -C /usr/src/redis -j "$(nproc)" all; 	make -C /usr/src/redis install; 	make -C /usr/src/redis distclean; 	rm -r /usr/src/redis; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/cache/debconf/*; 		redis-cli --version; 	redis-server --version # buildkit
# Tue, 08 Dec 2026 18:08:27 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/archive/refs/tags/8.2.13.tar.gz REDIS_DOWNLOAD_SHA=7d5a9f71bd052e4657daa911f8fe18fc18bbeaad4e4b0481870d5fd9dd36aa2a
RUN mkdir /data && chown redis:redis /data # buildkit
# Tue, 08 Dec 2026 18:08:27 GMT
VOLUME [/data]
# Tue, 08 Dec 2026 18:08:27 GMT
WORKDIR /data
# Tue, 08 Dec 2026 18:08:28 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 18:08:28 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 18:08:28 GMT
EXPOSE map[6379/tcp:{}]
# Tue, 08 Dec 2026 18:08:28 GMT
CMD ["redis-server"]
```

-	Layers:
	-	`sha256:dbe4636f037e07987ed4c9269c75a4aa8678e0b031a1905bc2239bdd57cdf136`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 24.0 MB (23961330 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e3e8406dd5de74551a1283cde32ede43329348fc8f0e21a0c676636596364205`  
		Last Modified: Tue, 08 Dec 2026 18:08:35 GMT  
		Size: 1.1 KB (1098 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:46bbfd05fe7b5ed462a57ae1be987d6aefd81edcc9e0813756a44e7fe6029095`  
		Last Modified: Tue, 08 Dec 2026 18:08:35 GMT  
		Size: 873.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:15c748ddd8202c90d1d06b1bbcad66b27a75d9d2f90ec1fdfd49285bf356f814`  
		Last Modified: Tue, 08 Dec 2026 18:08:36 GMT  
		Size: 15.0 MB (15009145 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d1b0ddbaa096bcc214ed3df895b43f2ce26ac4d72423c61d431f902ab7ac964d`  
		Last Modified: Tue, 08 Dec 2026 18:08:36 GMT  
		Size: 97.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dc44d11b61ce8d6839c0598ded7276fccbbec0a71c3e654fc64fff86b92fbf81`  
		Last Modified: Tue, 08 Dec 2026 18:08:36 GMT  
		Size: 2.2 KB (2182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `redis:8-bookworm` - unknown; unknown

```console
$ docker pull redis@sha256:fb556e51244c7cedab00a3fb1fd3f5507b854043c3e586144f6d08d067423f12
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2403264 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1b4c7c214c1ea7e2af44b4dd3d903504cb23c3594cc5895d8cc513d94066095e`

```dockerfile
```

-	Layers:
	-	`sha256:6dc93470e150b86beec7f091dbdd7816c7ceab606f2db6aa1479f7ffe8dcf61d`  
		Last Modified: Tue, 08 Dec 2026 18:08:36 GMT  
		Size: 2.4 MB (2375405 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:07dc6c61fb897df0376ad90f748393827e8471ddd82ac68bf12d2c6da69a5c96`  
		Last Modified: Tue, 08 Dec 2026 18:08:36 GMT  
		Size: 27.9 KB (27859 bytes)  
		MIME: application/vnd.in-toto+json

### `redis:8-bookworm` - linux; arm64 variant v8

```console
$ docker pull redis@sha256:e0c06d8227ef71b4b46800bd3d5866999af646663e91589c80db33b3dc877046
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **52.4 MB (52373946 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0590c259229aabe3b5591af71ca9822cd6651dde7c36b6d6353e1352e849e45a`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["redis-server"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Tue, 08 Dec 2026 18:11:51 GMT
RUN set -eux; 	groupadd -r -g 999 redis; 	useradd -r -g redis -u 999 redis # buildkit
# Tue, 08 Dec 2026 18:11:53 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		tzdata 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 08 Dec 2026 18:18:23 GMT
ENV REDIS_VERSION=8.2.13
# Tue, 08 Dec 2026 18:18:23 GMT
ARG REDIS_DOWNLOAD_URL=https://github.com/redis/redis/archive/refs/tags/8.2.13.tar.gz
# Tue, 08 Dec 2026 18:18:23 GMT
ARG REDIS_DOWNLOAD_SHA=7d5a9f71bd052e4657daa911f8fe18fc18bbeaad4e4b0481870d5fd9dd36aa2a
# Tue, 08 Dec 2026 18:18:23 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/archive/refs/tags/8.2.13.tar.gz REDIS_DOWNLOAD_SHA=7d5a9f71bd052e4657daa911f8fe18fc18bbeaad4e4b0481870d5fd9dd36aa2a
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		wget 		dpkg-dev 		gcc 		g++ 		libc6-dev 		libssl-dev 		make; 		arch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	case "$arch" in 		'amd64') export BUILD_WITH_MODULES=yes; export INSTALL_RUST_TOOLCHAIN=yes; export DISABLE_WERRORS=yes ;; 		'arm64') export BUILD_WITH_MODULES=yes; export INSTALL_RUST_TOOLCHAIN=yes; export DISABLE_WERRORS=yes ;; 		*) echo >&2 "Modules are NOT supported! unsupported architecture: '$arch'"; export BUILD_WITH_MODULES=no ;; 	esac; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		apt-get install -y --no-install-recommends 			git 			cmake 			python3 			python3-pip 			python3-venv 			python3-dev 			unzip 			rsync 			clang 			automake 			autoconf 			libtool 			g++; 	fi; 		rm -rf /var/lib/apt/lists/*; 		wget -O redis.tar.gz "$REDIS_DOWNLOAD_URL"; 	echo "$REDIS_DOWNLOAD_SHA *redis.tar.gz" | sha256sum -c -; 	mkdir -p /usr/src/redis; 	tar -xzf redis.tar.gz -C /usr/src/redis --strip-components=1; 	rm redis.tar.gz; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *1 *,.*[)],$' /usr/src/redis/src/config.c; 	sed -ri 's!^( *createBoolConfig[(]"protected-mode",.*, *)1( *,.*[)],)$!\10\2!' /usr/src/redis/src/config.c; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *0 *,.*[)],$' /usr/src/redis/src/config.c; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	extraJemallocConfigureFlags="--build=$gnuArch"; 	case "${arch##*-}" in 		amd64 | i386 | x32) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=12" ;; 		*) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=16" ;; 	esac; 	extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-hugepage=21"; 	grep -F 'cd jemalloc && ./configure ' /usr/src/redis/deps/Makefile; 	sed -ri 's!cd jemalloc && ./configure !&'"$extraJemallocConfigureFlags"' !' /usr/src/redis/deps/Makefile; 	grep -F "cd jemalloc && ./configure $extraJemallocConfigureFlags " /usr/src/redis/deps/Makefile; 		export BUILD_TLS=yes; 	make -C /usr/src/redis -j "$(nproc)" all; 	make -C /usr/src/redis install; 	make -C /usr/src/redis distclean; 	rm -r /usr/src/redis; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/cache/debconf/*; 		redis-cli --version; 	redis-server --version # buildkit
# Tue, 08 Dec 2026 18:18:23 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/archive/refs/tags/8.2.13.tar.gz REDIS_DOWNLOAD_SHA=7d5a9f71bd052e4657daa911f8fe18fc18bbeaad4e4b0481870d5fd9dd36aa2a
RUN mkdir /data && chown redis:redis /data # buildkit
# Tue, 08 Dec 2026 18:18:23 GMT
VOLUME [/data]
# Tue, 08 Dec 2026 18:18:23 GMT
WORKDIR /data
# Tue, 08 Dec 2026 18:18:23 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 18:18:23 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 18:18:23 GMT
EXPOSE map[6379/tcp:{}]
# Tue, 08 Dec 2026 18:18:23 GMT
CMD ["redis-server"]
```

-	Layers:
	-	`sha256:7f1aa0b5c351d0542b2066749ed47608e5873bcdd1fd14f4df6f0a05cac02f8e`  
		Last Modified: Tue, 24 Nov 2026 03:40:09 GMT  
		Size: 28.1 MB (28144305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4bc1d83272f319c22b755e665c37f2e24f5dd5c6d39b9ca4cc69241e5b9fa1aa`  
		Last Modified: Tue, 08 Dec 2026 18:18:34 GMT  
		Size: 1.1 KB (1101 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f6138ab6db7a76b3dccd64a4a1bec15c5af992322e5f655a33f42c4e84fb49f3`  
		Last Modified: Tue, 08 Dec 2026 18:18:34 GMT  
		Size: 874.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c0e34e141611927d608cebd0c703cd934068a0f15a3831562981c22e49c6df25`  
		Last Modified: Tue, 08 Dec 2026 18:18:35 GMT  
		Size: 24.2 MB (24225350 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:79a0b8a4b14ca768aef54d999d5bbe5f14f398c25c200fbdc362ce6921fac2c6`  
		Last Modified: Tue, 08 Dec 2026 18:18:34 GMT  
		Size: 97.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:23f5b82e3d629c2d4e0bcf05af199156729181b0d81a90c141ee81d344c3b5dd`  
		Last Modified: Tue, 08 Dec 2026 18:18:35 GMT  
		Size: 2.2 KB (2187 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `redis:8-bookworm` - unknown; unknown

```console
$ docker pull redis@sha256:1ed268f52479ee89a60f781bc4902227964a2f82e159be061a048394713db2f0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2401381 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d7a8db736053e0c763887467e84f7807d43a62e465beeb0fc6cb7a4a739af7ff`

```dockerfile
```

-	Layers:
	-	`sha256:37dd5ad14d67f8935774b401dd1533116997a89860ceeb1cb7fe44b296463a37`  
		Last Modified: Tue, 08 Dec 2026 18:18:34 GMT  
		Size: 2.4 MB (2373485 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8995b3ec6985fb4db631031be6fc532663041b15d51aee78e9e32e924cd7ca49`  
		Last Modified: Tue, 08 Dec 2026 18:18:34 GMT  
		Size: 27.9 KB (27896 bytes)  
		MIME: application/vnd.in-toto+json

### `redis:8-bookworm` - linux; 386

```console
$ docker pull redis@sha256:ac2c712c9aace12874805d73d13614a1c98f9b742bafd3d1e8b0af3350ef3cfd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **44.4 MB (44423791 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c83c57c3f70de20085f12fab0648750c184112fed2a5586661ccb7c34e4ade40`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["redis-server"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'bookworm' '@1795392000'
# Tue, 08 Dec 2026 18:05:25 GMT
RUN set -eux; 	groupadd -r -g 999 redis; 	useradd -r -g redis -u 999 redis # buildkit
# Tue, 08 Dec 2026 18:05:27 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		tzdata 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 08 Dec 2026 18:06:19 GMT
ENV REDIS_VERSION=8.2.13
# Tue, 08 Dec 2026 18:06:19 GMT
ARG REDIS_DOWNLOAD_URL=https://github.com/redis/redis/archive/refs/tags/8.2.13.tar.gz
# Tue, 08 Dec 2026 18:06:19 GMT
ARG REDIS_DOWNLOAD_SHA=7d5a9f71bd052e4657daa911f8fe18fc18bbeaad4e4b0481870d5fd9dd36aa2a
# Tue, 08 Dec 2026 18:06:19 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/archive/refs/tags/8.2.13.tar.gz REDIS_DOWNLOAD_SHA=7d5a9f71bd052e4657daa911f8fe18fc18bbeaad4e4b0481870d5fd9dd36aa2a
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		wget 		dpkg-dev 		gcc 		g++ 		libc6-dev 		libssl-dev 		make; 		arch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	case "$arch" in 		'amd64') export BUILD_WITH_MODULES=yes; export INSTALL_RUST_TOOLCHAIN=yes; export DISABLE_WERRORS=yes ;; 		'arm64') export BUILD_WITH_MODULES=yes; export INSTALL_RUST_TOOLCHAIN=yes; export DISABLE_WERRORS=yes ;; 		*) echo >&2 "Modules are NOT supported! unsupported architecture: '$arch'"; export BUILD_WITH_MODULES=no ;; 	esac; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		apt-get install -y --no-install-recommends 			git 			cmake 			python3 			python3-pip 			python3-venv 			python3-dev 			unzip 			rsync 			clang 			automake 			autoconf 			libtool 			g++; 	fi; 		rm -rf /var/lib/apt/lists/*; 		wget -O redis.tar.gz "$REDIS_DOWNLOAD_URL"; 	echo "$REDIS_DOWNLOAD_SHA *redis.tar.gz" | sha256sum -c -; 	mkdir -p /usr/src/redis; 	tar -xzf redis.tar.gz -C /usr/src/redis --strip-components=1; 	rm redis.tar.gz; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *1 *,.*[)],$' /usr/src/redis/src/config.c; 	sed -ri 's!^( *createBoolConfig[(]"protected-mode",.*, *)1( *,.*[)],)$!\10\2!' /usr/src/redis/src/config.c; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *0 *,.*[)],$' /usr/src/redis/src/config.c; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	extraJemallocConfigureFlags="--build=$gnuArch"; 	case "${arch##*-}" in 		amd64 | i386 | x32) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=12" ;; 		*) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=16" ;; 	esac; 	extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-hugepage=21"; 	grep -F 'cd jemalloc && ./configure ' /usr/src/redis/deps/Makefile; 	sed -ri 's!cd jemalloc && ./configure !&'"$extraJemallocConfigureFlags"' !' /usr/src/redis/deps/Makefile; 	grep -F "cd jemalloc && ./configure $extraJemallocConfigureFlags " /usr/src/redis/deps/Makefile; 		export BUILD_TLS=yes; 	make -C /usr/src/redis -j "$(nproc)" all; 	make -C /usr/src/redis install; 	make -C /usr/src/redis distclean; 	rm -r /usr/src/redis; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/cache/debconf/*; 		redis-cli --version; 	redis-server --version # buildkit
# Tue, 08 Dec 2026 18:06:19 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/archive/refs/tags/8.2.13.tar.gz REDIS_DOWNLOAD_SHA=7d5a9f71bd052e4657daa911f8fe18fc18bbeaad4e4b0481870d5fd9dd36aa2a
RUN mkdir /data && chown redis:redis /data # buildkit
# Tue, 08 Dec 2026 18:06:19 GMT
VOLUME [/data]
# Tue, 08 Dec 2026 18:06:19 GMT
WORKDIR /data
# Tue, 08 Dec 2026 18:06:19 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 18:06:19 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 18:06:19 GMT
EXPOSE map[6379/tcp:{}]
# Tue, 08 Dec 2026 18:06:19 GMT
CMD ["redis-server"]
```

-	Layers:
	-	`sha256:1cde02d171534450b668912ef8ef66ab259bfca33204cf933a2860bfd06fe63b`  
		Last Modified: Tue, 24 Nov 2026 03:40:03 GMT  
		Size: 29.2 MB (29239212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:86ae411fa03bc322dea02a010e2f4220d80ea522d84f7c1543f9d9f38cb60ae1`  
		Last Modified: Tue, 08 Dec 2026 18:06:26 GMT  
		Size: 1.1 KB (1101 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bd3232741701429745246980c992766d41c0440d5f508c79f3a738f65922a8c7`  
		Last Modified: Tue, 08 Dec 2026 18:06:26 GMT  
		Size: 872.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6a1c290b4906c195fbdbd359f6b82b0b0051396a8532afa76f19a398d01b97c6`  
		Last Modified: Tue, 08 Dec 2026 18:06:27 GMT  
		Size: 15.2 MB (15180297 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ea5c9e9d77a9e181966d9a1fe4be1741ce42bfc659d02cb5c6faa17a3abf07f0`  
		Last Modified: Tue, 08 Dec 2026 18:06:26 GMT  
		Size: 97.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:180c70fe60c657a6ccb6132a2f1003d33bd3f8df2d230f59c2a2144cda776231`  
		Last Modified: Tue, 08 Dec 2026 18:06:27 GMT  
		Size: 2.2 KB (2180 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `redis:8-bookworm` - unknown; unknown

```console
$ docker pull redis@sha256:7e2c712a84a6e63cea342288768f94cc9db251938e4c976b187307ee17ba69b5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2398017 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:67a88b3dd4e978d62e57dc638594d654e773d22a523fc77528a8145597fc0a3f`

```dockerfile
```

-	Layers:
	-	`sha256:9755205c208893f88c3d6908d1c5465fc9c90d72acb65edcef74e2457abe3cff`  
		Last Modified: Tue, 08 Dec 2026 18:06:26 GMT  
		Size: 2.4 MB (2370341 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e837dcddcaea66009463a6796e99710a32e24d8e87566c3a6acd2d97a4a54e82`  
		Last Modified: Tue, 08 Dec 2026 18:06:26 GMT  
		Size: 27.7 KB (27676 bytes)  
		MIME: application/vnd.in-toto+json

### `redis:8-bookworm` - linux; ppc64le

```console
$ docker pull redis@sha256:c706155d26a859c4ca1abcccd8b913f6e73cbf3e8af3b37544904fcdae36b183
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **49.0 MB (48950002 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a403e84564eff1d3babd5ae8db120c895ddada32fd6d353595ff7e7332e0b227`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["redis-server"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1795392000'
# Fri, 04 Dec 2026 20:39:02 GMT
RUN set -eux; 	groupadd -r -g 999 redis; 	useradd -r -g redis -u 999 redis # buildkit
# Fri, 04 Dec 2026 20:39:06 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		tzdata 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 08 Dec 2026 18:24:53 GMT
ENV REDIS_VERSION=8.2.13
# Tue, 08 Dec 2026 18:24:53 GMT
ARG REDIS_DOWNLOAD_URL=https://github.com/redis/redis/archive/refs/tags/8.2.13.tar.gz
# Tue, 08 Dec 2026 18:24:53 GMT
ARG REDIS_DOWNLOAD_SHA=7d5a9f71bd052e4657daa911f8fe18fc18bbeaad4e4b0481870d5fd9dd36aa2a
# Tue, 08 Dec 2026 18:24:53 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/archive/refs/tags/8.2.13.tar.gz REDIS_DOWNLOAD_SHA=7d5a9f71bd052e4657daa911f8fe18fc18bbeaad4e4b0481870d5fd9dd36aa2a
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		wget 		dpkg-dev 		gcc 		g++ 		libc6-dev 		libssl-dev 		make; 		arch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	case "$arch" in 		'amd64') export BUILD_WITH_MODULES=yes; export INSTALL_RUST_TOOLCHAIN=yes; export DISABLE_WERRORS=yes ;; 		'arm64') export BUILD_WITH_MODULES=yes; export INSTALL_RUST_TOOLCHAIN=yes; export DISABLE_WERRORS=yes ;; 		*) echo >&2 "Modules are NOT supported! unsupported architecture: '$arch'"; export BUILD_WITH_MODULES=no ;; 	esac; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		apt-get install -y --no-install-recommends 			git 			cmake 			python3 			python3-pip 			python3-venv 			python3-dev 			unzip 			rsync 			clang 			automake 			autoconf 			libtool 			g++; 	fi; 		rm -rf /var/lib/apt/lists/*; 		wget -O redis.tar.gz "$REDIS_DOWNLOAD_URL"; 	echo "$REDIS_DOWNLOAD_SHA *redis.tar.gz" | sha256sum -c -; 	mkdir -p /usr/src/redis; 	tar -xzf redis.tar.gz -C /usr/src/redis --strip-components=1; 	rm redis.tar.gz; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *1 *,.*[)],$' /usr/src/redis/src/config.c; 	sed -ri 's!^( *createBoolConfig[(]"protected-mode",.*, *)1( *,.*[)],)$!\10\2!' /usr/src/redis/src/config.c; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *0 *,.*[)],$' /usr/src/redis/src/config.c; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	extraJemallocConfigureFlags="--build=$gnuArch"; 	case "${arch##*-}" in 		amd64 | i386 | x32) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=12" ;; 		*) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=16" ;; 	esac; 	extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-hugepage=21"; 	grep -F 'cd jemalloc && ./configure ' /usr/src/redis/deps/Makefile; 	sed -ri 's!cd jemalloc && ./configure !&'"$extraJemallocConfigureFlags"' !' /usr/src/redis/deps/Makefile; 	grep -F "cd jemalloc && ./configure $extraJemallocConfigureFlags " /usr/src/redis/deps/Makefile; 		export BUILD_TLS=yes; 	make -C /usr/src/redis -j "$(nproc)" all; 	make -C /usr/src/redis install; 	make -C /usr/src/redis distclean; 	rm -r /usr/src/redis; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/cache/debconf/*; 		redis-cli --version; 	redis-server --version # buildkit
# Tue, 08 Dec 2026 18:24:53 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/archive/refs/tags/8.2.13.tar.gz REDIS_DOWNLOAD_SHA=7d5a9f71bd052e4657daa911f8fe18fc18bbeaad4e4b0481870d5fd9dd36aa2a
RUN mkdir /data && chown redis:redis /data # buildkit
# Tue, 08 Dec 2026 18:24:53 GMT
VOLUME [/data]
# Tue, 08 Dec 2026 18:24:53 GMT
WORKDIR /data
# Tue, 08 Dec 2026 18:24:54 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 18:24:54 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 18:24:54 GMT
EXPOSE map[6379/tcp:{}]
# Tue, 08 Dec 2026 18:24:54 GMT
CMD ["redis-server"]
```

-	Layers:
	-	`sha256:a6a60ee161e1a240cbcc7442cf284ad6d493b1dd2b14668095ddc44fbce029cc`  
		Last Modified: Tue, 24 Nov 2026 03:39:18 GMT  
		Size: 32.1 MB (32093504 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:719bb3e3fac74c51e3f59295608191bfd0c276e4b179599e9844b969a0b0dfef`  
		Last Modified: Fri, 04 Dec 2026 20:41:03 GMT  
		Size: 1.1 KB (1101 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f46546391581c7b17eca11ccf2b5f0a45375b186d078a388c972c1fd218155f4`  
		Last Modified: Fri, 04 Dec 2026 20:41:03 GMT  
		Size: 874.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0c37b7cce71ba8d0f5dff3052b3df6a1029e3d4060ce3dd2d449b6478309241b`  
		Last Modified: Tue, 08 Dec 2026 18:25:14 GMT  
		Size: 16.9 MB (16852211 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7ad8f65b8e75f01473502b3bdafaa93c4ff557434f3051aca10d48329af46b47`  
		Last Modified: Tue, 08 Dec 2026 18:25:14 GMT  
		Size: 97.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3ef89dded709715006f14d4ffb6ed69608a457d3ffea0e3bbc4aab44b80fb1a5`  
		Last Modified: Tue, 08 Dec 2026 18:25:14 GMT  
		Size: 2.2 KB (2183 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `redis:8-bookworm` - unknown; unknown

```console
$ docker pull redis@sha256:954155aeb7e632d5fd1f7309d5c103f3947a7b9eec3cbd4545c583385413cc36
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2405348 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6fcc0b7ea43512a43d1369d04a35940e31de3c3f3435c5cb1ecc5407a82e33d9`

```dockerfile
```

-	Layers:
	-	`sha256:53ff8d1dfbedd4e156d1d382c20ffe6c6ddfcaa6f678220dc17fb20c1fa328dd`  
		Last Modified: Tue, 08 Dec 2026 18:25:14 GMT  
		Size: 2.4 MB (2377562 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ae85fe01e4b62dd6ccdd2f45009a817403a0c1e2b42b829950b85139e4dfa9be`  
		Last Modified: Tue, 08 Dec 2026 18:25:14 GMT  
		Size: 27.8 KB (27786 bytes)  
		MIME: application/vnd.in-toto+json
