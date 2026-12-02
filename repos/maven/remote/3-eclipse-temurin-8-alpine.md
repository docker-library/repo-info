## `maven:3-eclipse-temurin-8-alpine`

```console
$ docker pull maven@sha256:608119ce41e9c5a5b8d327109139db16c24db51b59e328d05291bd620659a5c0
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `maven:3-eclipse-temurin-8-alpine` - linux; amd64

```console
$ docker pull maven@sha256:2d47cc76324675c3a67ee93c78fcd146769b7d3582a1bf860184f602c87c4d1d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **89.1 MB (89082048 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2329f8877210689e8b974eab1b46190f58966bf1738d91dba2fc0e25863695be`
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
# Wed, 02 Dec 2026 08:36:16 GMT
RUN apk add --no-cache bash procps curl tar openssh-client # buildkit
# Wed, 02 Dec 2026 08:36:16 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 02 Dec 2026 08:36:16 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 08:36:16 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 08:36:16 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 02 Dec 2026 08:36:16 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 02 Dec 2026 08:36:16 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 02 Dec 2026 08:36:16 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 02 Dec 2026 08:36:17 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 02 Dec 2026 08:36:17 GMT
ARG USER_HOME_DIR=/root
# Wed, 02 Dec 2026 08:36:17 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 02 Dec 2026 08:36:17 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 02 Dec 2026 08:36:17 GMT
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
	-	`sha256:e0462b71f8127c0c36895164db53d67cfe231b85f4ec53e1ef6a8355b46eafc1`  
		Last Modified: Wed, 02 Dec 2026 08:36:25 GMT  
		Size: 3.3 MB (3335465 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7345bf2b3cdb21cecbb7c8ba4cf969dfd707106bff5731418f956d857c1e93c8`  
		Last Modified: Wed, 02 Dec 2026 08:36:25 GMT  
		Size: 9.4 MB (9351274 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e1365359ffd2a5ed0811ba7adc6151167724fe1b1400d91376de09a07e25e6f1`  
		Last Modified: Wed, 02 Dec 2026 08:36:25 GMT  
		Size: 857.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8108532fa3538dd542d01909b390b886778554751e0f405ec5f943a7ced4d486`  
		Last Modified: Wed, 02 Dec 2026 08:36:25 GMT  
		Size: 154.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-eclipse-temurin-8-alpine` - unknown; unknown

```console
$ docker pull maven@sha256:531ad76f672fad64802860b2d9b7734f5378f971865e71a82a2f5ca952094c12
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.2 MB (1240792 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f320c1370b1830366f581622c048e57890ea98f717cdbc92bd993aebe9e649ff`

```dockerfile
```

-	Layers:
	-	`sha256:52ad0d7ac095b2fda84480cd87247a6f9d8d5e61a78a9ce2e9afba99c4c542c1`  
		Last Modified: Wed, 02 Dec 2026 08:36:25 GMT  
		Size: 1.2 MB (1223767 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6eb3816fec0a70b5aa24b8a6c129f0fc523a5be668c7bd89402dbce530a609ea`  
		Last Modified: Wed, 02 Dec 2026 08:36:24 GMT  
		Size: 17.0 KB (17025 bytes)  
		MIME: application/vnd.in-toto+json
