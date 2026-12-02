## `maven:3-eclipse-temurin-11-alpine`

```console
$ docker pull maven@sha256:891651a653b536a370736827d63a7440386e9a145112a05a74251c37c2a0232f
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `maven:3-eclipse-temurin-11-alpine` - linux; amd64

```console
$ docker pull maven@sha256:03d5a73f2bde8cfc857e32c66e1c72c5ca1560224141cf1a0582d1fd1d006fa0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **177.1 MB (177097088 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f7d193487dd6a2e9a501cc0cb950b539ca471ef7ad8ba1987c02354c944099fb`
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
# Wed, 02 Dec 2026 08:39:41 GMT
RUN apk add --no-cache bash procps curl tar openssh-client # buildkit
# Wed, 02 Dec 2026 08:39:41 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 02 Dec 2026 08:39:41 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 08:39:41 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 08:39:41 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 02 Dec 2026 08:39:41 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 02 Dec 2026 08:39:41 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 02 Dec 2026 08:39:41 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 02 Dec 2026 08:39:41 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 02 Dec 2026 08:39:41 GMT
ARG USER_HOME_DIR=/root
# Wed, 02 Dec 2026 08:39:41 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 02 Dec 2026 08:39:41 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 02 Dec 2026 08:39:41 GMT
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
	-	`sha256:87c1d953a9b6bd41da38a03b242dcb3d2d2501422fbde1384369ccd118516ed9`  
		Last Modified: Wed, 02 Dec 2026 08:39:49 GMT  
		Size: 3.3 MB (3335472 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2e903578f7829077c7fdcb15dfabda15b1ef5ba45791e48bac6c5b694dbf109a`  
		Last Modified: Wed, 02 Dec 2026 08:39:49 GMT  
		Size: 9.4 MB (9351280 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e78b16bf97982ecdc68f0f4e1b15000fd5505fb63ea6a13eeda0bdbf51ca4590`  
		Last Modified: Wed, 02 Dec 2026 08:39:49 GMT  
		Size: 858.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6b4bd360896a3a43fcb937b5b26cb6c11bd4daa55d9273aeed2d783ebe2cbbc9`  
		Last Modified: Wed, 02 Dec 2026 08:39:49 GMT  
		Size: 155.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-eclipse-temurin-11-alpine` - unknown; unknown

```console
$ docker pull maven@sha256:762556a00a06315647f73f91779075183a3e7f51b6518c41b2351fa19b364da5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.1 MB (1140129 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:38b855b2c0a85f8e0c6e1933543f4f70b515ab8d9960280a9d9c641918362533`

```dockerfile
```

-	Layers:
	-	`sha256:7e85cadbf0dc04f67761e6c7e9ba026db3be9fbdbb561b74c869f6f9786487ab`  
		Last Modified: Wed, 02 Dec 2026 08:39:49 GMT  
		Size: 1.1 MB (1123080 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:22eb7632697c3c067978937d769f67afbcf01f62b777a0796969eb258faee947`  
		Last Modified: Wed, 02 Dec 2026 08:39:49 GMT  
		Size: 17.0 KB (17049 bytes)  
		MIME: application/vnd.in-toto+json
