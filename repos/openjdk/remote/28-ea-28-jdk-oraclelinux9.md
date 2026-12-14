## `openjdk:28-ea-28-jdk-oraclelinux9`

```console
$ docker pull openjdk@sha256:96407833bbe76e91b07337617ac40b0f11d360f2cfa7850c12328b15a8f16d0e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `openjdk:28-ea-28-jdk-oraclelinux9` - linux; amd64

```console
$ docker pull openjdk@sha256:79f256ad736983f6aaa6086a22d3919a3c6333c6ff216934f07a229c90818914
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **322.9 MB (322928541 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ae273169795bb8f96514d48c2ff2ff837f90f0dfe1c87735abbc2c7d773e9033`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 14 Dec 2026 21:42:28 GMT
ADD oraclelinux-9-slim-amd64-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:42:28 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:11:02 GMT
RUN set -eux; 	microdnf install 		gzip 		tar 				binutils 		freetype fontconfig 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:11:16 GMT
ENV JAVA_HOME=/usr/java/openjdk-28
# Mon, 14 Dec 2026 22:11:16 GMT
ENV PATH=/usr/java/openjdk-28/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 14 Dec 2026 22:11:16 GMT
ENV LANG=C.UTF-8
# Mon, 14 Dec 2026 22:11:16 GMT
ENV JAVA_VERSION=28-ea+28
# Mon, 14 Dec 2026 22:11:16 GMT
RUN set -eux; 		arch="$(rpm --query --queryformat='%{ARCH}' rpm)"; 	case "$arch" in 		'x86_64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/28/GPL/openjdk-28-ea+28_linux-x64_bin.tar.gz'; 			downloadSha256='f5a9ad11616217b0a5da48437b330a613c7cae7b263365fc48ae068feedd7133'; 			;; 		'aarch64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/28/GPL/openjdk-28-ea+28_linux-aarch64_bin.tar.gz'; 			downloadSha256='ac20666c381e279e96f533339329624d7b342dd8ff78c3c8222a3572bb6982bc'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		curl -fL -o openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		rm -rf "$JAVA_HOME/lib/security/cacerts"; 	ln -sT /etc/pki/ca-trust/extracted/java/cacerts "$JAVA_HOME/lib/security/cacerts"; 		ln -sfT "$JAVA_HOME" /usr/java/default; 	ln -sfT "$JAVA_HOME" /usr/java/latest; 	for bin in "$JAVA_HOME/bin/"*; do 		base="$(basename "$bin")"; 		[ ! -e "/usr/bin/$base" ]; 		alternatives --install "/usr/bin/$base" "$base" "$bin" 20000; 	done; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Mon, 14 Dec 2026 22:11:16 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:4eb041f1c0c8a84ff64a31e9eb70404de31b9a7f71b064cbf302751460a86cb0`  
		Last Modified: Mon, 14 Dec 2026 21:42:39 GMT  
		Size: 40.0 MB (39958269 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0d4306fc053ce6228ea74d585e62f9e71e88f8e75a99bdac1eb4ac12c34b0520`  
		Last Modified: Mon, 14 Dec 2026 22:11:41 GMT  
		Size: 38.3 MB (38306190 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8632d2108de288c43378ff3167113d733de86a8f3b4a764c369f3c0780db4dca`  
		Last Modified: Mon, 14 Dec 2026 22:11:46 GMT  
		Size: 244.7 MB (244664082 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:28-ea-28-jdk-oraclelinux9` - unknown; unknown

```console
$ docker pull openjdk@sha256:c31d9989819fc8ad25c31b0aae279fe11123df70e9dd4209e2713a9ed9540bf8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3654257 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3f94abfc843d0bc7acb5dd71e93cdd696a9489b1f3b111cbd88e57f3deed1171`

```dockerfile
```

-	Layers:
	-	`sha256:4b8f6eb8dfc605beeba0da095191f9b48cbd5c386280214ca2427b749b200703`  
		Last Modified: Mon, 14 Dec 2026 22:11:40 GMT  
		Size: 3.6 MB (3638914 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:decb0706545f97c47711d0fb00cef41981d550a1913a2fe311249897553d4687`  
		Last Modified: Mon, 14 Dec 2026 22:11:39 GMT  
		Size: 15.3 KB (15343 bytes)  
		MIME: application/vnd.in-toto+json

### `openjdk:28-ea-28-jdk-oraclelinux9` - linux; arm64 variant v8

```console
$ docker pull openjdk@sha256:91b7a84a42aa812b531d6823ec59eaed2bdfca3852a1f8ae327dfb9fee0bd592
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **319.9 MB (319885232 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e16d6267d52542f0891ac5e82440b70ee0f87244bccb92561c15fa6bfb1721f1`
-	Default Command: `["jshell"]`

```dockerfile
# Mon, 14 Dec 2026 21:38:32 GMT
ADD oraclelinux-9-slim-arm64v8-rootfs.tar.xz / # buildkit
# Mon, 14 Dec 2026 21:38:32 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 22:10:57 GMT
RUN set -eux; 	microdnf install 		gzip 		tar 				binutils 		freetype fontconfig 	; 	microdnf clean all # buildkit
# Mon, 14 Dec 2026 22:11:11 GMT
ENV JAVA_HOME=/usr/java/openjdk-28
# Mon, 14 Dec 2026 22:11:11 GMT
ENV PATH=/usr/java/openjdk-28/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 14 Dec 2026 22:11:11 GMT
ENV LANG=C.UTF-8
# Mon, 14 Dec 2026 22:11:11 GMT
ENV JAVA_VERSION=28-ea+28
# Mon, 14 Dec 2026 22:11:11 GMT
RUN set -eux; 		arch="$(rpm --query --queryformat='%{ARCH}' rpm)"; 	case "$arch" in 		'x86_64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/28/GPL/openjdk-28-ea+28_linux-x64_bin.tar.gz'; 			downloadSha256='f5a9ad11616217b0a5da48437b330a613c7cae7b263365fc48ae068feedd7133'; 			;; 		'aarch64') 			downloadUrl='https://download.java.net/java/early_access/jdk28/28/GPL/openjdk-28-ea+28_linux-aarch64_bin.tar.gz'; 			downloadSha256='ac20666c381e279e96f533339329624d7b342dd8ff78c3c8222a3572bb6982bc'; 			;; 		*) echo >&2 "error: unsupported architecture: '$arch'"; exit 1 ;; 	esac; 		curl -fL -o openjdk.tgz "$downloadUrl"; 	echo "$downloadSha256 *openjdk.tgz" | sha256sum --strict --check -; 		mkdir -p "$JAVA_HOME"; 	tar --extract 		--file openjdk.tgz 		--directory "$JAVA_HOME" 		--strip-components 1 		--no-same-owner 	; 	rm openjdk.tgz*; 		rm -rf "$JAVA_HOME/lib/security/cacerts"; 	ln -sT /etc/pki/ca-trust/extracted/java/cacerts "$JAVA_HOME/lib/security/cacerts"; 		ln -sfT "$JAVA_HOME" /usr/java/default; 	ln -sfT "$JAVA_HOME" /usr/java/latest; 	for bin in "$JAVA_HOME/bin/"*; do 		base="$(basename "$bin")"; 		[ ! -e "/usr/bin/$base" ]; 		alternatives --install "/usr/bin/$base" "$base" "$bin" 20000; 	done; 		java -Xshare:dump; 		fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java; 	javac --version; 	java --version # buildkit
# Mon, 14 Dec 2026 22:11:11 GMT
CMD ["jshell"]
```

-	Layers:
	-	`sha256:6ac34b1bff8e77aeed4f496c3ad378a102cb887afd504337ef2e502151e4eded`  
		Last Modified: Mon, 14 Dec 2026 21:38:42 GMT  
		Size: 38.5 MB (38493633 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c5e2d7b9254c2669d61476c23c006180fc955414ccdf3ad5b7dcdd12c4e773db`  
		Last Modified: Mon, 14 Dec 2026 22:11:37 GMT  
		Size: 38.7 MB (38698254 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:466913883fdb7cbcaa7d523dbb64ecd8f7ae7f91150c0c068b103ae88a446bb7`  
		Last Modified: Mon, 14 Dec 2026 22:11:42 GMT  
		Size: 242.7 MB (242693345 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `openjdk:28-ea-28-jdk-oraclelinux9` - unknown; unknown

```console
$ docker pull openjdk@sha256:75c535b3277b4034341b26117ba5ce44e346700f48fbae6a825768e451c7b635
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **3.7 MB (3651985 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:00b482174caffcb4c97cdd6eccec9849b32c28da6bdc1c8dbca8ad43305f3d8b`

```dockerfile
```

-	Layers:
	-	`sha256:9bd186d790d4110e0a797bdc2ea25da3686adcf467fb524ee677532cba1f9f93`  
		Last Modified: Mon, 14 Dec 2026 22:11:36 GMT  
		Size: 3.6 MB (3636524 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:926f5d83461637995739ae8d3b26e3e7216e32c9254d3d0e36f0a20e4a6d6214`  
		Last Modified: Mon, 14 Dec 2026 22:11:35 GMT  
		Size: 15.5 KB (15461 bytes)  
		MIME: application/vnd.in-toto+json
