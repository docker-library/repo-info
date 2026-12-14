## `openjdk:28-ea-28-jdk-oraclelinux10`

```console
$ docker pull openjdk@sha256:c269730f63d5af0601fb3e67a64b3560183d0ddbbf63d69988ec34fed4fcb195
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `openjdk:28-ea-28-jdk-oraclelinux10` - linux; amd64

```console
$ docker pull openjdk@sha256:d6160324f4be850cd0fd3c521b30123cd8a6346a1598c3603a4aaec84d8a66f0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **322.1 MB (322052234 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3507a0df61bdd24fcdc1a5b5d1f4c7c4496b08c0e2f02a41e2d5b7cd900f8f14`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 14 Dec 2026 21:42:30 GMT
ADD oraclelinux-10-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:42:30 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:09:53 GMT
RUN set -eux; 	microdnf install 		gzip 		tar 				binutils 		freetype fontconfig 		dejavu-sans-fonts 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:10:04 GMT
ENV JAVA_HOME=/usr/java/openjdk-28
# Mon, 14 Dec 2026 22:10:04 GMT
ENV PATH=/usr/java/openjdk-28/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 14 Dec 2026 22:10:04 GMT
ENV LANG=C.UTF-8
# Mon, 14 Dec 2026 22:10:04 GMT
ENV JAVA_VERSION=28-ea+28
# Mon, 14 Dec 2026 22:10:04 GMT
RUN set -eux; 		arch="$(rpm --query --queryformat='%{ARCH}' rpm)"; 	case "$arch" in 		'x86_64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/28/GPL/openjdk-28-ea+28_linux-x64_bin.tar.gz'; 			downloadSha256='f5a9ad11616217b0a5da48437b330a613c7cae7b263365fc48ae068feedd7133'; 			;; 		'aarch64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/28/GPL/openjdk-28-ea+28_linux-aarch64_bin.tar.gz'; 			downloadSha256='ac20666c381e279e96f533339329624d7b342dd8ff78c3c8222a3572bb6982bc'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		curl -fL -o openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		rm -rf "$JAVA_HOME/lib/security/cacerts"; 	ln -sT /etc/pki/ca-trust/extracted/java/cacerts "$JAVA_HOME/lib/security/cacerts"; 		ln -sfT "$JAVA_HOME" /usr/java/default; 	ln -sfT "$JAVA_HOME" /usr/java/latest; 	for bin in "$JAVA_HOME/bin/"*; do 		base="$(basename "$bin")"; 		[ ! -e "/usr/bin/$base" ]; 		alternatives --install "/usr/bin/$base" "$base" "$bin" 20000; 	done; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Mon, 14 Dec 2026 22:10:04 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:0bd7b6466723e6a788be5c59fbd0a8c6559c0ce577b80ade61c8d245e3b2553f`  
		Last Modified: Mon, 14 Dec 2026 21:42:41 GMT  
		Size: 37.7 MB (37670539 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aa56cff56f91d9b37df47688412b771140838ad38427ef6b38b6a550e6932817`  
		Last Modified: Mon, 14 Dec 2026 22:10:28 GMT  
		Size: 39.7 MB (39717449 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2413120a44654afd7bcc5893bc7ba87bf03bcf9b9c58317a66c050a7205eaa4e`  
		Last Modified: Mon, 14 Dec 2026 22:10:31 GMT  
		Size: 244.7 MB (244664246 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:28-ea-28-jdk-oraclelinux10` - unknown; unknown

```console
$ docker pull openjdk@sha256:821c74eb99e7e3735183bcfc5fef7102f87d682d8f11183c005c8886576c4187
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2397190 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8db13c330222f80454883b4ceace0f01274d242f5bef5e48952387abe1aace47`

```dockerfile
```

-	Layers:
	-	`sha256:e5129cfbb504f20fa025ec9a628b082e8698389f9a2844ef94f4944bfb85d6a2`  
		Last Modified: Mon, 14 Dec 2026 22:10:26 GMT  
		Size: 2.4 MB (2378726 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c234e0431c7414c43451e4ea35a092002d93dc9322eaeaf4f97e4afd85bc234a`  
		Last Modified: Mon, 14 Dec 2026 22:10:26 GMT  
		Size: 18.5 KB (18464 bytes)  
		MIME: application/vnd.in-toto+json

### `openjdk:28-ea-28-jdk-oraclelinux10` - linux; arm64 variant v8

```console
$ docker pull openjdk@sha256:bcf330800ef5c158f93a48141d80deb67db0446c78ee2cfae1299611ff69155d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **318.6 MB (318601920 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b1a31dfbefb8e7d052c0ec4670ebbac63ecf2747f082bb49ef8b740a366373c1`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 14 Dec 2026 21:37:46 GMT
ADD oraclelinux-10-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:37:46 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:10:14 GMT
RUN set -eux; 	microdnf install 		gzip 		tar 				binutils 		freetype fontconfig 		dejavu-sans-fonts 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:10:28 GMT
ENV JAVA_HOME=/usr/java/openjdk-28
# Mon, 14 Dec 2026 22:10:28 GMT
ENV PATH=/usr/java/openjdk-28/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 14 Dec 2026 22:10:28 GMT
ENV LANG=C.UTF-8
# Mon, 14 Dec 2026 22:10:28 GMT
ENV JAVA_VERSION=28-ea+28
# Mon, 14 Dec 2026 22:10:28 GMT
RUN set -eux; 		arch="$(rpm --query --queryformat='%{ARCH}' rpm)"; 	case "$arch" in 		'x86_64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/28/GPL/openjdk-28-ea+28_linux-x64_bin.tar.gz'; 			downloadSha256='f5a9ad11616217b0a5da48437b330a613c7cae7b263365fc48ae068feedd7133'; 			;; 		'aarch64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/28/GPL/openjdk-28-ea+28_linux-aarch64_bin.tar.gz'; 			downloadSha256='ac20666c381e279e96f533339329624d7b342dd8ff78c3c8222a3572bb6982bc'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		curl -fL -o openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		rm -rf "$JAVA_HOME/lib/security/cacerts"; 	ln -sT /etc/pki/ca-trust/extracted/java/cacerts "$JAVA_HOME/lib/security/cacerts"; 		ln -sfT "$JAVA_HOME" /usr/java/default; 	ln -sfT "$JAVA_HOME" /usr/java/latest; 	for bin in "$JAVA_HOME/bin/"*; do 		base="$(basename "$bin")"; 		[ ! -e "/usr/bin/$base" ]; 		alternatives --install "/usr/bin/$base" "$base" "$bin" 20000; 	done; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Mon, 14 Dec 2026 22:10:28 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:9bc4e977147c937f2dade90238abaa95c7eb9dc4003f7c5bdace1243d9fe6d1c`  
		Last Modified: Mon, 14 Dec 2026 21:37:56 GMT  
		Size: 36.1 MB (36132588 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:94af5b71e44cc25c63a4f81d6e3356bad583273966a9bc5060523ffcab0a8820`  
		Last Modified: Mon, 14 Dec 2026 22:10:54 GMT  
		Size: 39.8 MB (39775847 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:92a7dd9aa645eb5fc54b20f2d5e73b0aabdd71869581acfa51e283de1dd4c86e`  
		Last Modified: Mon, 14 Dec 2026 22:11:02 GMT  
		Size: 242.7 MB (242693485 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:28-ea-28-jdk-oraclelinux10` - unknown; unknown

```console
$ docker pull openjdk@sha256:0cde374b42fa0b3fe67e0f10d122767c26fe98413cb8e40be756c974365c2abb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2396932 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:67d1c591da3b77f03b5deafbb9561c3b26ef24f7a3f03b23c53a399c1a2e0c8e`

```dockerfile
```

-	Layers:
	-	`sha256:7ba946d321f594381670de444d74f9bf8423fb1f364930531f8064d1833c51c0`  
		Last Modified: Mon, 14 Dec 2026 22:10:53 GMT  
		Size: 2.4 MB (2378254 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:18a06314ba79fd0024bdc0b1b3ceed3fd10f4dc9cae4800bffbd500c30a521e8`  
		Last Modified: Mon, 14 Dec 2026 22:10:52 GMT  
		Size: 18.7 KB (18678 bytes)  
		MIME: application/vnd.in-toto+json
