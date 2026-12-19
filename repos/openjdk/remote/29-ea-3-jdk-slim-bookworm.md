## `openjdk:29-ea-3-jdk-slim-bookworm`

```console
$ docker pull openjdk@sha256:41f5431f637c2da360bf4295f4cc435f0d5a6314700e808ad38a41e44ff4e43d
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `openjdk:29-ea-3-jdk-slim-bookworm` - linux; amd64

```console
$ docker pull openjdk@sha256:3ac69c20507f43f9c190bf729a57627bfa8210a1c0c7889e791cbd3b83908af0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **277.0 MB (277038909 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:87404b81571c4a00ee0bc4efbb3d67503e0aabc0db5df8a021e50786e5acd359`
-	Default Command: `["jshell"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:45:30 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates p11-kit 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:45:43 GMT
ENV JAVA_HOME=/usr/local/openjdk-29
# Sat, 19 Dec 2026 02:45:43 GMT
ENV PATH=/usr/local/openjdk-29/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:45:43 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:45:43 GMT
ENV JAVA_VERSION=29-ea+3
# Sat, 19 Dec 2026 02:45:43 GMT
RUN set -eux; 		arch="$(dpkg --print-architecture)"; 	case "$arch" in 		'amd64') 			downloadUrl='https://download.java.net/java/early_access/jdk29/3/GPL/openjdk-29-ea+3_linux-x64_bin.tar.gz'; 			downloadSha256='f6fd82cbe1d1a6eed3ffe0ce3db39fea1446e5f1ff74ea74e996b54e8aea7e4a'; 			;; 		'arm64') 			downloadUrl='https://download.java.net/java/early_access/jdk29/3/GPL/openjdk-29-ea+3_linux-aarch64_bin.tar.gz'; 			downloadSha256='dc276d15e278d8fb02193d8430ca823edfcfcde70c33ab98098c382bf4d9bac6'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget --progress=dot:giga -O openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		{ 		echo '#!/usr/bin/env bash'; 		echo 'set -Eeuo pipefail'; 		echo 'trust extract --overwrite --format=java-cacerts --filter=ca-anchors --purpose=server-auth "$JAVA_HOME/lib/security/cacerts"'; 	} > /etc/ca-certificates/update.d/docker-openjdk; 	chmod +x /etc/ca-certificates/update.d/docker-openjdk; 	/etc/ca-certificates/update.d/docker-openjdk; 		find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf; 	ldconfig; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Sat, 19 Dec 2026 02:45:43 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:4f533ded413922a274cb1da49863b31e97ccade8007d1238b7644a7534bc3200`  
		Last Modified: Sat, 19 Dec 2026 01:16:14 GMT  
		Size: 28.3 MB (28253783 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1a759e45d8c76c340c3d697dd451e0666f8a296e192e600fe7004ae78f80b126`  
		Last Modified: Sat, 19 Dec 2026 02:46:28 GMT  
		Size: 3.9 MB (3852327 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ae14b62cc4c2d277b5d6cc531fba4bf2bf01c47d9b4272791f88d9667e342ebd`  
		Last Modified: Sat, 19 Dec 2026 02:46:35 GMT  
		Size: 244.9 MB (244932799 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:29-ea-3-jdk-slim-bookworm` - unknown; unknown

```console
$ docker pull openjdk@sha256:81732fba76ffb27330ca1a3847d642d39d83dd0f0c15a7ae2bc582090abb1b46
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.7 MB (2685344 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c76f411e6e59bfdda7840d79f4661945afc6245a78b85e6f075638a6d0d372ff`

```dockerfile
```

-	Layers:
	-	`sha256:e144d49b930f47484a1ef0c2171d037056e71840a82b6a3c26e620ac594bc707`  
		Last Modified: Sat, 19 Dec 2026 02:46:28 GMT  
		Size: 2.7 MB (2668486 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9fa65e0d02e1fa19ffebffd8f356df1b5d0ec5d2831ebabbe6dc72004c20d4cf`  
		Last Modified: Sat, 19 Dec 2026 02:46:28 GMT  
		Size: 16.9 KB (16858 bytes)  
		MIME: application/vnd.in-toto+json

### `openjdk:29-ea-3-jdk-slim-bookworm` - linux; arm64 variant v8

```console
$ docker pull openjdk@sha256:8b88bf4b5e97ddf17dbd057ac118bc36fba25902a5589b3701aa1258d679f039
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **274.7 MB (274746847 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ce6f4c7f586c54bf36f409d1d38d38a6d8fc89d80980f9bbdbc8f290ccf863eb`
-	Default Command: `["jshell"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:50:13 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates p11-kit 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:50:27 GMT
ENV JAVA_HOME=/usr/local/openjdk-29
# Sat, 19 Dec 2026 02:50:27 GMT
ENV PATH=/usr/local/openjdk-29/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:50:27 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:50:27 GMT
ENV JAVA_VERSION=29-ea+3
# Sat, 19 Dec 2026 02:50:27 GMT
RUN set -eux; 		arch="$(dpkg --print-architecture)"; 	case "$arch" in 		'amd64') 			downloadUrl='https://download.java.net/java/early_access/jdk29/3/GPL/openjdk-29-ea+3_linux-x64_bin.tar.gz'; 			downloadSha256='f6fd82cbe1d1a6eed3ffe0ce3db39fea1446e5f1ff74ea74e996b54e8aea7e4a'; 			;; 		'arm64') 			downloadUrl='https://download.java.net/java/early_access/jdk29/3/GPL/openjdk-29-ea+3_linux-aarch64_bin.tar.gz'; 			downloadSha256='dc276d15e278d8fb02193d8430ca823edfcfcde70c33ab98098c382bf4d9bac6'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget --progress=dot:giga -O openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		{ 		echo '#!/usr/bin/env bash'; 		echo 'set -Eeuo pipefail'; 		echo 'trust extract --overwrite --format=java-cacerts --filter=ca-anchors --purpose=server-auth "$JAVA_HOME/lib/security/cacerts"'; 	} > /etc/ca-certificates/update.d/docker-openjdk; 	chmod +x /etc/ca-certificates/update.d/docker-openjdk; 	/etc/ca-certificates/update.d/docker-openjdk; 		find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf; 	ldconfig; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Sat, 19 Dec 2026 02:50:27 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:e8aec582d9747d2837a39db4c7b4a443b1e28562159b1ad600f6237f25b83900`  
		Last Modified: Sat, 19 Dec 2026 01:15:56 GMT  
		Size: 28.2 MB (28154115 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:69d823f0b15d74c426a40b639a0908e8d52e8a84d3128476c7939cb842183abf`  
		Last Modified: Sat, 19 Dec 2026 02:51:24 GMT  
		Size: 3.7 MB (3666919 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:03a1d0c1d720dca18e1440d8fc67397bc9d9337ede2ac834faae8006918921c3`  
		Last Modified: Sat, 19 Dec 2026 02:51:30 GMT  
		Size: 242.9 MB (242925813 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:29-ea-3-jdk-slim-bookworm` - unknown; unknown

```console
$ docker pull openjdk@sha256:4590635fab4b694f697915e5c27ec59d7f6674efd62f01db78722dbf9c29efc0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.7 MB (2685096 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:71398d05337ac3400175694b12109ecccc0eceb48ffa5650d212d4a949d47f5a`

```dockerfile
```

-	Layers:
	-	`sha256:27c96e6588b705cb704535ef00359534dad875f95a7af0cb140dcdbbe4a594a5`  
		Last Modified: Sat, 19 Dec 2026 02:51:24 GMT  
		Size: 2.7 MB (2668120 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:06dec2d44dbd9389fe3161d2ba1a3bb00b3fd5e291c4da2da36d00531145f582`  
		Last Modified: Sat, 19 Dec 2026 02:51:24 GMT  
		Size: 17.0 KB (16976 bytes)  
		MIME: application/vnd.in-toto+json
