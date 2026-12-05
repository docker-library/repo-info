## `pypy:2-8-trixie`

```console
$ docker pull pypy@sha256:510a1ed2d147e229e96139a15dbf86156b45ae9fb55c311c936cfc6f33b85e15
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown

### `pypy:2-8-trixie` - linux; amd64

```console
$ docker pull pypy@sha256:df81a40e6e68709a2c10a4e5353003130e7a7915808939526ec952333e5e6e73
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **416.1 MB (416111407 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:faa271096c5c70ae7ae0f8872bd11daf0b341668f6e6b691afdc3bb39d411809`
-	Default Command: `["pypy"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 04:39:21 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Tue, 24 Nov 2026 05:21:18 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Fri, 04 Dec 2026 21:35:46 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
# Fri, 04 Dec 2026 22:23:24 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 22:23:24 GMT
ENV PATH=/opt/pypy/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 04 Dec 2026 22:23:24 GMT
ENV PYPY_VERSION=8.1.1
# Fri, 04 Dec 2026 22:23:24 GMT
RUN set -eux; 		dpkgArch="$(dpkg --print-architecture)"; 	case "${dpkgArch##*-}" in 		'amd64') 			url='https://downloads.python.org/pypy/pypy2.7-v8.1.1-linux64.tar.gz'; 			sha256='7f5b4e888da76bdf4c0e4d13a6bb978650b2d47bd715c89c72e7492808ba5812'; 			;; 		'arm64') 			url='https://downloads.python.org/pypy/pypy2.7-v8.1.1-aarch64.tar.gz'; 			sha256='a5b9128dfb83aa008c02efc2aa34f2185286644f04b5c7780b01d7b7638f4bb7'; 			;; 		'i386') 			url='https://downloads.python.org/pypy/pypy2.7-v8.1.1-linux32.tar.gz'; 			sha256='fbd6857832a54ad01eb55dd23155be9124cc1d9b0afa7b5fe1adcb08e9121f3b'; 			;; 		*) echo >&2 "error: current architecture ($dpkgArch) does not have a corresponding PyPy $PYPY_VERSION binary release"; exit 1 ;; 	esac; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		libfreetype6 	; 		wget -O pypy.tar.gz "$url" --progress=dot:giga; 	echo "$sha256 *pypy.tar.gz" | sha256sum --check --strict -; 	mkdir /opt/pypy; 	tar -xzC /opt/pypy --strip-components=1 -f pypy.tar.gz; 	find /opt/pypy/lib* -depth -type d -a \( -name test -o -name tests \) -exec rm -rf '{}' +; 	rm pypy.tar.gz; 		rm -v /opt/pypy/lib/libtk*.so /opt/pypy/lib/libz.so*; 		ln -sv '/opt/pypy/bin/pypy' /usr/local/bin/; 		pypy --version; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	export shellPid="$$"; 	find /opt/pypy -type f -executable -exec ldd '{}' ';' 		| grep -vE 'lib(tcl|tk|X[a-z]*)[0-9]*[.]' 		| awk '/not found/ { print >> "/dev/stderr"; system("kill -9 -$shellPid") } /=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1 || index(so, "/opt/pypy/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -rt dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 	pypy --version; 		pypy -m ensurepip --default-pip; 	pip --version; 	pip install --disable-pip-version-check --no-cache-dir --no-compile 'wheel<0.46'; 		find /opt/pypy -depth 		\( 			\( -type d -a \( -name test -o -name tests \) \) 			-o 			\( -type f -a \( -name '*.pyc' -o -name '*.pyo' \) \) 		\) -exec rm -rf '{}' + # buildkit
# Fri, 04 Dec 2026 22:23:24 GMT
CMD ["pypy"]
```

-	Layers:
	-	`sha256:133e21d3e00f3d2179ee10bc16a86f143abd8d09d42089b8b8542a3f01c80448`  
		Last Modified: Tue, 24 Nov 2026 03:40:25 GMT  
		Size: 49.4 MB (49409288 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f0be6780dc18eb58a60fabb4c8bedb0c3ea852f4f3c7d199d0dd2ca073068d3c`  
		Last Modified: Tue, 24 Nov 2026 04:39:30 GMT  
		Size: 25.7 MB (25650878 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c2acb1a7e2440113768de2c5a81ca8c6c89281a433d4e9f05eecc3082aac2c04`  
		Last Modified: Tue, 24 Nov 2026 05:21:36 GMT  
		Size: 67.8 MB (67818732 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:54a0408b6d3e86504c9cc8cccb51282fdd539a96dddcdd39b4f544e2033ceed1`  
		Last Modified: Fri, 04 Dec 2026 21:36:29 GMT  
		Size: 242.9 MB (242937372 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d543de2520aee57a508108743f98fceb0110270afc5190a9af2a7e921c50e813`  
		Last Modified: Fri, 04 Dec 2026 22:23:44 GMT  
		Size: 30.3 MB (30295137 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `pypy:2-8-trixie` - unknown; unknown

```console
$ docker pull pypy@sha256:88904d46b46a2d5f218976e60b7655d17b64ac3ae9ebf859ece0d07b26b74838
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.2 MB (17244915 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9e5f2847754827d0c258eabe262e2bc482fb990732faa56c0cac16076e414b78`

```dockerfile
```

-	Layers:
	-	`sha256:832bbe39b5603849466985cc891448d5c0b175074d6f38522e128fdd44d42f57`  
		Last Modified: Fri, 04 Dec 2026 22:23:44 GMT  
		Size: 17.2 MB (17224114 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f3969e3579f0183556623c9a28dfe3cb2b14fb4ddc40538039af19ca6d4b6882`  
		Last Modified: Fri, 04 Dec 2026 22:23:43 GMT  
		Size: 20.8 KB (20801 bytes)  
		MIME: application/vnd.in-toto+json

### `pypy:2-8-trixie` - linux; arm64 variant v8

```console
$ docker pull pypy@sha256:c74805635f23bd8a6369c04930b733210a91d7fda5d892d738e673506bdba052
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **404.8 MB (404758791 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:df3be9f01a6b34518cb61d8544d3b01a49a9b9f81dd56c700b595b949d7db453`
-	Default Command: `["pypy"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 04:43:37 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Tue, 24 Nov 2026 05:33:12 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Fri, 04 Dec 2026 21:35:49 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
# Fri, 04 Dec 2026 22:27:38 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 22:27:38 GMT
ENV PATH=/opt/pypy/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 04 Dec 2026 22:27:38 GMT
ENV PYPY_VERSION=8.1.1
# Fri, 04 Dec 2026 22:27:38 GMT
RUN set -eux; 		dpkgArch="$(dpkg --print-architecture)"; 	case "${dpkgArch##*-}" in 		'amd64') 			url='https://downloads.python.org/pypy/pypy2.7-v8.1.1-linux64.tar.gz'; 			sha256='7f5b4e888da76bdf4c0e4d13a6bb978650b2d47bd715c89c72e7492808ba5812'; 			;; 		'arm64') 			url='https://downloads.python.org/pypy/pypy2.7-v8.1.1-aarch64.tar.gz'; 			sha256='a5b9128dfb83aa008c02efc2aa34f2185286644f04b5c7780b01d7b7638f4bb7'; 			;; 		'i386') 			url='https://downloads.python.org/pypy/pypy2.7-v8.1.1-linux32.tar.gz'; 			sha256='fbd6857832a54ad01eb55dd23155be9124cc1d9b0afa7b5fe1adcb08e9121f3b'; 			;; 		*) echo >&2 "error: current architecture ($dpkgArch) does not have a corresponding PyPy $PYPY_VERSION binary release"; exit 1 ;; 	esac; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		libfreetype6 	; 		wget -O pypy.tar.gz "$url" --progress=dot:giga; 	echo "$sha256 *pypy.tar.gz" | sha256sum --check --strict -; 	mkdir /opt/pypy; 	tar -xzC /opt/pypy --strip-components=1 -f pypy.tar.gz; 	find /opt/pypy/lib* -depth -type d -a \( -name test -o -name tests \) -exec rm -rf '{}' +; 	rm pypy.tar.gz; 		rm -v /opt/pypy/lib/libtk*.so /opt/pypy/lib/libz.so*; 		ln -sv '/opt/pypy/bin/pypy' /usr/local/bin/; 		pypy --version; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	export shellPid="$$"; 	find /opt/pypy -type f -executable -exec ldd '{}' ';' 		| grep -vE 'lib(tcl|tk|X[a-z]*)[0-9]*[.]' 		| awk '/not found/ { print >> "/dev/stderr"; system("kill -9 -$shellPid") } /=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1 || index(so, "/opt/pypy/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -rt dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 	pypy --version; 		pypy -m ensurepip --default-pip; 	pip --version; 	pip install --disable-pip-version-check --no-cache-dir --no-compile 'wheel<0.46'; 		find /opt/pypy -depth 		\( 			\( -type d -a \( -name test -o -name tests \) \) 			-o 			\( -type f -a \( -name '*.pyc' -o -name '*.pyo' \) \) 		\) -exec rm -rf '{}' + # buildkit
# Fri, 04 Dec 2026 22:27:38 GMT
CMD ["pypy"]
```

-	Layers:
	-	`sha256:6bf9dd8e528e8b59aba65241842ec43567ab9ff163d6d444bb4701ece0f11093`  
		Last Modified: Tue, 24 Nov 2026 03:40:31 GMT  
		Size: 49.8 MB (49770086 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2dacf7f1531c38a9330958dd49f965097481ac7feb033dbc834cab26a8120fa0`  
		Last Modified: Tue, 24 Nov 2026 04:43:47 GMT  
		Size: 25.0 MB (25045881 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:873295aab70feef1201ca10ab9b403b459ce2e560c88640595466a3bb0b2c5ed`  
		Last Modified: Tue, 24 Nov 2026 05:33:30 GMT  
		Size: 67.6 MB (67633993 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e7606c624858b328a95f63f74fdc00350e090f5f25a765406da564abc3ac8be5`  
		Last Modified: Fri, 04 Dec 2026 21:36:33 GMT  
		Size: 233.3 MB (233263604 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2ea34e8b2b4c2482ec2d74a0f2c04365f74756fc8fc3e46bd0f59b08a48bff23`  
		Last Modified: Fri, 04 Dec 2026 22:28:00 GMT  
		Size: 29.0 MB (29045227 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `pypy:2-8-trixie` - unknown; unknown

```console
$ docker pull pypy@sha256:4747c2cc5a712a4b5e52b55a7bbcf8350b4ef673669724d87b3e3c86eaae84b1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.3 MB (17328978 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:04a8ae8388e7607a761e43b503d28ee8176633c913b9559596ff7787c85686e3`

```dockerfile
```

-	Layers:
	-	`sha256:55db108114cb11fe23fde83a5cc7e1960f5b1cc329c64c26a414e0fefc523ea9`  
		Last Modified: Fri, 04 Dec 2026 22:28:00 GMT  
		Size: 17.3 MB (17307928 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3c65f20444a36bbbecde349e3748c778175e3cc3a7393de33204e206a264fb56`  
		Last Modified: Fri, 04 Dec 2026 22:27:59 GMT  
		Size: 21.1 KB (21050 bytes)  
		MIME: application/vnd.in-toto+json

### `pypy:2-8-trixie` - linux; 386

```console
$ docker pull pypy@sha256:b31f1ed719116af143483b4707b69dcac37ad1ce9fee617f667a502c42048af5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **421.9 MB (421899448 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:80aeb47a991e0202c0bd3dfaea9cb1f0aa07a8de1890a55dabbe1ca2da4a4949`
-	Default Command: `["pypy"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 04:41:30 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Tue, 24 Nov 2026 05:25:00 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Fri, 04 Dec 2026 21:34:53 GMT
RUN set -ex; 	apt-get update; 	apt-get install -y --no-install-recommends 		autoconf 		automake 		bzip2 		default-libmysqlclient-dev 		dpkg-dev 		file 		g++ 		gcc 		imagemagick 		libbz2-dev 		libc6-dev 		libcrypt-dev 		libcurl4-openssl-dev 		libdb-dev 		libevent-dev 		libffi-dev 		libgdbm-dev 		libglib2.0-dev 		libgmp-dev 		libjpeg-dev 		libkrb5-dev 		liblzma-dev 		libmagickcore-dev 		libmagickwand-dev 		libmaxminddb-dev 		libncurses5-dev 		libncursesw5-dev 		libpng-dev 		libpq-dev 		libreadline-dev 		libsqlite3-dev 		libssl-dev 		libtool 		libwebp-dev 		libxml2-dev 		libxslt-dev 		libyaml-dev 		make 		patch 		unzip 		xz-utils 		zlib1g-dev 	; 	apt-get dist-clean # buildkit
# Fri, 04 Dec 2026 22:16:30 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 22:16:30 GMT
ENV PATH=/opt/pypy/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 04 Dec 2026 22:16:30 GMT
ENV PYPY_VERSION=8.1.1
# Fri, 04 Dec 2026 22:16:30 GMT
RUN set -eux; 		dpkgArch="$(dpkg --print-architecture)"; 	case "${dpkgArch##*-}" in 		'amd64') 			url='https://downloads.python.org/pypy/pypy2.7-v8.1.1-linux64.tar.gz'; 			sha256='7f5b4e888da76bdf4c0e4d13a6bb978650b2d47bd715c89c72e7492808ba5812'; 			;; 		'arm64') 			url='https://downloads.python.org/pypy/pypy2.7-v8.1.1-aarch64.tar.gz'; 			sha256='a5b9128dfb83aa008c02efc2aa34f2185286644f04b5c7780b01d7b7638f4bb7'; 			;; 		'i386') 			url='https://downloads.python.org/pypy/pypy2.7-v8.1.1-linux32.tar.gz'; 			sha256='fbd6857832a54ad01eb55dd23155be9124cc1d9b0afa7b5fe1adcb08e9121f3b'; 			;; 		*) echo >&2 "error: current architecture ($dpkgArch) does not have a corresponding PyPy $PYPY_VERSION binary release"; exit 1 ;; 	esac; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		libfreetype6 	; 		wget -O pypy.tar.gz "$url" --progress=dot:giga; 	echo "$sha256 *pypy.tar.gz" | sha256sum --check --strict -; 	mkdir /opt/pypy; 	tar -xzC /opt/pypy --strip-components=1 -f pypy.tar.gz; 	find /opt/pypy/lib* -depth -type d -a \( -name test -o -name tests \) -exec rm -rf '{}' +; 	rm pypy.tar.gz; 		rm -v /opt/pypy/lib/libtk*.so /opt/pypy/lib/libz.so*; 		ln -sv '/opt/pypy/bin/pypy' /usr/local/bin/; 		pypy --version; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	export shellPid="$$"; 	find /opt/pypy -type f -executable -exec ldd '{}' ';' 		| grep -vE 'lib(tcl|tk|X[a-z]*)[0-9]*[.]' 		| awk '/not found/ { print >> "/dev/stderr"; system("kill -9 -$shellPid") } /=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1 || index(so, "/opt/pypy/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -rt dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 	pypy --version; 		pypy -m ensurepip --default-pip; 	pip --version; 	pip install --disable-pip-version-check --no-cache-dir --no-compile 'wheel<0.46'; 		find /opt/pypy -depth 		\( 			\( -type d -a \( -name test -o -name tests \) \) 			-o 			\( -type f -a \( -name '*.pyc' -o -name '*.pyo' \) \) 		\) -exec rm -rf '{}' + # buildkit
# Fri, 04 Dec 2026 22:16:30 GMT
CMD ["pypy"]
```

-	Layers:
	-	`sha256:9af4383b67e6d57ef0b9b950c7fd66e6f3be9666b3ba1dfd64327e86ab4a7c8e`  
		Last Modified: Tue, 24 Nov 2026 03:40:30 GMT  
		Size: 50.9 MB (50925445 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6ad941d6d2e360c11be5bab67f076a725561b77784d7d2677f094938e20cc0c5`  
		Last Modified: Tue, 24 Nov 2026 04:41:39 GMT  
		Size: 26.8 MB (26810342 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e57f569e4512c64e1bfa4a948ff7d606bc67eb9529e900abeea67665fe98f04b`  
		Last Modified: Tue, 24 Nov 2026 05:25:20 GMT  
		Size: 69.9 MB (69857338 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:68b763f52cbaf34215e14cb1b7905c62c083ecc5067039cbb74c2167bf956ffd`  
		Last Modified: Fri, 04 Dec 2026 21:35:38 GMT  
		Size: 247.0 MB (247016550 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:32fe1322c5548b0251afc48599d8931e97fbc06a3d3a02270969b759f0b00edd`  
		Last Modified: Fri, 04 Dec 2026 22:16:55 GMT  
		Size: 27.3 MB (27289773 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `pypy:2-8-trixie` - unknown; unknown

```console
$ docker pull pypy@sha256:888ff34cbed4390b67f2b2c59e0fdbecb82e4cda48d6e43ac4f7bc7fb71a38b7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **17.2 MB (17214370 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b2bf2d071314c42273989292370b0ee77e8beb364290f556a2266d769b0eb8a5`

```dockerfile
```

-	Layers:
	-	`sha256:077a19d7a6d3804b902866ef8571b39e06b355ab117a22fbb8da62a9416654e7`  
		Last Modified: Fri, 04 Dec 2026 22:16:55 GMT  
		Size: 17.2 MB (17193661 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e399323aa0e8dc920fac676ca68acf9c28c2a72d2a251c2f076af55cd71bfd19`  
		Last Modified: Fri, 04 Dec 2026 22:16:54 GMT  
		Size: 20.7 KB (20709 bytes)  
		MIME: application/vnd.in-toto+json
