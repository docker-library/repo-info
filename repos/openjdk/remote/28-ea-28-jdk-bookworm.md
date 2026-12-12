## `openjdk:28-ea-28-jdk-bookworm`

```console
$ docker pull openjdk@sha256:ee86caf97befecbefeee26ae0a64c0c6e4782059c1cfa40c254e503fe50cab01
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `openjdk:28-ea-28-jdk-bookworm` - linux; amd64

```console
$ docker pull openjdk@sha256:7f630b79663dba82cc805f2dd44187b21436605f88a041a72a2b025fedb8d397
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **398.6 MB (398562875 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e383b076951710f3180d6503a44b83831f258a8b8f9a6f9240fd847b73cf0ec6`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 04:39:14 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 05:20:44 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 12 Dec 2026 00:02:41 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		bzip2 		unzip 		xz-utils 				binutils 				fontconfig libfreetype6 				ca-certificates p11-kit 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 12 Dec 2026 00:02:58 GMT
ENV JAVA_HOME=/usr/local/openjdk-28
# Sat, 12 Dec 2026 00:02:58 GMT
ENV PATH=/usr/local/openjdk-28/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 12 Dec 2026 00:02:58 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:02:58 GMT
ENV JAVA_VERSION=28-ea+28
# Sat, 12 Dec 2026 00:02:58 GMT
RUN set -eux; 		arch="$(dpkg --print-architecture)"; 	case "$arch" in 		'amd64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/28/GPL/openjdk-28-ea+28_linux-x64_bin.tar.gz'; 			downloadSha256='f5a9ad11616217b0a5da48437b330a613c7cae7b263365fc48ae068feedd7133'; 			;; 		'arm64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/28/GPL/openjdk-28-ea+28_linux-aarch64_bin.tar.gz'; 			downloadSha256='ac20666c381e279e96f533339329624d7b342dd8ff78c3c8222a3572bb6982bc'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		wget --progress=dot:giga -O openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		{ 		echo '#!/usr/bin/env bash'; 		echo 'set -Eeuo pipefail'; 		echo 'trust extract --overwrite --format=java-cacerts --filter=ca-anchors --purpose=server-auth "$JAVA_HOME/lib/security/cacerts"'; 	} > /etc/ca-certificates/update.d/docker-openjdk; 	chmod +x /etc/ca-certificates/update.d/docker-openjdk; 	/etc/ca-certificates/update.d/docker-openjdk; 		find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf; 	ldconfig; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Sat, 12 Dec 2026 00:02:58 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:1e6e7ca511b93bafc42241ad75a24d3a61d0ff7191dfcd2337b8c61b142d978b`  
		Last Modified: Tue, 24 Nov 2026 03:39:45 GMT  
		Size: 48.5 MB (48526379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bdae095a5e1967682906bd4de72089b39695c9f840e0639c2cae2c959288ec67`  
		Last Modified: Tue, 24 Nov 2026 04:39:23 GMT  
		Size: 23.9 MB (23873253 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:db1d5603818e4025d8c8e4b5578914535e7e3466d860768e69f957f49fc5fac8`  
		Last Modified: Tue, 24 Nov 2026 05:21:02 GMT  
		Size: 64.4 MB (64432507 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a169c17ab177f91a71f8acb2c806f13feb6ee86ddb7fc14c5bb521a35c161f53`  
		Last Modified: Sat, 12 Dec 2026 00:03:26 GMT  
		Size: 17.0 MB (16950057 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:577a02431836e3b5ff62685f96052741fb1280ffc2470895426d773543a0ea56`  
		Last Modified: Sat, 12 Dec 2026 00:03:30 GMT  
		Size: 244.8 MB (244780679 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:28-ea-28-jdk-bookworm` - unknown; unknown

```console
$ docker pull openjdk@sha256:43b501b3a1d2a4a9c3c3b97998372eefae5e7578a47a725c2d260ce96a0bfdb5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.7 MB (8690061 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:24606b96e1b584633dcf6fc986e7bb130792ea4789be6be5255e485c3126d549`

```dockerfile
```

-	Layers:
	-	`sha256:df94395286a1478e7a617df7f9dd3e8293f8a6b84ce0b56a7999a2adee1b3d92`  
		Last Modified: Sat, 12 Dec 2026 00:03:25 GMT  
		Size: 8.7 MB (8672123 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:90ab1685b7160e7a9ac9035e95b788e5277d87a629721b0b6d6350980739182b`  
		Last Modified: Sat, 12 Dec 2026 00:03:25 GMT  
		Size: 17.9 KB (17938 bytes)  
		MIME: application/vnd.in-toto+json

### `openjdk:28-ea-28-jdk-bookworm` - linux; arm64 variant v8

```console
$ docker pull openjdk@sha256:4dadfa2f8df89112b56e10ace2dea9e6869144eccf9ee1fa0de2ee7c1213cd7e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **396.9 MB (396916961 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a4eb5f2a4319c134a972f2e8f38a7b7db7e56939c0cd3304734ffc07dce51038`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 04:43:24 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 05:32:02 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 12 Dec 2026 00:03:15 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		bzip2 		unzip 		xz-utils 				binutils 				fontconfig libfreetype6 				ca-certificates p11-kit 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 12 Dec 2026 00:03:27 GMT
ENV JAVA_HOME=/usr/local/openjdk-28
# Sat, 12 Dec 2026 00:03:27 GMT
ENV PATH=/usr/local/openjdk-28/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 12 Dec 2026 00:03:27 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:03:27 GMT
ENV JAVA_VERSION=28-ea+28
# Sat, 12 Dec 2026 00:03:27 GMT
RUN set -eux; 		arch="$(dpkg --print-architecture)"; 	case "$arch" in 		'amd64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/28/GPL/openjdk-28-ea+28_linux-x64_bin.tar.gz'; 			downloadSha256='f5a9ad11616217b0a5da48437b330a613c7cae7b263365fc48ae068feedd7133'; 			;; 		'arm64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/28/GPL/openjdk-28-ea+28_linux-aarch64_bin.tar.gz'; 			downloadSha256='ac20666c381e279e96f533339329624d7b342dd8ff78c3c8222a3572bb6982bc'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		wget --progress=dot:giga -O openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		{ 		echo '#!/usr/bin/env bash'; 		echo 'set -Eeuo pipefail'; 		echo 'trust extract --overwrite --format=java-cacerts --filter=ca-anchors --purpose=server-auth "$JAVA_HOME/lib/security/cacerts"'; 	} > /etc/ca-certificates/update.d/docker-openjdk; 	chmod +x /etc/ca-certificates/update.d/docker-openjdk; 	/etc/ca-certificates/update.d/docker-openjdk; 		find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf; 	ldconfig; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Sat, 12 Dec 2026 00:03:27 GMT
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
	-	`sha256:049a1096108c5e642a5dc38ff27e6f1d64a33cfac031138dd99d5eb36dc6969d`  
		Last Modified: Sat, 12 Dec 2026 00:03:56 GMT  
		Size: 17.7 MB (17734008 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:75c01405dfe0b8e904c42a517dde7f12e5c041c088839c09c11d1cc37a1dc13b`  
		Last Modified: Sat, 12 Dec 2026 00:04:00 GMT  
		Size: 242.8 MB (242801774 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:28-ea-28-jdk-bookworm` - unknown; unknown

```console
$ docker pull openjdk@sha256:ff8d1b4f69b41291ae2b70780a22774a1247a31530d21484a343241f5b589fc1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.8 MB (8827026 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:aa5d5ec4453f3fa91abbb394e845f8dd55c0387131920931dcefd866f75b2e2f`

```dockerfile
```

-	Layers:
	-	`sha256:e9439b65841f0f6b20290dba86a4e77958274ddbfbdb94e9d06c55d771de8fcc`  
		Last Modified: Sat, 12 Dec 2026 00:03:55 GMT  
		Size: 8.8 MB (8808968 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f476e1e9d4d5cdd0f847c58305b07431bdf436304678599302a45e479dfefca8`  
		Last Modified: Sat, 12 Dec 2026 00:03:55 GMT  
		Size: 18.1 KB (18058 bytes)  
		MIME: application/vnd.in-toto+json
