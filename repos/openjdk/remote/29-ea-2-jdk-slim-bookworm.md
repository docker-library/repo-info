## `openjdk:29-ea-2-jdk-slim-bookworm`

```console
$ docker pull openjdk@sha256:2332e2eef102fd90cf78b67d21fffd9fed33589142de6835640e6546641a3dc6
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `openjdk:29-ea-2-jdk-slim-bookworm` - linux; amd64

```console
$ docker pull openjdk@sha256:423f18521e97d34dde5ca16f3ef0249bcd0605e6254bba380e24eff5465bd82b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **277.0 MB (276959777 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f9280631778a83ab67f3a659e8a2032b6d421f285ad04e409cc737b847a28b65`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Sat, 12 Dec 2026 00:04:44 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates p11-kit 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 12 Dec 2026 00:05:00 GMT
ENV JAVA_HOME=/usr/local/openjdk-29
# Sat, 12 Dec 2026 00:05:00 GMT
ENV PATH=/usr/local/openjdk-29/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 12 Dec 2026 00:05:00 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:05:00 GMT
ENV JAVA_VERSION=29-ea+2
# Sat, 12 Dec 2026 00:05:00 GMT
RUN set -eux; 		arch="$(dpkg --print-architecture)"; 	case "$arch" in 		'amd64') 			downloadUrl='https://download.java.net/java/early_access/jdk29/2/GPL/openjdk-29-ea+2_linux-x64_bin.tar.gz'; 			downloadSha256='deda6d29f123756691f9a0a11d358eb8dc1be37c53f76431c2ea2df32a58d542'; 			;; 		'arm64') 			downloadUrl='https://download.java.net/java/early_access/jdk29/2/GPL/openjdk-29-ea+2_linux-aarch64_bin.tar.gz'; 			downloadSha256='0cbd960777f7d44b87a9313df07985953989d92d90babbeae48579109771e8bd'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget --progress=dot:giga -O openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		{ 		echo '#!/usr/bin/env bash'; 		echo 'set -Eeuo pipefail'; 		echo 'trust extract --overwrite --format=java-cacerts --filter=ca-anchors --purpose=server-auth "$JAVA_HOME/lib/security/cacerts"'; 	} > /etc/ca-certificates/update.d/docker-openjdk; 	chmod +x /etc/ca-certificates/update.d/docker-openjdk; 	/etc/ca-certificates/update.d/docker-openjdk; 		find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf; 	ldconfig; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Sat, 12 Dec 2026 00:05:00 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:b1dd3d113aab1041fd80cc61d9db7ffbc058f756bf46fc149a0d9aa8b85935f4`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 28.2 MB (28247960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f8452f15eff100ceb90590d5d6685e1c723a23371b4383d484d573f17b308135`  
		Last Modified: Sat, 12 Dec 2026 00:05:23 GMT  
		Size: 3.9 MB (3852291 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6faebfc2e8d4c0271f775f4393d87f0ab042cf7fdd7df2ff05bab215007e82d9`  
		Last Modified: Sat, 12 Dec 2026 00:05:28 GMT  
		Size: 244.9 MB (244859526 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:29-ea-2-jdk-slim-bookworm` - unknown; unknown

```console
$ docker pull openjdk@sha256:5fa20ee52c41d092256eb49507a83bcefc289b4c8802d5d206e6f587e1749227
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.7 MB (2671330 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:376e67663e271efddff8a70e672184bce0200676ad1965cf4ff8c8e875d8e4e1`

```dockerfile
```

-	Layers:
	-	`sha256:7a6db69a922e8ac79c81eb7649f9bebdb431854e2f1e708645a0e730ba3f35ae`  
		Last Modified: Sat, 12 Dec 2026 00:05:23 GMT  
		Size: 2.7 MB (2654472 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c9cc438f5865334af6a32c2ca40de6d21bd3445f630494edeb2d6f29ad88f090`  
		Last Modified: Sat, 12 Dec 2026 00:05:23 GMT  
		Size: 16.9 KB (16858 bytes)  
		MIME: application/vnd.in-toto+json

### `openjdk:29-ea-2-jdk-slim-bookworm` - linux; arm64 variant v8

```console
$ docker pull openjdk@sha256:fef1ba088c1e87c5add12f16ecd4d1b036120ea8f1f8ef09713133bab03781c2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **274.7 MB (274703053 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5911624d52773fb1daf66c75de7c27164117c42561fee995d287d539771e1a86`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Sat, 12 Dec 2026 00:04:37 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates p11-kit 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 12 Dec 2026 00:04:51 GMT
ENV JAVA_HOME=/usr/local/openjdk-29
# Sat, 12 Dec 2026 00:04:51 GMT
ENV PATH=/usr/local/openjdk-29/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 12 Dec 2026 00:04:51 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:04:51 GMT
ENV JAVA_VERSION=29-ea+2
# Sat, 12 Dec 2026 00:04:51 GMT
RUN set -eux; 		arch="$(dpkg --print-architecture)"; 	case "$arch" in 		'amd64') 			downloadUrl='https://download.java.net/java/early_access/jdk29/2/GPL/openjdk-29-ea+2_linux-x64_bin.tar.gz'; 			downloadSha256='deda6d29f123756691f9a0a11d358eb8dc1be37c53f76431c2ea2df32a58d542'; 			;; 		'arm64') 			downloadUrl='https://download.java.net/java/early_access/jdk29/2/GPL/openjdk-29-ea+2_linux-aarch64_bin.tar.gz'; 			downloadSha256='0cbd960777f7d44b87a9313df07985953989d92d90babbeae48579109771e8bd'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget --progress=dot:giga -O openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		{ 		echo '#!/usr/bin/env bash'; 		echo 'set -Eeuo pipefail'; 		echo 'trust extract --overwrite --format=java-cacerts --filter=ca-anchors --purpose=server-auth "$JAVA_HOME/lib/security/cacerts"'; 	} > /etc/ca-certificates/update.d/docker-openjdk; 	chmod +x /etc/ca-certificates/update.d/docker-openjdk; 	/etc/ca-certificates/update.d/docker-openjdk; 		find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf; 	ldconfig; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Sat, 12 Dec 2026 00:04:51 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:7f1aa0b5c351d0542b2066749ed47608e5873bcdd1fd14f4df6f0a05cac02f8e`  
		Last Modified: Tue, 24 Nov 2026 03:40:09 GMT  
		Size: 28.1 MB (28144305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:215ddff738700021e3abd16f3d2b500d1f260ef464034bb4e5892d3d904fcfdf`  
		Last Modified: Sat, 12 Dec 2026 00:05:15 GMT  
		Size: 3.7 MB (3666903 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1b6edb41edce132514a26dee928babeef93667792b05ff235502d35b8398d1fd`  
		Last Modified: Sat, 12 Dec 2026 00:05:20 GMT  
		Size: 242.9 MB (242891845 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:29-ea-2-jdk-slim-bookworm` - unknown; unknown

```console
$ docker pull openjdk@sha256:48c62a5c20053465e69162155c21b80a635e6404c108331a5fb013eff4feac1c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.7 MB (2671083 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:061d3f76d97173e03953182fffae98746ff3eff0f3026b79da35bad27d3fb5b3`

```dockerfile
```

-	Layers:
	-	`sha256:2c6770bc8e3bd03533562ac1aad130623e80c305d2016fab9c21c23aba7aa1cf`  
		Last Modified: Sat, 12 Dec 2026 00:05:15 GMT  
		Size: 2.7 MB (2654106 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:200e5a181bc83cdfe49fabf18d71543457da082c2078526aa61dc9fa47e0995f`  
		Last Modified: Sat, 12 Dec 2026 00:05:14 GMT  
		Size: 17.0 KB (16977 bytes)  
		MIME: application/vnd.in-toto+json
