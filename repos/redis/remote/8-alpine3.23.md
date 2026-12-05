## `redis:8-alpine3.23`

```console
$ docker pull redis@sha256:cce4ac3b0869ce89ce9e94fab437f323cf825e1fb66c42d4388f3068b94a46e1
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
$ docker pull redis@sha256:cb0e32462c8623ecb76f888fce6042cba1266daf5daaae2d4dcff397f97af663
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **45.4 MB (45412383 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d58692085df2aa2578185151a82c0890cf7f5831d9c0e1f0b285959f792388ff`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["redis-server"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:51 GMT
ADD alpine-minirootfs-3.23.8-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:51 GMT
CMD ["/bin/sh"]
# Fri, 04 Dec 2026 20:27:41 GMT
RUN set -eux; 	addgroup -S -g 1000 redis; 	adduser -S -G redis -u 999 redis # buildkit
# Fri, 04 Dec 2026 20:27:42 GMT
RUN set -eux; 	apk add --no-cache 		tzdata 		setpriv 	; # buildkit
# Fri, 04 Dec 2026 20:37:07 GMT
ENV REDIS_VERSION=8.12.1
# Fri, 04 Dec 2026 20:37:07 GMT
ARG REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.1/redis-full-8.12.1.tar.gz
# Fri, 04 Dec 2026 20:37:07 GMT
ARG REDIS_DOWNLOAD_SHA=452c260bfc94fad3cc7e1fc03205056b7baa3a62b5cc188a12c773475c9f475f
# Fri, 04 Dec 2026 20:37:07 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.1/redis-full-8.12.1.tar.gz REDIS_DOWNLOAD_SHA=452c260bfc94fad3cc7e1fc03205056b7baa3a62b5cc188a12c773475c9f475f
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		coreutils 		dpkg-dev dpkg 		gcc 		linux-headers 		make 		musl-dev 		openssl-dev 		zstd-dev 		g++; 		arch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	case "$arch" in 		'amd64' | 'arm64') BUILD_WITH_MODULES=yes ;; 		*) echo >&2 "Modules are NOT supported! unsupported architecture: '$arch'"; BUILD_WITH_MODULES=no ;; 	esac; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 	apk add --no-cache --virtual .module-build-deps 		autoconf 		automake 		bash 		bsd-compat-headers 		build-base 		cargo 		clang21 		clang21-static 		clang21-libclang 		cmake 		curl 		g++ 		git 		libffi-dev 		libgcc 		libtool 		llvm21-dev 		lld21 		ncurses-dev 		openssh 		openssl  		py-virtualenv 		py3-cryptography 		py3-pip 		py3-virtualenv 		python3 		python3-dev 		rsync 		tar 		unzip 		which 		xsimd 		xz; 	fi; 		pip install -q --upgrade setuptools &&  pip install -q --upgrade pip && PIP_BREAK_SYSTEM_PACKAGES=1 pip install -q addict toml jinja2 ramp-packer ;	wget -O redis.tar.gz "$REDIS_DOWNLOAD_URL"; 	echo "$REDIS_DOWNLOAD_SHA *redis.tar.gz" | sha256sum -c -; 	mkdir -p /usr/src/redis; 	tar -xzf redis.tar.gz -C /usr/src/redis --strip-components=1; 	rm redis.tar.gz; 		grep -E '^ *createBoolConfig[(]"protected-mode",.*, *1 *,.*[)],$' /usr/src/redis/src/config.c; 	sed -ri 's!^( *createBoolConfig[(]"protected-mode",.*, *)1( *,.*[)],)$!\10\2!' /usr/src/redis/src/config.c; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *0 *,.*[)],$' /usr/src/redis/src/config.c; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	extraJemallocConfigureFlags="--build=$gnuArch"; 	dpkgArch="$(dpkg --print-architecture)"; 	case "${dpkgArch##*-}" in 		amd64 | i386 | x32) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=12" ;; 		*) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=16" ;; 	esac; 	extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-hugepage=21"; 	grep -F 'cd jemalloc && ./configure ' /usr/src/redis/deps/Makefile; 	sed -ri 's!cd jemalloc && ./configure !&'"$extraJemallocConfigureFlags"' !' /usr/src/redis/deps/Makefile; 	grep -F "cd jemalloc && ./configure $extraJemallocConfigureFlags " /usr/src/redis/deps/Makefile; 		export RUST_DYN_CRT=1; 	export PATH="/usr/lib/llvm21/bin:$PATH"; 	export BUILD_TLS=yes; 	export BUILD_COMPRESSION=yes; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		export LTO=1; 		make -C /usr/src/redis/modules install-rust INSTALL_RUST_TOOLCHAIN=yes; 		make -C /usr/src/redis -j "$(nproc)" deploy; 		make -C /usr/src/redis/modules uninstall-rust INSTALL_RUST_TOOLCHAIN=yes; 	else 		make -C /usr/src/redis -j "$(nproc)" deploy redis; 	fi; 	rm -r /usr/src/redis; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .redis-rundeps $runDeps; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		apk del --no-network .module-build-deps; 	fi; 	apk del --no-network .build-deps; 	rm -rf ~/.cache ~/.gitconfig; 		redis-cli --version; 	redis-server --version; # buildkit
# Fri, 04 Dec 2026 20:37:07 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.1/redis-full-8.12.1.tar.gz REDIS_DOWNLOAD_SHA=452c260bfc94fad3cc7e1fc03205056b7baa3a62b5cc188a12c773475c9f475f
RUN mkdir /data && chown redis:redis /data # buildkit
# Fri, 04 Dec 2026 20:37:07 GMT
WORKDIR /data
# Fri, 04 Dec 2026 20:37:07 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 04 Dec 2026 20:37:07 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 04 Dec 2026 20:37:07 GMT
EXPOSE map[6379/tcp:{}]
# Fri, 04 Dec 2026 20:37:07 GMT
CMD ["redis-server"]
```

-	Layers:
	-	`sha256:74c614fb2c68574f50c582dcc9c18c46618bd6ff2019768190aacfb861ce51d2`  
		Last Modified: Thu, 05 Nov 2026 18:00:58 GMT  
		Size: 3.9 MB (3852589 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:94deba0c830502457d2f1ae09dd7a93bf7f44b4ea8079c8646a716fa58e8664d`  
		Last Modified: Fri, 04 Dec 2026 20:37:16 GMT  
		Size: 951.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ceac4cc42af0559b69f478c157c0d848b67ea05fe873212dd3d3420041343a6f`  
		Last Modified: Fri, 04 Dec 2026 20:37:16 GMT  
		Size: 201.1 KB (201058 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d29797ba711d6fecf61da1834478befe4e7b02e7f0a466cba193bd1089ecf708`  
		Last Modified: Fri, 04 Dec 2026 20:37:18 GMT  
		Size: 41.4 MB (41355472 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:deb36ebcc3ecc9082559b349ac861512c6ffa538c71a0c12e1cdec5fd84da180`  
		Last Modified: Fri, 04 Dec 2026 20:37:16 GMT  
		Size: 101.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:769d938263e984f1c8b7e0c00709cb3b4459dbe2f93b9858cdf11e79ff17b703`  
		Last Modified: Fri, 04 Dec 2026 20:37:18 GMT  
		Size: 2.2 KB (2180 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `redis:8-alpine3.23` - unknown; unknown

```console
$ docker pull redis@sha256:14f6c00f7d88e5d6571bd5541b27fb2964a1541d8dd43fd7d0d26a496b2c0c25
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **502.0 KB (502024 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dc29651a52c28803b24a176a1a495ae9ec92efe1e0525eac6fea230985c2b5bc`

```dockerfile
```

-	Layers:
	-	`sha256:83c703da753f3c07fe8dec9db28c0b7b27f9b4b9a145546c00439fc774289aea`  
		Last Modified: Fri, 04 Dec 2026 20:37:16 GMT  
		Size: 470.7 KB (470724 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0b967a8bcfb297341ce90e1f5c908bc386d9a18abade88c150aa47bb3f2a636a`  
		Last Modified: Fri, 04 Dec 2026 20:37:16 GMT  
		Size: 31.3 KB (31300 bytes)  
		MIME: application/vnd.in-toto+json

### `redis:8-alpine3.23` - linux; arm variant v6

```console
$ docker pull redis@sha256:93adcef2609e1235fefab8526d9819a36dee7e11ab0ebd2e39a71cabdf251b5c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **22.3 MB (22274111 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8172840eb2c2cc9ec5ec50d614294a5a4627b999c1cbff9dac5c95cca59ace70`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["redis-server"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:48 GMT
ADD alpine-minirootfs-3.23.8-armhf.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:48 GMT
CMD ["/bin/sh"]
# Fri, 04 Dec 2026 20:27:40 GMT
RUN set -eux; 	addgroup -S -g 1000 redis; 	adduser -S -G redis -u 999 redis # buildkit
# Fri, 04 Dec 2026 20:27:41 GMT
RUN set -eux; 	apk add --no-cache 		tzdata 		setpriv 	; # buildkit
# Fri, 04 Dec 2026 20:29:12 GMT
ENV REDIS_VERSION=8.12.1
# Fri, 04 Dec 2026 20:29:12 GMT
ARG REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.1/redis-full-8.12.1.tar.gz
# Fri, 04 Dec 2026 20:29:12 GMT
ARG REDIS_DOWNLOAD_SHA=452c260bfc94fad3cc7e1fc03205056b7baa3a62b5cc188a12c773475c9f475f
# Fri, 04 Dec 2026 20:29:12 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.1/redis-full-8.12.1.tar.gz REDIS_DOWNLOAD_SHA=452c260bfc94fad3cc7e1fc03205056b7baa3a62b5cc188a12c773475c9f475f
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		coreutils 		dpkg-dev dpkg 		gcc 		linux-headers 		make 		musl-dev 		openssl-dev 		zstd-dev 		g++; 		arch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	case "$arch" in 		'amd64' | 'arm64') BUILD_WITH_MODULES=yes ;; 		*) echo >&2 "Modules are NOT supported! unsupported architecture: '$arch'"; BUILD_WITH_MODULES=no ;; 	esac; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 	apk add --no-cache --virtual .module-build-deps 		autoconf 		automake 		bash 		bsd-compat-headers 		build-base 		cargo 		clang21 		clang21-static 		clang21-libclang 		cmake 		curl 		g++ 		git 		libffi-dev 		libgcc 		libtool 		llvm21-dev 		lld21 		ncurses-dev 		openssh 		openssl  		py-virtualenv 		py3-cryptography 		py3-pip 		py3-virtualenv 		python3 		python3-dev 		rsync 		tar 		unzip 		which 		xsimd 		xz; 	fi; 		pip install -q --upgrade setuptools &&  pip install -q --upgrade pip && PIP_BREAK_SYSTEM_PACKAGES=1 pip install -q addict toml jinja2 ramp-packer ;	wget -O redis.tar.gz "$REDIS_DOWNLOAD_URL"; 	echo "$REDIS_DOWNLOAD_SHA *redis.tar.gz" | sha256sum -c -; 	mkdir -p /usr/src/redis; 	tar -xzf redis.tar.gz -C /usr/src/redis --strip-components=1; 	rm redis.tar.gz; 		grep -E '^ *createBoolConfig[(]"protected-mode",.*, *1 *,.*[)],$' /usr/src/redis/src/config.c; 	sed -ri 's!^( *createBoolConfig[(]"protected-mode",.*, *)1( *,.*[)],)$!\10\2!' /usr/src/redis/src/config.c; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *0 *,.*[)],$' /usr/src/redis/src/config.c; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	extraJemallocConfigureFlags="--build=$gnuArch"; 	dpkgArch="$(dpkg --print-architecture)"; 	case "${dpkgArch##*-}" in 		amd64 | i386 | x32) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=12" ;; 		*) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=16" ;; 	esac; 	extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-hugepage=21"; 	grep -F 'cd jemalloc && ./configure ' /usr/src/redis/deps/Makefile; 	sed -ri 's!cd jemalloc && ./configure !&'"$extraJemallocConfigureFlags"' !' /usr/src/redis/deps/Makefile; 	grep -F "cd jemalloc && ./configure $extraJemallocConfigureFlags " /usr/src/redis/deps/Makefile; 		export RUST_DYN_CRT=1; 	export PATH="/usr/lib/llvm21/bin:$PATH"; 	export BUILD_TLS=yes; 	export BUILD_COMPRESSION=yes; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		export LTO=1; 		make -C /usr/src/redis/modules install-rust INSTALL_RUST_TOOLCHAIN=yes; 		make -C /usr/src/redis -j "$(nproc)" deploy; 		make -C /usr/src/redis/modules uninstall-rust INSTALL_RUST_TOOLCHAIN=yes; 	else 		make -C /usr/src/redis -j "$(nproc)" deploy redis; 	fi; 	rm -r /usr/src/redis; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .redis-rundeps $runDeps; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		apk del --no-network .module-build-deps; 	fi; 	apk del --no-network .build-deps; 	rm -rf ~/.cache ~/.gitconfig; 		redis-cli --version; 	redis-server --version; # buildkit
# Fri, 04 Dec 2026 20:29:12 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.1/redis-full-8.12.1.tar.gz REDIS_DOWNLOAD_SHA=452c260bfc94fad3cc7e1fc03205056b7baa3a62b5cc188a12c773475c9f475f
RUN mkdir /data && chown redis:redis /data # buildkit
# Fri, 04 Dec 2026 20:29:12 GMT
WORKDIR /data
# Fri, 04 Dec 2026 20:29:12 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 04 Dec 2026 20:29:12 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 04 Dec 2026 20:29:12 GMT
EXPOSE map[6379/tcp:{}]
# Fri, 04 Dec 2026 20:29:12 GMT
CMD ["redis-server"]
```

-	Layers:
	-	`sha256:b22a9f01e2b4344ccf6266372fb95f531c3368429fa307b63d5591463dce4ab6`  
		Last Modified: Thu, 05 Nov 2026 18:00:53 GMT  
		Size: 3.6 MB (3558251 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e2962809bb56737186e3c1f118f2a01ad3f9a7dbef2fc3daa56eccd8ae30e28f`  
		Last Modified: Fri, 04 Dec 2026 20:29:18 GMT  
		Size: 951.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1a216e02109ad8c2b65fca8756d4a91b7276f4f20f7b6e1b427d2ecae463870c`  
		Last Modified: Fri, 04 Dec 2026 20:29:18 GMT  
		Size: 201.3 KB (201337 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:140838fcb4c5d84f9b68551a6929244463a81dce4f4da90dbb597ae5aa5edadb`  
		Last Modified: Fri, 04 Dec 2026 20:29:19 GMT  
		Size: 18.5 MB (18511256 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:836c8b29db1b30f444dfbb6f70bc3ef40d7e5ab46fc7478604d093cbd6fb7449`  
		Last Modified: Fri, 04 Dec 2026 20:29:18 GMT  
		Size: 101.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ea8eee3533a32bfa53e678f4d8793dd5434049f3516226169db82cd58e9c0614`  
		Last Modified: Fri, 04 Dec 2026 20:29:19 GMT  
		Size: 2.2 KB (2183 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `redis:8-alpine3.23` - unknown; unknown

```console
$ docker pull redis@sha256:b775c094b8961db1155f3afb5a0675605f4c4334f1615238554e9fb83848c783
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **31.2 KB (31236 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a2399c46e3d8fb25b5d5005348334940a7119bd09304559ec16c2c4e1774f4ba`

```dockerfile
```

-	Layers:
	-	`sha256:f34cb9e2394d4483c45516613e085cdd16967c194ce5954740224fa9561e959c`  
		Last Modified: Fri, 04 Dec 2026 20:29:18 GMT  
		Size: 31.2 KB (31236 bytes)  
		MIME: application/vnd.in-toto+json

### `redis:8-alpine3.23` - linux; arm variant v7

```console
$ docker pull redis@sha256:39f1ba760d8bd0ce825a124c74edc1c88f684de07746a17a0a0a32562c7f792f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **21.6 MB (21572148 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0ef86757b269bd37787337aadff58f5b980e4621b41701fb9f92f19c2fa0e74d`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["redis-server"]`

```dockerfile
# Thu, 05 Nov 2026 18:01:17 GMT
ADD alpine-minirootfs-3.23.8-armv7.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:01:17 GMT
CMD ["/bin/sh"]
# Fri, 04 Dec 2026 20:28:11 GMT
RUN set -eux; 	addgroup -S -g 1000 redis; 	adduser -S -G redis -u 999 redis # buildkit
# Fri, 04 Dec 2026 20:28:12 GMT
RUN set -eux; 	apk add --no-cache 		tzdata 		setpriv 	; # buildkit
# Fri, 04 Dec 2026 20:29:42 GMT
ENV REDIS_VERSION=8.12.1
# Fri, 04 Dec 2026 20:29:42 GMT
ARG REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.1/redis-full-8.12.1.tar.gz
# Fri, 04 Dec 2026 20:29:42 GMT
ARG REDIS_DOWNLOAD_SHA=452c260bfc94fad3cc7e1fc03205056b7baa3a62b5cc188a12c773475c9f475f
# Fri, 04 Dec 2026 20:29:42 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.1/redis-full-8.12.1.tar.gz REDIS_DOWNLOAD_SHA=452c260bfc94fad3cc7e1fc03205056b7baa3a62b5cc188a12c773475c9f475f
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		coreutils 		dpkg-dev dpkg 		gcc 		linux-headers 		make 		musl-dev 		openssl-dev 		zstd-dev 		g++; 		arch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	case "$arch" in 		'amd64' | 'arm64') BUILD_WITH_MODULES=yes ;; 		*) echo >&2 "Modules are NOT supported! unsupported architecture: '$arch'"; BUILD_WITH_MODULES=no ;; 	esac; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 	apk add --no-cache --virtual .module-build-deps 		autoconf 		automake 		bash 		bsd-compat-headers 		build-base 		cargo 		clang21 		clang21-static 		clang21-libclang 		cmake 		curl 		g++ 		git 		libffi-dev 		libgcc 		libtool 		llvm21-dev 		lld21 		ncurses-dev 		openssh 		openssl  		py-virtualenv 		py3-cryptography 		py3-pip 		py3-virtualenv 		python3 		python3-dev 		rsync 		tar 		unzip 		which 		xsimd 		xz; 	fi; 		pip install -q --upgrade setuptools &&  pip install -q --upgrade pip && PIP_BREAK_SYSTEM_PACKAGES=1 pip install -q addict toml jinja2 ramp-packer ;	wget -O redis.tar.gz "$REDIS_DOWNLOAD_URL"; 	echo "$REDIS_DOWNLOAD_SHA *redis.tar.gz" | sha256sum -c -; 	mkdir -p /usr/src/redis; 	tar -xzf redis.tar.gz -C /usr/src/redis --strip-components=1; 	rm redis.tar.gz; 		grep -E '^ *createBoolConfig[(]"protected-mode",.*, *1 *,.*[)],$' /usr/src/redis/src/config.c; 	sed -ri 's!^( *createBoolConfig[(]"protected-mode",.*, *)1( *,.*[)],)$!\10\2!' /usr/src/redis/src/config.c; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *0 *,.*[)],$' /usr/src/redis/src/config.c; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	extraJemallocConfigureFlags="--build=$gnuArch"; 	dpkgArch="$(dpkg --print-architecture)"; 	case "${dpkgArch##*-}" in 		amd64 | i386 | x32) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=12" ;; 		*) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=16" ;; 	esac; 	extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-hugepage=21"; 	grep -F 'cd jemalloc && ./configure ' /usr/src/redis/deps/Makefile; 	sed -ri 's!cd jemalloc && ./configure !&'"$extraJemallocConfigureFlags"' !' /usr/src/redis/deps/Makefile; 	grep -F "cd jemalloc && ./configure $extraJemallocConfigureFlags " /usr/src/redis/deps/Makefile; 		export RUST_DYN_CRT=1; 	export PATH="/usr/lib/llvm21/bin:$PATH"; 	export BUILD_TLS=yes; 	export BUILD_COMPRESSION=yes; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		export LTO=1; 		make -C /usr/src/redis/modules install-rust INSTALL_RUST_TOOLCHAIN=yes; 		make -C /usr/src/redis -j "$(nproc)" deploy; 		make -C /usr/src/redis/modules uninstall-rust INSTALL_RUST_TOOLCHAIN=yes; 	else 		make -C /usr/src/redis -j "$(nproc)" deploy redis; 	fi; 	rm -r /usr/src/redis; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .redis-rundeps $runDeps; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		apk del --no-network .module-build-deps; 	fi; 	apk del --no-network .build-deps; 	rm -rf ~/.cache ~/.gitconfig; 		redis-cli --version; 	redis-server --version; # buildkit
# Fri, 04 Dec 2026 20:29:42 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.1/redis-full-8.12.1.tar.gz REDIS_DOWNLOAD_SHA=452c260bfc94fad3cc7e1fc03205056b7baa3a62b5cc188a12c773475c9f475f
RUN mkdir /data && chown redis:redis /data # buildkit
# Fri, 04 Dec 2026 20:29:42 GMT
WORKDIR /data
# Fri, 04 Dec 2026 20:29:42 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 04 Dec 2026 20:29:42 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 04 Dec 2026 20:29:42 GMT
EXPOSE map[6379/tcp:{}]
# Fri, 04 Dec 2026 20:29:42 GMT
CMD ["redis-server"]
```

-	Layers:
	-	`sha256:2715a345c82dd389382733a6d4282bdbb8950eed4bdb95c4a8e332b6b5d8adf5`  
		Last Modified: Thu, 05 Nov 2026 18:01:23 GMT  
		Size: 3.3 MB (3266828 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e6e5ce49091994dace18cfbac901a9270b53051ccd5d40c6a6e52333fc41e540`  
		Last Modified: Fri, 04 Dec 2026 20:29:49 GMT  
		Size: 951.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:45dcba3b85928a1c7dcb7a2a37688d84f612810e2c8e853a67ef78860f83755f`  
		Last Modified: Fri, 04 Dec 2026 20:29:49 GMT  
		Size: 199.6 KB (199635 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1df747273f6ed4eba5c9002ec1a3644d4a8346927461c4a7c72dd97fd41453ea`  
		Last Modified: Fri, 04 Dec 2026 20:29:50 GMT  
		Size: 18.1 MB (18102418 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:af393dacd0093dec4e9666da7da47c2e477887d83322c72da4b722147b459b29`  
		Last Modified: Fri, 04 Dec 2026 20:29:49 GMT  
		Size: 100.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:73badb2ef85611d0cb6e246c02b959be8d2ef3b6ad2acdbb519751a9290b70d5`  
		Last Modified: Fri, 04 Dec 2026 20:29:50 GMT  
		Size: 2.2 KB (2184 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `redis:8-alpine3.23` - unknown; unknown

```console
$ docker pull redis@sha256:a0b89311b8bad8727287ecb55af247f9153cb9a7fc3d3792e67b5dc40580a60b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **499.6 KB (499610 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3b3cae098e5cea9ffc342ee98f901ecb0876b024b2805edfb42737c7ecb27ac6`

```dockerfile
```

-	Layers:
	-	`sha256:befdcf7e5ac19e58b5b4294994c6eaa13a4f8f0ff134c80a96971b00d0017019`  
		Last Modified: Fri, 04 Dec 2026 20:29:49 GMT  
		Size: 468.2 KB (468158 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:cdd722944e637240ae3ff1e9f7798ad3783c185e6859d060a8eeae257eabdff1`  
		Last Modified: Fri, 04 Dec 2026 20:29:49 GMT  
		Size: 31.5 KB (31452 bytes)  
		MIME: application/vnd.in-toto+json

### `redis:8-alpine3.23` - linux; arm64 variant v8

```console
$ docker pull redis@sha256:e34a6e63f254613cf101b0dd559c20c108cab475e3a2f19fc8ddc364445e33fd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **45.3 MB (45252040 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1ec95c66cf7e4fcd04020e7e27a85cba983c9bce09310319978327a957ece827`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["redis-server"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:48 GMT
ADD alpine-minirootfs-3.23.8-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:48 GMT
CMD ["/bin/sh"]
# Fri, 04 Dec 2026 20:27:21 GMT
RUN set -eux; 	addgroup -S -g 1000 redis; 	adduser -S -G redis -u 999 redis # buildkit
# Fri, 04 Dec 2026 20:27:21 GMT
RUN set -eux; 	apk add --no-cache 		tzdata 		setpriv 	; # buildkit
# Fri, 04 Dec 2026 20:39:07 GMT
ENV REDIS_VERSION=8.12.1
# Fri, 04 Dec 2026 20:39:07 GMT
ARG REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.1/redis-full-8.12.1.tar.gz
# Fri, 04 Dec 2026 20:39:07 GMT
ARG REDIS_DOWNLOAD_SHA=452c260bfc94fad3cc7e1fc03205056b7baa3a62b5cc188a12c773475c9f475f
# Fri, 04 Dec 2026 20:39:07 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.1/redis-full-8.12.1.tar.gz REDIS_DOWNLOAD_SHA=452c260bfc94fad3cc7e1fc03205056b7baa3a62b5cc188a12c773475c9f475f
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		coreutils 		dpkg-dev dpkg 		gcc 		linux-headers 		make 		musl-dev 		openssl-dev 		zstd-dev 		g++; 		arch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	case "$arch" in 		'amd64' | 'arm64') BUILD_WITH_MODULES=yes ;; 		*) echo >&2 "Modules are NOT supported! unsupported architecture: '$arch'"; BUILD_WITH_MODULES=no ;; 	esac; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 	apk add --no-cache --virtual .module-build-deps 		autoconf 		automake 		bash 		bsd-compat-headers 		build-base 		cargo 		clang21 		clang21-static 		clang21-libclang 		cmake 		curl 		g++ 		git 		libffi-dev 		libgcc 		libtool 		llvm21-dev 		lld21 		ncurses-dev 		openssh 		openssl  		py-virtualenv 		py3-cryptography 		py3-pip 		py3-virtualenv 		python3 		python3-dev 		rsync 		tar 		unzip 		which 		xsimd 		xz; 	fi; 		pip install -q --upgrade setuptools &&  pip install -q --upgrade pip && PIP_BREAK_SYSTEM_PACKAGES=1 pip install -q addict toml jinja2 ramp-packer ;	wget -O redis.tar.gz "$REDIS_DOWNLOAD_URL"; 	echo "$REDIS_DOWNLOAD_SHA *redis.tar.gz" | sha256sum -c -; 	mkdir -p /usr/src/redis; 	tar -xzf redis.tar.gz -C /usr/src/redis --strip-components=1; 	rm redis.tar.gz; 		grep -E '^ *createBoolConfig[(]"protected-mode",.*, *1 *,.*[)],$' /usr/src/redis/src/config.c; 	sed -ri 's!^( *createBoolConfig[(]"protected-mode",.*, *)1( *,.*[)],)$!\10\2!' /usr/src/redis/src/config.c; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *0 *,.*[)],$' /usr/src/redis/src/config.c; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	extraJemallocConfigureFlags="--build=$gnuArch"; 	dpkgArch="$(dpkg --print-architecture)"; 	case "${dpkgArch##*-}" in 		amd64 | i386 | x32) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=12" ;; 		*) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=16" ;; 	esac; 	extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-hugepage=21"; 	grep -F 'cd jemalloc && ./configure ' /usr/src/redis/deps/Makefile; 	sed -ri 's!cd jemalloc && ./configure !&'"$extraJemallocConfigureFlags"' !' /usr/src/redis/deps/Makefile; 	grep -F "cd jemalloc && ./configure $extraJemallocConfigureFlags " /usr/src/redis/deps/Makefile; 		export RUST_DYN_CRT=1; 	export PATH="/usr/lib/llvm21/bin:$PATH"; 	export BUILD_TLS=yes; 	export BUILD_COMPRESSION=yes; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		export LTO=1; 		make -C /usr/src/redis/modules install-rust INSTALL_RUST_TOOLCHAIN=yes; 		make -C /usr/src/redis -j "$(nproc)" deploy; 		make -C /usr/src/redis/modules uninstall-rust INSTALL_RUST_TOOLCHAIN=yes; 	else 		make -C /usr/src/redis -j "$(nproc)" deploy redis; 	fi; 	rm -r /usr/src/redis; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .redis-rundeps $runDeps; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		apk del --no-network .module-build-deps; 	fi; 	apk del --no-network .build-deps; 	rm -rf ~/.cache ~/.gitconfig; 		redis-cli --version; 	redis-server --version; # buildkit
# Fri, 04 Dec 2026 20:39:07 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.1/redis-full-8.12.1.tar.gz REDIS_DOWNLOAD_SHA=452c260bfc94fad3cc7e1fc03205056b7baa3a62b5cc188a12c773475c9f475f
RUN mkdir /data && chown redis:redis /data # buildkit
# Fri, 04 Dec 2026 20:39:07 GMT
WORKDIR /data
# Fri, 04 Dec 2026 20:39:07 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 04 Dec 2026 20:39:07 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 04 Dec 2026 20:39:07 GMT
EXPOSE map[6379/tcp:{}]
# Fri, 04 Dec 2026 20:39:07 GMT
CMD ["redis-server"]
```

-	Layers:
	-	`sha256:0aeae9e5c96856ad8a51ac2a81bf4ce73766c2199992b92fd9302dd7ec7a38de`  
		Last Modified: Thu, 05 Nov 2026 18:00:56 GMT  
		Size: 4.2 MB (4190221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9523d95cbee16df7c16f92efad3e264841f32904acf7645150d28d0918864aef`  
		Last Modified: Fri, 04 Dec 2026 20:39:16 GMT  
		Size: 951.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5895bcab003f514264eda93d57b43d097ec147cfc251003081dc2c2c7c58281f`  
		Last Modified: Fri, 04 Dec 2026 20:39:16 GMT  
		Size: 203.0 KB (202976 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5d14ffaec25034b62bc817b1f7dec56e5c38d7f883099471c694daff5fe6d954`  
		Last Modified: Fri, 04 Dec 2026 20:39:18 GMT  
		Size: 40.9 MB (40855575 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f268307d14822a39aab8d9a0bb8162a6fdf3b2a50460deea81d361bf648c5542`  
		Last Modified: Fri, 04 Dec 2026 20:39:16 GMT  
		Size: 101.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f71ec4e09dfd0c573af689f45938d830e2ef747a48881ab8f484a74f2b05e8b2`  
		Last Modified: Fri, 04 Dec 2026 20:39:18 GMT  
		Size: 2.2 KB (2184 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `redis:8-alpine3.23` - unknown; unknown

```console
$ docker pull redis@sha256:65572f1c2246253425f4e5c64b7e2c0ebe07b0076faf03b2d4b3567b84703192
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **501.7 KB (501674 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cf0e3af8422716c0735ccbe8e21e04b6109fe2593764e2457b604dc47b9bde2d`

```dockerfile
```

-	Layers:
	-	`sha256:2b1b110ff30a55a77d4d70e693bbb5bd1a13053d66f8c004c6e8f0d0f27d8c11`  
		Last Modified: Fri, 04 Dec 2026 20:39:16 GMT  
		Size: 470.2 KB (470178 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0d3b0259588064d98ec744fef6acc3342bc6b26ca450c325a69879d0cc216238`  
		Last Modified: Fri, 04 Dec 2026 20:39:16 GMT  
		Size: 31.5 KB (31496 bytes)  
		MIME: application/vnd.in-toto+json

### `redis:8-alpine3.23` - linux; 386

```console
$ docker pull redis@sha256:786e58e8cf780b67c1e34b036fbe8bb40849e0abcc457efe57de1557652d5d6f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **22.3 MB (22288027 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:48b8d575aeba56b03c34fb9670a585a853f061eca1e6d80fd5ef3390793e9485`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["redis-server"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:53 GMT
ADD alpine-minirootfs-3.23.8-x86.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:53 GMT
CMD ["/bin/sh"]
# Fri, 04 Dec 2026 20:27:23 GMT
RUN set -eux; 	addgroup -S -g 1000 redis; 	adduser -S -G redis -u 999 redis # buildkit
# Fri, 04 Dec 2026 20:27:24 GMT
RUN set -eux; 	apk add --no-cache 		tzdata 		setpriv 	; # buildkit
# Fri, 04 Dec 2026 20:28:52 GMT
ENV REDIS_VERSION=8.12.1
# Fri, 04 Dec 2026 20:28:52 GMT
ARG REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.1/redis-full-8.12.1.tar.gz
# Fri, 04 Dec 2026 20:28:52 GMT
ARG REDIS_DOWNLOAD_SHA=452c260bfc94fad3cc7e1fc03205056b7baa3a62b5cc188a12c773475c9f475f
# Fri, 04 Dec 2026 20:28:52 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.1/redis-full-8.12.1.tar.gz REDIS_DOWNLOAD_SHA=452c260bfc94fad3cc7e1fc03205056b7baa3a62b5cc188a12c773475c9f475f
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		coreutils 		dpkg-dev dpkg 		gcc 		linux-headers 		make 		musl-dev 		openssl-dev 		zstd-dev 		g++; 		arch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	case "$arch" in 		'amd64' | 'arm64') BUILD_WITH_MODULES=yes ;; 		*) echo >&2 "Modules are NOT supported! unsupported architecture: '$arch'"; BUILD_WITH_MODULES=no ;; 	esac; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 	apk add --no-cache --virtual .module-build-deps 		autoconf 		automake 		bash 		bsd-compat-headers 		build-base 		cargo 		clang21 		clang21-static 		clang21-libclang 		cmake 		curl 		g++ 		git 		libffi-dev 		libgcc 		libtool 		llvm21-dev 		lld21 		ncurses-dev 		openssh 		openssl  		py-virtualenv 		py3-cryptography 		py3-pip 		py3-virtualenv 		python3 		python3-dev 		rsync 		tar 		unzip 		which 		xsimd 		xz; 	fi; 		pip install -q --upgrade setuptools &&  pip install -q --upgrade pip && PIP_BREAK_SYSTEM_PACKAGES=1 pip install -q addict toml jinja2 ramp-packer ;	wget -O redis.tar.gz "$REDIS_DOWNLOAD_URL"; 	echo "$REDIS_DOWNLOAD_SHA *redis.tar.gz" | sha256sum -c -; 	mkdir -p /usr/src/redis; 	tar -xzf redis.tar.gz -C /usr/src/redis --strip-components=1; 	rm redis.tar.gz; 		grep -E '^ *createBoolConfig[(]"protected-mode",.*, *1 *,.*[)],$' /usr/src/redis/src/config.c; 	sed -ri 's!^( *createBoolConfig[(]"protected-mode",.*, *)1( *,.*[)],)$!\10\2!' /usr/src/redis/src/config.c; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *0 *,.*[)],$' /usr/src/redis/src/config.c; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	extraJemallocConfigureFlags="--build=$gnuArch"; 	dpkgArch="$(dpkg --print-architecture)"; 	case "${dpkgArch##*-}" in 		amd64 | i386 | x32) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=12" ;; 		*) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=16" ;; 	esac; 	extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-hugepage=21"; 	grep -F 'cd jemalloc && ./configure ' /usr/src/redis/deps/Makefile; 	sed -ri 's!cd jemalloc && ./configure !&'"$extraJemallocConfigureFlags"' !' /usr/src/redis/deps/Makefile; 	grep -F "cd jemalloc && ./configure $extraJemallocConfigureFlags " /usr/src/redis/deps/Makefile; 		export RUST_DYN_CRT=1; 	export PATH="/usr/lib/llvm21/bin:$PATH"; 	export BUILD_TLS=yes; 	export BUILD_COMPRESSION=yes; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		export LTO=1; 		make -C /usr/src/redis/modules install-rust INSTALL_RUST_TOOLCHAIN=yes; 		make -C /usr/src/redis -j "$(nproc)" deploy; 		make -C /usr/src/redis/modules uninstall-rust INSTALL_RUST_TOOLCHAIN=yes; 	else 		make -C /usr/src/redis -j "$(nproc)" deploy redis; 	fi; 	rm -r /usr/src/redis; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .redis-rundeps $runDeps; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		apk del --no-network .module-build-deps; 	fi; 	apk del --no-network .build-deps; 	rm -rf ~/.cache ~/.gitconfig; 		redis-cli --version; 	redis-server --version; # buildkit
# Fri, 04 Dec 2026 20:28:52 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.1/redis-full-8.12.1.tar.gz REDIS_DOWNLOAD_SHA=452c260bfc94fad3cc7e1fc03205056b7baa3a62b5cc188a12c773475c9f475f
RUN mkdir /data && chown redis:redis /data # buildkit
# Fri, 04 Dec 2026 20:28:52 GMT
WORKDIR /data
# Fri, 04 Dec 2026 20:28:52 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 04 Dec 2026 20:28:52 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 04 Dec 2026 20:28:52 GMT
EXPOSE map[6379/tcp:{}]
# Fri, 04 Dec 2026 20:28:52 GMT
CMD ["redis-server"]
```

-	Layers:
	-	`sha256:f309c88c3cc61c27380090cef0250ee55a628e7b1f4670cb85c9621668452bc6`  
		Last Modified: Thu, 05 Nov 2026 18:00:59 GMT  
		Size: 3.7 MB (3678580 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0e61b60fe508ae2a454aa3d5c7fc0df5aa552bc4e64daa49e4d264afca54d828`  
		Last Modified: Fri, 04 Dec 2026 20:28:59 GMT  
		Size: 951.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d9eb7380e852677423bb9aad443eb3136a4f9d9c52eaef036680d3124608ae12`  
		Last Modified: Fri, 04 Dec 2026 20:28:59 GMT  
		Size: 201.7 KB (201689 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4cfb2d0305ffb9561f5760376133d5f8eb9a6e189cd5d777598e87a71767ba3e`  
		Last Modified: Fri, 04 Dec 2026 20:29:00 GMT  
		Size: 18.4 MB (18404492 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:16c2d6ea28d568f6fe22ad2a23051f6154257409fc937999ae4f6657c9867403`  
		Last Modified: Fri, 04 Dec 2026 20:28:59 GMT  
		Size: 99.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cac24dba39e49f7b98375a565217fa9f5bbcf1c0689de07dbc37bf2f031d9af4`  
		Last Modified: Fri, 04 Dec 2026 20:29:00 GMT  
		Size: 2.2 KB (2184 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `redis:8-alpine3.23` - unknown; unknown

```console
$ docker pull redis@sha256:1aabde8b04528b07ab15b2b6b7345ac2d52f74418f4f1e48e3ae2c5d135a0767
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **496.9 KB (496945 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:aefde0c4a7d39ff684df01eb3e124ad415a2b7d4022776f89dc64eaf1b061f63`

```dockerfile
```

-	Layers:
	-	`sha256:60bc12b16bae91a37821459d102e84fa619273d6e00799fbfe80b9094049e2cb`  
		Last Modified: Fri, 04 Dec 2026 20:28:59 GMT  
		Size: 465.7 KB (465705 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a7bbe30ad2cfb1cbe390fc82c047f4f93532e2e0dc558b961fc7c9c93e68ba7d`  
		Last Modified: Fri, 04 Dec 2026 20:28:59 GMT  
		Size: 31.2 KB (31240 bytes)  
		MIME: application/vnd.in-toto+json

### `redis:8-alpine3.23` - linux; ppc64le

```console
$ docker pull redis@sha256:e31de458023d9d40bf049674f2c649bda9df7c7f8d33d52c52f687d6b7366f94
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **24.1 MB (24128430 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c95c3ad37edccdc46579af87763ceca6cb659b36c5f345b16520fded60820099`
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
# Fri, 04 Dec 2026 20:28:33 GMT
ENV REDIS_VERSION=8.12.1
# Fri, 04 Dec 2026 20:28:33 GMT
ARG REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.1/redis-full-8.12.1.tar.gz
# Fri, 04 Dec 2026 20:28:33 GMT
ARG REDIS_DOWNLOAD_SHA=452c260bfc94fad3cc7e1fc03205056b7baa3a62b5cc188a12c773475c9f475f
# Fri, 04 Dec 2026 20:28:33 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.1/redis-full-8.12.1.tar.gz REDIS_DOWNLOAD_SHA=452c260bfc94fad3cc7e1fc03205056b7baa3a62b5cc188a12c773475c9f475f
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		coreutils 		dpkg-dev dpkg 		gcc 		linux-headers 		make 		musl-dev 		openssl-dev 		zstd-dev 		g++; 		arch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	case "$arch" in 		'amd64' | 'arm64') BUILD_WITH_MODULES=yes ;; 		*) echo >&2 "Modules are NOT supported! unsupported architecture: '$arch'"; BUILD_WITH_MODULES=no ;; 	esac; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 	apk add --no-cache --virtual .module-build-deps 		autoconf 		automake 		bash 		bsd-compat-headers 		build-base 		cargo 		clang21 		clang21-static 		clang21-libclang 		cmake 		curl 		g++ 		git 		libffi-dev 		libgcc 		libtool 		llvm21-dev 		lld21 		ncurses-dev 		openssh 		openssl  		py-virtualenv 		py3-cryptography 		py3-pip 		py3-virtualenv 		python3 		python3-dev 		rsync 		tar 		unzip 		which 		xsimd 		xz; 	fi; 		pip install -q --upgrade setuptools &&  pip install -q --upgrade pip && PIP_BREAK_SYSTEM_PACKAGES=1 pip install -q addict toml jinja2 ramp-packer ;	wget -O redis.tar.gz "$REDIS_DOWNLOAD_URL"; 	echo "$REDIS_DOWNLOAD_SHA *redis.tar.gz" | sha256sum -c -; 	mkdir -p /usr/src/redis; 	tar -xzf redis.tar.gz -C /usr/src/redis --strip-components=1; 	rm redis.tar.gz; 		grep -E '^ *createBoolConfig[(]"protected-mode",.*, *1 *,.*[)],$' /usr/src/redis/src/config.c; 	sed -ri 's!^( *createBoolConfig[(]"protected-mode",.*, *)1( *,.*[)],)$!\10\2!' /usr/src/redis/src/config.c; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *0 *,.*[)],$' /usr/src/redis/src/config.c; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	extraJemallocConfigureFlags="--build=$gnuArch"; 	dpkgArch="$(dpkg --print-architecture)"; 	case "${dpkgArch##*-}" in 		amd64 | i386 | x32) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=12" ;; 		*) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=16" ;; 	esac; 	extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-hugepage=21"; 	grep -F 'cd jemalloc && ./configure ' /usr/src/redis/deps/Makefile; 	sed -ri 's!cd jemalloc && ./configure !&'"$extraJemallocConfigureFlags"' !' /usr/src/redis/deps/Makefile; 	grep -F "cd jemalloc && ./configure $extraJemallocConfigureFlags " /usr/src/redis/deps/Makefile; 		export RUST_DYN_CRT=1; 	export PATH="/usr/lib/llvm21/bin:$PATH"; 	export BUILD_TLS=yes; 	export BUILD_COMPRESSION=yes; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		export LTO=1; 		make -C /usr/src/redis/modules install-rust INSTALL_RUST_TOOLCHAIN=yes; 		make -C /usr/src/redis -j "$(nproc)" deploy; 		make -C /usr/src/redis/modules uninstall-rust INSTALL_RUST_TOOLCHAIN=yes; 	else 		make -C /usr/src/redis -j "$(nproc)" deploy redis; 	fi; 	rm -r /usr/src/redis; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .redis-rundeps $runDeps; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		apk del --no-network .module-build-deps; 	fi; 	apk del --no-network .build-deps; 	rm -rf ~/.cache ~/.gitconfig; 		redis-cli --version; 	redis-server --version; # buildkit
# Fri, 04 Dec 2026 20:28:33 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.1/redis-full-8.12.1.tar.gz REDIS_DOWNLOAD_SHA=452c260bfc94fad3cc7e1fc03205056b7baa3a62b5cc188a12c773475c9f475f
RUN mkdir /data && chown redis:redis /data # buildkit
# Fri, 04 Dec 2026 20:28:33 GMT
WORKDIR /data
# Fri, 04 Dec 2026 20:28:34 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 04 Dec 2026 20:28:34 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 04 Dec 2026 20:28:34 GMT
EXPOSE map[6379/tcp:{}]
# Fri, 04 Dec 2026 20:28:34 GMT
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
	-	`sha256:15ea420d2e8a2eb079343a4686f4428e916a4c2caa2aea7d1309d6f482fd79be`  
		Last Modified: Fri, 04 Dec 2026 20:28:52 GMT  
		Size: 20.1 MB (20102127 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:80b28093c370df6dddd2c52a6c72c54b09e7960389abebae0cad43f1bc46b96b`  
		Last Modified: Fri, 04 Dec 2026 20:28:51 GMT  
		Size: 101.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ac7cedfa3e6c9ab944e0691798218c92037db31f91d7acc369b358eb64d040b9`  
		Last Modified: Fri, 04 Dec 2026 20:28:52 GMT  
		Size: 2.2 KB (2181 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `redis:8-alpine3.23` - unknown; unknown

```console
$ docker pull redis@sha256:cd515d1381fbe073969122ebdc25f2e55d75fdc041367e8be811772e6d888c19
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **496.5 KB (496532 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2f1cf216b870e616013eae5bf203943338b36d055fee000d225f77dfe55b1184`

```dockerfile
```

-	Layers:
	-	`sha256:fd6400b42547d1938d45ecf0a35ab3e68fefdbfc7d02b2c16cb43d39ab7eb041`  
		Last Modified: Fri, 04 Dec 2026 20:28:51 GMT  
		Size: 465.2 KB (465157 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e57624bdc881f6cede6391d2ea6dfb3800d9cf171b0c0a68a83c5ed54ae0bddc`  
		Last Modified: Fri, 04 Dec 2026 20:28:51 GMT  
		Size: 31.4 KB (31375 bytes)  
		MIME: application/vnd.in-toto+json

### `redis:8-alpine3.23` - linux; riscv64

```console
$ docker pull redis@sha256:d094fa51a4573775b6cc8847a3e38e7707c8796be502a8e0ba00cc9b5ad1c91f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **24.3 MB (24300434 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e31744a6cafab0ddb9da03813695a14b974ed44c5baa25f15d1b896f3e72988f`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["redis-server"]`

```dockerfile
# Sun, 08 Nov 2026 12:36:05 GMT
ADD alpine-minirootfs-3.23.8-riscv64.tar.gz / # buildkit
# Sun, 08 Nov 2026 12:36:05 GMT
CMD ["/bin/sh"]
# Wed, 11 Nov 2026 18:57:25 GMT
RUN set -eux; 	addgroup -S -g 1000 redis; 	adduser -S -G redis -u 999 redis # buildkit
# Tue, 24 Nov 2026 04:33:35 GMT
RUN set -eux; 	apk add --no-cache 		tzdata 		setpriv 	; # buildkit
# Tue, 24 Nov 2026 05:06:36 GMT
ENV REDIS_VERSION=8.12.0
# Tue, 24 Nov 2026 05:06:36 GMT
ARG REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.0/redis-full-8.12.0.tar.gz
# Tue, 24 Nov 2026 05:06:36 GMT
ARG REDIS_DOWNLOAD_SHA=e9d9fb3a6e62960f064f5281fcb42e99692d2c420701d151fbe4327ff57e30bd
# Tue, 24 Nov 2026 05:06:36 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.0/redis-full-8.12.0.tar.gz REDIS_DOWNLOAD_SHA=e9d9fb3a6e62960f064f5281fcb42e99692d2c420701d151fbe4327ff57e30bd
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		coreutils 		dpkg-dev dpkg 		gcc 		linux-headers 		make 		musl-dev 		openssl-dev 		zstd-dev 		g++; 		arch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	case "$arch" in 		'amd64' | 'arm64') BUILD_WITH_MODULES=yes ;; 		*) echo >&2 "Modules are NOT supported! unsupported architecture: '$arch'"; BUILD_WITH_MODULES=no ;; 	esac; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 	apk add --no-cache --virtual .module-build-deps 		autoconf 		automake 		bash 		bsd-compat-headers 		build-base 		cargo 		clang21 		clang21-static 		clang21-libclang 		cmake 		curl 		g++ 		git 		libffi-dev 		libgcc 		libtool 		llvm21-dev 		lld21 		ncurses-dev 		openssh 		openssl  		py-virtualenv 		py3-cryptography 		py3-pip 		py3-virtualenv 		python3 		python3-dev 		rsync 		tar 		unzip 		which 		xsimd 		xz; 	fi; 		pip install -q --upgrade setuptools &&  pip install -q --upgrade pip && PIP_BREAK_SYSTEM_PACKAGES=1 pip install -q addict toml jinja2 ramp-packer ;	wget -O redis.tar.gz "$REDIS_DOWNLOAD_URL"; 	echo "$REDIS_DOWNLOAD_SHA *redis.tar.gz" | sha256sum -c -; 	mkdir -p /usr/src/redis; 	tar -xzf redis.tar.gz -C /usr/src/redis --strip-components=1; 	rm redis.tar.gz; 		grep -E '^ *createBoolConfig[(]"protected-mode",.*, *1 *,.*[)],$' /usr/src/redis/src/config.c; 	sed -ri 's!^( *createBoolConfig[(]"protected-mode",.*, *)1( *,.*[)],)$!\10\2!' /usr/src/redis/src/config.c; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *0 *,.*[)],$' /usr/src/redis/src/config.c; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	extraJemallocConfigureFlags="--build=$gnuArch"; 	dpkgArch="$(dpkg --print-architecture)"; 	case "${dpkgArch##*-}" in 		amd64 | i386 | x32) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=12" ;; 		*) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=16" ;; 	esac; 	extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-hugepage=21"; 	grep -F 'cd jemalloc && ./configure ' /usr/src/redis/deps/Makefile; 	sed -ri 's!cd jemalloc && ./configure !&'"$extraJemallocConfigureFlags"' !' /usr/src/redis/deps/Makefile; 	grep -F "cd jemalloc && ./configure $extraJemallocConfigureFlags " /usr/src/redis/deps/Makefile; 		export RUST_DYN_CRT=1; 	export PATH="/usr/lib/llvm21/bin:$PATH"; 	export BUILD_TLS=yes; 	export BUILD_COMPRESSION=yes; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		export LTO=1; 		make -C /usr/src/redis/modules install-rust INSTALL_RUST_TOOLCHAIN=yes; 		make -C /usr/src/redis -j "$(nproc)" deploy; 		make -C /usr/src/redis/modules uninstall-rust INSTALL_RUST_TOOLCHAIN=yes; 	else 		make -C /usr/src/redis -j "$(nproc)" deploy redis; 	fi; 	rm -r /usr/src/redis; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .redis-rundeps $runDeps; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		apk del --no-network .module-build-deps; 	fi; 	apk del --no-network .build-deps; 	rm -rf ~/.cache ~/.gitconfig; 		redis-cli --version; 	redis-server --version; # buildkit
# Tue, 24 Nov 2026 05:06:36 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.0/redis-full-8.12.0.tar.gz REDIS_DOWNLOAD_SHA=e9d9fb3a6e62960f064f5281fcb42e99692d2c420701d151fbe4327ff57e30bd
RUN mkdir /data && chown redis:redis /data # buildkit
# Tue, 24 Nov 2026 05:06:37 GMT
WORKDIR /data
# Tue, 24 Nov 2026 05:06:37 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Tue, 24 Nov 2026 05:06:37 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Tue, 24 Nov 2026 05:06:37 GMT
EXPOSE map[6379/tcp:{}]
# Tue, 24 Nov 2026 05:06:37 GMT
CMD ["redis-server"]
```

-	Layers:
	-	`sha256:40d8941112ffcb85e567141e79f094eb8ab795e6e171c6548ddc812cd9b19486`  
		Last Modified: Sun, 08 Nov 2026 12:36:40 GMT  
		Size: 3.6 MB (3580129 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:33f4dc669a328ca1b3b016467665dddd042f74bc086d2544749f327d159835b8`  
		Last Modified: Wed, 11 Nov 2026 19:32:01 GMT  
		Size: 950.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b8c5d19ff61ce472002431aa47bd7c62acaad12a98ee38e68dafde3a59482e02`  
		Last Modified: Tue, 24 Nov 2026 05:08:09 GMT  
		Size: 201.2 KB (201225 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:53fa7d9b25dc8530f32893bc002712daa725f5417ae236044c0bf3db9dc05447`  
		Last Modified: Tue, 24 Nov 2026 05:08:12 GMT  
		Size: 20.5 MB (20515816 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1beef6919391933647ad043bc4943e1c6a388c864d5e18a9ad25a71d92f81c3e`  
		Last Modified: Tue, 24 Nov 2026 05:08:09 GMT  
		Size: 100.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b515fbafd054222513bc61a377bb60f8985e66ff94c5927bf87936b66095da22`  
		Last Modified: Tue, 24 Nov 2026 05:08:09 GMT  
		Size: 2.2 KB (2182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `redis:8-alpine3.23` - unknown; unknown

```console
$ docker pull redis@sha256:76c8bc1f23581b674299a7c1db213c45b736e84c6ad8af6124d10c213285f71b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **496.5 KB (496521 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9c673921e1c2eab5626164e0d0ec885e413380c071fabd0dc9cfccc42ad75a50`

```dockerfile
```

-	Layers:
	-	`sha256:0cd1c74f1d4ec58325d609ee79989982987c5aa1e731eac8d7378e0137422b3c`  
		Last Modified: Tue, 24 Nov 2026 05:08:09 GMT  
		Size: 465.1 KB (465147 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:69e8c4c36a0eb7af07ab2d88faac2e3791a289856beaa9f433a64d6370f49cc7`  
		Last Modified: Tue, 24 Nov 2026 05:08:09 GMT  
		Size: 31.4 KB (31374 bytes)  
		MIME: application/vnd.in-toto+json

### `redis:8-alpine3.23` - linux; s390x

```console
$ docker pull redis@sha256:6c834fded0d7f71418ca9d7458d432fc7be935e61266694d481e83caaa9a7fe1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **23.3 MB (23320401 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a50628ad7c22e73904dcac52c0cf29d197d04cfe1211ccf07ee67af6a6e81587`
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
# Fri, 04 Dec 2026 20:28:29 GMT
ENV REDIS_VERSION=8.12.1
# Fri, 04 Dec 2026 20:28:29 GMT
ARG REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.1/redis-full-8.12.1.tar.gz
# Fri, 04 Dec 2026 20:28:29 GMT
ARG REDIS_DOWNLOAD_SHA=452c260bfc94fad3cc7e1fc03205056b7baa3a62b5cc188a12c773475c9f475f
# Fri, 04 Dec 2026 20:28:29 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.1/redis-full-8.12.1.tar.gz REDIS_DOWNLOAD_SHA=452c260bfc94fad3cc7e1fc03205056b7baa3a62b5cc188a12c773475c9f475f
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		coreutils 		dpkg-dev dpkg 		gcc 		linux-headers 		make 		musl-dev 		openssl-dev 		zstd-dev 		g++; 		arch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	case "$arch" in 		'amd64' | 'arm64') BUILD_WITH_MODULES=yes ;; 		*) echo >&2 "Modules are NOT supported! unsupported architecture: '$arch'"; BUILD_WITH_MODULES=no ;; 	esac; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 	apk add --no-cache --virtual .module-build-deps 		autoconf 		automake 		bash 		bsd-compat-headers 		build-base 		cargo 		clang21 		clang21-static 		clang21-libclang 		cmake 		curl 		g++ 		git 		libffi-dev 		libgcc 		libtool 		llvm21-dev 		lld21 		ncurses-dev 		openssh 		openssl  		py-virtualenv 		py3-cryptography 		py3-pip 		py3-virtualenv 		python3 		python3-dev 		rsync 		tar 		unzip 		which 		xsimd 		xz; 	fi; 		pip install -q --upgrade setuptools &&  pip install -q --upgrade pip && PIP_BREAK_SYSTEM_PACKAGES=1 pip install -q addict toml jinja2 ramp-packer ;	wget -O redis.tar.gz "$REDIS_DOWNLOAD_URL"; 	echo "$REDIS_DOWNLOAD_SHA *redis.tar.gz" | sha256sum -c -; 	mkdir -p /usr/src/redis; 	tar -xzf redis.tar.gz -C /usr/src/redis --strip-components=1; 	rm redis.tar.gz; 		grep -E '^ *createBoolConfig[(]"protected-mode",.*, *1 *,.*[)],$' /usr/src/redis/src/config.c; 	sed -ri 's!^( *createBoolConfig[(]"protected-mode",.*, *)1( *,.*[)],)$!\10\2!' /usr/src/redis/src/config.c; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *0 *,.*[)],$' /usr/src/redis/src/config.c; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	extraJemallocConfigureFlags="--build=$gnuArch"; 	dpkgArch="$(dpkg --print-architecture)"; 	case "${dpkgArch##*-}" in 		amd64 | i386 | x32) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=12" ;; 		*) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=16" ;; 	esac; 	extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-hugepage=21"; 	grep -F 'cd jemalloc && ./configure ' /usr/src/redis/deps/Makefile; 	sed -ri 's!cd jemalloc && ./configure !&'"$extraJemallocConfigureFlags"' !' /usr/src/redis/deps/Makefile; 	grep -F "cd jemalloc && ./configure $extraJemallocConfigureFlags " /usr/src/redis/deps/Makefile; 		export RUST_DYN_CRT=1; 	export PATH="/usr/lib/llvm21/bin:$PATH"; 	export BUILD_TLS=yes; 	export BUILD_COMPRESSION=yes; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		export LTO=1; 		make -C /usr/src/redis/modules install-rust INSTALL_RUST_TOOLCHAIN=yes; 		make -C /usr/src/redis -j "$(nproc)" deploy; 		make -C /usr/src/redis/modules uninstall-rust INSTALL_RUST_TOOLCHAIN=yes; 	else 		make -C /usr/src/redis -j "$(nproc)" deploy redis; 	fi; 	rm -r /usr/src/redis; 		runDeps="$( 		scanelf --needed --nobanner --format '%n#p' --recursive /usr/local 			| tr ',' '\n' 			| sort -u 			| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 	)"; 	apk add --no-network --virtual .redis-rundeps $runDeps; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		apk del --no-network .module-build-deps; 	fi; 	apk del --no-network .build-deps; 	rm -rf ~/.cache ~/.gitconfig; 		redis-cli --version; 	redis-server --version; # buildkit
# Fri, 04 Dec 2026 20:28:29 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/releases/download/8.12.1/redis-full-8.12.1.tar.gz REDIS_DOWNLOAD_SHA=452c260bfc94fad3cc7e1fc03205056b7baa3a62b5cc188a12c773475c9f475f
RUN mkdir /data && chown redis:redis /data # buildkit
# Fri, 04 Dec 2026 20:28:29 GMT
WORKDIR /data
# Fri, 04 Dec 2026 20:28:29 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 04 Dec 2026 20:28:29 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 04 Dec 2026 20:28:29 GMT
EXPOSE map[6379/tcp:{}]
# Fri, 04 Dec 2026 20:28:29 GMT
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
	-	`sha256:725c0998651444d1e2397255c7a10fdf7499a1f268bff9691eca93322d304e71`  
		Last Modified: Fri, 04 Dec 2026 20:28:41 GMT  
		Size: 19.4 MB (19395496 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3b06fcdb8a5d54981ea028b2be67c4dadf8668423bbf100890bd3595c9a48e70`  
		Last Modified: Fri, 04 Dec 2026 20:28:41 GMT  
		Size: 99.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:26ec266cdd8d678b8205b9efa739003413025df101ae0bc1c909711a062663dc`  
		Last Modified: Fri, 04 Dec 2026 20:28:42 GMT  
		Size: 2.2 KB (2181 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `redis:8-alpine3.23` - unknown; unknown

```console
$ docker pull redis@sha256:83a1e8d94d19d1b89efcdb9f3cfb9404ccf12f69995e37a0d141b4cb716c5fcb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **496.4 KB (496397 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dcc6c767b76c48e61116dd64e0fedb5389a6df4cf552c8aaff45a6690003c9ad`

```dockerfile
```

-	Layers:
	-	`sha256:ceb16b3ef04704b50cd7a1b21c16aad3fd4097853d98808c10832eba7ac1559e`  
		Last Modified: Fri, 04 Dec 2026 20:28:41 GMT  
		Size: 465.1 KB (465099 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f9259b6039aabed0d7995361130b2556fc33a398021058213e4293fcb48f0ca0`  
		Last Modified: Fri, 04 Dec 2026 20:28:41 GMT  
		Size: 31.3 KB (31298 bytes)  
		MIME: application/vnd.in-toto+json
