## `redis:8-trixie`

```console
$ docker pull redis@sha256:0bcd6f821eb9c2f05eb90b2442f3dde12785a76d006f57b1c524a2ced486ff96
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
$ docker pull redis@sha256:fb203e9d513a16f6ac069fe15b907afefd760ce513aaf7371171d148be0ebc82
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **62.2 MB (62208414 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e59656e23f07f7d1326902626a6851094b10283e2e4235dd4e93fdc11588d3c9`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["redis-server"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Fri, 04 Dec 2026 20:27:23 GMT
RUN set -eux; 	groupadd -r -g 999 redis; 	useradd -r -g redis -u 999 redis # buildkit
# Fri, 04 Dec 2026 20:27:25 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		tzdata 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 04 Dec 2026 20:34:38 GMT
ENV REDIS_VERSION=8.12.1
# Fri, 04 Dec 2026 20:34:38 GMT
ARG REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.1/redis-full-8.12.1.tar.gz
# Fri, 04 Dec 2026 20:34:38 GMT
ARG REDIS_DOWNLOAD_SHA=452c260bfc94fad3cc7e1fc03205056b7baa3a62b5cc188a12c773475c9f475f
# Fri, 04 Dec 2026 20:34:38 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.1/redis-full-8.12.1.tar.gz REDIS_DOWNLOAD_SHA=452c260bfc94fad3cc7e1fc03205056b7baa3a62b5cc188a12c773475c9f475f
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		wget 		dpkg-dev 		gcc 		g++ 		libc6-dev 		libssl-dev 		libsystemd-dev 		libzstd-dev 		pkg-config 		make; 		arch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	case "$arch" in 		'amd64' | 'arm64') BUILD_WITH_MODULES=yes ;; 		*) echo >&2 "Modules are NOT supported! unsupported architecture: '$arch'"; BUILD_WITH_MODULES=no ;; 	esac; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		echo 'deb http://deb.debian.org/debian trixie-backports main' > /etc/apt/sources.list.d/backports.list; 		apt-get update; 		apt-get install -y --no-install-recommends 			git 			cmake 			python3 			python3-pip 			python3-venv 			python3-dev 			unzip 			rsync 			automake 			autoconf 			libtool 			g++; 		apt-get install -y --no-install-recommends clang-21 lld-21 llvm-21; 		export PATH="/usr/lib/llvm-21/bin:$PATH"; 	fi; 		rm -f /etc/apt/sources.list.d/backports.list; 	rm -rf /var/lib/apt/lists/*; 		wget -O redis.tar.gz "$REDIS_DOWNLOAD_URL"; 	echo "$REDIS_DOWNLOAD_SHA *redis.tar.gz" | sha256sum -c -; 	mkdir -p /usr/src/redis; 	tar -xzf redis.tar.gz -C /usr/src/redis --strip-components=1; 	rm redis.tar.gz; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *1 *,.*[)],$' /usr/src/redis/src/config.c; 	sed -ri 's!^( *createBoolConfig[(]"protected-mode",.*, *)1( *,.*[)],)$!\10\2!' /usr/src/redis/src/config.c; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *0 *,.*[)],$' /usr/src/redis/src/config.c; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	extraJemallocConfigureFlags="--build=$gnuArch"; 	case "${arch##*-}" in 		amd64 | i386 | x32) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=12" ;; 		*) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=16" ;; 	esac; 	extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-hugepage=21"; 	grep -F 'cd jemalloc && ./configure ' /usr/src/redis/deps/Makefile; 	sed -ri 's!cd jemalloc && ./configure !&'"$extraJemallocConfigureFlags"' !' /usr/src/redis/deps/Makefile; 	grep -F "cd jemalloc && ./configure $extraJemallocConfigureFlags " /usr/src/redis/deps/Makefile; 		export BUILD_TLS=yes; 	export BUILD_COMPRESSION=yes; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		export LTO=1; 		make -C /usr/src/redis/modules install-rust INSTALL_RUST_TOOLCHAIN=yes; 		make -C /usr/src/redis -j "$(nproc)" deploy; 		make -C /usr/src/redis/modules uninstall-rust INSTALL_RUST_TOOLCHAIN=yes; 	else 		make -C /usr/src/redis -j "$(nproc)" deploy redis; 	fi; 	rm -r /usr/src/redis; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/cache/debconf/*; 		redis-cli --version; 	redis-server --version # buildkit
# Fri, 04 Dec 2026 20:34:38 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.1/redis-full-8.12.1.tar.gz REDIS_DOWNLOAD_SHA=452c260bfc94fad3cc7e1fc03205056b7baa3a62b5cc188a12c773475c9f475f
RUN mkdir /data && chown redis:redis /data # buildkit
# Fri, 04 Dec 2026 20:34:38 GMT
WORKDIR /data
# Fri, 04 Dec 2026 20:34:38 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 04 Dec 2026 20:34:38 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 04 Dec 2026 20:34:38 GMT
EXPOSE map[6379/tcp:{}]
# Fri, 04 Dec 2026 20:34:38 GMT
CMD ["redis-server"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:56d198eca828150be37398e8231c2375c877976b8e9b94d5231e1b04b50598f4`  
		Last Modified: Fri, 04 Dec 2026 20:34:47 GMT  
		Size: 1.1 KB (1101 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c2049f1ea42ea8d4bf4576ef8a5c984121f645b2f949ad4ec24c0d80988106d5`  
		Last Modified: Fri, 04 Dec 2026 20:34:47 GMT  
		Size: 824.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d974b44c6eb698bf9a51db1aedab4ce751578a1cfed21fe8b41359e7e11d2b30`  
		Last Modified: Fri, 04 Dec 2026 20:34:48 GMT  
		Size: 32.4 MB (32361997 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:672005a1316e1efc2ea72905efffcbd6f46bc95a896c3f6bde9d0c2fc89868e9`  
		Last Modified: Fri, 04 Dec 2026 20:34:47 GMT  
		Size: 97.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bb1a135ce8703e8b40189404acd51ba3da082ad25a7cbdfba87d36ffd6cb4caa`  
		Last Modified: Fri, 04 Dec 2026 20:34:49 GMT  
		Size: 2.2 KB (2181 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `redis:8-trixie` - unknown; unknown

```console
$ docker pull redis@sha256:e7f9938a1814727af9cad5dc9a56bfafa3f723a41161ed7103461a8763844b17
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2016190 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6b7b7e8e359e66ddcc0724f1430da985f56aa48b0ed9fddc64c15560e7105414`

```dockerfile
```

-	Layers:
	-	`sha256:7fd328ea84c39b29dce2001347b1aa2d96aadef1b4d88ccc6daf165bbedb1766`  
		Last Modified: Fri, 04 Dec 2026 20:34:48 GMT  
		Size: 2.0 MB (1985903 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3199b6fc4f1ff4c0c4c6ceb9438fdadaf612b2aae8b0f211f1c2e588b511cbd8`  
		Last Modified: Fri, 04 Dec 2026 20:34:47 GMT  
		Size: 30.3 KB (30287 bytes)  
		MIME: application/vnd.in-toto+json

### `redis:8-trixie` - linux; arm variant v5

```console
$ docker pull redis@sha256:a54b85d9d9dbf36faada3661b5e8736e19daaa8cacdc02af46e24d07fb06d803
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **47.0 MB (46980104 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:023b645dbe2107be2f506abd594661fc9185be9e456807997b9fcc179c5ab6bc`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["redis-server"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armel' out/ 'trixie' '@1795392000'
# Fri, 04 Dec 2026 20:27:17 GMT
RUN set -eux; 	groupadd -r -g 999 redis; 	useradd -r -g redis -u 999 redis # buildkit
# Fri, 04 Dec 2026 20:27:22 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		tzdata 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 04 Dec 2026 20:29:02 GMT
ENV REDIS_VERSION=8.12.1
# Fri, 04 Dec 2026 20:29:02 GMT
ARG REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.1/redis-full-8.12.1.tar.gz
# Fri, 04 Dec 2026 20:29:02 GMT
ARG REDIS_DOWNLOAD_SHA=452c260bfc94fad3cc7e1fc03205056b7baa3a62b5cc188a12c773475c9f475f
# Fri, 04 Dec 2026 20:29:02 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.1/redis-full-8.12.1.tar.gz REDIS_DOWNLOAD_SHA=452c260bfc94fad3cc7e1fc03205056b7baa3a62b5cc188a12c773475c9f475f
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		wget 		dpkg-dev 		gcc 		g++ 		libc6-dev 		libssl-dev 		libsystemd-dev 		libzstd-dev 		pkg-config 		make; 		arch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	case "$arch" in 		'amd64' | 'arm64') BUILD_WITH_MODULES=yes ;; 		*) echo >&2 "Modules are NOT supported! unsupported architecture: '$arch'"; BUILD_WITH_MODULES=no ;; 	esac; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		echo 'deb http://deb.debian.org/debian trixie-backports main' > /etc/apt/sources.list.d/backports.list; 		apt-get update; 		apt-get install -y --no-install-recommends 			git 			cmake 			python3 			python3-pip 			python3-venv 			python3-dev 			unzip 			rsync 			automake 			autoconf 			libtool 			g++; 		apt-get install -y --no-install-recommends clang-21 lld-21 llvm-21; 		export PATH="/usr/lib/llvm-21/bin:$PATH"; 	fi; 		rm -f /etc/apt/sources.list.d/backports.list; 	rm -rf /var/lib/apt/lists/*; 		wget -O redis.tar.gz "$REDIS_DOWNLOAD_URL"; 	echo "$REDIS_DOWNLOAD_SHA *redis.tar.gz" | sha256sum -c -; 	mkdir -p /usr/src/redis; 	tar -xzf redis.tar.gz -C /usr/src/redis --strip-components=1; 	rm redis.tar.gz; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *1 *,.*[)],$' /usr/src/redis/src/config.c; 	sed -ri 's!^( *createBoolConfig[(]"protected-mode",.*, *)1( *,.*[)],)$!\10\2!' /usr/src/redis/src/config.c; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *0 *,.*[)],$' /usr/src/redis/src/config.c; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	extraJemallocConfigureFlags="--build=$gnuArch"; 	case "${arch##*-}" in 		amd64 | i386 | x32) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=12" ;; 		*) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=16" ;; 	esac; 	extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-hugepage=21"; 	grep -F 'cd jemalloc && ./configure ' /usr/src/redis/deps/Makefile; 	sed -ri 's!cd jemalloc && ./configure !&'"$extraJemallocConfigureFlags"' !' /usr/src/redis/deps/Makefile; 	grep -F "cd jemalloc && ./configure $extraJemallocConfigureFlags " /usr/src/redis/deps/Makefile; 		export BUILD_TLS=yes; 	export BUILD_COMPRESSION=yes; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		export LTO=1; 		make -C /usr/src/redis/modules install-rust INSTALL_RUST_TOOLCHAIN=yes; 		make -C /usr/src/redis -j "$(nproc)" deploy; 		make -C /usr/src/redis/modules uninstall-rust INSTALL_RUST_TOOLCHAIN=yes; 	else 		make -C /usr/src/redis -j "$(nproc)" deploy redis; 	fi; 	rm -r /usr/src/redis; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/cache/debconf/*; 		redis-cli --version; 	redis-server --version # buildkit
# Fri, 04 Dec 2026 20:29:02 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.1/redis-full-8.12.1.tar.gz REDIS_DOWNLOAD_SHA=452c260bfc94fad3cc7e1fc03205056b7baa3a62b5cc188a12c773475c9f475f
RUN mkdir /data && chown redis:redis /data # buildkit
# Fri, 04 Dec 2026 20:29:02 GMT
WORKDIR /data
# Fri, 04 Dec 2026 20:29:02 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 04 Dec 2026 20:29:02 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 04 Dec 2026 20:29:02 GMT
EXPOSE map[6379/tcp:{}]
# Fri, 04 Dec 2026 20:29:02 GMT
CMD ["redis-server"]
```

-	Layers:
	-	`sha256:f6fba286691ca1912507e9abe69b4f333f067bb9769520ed16554fd664c33962`  
		Last Modified: Tue, 24 Nov 2026 03:40:21 GMT  
		Size: 28.0 MB (28008785 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:01b0a2f42e0115e56af4cada26eeae32fcd0e91c8bf407bd1673e21e4af857f0`  
		Last Modified: Fri, 04 Dec 2026 20:29:10 GMT  
		Size: 1.1 KB (1101 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3813bc82a5f96cee0b90044234135432bc1426cb27c4e2107980082c135966f8`  
		Last Modified: Fri, 04 Dec 2026 20:29:10 GMT  
		Size: 829.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:97f4af67a4617929e93164176feda550f407f472039d5bb9a6dce898648de92c`  
		Last Modified: Fri, 04 Dec 2026 20:29:11 GMT  
		Size: 19.0 MB (18967078 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f6d502689eb65755586f4b55cbcc30406608fde815041cd030f7aa9fce59b2ff`  
		Last Modified: Fri, 04 Dec 2026 20:29:11 GMT  
		Size: 97.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4c2ffefa0c6b52784dae5c5fe61b71cbf4782e896b8386db21f72fc9f2f93327`  
		Last Modified: Fri, 04 Dec 2026 20:29:12 GMT  
		Size: 2.2 KB (2182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `redis:8-trixie` - unknown; unknown

```console
$ docker pull redis@sha256:14396b9caddb4f32af058a094030043e52e8bdcacd12f26f34c66c78148eef92
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2019334 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:614f472307f556cd4826ec70aad3113026eacd4d8da2be1863cdac55296f8e36`

```dockerfile
```

-	Layers:
	-	`sha256:fd205f764ef98b597580b864bbd6df215364aaa09c618f5fb53a6984a8111008`  
		Last Modified: Fri, 04 Dec 2026 20:29:11 GMT  
		Size: 2.0 MB (1988896 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:485083070a60ca5a4c49659a05fdd8933d0283ee05cc4d6ad4e1d480573f3097`  
		Last Modified: Fri, 04 Dec 2026 20:29:10 GMT  
		Size: 30.4 KB (30438 bytes)  
		MIME: application/vnd.in-toto+json

### `redis:8-trixie` - linux; arm variant v7

```console
$ docker pull redis@sha256:30c5220f7a04535e0010a1b59572626715aaee379d8dbb7a29aa0a16f9410545
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **44.8 MB (44758428 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:573c013a3063b55af09c732d2a83bbc59fa4321050e704b39823d2ed0bd3037a`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["redis-server"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1795392000'
# Fri, 04 Dec 2026 20:27:58 GMT
RUN set -eux; 	groupadd -r -g 999 redis; 	useradd -r -g redis -u 999 redis # buildkit
# Fri, 04 Dec 2026 20:28:01 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		tzdata 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 04 Dec 2026 20:29:32 GMT
ENV REDIS_VERSION=8.12.1
# Fri, 04 Dec 2026 20:29:32 GMT
ARG REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.1/redis-full-8.12.1.tar.gz
# Fri, 04 Dec 2026 20:29:32 GMT
ARG REDIS_DOWNLOAD_SHA=452c260bfc94fad3cc7e1fc03205056b7baa3a62b5cc188a12c773475c9f475f
# Fri, 04 Dec 2026 20:29:32 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.1/redis-full-8.12.1.tar.gz REDIS_DOWNLOAD_SHA=452c260bfc94fad3cc7e1fc03205056b7baa3a62b5cc188a12c773475c9f475f
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		wget 		dpkg-dev 		gcc 		g++ 		libc6-dev 		libssl-dev 		libsystemd-dev 		libzstd-dev 		pkg-config 		make; 		arch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	case "$arch" in 		'amd64' | 'arm64') BUILD_WITH_MODULES=yes ;; 		*) echo >&2 "Modules are NOT supported! unsupported architecture: '$arch'"; BUILD_WITH_MODULES=no ;; 	esac; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		echo 'deb http://deb.debian.org/debian trixie-backports main' > /etc/apt/sources.list.d/backports.list; 		apt-get update; 		apt-get install -y --no-install-recommends 			git 			cmake 			python3 			python3-pip 			python3-venv 			python3-dev 			unzip 			rsync 			automake 			autoconf 			libtool 			g++; 		apt-get install -y --no-install-recommends clang-21 lld-21 llvm-21; 		export PATH="/usr/lib/llvm-21/bin:$PATH"; 	fi; 		rm -f /etc/apt/sources.list.d/backports.list; 	rm -rf /var/lib/apt/lists/*; 		wget -O redis.tar.gz "$REDIS_DOWNLOAD_URL"; 	echo "$REDIS_DOWNLOAD_SHA *redis.tar.gz" | sha256sum -c -; 	mkdir -p /usr/src/redis; 	tar -xzf redis.tar.gz -C /usr/src/redis --strip-components=1; 	rm redis.tar.gz; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *1 *,.*[)],$' /usr/src/redis/src/config.c; 	sed -ri 's!^( *createBoolConfig[(]"protected-mode",.*, *)1( *,.*[)],)$!\10\2!' /usr/src/redis/src/config.c; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *0 *,.*[)],$' /usr/src/redis/src/config.c; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	extraJemallocConfigureFlags="--build=$gnuArch"; 	case "${arch##*-}" in 		amd64 | i386 | x32) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=12" ;; 		*) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=16" ;; 	esac; 	extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-hugepage=21"; 	grep -F 'cd jemalloc && ./configure ' /usr/src/redis/deps/Makefile; 	sed -ri 's!cd jemalloc && ./configure !&'"$extraJemallocConfigureFlags"' !' /usr/src/redis/deps/Makefile; 	grep -F "cd jemalloc && ./configure $extraJemallocConfigureFlags " /usr/src/redis/deps/Makefile; 		export BUILD_TLS=yes; 	export BUILD_COMPRESSION=yes; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		export LTO=1; 		make -C /usr/src/redis/modules install-rust INSTALL_RUST_TOOLCHAIN=yes; 		make -C /usr/src/redis -j "$(nproc)" deploy; 		make -C /usr/src/redis/modules uninstall-rust INSTALL_RUST_TOOLCHAIN=yes; 	else 		make -C /usr/src/redis -j "$(nproc)" deploy redis; 	fi; 	rm -r /usr/src/redis; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/cache/debconf/*; 		redis-cli --version; 	redis-server --version # buildkit
# Fri, 04 Dec 2026 20:29:33 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.1/redis-full-8.12.1.tar.gz REDIS_DOWNLOAD_SHA=452c260bfc94fad3cc7e1fc03205056b7baa3a62b5cc188a12c773475c9f475f
RUN mkdir /data && chown redis:redis /data # buildkit
# Fri, 04 Dec 2026 20:29:33 GMT
WORKDIR /data
# Fri, 04 Dec 2026 20:29:33 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 04 Dec 2026 20:29:33 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 04 Dec 2026 20:29:33 GMT
EXPOSE map[6379/tcp:{}]
# Fri, 04 Dec 2026 20:29:33 GMT
CMD ["redis-server"]
```

-	Layers:
	-	`sha256:c720f3b38fb800619bf9fa0d867869c69ddd3a3f80e5316158c99a0cbe84f60f`  
		Last Modified: Tue, 24 Nov 2026 03:40:47 GMT  
		Size: 26.3 MB (26262460 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a651363442cd50acf0ce90aaccaa5348a6e249af56a193dc6f96d4c7a282a195`  
		Last Modified: Fri, 04 Dec 2026 20:29:40 GMT  
		Size: 1.1 KB (1102 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d91e4e5969f8f0228ab889884b551fb5086ec1364f74965d05fc6576d0f08b44`  
		Last Modified: Fri, 04 Dec 2026 20:29:40 GMT  
		Size: 824.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c825188df47e6dac3ec6cd08bb7fb73030bf62a62e7897dfa6be766c89e881c0`  
		Last Modified: Fri, 04 Dec 2026 20:29:41 GMT  
		Size: 18.5 MB (18491733 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a7cba7b11ffc64233fbf420a9f67e9e096c851b088ef5e0d164ae4500b19a1ae`  
		Last Modified: Fri, 04 Dec 2026 20:29:41 GMT  
		Size: 95.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:73fb3fb06e01b992951ab0cf2a1bce28367dce3dcf5bc8863b7e1e9016966608`  
		Last Modified: Fri, 04 Dec 2026 20:29:42 GMT  
		Size: 2.2 KB (2182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `redis:8-trixie` - unknown; unknown

```console
$ docker pull redis@sha256:9c82a6fad312d47d26f141059ded72a388db95bd8d6837495825a1d50cf92b51
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2017771 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2c70dc036b7306cd29bce3ea1e24ee1909aa81d4216e528e184c4d960c1f0f24`

```dockerfile
```

-	Layers:
	-	`sha256:a7d36ec4bcd68326a7afa1b4e6026a2d38603feafd31e28858daefb1bad6f9e2`  
		Last Modified: Fri, 04 Dec 2026 20:29:41 GMT  
		Size: 2.0 MB (1987333 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2c47e62eda7da3d175544a5c38d1b946b6e5362574d2e087405e2a649d7fc28a`  
		Last Modified: Fri, 04 Dec 2026 20:29:40 GMT  
		Size: 30.4 KB (30438 bytes)  
		MIME: application/vnd.in-toto+json

### `redis:8-trixie` - linux; arm64 variant v8

```console
$ docker pull redis@sha256:d30ce5f746b971e5583b4c291b6f0da99701071977be555f85cdbee529cb4a4a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **62.1 MB (62108408 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f2cb141058a3996dba119c9d6bce8ac982e69bd4eb584a172ada0d9640dbd66d`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["redis-server"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Fri, 04 Dec 2026 20:27:10 GMT
RUN set -eux; 	groupadd -r -g 999 redis; 	useradd -r -g redis -u 999 redis # buildkit
# Fri, 04 Dec 2026 20:27:13 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		tzdata 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 04 Dec 2026 20:34:33 GMT
ENV REDIS_VERSION=8.12.1
# Fri, 04 Dec 2026 20:34:33 GMT
ARG REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.1/redis-full-8.12.1.tar.gz
# Fri, 04 Dec 2026 20:34:33 GMT
ARG REDIS_DOWNLOAD_SHA=452c260bfc94fad3cc7e1fc03205056b7baa3a62b5cc188a12c773475c9f475f
# Fri, 04 Dec 2026 20:34:33 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.1/redis-full-8.12.1.tar.gz REDIS_DOWNLOAD_SHA=452c260bfc94fad3cc7e1fc03205056b7baa3a62b5cc188a12c773475c9f475f
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		wget 		dpkg-dev 		gcc 		g++ 		libc6-dev 		libssl-dev 		libsystemd-dev 		libzstd-dev 		pkg-config 		make; 		arch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	case "$arch" in 		'amd64' | 'arm64') BUILD_WITH_MODULES=yes ;; 		*) echo >&2 "Modules are NOT supported! unsupported architecture: '$arch'"; BUILD_WITH_MODULES=no ;; 	esac; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		echo 'deb http://deb.debian.org/debian trixie-backports main' > /etc/apt/sources.list.d/backports.list; 		apt-get update; 		apt-get install -y --no-install-recommends 			git 			cmake 			python3 			python3-pip 			python3-venv 			python3-dev 			unzip 			rsync 			automake 			autoconf 			libtool 			g++; 		apt-get install -y --no-install-recommends clang-21 lld-21 llvm-21; 		export PATH="/usr/lib/llvm-21/bin:$PATH"; 	fi; 		rm -f /etc/apt/sources.list.d/backports.list; 	rm -rf /var/lib/apt/lists/*; 		wget -O redis.tar.gz "$REDIS_DOWNLOAD_URL"; 	echo "$REDIS_DOWNLOAD_SHA *redis.tar.gz" | sha256sum -c -; 	mkdir -p /usr/src/redis; 	tar -xzf redis.tar.gz -C /usr/src/redis --strip-components=1; 	rm redis.tar.gz; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *1 *,.*[)],$' /usr/src/redis/src/config.c; 	sed -ri 's!^( *createBoolConfig[(]"protected-mode",.*, *)1( *,.*[)],)$!\10\2!' /usr/src/redis/src/config.c; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *0 *,.*[)],$' /usr/src/redis/src/config.c; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	extraJemallocConfigureFlags="--build=$gnuArch"; 	case "${arch##*-}" in 		amd64 | i386 | x32) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=12" ;; 		*) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=16" ;; 	esac; 	extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-hugepage=21"; 	grep -F 'cd jemalloc && ./configure ' /usr/src/redis/deps/Makefile; 	sed -ri 's!cd jemalloc && ./configure !&'"$extraJemallocConfigureFlags"' !' /usr/src/redis/deps/Makefile; 	grep -F "cd jemalloc && ./configure $extraJemallocConfigureFlags " /usr/src/redis/deps/Makefile; 		export BUILD_TLS=yes; 	export BUILD_COMPRESSION=yes; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		export LTO=1; 		make -C /usr/src/redis/modules install-rust INSTALL_RUST_TOOLCHAIN=yes; 		make -C /usr/src/redis -j "$(nproc)" deploy; 		make -C /usr/src/redis/modules uninstall-rust INSTALL_RUST_TOOLCHAIN=yes; 	else 		make -C /usr/src/redis -j "$(nproc)" deploy redis; 	fi; 	rm -r /usr/src/redis; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/cache/debconf/*; 		redis-cli --version; 	redis-server --version # buildkit
# Fri, 04 Dec 2026 20:34:33 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.1/redis-full-8.12.1.tar.gz REDIS_DOWNLOAD_SHA=452c260bfc94fad3cc7e1fc03205056b7baa3a62b5cc188a12c773475c9f475f
RUN mkdir /data && chown redis:redis /data # buildkit
# Fri, 04 Dec 2026 20:34:33 GMT
WORKDIR /data
# Fri, 04 Dec 2026 20:34:33 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 04 Dec 2026 20:34:33 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 04 Dec 2026 20:34:33 GMT
EXPOSE map[6379/tcp:{}]
# Fri, 04 Dec 2026 20:34:33 GMT
CMD ["redis-server"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f7c68c1b0c5bcc4d4337febf7ddeaa3f9fd507311114e850518943520fca70d1`  
		Last Modified: Fri, 04 Dec 2026 20:34:42 GMT  
		Size: 1.1 KB (1102 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e4de50247f9ac8176226b4e7e22be459e3290ece5107356204b7f2b4013ef021`  
		Last Modified: Fri, 04 Dec 2026 20:34:42 GMT  
		Size: 824.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d831e4cd92ef4803748fc064ceed04108716c43f3b5354f772fd25555bfc993a`  
		Last Modified: Fri, 04 Dec 2026 20:34:43 GMT  
		Size: 31.9 MB (31906138 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e2a42292539741633ed826ad72e8ddea08906bd490b4d09b7c2576cdda6fa265`  
		Last Modified: Fri, 04 Dec 2026 20:34:43 GMT  
		Size: 97.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9c7fcd3613e95a54a8074cb2b88d1c584c9df14e8d57896e498aa1330a604af7`  
		Last Modified: Fri, 04 Dec 2026 20:34:44 GMT  
		Size: 2.2 KB (2181 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `redis:8-trixie` - unknown; unknown

```console
$ docker pull redis@sha256:3e3d008443bdc19437bd51655d6f9c3942071d9e25fa30cff148b292600708d3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2016685 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6f2f490b6a158473f664d6ec5fe5159106e6305a4309e05507da637b69d2c04b`

```dockerfile
```

-	Layers:
	-	`sha256:46505bbbba398ff25076a0abe24ff3a7d55a3e89b929eacc6f02fbde09e50683`  
		Last Modified: Fri, 04 Dec 2026 20:34:43 GMT  
		Size: 2.0 MB (1986201 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d63093f38b2466443b8cb9d68121e019813c012e6a937791c32d027087172f94`  
		Last Modified: Fri, 04 Dec 2026 20:34:42 GMT  
		Size: 30.5 KB (30484 bytes)  
		MIME: application/vnd.in-toto+json

### `redis:8-trixie` - linux; 386

```console
$ docker pull redis@sha256:5ce7ecd3302c49764ce6baf6d61614c838e44d9371313c2519aa69e1abfd613d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **50.6 MB (50591520 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d93291163c88be22448a2977b5b9bba7c46749bd9d76b4c5f6ae9547d8f330ca`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["redis-server"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1795392000'
# Fri, 04 Dec 2026 20:27:12 GMT
RUN set -eux; 	groupadd -r -g 999 redis; 	useradd -r -g redis -u 999 redis # buildkit
# Fri, 04 Dec 2026 20:27:15 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		tzdata 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 04 Dec 2026 20:28:58 GMT
ENV REDIS_VERSION=8.12.1
# Fri, 04 Dec 2026 20:28:58 GMT
ARG REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.1/redis-full-8.12.1.tar.gz
# Fri, 04 Dec 2026 20:28:58 GMT
ARG REDIS_DOWNLOAD_SHA=452c260bfc94fad3cc7e1fc03205056b7baa3a62b5cc188a12c773475c9f475f
# Fri, 04 Dec 2026 20:28:58 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.1/redis-full-8.12.1.tar.gz REDIS_DOWNLOAD_SHA=452c260bfc94fad3cc7e1fc03205056b7baa3a62b5cc188a12c773475c9f475f
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		wget 		dpkg-dev 		gcc 		g++ 		libc6-dev 		libssl-dev 		libsystemd-dev 		libzstd-dev 		pkg-config 		make; 		arch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	case "$arch" in 		'amd64' | 'arm64') BUILD_WITH_MODULES=yes ;; 		*) echo >&2 "Modules are NOT supported! unsupported architecture: '$arch'"; BUILD_WITH_MODULES=no ;; 	esac; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		echo 'deb http://deb.debian.org/debian trixie-backports main' > /etc/apt/sources.list.d/backports.list; 		apt-get update; 		apt-get install -y --no-install-recommends 			git 			cmake 			python3 			python3-pip 			python3-venv 			python3-dev 			unzip 			rsync 			automake 			autoconf 			libtool 			g++; 		apt-get install -y --no-install-recommends clang-21 lld-21 llvm-21; 		export PATH="/usr/lib/llvm-21/bin:$PATH"; 	fi; 		rm -f /etc/apt/sources.list.d/backports.list; 	rm -rf /var/lib/apt/lists/*; 		wget -O redis.tar.gz "$REDIS_DOWNLOAD_URL"; 	echo "$REDIS_DOWNLOAD_SHA *redis.tar.gz" | sha256sum -c -; 	mkdir -p /usr/src/redis; 	tar -xzf redis.tar.gz -C /usr/src/redis --strip-components=1; 	rm redis.tar.gz; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *1 *,.*[)],$' /usr/src/redis/src/config.c; 	sed -ri 's!^( *createBoolConfig[(]"protected-mode",.*, *)1( *,.*[)],)$!\10\2!' /usr/src/redis/src/config.c; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *0 *,.*[)],$' /usr/src/redis/src/config.c; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	extraJemallocConfigureFlags="--build=$gnuArch"; 	case "${arch##*-}" in 		amd64 | i386 | x32) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=12" ;; 		*) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=16" ;; 	esac; 	extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-hugepage=21"; 	grep -F 'cd jemalloc && ./configure ' /usr/src/redis/deps/Makefile; 	sed -ri 's!cd jemalloc && ./configure !&'"$extraJemallocConfigureFlags"' !' /usr/src/redis/deps/Makefile; 	grep -F "cd jemalloc && ./configure $extraJemallocConfigureFlags " /usr/src/redis/deps/Makefile; 		export BUILD_TLS=yes; 	export BUILD_COMPRESSION=yes; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		export LTO=1; 		make -C /usr/src/redis/modules install-rust INSTALL_RUST_TOOLCHAIN=yes; 		make -C /usr/src/redis -j "$(nproc)" deploy; 		make -C /usr/src/redis/modules uninstall-rust INSTALL_RUST_TOOLCHAIN=yes; 	else 		make -C /usr/src/redis -j "$(nproc)" deploy redis; 	fi; 	rm -r /usr/src/redis; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/cache/debconf/*; 		redis-cli --version; 	redis-server --version # buildkit
# Fri, 04 Dec 2026 20:28:58 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.1/redis-full-8.12.1.tar.gz REDIS_DOWNLOAD_SHA=452c260bfc94fad3cc7e1fc03205056b7baa3a62b5cc188a12c773475c9f475f
RUN mkdir /data && chown redis:redis /data # buildkit
# Fri, 04 Dec 2026 20:28:58 GMT
WORKDIR /data
# Fri, 04 Dec 2026 20:28:58 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 04 Dec 2026 20:28:58 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 04 Dec 2026 20:28:58 GMT
EXPOSE map[6379/tcp:{}]
# Fri, 04 Dec 2026 20:28:58 GMT
CMD ["redis-server"]
```

-	Layers:
	-	`sha256:7fb9e5f471a439ab129e9fe258623bccb6c4da1d0313890202b55fd6b5839533`  
		Last Modified: Tue, 24 Nov 2026 03:40:30 GMT  
		Size: 31.4 MB (31357919 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3777621c6ce3ef16b520782378eeaf210607b450e0cca5be8646a5fdf35ef9eb`  
		Last Modified: Fri, 04 Dec 2026 20:29:06 GMT  
		Size: 1.1 KB (1100 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3315bd902ded77e7b4ac5a264e1898dd931cd60670123875cfecacd6221d0a54`  
		Last Modified: Fri, 04 Dec 2026 20:29:06 GMT  
		Size: 822.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9752279dcc69ca99998a89e01edab57f4877f5c30a3db93cc517cf79c9ac5a49`  
		Last Modified: Fri, 04 Dec 2026 20:29:07 GMT  
		Size: 19.2 MB (19229367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2bfbf45353daaf3081f1fab018513c82d09108503e1d12dbb18e8875859a8dcf`  
		Last Modified: Fri, 04 Dec 2026 20:29:06 GMT  
		Size: 96.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:84c7f6af25b3c528ca59c3eed8c8e3c9466ed95218cedcbca01d7e1416092b5b`  
		Last Modified: Fri, 04 Dec 2026 20:29:07 GMT  
		Size: 2.2 KB (2184 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `redis:8-trixie` - unknown; unknown

```console
$ docker pull redis@sha256:1734620d2b0fb4bd5feb3c0b86021fbba2bf5e77901be7b1e821a563e90f4859
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2013309 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5b81914eb6fdcdcc891982e0499d708ca3df5515d4d10bbafa5c8bf32203a011`

```dockerfile
```

-	Layers:
	-	`sha256:e2e4d073b27fbcaa1708461d3644a91dc9b9d016152ef6afd067cfd3580c9300`  
		Last Modified: Fri, 04 Dec 2026 20:29:06 GMT  
		Size: 2.0 MB (1983080 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b2d30745a8a2a4cffb2ba70f3a1278343839550add030fb25109790147f703ce`  
		Last Modified: Fri, 04 Dec 2026 20:29:06 GMT  
		Size: 30.2 KB (30229 bytes)  
		MIME: application/vnd.in-toto+json

### `redis:8-trixie` - linux; ppc64le

```console
$ docker pull redis@sha256:5a5f07a2a76a96dec4fe25a5779dc9110887d8ffaf55260b2ac40ebe04580e12
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **54.8 MB (54755787 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7155a8c6dfa2b9e38599a8d1695e16bc1c3431d927364d4a7998850dbcdafabc`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["redis-server"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1795392000'
# Fri, 04 Dec 2026 20:26:24 GMT
RUN set -eux; 	groupadd -r -g 999 redis; 	useradd -r -g redis -u 999 redis # buildkit
# Fri, 04 Dec 2026 20:26:32 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		tzdata 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 04 Dec 2026 20:28:57 GMT
ENV REDIS_VERSION=8.12.1
# Fri, 04 Dec 2026 20:28:57 GMT
ARG REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.1/redis-full-8.12.1.tar.gz
# Fri, 04 Dec 2026 20:28:57 GMT
ARG REDIS_DOWNLOAD_SHA=452c260bfc94fad3cc7e1fc03205056b7baa3a62b5cc188a12c773475c9f475f
# Fri, 04 Dec 2026 20:28:57 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.1/redis-full-8.12.1.tar.gz REDIS_DOWNLOAD_SHA=452c260bfc94fad3cc7e1fc03205056b7baa3a62b5cc188a12c773475c9f475f
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		wget 		dpkg-dev 		gcc 		g++ 		libc6-dev 		libssl-dev 		libsystemd-dev 		libzstd-dev 		pkg-config 		make; 		arch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	case "$arch" in 		'amd64' | 'arm64') BUILD_WITH_MODULES=yes ;; 		*) echo >&2 "Modules are NOT supported! unsupported architecture: '$arch'"; BUILD_WITH_MODULES=no ;; 	esac; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		echo 'deb http://deb.debian.org/debian trixie-backports main' > /etc/apt/sources.list.d/backports.list; 		apt-get update; 		apt-get install -y --no-install-recommends 			git 			cmake 			python3 			python3-pip 			python3-venv 			python3-dev 			unzip 			rsync 			automake 			autoconf 			libtool 			g++; 		apt-get install -y --no-install-recommends clang-21 lld-21 llvm-21; 		export PATH="/usr/lib/llvm-21/bin:$PATH"; 	fi; 		rm -f /etc/apt/sources.list.d/backports.list; 	rm -rf /var/lib/apt/lists/*; 		wget -O redis.tar.gz "$REDIS_DOWNLOAD_URL"; 	echo "$REDIS_DOWNLOAD_SHA *redis.tar.gz" | sha256sum -c -; 	mkdir -p /usr/src/redis; 	tar -xzf redis.tar.gz -C /usr/src/redis --strip-components=1; 	rm redis.tar.gz; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *1 *,.*[)],$' /usr/src/redis/src/config.c; 	sed -ri 's!^( *createBoolConfig[(]"protected-mode",.*, *)1( *,.*[)],)$!\10\2!' /usr/src/redis/src/config.c; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *0 *,.*[)],$' /usr/src/redis/src/config.c; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	extraJemallocConfigureFlags="--build=$gnuArch"; 	case "${arch##*-}" in 		amd64 | i386 | x32) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=12" ;; 		*) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=16" ;; 	esac; 	extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-hugepage=21"; 	grep -F 'cd jemalloc && ./configure ' /usr/src/redis/deps/Makefile; 	sed -ri 's!cd jemalloc && ./configure !&'"$extraJemallocConfigureFlags"' !' /usr/src/redis/deps/Makefile; 	grep -F "cd jemalloc && ./configure $extraJemallocConfigureFlags " /usr/src/redis/deps/Makefile; 		export BUILD_TLS=yes; 	export BUILD_COMPRESSION=yes; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		export LTO=1; 		make -C /usr/src/redis/modules install-rust INSTALL_RUST_TOOLCHAIN=yes; 		make -C /usr/src/redis -j "$(nproc)" deploy; 		make -C /usr/src/redis/modules uninstall-rust INSTALL_RUST_TOOLCHAIN=yes; 	else 		make -C /usr/src/redis -j "$(nproc)" deploy redis; 	fi; 	rm -r /usr/src/redis; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/cache/debconf/*; 		redis-cli --version; 	redis-server --version # buildkit
# Fri, 04 Dec 2026 20:28:58 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.1/redis-full-8.12.1.tar.gz REDIS_DOWNLOAD_SHA=452c260bfc94fad3cc7e1fc03205056b7baa3a62b5cc188a12c773475c9f475f
RUN mkdir /data && chown redis:redis /data # buildkit
# Fri, 04 Dec 2026 20:28:58 GMT
WORKDIR /data
# Fri, 04 Dec 2026 20:28:58 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 04 Dec 2026 20:28:58 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 04 Dec 2026 20:28:58 GMT
EXPOSE map[6379/tcp:{}]
# Fri, 04 Dec 2026 20:28:58 GMT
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
	-	`sha256:78009777451906612591023800548d2d99c124921a2ffb6988c58a2fc4775fe2`  
		Last Modified: Fri, 04 Dec 2026 20:29:14 GMT  
		Size: 21.1 MB (21098908 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2bfbf45353daaf3081f1fab018513c82d09108503e1d12dbb18e8875859a8dcf`  
		Last Modified: Fri, 04 Dec 2026 20:29:06 GMT  
		Size: 96.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9fb3eac30ecc081151c839c2f860926fa4c4a676c85e7f1078074b40525b8423`  
		Last Modified: Fri, 04 Dec 2026 20:29:15 GMT  
		Size: 2.2 KB (2185 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `redis:8-trixie` - unknown; unknown

```console
$ docker pull redis@sha256:9250650f769e30daaba0de5fab7a408ce43466704af242cddd11bdf529d72927
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2019799 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1d8aa5128521b70d81b47e09d8136fdc4cf7267623902cdb24ad165ac29fff26`

```dockerfile
```

-	Layers:
	-	`sha256:3b35c05b1437988dd9ba1ffd64d222d3f823594796dc5305298edabb45844b2e`  
		Last Modified: Fri, 04 Dec 2026 20:29:14 GMT  
		Size: 2.0 MB (1989438 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:31166186528f5addb43c3774afa9d02ac46ba46b4946c925b71cab286ee9767f`  
		Last Modified: Fri, 04 Dec 2026 20:29:13 GMT  
		Size: 30.4 KB (30361 bytes)  
		MIME: application/vnd.in-toto+json

### `redis:8-trixie` - linux; riscv64

```console
$ docker pull redis@sha256:bfa6ba86fe2f22eed9c9d9372b0e37f5f41d2be6daeae31b8f0ff63825db5f6c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **47.2 MB (47155058 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:072bed4182ef5c3b1c1ffe6af04c3f1d1654ff15a8e71de98f9cadd39e2d3d13`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["redis-server"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'trixie' '@1795392000'
# Thu, 26 Nov 2026 21:47:59 GMT
RUN set -eux; 	groupadd -r -g 999 redis; 	useradd -r -g redis -u 999 redis # buildkit
# Thu, 26 Nov 2026 21:48:31 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		tzdata 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 05 Dec 2026 05:45:27 GMT
ENV REDIS_VERSION=8.12.1
# Sat, 05 Dec 2026 05:45:27 GMT
ARG REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.1/redis-full-8.12.1.tar.gz
# Sat, 05 Dec 2026 05:45:27 GMT
ARG REDIS_DOWNLOAD_SHA=452c260bfc94fad3cc7e1fc03205056b7baa3a62b5cc188a12c773475c9f475f
# Sat, 05 Dec 2026 05:45:27 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.1/redis-full-8.12.1.tar.gz REDIS_DOWNLOAD_SHA=452c260bfc94fad3cc7e1fc03205056b7baa3a62b5cc188a12c773475c9f475f
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		wget 		dpkg-dev 		gcc 		g++ 		libc6-dev 		libssl-dev 		libsystemd-dev 		libzstd-dev 		pkg-config 		make; 		arch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	case "$arch" in 		'amd64' | 'arm64') BUILD_WITH_MODULES=yes ;; 		*) echo >&2 "Modules are NOT supported! unsupported architecture: '$arch'"; BUILD_WITH_MODULES=no ;; 	esac; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		echo 'deb http://deb.debian.org/debian trixie-backports main' > /etc/apt/sources.list.d/backports.list; 		apt-get update; 		apt-get install -y --no-install-recommends 			git 			cmake 			python3 			python3-pip 			python3-venv 			python3-dev 			unzip 			rsync 			automake 			autoconf 			libtool 			g++; 		apt-get install -y --no-install-recommends clang-21 lld-21 llvm-21; 		export PATH="/usr/lib/llvm-21/bin:$PATH"; 	fi; 		rm -f /etc/apt/sources.list.d/backports.list; 	rm -rf /var/lib/apt/lists/*; 		wget -O redis.tar.gz "$REDIS_DOWNLOAD_URL"; 	echo "$REDIS_DOWNLOAD_SHA *redis.tar.gz" | sha256sum -c -; 	mkdir -p /usr/src/redis; 	tar -xzf redis.tar.gz -C /usr/src/redis --strip-components=1; 	rm redis.tar.gz; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *1 *,.*[)],$' /usr/src/redis/src/config.c; 	sed -ri 's!^( *createBoolConfig[(]"protected-mode",.*, *)1( *,.*[)],)$!\10\2!' /usr/src/redis/src/config.c; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *0 *,.*[)],$' /usr/src/redis/src/config.c; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	extraJemallocConfigureFlags="--build=$gnuArch"; 	case "${arch##*-}" in 		amd64 | i386 | x32) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=12" ;; 		*) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=16" ;; 	esac; 	extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-hugepage=21"; 	grep -F 'cd jemalloc && ./configure ' /usr/src/redis/deps/Makefile; 	sed -ri 's!cd jemalloc && ./configure !&'"$extraJemallocConfigureFlags"' !' /usr/src/redis/deps/Makefile; 	grep -F "cd jemalloc && ./configure $extraJemallocConfigureFlags " /usr/src/redis/deps/Makefile; 		export BUILD_TLS=yes; 	export BUILD_COMPRESSION=yes; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		export LTO=1; 		make -C /usr/src/redis/modules install-rust INSTALL_RUST_TOOLCHAIN=yes; 		make -C /usr/src/redis -j "$(nproc)" deploy; 		make -C /usr/src/redis/modules uninstall-rust INSTALL_RUST_TOOLCHAIN=yes; 	else 		make -C /usr/src/redis -j "$(nproc)" deploy redis; 	fi; 	rm -r /usr/src/redis; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/cache/debconf/*; 		redis-cli --version; 	redis-server --version # buildkit
# Sat, 05 Dec 2026 05:45:28 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.1/redis-full-8.12.1.tar.gz REDIS_DOWNLOAD_SHA=452c260bfc94fad3cc7e1fc03205056b7baa3a62b5cc188a12c773475c9f475f
RUN mkdir /data && chown redis:redis /data # buildkit
# Sat, 05 Dec 2026 05:45:28 GMT
WORKDIR /data
# Sat, 05 Dec 2026 05:45:28 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Sat, 05 Dec 2026 05:45:28 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Sat, 05 Dec 2026 05:45:28 GMT
EXPOSE map[6379/tcp:{}]
# Sat, 05 Dec 2026 05:45:28 GMT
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
	-	`sha256:5e11111470e0f716351507f04b10a5fa9e90a7282b4963b30e3e422bcc15285f`  
		Last Modified: Sat, 05 Dec 2026 05:47:29 GMT  
		Size: 18.8 MB (18817178 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:686a5464fb74087b61967726335fa4f698ece23d01c9c5640ba589144407a18a`  
		Last Modified: Sat, 05 Dec 2026 05:47:26 GMT  
		Size: 97.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4c8409ba7c7e68aa9dc9bc80ee06ceab9e27917171d3cd46de35634361bca320`  
		Last Modified: Sat, 05 Dec 2026 05:47:26 GMT  
		Size: 2.2 KB (2184 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `redis:8-trixie` - unknown; unknown

```console
$ docker pull redis@sha256:cd7fbc43126a78844ca534f692bb9f3517ed6f3a71f11a5181ba8b05915332ba
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2010202 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:19cefd418f4cfa8b6aca8bc0950aa107cef6a9cd36c62ff9c0b8119dd58b4e2a`

```dockerfile
```

-	Layers:
	-	`sha256:0b57dce93b0f8a6d97d7821b855a0896b4c21be4574db4f046f7abcde71dc2c3`  
		Last Modified: Sat, 05 Dec 2026 05:47:27 GMT  
		Size: 2.0 MB (1979841 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:534f77aaad3143bde9c78bb01a7c43aac814ec776dc7051f3cd8874d0e2e0118`  
		Last Modified: Sat, 05 Dec 2026 05:47:26 GMT  
		Size: 30.4 KB (30361 bytes)  
		MIME: application/vnd.in-toto+json

### `redis:8-trixie` - linux; s390x

```console
$ docker pull redis@sha256:171d49bda1cdd53f1b0ed80015981966df06755cfa4e5d3b3671acda0517fffc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **50.1 MB (50070196 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f92e373913da058b51d8ce71586c1699b5b24a1f097e071a4f90047ea4f5a1f9`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["redis-server"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'trixie' '@1795392000'
# Fri, 04 Dec 2026 20:26:10 GMT
RUN set -eux; 	groupadd -r -g 999 redis; 	useradd -r -g redis -u 999 redis # buildkit
# Fri, 04 Dec 2026 20:26:13 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		tzdata 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 04 Dec 2026 20:28:25 GMT
ENV REDIS_VERSION=8.12.1
# Fri, 04 Dec 2026 20:28:25 GMT
ARG REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.1/redis-full-8.12.1.tar.gz
# Fri, 04 Dec 2026 20:28:25 GMT
ARG REDIS_DOWNLOAD_SHA=452c260bfc94fad3cc7e1fc03205056b7baa3a62b5cc188a12c773475c9f475f
# Fri, 04 Dec 2026 20:28:25 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.1/redis-full-8.12.1.tar.gz REDIS_DOWNLOAD_SHA=452c260bfc94fad3cc7e1fc03205056b7baa3a62b5cc188a12c773475c9f475f
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		wget 		dpkg-dev 		gcc 		g++ 		libc6-dev 		libssl-dev 		libsystemd-dev 		libzstd-dev 		pkg-config 		make; 		arch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	case "$arch" in 		'amd64' | 'arm64') BUILD_WITH_MODULES=yes ;; 		*) echo >&2 "Modules are NOT supported! unsupported architecture: '$arch'"; BUILD_WITH_MODULES=no ;; 	esac; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		echo 'deb http://deb.debian.org/debian trixie-backports main' > /etc/apt/sources.list.d/backports.list; 		apt-get update; 		apt-get install -y --no-install-recommends 			git 			cmake 			python3 			python3-pip 			python3-venv 			python3-dev 			unzip 			rsync 			automake 			autoconf 			libtool 			g++; 		apt-get install -y --no-install-recommends clang-21 lld-21 llvm-21; 		export PATH="/usr/lib/llvm-21/bin:$PATH"; 	fi; 		rm -f /etc/apt/sources.list.d/backports.list; 	rm -rf /var/lib/apt/lists/*; 		wget -O redis.tar.gz "$REDIS_DOWNLOAD_URL"; 	echo "$REDIS_DOWNLOAD_SHA *redis.tar.gz" | sha256sum -c -; 	mkdir -p /usr/src/redis; 	tar -xzf redis.tar.gz -C /usr/src/redis --strip-components=1; 	rm redis.tar.gz; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *1 *,.*[)],$' /usr/src/redis/src/config.c; 	sed -ri 's!^( *createBoolConfig[(]"protected-mode",.*, *)1( *,.*[)],)$!\10\2!' /usr/src/redis/src/config.c; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *0 *,.*[)],$' /usr/src/redis/src/config.c; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	extraJemallocConfigureFlags="--build=$gnuArch"; 	case "${arch##*-}" in 		amd64 | i386 | x32) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=12" ;; 		*) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=16" ;; 	esac; 	extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-hugepage=21"; 	grep -F 'cd jemalloc && ./configure ' /usr/src/redis/deps/Makefile; 	sed -ri 's!cd jemalloc && ./configure !&'"$extraJemallocConfigureFlags"' !' /usr/src/redis/deps/Makefile; 	grep -F "cd jemalloc && ./configure $extraJemallocConfigureFlags " /usr/src/redis/deps/Makefile; 		export BUILD_TLS=yes; 	export BUILD_COMPRESSION=yes; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		export LTO=1; 		make -C /usr/src/redis/modules install-rust INSTALL_RUST_TOOLCHAIN=yes; 		make -C /usr/src/redis -j "$(nproc)" deploy; 		make -C /usr/src/redis/modules uninstall-rust INSTALL_RUST_TOOLCHAIN=yes; 	else 		make -C /usr/src/redis -j "$(nproc)" deploy redis; 	fi; 	rm -r /usr/src/redis; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/cache/debconf/*; 		redis-cli --version; 	redis-server --version # buildkit
# Fri, 04 Dec 2026 20:28:25 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.1/redis-full-8.12.1.tar.gz REDIS_DOWNLOAD_SHA=452c260bfc94fad3cc7e1fc03205056b7baa3a62b5cc188a12c773475c9f475f
RUN mkdir /data && chown redis:redis /data # buildkit
# Fri, 04 Dec 2026 20:28:25 GMT
WORKDIR /data
# Fri, 04 Dec 2026 20:28:25 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 04 Dec 2026 20:28:25 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 04 Dec 2026 20:28:25 GMT
EXPOSE map[6379/tcp:{}]
# Fri, 04 Dec 2026 20:28:25 GMT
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
	-	`sha256:56403ddf69954972ed371a79d310137d9f8504f80b1b81aa59b6774a0c23e200`  
		Last Modified: Fri, 04 Dec 2026 20:28:37 GMT  
		Size: 20.2 MB (20155930 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:90615f895a7e8e7b379631fb4bd6479bcb8e4c673fc85c636fea05ea1eb53614`  
		Last Modified: Fri, 04 Dec 2026 20:28:37 GMT  
		Size: 96.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:00a347ac50d7e02587f0e8856117034989395b771e94e20864ebdb1fcebbbf44`  
		Last Modified: Fri, 04 Dec 2026 20:28:38 GMT  
		Size: 2.2 KB (2185 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `redis:8-trixie` - unknown; unknown

```console
$ docker pull redis@sha256:b5bfe9fa059d6448f0eca4722eb42db49d9c8f0c63afc4fb41f4865aff6af84f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.0 MB (2017637 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f6162e9978b49180b315a8f3723113fa6215a17f44002844593742f4c29cc181`

```dockerfile
```

-	Layers:
	-	`sha256:a81e11bbd2ab7dd094e9c2ae79c8dfe9046fe416196306e2927878ce70d9412f`  
		Last Modified: Fri, 04 Dec 2026 20:28:37 GMT  
		Size: 2.0 MB (1987350 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:13b322c759551302bbc07ae1a62eea57b95c43ba2a3083ccd1a240e480fbf535`  
		Last Modified: Fri, 04 Dec 2026 20:28:37 GMT  
		Size: 30.3 KB (30287 bytes)  
		MIME: application/vnd.in-toto+json
