## `openjdk:29-ea-3-jdk-slim-trixie`

```console
$ docker pull openjdk@sha256:6d575c471d30080abfa0ca0fb0ceec005e95b87e308feb59af65d5105804e5b7
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `openjdk:29-ea-3-jdk-slim-trixie` - linux; amd64

```console
$ docker pull openjdk@sha256:edf31e300c38eb790fe3e9434e49cd793bbcf06c1ff0aeb030f2d38cc16a3867
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **280.1 MB (280117456 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:95e4b0c534c1824a10a6f836744b9eaa6a21943b5931f553d4d340ed7f4a15f4`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Fri, 18 Dec 2026 22:31:53 GMT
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
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0d548fa45057fcb23f7dc62ea3d0dee4f01f11d5753c24bf1315e5523c37a88a`  
		Last Modified: Fri, 18 Dec 2026 22:32:58 GMT  
		Size: 5.3 MB (5345854 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0a2cbbc76c4afa00b04aa2faf5d21c7cb131f6433b1a8b45bfd3ff52ce3a6036`  
		Last Modified: Fri, 18 Dec 2026 22:33:03 GMT  
		Size: 244.9 MB (244929420 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:29-ea-3-jdk-slim-trixie` - unknown; unknown

```console
$ docker pull openjdk@sha256:64bf40ac758ecf6a0ec10743c8cd8d1292bfc31a1155550ac61fbd663153c62d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2317634 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:eff909d3b0586183ec90fdf11a74a7ed1f21d2c6ee3a33dc733e585ed9d7eefe`

```dockerfile
```

-	Layers:
	-	`sha256:a64d8fdb9d234ef57caeb8748373c21b472492903c7702b15df4beabdb1b9042`  
		Last Modified: Fri, 18 Dec 2026 22:32:58 GMT  
		Size: 2.3 MB (2299546 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:be1a398d2b05dfb63614b044b57416415fa95bd491c2cfd03d91658754ac5965`  
		Last Modified: Fri, 18 Dec 2026 22:32:58 GMT  
		Size: 18.1 KB (18088 bytes)  
		MIME: application/vnd.in-toto+json

### `openjdk:29-ea-3-jdk-slim-trixie` - linux; arm64 variant v8

```console
$ docker pull openjdk@sha256:11d2cd9279f80d6ba46529fdf9d901fe698ce4a1e881c32e34c6be3cedc76e1b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **278.8 MB (278773936 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1cb62a57d5306fab5934c26b698a8dc5a6a4a0519e34797144c7025cdaa8c765`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Fri, 18 Dec 2026 22:31:16 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates p11-kit 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 18 Dec 2026 22:31:33 GMT
ENV JAVA_HOME=/usr/local/openjdk-29
# Fri, 18 Dec 2026 22:31:33 GMT
ENV PATH=/usr/local/openjdk-29/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 18 Dec 2026 22:31:33 GMT
ENV LANG=C.UTF-8
# Fri, 18 Dec 2026 22:31:33 GMT
ENV JAVA_VERSION=29-ea+3
# Fri, 18 Dec 2026 22:31:33 GMT
RUN set -eux; 		arch="$(dpkg --print-architecture)"; 	case "$arch" in 		'amd64') 			downloadUrl='https://download.java.net/java/early_access/jdk29/3/GPL/openjdk-29-ea+3_linux-x64_bin.tar.gz'; 			downloadSha256='f6fd82cbe1d1a6eed3ffe0ce3db39fea1446e5f1ff74ea74e996b54e8aea7e4a'; 			;; 		'arm64') 			downloadUrl='https://download.java.net/java/early_access/jdk29/3/GPL/openjdk-29-ea+3_linux-aarch64_bin.tar.gz'; 			downloadSha256='dc276d15e278d8fb02193d8430ca823edfcfcde70c33ab98098c382bf4d9bac6'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget --progress=dot:giga -O openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		{ 		echo '#!/usr/bin/env bash'; 		echo 'set -Eeuo pipefail'; 		echo 'trust extract --overwrite --format=java-cacerts --filter=ca-anchors --purpose=server-auth "$JAVA_HOME/lib/security/cacerts"'; 	} > /etc/ca-certificates/update.d/docker-openjdk; 	chmod +x /etc/ca-certificates/update.d/docker-openjdk; 	/etc/ca-certificates/update.d/docker-openjdk; 		find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf; 	ldconfig; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Fri, 18 Dec 2026 22:31:33 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1501180e21fe4bef435570d48094634f1a57b484e9a99f21bf3d087a77470f08`  
		Last Modified: Fri, 18 Dec 2026 22:32:23 GMT  
		Size: 5.7 MB (5652956 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7d8af9aba1039882cbef739515dd6362360800361e9b4b768607df592fcaa506`  
		Last Modified: Fri, 18 Dec 2026 22:32:27 GMT  
		Size: 242.9 MB (242922946 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:29-ea-3-jdk-slim-trixie` - unknown; unknown

```console
$ docker pull openjdk@sha256:96edf3b73dc571ea12cf87bfad1b4004d13736505cf93deeeb42b7cbd42220f1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2317507 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9e0664e4015f0828dfc932e076fb1bd3a2e2e5e8f47a3244c20a363923a40ea4`

```dockerfile
```

-	Layers:
	-	`sha256:62441ae6a557649fe3a9fa9dc2e300bb272314024807f012e10e6eda7e7456f4`  
		Last Modified: Fri, 18 Dec 2026 22:32:22 GMT  
		Size: 2.3 MB (2299252 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:67ad3a6894a322b74974050a507e8ee6fc792d270c9212cbf9da53456612bd9e`  
		Last Modified: Fri, 18 Dec 2026 22:32:22 GMT  
		Size: 18.3 KB (18255 bytes)  
		MIME: application/vnd.in-toto+json
