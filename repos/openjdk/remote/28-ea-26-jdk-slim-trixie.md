## `openjdk:28-ea-26-jdk-slim-trixie`

```console
$ docker pull openjdk@sha256:40f5b1d313e00da10001fc2a0d3250b75928aa75c4306901149b606debaf3433
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `openjdk:28-ea-26-jdk-slim-trixie` - linux; amd64

```console
$ docker pull openjdk@sha256:44dd292a5852ca8ff69edaf6cd67b11d976912b903b0aafec95d1a0e8c984eb1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **277.0 MB (277008083 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dd0ed1ace06033b80d16e1b984ec6b1fda0895f32220c2e3dda42a36cc575149`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Mon, 30 Nov 2026 22:35:13 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates p11-kit 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 30 Nov 2026 22:35:30 GMT
ENV JAVA_HOME=/usr/local/openjdk-28
# Mon, 30 Nov 2026 22:35:30 GMT
ENV PATH=/usr/local/openjdk-28/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 22:35:30 GMT
ENV LANG=C.UTF-8
# Mon, 30 Nov 2026 22:35:30 GMT
ENV JAVA_VERSION=28-ea+26
# Mon, 30 Nov 2026 22:35:30 GMT
RUN set -eux; 		arch="$(dpkg --print-architecture)"; 	case "$arch" in 		'amd64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/26/GPL/openjdk-28-ea+26_linux-x64_bin.tar.gz'; 			downloadSha256='6f8e6ab917f233ae3a880a6b6cb8a68489fcbce4778f322682b590871304147d'; 			;; 		'arm64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/26/GPL/openjdk-28-ea+26_linux-aarch64_bin.tar.gz'; 			downloadSha256='fa7e3ae733d48156fb94880a17731b3799b845961f371da75817b2a9d42ad63a'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget --progress=dot:giga -O openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		{ 		echo '#!/usr/bin/env bash'; 		echo 'set -Eeuo pipefail'; 		echo 'trust extract --overwrite --format=java-cacerts --filter=ca-anchors --purpose=server-auth "$JAVA_HOME/lib/security/cacerts"'; 	} > /etc/ca-certificates/update.d/docker-openjdk; 	chmod +x /etc/ca-certificates/update.d/docker-openjdk; 	/etc/ca-certificates/update.d/docker-openjdk; 		find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf; 	ldconfig; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Mon, 30 Nov 2026 22:35:30 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:78f3d8f556b30d3a7cd1611ecfbe774ad0c51051e80c5d8f35f0405e0aa88d76`  
		Last Modified: Mon, 30 Nov 2026 22:35:51 GMT  
		Size: 2.4 MB (2368573 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dfb646880c5338033a9505f9effd8539a718f2777f3fc755d305e57ee203261b`  
		Last Modified: Mon, 30 Nov 2026 22:35:56 GMT  
		Size: 244.8 MB (244797328 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:28-ea-26-jdk-slim-trixie` - unknown; unknown

```console
$ docker pull openjdk@sha256:dfaa46d041c9ce9a75b89295f3c3b04ef4fa873e6c29b850dbdb87d0fad47787
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2302418 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ef633456e4e7f82d073e99f6db39c05d014ea810ab7935e2a0f4751f8911f197`

```dockerfile
```

-	Layers:
	-	`sha256:3e296e3e2122ba152bd7c1cc9c6c41557ff6d63ed597dfbec7e1405014b5daba`  
		Last Modified: Mon, 30 Nov 2026 22:35:51 GMT  
		Size: 2.3 MB (2284309 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:73f3c7e16ae7d7020f038d5fadd9a77e12ca18ebf924796611808fa962f50b0c`  
		Last Modified: Mon, 30 Nov 2026 22:35:51 GMT  
		Size: 18.1 KB (18109 bytes)  
		MIME: application/vnd.in-toto+json

### `openjdk:28-ea-26-jdk-slim-trixie` - linux; arm64 variant v8

```console
$ docker pull openjdk@sha256:620ad6e59cd67b254b924f8faa233900a56f19a738a56715264cecb1eabd934d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **275.3 MB (275301669 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:492f477c5aeaee58fbf69f59a1cdcf423ed9472f459eeb5ad901c11153f07086`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Mon, 30 Nov 2026 22:35:06 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates p11-kit 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Mon, 30 Nov 2026 22:35:23 GMT
ENV JAVA_HOME=/usr/local/openjdk-28
# Mon, 30 Nov 2026 22:35:23 GMT
ENV PATH=/usr/local/openjdk-28/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 22:35:23 GMT
ENV LANG=C.UTF-8
# Mon, 30 Nov 2026 22:35:23 GMT
ENV JAVA_VERSION=28-ea+26
# Mon, 30 Nov 2026 22:35:23 GMT
RUN set -eux; 		arch="$(dpkg --print-architecture)"; 	case "$arch" in 		'amd64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/26/GPL/openjdk-28-ea+26_linux-x64_bin.tar.gz'; 			downloadSha256='6f8e6ab917f233ae3a880a6b6cb8a68489fcbce4778f322682b590871304147d'; 			;; 		'arm64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/26/GPL/openjdk-28-ea+26_linux-aarch64_bin.tar.gz'; 			downloadSha256='fa7e3ae733d48156fb94880a17731b3799b845961f371da75817b2a9d42ad63a'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget --progress=dot:giga -O openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		{ 		echo '#!/usr/bin/env bash'; 		echo 'set -Eeuo pipefail'; 		echo 'trust extract --overwrite --format=java-cacerts --filter=ca-anchors --purpose=server-auth "$JAVA_HOME/lib/security/cacerts"'; 	} > /etc/ca-certificates/update.d/docker-openjdk; 	chmod +x /etc/ca-certificates/update.d/docker-openjdk; 	/etc/ca-certificates/update.d/docker-openjdk; 		find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf; 	ldconfig; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Mon, 30 Nov 2026 22:35:23 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:28129c74d5d84e2ddf38bc735214e9320c58fa9a7516b0ebb2bd70f4ed2b3a2c`  
		Last Modified: Mon, 30 Nov 2026 22:35:46 GMT  
		Size: 2.3 MB (2312385 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f80d0fc4c0f649a71d058211cc25cc9022677ce71f00f511bce1beefc97a6931`  
		Last Modified: Mon, 30 Nov 2026 22:35:51 GMT  
		Size: 242.8 MB (242791250 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:28-ea-26-jdk-slim-trixie` - unknown; unknown

```console
$ docker pull openjdk@sha256:68b8a931bbd22d65da000ea47408c58bbd926742fc3fc8fe118acf8d7f37cc72
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2302263 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c522796c35151034ae9be0fef38e4fb49a15c56eab8769dcc9a4b1e030927074`

```dockerfile
```

-	Layers:
	-	`sha256:52b1014dbd75862221e694ef463d28ee33b3df5848ac8211b22c800dccf5e33a`  
		Last Modified: Mon, 30 Nov 2026 22:35:46 GMT  
		Size: 2.3 MB (2283987 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a178d9f3f27198fa9e0dd58f1bc43c2796524f522525a3e0daad9830a385f3da`  
		Last Modified: Mon, 30 Nov 2026 22:35:46 GMT  
		Size: 18.3 KB (18276 bytes)  
		MIME: application/vnd.in-toto+json
