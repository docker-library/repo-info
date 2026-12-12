## `openjdk:28-ea-28-jdk-oraclelinux10`

```console
$ docker pull openjdk@sha256:d3715981a84fb3054bb1d8d95a008949f82a765123e4846ee85236e68c489518
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `openjdk:28-ea-28-jdk-oraclelinux10` - linux; amd64

```console
$ docker pull openjdk@sha256:81856c2288320935a9821f0a07f6fadebb37bee2f9842feb5a067e7b10df8132
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **322.0 MB (322037521 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:07e2f765fab78801762f007704117f8fa590f04dfbca9c9e18f7c5c4a4d765f3`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 07 Dec 2026 22:31:43 GMT
ADD oraclelinux-10-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:31:43 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:01:15 GMT
RUN set -eux; 	microdnf install 		gzip 		tar 				binutils 		freetype fontconfig 		dejavu-sans-fonts 	; 	microdnf clean all # buildkit
# Sat, 12 Dec 2026 00:01:27 GMT
ENV JAVA_HOME=/usr/java/openjdk-28
# Sat, 12 Dec 2026 00:01:27 GMT
ENV PATH=/usr/java/openjdk-28/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 12 Dec 2026 00:01:27 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:01:27 GMT
ENV JAVA_VERSION=28-ea+28
# Sat, 12 Dec 2026 00:01:27 GMT
RUN set -eux; 		arch="$(rpm --query --queryformat='%{ARCH}' rpm)"; 	case "$arch" in 		'x86_64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/28/GPL/openjdk-28-ea+28_linux-x64_bin.tar.gz'; 			downloadSha256='f5a9ad11616217b0a5da48437b330a613c7cae7b263365fc48ae068feedd7133'; 			;; 		'aarch64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/28/GPL/openjdk-28-ea+28_linux-aarch64_bin.tar.gz'; 			downloadSha256='ac20666c381e279e96f533339329624d7b342dd8ff78c3c8222a3572bb6982bc'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		curl -fL -o openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		rm -rf "$JAVA_HOME/lib/security/cacerts"; 	ln -sT /etc/pki/ca-trust/extracted/java/cacerts "$JAVA_HOME/lib/security/cacerts"; 		ln -sfT "$JAVA_HOME" /usr/java/default; 	ln -sfT "$JAVA_HOME" /usr/java/latest; 	for bin in "$JAVA_HOME/bin/"*; do 		base="$(basename "$bin")"; 		[ ! -e "/usr/bin/$base" ]; 		alternatives --install "/usr/bin/$base" "$base" "$bin" 20000; 	done; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Sat, 12 Dec 2026 00:01:27 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:a3000518ba694aa5a5dd10964f2053ac1c4244d9a3808a377d87c905d4170443`  
		Last Modified: Mon, 07 Dec 2026 22:31:54 GMT  
		Size: 37.7 MB (37655861 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:06811155e7f97220591c5360243d1018139fdae7cfcaaa031bf9e0472b4b0598`  
		Last Modified: Sat, 12 Dec 2026 00:01:53 GMT  
		Size: 39.7 MB (39717415 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9b4e60be46405d3bc9aaa264ba92b5d5b31da18edd08f25c5851b543ae338e7d`  
		Last Modified: Sat, 12 Dec 2026 00:01:57 GMT  
		Size: 244.7 MB (244664245 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:28-ea-28-jdk-oraclelinux10` - unknown; unknown

```console
$ docker pull openjdk@sha256:34cf340644289753af0ae0490764e94cda3dd4678f1101785402d53c6ee1334f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2397156 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c44ea9faf4be5bb6725d10640fb705f569af470add77462487e1730cf12988db`

```dockerfile
```

-	Layers:
	-	`sha256:dda19d00ff8fea85d86d91dc4725f9a77cdfdddfc35632f33523a8eee29847dd`  
		Last Modified: Sat, 12 Dec 2026 00:01:51 GMT  
		Size: 2.4 MB (2378692 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a8dfc0cab3601d5bf695c0784743084abb78bce3812cf3fabaeb03fc6e3776fe`  
		Last Modified: Sat, 12 Dec 2026 00:01:51 GMT  
		Size: 18.5 KB (18464 bytes)  
		MIME: application/vnd.in-toto+json

### `openjdk:28-ea-28-jdk-oraclelinux10` - linux; arm64 variant v8

```console
$ docker pull openjdk@sha256:b20bde032a0c906eea0100fd353d622ad58b3fe0592bb2066d748faa34211257
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **318.6 MB (318583872 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6a97c5bbce0e9ceff3dd344237e569356f54f4f322b6301a715b222c8db35385`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 07 Dec 2026 22:31:43 GMT
ADD oraclelinux-10-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:31:43 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:02:08 GMT
RUN set -eux; 	microdnf install 		gzip 		tar 				binutils 		freetype fontconfig 		dejavu-sans-fonts 	; 	microdnf clean all # buildkit
# Sat, 12 Dec 2026 00:02:23 GMT
ENV JAVA_HOME=/usr/java/openjdk-28
# Sat, 12 Dec 2026 00:02:23 GMT
ENV PATH=/usr/java/openjdk-28/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 12 Dec 2026 00:02:23 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:02:23 GMT
ENV JAVA_VERSION=28-ea+28
# Sat, 12 Dec 2026 00:02:23 GMT
RUN set -eux; 		arch="$(rpm --query --queryformat='%{ARCH}' rpm)"; 	case "$arch" in 		'x86_64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/28/GPL/openjdk-28-ea+28_linux-x64_bin.tar.gz'; 			downloadSha256='f5a9ad11616217b0a5da48437b330a613c7cae7b263365fc48ae068feedd7133'; 			;; 		'aarch64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/28/GPL/openjdk-28-ea+28_linux-aarch64_bin.tar.gz'; 			downloadSha256='ac20666c381e279e96f533339329624d7b342dd8ff78c3c8222a3572bb6982bc'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		curl -fL -o openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		rm -rf "$JAVA_HOME/lib/security/cacerts"; 	ln -sT /etc/pki/ca-trust/extracted/java/cacerts "$JAVA_HOME/lib/security/cacerts"; 		ln -sfT "$JAVA_HOME" /usr/java/default; 	ln -sfT "$JAVA_HOME" /usr/java/latest; 	for bin in "$JAVA_HOME/bin/"*; do 		base="$(basename "$bin")"; 		[ ! -e "/usr/bin/$base" ]; 		alternatives --install "/usr/bin/$base" "$base" "$bin" 20000; 	done; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Sat, 12 Dec 2026 00:02:23 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:0fc40bff4febcf3d135912e6e4db95422822b4c708d07626eaf9b00e242afbe9`  
		Last Modified: Mon, 07 Dec 2026 22:31:53 GMT  
		Size: 36.1 MB (36123408 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:29bb97f2757c18a68a0aa98d90d42bd50bb3a613b63aa2dd221df71004d13245`  
		Last Modified: Sat, 12 Dec 2026 00:02:51 GMT  
		Size: 39.8 MB (39766829 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5726b12dd4546f6679abbdd299b638096780b264184600e6ee6c43f05e2a1f36`  
		Last Modified: Sat, 12 Dec 2026 00:02:56 GMT  
		Size: 242.7 MB (242693635 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:28-ea-28-jdk-oraclelinux10` - unknown; unknown

```console
$ docker pull openjdk@sha256:9f6e31f86fa048f4da20b667ee652d9bb04107a6c4c5a5a3967c5b7160a7e2d2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2396898 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:139c1c7d409aedddd15b08275fc91e9a5a157ea5526775f246e6217b06f7e4d7`

```dockerfile
```

-	Layers:
	-	`sha256:cbb86a4819a32e53bd51a3181a588d5d2d70fae5f9e0000e40dae92189131769`  
		Last Modified: Sat, 12 Dec 2026 00:02:49 GMT  
		Size: 2.4 MB (2378220 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6003ca356a257aec501c180162c0528663c03d6a560dc44069af5baa1545cf07`  
		Last Modified: Sat, 12 Dec 2026 00:02:48 GMT  
		Size: 18.7 KB (18678 bytes)  
		MIME: application/vnd.in-toto+json
