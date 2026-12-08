## `openjdk:28-ea-27-jdk-oraclelinux10`

```console
$ docker pull openjdk@sha256:b82894ec43e08f3400c02736e2cdd443e5aa59fe7ec8e0e7b40627fd68d4062c
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `openjdk:28-ea-27-jdk-oraclelinux10` - linux; amd64

```console
$ docker pull openjdk@sha256:d98ecf1c6bb54b9abe29095d9786c21a3fdbf230453f34835356b4664d26a54b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **322.0 MB (322030755 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fc76c062c92000e6d289eed81e2aa6493d72ca3a7d78e4aaf5d5b9c0867f8131`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 07 Dec 2026 22:31:43 GMT
ADD oraclelinux-10-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:31:43 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 23:10:36 GMT
RUN set -eux; 	microdnf install 		gzip 		tar 				binutils 		freetype fontconfig 		dejavu-sans-fonts 	; 	microdnf clean all # buildkit
# Mon, 07 Dec 2026 23:10:50 GMT
ENV JAVA_HOME=/usr/java/openjdk-28
# Mon, 07 Dec 2026 23:10:50 GMT
ENV PATH=/usr/java/openjdk-28/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 07 Dec 2026 23:10:50 GMT
ENV LANG=C.UTF-8
# Mon, 07 Dec 2026 23:10:50 GMT
ENV JAVA_VERSION=28-ea+27
# Mon, 07 Dec 2026 23:10:50 GMT
RUN set -eux; 		arch="$(rpm --query --queryformat='%{ARCH}' rpm)"; 	case "$arch" in 		'x86_64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/27/GPL/openjdk-28-ea+27_linux-x64_bin.tar.gz'; 			downloadSha256='f3b49503e055cc9607ea0204ddf822a0f83a3c552b253c0bb2250d42239217c3'; 			;; 		'aarch64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/27/GPL/openjdk-28-ea+27_linux-aarch64_bin.tar.gz'; 			downloadSha256='62a878d0bebddab0c58ccc1f37971b39668e628651ca39b62b844655ff450eb2'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		curl -fL -o openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		rm -rf "$JAVA_HOME/lib/security/cacerts"; 	ln -sT /etc/pki/ca-trust/extracted/java/cacerts "$JAVA_HOME/lib/security/cacerts"; 		ln -sfT "$JAVA_HOME" /usr/java/default; 	ln -sfT "$JAVA_HOME" /usr/java/latest; 	for bin in "$JAVA_HOME/bin/"*; do 		base="$(basename "$bin")"; 		[ ! -e "/usr/bin/$base" ]; 		alternatives --install "/usr/bin/$base" "$base" "$bin" 20000; 	done; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Mon, 07 Dec 2026 23:10:50 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:a3000518ba694aa5a5dd10964f2053ac1c4244d9a3808a377d87c905d4170443`  
		Last Modified: Mon, 07 Dec 2026 22:31:54 GMT  
		Size: 37.7 MB (37655861 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:46f0c19ac0d7ea33070e0918fec4c5d81a9d29a241bdc8b6b4ce0ff3554454a4`  
		Last Modified: Mon, 07 Dec 2026 23:11:16 GMT  
		Size: 39.7 MB (39717399 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2a0c1cb2f42c8b467a98e57afbf15a6f089114ced01bde052740058b3435dcb1`  
		Last Modified: Mon, 07 Dec 2026 23:11:21 GMT  
		Size: 244.7 MB (244657495 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:28-ea-27-jdk-oraclelinux10` - unknown; unknown

```console
$ docker pull openjdk@sha256:4422ccc9c369ebdcf35eb2a276487c6e26b7de425ff8133b7f6056eb31749703
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2397155 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0515aa1518056cf2fd3b6cceb6004eb8f565155b80f73d6b88b8b628a0b48770`

```dockerfile
```

-	Layers:
	-	`sha256:2d89a001fac95cefa3248586a1819f180d4207ec2398759c7b1d16f2b550d819`  
		Last Modified: Mon, 07 Dec 2026 23:11:15 GMT  
		Size: 2.4 MB (2378692 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:bd94b5201325afca642c8ff352dbaa7743a3a571b87def94abf6644f4402766a`  
		Last Modified: Mon, 07 Dec 2026 23:11:14 GMT  
		Size: 18.5 KB (18463 bytes)  
		MIME: application/vnd.in-toto+json

### `openjdk:28-ea-27-jdk-oraclelinux10` - linux; arm64 variant v8

```console
$ docker pull openjdk@sha256:b7479fd4d3782e10873bb88627c77181cd532e11c73e984a8e59f0fac8816d06
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **318.6 MB (318562747 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fcd6c455e2e7de89625e861b09aeede806cf8485223406c320655632cf647815`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 07 Dec 2026 22:31:43 GMT
ADD oraclelinux-10-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:31:43 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 23:09:55 GMT
RUN set -eux; 	microdnf install 		gzip 		tar 				binutils 		freetype fontconfig 		dejavu-sans-fonts 	; 	microdnf clean all # buildkit
# Mon, 07 Dec 2026 23:10:10 GMT
ENV JAVA_HOME=/usr/java/openjdk-28
# Mon, 07 Dec 2026 23:10:10 GMT
ENV PATH=/usr/java/openjdk-28/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 07 Dec 2026 23:10:10 GMT
ENV LANG=C.UTF-8
# Mon, 07 Dec 2026 23:10:10 GMT
ENV JAVA_VERSION=28-ea+27
# Mon, 07 Dec 2026 23:10:10 GMT
RUN set -eux; 		arch="$(rpm --query --queryformat='%{ARCH}' rpm)"; 	case "$arch" in 		'x86_64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/27/GPL/openjdk-28-ea+27_linux-x64_bin.tar.gz'; 			downloadSha256='f3b49503e055cc9607ea0204ddf822a0f83a3c552b253c0bb2250d42239217c3'; 			;; 		'aarch64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/27/GPL/openjdk-28-ea+27_linux-aarch64_bin.tar.gz'; 			downloadSha256='62a878d0bebddab0c58ccc1f37971b39668e628651ca39b62b844655ff450eb2'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		curl -fL -o openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		rm -rf "$JAVA_HOME/lib/security/cacerts"; 	ln -sT /etc/pki/ca-trust/extracted/java/cacerts "$JAVA_HOME/lib/security/cacerts"; 		ln -sfT "$JAVA_HOME" /usr/java/default; 	ln -sfT "$JAVA_HOME" /usr/java/latest; 	for bin in "$JAVA_HOME/bin/"*; do 		base="$(basename "$bin")"; 		[ ! -e "/usr/bin/$base" ]; 		alternatives --install "/usr/bin/$base" "$base" "$bin" 20000; 	done; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Mon, 07 Dec 2026 23:10:10 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:0fc40bff4febcf3d135912e6e4db95422822b4c708d07626eaf9b00e242afbe9`  
		Last Modified: Mon, 07 Dec 2026 22:31:53 GMT  
		Size: 36.1 MB (36123408 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a9b48d47b267f197ec1014776ce6cff63b7cb844f1aa60da813639084b08724f`  
		Last Modified: Mon, 07 Dec 2026 23:10:37 GMT  
		Size: 39.8 MB (39766896 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8e625c7d4124c0f23a12728ed8ef13b0ab4220dfe125d77a704972355d5b172c`  
		Last Modified: Mon, 07 Dec 2026 23:10:40 GMT  
		Size: 242.7 MB (242672443 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:28-ea-27-jdk-oraclelinux10` - unknown; unknown

```console
$ docker pull openjdk@sha256:c6e556a52c049ed7922c6abc45a513aad39b6767d9b04a36c09f5a3028958055
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2396899 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fd6e52c8578a5124dea9340bb1eb7baa0b4ab13e69225efb7415c8f5f380b45a`

```dockerfile
```

-	Layers:
	-	`sha256:0352a67266e7a58d361819936398af5cdd8ed049d552ea68cd4e3f586ff67642`  
		Last Modified: Mon, 07 Dec 2026 23:10:35 GMT  
		Size: 2.4 MB (2378220 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d47b4e9776bd01f917385929bf245a374f43467f2f1c6f2243fbf063d3b67cea`  
		Last Modified: Mon, 07 Dec 2026 23:10:35 GMT  
		Size: 18.7 KB (18679 bytes)  
		MIME: application/vnd.in-toto+json
