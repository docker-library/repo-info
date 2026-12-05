## `openjdk:28-ea-27-jdk-slim-trixie`

```console
$ docker pull openjdk@sha256:f659002cb40792ac731c7385d9013247f4afd622ed25df28836810ed3c095edb
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `openjdk:28-ea-27-jdk-slim-trixie` - linux; amd64

```console
$ docker pull openjdk@sha256:b4c7cf14954fe77463a70420a96b3c27c1d42b57065e2b498208f201c184fda9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **280.0 MB (280015625 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bad4d8b39bee7a27957a09e97beb333d041a0dec95c10b39124119965ac1ac9f`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Fri, 04 Dec 2026 23:03:50 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates p11-kit 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 04 Dec 2026 23:04:04 GMT
ENV JAVA_HOME=/usr/local/openjdk-28
# Fri, 04 Dec 2026 23:04:04 GMT
ENV PATH=/usr/local/openjdk-28/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 04 Dec 2026 23:04:04 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 23:04:04 GMT
ENV JAVA_VERSION=28-ea+27
# Fri, 04 Dec 2026 23:04:04 GMT
RUN set -eux; 		arch="$(dpkg --print-architecture)"; 	case "$arch" in 		'amd64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/27/GPL/openjdk-28-ea+27_linux-x64_bin.tar.gz'; 			downloadSha256='f3b49503e055cc9607ea0204ddf822a0f83a3c552b253c0bb2250d42239217c3'; 			;; 		'arm64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/27/GPL/openjdk-28-ea+27_linux-aarch64_bin.tar.gz'; 			downloadSha256='62a878d0bebddab0c58ccc1f37971b39668e628651ca39b62b844655ff450eb2'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget --progress=dot:giga -O openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		{ 		echo '#!/usr/bin/env bash'; 		echo 'set -Eeuo pipefail'; 		echo 'trust extract --overwrite --format=java-cacerts --filter=ca-anchors --purpose=server-auth "$JAVA_HOME/lib/security/cacerts"'; 	} > /etc/ca-certificates/update.d/docker-openjdk; 	chmod +x /etc/ca-certificates/update.d/docker-openjdk; 	/etc/ca-certificates/update.d/docker-openjdk; 		find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf; 	ldconfig; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Fri, 04 Dec 2026 23:04:04 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:744ff7a8956f65253a2e2189e017e696d22189b44ffc5f7ee674aa3efcc52eec`  
		Last Modified: Fri, 04 Dec 2026 23:04:24 GMT  
		Size: 5.3 MB (5345820 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:90fad4cc8a3d04564bcbb1fc74a0f42175d0426e2b610ec9a6583b8dc51c02b3`  
		Last Modified: Fri, 04 Dec 2026 23:04:28 GMT  
		Size: 244.8 MB (244827623 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:28-ea-27-jdk-slim-trixie` - unknown; unknown

```console
$ docker pull openjdk@sha256:119120a01369a0ad3d3cc70f234b4fd3df2d9ac4083cf0ad36e73432459c7c39
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2302424 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:986878e70804a998daae0f341e3319650267986ee0cb63877aff526639036d92`

```dockerfile
```

-	Layers:
	-	`sha256:27db222c5feb935551771a03097a430043a1203c194809b1089cf5d18f200e8f`  
		Last Modified: Fri, 04 Dec 2026 23:04:24 GMT  
		Size: 2.3 MB (2284315 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:298c8974f4fdb88359caab136686b48cdc82d98706af642cb4c133c96853d567`  
		Last Modified: Fri, 04 Dec 2026 23:04:23 GMT  
		Size: 18.1 KB (18109 bytes)  
		MIME: application/vnd.in-toto+json

### `openjdk:28-ea-27-jdk-slim-trixie` - linux; arm64 variant v8

```console
$ docker pull openjdk@sha256:dd4e664a30d6930b044d0b76f2ca2bbd1100213b429f9e34aa5bd170860a3e03
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **278.7 MB (278688376 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:62ed936c25f7713885de62c2aa4572e1a63eb00e1680bdc41b2bb5bdc857aadc`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Fri, 04 Dec 2026 23:24:28 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates p11-kit 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 04 Dec 2026 23:24:44 GMT
ENV JAVA_HOME=/usr/local/openjdk-28
# Fri, 04 Dec 2026 23:24:44 GMT
ENV PATH=/usr/local/openjdk-28/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 04 Dec 2026 23:24:44 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 23:24:44 GMT
ENV JAVA_VERSION=28-ea+27
# Fri, 04 Dec 2026 23:24:44 GMT
RUN set -eux; 		arch="$(dpkg --print-architecture)"; 	case "$arch" in 		'amd64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/27/GPL/openjdk-28-ea+27_linux-x64_bin.tar.gz'; 			downloadSha256='f3b49503e055cc9607ea0204ddf822a0f83a3c552b253c0bb2250d42239217c3'; 			;; 		'arm64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/27/GPL/openjdk-28-ea+27_linux-aarch64_bin.tar.gz'; 			downloadSha256='62a878d0bebddab0c58ccc1f37971b39668e628651ca39b62b844655ff450eb2'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget --progress=dot:giga -O openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		{ 		echo '#!/usr/bin/env bash'; 		echo 'set -Eeuo pipefail'; 		echo 'trust extract --overwrite --format=java-cacerts --filter=ca-anchors --purpose=server-auth "$JAVA_HOME/lib/security/cacerts"'; 	} > /etc/ca-certificates/update.d/docker-openjdk; 	chmod +x /etc/ca-certificates/update.d/docker-openjdk; 	/etc/ca-certificates/update.d/docker-openjdk; 		find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf; 	ldconfig; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Fri, 04 Dec 2026 23:24:44 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6f73e03c5a5731dd31a93081dbaa8d4441bf6bf7e988ca2a7a986188d03a38b6`  
		Last Modified: Fri, 04 Dec 2026 23:25:07 GMT  
		Size: 5.7 MB (5653040 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c4a1ce559c3f5f93d0f8b704e26266fb80592a98deb659bc892afe0f8d3c54f2`  
		Last Modified: Fri, 04 Dec 2026 23:25:12 GMT  
		Size: 242.8 MB (242837302 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:28-ea-27-jdk-slim-trixie` - unknown; unknown

```console
$ docker pull openjdk@sha256:8b9776c87214152ec464fc7315a8a6c6dc91cb85e8f2479fd80c670d5faf4112
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2302268 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:18bf629b926fa8a1aef399c3b059eda56faac3cbd9d516a0234b8160b6fd5798`

```dockerfile
```

-	Layers:
	-	`sha256:052c96526bd4694a34721d7e03e6d8f4e007982d9e07763291c419b75158a5a5`  
		Last Modified: Fri, 04 Dec 2026 23:25:07 GMT  
		Size: 2.3 MB (2283993 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:39ee4c45bd1bde45c57e243878a7c36d756c6e3b8bdaa5657d3d000da098770f`  
		Last Modified: Fri, 04 Dec 2026 23:25:07 GMT  
		Size: 18.3 KB (18275 bytes)  
		MIME: application/vnd.in-toto+json
