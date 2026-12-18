## `openjdk:28-ea-29-jdk-oraclelinux9`

```console
$ docker pull openjdk@sha256:abe8a00a1cb136f9cd908687e65b5b0823fec5dbe28a61b50093e74abf6995b5
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `openjdk:28-ea-29-jdk-oraclelinux9` - linux; amd64

```console
$ docker pull openjdk@sha256:a4ef5f89d923818ace3879b87e4ffe5c2f306a51d5823bd6e79a96d8b8c39d48
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **323.0 MB (322950243 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0c49285d7b8779e2fb0a9646401347f80116cf72df99ec01cfe9713b3e163f6e`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 14 Dec 2026 21:42:28 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:42:28 GMT
CMD ["/bin/bash"]
# Fri, 18 Dec 2026 22:30:54 GMT
RUN set -eux; 	microdnf install 		gzip 		tar 				binutils 		freetype fontconfig 	; 	microdnf clean all # buildkit
# Fri, 18 Dec 2026 22:31:05 GMT
ENV JAVA_HOME=/usr/java/openjdk-28
# Fri, 18 Dec 2026 22:31:05 GMT
ENV PATH=/usr/java/openjdk-28/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 18 Dec 2026 22:31:05 GMT
ENV LANG=C.UTF-8
# Fri, 18 Dec 2026 22:31:05 GMT
ENV JAVA_VERSION=28-ea+29
# Fri, 18 Dec 2026 22:31:05 GMT
RUN set -eux; 		arch="$(rpm --query --queryformat='%{ARCH}' rpm)"; 	case "$arch" in 		'x86_64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/29/GPL/openjdk-28-ea+29_linux-x64_bin.tar.gz'; 			downloadSha256='d7ae4b5a940e6b4f9c52ce67dad2c41041c205e22e722353c4b9b6c5873a1dd1'; 			;; 		'aarch64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/29/GPL/openjdk-28-ea+29_linux-aarch64_bin.tar.gz'; 			downloadSha256='197e4b403dcd22b27d3fd020db8e7495063793898da92f49bfaeafba1286c546'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		curl -fL -o openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		rm -rf "$JAVA_HOME/lib/security/cacerts"; 	ln -sT /etc/pki/ca-trust/extracted/java/cacerts "$JAVA_HOME/lib/security/cacerts"; 		ln -sfT "$JAVA_HOME" /usr/java/default; 	ln -sfT "$JAVA_HOME" /usr/java/latest; 	for bin in "$JAVA_HOME/bin/"*; do 		base="$(basename "$bin")"; 		[ ! -e "/usr/bin/$base" ]; 		alternatives --install "/usr/bin/$base" "$base" "$bin" 20000; 	done; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Fri, 18 Dec 2026 22:31:05 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:4eb041f1c0c8a84ff64a31e9eb70404de31b9a7f71b064cbf302751460a86cb0`  
		Last Modified: Mon, 14 Dec 2026 21:42:39 GMT  
		Size: 40.0 MB (39958269 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a1d7648ed48ec0e178f6b838def4f13aed798233e3f430b38e8fe93a60e6e965`  
		Last Modified: Fri, 18 Dec 2026 22:31:54 GMT  
		Size: 38.3 MB (38307867 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ebbdcc2ff3dad15a40be1be5cb3e87cebb82c548b2bfd2f692f4c9cbd4d09bdb`  
		Last Modified: Fri, 18 Dec 2026 22:31:58 GMT  
		Size: 244.7 MB (244684107 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:28-ea-29-jdk-oraclelinux9` - unknown; unknown

```console
$ docker pull openjdk@sha256:d482da32bc79cdda24547134dd9d260ea83cfec60f91fb627fb27ba94569edb2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3694321 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4f9ff370060b7a70a5f0c16908e3da765c639a7bc06014eabf6299b238611a44`

```dockerfile
```

-	Layers:
	-	`sha256:8d5707d59a97b88962733beabab0717fb39ca16d17ad349b641b5fe7ec4e8974`  
		Last Modified: Fri, 18 Dec 2026 22:31:53 GMT  
		Size: 3.7 MB (3678978 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d0ecb6bad620a76a12fad705f4b21d6b21fcd9230d38d21edbe06fd663acc002`  
		Last Modified: Fri, 18 Dec 2026 22:31:52 GMT  
		Size: 15.3 KB (15343 bytes)  
		MIME: application/vnd.in-toto+json

### `openjdk:28-ea-29-jdk-oraclelinux9` - linux; arm64 variant v8

```console
$ docker pull openjdk@sha256:cc3384a25cb035bef487d1af02492dada9c4580454f2bd55d81b188a85011147
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **319.9 MB (319887627 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:00b26e66c90a746e7fd432be522f03fe09f51bb4207811755b2bde9083403530`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 14 Dec 2026 21:38:32 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:38:32 GMT
CMD ["/bin/bash"]
# Fri, 18 Dec 2026 22:31:11 GMT
RUN set -eux; 	microdnf install 		gzip 		tar 				binutils 		freetype fontconfig 	; 	microdnf clean all # buildkit
# Fri, 18 Dec 2026 22:31:23 GMT
ENV JAVA_HOME=/usr/java/openjdk-28
# Fri, 18 Dec 2026 22:31:23 GMT
ENV PATH=/usr/java/openjdk-28/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 18 Dec 2026 22:31:23 GMT
ENV LANG=C.UTF-8
# Fri, 18 Dec 2026 22:31:23 GMT
ENV JAVA_VERSION=28-ea+29
# Fri, 18 Dec 2026 22:31:23 GMT
RUN set -eux; 		arch="$(rpm --query --queryformat='%{ARCH}' rpm)"; 	case "$arch" in 		'x86_64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/29/GPL/openjdk-28-ea+29_linux-x64_bin.tar.gz'; 			downloadSha256='d7ae4b5a940e6b4f9c52ce67dad2c41041c205e22e722353c4b9b6c5873a1dd1'; 			;; 		'aarch64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/29/GPL/openjdk-28-ea+29_linux-aarch64_bin.tar.gz'; 			downloadSha256='197e4b403dcd22b27d3fd020db8e7495063793898da92f49bfaeafba1286c546'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		curl -fL -o openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		rm -rf "$JAVA_HOME/lib/security/cacerts"; 	ln -sT /etc/pki/ca-trust/extracted/java/cacerts "$JAVA_HOME/lib/security/cacerts"; 		ln -sfT "$JAVA_HOME" /usr/java/default; 	ln -sfT "$JAVA_HOME" /usr/java/latest; 	for bin in "$JAVA_HOME/bin/"*; do 		base="$(basename "$bin")"; 		[ ! -e "/usr/bin/$base" ]; 		alternatives --install "/usr/bin/$base" "$base" "$bin" 20000; 	done; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Fri, 18 Dec 2026 22:31:23 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:6ac34b1bff8e77aeed4f496c3ad378a102cb887afd504337ef2e502151e4eded`  
		Last Modified: Mon, 14 Dec 2026 21:38:42 GMT  
		Size: 38.5 MB (38493633 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d79a8261f6e913ae82d650cec480efc53af00fdf24225ec5bcda8d5de170ae1d`  
		Last Modified: Fri, 18 Dec 2026 22:32:15 GMT  
		Size: 38.7 MB (38698192 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a70953dd5899ad412ed51184ebddb3a36947457758af9bb9290ae16e49e19c71`  
		Last Modified: Fri, 18 Dec 2026 22:32:19 GMT  
		Size: 242.7 MB (242695802 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:28-ea-29-jdk-oraclelinux9` - unknown; unknown

```console
$ docker pull openjdk@sha256:438507e9e465fc3db5a60da7f39d12a9e84b348ae14936a8c85d955e73d978e3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3692050 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bc0d0c20a8806129a4a445c88feb46233ff8535317f8804b8b4acb86faf2c2eb`

```dockerfile
```

-	Layers:
	-	`sha256:e837a734758c70fefde74c6f8da11a83c58036d098e287532251ebf36e6ca57a`  
		Last Modified: Fri, 18 Dec 2026 22:32:14 GMT  
		Size: 3.7 MB (3676588 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f6a6f960ec3fc8ad70733eb63dbfe9da8574db0c126f88e1d6be4ce4adc304c6`  
		Last Modified: Fri, 18 Dec 2026 22:32:13 GMT  
		Size: 15.5 KB (15462 bytes)  
		MIME: application/vnd.in-toto+json
