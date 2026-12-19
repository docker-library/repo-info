## `openjdk:29-ea-3-jdk-trixie`

```console
$ docker pull openjdk@sha256:47681ccb2c58ee7534cdf8edcacd749cc66739f6dd3ae90249e822cd376162fc
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `openjdk:29-ea-3-jdk-trixie` - linux; amd64

```console
$ docker pull openjdk@sha256:8ad057361d40e1ace6637233f0fec2bb75e556f1880749eb8c732ee025168566
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **404.1 MB (404090283 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ccf452819498f6821079500037e3e2855934fe20c338fedf4658f19d8e931c69`
-	Default Command: `["jshell"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:40:48 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 03:26:20 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 04:18:36 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		bzip2 		unzip 		xz-utils 				binutils 				fontconfig libfreetype6 				ca-certificates p11-kit 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 04:18:46 GMT
ENV JAVA_HOME=/usr/local/openjdk-29
# Sat, 19 Dec 2026 04:18:46 GMT
ENV PATH=/usr/local/openjdk-29/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 04:18:46 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 04:18:46 GMT
ENV JAVA_VERSION=29-ea+3
# Sat, 19 Dec 2026 04:18:46 GMT
RUN set -eux; 		arch="$(dpkg --print-architecture)"; 	case "$arch" in 		'amd64') 			downloadUrl='https://download.java.net/java/early_access/jdk29/3/GPL/openjdk-29-ea+3_linux-x64_bin.tar.gz'; 			downloadSha256='f6fd82cbe1d1a6eed3ffe0ce3db39fea1446e5f1ff74ea74e996b54e8aea7e4a'; 			;; 		'arm64') 			downloadUrl='https://download.java.net/java/early_access/jdk29/3/GPL/openjdk-29-ea+3_linux-aarch64_bin.tar.gz'; 			downloadSha256='dc276d15e278d8fb02193d8430ca823edfcfcde70c33ab98098c382bf4d9bac6'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		wget --progress=dot:giga -O openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		{ 		echo '#!/usr/bin/env bash'; 		echo 'set -Eeuo pipefail'; 		echo 'trust extract --overwrite --format=java-cacerts --filter=ca-anchors --purpose=server-auth "$JAVA_HOME/lib/security/cacerts"'; 	} > /etc/ca-certificates/update.d/docker-openjdk; 	chmod +x /etc/ca-certificates/update.d/docker-openjdk; 	/etc/ca-certificates/update.d/docker-openjdk; 		find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf; 	ldconfig; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Sat, 19 Dec 2026 04:18:46 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:b0a8c25fcc4a1bd6fb20746ceefa341604da76e8a8044eb166aa1ed4933a72c4`  
		Last Modified: Sat, 19 Dec 2026 01:17:06 GMT  
		Size: 49.5 MB (49503992 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:698d49b613c78a19f8c2d838a0048c4fc6942f43eb91b6a85d83ed5b1696a360`  
		Last Modified: Sat, 19 Dec 2026 02:40:57 GMT  
		Size: 25.6 MB (25619242 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dd02494ead16a1ff24a4c73be11e5c9019b55a7e0ebf1eba25a4a363e9e48cc2`  
		Last Modified: Sat, 19 Dec 2026 03:26:42 GMT  
		Size: 68.0 MB (68012946 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:948d811eef43861c43148e786267cd6a765167a14dfb7d9c5c6badc2fa04c3ac`  
		Last Modified: Sat, 19 Dec 2026 04:19:38 GMT  
		Size: 16.1 MB (16074380 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a523f5f05d71d212d64771955dc0ffdac919d8ad9dffb4879c15cf387b41dc7c`  
		Last Modified: Sat, 19 Dec 2026 04:19:43 GMT  
		Size: 244.9 MB (244879723 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:29-ea-3-jdk-trixie` - unknown; unknown

```console
$ docker pull openjdk@sha256:ea5354df8964ecc09d1da71dc14b11ee528da08260ec7e6d2e2735bffa5c2b0b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.6 MB (8617902 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6bd5e694b574c4603d2ea662814eca58905ae4b4cb3a11cbb2cc73c40e832f62`

```dockerfile
```

-	Layers:
	-	`sha256:cde7ccf3c7a4ed3bde6b8e74e206ce1ddb75587ef25b901070ae6eebae0317d1`  
		Last Modified: Sat, 19 Dec 2026 04:19:38 GMT  
		Size: 8.6 MB (8600006 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0270acde41b4ceb7cc2e034a22d73f730231a32ec73a86105f7805f479530e15`  
		Last Modified: Sat, 19 Dec 2026 04:19:37 GMT  
		Size: 17.9 KB (17896 bytes)  
		MIME: application/vnd.in-toto+json

### `openjdk:29-ea-3-jdk-trixie` - linux; arm64 variant v8

```console
$ docker pull openjdk@sha256:4d7207cfaa57e06d7762f7606b8b06c426ba22ef11a022e23f9771bc486b4c95
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **401.7 MB (401673185 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7143e637e5d5aed8774c8d4f6ebdc4011d43be5ff983e336df273fd5e9ad28da`
-	Default Command: `["jshell"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:45:02 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 03:36:11 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 04:20:45 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		bzip2 		unzip 		xz-utils 				binutils 				fontconfig libfreetype6 				ca-certificates p11-kit 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 04:20:56 GMT
ENV JAVA_HOME=/usr/local/openjdk-29
# Sat, 19 Dec 2026 04:20:56 GMT
ENV PATH=/usr/local/openjdk-29/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 04:20:56 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 04:20:56 GMT
ENV JAVA_VERSION=29-ea+3
# Sat, 19 Dec 2026 04:20:56 GMT
RUN set -eux; 		arch="$(dpkg --print-architecture)"; 	case "$arch" in 		'amd64') 			downloadUrl='https://download.java.net/java/early_access/jdk29/3/GPL/openjdk-29-ea+3_linux-x64_bin.tar.gz'; 			downloadSha256='f6fd82cbe1d1a6eed3ffe0ce3db39fea1446e5f1ff74ea74e996b54e8aea7e4a'; 			;; 		'arm64') 			downloadUrl='https://download.java.net/java/early_access/jdk29/3/GPL/openjdk-29-ea+3_linux-aarch64_bin.tar.gz'; 			downloadSha256='dc276d15e278d8fb02193d8430ca823edfcfcde70c33ab98098c382bf4d9bac6'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		wget --progress=dot:giga -O openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		{ 		echo '#!/usr/bin/env bash'; 		echo 'set -Eeuo pipefail'; 		echo 'trust extract --overwrite --format=java-cacerts --filter=ca-anchors --purpose=server-auth "$JAVA_HOME/lib/security/cacerts"'; 	} > /etc/ca-certificates/update.d/docker-openjdk; 	chmod +x /etc/ca-certificates/update.d/docker-openjdk; 	/etc/ca-certificates/update.d/docker-openjdk; 		find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf; 	ldconfig; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Sat, 19 Dec 2026 04:20:56 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:9eeb2fc611872e0b9548f57d45db97ff33c103cc7aa489d2a5e9ff497a7a23c0`  
		Last Modified: Sat, 19 Dec 2026 01:16:25 GMT  
		Size: 49.9 MB (49868065 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6e2c2db761300f1c55dbcdd255d7f1b0675889d3a1f694f96b55ebe85d5c1278`  
		Last Modified: Sat, 19 Dec 2026 02:45:12 GMT  
		Size: 25.0 MB (25008775 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:117cf2d9ddf0a3cf80855f0558d404992ce8466b932f30687c6f1c3c7bb36bad`  
		Last Modified: Sat, 19 Dec 2026 03:36:33 GMT  
		Size: 67.8 MB (67847012 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ff494e41f21aac2e5288ec779015bafaf619e39b1613728a0b1c800efba3e18f`  
		Last Modified: Sat, 19 Dec 2026 04:21:57 GMT  
		Size: 16.1 MB (16075611 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6bd03c1e75e501c76d639fd2a85a0bfdba433399117729201b047e2189e9d15c`  
		Last Modified: Sat, 19 Dec 2026 04:22:01 GMT  
		Size: 242.9 MB (242873722 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:29-ea-3-jdk-trixie` - unknown; unknown

```console
$ docker pull openjdk@sha256:a9c18245b3b70e2177802f17a2cbcf1fa8ab12bd9c41b66642600e2e84bbc106
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.8 MB (8812203 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b80a2664d57b1b6700061b03db8d3fd6f7c971892b45a4d0229e8cf2306f58bb`

```dockerfile
```

-	Layers:
	-	`sha256:16a412a49c813afa521e7f4388ffd5030a25300afa566e8d9c70f48867e7ed88`  
		Last Modified: Sat, 19 Dec 2026 04:21:56 GMT  
		Size: 8.8 MB (8794189 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a7b1832c1f1fd1bbf4569ef8f0990f39cf3ec852ecfaa56cad3f23fe3e5b97ed`  
		Last Modified: Sat, 19 Dec 2026 04:21:56 GMT  
		Size: 18.0 KB (18014 bytes)  
		MIME: application/vnd.in-toto+json
