## `openjdk:28-ea-28-jdk-oraclelinux9`

```console
$ docker pull openjdk@sha256:f512d02db08eeb7699e60a8a69c5919589ab4f763583fe2bf5a92e56c68e0012
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `openjdk:28-ea-28-jdk-oraclelinux9` - linux; amd64

```console
$ docker pull openjdk@sha256:f1b5e8b3e45d6ddee627c6eb4aa95ecc739477006b03d96353c7e1075d708232
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **322.9 MB (322919457 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f639c794318d897dfa88026a13ef7c369ed4ae08e897a2b1d168c779e1580e5a`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 07 Dec 2026 22:32:20 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:32:20 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:01:59 GMT
RUN set -eux; 	microdnf install 		gzip 		tar 				binutils 		freetype fontconfig 	; 	microdnf clean all # buildkit
# Sat, 12 Dec 2026 00:02:14 GMT
ENV JAVA_HOME=/usr/java/openjdk-28
# Sat, 12 Dec 2026 00:02:14 GMT
ENV PATH=/usr/java/openjdk-28/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 12 Dec 2026 00:02:14 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:02:14 GMT
ENV JAVA_VERSION=28-ea+28
# Sat, 12 Dec 2026 00:02:14 GMT
RUN set -eux; 		arch="$(rpm --query --queryformat='%{ARCH}' rpm)"; 	case "$arch" in 		'x86_64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/28/GPL/openjdk-28-ea+28_linux-x64_bin.tar.gz'; 			downloadSha256='f5a9ad11616217b0a5da48437b330a613c7cae7b263365fc48ae068feedd7133'; 			;; 		'aarch64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/28/GPL/openjdk-28-ea+28_linux-aarch64_bin.tar.gz'; 			downloadSha256='ac20666c381e279e96f533339329624d7b342dd8ff78c3c8222a3572bb6982bc'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		curl -fL -o openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		rm -rf "$JAVA_HOME/lib/security/cacerts"; 	ln -sT /etc/pki/ca-trust/extracted/java/cacerts "$JAVA_HOME/lib/security/cacerts"; 		ln -sfT "$JAVA_HOME" /usr/java/default; 	ln -sfT "$JAVA_HOME" /usr/java/latest; 	for bin in "$JAVA_HOME/bin/"*; do 		base="$(basename "$bin")"; 		[ ! -e "/usr/bin/$base" ]; 		alternatives --install "/usr/bin/$base" "$base" "$bin" 20000; 	done; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Sat, 12 Dec 2026 00:02:14 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:4a474cbbca80fa79ddefce1764b3aa5f49f1e6c350252e3391087ea4257b587a`  
		Last Modified: Mon, 07 Dec 2026 22:32:31 GMT  
		Size: 40.0 MB (39951927 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b936b0c2dbf3c66dbca524e74e46e0cb66351a2decf5c1409f03a97ae7b0875c`  
		Last Modified: Sat, 12 Dec 2026 00:02:40 GMT  
		Size: 38.3 MB (38303459 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:986e40ddc15c1b185466c51748d92012a4e08c24313b6cf629413718d6302fc2`  
		Last Modified: Sat, 12 Dec 2026 00:02:44 GMT  
		Size: 244.7 MB (244664071 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:28-ea-28-jdk-oraclelinux9` - unknown; unknown

```console
$ docker pull openjdk@sha256:f7b0ffa3d0b2d7cd82d61ad95adeabdbd9de2205882e7e87dda7b30de089c6cd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3654219 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:692a2823e0b07a8409619b7ac717c448eae04984e2a75965b3281fccc64ee937`

```dockerfile
```

-	Layers:
	-	`sha256:af1e1c38c54d9ebaf390c61cce95edb358e8ffe487049e134cf6f1ea4738a31b`  
		Last Modified: Sat, 12 Dec 2026 00:02:38 GMT  
		Size: 3.6 MB (3638876 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1e7ee4f517900db06d357d6a7630d73bbb246436994816ab8764973c30bbd642`  
		Last Modified: Sat, 12 Dec 2026 00:02:38 GMT  
		Size: 15.3 KB (15343 bytes)  
		MIME: application/vnd.in-toto+json

### `openjdk:28-ea-28-jdk-oraclelinux9` - linux; arm64 variant v8

```console
$ docker pull openjdk@sha256:72aa114ab55b28dfc9256d62f752208771a2c27706058d5353a7e545df359926
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **319.9 MB (319873553 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0d80660c13adbe27c33e0b97130b916a5cb574ff3784e017518598b0dd0fe7a3`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 07 Dec 2026 22:32:08 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:32:08 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:03:09 GMT
RUN set -eux; 	microdnf install 		gzip 		tar 				binutils 		freetype fontconfig 	; 	microdnf clean all # buildkit
# Sat, 12 Dec 2026 00:03:25 GMT
ENV JAVA_HOME=/usr/java/openjdk-28
# Sat, 12 Dec 2026 00:03:25 GMT
ENV PATH=/usr/java/openjdk-28/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 12 Dec 2026 00:03:25 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:03:25 GMT
ENV JAVA_VERSION=28-ea+28
# Sat, 12 Dec 2026 00:03:25 GMT
RUN set -eux; 		arch="$(rpm --query --queryformat='%{ARCH}' rpm)"; 	case "$arch" in 		'x86_64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/28/GPL/openjdk-28-ea+28_linux-x64_bin.tar.gz'; 			downloadSha256='f5a9ad11616217b0a5da48437b330a613c7cae7b263365fc48ae068feedd7133'; 			;; 		'aarch64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/28/GPL/openjdk-28-ea+28_linux-aarch64_bin.tar.gz'; 			downloadSha256='ac20666c381e279e96f533339329624d7b342dd8ff78c3c8222a3572bb6982bc'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		curl -fL -o openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		rm -rf "$JAVA_HOME/lib/security/cacerts"; 	ln -sT /etc/pki/ca-trust/extracted/java/cacerts "$JAVA_HOME/lib/security/cacerts"; 		ln -sfT "$JAVA_HOME" /usr/java/default; 	ln -sfT "$JAVA_HOME" /usr/java/latest; 	for bin in "$JAVA_HOME/bin/"*; do 		base="$(basename "$bin")"; 		[ ! -e "/usr/bin/$base" ]; 		alternatives --install "/usr/bin/$base" "$base" "$bin" 20000; 	done; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Sat, 12 Dec 2026 00:03:25 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:62f85b6755ec6f13c7895593591da9fd105b2a1fa3b8bae8ca76285a6db9475d`  
		Last Modified: Mon, 07 Dec 2026 22:32:19 GMT  
		Size: 38.5 MB (38487528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3b39ca6847ad6874053881e708c4034f359cb31aa1a84ee253b70d4d9e8f7e1b`  
		Last Modified: Sat, 12 Dec 2026 00:03:51 GMT  
		Size: 38.7 MB (38692599 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8a5681a8744b9771945807c537c11cb04c0a5aca0ae90783a510a2640b0f0d59`  
		Last Modified: Sat, 12 Dec 2026 00:03:55 GMT  
		Size: 242.7 MB (242693426 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:28-ea-28-jdk-oraclelinux9` - unknown; unknown

```console
$ docker pull openjdk@sha256:937b6adff6518a19bb4d1175594a34564a620dde47fdc00105c41c8b169b7868
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3651948 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:81e665be1a2679f45be27e5bd04bebfeb6a59e3503d47c1d8d261f8954efc4d1`

```dockerfile
```

-	Layers:
	-	`sha256:e810825db0a3de3112e4a1e369f6cabbb69bb15574cb5bbad3f620c595d02c70`  
		Last Modified: Sat, 12 Dec 2026 00:03:50 GMT  
		Size: 3.6 MB (3636486 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d0ae853f2b11cc7aff0f9b9def676737706646d9627578c25e1fba9deb084bac`  
		Last Modified: Sat, 12 Dec 2026 00:03:49 GMT  
		Size: 15.5 KB (15462 bytes)  
		MIME: application/vnd.in-toto+json
