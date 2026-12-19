## `openjdk:29-ea-3-jdk-bookworm`

```console
$ docker pull openjdk@sha256:a572d00cfc2188f7a69eb0e50962065e45c1f8fc58441912c013a9d4e956b26a
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `openjdk:29-ea-3-jdk-bookworm` - linux; amd64

```console
$ docker pull openjdk@sha256:e0d0f856491914292a57a842f9a6ffca26cb8f09958945596e3395cb2ac311bd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **398.7 MB (398669463 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:29d79da892a8f1058aca8a7f266f701cc7e50d69caac1a6da07ebe02179a9ee1`
-	Default Command: `["jshell"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:40:42 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 03:26:09 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 04:18:36 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		bzip2 		unzip 		xz-utils 				binutils 				fontconfig libfreetype6 				ca-certificates p11-kit 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 04:18:47 GMT
ENV JAVA_HOME=/usr/local/openjdk-29
# Sat, 19 Dec 2026 04:18:47 GMT
ENV PATH=/usr/local/openjdk-29/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 04:18:47 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 04:18:47 GMT
ENV JAVA_VERSION=29-ea+3
# Sat, 19 Dec 2026 04:18:47 GMT
RUN set -eux; 		arch="$(dpkg --print-architecture)"; 	case "$arch" in 		'amd64') 			downloadUrl='https://download.java.net/java/early_access/jdk29/3/GPL/openjdk-29-ea+3_linux-x64_bin.tar.gz'; 			downloadSha256='f6fd82cbe1d1a6eed3ffe0ce3db39fea1446e5f1ff74ea74e996b54e8aea7e4a'; 			;; 		'arm64') 			downloadUrl='https://download.java.net/java/early_access/jdk29/3/GPL/openjdk-29-ea+3_linux-aarch64_bin.tar.gz'; 			downloadSha256='dc276d15e278d8fb02193d8430ca823edfcfcde70c33ab98098c382bf4d9bac6'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		wget --progress=dot:giga -O openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		{ 		echo '#!/usr/bin/env bash'; 		echo 'set -Eeuo pipefail'; 		echo 'trust extract --overwrite --format=java-cacerts --filter=ca-anchors --purpose=server-auth "$JAVA_HOME/lib/security/cacerts"'; 	} > /etc/ca-certificates/update.d/docker-openjdk; 	chmod +x /etc/ca-certificates/update.d/docker-openjdk; 	/etc/ca-certificates/update.d/docker-openjdk; 		find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf; 	ldconfig; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Sat, 19 Dec 2026 04:18:47 GMT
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
	-	`sha256:5f5264c2d9bef704bb03e2d4d0ec02c3416192d76b576fa781aea88b5207ea0d`  
		Last Modified: Sat, 19 Dec 2026 04:19:38 GMT  
		Size: 16.9 MB (16949974 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fe0b8d905afb1b9c1f12047169148695ba090ad965e3c2c828ea514377911f8b`  
		Last Modified: Sat, 19 Dec 2026 04:19:43 GMT  
		Size: 244.9 MB (244879880 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:29-ea-3-jdk-bookworm` - unknown; unknown

```console
$ docker pull openjdk@sha256:28e5d7d3b4af2b72c9b852da5b00ac5fc5326f85f69b6d9744e867b20f28d9d9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.7 MB (8746213 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9c0577456902db2e67f9e673b86092119141ae9266e95998f91886df13423216`

```dockerfile
```

-	Layers:
	-	`sha256:eb08a371fafe5ca5f259344ac1755636fb2b1e01007d7918be1dc3df2f18a278`  
		Last Modified: Sat, 19 Dec 2026 04:19:38 GMT  
		Size: 8.7 MB (8728292 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:645b179b160803fa36572423a24a8718f76261b7a768c7e73caada1086a39a41`  
		Last Modified: Sat, 19 Dec 2026 04:19:37 GMT  
		Size: 17.9 KB (17921 bytes)  
		MIME: application/vnd.in-toto+json

### `openjdk:29-ea-3-jdk-bookworm` - linux; arm64 variant v8

```console
$ docker pull openjdk@sha256:a298e65d3b8482d46b22769cedf0645209e0c78a230b72b8d289988101c9f249
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **397.0 MB (396988901 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c25f33eea3778b504dca451718b6a57c3e90213aed6e5a1ec8bd050eea0030a2`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 04:43:24 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 05:32:02 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 18 Dec 2026 22:31:41 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		bzip2 		unzip 		xz-utils 				binutils 				fontconfig libfreetype6 				ca-certificates p11-kit 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 18 Dec 2026 22:31:53 GMT
ENV JAVA_HOME=/usr/local/openjdk-29
# Fri, 18 Dec 2026 22:31:53 GMT
ENV PATH=/usr/local/openjdk-29/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 18 Dec 2026 22:31:53 GMT
ENV LANG=C.UTF-8
# Fri, 18 Dec 2026 22:31:53 GMT
ENV JAVA_VERSION=29-ea+3
# Fri, 18 Dec 2026 22:31:53 GMT
RUN set -eux; 		arch="$(dpkg --print-architecture)"; 	case "$arch" in 		'amd64') 			downloadUrl='https://download.java.net/java/early_access/jdk29/3/GPL/openjdk-29-ea+3_linux-x64_bin.tar.gz'; 			downloadSha256='f6fd82cbe1d1a6eed3ffe0ce3db39fea1446e5f1ff74ea74e996b54e8aea7e4a'; 			;; 		'arm64') 			downloadUrl='https://download.java.net/java/early_access/jdk29/3/GPL/openjdk-29-ea+3_linux-aarch64_bin.tar.gz'; 			downloadSha256='dc276d15e278d8fb02193d8430ca823edfcfcde70c33ab98098c382bf4d9bac6'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		wget --progress=dot:giga -O openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		{ 		echo '#!/usr/bin/env bash'; 		echo 'set -Eeuo pipefail'; 		echo 'trust extract --overwrite --format=java-cacerts --filter=ca-anchors --purpose=server-auth "$JAVA_HOME/lib/security/cacerts"'; 	} > /etc/ca-certificates/update.d/docker-openjdk; 	chmod +x /etc/ca-certificates/update.d/docker-openjdk; 	/etc/ca-certificates/update.d/docker-openjdk; 		find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf; 	ldconfig; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Fri, 18 Dec 2026 22:31:53 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:5253071eb43403aa847239c81e354ab7f008a222e5f909eb323f9db555504a95`  
		Last Modified: Tue, 24 Nov 2026 03:39:43 GMT  
		Size: 48.4 MB (48412261 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:41e80db409d5b905f3c0d8228a2f82637b923bf2af30b11e87cb3b42e5e070d7`  
		Last Modified: Tue, 24 Nov 2026 04:43:36 GMT  
		Size: 23.4 MB (23440379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0c4d528de4b5383d96c1d03b858675d089f6dffcb1103cda3766265f17482fda`  
		Last Modified: Tue, 24 Nov 2026 05:32:20 GMT  
		Size: 64.5 MB (64528539 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2b8c017ea034a904df306ba767c738887c2153110d3558b9838096a673a0fc2e`  
		Last Modified: Fri, 18 Dec 2026 22:32:56 GMT  
		Size: 17.7 MB (17734060 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:36caa35472b4284463c552cee8e9cc4959abe6fa5c101b50213ad9dcfc064c69`  
		Last Modified: Fri, 18 Dec 2026 22:33:00 GMT  
		Size: 242.9 MB (242873662 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:29-ea-3-jdk-bookworm` - unknown; unknown

```console
$ docker pull openjdk@sha256:471b1bff670af1a1fd99ac1244246f5682b25c1614bbd155d53499764d9d85aa
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.9 MB (8883090 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fad0c11500f5bf98aec87841495b5654942884177ad508d58bbc4fbe3d6a11ef`

```dockerfile
```

-	Layers:
	-	`sha256:814cbb3d19a0451abbd7b08b0a1140e612472ea915cbf86d753de9df5c2a2882`  
		Last Modified: Fri, 18 Dec 2026 22:32:55 GMT  
		Size: 8.9 MB (8865049 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2e7150d42b0996c77b24588106d8a3205010a6946f0bb64f62de91b1d3965d13`  
		Last Modified: Fri, 18 Dec 2026 22:32:55 GMT  
		Size: 18.0 KB (18041 bytes)  
		MIME: application/vnd.in-toto+json
