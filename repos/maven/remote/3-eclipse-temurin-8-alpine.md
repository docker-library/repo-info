## `maven:3-eclipse-temurin-8-alpine`

```console
$ docker pull maven@sha256:af82cbec7f199369f2090456f236ad967fae04b4e268f4c47f5a4fcbefdce07c
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 2
	-	linux; amd64
	-	unknown; unknown

### `maven:3-eclipse-temurin-8-alpine` - linux; amd64

```console
$ docker pull maven@sha256:51fdb85f278dac60f8d320bf5dc0a9249837eb91733ee234acc9828da5926605
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **89.1 MB (89132327 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a34eb4abceb65c3fa9a09d0b7efc35464971dc7a9aa0a0769c7d53a4a0d660ff`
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
# Thu, 17 Dec 2026 02:09:57 GMT
RUN apk add --no-cache bash procps curl tar openssh-client # buildkit
# Thu, 17 Dec 2026 02:09:57 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Thu, 17 Dec 2026 02:09:57 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 02:09:57 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 02:09:57 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Thu, 17 Dec 2026 02:09:57 GMT
ENV MAVEN_HOME=/usr/share/maven
# Thu, 17 Dec 2026 02:09:57 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Thu, 17 Dec 2026 02:09:57 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Thu, 17 Dec 2026 02:09:58 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Thu, 17 Dec 2026 02:09:58 GMT
ARG USER_HOME_DIR=/root
# Thu, 17 Dec 2026 02:09:58 GMT
ENV MAVEN_CONFIG=/root/.m2
# Thu, 17 Dec 2026 02:09:58 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Thu, 17 Dec 2026 02:09:58 GMT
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
	-	`sha256:c3aec2a1a475c3b96437276f24d7161b8b15c683a2768f6449fbbf8dbf58d843`  
		Last Modified: Thu, 17 Dec 2026 02:10:48 GMT  
		Size: 3.3 MB (3335487 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:52f8d79f1ee9b5bb77d40964724516a7859b3211e65a5fb8dcea1303e9706aba`  
		Last Modified: Thu, 17 Dec 2026 02:10:48 GMT  
		Size: 9.4 MB (9401499 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:df112795bdf8561072dd2cdf7338d12895a8da2415586d7872c7c574b1031c2d`  
		Last Modified: Thu, 17 Dec 2026 02:10:48 GMT  
		Size: 887.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e6d0dbb273b69d8be61947c2ed6f0cae7cd3e33c683fc9c9f1ef51261a715b3c`  
		Last Modified: Thu, 17 Dec 2026 02:10:48 GMT  
		Size: 156.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-eclipse-temurin-8-alpine` - unknown; unknown

```console
$ docker pull maven@sha256:93db3e39841fed9587157ca36554316f9397e7edccae6b57bfe22fd789840163
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.3 MB (1325546 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c2dad0f61fe0eb779c0d42d66287619c8c760dc66c191f3cf5f2bad7f6fd5b35`

```dockerfile
```

-	Layers:
	-	`sha256:ff18186123e59c32eeb1ca16c16b6a4a1eaa50d8512a92471847b7d00b1df73c`  
		Last Modified: Thu, 17 Dec 2026 02:10:48 GMT  
		Size: 1.3 MB (1308521 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:599e99bd47ffa8893ed8d318ede007e0eeb11a540014349ad87da4e9304903fc`  
		Last Modified: Thu, 17 Dec 2026 02:10:47 GMT  
		Size: 17.0 KB (17025 bytes)  
		MIME: application/vnd.in-toto+json
