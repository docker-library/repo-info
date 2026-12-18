## `openjdk:29-ea-3-jdk-trixie`

```console
$ docker pull openjdk@sha256:0cb42bcb67de35698df34a9d8dcd2707a968439fd45e3f7e357c5885f3b912e2
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `openjdk:29-ea-3-jdk-trixie` - linux; amd64

```console
$ docker pull openjdk@sha256:5475a44e69b94649cec298772e9db8cc42308e01ee7e76ff24e3c6b7c28a8716
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **403.8 MB (403827501 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d83bd67416ceb3fcced06329c784fe99783402544205a5baa53bab4577abf90b`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 04:39:21 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Tue, 24 Nov 2026 05:21:18 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Fri, 18 Dec 2026 22:31:23 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		bzip2 		unzip 		xz-utils 				binutils 				fontconfig libfreetype6 				ca-certificates p11-kit 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 18 Dec 2026 22:31:35 GMT
ENV JAVA_HOME=/usr/local/openjdk-29
# Fri, 18 Dec 2026 22:31:35 GMT
ENV PATH=/usr/local/openjdk-29/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 18 Dec 2026 22:31:35 GMT
ENV LANG=C.UTF-8
# Fri, 18 Dec 2026 22:31:35 GMT
ENV JAVA_VERSION=29-ea+3
# Fri, 18 Dec 2026 22:31:35 GMT
RUN set -eux; 		arch="$(dpkg --print-architecture)"; 	case "$arch" in 		'amd64') 			downloadUrl='https://download.java.net/java/early_access/jdk29/3/GPL/openjdk-29-ea+3_linux-x64_bin.tar.gz'; 			downloadSha256='f6fd82cbe1d1a6eed3ffe0ce3db39fea1446e5f1ff74ea74e996b54e8aea7e4a'; 			;; 		'arm64') 			downloadUrl='https://download.java.net/java/early_access/jdk29/3/GPL/openjdk-29-ea+3_linux-aarch64_bin.tar.gz'; 			downloadSha256='dc276d15e278d8fb02193d8430ca823edfcfcde70c33ab98098c382bf4d9bac6'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		wget --progress=dot:giga -O openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		{ 		echo '#!/usr/bin/env bash'; 		echo 'set -Eeuo pipefail'; 		echo 'trust extract --overwrite --format=java-cacerts --filter=ca-anchors --purpose=server-auth "$JAVA_HOME/lib/security/cacerts"'; 	} > /etc/ca-certificates/update.d/docker-openjdk; 	chmod +x /etc/ca-certificates/update.d/docker-openjdk; 	/etc/ca-certificates/update.d/docker-openjdk; 		find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf; 	ldconfig; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Fri, 18 Dec 2026 22:31:35 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:133e21d3e00f3d2179ee10bc16a86f143abd8d09d42089b8b8542a3f01c80448`  
		Last Modified: Tue, 24 Nov 2026 03:40:25 GMT  
		Size: 49.4 MB (49409288 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f0be6780dc18eb58a60fabb4c8bedb0c3ea852f4f3c7d199d0dd2ca073068d3c`  
		Last Modified: Tue, 24 Nov 2026 04:39:30 GMT  
		Size: 25.7 MB (25650878 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c2acb1a7e2440113768de2c5a81ca8c6c89281a433d4e9f05eecc3082aac2c04`  
		Last Modified: Tue, 24 Nov 2026 05:21:36 GMT  
		Size: 67.8 MB (67818732 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cbfb205b5311def568b517a4b48b8a17c7b111e7a96343bfae7ed388e4afd75b`  
		Last Modified: Fri, 18 Dec 2026 22:32:25 GMT  
		Size: 16.1 MB (16068875 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7c5ade13aaa0beb0581843a925037633fb8bd17ec6fd8ca20aa08bc5b39432a1`  
		Last Modified: Fri, 18 Dec 2026 22:32:30 GMT  
		Size: 244.9 MB (244879728 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:29-ea-3-jdk-trixie` - unknown; unknown

```console
$ docker pull openjdk@sha256:eed850d897c441a801fe5b35d3b88b2dc9e9860b7a0fc65131c5482371bb32ad
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.6 MB (8590892 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d1d85c4f5681538bf4c60ab5d3bc50d78be768b3b8c37a60de2de8525b5766e9`

```dockerfile
```

-	Layers:
	-	`sha256:5263558bda9d9c9da3b7555dd4994c31dabade2128a769a75bdf25cc17843f67`  
		Last Modified: Fri, 18 Dec 2026 22:32:25 GMT  
		Size: 8.6 MB (8572996 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c3888b6b356634e7cc7e8db8d2099abc3a97240c02f0ffac75ab52578144710a`  
		Last Modified: Fri, 18 Dec 2026 22:32:24 GMT  
		Size: 17.9 KB (17896 bytes)  
		MIME: application/vnd.in-toto+json

### `openjdk:29-ea-3-jdk-trixie` - linux; arm64 variant v8

```console
$ docker pull openjdk@sha256:6e9b9043f30c2dafc8915613eacfb98d07ec9ec5aa0c529cddd7b7879ed7e0cb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **401.4 MB (401394955 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4c54e1d0a33f2367f185e298ff610bad96eaa6bfdb1d7bc7592180204c66acb5`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 04:43:37 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Tue, 24 Nov 2026 05:33:12 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Fri, 18 Dec 2026 22:31:23 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		bzip2 		unzip 		xz-utils 				binutils 				fontconfig libfreetype6 				ca-certificates p11-kit 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 18 Dec 2026 22:31:35 GMT
ENV JAVA_HOME=/usr/local/openjdk-29
# Fri, 18 Dec 2026 22:31:35 GMT
ENV PATH=/usr/local/openjdk-29/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 18 Dec 2026 22:31:35 GMT
ENV LANG=C.UTF-8
# Fri, 18 Dec 2026 22:31:35 GMT
ENV JAVA_VERSION=29-ea+3
# Fri, 18 Dec 2026 22:31:35 GMT
RUN set -eux; 		arch="$(dpkg --print-architecture)"; 	case "$arch" in 		'amd64') 			downloadUrl='https://download.java.net/java/early_access/jdk29/3/GPL/openjdk-29-ea+3_linux-x64_bin.tar.gz'; 			downloadSha256='f6fd82cbe1d1a6eed3ffe0ce3db39fea1446e5f1ff74ea74e996b54e8aea7e4a'; 			;; 		'arm64') 			downloadUrl='https://download.java.net/java/early_access/jdk29/3/GPL/openjdk-29-ea+3_linux-aarch64_bin.tar.gz'; 			downloadSha256='dc276d15e278d8fb02193d8430ca823edfcfcde70c33ab98098c382bf4d9bac6'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		wget --progress=dot:giga -O openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		{ 		echo '#!/usr/bin/env bash'; 		echo 'set -Eeuo pipefail'; 		echo 'trust extract --overwrite --format=java-cacerts --filter=ca-anchors --purpose=server-auth "$JAVA_HOME/lib/security/cacerts"'; 	} > /etc/ca-certificates/update.d/docker-openjdk; 	chmod +x /etc/ca-certificates/update.d/docker-openjdk; 	/etc/ca-certificates/update.d/docker-openjdk; 		find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf; 	ldconfig; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Fri, 18 Dec 2026 22:31:35 GMT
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
	-	`sha256:ffdfba5c3a74f8335b526edb417858781e4d42d7d32c2c579a18ae39b77cecbb`  
		Last Modified: Fri, 18 Dec 2026 22:32:35 GMT  
		Size: 16.1 MB (16071276 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bd390b9822d217e99248c7149cd41603f1990cba23aac5501565330965b0ead8`  
		Last Modified: Fri, 18 Dec 2026 22:32:39 GMT  
		Size: 242.9 MB (242873719 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:29-ea-3-jdk-trixie` - unknown; unknown

```console
$ docker pull openjdk@sha256:ea6d042ad68169bcaa3cce3f9c3dfbb8c7568ac6105361508b9edf306830201a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.8 MB (8785192 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d3496b4518e8a628830ded4d066c1ce7b83981a498a9c5ba0043aebb1f328306`

```dockerfile
```

-	Layers:
	-	`sha256:93281b233fadf4b2f6784d8d4f4e9cbec331b023b0ed9613b72ba05675450e9a`  
		Last Modified: Fri, 18 Dec 2026 22:32:34 GMT  
		Size: 8.8 MB (8767177 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b5e2aa2d95fbd34ce8e249ff2a76ae58ef615aaa7e167158af2a86e680229a9b`  
		Last Modified: Fri, 18 Dec 2026 22:32:34 GMT  
		Size: 18.0 KB (18015 bytes)  
		MIME: application/vnd.in-toto+json
