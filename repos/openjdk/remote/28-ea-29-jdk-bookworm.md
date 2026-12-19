## `openjdk:28-ea-29-jdk-bookworm`

```console
$ docker pull openjdk@sha256:6aac6874d499bd19305cace49897a328466a850c999ff3373727bd60f99a9ec6
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `openjdk:28-ea-29-jdk-bookworm` - linux; amd64

```console
$ docker pull openjdk@sha256:a32b76b0d608bf2eae95824c3fa76f9b87a52a328165ad20dbee423bf59da31c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **398.6 MB (398598645 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4e207396c318e6414e84e33aa0bf906ae8367c5c1962eb805e4357e425f3d425`
-	Default Command: `["jshell"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:40:42 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:26:09 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 04:15:01 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		bzip2 		unzip 		xz-utils 				binutils 				fontconfig libfreetype6 				ca-certificates p11-kit 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 04:15:12 GMT
ENV JAVA_HOME=/usr/local/openjdk-28
# Sat, 19 Dec 2026 04:15:12 GMT
ENV PATH=/usr/local/openjdk-28/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 04:15:12 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 04:15:12 GMT
ENV JAVA_VERSION=28-ea+29
# Sat, 19 Dec 2026 04:15:12 GMT
RUN set -eux; 		arch="$(dpkg --print-architecture)"; 	case "$arch" in 		'amd64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/29/GPL/openjdk-28-ea+29_linux-x64_bin.tar.gz'; 			downloadSha256='d7ae4b5a940e6b4f9c52ce67dad2c41041c205e22e722353c4b9b6c5873a1dd1'; 			;; 		'arm64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/29/GPL/openjdk-28-ea+29_linux-aarch64_bin.tar.gz'; 			downloadSha256='197e4b403dcd22b27d3fd020db8e7495063793898da92f49bfaeafba1286c546'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		wget --progress=dot:giga -O openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		{ 		echo '#!/usr/bin/env bash'; 		echo 'set -Eeuo pipefail'; 		echo 'trust extract --overwrite --format=java-cacerts --filter=ca-anchors --purpose=server-auth "$JAVA_HOME/lib/security/cacerts"'; 	} > /etc/ca-certificates/update.d/docker-openjdk; 	chmod +x /etc/ca-certificates/update.d/docker-openjdk; 	/etc/ca-certificates/update.d/docker-openjdk; 		find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf; 	ldconfig; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Sat, 19 Dec 2026 04:15:12 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:7a0f09ed50fc45b7720dfd8e71b473402e44de0efabdc9f035e153a488a19033`  
		Last Modified: Sat, 19 Dec 2026 01:15:57 GMT  
		Size: 48.5 MB (48533776 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:947a1ddac05962828b377dd99187238e77dba9c240bdc36c788f0b9d61ad614d`  
		Last Modified: Sat, 19 Dec 2026 02:40:51 GMT  
		Size: 23.9 MB (23873314 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ed3691e25b330046d75e04544f29e59b59c6b0fd531b884644deae890d083a56`  
		Last Modified: Sat, 19 Dec 2026 03:26:30 GMT  
		Size: 64.4 MB (64432519 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dd0a647543711081b91d0f16387564f588e4a4669fcd9098f2738801a449533d`  
		Last Modified: Sat, 19 Dec 2026 04:16:13 GMT  
		Size: 16.9 MB (16949846 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e86d2584def9c5645332a60813265231915ed47e3147c046d3dc844e11f39d01`  
		Last Modified: Sat, 19 Dec 2026 04:16:17 GMT  
		Size: 244.8 MB (244809190 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:28-ea-29-jdk-bookworm` - unknown; unknown

```console
$ docker pull openjdk@sha256:5f39b024d78c49464dab1c6463210cb9568ea045ce02d84d068801b560de34a0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.7 MB (8746239 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5b7aa9be5f29af6aebf68ccdd575306cd485d8380ca14cbdccdac23050fa3a7b`

```dockerfile
```

-	Layers:
	-	`sha256:4ef7958c68925a4865a91f9046a9781603489fc9341c95126441d6bcda32c69b`  
		Last Modified: Sat, 19 Dec 2026 04:16:12 GMT  
		Size: 8.7 MB (8728300 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:effd6a48bb6c47ac2d9b1001ca5777e9be3b6eced71179f41ea7ab5a58d8a16f`  
		Last Modified: Sat, 19 Dec 2026 04:16:12 GMT  
		Size: 17.9 KB (17939 bytes)  
		MIME: application/vnd.in-toto+json

### `openjdk:28-ea-29-jdk-bookworm` - linux; arm64 variant v8

```console
$ docker pull openjdk@sha256:6a362e8ac9723d1a57e4206499ccd1f48ce1ad2bba17d86ff523ffcd5918fe4e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **397.0 MB (396958083 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7a99d2627c26c636e4ee9fd729677bebc7c9fc4c781f8a0bed850f7edb90f052`
-	Default Command: `["jshell"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:44:53 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:35:52 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 04:20:31 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		bzip2 		unzip 		xz-utils 				binutils 				fontconfig libfreetype6 				ca-certificates p11-kit 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 04:20:42 GMT
ENV JAVA_HOME=/usr/local/openjdk-28
# Sat, 19 Dec 2026 04:20:42 GMT
ENV PATH=/usr/local/openjdk-28/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 04:20:42 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 04:20:42 GMT
ENV JAVA_VERSION=28-ea+29
# Sat, 19 Dec 2026 04:20:42 GMT
RUN set -eux; 		arch="$(dpkg --print-architecture)"; 	case "$arch" in 		'amd64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/29/GPL/openjdk-28-ea+29_linux-x64_bin.tar.gz'; 			downloadSha256='d7ae4b5a940e6b4f9c52ce67dad2c41041c205e22e722353c4b9b6c5873a1dd1'; 			;; 		'arm64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/29/GPL/openjdk-28-ea+29_linux-aarch64_bin.tar.gz'; 			downloadSha256='197e4b403dcd22b27d3fd020db8e7495063793898da92f49bfaeafba1286c546'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		wget --progress=dot:giga -O openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		{ 		echo '#!/usr/bin/env bash'; 		echo 'set -Eeuo pipefail'; 		echo 'trust extract --overwrite --format=java-cacerts --filter=ca-anchors --purpose=server-auth "$JAVA_HOME/lib/security/cacerts"'; 	} > /etc/ca-certificates/update.d/docker-openjdk; 	chmod +x /etc/ca-certificates/update.d/docker-openjdk; 	/etc/ca-certificates/update.d/docker-openjdk; 		find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf; 	ldconfig; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Sat, 19 Dec 2026 04:20:42 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:100f19ce285856fb5d4ea208918929481fc18e73f4b87af515524504594d85d7`  
		Last Modified: Sat, 19 Dec 2026 01:15:51 GMT  
		Size: 48.4 MB (48431337 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8e2dcdbb83190b2982a74ce37cdad0665e06f439777b45bcda1ad8ded3889116`  
		Last Modified: Sat, 19 Dec 2026 02:45:05 GMT  
		Size: 23.4 MB (23440423 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:462a9581d6a790fc9821b1de2d78a7300a9044759c8a2c74b4aabb0f130077e2`  
		Last Modified: Sat, 19 Dec 2026 03:36:14 GMT  
		Size: 64.5 MB (64528176 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9967c98b138f21587452cbee6275747c5f28f3cf1e4a83d0b09bb10cf68936ac`  
		Last Modified: Sat, 19 Dec 2026 04:21:47 GMT  
		Size: 17.7 MB (17734119 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c009911befc365aac9e98e573010ae8fb3e27a9473bdf52f3b7c3308523e3044`  
		Last Modified: Sat, 19 Dec 2026 04:21:52 GMT  
		Size: 242.8 MB (242824028 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:28-ea-29-jdk-bookworm` - unknown; unknown

```console
$ docker pull openjdk@sha256:40ee7c93f16574ce92d15655f60ee6cd24dbca8dc3010bafe27f204331baaea5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.9 MB (8883203 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:64896818f8f2f5086cf6e6f35294057f2caf07d8591a1788d11ccf82c00dc1d2`

```dockerfile
```

-	Layers:
	-	`sha256:3f005e2ef50fe403202e64c054ec9d22b23f28ed5d9b496f8fb9c37b6663bfb8`  
		Last Modified: Sat, 19 Dec 2026 04:21:47 GMT  
		Size: 8.9 MB (8865145 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:416a1edf548213c91904ac7e9237f1e46592b6774dfa59d0d08de49599bfbd0d`  
		Last Modified: Sat, 19 Dec 2026 04:21:46 GMT  
		Size: 18.1 KB (18058 bytes)  
		MIME: application/vnd.in-toto+json
