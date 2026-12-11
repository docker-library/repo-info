## `redis:8-alpine3.23`

```console
$ docker pull redis@sha256:7c001f908c1ff6b7cb87fabf75dce17abea4de0f4a4a1e26d94a43a7c2a4ddb2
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

### `redis:8-alpine3.23` - linux; amd64

```console
$ docker pull redis@sha256:784c64a831a6005c2f37c2a3442beb9713360aa91f4c8c89e85af2a0e8428c1d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **45.4 MB (45418002 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0b68d5fc1c2e9a1dcea0d03f96ee079e5fc6ba1fe3b4e10cd3b8ce52e044d629`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["redis-server"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:51 GMT
ADD alpine-minirootfs-3.23.8-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:51 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 18:02:23 GMT
RUN set -eux; 	addgroup -S -g 1000 redis; 	adduser -S -G redis -u 999 redis # buildkit
# Tue, 08 Dec 2026 18:02:24 GMT
RUN set -eux; 	apk add --no-cache 		tzdata 		setpriv 	; # buildkit
# Tue, 08 Dec 2026 18:21:30 GMT
ENV REDIS_VERSION=8.12.2
# Tue, 08 Dec 2026 18:21:30 GMT
ARG REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.2/redis-full-8.12.2.tar.gz
# Tue, 08 Dec 2026 18:21:30 GMT
ARG REDIS_DOWNLOAD_SHA=29541480b7c953f555e18f0405fa3444a4df60e0140fcbfb7064d151b528d29a
# Tue, 08 Dec 2026 18:21:30 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.2/redis-full-8.12.2.tar.gz REDIS_DOWNLOAD_SHA=29541480b7c953f555e18f0405fa3444a4df60e0140fcbfb7064d151b528d29a
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		coreutils 		dpkg-dev dpkg 		gcc 		linux-headers 		make 		musl-dev 		openssl-dev 		zstd-dev 		g++; 		arch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	case "$arch" in 		'amd64' | 'arm64') BUILD_WITH_MODULES=yes ;; 		*) echo >&2 "Modules are NOT supported! unsupported architecture: '$arch'"; BUILD_WITH_MODULES=no ;; 	esac; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 	apk add --no-cache --virtual .module-build-deps 		autoconf 		automake 		bash 		bsd-compat-headers 		build-base 		cargo 		clang21 		clang21-static 		clang21-libclang 		cmake 		curl 		g++ 		git 		libffi-dev 		libgcc 		libtool 		llvm21-dev 		lld21 		ncurses-dev 		openssh 		openssl  		py-virtualenv 		py3-cryptography 		py3-pip 		py3-virtualenv 		python3 		python3-dev 		rsync 		tar 		unzip 		which 		xsimd 		xz; 	fi; 		pip install -q --upgrade setuptools &&  pip install -q --upgrade pip && PIP_BREAK_SYSTEM_PACKAGES=1 pip install -q addict toml jinja2 ramp-packer ;	wget -O redis.tar.gz "$REDIS_DOWNLOAD_URL"; 	echo "$REDIS_DOWNLOAD_SHA *redis.tar.gz" | sha256sum -c -; 	mkdir -p /usr/src/redis; 	tar -xzf redis.tar.gz -C /usr/src/redis --strip-components=1; 	rm redis.tar.gz; 		grep -E '^ *createBoolConfig[(]"protected-mode",.*, *1 *,.*[)],$' /usr/src/redis/src/config.c; 	sed -ri 's!^( *createBoolConfig[(]"protected-mode",.*, *)1( *,.*[)],)$!\10\2!' /usr/src/redis/src/config.c; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *0 *,.*[)],$' /usr/src/redis/src/config.c; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	extraJemallocConfigureFlags="--build=$gnuArch"; 	dpkgArch="$(dpkg --print-architecture)"; 	case "${dpkgArch##*-}" in 		amd64 | i386 | x32) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=12" ;; 		*) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=16" ;; 	esac; 	extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-hugepage=21"; 	grep -F 'cd jemalloc && ./configure ' /usr/src/redis/deps/Makefile; 	sed -ri 's!cd jemalloc && ./configure !&'"$extraJemallocConfigureFlags"' !' /usr/src/redis/deps/Makefile; 	grep -F "cd jemalloc && ./configure $extraJemallocConfigureFlags " /usr/src/redis/deps/Makefile; 		export RUST_DYN_CRT=1; 	export PATH="/usr/lib/llvm21/bin:$PATH"; 	export BUILD_TLS=yes; 	export BUILD_COMPRESSION=yes; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		export LTO=1; 		make -C /usr/src/redis/modules install-rust INSTALL_RUST_TOOLCHAIN=yes; 		make -C /usr/src/redis -j "$(nproc)" deploy; 		make -C /usr/src/redis/modules uninstall-rust INSTALL_RUST_TOOLCHAIN=yes; 	else 		make -C /usr/src/redis -j "$(nproc)" deploy redis; 	fi; 	rm -r /usr/src/redis; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .redis-rundeps $runDeps; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		apk del --no-network .module-build-deps; 	fi; 	apk del --no-network .build-deps; 	rm -rf ~/.cache ~/.gitconfig; 		redis-cli --version; 	redis-server --version; # buildkit
# Tue, 08 Dec 2026 18:21:30 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.2/redis-full-8.12.2.tar.gz REDIS_DOWNLOAD_SHA=29541480b7c953f555e18f0405fa3444a4df60e0140fcbfb7064d151b528d29a
RUN mkdir /data && chown redis:redis /data # buildkit
# Tue, 08 Dec 2026 18:21:30 GMT
WORKDIR /data
# Tue, 08 Dec 2026 18:21:30 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 18:21:30 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 18:21:30 GMT
EXPOSE map[6379/tcp:{}]
# Tue, 08 Dec 2026 18:21:30 GMT
CMD ["redis-server"]
```

-	Layers:
	-	`sha256:74c614fb2c68574f50c582dcc9c18c46618bd6ff2019768190aacfb861ce51d2`  
		Last Modified: Thu, 05 Nov 2026 18:00:58 GMT  
		Size: 3.9 MB (3852589 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:541e7115be5c2694238a7dc39c287a630fff37471817cbefa005a02a29429461`  
		Last Modified: Tue, 08 Dec 2026 18:21:41 GMT  
		Size: 949.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:be6911281b5840decf257ce0b56e60cd2de2cde2723b196918f41653fcbcd186`  
		Last Modified: Tue, 08 Dec 2026 18:21:41 GMT  
		Size: 201.0 KB (201046 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fab26aba83d987a58b47d9980f2ceb18ccbd74a605d520d315b5583fdf914a01`  
		Last Modified: Tue, 08 Dec 2026 18:21:42 GMT  
		Size: 41.4 MB (41361104 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f576f7c3a9cf04994ee6420464417bf3a08ec6cfa754ec27f93d3d5ee87b51f2`  
		Last Modified: Tue, 08 Dec 2026 18:21:41 GMT  
		Size: 99.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ca5e9f77f69e208f7f023a7f6072fbc6d938ca3ec42a21d33a17cc594282ecdc`  
		Last Modified: Tue, 08 Dec 2026 18:21:42 GMT  
		Size: 2.2 KB (2183 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `redis:8-alpine3.23` - unknown; unknown

```console
$ docker pull redis@sha256:6ea2b218b52eb9da58909cd95a8e8ea240bee1eeac64b9f9554fc755dda9a2fa
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **502.0 KB (502022 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8fbec947ed1d30a909ef315ee2a26c2250185388ce9627c443f84637382f1afb`

```dockerfile
```

-	Layers:
	-	`sha256:a17ebae9b79a19ab4c108e7a7862fe86a718ca51c1bb3619b27a9de01f75850f`  
		Last Modified: Tue, 08 Dec 2026 18:21:41 GMT  
		Size: 470.7 KB (470724 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6a889b3d127ba6b07c96c9a2054badbe949544839f41d438370aeb2b4e657e9a`  
		Last Modified: Tue, 08 Dec 2026 18:21:41 GMT  
		Size: 31.3 KB (31298 bytes)  
		MIME: application/vnd.in-toto+json

### `redis:8-alpine3.23` - linux; arm variant v6

```console
$ docker pull redis@sha256:8292a0acb6a368c6cd6f5e3941a926321911259af85154a7042374715bc76cd8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **22.3 MB (22273967 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:74e528f530fae1a964fa28a90a31afa141549b4e5799dd7e7fb872eda0d1ec78`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["redis-server"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:48 GMT
ADD alpine-minirootfs-3.23.8-armhf.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:48 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 18:04:26 GMT
RUN set -eux; 	addgroup -S -g 1000 redis; 	adduser -S -G redis -u 999 redis # buildkit
# Tue, 08 Dec 2026 18:04:27 GMT
RUN set -eux; 	apk add --no-cache 		tzdata 		setpriv 	; # buildkit
# Tue, 08 Dec 2026 18:05:57 GMT
ENV REDIS_VERSION=8.12.2
# Tue, 08 Dec 2026 18:05:57 GMT
ARG REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.2/redis-full-8.12.2.tar.gz
# Tue, 08 Dec 2026 18:05:57 GMT
ARG REDIS_DOWNLOAD_SHA=29541480b7c953f555e18f0405fa3444a4df60e0140fcbfb7064d151b528d29a
# Tue, 08 Dec 2026 18:05:57 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.2/redis-full-8.12.2.tar.gz REDIS_DOWNLOAD_SHA=29541480b7c953f555e18f0405fa3444a4df60e0140fcbfb7064d151b528d29a
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		coreutils 		dpkg-dev dpkg 		gcc 		linux-headers 		make 		musl-dev 		openssl-dev 		zstd-dev 		g++; 		arch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	case "$arch" in 		'amd64' | 'arm64') BUILD_WITH_MODULES=yes ;; 		*) echo >&2 "Modules are NOT supported! unsupported architecture: '$arch'"; BUILD_WITH_MODULES=no ;; 	esac; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 	apk add --no-cache --virtual .module-build-deps 		autoconf 		automake 		bash 		bsd-compat-headers 		build-base 		cargo 		clang21 		clang21-static 		clang21-libclang 		cmake 		curl 		g++ 		git 		libffi-dev 		libgcc 		libtool 		llvm21-dev 		lld21 		ncurses-dev 		openssh 		openssl  		py-virtualenv 		py3-cryptography 		py3-pip 		py3-virtualenv 		python3 		python3-dev 		rsync 		tar 		unzip 		which 		xsimd 		xz; 	fi; 		pip install -q --upgrade setuptools &&  pip install -q --upgrade pip && PIP_BREAK_SYSTEM_PACKAGES=1 pip install -q addict toml jinja2 ramp-packer ;	wget -O redis.tar.gz "$REDIS_DOWNLOAD_URL"; 	echo "$REDIS_DOWNLOAD_SHA *redis.tar.gz" | sha256sum -c -; 	mkdir -p /usr/src/redis; 	tar -xzf redis.tar.gz -C /usr/src/redis --strip-components=1; 	rm redis.tar.gz; 		grep -E '^ *createBoolConfig[(]"protected-mode",.*, *1 *,.*[)],$' /usr/src/redis/src/config.c; 	sed -ri 's!^( *createBoolConfig[(]"protected-mode",.*, *)1( *,.*[)],)$!\10\2!' /usr/src/redis/src/config.c; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *0 *,.*[)],$' /usr/src/redis/src/config.c; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	extraJemallocConfigureFlags="--build=$gnuArch"; 	dpkgArch="$(dpkg --print-architecture)"; 	case "${dpkgArch##*-}" in 		amd64 | i386 | x32) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=12" ;; 		*) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=16" ;; 	esac; 	extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-hugepage=21"; 	grep -F 'cd jemalloc && ./configure ' /usr/src/redis/deps/Makefile; 	sed -ri 's!cd jemalloc && ./configure !&'"$extraJemallocConfigureFlags"' !' /usr/src/redis/deps/Makefile; 	grep -F "cd jemalloc && ./configure $extraJemallocConfigureFlags " /usr/src/redis/deps/Makefile; 		export RUST_DYN_CRT=1; 	export PATH="/usr/lib/llvm21/bin:$PATH"; 	export BUILD_TLS=yes; 	export BUILD_COMPRESSION=yes; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		export LTO=1; 		make -C /usr/src/redis/modules install-rust INSTALL_RUST_TOOLCHAIN=yes; 		make -C /usr/src/redis -j "$(nproc)" deploy; 		make -C /usr/src/redis/modules uninstall-rust INSTALL_RUST_TOOLCHAIN=yes; 	else 		make -C /usr/src/redis -j "$(nproc)" deploy redis; 	fi; 	rm -r /usr/src/redis; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .redis-rundeps $runDeps; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		apk del --no-network .module-build-deps; 	fi; 	apk del --no-network .build-deps; 	rm -rf ~/.cache ~/.gitconfig; 		redis-cli --version; 	redis-server --version; # buildkit
# Tue, 08 Dec 2026 18:05:57 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.2/redis-full-8.12.2.tar.gz REDIS_DOWNLOAD_SHA=29541480b7c953f555e18f0405fa3444a4df60e0140fcbfb7064d151b528d29a
RUN mkdir /data && chown redis:redis /data # buildkit
# Tue, 08 Dec 2026 18:05:57 GMT
WORKDIR /data
# Tue, 08 Dec 2026 18:05:57 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 18:05:57 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 18:05:57 GMT
EXPOSE map[6379/tcp:{}]
# Tue, 08 Dec 2026 18:05:57 GMT
CMD ["redis-server"]
```

-	Layers:
	-	`sha256:b22a9f01e2b4344ccf6266372fb95f531c3368429fa307b63d5591463dce4ab6`  
		Last Modified: Thu, 05 Nov 2026 18:00:53 GMT  
		Size: 3.6 MB (3558251 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4006d72d19126ff445a02c5d59052efd36fa9735f1af659eef1721e53780893c`  
		Last Modified: Tue, 08 Dec 2026 18:06:03 GMT  
		Size: 949.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3a22ee50b69ec210a7a3a7d9619dbb8e5f03bc3f03242afad7f07a6f0dfd9363`  
		Last Modified: Tue, 08 Dec 2026 18:06:03 GMT  
		Size: 201.3 KB (201329 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c319ac8e160d3210351a3eeaff6ea40ca15b235a706a96263953831aeabbd45b`  
		Last Modified: Tue, 08 Dec 2026 18:06:03 GMT  
		Size: 18.5 MB (18511125 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:73f13a8b1351d510579a439b99f158845abb2b634d16dbe642814eb87e29fe27`  
		Last Modified: Tue, 08 Dec 2026 18:06:03 GMT  
		Size: 99.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f50b653b403645fb12514cb49a6871f9f03a41263e2da00ac175a6c21d1e649a`  
		Last Modified: Tue, 08 Dec 2026 18:06:04 GMT  
		Size: 2.2 KB (2182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `redis:8-alpine3.23` - unknown; unknown

```console
$ docker pull redis@sha256:f5465a8d79eeb6b8959302ce8ce96b57d5a382a68d8f7f81a27b82c68f8fbf7c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **31.2 KB (31234 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:34a210a40ffbdcba6f21e4df1e6bb5f4412c30099ec63b23243dd1eb083466fd`

```dockerfile
```

-	Layers:
	-	`sha256:a9970f18cf89af9e8426cef104eff05c5b810fe827f37e4fd4ff7ef96ee566d6`  
		Last Modified: Tue, 08 Dec 2026 18:06:03 GMT  
		Size: 31.2 KB (31234 bytes)  
		MIME: application/vnd.in-toto+json

### `redis:8-alpine3.23` - linux; arm variant v7

```console
$ docker pull redis@sha256:eb31b91a1893e86370a57d9dc9eca843df38b15dd44a1cb4ccfb504ca22d9f26
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **21.6 MB (21572634 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4fc249bdc05cb2f64a396abd587201f0d4f2d6fab0be8f065ce0bf835a1d571b`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["redis-server"]`

```dockerfile
# Thu, 05 Nov 2026 18:01:17 GMT
ADD alpine-minirootfs-3.23.8-armv7.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:01:17 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 18:03:56 GMT
RUN set -eux; 	addgroup -S -g 1000 redis; 	adduser -S -G redis -u 999 redis # buildkit
# Tue, 08 Dec 2026 18:03:57 GMT
RUN set -eux; 	apk add --no-cache 		tzdata 		setpriv 	; # buildkit
# Tue, 08 Dec 2026 18:05:28 GMT
ENV REDIS_VERSION=8.12.2
# Tue, 08 Dec 2026 18:05:28 GMT
ARG REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.2/redis-full-8.12.2.tar.gz
# Tue, 08 Dec 2026 18:05:28 GMT
ARG REDIS_DOWNLOAD_SHA=29541480b7c953f555e18f0405fa3444a4df60e0140fcbfb7064d151b528d29a
# Tue, 08 Dec 2026 18:05:28 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.2/redis-full-8.12.2.tar.gz REDIS_DOWNLOAD_SHA=29541480b7c953f555e18f0405fa3444a4df60e0140fcbfb7064d151b528d29a
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		coreutils 		dpkg-dev dpkg 		gcc 		linux-headers 		make 		musl-dev 		openssl-dev 		zstd-dev 		g++; 		arch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	case "$arch" in 		'amd64' | 'arm64') BUILD_WITH_MODULES=yes ;; 		*) echo >&2 "Modules are NOT supported! unsupported architecture: '$arch'"; BUILD_WITH_MODULES=no ;; 	esac; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 	apk add --no-cache --virtual .module-build-deps 		autoconf 		automake 		bash 		bsd-compat-headers 		build-base 		cargo 		clang21 		clang21-static 		clang21-libclang 		cmake 		curl 		g++ 		git 		libffi-dev 		libgcc 		libtool 		llvm21-dev 		lld21 		ncurses-dev 		openssh 		openssl  		py-virtualenv 		py3-cryptography 		py3-pip 		py3-virtualenv 		python3 		python3-dev 		rsync 		tar 		unzip 		which 		xsimd 		xz; 	fi; 		pip install -q --upgrade setuptools &&  pip install -q --upgrade pip && PIP_BREAK_SYSTEM_PACKAGES=1 pip install -q addict toml jinja2 ramp-packer ;	wget -O redis.tar.gz "$REDIS_DOWNLOAD_URL"; 	echo "$REDIS_DOWNLOAD_SHA *redis.tar.gz" | sha256sum -c -; 	mkdir -p /usr/src/redis; 	tar -xzf redis.tar.gz -C /usr/src/redis --strip-components=1; 	rm redis.tar.gz; 		grep -E '^ *createBoolConfig[(]"protected-mode",.*, *1 *,.*[)],$' /usr/src/redis/src/config.c; 	sed -ri 's!^( *createBoolConfig[(]"protected-mode",.*, *)1( *,.*[)],)$!\10\2!' /usr/src/redis/src/config.c; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *0 *,.*[)],$' /usr/src/redis/src/config.c; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	extraJemallocConfigureFlags="--build=$gnuArch"; 	dpkgArch="$(dpkg --print-architecture)"; 	case "${dpkgArch##*-}" in 		amd64 | i386 | x32) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=12" ;; 		*) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=16" ;; 	esac; 	extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-hugepage=21"; 	grep -F 'cd jemalloc && ./configure ' /usr/src/redis/deps/Makefile; 	sed -ri 's!cd jemalloc && ./configure !&'"$extraJemallocConfigureFlags"' !' /usr/src/redis/deps/Makefile; 	grep -F "cd jemalloc && ./configure $extraJemallocConfigureFlags " /usr/src/redis/deps/Makefile; 		export RUST_DYN_CRT=1; 	export PATH="/usr/lib/llvm21/bin:$PATH"; 	export BUILD_TLS=yes; 	export BUILD_COMPRESSION=yes; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		export LTO=1; 		make -C /usr/src/redis/modules install-rust INSTALL_RUST_TOOLCHAIN=yes; 		make -C /usr/src/redis -j "$(nproc)" deploy; 		make -C /usr/src/redis/modules uninstall-rust INSTALL_RUST_TOOLCHAIN=yes; 	else 		make -C /usr/src/redis -j "$(nproc)" deploy redis; 	fi; 	rm -r /usr/src/redis; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .redis-rundeps $runDeps; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		apk del --no-network .module-build-deps; 	fi; 	apk del --no-network .build-deps; 	rm -rf ~/.cache ~/.gitconfig; 		redis-cli --version; 	redis-server --version; # buildkit
# Tue, 08 Dec 2026 18:05:28 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.2/redis-full-8.12.2.tar.gz REDIS_DOWNLOAD_SHA=29541480b7c953f555e18f0405fa3444a4df60e0140fcbfb7064d151b528d29a
RUN mkdir /data && chown redis:redis /data # buildkit
# Tue, 08 Dec 2026 18:05:28 GMT
WORKDIR /data
# Tue, 08 Dec 2026 18:05:28 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 18:05:28 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 18:05:28 GMT
EXPOSE map[6379/tcp:{}]
# Tue, 08 Dec 2026 18:05:28 GMT
CMD ["redis-server"]
```

-	Layers:
	-	`sha256:2715a345c82dd389382733a6d4282bdbb8950eed4bdb95c4a8e332b6b5d8adf5`  
		Last Modified: Thu, 05 Nov 2026 18:01:23 GMT  
		Size: 3.3 MB (3266828 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e4d36aa8fcf306c42f48bd187b4c3c4725882433b9b432ae6d7b750f0300c15b`  
		Last Modified: Tue, 08 Dec 2026 18:05:35 GMT  
		Size: 949.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7ff464e5aa3f6b7b6fe0651ef9f3376175a4bd5d97b0efb6fa02c17b66f4be10`  
		Last Modified: Tue, 08 Dec 2026 18:05:36 GMT  
		Size: 199.6 KB (199641 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6d4a0f7d82e1f70b82c1d8bd868eb870eb702b10cf8abe9b37c40507ad21170c`  
		Last Modified: Tue, 08 Dec 2026 18:05:36 GMT  
		Size: 18.1 MB (18102904 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:beb234d6c94df09cc34d74e2eb717f7dac5f2e9cb522dbe82932517e11855ee3`  
		Last Modified: Tue, 08 Dec 2026 18:05:35 GMT  
		Size: 99.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aaa6ba15cc2b9781101dc8ccb032f9058347e749a3752d2c182911eb0aad130b`  
		Last Modified: Tue, 08 Dec 2026 18:05:37 GMT  
		Size: 2.2 KB (2181 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `redis:8-alpine3.23` - unknown; unknown

```console
$ docker pull redis@sha256:463a95160c46c57441d59f6ffc78af95644251f31c2c55c326bdd5d8b948808a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **499.6 KB (499607 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cabe7f0d7bbff7ae44fa5f30b439ad0e29eebfa8aebc9d072bc4ba979a805966`

```dockerfile
```

-	Layers:
	-	`sha256:b001cc767f4b1c12a8e7981e7db9ae1047a94c0641c5b7e9dabc686a74cdd75a`  
		Last Modified: Tue, 08 Dec 2026 18:05:36 GMT  
		Size: 468.2 KB (468158 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ed90eb4fbcb08024aeeee5549abc24ad7c4f34986f5d3eb40644d40e5ad7d20d`  
		Last Modified: Tue, 08 Dec 2026 18:05:36 GMT  
		Size: 31.4 KB (31449 bytes)  
		MIME: application/vnd.in-toto+json

### `redis:8-alpine3.23` - linux; arm64 variant v8

```console
$ docker pull redis@sha256:7477cffdefe5e4f27fc5ed5856e1a67c0e8748c31b0913c91d5012184c7acbb6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **45.3 MB (45254077 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:31809a2a9162194b8e5874aef3551d0275fd9808669bed2106e3c1bccaf1ea92`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["redis-server"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:48 GMT
ADD alpine-minirootfs-3.23.8-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:48 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 18:11:25 GMT
RUN set -eux; 	addgroup -S -g 1000 redis; 	adduser -S -G redis -u 999 redis # buildkit
# Tue, 08 Dec 2026 18:11:26 GMT
RUN set -eux; 	apk add --no-cache 		tzdata 		setpriv 	; # buildkit
# Tue, 08 Dec 2026 18:23:11 GMT
ENV REDIS_VERSION=8.12.2
# Tue, 08 Dec 2026 18:23:11 GMT
ARG REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.2/redis-full-8.12.2.tar.gz
# Tue, 08 Dec 2026 18:23:11 GMT
ARG REDIS_DOWNLOAD_SHA=29541480b7c953f555e18f0405fa3444a4df60e0140fcbfb7064d151b528d29a
# Tue, 08 Dec 2026 18:23:11 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.2/redis-full-8.12.2.tar.gz REDIS_DOWNLOAD_SHA=29541480b7c953f555e18f0405fa3444a4df60e0140fcbfb7064d151b528d29a
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		coreutils 		dpkg-dev dpkg 		gcc 		linux-headers 		make 		musl-dev 		openssl-dev 		zstd-dev 		g++; 		arch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	case "$arch" in 		'amd64' | 'arm64') BUILD_WITH_MODULES=yes ;; 		*) echo >&2 "Modules are NOT supported! unsupported architecture: '$arch'"; BUILD_WITH_MODULES=no ;; 	esac; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 	apk add --no-cache --virtual .module-build-deps 		autoconf 		automake 		bash 		bsd-compat-headers 		build-base 		cargo 		clang21 		clang21-static 		clang21-libclang 		cmake 		curl 		g++ 		git 		libffi-dev 		libgcc 		libtool 		llvm21-dev 		lld21 		ncurses-dev 		openssh 		openssl  		py-virtualenv 		py3-cryptography 		py3-pip 		py3-virtualenv 		python3 		python3-dev 		rsync 		tar 		unzip 		which 		xsimd 		xz; 	fi; 		pip install -q --upgrade setuptools &&  pip install -q --upgrade pip && PIP_BREAK_SYSTEM_PACKAGES=1 pip install -q addict toml jinja2 ramp-packer ;	wget -O redis.tar.gz "$REDIS_DOWNLOAD_URL"; 	echo "$REDIS_DOWNLOAD_SHA *redis.tar.gz" | sha256sum -c -; 	mkdir -p /usr/src/redis; 	tar -xzf redis.tar.gz -C /usr/src/redis --strip-components=1; 	rm redis.tar.gz; 		grep -E '^ *createBoolConfig[(]"protected-mode",.*, *1 *,.*[)],$' /usr/src/redis/src/config.c; 	sed -ri 's!^( *createBoolConfig[(]"protected-mode",.*, *)1( *,.*[)],)$!\10\2!' /usr/src/redis/src/config.c; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *0 *,.*[)],$' /usr/src/redis/src/config.c; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	extraJemallocConfigureFlags="--build=$gnuArch"; 	dpkgArch="$(dpkg --print-architecture)"; 	case "${dpkgArch##*-}" in 		amd64 | i386 | x32) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=12" ;; 		*) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=16" ;; 	esac; 	extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-hugepage=21"; 	grep -F 'cd jemalloc && ./configure ' /usr/src/redis/deps/Makefile; 	sed -ri 's!cd jemalloc && ./configure !&'"$extraJemallocConfigureFlags"' !' /usr/src/redis/deps/Makefile; 	grep -F "cd jemalloc && ./configure $extraJemallocConfigureFlags " /usr/src/redis/deps/Makefile; 		export RUST_DYN_CRT=1; 	export PATH="/usr/lib/llvm21/bin:$PATH"; 	export BUILD_TLS=yes; 	export BUILD_COMPRESSION=yes; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		export LTO=1; 		make -C /usr/src/redis/modules install-rust INSTALL_RUST_TOOLCHAIN=yes; 		make -C /usr/src/redis -j "$(nproc)" deploy; 		make -C /usr/src/redis/modules uninstall-rust INSTALL_RUST_TOOLCHAIN=yes; 	else 		make -C /usr/src/redis -j "$(nproc)" deploy redis; 	fi; 	rm -r /usr/src/redis; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .redis-rundeps $runDeps; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		apk del --no-network .module-build-deps; 	fi; 	apk del --no-network .build-deps; 	rm -rf ~/.cache ~/.gitconfig; 		redis-cli --version; 	redis-server --version; # buildkit
# Tue, 08 Dec 2026 18:23:11 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.2/redis-full-8.12.2.tar.gz REDIS_DOWNLOAD_SHA=29541480b7c953f555e18f0405fa3444a4df60e0140fcbfb7064d151b528d29a
RUN mkdir /data && chown redis:redis /data # buildkit
# Tue, 08 Dec 2026 18:23:11 GMT
WORKDIR /data
# Tue, 08 Dec 2026 18:23:11 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 18:23:11 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 18:23:11 GMT
EXPOSE map[6379/tcp:{}]
# Tue, 08 Dec 2026 18:23:11 GMT
CMD ["redis-server"]
```

-	Layers:
	-	`sha256:0aeae9e5c96856ad8a51ac2a81bf4ce73766c2199992b92fd9302dd7ec7a38de`  
		Last Modified: Thu, 05 Nov 2026 18:00:56 GMT  
		Size: 4.2 MB (4190221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:13fa0cbbdf8a737b7b24bfd806e1030c540096ac1b807a03c31fee9b3ac2c042`  
		Last Modified: Tue, 08 Dec 2026 18:23:22 GMT  
		Size: 949.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f325527261253a99ee7eec4b2a0d12bb7a8a0a55a310c5b07241549ccfd6b52`  
		Last Modified: Tue, 08 Dec 2026 18:23:22 GMT  
		Size: 203.0 KB (202979 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:15025b4fbc096fd5d4b5ca3babb45ae469c24753771600b3b5af64ef6f2387f3`  
		Last Modified: Tue, 08 Dec 2026 18:23:23 GMT  
		Size: 40.9 MB (40857613 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:05af56ae379399beb99f02e27c7f988a2dc17a095841f3b32dae51269660293e`  
		Last Modified: Tue, 08 Dec 2026 18:23:22 GMT  
		Size: 100.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d88a682155d9ee98010293f3bd63f9ec8a2821adfb97d32b56de68475268409f`  
		Last Modified: Tue, 08 Dec 2026 18:23:23 GMT  
		Size: 2.2 KB (2183 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `redis:8-alpine3.23` - unknown; unknown

```console
$ docker pull redis@sha256:d0228e022868a2971bc2bb2bb008bc533cedd351dea306a0288ec9166b5e8b53
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **501.7 KB (501676 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e79ae0a4dec8eefe51888407880ac7e3129c434c9f3479bfede2c4b4154f1ac5`

```dockerfile
```

-	Layers:
	-	`sha256:804449fcfb16160a274c72405d80dbd9fcbd3a0fdfb6bb9898b089d85612623d`  
		Last Modified: Tue, 08 Dec 2026 18:23:22 GMT  
		Size: 470.2 KB (470178 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1c6ddfa1fcdb7c550b59b82a21fae5681830a9350260216cc1a34698aa346a94`  
		Last Modified: Tue, 08 Dec 2026 18:23:22 GMT  
		Size: 31.5 KB (31498 bytes)  
		MIME: application/vnd.in-toto+json

### `redis:8-alpine3.23` - linux; 386

```console
$ docker pull redis@sha256:e47ab90d3bda7abf4dc63ffc73b5e1875fb860fc9c8e0f7cece361b15a382f25
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **22.3 MB (22287153 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8251cee0e3470808a7dea4e149ee720c1982d3da9baf9895c678ec9beacee9d7`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["redis-server"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:53 GMT
ADD alpine-minirootfs-3.23.8-x86.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:53 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 18:03:56 GMT
RUN set -eux; 	addgroup -S -g 1000 redis; 	adduser -S -G redis -u 999 redis # buildkit
# Tue, 08 Dec 2026 18:03:57 GMT
RUN set -eux; 	apk add --no-cache 		tzdata 		setpriv 	; # buildkit
# Tue, 08 Dec 2026 18:05:28 GMT
ENV REDIS_VERSION=8.12.2
# Tue, 08 Dec 2026 18:05:28 GMT
ARG REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.2/redis-full-8.12.2.tar.gz
# Tue, 08 Dec 2026 18:05:28 GMT
ARG REDIS_DOWNLOAD_SHA=29541480b7c953f555e18f0405fa3444a4df60e0140fcbfb7064d151b528d29a
# Tue, 08 Dec 2026 18:05:28 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.2/redis-full-8.12.2.tar.gz REDIS_DOWNLOAD_SHA=29541480b7c953f555e18f0405fa3444a4df60e0140fcbfb7064d151b528d29a
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		coreutils 		dpkg-dev dpkg 		gcc 		linux-headers 		make 		musl-dev 		openssl-dev 		zstd-dev 		g++; 		arch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	case "$arch" in 		'amd64' | 'arm64') BUILD_WITH_MODULES=yes ;; 		*) echo >&2 "Modules are NOT supported! unsupported architecture: '$arch'"; BUILD_WITH_MODULES=no ;; 	esac; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 	apk add --no-cache --virtual .module-build-deps 		autoconf 		automake 		bash 		bsd-compat-headers 		build-base 		cargo 		clang21 		clang21-static 		clang21-libclang 		cmake 		curl 		g++ 		git 		libffi-dev 		libgcc 		libtool 		llvm21-dev 		lld21 		ncurses-dev 		openssh 		openssl  		py-virtualenv 		py3-cryptography 		py3-pip 		py3-virtualenv 		python3 		python3-dev 		rsync 		tar 		unzip 		which 		xsimd 		xz; 	fi; 		pip install -q --upgrade setuptools &&  pip install -q --upgrade pip && PIP_BREAK_SYSTEM_PACKAGES=1 pip install -q addict toml jinja2 ramp-packer ;	wget -O redis.tar.gz "$REDIS_DOWNLOAD_URL"; 	echo "$REDIS_DOWNLOAD_SHA *redis.tar.gz" | sha256sum -c -; 	mkdir -p /usr/src/redis; 	tar -xzf redis.tar.gz -C /usr/src/redis --strip-components=1; 	rm redis.tar.gz; 		grep -E '^ *createBoolConfig[(]"protected-mode",.*, *1 *,.*[)],$' /usr/src/redis/src/config.c; 	sed -ri 's!^( *createBoolConfig[(]"protected-mode",.*, *)1( *,.*[)],)$!\10\2!' /usr/src/redis/src/config.c; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *0 *,.*[)],$' /usr/src/redis/src/config.c; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	extraJemallocConfigureFlags="--build=$gnuArch"; 	dpkgArch="$(dpkg --print-architecture)"; 	case "${dpkgArch##*-}" in 		amd64 | i386 | x32) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=12" ;; 		*) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=16" ;; 	esac; 	extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-hugepage=21"; 	grep -F 'cd jemalloc && ./configure ' /usr/src/redis/deps/Makefile; 	sed -ri 's!cd jemalloc && ./configure !&'"$extraJemallocConfigureFlags"' !' /usr/src/redis/deps/Makefile; 	grep -F "cd jemalloc && ./configure $extraJemallocConfigureFlags " /usr/src/redis/deps/Makefile; 		export RUST_DYN_CRT=1; 	export PATH="/usr/lib/llvm21/bin:$PATH"; 	export BUILD_TLS=yes; 	export BUILD_COMPRESSION=yes; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		export LTO=1; 		make -C /usr/src/redis/modules install-rust INSTALL_RUST_TOOLCHAIN=yes; 		make -C /usr/src/redis -j "$(nproc)" deploy; 		make -C /usr/src/redis/modules uninstall-rust INSTALL_RUST_TOOLCHAIN=yes; 	else 		make -C /usr/src/redis -j "$(nproc)" deploy redis; 	fi; 	rm -r /usr/src/redis; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .redis-rundeps $runDeps; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		apk del --no-network .module-build-deps; 	fi; 	apk del --no-network .build-deps; 	rm -rf ~/.cache ~/.gitconfig; 		redis-cli --version; 	redis-server --version; # buildkit
# Tue, 08 Dec 2026 18:05:28 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.2/redis-full-8.12.2.tar.gz REDIS_DOWNLOAD_SHA=29541480b7c953f555e18f0405fa3444a4df60e0140fcbfb7064d151b528d29a
RUN mkdir /data && chown redis:redis /data # buildkit
# Tue, 08 Dec 2026 18:05:28 GMT
WORKDIR /data
# Tue, 08 Dec 2026 18:05:28 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 18:05:28 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 18:05:28 GMT
EXPOSE map[6379/tcp:{}]
# Tue, 08 Dec 2026 18:05:28 GMT
CMD ["redis-server"]
```

-	Layers:
	-	`sha256:f309c88c3cc61c27380090cef0250ee55a628e7b1f4670cb85c9621668452bc6`  
		Last Modified: Thu, 05 Nov 2026 18:00:59 GMT  
		Size: 3.7 MB (3678580 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5ebc57a35c9ab0c7a581eff4aa1db6590f0a000598ee703564326688ec279f88`  
		Last Modified: Tue, 08 Dec 2026 18:05:35 GMT  
		Size: 949.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6d594c471909ed6c4ee40e253e02ae435f6caf9dc4226796c1868d810212fea4`  
		Last Modified: Tue, 08 Dec 2026 18:05:35 GMT  
		Size: 201.7 KB (201694 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d215b2870de9772d8c936a77b706609ed564d6d8cf7edc4ac2e7c07c4dbf4daf`  
		Last Modified: Tue, 08 Dec 2026 18:05:36 GMT  
		Size: 18.4 MB (18403618 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:beb234d6c94df09cc34d74e2eb717f7dac5f2e9cb522dbe82932517e11855ee3`  
		Last Modified: Tue, 08 Dec 2026 18:05:35 GMT  
		Size: 99.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:efc2086e66c555e59ac796d4d29d487213f3631a9ae99a267a0a0f114aefd827`  
		Last Modified: Tue, 08 Dec 2026 18:05:37 GMT  
		Size: 2.2 KB (2181 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `redis:8-alpine3.23` - unknown; unknown

```console
$ docker pull redis@sha256:1215f9fec099b047f1e61ff289f9d7fff26e2b00a1f5eed9e678f440d3bf63ae
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **496.9 KB (496945 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:84a2ba3f704385a881545ae5c5566aac807edbec6729ad4259d64cf00b689437`

```dockerfile
```

-	Layers:
	-	`sha256:177865daeb408da45ded72cc944437d5dbc3d837d740cc349303e7a78832d0a7`  
		Last Modified: Tue, 08 Dec 2026 18:05:36 GMT  
		Size: 465.7 KB (465705 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:897584423cf4ae4aa849a948c6f4bab1455d163e59b49a3ab6c24eb688a27ff5`  
		Last Modified: Tue, 08 Dec 2026 18:05:36 GMT  
		Size: 31.2 KB (31240 bytes)  
		MIME: application/vnd.in-toto+json

### `redis:8-alpine3.23` - linux; ppc64le

```console
$ docker pull redis@sha256:e99768b066879f12b48ec0f5b4de4efe4a0bce9f541bb7992ec3701239245b50
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **24.1 MB (24131623 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:70c231e3765d06955edf07e75ed1adc44ac406597251357f320d6dc9d1cca4ae`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["redis-server"]`

```dockerfile
# Thu, 05 Nov 2026 20:43:47 GMT
ADD alpine-minirootfs-3.23.8-ppc64le.tar.gz / # buildkit
# Thu, 05 Nov 2026 20:43:47 GMT
CMD ["/bin/sh"]
# Fri, 04 Dec 2026 20:26:24 GMT
RUN set -eux; 	addgroup -S -g 1000 redis; 	adduser -S -G redis -u 999 redis # buildkit
# Fri, 04 Dec 2026 20:26:26 GMT
RUN set -eux; 	apk add --no-cache 		tzdata 		setpriv 	; # buildkit
# Tue, 08 Dec 2026 18:09:09 GMT
ENV REDIS_VERSION=8.12.2
# Tue, 08 Dec 2026 18:09:09 GMT
ARG REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.2/redis-full-8.12.2.tar.gz
# Tue, 08 Dec 2026 18:09:09 GMT
ARG REDIS_DOWNLOAD_SHA=29541480b7c953f555e18f0405fa3444a4df60e0140fcbfb7064d151b528d29a
# Tue, 08 Dec 2026 18:09:09 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.2/redis-full-8.12.2.tar.gz REDIS_DOWNLOAD_SHA=29541480b7c953f555e18f0405fa3444a4df60e0140fcbfb7064d151b528d29a
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		coreutils 		dpkg-dev dpkg 		gcc 		linux-headers 		make 		musl-dev 		openssl-dev 		zstd-dev 		g++; 		arch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	case "$arch" in 		'amd64' | 'arm64') BUILD_WITH_MODULES=yes ;; 		*) echo >&2 "Modules are NOT supported! unsupported architecture: '$arch'"; BUILD_WITH_MODULES=no ;; 	esac; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 	apk add --no-cache --virtual .module-build-deps 		autoconf 		automake 		bash 		bsd-compat-headers 		build-base 		cargo 		clang21 		clang21-static 		clang21-libclang 		cmake 		curl 		g++ 		git 		libffi-dev 		libgcc 		libtool 		llvm21-dev 		lld21 		ncurses-dev 		openssh 		openssl  		py-virtualenv 		py3-cryptography 		py3-pip 		py3-virtualenv 		python3 		python3-dev 		rsync 		tar 		unzip 		which 		xsimd 		xz; 	fi; 		pip install -q --upgrade setuptools &&  pip install -q --upgrade pip && PIP_BREAK_SYSTEM_PACKAGES=1 pip install -q addict toml jinja2 ramp-packer ;	wget -O redis.tar.gz "$REDIS_DOWNLOAD_URL"; 	echo "$REDIS_DOWNLOAD_SHA *redis.tar.gz" | sha256sum -c -; 	mkdir -p /usr/src/redis; 	tar -xzf redis.tar.gz -C /usr/src/redis --strip-components=1; 	rm redis.tar.gz; 		grep -E '^ *createBoolConfig[(]"protected-mode",.*, *1 *,.*[)],$' /usr/src/redis/src/config.c; 	sed -ri 's!^( *createBoolConfig[(]"protected-mode",.*, *)1( *,.*[)],)$!\10\2!' /usr/src/redis/src/config.c; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *0 *,.*[)],$' /usr/src/redis/src/config.c; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	extraJemallocConfigureFlags="--build=$gnuArch"; 	dpkgArch="$(dpkg --print-architecture)"; 	case "${dpkgArch##*-}" in 		amd64 | i386 | x32) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=12" ;; 		*) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=16" ;; 	esac; 	extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-hugepage=21"; 	grep -F 'cd jemalloc && ./configure ' /usr/src/redis/deps/Makefile; 	sed -ri 's!cd jemalloc && ./configure !&'"$extraJemallocConfigureFlags"' !' /usr/src/redis/deps/Makefile; 	grep -F "cd jemalloc && ./configure $extraJemallocConfigureFlags " /usr/src/redis/deps/Makefile; 		export RUST_DYN_CRT=1; 	export PATH="/usr/lib/llvm21/bin:$PATH"; 	export BUILD_TLS=yes; 	export BUILD_COMPRESSION=yes; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		export LTO=1; 		make -C /usr/src/redis/modules install-rust INSTALL_RUST_TOOLCHAIN=yes; 		make -C /usr/src/redis -j "$(nproc)" deploy; 		make -C /usr/src/redis/modules uninstall-rust INSTALL_RUST_TOOLCHAIN=yes; 	else 		make -C /usr/src/redis -j "$(nproc)" deploy redis; 	fi; 	rm -r /usr/src/redis; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .redis-rundeps $runDeps; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		apk del --no-network .module-build-deps; 	fi; 	apk del --no-network .build-deps; 	rm -rf ~/.cache ~/.gitconfig; 		redis-cli --version; 	redis-server --version; # buildkit
# Tue, 08 Dec 2026 18:09:10 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.2/redis-full-8.12.2.tar.gz REDIS_DOWNLOAD_SHA=29541480b7c953f555e18f0405fa3444a4df60e0140fcbfb7064d151b528d29a
RUN mkdir /data && chown redis:redis /data # buildkit
# Tue, 08 Dec 2026 18:09:10 GMT
WORKDIR /data
# Tue, 08 Dec 2026 18:09:10 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 18:09:10 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 18:09:10 GMT
EXPOSE map[6379/tcp:{}]
# Tue, 08 Dec 2026 18:09:10 GMT
CMD ["redis-server"]
```

-	Layers:
	-	`sha256:6f9768cc5f6423f8942751565e49e2e8feab6597d57ab26efd88d8959ad0f0f5`  
		Last Modified: Thu, 05 Nov 2026 20:43:59 GMT  
		Size: 3.8 MB (3819006 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f986f42f74f6ca91d93e0cb16782fbc350bc17573fbb18845da1541bb08bec74`  
		Last Modified: Fri, 04 Dec 2026 20:28:51 GMT  
		Size: 951.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:10621f5b7ee23f40c89ca553e8f165ac62d90d942aa6f0a071bd35f84a98f6e2`  
		Last Modified: Fri, 04 Dec 2026 20:28:51 GMT  
		Size: 204.0 KB (204032 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1ad7978f23e8e914cf4fb8c0d26b2aa37eae91e0d94b46b1ddaa8ab62d78c5d9`  
		Last Modified: Tue, 08 Dec 2026 18:09:29 GMT  
		Size: 20.1 MB (20105314 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6730c814ee77f5cda0a22782c7c302dc80d43cf4888e5f585765458d9b948b1b`  
		Last Modified: Tue, 08 Dec 2026 18:09:28 GMT  
		Size: 101.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e17c735720f59b9a98072e85c1a5879350525afc903bd08cb70f96c1c4faa672`  
		Last Modified: Tue, 08 Dec 2026 18:09:28 GMT  
		Size: 2.2 KB (2187 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `redis:8-alpine3.23` - unknown; unknown

```console
$ docker pull redis@sha256:cd618380e197132e38b126945e733e24f8af926d6e5e75875c087a7366c63969
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **496.5 KB (496532 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8636cf0dab83b75afdb0b4863bae552e803abb9f49ed77717dab61746e5b2655`

```dockerfile
```

-	Layers:
	-	`sha256:ed70c0ba08b8cad8aed3006207841e5f8487bd635dc8a5d5ecf77f60c30b5ad4`  
		Last Modified: Tue, 08 Dec 2026 18:09:28 GMT  
		Size: 465.2 KB (465157 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a15de73c580d8dc0e9aac35b79654979bc2a1d489517be7990c7d7607cc9754c`  
		Last Modified: Tue, 08 Dec 2026 18:09:28 GMT  
		Size: 31.4 KB (31375 bytes)  
		MIME: application/vnd.in-toto+json

### `redis:8-alpine3.23` - linux; riscv64

```console
$ docker pull redis@sha256:4370ece08d08295e4dd8b13f881d0066a1808cdfb59e36315cea36d5e07cae89
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **24.3 MB (24284724 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:eb9497a6b9b5641081bc98b860afcb5eb60569571d746c5ab8b34858c0cdb6d5`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["redis-server"]`

```dockerfile
# Sun, 08 Nov 2026 12:36:05 GMT
ADD alpine-minirootfs-3.23.8-riscv64.tar.gz / # buildkit
# Sun, 08 Nov 2026 12:36:05 GMT
CMD ["/bin/sh"]
# Sat, 05 Dec 2026 05:49:03 GMT
RUN set -eux; 	addgroup -S -g 1000 redis; 	adduser -S -G redis -u 999 redis # buildkit
# Sat, 05 Dec 2026 05:49:07 GMT
RUN set -eux; 	apk add --no-cache 		tzdata 		setpriv 	; # buildkit
# Thu, 10 Dec 2026 23:43:55 GMT
ENV REDIS_VERSION=8.12.2
# Thu, 10 Dec 2026 23:43:55 GMT
ARG REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.2/redis-full-8.12.2.tar.gz
# Thu, 10 Dec 2026 23:43:55 GMT
ARG REDIS_DOWNLOAD_SHA=29541480b7c953f555e18f0405fa3444a4df60e0140fcbfb7064d151b528d29a
# Thu, 10 Dec 2026 23:43:55 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.2/redis-full-8.12.2.tar.gz REDIS_DOWNLOAD_SHA=29541480b7c953f555e18f0405fa3444a4df60e0140fcbfb7064d151b528d29a
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		coreutils 		dpkg-dev dpkg 		gcc 		linux-headers 		make 		musl-dev 		openssl-dev 		zstd-dev 		g++; 		arch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	case "$arch" in 		'amd64' | 'arm64') BUILD_WITH_MODULES=yes ;; 		*) echo >&2 "Modules are NOT supported! unsupported architecture: '$arch'"; BUILD_WITH_MODULES=no ;; 	esac; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 	apk add --no-cache --virtual .module-build-deps 		autoconf 		automake 		bash 		bsd-compat-headers 		build-base 		cargo 		clang21 		clang21-static 		clang21-libclang 		cmake 		curl 		g++ 		git 		libffi-dev 		libgcc 		libtool 		llvm21-dev 		lld21 		ncurses-dev 		openssh 		openssl  		py-virtualenv 		py3-cryptography 		py3-pip 		py3-virtualenv 		python3 		python3-dev 		rsync 		tar 		unzip 		which 		xsimd 		xz; 	fi; 		pip install -q --upgrade setuptools &&  pip install -q --upgrade pip && PIP_BREAK_SYSTEM_PACKAGES=1 pip install -q addict toml jinja2 ramp-packer ;	wget -O redis.tar.gz "$REDIS_DOWNLOAD_URL"; 	echo "$REDIS_DOWNLOAD_SHA *redis.tar.gz" | sha256sum -c -; 	mkdir -p /usr/src/redis; 	tar -xzf redis.tar.gz -C /usr/src/redis --strip-components=1; 	rm redis.tar.gz; 		grep -E '^ *createBoolConfig[(]"protected-mode",.*, *1 *,.*[)],$' /usr/src/redis/src/config.c; 	sed -ri 's!^( *createBoolConfig[(]"protected-mode",.*, *)1( *,.*[)],)$!\10\2!' /usr/src/redis/src/config.c; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *0 *,.*[)],$' /usr/src/redis/src/config.c; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	extraJemallocConfigureFlags="--build=$gnuArch"; 	dpkgArch="$(dpkg --print-architecture)"; 	case "${dpkgArch##*-}" in 		amd64 | i386 | x32) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=12" ;; 		*) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=16" ;; 	esac; 	extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-hugepage=21"; 	grep -F 'cd jemalloc && ./configure ' /usr/src/redis/deps/Makefile; 	sed -ri 's!cd jemalloc && ./configure !&'"$extraJemallocConfigureFlags"' !' /usr/src/redis/deps/Makefile; 	grep -F "cd jemalloc && ./configure $extraJemallocConfigureFlags " /usr/src/redis/deps/Makefile; 		export RUST_DYN_CRT=1; 	export PATH="/usr/lib/llvm21/bin:$PATH"; 	export BUILD_TLS=yes; 	export BUILD_COMPRESSION=yes; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		export LTO=1; 		make -C /usr/src/redis/modules install-rust INSTALL_RUST_TOOLCHAIN=yes; 		make -C /usr/src/redis -j "$(nproc)" deploy; 		make -C /usr/src/redis/modules uninstall-rust INSTALL_RUST_TOOLCHAIN=yes; 	else 		make -C /usr/src/redis -j "$(nproc)" deploy redis; 	fi; 	rm -r /usr/src/redis; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .redis-rundeps $runDeps; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		apk del --no-network .module-build-deps; 	fi; 	apk del --no-network .build-deps; 	rm -rf ~/.cache ~/.gitconfig; 		redis-cli --version; 	redis-server --version; # buildkit
# Thu, 10 Dec 2026 23:43:55 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.2/redis-full-8.12.2.tar.gz REDIS_DOWNLOAD_SHA=29541480b7c953f555e18f0405fa3444a4df60e0140fcbfb7064d151b528d29a
RUN mkdir /data && chown redis:redis /data # buildkit
# Thu, 10 Dec 2026 23:43:55 GMT
WORKDIR /data
# Thu, 10 Dec 2026 23:43:55 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Thu, 10 Dec 2026 23:43:55 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Thu, 10 Dec 2026 23:43:55 GMT
EXPOSE map[6379/tcp:{}]
# Thu, 10 Dec 2026 23:43:55 GMT
CMD ["redis-server"]
```

-	Layers:
	-	`sha256:40d8941112ffcb85e567141e79f094eb8ab795e6e171c6548ddc812cd9b19486`  
		Last Modified: Sun, 08 Nov 2026 12:36:40 GMT  
		Size: 3.6 MB (3580129 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4ea26385b8a45f413f2ee0799395b324f67bfaf03e711cb8b1fd362f7f1228f0`  
		Last Modified: Sat, 05 Dec 2026 06:23:50 GMT  
		Size: 951.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:69df4e2dc96c6865a6d28cdc3007baeca0fe75c017b3bb871fa36790b44ba43a`  
		Last Modified: Sat, 05 Dec 2026 06:23:50 GMT  
		Size: 201.2 KB (201221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1c3a71ae2c57f9177295295344ce6faf4b686dd5a7c205b759791c448ba3e7ea`  
		Last Modified: Thu, 10 Dec 2026 23:45:31 GMT  
		Size: 20.5 MB (20500102 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cd101615f35ca71744fe375b8930fd0358d415b8e5f69fc11965a0613306ba57`  
		Last Modified: Thu, 10 Dec 2026 23:45:28 GMT  
		Size: 100.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1ba5e98751dbd51f70558ea9c956f2a41135df46e61d42c17e60c2ae8874a30b`  
		Last Modified: Thu, 10 Dec 2026 23:45:28 GMT  
		Size: 2.2 KB (2189 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `redis:8-alpine3.23` - unknown; unknown

```console
$ docker pull redis@sha256:e8d745560ded57f374f3488f7edde35a519c4a526690290f7a9214eced22bec7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **496.5 KB (496528 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8f27f85e3b546b80d5c365387a6dfba54b27f68e747119bb4a20b3f2cef1e739`

```dockerfile
```

-	Layers:
	-	`sha256:2774e6ca251e0275b5bafba836198185ef03ae61505a4cb2949b2158aa43e599`  
		Last Modified: Thu, 10 Dec 2026 23:45:28 GMT  
		Size: 465.2 KB (465153 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:807d355d5c23fab1286c0abcd2d70c892507ae823857982a9add2b438cfb85dc`  
		Last Modified: Thu, 10 Dec 2026 23:45:28 GMT  
		Size: 31.4 KB (31375 bytes)  
		MIME: application/vnd.in-toto+json

### `redis:8-alpine3.23` - linux; s390x

```console
$ docker pull redis@sha256:ffa5a06ce22f792d5cf34070c484aaaed5575e59a79c00c9a19c12990b6556cc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **23.3 MB (23321903 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:14f8380eb19cceccd2f1e55898fe295c649376017700a0ba3d1e9f7bcf445eb2`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["redis-server"]`

```dockerfile
# Thu, 05 Nov 2026 17:59:40 GMT
ADD alpine-minirootfs-3.23.8-s390x.tar.gz / # buildkit
# Thu, 05 Nov 2026 17:59:40 GMT
CMD ["/bin/sh"]
# Fri, 04 Dec 2026 20:26:18 GMT
RUN set -eux; 	addgroup -S -g 1000 redis; 	adduser -S -G redis -u 999 redis # buildkit
# Fri, 04 Dec 2026 20:26:19 GMT
RUN set -eux; 	apk add --no-cache 		tzdata 		setpriv 	; # buildkit
# Tue, 08 Dec 2026 18:12:21 GMT
ENV REDIS_VERSION=8.12.2
# Tue, 08 Dec 2026 18:12:21 GMT
ARG REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.2/redis-full-8.12.2.tar.gz
# Tue, 08 Dec 2026 18:12:21 GMT
ARG REDIS_DOWNLOAD_SHA=29541480b7c953f555e18f0405fa3444a4df60e0140fcbfb7064d151b528d29a
# Tue, 08 Dec 2026 18:12:21 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.2/redis-full-8.12.2.tar.gz REDIS_DOWNLOAD_SHA=29541480b7c953f555e18f0405fa3444a4df60e0140fcbfb7064d151b528d29a
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		coreutils 		dpkg-dev dpkg 		gcc 		linux-headers 		make 		musl-dev 		openssl-dev 		zstd-dev 		g++; 		arch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	case "$arch" in 		'amd64' | 'arm64') BUILD_WITH_MODULES=yes ;; 		*) echo >&2 "Modules are NOT supported! unsupported architecture: '$arch'"; BUILD_WITH_MODULES=no ;; 	esac; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 	apk add --no-cache --virtual .module-build-deps 		autoconf 		automake 		bash 		bsd-compat-headers 		build-base 		cargo 		clang21 		clang21-static 		clang21-libclang 		cmake 		curl 		g++ 		git 		libffi-dev 		libgcc 		libtool 		llvm21-dev 		lld21 		ncurses-dev 		openssh 		openssl  		py-virtualenv 		py3-cryptography 		py3-pip 		py3-virtualenv 		python3 		python3-dev 		rsync 		tar 		unzip 		which 		xsimd 		xz; 	fi; 		pip install -q --upgrade setuptools &&  pip install -q --upgrade pip && PIP_BREAK_SYSTEM_PACKAGES=1 pip install -q addict toml jinja2 ramp-packer ;	wget -O redis.tar.gz "$REDIS_DOWNLOAD_URL"; 	echo "$REDIS_DOWNLOAD_SHA *redis.tar.gz" | sha256sum -c -; 	mkdir -p /usr/src/redis; 	tar -xzf redis.tar.gz -C /usr/src/redis --strip-components=1; 	rm redis.tar.gz; 		grep -E '^ *createBoolConfig[(]"protected-mode",.*, *1 *,.*[)],$' /usr/src/redis/src/config.c; 	sed -ri 's!^( *createBoolConfig[(]"protected-mode",.*, *)1( *,.*[)],)$!\10\2!' /usr/src/redis/src/config.c; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *0 *,.*[)],$' /usr/src/redis/src/config.c; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	extraJemallocConfigureFlags="--build=$gnuArch"; 	dpkgArch="$(dpkg --print-architecture)"; 	case "${dpkgArch##*-}" in 		amd64 | i386 | x32) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=12" ;; 		*) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=16" ;; 	esac; 	extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-hugepage=21"; 	grep -F 'cd jemalloc && ./configure ' /usr/src/redis/deps/Makefile; 	sed -ri 's!cd jemalloc && ./configure !&'"$extraJemallocConfigureFlags"' !' /usr/src/redis/deps/Makefile; 	grep -F "cd jemalloc && ./configure $extraJemallocConfigureFlags " /usr/src/redis/deps/Makefile; 		export RUST_DYN_CRT=1; 	export PATH="/usr/lib/llvm21/bin:$PATH"; 	export BUILD_TLS=yes; 	export BUILD_COMPRESSION=yes; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		export LTO=1; 		make -C /usr/src/redis/modules install-rust INSTALL_RUST_TOOLCHAIN=yes; 		make -C /usr/src/redis -j "$(nproc)" deploy; 		make -C /usr/src/redis/modules uninstall-rust INSTALL_RUST_TOOLCHAIN=yes; 	else 		make -C /usr/src/redis -j "$(nproc)" deploy redis; 	fi; 	rm -r /usr/src/redis; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .redis-rundeps $runDeps; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		apk del --no-network .module-build-deps; 	fi; 	apk del --no-network .build-deps; 	rm -rf ~/.cache ~/.gitconfig; 		redis-cli --version; 	redis-server --version; # buildkit
# Tue, 08 Dec 2026 18:12:21 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.2/redis-full-8.12.2.tar.gz REDIS_DOWNLOAD_SHA=29541480b7c953f555e18f0405fa3444a4df60e0140fcbfb7064d151b528d29a
RUN mkdir /data && chown redis:redis /data # buildkit
# Tue, 08 Dec 2026 18:12:21 GMT
WORKDIR /data
# Tue, 08 Dec 2026 18:12:21 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 08 Dec 2026 18:12:21 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 08 Dec 2026 18:12:21 GMT
EXPOSE map[6379/tcp:{}]
# Tue, 08 Dec 2026 18:12:21 GMT
CMD ["redis-server"]
```

-	Layers:
	-	`sha256:f31bb69faaf3a010059c4f255f2a9e2738683be277999f627a4cd72325be9271`  
		Last Modified: Thu, 05 Nov 2026 17:59:50 GMT  
		Size: 3.7 MB (3718347 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:67c042eade61a60b96c0b91374adf1e253a4162c67b66fec58914ff538dfa9e6`  
		Last Modified: Fri, 04 Dec 2026 20:28:41 GMT  
		Size: 950.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7bf1007f9cddc86106bcb02da8ca1432c462c4a08aed4d113ce96993027c5109`  
		Last Modified: Fri, 04 Dec 2026 20:28:41 GMT  
		Size: 203.3 KB (203296 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:954ec8fcb355aa073e73fbf88effb4765ee4d771ff098c90d4fe9d1a8ec56f33`  
		Last Modified: Tue, 08 Dec 2026 18:12:33 GMT  
		Size: 19.4 MB (19396996 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:20a0afe69dd2a11ec0f4d3c1a13832a3d3b4ddd3eada7a020fbb64981859ea40`  
		Last Modified: Tue, 08 Dec 2026 18:12:33 GMT  
		Size: 99.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:db4746d57f75c3db7cc9858d50204cc1c41f4d0f3ff735434bb555a6103bc378`  
		Last Modified: Tue, 08 Dec 2026 18:12:33 GMT  
		Size: 2.2 KB (2183 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `redis:8-alpine3.23` - unknown; unknown

```console
$ docker pull redis@sha256:0bd3b0d56841f64ca070de60161fefa52b13541a5f5e085645b9f65951d0735d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **496.4 KB (496396 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d5262ad9fd1145532aa0adb26961d369e006ffbb22023429b30c7fafb44e6f78`

```dockerfile
```

-	Layers:
	-	`sha256:61aac7e841d385e592f4eea3bf850c00653805535d645f5199886f7efe535329`  
		Last Modified: Tue, 08 Dec 2026 18:12:33 GMT  
		Size: 465.1 KB (465099 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:db6118af831bd1dd67e0c4761dcbdc6196240222fc2a1b74c9d3b75efc59cdd2`  
		Last Modified: Tue, 08 Dec 2026 18:12:33 GMT  
		Size: 31.3 KB (31297 bytes)  
		MIME: application/vnd.in-toto+json
