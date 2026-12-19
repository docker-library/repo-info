## `openjdk:28-ea-29-jdk-slim-trixie`

```console
$ docker pull openjdk@sha256:5bc9bb8d544d06ac74d75cc1c058661f5a85c142a180ad90b52a767a9261216b
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `openjdk:28-ea-29-jdk-slim-trixie` - linux; amd64

```console
$ docker pull openjdk@sha256:ba15ff23a0a33c2464ec8e95b58a0609ca8a881fa377d6166da12a086fdda619
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **277.2 MB (277155151 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:117a3e241337cac715878e124a32abbe964dab83692abf9fff7d58bf36d5f9cd`
-	Default Command: `["jshell"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:45:15 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates p11-kit 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:45:28 GMT
ENV JAVA_HOME=/usr/local/openjdk-28
# Sat, 19 Dec 2026 02:45:28 GMT
ENV PATH=/usr/local/openjdk-28/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:45:28 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:45:28 GMT
ENV JAVA_VERSION=28-ea+29
# Sat, 19 Dec 2026 02:45:28 GMT
RUN set -eux; 		arch="$(dpkg --print-architecture)"; 	case "$arch" in 		'amd64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/29/GPL/openjdk-28-ea+29_linux-x64_bin.tar.gz'; 			downloadSha256='d7ae4b5a940e6b4f9c52ce67dad2c41041c205e22e722353c4b9b6c5873a1dd1'; 			;; 		'arm64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/29/GPL/openjdk-28-ea+29_linux-aarch64_bin.tar.gz'; 			downloadSha256='197e4b403dcd22b27d3fd020db8e7495063793898da92f49bfaeafba1286c546'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget --progress=dot:giga -O openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		{ 		echo '#!/usr/bin/env bash'; 		echo 'set -Eeuo pipefail'; 		echo 'trust extract --overwrite --format=java-cacerts --filter=ca-anchors --purpose=server-auth "$JAVA_HOME/lib/security/cacerts"'; 	} > /etc/ca-certificates/update.d/docker-openjdk; 	chmod +x /etc/ca-certificates/update.d/docker-openjdk; 	/etc/ca-certificates/update.d/docker-openjdk; 		find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf; 	ldconfig; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Sat, 19 Dec 2026 02:45:28 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:95e67d9a68c49a4851abf3fb57c4ce47e2062edebb16dd0a4bd711b40f37a13b`  
		Last Modified: Sat, 19 Dec 2026 01:16:39 GMT  
		Size: 29.9 MB (29929815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7eedd8ed054913467994343967cd09f4a7df06ef724155f1262bcea03ce476ce`  
		Last Modified: Sat, 19 Dec 2026 02:46:14 GMT  
		Size: 2.4 MB (2372293 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:78c4f9c1468eeeb7a3c544b34a7099433fc5cd9dcf9c85ed3400b27e6f2adb8f`  
		Last Modified: Sat, 19 Dec 2026 02:46:19 GMT  
		Size: 244.9 MB (244853043 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:28-ea-29-jdk-slim-trixie` - unknown; unknown

```console
$ docker pull openjdk@sha256:42ace82ebac713c9104a260103bc89fa2dfdcf092bdad0af43958f53888eadf4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2317775 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2a091fce683c143587804ee6fb443796bc7f6b6cf8ad1203579e09c742218cb3`

```dockerfile
```

-	Layers:
	-	`sha256:dbcfc00618f660345c4bb752dba8e6f3390244e81ded6c9a65f9bc65e706cc59`  
		Last Modified: Sat, 19 Dec 2026 02:46:14 GMT  
		Size: 2.3 MB (2299666 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7a7e3f140124096b05a57f1564f69a5387883f677ea94549760be75a9a90d1c9`  
		Last Modified: Sat, 19 Dec 2026 02:46:14 GMT  
		Size: 18.1 KB (18109 bytes)  
		MIME: application/vnd.in-toto+json

### `openjdk:28-ea-29-jdk-slim-trixie` - linux; arm64 variant v8

```console
$ docker pull openjdk@sha256:8e1566f993c4ac16f6d0c0e7606694c7ad841f5cb914d842b6c57034bf30ed3b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **275.5 MB (275467963 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ebcc99bf9257b29e3492150caf689bece2e6e99625f8c0f40e75569d93c0ce41`
-	Default Command: `["jshell"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1797552000'
# Sat, 19 Dec 2026 02:49:25 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates p11-kit 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:49:42 GMT
ENV JAVA_HOME=/usr/local/openjdk-28
# Sat, 19 Dec 2026 02:49:42 GMT
ENV PATH=/usr/local/openjdk-28/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:49:42 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:49:42 GMT
ENV JAVA_VERSION=28-ea+29
# Sat, 19 Dec 2026 02:49:42 GMT
RUN set -eux; 		arch="$(dpkg --print-architecture)"; 	case "$arch" in 		'amd64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/29/GPL/openjdk-28-ea+29_linux-x64_bin.tar.gz'; 			downloadSha256='d7ae4b5a940e6b4f9c52ce67dad2c41041c205e22e722353c4b9b6c5873a1dd1'; 			;; 		'arm64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/29/GPL/openjdk-28-ea+29_linux-aarch64_bin.tar.gz'; 			downloadSha256='197e4b403dcd22b27d3fd020db8e7495063793898da92f49bfaeafba1286c546'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget --progress=dot:giga -O openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		{ 		echo '#!/usr/bin/env bash'; 		echo 'set -Eeuo pipefail'; 		echo 'trust extract --overwrite --format=java-cacerts --filter=ca-anchors --purpose=server-auth "$JAVA_HOME/lib/security/cacerts"'; 	} > /etc/ca-certificates/update.d/docker-openjdk; 	chmod +x /etc/ca-certificates/update.d/docker-openjdk; 	/etc/ca-certificates/update.d/docker-openjdk; 		find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf; 	ldconfig; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Sat, 19 Dec 2026 02:49:42 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:9ecb652be573c707bd41b8b97f2597c2edd52a5ca421b966f5c8fc8a118ba6ed`  
		Last Modified: Sat, 19 Dec 2026 01:16:50 GMT  
		Size: 30.3 MB (30284291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f0f10a37094b88f19f61a81b9ff582f8c0e27157daf6e79b8217fa3cb97bdd27`  
		Last Modified: Sat, 19 Dec 2026 02:50:36 GMT  
		Size: 2.3 MB (2315751 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d1074c4dc5607675c411a4bb12c43dbe23c462da45b6cc2be1f30da96900fc01`  
		Last Modified: Sat, 19 Dec 2026 02:50:41 GMT  
		Size: 242.9 MB (242867921 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:28-ea-29-jdk-slim-trixie` - unknown; unknown

```console
$ docker pull openjdk@sha256:6549c778b8cc11f689699543705cc657a55b622a2748d1a4386867c78264ed09
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2317648 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:64cc0a58d55f497f8e29b076c0e0e8f9773aac9c6d2f3548bef641b578d80b8b`

```dockerfile
```

-	Layers:
	-	`sha256:703be9bae05f2b46883c649876f5cb74eff904213f1b3b3944211a6970d139b9`  
		Last Modified: Sat, 19 Dec 2026 02:50:36 GMT  
		Size: 2.3 MB (2299372 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0987944dd01b7a7fd3d0c9ac5afcd405553499b813784c5e7c81d6e3e7387711`  
		Last Modified: Sat, 19 Dec 2026 02:50:36 GMT  
		Size: 18.3 KB (18276 bytes)  
		MIME: application/vnd.in-toto+json
