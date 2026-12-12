## `openjdk:28-ea-28-jdk-slim-trixie`

```console
$ docker pull openjdk@sha256:bb593fbf5437f89f56c525cbff08358fe48ecdbd41a1ef4a0fd0129c71ed1c1a
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `openjdk:28-ea-28-jdk-slim-trixie` - linux; amd64

```console
$ docker pull openjdk@sha256:817a91a48a9ea9d57183b8a2d2df8cd2e29a6efb62d1bd99ae0ab11d40946039
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **280.0 MB (280021079 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fea03d286d0d05c2f0864fb0ddc12cb2587003eb1528ba738b27d5532562bb8f`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Sat, 12 Dec 2026 00:02:30 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates p11-kit 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 12 Dec 2026 00:02:46 GMT
ENV JAVA_HOME=/usr/local/openjdk-28
# Sat, 12 Dec 2026 00:02:46 GMT
ENV PATH=/usr/local/openjdk-28/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 12 Dec 2026 00:02:46 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:02:46 GMT
ENV JAVA_VERSION=28-ea+28
# Sat, 12 Dec 2026 00:02:46 GMT
RUN set -eux; 		arch="$(dpkg --print-architecture)"; 	case "$arch" in 		'amd64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/28/GPL/openjdk-28-ea+28_linux-x64_bin.tar.gz'; 			downloadSha256='f5a9ad11616217b0a5da48437b330a613c7cae7b263365fc48ae068feedd7133'; 			;; 		'arm64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/28/GPL/openjdk-28-ea+28_linux-aarch64_bin.tar.gz'; 			downloadSha256='ac20666c381e279e96f533339329624d7b342dd8ff78c3c8222a3572bb6982bc'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget --progress=dot:giga -O openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		{ 		echo '#!/usr/bin/env bash'; 		echo 'set -Eeuo pipefail'; 		echo 'trust extract --overwrite --format=java-cacerts --filter=ca-anchors --purpose=server-auth "$JAVA_HOME/lib/security/cacerts"'; 	} > /etc/ca-certificates/update.d/docker-openjdk; 	chmod +x /etc/ca-certificates/update.d/docker-openjdk; 	/etc/ca-certificates/update.d/docker-openjdk; 		find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf; 	ldconfig; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Sat, 12 Dec 2026 00:02:46 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d804654f94f1f8471b5b35fcc74f96bd3b2febf6871dd59d4e2812ea8afe631a`  
		Last Modified: Sat, 12 Dec 2026 00:03:08 GMT  
		Size: 5.3 MB (5345836 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:503c584238ce4dd98954a6b61766d036228ec230a82f29b44514d338432ce1a5`  
		Last Modified: Sat, 12 Dec 2026 00:03:15 GMT  
		Size: 244.8 MB (244833061 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:28-ea-28-jdk-slim-trixie` - unknown; unknown

```console
$ docker pull openjdk@sha256:d1155612bb00fd90f9c8992945cb9047d0fa5ede2aebe2a3cda720fee77f7b38
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2302424 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e15833498ff71d3f4a8a319637930e754efc7a2f9a9c2cc30bfeda1cbd8c5d09`

```dockerfile
```

-	Layers:
	-	`sha256:3d320611ed1ef69a12b2f2c337cb552350da3a200326a3a7a850c3d08e290e34`  
		Last Modified: Sat, 12 Dec 2026 00:03:08 GMT  
		Size: 2.3 MB (2284315 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d0896630b4ec1d620d14d368100cfdb6c7013e754e33af29879ef7b809099c89`  
		Last Modified: Sat, 12 Dec 2026 00:03:08 GMT  
		Size: 18.1 KB (18109 bytes)  
		MIME: application/vnd.in-toto+json

### `openjdk:28-ea-28-jdk-slim-trixie` - linux; arm64 variant v8

```console
$ docker pull openjdk@sha256:f3430bc0b8e900f595fd66a75342605857873a5a8364b3b4bb7fde0b5b63f8df
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **278.7 MB (278701441 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e42b4dc2f917a68685972eeac12dec47d554365c540a5f93e898ab77d1f669fe`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Sat, 12 Dec 2026 00:02:29 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates p11-kit 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 12 Dec 2026 00:02:46 GMT
ENV JAVA_HOME=/usr/local/openjdk-28
# Sat, 12 Dec 2026 00:02:46 GMT
ENV PATH=/usr/local/openjdk-28/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 12 Dec 2026 00:02:46 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:02:46 GMT
ENV JAVA_VERSION=28-ea+28
# Sat, 12 Dec 2026 00:02:46 GMT
RUN set -eux; 		arch="$(dpkg --print-architecture)"; 	case "$arch" in 		'amd64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/28/GPL/openjdk-28-ea+28_linux-x64_bin.tar.gz'; 			downloadSha256='f5a9ad11616217b0a5da48437b330a613c7cae7b263365fc48ae068feedd7133'; 			;; 		'arm64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/28/GPL/openjdk-28-ea+28_linux-aarch64_bin.tar.gz'; 			downloadSha256='ac20666c381e279e96f533339329624d7b342dd8ff78c3c8222a3572bb6982bc'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget --progress=dot:giga -O openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		{ 		echo '#!/usr/bin/env bash'; 		echo 'set -Eeuo pipefail'; 		echo 'trust extract --overwrite --format=java-cacerts --filter=ca-anchors --purpose=server-auth "$JAVA_HOME/lib/security/cacerts"'; 	} > /etc/ca-certificates/update.d/docker-openjdk; 	chmod +x /etc/ca-certificates/update.d/docker-openjdk; 	/etc/ca-certificates/update.d/docker-openjdk; 		find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf; 	ldconfig; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Sat, 12 Dec 2026 00:02:46 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24e0c2155df6a7dc9af1d7462af1e6275bc7e533d6e82fd4f490a38cdb15bf65`  
		Last Modified: Sat, 12 Dec 2026 00:03:10 GMT  
		Size: 5.7 MB (5652934 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2248d2996180d442f8b16349176441016b4b5d15e026d75e1b3b0bac7aa38fcc`  
		Last Modified: Sat, 12 Dec 2026 00:03:15 GMT  
		Size: 242.9 MB (242850473 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:28-ea-28-jdk-slim-trixie` - unknown; unknown

```console
$ docker pull openjdk@sha256:b97797802e3ef0a4a00b6b460a2eb78408218dc8725e1df0be611508a18f7cae
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2302269 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5801d9a725944648545c49547d1e3fde78cc696bb73a73c15089ec432de653f5`

```dockerfile
```

-	Layers:
	-	`sha256:dc026d42578dc8b002715739cbce48cec7b6e791ff780950288a174fd4433084`  
		Last Modified: Sat, 12 Dec 2026 00:03:09 GMT  
		Size: 2.3 MB (2283993 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ba78e0cdfee5a89a4d6139e4e85088747e07ebdcb8350fa349da673b87b24c15`  
		Last Modified: Sat, 12 Dec 2026 00:03:09 GMT  
		Size: 18.3 KB (18276 bytes)  
		MIME: application/vnd.in-toto+json
