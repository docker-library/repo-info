## `maven:3-eclipse-temurin-25-noble`

```console
$ docker pull maven@sha256:db9554e1ea4a75d085d4bd2b66ea3d637cdf71c964823a1302d18b21bd60a558
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 10
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown
	-	linux; riscv64
	-	unknown; unknown
	-	linux; s390x
	-	unknown; unknown

### `maven:3-eclipse-temurin-25-noble` - linux; amd64

```console
$ docker pull maven@sha256:eedfbb9d383dd217ea95ed0ae713e4db73f2cae92f445996c5ccfbd11b07e711
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **176.3 MB (176316952 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f2db409e0aaee37f562d6505f13dbbe61d4ec3d4b6c10db9aa27f3dd61ffb490`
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
# Wed, 16 Dec 2026 02:34:19 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 16 Dec 2026 02:34:19 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 02:34:19 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Wed, 16 Dec 2026 02:34:19 GMT
RUN set -eux;     apt-get update;     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends         fontconfig         ca-certificates p11-kit         binutils         tzdata         locales     ;     echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen;     locale-gen en_US.UTF-8;     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:34:19 GMT
ENV JAVA_VERSION=jdk-25.0.5.1+2
# Wed, 16 Dec 2026 02:34:33 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64)          ESUM='760f91b22c3efc9bd1b64ff950598231be82928cc807e30691a0e7a2995a62c0';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jdk_x64_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        arm64)          ESUM='c37879e0d08eeb1baa69fcbb7758cd455b7b1c0ceab1e2a136ccb1713c530984';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jdk_aarch64_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        ppc64el)          ESUM='cfffd074eb1fb7a7b38cae9341363c1c35094a5b5f7d49c08b406159dae65872';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jdk_ppc64le_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        riscv64)          ESUM='9da409a595a4ff2ea1159b61a3380b9c3926527a9cecf57220fd621b86150cea';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jdk_riscv64_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        s390x)          ESUM='01da4a2bbc08b3d7afb44de5bb83e2fbd838e06b83aabf3ca0204f916438e339';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jdk_s390x_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     savedAptMark="$(apt-mark showmanual)";     apt-get update;     apt-get install -y --no-install-recommends wget gnupg;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip;     apt-mark auto '.*' > /dev/null;     apt-mark manual $savedAptMark > /dev/null;     apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false;     rm -rf /var/lib/apt/lists/*;     find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf;     ldconfig;     java -Xshare:dump; # buildkit
# Wed, 16 Dec 2026 02:34:34 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Wed, 16 Dec 2026 02:34:34 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:34:34 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Wed, 16 Dec 2026 02:34:34 GMT
CMD ["jshell"]
# Wed, 16 Dec 2026 05:28:11 GMT
RUN apt-get update   && apt-get install -y ca-certificates curl git openssh-client --no-install-recommends   && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 05:28:11 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 16 Dec 2026 05:28:11 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 05:28:11 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 05:28:11 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 16 Dec 2026 05:28:11 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 16 Dec 2026 05:28:11 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 16 Dec 2026 05:28:11 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 16 Dec 2026 05:28:11 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 16 Dec 2026 05:28:11 GMT
ARG USER_HOME_DIR=/root
# Wed, 16 Dec 2026 05:28:11 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 16 Dec 2026 05:28:11 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 16 Dec 2026 05:28:11 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:23794c9d05017b1ce6a5810285a47bb2517b3ff374619c00e450053a874da88b`  
		Last Modified: Wed, 16 Dec 2026 02:35:24 GMT  
		Size: 17.4 MB (17441504 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:93d559abdb4cb2b73aee6dbe8d3d617c54798efe2cc52d13b433b52dcd49d393`  
		Last Modified: Wed, 16 Dec 2026 02:35:26 GMT  
		Size: 92.7 MB (92737800 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:18bd50d209ae9918abcd7ddac3a12a1e8fd7f1d39f3e9cc21222fe6d07a78b17`  
		Last Modified: Wed, 16 Dec 2026 02:35:24 GMT  
		Size: 2.5 KB (2465 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0e8cb80407334fc5d2a61a132b67230e67bc7057926eefbd7099edba99793b7f`  
		Last Modified: Wed, 16 Dec 2026 05:28:52 GMT  
		Size: 27.0 MB (26987052 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:470a50a668fdba1f50e0fd68427f52fd091ab5e04859f8d181b5cf85e9f4f670`  
		Last Modified: Wed, 16 Dec 2026 05:28:51 GMT  
		Size: 9.4 MB (9351272 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dd2799d2429b2172f2e3035057bfa2cb22bc3480119f34ad56992d98a3d1f65b`  
		Last Modified: Wed, 16 Dec 2026 05:28:50 GMT  
		Size: 848.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:263e420fca20ba58ea0970e3c34da7a5fd6c4436b4e83cf3db055f5766d47709`  
		Last Modified: Wed, 16 Dec 2026 05:28:51 GMT  
		Size: 154.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-eclipse-temurin-25-noble` - unknown; unknown

```console
$ docker pull maven@sha256:c8c709165c51c2eaa0ef89deb7c6f2be6089d3d97ff593765441ca229fab8b7e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.9 MB (4942834 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:348c665c5db6ebcc45769e12e67c6327036be385d9ab2a4906f7b774ade80030`

```dockerfile
```

-	Layers:
	-	`sha256:a704c13e120b0d526a2af6c955b6d39f65c6f04199eef70cd0b5b93bb9ac0ae8`  
		Last Modified: Wed, 16 Dec 2026 05:28:51 GMT  
		Size: 4.9 MB (4925494 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b84351aca0bdd3bbcef04546eddd767a55ddd452c22807db4289021df784c5ff`  
		Last Modified: Wed, 16 Dec 2026 05:28:50 GMT  
		Size: 17.3 KB (17340 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-eclipse-temurin-25-noble` - linux; arm64 variant v8

```console
$ docker pull maven@sha256:60faff6f126158db7a1960f1a264ff16b84aae5e11fa4e542dab6f4c7bfc6f45
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **175.7 MB (175679998 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:838d4df689f90ff548be8db1be23e0ccfa48c3c6b196ff7519cb67f5a3ca15ca`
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
# Wed, 16 Dec 2026 02:35:40 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 16 Dec 2026 02:35:40 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 02:35:40 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Wed, 16 Dec 2026 02:35:40 GMT
RUN set -eux;     apt-get update;     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends         fontconfig         ca-certificates p11-kit         binutils         tzdata         locales     ;     echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen;     locale-gen en_US.UTF-8;     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:35:40 GMT
ENV JAVA_VERSION=jdk-25.0.5.1+2
# Wed, 16 Dec 2026 02:35:58 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64)          ESUM='760f91b22c3efc9bd1b64ff950598231be82928cc807e30691a0e7a2995a62c0';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jdk_x64_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        arm64)          ESUM='c37879e0d08eeb1baa69fcbb7758cd455b7b1c0ceab1e2a136ccb1713c530984';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jdk_aarch64_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        ppc64el)          ESUM='cfffd074eb1fb7a7b38cae9341363c1c35094a5b5f7d49c08b406159dae65872';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jdk_ppc64le_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        riscv64)          ESUM='9da409a595a4ff2ea1159b61a3380b9c3926527a9cecf57220fd621b86150cea';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jdk_riscv64_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        s390x)          ESUM='01da4a2bbc08b3d7afb44de5bb83e2fbd838e06b83aabf3ca0204f916438e339';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jdk_s390x_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     savedAptMark="$(apt-mark showmanual)";     apt-get update;     apt-get install -y --no-install-recommends wget gnupg;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip;     apt-mark auto '.*' > /dev/null;     apt-mark manual $savedAptMark > /dev/null;     apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false;     rm -rf /var/lib/apt/lists/*;     find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf;     ldconfig;     java -Xshare:dump; # buildkit
# Wed, 16 Dec 2026 02:35:59 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Wed, 16 Dec 2026 02:35:59 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:35:59 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Wed, 16 Dec 2026 02:35:59 GMT
CMD ["jshell"]
# Wed, 16 Dec 2026 05:49:22 GMT
RUN apt-get update   && apt-get install -y ca-certificates curl git openssh-client --no-install-recommends   && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 05:49:23 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 16 Dec 2026 05:49:23 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 05:49:23 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 05:49:23 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 16 Dec 2026 05:49:23 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 16 Dec 2026 05:49:23 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 16 Dec 2026 05:49:23 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 16 Dec 2026 05:49:23 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 16 Dec 2026 05:49:23 GMT
ARG USER_HOME_DIR=/root
# Wed, 16 Dec 2026 05:49:23 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 16 Dec 2026 05:49:23 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 16 Dec 2026 05:49:23 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cd0680d443d265343afb694eb661c3839b5878748f434001d40865babefbb56a`  
		Last Modified: Wed, 16 Dec 2026 02:36:48 GMT  
		Size: 18.6 MB (18626899 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b56fa15b25a0421cc430c8bb61fe00dc717e9c63676f86710649a59e4ac098a3`  
		Last Modified: Wed, 16 Dec 2026 02:36:50 GMT  
		Size: 91.7 MB (91680582 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a80b8dbbb61e498b423ded1e88081d4449fb60a7503d46d1c5d6f202f30c77a8`  
		Last Modified: Wed, 16 Dec 2026 02:36:47 GMT  
		Size: 2.5 KB (2464 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d1d82efa58afe073f34d46187388f1cd58742c1c0f76954634085001062c7bc2`  
		Last Modified: Wed, 16 Dec 2026 05:50:12 GMT  
		Size: 27.1 MB (27050029 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1c84aed0af6c4df3b62712da717119024f2a0719cfa354b670b906152fb869f0`  
		Last Modified: Wed, 16 Dec 2026 05:50:11 GMT  
		Size: 9.4 MB (9351273 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aff78c7514c57429d5f03ad170b5385801c71d829673e9212de461281c702b29`  
		Last Modified: Wed, 16 Dec 2026 05:50:10 GMT  
		Size: 849.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4307d7a54dc74629925a430c64ca8fe0b5bd36397dd01f6ea0b2057b4064a4a2`  
		Last Modified: Wed, 16 Dec 2026 05:50:11 GMT  
		Size: 154.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-eclipse-temurin-25-noble` - unknown; unknown

```console
$ docker pull maven@sha256:c5eacb152d3d687a88ea7c344514e75e491f297248bf14adfed3d7532777af60
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.1 MB (5080521 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:39ff3e0348b6cbce4854d9580abeb77360c5edc49f281160c4e463976116ffc0`

```dockerfile
```

-	Layers:
	-	`sha256:91870ec825476c2b1ae644708d0627f1aff01062bbf99da9e93915e8a09ec658`  
		Last Modified: Wed, 16 Dec 2026 05:50:11 GMT  
		Size: 5.1 MB (5063048 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:bebd4d71313a883210a145156e9c8e791aca642c95557719742ca9f36e8019c3`  
		Last Modified: Wed, 16 Dec 2026 05:50:10 GMT  
		Size: 17.5 KB (17473 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-eclipse-temurin-25-noble` - linux; ppc64le

```console
$ docker pull maven@sha256:6caae31a40c0972fde5fce8771542a44d91361178f37c8fdeb973f73bc457d0c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **183.0 MB (182959732 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b700b23b554ab2fa289d71a8640e36b5673c474939dcec10b7e6072e1d57b2d6`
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
# Wed, 16 Dec 2026 04:15:05 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 16 Dec 2026 04:15:05 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 04:15:05 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Wed, 16 Dec 2026 04:15:05 GMT
RUN set -eux;     apt-get update;     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends         fontconfig         ca-certificates p11-kit         binutils         tzdata         locales     ;     echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen;     locale-gen en_US.UTF-8;     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 04:15:05 GMT
ENV JAVA_VERSION=jdk-25.0.5.1+2
# Wed, 16 Dec 2026 04:15:43 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64)          ESUM='760f91b22c3efc9bd1b64ff950598231be82928cc807e30691a0e7a2995a62c0';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jdk_x64_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        arm64)          ESUM='c37879e0d08eeb1baa69fcbb7758cd455b7b1c0ceab1e2a136ccb1713c530984';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jdk_aarch64_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        ppc64el)          ESUM='cfffd074eb1fb7a7b38cae9341363c1c35094a5b5f7d49c08b406159dae65872';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jdk_ppc64le_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        riscv64)          ESUM='9da409a595a4ff2ea1159b61a3380b9c3926527a9cecf57220fd621b86150cea';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jdk_riscv64_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        s390x)          ESUM='01da4a2bbc08b3d7afb44de5bb83e2fbd838e06b83aabf3ca0204f916438e339';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jdk_s390x_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     savedAptMark="$(apt-mark showmanual)";     apt-get update;     apt-get install -y --no-install-recommends wget gnupg;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip;     apt-mark auto '.*' > /dev/null;     apt-mark manual $savedAptMark > /dev/null;     apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false;     rm -rf /var/lib/apt/lists/*;     find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf;     ldconfig;     java -Xshare:dump; # buildkit
# Wed, 16 Dec 2026 04:15:46 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Wed, 16 Dec 2026 04:15:48 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Wed, 16 Dec 2026 04:15:48 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Wed, 16 Dec 2026 04:15:48 GMT
CMD ["jshell"]
# Wed, 16 Dec 2026 14:47:27 GMT
RUN apt-get update   && apt-get install -y ca-certificates curl git openssh-client --no-install-recommends   && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 14:47:28 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 16 Dec 2026 14:47:28 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 14:47:28 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 14:47:28 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 16 Dec 2026 14:47:28 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 16 Dec 2026 14:47:28 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 16 Dec 2026 14:47:28 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 16 Dec 2026 14:47:29 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 16 Dec 2026 14:47:29 GMT
ARG USER_HOME_DIR=/root
# Wed, 16 Dec 2026 14:47:29 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 16 Dec 2026 14:47:29 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 16 Dec 2026 14:47:29 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:f70b2dfb8fb4efabcf564cd21a1fcac1661ab65f2513ab91ecbf9c7b59327c97`  
		Last Modified: Mon, 14 Dec 2026 22:16:17 GMT  
		Size: 34.4 MB (34410773 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0fc3f49c968aed288fd554d58b6b37143877e74d9867549a6d5b6d317c9fa308`  
		Last Modified: Wed, 16 Dec 2026 04:17:26 GMT  
		Size: 17.3 MB (17285092 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:85ab92dcc63ff2e529251d3c4c6b4e136256ad2de2be32fbceebe16e330a947f`  
		Last Modified: Wed, 16 Dec 2026 04:17:28 GMT  
		Size: 90.3 MB (90256690 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:def5e98a860b6f2a81156451607112da0e92f0b9a7e1f6bb90dc100d63ec54d9`  
		Last Modified: Wed, 16 Dec 2026 04:17:26 GMT  
		Size: 2.5 KB (2463 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3f994aa170947b6bf7add08100513baa1c2d51dfefac0734e59dd818b53e65ba`  
		Last Modified: Wed, 16 Dec 2026 14:48:50 GMT  
		Size: 31.7 MB (31652405 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9f3e2e5396ad09d2c82ff76d15be5f8e8c8ac52d88f787830a26967b9f6d9dff`  
		Last Modified: Wed, 16 Dec 2026 14:48:49 GMT  
		Size: 9.4 MB (9351273 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:22a4db3977ca0620a91ebd9cbd3ce93c9a07ef6c7bf0f9af65d45a9f721a1c89`  
		Last Modified: Wed, 16 Dec 2026 14:48:48 GMT  
		Size: 850.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:19740acc120f20fcb76ae7f7fa4261a82a3fb84a6d17a20955e9096c5f91cd09`  
		Last Modified: Wed, 16 Dec 2026 14:48:49 GMT  
		Size: 154.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-eclipse-temurin-25-noble` - unknown; unknown

```console
$ docker pull maven@sha256:338f9ffbc60d63a5185087ae405cb8eccff71ca600ba17c7ad97d2070a32495f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.0 MB (4973285 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:60fd62c915fe289de2376e30aac5a031f2bd79b6371e53e1ce47d2c1098be831`

```dockerfile
```

-	Layers:
	-	`sha256:a8746f20f75cef093514b20b11ffc322560bb188ba2308a8684604d5682ba6a8`  
		Last Modified: Wed, 16 Dec 2026 14:48:49 GMT  
		Size: 5.0 MB (4955895 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8d9e894765d4fc82dac11857a7e9f55848d0fda8b2a94996ff73053b052be9ba`  
		Last Modified: Wed, 16 Dec 2026 14:48:48 GMT  
		Size: 17.4 KB (17390 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-eclipse-temurin-25-noble` - linux; riscv64

```console
$ docker pull maven@sha256:25cd77280ac41b224feeb8cd2855b6ae9d663f9b9113c62f242bb647887c9e09
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **180.7 MB (180733876 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b6b6deea3252a62cdbdc79d3098956f5aea9c7858b021e867af4ef9b91692c0d`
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
# Fri, 04 Dec 2026 03:56:10 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Fri, 04 Dec 2026 03:56:10 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 04 Dec 2026 03:56:10 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Fri, 04 Dec 2026 03:56:10 GMT
RUN set -eux;     apt-get update;     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends         fontconfig         ca-certificates p11-kit         binutils         tzdata         locales     ;     echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen;     locale-gen en_US.UTF-8;     rm -rf /var/lib/apt/lists/* # buildkit
# Fri, 04 Dec 2026 03:56:10 GMT
ENV JAVA_VERSION=jdk-25.0.5.1+2
# Fri, 04 Dec 2026 03:58:37 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64)          ESUM='760f91b22c3efc9bd1b64ff950598231be82928cc807e30691a0e7a2995a62c0';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jdk_x64_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        arm64)          ESUM='c37879e0d08eeb1baa69fcbb7758cd455b7b1c0ceab1e2a136ccb1713c530984';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jdk_aarch64_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        ppc64el)          ESUM='cfffd074eb1fb7a7b38cae9341363c1c35094a5b5f7d49c08b406159dae65872';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jdk_ppc64le_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        riscv64)          ESUM='9da409a595a4ff2ea1159b61a3380b9c3926527a9cecf57220fd621b86150cea';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jdk_riscv64_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        s390x)          ESUM='01da4a2bbc08b3d7afb44de5bb83e2fbd838e06b83aabf3ca0204f916438e339';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jdk_s390x_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     savedAptMark="$(apt-mark showmanual)";     apt-get update;     apt-get install -y --no-install-recommends wget gnupg;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip;     apt-mark auto '.*' > /dev/null;     apt-mark manual $savedAptMark > /dev/null;     apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false;     rm -rf /var/lib/apt/lists/*;     find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf;     ldconfig;     java -Xshare:dump; # buildkit
# Fri, 04 Dec 2026 03:58:53 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Fri, 04 Dec 2026 03:58:53 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Fri, 04 Dec 2026 03:58:53 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Fri, 04 Dec 2026 03:58:53 GMT
CMD ["jshell"]
# Sat, 05 Dec 2026 15:28:58 GMT
RUN apt-get update   && apt-get install -y ca-certificates curl git openssh-client --no-install-recommends   && rm -rf /var/lib/apt/lists/* # buildkit
# Sat, 05 Dec 2026 15:28:58 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Sat, 05 Dec 2026 15:28:58 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Sat, 05 Dec 2026 15:28:58 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Sat, 05 Dec 2026 15:28:58 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Sat, 05 Dec 2026 15:28:58 GMT
ENV MAVEN_HOME=/usr/share/maven
# Sat, 05 Dec 2026 15:28:58 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Sat, 05 Dec 2026 15:28:58 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Sat, 05 Dec 2026 15:28:59 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Sat, 05 Dec 2026 15:28:59 GMT
ARG USER_HOME_DIR=/root
# Sat, 05 Dec 2026 15:28:59 GMT
ENV MAVEN_CONFIG=/root/.m2
# Sat, 05 Dec 2026 15:28:59 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Sat, 05 Dec 2026 15:28:59 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:450670351b749817ae0d0fc4a71f3efa133c8758ea1c400977f650e624e03b81`  
		Last Modified: Mon, 23 Nov 2026 11:43:57 GMT  
		Size: 31.1 MB (31076243 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a4ba4af375a60bbc2cf7ddf24c359b216323e690ddf8fc43829fe1e694babd55`  
		Last Modified: Fri, 04 Dec 2026 04:02:29 GMT  
		Size: 16.0 MB (15970272 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dcc2427faf88e97008b5dc44a6ad85b7c41fd064933723596729daf47804bba4`  
		Last Modified: Fri, 04 Dec 2026 04:02:41 GMT  
		Size: 91.2 MB (91170193 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:15997900e9e6cf7ef42e79931b79a379dabe58af9ad8ef8992939a47a1745033`  
		Last Modified: Fri, 04 Dec 2026 04:02:24 GMT  
		Size: 2.5 KB (2463 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:612d8be4f86a0adfc605e13ea101717f4bff917019e2d38e674d66fe45719fe2`  
		Last Modified: Sat, 05 Dec 2026 15:32:18 GMT  
		Size: 33.2 MB (33162398 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:06837dfb7369123887c9a3eab238eb2134ffb228f0f72822924956188033f086`  
		Last Modified: Sat, 05 Dec 2026 15:32:14 GMT  
		Size: 9.4 MB (9351270 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a39f289104c3bbd5b308d482bdcbf5f053a1dae899e009f72ae4fdd5876e2af5`  
		Last Modified: Sat, 05 Dec 2026 15:32:11 GMT  
		Size: 851.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4d97651b3cd09f5940f0256324f3e922e87c65978bb452dd4d98fccd38a895fd`  
		Last Modified: Sat, 05 Dec 2026 15:32:10 GMT  
		Size: 154.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-eclipse-temurin-25-noble` - unknown; unknown

```console
$ docker pull maven@sha256:27d1ba99fed8b30459c22f65ce2a093ee272bc7ac3dd5591dee8e49e1d472fdf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.0 MB (4958675 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f070ecc5456f866776292430aec55bf6b74b0d94582a675c4691709eaca0a664`

```dockerfile
```

-	Layers:
	-	`sha256:f6d1a4ee9085b07bcdf49f71c0b2edc10d403d3aa0b469fd0c7e9376ec28c988`  
		Last Modified: Sat, 05 Dec 2026 15:32:12 GMT  
		Size: 4.9 MB (4941285 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:dc5d9b3e1ddef44564652d2012e42af9172525758b88c16a0f8a84eb0eadb991`  
		Last Modified: Sat, 05 Dec 2026 15:32:10 GMT  
		Size: 17.4 KB (17390 bytes)  
		MIME: application/vnd.in-toto+json

### `maven:3-eclipse-temurin-25-noble` - linux; s390x

```console
$ docker pull maven@sha256:a9055da97b0d2a1107ccbc80ffc571564a9a2be5b1e3482b3d9ffce75b7cf679
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **172.2 MB (172228893 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f076a9ec373fcc4740762369cb63ad21793a8e093f2a9d36b4e76e1af6700714`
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
# Wed, 16 Dec 2026 04:04:58 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 16 Dec 2026 04:04:58 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 04:04:58 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Wed, 16 Dec 2026 04:04:58 GMT
RUN set -eux;     apt-get update;     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends         fontconfig         ca-certificates p11-kit         binutils         tzdata         locales     ;     echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen;     locale-gen en_US.UTF-8;     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 04:04:58 GMT
ENV JAVA_VERSION=jdk-25.0.5.1+2
# Wed, 16 Dec 2026 04:05:10 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64)          ESUM='760f91b22c3efc9bd1b64ff950598231be82928cc807e30691a0e7a2995a62c0';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jdk_x64_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        arm64)          ESUM='c37879e0d08eeb1baa69fcbb7758cd455b7b1c0ceab1e2a136ccb1713c530984';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jdk_aarch64_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        ppc64el)          ESUM='cfffd074eb1fb7a7b38cae9341363c1c35094a5b5f7d49c08b406159dae65872';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jdk_ppc64le_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        riscv64)          ESUM='9da409a595a4ff2ea1159b61a3380b9c3926527a9cecf57220fd621b86150cea';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jdk_riscv64_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        s390x)          ESUM='01da4a2bbc08b3d7afb44de5bb83e2fbd838e06b83aabf3ca0204f916438e339';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jdk_s390x_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     savedAptMark="$(apt-mark showmanual)";     apt-get update;     apt-get install -y --no-install-recommends wget gnupg;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip;     apt-mark auto '.*' > /dev/null;     apt-mark manual $savedAptMark > /dev/null;     apt-get purge -y --auto-remove -o APT::AutoRemove::RecommendsImportant=false;     rm -rf /var/lib/apt/lists/*;     find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf;     ldconfig;     java -Xshare:dump; # buildkit
# Wed, 16 Dec 2026 04:05:11 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Wed, 16 Dec 2026 04:05:11 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Wed, 16 Dec 2026 04:05:11 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Wed, 16 Dec 2026 04:05:11 GMT
CMD ["jshell"]
# Wed, 16 Dec 2026 07:59:04 GMT
RUN apt-get update   && apt-get install -y ca-certificates curl git openssh-client --no-install-recommends   && rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 07:59:04 GMT
LABEL org.opencontainers.image.title=Apache Maven
# Wed, 16 Dec 2026 07:59:04 GMT
LABEL org.opencontainers.image.source=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 07:59:04 GMT
LABEL org.opencontainers.image.url=https://github.com/carlossg/docker-maven
# Wed, 16 Dec 2026 07:59:04 GMT
LABEL org.opencontainers.image.description=Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information.
# Wed, 16 Dec 2026 07:59:04 GMT
ENV MAVEN_HOME=/usr/share/maven
# Wed, 16 Dec 2026 07:59:04 GMT
COPY /usr/share/maven /usr/share/maven # buildkit
# Wed, 16 Dec 2026 07:59:04 GMT
COPY /usr/local/bin/mvn-entrypoint.sh /usr/local/bin/mvn-entrypoint.sh # buildkit
# Wed, 16 Dec 2026 07:59:04 GMT
RUN ln -s ${MAVEN_HOME}/bin/mvn /usr/bin/mvn # buildkit
# Wed, 16 Dec 2026 07:59:04 GMT
ARG USER_HOME_DIR=/root
# Wed, 16 Dec 2026 07:59:04 GMT
ENV MAVEN_CONFIG=/root/.m2
# Wed, 16 Dec 2026 07:59:04 GMT
ENTRYPOINT ["/usr/local/bin/mvn-entrypoint.sh"]
# Wed, 16 Dec 2026 07:59:04 GMT
CMD ["mvn"]
```

-	Layers:
	-	`sha256:1e5924416e3d6418aa61b94586232b9243ecd0ea7be131e393a40da32712ed66`  
		Last Modified: Mon, 14 Dec 2026 22:16:31 GMT  
		Size: 30.0 MB (29977171 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7f6b193cb445e84873e2c2ca706df66c6dc558914923a509b0d6b58fa71e6a25`  
		Last Modified: Wed, 16 Dec 2026 04:06:03 GMT  
		Size: 16.3 MB (16282709 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fb423f71fbea3d312d65e4bab56b2c22cdb23fe6cf1de145609038c1e0fede50`  
		Last Modified: Wed, 16 Dec 2026 04:06:05 GMT  
		Size: 88.2 MB (88194559 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d9829512c64cc618b68939f7ef776b4f4ddbc88e84fbe4cf46a73aba766490b3`  
		Last Modified: Wed, 16 Dec 2026 04:06:03 GMT  
		Size: 2.5 KB (2465 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8363def45c1c3b445d30f9de09ee38ab6c16ade1b9d2d291442f4ba4fc895aca`  
		Last Modified: Wed, 16 Dec 2026 07:59:56 GMT  
		Size: 28.4 MB (28419686 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d55cd3110c4489d6d35ce7577895eeff3b989e9476c02fcedc43486f97dd2b36`  
		Last Modified: Wed, 16 Dec 2026 07:59:56 GMT  
		Size: 9.4 MB (9351268 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f9a6eaf3a1b8303b1621ee363daeb9e21ed66c9c6cdeb888a230cd5f3c9ceb1d`  
		Last Modified: Wed, 16 Dec 2026 07:59:55 GMT  
		Size: 849.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:67082f5b053444676457488f1ead485a959d84abd84adb87db2aa32bfeae9103`  
		Last Modified: Wed, 16 Dec 2026 07:59:55 GMT  
		Size: 154.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `maven:3-eclipse-temurin-25-noble` - unknown; unknown

```console
$ docker pull maven@sha256:848e00573c9b44608b32b219e9c9a5bcd84445610c6124026403030523558e90
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **4.9 MB (4869366 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2208e997ce92918d37a5382acc4b3288fcfc5253c8bf8af4e5be8a57e2934604`

```dockerfile
```

-	Layers:
	-	`sha256:02731fbc1b6f05087b7433f2fce16ec9cd7bbae14dc651bfc3d080d11cd17267`  
		Last Modified: Wed, 16 Dec 2026 07:59:55 GMT  
		Size: 4.9 MB (4852026 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a1d5a137ec8e13a498e315c07222975ba5924bd31ad32113c3921f8575967b68`  
		Last Modified: Wed, 16 Dec 2026 07:59:55 GMT  
		Size: 17.3 KB (17340 bytes)  
		MIME: application/vnd.in-toto+json
