## `maven:3-eclipse-temurin-11-alpine`

```console
$ docker pull maven@sha256:d81fde7c3e7aab27642674f8f7b446168ae57dcfb047ac0655fd410286d48aaf
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `maven:3-eclipse-temurin-11-alpine` - linux; amd64

```console
$ docker pull maven@sha256:d5e4802526894031a4fed153f3eedc16b63be00d8e720d64be9117a35e8add9d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **177.1 MB (177097106 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d4754cd7cbe0faf824dc408d0392640bd045e109cd6fcdce6040e242fbfce8ff`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:28 GMT
ADD alpine-minirootfs-3.24.4-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:28 GMT
CMD ["/bin/sh"]
# Mon, 30 Nov 2026 19:45:04 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 19:45:04 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 19:45:04 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Mon, 30 Nov 2026 19:45:04 GMT
RUN set -eux;     apk add --no-cache         fontconfig ttf-dejavu         gnupg         ca-certificates p11-kit-trust         musl-locales musl-locales-lang         tzdata         coreutils         openssl     ;     rm -rf /var/cache/apk/* # buildkit
# Mon, 30 Nov 2026 19:45:04 GMT
ENV JAVA_VERSION=jdk-11.0.33.1+1
# Mon, 30 Nov 2026 19:45:15 GMT
RUN set -eux;     ARCH="$(apk --print-arch)";     case "${ARCH}" in        x86_64)          ESUM='9c178fe99090ae4fe67f2af3642f053757b54008ad1d538d8e871156050145d7';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jdk_x64_alpine-linux_hotspot_11.0.33.1_1.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip; # buildkit
# Mon, 30 Nov 2026 19:45:16 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Mon, 30 Nov 2026 19:45:16 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Mon, 30 Nov 2026 19:45:16 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Mon, 30 Nov 2026 19:45:16 GMT
CMD ["jshell"]
# Wed, 16 Dec 2026 06:17:51 GMT
RUN apk add --no-cache bash procps curl tar openssh-client # buildkit
# Wed, 16 Dec 2026 06:17:51 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 16 Dec 2026 06:17:51 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 06:17:51 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 06:17:51 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 16 Dec 2026 06:17:51 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 16 Dec 2026 06:17:51 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 16 Dec 2026 06:17:51 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 16 Dec 2026 06:17:52 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 16 Dec 2026 06:17:52 GMT
ARG USER_HOME_DIR=/root
# Wed, 16 Dec 2026 06:17:52 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 16 Dec 2026 06:17:52 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 16 Dec 2026 06:17:52 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17`  
		Last Modified: Thu, 05 Nov 2026 18:00:35 GMT  
		Size: 3.9 MB (3853673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:45010f5f00279db3ca6f85b17f513eaeb854afbcc8fe15402c48d1bfecd9a4e9`  
		Last Modified: Mon, 30 Nov 2026 19:45:29 GMT  
		Size: 19.4 MB (19425847 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4292a1f54ed354de14049f13fbbd434f0c4159b940508dec78f06d41d3576439`  
		Last Modified: Mon, 30 Nov 2026 19:45:33 GMT  
		Size: 141.1 MB (141127213 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:10cba8db909427039fa3ca87e6a76fb97e8a657efed08d7e8be087cac432fce6`  
		Last Modified: Mon, 30 Nov 2026 19:45:29 GMT  
		Size: 129.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2307b2f4a9b53b5fda3eff5d4eef06ef1a52ded6fa758fd4aac71d0af67c5b67`  
		Last Modified: Mon, 30 Nov 2026 19:45:28 GMT  
		Size: 2.5 KB (2461 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cd5c30f7c920bf3f069d673c9c3a3e187bbec4805126e6490aaa236bbaebdb56`  
		Last Modified: Wed, 16 Dec 2026 06:18:26 GMT  
		Size: 3.3 MB (3335489 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5c662b1ffb911b4dfec3d7c9788c360b9ed8b9aede23b5ee4beae25ec13d94ba`  
		Last Modified: Wed, 16 Dec 2026 06:18:26 GMT  
		Size: 9.4 MB (9351278 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1e0c5158709afb5092b51c9a6b64739b6fc47b9b82d0829d1aaf9879e6142389`  
		Last Modified: Wed, 16 Dec 2026 06:18:26 GMT  
		Size: 860.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ae7d477129299656e1b626bb9b48a59ddecc3f9e5a089cc13d3d456a793d4b16`  
		Last Modified: Wed, 16 Dec 2026 06:18:26 GMT  
		Size: 156.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-eclipse-temurin-11-alpine` - unknown; unknown

```console
$ docker pull maven@sha256:50e5c91b55a97ad743677c02fdb1477d9d7e6e63b58a78ec6188d2d53e800ec4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.2 MB (1214650 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:afde3a8d21fdc196d4e62e9a67fcbe80aa32109fe61a0faa48fe2ddfe8c905ab`

```dockerfile
```

-	Layers:
	-	`sha256:21b82d2b5cea93490048bc2361ee94b52aa6a4ebfb41842b2664abaf0b6a97c5`  
		Last Modified: Wed, 16 Dec 2026 06:18:26 GMT  
		Size: 1.2 MB (1197602 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d65fd3d8cf0a7f102586aded3a0d154aac974c5c0e12bc747c943a4878502705`  
		Last Modified: Wed, 16 Dec 2026 06:18:26 GMT  
		Size: 17.0 KB (17048 bytes)  
		MIME: application/vnd.in-toto+json
