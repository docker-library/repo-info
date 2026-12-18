## `openjdk:29-ea-3-jdk-slim-bookworm`

```console
$ docker pull openjdk@sha256:6f5161a80a57003cbc2f3f36c18824471ac239baf474ae72fd31f45d341f9a86
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `openjdk:29-ea-3-jdk-slim-bookworm` - linux; amd64

```console
$ docker pull openjdk@sha256:90b25f40b9e17fd7d5670312c5d88352ad2a5b59b0b98ed98d1316244cf51098
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **277.0 MB (277033078 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:905b7e652c70a0727d6b8e199e1e6126d45997ff8a2c0dfe405c2957caede75e`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Fri, 18 Dec 2026 22:31:54 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates p11-kit 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 18 Dec 2026 22:32:09 GMT
ENV JAVA_HOME=/usr/local/openjdk-29
# Fri, 18 Dec 2026 22:32:09 GMT
ENV PATH=/usr/local/openjdk-29/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 18 Dec 2026 22:32:09 GMT
ENV LANG=C.UTF-8
# Fri, 18 Dec 2026 22:32:09 GMT
ENV JAVA_VERSION=29-ea+3
# Fri, 18 Dec 2026 22:32:09 GMT
RUN set -eux; 		arch="$(dpkg --print-architecture)"; 	case "$arch" in 		'amd64') 			downloadUrl='https://download.java.net/java/early_access/jdk29/3/GPL/openjdk-29-ea+3_linux-x64_bin.tar.gz'; 			downloadSha256='f6fd82cbe1d1a6eed3ffe0ce3db39fea1446e5f1ff74ea74e996b54e8aea7e4a'; 			;; 		'arm64') 			downloadUrl='https://download.java.net/java/early_access/jdk29/3/GPL/openjdk-29-ea+3_linux-aarch64_bin.tar.gz'; 			downloadSha256='dc276d15e278d8fb02193d8430ca823edfcfcde70c33ab98098c382bf4d9bac6'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget --progress=dot:giga -O openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		{ 		echo '#!/usr/bin/env bash'; 		echo 'set -Eeuo pipefail'; 		echo 'trust extract --overwrite --format=java-cacerts --filter=ca-anchors --purpose=server-auth "$JAVA_HOME/lib/security/cacerts"'; 	} > /etc/ca-certificates/update.d/docker-openjdk; 	chmod +x /etc/ca-certificates/update.d/docker-openjdk; 	/etc/ca-certificates/update.d/docker-openjdk; 		find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf; 	ldconfig; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Fri, 18 Dec 2026 22:32:09 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:b1dd3d113aab1041fd80cc61d9db7ffbc058f756bf46fc149a0d9aa8b85935f4`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 28.2 MB (28247960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5356dc9ebc479af5b04eddf8668fcdc383b4c039f4b5a803bbe7285d1c6abcc5`  
		Last Modified: Fri, 18 Dec 2026 22:32:55 GMT  
		Size: 3.9 MB (3852395 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2950f856908d7fca968e25153a2dfdfef9139b653d0f0b10d274fa06039ac870`  
		Last Modified: Fri, 18 Dec 2026 22:33:00 GMT  
		Size: 244.9 MB (244932723 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:29-ea-3-jdk-slim-bookworm` - unknown; unknown

```console
$ docker pull openjdk@sha256:855f4c0807e5f8e428072e069adfcc3357f476d9e69a2a2a7723fd1c3af1cbef
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.7 MB (2685256 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:066cf0d29d92edf030d15bd766f7a6db0ce614cc49b9a16ec6a0f4e4b6c3f9c3`

```dockerfile
```

-	Layers:
	-	`sha256:41a0b49776768572843aa9465a76e44687773691182e52d3caf0f3215bcaf139`  
		Last Modified: Fri, 18 Dec 2026 22:32:55 GMT  
		Size: 2.7 MB (2668398 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a06bf7710a2e650499f78fd91234b62784716b84b8c403d150e6ae639f8af3d3`  
		Last Modified: Fri, 18 Dec 2026 22:32:55 GMT  
		Size: 16.9 KB (16858 bytes)  
		MIME: application/vnd.in-toto+json

### `openjdk:29-ea-3-jdk-slim-bookworm` - linux; arm64 variant v8

```console
$ docker pull openjdk@sha256:211052bf9bc28f4ebbe63f4f72ebf3bd4d573045de19ad39a90519d6b41c8133
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **274.7 MB (274737011 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4f3645d5a178c6399795527ed99eebe22e94db962c4882b2f7ebf62ff81a5424`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Fri, 18 Dec 2026 22:31:59 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates p11-kit 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 18 Dec 2026 22:32:15 GMT
ENV JAVA_HOME=/usr/local/openjdk-29
# Fri, 18 Dec 2026 22:32:15 GMT
ENV PATH=/usr/local/openjdk-29/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 18 Dec 2026 22:32:15 GMT
ENV LANG=C.UTF-8
# Fri, 18 Dec 2026 22:32:15 GMT
ENV JAVA_VERSION=29-ea+3
# Fri, 18 Dec 2026 22:32:15 GMT
RUN set -eux; 		arch="$(dpkg --print-architecture)"; 	case "$arch" in 		'amd64') 			downloadUrl='https://download.java.net/java/early_access/jdk29/3/GPL/openjdk-29-ea+3_linux-x64_bin.tar.gz'; 			downloadSha256='f6fd82cbe1d1a6eed3ffe0ce3db39fea1446e5f1ff74ea74e996b54e8aea7e4a'; 			;; 		'arm64') 			downloadUrl='https://download.java.net/java/early_access/jdk29/3/GPL/openjdk-29-ea+3_linux-aarch64_bin.tar.gz'; 			downloadSha256='dc276d15e278d8fb02193d8430ca823edfcfcde70c33ab98098c382bf4d9bac6'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget --progress=dot:giga -O openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		{ 		echo '#!/usr/bin/env bash'; 		echo 'set -Eeuo pipefail'; 		echo 'trust extract --overwrite --format=java-cacerts --filter=ca-anchors --purpose=server-auth "$JAVA_HOME/lib/security/cacerts"'; 	} > /etc/ca-certificates/update.d/docker-openjdk; 	chmod +x /etc/ca-certificates/update.d/docker-openjdk; 	/etc/ca-certificates/update.d/docker-openjdk; 		find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf; 	ldconfig; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Fri, 18 Dec 2026 22:32:15 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:7f1aa0b5c351d0542b2066749ed47608e5873bcdd1fd14f4df6f0a05cac02f8e`  
		Last Modified: Tue, 24 Nov 2026 03:40:09 GMT  
		Size: 28.1 MB (28144305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5e0b0d10ca1d2beec3805520df8dd36d291b9f87a15c4386170616cd86582435`  
		Last Modified: Fri, 18 Dec 2026 22:33:03 GMT  
		Size: 3.7 MB (3666911 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b02b0b468a944a7f6ba86c0a0b92b6bcf36aecd552c9a58c6762145184db1f7f`  
		Last Modified: Fri, 18 Dec 2026 22:33:08 GMT  
		Size: 242.9 MB (242925795 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:29-ea-3-jdk-slim-bookworm` - unknown; unknown

```console
$ docker pull openjdk@sha256:41715121b454c689b986c885070120001b9ad83e64a802e2cd609476aad9a633
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.7 MB (2685009 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:aea6201110737f9b37ee4aebcac5db75b8c5d2342a2aa70dff15953e58920b23`

```dockerfile
```

-	Layers:
	-	`sha256:69c66ea13f7773e2fb26de98bc0012ec4d084c6bc38a4fc020104b337c7381ca`  
		Last Modified: Fri, 18 Dec 2026 22:33:03 GMT  
		Size: 2.7 MB (2668032 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b368d9a8e17f4b5c78175753f8f786d0026571fc765a2cda957055a5f50a8f8b`  
		Last Modified: Fri, 18 Dec 2026 22:33:03 GMT  
		Size: 17.0 KB (16977 bytes)  
		MIME: application/vnd.in-toto+json
