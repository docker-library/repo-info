## `openjdk:29-ea-2-jdk-oraclelinux9`

```console
$ docker pull openjdk@sha256:63db67aa1b58c443f17d94d50c33b698157fd57b651597c6a09940c3a8e7f89e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `openjdk:29-ea-2-jdk-oraclelinux9` - linux; amd64

```console
$ docker pull openjdk@sha256:da8b57704de6033db7e8c4674985cbed9a6c48201a53e5449d0b58f2aca3b378
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **322.9 MB (322948785 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:00bb06d8b130fefd90cbc295167f4c0cf6c9308cd3ec13ac9f6c92e726982a60`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 07 Dec 2026 22:32:20 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:32:20 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:04:05 GMT
RUN set -eux; 	microdnf install 		gzip 		tar 				binutils 		freetype fontconfig 	; 	microdnf clean all # buildkit
# Sat, 12 Dec 2026 00:04:16 GMT
ENV JAVA_HOME=/usr/java/openjdk-29
# Sat, 12 Dec 2026 00:04:16 GMT
ENV PATH=/usr/java/openjdk-29/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 12 Dec 2026 00:04:16 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:04:16 GMT
ENV JAVA_VERSION=29-ea+2
# Sat, 12 Dec 2026 00:04:16 GMT
RUN set -eux; 		arch="$(rpm --query --queryformat='%{ARCH}' rpm)"; 	case "$arch" in 		'x86_64') 			downloadUrl='https://download.java.net/java/early_access/jdk29/2/GPL/openjdk-29-ea+2_linux-x64_bin.tar.gz'; 			downloadSha256='deda6d29f123756691f9a0a11d358eb8dc1be37c53f76431c2ea2df32a58d542'; 			;; 		'aarch64') 			downloadUrl='https://download.java.net/java/early_access/jdk29/2/GPL/openjdk-29-ea+2_linux-aarch64_bin.tar.gz'; 			downloadSha256='0cbd960777f7d44b87a9313df07985953989d92d90babbeae48579109771e8bd'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		curl -fL -o openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		rm -rf "$JAVA_HOME/lib/security/cacerts"; 	ln -sT /etc/pki/ca-trust/extracted/java/cacerts "$JAVA_HOME/lib/security/cacerts"; 		ln -sfT "$JAVA_HOME" /usr/java/default; 	ln -sfT "$JAVA_HOME" /usr/java/latest; 	for bin in "$JAVA_HOME/bin/"*; do 		base="$(basename "$bin")"; 		[ ! -e "/usr/bin/$base" ]; 		alternatives --install "/usr/bin/$base" "$base" "$bin" 20000; 	done; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Sat, 12 Dec 2026 00:04:16 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:4a474cbbca80fa79ddefce1764b3aa5f49f1e6c350252e3391087ea4257b587a`  
		Last Modified: Mon, 07 Dec 2026 22:32:31 GMT  
		Size: 40.0 MB (39951927 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f887644325f494e276cee609964ca6a22600551bc58de3b44c2b98fe0b934744`  
		Last Modified: Sat, 12 Dec 2026 00:04:41 GMT  
		Size: 38.3 MB (38303177 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:649b4b57968c086996537fa859db7bbc9454387180f73b758c251e208eec3efe`  
		Last Modified: Sat, 12 Dec 2026 00:04:45 GMT  
		Size: 244.7 MB (244693681 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:29-ea-2-jdk-oraclelinux9` - unknown; unknown

```console
$ docker pull openjdk@sha256:94865bcea49934156dfcd7b52ac1dbed9d8c00f9e37abed57abc96092720aec6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3654192 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:aa4e71c803d1f3b6e0428a9fe86adcaacfd101cff8aae0095c8cd1e733ee2ba4`

```dockerfile
```

-	Layers:
	-	`sha256:152006cf657d15efd9443599befd6e8f54dc4a5d6129f08d10aa3a4284a7a593`  
		Last Modified: Sat, 12 Dec 2026 00:04:39 GMT  
		Size: 3.6 MB (3638866 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0eccdc57b3c8225d613dfa4addaddf27d7675b896ecb356cabcfc0012802892f`  
		Last Modified: Sat, 12 Dec 2026 00:04:39 GMT  
		Size: 15.3 KB (15326 bytes)  
		MIME: application/vnd.in-toto+json

### `openjdk:29-ea-2-jdk-oraclelinux9` - linux; arm64 variant v8

```console
$ docker pull openjdk@sha256:609d548e303ce547eb689d2337ea561847f4e8e2b1cccd58dae41b5ccfd95791
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **319.9 MB (319895523 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f3bd0d7527b465c1e862b9db0d6832ccce104e1c4d60eac93cd915d9ed9b63f8`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 07 Dec 2026 22:32:08 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:32:08 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:04:40 GMT
RUN set -eux; 	microdnf install 		gzip 		tar 				binutils 		freetype fontconfig 	; 	microdnf clean all # buildkit
# Sat, 12 Dec 2026 00:04:54 GMT
ENV JAVA_HOME=/usr/java/openjdk-29
# Sat, 12 Dec 2026 00:04:54 GMT
ENV PATH=/usr/java/openjdk-29/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Sat, 12 Dec 2026 00:04:54 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:04:54 GMT
ENV JAVA_VERSION=29-ea+2
# Sat, 12 Dec 2026 00:04:54 GMT
RUN set -eux; 		arch="$(rpm --query --queryformat='%{ARCH}' rpm)"; 	case "$arch" in 		'x86_64') 			downloadUrl='https://download.java.net/java/early_access/jdk29/2/GPL/openjdk-29-ea+2_linux-x64_bin.tar.gz'; 			downloadSha256='deda6d29f123756691f9a0a11d358eb8dc1be37c53f76431c2ea2df32a58d542'; 			;; 		'aarch64') 			downloadUrl='https://download.java.net/java/early_access/jdk29/2/GPL/openjdk-29-ea+2_linux-aarch64_bin.tar.gz'; 			downloadSha256='0cbd960777f7d44b87a9313df07985953989d92d90babbeae48579109771e8bd'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		curl -fL -o openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		rm -rf "$JAVA_HOME/lib/security/cacerts"; 	ln -sT /etc/pki/ca-trust/extracted/java/cacerts "$JAVA_HOME/lib/security/cacerts"; 		ln -sfT "$JAVA_HOME" /usr/java/default; 	ln -sfT "$JAVA_HOME" /usr/java/latest; 	for bin in "$JAVA_HOME/bin/"*; do 		base="$(basename "$bin")"; 		[ ! -e "/usr/bin/$base" ]; 		alternatives --install "/usr/bin/$base" "$base" "$bin" 20000; 	done; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Sat, 12 Dec 2026 00:04:54 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:62f85b6755ec6f13c7895593591da9fd105b2a1fa3b8bae8ca76285a6db9475d`  
		Last Modified: Mon, 07 Dec 2026 22:32:19 GMT  
		Size: 38.5 MB (38487528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c0deb59b93d8bb4b1f4af9c8dde5473fbeb538202d597ace12b08bb6971c4732`  
		Last Modified: Sat, 12 Dec 2026 00:05:20 GMT  
		Size: 38.7 MB (38692500 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1897b41bbc99d62570fa629b5d99b5dd497e1d64790ed118a4d5713142f6c2fa`  
		Last Modified: Sat, 12 Dec 2026 00:05:25 GMT  
		Size: 242.7 MB (242715495 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:29-ea-2-jdk-oraclelinux9` - unknown; unknown

```console
$ docker pull openjdk@sha256:a5f9746f0e842134324e8b141b1cb92ab0418e3cf8354c7ae259e12c777641f2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3651921 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9b864591902d4fc1ba66d2fd965124c979c15c6aba62ab8684ee50c9ce121f1d`

```dockerfile
```

-	Layers:
	-	`sha256:dc8c476814e50e2d90a29a0384fb83a3a807c22d4dd24d6c1fc4f195799bb267`  
		Last Modified: Sat, 12 Dec 2026 00:05:18 GMT  
		Size: 3.6 MB (3636476 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:18c5809d1f6c6b8228b0524804a8386a725dba806b694db9708d6516abaeb802`  
		Last Modified: Sat, 12 Dec 2026 00:05:18 GMT  
		Size: 15.4 KB (15445 bytes)  
		MIME: application/vnd.in-toto+json
