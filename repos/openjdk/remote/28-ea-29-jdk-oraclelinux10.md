## `openjdk:28-ea-29-jdk-oraclelinux10`

```console
$ docker pull openjdk@sha256:a060c87f4098ed7fcd3177e275c0bc726251406b05fa12e0e39fcce500f40017
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `openjdk:28-ea-29-jdk-oraclelinux10` - linux; amd64

```console
$ docker pull openjdk@sha256:ec8aad17e90fda4421a40ce9af0a8dee35e389ebdaf943be8f55ebd991b18f87
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **322.1 MB (322084705 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:aa54f71fd6bb388b551091adcc9f28d9d834fa0579cf0d3115944771fdf0f18c`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 14 Dec 2026 21:42:30 GMT
ADD oraclelinux-10-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:42:30 GMT
CMD ["/bin/bash"]
# Fri, 18 Dec 2026 22:30:09 GMT
RUN set -eux; 	microdnf install 		gzip 		tar 				binutils 		freetype fontconfig 		dejavu-sans-fonts 	; 	microdnf clean all # buildkit
# Fri, 18 Dec 2026 22:30:20 GMT
ENV JAVA_HOME=/usr/java/openjdk-28
# Fri, 18 Dec 2026 22:30:20 GMT
ENV PATH=/usr/java/openjdk-28/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 18 Dec 2026 22:30:20 GMT
ENV LANG=C.UTF-8
# Fri, 18 Dec 2026 22:30:20 GMT
ENV JAVA_VERSION=28-ea+29
# Fri, 18 Dec 2026 22:30:20 GMT
RUN set -eux; 		arch="$(rpm --query --queryformat='%{ARCH}' rpm)"; 	case "$arch" in 		'x86_64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/29/GPL/openjdk-28-ea+29_linux-x64_bin.tar.gz'; 			downloadSha256='d7ae4b5a940e6b4f9c52ce67dad2c41041c205e22e722353c4b9b6c5873a1dd1'; 			;; 		'aarch64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/29/GPL/openjdk-28-ea+29_linux-aarch64_bin.tar.gz'; 			downloadSha256='197e4b403dcd22b27d3fd020db8e7495063793898da92f49bfaeafba1286c546'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		curl -fL -o openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		rm -rf "$JAVA_HOME/lib/security/cacerts"; 	ln -sT /etc/pki/ca-trust/extracted/java/cacerts "$JAVA_HOME/lib/security/cacerts"; 		ln -sfT "$JAVA_HOME" /usr/java/default; 	ln -sfT "$JAVA_HOME" /usr/java/latest; 	for bin in "$JAVA_HOME/bin/"*; do 		base="$(basename "$bin")"; 		[ ! -e "/usr/bin/$base" ]; 		alternatives --install "/usr/bin/$base" "$base" "$bin" 20000; 	done; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Fri, 18 Dec 2026 22:30:20 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:0bd7b6466723e6a788be5c59fbd0a8c6559c0ce577b80ade61c8d245e3b2553f`  
		Last Modified: Mon, 14 Dec 2026 21:42:41 GMT  
		Size: 37.7 MB (37670539 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:00a3a93f92b7b971cae1c862d1a7751ac9a877287a5b1764e70747f8f58ccd68`  
		Last Modified: Fri, 18 Dec 2026 22:31:10 GMT  
		Size: 39.7 MB (39730098 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d138ffbb633a342c9a3bb71f5dd9eab704f4b3c606f6a823f9501773fcf5eee0`  
		Last Modified: Fri, 18 Dec 2026 22:31:14 GMT  
		Size: 244.7 MB (244684068 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:28-ea-29-jdk-oraclelinux10` - unknown; unknown

```console
$ docker pull openjdk@sha256:0c873de0151c69282dfb40776b64e7f3bc99847d47b46bd884f204dec7731917
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2432543 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:889200ea3961d2c8926ed6af5ccba962ee855fbd59910bab2b999e479d8e6bb1`

```dockerfile
```

-	Layers:
	-	`sha256:f34e71931c8df2a201d455e8f11ceaa18f846453f3350e79fbc7f6015bb8e113`  
		Last Modified: Fri, 18 Dec 2026 22:31:09 GMT  
		Size: 2.4 MB (2414079 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d1daeffdbc5ff72695d33f45dfca6a47679e0a219a7a88e0a57629189dac9454`  
		Last Modified: Fri, 18 Dec 2026 22:31:09 GMT  
		Size: 18.5 KB (18464 bytes)  
		MIME: application/vnd.in-toto+json

### `openjdk:28-ea-29-jdk-oraclelinux10` - linux; arm64 variant v8

```console
$ docker pull openjdk@sha256:ce0816782cec794b81feb6a618f33bfb3c10ed10821bc0e9fbf8e5aa9b84162e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **318.6 MB (318622711 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:59bad8e7e813f50cc6ecd8fab4bd821341ee4505423d1840c9eef286509bc25a`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 14 Dec 2026 21:37:46 GMT
ADD oraclelinux-10-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:37:46 GMT
CMD ["/bin/bash"]
# Fri, 18 Dec 2026 22:30:11 GMT
RUN set -eux; 	microdnf install 		gzip 		tar 				binutils 		freetype fontconfig 		dejavu-sans-fonts 	; 	microdnf clean all # buildkit
# Fri, 18 Dec 2026 22:30:23 GMT
ENV JAVA_HOME=/usr/java/openjdk-28
# Fri, 18 Dec 2026 22:30:23 GMT
ENV PATH=/usr/java/openjdk-28/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 18 Dec 2026 22:30:23 GMT
ENV LANG=C.UTF-8
# Fri, 18 Dec 2026 22:30:23 GMT
ENV JAVA_VERSION=28-ea+29
# Fri, 18 Dec 2026 22:30:23 GMT
RUN set -eux; 		arch="$(rpm --query --queryformat='%{ARCH}' rpm)"; 	case "$arch" in 		'x86_64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/29/GPL/openjdk-28-ea+29_linux-x64_bin.tar.gz'; 			downloadSha256='d7ae4b5a940e6b4f9c52ce67dad2c41041c205e22e722353c4b9b6c5873a1dd1'; 			;; 		'aarch64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/29/GPL/openjdk-28-ea+29_linux-aarch64_bin.tar.gz'; 			downloadSha256='197e4b403dcd22b27d3fd020db8e7495063793898da92f49bfaeafba1286c546'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		curl -fL -o openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		rm -rf "$JAVA_HOME/lib/security/cacerts"; 	ln -sT /etc/pki/ca-trust/extracted/java/cacerts "$JAVA_HOME/lib/security/cacerts"; 		ln -sfT "$JAVA_HOME" /usr/java/default; 	ln -sfT "$JAVA_HOME" /usr/java/latest; 	for bin in "$JAVA_HOME/bin/"*; do 		base="$(basename "$bin")"; 		[ ! -e "/usr/bin/$base" ]; 		alternatives --install "/usr/bin/$base" "$base" "$bin" 20000; 	done; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Fri, 18 Dec 2026 22:30:23 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:9bc4e977147c937f2dade90238abaa95c7eb9dc4003f7c5bdace1243d9fe6d1c`  
		Last Modified: Mon, 14 Dec 2026 21:37:56 GMT  
		Size: 36.1 MB (36132588 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cfb7def32935fb808c0ba1cc057cddf3358dd746398a7109bded6b77a362fd93`  
		Last Modified: Fri, 18 Dec 2026 22:31:20 GMT  
		Size: 39.8 MB (39794121 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d7f6f13e7ca006aaf66e1c7e09c0d80e6cefc7761ab55f092df6812df9fcb727`  
		Last Modified: Fri, 18 Dec 2026 22:31:24 GMT  
		Size: 242.7 MB (242696002 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:28-ea-29-jdk-oraclelinux10` - unknown; unknown

```console
$ docker pull openjdk@sha256:701754cde5a79f67944d31e0042306a957117b28dda86e2504d8c78bdcb5cb3b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2432285 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e0695d84b80ce0d4ed3031a9e791b96ccdadb53450bf5ed48c42208568489bd6`

```dockerfile
```

-	Layers:
	-	`sha256:3284ae2225ea474ea4715818089cf6629d6800ba70173b88097bd8e4711b6f1b`  
		Last Modified: Fri, 18 Dec 2026 22:31:19 GMT  
		Size: 2.4 MB (2413607 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:95a5fcb7158a818f86191b8d4489ccf8a0927cf8bfd945715683a8878121a49b`  
		Last Modified: Fri, 18 Dec 2026 22:31:19 GMT  
		Size: 18.7 KB (18678 bytes)  
		MIME: application/vnd.in-toto+json
