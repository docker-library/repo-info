## `gradle:9-jdk21-ubi9`

```console
$ docker pull gradle@sha256:9cf3e91644c0cecfb9557551cf5f0ee879319bce696aae3d8cf70a291f851936
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 8
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown
	-	linux; s390x
	-	unknown; unknown

### `gradle:9-jdk21-ubi9` - linux; amd64

```console
$ docker pull gradle@sha256:13a32ee14ce0b197607d9bb1d986ab02418f8482d8aa7c25756662aa1d63940f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **403.0 MB (402960523 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f10d4413da6e1890bbd3905b6c9336cc16a318d8a88533c4c7f6506ab3c8f66c`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`
-	Default Command: `["gradle"]`

```dockerfile
# Tue, 08 Dec 2026 18:13:56 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Tue, 08 Dec 2026 18:13:56 GMT
LABEL maintainer="Red Hat, Inc."
# Tue, 08 Dec 2026 18:13:56 GMT
LABEL vendor="Red Hat, Inc."
# Tue, 08 Dec 2026 18:13:56 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Tue, 08 Dec 2026 18:13:56 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Tue, 08 Dec 2026 18:13:56 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Tue, 08 Dec 2026 18:13:56 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Tue, 08 Dec 2026 18:13:56 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 08 Dec 2026 18:13:56 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 08 Dec 2026 18:13:56 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Tue, 08 Dec 2026 18:13:56 GMT
LABEL io.openshift.expose-services=""
# Tue, 08 Dec 2026 18:13:56 GMT
LABEL io.openshift.tags="minimal rhel9"
# Tue, 08 Dec 2026 18:13:56 GMT
ENV container oci
# Tue, 08 Dec 2026 18:13:57 GMT
COPY dir:5cb7687a39a4f280dc8c2ce6e026908ea98f028aa988955d5b8b49ed31713e4f in /      
# Tue, 08 Dec 2026 18:13:57 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Tue, 08 Dec 2026 18:13:57 GMT
CMD ["/bin/bash"]
# Tue, 08 Dec 2026 18:13:57 GMT
COPY dir:e8556e37fc751555767850371b7d5a229a33b5338ba6772606aeab0f9b5cbb29 in /usr/share/buildinfo/      
# Tue, 08 Dec 2026 18:13:58 GMT
COPY dir:e8556e37fc751555767850371b7d5a229a33b5338ba6772606aeab0f9b5cbb29 in /root/buildinfo/      
# Tue, 08 Dec 2026 18:13:58 GMT
LABEL "org.opencontainers.image.created"="2026-12-08T18:13:27Z" "org.opencontainers.image.revision"="6f4310aebea6f3ccf292e42477c9e360cadb64b4" "build-date"="2026-12-08T18:13:27Z" "architecture"="x86_64" "vcs-ref"="6f4310aebea6f3ccf292e42477c9e360cadb64b4" "vcs-type"="git" "release"="1796753429"org.opencontainers.image.created=2026-12-08T18:13:27Z,org.opencontainers.image.revision=6f4310aebea6f3ccf292e42477c9e360cadb64b4
# Thu, 10 Dec 2026 00:25:36 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Thu, 10 Dec 2026 00:25:36 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Thu, 10 Dec 2026 00:25:36 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Thu, 10 Dec 2026 00:25:36 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en     ;     microdnf clean all # buildkit
# Thu, 10 Dec 2026 00:25:36 GMT
ENV JAVA_VERSION=jdk-21.0.13.1+2
# Thu, 10 Dec 2026 00:26:04 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='8c72816a6b308842d5ed1f13e5826b69c567da4784f7238d7e800efa71fe54b1';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_aarch64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        ppc64le)          ESUM='4d3d75690785cf593002446005427bb3c61de163f2469343572cdcb0d258ed62';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_ppc64le_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        s390x)          ESUM='cb4cc8f52538c9a0e2bccdab5ea5e7cb1b14c1731e752f1f764ccc376fcb2225';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_s390x_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        x86_64)          ESUM='bb8a93f9ae6e7a693b2b721e85dbeff26ae1a77447985a8d7afcdd9c7cf6222e';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_x64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip; # buildkit
# Thu, 10 Dec 2026 00:26:05 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Thu, 10 Dec 2026 00:26:05 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Thu, 10 Dec 2026 00:26:05 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Thu, 10 Dec 2026 00:26:05 GMT
CMD ["jshell"]
# Thu, 10 Dec 2026 19:21:46 GMT
CMD ["gradle"]
# Thu, 10 Dec 2026 19:21:46 GMT
ENV GRADLE_HOME=/opt/gradle
# Thu, 10 Dec 2026 19:21:46 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 101 gradle     && useradd --system --gid gradle --uid 101 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Thu, 10 Dec 2026 19:21:46 GMT
VOLUME [/home/gradle/.gradle]
# Thu, 10 Dec 2026 19:21:46 GMT
WORKDIR /home/gradle
# Thu, 10 Dec 2026 19:21:52 GMT
RUN set -o errexit -o nounset     && microdnf install -y         make         curl-minimal         wget         tar                 findutils                 unzip         which                 git         git-lfs         subversion     && microdnf clean all         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which svn # buildkit
# Thu, 10 Dec 2026 19:21:52 GMT
ENV GRADLE_VERSION=9.9.4
# Thu, 10 Dec 2026 19:21:52 GMT
ARG GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
# Thu, 10 Dec 2026 19:21:54 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Thu, 10 Dec 2026 19:21:54 GMT
USER gradle
# Thu, 10 Dec 2026 19:21:55 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Thu, 10 Dec 2026 19:21:55 GMT
USER root
```

-	Layers:
	-	`sha256:ebee5880e3eb43ee6b4a396e31b35497ee9a5c1e459700e364367e59580cc002`  
		Last Modified: Tue, 08 Dec 2026 19:57:07 GMT  
		Size: 40.6 MB (40649531 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:25442e96e0bfefb25c8637b8e4d80c07bc1b949fc6b84e4a9284faf4e57fd6b2`  
		Last Modified: Thu, 10 Dec 2026 00:25:51 GMT  
		Size: 30.9 MB (30885878 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:df7db5df29af7a7fd589106a701d5882c6ae421609422cab08631707fdad9ac1`  
		Last Modified: Thu, 10 Dec 2026 00:26:24 GMT  
		Size: 158.4 MB (158446989 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4c7edc60993a889201dad75c70f1904d3846fd073f3f2e7670aa57c80a042cf9`  
		Last Modified: Thu, 10 Dec 2026 00:26:21 GMT  
		Size: 129.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:54523e75fe2b0ea5296ffb7b6711fdbf4cf5e780f62b0b66a2061ecd35d16588`  
		Last Modified: Thu, 10 Dec 2026 00:26:21 GMT  
		Size: 2.5 KB (2471 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c173eb7dcfbc3dc10de6e1ef4d711589f1e8d8f1de0a0265f57ff0cd9b07ee49`  
		Last Modified: Thu, 10 Dec 2026 19:22:12 GMT  
		Size: 1.7 KB (1715 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:efa0205e00c151c3e4a860937c0138e2303af676c8fcc230d146055323c964d2`  
		Last Modified: Thu, 10 Dec 2026 19:22:13 GMT  
		Size: 38.0 MB (37976843 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:451b06fa2c754c4b0018b6db5b10ffd4d1092f1643d03ccb1dff3ab76ca48024`  
		Last Modified: Thu, 10 Dec 2026 19:22:16 GMT  
		Size: 135.0 MB (134971315 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9a21eaa4896a497375828d8980dd2600e920816a7ab71c247b34a4a065576e5b`  
		Last Modified: Thu, 10 Dec 2026 19:22:12 GMT  
		Size: 25.6 KB (25620 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk21-ubi9` - unknown; unknown

```console
$ docker pull gradle@sha256:4090b8468d3aa4337c3671aa12fdc2e10cd78f7825096cfa3b856447a99e5b10
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.5 MB (5454928 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7342e684ac9980fa95e2889e75961539ed6ca2e07ed0c42954d722eafeed9f26`

```dockerfile
```

-	Layers:
	-	`sha256:1b5f9e44429595a8d4aa2c1ffcb338e512134c85b471c1b1b19f61d26bcb825d`  
		Last Modified: Thu, 10 Dec 2026 19:22:12 GMT  
		Size: 5.4 MB (5431430 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3b19daa451af99914ca937563fa5441ccb32989004a3157db1113dcd6ee3615e`  
		Last Modified: Thu, 10 Dec 2026 19:22:12 GMT  
		Size: 23.5 KB (23498 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:9-jdk21-ubi9` - linux; arm64 variant v8

```console
$ docker pull gradle@sha256:53f1b7c12573f0c66cdc3b9cb2e4f86284461fc8d3304302e41dab6091e1790d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **398.5 MB (398474139 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:99bdb81187d709db90b55d3dfbebdf328e3aad02f194779856c4a55c6a54ff92`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`
-	Default Command: `["gradle"]`

```dockerfile
# Tue, 08 Dec 2026 18:14:39 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Tue, 08 Dec 2026 18:14:39 GMT
LABEL maintainer="Red Hat, Inc."
# Tue, 08 Dec 2026 18:14:39 GMT
LABEL vendor="Red Hat, Inc."
# Tue, 08 Dec 2026 18:14:39 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Tue, 08 Dec 2026 18:14:39 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Tue, 08 Dec 2026 18:14:39 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Tue, 08 Dec 2026 18:14:39 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Tue, 08 Dec 2026 18:14:39 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 08 Dec 2026 18:14:39 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 08 Dec 2026 18:14:39 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Tue, 08 Dec 2026 18:14:40 GMT
LABEL io.openshift.expose-services=""
# Tue, 08 Dec 2026 18:14:40 GMT
LABEL io.openshift.tags="minimal rhel9"
# Tue, 08 Dec 2026 18:14:40 GMT
ENV container oci
# Tue, 08 Dec 2026 18:14:41 GMT
COPY dir:f5a3aae24c08550af393737d50e96520b856fa6947ae3d98a53ff3eddbb6169e in /      
# Tue, 08 Dec 2026 18:14:41 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Tue, 08 Dec 2026 18:14:41 GMT
CMD ["/bin/bash"]
# Tue, 08 Dec 2026 18:14:42 GMT
COPY dir:2fd6a352a06823187ddc14eac0567f58ce89939d19fd606a6e3313dfb3a52a86 in /usr/share/buildinfo/      
# Tue, 08 Dec 2026 18:14:42 GMT
COPY dir:2fd6a352a06823187ddc14eac0567f58ce89939d19fd606a6e3313dfb3a52a86 in /root/buildinfo/      
# Tue, 08 Dec 2026 18:14:42 GMT
LABEL "org.opencontainers.image.created"="2026-12-08T18:14:06Z" "org.opencontainers.image.revision"="6f4310aebea6f3ccf292e42477c9e360cadb64b4" "build-date"="2026-12-08T18:14:06Z" "architecture"="aarch64" "vcs-ref"="6f4310aebea6f3ccf292e42477c9e360cadb64b4" "vcs-type"="git" "release"="1796753429"org.opencontainers.image.created=2026-12-08T18:14:06Z,org.opencontainers.image.revision=6f4310aebea6f3ccf292e42477c9e360cadb64b4
# Thu, 10 Dec 2026 00:25:37 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Thu, 10 Dec 2026 00:25:37 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Thu, 10 Dec 2026 00:25:37 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Thu, 10 Dec 2026 00:25:37 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en     ;     microdnf clean all # buildkit
# Thu, 10 Dec 2026 00:25:37 GMT
ENV JAVA_VERSION=jdk-21.0.13.1+2
# Thu, 10 Dec 2026 00:25:47 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='8c72816a6b308842d5ed1f13e5826b69c567da4784f7238d7e800efa71fe54b1';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_aarch64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        ppc64le)          ESUM='4d3d75690785cf593002446005427bb3c61de163f2469343572cdcb0d258ed62';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_ppc64le_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        s390x)          ESUM='cb4cc8f52538c9a0e2bccdab5ea5e7cb1b14c1731e752f1f764ccc376fcb2225';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_s390x_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        x86_64)          ESUM='bb8a93f9ae6e7a693b2b721e85dbeff26ae1a77447985a8d7afcdd9c7cf6222e';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_x64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip; # buildkit
# Thu, 10 Dec 2026 00:25:48 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Thu, 10 Dec 2026 00:25:48 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Thu, 10 Dec 2026 00:25:48 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Thu, 10 Dec 2026 00:25:48 GMT
CMD ["jshell"]
# Thu, 10 Dec 2026 20:11:59 GMT
CMD ["gradle"]
# Thu, 10 Dec 2026 20:11:59 GMT
ENV GRADLE_HOME=/opt/gradle
# Thu, 10 Dec 2026 20:11:59 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 101 gradle     && useradd --system --gid gradle --uid 101 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Thu, 10 Dec 2026 20:11:59 GMT
VOLUME [/home/gradle/.gradle]
# Thu, 10 Dec 2026 20:12:00 GMT
WORKDIR /home/gradle
# Thu, 10 Dec 2026 20:12:06 GMT
RUN set -o errexit -o nounset     && microdnf install -y         make         curl-minimal         wget         tar                 findutils                 unzip         which                 git         git-lfs         subversion     && microdnf clean all         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which svn # buildkit
# Thu, 10 Dec 2026 20:12:06 GMT
ENV GRADLE_VERSION=9.9.4
# Thu, 10 Dec 2026 20:12:06 GMT
ARG GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
# Thu, 10 Dec 2026 20:12:09 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Thu, 10 Dec 2026 20:12:09 GMT
USER gradle
# Thu, 10 Dec 2026 20:12:09 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Thu, 10 Dec 2026 20:12:09 GMT
USER root
```

-	Layers:
	-	`sha256:5807e83d29b1b099bfb5003e045751f7de41d3e88fa0a9a87651009611a48a7d`  
		Last Modified: Wed, 09 Dec 2026 00:14:09 GMT  
		Size: 38.7 MB (38713391 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1ca4ce8299ec3514d5bbfe0e8baa7eef1ea425115863b5d0fe7a167b79d85828`  
		Last Modified: Thu, 10 Dec 2026 00:26:08 GMT  
		Size: 30.8 MB (30787102 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3e8569b1b7084b5a434a25f2d838d3330bea0799077bc8df7d18f8db72a9d8e6`  
		Last Modified: Thu, 10 Dec 2026 00:26:10 GMT  
		Size: 156.7 MB (156724641 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:440a5716fc1bc9dcdf41a4b489ac4a8a7eca20f8e127f5171a7d923d5c6d65d2`  
		Last Modified: Thu, 10 Dec 2026 00:26:06 GMT  
		Size: 127.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5c66858ffc3d302a2e1dc3cbf243f6ecb35f542450de57e0c27aadb7e7ed7147`  
		Last Modified: Thu, 10 Dec 2026 00:25:55 GMT  
		Size: 2.5 KB (2471 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d4ab625f84b1ee1e5515966d10115b36cd86bd5d583ed6c1471a05f4934e409f`  
		Last Modified: Thu, 10 Dec 2026 20:12:26 GMT  
		Size: 1.7 KB (1715 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8abe89f02d7b227d46092335d973bfa468a3e2012c63a56ec0ca1f788c76346d`  
		Last Modified: Thu, 10 Dec 2026 20:12:28 GMT  
		Size: 37.2 MB (37244005 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:08955a3fb492f43cc361f96367273b4293d8d541901dd16cf295eeac946be495`  
		Last Modified: Thu, 10 Dec 2026 20:12:30 GMT  
		Size: 135.0 MB (134971319 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4bebbf8e168128ecf401fe3a42df5a709d6d42acaba181a3479607108907ac1c`  
		Last Modified: Thu, 10 Dec 2026 20:12:26 GMT  
		Size: 29.3 KB (29336 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk21-ubi9` - unknown; unknown

```console
$ docker pull gradle@sha256:3d95e6b811b5a81450a67f2ee26591e0d9752cb0d2dafe996959f95d0dee2cc7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.5 MB (5452701 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e37c6dabd77eae6dba8d3fa7d5ede3f42f989190b1889cad5ea0c690f13142fc`

```dockerfile
```

-	Layers:
	-	`sha256:8239caf188f936c0a9cde30bc2ab6d4fc41a2effa35ca213177ce88732927288`  
		Last Modified: Thu, 10 Dec 2026 20:12:26 GMT  
		Size: 5.4 MB (5429042 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6e9dd43b10c317661dd69977f23fa0d2a4a7316fe840f51a917c03a8d96378f0`  
		Last Modified: Thu, 10 Dec 2026 20:12:26 GMT  
		Size: 23.7 KB (23659 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:9-jdk21-ubi9` - linux; ppc64le

```console
$ docker pull gradle@sha256:6de007789ee20ca1c9927566d8eb31974260ab892ca12abf22f1118d297d5b69
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **411.9 MB (411878014 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:71e6be35257705f67e40b2883c6dacc79a882b9a03a6f9106665b2f12ec2976f`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`
-	Default Command: `["gradle"]`

```dockerfile
# Tue, 08 Dec 2026 19:15:37 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Tue, 08 Dec 2026 19:15:37 GMT
LABEL maintainer="Red Hat, Inc."
# Tue, 08 Dec 2026 19:15:37 GMT
LABEL vendor="Red Hat, Inc."
# Tue, 08 Dec 2026 19:15:37 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Tue, 08 Dec 2026 19:15:37 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Tue, 08 Dec 2026 19:15:37 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Tue, 08 Dec 2026 19:15:37 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Tue, 08 Dec 2026 19:15:38 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 08 Dec 2026 19:15:38 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 08 Dec 2026 19:15:38 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Tue, 08 Dec 2026 19:15:38 GMT
LABEL io.openshift.expose-services=""
# Tue, 08 Dec 2026 19:15:38 GMT
LABEL io.openshift.tags="minimal rhel9"
# Tue, 08 Dec 2026 19:15:38 GMT
ENV container oci
# Tue, 08 Dec 2026 19:15:39 GMT
COPY dir:4c6e3d040b3fbf16dfff0efbe1ff05900d822187f2e3f12e8152db5e947483de in /      
# Tue, 08 Dec 2026 19:15:39 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Tue, 08 Dec 2026 19:15:39 GMT
CMD ["/bin/bash"]
# Tue, 08 Dec 2026 19:15:39 GMT
COPY dir:c5186c921f11c44aed5af77515263c2cc9d38b51a464263acd8ee3d4e40f1832 in /usr/share/buildinfo/      
# Tue, 08 Dec 2026 19:15:39 GMT
COPY dir:c5186c921f11c44aed5af77515263c2cc9d38b51a464263acd8ee3d4e40f1832 in /root/buildinfo/      
# Tue, 08 Dec 2026 19:15:40 GMT
LABEL "org.opencontainers.image.created"="2026-12-08T19:15:08Z" "org.opencontainers.image.revision"="6f4310aebea6f3ccf292e42477c9e360cadb64b4" "build-date"="2026-12-08T19:15:08Z" "architecture"="ppc64le" "vcs-ref"="6f4310aebea6f3ccf292e42477c9e360cadb64b4" "vcs-type"="git" "release"="1796753429"org.opencontainers.image.created=2026-12-08T19:15:08Z,org.opencontainers.image.revision=6f4310aebea6f3ccf292e42477c9e360cadb64b4
# Thu, 10 Dec 2026 00:23:41 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Thu, 10 Dec 2026 00:23:41 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Thu, 10 Dec 2026 00:23:41 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Thu, 10 Dec 2026 00:23:41 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en     ;     microdnf clean all # buildkit
# Thu, 10 Dec 2026 00:23:41 GMT
ENV JAVA_VERSION=jdk-21.0.13.1+2
# Thu, 10 Dec 2026 00:26:36 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='8c72816a6b308842d5ed1f13e5826b69c567da4784f7238d7e800efa71fe54b1';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_aarch64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        ppc64le)          ESUM='4d3d75690785cf593002446005427bb3c61de163f2469343572cdcb0d258ed62';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_ppc64le_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        s390x)          ESUM='cb4cc8f52538c9a0e2bccdab5ea5e7cb1b14c1731e752f1f764ccc376fcb2225';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_s390x_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        x86_64)          ESUM='bb8a93f9ae6e7a693b2b721e85dbeff26ae1a77447985a8d7afcdd9c7cf6222e';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_x64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip; # buildkit
# Thu, 10 Dec 2026 00:26:40 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Thu, 10 Dec 2026 00:26:41 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Thu, 10 Dec 2026 00:26:41 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Thu, 10 Dec 2026 00:26:41 GMT
CMD ["jshell"]
# Thu, 10 Dec 2026 01:07:12 GMT
CMD ["gradle"]
# Thu, 10 Dec 2026 01:07:12 GMT
ENV GRADLE_HOME=/opt/gradle
# Thu, 10 Dec 2026 01:07:12 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 101 gradle     && useradd --system --gid gradle --uid 101 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Thu, 10 Dec 2026 01:07:12 GMT
VOLUME [/home/gradle/.gradle]
# Thu, 10 Dec 2026 01:07:13 GMT
WORKDIR /home/gradle
# Thu, 10 Dec 2026 01:07:29 GMT
RUN set -o errexit -o nounset     && microdnf install -y         make         curl-minimal         wget         tar                 findutils                 unzip         which                 git         git-lfs         subversion     && microdnf clean all         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which svn # buildkit
# Thu, 10 Dec 2026 01:07:29 GMT
ENV GRADLE_VERSION=9.9.4
# Thu, 10 Dec 2026 01:07:29 GMT
ARG GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
# Thu, 10 Dec 2026 19:23:54 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Thu, 10 Dec 2026 19:23:54 GMT
USER gradle
# Thu, 10 Dec 2026 19:23:56 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Thu, 10 Dec 2026 19:23:56 GMT
USER root
```

-	Layers:
	-	`sha256:441618a76a1a0fae25348a7ba3a576bba9ec03d1309b72d7e8697f83d5818202`  
		Last Modified: Wed, 09 Dec 2026 00:14:19 GMT  
		Size: 45.0 MB (45039336 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a794ba875c89ffb50cbba75573dd9b458e706a8b69e9c7b1d18eb173e0b362ac`  
		Last Modified: Thu, 10 Dec 2026 00:24:19 GMT  
		Size: 35.0 MB (35028779 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ccbc7d1d0d9b329f4747006b659496db2b00058b0f0b889c2f536a57fc0a0757`  
		Last Modified: Thu, 10 Dec 2026 00:27:23 GMT  
		Size: 157.6 MB (157603641 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:386e3c9daa3459ab0dcb831265b8d0cc8cb003f75fac4b8c55a074ba684dcaa6`  
		Last Modified: Thu, 10 Dec 2026 00:27:19 GMT  
		Size: 130.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:14a8fe63611f40ff2d54c345c42f6094b88921998b761d3185d53c4c1b21779f`  
		Last Modified: Thu, 10 Dec 2026 00:27:20 GMT  
		Size: 2.5 KB (2468 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:72b6d932d3c18de3d530b0254b4c42c50dd34d5dfec23d1c66d2f98a6dc4eb98`  
		Last Modified: Thu, 10 Dec 2026 01:08:14 GMT  
		Size: 1.7 KB (1714 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:56f1320fdd1a30d0e4be56254a8c4917f2c4139c250c8c4dd908bdfbcf710a53`  
		Last Modified: Thu, 10 Dec 2026 01:08:20 GMT  
		Size: 39.2 MB (39230218 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:30114a7ec9a23451f07d7c78d45a057fcb5a6bc1b90af731b4a9ada12c5dbecb`  
		Last Modified: Thu, 10 Dec 2026 19:24:33 GMT  
		Size: 135.0 MB (134971317 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2f211e902c7bce29ff549c80c5bf539c688121d0537c2dceedf73fd1f1d6d9d6`  
		Last Modified: Thu, 10 Dec 2026 19:24:30 GMT  
		Size: 379.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk21-ubi9` - unknown; unknown

```console
$ docker pull gradle@sha256:57173e9546c6869c0eaad52f4a60933a9a817f4783f5292c40b5e415f8792008
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5449345 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e4da35dccf675b250fcba9e2d5edc6e4d71818e7bfa933a941ab15f8d7c8e2b5`

```dockerfile
```

-	Layers:
	-	`sha256:1a4ab1d1247f1068e25717b55d68492aac6537086d552352cfb4bf530c6d7d0e`  
		Last Modified: Thu, 10 Dec 2026 19:24:30 GMT  
		Size: 5.4 MB (5425757 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ba12437a349f74a472ed6f36737620228441908fcf39180c07a809d2cc21c926`  
		Last Modified: Thu, 10 Dec 2026 19:24:30 GMT  
		Size: 23.6 KB (23588 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:9-jdk21-ubi9` - linux; s390x

```console
$ docker pull gradle@sha256:9423ea02d930c2d2d3e681907ab83e8b327f6fad2e1b11d6671925ff8509026b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **388.6 MB (388559596 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a724b91496cda7c9a8a29a1b0f2af9c44eb1295b2fc44c010d957d78828a3ba0`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`
-	Default Command: `["gradle"]`

```dockerfile
# Tue, 08 Dec 2026 18:50:05 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Tue, 08 Dec 2026 18:50:05 GMT
LABEL maintainer="Red Hat, Inc."
# Tue, 08 Dec 2026 18:50:05 GMT
LABEL vendor="Red Hat, Inc."
# Tue, 08 Dec 2026 18:50:05 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Tue, 08 Dec 2026 18:50:05 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Tue, 08 Dec 2026 18:50:05 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Tue, 08 Dec 2026 18:50:05 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Tue, 08 Dec 2026 18:50:05 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 08 Dec 2026 18:50:05 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 08 Dec 2026 18:50:05 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Tue, 08 Dec 2026 18:50:05 GMT
LABEL io.openshift.expose-services=""
# Tue, 08 Dec 2026 18:50:05 GMT
LABEL io.openshift.tags="minimal rhel9"
# Tue, 08 Dec 2026 18:50:05 GMT
ENV container oci
# Tue, 08 Dec 2026 18:50:06 GMT
COPY dir:ae1f5dfd8765e0e279345e91a38ee3da73feda35e78b01248513e8bddf304b59 in /      
# Tue, 08 Dec 2026 18:50:06 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Tue, 08 Dec 2026 18:50:07 GMT
CMD ["/bin/bash"]
# Tue, 08 Dec 2026 18:50:07 GMT
COPY dir:c52bd8d999c7440deefe722552a1b0ca2645e9053f0fa0abc2014cb3506a2dee in /usr/share/buildinfo/      
# Tue, 08 Dec 2026 18:50:07 GMT
COPY dir:c52bd8d999c7440deefe722552a1b0ca2645e9053f0fa0abc2014cb3506a2dee in /root/buildinfo/      
# Tue, 08 Dec 2026 18:50:08 GMT
LABEL "org.opencontainers.image.created"="2026-12-08T18:49:06Z" "org.opencontainers.image.revision"="6f4310aebea6f3ccf292e42477c9e360cadb64b4" "build-date"="2026-12-08T18:49:06Z" "architecture"="s390x" "vcs-ref"="6f4310aebea6f3ccf292e42477c9e360cadb64b4" "vcs-type"="git" "release"="1796753429"org.opencontainers.image.created=2026-12-08T18:49:06Z,org.opencontainers.image.revision=6f4310aebea6f3ccf292e42477c9e360cadb64b4
# Thu, 10 Dec 2026 00:23:39 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Thu, 10 Dec 2026 00:23:39 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Thu, 10 Dec 2026 00:23:39 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Thu, 10 Dec 2026 00:23:39 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en     ;     microdnf clean all # buildkit
# Thu, 10 Dec 2026 00:23:39 GMT
ENV JAVA_VERSION=jdk-21.0.13.1+2
# Thu, 10 Dec 2026 00:24:37 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='8c72816a6b308842d5ed1f13e5826b69c567da4784f7238d7e800efa71fe54b1';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_aarch64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        ppc64le)          ESUM='4d3d75690785cf593002446005427bb3c61de163f2469343572cdcb0d258ed62';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_ppc64le_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        s390x)          ESUM='cb4cc8f52538c9a0e2bccdab5ea5e7cb1b14c1731e752f1f764ccc376fcb2225';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_s390x_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        x86_64)          ESUM='bb8a93f9ae6e7a693b2b721e85dbeff26ae1a77447985a8d7afcdd9c7cf6222e';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_x64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip; # buildkit
# Thu, 10 Dec 2026 00:24:39 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Thu, 10 Dec 2026 00:24:39 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Thu, 10 Dec 2026 00:24:39 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Thu, 10 Dec 2026 00:24:39 GMT
CMD ["jshell"]
# Thu, 10 Dec 2026 00:27:22 GMT
CMD ["gradle"]
# Thu, 10 Dec 2026 00:27:22 GMT
ENV GRADLE_HOME=/opt/gradle
# Thu, 10 Dec 2026 00:27:22 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 101 gradle     && useradd --system --gid gradle --uid 101 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Thu, 10 Dec 2026 00:27:22 GMT
VOLUME [/home/gradle/.gradle]
# Thu, 10 Dec 2026 00:27:23 GMT
WORKDIR /home/gradle
# Thu, 10 Dec 2026 00:27:50 GMT
RUN set -o errexit -o nounset     && microdnf install -y         make         curl-minimal         wget         tar                 findutils                 unzip         which                 git         git-lfs         subversion     && microdnf clean all         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which svn # buildkit
# Thu, 10 Dec 2026 00:27:50 GMT
ENV GRADLE_VERSION=9.9.4
# Thu, 10 Dec 2026 00:27:50 GMT
ARG GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
# Thu, 10 Dec 2026 19:18:27 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Thu, 10 Dec 2026 19:18:27 GMT
USER gradle
# Thu, 10 Dec 2026 19:18:28 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Thu, 10 Dec 2026 19:18:28 GMT
USER root
```

-	Layers:
	-	`sha256:a3b8c5a3d01ad9dbab90c526519709f86d344f63051b734432794f5424efb669`  
		Last Modified: Wed, 09 Dec 2026 00:14:14 GMT  
		Size: 38.7 MB (38680255 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5910826ce2df4dc022a1c2e5cb88e0283896a5336977b0c74bd47d0f59d9cb28`  
		Last Modified: Thu, 10 Dec 2026 00:24:05 GMT  
		Size: 30.4 MB (30412786 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ef5686027f7861f0cd2f4d1f78f832042af41322c6931c96b55a5cd7b3491138`  
		Last Modified: Thu, 10 Dec 2026 00:25:12 GMT  
		Size: 146.9 MB (146910089 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:26b2ec336ab992035abcf0124a1c6a1658009e53e96abf827f4f64a983f3633c`  
		Last Modified: Thu, 10 Dec 2026 00:25:08 GMT  
		Size: 127.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:31c98b881dd7dd302e288951a5db6939b072b241bbe81b966c0830a6367df4b4`  
		Last Modified: Thu, 10 Dec 2026 00:25:08 GMT  
		Size: 2.5 KB (2471 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f585d632fcb3e70edc7db4735abde79fe94f85656ba0e86a2ecad91124fb3cd2`  
		Last Modified: Thu, 10 Dec 2026 00:28:35 GMT  
		Size: 1.7 KB (1714 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0d9e221f2bea3f4a274f1adf4760a87b1891f0e1f04d382de503ffbda75e7802`  
		Last Modified: Thu, 10 Dec 2026 00:28:37 GMT  
		Size: 37.6 MB (37580423 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:40c466226a345cded4b5db5e34fecf9b2ee6894ca1ebbc6d5a048bdb0ad67a7b`  
		Last Modified: Thu, 10 Dec 2026 19:18:59 GMT  
		Size: 135.0 MB (134971323 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:94f9723e13707c065dac3964b77068a46c39a5393c2f01d852c1d24603cad7d9`  
		Last Modified: Thu, 10 Dec 2026 19:18:57 GMT  
		Size: 376.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk21-ubi9` - unknown; unknown

```console
$ docker pull gradle@sha256:e109b9de9554ca1312327b50abac96a4e0db50c0c9a5ed52980c6a9f70d6172f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5438539 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1e4f5222a0419560c2c59eed492c88b82c2234a61517af7f0bc335f92438d944`

```dockerfile
```

-	Layers:
	-	`sha256:2c85042898713afc76c3daefe9f86b47f541c48ad3822eb7985aac6af3c28d1d`  
		Last Modified: Thu, 10 Dec 2026 19:18:56 GMT  
		Size: 5.4 MB (5415007 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:10b9bf89a930dcf4cc4997f38745ead049983b995c4a1d985fbb696cd924d5b0`  
		Last Modified: Thu, 10 Dec 2026 19:18:56 GMT  
		Size: 23.5 KB (23532 bytes)  
		MIME: application/vnd.in-toto+json
