## `openjdk:29-ea-3-jdk-oraclelinux10`

```console
$ docker pull openjdk@sha256:d22cb29c246c17ca99e9c66c949c46b678b8a32ef30f2133fa7f8c16b0ca7fae
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `openjdk:29-ea-3-jdk-oraclelinux10` - linux; amd64

```console
$ docker pull openjdk@sha256:268095b59250b016f1aabaf626dac88e9da56d0163d68d21f36d27c85d249b40
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **322.2 MB (322169829 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e926facc3add041a5047b9f80d4e7f54eeeec625d3ba0b2694c5ab1903be0ddc`
-	Default Command: `["jshell"]`

```dockerfile
# Tue, 22 Dec 2026 01:06:23 GMT
ADD oraclelinux-10-slim-amd64-rootfs.tar.xz / # buildkit
# Tue, 22 Dec 2026 01:06:23 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 02:15:43 GMT
RUN set -eux; 	microdnf install 		gzip 		tar 				binutils 		freetype fontconfig 		dejavu-sans-fonts 	; 	microdnf clean all # buildkit
# Tue, 22 Dec 2026 02:15:56 GMT
ENV JAVA_HOME=/usr/java/openjdk-29
# Tue, 22 Dec 2026 02:15:56 GMT
ENV PATH=/usr/java/openjdk-29/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 22 Dec 2026 02:15:56 GMT
ENV LANG=C.UTF-8
# Tue, 22 Dec 2026 02:15:56 GMT
ENV JAVA_VERSION=29-ea+3
# Tue, 22 Dec 2026 02:15:56 GMT
RUN set -eux; 		arch="$(rpm --query --queryformat='%{ARCH}' rpm)"; 	case "$arch" in 		'x86_64') 			downloadUrl='https://download.java.net/java/early_access/jdk29/3/GPL/openjdk-29-ea+3_linux-x64_bin.tar.gz'; 			downloadSha256='f6fd82cbe1d1a6eed3ffe0ce3db39fea1446e5f1ff74ea74e996b54e8aea7e4a'; 			;; 		'aarch64') 			downloadUrl='https://download.java.net/java/early_access/jdk29/3/GPL/openjdk-29-ea+3_linux-aarch64_bin.tar.gz'; 			downloadSha256='dc276d15e278d8fb02193d8430ca823edfcfcde70c33ab98098c382bf4d9bac6'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		curl -fL -o openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		rm -rf "$JAVA_HOME/lib/security/cacerts"; 	ln -sT /etc/pki/ca-trust/extracted/java/cacerts "$JAVA_HOME/lib/security/cacerts"; 		ln -sfT "$JAVA_HOME" /usr/java/default; 	ln -sfT "$JAVA_HOME" /usr/java/latest; 	for bin in "$JAVA_HOME/bin/"*; do 		base="$(basename "$bin")"; 		[ ! -e "/usr/bin/$base" ]; 		alternatives --install "/usr/bin/$base" "$base" "$bin" 20000; 	done; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Tue, 22 Dec 2026 02:15:56 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:372db0471bf554637392ee972efdc5d9087eb8b08b8ef768f8db20199496fde3`  
		Last Modified: Tue, 22 Dec 2026 01:06:37 GMT  
		Size: 37.7 MB (37669054 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:92a4ccd72e68e227568cb7aff3a201deb25955f4262418ca3308ff418df8bca5`  
		Last Modified: Tue, 22 Dec 2026 02:17:00 GMT  
		Size: 39.7 MB (39729048 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c0092646912db1bc2a05dee1230222dbe5dfb77e99ff0325061f1c4aeac1374b`  
		Last Modified: Tue, 22 Dec 2026 02:17:04 GMT  
		Size: 244.8 MB (244771727 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:29-ea-3-jdk-oraclelinux10` - unknown; unknown

```console
$ docker pull openjdk@sha256:0f94f329f2a959206b6ae78483e2eb8216f33d29a68bff0fde780a34ebaa0316
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2432510 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:290938292c45a3ee38ae5123c601442be84a58dc3c0f93648181a017edeb50cd`

```dockerfile
```

-	Layers:
	-	`sha256:8f3d435421cb62406a53c88fe3ff1fbd79c566c3ebaf4f3b9597a10842d528fe`  
		Last Modified: Tue, 22 Dec 2026 02:16:58 GMT  
		Size: 2.4 MB (2414071 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:de7b04cf87d626e5148ce187e3ab87ec2fd58ee83a26c5398b9b64b6c2a0bd5a`  
		Last Modified: Tue, 22 Dec 2026 02:16:58 GMT  
		Size: 18.4 KB (18439 bytes)  
		MIME: application/vnd.in-toto+json

### `openjdk:29-ea-3-jdk-oraclelinux10` - linux; arm64 variant v8

```console
$ docker pull openjdk@sha256:de038c9f9293a0b45028b52b0aca8efc127155cc4e40d283189462ed6598312a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **318.7 MB (318674818 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cfd192ff40f71cb54b70b65978c79f6f76a080e10fc6010491344df4f6d4406b`
-	Default Command: `["jshell"]`

```dockerfile
# Tue, 22 Dec 2026 01:07:14 GMT
ADD oraclelinux-10-slim-arm64v8-rootfs.tar.xz / # buildkit
# Tue, 22 Dec 2026 01:07:14 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 02:16:14 GMT
RUN set -eux; 	microdnf install 		gzip 		tar 				binutils 		freetype fontconfig 		dejavu-sans-fonts 	; 	microdnf clean all # buildkit
# Tue, 22 Dec 2026 02:16:30 GMT
ENV JAVA_HOME=/usr/java/openjdk-29
# Tue, 22 Dec 2026 02:16:30 GMT
ENV PATH=/usr/java/openjdk-29/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 22 Dec 2026 02:16:30 GMT
ENV LANG=C.UTF-8
# Tue, 22 Dec 2026 02:16:30 GMT
ENV JAVA_VERSION=29-ea+3
# Tue, 22 Dec 2026 02:16:30 GMT
RUN set -eux; 		arch="$(rpm --query --queryformat='%{ARCH}' rpm)"; 	case "$arch" in 		'x86_64') 			downloadUrl='https://download.java.net/java/early_access/jdk29/3/GPL/openjdk-29-ea+3_linux-x64_bin.tar.gz'; 			downloadSha256='f6fd82cbe1d1a6eed3ffe0ce3db39fea1446e5f1ff74ea74e996b54e8aea7e4a'; 			;; 		'aarch64') 			downloadUrl='https://download.java.net/java/early_access/jdk29/3/GPL/openjdk-29-ea+3_linux-aarch64_bin.tar.gz'; 			downloadSha256='dc276d15e278d8fb02193d8430ca823edfcfcde70c33ab98098c382bf4d9bac6'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		curl -fL -o openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		rm -rf "$JAVA_HOME/lib/security/cacerts"; 	ln -sT /etc/pki/ca-trust/extracted/java/cacerts "$JAVA_HOME/lib/security/cacerts"; 		ln -sfT "$JAVA_HOME" /usr/java/default; 	ln -sfT "$JAVA_HOME" /usr/java/latest; 	for bin in "$JAVA_HOME/bin/"*; do 		base="$(basename "$bin")"; 		[ ! -e "/usr/bin/$base" ]; 		alternatives --install "/usr/bin/$base" "$base" "$bin" 20000; 	done; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Tue, 22 Dec 2026 02:16:30 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:a8b2dbe724ff5275dce4a6c649a0d31243c6a1f41949e7c5315a944b9e81eecd`  
		Last Modified: Tue, 22 Dec 2026 01:07:28 GMT  
		Size: 36.1 MB (36131773 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4973ff881b35c3c93f591ccfcbcac4e91ca4f968ccd7ddd8b4b87961e5b2003a`  
		Last Modified: Tue, 22 Dec 2026 02:17:31 GMT  
		Size: 39.8 MB (39788365 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2244ec1c668aabf8e00af87ef0fe2e883b8df9723c07469c063128617eb708e8`  
		Last Modified: Tue, 22 Dec 2026 02:17:35 GMT  
		Size: 242.8 MB (242754680 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:29-ea-3-jdk-oraclelinux10` - unknown; unknown

```console
$ docker pull openjdk@sha256:91b82d67b5b7ec69e1e0e08bda8caa33ce940fd274b63a5a7346f129fd661e4b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2432253 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d55879eeaba963ed6980a26ed942bca1b2391b5a304adfdf686fe2d2a411d51a`

```dockerfile
```

-	Layers:
	-	`sha256:bd24354a5ee28ff51bd7bb8727d4d29059b4235de10abebae07a42163ed68aa4`  
		Last Modified: Tue, 22 Dec 2026 02:17:30 GMT  
		Size: 2.4 MB (2413599 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e9b73c63ca8139ba5ff0fbc461ecdec585b0da78a0002f98f93239f4520fad35`  
		Last Modified: Tue, 22 Dec 2026 02:17:29 GMT  
		Size: 18.7 KB (18654 bytes)  
		MIME: application/vnd.in-toto+json
