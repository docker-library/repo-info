## `openjdk:29-ea-3-jdk-slim-trixie`

```console
$ docker pull openjdk@sha256:1fe1440191f86151f4c71981481e02495ea21d08f363283309f547a4e367672c
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `openjdk:29-ea-3-jdk-slim-trixie` - linux; amd64

```console
$ docker pull openjdk@sha256:095c89ef02f0f80287fa34f12bcd88a0e2477edccfac2b9582fdf58e13e19da6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **277.2 MB (277231289 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b8d4f8d84d75dfccf7af3ac85d9dc1572f7b9fbeedf8d6790594a76c6e22f34a`
-	Default Command: `["jshell"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:45:24 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates p11-kit 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:45:40 GMT
ENV JAVA_HOME=/usr/local/openjdk-29
# Sat, 19 Dec 2026 02:45:40 GMT
ENV PATH=/usr/local/openjdk-29/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:45:40 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:45:40 GMT
ENV JAVA_VERSION=29-ea+3
# Sat, 19 Dec 2026 02:45:40 GMT
RUN set -eux; 		arch="$(dpkg --print-architecture)"; 	case "$arch" in 		'amd64') 			downloadUrl='https://download.java.net/java/early_access/jdk29/3/GPL/openjdk-29-ea+3_linux-x64_bin.tar.gz'; 			downloadSha256='f6fd82cbe1d1a6eed3ffe0ce3db39fea1446e5f1ff74ea74e996b54e8aea7e4a'; 			;; 		'arm64') 			downloadUrl='https://download.java.net/java/early_access/jdk29/3/GPL/openjdk-29-ea+3_linux-aarch64_bin.tar.gz'; 			downloadSha256='dc276d15e278d8fb02193d8430ca823edfcfcde70c33ab98098c382bf4d9bac6'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget --progress=dot:giga -O openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		{ 		echo '#!/usr/bin/env bash'; 		echo 'set -Eeuo pipefail'; 		echo 'trust extract --overwrite --format=java-cacerts --filter=ca-anchors --purpose=server-auth "$JAVA_HOME/lib/security/cacerts"'; 	} > /etc/ca-certificates/update.d/docker-openjdk; 	chmod +x /etc/ca-certificates/update.d/docker-openjdk; 	/etc/ca-certificates/update.d/docker-openjdk; 		find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf; 	ldconfig; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Sat, 19 Dec 2026 02:45:40 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7e22946e4679c817e3a24e8253faaa0349934c05c98a5e84f7d0a8010d33c1f1`  
		Last Modified: Sat, 19 Dec 2026 02:46:26 GMT  
		Size: 2.4 MB (2372228 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a901b9434ea34d12264bf87eb1965316e188db6cfe37f019eab4412e6d94d965`  
		Last Modified: Sat, 19 Dec 2026 02:46:31 GMT  
		Size: 244.9 MB (244929246 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:29-ea-3-jdk-slim-trixie` - unknown; unknown

```console
$ docker pull openjdk@sha256:c2d53fedf81b7c2ec804826543f1ace16b2d1fa5bf43c7bc109ee4e1142297e8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2317742 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1b06c13184ef2d6631af415c26c2aac89c2471c4406ac1cf6ebeaa9028a8db12`

```dockerfile
```

-	Layers:
	-	`sha256:8c4240ec6e220ddb3fb13472b48629effab7dc82a7039bf2a61e49df506be767`  
		Last Modified: Sat, 19 Dec 2026 02:46:26 GMT  
		Size: 2.3 MB (2299654 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:bc015df53e2a9dfa155cc24812806837a3c279ecafbd5adb626f9ead131a56ca`  
		Last Modified: Sat, 19 Dec 2026 02:46:26 GMT  
		Size: 18.1 KB (18088 bytes)  
		MIME: application/vnd.in-toto+json

### `openjdk:29-ea-3-jdk-slim-trixie` - linux; arm64 variant v8

```console
$ docker pull openjdk@sha256:dbec1d9d90a0ba9ce8c427e9b33457e41f14203e33cb0be843964638e9c94aaf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **275.5 MB (275522687 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1e7a98517f8dd518522722952a96b5409cf472170815e79fc06f41d8bf7077f0`
-	Default Command: `["jshell"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:49:44 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates p11-kit 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:50:00 GMT
ENV JAVA_HOME=/usr/local/openjdk-29
# Sat, 19 Dec 2026 02:50:00 GMT
ENV PATH=/usr/local/openjdk-29/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:50:00 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:50:00 GMT
ENV JAVA_VERSION=29-ea+3
# Sat, 19 Dec 2026 02:50:00 GMT
RUN set -eux; 		arch="$(dpkg --print-architecture)"; 	case "$arch" in 		'amd64') 			downloadUrl='https://download.java.net/java/early_access/jdk29/3/GPL/openjdk-29-ea+3_linux-x64_bin.tar.gz'; 			downloadSha256='f6fd82cbe1d1a6eed3ffe0ce3db39fea1446e5f1ff74ea74e996b54e8aea7e4a'; 			;; 		'arm64') 			downloadUrl='https://download.java.net/java/early_access/jdk29/3/GPL/openjdk-29-ea+3_linux-aarch64_bin.tar.gz'; 			downloadSha256='dc276d15e278d8fb02193d8430ca823edfcfcde70c33ab98098c382bf4d9bac6'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget --progress=dot:giga -O openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		{ 		echo '#!/usr/bin/env bash'; 		echo 'set -Eeuo pipefail'; 		echo 'trust extract --overwrite --format=java-cacerts --filter=ca-anchors --purpose=server-auth "$JAVA_HOME/lib/security/cacerts"'; 	} > /etc/ca-certificates/update.d/docker-openjdk; 	chmod +x /etc/ca-certificates/update.d/docker-openjdk; 	/etc/ca-certificates/update.d/docker-openjdk; 		find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf; 	ldconfig; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Sat, 19 Dec 2026 02:50:00 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e5bb0f6ff75e64e60822a98d0c164f634c4b67ce962286d1471c230122a9b277`  
		Last Modified: Sat, 19 Dec 2026 02:51:12 GMT  
		Size: 2.3 MB (2315737 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eb2ea1e55623e1b2c8c252bce25c869b7bf2b4f093ebcdca08dd0674048757ab`  
		Last Modified: Sat, 19 Dec 2026 02:51:18 GMT  
		Size: 242.9 MB (242922659 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:29-ea-3-jdk-slim-trixie` - unknown; unknown

```console
$ docker pull openjdk@sha256:fcf51af3b9cf74504450cc7fad60bbcb2af3b012510481a0e4d3a995bf62023b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2317615 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2039fef375a65b157265edaa9bc2bfbb169a109a9adeaa7ed6afffcb320d4602`

```dockerfile
```

-	Layers:
	-	`sha256:32453161f6f7020cd1a0185bd965502022a8940524c1a6cfe880dd3cfbdd3652`  
		Last Modified: Sat, 19 Dec 2026 02:51:13 GMT  
		Size: 2.3 MB (2299360 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:76680481bb1352892fc835fd32a8a166cd1247419af3fa2d22a5fbe5472edeca`  
		Last Modified: Sat, 19 Dec 2026 02:51:12 GMT  
		Size: 18.3 KB (18255 bytes)  
		MIME: application/vnd.in-toto+json
