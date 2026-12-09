## `openjdk:29-ea-1-jdk-oraclelinux10`

```console
$ docker pull openjdk@sha256:095900558aefc5cc0869b26a0645f93e803fb3720760a2825ab09ade0330ff23
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `openjdk:29-ea-1-jdk-oraclelinux10` - linux; amd64

```console
$ docker pull openjdk@sha256:2f69e1e69edad90b3e6b82c1737b6938fb717b91293319f65f12eec6748a9f8a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **322.1 MB (322117097 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2f3e22f01caf9b69aa237bbe711658dc8096a122ae8c7c6bc22174e6650d3b66`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 07 Dec 2026 22:31:43 GMT
ADD oraclelinux-10-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:31:43 GMT
CMD ["/bin/bash"]
# Tue, 08 Dec 2026 21:42:03 GMT
RUN set -eux; 	microdnf install 		gzip 		tar 				binutils 		freetype fontconfig 		dejavu-sans-fonts 	; 	microdnf clean all # buildkit
# Tue, 08 Dec 2026 21:42:18 GMT
ENV JAVA_HOME=/usr/java/openjdk-29
# Tue, 08 Dec 2026 21:42:18 GMT
ENV PATH=/usr/java/openjdk-29/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 21:42:18 GMT
ENV LANG=C.UTF-8
# Tue, 08 Dec 2026 21:42:18 GMT
ENV JAVA_VERSION=29-ea+1
# Tue, 08 Dec 2026 21:42:18 GMT
RUN set -eux; 		arch="$(rpm --query --queryformat='%{ARCH}' rpm)"; 	case "$arch" in 		'x86_64') 			downloadUrl='https://download.java.net/java/early_access/jdk29/1/GPL/openjdk-29-ea+1_linux-x64_bin.tar.gz'; 			downloadSha256='bc1c50e428f42f0547b8d5f9d7622d6ec9090a36f46af3bebf9d60dde4e0f193'; 			;; 		'aarch64') 			downloadUrl='https://download.java.net/java/early_access/jdk29/1/GPL/openjdk-29-ea+1_linux-aarch64_bin.tar.gz'; 			downloadSha256='83adba45eda7ed133ef1214d9651ab4b01ff82cc3b87f7d7d892358945baefab'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		curl -fL -o openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		rm -rf "$JAVA_HOME/lib/security/cacerts"; 	ln -sT /etc/pki/ca-trust/extracted/java/cacerts "$JAVA_HOME/lib/security/cacerts"; 		ln -sfT "$JAVA_HOME" /usr/java/default; 	ln -sfT "$JAVA_HOME" /usr/java/latest; 	for bin in "$JAVA_HOME/bin/"*; do 		base="$(basename "$bin")"; 		[ ! -e "/usr/bin/$base" ]; 		alternatives --install "/usr/bin/$base" "$base" "$bin" 20000; 	done; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Tue, 08 Dec 2026 21:42:18 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:a3000518ba694aa5a5dd10964f2053ac1c4244d9a3808a377d87c905d4170443`  
		Last Modified: Mon, 07 Dec 2026 22:31:54 GMT  
		Size: 37.7 MB (37655861 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b758cd100791f41b1289cf7200f224bdf0fe9c9b1778f88f7e51bad06a9d23f0`  
		Last Modified: Tue, 08 Dec 2026 21:42:43 GMT  
		Size: 39.7 MB (39717480 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:18a9503bef6095c37a863e526c793375d7024921b4b53158d67693d2aab305f7`  
		Last Modified: Tue, 08 Dec 2026 21:42:48 GMT  
		Size: 244.7 MB (244743756 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:29-ea-1-jdk-oraclelinux10` - unknown; unknown

```console
$ docker pull openjdk@sha256:4542c0ad05fad239d11ed8a53b166f7ae57a8e29eedfa6bf1f3fa412c3b1cea0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2397110 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:09af188ff561de0bb1c5f814325de890a240d4b8cc34a0fb578a84c807e694b8`

```dockerfile
```

-	Layers:
	-	`sha256:4628bec6e2bb348aa68901ee5698c37be6b916962a87a4b4cf744474fe5675fa`  
		Last Modified: Tue, 08 Dec 2026 21:42:40 GMT  
		Size: 2.4 MB (2378672 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:284875d465b8cd2fe7d2bfb4d3deefede27a9f3cf021f3d6708e1368e3113452`  
		Last Modified: Tue, 08 Dec 2026 21:42:40 GMT  
		Size: 18.4 KB (18438 bytes)  
		MIME: application/vnd.in-toto+json

### `openjdk:29-ea-1-jdk-oraclelinux10` - linux; arm64 variant v8

```console
$ docker pull openjdk@sha256:4e4c854d5a0099d87735149e28ba8cffe1ae5f40c7522bfb9c09d5bcdb797113
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **318.6 MB (318638126 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7b698324a4147250a329ca11cdc297b899614c729f64cff94919da703b737a33`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 07 Dec 2026 22:31:43 GMT
ADD oraclelinux-10-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:31:43 GMT
CMD ["/bin/bash"]
# Tue, 08 Dec 2026 21:42:04 GMT
RUN set -eux; 	microdnf install 		gzip 		tar 				binutils 		freetype fontconfig 		dejavu-sans-fonts 	; 	microdnf clean all # buildkit
# Tue, 08 Dec 2026 21:42:58 GMT
ENV JAVA_HOME=/usr/java/openjdk-29
# Tue, 08 Dec 2026 21:42:58 GMT
ENV PATH=/usr/java/openjdk-29/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 08 Dec 2026 21:42:58 GMT
ENV LANG=C.UTF-8
# Tue, 08 Dec 2026 21:42:58 GMT
ENV JAVA_VERSION=29-ea+1
# Tue, 08 Dec 2026 21:42:58 GMT
RUN set -eux; 		arch="$(rpm --query --queryformat='%{ARCH}' rpm)"; 	case "$arch" in 		'x86_64') 			downloadUrl='https://download.java.net/java/early_access/jdk29/1/GPL/openjdk-29-ea+1_linux-x64_bin.tar.gz'; 			downloadSha256='bc1c50e428f42f0547b8d5f9d7622d6ec9090a36f46af3bebf9d60dde4e0f193'; 			;; 		'aarch64') 			downloadUrl='https://download.java.net/java/early_access/jdk29/1/GPL/openjdk-29-ea+1_linux-aarch64_bin.tar.gz'; 			downloadSha256='83adba45eda7ed133ef1214d9651ab4b01ff82cc3b87f7d7d892358945baefab'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		curl -fL -o openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		rm -rf "$JAVA_HOME/lib/security/cacerts"; 	ln -sT /etc/pki/ca-trust/extracted/java/cacerts "$JAVA_HOME/lib/security/cacerts"; 		ln -sfT "$JAVA_HOME" /usr/java/default; 	ln -sfT "$JAVA_HOME" /usr/java/latest; 	for bin in "$JAVA_HOME/bin/"*; do 		base="$(basename "$bin")"; 		[ ! -e "/usr/bin/$base" ]; 		alternatives --install "/usr/bin/$base" "$base" "$bin" 20000; 	done; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Tue, 08 Dec 2026 21:42:58 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:0fc40bff4febcf3d135912e6e4db95422822b4c708d07626eaf9b00e242afbe9`  
		Last Modified: Mon, 07 Dec 2026 22:31:53 GMT  
		Size: 36.1 MB (36123408 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:afca0f2dc4c0958302af8f69fc21d6d31cb37f36cd794fe2d6faff79ed7f187e`  
		Last Modified: Tue, 08 Dec 2026 21:43:23 GMT  
		Size: 39.8 MB (39766746 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5b039fc6ba7221b03071c26eea383a000c031a9b583a532d925179ba8367cdfe`  
		Last Modified: Tue, 08 Dec 2026 21:43:27 GMT  
		Size: 242.7 MB (242747972 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:29-ea-1-jdk-oraclelinux10` - unknown; unknown

```console
$ docker pull openjdk@sha256:28629f65a504976521f5eb6aafe18ad41e46321cabc7fe3aefef88f323617a82
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2396853 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fda9ac9cc94aac62d21c5161f33f0000a150cacdbf0433c50393e36b8e7b14bd`

```dockerfile
```

-	Layers:
	-	`sha256:d6c9e2e0cd8b50de9a13b1a84f1021bb0f049616e90110e05dcaf4d95996e88f`  
		Last Modified: Tue, 08 Dec 2026 21:43:22 GMT  
		Size: 2.4 MB (2378200 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:29d200a21033e7a8763d2da27f849f71506ded5d51b9ebaf3d402f6185fe7815`  
		Last Modified: Tue, 08 Dec 2026 21:43:22 GMT  
		Size: 18.7 KB (18653 bytes)  
		MIME: application/vnd.in-toto+json
