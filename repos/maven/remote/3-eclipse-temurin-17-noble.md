## `maven:3-eclipse-temurin-17-noble`

```console
$ docker pull maven@sha256:4eb2c7abab9d24cdda72b7152e2b94ae77ea422c6b5e803aa6ca52e5e161c5c8
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 12
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown
	-	linux; riscv64
	-	unknown; unknown
	-	linux; s390x
	-	unknown; unknown

### `maven:3-eclipse-temurin-17-noble` - linux; amd64

```console
$ docker pull maven@sha256:6dd416867d904f568f885d1876d4cada9c073674224d7594e2e532bbb0664a7f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **233.3 MB (233278259 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0aeade2291ebe8ff685e34b78e49cf133df6c2598960c1e158bae36bf5915638`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:33 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:33 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:33 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:28:36 GMT
ADD file:386e8095830c34a79fdb0d6c794ef42edc41f22d265be423b66bf5f7812db703 in / 
# Mon, 14 Dec 2026 21:28:37 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:33:14 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 16 Dec 2026 02:33:14 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 02:33:14 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Wed, 16 Dec 2026 02:33:14 GMT
RUN set -eux;     apt-get update;     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends         curl         wget         gnupg         fontconfig         ca-certificates p11-kit         binutils         tzdata         locales     ;     echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen;     locale-gen en_US.UTF-8;     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:33:14 GMT
ENV JAVA_VERSION=jdk-17.0.21.1+2
# Wed, 16 Dec 2026 02:33:19 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64)          ESUM='0b0ac5eab6db6abaec68c9913bcddb31321e5da411c45073d520d9c125e6f7b4';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jdk_x64_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        arm64)          ESUM='1d808f4b558e9de63d8ba3ead21ffc8b9de204894eff3c19d52c1480aa17cc58';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jdk_aarch64_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        armhf)          ESUM='f953d9c38eea3906c04e44bc434c34a503275b19be2c2b2a61939522828ba64e';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jdk_arm_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        ppc64el)          ESUM='63cc39d8a774a913126117b78ae937e14be148784d48ee374e73b9ae100f2226';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jdk_ppc64le_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        riscv64)          ESUM='b94f85e63372c456202a105068b5f0fec50e26618888c0841d9f1ecb8acd29dd';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jdk_riscv64_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        s390x)          ESUM='5eb485f9c907d87aab0523cf8c08a68648ebafe102d0076fed87ce5cf95ee1e2';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jdk_s390x_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip;     find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf;     ldconfig;     java -Xshare:dump; # buildkit
# Wed, 16 Dec 2026 02:33:20 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Wed, 16 Dec 2026 02:33:21 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:33:21 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Wed, 16 Dec 2026 02:33:21 GMT
CMD ["jshell"]
# Thu, 17 Dec 2026 00:50:25 GMT
RUN apt-get update   && apt-get install -y ca-certificates curl git openssh-client --no-install-recommends   && rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 17 Dec 2026 00:50:29 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Thu, 17 Dec 2026 00:50:29 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 00:50:29 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 00:50:29 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Thu, 17 Dec 2026 00:50:29 GMT
ENV MAVEN_HOME=/usr/share/maven
# Thu, 17 Dec 2026 00:50:29 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Thu, 17 Dec 2026 00:50:29 GMT
COPY mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Thu, 17 Dec 2026 00:50:29 GMT
COPY settings-docker.xml /usr/share/maven/ref/ # buildkit
# Thu, 17 Dec 2026 00:50:29 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Thu, 17 Dec 2026 00:50:29 GMT
ARG USER_HOME_DIR=/root
# Thu, 17 Dec 2026 00:50:29 GMT
ENV MAVEN_CONFIG=/root/.m2
# Thu, 17 Dec 2026 00:50:29 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Thu, 17 Dec 2026 00:50:29 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6bd67c1ca78c736f3b185bda83cc7554d8a2fed60294733641feae859c8e6ec1`  
		Last Modified: Wed, 16 Dec 2026 02:34:02 GMT  
		Size: 23.0 MB (22953677 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a2d338f04dc249bdbaaecd331026ea0cc7b6203e7cd6ae0cde00cae88b97da21`  
		Last Modified: Wed, 16 Dec 2026 02:34:05 GMT  
		Size: 146.1 MB (146120519 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9f03026ec01919375cfb5c68ae1529da69a5d9c316194f33daf865968a5edc5b`  
		Last Modified: Wed, 16 Dec 2026 02:34:01 GMT  
		Size: 158.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:22ddceef8415c3acdd2ec4ea4e1436bec5e62d911af719bcdf491c55e6cf4026`  
		Last Modified: Wed, 16 Dec 2026 02:34:01 GMT  
		Size: 2.5 KB (2465 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0062a21f62bae4033de75c0545178e8e7c097ddce2b4d309c0e6d28a8b418886`  
		Last Modified: Thu, 17 Dec 2026 00:51:17 GMT  
		Size: 25.0 MB (25002985 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d64cae86d76ccc569f0244c62f272fdecd5489c65bae2537fb26d23ad51dd112`  
		Last Modified: Thu, 17 Dec 2026 00:51:16 GMT  
		Size: 9.4 MB (9401246 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bfe6c851cc75e8d79bb1c7425d26f9bafa6b06e80caf8cbfd58041d2d7681ab5`  
		Last Modified: Thu, 17 Dec 2026 00:51:16 GMT  
		Size: 875.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d5e36c631684da55e85e53c129d4b0243ffd7dd221416593ea24bdfd7d28968e`  
		Last Modified: Thu, 17 Dec 2026 00:51:16 GMT  
		Size: 356.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f8ec1d01223515234426bcc1db1585a422fc3818d4e87861f422b4ccdb165721`  
		Last Modified: Thu, 17 Dec 2026 00:51:17 GMT  
		Size: 153.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-eclipse-temurin-17-noble` - unknown; unknown

```console
$ docker pull maven@sha256:9b2fc842528c63efef3b3dc85e36ea9413b9fe38736a632d914a9323a7984a93
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.1 MB (5127470 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:15f13555e0d9adecd5cda2b1c86136812867d9c27c2cfdca8a4433dcdbf77881`

```dockerfile
```

-	Layers:
	-	`sha256:a9e8a9a22b5a1b127221d0eb0d02235970a817bf8cf7615cab9049cbdb2a05fb`  
		Last Modified: Thu, 17 Dec 2026 00:51:16 GMT  
		Size: 5.1 MB (5102641 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3187148f997bb25143b1f7c43d843025ee85a347b31cbfbd9effbb20ad1ab66d`  
		Last Modified: Thu, 17 Dec 2026 00:51:15 GMT  
		Size: 24.8 KB (24829 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-eclipse-temurin-17-noble` - linux; arm variant v7

```console
$ docker pull maven@sha256:44239458f998ea77088623b68bd0f2cc6e50ab46c0e365f979573daa8b01303b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **230.6 MB (230588470 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:97207a1f754ad2842ee5cf426e5c299792a55c7c2b1b41bc6770f671ffa0e3b2`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Mon, 14 Dec 2026 21:29:18 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:29:18 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:29:18 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:29:22 GMT
ADD file:f03edd0fb3aac1877f2f30a3079a66c72aa2997df018b355455eb4616350a0aa in / 
# Mon, 14 Dec 2026 21:29:22 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:39:46 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 16 Dec 2026 02:39:46 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 02:39:46 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Wed, 16 Dec 2026 02:39:46 GMT
RUN set -eux;     apt-get update;     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends         curl         wget         gnupg         fontconfig         ca-certificates p11-kit         binutils         tzdata         locales     ;     echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen;     locale-gen en_US.UTF-8;     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:39:46 GMT
ENV JAVA_VERSION=jdk-17.0.21.1+2
# Wed, 16 Dec 2026 02:39:58 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64)          ESUM='0b0ac5eab6db6abaec68c9913bcddb31321e5da411c45073d520d9c125e6f7b4';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jdk_x64_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        arm64)          ESUM='1d808f4b558e9de63d8ba3ead21ffc8b9de204894eff3c19d52c1480aa17cc58';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jdk_aarch64_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        armhf)          ESUM='f953d9c38eea3906c04e44bc434c34a503275b19be2c2b2a61939522828ba64e';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jdk_arm_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        ppc64el)          ESUM='63cc39d8a774a913126117b78ae937e14be148784d48ee374e73b9ae100f2226';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jdk_ppc64le_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        riscv64)          ESUM='b94f85e63372c456202a105068b5f0fec50e26618888c0841d9f1ecb8acd29dd';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jdk_riscv64_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        s390x)          ESUM='5eb485f9c907d87aab0523cf8c08a68648ebafe102d0076fed87ce5cf95ee1e2';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jdk_s390x_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip;     find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf;     ldconfig;     java -Xshare:dump; # buildkit
# Wed, 16 Dec 2026 02:40:00 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Wed, 16 Dec 2026 02:40:00 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:40:00 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Wed, 16 Dec 2026 02:40:00 GMT
CMD ["jshell"]
# Thu, 17 Dec 2026 00:44:34 GMT
RUN apt-get update   && apt-get install -y ca-certificates curl git openssh-client --no-install-recommends   && rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 17 Dec 2026 00:44:39 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Thu, 17 Dec 2026 00:44:39 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 00:44:39 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 00:44:39 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Thu, 17 Dec 2026 00:44:39 GMT
ENV MAVEN_HOME=/usr/share/maven
# Thu, 17 Dec 2026 00:44:39 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Thu, 17 Dec 2026 00:44:39 GMT
COPY mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Thu, 17 Dec 2026 00:44:39 GMT
COPY settings-docker.xml /usr/share/maven/ref/ # buildkit
# Thu, 17 Dec 2026 00:44:39 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Thu, 17 Dec 2026 00:44:39 GMT
ARG USER_HOME_DIR=/root
# Thu, 17 Dec 2026 00:44:39 GMT
ENV MAVEN_CONFIG=/root/.m2
# Thu, 17 Dec 2026 00:44:39 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Thu, 17 Dec 2026 00:44:39 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:04dc5182560ae1d69a7fcc5fefba124b1afed7511eafd95cd4abd859fb2d8178`  
		Last Modified: Mon, 14 Dec 2026 22:16:11 GMT  
		Size: 26.9 MB (26932608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1c253e5297b8f80b9798ca7838bb1c2f5ff464f12f41610829f0da29fba42f6c`  
		Last Modified: Wed, 16 Dec 2026 02:41:06 GMT  
		Size: 21.4 MB (21366838 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:34c37c0233d5c2a74a8f83b3f4b130ef6abdb41322113974c34642113ffde373`  
		Last Modified: Wed, 16 Dec 2026 02:41:08 GMT  
		Size: 143.4 MB (143410744 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:213dffa9eaac17f202e027f09dd4b4a7e4f3b09951929896f8b0f640195ce096`  
		Last Modified: Wed, 16 Dec 2026 02:41:05 GMT  
		Size: 159.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aa99634a362389d2f1fb30875ecded0a0dc48e8e538b9ada836a5b16493f23b9`  
		Last Modified: Wed, 16 Dec 2026 02:41:05 GMT  
		Size: 2.5 KB (2464 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:444975770133b52840a3639be05575c9229dff218fe112f3f67639d0becf88bd`  
		Last Modified: Thu, 17 Dec 2026 00:45:23 GMT  
		Size: 29.5 MB (29473014 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:55480ad3fae6ec190b20ddabc5f0ad1e21a47c699f7a995ee19feaf02a0e0f9e`  
		Last Modified: Thu, 17 Dec 2026 00:45:22 GMT  
		Size: 9.4 MB (9401261 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bc6e6db6ce514d97e97114ac8357403d1a29472c2ed2b1e60fafb8fe0392d421`  
		Last Modified: Thu, 17 Dec 2026 00:45:22 GMT  
		Size: 873.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bf15e29d076f486b8541445eb9f96b492422c6eae9a3403bb913aebb036374a8`  
		Last Modified: Thu, 17 Dec 2026 00:45:22 GMT  
		Size: 355.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:99be9579b0860cb752cb827d1d661f6dcfc6707129aaccff3c737b6153cf88b0`  
		Last Modified: Thu, 17 Dec 2026 00:45:23 GMT  
		Size: 154.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-eclipse-temurin-17-noble` - unknown; unknown

```console
$ docker pull maven@sha256:88b4f95224ba6b9f7227cac0e7a8b743cbe9c542e4ff839501bc49949ecefd91
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.1 MB (5064256 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0821da006cd04d20734a5f83eb232b30947e63c6fb77120999d31c2006cf5a36`

```dockerfile
```

-	Layers:
	-	`sha256:d0bfac281b21758b099685f03c091d35c63a1a3e08fb0d127dce68d0590d35f9`  
		Last Modified: Thu, 17 Dec 2026 00:45:22 GMT  
		Size: 5.0 MB (5039291 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b2c0dd986f1cea7bf1601b096e397e588ba762578d47afbe8ba0521b01956058`  
		Last Modified: Thu, 17 Dec 2026 00:45:22 GMT  
		Size: 25.0 KB (24965 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-eclipse-temurin-17-noble` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:3448c7c1e1498279d24176c69ec5a9e972f2a2cfbbf34d8e7cd437136aa55f22
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **232.6 MB (232564582 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0967c8870f4ce42ec9958900a2e63634db8e7b746c299e959b17183e3cccf6eb`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:59 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:59 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:29:02 GMT
ADD file:4083c8fc46a7ac99a1dbd21c49b0aac6cbb5f4b22a18d9ea2e5006913a76784d in / 
# Mon, 14 Dec 2026 21:29:02 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:34:14 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 16 Dec 2026 02:34:14 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 02:34:14 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Wed, 16 Dec 2026 02:34:14 GMT
RUN set -eux;     apt-get update;     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends         curl         wget         gnupg         fontconfig         ca-certificates p11-kit         binutils         tzdata         locales     ;     echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen;     locale-gen en_US.UTF-8;     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:34:14 GMT
ENV JAVA_VERSION=jdk-17.0.21.1+2
# Wed, 16 Dec 2026 02:34:22 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64)          ESUM='0b0ac5eab6db6abaec68c9913bcddb31321e5da411c45073d520d9c125e6f7b4';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jdk_x64_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        arm64)          ESUM='1d808f4b558e9de63d8ba3ead21ffc8b9de204894eff3c19d52c1480aa17cc58';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jdk_aarch64_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        armhf)          ESUM='f953d9c38eea3906c04e44bc434c34a503275b19be2c2b2a61939522828ba64e';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jdk_arm_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        ppc64el)          ESUM='63cc39d8a774a913126117b78ae937e14be148784d48ee374e73b9ae100f2226';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jdk_ppc64le_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        riscv64)          ESUM='b94f85e63372c456202a105068b5f0fec50e26618888c0841d9f1ecb8acd29dd';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jdk_riscv64_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        s390x)          ESUM='5eb485f9c907d87aab0523cf8c08a68648ebafe102d0076fed87ce5cf95ee1e2';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jdk_s390x_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip;     find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf;     ldconfig;     java -Xshare:dump; # buildkit
# Wed, 16 Dec 2026 02:34:23 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Wed, 16 Dec 2026 02:34:23 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:34:23 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Wed, 16 Dec 2026 02:34:23 GMT
CMD ["jshell"]
# Thu, 17 Dec 2026 00:44:34 GMT
RUN apt-get update   && apt-get install -y ca-certificates curl git openssh-client --no-install-recommends   && rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 17 Dec 2026 00:44:39 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Thu, 17 Dec 2026 00:44:39 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 00:44:39 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 00:44:39 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Thu, 17 Dec 2026 00:44:39 GMT
ENV MAVEN_HOME=/usr/share/maven
# Thu, 17 Dec 2026 00:44:39 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Thu, 17 Dec 2026 00:44:39 GMT
COPY mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Thu, 17 Dec 2026 00:44:39 GMT
COPY settings-docker.xml /usr/share/maven/ref/ # buildkit
# Thu, 17 Dec 2026 00:44:39 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Thu, 17 Dec 2026 00:44:39 GMT
ARG USER_HOME_DIR=/root
# Thu, 17 Dec 2026 00:44:39 GMT
ENV MAVEN_CONFIG=/root/.m2
# Thu, 17 Dec 2026 00:44:39 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Thu, 17 Dec 2026 00:44:39 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c7e6f4a51419d8b5891bbd09756cbc9264e92e5d610737bbb7df6048d19d3026`  
		Last Modified: Wed, 16 Dec 2026 02:35:11 GMT  
		Size: 24.2 MB (24162267 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b0642fca68f47215442a11da1b52b51494fdcd59b72e8efd15d3753889179b89`  
		Last Modified: Wed, 16 Dec 2026 02:35:14 GMT  
		Size: 145.0 MB (145002552 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a8f7b7d265a7ae47a6fcc918b22513c4606f605523f9ebdcc628996cbad14abb`  
		Last Modified: Wed, 16 Dec 2026 02:35:10 GMT  
		Size: 159.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4a33c87a125aff61946b49718f2465b032f68e881bad23cea3db9e2cb7c4b130`  
		Last Modified: Wed, 16 Dec 2026 02:35:09 GMT  
		Size: 2.5 KB (2465 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:81c69492ce074ee0540eea4a8e2e338fa772fbc61f097ac242242b49760a0436`  
		Last Modified: Thu, 17 Dec 2026 00:45:27 GMT  
		Size: 25.0 MB (25026787 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:acb2d04e31b66849ff85e751960f6bb09557241867368d985c0f2a0c00216715`  
		Last Modified: Thu, 17 Dec 2026 00:45:27 GMT  
		Size: 9.4 MB (9401252 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8c53e570c3d863b31d2449888cd789f061c01131a463e680115fc525e5ea49fb`  
		Last Modified: Thu, 17 Dec 2026 00:45:26 GMT  
		Size: 874.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:12c2b28010a5743e0c62259d64e6ce3b5fb69bf4b89c030eb2cdb5fe3a3a25d1`  
		Last Modified: Thu, 17 Dec 2026 00:45:26 GMT  
		Size: 356.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aa63582c29bdb9c3c108093ce69c1cd872f24f63b454c1008f289d27dca99357`  
		Last Modified: Thu, 17 Dec 2026 00:45:27 GMT  
		Size: 154.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-eclipse-temurin-17-noble` - unknown; unknown

```console
$ docker pull maven@sha256:c46f2a2b492aaab984df94bd389b5f267e6a4fbd2939b59fe9edb753a126f61d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5265198 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8cc2182f450294fe280b4465623425370e3c7d197f9bc80d489a4d675abdbc1f`

```dockerfile
```

-	Layers:
	-	`sha256:16d341f4876f1af7624042e0cda9cb525e8ac1f11cbb363c8588500f6f459f97`  
		Last Modified: Thu, 17 Dec 2026 00:45:27 GMT  
		Size: 5.2 MB (5240202 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:60f7ef4f482e2b794f879557727ba83720d60e90054682422ccb4234e25cade0`  
		Last Modified: Thu, 17 Dec 2026 00:45:26 GMT  
		Size: 25.0 KB (24996 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-eclipse-temurin-17-noble` - linux; ppc64le

```console
$ docker pull maven@sha256:5553f00589027214878e091a5eaa591e434a7d22ed0ab16eb6dbff318a086ff2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **242.0 MB (241988098 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f1abb46d56ae75e69907dc58d996d6119b05b60c41e0a30bda65377f124975b6`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Mon, 14 Dec 2026 21:29:58 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:29:58 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:29:58 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:30:02 GMT
ADD file:1a076e2544e1837892fbd5041fd01422247d88e9d21fdc317453fa0aa494c7b4 in / 
# Mon, 14 Dec 2026 21:30:02 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 04:07:08 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 16 Dec 2026 04:07:08 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 04:07:08 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Wed, 16 Dec 2026 04:07:08 GMT
RUN set -eux;     apt-get update;     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends         curl         wget         gnupg         fontconfig         ca-certificates p11-kit         binutils         tzdata         locales     ;     echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen;     locale-gen en_US.UTF-8;     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 04:07:08 GMT
ENV JAVA_VERSION=jdk-17.0.21.1+2
# Wed, 16 Dec 2026 04:07:20 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64)          ESUM='0b0ac5eab6db6abaec68c9913bcddb31321e5da411c45073d520d9c125e6f7b4';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jdk_x64_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        arm64)          ESUM='1d808f4b558e9de63d8ba3ead21ffc8b9de204894eff3c19d52c1480aa17cc58';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jdk_aarch64_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        armhf)          ESUM='f953d9c38eea3906c04e44bc434c34a503275b19be2c2b2a61939522828ba64e';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jdk_arm_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        ppc64el)          ESUM='63cc39d8a774a913126117b78ae937e14be148784d48ee374e73b9ae100f2226';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jdk_ppc64le_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        riscv64)          ESUM='b94f85e63372c456202a105068b5f0fec50e26618888c0841d9f1ecb8acd29dd';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jdk_riscv64_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        s390x)          ESUM='5eb485f9c907d87aab0523cf8c08a68648ebafe102d0076fed87ce5cf95ee1e2';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jdk_s390x_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip;     find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf;     ldconfig;     java -Xshare:dump; # buildkit
# Wed, 16 Dec 2026 04:07:23 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Wed, 16 Dec 2026 04:07:23 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Wed, 16 Dec 2026 04:07:23 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Wed, 16 Dec 2026 04:07:23 GMT
CMD ["jshell"]
# Wed, 16 Dec 2026 11:12:57 GMT
RUN apt-get update   && apt-get install -y ca-certificates curl git openssh-client --no-install-recommends   && rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 17 Dec 2026 00:44:25 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Thu, 17 Dec 2026 00:44:25 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 00:44:25 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 00:44:25 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Thu, 17 Dec 2026 00:44:25 GMT
ENV MAVEN_HOME=/usr/share/maven
# Thu, 17 Dec 2026 00:44:25 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Thu, 17 Dec 2026 00:44:25 GMT
COPY mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Thu, 17 Dec 2026 00:44:25 GMT
COPY settings-docker.xml /usr/share/maven/ref/ # buildkit
# Thu, 17 Dec 2026 00:44:25 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Thu, 17 Dec 2026 00:44:25 GMT
ARG USER_HOME_DIR=/root
# Thu, 17 Dec 2026 00:44:25 GMT
ENV MAVEN_CONFIG=/root/.m2
# Thu, 17 Dec 2026 00:44:25 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Thu, 17 Dec 2026 00:44:25 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:f70b2dfb8fb4efabcf564cd21a1fcac1661ab65f2513ab91ecbf9c7b59327c97`  
		Last Modified: Mon, 14 Dec 2026 22:16:17 GMT  
		Size: 34.4 MB (34410773 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:01fc53002fc50cb4224b923423069c849332f1778858bb50a0fbddb1c8d7b7c3`  
		Last Modified: Wed, 16 Dec 2026 04:08:30 GMT  
		Size: 24.1 MB (24070389 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b665976763789a18aedff9c52ec2cff8869565b61da938bac71c1e556943b33d`  
		Last Modified: Wed, 16 Dec 2026 04:08:33 GMT  
		Size: 144.9 MB (144900714 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b0fb5e154f5ae9be1850beb8f1df3a79c65cd93b136b761b09646d9481876417`  
		Last Modified: Wed, 16 Dec 2026 04:08:28 GMT  
		Size: 160.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5c01071b0263d7734c46a3c1f501d30a1b8e0d11e35bcd3b60e01f4150e4af88`  
		Last Modified: Wed, 16 Dec 2026 04:08:29 GMT  
		Size: 2.5 KB (2464 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:679a4197372c9801d67b0e698677f0642ebc677d80552e54b7f389be7b6888f7`  
		Last Modified: Wed, 16 Dec 2026 11:14:57 GMT  
		Size: 29.2 MB (29200941 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7acd468b2923eb571d5a48d4a579330a79defb18b2b975d4849ebc7c4666cb0b`  
		Last Modified: Thu, 17 Dec 2026 00:45:37 GMT  
		Size: 9.4 MB (9401271 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9275aee0a4728b5c4d06a412e71ec1155914d5e5f70aaddc72211a53e43b7944`  
		Last Modified: Thu, 17 Dec 2026 00:45:36 GMT  
		Size: 873.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1f3de0f16c58d137d3b030f1ea9908e24bca2581f87a12132aa90a621254f911`  
		Last Modified: Thu, 17 Dec 2026 00:45:37 GMT  
		Size: 360.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:91b4314d0a8d79b208272abf03d4a3f71bd28dce0eaacc271587e7e2b60d7688`  
		Last Modified: Thu, 17 Dec 2026 00:45:37 GMT  
		Size: 153.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-eclipse-temurin-17-noble` - unknown; unknown

```console
$ docker pull maven@sha256:6ad802e282c40bca281a433005849e58502deba99d943dda8f2319b1c0e29a7b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.2 MB (5175254 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:faf8e2792633370c889aebda4291b17a59f67feb1848f84d5b3e3647ceb58ab2`

```dockerfile
```

-	Layers:
	-	`sha256:18f6ee08f1d5834cb74b814542246377896951759d7de20865c9d3695af02cdd`  
		Last Modified: Thu, 17 Dec 2026 00:45:37 GMT  
		Size: 5.2 MB (5150377 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6c4297666693c093cf1918ba19e0fbfb451fc02b30c21632efc8e62b0a17ae47`  
		Last Modified: Thu, 17 Dec 2026 00:45:36 GMT  
		Size: 24.9 KB (24877 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-eclipse-temurin-17-noble` - linux; riscv64

```console
$ docker pull maven@sha256:8d6a7a287a39bf9e04614fc3fe129666d356d7c86d4bf42c6345f29165de8593
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **236.9 MB (236850985 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f62d7d728fa3abe3cf20c1b8447f6cb689b7551b710d4697435485f8291f8de3`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Mon, 23 Nov 2026 11:30:50 GMT
ARG RELEASE
# Mon, 23 Nov 2026 11:30:51 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 11:30:52 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 11:32:07 GMT
ADD file:11a713a9a797cb86ad3a489100570c594d5ae65bd079a39c4262452c2738d5ad in / 
# Mon, 23 Nov 2026 11:32:12 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:29:04 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Fri, 04 Dec 2026 03:29:04 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 04 Dec 2026 03:29:04 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Fri, 04 Dec 2026 03:29:04 GMT
RUN set -eux;     apt-get update;     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends         curl         wget         gnupg         fontconfig         ca-certificates p11-kit         binutils         tzdata         locales     ;     echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen;     locale-gen en_US.UTF-8;     rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 04 Dec 2026 03:29:04 GMT
ENV JAVA_VERSION=jdk-17.0.21.1+2
# Fri, 04 Dec 2026 03:30:00 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64)          ESUM='0b0ac5eab6db6abaec68c9913bcddb31321e5da411c45073d520d9c125e6f7b4';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jdk_x64_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        arm64)          ESUM='1d808f4b558e9de63d8ba3ead21ffc8b9de204894eff3c19d52c1480aa17cc58';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jdk_aarch64_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        armhf)          ESUM='f953d9c38eea3906c04e44bc434c34a503275b19be2c2b2a61939522828ba64e';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jdk_arm_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        ppc64el)          ESUM='63cc39d8a774a913126117b78ae937e14be148784d48ee374e73b9ae100f2226';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jdk_ppc64le_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        riscv64)          ESUM='b94f85e63372c456202a105068b5f0fec50e26618888c0841d9f1ecb8acd29dd';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jdk_riscv64_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        s390x)          ESUM='5eb485f9c907d87aab0523cf8c08a68648ebafe102d0076fed87ce5cf95ee1e2';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jdk_s390x_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip;     find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf;     ldconfig;     java -Xshare:dump; # buildkit
# Fri, 04 Dec 2026 03:30:15 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Fri, 04 Dec 2026 03:30:15 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Fri, 04 Dec 2026 03:30:15 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Fri, 04 Dec 2026 03:30:15 GMT
CMD ["jshell"]
# Sat, 05 Dec 2026 00:21:17 GMT
RUN apt-get update   && apt-get install -y ca-certificates curl git openssh-client --no-install-recommends   && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 05 Dec 2026 00:21:32 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Sat, 05 Dec 2026 00:21:32 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Sat, 05 Dec 2026 00:21:32 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Sat, 05 Dec 2026 00:21:32 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Sat, 05 Dec 2026 00:21:32 GMT
ENV MAVEN_HOME=/usr/share/maven
# Sat, 05 Dec 2026 00:21:32 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Sat, 05 Dec 2026 00:21:32 GMT
COPY mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Sat, 05 Dec 2026 00:21:33 GMT
COPY settings-docker.xml /usr/share/maven/ref/ # buildkit
# Sat, 05 Dec 2026 00:21:33 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Sat, 05 Dec 2026 00:21:33 GMT
ARG USER_HOME_DIR=/root
# Sat, 05 Dec 2026 00:21:33 GMT
ENV MAVEN_CONFIG=/root/.m2
# Sat, 05 Dec 2026 00:21:33 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Sat, 05 Dec 2026 00:21:33 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:450670351b749817ae0d0fc4a71f3efa133c8758ea1c400977f650e624e03b81`  
		Last Modified: Mon, 23 Nov 2026 11:43:57 GMT  
		Size: 31.1 MB (31076243 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2f5f8993f8877e090a174f7886f0a16b19ce5093c35b1c5158e8bb26a21770c6`  
		Last Modified: Fri, 04 Dec 2026 03:34:14 GMT  
		Size: 22.3 MB (22288270 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7f66830e433c8ae98915b2e31bb00399f76ee26d06a25c5921d5f3b299e77ca9`  
		Last Modified: Fri, 04 Dec 2026 03:34:32 GMT  
		Size: 143.1 MB (143101804 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3d596b5b3c40cfbcf9ad6a4f40b439a3a30837b066b2ac79bfdf4db66ba52fe6`  
		Last Modified: Fri, 04 Dec 2026 03:34:08 GMT  
		Size: 160.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cf42a29135923bf335e1693541e23ecde14daa118a069d82ee9ecdfab27d8319`  
		Last Modified: Fri, 04 Dec 2026 03:34:08 GMT  
		Size: 2.5 KB (2465 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:180d51e99fc4b7190dfee4b5aec67a352c86651d2185b1cb66e4537a9a724648`  
		Last Modified: Sat, 05 Dec 2026 00:24:59 GMT  
		Size: 31.0 MB (31029618 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9bf7786f6a9ccb25e7510aa996557acaa836247413add3db0d5a8c3f379397b8`  
		Last Modified: Sat, 05 Dec 2026 00:24:56 GMT  
		Size: 9.4 MB (9351061 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:efd794136762a9db209cf682d1e01c26026305bbe06e376afe60c30cb11c5ade`  
		Last Modified: Sat, 05 Dec 2026 00:24:52 GMT  
		Size: 848.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a8f67250adfdd3b5065f6486fdb7480360d3e4809d0436a446984f1856b5a3ac`  
		Last Modified: Sat, 05 Dec 2026 00:24:52 GMT  
		Size: 361.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:92398e7c0f0cb5e14c36fbfb0b2d9deb0f1ee654aa8ba0f2a9d31312ebff403b`  
		Last Modified: Sat, 05 Dec 2026 00:24:55 GMT  
		Size: 155.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-eclipse-temurin-17-noble` - unknown; unknown

```console
$ docker pull maven@sha256:9a76cbbe5718ef262cbc99489a2a11e0660683c05cea4ba549573804a40e5393
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.1 MB (5149677 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:199020afaadc6ca0cd39e70a2102b25b70f2b5ff91fa2e6de49e09d8c44881c9`

```dockerfile
```

-	Layers:
	-	`sha256:4a16a2819aa3d937bfe9ad2658cea455160eccf1f6822039ac448891626edcd6`  
		Last Modified: Sat, 05 Dec 2026 00:24:54 GMT  
		Size: 5.1 MB (5124800 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:71cd48a6c774f3492a393fbfc4285d904eb59a4714dc478b8be96351405e8352`  
		Last Modified: Sat, 05 Dec 2026 00:24:52 GMT  
		Size: 24.9 KB (24877 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-eclipse-temurin-17-noble` - linux; s390x

```console
$ docker pull maven@sha256:119cca78c917db6b01709b50f70e4c35ce15a87d5be5fd1d718887a1183743ef
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **223.3 MB (223258403 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:56476155f688b87315eed34c80f62dea8283e47341394abace1dbae1ca9e09a6`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Mon, 14 Dec 2026 21:29:07 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:29:07 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:29:07 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:29:09 GMT
ADD file:4198cadc0aa3ea3f6da34cb1919b5e5f3aaf6227c882e1d1e3f2bf15c2072b2c in / 
# Mon, 14 Dec 2026 21:29:09 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 04:02:12 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 16 Dec 2026 04:02:12 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 04:02:12 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Wed, 16 Dec 2026 04:02:12 GMT
RUN set -eux;     apt-get update;     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends         curl         wget         gnupg         fontconfig         ca-certificates p11-kit         binutils         tzdata         locales     ;     echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen;     locale-gen en_US.UTF-8;     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 04:02:12 GMT
ENV JAVA_VERSION=jdk-17.0.21.1+2
# Wed, 16 Dec 2026 04:02:19 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64)          ESUM='0b0ac5eab6db6abaec68c9913bcddb31321e5da411c45073d520d9c125e6f7b4';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jdk_x64_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        arm64)          ESUM='1d808f4b558e9de63d8ba3ead21ffc8b9de204894eff3c19d52c1480aa17cc58';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jdk_aarch64_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        armhf)          ESUM='f953d9c38eea3906c04e44bc434c34a503275b19be2c2b2a61939522828ba64e';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jdk_arm_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        ppc64el)          ESUM='63cc39d8a774a913126117b78ae937e14be148784d48ee374e73b9ae100f2226';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jdk_ppc64le_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        riscv64)          ESUM='b94f85e63372c456202a105068b5f0fec50e26618888c0841d9f1ecb8acd29dd';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jdk_riscv64_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        s390x)          ESUM='5eb485f9c907d87aab0523cf8c08a68648ebafe102d0076fed87ce5cf95ee1e2';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jdk_s390x_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip;     find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf;     ldconfig;     java -Xshare:dump; # buildkit
# Wed, 16 Dec 2026 04:02:21 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Wed, 16 Dec 2026 04:02:21 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Wed, 16 Dec 2026 04:02:21 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Wed, 16 Dec 2026 04:02:21 GMT
CMD ["jshell"]
# Wed, 16 Dec 2026 06:12:44 GMT
RUN apt-get update   && apt-get install -y ca-certificates curl git openssh-client --no-install-recommends   && rm -rf /var/lib/apt/lists/* # buildkit
# Thu, 17 Dec 2026 00:43:46 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Thu, 17 Dec 2026 00:43:46 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 00:43:46 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Thu, 17 Dec 2026 00:43:46 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Thu, 17 Dec 2026 00:43:46 GMT
ENV MAVEN_HOME=/usr/share/maven
# Thu, 17 Dec 2026 00:43:46 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Thu, 17 Dec 2026 00:43:46 GMT
COPY mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Thu, 17 Dec 2026 00:43:46 GMT
COPY settings-docker.xml /usr/share/maven/ref/ # buildkit
# Thu, 17 Dec 2026 00:43:46 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Thu, 17 Dec 2026 00:43:46 GMT
ARG USER_HOME_DIR=/root
# Thu, 17 Dec 2026 00:43:46 GMT
ENV MAVEN_CONFIG=/root/.m2
# Thu, 17 Dec 2026 00:43:46 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Thu, 17 Dec 2026 00:43:46 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:1e5924416e3d6418aa61b94586232b9243ecd0ea7be131e393a40da32712ed66`  
		Last Modified: Mon, 14 Dec 2026 22:16:31 GMT  
		Size: 30.0 MB (29977171 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:59f36f8ce705703c209667044be38c4ec1a074b57e3bb699dbc030bba9485572`  
		Last Modified: Wed, 16 Dec 2026 04:03:19 GMT  
		Size: 22.1 MB (22110670 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2064d5622e34373c91d35ed220e2bcc6f512ef17536e978399a684def6346653`  
		Last Modified: Wed, 16 Dec 2026 04:03:21 GMT  
		Size: 135.4 MB (135422253 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:972bef4ec0e6acb2c9b25c5a412e13b44e5ea36045b6d8e5fbf3941780fa14fc`  
		Last Modified: Wed, 16 Dec 2026 04:03:17 GMT  
		Size: 157.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:65953f20973a860908d0ea21cb210728619f3c9728f2cd2198e29e33aecd6eea`  
		Last Modified: Wed, 16 Dec 2026 04:03:17 GMT  
		Size: 2.5 KB (2464 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aed2028bf78f0c133e5e2ec946e3bde79cdd12679c5d7ae01a912cfd90786876`  
		Last Modified: Wed, 16 Dec 2026 06:13:36 GMT  
		Size: 26.3 MB (26343035 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5825e0bbe1a9879e4b9151ff37788b15a2d6a4d9e85ea9b24ce73d685336f237`  
		Last Modified: Thu, 17 Dec 2026 00:44:36 GMT  
		Size: 9.4 MB (9401266 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5ba09064f71ee64e0fdafd6b10567562ece424028cef2cb3cf41f3496532a3d5`  
		Last Modified: Thu, 17 Dec 2026 00:44:36 GMT  
		Size: 875.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3e53536636900c26d997a1a12e018cb80b4cdb054e6a183daaee1dd71e5b0726`  
		Last Modified: Thu, 17 Dec 2026 00:44:36 GMT  
		Size: 357.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f1aa1a59cac3bcb7d2f3b422f068410f3b27a7c3c8f1c66fda4f7de25beaa3b`  
		Last Modified: Thu, 17 Dec 2026 00:44:36 GMT  
		Size: 155.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-eclipse-temurin-17-noble` - unknown; unknown

```console
$ docker pull maven@sha256:64540f892a9d2f1664776f30d55953df0ad7ad74f0b00f183ce1615e6363174a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.1 MB (5070050 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e9529fb6a2b8e625edda7bdee88d9569b7327e4ea7e72e9b75e6d096f196e039`

```dockerfile
```

-	Layers:
	-	`sha256:6c7aef50c24defbe5bdf8d0d18f269c749480e801434d10e608749e1e98f728f`  
		Last Modified: Thu, 17 Dec 2026 00:44:36 GMT  
		Size: 5.0 MB (5045222 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:be147efd327175617c3ecad82f78be511fec321e960936c682955ed0b6f9b725`  
		Last Modified: Thu, 17 Dec 2026 00:44:36 GMT  
		Size: 24.8 KB (24828 bytes)  
		MIME: application/vnd.in-toto+json
