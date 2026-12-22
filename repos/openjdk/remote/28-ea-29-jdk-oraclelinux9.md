## `openjdk:28-ea-29-jdk-oraclelinux9`

```console
$ docker pull openjdk@sha256:8d061ffb6bfd801994c939486bd99ff05bb17af78a65acdf3b45c93d5d384cea
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `openjdk:28-ea-29-jdk-oraclelinux9` - linux; amd64

```console
$ docker pull openjdk@sha256:d95bccc3e57ef14ea82b04919cd32ae9dfc901f90b7a0ba2886c2668c9522de6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **322.9 MB (322947240 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3c35cfaf5da08fd3b77897e788917c7500c5811ef4638e03056fe77114588308`
-	Default Command: `["jshell"]`

```dockerfile
# Tue, 22 Dec 2026 01:06:30 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Tue, 22 Dec 2026 01:06:30 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 02:16:09 GMT
RUN set -eux; 	microdnf install 		gzip 		tar 				binutils 		freetype fontconfig 	; 	microdnf clean all # buildkit
# Tue, 22 Dec 2026 02:16:21 GMT
ENV JAVA_HOME=/usr/java/openjdk-28
# Tue, 22 Dec 2026 02:16:21 GMT
ENV PATH=/usr/java/openjdk-28/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 22 Dec 2026 02:16:21 GMT
ENV LANG=C.UTF-8
# Tue, 22 Dec 2026 02:16:21 GMT
ENV JAVA_VERSION=28-ea+29
# Tue, 22 Dec 2026 02:16:21 GMT
RUN set -eux; 		arch="$(rpm --query --queryformat='%{ARCH}' rpm)"; 	case "$arch" in 		'x86_64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/29/GPL/openjdk-28-ea+29_linux-x64_bin.tar.gz'; 			downloadSha256='d7ae4b5a940e6b4f9c52ce67dad2c41041c205e22e722353c4b9b6c5873a1dd1'; 			;; 		'aarch64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/29/GPL/openjdk-28-ea+29_linux-aarch64_bin.tar.gz'; 			downloadSha256='197e4b403dcd22b27d3fd020db8e7495063793898da92f49bfaeafba1286c546'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		curl -fL -o openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		rm -rf "$JAVA_HOME/lib/security/cacerts"; 	ln -sT /etc/pki/ca-trust/extracted/java/cacerts "$JAVA_HOME/lib/security/cacerts"; 		ln -sfT "$JAVA_HOME" /usr/java/default; 	ln -sfT "$JAVA_HOME" /usr/java/latest; 	for bin in "$JAVA_HOME/bin/"*; do 		base="$(basename "$bin")"; 		[ ! -e "/usr/bin/$base" ]; 		alternatives --install "/usr/bin/$base" "$base" "$bin" 20000; 	done; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Tue, 22 Dec 2026 02:16:21 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:ce3b48148394d212e7caa2ed6103071289c7698b2261674348f9251d9cb7c6e3`  
		Last Modified: Tue, 22 Dec 2026 01:06:40 GMT  
		Size: 40.0 MB (39958412 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f997994ae56de8a9a0d0b6ffc0ab2487373551857d439aee26f23d569b6babb5`  
		Last Modified: Tue, 22 Dec 2026 02:17:14 GMT  
		Size: 38.3 MB (38304922 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1230b2344e1a107aa55e41e0c54e5e2ebf75873b51a635ae805a2570ed16cca5`  
		Last Modified: Tue, 22 Dec 2026 02:17:18 GMT  
		Size: 244.7 MB (244683906 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:28-ea-29-jdk-oraclelinux9` - unknown; unknown

```console
$ docker pull openjdk@sha256:cf7be80cb6744648a3415821487f6cab7f588ac71460624ff9ca720295991e07
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3694364 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d1c48afcbcc39527a3e38ac4f64361ace4530f38d8a7fcbec6dd8ea4abf702fb`

```dockerfile
```

-	Layers:
	-	`sha256:47bee21b1b7b57dd8433e93337d24a90cd1ddab238dc363f88a5004fafa5d481`  
		Last Modified: Tue, 22 Dec 2026 02:17:12 GMT  
		Size: 3.7 MB (3679022 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4b5e243abdd044ff7976c233ddc92f8199d2148de72e6690ad37a08d02ebbec7`  
		Last Modified: Tue, 22 Dec 2026 02:17:12 GMT  
		Size: 15.3 KB (15342 bytes)  
		MIME: application/vnd.in-toto+json

### `openjdk:28-ea-29-jdk-oraclelinux9` - linux; arm64 variant v8

```console
$ docker pull openjdk@sha256:1f8d9b0d306c307506c086de5522a07f0e203587ffaba25189162503bdd936c1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **319.9 MB (319890945 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6549969c629637ad12c2e79632fac44abe758aa24a1f02ec6175df2f2085ddff`
-	Default Command: `["jshell"]`

```dockerfile
# Tue, 22 Dec 2026 01:07:23 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Tue, 22 Dec 2026 01:07:23 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 02:16:39 GMT
RUN set -eux; 	microdnf install 		gzip 		tar 				binutils 		freetype fontconfig 	; 	microdnf clean all # buildkit
# Tue, 22 Dec 2026 02:16:54 GMT
ENV JAVA_HOME=/usr/java/openjdk-28
# Tue, 22 Dec 2026 02:16:54 GMT
ENV PATH=/usr/java/openjdk-28/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 22 Dec 2026 02:16:54 GMT
ENV LANG=C.UTF-8
# Tue, 22 Dec 2026 02:16:54 GMT
ENV JAVA_VERSION=28-ea+29
# Tue, 22 Dec 2026 02:16:54 GMT
RUN set -eux; 		arch="$(rpm --query --queryformat='%{ARCH}' rpm)"; 	case "$arch" in 		'x86_64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/29/GPL/openjdk-28-ea+29_linux-x64_bin.tar.gz'; 			downloadSha256='d7ae4b5a940e6b4f9c52ce67dad2c41041c205e22e722353c4b9b6c5873a1dd1'; 			;; 		'aarch64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/29/GPL/openjdk-28-ea+29_linux-aarch64_bin.tar.gz'; 			downloadSha256='197e4b403dcd22b27d3fd020db8e7495063793898da92f49bfaeafba1286c546'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		curl -fL -o openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		rm -rf "$JAVA_HOME/lib/security/cacerts"; 	ln -sT /etc/pki/ca-trust/extracted/java/cacerts "$JAVA_HOME/lib/security/cacerts"; 		ln -sfT "$JAVA_HOME" /usr/java/default; 	ln -sfT "$JAVA_HOME" /usr/java/latest; 	for bin in "$JAVA_HOME/bin/"*; do 		base="$(basename "$bin")"; 		[ ! -e "/usr/bin/$base" ]; 		alternatives --install "/usr/bin/$base" "$base" "$bin" 20000; 	done; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Tue, 22 Dec 2026 02:16:54 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:e42973c720239f6de1d44e17e4a2db171204936dbdef9bf5035a81f8b92a92d0`  
		Last Modified: Tue, 22 Dec 2026 01:07:33 GMT  
		Size: 38.5 MB (38500788 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:93880073f18f1de605133295432c462f09dd8f0262b6d4363c2867319977bcc8`  
		Last Modified: Tue, 22 Dec 2026 02:17:49 GMT  
		Size: 38.7 MB (38694375 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:188dc0192644642336a5a62c9bee80434f02f85a011ad52050dd13b78dcb7de1`  
		Last Modified: Tue, 22 Dec 2026 02:17:53 GMT  
		Size: 242.7 MB (242695782 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:28-ea-29-jdk-oraclelinux9` - unknown; unknown

```console
$ docker pull openjdk@sha256:adf215fe8604880b9a8bd34f664176ccefb9f10ec914fc118da83ad7b21db2b6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3692094 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f370023475cd2c1714fc6264c711473398b293ccbd2cc5963eba4e697069f188`

```dockerfile
```

-	Layers:
	-	`sha256:10f08cf5b75c8272632ae7fae77073be419e7c0d9f880c09774a7503c0948bff`  
		Last Modified: Tue, 22 Dec 2026 02:17:47 GMT  
		Size: 3.7 MB (3676632 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:443560a62f96fbea657d505c114f2ef86a87a38f07f4db0d8bade9970d8ffd0d`  
		Last Modified: Tue, 22 Dec 2026 02:17:47 GMT  
		Size: 15.5 KB (15462 bytes)  
		MIME: application/vnd.in-toto+json
