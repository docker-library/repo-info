## `openjdk:28-ea-29-jdk-oraclelinux10`

```console
$ docker pull openjdk@sha256:857fdf54b73078a57d57c62eeefc9862eb93cf865d6e694d23389c3a089669ad
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `openjdk:28-ea-29-jdk-oraclelinux10` - linux; amd64

```console
$ docker pull openjdk@sha256:987da2b3ef20604d91013a8bac2d675c04848571055f23029ea2b43f9402765d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **322.1 MB (322082378 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2e5fbe719ffcecc1496b7f88953db66de56595957d8051a72f02975f9089f113`
-	Default Command: `["jshell"]`

```dockerfile
# Tue, 22 Dec 2026 01:06:23 GMT
ADD oraclelinux-10-slim-amd64-rootfs.tar.xz / # buildkit
# Tue, 22 Dec 2026 01:06:23 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 02:15:35 GMT
RUN set -eux; 	microdnf install 		gzip 		tar 				binutils 		freetype fontconfig 		dejavu-sans-fonts 	; 	microdnf clean all # buildkit
# Tue, 22 Dec 2026 02:15:47 GMT
ENV JAVA_HOME=/usr/java/openjdk-28
# Tue, 22 Dec 2026 02:15:47 GMT
ENV PATH=/usr/java/openjdk-28/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 22 Dec 2026 02:15:47 GMT
ENV LANG=C.UTF-8
# Tue, 22 Dec 2026 02:15:47 GMT
ENV JAVA_VERSION=28-ea+29
# Tue, 22 Dec 2026 02:15:47 GMT
RUN set -eux; 		arch="$(rpm --query --queryformat='%{ARCH}' rpm)"; 	case "$arch" in 		'x86_64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/29/GPL/openjdk-28-ea+29_linux-x64_bin.tar.gz'; 			downloadSha256='d7ae4b5a940e6b4f9c52ce67dad2c41041c205e22e722353c4b9b6c5873a1dd1'; 			;; 		'aarch64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/29/GPL/openjdk-28-ea+29_linux-aarch64_bin.tar.gz'; 			downloadSha256='197e4b403dcd22b27d3fd020db8e7495063793898da92f49bfaeafba1286c546'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		curl -fL -o openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		rm -rf "$JAVA_HOME/lib/security/cacerts"; 	ln -sT /etc/pki/ca-trust/extracted/java/cacerts "$JAVA_HOME/lib/security/cacerts"; 		ln -sfT "$JAVA_HOME" /usr/java/default; 	ln -sfT "$JAVA_HOME" /usr/java/latest; 	for bin in "$JAVA_HOME/bin/"*; do 		base="$(basename "$bin")"; 		[ ! -e "/usr/bin/$base" ]; 		alternatives --install "/usr/bin/$base" "$base" "$bin" 20000; 	done; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Tue, 22 Dec 2026 02:15:47 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:372db0471bf554637392ee972efdc5d9087eb8b08b8ef768f8db20199496fde3`  
		Last Modified: Tue, 22 Dec 2026 01:06:37 GMT  
		Size: 37.7 MB (37669054 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4892c4078c30089d697f0858834058107b6c89f83b382bb446d8d470864c94c3`  
		Last Modified: Tue, 22 Dec 2026 02:16:43 GMT  
		Size: 39.7 MB (39729232 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:010d016d91d4479efef72b49d9349b8b57e8a01fe25980a2d9547a9d6df51784`  
		Last Modified: Tue, 22 Dec 2026 02:16:46 GMT  
		Size: 244.7 MB (244684092 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:28-ea-29-jdk-oraclelinux10` - unknown; unknown

```console
$ docker pull openjdk@sha256:e7da7408d0bfd31f177f35b7e5ad1a521d1e93ed6e4a428efff83bd3e1da22df
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2432551 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7788a8d266d092d2b8fa0e26c42e7389139c92593e8ca9aa3b4727d6e9034a32`

```dockerfile
```

-	Layers:
	-	`sha256:6c4820c00b659744a950e501d8947185286f8183d83422840975c288b16ed9f8`  
		Last Modified: Tue, 22 Dec 2026 02:16:41 GMT  
		Size: 2.4 MB (2414087 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3b433a361a4fcceca9108ebb5f0b8dc6656239d1b7ab9bbc8df70a7e98e8580e`  
		Last Modified: Tue, 22 Dec 2026 02:16:41 GMT  
		Size: 18.5 KB (18464 bytes)  
		MIME: application/vnd.in-toto+json

### `openjdk:28-ea-29-jdk-oraclelinux10` - linux; arm64 variant v8

```console
$ docker pull openjdk@sha256:9cfa3451f5e90f5c30837c9d5f4f47b80cdfd3131b6938aed4b9e17924ecaad3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **318.6 MB (318616202 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a8faf553dd2c38830b3c30ae6767d16480bbe005df4f59427ff8a13e143b0fa2`
-	Default Command: `["jshell"]`

```dockerfile
# Tue, 22 Dec 2026 01:07:14 GMT
ADD oraclelinux-10-slim-arm64v8-rootfs.tar.xz / # buildkit
# Tue, 22 Dec 2026 01:07:14 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 02:15:54 GMT
RUN set -eux; 	microdnf install 		gzip 		tar 				binutils 		freetype fontconfig 		dejavu-sans-fonts 	; 	microdnf clean all # buildkit
# Tue, 22 Dec 2026 02:16:06 GMT
ENV JAVA_HOME=/usr/java/openjdk-28
# Tue, 22 Dec 2026 02:16:06 GMT
ENV PATH=/usr/java/openjdk-28/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 22 Dec 2026 02:16:06 GMT
ENV LANG=C.UTF-8
# Tue, 22 Dec 2026 02:16:06 GMT
ENV JAVA_VERSION=28-ea+29
# Tue, 22 Dec 2026 02:16:06 GMT
RUN set -eux; 		arch="$(rpm --query --queryformat='%{ARCH}' rpm)"; 	case "$arch" in 		'x86_64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/29/GPL/openjdk-28-ea+29_linux-x64_bin.tar.gz'; 			downloadSha256='d7ae4b5a940e6b4f9c52ce67dad2c41041c205e22e722353c4b9b6c5873a1dd1'; 			;; 		'aarch64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/29/GPL/openjdk-28-ea+29_linux-aarch64_bin.tar.gz'; 			downloadSha256='197e4b403dcd22b27d3fd020db8e7495063793898da92f49bfaeafba1286c546'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		curl -fL -o openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		rm -rf "$JAVA_HOME/lib/security/cacerts"; 	ln -sT /etc/pki/ca-trust/extracted/java/cacerts "$JAVA_HOME/lib/security/cacerts"; 		ln -sfT "$JAVA_HOME" /usr/java/default; 	ln -sfT "$JAVA_HOME" /usr/java/latest; 	for bin in "$JAVA_HOME/bin/"*; do 		base="$(basename "$bin")"; 		[ ! -e "/usr/bin/$base" ]; 		alternatives --install "/usr/bin/$base" "$base" "$bin" 20000; 	done; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Tue, 22 Dec 2026 02:16:06 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:a8b2dbe724ff5275dce4a6c649a0d31243c6a1f41949e7c5315a944b9e81eecd`  
		Last Modified: Tue, 22 Dec 2026 01:07:28 GMT  
		Size: 36.1 MB (36131773 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3ccb7ee3d58b9241c25cfaa2b011e662d406144a799391508ceccce31a52d097`  
		Last Modified: Tue, 22 Dec 2026 02:17:06 GMT  
		Size: 39.8 MB (39788496 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d14663f1c7914770993d6017fcbf829c4aa69822914b6bb775f058e27d3aa0a9`  
		Last Modified: Tue, 22 Dec 2026 02:17:10 GMT  
		Size: 242.7 MB (242695933 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:28-ea-29-jdk-oraclelinux10` - unknown; unknown

```console
$ docker pull openjdk@sha256:ec1e5ec12728baebd2d21d2d9dff786fe5341add2e24c50965311e5b154d964c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2432294 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:82525767827502c1ad3c5931ce816c80ae92273d2740c5d6d5c7974981feaafe`

```dockerfile
```

-	Layers:
	-	`sha256:d395040e54ba57400485e0b89f0585ff232fadeffa838109d91bc8dc15b234e4`  
		Last Modified: Tue, 22 Dec 2026 02:17:04 GMT  
		Size: 2.4 MB (2413615 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5715be2fd64fe184f524653e929b9105cd5812c8a357f3965e62ca49b1e3d24c`  
		Last Modified: Tue, 22 Dec 2026 02:17:04 GMT  
		Size: 18.7 KB (18679 bytes)  
		MIME: application/vnd.in-toto+json
