## `hylang:1-python3.15-alpine`

```console
$ docker pull hylang@sha256:d52c5dd3ad28d621a217fed8bc49a9bc34e3bd9278044e0637306abdccf1ecdb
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

### `hylang:1-python3.15-alpine` - linux; amd64

```console
$ docker pull hylang@sha256:bda82adaa6ff34c89adb4d232742a97d556c4a2b93bb0575466d21fd338c7761
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **25.8 MB (25784286 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0fdec5f71b10f71321dffa2716a6248544627dcda817c7c4f8bfa54e8d3182e3`
-	Default Command: `["hy"]`

```dockerfile
# Fri, 04 Dec 2026 01:25:37 GMT
ADD alpine-minirootfs-3.25.0-x86_64.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:25:37 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 22:08:35 GMT
ENV PATH=/usr/local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 22:08:35 GMT
ENV LANG=C.UTF-8
# Tue, 08 Dec 2026 22:08:35 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		tzdata 	; # buildkit
# Tue, 08 Dec 2026 22:08:35 GMT
ENV PYTHON_VERSION=3.15.3
# Tue, 08 Dec 2026 22:08:35 GMT
ENV PYTHON_SHA256=56662f9aa410e0477977b21dcda5f81884e5e0083c915e7259d2f4ccde4fb1a8
# Tue, 08 Dec 2026 22:10:59 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bluez-dev 		bzip2-dev 		dpkg-dev dpkg 		findutils 		g++ 		gcc 		gdbm-dev 		gnupg 		libc-dev 		libffi-dev 		libnsl-dev 		libtirpc-dev 		linux-headers 		make 		mpdecimal-dev 		ncurses-dev 		openssl-dev 		pax-utils 		readline-dev 		sqlite-dev 		tar 		tcl-dev 		tk 		tk-dev 		util-linux-dev 		xz 		xz-dev 		zlib-dev 		zstd-dev 	; 		wget -O python.tar.xz "https://www.python.org/ftp/python/${PYTHON_VERSION%%[a-z]*}/Python-$PYTHON_VERSION.tar.xz"; 	echo "$PYTHON_SHA256 *python.tar.xz" | sha256sum -c -; 	mkdir -p /usr/src/python; 	tar --extract --directory /usr/src/python --strip-components=1 --file python.tar.xz; 	rm python.tar.xz; 		cd /usr/src/python; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-loadable-sqlite-extensions 		--enable-option-checking=fatal 		--enable-shared 		$(test "${gnuArch%%-*}" != 'riscv64' && echo '--with-lto') 		--with-ensurepip 	; 	nproc="$(nproc)"; 	EXTRA_CFLAGS="-DTHREAD_STACK_SIZE=0x100000"; 	LDFLAGS="${LDFLAGS:-} -Wl,--strip-all"; 	arch="$(apk --print-arch)"; 	case "$arch" in 		x86_64|aarch64) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer -mno-omit-leaf-frame-pointer"; 			;; 		x86) 			;; 		*) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer"; 			;; 	esac; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-}" 	; 	rm python; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-} -Wl,-rpath='\$\$ORIGIN/../lib'" 		python 	; 	make install; 		cd /; 	rm -rf /usr/src/python; 		find /usr/local -depth 		\( 			\( -type d -a \( -name test -o -name tests -o -name idle_test \) \) 			-o \( -type f -a \( -name '*.pyc' -o -name '*.pyo' -o -name 'libpython*.a' \) \) 		\) -exec rm -rf '{}' + 	; 		find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec scanelf --needed --nobanner --format '%n#p' '{}' ';' 		| tr ',' '\n' 		| sort -u 		| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 		| xargs -rt apk add --no-network --virtual .python-rundeps 	; 	apk del --no-network .build-deps; 		export PYTHONDONTWRITEBYTECODE=1; 	python3 --version; 	pip3 --version # buildkit
# Tue, 08 Dec 2026 22:10:59 GMT
RUN set -eux; 	for src in idle3 pip3 pydoc3 python3 python3-config; do 		dst="$(echo "$src" | tr -d 3)"; 		[ -s "/usr/local/bin/$src" ]; 		[ ! -e "/usr/local/bin/$dst" ]; 		ln -svT "$src" "/usr/local/bin/$dst"; 	done # buildkit
# Tue, 08 Dec 2026 22:10:59 GMT
CMD ["python3"]
# Tue, 08 Dec 2026 22:26:42 GMT
ENV HY_VERSION=1.3.1
# Tue, 08 Dec 2026 22:26:42 GMT
ENV HYRULE_VERSION=1.1.0
# Tue, 08 Dec 2026 22:26:42 GMT
RUN pip install --no-cache-dir "hy == $HY_VERSION" "hyrule == $HYRULE_VERSION" # buildkit
# Tue, 08 Dec 2026 22:26:42 GMT
CMD ["hy"]
```

-	Layers:
	-	`sha256:916b0eb93fdee80c2fba4dbe91e5d1bec47c7d8424a3a15ad7f7526b3032a30b`  
		Last Modified: Fri, 04 Dec 2026 01:25:41 GMT  
		Size: 3.9 MB (3870084 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3257c640a0f21ba8b17d522a614767dadf5854919473d3b06ad3a38d7ac5d82b`  
		Last Modified: Tue, 08 Dec 2026 22:11:05 GMT  
		Size: 412.0 KB (412010 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:518077365c4a994a21b74c9310864ea20d9db07437e9bf4bccad9b02fd0f08c3`  
		Last Modified: Tue, 08 Dec 2026 22:11:06 GMT  
		Size: 15.6 MB (15603442 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:46c452454f218c89ec1a8933310e5eacc0eedb955d385b4bbfd41bf81190b10d`  
		Last Modified: Tue, 08 Dec 2026 22:11:05 GMT  
		Size: 249.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:afee6514cfac2382224560de1f08467b8e2090a7f27e59112ea0c30a2e41fa1d`  
		Last Modified: Tue, 08 Dec 2026 22:26:48 GMT  
		Size: 5.9 MB (5898501 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hylang:1-python3.15-alpine` - unknown; unknown

```console
$ docker pull hylang@sha256:0decd039af00c4ad7a876de04f4c6105e537c89e5209be9795d064a258ad29ca
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **642.7 KB (642663 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1bd687663b93313f3207602362fc9a1f8270e8a45841b98f93a0dd3697abe84e`

```dockerfile
```

-	Layers:
	-	`sha256:ceed3be7fe59113cb45200a11018cd9bf4d08ff317a55d3c5646164f642e0678`  
		Last Modified: Tue, 08 Dec 2026 22:26:48 GMT  
		Size: 630.8 KB (630844 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0f0fff277d536195588e8e04ef559f837bd3b8ca6fec8db379987fc7b2ff30db`  
		Last Modified: Tue, 08 Dec 2026 22:26:48 GMT  
		Size: 11.8 KB (11819 bytes)  
		MIME: application/vnd.in-toto+json

### `hylang:1-python3.15-alpine` - linux; arm variant v6

```console
$ docker pull hylang@sha256:a82d448225ed363b4c6168ec5fe794f5f70d1bdf500863cdcfb3b898a6321d94
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **24.9 MB (24942328 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:724b872d1ce1f0b3245034449d0ca14ba867fd36c478b754128cdeb21841c00b`
-	Default Command: `["hy"]`

```dockerfile
# Fri, 04 Dec 2026 01:22:38 GMT
ADD alpine-minirootfs-3.25.0-armhf.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:22:38 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 22:12:43 GMT
ENV PATH=/usr/local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 22:12:43 GMT
ENV LANG=C.UTF-8
# Tue, 08 Dec 2026 22:12:43 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		tzdata 	; # buildkit
# Tue, 08 Dec 2026 22:12:43 GMT
ENV PYTHON_VERSION=3.15.3
# Tue, 08 Dec 2026 22:12:43 GMT
ENV PYTHON_SHA256=56662f9aa410e0477977b21dcda5f81884e5e0083c915e7259d2f4ccde4fb1a8
# Tue, 08 Dec 2026 22:15:35 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bluez-dev 		bzip2-dev 		dpkg-dev dpkg 		findutils 		g++ 		gcc 		gdbm-dev 		gnupg 		libc-dev 		libffi-dev 		libnsl-dev 		libtirpc-dev 		linux-headers 		make 		mpdecimal-dev 		ncurses-dev 		openssl-dev 		pax-utils 		readline-dev 		sqlite-dev 		tar 		tcl-dev 		tk 		tk-dev 		util-linux-dev 		xz 		xz-dev 		zlib-dev 		zstd-dev 	; 		wget -O python.tar.xz "https://www.python.org/ftp/python/${PYTHON_VERSION%%[a-z]*}/Python-$PYTHON_VERSION.tar.xz"; 	echo "$PYTHON_SHA256 *python.tar.xz" | sha256sum -c -; 	mkdir -p /usr/src/python; 	tar --extract --directory /usr/src/python --strip-components=1 --file python.tar.xz; 	rm python.tar.xz; 		cd /usr/src/python; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-loadable-sqlite-extensions 		--enable-option-checking=fatal 		--enable-shared 		$(test "${gnuArch%%-*}" != 'riscv64' && echo '--with-lto') 		--with-ensurepip 	; 	nproc="$(nproc)"; 	EXTRA_CFLAGS="-DTHREAD_STACK_SIZE=0x100000"; 	LDFLAGS="${LDFLAGS:-} -Wl,--strip-all"; 	arch="$(apk --print-arch)"; 	case "$arch" in 		x86_64|aarch64) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer -mno-omit-leaf-frame-pointer"; 			;; 		x86) 			;; 		*) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer"; 			;; 	esac; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-}" 	; 	rm python; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-} -Wl,-rpath='\$\$ORIGIN/../lib'" 		python 	; 	make install; 		cd /; 	rm -rf /usr/src/python; 		find /usr/local -depth 		\( 			\( -type d -a \( -name test -o -name tests -o -name idle_test \) \) 			-o \( -type f -a \( -name '*.pyc' -o -name '*.pyo' -o -name 'libpython*.a' \) \) 		\) -exec rm -rf '{}' + 	; 		find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec scanelf --needed --nobanner --format '%n#p' '{}' ';' 		| tr ',' '\n' 		| sort -u 		| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 		| xargs -rt apk add --no-network --virtual .python-rundeps 	; 	apk del --no-network .build-deps; 		export PYTHONDONTWRITEBYTECODE=1; 	python3 --version; 	pip3 --version # buildkit
# Tue, 08 Dec 2026 22:15:35 GMT
RUN set -eux; 	for src in idle3 pip3 pydoc3 python3 python3-config; do 		dst="$(echo "$src" | tr -d 3)"; 		[ -s "/usr/local/bin/$src" ]; 		[ ! -e "/usr/local/bin/$dst" ]; 		ln -svT "$src" "/usr/local/bin/$dst"; 	done # buildkit
# Tue, 08 Dec 2026 22:15:35 GMT
CMD ["python3"]
# Tue, 08 Dec 2026 22:26:40 GMT
ENV HY_VERSION=1.3.1
# Tue, 08 Dec 2026 22:26:40 GMT
ENV HYRULE_VERSION=1.1.0
# Tue, 08 Dec 2026 22:26:40 GMT
RUN pip install --no-cache-dir "hy == $HY_VERSION" "hyrule == $HYRULE_VERSION" # buildkit
# Tue, 08 Dec 2026 22:26:40 GMT
CMD ["hy"]
```

-	Layers:
	-	`sha256:7826fd8f57d624bd9b2c5e0fc03978dd2a7b652f7faa676b6e31f9c9e5e50bc8`  
		Last Modified: Fri, 04 Dec 2026 01:22:42 GMT  
		Size: 3.6 MB (3578204 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9a7e0bc6d9d69a485c59e271822525859dba9f0d171806e19bdf35a71bb3ad17`  
		Last Modified: Tue, 08 Dec 2026 22:15:40 GMT  
		Size: 413.8 KB (413753 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:51c65b7b5eed439d5d80c471d61d5e6adb857cb0719d8ab0bf628e225025bc07`  
		Last Modified: Tue, 08 Dec 2026 22:15:41 GMT  
		Size: 15.1 MB (15051578 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:19c8dc197376a4e99ad0ae0ccc289443c44b1af6cea86793cc1dda856f9b0af4`  
		Last Modified: Tue, 08 Dec 2026 22:15:40 GMT  
		Size: 247.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:96ff7d15af8159a0ee945c272ba7822b47cb4f7b888753bd0d6785b0e7a3372c`  
		Last Modified: Tue, 08 Dec 2026 22:26:45 GMT  
		Size: 5.9 MB (5898546 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hylang:1-python3.15-alpine` - unknown; unknown

```console
$ docker pull hylang@sha256:04b5f02bad37101fe1d8978892bb1b8cd91c9543db594ab44b1b12634c7b15b0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.8 KB (11779 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1f8477c892aa7c5d9338e10e66c50fc4db685c05907a7ede8982c0db726dbf65`

```dockerfile
```

-	Layers:
	-	`sha256:9cf4200664641768670dbc982f4523262f60da2a9eb750a3d772e9126ef5444a`  
		Last Modified: Tue, 08 Dec 2026 22:26:44 GMT  
		Size: 11.8 KB (11779 bytes)  
		MIME: application/vnd.in-toto+json

### `hylang:1-python3.15-alpine` - linux; arm variant v7

```console
$ docker pull hylang@sha256:afda41fcd0817832036e14d9d565c3384f9521c06ea3e76652a9cf82d2f4e4c4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **24.4 MB (24407501 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:23e0850f9f5ee5aadec6b9ea9c93380f5d850f5e9fdb13ffa7d8eaa9003d8837`
-	Default Command: `["hy"]`

```dockerfile
# Fri, 04 Dec 2026 01:22:24 GMT
ADD alpine-minirootfs-3.25.0-armv7.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:22:24 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 22:19:38 GMT
ENV PATH=/usr/local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 22:19:38 GMT
ENV LANG=C.UTF-8
# Tue, 08 Dec 2026 22:19:38 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		tzdata 	; # buildkit
# Tue, 08 Dec 2026 22:19:38 GMT
ENV PYTHON_VERSION=3.15.3
# Tue, 08 Dec 2026 22:19:38 GMT
ENV PYTHON_SHA256=56662f9aa410e0477977b21dcda5f81884e5e0083c915e7259d2f4ccde4fb1a8
# Tue, 08 Dec 2026 22:22:36 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bluez-dev 		bzip2-dev 		dpkg-dev dpkg 		findutils 		g++ 		gcc 		gdbm-dev 		gnupg 		libc-dev 		libffi-dev 		libnsl-dev 		libtirpc-dev 		linux-headers 		make 		mpdecimal-dev 		ncurses-dev 		openssl-dev 		pax-utils 		readline-dev 		sqlite-dev 		tar 		tcl-dev 		tk 		tk-dev 		util-linux-dev 		xz 		xz-dev 		zlib-dev 		zstd-dev 	; 		wget -O python.tar.xz "https://www.python.org/ftp/python/${PYTHON_VERSION%%[a-z]*}/Python-$PYTHON_VERSION.tar.xz"; 	echo "$PYTHON_SHA256 *python.tar.xz" | sha256sum -c -; 	mkdir -p /usr/src/python; 	tar --extract --directory /usr/src/python --strip-components=1 --file python.tar.xz; 	rm python.tar.xz; 		cd /usr/src/python; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-loadable-sqlite-extensions 		--enable-option-checking=fatal 		--enable-shared 		$(test "${gnuArch%%-*}" != 'riscv64' && echo '--with-lto') 		--with-ensurepip 	; 	nproc="$(nproc)"; 	EXTRA_CFLAGS="-DTHREAD_STACK_SIZE=0x100000"; 	LDFLAGS="${LDFLAGS:-} -Wl,--strip-all"; 	arch="$(apk --print-arch)"; 	case "$arch" in 		x86_64|aarch64) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer -mno-omit-leaf-frame-pointer"; 			;; 		x86) 			;; 		*) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer"; 			;; 	esac; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-}" 	; 	rm python; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-} -Wl,-rpath='\$\$ORIGIN/../lib'" 		python 	; 	make install; 		cd /; 	rm -rf /usr/src/python; 		find /usr/local -depth 		\( 			\( -type d -a \( -name test -o -name tests -o -name idle_test \) \) 			-o \( -type f -a \( -name '*.pyc' -o -name '*.pyo' -o -name 'libpython*.a' \) \) 		\) -exec rm -rf '{}' + 	; 		find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec scanelf --needed --nobanner --format '%n#p' '{}' ';' 		| tr ',' '\n' 		| sort -u 		| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 		| xargs -rt apk add --no-network --virtual .python-rundeps 	; 	apk del --no-network .build-deps; 		export PYTHONDONTWRITEBYTECODE=1; 	python3 --version; 	pip3 --version # buildkit
# Tue, 08 Dec 2026 22:22:36 GMT
RUN set -eux; 	for src in idle3 pip3 pydoc3 python3 python3-config; do 		dst="$(echo "$src" | tr -d 3)"; 		[ -s "/usr/local/bin/$src" ]; 		[ ! -e "/usr/local/bin/$dst" ]; 		ln -svT "$src" "/usr/local/bin/$dst"; 	done # buildkit
# Tue, 08 Dec 2026 22:22:36 GMT
CMD ["python3"]
# Tue, 08 Dec 2026 23:12:51 GMT
ENV HY_VERSION=1.3.1
# Tue, 08 Dec 2026 23:12:51 GMT
ENV HYRULE_VERSION=1.1.0
# Tue, 08 Dec 2026 23:12:51 GMT
RUN pip install --no-cache-dir "hy == $HY_VERSION" "hyrule == $HYRULE_VERSION" # buildkit
# Tue, 08 Dec 2026 23:12:51 GMT
CMD ["hy"]
```

-	Layers:
	-	`sha256:b03a6a637b37a567a0d97c6b3fed751c70b3c6dc182c96db1d99698bafa93463`  
		Last Modified: Fri, 04 Dec 2026 01:22:30 GMT  
		Size: 3.3 MB (3285517 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:794868eb7074ce9934d7d8eae737996cd052f520448874f32b785859c0671699`  
		Last Modified: Tue, 08 Dec 2026 22:22:43 GMT  
		Size: 412.4 KB (412408 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b0eef2322b29b77cfcb2fdffcab199e1a1a007a7922cd4ef062f55a32d83dc83`  
		Last Modified: Tue, 08 Dec 2026 22:22:43 GMT  
		Size: 14.8 MB (14810796 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4141a0b3d5f9cf768793884c39b25162a2b3ee648cf936dfc787cda1e936370b`  
		Last Modified: Tue, 08 Dec 2026 22:22:43 GMT  
		Size: 250.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:455c0fd539a093873e05db3b60fa14075dd996b1eabd276b879baa517e9775eb`  
		Last Modified: Tue, 08 Dec 2026 23:12:57 GMT  
		Size: 5.9 MB (5898530 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hylang:1-python3.15-alpine` - unknown; unknown

```console
$ docker pull hylang@sha256:f3e0cc4e8932be87c6defb6cd36ec3f0c50d800c40d51d19e05222d11d270bb9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **642.3 KB (642321 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2c5e92a89edc6298153576dd5e5a03354c7c98652d4c030e15fd5fb7b59cc84c`

```dockerfile
```

-	Layers:
	-	`sha256:345671c1fcd019113abdab079429e1de5a640a022b1ffeb7ac6cc32bc5446e3c`  
		Last Modified: Tue, 08 Dec 2026 23:12:56 GMT  
		Size: 630.3 KB (630326 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:38d53f4ee44d6fee3fa46013ce3b2fd61acaed39deb4267c271a7cc9d4328d40`  
		Last Modified: Tue, 08 Dec 2026 23:12:56 GMT  
		Size: 12.0 KB (11995 bytes)  
		MIME: application/vnd.in-toto+json

### `hylang:1-python3.15-alpine` - linux; arm64 variant v8

```console
$ docker pull hylang@sha256:a2338cc7a609505a599d82eb59ac1b7b909b8b986351107bbb15eef9c243fba0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **26.1 MB (26143186 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a09d35c83c41fec741b8f7b7f4d5aeaec0f25c3693c26a9377ae7608a68137f2`
-	Default Command: `["hy"]`

```dockerfile
# Fri, 04 Dec 2026 01:26:11 GMT
ADD alpine-minirootfs-3.25.0-aarch64.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:26:11 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 22:10:10 GMT
ENV PATH=/usr/local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 22:10:10 GMT
ENV LANG=C.UTF-8
# Tue, 08 Dec 2026 22:10:10 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		tzdata 	; # buildkit
# Tue, 08 Dec 2026 22:10:10 GMT
ENV PYTHON_VERSION=3.15.3
# Tue, 08 Dec 2026 22:10:10 GMT
ENV PYTHON_SHA256=56662f9aa410e0477977b21dcda5f81884e5e0083c915e7259d2f4ccde4fb1a8
# Tue, 08 Dec 2026 22:12:58 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bluez-dev 		bzip2-dev 		dpkg-dev dpkg 		findutils 		g++ 		gcc 		gdbm-dev 		gnupg 		libc-dev 		libffi-dev 		libnsl-dev 		libtirpc-dev 		linux-headers 		make 		mpdecimal-dev 		ncurses-dev 		openssl-dev 		pax-utils 		readline-dev 		sqlite-dev 		tar 		tcl-dev 		tk 		tk-dev 		util-linux-dev 		xz 		xz-dev 		zlib-dev 		zstd-dev 	; 		wget -O python.tar.xz "https://www.python.org/ftp/python/${PYTHON_VERSION%%[a-z]*}/Python-$PYTHON_VERSION.tar.xz"; 	echo "$PYTHON_SHA256 *python.tar.xz" | sha256sum -c -; 	mkdir -p /usr/src/python; 	tar --extract --directory /usr/src/python --strip-components=1 --file python.tar.xz; 	rm python.tar.xz; 		cd /usr/src/python; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-loadable-sqlite-extensions 		--enable-option-checking=fatal 		--enable-shared 		$(test "${gnuArch%%-*}" != 'riscv64' && echo '--with-lto') 		--with-ensurepip 	; 	nproc="$(nproc)"; 	EXTRA_CFLAGS="-DTHREAD_STACK_SIZE=0x100000"; 	LDFLAGS="${LDFLAGS:-} -Wl,--strip-all"; 	arch="$(apk --print-arch)"; 	case "$arch" in 		x86_64|aarch64) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer -mno-omit-leaf-frame-pointer"; 			;; 		x86) 			;; 		*) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer"; 			;; 	esac; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-}" 	; 	rm python; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-} -Wl,-rpath='\$\$ORIGIN/../lib'" 		python 	; 	make install; 		cd /; 	rm -rf /usr/src/python; 		find /usr/local -depth 		\( 			\( -type d -a \( -name test -o -name tests -o -name idle_test \) \) 			-o \( -type f -a \( -name '*.pyc' -o -name '*.pyo' -o -name 'libpython*.a' \) \) 		\) -exec rm -rf '{}' + 	; 		find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec scanelf --needed --nobanner --format '%n#p' '{}' ';' 		| tr ',' '\n' 		| sort -u 		| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 		| xargs -rt apk add --no-network --virtual .python-rundeps 	; 	apk del --no-network .build-deps; 		export PYTHONDONTWRITEBYTECODE=1; 	python3 --version; 	pip3 --version # buildkit
# Tue, 08 Dec 2026 22:12:58 GMT
RUN set -eux; 	for src in idle3 pip3 pydoc3 python3 python3-config; do 		dst="$(echo "$src" | tr -d 3)"; 		[ -s "/usr/local/bin/$src" ]; 		[ ! -e "/usr/local/bin/$dst" ]; 		ln -svT "$src" "/usr/local/bin/$dst"; 	done # buildkit
# Tue, 08 Dec 2026 22:12:58 GMT
CMD ["python3"]
# Tue, 08 Dec 2026 22:31:10 GMT
ENV HY_VERSION=1.3.1
# Tue, 08 Dec 2026 22:31:10 GMT
ENV HYRULE_VERSION=1.1.0
# Tue, 08 Dec 2026 22:31:10 GMT
RUN pip install --no-cache-dir "hy == $HY_VERSION" "hyrule == $HYRULE_VERSION" # buildkit
# Tue, 08 Dec 2026 22:31:10 GMT
CMD ["hy"]
```

-	Layers:
	-	`sha256:9da433b04da59ef99c04cb4adb18de4b272fa6f5116efa4eb779876d95e50f39`  
		Last Modified: Fri, 04 Dec 2026 01:26:16 GMT  
		Size: 4.2 MB (4205320 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:39cdd8bdb0445a950b644457508db7b8bec4c19140bd554052350dfba23426f5`  
		Last Modified: Tue, 08 Dec 2026 22:13:05 GMT  
		Size: 415.6 KB (415583 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:80d9f9fb1a93898c2315ab9593472f42aa253476a90b8b1be71fa73728993b0b`  
		Last Modified: Tue, 08 Dec 2026 22:13:05 GMT  
		Size: 15.6 MB (15623409 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c8b5059c1bc6fea76f6a05b9fd21d2e20a56acb8e9dccf71c98412dcbafe7fb2`  
		Last Modified: Tue, 08 Dec 2026 22:13:05 GMT  
		Size: 249.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6e5cd0905264b4b0e7597e102c4f0a88ab66dc91d35a6a2382b03ba65b608806`  
		Last Modified: Tue, 08 Dec 2026 22:31:16 GMT  
		Size: 5.9 MB (5898625 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hylang:1-python3.15-alpine` - unknown; unknown

```console
$ docker pull hylang@sha256:c0638b152738170c727d95775cdad445bab695f2f4529095db66d681dc6d7fe1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **642.5 KB (642461 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6b2e62dd31576c659d9ee5115042cce3269da88574e3101cb35f2647b2d0bf62`

```dockerfile
```

-	Layers:
	-	`sha256:c014c349565a39008598ccaf1b8f9c7543611e06393d8225f74c37dfa0bd17b8`  
		Last Modified: Tue, 08 Dec 2026 22:31:16 GMT  
		Size: 630.4 KB (630394 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:39c9f346879074bd626c92a6364d52074e53d8fb024b5c61e050f342cc4091ab`  
		Last Modified: Tue, 08 Dec 2026 22:31:15 GMT  
		Size: 12.1 KB (12067 bytes)  
		MIME: application/vnd.in-toto+json

### `hylang:1-python3.15-alpine` - linux; 386

```console
$ docker pull hylang@sha256:1c81f7328465bcfcf3e449ec63a51fdabbfed4aae64966f58a1d75355a16a31a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **25.7 MB (25700225 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9cf8929ce954f9cfb5148a80d4445d048a59aee2411b6b632a83b7063d71e72e`
-	Default Command: `["hy"]`

```dockerfile
# Fri, 04 Dec 2026 01:22:23 GMT
ADD alpine-minirootfs-3.25.0-x86.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:22:23 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 22:13:13 GMT
ENV PATH=/usr/local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 22:13:13 GMT
ENV LANG=C.UTF-8
# Tue, 08 Dec 2026 22:13:13 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		tzdata 	; # buildkit
# Tue, 08 Dec 2026 22:13:13 GMT
ENV PYTHON_VERSION=3.15.3
# Tue, 08 Dec 2026 22:13:13 GMT
ENV PYTHON_SHA256=56662f9aa410e0477977b21dcda5f81884e5e0083c915e7259d2f4ccde4fb1a8
# Tue, 08 Dec 2026 22:16:16 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bluez-dev 		bzip2-dev 		dpkg-dev dpkg 		findutils 		g++ 		gcc 		gdbm-dev 		gnupg 		libc-dev 		libffi-dev 		libnsl-dev 		libtirpc-dev 		linux-headers 		make 		mpdecimal-dev 		ncurses-dev 		openssl-dev 		pax-utils 		readline-dev 		sqlite-dev 		tar 		tcl-dev 		tk 		tk-dev 		util-linux-dev 		xz 		xz-dev 		zlib-dev 		zstd-dev 	; 		wget -O python.tar.xz "https://www.python.org/ftp/python/${PYTHON_VERSION%%[a-z]*}/Python-$PYTHON_VERSION.tar.xz"; 	echo "$PYTHON_SHA256 *python.tar.xz" | sha256sum -c -; 	mkdir -p /usr/src/python; 	tar --extract --directory /usr/src/python --strip-components=1 --file python.tar.xz; 	rm python.tar.xz; 		cd /usr/src/python; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-loadable-sqlite-extensions 		--enable-option-checking=fatal 		--enable-shared 		$(test "${gnuArch%%-*}" != 'riscv64' && echo '--with-lto') 		--with-ensurepip 	; 	nproc="$(nproc)"; 	EXTRA_CFLAGS="-DTHREAD_STACK_SIZE=0x100000"; 	LDFLAGS="${LDFLAGS:-} -Wl,--strip-all"; 	arch="$(apk --print-arch)"; 	case "$arch" in 		x86_64|aarch64) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer -mno-omit-leaf-frame-pointer"; 			;; 		x86) 			;; 		*) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer"; 			;; 	esac; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-}" 	; 	rm python; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-} -Wl,-rpath='\$\$ORIGIN/../lib'" 		python 	; 	make install; 		cd /; 	rm -rf /usr/src/python; 		find /usr/local -depth 		\( 			\( -type d -a \( -name test -o -name tests -o -name idle_test \) \) 			-o \( -type f -a \( -name '*.pyc' -o -name '*.pyo' -o -name 'libpython*.a' \) \) 		\) -exec rm -rf '{}' + 	; 		find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec scanelf --needed --nobanner --format '%n#p' '{}' ';' 		| tr ',' '\n' 		| sort -u 		| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 		| xargs -rt apk add --no-network --virtual .python-rundeps 	; 	apk del --no-network .build-deps; 		export PYTHONDONTWRITEBYTECODE=1; 	python3 --version; 	pip3 --version # buildkit
# Tue, 08 Dec 2026 22:16:17 GMT
RUN set -eux; 	for src in idle3 pip3 pydoc3 python3 python3-config; do 		dst="$(echo "$src" | tr -d 3)"; 		[ -s "/usr/local/bin/$src" ]; 		[ ! -e "/usr/local/bin/$dst" ]; 		ln -svT "$src" "/usr/local/bin/$dst"; 	done # buildkit
# Tue, 08 Dec 2026 22:16:17 GMT
CMD ["python3"]
# Tue, 08 Dec 2026 23:11:29 GMT
ENV HY_VERSION=1.3.1
# Tue, 08 Dec 2026 23:11:29 GMT
ENV HYRULE_VERSION=1.1.0
# Tue, 08 Dec 2026 23:11:29 GMT
RUN pip install --no-cache-dir "hy == $HY_VERSION" "hyrule == $HYRULE_VERSION" # buildkit
# Tue, 08 Dec 2026 23:11:29 GMT
CMD ["hy"]
```

-	Layers:
	-	`sha256:087fcfd3da7821e5b3b14d6b59db37bd9ab9b54f578dedce1b58bdcd98c5b158`  
		Last Modified: Fri, 04 Dec 2026 01:22:28 GMT  
		Size: 3.7 MB (3693956 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9e85b3e5025376c5b4e5bbe3af67444e82010d1593904410ef3360c4d0d0b2fc`  
		Last Modified: Tue, 08 Dec 2026 22:16:24 GMT  
		Size: 412.8 KB (412838 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:350c9121fb54d215589e1251aafefda3a1915be6bace71cc8e3d20ea29b29369`  
		Last Modified: Tue, 08 Dec 2026 22:16:24 GMT  
		Size: 15.7 MB (15694502 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:28bca0ba2a644bdb959aa9b3e3e899694efcb15f59332ff45ad49f88c8ef891c`  
		Last Modified: Tue, 08 Dec 2026 22:16:23 GMT  
		Size: 254.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c66fbabf235917045a55d33cd48c7886e931376761f567aa36d868465dea4890`  
		Last Modified: Tue, 08 Dec 2026 23:11:35 GMT  
		Size: 5.9 MB (5898675 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hylang:1-python3.15-alpine` - unknown; unknown

```console
$ docker pull hylang@sha256:52340bf65d634419266937b9b8f4a430e9fbc715ceaa0cd7fefc1ac49968490a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **642.5 KB (642486 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c29e7a1546597faef2198d34158b7a976285df00a12dc568c0342dd1c00ce474`

```dockerfile
```

-	Layers:
	-	`sha256:0fe297035c5f80739cabbdd4612b32a5201628d3fea5cee76ad08cba84c74319`  
		Last Modified: Tue, 08 Dec 2026 23:11:35 GMT  
		Size: 630.8 KB (630759 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:40839ae63bba35ab3314e27cafa1dc0e1c3f8262ef02865ac8195df923931322`  
		Last Modified: Tue, 08 Dec 2026 23:11:35 GMT  
		Size: 11.7 KB (11727 bytes)  
		MIME: application/vnd.in-toto+json

### `hylang:1-python3.15-alpine` - linux; ppc64le

```console
$ docker pull hylang@sha256:f0773bbe65190752e1b4df8b41d3944bc1b73bf917671f8f6b9c113532d48d70
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **26.7 MB (26679973 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2dacc5c8658c93068bf8075494616b494180fb10e3b8018a42482f4a5852570a`
-	Default Command: `["hy"]`

```dockerfile
# Fri, 04 Dec 2026 01:46:28 GMT
ADD alpine-minirootfs-3.25.0-ppc64le.tar.gz / # buildkit
# Fri, 04 Dec 2026 01:46:28 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 06:04:09 GMT
ENV PATH=/usr/local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 06:04:09 GMT
ENV LANG=C.UTF-8
# Tue, 08 Dec 2026 06:04:09 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		tzdata 	; # buildkit
# Tue, 08 Dec 2026 06:04:09 GMT
ENV PYTHON_VERSION=3.15.3
# Tue, 08 Dec 2026 06:04:09 GMT
ENV PYTHON_SHA256=56662f9aa410e0477977b21dcda5f81884e5e0083c915e7259d2f4ccde4fb1a8
# Wed, 09 Dec 2026 00:02:50 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bluez-dev 		bzip2-dev 		dpkg-dev dpkg 		findutils 		g++ 		gcc 		gdbm-dev 		gnupg 		libc-dev 		libffi-dev 		libnsl-dev 		libtirpc-dev 		linux-headers 		make 		mpdecimal-dev 		ncurses-dev 		openssl-dev 		pax-utils 		readline-dev 		sqlite-dev 		tar 		tcl-dev 		tk 		tk-dev 		util-linux-dev 		xz 		xz-dev 		zlib-dev 		zstd-dev 	; 		wget -O python.tar.xz "https://www.python.org/ftp/python/${PYTHON_VERSION%%[a-z]*}/Python-$PYTHON_VERSION.tar.xz"; 	echo "$PYTHON_SHA256 *python.tar.xz" | sha256sum -c -; 	mkdir -p /usr/src/python; 	tar --extract --directory /usr/src/python --strip-components=1 --file python.tar.xz; 	rm python.tar.xz; 		cd /usr/src/python; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-loadable-sqlite-extensions 		--enable-option-checking=fatal 		--enable-shared 		$(test "${gnuArch%%-*}" != 'riscv64' && echo '--with-lto') 		--with-ensurepip 	; 	nproc="$(nproc)"; 	EXTRA_CFLAGS="-DTHREAD_STACK_SIZE=0x100000"; 	LDFLAGS="${LDFLAGS:-} -Wl,--strip-all"; 	arch="$(apk --print-arch)"; 	case "$arch" in 		x86_64|aarch64) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer -mno-omit-leaf-frame-pointer"; 			;; 		x86) 			;; 		*) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer"; 			;; 	esac; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-}" 	; 	rm python; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-} -Wl,-rpath='\$\$ORIGIN/../lib'" 		python 	; 	make install; 		cd /; 	rm -rf /usr/src/python; 		find /usr/local -depth 		\( 			\( -type d -a \( -name test -o -name tests -o -name idle_test \) \) 			-o \( -type f -a \( -name '*.pyc' -o -name '*.pyo' -o -name 'libpython*.a' \) \) 		\) -exec rm -rf '{}' + 	; 		find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec scanelf --needed --nobanner --format '%n#p' '{}' ';' 		| tr ',' '\n' 		| sort -u 		| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 		| xargs -rt apk add --no-network --virtual .python-rundeps 	; 	apk del --no-network .build-deps; 		export PYTHONDONTWRITEBYTECODE=1; 	python3 --version; 	pip3 --version # buildkit
# Wed, 09 Dec 2026 00:02:53 GMT
RUN set -eux; 	for src in idle3 pip3 pydoc3 python3 python3-config; do 		dst="$(echo "$src" | tr -d 3)"; 		[ -s "/usr/local/bin/$src" ]; 		[ ! -e "/usr/local/bin/$dst" ]; 		ln -svT "$src" "/usr/local/bin/$dst"; 	done # buildkit
# Wed, 09 Dec 2026 00:02:53 GMT
CMD ["python3"]
# Wed, 09 Dec 2026 02:30:44 GMT
ENV HY_VERSION=1.3.1
# Wed, 09 Dec 2026 02:30:44 GMT
ENV HYRULE_VERSION=1.1.0
# Wed, 09 Dec 2026 02:30:44 GMT
RUN pip install --no-cache-dir "hy == $HY_VERSION" "hyrule == $HYRULE_VERSION" # buildkit
# Wed, 09 Dec 2026 02:30:44 GMT
CMD ["hy"]
```

-	Layers:
	-	`sha256:27566861a3922d00c54c643ab0ecde690b5e51cfc5481300eed1d56fdbc4a6d9`  
		Last Modified: Fri, 04 Dec 2026 01:46:40 GMT  
		Size: 3.8 MB (3837217 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:853d09cf70ba5d9ec3201c44d5970546813db56f5c82611e6e0bcde1bb73f564`  
		Last Modified: Tue, 08 Dec 2026 06:08:43 GMT  
		Size: 416.1 KB (416071 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ef32b47acf3b822ae2505a593c82f88f8f85d8538adf7c7d05da22a27ade867d`  
		Last Modified: Wed, 09 Dec 2026 00:03:13 GMT  
		Size: 16.5 MB (16527653 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6202097276226dd6797dc401cca07fbae217d62daa404669bee8cbc031016b1a`  
		Last Modified: Wed, 09 Dec 2026 00:03:13 GMT  
		Size: 249.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:441e10d871cf6936c7bf87eaa3f1c6d59571387bcf508213343a395dd3824727`  
		Last Modified: Wed, 09 Dec 2026 02:30:59 GMT  
		Size: 5.9 MB (5898783 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hylang:1-python3.15-alpine` - unknown; unknown

```console
$ docker pull hylang@sha256:9e5b01ec6740bfda799a5e296fd9fad29aeb7240ac846bed8c22792816177a17
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **642.2 KB (642232 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0d0a86ad73cc5684e79ac8a0f08df798c736cd5cce8204cf2c6ae02e9b8b4aee`

```dockerfile
```

-	Layers:
	-	`sha256:0bafbb4a8bf472eeb2761398f5cf25802e4a3b62b1bc974085da2275964e1c51`  
		Last Modified: Wed, 09 Dec 2026 02:30:59 GMT  
		Size: 630.3 KB (630299 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d883aee7b068837188943fcbc3d8bbef2e3479d8b304c5181735457dcf647c71`  
		Last Modified: Wed, 09 Dec 2026 02:30:59 GMT  
		Size: 11.9 KB (11933 bytes)  
		MIME: application/vnd.in-toto+json

### `hylang:1-python3.15-alpine` - linux; riscv64

```console
$ docker pull hylang@sha256:309beab7d5b0b325bb2b84c6e697a0d94bca78a1956b9386b94f4db763f3c13d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **25.3 MB (25276704 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:01a996144424ba2dd43f4b8f831787e71b43522adc2a14a3911467d18aeb5ce0`
-	Default Command: `["hy"]`

```dockerfile
# Sun, 08 Nov 2026 12:33:46 GMT
ADD alpine-minirootfs-3.24.4-riscv64.tar.gz / # buildkit
# Sun, 08 Nov 2026 12:33:46 GMT
CMD ["/bin/sh"]
# Wed, 11 Nov 2026 23:58:04 GMT
ENV PATH=/usr/local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 11 Nov 2026 23:58:04 GMT
ENV LANG=C.UTF-8
# Wed, 11 Nov 2026 23:58:04 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		tzdata 	; # buildkit
# Wed, 11 Nov 2026 23:58:04 GMT
ENV PYTHON_VERSION=3.15.2
# Wed, 11 Nov 2026 23:58:04 GMT
ENV PYTHON_SHA256=8b5536d280142ecf6cdfe15d12a21ba1c65e300bbf7b28a8d0cdb849575797de
# Thu, 12 Nov 2026 00:45:26 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bluez-dev 		bzip2-dev 		dpkg-dev dpkg 		findutils 		g++ 		gcc 		gdbm-dev 		gnupg 		libc-dev 		libffi-dev 		libnsl-dev 		libtirpc-dev 		linux-headers 		make 		mpdecimal-dev 		ncurses-dev 		openssl-dev 		pax-utils 		readline-dev 		sqlite-dev 		tar 		tcl-dev 		tk 		tk-dev 		util-linux-dev 		xz 		xz-dev 		zlib-dev 		zstd-dev 	; 		wget -O python.tar.xz "https://www.python.org/ftp/python/${PYTHON_VERSION%%[a-z]*}/Python-$PYTHON_VERSION.tar.xz"; 	echo "$PYTHON_SHA256 *python.tar.xz" | sha256sum -c -; 	mkdir -p /usr/src/python; 	tar --extract --directory /usr/src/python --strip-components=1 --file python.tar.xz; 	rm python.tar.xz; 		cd /usr/src/python; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-loadable-sqlite-extensions 		--enable-option-checking=fatal 		--enable-shared 		$(test "${gnuArch%%-*}" != 'riscv64' && echo '--with-lto') 		--with-ensurepip 	; 	nproc="$(nproc)"; 	EXTRA_CFLAGS="-DTHREAD_STACK_SIZE=0x100000"; 	LDFLAGS="${LDFLAGS:-} -Wl,--strip-all"; 	arch="$(apk --print-arch)"; 	case "$arch" in 		x86_64|aarch64) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer -mno-omit-leaf-frame-pointer"; 			;; 		x86) 			;; 		*) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer"; 			;; 	esac; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-}" 	; 	rm python; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-} -Wl,-rpath='\$\$ORIGIN/../lib'" 		python 	; 	make install; 		cd /; 	rm -rf /usr/src/python; 		find /usr/local -depth 		\( 			\( -type d -a \( -name test -o -name tests -o -name idle_test \) \) 			-o \( -type f -a \( -name '*.pyc' -o -name '*.pyo' -o -name 'libpython*.a' \) \) 		\) -exec rm -rf '{}' + 	; 		find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec scanelf --needed --nobanner --format '%n#p' '{}' ';' 		| tr ',' '\n' 		| sort -u 		| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 		| xargs -rt apk add --no-network --virtual .python-rundeps 	; 	apk del --no-network .build-deps; 		export PYTHONDONTWRITEBYTECODE=1; 	python3 --version; 	pip3 --version # buildkit
# Thu, 12 Nov 2026 00:45:26 GMT
RUN set -eux; 	for src in idle3 pip3 pydoc3 python3 python3-config; do 		dst="$(echo "$src" | tr -d 3)"; 		[ -s "/usr/local/bin/$src" ]; 		[ ! -e "/usr/local/bin/$dst" ]; 		ln -svT "$src" "/usr/local/bin/$dst"; 	done # buildkit
# Thu, 12 Nov 2026 00:45:26 GMT
CMD ["python3"]
# Tue, 17 Nov 2026 20:21:09 GMT
ENV HY_VERSION=1.3.1
# Tue, 17 Nov 2026 20:21:09 GMT
ENV HYRULE_VERSION=1.1.0
# Tue, 17 Nov 2026 20:21:09 GMT
RUN pip install --no-cache-dir "hy == $HY_VERSION" "hyrule == $HYRULE_VERSION" # buildkit
# Tue, 17 Nov 2026 20:21:09 GMT
CMD ["hy"]
```

-	Layers:
	-	`sha256:248497acdc975d47d1d576f068cfa311688b2fc870a859b6631b3538b043c70e`  
		Last Modified: Sun, 08 Nov 2026 12:34:20 GMT  
		Size: 3.6 MB (3580610 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6e6486d8a6f6c4251efeeba10925bd3f3cbb74f4f252f18f29fc84e8d33aedba`  
		Last Modified: Thu, 12 Nov 2026 00:46:27 GMT  
		Size: 412.5 KB (412493 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0eeb6d1b06d36568b1fb7f933877a0f76fdab7fd5177c7db9606daaa66cc999b`  
		Last Modified: Thu, 12 Nov 2026 00:46:29 GMT  
		Size: 15.6 MB (15558950 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:feec4d1b9a8af9cfeea4751a9edf9071e7320fe02f3cc569b9b9189521a95185`  
		Last Modified: Thu, 12 Nov 2026 00:46:27 GMT  
		Size: 249.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5158ce944c4bf8b9ce1a91f7d10681258607d73f3cca992dcf152c9ac822b5ea`  
		Last Modified: Tue, 17 Nov 2026 20:21:51 GMT  
		Size: 5.7 MB (5724402 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hylang:1-python3.15-alpine` - unknown; unknown

```console
$ docker pull hylang@sha256:c950351b4f45afec77deca07796f37dc6965342ccb2e0b1b420d59b5c8e702c4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **641.5 KB (641453 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:52dc856f1cd281f2789809e9b0988b14d59158fc399d0adf4c2ed5b27600d3e3`

```dockerfile
```

-	Layers:
	-	`sha256:feddc4faa83874c494a69e96921dd8ffd90ee654ce19c78bdc7e258eaefb5cc1`  
		Last Modified: Tue, 17 Nov 2026 20:21:50 GMT  
		Size: 629.5 KB (629518 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2692f87da7cd7626db1641dc60b9673ea733be301399ceb1c58d6786c34d9194`  
		Last Modified: Tue, 17 Nov 2026 20:21:50 GMT  
		Size: 11.9 KB (11935 bytes)  
		MIME: application/vnd.in-toto+json

### `hylang:1-python3.15-alpine` - linux; s390x

```console
$ docker pull hylang@sha256:e91f50a70285b53ffcdd46006860d8ee32c0ed579111ff0ad282e6ae669c84d8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **26.3 MB (26272416 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cf5558a53ddbde92746b948703f35349db9bd0c2f94cb94f7fd0f431b95cfcb9`
-	Default Command: `["hy"]`

```dockerfile
# Fri, 04 Dec 2026 02:02:01 GMT
ADD alpine-minirootfs-3.25.0-s390x.tar.gz / # buildkit
# Fri, 04 Dec 2026 02:02:01 GMT
CMD ["/bin/sh"]
# Tue, 08 Dec 2026 02:23:35 GMT
ENV PATH=/usr/local/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 02:23:35 GMT
ENV LANG=C.UTF-8
# Tue, 08 Dec 2026 02:23:35 GMT
RUN set -eux; 	apk add --no-cache 		ca-certificates 		tzdata 	; # buildkit
# Tue, 08 Dec 2026 02:23:35 GMT
ENV PYTHON_VERSION=3.15.3
# Tue, 08 Dec 2026 02:23:35 GMT
ENV PYTHON_SHA256=56662f9aa410e0477977b21dcda5f81884e5e0083c915e7259d2f4ccde4fb1a8
# Tue, 08 Dec 2026 22:19:52 GMT
RUN set -eux; 		apk add --no-cache --virtual .build-deps 		bluez-dev 		bzip2-dev 		dpkg-dev dpkg 		findutils 		g++ 		gcc 		gdbm-dev 		gnupg 		libc-dev 		libffi-dev 		libnsl-dev 		libtirpc-dev 		linux-headers 		make 		mpdecimal-dev 		ncurses-dev 		openssl-dev 		pax-utils 		readline-dev 		sqlite-dev 		tar 		tcl-dev 		tk 		tk-dev 		util-linux-dev 		xz 		xz-dev 		zlib-dev 		zstd-dev 	; 		wget -O python.tar.xz "https://www.python.org/ftp/python/${PYTHON_VERSION%%[a-z]*}/Python-$PYTHON_VERSION.tar.xz"; 	echo "$PYTHON_SHA256 *python.tar.xz" | sha256sum -c -; 	mkdir -p /usr/src/python; 	tar --extract --directory /usr/src/python --strip-components=1 --file python.tar.xz; 	rm python.tar.xz; 		cd /usr/src/python; 	gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)"; 	./configure 		--build="$gnuArch" 		--enable-loadable-sqlite-extensions 		--enable-option-checking=fatal 		--enable-shared 		$(test "${gnuArch%%-*}" != 'riscv64' && echo '--with-lto') 		--with-ensurepip 	; 	nproc="$(nproc)"; 	EXTRA_CFLAGS="-DTHREAD_STACK_SIZE=0x100000"; 	LDFLAGS="${LDFLAGS:-} -Wl,--strip-all"; 	arch="$(apk --print-arch)"; 	case "$arch" in 		x86_64|aarch64) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer -mno-omit-leaf-frame-pointer"; 			;; 		x86) 			;; 		*) 			EXTRA_CFLAGS="${EXTRA_CFLAGS:-} -fno-omit-frame-pointer"; 			;; 	esac; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-}" 	; 	rm python; 	make -j "$nproc" 		"EXTRA_CFLAGS=${EXTRA_CFLAGS:-}" 		"LDFLAGS=${LDFLAGS:-} -Wl,-rpath='\$\$ORIGIN/../lib'" 		python 	; 	make install; 		cd /; 	rm -rf /usr/src/python; 		find /usr/local -depth 		\( 			\( -type d -a \( -name test -o -name tests -o -name idle_test \) \) 			-o \( -type f -a \( -name '*.pyc' -o -name '*.pyo' -o -name 'libpython*.a' \) \) 		\) -exec rm -rf '{}' + 	; 		find /usr/local -type f -executable -not \( -name '*tkinter*' \) -exec scanelf --needed --nobanner --format '%n#p' '{}' ';' 		| tr ',' '\n' 		| sort -u 		| awk 'system("[ -e /usr/local/lib/" $1 " ]") == 0 { next } { print "so:" $1 }' 		| xargs -rt apk add --no-network --virtual .python-rundeps 	; 	apk del --no-network .build-deps; 		export PYTHONDONTWRITEBYTECODE=1; 	python3 --version; 	pip3 --version # buildkit
# Tue, 08 Dec 2026 22:19:54 GMT
RUN set -eux; 	for src in idle3 pip3 pydoc3 python3 python3-config; do 		dst="$(echo "$src" | tr -d 3)"; 		[ -s "/usr/local/bin/$src" ]; 		[ ! -e "/usr/local/bin/$dst" ]; 		ln -svT "$src" "/usr/local/bin/$dst"; 	done # buildkit
# Tue, 08 Dec 2026 22:19:54 GMT
CMD ["python3"]
# Tue, 08 Dec 2026 23:09:38 GMT
ENV HY_VERSION=1.3.1
# Tue, 08 Dec 2026 23:09:38 GMT
ENV HYRULE_VERSION=1.1.0
# Tue, 08 Dec 2026 23:09:38 GMT
RUN pip install --no-cache-dir "hy == $HY_VERSION" "hyrule == $HYRULE_VERSION" # buildkit
# Tue, 08 Dec 2026 23:09:38 GMT
CMD ["hy"]
```

-	Layers:
	-	`sha256:678dd8ae712dc370f8fc08deb563042dd55cacf36703086c9c76cd928e23b4f2`  
		Last Modified: Fri, 04 Dec 2026 02:02:55 GMT  
		Size: 3.7 MB (3729409 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d70c179d1144ab4b07aba1166eb200ea221c508ac733bbc4ea593c59f07b1c2a`  
		Last Modified: Tue, 08 Dec 2026 02:30:29 GMT  
		Size: 413.4 KB (413449 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ab329d1f3c8b3fde189a68022a41d6021313e5b9c7ae336a21e0feabacaec45a`  
		Last Modified: Tue, 08 Dec 2026 22:20:33 GMT  
		Size: 16.2 MB (16230750 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f924ba0c52a5675a585806cbd4dbd6f875b7a1cbe6f9b39f42e6bf83d5d0d432`  
		Last Modified: Tue, 08 Dec 2026 22:20:32 GMT  
		Size: 250.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1d95bca433b5b2f3a025ce978b58e6d66391436b3ebd39e2c4433a5155ded6c2`  
		Last Modified: Tue, 08 Dec 2026 23:09:49 GMT  
		Size: 5.9 MB (5898558 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hylang:1-python3.15-alpine` - unknown; unknown

```console
$ docker pull hylang@sha256:525febeb6deaaf1a264be578b258fe067c9b1145a1022c398e4a0ff9dedd0c10
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **642.0 KB (642012 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6d341389d65f4b3baa238b1e38edb030aa8a696f74a24ed1d8dbd4bc3624725b`

```dockerfile
```

-	Layers:
	-	`sha256:81115baa17200126756d812c1029257bd536336f8dcdd3b58bdcf2ace12751cd`  
		Last Modified: Tue, 08 Dec 2026 23:09:49 GMT  
		Size: 630.2 KB (630193 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:02921e00a9486b64b53a4e6721498d4671a80f5253418fc8f8ed9ceab7db915d`  
		Last Modified: Tue, 08 Dec 2026 23:09:49 GMT  
		Size: 11.8 KB (11819 bytes)  
		MIME: application/vnd.in-toto+json
