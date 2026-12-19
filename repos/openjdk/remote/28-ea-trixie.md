## `openjdk:28-ea-trixie`

```console
$ docker pull openjdk@sha256:42ac32299ee2b85a4b67faf366ca35e0539195a83985117abfc9d63529f2c8bc
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `openjdk:28-ea-trixie` - linux; amd64

```console
$ docker pull openjdk@sha256:de47d9285550e1414d8d107d39fec2c91158f6fd3ca138646794d560ccfbca78
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **404.0 MB (404019973 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:290130ca107ebb235ac078744c694552fc106ece6e2a3236cf5375f44b096b4a`
-	Default Command: `["jshell"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:40:48 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 03:26:20 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Sat, 19 Dec 2026 04:18:25 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		bzip2 		unzip 		xz-utils 				binutils 				fontconfig libfreetype6 				ca-certificates p11-kit 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 04:18:35 GMT
ENV JAVA_HOME=/usr/local/openjdk-28
# Sat, 19 Dec 2026 04:18:35 GMT
ENV PATH=/usr/local/openjdk-28/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 04:18:35 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 04:18:35 GMT
ENV JAVA_VERSION=28-ea+29
# Sat, 19 Dec 2026 04:18:35 GMT
RUN set -eux; 		arch="$(dpkg --print-architecture)"; 	case "$arch" in 		'amd64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/29/GPL/openjdk-28-ea+29_linux-x64_bin.tar.gz'; 			downloadSha256='d7ae4b5a940e6b4f9c52ce67dad2c41041c205e22e722353c4b9b6c5873a1dd1'; 			;; 		'arm64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/29/GPL/openjdk-28-ea+29_linux-aarch64_bin.tar.gz'; 			downloadSha256='197e4b403dcd22b27d3fd020db8e7495063793898da92f49bfaeafba1286c546'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		wget --progress=dot:giga -O openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		{ 		echo '#!/usr/bin/env bash'; 		echo 'set -Eeuo pipefail'; 		echo 'trust extract --overwrite --format=java-cacerts --filter=ca-anchors --purpose=server-auth "$JAVA_HOME/lib/security/cacerts"'; 	} > /etc/ca-certificates/update.d/docker-openjdk; 	chmod +x /etc/ca-certificates/update.d/docker-openjdk; 	/etc/ca-certificates/update.d/docker-openjdk; 		find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf; 	ldconfig; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Sat, 19 Dec 2026 04:18:35 GMT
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
	-	`sha256:0fae26a8bda4e855491ef782a4f8397293e6121104db8defc1df7639a721f4d6`  
		Last Modified: Sat, 19 Dec 2026 04:19:31 GMT  
		Size: 16.1 MB (16074756 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4849bcfb5647e9ac1e7e82b4faed9d37f2ad920d1b2c8414c30f10522a94e5e8`  
		Last Modified: Sat, 19 Dec 2026 04:19:35 GMT  
		Size: 244.8 MB (244809037 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:28-ea-trixie` - unknown; unknown

```console
$ docker pull openjdk@sha256:95b62a5d25a4871c980a8bd6b0f869c50315b23aea0535c24d97fdf66d03a186
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.6 MB (8617927 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ec0116004b1d25a1c1ea2a392738399cc31e4d8eabf1cbf75dac74c89b9e458b`

```dockerfile
```

-	Layers:
	-	`sha256:9dff7020f4e287c2caf7dbafb5374af0fa8f3d7c61133ea1861b75b42d3a3296`  
		Last Modified: Sat, 19 Dec 2026 04:19:31 GMT  
		Size: 8.6 MB (8600014 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:20bbd4140c350c47296d7a5cf437afb87dc29076834e31de43ffba70f3005117`  
		Last Modified: Sat, 19 Dec 2026 04:19:30 GMT  
		Size: 17.9 KB (17913 bytes)  
		MIME: application/vnd.in-toto+json

### `openjdk:28-ea-trixie` - linux; arm64 variant v8

```console
$ docker pull openjdk@sha256:c4b3167fe0949c69bcc8bbc0f13fe7e3a1fb828c94a4552dd9684885ed145339
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **401.3 MB (401345336 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1a49f27373c145bbb608f1adb3802287c12aed3132659c2d49ad6dcc68953291`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 04:43:37 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Tue, 24 Nov 2026 05:33:12 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Fri, 18 Dec 2026 22:30:36 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		bzip2 		unzip 		xz-utils 				binutils 				fontconfig libfreetype6 				ca-certificates p11-kit 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 18 Dec 2026 22:30:47 GMT
ENV JAVA_HOME=/usr/local/openjdk-28
# Fri, 18 Dec 2026 22:30:47 GMT
ENV PATH=/usr/local/openjdk-28/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 18 Dec 2026 22:30:47 GMT
ENV LANG=C.UTF-8
# Fri, 18 Dec 2026 22:30:47 GMT
ENV JAVA_VERSION=28-ea+29
# Fri, 18 Dec 2026 22:30:47 GMT
RUN set -eux; 		arch="$(dpkg --print-architecture)"; 	case "$arch" in 		'amd64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/29/GPL/openjdk-28-ea+29_linux-x64_bin.tar.gz'; 			downloadSha256='d7ae4b5a940e6b4f9c52ce67dad2c41041c205e22e722353c4b9b6c5873a1dd1'; 			;; 		'arm64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/29/GPL/openjdk-28-ea+29_linux-aarch64_bin.tar.gz'; 			downloadSha256='197e4b403dcd22b27d3fd020db8e7495063793898da92f49bfaeafba1286c546'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		wget --progress=dot:giga -O openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		{ 		echo '#!/usr/bin/env bash'; 		echo 'set -Eeuo pipefail'; 		echo 'trust extract --overwrite --format=java-cacerts --filter=ca-anchors --purpose=server-auth "$JAVA_HOME/lib/security/cacerts"'; 	} > /etc/ca-certificates/update.d/docker-openjdk; 	chmod +x /etc/ca-certificates/update.d/docker-openjdk; 	/etc/ca-certificates/update.d/docker-openjdk; 		find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf; 	ldconfig; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Fri, 18 Dec 2026 22:30:47 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:6bf9dd8e528e8b59aba65241842ec43567ab9ff163d6d444bb4701ece0f11093`  
		Last Modified: Tue, 24 Nov 2026 03:40:31 GMT  
		Size: 49.8 MB (49770086 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2dacf7f1531c38a9330958dd49f965097481ac7feb033dbc834cab26a8120fa0`  
		Last Modified: Tue, 24 Nov 2026 04:43:47 GMT  
		Size: 25.0 MB (25045881 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:873295aab70feef1201ca10ab9b403b459ce2e560c88640595466a3bb0b2c5ed`  
		Last Modified: Tue, 24 Nov 2026 05:33:30 GMT  
		Size: 67.6 MB (67633993 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5426dca03777d158c48bba741304a5de46e8bbba9b8fe48de81254688e1a2308`  
		Last Modified: Fri, 18 Dec 2026 22:31:46 GMT  
		Size: 16.1 MB (16071292 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b7f1869416bec3058f34de75e29f95d73efe2a8b434cae462783f3a64d738fbb`  
		Last Modified: Fri, 18 Dec 2026 22:31:51 GMT  
		Size: 242.8 MB (242824084 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:28-ea-trixie` - unknown; unknown

```console
$ docker pull openjdk@sha256:0cf7e575dabbae0a8e56c5a008d385010ece9f3f847659f9a4fd00c943fadb09
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.8 MB (8785217 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2bf8dcef3fd8eb82241e360136615b046aa9b342a0e6005c3c96ac13368bcc26`

```dockerfile
```

-	Layers:
	-	`sha256:3cbabf62ef8e7d18f5645744691f059c1e2bf026daec79d754293fcf8c896aa5`  
		Last Modified: Fri, 18 Dec 2026 22:31:46 GMT  
		Size: 8.8 MB (8767185 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ce40f7c36aa2b55b8ea254f0a3eae538282f87f779542021ec609623f4997093`  
		Last Modified: Fri, 18 Dec 2026 22:31:46 GMT  
		Size: 18.0 KB (18032 bytes)  
		MIME: application/vnd.in-toto+json
