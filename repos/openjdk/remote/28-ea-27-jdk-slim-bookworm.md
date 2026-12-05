## `openjdk:28-ea-27-jdk-slim-bookworm`

```console
$ docker pull openjdk@sha256:648fbf3a811ea2bd6ea03739cdd79a1bc923a0682a73077016d83bfd7937c86c
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `openjdk:28-ea-27-jdk-slim-bookworm` - linux; amd64

```console
$ docker pull openjdk@sha256:10dfdea20fb18c85d78beed1edc86d1ca072ab170a0533ac9f7f822773ea6137
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **276.9 MB (276932277 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:18b8715b670726751995f976a54e6e61be66babfd7e08cb8feb21ea03b3ae5e2`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Fri, 04 Dec 2026 23:03:56 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates p11-kit 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 04 Dec 2026 23:04:11 GMT
ENV JAVA_HOME=/usr/local/openjdk-28
# Fri, 04 Dec 2026 23:04:11 GMT
ENV PATH=/usr/local/openjdk-28/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 04 Dec 2026 23:04:11 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 23:04:11 GMT
ENV JAVA_VERSION=28-ea+27
# Fri, 04 Dec 2026 23:04:11 GMT
RUN set -eux; 		arch="$(dpkg --print-architecture)"; 	case "$arch" in 		'amd64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/27/GPL/openjdk-28-ea+27_linux-x64_bin.tar.gz'; 			downloadSha256='f3b49503e055cc9607ea0204ddf822a0f83a3c552b253c0bb2250d42239217c3'; 			;; 		'arm64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/27/GPL/openjdk-28-ea+27_linux-aarch64_bin.tar.gz'; 			downloadSha256='62a878d0bebddab0c58ccc1f37971b39668e628651ca39b62b844655ff450eb2'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget --progress=dot:giga -O openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		{ 		echo '#!/usr/bin/env bash'; 		echo 'set -Eeuo pipefail'; 		echo 'trust extract --overwrite --format=java-cacerts --filter=ca-anchors --purpose=server-auth "$JAVA_HOME/lib/security/cacerts"'; 	} > /etc/ca-certificates/update.d/docker-openjdk; 	chmod +x /etc/ca-certificates/update.d/docker-openjdk; 	/etc/ca-certificates/update.d/docker-openjdk; 		find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf; 	ldconfig; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Fri, 04 Dec 2026 23:04:11 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:b1dd3d113aab1041fd80cc61d9db7ffbc058f756bf46fc149a0d9aa8b85935f4`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 28.2 MB (28247960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d042eb9863f275d3de59d4c875d7dd87d2a8366f35ee9eb548953b9624eaeb22`  
		Last Modified: Fri, 04 Dec 2026 23:04:35 GMT  
		Size: 3.9 MB (3852385 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:76ada29a5a1745ba4655abf3a0b34b68ca5d59ce614f10bd6dab434ff6b05116`  
		Last Modified: Fri, 04 Dec 2026 23:04:39 GMT  
		Size: 244.8 MB (244831932 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:28-ea-27-jdk-slim-bookworm` - unknown; unknown

```console
$ docker pull openjdk@sha256:76ed90d02dba61bd54d341bc2f03779d3cc666dcaa4eb629ef0152578cbcf172
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.7 MB (2671353 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bfa8ccc33bce520b3237a3153c27bbc767f25640c45cd9d9fc36b26573ae4ea9`

```dockerfile
```

-	Layers:
	-	`sha256:e83045799bf370ce2fe9c42203d5516077334b59fbba93ad38a6ade87a90529a`  
		Last Modified: Fri, 04 Dec 2026 23:04:34 GMT  
		Size: 2.7 MB (2654482 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:bbe3d8b42d1f2bdcbf03eb4006092c7e98017807c1cc567f92e7c4ace423dd7a`  
		Last Modified: Fri, 04 Dec 2026 23:04:34 GMT  
		Size: 16.9 KB (16871 bytes)  
		MIME: application/vnd.in-toto+json

### `openjdk:28-ea-27-jdk-slim-bookworm` - linux; arm64 variant v8

```console
$ docker pull openjdk@sha256:687239f9625266807898d7bd30246ad96e6837cf87991e06975c434d73ab4daa
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **274.7 MB (274651774 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ca492e6c4893246c1e97c6ec7072e43fdf35d20a6f2e5999663434ec0e2a1133`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Fri, 04 Dec 2026 23:24:36 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates p11-kit 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 04 Dec 2026 23:24:57 GMT
ENV JAVA_HOME=/usr/local/openjdk-28
# Fri, 04 Dec 2026 23:24:57 GMT
ENV PATH=/usr/local/openjdk-28/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 04 Dec 2026 23:24:57 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 23:24:57 GMT
ENV JAVA_VERSION=28-ea+27
# Fri, 04 Dec 2026 23:24:57 GMT
RUN set -eux; 		arch="$(dpkg --print-architecture)"; 	case "$arch" in 		'amd64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/27/GPL/openjdk-28-ea+27_linux-x64_bin.tar.gz'; 			downloadSha256='f3b49503e055cc9607ea0204ddf822a0f83a3c552b253c0bb2250d42239217c3'; 			;; 		'arm64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/27/GPL/openjdk-28-ea+27_linux-aarch64_bin.tar.gz'; 			downloadSha256='62a878d0bebddab0c58ccc1f37971b39668e628651ca39b62b844655ff450eb2'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget --progress=dot:giga -O openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		{ 		echo '#!/usr/bin/env bash'; 		echo 'set -Eeuo pipefail'; 		echo 'trust extract --overwrite --format=java-cacerts --filter=ca-anchors --purpose=server-auth "$JAVA_HOME/lib/security/cacerts"'; 	} > /etc/ca-certificates/update.d/docker-openjdk; 	chmod +x /etc/ca-certificates/update.d/docker-openjdk; 	/etc/ca-certificates/update.d/docker-openjdk; 		find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf; 	ldconfig; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Fri, 04 Dec 2026 23:24:57 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:7f1aa0b5c351d0542b2066749ed47608e5873bcdd1fd14f4df6f0a05cac02f8e`  
		Last Modified: Tue, 24 Nov 2026 03:40:09 GMT  
		Size: 28.1 MB (28144305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cf29af464452b23a8287d25204a6ec3da118f5a9c46d1ac9855bafecdcfe879d`  
		Last Modified: Fri, 04 Dec 2026 23:25:20 GMT  
		Size: 3.7 MB (3666921 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:864e2df7bacb5785dbe0c1473ae20dde9a21d99e824f47a2ab8f96b26bb8883f`  
		Last Modified: Fri, 04 Dec 2026 23:25:25 GMT  
		Size: 242.8 MB (242840548 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:28-ea-27-jdk-slim-bookworm` - unknown; unknown

```console
$ docker pull openjdk@sha256:a97d7d7bab2453e0e5f6cfa9723a9de9514b49e6ef61a927a4b87fecd55e5c15
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.7 MB (2671106 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:95d9c6bb061f6821d1066544402163b4074cd3323bcd893c0cf6eaae04883b10`

```dockerfile
```

-	Layers:
	-	`sha256:11a8c31e372183883c80241139124e8d55befc6cc35858488e1e15c99b5b846f`  
		Last Modified: Fri, 04 Dec 2026 23:25:20 GMT  
		Size: 2.7 MB (2654116 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:653b10c25e5ec8e7d7403c9990af491515eda84559a802a63aca4e56cc2b79ff`  
		Last Modified: Fri, 04 Dec 2026 23:25:20 GMT  
		Size: 17.0 KB (16990 bytes)  
		MIME: application/vnd.in-toto+json
