## `redis:8-bookworm`

```console
$ docker pull redis@sha256:1aae156b97bda62ea7adf0ad0fa1e01985040b190209f669b82408caa110a3b6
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
$ docker pull redis@sha256:a99021b1e36a5820dbd79c04eba297494feeb9e7840f340da0cbbcd0f245ba07
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **52.9 MB (52859241 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8dd49c48fc91b9eb621aa2048e6a36ed8ad45f2dab1e9bccb4cb8f6ef8d3050f`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["redis-server"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:32:37 GMT
RUN set -eux; 	groupadd -r -g 999 redis; 	useradd -r -g redis -u 999 redis # buildkit
# Sat, 19 Dec 2026 02:32:39 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		tzdata 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:39:43 GMT
ENV REDIS_VERSION=8.2.13
# Sat, 19 Dec 2026 02:39:43 GMT
ARG REDIS_DOWNLOAD_URL=https://github.com/redis/redis/archive/refs/tags/8.2.13.tar.gz
# Sat, 19 Dec 2026 02:39:43 GMT
ARG REDIS_DOWNLOAD_SHA=7d5a9f71bd052e4657daa911f8fe18fc18bbeaad4e4b0481870d5fd9dd36aa2a
# Sat, 19 Dec 2026 02:39:43 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/archive/refs/tags/8.2.13.tar.gz REDIS_DOWNLOAD_SHA=7d5a9f71bd052e4657daa911f8fe18fc18bbeaad4e4b0481870d5fd9dd36aa2a
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		wget 		dpkg-dev 		gcc 		g++ 		libc6-dev 		libssl-dev 		make; 		arch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	case "$arch" in 		'amd64') export BUILD_WITH_MODULES=yes; export INSTALL_RUST_TOOLCHAIN=yes; export DISABLE_WERRORS=yes ;; 		'arm64') export BUILD_WITH_MODULES=yes; export INSTALL_RUST_TOOLCHAIN=yes; export DISABLE_WERRORS=yes ;; 		*) echo >&2 "Modules are NOT supported! unsupported architecture: '$arch'"; export BUILD_WITH_MODULES=no ;; 	esac; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		apt-get install -y --no-install-recommends 			git 			cmake 			python3 			python3-pip 			python3-venv 			python3-dev 			unzip 			rsync 			clang 			automake 			autoconf 			libtool 			g++; 	fi; 		rm -rf /var/lib/apt/lists/*; 		wget -O redis.tar.gz "$REDIS_DOWNLOAD_URL"; 	echo "$REDIS_DOWNLOAD_SHA *redis.tar.gz" | sha256sum -c -; 	mkdir -p /usr/src/redis; 	tar -xzf redis.tar.gz -C /usr/src/redis --strip-components=1; 	rm redis.tar.gz; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *1 *,.*[)],$' /usr/src/redis/src/config.c; 	sed -ri 's!^( *createBoolConfig[(]"protected-mode",.*, *)1( *,.*[)],)$!\10\2!' /usr/src/redis/src/config.c; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *0 *,.*[)],$' /usr/src/redis/src/config.c; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	extraJemallocConfigureFlags="--build=$gnuArch"; 	case "${arch##*-}" in 		amd64 | i386 | x32) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=12" ;; 		*) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=16" ;; 	esac; 	extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-hugepage=21"; 	grep -F 'cd jemalloc && ./configure ' /usr/src/redis/deps/Makefile; 	sed -ri 's!cd jemalloc && ./configure !&'"$extraJemallocConfigureFlags"' !' /usr/src/redis/deps/Makefile; 	grep -F "cd jemalloc && ./configure $extraJemallocConfigureFlags " /usr/src/redis/deps/Makefile; 		export BUILD_TLS=yes; 	make -C /usr/src/redis -j "$(nproc)" all; 	make -C /usr/src/redis install; 	make -C /usr/src/redis distclean; 	rm -r /usr/src/redis; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/cache/debconf/*; 		redis-cli --version; 	redis-server --version # buildkit
# Sat, 19 Dec 2026 02:39:43 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/archive/refs/tags/8.2.13.tar.gz REDIS_DOWNLOAD_SHA=7d5a9f71bd052e4657daa911f8fe18fc18bbeaad4e4b0481870d5fd9dd36aa2a
RUN mkdir /data && chown redis:redis /data # buildkit
# Sat, 19 Dec 2026 02:39:43 GMT
VOLUME [/data]
# Sat, 19 Dec 2026 02:39:43 GMT
WORKDIR /data
# Sat, 19 Dec 2026 02:39:43 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:39:43 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:39:43 GMT
EXPOSE map[6379/tcp:{}]
# Sat, 19 Dec 2026 02:39:43 GMT
CMD ["redis-server"]
```

-	Layers:
	-	`sha256:4f533ded413922a274cb1da49863b31e97ccade8007d1238b7644a7534bc3200`  
		Last Modified: Sat, 19 Dec 2026 01:16:14 GMT  
		Size: 28.3 MB (28253783 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:84c4b9d8558b7f0c303d661151edfe10149209e3f328c531fd045bae8a9476aa`  
		Last Modified: Sat, 19 Dec 2026 02:39:51 GMT  
		Size: 1.1 KB (1102 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:df2b17a893da599f640ae97fd66affc19ffbf1e60210b9babb9738ff355d2e9b`  
		Last Modified: Sat, 19 Dec 2026 02:39:51 GMT  
		Size: 873.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d930b02597010f3059f00dded976e066899d06f28702082f8a13754b67881e5d`  
		Last Modified: Sat, 19 Dec 2026 02:39:52 GMT  
		Size: 24.6 MB (24601163 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f164efa5e3b6a2dc2cfb230381e09533f42c4cf0b5512437157a05b84c7d50b8`  
		Last Modified: Sat, 19 Dec 2026 02:39:52 GMT  
		Size: 97.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:319c56735db740649ac979d035773c7fbc8ab214eca304ea51b3d1e78f6729c5`  
		Last Modified: Sat, 19 Dec 2026 02:39:53 GMT  
		Size: 2.2 KB (2191 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `redis:8-bookworm` - unknown; unknown

```console
$ docker pull redis@sha256:a638254cf3716f6c21072a77fa71feaab06682923c0e5f486b025b20226c7b6f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2410457 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:38244b9e8002a84fa3411111f398134e39c7d0f57cef33936c944e1c8b84a408`

```dockerfile
```

-	Layers:
	-	`sha256:ff9331a6d95e6c82ef1456433a9c368a38cf40a007c52a924881f57d8e2300e5`  
		Last Modified: Sat, 19 Dec 2026 02:39:52 GMT  
		Size: 2.4 MB (2382735 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:fced0fa6b3da33fccb37f8ebe578044882985e51209cf8d91109700f63c0df34`  
		Last Modified: Sat, 19 Dec 2026 02:39:51 GMT  
		Size: 27.7 KB (27722 bytes)  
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
$ docker pull redis@sha256:5df317146e0cf0e3bfecce06cc4dcdbbef7fbcdf0fb5794b68e4f50211b021cb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **52.3 MB (52326023 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:84c6ad6a36f6a046728927b698f5bed434b233f391b7333ad00f39b822ac6f2a`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["redis-server"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:36:54 GMT
RUN set -eux; 	groupadd -r -g 999 redis; 	useradd -r -g redis -u 999 redis # buildkit
# Sat, 19 Dec 2026 02:36:56 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		tzdata 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:43:43 GMT
ENV REDIS_VERSION=8.2.13
# Sat, 19 Dec 2026 02:43:43 GMT
ARG REDIS_DOWNLOAD_URL=https://github.com/redis/redis/archive/refs/tags/8.2.13.tar.gz
# Sat, 19 Dec 2026 02:43:43 GMT
ARG REDIS_DOWNLOAD_SHA=7d5a9f71bd052e4657daa911f8fe18fc18bbeaad4e4b0481870d5fd9dd36aa2a
# Sat, 19 Dec 2026 02:43:43 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/archive/refs/tags/8.2.13.tar.gz REDIS_DOWNLOAD_SHA=7d5a9f71bd052e4657daa911f8fe18fc18bbeaad4e4b0481870d5fd9dd36aa2a
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		wget 		dpkg-dev 		gcc 		g++ 		libc6-dev 		libssl-dev 		make; 		arch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	case "$arch" in 		'amd64') export BUILD_WITH_MODULES=yes; export INSTALL_RUST_TOOLCHAIN=yes; export DISABLE_WERRORS=yes ;; 		'arm64') export BUILD_WITH_MODULES=yes; export INSTALL_RUST_TOOLCHAIN=yes; export DISABLE_WERRORS=yes ;; 		*) echo >&2 "Modules are NOT supported! unsupported architecture: '$arch'"; export BUILD_WITH_MODULES=no ;; 	esac; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		apt-get install -y --no-install-recommends 			git 			cmake 			python3 			python3-pip 			python3-venv 			python3-dev 			unzip 			rsync 			clang 			automake 			autoconf 			libtool 			g++; 	fi; 		rm -rf /var/lib/apt/lists/*; 		wget -O redis.tar.gz "$REDIS_DOWNLOAD_URL"; 	echo "$REDIS_DOWNLOAD_SHA *redis.tar.gz" | sha256sum -c -; 	mkdir -p /usr/src/redis; 	tar -xzf redis.tar.gz -C /usr/src/redis --strip-components=1; 	rm redis.tar.gz; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *1 *,.*[)],$' /usr/src/redis/src/config.c; 	sed -ri 's!^( *createBoolConfig[(]"protected-mode",.*, *)1( *,.*[)],)$!\10\2!' /usr/src/redis/src/config.c; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *0 *,.*[)],$' /usr/src/redis/src/config.c; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	extraJemallocConfigureFlags="--build=$gnuArch"; 	case "${arch##*-}" in 		amd64 | i386 | x32) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=12" ;; 		*) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=16" ;; 	esac; 	extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-hugepage=21"; 	grep -F 'cd jemalloc && ./configure ' /usr/src/redis/deps/Makefile; 	sed -ri 's!cd jemalloc && ./configure !&'"$extraJemallocConfigureFlags"' !' /usr/src/redis/deps/Makefile; 	grep -F "cd jemalloc && ./configure $extraJemallocConfigureFlags " /usr/src/redis/deps/Makefile; 		export BUILD_TLS=yes; 	make -C /usr/src/redis -j "$(nproc)" all; 	make -C /usr/src/redis install; 	make -C /usr/src/redis distclean; 	rm -r /usr/src/redis; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/cache/debconf/*; 		redis-cli --version; 	redis-server --version # buildkit
# Sat, 19 Dec 2026 02:43:43 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/archive/refs/tags/8.2.13.tar.gz REDIS_DOWNLOAD_SHA=7d5a9f71bd052e4657daa911f8fe18fc18bbeaad4e4b0481870d5fd9dd36aa2a
RUN mkdir /data && chown redis:redis /data # buildkit
# Sat, 19 Dec 2026 02:43:43 GMT
VOLUME [/data]
# Sat, 19 Dec 2026 02:43:43 GMT
WORKDIR /data
# Sat, 19 Dec 2026 02:43:43 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:43:43 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:43:43 GMT
EXPOSE map[6379/tcp:{}]
# Sat, 19 Dec 2026 02:43:43 GMT
CMD ["redis-server"]
```

-	Layers:
	-	`sha256:e8aec582d9747d2837a39db4c7b4a443b1e28562159b1ad600f6237f25b83900`  
		Last Modified: Sat, 19 Dec 2026 01:15:56 GMT  
		Size: 28.2 MB (28154115 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1cce6692f3e67d1206e4490eb369e2ca2b59f81532f7a3e4981ed4cea1ca302f`  
		Last Modified: Sat, 19 Dec 2026 02:43:51 GMT  
		Size: 1.1 KB (1103 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:522385feafbd96c2baf0b75c0feeaf859db9db5b660d5053b79f09cb123edb05`  
		Last Modified: Sat, 19 Dec 2026 02:43:51 GMT  
		Size: 872.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:33272ee34fa50163564155dfdcb169a2805fb95b2ad9e7ea651089f1769ac5e4`  
		Last Modified: Sat, 19 Dec 2026 02:43:52 GMT  
		Size: 24.2 MB (24167614 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a90e0da55f349a24b5c83723102ea334d3beef0685250b1ec67681712a5e0a72`  
		Last Modified: Sat, 19 Dec 2026 02:43:51 GMT  
		Size: 97.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d3aef96768e780b8afafe3e6b457b18d53d4747d34fb289ed1a3796ae08a477c`  
		Last Modified: Sat, 19 Dec 2026 02:43:52 GMT  
		Size: 2.2 KB (2190 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `redis:8-bookworm` - unknown; unknown

```console
$ docker pull redis@sha256:407c8aaa7e924109da0a17f3b7ffd5ee94b63d558aa9b1f4fec2722a0790cb72
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2410913 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5997e0bb87dff4357fccbe74a8b5dcaeb766cce4800a39c792ee2596ed8dd694`

```dockerfile
```

-	Layers:
	-	`sha256:aa359f3b1a6f5a24442ee1ca22ce92e5f7ac55dcabf74df5fbb529e63d33efdd`  
		Last Modified: Sat, 19 Dec 2026 02:43:51 GMT  
		Size: 2.4 MB (2383016 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:af423c482751b90ae050afb443a1c1f4b76e53e12c8b97fa5c79fd22daaf9481`  
		Last Modified: Sat, 19 Dec 2026 02:43:51 GMT  
		Size: 27.9 KB (27897 bytes)  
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
