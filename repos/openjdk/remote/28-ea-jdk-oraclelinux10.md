## `openjdk:28-ea-jdk-oraclelinux10`

```console
$ docker pull openjdk@sha256:4a1e4ad364e90158cf4cffa509c3b13c65c7637fa86e38e1f8493ad636c0ad94
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `openjdk:28-ea-jdk-oraclelinux10` - linux; amd64

```console
$ docker pull openjdk@sha256:019b03e5190db343a7cb39938bddfdefb96dc25b07cb8b56cc21d4a3f42e3139
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **322.0 MB (322015553 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8007bc7a0e031747f1ac3d4677c71cd313d404578f638846fc96405dcab56d9d`
-	Default Command: `["jshell"]`

```dockerfile
# Wed, 02 Dec 2026 19:53:23 GMT
ADD oraclelinux-10-slim-amd64-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:53:23 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 23:03:39 GMT
RUN set -eux; 	microdnf install 		gzip 		tar 				binutils 		freetype fontconfig 		dejavu-sans-fonts 	; 	microdnf clean all # buildkit
# Fri, 04 Dec 2026 23:03:51 GMT
ENV JAVA_HOME=/usr/java/openjdk-28
# Fri, 04 Dec 2026 23:03:51 GMT
ENV PATH=/usr/java/openjdk-28/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 04 Dec 2026 23:03:51 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 23:03:51 GMT
ENV JAVA_VERSION=28-ea+27
# Fri, 04 Dec 2026 23:03:51 GMT
RUN set -eux; 		arch="$(rpm --query --queryformat='%{ARCH}' rpm)"; 	case "$arch" in 		'x86_64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/27/GPL/openjdk-28-ea+27_linux-x64_bin.tar.gz'; 			downloadSha256='f3b49503e055cc9607ea0204ddf822a0f83a3c552b253c0bb2250d42239217c3'; 			;; 		'aarch64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/27/GPL/openjdk-28-ea+27_linux-aarch64_bin.tar.gz'; 			downloadSha256='62a878d0bebddab0c58ccc1f37971b39668e628651ca39b62b844655ff450eb2'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		curl -fL -o openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		rm -rf "$JAVA_HOME/lib/security/cacerts"; 	ln -sT /etc/pki/ca-trust/extracted/java/cacerts "$JAVA_HOME/lib/security/cacerts"; 		ln -sfT "$JAVA_HOME" /usr/java/default; 	ln -sfT "$JAVA_HOME" /usr/java/latest; 	for bin in "$JAVA_HOME/bin/"*; do 		base="$(basename "$bin")"; 		[ ! -e "/usr/bin/$base" ]; 		alternatives --install "/usr/bin/$base" "$base" "$bin" 20000; 	done; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Fri, 04 Dec 2026 23:03:51 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:50880b4e59f0c9db3459ff4297ad39a86b3a2ffbb51ea8e54537c260b83daa58`  
		Last Modified: Wed, 02 Dec 2026 19:53:34 GMT  
		Size: 37.7 MB (37655809 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:57522f69e53a4194ae99952321d4b6f8d9b659da3dc0004c196b538fb7aaa674`  
		Last Modified: Fri, 04 Dec 2026 23:04:17 GMT  
		Size: 39.7 MB (39702223 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a57d6d2d14ebda4a09d575324844d200bd06546effa6ca32b447cff6d04466ab`  
		Last Modified: Fri, 04 Dec 2026 23:04:21 GMT  
		Size: 244.7 MB (244657521 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:28-ea-jdk-oraclelinux10` - unknown; unknown

```console
$ docker pull openjdk@sha256:5717c9b16d2e23af9e0ada9842f252626b452a7c12c5cf3afe0d674679de06df
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2397140 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f90f010c5e47ca60d5fcaaae3446f28898e31690e926474c04380924443a3d53`

```dockerfile
```

-	Layers:
	-	`sha256:3600db9c899857ad5fe9122b65ff52cae349253d8f9095cf0245c4d6396cd489`  
		Last Modified: Fri, 04 Dec 2026 23:04:15 GMT  
		Size: 2.4 MB (2378676 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4c446c77e2a5733dddb04b680f51c436b789dccc81c63d6dfcbc75ff9402897f`  
		Last Modified: Fri, 04 Dec 2026 23:04:15 GMT  
		Size: 18.5 KB (18464 bytes)  
		MIME: application/vnd.in-toto+json

### `openjdk:28-ea-jdk-oraclelinux10` - linux; arm64 variant v8

```console
$ docker pull openjdk@sha256:4b835128b18a930fdbb32f6a83a4621684572c753ab5165c2b702f736d21143a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **318.5 MB (318517778 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d29fecd87542e759bbe58d68a63d0151a43d43a4ba9f54b4e474b602c0d67666`
-	Default Command: `["jshell"]`

```dockerfile
# Wed, 02 Dec 2026 19:52:36 GMT
ADD oraclelinux-10-slim-arm64v8-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:52:36 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 20:09:13 GMT
RUN set -eux; 	microdnf install 		gzip 		tar 				binutils 		freetype fontconfig 		dejavu-sans-fonts 	; 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:09:28 GMT
ENV JAVA_HOME=/usr/java/openjdk-28
# Wed, 02 Dec 2026 20:09:28 GMT
ENV PATH=/usr/java/openjdk-28/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 20:09:28 GMT
ENV LANG=C.UTF-8
# Wed, 02 Dec 2026 20:09:28 GMT
ENV JAVA_VERSION=28-ea+26
# Wed, 02 Dec 2026 20:09:28 GMT
RUN set -eux; 		arch="$(rpm --query --queryformat='%{ARCH}' rpm)"; 	case "$arch" in 		'x86_64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/26/GPL/openjdk-28-ea+26_linux-x64_bin.tar.gz'; 			downloadSha256='6f8e6ab917f233ae3a880a6b6cb8a68489fcbce4778f322682b590871304147d'; 			;; 		'aarch64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/26/GPL/openjdk-28-ea+26_linux-aarch64_bin.tar.gz'; 			downloadSha256='fa7e3ae733d48156fb94880a17731b3799b845961f371da75817b2a9d42ad63a'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		curl -fL -o openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		rm -rf "$JAVA_HOME/lib/security/cacerts"; 	ln -sT /etc/pki/ca-trust/extracted/java/cacerts "$JAVA_HOME/lib/security/cacerts"; 		ln -sfT "$JAVA_HOME" /usr/java/default; 	ln -sfT "$JAVA_HOME" /usr/java/latest; 	for bin in "$JAVA_HOME/bin/"*; do 		base="$(basename "$bin")"; 		[ ! -e "/usr/bin/$base" ]; 		alternatives --install "/usr/bin/$base" "$base" "$bin" 20000; 	done; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Wed, 02 Dec 2026 20:09:28 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:815dd252e6cdf6fa8679f0d1961b6b6178ef991da42b1ae23fa0d63e28e615bc`  
		Last Modified: Wed, 02 Dec 2026 19:52:47 GMT  
		Size: 36.1 MB (36118361 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:17e4ff95804a67f3fd93f6b86783d6558da83054de41d87b3de8851255748d4e`  
		Last Modified: Wed, 02 Dec 2026 20:09:53 GMT  
		Size: 39.8 MB (39780502 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:29db4ce6ca3c8b2a30edc46873473f88e88e8d9dbe347787fd4c2358d4da4fcb`  
		Last Modified: Wed, 02 Dec 2026 20:09:58 GMT  
		Size: 242.6 MB (242618915 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:28-ea-jdk-oraclelinux10` - unknown; unknown

```console
$ docker pull openjdk@sha256:ae436918c5701445a6d81a0f39ac54f1e2c3d8da701cbe6c2e78fdce798e7cba
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2396883 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f36e3d1c872ec9ccf197d489ffa9b0660daf640e4d6901a6433695dd3bc3a487`

```dockerfile
```

-	Layers:
	-	`sha256:350df605ea9fd7cde940b19aa2975dd0a48c4a6361aa90f562ef4a9e77355da3`  
		Last Modified: Wed, 02 Dec 2026 20:09:52 GMT  
		Size: 2.4 MB (2378204 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9e7592f6f779aae2f4571a30c3152d098780e1456019f3e8af6b62ef8d45476d`  
		Last Modified: Wed, 02 Dec 2026 20:09:52 GMT  
		Size: 18.7 KB (18679 bytes)  
		MIME: application/vnd.in-toto+json
