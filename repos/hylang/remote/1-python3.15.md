## `hylang:1-python3.15`

```console
$ docker pull hylang@sha256:cef7a3dbb019c0f210786b508652a1b3331fd93666bdcc479da73883dcce4843
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 18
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
	-	windows version 10.0.26100.34029; amd64
	-	windows version 10.0.20348.6016; amd64

### `hylang:1-python3.15` - linux; amd64

```console
$ docker pull hylang@sha256:52a0cdc93ad0db5bfb36dc5029236f15569634f53982b82b13c5f00f54223445
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **59.6 MB (59645992 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:eabfb626bb5621fde7cf970a29e14ae155c20eaec4f65ad0caf8f1df3c41f241`
-	Default Command: `["hy"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Tue, 08 Dec 2026 22:08:34 GMT
ENV PATH=/usr/local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 22:08:34 GMT
ENV LANG=C.UTF-8
# Tue, 08 Dec 2026 22:08:34 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		netbase 		tzdata 	; 	apt-get dist-clean # buildkit
# Tue, 08 Dec 2026 22:08:34 GMT
ENV PYTHON_VERSION=3.15.3
# Tue, 08 Dec 2026 22:08:34 GMT
ENV PYTHON_SHA256=56662f9aa410e0477977b21dcda5f81884e5e0083c915e7259d2f4ccde4fb1a8
# Tue, 08 Dec 2026 22:15:23 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		dpkg-dev 		g++ 		gcc 		gnupg 		libbluetooth-dev 		libbz2-dev 		libc6-dev 		libdb-dev 		libffi-dev 		libgdbm-dev 		liblzma-dev 		libmpdec-dev 		libncursesw5-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libzstd-dev 		make 		tk-dev 		uuid-dev 		wget 		xz-utils 		zlib1g-dev 	; 		wget -O python.tar.xz "https://www.python.org/ftp/python/${PYTHON_VERSION%%[a-z]*}/Python-$PYTHON_VERSION.tar.xz"; 	echo "$PYTHON_SHA256 *python.tar.xz" | sha256sum -c -; 	mkdir -p /usr/src/python; 	tar --extract --directory /usr/src/python --strip-components=1 --file python.tar.xz; 	rm python.tar.xz; 		cd /usr/src/python; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-loadable-sqlite-extensions 		--enable-optimizations 		--enable-option-checking=fatal 		--enable-shared 		$(test "${gnuArch%%-*}" != 'riscv64' && echo '--with-lto') 		--with-ensurepip 	; 	nproc="$(nproc)"; 	EXTRA_CFLAGS="$(dpkg-buildflags --get CFLAGS)"; 	LDFLAGS="$(dpkg-buildflags --get LDFLAGS)"; 	LDFLAGS="${LDFLAGS:-} -Wl,--strip-all"; 	arch="$(dpkg --print-architecture)"; arch="${arch##*-}"; 	case "$arch" in 		amd64|arm64) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer -mno-omit-leaf-frame-pointer"; 			;; 		i386) 			;; 		*) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer"; 			;; 	esac; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-}" 	; 	rm python; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-} -Wl,-rpath='\$\$ORIGIN/../lib'" 		python 	; 	make install; 		cd /; 	rm -rf /usr/src/python; 		find /usr/local -depth 		\( 			\( -type d -a \( -name test -o -name tests -o -name idle_test \) \) 			-o \( -type f -a \( -name '*.pyc' -o -name '*.pyo' -o -name 'libpython*.a' \) \) 		\) -exec rm -rf '{}' + 	; 		ldconfig; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -rt dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		export PYTHONDONTWRITEBYTECODE=1; 	python3 --version; 	pip3 --version # buildkit
# Tue, 08 Dec 2026 22:15:23 GMT
RUN set -eux; 	for src in idle3 pip3 pydoc3 python3 python3-config; do 		dst="$(echo "$src" | tr -d 3)"; 		[ -s "/usr/local/bin/$src" ]; 		[ ! -e "/usr/local/bin/$dst" ]; 		ln -svT "$src" "/usr/local/bin/$dst"; 	done # buildkit
# Tue, 08 Dec 2026 22:15:23 GMT
CMD ["python3"]
# Tue, 08 Dec 2026 22:26:36 GMT
ENV HY_VERSION=1.3.1
# Tue, 08 Dec 2026 22:26:36 GMT
ENV HYRULE_VERSION=1.1.0
# Tue, 08 Dec 2026 22:26:36 GMT
RUN pip install --no-cache-dir "hy == $HY_VERSION" "hyrule == $HYRULE_VERSION" # buildkit
# Tue, 08 Dec 2026 22:26:36 GMT
CMD ["hy"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:63a24e37032aedd9924bf90bbefbd589dace5fa3f01e6e244c185b0ffdc32842`  
		Last Modified: Tue, 08 Dec 2026 22:15:30 GMT  
		Size: 4.3 MB (4266357 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:15bd0a17d3ab52a2810dd4398d72a42de3f23b8cd7199d13ab5edb7e0ccecc93`  
		Last Modified: Tue, 08 Dec 2026 22:15:31 GMT  
		Size: 19.6 MB (19638828 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0d036bf243e766ba763c84276a2021bcc56fcf12d02aba19e6b26fe6213923a5`  
		Last Modified: Tue, 08 Dec 2026 22:15:30 GMT  
		Size: 249.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b901a89e321a349fa1b28f98d32b9255534177af31e91ed121af356313dada0a`  
		Last Modified: Tue, 08 Dec 2026 22:26:43 GMT  
		Size: 5.9 MB (5898376 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hylang:1-python3.15` - unknown; unknown

```console
$ docker pull hylang@sha256:a43a7da709399120da3f3dbf7f7254c8004b7086ba227e5bdf1e88a4d955faa5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.2 MB (2192957 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d310e27f9883f335d4b057fafb5d428bbd2d1dc9d2a7e28db862761a324c0072`

```dockerfile
```

-	Layers:
	-	`sha256:863aa9495ac6e12b3e12db4830ae04ba5eafab267689971e460b7af866490f36`  
		Last Modified: Tue, 08 Dec 2026 22:26:43 GMT  
		Size: 2.2 MB (2181299 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:485e9358c9e2597705d23f702301ff05cd5f0a4aeb0bfed24f18a46ddbcd8e7b`  
		Last Modified: Tue, 08 Dec 2026 22:26:43 GMT  
		Size: 11.7 KB (11658 bytes)  
		MIME: application/vnd.in-toto+json

### `hylang:1-python3.15` - linux; arm variant v5

```console
$ docker pull hylang@sha256:9f8c8cff66e06906d7ebaf4ce0fd2775e006288092bf5eb040b34fd1622e0f85
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **56.6 MB (56646830 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fdae1a1c815f2db24e86e86cc909155cb785739648fb621007b2adb2cdce2a63`
-	Default Command: `["hy"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armel' out/ 'trixie' '@1795392000'
# Tue, 08 Dec 2026 22:10:14 GMT
ENV PATH=/usr/local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 22:10:14 GMT
ENV LANG=C.UTF-8
# Tue, 08 Dec 2026 22:10:14 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		netbase 		tzdata 	; 	apt-get dist-clean # buildkit
# Tue, 08 Dec 2026 22:10:14 GMT
ENV PYTHON_VERSION=3.15.3
# Tue, 08 Dec 2026 22:10:14 GMT
ENV PYTHON_SHA256=56662f9aa410e0477977b21dcda5f81884e5e0083c915e7259d2f4ccde4fb1a8
# Tue, 08 Dec 2026 22:20:57 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		dpkg-dev 		g++ 		gcc 		gnupg 		libbluetooth-dev 		libbz2-dev 		libc6-dev 		libdb-dev 		libffi-dev 		libgdbm-dev 		liblzma-dev 		libmpdec-dev 		libncursesw5-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libzstd-dev 		make 		tk-dev 		uuid-dev 		wget 		xz-utils 		zlib1g-dev 	; 		wget -O python.tar.xz "https://www.python.org/ftp/python/${PYTHON_VERSION%%[a-z]*}/Python-$PYTHON_VERSION.tar.xz"; 	echo "$PYTHON_SHA256 *python.tar.xz" | sha256sum -c -; 	mkdir -p /usr/src/python; 	tar --extract --directory /usr/src/python --strip-components=1 --file python.tar.xz; 	rm python.tar.xz; 		cd /usr/src/python; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-loadable-sqlite-extensions 		--enable-optimizations 		--enable-option-checking=fatal 		--enable-shared 		$(test "${gnuArch%%-*}" != 'riscv64' && echo '--with-lto') 		--with-ensurepip 	; 	nproc="$(nproc)"; 	EXTRA_CFLAGS="$(dpkg-buildflags --get CFLAGS)"; 	LDFLAGS="$(dpkg-buildflags --get LDFLAGS)"; 	LDFLAGS="${LDFLAGS:-} -Wl,--strip-all"; 	arch="$(dpkg --print-architecture)"; arch="${arch##*-}"; 	case "$arch" in 		amd64|arm64) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer -mno-omit-leaf-frame-pointer"; 			;; 		i386) 			;; 		*) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer"; 			;; 	esac; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-}" 	; 	rm python; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-} -Wl,-rpath='\$\$ORIGIN/../lib'" 		python 	; 	make install; 		cd /; 	rm -rf /usr/src/python; 		find /usr/local -depth 		\( 			\( -type d -a \( -name test -o -name tests -o -name idle_test \) \) 			-o \( -type f -a \( -name '*.pyc' -o -name '*.pyo' -o -name 'libpython*.a' \) \) 		\) -exec rm -rf '{}' + 	; 		ldconfig; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -rt dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		export PYTHONDONTWRITEBYTECODE=1; 	python3 --version; 	pip3 --version # buildkit
# Tue, 08 Dec 2026 22:20:57 GMT
RUN set -eux; 	for src in idle3 pip3 pydoc3 python3 python3-config; do 		dst="$(echo "$src" | tr -d 3)"; 		[ -s "/usr/local/bin/$src" ]; 		[ ! -e "/usr/local/bin/$dst" ]; 		ln -svT "$src" "/usr/local/bin/$dst"; 	done # buildkit
# Tue, 08 Dec 2026 22:20:57 GMT
CMD ["python3"]
# Tue, 08 Dec 2026 23:09:27 GMT
ENV HY_VERSION=1.3.1
# Tue, 08 Dec 2026 23:09:27 GMT
ENV HYRULE_VERSION=1.1.0
# Tue, 08 Dec 2026 23:09:27 GMT
RUN pip install --no-cache-dir "hy == $HY_VERSION" "hyrule == $HYRULE_VERSION" # buildkit
# Tue, 08 Dec 2026 23:09:27 GMT
CMD ["hy"]
```

-	Layers:
	-	`sha256:f6fba286691ca1912507e9abe69b4f333f067bb9769520ed16554fd664c33962`  
		Last Modified: Tue, 24 Nov 2026 03:40:21 GMT  
		Size: 28.0 MB (28008785 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c0901d3a2e25ee4f0808d55ac48f0313c50b01387421e97eaa4413d0a7ac34a0`  
		Last Modified: Tue, 08 Dec 2026 22:21:06 GMT  
		Size: 3.7 MB (3667552 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a9d07d093361e6763c29cb5a85f392f5503c4f5e0f7af7d3008588129b36dbe2`  
		Last Modified: Tue, 08 Dec 2026 22:21:06 GMT  
		Size: 19.1 MB (19071632 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:332253e5b8fea39748b5e5d46d96d0d38985a3899dcfa91fc6c71be733175bda`  
		Last Modified: Tue, 08 Dec 2026 22:21:05 GMT  
		Size: 249.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e95e84b45af9b375b499d8fb5f0f9e6474bc5c735512d3bd6baf0a74e727758c`  
		Last Modified: Tue, 08 Dec 2026 23:09:35 GMT  
		Size: 5.9 MB (5898612 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hylang:1-python3.15` - unknown; unknown

```console
$ docker pull hylang@sha256:7aa16bec53f33a6af16d68150b0f8e20a3f6891e3de2cfdd911d11183400318d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.2 MB (2196199 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c4e8e33a6ec859f59d247fb01fe2dd76e21aaf30a799f238d866e7f03e4f55ee`

```dockerfile
```

-	Layers:
	-	`sha256:9d52612004221280d6350a3c8eacfb2be1ea8afe6c44ec1fb0bc7d74f312a060`  
		Last Modified: Tue, 08 Dec 2026 23:09:35 GMT  
		Size: 2.2 MB (2184365 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:02d2c3cb7de9c0dbf1d90c98257b0ce33d5b7bfc6e6116a7f247917329a76353`  
		Last Modified: Tue, 08 Dec 2026 23:09:35 GMT  
		Size: 11.8 KB (11834 bytes)  
		MIME: application/vnd.in-toto+json

### `hylang:1-python3.15` - linux; arm variant v7

```console
$ docker pull hylang@sha256:0e612702be40ac3bc56be3baf910a9545b1626ff3892d4146e38f59d31ee32d3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **54.2 MB (54160576 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6e902b0cf7f483df7a79fe758d00589a2015b39d495b4b6a565eec8b123f9168`
-	Default Command: `["hy"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1795392000'
# Tue, 08 Dec 2026 22:17:44 GMT
ENV PATH=/usr/local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 22:17:44 GMT
ENV LANG=C.UTF-8
# Tue, 08 Dec 2026 22:17:44 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		netbase 		tzdata 	; 	apt-get dist-clean # buildkit
# Tue, 08 Dec 2026 22:17:44 GMT
ENV PYTHON_VERSION=3.15.3
# Tue, 08 Dec 2026 22:17:44 GMT
ENV PYTHON_SHA256=56662f9aa410e0477977b21dcda5f81884e5e0083c915e7259d2f4ccde4fb1a8
# Tue, 08 Dec 2026 22:29:49 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		dpkg-dev 		g++ 		gcc 		gnupg 		libbluetooth-dev 		libbz2-dev 		libc6-dev 		libdb-dev 		libffi-dev 		libgdbm-dev 		liblzma-dev 		libmpdec-dev 		libncursesw5-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libzstd-dev 		make 		tk-dev 		uuid-dev 		wget 		xz-utils 		zlib1g-dev 	; 		wget -O python.tar.xz "https://www.python.org/ftp/python/${PYTHON_VERSION%%[a-z]*}/Python-$PYTHON_VERSION.tar.xz"; 	echo "$PYTHON_SHA256 *python.tar.xz" | sha256sum -c -; 	mkdir -p /usr/src/python; 	tar --extract --directory /usr/src/python --strip-components=1 --file python.tar.xz; 	rm python.tar.xz; 		cd /usr/src/python; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-loadable-sqlite-extensions 		--enable-optimizations 		--enable-option-checking=fatal 		--enable-shared 		$(test "${gnuArch%%-*}" != 'riscv64' && echo '--with-lto') 		--with-ensurepip 	; 	nproc="$(nproc)"; 	EXTRA_CFLAGS="$(dpkg-buildflags --get CFLAGS)"; 	LDFLAGS="$(dpkg-buildflags --get LDFLAGS)"; 	LDFLAGS="${LDFLAGS:-} -Wl,--strip-all"; 	arch="$(dpkg --print-architecture)"; arch="${arch##*-}"; 	case "$arch" in 		amd64|arm64) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer -mno-omit-leaf-frame-pointer"; 			;; 		i386) 			;; 		*) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer"; 			;; 	esac; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-}" 	; 	rm python; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-} -Wl,-rpath='\$\$ORIGIN/../lib'" 		python 	; 	make install; 		cd /; 	rm -rf /usr/src/python; 		find /usr/local -depth 		\( 			\( -type d -a \( -name test -o -name tests -o -name idle_test \) \) 			-o \( -type f -a \( -name '*.pyc' -o -name '*.pyo' -o -name 'libpython*.a' \) \) 		\) -exec rm -rf '{}' + 	; 		ldconfig; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -rt dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		export PYTHONDONTWRITEBYTECODE=1; 	python3 --version; 	pip3 --version # buildkit
# Tue, 08 Dec 2026 22:29:49 GMT
RUN set -eux; 	for src in idle3 pip3 pydoc3 python3 python3-config; do 		dst="$(echo "$src" | tr -d 3)"; 		[ -s "/usr/local/bin/$src" ]; 		[ ! -e "/usr/local/bin/$dst" ]; 		ln -svT "$src" "/usr/local/bin/$dst"; 	done # buildkit
# Tue, 08 Dec 2026 22:29:49 GMT
CMD ["python3"]
# Tue, 08 Dec 2026 23:10:40 GMT
ENV HY_VERSION=1.3.1
# Tue, 08 Dec 2026 23:10:40 GMT
ENV HYRULE_VERSION=1.1.0
# Tue, 08 Dec 2026 23:10:40 GMT
RUN pip install --no-cache-dir "hy == $HY_VERSION" "hyrule == $HYRULE_VERSION" # buildkit
# Tue, 08 Dec 2026 23:10:40 GMT
CMD ["hy"]
```

-	Layers:
	-	`sha256:c720f3b38fb800619bf9fa0d867869c69ddd3a3f80e5316158c99a0cbe84f60f`  
		Last Modified: Tue, 24 Nov 2026 03:40:47 GMT  
		Size: 26.3 MB (26262460 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b282d3f91a8f312885b31d925b24b0f250ae3ba114dbe55bd8456eec2c8fe603`  
		Last Modified: Tue, 08 Dec 2026 22:29:57 GMT  
		Size: 3.5 MB (3467506 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7aff75ac44644cbac2f8e9773d60fa15ad5a3f2a58ff9e017e5f62fda34ed7c6`  
		Last Modified: Tue, 08 Dec 2026 22:29:58 GMT  
		Size: 18.5 MB (18531797 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:91e71b7f6270c85276c3efd3fee24b9113b3d2191a707fc6ade8c42967f5a147`  
		Last Modified: Tue, 08 Dec 2026 22:29:57 GMT  
		Size: 248.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bc37bd5e265b1214d676f47e14b2ec9704c047e5276c1d7db478b01acb0cda67`  
		Last Modified: Tue, 08 Dec 2026 23:10:48 GMT  
		Size: 5.9 MB (5898565 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hylang:1-python3.15` - unknown; unknown

```console
$ docker pull hylang@sha256:521dc6f350e509e0993cc20f907a38637222d5b97fa896ea721ef05f8ccdb3cf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.2 MB (2194653 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2bd165b01637b629d71818180773456e469f3e2c7b491cc5918646aa67c49dca`

```dockerfile
```

-	Layers:
	-	`sha256:5aeb70097e13cfcaeb80b97f7884d06eaa94817257269b3d058324f0d5be64bf`  
		Last Modified: Tue, 08 Dec 2026 23:10:48 GMT  
		Size: 2.2 MB (2182820 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:444b88feeb96d0b5d7be723a6b8550a10cebc86e93466cc398befa550253206b`  
		Last Modified: Tue, 08 Dec 2026 23:10:47 GMT  
		Size: 11.8 KB (11833 bytes)  
		MIME: application/vnd.in-toto+json

### `hylang:1-python3.15` - linux; arm64 variant v8

```console
$ docker pull hylang@sha256:0308cc785d2f7356ab4d33595e2a9f76ccc9b4020a7325a13b5c7caa03c84205
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **60.3 MB (60260498 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f4f0e9a078251cdfcd42b3603a51834a64f723b884996e064b54f17dbfe2148f`
-	Default Command: `["hy"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Tue, 08 Dec 2026 22:10:12 GMT
ENV PATH=/usr/local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 22:10:12 GMT
ENV LANG=C.UTF-8
# Tue, 08 Dec 2026 22:10:12 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		netbase 		tzdata 	; 	apt-get dist-clean # buildkit
# Tue, 08 Dec 2026 22:10:12 GMT
ENV PYTHON_VERSION=3.15.3
# Tue, 08 Dec 2026 22:10:12 GMT
ENV PYTHON_SHA256=56662f9aa410e0477977b21dcda5f81884e5e0083c915e7259d2f4ccde4fb1a8
# Tue, 08 Dec 2026 22:18:11 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		dpkg-dev 		g++ 		gcc 		gnupg 		libbluetooth-dev 		libbz2-dev 		libc6-dev 		libdb-dev 		libffi-dev 		libgdbm-dev 		liblzma-dev 		libmpdec-dev 		libncursesw5-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libzstd-dev 		make 		tk-dev 		uuid-dev 		wget 		xz-utils 		zlib1g-dev 	; 		wget -O python.tar.xz "https://www.python.org/ftp/python/${PYTHON_VERSION%%[a-z]*}/Python-$PYTHON_VERSION.tar.xz"; 	echo "$PYTHON_SHA256 *python.tar.xz" | sha256sum -c -; 	mkdir -p /usr/src/python; 	tar --extract --directory /usr/src/python --strip-components=1 --file python.tar.xz; 	rm python.tar.xz; 		cd /usr/src/python; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-loadable-sqlite-extensions 		--enable-optimizations 		--enable-option-checking=fatal 		--enable-shared 		$(test "${gnuArch%%-*}" != 'riscv64' && echo '--with-lto') 		--with-ensurepip 	; 	nproc="$(nproc)"; 	EXTRA_CFLAGS="$(dpkg-buildflags --get CFLAGS)"; 	LDFLAGS="$(dpkg-buildflags --get LDFLAGS)"; 	LDFLAGS="${LDFLAGS:-} -Wl,--strip-all"; 	arch="$(dpkg --print-architecture)"; arch="${arch##*-}"; 	case "$arch" in 		amd64|arm64) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer -mno-omit-leaf-frame-pointer"; 			;; 		i386) 			;; 		*) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer"; 			;; 	esac; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-}" 	; 	rm python; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-} -Wl,-rpath='\$\$ORIGIN/../lib'" 		python 	; 	make install; 		cd /; 	rm -rf /usr/src/python; 		find /usr/local -depth 		\( 			\( -type d -a \( -name test -o -name tests -o -name idle_test \) \) 			-o \( -type f -a \( -name '*.pyc' -o -name '*.pyo' -o -name 'libpython*.a' \) \) 		\) -exec rm -rf '{}' + 	; 		ldconfig; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -rt dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		export PYTHONDONTWRITEBYTECODE=1; 	python3 --version; 	pip3 --version # buildkit
# Tue, 08 Dec 2026 22:18:11 GMT
RUN set -eux; 	for src in idle3 pip3 pydoc3 python3 python3-config; do 		dst="$(echo "$src" | tr -d 3)"; 		[ -s "/usr/local/bin/$src" ]; 		[ ! -e "/usr/local/bin/$dst" ]; 		ln -svT "$src" "/usr/local/bin/$dst"; 	done # buildkit
# Tue, 08 Dec 2026 22:18:11 GMT
CMD ["python3"]
# Tue, 08 Dec 2026 23:11:03 GMT
ENV HY_VERSION=1.3.1
# Tue, 08 Dec 2026 23:11:03 GMT
ENV HYRULE_VERSION=1.1.0
# Tue, 08 Dec 2026 23:11:03 GMT
RUN pip install --no-cache-dir "hy == $HY_VERSION" "hyrule == $HYRULE_VERSION" # buildkit
# Tue, 08 Dec 2026 23:11:03 GMT
CMD ["hy"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:26aefa947d546023cf3b89d5c341be204e5305f766de7559df33866d32b52960`  
		Last Modified: Tue, 08 Dec 2026 22:18:20 GMT  
		Size: 4.6 MB (4613728 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3b46703d0db5cfd81c3ce0aac85fda7920931f670f6e93f2d974150f3b63d3da`  
		Last Modified: Tue, 08 Dec 2026 22:18:20 GMT  
		Size: 19.6 MB (19550007 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:09e6ee6d821bc16a20ba07205684d7db9ba3241b0c61c0de2a967f331eed5318`  
		Last Modified: Tue, 08 Dec 2026 22:18:19 GMT  
		Size: 248.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c70511d4ca4e5b033b3c242d7fb79cfc593eb525927893899979380485fbb0a4`  
		Last Modified: Tue, 08 Dec 2026 23:11:10 GMT  
		Size: 5.9 MB (5898481 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hylang:1-python3.15` - unknown; unknown

```console
$ docker pull hylang@sha256:00117fdadccbd10c331575c39a797129d8318e239dbb406ab11034f08c861aa5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.2 MB (2193608 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e8f53531b5f65004dd04a9cabaed865c19238a922e6ffc9f0ef73f6849e50fad`

```dockerfile
```

-	Layers:
	-	`sha256:d5e62ac107a5145946fde3085817c729a35c6bc46d2570e3a33e76612daa6e0b`  
		Last Modified: Tue, 08 Dec 2026 23:11:10 GMT  
		Size: 2.2 MB (2181702 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:10145fbbac9e16600b86ec7d5e83f395cf120a7d27ce16d762cd35490989a1fe`  
		Last Modified: Tue, 08 Dec 2026 23:11:10 GMT  
		Size: 11.9 KB (11906 bytes)  
		MIME: application/vnd.in-toto+json

### `hylang:1-python3.15` - linux; 386

```console
$ docker pull hylang@sha256:1f93f94d1303abb89722a4b2d0217653d9103bf9f6a76d1a53245f5b6a28265b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **60.6 MB (60617280 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d9b36003e9c46e37c1ff02551caf81f795509eb5c2ecfb5018ca58b8ce567e2d`
-	Default Command: `["hy"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1795392000'
# Tue, 08 Dec 2026 22:12:01 GMT
ENV PATH=/usr/local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 22:12:01 GMT
ENV LANG=C.UTF-8
# Tue, 08 Dec 2026 22:12:01 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		netbase 		tzdata 	; 	apt-get dist-clean # buildkit
# Tue, 08 Dec 2026 22:12:01 GMT
ENV PYTHON_VERSION=3.15.3
# Tue, 08 Dec 2026 22:12:01 GMT
ENV PYTHON_SHA256=56662f9aa410e0477977b21dcda5f81884e5e0083c915e7259d2f4ccde4fb1a8
# Tue, 08 Dec 2026 22:34:00 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		dpkg-dev 		g++ 		gcc 		gnupg 		libbluetooth-dev 		libbz2-dev 		libc6-dev 		libdb-dev 		libffi-dev 		libgdbm-dev 		liblzma-dev 		libmpdec-dev 		libncursesw5-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libzstd-dev 		make 		tk-dev 		uuid-dev 		wget 		xz-utils 		zlib1g-dev 	; 		wget -O python.tar.xz "https://www.python.org/ftp/python/${PYTHON_VERSION%%[a-z]*}/Python-$PYTHON_VERSION.tar.xz"; 	echo "$PYTHON_SHA256 *python.tar.xz" | sha256sum -c -; 	mkdir -p /usr/src/python; 	tar --extract --directory /usr/src/python --strip-components=1 --file python.tar.xz; 	rm python.tar.xz; 		cd /usr/src/python; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-loadable-sqlite-extensions 		--enable-optimizations 		--enable-option-checking=fatal 		--enable-shared 		$(test "${gnuArch%%-*}" != 'riscv64' && echo '--with-lto') 		--with-ensurepip 	; 	nproc="$(nproc)"; 	EXTRA_CFLAGS="$(dpkg-buildflags --get CFLAGS)"; 	LDFLAGS="$(dpkg-buildflags --get LDFLAGS)"; 	LDFLAGS="${LDFLAGS:-} -Wl,--strip-all"; 	arch="$(dpkg --print-architecture)"; arch="${arch##*-}"; 	case "$arch" in 		amd64|arm64) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer -mno-omit-leaf-frame-pointer"; 			;; 		i386) 			;; 		*) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer"; 			;; 	esac; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-}" 	; 	rm python; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-} -Wl,-rpath='\$\$ORIGIN/../lib'" 		python 	; 	make install; 		cd /; 	rm -rf /usr/src/python; 		find /usr/local -depth 		\( 			\( -type d -a \( -name test -o -name tests -o -name idle_test \) \) 			-o \( -type f -a \( -name '*.pyc' -o -name '*.pyo' -o -name 'libpython*.a' \) \) 		\) -exec rm -rf '{}' + 	; 		ldconfig; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -rt dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		export PYTHONDONTWRITEBYTECODE=1; 	python3 --version; 	pip3 --version # buildkit
# Tue, 08 Dec 2026 22:34:00 GMT
RUN set -eux; 	for src in idle3 pip3 pydoc3 python3 python3-config; do 		dst="$(echo "$src" | tr -d 3)"; 		[ -s "/usr/local/bin/$src" ]; 		[ ! -e "/usr/local/bin/$dst" ]; 		ln -svT "$src" "/usr/local/bin/$dst"; 	done # buildkit
# Tue, 08 Dec 2026 22:34:00 GMT
CMD ["python3"]
# Tue, 08 Dec 2026 23:11:09 GMT
ENV HY_VERSION=1.3.1
# Tue, 08 Dec 2026 23:11:09 GMT
ENV HYRULE_VERSION=1.1.0
# Tue, 08 Dec 2026 23:11:09 GMT
RUN pip install --no-cache-dir "hy == $HY_VERSION" "hyrule == $HYRULE_VERSION" # buildkit
# Tue, 08 Dec 2026 23:11:09 GMT
CMD ["hy"]
```

-	Layers:
	-	`sha256:7fb9e5f471a439ab129e9fe258623bccb6c4da1d0313890202b55fd6b5839533`  
		Last Modified: Tue, 24 Nov 2026 03:40:30 GMT  
		Size: 31.4 MB (31357919 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:20c0781fadd9db6aeb0c60894d2ce3aa162e65f1b65578070a2ad6ae00b730b2`  
		Last Modified: Tue, 08 Dec 2026 22:34:09 GMT  
		Size: 4.2 MB (4205033 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1633e24eb064f1eff3eee32eabc1a01601ebac2f5c4eccd5a8c41eeaff5efd7b`  
		Last Modified: Tue, 08 Dec 2026 22:34:09 GMT  
		Size: 19.2 MB (19155181 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7ca40c5f38251d22be7bb14d7d253634fac7b45a09d903e650e2d68397e9ab22`  
		Last Modified: Tue, 08 Dec 2026 22:34:08 GMT  
		Size: 249.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9a5a43ede163c2182f381229aa4f0791cd966168a6c029321e58f21d713d099f`  
		Last Modified: Tue, 08 Dec 2026 23:11:16 GMT  
		Size: 5.9 MB (5898898 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hylang:1-python3.15` - unknown; unknown

```console
$ docker pull hylang@sha256:1589fe699abe95c59194881f2d60b56e22e68520d8895dffb014279e17456756
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.2 MB (2189984 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2f7c880661fd66b25ba92aec96539cc4ba008c119bfa7c0eddab27c8262e890b`

```dockerfile
```

-	Layers:
	-	`sha256:3913c4844572f0ad97565fb969100c52d1f92df28abd12465ae7630abb4f7e68`  
		Last Modified: Tue, 08 Dec 2026 23:11:16 GMT  
		Size: 2.2 MB (2178418 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f6e020fc54bf87eb05fe55c90336443565f3378c00809bb43b33bf61376d9363`  
		Last Modified: Tue, 08 Dec 2026 23:11:16 GMT  
		Size: 11.6 KB (11566 bytes)  
		MIME: application/vnd.in-toto+json

### `hylang:1-python3.15` - linux; ppc64le

```console
$ docker pull hylang@sha256:73d3f61b2672775ef2dde330b3c26e2916c634c610c59b5264fef38b14eadd29
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **65.0 MB (65007970 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:faf98093a280940421d0eedf2369b30a7af7607d87480ab39538dcfb1533fac1`
-	Default Command: `["hy"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1795392000'
# Tue, 08 Dec 2026 22:37:17 GMT
ENV PATH=/usr/local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 22:37:17 GMT
ENV LANG=C.UTF-8
# Tue, 08 Dec 2026 22:37:17 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		netbase 		tzdata 	; 	apt-get dist-clean # buildkit
# Tue, 08 Dec 2026 22:37:17 GMT
ENV PYTHON_VERSION=3.15.3
# Tue, 08 Dec 2026 22:37:17 GMT
ENV PYTHON_SHA256=56662f9aa410e0477977b21dcda5f81884e5e0083c915e7259d2f4ccde4fb1a8
# Tue, 08 Dec 2026 23:05:43 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		dpkg-dev 		g++ 		gcc 		gnupg 		libbluetooth-dev 		libbz2-dev 		libc6-dev 		libdb-dev 		libffi-dev 		libgdbm-dev 		liblzma-dev 		libmpdec-dev 		libncursesw5-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libzstd-dev 		make 		tk-dev 		uuid-dev 		wget 		xz-utils 		zlib1g-dev 	; 		wget -O python.tar.xz "https://www.python.org/ftp/python/${PYTHON_VERSION%%[a-z]*}/Python-$PYTHON_VERSION.tar.xz"; 	echo "$PYTHON_SHA256 *python.tar.xz" | sha256sum -c -; 	mkdir -p /usr/src/python; 	tar --extract --directory /usr/src/python --strip-components=1 --file python.tar.xz; 	rm python.tar.xz; 		cd /usr/src/python; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-loadable-sqlite-extensions 		--enable-optimizations 		--enable-option-checking=fatal 		--enable-shared 		$(test "${gnuArch%%-*}" != 'riscv64' && echo '--with-lto') 		--with-ensurepip 	; 	nproc="$(nproc)"; 	EXTRA_CFLAGS="$(dpkg-buildflags --get CFLAGS)"; 	LDFLAGS="$(dpkg-buildflags --get LDFLAGS)"; 	LDFLAGS="${LDFLAGS:-} -Wl,--strip-all"; 	arch="$(dpkg --print-architecture)"; arch="${arch##*-}"; 	case "$arch" in 		amd64|arm64) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer -mno-omit-leaf-frame-pointer"; 			;; 		i386) 			;; 		*) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer"; 			;; 	esac; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-}" 	; 	rm python; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-} -Wl,-rpath='\$\$ORIGIN/../lib'" 		python 	; 	make install; 		cd /; 	rm -rf /usr/src/python; 		find /usr/local -depth 		\( 			\( -type d -a \( -name test -o -name tests -o -name idle_test \) \) 			-o \( -type f -a \( -name '*.pyc' -o -name '*.pyo' -o -name 'libpython*.a' \) \) 		\) -exec rm -rf '{}' + 	; 		ldconfig; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -rt dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		export PYTHONDONTWRITEBYTECODE=1; 	python3 --version; 	pip3 --version # buildkit
# Tue, 08 Dec 2026 23:05:44 GMT
RUN set -eux; 	for src in idle3 pip3 pydoc3 python3 python3-config; do 		dst="$(echo "$src" | tr -d 3)"; 		[ -s "/usr/local/bin/$src" ]; 		[ ! -e "/usr/local/bin/$dst" ]; 		ln -svT "$src" "/usr/local/bin/$dst"; 	done # buildkit
# Tue, 08 Dec 2026 23:05:44 GMT
CMD ["python3"]
# Wed, 09 Dec 2026 02:28:40 GMT
ENV HY_VERSION=1.3.1
# Wed, 09 Dec 2026 02:28:40 GMT
ENV HYRULE_VERSION=1.1.0
# Wed, 09 Dec 2026 02:28:40 GMT
RUN pip install --no-cache-dir "hy == $HY_VERSION" "hyrule == $HYRULE_VERSION" # buildkit
# Wed, 09 Dec 2026 02:28:40 GMT
CMD ["hy"]
```

-	Layers:
	-	`sha256:6d599ee149161123db04af161af351247dbcd557ec08f78d82de0c89b6844f6c`  
		Last Modified: Tue, 24 Nov 2026 03:42:42 GMT  
		Size: 33.7 MB (33652639 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a69934844ba9b8927dca4cc87bd32e075a8436d3f77eb39af88fd4354f8d7dfa`  
		Last Modified: Tue, 08 Dec 2026 23:06:02 GMT  
		Size: 4.5 MB (4535347 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:777ea6762124360b859eb8fa6f9aefd0dc080a843bb2c2c93d4b956bb5094341`  
		Last Modified: Tue, 08 Dec 2026 23:06:03 GMT  
		Size: 20.9 MB (20921091 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cde2643ad05475080794fa3b66d3704a609712b14fbd2aa03204a58b96e61bf0`  
		Last Modified: Tue, 08 Dec 2026 23:06:02 GMT  
		Size: 248.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7152a316fc30f36e5394ccaa2254b29246d1e7df2cf9c65866a521f3028a58d4`  
		Last Modified: Wed, 09 Dec 2026 02:28:56 GMT  
		Size: 5.9 MB (5898645 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hylang:1-python3.15` - unknown; unknown

```console
$ docker pull hylang@sha256:57aff217c008a0eae80aa98833642b772fc7659b399f908ca1a33ef83da51c2a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.2 MB (2196721 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:77ac8fdf9bb41435db802ffadb3a69721df8245691110a239ac02c229783d233`

```dockerfile
```

-	Layers:
	-	`sha256:e90f826056e22bddf7c9166bf15f21a466c3539b48ad713bb7d89950defa2a1c`  
		Last Modified: Wed, 09 Dec 2026 02:28:55 GMT  
		Size: 2.2 MB (2184947 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4120b0d33a344c0ad60cd03a11a3f1ba2829a14f689b2fb3e8e3b492a0c5ca1d`  
		Last Modified: Wed, 09 Dec 2026 02:28:55 GMT  
		Size: 11.8 KB (11774 bytes)  
		MIME: application/vnd.in-toto+json

### `hylang:1-python3.15` - linux; riscv64

```console
$ docker pull hylang@sha256:d0ecc5554a69dbc7d786246013402e80e46470807fc51e48aabe52b034a4cfa9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **48.9 MB (48905316 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:145997c916b0c4284d46d39ea10c94b37df8d68a838453ffa994632eaf0530b4`
-	Default Command: `["hy"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'trixie' '@1795392000'
# Fri, 27 Nov 2026 16:37:48 GMT
ENV PATH=/usr/local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 27 Nov 2026 16:37:48 GMT
ENV LANG=C.UTF-8
# Fri, 27 Nov 2026 16:37:48 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		netbase 		tzdata 	; 	apt-get dist-clean # buildkit
# Fri, 27 Nov 2026 16:37:48 GMT
ENV PYTHON_VERSION=3.15.2
# Fri, 27 Nov 2026 16:37:48 GMT
ENV PYTHON_SHA256=8b5536d280142ecf6cdfe15d12a21ba1c65e300bbf7b28a8d0cdb849575797de
# Fri, 27 Nov 2026 20:09:21 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		dpkg-dev 		g++ 		gcc 		gnupg 		libbluetooth-dev 		libbz2-dev 		libc6-dev 		libdb-dev 		libffi-dev 		libgdbm-dev 		liblzma-dev 		libmpdec-dev 		libncursesw5-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libzstd-dev 		make 		tk-dev 		uuid-dev 		wget 		xz-utils 		zlib1g-dev 	; 		wget -O python.tar.xz "https://www.python.org/ftp/python/${PYTHON_VERSION%%[a-z]*}/Python-$PYTHON_VERSION.tar.xz"; 	echo "$PYTHON_SHA256 *python.tar.xz" | sha256sum -c -; 	mkdir -p /usr/src/python; 	tar --extract --directory /usr/src/python --strip-components=1 --file python.tar.xz; 	rm python.tar.xz; 		cd /usr/src/python; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-loadable-sqlite-extensions 		--enable-optimizations 		--enable-option-checking=fatal 		--enable-shared 		$(test "${gnuArch%%-*}" != 'riscv64' && echo '--with-lto') 		--with-ensurepip 	; 	nproc="$(nproc)"; 	EXTRA_CFLAGS="$(dpkg-buildflags --get CFLAGS)"; 	LDFLAGS="$(dpkg-buildflags --get LDFLAGS)"; 	LDFLAGS="${LDFLAGS:-} -Wl,--strip-all"; 	arch="$(dpkg --print-architecture)"; arch="${arch##*-}"; 	case "$arch" in 		amd64|arm64) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer -mno-omit-leaf-frame-pointer"; 			;; 		i386) 			;; 		*) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer"; 			;; 	esac; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-}" 	; 	rm python; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-} -Wl,-rpath='\$\$ORIGIN/../lib'" 		python 	; 	make install; 		cd /; 	rm -rf /usr/src/python; 		find /usr/local -depth 		\( 			\( -type d -a \( -name test -o -name tests -o -name idle_test \) \) 			-o \( -type f -a \( -name '*.pyc' -o -name '*.pyo' -o -name 'libpython*.a' \) \) 		\) -exec rm -rf '{}' + 	; 		ldconfig; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -rt dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		export PYTHONDONTWRITEBYTECODE=1; 	python3 --version; 	pip3 --version # buildkit
# Fri, 27 Nov 2026 20:09:21 GMT
RUN set -eux; 	for src in idle3 pip3 pydoc3 python3 python3-config; do 		dst="$(echo "$src" | tr -d 3)"; 		[ -s "/usr/local/bin/$src" ]; 		[ ! -e "/usr/local/bin/$dst" ]; 		ln -svT "$src" "/usr/local/bin/$dst"; 	done # buildkit
# Fri, 27 Nov 2026 20:09:21 GMT
CMD ["python3"]
# Mon, 30 Nov 2026 10:39:36 GMT
ENV HY_VERSION=1.3.1
# Mon, 30 Nov 2026 10:39:36 GMT
ENV HYRULE_VERSION=1.1.0
# Mon, 30 Nov 2026 10:39:36 GMT
RUN pip install --no-cache-dir "hy == $HY_VERSION" "hyrule == $HYRULE_VERSION" # buildkit
# Mon, 30 Nov 2026 10:39:36 GMT
CMD ["hy"]
```

-	Layers:
	-	`sha256:b07b5cc48f273ac97ec9a206cde2c52bcddea72c7c92bb45fdccce25449d7ee7`  
		Last Modified: Tue, 24 Nov 2026 03:57:16 GMT  
		Size: 28.3 MB (28333648 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7aab8b4913db2ec2a776678dd60c4949a8212795e3801598dd1a989d9ac0b4ad`  
		Last Modified: Fri, 27 Nov 2026 18:21:10 GMT  
		Size: 1.3 MB (1257689 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3c426a5c131a5fb7449fd08fc5245b1ca3b256f3e387a55f01be46271396dcb6`  
		Last Modified: Fri, 27 Nov 2026 20:10:33 GMT  
		Size: 13.6 MB (13578119 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:05e8b15672ace05549f19d9cee84bf64c37f86a19418256b4c5d00e0761842af`  
		Last Modified: Fri, 27 Nov 2026 20:10:31 GMT  
		Size: 248.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7c39fb8fa7d57990d24bb96743c26ec62cf580b5acf5261e7205ba2b241323cf`  
		Last Modified: Mon, 30 Nov 2026 10:40:39 GMT  
		Size: 5.7 MB (5735612 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hylang:1-python3.15` - unknown; unknown

```console
$ docker pull hylang@sha256:8971d5f85d4c3ef21f3bd54cd4836524a8a669140c5512485425543a617a1c75
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.2 MB (2187090 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bb1706061c95456897bcb7b9e58a29dc3948ba31a22c4b3546cb11a7b0a76658`

```dockerfile
```

-	Layers:
	-	`sha256:a0c8851e220f6540c3fd5e611f85397ce8e5855caa8cc96e6813ba9ea88ba389`  
		Last Modified: Mon, 30 Nov 2026 10:40:38 GMT  
		Size: 2.2 MB (2175316 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d0864ece823cb760f8710bd42a834f19ea5f914c421ab48c275d4552b0562c1f`  
		Last Modified: Mon, 30 Nov 2026 10:40:38 GMT  
		Size: 11.8 KB (11774 bytes)  
		MIME: application/vnd.in-toto+json

### `hylang:1-python3.15` - linux; s390x

```console
$ docker pull hylang@sha256:cadb36d81fad93f0a83936a7700553c56c3e219f68026e321b73d79bb67511d0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **58.8 MB (58802694 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d0676f5d8cf3dbcd4300ce14636d833104a3091a7d44a9b5807a2368e7ada710`
-	Default Command: `["hy"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'trixie' '@1795392000'
# Tue, 08 Dec 2026 22:13:31 GMT
ENV PATH=/usr/local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 22:13:31 GMT
ENV LANG=C.UTF-8
# Tue, 08 Dec 2026 22:13:31 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		netbase 		tzdata 	; 	apt-get dist-clean # buildkit
# Tue, 08 Dec 2026 22:13:31 GMT
ENV PYTHON_VERSION=3.15.3
# Tue, 08 Dec 2026 22:13:31 GMT
ENV PYTHON_SHA256=56662f9aa410e0477977b21dcda5f81884e5e0083c915e7259d2f4ccde4fb1a8
# Tue, 08 Dec 2026 22:31:30 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		dpkg-dev 		g++ 		gcc 		gnupg 		libbluetooth-dev 		libbz2-dev 		libc6-dev 		libdb-dev 		libffi-dev 		libgdbm-dev 		liblzma-dev 		libmpdec-dev 		libncursesw5-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libzstd-dev 		make 		tk-dev 		uuid-dev 		wget 		xz-utils 		zlib1g-dev 	; 		wget -O python.tar.xz "https://www.python.org/ftp/python/${PYTHON_VERSION%%[a-z]*}/Python-$PYTHON_VERSION.tar.xz"; 	echo "$PYTHON_SHA256 *python.tar.xz" | sha256sum -c -; 	mkdir -p /usr/src/python; 	tar --extract --directory /usr/src/python --strip-components=1 --file python.tar.xz; 	rm python.tar.xz; 		cd /usr/src/python; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-loadable-sqlite-extensions 		--enable-optimizations 		--enable-option-checking=fatal 		--enable-shared 		$(test "${gnuArch%%-*}" != 'riscv64' && echo '--with-lto') 		--with-ensurepip 	; 	nproc="$(nproc)"; 	EXTRA_CFLAGS="$(dpkg-buildflags --get CFLAGS)"; 	LDFLAGS="$(dpkg-buildflags --get LDFLAGS)"; 	LDFLAGS="${LDFLAGS:-} -Wl,--strip-all"; 	arch="$(dpkg --print-architecture)"; arch="${arch##*-}"; 	case "$arch" in 		amd64|arm64) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer -mno-omit-leaf-frame-pointer"; 			;; 		i386) 			;; 		*) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer"; 			;; 	esac; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-}" 	; 	rm python; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-} -Wl,-rpath='\$\$ORIGIN/../lib'" 		python 	; 	make install; 		cd /; 	rm -rf /usr/src/python; 		find /usr/local -depth 		\( 			\( -type d -a \( -name test -o -name tests -o -name idle_test \) \) 			-o \( -type f -a \( -name '*.pyc' -o -name '*.pyo' -o -name 'libpython*.a' \) \) 		\) -exec rm -rf '{}' + 	; 		ldconfig; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -rt dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		export PYTHONDONTWRITEBYTECODE=1; 	python3 --version; 	pip3 --version # buildkit
# Tue, 08 Dec 2026 22:31:32 GMT
RUN set -eux; 	for src in idle3 pip3 pydoc3 python3 python3-config; do 		dst="$(echo "$src" | tr -d 3)"; 		[ -s "/usr/local/bin/$src" ]; 		[ ! -e "/usr/local/bin/$dst" ]; 		ln -svT "$src" "/usr/local/bin/$dst"; 	done # buildkit
# Tue, 08 Dec 2026 22:31:32 GMT
CMD ["python3"]
# Tue, 08 Dec 2026 23:09:30 GMT
ENV HY_VERSION=1.3.1
# Tue, 08 Dec 2026 23:09:30 GMT
ENV HYRULE_VERSION=1.1.0
# Tue, 08 Dec 2026 23:09:30 GMT
RUN pip install --no-cache-dir "hy == $HY_VERSION" "hyrule == $HYRULE_VERSION" # buildkit
# Tue, 08 Dec 2026 23:09:30 GMT
CMD ["hy"]
```

-	Layers:
	-	`sha256:91ebccdf019d96a72e787fff6138b9e04ff9a7ff70e743fc708f540300557922`  
		Last Modified: Tue, 24 Nov 2026 03:40:01 GMT  
		Size: 29.9 MB (29910026 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4bf48feec01684376cf7e4486b9e61951518d0c2d8beba605e61c90287ff04ea`  
		Last Modified: Tue, 08 Dec 2026 22:31:54 GMT  
		Size: 3.9 MB (3925295 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f938eafc3a72a2c6d4035dbf045618f747b8c535442bc6f917505fdcc60c4cee`  
		Last Modified: Tue, 08 Dec 2026 22:31:54 GMT  
		Size: 19.1 MB (19068646 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b12d236e2736476d090a290c945d0785a62443509b2a3c69d9131c7e5e07a0d5`  
		Last Modified: Tue, 08 Dec 2026 22:31:53 GMT  
		Size: 248.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:77893bb5b407426dd91ea331aae590ae4263e3544622c76155a66b2ba9ba62c0`  
		Last Modified: Tue, 08 Dec 2026 23:09:44 GMT  
		Size: 5.9 MB (5898479 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hylang:1-python3.15` - unknown; unknown

```console
$ docker pull hylang@sha256:8de9e4a8e1fca02512d598742f7ea26f16ed5614f6d8f35de5a24ea229a68a53
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.2 MB (2194394 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ca428d9965428c647cdd5f4bc2ccdb4d67d95570df249d32128963f35f27a852`

```dockerfile
```

-	Layers:
	-	`sha256:9b07eb73cf53796a143300fd596c89c20d334c84ec6d95c8d55b8d9174b57655`  
		Last Modified: Tue, 08 Dec 2026 23:09:44 GMT  
		Size: 2.2 MB (2182737 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f7c16cfb788a218b7452c439412f95c46bc8f0338d802b8b6b43042165ee9acf`  
		Last Modified: Tue, 08 Dec 2026 23:09:44 GMT  
		Size: 11.7 KB (11657 bytes)  
		MIME: application/vnd.in-toto+json

### `hylang:1-python3.15` - windows version 10.0.26100.34029; amd64

```console
$ docker pull hylang@sha256:30de6de4d0c7684805143d5ebd08099cf1b98a90806ab36955ba8e9edbcf3401
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 GB (2498991958 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dec36453d4416564de3f08923f2fd976fc7e3e795ac5a798092fd00a91d9ab20`
-	Default Command: `["hy"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Sun, 11 Jan 2026 09:57:36 GMT
RUN Apply image 10.0.26100.32230
# Sat, 05 Dec 2026 21:01:55 GMT
RUN Install update 10.0.26100.34029
# Tue, 08 Dec 2026 22:56:29 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Tue, 08 Dec 2026 22:56:30 GMT
ENV PYTHONIOENCODING=UTF-8
# Tue, 08 Dec 2026 22:56:31 GMT
ENV PYTHON_VERSION=3.15.3
# Tue, 08 Dec 2026 22:56:32 GMT
ENV PYTHON_SHA256=fe13ff24929b14629d05df373260205465162c847e940ecd00afe7a30b182403
# Tue, 08 Dec 2026 22:57:15 GMT
RUN $url = 'https://www.python.org/ftp/python/3.15.3/python-3.15.3-amd64.exe'; 	Write-Host ('Downloading {0} ...' -f $url); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $url -OutFile 'python.exe'; 		Write-Host ('Verifying sha256 ({0}) ...' -f $env:PYTHON_SHA256); 	if ((Get-FileHash python.exe -Algorithm sha256).Hash -ne $env:PYTHON_SHA256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Installing ...'; 	$exitCode = (Start-Process python.exe -Wait -NoNewWindow -PassThru 		-ArgumentList @( 			'/quiet', 			'InstallAllUsers=1', 			'TargetDir=C:\Python', 			'PrependPath=1', 			'Shortcuts=0', 			'Include_doc=0', 			'Include_pip=1', 			'Include_test=0' 		) 	).ExitCode; 	if ($exitCode -ne 0) { 		Write-Host ('Running python installer failed with exit code: {0}' -f $exitCode); 		Get-ChildItem $env:TEMP | Sort-Object -Descending -Property LastWriteTime | Select-Object -First 1 | Get-Content; 		exit $exitCode; 	} 		$env:PATH = [Environment]::GetEnvironmentVariable('PATH', [EnvironmentVariableTarget]::Machine); 		Write-Host 'Removing ...'; 	Remove-Item python.exe -Force; 	Remove-Item $env:TEMP/Python*.log -Force; 		Write-Host 'Verifying install ("python --version") ...'; 	python --version; 		$env:PYTHONDONTWRITEBYTECODE = '1'; 		Write-Host 'Verifying pip install ...'; 	pip --version; 		Write-Host 'Complete.'
# Tue, 08 Dec 2026 22:57:17 GMT
CMD ["python"]
# Tue, 08 Dec 2026 23:16:13 GMT
ENV HY_VERSION=1.3.1
# Tue, 08 Dec 2026 23:16:14 GMT
ENV HYRULE_VERSION=1.1.0
# Tue, 08 Dec 2026 23:16:53 GMT
RUN pip install --no-cache-dir ('hy == {0}' -f $env:HY_VERSION) ('hyrule == {0}' -f $env:HYRULE_VERSION)
# Tue, 08 Dec 2026 23:16:53 GMT
CMD ["hy"]
```

-	Layers:
	-	`sha256:0938cf51b672b81c9804d1d5f0c57031c931f41b279270e84820c63642d6a3bd`  
		Last Modified: Tue, 10 Feb 2026 18:56:17 GMT  
		Size: 1.5 GB (1523059351 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:e16d773b740479fd6c8a2c9f30ce11d52ad7f5584944894ef1df8e0a8d978c71`  
		Last Modified: Tue, 08 Dec 2026 18:59:56 GMT  
		Size: 894.5 MB (894497090 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:bd66970a811d346d9b46c8b0d2e64ddae54fd96bd4f31c5ff334b1fed86a4f45`  
		Last Modified: Tue, 08 Dec 2026 22:57:24 GMT  
		Size: 1.3 KB (1293 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:6befb1a147fb67aab38746ff3e6f975ada188538ad374507353b30e7680c0e58`  
		Last Modified: Tue, 08 Dec 2026 22:57:23 GMT  
		Size: 1.3 KB (1259 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:bfeba49dd574cbafe4e9bde705beffc22fca0019bd9baf48e78bcec948222a41`  
		Last Modified: Tue, 08 Dec 2026 22:57:23 GMT  
		Size: 1.3 KB (1258 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:7757db3506e3881ca31d6218a210b8b3a96f506ee677d5b04baee8e375f5a389`  
		Last Modified: Tue, 08 Dec 2026 22:57:23 GMT  
		Size: 1.3 KB (1292 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:04104a3563017da2603fe31d1399394bfe7a9fb6e6dccebe3b097d979e27a9dc`  
		Last Modified: Tue, 08 Dec 2026 22:57:28 GMT  
		Size: 73.1 MB (73135030 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:f6733a47092893df6b9a31d2a80b43bc716fa9d0219562a0ee91b444be1d7b8d`  
		Last Modified: Tue, 08 Dec 2026 22:57:23 GMT  
		Size: 1.3 KB (1260 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:d47b62e5177b0578dbcb47f7b1c6390afb78db1ac1fdfaacbf64692573f42380`  
		Last Modified: Tue, 08 Dec 2026 23:16:58 GMT  
		Size: 1.3 KB (1287 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:e3871763fefc6129999f6ae62bde4f63910f6f003a004251e9dac43af9832320`  
		Last Modified: Tue, 08 Dec 2026 23:16:57 GMT  
		Size: 1.3 KB (1283 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:d76c9fcac03059dc805d3c15b7e49833e20a15d237d16c7f1a276f7252da0e5c`  
		Last Modified: Tue, 08 Dec 2026 23:16:59 GMT  
		Size: 8.3 MB (8290270 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:d9a46161ee28bc363805c9f8dbaa78bdedb4c033aacb341dcaf76acede05ebda`  
		Last Modified: Tue, 08 Dec 2026 23:16:57 GMT  
		Size: 1.3 KB (1285 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip

### `hylang:1-python3.15` - windows version 10.0.20348.6016; amd64

```console
$ docker pull hylang@sha256:4346a4fb9d06899b722de2b83ff278faa6258c159f2d0081b325d1777632e84e
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 GB (2342439069 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f85ffca00865b295afc59412497f680d4ee8890bba5326da1c6641b41d5b3e25`
-	Default Command: `["hy"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Thu, 09 Oct 2025 07:51:18 GMT
RUN Apply image 10.0.20348.4294
# Mon, 07 Dec 2026 01:50:05 GMT
RUN Install update 10.0.20348.6016
# Tue, 08 Dec 2026 22:08:43 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Tue, 08 Dec 2026 22:50:44 GMT
ENV PYTHONIOENCODING=UTF-8
# Tue, 08 Dec 2026 22:50:44 GMT
ENV PYTHON_VERSION=3.15.3
# Tue, 08 Dec 2026 22:50:45 GMT
ENV PYTHON_SHA256=fe13ff24929b14629d05df373260205465162c847e940ecd00afe7a30b182403
# Tue, 08 Dec 2026 22:51:23 GMT
RUN $url = 'https://www.python.org/ftp/python/3.15.3/python-3.15.3-amd64.exe'; 	Write-Host ('Downloading {0} ...' -f $url); 	[Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12; 	Invoke-WebRequest -Uri $url -OutFile 'python.exe'; 		Write-Host ('Verifying sha256 ({0}) ...' -f $env:PYTHON_SHA256); 	if ((Get-FileHash python.exe -Algorithm sha256).Hash -ne $env:PYTHON_SHA256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Installing ...'; 	$exitCode = (Start-Process python.exe -Wait -NoNewWindow -PassThru 		-ArgumentList @( 			'/quiet', 			'InstallAllUsers=1', 			'TargetDir=C:\Python', 			'PrependPath=1', 			'Shortcuts=0', 			'Include_doc=0', 			'Include_pip=1', 			'Include_test=0' 		) 	).ExitCode; 	if ($exitCode -ne 0) { 		Write-Host ('Running python installer failed with exit code: {0}' -f $exitCode); 		Get-ChildItem $env:TEMP | Sort-Object -Descending -Property LastWriteTime | Select-Object -First 1 | Get-Content; 		exit $exitCode; 	} 		$env:PATH = [Environment]::GetEnvironmentVariable('PATH', [EnvironmentVariableTarget]::Machine); 		Write-Host 'Removing ...'; 	Remove-Item python.exe -Force; 	Remove-Item $env:TEMP/Python*.log -Force; 		Write-Host 'Verifying install ("python --version") ...'; 	python --version; 		$env:PYTHONDONTWRITEBYTECODE = '1'; 		Write-Host 'Verifying pip install ...'; 	pip --version; 		Write-Host 'Complete.'
# Tue, 08 Dec 2026 22:51:23 GMT
CMD ["python"]
# Tue, 08 Dec 2026 23:20:38 GMT
ENV HY_VERSION=1.3.1
# Tue, 08 Dec 2026 23:20:39 GMT
ENV HYRULE_VERSION=1.1.0
# Tue, 08 Dec 2026 23:21:03 GMT
RUN pip install --no-cache-dir ('hy == {0}' -f $env:HY_VERSION) ('hyrule == {0}' -f $env:HYRULE_VERSION)
# Tue, 08 Dec 2026 23:21:04 GMT
CMD ["hy"]
```

-	Layers:
	-	`sha256:3cc21a1b754848d23f00aa65cb94ec34c9a5dc6028b3aada42039c824738d02f`  
		Last Modified: Tue, 14 Oct 2025 18:58:34 GMT  
		Size: 1.5 GB (1489019076 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:59e1b28cb235d4a139933672e8845aaf1a3eb04e08fee3883654c068e747aff4`  
		Last Modified: Tue, 08 Dec 2026 18:20:08 GMT  
		Size: 772.3 MB (772258968 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:61df3456e4ec0b59b139a3001a63d9434b7081558eeefec81c99bae3b3e32335`  
		Last Modified: Tue, 08 Dec 2026 22:11:41 GMT  
		Size: 1.3 KB (1315 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:f7458f6dcd8c07a271cb76a608526f58e78f839276d785380603e75c036709c5`  
		Last Modified: Tue, 08 Dec 2026 22:51:28 GMT  
		Size: 1.3 KB (1334 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:e27b2194233947dcf02f0bb0d6d4dda8d9e32abc0d7bfc5b1aa590fe8a662a92`  
		Last Modified: Tue, 08 Dec 2026 22:51:28 GMT  
		Size: 1.3 KB (1337 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:f446ebec93aef48ddc27ad9a9634601ae547a297ccb7d9d348389a4c3deba221`  
		Last Modified: Tue, 08 Dec 2026 22:51:28 GMT  
		Size: 1.3 KB (1292 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:c121e520fcd89da60543e666a5ff934e15ecda2b18f8da8d49165b369758f4af`  
		Last Modified: Tue, 08 Dec 2026 22:51:34 GMT  
		Size: 73.0 MB (73000856 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:f5b2132553935efded9f08b91c630f6d1d8706901235530a54106d8f728af301`  
		Last Modified: Tue, 08 Dec 2026 22:51:28 GMT  
		Size: 1.3 KB (1331 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:ff732b8d5d5929787db0865d181e77f58255b666395172f1a437d1c693060867`  
		Last Modified: Tue, 08 Dec 2026 23:21:08 GMT  
		Size: 1.3 KB (1296 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:1a2884fa73a4f16601b8ef2bbef71665be327a34851ef7d4147c62671d61b2b5`  
		Last Modified: Tue, 08 Dec 2026 23:21:08 GMT  
		Size: 1.3 KB (1293 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:6066dc8d47c3c9e8ef66da935cafd2e3fe82570713810e196a0bdb12e22a972f`  
		Last Modified: Tue, 08 Dec 2026 23:21:09 GMT  
		Size: 8.1 MB (8149655 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:bf61e7c0587825fd40a6f223835e1bb1e283e18c7905e3c4ba3ceec0a2b75420`  
		Last Modified: Tue, 08 Dec 2026 23:21:08 GMT  
		Size: 1.3 KB (1316 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
