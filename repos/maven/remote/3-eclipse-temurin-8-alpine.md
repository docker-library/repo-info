## `maven:3-eclipse-temurin-8-alpine`

```console
$ docker pull maven@sha256:349c58d22b964ef71974f56692870a34ee8b83482f8da221e761aa9e9b134fbb
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `maven:3-eclipse-temurin-8-alpine` - linux; amd64

```console
$ docker pull maven@sha256:e6a8da35c60fd091d9022cc7d90f0c131f8282b1c3e4c0175b5fbb33c845188a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **89.1 MB (89082087 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:acfbc5c29bc400c9e6556658813f3bed1ace6c471173629140f6806c4376693b`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:28 GMT
ADD alpine-minirootfs-3.24.4-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:28 GMT
CMD ["/bin/sh"]
# Mon, 30 Nov 2026 19:42:31 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 30 Nov 2026 19:42:31 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 30 Nov 2026 19:42:31 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Mon, 30 Nov 2026 19:42:31 GMT
RUN set -eux;     apk add --no-cache         fontconfig ttf-dejavu         gnupg         ca-certificates p11-kit-trust         musl-locales musl-locales-lang         tzdata         coreutils         openssl     ;     rm -rf /var/cache/apk/* # buildkit
# Mon, 30 Nov 2026 19:42:31 GMT
ENV JAVA_VERSION=jdk8u514-b01
# Mon, 30 Nov 2026 19:42:36 GMT
RUN set -eux;     ARCH="$(apk --print-arch)";     case "${ARCH}" in        x86_64)          ESUM='f2eacf6b06e56b4014888b07b7e72d37011d5e2da97cee5ba4d22451a97e9550';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_x64_alpine-linux_hotspot_8u514b01.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/src.zip; # buildkit
# Mon, 30 Nov 2026 19:42:37 GMT
RUN set -eux;     echo "Verifying install ...";     echo "javac -version"; javac -version;     echo "java -version"; java -version;     echo "Complete." # buildkit
# Mon, 30 Nov 2026 19:42:37 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Mon, 30 Nov 2026 19:42:37 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Wed, 16 Dec 2026 06:12:22 GMT
RUN apk add --no-cache bash procps curl tar openssh-client # buildkit
# Wed, 16 Dec 2026 06:12:22 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 16 Dec 2026 06:12:22 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 06:12:22 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 06:12:22 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 16 Dec 2026 06:12:22 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 16 Dec 2026 06:12:22 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 16 Dec 2026 06:12:22 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 16 Dec 2026 06:12:22 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 16 Dec 2026 06:12:22 GMT
ARG USER_HOME_DIR=/root
# Wed, 16 Dec 2026 06:12:22 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 16 Dec 2026 06:12:22 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 16 Dec 2026 06:12:22 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17`  
		Last Modified: Thu, 05 Nov 2026 18:00:35 GMT  
		Size: 3.9 MB (3853673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9140d307532d0640338d4c7be96cfad9eca7e89cf6da0a1de59e2f93c9318e0a`  
		Last Modified: Mon, 30 Nov 2026 19:42:48 GMT  
		Size: 19.4 MB (19425540 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6166f9a3168bb28b91cc8921827ee067b4db6a6abb67c23e1e0ea7485786e4a3`  
		Last Modified: Mon, 30 Nov 2026 19:42:49 GMT  
		Size: 53.1 MB (53112474 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:935bd9fdfc477898c2bfc869bf3de7ba13c64be80f7a0ab706b9565eb0876d13`  
		Last Modified: Mon, 30 Nov 2026 19:42:47 GMT  
		Size: 128.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0a9fc96275d54583a96e16b6cbfaf84b411432067066a1a291230b97645a9512`  
		Last Modified: Mon, 30 Nov 2026 19:42:47 GMT  
		Size: 2.5 KB (2483 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4b1329269717848782abaee9defffe2864a165cfb1387429e7f4614371ed333f`  
		Last Modified: Wed, 16 Dec 2026 06:12:57 GMT  
		Size: 3.3 MB (3335492 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:734f24be776c3a18f16f5517f17fc8d7c8bb57b0968fb09b26861f33dd0b3152`  
		Last Modified: Wed, 16 Dec 2026 06:12:57 GMT  
		Size: 9.4 MB (9351285 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c7ed7d25b9d042464f94ec8755c4cccc309dd286db4ee8bdcc8ec9c1a44596bb`  
		Last Modified: Wed, 16 Dec 2026 06:12:57 GMT  
		Size: 857.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d2c8ca54678c6c813a96eaa7c14e25e43e620613379099645c0988666392ad18`  
		Last Modified: Wed, 16 Dec 2026 06:12:57 GMT  
		Size: 155.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-eclipse-temurin-8-alpine` - unknown; unknown

```console
$ docker pull maven@sha256:a722560f150706040e624d22951b64f120adff94e589fee06fa55161dd81305d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.3 MB (1325534 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:42854a39b3345e529ea024953e43f082ed8aca3948a9aba0c4070b0e5991298f`

```dockerfile
```

-	Layers:
	-	`sha256:4d4f17e085943854624b4564cae3bfb5e58d0993f7ecc024d64c5b7131e3dae9`  
		Last Modified: Wed, 16 Dec 2026 06:12:57 GMT  
		Size: 1.3 MB (1308509 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5057eb47ab21c1c7ae1c10fdc557fe6d30bef2a7ff549f4b0675e513770e9173`  
		Last Modified: Wed, 16 Dec 2026 06:12:57 GMT  
		Size: 17.0 KB (17025 bytes)  
		MIME: application/vnd.in-toto+json
