## `openjdk:28-ea-27-jdk-oraclelinux9`

```console
$ docker pull openjdk@sha256:df88790c0d021ffe195274353c485adab247aa2c2effa617f3bb0fd962cda909
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `openjdk:28-ea-27-jdk-oraclelinux9` - linux; amd64

```console
$ docker pull openjdk@sha256:7b482c3a7aef98cf370282d4b91810fa4ac863b4d63aa596af008615fcbb3e7c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **322.9 MB (322912474 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:162fcd72c102e0fd4cc214ac82bd608f2c41f8f03ed77986f4087d450f91e1e6`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 07 Dec 2026 22:32:20 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:32:20 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 23:11:04 GMT
RUN set -eux; 	microdnf install 		gzip 		tar 				binutils 		freetype fontconfig 	; 	microdnf clean all # buildkit
# Mon, 07 Dec 2026 23:11:17 GMT
ENV JAVA_HOME=/usr/java/openjdk-28
# Mon, 07 Dec 2026 23:11:17 GMT
ENV PATH=/usr/java/openjdk-28/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 07 Dec 2026 23:11:17 GMT
ENV LANG=C.UTF-8
# Mon, 07 Dec 2026 23:11:17 GMT
ENV JAVA_VERSION=28-ea+27
# Mon, 07 Dec 2026 23:11:17 GMT
RUN set -eux; 		arch="$(rpm --query --queryformat='%{ARCH}' rpm)"; 	case "$arch" in 		'x86_64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/27/GPL/openjdk-28-ea+27_linux-x64_bin.tar.gz'; 			downloadSha256='f3b49503e055cc9607ea0204ddf822a0f83a3c552b253c0bb2250d42239217c3'; 			;; 		'aarch64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/27/GPL/openjdk-28-ea+27_linux-aarch64_bin.tar.gz'; 			downloadSha256='62a878d0bebddab0c58ccc1f37971b39668e628651ca39b62b844655ff450eb2'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		curl -fL -o openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		rm -rf "$JAVA_HOME/lib/security/cacerts"; 	ln -sT /etc/pki/ca-trust/extracted/java/cacerts "$JAVA_HOME/lib/security/cacerts"; 		ln -sfT "$JAVA_HOME" /usr/java/default; 	ln -sfT "$JAVA_HOME" /usr/java/latest; 	for bin in "$JAVA_HOME/bin/"*; do 		base="$(basename "$bin")"; 		[ ! -e "/usr/bin/$base" ]; 		alternatives --install "/usr/bin/$base" "$base" "$bin" 20000; 	done; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Mon, 07 Dec 2026 23:11:17 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:4a474cbbca80fa79ddefce1764b3aa5f49f1e6c350252e3391087ea4257b587a`  
		Last Modified: Mon, 07 Dec 2026 22:32:31 GMT  
		Size: 40.0 MB (39951927 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d868776cda8587bc865282dd669288ea7c765bd2d919d5ba7602ddac78e13934`  
		Last Modified: Mon, 07 Dec 2026 23:11:42 GMT  
		Size: 38.3 MB (38303247 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2e490ecbd08c0f4992042d83fa82006a29aba5e24f0fca979c13b66a61a8f1e5`  
		Last Modified: Mon, 07 Dec 2026 23:11:45 GMT  
		Size: 244.7 MB (244657300 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:28-ea-27-jdk-oraclelinux9` - unknown; unknown

```console
$ docker pull openjdk@sha256:dfb71e32470249dbb50cd542b637386df7ec9114dee4ec995586440e7af8f394
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3654219 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b701ef3e6e301b6430d0cda965164e095e751d1863d504b1124bfbf59033ad73`

```dockerfile
```

-	Layers:
	-	`sha256:a95e6de45b00b3c1ac1595746456241de8b3b9ccf656b2c7a47154eb661423c5`  
		Last Modified: Mon, 07 Dec 2026 23:11:40 GMT  
		Size: 3.6 MB (3638876 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:177a6c3005aa41ad6443c8ca83bef34033504dae6d7485003d1110ba9d12ac05`  
		Last Modified: Mon, 07 Dec 2026 23:11:39 GMT  
		Size: 15.3 KB (15343 bytes)  
		MIME: application/vnd.in-toto+json

### `openjdk:28-ea-27-jdk-oraclelinux9` - linux; arm64 variant v8

```console
$ docker pull openjdk@sha256:ea2aae49d46077f6c03976b54ef1d03fbc974ed8957e016d53078812e8458e8a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **319.9 MB (319852186 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:38f239a1c3811135b8f36b28acd6cdbb65deabc684e0efe29f7ba9d3a07ddd86`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 07 Dec 2026 22:32:08 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 07 Dec 2026 22:32:08 GMT
CMD ["/bin/bash"]
# Mon, 07 Dec 2026 23:10:50 GMT
RUN set -eux; 	microdnf install 		gzip 		tar 				binutils 		freetype fontconfig 	; 	microdnf clean all # buildkit
# Mon, 07 Dec 2026 23:11:05 GMT
ENV JAVA_HOME=/usr/java/openjdk-28
# Mon, 07 Dec 2026 23:11:05 GMT
ENV PATH=/usr/java/openjdk-28/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 07 Dec 2026 23:11:05 GMT
ENV LANG=C.UTF-8
# Mon, 07 Dec 2026 23:11:05 GMT
ENV JAVA_VERSION=28-ea+27
# Mon, 07 Dec 2026 23:11:05 GMT
RUN set -eux; 		arch="$(rpm --query --queryformat='%{ARCH}' rpm)"; 	case "$arch" in 		'x86_64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/27/GPL/openjdk-28-ea+27_linux-x64_bin.tar.gz'; 			downloadSha256='f3b49503e055cc9607ea0204ddf822a0f83a3c552b253c0bb2250d42239217c3'; 			;; 		'aarch64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/27/GPL/openjdk-28-ea+27_linux-aarch64_bin.tar.gz'; 			downloadSha256='62a878d0bebddab0c58ccc1f37971b39668e628651ca39b62b844655ff450eb2'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		curl -fL -o openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		rm -rf "$JAVA_HOME/lib/security/cacerts"; 	ln -sT /etc/pki/ca-trust/extracted/java/cacerts "$JAVA_HOME/lib/security/cacerts"; 		ln -sfT "$JAVA_HOME" /usr/java/default; 	ln -sfT "$JAVA_HOME" /usr/java/latest; 	for bin in "$JAVA_HOME/bin/"*; do 		base="$(basename "$bin")"; 		[ ! -e "/usr/bin/$base" ]; 		alternatives --install "/usr/bin/$base" "$base" "$bin" 20000; 	done; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Mon, 07 Dec 2026 23:11:05 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:62f85b6755ec6f13c7895593591da9fd105b2a1fa3b8bae8ca76285a6db9475d`  
		Last Modified: Mon, 07 Dec 2026 22:32:19 GMT  
		Size: 38.5 MB (38487528 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cb90d0aac16fd2394e01633360250471ebb739cb054a73f32d91524b246b8c63`  
		Last Modified: Mon, 07 Dec 2026 23:11:31 GMT  
		Size: 38.7 MB (38692416 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0f83c7a78944d11959680c5711cfa63ed81253aed581bb5a6a22e937c8077d3f`  
		Last Modified: Mon, 07 Dec 2026 23:11:35 GMT  
		Size: 242.7 MB (242672242 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:28-ea-27-jdk-oraclelinux9` - unknown; unknown

```console
$ docker pull openjdk@sha256:a6e6b869e243ced7ef32bba739a1be31b0921e8994a95a82e44d70d7c7582646
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3651948 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:45be237e80da4c5c76fb73723279b0651f812c2b760f8dd0c8ca19db8f450a5b`

```dockerfile
```

-	Layers:
	-	`sha256:f5cf94efd257d65c212891e6c17e9bd8d3e3e2484d4bbe7d5eaf687de917f8b6`  
		Last Modified: Mon, 07 Dec 2026 23:11:30 GMT  
		Size: 3.6 MB (3636486 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c87836e6d2d5fe92a143a2696f180885ccea01f926532122e148016239d40358`  
		Last Modified: Mon, 07 Dec 2026 23:11:29 GMT  
		Size: 15.5 KB (15462 bytes)  
		MIME: application/vnd.in-toto+json
