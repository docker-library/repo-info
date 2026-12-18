## `openjdk:28-ea-29-jdk-slim-trixie`

```console
$ docker pull openjdk@sha256:50500459b0413324e94ea155e201e382ed3b4e65a8c0377d4c4c317c5de9bbba
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `openjdk:28-ea-29-jdk-slim-trixie` - linux; amd64

```console
$ docker pull openjdk@sha256:2e4eca8dc6bc5835730d41099dc683f06596cec9a40ed5a81b081d211900ca49
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **280.0 MB (280041153 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:befc549a0f9239c15bbeb351c6215919155e484af738695fbe41192eae46fc7a`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'amd64' out/ 'trixie' '@1795392000'
# Fri, 18 Dec 2026 22:30:39 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates p11-kit 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 18 Dec 2026 22:30:53 GMT
ENV JAVA_HOME=/usr/local/openjdk-28
# Fri, 18 Dec 2026 22:30:53 GMT
ENV PATH=/usr/local/openjdk-28/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 18 Dec 2026 22:30:53 GMT
ENV LANG=C.UTF-8
# Fri, 18 Dec 2026 22:30:53 GMT
ENV JAVA_VERSION=28-ea+29
# Fri, 18 Dec 2026 22:30:53 GMT
RUN set -eux; 		arch="$(dpkg --print-architecture)"; 	case "$arch" in 		'amd64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/29/GPL/openjdk-28-ea+29_linux-x64_bin.tar.gz'; 			downloadSha256='d7ae4b5a940e6b4f9c52ce67dad2c41041c205e22e722353c4b9b6c5873a1dd1'; 			;; 		'arm64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/29/GPL/openjdk-28-ea+29_linux-aarch64_bin.tar.gz'; 			downloadSha256='197e4b403dcd22b27d3fd020db8e7495063793898da92f49bfaeafba1286c546'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget --progress=dot:giga -O openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		{ 		echo '#!/usr/bin/env bash'; 		echo 'set -Eeuo pipefail'; 		echo 'trust extract --overwrite --format=java-cacerts --filter=ca-anchors --purpose=server-auth "$JAVA_HOME/lib/security/cacerts"'; 	} > /etc/ca-certificates/update.d/docker-openjdk; 	chmod +x /etc/ca-certificates/update.d/docker-openjdk; 	/etc/ca-certificates/update.d/docker-openjdk; 		find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf; 	ldconfig; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Fri, 18 Dec 2026 22:30:53 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:40748add9f4f6f944f334cbfc286590d6e93f60fb06f6ee7ffa1b894080ad861`  
		Last Modified: Tue, 24 Nov 2026 03:40:27 GMT  
		Size: 29.8 MB (29842182 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:40d0a31dc8ee4d9e69ce31e729a19adee1bd0f09fd7263eea182f6162fdff810`  
		Last Modified: Fri, 18 Dec 2026 22:31:41 GMT  
		Size: 5.3 MB (5345873 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b05fdb26d33b8381fe0811a2f51c4bd139117f230ad6cbfb1e796da27f94937c`  
		Last Modified: Fri, 18 Dec 2026 22:31:46 GMT  
		Size: 244.9 MB (244853098 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:28-ea-29-jdk-slim-trixie` - unknown; unknown

```console
$ docker pull openjdk@sha256:fb6543b8d52e91e0d021b2e677b31f9b346555c9a54f4fe0a856e11608605e49
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2317667 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:01955c3884fed19e285d92683ea57fd8ece7959bbeb78ed3a6249d7f3568b624`

```dockerfile
```

-	Layers:
	-	`sha256:05825a08a9435587c70ddae30fcdf7678e83824b0e9255bf27983d427c25daf5`  
		Last Modified: Fri, 18 Dec 2026 22:31:41 GMT  
		Size: 2.3 MB (2299558 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:862edfa5db31b6478026624e36cd925667a5135e5fbb72766c2e71e961464e5c`  
		Last Modified: Fri, 18 Dec 2026 22:31:41 GMT  
		Size: 18.1 KB (18109 bytes)  
		MIME: application/vnd.in-toto+json

### `openjdk:28-ea-29-jdk-slim-trixie` - linux; arm64 variant v8

```console
$ docker pull openjdk@sha256:76835003a94eaed89d67bb32935b41212b88a416a200b7eea1defb977a8d57c9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **278.7 MB (278719174 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7d078e8db0eb69678ff518cd6b85aa8bc58bc123a3bfac362c6c6ce8b2134602`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 23 Nov 2026 00:00:00 GMT
RUN # debian.sh --arch 'arm64' out/ 'trixie' '@1795392000'
# Fri, 18 Dec 2026 22:30:34 GMT
RUN set -eux; 	apt-get update; 	apt-get install -y --no-install-recommends 		ca-certificates p11-kit 	; 	rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 18 Dec 2026 22:30:50 GMT
ENV JAVA_HOME=/usr/local/openjdk-28
# Fri, 18 Dec 2026 22:30:50 GMT
ENV PATH=/usr/local/openjdk-28/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 18 Dec 2026 22:30:50 GMT
ENV LANG=C.UTF-8
# Fri, 18 Dec 2026 22:30:50 GMT
ENV JAVA_VERSION=28-ea+29
# Fri, 18 Dec 2026 22:30:50 GMT
RUN set -eux; 		arch="$(dpkg --print-architecture)"; 	case "$arch" in 		'amd64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/29/GPL/openjdk-28-ea+29_linux-x64_bin.tar.gz'; 			downloadSha256='d7ae4b5a940e6b4f9c52ce67dad2c41041c205e22e722353c4b9b6c5873a1dd1'; 			;; 		'arm64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/29/GPL/openjdk-28-ea+29_linux-aarch64_bin.tar.gz'; 			downloadSha256='197e4b403dcd22b27d3fd020db8e7495063793898da92f49bfaeafba1286c546'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		savedAptMark="$(apt-mark showmanual)"; 	apt-get update; 	apt-get install -y --no-install-recommends 		wget 	; 	rm -rf /var/lib/apt/lists/*; 		wget --progress=dot:giga -O openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		apt-mark auto '.*' > /dev/null; 	[ -z "$savedAptMark" ] || apt-mark manual $savedAptMark > /dev/null; 	apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false; 		{ 		echo '#!/usr/bin/env bash'; 		echo 'set -Eeuo pipefail'; 		echo 'trust extract --overwrite --format=java-cacerts --filter=ca-anchors --purpose=server-auth "$JAVA_HOME/lib/security/cacerts"'; 	} > /etc/ca-certificates/update.d/docker-openjdk; 	chmod +x /etc/ca-certificates/update.d/docker-openjdk; 	/etc/ca-certificates/update.d/docker-openjdk; 		find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf; 	ldconfig; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Fri, 18 Dec 2026 22:30:50 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:48fb00926fe468d83ca04ee6775f36350d17e0f328dfcb03aadb5de0c52ae3f6`  
		Last Modified: Tue, 24 Nov 2026 03:40:29 GMT  
		Size: 30.2 MB (30198034 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f1456cd20c0f603131eb930bf7a2164907c61a94f50878f36ab8e6693250c9bf`  
		Last Modified: Fri, 18 Dec 2026 22:31:43 GMT  
		Size: 5.7 MB (5652985 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cb2bd8325c501925ee0afe65420f2e484873542e5585170417db6af971d7620f`  
		Last Modified: Fri, 18 Dec 2026 22:31:47 GMT  
		Size: 242.9 MB (242868155 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:28-ea-29-jdk-slim-trixie` - unknown; unknown

```console
$ docker pull openjdk@sha256:1743bcb5eb89e435a547d1b0e8b364e1093b43fb30b77275051c8407d7fd91d7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.3 MB (2317540 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a3a2c87d02b1fef649f398ab532943ab97aa6f2106d24b1c5bc98f0fd7e9d5f7`

```dockerfile
```

-	Layers:
	-	`sha256:50aeaeef68eaffd2f45e20707cea07308da721df8fcef24ed8ea6d14db7f5d7f`  
		Last Modified: Fri, 18 Dec 2026 22:31:42 GMT  
		Size: 2.3 MB (2299264 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:59d10b4b8c9954dac78ddc6b8a7512eaf7dace1e9e044fb307fc7e4aa2ea2a96`  
		Last Modified: Fri, 18 Dec 2026 22:31:42 GMT  
		Size: 18.3 KB (18276 bytes)  
		MIME: application/vnd.in-toto+json
