## `openjdk:28-ea-26-jdk-oraclelinux10`

```console
$ docker pull openjdk@sha256:62ff9d379a3a95d6eca7eed841a1e935e692438a7f1a2a26b023930f62ca82ae
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `openjdk:28-ea-26-jdk-oraclelinux10` - linux; amd64

```console
$ docker pull openjdk@sha256:ba99cc91ea0ec73da81ac74c0ce30d4f125c1d577aa35de678b9b367e30152bf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **322.0 MB (321981353 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:da4ebb5f16c1a67b9eca066b46d495cd515c334b118bbed8e4165da240496c6a`
-	Default Command: `["jshell"]`

```dockerfile
# Wed, 02 Dec 2026 19:53:23 GMT
ADD oraclelinux-10-slim-amd64-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:53:23 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 20:10:55 GMT
RUN set -eux; 	microdnf install 		gzip 		tar 				binutils 		freetype fontconfig 		dejavu-sans-fonts 	; 	microdnf clean all # buildkit
# Wed, 02 Dec 2026 20:11:13 GMT
ENV JAVA_HOME=/usr/java/openjdk-28
# Wed, 02 Dec 2026 20:11:13 GMT
ENV PATH=/usr/java/openjdk-28/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 20:11:13 GMT
ENV LANG=C.UTF-8
# Wed, 02 Dec 2026 20:11:13 GMT
ENV JAVA_VERSION=28-ea+26
# Wed, 02 Dec 2026 20:11:13 GMT
RUN set -eux; 		arch="$(rpm --query --queryformat='%{ARCH}' rpm)"; 	case "$arch" in 		'x86_64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/26/GPL/openjdk-28-ea+26_linux-x64_bin.tar.gz'; 			downloadSha256='6f8e6ab917f233ae3a880a6b6cb8a68489fcbce4778f322682b590871304147d'; 			;; 		'aarch64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/26/GPL/openjdk-28-ea+26_linux-aarch64_bin.tar.gz'; 			downloadSha256='fa7e3ae733d48156fb94880a17731b3799b845961f371da75817b2a9d42ad63a'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		curl -fL -o openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		rm -rf "$JAVA_HOME/lib/security/cacerts"; 	ln -sT /etc/pki/ca-trust/extracted/java/cacerts "$JAVA_HOME/lib/security/cacerts"; 		ln -sfT "$JAVA_HOME" /usr/java/default; 	ln -sfT "$JAVA_HOME" /usr/java/latest; 	for bin in "$JAVA_HOME/bin/"*; do 		base="$(basename "$bin")"; 		[ ! -e "/usr/bin/$base" ]; 		alternatives --install "/usr/bin/$base" "$base" "$bin" 20000; 	done; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Wed, 02 Dec 2026 20:11:13 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:50880b4e59f0c9db3459ff4297ad39a86b3a2ffbb51ea8e54537c260b83daa58`  
		Last Modified: Wed, 02 Dec 2026 19:53:34 GMT  
		Size: 37.7 MB (37655809 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0e3011941f9f5bdc2a6a8e5f0aee73ea5cbb5bacd61c933be27ea8ebd0d5052f`  
		Last Modified: Wed, 02 Dec 2026 20:11:38 GMT  
		Size: 39.7 MB (39701491 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24abb74dce44dff2fbaef6f240b72e7ed1dde6385d8216c728314f7106e0066b`  
		Last Modified: Wed, 02 Dec 2026 20:11:43 GMT  
		Size: 244.6 MB (244624053 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:28-ea-26-jdk-oraclelinux10` - unknown; unknown

```console
$ docker pull openjdk@sha256:1c38fe80deb55e24de555da72343c3a9aa1be8fb42306259ff4e996db9fe9ecd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **2.4 MB (2397140 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:509e58041d1eaff2789aee22fac993b67a5fc85f04af05df1ee78b38ad8ccb1d`

```dockerfile
```

-	Layers:
	-	`sha256:43c640516adb872ec41badc64bffc46cd5f3c873ff5788a970aaa414247f8158`  
		Last Modified: Wed, 02 Dec 2026 20:11:36 GMT  
		Size: 2.4 MB (2378676 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e6a2e5354d64a4554c6e57fc5c854aefa37e9c97b2cb415042ea6edc70e715e8`  
		Last Modified: Wed, 02 Dec 2026 20:11:36 GMT  
		Size: 18.5 KB (18464 bytes)  
		MIME: application/vnd.in-toto+json

### `openjdk:28-ea-26-jdk-oraclelinux10` - linux; arm64 variant v8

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

### `openjdk:28-ea-26-jdk-oraclelinux10` - unknown; unknown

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
