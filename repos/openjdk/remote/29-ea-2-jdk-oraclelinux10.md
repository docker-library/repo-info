## `openjdk:29-ea-2-jdk-oraclelinux10`

```console
$ docker pull openjdk@sha256:82b60a7d53f33214c856024d76dd3b1fd5af5080e87b05c48b1035a8dd2e4f31
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `openjdk:29-ea-2-jdk-oraclelinux10` - linux; amd64

```console
$ docker pull openjdk@sha256:bf550f753f85a5c68662be3c152e485e4f088eb842794cc47f4e00da2a142565
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **322.1 MB (322081818 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c0c487d25678886a37a63d069c538198126da3c17590825e3a146e5d29ecad42`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 14 Dec 2026 21:42:30 GMT
ADD oraclelinux-10-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:42:30 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:10:42 GMT
RUN set -eux; 	microdnf install 		gzip 		tar 				binutils 		freetype fontconfig 		dejavu-sans-fonts 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:10:56 GMT
ENV JAVA_HOME=/usr/java/openjdk-29
# Mon, 14 Dec 2026 22:10:56 GMT
ENV PATH=/usr/java/openjdk-29/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 14 Dec 2026 22:10:56 GMT
ENV LANG=C.UTF-8
# Mon, 14 Dec 2026 22:10:56 GMT
ENV JAVA_VERSION=29-ea+2
# Mon, 14 Dec 2026 22:10:56 GMT
RUN set -eux; 		arch="$(rpm --query --queryformat='%{ARCH}' rpm)"; 	case "$arch" in 		'x86_64') 			downloadUrl='https://download.java.net/java/early_access/jdk29/2/GPL/openjdk-29-ea+2_linux-x64_bin.tar.gz'; 			downloadSha256='deda6d29f123756691f9a0a11d358eb8dc1be37c53f76431c2ea2df32a58d542'; 			;; 		'aarch64') 			downloadUrl='https://download.java.net/java/early_access/jdk29/2/GPL/openjdk-29-ea+2_linux-aarch64_bin.tar.gz'; 			downloadSha256='0cbd960777f7d44b87a9313df07985953989d92d90babbeae48579109771e8bd'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		curl -fL -o openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		rm -rf "$JAVA_HOME/lib/security/cacerts"; 	ln -sT /etc/pki/ca-trust/extracted/java/cacerts "$JAVA_HOME/lib/security/cacerts"; 		ln -sfT "$JAVA_HOME" /usr/java/default; 	ln -sfT "$JAVA_HOME" /usr/java/latest; 	for bin in "$JAVA_HOME/bin/"*; do 		base="$(basename "$bin")"; 		[ ! -e "/usr/bin/$base" ]; 		alternatives --install "/usr/bin/$base" "$base" "$bin" 20000; 	done; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Mon, 14 Dec 2026 22:10:56 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:0bd7b6466723e6a788be5c59fbd0a8c6559c0ce577b80ade61c8d245e3b2553f`  
		Last Modified: Mon, 14 Dec 2026 21:42:41 GMT  
		Size: 37.7 MB (37670539 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e028917e66be30c63bdc42b6dedc58a27e579d8db9e3b369c146893a0dc67efe`  
		Last Modified: Mon, 14 Dec 2026 22:11:23 GMT  
		Size: 39.7 MB (39717468 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9fa8925947cb09c9b0dfe6ae38274ef1c8620dea80a485ded7d046ec3b6477e3`  
		Last Modified: Mon, 14 Dec 2026 22:11:26 GMT  
		Size: 244.7 MB (244693811 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:29-ea-2-jdk-oraclelinux10` - unknown; unknown

```console
$ docker pull openjdk@sha256:ecffffb40e8db50b1215bc88f0809eb3e908c3568857ae6fa6fd9ecccd7cdbc8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2397147 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5e19915801430d5fd05f22d7995c560585538e68bb1242f0017b2b871b176695`

```dockerfile
```

-	Layers:
	-	`sha256:f6a044f363c1d7492275d241a00aa254bd8d7e56fb71e6406e67e2b9e77d861c`  
		Last Modified: Mon, 14 Dec 2026 22:11:21 GMT  
		Size: 2.4 MB (2378708 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3feffb1a479c40fb8232efcf1730e992f3889076f184e9dc967025314951ba4d`  
		Last Modified: Mon, 14 Dec 2026 22:11:20 GMT  
		Size: 18.4 KB (18439 bytes)  
		MIME: application/vnd.in-toto+json

### `openjdk:29-ea-2-jdk-oraclelinux10` - linux; arm64 variant v8

```console
$ docker pull openjdk@sha256:3d3f2655199b9af14fb22335d332574a42085c7f2dac3bf39d232bb062677d1c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **318.6 MB (318623781 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:20416f179022810cbacc3b689dd7a47ce2d98b1d4b4ef3ce0988311bae89a327`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 14 Dec 2026 21:37:46 GMT
ADD oraclelinux-10-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:37:46 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:10:15 GMT
RUN set -eux; 	microdnf install 		gzip 		tar 				binutils 		freetype fontconfig 		dejavu-sans-fonts 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:10:28 GMT
ENV JAVA_HOME=/usr/java/openjdk-29
# Mon, 14 Dec 2026 22:10:28 GMT
ENV PATH=/usr/java/openjdk-29/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 14 Dec 2026 22:10:28 GMT
ENV LANG=C.UTF-8
# Mon, 14 Dec 2026 22:10:28 GMT
ENV JAVA_VERSION=29-ea+2
# Mon, 14 Dec 2026 22:10:28 GMT
RUN set -eux; 		arch="$(rpm --query --queryformat='%{ARCH}' rpm)"; 	case "$arch" in 		'x86_64') 			downloadUrl='https://download.java.net/java/early_access/jdk29/2/GPL/openjdk-29-ea+2_linux-x64_bin.tar.gz'; 			downloadSha256='deda6d29f123756691f9a0a11d358eb8dc1be37c53f76431c2ea2df32a58d542'; 			;; 		'aarch64') 			downloadUrl='https://download.java.net/java/early_access/jdk29/2/GPL/openjdk-29-ea+2_linux-aarch64_bin.tar.gz'; 			downloadSha256='0cbd960777f7d44b87a9313df07985953989d92d90babbeae48579109771e8bd'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		curl -fL -o openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		rm -rf "$JAVA_HOME/lib/security/cacerts"; 	ln -sT /etc/pki/ca-trust/extracted/java/cacerts "$JAVA_HOME/lib/security/cacerts"; 		ln -sfT "$JAVA_HOME" /usr/java/default; 	ln -sfT "$JAVA_HOME" /usr/java/latest; 	for bin in "$JAVA_HOME/bin/"*; do 		base="$(basename "$bin")"; 		[ ! -e "/usr/bin/$base" ]; 		alternatives --install "/usr/bin/$base" "$base" "$bin" 20000; 	done; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Mon, 14 Dec 2026 22:10:28 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:9bc4e977147c937f2dade90238abaa95c7eb9dc4003f7c5bdace1243d9fe6d1c`  
		Last Modified: Mon, 14 Dec 2026 21:37:56 GMT  
		Size: 36.1 MB (36132588 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:870adff32a1ea2d99fa2af7b40d7171eb087b3ccb4fd1fef21a138ed4e12de20`  
		Last Modified: Mon, 14 Dec 2026 22:10:54 GMT  
		Size: 39.8 MB (39775521 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9466704e9d2157a8cf320e3f878cda391176864a40de474fee44c01fc46d212f`  
		Last Modified: Mon, 14 Dec 2026 22:10:58 GMT  
		Size: 242.7 MB (242715672 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:29-ea-2-jdk-oraclelinux10` - unknown; unknown

```console
$ docker pull openjdk@sha256:bc5169584250a047d85cfb3dfd3df9b61b45a11fd8c1e2f879aacd4acacf3b80
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2396890 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:82d86d1145b9b4e8a299403d5388f7a804d18cb78e9a29e74bf2e3fd1efe4a73`

```dockerfile
```

-	Layers:
	-	`sha256:29b721683aea639bcd44df0a8dd8ca7ef7096dd5435ff5db2d2851c6b8de1525`  
		Last Modified: Mon, 14 Dec 2026 22:10:53 GMT  
		Size: 2.4 MB (2378236 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0edce94765985be5c02518c15a56c3d259da414912a02597c3eb83d146d9add1`  
		Last Modified: Mon, 14 Dec 2026 22:10:52 GMT  
		Size: 18.7 KB (18654 bytes)  
		MIME: application/vnd.in-toto+json
