## `hylang:1-pypy3.12-bookworm`

```console
$ docker pull hylang@sha256:8895fdecfe4bfaaf72be6b41c4825d32ff653fe7454f317567c901ea4a67c5cd
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown

### `hylang:1-pypy3.12-bookworm` - linux; amd64

```console
$ docker pull hylang@sha256:0f0d286f645f90bec8468e72b8b82f5048ff772fa1ac39cb2f385fa13a15e131
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **72.3 MB (72294074 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9e9e17d95f1a7af8db2b0925b2446498e6d8017ab96c0d5998b54e49da51d82e`
-	Default Command: `["hy"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Fri, 04 Dec 2026 01:19:09 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates; 	rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 04 Dec 2026 01:19:50 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 01:19:50 GMT
ENV PATH=/opt/pypy/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 04 Dec 2026 01:19:50 GMT
ENV PYPY_VERSION=8.1.1
# Fri, 04 Dec 2026 01:19:50 GMT
RUN set -eux; 		dpkgArch="$(dpkg --print-architecture)"; 	case "${dpkgArch##*-}" in 		'amd64') 			url='https://downloads.python.org/pypy/pypy3.12-v8.1.1-linux64.tar.gz'; 			sha256='19c877d8afcdf15bd7a05cb757ed7a8ad78a2f974cbbef942c3fc7b1c8586b99'; 			;; 		'arm64') 			url='https://downloads.python.org/pypy/pypy3.12-v8.1.1-aarch64.tar.gz'; 			sha256='f1841c126cc6c55eac52832c59c54afd62960f8672fc7a25b872ee1756fdf5d7'; 			;; 		'i386') 			url='https://downloads.python.org/pypy/pypy3.12-v8.1.1-linux32.tar.gz'; 			sha256='ed9106da2db85832a7b8ddbf9d164178f4f5b2da1b909616b8641be3bf7e6b9b'; 			;; 		*) echo >&2 "error: current architecture ($dpkgArch) does not have a corresponding PyPy $PYPY_VERSION binary release"; exit 1 ;; 	esac; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		wget 		libfontconfig1 	; 		wget -O pypy.tar.gz "$url" --progress=dot:giga; 	echo "$sha256 *pypy.tar.gz" | sha256sum --check --strict -; 	mkdir /opt/pypy; 	tar -xzC /opt/pypy --strip-components=1 -f pypy.tar.gz; 	find /opt/pypy/lib* -depth -type d -a \( -name test -o -name tests \) -exec rm -rf '{}' +; 	rm pypy.tar.gz; 		rm -v /opt/pypy/lib/libtk*.so /opt/pypy/lib/libz.so*; 		ln -sv '/opt/pypy/bin/pypy3' /usr/local/bin/; 		pypy3 --version; 		cd /opt/pypy/lib/pypy3.12; 	if [ -f _gdbm_build.py ]; then 		apt-get install -y --no-install-recommends gcc libc6-dev libgdbm-dev; 		pypy3 _gdbm_build.py; 	fi; 	if [ -f _ssl_build.py ]; then 		apt-get install -y --no-install-recommends gcc libc6-dev libssl-dev; 		pypy3 _ssl_build.py; 	fi; 	if [ -f _lzma_build.py ]; then 		apt-get install -y --no-install-recommends gcc libc6-dev liblzma-dev; 		pypy3 _lzma_build.py; 	fi; 	if [ -f _sqlite3_build.py ]; then 		apt-get install -y --no-install-recommends gcc libc6-dev libsqlite3-dev; 		pypy3 _sqlite3_build.py; 	fi; 	if [ -f _tkinter/tklib_build.py ]; then 		apt-get install -y --no-install-recommends gcc libc6-dev tk-dev; 		pypy3 _tkinter/tklib_build.py; 	fi; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	export shellPid="$$"; 	find /opt/pypy -type f -executable -exec ldd '{}' ';' 		| grep -vE 'lib(tcl|tk|X[a-z]*)[0-9]*[.]' 		| awk '/not found/ { print >> "/dev/stderr"; system("kill -9 -$shellPid") } /=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1 || index(so, "/opt/pypy/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -rt dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 	pypy3 --version; 		pypy3 -m ensurepip --default-pip; 	pip --version; 		find /opt/pypy -depth 		\( 			\( -type d -a \( -name test -o -name tests \) \) 			-o 			\( -type f -a \( -name '*.pyc' -o -name '*.pyo' \) \) 		\) -exec rm -rf '{}' + # buildkit
# Fri, 04 Dec 2026 01:19:50 GMT
CMD ["pypy3"]
# Fri, 04 Dec 2026 01:26:11 GMT
ENV HY_VERSION=1.3.1
# Fri, 04 Dec 2026 01:26:11 GMT
ENV HYRULE_VERSION=1.1.0
# Fri, 04 Dec 2026 01:26:11 GMT
RUN pip install --no-cache-dir "hy == $HY_VERSION" "hyrule == $HYRULE_VERSION" # buildkit
# Fri, 04 Dec 2026 01:26:11 GMT
CMD ["hy"]
```

-	Layers:
	-	`sha256:b1dd3d113aab1041fd80cc61d9db7ffbc058f756bf46fc149a0d9aa8b85935f4`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 28.2 MB (28247960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a72655552edfa65db238c8845e609538e51f2132d391387e7caefd8db8b026c7`  
		Last Modified: Fri, 04 Dec 2026 01:20:01 GMT  
		Size: 3.3 MB (3330172 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:68240be3853ae657a4923e15e2545491358485cd9d0baacab7e0dd6dc7bd13c5`  
		Last Modified: Fri, 04 Dec 2026 01:20:02 GMT  
		Size: 34.7 MB (34739433 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b7c064424bd3241994f04f404816c62a18f793e24455bad50b964041e41dee35`  
		Last Modified: Fri, 04 Dec 2026 01:26:19 GMT  
		Size: 6.0 MB (5976509 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hylang:1-pypy3.12-bookworm` - unknown; unknown

```console
$ docker pull hylang@sha256:a0679ba508d44337261c25427063bece0fd1671a67c773538892e66dca6b751e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2649080 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:439b322bb7d65dcd2f34871781184733fb88b91d073b10497ba8f38408502ee3`

```dockerfile
```

-	Layers:
	-	`sha256:4c10c4a6f00febe8340881e53b834777fc1f433695d7ca6dd5cb47919ee9a3c6`  
		Last Modified: Fri, 04 Dec 2026 01:26:19 GMT  
		Size: 2.6 MB (2641453 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:dcd03a8285d997f077327cc28fa5ebfab1d03c3e83872cd463ac41085a792e17`  
		Last Modified: Fri, 04 Dec 2026 01:26:19 GMT  
		Size: 7.6 KB (7627 bytes)  
		MIME: application/vnd.in-toto+json

### `hylang:1-pypy3.12-bookworm` - linux; arm64 variant v8

```console
$ docker pull hylang@sha256:4089cb1215502346ce3e73730dfc5aaacfc8c7f0b70efa6de95dad7330aa8d45
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **70.3 MB (70292705 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:904b005bbb1b7a3e536895bfc44143f018fc2f5c77f15e72428ce8c6a82e7922`
-	Default Command: `["hy"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Fri, 04 Dec 2026 01:18:57 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates; 	rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 04 Dec 2026 01:19:40 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 01:19:40 GMT
ENV PATH=/opt/pypy/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 04 Dec 2026 01:19:40 GMT
ENV PYPY_VERSION=8.1.1
# Fri, 04 Dec 2026 01:19:40 GMT
RUN set -eux; 		dpkgArch="$(dpkg --print-architecture)"; 	case "${dpkgArch##*-}" in 		'amd64') 			url='https://downloads.python.org/pypy/pypy3.12-v8.1.1-linux64.tar.gz'; 			sha256='19c877d8afcdf15bd7a05cb757ed7a8ad78a2f974cbbef942c3fc7b1c8586b99'; 			;; 		'arm64') 			url='https://downloads.python.org/pypy/pypy3.12-v8.1.1-aarch64.tar.gz'; 			sha256='f1841c126cc6c55eac52832c59c54afd62960f8672fc7a25b872ee1756fdf5d7'; 			;; 		'i386') 			url='https://downloads.python.org/pypy/pypy3.12-v8.1.1-linux32.tar.gz'; 			sha256='ed9106da2db85832a7b8ddbf9d164178f4f5b2da1b909616b8641be3bf7e6b9b'; 			;; 		*) echo >&2 "error: current architecture ($dpkgArch) does not have a corresponding PyPy $PYPY_VERSION binary release"; exit 1 ;; 	esac; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		wget 		libfontconfig1 	; 		wget -O pypy.tar.gz "$url" --progress=dot:giga; 	echo "$sha256 *pypy.tar.gz" | sha256sum --check --strict -; 	mkdir /opt/pypy; 	tar -xzC /opt/pypy --strip-components=1 -f pypy.tar.gz; 	find /opt/pypy/lib* -depth -type d -a \( -name test -o -name tests \) -exec rm -rf '{}' +; 	rm pypy.tar.gz; 		rm -v /opt/pypy/lib/libtk*.so /opt/pypy/lib/libz.so*; 		ln -sv '/opt/pypy/bin/pypy3' /usr/local/bin/; 		pypy3 --version; 		cd /opt/pypy/lib/pypy3.12; 	if [ -f _gdbm_build.py ]; then 		apt-get install -y --no-install-recommends gcc libc6-dev libgdbm-dev; 		pypy3 _gdbm_build.py; 	fi; 	if [ -f _ssl_build.py ]; then 		apt-get install -y --no-install-recommends gcc libc6-dev libssl-dev; 		pypy3 _ssl_build.py; 	fi; 	if [ -f _lzma_build.py ]; then 		apt-get install -y --no-install-recommends gcc libc6-dev liblzma-dev; 		pypy3 _lzma_build.py; 	fi; 	if [ -f _sqlite3_build.py ]; then 		apt-get install -y --no-install-recommends gcc libc6-dev libsqlite3-dev; 		pypy3 _sqlite3_build.py; 	fi; 	if [ -f _tkinter/tklib_build.py ]; then 		apt-get install -y --no-install-recommends gcc libc6-dev tk-dev; 		pypy3 _tkinter/tklib_build.py; 	fi; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	export shellPid="$$"; 	find /opt/pypy -type f -executable -exec ldd '{}' ';' 		| grep -vE 'lib(tcl|tk|X[a-z]*)[0-9]*[.]' 		| awk '/not found/ { print >> "/dev/stderr"; system("kill -9 -$shellPid") } /=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1 || index(so, "/opt/pypy/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -rt dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 	pypy3 --version; 		pypy3 -m ensurepip --default-pip; 	pip --version; 		find /opt/pypy -depth 		\( 			\( -type d -a \( -name test -o -name tests \) \) 			-o 			\( -type f -a \( -name '*.pyc' -o -name '*.pyo' \) \) 		\) -exec rm -rf '{}' + # buildkit
# Fri, 04 Dec 2026 01:19:40 GMT
CMD ["pypy3"]
# Fri, 04 Dec 2026 01:26:42 GMT
ENV HY_VERSION=1.3.1
# Fri, 04 Dec 2026 01:26:42 GMT
ENV HYRULE_VERSION=1.1.0
# Fri, 04 Dec 2026 01:26:42 GMT
RUN pip install --no-cache-dir "hy == $HY_VERSION" "hyrule == $HYRULE_VERSION" # buildkit
# Fri, 04 Dec 2026 01:26:42 GMT
CMD ["hy"]
```

-	Layers:
	-	`sha256:7f1aa0b5c351d0542b2066749ed47608e5873bcdd1fd14f4df6f0a05cac02f8e`  
		Last Modified: Tue, 24 Nov 2026 03:40:09 GMT  
		Size: 28.1 MB (28144305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5214d297119c7f9809783a670f20012341a7ca67cbcbe9aac0843719664b6634`  
		Last Modified: Fri, 04 Dec 2026 01:19:52 GMT  
		Size: 3.2 MB (3161003 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:57e720172ff1008695b3aa3d2d4566a040059a9814825d1cd4ae8726d01f77e7`  
		Last Modified: Fri, 04 Dec 2026 01:19:52 GMT  
		Size: 33.0 MB (33010938 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a3e7fba789b1e048b7835e457a4e78d438f2db9738bfd2510b3430a18f9a2527`  
		Last Modified: Fri, 04 Dec 2026 01:26:50 GMT  
		Size: 6.0 MB (5976459 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hylang:1-pypy3.12-bookworm` - unknown; unknown

```console
$ docker pull hylang@sha256:e1ed1bc74cf6547ffc77331af431912926af7248a8c786e570de90fab0c82eae
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2649455 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b27b1aa7c54f6aba4b4337b154d03574636e2f609fc1549a4773854a70307fba`

```dockerfile
```

-	Layers:
	-	`sha256:b0586ed7a35f0bb9283f16e4f1a276c09548449d3196acf5ed2640635f5c22e3`  
		Last Modified: Fri, 04 Dec 2026 01:26:50 GMT  
		Size: 2.6 MB (2641724 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:43d10fc7016f760b9b4ee1d33e6f90d07072557201392f0b2ff75948a8132208`  
		Last Modified: Fri, 04 Dec 2026 01:26:50 GMT  
		Size: 7.7 KB (7731 bytes)  
		MIME: application/vnd.in-toto+json

### `hylang:1-pypy3.12-bookworm` - linux; 386

```console
$ docker pull hylang@sha256:099a0db32fce8e7dc7bc3c6dc5273ca27da34b2e23461b14644ecb84e54dff82
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **70.1 MB (70118559 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:89abd65d24b66d2348e389a4d534b884c305a5fc87ad77803500552b75dd28e6`
-	Default Command: `["hy"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'bookworm' '@1795392000'
# Fri, 04 Dec 2026 01:18:01 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates; 	rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 04 Dec 2026 01:18:47 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 01:18:47 GMT
ENV PATH=/opt/pypy/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 04 Dec 2026 01:18:47 GMT
ENV PYPY_VERSION=8.1.1
# Fri, 04 Dec 2026 01:18:47 GMT
RUN set -eux; 		dpkgArch="$(dpkg --print-architecture)"; 	case "${dpkgArch##*-}" in 		'amd64') 			url='https://downloads.python.org/pypy/pypy3.12-v8.1.1-linux64.tar.gz'; 			sha256='19c877d8afcdf15bd7a05cb757ed7a8ad78a2f974cbbef942c3fc7b1c8586b99'; 			;; 		'arm64') 			url='https://downloads.python.org/pypy/pypy3.12-v8.1.1-aarch64.tar.gz'; 			sha256='f1841c126cc6c55eac52832c59c54afd62960f8672fc7a25b872ee1756fdf5d7'; 			;; 		'i386') 			url='https://downloads.python.org/pypy/pypy3.12-v8.1.1-linux32.tar.gz'; 			sha256='ed9106da2db85832a7b8ddbf9d164178f4f5b2da1b909616b8641be3bf7e6b9b'; 			;; 		*) echo >&2 "error: current architecture ($dpkgArch) does not have a corresponding PyPy $PYPY_VERSION binary release"; exit 1 ;; 	esac; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		wget 		libfontconfig1 	; 		wget -O pypy.tar.gz "$url" --progress=dot:giga; 	echo "$sha256 *pypy.tar.gz" | sha256sum --check --strict -; 	mkdir /opt/pypy; 	tar -xzC /opt/pypy --strip-components=1 -f pypy.tar.gz; 	find /opt/pypy/lib* -depth -type d -a \( -name test -o -name tests \) -exec rm -rf '{}' +; 	rm pypy.tar.gz; 		rm -v /opt/pypy/lib/libtk*.so /opt/pypy/lib/libz.so*; 		ln -sv '/opt/pypy/bin/pypy3' /usr/local/bin/; 		pypy3 --version; 		cd /opt/pypy/lib/pypy3.12; 	if [ -f _gdbm_build.py ]; then 		apt-get install -y --no-install-recommends gcc libc6-dev libgdbm-dev; 		pypy3 _gdbm_build.py; 	fi; 	if [ -f _ssl_build.py ]; then 		apt-get install -y --no-install-recommends gcc libc6-dev libssl-dev; 		pypy3 _ssl_build.py; 	fi; 	if [ -f _lzma_build.py ]; then 		apt-get install -y --no-install-recommends gcc libc6-dev liblzma-dev; 		pypy3 _lzma_build.py; 	fi; 	if [ -f _sqlite3_build.py ]; then 		apt-get install -y --no-install-recommends gcc libc6-dev libsqlite3-dev; 		pypy3 _sqlite3_build.py; 	fi; 	if [ -f _tkinter/tklib_build.py ]; then 		apt-get install -y --no-install-recommends gcc libc6-dev tk-dev; 		pypy3 _tkinter/tklib_build.py; 	fi; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	export shellPid="$$"; 	find /opt/pypy -type f -executable -exec ldd '{}' ';' 		| grep -vE 'lib(tcl|tk|X[a-z]*)[0-9]*[.]' 		| awk '/not found/ { print >> "/dev/stderr"; system("kill -9 -$shellPid") } /=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1 || index(so, "/opt/pypy/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -rt dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 	pypy3 --version; 		pypy3 -m ensurepip --default-pip; 	pip --version; 		find /opt/pypy -depth 		\( 			\( -type d -a \( -name test -o -name tests \) \) 			-o 			\( -type f -a \( -name '*.pyc' -o -name '*.pyo' \) \) 		\) -exec rm -rf '{}' + # buildkit
# Fri, 04 Dec 2026 01:18:47 GMT
CMD ["pypy3"]
# Fri, 04 Dec 2026 01:22:49 GMT
ENV HY_VERSION=1.3.1
# Fri, 04 Dec 2026 01:22:49 GMT
ENV HYRULE_VERSION=1.1.0
# Fri, 04 Dec 2026 01:22:49 GMT
RUN pip install --no-cache-dir "hy == $HY_VERSION" "hyrule == $HYRULE_VERSION" # buildkit
# Fri, 04 Dec 2026 01:22:49 GMT
CMD ["hy"]
```

-	Layers:
	-	`sha256:1cde02d171534450b668912ef8ef66ab259bfca33204cf933a2860bfd06fe63b`  
		Last Modified: Tue, 24 Nov 2026 03:40:03 GMT  
		Size: 29.2 MB (29239212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48af7684ccff791a3d60195d0299bde71b85d4e748f080d875c01eea04bc92bc`  
		Last Modified: Fri, 04 Dec 2026 01:18:57 GMT  
		Size: 3.3 MB (3328986 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ea41136ac13f2bf763548b88ed30824d40e571d06ac9ae9da3a2292d9fbc8aba`  
		Last Modified: Fri, 04 Dec 2026 01:18:58 GMT  
		Size: 31.6 MB (31573998 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:69988fe512832b5be509113b8ad0662552257767b7c4eaa8abcdf3739f109cb6`  
		Last Modified: Fri, 04 Dec 2026 01:22:57 GMT  
		Size: 6.0 MB (5976363 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hylang:1-pypy3.12-bookworm` - unknown; unknown

```console
$ docker pull hylang@sha256:d4a0b0500631c4c23d850fb20d9341a82fa9c926de0a42343b7a84dc115ed3a5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.6 MB (2646203 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dd3369a13a51ed7bb229c06b7560bb77e6d1173e81d8e557f446b49a938e8fcc`

```dockerfile
```

-	Layers:
	-	`sha256:c257760591b5e4745ae16d6df52df04cc4c068db3888c5d9db452d28c8620f89`  
		Last Modified: Fri, 04 Dec 2026 01:22:57 GMT  
		Size: 2.6 MB (2638608 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:caab40862b87474c67a61196ac70db58156d89267a1835a311a61e6752a5a20f`  
		Last Modified: Fri, 04 Dec 2026 01:22:57 GMT  
		Size: 7.6 KB (7595 bytes)  
		MIME: application/vnd.in-toto+json
