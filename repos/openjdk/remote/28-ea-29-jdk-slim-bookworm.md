## `openjdk:28-ea-29-jdk-slim-bookworm`

```console
$ docker pull openjdk@sha256:915b137d09cc0cd14eed3a9a21f992abbdcc1d2c7378d164d4c5d352ef686a18
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `openjdk:28-ea-29-jdk-slim-bookworm` - linux; amd64

```console
$ docker pull openjdk@sha256:6c933ae546b2e087b791c899fd20c6e13af231a2d7f8628fd4cb4e9e528a132b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **277.0 MB (276963157 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f3d16eeff146d0f0b7335a97ee7496220e9e0c8ea51c730aadb39f05162521e4`
-	Default Command: `["jshell"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:45:19 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates p11-kit 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:45:33 GMT
ENV JAVA_HOME=/usr/local/openjdk-28
# Sat, 19 Dec 2026 02:45:33 GMT
ENV PATH=/usr/local/openjdk-28/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:45:33 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:45:33 GMT
ENV JAVA_VERSION=28-ea+29
# Sat, 19 Dec 2026 02:45:33 GMT
RUN set -eux; 		arch="$(dpkg --print-architecture)"; 	case "$arch" in 		'amd64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/29/GPL/openjdk-28-ea+29_linux-x64_bin.tar.gz'; 			downloadSha256='d7ae4b5a940e6b4f9c52ce67dad2c41041c205e22e722353c4b9b6c5873a1dd1'; 			;; 		'arm64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/29/GPL/openjdk-28-ea+29_linux-aarch64_bin.tar.gz'; 			downloadSha256='197e4b403dcd22b27d3fd020db8e7495063793898da92f49bfaeafba1286c546'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget --progress=dot:giga -O openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		{ 		echo '#!/usr/bin/env bash'; 		echo 'set -Eeuo pipefail'; 		echo 'trust extract --overwrite --format=java-cacerts --filter=ca-anchors --purpose=server-auth "$JAVA_HOME/lib/security/cacerts"'; 	} > /etc/ca-certificates/update.d/docker-openjdk; 	chmod +x /etc/ca-certificates/update.d/docker-openjdk; 	/etc/ca-certificates/update.d/docker-openjdk; 		find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf; 	ldconfig; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Sat, 19 Dec 2026 02:45:33 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:4f533ded413922a274cb1da49863b31e97ccade8007d1238b7644a7534bc3200`  
		Last Modified: Sat, 19 Dec 2026 01:16:14 GMT  
		Size: 28.3 MB (28253783 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ea0d6b2ac5e0730638314a6e656f7b348e6f856366644bb8e622efc87ccdd112`  
		Last Modified: Sat, 19 Dec 2026 02:46:23 GMT  
		Size: 3.9 MB (3852365 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dfa6b54c04d60bce5403111baf49c7da11044ff5ae2bb6653f83296d6cf1a63d`  
		Last Modified: Sat, 19 Dec 2026 02:46:28 GMT  
		Size: 244.9 MB (244857009 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:28-ea-29-jdk-slim-bookworm` - unknown; unknown

```console
$ docker pull openjdk@sha256:2f8d8bddc10676b46a0252320289a5fb8f684b63f62dde7ffcd0c76b41755a8c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.7 MB (2685365 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:676beba63639735822c8d7a57009366ba9b9cd29cd8f88a57035260c24eb0b73`

```dockerfile
```

-	Layers:
	-	`sha256:13562fc0a8dd7175ddde2a5eddc330e19c248a8627621570bfeab7f168ae94aa`  
		Last Modified: Sat, 19 Dec 2026 02:46:23 GMT  
		Size: 2.7 MB (2668494 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5eed1b6007ee00a1d6364a9cfd9da4a283622f357e66e8ed040537075cf2ba6a`  
		Last Modified: Sat, 19 Dec 2026 02:46:23 GMT  
		Size: 16.9 KB (16871 bytes)  
		MIME: application/vnd.in-toto+json

### `openjdk:28-ea-29-jdk-slim-bookworm` - linux; arm64 variant v8

```console
$ docker pull openjdk@sha256:acd259070d75d62e771ef97768c173ddef11018fadce68f3a1e95433199d3cd1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **274.7 MB (274693361 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9fd4c87940f4e79de6b36ca69a4e70ec710714ebeaa93c62ce3ae3ba7ed5fef7`
-	Default Command: `["jshell"]`

```dockerfile
# Fri, 18 Dec 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1797552000'
# Sat, 19 Dec 2026 02:49:38 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates p11-kit 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 19 Dec 2026 02:49:53 GMT
ENV JAVA_HOME=/usr/local/openjdk-28
# Sat, 19 Dec 2026 02:49:53 GMT
ENV PATH=/usr/local/openjdk-28/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 19 Dec 2026 02:49:53 GMT
ENV LANG=C.UTF-8
# Sat, 19 Dec 2026 02:49:53 GMT
ENV JAVA_VERSION=28-ea+29
# Sat, 19 Dec 2026 02:49:53 GMT
RUN set -eux; 		arch="$(dpkg --print-architecture)"; 	case "$arch" in 		'amd64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/29/GPL/openjdk-28-ea+29_linux-x64_bin.tar.gz'; 			downloadSha256='d7ae4b5a940e6b4f9c52ce67dad2c41041c205e22e722353c4b9b6c5873a1dd1'; 			;; 		'arm64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/29/GPL/openjdk-28-ea+29_linux-aarch64_bin.tar.gz'; 			downloadSha256='197e4b403dcd22b27d3fd020db8e7495063793898da92f49bfaeafba1286c546'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget --progress=dot:giga -O openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		{ 		echo '#!/usr/bin/env bash'; 		echo 'set -Eeuo pipefail'; 		echo 'trust extract --overwrite --format=java-cacerts --filter=ca-anchors --purpose=server-auth "$JAVA_HOME/lib/security/cacerts"'; 	} > /etc/ca-certificates/update.d/docker-openjdk; 	chmod +x /etc/ca-certificates/update.d/docker-openjdk; 	/etc/ca-certificates/update.d/docker-openjdk; 		find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf; 	ldconfig; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Sat, 19 Dec 2026 02:49:53 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:e8aec582d9747d2837a39db4c7b4a443b1e28562159b1ad600f6237f25b83900`  
		Last Modified: Sat, 19 Dec 2026 01:15:56 GMT  
		Size: 28.2 MB (28154115 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c5fd5528e8cb41f762a264190f31f6377c8b7d3f4d601933e9b022bd18918d78`  
		Last Modified: Sat, 19 Dec 2026 02:50:43 GMT  
		Size: 3.7 MB (3666914 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:db0e877b1a498d7d88cd59cd33b8e701099f9f4acac1157d2d04bb83729d0e08`  
		Last Modified: Sat, 19 Dec 2026 02:50:50 GMT  
		Size: 242.9 MB (242872332 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:28-ea-29-jdk-slim-bookworm` - unknown; unknown

```console
$ docker pull openjdk@sha256:6f285c74c9d1b604d4aebb8d105d25782fa60cbdcda7e952e6e5cf347e457bad
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.7 MB (2685118 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7e2f0b12feacbe0c999cc10782df4261dfd34519f11a4f0aacff36c82e160376`

```dockerfile
```

-	Layers:
	-	`sha256:b416679f79ef777d7407f2afa51e655db4688d467ec905862d5a2f24616f798f`  
		Last Modified: Sat, 19 Dec 2026 02:50:43 GMT  
		Size: 2.7 MB (2668128 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2468d501144b2c4797341e20431bc72706daf2db1a83885fd7667e567db62954`  
		Last Modified: Sat, 19 Dec 2026 02:50:43 GMT  
		Size: 17.0 KB (16990 bytes)  
		MIME: application/vnd.in-toto+json
