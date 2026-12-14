## `openjdk:29-ea-2-jdk-oraclelinux9`

```console
$ docker pull openjdk@sha256:4304e706a904d3578259bfbb2a821ca4f0e16287429a635fb5eae7020358951d
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `openjdk:29-ea-2-jdk-oraclelinux9` - linux; amd64

```console
$ docker pull openjdk@sha256:586f5145f0c19dccadaeb2795fad5dd45b750944b220a841808a544d1a647552
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **323.0 MB (322958000 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dec65a57f6e1731c568a867733e29487980bcba4f7b377f742f5d6649ab9816e`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 14 Dec 2026 21:42:28 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:42:28 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:11:44 GMT
RUN set -eux; 	microdnf install 		gzip 		tar 				binutils 		freetype fontconfig 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:12:11 GMT
ENV JAVA_HOME=/usr/java/openjdk-29
# Mon, 14 Dec 2026 22:12:11 GMT
ENV PATH=/usr/java/openjdk-29/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 14 Dec 2026 22:12:11 GMT
ENV LANG=C.UTF-8
# Mon, 14 Dec 2026 22:12:11 GMT
ENV JAVA_VERSION=29-ea+2
# Mon, 14 Dec 2026 22:12:11 GMT
RUN set -eux; 		arch="$(rpm --query --queryformat='%{ARCH}' rpm)"; 	case "$arch" in 		'x86_64') 			downloadUrl='https://download.java.net/java/early_access/jdk29/2/GPL/openjdk-29-ea+2_linux-x64_bin.tar.gz'; 			downloadSha256='deda6d29f123756691f9a0a11d358eb8dc1be37c53f76431c2ea2df32a58d542'; 			;; 		'aarch64') 			downloadUrl='https://download.java.net/java/early_access/jdk29/2/GPL/openjdk-29-ea+2_linux-aarch64_bin.tar.gz'; 			downloadSha256='0cbd960777f7d44b87a9313df07985953989d92d90babbeae48579109771e8bd'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		curl -fL -o openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		rm -rf "$JAVA_HOME/lib/security/cacerts"; 	ln -sT /etc/pki/ca-trust/extracted/java/cacerts "$JAVA_HOME/lib/security/cacerts"; 		ln -sfT "$JAVA_HOME" /usr/java/default; 	ln -sfT "$JAVA_HOME" /usr/java/latest; 	for bin in "$JAVA_HOME/bin/"*; do 		base="$(basename "$bin")"; 		[ ! -e "/usr/bin/$base" ]; 		alternatives --install "/usr/bin/$base" "$base" "$bin" 20000; 	done; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Mon, 14 Dec 2026 22:12:11 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:4eb041f1c0c8a84ff64a31e9eb70404de31b9a7f71b064cbf302751460a86cb0`  
		Last Modified: Mon, 14 Dec 2026 21:42:39 GMT  
		Size: 40.0 MB (39958269 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:17206c56e5781099ddbf90ed2528b6aecc568f4ec27143ecd04de6e29dc2728a`  
		Last Modified: Mon, 14 Dec 2026 22:12:34 GMT  
		Size: 38.3 MB (38306013 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d4e94ea1dd697c14b4a35101a52b43b4afd786731e986608bab92eb480cb3d65`  
		Last Modified: Mon, 14 Dec 2026 22:12:37 GMT  
		Size: 244.7 MB (244693718 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:29-ea-2-jdk-oraclelinux9` - unknown; unknown

```console
$ docker pull openjdk@sha256:b956955cceb429536b865389725db1655e0be563119ff7884e08978584a7c4cd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3654229 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:842a8e560ceda528cac7f14b0d833dbb368cb52c7b7f728a6368851330276022`

```dockerfile
```

-	Layers:
	-	`sha256:3c2ed922d0fa0f9e32372553bbe6ea659b2db8aecc85207cc1e3cab29ecb37df`  
		Last Modified: Mon, 14 Dec 2026 22:12:32 GMT  
		Size: 3.6 MB (3638904 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ed4aad4ecb380bed5649a68dfc322d4e3083137e90b8fe92846fe6e9fe439b14`  
		Last Modified: Mon, 14 Dec 2026 22:12:32 GMT  
		Size: 15.3 KB (15325 bytes)  
		MIME: application/vnd.in-toto+json

### `openjdk:29-ea-2-jdk-oraclelinux9` - linux; arm64 variant v8

```console
$ docker pull openjdk@sha256:503a4993e69d5989fe0abe974254e45270aac56df49cf0f3618257a8bd72d0f4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **319.9 MB (319907245 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:322801d35ec3f438217081a3c0772e2ce75a0be4f4c825708a66290570b964ea`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 14 Dec 2026 21:38:32 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:38:32 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:10:29 GMT
RUN set -eux; 	microdnf install 		gzip 		tar 				binutils 		freetype fontconfig 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:10:41 GMT
ENV JAVA_HOME=/usr/java/openjdk-29
# Mon, 14 Dec 2026 22:10:41 GMT
ENV PATH=/usr/java/openjdk-29/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 14 Dec 2026 22:10:41 GMT
ENV LANG=C.UTF-8
# Mon, 14 Dec 2026 22:10:41 GMT
ENV JAVA_VERSION=29-ea+2
# Mon, 14 Dec 2026 22:10:41 GMT
RUN set -eux; 		arch="$(rpm --query --queryformat='%{ARCH}' rpm)"; 	case "$arch" in 		'x86_64') 			downloadUrl='https://download.java.net/java/early_access/jdk29/2/GPL/openjdk-29-ea+2_linux-x64_bin.tar.gz'; 			downloadSha256='deda6d29f123756691f9a0a11d358eb8dc1be37c53f76431c2ea2df32a58d542'; 			;; 		'aarch64') 			downloadUrl='https://download.java.net/java/early_access/jdk29/2/GPL/openjdk-29-ea+2_linux-aarch64_bin.tar.gz'; 			downloadSha256='0cbd960777f7d44b87a9313df07985953989d92d90babbeae48579109771e8bd'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		curl -fL -o openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		rm -rf "$JAVA_HOME/lib/security/cacerts"; 	ln -sT /etc/pki/ca-trust/extracted/java/cacerts "$JAVA_HOME/lib/security/cacerts"; 		ln -sfT "$JAVA_HOME" /usr/java/default; 	ln -sfT "$JAVA_HOME" /usr/java/latest; 	for bin in "$JAVA_HOME/bin/"*; do 		base="$(basename "$bin")"; 		[ ! -e "/usr/bin/$base" ]; 		alternatives --install "/usr/bin/$base" "$base" "$bin" 20000; 	done; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Mon, 14 Dec 2026 22:10:41 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:6ac34b1bff8e77aeed4f496c3ad378a102cb887afd504337ef2e502151e4eded`  
		Last Modified: Mon, 14 Dec 2026 21:38:42 GMT  
		Size: 38.5 MB (38493633 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:08190de165a1a879c2af1ccc97bda09dd57abb7db765c86d8167cd6a840e0287`  
		Last Modified: Mon, 14 Dec 2026 22:11:07 GMT  
		Size: 38.7 MB (38698070 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:84e8cf46dcf84f18751eead8340ef13570cac4f59be831969012c91ad9479962`  
		Last Modified: Mon, 14 Dec 2026 22:11:11 GMT  
		Size: 242.7 MB (242715542 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:29-ea-2-jdk-oraclelinux9` - unknown; unknown

```console
$ docker pull openjdk@sha256:cded3ba00c8bd2f15e16cccd60fe6400d3e7e1aaeb541a815dc20946a79d83da
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3651959 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bdee82b97f5ef9281e240c419369f5a8d884af025739b1dc3344c4a366040a6b`

```dockerfile
```

-	Layers:
	-	`sha256:2a0f944d470ee9da676261484b294e5181298b912dd1da300aee0f64bf4f45a8`  
		Last Modified: Mon, 14 Dec 2026 22:11:06 GMT  
		Size: 3.6 MB (3636514 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:45f935662b23bcc40bf3890296dba8c67a24a54e3fee987c6b358c1a11d889f0`  
		Last Modified: Mon, 14 Dec 2026 22:11:06 GMT  
		Size: 15.4 KB (15445 bytes)  
		MIME: application/vnd.in-toto+json
