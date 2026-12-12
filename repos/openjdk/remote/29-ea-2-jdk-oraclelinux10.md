## `openjdk:29-ea-2-jdk-oraclelinux10`

```console
$ docker pull openjdk@sha256:ada69a768855ffa51593562b44bbcd6d3f9b3b860ecbadaf6ec1137ca5650689
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `openjdk:29-ea-2-jdk-oraclelinux10` - linux; amd64

```console
$ docker pull openjdk@sha256:460a67826613da6f863d38c81b07314fc8178118c1f9fcc0be65506949c3de5a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **322.1 MB (322067053 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1a7b5589c32aaec39981faae972bc2160d97e1bcb4f46f306b2432ec99d7d5cb`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 07 Dec 2026 22:31:43 GMT
ADD oraclelinux-10-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:31:43 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:01:15 GMT
RUN set -eux; 	microdnf install 		gzip 		tar 				binutils 		freetype fontconfig 		dejavu-sans-fonts 	; 	microdnf clean all # buildkit
# Sat, 12 Dec 2026 00:03:22 GMT
ENV JAVA_HOME=/usr/java/openjdk-29
# Sat, 12 Dec 2026 00:03:22 GMT
ENV PATH=/usr/java/openjdk-29/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 12 Dec 2026 00:03:22 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:03:22 GMT
ENV JAVA_VERSION=29-ea+2
# Sat, 12 Dec 2026 00:03:22 GMT
RUN set -eux; 		arch="$(rpm --query --queryformat='%{ARCH}' rpm)"; 	case "$arch" in 		'x86_64') 			downloadUrl='https://download.java.net/java/early_access/jdk29/2/GPL/openjdk-29-ea+2_linux-x64_bin.tar.gz'; 			downloadSha256='deda6d29f123756691f9a0a11d358eb8dc1be37c53f76431c2ea2df32a58d542'; 			;; 		'aarch64') 			downloadUrl='https://download.java.net/java/early_access/jdk29/2/GPL/openjdk-29-ea+2_linux-aarch64_bin.tar.gz'; 			downloadSha256='0cbd960777f7d44b87a9313df07985953989d92d90babbeae48579109771e8bd'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		curl -fL -o openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		rm -rf "$JAVA_HOME/lib/security/cacerts"; 	ln -sT /etc/pki/ca-trust/extracted/java/cacerts "$JAVA_HOME/lib/security/cacerts"; 		ln -sfT "$JAVA_HOME" /usr/java/default; 	ln -sfT "$JAVA_HOME" /usr/java/latest; 	for bin in "$JAVA_HOME/bin/"*; do 		base="$(basename "$bin")"; 		[ ! -e "/usr/bin/$base" ]; 		alternatives --install "/usr/bin/$base" "$base" "$bin" 20000; 	done; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Sat, 12 Dec 2026 00:03:22 GMT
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
	-	`sha256:4fe5ab1bfe3f1a65394b1b80655ff21a7093a03fe5fa8cb6ffd3d98be44a43f2`  
		Last Modified: Sat, 12 Dec 2026 00:03:50 GMT  
		Size: 244.7 MB (244693777 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:29-ea-2-jdk-oraclelinux10` - unknown; unknown

```console
$ docker pull openjdk@sha256:3cfa004fed2742a592c3b7a49394987a51d6c782a57ad1cc895c32015330cfd7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2397112 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ad968db0fb647dbd2bc688eed22dbd84bf00d6e90a11e19221a292f5e4ffb20c`

```dockerfile
```

-	Layers:
	-	`sha256:5c2262d90f50b70299d3d0785c4cb6a9530a96f65747c9bb1fe4d820276254c5`  
		Last Modified: Sat, 12 Dec 2026 00:03:45 GMT  
		Size: 2.4 MB (2378674 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:09882c1a5d8e3604206ed2cf7b89633d22ae51a54fa9c50d75109b0e2dc6a443`  
		Last Modified: Sat, 12 Dec 2026 00:03:45 GMT  
		Size: 18.4 KB (18438 bytes)  
		MIME: application/vnd.in-toto+json

### `openjdk:29-ea-2-jdk-oraclelinux10` - linux; arm64 variant v8

```console
$ docker pull openjdk@sha256:c48b4af906f813b76e4d904e6e1cef50e1cdbe5ba5ff935882ba5e984093573e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **318.6 MB (318605670 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e91ed067993cdc791d6fc9f4b147cf553010ee741ac2333c98cce8fb94633103`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 07 Dec 2026 22:31:43 GMT
ADD oraclelinux-10-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:31:43 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:03:40 GMT
RUN set -eux; 	microdnf install 		gzip 		tar 				binutils 		freetype fontconfig 		dejavu-sans-fonts 	; 	microdnf clean all # buildkit
# Sat, 12 Dec 2026 00:03:55 GMT
ENV JAVA_HOME=/usr/java/openjdk-29
# Sat, 12 Dec 2026 00:03:55 GMT
ENV PATH=/usr/java/openjdk-29/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 12 Dec 2026 00:03:55 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:03:55 GMT
ENV JAVA_VERSION=29-ea+2
# Sat, 12 Dec 2026 00:03:55 GMT
RUN set -eux; 		arch="$(rpm --query --queryformat='%{ARCH}' rpm)"; 	case "$arch" in 		'x86_64') 			downloadUrl='https://download.java.net/java/early_access/jdk29/2/GPL/openjdk-29-ea+2_linux-x64_bin.tar.gz'; 			downloadSha256='deda6d29f123756691f9a0a11d358eb8dc1be37c53f76431c2ea2df32a58d542'; 			;; 		'aarch64') 			downloadUrl='https://download.java.net/java/early_access/jdk29/2/GPL/openjdk-29-ea+2_linux-aarch64_bin.tar.gz'; 			downloadSha256='0cbd960777f7d44b87a9313df07985953989d92d90babbeae48579109771e8bd'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		curl -fL -o openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		rm -rf "$JAVA_HOME/lib/security/cacerts"; 	ln -sT /etc/pki/ca-trust/extracted/java/cacerts "$JAVA_HOME/lib/security/cacerts"; 		ln -sfT "$JAVA_HOME" /usr/java/default; 	ln -sfT "$JAVA_HOME" /usr/java/latest; 	for bin in "$JAVA_HOME/bin/"*; do 		base="$(basename "$bin")"; 		[ ! -e "/usr/bin/$base" ]; 		alternatives --install "/usr/bin/$base" "$base" "$bin" 20000; 	done; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Sat, 12 Dec 2026 00:03:55 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:0fc40bff4febcf3d135912e6e4db95422822b4c708d07626eaf9b00e242afbe9`  
		Last Modified: Mon, 07 Dec 2026 22:31:53 GMT  
		Size: 36.1 MB (36123408 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7e193c846905d0ed7c1b9422bf6d0455063c197f3de89b1fd38417b70a29ebc0`  
		Last Modified: Sat, 12 Dec 2026 00:04:21 GMT  
		Size: 39.8 MB (39766681 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0b9c48fc1e4a2e2160a24a530516b6a0859f21412bb9394b2f5f47a37160bc28`  
		Last Modified: Sat, 12 Dec 2026 00:04:25 GMT  
		Size: 242.7 MB (242715581 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:29-ea-2-jdk-oraclelinux10` - unknown; unknown

```console
$ docker pull openjdk@sha256:67cf88512b93265c38b8d5ca8257470dd171d31addc6ef3c70ce596a61bc0129
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2396855 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:34bdd1db69fa95a8040eadeb41bac1eeae8b7551a1ec90c49615f182bf9bd257`

```dockerfile
```

-	Layers:
	-	`sha256:aa0af1dcb9f877698d2b6792a1884139aaad952388d22618dd37b5be48ea642d`  
		Last Modified: Sat, 12 Dec 2026 00:04:19 GMT  
		Size: 2.4 MB (2378202 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7296a7bd5a120b6bb6bd09560263f2780414284b6cf98a0999e12ccafa116ea8`  
		Last Modified: Sat, 12 Dec 2026 00:04:19 GMT  
		Size: 18.7 KB (18653 bytes)  
		MIME: application/vnd.in-toto+json
