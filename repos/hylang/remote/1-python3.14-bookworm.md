## `hylang:1-python3.14-bookworm`

```console
$ docker pull hylang@sha256:228eddb5f828869a16e0dd9e6ce0aa258492a8a18a97ec5113c240944ef8a0f5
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

### `hylang:1-python3.14-bookworm` - linux; amd64

```console
$ docker pull hylang@sha256:7d403813477ee9e7dfb01cc83009ce76cde75e98f65bdebd9bd2364af4dcec73
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **50.7 MB (50737457 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9f0db23152eea9eab24f99bee6edfe86569631fb0d5fcaed4f93e405913f267a`
-	Default Command: `["hy"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:55:42 GMT
ENV PATH=/usr/local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:55:42 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:55:42 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		netbase 		tzdata 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:55:42 GMT
ENV PYTHON_VERSION=3.14.11
# Sat, 19 Dec 2026 02:55:42 GMT
ENV PYTHON_SHA256=700b6544c39dab58dcde2d9358e77a3408995aa1bf9fa6eb51105432fe4e6335
# Sat, 19 Dec 2026 03:07:18 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		dpkg-dev 		g++ 		gcc 		gnupg 		libbluetooth-dev 		libbz2-dev 		libc6-dev 		libdb-dev 		libffi-dev 		libgdbm-dev 		liblzma-dev 		libncursesw5-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libzstd-dev 		make 		tk-dev 		uuid-dev 		wget 		xz-utils 		zlib1g-dev 	; 		wget -O python.tar.xz "https://www.python.org/ftp/python/${PYTHON_VERSION%%[a-z]*}/Python-$PYTHON_VERSION.tar.xz"; 	echo "$PYTHON_SHA256 *python.tar.xz" | sha256sum -c -; 	mkdir -p /usr/src/python; 	tar --extract --directory /usr/src/python --strip-components=1 --file python.tar.xz; 	rm python.tar.xz; 		cd /usr/src/python; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-loadable-sqlite-extensions 		--enable-optimizations 		--enable-option-checking=fatal 		--enable-shared 		$(test "${gnuArch%%-*}" != 'riscv64' && echo '--with-lto') 		--with-ensurepip 	; 	nproc="$(nproc)"; 	EXTRA_CFLAGS="$(dpkg-buildflags --get CFLAGS)"; 	LDFLAGS="$(dpkg-buildflags --get LDFLAGS)"; 	LDFLAGS="${LDFLAGS:-} -Wl,--strip-all"; 	arch="$(dpkg --print-architecture)"; arch="${arch##*-}"; 	case "$arch" in 		amd64|arm64) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer -mno-omit-leaf-frame-pointer"; 			;; 		i386) 			;; 		*) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer"; 			;; 	esac; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-}" 	; 	rm python; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-} -Wl,-rpath='\$\$ORIGIN/../lib'" 		python 	; 	make install; 		cd /; 	rm -rf /usr/src/python; 		find /usr/local -depth 		\( 			\( -type d -a \( -name test -o -name tests -o -name idle_test \) \) 			-o \( -type f -a \( -name '*.pyc' -o -name '*.pyo' -o -name 'libpython*.a' \) \) 		\) -exec rm -rf '{}' + 	; 		ldconfig; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -rt dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		export PYTHONDONTWRITEBYTECODE=1; 	python3 --version; 	pip3 --version # buildkit
# Sat, 19 Dec 2026 03:07:19 GMT
RUN set -eux; 	for src in idle3 pip3 pydoc3 python3 python3-config; do 		dst="$(echo "$src" | tr -d 3)"; 		[ -s "/usr/local/bin/$src" ]; 		[ ! -e "/usr/local/bin/$dst" ]; 		ln -svT "$src" "/usr/local/bin/$dst"; 	done # buildkit
# Sat, 19 Dec 2026 03:07:19 GMT
CMD ["python3"]
# Sat, 19 Dec 2026 03:46:49 GMT
ENV HY_VERSION=1.3.1
# Sat, 19 Dec 2026 03:46:49 GMT
ENV HYRULE_VERSION=1.1.0
# Sat, 19 Dec 2026 03:46:49 GMT
RUN pip install --no-cache-dir "hy == $HY_VERSION" "hyrule == $HYRULE_VERSION" # buildkit
# Sat, 19 Dec 2026 03:46:49 GMT
CMD ["hy"]
```

-	Layers:
	-	`sha256:4f533ded413922a274cb1da49863b31e97ccade8007d1238b7644a7534bc3200`  
		Last Modified: Sat, 19 Dec 2026 01:16:14 GMT  
		Size: 28.3 MB (28253783 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:367808ee1598b6129518f0b37b44d4d36dd6627daab3930550a9a913b4bf38b4`  
		Last Modified: Sat, 19 Dec 2026 03:07:31 GMT  
		Size: 3.3 MB (3341571 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9c2578ea0ad0952f2263aa6a81041704cffafd5ab51f8c431ddde53eb1894ea2`  
		Last Modified: Sat, 19 Dec 2026 03:07:31 GMT  
		Size: 13.3 MB (13304869 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9ec12f3b957696b410dca01f3f712d3a9357e8a95cbb685534a3f8932bc9a91f`  
		Last Modified: Sat, 19 Dec 2026 03:07:31 GMT  
		Size: 249.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fe081fa000be6a2c9e0fdec416351e93ba3fd3ae8b47d9009820dddf34a09f11`  
		Last Modified: Sat, 19 Dec 2026 03:47:01 GMT  
		Size: 5.8 MB (5836985 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hylang:1-python3.14-bookworm` - unknown; unknown

```console
$ docker pull hylang@sha256:29746b4649bd363d60b2b6f5f0048be415f288169666d21cefb8789408149ecf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2569744 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fe26a65977c6190b6101f3c384cdcf264a6abb5f42518b4c72b6cb888496ca2d`

```dockerfile
```

-	Layers:
	-	`sha256:186d30dd85c773e6be00a2aa221b995cdfc33324a7acd6f19dbd806fcca3496a`  
		Last Modified: Sat, 19 Dec 2026 03:47:01 GMT  
		Size: 2.6 MB (2561701 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ba111004bf9919ee342ff5cb73a013892ed1eb88d16f726cbfb6b5697627d366`  
		Last Modified: Sat, 19 Dec 2026 03:47:01 GMT  
		Size: 8.0 KB (8043 bytes)  
		MIME: application/vnd.in-toto+json

### `hylang:1-python3.14-bookworm` - linux; arm variant v7

```console
$ docker pull hylang@sha256:4b8a78b03b1961f617adb6da7e8b14857d7069177806e54d3d850b7835a28795
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **45.0 MB (44980740 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7b176181fe40299c617527580a6e6ab651b2af0d9e215407d24e8e994b7fd6aa`
-	Default Command: `["hy"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 03:35:50 GMT
ENV PATH=/usr/local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:35:50 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 03:35:50 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		netbase 		tzdata 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:35:50 GMT
ENV PYTHON_VERSION=3.14.11
# Sat, 19 Dec 2026 03:35:50 GMT
ENV PYTHON_SHA256=700b6544c39dab58dcde2d9358e77a3408995aa1bf9fa6eb51105432fe4e6335
# Sat, 19 Dec 2026 03:59:44 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		dpkg-dev 		g++ 		gcc 		gnupg 		libbluetooth-dev 		libbz2-dev 		libc6-dev 		libdb-dev 		libffi-dev 		libgdbm-dev 		liblzma-dev 		libncursesw5-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libzstd-dev 		make 		tk-dev 		uuid-dev 		wget 		xz-utils 		zlib1g-dev 	; 		wget -O python.tar.xz "https://www.python.org/ftp/python/${PYTHON_VERSION%%[a-z]*}/Python-$PYTHON_VERSION.tar.xz"; 	echo "$PYTHON_SHA256 *python.tar.xz" | sha256sum -c -; 	mkdir -p /usr/src/python; 	tar --extract --directory /usr/src/python --strip-components=1 --file python.tar.xz; 	rm python.tar.xz; 		cd /usr/src/python; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-loadable-sqlite-extensions 		--enable-optimizations 		--enable-option-checking=fatal 		--enable-shared 		$(test "${gnuArch%%-*}" != 'riscv64' && echo '--with-lto') 		--with-ensurepip 	; 	nproc="$(nproc)"; 	EXTRA_CFLAGS="$(dpkg-buildflags --get CFLAGS)"; 	LDFLAGS="$(dpkg-buildflags --get LDFLAGS)"; 	LDFLAGS="${LDFLAGS:-} -Wl,--strip-all"; 	arch="$(dpkg --print-architecture)"; arch="${arch##*-}"; 	case "$arch" in 		amd64|arm64) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer -mno-omit-leaf-frame-pointer"; 			;; 		i386) 			;; 		*) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer"; 			;; 	esac; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-}" 	; 	rm python; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-} -Wl,-rpath='\$\$ORIGIN/../lib'" 		python 	; 	make install; 		cd /; 	rm -rf /usr/src/python; 		find /usr/local -depth 		\( 			\( -type d -a \( -name test -o -name tests -o -name idle_test \) \) 			-o \( -type f -a \( -name '*.pyc' -o -name '*.pyo' -o -name 'libpython*.a' \) \) 		\) -exec rm -rf '{}' + 	; 		ldconfig; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -rt dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		export PYTHONDONTWRITEBYTECODE=1; 	python3 --version; 	pip3 --version # buildkit
# Sat, 19 Dec 2026 03:59:44 GMT
RUN set -eux; 	for src in idle3 pip3 pydoc3 python3 python3-config; do 		dst="$(echo "$src" | tr -d 3)"; 		[ -s "/usr/local/bin/$src" ]; 		[ ! -e "/usr/local/bin/$dst" ]; 		ln -svT "$src" "/usr/local/bin/$dst"; 	done # buildkit
# Sat, 19 Dec 2026 03:59:44 GMT
CMD ["python3"]
# Sat, 19 Dec 2026 04:49:15 GMT
ENV HY_VERSION=1.3.1
# Sat, 19 Dec 2026 04:49:15 GMT
ENV HYRULE_VERSION=1.1.0
# Sat, 19 Dec 2026 04:49:15 GMT
RUN pip install --no-cache-dir "hy == $HY_VERSION" "hyrule == $HYRULE_VERSION" # buildkit
# Sat, 19 Dec 2026 04:49:15 GMT
CMD ["hy"]
```

-	Layers:
	-	`sha256:a126e0a0ce2b104ead657bb5f53a33d62e864479a04749d8b19c47b0d5aaceb9`  
		Last Modified: Sat, 19 Dec 2026 01:15:04 GMT  
		Size: 24.0 MB (23965348 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d240a1fcf237324d878014b98aab4854c4a6891de80f956da4d86ed67b17fcbb`  
		Last Modified: Sat, 19 Dec 2026 03:59:57 GMT  
		Size: 2.7 MB (2746694 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d0efb490dc22b4a03c28e9b0ff6949d689b2fad55d43a03f8250d52f95b43161`  
		Last Modified: Sat, 19 Dec 2026 03:59:57 GMT  
		Size: 12.4 MB (12431451 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cee3125822c73bd8b3e2d7ab92c35211c91d537441bca3e2a8dc583a8cd9d43a`  
		Last Modified: Sat, 19 Dec 2026 03:59:57 GMT  
		Size: 249.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8526c444838ecb1f7fb5aa44e2dd51d98ade0d20bf191bf360d5f0e6bb9f0b44`  
		Last Modified: Sat, 19 Dec 2026 04:49:27 GMT  
		Size: 5.8 MB (5836998 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hylang:1-python3.14-bookworm` - unknown; unknown

```console
$ docker pull hylang@sha256:d161da4786b44ba1ed8f3b99474536e02a765a89519398031069af7718df9108
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2572067 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2e03b0bdd129c6e4353972170c13ce3a082a895a9542ade839241a7c24ab9e01`

```dockerfile
```

-	Layers:
	-	`sha256:12999b45352993c053a06009a347e76a10416d1bce2efe3836ed5e8782c08b07`  
		Last Modified: Sat, 19 Dec 2026 04:49:27 GMT  
		Size: 2.6 MB (2563946 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:cbbfd23962e8aa52caaa584d6fc8abb43fc4f1f47f3b681fbf2c030268f681f0`  
		Last Modified: Sat, 19 Dec 2026 04:49:27 GMT  
		Size: 8.1 KB (8121 bytes)  
		MIME: application/vnd.in-toto+json

### `hylang:1-python3.14-bookworm` - linux; arm64 variant v8

```console
$ docker pull hylang@sha256:9d442f8fc7893ed21cdb9aac77b48b1ffe84ae15772088657fdff5203f4a4c88
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **50.4 MB (50350790 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9c8386edb27bd7c43592202e84839ca2f64e48a1f98d960c20d203710c3025eb`
-	Default Command: `["hy"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 03:00:56 GMT
ENV PATH=/usr/local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:00:56 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 03:00:56 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		netbase 		tzdata 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:00:56 GMT
ENV PYTHON_VERSION=3.14.11
# Sat, 19 Dec 2026 03:00:56 GMT
ENV PYTHON_SHA256=700b6544c39dab58dcde2d9358e77a3408995aa1bf9fa6eb51105432fe4e6335
# Sat, 19 Dec 2026 03:15:31 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		dpkg-dev 		g++ 		gcc 		gnupg 		libbluetooth-dev 		libbz2-dev 		libc6-dev 		libdb-dev 		libffi-dev 		libgdbm-dev 		liblzma-dev 		libncursesw5-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libzstd-dev 		make 		tk-dev 		uuid-dev 		wget 		xz-utils 		zlib1g-dev 	; 		wget -O python.tar.xz "https://www.python.org/ftp/python/${PYTHON_VERSION%%[a-z]*}/Python-$PYTHON_VERSION.tar.xz"; 	echo "$PYTHON_SHA256 *python.tar.xz" | sha256sum -c -; 	mkdir -p /usr/src/python; 	tar --extract --directory /usr/src/python --strip-components=1 --file python.tar.xz; 	rm python.tar.xz; 		cd /usr/src/python; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-loadable-sqlite-extensions 		--enable-optimizations 		--enable-option-checking=fatal 		--enable-shared 		$(test "${gnuArch%%-*}" != 'riscv64' && echo '--with-lto') 		--with-ensurepip 	; 	nproc="$(nproc)"; 	EXTRA_CFLAGS="$(dpkg-buildflags --get CFLAGS)"; 	LDFLAGS="$(dpkg-buildflags --get LDFLAGS)"; 	LDFLAGS="${LDFLAGS:-} -Wl,--strip-all"; 	arch="$(dpkg --print-architecture)"; arch="${arch##*-}"; 	case "$arch" in 		amd64|arm64) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer -mno-omit-leaf-frame-pointer"; 			;; 		i386) 			;; 		*) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer"; 			;; 	esac; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-}" 	; 	rm python; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-} -Wl,-rpath='\$\$ORIGIN/../lib'" 		python 	; 	make install; 		cd /; 	rm -rf /usr/src/python; 		find /usr/local -depth 		\( 			\( -type d -a \( -name test -o -name tests -o -name idle_test \) \) 			-o \( -type f -a \( -name '*.pyc' -o -name '*.pyo' -o -name 'libpython*.a' \) \) 		\) -exec rm -rf '{}' + 	; 		ldconfig; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -rt dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		export PYTHONDONTWRITEBYTECODE=1; 	python3 --version; 	pip3 --version # buildkit
# Sat, 19 Dec 2026 03:15:31 GMT
RUN set -eux; 	for src in idle3 pip3 pydoc3 python3 python3-config; do 		dst="$(echo "$src" | tr -d 3)"; 		[ -s "/usr/local/bin/$src" ]; 		[ ! -e "/usr/local/bin/$dst" ]; 		ln -svT "$src" "/usr/local/bin/$dst"; 	done # buildkit
# Sat, 19 Dec 2026 03:15:31 GMT
CMD ["python3"]
# Sat, 19 Dec 2026 04:22:38 GMT
ENV HY_VERSION=1.3.1
# Sat, 19 Dec 2026 04:22:38 GMT
ENV HYRULE_VERSION=1.1.0
# Sat, 19 Dec 2026 04:22:38 GMT
RUN pip install --no-cache-dir "hy == $HY_VERSION" "hyrule == $HYRULE_VERSION" # buildkit
# Sat, 19 Dec 2026 04:22:38 GMT
CMD ["hy"]
```

-	Layers:
	-	`sha256:e8aec582d9747d2837a39db4c7b4a443b1e28562159b1ad600f6237f25b83900`  
		Last Modified: Sat, 19 Dec 2026 01:15:56 GMT  
		Size: 28.2 MB (28154115 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:76d27fe51ee48f1cccf942e971ee6d89cc8853f952d30b6c6423778bedf271a9`  
		Last Modified: Sat, 19 Dec 2026 03:15:46 GMT  
		Size: 3.2 MB (3174150 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b42a7146f0c8740ad7e1c529aa66959d443174321f2ea9c083d14dabb88aa62a`  
		Last Modified: Sat, 19 Dec 2026 03:15:47 GMT  
		Size: 13.2 MB (13185187 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:20b40e520b67f1d0def4a751f45881616ad385b137a6a5094029349d4e9ec91c`  
		Last Modified: Sat, 19 Dec 2026 03:15:46 GMT  
		Size: 249.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2177b6aa679706e84b0ec1dc6c92a01577cea4854e9a2f9090eb5a07fa17bd96`  
		Last Modified: Sat, 19 Dec 2026 04:22:50 GMT  
		Size: 5.8 MB (5837089 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hylang:1-python3.14-bookworm` - unknown; unknown

```console
$ docker pull hylang@sha256:6c03a01a0147496f516b3ac1c9584b250d152dd2d2b3bdc46430177cbf8836f6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2570113 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:35fe791b9055c1837ce9d4766dcfd86dd4546bdae2c9d2580ae1e4e6e18a9c99`

```dockerfile
```

-	Layers:
	-	`sha256:a1753d54202d26972f2696ca405e198f39fe3f42f51a694f6890e82390222ff3`  
		Last Modified: Sat, 19 Dec 2026 04:22:50 GMT  
		Size: 2.6 MB (2561966 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c24cad4350bd3e37a2104b5b395f078e5d5a5e8ecdcf3053cfe5231522658fd7`  
		Last Modified: Sat, 19 Dec 2026 04:22:50 GMT  
		Size: 8.1 KB (8147 bytes)  
		MIME: application/vnd.in-toto+json

### `hylang:1-python3.14-bookworm` - linux; 386

```console
$ docker pull hylang@sha256:650b219b667a5582900c174f84d46099cedc06849d3f7aba62303a0058831689
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **52.0 MB (52009007 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:635175bf89876b91eadeeff14274871ded20d067ddc3060eedbbbbde96208326`
-	Default Command: `["hy"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:50:23 GMT
ENV PATH=/usr/local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:50:23 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:50:23 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		netbase 		tzdata 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:50:23 GMT
ENV PYTHON_VERSION=3.14.11
# Sat, 19 Dec 2026 02:50:23 GMT
ENV PYTHON_SHA256=700b6544c39dab58dcde2d9358e77a3408995aa1bf9fa6eb51105432fe4e6335
# Sat, 19 Dec 2026 03:02:43 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		dpkg-dev 		g++ 		gcc 		gnupg 		libbluetooth-dev 		libbz2-dev 		libc6-dev 		libdb-dev 		libffi-dev 		libgdbm-dev 		liblzma-dev 		libncursesw5-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libzstd-dev 		make 		tk-dev 		uuid-dev 		wget 		xz-utils 		zlib1g-dev 	; 		wget -O python.tar.xz "https://www.python.org/ftp/python/${PYTHON_VERSION%%[a-z]*}/Python-$PYTHON_VERSION.tar.xz"; 	echo "$PYTHON_SHA256 *python.tar.xz" | sha256sum -c -; 	mkdir -p /usr/src/python; 	tar --extract --directory /usr/src/python --strip-components=1 --file python.tar.xz; 	rm python.tar.xz; 		cd /usr/src/python; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-loadable-sqlite-extensions 		--enable-optimizations 		--enable-option-checking=fatal 		--enable-shared 		$(test "${gnuArch%%-*}" != 'riscv64' && echo '--with-lto') 		--with-ensurepip 	; 	nproc="$(nproc)"; 	EXTRA_CFLAGS="$(dpkg-buildflags --get CFLAGS)"; 	LDFLAGS="$(dpkg-buildflags --get LDFLAGS)"; 	LDFLAGS="${LDFLAGS:-} -Wl,--strip-all"; 	arch="$(dpkg --print-architecture)"; arch="${arch##*-}"; 	case "$arch" in 		amd64|arm64) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer -mno-omit-leaf-frame-pointer"; 			;; 		i386) 			;; 		*) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer"; 			;; 	esac; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-}" 	; 	rm python; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-} -Wl,-rpath='\$\$ORIGIN/../lib'" 		python 	; 	make install; 		cd /; 	rm -rf /usr/src/python; 		find /usr/local -depth 		\( 			\( -type d -a \( -name test -o -name tests -o -name idle_test \) \) 			-o \( -type f -a \( -name '*.pyc' -o -name '*.pyo' -o -name 'libpython*.a' \) \) 		\) -exec rm -rf '{}' + 	; 		ldconfig; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -rt dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		export PYTHONDONTWRITEBYTECODE=1; 	python3 --version; 	pip3 --version # buildkit
# Sat, 19 Dec 2026 03:02:43 GMT
RUN set -eux; 	for src in idle3 pip3 pydoc3 python3 python3-config; do 		dst="$(echo "$src" | tr -d 3)"; 		[ -s "/usr/local/bin/$src" ]; 		[ ! -e "/usr/local/bin/$dst" ]; 		ln -svT "$src" "/usr/local/bin/$dst"; 	done # buildkit
# Sat, 19 Dec 2026 03:02:43 GMT
CMD ["python3"]
# Sat, 19 Dec 2026 03:42:34 GMT
ENV HY_VERSION=1.3.1
# Sat, 19 Dec 2026 03:42:34 GMT
ENV HYRULE_VERSION=1.1.0
# Sat, 19 Dec 2026 03:42:34 GMT
RUN pip install --no-cache-dir "hy == $HY_VERSION" "hyrule == $HYRULE_VERSION" # buildkit
# Sat, 19 Dec 2026 03:42:34 GMT
CMD ["hy"]
```

-	Layers:
	-	`sha256:ce502e81c411fea7dc8dc984a1aa077481403e8bf74efaf5e9f0ce2b6882a5f3`  
		Last Modified: Sat, 19 Dec 2026 01:16:22 GMT  
		Size: 29.2 MB (29242517 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2c44db76f4b8cd33c4b3e1aee28cfbf19deab3a8de4a2b6df756971009624682`  
		Last Modified: Sat, 19 Dec 2026 03:02:55 GMT  
		Size: 3.3 MB (3345774 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ef76a5e0df14fb59288b2fca76b16b910acfa276560df513193c39496f89857a`  
		Last Modified: Sat, 19 Dec 2026 03:02:55 GMT  
		Size: 13.6 MB (13583427 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9a59d545adc02ccec7447ad663f6a4368f29140e41280be516ddd74714b45e68`  
		Last Modified: Sat, 19 Dec 2026 03:02:54 GMT  
		Size: 249.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8c22fc3f1b854e9a02eeedd747eeb3e308c0fd308d93354d1bf5a16170599e9b`  
		Last Modified: Sat, 19 Dec 2026 03:42:45 GMT  
		Size: 5.8 MB (5837040 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hylang:1-python3.14-bookworm` - unknown; unknown

```console
$ docker pull hylang@sha256:4dec196e170999fee74fc67f67b149dd0dfcb2d70e9d12e8de86fe2baecdb610
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2566785 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:87e374a224b1b6d3fb3658db3e7b9f0a74101debec593d9285c4058f918fd6d5`

```dockerfile
```

-	Layers:
	-	`sha256:2f01eca245f6e709cc2f968d769aa2866067bba3f5c45166e113f5ba26df11a0`  
		Last Modified: Sat, 19 Dec 2026 03:42:45 GMT  
		Size: 2.6 MB (2558775 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:079d0afba1ef70322fb7735d5a0b770d96c417d3c7b5f4fa23ab9f0b7573fe28`  
		Last Modified: Sat, 19 Dec 2026 03:42:44 GMT  
		Size: 8.0 KB (8010 bytes)  
		MIME: application/vnd.in-toto+json

### `hylang:1-python3.14-bookworm` - linux; ppc64le

```console
$ docker pull hylang@sha256:2ee54c0a3ef1a40461e5c28befb9a37ca386e5efc6c6895573f56b9f83536969
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **55.3 MB (55341786 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c219f364f7c1ab7f462168c449d44983a02aafc867edb8b9604fbffbf74cc91e`
-	Default Command: `["hy"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 06:55:06 GMT
ENV PATH=/usr/local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 06:55:06 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 06:55:06 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		netbase 		tzdata 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 06:55:06 GMT
ENV PYTHON_VERSION=3.14.11
# Sat, 19 Dec 2026 06:55:06 GMT
ENV PYTHON_SHA256=700b6544c39dab58dcde2d9358e77a3408995aa1bf9fa6eb51105432fe4e6335
# Sat, 19 Dec 2026 08:14:19 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		dpkg-dev 		g++ 		gcc 		gnupg 		libbluetooth-dev 		libbz2-dev 		libc6-dev 		libdb-dev 		libffi-dev 		libgdbm-dev 		liblzma-dev 		libncursesw5-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libzstd-dev 		make 		tk-dev 		uuid-dev 		wget 		xz-utils 		zlib1g-dev 	; 		wget -O python.tar.xz "https://www.python.org/ftp/python/${PYTHON_VERSION%%[a-z]*}/Python-$PYTHON_VERSION.tar.xz"; 	echo "$PYTHON_SHA256 *python.tar.xz" | sha256sum -c -; 	mkdir -p /usr/src/python; 	tar --extract --directory /usr/src/python --strip-components=1 --file python.tar.xz; 	rm python.tar.xz; 		cd /usr/src/python; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-loadable-sqlite-extensions 		--enable-optimizations 		--enable-option-checking=fatal 		--enable-shared 		$(test "${gnuArch%%-*}" != 'riscv64' && echo '--with-lto') 		--with-ensurepip 	; 	nproc="$(nproc)"; 	EXTRA_CFLAGS="$(dpkg-buildflags --get CFLAGS)"; 	LDFLAGS="$(dpkg-buildflags --get LDFLAGS)"; 	LDFLAGS="${LDFLAGS:-} -Wl,--strip-all"; 	arch="$(dpkg --print-architecture)"; arch="${arch##*-}"; 	case "$arch" in 		amd64|arm64) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer -mno-omit-leaf-frame-pointer"; 			;; 		i386) 			;; 		*) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer"; 			;; 	esac; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-}" 	; 	rm python; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-} -Wl,-rpath='\$\$ORIGIN/../lib'" 		python 	; 	make install; 		cd /; 	rm -rf /usr/src/python; 		find /usr/local -depth 		\( 			\( -type d -a \( -name test -o -name tests -o -name idle_test \) \) 			-o \( -type f -a \( -name '*.pyc' -o -name '*.pyo' -o -name 'libpython*.a' \) \) 		\) -exec rm -rf '{}' + 	; 		ldconfig; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -rt dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 		export PYTHONDONTWRITEBYTECODE=1; 	python3 --version; 	pip3 --version # buildkit
# Sat, 19 Dec 2026 08:14:20 GMT
RUN set -eux; 	for src in idle3 pip3 pydoc3 python3 python3-config; do 		dst="$(echo "$src" | tr -d 3)"; 		[ -s "/usr/local/bin/$src" ]; 		[ ! -e "/usr/local/bin/$dst" ]; 		ln -svT "$src" "/usr/local/bin/$dst"; 	done # buildkit
# Sat, 19 Dec 2026 08:14:20 GMT
CMD ["python3"]
# Sat, 19 Dec 2026 14:28:06 GMT
ENV HY_VERSION=1.3.1
# Sat, 19 Dec 2026 14:28:06 GMT
ENV HYRULE_VERSION=1.1.0
# Sat, 19 Dec 2026 14:28:06 GMT
RUN pip install --no-cache-dir "hy == $HY_VERSION" "hyrule == $HYRULE_VERSION" # buildkit
# Sat, 19 Dec 2026 14:28:06 GMT
CMD ["hy"]
```

-	Layers:
	-	`sha256:fbd221c38139283867b43213e565333d03e80e13ea06e98d50f7efdac0381ae6`  
		Last Modified: Sat, 19 Dec 2026 01:15:22 GMT  
		Size: 32.1 MB (32087386 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:877654e635c189cf5d8cac158b67c28939d9b058c14cad1c783ba2f28d406ed7`  
		Last Modified: Sat, 19 Dec 2026 07:41:58 GMT  
		Size: 3.5 MB (3544678 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e8a14f5ea2bb3026bba345e06b3dd5d4122c83b11c851f637686a4f9b33352cd`  
		Last Modified: Sat, 19 Dec 2026 08:14:46 GMT  
		Size: 13.9 MB (13872248 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d88ef1509a2b38417da73ab1f3ad52dc41b3585f80da87d50303dc6e0c7b62b5`  
		Last Modified: Sat, 19 Dec 2026 08:14:46 GMT  
		Size: 249.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b17cf5525b6085e65cce6feefd8e73bf3fde23b92fa1cd655560f488e27ac7fa`  
		Last Modified: Sat, 19 Dec 2026 14:28:30 GMT  
		Size: 5.8 MB (5837225 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hylang:1-python3.14-bookworm` - unknown; unknown

```console
$ docker pull hylang@sha256:0c6f86cdb2cc246555178fbeaf0800a5d873a686ff9b083809957d62becaf395
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2574412 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:99aad5a33cdccc5ca3092e4a0ddfefbfbbf9f5f1b464e308dedd9b0600a159ac`

```dockerfile
```

-	Layers:
	-	`sha256:1dccfeb68ecaff0cd2cd68820a5dac77c0380b18dcdea3e75906106b786f0db7`  
		Last Modified: Sat, 19 Dec 2026 14:28:30 GMT  
		Size: 2.6 MB (2566325 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ad0d72ed423743e7684799ffcee8e27bec0c672e5ce49ea43aa2f7f32fe0d293`  
		Last Modified: Sat, 19 Dec 2026 14:28:30 GMT  
		Size: 8.1 KB (8087 bytes)  
		MIME: application/vnd.in-toto+json
