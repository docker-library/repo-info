## `hylang:1-pypy3.12`

```console
$ docker pull hylang@sha256:f7c499e59ccf38356ab08d5e292f0ba161af54c529459152e5f85febd1a4aa75
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 8
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown
	-	windows version 10.0.26100.34034; amd64
	-	windows version 10.0.20348.6019; amd64

### `hylang:1-pypy3.12` - linux; amd64

```console
$ docker pull hylang@sha256:89facf318611217122942f842bd653e8ea2ed4b6e30af64d52140cc8e1baf9cb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **80.2 MB (80207582 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1bb2f6f916bfa20f7c0a0c4ed4c6eef4cb063e3bba05cb525792dd09e383c9a7`
-	Default Command: `["hy"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Tue, 08 Dec 2026 19:51:36 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 08 Dec 2026 19:52:16 GMT
ENV LANG=C.UTF-8
# Tue, 08 Dec 2026 19:52:16 GMT
ENV PATH=/opt/pypy/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 19:52:16 GMT
ENV PYPY_VERSION=8.1.1
# Tue, 08 Dec 2026 19:52:16 GMT
RUN set -eux; 		dpkgArch="$(dpkg --print-architecture)"; 	case "${dpkgArch##*-}" in 		'amd64') 			url='https://downloads.python.org/pypy/pypy3.12-v8.1.1-linux64.tar.gz'; 			sha256='19c877d8afcdf15bd7a05cb757ed7a8ad78a2f974cbbef942c3fc7b1c8586b99'; 			;; 		'arm64') 			url='https://downloads.python.org/pypy/pypy3.12-v8.1.1-aarch64.tar.gz'; 			sha256='f1841c126cc6c55eac52832c59c54afd62960f8672fc7a25b872ee1756fdf5d7'; 			;; 		'i386') 			url='https://downloads.python.org/pypy/pypy3.12-v8.1.1-linux32.tar.gz'; 			sha256='ed9106da2db85832a7b8ddbf9d164178f4f5b2da1b909616b8641be3bf7e6b9b'; 			;; 		*) echo >&2 "error: current architecture ($dpkgArch) does not have a corresponding PyPy $PYPY_VERSION binary release"; exit 1 ;; 	esac; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		wget 		libfontconfig1 	; 		wget -O pypy.tar.gz "$url" --progress=dot:giga; 	echo "$sha256 *pypy.tar.gz" | sha256sum --check --strict -; 	mkdir /opt/pypy; 	tar -xzC /opt/pypy --strip-components=1 -f pypy.tar.gz; 	find /opt/pypy/lib* -depth -type d -a \( -name test -o -name tests \) -exec rm -rf '{}' +; 	rm pypy.tar.gz; 		rm -v /opt/pypy/lib/libtk*.so /opt/pypy/lib/libz.so*; 		ln -sv '/opt/pypy/bin/pypy3' /usr/local/bin/; 		pypy3 --version; 		cd /opt/pypy/lib/pypy3.12; 	if [ -f _gdbm_build.py ]; then 		apt-get install -y --no-install-recommends gcc libc6-dev libgdbm-dev; 		pypy3 _gdbm_build.py; 	fi; 	if [ -f _ssl_build.py ]; then 		apt-get install -y --no-install-recommends gcc libc6-dev libssl-dev; 		pypy3 _ssl_build.py; 	fi; 	if [ -f _lzma_build.py ]; then 		apt-get install -y --no-install-recommends gcc libc6-dev liblzma-dev; 		pypy3 _lzma_build.py; 	fi; 	if [ -f _sqlite3_build.py ]; then 		apt-get install -y --no-install-recommends gcc libc6-dev libsqlite3-dev; 		pypy3 _sqlite3_build.py; 	fi; 	if [ -f _tkinter/tklib_build.py ]; then 		apt-get install -y --no-install-recommends gcc libc6-dev tk-dev; 		pypy3 _tkinter/tklib_build.py; 	fi; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	export shellPid="$$"; 	find /opt/pypy -type f -executable -exec ldd '{}' ';' 		| grep -vE 'lib(tcl|tk|X[a-z]*)[0-9]*[.]' 		| awk '/not found/ { print >> "/dev/stderr"; system("kill -9 -$shellPid") } /=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1 || index(so, "/opt/pypy/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -rt dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 	pypy3 --version; 		pypy3 -m ensurepip --default-pip; 	pip --version; 		find /opt/pypy -depth 		\( 			\( -type d -a \( -name test -o -name tests \) \) 			-o 			\( -type f -a \( -name '*.pyc' -o -name '*.pyo' \) \) 		\) -exec rm -rf '{}' + # buildkit
# Tue, 08 Dec 2026 19:52:16 GMT
CMD ["pypy3"]
# Tue, 08 Dec 2026 20:10:08 GMT
ENV HY_VERSION=1.3.1
# Tue, 08 Dec 2026 20:10:08 GMT
ENV HYRULE_VERSION=1.1.0
# Tue, 08 Dec 2026 20:10:08 GMT
RUN pip install --no-cache-dir "hy == $HY_VERSION" "hyrule == $HYRULE_VERSION" # buildkit
# Tue, 08 Dec 2026 20:10:08 GMT
CMD ["hy"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1a080b17275d49ad95c8fb98200b5d111d686048f4027f851a8bb4640706e1cc`  
		Last Modified: Tue, 08 Dec 2026 19:52:27 GMT  
		Size: 4.2 MB (4197219 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:65f6bb9c155b6337e632c005c47edd5d3fc848b3513bc30102fac04cb27db94b`  
		Last Modified: Tue, 08 Dec 2026 19:52:28 GMT  
		Size: 40.2 MB (40191687 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5df7348f5cc0fb92819f4daa490af07c29f0410532ab870b2fca4d0e30cab346`  
		Last Modified: Tue, 08 Dec 2026 20:10:16 GMT  
		Size: 6.0 MB (5976494 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hylang:1-pypy3.12` - unknown; unknown

```console
$ docker pull hylang@sha256:3929251a7343d634526109376e57fc41d31ae704c78adf071d765b1da3c434dd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2263931 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:85e780c4d085f5960b308b15daea31fd486884f147b5cc76086b56d1a80daae5`

```dockerfile
```

-	Layers:
	-	`sha256:e2d778620c9d7d7146690069e5d229d5528fbe0836f8ce47b7827964a5f97941`  
		Last Modified: Tue, 08 Dec 2026 20:10:16 GMT  
		Size: 2.3 MB (2255098 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b652c3abe35e80c8aa069cd7f25a98a93f8291e4f39860bfdf5cf1a0c4f2e1f8`  
		Last Modified: Tue, 08 Dec 2026 20:10:16 GMT  
		Size: 8.8 KB (8833 bytes)  
		MIME: application/vnd.in-toto+json

### `hylang:1-pypy3.12` - linux; arm64 variant v8

```console
$ docker pull hylang@sha256:408a602311a7fd681dd925ba546ad46b8d08cd8b2ec2411c8342373222aefc10
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **79.2 MB (79206897 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7c28b3118eb4fef8790bb00c0e08d3528fbee63458aa15018d0de902496b78b7`
-	Default Command: `["hy"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Tue, 08 Dec 2026 19:52:37 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 08 Dec 2026 19:53:23 GMT
ENV LANG=C.UTF-8
# Tue, 08 Dec 2026 19:53:23 GMT
ENV PATH=/opt/pypy/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 19:53:23 GMT
ENV PYPY_VERSION=8.1.1
# Tue, 08 Dec 2026 19:53:23 GMT
RUN set -eux; 		dpkgArch="$(dpkg --print-architecture)"; 	case "${dpkgArch##*-}" in 		'amd64') 			url='https://downloads.python.org/pypy/pypy3.12-v8.1.1-linux64.tar.gz'; 			sha256='19c877d8afcdf15bd7a05cb757ed7a8ad78a2f974cbbef942c3fc7b1c8586b99'; 			;; 		'arm64') 			url='https://downloads.python.org/pypy/pypy3.12-v8.1.1-aarch64.tar.gz'; 			sha256='f1841c126cc6c55eac52832c59c54afd62960f8672fc7a25b872ee1756fdf5d7'; 			;; 		'i386') 			url='https://downloads.python.org/pypy/pypy3.12-v8.1.1-linux32.tar.gz'; 			sha256='ed9106da2db85832a7b8ddbf9d164178f4f5b2da1b909616b8641be3bf7e6b9b'; 			;; 		*) echo >&2 "error: current architecture ($dpkgArch) does not have a corresponding PyPy $PYPY_VERSION binary release"; exit 1 ;; 	esac; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		wget 		libfontconfig1 	; 		wget -O pypy.tar.gz "$url" --progress=dot:giga; 	echo "$sha256 *pypy.tar.gz" | sha256sum --check --strict -; 	mkdir /opt/pypy; 	tar -xzC /opt/pypy --strip-components=1 -f pypy.tar.gz; 	find /opt/pypy/lib* -depth -type d -a \( -name test -o -name tests \) -exec rm -rf '{}' +; 	rm pypy.tar.gz; 		rm -v /opt/pypy/lib/libtk*.so /opt/pypy/lib/libz.so*; 		ln -sv '/opt/pypy/bin/pypy3' /usr/local/bin/; 		pypy3 --version; 		cd /opt/pypy/lib/pypy3.12; 	if [ -f _gdbm_build.py ]; then 		apt-get install -y --no-install-recommends gcc libc6-dev libgdbm-dev; 		pypy3 _gdbm_build.py; 	fi; 	if [ -f _ssl_build.py ]; then 		apt-get install -y --no-install-recommends gcc libc6-dev libssl-dev; 		pypy3 _ssl_build.py; 	fi; 	if [ -f _lzma_build.py ]; then 		apt-get install -y --no-install-recommends gcc libc6-dev liblzma-dev; 		pypy3 _lzma_build.py; 	fi; 	if [ -f _sqlite3_build.py ]; then 		apt-get install -y --no-install-recommends gcc libc6-dev libsqlite3-dev; 		pypy3 _sqlite3_build.py; 	fi; 	if [ -f _tkinter/tklib_build.py ]; then 		apt-get install -y --no-install-recommends gcc libc6-dev tk-dev; 		pypy3 _tkinter/tklib_build.py; 	fi; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	export shellPid="$$"; 	find /opt/pypy -type f -executable -exec ldd '{}' ';' 		| grep -vE 'lib(tcl|tk|X[a-z]*)[0-9]*[.]' 		| awk '/not found/ { print >> "/dev/stderr"; system("kill -9 -$shellPid") } /=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1 || index(so, "/opt/pypy/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -rt dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 	pypy3 --version; 		pypy3 -m ensurepip --default-pip; 	pip --version; 		find /opt/pypy -depth 		\( 			\( -type d -a \( -name test -o -name tests \) \) 			-o 			\( -type f -a \( -name '*.pyc' -o -name '*.pyo' \) \) 		\) -exec rm -rf '{}' + # buildkit
# Tue, 08 Dec 2026 19:53:23 GMT
CMD ["pypy3"]
# Tue, 08 Dec 2026 20:10:02 GMT
ENV HY_VERSION=1.3.1
# Tue, 08 Dec 2026 20:10:02 GMT
ENV HYRULE_VERSION=1.1.0
# Tue, 08 Dec 2026 20:10:02 GMT
RUN pip install --no-cache-dir "hy == $HY_VERSION" "hyrule == $HYRULE_VERSION" # buildkit
# Tue, 08 Dec 2026 20:10:02 GMT
CMD ["hy"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d1e00e93ef45b261ca9d5d0de4d8202783d33c00dbb6f3fb638b2335887309c0`  
		Last Modified: Tue, 08 Dec 2026 19:53:34 GMT  
		Size: 4.5 MB (4539665 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:698fd06a9892f49fc57dec2b8840dd72947226f25a89297eb5c9d05a5a16ca4f`  
		Last Modified: Tue, 08 Dec 2026 19:53:35 GMT  
		Size: 38.5 MB (38492777 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a6aa83fe2691cbb93abb4a98b29e34c8285873dba6399937adb99984f756e103`  
		Last Modified: Tue, 08 Dec 2026 20:10:10 GMT  
		Size: 6.0 MB (5976421 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hylang:1-pypy3.12` - unknown; unknown

```console
$ docker pull hylang@sha256:fb8d911805f27a1e4988b6189cef6080c2002a863ca744253a8b6dded0804795
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2264393 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c0848ddf9293626454772e928e6a3ef39120e45db67ee2544877859929caeed8`

```dockerfile
```

-	Layers:
	-	`sha256:60661c9e3256f93ea4c0b6904cae29037254b4c24cd17bdd4c15353287842e76`  
		Last Modified: Tue, 08 Dec 2026 20:10:10 GMT  
		Size: 2.3 MB (2255408 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6380dc6ea29735b9184c5c14df93cb35a2b8dadb9bf5d100ad60b6f7a0b03676`  
		Last Modified: Tue, 08 Dec 2026 20:10:10 GMT  
		Size: 9.0 KB (8985 bytes)  
		MIME: application/vnd.in-toto+json

### `hylang:1-pypy3.12` - linux; 386

```console
$ docker pull hylang@sha256:9469f2d7285625bc2b2410c3957e3d4729788480891407dc3b9a8e2253cf559b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **78.0 MB (77999435 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:677a6ae6ea761cf29f10ad7c86971c3ec67b71a85ebf6cf53c103599ebf4cd0c`
-	Default Command: `["hy"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1795392000'
# Tue, 08 Dec 2026 19:53:26 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 08 Dec 2026 19:54:14 GMT
ENV LANG=C.UTF-8
# Tue, 08 Dec 2026 19:54:14 GMT
ENV PATH=/opt/pypy/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 19:54:14 GMT
ENV PYPY_VERSION=8.1.1
# Tue, 08 Dec 2026 19:54:14 GMT
RUN set -eux; 		dpkgArch="$(dpkg --print-architecture)"; 	case "${dpkgArch##*-}" in 		'amd64') 			url='https://downloads.python.org/pypy/pypy3.12-v8.1.1-linux64.tar.gz'; 			sha256='19c877d8afcdf15bd7a05cb757ed7a8ad78a2f974cbbef942c3fc7b1c8586b99'; 			;; 		'arm64') 			url='https://downloads.python.org/pypy/pypy3.12-v8.1.1-aarch64.tar.gz'; 			sha256='f1841c126cc6c55eac52832c59c54afd62960f8672fc7a25b872ee1756fdf5d7'; 			;; 		'i386') 			url='https://downloads.python.org/pypy/pypy3.12-v8.1.1-linux32.tar.gz'; 			sha256='ed9106da2db85832a7b8ddbf9d164178f4f5b2da1b909616b8641be3bf7e6b9b'; 			;; 		*) echo >&2 "error: current architecture ($dpkgArch) does not have a corresponding PyPy $PYPY_VERSION binary release"; exit 1 ;; 	esac; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		wget 		libfontconfig1 	; 		wget -O pypy.tar.gz "$url" --progress=dot:giga; 	echo "$sha256 *pypy.tar.gz" | sha256sum --check --strict -; 	mkdir /opt/pypy; 	tar -xzC /opt/pypy --strip-components=1 -f pypy.tar.gz; 	find /opt/pypy/lib* -depth -type d -a \( -name test -o -name tests \) -exec rm -rf '{}' +; 	rm pypy.tar.gz; 		rm -v /opt/pypy/lib/libtk*.so /opt/pypy/lib/libz.so*; 		ln -sv '/opt/pypy/bin/pypy3' /usr/local/bin/; 		pypy3 --version; 		cd /opt/pypy/lib/pypy3.12; 	if [ -f _gdbm_build.py ]; then 		apt-get install -y --no-install-recommends gcc libc6-dev libgdbm-dev; 		pypy3 _gdbm_build.py; 	fi; 	if [ -f _ssl_build.py ]; then 		apt-get install -y --no-install-recommends gcc libc6-dev libssl-dev; 		pypy3 _ssl_build.py; 	fi; 	if [ -f _lzma_build.py ]; then 		apt-get install -y --no-install-recommends gcc libc6-dev liblzma-dev; 		pypy3 _lzma_build.py; 	fi; 	if [ -f _sqlite3_build.py ]; then 		apt-get install -y --no-install-recommends gcc libc6-dev libsqlite3-dev; 		pypy3 _sqlite3_build.py; 	fi; 	if [ -f _tkinter/tklib_build.py ]; then 		apt-get install -y --no-install-recommends gcc libc6-dev tk-dev; 		pypy3 _tkinter/tklib_build.py; 	fi; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	export shellPid="$$"; 	find /opt/pypy -type f -executable -exec ldd '{}' ';' 		| grep -vE 'lib(tcl|tk|X[a-z]*)[0-9]*[.]' 		| awk '/not found/ { print >> "/dev/stderr"; system("kill -9 -$shellPid") } /=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1 || index(so, "/opt/pypy/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -rt dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 	pypy3 --version; 		pypy3 -m ensurepip --default-pip; 	pip --version; 		find /opt/pypy -depth 		\( 			\( -type d -a \( -name test -o -name tests \) \) 			-o 			\( -type f -a \( -name '*.pyc' -o -name '*.pyo' \) \) 		\) -exec rm -rf '{}' + # buildkit
# Tue, 08 Dec 2026 19:54:14 GMT
CMD ["pypy3"]
# Tue, 08 Dec 2026 20:10:00 GMT
ENV HY_VERSION=1.3.1
# Tue, 08 Dec 2026 20:10:00 GMT
ENV HYRULE_VERSION=1.1.0
# Tue, 08 Dec 2026 20:10:00 GMT
RUN pip install --no-cache-dir "hy == $HY_VERSION" "hyrule == $HYRULE_VERSION" # buildkit
# Tue, 08 Dec 2026 20:10:00 GMT
CMD ["hy"]
```

-	Layers:
	-	`sha256:7fb9e5f471a439ab129e9fe258623bccb6c4da1d0313890202b55fd6b5839533`  
		Last Modified: Tue, 24 Nov 2026 03:40:30 GMT  
		Size: 31.4 MB (31357919 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:720f81fbf4ab5148b1a78946ca1af72b7e09e2ab77b5f35e876f9c28f0e67b8a`  
		Last Modified: Tue, 08 Dec 2026 19:54:25 GMT  
		Size: 4.1 MB (4138151 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7ae22dcac99d19f78e194eff6b78fbd8f917666d958c9931c915412107b05fab`  
		Last Modified: Tue, 08 Dec 2026 19:54:25 GMT  
		Size: 36.5 MB (36527136 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:072e8c1bc6f29a2241082b60486cd80de615652a3b94b84d5c7678e9090fc04c`  
		Last Modified: Tue, 08 Dec 2026 20:10:08 GMT  
		Size: 6.0 MB (5976229 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hylang:1-pypy3.12` - unknown; unknown

```console
$ docker pull hylang@sha256:7d18bf90f57810f7f7939c2615f4bd90b2cd1f7fcc5dbaa2bb6e3da8b6e1f045
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2261032 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6b4c7a5f78c102bd83523a63dfcb0687ec2f3b8a493d3b37107b581f77671346`

```dockerfile
```

-	Layers:
	-	`sha256:53a168e67bea654732d98a8d444050291efe696cc0b6b7426d0b4dcc54e85bd3`  
		Last Modified: Tue, 08 Dec 2026 20:10:08 GMT  
		Size: 2.3 MB (2252251 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:caa3dce91426779782e9ea2f528787d21687d52fd4078506fed15dd0f48f1145`  
		Last Modified: Tue, 08 Dec 2026 20:10:08 GMT  
		Size: 8.8 KB (8781 bytes)  
		MIME: application/vnd.in-toto+json

### `hylang:1-pypy3.12` - windows version 10.0.26100.34034; amd64

```console
$ docker pull hylang@sha256:6af777e0c49e59f271903b27d23c9b298ae27b39d5e34f926a38db54d58d7f9b
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.5 GB (2469325723 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:40e2b8677ac18a840eda4f9f4bc15242313b35ea68a38b15c743366673a3480a`
-	Default Command: `["hy"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Sun, 11 Jan 2026 09:57:36 GMT
RUN Apply image 10.0.26100.32230
# Wed, 09 Dec 2026 20:38:12 GMT
RUN Install update 10.0.26100.34034
# Fri, 11 Dec 2026 00:35:07 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Fri, 11 Dec 2026 00:45:30 GMT
RUN $newPath = ('C:\pypy;C:\pypy\Scripts;{0}' -f $env:PATH); 	Write-Host ('Updating PATH: {0}' -f $newPath); 	[Environment]::SetEnvironmentVariable('PATH', $newPath, [EnvironmentVariableTarget]::Machine); 	Write-Host 'Complete.'
# Fri, 11 Dec 2026 00:45:39 GMT
RUN $url = 'https://download.microsoft.com/download/6/A/A/6AA4EDFF-645B-48C5-81CC-ED5963AEAD48/vc_redist.x64.exe'; 	Write-Host ('Downloading {0} ...' -f $url); 	Invoke-WebRequest -Uri $url -OutFile 'vc.exe'; 		$sha256 = 'da66717784c192f1004e856bbcf7b3e13b7bf3ea45932c48e4c9b9a50ca80965'; 	Write-Host ('Verifying sha256 ({0}) ...' -f $sha256); 	if ((Get-FileHash vc.exe -Algorithm sha256).Hash -ne $sha256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Installing ...'; 	Start-Process 		-NoNewWindow 		-Wait 		-FilePath .\vc.exe 		-ArgumentList @( 			'/install', 			'/quiet', 			'/norestart' 		); 		Write-Host 'Removing ...'; 	Remove-Item vc.exe -Force; 		Write-Host 'Complete.'
# Fri, 11 Dec 2026 00:45:40 GMT
ENV PYPY_VERSION=8.1.1
# Fri, 11 Dec 2026 00:46:11 GMT
RUN $url = 'https://downloads.python.org/pypy/pypy3.12-v8.1.1-win64.zip'; 	Write-Host ('Downloading {0} ...' -f $url); 	Invoke-WebRequest -Uri $url -OutFile 'pypy.zip'; 		$sha256 = '39b99a9d44966eb7e3daddb62263667d36015d8a6cb781f66a98e9e5c6791db7'; 	Write-Host ('Verifying sha256 ({0}) ...' -f $sha256); 	if ((Get-FileHash pypy.zip -Algorithm sha256).Hash -ne $sha256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Expanding ...'; 	Expand-Archive pypy.zip -DestinationPath C:\; 		Write-Host 'Removing ...'; 	Remove-Item pypy.zip -Force; 		Write-Host 'Renaming ...'; 	Rename-Item -Path C:\pypy3.12-v8.1.1-win64 -NewName C:\pypy; 		Write-Host 'Verifying install ("pypy --version") ...'; 	pypy --version; 		Write-Host 'Installing pip ...'; 	pypy -m ensurepip --default-pip; 		Write-Host 'Verifying pip install ...'; 	pip --version; 		Write-Host 'Cleanup install ...'; 	Get-ChildItem 		-Path C:\pypy 		-Include @( 'test', 'tests' ) 		-Directory 		-Recurse 		| Remove-Item -Force -Recurse; 	Get-ChildItem 		-Path C:\pypy 		-Include @( '*.pyc', '*.pyo' ) 		-File 		-Recurse 		| Remove-Item -Force; 		Write-Host 'Complete.'
# Fri, 11 Dec 2026 00:46:12 GMT
CMD ["pypy"]
# Fri, 11 Dec 2026 01:40:17 GMT
ENV HY_VERSION=1.3.1
# Fri, 11 Dec 2026 01:40:18 GMT
ENV HYRULE_VERSION=1.1.0
# Fri, 11 Dec 2026 01:41:08 GMT
RUN pip install --no-cache-dir ('hy == {0}' -f $env:HY_VERSION) ('hyrule == {0}' -f $env:HYRULE_VERSION)
# Fri, 11 Dec 2026 01:41:08 GMT
CMD ["hy"]
```

-	Layers:
	-	`sha256:0938cf51b672b81c9804d1d5f0c57031c931f41b279270e84820c63642d6a3bd`  
		Last Modified: Tue, 10 Feb 2026 18:56:17 GMT  
		Size: 1.5 GB (1523059351 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:afaa0cf733bbf0f56db97f47c2740231c9f99d7656a0032313ea07650747bc3d`  
		Last Modified: Thu, 10 Dec 2026 19:04:04 GMT  
		Size: 894.8 MB (894809857 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:1a7faddcced5aa6e4921f779be01ab31c6e2c2e5ec2c09ebe7de5bde79e6b71a`  
		Last Modified: Fri, 11 Dec 2026 00:36:39 GMT  
		Size: 1.3 KB (1295 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:0c342f917b772fe630f5ef6d0976e6a7d3944594ec2c166d1992084d0ba6210b`  
		Last Modified: Fri, 11 Dec 2026 00:46:18 GMT  
		Size: 349.1 KB (349094 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:933b9a742436cf4c0b3ad5696207132a75bcc4cf50d746292f25f54fe62eb071`  
		Last Modified: Fri, 11 Dec 2026 00:46:19 GMT  
		Size: 15.5 MB (15530204 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:32c07708f7e6e6a2d9bda2d826440581a953255d9b2f72166c7d62f42bc3e7dd`  
		Last Modified: Fri, 11 Dec 2026 00:46:17 GMT  
		Size: 1.3 KB (1304 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:e8cc9229cd62d1c6ef2d70915cb62d2a53435cbab5c6f0ad2e35dd6c4e61c03b`  
		Last Modified: Fri, 11 Dec 2026 00:46:21 GMT  
		Size: 28.9 MB (28914349 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:f800e9334a134e1948713d100e87cb7b0bc127acf2034e36cc6f37c15fb71a23`  
		Last Modified: Fri, 11 Dec 2026 00:46:17 GMT  
		Size: 1.3 KB (1283 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:bd2d9650acd4e360925a14285c08a840bb64128d72038fddb22b21e98716aaaf`  
		Last Modified: Fri, 11 Dec 2026 01:41:12 GMT  
		Size: 1.3 KB (1309 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:3f80e9b4ab7dd7d7a15e92c2b7720c19c6a9b1961164844e36315cb9c0733565`  
		Last Modified: Fri, 11 Dec 2026 01:41:12 GMT  
		Size: 1.3 KB (1287 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:68f80ddd9db0d9235b0ea2a59ba16fada0893482a7318c8e378e39af1d4d1df2`  
		Last Modified: Fri, 11 Dec 2026 01:41:13 GMT  
		Size: 6.7 MB (6655106 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:9a73519fb4a719b92654ac0a37e93b23f4efad3cd24de19b30baeb0d64725876`  
		Last Modified: Fri, 11 Dec 2026 01:41:12 GMT  
		Size: 1.3 KB (1284 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip

### `hylang:1-pypy3.12` - windows version 10.0.20348.6019; amd64

```console
$ docker pull hylang@sha256:8328582976562430fd88df96002925d9a7748e22115bf081f1b97b9878ab7226
```

-	Docker Version: 23.0.6
-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 GB (2312784344 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:77001d6515073e95400319eb2078f1e1bf00c65f8bc647a6ebf18265563b697c`
-	Default Command: `["hy"]`
-	`SHELL`: `["powershell","-Command","$ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';"]`

```dockerfile
# Thu, 09 Oct 2025 07:51:18 GMT
RUN Apply image 10.0.20348.4294
# Wed, 09 Dec 2026 16:36:11 GMT
RUN Install update 10.0.20348.6019
# Fri, 11 Dec 2026 00:36:26 GMT
SHELL [powershell -Command $ErrorActionPreference = 'Stop'; $ProgressPreference = 'SilentlyContinue';]
# Fri, 11 Dec 2026 01:02:51 GMT
RUN $newPath = ('C:\pypy;C:\pypy\Scripts;{0}' -f $env:PATH); 	Write-Host ('Updating PATH: {0}' -f $newPath); 	[Environment]::SetEnvironmentVariable('PATH', $newPath, [EnvironmentVariableTarget]::Machine); 	Write-Host 'Complete.'
# Fri, 11 Dec 2026 01:03:04 GMT
RUN $url = 'https://download.microsoft.com/download/6/A/A/6AA4EDFF-645B-48C5-81CC-ED5963AEAD48/vc_redist.x64.exe'; 	Write-Host ('Downloading {0} ...' -f $url); 	Invoke-WebRequest -Uri $url -OutFile 'vc.exe'; 		$sha256 = 'da66717784c192f1004e856bbcf7b3e13b7bf3ea45932c48e4c9b9a50ca80965'; 	Write-Host ('Verifying sha256 ({0}) ...' -f $sha256); 	if ((Get-FileHash vc.exe -Algorithm sha256).Hash -ne $sha256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Installing ...'; 	Start-Process 		-NoNewWindow 		-Wait 		-FilePath .\vc.exe 		-ArgumentList @( 			'/install', 			'/quiet', 			'/norestart' 		); 		Write-Host 'Removing ...'; 	Remove-Item vc.exe -Force; 		Write-Host 'Complete.'
# Fri, 11 Dec 2026 01:03:05 GMT
ENV PYPY_VERSION=8.1.1
# Fri, 11 Dec 2026 01:03:36 GMT
RUN $url = 'https://downloads.python.org/pypy/pypy3.12-v8.1.1-win64.zip'; 	Write-Host ('Downloading {0} ...' -f $url); 	Invoke-WebRequest -Uri $url -OutFile 'pypy.zip'; 		$sha256 = '39b99a9d44966eb7e3daddb62263667d36015d8a6cb781f66a98e9e5c6791db7'; 	Write-Host ('Verifying sha256 ({0}) ...' -f $sha256); 	if ((Get-FileHash pypy.zip -Algorithm sha256).Hash -ne $sha256) { 		Write-Host 'FAILED!'; 		exit 1; 	}; 		Write-Host 'Expanding ...'; 	Expand-Archive pypy.zip -DestinationPath C:\; 		Write-Host 'Removing ...'; 	Remove-Item pypy.zip -Force; 		Write-Host 'Renaming ...'; 	Rename-Item -Path C:\pypy3.12-v8.1.1-win64 -NewName C:\pypy; 		Write-Host 'Verifying install ("pypy --version") ...'; 	pypy --version; 		Write-Host 'Installing pip ...'; 	pypy -m ensurepip --default-pip; 		Write-Host 'Verifying pip install ...'; 	pip --version; 		Write-Host 'Cleanup install ...'; 	Get-ChildItem 		-Path C:\pypy 		-Include @( 'test', 'tests' ) 		-Directory 		-Recurse 		| Remove-Item -Force -Recurse; 	Get-ChildItem 		-Path C:\pypy 		-Include @( '*.pyc', '*.pyo' ) 		-File 		-Recurse 		| Remove-Item -Force; 		Write-Host 'Complete.'
# Fri, 11 Dec 2026 01:03:36 GMT
CMD ["pypy"]
# Fri, 11 Dec 2026 01:36:53 GMT
ENV HY_VERSION=1.3.1
# Fri, 11 Dec 2026 01:36:53 GMT
ENV HYRULE_VERSION=1.1.0
# Fri, 11 Dec 2026 01:37:29 GMT
RUN pip install --no-cache-dir ('hy == {0}' -f $env:HY_VERSION) ('hyrule == {0}' -f $env:HYRULE_VERSION)
# Fri, 11 Dec 2026 01:37:29 GMT
CMD ["hy"]
```

-	Layers:
	-	`sha256:3cc21a1b754848d23f00aa65cb94ec34c9a5dc6028b3aada42039c824738d02f`  
		Last Modified: Tue, 14 Oct 2025 18:58:34 GMT  
		Size: 1.5 GB (1489019076 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:781e36545d6f08e33a84789a6f358b9dfa4f7cef6f2a7b71e85cd631a86d24b6`  
		Last Modified: Thu, 10 Dec 2026 19:19:15 GMT  
		Size: 772.3 MB (772343815 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:b6ceaf2e713f8a49d81aba527b9c749d072f005530b8c79a5b7baf4d489be805`  
		Last Modified: Fri, 11 Dec 2026 00:40:52 GMT  
		Size: 1.3 KB (1319 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:acf4ff3b544e0006f8f7fa6437576ac075c93e276ef91e3469de2055441f3857`  
		Last Modified: Fri, 11 Dec 2026 01:03:41 GMT  
		Size: 348.7 KB (348729 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:0264d7869a1ad4a501e067c6417fd9413c7a5f903da047de2971652f813a02b0`  
		Last Modified: Fri, 11 Dec 2026 01:03:44 GMT  
		Size: 15.5 MB (15519513 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:782f4fe4b99f49360a55281b19e0fc29f2573b26119a8c0d6aa8a950837f9592`  
		Last Modified: Fri, 11 Dec 2026 01:03:41 GMT  
		Size: 1.3 KB (1333 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:f60f99ce454a0b3554cb0176356b7db85352b183f7dae9218acf1adebf551011`  
		Last Modified: Fri, 11 Dec 2026 01:03:45 GMT  
		Size: 28.9 MB (28904668 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:ce6add2723b32c401487e2a858eb7dc701b11d29ffffd2cd18081561c26782f3`  
		Last Modified: Fri, 11 Dec 2026 01:03:41 GMT  
		Size: 1.3 KB (1291 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:10a075798313f143810bd00199ca16cd6c934e61ceada1ccccd39069331dd4ca`  
		Last Modified: Fri, 11 Dec 2026 01:37:34 GMT  
		Size: 1.3 KB (1315 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:2f2ec0a9deef9a98c7f66f58f36e5e4654d8252d2313461e4b989787bc0f95ec`  
		Last Modified: Fri, 11 Dec 2026 01:37:34 GMT  
		Size: 1.3 KB (1294 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:414898e0f455222fc7b6ea6b8fdb2fb53ee85c1f11ca84684c21862dfc9a2807`  
		Last Modified: Fri, 11 Dec 2026 01:37:35 GMT  
		Size: 6.6 MB (6640699 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
	-	`sha256:7400f091277f9f544ae83b21203d65ba3e8ba7bb15e0ff4e93864538662e214a`  
		Last Modified: Fri, 11 Dec 2026 01:37:34 GMT  
		Size: 1.3 KB (1292 bytes)  
		MIME: application/vnd.docker.image.rootfs.diff.tar.gzip
