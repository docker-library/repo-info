## `openjdk:29-ea-1-jdk-slim-bookworm`

```console
$ docker pull openjdk@sha256:947847596187811e31e70d93b0d86f8a689048c82b7b984db7f1b0bff508bff3
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `openjdk:29-ea-1-jdk-slim-bookworm` - linux; amd64

```console
$ docker pull openjdk@sha256:0d5eb6b73bd78d7ec1897fcd8f80be6829849e241c6caf347737c59b9fc25222
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **277.0 MB (277023624 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:22d6d179f2cecf66b0719ad82f58d0fff4893e864dc381e229978a3e6a83c296`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'bookworm' '@1795392000'
# Tue, 08 Dec 2026 21:43:49 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates p11-kit 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 08 Dec 2026 21:44:07 GMT
ENV JAVA_HOME=/usr/local/openjdk-29
# Tue, 08 Dec 2026 21:44:07 GMT
ENV PATH=/usr/local/openjdk-29/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 21:44:07 GMT
ENV LANG=C.UTF-8
# Tue, 08 Dec 2026 21:44:07 GMT
ENV JAVA_VERSION=29-ea+1
# Tue, 08 Dec 2026 21:44:07 GMT
RUN set -eux; 		arch="$(dpkg --print-architecture)"; 	case "$arch" in 		'amd64') 			downloadUrl='https://download.java.net/java/early_access/jdk29/1/GPL/openjdk-29-ea+1_linux-x64_bin.tar.gz'; 			downloadSha256='bc1c50e428f42f0547b8d5f9d7622d6ec9090a36f46af3bebf9d60dde4e0f193'; 			;; 		'arm64') 			downloadUrl='https://download.java.net/java/early_access/jdk29/1/GPL/openjdk-29-ea+1_linux-aarch64_bin.tar.gz'; 			downloadSha256='83adba45eda7ed133ef1214d9651ab4b01ff82cc3b87f7d7d892358945baefab'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget --progress=dot:giga -O openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		{ 		echo '#!/usr/bin/env bash'; 		echo 'set -Eeuo pipefail'; 		echo 'trust extract --overwrite --format=java-cacerts --filter=ca-anchors --purpose=server-auth "$JAVA_HOME/lib/security/cacerts"'; 	} > /etc/ca-certificates/update.d/docker-openjdk; 	chmod +x /etc/ca-certificates/update.d/docker-openjdk; 	/etc/ca-certificates/update.d/docker-openjdk; 		find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf; 	ldconfig; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Tue, 08 Dec 2026 21:44:07 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:b1dd3d113aab1041fd80cc61d9db7ffbc058f756bf46fc149a0d9aa8b85935f4`  
		Last Modified: Tue, 24 Nov 2026 03:39:57 GMT  
		Size: 28.2 MB (28247960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7038c3e9feae302ea324c9e510769f81f205a5426a1016f54116cbabb2a80767`  
		Last Modified: Tue, 08 Dec 2026 21:44:30 GMT  
		Size: 3.9 MB (3852323 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dc8a463140897cb2b36bb005fe6800d18a91b898e44ee5df1a279548af80b568`  
		Last Modified: Tue, 08 Dec 2026 21:44:35 GMT  
		Size: 244.9 MB (244923341 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:29-ea-1-jdk-slim-bookworm` - unknown; unknown

```console
$ docker pull openjdk@sha256:cab5f0cebceebca0803f75a87bb55bfc8138d24d3550aa5148b17dac085ca13a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.7 MB (2671328 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:74ba4f16388fae4589a2edf007ed81cccf489525cad66446ddb79880211a7565`

```dockerfile
```

-	Layers:
	-	`sha256:73befc65840c5d92e8f25bbf2ca539d5019ca9e5523f4e936b206fa8534f0a5d`  
		Last Modified: Tue, 08 Dec 2026 21:44:30 GMT  
		Size: 2.7 MB (2654470 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b77e512c8ea7a2b399403841302b288ce7720d1fea7a56b9b29576fab197e900`  
		Last Modified: Tue, 08 Dec 2026 21:44:30 GMT  
		Size: 16.9 KB (16858 bytes)  
		MIME: application/vnd.in-toto+json

### `openjdk:29-ea-1-jdk-slim-bookworm` - linux; arm64 variant v8

```console
$ docker pull openjdk@sha256:9d8d428a811f4f6ea993ec992d9efcd535d009f8c142d3f0f5bfe79bfb1fea20
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **274.7 MB (274737888 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7555eb9a9ea4332cbec9c7c93dc757f79549b644b218860070e59d973fd212c3`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'bookworm' '@1795392000'
# Tue, 08 Dec 2026 21:45:23 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates p11-kit 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Tue, 08 Dec 2026 21:45:41 GMT
ENV JAVA_HOME=/usr/local/openjdk-29
# Tue, 08 Dec 2026 21:45:41 GMT
ENV PATH=/usr/local/openjdk-29/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 21:45:41 GMT
ENV LANG=C.UTF-8
# Tue, 08 Dec 2026 21:45:41 GMT
ENV JAVA_VERSION=29-ea+1
# Tue, 08 Dec 2026 21:45:41 GMT
RUN set -eux; 		arch="$(dpkg --print-architecture)"; 	case "$arch" in 		'amd64') 			downloadUrl='https://download.java.net/java/early_access/jdk29/1/GPL/openjdk-29-ea+1_linux-x64_bin.tar.gz'; 			downloadSha256='bc1c50e428f42f0547b8d5f9d7622d6ec9090a36f46af3bebf9d60dde4e0f193'; 			;; 		'arm64') 			downloadUrl='https://download.java.net/java/early_access/jdk29/1/GPL/openjdk-29-ea+1_linux-aarch64_bin.tar.gz'; 			downloadSha256='83adba45eda7ed133ef1214d9651ab4b01ff82cc3b87f7d7d892358945baefab'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget --progress=dot:giga -O openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		{ 		echo '#!/usr/bin/env bash'; 		echo 'set -Eeuo pipefail'; 		echo 'trust extract --overwrite --format=java-cacerts --filter=ca-anchors --purpose=server-auth "$JAVA_HOME/lib/security/cacerts"'; 	} > /etc/ca-certificates/update.d/docker-openjdk; 	chmod +x /etc/ca-certificates/update.d/docker-openjdk; 	/etc/ca-certificates/update.d/docker-openjdk; 		find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf; 	ldconfig; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Tue, 08 Dec 2026 21:45:41 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:7f1aa0b5c351d0542b2066749ed47608e5873bcdd1fd14f4df6f0a05cac02f8e`  
		Last Modified: Tue, 24 Nov 2026 03:40:09 GMT  
		Size: 28.1 MB (28144305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fcb6d4df3c7e3d1e4965dbcaf709f48e602a8775ec86092de31256b612246624`  
		Last Modified: Tue, 08 Dec 2026 21:46:04 GMT  
		Size: 3.7 MB (3666937 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:09287e8357bf7a2de2fbbfe5e3e482ce303327e77ad33f4606611f1a5e12afc8`  
		Last Modified: Tue, 08 Dec 2026 21:46:09 GMT  
		Size: 242.9 MB (242926646 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:29-ea-1-jdk-slim-bookworm` - unknown; unknown

```console
$ docker pull openjdk@sha256:8e501e6882d3b31ced0ea016a0e1ce10b533c5172fedcbb2c2eaaa8d0e87c74c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.7 MB (2671081 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f8e5b42b27508e36641ae72a7b4cb9e19a77aa0d3b158547bae37e3565922108`

```dockerfile
```

-	Layers:
	-	`sha256:b07ae208dd415ceae1ecfa7b4265277e41f8ba3c103c7f14a205065cf5698099`  
		Last Modified: Tue, 08 Dec 2026 21:46:04 GMT  
		Size: 2.7 MB (2654104 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8bca45abfa1047e8a5456d88ddc0c4f727265b91064bd07441cfc7474d5e8c1a`  
		Last Modified: Tue, 08 Dec 2026 21:46:04 GMT  
		Size: 17.0 KB (16977 bytes)  
		MIME: application/vnd.in-toto+json
