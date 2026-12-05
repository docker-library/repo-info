## `openjdk:28-ea-27-jdk-trixie`

```console
$ docker pull openjdk@sha256:2a764d6efbf7c990bd117d1d4a5309a7c04985d89999638cea7a9c1e9fd1334f
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `openjdk:28-ea-27-jdk-trixie` - linux; amd64

```console
$ docker pull openjdk@sha256:63432853f0677e18ece250a1686fac86937bc3fe7819758ff188c50be52d090c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **403.7 MB (403727988 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:98a527a429a5a50b4ef929cf07229d664d16d5cb396b5417b27bfc796ebc3667`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Tue, 24 Nov 2026 04:39:21 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates 		curl 		gnupg 		netbase 		sq 		wget 	; 	apt-get dist-clean # buildkit
# Tue, 24 Nov 2026 05:21:18 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		git 		mercurial 		openssh-client 		subversion 				procps 	; 	apt-get dist-clean # buildkit
# Fri, 04 Dec 2026 23:03:42 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		bzip2 		unzip 		xz-utils 				binutils 				fontconfig libfreetype6 				ca-certificates p11-kit 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 04 Dec 2026 23:03:53 GMT
ENV JAVA_HOME=/usr/local/openjdk-28
# Fri, 04 Dec 2026 23:03:53 GMT
ENV PATH=/usr/local/openjdk-28/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 04 Dec 2026 23:03:53 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 23:03:53 GMT
ENV JAVA_VERSION=28-ea+27
# Fri, 04 Dec 2026 23:03:53 GMT
RUN set -eux; 		arch="$(dpkg --print-architecture)"; 	case "$arch" in 		'amd64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/27/GPL/openjdk-28-ea+27_linux-x64_bin.tar.gz'; 			downloadSha256='f3b49503e055cc9607ea0204ddf822a0f83a3c552b253c0bb2250d42239217c3'; 			;; 		'arm64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/27/GPL/openjdk-28-ea+27_linux-aarch64_bin.tar.gz'; 			downloadSha256='62a878d0bebddab0c58ccc1f37971b39668e628651ca39b62b844655ff450eb2'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		wget --progress=dot:giga -O openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		{ 		echo '#!/usr/bin/env bash'; 		echo 'set -Eeuo pipefail'; 		echo 'trust extract --overwrite --format=java-cacerts --filter=ca-anchors --purpose=server-auth "$JAVA_HOME/lib/security/cacerts"'; 	} > /etc/ca-certificates/update.d/docker-openjdk; 	chmod +x /etc/ca-certificates/update.d/docker-openjdk; 	/etc/ca-certificates/update.d/docker-openjdk; 		find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf; 	ldconfig; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Fri, 04 Dec 2026 23:03:53 GMT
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
	-	`sha256:e7d3fc306f0edae4b09e23d5196684edc7f80458fcc02e3e1c61210ebc3327bb`  
		Last Modified: Fri, 04 Dec 2026 23:04:19 GMT  
		Size: 16.1 MB (16068815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6d129ca2b14e8f868c19126a12bb97cce1ab5c04cd5168917a183bd8ab9d6878`  
		Last Modified: Fri, 04 Dec 2026 23:04:23 GMT  
		Size: 244.8 MB (244780275 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:28-ea-27-jdk-trixie` - unknown; unknown

```console
$ docker pull openjdk@sha256:39d506019317798e80477c1b9c8ba4c0466dbc2682e559708f2286c235fd3118
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.5 MB (8536476 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:855a0a8de5ff2ccf57744cefe97563b04a1a019a6cd4e25e7547b402888dd994`

```dockerfile
```

-	Layers:
	-	`sha256:a1fbeecfe29b1da60a75f0ba4b07de051ced8268f83a1704fd6aca8b589f3c3c`  
		Last Modified: Fri, 04 Dec 2026 23:04:19 GMT  
		Size: 8.5 MB (8518563 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:232eeff395d0e51eddbe0337f853c3e0d742c604ca435eb699c50a3bf82ac3f7`  
		Last Modified: Fri, 04 Dec 2026 23:04:18 GMT  
		Size: 17.9 KB (17913 bytes)  
		MIME: application/vnd.in-toto+json
