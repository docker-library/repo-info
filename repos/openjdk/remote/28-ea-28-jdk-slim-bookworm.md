## `openjdk:28-ea-28-jdk-slim-bookworm`

```console
$ docker pull openjdk@sha256:b1e626ecb63b13f940e3773da38333ba82b871dc3114e0a53b44398bd2b30e32
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `openjdk:28-ea-28-jdk-slim-bookworm` - linux; amd64

```console
$ docker pull openjdk@sha256:6a0088526afc06345281478a828a46121427298df9588b7dfe17ff1c354da774
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **276.9 MB (276937419 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:527272ebecfc139d9c4b1d8217200da85290b8853493a0c4a704aba940d4a8a0`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Sat, 12 Dec 2026 00:02:55 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates p11-kit 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 12 Dec 2026 00:03:11 GMT
ENV JAVA_HOME=/usr/local/openjdk-28
# Sat, 12 Dec 2026 00:03:11 GMT
ENV PATH=/usr/local/openjdk-28/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 12 Dec 2026 00:03:11 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:03:11 GMT
ENV JAVA_VERSION=28-ea+28
# Sat, 12 Dec 2026 00:03:11 GMT
RUN set -eux; 		arch="$(dpkg --print-architecture)"; 	case "$arch" in 		'amd64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/28/GPL/openjdk-28-ea+28_linux-x64_bin.tar.gz'; 			downloadSha256='f5a9ad11616217b0a5da48437b330a613c7cae7b263365fc48ae068feedd7133'; 			;; 		'arm64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/28/GPL/openjdk-28-ea+28_linux-aarch64_bin.tar.gz'; 			downloadSha256='ac20666c381e279e96f533339329624d7b342dd8ff78c3c8222a3572bb6982bc'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget --progress=dot:giga -O openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		{ 		echo '#!/usr/bin/env bash'; 		echo 'set -Eeuo pipefail'; 		echo 'trust extract --overwrite --format=java-cacerts --filter=ca-anchors --purpose=server-auth "$JAVA_HOME/lib/security/cacerts"'; 	} > /etc/ca-certificates/update.d/docker-openjdk; 	chmod +x /etc/ca-certificates/update.d/docker-openjdk; 	/etc/ca-certificates/update.d/docker-openjdk; 		find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf; 	ldconfig; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Sat, 12 Dec 2026 00:03:11 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:b1dd3d113aab1041fd80cc61d9db7ffbc058f756bf46fc149a0d9aa8b85935f4`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 28.2 MB (28247960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9fa111b9c179a4183027bec6d2315576eca90952babcfa0f60ec8d4c4d8b9809`  
		Last Modified: Sat, 12 Dec 2026 00:03:35 GMT  
		Size: 3.9 MB (3852385 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d71712a097970e14a817c21449e3dd2d77a723f4bd8cfbee3d597e8b81ac9f6b`  
		Last Modified: Sat, 12 Dec 2026 00:03:40 GMT  
		Size: 244.8 MB (244837074 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:28-ea-28-jdk-slim-bookworm` - unknown; unknown

```console
$ docker pull openjdk@sha256:76ed5e44a1addd8f8e8dbbe1237f94f4fbd018965c7ef12bf12393e29c6cfc0f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.7 MB (2671353 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0a356b062fce1f8968b684369cb7a9690a11ef4f110410e3bcf26fb3c81029b5`

```dockerfile
```

-	Layers:
	-	`sha256:02387798eb4eea128f25d8d7299f73cbb79ca58dac66f7028aa63c8f7c67a52c`  
		Last Modified: Sat, 12 Dec 2026 00:03:35 GMT  
		Size: 2.7 MB (2654482 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:de744d9ba95bc8792529822e2cf7286df7664adefe6ff9bc4c3718dc0e5172eb`  
		Last Modified: Sat, 12 Dec 2026 00:03:34 GMT  
		Size: 16.9 KB (16871 bytes)  
		MIME: application/vnd.in-toto+json

### `openjdk:28-ea-28-jdk-slim-bookworm` - linux; arm64 variant v8

```console
$ docker pull openjdk@sha256:7d2a2d7de62ab1bde27558c33efa6f508f9cd5dc0ba1b2e38109127ea390c8bc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **274.7 MB (274665421 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ddfb9fd0e78083736d7ef6424309b20e439f8399955a9f4ba97df68d6a2b53cb`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Sat, 12 Dec 2026 00:03:26 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates p11-kit 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 12 Dec 2026 00:03:41 GMT
ENV JAVA_HOME=/usr/local/openjdk-28
# Sat, 12 Dec 2026 00:03:41 GMT
ENV PATH=/usr/local/openjdk-28/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 12 Dec 2026 00:03:41 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:03:41 GMT
ENV JAVA_VERSION=28-ea+28
# Sat, 12 Dec 2026 00:03:41 GMT
RUN set -eux; 		arch="$(dpkg --print-architecture)"; 	case "$arch" in 		'amd64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/28/GPL/openjdk-28-ea+28_linux-x64_bin.tar.gz'; 			downloadSha256='f5a9ad11616217b0a5da48437b330a613c7cae7b263365fc48ae068feedd7133'; 			;; 		'arm64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/28/GPL/openjdk-28-ea+28_linux-aarch64_bin.tar.gz'; 			downloadSha256='ac20666c381e279e96f533339329624d7b342dd8ff78c3c8222a3572bb6982bc'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget --progress=dot:giga -O openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		{ 		echo '#!/usr/bin/env bash'; 		echo 'set -Eeuo pipefail'; 		echo 'trust extract --overwrite --format=java-cacerts --filter=ca-anchors --purpose=server-auth "$JAVA_HOME/lib/security/cacerts"'; 	} > /etc/ca-certificates/update.d/docker-openjdk; 	chmod +x /etc/ca-certificates/update.d/docker-openjdk; 	/etc/ca-certificates/update.d/docker-openjdk; 		find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf; 	ldconfig; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Sat, 12 Dec 2026 00:03:41 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:7f1aa0b5c351d0542b2066749ed47608e5873bcdd1fd14f4df6f0a05cac02f8e`  
		Last Modified: Tue, 24 Nov 2026 03:40:09 GMT  
		Size: 28.1 MB (28144305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:327705674dbaa2ef72455b06a19a98896613649a6682e7ebffe596daf2bbe8ce`  
		Last Modified: Sat, 12 Dec 2026 00:04:06 GMT  
		Size: 3.7 MB (3666922 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9c2febe9c0b95d232e9bb7842652a433b2e4c8dd492b96e2fb29b574d14d360`  
		Last Modified: Sat, 12 Dec 2026 00:04:10 GMT  
		Size: 242.9 MB (242854194 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:28-ea-28-jdk-slim-bookworm` - unknown; unknown

```console
$ docker pull openjdk@sha256:7d2f11a0adf9c465e973ed1b5a2e7bdb87d8028fdb008f383396ea5042a5b503
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.7 MB (2671106 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bbd8bf6ed782245b479ee095d6205065eee1298b673233d5e393a56379bd5f10`

```dockerfile
```

-	Layers:
	-	`sha256:f75fc569637502f65edf40fba755ec63a4cd6fe8a93be471fd3137c920b8ea06`  
		Last Modified: Sat, 12 Dec 2026 00:04:05 GMT  
		Size: 2.7 MB (2654116 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c5d7ee60eaceea56e8019c62071c3e23de39e66b0bf8c2a1d4cf59ba0709e56d`  
		Last Modified: Sat, 12 Dec 2026 00:04:05 GMT  
		Size: 17.0 KB (16990 bytes)  
		MIME: application/vnd.in-toto+json
