## `maven:3-eclipse-temurin-8-noble`

```console
$ docker pull maven@sha256:5b1d965d3f4b74ee7db5790aa896259081a7c363b429ef43a9e401c2b4e35aac
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 8
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `maven:3-eclipse-temurin-8-noble` - linux; amd64

```console
$ docker pull maven@sha256:9ba5f2e1787e13bc4e719a2d1588c1aec27236e7a9b60f244a47f7d7d654c9ee
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **136.3 MB (136323008 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5517ce1e027bab682945882509563718e1a5ce76f5c4ea66079f69f92250624c`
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
# Wed, 16 Dec 2026 02:31:57 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 16 Dec 2026 02:31:57 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 02:31:57 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Wed, 16 Dec 2026 02:31:57 GMT
RUN set -eux;     apt-get update;     arch="$(dpkg --print-architecture)";     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends         curl         wget         gnupg         fontconfig         ca-certificates p11-kit         tzdata         locales         $(if [ "$arch" = armhf ]; then echo libatomic1; fi)     ;     echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen;     locale-gen en_US.UTF-8;     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:31:57 GMT
ENV JAVA_VERSION=jdk8u514-b01
# Wed, 16 Dec 2026 02:32:00 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64)          ESUM='27eda854481d20806d918b30cdd417c6bed4fd15882e24f3595dc8ae7fb5d095';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_x64_linux_hotspot_8u514b01.tar.gz';          ;;        arm64)          ESUM='41e3284f630ba8d3543e7f7395ae433406bedff926c23ce70a97373aa8930f92';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_aarch64_linux_hotspot_8u514b01.tar.gz';          ;;        armhf)          ESUM='41f8991f2625089500a51f9c78a5e25369fc71de857bb35ebb47767b44c26d4d';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_arm_linux_hotspot_8u514b01.tar.gz';          ;;        ppc64el)          ESUM='75c11f9a1d6dff3748d12f214405883b6271f1fde02e582a0816306a67ba6ff1';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_ppc64le_linux_hotspot_8u514b01.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/src.zip;     find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf;     ldconfig; # buildkit
# Wed, 16 Dec 2026 02:32:01 GMT
RUN set -eux;     echo "Verifying install ...";     echo "javac -version"; javac -version;     echo "java -version"; java -version;     echo "Complete." # buildkit
# Wed, 16 Dec 2026 02:32:01 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:32:01 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Wed, 16 Dec 2026 06:12:51 GMT
RUN apt-get update   && apt-get install -y ca-certificates curl git openssh-client --no-install-recommends   && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 06:12:51 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 16 Dec 2026 06:12:51 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 06:12:51 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 06:12:51 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 16 Dec 2026 06:12:51 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 16 Dec 2026 06:12:51 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 16 Dec 2026 06:12:51 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 16 Dec 2026 06:12:51 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 16 Dec 2026 06:12:51 GMT
ARG USER_HOME_DIR=/root
# Wed, 16 Dec 2026 06:12:51 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 16 Dec 2026 06:12:51 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 16 Dec 2026 06:12:51 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3d609bc098dc5e695aafff80e272ed154205c0cd1dcff6232b689e739d4fb599`  
		Last Modified: Wed, 16 Dec 2026 02:32:44 GMT  
		Size: 17.0 MB (16963408 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:da305d4be44e7b7d9f23c9cd8455525cbdbee0d60c7f83a81bec41fc31f3d82e`  
		Last Modified: Wed, 16 Dec 2026 02:32:45 GMT  
		Size: 55.2 MB (55212661 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f813dbf6c2a10ead00dc5d14c2ddf5665e14427f7a55970a89271d7c6ddf16c`  
		Last Modified: Wed, 16 Dec 2026 02:32:43 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1077dd04ede13cc0acab2abd360378b5852271a1b37f438385adac001ff1e9b3`  
		Last Modified: Wed, 16 Dec 2026 02:32:43 GMT  
		Size: 2.5 KB (2485 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2ba67dd36dca5a0f350bfb723fefd09d9f5bd4dee442eb56c4f48fdaadeff250`  
		Last Modified: Wed, 16 Dec 2026 06:13:53 GMT  
		Size: 25.0 MB (24996225 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6ce0f5daf1f01af4829a44f7c70efafc715409414144f387e4e4f90e4dd8b569`  
		Last Modified: Wed, 16 Dec 2026 06:13:53 GMT  
		Size: 9.4 MB (9351273 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b3b7b79d32946351091caececda3d5f4e41f35aabfeb756b16746cb59aa6768b`  
		Last Modified: Wed, 16 Dec 2026 06:13:52 GMT  
		Size: 850.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0acd63222a36c3efbd7c35a8f1a595ce6b0a4b67ed55d9964284524d22570a52`  
		Last Modified: Wed, 16 Dec 2026 06:13:52 GMT  
		Size: 155.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-eclipse-temurin-8-noble` - unknown; unknown

```console
$ docker pull maven@sha256:8e23eabda5b195b50dc131c0c4e653a2063563c8502478a92f118501f7c5ec8e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.1 MB (5090069 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:471851c5c0c5cd6de2673a388decb53e2be10d2b61bea61eb741fa06a29c55a1`

```dockerfile
```

-	Layers:
	-	`sha256:667d425b5290709ed963825d717c2fa0dab1274c3050851210937abc34f82bdc`  
		Last Modified: Wed, 16 Dec 2026 06:13:52 GMT  
		Size: 5.1 MB (5072755 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:cf0d5b58b3635a2711e3dab39a0db4904be50ff9b49469be612007dc452e64e3`  
		Last Modified: Wed, 16 Dec 2026 06:13:52 GMT  
		Size: 17.3 KB (17314 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-eclipse-temurin-8-noble` - linux; arm variant v7

```console
$ docker pull maven@sha256:19fea235382d44199eae533f84995d56bab1782a7747f5a1173a8c5e6add263e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **132.1 MB (132121686 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e0d4495d1a4a4d0bc227f3e1c3dc6c253becbdca6f6ba0d838c645a7f63b0285`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Mon, 23 Nov 2026 10:53:44 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:53:44 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:53:44 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:53:48 GMT
ADD file:55ff284776ed33939aec579ef2257a7d9c01246a36cdef404d05968a4321b9f9 in / 
# Mon, 23 Nov 2026 10:53:48 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 05:05:10 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 05:05:10 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 05:05:10 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Wed, 02 Dec 2026 05:05:10 GMT
RUN set -eux;     apt-get update;     arch="$(dpkg --print-architecture)";     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends         curl         wget         gnupg         fontconfig         ca-certificates p11-kit         tzdata         locales         $(if [ "$arch" = armhf ]; then echo libatomic1; fi)     ;     echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen;     locale-gen en_US.UTF-8;     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:05:10 GMT
ENV JAVA_VERSION=jdk8u514-b01
# Wed, 02 Dec 2026 05:05:15 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64)          ESUM='27eda854481d20806d918b30cdd417c6bed4fd15882e24f3595dc8ae7fb5d095';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_x64_linux_hotspot_8u514b01.tar.gz';          ;;        arm64)          ESUM='41e3284f630ba8d3543e7f7395ae433406bedff926c23ce70a97373aa8930f92';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_aarch64_linux_hotspot_8u514b01.tar.gz';          ;;        armhf)          ESUM='41f8991f2625089500a51f9c78a5e25369fc71de857bb35ebb47767b44c26d4d';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_arm_linux_hotspot_8u514b01.tar.gz';          ;;        ppc64el)          ESUM='75c11f9a1d6dff3748d12f214405883b6271f1fde02e582a0816306a67ba6ff1';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_ppc64le_linux_hotspot_8u514b01.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/src.zip;     find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf;     ldconfig; # buildkit
# Wed, 02 Dec 2026 05:05:15 GMT
RUN set -eux;     echo "Verifying install ...";     echo "javac -version"; javac -version;     echo "java -version"; java -version;     echo "Complete." # buildkit
# Wed, 02 Dec 2026 05:05:15 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Wed, 02 Dec 2026 05:05:15 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Wed, 02 Dec 2026 09:46:51 GMT
RUN apt-get update   && apt-get install -y ca-certificates curl git openssh-client --no-install-recommends   && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 09:46:51 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 02 Dec 2026 09:46:51 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 09:46:51 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 09:46:51 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 02 Dec 2026 09:46:51 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 02 Dec 2026 09:46:51 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 02 Dec 2026 09:46:51 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 02 Dec 2026 09:46:51 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 02 Dec 2026 09:46:51 GMT
ARG USER_HOME_DIR=/root
# Wed, 02 Dec 2026 09:46:51 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 02 Dec 2026 09:46:51 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 02 Dec 2026 09:46:51 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:a5f4fbdb07cec181614c08c5939ab11cdc41a397e9b6a97bb11b8d6f11b40231`  
		Last Modified: Mon, 23 Nov 2026 11:43:41 GMT  
		Size: 26.9 MB (26926085 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:449d4899ffad5b514b1b7febf004e20e9e69c7e1f6589ba00b30a1028020ea80`  
		Last Modified: Wed, 02 Dec 2026 05:05:27 GMT  
		Size: 18.1 MB (18082570 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:095eec46e1c39f3d253a96d0481160aad2bb569b47ea18b7c82eab0a4123a5c8`  
		Last Modified: Wed, 02 Dec 2026 05:05:28 GMT  
		Size: 50.5 MB (50461489 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4b0cf46c4108ee1bad1e3ba6899a9958f4f24c3546532ebdcd968b62a1ec9110`  
		Last Modified: Wed, 02 Dec 2026 05:05:26 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:18b32338187ffafe0c7c7c6da0bc0dc3ea697b63866b5e0d9d8af07e394f3d1e`  
		Last Modified: Wed, 02 Dec 2026 05:05:26 GMT  
		Size: 2.5 KB (2485 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c2571060fe14f0111810ad0ef2833427b5729cd3d67e3181004c52e60e4427bd`  
		Last Modified: Wed, 02 Dec 2026 09:47:03 GMT  
		Size: 27.3 MB (27296656 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1e682fa40962c9c49605bae66838821821a6875c2d38c83c5222f339383db20d`  
		Last Modified: Wed, 02 Dec 2026 09:47:03 GMT  
		Size: 9.4 MB (9351269 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:843e103ca74e0f2b38a116f675d60d2e286e57b91a014816a4f987724ad933a1`  
		Last Modified: Wed, 02 Dec 2026 09:47:02 GMT  
		Size: 851.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b8d69720dc2b0ccbe739ec27a138c44539e4e772105e4abfaf453b666ed036ae`  
		Last Modified: Wed, 02 Dec 2026 09:47:02 GMT  
		Size: 155.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-eclipse-temurin-8-noble` - unknown; unknown

```console
$ docker pull maven@sha256:936f99047d0fd6393b5142792f6fe67b5199fdbd9d6fcb5617538656a8c65caf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.0 MB (5011235 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a659d18160a68484b6cdd40b9f40c3fa579b8ea9e2139a5a09fff56aa87944ce`

```dockerfile
```

-	Layers:
	-	`sha256:f72967fc7b48db5e25164c5aac4beef3c0cb6a69282cfafcf4574f0c1f243fde`  
		Last Modified: Wed, 02 Dec 2026 09:47:02 GMT  
		Size: 5.0 MB (4993814 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:88c0cf173601346d26e7ee2292deb1dd45f8406d65cb4ab34cb45e2bdaa63baa`  
		Last Modified: Wed, 02 Dec 2026 09:47:02 GMT  
		Size: 17.4 KB (17421 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-eclipse-temurin-8-noble` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:e98fac8a4113a958f4bfa01749bf36baba1b4c9cd19ac8d003cdea51c8b7644c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **134.6 MB (134634999 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c9b638f796d014443d2656498aa5f0ba3b34ab786eca454d52fae749bd8bbb5c`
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
# Wed, 16 Dec 2026 02:32:48 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 16 Dec 2026 02:32:48 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 02:32:48 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Wed, 16 Dec 2026 02:32:48 GMT
RUN set -eux;     apt-get update;     arch="$(dpkg --print-architecture)";     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends         curl         wget         gnupg         fontconfig         ca-certificates p11-kit         tzdata         locales         $(if [ "$arch" = armhf ]; then echo libatomic1; fi)     ;     echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen;     locale-gen en_US.UTF-8;     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:32:48 GMT
ENV JAVA_VERSION=jdk8u514-b01
# Wed, 16 Dec 2026 02:32:52 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64)          ESUM='27eda854481d20806d918b30cdd417c6bed4fd15882e24f3595dc8ae7fb5d095';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_x64_linux_hotspot_8u514b01.tar.gz';          ;;        arm64)          ESUM='41e3284f630ba8d3543e7f7395ae433406bedff926c23ce70a97373aa8930f92';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_aarch64_linux_hotspot_8u514b01.tar.gz';          ;;        armhf)          ESUM='41f8991f2625089500a51f9c78a5e25369fc71de857bb35ebb47767b44c26d4d';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_arm_linux_hotspot_8u514b01.tar.gz';          ;;        ppc64el)          ESUM='75c11f9a1d6dff3748d12f214405883b6271f1fde02e582a0816306a67ba6ff1';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_ppc64le_linux_hotspot_8u514b01.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/src.zip;     find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf;     ldconfig; # buildkit
# Wed, 16 Dec 2026 02:32:52 GMT
RUN set -eux;     echo "Verifying install ...";     echo "javac -version"; javac -version;     echo "java -version"; java -version;     echo "Complete." # buildkit
# Wed, 16 Dec 2026 02:32:52 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:32:52 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Wed, 16 Dec 2026 06:13:18 GMT
RUN apt-get update   && apt-get install -y ca-certificates curl git openssh-client --no-install-recommends   && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 06:13:19 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 16 Dec 2026 06:13:19 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 06:13:19 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 06:13:19 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 16 Dec 2026 06:13:19 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 16 Dec 2026 06:13:19 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 16 Dec 2026 06:13:19 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 16 Dec 2026 06:13:19 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 16 Dec 2026 06:13:19 GMT
ARG USER_HOME_DIR=/root
# Wed, 16 Dec 2026 06:13:19 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 16 Dec 2026 06:13:19 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 16 Dec 2026 06:13:19 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9af9321567ea673a2720259338efe0a7424ff3aaa1f9b118c4ea1ab625261c65`  
		Last Modified: Wed, 16 Dec 2026 02:33:35 GMT  
		Size: 17.0 MB (16978444 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ad5aa0ec799522dcfa17950654543d339934be615af97be513882032dfbf9b65`  
		Last Modified: Wed, 16 Dec 2026 02:33:36 GMT  
		Size: 54.3 MB (54309398 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:58778d2d7a281dd45b9a4a6520d2983b512c3fd3245bbc528082da8bc1c7b9b1`  
		Last Modified: Wed, 16 Dec 2026 02:33:34 GMT  
		Size: 127.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5b4448c9c5e599d2b361ea88b0fab92f24a715ce314c321e24b4ad624c5c0b25`  
		Last Modified: Wed, 16 Dec 2026 02:33:34 GMT  
		Size: 2.5 KB (2485 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4dbdb44d308042cb39b212d5c94df94ab8ca537c940a1594a5e4a3c6e536eb90`  
		Last Modified: Wed, 16 Dec 2026 06:14:04 GMT  
		Size: 25.0 MB (25024552 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:026fced5b0d5b08a9ee8639a65c7857932fd2b679f591ef18390bad495d54cbc`  
		Last Modified: Wed, 16 Dec 2026 06:14:03 GMT  
		Size: 9.4 MB (9351273 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d963604718b038b89cde56416681ec72ba8466a7b582f213a012eecfad97056c`  
		Last Modified: Wed, 16 Dec 2026 06:14:03 GMT  
		Size: 849.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0c535b18acd5577cb6664d715769a56bf91ad9fc6dc15ba0406c9dc0be996185`  
		Last Modified: Wed, 16 Dec 2026 06:14:03 GMT  
		Size: 155.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-eclipse-temurin-8-noble` - unknown; unknown

```console
$ docker pull maven@sha256:d96f48393c52dcc1d3f524a041e3e2ee50293750de233ff65ed4bf6a7005530b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.1 MB (5097413 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fbb9b4b115dfc1e78a639ff3fba9d4e66dfb272ab213fb60eba4c96816514f56`

```dockerfile
```

-	Layers:
	-	`sha256:ac7c66dc95203d7eba1d967c346bd8da7fe5dadbcc88a6630c73212b8949e505`  
		Last Modified: Wed, 16 Dec 2026 06:14:03 GMT  
		Size: 5.1 MB (5079966 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a7ea060cc9a361a47e8685d03f76ab8c52ee87dc1a78787248c5aa915bf5ffb0`  
		Last Modified: Wed, 16 Dec 2026 06:14:03 GMT  
		Size: 17.4 KB (17447 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-eclipse-temurin-8-noble` - linux; ppc64le

```console
$ docker pull maven@sha256:55eaf258eb936300a01d74e0c213ee418bc856ddc57e0f4676510d83f55734e2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **144.6 MB (144555415 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:690aff958a1e9e79502b10c17b51d970cc68fba41c7033da60f02aad33bcd523`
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
# Wed, 02 Dec 2026 05:05:04 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 05:05:04 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 05:05:04 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Wed, 02 Dec 2026 05:05:04 GMT
RUN set -eux;     apt-get update;     arch="$(dpkg --print-architecture)";     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends         curl         wget         gnupg         fontconfig         ca-certificates p11-kit         tzdata         locales         $(if [ "$arch" = armhf ]; then echo libatomic1; fi)     ;     echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen;     locale-gen en_US.UTF-8;     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:05:04 GMT
ENV JAVA_VERSION=jdk8u514-b01
# Wed, 02 Dec 2026 05:05:10 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64)          ESUM='27eda854481d20806d918b30cdd417c6bed4fd15882e24f3595dc8ae7fb5d095';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_x64_linux_hotspot_8u514b01.tar.gz';          ;;        arm64)          ESUM='41e3284f630ba8d3543e7f7395ae433406bedff926c23ce70a97373aa8930f92';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_aarch64_linux_hotspot_8u514b01.tar.gz';          ;;        armhf)          ESUM='41f8991f2625089500a51f9c78a5e25369fc71de857bb35ebb47767b44c26d4d';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_arm_linux_hotspot_8u514b01.tar.gz';          ;;        ppc64el)          ESUM='75c11f9a1d6dff3748d12f214405883b6271f1fde02e582a0816306a67ba6ff1';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_ppc64le_linux_hotspot_8u514b01.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/src.zip;     find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf;     ldconfig; # buildkit
# Wed, 02 Dec 2026 05:05:12 GMT
RUN set -eux;     echo "Verifying install ...";     echo "javac -version"; javac -version;     echo "java -version"; java -version;     echo "Complete." # buildkit
# Wed, 02 Dec 2026 05:05:13 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Wed, 02 Dec 2026 05:05:13 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Wed, 02 Dec 2026 12:18:32 GMT
RUN apt-get update   && apt-get install -y ca-certificates curl git openssh-client --no-install-recommends   && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 12:18:33 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 02 Dec 2026 12:18:33 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 12:18:33 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 12:18:33 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 02 Dec 2026 12:18:33 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 02 Dec 2026 12:18:33 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 02 Dec 2026 12:18:33 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 02 Dec 2026 12:18:33 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 02 Dec 2026 12:18:33 GMT
ARG USER_HOME_DIR=/root
# Wed, 02 Dec 2026 12:18:33 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 02 Dec 2026 12:18:33 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 02 Dec 2026 12:18:33 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:6e570f26e207769606ea78a680e6edcd45ff3ba9a050b8de50890511ab46817a`  
		Last Modified: Mon, 23 Nov 2026 11:43:49 GMT  
		Size: 34.4 MB (34409785 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ac7881e9b8ff1d530847f572f6a18f40c2389f320aabce5a284d92db500d7eb7`  
		Last Modified: Wed, 02 Dec 2026 05:05:43 GMT  
		Size: 21.5 MB (21466762 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:967a06c1e947e006587cdb1afde1bbd9a947aaba1486c1ceb43bd8ff2913ccc7`  
		Last Modified: Wed, 02 Dec 2026 05:05:44 GMT  
		Size: 52.7 MB (52712934 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e46ee414b1195ba56fccf79a8136bead9bd095ec54d03736ccff660beb6ca457`  
		Last Modified: Wed, 02 Dec 2026 05:05:42 GMT  
		Size: 128.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:de64b614c41471ab6293866c777804939c5a65b2c507878ab5b07c2ac28f876a`  
		Last Modified: Wed, 02 Dec 2026 05:05:42 GMT  
		Size: 2.5 KB (2485 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a33a7e8684b7668706df9b061794ed3605b2e7ce1b9c678a61922c032b1915d2`  
		Last Modified: Wed, 02 Dec 2026 12:19:08 GMT  
		Size: 26.6 MB (26611048 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:24b9517f12a8c6f0be2aa1fcc2a79c420bac41134bd47417fec38f386e50aa56`  
		Last Modified: Wed, 02 Dec 2026 12:19:08 GMT  
		Size: 9.4 MB (9351269 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1bd5c35c11adf342fd1507cbf3e93af282a9256043a7ea4a493cb80ac53f4a66`  
		Last Modified: Wed, 02 Dec 2026 12:19:08 GMT  
		Size: 850.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:29885e5ab7ecc2225eefdddca657ebb9c9fc661c9b7bcdc3d4d111ac3c1a899a`  
		Last Modified: Wed, 02 Dec 2026 12:19:08 GMT  
		Size: 154.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-eclipse-temurin-8-noble` - unknown; unknown

```console
$ docker pull maven@sha256:9289bfa3bc8cf7d9a99d4c9bf07f4ef7cceb95ff94d92c9753f2407d92d969d7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.0 MB (5013977 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:04860e088f69a6d383fbc5fdddd0ac766e44e88bf8b6ad2db9487d0305f60b24`

```dockerfile
```

-	Layers:
	-	`sha256:31339ea2d024964e4fc8407b8ce4f07778c31b9cf152baa564eaa1c16f5c6397`  
		Last Modified: Wed, 02 Dec 2026 12:19:08 GMT  
		Size: 5.0 MB (4996613 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a6741027afd636e7fb277b6bdf5c8a32f6e45f9cace5fd09ebc1a46f501ed75b`  
		Last Modified: Wed, 02 Dec 2026 12:19:07 GMT  
		Size: 17.4 KB (17364 bytes)  
		MIME: application/vnd.in-toto+json
