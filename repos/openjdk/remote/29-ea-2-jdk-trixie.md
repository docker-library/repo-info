## `openjdk:29-ea-2-jdk-trixie`

```console
$ docker pull openjdk@sha256:7e1013749d1980f8696a585a4618bab89dc028235617c664ed500ad6f601a95c
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `openjdk:29-ea-2-jdk-trixie` - linux; amd64

```console
$ docker pull openjdk@sha256:fa7d8b13564de01380f638df871fd1b30559cd50344e56f7eeb260ba91fba6ba
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **403.8 MB (403756669 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:79519c22af54d3e3209b0511783a721a8b7a648192fc5777805cc9a08342e4c8`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 04:39:21 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Tue, 24 Nov 2026 05:21:18 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Sat, 12 Dec 2026 00:03:48 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		bzip2 		unzip 		xz-utils 				binutils 				fontconfig libfreetype6 				ca-certificates p11-kit 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 12 Dec 2026 00:04:00 GMT
ENV JAVA_HOME=/usr/local/openjdk-29
# Sat, 12 Dec 2026 00:04:00 GMT
ENV PATH=/usr/local/openjdk-29/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 12 Dec 2026 00:04:00 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:04:00 GMT
ENV JAVA_VERSION=29-ea+2
# Sat, 12 Dec 2026 00:04:00 GMT
RUN set -eux; 		arch="$(dpkg --print-architecture)"; 	case "$arch" in 		'amd64') 			downloadUrl='https://download.java.net/java/early_access/jdk29/2/GPL/openjdk-29-ea+2_linux-x64_bin.tar.gz'; 			downloadSha256='deda6d29f123756691f9a0a11d358eb8dc1be37c53f76431c2ea2df32a58d542'; 			;; 		'arm64') 			downloadUrl='https://download.java.net/java/early_access/jdk29/2/GPL/openjdk-29-ea+2_linux-aarch64_bin.tar.gz'; 			downloadSha256='0cbd960777f7d44b87a9313df07985953989d92d90babbeae48579109771e8bd'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		wget --progress=dot:giga -O openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		{ 		echo '#!/usr/bin/env bash'; 		echo 'set -Eeuo pipefail'; 		echo 'trust extract --overwrite --format=java-cacerts --filter=ca-anchors --purpose=server-auth "$JAVA_HOME/lib/security/cacerts"'; 	} > /etc/ca-certificates/update.d/docker-openjdk; 	chmod +x /etc/ca-certificates/update.d/docker-openjdk; 	/etc/ca-certificates/update.d/docker-openjdk; 		find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf; 	ldconfig; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Sat, 12 Dec 2026 00:04:00 GMT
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
	-	`sha256:5d33e7b0ec474b6a282e9f98ee6765734ae31e7ec96555def40b34914417a05c`  
		Last Modified: Sat, 12 Dec 2026 00:04:28 GMT  
		Size: 16.1 MB (16068617 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5c37d9b27ef37efc9ed17f7bcc4f6e30664368873831efd46ef01271a11a2c15`  
		Last Modified: Sat, 12 Dec 2026 00:04:33 GMT  
		Size: 244.8 MB (244809154 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:29-ea-2-jdk-trixie` - unknown; unknown

```console
$ docker pull openjdk@sha256:34d5ff078d3b309351ff303b88f6cfd05407effc7ee126ed104f4dad6b82cbe5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.5 MB (8536449 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:889b9deabf0f0695d2a6573e43f02cb0e1ae2a4f24da150ed7f8128b274e32de`

```dockerfile
```

-	Layers:
	-	`sha256:62c2daaf18003805547da2083786b580e3327c2feccb26a53947cbd1ef91129a`  
		Last Modified: Sat, 12 Dec 2026 00:04:28 GMT  
		Size: 8.5 MB (8518553 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:79ef5906d1cc65c07571e5d02428b8651d2eb9597a77d6a612c5c7cda3d415e1`  
		Last Modified: Sat, 12 Dec 2026 00:04:27 GMT  
		Size: 17.9 KB (17896 bytes)  
		MIME: application/vnd.in-toto+json

### `openjdk:29-ea-2-jdk-trixie` - linux; arm64 variant v8

```console
$ docker pull openjdk@sha256:d64b442c98893c8bd57d407a61eeb82b4cca2ffb5445aa79063bb4e091c8c3f2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **401.4 MB (401363731 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ce81e7d65d92e18f34dbb289e2e49e59cb446156bfd04a874818c4b8367d129a`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 04:43:37 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Tue, 24 Nov 2026 05:33:12 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Sat, 12 Dec 2026 00:04:14 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		bzip2 		unzip 		xz-utils 				binutils 				fontconfig libfreetype6 				ca-certificates p11-kit 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 12 Dec 2026 00:04:26 GMT
ENV JAVA_HOME=/usr/local/openjdk-29
# Sat, 12 Dec 2026 00:04:26 GMT
ENV PATH=/usr/local/openjdk-29/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 12 Dec 2026 00:04:26 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:04:26 GMT
ENV JAVA_VERSION=29-ea+2
# Sat, 12 Dec 2026 00:04:26 GMT
RUN set -eux; 		arch="$(dpkg --print-architecture)"; 	case "$arch" in 		'amd64') 			downloadUrl='https://download.java.net/java/early_access/jdk29/2/GPL/openjdk-29-ea+2_linux-x64_bin.tar.gz'; 			downloadSha256='deda6d29f123756691f9a0a11d358eb8dc1be37c53f76431c2ea2df32a58d542'; 			;; 		'arm64') 			downloadUrl='https://download.java.net/java/early_access/jdk29/2/GPL/openjdk-29-ea+2_linux-aarch64_bin.tar.gz'; 			downloadSha256='0cbd960777f7d44b87a9313df07985953989d92d90babbeae48579109771e8bd'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		wget --progress=dot:giga -O openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		{ 		echo '#!/usr/bin/env bash'; 		echo 'set -Eeuo pipefail'; 		echo 'trust extract --overwrite --format=java-cacerts --filter=ca-anchors --purpose=server-auth "$JAVA_HOME/lib/security/cacerts"'; 	} > /etc/ca-certificates/update.d/docker-openjdk; 	chmod +x /etc/ca-certificates/update.d/docker-openjdk; 	/etc/ca-certificates/update.d/docker-openjdk; 		find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf; 	ldconfig; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Sat, 12 Dec 2026 00:04:26 GMT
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
	-	`sha256:9b4b9f67e270990f077678d2106b5e5fdbd6a1f52b5437eecfe2b146a9cab213`  
		Last Modified: Sat, 12 Dec 2026 00:04:55 GMT  
		Size: 16.1 MB (16071386 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2dca428caf73e75c7b795db18f005997a4ba1369f521395b57f53f917199a347`  
		Last Modified: Sat, 12 Dec 2026 00:04:59 GMT  
		Size: 242.8 MB (242842385 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:29-ea-2-jdk-trixie` - unknown; unknown

```console
$ docker pull openjdk@sha256:84744ea91940b7fafc43754fa98e8cda184e6d1f35cf95bc022b80292c93911d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.7 MB (8730721 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cd0ec3ff3c59c97d31f9bdf17670f604cdec7bc034d5e51687be90c2e89e3541`

```dockerfile
```

-	Layers:
	-	`sha256:98e567db3c416a2a874b0f93cb7a4b9944c17777645a5937ec33cda93a49c44a`  
		Last Modified: Sat, 12 Dec 2026 00:04:55 GMT  
		Size: 8.7 MB (8712706 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:895a871e13082f76b2b9c042476d45c8f53f9b4b8148910c21078717ad4ad189`  
		Last Modified: Sat, 12 Dec 2026 00:04:54 GMT  
		Size: 18.0 KB (18015 bytes)  
		MIME: application/vnd.in-toto+json
