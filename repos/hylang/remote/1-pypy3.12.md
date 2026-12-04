## `hylang:1-pypy3.12`

```console
$ docker pull hylang@sha256:e66dc9a797d3314f5c90747f6d54e26bb78c652070f6672261ccfeb6a09a8416
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 8
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown
	-	windows version 10.0.26100.33828; amd64
	-	windows version 10.0.20348.5873; amd64

### `hylang:1-pypy3.12` - linux; amd64

```console
$ docker pull hylang@sha256:0da2deffbd97d8965df71f559ca5c899573139c889e39afcd8a31967cfef3e5e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **71.3 MB (71301578 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b76e1b29bc160bc0c77455186c2e8ea589d540e22778af1f91c4d329df6ac54a`
-	Default Command: `["hy"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Fri, 04 Dec 2026 01:19:00 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates; 	rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 04 Dec 2026 01:19:45 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 01:19:45 GMT
ENV PATH=/opt/pypy/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 04 Dec 2026 01:19:45 GMT
ENV PYPY_VERSION=8.1.1
# Fri, 04 Dec 2026 01:19:45 GMT
RUN set -eux; 		dpkgArch="$(dpkg --print-architecture)"; 	case "${dpkgArch##*-}" in 		'amd64') 			url='https://downloads.python.org/pypy/pypy3.12-v8.1.1-linux64.tar.gz'; 			sha256='19c877d8afcdf15bd7a05cb757ed7a8ad78a2f974cbbef942c3fc7b1c8586b99'; 			;; 		'arm64') 			url='https://downloads.python.org/pypy/pypy3.12-v8.1.1-aarch64.tar.gz'; 			sha256='f1841c126cc6c55eac52832c59c54afd62960f8672fc7a25b872ee1756fdf5d7'; 			;; 		'i386') 			url='https://downloads.python.org/pypy/pypy3.12-v8.1.1-linux32.tar.gz'; 			sha256='ed9106da2db85832a7b8ddbf9d164178f4f5b2da1b909616b8641be3bf7e6b9b'; 			;; 		*) echo >&2 "error: current architecture ($dpkgArch) does not have a corresponding PyPy $PYPY_VERSION binary release"; exit 1 ;; 	esac; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		wget 		libfontconfig1 	; 		wget -O pypy.tar.gz "$url" --progress=dot:giga; 	echo "$sha256 *pypy.tar.gz" | sha256sum --check --strict -; 	mkdir /opt/pypy; 	tar -xzC /opt/pypy --strip-components=1 -f pypy.tar.gz; 	find /opt/pypy/lib* -depth -type d -a \( -name test -o -name tests \) -exec rm -rf '{}' +; 	rm pypy.tar.gz; 		rm -v /opt/pypy/lib/libtk*.so /opt/pypy/lib/libz.so*; 		ln -sv '/opt/pypy/bin/pypy3' /usr/local/bin/; 		pypy3 --version; 		cd /opt/pypy/lib/pypy3.12; 	if [ -f _gdbm_build.py ]; then 		apt-get install -y --no-install-recommends gcc libc6-dev libgdbm-dev; 		pypy3 _gdbm_build.py; 	fi; 	if [ -f _ssl_build.py ]; then 		apt-get install -y --no-install-recommends gcc libc6-dev libssl-dev; 		pypy3 _ssl_build.py; 	fi; 	if [ -f _lzma_build.py ]; then 		apt-get install -y --no-install-recommends gcc libc6-dev liblzma-dev; 		pypy3 _lzma_build.py; 	fi; 	if [ -f _sqlite3_build.py ]; then 		apt-get install -y --no-install-recommends gcc libc6-dev libsqlite3-dev; 		pypy3 _sqlite3_build.py; 	fi; 	if [ -f _tkinter/tklib_build.py ]; then 		apt-get install -y --no-install-recommends gcc libc6-dev tk-dev; 		pypy3 _tkinter/tklib_build.py; 	fi; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	export shellPid="$$"; 	find /opt/pypy -type f -executable -exec ldd '{}' ';' 		| grep -vE 'lib(tcl|tk|X[a-z]*)[0-9]*[.]' 		| awk '/not found/ { print >> "/dev/stderr"; system("kill -9 -$shellPid") } /=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1 || index(so, "/opt/pypy/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -rt dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 	pypy3 --version; 		pypy3 -m ensurepip --default-pip; 	pip --version; 		find /opt/pypy -depth 		\( 			\( -type d -a \( -name test -o -name tests \) \) 			-o 			\( -type f -a \( -name '*.pyc' -o -name '*.pyo' \) \) 		\) -exec rm -rf '{}' + # buildkit
# Fri, 04 Dec 2026 01:19:45 GMT
CMD ["pypy3"]
# Fri, 04 Dec 2026 01:26:01 GMT
ENV HY_VERSION=1.3.1
# Fri, 04 Dec 2026 01:26:01 GMT
ENV HYRULE_VERSION=1.1.0
# Fri, 04 Dec 2026 01:26:01 GMT
RUN pip install --no-cache-dir "hy == $HY_VERSION" "hyrule == $HYRULE_VERSION" # buildkit
# Fri, 04 Dec 2026 01:26:01 GMT
CMD ["hy"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6cb8ef7ba79c518b9b60c8490665464d05886e9dc087d5fb3de01fedb2e6b93e`  
		Last Modified: Fri, 04 Dec 2026 01:19:56 GMT  
		Size: 1.2 MB (1218543 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f698bc49843aabd07b3da80237913dbdee698c3a4859c1b276d856755b762b1`  
		Last Modified: Fri, 04 Dec 2026 01:19:56 GMT  
		Size: 34.3 MB (34264405 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f732f51e02b2187375d5add80a47db7bce86197ced474a9093e8567152a9764c`  
		Last Modified: Fri, 04 Dec 2026 01:26:09 GMT  
		Size: 6.0 MB (5976448 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hylang:1-pypy3.12` - unknown; unknown

```console
$ docker pull hylang@sha256:7d277fcfe30886f1adab51b2e7d2b58c0bf9f3af75a960a0bb6459313155ea3e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2263924 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4ea457d78df65ec0ccb62c8fbf7d7bad661ccd36422c5b0a6df95398fcc04064`

```dockerfile
```

-	Layers:
	-	`sha256:d63b57f70d5b677b4d4440d4065a81bc8298395f3d5b80b81437a22bb25053e0`  
		Last Modified: Fri, 04 Dec 2026 01:26:09 GMT  
		Size: 2.3 MB (2255092 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a948c6c091937c5e2a8029cb74236b3cf694c9cea3948bdc62490c47701a684c`  
		Last Modified: Fri, 04 Dec 2026 01:26:09 GMT  
		Size: 8.8 KB (8832 bytes)  
		MIME: application/vnd.in-toto+json

### `hylang:1-pypy3.12` - linux; arm64 variant v8

```console
$ docker pull hylang@sha256:0894d0f1820ffad97b66dad5ad011a9f46bd6d9a3c89f1fceee346e32e59209f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **69.9 MB (69916837 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3090817b01aa3d3665fc4a25d11685f0213b9af9aee63c8e50d98db9007df8a6`
-	Default Command: `["hy"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Fri, 04 Dec 2026 01:18:47 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates; 	rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 04 Dec 2026 01:19:34 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 01:19:34 GMT
ENV PATH=/opt/pypy/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 04 Dec 2026 01:19:34 GMT
ENV PYPY_VERSION=8.1.1
# Fri, 04 Dec 2026 01:19:34 GMT
RUN set -eux; 		dpkgArch="$(dpkg --print-architecture)"; 	case "${dpkgArch##*-}" in 		'amd64') 			url='https://downloads.python.org/pypy/pypy3.12-v8.1.1-linux64.tar.gz'; 			sha256='19c877d8afcdf15bd7a05cb757ed7a8ad78a2f974cbbef942c3fc7b1c8586b99'; 			;; 		'arm64') 			url='https://downloads.python.org/pypy/pypy3.12-v8.1.1-aarch64.tar.gz'; 			sha256='f1841c126cc6c55eac52832c59c54afd62960f8672fc7a25b872ee1756fdf5d7'; 			;; 		'i386') 			url='https://downloads.python.org/pypy/pypy3.12-v8.1.1-linux32.tar.gz'; 			sha256='ed9106da2db85832a7b8ddbf9d164178f4f5b2da1b909616b8641be3bf7e6b9b'; 			;; 		*) echo >&2 "error: current architecture ($dpkgArch) does not have a corresponding PyPy $PYPY_VERSION binary release"; exit 1 ;; 	esac; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		wget 		libfontconfig1 	; 		wget -O pypy.tar.gz "$url" --progress=dot:giga; 	echo "$sha256 *pypy.tar.gz" | sha256sum --check --strict -; 	mkdir /opt/pypy; 	tar -xzC /opt/pypy --strip-components=1 -f pypy.tar.gz; 	find /opt/pypy/lib* -depth -type d -a \( -name test -o -name tests \) -exec rm -rf '{}' +; 	rm pypy.tar.gz; 		rm -v /opt/pypy/lib/libtk*.so /opt/pypy/lib/libz.so*; 		ln -sv '/opt/pypy/bin/pypy3' /usr/local/bin/; 		pypy3 --version; 		cd /opt/pypy/lib/pypy3.12; 	if [ -f _gdbm_build.py ]; then 		apt-get install -y --no-install-recommends gcc libc6-dev libgdbm-dev; 		pypy3 _gdbm_build.py; 	fi; 	if [ -f _ssl_build.py ]; then 		apt-get install -y --no-install-recommends gcc libc6-dev libssl-dev; 		pypy3 _ssl_build.py; 	fi; 	if [ -f _lzma_build.py ]; then 		apt-get install -y --no-install-recommends gcc libc6-dev liblzma-dev; 		pypy3 _lzma_build.py; 	fi; 	if [ -f _sqlite3_build.py ]; then 		apt-get install -y --no-install-recommends gcc libc6-dev libsqlite3-dev; 		pypy3 _sqlite3_build.py; 	fi; 	if [ -f _tkinter/tklib_build.py ]; then 		apt-get install -y --no-install-recommends gcc libc6-dev tk-dev; 		pypy3 _tkinter/tklib_build.py; 	fi; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	export shellPid="$$"; 	find /opt/pypy -type f -executable -exec ldd '{}' ';' 		| grep -vE 'lib(tcl|tk|X[a-z]*)[0-9]*[.]' 		| awk '/not found/ { print >> "/dev/stderr"; system("kill -9 -$shellPid") } /=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1 || index(so, "/opt/pypy/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -rt dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 	pypy3 --version; 		pypy3 -m ensurepip --default-pip; 	pip --version; 		find /opt/pypy -depth 		\( 			\( -type d -a \( -name test -o -name tests \) \) 			-o 			\( -type f -a \( -name '*.pyc' -o -name '*.pyo' \) \) 		\) -exec rm -rf '{}' + # buildkit
# Fri, 04 Dec 2026 01:19:34 GMT
CMD ["pypy3"]
# Fri, 04 Dec 2026 01:26:32 GMT
ENV HY_VERSION=1.3.1
# Fri, 04 Dec 2026 01:26:32 GMT
ENV HYRULE_VERSION=1.1.0
# Fri, 04 Dec 2026 01:26:32 GMT
RUN pip install --no-cache-dir "hy == $HY_VERSION" "hyrule == $HYRULE_VERSION" # buildkit
# Fri, 04 Dec 2026 01:26:32 GMT
CMD ["hy"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ef4d7691aec7ccafc78fbbac44b46396cf33f4fbac63a37c0ec9c5fa98cacd31`  
		Last Modified: Fri, 04 Dec 2026 01:19:44 GMT  
		Size: 1.2 MB (1200843 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c87470f3f6cdafc19b124c5bc6cff55ebe03af2ae65e1a721cc89507791c0d30`  
		Last Modified: Fri, 04 Dec 2026 01:19:45 GMT  
		Size: 32.5 MB (32541427 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ef8be79535a394cc2cc6895f7b61756a2daea9eb99f96b01aaa11cfed6b87d1d`  
		Last Modified: Fri, 04 Dec 2026 01:26:39 GMT  
		Size: 6.0 MB (5976533 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hylang:1-pypy3.12` - unknown; unknown

```console
$ docker pull hylang@sha256:9eda1dc7accdb8b079dad5e04a9905cb6f88c3cf3da9b468e0e19a1a1a78943a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2264387 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bb5850c2a2f9db1d5288df3dca622e5b18266c5d5a02af9fb706deb00d8b0bdb`

```dockerfile
```

-	Layers:
	-	`sha256:808de854325a975050db4f78692bfa073225ae586d66c9a0c060c54c106d62b0`  
		Last Modified: Fri, 04 Dec 2026 01:26:39 GMT  
		Size: 2.3 MB (2255402 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:31fdb513a42d5a24af5d1791dcabbe09a4d441ce1b9a43ba62aff3b7b2fb6f08`  
		Last Modified: Fri, 04 Dec 2026 01:26:39 GMT  
		Size: 9.0 KB (8985 bytes)  
		MIME: application/vnd.in-toto+json

### `hylang:1-pypy3.12` - linux; 386

```console
$ docker pull hylang@sha256:896241f7e8858469c0814f919a5fe12d6875ed618e218ee0742aacb5c14869e2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **69.6 MB (69568963 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ab54e9e4a6b96600584f73bc03420b41cdcec0d0f4af4061a830f42db0911b95`
-	Default Command: `["hy"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1795392000'
# Fri, 04 Dec 2026 01:18:02 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates; 	rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 04 Dec 2026 01:18:52 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 01:18:52 GMT
ENV PATH=/opt/pypy/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 04 Dec 2026 01:18:52 GMT
ENV PYPY_VERSION=8.1.1
# Fri, 04 Dec 2026 01:18:52 GMT
RUN set -eux; 		dpkgArch="$(dpkg --print-architecture)"; 	case "${dpkgArch##*-}" in 		'amd64') 			url='https://downloads.python.org/pypy/pypy3.12-v8.1.1-linux64.tar.gz'; 			sha256='19c877d8afcdf15bd7a05cb757ed7a8ad78a2f974cbbef942c3fc7b1c8586b99'; 			;; 		'arm64') 			url='https://downloads.python.org/pypy/pypy3.12-v8.1.1-aarch64.tar.gz'; 			sha256='f1841c126cc6c55eac52832c59c54afd62960f8672fc7a25b872ee1756fdf5d7'; 			;; 		'i386') 			url='https://downloads.python.org/pypy/pypy3.12-v8.1.1-linux32.tar.gz'; 			sha256='ed9106da2db85832a7b8ddbf9d164178f4f5b2da1b909616b8641be3bf7e6b9b'; 			;; 		*) echo >&2 "error: current architecture ($dpkgArch) does not have a corresponding PyPy $PYPY_VERSION binary release"; exit 1 ;; 	esac; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		wget 		libfontconfig1 	; 		wget -O pypy.tar.gz "$url" --progress=dot:giga; 	echo "$sha256 *pypy.tar.gz" | sha256sum --check --strict -; 	mkdir /opt/pypy; 	tar -xzC /opt/pypy --strip-components=1 -f pypy.tar.gz; 	find /opt/pypy/lib* -depth -type d -a \( -name test -o -name tests \) -exec rm -rf '{}' +; 	rm pypy.tar.gz; 		rm -v /opt/pypy/lib/libtk*.so /opt/pypy/lib/libz.so*; 		ln -sv '/opt/pypy/bin/pypy3' /usr/local/bin/; 		pypy3 --version; 		cd /opt/pypy/lib/pypy3.12; 	if [ -f _gdbm_build.py ]; then 		apt-get install -y --no-install-recommends gcc libc6-dev libgdbm-dev; 		pypy3 _gdbm_build.py; 	fi; 	if [ -f _ssl_build.py ]; then 		apt-get install -y --no-install-recommends gcc libc6-dev libssl-dev; 		pypy3 _ssl_build.py; 	fi; 	if [ -f _lzma_build.py ]; then 		apt-get install -y --no-install-recommends gcc libc6-dev liblzma-dev; 		pypy3 _lzma_build.py; 	fi; 	if [ -f _sqlite3_build.py ]; then 		apt-get install -y --no-install-recommends gcc libc6-dev libsqlite3-dev; 		pypy3 _sqlite3_build.py; 	fi; 	if [ -f _tkinter/tklib_build.py ]; then 		apt-get install -y --no-install-recommends gcc libc6-dev tk-dev; 		pypy3 _tkinter/tklib_build.py; 	fi; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	export shellPid="$$"; 	find /opt/pypy -type f -executable -exec ldd '{}' ';' 		| grep -vE 'lib(tcl|tk|X[a-z]*)[0-9]*[.]' 		| awk '/not found/ { print >> "/dev/stderr"; system("kill -9 -$shellPid") } /=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1 || index(so, "/opt/pypy/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -rt dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 	pypy3 --version; 		pypy3 -m ensurepip --default-pip; 	pip --version; 		find /opt/pypy -depth 		\( 			\( -type d -a \( -name test -o -name tests \) \) 			-o 			\( -type f -a \( -name '*.pyc' -o -name '*.pyo' \) \) 		\) -exec rm -rf '{}' + # buildkit
# Fri, 04 Dec 2026 01:18:52 GMT
CMD ["pypy3"]
# Fri, 04 Dec 2026 01:22:45 GMT
ENV HY_VERSION=1.3.1
# Fri, 04 Dec 2026 01:22:45 GMT
ENV HYRULE_VERSION=1.1.0
# Fri, 04 Dec 2026 01:22:45 GMT
RUN pip install --no-cache-dir "hy == $HY_VERSION" "hyrule == $HYRULE_VERSION" # buildkit
# Fri, 04 Dec 2026 01:22:45 GMT
CMD ["hy"]
```

-	Layers:
	-	`sha256:7fb9e5f471a439ab129e9fe258623bccb6c4da1d0313890202b55fd6b5839533`  
		Last Modified: Tue, 24 Nov 2026 03:40:30 GMT  
		Size: 31.4 MB (31357919 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8befc5668125a4b85f6569567b7aed004dbad8693cd9ac38deb65a01ec84a845`  
		Last Modified: Fri, 04 Dec 2026 01:19:02 GMT  
		Size: 1.2 MB (1227127 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:25dd863899f882163545fcca1652bd0cdd872342dc5cfe2932e83954e46611dc`  
		Last Modified: Fri, 04 Dec 2026 01:19:03 GMT  
		Size: 31.0 MB (31007532 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:173f9fbd34f0f133e6d1d1ded35482bdc33f47af031c9843c672235ae5966282`  
		Last Modified: Fri, 04 Dec 2026 01:22:52 GMT  
		Size: 6.0 MB (5976385 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hylang:1-pypy3.12` - unknown; unknown

```console
$ docker pull hylang@sha256:fcf20488a475edd5417d9efa2d4b11a7ad3892eba56e2f7dfaad946c77ab2205
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2261026 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6bebcb770603dc82bd01ea2ba7d0950edd43b772792aa53f46b2e6a0be98711b`

```dockerfile
```

-	Layers:
	-	`sha256:4191e15d104a17b5c851cabed2ee84335065e09b6a5b6fc09e3d9553b26966ee`  
		Last Modified: Fri, 04 Dec 2026 01:22:52 GMT  
		Size: 2.3 MB (2252245 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7583efe07e972b7ef08757559d9a8b81c782ab6cf0989595436819f5e775b3c0`  
		Last Modified: Fri, 04 Dec 2026 01:22:52 GMT  
		Size: 8.8 KB (8781 bytes)  
		MIME: application/vnd.in-toto+json

### `hylang:1-pypy3.12` - windows version 10.0.26100.33828; amd64

```console
$ docker pull hylang@sha256:03ef0adc32aab0dd1d02fadfa6efb369ce263df93883078f6c1b4b5a3056bfff
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 GB (2481814006 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:11d4f9e91f2e46150194ad0375f4df2aaebb47d003e7850f907d7ac00afb36b4`
-	Default Command: `["hy"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Sun, 11 Jan 2026 09:57:36 GMT
RUN Apply image 10.0.26100.32230
# Wed, 11 Nov 2026 23:09:50 GMT
RUN Install update 10.0.26100.33828
# Fri, 04 Dec 2026 01:20:10 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Fri, 04 Dec 2026 01:21:41 GMT
RUN $newPath = ('C:\pypy;C:\pypy\Scripts;{0}' -f $env:PATH); 	Write-Host ('Updating PATH: {0}' -f $newPath); 	[Environment]::SetEnvironmentVariable('PATH', $newPath, [EnvironmentVariableTarget]::Machine); 	Write-Host 'Complete.'
# Fri, 04 Dec 2026 01:22:24 GMT
RUN $url = 'https://download.microsoft.com/download/6/A/A/6AA4EDFF-645B-48C5-81CC-ED5963AEAD48/vc_redist.x64.exe'; 	Write-Host ('Downloading {0} ...' -f $url); 	Invoke-WebRequest -Uri $url -OutFile 'vc.exe'; 		$sha256 = 'da66717784c192f1004e856bbcf7b3e13b7bf3ea45932c48e4c9b9a50ca80965'; 	Write-Host ('Verifying sha256 ({0}) ...' -f $sha256); 	if ((Get-FileHash vc.exe -Algorithm sha256).Hash -ne $sha256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Installing ...'; 	Start-Process 		-NoNewWindow 		-Wait 		-FilePath .\vc.exe 		-ArgumentList @( 			'/install', 			'/quiet', 			'/norestart' 		); 		Write-Host 'Removing ...'; 	Remove-Item vc.exe -Force; 		Write-Host 'Complete.'
# Fri, 04 Dec 2026 01:22:26 GMT
ENV PYPY_VERSION=8.1.1
# Fri, 04 Dec 2026 01:23:44 GMT
RUN $url = 'https://downloads.python.org/pypy/pypy3.12-v8.1.1-win64.zip'; 	Write-Host ('Downloading {0} ...' -f $url); 	Invoke-WebRequest -Uri $url -OutFile 'pypy.zip'; 		$sha256 = '39b99a9d44966eb7e3daddb62263667d36015d8a6cb781f66a98e9e5c6791db7'; 	Write-Host ('Verifying sha256 ({0}) ...' -f $sha256); 	if ((Get-FileHash pypy.zip -Algorithm sha256).Hash -ne $sha256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Expanding ...'; 	Expand-Archive pypy.zip -DestinationPath C:\; 		Write-Host 'Removing ...'; 	Remove-Item pypy.zip -Force; 		Write-Host 'Renaming ...'; 	Rename-Item -Path C:\pypy3.12-v8.1.1-win64 -NewName C:\pypy; 		Write-Host 'Verifying install ("pypy --version") ...'; 	pypy --version; 		Write-Host 'Installing pip ...'; 	pypy -m ensurepip --default-pip; 		Write-Host 'Verifying pip install ...'; 	pip --version; 		Write-Host 'Cleanup install ...'; 	Get-ChildItem 		-Path C:\pypy 		-Include @( 'test', 'tests' ) 		-Directory 		-Recurse 		| Remove-Item -Force -Recurse; 	Get-ChildItem 		-Path C:\pypy 		-Include @( '*.pyc', '*.pyo' ) 		-File 		-Recurse 		| Remove-Item -Force; 		Write-Host 'Complete.'
# Fri, 04 Dec 2026 01:23:45 GMT
CMD ["pypy"]
# Fri, 04 Dec 2026 02:13:26 GMT
ENV HY_VERSION=1.3.1
# Fri, 04 Dec 2026 02:13:29 GMT
ENV HYRULE_VERSION=1.1.0
# Fri, 04 Dec 2026 02:15:25 GMT
RUN pip install --no-cache-dir ('hy == {0}' -f $env:HY_VERSION) ('hyrule == {0}' -f $env:HYRULE_VERSION)
# Fri, 04 Dec 2026 02:15:26 GMT
CMD ["hy"]
```

-	Layers:
	-	`sha256:0938cf51b672b81c9804d1d5f0c57031c931f41b279270e84820c63642d6a3bd`  
		Last Modified: Tue, 10 Feb 2026 18:56:17 GMT  
		Size: 1.5 GB (1523059351 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:9defc15cca887258ad49b1f75aa00c54b7a6a070717bc0cd09bcae97046b4b3c`  
		Last Modified: Fri, 13 Nov 2026 18:53:03 GMT  
		Size: 884.0 MB (884008369 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:96919c6048490a5c62af597215cdc80ea03a8b58e6f1f0d47273a70b31e601ee`  
		Last Modified: Fri, 04 Dec 2026 01:23:58 GMT  
		Size: 1.3 KB (1304 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:9637ada17c897b76a0164d90fc598cf6e4d8ebb936055df7b4f24337052db93d`  
		Last Modified: Fri, 04 Dec 2026 01:23:57 GMT  
		Size: 377.5 KB (377477 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:9fcc55bfb41619ea88b4745d4bf7032e9067ce5a9670ce8feb72268cc0d6687a`  
		Last Modified: Fri, 04 Dec 2026 01:24:03 GMT  
		Size: 24.4 MB (24435273 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:d0ab11af021e2115fff8bc1513b7ac7e6bd075540028f26737c7d2641ffeb019`  
		Last Modified: Fri, 04 Dec 2026 01:23:56 GMT  
		Size: 1.3 KB (1261 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:cd041bdc46c50cb1603a9f24f63006fcdf34718e666bfc242cbdce548a76393d`  
		Last Modified: Fri, 04 Dec 2026 01:24:02 GMT  
		Size: 43.2 MB (43249860 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:f1b3a2115d4adf7989e2be850f4b829690c9cf575771d175e0294d8eeaecb089`  
		Last Modified: Fri, 04 Dec 2026 01:23:56 GMT  
		Size: 1.3 KB (1306 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:6011e5e75ba6e16c3c431a4c16674d1524360137268d20c04955f7a59a7ef691`  
		Last Modified: Fri, 04 Dec 2026 02:15:30 GMT  
		Size: 1.3 KB (1286 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:78ccd7e2a88064d58f51f0ab5c9aaf7dd87661d45daf8429974a4f05504ff04b`  
		Last Modified: Fri, 04 Dec 2026 02:15:30 GMT  
		Size: 1.3 KB (1297 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:bb2bf5bfb069bca5c975edb68bd0e25e0f1fc4dd74d498718739134d9ba05781`  
		Last Modified: Fri, 04 Dec 2026 02:15:31 GMT  
		Size: 6.7 MB (6675938 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:c3b33993a83bf04e15e2baa031fe2ca2d185f77d9286f39a745aaa572da9d6cb`  
		Last Modified: Fri, 04 Dec 2026 02:15:31 GMT  
		Size: 1.3 KB (1284 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip

### `hylang:1-pypy3.12` - windows version 10.0.20348.5873; amd64

```console
$ docker pull hylang@sha256:fc4daadaea93356391419daf59933a7fe5e072e106a54e3a4a3bcd15b9cdbbdf
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 GB (2297463967 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:59708e2c263fbe4d08567bb2cc345ea75d78560754cbaf661cdd4c94440b56c7`
-	Default Command: `["hy"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Thu, 09 Oct 2025 07:51:18 GMT
RUN Apply image 10.0.20348.4294
# Thu, 12 Nov 2026 02:40:01 GMT
RUN Install update 10.0.20348.5873
# Fri, 04 Dec 2026 01:20:55 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Fri, 04 Dec 2026 01:22:23 GMT
RUN $newPath = ('C:\pypy;C:\pypy\Scripts;{0}' -f $env:PATH); 	Write-Host ('Updating PATH: {0}' -f $newPath); 	[Environment]::SetEnvironmentVariable('PATH', $newPath, [EnvironmentVariableTarget]::Machine); 	Write-Host 'Complete.'
# Fri, 04 Dec 2026 01:23:08 GMT
RUN $url = 'https://download.microsoft.com/download/6/A/A/6AA4EDFF-645B-48C5-81CC-ED5963AEAD48/vc_redist.x64.exe'; 	Write-Host ('Downloading {0} ...' -f $url); 	Invoke-WebRequest -Uri $url -OutFile 'vc.exe'; 		$sha256 = 'da66717784c192f1004e856bbcf7b3e13b7bf3ea45932c48e4c9b9a50ca80965'; 	Write-Host ('Verifying sha256 ({0}) ...' -f $sha256); 	if ((Get-FileHash vc.exe -Algorithm sha256).Hash -ne $sha256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Installing ...'; 	Start-Process 		-NoNewWindow 		-Wait 		-FilePath .\vc.exe 		-ArgumentList @( 			'/install', 			'/quiet', 			'/norestart' 		); 		Write-Host 'Removing ...'; 	Remove-Item vc.exe -Force; 		Write-Host 'Complete.'
# Fri, 04 Dec 2026 01:23:09 GMT
ENV PYPY_VERSION=8.1.1
# Fri, 04 Dec 2026 01:24:10 GMT
RUN $url = 'https://downloads.python.org/pypy/pypy3.12-v8.1.1-win64.zip'; 	Write-Host ('Downloading {0} ...' -f $url); 	Invoke-WebRequest -Uri $url -OutFile 'pypy.zip'; 		$sha256 = '39b99a9d44966eb7e3daddb62263667d36015d8a6cb781f66a98e9e5c6791db7'; 	Write-Host ('Verifying sha256 ({0}) ...' -f $sha256); 	if ((Get-FileHash pypy.zip -Algorithm sha256).Hash -ne $sha256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Expanding ...'; 	Expand-Archive pypy.zip -DestinationPath C:\; 		Write-Host 'Removing ...'; 	Remove-Item pypy.zip -Force; 		Write-Host 'Renaming ...'; 	Rename-Item -Path C:\pypy3.12-v8.1.1-win64 -NewName C:\pypy; 		Write-Host 'Verifying install ("pypy --version") ...'; 	pypy --version; 		Write-Host 'Installing pip ...'; 	pypy -m ensurepip --default-pip; 		Write-Host 'Verifying pip install ...'; 	pip --version; 		Write-Host 'Cleanup install ...'; 	Get-ChildItem 		-Path C:\pypy 		-Include @( 'test', 'tests' ) 		-Directory 		-Recurse 		| Remove-Item -Force -Recurse; 	Get-ChildItem 		-Path C:\pypy 		-Include @( '*.pyc', '*.pyo' ) 		-File 		-Recurse 		| Remove-Item -Force; 		Write-Host 'Complete.'
# Fri, 04 Dec 2026 01:24:11 GMT
CMD ["pypy"]
# Fri, 04 Dec 2026 02:13:21 GMT
ENV HY_VERSION=1.3.1
# Fri, 04 Dec 2026 02:13:25 GMT
ENV HYRULE_VERSION=1.1.0
# Fri, 04 Dec 2026 02:15:24 GMT
RUN pip install --no-cache-dir ('hy == {0}' -f $env:HY_VERSION) ('hyrule == {0}' -f $env:HYRULE_VERSION)
# Fri, 04 Dec 2026 02:15:25 GMT
CMD ["hy"]
```

-	Layers:
	-	`sha256:3cc21a1b754848d23f00aa65cb94ec34c9a5dc6028b3aada42039c824738d02f`  
		Last Modified: Tue, 14 Oct 2025 18:58:34 GMT  
		Size: 1.5 GB (1489019076 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:514cbd3dfae445158cf4fa5649b0749cf2aab51510ffee9cbb4a56b3d3adc7d4`  
		Last Modified: Fri, 13 Nov 2026 18:51:30 GMT  
		Size: 757.1 MB (757071602 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:390b03a86edb8041758a069acc736acee15048fe46e9ce60c23e47622c6fce6e`  
		Last Modified: Fri, 04 Dec 2026 01:24:19 GMT  
		Size: 1.3 KB (1324 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:73fcbb7b4efaf7f464fd02ea344b6a22bad1159aa707ca101fbe4b80c1269756`  
		Last Modified: Fri, 04 Dec 2026 01:24:18 GMT  
		Size: 360.2 KB (360151 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:34a83e4f57ad424aa8e1d346e3ce2cc85ffdd89696d10aa96623c994fc383135`  
		Last Modified: Fri, 04 Dec 2026 01:24:24 GMT  
		Size: 15.5 MB (15500020 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:0bf6a2d1f5ab6e32d2793399633a4d4cf5809193a122d36f22c7953667c0a8de`  
		Last Modified: Fri, 04 Dec 2026 01:24:18 GMT  
		Size: 1.3 KB (1321 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:f8a8b44de47e99c6356b82f5038967dab5c7b2f0ff6cd763bab6fc3d688a873e`  
		Last Modified: Fri, 04 Dec 2026 01:24:22 GMT  
		Size: 28.9 MB (28886367 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:e42c690ed12cf0042d27708d3a6af9cf179a1a7ba73b4b26a39007790a0704db`  
		Last Modified: Fri, 04 Dec 2026 01:24:18 GMT  
		Size: 1.3 KB (1333 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:3bd11df0859a4983cc88d763af0485ddb6dccd65e49e4c3698390543c0be2f3a`  
		Last Modified: Fri, 04 Dec 2026 02:15:30 GMT  
		Size: 1.3 KB (1315 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:58de704eba1e5bd4341dd5c2c98ec4746a27cf4c703e1bd8615c4f1ba7ea01a7`  
		Last Modified: Fri, 04 Dec 2026 02:15:30 GMT  
		Size: 1.3 KB (1297 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:831cd875ddc3bf506baff9eff18655c9db807e5cd18d67816e2d90590d0d4386`  
		Last Modified: Fri, 04 Dec 2026 02:15:31 GMT  
		Size: 6.6 MB (6618873 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:f350ee33fc8676cf21a29d3f3bb2c8d485b73b943ce6276bfb72e1b712170878`  
		Last Modified: Fri, 04 Dec 2026 02:15:30 GMT  
		Size: 1.3 KB (1288 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
