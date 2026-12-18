## `openjdk:29-ea-3-jdk-oraclelinux10`

```console
$ docker pull openjdk@sha256:dc4f04d69899ef009e0e5ceeea5db4797e8986ea650c78ab36fb4161fc460269
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `openjdk:29-ea-3-jdk-oraclelinux10` - linux; amd64

```console
$ docker pull openjdk@sha256:0101968a0ef524ac77e77fde621b2db4eb06cc53cc2b4e7a24f05f7229ef291c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **322.2 MB (322172198 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d4c31b465b7dd151da3b97ac6cf9101b08d81d22fe3e293319936be561db5193`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 14 Dec 2026 21:42:30 GMT
ADD oraclelinux-10-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:42:30 GMT
CMD ["/bin/bash"]
# Fri, 18 Dec 2026 22:31:20 GMT
RUN set -eux; 	microdnf install 		gzip 		tar 				binutils 		freetype fontconfig 		dejavu-sans-fonts 	; 	microdnf clean all # buildkit
# Fri, 18 Dec 2026 22:31:36 GMT
ENV JAVA_HOME=/usr/java/openjdk-29
# Fri, 18 Dec 2026 22:31:36 GMT
ENV PATH=/usr/java/openjdk-29/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 18 Dec 2026 22:31:36 GMT
ENV LANG=C.UTF-8
# Fri, 18 Dec 2026 22:31:36 GMT
ENV JAVA_VERSION=29-ea+3
# Fri, 18 Dec 2026 22:31:36 GMT
RUN set -eux; 		arch="$(rpm --query --queryformat='%{ARCH}' rpm)"; 	case "$arch" in 		'x86_64') 			downloadUrl='https://download.java.net/java/early_access/jdk29/3/GPL/openjdk-29-ea+3_linux-x64_bin.tar.gz'; 			downloadSha256='f6fd82cbe1d1a6eed3ffe0ce3db39fea1446e5f1ff74ea74e996b54e8aea7e4a'; 			;; 		'aarch64') 			downloadUrl='https://download.java.net/java/early_access/jdk29/3/GPL/openjdk-29-ea+3_linux-aarch64_bin.tar.gz'; 			downloadSha256='dc276d15e278d8fb02193d8430ca823edfcfcde70c33ab98098c382bf4d9bac6'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		curl -fL -o openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		rm -rf "$JAVA_HOME/lib/security/cacerts"; 	ln -sT /etc/pki/ca-trust/extracted/java/cacerts "$JAVA_HOME/lib/security/cacerts"; 		ln -sfT "$JAVA_HOME" /usr/java/default; 	ln -sfT "$JAVA_HOME" /usr/java/latest; 	for bin in "$JAVA_HOME/bin/"*; do 		base="$(basename "$bin")"; 		[ ! -e "/usr/bin/$base" ]; 		alternatives --install "/usr/bin/$base" "$base" "$bin" 20000; 	done; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Fri, 18 Dec 2026 22:31:36 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:0bd7b6466723e6a788be5c59fbd0a8c6559c0ce577b80ade61c8d245e3b2553f`  
		Last Modified: Mon, 14 Dec 2026 21:42:41 GMT  
		Size: 37.7 MB (37670539 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bf63f9f720df3feb83187e53e717538f97bb32de801e4a933b25825096a2b219`  
		Last Modified: Fri, 18 Dec 2026 22:32:28 GMT  
		Size: 39.7 MB (39730060 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:05973bde8816158e3560a529b631f7a6346c9d56824fb8d0ed6776e88920e65c`  
		Last Modified: Fri, 18 Dec 2026 22:32:32 GMT  
		Size: 244.8 MB (244771599 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:29-ea-3-jdk-oraclelinux10` - unknown; unknown

```console
$ docker pull openjdk@sha256:9ed7c1ac1f34dbfff84d90ff4ade291183b1873eb3b10b38428ac2f02d97da0b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2432500 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1513a94a4e1bd0ad749b0dfba043e89e2cc7d8fb41b14a9808cc7ebcbd8569bd`

```dockerfile
```

-	Layers:
	-	`sha256:c0f468d974115bfd00e548d89794799c0cf4004404b88e21f7fb1cefac36e063`  
		Last Modified: Fri, 18 Dec 2026 22:32:27 GMT  
		Size: 2.4 MB (2414063 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:94417c6eb15491b1abab9a0e33c1bea1bebea80b5b1e8a18b6b0ecc9f613fa00`  
		Last Modified: Fri, 18 Dec 2026 22:32:26 GMT  
		Size: 18.4 KB (18437 bytes)  
		MIME: application/vnd.in-toto+json

### `openjdk:29-ea-3-jdk-oraclelinux10` - linux; arm64 variant v8

```console
$ docker pull openjdk@sha256:42776bf9094f0611d8a2241ce39b0a2aef19fb869a5b7d26eff306515d4265fa
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **318.7 MB (318681321 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cb20934df6260dc6b25600d1efd9a0a6b5aa9f14b10a3f5d985020e36b194519`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 14 Dec 2026 21:37:46 GMT
ADD oraclelinux-10-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:37:46 GMT
CMD ["/bin/bash"]
# Fri, 18 Dec 2026 22:31:09 GMT
RUN set -eux; 	microdnf install 		gzip 		tar 				binutils 		freetype fontconfig 		dejavu-sans-fonts 	; 	microdnf clean all # buildkit
# Fri, 18 Dec 2026 22:31:28 GMT
ENV JAVA_HOME=/usr/java/openjdk-29
# Fri, 18 Dec 2026 22:31:28 GMT
ENV PATH=/usr/java/openjdk-29/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 18 Dec 2026 22:31:28 GMT
ENV LANG=C.UTF-8
# Fri, 18 Dec 2026 22:31:28 GMT
ENV JAVA_VERSION=29-ea+3
# Fri, 18 Dec 2026 22:31:28 GMT
RUN set -eux; 		arch="$(rpm --query --queryformat='%{ARCH}' rpm)"; 	case "$arch" in 		'x86_64') 			downloadUrl='https://download.java.net/java/early_access/jdk29/3/GPL/openjdk-29-ea+3_linux-x64_bin.tar.gz'; 			downloadSha256='f6fd82cbe1d1a6eed3ffe0ce3db39fea1446e5f1ff74ea74e996b54e8aea7e4a'; 			;; 		'aarch64') 			downloadUrl='https://download.java.net/java/early_access/jdk29/3/GPL/openjdk-29-ea+3_linux-aarch64_bin.tar.gz'; 			downloadSha256='dc276d15e278d8fb02193d8430ca823edfcfcde70c33ab98098c382bf4d9bac6'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		curl -fL -o openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		rm -rf "$JAVA_HOME/lib/security/cacerts"; 	ln -sT /etc/pki/ca-trust/extracted/java/cacerts "$JAVA_HOME/lib/security/cacerts"; 		ln -sfT "$JAVA_HOME" /usr/java/default; 	ln -sfT "$JAVA_HOME" /usr/java/latest; 	for bin in "$JAVA_HOME/bin/"*; do 		base="$(basename "$bin")"; 		[ ! -e "/usr/bin/$base" ]; 		alternatives --install "/usr/bin/$base" "$base" "$bin" 20000; 	done; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Fri, 18 Dec 2026 22:31:28 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:9bc4e977147c937f2dade90238abaa95c7eb9dc4003f7c5bdace1243d9fe6d1c`  
		Last Modified: Mon, 14 Dec 2026 21:37:56 GMT  
		Size: 36.1 MB (36132588 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5e9b752bf63d0b7e657fd1f6e136033def2c4f07d121db66a04f2e91602268b4`  
		Last Modified: Fri, 18 Dec 2026 22:32:29 GMT  
		Size: 39.8 MB (39794088 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ebef6552e3405fbe6e5bac34b3eefa3bee7175bb97c758346fb90fc6fe57cb99`  
		Last Modified: Fri, 18 Dec 2026 22:32:33 GMT  
		Size: 242.8 MB (242754645 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:29-ea-3-jdk-oraclelinux10` - unknown; unknown

```console
$ docker pull openjdk@sha256:795a7b017f91117ebf65312854217c923636de7a8aba753db22cdc517e2d6ccc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2432244 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ec65dc11a696bf4f2c62be17964a55efb63dfc9434e44bbd18bb02829875ccad`

```dockerfile
```

-	Layers:
	-	`sha256:dd7c58d27b704623521c48012c877e50338be16f59e1718c32aa2365b16577c5`  
		Last Modified: Fri, 18 Dec 2026 22:32:27 GMT  
		Size: 2.4 MB (2413591 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c815a39674a9fef407976cd3e0542a6f7cc3f40da85c16734d10098b4e23724e`  
		Last Modified: Fri, 18 Dec 2026 22:32:27 GMT  
		Size: 18.7 KB (18653 bytes)  
		MIME: application/vnd.in-toto+json
