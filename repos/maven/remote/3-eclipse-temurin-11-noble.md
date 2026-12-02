## `maven:3-eclipse-temurin-11-noble`

```console
$ docker pull maven@sha256:b2594c79b2d3a11576c2928730006a6523f67c27866440ac8f81aaf84d880fa4
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 10
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm variant v7
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown
	-	linux; s390x
	-	unknown; unknown

### `maven:3-eclipse-temurin-11-noble` - linux; amd64

```console
$ docker pull maven@sha256:4b13ad3497c96e6064a07cf588fbdea1098f4855a8b077be28f58cc809778276
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **227.0 MB (227036995 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a0bd0ed868e4654bcc5c404b2f77048e6f3a9fe602f707825719d7cfb4c8e50b`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Mon, 23 Nov 2026 10:52:26 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:52:26 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:52:26 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:52:29 GMT
ADD file:99999b0090aa60eb32b002ac67315dd17be1a25f6e9314695ee8096a19cd8146 in / 
# Mon, 23 Nov 2026 10:52:29 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 05:09:27 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 05:09:27 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 05:09:27 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Wed, 02 Dec 2026 05:09:27 GMT
RUN set -eux;     apt-get update;     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends         curl         wget         gnupg         fontconfig         ca-certificates p11-kit         tzdata         locales     ;     echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen;     locale-gen en_US.UTF-8;     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:09:27 GMT
ENV JAVA_VERSION=jdk-11.0.33.1+1
# Wed, 02 Dec 2026 05:09:35 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64)          ESUM='3119b6dd17543e8e61fd0186f9325414bf2601270bf1edf8a314b9a51c5fb89d';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jdk_x64_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        arm64)          ESUM='275b8e9f4c8892d6cbe1a2009e39124d46f8a22944c9b5722c81edd327947692';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jdk_aarch64_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        armhf)          ESUM='71ef874b6e202c91d16a7deb2da16669bd9d18b02556d433f1b10aa97dd64d8c';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jdk_arm_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        ppc64el)          ESUM='0adca8345bd6113e633282df7cc82bcac5d565317140da1ae4747a7b591644b4';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jdk_ppc64le_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        s390x)          ESUM='ed7c10f3f8e6b7ea6ec8bdb449d8784bbb98e92580204ae976ae86d6ee081cbf';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jdk_s390x_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip;     find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf;     ldconfig;     java -Xshare:dump; # buildkit
# Wed, 02 Dec 2026 05:09:36 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Wed, 02 Dec 2026 05:09:36 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Wed, 02 Dec 2026 05:09:36 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Wed, 02 Dec 2026 05:09:36 GMT
CMD ["jshell"]
# Wed, 02 Dec 2026 08:39:47 GMT
RUN apt-get update   && apt-get install -y ca-certificates curl git openssh-client --no-install-recommends   && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 08:39:47 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 02 Dec 2026 08:39:47 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 08:39:47 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 08:39:47 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 02 Dec 2026 08:39:47 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 02 Dec 2026 08:39:47 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 02 Dec 2026 08:39:47 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 02 Dec 2026 08:39:47 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 02 Dec 2026 08:39:47 GMT
ARG USER_HOME_DIR=/root
# Wed, 02 Dec 2026 08:39:47 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 02 Dec 2026 08:39:47 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 02 Dec 2026 08:39:47 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aa08bf0a5d6923db461ca611121738277dafec7a0a696a8c7150cc8eb429f02b`  
		Last Modified: Wed, 02 Dec 2026 05:09:51 GMT  
		Size: 19.4 MB (19365084 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4d2e5a2e8b50335c6e66dbf40dc5f8e70076742de23e87ee5cee904450ead298`  
		Last Modified: Wed, 02 Dec 2026 05:09:54 GMT  
		Size: 146.0 MB (145960278 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f862fe7aa7b95ef43fbd8c47e1ccad9d47f4648f7fe5ebdd42da3945b377c83f`  
		Last Modified: Wed, 02 Dec 2026 05:09:50 GMT  
		Size: 160.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8e812f2518ffd65ec0f294233674a0fade601739ce9e2e50ef2e14280f23f5a9`  
		Last Modified: Wed, 02 Dec 2026 05:09:50 GMT  
		Size: 2.5 KB (2465 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bbd542d6d5c1845ca0a4f5ebf9c7756c9a553285ce6c6e2fb41d0f4034a139cc`  
		Last Modified: Wed, 02 Dec 2026 08:39:59 GMT  
		Size: 22.6 MB (22562903 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5b89f9aee98b8cfb4593ebf9da77d4690b7a13661bfbb61d80f34e687e5c42ce`  
		Last Modified: Wed, 02 Dec 2026 08:39:59 GMT  
		Size: 9.4 MB (9351280 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d08fde2fc42a70ee39ef8d69bc7bbd6c2f2e5df9b349a5166ba1e2a49dbdaf0d`  
		Last Modified: Wed, 02 Dec 2026 08:39:59 GMT  
		Size: 849.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:678012be05381cf84039b7b78fbbeaf222d1a61c7591d53ad3d325ad74a7e359`  
		Last Modified: Wed, 02 Dec 2026 08:39:59 GMT  
		Size: 155.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-eclipse-temurin-11-noble` - unknown; unknown

```console
$ docker pull maven@sha256:c89326b090e1c1b569fd6590d32381fdc619ec3ebb345e4db2c4b729afda167b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.9 MB (4907586 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6b626fb72c5cf360b55c45daff660400f455df18ee0e163c21cfea2105d1d56e`

```dockerfile
```

-	Layers:
	-	`sha256:35098bad688a3c7d5f2af1d65373756f1d85fa34fde2a39990b887a6664c1c96`  
		Last Modified: Wed, 02 Dec 2026 08:39:59 GMT  
		Size: 4.9 MB (4890248 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b4394ffa52741a2ececf9497432937a5127c1f0b2bb2cd56645d03cb5a2ef195`  
		Last Modified: Wed, 02 Dec 2026 08:39:58 GMT  
		Size: 17.3 KB (17338 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-eclipse-temurin-11-noble` - linux; arm variant v7

```console
$ docker pull maven@sha256:93d5a7283a0553a3c6bc4092ec681ee1c29d890119fbb6aa973759f7b4cd8d68
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **220.1 MB (220100670 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3d6dbfe66e5879bc8270ee5d6b18aa1cf454579c3d952e324feb0a3cc04454fe`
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
# Wed, 02 Dec 2026 05:07:46 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 05:07:46 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 05:07:46 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Wed, 02 Dec 2026 05:07:46 GMT
RUN set -eux;     apt-get update;     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends         curl         wget         gnupg         fontconfig         ca-certificates p11-kit         tzdata         locales     ;     echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen;     locale-gen en_US.UTF-8;     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:07:46 GMT
ENV JAVA_VERSION=jdk-11.0.33.1+1
# Wed, 02 Dec 2026 05:07:54 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64)          ESUM='3119b6dd17543e8e61fd0186f9325414bf2601270bf1edf8a314b9a51c5fb89d';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jdk_x64_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        arm64)          ESUM='275b8e9f4c8892d6cbe1a2009e39124d46f8a22944c9b5722c81edd327947692';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jdk_aarch64_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        armhf)          ESUM='71ef874b6e202c91d16a7deb2da16669bd9d18b02556d433f1b10aa97dd64d8c';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jdk_arm_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        ppc64el)          ESUM='0adca8345bd6113e633282df7cc82bcac5d565317140da1ae4747a7b591644b4';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jdk_ppc64le_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        s390x)          ESUM='ed7c10f3f8e6b7ea6ec8bdb449d8784bbb98e92580204ae976ae86d6ee081cbf';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jdk_s390x_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip;     find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf;     ldconfig;     java -Xshare:dump; # buildkit
# Wed, 02 Dec 2026 05:07:56 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Wed, 02 Dec 2026 05:07:56 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Wed, 02 Dec 2026 05:07:56 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Wed, 02 Dec 2026 05:07:56 GMT
CMD ["jshell"]
# Wed, 02 Dec 2026 09:47:18 GMT
RUN apt-get update   && apt-get install -y ca-certificates curl git openssh-client --no-install-recommends   && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 09:47:18 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 02 Dec 2026 09:47:18 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 09:47:18 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 09:47:18 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 02 Dec 2026 09:47:18 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 02 Dec 2026 09:47:18 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 02 Dec 2026 09:47:18 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 02 Dec 2026 09:47:18 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 02 Dec 2026 09:47:18 GMT
ARG USER_HOME_DIR=/root
# Wed, 02 Dec 2026 09:47:18 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 02 Dec 2026 09:47:18 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 02 Dec 2026 09:47:18 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:a5f4fbdb07cec181614c08c5939ab11cdc41a397e9b6a97bb11b8d6f11b40231`  
		Last Modified: Mon, 23 Nov 2026 11:43:41 GMT  
		Size: 26.9 MB (26926085 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1c542c77067e2f11ac83821919ac02af207b9e5fcde9f65cb174fa97af5ff236`  
		Last Modified: Wed, 02 Dec 2026 05:08:12 GMT  
		Size: 18.1 MB (18071088 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b95fb00a7f2568b07541e0d812b7373c421b9a3d10d64bc4446edd120119d084`  
		Last Modified: Wed, 02 Dec 2026 05:08:15 GMT  
		Size: 138.4 MB (138449542 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dde9bdceda76fde05bd386ad24bb90edab7466670531c0b47eb276f27c114f1e`  
		Last Modified: Wed, 02 Dec 2026 05:08:11 GMT  
		Size: 159.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0a32e659d4afdd224b6bce92f3cdbb2d5afd0787dacdc6bc889e92c7fe38c6ea`  
		Last Modified: Wed, 02 Dec 2026 05:08:07 GMT  
		Size: 2.5 KB (2464 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eedea692d133a5cd10d94cca3e5accf797be5a4e6baeaf1fdcb7d0a818a300ab`  
		Last Modified: Wed, 02 Dec 2026 09:47:30 GMT  
		Size: 27.3 MB (27299047 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:40b601e2c6856078099e9a004b5dbde1d8b1a8b259fc8eb8052e5f5d2af0cc6a`  
		Last Modified: Wed, 02 Dec 2026 09:47:30 GMT  
		Size: 9.4 MB (9351279 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d793617f0ec6684b834382894f8f3c6b25c080b9cd2997eadcb2b210366b641b`  
		Last Modified: Wed, 02 Dec 2026 09:47:29 GMT  
		Size: 852.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b19de92792cf925cc54d9b3db58b409cb3da2c8bfaea86277f26dca15b7c72b7`  
		Last Modified: Wed, 02 Dec 2026 09:47:29 GMT  
		Size: 154.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-eclipse-temurin-11-noble` - unknown; unknown

```console
$ docker pull maven@sha256:e604ceaa883b5de7d7b3d612a376b3eca0bf4aadf8d27f6ee11852a18248c8c5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.9 MB (4907493 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d3571eb673002479caa3aa8846754c634eace4195251e69f0d8907a968d7bd61`

```dockerfile
```

-	Layers:
	-	`sha256:ef9ffa6814deffb489e0537e4f575321ff02916325e696cc0208661defb98388`  
		Last Modified: Wed, 02 Dec 2026 09:47:29 GMT  
		Size: 4.9 MB (4890048 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b2ee5637f6a948ec5646551b101846bbbeca0c61f9a1794e60b5e22f242b8c88`  
		Last Modified: Wed, 02 Dec 2026 09:47:29 GMT  
		Size: 17.4 KB (17445 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-eclipse-temurin-11-noble` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:917ee4342ed033a19af64c6643fa8aff7074f280039b3b4eaaaf448d8e85b810
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **222.9 MB (222853438 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3888f25b3aaf8de8007115a18c3e1fe5bbf09098f3729daa95842d8ab5fda85e`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Mon, 23 Nov 2026 10:53:45 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:53:45 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:53:45 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:53:48 GMT
ADD file:5d9d432b7493eecc31fc5397e52d363328aa43879d40a60f39926d69b387e98a in / 
# Mon, 23 Nov 2026 10:53:48 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 05:09:20 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 05:09:20 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 05:09:20 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Wed, 02 Dec 2026 05:09:20 GMT
RUN set -eux;     apt-get update;     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends         curl         wget         gnupg         fontconfig         ca-certificates p11-kit         tzdata         locales     ;     echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen;     locale-gen en_US.UTF-8;     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:09:20 GMT
ENV JAVA_VERSION=jdk-11.0.33.1+1
# Wed, 02 Dec 2026 05:09:28 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64)          ESUM='3119b6dd17543e8e61fd0186f9325414bf2601270bf1edf8a314b9a51c5fb89d';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jdk_x64_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        arm64)          ESUM='275b8e9f4c8892d6cbe1a2009e39124d46f8a22944c9b5722c81edd327947692';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jdk_aarch64_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        armhf)          ESUM='71ef874b6e202c91d16a7deb2da16669bd9d18b02556d433f1b10aa97dd64d8c';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jdk_arm_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        ppc64el)          ESUM='0adca8345bd6113e633282df7cc82bcac5d565317140da1ae4747a7b591644b4';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jdk_ppc64le_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        s390x)          ESUM='ed7c10f3f8e6b7ea6ec8bdb449d8784bbb98e92580204ae976ae86d6ee081cbf';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jdk_s390x_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip;     find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf;     ldconfig;     java -Xshare:dump; # buildkit
# Wed, 02 Dec 2026 05:09:29 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Wed, 02 Dec 2026 05:09:29 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Wed, 02 Dec 2026 05:09:29 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Wed, 02 Dec 2026 05:09:29 GMT
CMD ["jshell"]
# Wed, 02 Dec 2026 08:45:17 GMT
RUN apt-get update   && apt-get install -y ca-certificates curl git openssh-client --no-install-recommends   && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 08:45:17 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 02 Dec 2026 08:45:17 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 08:45:17 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 08:45:17 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 02 Dec 2026 08:45:17 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 02 Dec 2026 08:45:17 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 02 Dec 2026 08:45:17 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 02 Dec 2026 08:45:17 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 02 Dec 2026 08:45:17 GMT
ARG USER_HOME_DIR=/root
# Wed, 02 Dec 2026 08:45:17 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 02 Dec 2026 08:45:17 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 02 Dec 2026 08:45:17 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:4cd80df08cb20bc30affe4e10c7bc9f4298d8c668c6f5bf56444a8caa3bfc0cc`  
		Last Modified: Mon, 23 Nov 2026 11:43:34 GMT  
		Size: 29.0 MB (28964379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:edf57e09ea74cf358696dc15e213c760aaf63514af045c365ed271604afa336b`  
		Last Modified: Wed, 02 Dec 2026 05:09:47 GMT  
		Size: 19.2 MB (19241150 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6de46af9894f7b09b54d1983bddbb45c51d0a3d8dda9bdd2e25d7599c11c0e69`  
		Last Modified: Wed, 02 Dec 2026 05:09:50 GMT  
		Size: 142.7 MB (142670872 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:96c6c265f150a84ca99195a22646063db3b033b430aa9356e68e4e6a339e4820`  
		Last Modified: Wed, 02 Dec 2026 05:09:46 GMT  
		Size: 158.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bdba6682496ba2425673efe29eac01d67ed9c0caa28f47c5e0271a9180c2bb82`  
		Last Modified: Wed, 02 Dec 2026 05:09:33 GMT  
		Size: 2.5 KB (2463 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6814f9195fad72bc4635a0debb7bcc814a03f102a7d0eba74355713a1f8ee2d4`  
		Last Modified: Wed, 02 Dec 2026 08:45:30 GMT  
		Size: 22.6 MB (22622136 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:545db18c52a27b621042992d4d82991e9f5b628e8a971271595595e60e8e1072`  
		Last Modified: Wed, 02 Dec 2026 08:45:30 GMT  
		Size: 9.4 MB (9351282 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dbb3ec87ba7bcdb91925c9854f4dccd5aa4df78e0552e4f861058605d05621d3`  
		Last Modified: Wed, 02 Dec 2026 08:45:30 GMT  
		Size: 846.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a82103c20f4357add8ea26299ee67a20f7aa190c64902b585db25cd6b678cc07`  
		Last Modified: Wed, 02 Dec 2026 08:45:30 GMT  
		Size: 152.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-eclipse-temurin-11-noble` - unknown; unknown

```console
$ docker pull maven@sha256:f0a450f66055a725f6e2f450312200028a6b7d99a5a46f13f826bd1b4e4e2946
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.9 MB (4914848 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cf8431f96481076804d64f95ffb4566c93ba34d1be3389794fd0a4411ad4948f`

```dockerfile
```

-	Layers:
	-	`sha256:fba26ad77260cba9dda06ce3b233218e656bcefca368b4539b57133e7c6e22c1`  
		Last Modified: Wed, 02 Dec 2026 08:45:30 GMT  
		Size: 4.9 MB (4897377 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:364dad90e1ffb17a1c572820890384156d373791812d41dd4066b97cf5d8a436`  
		Last Modified: Wed, 02 Dec 2026 08:45:30 GMT  
		Size: 17.5 KB (17471 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-eclipse-temurin-11-noble` - linux; ppc64le

```console
$ docker pull maven@sha256:30055a295e743abe937424ddb6fda70d7823526bf481c3b8d22fe9a50dc20c29
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **224.2 MB (224177772 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0e3430744eecfde6a24bc241bc5554223faec57f0c9e2588d3e36e4046105afa`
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
# Wed, 02 Dec 2026 05:07:14 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 05:07:14 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 05:07:14 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Wed, 02 Dec 2026 05:07:14 GMT
RUN set -eux;     apt-get update;     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends         curl         wget         gnupg         fontconfig         ca-certificates p11-kit         tzdata         locales     ;     echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen;     locale-gen en_US.UTF-8;     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:07:14 GMT
ENV JAVA_VERSION=jdk-11.0.33.1+1
# Wed, 02 Dec 2026 05:07:24 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64)          ESUM='3119b6dd17543e8e61fd0186f9325414bf2601270bf1edf8a314b9a51c5fb89d';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jdk_x64_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        arm64)          ESUM='275b8e9f4c8892d6cbe1a2009e39124d46f8a22944c9b5722c81edd327947692';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jdk_aarch64_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        armhf)          ESUM='71ef874b6e202c91d16a7deb2da16669bd9d18b02556d433f1b10aa97dd64d8c';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jdk_arm_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        ppc64el)          ESUM='0adca8345bd6113e633282df7cc82bcac5d565317140da1ae4747a7b591644b4';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jdk_ppc64le_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        s390x)          ESUM='ed7c10f3f8e6b7ea6ec8bdb449d8784bbb98e92580204ae976ae86d6ee081cbf';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jdk_s390x_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip;     find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf;     ldconfig;     java -Xshare:dump; # buildkit
# Wed, 02 Dec 2026 05:07:28 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Wed, 02 Dec 2026 05:07:29 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Wed, 02 Dec 2026 05:07:29 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Wed, 02 Dec 2026 05:07:29 GMT
CMD ["jshell"]
# Wed, 02 Dec 2026 12:28:44 GMT
RUN apt-get update   && apt-get install -y ca-certificates curl git openssh-client --no-install-recommends   && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 12:28:44 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 02 Dec 2026 12:28:44 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 12:28:44 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 12:28:44 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 02 Dec 2026 12:28:44 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 02 Dec 2026 12:28:44 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 02 Dec 2026 12:28:45 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 02 Dec 2026 12:28:45 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 02 Dec 2026 12:28:45 GMT
ARG USER_HOME_DIR=/root
# Wed, 02 Dec 2026 12:28:45 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 02 Dec 2026 12:28:45 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 02 Dec 2026 12:28:45 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:6e570f26e207769606ea78a680e6edcd45ff3ba9a050b8de50890511ab46817a`  
		Last Modified: Mon, 23 Nov 2026 11:43:49 GMT  
		Size: 34.4 MB (34409785 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:67cea2d5e2f875110e73bfcfc81165601a01fc60325cc24fdba86d5cc77a3091`  
		Last Modified: Wed, 02 Dec 2026 05:08:07 GMT  
		Size: 21.5 MB (21466765 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e83a5b3cfa0d1a9f1cc57f8f609cb468d3205610e8a946cbf0b70dd40b2d66a1`  
		Last Modified: Wed, 02 Dec 2026 05:08:10 GMT  
		Size: 132.3 MB (132333745 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fee15b46681b0139b5151d9e8feb77273fdc3533ec1ce98f884a5bb483e3d8ac`  
		Last Modified: Wed, 02 Dec 2026 05:08:06 GMT  
		Size: 159.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1b03b976ae00b68ad598ba9c6be0bcbdb0009207bdcad3c0f6ccb21d6ef26024`  
		Last Modified: Wed, 02 Dec 2026 05:08:06 GMT  
		Size: 2.5 KB (2464 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:54e8b1ae752b587ce2cd4882c4a9c15d3e9352d4ca4695d99f564cb342b0e965`  
		Last Modified: Wed, 02 Dec 2026 12:29:22 GMT  
		Size: 26.6 MB (26612578 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:71c7cdfca61c2fea01abedd0fad46a6161b3aa3b9ec59c82fcd86e1da39b53e0`  
		Last Modified: Wed, 02 Dec 2026 12:29:21 GMT  
		Size: 9.4 MB (9351272 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:62278b22b4a59163b1edecb0edfeb4e77719d180b97e2b2615d56efd0417b715`  
		Last Modified: Wed, 02 Dec 2026 12:29:21 GMT  
		Size: 850.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e4eed9c0518491c0f0e22f1aa15c29d7ebceb95fa6037dfd601edaea70b6439c`  
		Last Modified: Wed, 02 Dec 2026 12:29:21 GMT  
		Size: 154.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-eclipse-temurin-11-noble` - unknown; unknown

```console
$ docker pull maven@sha256:514482cef522df8253f638fde128ca2aa9baad47e851db391e50a0508422ba2b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.9 MB (4910707 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c1907483a244eef65f8dc48decd6b59966d73618390fa84f0829993286158a4d`

```dockerfile
```

-	Layers:
	-	`sha256:46fd23f640276a5408076b8b8949fe37c9472759e64dd9bd0839b5b75a2fedd2`  
		Last Modified: Wed, 02 Dec 2026 12:29:21 GMT  
		Size: 4.9 MB (4893319 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:58144cfa77fecf51b75062e035a4da9df52ae52e06418207efef6cbff8062161`  
		Last Modified: Wed, 02 Dec 2026 12:29:21 GMT  
		Size: 17.4 KB (17388 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-eclipse-temurin-11-noble` - linux; s390x

```console
$ docker pull maven@sha256:f8710bb59500b5b5b9c2a03487024653a35cb67a85f1ca2e54a1eb96812ce5cf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **208.7 MB (208735896 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b6d17df06ce7da26df0a11e4980c8a2b4688473aa7bf58acbf660d4aff95e1f2`
-	Entrypoint: `["\/usr\/local\/bin\/mvn-entrypoint.sh"]`
-	Default Command: `["mvn"]`

```dockerfile
# Mon, 23 Nov 2026 10:51:25 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:51:25 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:51:25 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:51:26 GMT
ADD file:7f7afeaf9dcc91eb4ea279e527398d51b4ca403be49ee34714e4d5b3a2501b8e in / 
# Mon, 23 Nov 2026 10:51:26 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 05:03:31 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 05:03:31 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 05:03:31 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Wed, 02 Dec 2026 05:03:31 GMT
RUN set -eux;     apt-get update;     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends         curl         wget         gnupg         fontconfig         ca-certificates p11-kit         tzdata         locales     ;     echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen;     locale-gen en_US.UTF-8;     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 05:03:31 GMT
ENV JAVA_VERSION=jdk-11.0.33.1+1
# Wed, 02 Dec 2026 05:03:35 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64)          ESUM='3119b6dd17543e8e61fd0186f9325414bf2601270bf1edf8a314b9a51c5fb89d';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jdk_x64_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        arm64)          ESUM='275b8e9f4c8892d6cbe1a2009e39124d46f8a22944c9b5722c81edd327947692';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jdk_aarch64_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        armhf)          ESUM='71ef874b6e202c91d16a7deb2da16669bd9d18b02556d433f1b10aa97dd64d8c';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jdk_arm_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        ppc64el)          ESUM='0adca8345bd6113e633282df7cc82bcac5d565317140da1ae4747a7b591644b4';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jdk_ppc64le_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        s390x)          ESUM='ed7c10f3f8e6b7ea6ec8bdb449d8784bbb98e92580204ae976ae86d6ee081cbf';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jdk_s390x_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip;     find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf;     ldconfig;     java -Xshare:dump; # buildkit
# Wed, 02 Dec 2026 05:03:36 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Wed, 02 Dec 2026 05:03:36 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Wed, 02 Dec 2026 05:03:36 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Wed, 02 Dec 2026 05:03:36 GMT
CMD ["jshell"]
# Wed, 02 Dec 2026 07:48:32 GMT
RUN apt-get update   && apt-get install -y ca-certificates curl git openssh-client --no-install-recommends   && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 02 Dec 2026 07:48:32 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 02 Dec 2026 07:48:32 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 07:48:32 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 02 Dec 2026 07:48:32 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 02 Dec 2026 07:48:32 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 02 Dec 2026 07:48:32 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 02 Dec 2026 07:48:32 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 02 Dec 2026 07:48:32 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 02 Dec 2026 07:48:32 GMT
ARG USER_HOME_DIR=/root
# Wed, 02 Dec 2026 07:48:32 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 02 Dec 2026 07:48:32 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 02 Dec 2026 07:48:32 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:1a4b1bfe97fe99ce992fe834545cb274caa10d85cb337ad66064ba6ea85ea565`  
		Last Modified: Mon, 23 Nov 2026 11:44:04 GMT  
		Size: 30.0 MB (29969368 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2e0b18a0c13fbb8a0b70b824310ae7e9a51dc4d25f6106fdb5f231177de6ca15`  
		Last Modified: Wed, 02 Dec 2026 05:03:56 GMT  
		Size: 19.7 MB (19656297 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4bfd3fac3f1f4f8c38b0135446e260dbcae6d52404b2e29377884a800b2bb861`  
		Last Modified: Wed, 02 Dec 2026 05:03:58 GMT  
		Size: 126.1 MB (126066476 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:33e9e68c373015a18f62c113437556bf108912d64768a9d682eb0ed234f2e488`  
		Last Modified: Wed, 02 Dec 2026 05:03:56 GMT  
		Size: 159.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:33b923560121ec3bf6083aa56f0d80bb0a56c5487379e5e41541f524dd323c7c`  
		Last Modified: Wed, 02 Dec 2026 05:03:56 GMT  
		Size: 2.5 KB (2465 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6aff6895457e047c78e151e2e622133fb16df294ec42c9f31cf46be7f59b3438`  
		Last Modified: Wed, 02 Dec 2026 07:48:50 GMT  
		Size: 23.7 MB (23688866 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:67324b832eed41fe84d36d658335c1a7fbf8dfe7bfdb0165ce7f04df9e1384d2`  
		Last Modified: Wed, 02 Dec 2026 07:48:50 GMT  
		Size: 9.4 MB (9351262 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:69a963833755415f6378298287508cf641d266d9f3e7b4b404e9fce2ff310cec`  
		Last Modified: Wed, 02 Dec 2026 07:48:50 GMT  
		Size: 849.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8b51a7b1f3a270e101ecd49aa73454eea5783f26461d52b4618dfdf1ce827dd1`  
		Last Modified: Wed, 02 Dec 2026 07:48:50 GMT  
		Size: 154.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-eclipse-temurin-11-noble` - unknown; unknown

```console
$ docker pull maven@sha256:e65a42035a8bf6d2c160f49e510dfae7807a4e2749cad9d129fa1c625d7444d1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.9 MB (4903733 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e3569b8adf9c39eaf8f5a7826dd93f2b7a33ef156466216fb72dadad44ce8fa9`

```dockerfile
```

-	Layers:
	-	`sha256:1b3fd3959f353702843763a91a10beba08d2a7774ba053965c66eecc54a0f79d`  
		Last Modified: Wed, 02 Dec 2026 07:48:50 GMT  
		Size: 4.9 MB (4886395 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:00a1562687a77cfff46f17fc200d17eef7ab1f1c7d7c76030bc6f1a77d22f2ad`  
		Last Modified: Wed, 02 Dec 2026 07:48:50 GMT  
		Size: 17.3 KB (17338 bytes)  
		MIME: application/vnd.in-toto+json
