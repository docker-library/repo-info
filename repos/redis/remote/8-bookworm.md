## `redis:8-bookworm`

```console
$ docker pull redis@sha256:af882a19a8c1a631440473ac3442aa399d0c3440a8f2634e74f3e8926d8038a8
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
$ docker pull redis@sha256:5e81bfa7220e199c284ddbcc5d4161c9d38b0c553ec6ba361ff39192a9fa198f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **39.0 MB (38979174 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f49e28695e7d94363790495070e71ecb989ae0f14f83049d4ebbbc9599023b51`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["redis-server"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 03:17:24 GMT
RUN set -eux; 	groupadd -r -g 999 redis; 	useradd -r -g redis -u 999 redis # buildkit
# Sat, 19 Dec 2026 03:17:27 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		tzdata 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:18:22 GMT
ENV REDIS_VERSION=8.2.13
# Sat, 19 Dec 2026 03:18:22 GMT
ARG REDIS_DOWNLOAD_URL=https://github.com/redis/redis/archive/refs/tags/8.2.13.tar.gz
# Sat, 19 Dec 2026 03:18:22 GMT
ARG REDIS_DOWNLOAD_SHA=7d5a9f71bd052e4657daa911f8fe18fc18bbeaad4e4b0481870d5fd9dd36aa2a
# Sat, 19 Dec 2026 03:18:22 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/archive/refs/tags/8.2.13.tar.gz REDIS_DOWNLOAD_SHA=7d5a9f71bd052e4657daa911f8fe18fc18bbeaad4e4b0481870d5fd9dd36aa2a
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		wget 		dpkg-dev 		gcc 		g++ 		libc6-dev 		libssl-dev 		make; 		arch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	case "$arch" in 		'amd64') export BUILD_WITH_MODULES=yes; export INSTALL_RUST_TOOLCHAIN=yes; export DISABLE_WERRORS=yes ;; 		'arm64') export BUILD_WITH_MODULES=yes; export INSTALL_RUST_TOOLCHAIN=yes; export DISABLE_WERRORS=yes ;; 		*) echo >&2 "Modules are NOT supported! unsupported architecture: '$arch'"; export BUILD_WITH_MODULES=no ;; 	esac; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		apt-get install -y --no-install-recommends 			git 			cmake 			python3 			python3-pip 			python3-venv 			python3-dev 			unzip 			rsync 			clang 			automake 			autoconf 			libtool 			g++; 	fi; 		rm -rf /var/lib/apt/lists/*; 		wget -O redis.tar.gz "$REDIS_DOWNLOAD_URL"; 	echo "$REDIS_DOWNLOAD_SHA *redis.tar.gz" | sha256sum -c -; 	mkdir -p /usr/src/redis; 	tar -xzf redis.tar.gz -C /usr/src/redis --strip-components=1; 	rm redis.tar.gz; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *1 *,.*[)],$' /usr/src/redis/src/config.c; 	sed -ri 's!^( *createBoolConfig[(]"protected-mode",.*, *)1( *,.*[)],)$!\10\2!' /usr/src/redis/src/config.c; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *0 *,.*[)],$' /usr/src/redis/src/config.c; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	extraJemallocConfigureFlags="--build=$gnuArch"; 	case "${arch##*-}" in 		amd64 | i386 | x32) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=12" ;; 		*) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=16" ;; 	esac; 	extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-hugepage=21"; 	grep -F 'cd jemalloc && ./configure ' /usr/src/redis/deps/Makefile; 	sed -ri 's!cd jemalloc && ./configure !&'"$extraJemallocConfigureFlags"' !' /usr/src/redis/deps/Makefile; 	grep -F "cd jemalloc && ./configure $extraJemallocConfigureFlags " /usr/src/redis/deps/Makefile; 		export BUILD_TLS=yes; 	make -C /usr/src/redis -j "$(nproc)" all; 	make -C /usr/src/redis install; 	make -C /usr/src/redis distclean; 	rm -r /usr/src/redis; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/cache/debconf/*; 		redis-cli --version; 	redis-server --version # buildkit
# Sat, 19 Dec 2026 03:18:22 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/archive/refs/tags/8.2.13.tar.gz REDIS_DOWNLOAD_SHA=7d5a9f71bd052e4657daa911f8fe18fc18bbeaad4e4b0481870d5fd9dd36aa2a
RUN mkdir /data && chown redis:redis /data # buildkit
# Sat, 19 Dec 2026 03:18:22 GMT
VOLUME [/data]
# Sat, 19 Dec 2026 03:18:22 GMT
WORKDIR /data
# Sat, 19 Dec 2026 03:18:22 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 03:18:22 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 03:18:22 GMT
EXPOSE map[6379/tcp:{}]
# Sat, 19 Dec 2026 03:18:22 GMT
CMD ["redis-server"]
```

-	Layers:
	-	`sha256:a126e0a0ce2b104ead657bb5f53a33d62e864479a04749d8b19c47b0d5aaceb9`  
		Last Modified: Sat, 19 Dec 2026 01:15:04 GMT  
		Size: 24.0 MB (23965348 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:88b4dfd78355163aac255b02ac7b54ed756b2e7d9773fe5886ec3bc665db0231`  
		Last Modified: Sat, 19 Dec 2026 03:18:29 GMT  
		Size: 1.1 KB (1103 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d9adbba64580ea7ca882ad2a91c52e47be42171d6df13b8d6a8ec8a9cf7b089a`  
		Last Modified: Sat, 19 Dec 2026 03:18:29 GMT  
		Size: 872.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8fe2212e1c86f6a82186cab40661ff87087a161240b892db792a9edb88887f17`  
		Last Modified: Sat, 19 Dec 2026 03:18:30 GMT  
		Size: 15.0 MB (15009538 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a70616076a98adf049391f06c7afd605abed306e244bc5b4d46478a08de56a06`  
		Last Modified: Sat, 19 Dec 2026 03:18:29 GMT  
		Size: 97.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b8c9cdfe933b391d911c3ca4b2ac926d977f19b2d5993b33f608ed741b6c6325`  
		Last Modified: Sat, 19 Dec 2026 03:18:30 GMT  
		Size: 2.2 KB (2184 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `redis:8-bookworm` - unknown; unknown

```console
$ docker pull redis@sha256:8012cef6791c3054d15ff747749d24389538ac56276550c8970bb3dc00c1c61b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2412831 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bb5b2ef5be48f6cd0573f774289aa9ff0a65371ce2724a18e0c7c80f8efe343b`

```dockerfile
```

-	Layers:
	-	`sha256:0cdbba1e8f69c5944b788bb3e2ea45b6859cecf64ade0d43c9b3ba47673fbdfb`  
		Last Modified: Sat, 19 Dec 2026 03:18:30 GMT  
		Size: 2.4 MB (2384972 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e3227b336b62a8ce80be9ccf158ee9942afdf766b099a9fb24280049d716eb9c`  
		Last Modified: Sat, 19 Dec 2026 03:18:29 GMT  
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
$ docker pull redis@sha256:78414bdd344c7b1415b6daeace7c7a0e4bd6cf5b3ef33887e5a0ef04ae6df682
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **44.4 MB (44429757 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:90e933188efd72584812f5f64c13d220586244d760d0dcbe44eb7a58f8b15e92`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["redis-server"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:42:02 GMT
RUN set -eux; 	groupadd -r -g 999 redis; 	useradd -r -g redis -u 999 redis # buildkit
# Sat, 19 Dec 2026 02:42:05 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		tzdata 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:43:06 GMT
ENV REDIS_VERSION=8.2.13
# Sat, 19 Dec 2026 02:43:06 GMT
ARG REDIS_DOWNLOAD_URL=https://github.com/redis/redis/archive/refs/tags/8.2.13.tar.gz
# Sat, 19 Dec 2026 02:43:06 GMT
ARG REDIS_DOWNLOAD_SHA=7d5a9f71bd052e4657daa911f8fe18fc18bbeaad4e4b0481870d5fd9dd36aa2a
# Sat, 19 Dec 2026 02:43:06 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/archive/refs/tags/8.2.13.tar.gz REDIS_DOWNLOAD_SHA=7d5a9f71bd052e4657daa911f8fe18fc18bbeaad4e4b0481870d5fd9dd36aa2a
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		wget 		dpkg-dev 		gcc 		g++ 		libc6-dev 		libssl-dev 		make; 		arch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	case "$arch" in 		'amd64') export BUILD_WITH_MODULES=yes; export INSTALL_RUST_TOOLCHAIN=yes; export DISABLE_WERRORS=yes ;; 		'arm64') export BUILD_WITH_MODULES=yes; export INSTALL_RUST_TOOLCHAIN=yes; export DISABLE_WERRORS=yes ;; 		*) echo >&2 "Modules are NOT supported! unsupported architecture: '$arch'"; export BUILD_WITH_MODULES=no ;; 	esac; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		apt-get install -y --no-install-recommends 			git 			cmake 			python3 			python3-pip 			python3-venv 			python3-dev 			unzip 			rsync 			clang 			automake 			autoconf 			libtool 			g++; 	fi; 		rm -rf /var/lib/apt/lists/*; 		wget -O redis.tar.gz "$REDIS_DOWNLOAD_URL"; 	echo "$REDIS_DOWNLOAD_SHA *redis.tar.gz" | sha256sum -c -; 	mkdir -p /usr/src/redis; 	tar -xzf redis.tar.gz -C /usr/src/redis --strip-components=1; 	rm redis.tar.gz; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *1 *,.*[)],$' /usr/src/redis/src/config.c; 	sed -ri 's!^( *createBoolConfig[(]"protected-mode",.*, *)1( *,.*[)],)$!\10\2!' /usr/src/redis/src/config.c; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *0 *,.*[)],$' /usr/src/redis/src/config.c; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	extraJemallocConfigureFlags="--build=$gnuArch"; 	case "${arch##*-}" in 		amd64 | i386 | x32) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=12" ;; 		*) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=16" ;; 	esac; 	extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-hugepage=21"; 	grep -F 'cd jemalloc && ./configure ' /usr/src/redis/deps/Makefile; 	sed -ri 's!cd jemalloc && ./configure !&'"$extraJemallocConfigureFlags"' !' /usr/src/redis/deps/Makefile; 	grep -F "cd jemalloc && ./configure $extraJemallocConfigureFlags " /usr/src/redis/deps/Makefile; 		export BUILD_TLS=yes; 	make -C /usr/src/redis -j "$(nproc)" all; 	make -C /usr/src/redis install; 	make -C /usr/src/redis distclean; 	rm -r /usr/src/redis; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/cache/debconf/*; 		redis-cli --version; 	redis-server --version # buildkit
# Sat, 19 Dec 2026 02:43:06 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/archive/refs/tags/8.2.13.tar.gz REDIS_DOWNLOAD_SHA=7d5a9f71bd052e4657daa911f8fe18fc18bbeaad4e4b0481870d5fd9dd36aa2a
RUN mkdir /data && chown redis:redis /data # buildkit
# Sat, 19 Dec 2026 02:43:06 GMT
VOLUME [/data]
# Sat, 19 Dec 2026 02:43:06 GMT
WORKDIR /data
# Sat, 19 Dec 2026 02:43:06 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:43:06 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:43:06 GMT
EXPOSE map[6379/tcp:{}]
# Sat, 19 Dec 2026 02:43:06 GMT
CMD ["redis-server"]
```

-	Layers:
	-	`sha256:ce502e81c411fea7dc8dc984a1aa077481403e8bf74efaf5e9f0ce2b6882a5f3`  
		Last Modified: Sat, 19 Dec 2026 01:16:22 GMT  
		Size: 29.2 MB (29242517 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:91c788d752217995cd084fcd7b8b099208e4589bd9b48cc186f74eaba4c6322e`  
		Last Modified: Sat, 19 Dec 2026 02:43:14 GMT  
		Size: 1.1 KB (1103 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:713913711a55e9b16d6b323ec1878814e4d3f3f4c4f1b847d13648bcac74036d`  
		Last Modified: Sat, 19 Dec 2026 02:43:14 GMT  
		Size: 870.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:357282ba7adb3a574bffa95ea14a71965c52d691fdf2270ab3dea8c50ab84513`  
		Last Modified: Sat, 19 Dec 2026 02:43:14 GMT  
		Size: 15.2 MB (15182956 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8b21dde0a3f4d2c1539aab348825701e48f0e402093abfa23b6b5a95529b0320`  
		Last Modified: Sat, 19 Dec 2026 02:43:14 GMT  
		Size: 97.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3a6aac825809df46153af86ce483ef60c36c08e08e59e8e1bdb1b0241d20df72`  
		Last Modified: Sat, 19 Dec 2026 02:43:15 GMT  
		Size: 2.2 KB (2182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `redis:8-bookworm` - unknown; unknown

```console
$ docker pull redis@sha256:cf0753aeb0a5a9c940bb62983f880df098827176a2bdc318e07b3dd78cfc2e13
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2407497 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0c53ab19152a9e3852b97a17f073b436c2c91b7347e2007b937947aa33930adf`

```dockerfile
```

-	Layers:
	-	`sha256:c9672f11c9ac7bf249299a9c1d08a3f9428f5e2f3e4fe5e0ba1500a081c558a5`  
		Last Modified: Sat, 19 Dec 2026 02:43:14 GMT  
		Size: 2.4 MB (2379821 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:30d1149737518b5794a89cd1fcc6b18a3b98fd8cc009b9083608e9aa7b341701`  
		Last Modified: Sat, 19 Dec 2026 02:43:14 GMT  
		Size: 27.7 KB (27676 bytes)  
		MIME: application/vnd.in-toto+json

### `redis:8-bookworm` - linux; ppc64le

```console
$ docker pull redis@sha256:6a1d6b889b7f792835406d217d1fbf9d4069bf68da5fafc29d9deefc19e3e648
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **48.9 MB (48945109 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:181b3743aebc3ad9cf4107b182bddd7959a4a35ec932ad53cb7813fc2cad0692`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["redis-server"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 04:42:33 GMT
RUN set -eux; 	groupadd -r -g 999 redis; 	useradd -r -g redis -u 999 redis # buildkit
# Sat, 19 Dec 2026 04:42:38 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		tzdata 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 04:44:18 GMT
ENV REDIS_VERSION=8.2.13
# Sat, 19 Dec 2026 04:44:18 GMT
ARG REDIS_DOWNLOAD_URL=https://github.com/redis/redis/archive/refs/tags/8.2.13.tar.gz
# Sat, 19 Dec 2026 04:44:18 GMT
ARG REDIS_DOWNLOAD_SHA=7d5a9f71bd052e4657daa911f8fe18fc18bbeaad4e4b0481870d5fd9dd36aa2a
# Sat, 19 Dec 2026 04:44:18 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/archive/refs/tags/8.2.13.tar.gz REDIS_DOWNLOAD_SHA=7d5a9f71bd052e4657daa911f8fe18fc18bbeaad4e4b0481870d5fd9dd36aa2a
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		wget 		dpkg-dev 		gcc 		g++ 		libc6-dev 		libssl-dev 		make; 		arch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	case "$arch" in 		'amd64') export BUILD_WITH_MODULES=yes; export INSTALL_RUST_TOOLCHAIN=yes; export DISABLE_WERRORS=yes ;; 		'arm64') export BUILD_WITH_MODULES=yes; export INSTALL_RUST_TOOLCHAIN=yes; export DISABLE_WERRORS=yes ;; 		*) echo >&2 "Modules are NOT supported! unsupported architecture: '$arch'"; export BUILD_WITH_MODULES=no ;; 	esac; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		apt-get install -y --no-install-recommends 			git 			cmake 			python3 			python3-pip 			python3-venv 			python3-dev 			unzip 			rsync 			clang 			automake 			autoconf 			libtool 			g++; 	fi; 		rm -rf /var/lib/apt/lists/*; 		wget -O redis.tar.gz "$REDIS_DOWNLOAD_URL"; 	echo "$REDIS_DOWNLOAD_SHA *redis.tar.gz" | sha256sum -c -; 	mkdir -p /usr/src/redis; 	tar -xzf redis.tar.gz -C /usr/src/redis --strip-components=1; 	rm redis.tar.gz; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *1 *,.*[)],$' /usr/src/redis/src/config.c; 	sed -ri 's!^( *createBoolConfig[(]"protected-mode",.*, *)1( *,.*[)],)$!\10\2!' /usr/src/redis/src/config.c; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *0 *,.*[)],$' /usr/src/redis/src/config.c; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	extraJemallocConfigureFlags="--build=$gnuArch"; 	case "${arch##*-}" in 		amd64 | i386 | x32) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=12" ;; 		*) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=16" ;; 	esac; 	extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-hugepage=21"; 	grep -F 'cd jemalloc && ./configure ' /usr/src/redis/deps/Makefile; 	sed -ri 's!cd jemalloc && ./configure !&'"$extraJemallocConfigureFlags"' !' /usr/src/redis/deps/Makefile; 	grep -F "cd jemalloc && ./configure $extraJemallocConfigureFlags " /usr/src/redis/deps/Makefile; 		export BUILD_TLS=yes; 	make -C /usr/src/redis -j "$(nproc)" all; 	make -C /usr/src/redis install; 	make -C /usr/src/redis distclean; 	rm -r /usr/src/redis; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/cache/debconf/*; 		redis-cli --version; 	redis-server --version # buildkit
# Sat, 19 Dec 2026 04:44:18 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/archive/refs/tags/8.2.13.tar.gz REDIS_DOWNLOAD_SHA=7d5a9f71bd052e4657daa911f8fe18fc18bbeaad4e4b0481870d5fd9dd36aa2a
RUN mkdir /data && chown redis:redis /data # buildkit
# Sat, 19 Dec 2026 04:44:18 GMT
VOLUME [/data]
# Sat, 19 Dec 2026 04:44:18 GMT
WORKDIR /data
# Sat, 19 Dec 2026 04:44:19 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 04:44:19 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 04:44:19 GMT
EXPOSE map[6379/tcp:{}]
# Sat, 19 Dec 2026 04:44:19 GMT
CMD ["redis-server"]
```

-	Layers:
	-	`sha256:fbd221c38139283867b43213e565333d03e80e13ea06e98d50f7efdac0381ae6`  
		Last Modified: Sat, 19 Dec 2026 01:15:22 GMT  
		Size: 32.1 MB (32087386 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:071cca22d7cd31fff622857dacd127c2fe885517838cf41ed722e91906d94c8a`  
		Last Modified: Sat, 19 Dec 2026 04:44:36 GMT  
		Size: 1.1 KB (1104 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c46ceb64a376e76d27f403e4e6ee576ae996d4ce6bf3eacafaa88cbecaab7810`  
		Last Modified: Sat, 19 Dec 2026 04:44:36 GMT  
		Size: 873.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8717f4b493cc0a6c321fc03e2e7c17a259504be742dc568a1717975d4385f6e9`  
		Last Modified: Sat, 19 Dec 2026 04:44:36 GMT  
		Size: 16.9 MB (16853435 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:79352ffb3cd2ac63b12c785da9576086b6f7d7dfdce834482cdf3ac763f225c8`  
		Last Modified: Sat, 19 Dec 2026 04:44:36 GMT  
		Size: 97.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ffabb4f38b5e5aee40916f816d18aacbbec38da401b34b57549f1d43a3442343`  
		Last Modified: Sat, 19 Dec 2026 04:44:37 GMT  
		Size: 2.2 KB (2182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `redis:8-bookworm` - unknown; unknown

```console
$ docker pull redis@sha256:77ddb7a62acefe068304be9b457795a7b579c02077647b73b0ee55239bda115f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2415088 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7e5ca4524b3f98544ef7ae26cc195519d5ce176313b48877c081d75162857c79`

```dockerfile
```

-	Layers:
	-	`sha256:6960d51f937347654d69d543cee663d7b4866254523d5b8f8ccfd9e135246033`  
		Last Modified: Sat, 19 Dec 2026 04:44:36 GMT  
		Size: 2.4 MB (2387303 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:bd69ac30571b66ad72c9cb0fd12f8700cc00b0a70639de420f9be8a9b528225a`  
		Last Modified: Sat, 19 Dec 2026 04:44:36 GMT  
		Size: 27.8 KB (27785 bytes)  
		MIME: application/vnd.in-toto+json
