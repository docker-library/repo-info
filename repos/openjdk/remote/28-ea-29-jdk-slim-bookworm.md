## `openjdk:28-ea-29-jdk-slim-bookworm`

```console
$ docker pull openjdk@sha256:4de26a9dd4f7e6575fae92557f6d2625c1221a033ecc61b941b458ce99e6fa9a
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `openjdk:28-ea-29-jdk-slim-bookworm` - linux; amd64

```console
$ docker pull openjdk@sha256:304d03b96716417d56b432d60cfa33377f3e157a61a9392ea6b962c10a14fad7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **277.0 MB (276957395 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:62267775275fe489ba13c8fa35eac90a50ad7b6e75c8f7146bd1fc73760a88e8`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Fri, 18 Dec 2026 22:31:07 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates p11-kit 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 18 Dec 2026 22:31:22 GMT
ENV JAVA_HOME=/usr/local/openjdk-28
# Fri, 18 Dec 2026 22:31:22 GMT
ENV PATH=/usr/local/openjdk-28/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 18 Dec 2026 22:31:22 GMT
ENV LANG=C.UTF-8
# Fri, 18 Dec 2026 22:31:22 GMT
ENV JAVA_VERSION=28-ea+29
# Fri, 18 Dec 2026 22:31:22 GMT
RUN set -eux; 		arch="$(dpkg --print-architecture)"; 	case "$arch" in 		'amd64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/29/GPL/openjdk-28-ea+29_linux-x64_bin.tar.gz'; 			downloadSha256='d7ae4b5a940e6b4f9c52ce67dad2c41041c205e22e722353c4b9b6c5873a1dd1'; 			;; 		'arm64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/29/GPL/openjdk-28-ea+29_linux-aarch64_bin.tar.gz'; 			downloadSha256='197e4b403dcd22b27d3fd020db8e7495063793898da92f49bfaeafba1286c546'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget --progress=dot:giga -O openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		{ 		echo '#!/usr/bin/env bash'; 		echo 'set -Eeuo pipefail'; 		echo 'trust extract --overwrite --format=java-cacerts --filter=ca-anchors --purpose=server-auth "$JAVA_HOME/lib/security/cacerts"'; 	} > /etc/ca-certificates/update.d/docker-openjdk; 	chmod +x /etc/ca-certificates/update.d/docker-openjdk; 	/etc/ca-certificates/update.d/docker-openjdk; 		find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf; 	ldconfig; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Fri, 18 Dec 2026 22:31:22 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:b1dd3d113aab1041fd80cc61d9db7ffbc058f756bf46fc149a0d9aa8b85935f4`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 28.2 MB (28247960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f4ab561a010e47c5a2be447eed913f86618a62a8e491abe1729496b2a4ccd0d`  
		Last Modified: Fri, 18 Dec 2026 22:32:10 GMT  
		Size: 3.9 MB (3852355 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3449508ba65dc5d6c9bae6324cc03cdc5612755010f76a018e1ae0876f1cc9db`  
		Last Modified: Fri, 18 Dec 2026 22:32:14 GMT  
		Size: 244.9 MB (244857080 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:28-ea-29-jdk-slim-bookworm` - unknown; unknown

```console
$ docker pull openjdk@sha256:7b5d36ca742297b3205e39de351e886124765ce8463fe010e1de7149cd1f2a60
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.7 MB (2685277 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:67db0f57330b3fdfdf90c32cf4cdfbf7eb9233ff19582fe343fccf5d784e0ac6`

```dockerfile
```

-	Layers:
	-	`sha256:4134df6a70600349d9f0b22115c0391421681aa17bca5c7c9287ca3bf8e8b89e`  
		Last Modified: Fri, 18 Dec 2026 22:32:10 GMT  
		Size: 2.7 MB (2668406 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b37e48b9b5ab70c17d6b714b8e5ee88947b56238e259a5c442923b92ca7de2e3`  
		Last Modified: Fri, 18 Dec 2026 22:32:09 GMT  
		Size: 16.9 KB (16871 bytes)  
		MIME: application/vnd.in-toto+json

### `openjdk:28-ea-29-jdk-slim-bookworm` - linux; arm64 variant v8

```console
$ docker pull openjdk@sha256:869f5a3dc2ff78a6fa784c5365821297e448784c27964f146e3fa60690a7c7c9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **274.7 MB (274683669 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8552a2117e1bfdd2116592a50df97f0e8eec8898b837c1c540f1849479ac5bf3`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Fri, 18 Dec 2026 22:31:06 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates p11-kit 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 18 Dec 2026 22:31:21 GMT
ENV JAVA_HOME=/usr/local/openjdk-28
# Fri, 18 Dec 2026 22:31:21 GMT
ENV PATH=/usr/local/openjdk-28/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 18 Dec 2026 22:31:21 GMT
ENV LANG=C.UTF-8
# Fri, 18 Dec 2026 22:31:21 GMT
ENV JAVA_VERSION=28-ea+29
# Fri, 18 Dec 2026 22:31:21 GMT
RUN set -eux; 		arch="$(dpkg --print-architecture)"; 	case "$arch" in 		'amd64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/29/GPL/openjdk-28-ea+29_linux-x64_bin.tar.gz'; 			downloadSha256='d7ae4b5a940e6b4f9c52ce67dad2c41041c205e22e722353c4b9b6c5873a1dd1'; 			;; 		'arm64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/29/GPL/openjdk-28-ea+29_linux-aarch64_bin.tar.gz'; 			downloadSha256='197e4b403dcd22b27d3fd020db8e7495063793898da92f49bfaeafba1286c546'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget --progress=dot:giga -O openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		{ 		echo '#!/usr/bin/env bash'; 		echo 'set -Eeuo pipefail'; 		echo 'trust extract --overwrite --format=java-cacerts --filter=ca-anchors --purpose=server-auth "$JAVA_HOME/lib/security/cacerts"'; 	} > /etc/ca-certificates/update.d/docker-openjdk; 	chmod +x /etc/ca-certificates/update.d/docker-openjdk; 	/etc/ca-certificates/update.d/docker-openjdk; 		find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf; 	ldconfig; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Fri, 18 Dec 2026 22:31:21 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:7f1aa0b5c351d0542b2066749ed47608e5873bcdd1fd14f4df6f0a05cac02f8e`  
		Last Modified: Tue, 24 Nov 2026 03:40:09 GMT  
		Size: 28.1 MB (28144305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dc932119c570928365e34869ef0a862b52b9741bc441dd4ef0dcb9ebd83990dd`  
		Last Modified: Fri, 18 Dec 2026 22:32:11 GMT  
		Size: 3.7 MB (3666932 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8ba9a74b3a1cdc5486db1378bd10c0133a76837565a59c43822fa14f15a37c4c`  
		Last Modified: Fri, 18 Dec 2026 22:32:16 GMT  
		Size: 242.9 MB (242872432 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:28-ea-29-jdk-slim-bookworm` - unknown; unknown

```console
$ docker pull openjdk@sha256:7dda70b3b2a4ce89c66e427a7abb64fe412968eaeeed6e8263134d8c8f3e6f38
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.7 MB (2685029 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:12dfb488dd7a6d4548ba4d24dd5653cbce92b9df4e236c9f8fc17ff98d162b39`

```dockerfile
```

-	Layers:
	-	`sha256:b2af2b13344d4848b33ab20a33e8751cf1f0020d1f85e55082b144aea2ad2c31`  
		Last Modified: Fri, 18 Dec 2026 22:32:11 GMT  
		Size: 2.7 MB (2668040 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6c96a625d7c78c1fd01b9fcf7739fb05c688abb5192ff92359f4f1ce2291ed5a`  
		Last Modified: Fri, 18 Dec 2026 22:32:11 GMT  
		Size: 17.0 KB (16989 bytes)  
		MIME: application/vnd.in-toto+json
