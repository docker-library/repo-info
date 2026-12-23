## `redis:8-trixie`

```console
$ docker pull redis@sha256:1a83f8503a70bf0197c8a1dbf96a12ade5954714e9170955cc6e9159431b7a71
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

### `redis:8-trixie` - linux; amd64

```console
$ docker pull redis@sha256:2b35f3c18edf60c6c7ba74d3f1515c2bd975b1b7b67222d6f248f63bb123da7a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **59.0 MB (58965420 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ecbf5f004271802de91b6274f9e05aebcab31a7a82cd448a420c506f1733a1f7`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["redis-server"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:32:13 GMT
RUN set -eux; 	groupadd -r -g 999 redis; 	useradd -r -g redis -u 999 redis # buildkit
# Sat, 19 Dec 2026 02:32:15 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		tzdata 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:39:42 GMT
ENV REDIS_VERSION=8.12.2
# Sat, 19 Dec 2026 02:39:42 GMT
ARG REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.2/redis-full-8.12.2.tar.gz
# Sat, 19 Dec 2026 02:39:42 GMT
ARG REDIS_DOWNLOAD_SHA=29541480b7c953f555e18f0405fa3444a4df60e0140fcbfb7064d151b528d29a
# Sat, 19 Dec 2026 02:39:42 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.2/redis-full-8.12.2.tar.gz REDIS_DOWNLOAD_SHA=29541480b7c953f555e18f0405fa3444a4df60e0140fcbfb7064d151b528d29a
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		wget 		dpkg-dev 		gcc 		g++ 		libc6-dev 		libssl-dev 		libsystemd-dev 		libzstd-dev 		pkg-config 		make; 		arch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	case "$arch" in 		'amd64' | 'arm64') BUILD_WITH_MODULES=yes ;; 		*) echo >&2 "Modules are NOT supported! unsupported architecture: '$arch'"; BUILD_WITH_MODULES=no ;; 	esac; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		echo 'deb http://deb.debian.org/debian trixie-backports main' > /etc/apt/sources.list.d/backports.list; 		apt-get update; 		apt-get install -y --no-install-recommends 			git 			cmake 			python3 			python3-pip 			python3-venv 			python3-dev 			unzip 			rsync 			automake 			autoconf 			libtool 			g++; 		apt-get install -y --no-install-recommends clang-21 lld-21 llvm-21; 		export PATH="/usr/lib/llvm-21/bin:$PATH"; 	fi; 		rm -f /etc/apt/sources.list.d/backports.list; 	rm -rf /var/lib/apt/lists/*; 		wget -O redis.tar.gz "$REDIS_DOWNLOAD_URL"; 	echo "$REDIS_DOWNLOAD_SHA *redis.tar.gz" | sha256sum -c -; 	mkdir -p /usr/src/redis; 	tar -xzf redis.tar.gz -C /usr/src/redis --strip-components=1; 	rm redis.tar.gz; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *1 *,.*[)],$' /usr/src/redis/src/config.c; 	sed -ri 's!^( *createBoolConfig[(]"protected-mode",.*, *)1( *,.*[)],)$!\10\2!' /usr/src/redis/src/config.c; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *0 *,.*[)],$' /usr/src/redis/src/config.c; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	extraJemallocConfigureFlags="--build=$gnuArch"; 	case "${arch##*-}" in 		amd64 | i386 | x32) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=12" ;; 		*) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=16" ;; 	esac; 	extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-hugepage=21"; 	grep -F 'cd jemalloc && ./configure ' /usr/src/redis/deps/Makefile; 	sed -ri 's!cd jemalloc && ./configure !&'"$extraJemallocConfigureFlags"' !' /usr/src/redis/deps/Makefile; 	grep -F "cd jemalloc && ./configure $extraJemallocConfigureFlags " /usr/src/redis/deps/Makefile; 		export BUILD_TLS=yes; 	export BUILD_COMPRESSION=yes; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		export LTO=1; 		make -C /usr/src/redis/modules install-rust INSTALL_RUST_TOOLCHAIN=yes; 		make -C /usr/src/redis -j "$(nproc)" deploy; 		make -C /usr/src/redis/modules uninstall-rust INSTALL_RUST_TOOLCHAIN=yes; 	else 		make -C /usr/src/redis -j "$(nproc)" deploy redis; 	fi; 	rm -r /usr/src/redis; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/cache/debconf/*; 		redis-cli --version; 	redis-server --version # buildkit
# Sat, 19 Dec 2026 02:39:42 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.2/redis-full-8.12.2.tar.gz REDIS_DOWNLOAD_SHA=29541480b7c953f555e18f0405fa3444a4df60e0140fcbfb7064d151b528d29a
RUN mkdir /data && chown redis:redis /data # buildkit
# Sat, 19 Dec 2026 02:39:42 GMT
WORKDIR /data
# Sat, 19 Dec 2026 02:39:42 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:39:42 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:39:42 GMT
EXPOSE map[6379/tcp:{}]
# Sat, 19 Dec 2026 02:39:42 GMT
CMD ["redis-server"]
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:950bdbea42bbd42e5c7192cf3d410c2edc1ebf13f8650c241ea6f64a3426e0c7`  
		Last Modified: Sat, 19 Dec 2026 02:39:51 GMT  
		Size: 1.1 KB (1100 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9a4e1ad9185fc4923d6d9e03671be5f9386f100f5c01c441b96ae301185934ba`  
		Last Modified: Sat, 19 Dec 2026 02:39:51 GMT  
		Size: 941.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:11ce85efd65c81d3887bedec8021150b222fc52d8f215cfc700380ec1a46a827`  
		Last Modified: Sat, 19 Dec 2026 02:39:51 GMT  
		Size: 29.0 MB (29031255 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:418502f07e213cc074090f79f6756a1f3beed7ab324ee0a32d179baacde45b29`  
		Last Modified: Sat, 19 Dec 2026 02:39:51 GMT  
		Size: 97.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:56e4631888c8b8a2f680afbac369e1bbb3f2c75926111ba019f70bf36b08c53a`  
		Last Modified: Sat, 19 Dec 2026 02:39:52 GMT  
		Size: 2.2 KB (2180 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `redis:8-trixie` - unknown; unknown

```console
$ docker pull redis@sha256:8695b239f96f136181bcf55e3ce0bd2c11fd6ad23bf772699b6b65777ac30373
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2027433 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:430000289a08f491e6f082ec7591cab27bf13e8ad75427ec44854edcb9e871fc`

```dockerfile
```

-	Layers:
	-	`sha256:b71a1c764e7d15eb76af948de45580f50cf338b654e6efaa4c0130a523c1317c`  
		Last Modified: Sat, 19 Dec 2026 02:39:51 GMT  
		Size: 2.0 MB (1997146 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9cd1bbfe8d015d1b9c362d5162376722084639768cf7d6760d0843917079d1d7`  
		Last Modified: Sat, 19 Dec 2026 02:39:50 GMT  
		Size: 30.3 KB (30287 bytes)  
		MIME: application/vnd.in-toto+json

### `redis:8-trixie` - linux; arm variant v5

```console
$ docker pull redis@sha256:e6f9f138084f9069ae88296da71dc3d6e13ab902f9193b8c90af6e09d2e95d4b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **44.3 MB (44323391 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3cc097982f6d735926fa70653fc0c129c5a9cf5ab1496fe42fd1e9428e51c492`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["redis-server"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armel' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:34:11 GMT
RUN set -eux; 	groupadd -r -g 999 redis; 	useradd -r -g redis -u 999 redis # buildkit
# Sat, 19 Dec 2026 02:34:16 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		tzdata 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:36:02 GMT
ENV REDIS_VERSION=8.12.2
# Sat, 19 Dec 2026 02:36:02 GMT
ARG REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.2/redis-full-8.12.2.tar.gz
# Sat, 19 Dec 2026 02:36:02 GMT
ARG REDIS_DOWNLOAD_SHA=29541480b7c953f555e18f0405fa3444a4df60e0140fcbfb7064d151b528d29a
# Sat, 19 Dec 2026 02:36:02 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.2/redis-full-8.12.2.tar.gz REDIS_DOWNLOAD_SHA=29541480b7c953f555e18f0405fa3444a4df60e0140fcbfb7064d151b528d29a
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		wget 		dpkg-dev 		gcc 		g++ 		libc6-dev 		libssl-dev 		libsystemd-dev 		libzstd-dev 		pkg-config 		make; 		arch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	case "$arch" in 		'amd64' | 'arm64') BUILD_WITH_MODULES=yes ;; 		*) echo >&2 "Modules are NOT supported! unsupported architecture: '$arch'"; BUILD_WITH_MODULES=no ;; 	esac; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		echo 'deb http://deb.debian.org/debian trixie-backports main' > /etc/apt/sources.list.d/backports.list; 		apt-get update; 		apt-get install -y --no-install-recommends 			git 			cmake 			python3 			python3-pip 			python3-venv 			python3-dev 			unzip 			rsync 			automake 			autoconf 			libtool 			g++; 		apt-get install -y --no-install-recommends clang-21 lld-21 llvm-21; 		export PATH="/usr/lib/llvm-21/bin:$PATH"; 	fi; 		rm -f /etc/apt/sources.list.d/backports.list; 	rm -rf /var/lib/apt/lists/*; 		wget -O redis.tar.gz "$REDIS_DOWNLOAD_URL"; 	echo "$REDIS_DOWNLOAD_SHA *redis.tar.gz" | sha256sum -c -; 	mkdir -p /usr/src/redis; 	tar -xzf redis.tar.gz -C /usr/src/redis --strip-components=1; 	rm redis.tar.gz; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *1 *,.*[)],$' /usr/src/redis/src/config.c; 	sed -ri 's!^( *createBoolConfig[(]"protected-mode",.*, *)1( *,.*[)],)$!\10\2!' /usr/src/redis/src/config.c; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *0 *,.*[)],$' /usr/src/redis/src/config.c; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	extraJemallocConfigureFlags="--build=$gnuArch"; 	case "${arch##*-}" in 		amd64 | i386 | x32) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=12" ;; 		*) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=16" ;; 	esac; 	extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-hugepage=21"; 	grep -F 'cd jemalloc && ./configure ' /usr/src/redis/deps/Makefile; 	sed -ri 's!cd jemalloc && ./configure !&'"$extraJemallocConfigureFlags"' !' /usr/src/redis/deps/Makefile; 	grep -F "cd jemalloc && ./configure $extraJemallocConfigureFlags " /usr/src/redis/deps/Makefile; 		export BUILD_TLS=yes; 	export BUILD_COMPRESSION=yes; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		export LTO=1; 		make -C /usr/src/redis/modules install-rust INSTALL_RUST_TOOLCHAIN=yes; 		make -C /usr/src/redis -j "$(nproc)" deploy; 		make -C /usr/src/redis/modules uninstall-rust INSTALL_RUST_TOOLCHAIN=yes; 	else 		make -C /usr/src/redis -j "$(nproc)" deploy redis; 	fi; 	rm -r /usr/src/redis; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/cache/debconf/*; 		redis-cli --version; 	redis-server --version # buildkit
# Sat, 19 Dec 2026 02:36:02 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.2/redis-full-8.12.2.tar.gz REDIS_DOWNLOAD_SHA=29541480b7c953f555e18f0405fa3444a4df60e0140fcbfb7064d151b528d29a
RUN mkdir /data && chown redis:redis /data # buildkit
# Sat, 19 Dec 2026 02:36:02 GMT
WORKDIR /data
# Sat, 19 Dec 2026 02:36:03 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:36:03 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:36:03 GMT
EXPOSE map[6379/tcp:{}]
# Sat, 19 Dec 2026 02:36:03 GMT
CMD ["redis-server"]
```

-	Layers:
	-	`sha256:3d0dabce55fb6fcd7ffd88ac78361d9c054eb1f9df99ca2b138f247463822874`  
		Last Modified: Sat, 19 Dec 2026 01:14:59 GMT  
		Size: 28.1 MB (28096397 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f9a06eae69725dbfd9ae88bdb5919c9dda1398b05f4755fe8e4fa7ba736c270c`  
		Last Modified: Sat, 19 Dec 2026 02:36:10 GMT  
		Size: 1.1 KB (1101 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:462d76f4f9d7e5a423feb40c17aa5092ef06ed8a42739327dd11d5acd517f90c`  
		Last Modified: Sat, 19 Dec 2026 02:36:10 GMT  
		Size: 942.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:85b44928be6b2d4d2bd2937ec3bfd43cfd5c342ee60cfdbf24bc0c04d080d0b8`  
		Last Modified: Sat, 19 Dec 2026 02:36:11 GMT  
		Size: 16.2 MB (16222640 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fa6a1eb544e3b02cd3053459a94ac782c2e6b0304d2c894fb7bd134516ceef08`  
		Last Modified: Sat, 19 Dec 2026 02:36:10 GMT  
		Size: 97.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8957c1088de2842125203d7162822d9f0e4a9bc08b1633913c6a81c1436d258b`  
		Last Modified: Sat, 19 Dec 2026 02:36:11 GMT  
		Size: 2.2 KB (2182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `redis:8-trixie` - unknown; unknown

```console
$ docker pull redis@sha256:0e567b1b782f4ab5a9651b605457877880537e7aecdd811e75f81357a15ba93e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2032038 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fd07feb60c706c75e37c0f5a9f41821973c76347c4f0262a08e89daacfb5f244`

```dockerfile
```

-	Layers:
	-	`sha256:e49c4642913e0237ce60dcaa05f7f8859cc20192f248205964bb1cf9ff867076`  
		Last Modified: Sat, 19 Dec 2026 02:36:10 GMT  
		Size: 2.0 MB (2001600 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:13291d09437df9a903f05dfd4dedd85b17a4c13ef43da2853a5787293b07bb3e`  
		Last Modified: Sat, 19 Dec 2026 02:36:10 GMT  
		Size: 30.4 KB (30438 bytes)  
		MIME: application/vnd.in-toto+json

### `redis:8-trixie` - linux; arm variant v7

```console
$ docker pull redis@sha256:8f2461c3cb6394a64e9cdecce5cc44e674bc5ddad195ceab67caa8adc32125c6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **42.3 MB (42327510 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7a4a7d0705e6b53336788e9e67b3b14015a704ba00272686e4f1466828c87677`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["redis-server"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:16:28 GMT
RUN set -eux; 	groupadd -r -g 999 redis; 	useradd -r -g redis -u 999 redis # buildkit
# Sat, 19 Dec 2026 03:16:32 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		tzdata 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:18:04 GMT
ENV REDIS_VERSION=8.12.2
# Sat, 19 Dec 2026 03:18:04 GMT
ARG REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.2/redis-full-8.12.2.tar.gz
# Sat, 19 Dec 2026 03:18:04 GMT
ARG REDIS_DOWNLOAD_SHA=29541480b7c953f555e18f0405fa3444a4df60e0140fcbfb7064d151b528d29a
# Sat, 19 Dec 2026 03:18:04 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.2/redis-full-8.12.2.tar.gz REDIS_DOWNLOAD_SHA=29541480b7c953f555e18f0405fa3444a4df60e0140fcbfb7064d151b528d29a
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		wget 		dpkg-dev 		gcc 		g++ 		libc6-dev 		libssl-dev 		libsystemd-dev 		libzstd-dev 		pkg-config 		make; 		arch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	case "$arch" in 		'amd64' | 'arm64') BUILD_WITH_MODULES=yes ;; 		*) echo >&2 "Modules are NOT supported! unsupported architecture: '$arch'"; BUILD_WITH_MODULES=no ;; 	esac; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		echo 'deb http://deb.debian.org/debian trixie-backports main' > /etc/apt/sources.list.d/backports.list; 		apt-get update; 		apt-get install -y --no-install-recommends 			git 			cmake 			python3 			python3-pip 			python3-venv 			python3-dev 			unzip 			rsync 			automake 			autoconf 			libtool 			g++; 		apt-get install -y --no-install-recommends clang-21 lld-21 llvm-21; 		export PATH="/usr/lib/llvm-21/bin:$PATH"; 	fi; 		rm -f /etc/apt/sources.list.d/backports.list; 	rm -rf /var/lib/apt/lists/*; 		wget -O redis.tar.gz "$REDIS_DOWNLOAD_URL"; 	echo "$REDIS_DOWNLOAD_SHA *redis.tar.gz" | sha256sum -c -; 	mkdir -p /usr/src/redis; 	tar -xzf redis.tar.gz -C /usr/src/redis --strip-components=1; 	rm redis.tar.gz; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *1 *,.*[)],$' /usr/src/redis/src/config.c; 	sed -ri 's!^( *createBoolConfig[(]"protected-mode",.*, *)1( *,.*[)],)$!\10\2!' /usr/src/redis/src/config.c; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *0 *,.*[)],$' /usr/src/redis/src/config.c; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	extraJemallocConfigureFlags="--build=$gnuArch"; 	case "${arch##*-}" in 		amd64 | i386 | x32) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=12" ;; 		*) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=16" ;; 	esac; 	extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-hugepage=21"; 	grep -F 'cd jemalloc && ./configure ' /usr/src/redis/deps/Makefile; 	sed -ri 's!cd jemalloc && ./configure !&'"$extraJemallocConfigureFlags"' !' /usr/src/redis/deps/Makefile; 	grep -F "cd jemalloc && ./configure $extraJemallocConfigureFlags " /usr/src/redis/deps/Makefile; 		export BUILD_TLS=yes; 	export BUILD_COMPRESSION=yes; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		export LTO=1; 		make -C /usr/src/redis/modules install-rust INSTALL_RUST_TOOLCHAIN=yes; 		make -C /usr/src/redis -j "$(nproc)" deploy; 		make -C /usr/src/redis/modules uninstall-rust INSTALL_RUST_TOOLCHAIN=yes; 	else 		make -C /usr/src/redis -j "$(nproc)" deploy redis; 	fi; 	rm -r /usr/src/redis; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/cache/debconf/*; 		redis-cli --version; 	redis-server --version # buildkit
# Sat, 19 Dec 2026 03:18:04 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.2/redis-full-8.12.2.tar.gz REDIS_DOWNLOAD_SHA=29541480b7c953f555e18f0405fa3444a4df60e0140fcbfb7064d151b528d29a
RUN mkdir /data && chown redis:redis /data # buildkit
# Sat, 19 Dec 2026 03:18:04 GMT
WORKDIR /data
# Sat, 19 Dec 2026 03:18:04 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 03:18:04 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 03:18:04 GMT
EXPOSE map[6379/tcp:{}]
# Sat, 19 Dec 2026 03:18:04 GMT
CMD ["redis-server"]
```

-	Layers:
	-	`sha256:67ddc0e63a62f9370b2107407107cd4b1bc90be9db4d27a74cd0283f1beac1d2`  
		Last Modified: Sat, 19 Dec 2026 01:15:40 GMT  
		Size: 26.3 MB (26348740 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dbb95568f7bf3464f7be116ce1824881b36c8b166d80680fe66c2089ec7a16d6`  
		Last Modified: Sat, 19 Dec 2026 03:18:11 GMT  
		Size: 1.1 KB (1103 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:21b55d74df282f07dc7208acce9edfde89bf943eb05c65440c7b72967eb2d281`  
		Last Modified: Sat, 19 Dec 2026 03:18:11 GMT  
		Size: 939.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9237ae3676257db6e71c0bc050f091e3429250b71490ba39e7b3a6a38cb5938`  
		Last Modified: Sat, 19 Dec 2026 03:18:12 GMT  
		Size: 16.0 MB (15974418 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3efae128618a8f23a0546c43ba19b575de81ae8c39f6f05cdeb65100dc87e77f`  
		Last Modified: Sat, 19 Dec 2026 03:18:11 GMT  
		Size: 97.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:83df0bb655ab70cb4f793092b38083499cc45f4d70287ce988a7dd6d9db1c954`  
		Last Modified: Sat, 19 Dec 2026 03:18:12 GMT  
		Size: 2.2 KB (2181 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `redis:8-trixie` - unknown; unknown

```console
$ docker pull redis@sha256:7b8aea4863961e1998d5c00a68daf5686ef04f39ffc249e9079ffd9df5380608
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2029014 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a55c763df318b5eb0d687644f697bc38990802a6822479ed02ab7b1a27fa0d71`

```dockerfile
```

-	Layers:
	-	`sha256:e6bc8da753534c3ab8160c855b97f763523b8df9771ce9d88d1571c179a62622`  
		Last Modified: Sat, 19 Dec 2026 03:18:11 GMT  
		Size: 2.0 MB (1998576 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:97684de8f0c2eb958c71b28d1b94a4004ce6571e6a93b21928f15f50998ef2c9`  
		Last Modified: Sat, 19 Dec 2026 03:18:11 GMT  
		Size: 30.4 KB (30438 bytes)  
		MIME: application/vnd.in-toto+json

### `redis:8-trixie` - linux; arm64 variant v8

```console
$ docker pull redis@sha256:8614ffea002b3bd507680f5cd100217290c295384802fc2784be4e8e7e0ee482
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **58.5 MB (58522279 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5e0d5dee145cca52ffc7e1ae71dd0ea1e1bba1c2d4fbcd8227cfc5a494dce3c4`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["redis-server"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:35:59 GMT
RUN set -eux; 	groupadd -r -g 999 redis; 	useradd -r -g redis -u 999 redis # buildkit
# Sat, 19 Dec 2026 02:36:02 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		tzdata 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:43:33 GMT
ENV REDIS_VERSION=8.12.2
# Sat, 19 Dec 2026 02:43:33 GMT
ARG REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.2/redis-full-8.12.2.tar.gz
# Sat, 19 Dec 2026 02:43:33 GMT
ARG REDIS_DOWNLOAD_SHA=29541480b7c953f555e18f0405fa3444a4df60e0140fcbfb7064d151b528d29a
# Sat, 19 Dec 2026 02:43:33 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.2/redis-full-8.12.2.tar.gz REDIS_DOWNLOAD_SHA=29541480b7c953f555e18f0405fa3444a4df60e0140fcbfb7064d151b528d29a
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		wget 		dpkg-dev 		gcc 		g++ 		libc6-dev 		libssl-dev 		libsystemd-dev 		libzstd-dev 		pkg-config 		make; 		arch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	case "$arch" in 		'amd64' | 'arm64') BUILD_WITH_MODULES=yes ;; 		*) echo >&2 "Modules are NOT supported! unsupported architecture: '$arch'"; BUILD_WITH_MODULES=no ;; 	esac; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		echo 'deb http://deb.debian.org/debian trixie-backports main' > /etc/apt/sources.list.d/backports.list; 		apt-get update; 		apt-get install -y --no-install-recommends 			git 			cmake 			python3 			python3-pip 			python3-venv 			python3-dev 			unzip 			rsync 			automake 			autoconf 			libtool 			g++; 		apt-get install -y --no-install-recommends clang-21 lld-21 llvm-21; 		export PATH="/usr/lib/llvm-21/bin:$PATH"; 	fi; 		rm -f /etc/apt/sources.list.d/backports.list; 	rm -rf /var/lib/apt/lists/*; 		wget -O redis.tar.gz "$REDIS_DOWNLOAD_URL"; 	echo "$REDIS_DOWNLOAD_SHA *redis.tar.gz" | sha256sum -c -; 	mkdir -p /usr/src/redis; 	tar -xzf redis.tar.gz -C /usr/src/redis --strip-components=1; 	rm redis.tar.gz; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *1 *,.*[)],$' /usr/src/redis/src/config.c; 	sed -ri 's!^( *createBoolConfig[(]"protected-mode",.*, *)1( *,.*[)],)$!\10\2!' /usr/src/redis/src/config.c; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *0 *,.*[)],$' /usr/src/redis/src/config.c; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	extraJemallocConfigureFlags="--build=$gnuArch"; 	case "${arch##*-}" in 		amd64 | i386 | x32) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=12" ;; 		*) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=16" ;; 	esac; 	extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-hugepage=21"; 	grep -F 'cd jemalloc && ./configure ' /usr/src/redis/deps/Makefile; 	sed -ri 's!cd jemalloc && ./configure !&'"$extraJemallocConfigureFlags"' !' /usr/src/redis/deps/Makefile; 	grep -F "cd jemalloc && ./configure $extraJemallocConfigureFlags " /usr/src/redis/deps/Makefile; 		export BUILD_TLS=yes; 	export BUILD_COMPRESSION=yes; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		export LTO=1; 		make -C /usr/src/redis/modules install-rust INSTALL_RUST_TOOLCHAIN=yes; 		make -C /usr/src/redis -j "$(nproc)" deploy; 		make -C /usr/src/redis/modules uninstall-rust INSTALL_RUST_TOOLCHAIN=yes; 	else 		make -C /usr/src/redis -j "$(nproc)" deploy redis; 	fi; 	rm -r /usr/src/redis; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/cache/debconf/*; 		redis-cli --version; 	redis-server --version # buildkit
# Sat, 19 Dec 2026 02:43:33 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.2/redis-full-8.12.2.tar.gz REDIS_DOWNLOAD_SHA=29541480b7c953f555e18f0405fa3444a4df60e0140fcbfb7064d151b528d29a
RUN mkdir /data && chown redis:redis /data # buildkit
# Sat, 19 Dec 2026 02:43:33 GMT
WORKDIR /data
# Sat, 19 Dec 2026 02:43:33 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:43:33 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:43:33 GMT
EXPOSE map[6379/tcp:{}]
# Sat, 19 Dec 2026 02:43:33 GMT
CMD ["redis-server"]
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4ecd97ccfd37b0f4141434e1c64e5711ca66ee5a734ba0ff83b9b6a2c38baff6`  
		Last Modified: Sat, 19 Dec 2026 02:43:42 GMT  
		Size: 1.1 KB (1102 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e5ce5536f4bdad5756f3d529a889a559faecb558e8a34a56858218dab7e4da61`  
		Last Modified: Sat, 19 Dec 2026 02:43:42 GMT  
		Size: 939.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e7cee9f76a9d73c2af26781c133eeb80f0cc3def4863c5f46ed4f003da196b35`  
		Last Modified: Sat, 19 Dec 2026 02:43:43 GMT  
		Size: 28.2 MB (28233634 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ddd2bc7dd638857de66fa692a83193125b030edb26fd646c9bded1e5c1c3138c`  
		Last Modified: Sat, 19 Dec 2026 02:43:42 GMT  
		Size: 97.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e5194496a71ae28dd5a0e1ab5d89a042571f1dfddf7dc95e2712f9ddd78ea434`  
		Last Modified: Sat, 19 Dec 2026 02:43:43 GMT  
		Size: 2.2 KB (2184 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `redis:8-trixie` - unknown; unknown

```console
$ docker pull redis@sha256:92aba46c72f4f3fc481f4ec69ed8d0d5be889c5559bca64f32706eb96f1dd1d1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2027956 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:57a002fd28a5e9d8bbf8f99214197d9f2a8d82e03d5bfef88df8f6a9b6f93acd`

```dockerfile
```

-	Layers:
	-	`sha256:24030eccf5dfe34c14194ff0b942a1c39256231a39c7d849bab253a8a2663206`  
		Last Modified: Sat, 19 Dec 2026 02:43:42 GMT  
		Size: 2.0 MB (1997472 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b596808fc39938219d32672b4247dcf862c7c5ef186e950ac3fbfd67aab5c861`  
		Last Modified: Sat, 19 Dec 2026 02:43:42 GMT  
		Size: 30.5 KB (30484 bytes)  
		MIME: application/vnd.in-toto+json

### `redis:8-trixie` - linux; 386

```console
$ docker pull redis@sha256:a04ba75d6bfa203c86bfe01f949f8178e9be9bdc41af40ffdd69ba5791c8d456
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **47.4 MB (47411804 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b183f95ba6c6a94161124f5c4d8e303d169fba46818c0d61f6a3da27589388c3`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["redis-server"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:41:07 GMT
RUN set -eux; 	groupadd -r -g 999 redis; 	useradd -r -g redis -u 999 redis # buildkit
# Sat, 19 Dec 2026 02:41:10 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		tzdata 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:42:49 GMT
ENV REDIS_VERSION=8.12.2
# Sat, 19 Dec 2026 02:42:49 GMT
ARG REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.2/redis-full-8.12.2.tar.gz
# Sat, 19 Dec 2026 02:42:49 GMT
ARG REDIS_DOWNLOAD_SHA=29541480b7c953f555e18f0405fa3444a4df60e0140fcbfb7064d151b528d29a
# Sat, 19 Dec 2026 02:42:49 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.2/redis-full-8.12.2.tar.gz REDIS_DOWNLOAD_SHA=29541480b7c953f555e18f0405fa3444a4df60e0140fcbfb7064d151b528d29a
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		wget 		dpkg-dev 		gcc 		g++ 		libc6-dev 		libssl-dev 		libsystemd-dev 		libzstd-dev 		pkg-config 		make; 		arch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	case "$arch" in 		'amd64' | 'arm64') BUILD_WITH_MODULES=yes ;; 		*) echo >&2 "Modules are NOT supported! unsupported architecture: '$arch'"; BUILD_WITH_MODULES=no ;; 	esac; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		echo 'deb http://deb.debian.org/debian trixie-backports main' > /etc/apt/sources.list.d/backports.list; 		apt-get update; 		apt-get install -y --no-install-recommends 			git 			cmake 			python3 			python3-pip 			python3-venv 			python3-dev 			unzip 			rsync 			automake 			autoconf 			libtool 			g++; 		apt-get install -y --no-install-recommends clang-21 lld-21 llvm-21; 		export PATH="/usr/lib/llvm-21/bin:$PATH"; 	fi; 		rm -f /etc/apt/sources.list.d/backports.list; 	rm -rf /var/lib/apt/lists/*; 		wget -O redis.tar.gz "$REDIS_DOWNLOAD_URL"; 	echo "$REDIS_DOWNLOAD_SHA *redis.tar.gz" | sha256sum -c -; 	mkdir -p /usr/src/redis; 	tar -xzf redis.tar.gz -C /usr/src/redis --strip-components=1; 	rm redis.tar.gz; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *1 *,.*[)],$' /usr/src/redis/src/config.c; 	sed -ri 's!^( *createBoolConfig[(]"protected-mode",.*, *)1( *,.*[)],)$!\10\2!' /usr/src/redis/src/config.c; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *0 *,.*[)],$' /usr/src/redis/src/config.c; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	extraJemallocConfigureFlags="--build=$gnuArch"; 	case "${arch##*-}" in 		amd64 | i386 | x32) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=12" ;; 		*) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=16" ;; 	esac; 	extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-hugepage=21"; 	grep -F 'cd jemalloc && ./configure ' /usr/src/redis/deps/Makefile; 	sed -ri 's!cd jemalloc && ./configure !&'"$extraJemallocConfigureFlags"' !' /usr/src/redis/deps/Makefile; 	grep -F "cd jemalloc && ./configure $extraJemallocConfigureFlags " /usr/src/redis/deps/Makefile; 		export BUILD_TLS=yes; 	export BUILD_COMPRESSION=yes; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		export LTO=1; 		make -C /usr/src/redis/modules install-rust INSTALL_RUST_TOOLCHAIN=yes; 		make -C /usr/src/redis -j "$(nproc)" deploy; 		make -C /usr/src/redis/modules uninstall-rust INSTALL_RUST_TOOLCHAIN=yes; 	else 		make -C /usr/src/redis -j "$(nproc)" deploy redis; 	fi; 	rm -r /usr/src/redis; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/cache/debconf/*; 		redis-cli --version; 	redis-server --version # buildkit
# Sat, 19 Dec 2026 02:42:49 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.2/redis-full-8.12.2.tar.gz REDIS_DOWNLOAD_SHA=29541480b7c953f555e18f0405fa3444a4df60e0140fcbfb7064d151b528d29a
RUN mkdir /data && chown redis:redis /data # buildkit
# Sat, 19 Dec 2026 02:42:50 GMT
WORKDIR /data
# Sat, 19 Dec 2026 02:42:50 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 02:42:50 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 02:42:50 GMT
EXPOSE map[6379/tcp:{}]
# Sat, 19 Dec 2026 02:42:50 GMT
CMD ["redis-server"]
```

-	Layers:
	-	`sha256:fa3b425bceec8c30f26c22d8a5db7c56ee56338a3482a586601cac5c53df26c6`  
		Last Modified: Sat, 19 Dec 2026 01:16:48 GMT  
		Size: 31.4 MB (31445065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9020008bffc9475ed5782dac59fb7fe16ea85fbbd63032439d68997cffd3c50a`  
		Last Modified: Sat, 19 Dec 2026 02:42:53 GMT  
		Size: 1.1 KB (1103 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:72a7acce46a8b994df789bc4a95df6dabc34dbe0890da3a13cb9d8329bca34ef`  
		Last Modified: Sat, 19 Dec 2026 02:42:53 GMT  
		Size: 941.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:397878441c852ef827529d28fd1a9fe8362d3d43f38a2b43e4a1b2c2697025b4`  
		Last Modified: Sat, 19 Dec 2026 02:42:58 GMT  
		Size: 16.0 MB (15962384 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a2eb5827fc9e7590df2c8b78f32c998fbb2dfd5089257e953b5aac31d1658fc3`  
		Last Modified: Sat, 19 Dec 2026 02:42:57 GMT  
		Size: 96.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:36e4aa865e7221bc3e3cba99bd0c194738477303fcaff0cbdb64f990c555fd09`  
		Last Modified: Sat, 19 Dec 2026 02:42:57 GMT  
		Size: 2.2 KB (2183 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `redis:8-trixie` - unknown; unknown

```console
$ docker pull redis@sha256:e93ed6a1044f897b4062c70261156e282b710beb797715005002f87ed6175f0f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2024474 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b9cc49d83a606efd6c1abba638449e46a8e53ebfef2563672206db079ba3525d`

```dockerfile
```

-	Layers:
	-	`sha256:2fd2b3a9d8081ab55f4749383c186815804a3a484ce312924086efea94885c7a`  
		Last Modified: Sat, 19 Dec 2026 02:42:57 GMT  
		Size: 2.0 MB (1994245 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:950865194cb611f4f48ab41b3772e52acbac786d82914453c6ef50353ceac150`  
		Last Modified: Sat, 19 Dec 2026 02:42:57 GMT  
		Size: 30.2 KB (30229 bytes)  
		MIME: application/vnd.in-toto+json

### `redis:8-trixie` - linux; ppc64le

```console
$ docker pull redis@sha256:e27dd04f08a35b203ebb52eb541a5e3ddbcd17f54f66b8a8647d2cb565c144b4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **51.2 MB (51203930 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d1bd846da59f56f9dd7c5a8999beacba67dea3a37ccf9516570920a8d9d15233`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["redis-server"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 04:35:06 GMT
RUN set -eux; 	groupadd -r -g 999 redis; 	useradd -r -g redis -u 999 redis # buildkit
# Sat, 19 Dec 2026 04:35:12 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		tzdata 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 04:37:25 GMT
ENV REDIS_VERSION=8.12.2
# Sat, 19 Dec 2026 04:37:25 GMT
ARG REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.2/redis-full-8.12.2.tar.gz
# Sat, 19 Dec 2026 04:37:25 GMT
ARG REDIS_DOWNLOAD_SHA=29541480b7c953f555e18f0405fa3444a4df60e0140fcbfb7064d151b528d29a
# Sat, 19 Dec 2026 04:37:25 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.2/redis-full-8.12.2.tar.gz REDIS_DOWNLOAD_SHA=29541480b7c953f555e18f0405fa3444a4df60e0140fcbfb7064d151b528d29a
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		wget 		dpkg-dev 		gcc 		g++ 		libc6-dev 		libssl-dev 		libsystemd-dev 		libzstd-dev 		pkg-config 		make; 		arch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	case "$arch" in 		'amd64' | 'arm64') BUILD_WITH_MODULES=yes ;; 		*) echo >&2 "Modules are NOT supported! unsupported architecture: '$arch'"; BUILD_WITH_MODULES=no ;; 	esac; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		echo 'deb http://deb.debian.org/debian trixie-backports main' > /etc/apt/sources.list.d/backports.list; 		apt-get update; 		apt-get install -y --no-install-recommends 			git 			cmake 			python3 			python3-pip 			python3-venv 			python3-dev 			unzip 			rsync 			automake 			autoconf 			libtool 			g++; 		apt-get install -y --no-install-recommends clang-21 lld-21 llvm-21; 		export PATH="/usr/lib/llvm-21/bin:$PATH"; 	fi; 		rm -f /etc/apt/sources.list.d/backports.list; 	rm -rf /var/lib/apt/lists/*; 		wget -O redis.tar.gz "$REDIS_DOWNLOAD_URL"; 	echo "$REDIS_DOWNLOAD_SHA *redis.tar.gz" | sha256sum -c -; 	mkdir -p /usr/src/redis; 	tar -xzf redis.tar.gz -C /usr/src/redis --strip-components=1; 	rm redis.tar.gz; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *1 *,.*[)],$' /usr/src/redis/src/config.c; 	sed -ri 's!^( *createBoolConfig[(]"protected-mode",.*, *)1( *,.*[)],)$!\10\2!' /usr/src/redis/src/config.c; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *0 *,.*[)],$' /usr/src/redis/src/config.c; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	extraJemallocConfigureFlags="--build=$gnuArch"; 	case "${arch##*-}" in 		amd64 | i386 | x32) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=12" ;; 		*) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=16" ;; 	esac; 	extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-hugepage=21"; 	grep -F 'cd jemalloc && ./configure ' /usr/src/redis/deps/Makefile; 	sed -ri 's!cd jemalloc && ./configure !&'"$extraJemallocConfigureFlags"' !' /usr/src/redis/deps/Makefile; 	grep -F "cd jemalloc && ./configure $extraJemallocConfigureFlags " /usr/src/redis/deps/Makefile; 		export BUILD_TLS=yes; 	export BUILD_COMPRESSION=yes; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		export LTO=1; 		make -C /usr/src/redis/modules install-rust INSTALL_RUST_TOOLCHAIN=yes; 		make -C /usr/src/redis -j "$(nproc)" deploy; 		make -C /usr/src/redis/modules uninstall-rust INSTALL_RUST_TOOLCHAIN=yes; 	else 		make -C /usr/src/redis -j "$(nproc)" deploy redis; 	fi; 	rm -r /usr/src/redis; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/cache/debconf/*; 		redis-cli --version; 	redis-server --version # buildkit
# Sat, 19 Dec 2026 04:37:26 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.2/redis-full-8.12.2.tar.gz REDIS_DOWNLOAD_SHA=29541480b7c953f555e18f0405fa3444a4df60e0140fcbfb7064d151b528d29a
RUN mkdir /data && chown redis:redis /data # buildkit
# Sat, 19 Dec 2026 04:37:26 GMT
WORKDIR /data
# Sat, 19 Dec 2026 04:37:26 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 04:37:26 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 04:37:26 GMT
EXPOSE map[6379/tcp:{}]
# Sat, 19 Dec 2026 04:37:26 GMT
CMD ["redis-server"]
```

-	Layers:
	-	`sha256:a00ffc9f1441bd3e97b65fb4fe3c14a6963af981adf5b5b920791a131eb2384a`  
		Last Modified: Sat, 19 Dec 2026 01:18:24 GMT  
		Size: 33.7 MB (33738339 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5a6d800f711d3670329ba37e61dfefd2f8b33bf6099ab8b6c8d54cb7ed10311f`  
		Last Modified: Sat, 19 Dec 2026 04:37:41 GMT  
		Size: 1.1 KB (1103 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5ccc08df585cb423046e4a887ca5506478fcfaaa1f7bf09b4b055100b51c7f54`  
		Last Modified: Sat, 19 Dec 2026 04:37:42 GMT  
		Size: 943.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7df75a5be99147957ac8d20ffec60d72051c011b97a14eabe057f16fdb00f6d8`  
		Last Modified: Sat, 19 Dec 2026 04:37:42 GMT  
		Size: 17.5 MB (17461235 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1c8cd77d928a2022e06360da7dc1de3204ccb538efc12735bba935bd2fbab41b`  
		Last Modified: Sat, 19 Dec 2026 04:37:42 GMT  
		Size: 95.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d126b5c17e16ca8bbe7c1f01e5282950eec2705de1e3506b6137d324adb960c7`  
		Last Modified: Sat, 19 Dec 2026 04:37:43 GMT  
		Size: 2.2 KB (2183 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `redis:8-trixie` - unknown; unknown

```console
$ docker pull redis@sha256:ad95b3efc8a51cc1f7f31a1e89fc1d1314968280dd62185952cc487c3c74b664
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2031197 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6e4c292a42482c94d5c6c4862f06011963e071ae4a3f6ab9fe7c113658d27032`

```dockerfile
```

-	Layers:
	-	`sha256:2f4ede25762a1508a2bc240b1c0f1c91b4f57102ab08290530f0b03410c4bc69`  
		Last Modified: Sat, 19 Dec 2026 04:37:42 GMT  
		Size: 2.0 MB (2000837 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9366812aea5866aeef7d8574145a7dc8fb5134348de0348017906b9254c3bce8`  
		Last Modified: Sat, 19 Dec 2026 04:37:41 GMT  
		Size: 30.4 KB (30360 bytes)  
		MIME: application/vnd.in-toto+json

### `redis:8-trixie` - linux; riscv64

```console
$ docker pull redis@sha256:430094739dcf206b87ce63479acede4ba5adb78a7617e330ba12f34b2d279114
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **44.2 MB (44194454 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e64e9897ed026a5594e1acef11f6f3746333e454169f63718bc8da0e3b19c8fb`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["redis-server"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'trixie' '@1797552000'
# Tue, 22 Dec 2026 21:36:58 GMT
RUN set -eux; 	groupadd -r -g 999 redis; 	useradd -r -g redis -u 999 redis # buildkit
# Tue, 22 Dec 2026 21:37:30 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		tzdata 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 22 Dec 2026 22:06:09 GMT
ENV REDIS_VERSION=8.12.2
# Tue, 22 Dec 2026 22:06:09 GMT
ARG REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.2/redis-full-8.12.2.tar.gz
# Tue, 22 Dec 2026 22:06:09 GMT
ARG REDIS_DOWNLOAD_SHA=29541480b7c953f555e18f0405fa3444a4df60e0140fcbfb7064d151b528d29a
# Tue, 22 Dec 2026 22:06:09 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.2/redis-full-8.12.2.tar.gz REDIS_DOWNLOAD_SHA=29541480b7c953f555e18f0405fa3444a4df60e0140fcbfb7064d151b528d29a
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		wget 		dpkg-dev 		gcc 		g++ 		libc6-dev 		libssl-dev 		libsystemd-dev 		libzstd-dev 		pkg-config 		make; 		arch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	case "$arch" in 		'amd64' | 'arm64') BUILD_WITH_MODULES=yes ;; 		*) echo >&2 "Modules are NOT supported! unsupported architecture: '$arch'"; BUILD_WITH_MODULES=no ;; 	esac; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		echo 'deb http://deb.debian.org/debian trixie-backports main' > /etc/apt/sources.list.d/backports.list; 		apt-get update; 		apt-get install -y --no-install-recommends 			git 			cmake 			python3 			python3-pip 			python3-venv 			python3-dev 			unzip 			rsync 			automake 			autoconf 			libtool 			g++; 		apt-get install -y --no-install-recommends clang-21 lld-21 llvm-21; 		export PATH="/usr/lib/llvm-21/bin:$PATH"; 	fi; 		rm -f /etc/apt/sources.list.d/backports.list; 	rm -rf /var/lib/apt/lists/*; 		wget -O redis.tar.gz "$REDIS_DOWNLOAD_URL"; 	echo "$REDIS_DOWNLOAD_SHA *redis.tar.gz" | sha256sum -c -; 	mkdir -p /usr/src/redis; 	tar -xzf redis.tar.gz -C /usr/src/redis --strip-components=1; 	rm redis.tar.gz; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *1 *,.*[)],$' /usr/src/redis/src/config.c; 	sed -ri 's!^( *createBoolConfig[(]"protected-mode",.*, *)1( *,.*[)],)$!\10\2!' /usr/src/redis/src/config.c; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *0 *,.*[)],$' /usr/src/redis/src/config.c; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	extraJemallocConfigureFlags="--build=$gnuArch"; 	case "${arch##*-}" in 		amd64 | i386 | x32) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=12" ;; 		*) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=16" ;; 	esac; 	extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-hugepage=21"; 	grep -F 'cd jemalloc && ./configure ' /usr/src/redis/deps/Makefile; 	sed -ri 's!cd jemalloc && ./configure !&'"$extraJemallocConfigureFlags"' !' /usr/src/redis/deps/Makefile; 	grep -F "cd jemalloc && ./configure $extraJemallocConfigureFlags " /usr/src/redis/deps/Makefile; 		export BUILD_TLS=yes; 	export BUILD_COMPRESSION=yes; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		export LTO=1; 		make -C /usr/src/redis/modules install-rust INSTALL_RUST_TOOLCHAIN=yes; 		make -C /usr/src/redis -j "$(nproc)" deploy; 		make -C /usr/src/redis/modules uninstall-rust INSTALL_RUST_TOOLCHAIN=yes; 	else 		make -C /usr/src/redis -j "$(nproc)" deploy redis; 	fi; 	rm -r /usr/src/redis; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/cache/debconf/*; 		redis-cli --version; 	redis-server --version # buildkit
# Tue, 22 Dec 2026 22:06:10 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.2/redis-full-8.12.2.tar.gz REDIS_DOWNLOAD_SHA=29541480b7c953f555e18f0405fa3444a4df60e0140fcbfb7064d151b528d29a
RUN mkdir /data && chown redis:redis /data # buildkit
# Tue, 22 Dec 2026 22:06:10 GMT
WORKDIR /data
# Tue, 22 Dec 2026 22:06:10 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 22 Dec 2026 22:06:10 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 22 Dec 2026 22:06:10 GMT
EXPOSE map[6379/tcp:{}]
# Tue, 22 Dec 2026 22:06:10 GMT
CMD ["redis-server"]
```

-	Layers:
	-	`sha256:362dad510b7f6181c39890e4ed5b0d8bd028eb7bcd74c82a1c9cbf8aa5d964e7`  
		Last Modified: Sun, 20 Dec 2026 19:07:14 GMT  
		Size: 28.4 MB (28421088 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:090179df18e0f14918b4b29c0b0e0e33deec720e979f399200489b5e4a91c28f`  
		Last Modified: Tue, 22 Dec 2026 22:07:59 GMT  
		Size: 1.1 KB (1102 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:371100f52ecb01b68c62113a4d1b9e4ce4969c7734e27377ab820fb2356ba1af`  
		Last Modified: Tue, 22 Dec 2026 22:07:59 GMT  
		Size: 932.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:020416dd271e59bb319dbd135fffcdb94e4f685d91171a6fbb26447b909fa804`  
		Last Modified: Tue, 22 Dec 2026 22:08:01 GMT  
		Size: 15.8 MB (15769016 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3785187338bc597fabc32e9292143003da3629ec1f4c4c8a15167f024f6aa12c`  
		Last Modified: Tue, 22 Dec 2026 22:07:59 GMT  
		Size: 96.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:df2a840e35d4de13ed67f8fe7e0548bce8f54cbc8070e3b46496481a71360eba`  
		Last Modified: Tue, 22 Dec 2026 22:08:00 GMT  
		Size: 2.2 KB (2188 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `redis:8-trixie` - unknown; unknown

```console
$ docker pull redis@sha256:865e436695375a387ef8580362d5f7afe7497d7a6b0963e84fc1987bf66b37e3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2021858 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:97f9fd4bb3aea210037590d4f0c972264aa7a3a03f8979c6078835b2db734f84`

```dockerfile
```

-	Layers:
	-	`sha256:cf75086a940d041169a78c62cd5489ed59a50bd72c0b5b8b50cf59b73800d082`  
		Last Modified: Tue, 22 Dec 2026 22:07:59 GMT  
		Size: 2.0 MB (1991497 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6cce0b8851fb8eaf5ad4ff3c6ea031c4c129d998f9244101a7df2faf0860ea6c`  
		Last Modified: Tue, 22 Dec 2026 22:07:59 GMT  
		Size: 30.4 KB (30361 bytes)  
		MIME: application/vnd.in-toto+json

### `redis:8-trixie` - linux; s390x

```console
$ docker pull redis@sha256:dd951f6d0779b9498f3826eddf6fe1dbb3a29e30ed8ce773214b59bdc1342ba7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **47.1 MB (47116023 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f8095a8b02702a5eeb61c6661ad63131a367c132ec7e7c5a6ed7a2ef3ce39934`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["redis-server"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:15:50 GMT
RUN set -eux; 	groupadd -r -g 999 redis; 	useradd -r -g redis -u 999 redis # buildkit
# Sat, 19 Dec 2026 03:15:52 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		tzdata 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:18:47 GMT
ENV REDIS_VERSION=8.12.2
# Sat, 19 Dec 2026 03:18:47 GMT
ARG REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.2/redis-full-8.12.2.tar.gz
# Sat, 19 Dec 2026 03:18:47 GMT
ARG REDIS_DOWNLOAD_SHA=29541480b7c953f555e18f0405fa3444a4df60e0140fcbfb7064d151b528d29a
# Sat, 19 Dec 2026 03:18:47 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.2/redis-full-8.12.2.tar.gz REDIS_DOWNLOAD_SHA=29541480b7c953f555e18f0405fa3444a4df60e0140fcbfb7064d151b528d29a
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		wget 		dpkg-dev 		gcc 		g++ 		libc6-dev 		libssl-dev 		libsystemd-dev 		libzstd-dev 		pkg-config 		make; 		arch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	case "$arch" in 		'amd64' | 'arm64') BUILD_WITH_MODULES=yes ;; 		*) echo >&2 "Modules are NOT supported! unsupported architecture: '$arch'"; BUILD_WITH_MODULES=no ;; 	esac; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		echo 'deb http://deb.debian.org/debian trixie-backports main' > /etc/apt/sources.list.d/backports.list; 		apt-get update; 		apt-get install -y --no-install-recommends 			git 			cmake 			python3 			python3-pip 			python3-venv 			python3-dev 			unzip 			rsync 			automake 			autoconf 			libtool 			g++; 		apt-get install -y --no-install-recommends clang-21 lld-21 llvm-21; 		export PATH="/usr/lib/llvm-21/bin:$PATH"; 	fi; 		rm -f /etc/apt/sources.list.d/backports.list; 	rm -rf /var/lib/apt/lists/*; 		wget -O redis.tar.gz "$REDIS_DOWNLOAD_URL"; 	echo "$REDIS_DOWNLOAD_SHA *redis.tar.gz" | sha256sum -c -; 	mkdir -p /usr/src/redis; 	tar -xzf redis.tar.gz -C /usr/src/redis --strip-components=1; 	rm redis.tar.gz; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *1 *,.*[)],$' /usr/src/redis/src/config.c; 	sed -ri 's!^( *createBoolConfig[(]"protected-mode",.*, *)1( *,.*[)],)$!\10\2!' /usr/src/redis/src/config.c; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *0 *,.*[)],$' /usr/src/redis/src/config.c; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	extraJemallocConfigureFlags="--build=$gnuArch"; 	case "${arch##*-}" in 		amd64 | i386 | x32) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=12" ;; 		*) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=16" ;; 	esac; 	extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-hugepage=21"; 	grep -F 'cd jemalloc && ./configure ' /usr/src/redis/deps/Makefile; 	sed -ri 's!cd jemalloc && ./configure !&'"$extraJemallocConfigureFlags"' !' /usr/src/redis/deps/Makefile; 	grep -F "cd jemalloc && ./configure $extraJemallocConfigureFlags " /usr/src/redis/deps/Makefile; 		export BUILD_TLS=yes; 	export BUILD_COMPRESSION=yes; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		export LTO=1; 		make -C /usr/src/redis/modules install-rust INSTALL_RUST_TOOLCHAIN=yes; 		make -C /usr/src/redis -j "$(nproc)" deploy; 		make -C /usr/src/redis/modules uninstall-rust INSTALL_RUST_TOOLCHAIN=yes; 	else 		make -C /usr/src/redis -j "$(nproc)" deploy redis; 	fi; 	rm -r /usr/src/redis; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/cache/debconf/*; 		redis-cli --version; 	redis-server --version # buildkit
# Sat, 19 Dec 2026 03:18:48 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.2/redis-full-8.12.2.tar.gz REDIS_DOWNLOAD_SHA=29541480b7c953f555e18f0405fa3444a4df60e0140fcbfb7064d151b528d29a
RUN mkdir /data && chown redis:redis /data # buildkit
# Sat, 19 Dec 2026 03:18:48 GMT
WORKDIR /data
# Sat, 19 Dec 2026 03:18:48 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 19 Dec 2026 03:18:48 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 19 Dec 2026 03:18:48 GMT
EXPOSE map[6379/tcp:{}]
# Sat, 19 Dec 2026 03:18:48 GMT
CMD ["redis-server"]
```

-	Layers:
	-	`sha256:f125d8b13baf3a55a16153639c3289f9c3c054b56d62c9ffad887c39f55b6ce5`  
		Last Modified: Sat, 19 Dec 2026 01:16:26 GMT  
		Size: 30.0 MB (29994235 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:053fc70362e0a0c85fa014d0c12fa8c0de16c627f61c101523069deec836cb3c`  
		Last Modified: Sat, 19 Dec 2026 03:19:07 GMT  
		Size: 1.1 KB (1100 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:95877ed01d4ec6bf65ce4f62aa39037737d3fe42641e497e7913e82fc344d2ea`  
		Last Modified: Sat, 19 Dec 2026 03:19:07 GMT  
		Size: 940.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d2a786f58b577147cf3b4d4f44dc50734f5bc49527833533540aee867b2799d8`  
		Last Modified: Sat, 19 Dec 2026 03:19:09 GMT  
		Size: 17.1 MB (17117438 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:288b36beba0e0addaa8f16a1c8c7d7f1ec9e70fc998554c7d0842a43f966108e`  
		Last Modified: Sat, 19 Dec 2026 03:19:08 GMT  
		Size: 97.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3a20e377745b7cbb8cb06f04c8e8bb68097869c7e6780f1ac441709262d6ce2c`  
		Last Modified: Sat, 19 Dec 2026 03:19:09 GMT  
		Size: 2.2 KB (2181 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `redis:8-trixie` - unknown; unknown

```console
$ docker pull redis@sha256:4097486bbe5926d3543148cadd173e3428adc8990904f542215742db215a0209
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2028880 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6025595bf69bc0e3ec09d00594b2b8dfa50be555290a618cc50140e67cca6def`

```dockerfile
```

-	Layers:
	-	`sha256:fe67bd2ef616f94e37db371f810f1658a4c316e63e7dae1f19e1bb9efd6f7bcf`  
		Last Modified: Sat, 19 Dec 2026 03:19:08 GMT  
		Size: 2.0 MB (1998593 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:694c6582816d0e4244ebb70a109ff8a6cb5b9fc2b0fa78a14089d21d708f2211`  
		Last Modified: Sat, 19 Dec 2026 03:19:07 GMT  
		Size: 30.3 KB (30287 bytes)  
		MIME: application/vnd.in-toto+json
