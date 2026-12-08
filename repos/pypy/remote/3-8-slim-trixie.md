## `pypy:3-8-slim-trixie`

```console
$ docker pull pypy@sha256:f25aa32ba370eb60704d849190e6c290ee3f4a69c67ff5c0ce5bb14e0cce5496
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown

### `pypy:3-8-slim-trixie` - linux; amd64

```console
$ docker pull pypy@sha256:2136dbf6bdd7f8fcf8b47f0b45c9b6a788fb7ebab6fc831d9c30cedf1e36cb93
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **74.2 MB (74231088 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8e3a343872333503d627437675c41e09a42c739d63724f1a3acb23fa79fc0f46`
-	Default Command: `["pypy3"]`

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

### `pypy:3-8-slim-trixie` - unknown; unknown

```console
$ docker pull pypy@sha256:f14a638ea92c5f3e73e494c1ce5a34f17e1ef9889b2b4b1f229d69a6e48437dc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2275668 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4018043a91317351ba07935e249d9a433d33a8a06bdfeca44d23719cafc6c6c5`

```dockerfile
```

-	Layers:
	-	`sha256:afe720609348287a3e9545191f15474c4a894a69741e5b12ce439da09b836f4a`  
		Last Modified: Tue, 08 Dec 2026 19:52:27 GMT  
		Size: 2.3 MB (2250603 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:fe87d402df675bf6c89c8c500065f59c608ceb008ba29ca3b6c2f033d160d3df`  
		Last Modified: Tue, 08 Dec 2026 19:52:27 GMT  
		Size: 25.1 KB (25065 bytes)  
		MIME: application/vnd.in-toto+json

### `pypy:3-8-slim-trixie` - linux; arm64 variant v8

```console
$ docker pull pypy@sha256:8877bc188b5f1842f8488b9e3127f4b410ce3a12d0ec5ab45bf673b24b6fccf6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **73.2 MB (73230476 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:750ff0e5b877151373d10d5d5831e5466d8d49f744da7afcde60b424fbb0c872`
-	Default Command: `["pypy3"]`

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

### `pypy:3-8-slim-trixie` - unknown; unknown

```console
$ docker pull pypy@sha256:afb38b2511c59ddf2509e8594ecc7fe0c6737a2fc6156bfa97755511b00633bb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2276386 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:df429bcd230043ace05150dac49ca23bc6c4fa21657c5c544e256a284634784f`

```dockerfile
```

-	Layers:
	-	`sha256:89682c10da9c7432b1726023da4474fd61ba21ca9bcf6e354fe5dd09fcf04e2d`  
		Last Modified: Tue, 08 Dec 2026 19:53:34 GMT  
		Size: 2.3 MB (2251033 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8edbb17da379c06f64a53354238b83f36b1ad213f9d3a8cd0f6fa8032dcd9373`  
		Last Modified: Tue, 08 Dec 2026 19:53:34 GMT  
		Size: 25.4 KB (25353 bytes)  
		MIME: application/vnd.in-toto+json

### `pypy:3-8-slim-trixie` - linux; 386

```console
$ docker pull pypy@sha256:a898a1536be6afd408f410950ad8fac7077fc7e4337a6a4721b0cfe6f4210e1c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **72.0 MB (72023206 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9a613a5156cca8c2123ef72285128f0efbd0b1bcb769c3b5c5726d3baa3bbe74`
-	Default Command: `["pypy3"]`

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

### `pypy:3-8-slim-trixie` - unknown; unknown

```console
$ docker pull pypy@sha256:66872cab635978ffb64449c5d58ed9dd7aacb0107dff1b2f779e8a7802e709b3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2272668 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:58748fedc8878f3c80e7033f40582536a3d26de4417152a598a4aa5c4c60966d`

```dockerfile
```

-	Layers:
	-	`sha256:207c7dbbc1970661b664fa353284cc525bf04d5327a31db37be65090f8246a32`  
		Last Modified: Tue, 08 Dec 2026 19:54:24 GMT  
		Size: 2.2 MB (2247706 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:cd4adbd9eb0ede7db7e23f48c2d2c6b689d63101d7ba5fbd47f22cf0b4994320`  
		Last Modified: Tue, 08 Dec 2026 19:54:24 GMT  
		Size: 25.0 KB (24962 bytes)  
		MIME: application/vnd.in-toto+json
