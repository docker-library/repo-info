## `redis:8-trixie`

```console
$ docker pull redis@sha256:62c8d5d2537830999698e495f87c9c7222bcd12ff36badb7daeb7e4f0bfa09e8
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
$ docker pull redis@sha256:456a633569d8566b47368faac9d27091eb74e51962d805b78cf1858df0df303d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **52.7 MB (52658113 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:04205b0191126a3ade4e88d2fa7ea16668e93215fbea709686b4d700d22e3224`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["redis-server"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armel' out/ 'trixie' '@1795392000'
# Tue, 08 Dec 2026 18:03:25 GMT
RUN set -eux; 	groupadd -r -g 999 redis; 	useradd -r -g redis -u 999 redis # buildkit
# Tue, 08 Dec 2026 18:03:29 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		tzdata 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 08 Dec 2026 18:05:11 GMT
ENV REDIS_VERSION=8.12.2
# Tue, 08 Dec 2026 18:05:11 GMT
ARG REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.2/redis-full-8.12.2.tar.gz
# Tue, 08 Dec 2026 18:05:11 GMT
ARG REDIS_DOWNLOAD_SHA=29541480b7c953f555e18f0405fa3444a4df60e0140fcbfb7064d151b528d29a
# Tue, 08 Dec 2026 18:05:11 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.2/redis-full-8.12.2.tar.gz REDIS_DOWNLOAD_SHA=29541480b7c953f555e18f0405fa3444a4df60e0140fcbfb7064d151b528d29a
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		wget 		dpkg-dev 		gcc 		g++ 		libc6-dev 		libssl-dev 		libsystemd-dev 		libzstd-dev 		pkg-config 		make; 		arch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	case "$arch" in 		'amd64' | 'arm64') BUILD_WITH_MODULES=yes ;; 		*) echo >&2 "Modules are NOT supported! unsupported architecture: '$arch'"; BUILD_WITH_MODULES=no ;; 	esac; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		echo 'deb http://deb.debian.org/debian trixie-backports main' > /etc/apt/sources.list.d/backports.list; 		apt-get update; 		apt-get install -y --no-install-recommends 			git 			cmake 			python3 			python3-pip 			python3-venv 			python3-dev 			unzip 			rsync 			automake 			autoconf 			libtool 			g++; 		apt-get install -y --no-install-recommends clang-21 lld-21 llvm-21; 		export PATH="/usr/lib/llvm-21/bin:$PATH"; 	fi; 		rm -f /etc/apt/sources.list.d/backports.list; 	rm -rf /var/lib/apt/lists/*; 		wget -O redis.tar.gz "$REDIS_DOWNLOAD_URL"; 	echo "$REDIS_DOWNLOAD_SHA *redis.tar.gz" | sha256sum -c -; 	mkdir -p /usr/src/redis; 	tar -xzf redis.tar.gz -C /usr/src/redis --strip-components=1; 	rm redis.tar.gz; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *1 *,.*[)],$' /usr/src/redis/src/config.c; 	sed -ri 's!^( *createBoolConfig[(]"protected-mode",.*, *)1( *,.*[)],)$!\10\2!' /usr/src/redis/src/config.c; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *0 *,.*[)],$' /usr/src/redis/src/config.c; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	extraJemallocConfigureFlags="--build=$gnuArch"; 	case "${arch##*-}" in 		amd64 | i386 | x32) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=12" ;; 		*) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=16" ;; 	esac; 	extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-hugepage=21"; 	grep -F 'cd jemalloc && ./configure ' /usr/src/redis/deps/Makefile; 	sed -ri 's!cd jemalloc && ./configure !&'"$extraJemallocConfigureFlags"' !' /usr/src/redis/deps/Makefile; 	grep -F "cd jemalloc && ./configure $extraJemallocConfigureFlags " /usr/src/redis/deps/Makefile; 		export BUILD_TLS=yes; 	export BUILD_COMPRESSION=yes; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		export LTO=1; 		make -C /usr/src/redis/modules install-rust INSTALL_RUST_TOOLCHAIN=yes; 		make -C /usr/src/redis -j "$(nproc)" deploy; 		make -C /usr/src/redis/modules uninstall-rust INSTALL_RUST_TOOLCHAIN=yes; 	else 		make -C /usr/src/redis -j "$(nproc)" deploy redis; 	fi; 	rm -r /usr/src/redis; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/cache/debconf/*; 		redis-cli --version; 	redis-server --version # buildkit
# Tue, 08 Dec 2026 18:05:11 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.2/redis-full-8.12.2.tar.gz REDIS_DOWNLOAD_SHA=29541480b7c953f555e18f0405fa3444a4df60e0140fcbfb7064d151b528d29a
RUN mkdir /data && chown redis:redis /data # buildkit
# Tue, 08 Dec 2026 18:05:11 GMT
WORKDIR /data
# Tue, 08 Dec 2026 18:05:11 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 18:05:11 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 18:05:11 GMT
EXPOSE map[6379/tcp:{}]
# Tue, 08 Dec 2026 18:05:11 GMT
CMD ["redis-server"]
```

-	Layers:
	-	`sha256:f6fba286691ca1912507e9abe69b4f333f067bb9769520ed16554fd664c33962`  
		Last Modified: Tue, 24 Nov 2026 03:40:21 GMT  
		Size: 28.0 MB (28008785 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0d7d4552531b1040d841ad3408be62afeb108e7536ba219889da12ccf181251d`  
		Last Modified: Tue, 08 Dec 2026 18:05:18 GMT  
		Size: 1.1 KB (1098 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5af9af0010efa399d9207e51e96fc20aaf81f9269839cf0568a0e475d8672fe1`  
		Last Modified: Tue, 08 Dec 2026 18:05:20 GMT  
		Size: 832.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f2499b4e027e36654506e277e39a8e986fe8d15a22f8d07d7041cbc11bf8030a`  
		Last Modified: Tue, 08 Dec 2026 18:05:21 GMT  
		Size: 24.6 MB (24645087 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b2d8b1e3963c8a9cb599e8e4e5b5aab4e678f81c772fa5cf25039ea42342155c`  
		Last Modified: Tue, 08 Dec 2026 18:05:20 GMT  
		Size: 97.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:92be1a2ae9f65d52fa852f50cbd1e30f86a5d256ac3ba07feeaf91dc1fb4b283`  
		Last Modified: Tue, 08 Dec 2026 18:05:20 GMT  
		Size: 2.2 KB (2182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `redis:8-trixie` - unknown; unknown

```console
$ docker pull redis@sha256:923a55b1641849cb8b5670425c55e51a09af6ff5f1df05bc962430dd3f1a443b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2019334 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:005e8acddc740ed08a291014fd8aa4c6dd68c68f171b522ca7b97e65dc6186da`

```dockerfile
```

-	Layers:
	-	`sha256:c76465747a34205c0175817f091245c74ab18158c763cd15be9851cfbc97ca31`  
		Last Modified: Tue, 08 Dec 2026 18:05:20 GMT  
		Size: 2.0 MB (1988896 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:efc5ca7a65e0774b257058b237e0978f3a3c99f4d089919268d9d8eaa4e4e574`  
		Last Modified: Tue, 08 Dec 2026 18:05:20 GMT  
		Size: 30.4 KB (30438 bytes)  
		MIME: application/vnd.in-toto+json

### `redis:8-trixie` - linux; arm variant v7

```console
$ docker pull redis@sha256:905c2bf4730e15a3a59d14b430991bf9a6594ffe4298f58a2a463fefdca959ef
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **50.1 MB (50058307 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:174cbfcda9ca6de0b940a4f33d5b93e5688fb84a5481125c422d3ee851b0c16b`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["redis-server"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1795392000'
# Tue, 08 Dec 2026 18:03:28 GMT
RUN set -eux; 	groupadd -r -g 999 redis; 	useradd -r -g redis -u 999 redis # buildkit
# Tue, 08 Dec 2026 18:03:31 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		tzdata 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 08 Dec 2026 18:05:07 GMT
ENV REDIS_VERSION=8.12.2
# Tue, 08 Dec 2026 18:05:07 GMT
ARG REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.2/redis-full-8.12.2.tar.gz
# Tue, 08 Dec 2026 18:05:07 GMT
ARG REDIS_DOWNLOAD_SHA=29541480b7c953f555e18f0405fa3444a4df60e0140fcbfb7064d151b528d29a
# Tue, 08 Dec 2026 18:05:07 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.2/redis-full-8.12.2.tar.gz REDIS_DOWNLOAD_SHA=29541480b7c953f555e18f0405fa3444a4df60e0140fcbfb7064d151b528d29a
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		wget 		dpkg-dev 		gcc 		g++ 		libc6-dev 		libssl-dev 		libsystemd-dev 		libzstd-dev 		pkg-config 		make; 		arch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	case "$arch" in 		'amd64' | 'arm64') BUILD_WITH_MODULES=yes ;; 		*) echo >&2 "Modules are NOT supported! unsupported architecture: '$arch'"; BUILD_WITH_MODULES=no ;; 	esac; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		echo 'deb http://deb.debian.org/debian trixie-backports main' > /etc/apt/sources.list.d/backports.list; 		apt-get update; 		apt-get install -y --no-install-recommends 			git 			cmake 			python3 			python3-pip 			python3-venv 			python3-dev 			unzip 			rsync 			automake 			autoconf 			libtool 			g++; 		apt-get install -y --no-install-recommends clang-21 lld-21 llvm-21; 		export PATH="/usr/lib/llvm-21/bin:$PATH"; 	fi; 		rm -f /etc/apt/sources.list.d/backports.list; 	rm -rf /var/lib/apt/lists/*; 		wget -O redis.tar.gz "$REDIS_DOWNLOAD_URL"; 	echo "$REDIS_DOWNLOAD_SHA *redis.tar.gz" | sha256sum -c -; 	mkdir -p /usr/src/redis; 	tar -xzf redis.tar.gz -C /usr/src/redis --strip-components=1; 	rm redis.tar.gz; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *1 *,.*[)],$' /usr/src/redis/src/config.c; 	sed -ri 's!^( *createBoolConfig[(]"protected-mode",.*, *)1( *,.*[)],)$!\10\2!' /usr/src/redis/src/config.c; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *0 *,.*[)],$' /usr/src/redis/src/config.c; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	extraJemallocConfigureFlags="--build=$gnuArch"; 	case "${arch##*-}" in 		amd64 | i386 | x32) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=12" ;; 		*) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=16" ;; 	esac; 	extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-hugepage=21"; 	grep -F 'cd jemalloc && ./configure ' /usr/src/redis/deps/Makefile; 	sed -ri 's!cd jemalloc && ./configure !&'"$extraJemallocConfigureFlags"' !' /usr/src/redis/deps/Makefile; 	grep -F "cd jemalloc && ./configure $extraJemallocConfigureFlags " /usr/src/redis/deps/Makefile; 		export BUILD_TLS=yes; 	export BUILD_COMPRESSION=yes; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		export LTO=1; 		make -C /usr/src/redis/modules install-rust INSTALL_RUST_TOOLCHAIN=yes; 		make -C /usr/src/redis -j "$(nproc)" deploy; 		make -C /usr/src/redis/modules uninstall-rust INSTALL_RUST_TOOLCHAIN=yes; 	else 		make -C /usr/src/redis -j "$(nproc)" deploy redis; 	fi; 	rm -r /usr/src/redis; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/cache/debconf/*; 		redis-cli --version; 	redis-server --version # buildkit
# Tue, 08 Dec 2026 18:05:08 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.2/redis-full-8.12.2.tar.gz REDIS_DOWNLOAD_SHA=29541480b7c953f555e18f0405fa3444a4df60e0140fcbfb7064d151b528d29a
RUN mkdir /data && chown redis:redis /data # buildkit
# Tue, 08 Dec 2026 18:05:08 GMT
WORKDIR /data
# Tue, 08 Dec 2026 18:05:08 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 18:05:08 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 18:05:08 GMT
EXPOSE map[6379/tcp:{}]
# Tue, 08 Dec 2026 18:05:08 GMT
CMD ["redis-server"]
```

-	Layers:
	-	`sha256:c720f3b38fb800619bf9fa0d867869c69ddd3a3f80e5316158c99a0cbe84f60f`  
		Last Modified: Tue, 24 Nov 2026 03:40:47 GMT  
		Size: 26.3 MB (26262460 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:20df71125189bbd89f220b15b9a1b43879323eac850257785f608cc13c097d8d`  
		Last Modified: Tue, 08 Dec 2026 18:05:16 GMT  
		Size: 1.1 KB (1101 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bacba5f37fa10110210f2a6a3ca61b7c1925cc5fb4f95ffed71ef1f017fbd39a`  
		Last Modified: Tue, 08 Dec 2026 18:05:16 GMT  
		Size: 824.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:32452404c5b8d8034309b3e9b89832858abd4859f1b3af036088f197fa66f47f`  
		Last Modified: Tue, 08 Dec 2026 18:05:17 GMT  
		Size: 23.8 MB (23791609 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6a8b3374d51d8086bbf2d7df2db79f46c7089764b3ef57230f0050aad48ae5d9`  
		Last Modified: Tue, 08 Dec 2026 18:05:16 GMT  
		Size: 97.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6999633417dd98ad476555d114d0d342891c1272c47a49b2314a4814553fd877`  
		Last Modified: Tue, 08 Dec 2026 18:05:17 GMT  
		Size: 2.2 KB (2184 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `redis:8-trixie` - unknown; unknown

```console
$ docker pull redis@sha256:8b09661764ae2c97ba1380ead97d105947df795eada936a3a3d29e211c3844eb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2017771 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bde0ce0863db76d53dedd9fcc17a2a21cc68c8eac20c7ef79cf9ad6b4c56df55`

```dockerfile
```

-	Layers:
	-	`sha256:1e795874439c3f2a0ed255d3e4951515c15dccaf45ddbe784cd602b147bff9cd`  
		Last Modified: Tue, 08 Dec 2026 18:05:16 GMT  
		Size: 2.0 MB (1987333 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5bba82c9825030842266ad21f3052a3f91560331e9addd896a0041127843c51f`  
		Last Modified: Tue, 08 Dec 2026 18:05:16 GMT  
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
$ docker pull redis@sha256:abdb8a1008e0d93dd72ec7ac1e59c20b94791dc48d62e7f20c904d066d6c9581
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **56.1 MB (56108805 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:279f7d5be2fdf62e8c72762800f4805f34cca24fe0a78e75f9d1fd7e5d3a4f66`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["redis-server"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1795392000'
# Tue, 08 Dec 2026 18:03:37 GMT
RUN set -eux; 	groupadd -r -g 999 redis; 	useradd -r -g redis -u 999 redis # buildkit
# Tue, 08 Dec 2026 18:03:40 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		tzdata 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 08 Dec 2026 18:05:08 GMT
ENV REDIS_VERSION=8.12.2
# Tue, 08 Dec 2026 18:05:08 GMT
ARG REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.2/redis-full-8.12.2.tar.gz
# Tue, 08 Dec 2026 18:05:08 GMT
ARG REDIS_DOWNLOAD_SHA=29541480b7c953f555e18f0405fa3444a4df60e0140fcbfb7064d151b528d29a
# Tue, 08 Dec 2026 18:05:08 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.2/redis-full-8.12.2.tar.gz REDIS_DOWNLOAD_SHA=29541480b7c953f555e18f0405fa3444a4df60e0140fcbfb7064d151b528d29a
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		wget 		dpkg-dev 		gcc 		g++ 		libc6-dev 		libssl-dev 		libsystemd-dev 		libzstd-dev 		pkg-config 		make; 		arch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	case "$arch" in 		'amd64' | 'arm64') BUILD_WITH_MODULES=yes ;; 		*) echo >&2 "Modules are NOT supported! unsupported architecture: '$arch'"; BUILD_WITH_MODULES=no ;; 	esac; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		echo 'deb http://deb.debian.org/debian trixie-backports main' > /etc/apt/sources.list.d/backports.list; 		apt-get update; 		apt-get install -y --no-install-recommends 			git 			cmake 			python3 			python3-pip 			python3-venv 			python3-dev 			unzip 			rsync 			automake 			autoconf 			libtool 			g++; 		apt-get install -y --no-install-recommends clang-21 lld-21 llvm-21; 		export PATH="/usr/lib/llvm-21/bin:$PATH"; 	fi; 		rm -f /etc/apt/sources.list.d/backports.list; 	rm -rf /var/lib/apt/lists/*; 		wget -O redis.tar.gz "$REDIS_DOWNLOAD_URL"; 	echo "$REDIS_DOWNLOAD_SHA *redis.tar.gz" | sha256sum -c -; 	mkdir -p /usr/src/redis; 	tar -xzf redis.tar.gz -C /usr/src/redis --strip-components=1; 	rm redis.tar.gz; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *1 *,.*[)],$' /usr/src/redis/src/config.c; 	sed -ri 's!^( *createBoolConfig[(]"protected-mode",.*, *)1( *,.*[)],)$!\10\2!' /usr/src/redis/src/config.c; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *0 *,.*[)],$' /usr/src/redis/src/config.c; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	extraJemallocConfigureFlags="--build=$gnuArch"; 	case "${arch##*-}" in 		amd64 | i386 | x32) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=12" ;; 		*) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=16" ;; 	esac; 	extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-hugepage=21"; 	grep -F 'cd jemalloc && ./configure ' /usr/src/redis/deps/Makefile; 	sed -ri 's!cd jemalloc && ./configure !&'"$extraJemallocConfigureFlags"' !' /usr/src/redis/deps/Makefile; 	grep -F "cd jemalloc && ./configure $extraJemallocConfigureFlags " /usr/src/redis/deps/Makefile; 		export BUILD_TLS=yes; 	export BUILD_COMPRESSION=yes; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		export LTO=1; 		make -C /usr/src/redis/modules install-rust INSTALL_RUST_TOOLCHAIN=yes; 		make -C /usr/src/redis -j "$(nproc)" deploy; 		make -C /usr/src/redis/modules uninstall-rust INSTALL_RUST_TOOLCHAIN=yes; 	else 		make -C /usr/src/redis -j "$(nproc)" deploy redis; 	fi; 	rm -r /usr/src/redis; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/cache/debconf/*; 		redis-cli --version; 	redis-server --version # buildkit
# Tue, 08 Dec 2026 18:05:08 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.2/redis-full-8.12.2.tar.gz REDIS_DOWNLOAD_SHA=29541480b7c953f555e18f0405fa3444a4df60e0140fcbfb7064d151b528d29a
RUN mkdir /data && chown redis:redis /data # buildkit
# Tue, 08 Dec 2026 18:05:08 GMT
WORKDIR /data
# Tue, 08 Dec 2026 18:05:08 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 18:05:08 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 18:05:08 GMT
EXPOSE map[6379/tcp:{}]
# Tue, 08 Dec 2026 18:05:08 GMT
CMD ["redis-server"]
```

-	Layers:
	-	`sha256:7fb9e5f471a439ab129e9fe258623bccb6c4da1d0313890202b55fd6b5839533`  
		Last Modified: Tue, 24 Nov 2026 03:40:30 GMT  
		Size: 31.4 MB (31357919 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:273c83acfcc116ab3d4a4e22f276f04c905c1cf0199a8064ff6c78d0f240517f`  
		Last Modified: Tue, 08 Dec 2026 18:05:16 GMT  
		Size: 1.1 KB (1100 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2de83a414b74934c68f1bd0429747fc0100eba3d13376de67533eb53aaecefb6`  
		Last Modified: Tue, 08 Dec 2026 18:05:16 GMT  
		Size: 826.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f8b7529b977bda461a03e27cca76c5013eb190f3285baca2b090a4dc134c343a`  
		Last Modified: Tue, 08 Dec 2026 18:05:17 GMT  
		Size: 24.7 MB (24746647 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6a8b3374d51d8086bbf2d7df2db79f46c7089764b3ef57230f0050aad48ae5d9`  
		Last Modified: Tue, 08 Dec 2026 18:05:16 GMT  
		Size: 97.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1c2c1ec90f6f1e84d2c28d33efb5dc08aea30202df42b78f219abe5472e9bdd0`  
		Last Modified: Tue, 08 Dec 2026 18:05:17 GMT  
		Size: 2.2 KB (2184 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `redis:8-trixie` - unknown; unknown

```console
$ docker pull redis@sha256:dee2775a50d45f7a821b522d9550daef1e958b2cb666c8b061d82de238c9c9a0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2013309 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8a2ea6a819591823755da7c14c61df29287c83b9990ac38e42b081f6acbe7d3d`

```dockerfile
```

-	Layers:
	-	`sha256:436d0d3964fff6fa4c2fd5f07b2b9416a404a254cbf4bec31b1db848c3b35e64`  
		Last Modified: Tue, 08 Dec 2026 18:05:16 GMT  
		Size: 2.0 MB (1983080 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:77e14c4d37c5ac1dbb5e9118ef0aee72c7b41bc24c269990d4d7b5625485ca4a`  
		Last Modified: Tue, 08 Dec 2026 18:05:16 GMT  
		Size: 30.2 KB (30229 bytes)  
		MIME: application/vnd.in-toto+json

### `redis:8-trixie` - linux; ppc64le

```console
$ docker pull redis@sha256:a90aa3c63f1e0d8771cfd0e5299f1700040adf256c1e5852a9b1c9c95a468c1a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **61.5 MB (61469213 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ac95c49ec5599a65d61cc643a73a31e61e44288ca05918ec9584aea33aa8c6b1`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["redis-server"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1795392000'
# Fri, 04 Dec 2026 20:26:24 GMT
RUN set -eux; 	groupadd -r -g 999 redis; 	useradd -r -g redis -u 999 redis # buildkit
# Fri, 04 Dec 2026 20:26:32 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		tzdata 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 08 Dec 2026 18:09:34 GMT
ENV REDIS_VERSION=8.12.2
# Tue, 08 Dec 2026 18:09:34 GMT
ARG REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.2/redis-full-8.12.2.tar.gz
# Tue, 08 Dec 2026 18:09:34 GMT
ARG REDIS_DOWNLOAD_SHA=29541480b7c953f555e18f0405fa3444a4df60e0140fcbfb7064d151b528d29a
# Tue, 08 Dec 2026 18:09:34 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.2/redis-full-8.12.2.tar.gz REDIS_DOWNLOAD_SHA=29541480b7c953f555e18f0405fa3444a4df60e0140fcbfb7064d151b528d29a
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		wget 		dpkg-dev 		gcc 		g++ 		libc6-dev 		libssl-dev 		libsystemd-dev 		libzstd-dev 		pkg-config 		make; 		arch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	case "$arch" in 		'amd64' | 'arm64') BUILD_WITH_MODULES=yes ;; 		*) echo >&2 "Modules are NOT supported! unsupported architecture: '$arch'"; BUILD_WITH_MODULES=no ;; 	esac; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		echo 'deb http://deb.debian.org/debian trixie-backports main' > /etc/apt/sources.list.d/backports.list; 		apt-get update; 		apt-get install -y --no-install-recommends 			git 			cmake 			python3 			python3-pip 			python3-venv 			python3-dev 			unzip 			rsync 			automake 			autoconf 			libtool 			g++; 		apt-get install -y --no-install-recommends clang-21 lld-21 llvm-21; 		export PATH="/usr/lib/llvm-21/bin:$PATH"; 	fi; 		rm -f /etc/apt/sources.list.d/backports.list; 	rm -rf /var/lib/apt/lists/*; 		wget -O redis.tar.gz "$REDIS_DOWNLOAD_URL"; 	echo "$REDIS_DOWNLOAD_SHA *redis.tar.gz" | sha256sum -c -; 	mkdir -p /usr/src/redis; 	tar -xzf redis.tar.gz -C /usr/src/redis --strip-components=1; 	rm redis.tar.gz; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *1 *,.*[)],$' /usr/src/redis/src/config.c; 	sed -ri 's!^( *createBoolConfig[(]"protected-mode",.*, *)1( *,.*[)],)$!\10\2!' /usr/src/redis/src/config.c; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *0 *,.*[)],$' /usr/src/redis/src/config.c; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	extraJemallocConfigureFlags="--build=$gnuArch"; 	case "${arch##*-}" in 		amd64 | i386 | x32) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=12" ;; 		*) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=16" ;; 	esac; 	extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-hugepage=21"; 	grep -F 'cd jemalloc && ./configure ' /usr/src/redis/deps/Makefile; 	sed -ri 's!cd jemalloc && ./configure !&'"$extraJemallocConfigureFlags"' !' /usr/src/redis/deps/Makefile; 	grep -F "cd jemalloc && ./configure $extraJemallocConfigureFlags " /usr/src/redis/deps/Makefile; 		export BUILD_TLS=yes; 	export BUILD_COMPRESSION=yes; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		export LTO=1; 		make -C /usr/src/redis/modules install-rust INSTALL_RUST_TOOLCHAIN=yes; 		make -C /usr/src/redis -j "$(nproc)" deploy; 		make -C /usr/src/redis/modules uninstall-rust INSTALL_RUST_TOOLCHAIN=yes; 	else 		make -C /usr/src/redis -j "$(nproc)" deploy redis; 	fi; 	rm -r /usr/src/redis; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/cache/debconf/*; 		redis-cli --version; 	redis-server --version # buildkit
# Tue, 08 Dec 2026 18:09:34 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.2/redis-full-8.12.2.tar.gz REDIS_DOWNLOAD_SHA=29541480b7c953f555e18f0405fa3444a4df60e0140fcbfb7064d151b528d29a
RUN mkdir /data && chown redis:redis /data # buildkit
# Tue, 08 Dec 2026 18:09:34 GMT
WORKDIR /data
# Tue, 08 Dec 2026 18:09:34 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 18:09:34 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 18:09:34 GMT
EXPOSE map[6379/tcp:{}]
# Tue, 08 Dec 2026 18:09:34 GMT
CMD ["redis-server"]
```

-	Layers:
	-	`sha256:6d599ee149161123db04af161af351247dbcd557ec08f78d82de0c89b6844f6c`  
		Last Modified: Tue, 24 Nov 2026 03:42:42 GMT  
		Size: 33.7 MB (33652639 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:44b963101f9e1599a9a9f73e2fedbc29ef6bc863ebc68609f4ba88ed0cc042ae`  
		Last Modified: Fri, 04 Dec 2026 20:29:13 GMT  
		Size: 1.1 KB (1100 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0ccd25e0aea0339222f26499a555bbb9dc86d20dbe3b609c5375631b5c849b10`  
		Last Modified: Fri, 04 Dec 2026 20:29:13 GMT  
		Size: 827.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c75711ddd25f2aaf6ba6e7a0e676cc82cc4a810f16586fa4f7f908e3ba7f359c`  
		Last Modified: Tue, 08 Dec 2026 18:09:52 GMT  
		Size: 27.8 MB (27812335 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:64134f9c245289c4a4e9b0221725451e570efa9a014081a9dcfdfb630dfd0a65`  
		Last Modified: Tue, 08 Dec 2026 18:09:52 GMT  
		Size: 97.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:522b582510cafce5c052899bfe7e4b60215684cd00a1ef1ce6cc153c92cdb495`  
		Last Modified: Tue, 08 Dec 2026 18:09:52 GMT  
		Size: 2.2 KB (2183 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `redis:8-trixie` - unknown; unknown

```console
$ docker pull redis@sha256:9f14c0b736f59d2e60fa0c860415052be2c49a072031eb2ccdfda6133e08cf9f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2019799 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6064542fad229552ab323a947135abfd46d98022e5cde18e63f512ac74c4e3a6`

```dockerfile
```

-	Layers:
	-	`sha256:b6d1418cdb0e7592e6a5765a8fef37df0d331d96b8fd6127c8657efc9f14b21c`  
		Last Modified: Tue, 08 Dec 2026 18:09:52 GMT  
		Size: 2.0 MB (1989438 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:94b495e9fe019a54138a297434c35e22d56528ea4c910cc772a0445a76495736`  
		Last Modified: Tue, 08 Dec 2026 18:09:51 GMT  
		Size: 30.4 KB (30361 bytes)  
		MIME: application/vnd.in-toto+json

### `redis:8-trixie` - linux; riscv64

```console
$ docker pull redis@sha256:c30206558c215045871f28aca3d1b5ac23cf467b061a3e0151febe8ce8ef594e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **52.0 MB (52024095 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0c3569d3b99487fcf1497c98b5539a7e4ce5b4ec39fbe7476461dc1989db3543`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["redis-server"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'trixie' '@1795392000'
# Thu, 26 Nov 2026 21:47:59 GMT
RUN set -eux; 	groupadd -r -g 999 redis; 	useradd -r -g redis -u 999 redis # buildkit
# Thu, 26 Nov 2026 21:48:31 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		tzdata 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 10 Dec 2026 23:08:27 GMT
ENV REDIS_VERSION=8.12.2
# Thu, 10 Dec 2026 23:08:27 GMT
ARG REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.2/redis-full-8.12.2.tar.gz
# Thu, 10 Dec 2026 23:08:27 GMT
ARG REDIS_DOWNLOAD_SHA=29541480b7c953f555e18f0405fa3444a4df60e0140fcbfb7064d151b528d29a
# Thu, 10 Dec 2026 23:08:27 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.2/redis-full-8.12.2.tar.gz REDIS_DOWNLOAD_SHA=29541480b7c953f555e18f0405fa3444a4df60e0140fcbfb7064d151b528d29a
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		wget 		dpkg-dev 		gcc 		g++ 		libc6-dev 		libssl-dev 		libsystemd-dev 		libzstd-dev 		pkg-config 		make; 		arch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	case "$arch" in 		'amd64' | 'arm64') BUILD_WITH_MODULES=yes ;; 		*) echo >&2 "Modules are NOT supported! unsupported architecture: '$arch'"; BUILD_WITH_MODULES=no ;; 	esac; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		echo 'deb http://deb.debian.org/debian trixie-backports main' > /etc/apt/sources.list.d/backports.list; 		apt-get update; 		apt-get install -y --no-install-recommends 			git 			cmake 			python3 			python3-pip 			python3-venv 			python3-dev 			unzip 			rsync 			automake 			autoconf 			libtool 			g++; 		apt-get install -y --no-install-recommends clang-21 lld-21 llvm-21; 		export PATH="/usr/lib/llvm-21/bin:$PATH"; 	fi; 		rm -f /etc/apt/sources.list.d/backports.list; 	rm -rf /var/lib/apt/lists/*; 		wget -O redis.tar.gz "$REDIS_DOWNLOAD_URL"; 	echo "$REDIS_DOWNLOAD_SHA *redis.tar.gz" | sha256sum -c -; 	mkdir -p /usr/src/redis; 	tar -xzf redis.tar.gz -C /usr/src/redis --strip-components=1; 	rm redis.tar.gz; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *1 *,.*[)],$' /usr/src/redis/src/config.c; 	sed -ri 's!^( *createBoolConfig[(]"protected-mode",.*, *)1( *,.*[)],)$!\10\2!' /usr/src/redis/src/config.c; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *0 *,.*[)],$' /usr/src/redis/src/config.c; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	extraJemallocConfigureFlags="--build=$gnuArch"; 	case "${arch##*-}" in 		amd64 | i386 | x32) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=12" ;; 		*) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=16" ;; 	esac; 	extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-hugepage=21"; 	grep -F 'cd jemalloc && ./configure ' /usr/src/redis/deps/Makefile; 	sed -ri 's!cd jemalloc && ./configure !&'"$extraJemallocConfigureFlags"' !' /usr/src/redis/deps/Makefile; 	grep -F "cd jemalloc && ./configure $extraJemallocConfigureFlags " /usr/src/redis/deps/Makefile; 		export BUILD_TLS=yes; 	export BUILD_COMPRESSION=yes; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		export LTO=1; 		make -C /usr/src/redis/modules install-rust INSTALL_RUST_TOOLCHAIN=yes; 		make -C /usr/src/redis -j "$(nproc)" deploy; 		make -C /usr/src/redis/modules uninstall-rust INSTALL_RUST_TOOLCHAIN=yes; 	else 		make -C /usr/src/redis -j "$(nproc)" deploy redis; 	fi; 	rm -r /usr/src/redis; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/cache/debconf/*; 		redis-cli --version; 	redis-server --version # buildkit
# Thu, 10 Dec 2026 23:08:27 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.2/redis-full-8.12.2.tar.gz REDIS_DOWNLOAD_SHA=29541480b7c953f555e18f0405fa3444a4df60e0140fcbfb7064d151b528d29a
RUN mkdir /data && chown redis:redis /data # buildkit
# Thu, 10 Dec 2026 23:08:27 GMT
WORKDIR /data
# Thu, 10 Dec 2026 23:08:28 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 10 Dec 2026 23:08:28 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 10 Dec 2026 23:08:28 GMT
EXPOSE map[6379/tcp:{}]
# Thu, 10 Dec 2026 23:08:28 GMT
CMD ["redis-server"]
```

-	Layers:
	-	`sha256:b07b5cc48f273ac97ec9a206cde2c52bcddea72c7c92bb45fdccce25449d7ee7`  
		Last Modified: Tue, 24 Nov 2026 03:57:16 GMT  
		Size: 28.3 MB (28333648 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c962199ed6e1e13bc6f256376c81849c1c900cbe16ed0d25f138251aa5380904`  
		Last Modified: Thu, 26 Nov 2026 22:18:40 GMT  
		Size: 1.1 KB (1099 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b551dc3747183963f26a23ff11ba99f440595966b1013bee3b18b4f496288684`  
		Last Modified: Thu, 26 Nov 2026 22:18:41 GMT  
		Size: 820.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0ef26b8aa6855b4808e6532afcba02386192a002365561903ac97b7aea03914a`  
		Last Modified: Thu, 10 Dec 2026 23:10:27 GMT  
		Size: 23.7 MB (23686215 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2caf08c712854b23fae50362038b5caef50ed5aaac0b4f6022f3ff8f6b71097b`  
		Last Modified: Thu, 10 Dec 2026 23:10:23 GMT  
		Size: 97.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c0d1120d2da377dc0c1ce1593e8f7c66254037d687fe02c1bf906ac571049d84`  
		Last Modified: Thu, 10 Dec 2026 23:10:24 GMT  
		Size: 2.2 KB (2184 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `redis:8-trixie` - unknown; unknown

```console
$ docker pull redis@sha256:f9b30ab78310fc37b18e5edd82e0e6ba1dbe693ce077bca5f3739d9eea6589b6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2010202 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8d77e1b2bf9dc3ba77547583d36bfcb2befb3b32e72a70bb7994112773f71743`

```dockerfile
```

-	Layers:
	-	`sha256:b134fb772fbe6db2dda218e881f08826c114c9c9797dd9e4d28a43a713d9d75d`  
		Last Modified: Thu, 10 Dec 2026 23:10:24 GMT  
		Size: 2.0 MB (1979841 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f77050e02fdd0532ea3d2be8baeea318edb242fa14388367c83b14cb2a10433c`  
		Last Modified: Thu, 10 Dec 2026 23:10:23 GMT  
		Size: 30.4 KB (30361 bytes)  
		MIME: application/vnd.in-toto+json

### `redis:8-trixie` - linux; s390x

```console
$ docker pull redis@sha256:5e1ccc155891a78ce8063b672e5ad899e7dac860e1c0e8079fbbd72a66d221f2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **55.3 MB (55271829 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:aeec8553bcea2cc3f4664f479e1f68b68bbbe2341f87854f84d60864d56c0832`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["redis-server"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'trixie' '@1795392000'
# Fri, 04 Dec 2026 20:26:10 GMT
RUN set -eux; 	groupadd -r -g 999 redis; 	useradd -r -g redis -u 999 redis # buildkit
# Fri, 04 Dec 2026 20:26:13 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		tzdata 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 08 Dec 2026 18:12:24 GMT
ENV REDIS_VERSION=8.12.2
# Tue, 08 Dec 2026 18:12:24 GMT
ARG REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.2/redis-full-8.12.2.tar.gz
# Tue, 08 Dec 2026 18:12:24 GMT
ARG REDIS_DOWNLOAD_SHA=29541480b7c953f555e18f0405fa3444a4df60e0140fcbfb7064d151b528d29a
# Tue, 08 Dec 2026 18:12:24 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.2/redis-full-8.12.2.tar.gz REDIS_DOWNLOAD_SHA=29541480b7c953f555e18f0405fa3444a4df60e0140fcbfb7064d151b528d29a
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		wget 		dpkg-dev 		gcc 		g++ 		libc6-dev 		libssl-dev 		libsystemd-dev 		libzstd-dev 		pkg-config 		make; 		arch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	case "$arch" in 		'amd64' | 'arm64') BUILD_WITH_MODULES=yes ;; 		*) echo >&2 "Modules are NOT supported! unsupported architecture: '$arch'"; BUILD_WITH_MODULES=no ;; 	esac; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		echo 'deb http://deb.debian.org/debian trixie-backports main' > /etc/apt/sources.list.d/backports.list; 		apt-get update; 		apt-get install -y --no-install-recommends 			git 			cmake 			python3 			python3-pip 			python3-venv 			python3-dev 			unzip 			rsync 			automake 			autoconf 			libtool 			g++; 		apt-get install -y --no-install-recommends clang-21 lld-21 llvm-21; 		export PATH="/usr/lib/llvm-21/bin:$PATH"; 	fi; 		rm -f /etc/apt/sources.list.d/backports.list; 	rm -rf /var/lib/apt/lists/*; 		wget -O redis.tar.gz "$REDIS_DOWNLOAD_URL"; 	echo "$REDIS_DOWNLOAD_SHA *redis.tar.gz" | sha256sum -c -; 	mkdir -p /usr/src/redis; 	tar -xzf redis.tar.gz -C /usr/src/redis --strip-components=1; 	rm redis.tar.gz; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *1 *,.*[)],$' /usr/src/redis/src/config.c; 	sed -ri 's!^( *createBoolConfig[(]"protected-mode",.*, *)1( *,.*[)],)$!\10\2!' /usr/src/redis/src/config.c; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *0 *,.*[)],$' /usr/src/redis/src/config.c; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	extraJemallocConfigureFlags="--build=$gnuArch"; 	case "${arch##*-}" in 		amd64 | i386 | x32) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=12" ;; 		*) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=16" ;; 	esac; 	extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-hugepage=21"; 	grep -F 'cd jemalloc && ./configure ' /usr/src/redis/deps/Makefile; 	sed -ri 's!cd jemalloc && ./configure !&'"$extraJemallocConfigureFlags"' !' /usr/src/redis/deps/Makefile; 	grep -F "cd jemalloc && ./configure $extraJemallocConfigureFlags " /usr/src/redis/deps/Makefile; 		export BUILD_TLS=yes; 	export BUILD_COMPRESSION=yes; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		export LTO=1; 		make -C /usr/src/redis/modules install-rust INSTALL_RUST_TOOLCHAIN=yes; 		make -C /usr/src/redis -j "$(nproc)" deploy; 		make -C /usr/src/redis/modules uninstall-rust INSTALL_RUST_TOOLCHAIN=yes; 	else 		make -C /usr/src/redis -j "$(nproc)" deploy redis; 	fi; 	rm -r /usr/src/redis; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/cache/debconf/*; 		redis-cli --version; 	redis-server --version # buildkit
# Tue, 08 Dec 2026 18:12:25 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.2/redis-full-8.12.2.tar.gz REDIS_DOWNLOAD_SHA=29541480b7c953f555e18f0405fa3444a4df60e0140fcbfb7064d151b528d29a
RUN mkdir /data && chown redis:redis /data # buildkit
# Tue, 08 Dec 2026 18:12:25 GMT
WORKDIR /data
# Tue, 08 Dec 2026 18:12:25 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 18:12:25 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 18:12:25 GMT
EXPOSE map[6379/tcp:{}]
# Tue, 08 Dec 2026 18:12:25 GMT
CMD ["redis-server"]
```

-	Layers:
	-	`sha256:91ebccdf019d96a72e787fff6138b9e04ff9a7ff70e743fc708f540300557922`  
		Last Modified: Tue, 24 Nov 2026 03:40:01 GMT  
		Size: 29.9 MB (29910026 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:31a3c4cc43e7341dd11d08cb97b30436133d41074abb6654dee628da1d97c335`  
		Last Modified: Fri, 04 Dec 2026 20:28:37 GMT  
		Size: 1.1 KB (1101 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:572bf3d9937946a78779aa3fcf46fba4142477440b09041d63ccaf8c73b6adbc`  
		Last Modified: Fri, 04 Dec 2026 20:28:37 GMT  
		Size: 826.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6ff272a02047877368bfee53f70500d90b551ff97a33e48149e9eb4e23ca505f`  
		Last Modified: Tue, 08 Dec 2026 18:12:38 GMT  
		Size: 25.4 MB (25357563 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:890afb306adf282a553db3bcd61f35d99bd8005c2f2f19a960ebf5f169467100`  
		Last Modified: Tue, 08 Dec 2026 18:12:38 GMT  
		Size: 96.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4688b7ce2c48c39f2f4e5527c43e5469c5bd3fcf787635fa9710b69fbce5af8a`  
		Last Modified: Tue, 08 Dec 2026 18:12:38 GMT  
		Size: 2.2 KB (2185 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `redis:8-trixie` - unknown; unknown

```console
$ docker pull redis@sha256:e3237febd5122e8a386671b8a07eedbbf99fa0943d0f20c7b046a195ce995a59
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2017637 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:13f6534faa3fa64990bfcfd665d311dd58b47fbf9eb3b5c1549a527577e279d3`

```dockerfile
```

-	Layers:
	-	`sha256:2db7949ed163af19e3b3e666d2bae40430ef3580161162d8a8fddebb4536b58f`  
		Last Modified: Tue, 08 Dec 2026 18:12:38 GMT  
		Size: 2.0 MB (1987350 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:81fa6b79e42209f17f2a8538b940d21b7b2d543709ed8b3e30c0d629c85a10e1`  
		Last Modified: Tue, 08 Dec 2026 18:12:38 GMT  
		Size: 30.3 KB (30287 bytes)  
		MIME: application/vnd.in-toto+json
