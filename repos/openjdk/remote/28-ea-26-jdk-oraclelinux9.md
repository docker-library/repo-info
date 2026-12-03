## `openjdk:28-ea-26-jdk-oraclelinux9`

```console
$ docker pull openjdk@sha256:a647abb4748f6e3be1524a7cb5564dd102d7a6e32000254ceeba3dae88d26f6c
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `openjdk:28-ea-26-jdk-oraclelinux9` - linux; amd64

```console
$ docker pull openjdk@sha256:2e11d1b423f017799d21b936ea9cf797ed20c326d5208c634697336db1d394d2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **322.9 MB (322878347 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:64312b2337ec38a1a03d54a253e84b67cb8ab001645fbc8a97ea383abbcb1fcf`
-	Default Command: `["jshell"]`

```dockerfile
# Wed, 02 Dec 2026 19:53:25 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:53:25 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 20:11:24 GMT
RUN set -eux; 	microdnf install 		gzip 		tar 				binutils 		freetype fontconfig 	; 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:11:37 GMT
ENV JAVA_HOME=/usr/java/openjdk-28
# Wed, 02 Dec 2026 20:11:37 GMT
ENV PATH=/usr/java/openjdk-28/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 20:11:37 GMT
ENV LANG=C.UTF-8
# Wed, 02 Dec 2026 20:11:37 GMT
ENV JAVA_VERSION=28-ea+26
# Wed, 02 Dec 2026 20:11:37 GMT
RUN set -eux; 		arch="$(rpm --query --queryformat='%{ARCH}' rpm)"; 	case "$arch" in 		'x86_64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/26/GPL/openjdk-28-ea+26_linux-x64_bin.tar.gz'; 			downloadSha256='6f8e6ab917f233ae3a880a6b6cb8a68489fcbce4778f322682b590871304147d'; 			;; 		'aarch64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/26/GPL/openjdk-28-ea+26_linux-aarch64_bin.tar.gz'; 			downloadSha256='fa7e3ae733d48156fb94880a17731b3799b845961f371da75817b2a9d42ad63a'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		curl -fL -o openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		rm -rf "$JAVA_HOME/lib/security/cacerts"; 	ln -sT /etc/pki/ca-trust/extracted/java/cacerts "$JAVA_HOME/lib/security/cacerts"; 		ln -sfT "$JAVA_HOME" /usr/java/default; 	ln -sfT "$JAVA_HOME" /usr/java/latest; 	for bin in "$JAVA_HOME/bin/"*; do 		base="$(basename "$bin")"; 		[ ! -e "/usr/bin/$base" ]; 		alternatives --install "/usr/bin/$base" "$base" "$bin" 20000; 	done; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Wed, 02 Dec 2026 20:11:37 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:a10cef8c7bbc07e6fad1c088393fcda71f448a9909b530a1e3483b42bf0a2126`  
		Last Modified: Wed, 02 Dec 2026 19:53:35 GMT  
		Size: 40.0 MB (39953422 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ca34c102d01e31d50f1d2cbfdfd5f9f8f9464daa821c7357c94781a2c89129dd`  
		Last Modified: Wed, 02 Dec 2026 20:12:00 GMT  
		Size: 38.3 MB (38301039 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f721fb602824ca2f7adc2477132963f1e9edb1a498ef5d64d1ac8d0836f7d8b8`  
		Last Modified: Wed, 02 Dec 2026 20:12:04 GMT  
		Size: 244.6 MB (244623886 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:28-ea-26-jdk-oraclelinux9` - unknown; unknown

```console
$ docker pull openjdk@sha256:cd2a6ddb84aee9cea651c183cecb901da8a481a1d6747d34b6f0b087eeca8ba5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3654203 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e6ac63e177cac0f39b728d02dcd92e13fe03fff170f5ae757541f755992ee6be`

```dockerfile
```

-	Layers:
	-	`sha256:a194cf26acd4b28d3a1d644c72c5d1be92381de8cf0b10d303b4af2ed413c134`  
		Last Modified: Wed, 02 Dec 2026 20:11:59 GMT  
		Size: 3.6 MB (3638860 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6c5fd22ea75e5a4e7a021dd4e68f62de9e0faa11ff73c4eb5cbcb8b0a4b6ea97`  
		Last Modified: Wed, 02 Dec 2026 20:11:58 GMT  
		Size: 15.3 KB (15343 bytes)  
		MIME: application/vnd.in-toto+json

### `openjdk:28-ea-26-jdk-oraclelinux9` - linux; arm64 variant v8

```console
$ docker pull openjdk@sha256:4e4ccd332726cb2bde516ea13b87a101814ce6cd72bddbfcf7c499973954afe3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **319.8 MB (319806374 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ba80bd3ded970d0d63e8da33d668384531eaf0a7b40b9cf82a2c9de3be9ad440`
-	Default Command: `["jshell"]`

```dockerfile
# Wed, 02 Dec 2026 19:53:12 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:53:12 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 20:09:58 GMT
RUN set -eux; 	microdnf install 		gzip 		tar 				binutils 		freetype fontconfig 	; 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:10:14 GMT
ENV JAVA_HOME=/usr/java/openjdk-28
# Wed, 02 Dec 2026 20:10:14 GMT
ENV PATH=/usr/java/openjdk-28/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 20:10:14 GMT
ENV LANG=C.UTF-8
# Wed, 02 Dec 2026 20:10:14 GMT
ENV JAVA_VERSION=28-ea+26
# Wed, 02 Dec 2026 20:10:14 GMT
RUN set -eux; 		arch="$(rpm --query --queryformat='%{ARCH}' rpm)"; 	case "$arch" in 		'x86_64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/26/GPL/openjdk-28-ea+26_linux-x64_bin.tar.gz'; 			downloadSha256='6f8e6ab917f233ae3a880a6b6cb8a68489fcbce4778f322682b590871304147d'; 			;; 		'aarch64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/26/GPL/openjdk-28-ea+26_linux-aarch64_bin.tar.gz'; 			downloadSha256='fa7e3ae733d48156fb94880a17731b3799b845961f371da75817b2a9d42ad63a'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		curl -fL -o openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		rm -rf "$JAVA_HOME/lib/security/cacerts"; 	ln -sT /etc/pki/ca-trust/extracted/java/cacerts "$JAVA_HOME/lib/security/cacerts"; 		ln -sfT "$JAVA_HOME" /usr/java/default; 	ln -sfT "$JAVA_HOME" /usr/java/latest; 	for bin in "$JAVA_HOME/bin/"*; do 		base="$(basename "$bin")"; 		[ ! -e "/usr/bin/$base" ]; 		alternatives --install "/usr/bin/$base" "$base" "$bin" 20000; 	done; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Wed, 02 Dec 2026 20:10:14 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:c3e37fcae954c257350ca6315e9f5ce6a64d0bc30a834d2916ba50b28a65bb59`  
		Last Modified: Wed, 02 Dec 2026 19:53:23 GMT  
		Size: 38.5 MB (38492605 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:883fd5bf9ed7fadd3de9b68e585afe37a1c46934b1d21fcaae66b7b8b313b81c`  
		Last Modified: Wed, 02 Dec 2026 20:10:41 GMT  
		Size: 38.7 MB (38695024 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5a19d07434a643e7976e04cafb5c756dd93a8c037ba2590beeca72f2c039c7e7`  
		Last Modified: Wed, 02 Dec 2026 20:10:45 GMT  
		Size: 242.6 MB (242618745 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:28-ea-26-jdk-oraclelinux9` - unknown; unknown

```console
$ docker pull openjdk@sha256:80d08e04471d29c133ddc271540cae814f23f03f4b84baa48e0a64a0980db520
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3651932 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1e161567570775c3cd5cdf4ae0d36f569a3810786f8d564eecb2075a5d81fda9`

```dockerfile
```

-	Layers:
	-	`sha256:da3f1e4e48a8c49a48008c7c2d6d6e7ecd5b8b13cb99f81691f85de3174ac2f4`  
		Last Modified: Wed, 02 Dec 2026 20:10:39 GMT  
		Size: 3.6 MB (3636470 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4f799f55aeedf584b5a5c8a7f3935a74b3b4ab1c7e0c413bccceedd967f9616a`  
		Last Modified: Wed, 02 Dec 2026 20:10:39 GMT  
		Size: 15.5 KB (15462 bytes)  
		MIME: application/vnd.in-toto+json
