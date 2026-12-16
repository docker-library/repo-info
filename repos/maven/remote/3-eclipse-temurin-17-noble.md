## `maven:3-eclipse-temurin-17-noble`

```console
$ docker pull maven@sha256:dc3597087db90839319dda7fbb1d6bb210ece7671daf60e04815ba109b584254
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
$ docker pull maven@sha256:45d23f2cb1085036682eb26959799dc901c6b6ae7bde0a8b114c9d51bac4b353
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **233.2 MB (233227973 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f9f29e232906a6e03a5e56171a26263cf9c8cb7f00bc26c0a7af9f06d1c35fb8`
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
# Wed, 16 Dec 2026 04:12:59 GMT
RUN apt-get update   && apt-get install -y ca-certificates curl git openssh-client --no-install-recommends   && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 04:13:06 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 16 Dec 2026 04:13:06 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 04:13:06 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 04:13:06 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 16 Dec 2026 04:13:06 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 16 Dec 2026 04:13:06 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 16 Dec 2026 04:13:06 GMT
COPY mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 16 Dec 2026 04:13:06 GMT
COPY settings-docker.xml /usr/share/maven/ref/ # buildkit
# Wed, 16 Dec 2026 04:13:07 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 16 Dec 2026 04:13:07 GMT
ARG USER_HOME_DIR=/root
# Wed, 16 Dec 2026 04:13:07 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 16 Dec 2026 04:13:07 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 16 Dec 2026 04:13:07 GMT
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
	-	`sha256:3ec4809bbd8c4ad242c608a5b06deef49c4e8b25bdfb6dccf8c1d9ec5187a234`  
		Last Modified: Wed, 16 Dec 2026 04:13:50 GMT  
		Size: 25.0 MB (25002897 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:66ee74df9758ebbfc0b8a98ffbfc437362f8d5a41e5ecbe9cfa2eb375be1660c`  
		Last Modified: Wed, 16 Dec 2026 04:13:50 GMT  
		Size: 9.4 MB (9351077 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4bc87e9946329cc54b4bc84bda42289bc00e34d73d71f3065d56d75cc49334e4`  
		Last Modified: Wed, 16 Dec 2026 04:13:49 GMT  
		Size: 847.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:abbb2453b192b2eb961709717fa032f9a3c8d1a02f33f27d125dfa643cd330a7`  
		Last Modified: Wed, 16 Dec 2026 04:13:49 GMT  
		Size: 355.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9714284a13ae15ec11d9da00f7a66ec4bb1ea54327dc5e6ec4f5999912127773`  
		Last Modified: Wed, 16 Dec 2026 04:13:50 GMT  
		Size: 153.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-eclipse-temurin-17-noble` - unknown; unknown

```console
$ docker pull maven@sha256:7c7c1fea783a8fc2e3cfa5c19b40e897cb55ab4569fe375df7878b8c4bb084d4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.1 MB (5127458 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:65c4407f9d49faaed8b093ba835772f2f7e548092dfdb0a6d023f1ad01bd13b9`

```dockerfile
```

-	Layers:
	-	`sha256:e7f5df536b9624544bffa29e4026004405199e4a03593fc88372d2d1f71b3892`  
		Last Modified: Wed, 16 Dec 2026 04:13:49 GMT  
		Size: 5.1 MB (5102629 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:57c6dfbd42295da13e3ceb478a94c8f58b8ad55136c7cac1c684f176b99dc539`  
		Last Modified: Wed, 16 Dec 2026 04:13:49 GMT  
		Size: 24.8 KB (24829 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-eclipse-temurin-17-noble` - linux; arm variant v7

```console
$ docker pull maven@sha256:cabfbac202d83cc19dff38e2219d00db3c9793aaaed93bc13ebfd36045a5f907
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **228.4 MB (228367250 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5a1327f6a733e29fd4834fc7b42ba58ff40a7f530987e6eb61e625584985bb9d`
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
# Wed, 16 Dec 2026 03:38:20 GMT
RUN apt-get update   && apt-get install -y ca-certificates curl git openssh-client --no-install-recommends   && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 03:38:33 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 16 Dec 2026 03:38:33 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 03:38:33 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 03:38:33 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 16 Dec 2026 03:38:33 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 16 Dec 2026 03:38:33 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 16 Dec 2026 03:38:33 GMT
COPY mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 16 Dec 2026 03:38:33 GMT
COPY settings-docker.xml /usr/share/maven/ref/ # buildkit
# Wed, 16 Dec 2026 03:38:33 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 16 Dec 2026 03:38:33 GMT
ARG USER_HOME_DIR=/root
# Wed, 16 Dec 2026 03:38:33 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 16 Dec 2026 03:38:33 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 16 Dec 2026 03:38:33 GMT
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
	-	`sha256:755eee2efe3504a2f59b1474f1c03c7231fc42b3f8ccf373fc4d75182c459d79`  
		Last Modified: Wed, 16 Dec 2026 03:39:19 GMT  
		Size: 27.3 MB (27302016 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:95a1839c1a5d6c8e094ef07f2d4b4296e71e9348ee62194fc5426e5092a6e9f2`  
		Last Modified: Wed, 16 Dec 2026 03:39:18 GMT  
		Size: 9.4 MB (9351068 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:390eff201ad1c94cb80bebc32f3481e809978bd6c302759ea8c0cc2fbf6de3ac`  
		Last Modified: Wed, 16 Dec 2026 03:39:18 GMT  
		Size: 845.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d8dfce4bfdaab71e97780d5e3e1ffa9ee45577ce3790446a857b83a7f35551de`  
		Last Modified: Wed, 16 Dec 2026 03:39:18 GMT  
		Size: 354.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9bc740feca7832dab500a6e5514cd982496282006b7d6b9923ee187b5aed9c2a`  
		Last Modified: Wed, 16 Dec 2026 03:39:19 GMT  
		Size: 154.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-eclipse-temurin-17-noble` - unknown; unknown

```console
$ docker pull maven@sha256:1cef93b4699c7930d52bd486de7cc453ae294f431db75823048b40c720dd1cfd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.1 MB (5064245 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:51f9bef4b29458da309bb3525554b9a671fd18c6b89b4594ae18c43925799552`

```dockerfile
```

-	Layers:
	-	`sha256:4ff838b340199c5d55a2d7fa78cf37eb12a194d25fe0a860fe2b1e7e510eb3c8`  
		Last Modified: Wed, 16 Dec 2026 03:39:18 GMT  
		Size: 5.0 MB (5039279 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:994a72c4f216037d30783d2c6aa5b3ecc4cff1fb918c823d9887317f5bd6560a`  
		Last Modified: Wed, 16 Dec 2026 03:39:17 GMT  
		Size: 25.0 KB (24966 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-eclipse-temurin-17-noble` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:136cef933014707a6bc341945e24bbeac877712c753c9cd5cf42c9d0d601d7c4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **232.5 MB (232514059 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7c406e7d4815229a7945081810341962cb0ea558e19b70c51ad74e6b97af4676`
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
# Wed, 16 Dec 2026 04:43:36 GMT
RUN apt-get update   && apt-get install -y ca-certificates curl git openssh-client --no-install-recommends   && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 04:43:47 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 16 Dec 2026 04:43:47 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 04:43:47 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 04:43:47 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 16 Dec 2026 04:43:47 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 16 Dec 2026 04:43:47 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 16 Dec 2026 04:43:47 GMT
COPY mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 16 Dec 2026 04:43:47 GMT
COPY settings-docker.xml /usr/share/maven/ref/ # buildkit
# Wed, 16 Dec 2026 04:43:47 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 16 Dec 2026 04:43:47 GMT
ARG USER_HOME_DIR=/root
# Wed, 16 Dec 2026 04:43:47 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 16 Dec 2026 04:43:47 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 16 Dec 2026 04:43:47 GMT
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
	-	`sha256:c38b37d78163972a9c5833e2b6494cee370d1914774c3d3ce67554a595fb5d22`  
		Last Modified: Wed, 16 Dec 2026 04:44:33 GMT  
		Size: 25.0 MB (25026483 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:76954fd773c414f7db5b10d0e29c759006e833898278c56d206f8513e60b15eb`  
		Last Modified: Wed, 16 Dec 2026 04:44:32 GMT  
		Size: 9.4 MB (9351057 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d20b0eb892a0c65a2db741faa002d798c62011688660bece4ba3887f00f39d26`  
		Last Modified: Wed, 16 Dec 2026 04:44:32 GMT  
		Size: 847.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4e8c1b9d537512253d9c86035501d8f80d54cbeb3563368e4870a5f8ec691276`  
		Last Modified: Wed, 16 Dec 2026 04:44:32 GMT  
		Size: 359.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0cf0aba68ffe2bcba0019f0d111f9dfc1216aa89d718ebcb343413041c10cbff`  
		Last Modified: Wed, 16 Dec 2026 04:44:33 GMT  
		Size: 154.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-eclipse-temurin-17-noble` - unknown; unknown

```console
$ docker pull maven@sha256:ddff7c797b8aec3557b788d83582fe17d56f04faa1770dcc8bb44384de2ecf79
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.3 MB (5265186 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:313c72dc8bfed5cf234237309ad2456cd07e83687f097d120b838aba8368140f`

```dockerfile
```

-	Layers:
	-	`sha256:555b52c2dd98ab8aea22fcba7296b1615b1bcbc1c7814e1433a3d5417edca744`  
		Last Modified: Wed, 16 Dec 2026 04:44:32 GMT  
		Size: 5.2 MB (5240190 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:17cc7c2903c0d39e7885e467df7a6d81eb1306dbdce0e75b6233752ae0b7d11c`  
		Last Modified: Wed, 16 Dec 2026 04:44:32 GMT  
		Size: 25.0 KB (24996 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-eclipse-temurin-17-noble` - linux; ppc64le

```console
$ docker pull maven@sha256:8cc24e05bf1a664d6414eec6c2fcc73aec336c07f5ff9c99b0ac815cb0ace6c5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **242.0 MB (242034495 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:05b3ac4b2e3f2634eed846d056d278c7b8588702264299a13b02adc5a55f4860`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Mon, 23 Nov 2026 10:51:47 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:51:47 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:51:47 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:51:50 GMT
ADD file:919222065eeb9f17fc6f294aa5c8def031d5da8933592cf8349e405ab619f174 in / 
# Mon, 23 Nov 2026 10:51:51 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 05:10:13 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 05:10:13 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 05:10:13 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Wed, 02 Dec 2026 05:10:13 GMT
RUN set -eux;     apt-get update;     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends         curl         wget         gnupg         fontconfig         ca-certificates p11-kit         binutils         tzdata         locales     ;     echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen;     locale-gen en_US.UTF-8;     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:10:13 GMT
ENV JAVA_VERSION=jdk-17.0.21.1+2
# Wed, 02 Dec 2026 05:10:25 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64)          ESUM='0b0ac5eab6db6abaec68c9913bcddb31321e5da411c45073d520d9c125e6f7b4';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jdk_x64_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        arm64)          ESUM='1d808f4b558e9de63d8ba3ead21ffc8b9de204894eff3c19d52c1480aa17cc58';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jdk_aarch64_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        armhf)          ESUM='f953d9c38eea3906c04e44bc434c34a503275b19be2c2b2a61939522828ba64e';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jdk_arm_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        ppc64el)          ESUM='63cc39d8a774a913126117b78ae937e14be148784d48ee374e73b9ae100f2226';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jdk_ppc64le_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        riscv64)          ESUM='b94f85e63372c456202a105068b5f0fec50e26618888c0841d9f1ecb8acd29dd';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jdk_riscv64_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        s390x)          ESUM='5eb485f9c907d87aab0523cf8c08a68648ebafe102d0076fed87ce5cf95ee1e2';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jdk_s390x_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip;     find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf;     ldconfig;     java -Xshare:dump; # buildkit
# Wed, 02 Dec 2026 05:10:28 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Wed, 02 Dec 2026 05:10:29 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Wed, 02 Dec 2026 05:10:29 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Wed, 02 Dec 2026 05:10:29 GMT
CMD ["jshell"]
# Wed, 02 Dec 2026 08:38:54 GMT
RUN apt-get update   && apt-get install -y ca-certificates curl git openssh-client --no-install-recommends   && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 08:39:01 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 02 Dec 2026 08:39:01 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 08:39:01 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 08:39:01 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 02 Dec 2026 08:39:01 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 02 Dec 2026 08:39:01 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 02 Dec 2026 08:39:02 GMT
COPY mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 02 Dec 2026 08:39:02 GMT
COPY settings-docker.xml /usr/share/maven/ref/ # buildkit
# Wed, 02 Dec 2026 08:39:03 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 02 Dec 2026 08:39:03 GMT
ARG USER_HOME_DIR=/root
# Wed, 02 Dec 2026 08:39:03 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 02 Dec 2026 08:39:03 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 02 Dec 2026 08:39:03 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:6e570f26e207769606ea78a680e6edcd45ff3ba9a050b8de50890511ab46817a`  
		Last Modified: Mon, 23 Nov 2026 11:43:49 GMT  
		Size: 34.4 MB (34409785 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f06ce738b3af0d02ebe79a51407ff31e74a138fc8ff266287d5607530705c5dc`  
		Last Modified: Wed, 02 Dec 2026 05:11:12 GMT  
		Size: 26.8 MB (26752512 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0645d9fbbc91b80e97eee77a6d5d1f0adf933aa759552df82acfe3cdd1f1da82`  
		Last Modified: Wed, 02 Dec 2026 05:11:14 GMT  
		Size: 144.9 MB (144900571 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0c317dcd13c88753529b564e87959d3cd7260d0a0b0e559b3026c58dac5286f2`  
		Last Modified: Wed, 02 Dec 2026 05:11:10 GMT  
		Size: 159.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:661c9457180e43d432de3f911067bc1b068ee3cecf1ba758765de44396b463d0`  
		Last Modified: Wed, 02 Dec 2026 05:11:11 GMT  
		Size: 2.5 KB (2465 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d39c7ae85ec5e293bbb308b46a11124e9432d46a0b1739819d7188f83017b153`  
		Last Modified: Wed, 02 Dec 2026 08:39:30 GMT  
		Size: 26.6 MB (26616581 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:522e82cfd15fe5e1ea06772de273f5cb78621dd53fb9c538bdb372f704c98ae5`  
		Last Modified: Wed, 02 Dec 2026 08:39:30 GMT  
		Size: 9.4 MB (9351062 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:491f5e4253cc1a2b5028af1c27142d203303243e69eab28d8df167fda4c5b2fd`  
		Last Modified: Wed, 02 Dec 2026 08:39:29 GMT  
		Size: 845.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b7b2b18eda3ea18404bf0b243e5420376033ec8e9028b16a0f027e28270de987`  
		Last Modified: Wed, 02 Dec 2026 08:39:29 GMT  
		Size: 361.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5c27422ea30751c33583904c1a1c840e4e8b634ced599a5ff10f6a61ec644acd`  
		Last Modified: Wed, 02 Dec 2026 08:39:30 GMT  
		Size: 154.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-eclipse-temurin-17-noble` - unknown; unknown

```console
$ docker pull maven@sha256:c551921d3f0fd181846a9aa4e10e42a9ad6dd6f5c0b70a817b3f493f7010a7ae
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.1 MB (5097285 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2b988172083111ae67b9b476cebac9dc86c873838fd0491e0eba7ae5de8d2e7b`

```dockerfile
```

-	Layers:
	-	`sha256:ffcc20b4cbd9102b24b4598454f95766cf38d129a7aa5067f4c4814a84c07a2e`  
		Last Modified: Wed, 02 Dec 2026 08:39:29 GMT  
		Size: 5.1 MB (5072408 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:53a4c4433e06b5ecbce8ede45815a806bb8ddbaf2a332c8c9bee6ff173ebca4b`  
		Last Modified: Wed, 02 Dec 2026 08:39:29 GMT  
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
$ docker pull maven@sha256:88659951421837420521fa2d3f5c9b887657c39eeccb8a6953c10c166eb9f9f1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **223.2 MB (223208167 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a365537a6e43e901c4ef87302a07499c218d6b79893303c10a4525fa6f20ab0e`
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
# Wed, 16 Dec 2026 06:12:48 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 16 Dec 2026 06:12:48 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 06:12:48 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 06:12:48 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 16 Dec 2026 06:12:48 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 16 Dec 2026 06:12:48 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 16 Dec 2026 06:12:49 GMT
COPY mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 16 Dec 2026 06:12:49 GMT
COPY settings-docker.xml /usr/share/maven/ref/ # buildkit
# Wed, 16 Dec 2026 06:12:49 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 16 Dec 2026 06:12:49 GMT
ARG USER_HOME_DIR=/root
# Wed, 16 Dec 2026 06:12:49 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 16 Dec 2026 06:12:49 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 16 Dec 2026 06:12:49 GMT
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
	-	`sha256:6a2d97f456761f0bdebf2055d09e216a64b0da524eee957897fe418607a89d00`  
		Last Modified: Wed, 16 Dec 2026 06:13:35 GMT  
		Size: 9.4 MB (9351058 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:91457484b588a03de498377455df27a0431a5b82d1b8dfb9ad418805c2a2c984`  
		Last Modified: Wed, 16 Dec 2026 06:13:35 GMT  
		Size: 847.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4c40824acbc1cde167cc39b5a3aa04a138720f1d1c872e38ec321979bd9e20c4`  
		Last Modified: Wed, 16 Dec 2026 06:13:35 GMT  
		Size: 358.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a2b37901d814d83043a7b071cc8582842d3e47f8e0ef2bec27f8ba4bb2dee839`  
		Last Modified: Wed, 16 Dec 2026 06:13:36 GMT  
		Size: 154.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-eclipse-temurin-17-noble` - unknown; unknown

```console
$ docker pull maven@sha256:9dc8a24431938326ce9ab0ae0e02e75d18bfadffd34192360354ec1f8342fb2d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.1 MB (5070039 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c829505102ac915a495ff4970e26e72f626a6c5635a3ac9153492846c49f666b`

```dockerfile
```

-	Layers:
	-	`sha256:0a11aac08b9a0273d9ccd5c91b75a68ab22ea94cde29951b041ba6c585a514e5`  
		Last Modified: Wed, 16 Dec 2026 06:13:35 GMT  
		Size: 5.0 MB (5045210 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b6dd0b0dc7e01d2c5cd45df6a3e603ce968c57c415f1327188cae6980ba24bfd`  
		Last Modified: Wed, 16 Dec 2026 06:13:35 GMT  
		Size: 24.8 KB (24829 bytes)  
		MIME: application/vnd.in-toto+json
