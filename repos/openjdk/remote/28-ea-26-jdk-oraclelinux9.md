## `openjdk:28-ea-26-jdk-oraclelinux9`

```console
$ docker pull openjdk@sha256:f13d2a1a89b64f25e1028faf35df65f93de3fe7c1c86bd27cca885a0ad524a5f
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `openjdk:28-ea-26-jdk-oraclelinux9` - linux; amd64

```console
$ docker pull openjdk@sha256:0a698cfae286c6caa7feba0375764e62be1ce090079a95b73527ee4dc33cee81
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **322.9 MB (322879262 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d86a597b73451cebe8f0357e0ddc9fd4c3f34a4f81380a4a7186b76b8dd1e86a`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 23 Nov 2026 23:28:05 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 23 Nov 2026 23:28:05 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 22:34:17 GMT
RUN set -eux; 	microdnf install 		gzip 		tar 				binutils 		freetype fontconfig 	; 	microdnf clean all # buildkit
# Mon, 30 Nov 2026 22:34:32 GMT
ENV JAVA_HOME=/usr/java/openjdk-28
# Mon, 30 Nov 2026 22:34:32 GMT
ENV PATH=/usr/java/openjdk-28/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 22:34:32 GMT
ENV LANG=C.UTF-8
# Mon, 30 Nov 2026 22:34:32 GMT
ENV JAVA_VERSION=28-ea+26
# Mon, 30 Nov 2026 22:34:32 GMT
RUN set -eux; 		arch="$(rpm --query --queryformat='%{ARCH}' rpm)"; 	case "$arch" in 		'x86_64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/26/GPL/openjdk-28-ea+26_linux-x64_bin.tar.gz'; 			downloadSha256='6f8e6ab917f233ae3a880a6b6cb8a68489fcbce4778f322682b590871304147d'; 			;; 		'aarch64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/26/GPL/openjdk-28-ea+26_linux-aarch64_bin.tar.gz'; 			downloadSha256='fa7e3ae733d48156fb94880a17731b3799b845961f371da75817b2a9d42ad63a'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		curl -fL -o openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		rm -rf "$JAVA_HOME/lib/security/cacerts"; 	ln -sT /etc/pki/ca-trust/extracted/java/cacerts "$JAVA_HOME/lib/security/cacerts"; 		ln -sfT "$JAVA_HOME" /usr/java/default; 	ln -sfT "$JAVA_HOME" /usr/java/latest; 	for bin in "$JAVA_HOME/bin/"*; do 		base="$(basename "$bin")"; 		[ ! -e "/usr/bin/$base" ]; 		alternatives --install "/usr/bin/$base" "$base" "$bin" 20000; 	done; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Mon, 30 Nov 2026 22:34:32 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:33862e5ceb0800fad63d1008add0a685c61ff1cfa22e73c813a4c9c69a6ad49d`  
		Last Modified: Mon, 23 Nov 2026 23:28:16 GMT  
		Size: 40.0 MB (39952172 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:79512b23bc1c634fce3aafcd34a927a04a377f2dfe4a33f8aaa95c028a34e8b2`  
		Last Modified: Mon, 30 Nov 2026 22:35:00 GMT  
		Size: 38.3 MB (38303159 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:03e873f76f3758d77d4a7d96a1c84949c9c2ae215b33ff3c0986ab34678c8d87`  
		Last Modified: Mon, 30 Nov 2026 22:35:04 GMT  
		Size: 244.6 MB (244623931 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:28-ea-26-jdk-oraclelinux9` - unknown; unknown

```console
$ docker pull openjdk@sha256:1c7be9538f24b91696b5286979b7531c6123e2cdb8f1f4dd21d1cc15f1aed5f7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3654203 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e4e05c69eb595cf3aaba198b9c1141fe272b8f21b8a4a196438490e99dab6502`

```dockerfile
```

-	Layers:
	-	`sha256:5bcaa0a2c790a0b47672cc769b1e79e52c00ec288d1134d8f401b4a368ef4ea0`  
		Last Modified: Mon, 30 Nov 2026 22:34:58 GMT  
		Size: 3.6 MB (3638860 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4b408bd64569ec3b2946b78694ffd0ac2eda3d2aa159824acf3eadfc0af3c9ab`  
		Last Modified: Mon, 30 Nov 2026 22:34:58 GMT  
		Size: 15.3 KB (15343 bytes)  
		MIME: application/vnd.in-toto+json

### `openjdk:28-ea-26-jdk-oraclelinux9` - linux; arm64 variant v8

```console
$ docker pull openjdk@sha256:941eb30a8899ca305cdcedb153869e96f15863dbe93cf2dccfa2e7444c7538ab
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **319.8 MB (319810279 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e8693603edd90ced59a92cd251bc226d07c497b78c825440ce5550c7a785b3bc`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 23 Nov 2026 23:26:56 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 23 Nov 2026 23:26:56 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 22:35:34 GMT
RUN set -eux; 	microdnf install 		gzip 		tar 				binutils 		freetype fontconfig 	; 	microdnf clean all # buildkit
# Mon, 30 Nov 2026 22:35:49 GMT
ENV JAVA_HOME=/usr/java/openjdk-28
# Mon, 30 Nov 2026 22:35:49 GMT
ENV PATH=/usr/java/openjdk-28/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 22:35:49 GMT
ENV LANG=C.UTF-8
# Mon, 30 Nov 2026 22:35:49 GMT
ENV JAVA_VERSION=28-ea+26
# Mon, 30 Nov 2026 22:35:49 GMT
RUN set -eux; 		arch="$(rpm --query --queryformat='%{ARCH}' rpm)"; 	case "$arch" in 		'x86_64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/26/GPL/openjdk-28-ea+26_linux-x64_bin.tar.gz'; 			downloadSha256='6f8e6ab917f233ae3a880a6b6cb8a68489fcbce4778f322682b590871304147d'; 			;; 		'aarch64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/26/GPL/openjdk-28-ea+26_linux-aarch64_bin.tar.gz'; 			downloadSha256='fa7e3ae733d48156fb94880a17731b3799b845961f371da75817b2a9d42ad63a'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		curl -fL -o openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		rm -rf "$JAVA_HOME/lib/security/cacerts"; 	ln -sT /etc/pki/ca-trust/extracted/java/cacerts "$JAVA_HOME/lib/security/cacerts"; 		ln -sfT "$JAVA_HOME" /usr/java/default; 	ln -sfT "$JAVA_HOME" /usr/java/latest; 	for bin in "$JAVA_HOME/bin/"*; do 		base="$(basename "$bin")"; 		[ ! -e "/usr/bin/$base" ]; 		alternatives --install "/usr/bin/$base" "$base" "$bin" 20000; 	done; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Mon, 30 Nov 2026 22:35:49 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:417cdca15a600d512dcff11d2b366223724adbe60562114464784b1662bee681`  
		Last Modified: Mon, 23 Nov 2026 23:27:06 GMT  
		Size: 38.5 MB (38494185 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ac8bae388b2df6f1b2b50f039be958cd99e111228432d74d1523b2aa4dcafef4`  
		Last Modified: Mon, 30 Nov 2026 22:36:15 GMT  
		Size: 38.7 MB (38697220 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f549bdf42a6e494a0dfe4f9c088f91b9b84878264653d9928ed278ebd860cccc`  
		Last Modified: Mon, 30 Nov 2026 22:36:19 GMT  
		Size: 242.6 MB (242618874 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:28-ea-26-jdk-oraclelinux9` - unknown; unknown

```console
$ docker pull openjdk@sha256:442f3a3eaf0eef2087928ed18da2274e5278546795851f0da3a9dedcbf6c4b20
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3651931 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b3ded14016c7eb40973f99d45c2a34973e490e417f86ecd0276291fe68fae4c9`

```dockerfile
```

-	Layers:
	-	`sha256:ccb473fb5041a576116708865682766e2ca1565b14066c7ee41f38bdc12285b0`  
		Last Modified: Mon, 30 Nov 2026 22:36:14 GMT  
		Size: 3.6 MB (3636470 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:72a0665221e4fc7d87d00847871c7da9478ebcb45997ac37ed83ce0436ef624f`  
		Last Modified: Mon, 30 Nov 2026 22:36:13 GMT  
		Size: 15.5 KB (15461 bytes)  
		MIME: application/vnd.in-toto+json
