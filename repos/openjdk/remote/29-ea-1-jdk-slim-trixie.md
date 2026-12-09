## `openjdk:29-ea-1-jdk-slim-trixie`

```console
$ docker pull openjdk@sha256:7985a23ad2c6e782eb40affa6643b84a7241199763c7eb32a8dda8f678ab2f63
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `openjdk:29-ea-1-jdk-slim-trixie` - linux; amd64

```console
$ docker pull openjdk@sha256:56c51e375e0079b9f02fb571d9a8996d913342da4363acd81032d2678dfd5288
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **280.1 MB (280107205 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:937b80de0527e549de0025b8721edfecb2a05b0714bf4a9e248f2586b7889ca1`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Tue, 08 Dec 2026 21:43:38 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates p11-kit 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 08 Dec 2026 21:43:56 GMT
ENV JAVA_HOME=/usr/local/openjdk-29
# Tue, 08 Dec 2026 21:43:56 GMT
ENV PATH=/usr/local/openjdk-29/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 21:43:56 GMT
ENV LANG=C.UTF-8
# Tue, 08 Dec 2026 21:43:56 GMT
ENV JAVA_VERSION=29-ea+1
# Tue, 08 Dec 2026 21:43:56 GMT
RUN set -eux; 		arch="$(dpkg --print-architecture)"; 	case "$arch" in 		'amd64') 			downloadUrl='https://download.java.net/java/early_access/jdk29/1/GPL/openjdk-29-ea+1_linux-x64_bin.tar.gz'; 			downloadSha256='bc1c50e428f42f0547b8d5f9d7622d6ec9090a36f46af3bebf9d60dde4e0f193'; 			;; 		'arm64') 			downloadUrl='https://download.java.net/java/early_access/jdk29/1/GPL/openjdk-29-ea+1_linux-aarch64_bin.tar.gz'; 			downloadSha256='83adba45eda7ed133ef1214d9651ab4b01ff82cc3b87f7d7d892358945baefab'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget --progress=dot:giga -O openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		{ 		echo '#!/usr/bin/env bash'; 		echo 'set -Eeuo pipefail'; 		echo 'trust extract --overwrite --format=java-cacerts --filter=ca-anchors --purpose=server-auth "$JAVA_HOME/lib/security/cacerts"'; 	} > /etc/ca-certificates/update.d/docker-openjdk; 	chmod +x /etc/ca-certificates/update.d/docker-openjdk; 	/etc/ca-certificates/update.d/docker-openjdk; 		find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf; 	ldconfig; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Tue, 08 Dec 2026 21:43:56 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c35390435fbd4be910eef7306a482fb310cf439612eeda637e367d7211f3b8ef`  
		Last Modified: Tue, 08 Dec 2026 21:44:17 GMT  
		Size: 5.3 MB (5345866 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:666327781eefca1fbe0a8cee049d2faa629ccfbadd5c802c4c7d67afaba21039`  
		Last Modified: Tue, 08 Dec 2026 21:44:22 GMT  
		Size: 244.9 MB (244919157 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:29-ea-1-jdk-slim-trixie` - unknown; unknown

```console
$ docker pull openjdk@sha256:1a4351e9be79981cc58018918bfe3021e334553663da5a19b8277f99ccb87b65
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2302387 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:74ffb375f0d47b9d3fe1c9bc4743aced8fc8422c54a246766715bdb27998c0c5`

```dockerfile
```

-	Layers:
	-	`sha256:14dfee8292df5bb9f24ea75e71a86c0762cb152cf30d82c62dac8d8a32d7d396`  
		Last Modified: Tue, 08 Dec 2026 21:44:17 GMT  
		Size: 2.3 MB (2284299 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:398c53102da6a0e37e8a9bfb1d8270dd5121b0089a335e51de87d7da6dbe05c4`  
		Last Modified: Tue, 08 Dec 2026 21:44:17 GMT  
		Size: 18.1 KB (18088 bytes)  
		MIME: application/vnd.in-toto+json

### `openjdk:29-ea-1-jdk-slim-trixie` - linux; arm64 variant v8

```console
$ docker pull openjdk@sha256:51a298a5eef60758d0a5d74d41e5766dce6b49e6853f5f64e0f3b1691b99e28e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **278.8 MB (278773603 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9e6519f6b4d389446c79c686ac9d533bf03797e80cfdcc05cb2ac02d394ab96f`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Tue, 08 Dec 2026 21:44:12 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates p11-kit 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 08 Dec 2026 21:44:31 GMT
ENV JAVA_HOME=/usr/local/openjdk-29
# Tue, 08 Dec 2026 21:44:31 GMT
ENV PATH=/usr/local/openjdk-29/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 21:44:31 GMT
ENV LANG=C.UTF-8
# Tue, 08 Dec 2026 21:44:31 GMT
ENV JAVA_VERSION=29-ea+1
# Tue, 08 Dec 2026 21:44:31 GMT
RUN set -eux; 		arch="$(dpkg --print-architecture)"; 	case "$arch" in 		'amd64') 			downloadUrl='https://download.java.net/java/early_access/jdk29/1/GPL/openjdk-29-ea+1_linux-x64_bin.tar.gz'; 			downloadSha256='bc1c50e428f42f0547b8d5f9d7622d6ec9090a36f46af3bebf9d60dde4e0f193'; 			;; 		'arm64') 			downloadUrl='https://download.java.net/java/early_access/jdk29/1/GPL/openjdk-29-ea+1_linux-aarch64_bin.tar.gz'; 			downloadSha256='83adba45eda7ed133ef1214d9651ab4b01ff82cc3b87f7d7d892358945baefab'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget --progress=dot:giga -O openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		{ 		echo '#!/usr/bin/env bash'; 		echo 'set -Eeuo pipefail'; 		echo 'trust extract --overwrite --format=java-cacerts --filter=ca-anchors --purpose=server-auth "$JAVA_HOME/lib/security/cacerts"'; 	} > /etc/ca-certificates/update.d/docker-openjdk; 	chmod +x /etc/ca-certificates/update.d/docker-openjdk; 	/etc/ca-certificates/update.d/docker-openjdk; 		find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf; 	ldconfig; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Tue, 08 Dec 2026 21:44:31 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:518f2e229626e3fd58299d8b8f8d096c5700135c503238b02d1711d7d3afd804`  
		Last Modified: Tue, 08 Dec 2026 21:44:54 GMT  
		Size: 5.7 MB (5653004 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2f8342470b6c30cc016ad6ceaafe23244c39960687bc65d92cb77c3d589be933`  
		Last Modified: Tue, 08 Dec 2026 21:44:59 GMT  
		Size: 242.9 MB (242922565 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:29-ea-1-jdk-slim-trixie` - unknown; unknown

```console
$ docker pull openjdk@sha256:fddc0125911ebf50e1eadf4b98899cb4ed04c25c0a215e24e5898a12fa19b8fd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2302232 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a621987919c82aefb09116e12739afecb3046fd1e7d0574b45e0b9dd95dd4b18`

```dockerfile
```

-	Layers:
	-	`sha256:3a96babaf6b4de8329f0e59eed5daa1ae1dbd9424be681919080e1593f157fb3`  
		Last Modified: Tue, 08 Dec 2026 21:44:54 GMT  
		Size: 2.3 MB (2283977 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:494d4b6402c28bd138d96d73088022f91a66679548cf33e19601b60d2c5e6975`  
		Last Modified: Tue, 08 Dec 2026 21:44:54 GMT  
		Size: 18.3 KB (18255 bytes)  
		MIME: application/vnd.in-toto+json
