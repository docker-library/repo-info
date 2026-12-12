## `openjdk:29-ea-2-jdk-bookworm`

```console
$ docker pull openjdk@sha256:b157c1a57f4f1b98d21decd0e2e9caf4c36739c19ba0a31605b092d133b18887
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `openjdk:29-ea-2-jdk-bookworm` - linux; amd64

```console
$ docker pull openjdk@sha256:1d20b1059ca2b6d7f068e1e1d4a99f04b2832436b33892bfca36863338e7209e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **398.6 MB (398591435 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5173a628413422cfc694ca7f5a5578cb5dee0ec5bae83ca28d8ed80eb920b946`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 04:39:14 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 05:20:44 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 12 Dec 2026 00:04:08 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		bzip2 		unzip 		xz-utils 				binutils 				fontconfig libfreetype6 				ca-certificates p11-kit 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 12 Dec 2026 00:04:20 GMT
ENV JAVA_HOME=/usr/local/openjdk-29
# Sat, 12 Dec 2026 00:04:20 GMT
ENV PATH=/usr/local/openjdk-29/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 12 Dec 2026 00:04:20 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:04:20 GMT
ENV JAVA_VERSION=29-ea+2
# Sat, 12 Dec 2026 00:04:20 GMT
RUN set -eux; 		arch="$(dpkg --print-architecture)"; 	case "$arch" in 		'amd64') 			downloadUrl='https://download.java.net/java/early_access/jdk29/2/GPL/openjdk-29-ea+2_linux-x64_bin.tar.gz'; 			downloadSha256='deda6d29f123756691f9a0a11d358eb8dc1be37c53f76431c2ea2df32a58d542'; 			;; 		'arm64') 			downloadUrl='https://download.java.net/java/early_access/jdk29/2/GPL/openjdk-29-ea+2_linux-aarch64_bin.tar.gz'; 			downloadSha256='0cbd960777f7d44b87a9313df07985953989d92d90babbeae48579109771e8bd'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		wget --progress=dot:giga -O openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		{ 		echo '#!/usr/bin/env bash'; 		echo 'set -Eeuo pipefail'; 		echo 'trust extract --overwrite --format=java-cacerts --filter=ca-anchors --purpose=server-auth "$JAVA_HOME/lib/security/cacerts"'; 	} > /etc/ca-certificates/update.d/docker-openjdk; 	chmod +x /etc/ca-certificates/update.d/docker-openjdk; 	/etc/ca-certificates/update.d/docker-openjdk; 		find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf; 	ldconfig; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Sat, 12 Dec 2026 00:04:20 GMT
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
	-	`sha256:c068fee23d2a6cb9090bdd11c38d46bfd9a335874b9c0e429e451f02a2968f93`  
		Last Modified: Sat, 12 Dec 2026 00:04:49 GMT  
		Size: 16.9 MB (16949967 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ce040e25ef048e18309d92e8322cc536930ef49a45ade178322e0fd1f37ac0b0`  
		Last Modified: Sat, 12 Dec 2026 00:04:53 GMT  
		Size: 244.8 MB (244809329 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:29-ea-2-jdk-bookworm` - unknown; unknown

```console
$ docker pull openjdk@sha256:fb0a240fd50285d17ad7157205817aa2ec4707c0c9be10c4b56e4f6abea4cf22
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.7 MB (8690035 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3c321777faebeebc60a529d8c74ee4edffe815ec99d2b9a4567bfd50dfb03bf7`

```dockerfile
```

-	Layers:
	-	`sha256:f394d7953f546b88d8babcec6c41561f0e11f497cbde75b4eef64319fac95fb3`  
		Last Modified: Sat, 12 Dec 2026 00:04:49 GMT  
		Size: 8.7 MB (8672113 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:dd6d6996cbf8cce24446a86eca22a268601b5d806dfa32701ab230fdfb2384bf`  
		Last Modified: Sat, 12 Dec 2026 00:04:48 GMT  
		Size: 17.9 KB (17922 bytes)  
		MIME: application/vnd.in-toto+json

### `openjdk:29-ea-2-jdk-bookworm` - linux; arm64 variant v8

```console
$ docker pull openjdk@sha256:38673464ee225471751ef2ce3255b75f1c3790bd9063a95553fe770fe7d4ba97
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **397.0 MB (396957551 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:812ef67d127c12618ab5fac9a7bc87775f6d52f5683cf538cca730ac88d7692c`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Tue, 24 Nov 2026 04:43:24 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 24 Nov 2026 05:32:02 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 12 Dec 2026 00:04:28 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		bzip2 		unzip 		xz-utils 				binutils 				fontconfig libfreetype6 				ca-certificates p11-kit 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 12 Dec 2026 00:04:39 GMT
ENV JAVA_HOME=/usr/local/openjdk-29
# Sat, 12 Dec 2026 00:04:39 GMT
ENV PATH=/usr/local/openjdk-29/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 12 Dec 2026 00:04:39 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:04:39 GMT
ENV JAVA_VERSION=29-ea+2
# Sat, 12 Dec 2026 00:04:39 GMT
RUN set -eux; 		arch="$(dpkg --print-architecture)"; 	case "$arch" in 		'amd64') 			downloadUrl='https://download.java.net/java/early_access/jdk29/2/GPL/openjdk-29-ea+2_linux-x64_bin.tar.gz'; 			downloadSha256='deda6d29f123756691f9a0a11d358eb8dc1be37c53f76431c2ea2df32a58d542'; 			;; 		'arm64') 			downloadUrl='https://download.java.net/java/early_access/jdk29/2/GPL/openjdk-29-ea+2_linux-aarch64_bin.tar.gz'; 			downloadSha256='0cbd960777f7d44b87a9313df07985953989d92d90babbeae48579109771e8bd'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		wget --progress=dot:giga -O openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		{ 		echo '#!/usr/bin/env bash'; 		echo 'set -Eeuo pipefail'; 		echo 'trust extract --overwrite --format=java-cacerts --filter=ca-anchors --purpose=server-auth "$JAVA_HOME/lib/security/cacerts"'; 	} > /etc/ca-certificates/update.d/docker-openjdk; 	chmod +x /etc/ca-certificates/update.d/docker-openjdk; 	/etc/ca-certificates/update.d/docker-openjdk; 		find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf; 	ldconfig; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Sat, 12 Dec 2026 00:04:39 GMT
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
	-	`sha256:07f07fc67e19f64e4f3f1761f5e4a22c1c23e87a1339e29df8a1d67ea675132b`  
		Last Modified: Sat, 12 Dec 2026 00:05:09 GMT  
		Size: 17.7 MB (17734061 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6cff260aaa7d3777bb44cb73dd73216e086ea8759d732b87af80498f25beeecf`  
		Last Modified: Sat, 12 Dec 2026 00:05:13 GMT  
		Size: 242.8 MB (242842311 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:29-ea-2-jdk-bookworm` - unknown; unknown

```console
$ docker pull openjdk@sha256:df4dc2d704354b7c846ff143f60c77850594b637d0fb518a525c9fe4f1fcc88d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.8 MB (8826999 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:70a405ea6531c2788002ac2d3febd16ec92adc316057a6a8f7403325d3dad52c`

```dockerfile
```

-	Layers:
	-	`sha256:1c65fbdd5862127cd0469ff5bf0a56781aaf7a037fa73469db71ead45955a0c7`  
		Last Modified: Sat, 12 Dec 2026 00:05:08 GMT  
		Size: 8.8 MB (8808958 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5a4a80799d43f0c35b8dec66c4634d2544ce442d48ed07ca1a77dda3ed224a60`  
		Last Modified: Sat, 12 Dec 2026 00:05:07 GMT  
		Size: 18.0 KB (18041 bytes)  
		MIME: application/vnd.in-toto+json
