## `maven:3-eclipse-temurin-8-alpine`

```console
$ docker pull maven@sha256:f32979c2143cba374034a58523e8b692b343017b90d70fb83cea75acf38b8608
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `maven:3-eclipse-temurin-8-alpine` - linux; amd64

```console
$ docker pull maven@sha256:f82d4ff9422a0fff4c1b9323ae306c8b9b595e997a2376fffc45b9c2347629ab
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **89.1 MB (89082039 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:25f4a28ce3334b513600bffc0ce30a9a3e11dbc2796d86886a23f29eb953a00f`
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
# Mon, 30 Nov 2026 22:36:20 GMT
RUN apk add --no-cache bash procps curl tar openssh-client # buildkit
# Mon, 30 Nov 2026 22:36:20 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Mon, 30 Nov 2026 22:36:20 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Mon, 30 Nov 2026 22:36:20 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Mon, 30 Nov 2026 22:36:20 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Mon, 30 Nov 2026 22:36:20 GMT
ENV MAVEN_HOME=/usr/share/maven
# Mon, 30 Nov 2026 22:36:20 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Mon, 30 Nov 2026 22:36:20 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Mon, 30 Nov 2026 22:36:20 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Mon, 30 Nov 2026 22:36:20 GMT
ARG USER_HOME_DIR=/root
# Mon, 30 Nov 2026 22:36:20 GMT
ENV MAVEN_CONFIG=/root/.m2
# Mon, 30 Nov 2026 22:36:20 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Mon, 30 Nov 2026 22:36:20 GMT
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
	-	`sha256:26121d6d289f91854ea6fb0a54290fa71773efee57abfd960abc796b318f074f`  
		Last Modified: Mon, 30 Nov 2026 22:36:28 GMT  
		Size: 3.3 MB (3335463 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bcd19385269918eabd8e92ab01af756fba968cf12745e48300c6e98cae03f241`  
		Last Modified: Mon, 30 Nov 2026 22:36:28 GMT  
		Size: 9.4 MB (9351267 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4b149319b6bad43314024bc65bf78370a8de5e6ea24c9130cb81cfec06cc4145`  
		Last Modified: Mon, 30 Nov 2026 22:36:28 GMT  
		Size: 858.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cc0e6963667aebb59a22baf2635eb853b9e0018f14cb6cf85f86872d0a2617e5`  
		Last Modified: Mon, 30 Nov 2026 22:36:28 GMT  
		Size: 153.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-eclipse-temurin-8-alpine` - unknown; unknown

```console
$ docker pull maven@sha256:8364760babceb4cd235c88eb20dc36770133380e41a6b6921e4deac841980d82
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.2 MB (1240791 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0bc174718cde9b2f864591a09ce83e1b4fd6939fbd1c45626005b7a8b604a13f`

```dockerfile
```

-	Layers:
	-	`sha256:810f2bb0bc26ea626cca3a84669d08837f9d44b571b6bb4aa761d5067d803653`  
		Last Modified: Mon, 30 Nov 2026 22:36:28 GMT  
		Size: 1.2 MB (1223767 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:cdde75c7e541a27ffb14c173b421ef42d7d33b5cad140d8faaab75f4870b376b`  
		Last Modified: Mon, 30 Nov 2026 22:36:28 GMT  
		Size: 17.0 KB (17024 bytes)  
		MIME: application/vnd.in-toto+json
