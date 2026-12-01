## `openjdk:28-ea-26-jdk-oraclelinux10`

```console
$ docker pull openjdk@sha256:15631efe73282e7e0cecb4fb2be97d47807c1f95c787e924473b933dc35359e7
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `openjdk:28-ea-26-jdk-oraclelinux10` - linux; amd64

```console
$ docker pull openjdk@sha256:9ddf7bb368e1bf925206f38c24b6ab5a044cb78c9eaa83ac4df9fae588e648dd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **322.0 MB (321951383 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:53fdcc71708f22beb565eb435e900b3ab525c1ed7853ec1dfa5a045a38f29ebe`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 23 Nov 2026 23:26:49 GMT
ADD oraclelinux-10-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 23 Nov 2026 23:26:49 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 22:33:51 GMT
RUN set -eux; 	microdnf install 		gzip 		tar 				binutils 		freetype fontconfig 		dejavu-sans-fonts 	; 	microdnf clean all # buildkit
# Mon, 30 Nov 2026 22:34:05 GMT
ENV JAVA_HOME=/usr/java/openjdk-28
# Mon, 30 Nov 2026 22:34:05 GMT
ENV PATH=/usr/java/openjdk-28/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 22:34:05 GMT
ENV LANG=C.UTF-8
# Mon, 30 Nov 2026 22:34:05 GMT
ENV JAVA_VERSION=28-ea+26
# Mon, 30 Nov 2026 22:34:05 GMT
RUN set -eux; 		arch="$(rpm --query --queryformat='%{ARCH}' rpm)"; 	case "$arch" in 		'x86_64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/26/GPL/openjdk-28-ea+26_linux-x64_bin.tar.gz'; 			downloadSha256='6f8e6ab917f233ae3a880a6b6cb8a68489fcbce4778f322682b590871304147d'; 			;; 		'aarch64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/26/GPL/openjdk-28-ea+26_linux-aarch64_bin.tar.gz'; 			downloadSha256='fa7e3ae733d48156fb94880a17731b3799b845961f371da75817b2a9d42ad63a'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		curl -fL -o openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		rm -rf "$JAVA_HOME/lib/security/cacerts"; 	ln -sT /etc/pki/ca-trust/extracted/java/cacerts "$JAVA_HOME/lib/security/cacerts"; 		ln -sfT "$JAVA_HOME" /usr/java/default; 	ln -sfT "$JAVA_HOME" /usr/java/latest; 	for bin in "$JAVA_HOME/bin/"*; do 		base="$(basename "$bin")"; 		[ ! -e "/usr/bin/$base" ]; 		alternatives --install "/usr/bin/$base" "$base" "$bin" 20000; 	done; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Mon, 30 Nov 2026 22:34:05 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:e8357e9f1788d50d2e0070e1410e6f4f83befb65112b5c98f50518b6c919f036`  
		Last Modified: Mon, 23 Nov 2026 23:26:59 GMT  
		Size: 37.6 MB (37634047 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f89d626db29c2955288aa7e275d9a8057809d0f6402f76ca4d14d50767dba69b`  
		Last Modified: Mon, 30 Nov 2026 22:34:45 GMT  
		Size: 39.7 MB (39693310 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ee0ae329a6206ad2cb84c5b9d5e0b98a23e5dccc87eb7159fe794e0e8b186072`  
		Last Modified: Mon, 30 Nov 2026 22:34:51 GMT  
		Size: 244.6 MB (244624026 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:28-ea-26-jdk-oraclelinux10` - unknown; unknown

```console
$ docker pull openjdk@sha256:7240392cf17d1a606f1cd26665301cf03d18eafbd7a4116216cd56201f828aa3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2397044 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:443c920b2aed18845cb008310771464a6cc0e6e7f1a7109550ca7fe9f6c527dc`

```dockerfile
```

-	Layers:
	-	`sha256:f1d6d6b2200509bd6012e61193212fa847db24b410de4e210a3d14bc851157b1`  
		Last Modified: Mon, 30 Nov 2026 22:34:35 GMT  
		Size: 2.4 MB (2378580 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:09f9046b92932385aa1239ebc470423f08b66da9778c0727af89d6b5af5186a8`  
		Last Modified: Mon, 30 Nov 2026 22:34:33 GMT  
		Size: 18.5 KB (18464 bytes)  
		MIME: application/vnd.in-toto+json

### `openjdk:28-ea-26-jdk-oraclelinux10` - linux; arm64 variant v8

```console
$ docker pull openjdk@sha256:3df9c54eb2ecb8128b78767cf09671e1c3471987d8c2a84c946718901a51a068
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **318.5 MB (318470611 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ade638c534a18f2fb74718b336624ae240ab35a5662b2968051e13fe3a420245`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 23 Nov 2026 23:26:38 GMT
ADD oraclelinux-10-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 23 Nov 2026 23:26:38 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 22:33:02 GMT
RUN set -eux; 	microdnf install 		gzip 		tar 				binutils 		freetype fontconfig 		dejavu-sans-fonts 	; 	microdnf clean all # buildkit
# Mon, 30 Nov 2026 22:34:02 GMT
ENV JAVA_HOME=/usr/java/openjdk-28
# Mon, 30 Nov 2026 22:34:02 GMT
ENV PATH=/usr/java/openjdk-28/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 22:34:02 GMT
ENV LANG=C.UTF-8
# Mon, 30 Nov 2026 22:34:02 GMT
ENV JAVA_VERSION=28-ea+26
# Mon, 30 Nov 2026 22:34:02 GMT
RUN set -eux; 		arch="$(rpm --query --queryformat='%{ARCH}' rpm)"; 	case "$arch" in 		'x86_64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/26/GPL/openjdk-28-ea+26_linux-x64_bin.tar.gz'; 			downloadSha256='6f8e6ab917f233ae3a880a6b6cb8a68489fcbce4778f322682b590871304147d'; 			;; 		'aarch64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/26/GPL/openjdk-28-ea+26_linux-aarch64_bin.tar.gz'; 			downloadSha256='fa7e3ae733d48156fb94880a17731b3799b845961f371da75817b2a9d42ad63a'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		curl -fL -o openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		rm -rf "$JAVA_HOME/lib/security/cacerts"; 	ln -sT /etc/pki/ca-trust/extracted/java/cacerts "$JAVA_HOME/lib/security/cacerts"; 		ln -sfT "$JAVA_HOME" /usr/java/default; 	ln -sfT "$JAVA_HOME" /usr/java/latest; 	for bin in "$JAVA_HOME/bin/"*; do 		base="$(basename "$bin")"; 		[ ! -e "/usr/bin/$base" ]; 		alternatives --install "/usr/bin/$base" "$base" "$bin" 20000; 	done; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Mon, 30 Nov 2026 22:34:02 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:b8638bf1dd652500e04f45c2c4c7438e6674f38c50c59bd8901e6bb350edcd39`  
		Last Modified: Mon, 23 Nov 2026 23:26:48 GMT  
		Size: 36.1 MB (36097882 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3a64de8c66c2cc91f371f5a294553178d93d59a06f74565363ad458340a0c2a1`  
		Last Modified: Mon, 30 Nov 2026 22:34:28 GMT  
		Size: 39.8 MB (39753858 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:535f68753cbfce69e27947a8aca51ed9511c40ed2b73371a1e5984eb764c84a9`  
		Last Modified: Mon, 30 Nov 2026 22:34:32 GMT  
		Size: 242.6 MB (242618871 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:28-ea-26-jdk-oraclelinux10` - unknown; unknown

```console
$ docker pull openjdk@sha256:3b7214c46efa624d71e66635ded5cdf6a4b77a31ecd5f1879cf4894e9948133f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2396787 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3ca78643ff358decea33d47e868046af09d137cd30ae741ce59f23b1561f07bb`

```dockerfile
```

-	Layers:
	-	`sha256:e0cee897f7127cbea88d4ef6448531af9bbcab7e4518686822b003540572c5d5`  
		Last Modified: Mon, 30 Nov 2026 22:34:26 GMT  
		Size: 2.4 MB (2378108 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d1fe40c09276afb3240f92b3a266fb8aa4e561e8b2f310f61a2b9e7b4e642667`  
		Last Modified: Mon, 30 Nov 2026 22:34:26 GMT  
		Size: 18.7 KB (18679 bytes)  
		MIME: application/vnd.in-toto+json
