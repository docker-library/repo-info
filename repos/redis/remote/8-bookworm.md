## `redis:8-bookworm`

```console
$ docker pull redis@sha256:b5f8ef9acac81e0c2fde20f83f69e9c7dc6491f9a8e21c1f7e2cad20605edfa3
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
$ docker pull redis@sha256:232593dc0dc192a0b0e2e6128533d489f304077ae765cc01047c20851d5cb913
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **52.9 MB (52923647 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ed1df2dae8307327e283c5f722f1359fa5e6275eb83622b90359d89928ae94eb`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["redis-server"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Fri, 04 Dec 2026 20:34:22 GMT
RUN set -eux; 	groupadd -r -g 999 redis; 	useradd -r -g redis -u 999 redis # buildkit
# Fri, 04 Dec 2026 20:34:24 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		tzdata 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 04 Dec 2026 20:41:13 GMT
ENV REDIS_VERSION=8.2.12
# Fri, 04 Dec 2026 20:41:13 GMT
ARG REDIS_DOWNLOAD_URL=https://github.com/redis/redis/archive/refs/tags/8.2.12.tar.gz
# Fri, 04 Dec 2026 20:41:13 GMT
ARG REDIS_DOWNLOAD_SHA=daa071e4efdcac4ccdadcfcb7021f973ce162455177f4d4795f2ceb7e883b796
# Fri, 04 Dec 2026 20:41:13 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/archive/refs/tags/8.2.12.tar.gz REDIS_DOWNLOAD_SHA=daa071e4efdcac4ccdadcfcb7021f973ce162455177f4d4795f2ceb7e883b796
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		wget 		dpkg-dev 		gcc 		g++ 		libc6-dev 		libssl-dev 		make; 		arch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	case "$arch" in 		'amd64') export BUILD_WITH_MODULES=yes; export INSTALL_RUST_TOOLCHAIN=yes; export DISABLE_WERRORS=yes ;; 		'arm64') export BUILD_WITH_MODULES=yes; export INSTALL_RUST_TOOLCHAIN=yes; export DISABLE_WERRORS=yes ;; 		*) echo >&2 "Modules are NOT supported! unsupported architecture: '$arch'"; export BUILD_WITH_MODULES=no ;; 	esac; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		apt-get install -y --no-install-recommends 			git 			cmake 			python3 			python3-pip 			python3-venv 			python3-dev 			unzip 			rsync 			clang 			automake 			autoconf 			libtool 			g++; 	fi; 		rm -rf /var/lib/apt/lists/*; 		wget -O redis.tar.gz "$REDIS_DOWNLOAD_URL"; 	echo "$REDIS_DOWNLOAD_SHA *redis.tar.gz" | sha256sum -c -; 	mkdir -p /usr/src/redis; 	tar -xzf redis.tar.gz -C /usr/src/redis --strip-components=1; 	rm redis.tar.gz; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *1 *,.*[)],$' /usr/src/redis/src/config.c; 	sed -ri 's!^( *createBoolConfig[(]"protected-mode",.*, *)1( *,.*[)],)$!\10\2!' /usr/src/redis/src/config.c; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *0 *,.*[)],$' /usr/src/redis/src/config.c; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	extraJemallocConfigureFlags="--build=$gnuArch"; 	case "${arch##*-}" in 		amd64 | i386 | x32) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=12" ;; 		*) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=16" ;; 	esac; 	extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-hugepage=21"; 	grep -F 'cd jemalloc && ./configure ' /usr/src/redis/deps/Makefile; 	sed -ri 's!cd jemalloc && ./configure !&'"$extraJemallocConfigureFlags"' !' /usr/src/redis/deps/Makefile; 	grep -F "cd jemalloc && ./configure $extraJemallocConfigureFlags " /usr/src/redis/deps/Makefile; 		export BUILD_TLS=yes; 	make -C /usr/src/redis -j "$(nproc)" all; 	make -C /usr/src/redis install; 	make -C /usr/src/redis distclean; 	rm -r /usr/src/redis; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/cache/debconf/*; 		redis-cli --version; 	redis-server --version # buildkit
# Fri, 04 Dec 2026 20:41:14 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/archive/refs/tags/8.2.12.tar.gz REDIS_DOWNLOAD_SHA=daa071e4efdcac4ccdadcfcb7021f973ce162455177f4d4795f2ceb7e883b796
RUN mkdir /data && chown redis:redis /data # buildkit
# Fri, 04 Dec 2026 20:41:14 GMT
VOLUME [/data]
# Fri, 04 Dec 2026 20:41:14 GMT
WORKDIR /data
# Fri, 04 Dec 2026 20:41:14 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 04 Dec 2026 20:41:14 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 04 Dec 2026 20:41:14 GMT
EXPOSE map[6379/tcp:{}]
# Fri, 04 Dec 2026 20:41:14 GMT
CMD ["redis-server"]
```

-	Layers:
	-	`sha256:b1dd3d113aab1041fd80cc61d9db7ffbc058f756bf46fc149a0d9aa8b85935f4`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 28.2 MB (28247960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:52eeea76e8004b0fb1cd02a9daf22b0f7396aae4788e32379e873ae77d1f823a`  
		Last Modified: Fri, 04 Dec 2026 20:41:22 GMT  
		Size: 1.1 KB (1101 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f6f65c873c2ea7c4321346b807ef1a74e0805fc1689d81593eee9532c04b8f4`  
		Last Modified: Fri, 04 Dec 2026 20:41:22 GMT  
		Size: 874.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8802cb7cf9f8faf3b97e519c13405fbbf6faf0772173df26971819b4cbaa150b`  
		Last Modified: Fri, 04 Dec 2026 20:41:23 GMT  
		Size: 24.7 MB (24671397 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2780eb923a55a82e153afe41dc3613da6437998a7d58fb79db1b5ddf666576ab`  
		Last Modified: Fri, 04 Dec 2026 20:41:22 GMT  
		Size: 96.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9d20dec9f8e40f45a6fa8d63168291ace8b96bc2a8b5eed0dc5da9f8b95bd6a2`  
		Last Modified: Fri, 04 Dec 2026 20:41:23 GMT  
		Size: 2.2 KB (2187 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `redis:8-bookworm` - unknown; unknown

```console
$ docker pull redis@sha256:f0bb655f757700fa504f2eac006742d1ed29df28da34282c458d53ce862d1863
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2400928 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:47a784077c6443435f6521874e6ecec9acebff3587ca7af1cd960949ef5a39d1`

```dockerfile
```

-	Layers:
	-	`sha256:32b25421d0a56274bcae33862f089f3f12a83d973a2607726356121a8d85b0cc`  
		Last Modified: Fri, 04 Dec 2026 20:41:22 GMT  
		Size: 2.4 MB (2373204 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6f594066b8e67b698c994a4784486ee0bb1e2ab7675e37f6771bc520d7ab15a5`  
		Last Modified: Fri, 04 Dec 2026 20:41:22 GMT  
		Size: 27.7 KB (27724 bytes)  
		MIME: application/vnd.in-toto+json

### `redis:8-bookworm` - linux; arm variant v7

```console
$ docker pull redis@sha256:c6572ee7318fec5b9d0e75183caa8fe836553639d59777c8d160238a92abd08f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **39.0 MB (38974930 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4db56f41ea447f85d017e9cd181e49c0361ff74391d729b323a1ecd2294e903f`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["redis-server"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'bookworm' '@1795392000'
# Fri, 04 Dec 2026 20:30:49 GMT
RUN set -eux; 	groupadd -r -g 999 redis; 	useradd -r -g redis -u 999 redis # buildkit
# Fri, 04 Dec 2026 20:30:52 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		tzdata 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 04 Dec 2026 20:31:48 GMT
ENV REDIS_VERSION=8.2.12
# Fri, 04 Dec 2026 20:31:48 GMT
ARG REDIS_DOWNLOAD_URL=https://github.com/redis/redis/archive/refs/tags/8.2.12.tar.gz
# Fri, 04 Dec 2026 20:31:48 GMT
ARG REDIS_DOWNLOAD_SHA=daa071e4efdcac4ccdadcfcb7021f973ce162455177f4d4795f2ceb7e883b796
# Fri, 04 Dec 2026 20:31:48 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/archive/refs/tags/8.2.12.tar.gz REDIS_DOWNLOAD_SHA=daa071e4efdcac4ccdadcfcb7021f973ce162455177f4d4795f2ceb7e883b796
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		wget 		dpkg-dev 		gcc 		g++ 		libc6-dev 		libssl-dev 		make; 		arch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	case "$arch" in 		'amd64') export BUILD_WITH_MODULES=yes; export INSTALL_RUST_TOOLCHAIN=yes; export DISABLE_WERRORS=yes ;; 		'arm64') export BUILD_WITH_MODULES=yes; export INSTALL_RUST_TOOLCHAIN=yes; export DISABLE_WERRORS=yes ;; 		*) echo >&2 "Modules are NOT supported! unsupported architecture: '$arch'"; export BUILD_WITH_MODULES=no ;; 	esac; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		apt-get install -y --no-install-recommends 			git 			cmake 			python3 			python3-pip 			python3-venv 			python3-dev 			unzip 			rsync 			clang 			automake 			autoconf 			libtool 			g++; 	fi; 		rm -rf /var/lib/apt/lists/*; 		wget -O redis.tar.gz "$REDIS_DOWNLOAD_URL"; 	echo "$REDIS_DOWNLOAD_SHA *redis.tar.gz" | sha256sum -c -; 	mkdir -p /usr/src/redis; 	tar -xzf redis.tar.gz -C /usr/src/redis --strip-components=1; 	rm redis.tar.gz; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *1 *,.*[)],$' /usr/src/redis/src/config.c; 	sed -ri 's!^( *createBoolConfig[(]"protected-mode",.*, *)1( *,.*[)],)$!\10\2!' /usr/src/redis/src/config.c; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *0 *,.*[)],$' /usr/src/redis/src/config.c; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	extraJemallocConfigureFlags="--build=$gnuArch"; 	case "${arch##*-}" in 		amd64 | i386 | x32) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=12" ;; 		*) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=16" ;; 	esac; 	extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-hugepage=21"; 	grep -F 'cd jemalloc && ./configure ' /usr/src/redis/deps/Makefile; 	sed -ri 's!cd jemalloc && ./configure !&'"$extraJemallocConfigureFlags"' !' /usr/src/redis/deps/Makefile; 	grep -F "cd jemalloc && ./configure $extraJemallocConfigureFlags " /usr/src/redis/deps/Makefile; 		export BUILD_TLS=yes; 	make -C /usr/src/redis -j "$(nproc)" all; 	make -C /usr/src/redis install; 	make -C /usr/src/redis distclean; 	rm -r /usr/src/redis; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/cache/debconf/*; 		redis-cli --version; 	redis-server --version # buildkit
# Fri, 04 Dec 2026 20:31:48 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/archive/refs/tags/8.2.12.tar.gz REDIS_DOWNLOAD_SHA=daa071e4efdcac4ccdadcfcb7021f973ce162455177f4d4795f2ceb7e883b796
RUN mkdir /data && chown redis:redis /data # buildkit
# Fri, 04 Dec 2026 20:31:48 GMT
VOLUME [/data]
# Fri, 04 Dec 2026 20:31:48 GMT
WORKDIR /data
# Fri, 04 Dec 2026 20:31:48 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 04 Dec 2026 20:31:48 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 04 Dec 2026 20:31:48 GMT
EXPOSE map[6379/tcp:{}]
# Fri, 04 Dec 2026 20:31:48 GMT
CMD ["redis-server"]
```

-	Layers:
	-	`sha256:dbe4636f037e07987ed4c9269c75a4aa8678e0b031a1905bc2239bdd57cdf136`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 24.0 MB (23961330 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:91226608d833d72e435c388cf91b8e71deb11f2e01153771116e32518ff15faa`  
		Last Modified: Fri, 04 Dec 2026 20:31:56 GMT  
		Size: 1.1 KB (1098 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0bd86c703f5de245f1c9655b8d6f62a51f35fdfc0c520fb226527f84ca702028`  
		Last Modified: Fri, 04 Dec 2026 20:31:56 GMT  
		Size: 874.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c2eeea21eb1d08ee5957eabe3f9c7b9801f3004d93a5b3268edfc1083b35162a`  
		Last Modified: Fri, 04 Dec 2026 20:31:56 GMT  
		Size: 15.0 MB (15009316 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5182d8345aec7ca85aaec379aba4aaa54b4136c7ffba28a1f03595ac25fb239c`  
		Last Modified: Fri, 04 Dec 2026 20:31:56 GMT  
		Size: 97.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fd8d13303e8e1f88f43f36da2b0a2f660a2ef7bc8550c4929a8e9271404e119a`  
		Last Modified: Fri, 04 Dec 2026 20:31:57 GMT  
		Size: 2.2 KB (2183 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `redis:8-bookworm` - unknown; unknown

```console
$ docker pull redis@sha256:cdfec786979d5d6e350ec4d187ceb059e7c292bac5aacd670f453a5375616bde
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2403264 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:975e2ecab11f9244c47e7278252ab9352907384dc70f2c9d73d515983fe5e05e`

```dockerfile
```

-	Layers:
	-	`sha256:8cb3e559485b6b5d546ec7e49791cc2388d24f62448f53da0be2ec641b0703f5`  
		Last Modified: Fri, 04 Dec 2026 20:31:56 GMT  
		Size: 2.4 MB (2375405 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3afb2da16cb6665d4b74c9ac37727a3a854a50542fb4831dba4a62f4f72b4536`  
		Last Modified: Fri, 04 Dec 2026 20:31:56 GMT  
		Size: 27.9 KB (27859 bytes)  
		MIME: application/vnd.in-toto+json

### `redis:8-bookworm` - linux; arm64 variant v8

```console
$ docker pull redis@sha256:0c2c2c9c6afe9698693b7cd388c0f7cca5a87a69a59d962b2eb6b03f83e049a2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **52.4 MB (52371724 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d6b8760a9b970031e0506016c87b68418d8fd2c951daf7815106deb9ad23f09e`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["redis-server"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Fri, 04 Dec 2026 20:34:04 GMT
RUN set -eux; 	groupadd -r -g 999 redis; 	useradd -r -g redis -u 999 redis # buildkit
# Fri, 04 Dec 2026 20:34:06 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		tzdata 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 04 Dec 2026 20:40:32 GMT
ENV REDIS_VERSION=8.2.12
# Fri, 04 Dec 2026 20:40:32 GMT
ARG REDIS_DOWNLOAD_URL=https://github.com/redis/redis/archive/refs/tags/8.2.12.tar.gz
# Fri, 04 Dec 2026 20:40:32 GMT
ARG REDIS_DOWNLOAD_SHA=daa071e4efdcac4ccdadcfcb7021f973ce162455177f4d4795f2ceb7e883b796
# Fri, 04 Dec 2026 20:40:32 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/archive/refs/tags/8.2.12.tar.gz REDIS_DOWNLOAD_SHA=daa071e4efdcac4ccdadcfcb7021f973ce162455177f4d4795f2ceb7e883b796
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		wget 		dpkg-dev 		gcc 		g++ 		libc6-dev 		libssl-dev 		make; 		arch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	case "$arch" in 		'amd64') export BUILD_WITH_MODULES=yes; export INSTALL_RUST_TOOLCHAIN=yes; export DISABLE_WERRORS=yes ;; 		'arm64') export BUILD_WITH_MODULES=yes; export INSTALL_RUST_TOOLCHAIN=yes; export DISABLE_WERRORS=yes ;; 		*) echo >&2 "Modules are NOT supported! unsupported architecture: '$arch'"; export BUILD_WITH_MODULES=no ;; 	esac; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		apt-get install -y --no-install-recommends 			git 			cmake 			python3 			python3-pip 			python3-venv 			python3-dev 			unzip 			rsync 			clang 			automake 			autoconf 			libtool 			g++; 	fi; 		rm -rf /var/lib/apt/lists/*; 		wget -O redis.tar.gz "$REDIS_DOWNLOAD_URL"; 	echo "$REDIS_DOWNLOAD_SHA *redis.tar.gz" | sha256sum -c -; 	mkdir -p /usr/src/redis; 	tar -xzf redis.tar.gz -C /usr/src/redis --strip-components=1; 	rm redis.tar.gz; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *1 *,.*[)],$' /usr/src/redis/src/config.c; 	sed -ri 's!^( *createBoolConfig[(]"protected-mode",.*, *)1( *,.*[)],)$!\10\2!' /usr/src/redis/src/config.c; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *0 *,.*[)],$' /usr/src/redis/src/config.c; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	extraJemallocConfigureFlags="--build=$gnuArch"; 	case "${arch##*-}" in 		amd64 | i386 | x32) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=12" ;; 		*) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=16" ;; 	esac; 	extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-hugepage=21"; 	grep -F 'cd jemalloc && ./configure ' /usr/src/redis/deps/Makefile; 	sed -ri 's!cd jemalloc && ./configure !&'"$extraJemallocConfigureFlags"' !' /usr/src/redis/deps/Makefile; 	grep -F "cd jemalloc && ./configure $extraJemallocConfigureFlags " /usr/src/redis/deps/Makefile; 		export BUILD_TLS=yes; 	make -C /usr/src/redis -j "$(nproc)" all; 	make -C /usr/src/redis install; 	make -C /usr/src/redis distclean; 	rm -r /usr/src/redis; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/cache/debconf/*; 		redis-cli --version; 	redis-server --version # buildkit
# Fri, 04 Dec 2026 20:40:32 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/archive/refs/tags/8.2.12.tar.gz REDIS_DOWNLOAD_SHA=daa071e4efdcac4ccdadcfcb7021f973ce162455177f4d4795f2ceb7e883b796
RUN mkdir /data && chown redis:redis /data # buildkit
# Fri, 04 Dec 2026 20:40:32 GMT
VOLUME [/data]
# Fri, 04 Dec 2026 20:40:32 GMT
WORKDIR /data
# Fri, 04 Dec 2026 20:40:32 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 04 Dec 2026 20:40:32 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 04 Dec 2026 20:40:32 GMT
EXPOSE map[6379/tcp:{}]
# Fri, 04 Dec 2026 20:40:32 GMT
CMD ["redis-server"]
```

-	Layers:
	-	`sha256:7f1aa0b5c351d0542b2066749ed47608e5873bcdd1fd14f4df6f0a05cac02f8e`  
		Last Modified: Tue, 24 Nov 2026 03:40:09 GMT  
		Size: 28.1 MB (28144305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fbe6c685ad57b8347e3544aeadfc5b0673f4f3cbd4f720f2b23f11b42083265d`  
		Last Modified: Fri, 04 Dec 2026 20:40:40 GMT  
		Size: 1.1 KB (1102 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9e142acd9f4f391eb06ec0e5e15829100b0cce4d524eb1ac540de79537373fc4`  
		Last Modified: Fri, 04 Dec 2026 20:40:40 GMT  
		Size: 874.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b604f11c42c4708f922d118a61ffef83fbb3c6217095155e30c0be6304f1b7b7`  
		Last Modified: Fri, 04 Dec 2026 20:40:41 GMT  
		Size: 24.2 MB (24223125 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b2e9d73bdc24e14f0307e79a0e1be172f85bae758fe6e8e522e3e5fc150aa1e7`  
		Last Modified: Fri, 04 Dec 2026 20:40:40 GMT  
		Size: 96.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0290be59c6f4cc3ff8d9b16122e2231ee049aff4da741c4e751396fd0f4a5565`  
		Last Modified: Fri, 04 Dec 2026 20:40:42 GMT  
		Size: 2.2 KB (2190 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `redis:8-bookworm` - unknown; unknown

```console
$ docker pull redis@sha256:0d7a1ffe2c558e62f6ea8edfd530eb73d462e9108434a80b427f64a4e2b8ce24
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2401382 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:11c03dd684605b021eed3854e199074bd77c5efe8b71628659739373c661ffed`

```dockerfile
```

-	Layers:
	-	`sha256:91517b4fbc9fde486b47c1d60e991204781cfe28c80f4d20b4573b179842229e`  
		Last Modified: Fri, 04 Dec 2026 20:40:41 GMT  
		Size: 2.4 MB (2373485 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:229f1e4557916eba9c7977c6aa256d3dc6a71f626e0fe4485d8fad6b1b562c50`  
		Last Modified: Fri, 04 Dec 2026 20:40:40 GMT  
		Size: 27.9 KB (27897 bytes)  
		MIME: application/vnd.in-toto+json

### `redis:8-bookworm` - linux; 386

```console
$ docker pull redis@sha256:fb050fb2ac3eb76d2f3682968c7901d1d87ef9d01aa2f2785c3d780391e5e78f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **44.4 MB (44423563 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:caa4ba71d687b632af67a7293022e5b252c13db665e22f28d235e56bd2059d0b`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["redis-server"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'bookworm' '@1795392000'
# Fri, 04 Dec 2026 20:29:07 GMT
RUN set -eux; 	groupadd -r -g 999 redis; 	useradd -r -g redis -u 999 redis # buildkit
# Fri, 04 Dec 2026 20:29:09 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		tzdata 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 04 Dec 2026 20:30:01 GMT
ENV REDIS_VERSION=8.2.12
# Fri, 04 Dec 2026 20:30:01 GMT
ARG REDIS_DOWNLOAD_URL=https://github.com/redis/redis/archive/refs/tags/8.2.12.tar.gz
# Fri, 04 Dec 2026 20:30:01 GMT
ARG REDIS_DOWNLOAD_SHA=daa071e4efdcac4ccdadcfcb7021f973ce162455177f4d4795f2ceb7e883b796
# Fri, 04 Dec 2026 20:30:01 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/archive/refs/tags/8.2.12.tar.gz REDIS_DOWNLOAD_SHA=daa071e4efdcac4ccdadcfcb7021f973ce162455177f4d4795f2ceb7e883b796
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		wget 		dpkg-dev 		gcc 		g++ 		libc6-dev 		libssl-dev 		make; 		arch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	case "$arch" in 		'amd64') export BUILD_WITH_MODULES=yes; export INSTALL_RUST_TOOLCHAIN=yes; export DISABLE_WERRORS=yes ;; 		'arm64') export BUILD_WITH_MODULES=yes; export INSTALL_RUST_TOOLCHAIN=yes; export DISABLE_WERRORS=yes ;; 		*) echo >&2 "Modules are NOT supported! unsupported architecture: '$arch'"; export BUILD_WITH_MODULES=no ;; 	esac; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		apt-get install -y --no-install-recommends 			git 			cmake 			python3 			python3-pip 			python3-venv 			python3-dev 			unzip 			rsync 			clang 			automake 			autoconf 			libtool 			g++; 	fi; 		rm -rf /var/lib/apt/lists/*; 		wget -O redis.tar.gz "$REDIS_DOWNLOAD_URL"; 	echo "$REDIS_DOWNLOAD_SHA *redis.tar.gz" | sha256sum -c -; 	mkdir -p /usr/src/redis; 	tar -xzf redis.tar.gz -C /usr/src/redis --strip-components=1; 	rm redis.tar.gz; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *1 *,.*[)],$' /usr/src/redis/src/config.c; 	sed -ri 's!^( *createBoolConfig[(]"protected-mode",.*, *)1( *,.*[)],)$!\10\2!' /usr/src/redis/src/config.c; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *0 *,.*[)],$' /usr/src/redis/src/config.c; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	extraJemallocConfigureFlags="--build=$gnuArch"; 	case "${arch##*-}" in 		amd64 | i386 | x32) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=12" ;; 		*) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=16" ;; 	esac; 	extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-hugepage=21"; 	grep -F 'cd jemalloc && ./configure ' /usr/src/redis/deps/Makefile; 	sed -ri 's!cd jemalloc && ./configure !&'"$extraJemallocConfigureFlags"' !' /usr/src/redis/deps/Makefile; 	grep -F "cd jemalloc && ./configure $extraJemallocConfigureFlags " /usr/src/redis/deps/Makefile; 		export BUILD_TLS=yes; 	make -C /usr/src/redis -j "$(nproc)" all; 	make -C /usr/src/redis install; 	make -C /usr/src/redis distclean; 	rm -r /usr/src/redis; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/cache/debconf/*; 		redis-cli --version; 	redis-server --version # buildkit
# Fri, 04 Dec 2026 20:30:01 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/archive/refs/tags/8.2.12.tar.gz REDIS_DOWNLOAD_SHA=daa071e4efdcac4ccdadcfcb7021f973ce162455177f4d4795f2ceb7e883b796
RUN mkdir /data && chown redis:redis /data # buildkit
# Fri, 04 Dec 2026 20:30:01 GMT
VOLUME [/data]
# Fri, 04 Dec 2026 20:30:01 GMT
WORKDIR /data
# Fri, 04 Dec 2026 20:30:01 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 04 Dec 2026 20:30:01 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 04 Dec 2026 20:30:01 GMT
EXPOSE map[6379/tcp:{}]
# Fri, 04 Dec 2026 20:30:01 GMT
CMD ["redis-server"]
```

-	Layers:
	-	`sha256:1cde02d171534450b668912ef8ef66ab259bfca33204cf933a2860bfd06fe63b`  
		Last Modified: Tue, 24 Nov 2026 03:40:03 GMT  
		Size: 29.2 MB (29239212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:83bd5ed273db44355c120c647bcdfc4ecc3e32db04d6ddda5b9b2cce57afa402`  
		Last Modified: Fri, 04 Dec 2026 20:30:08 GMT  
		Size: 1.1 KB (1102 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2b48df2eee4d48f4b5cdb951736338afe67584619277bb426c881f69496baece`  
		Last Modified: Fri, 04 Dec 2026 20:30:08 GMT  
		Size: 873.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d01974f4130d8ad1e6c11c9dac2c4e649cf469052667265606e517ffc7d598d1`  
		Last Modified: Fri, 04 Dec 2026 20:30:08 GMT  
		Size: 15.2 MB (15180065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:97b18bf20905103bf68f6bd0d00038439ee112901baf91420328cf9dfcfe5b8e`  
		Last Modified: Fri, 04 Dec 2026 20:30:08 GMT  
		Size: 97.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3c4c07d2d4aa9b177594482f4a6ded9480da9b392898511921df768813f9e9fb`  
		Last Modified: Fri, 04 Dec 2026 20:30:09 GMT  
		Size: 2.2 KB (2182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `redis:8-bookworm` - unknown; unknown

```console
$ docker pull redis@sha256:f06d685f40a79705ec9a00fdfbc30f5664bd2700046d9149dd5f724cbcdf9132
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2398017 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ee3675bf4898f6ce5486895c54bfa63995324a786fe8e68facdb25fb0ee517c0`

```dockerfile
```

-	Layers:
	-	`sha256:29e44ae722964a09ca144f0b690f3b0885821747a3fb294f21e19255aae3327a`  
		Last Modified: Fri, 04 Dec 2026 20:30:08 GMT  
		Size: 2.4 MB (2370341 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9e2bada6769ace6d5e2c8bfe970ae845fae1ba4ddc9ef5b625d8d5e72d118933`  
		Last Modified: Fri, 04 Dec 2026 20:30:08 GMT  
		Size: 27.7 KB (27676 bytes)  
		MIME: application/vnd.in-toto+json

### `redis:8-bookworm` - linux; ppc64le

```console
$ docker pull redis@sha256:a55760a8629304ba48cbbd95f4efd9b5555112e3133cdaac1563a0f49d8e8c30
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **48.9 MB (48949743 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:71662acf57cbbcd400d2cf1d90749861301c69b8ea0c4fd8c8e975da1167142d`
-	Entrypoint: `["docker-entrypoint.sh"]`
-	Default Command: `["redis-server"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1795392000'
# Fri, 04 Dec 2026 20:39:02 GMT
RUN set -eux; 	groupadd -r -g 999 redis; 	useradd -r -g redis -u 999 redis # buildkit
# Fri, 04 Dec 2026 20:39:06 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		tzdata 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 04 Dec 2026 20:40:47 GMT
ENV REDIS_VERSION=8.2.12
# Fri, 04 Dec 2026 20:40:47 GMT
ARG REDIS_DOWNLOAD_URL=https://github.com/redis/redis/archive/refs/tags/8.2.12.tar.gz
# Fri, 04 Dec 2026 20:40:47 GMT
ARG REDIS_DOWNLOAD_SHA=daa071e4efdcac4ccdadcfcb7021f973ce162455177f4d4795f2ceb7e883b796
# Fri, 04 Dec 2026 20:40:47 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/archive/refs/tags/8.2.12.tar.gz REDIS_DOWNLOAD_SHA=daa071e4efdcac4ccdadcfcb7021f973ce162455177f4d4795f2ceb7e883b796
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		wget 		dpkg-dev 		gcc 		g++ 		libc6-dev 		libssl-dev 		make; 		arch="$(dpkg --print-architecture | awk -F- '{ print $NF }')"; 	case "$arch" in 		'amd64') export BUILD_WITH_MODULES=yes; export INSTALL_RUST_TOOLCHAIN=yes; export DISABLE_WERRORS=yes ;; 		'arm64') export BUILD_WITH_MODULES=yes; export INSTALL_RUST_TOOLCHAIN=yes; export DISABLE_WERRORS=yes ;; 		*) echo >&2 "Modules are NOT supported! unsupported architecture: '$arch'"; export BUILD_WITH_MODULES=no ;; 	esac; 	if [ "$BUILD_WITH_MODULES" = "yes" ]; then 		apt-get install -y --no-install-recommends 			git 			cmake 			python3 			python3-pip 			python3-venv 			python3-dev 			unzip 			rsync 			clang 			automake 			autoconf 			libtool 			g++; 	fi; 		rm -rf /var/lib/apt/lists/*; 		wget -O redis.tar.gz "$REDIS_DOWNLOAD_URL"; 	echo "$REDIS_DOWNLOAD_SHA *redis.tar.gz" | sha256sum -c -; 	mkdir -p /usr/src/redis; 	tar -xzf redis.tar.gz -C /usr/src/redis --strip-components=1; 	rm redis.tar.gz; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *1 *,.*[)],$' /usr/src/redis/src/config.c; 	sed -ri 's!^( *createBoolConfig[(]"protected-mode",.*, *)1( *,.*[)],)$!\10\2!' /usr/src/redis/src/config.c; 	grep -E '^ *createBoolConfig[(]"protected-mode",.*, *0 *,.*[)],$' /usr/src/redis/src/config.c; 		gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	extraJemallocConfigureFlags="--build=$gnuArch"; 	case "${arch##*-}" in 		amd64 | i386 | x32) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=12" ;; 		*) extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-page=16" ;; 	esac; 	extraJemallocConfigureFlags="$extraJemallocConfigureFlags --with-lg-hugepage=21"; 	grep -F 'cd jemalloc && ./configure ' /usr/src/redis/deps/Makefile; 	sed -ri 's!cd jemalloc && ./configure !&'"$extraJemallocConfigureFlags"' !' /usr/src/redis/deps/Makefile; 	grep -F "cd jemalloc && ./configure $extraJemallocConfigureFlags " /usr/src/redis/deps/Makefile; 		export BUILD_TLS=yes; 	make -C /usr/src/redis -j "$(nproc)" all; 	make -C /usr/src/redis install; 	make -C /usr/src/redis distclean; 	rm -r /usr/src/redis; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	find /usr/local -type f -executable -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -r dpkg-query --search 		| cut -d: -f1 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/cache/debconf/*; 		redis-cli --version; 	redis-server --version # buildkit
# Fri, 04 Dec 2026 20:40:47 GMT
# ARGS: REDIS_DOWNLOAD_URL=https://github.com/redis/redis/archive/refs/tags/8.2.12.tar.gz REDIS_DOWNLOAD_SHA=daa071e4efdcac4ccdadcfcb7021f973ce162455177f4d4795f2ceb7e883b796
RUN mkdir /data && chown redis:redis /data # buildkit
# Fri, 04 Dec 2026 20:40:47 GMT
VOLUME [/data]
# Fri, 04 Dec 2026 20:40:47 GMT
WORKDIR /data
# Fri, 04 Dec 2026 20:40:47 GMT
COPY docker-entrypoint.sh /usr/local/bin/ # buildkit
# Fri, 04 Dec 2026 20:40:47 GMT
ENTRYPOINT ["docker-entrypoint.sh"]
# Fri, 04 Dec 2026 20:40:47 GMT
EXPOSE map[6379/tcp:{}]
# Fri, 04 Dec 2026 20:40:47 GMT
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
	-	`sha256:d0d869e95ae1e2d86890c0b5346f28e6bfdfcbe1669a5695c7d9cb04b406a5e1`  
		Last Modified: Fri, 04 Dec 2026 20:41:04 GMT  
		Size: 16.9 MB (16851952 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4ffb2564614d41a53d7e0f6df78d1e4bc58de4bdc40a71d76d38841852942cbb`  
		Last Modified: Fri, 04 Dec 2026 20:41:03 GMT  
		Size: 97.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b0fc86b163f8a270f4dea3f9d12b5029a76253ff1a8bbbda5889a62c54ca6539`  
		Last Modified: Fri, 04 Dec 2026 20:41:04 GMT  
		Size: 2.2 KB (2183 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `redis:8-bookworm` - unknown; unknown

```console
$ docker pull redis@sha256:375d2592155d3755126e4f40a75334ffb4342bc25d1c78f4fa4774c9caf5213d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2405348 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ae28b4d66f911176137b75ebd531ad93d233d6bf9e008383e1a8f43a34b77605`

```dockerfile
```

-	Layers:
	-	`sha256:5128d16fea6f63d115b9981571d9e903c60df4cef11238f3a9a97144743c62f5`  
		Last Modified: Fri, 04 Dec 2026 20:41:03 GMT  
		Size: 2.4 MB (2377562 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:165d8991566ff0dac156990a6f59c42fd93fb731646acb7764f763058326b2fe`  
		Last Modified: Fri, 04 Dec 2026 20:41:03 GMT  
		Size: 27.8 KB (27786 bytes)  
		MIME: application/vnd.in-toto+json
