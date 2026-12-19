## `hylang:1-pypy3.12`

```console
$ docker pull hylang@sha256:2f4537534c9b7338af17ff84eeb35e0a2ec56613811030b651a0ff4b2fc7856c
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
$ docker pull hylang@sha256:fdf00b10970f0228b9588484f9b0183e7aacd5dc2e8988a524f23bdb17686613
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **71.4 MB (71397737 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e46beec871700f5b631d43e70cc121d7d27aaee719f987eef93b789b7386952c`
-	Default Command: `["hy"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:51:26 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:52:09 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:52:09 GMT
ENV PATH=/opt/pypy/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:52:09 GMT
ENV PYPY_VERSION=8.1.1
# Sat, 19 Dec 2026 02:52:09 GMT
RUN set -eux; 		dpkgArch="$(dpkg --print-architecture)"; 	case "${dpkgArch##*-}" in 		'amd64') 			url='https://downloads.python.org/pypy/pypy3.12-v8.1.1-linux64.tar.gz'; 			sha256='19c877d8afcdf15bd7a05cb757ed7a8ad78a2f974cbbef942c3fc7b1c8586b99'; 			;; 		'arm64') 			url='https://downloads.python.org/pypy/pypy3.12-v8.1.1-aarch64.tar.gz'; 			sha256='f1841c126cc6c55eac52832c59c54afd62960f8672fc7a25b872ee1756fdf5d7'; 			;; 		'i386') 			url='https://downloads.python.org/pypy/pypy3.12-v8.1.1-linux32.tar.gz'; 			sha256='ed9106da2db85832a7b8ddbf9d164178f4f5b2da1b909616b8641be3bf7e6b9b'; 			;; 		*) echo >&2 "error: current architecture ($dpkgArch) does not have a corresponding PyPy $PYPY_VERSION binary release"; exit 1 ;; 	esac; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		wget 		libfontconfig1 	; 		wget -O pypy.tar.gz "$url" --progress=dot:giga; 	echo "$sha256 *pypy.tar.gz" | sha256sum --check --strict -; 	mkdir /opt/pypy; 	tar -xzC /opt/pypy --strip-components=1 -f pypy.tar.gz; 	find /opt/pypy/lib* -depth -type d -a \( -name test -o -name tests \) -exec rm -rf '{}' +; 	rm pypy.tar.gz; 		rm -v /opt/pypy/lib/libtk*.so /opt/pypy/lib/libz.so*; 		ln -sv '/opt/pypy/bin/pypy3' /usr/local/bin/; 		pypy3 --version; 		cd /opt/pypy/lib/pypy3.12; 	if [ -f _gdbm_build.py ]; then 		apt-get install -y --no-install-recommends gcc libc6-dev libgdbm-dev; 		pypy3 _gdbm_build.py; 	fi; 	if [ -f _ssl_build.py ]; then 		apt-get install -y --no-install-recommends gcc libc6-dev libssl-dev; 		pypy3 _ssl_build.py; 	fi; 	if [ -f _lzma_build.py ]; then 		apt-get install -y --no-install-recommends gcc libc6-dev liblzma-dev; 		pypy3 _lzma_build.py; 	fi; 	if [ -f _sqlite3_build.py ]; then 		apt-get install -y --no-install-recommends gcc libc6-dev libsqlite3-dev; 		pypy3 _sqlite3_build.py; 	fi; 	if [ -f _tkinter/tklib_build.py ]; then 		apt-get install -y --no-install-recommends gcc libc6-dev tk-dev; 		pypy3 _tkinter/tklib_build.py; 	fi; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	export shellPid="$$"; 	find /opt/pypy -type f -executable -exec ldd '{}' ';' 		| grep -vE 'lib(tcl|tk|X[a-z]*)[0-9]*[.]' 		| awk '/not found/ { print >> "/dev/stderr"; system("kill -9 -$shellPid") } /=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1 || index(so, "/opt/pypy/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -rt dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 	pypy3 --version; 		pypy3 -m ensurepip --default-pip; 	pip --version; 		find /opt/pypy -depth 		\( 			\( -type d -a \( -name test -o -name tests \) \) 			-o 			\( -type f -a \( -name '*.pyc' -o -name '*.pyo' \) \) 		\) -exec rm -rf '{}' + # buildkit
# Sat, 19 Dec 2026 02:52:09 GMT
CMD ["pypy3"]
# Sat, 19 Dec 2026 03:47:27 GMT
ENV HY_VERSION=1.3.1
# Sat, 19 Dec 2026 03:47:27 GMT
ENV HYRULE_VERSION=1.1.0
# Sat, 19 Dec 2026 03:47:27 GMT
RUN pip install --no-cache-dir "hy == $HY_VERSION" "hyrule == $HYRULE_VERSION" # buildkit
# Sat, 19 Dec 2026 03:47:27 GMT
CMD ["hy"]
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:369f390cc823279ba083c3d76baa4bfa075393d4bb15b5b14c81388a5a6e65d7`  
		Last Modified: Sat, 19 Dec 2026 02:52:25 GMT  
		Size: 1.2 MB (1222318 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eb0dbf173a932fbd27a3cafe199c77a4cb3faba95f2befc3a5e531bd3d4af087`  
		Last Modified: Sat, 19 Dec 2026 02:52:26 GMT  
		Size: 34.3 MB (34269147 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5bb2c5206e788d207a6362f17938cdfdff143c2ca7ac3074f07708eb39492e68`  
		Last Modified: Sat, 19 Dec 2026 03:47:40 GMT  
		Size: 6.0 MB (5976457 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hylang:1-pypy3.12` - unknown; unknown

```console
$ docker pull hylang@sha256:b16e9ba35c1594be51a51694878e8c9a8d14ad23da392d4b163d5c5661a89971
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2280879 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a8806d146d916960a12f1485cd493a7b511e1dc64ca2dfbef3626c7d94f9997b`

```dockerfile
```

-	Layers:
	-	`sha256:7634421c44b51d4b9fdbf57b37344de0e0ddfc3b48387a166857dfed89438911`  
		Last Modified: Sat, 19 Dec 2026 03:47:40 GMT  
		Size: 2.3 MB (2269590 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:085e991fafb96c81c6a04c7e082f658e34f4798740a4eb6f1dda10bdab461821`  
		Last Modified: Sat, 19 Dec 2026 03:47:39 GMT  
		Size: 11.3 KB (11289 bytes)  
		MIME: application/vnd.in-toto+json

### `hylang:1-pypy3.12` - linux; arm64 variant v8

```console
$ docker pull hylang@sha256:62bb90ae32f40810abff5cc296abcabcad78c59d92892f6f6e4c6f41b9dff9a1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **70.0 MB (70010217 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f71bc72de72f7e2b8158103a74e4ba431c0377890bfb54b5c1b2bb2c782e5c3e`
-	Default Command: `["hy"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:56:47 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:57:34 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:57:34 GMT
ENV PATH=/opt/pypy/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:57:34 GMT
ENV PYPY_VERSION=8.1.1
# Sat, 19 Dec 2026 02:57:34 GMT
RUN set -eux; 		dpkgArch="$(dpkg --print-architecture)"; 	case "${dpkgArch##*-}" in 		'amd64') 			url='https://downloads.python.org/pypy/pypy3.12-v8.1.1-linux64.tar.gz'; 			sha256='19c877d8afcdf15bd7a05cb757ed7a8ad78a2f974cbbef942c3fc7b1c8586b99'; 			;; 		'arm64') 			url='https://downloads.python.org/pypy/pypy3.12-v8.1.1-aarch64.tar.gz'; 			sha256='f1841c126cc6c55eac52832c59c54afd62960f8672fc7a25b872ee1756fdf5d7'; 			;; 		'i386') 			url='https://downloads.python.org/pypy/pypy3.12-v8.1.1-linux32.tar.gz'; 			sha256='ed9106da2db85832a7b8ddbf9d164178f4f5b2da1b909616b8641be3bf7e6b9b'; 			;; 		*) echo >&2 "error: current architecture ($dpkgArch) does not have a corresponding PyPy $PYPY_VERSION binary release"; exit 1 ;; 	esac; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		wget 		libfontconfig1 	; 		wget -O pypy.tar.gz "$url" --progress=dot:giga; 	echo "$sha256 *pypy.tar.gz" | sha256sum --check --strict -; 	mkdir /opt/pypy; 	tar -xzC /opt/pypy --strip-components=1 -f pypy.tar.gz; 	find /opt/pypy/lib* -depth -type d -a \( -name test -o -name tests \) -exec rm -rf '{}' +; 	rm pypy.tar.gz; 		rm -v /opt/pypy/lib/libtk*.so /opt/pypy/lib/libz.so*; 		ln -sv '/opt/pypy/bin/pypy3' /usr/local/bin/; 		pypy3 --version; 		cd /opt/pypy/lib/pypy3.12; 	if [ -f _gdbm_build.py ]; then 		apt-get install -y --no-install-recommends gcc libc6-dev libgdbm-dev; 		pypy3 _gdbm_build.py; 	fi; 	if [ -f _ssl_build.py ]; then 		apt-get install -y --no-install-recommends gcc libc6-dev libssl-dev; 		pypy3 _ssl_build.py; 	fi; 	if [ -f _lzma_build.py ]; then 		apt-get install -y --no-install-recommends gcc libc6-dev liblzma-dev; 		pypy3 _lzma_build.py; 	fi; 	if [ -f _sqlite3_build.py ]; then 		apt-get install -y --no-install-recommends gcc libc6-dev libsqlite3-dev; 		pypy3 _sqlite3_build.py; 	fi; 	if [ -f _tkinter/tklib_build.py ]; then 		apt-get install -y --no-install-recommends gcc libc6-dev tk-dev; 		pypy3 _tkinter/tklib_build.py; 	fi; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	export shellPid="$$"; 	find /opt/pypy -type f -executable -exec ldd '{}' ';' 		| grep -vE 'lib(tcl|tk|X[a-z]*)[0-9]*[.]' 		| awk '/not found/ { print >> "/dev/stderr"; system("kill -9 -$shellPid") } /=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1 || index(so, "/opt/pypy/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -rt dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 	pypy3 --version; 		pypy3 -m ensurepip --default-pip; 	pip --version; 		find /opt/pypy -depth 		\( 			\( -type d -a \( -name test -o -name tests \) \) 			-o 			\( -type f -a \( -name '*.pyc' -o -name '*.pyo' \) \) 		\) -exec rm -rf '{}' + # buildkit
# Sat, 19 Dec 2026 02:57:34 GMT
CMD ["pypy3"]
# Sat, 19 Dec 2026 03:59:24 GMT
ENV HY_VERSION=1.3.1
# Sat, 19 Dec 2026 03:59:24 GMT
ENV HYRULE_VERSION=1.1.0
# Sat, 19 Dec 2026 03:59:24 GMT
RUN pip install --no-cache-dir "hy == $HY_VERSION" "hyrule == $HYRULE_VERSION" # buildkit
# Sat, 19 Dec 2026 03:59:24 GMT
CMD ["hy"]
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5938bc289a21da8a3c37c0e5c3ef46e2db4ed96fc999347d1b43cb6fc24d424e`  
		Last Modified: Sat, 19 Dec 2026 02:57:53 GMT  
		Size: 1.2 MB (1204279 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a30a41bdddf1d1779f45d04a83132bf5aca5a2a886bf66cac895e21822e03986`  
		Last Modified: Sat, 19 Dec 2026 02:57:54 GMT  
		Size: 32.5 MB (32544958 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:71119b6c3494e1e98474d56032965db4b6d16a7fbb22f0ff0476066b2db11766`  
		Last Modified: Sat, 19 Dec 2026 03:59:40 GMT  
		Size: 6.0 MB (5976689 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hylang:1-pypy3.12` - unknown; unknown

```console
$ docker pull hylang@sha256:fe365cb4844f8c3f5267df63ba14c0a6356ff1fd966fb10c7b85f747a611688f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2281561 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:67b19a8f437b212824ccd6a61da9b5afa2205e6b42e3ca62df96042794dd727b`

```dockerfile
```

-	Layers:
	-	`sha256:699c885d3c8108e3414b75cb20761ab1f26ea9b6b7e34fc56022119cc0f82e10`  
		Last Modified: Sat, 19 Dec 2026 03:59:40 GMT  
		Size: 2.3 MB (2270024 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:37a0437cb511827ba727e63f8cbe753c053fb080403ffe42b8a43b5fb57e69f5`  
		Last Modified: Sat, 19 Dec 2026 03:59:40 GMT  
		Size: 11.5 KB (11537 bytes)  
		MIME: application/vnd.in-toto+json

### `hylang:1-pypy3.12` - linux; 386

```console
$ docker pull hylang@sha256:2ad4c97c62668b3e4b4460ec49d9ef6de048a9f85f9657dc3ba3687c89ab1a23
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **69.7 MB (69662923 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:edc1e9ba66dff6bffd9e39c4478488d62d5b6160fa9e5af4aba023219329f549`
-	Default Command: `["hy"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:47:41 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:48:33 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:48:33 GMT
ENV PATH=/opt/pypy/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:48:33 GMT
ENV PYPY_VERSION=8.1.1
# Sat, 19 Dec 2026 02:48:33 GMT
RUN set -eux; 		dpkgArch="$(dpkg --print-architecture)"; 	case "${dpkgArch##*-}" in 		'amd64') 			url='https://downloads.python.org/pypy/pypy3.12-v8.1.1-linux64.tar.gz'; 			sha256='19c877d8afcdf15bd7a05cb757ed7a8ad78a2f974cbbef942c3fc7b1c8586b99'; 			;; 		'arm64') 			url='https://downloads.python.org/pypy/pypy3.12-v8.1.1-aarch64.tar.gz'; 			sha256='f1841c126cc6c55eac52832c59c54afd62960f8672fc7a25b872ee1756fdf5d7'; 			;; 		'i386') 			url='https://downloads.python.org/pypy/pypy3.12-v8.1.1-linux32.tar.gz'; 			sha256='ed9106da2db85832a7b8ddbf9d164178f4f5b2da1b909616b8641be3bf7e6b9b'; 			;; 		*) echo >&2 "error: current architecture ($dpkgArch) does not have a corresponding PyPy $PYPY_VERSION binary release"; exit 1 ;; 	esac; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		wget 		libfontconfig1 	; 		wget -O pypy.tar.gz "$url" --progress=dot:giga; 	echo "$sha256 *pypy.tar.gz" | sha256sum --check --strict -; 	mkdir /opt/pypy; 	tar -xzC /opt/pypy --strip-components=1 -f pypy.tar.gz; 	find /opt/pypy/lib* -depth -type d -a \( -name test -o -name tests \) -exec rm -rf '{}' +; 	rm pypy.tar.gz; 		rm -v /opt/pypy/lib/libtk*.so /opt/pypy/lib/libz.so*; 		ln -sv '/opt/pypy/bin/pypy3' /usr/local/bin/; 		pypy3 --version; 		cd /opt/pypy/lib/pypy3.12; 	if [ -f _gdbm_build.py ]; then 		apt-get install -y --no-install-recommends gcc libc6-dev libgdbm-dev; 		pypy3 _gdbm_build.py; 	fi; 	if [ -f _ssl_build.py ]; then 		apt-get install -y --no-install-recommends gcc libc6-dev libssl-dev; 		pypy3 _ssl_build.py; 	fi; 	if [ -f _lzma_build.py ]; then 		apt-get install -y --no-install-recommends gcc libc6-dev liblzma-dev; 		pypy3 _lzma_build.py; 	fi; 	if [ -f _sqlite3_build.py ]; then 		apt-get install -y --no-install-recommends gcc libc6-dev libsqlite3-dev; 		pypy3 _sqlite3_build.py; 	fi; 	if [ -f _tkinter/tklib_build.py ]; then 		apt-get install -y --no-install-recommends gcc libc6-dev tk-dev; 		pypy3 _tkinter/tklib_build.py; 	fi; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	export shellPid="$$"; 	find /opt/pypy -type f -executable -exec ldd '{}' ';' 		| grep -vE 'lib(tcl|tk|X[a-z]*)[0-9]*[.]' 		| awk '/not found/ { print >> "/dev/stderr"; system("kill -9 -$shellPid") } /=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1 || index(so, "/opt/pypy/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -rt dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 	pypy3 --version; 		pypy3 -m ensurepip --default-pip; 	pip --version; 		find /opt/pypy -depth 		\( 			\( -type d -a \( -name test -o -name tests \) \) 			-o 			\( -type f -a \( -name '*.pyc' -o -name '*.pyo' \) \) 		\) -exec rm -rf '{}' + # buildkit
# Sat, 19 Dec 2026 02:48:33 GMT
CMD ["pypy3"]
# Sat, 19 Dec 2026 03:42:58 GMT
ENV HY_VERSION=1.3.1
# Sat, 19 Dec 2026 03:42:58 GMT
ENV HYRULE_VERSION=1.1.0
# Sat, 19 Dec 2026 03:42:58 GMT
RUN pip install --no-cache-dir "hy == $HY_VERSION" "hyrule == $HYRULE_VERSION" # buildkit
# Sat, 19 Dec 2026 03:42:58 GMT
CMD ["hy"]
```

-	Layers:
	-	`sha256:fa3b425bceec8c30f26c22d8a5db7c56ee56338a3482a586601cac5c53df26c6`  
		Last Modified: Sat, 19 Dec 2026 01:16:48 GMT  
		Size: 31.4 MB (31445065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f4377fce2af63db1499ac44310151192dc1a9afd8624c8afab7c813a8d523409`  
		Last Modified: Sat, 19 Dec 2026 02:48:49 GMT  
		Size: 1.2 MB (1230293 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:382431c2204b92bf736d58ae782d2fc308d2d98573cb90e038e91b3c356d32d1`  
		Last Modified: Sat, 19 Dec 2026 02:48:50 GMT  
		Size: 31.0 MB (31011104 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:73e13465336d284efb76136a15e5d93960c117f4ff64fefa6afefa0ee77fa20c`  
		Last Modified: Sat, 19 Dec 2026 03:43:13 GMT  
		Size: 6.0 MB (5976461 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `hylang:1-pypy3.12` - unknown; unknown

```console
$ docker pull hylang@sha256:74737b8473690204043bf4dcf6b319d112b4dfc5273d6ff07c65eaefada720d2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2277808 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:76fe80ae5f03fc88df5af0a3fd09faf7608bf77e71743ff63b70eaf0839cd680`

```dockerfile
```

-	Layers:
	-	`sha256:2e0379bb257a9b3f2459e9d0c7a2e7f2c18aaaeb8df8aec9c3bfdbff1016e243`  
		Last Modified: Sat, 19 Dec 2026 03:43:12 GMT  
		Size: 2.3 MB (2266612 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:434484098b5752a04fe473d1a46ed7ba082c9a64889577408d2380f5d0d8b2f6`  
		Last Modified: Sat, 19 Dec 2026 03:43:12 GMT  
		Size: 11.2 KB (11196 bytes)  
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
