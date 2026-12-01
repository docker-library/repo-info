## `maven:3-eclipse-temurin-11-alpine`

```console
$ docker pull maven@sha256:3b2b09433ac1db33792026df7d5f8f2debe881347cf7bc9092ed1a6d477e79f4
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `maven:3-eclipse-temurin-11-alpine` - linux; amd64

```console
$ docker pull maven@sha256:ea2a8d468014d186145a8b56ffb358f1e759f8031cca123f2fe14c36c304368b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **177.1 MB (177097086 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b94d05916e79ec510fb321c5a20078d0c6069d77ffdef38e6e4fab0916767dd0`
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
# Mon, 30 Nov 2026 22:39:28 GMT
RUN apk add --no-cache bash procps curl tar openssh-client # buildkit
# Mon, 30 Nov 2026 22:39:28 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Mon, 30 Nov 2026 22:39:28 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Mon, 30 Nov 2026 22:39:28 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Mon, 30 Nov 2026 22:39:28 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Mon, 30 Nov 2026 22:39:28 GMT
ENV MAVEN_HOME=/usr/share/maven
# Mon, 30 Nov 2026 22:39:28 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Mon, 30 Nov 2026 22:39:28 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Mon, 30 Nov 2026 22:39:28 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Mon, 30 Nov 2026 22:39:28 GMT
ARG USER_HOME_DIR=/root
# Mon, 30 Nov 2026 22:39:28 GMT
ENV MAVEN_CONFIG=/root/.m2
# Mon, 30 Nov 2026 22:39:28 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Mon, 30 Nov 2026 22:39:28 GMT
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
	-	`sha256:eac868e75865536e8f5383f489894985d36130afd405c7b464a674c6a1de9504`  
		Last Modified: Mon, 30 Nov 2026 22:39:36 GMT  
		Size: 3.3 MB (3335476 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:38e57e6190eb7eb713355a0b416c608748431093c4f9c3f3f26a9fad52e00659`  
		Last Modified: Mon, 30 Nov 2026 22:39:36 GMT  
		Size: 9.4 MB (9351275 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eae34f3f3dd20fd76a55c1569c4428bae9fc58ac789fb7ac62ae959dd5f4f1b5`  
		Last Modified: Mon, 30 Nov 2026 22:39:36 GMT  
		Size: 858.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6be7f0decbba379e2d6bc74e2533c05c00b815f4d66f019341ecf1e7a16251be`  
		Last Modified: Mon, 30 Nov 2026 22:39:36 GMT  
		Size: 154.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-eclipse-temurin-11-alpine` - unknown; unknown

```console
$ docker pull maven@sha256:cbbac0589ce6ac0e4fd5da12254dcc296dde4ee58733f27746c702917c29628f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.1 MB (1140129 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e47020067cbd6e7fbd2774706d54142856cd7b87f03101e664b3b5c044126985`

```dockerfile
```

-	Layers:
	-	`sha256:b8da31475121a3dc61ced30c3ce1c57955e33089e441a18dc14f7ab9d33b93d0`  
		Last Modified: Mon, 30 Nov 2026 22:39:36 GMT  
		Size: 1.1 MB (1123080 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a9e840c02120bc83e20b3dca2e8f0b8f68fc64e4f70f585cfe79a47874b77913`  
		Last Modified: Mon, 30 Nov 2026 22:39:36 GMT  
		Size: 17.0 KB (17049 bytes)  
		MIME: application/vnd.in-toto+json
