## `maven:3-eclipse-temurin-27-alpine`

```console
$ docker pull maven@sha256:448f6f65f8eace79e131e98e33d314f3bb2417e3d63c5aa8a4ff2b8db5778d87
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `maven:3-eclipse-temurin-27-alpine` - linux; amd64

```console
$ docker pull maven@sha256:bd86b68dfb35bf5ead45be007952688414cd74fd44ab62635da42f82bc38a140
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **127.4 MB (127433528 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:027c26f83002c97e8dcdd0515deabd22c957f28d2711d6d5cc199e3243570486`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:28 GMT
ADD alpine-minirootfs-3.24.4-x86_64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:28 GMT
CMD ["/bin/sh"]
# Fri, 20 Nov 2026 17:44:08 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Fri, 20 Nov 2026 17:44:08 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 20 Nov 2026 17:44:08 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Fri, 20 Nov 2026 17:44:08 GMT
RUN set -eux;     apk add --no-cache         fontconfig ttf-dejavu         ca-certificates p11-kit-trust         musl-locales musl-locales-lang         binutils         tzdata         coreutils         openssl     ;     rm -rf /var/cache/apk/* # buildkit
# Fri, 20 Nov 2026 17:44:08 GMT
ENV JAVA_VERSION=jdk-27.0.1.1+4
# Fri, 20 Nov 2026 17:44:16 GMT
RUN set -eux;     ARCH="$(apk --print-arch)";     case "${ARCH}" in        aarch64)          ESUM='59acad2d59372019deed763257b4f0b3413399f964462bd64bbf4cf9af6e8367';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_aarch64_alpine-linux_hotspot_27.0.1.1_4.tar.gz';          ;;        x86_64)          ESUM='5ac34cbeed56fba0456cf94d1d8df3568ab852e196f54abf5172257f3d167dda';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_x64_alpine-linux_hotspot_27.0.1.1_4.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     apk add --no-cache --virtual .fetch-deps gnupg;     wget -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip;     apk del --no-network .fetch-deps; # buildkit
# Fri, 20 Nov 2026 17:44:17 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Fri, 20 Nov 2026 17:44:18 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Fri, 20 Nov 2026 17:44:18 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Fri, 20 Nov 2026 17:44:18 GMT
CMD ["jshell"]
# Thu, 17 Dec 2026 02:09:33 GMT
RUN apk add --no-cache bash procps curl tar openssh-client # buildkit
# Thu, 17 Dec 2026 02:09:34 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Thu, 17 Dec 2026 02:09:34 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 02:09:34 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 02:09:34 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Thu, 17 Dec 2026 02:09:34 GMT
ENV MAVEN_HOME=/usr/share/maven
# Thu, 17 Dec 2026 02:09:34 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Thu, 17 Dec 2026 02:09:34 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Thu, 17 Dec 2026 02:09:34 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Thu, 17 Dec 2026 02:09:34 GMT
ARG USER_HOME_DIR=/root
# Thu, 17 Dec 2026 02:09:34 GMT
ENV MAVEN_CONFIG=/root/.m2
# Thu, 17 Dec 2026 02:09:34 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Thu, 17 Dec 2026 02:09:34 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:881fc932939efef04ca120ad44bbd2c0917851eb247aa4995428afb1e80ede17`  
		Last Modified: Thu, 05 Nov 2026 18:00:35 GMT  
		Size: 3.9 MB (3853673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2aeee3b8ca067410568810e0efbd16d57741a1f17966264e9adc3e79c65aa2ae`  
		Last Modified: Fri, 20 Nov 2026 17:44:32 GMT  
		Size: 16.8 MB (16849475 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:43ec896341e6ca00079991cb3c425ac6747adf09907d6189f7d425b3625f4cba`  
		Last Modified: Fri, 20 Nov 2026 17:44:34 GMT  
		Size: 92.9 MB (92939945 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:958614ee38b02262baac252c06d075d9f638dfbc1ebe9535309dd9103094146e`  
		Last Modified: Fri, 20 Nov 2026 17:44:31 GMT  
		Size: 129.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3b74833d7c5946623d50d72f9876bd97364829ba185c414134114ce0089bf007`  
		Last Modified: Fri, 20 Nov 2026 17:44:31 GMT  
		Size: 2.5 KB (2463 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:82bca92c0f880eee3876634d8f7b8ecf58053669917a669f8e33130b199a675d`  
		Last Modified: Thu, 17 Dec 2026 02:10:14 GMT  
		Size: 4.4 MB (4385309 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:780007a8860eb28fc50786bfb4d3027a2f8bb6e62bc148b007e5646d3198a2f8`  
		Last Modified: Thu, 17 Dec 2026 02:10:14 GMT  
		Size: 9.4 MB (9401495 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3532683d7a94d371c076990f2c7af5bf4a78f69031ef70e008e8335d618d2b9a`  
		Last Modified: Thu, 17 Dec 2026 02:10:14 GMT  
		Size: 883.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:782829630f436a425abf2eef3a66b486faaa6de369b62095d55ae345b77ff359`  
		Last Modified: Thu, 17 Dec 2026 02:10:07 GMT  
		Size: 156.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-eclipse-temurin-27-alpine` - unknown; unknown

```console
$ docker pull maven@sha256:7e25a9435bb342af914179660fed09ec336653f71868985f23457a8a41af3998
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.2 MB (1198193 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ac7919ff4ff0569023fe7a765639e7ed5f8d51b0802e2960a9bb8ecb079314b2`

```dockerfile
```

-	Layers:
	-	`sha256:7b2b305ce09a6e5178076f959f81cb802c070ae0166f71b36abf4d8809e54166`  
		Last Modified: Thu, 17 Dec 2026 02:10:14 GMT  
		Size: 1.2 MB (1181152 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2dbdb89f2906d89cb42d6272259cf49bf7577efc2ea9b96fb300f49acce86b71`  
		Last Modified: Thu, 17 Dec 2026 02:10:13 GMT  
		Size: 17.0 KB (17041 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-eclipse-temurin-27-alpine` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:1965744f4ddfef7d9bf24e1e5b376fe749e6523825af080db167b48bfed93628
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **127.1 MB (127102767 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3e06c15e8609a8fdaa099f8cdb483ad37b982efdd59618b8e7e0fef2963e32d2`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Thu, 05 Nov 2026 18:00:31 GMT
ADD alpine-minirootfs-3.24.4-aarch64.tar.gz / # buildkit
# Thu, 05 Nov 2026 18:00:31 GMT
CMD ["/bin/sh"]
# Fri, 20 Nov 2026 17:43:38 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Fri, 20 Nov 2026 17:43:38 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 20 Nov 2026 17:43:38 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Fri, 20 Nov 2026 17:43:38 GMT
RUN set -eux;     apk add --no-cache         fontconfig ttf-dejavu         ca-certificates p11-kit-trust         musl-locales musl-locales-lang         binutils         tzdata         coreutils         openssl     ;     rm -rf /var/cache/apk/* # buildkit
# Fri, 20 Nov 2026 17:43:38 GMT
ENV JAVA_VERSION=jdk-27.0.1.1+4
# Fri, 20 Nov 2026 17:43:49 GMT
RUN set -eux;     ARCH="$(apk --print-arch)";     case "${ARCH}" in        aarch64)          ESUM='59acad2d59372019deed763257b4f0b3413399f964462bd64bbf4cf9af6e8367';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_aarch64_alpine-linux_hotspot_27.0.1.1_4.tar.gz';          ;;        x86_64)          ESUM='5ac34cbeed56fba0456cf94d1d8df3568ab852e196f54abf5172257f3d167dda';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_x64_alpine-linux_hotspot_27.0.1.1_4.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     apk add --no-cache --virtual .fetch-deps gnupg;     wget -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip;     apk del --no-network .fetch-deps; # buildkit
# Fri, 20 Nov 2026 17:43:51 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Fri, 20 Nov 2026 17:43:51 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Fri, 20 Nov 2026 17:43:51 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Fri, 20 Nov 2026 17:43:51 GMT
CMD ["jshell"]
# Thu, 17 Dec 2026 02:09:40 GMT
RUN apk add --no-cache bash procps curl tar openssh-client # buildkit
# Thu, 17 Dec 2026 02:09:40 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Thu, 17 Dec 2026 02:09:40 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 02:09:40 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 02:09:40 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Thu, 17 Dec 2026 02:09:40 GMT
ENV MAVEN_HOME=/usr/share/maven
# Thu, 17 Dec 2026 02:09:40 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Thu, 17 Dec 2026 02:09:40 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Thu, 17 Dec 2026 02:09:40 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Thu, 17 Dec 2026 02:09:40 GMT
ARG USER_HOME_DIR=/root
# Thu, 17 Dec 2026 02:09:40 GMT
ENV MAVEN_CONFIG=/root/.m2
# Thu, 17 Dec 2026 02:09:40 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Thu, 17 Dec 2026 02:09:40 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:b90627b8f4292fd3cb63f0f27f0b11c37f04ba88ef3b78d4948ea0ace18c85e9`  
		Last Modified: Thu, 05 Nov 2026 18:00:38 GMT  
		Size: 4.2 MB (4190595 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b2661c2cca2f3c5f8dee8d0a449607ae963a34a07b733cafc77d1f24028c99a7`  
		Last Modified: Fri, 20 Nov 2026 17:44:07 GMT  
		Size: 17.2 MB (17204320 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:091dbb946d3e6219876ab33c96d1de075e89c07107729acc0988974d07d97857`  
		Last Modified: Fri, 20 Nov 2026 17:44:08 GMT  
		Size: 91.8 MB (91827775 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c1e8ab866c79b790d60c4e8ed14fa9e848a6d68032bf9332e1d71c0fdbac0062`  
		Last Modified: Fri, 20 Nov 2026 17:44:06 GMT  
		Size: 129.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2db787ed6893691295d0621cc1eef284322e32579d35485522037222b0656ad6`  
		Last Modified: Fri, 20 Nov 2026 17:43:53 GMT  
		Size: 2.5 KB (2460 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f8bb95703d5868abb1f30fa7da1f1edc37563b3e09e481d0f8cd95fc8a72344`  
		Last Modified: Thu, 17 Dec 2026 02:10:19 GMT  
		Size: 4.5 MB (4474951 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0410b3b88c3aba6c17486134d40f9ace71cea43a8569d076d1e65a9f9225fdf8`  
		Last Modified: Thu, 17 Dec 2026 02:10:19 GMT  
		Size: 9.4 MB (9401497 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2b9427c35a8df3a6a40895267b6a1c3691d50117a678c0cfe6673897c555d316`  
		Last Modified: Thu, 17 Dec 2026 02:10:19 GMT  
		Size: 885.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d5d2ee5444e86ca0d8b87a1f6560f9757445c9e76c86172855512a12653fc2cc`  
		Last Modified: Thu, 17 Dec 2026 02:10:19 GMT  
		Size: 155.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-eclipse-temurin-27-alpine` - unknown; unknown

```console
$ docker pull maven@sha256:6cab4af75f68b949b42e98b354fd35beb27f2e696bac77c7eea09585ba7520bb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **1.3 MB (1347758 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fe9acfe80a940755ee32896a17498c49137667a6d4af9dfbb487ef44a14f6842`

```dockerfile
```

-	Layers:
	-	`sha256:c5f241539cf4f70e7c7a003d47828df58a35f17d40cff084b250b8b60bc6722d`  
		Last Modified: Thu, 17 Dec 2026 02:10:19 GMT  
		Size: 1.3 MB (1330583 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:240d8ec56ce87bf3e3f489fc51249c34f8efc3642c2525c1cfce183b7954b4da`  
		Last Modified: Thu, 17 Dec 2026 02:10:18 GMT  
		Size: 17.2 KB (17175 bytes)  
		MIME: application/vnd.in-toto+json
