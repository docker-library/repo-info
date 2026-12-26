## `hylang:1-python3.14-trixie`

```console
$ docker pull hylang@sha256:e60fcffefd2a3d68f8cb3f47cef1d6109d68ce82fe06f4f7491a257a11820821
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

### `hylang:1-python3.14-trixie` - linux; amd64

```console
$ docker pull hylang@sha256:7a1ab0ab372a6c92ce4d1b97d5425e8909d8c5c63672a816000890770303e78e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **49.6 MB (49644372 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f6a24fc8060801f2fe72346e83eeb4c7e8a11a0ff88ce3959197af5a024aff23`
-	Default Command: `["hy"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:55:29 GMT
ENV PATH=/usr/local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:55:29 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:55:29 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		netbase 		tzdata 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 02:55:29 GMT
ENV PYTHON_VERSION=3.14.11
# Sat, 19 Dec 2026 02:55:29 GMT
ENV PYTHON_SHA256=700b6544c39dab58dcde2d9358e77a3408995aa1bf9fa6eb51105432fe4e6335
# Sat, 19 Dec 2026 03:02:12 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		dpkg-dev 		g++ 		gcc 		gnupg 		libbluetooth-dev 		libbz2-dev 		libc6-dev 		libdb-dev 		libffi-dev 		libgdbm-dev 		liblzma-dev 		libncursesw5-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libzstd-dev 		make 		tk-dev 		uuid-dev 		wget 		xz-utils 		zlib1g-dev 	; 		wget -O python.tar.xz "https://www.python.org/ftp/python/${PYTHON_VERSION%%[a-z]*}/Python-$PYTHON_VERSION.tar.xz"; 	echo "$PYTHON_SHA256 *python.tar.xz" | sha256sum -c -; 	mkdir -p /usr/src/python; 	tar --extract --directory /usr/src/python --strip-components=1 --file python.tar.xz; 	rm python.tar.xz; 		cd /usr/src/python; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-loadable-sqlite-extensions 		--enable-optimizations 		--enable-option-checking=fatal 		--enable-shared 		$(test "${gnuArch%%-*}" != 'riscv64' && echo '--with-lto') 		--with-ensurepip 	; 	nproc="$(nproc)"; 	EXTRA_CFLAGS="$(dpkg-buildflags --get CFLAGS)"; 	LDFLAGS="$(dpkg-buildflags --get LDFLAGS)"; 	LDFLAGS="${LDFLAGS:-} -Wl,--strip-all"; 	arch="$(dpkg --print-architecture)"; arch="${arch##*-}"; 	case "$arch" in 		amd64|arm64) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer -mno-omit-leaf-frame-pointer"; 			;; 		i386) 			;; 		*) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer"; 			;; 	esac; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-}" 	; 	rm python; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-} -Wl,-rpath='\$\$ORIGIN/../lib'" 		python 	; 	make install; 		cd /; 	rm -rf /usr/src/python; 		find /usr/local -depth 		\( 			\( -type d -a \( -name test -o -name tests -o -name idle_test \) \) 			-o \( -type f -a \( -name '*.pyc' -o -name '*.pyo' -o -name 'libpython*.a' \) \) 		\) -exec rm -rf '{}' + 	; 		ldconfig; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -rt dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		export PYTHONDONTWRITEBYTECODE=1; 	python3 --version; 	pip3 --version # buildkit
# Sat, 19 Dec 2026 03:02:12 GMT
RUN set -eux; 	for src in idle3 pip3 pydoc3 python3 python3-config; do 		dst="$(echo "$src" | tr -d 3)"; 		[ -s "/usr/local/bin/$src" ]; 		[ ! -e "/usr/local/bin/$dst" ]; 		ln -svT "$src" "/usr/local/bin/$dst"; 	done # buildkit
# Sat, 19 Dec 2026 03:02:12 GMT
CMD ["python3"]
# Sat, 19 Dec 2026 03:46:51 GMT
ENV HY_VERSION=1.3.1
# Sat, 19 Dec 2026 03:46:51 GMT
ENV HYRULE_VERSION=1.1.0
# Sat, 19 Dec 2026 03:46:51 GMT
RUN pip install --no-cache-dir "hy == $HY_VERSION" "hyrule == $HYRULE_VERSION" # buildkit
# Sat, 19 Dec 2026 03:46:51 GMT
CMD ["hy"]
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0106d3b891e0cf24fec4bf632efbf60767fbb9b17e0335ddc3b8f066e4a8a95f`  
		Last Modified: Sat, 19 Dec 2026 03:02:23 GMT  
		Size: 1.2 MB (1249887 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a3b198952726727f2a9c0b4d26ea0e998f09278af440c1f94ae6c778cb8594a7`  
		Last Modified: Sat, 19 Dec 2026 03:02:24 GMT  
		Size: 12.6 MB (12627351 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8641cd5e69a8dd3cc3022279e6cb03004c2e020a823a2838c0bfa2f4b17a1f38`  
		Last Modified: Sat, 19 Dec 2026 03:02:23 GMT  
		Size: 249.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4345fb610ccb95a540bd3d402cd62897e63a1aa79056967b704f1685ac9dbd69`  
		Last Modified: Sat, 19 Dec 2026 03:47:04 GMT  
		Size: 5.8 MB (5837070 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hylang:1-python3.14-trixie` - unknown; unknown

```console
$ docker pull hylang@sha256:004a800a84c247c101ec24474f83b8c2512845b4f3eeb9b35999a3c8c5b9500a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.2 MB (2196994 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1c81eb0b6ec56c82ec70a3364194b61fabb77a7957a0b55c85a7f9e7e33dc290`

```dockerfile
```

-	Layers:
	-	`sha256:f43f54089967c24e203309bc7c71c833b7933ca49797afdb495d1c97bd9ef424`  
		Last Modified: Sat, 19 Dec 2026 03:47:04 GMT  
		Size: 2.2 MB (2187725 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b32a121b3e220d24d3748085971fedc051457727eecda1e6177296e456324232`  
		Last Modified: Sat, 19 Dec 2026 03:47:03 GMT  
		Size: 9.3 KB (9269 bytes)  
		MIME: application/vnd.in-toto+json

### `hylang:1-python3.14-trixie` - linux; arm variant v5

```console
$ docker pull hylang@sha256:4faaeb45f2c194b991e7daf47ec7ef1aeab9c69bab82336272422ec6cb4431bd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **47.5 MB (47471124 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:013999839ee3e8aceef334227dec70fc76cc72d067c7c64fff6432d82b48710b`
-	Default Command: `["hy"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armel' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:52:49 GMT
ENV PATH=/usr/local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:52:49 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:52:49 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		netbase 		tzdata 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 02:52:49 GMT
ENV PYTHON_VERSION=3.14.11
# Sat, 19 Dec 2026 02:52:49 GMT
ENV PYTHON_SHA256=700b6544c39dab58dcde2d9358e77a3408995aa1bf9fa6eb51105432fe4e6335
# Sat, 19 Dec 2026 03:03:18 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		dpkg-dev 		g++ 		gcc 		gnupg 		libbluetooth-dev 		libbz2-dev 		libc6-dev 		libdb-dev 		libffi-dev 		libgdbm-dev 		liblzma-dev 		libncursesw5-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libzstd-dev 		make 		tk-dev 		uuid-dev 		wget 		xz-utils 		zlib1g-dev 	; 		wget -O python.tar.xz "https://www.python.org/ftp/python/${PYTHON_VERSION%%[a-z]*}/Python-$PYTHON_VERSION.tar.xz"; 	echo "$PYTHON_SHA256 *python.tar.xz" | sha256sum -c -; 	mkdir -p /usr/src/python; 	tar --extract --directory /usr/src/python --strip-components=1 --file python.tar.xz; 	rm python.tar.xz; 		cd /usr/src/python; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-loadable-sqlite-extensions 		--enable-optimizations 		--enable-option-checking=fatal 		--enable-shared 		$(test "${gnuArch%%-*}" != 'riscv64' && echo '--with-lto') 		--with-ensurepip 	; 	nproc="$(nproc)"; 	EXTRA_CFLAGS="$(dpkg-buildflags --get CFLAGS)"; 	LDFLAGS="$(dpkg-buildflags --get LDFLAGS)"; 	LDFLAGS="${LDFLAGS:-} -Wl,--strip-all"; 	arch="$(dpkg --print-architecture)"; arch="${arch##*-}"; 	case "$arch" in 		amd64|arm64) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer -mno-omit-leaf-frame-pointer"; 			;; 		i386) 			;; 		*) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer"; 			;; 	esac; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-}" 	; 	rm python; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-} -Wl,-rpath='\$\$ORIGIN/../lib'" 		python 	; 	make install; 		cd /; 	rm -rf /usr/src/python; 		find /usr/local -depth 		\( 			\( -type d -a \( -name test -o -name tests -o -name idle_test \) \) 			-o \( -type f -a \( -name '*.pyc' -o -name '*.pyo' -o -name 'libpython*.a' \) \) 		\) -exec rm -rf '{}' + 	; 		ldconfig; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -rt dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		export PYTHONDONTWRITEBYTECODE=1; 	python3 --version; 	pip3 --version # buildkit
# Sat, 19 Dec 2026 03:03:18 GMT
RUN set -eux; 	for src in idle3 pip3 pydoc3 python3 python3-config; do 		dst="$(echo "$src" | tr -d 3)"; 		[ -s "/usr/local/bin/$src" ]; 		[ ! -e "/usr/local/bin/$dst" ]; 		ln -svT "$src" "/usr/local/bin/$dst"; 	done # buildkit
# Sat, 19 Dec 2026 03:03:18 GMT
CMD ["python3"]
# Sat, 19 Dec 2026 04:23:40 GMT
ENV HY_VERSION=1.3.1
# Sat, 19 Dec 2026 04:23:40 GMT
ENV HYRULE_VERSION=1.1.0
# Sat, 19 Dec 2026 04:23:40 GMT
RUN pip install --no-cache-dir "hy == $HY_VERSION" "hyrule == $HYRULE_VERSION" # buildkit
# Sat, 19 Dec 2026 04:23:40 GMT
CMD ["hy"]
```

-	Layers:
	-	`sha256:3d0dabce55fb6fcd7ffd88ac78361d9c054eb1f9df99ca2b138f247463822874`  
		Last Modified: Sat, 19 Dec 2026 01:14:59 GMT  
		Size: 28.1 MB (28096397 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:60a613fc50dec9c78b1d86fb0eb4d21d92d763819ab7a6dd642e3a7ff70d3a71`  
		Last Modified: Sat, 19 Dec 2026 03:03:30 GMT  
		Size: 1.2 MB (1232897 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2f3881c98fa87b2a92a801ef8a3866401b5282d7ac92069703f833b7f0682266`  
		Last Modified: Sat, 19 Dec 2026 03:03:31 GMT  
		Size: 12.3 MB (12304422 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2946c45230a8def13e68ea450d30ed10c98372e2f20fcb09d7d2ba2b9f81f522`  
		Last Modified: Sat, 19 Dec 2026 03:03:30 GMT  
		Size: 250.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c3ed44a1680393f8e7235fd8bd292e21f363c52228d3e713a6c078838d16b7fc`  
		Last Modified: Sat, 19 Dec 2026 04:23:52 GMT  
		Size: 5.8 MB (5837158 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hylang:1-python3.14-trixie` - unknown; unknown

```console
$ docker pull hylang@sha256:9643788896fe1174a3cd15c50cc45ca58a3bf7fad56cacdb77b341a591969d3c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.2 MB (2201568 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:02556cc2a5d12cc94f8d07af1a7161079244d9595be35aa1a590a100806293b4`

```dockerfile
```

-	Layers:
	-	`sha256:845e7c45c8a1f0567c7efa93436a118d0aa26b805c6b7943369f94b330be491b`  
		Last Modified: Sat, 19 Dec 2026 04:23:52 GMT  
		Size: 2.2 MB (2192187 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c800034e1071a4bc66af3baa218c619f700021a769c8f31fd743e23e4ea1f576`  
		Last Modified: Sat, 19 Dec 2026 04:23:52 GMT  
		Size: 9.4 KB (9381 bytes)  
		MIME: application/vnd.in-toto+json

### `hylang:1-python3.14-trixie` - linux; arm variant v7

```console
$ docker pull hylang@sha256:c694dbab61045e85a26a6366cd2ee804e4c38a031179fd32d21c0cb5da651f8a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **45.4 MB (45379795 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:54638cd867a1f44eb22121b23043bfe543071de3fb06a653ca23790171cd9ddb`
-	Default Command: `["hy"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'armhf' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:35:11 GMT
ENV PATH=/usr/local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:35:11 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 03:35:11 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		netbase 		tzdata 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 03:35:11 GMT
ENV PYTHON_VERSION=3.14.11
# Sat, 19 Dec 2026 03:35:11 GMT
ENV PYTHON_SHA256=700b6544c39dab58dcde2d9358e77a3408995aa1bf9fa6eb51105432fe4e6335
# Sat, 19 Dec 2026 03:46:55 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		dpkg-dev 		g++ 		gcc 		gnupg 		libbluetooth-dev 		libbz2-dev 		libc6-dev 		libdb-dev 		libffi-dev 		libgdbm-dev 		liblzma-dev 		libncursesw5-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libzstd-dev 		make 		tk-dev 		uuid-dev 		wget 		xz-utils 		zlib1g-dev 	; 		wget -O python.tar.xz "https://www.python.org/ftp/python/${PYTHON_VERSION%%[a-z]*}/Python-$PYTHON_VERSION.tar.xz"; 	echo "$PYTHON_SHA256 *python.tar.xz" | sha256sum -c -; 	mkdir -p /usr/src/python; 	tar --extract --directory /usr/src/python --strip-components=1 --file python.tar.xz; 	rm python.tar.xz; 		cd /usr/src/python; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-loadable-sqlite-extensions 		--enable-optimizations 		--enable-option-checking=fatal 		--enable-shared 		$(test "${gnuArch%%-*}" != 'riscv64' && echo '--with-lto') 		--with-ensurepip 	; 	nproc="$(nproc)"; 	EXTRA_CFLAGS="$(dpkg-buildflags --get CFLAGS)"; 	LDFLAGS="$(dpkg-buildflags --get LDFLAGS)"; 	LDFLAGS="${LDFLAGS:-} -Wl,--strip-all"; 	arch="$(dpkg --print-architecture)"; arch="${arch##*-}"; 	case "$arch" in 		amd64|arm64) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer -mno-omit-leaf-frame-pointer"; 			;; 		i386) 			;; 		*) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer"; 			;; 	esac; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-}" 	; 	rm python; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-} -Wl,-rpath='\$\$ORIGIN/../lib'" 		python 	; 	make install; 		cd /; 	rm -rf /usr/src/python; 		find /usr/local -depth 		\( 			\( -type d -a \( -name test -o -name tests -o -name idle_test \) \) 			-o \( -type f -a \( -name '*.pyc' -o -name '*.pyo' -o -name 'libpython*.a' \) \) 		\) -exec rm -rf '{}' + 	; 		ldconfig; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -rt dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		export PYTHONDONTWRITEBYTECODE=1; 	python3 --version; 	pip3 --version # buildkit
# Sat, 19 Dec 2026 03:46:55 GMT
RUN set -eux; 	for src in idle3 pip3 pydoc3 python3 python3-config; do 		dst="$(echo "$src" | tr -d 3)"; 		[ -s "/usr/local/bin/$src" ]; 		[ ! -e "/usr/local/bin/$dst" ]; 		ln -svT "$src" "/usr/local/bin/$dst"; 	done # buildkit
# Sat, 19 Dec 2026 03:46:55 GMT
CMD ["python3"]
# Sat, 19 Dec 2026 04:49:14 GMT
ENV HY_VERSION=1.3.1
# Sat, 19 Dec 2026 04:49:14 GMT
ENV HYRULE_VERSION=1.1.0
# Sat, 19 Dec 2026 04:49:14 GMT
RUN pip install --no-cache-dir "hy == $HY_VERSION" "hyrule == $HYRULE_VERSION" # buildkit
# Sat, 19 Dec 2026 04:49:14 GMT
CMD ["hy"]
```

-	Layers:
	-	`sha256:67ddc0e63a62f9370b2107407107cd4b1bc90be9db4d27a74cd0283f1beac1d2`  
		Last Modified: Sat, 19 Dec 2026 01:15:40 GMT  
		Size: 26.3 MB (26348740 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:12a6b2d470f16cb90a7581d58b79d8e5041a31eedccc40c2d9d2b487f94860e6`  
		Last Modified: Sat, 19 Dec 2026 03:47:08 GMT  
		Size: 1.2 MB (1205582 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ea2eec27816cc3fb9406722074c269927223d231f9705ab0290df05e6444269c`  
		Last Modified: Sat, 19 Dec 2026 03:47:08 GMT  
		Size: 12.0 MB (11988034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:045fe76ea3b2dfa1f3e38f8d2c63d3e7dd5b6cd18fc2b8f75cdc1659707f828d`  
		Last Modified: Sat, 19 Dec 2026 03:47:08 GMT  
		Size: 249.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8c96242a0f115e4d3ed77b44132a4b4219667c8f65c39e7f1cd58c765e8e6fe1`  
		Last Modified: Sat, 19 Dec 2026 04:49:27 GMT  
		Size: 5.8 MB (5837190 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hylang:1-python3.14-trixie` - unknown; unknown

```console
$ docker pull hylang@sha256:0e8d10e851cbcef719e413323fe45a2aeccc36078980fdabb546294abb8af016
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.2 MB (2198560 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:965781239ee8de284465b95aabd0f0e9e204c1ce39ceb92fed515f4c85c5bad8`

```dockerfile
```

-	Layers:
	-	`sha256:c6759e4398ca3edf009f1de844c4aa605518df5d8142796bdafc0e2063272a93`  
		Last Modified: Sat, 19 Dec 2026 04:49:27 GMT  
		Size: 2.2 MB (2189179 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a2f6e0ed7a1a01b5747dcb2828b184f68138e5dbd5276207d33d936fde8a4489`  
		Last Modified: Sat, 19 Dec 2026 04:49:27 GMT  
		Size: 9.4 KB (9381 bytes)  
		MIME: application/vnd.in-toto+json

### `hylang:1-python3.14-trixie` - linux; arm64 variant v8

```console
$ docker pull hylang@sha256:6aef8ddb9febd738c2ca9d6588c65959a8e14e3fec3c19144de01b8a94631fdd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **49.9 MB (49895460 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:629bc842753a3a080130137d13d55d407fea23b83f42c8f2ee01d26636325f82`
-	Default Command: `["hy"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:00:46 GMT
ENV PATH=/usr/local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:00:46 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 03:00:46 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		netbase 		tzdata 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 03:00:46 GMT
ENV PYTHON_VERSION=3.14.11
# Sat, 19 Dec 2026 03:00:46 GMT
ENV PYTHON_SHA256=700b6544c39dab58dcde2d9358e77a3408995aa1bf9fa6eb51105432fe4e6335
# Sat, 19 Dec 2026 03:08:28 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		dpkg-dev 		g++ 		gcc 		gnupg 		libbluetooth-dev 		libbz2-dev 		libc6-dev 		libdb-dev 		libffi-dev 		libgdbm-dev 		liblzma-dev 		libncursesw5-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libzstd-dev 		make 		tk-dev 		uuid-dev 		wget 		xz-utils 		zlib1g-dev 	; 		wget -O python.tar.xz "https://www.python.org/ftp/python/${PYTHON_VERSION%%[a-z]*}/Python-$PYTHON_VERSION.tar.xz"; 	echo "$PYTHON_SHA256 *python.tar.xz" | sha256sum -c -; 	mkdir -p /usr/src/python; 	tar --extract --directory /usr/src/python --strip-components=1 --file python.tar.xz; 	rm python.tar.xz; 		cd /usr/src/python; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-loadable-sqlite-extensions 		--enable-optimizations 		--enable-option-checking=fatal 		--enable-shared 		$(test "${gnuArch%%-*}" != 'riscv64' && echo '--with-lto') 		--with-ensurepip 	; 	nproc="$(nproc)"; 	EXTRA_CFLAGS="$(dpkg-buildflags --get CFLAGS)"; 	LDFLAGS="$(dpkg-buildflags --get LDFLAGS)"; 	LDFLAGS="${LDFLAGS:-} -Wl,--strip-all"; 	arch="$(dpkg --print-architecture)"; arch="${arch##*-}"; 	case "$arch" in 		amd64|arm64) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer -mno-omit-leaf-frame-pointer"; 			;; 		i386) 			;; 		*) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer"; 			;; 	esac; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-}" 	; 	rm python; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-} -Wl,-rpath='\$\$ORIGIN/../lib'" 		python 	; 	make install; 		cd /; 	rm -rf /usr/src/python; 		find /usr/local -depth 		\( 			\( -type d -a \( -name test -o -name tests -o -name idle_test \) \) 			-o \( -type f -a \( -name '*.pyc' -o -name '*.pyo' -o -name 'libpython*.a' \) \) 		\) -exec rm -rf '{}' + 	; 		ldconfig; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -rt dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		export PYTHONDONTWRITEBYTECODE=1; 	python3 --version; 	pip3 --version # buildkit
# Sat, 19 Dec 2026 03:08:28 GMT
RUN set -eux; 	for src in idle3 pip3 pydoc3 python3 python3-config; do 		dst="$(echo "$src" | tr -d 3)"; 		[ -s "/usr/local/bin/$src" ]; 		[ ! -e "/usr/local/bin/$dst" ]; 		ln -svT "$src" "/usr/local/bin/$dst"; 	done # buildkit
# Sat, 19 Dec 2026 03:08:28 GMT
CMD ["python3"]
# Sat, 19 Dec 2026 03:59:05 GMT
ENV HY_VERSION=1.3.1
# Sat, 19 Dec 2026 03:59:05 GMT
ENV HYRULE_VERSION=1.1.0
# Sat, 19 Dec 2026 03:59:05 GMT
RUN pip install --no-cache-dir "hy == $HY_VERSION" "hyrule == $HYRULE_VERSION" # buildkit
# Sat, 19 Dec 2026 03:59:05 GMT
CMD ["hy"]
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c7c16d3ef33b3cb0c930934eafb896736e93e772348aa1bb8e2a92f35bcddc3a`  
		Last Modified: Sat, 19 Dec 2026 03:08:41 GMT  
		Size: 1.2 MB (1231348 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6cb7ad5146588cc35e78489f7641af38d204793f0934a031ba1df627f5307bca`  
		Last Modified: Sat, 19 Dec 2026 03:08:41 GMT  
		Size: 12.5 MB (12542550 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0ae2d03beb7340f68a2bd1df5aa2fe05ab966f74e46d33d462c4dffc1824dd48`  
		Last Modified: Sat, 19 Dec 2026 03:08:40 GMT  
		Size: 250.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6166c47661a9f047539fc27d0197af961215792639bccfc9f1ff6fe5e2b20efc`  
		Last Modified: Sat, 19 Dec 2026 03:59:18 GMT  
		Size: 5.8 MB (5837021 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hylang:1-python3.14-trixie` - unknown; unknown

```console
$ docker pull hylang@sha256:8bba8c6814f679e1a822a18c4ed0fdb307a17b6db27b19a7205fd104c703d2d5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.2 MB (2197480 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:423faa6233d609e13c493e0931c917cb61485893ff00ba2c1326ec3452b09852`

```dockerfile
```

-	Layers:
	-	`sha256:b843418b0538fb9c42a8d25303c6b6c05d71ca93c07b8b43ffc0d138fdc0e904`  
		Last Modified: Sat, 19 Dec 2026 03:59:18 GMT  
		Size: 2.2 MB (2188059 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:41d397e8a487f58bb185c84ad001cb9972b2549caa2bdda207319b63716137c6`  
		Last Modified: Sat, 19 Dec 2026 03:59:18 GMT  
		Size: 9.4 KB (9421 bytes)  
		MIME: application/vnd.in-toto+json

### `hylang:1-python3.14-trixie` - linux; 386

```console
$ docker pull hylang@sha256:f833d936d1b2a6539f78f2a3a228de563c2f1d7264cdab501aff25565f895b47
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **51.3 MB (51305428 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5b9258c1de3a755d480dd3876bf558f0f732330904cc0740533eec8b4adddf37`
-	Default Command: `["hy"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:50:08 GMT
ENV PATH=/usr/local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:50:08 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:50:08 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		netbase 		tzdata 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 02:50:08 GMT
ENV PYTHON_VERSION=3.14.11
# Sat, 19 Dec 2026 02:50:08 GMT
ENV PYTHON_SHA256=700b6544c39dab58dcde2d9358e77a3408995aa1bf9fa6eb51105432fe4e6335
# Sat, 19 Dec 2026 03:10:26 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		dpkg-dev 		g++ 		gcc 		gnupg 		libbluetooth-dev 		libbz2-dev 		libc6-dev 		libdb-dev 		libffi-dev 		libgdbm-dev 		liblzma-dev 		libncursesw5-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libzstd-dev 		make 		tk-dev 		uuid-dev 		wget 		xz-utils 		zlib1g-dev 	; 		wget -O python.tar.xz "https://www.python.org/ftp/python/${PYTHON_VERSION%%[a-z]*}/Python-$PYTHON_VERSION.tar.xz"; 	echo "$PYTHON_SHA256 *python.tar.xz" | sha256sum -c -; 	mkdir -p /usr/src/python; 	tar --extract --directory /usr/src/python --strip-components=1 --file python.tar.xz; 	rm python.tar.xz; 		cd /usr/src/python; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-loadable-sqlite-extensions 		--enable-optimizations 		--enable-option-checking=fatal 		--enable-shared 		$(test "${gnuArch%%-*}" != 'riscv64' && echo '--with-lto') 		--with-ensurepip 	; 	nproc="$(nproc)"; 	EXTRA_CFLAGS="$(dpkg-buildflags --get CFLAGS)"; 	LDFLAGS="$(dpkg-buildflags --get LDFLAGS)"; 	LDFLAGS="${LDFLAGS:-} -Wl,--strip-all"; 	arch="$(dpkg --print-architecture)"; arch="${arch##*-}"; 	case "$arch" in 		amd64|arm64) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer -mno-omit-leaf-frame-pointer"; 			;; 		i386) 			;; 		*) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer"; 			;; 	esac; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-}" 	; 	rm python; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-} -Wl,-rpath='\$\$ORIGIN/../lib'" 		python 	; 	make install; 		cd /; 	rm -rf /usr/src/python; 		find /usr/local -depth 		\( 			\( -type d -a \( -name test -o -name tests -o -name idle_test \) \) 			-o \( -type f -a \( -name '*.pyc' -o -name '*.pyo' -o -name 'libpython*.a' \) \) 		\) -exec rm -rf '{}' + 	; 		ldconfig; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -rt dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		export PYTHONDONTWRITEBYTECODE=1; 	python3 --version; 	pip3 --version # buildkit
# Sat, 19 Dec 2026 03:10:26 GMT
RUN set -eux; 	for src in idle3 pip3 pydoc3 python3 python3-config; do 		dst="$(echo "$src" | tr -d 3)"; 		[ -s "/usr/local/bin/$src" ]; 		[ ! -e "/usr/local/bin/$dst" ]; 		ln -svT "$src" "/usr/local/bin/$dst"; 	done # buildkit
# Sat, 19 Dec 2026 03:10:26 GMT
CMD ["python3"]
# Sat, 19 Dec 2026 03:42:51 GMT
ENV HY_VERSION=1.3.1
# Sat, 19 Dec 2026 03:42:51 GMT
ENV HYRULE_VERSION=1.1.0
# Sat, 19 Dec 2026 03:42:51 GMT
RUN pip install --no-cache-dir "hy == $HY_VERSION" "hyrule == $HYRULE_VERSION" # buildkit
# Sat, 19 Dec 2026 03:42:51 GMT
CMD ["hy"]
```

-	Layers:
	-	`sha256:fa3b425bceec8c30f26c22d8a5db7c56ee56338a3482a586601cac5c53df26c6`  
		Last Modified: Sat, 19 Dec 2026 01:16:48 GMT  
		Size: 31.4 MB (31445065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ca7a8df532f6a74c1511eb1a846143660a0060034f6ee1295a99d953bec6df92`  
		Last Modified: Sat, 19 Dec 2026 03:10:38 GMT  
		Size: 1.3 MB (1254741 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:539dbafe340890098676cd2e01a4290e0281635d70911ac47e7d75d9834b1d47`  
		Last Modified: Sat, 19 Dec 2026 03:10:38 GMT  
		Size: 12.8 MB (12768162 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:df9e8183fd498a28b1d73a0f208ab3637d711ecd1b6b0794e197def49ae99e10`  
		Last Modified: Sat, 19 Dec 2026 03:10:38 GMT  
		Size: 248.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:21fc0f1bbb3337df606c53b4cecafcc351a1185df409e6f4a45b55772a36ff31`  
		Last Modified: Sat, 19 Dec 2026 03:43:02 GMT  
		Size: 5.8 MB (5837212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hylang:1-python3.14-trixie` - unknown; unknown

```console
$ docker pull hylang@sha256:bf9b1c832a7074e7b033a0202a193c206661c4f57c29295217fd20ac4c97338d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.2 MB (2194018 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:02c4c285b781c32b033151494ca08f30dc36d46db5d1380bbbb76257f5bf6e5f`

```dockerfile
```

-	Layers:
	-	`sha256:158bc4d5b0e039285d2632af66a97ee28a46b426e2f53c334b247409323412c5`  
		Last Modified: Sat, 19 Dec 2026 03:43:02 GMT  
		Size: 2.2 MB (2184801 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:801a0ce82ea6f4cfd9e16b7657b2cd70f48aaa3ba4d5afa423ef405c13954738`  
		Last Modified: Sat, 19 Dec 2026 03:43:02 GMT  
		Size: 9.2 KB (9217 bytes)  
		MIME: application/vnd.in-toto+json

### `hylang:1-python3.14-trixie` - linux; ppc64le

```console
$ docker pull hylang@sha256:4ae83463d2bd745fcf9bab9fdf3894a55603d935392e8b0a46382974f13fca1b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **53.9 MB (53892345 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d1f6bcd8d56d66fdebd65933df57d7e84ab2f03b10902dcd2dfba5b2ebf59712`
-	Default Command: `["hy"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'ppc64el' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 06:30:53 GMT
ENV PATH=/usr/local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 06:30:53 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 06:30:53 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		netbase 		tzdata 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 06:30:53 GMT
ENV PYTHON_VERSION=3.14.11
# Sat, 19 Dec 2026 06:30:53 GMT
ENV PYTHON_SHA256=700b6544c39dab58dcde2d9358e77a3408995aa1bf9fa6eb51105432fe4e6335
# Sat, 19 Dec 2026 07:28:30 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		dpkg-dev 		g++ 		gcc 		gnupg 		libbluetooth-dev 		libbz2-dev 		libc6-dev 		libdb-dev 		libffi-dev 		libgdbm-dev 		liblzma-dev 		libncursesw5-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libzstd-dev 		make 		tk-dev 		uuid-dev 		wget 		xz-utils 		zlib1g-dev 	; 		wget -O python.tar.xz "https://www.python.org/ftp/python/${PYTHON_VERSION%%[a-z]*}/Python-$PYTHON_VERSION.tar.xz"; 	echo "$PYTHON_SHA256 *python.tar.xz" | sha256sum -c -; 	mkdir -p /usr/src/python; 	tar --extract --directory /usr/src/python --strip-components=1 --file python.tar.xz; 	rm python.tar.xz; 		cd /usr/src/python; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-loadable-sqlite-extensions 		--enable-optimizations 		--enable-option-checking=fatal 		--enable-shared 		$(test "${gnuArch%%-*}" != 'riscv64' && echo '--with-lto') 		--with-ensurepip 	; 	nproc="$(nproc)"; 	EXTRA_CFLAGS="$(dpkg-buildflags --get CFLAGS)"; 	LDFLAGS="$(dpkg-buildflags --get LDFLAGS)"; 	LDFLAGS="${LDFLAGS:-} -Wl,--strip-all"; 	arch="$(dpkg --print-architecture)"; arch="${arch##*-}"; 	case "$arch" in 		amd64|arm64) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer -mno-omit-leaf-frame-pointer"; 			;; 		i386) 			;; 		*) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer"; 			;; 	esac; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-}" 	; 	rm python; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-} -Wl,-rpath='\$\$ORIGIN/../lib'" 		python 	; 	make install; 		cd /; 	rm -rf /usr/src/python; 		find /usr/local -depth 		\( 			\( -type d -a \( -name test -o -name tests -o -name idle_test \) \) 			-o \( -type f -a \( -name '*.pyc' -o -name '*.pyo' -o -name 'libpython*.a' \) \) 		\) -exec rm -rf '{}' + 	; 		ldconfig; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -rt dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		export PYTHONDONTWRITEBYTECODE=1; 	python3 --version; 	pip3 --version # buildkit
# Sat, 19 Dec 2026 07:28:32 GMT
RUN set -eux; 	for src in idle3 pip3 pydoc3 python3 python3-config; do 		dst="$(echo "$src" | tr -d 3)"; 		[ -s "/usr/local/bin/$src" ]; 		[ ! -e "/usr/local/bin/$dst" ]; 		ln -svT "$src" "/usr/local/bin/$dst"; 	done # buildkit
# Sat, 19 Dec 2026 07:28:32 GMT
CMD ["python3"]
# Sat, 19 Dec 2026 14:27:06 GMT
ENV HY_VERSION=1.3.1
# Sat, 19 Dec 2026 14:27:06 GMT
ENV HYRULE_VERSION=1.1.0
# Sat, 19 Dec 2026 14:27:06 GMT
RUN pip install --no-cache-dir "hy == $HY_VERSION" "hyrule == $HYRULE_VERSION" # buildkit
# Sat, 19 Dec 2026 14:27:06 GMT
CMD ["hy"]
```

-	Layers:
	-	`sha256:a00ffc9f1441bd3e97b65fb4fe3c14a6963af981adf5b5b920791a131eb2384a`  
		Last Modified: Sat, 19 Dec 2026 01:18:24 GMT  
		Size: 33.7 MB (33738339 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:97dfbd211da34f6f7e49d3bf2b529b3884a0d00c1e3286e4870bdb7c7315d17a`  
		Last Modified: Sat, 19 Dec 2026 06:54:48 GMT  
		Size: 1.3 MB (1278580 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c0af81f59d7b2e088fd135914552fbd7cd9343f5b7fad2bb08797a9ae8d1da4b`  
		Last Modified: Sat, 19 Dec 2026 07:28:57 GMT  
		Size: 13.0 MB (13037876 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:203a65585b7d731d24977cf546b0b2db56f754c7a7170af75a6885ec275ebaf6`  
		Last Modified: Sat, 19 Dec 2026 07:28:57 GMT  
		Size: 249.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:03e3f36af8c034401a8307420a44000d1773a8789005a0dff713b6025b232747`  
		Last Modified: Sat, 19 Dec 2026 14:27:33 GMT  
		Size: 5.8 MB (5837301 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hylang:1-python3.14-trixie` - unknown; unknown

```console
$ docker pull hylang@sha256:7ed303c2b0d4ff6319ed7df1b1e7783e1bbdd0162282da283d1dbe5637664e49
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.2 MB (2200823 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5ee4dfabab3a05f1375ec8818bfe36e754fe05e2e23c4834b5e90d67c3d83856`

```dockerfile
```

-	Layers:
	-	`sha256:cd94f47fd4788e38f6d1be87dc6ddde3f6712fa7843cdc9d9a70cd64587b3e2b`  
		Last Modified: Sat, 19 Dec 2026 14:27:33 GMT  
		Size: 2.2 MB (2191486 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b15209f9727e02972b56b90cc4579d2413a63d7addc486d2d7993cb4c2531e86`  
		Last Modified: Sat, 19 Dec 2026 14:27:32 GMT  
		Size: 9.3 KB (9337 bytes)  
		MIME: application/vnd.in-toto+json

### `hylang:1-python3.14-trixie` - linux; riscv64

```console
$ docker pull hylang@sha256:673fbe197736f76367ff1ce10794ca7b4ff8a72e3da09166df43202cc345205e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **48.1 MB (48119360 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:796a6dd8449483189671f5d07fb832f9e8ccfaadef59175db4306672c5e867fd`
-	Default Command: `["hy"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'riscv64' out/ 'trixie' '@1797552000'
# Wed, 23 Dec 2026 07:30:54 GMT
ENV PATH=/usr/local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 23 Dec 2026 07:30:54 GMT
ENV LANG=C.UTF-8
# Wed, 23 Dec 2026 07:30:54 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		netbase 		tzdata 	; 	apt-get dist-clean # buildkit
# Wed, 23 Dec 2026 07:30:54 GMT
ENV PYTHON_VERSION=3.14.11
# Wed, 23 Dec 2026 07:30:54 GMT
ENV PYTHON_SHA256=700b6544c39dab58dcde2d9358e77a3408995aa1bf9fa6eb51105432fe4e6335
# Wed, 23 Dec 2026 12:53:38 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		dpkg-dev 		g++ 		gcc 		gnupg 		libbluetooth-dev 		libbz2-dev 		libc6-dev 		libdb-dev 		libffi-dev 		libgdbm-dev 		liblzma-dev 		libncursesw5-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libzstd-dev 		make 		tk-dev 		uuid-dev 		wget 		xz-utils 		zlib1g-dev 	; 		wget -O python.tar.xz "https://www.python.org/ftp/python/${PYTHON_VERSION%%[a-z]*}/Python-$PYTHON_VERSION.tar.xz"; 	echo "$PYTHON_SHA256 *python.tar.xz" | sha256sum -c -; 	mkdir -p /usr/src/python; 	tar --extract --directory /usr/src/python --strip-components=1 --file python.tar.xz; 	rm python.tar.xz; 		cd /usr/src/python; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-loadable-sqlite-extensions 		--enable-optimizations 		--enable-option-checking=fatal 		--enable-shared 		$(test "${gnuArch%%-*}" != 'riscv64' && echo '--with-lto') 		--with-ensurepip 	; 	nproc="$(nproc)"; 	EXTRA_CFLAGS="$(dpkg-buildflags --get CFLAGS)"; 	LDFLAGS="$(dpkg-buildflags --get LDFLAGS)"; 	LDFLAGS="${LDFLAGS:-} -Wl,--strip-all"; 	arch="$(dpkg --print-architecture)"; arch="${arch##*-}"; 	case "$arch" in 		amd64|arm64) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer -mno-omit-leaf-frame-pointer"; 			;; 		i386) 			;; 		*) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer"; 			;; 	esac; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-}" 	; 	rm python; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-} -Wl,-rpath='\$\$ORIGIN/../lib'" 		python 	; 	make install; 		cd /; 	rm -rf /usr/src/python; 		find /usr/local -depth 		\( 			\( -type d -a \( -name test -o -name tests -o -name idle_test \) \) 			-o \( -type f -a \( -name '*.pyc' -o -name '*.pyo' -o -name 'libpython*.a' \) \) 		\) -exec rm -rf '{}' + 	; 		ldconfig; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -rt dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		export PYTHONDONTWRITEBYTECODE=1; 	python3 --version; 	pip3 --version # buildkit
# Wed, 23 Dec 2026 12:53:38 GMT
RUN set -eux; 	for src in idle3 pip3 pydoc3 python3 python3-config; do 		dst="$(echo "$src" | tr -d 3)"; 		[ -s "/usr/local/bin/$src" ]; 		[ ! -e "/usr/local/bin/$dst" ]; 		ln -svT "$src" "/usr/local/bin/$dst"; 	done # buildkit
# Wed, 23 Dec 2026 12:53:38 GMT
CMD ["python3"]
# Sat, 26 Dec 2026 03:36:49 GMT
ENV HY_VERSION=1.3.1
# Sat, 26 Dec 2026 03:36:49 GMT
ENV HYRULE_VERSION=1.1.0
# Sat, 26 Dec 2026 03:36:49 GMT
RUN pip install --no-cache-dir "hy == $HY_VERSION" "hyrule == $HYRULE_VERSION" # buildkit
# Sat, 26 Dec 2026 03:36:49 GMT
CMD ["hy"]
```

-	Layers:
	-	`sha256:362dad510b7f6181c39890e4ed5b0d8bd028eb7bcd74c82a1c9cbf8aa5d964e7`  
		Last Modified: Sun, 20 Dec 2026 19:07:14 GMT  
		Size: 28.4 MB (28421088 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6ecdc120952868c9b5dea320d2b3c429cb6ce75525bff35cb37c80c7ad3a1396`  
		Last Modified: Wed, 23 Dec 2026 09:16:42 GMT  
		Size: 1.2 MB (1217518 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:22bc76618dfdc9dd5a37954bf9ee814125fab387124ec553a15c5b84e1330b8f`  
		Last Modified: Wed, 23 Dec 2026 12:56:07 GMT  
		Size: 12.6 MB (12642679 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e0cbdc5d9b9dc833add2b9e2cfb196821b599ff44269ff2e50b4ac643d4d6286`  
		Last Modified: Wed, 23 Dec 2026 12:56:05 GMT  
		Size: 250.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c31c9c6cfd0a4883bbcea7098500db68bb5f6819a76443a3d4b01ae8f355651c`  
		Last Modified: Sat, 26 Dec 2026 03:39:35 GMT  
		Size: 5.8 MB (5837825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hylang:1-python3.14-trixie` - unknown; unknown

```console
$ docker pull hylang@sha256:ff7e1aa96f4b3c7d4dde6abc04db888bdfb8c453f384ed158d0dcc8a6a1f88fc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.2 MB (2191450 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3afb069bf48d19666bf9899206e0944d26a7c370627e7a47d8371f29951127d3`

```dockerfile
```

-	Layers:
	-	`sha256:57fedf63ded903a5f0fc03836d153233f1a3137807854f806e8046f19a3d2d3e`  
		Last Modified: Sat, 26 Dec 2026 03:39:34 GMT  
		Size: 2.2 MB (2182114 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e5da6b16499bc9c17d874a28d87a0bc6f72de3bc26ab90ff25da28578705d595`  
		Last Modified: Sat, 26 Dec 2026 03:39:34 GMT  
		Size: 9.3 KB (9336 bytes)  
		MIME: application/vnd.in-toto+json

### `hylang:1-python3.14-trixie` - linux; s390x

```console
$ docker pull hylang@sha256:3b5df6d353833802ff63a7470dd3f14c0dbd92ea3d07d319f0dd648ef7f859b7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **49.8 MB (49768283 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f9539235708a6681895d77dbce11a30afb242276dbd48cb79df8531a2036545c`
-	Default Command: `["hy"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 's390x' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 03:50:47 GMT
ENV PATH=/usr/local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 03:50:47 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 03:50:47 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		netbase 		tzdata 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 03:50:47 GMT
ENV PYTHON_VERSION=3.14.11
# Sat, 19 Dec 2026 03:50:47 GMT
ENV PYTHON_SHA256=700b6544c39dab58dcde2d9358e77a3408995aa1bf9fa6eb51105432fe4e6335
# Sat, 19 Dec 2026 03:58:30 GMT
RUN set -eux; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		dpkg-dev 		g++ 		gcc 		gnupg 		libbluetooth-dev 		libbz2-dev 		libc6-dev 		libdb-dev 		libffi-dev 		libgdbm-dev 		liblzma-dev 		libncursesw5-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libzstd-dev 		make 		tk-dev 		uuid-dev 		wget 		xz-utils 		zlib1g-dev 	; 		wget -O python.tar.xz "https://www.python.org/ftp/python/${PYTHON_VERSION%%[a-z]*}/Python-$PYTHON_VERSION.tar.xz"; 	echo "$PYTHON_SHA256 *python.tar.xz" | sha256sum -c -; 	mkdir -p /usr/src/python; 	tar --extract --directory /usr/src/python --strip-components=1 --file python.tar.xz; 	rm python.tar.xz; 		cd /usr/src/python; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-loadable-sqlite-extensions 		--enable-optimizations 		--enable-option-checking=fatal 		--enable-shared 		$(test "${gnuArch%%-*}" != 'riscv64' && echo '--with-lto') 		--with-ensurepip 	; 	nproc="$(nproc)"; 	EXTRA_CFLAGS="$(dpkg-buildflags --get CFLAGS)"; 	LDFLAGS="$(dpkg-buildflags --get LDFLAGS)"; 	LDFLAGS="${LDFLAGS:-} -Wl,--strip-all"; 	arch="$(dpkg --print-architecture)"; arch="${arch##*-}"; 	case "$arch" in 		amd64|arm64) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer -mno-omit-leaf-frame-pointer"; 			;; 		i386) 			;; 		*) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer"; 			;; 	esac; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-}" 	; 	rm python; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-} -Wl,-rpath='\$\$ORIGIN/../lib'" 		python 	; 	make install; 		cd /; 	rm -rf /usr/src/python; 		find /usr/local -depth 		\( 			\( -type d -a \( -name test -o -name tests -o -name idle_test \) \) 			-o \( -type f -a \( -name '*.pyc' -o -name '*.pyo' -o -name 'libpython*.a' \) \) 		\) -exec rm -rf '{}' + 	; 		ldconfig; 		apt-mark auto '.*' > /dev/null; 	apt-mark manual $savedAptMark; 	find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec ldd '{}' ';' 		| awk '/=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -rt dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	apt-get dist-clean; 		export PYTHONDONTWRITEBYTECODE=1; 	python3 --version; 	pip3 --version # buildkit
# Sat, 19 Dec 2026 03:58:31 GMT
RUN set -eux; 	for src in idle3 pip3 pydoc3 python3 python3-config; do 		dst="$(echo "$src" | tr -d 3)"; 		[ -s "/usr/local/bin/$src" ]; 		[ ! -e "/usr/local/bin/$dst" ]; 		ln -svT "$src" "/usr/local/bin/$dst"; 	done # buildkit
# Sat, 19 Dec 2026 03:58:31 GMT
CMD ["python3"]
# Sat, 19 Dec 2026 05:02:53 GMT
ENV HY_VERSION=1.3.1
# Sat, 19 Dec 2026 05:02:53 GMT
ENV HYRULE_VERSION=1.1.0
# Sat, 19 Dec 2026 05:02:53 GMT
RUN pip install --no-cache-dir "hy == $HY_VERSION" "hyrule == $HYRULE_VERSION" # buildkit
# Sat, 19 Dec 2026 05:02:53 GMT
CMD ["hy"]
```

-	Layers:
	-	`sha256:f125d8b13baf3a55a16153639c3289f9c3c054b56d62c9ffad887c39f55b6ce5`  
		Last Modified: Sat, 19 Dec 2026 01:16:26 GMT  
		Size: 30.0 MB (29994235 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:44db162fd66262153d32e9d0125ea641dd74352154ea908ad5bd0e4aaf6e662f`  
		Last Modified: Sat, 19 Dec 2026 03:58:49 GMT  
		Size: 1.3 MB (1262315 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:11ddb4d66050328cf93943a122d90a841c47e86cf0c69f55a37fdfa45808cfa3`  
		Last Modified: Sat, 19 Dec 2026 03:58:49 GMT  
		Size: 12.7 MB (12674501 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0fc7b91dc91e33dc69d98f7f15f1b74be9c8e3b81db2dcfa337c2d37a33eef2e`  
		Last Modified: Sat, 19 Dec 2026 03:58:49 GMT  
		Size: 249.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7c42e6f391b5a474af0cbd357359e06d549d316b1bbb2b0046d78552f20b4673`  
		Last Modified: Sat, 19 Dec 2026 05:03:12 GMT  
		Size: 5.8 MB (5836983 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hylang:1-python3.14-trixie` - unknown; unknown

```console
$ docker pull hylang@sha256:7bbb3440f3967d25e51d897a50eb568cf0d4e53c7e6ce368bb9d63d6ff39ad3c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.2 MB (2198433 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cce7b69883838f5a9981884d3833331a5a328a11b469a85040faf4eae40c36c9`

```dockerfile
```

-	Layers:
	-	`sha256:c25fe7626ec19f9aa8e897d12db25382a653208e5a6175d53318daf57ca54c36`  
		Last Modified: Sat, 19 Dec 2026 05:03:12 GMT  
		Size: 2.2 MB (2189164 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f03276587024bd5a5777e3343f1793afa70aeb78c90b6c3f681d621c30f30b40`  
		Last Modified: Sat, 19 Dec 2026 05:03:12 GMT  
		Size: 9.3 KB (9269 bytes)  
		MIME: application/vnd.in-toto+json
