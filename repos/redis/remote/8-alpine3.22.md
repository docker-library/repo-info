## `redis:8-alpine3.22`

```console
$ docker pull redis@sha256:00e0f2a210464fdae2bcdb00ce41c14c9b76896ada82bf4964621c337898448a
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
$ docker pull redis@sha256:f349ba164104d6a485cfb2aedcbe4044484f860bafcd100486a2b4f8e9a69168
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **36.6 MB (36638819 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7015b8fcc9c3464b241b4897f9ced427c65eab45229d95444bd95ac8fd86eeed`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["redis-server"]`

```dockerfile
# Thu, 05 Nov 2026 18:01:05 GMT
ADD alpine-minirootfs-3.22.8-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:01:05 GMT
CMD ["/bin/sh"]
# Fri, 04 Dec 2026 20:29:01 GMT
RUN set -eux; 	addgroup -S -g 1000 redis; 	adduser -S -G redis -u 999 redis # buildkit
# Fri, 04 Dec 2026 20:29:02 GMT
RUN set -eux; 	apk add --no-cache 		tzdata 		setpriv 	; # buildkit
# Fri, 04 Dec 2026 20:36:00 GMT
ENV REDIS_VERSION=8.4.9
# Fri, 04 Dec 2026 20:36:00 GMT
ARG REDIS_DOWNLOAD_URL=https://github.com/redis/redis/archive/refs/tags/8.4.9.tar.gz
# Fri, 04 Dec 2026 20:36:00 GMT
ARG REDIS_DOWNLOAD_SHA=384765acf473928d39f47fa29e6bc55a8fb13d4a8f5a29277e3d96db7e074d09
# Fri, 04 Dec 2026 20:36:00 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/archive/refs/tags/8.4.9.tar.gz REDIS_DOWNLOAD_SHA=384765acf473928d39f47fa29e6bc55a8fb13d4a8f5a29277e3d96db7e074d09
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		coreutils 		dpkg-dev dpkg 		gcc 		linux-headers 		make 		musl-dev 		openssl-dev 		g++; 		arch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	case "$arch" in 		'amd64') export BUILD_WITH_MODULES=yes; export INSTALL_RUST_TOOLCHAIN=yes; export DISABLE_WERRORS=yes ;; 		'arm64') export BUILD_WITH_MODULES=yes; export INSTALL_RUST_TOOLCHAIN=yes; export DISABLE_WERRORS=yes ;; 		*) echo >&2 "Modules are NOT supported! unsupported architecture: '$arch'"; export BUILD_WITH_MODULES=no ;; 	esac; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 	apk add --no-cache --virtual .module-build-deps 		autoconf 		automake 		bash 		bsd-compat-headers 		build-base 		cargo 		clang 		clang-static 		clang-libclang 		cmake 		curl 		g++ 		git 		libffi-dev 		libgcc 		libtool 		llvm-dev 		ncurses-dev 		openssh 		openssl  		py-virtualenv 		py3-cryptography 		py3-pip 		py3-virtualenv 		python3 		python3-dev 		rsync 		tar 		unzip 		which 		xsimd 		xz; 	fi; 		pip install -q --upgrade setuptools &&  pip install -q --upgrade pip && PIP_BREAK_SYSTEM_PACKAGES=1 pip install -q addict toml jinja2 ramp-packer ;	wget -O redis.tar.gz "$REDIS_DOWNLOAD_URL"; 	echo "$REDIS_DOWNLOAD_SHA *redis.tar.gz" | sha256sum -c -; 	mkdir -p /usr/src/redis; 	tar -xzf redis.tar.gz -C /usr/src/redis --strip-components=1; 	rm redis.tar.gz; 		grep -E '^ *createBoolConfig[(]"protected-mode",.*, *1 *,.*[)],$' /usr/src/redis/src/config.c; 	sed -ri 's!^( *createBoolConfig[(]"protected-mode",.*, *)1( *,.*[)],)$!\10\2!' /usr/src/redis/src/config.c; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *0 *,.*[)],$' /usr/src/redis/src/config.c; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	extraJemallocConfigureFlags="--build=$gnuArch"; 	dpkgArch="$(dpkg --print-architecture)"; 	case "${dpkgArch##*-}" in 		amd64 | i386 | x32) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=12" ;; 		*) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=16" ;; 	esac; 	extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-hugepage=21"; 	grep -F 'cd jemalloc && ./configure ' /usr/src/redis/deps/Makefile; 	sed -ri 's!cd jemalloc && ./configure !&'"$extraJemallocConfigureFlags"' !' /usr/src/redis/deps/Makefile; 	grep -F "cd jemalloc && ./configure $extraJemallocConfigureFlags " /usr/src/redis/deps/Makefile; 		export RUST_DYN_CRT=1; 	export BUILD_TLS=yes; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		make -C /usr/src/redis/modules/redisjson get_source; 		sed -i 's/^RUST_FLAGS=$/RUST_FLAGS += -C target-feature=-crt-static/' /usr/src/redis/modules/redisjson/src/Makefile ; 		grep -E 'RUST_FLAGS' /usr/src/redis/modules/redisjson/src/Makefile; 	fi; 	make -C /usr/src/redis -j "$(nproc)" all; 	make -C /usr/src/redis install; 	make -C /usr/src/redis distclean; 	rm -r /usr/src/redis; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .redis-rundeps $runDeps; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		apk del --no-network .module-build-deps; 	fi; 	apk del --no-network .build-deps; 	rm -rf ~/.cache ~/.gitconfig; 		redis-cli --version; 	redis-server --version; # buildkit
# Fri, 04 Dec 2026 20:36:00 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/archive/refs/tags/8.4.9.tar.gz REDIS_DOWNLOAD_SHA=384765acf473928d39f47fa29e6bc55a8fb13d4a8f5a29277e3d96db7e074d09
RUN mkdir /data && chown redis:redis /data # buildkit
# Fri, 04 Dec 2026 20:36:00 GMT
VOLUME [/data]
# Fri, 04 Dec 2026 20:36:00 GMT
WORKDIR /data
# Fri, 04 Dec 2026 20:36:00 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 04 Dec 2026 20:36:00 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 04 Dec 2026 20:36:00 GMT
EXPOSE map[6379/tcp:{}]
# Fri, 04 Dec 2026 20:36:00 GMT
CMD ["redis-server"]
```

-	Layers:
	-	`sha256:710f3da1112f360bed5d2908205aeee86b9d04ecd471354cf7049a2f0bdb5c72`  
		Last Modified: Thu, 05 Nov 2026 18:01:11 GMT  
		Size: 3.8 MB (3794375 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:87c491d2445c5756cb56fd9707fe5c0796850272f56e1fb30a2e2fc1a6e8bb65`  
		Last Modified: Fri, 04 Dec 2026 20:36:09 GMT  
		Size: 953.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5b93d924fb0d536376eed596c0120f5bdbc3eef4b21f5c8f5af945e144fc13a1`  
		Last Modified: Fri, 04 Dec 2026 20:36:09 GMT  
		Size: 200.3 KB (200315 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c6250e08cd51fbcc73f3761b0f2fe014c824ffab857ded26cf9c1ae182422d8b`  
		Last Modified: Fri, 04 Dec 2026 20:36:10 GMT  
		Size: 32.6 MB (32640866 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:409864601b7894c9c5d61b2e5a20eeb79c88cea91c54f0ea80d1d6c422b86e0b`  
		Last Modified: Fri, 04 Dec 2026 20:36:09 GMT  
		Size: 100.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1a0d23a37d4a4547d22a4f8c0d43434d9c769aae0da49517c70b32142b8631fc`  
		Last Modified: Fri, 04 Dec 2026 20:36:10 GMT  
		Size: 2.2 KB (2178 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `redis:8-alpine3.22` - unknown; unknown

```console
$ docker pull redis@sha256:95c5958532850eba88c8806e8c7c2536cc0dc87f15fd56c8589314b642f5278b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **498.7 KB (498737 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:49c88cdc50d50103d014480ac4c1de890c95062058762edb2beb1b586d78fc04`

```dockerfile
```

-	Layers:
	-	`sha256:686f0afc691459aefea50e6dc4a0eff84944c2d1c185a8f38b6093b9bc5c9b86`  
		Last Modified: Fri, 04 Dec 2026 20:36:09 GMT  
		Size: 468.3 KB (468349 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4538512bc50db1d7813b07cc767dc95d1a9f326c4ac10321a599db7303f52aec`  
		Last Modified: Fri, 04 Dec 2026 20:36:09 GMT  
		Size: 30.4 KB (30388 bytes)  
		MIME: application/vnd.in-toto+json

### `redis:8-alpine3.22` - linux; arm variant v6

```console
$ docker pull redis@sha256:e4ecef669c05d628cc373c8ac2f38b0a99ebeb76467fe0fc2718c7f1df11a501
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.5 MB (20451573 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:eed9d318e93ec8ee82e9651ffa2b72b8e8ba6542974c47a24e880b450f9628c5`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["redis-server"]`

```dockerfile
# Thu, 05 Nov 2026 18:01:04 GMT
ADD alpine-minirootfs-3.22.8-armhf.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:01:04 GMT
CMD ["/bin/sh"]
# Fri, 04 Dec 2026 20:29:23 GMT
RUN set -eux; 	addgroup -S -g 1000 redis; 	adduser -S -G redis -u 999 redis # buildkit
# Fri, 04 Dec 2026 20:29:24 GMT
RUN set -eux; 	apk add --no-cache 		tzdata 		setpriv 	; # buildkit
# Fri, 04 Dec 2026 20:30:19 GMT
ENV REDIS_VERSION=8.4.9
# Fri, 04 Dec 2026 20:30:19 GMT
ARG REDIS_DOWNLOAD_URL=https://github.com/redis/redis/archive/refs/tags/8.4.9.tar.gz
# Fri, 04 Dec 2026 20:30:19 GMT
ARG REDIS_DOWNLOAD_SHA=384765acf473928d39f47fa29e6bc55a8fb13d4a8f5a29277e3d96db7e074d09
# Fri, 04 Dec 2026 20:30:19 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/archive/refs/tags/8.4.9.tar.gz REDIS_DOWNLOAD_SHA=384765acf473928d39f47fa29e6bc55a8fb13d4a8f5a29277e3d96db7e074d09
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		coreutils 		dpkg-dev dpkg 		gcc 		linux-headers 		make 		musl-dev 		openssl-dev 		g++; 		arch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	case "$arch" in 		'amd64') export BUILD_WITH_MODULES=yes; export INSTALL_RUST_TOOLCHAIN=yes; export DISABLE_WERRORS=yes ;; 		'arm64') export BUILD_WITH_MODULES=yes; export INSTALL_RUST_TOOLCHAIN=yes; export DISABLE_WERRORS=yes ;; 		*) echo >&2 "Modules are NOT supported! unsupported architecture: '$arch'"; export BUILD_WITH_MODULES=no ;; 	esac; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 	apk add --no-cache --virtual .module-build-deps 		autoconf 		automake 		bash 		bsd-compat-headers 		build-base 		cargo 		clang 		clang-static 		clang-libclang 		cmake 		curl 		g++ 		git 		libffi-dev 		libgcc 		libtool 		llvm-dev 		ncurses-dev 		openssh 		openssl  		py-virtualenv 		py3-cryptography 		py3-pip 		py3-virtualenv 		python3 		python3-dev 		rsync 		tar 		unzip 		which 		xsimd 		xz; 	fi; 		pip install -q --upgrade setuptools &&  pip install -q --upgrade pip && PIP_BREAK_SYSTEM_PACKAGES=1 pip install -q addict toml jinja2 ramp-packer ;	wget -O redis.tar.gz "$REDIS_DOWNLOAD_URL"; 	echo "$REDIS_DOWNLOAD_SHA *redis.tar.gz" | sha256sum -c -; 	mkdir -p /usr/src/redis; 	tar -xzf redis.tar.gz -C /usr/src/redis --strip-components=1; 	rm redis.tar.gz; 		grep -E '^ *createBoolConfig[(]"protected-mode",.*, *1 *,.*[)],$' /usr/src/redis/src/config.c; 	sed -ri 's!^( *createBoolConfig[(]"protected-mode",.*, *)1( *,.*[)],)$!\10\2!' /usr/src/redis/src/config.c; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *0 *,.*[)],$' /usr/src/redis/src/config.c; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	extraJemallocConfigureFlags="--build=$gnuArch"; 	dpkgArch="$(dpkg --print-architecture)"; 	case "${dpkgArch##*-}" in 		amd64 | i386 | x32) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=12" ;; 		*) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=16" ;; 	esac; 	extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-hugepage=21"; 	grep -F 'cd jemalloc && ./configure ' /usr/src/redis/deps/Makefile; 	sed -ri 's!cd jemalloc && ./configure !&'"$extraJemallocConfigureFlags"' !' /usr/src/redis/deps/Makefile; 	grep -F "cd jemalloc && ./configure $extraJemallocConfigureFlags " /usr/src/redis/deps/Makefile; 		export RUST_DYN_CRT=1; 	export BUILD_TLS=yes; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		make -C /usr/src/redis/modules/redisjson get_source; 		sed -i 's/^RUST_FLAGS=$/RUST_FLAGS += -C target-feature=-crt-static/' /usr/src/redis/modules/redisjson/src/Makefile ; 		grep -E 'RUST_FLAGS' /usr/src/redis/modules/redisjson/src/Makefile; 	fi; 	make -C /usr/src/redis -j "$(nproc)" all; 	make -C /usr/src/redis install; 	make -C /usr/src/redis distclean; 	rm -r /usr/src/redis; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .redis-rundeps $runDeps; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		apk del --no-network .module-build-deps; 	fi; 	apk del --no-network .build-deps; 	rm -rf ~/.cache ~/.gitconfig; 		redis-cli --version; 	redis-server --version; # buildkit
# Fri, 04 Dec 2026 20:30:19 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/archive/refs/tags/8.4.9.tar.gz REDIS_DOWNLOAD_SHA=384765acf473928d39f47fa29e6bc55a8fb13d4a8f5a29277e3d96db7e074d09
RUN mkdir /data && chown redis:redis /data # buildkit
# Fri, 04 Dec 2026 20:30:19 GMT
VOLUME [/data]
# Fri, 04 Dec 2026 20:30:19 GMT
WORKDIR /data
# Fri, 04 Dec 2026 20:30:19 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 04 Dec 2026 20:30:19 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 04 Dec 2026 20:30:19 GMT
EXPOSE map[6379/tcp:{}]
# Fri, 04 Dec 2026 20:30:19 GMT
CMD ["redis-server"]
```

-	Layers:
	-	`sha256:96eaaef38ddb1a93e79eca26be3ef5d90b755c3c38dedda34d5ad3e46fb46a0e`  
		Last Modified: Thu, 05 Nov 2026 18:01:08 GMT  
		Size: 3.5 MB (3501535 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6143901941c567f5c0e16e10997c75b9aa93b623de90c9a7c6512cab6e935335`  
		Last Modified: Fri, 04 Dec 2026 20:30:24 GMT  
		Size: 951.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4a09c4a8c8f9643465fbd63743d04aea4c38cfa356e38a4cce6483b419b77075`  
		Last Modified: Fri, 04 Dec 2026 20:30:24 GMT  
		Size: 200.5 KB (200516 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0fac32ee6051ec35b022e29a317a36b44cdeb6141e324b939423d7a37779f1a7`  
		Last Modified: Fri, 04 Dec 2026 20:30:24 GMT  
		Size: 16.7 MB (16746259 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b403f3ba0db60edee22a09d5213b252984aebb74f8f874500feabfee59de83f4`  
		Last Modified: Fri, 04 Dec 2026 20:30:24 GMT  
		Size: 101.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:127093acf53abe091cefd4d44211bf0cfe536c68dbbb673761746731ad140a06`  
		Last Modified: Fri, 04 Dec 2026 20:30:25 GMT  
		Size: 2.2 KB (2179 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `redis:8-alpine3.22` - unknown; unknown

```console
$ docker pull redis@sha256:d3de04ce9e90a32860c9bf38125b5013ed80e6b42b1c0b964c369039a2275005
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **30.3 KB (30309 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e519fcdcbe5775b68fa849485aac5e2e27fbd11c4a97f398641e7e965fae4cd9`

```dockerfile
```

-	Layers:
	-	`sha256:b36caae812d3bb0a4b3033a9f144a462e072633450f1e5f5498dce51fd6297d8`  
		Last Modified: Fri, 04 Dec 2026 20:30:24 GMT  
		Size: 30.3 KB (30309 bytes)  
		MIME: application/vnd.in-toto+json

### `redis:8-alpine3.22` - linux; arm variant v7

```console
$ docker pull redis@sha256:32f5670c2ea7b1285e395af6029a149102c41ee471108e5e8782a04162e858f4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **19.8 MB (19771989 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bf5c1a724202fe7493b19cd309138114712ebb1fa9bb47dd61ba8ea622f29150`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["redis-server"]`

```dockerfile
# Thu, 05 Nov 2026 18:01:32 GMT
ADD alpine-minirootfs-3.22.8-armv7.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:01:32 GMT
CMD ["/bin/sh"]
# Fri, 04 Dec 2026 20:30:45 GMT
RUN set -eux; 	addgroup -S -g 1000 redis; 	adduser -S -G redis -u 999 redis # buildkit
# Fri, 04 Dec 2026 20:30:46 GMT
RUN set -eux; 	apk add --no-cache 		tzdata 		setpriv 	; # buildkit
# Fri, 04 Dec 2026 20:31:40 GMT
ENV REDIS_VERSION=8.4.9
# Fri, 04 Dec 2026 20:31:40 GMT
ARG REDIS_DOWNLOAD_URL=https://github.com/redis/redis/archive/refs/tags/8.4.9.tar.gz
# Fri, 04 Dec 2026 20:31:40 GMT
ARG REDIS_DOWNLOAD_SHA=384765acf473928d39f47fa29e6bc55a8fb13d4a8f5a29277e3d96db7e074d09
# Fri, 04 Dec 2026 20:31:40 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/archive/refs/tags/8.4.9.tar.gz REDIS_DOWNLOAD_SHA=384765acf473928d39f47fa29e6bc55a8fb13d4a8f5a29277e3d96db7e074d09
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		coreutils 		dpkg-dev dpkg 		gcc 		linux-headers 		make 		musl-dev 		openssl-dev 		g++; 		arch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	case "$arch" in 		'amd64') export BUILD_WITH_MODULES=yes; export INSTALL_RUST_TOOLCHAIN=yes; export DISABLE_WERRORS=yes ;; 		'arm64') export BUILD_WITH_MODULES=yes; export INSTALL_RUST_TOOLCHAIN=yes; export DISABLE_WERRORS=yes ;; 		*) echo >&2 "Modules are NOT supported! unsupported architecture: '$arch'"; export BUILD_WITH_MODULES=no ;; 	esac; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 	apk add --no-cache --virtual .module-build-deps 		autoconf 		automake 		bash 		bsd-compat-headers 		build-base 		cargo 		clang 		clang-static 		clang-libclang 		cmake 		curl 		g++ 		git 		libffi-dev 		libgcc 		libtool 		llvm-dev 		ncurses-dev 		openssh 		openssl  		py-virtualenv 		py3-cryptography 		py3-pip 		py3-virtualenv 		python3 		python3-dev 		rsync 		tar 		unzip 		which 		xsimd 		xz; 	fi; 		pip install -q --upgrade setuptools &&  pip install -q --upgrade pip && PIP_BREAK_SYSTEM_PACKAGES=1 pip install -q addict toml jinja2 ramp-packer ;	wget -O redis.tar.gz "$REDIS_DOWNLOAD_URL"; 	echo "$REDIS_DOWNLOAD_SHA *redis.tar.gz" | sha256sum -c -; 	mkdir -p /usr/src/redis; 	tar -xzf redis.tar.gz -C /usr/src/redis --strip-components=1; 	rm redis.tar.gz; 		grep -E '^ *createBoolConfig[(]"protected-mode",.*, *1 *,.*[)],$' /usr/src/redis/src/config.c; 	sed -ri 's!^( *createBoolConfig[(]"protected-mode",.*, *)1( *,.*[)],)$!\10\2!' /usr/src/redis/src/config.c; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *0 *,.*[)],$' /usr/src/redis/src/config.c; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	extraJemallocConfigureFlags="--build=$gnuArch"; 	dpkgArch="$(dpkg --print-architecture)"; 	case "${dpkgArch##*-}" in 		amd64 | i386 | x32) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=12" ;; 		*) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=16" ;; 	esac; 	extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-hugepage=21"; 	grep -F 'cd jemalloc && ./configure ' /usr/src/redis/deps/Makefile; 	sed -ri 's!cd jemalloc && ./configure !&'"$extraJemallocConfigureFlags"' !' /usr/src/redis/deps/Makefile; 	grep -F "cd jemalloc && ./configure $extraJemallocConfigureFlags " /usr/src/redis/deps/Makefile; 		export RUST_DYN_CRT=1; 	export BUILD_TLS=yes; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		make -C /usr/src/redis/modules/redisjson get_source; 		sed -i 's/^RUST_FLAGS=$/RUST_FLAGS += -C target-feature=-crt-static/' /usr/src/redis/modules/redisjson/src/Makefile ; 		grep -E 'RUST_FLAGS' /usr/src/redis/modules/redisjson/src/Makefile; 	fi; 	make -C /usr/src/redis -j "$(nproc)" all; 	make -C /usr/src/redis install; 	make -C /usr/src/redis distclean; 	rm -r /usr/src/redis; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .redis-rundeps $runDeps; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		apk del --no-network .module-build-deps; 	fi; 	apk del --no-network .build-deps; 	rm -rf ~/.cache ~/.gitconfig; 		redis-cli --version; 	redis-server --version; # buildkit
# Fri, 04 Dec 2026 20:31:40 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/archive/refs/tags/8.4.9.tar.gz REDIS_DOWNLOAD_SHA=384765acf473928d39f47fa29e6bc55a8fb13d4a8f5a29277e3d96db7e074d09
RUN mkdir /data && chown redis:redis /data # buildkit
# Fri, 04 Dec 2026 20:31:40 GMT
VOLUME [/data]
# Fri, 04 Dec 2026 20:31:40 GMT
WORKDIR /data
# Fri, 04 Dec 2026 20:31:40 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 04 Dec 2026 20:31:40 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 04 Dec 2026 20:31:40 GMT
EXPOSE map[6379/tcp:{}]
# Fri, 04 Dec 2026 20:31:40 GMT
CMD ["redis-server"]
```

-	Layers:
	-	`sha256:44a8751e514f2fcb6fe0f5fdecbdf4cdd18e91b3d60788b6589631fbd93720ea`  
		Last Modified: Thu, 05 Nov 2026 18:01:37 GMT  
		Size: 3.2 MB (3215469 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1dcecb6ac48706c4e7714c3a20ef1421a9074ae96bd14c9cbb592d968be2fa40`  
		Last Modified: Fri, 04 Dec 2026 20:31:47 GMT  
		Size: 951.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d25df82a883d41e3c77c84b0c3b28fae4a6a6389438744d66ab7bbe08cef0c6e`  
		Last Modified: Fri, 04 Dec 2026 20:31:47 GMT  
		Size: 198.8 KB (198796 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c19f20cdce921c9d6dff328a0d0628120c771a230dda3b51be3df0e3620e6259`  
		Last Modified: Fri, 04 Dec 2026 20:31:47 GMT  
		Size: 16.4 MB (16354457 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:300d561c2f86052aa938d08a4c2e6f6c2c42b8a923ceeb1714edc2c1e4d7b940`  
		Last Modified: Fri, 04 Dec 2026 20:31:47 GMT  
		Size: 100.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:46e911bebfee80b32056f9d96937020655b971142eae7d3879fedae4b1f111ae`  
		Last Modified: Fri, 04 Dec 2026 20:31:48 GMT  
		Size: 2.2 KB (2184 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `redis:8-alpine3.22` - unknown; unknown

```console
$ docker pull redis@sha256:43193f49cedb8df972e847b2f7a0886b6e972c6618d510ce0aad9fdd322f1468
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **498.9 KB (498931 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5e73936d6c05060ee8928a9cceaf6c7cbb0840d81dc398c1c574e8d136847f3e`

```dockerfile
```

-	Layers:
	-	`sha256:09bde9cdcf2c2953eecc9af486f39d94e1f0f8755a97de26201f7f9b0274aa21`  
		Last Modified: Fri, 04 Dec 2026 20:31:47 GMT  
		Size: 468.4 KB (468407 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4887b3f364bc951a2f67d3d88b97d1e7f978ee85e655f691a0c96cc17cc751c3`  
		Last Modified: Fri, 04 Dec 2026 20:31:47 GMT  
		Size: 30.5 KB (30524 bytes)  
		MIME: application/vnd.in-toto+json

### `redis:8-alpine3.22` - linux; arm64 variant v8

```console
$ docker pull redis@sha256:b8f506ab9567e8142d43e79e8c2ddaf0d415b9df7e20c2ac94d6cb47d03ce456
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **36.8 MB (36769391 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:739c5ca68e5d1831443b1fd49785d33267813ba76b31f508ab254bc01e50f4d9`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["redis-server"]`

```dockerfile
# Thu, 05 Nov 2026 18:01:07 GMT
ADD alpine-minirootfs-3.22.8-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:01:07 GMT
CMD ["/bin/sh"]
# Fri, 04 Dec 2026 20:28:33 GMT
RUN set -eux; 	addgroup -S -g 1000 redis; 	adduser -S -G redis -u 999 redis # buildkit
# Fri, 04 Dec 2026 20:28:34 GMT
RUN set -eux; 	apk add --no-cache 		tzdata 		setpriv 	; # buildkit
# Fri, 04 Dec 2026 20:35:08 GMT
ENV REDIS_VERSION=8.4.9
# Fri, 04 Dec 2026 20:35:08 GMT
ARG REDIS_DOWNLOAD_URL=https://github.com/redis/redis/archive/refs/tags/8.4.9.tar.gz
# Fri, 04 Dec 2026 20:35:08 GMT
ARG REDIS_DOWNLOAD_SHA=384765acf473928d39f47fa29e6bc55a8fb13d4a8f5a29277e3d96db7e074d09
# Fri, 04 Dec 2026 20:35:08 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/archive/refs/tags/8.4.9.tar.gz REDIS_DOWNLOAD_SHA=384765acf473928d39f47fa29e6bc55a8fb13d4a8f5a29277e3d96db7e074d09
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		coreutils 		dpkg-dev dpkg 		gcc 		linux-headers 		make 		musl-dev 		openssl-dev 		g++; 		arch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	case "$arch" in 		'amd64') export BUILD_WITH_MODULES=yes; export INSTALL_RUST_TOOLCHAIN=yes; export DISABLE_WERRORS=yes ;; 		'arm64') export BUILD_WITH_MODULES=yes; export INSTALL_RUST_TOOLCHAIN=yes; export DISABLE_WERRORS=yes ;; 		*) echo >&2 "Modules are NOT supported! unsupported architecture: '$arch'"; export BUILD_WITH_MODULES=no ;; 	esac; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 	apk add --no-cache --virtual .module-build-deps 		autoconf 		automake 		bash 		bsd-compat-headers 		build-base 		cargo 		clang 		clang-static 		clang-libclang 		cmake 		curl 		g++ 		git 		libffi-dev 		libgcc 		libtool 		llvm-dev 		ncurses-dev 		openssh 		openssl  		py-virtualenv 		py3-cryptography 		py3-pip 		py3-virtualenv 		python3 		python3-dev 		rsync 		tar 		unzip 		which 		xsimd 		xz; 	fi; 		pip install -q --upgrade setuptools &&  pip install -q --upgrade pip && PIP_BREAK_SYSTEM_PACKAGES=1 pip install -q addict toml jinja2 ramp-packer ;	wget -O redis.tar.gz "$REDIS_DOWNLOAD_URL"; 	echo "$REDIS_DOWNLOAD_SHA *redis.tar.gz" | sha256sum -c -; 	mkdir -p /usr/src/redis; 	tar -xzf redis.tar.gz -C /usr/src/redis --strip-components=1; 	rm redis.tar.gz; 		grep -E '^ *createBoolConfig[(]"protected-mode",.*, *1 *,.*[)],$' /usr/src/redis/src/config.c; 	sed -ri 's!^( *createBoolConfig[(]"protected-mode",.*, *)1( *,.*[)],)$!\10\2!' /usr/src/redis/src/config.c; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *0 *,.*[)],$' /usr/src/redis/src/config.c; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	extraJemallocConfigureFlags="--build=$gnuArch"; 	dpkgArch="$(dpkg --print-architecture)"; 	case "${dpkgArch##*-}" in 		amd64 | i386 | x32) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=12" ;; 		*) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=16" ;; 	esac; 	extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-hugepage=21"; 	grep -F 'cd jemalloc && ./configure ' /usr/src/redis/deps/Makefile; 	sed -ri 's!cd jemalloc && ./configure !&'"$extraJemallocConfigureFlags"' !' /usr/src/redis/deps/Makefile; 	grep -F "cd jemalloc && ./configure $extraJemallocConfigureFlags " /usr/src/redis/deps/Makefile; 		export RUST_DYN_CRT=1; 	export BUILD_TLS=yes; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		make -C /usr/src/redis/modules/redisjson get_source; 		sed -i 's/^RUST_FLAGS=$/RUST_FLAGS += -C target-feature=-crt-static/' /usr/src/redis/modules/redisjson/src/Makefile ; 		grep -E 'RUST_FLAGS' /usr/src/redis/modules/redisjson/src/Makefile; 	fi; 	make -C /usr/src/redis -j "$(nproc)" all; 	make -C /usr/src/redis install; 	make -C /usr/src/redis distclean; 	rm -r /usr/src/redis; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .redis-rundeps $runDeps; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		apk del --no-network .module-build-deps; 	fi; 	apk del --no-network .build-deps; 	rm -rf ~/.cache ~/.gitconfig; 		redis-cli --version; 	redis-server --version; # buildkit
# Fri, 04 Dec 2026 20:35:08 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/archive/refs/tags/8.4.9.tar.gz REDIS_DOWNLOAD_SHA=384765acf473928d39f47fa29e6bc55a8fb13d4a8f5a29277e3d96db7e074d09
RUN mkdir /data && chown redis:redis /data # buildkit
# Fri, 04 Dec 2026 20:35:08 GMT
VOLUME [/data]
# Fri, 04 Dec 2026 20:35:08 GMT
WORKDIR /data
# Fri, 04 Dec 2026 20:35:08 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 04 Dec 2026 20:35:08 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 04 Dec 2026 20:35:08 GMT
EXPOSE map[6379/tcp:{}]
# Fri, 04 Dec 2026 20:35:08 GMT
CMD ["redis-server"]
```

-	Layers:
	-	`sha256:fea5b91588ca539ff8a89d7d5df6c6d65d6ab7bd89145ba57f32c302cf02ffbe`  
		Last Modified: Thu, 05 Nov 2026 18:01:13 GMT  
		Size: 4.1 MB (4127385 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0d3c2bf03dc285d2bc64b17cd00394d0824d21d6a72b4d2d3ccf67950e83b41c`  
		Last Modified: Fri, 04 Dec 2026 20:35:17 GMT  
		Size: 953.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4e5edd467a70408eabadc4c15f8ed8667edbf35fe9803a2ba1f0a4b0b0beadc2`  
		Last Modified: Fri, 04 Dec 2026 20:35:16 GMT  
		Size: 202.1 KB (202114 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:845426b8ed9243317a0a7ff31817174071ac7547692088bf57709c49223b67fe`  
		Last Modified: Fri, 04 Dec 2026 20:35:17 GMT  
		Size: 32.4 MB (32436626 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1f6e6dc7f50a5fd612dc56c674d81ab6cb999c157be725b1546c2f2670fae37d`  
		Last Modified: Fri, 04 Dec 2026 20:35:17 GMT  
		Size: 100.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c61149ddbaa8df0a5e96ea2847d2d2d08039d4040cfb1f76cbd8215f0cecaee0`  
		Last Modified: Fri, 04 Dec 2026 20:35:18 GMT  
		Size: 2.2 KB (2181 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `redis:8-alpine3.22` - unknown; unknown

```console
$ docker pull redis@sha256:0f8604596d3cb6ff7442106d9a09c7c2e11bee106a3258bf70c34b561d5b0333
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **499.0 KB (498991 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e05cb20ea5b007c634efd4e52e6fe142afbcda1936c36b38323c5e4548fe21eb`

```dockerfile
```

-	Layers:
	-	`sha256:02bcb670967a0698291530212b7f67acbaed72a675602c13f837cf023480c127`  
		Last Modified: Fri, 04 Dec 2026 20:35:16 GMT  
		Size: 468.4 KB (468429 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d37dca617a2405cc57795db0977beb7707dafe4eaca45be507eb82f16f8c8d4c`  
		Last Modified: Fri, 04 Dec 2026 20:35:17 GMT  
		Size: 30.6 KB (30562 bytes)  
		MIME: application/vnd.in-toto+json

### `redis:8-alpine3.22` - linux; 386

```console
$ docker pull redis@sha256:dbd6048a6c48d3d53a194c4442cadc80ecedd6e8043d6e19267bb954c912f87d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **20.5 MB (20497713 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:aaf15f69fe26c38b0188f434dff18db25abce3a457da31bb58e5b42c4b38a5a8`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["redis-server"]`

```dockerfile
# Thu, 05 Nov 2026 18:01:25 GMT
ADD alpine-minirootfs-3.22.8-x86.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:01:25 GMT
CMD ["/bin/sh"]
# Fri, 04 Dec 2026 20:28:41 GMT
RUN set -eux; 	addgroup -S -g 1000 redis; 	adduser -S -G redis -u 999 redis # buildkit
# Fri, 04 Dec 2026 20:28:42 GMT
RUN set -eux; 	apk add --no-cache 		tzdata 		setpriv 	; # buildkit
# Fri, 04 Dec 2026 20:29:40 GMT
ENV REDIS_VERSION=8.4.9
# Fri, 04 Dec 2026 20:29:40 GMT
ARG REDIS_DOWNLOAD_URL=https://github.com/redis/redis/archive/refs/tags/8.4.9.tar.gz
# Fri, 04 Dec 2026 20:29:40 GMT
ARG REDIS_DOWNLOAD_SHA=384765acf473928d39f47fa29e6bc55a8fb13d4a8f5a29277e3d96db7e074d09
# Fri, 04 Dec 2026 20:29:40 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/archive/refs/tags/8.4.9.tar.gz REDIS_DOWNLOAD_SHA=384765acf473928d39f47fa29e6bc55a8fb13d4a8f5a29277e3d96db7e074d09
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		coreutils 		dpkg-dev dpkg 		gcc 		linux-headers 		make 		musl-dev 		openssl-dev 		g++; 		arch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	case "$arch" in 		'amd64') export BUILD_WITH_MODULES=yes; export INSTALL_RUST_TOOLCHAIN=yes; export DISABLE_WERRORS=yes ;; 		'arm64') export BUILD_WITH_MODULES=yes; export INSTALL_RUST_TOOLCHAIN=yes; export DISABLE_WERRORS=yes ;; 		*) echo >&2 "Modules are NOT supported! unsupported architecture: '$arch'"; export BUILD_WITH_MODULES=no ;; 	esac; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 	apk add --no-cache --virtual .module-build-deps 		autoconf 		automake 		bash 		bsd-compat-headers 		build-base 		cargo 		clang 		clang-static 		clang-libclang 		cmake 		curl 		g++ 		git 		libffi-dev 		libgcc 		libtool 		llvm-dev 		ncurses-dev 		openssh 		openssl  		py-virtualenv 		py3-cryptography 		py3-pip 		py3-virtualenv 		python3 		python3-dev 		rsync 		tar 		unzip 		which 		xsimd 		xz; 	fi; 		pip install -q --upgrade setuptools &&  pip install -q --upgrade pip && PIP_BREAK_SYSTEM_PACKAGES=1 pip install -q addict toml jinja2 ramp-packer ;	wget -O redis.tar.gz "$REDIS_DOWNLOAD_URL"; 	echo "$REDIS_DOWNLOAD_SHA *redis.tar.gz" | sha256sum -c -; 	mkdir -p /usr/src/redis; 	tar -xzf redis.tar.gz -C /usr/src/redis --strip-components=1; 	rm redis.tar.gz; 		grep -E '^ *createBoolConfig[(]"protected-mode",.*, *1 *,.*[)],$' /usr/src/redis/src/config.c; 	sed -ri 's!^( *createBoolConfig[(]"protected-mode",.*, *)1( *,.*[)],)$!\10\2!' /usr/src/redis/src/config.c; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *0 *,.*[)],$' /usr/src/redis/src/config.c; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	extraJemallocConfigureFlags="--build=$gnuArch"; 	dpkgArch="$(dpkg --print-architecture)"; 	case "${dpkgArch##*-}" in 		amd64 | i386 | x32) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=12" ;; 		*) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=16" ;; 	esac; 	extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-hugepage=21"; 	grep -F 'cd jemalloc && ./configure ' /usr/src/redis/deps/Makefile; 	sed -ri 's!cd jemalloc && ./configure !&'"$extraJemallocConfigureFlags"' !' /usr/src/redis/deps/Makefile; 	grep -F "cd jemalloc && ./configure $extraJemallocConfigureFlags " /usr/src/redis/deps/Makefile; 		export RUST_DYN_CRT=1; 	export BUILD_TLS=yes; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		make -C /usr/src/redis/modules/redisjson get_source; 		sed -i 's/^RUST_FLAGS=$/RUST_FLAGS += -C target-feature=-crt-static/' /usr/src/redis/modules/redisjson/src/Makefile ; 		grep -E 'RUST_FLAGS' /usr/src/redis/modules/redisjson/src/Makefile; 	fi; 	make -C /usr/src/redis -j "$(nproc)" all; 	make -C /usr/src/redis install; 	make -C /usr/src/redis distclean; 	rm -r /usr/src/redis; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .redis-rundeps $runDeps; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		apk del --no-network .module-build-deps; 	fi; 	apk del --no-network .build-deps; 	rm -rf ~/.cache ~/.gitconfig; 		redis-cli --version; 	redis-server --version; # buildkit
# Fri, 04 Dec 2026 20:29:40 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/archive/refs/tags/8.4.9.tar.gz REDIS_DOWNLOAD_SHA=384765acf473928d39f47fa29e6bc55a8fb13d4a8f5a29277e3d96db7e074d09
RUN mkdir /data && chown redis:redis /data # buildkit
# Fri, 04 Dec 2026 20:29:40 GMT
VOLUME [/data]
# Fri, 04 Dec 2026 20:29:40 GMT
WORKDIR /data
# Fri, 04 Dec 2026 20:29:40 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 04 Dec 2026 20:29:40 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 04 Dec 2026 20:29:40 GMT
EXPOSE map[6379/tcp:{}]
# Fri, 04 Dec 2026 20:29:40 GMT
CMD ["redis-server"]
```

-	Layers:
	-	`sha256:5fd039ef8ccef5ed7275f159020694fbd23bd01317ed3a82428afbe0712175c8`  
		Last Modified: Thu, 05 Nov 2026 18:01:31 GMT  
		Size: 3.6 MB (3613476 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a66b7145ac196c52fc90e6df85e795f273d214882ba6e6892de73166fa15a1c5`  
		Last Modified: Fri, 04 Dec 2026 20:29:47 GMT  
		Size: 952.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:612235f518777afb58e4f4515ff7c41e9b3178a65129f2b1a327960c174e48d3`  
		Last Modified: Fri, 04 Dec 2026 20:29:47 GMT  
		Size: 200.7 KB (200709 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:19415d5cca3c0065d1d3aedd49560463ac6a88ec0cf3221eaba25cd0fac271c7`  
		Last Modified: Fri, 04 Dec 2026 20:29:48 GMT  
		Size: 16.7 MB (16680257 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ca57c1d15d1c215f03667a1318b2225f1744285648f5dc6056a8e4546127c4cb`  
		Last Modified: Fri, 04 Dec 2026 20:29:47 GMT  
		Size: 100.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a3e80f5fb8ec9d704971bf38e64b04c29c6580088b7e1e9bd4af6e57a4e1e068`  
		Last Modified: Fri, 04 Dec 2026 20:29:48 GMT  
		Size: 2.2 KB (2187 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `redis:8-alpine3.22` - unknown; unknown

```console
$ docker pull redis@sha256:4f196902d2772c967c5eefd5a0ad2153601dd59640b13e93e314a3e09c3e7770
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **498.7 KB (498661 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bfe963a2743ada27d8204173585f06f3989d04b973ad34e82ec34cec151260c8`

```dockerfile
```

-	Layers:
	-	`sha256:8e37ac3582061d5a287361fd3fac655b3a7a104af129e42c307f56a93df9c8fb`  
		Last Modified: Fri, 04 Dec 2026 20:29:47 GMT  
		Size: 468.3 KB (468320 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3494b98be778cc8e35c33dcfd946500d184dee6c5fa46dce62bf71db18bcccf2`  
		Last Modified: Fri, 04 Dec 2026 20:29:47 GMT  
		Size: 30.3 KB (30341 bytes)  
		MIME: application/vnd.in-toto+json

### `redis:8-alpine3.22` - linux; ppc64le

```console
$ docker pull redis@sha256:e5240d27f053788b552f9756b5bca59f826f16b8aa63b3242b11ecffc4b78917
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **21.9 MB (21902145 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:68a7faaf93bce3ef22361bc7b6fe49d6c0626b32885d2c31b4b400f2f43fd8dd`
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
# Fri, 04 Dec 2026 20:38:31 GMT
ENV REDIS_VERSION=8.4.9
# Fri, 04 Dec 2026 20:38:31 GMT
ARG REDIS_DOWNLOAD_URL=https://github.com/redis/redis/archive/refs/tags/8.4.9.tar.gz
# Fri, 04 Dec 2026 20:38:31 GMT
ARG REDIS_DOWNLOAD_SHA=384765acf473928d39f47fa29e6bc55a8fb13d4a8f5a29277e3d96db7e074d09
# Fri, 04 Dec 2026 20:38:31 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/archive/refs/tags/8.4.9.tar.gz REDIS_DOWNLOAD_SHA=384765acf473928d39f47fa29e6bc55a8fb13d4a8f5a29277e3d96db7e074d09
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		coreutils 		dpkg-dev dpkg 		gcc 		linux-headers 		make 		musl-dev 		openssl-dev 		g++; 		arch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	case "$arch" in 		'amd64') export BUILD_WITH_MODULES=yes; export INSTALL_RUST_TOOLCHAIN=yes; export DISABLE_WERRORS=yes ;; 		'arm64') export BUILD_WITH_MODULES=yes; export INSTALL_RUST_TOOLCHAIN=yes; export DISABLE_WERRORS=yes ;; 		*) echo >&2 "Modules are NOT supported! unsupported architecture: '$arch'"; export BUILD_WITH_MODULES=no ;; 	esac; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 	apk add --no-cache --virtual .module-build-deps 		autoconf 		automake 		bash 		bsd-compat-headers 		build-base 		cargo 		clang 		clang-static 		clang-libclang 		cmake 		curl 		g++ 		git 		libffi-dev 		libgcc 		libtool 		llvm-dev 		ncurses-dev 		openssh 		openssl  		py-virtualenv 		py3-cryptography 		py3-pip 		py3-virtualenv 		python3 		python3-dev 		rsync 		tar 		unzip 		which 		xsimd 		xz; 	fi; 		pip install -q --upgrade setuptools &&  pip install -q --upgrade pip && PIP_BREAK_SYSTEM_PACKAGES=1 pip install -q addict toml jinja2 ramp-packer ;	wget -O redis.tar.gz "$REDIS_DOWNLOAD_URL"; 	echo "$REDIS_DOWNLOAD_SHA *redis.tar.gz" | sha256sum -c -; 	mkdir -p /usr/src/redis; 	tar -xzf redis.tar.gz -C /usr/src/redis --strip-components=1; 	rm redis.tar.gz; 		grep -E '^ *createBoolConfig[(]"protected-mode",.*, *1 *,.*[)],$' /usr/src/redis/src/config.c; 	sed -ri 's!^( *createBoolConfig[(]"protected-mode",.*, *)1( *,.*[)],)$!\10\2!' /usr/src/redis/src/config.c; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *0 *,.*[)],$' /usr/src/redis/src/config.c; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	extraJemallocConfigureFlags="--build=$gnuArch"; 	dpkgArch="$(dpkg --print-architecture)"; 	case "${dpkgArch##*-}" in 		amd64 | i386 | x32) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=12" ;; 		*) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=16" ;; 	esac; 	extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-hugepage=21"; 	grep -F 'cd jemalloc && ./configure ' /usr/src/redis/deps/Makefile; 	sed -ri 's!cd jemalloc && ./configure !&'"$extraJemallocConfigureFlags"' !' /usr/src/redis/deps/Makefile; 	grep -F "cd jemalloc && ./configure $extraJemallocConfigureFlags " /usr/src/redis/deps/Makefile; 		export RUST_DYN_CRT=1; 	export BUILD_TLS=yes; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		make -C /usr/src/redis/modules/redisjson get_source; 		sed -i 's/^RUST_FLAGS=$/RUST_FLAGS += -C target-feature=-crt-static/' /usr/src/redis/modules/redisjson/src/Makefile ; 		grep -E 'RUST_FLAGS' /usr/src/redis/modules/redisjson/src/Makefile; 	fi; 	make -C /usr/src/redis -j "$(nproc)" all; 	make -C /usr/src/redis install; 	make -C /usr/src/redis distclean; 	rm -r /usr/src/redis; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .redis-rundeps $runDeps; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		apk del --no-network .module-build-deps; 	fi; 	apk del --no-network .build-deps; 	rm -rf ~/.cache ~/.gitconfig; 		redis-cli --version; 	redis-server --version; # buildkit
# Fri, 04 Dec 2026 20:38:31 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/archive/refs/tags/8.4.9.tar.gz REDIS_DOWNLOAD_SHA=384765acf473928d39f47fa29e6bc55a8fb13d4a8f5a29277e3d96db7e074d09
RUN mkdir /data && chown redis:redis /data # buildkit
# Fri, 04 Dec 2026 20:38:31 GMT
VOLUME [/data]
# Fri, 04 Dec 2026 20:38:31 GMT
WORKDIR /data
# Fri, 04 Dec 2026 20:38:31 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 04 Dec 2026 20:38:31 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 04 Dec 2026 20:38:31 GMT
EXPOSE map[6379/tcp:{}]
# Fri, 04 Dec 2026 20:38:31 GMT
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
	-	`sha256:2c195eb9dcf5a74cae240a266510bd195d3e7c9a80234a6a55cf232e1da36473`  
		Last Modified: Fri, 04 Dec 2026 20:38:47 GMT  
		Size: 18.0 MB (17970227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8aa8ac4c84069dcc521af3f82fef2a46ad30bb91c899a13bde145efdd65f3ae5`  
		Last Modified: Fri, 04 Dec 2026 20:38:47 GMT  
		Size: 101.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:240158da06b9be5ee19ec88e9f717e3d42142ddb44e8b06c9f4f4b84ed1853b0`  
		Last Modified: Fri, 04 Dec 2026 20:38:48 GMT  
		Size: 2.2 KB (2186 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `redis:8-alpine3.22` - unknown; unknown

```console
$ docker pull redis@sha256:ee0518161cae2382a0355944d4581cf6bbbff3b93267b21126c58abfcc15f207
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **496.9 KB (496901 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:940aeda3e7d6dbbe96257b720b69526dcdf1e36bd6bf06ec912b25c8108ddbf2`

```dockerfile
```

-	Layers:
	-	`sha256:d92e5171dae4a45440735366205e894b834208fc41ffa3d735344f4bb453e34e`  
		Last Modified: Fri, 04 Dec 2026 20:38:46 GMT  
		Size: 466.4 KB (466450 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:550622ec7b24fdc6cfc68c6262422f0743e9e220839e2ca1e9ac34c5c830e1a4`  
		Last Modified: Fri, 04 Dec 2026 20:38:46 GMT  
		Size: 30.5 KB (30451 bytes)  
		MIME: application/vnd.in-toto+json

### `redis:8-alpine3.22` - linux; riscv64

```console
$ docker pull redis@sha256:e25132e3dd53f43747c5b96c8f0dc4e24518f8668749b95e36a3cccb3ec74a38
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.8 MB (17794425 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ad441eb35beb0a981375910a2322a26a26bcb18e48b28d2af9b358314b1adafa`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["redis-server"]`

```dockerfile
# Sun, 08 Nov 2026 12:38:25 GMT
ADD alpine-minirootfs-3.22.8-riscv64.tar.gz / # buildkit
# Sun, 08 Nov 2026 12:38:25 GMT
CMD ["/bin/sh"]
# Wed, 11 Nov 2026 21:04:43 GMT
RUN set -eux; 	addgroup -S -g 1000 redis; 	adduser -S -G redis -u 999 redis # buildkit
# Wed, 11 Nov 2026 21:04:48 GMT
RUN set -eux; 	apk add --no-cache 		tzdata 		setpriv 	; # buildkit
# Wed, 11 Nov 2026 21:22:45 GMT
ENV REDIS_VERSION=8.4.8
# Wed, 11 Nov 2026 21:22:45 GMT
ARG REDIS_DOWNLOAD_URL=https://github.com/redis/redis/archive/refs/tags/8.4.8.tar.gz
# Wed, 11 Nov 2026 21:22:45 GMT
ARG REDIS_DOWNLOAD_SHA=540ea095ead87cf9eb1cfd3788287a16c180e95997bdda7cfebca106d9f5284d
# Wed, 11 Nov 2026 21:22:45 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/archive/refs/tags/8.4.8.tar.gz REDIS_DOWNLOAD_SHA=540ea095ead87cf9eb1cfd3788287a16c180e95997bdda7cfebca106d9f5284d
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		coreutils 		dpkg-dev dpkg 		gcc 		linux-headers 		make 		musl-dev 		openssl-dev 		g++; 		arch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	case "$arch" in 		'amd64') export BUILD_WITH_MODULES=yes; export INSTALL_RUST_TOOLCHAIN=yes; export DISABLE_WERRORS=yes ;; 		'arm64') export BUILD_WITH_MODULES=yes; export INSTALL_RUST_TOOLCHAIN=yes; export DISABLE_WERRORS=yes ;; 		*) echo >&2 "Modules are NOT supported! unsupported architecture: '$arch'"; export BUILD_WITH_MODULES=no ;; 	esac; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 	apk add --no-cache --virtual .module-build-deps 		autoconf 		automake 		bash 		bsd-compat-headers 		build-base 		cargo 		clang 		clang-static 		clang-libclang 		cmake 		curl 		g++ 		git 		libffi-dev 		libgcc 		libtool 		llvm-dev 		ncurses-dev 		openssh 		openssl  		py-virtualenv 		py3-cryptography 		py3-pip 		py3-virtualenv 		python3 		python3-dev 		rsync 		tar 		unzip 		which 		xsimd 		xz; 	fi; 		pip install -q --upgrade setuptools &&  pip install -q --upgrade pip && PIP_BREAK_SYSTEM_PACKAGES=1 pip install -q addict toml jinja2 ramp-packer ;	wget -O redis.tar.gz "$REDIS_DOWNLOAD_URL"; 	echo "$REDIS_DOWNLOAD_SHA *redis.tar.gz" | sha256sum -c -; 	mkdir -p /usr/src/redis; 	tar -xzf redis.tar.gz -C /usr/src/redis --strip-components=1; 	rm redis.tar.gz; 		grep -E '^ *createBoolConfig[(]"protected-mode",.*, *1 *,.*[)],$' /usr/src/redis/src/config.c; 	sed -ri 's!^( *createBoolConfig[(]"protected-mode",.*, *)1( *,.*[)],)$!\10\2!' /usr/src/redis/src/config.c; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *0 *,.*[)],$' /usr/src/redis/src/config.c; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	extraJemallocConfigureFlags="--build=$gnuArch"; 	dpkgArch="$(dpkg --print-architecture)"; 	case "${dpkgArch##*-}" in 		amd64 | i386 | x32) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=12" ;; 		*) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=16" ;; 	esac; 	extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-hugepage=21"; 	grep -F 'cd jemalloc && ./configure ' /usr/src/redis/deps/Makefile; 	sed -ri 's!cd jemalloc && ./configure !&'"$extraJemallocConfigureFlags"' !' /usr/src/redis/deps/Makefile; 	grep -F "cd jemalloc && ./configure $extraJemallocConfigureFlags " /usr/src/redis/deps/Makefile; 		export RUST_DYN_CRT=1; 	export BUILD_TLS=yes; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		make -C /usr/src/redis/modules/redisjson get_source; 		sed -i 's/^RUST_FLAGS=$/RUST_FLAGS += -C target-feature=-crt-static/' /usr/src/redis/modules/redisjson/src/Makefile ; 		grep -E 'RUST_FLAGS' /usr/src/redis/modules/redisjson/src/Makefile; 	fi; 	make -C /usr/src/redis -j "$(nproc)" all; 	make -C /usr/src/redis install; 	make -C /usr/src/redis distclean; 	rm -r /usr/src/redis; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .redis-rundeps $runDeps; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		apk del --no-network .module-build-deps; 	fi; 	apk del --no-network .build-deps; 	rm -rf ~/.cache ~/.gitconfig; 		redis-cli --version; 	redis-server --version; # buildkit
# Wed, 11 Nov 2026 21:22:45 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/archive/refs/tags/8.4.8.tar.gz REDIS_DOWNLOAD_SHA=540ea095ead87cf9eb1cfd3788287a16c180e95997bdda7cfebca106d9f5284d
RUN mkdir /data && chown redis:redis /data # buildkit
# Wed, 11 Nov 2026 21:22:45 GMT
VOLUME [/data]
# Wed, 11 Nov 2026 21:22:45 GMT
WORKDIR /data
# Wed, 11 Nov 2026 21:22:46 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Wed, 11 Nov 2026 21:22:46 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Wed, 11 Nov 2026 21:22:46 GMT
EXPOSE map[6379/tcp:{}]
# Wed, 11 Nov 2026 21:22:46 GMT
CMD ["redis-server"]
```

-	Layers:
	-	`sha256:89533e1a1a5a89d7e2d7d280a92bc335cdd20828db19882bac5a6d9678e1c409`  
		Last Modified: Sun, 08 Nov 2026 12:39:00 GMT  
		Size: 3.5 MB (3512926 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a865ef8c7403f058dea03d9e7bb79ef79eb45aeb82d6014f164af1380ebe6ff0`  
		Last Modified: Wed, 11 Nov 2026 21:23:46 GMT  
		Size: 950.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f2a0d0950887fdd480f11b927b3e00014406612cbf2611fd583c2b585a38d796`  
		Last Modified: Wed, 11 Nov 2026 21:23:45 GMT  
		Size: 200.4 KB (200426 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:adbc4db508892487f77a321354a0ffac3b8ae845b4f2d2f0ba84c6849637c09d`  
		Last Modified: Wed, 11 Nov 2026 21:23:48 GMT  
		Size: 14.1 MB (14077884 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0df39f41be667d55242d5d77565ac83d9077b459af13b38847816cab59f88603`  
		Last Modified: Wed, 11 Nov 2026 21:23:46 GMT  
		Size: 100.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f7aee57fa4ce6b115539ea11709e52e6b59dad0a04be6c8089bf0dcf686d5cc`  
		Last Modified: Wed, 11 Nov 2026 21:23:47 GMT  
		Size: 2.1 KB (2107 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `redis:8-alpine3.22` - unknown; unknown

```console
$ docker pull redis@sha256:eab6b308cc3141ed750957ba2cfb003634d7b218053ebbd7ed6642e9d276bdd2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **496.9 KB (496891 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5443277c15e8bfa2afc65c0b082682b8733e26e24c3e72ba35fbb25cb1f7e09b`

```dockerfile
```

-	Layers:
	-	`sha256:a49203f497d1d0e899d37f760dbbc31a0c7a18692bbf16a1f0b57cd034009c76`  
		Last Modified: Wed, 11 Nov 2026 21:23:46 GMT  
		Size: 466.4 KB (466440 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:23db3cc99aaa60a4f4f9a30fac9b8bd8100e9255d072dc99d856e78b74278245`  
		Last Modified: Wed, 11 Nov 2026 21:23:45 GMT  
		Size: 30.5 KB (30451 bytes)  
		MIME: application/vnd.in-toto+json

### `redis:8-alpine3.22` - linux; s390x

```console
$ docker pull redis@sha256:b15a6ed489f2ebc1773dae06e7f1849e8887fa03a7dffdbe6b8f9b30d85470a7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **21.5 MB (21471226 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e732f0cd7fd790d50ca3f1d19cd7c32f80faed9eee510c31b5e3ca6804c3bbcc`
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
# Fri, 04 Dec 2026 20:32:18 GMT
ENV REDIS_VERSION=8.4.9
# Fri, 04 Dec 2026 20:32:18 GMT
ARG REDIS_DOWNLOAD_URL=https://github.com/redis/redis/archive/refs/tags/8.4.9.tar.gz
# Fri, 04 Dec 2026 20:32:18 GMT
ARG REDIS_DOWNLOAD_SHA=384765acf473928d39f47fa29e6bc55a8fb13d4a8f5a29277e3d96db7e074d09
# Fri, 04 Dec 2026 20:32:18 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/archive/refs/tags/8.4.9.tar.gz REDIS_DOWNLOAD_SHA=384765acf473928d39f47fa29e6bc55a8fb13d4a8f5a29277e3d96db7e074d09
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		coreutils 		dpkg-dev dpkg 		gcc 		linux-headers 		make 		musl-dev 		openssl-dev 		g++; 		arch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	case "$arch" in 		'amd64') export BUILD_WITH_MODULES=yes; export INSTALL_RUST_TOOLCHAIN=yes; export DISABLE_WERRORS=yes ;; 		'arm64') export BUILD_WITH_MODULES=yes; export INSTALL_RUST_TOOLCHAIN=yes; export DISABLE_WERRORS=yes ;; 		*) echo >&2 "Modules are NOT supported! unsupported architecture: '$arch'"; export BUILD_WITH_MODULES=no ;; 	esac; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 	apk add --no-cache --virtual .module-build-deps 		autoconf 		automake 		bash 		bsd-compat-headers 		build-base 		cargo 		clang 		clang-static 		clang-libclang 		cmake 		curl 		g++ 		git 		libffi-dev 		libgcc 		libtool 		llvm-dev 		ncurses-dev 		openssh 		openssl  		py-virtualenv 		py3-cryptography 		py3-pip 		py3-virtualenv 		python3 		python3-dev 		rsync 		tar 		unzip 		which 		xsimd 		xz; 	fi; 		pip install -q --upgrade setuptools &&  pip install -q --upgrade pip && PIP_BREAK_SYSTEM_PACKAGES=1 pip install -q addict toml jinja2 ramp-packer ;	wget -O redis.tar.gz "$REDIS_DOWNLOAD_URL"; 	echo "$REDIS_DOWNLOAD_SHA *redis.tar.gz" | sha256sum -c -; 	mkdir -p /usr/src/redis; 	tar -xzf redis.tar.gz -C /usr/src/redis --strip-components=1; 	rm redis.tar.gz; 		grep -E '^ *createBoolConfig[(]"protected-mode",.*, *1 *,.*[)],$' /usr/src/redis/src/config.c; 	sed -ri 's!^( *createBoolConfig[(]"protected-mode",.*, *)1( *,.*[)],)$!\10\2!' /usr/src/redis/src/config.c; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *0 *,.*[)],$' /usr/src/redis/src/config.c; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	extraJemallocConfigureFlags="--build=$gnuArch"; 	dpkgArch="$(dpkg --print-architecture)"; 	case "${dpkgArch##*-}" in 		amd64 | i386 | x32) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=12" ;; 		*) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=16" ;; 	esac; 	extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-hugepage=21"; 	grep -F 'cd jemalloc && ./configure ' /usr/src/redis/deps/Makefile; 	sed -ri 's!cd jemalloc && ./configure !&'"$extraJemallocConfigureFlags"' !' /usr/src/redis/deps/Makefile; 	grep -F "cd jemalloc && ./configure $extraJemallocConfigureFlags " /usr/src/redis/deps/Makefile; 		export RUST_DYN_CRT=1; 	export BUILD_TLS=yes; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		make -C /usr/src/redis/modules/redisjson get_source; 		sed -i 's/^RUST_FLAGS=$/RUST_FLAGS += -C target-feature=-crt-static/' /usr/src/redis/modules/redisjson/src/Makefile ; 		grep -E 'RUST_FLAGS' /usr/src/redis/modules/redisjson/src/Makefile; 	fi; 	make -C /usr/src/redis -j "$(nproc)" all; 	make -C /usr/src/redis install; 	make -C /usr/src/redis distclean; 	rm -r /usr/src/redis; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .redis-rundeps $runDeps; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		apk del --no-network .module-build-deps; 	fi; 	apk del --no-network .build-deps; 	rm -rf ~/.cache ~/.gitconfig; 		redis-cli --version; 	redis-server --version; # buildkit
# Fri, 04 Dec 2026 20:32:18 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/archive/refs/tags/8.4.9.tar.gz REDIS_DOWNLOAD_SHA=384765acf473928d39f47fa29e6bc55a8fb13d4a8f5a29277e3d96db7e074d09
RUN mkdir /data && chown redis:redis /data # buildkit
# Fri, 04 Dec 2026 20:32:18 GMT
VOLUME [/data]
# Fri, 04 Dec 2026 20:32:19 GMT
WORKDIR /data
# Fri, 04 Dec 2026 20:32:19 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 04 Dec 2026 20:32:19 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 04 Dec 2026 20:32:19 GMT
EXPOSE map[6379/tcp:{}]
# Fri, 04 Dec 2026 20:32:19 GMT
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
	-	`sha256:b60dc7273b69d51e08e757ba0cf769061cec526461ed57a6143dbc0d84cd7035`  
		Last Modified: Fri, 04 Dec 2026 20:32:30 GMT  
		Size: 17.6 MB (17622313 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0c0cdac56d981984279342d758c950f5c3d0b6654b2556a7646539495d362ab5`  
		Last Modified: Fri, 04 Dec 2026 20:32:30 GMT  
		Size: 100.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f4085d9d0061dfbb41e9f4f5699596fa7c8bd5e04f68b4fdbc4d571127766709`  
		Last Modified: Fri, 04 Dec 2026 20:32:31 GMT  
		Size: 2.2 KB (2187 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `redis:8-alpine3.22` - unknown; unknown

```console
$ docker pull redis@sha256:03051f5c0a376ee877e1ed2f0083f2c84d90d5e60bce3b2ac29ce3d2ad52f171
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **496.8 KB (496793 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:664217636a5c5c9675220f3f65164a2f8c1c4be53da2d7e2ce60e53674b624f0`

```dockerfile
```

-	Layers:
	-	`sha256:ddf2a79cfb0cf555a05f5450f3c41dcc0cc9abb5afb7703d0ec262a25d466193`  
		Last Modified: Fri, 04 Dec 2026 20:32:30 GMT  
		Size: 466.4 KB (466404 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8f8d7dc8177c07114ec6ed429564c81dc78f9c20f84e9227e2dba376b1063424`  
		Last Modified: Fri, 04 Dec 2026 20:32:30 GMT  
		Size: 30.4 KB (30389 bytes)  
		MIME: application/vnd.in-toto+json
