## `pypy:2-8-slim-trixie`

```console
$ docker pull pypy@sha256:f2c5213c366eb1ac45c89381520de8544f1db828610b08dbd254036d9b80234e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; 386
	-	unknown; unknown

### `pypy:2-8-slim-trixie` - linux; amd64

```console
$ docker pull pypy@sha256:c6f166dceacc45675b45507c83ad373daf46161cd35f912d2c78cd93e70bcbab
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **61.4 MB (61405066 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:179edba05dd98bb82fee34a9e9f4c1afee7db27ae5577cf9ce3f2f862a0ccece`
-	Default Command: `["pypy"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Fri, 04 Dec 2026 01:19:54 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates; 	rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 04 Dec 2026 01:20:04 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 01:20:04 GMT
ENV PATH=/opt/pypy/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 04 Dec 2026 01:20:04 GMT
ENV PYPY_VERSION=8.1.1
# Fri, 04 Dec 2026 01:20:04 GMT
RUN set -eux; 		dpkgArch="$(dpkg --print-architecture)"; 	case "${dpkgArch##*-}" in 		'amd64') 			url='https://downloads.python.org/pypy/pypy2.7-v8.1.1-linux64.tar.gz'; 			sha256='7f5b4e888da76bdf4c0e4d13a6bb978650b2d47bd715c89c72e7492808ba5812'; 			;; 		'arm64') 			url='https://downloads.python.org/pypy/pypy2.7-v8.1.1-aarch64.tar.gz'; 			sha256='a5b9128dfb83aa008c02efc2aa34f2185286644f04b5c7780b01d7b7638f4bb7'; 			;; 		'i386') 			url='https://downloads.python.org/pypy/pypy2.7-v8.1.1-linux32.tar.gz'; 			sha256='fbd6857832a54ad01eb55dd23155be9124cc1d9b0afa7b5fe1adcb08e9121f3b'; 			;; 		*) echo >&2 "error: current architecture ($dpkgArch) does not have a corresponding PyPy $PYPY_VERSION binary release"; exit 1 ;; 	esac; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		wget 		libfreetype6 	; 		wget -O pypy.tar.gz "$url" --progress=dot:giga; 	echo "$sha256 *pypy.tar.gz" | sha256sum --check --strict -; 	mkdir /opt/pypy; 	tar -xzC /opt/pypy --strip-components=1 -f pypy.tar.gz; 	find /opt/pypy/lib* -depth -type d -a \( -name test -o -name tests \) -exec rm -rf '{}' +; 	rm pypy.tar.gz; 		rm -v /opt/pypy/lib/libtk*.so /opt/pypy/lib/libz.so*; 		ln -sv '/opt/pypy/bin/pypy' /usr/local/bin/; 		pypy --version; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	export shellPid="$$"; 	find /opt/pypy -type f -executable -exec ldd '{}' ';' 		| grep -vE 'lib(tcl|tk|X[a-z]*)[0-9]*[.]' 		| awk '/not found/ { print >> "/dev/stderr"; system("kill -9 -$shellPid") } /=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1 || index(so, "/opt/pypy/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -rt dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 	pypy --version; 		pypy -m ensurepip --default-pip; 	pip --version; 	pip install --disable-pip-version-check --no-cache-dir --no-compile 'wheel<0.46'; 		find /opt/pypy -depth 		\( 			\( -type d -a \( -name test -o -name tests \) \) 			-o 			\( -type f -a \( -name '*.pyc' -o -name '*.pyo' \) \) 		\) -exec rm -rf '{}' + # buildkit
# Fri, 04 Dec 2026 01:20:04 GMT
CMD ["pypy"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7608ec4deb40501bfbbb8c6e7d03d105feb867046c8a2c60f54b88120e03fca1`  
		Last Modified: Fri, 04 Dec 2026 01:20:14 GMT  
		Size: 1.2 MB (1218515 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4aaeb75a3ac99ad18b6bab3ee1f13661b53729b76cc24777b16d5e9da23debaa`  
		Last Modified: Fri, 04 Dec 2026 01:20:14 GMT  
		Size: 30.3 MB (30344369 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `pypy:2-8-slim-trixie` - unknown; unknown

```console
$ docker pull pypy@sha256:35f490311a9b7b5c2366d4d87613319a654d1a481734769012ec25d31b5e7388
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2135484 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1c99b93c07ff26c298a5dd2fcd540ef7415f9e7c41716251eb6480d3deda5bc0`

```dockerfile
```

-	Layers:
	-	`sha256:f0752a9e3bfe11bb11e5d719fc0628253bdd25b04352a3698b81d8ce2c5c1335`  
		Last Modified: Fri, 04 Dec 2026 01:20:14 GMT  
		Size: 2.1 MB (2114032 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:70a55daceac310882079a870b993b7a4a2c01b15371babcb59164a7436f70ae3`  
		Last Modified: Fri, 04 Dec 2026 01:20:14 GMT  
		Size: 21.5 KB (21452 bytes)  
		MIME: application/vnd.in-toto+json

### `pypy:2-8-slim-trixie` - linux; arm64 variant v8

```console
$ docker pull pypy@sha256:d1008a1101aed625f9b487290e63cd4604d2c58efa296217281a1e7294834c2f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **60.5 MB (60492623 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:98fa9b9ef79965c6363fba2bdf650e721159340b86ba1aa37f0456fe28bc6e2b`
-	Default Command: `["pypy"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Fri, 04 Dec 2026 01:19:50 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates; 	rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 04 Dec 2026 01:20:02 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 01:20:02 GMT
ENV PATH=/opt/pypy/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 04 Dec 2026 01:20:02 GMT
ENV PYPY_VERSION=8.1.1
# Fri, 04 Dec 2026 01:20:02 GMT
RUN set -eux; 		dpkgArch="$(dpkg --print-architecture)"; 	case "${dpkgArch##*-}" in 		'amd64') 			url='https://downloads.python.org/pypy/pypy2.7-v8.1.1-linux64.tar.gz'; 			sha256='7f5b4e888da76bdf4c0e4d13a6bb978650b2d47bd715c89c72e7492808ba5812'; 			;; 		'arm64') 			url='https://downloads.python.org/pypy/pypy2.7-v8.1.1-aarch64.tar.gz'; 			sha256='a5b9128dfb83aa008c02efc2aa34f2185286644f04b5c7780b01d7b7638f4bb7'; 			;; 		'i386') 			url='https://downloads.python.org/pypy/pypy2.7-v8.1.1-linux32.tar.gz'; 			sha256='fbd6857832a54ad01eb55dd23155be9124cc1d9b0afa7b5fe1adcb08e9121f3b'; 			;; 		*) echo >&2 "error: current architecture ($dpkgArch) does not have a corresponding PyPy $PYPY_VERSION binary release"; exit 1 ;; 	esac; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		wget 		libfreetype6 	; 		wget -O pypy.tar.gz "$url" --progress=dot:giga; 	echo "$sha256 *pypy.tar.gz" | sha256sum --check --strict -; 	mkdir /opt/pypy; 	tar -xzC /opt/pypy --strip-components=1 -f pypy.tar.gz; 	find /opt/pypy/lib* -depth -type d -a \( -name test -o -name tests \) -exec rm -rf '{}' +; 	rm pypy.tar.gz; 		rm -v /opt/pypy/lib/libtk*.so /opt/pypy/lib/libz.so*; 		ln -sv '/opt/pypy/bin/pypy' /usr/local/bin/; 		pypy --version; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	export shellPid="$$"; 	find /opt/pypy -type f -executable -exec ldd '{}' ';' 		| grep -vE 'lib(tcl|tk|X[a-z]*)[0-9]*[.]' 		| awk '/not found/ { print >> "/dev/stderr"; system("kill -9 -$shellPid") } /=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1 || index(so, "/opt/pypy/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -rt dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 	pypy --version; 		pypy -m ensurepip --default-pip; 	pip --version; 	pip install --disable-pip-version-check --no-cache-dir --no-compile 'wheel<0.46'; 		find /opt/pypy -depth 		\( 			\( -type d -a \( -name test -o -name tests \) \) 			-o 			\( -type f -a \( -name '*.pyc' -o -name '*.pyo' \) \) 		\) -exec rm -rf '{}' + # buildkit
# Fri, 04 Dec 2026 01:20:02 GMT
CMD ["pypy"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3d13a49af27533addaa44288adb0577d8ada9817ed4f5cf0eb8ddf5284117f7b`  
		Last Modified: Fri, 04 Dec 2026 01:20:13 GMT  
		Size: 1.2 MB (1200868 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3951b2f48f0565a706ab48413271186ba9e07fb8dd7df67071ba93da642c1586`  
		Last Modified: Fri, 04 Dec 2026 01:20:14 GMT  
		Size: 29.1 MB (29093721 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `pypy:2-8-slim-trixie` - unknown; unknown

```console
$ docker pull pypy@sha256:f278e1fff1375d36fe704bca77596ef0c6405edfeb47df95f52cefc73b1b6fe5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2136141 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ebd1b645131b668484fd14635842ab9b703a01f3c067fad30d86fcf64d9a2658`

```dockerfile
```

-	Layers:
	-	`sha256:279c2f4e67ea53865c5de5c47b171dc851af0f66cca60294268e71df8b05168a`  
		Last Modified: Fri, 04 Dec 2026 01:20:13 GMT  
		Size: 2.1 MB (2114426 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6eeed3d4cfadf46988d0caead71ee78253d064ab83cc70bde471eace1c13d508`  
		Last Modified: Fri, 04 Dec 2026 01:20:13 GMT  
		Size: 21.7 KB (21715 bytes)  
		MIME: application/vnd.in-toto+json

### `pypy:2-8-slim-trixie` - linux; 386

```console
$ docker pull pypy@sha256:bee29fc09c0be0b86b9f685c33a8096927705e87d65fe0fb96014ccd12542420
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **59.9 MB (59921864 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7e36f4bf48770b50f4a6469f150378a4d174b49f45ad81ae67ce43f4355bc3f1`
-	Default Command: `["pypy"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'i386' out/ 'trixie' '@1795392000'
# Fri, 04 Dec 2026 01:18:10 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends ca-certificates; 	rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 04 Dec 2026 01:18:23 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 01:18:23 GMT
ENV PATH=/opt/pypy/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 04 Dec 2026 01:18:23 GMT
ENV PYPY_VERSION=8.1.1
# Fri, 04 Dec 2026 01:18:23 GMT
RUN set -eux; 		dpkgArch="$(dpkg --print-architecture)"; 	case "${dpkgArch##*-}" in 		'amd64') 			url='https://downloads.python.org/pypy/pypy2.7-v8.1.1-linux64.tar.gz'; 			sha256='7f5b4e888da76bdf4c0e4d13a6bb978650b2d47bd715c89c72e7492808ba5812'; 			;; 		'arm64') 			url='https://downloads.python.org/pypy/pypy2.7-v8.1.1-aarch64.tar.gz'; 			sha256='a5b9128dfb83aa008c02efc2aa34f2185286644f04b5c7780b01d7b7638f4bb7'; 			;; 		'i386') 			url='https://downloads.python.org/pypy/pypy2.7-v8.1.1-linux32.tar.gz'; 			sha256='fbd6857832a54ad01eb55dd23155be9124cc1d9b0afa7b5fe1adcb08e9121f3b'; 			;; 		*) echo >&2 "error: current architecture ($dpkgArch) does not have a corresponding PyPy $PYPY_VERSION binary release"; exit 1 ;; 	esac; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		wget 		libfreetype6 	; 		wget -O pypy.tar.gz "$url" --progress=dot:giga; 	echo "$sha256 *pypy.tar.gz" | sha256sum --check --strict -; 	mkdir /opt/pypy; 	tar -xzC /opt/pypy --strip-components=1 -f pypy.tar.gz; 	find /opt/pypy/lib* -depth -type d -a \( -name test -o -name tests \) -exec rm -rf '{}' +; 	rm pypy.tar.gz; 		rm -v /opt/pypy/lib/libtk*.so /opt/pypy/lib/libz.so*; 		ln -sv '/opt/pypy/bin/pypy' /usr/local/bin/; 		pypy --version; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	export shellPid="$$"; 	find /opt/pypy -type f -executable -exec ldd '{}' ';' 		| grep -vE 'lib(tcl|tk|X[a-z]*)[0-9]*[.]' 		| awk '/not found/ { print >> "/dev/stderr"; system("kill -9 -$shellPid") } /=>/ { so = $(NF-1); if (index(so, "/usr/local/") == 1 || index(so, "/opt/pypy/") == 1) { next }; gsub("^/(usr/)?", "", so); printf "*%s\n", so }' 		| sort -u 		| xargs -rt dpkg-query --search 		| awk 'sub(":$", "", $1) { print $1 }' 		| sort -u 		| xargs -r apt-mark manual 	; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 	rm -rf /var/lib/apt/lists/*; 	pypy --version; 		pypy -m ensurepip --default-pip; 	pip --version; 	pip install --disable-pip-version-check --no-cache-dir --no-compile 'wheel<0.46'; 		find /opt/pypy -depth 		\( 			\( -type d -a \( -name test -o -name tests \) \) 			-o 			\( -type f -a \( -name '*.pyc' -o -name '*.pyo' \) \) 		\) -exec rm -rf '{}' + # buildkit
# Fri, 04 Dec 2026 01:18:23 GMT
CMD ["pypy"]
```

-	Layers:
	-	`sha256:7fb9e5f471a439ab129e9fe258623bccb6c4da1d0313890202b55fd6b5839533`  
		Last Modified: Tue, 24 Nov 2026 03:40:30 GMT  
		Size: 31.4 MB (31357919 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a45b12a618bcff41c6736ecb3f6fe9cbbe0f0cd48ac003a2841376d547cafae8`  
		Last Modified: Fri, 04 Dec 2026 01:18:33 GMT  
		Size: 1.2 MB (1227135 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f79e746187ce430601716f0f781ecb08e5e164c7b65be9bde6d9fec538dc389b`  
		Last Modified: Fri, 04 Dec 2026 01:18:33 GMT  
		Size: 27.3 MB (27336810 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `pypy:2-8-slim-trixie` - unknown; unknown

```console
$ docker pull pypy@sha256:4b75af1a7cbfe3f75586af49c17e67e864408bc4e3bb89243260d0a4f8328c54
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.1 MB (2132527 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2b13eb1503decce52e15a31f6e2c46a5f1f3517b9dca9b37fb0ce72ba3e151ef`

```dockerfile
```

-	Layers:
	-	`sha256:1e5d960e383fed80800da78d3dd2bf13527d1b8b14c106de6519b08508e3c66c`  
		Last Modified: Fri, 04 Dec 2026 01:18:33 GMT  
		Size: 2.1 MB (2111169 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a38aba75f9e1280f8d601b62f1a9801ee490805a112039e761d3836ef9b237c4`  
		Last Modified: Fri, 04 Dec 2026 01:18:32 GMT  
		Size: 21.4 KB (21358 bytes)  
		MIME: application/vnd.in-toto+json
