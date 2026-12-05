## `openjdk:28-ea-27-jdk-oraclelinux9`

```console
$ docker pull openjdk@sha256:6cb026f32e93b07a105aa00f63a9c862852237800a7c982946833bd5076ece1f
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `openjdk:28-ea-27-jdk-oraclelinux9` - linux; amd64

```console
$ docker pull openjdk@sha256:7cb987156f4a39434e9b8e39dfef556142a57b9d00fb29a5df5b79e780120550
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **322.9 MB (322912019 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2f5fad37edc1bae8682713286dfc0ba8f6ca93b9233ac541e6ee10f5bad0caff`
-	Default Command: `["jshell"]`

```dockerfile
# Wed, 02 Dec 2026 19:53:25 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:53:25 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 23:04:14 GMT
RUN set -eux; 	microdnf install 		gzip 		tar 				binutils 		freetype fontconfig 	; 	microdnf clean all # buildkit
# Fri, 04 Dec 2026 23:04:25 GMT
ENV JAVA_HOME=/usr/java/openjdk-28
# Fri, 04 Dec 2026 23:04:25 GMT
ENV PATH=/usr/java/openjdk-28/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 04 Dec 2026 23:04:25 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 23:04:25 GMT
ENV JAVA_VERSION=28-ea+27
# Fri, 04 Dec 2026 23:04:25 GMT
RUN set -eux; 		arch="$(rpm --query --queryformat='%{ARCH}' rpm)"; 	case "$arch" in 		'x86_64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/27/GPL/openjdk-28-ea+27_linux-x64_bin.tar.gz'; 			downloadSha256='f3b49503e055cc9607ea0204ddf822a0f83a3c552b253c0bb2250d42239217c3'; 			;; 		'aarch64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/27/GPL/openjdk-28-ea+27_linux-aarch64_bin.tar.gz'; 			downloadSha256='62a878d0bebddab0c58ccc1f37971b39668e628651ca39b62b844655ff450eb2'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		curl -fL -o openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		rm -rf "$JAVA_HOME/lib/security/cacerts"; 	ln -sT /etc/pki/ca-trust/extracted/java/cacerts "$JAVA_HOME/lib/security/cacerts"; 		ln -sfT "$JAVA_HOME" /usr/java/default; 	ln -sfT "$JAVA_HOME" /usr/java/latest; 	for bin in "$JAVA_HOME/bin/"*; do 		base="$(basename "$bin")"; 		[ ! -e "/usr/bin/$base" ]; 		alternatives --install "/usr/bin/$base" "$base" "$bin" 20000; 	done; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Fri, 04 Dec 2026 23:04:25 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:a10cef8c7bbc07e6fad1c088393fcda71f448a9909b530a1e3483b42bf0a2126`  
		Last Modified: Wed, 02 Dec 2026 19:53:35 GMT  
		Size: 40.0 MB (39953422 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dbc795549d4dfc9d7b8c463e8b7f9373bd31bb7834885929ed016d6fa15a6a96`  
		Last Modified: Fri, 04 Dec 2026 23:04:49 GMT  
		Size: 38.3 MB (38301141 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b49e818c6364cfa3a479470975ce3706bbe95d2cb31e2c191b19f3b4491d45e7`  
		Last Modified: Fri, 04 Dec 2026 23:04:53 GMT  
		Size: 244.7 MB (244657456 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:28-ea-27-jdk-oraclelinux9` - unknown; unknown

```console
$ docker pull openjdk@sha256:b3626dd46cd8cdd6b88982e3429943271ee017902ed94a8c9cd7d8ea7fce25f4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3654203 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dc6ccfece6873cca05b8b0f99e90ed7e7a6e83ea52ec1e57b6865d691ba8aa0a`

```dockerfile
```

-	Layers:
	-	`sha256:051e7d0b009a95bc4dbe78fc8dafc57839c65dadacd441603ba981aaf4113c80`  
		Last Modified: Fri, 04 Dec 2026 23:04:47 GMT  
		Size: 3.6 MB (3638860 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1a5255ebeb6b954b78477d6eb6cd2de8c652007b051ea30ed46fea4914f74684`  
		Last Modified: Fri, 04 Dec 2026 23:04:47 GMT  
		Size: 15.3 KB (15343 bytes)  
		MIME: application/vnd.in-toto+json

### `openjdk:28-ea-27-jdk-oraclelinux9` - linux; arm64 variant v8

```console
$ docker pull openjdk@sha256:a1bc50564116b1bf535dc90463fde6db00462e879abf91ffc6f1edf050c5de78
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **319.9 MB (319859841 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a7eeadab9a911926f1f121cdceeb4de880cfb26000f2ff0fbeda6160de35d3d2`
-	Default Command: `["jshell"]`

```dockerfile
# Wed, 02 Dec 2026 19:53:12 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Wed, 02 Dec 2026 19:53:12 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 23:24:48 GMT
RUN set -eux; 	microdnf install 		gzip 		tar 				binutils 		freetype fontconfig 	; 	microdnf clean all # buildkit
# Fri, 04 Dec 2026 23:25:01 GMT
ENV JAVA_HOME=/usr/java/openjdk-28
# Fri, 04 Dec 2026 23:25:01 GMT
ENV PATH=/usr/java/openjdk-28/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 04 Dec 2026 23:25:01 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 23:25:01 GMT
ENV JAVA_VERSION=28-ea+27
# Fri, 04 Dec 2026 23:25:01 GMT
RUN set -eux; 		arch="$(rpm --query --queryformat='%{ARCH}' rpm)"; 	case "$arch" in 		'x86_64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/27/GPL/openjdk-28-ea+27_linux-x64_bin.tar.gz'; 			downloadSha256='f3b49503e055cc9607ea0204ddf822a0f83a3c552b253c0bb2250d42239217c3'; 			;; 		'aarch64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/27/GPL/openjdk-28-ea+27_linux-aarch64_bin.tar.gz'; 			downloadSha256='62a878d0bebddab0c58ccc1f37971b39668e628651ca39b62b844655ff450eb2'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		curl -fL -o openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		rm -rf "$JAVA_HOME/lib/security/cacerts"; 	ln -sT /etc/pki/ca-trust/extracted/java/cacerts "$JAVA_HOME/lib/security/cacerts"; 		ln -sfT "$JAVA_HOME" /usr/java/default; 	ln -sfT "$JAVA_HOME" /usr/java/latest; 	for bin in "$JAVA_HOME/bin/"*; do 		base="$(basename "$bin")"; 		[ ! -e "/usr/bin/$base" ]; 		alternatives --install "/usr/bin/$base" "$base" "$bin" 20000; 	done; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Fri, 04 Dec 2026 23:25:01 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:c3e37fcae954c257350ca6315e9f5ce6a64d0bc30a834d2916ba50b28a65bb59`  
		Last Modified: Wed, 02 Dec 2026 19:53:23 GMT  
		Size: 38.5 MB (38492605 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b04f1c7e3c805a3c15c96b5da64e225d7d6627eefb06ae0c0a87f09d4d2d937c`  
		Last Modified: Fri, 04 Dec 2026 23:25:26 GMT  
		Size: 38.7 MB (38694962 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ff4017fac8df3e109ce18960cd40c94805cd2d158de8f64fe45930054a5df90d`  
		Last Modified: Fri, 04 Dec 2026 23:25:30 GMT  
		Size: 242.7 MB (242672274 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:28-ea-27-jdk-oraclelinux9` - unknown; unknown

```console
$ docker pull openjdk@sha256:9f523466fefb8f9f990bf6495984f0c46e6e20818aff586427bcb5cf3e09b31c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3651931 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7a4f154c844b675e44e6a6d931815c3fef628bc982bc52704ca7e76341985600`

```dockerfile
```

-	Layers:
	-	`sha256:44f71e57cb84e0f75b100307f981b92781c58c597d09d56e04520e5d353e4624`  
		Last Modified: Fri, 04 Dec 2026 23:25:25 GMT  
		Size: 3.6 MB (3636470 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:02e95dd15ab3f703394f5e7730808e4dbfd4c1522d84574713b4a1f421c8da28`  
		Last Modified: Fri, 04 Dec 2026 23:25:25 GMT  
		Size: 15.5 KB (15461 bytes)  
		MIME: application/vnd.in-toto+json
