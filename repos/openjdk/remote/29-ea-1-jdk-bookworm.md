## `openjdk:29-ea-1-jdk-bookworm`

```console
$ docker pull openjdk@sha256:d78b283034156bd945456ea3e0b590604d2970b8fc128e1c1b82216bf42abfaf
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `openjdk:29-ea-1-jdk-bookworm` - linux; amd64

```console
$ docker pull openjdk@sha256:c289843e330d0937239c64d3fb7118232d6cd7b0fc4fd915254ff11fecf7c078
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **398.7 MB (398658667 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a5049387ed21574e91dc1a11a2a946c5fa1f08cb33f15d7c39180ef91f114fb3`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 04:39:14 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 05:20:44 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 08 Dec 2026 21:43:46 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		bzip2 		unzip 		xz-utils 				binutils 				fontconfig libfreetype6 				ca-certificates p11-kit 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 08 Dec 2026 21:44:33 GMT
ENV JAVA_HOME=/usr/local/openjdk-29
# Tue, 08 Dec 2026 21:44:33 GMT
ENV PATH=/usr/local/openjdk-29/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 21:44:33 GMT
ENV LANG=C.UTF-8
# Tue, 08 Dec 2026 21:44:33 GMT
ENV JAVA_VERSION=29-ea+1
# Tue, 08 Dec 2026 21:44:33 GMT
RUN set -eux; 		arch="$(dpkg --print-architecture)"; 	case "$arch" in 		'amd64') 			downloadUrl='https://download.java.net/java/early_access/jdk29/1/GPL/openjdk-29-ea+1_linux-x64_bin.tar.gz'; 			downloadSha256='bc1c50e428f42f0547b8d5f9d7622d6ec9090a36f46af3bebf9d60dde4e0f193'; 			;; 		'arm64') 			downloadUrl='https://download.java.net/java/early_access/jdk29/1/GPL/openjdk-29-ea+1_linux-aarch64_bin.tar.gz'; 			downloadSha256='83adba45eda7ed133ef1214d9651ab4b01ff82cc3b87f7d7d892358945baefab'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		wget --progress=dot:giga -O openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		{ 		echo '#!/usr/bin/env bash'; 		echo 'set -Eeuo pipefail'; 		echo 'trust extract --overwrite --format=java-cacerts --filter=ca-anchors --purpose=server-auth "$JAVA_HOME/lib/security/cacerts"'; 	} > /etc/ca-certificates/update.d/docker-openjdk; 	chmod +x /etc/ca-certificates/update.d/docker-openjdk; 	/etc/ca-certificates/update.d/docker-openjdk; 		find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf; 	ldconfig; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Tue, 08 Dec 2026 21:44:33 GMT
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
	-	`sha256:c85968060475ec23371394616dd349b38ceddcf1d47cb03c1647efdd3ecea8f0`  
		Last Modified: Tue, 08 Dec 2026 21:44:59 GMT  
		Size: 16.9 MB (16949821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d455f5ccdfef5b706f23a33f34e9a505a6baef8bb4035ee456fb51f067e8a97d`  
		Last Modified: Tue, 08 Dec 2026 21:45:04 GMT  
		Size: 244.9 MB (244876707 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:29-ea-1-jdk-bookworm` - unknown; unknown

```console
$ docker pull openjdk@sha256:98a274a2220f37066c67dcae5555ac35e7ab40f9af960c8be8897307321a08a6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.7 MB (8690033 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a6ec2f2a3a2b5676a27d57d89ed48b0ac118247a80f592700a672fa80b990b86`

```dockerfile
```

-	Layers:
	-	`sha256:82836a8483cbaf4e63c00e9a1a2482054c54f3ebc866e164990919c8c7d9402d`  
		Last Modified: Tue, 08 Dec 2026 21:44:59 GMT  
		Size: 8.7 MB (8672111 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2b926fc3af91abfcbf9267d0a629449ed6b8446b393ddd2b94c755d31701bbed`  
		Last Modified: Tue, 08 Dec 2026 21:44:59 GMT  
		Size: 17.9 KB (17922 bytes)  
		MIME: application/vnd.in-toto+json

### `openjdk:29-ea-1-jdk-bookworm` - linux; arm64 variant v8

```console
$ docker pull openjdk@sha256:0f556c6fc2bf2ae69694f444b2db51cfe634430d2012281f6901f391db756e3a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **397.0 MB (396992802 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:357e5685cc4033d9a74340127b42b0fb0a09fbde8f47023a9ae93f789467a820`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 04:43:24 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 05:32:02 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 08 Dec 2026 21:44:52 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		bzip2 		unzip 		xz-utils 				binutils 				fontconfig libfreetype6 				ca-certificates p11-kit 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 08 Dec 2026 21:45:07 GMT
ENV JAVA_HOME=/usr/local/openjdk-29
# Tue, 08 Dec 2026 21:45:07 GMT
ENV PATH=/usr/local/openjdk-29/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 21:45:07 GMT
ENV LANG=C.UTF-8
# Tue, 08 Dec 2026 21:45:07 GMT
ENV JAVA_VERSION=29-ea+1
# Tue, 08 Dec 2026 21:45:07 GMT
RUN set -eux; 		arch="$(dpkg --print-architecture)"; 	case "$arch" in 		'amd64') 			downloadUrl='https://download.java.net/java/early_access/jdk29/1/GPL/openjdk-29-ea+1_linux-x64_bin.tar.gz'; 			downloadSha256='bc1c50e428f42f0547b8d5f9d7622d6ec9090a36f46af3bebf9d60dde4e0f193'; 			;; 		'arm64') 			downloadUrl='https://download.java.net/java/early_access/jdk29/1/GPL/openjdk-29-ea+1_linux-aarch64_bin.tar.gz'; 			downloadSha256='83adba45eda7ed133ef1214d9651ab4b01ff82cc3b87f7d7d892358945baefab'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		wget --progress=dot:giga -O openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		{ 		echo '#!/usr/bin/env bash'; 		echo 'set -Eeuo pipefail'; 		echo 'trust extract --overwrite --format=java-cacerts --filter=ca-anchors --purpose=server-auth "$JAVA_HOME/lib/security/cacerts"'; 	} > /etc/ca-certificates/update.d/docker-openjdk; 	chmod +x /etc/ca-certificates/update.d/docker-openjdk; 	/etc/ca-certificates/update.d/docker-openjdk; 		find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf; 	ldconfig; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Tue, 08 Dec 2026 21:45:07 GMT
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
	-	`sha256:0ab7ee5278b72c06167c3de04e3a426a95dd19747f50eaf85408d08524018e3b`  
		Last Modified: Tue, 08 Dec 2026 21:45:36 GMT  
		Size: 17.7 MB (17734039 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4ca5eedcbf9865ada1c0c635306872caf70da8bf10dc8c99132ea6271d65b6c0`  
		Last Modified: Tue, 08 Dec 2026 21:45:40 GMT  
		Size: 242.9 MB (242877584 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:29-ea-1-jdk-bookworm` - unknown; unknown

```console
$ docker pull openjdk@sha256:f55d0011a6cc43a02e4b6cb6671c60b3cb71e005a491dd7d26a6311e953c6445
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.8 MB (8826997 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:64deac465f48396f47e6783f169da69dc587def07285e62c2b7039f38ba2744f`

```dockerfile
```

-	Layers:
	-	`sha256:50a85fcda37d8a936371e2afae6005705c94f23bfe7a293ca1edee291636ddee`  
		Last Modified: Tue, 08 Dec 2026 21:45:35 GMT  
		Size: 8.8 MB (8808956 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:19f4a27f51fea8cc0f3ab94545e44d2989cc4f90136134b46f03322bd24d9bb4`  
		Last Modified: Tue, 08 Dec 2026 21:45:35 GMT  
		Size: 18.0 KB (18041 bytes)  
		MIME: application/vnd.in-toto+json
