## `openjdk:29-ea-2-jdk-slim-trixie`

```console
$ docker pull openjdk@sha256:65df4fb08eebf305cf081c621bcfa624240ee02c13ddfaa80886dd40f782699b
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `openjdk:29-ea-2-jdk-slim-trixie` - linux; amd64

```console
$ docker pull openjdk@sha256:615f938a8d1c41e59c61f6db99caa02fb436ac6a09cad021a368c8b7db5fcb0f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **280.0 MB (280043252 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bc749df699fb7ef38e3ad7d475540346fc03e6767ed78c07716bcbff5a175199`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Sat, 12 Dec 2026 00:03:51 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates p11-kit 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 12 Dec 2026 00:04:07 GMT
ENV JAVA_HOME=/usr/local/openjdk-29
# Sat, 12 Dec 2026 00:04:07 GMT
ENV PATH=/usr/local/openjdk-29/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 12 Dec 2026 00:04:07 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:04:07 GMT
ENV JAVA_VERSION=29-ea+2
# Sat, 12 Dec 2026 00:04:07 GMT
RUN set -eux; 		arch="$(dpkg --print-architecture)"; 	case "$arch" in 		'amd64') 			downloadUrl='https://download.java.net/java/early_access/jdk29/2/GPL/openjdk-29-ea+2_linux-x64_bin.tar.gz'; 			downloadSha256='deda6d29f123756691f9a0a11d358eb8dc1be37c53f76431c2ea2df32a58d542'; 			;; 		'arm64') 			downloadUrl='https://download.java.net/java/early_access/jdk29/2/GPL/openjdk-29-ea+2_linux-aarch64_bin.tar.gz'; 			downloadSha256='0cbd960777f7d44b87a9313df07985953989d92d90babbeae48579109771e8bd'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget --progress=dot:giga -O openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		{ 		echo '#!/usr/bin/env bash'; 		echo 'set -Eeuo pipefail'; 		echo 'trust extract --overwrite --format=java-cacerts --filter=ca-anchors --purpose=server-auth "$JAVA_HOME/lib/security/cacerts"'; 	} > /etc/ca-certificates/update.d/docker-openjdk; 	chmod +x /etc/ca-certificates/update.d/docker-openjdk; 	/etc/ca-certificates/update.d/docker-openjdk; 		find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf; 	ldconfig; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Sat, 12 Dec 2026 00:04:07 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:07ad07af78b05916ab8fc56533a4b62f2cd71a331974952ebad83195d92e4c2e`  
		Last Modified: Sat, 12 Dec 2026 00:04:30 GMT  
		Size: 5.3 MB (5345850 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e730572532c6839beeab55dd234b48c8c9ed2e797d65b4993fd143685fd5c4bb`  
		Last Modified: Sat, 12 Dec 2026 00:04:36 GMT  
		Size: 244.9 MB (244855220 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:29-ea-2-jdk-slim-trixie` - unknown; unknown

```console
$ docker pull openjdk@sha256:89184f91eb66f8e284860ffdfe1f8b035d3188e5e24d3cc93659c13a0ad5f118
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2302389 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a6401f91d2a6dec415ed83a39764ca9dde54c832eb3681a7f2ab9a3ab4486083`

```dockerfile
```

-	Layers:
	-	`sha256:6b01637cc05004ebfe9579efaf544e35b7a5ff318d98ae38c8d546b0c591083c`  
		Last Modified: Sat, 12 Dec 2026 00:04:30 GMT  
		Size: 2.3 MB (2284301 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3d50e8899a9a5c53dbe66e16cd1fc00978cbb78a84c2d81482c51e366b0bd21d`  
		Last Modified: Sat, 12 Dec 2026 00:04:30 GMT  
		Size: 18.1 KB (18088 bytes)  
		MIME: application/vnd.in-toto+json

### `openjdk:29-ea-2-jdk-slim-trixie` - linux; arm64 variant v8

```console
$ docker pull openjdk@sha256:0b116a3b86788a01c47dcb4042437bba3865589470669ab64a441daa3fee2be9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **278.7 MB (278738578 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d6e5d4cbf251dccb9e6735d7ca8d58562d0edeffe5161a6aa04c349f4cfbd2f4`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Sat, 12 Dec 2026 00:04:13 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates p11-kit 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 12 Dec 2026 00:04:29 GMT
ENV JAVA_HOME=/usr/local/openjdk-29
# Sat, 12 Dec 2026 00:04:29 GMT
ENV PATH=/usr/local/openjdk-29/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 12 Dec 2026 00:04:29 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:04:29 GMT
ENV JAVA_VERSION=29-ea+2
# Sat, 12 Dec 2026 00:04:29 GMT
RUN set -eux; 		arch="$(dpkg --print-architecture)"; 	case "$arch" in 		'amd64') 			downloadUrl='https://download.java.net/java/early_access/jdk29/2/GPL/openjdk-29-ea+2_linux-x64_bin.tar.gz'; 			downloadSha256='deda6d29f123756691f9a0a11d358eb8dc1be37c53f76431c2ea2df32a58d542'; 			;; 		'arm64') 			downloadUrl='https://download.java.net/java/early_access/jdk29/2/GPL/openjdk-29-ea+2_linux-aarch64_bin.tar.gz'; 			downloadSha256='0cbd960777f7d44b87a9313df07985953989d92d90babbeae48579109771e8bd'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget --progress=dot:giga -O openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		{ 		echo '#!/usr/bin/env bash'; 		echo 'set -Eeuo pipefail'; 		echo 'trust extract --overwrite --format=java-cacerts --filter=ca-anchors --purpose=server-auth "$JAVA_HOME/lib/security/cacerts"'; 	} > /etc/ca-certificates/update.d/docker-openjdk; 	chmod +x /etc/ca-certificates/update.d/docker-openjdk; 	/etc/ca-certificates/update.d/docker-openjdk; 		find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf; 	ldconfig; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Sat, 12 Dec 2026 00:04:29 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:746be52197b9c38c7cf72f46a39c4038bc70765ebdaa10d46e1075d9926b4d0b`  
		Last Modified: Sat, 12 Dec 2026 00:04:53 GMT  
		Size: 5.7 MB (5652930 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2a9e30fe85018b0160befce3833cc466661959184a929015976c8d897483ae2c`  
		Last Modified: Sat, 12 Dec 2026 00:04:58 GMT  
		Size: 242.9 MB (242887614 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:29-ea-2-jdk-slim-trixie` - unknown; unknown

```console
$ docker pull openjdk@sha256:fee9f8c7c6a720c6b1b7c49e96de3de05b593d8f67475e7818e767bb946a66e1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2302234 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4ed58bfa633094bdedb79c5f0aa580b82976705d753eab303aa0a816f31f9a85`

```dockerfile
```

-	Layers:
	-	`sha256:6e2b34632e5317448bcb2d00e8175f55c2e38be5e9d27fb90c8786af58d0ba99`  
		Last Modified: Sat, 12 Dec 2026 00:04:53 GMT  
		Size: 2.3 MB (2283979 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:533e750124c57b319e828402c8604c75f88781449d05fdb223ed5c7cd2524cbe`  
		Last Modified: Sat, 12 Dec 2026 00:04:52 GMT  
		Size: 18.3 KB (18255 bytes)  
		MIME: application/vnd.in-toto+json
