## `redis:8-alpine3.22`

```console
$ docker pull redis@sha256:0c0e8ac24792a847348f32f0f319315f450ce05b497cc5ca73aaaa60021e3b45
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

### `redis:8-alpine3.22` - linux; amd64

```console
$ docker pull redis@sha256:46459378d7e31040338564b7a9bf56f00744362e65bed3657e044b1d1c7d9515
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **36.6 MB (36639190 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:14bcef5fba23936a5712b8719d31ed2f135ff2a62d7f245a0f223594aa37063e`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["redis-server"]`

```dockerfile
# Thu, 05 Nov 2026 18:01:05 GMT
ADD alpine-minirootfs-3.22.8-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:01:05 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 18:02:33 GMT
RUN set -eux; 	addgroup -S -g 1000 redis; 	adduser -S -G redis -u 999 redis # buildkit
# Tue, 08 Dec 2026 18:02:34 GMT
RUN set -eux; 	apk add --no-cache 		tzdata 		setpriv 	; # buildkit
# Tue, 08 Dec 2026 18:09:44 GMT
ENV REDIS_VERSION=8.4.10
# Tue, 08 Dec 2026 18:09:44 GMT
ARG REDIS_DOWNLOAD_URL=https://github.com/redis/redis/archive/refs/tags/8.4.10.tar.gz
# Tue, 08 Dec 2026 18:09:44 GMT
ARG REDIS_DOWNLOAD_SHA=5ff55aa72db4f0f179c710c5988c0865cb9b15d7053d5209bc9705e5c795e5a7
# Tue, 08 Dec 2026 18:09:44 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/archive/refs/tags/8.4.10.tar.gz REDIS_DOWNLOAD_SHA=5ff55aa72db4f0f179c710c5988c0865cb9b15d7053d5209bc9705e5c795e5a7
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		coreutils 		dpkg-dev dpkg 		gcc 		linux-headers 		make 		musl-dev 		openssl-dev 		g++; 		arch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	case "$arch" in 		'amd64') export BUILD_WITH_MODULES=yes; export INSTALL_RUST_TOOLCHAIN=yes; export DISABLE_WERRORS=yes ;; 		'arm64') export BUILD_WITH_MODULES=yes; export INSTALL_RUST_TOOLCHAIN=yes; export DISABLE_WERRORS=yes ;; 		*) echo >&2 "Modules are NOT supported! unsupported architecture: '$arch'"; export BUILD_WITH_MODULES=no ;; 	esac; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 	apk add --no-cache --virtual .module-build-deps 		autoconf 		automake 		bash 		bsd-compat-headers 		build-base 		cargo 		clang 		clang-static 		clang-libclang 		cmake 		curl 		g++ 		git 		libffi-dev 		libgcc 		libtool 		llvm-dev 		ncurses-dev 		openssh 		openssl  		py-virtualenv 		py3-cryptography 		py3-pip 		py3-virtualenv 		python3 		python3-dev 		rsync 		tar 		unzip 		which 		xsimd 		xz; 	fi; 		pip install -q --upgrade setuptools &&  pip install -q --upgrade pip && PIP_BREAK_SYSTEM_PACKAGES=1 pip install -q addict toml jinja2 ramp-packer ;	wget -O redis.tar.gz "$REDIS_DOWNLOAD_URL"; 	echo "$REDIS_DOWNLOAD_SHA *redis.tar.gz" | sha256sum -c -; 	mkdir -p /usr/src/redis; 	tar -xzf redis.tar.gz -C /usr/src/redis --strip-components=1; 	rm redis.tar.gz; 		grep -E '^ *createBoolConfig[(]"protected-mode",.*, *1 *,.*[)],$' /usr/src/redis/src/config.c; 	sed -ri 's!^( *createBoolConfig[(]"protected-mode",.*, *)1( *,.*[)],)$!\10\2!' /usr/src/redis/src/config.c; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *0 *,.*[)],$' /usr/src/redis/src/config.c; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	extraJemallocConfigureFlags="--build=$gnuArch"; 	dpkgArch="$(dpkg --print-architecture)"; 	case "${dpkgArch##*-}" in 		amd64 | i386 | x32) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=12" ;; 		*) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=16" ;; 	esac; 	extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-hugepage=21"; 	grep -F 'cd jemalloc && ./configure ' /usr/src/redis/deps/Makefile; 	sed -ri 's!cd jemalloc && ./configure !&'"$extraJemallocConfigureFlags"' !' /usr/src/redis/deps/Makefile; 	grep -F "cd jemalloc && ./configure $extraJemallocConfigureFlags " /usr/src/redis/deps/Makefile; 		export RUST_DYN_CRT=1; 	export BUILD_TLS=yes; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		make -C /usr/src/redis/modules/redisjson get_source; 		sed -i 's/^RUST_FLAGS=$/RUST_FLAGS += -C target-feature=-crt-static/' /usr/src/redis/modules/redisjson/src/Makefile ; 		grep -E 'RUST_FLAGS' /usr/src/redis/modules/redisjson/src/Makefile; 	fi; 	make -C /usr/src/redis -j "$(nproc)" all; 	make -C /usr/src/redis install; 	make -C /usr/src/redis distclean; 	rm -r /usr/src/redis; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .redis-rundeps $runDeps; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		apk del --no-network .module-build-deps; 	fi; 	apk del --no-network .build-deps; 	rm -rf ~/.cache ~/.gitconfig; 		redis-cli --version; 	redis-server --version; # buildkit
# Tue, 08 Dec 2026 18:09:44 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/archive/refs/tags/8.4.10.tar.gz REDIS_DOWNLOAD_SHA=5ff55aa72db4f0f179c710c5988c0865cb9b15d7053d5209bc9705e5c795e5a7
RUN mkdir /data && chown redis:redis /data # buildkit
# Tue, 08 Dec 2026 18:09:44 GMT
VOLUME [/data]
# Tue, 08 Dec 2026 18:09:44 GMT
WORKDIR /data
# Tue, 08 Dec 2026 18:09:44 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 18:09:44 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 18:09:44 GMT
EXPOSE map[6379/tcp:{}]
# Tue, 08 Dec 2026 18:09:44 GMT
CMD ["redis-server"]
```

-	Layers:
	-	`sha256:710f3da1112f360bed5d2908205aeee86b9d04ecd471354cf7049a2f0bdb5c72`  
		Last Modified: Thu, 05 Nov 2026 18:01:11 GMT  
		Size: 3.8 MB (3794375 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:13340323f031b2005e7032eb307092b441e0669e091cc1943405cf0eb615de4e`  
		Last Modified: Tue, 08 Dec 2026 18:09:55 GMT  
		Size: 951.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:857d5e2f0a263b00657f1d666769ef26c0978a2551190c6d808716751f61b87d`  
		Last Modified: Tue, 08 Dec 2026 18:09:56 GMT  
		Size: 200.3 KB (200315 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9dee389416ced562e2ac4b0f4bab2bb025fb5d47c0483d18884a81a5ca604c2f`  
		Last Modified: Tue, 08 Dec 2026 18:09:56 GMT  
		Size: 32.6 MB (32641240 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9fd5a0eb8c2069896d6ef468819e0629cc6cb8a5d012810f4339e0e9a03c7148`  
		Last Modified: Tue, 08 Dec 2026 18:09:56 GMT  
		Size: 98.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f3838a16f8eef099eb09a6bffb433988c1ec87125df1399d4a1ecef3919f738e`  
		Last Modified: Tue, 08 Dec 2026 18:09:57 GMT  
		Size: 2.2 KB (2179 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `redis:8-alpine3.22` - unknown; unknown

```console
$ docker pull redis@sha256:c4ee6c4023c1df3ae0aad5fef40d89faf799adc83f546ee313059e580dd2e8aa
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **498.8 KB (498753 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:035a8a0406f0f4ed79c7d3d31fee254ddcd2d6b746f98b7d04b2861997ef455f`

```dockerfile
```

-	Layers:
	-	`sha256:5bded0238679165510e948a0d71f9ea33654b071a0f4e9b030690bdf183056d9`  
		Last Modified: Tue, 08 Dec 2026 18:09:56 GMT  
		Size: 468.4 KB (468355 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c1fc0408e74fcae13499201c022f62a9dced13477505e089617aa95dc356869f`  
		Last Modified: Tue, 08 Dec 2026 18:09:56 GMT  
		Size: 30.4 KB (30398 bytes)  
		MIME: application/vnd.in-toto+json

### `redis:8-alpine3.22` - linux; arm variant v6

```console
$ docker pull redis@sha256:96a6c5f0a508652e02871bb19c47268d6fea8aef123a63bc6f8ae65bfe7dd37f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.5 MB (20453990 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a9548e4414fbd8c5d251aaeb7cb3bfe196f3a8c14dfd1094f377d07cf7b9abe3`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["redis-server"]`

```dockerfile
# Thu, 05 Nov 2026 18:01:04 GMT
ADD alpine-minirootfs-3.22.8-armhf.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:01:04 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 18:06:22 GMT
RUN set -eux; 	addgroup -S -g 1000 redis; 	adduser -S -G redis -u 999 redis # buildkit
# Tue, 08 Dec 2026 18:06:23 GMT
RUN set -eux; 	apk add --no-cache 		tzdata 		setpriv 	; # buildkit
# Tue, 08 Dec 2026 18:07:19 GMT
ENV REDIS_VERSION=8.4.10
# Tue, 08 Dec 2026 18:07:19 GMT
ARG REDIS_DOWNLOAD_URL=https://github.com/redis/redis/archive/refs/tags/8.4.10.tar.gz
# Tue, 08 Dec 2026 18:07:19 GMT
ARG REDIS_DOWNLOAD_SHA=5ff55aa72db4f0f179c710c5988c0865cb9b15d7053d5209bc9705e5c795e5a7
# Tue, 08 Dec 2026 18:07:19 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/archive/refs/tags/8.4.10.tar.gz REDIS_DOWNLOAD_SHA=5ff55aa72db4f0f179c710c5988c0865cb9b15d7053d5209bc9705e5c795e5a7
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		coreutils 		dpkg-dev dpkg 		gcc 		linux-headers 		make 		musl-dev 		openssl-dev 		g++; 		arch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	case "$arch" in 		'amd64') export BUILD_WITH_MODULES=yes; export INSTALL_RUST_TOOLCHAIN=yes; export DISABLE_WERRORS=yes ;; 		'arm64') export BUILD_WITH_MODULES=yes; export INSTALL_RUST_TOOLCHAIN=yes; export DISABLE_WERRORS=yes ;; 		*) echo >&2 "Modules are NOT supported! unsupported architecture: '$arch'"; export BUILD_WITH_MODULES=no ;; 	esac; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 	apk add --no-cache --virtual .module-build-deps 		autoconf 		automake 		bash 		bsd-compat-headers 		build-base 		cargo 		clang 		clang-static 		clang-libclang 		cmake 		curl 		g++ 		git 		libffi-dev 		libgcc 		libtool 		llvm-dev 		ncurses-dev 		openssh 		openssl  		py-virtualenv 		py3-cryptography 		py3-pip 		py3-virtualenv 		python3 		python3-dev 		rsync 		tar 		unzip 		which 		xsimd 		xz; 	fi; 		pip install -q --upgrade setuptools &&  pip install -q --upgrade pip && PIP_BREAK_SYSTEM_PACKAGES=1 pip install -q addict toml jinja2 ramp-packer ;	wget -O redis.tar.gz "$REDIS_DOWNLOAD_URL"; 	echo "$REDIS_DOWNLOAD_SHA *redis.tar.gz" | sha256sum -c -; 	mkdir -p /usr/src/redis; 	tar -xzf redis.tar.gz -C /usr/src/redis --strip-components=1; 	rm redis.tar.gz; 		grep -E '^ *createBoolConfig[(]"protected-mode",.*, *1 *,.*[)],$' /usr/src/redis/src/config.c; 	sed -ri 's!^( *createBoolConfig[(]"protected-mode",.*, *)1( *,.*[)],)$!\10\2!' /usr/src/redis/src/config.c; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *0 *,.*[)],$' /usr/src/redis/src/config.c; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	extraJemallocConfigureFlags="--build=$gnuArch"; 	dpkgArch="$(dpkg --print-architecture)"; 	case "${dpkgArch##*-}" in 		amd64 | i386 | x32) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=12" ;; 		*) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=16" ;; 	esac; 	extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-hugepage=21"; 	grep -F 'cd jemalloc && ./configure ' /usr/src/redis/deps/Makefile; 	sed -ri 's!cd jemalloc && ./configure !&'"$extraJemallocConfigureFlags"' !' /usr/src/redis/deps/Makefile; 	grep -F "cd jemalloc && ./configure $extraJemallocConfigureFlags " /usr/src/redis/deps/Makefile; 		export RUST_DYN_CRT=1; 	export BUILD_TLS=yes; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		make -C /usr/src/redis/modules/redisjson get_source; 		sed -i 's/^RUST_FLAGS=$/RUST_FLAGS += -C target-feature=-crt-static/' /usr/src/redis/modules/redisjson/src/Makefile ; 		grep -E 'RUST_FLAGS' /usr/src/redis/modules/redisjson/src/Makefile; 	fi; 	make -C /usr/src/redis -j "$(nproc)" all; 	make -C /usr/src/redis install; 	make -C /usr/src/redis distclean; 	rm -r /usr/src/redis; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .redis-rundeps $runDeps; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		apk del --no-network .module-build-deps; 	fi; 	apk del --no-network .build-deps; 	rm -rf ~/.cache ~/.gitconfig; 		redis-cli --version; 	redis-server --version; # buildkit
# Tue, 08 Dec 2026 18:07:19 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/archive/refs/tags/8.4.10.tar.gz REDIS_DOWNLOAD_SHA=5ff55aa72db4f0f179c710c5988c0865cb9b15d7053d5209bc9705e5c795e5a7
RUN mkdir /data && chown redis:redis /data # buildkit
# Tue, 08 Dec 2026 18:07:19 GMT
VOLUME [/data]
# Tue, 08 Dec 2026 18:07:19 GMT
WORKDIR /data
# Tue, 08 Dec 2026 18:07:19 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 18:07:19 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 18:07:19 GMT
EXPOSE map[6379/tcp:{}]
# Tue, 08 Dec 2026 18:07:19 GMT
CMD ["redis-server"]
```

-	Layers:
	-	`sha256:96eaaef38ddb1a93e79eca26be3ef5d90b755c3c38dedda34d5ad3e46fb46a0e`  
		Last Modified: Thu, 05 Nov 2026 18:01:08 GMT  
		Size: 3.5 MB (3501535 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ec225d0de583c1d82b6433b7012c885be5d7f8d91cb628c78ffd3d2a25c1d81b`  
		Last Modified: Tue, 08 Dec 2026 18:07:25 GMT  
		Size: 949.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:637732f49a171ab1a976e858013888ea7c5bb89d5bf0b0b1db3af4a9682fc6d9`  
		Last Modified: Tue, 08 Dec 2026 18:07:25 GMT  
		Size: 200.5 KB (200532 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8a6bcb28014bbcdda50fd63be16e2490a84ce95391693efa7eb5e0fe8a4bb659`  
		Last Modified: Tue, 08 Dec 2026 18:07:25 GMT  
		Size: 16.7 MB (16748655 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7ff58d791e525a7dfd9c637d51ffcfc9ab196724c3cdc94fb52c264d8ec6516c`  
		Last Modified: Tue, 08 Dec 2026 18:07:25 GMT  
		Size: 101.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e573c01331d603956919fd8d8497d98c2991baa8fae11c84cc5a5ee60916f644`  
		Last Modified: Tue, 08 Dec 2026 18:07:26 GMT  
		Size: 2.2 KB (2186 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `redis:8-alpine3.22` - unknown; unknown

```console
$ docker pull redis@sha256:feea49d0d80fe2fdd417d2287bbcbffe84e125355daf77f4b8ed73365119948f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **30.3 KB (30320 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:77524c1316b88f3fe26e2a7ea315e31e4b35d568090d1d5241a1a951049af587`

```dockerfile
```

-	Layers:
	-	`sha256:16b97b434387316a85912b005b6db0f8640e41bc1b1edaa452ba19b3f28d2213`  
		Last Modified: Tue, 08 Dec 2026 18:07:25 GMT  
		Size: 30.3 KB (30320 bytes)  
		MIME: application/vnd.in-toto+json

### `redis:8-alpine3.22` - linux; arm variant v7

```console
$ docker pull redis@sha256:e9c4c8f1891330d899df9a1debbfe3872c9e57207a8facf43d1c2e6ed1cfe21c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **19.8 MB (19775091 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c6ba2655457427521c0679681517691a1eebd7e2f3d4b57f78df62e6556e504a`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["redis-server"]`

```dockerfile
# Thu, 05 Nov 2026 18:01:32 GMT
ADD alpine-minirootfs-3.22.8-armv7.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:01:32 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 18:07:09 GMT
RUN set -eux; 	addgroup -S -g 1000 redis; 	adduser -S -G redis -u 999 redis # buildkit
# Tue, 08 Dec 2026 18:07:10 GMT
RUN set -eux; 	apk add --no-cache 		tzdata 		setpriv 	; # buildkit
# Tue, 08 Dec 2026 18:08:05 GMT
ENV REDIS_VERSION=8.4.10
# Tue, 08 Dec 2026 18:08:05 GMT
ARG REDIS_DOWNLOAD_URL=https://github.com/redis/redis/archive/refs/tags/8.4.10.tar.gz
# Tue, 08 Dec 2026 18:08:05 GMT
ARG REDIS_DOWNLOAD_SHA=5ff55aa72db4f0f179c710c5988c0865cb9b15d7053d5209bc9705e5c795e5a7
# Tue, 08 Dec 2026 18:08:05 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/archive/refs/tags/8.4.10.tar.gz REDIS_DOWNLOAD_SHA=5ff55aa72db4f0f179c710c5988c0865cb9b15d7053d5209bc9705e5c795e5a7
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		coreutils 		dpkg-dev dpkg 		gcc 		linux-headers 		make 		musl-dev 		openssl-dev 		g++; 		arch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	case "$arch" in 		'amd64') export BUILD_WITH_MODULES=yes; export INSTALL_RUST_TOOLCHAIN=yes; export DISABLE_WERRORS=yes ;; 		'arm64') export BUILD_WITH_MODULES=yes; export INSTALL_RUST_TOOLCHAIN=yes; export DISABLE_WERRORS=yes ;; 		*) echo >&2 "Modules are NOT supported! unsupported architecture: '$arch'"; export BUILD_WITH_MODULES=no ;; 	esac; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 	apk add --no-cache --virtual .module-build-deps 		autoconf 		automake 		bash 		bsd-compat-headers 		build-base 		cargo 		clang 		clang-static 		clang-libclang 		cmake 		curl 		g++ 		git 		libffi-dev 		libgcc 		libtool 		llvm-dev 		ncurses-dev 		openssh 		openssl  		py-virtualenv 		py3-cryptography 		py3-pip 		py3-virtualenv 		python3 		python3-dev 		rsync 		tar 		unzip 		which 		xsimd 		xz; 	fi; 		pip install -q --upgrade setuptools &&  pip install -q --upgrade pip && PIP_BREAK_SYSTEM_PACKAGES=1 pip install -q addict toml jinja2 ramp-packer ;	wget -O redis.tar.gz "$REDIS_DOWNLOAD_URL"; 	echo "$REDIS_DOWNLOAD_SHA *redis.tar.gz" | sha256sum -c -; 	mkdir -p /usr/src/redis; 	tar -xzf redis.tar.gz -C /usr/src/redis --strip-components=1; 	rm redis.tar.gz; 		grep -E '^ *createBoolConfig[(]"protected-mode",.*, *1 *,.*[)],$' /usr/src/redis/src/config.c; 	sed -ri 's!^( *createBoolConfig[(]"protected-mode",.*, *)1( *,.*[)],)$!\10\2!' /usr/src/redis/src/config.c; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *0 *,.*[)],$' /usr/src/redis/src/config.c; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	extraJemallocConfigureFlags="--build=$gnuArch"; 	dpkgArch="$(dpkg --print-architecture)"; 	case "${dpkgArch##*-}" in 		amd64 | i386 | x32) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=12" ;; 		*) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=16" ;; 	esac; 	extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-hugepage=21"; 	grep -F 'cd jemalloc && ./configure ' /usr/src/redis/deps/Makefile; 	sed -ri 's!cd jemalloc && ./configure !&'"$extraJemallocConfigureFlags"' !' /usr/src/redis/deps/Makefile; 	grep -F "cd jemalloc && ./configure $extraJemallocConfigureFlags " /usr/src/redis/deps/Makefile; 		export RUST_DYN_CRT=1; 	export BUILD_TLS=yes; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		make -C /usr/src/redis/modules/redisjson get_source; 		sed -i 's/^RUST_FLAGS=$/RUST_FLAGS += -C target-feature=-crt-static/' /usr/src/redis/modules/redisjson/src/Makefile ; 		grep -E 'RUST_FLAGS' /usr/src/redis/modules/redisjson/src/Makefile; 	fi; 	make -C /usr/src/redis -j "$(nproc)" all; 	make -C /usr/src/redis install; 	make -C /usr/src/redis distclean; 	rm -r /usr/src/redis; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .redis-rundeps $runDeps; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		apk del --no-network .module-build-deps; 	fi; 	apk del --no-network .build-deps; 	rm -rf ~/.cache ~/.gitconfig; 		redis-cli --version; 	redis-server --version; # buildkit
# Tue, 08 Dec 2026 18:08:05 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/archive/refs/tags/8.4.10.tar.gz REDIS_DOWNLOAD_SHA=5ff55aa72db4f0f179c710c5988c0865cb9b15d7053d5209bc9705e5c795e5a7
RUN mkdir /data && chown redis:redis /data # buildkit
# Tue, 08 Dec 2026 18:08:05 GMT
VOLUME [/data]
# Tue, 08 Dec 2026 18:08:05 GMT
WORKDIR /data
# Tue, 08 Dec 2026 18:08:05 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 18:08:05 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 18:08:05 GMT
EXPOSE map[6379/tcp:{}]
# Tue, 08 Dec 2026 18:08:05 GMT
CMD ["redis-server"]
```

-	Layers:
	-	`sha256:44a8751e514f2fcb6fe0f5fdecbdf4cdd18e91b3d60788b6589631fbd93720ea`  
		Last Modified: Thu, 05 Nov 2026 18:01:37 GMT  
		Size: 3.2 MB (3215469 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fa95f542490fcdeb60384e296aa1841016630d04ce02a2166c8f1cca6b702dc0`  
		Last Modified: Tue, 08 Dec 2026 18:08:11 GMT  
		Size: 951.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0842680bcad4b32da1a7cf77fda1de5adb0b892f46acf108f4532e948b6f34c2`  
		Last Modified: Tue, 08 Dec 2026 18:08:11 GMT  
		Size: 198.8 KB (198791 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:94cbb65c221e619432d59b7922af28702d8d42c5c71af57db5f4113e64e090c6`  
		Last Modified: Tue, 08 Dec 2026 18:08:12 GMT  
		Size: 16.4 MB (16357562 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6f53288bc7ab666d34cc55b1ea35897761a01b9cc875b02012d2c262acf2d2dd`  
		Last Modified: Tue, 08 Dec 2026 18:08:11 GMT  
		Size: 100.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c5baa2b9dda6e3da54a65733fbef3357cb603bea501e554473d0f7910c6f530b`  
		Last Modified: Tue, 08 Dec 2026 18:08:12 GMT  
		Size: 2.2 KB (2186 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `redis:8-alpine3.22` - unknown; unknown

```console
$ docker pull redis@sha256:4fdab5a91312a5c770c0ee1952a29e6996a0314c6a4eafc5f55216da3283c268
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **498.9 KB (498949 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d557fbc3f7e32ae4027c03706a499923002054121a02effc8d3a5b322e144624`

```dockerfile
```

-	Layers:
	-	`sha256:e88a76b1e0c9216d79bf6397ae74b9e89e49c2ba1bac4e2912519bf96fb1bc9c`  
		Last Modified: Tue, 08 Dec 2026 18:08:11 GMT  
		Size: 468.4 KB (468413 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:595b70902f1ee483d02aeeb898cae389db5a2ecf6f0cdd425a8fec073b73f32e`  
		Last Modified: Tue, 08 Dec 2026 18:08:11 GMT  
		Size: 30.5 KB (30536 bytes)  
		MIME: application/vnd.in-toto+json

### `redis:8-alpine3.22` - linux; arm64 variant v8

```console
$ docker pull redis@sha256:afb194d296bdbf1454ec26ac3d781841422056d3c61c6408807e0c8148b29c6a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **36.8 MB (36769264 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1b8b42957eb13fdce89bc5456409ad595d363e4a3817790480c0fda62e9c3902`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["redis-server"]`

```dockerfile
# Thu, 05 Nov 2026 18:01:07 GMT
ADD alpine-minirootfs-3.22.8-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:01:07 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 18:02:27 GMT
RUN set -eux; 	addgroup -S -g 1000 redis; 	adduser -S -G redis -u 999 redis # buildkit
# Tue, 08 Dec 2026 18:02:28 GMT
RUN set -eux; 	apk add --no-cache 		tzdata 		setpriv 	; # buildkit
# Tue, 08 Dec 2026 18:09:12 GMT
ENV REDIS_VERSION=8.4.10
# Tue, 08 Dec 2026 18:09:12 GMT
ARG REDIS_DOWNLOAD_URL=https://github.com/redis/redis/archive/refs/tags/8.4.10.tar.gz
# Tue, 08 Dec 2026 18:09:12 GMT
ARG REDIS_DOWNLOAD_SHA=5ff55aa72db4f0f179c710c5988c0865cb9b15d7053d5209bc9705e5c795e5a7
# Tue, 08 Dec 2026 18:09:12 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/archive/refs/tags/8.4.10.tar.gz REDIS_DOWNLOAD_SHA=5ff55aa72db4f0f179c710c5988c0865cb9b15d7053d5209bc9705e5c795e5a7
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		coreutils 		dpkg-dev dpkg 		gcc 		linux-headers 		make 		musl-dev 		openssl-dev 		g++; 		arch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	case "$arch" in 		'amd64') export BUILD_WITH_MODULES=yes; export INSTALL_RUST_TOOLCHAIN=yes; export DISABLE_WERRORS=yes ;; 		'arm64') export BUILD_WITH_MODULES=yes; export INSTALL_RUST_TOOLCHAIN=yes; export DISABLE_WERRORS=yes ;; 		*) echo >&2 "Modules are NOT supported! unsupported architecture: '$arch'"; export BUILD_WITH_MODULES=no ;; 	esac; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 	apk add --no-cache --virtual .module-build-deps 		autoconf 		automake 		bash 		bsd-compat-headers 		build-base 		cargo 		clang 		clang-static 		clang-libclang 		cmake 		curl 		g++ 		git 		libffi-dev 		libgcc 		libtool 		llvm-dev 		ncurses-dev 		openssh 		openssl  		py-virtualenv 		py3-cryptography 		py3-pip 		py3-virtualenv 		python3 		python3-dev 		rsync 		tar 		unzip 		which 		xsimd 		xz; 	fi; 		pip install -q --upgrade setuptools &&  pip install -q --upgrade pip && PIP_BREAK_SYSTEM_PACKAGES=1 pip install -q addict toml jinja2 ramp-packer ;	wget -O redis.tar.gz "$REDIS_DOWNLOAD_URL"; 	echo "$REDIS_DOWNLOAD_SHA *redis.tar.gz" | sha256sum -c -; 	mkdir -p /usr/src/redis; 	tar -xzf redis.tar.gz -C /usr/src/redis --strip-components=1; 	rm redis.tar.gz; 		grep -E '^ *createBoolConfig[(]"protected-mode",.*, *1 *,.*[)],$' /usr/src/redis/src/config.c; 	sed -ri 's!^( *createBoolConfig[(]"protected-mode",.*, *)1( *,.*[)],)$!\10\2!' /usr/src/redis/src/config.c; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *0 *,.*[)],$' /usr/src/redis/src/config.c; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	extraJemallocConfigureFlags="--build=$gnuArch"; 	dpkgArch="$(dpkg --print-architecture)"; 	case "${dpkgArch##*-}" in 		amd64 | i386 | x32) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=12" ;; 		*) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=16" ;; 	esac; 	extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-hugepage=21"; 	grep -F 'cd jemalloc && ./configure ' /usr/src/redis/deps/Makefile; 	sed -ri 's!cd jemalloc && ./configure !&'"$extraJemallocConfigureFlags"' !' /usr/src/redis/deps/Makefile; 	grep -F "cd jemalloc && ./configure $extraJemallocConfigureFlags " /usr/src/redis/deps/Makefile; 		export RUST_DYN_CRT=1; 	export BUILD_TLS=yes; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		make -C /usr/src/redis/modules/redisjson get_source; 		sed -i 's/^RUST_FLAGS=$/RUST_FLAGS += -C target-feature=-crt-static/' /usr/src/redis/modules/redisjson/src/Makefile ; 		grep -E 'RUST_FLAGS' /usr/src/redis/modules/redisjson/src/Makefile; 	fi; 	make -C /usr/src/redis -j "$(nproc)" all; 	make -C /usr/src/redis install; 	make -C /usr/src/redis distclean; 	rm -r /usr/src/redis; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .redis-rundeps $runDeps; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		apk del --no-network .module-build-deps; 	fi; 	apk del --no-network .build-deps; 	rm -rf ~/.cache ~/.gitconfig; 		redis-cli --version; 	redis-server --version; # buildkit
# Tue, 08 Dec 2026 18:09:12 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/archive/refs/tags/8.4.10.tar.gz REDIS_DOWNLOAD_SHA=5ff55aa72db4f0f179c710c5988c0865cb9b15d7053d5209bc9705e5c795e5a7
RUN mkdir /data && chown redis:redis /data # buildkit
# Tue, 08 Dec 2026 18:09:12 GMT
VOLUME [/data]
# Tue, 08 Dec 2026 18:09:12 GMT
WORKDIR /data
# Tue, 08 Dec 2026 18:09:13 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 18:09:13 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 18:09:13 GMT
EXPOSE map[6379/tcp:{}]
# Tue, 08 Dec 2026 18:09:13 GMT
CMD ["redis-server"]
```

-	Layers:
	-	`sha256:fea5b91588ca539ff8a89d7d5df6c6d65d6ab7bd89145ba57f32c302cf02ffbe`  
		Last Modified: Thu, 05 Nov 2026 18:01:13 GMT  
		Size: 4.1 MB (4127385 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:39fd4024ef55fc7a7f357ed535e5702af84727619ad37319a809679a00d6c1aa`  
		Last Modified: Tue, 08 Dec 2026 18:09:22 GMT  
		Size: 950.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a679447e292b217a799f2543264029df52a70e05c8321f09cd77b959602ac3b8`  
		Last Modified: Tue, 08 Dec 2026 18:09:22 GMT  
		Size: 202.1 KB (202103 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f5d12e2bb85543853a9a3d6ac5defa65f8d67645ad9cecf834a937e7c9f0d50a`  
		Last Modified: Tue, 08 Dec 2026 18:09:23 GMT  
		Size: 32.4 MB (32436517 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:511c9efa895c99f85eaf18bcbd6072102ecf850d4f62a4b0aa0c3f03f7792ba8`  
		Last Modified: Tue, 08 Dec 2026 18:09:22 GMT  
		Size: 99.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5d930cedfddc8873d127c801a68ca871e9b6614f8eb6f3309392897bb285a01d`  
		Last Modified: Tue, 08 Dec 2026 18:09:23 GMT  
		Size: 2.2 KB (2178 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `redis:8-alpine3.22` - unknown; unknown

```console
$ docker pull redis@sha256:01745ea062cb8a828dcddf44f4ffeb7140f8f440f2af283d936400782794640f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **499.0 KB (499006 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:73577832b26488925585156b0962da0846102102efd3edb496d533ce9757a86a`

```dockerfile
```

-	Layers:
	-	`sha256:31c9a58844ed371c8be8129f8717b696e679a08cb043b8fe6d56fe440d8f3d07`  
		Last Modified: Tue, 08 Dec 2026 18:09:22 GMT  
		Size: 468.4 KB (468435 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:366446a3f29b5e79db8358ef5bf092ab42acd77325d0e85d6ebbd39ef315b345`  
		Last Modified: Tue, 08 Dec 2026 18:09:22 GMT  
		Size: 30.6 KB (30571 bytes)  
		MIME: application/vnd.in-toto+json

### `redis:8-alpine3.22` - linux; 386

```console
$ docker pull redis@sha256:d7e942c13afa5be0a1e655a4dae1e7f70b5694f0c0586810aef0b3fb20eeea74
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.5 MB (20498085 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a53a72b25ba91ccfe0abf26af9b6b9b00d186358500efd3fcc0363d6116d2093`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["redis-server"]`

```dockerfile
# Thu, 05 Nov 2026 18:01:25 GMT
ADD alpine-minirootfs-3.22.8-x86.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:01:25 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 18:05:03 GMT
RUN set -eux; 	addgroup -S -g 1000 redis; 	adduser -S -G redis -u 999 redis # buildkit
# Tue, 08 Dec 2026 18:05:05 GMT
RUN set -eux; 	apk add --no-cache 		tzdata 		setpriv 	; # buildkit
# Tue, 08 Dec 2026 18:06:00 GMT
ENV REDIS_VERSION=8.4.10
# Tue, 08 Dec 2026 18:06:00 GMT
ARG REDIS_DOWNLOAD_URL=https://github.com/redis/redis/archive/refs/tags/8.4.10.tar.gz
# Tue, 08 Dec 2026 18:06:00 GMT
ARG REDIS_DOWNLOAD_SHA=5ff55aa72db4f0f179c710c5988c0865cb9b15d7053d5209bc9705e5c795e5a7
# Tue, 08 Dec 2026 18:06:00 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/archive/refs/tags/8.4.10.tar.gz REDIS_DOWNLOAD_SHA=5ff55aa72db4f0f179c710c5988c0865cb9b15d7053d5209bc9705e5c795e5a7
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		coreutils 		dpkg-dev dpkg 		gcc 		linux-headers 		make 		musl-dev 		openssl-dev 		g++; 		arch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	case "$arch" in 		'amd64') export BUILD_WITH_MODULES=yes; export INSTALL_RUST_TOOLCHAIN=yes; export DISABLE_WERRORS=yes ;; 		'arm64') export BUILD_WITH_MODULES=yes; export INSTALL_RUST_TOOLCHAIN=yes; export DISABLE_WERRORS=yes ;; 		*) echo >&2 "Modules are NOT supported! unsupported architecture: '$arch'"; export BUILD_WITH_MODULES=no ;; 	esac; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 	apk add --no-cache --virtual .module-build-deps 		autoconf 		automake 		bash 		bsd-compat-headers 		build-base 		cargo 		clang 		clang-static 		clang-libclang 		cmake 		curl 		g++ 		git 		libffi-dev 		libgcc 		libtool 		llvm-dev 		ncurses-dev 		openssh 		openssl  		py-virtualenv 		py3-cryptography 		py3-pip 		py3-virtualenv 		python3 		python3-dev 		rsync 		tar 		unzip 		which 		xsimd 		xz; 	fi; 		pip install -q --upgrade setuptools &&  pip install -q --upgrade pip && PIP_BREAK_SYSTEM_PACKAGES=1 pip install -q addict toml jinja2 ramp-packer ;	wget -O redis.tar.gz "$REDIS_DOWNLOAD_URL"; 	echo "$REDIS_DOWNLOAD_SHA *redis.tar.gz" | sha256sum -c -; 	mkdir -p /usr/src/redis; 	tar -xzf redis.tar.gz -C /usr/src/redis --strip-components=1; 	rm redis.tar.gz; 		grep -E '^ *createBoolConfig[(]"protected-mode",.*, *1 *,.*[)],$' /usr/src/redis/src/config.c; 	sed -ri 's!^( *createBoolConfig[(]"protected-mode",.*, *)1( *,.*[)],)$!\10\2!' /usr/src/redis/src/config.c; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *0 *,.*[)],$' /usr/src/redis/src/config.c; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	extraJemallocConfigureFlags="--build=$gnuArch"; 	dpkgArch="$(dpkg --print-architecture)"; 	case "${dpkgArch##*-}" in 		amd64 | i386 | x32) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=12" ;; 		*) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=16" ;; 	esac; 	extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-hugepage=21"; 	grep -F 'cd jemalloc && ./configure ' /usr/src/redis/deps/Makefile; 	sed -ri 's!cd jemalloc && ./configure !&'"$extraJemallocConfigureFlags"' !' /usr/src/redis/deps/Makefile; 	grep -F "cd jemalloc && ./configure $extraJemallocConfigureFlags " /usr/src/redis/deps/Makefile; 		export RUST_DYN_CRT=1; 	export BUILD_TLS=yes; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		make -C /usr/src/redis/modules/redisjson get_source; 		sed -i 's/^RUST_FLAGS=$/RUST_FLAGS += -C target-feature=-crt-static/' /usr/src/redis/modules/redisjson/src/Makefile ; 		grep -E 'RUST_FLAGS' /usr/src/redis/modules/redisjson/src/Makefile; 	fi; 	make -C /usr/src/redis -j "$(nproc)" all; 	make -C /usr/src/redis install; 	make -C /usr/src/redis distclean; 	rm -r /usr/src/redis; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .redis-rundeps $runDeps; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		apk del --no-network .module-build-deps; 	fi; 	apk del --no-network .build-deps; 	rm -rf ~/.cache ~/.gitconfig; 		redis-cli --version; 	redis-server --version; # buildkit
# Tue, 08 Dec 2026 18:06:00 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/archive/refs/tags/8.4.10.tar.gz REDIS_DOWNLOAD_SHA=5ff55aa72db4f0f179c710c5988c0865cb9b15d7053d5209bc9705e5c795e5a7
RUN mkdir /data && chown redis:redis /data # buildkit
# Tue, 08 Dec 2026 18:06:00 GMT
VOLUME [/data]
# Tue, 08 Dec 2026 18:06:00 GMT
WORKDIR /data
# Tue, 08 Dec 2026 18:06:00 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 18:06:00 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 18:06:00 GMT
EXPOSE map[6379/tcp:{}]
# Tue, 08 Dec 2026 18:06:00 GMT
CMD ["redis-server"]
```

-	Layers:
	-	`sha256:5fd039ef8ccef5ed7275f159020694fbd23bd01317ed3a82428afbe0712175c8`  
		Last Modified: Thu, 05 Nov 2026 18:01:31 GMT  
		Size: 3.6 MB (3613476 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:61f47eb008e51cfbc8c2ed240072f587b1a4ef406c39955cfec913ab626c7281`  
		Last Modified: Tue, 08 Dec 2026 18:06:07 GMT  
		Size: 951.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2150f71c76911cf8b999fbda5df14afab764f4361f892a3fc1bdbeceaf984395`  
		Last Modified: Tue, 08 Dec 2026 18:06:07 GMT  
		Size: 200.7 KB (200711 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1f1a07979d0922c962a7891eb588f9d0f4c5bce4054028ea9203daf01691e7ce`  
		Last Modified: Tue, 08 Dec 2026 18:06:07 GMT  
		Size: 16.7 MB (16680633 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c7f9c371c02535bccc1ef89c0d5b21e71b3e3d11931ff963757404767d874732`  
		Last Modified: Tue, 08 Dec 2026 18:06:07 GMT  
		Size: 99.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c0939e4ce3f1d44351ef041e3b83e12495f1ce01d8a0843963a81004acd5e04c`  
		Last Modified: Tue, 08 Dec 2026 18:06:08 GMT  
		Size: 2.2 KB (2183 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `redis:8-alpine3.22` - unknown; unknown

```console
$ docker pull redis@sha256:f67938a0abc189a72e3d58c31bbe92456326ecd5d68eb00694dd0b0b5681abd4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **498.7 KB (498676 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:62e82056d9be418071b060e5da571c992a97a166864799e43f100aca9166be50`

```dockerfile
```

-	Layers:
	-	`sha256:3f77ec7567669067401ffb52b8769607c0a4e9cf62fdc054848fceafabe4b21a`  
		Last Modified: Tue, 08 Dec 2026 18:06:07 GMT  
		Size: 468.3 KB (468326 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5927acad8b33b79c301de7e106f96adced27fde127fa48b19ec6fd1b5b97c64e`  
		Last Modified: Tue, 08 Dec 2026 18:06:07 GMT  
		Size: 30.4 KB (30350 bytes)  
		MIME: application/vnd.in-toto+json

### `redis:8-alpine3.22` - linux; ppc64le

```console
$ docker pull redis@sha256:f73f9ed219e6e6ca150bf47f95550441e61f49da2e45dc84d3a13ff8bd5af159
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **21.9 MB (21902614 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8ce88a95e25872ff592fcb4d58d7356b094988b17397923d804cff50d939c185`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["redis-server"]`

```dockerfile
# Thu, 05 Nov 2026 20:44:11 GMT
ADD alpine-minirootfs-3.22.8-ppc64le.tar.gz / # buildkit
# Thu, 05 Nov 2026 20:44:11 GMT
CMD ["/bin/sh"]
# Fri, 04 Dec 2026 20:37:07 GMT
RUN set -eux; 	addgroup -S -g 1000 redis; 	adduser -S -G redis -u 999 redis # buildkit
# Fri, 04 Dec 2026 20:37:09 GMT
RUN set -eux; 	apk add --no-cache 		tzdata 		setpriv 	; # buildkit
# Tue, 08 Dec 2026 18:21:33 GMT
ENV REDIS_VERSION=8.4.10
# Tue, 08 Dec 2026 18:21:33 GMT
ARG REDIS_DOWNLOAD_URL=https://github.com/redis/redis/archive/refs/tags/8.4.10.tar.gz
# Tue, 08 Dec 2026 18:21:33 GMT
ARG REDIS_DOWNLOAD_SHA=5ff55aa72db4f0f179c710c5988c0865cb9b15d7053d5209bc9705e5c795e5a7
# Tue, 08 Dec 2026 18:21:33 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/archive/refs/tags/8.4.10.tar.gz REDIS_DOWNLOAD_SHA=5ff55aa72db4f0f179c710c5988c0865cb9b15d7053d5209bc9705e5c795e5a7
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		coreutils 		dpkg-dev dpkg 		gcc 		linux-headers 		make 		musl-dev 		openssl-dev 		g++; 		arch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	case "$arch" in 		'amd64') export BUILD_WITH_MODULES=yes; export INSTALL_RUST_TOOLCHAIN=yes; export DISABLE_WERRORS=yes ;; 		'arm64') export BUILD_WITH_MODULES=yes; export INSTALL_RUST_TOOLCHAIN=yes; export DISABLE_WERRORS=yes ;; 		*) echo >&2 "Modules are NOT supported! unsupported architecture: '$arch'"; export BUILD_WITH_MODULES=no ;; 	esac; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 	apk add --no-cache --virtual .module-build-deps 		autoconf 		automake 		bash 		bsd-compat-headers 		build-base 		cargo 		clang 		clang-static 		clang-libclang 		cmake 		curl 		g++ 		git 		libffi-dev 		libgcc 		libtool 		llvm-dev 		ncurses-dev 		openssh 		openssl  		py-virtualenv 		py3-cryptography 		py3-pip 		py3-virtualenv 		python3 		python3-dev 		rsync 		tar 		unzip 		which 		xsimd 		xz; 	fi; 		pip install -q --upgrade setuptools &&  pip install -q --upgrade pip && PIP_BREAK_SYSTEM_PACKAGES=1 pip install -q addict toml jinja2 ramp-packer ;	wget -O redis.tar.gz "$REDIS_DOWNLOAD_URL"; 	echo "$REDIS_DOWNLOAD_SHA *redis.tar.gz" | sha256sum -c -; 	mkdir -p /usr/src/redis; 	tar -xzf redis.tar.gz -C /usr/src/redis --strip-components=1; 	rm redis.tar.gz; 		grep -E '^ *createBoolConfig[(]"protected-mode",.*, *1 *,.*[)],$' /usr/src/redis/src/config.c; 	sed -ri 's!^( *createBoolConfig[(]"protected-mode",.*, *)1( *,.*[)],)$!\10\2!' /usr/src/redis/src/config.c; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *0 *,.*[)],$' /usr/src/redis/src/config.c; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	extraJemallocConfigureFlags="--build=$gnuArch"; 	dpkgArch="$(dpkg --print-architecture)"; 	case "${dpkgArch##*-}" in 		amd64 | i386 | x32) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=12" ;; 		*) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=16" ;; 	esac; 	extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-hugepage=21"; 	grep -F 'cd jemalloc && ./configure ' /usr/src/redis/deps/Makefile; 	sed -ri 's!cd jemalloc && ./configure !&'"$extraJemallocConfigureFlags"' !' /usr/src/redis/deps/Makefile; 	grep -F "cd jemalloc && ./configure $extraJemallocConfigureFlags " /usr/src/redis/deps/Makefile; 		export RUST_DYN_CRT=1; 	export BUILD_TLS=yes; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		make -C /usr/src/redis/modules/redisjson get_source; 		sed -i 's/^RUST_FLAGS=$/RUST_FLAGS += -C target-feature=-crt-static/' /usr/src/redis/modules/redisjson/src/Makefile ; 		grep -E 'RUST_FLAGS' /usr/src/redis/modules/redisjson/src/Makefile; 	fi; 	make -C /usr/src/redis -j "$(nproc)" all; 	make -C /usr/src/redis install; 	make -C /usr/src/redis distclean; 	rm -r /usr/src/redis; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .redis-rundeps $runDeps; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		apk del --no-network .module-build-deps; 	fi; 	apk del --no-network .build-deps; 	rm -rf ~/.cache ~/.gitconfig; 		redis-cli --version; 	redis-server --version; # buildkit
# Tue, 08 Dec 2026 18:21:34 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/archive/refs/tags/8.4.10.tar.gz REDIS_DOWNLOAD_SHA=5ff55aa72db4f0f179c710c5988c0865cb9b15d7053d5209bc9705e5c795e5a7
RUN mkdir /data && chown redis:redis /data # buildkit
# Tue, 08 Dec 2026 18:21:34 GMT
VOLUME [/data]
# Tue, 08 Dec 2026 18:21:34 GMT
WORKDIR /data
# Tue, 08 Dec 2026 18:21:35 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 18:21:35 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 18:21:35 GMT
EXPOSE map[6379/tcp:{}]
# Tue, 08 Dec 2026 18:21:35 GMT
CMD ["redis-server"]
```

-	Layers:
	-	`sha256:4be1a473c77a45524d8389eeb78602a090c801a1ec4c4187ac5060cd906c4712`  
		Last Modified: Thu, 05 Nov 2026 20:44:20 GMT  
		Size: 3.7 MB (3725514 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3e9e941844bd42c38a0b63659a5f9dc167516b67f6897e06bfe0e5d0f7933d99`  
		Last Modified: Fri, 04 Dec 2026 20:38:46 GMT  
		Size: 952.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5762c2b005c47bf11a22d179937e5e2f6e024d73fe05bc8af3a98db47a87f8bd`  
		Last Modified: Fri, 04 Dec 2026 20:38:47 GMT  
		Size: 203.1 KB (203133 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b867bb1faa859b5e1485f91fd7f95be710ac8a19285a40f43660b13248ded6dd`  
		Last Modified: Tue, 08 Dec 2026 18:21:58 GMT  
		Size: 18.0 MB (17970699 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d1b8c0c189fbda36791deffcc1a7623608b7e68c11fdeec44aeae93864341388`  
		Last Modified: Tue, 08 Dec 2026 18:21:57 GMT  
		Size: 99.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4980fcd8bcdb852dcee91e2f6184d67735f3af3d91b9d48684de4eb2925de147`  
		Last Modified: Tue, 08 Dec 2026 18:21:57 GMT  
		Size: 2.2 KB (2185 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `redis:8-alpine3.22` - unknown; unknown

```console
$ docker pull redis@sha256:c20ad0766cc1d48c382714b2fb70abb958e3096b4fda74bb9c24a2dca09c7c98
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **496.9 KB (496916 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7069d03c1170971f64da8a27dcc72b80ee4dab70851031586cc8840911025071`

```dockerfile
```

-	Layers:
	-	`sha256:cee5f47df23909df3800501a1dd0581691295fa3896496356a1f03e00426600c`  
		Last Modified: Tue, 08 Dec 2026 18:21:57 GMT  
		Size: 466.5 KB (466456 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0bf4a85aa98538b5c3aa36486d930d21fd991a17bb9dbd9951fac66ae32d3a45`  
		Last Modified: Tue, 08 Dec 2026 18:21:57 GMT  
		Size: 30.5 KB (30460 bytes)  
		MIME: application/vnd.in-toto+json

### `redis:8-alpine3.22` - linux; riscv64

```console
$ docker pull redis@sha256:f27462a32c97452e51e93cfa282d29927d3f79fdb599341d0ee22afa63bbdc6e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **19.9 MB (19937296 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5efa17bfbbae620973fcc1156874be6b0dcf34a0f3f61ae28ca62a52768cbc37`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["redis-server"]`

```dockerfile
# Sun, 08 Nov 2026 12:38:25 GMT
ADD alpine-minirootfs-3.22.8-riscv64.tar.gz / # buildkit
# Sun, 08 Nov 2026 12:38:25 GMT
CMD ["/bin/sh"]
# Sat, 05 Dec 2026 09:40:37 GMT
RUN set -eux; 	addgroup -S -g 1000 redis; 	adduser -S -G redis -u 999 redis # buildkit
# Sat, 05 Dec 2026 09:40:42 GMT
RUN set -eux; 	apk add --no-cache 		tzdata 		setpriv 	; # buildkit
# Fri, 11 Dec 2026 03:07:48 GMT
ENV REDIS_VERSION=8.4.10
# Fri, 11 Dec 2026 03:07:48 GMT
ARG REDIS_DOWNLOAD_URL=https://github.com/redis/redis/archive/refs/tags/8.4.10.tar.gz
# Fri, 11 Dec 2026 03:07:48 GMT
ARG REDIS_DOWNLOAD_SHA=5ff55aa72db4f0f179c710c5988c0865cb9b15d7053d5209bc9705e5c795e5a7
# Fri, 11 Dec 2026 03:07:48 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/archive/refs/tags/8.4.10.tar.gz REDIS_DOWNLOAD_SHA=5ff55aa72db4f0f179c710c5988c0865cb9b15d7053d5209bc9705e5c795e5a7
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		coreutils 		dpkg-dev dpkg 		gcc 		linux-headers 		make 		musl-dev 		openssl-dev 		g++; 		arch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	case "$arch" in 		'amd64') export BUILD_WITH_MODULES=yes; export INSTALL_RUST_TOOLCHAIN=yes; export DISABLE_WERRORS=yes ;; 		'arm64') export BUILD_WITH_MODULES=yes; export INSTALL_RUST_TOOLCHAIN=yes; export DISABLE_WERRORS=yes ;; 		*) echo >&2 "Modules are NOT supported! unsupported architecture: '$arch'"; export BUILD_WITH_MODULES=no ;; 	esac; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 	apk add --no-cache --virtual .module-build-deps 		autoconf 		automake 		bash 		bsd-compat-headers 		build-base 		cargo 		clang 		clang-static 		clang-libclang 		cmake 		curl 		g++ 		git 		libffi-dev 		libgcc 		libtool 		llvm-dev 		ncurses-dev 		openssh 		openssl  		py-virtualenv 		py3-cryptography 		py3-pip 		py3-virtualenv 		python3 		python3-dev 		rsync 		tar 		unzip 		which 		xsimd 		xz; 	fi; 		pip install -q --upgrade setuptools &&  pip install -q --upgrade pip && PIP_BREAK_SYSTEM_PACKAGES=1 pip install -q addict toml jinja2 ramp-packer ;	wget -O redis.tar.gz "$REDIS_DOWNLOAD_URL"; 	echo "$REDIS_DOWNLOAD_SHA *redis.tar.gz" | sha256sum -c -; 	mkdir -p /usr/src/redis; 	tar -xzf redis.tar.gz -C /usr/src/redis --strip-components=1; 	rm redis.tar.gz; 		grep -E '^ *createBoolConfig[(]"protected-mode",.*, *1 *,.*[)],$' /usr/src/redis/src/config.c; 	sed -ri 's!^( *createBoolConfig[(]"protected-mode",.*, *)1( *,.*[)],)$!\10\2!' /usr/src/redis/src/config.c; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *0 *,.*[)],$' /usr/src/redis/src/config.c; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	extraJemallocConfigureFlags="--build=$gnuArch"; 	dpkgArch="$(dpkg --print-architecture)"; 	case "${dpkgArch##*-}" in 		amd64 | i386 | x32) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=12" ;; 		*) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=16" ;; 	esac; 	extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-hugepage=21"; 	grep -F 'cd jemalloc && ./configure ' /usr/src/redis/deps/Makefile; 	sed -ri 's!cd jemalloc && ./configure !&'"$extraJemallocConfigureFlags"' !' /usr/src/redis/deps/Makefile; 	grep -F "cd jemalloc && ./configure $extraJemallocConfigureFlags " /usr/src/redis/deps/Makefile; 		export RUST_DYN_CRT=1; 	export BUILD_TLS=yes; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		make -C /usr/src/redis/modules/redisjson get_source; 		sed -i 's/^RUST_FLAGS=$/RUST_FLAGS += -C target-feature=-crt-static/' /usr/src/redis/modules/redisjson/src/Makefile ; 		grep -E 'RUST_FLAGS' /usr/src/redis/modules/redisjson/src/Makefile; 	fi; 	make -C /usr/src/redis -j "$(nproc)" all; 	make -C /usr/src/redis install; 	make -C /usr/src/redis distclean; 	rm -r /usr/src/redis; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .redis-rundeps $runDeps; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		apk del --no-network .module-build-deps; 	fi; 	apk del --no-network .build-deps; 	rm -rf ~/.cache ~/.gitconfig; 		redis-cli --version; 	redis-server --version; # buildkit
# Fri, 11 Dec 2026 03:07:48 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/archive/refs/tags/8.4.10.tar.gz REDIS_DOWNLOAD_SHA=5ff55aa72db4f0f179c710c5988c0865cb9b15d7053d5209bc9705e5c795e5a7
RUN mkdir /data && chown redis:redis /data # buildkit
# Fri, 11 Dec 2026 03:07:48 GMT
VOLUME [/data]
# Fri, 11 Dec 2026 03:07:48 GMT
WORKDIR /data
# Fri, 11 Dec 2026 03:07:48 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 11 Dec 2026 03:07:48 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 11 Dec 2026 03:07:48 GMT
EXPOSE map[6379/tcp:{}]
# Fri, 11 Dec 2026 03:07:48 GMT
CMD ["redis-server"]
```

-	Layers:
	-	`sha256:89533e1a1a5a89d7e2d7d280a92bc335cdd20828db19882bac5a6d9678e1c409`  
		Last Modified: Sun, 08 Nov 2026 12:39:00 GMT  
		Size: 3.5 MB (3512926 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7088e0fdea08925c61794e2664a31d5c3a28a3421b7747848c4e679280ebf8af`  
		Last Modified: Sat, 05 Dec 2026 10:00:16 GMT  
		Size: 952.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c6bdca3dcc5546f8f93663411d44ad3f44be6819736e2d440deb87d08491a1fd`  
		Last Modified: Sat, 05 Dec 2026 10:00:16 GMT  
		Size: 200.4 KB (200440 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:20a168d6b856f3f9349963815294153e605dfd7fa7d3d0abde5421efdb6f43e6`  
		Last Modified: Fri, 11 Dec 2026 03:08:41 GMT  
		Size: 16.2 MB (16220657 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a69fb05c4a00580f63e33d0b9740e8e5e465f9790ba98b94a45b740a96b8f2f5`  
		Last Modified: Fri, 11 Dec 2026 03:08:39 GMT  
		Size: 101.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1569530582f57a03241adac957d3e62f5e67f54329fa19616d12441615a940a2`  
		Last Modified: Fri, 11 Dec 2026 03:08:39 GMT  
		Size: 2.2 KB (2188 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `redis:8-alpine3.22` - unknown; unknown

```console
$ docker pull redis@sha256:ee072841e6d70328243f339ddcd0b58a9a553dc5c1e3f6aa22e48c3e8c8b87f4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **496.9 KB (496915 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f9a0386eaab73ea18869f2532ef22b2e3783e71a12439fafd71c7de257e48867`

```dockerfile
```

-	Layers:
	-	`sha256:7b780646e1b0ff0f1f579b50906087d0d1dda48bc932470db2ff389b6a3bd221`  
		Last Modified: Fri, 11 Dec 2026 03:08:39 GMT  
		Size: 466.5 KB (466452 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:49b8cc2908e76f7ec52f8a867850c5725ad89e8a084850f7a8fd0b81d018fa8d`  
		Last Modified: Fri, 11 Dec 2026 03:08:39 GMT  
		Size: 30.5 KB (30463 bytes)  
		MIME: application/vnd.in-toto+json

### `redis:8-alpine3.22` - linux; s390x

```console
$ docker pull redis@sha256:59982ab459f2916f0405cadfef1c09422c08af9bb51ce562f1574233e9c0b1f5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **21.5 MB (21472094 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e3dd21459049fd232ecf46f72e462a4a5ec8959c9df37edf84c25ea41028a774`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["redis-server"]`

```dockerfile
# Thu, 05 Nov 2026 17:59:40 GMT
ADD alpine-minirootfs-3.22.8-s390x.tar.gz / # buildkit
# Thu, 05 Nov 2026 17:59:40 GMT
CMD ["/bin/sh"]
# Fri, 04 Dec 2026 20:30:59 GMT
RUN set -eux; 	addgroup -S -g 1000 redis; 	adduser -S -G redis -u 999 redis # buildkit
# Fri, 04 Dec 2026 20:31:00 GMT
RUN set -eux; 	apk add --no-cache 		tzdata 		setpriv 	; # buildkit
# Tue, 08 Dec 2026 18:16:19 GMT
ENV REDIS_VERSION=8.4.10
# Tue, 08 Dec 2026 18:16:19 GMT
ARG REDIS_DOWNLOAD_URL=https://github.com/redis/redis/archive/refs/tags/8.4.10.tar.gz
# Tue, 08 Dec 2026 18:16:19 GMT
ARG REDIS_DOWNLOAD_SHA=5ff55aa72db4f0f179c710c5988c0865cb9b15d7053d5209bc9705e5c795e5a7
# Tue, 08 Dec 2026 18:16:19 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/archive/refs/tags/8.4.10.tar.gz REDIS_DOWNLOAD_SHA=5ff55aa72db4f0f179c710c5988c0865cb9b15d7053d5209bc9705e5c795e5a7
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		coreutils 		dpkg-dev dpkg 		gcc 		linux-headers 		make 		musl-dev 		openssl-dev 		g++; 		arch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	case "$arch" in 		'amd64') export BUILD_WITH_MODULES=yes; export INSTALL_RUST_TOOLCHAIN=yes; export DISABLE_WERRORS=yes ;; 		'arm64') export BUILD_WITH_MODULES=yes; export INSTALL_RUST_TOOLCHAIN=yes; export DISABLE_WERRORS=yes ;; 		*) echo >&2 "Modules are NOT supported! unsupported architecture: '$arch'"; export BUILD_WITH_MODULES=no ;; 	esac; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 	apk add --no-cache --virtual .module-build-deps 		autoconf 		automake 		bash 		bsd-compat-headers 		build-base 		cargo 		clang 		clang-static 		clang-libclang 		cmake 		curl 		g++ 		git 		libffi-dev 		libgcc 		libtool 		llvm-dev 		ncurses-dev 		openssh 		openssl  		py-virtualenv 		py3-cryptography 		py3-pip 		py3-virtualenv 		python3 		python3-dev 		rsync 		tar 		unzip 		which 		xsimd 		xz; 	fi; 		pip install -q --upgrade setuptools &&  pip install -q --upgrade pip && PIP_BREAK_SYSTEM_PACKAGES=1 pip install -q addict toml jinja2 ramp-packer ;	wget -O redis.tar.gz "$REDIS_DOWNLOAD_URL"; 	echo "$REDIS_DOWNLOAD_SHA *redis.tar.gz" | sha256sum -c -; 	mkdir -p /usr/src/redis; 	tar -xzf redis.tar.gz -C /usr/src/redis --strip-components=1; 	rm redis.tar.gz; 		grep -E '^ *createBoolConfig[(]"protected-mode",.*, *1 *,.*[)],$' /usr/src/redis/src/config.c; 	sed -ri 's!^( *createBoolConfig[(]"protected-mode",.*, *)1( *,.*[)],)$!\10\2!' /usr/src/redis/src/config.c; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *0 *,.*[)],$' /usr/src/redis/src/config.c; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	extraJemallocConfigureFlags="--build=$gnuArch"; 	dpkgArch="$(dpkg --print-architecture)"; 	case "${dpkgArch##*-}" in 		amd64 | i386 | x32) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=12" ;; 		*) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=16" ;; 	esac; 	extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-hugepage=21"; 	grep -F 'cd jemalloc && ./configure ' /usr/src/redis/deps/Makefile; 	sed -ri 's!cd jemalloc && ./configure !&'"$extraJemallocConfigureFlags"' !' /usr/src/redis/deps/Makefile; 	grep -F "cd jemalloc && ./configure $extraJemallocConfigureFlags " /usr/src/redis/deps/Makefile; 		export RUST_DYN_CRT=1; 	export BUILD_TLS=yes; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		make -C /usr/src/redis/modules/redisjson get_source; 		sed -i 's/^RUST_FLAGS=$/RUST_FLAGS += -C target-feature=-crt-static/' /usr/src/redis/modules/redisjson/src/Makefile ; 		grep -E 'RUST_FLAGS' /usr/src/redis/modules/redisjson/src/Makefile; 	fi; 	make -C /usr/src/redis -j "$(nproc)" all; 	make -C /usr/src/redis install; 	make -C /usr/src/redis distclean; 	rm -r /usr/src/redis; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .redis-rundeps $runDeps; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		apk del --no-network .module-build-deps; 	fi; 	apk del --no-network .build-deps; 	rm -rf ~/.cache ~/.gitconfig; 		redis-cli --version; 	redis-server --version; # buildkit
# Tue, 08 Dec 2026 18:16:19 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/archive/refs/tags/8.4.10.tar.gz REDIS_DOWNLOAD_SHA=5ff55aa72db4f0f179c710c5988c0865cb9b15d7053d5209bc9705e5c795e5a7
RUN mkdir /data && chown redis:redis /data # buildkit
# Tue, 08 Dec 2026 18:16:19 GMT
VOLUME [/data]
# Tue, 08 Dec 2026 18:16:19 GMT
WORKDIR /data
# Tue, 08 Dec 2026 18:16:19 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 18:16:19 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 18:16:19 GMT
EXPOSE map[6379/tcp:{}]
# Tue, 08 Dec 2026 18:16:19 GMT
CMD ["redis-server"]
```

-	Layers:
	-	`sha256:c84c2ab7c30114184ee4ea1d0a864e8d10523809ecaa3930849515cba09c2490`  
		Last Modified: Thu, 05 Nov 2026 17:59:50 GMT  
		Size: 3.6 MB (3643205 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:12af815f89541fe916b84483750f02496c6c19fad2eb763499970c6ca88024fa`  
		Last Modified: Fri, 04 Dec 2026 20:32:30 GMT  
		Size: 952.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4a6a3ba1c58a7efd5bf76e3798ab6816d7a5eeea19d923821edd723144018ab3`  
		Last Modified: Fri, 04 Dec 2026 20:32:30 GMT  
		Size: 202.4 KB (202437 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ab79d0ad08a8e3348a5f64334461a3547ed23ecb47af88a7e7375d3e111a5750`  
		Last Modified: Tue, 08 Dec 2026 18:16:31 GMT  
		Size: 17.6 MB (17623182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:94f730ed8840e8cc793b341684326a8c8a5bee1c1c8bb6fc44ec55a4f613a6b8`  
		Last Modified: Tue, 08 Dec 2026 18:16:30 GMT  
		Size: 100.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:885cd4d24d699083b7cdab915834ceabe1b756e0271f16ecb6c28045a93c79a3`  
		Last Modified: Tue, 08 Dec 2026 18:16:31 GMT  
		Size: 2.2 KB (2186 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `redis:8-alpine3.22` - unknown; unknown

```console
$ docker pull redis@sha256:d3ec2adcbf15f12a904b644466855aee5dfc3742d0f4b0acb4304cbe9630f309
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **496.8 KB (496811 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:622fc648fc1b27b93647f963e13a9b3ef1e5581a8f277175b71200139806323c`

```dockerfile
```

-	Layers:
	-	`sha256:1ac9f760feb64276d0514dffaf4f24e2d9541c232c5d7d0fe61fce2b241f4d23`  
		Last Modified: Tue, 08 Dec 2026 18:16:30 GMT  
		Size: 466.4 KB (466410 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6c0f609936a64380176d1da1e039990d1a3c9415923e71be1265e6a299c85b28`  
		Last Modified: Tue, 08 Dec 2026 18:16:30 GMT  
		Size: 30.4 KB (30401 bytes)  
		MIME: application/vnd.in-toto+json
