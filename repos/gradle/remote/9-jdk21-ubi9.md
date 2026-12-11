## `gradle:9-jdk21-ubi9`

```console
$ docker pull gradle@sha256:1b7e1e0857239de39836ddbb28eae096cad49078ecd305eabd665b52354f14a0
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
$ docker pull gradle@sha256:7b5b6b334f2cb47b8cb2ad193cbd6eef734ac26968d81d31d722ebecb98d396d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **399.7 MB (399712468 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c4ac499377c0560a211b8da91586a673a5cccaf462b8f15d7160e3d6df9204d3`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`
-	Default Command: `["gradle"]`

```dockerfile
# Thu, 10 Dec 2026 05:54:15 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Thu, 10 Dec 2026 05:54:15 GMT
LABEL maintainer="Red Hat, Inc."
# Thu, 10 Dec 2026 05:54:15 GMT
LABEL vendor="Red Hat, Inc."
# Thu, 10 Dec 2026 05:54:15 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Thu, 10 Dec 2026 05:54:15 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Thu, 10 Dec 2026 05:54:15 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Thu, 10 Dec 2026 05:54:15 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Thu, 10 Dec 2026 05:54:15 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 10 Dec 2026 05:54:15 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 10 Dec 2026 05:54:16 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Thu, 10 Dec 2026 05:54:16 GMT
LABEL io.openshift.expose-services=""
# Thu, 10 Dec 2026 05:54:16 GMT
LABEL io.openshift.tags="minimal rhel9"
# Thu, 10 Dec 2026 05:54:16 GMT
ENV container oci
# Thu, 10 Dec 2026 05:54:16 GMT
COPY dir:dc3fe4d7676ff4ed49f02b81ee826539e4d56e9e65f5cd990533271e6efe8e2a in /      
# Thu, 10 Dec 2026 05:54:16 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Thu, 10 Dec 2026 05:54:17 GMT
CMD ["/bin/bash"]
# Thu, 10 Dec 2026 05:54:17 GMT
COPY dir:1fbe7a2c7d37f3d0c309193f0401d3ee6f6d6c060dd0809cac11677c3dda6baf in /usr/share/buildinfo/      
# Thu, 10 Dec 2026 05:54:17 GMT
COPY dir:1fbe7a2c7d37f3d0c309193f0401d3ee6f6d6c060dd0809cac11677c3dda6baf in /root/buildinfo/      
# Thu, 10 Dec 2026 05:54:17 GMT
LABEL "org.opencontainers.image.created"="2026-12-10T05:53:54Z" "org.opencontainers.image.revision"="d20a1f59b3590312861c55fb4a04c9a4c0e91d0d" "build-date"="2026-12-10T05:53:54Z" "architecture"="x86_64" "vcs-ref"="d20a1f59b3590312861c55fb4a04c9a4c0e91d0d" "vcs-type"="git" "release"="1796881798"org.opencontainers.image.created=2026-12-10T05:53:54Z,org.opencontainers.image.revision=d20a1f59b3590312861c55fb4a04c9a4c0e91d0d
# Fri, 11 Dec 2026 00:30:06 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Fri, 11 Dec 2026 00:30:06 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 11 Dec 2026 00:30:06 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Fri, 11 Dec 2026 00:30:06 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en     ;     microdnf clean all # buildkit
# Fri, 11 Dec 2026 00:30:06 GMT
ENV JAVA_VERSION=jdk-21.0.13.1+2
# Fri, 11 Dec 2026 00:30:14 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='8c72816a6b308842d5ed1f13e5826b69c567da4784f7238d7e800efa71fe54b1';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_aarch64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        ppc64le)          ESUM='4d3d75690785cf593002446005427bb3c61de163f2469343572cdcb0d258ed62';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_ppc64le_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        s390x)          ESUM='cb4cc8f52538c9a0e2bccdab5ea5e7cb1b14c1731e752f1f764ccc376fcb2225';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_s390x_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        x86_64)          ESUM='bb8a93f9ae6e7a693b2b721e85dbeff26ae1a77447985a8d7afcdd9c7cf6222e';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_x64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip; # buildkit
# Fri, 11 Dec 2026 00:30:15 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Fri, 11 Dec 2026 00:30:15 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Fri, 11 Dec 2026 00:30:15 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Fri, 11 Dec 2026 00:30:15 GMT
CMD ["jshell"]
# Fri, 11 Dec 2026 01:11:22 GMT
CMD ["gradle"]
# Fri, 11 Dec 2026 01:11:22 GMT
ENV GRADLE_HOME=/opt/gradle
# Fri, 11 Dec 2026 01:11:22 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 101 gradle     && useradd --system --gid gradle --uid 101 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Fri, 11 Dec 2026 01:11:22 GMT
VOLUME [/home/gradle/.gradle]
# Fri, 11 Dec 2026 01:11:22 GMT
WORKDIR /home/gradle
# Fri, 11 Dec 2026 01:11:31 GMT
RUN set -o errexit -o nounset     && microdnf install -y         make         curl-minimal         wget         tar                 findutils                 unzip         which                 git         git-lfs         subversion     && microdnf clean all         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which svn # buildkit
# Fri, 11 Dec 2026 01:11:31 GMT
ENV GRADLE_VERSION=9.9.4
# Fri, 11 Dec 2026 01:11:31 GMT
ARG GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
# Fri, 11 Dec 2026 01:11:34 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Fri, 11 Dec 2026 01:11:34 GMT
USER gradle
# Fri, 11 Dec 2026 01:11:35 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Fri, 11 Dec 2026 01:11:35 GMT
USER root
```

-	Layers:
	-	`sha256:5105ca326b6d956b4ccdac5338421e70461f540035f860036904d275bb5f3e40`  
		Last Modified: Thu, 10 Dec 2026 06:29:40 GMT  
		Size: 40.6 MB (40633430 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:86db2b8eeb2bec82a34de944fef3785c8e11b1bf029008b6b95d98c7dfee6fe7`  
		Last Modified: Fri, 11 Dec 2026 00:30:33 GMT  
		Size: 27.7 MB (27658572 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:21baf6f83a8f7fec19fd3aa3fd1301c2ad19357e39e86a3a8977e5ab3c3cee70`  
		Last Modified: Fri, 11 Dec 2026 00:30:36 GMT  
		Size: 158.4 MB (158446929 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:20a921e9b3ae3e0cddd564a9c7b2cdb55040a97fcb0e939b468cf24b99c64c4c`  
		Last Modified: Fri, 11 Dec 2026 00:30:32 GMT  
		Size: 128.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3a703338d2bd5e7d15a5f241183b2380d6768d11beaee983bebfd6ea5b0d5544`  
		Last Modified: Fri, 11 Dec 2026 00:30:22 GMT  
		Size: 2.5 KB (2471 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8f5c6ff7d3d96844bccc80722c57311de5699dedabecdcdaf6a9e557ad670218`  
		Last Modified: Fri, 11 Dec 2026 01:11:52 GMT  
		Size: 1.7 KB (1714 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:25613e5d07073ded7dfd8581fc7f63baec99274e62d6586525514cda365d7370`  
		Last Modified: Fri, 11 Dec 2026 01:11:54 GMT  
		Size: 38.0 MB (37972251 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:04adb48fff0b7140f29b04ec91a5a0f4370230a504b62b5b895c789764194e0d`  
		Last Modified: Fri, 11 Dec 2026 01:11:56 GMT  
		Size: 135.0 MB (134971318 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:78f2c40f86f280738077c7369ee0e1782c1729ef909a4be733753158881a004f`  
		Last Modified: Fri, 11 Dec 2026 01:11:52 GMT  
		Size: 25.6 KB (25623 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk21-ubi9` - unknown; unknown

```console
$ docker pull gradle@sha256:b379696b8f805ae6395be1393c352f9732ad97dc1a25993bde425c5700b9bdaa
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.5 MB (5454934 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b8432cd8d2b3a5e94b4cfabe4204cb8a286945eeb77e2a183ff3998bd7faeaaa`

```dockerfile
```

-	Layers:
	-	`sha256:b6e098a934d1da45a34de42c796eed4b3fdf495ade0cfe8702803a5e2a6d6375`  
		Last Modified: Fri, 11 Dec 2026 01:11:52 GMT  
		Size: 5.4 MB (5431436 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1fc6b0a45b4e52bce17dc99a94fbb45722a36d4dbb23117e67ecf3be92dfd563`  
		Last Modified: Fri, 11 Dec 2026 01:11:52 GMT  
		Size: 23.5 KB (23498 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:9-jdk21-ubi9` - linux; arm64 variant v8

```console
$ docker pull gradle@sha256:54957f82feea32a1c3fa3c220e68f4c9ddddfd5b5b76e17c9d86f25b185d0fa1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **395.8 MB (395764826 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:63ffaa54182b76eec12db39110d5dc7d0683c6967982e062445dd3818bc229bb`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`
-	Default Command: `["gradle"]`

```dockerfile
# Thu, 10 Dec 2026 05:55:04 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Thu, 10 Dec 2026 05:55:04 GMT
LABEL maintainer="Red Hat, Inc."
# Thu, 10 Dec 2026 05:55:04 GMT
LABEL vendor="Red Hat, Inc."
# Thu, 10 Dec 2026 05:55:04 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Thu, 10 Dec 2026 05:55:05 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Thu, 10 Dec 2026 05:55:05 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Thu, 10 Dec 2026 05:55:05 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Thu, 10 Dec 2026 05:55:05 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 10 Dec 2026 05:55:05 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 10 Dec 2026 05:55:05 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Thu, 10 Dec 2026 05:55:05 GMT
LABEL io.openshift.expose-services=""
# Thu, 10 Dec 2026 05:55:05 GMT
LABEL io.openshift.tags="minimal rhel9"
# Thu, 10 Dec 2026 05:55:05 GMT
ENV container oci
# Thu, 10 Dec 2026 05:55:06 GMT
COPY dir:e50ed8a899bf9693035484c8eaa748344b86db8a61acd8e3a2747b8a954eede1 in /      
# Thu, 10 Dec 2026 05:55:07 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Thu, 10 Dec 2026 05:55:07 GMT
CMD ["/bin/bash"]
# Thu, 10 Dec 2026 05:55:07 GMT
COPY dir:54c9ddcd2c5d3645bb1ed0b036d9ea1d2bcb756f70808c048bf484136a103c56 in /usr/share/buildinfo/      
# Thu, 10 Dec 2026 05:55:07 GMT
COPY dir:54c9ddcd2c5d3645bb1ed0b036d9ea1d2bcb756f70808c048bf484136a103c56 in /root/buildinfo/      
# Thu, 10 Dec 2026 05:55:08 GMT
LABEL "org.opencontainers.image.created"="2026-12-10T05:54:32Z" "org.opencontainers.image.revision"="d20a1f59b3590312861c55fb4a04c9a4c0e91d0d" "build-date"="2026-12-10T05:54:32Z" "architecture"="aarch64" "vcs-ref"="d20a1f59b3590312861c55fb4a04c9a4c0e91d0d" "vcs-type"="git" "release"="1796881798"org.opencontainers.image.created=2026-12-10T05:54:32Z,org.opencontainers.image.revision=d20a1f59b3590312861c55fb4a04c9a4c0e91d0d
# Fri, 11 Dec 2026 00:28:39 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Fri, 11 Dec 2026 00:28:39 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 11 Dec 2026 00:28:39 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Fri, 11 Dec 2026 00:28:39 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en     ;     microdnf clean all # buildkit
# Fri, 11 Dec 2026 00:28:39 GMT
ENV JAVA_VERSION=jdk-21.0.13.1+2
# Fri, 11 Dec 2026 00:29:10 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='8c72816a6b308842d5ed1f13e5826b69c567da4784f7238d7e800efa71fe54b1';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_aarch64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        ppc64le)          ESUM='4d3d75690785cf593002446005427bb3c61de163f2469343572cdcb0d258ed62';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_ppc64le_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        s390x)          ESUM='cb4cc8f52538c9a0e2bccdab5ea5e7cb1b14c1731e752f1f764ccc376fcb2225';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_s390x_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        x86_64)          ESUM='bb8a93f9ae6e7a693b2b721e85dbeff26ae1a77447985a8d7afcdd9c7cf6222e';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_x64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip; # buildkit
# Fri, 11 Dec 2026 00:29:11 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Fri, 11 Dec 2026 00:29:11 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Fri, 11 Dec 2026 00:29:11 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Fri, 11 Dec 2026 00:29:11 GMT
CMD ["jshell"]
# Fri, 11 Dec 2026 01:11:06 GMT
CMD ["gradle"]
# Fri, 11 Dec 2026 01:11:06 GMT
ENV GRADLE_HOME=/opt/gradle
# Fri, 11 Dec 2026 01:11:06 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 101 gradle     && useradd --system --gid gradle --uid 101 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Fri, 11 Dec 2026 01:11:06 GMT
VOLUME [/home/gradle/.gradle]
# Fri, 11 Dec 2026 01:11:06 GMT
WORKDIR /home/gradle
# Fri, 11 Dec 2026 01:11:16 GMT
RUN set -o errexit -o nounset     && microdnf install -y         make         curl-minimal         wget         tar                 findutils                 unzip         which                 git         git-lfs         subversion     && microdnf clean all         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which svn # buildkit
# Fri, 11 Dec 2026 01:11:16 GMT
ENV GRADLE_VERSION=9.9.4
# Fri, 11 Dec 2026 01:11:16 GMT
ARG GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
# Fri, 11 Dec 2026 01:11:19 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Fri, 11 Dec 2026 01:11:19 GMT
USER gradle
# Fri, 11 Dec 2026 01:11:19 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Fri, 11 Dec 2026 01:11:19 GMT
USER root
```

-	Layers:
	-	`sha256:f7688b0b220bbbca86bea0144145505e99763f57b080bf66d4facd00d7e65cee`  
		Last Modified: Thu, 10 Dec 2026 06:44:29 GMT  
		Size: 38.7 MB (38707677 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b2f7519d42fe8f650b70c9f4d0f9790c5fa4a8a8ab2ffba207fb2fc2538b6959`  
		Last Modified: Fri, 11 Dec 2026 00:28:54 GMT  
		Size: 28.1 MB (28092394 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0512162bab95003b1493afdf3a15cde2c4491e997efaf636264132b30e7e831b`  
		Last Modified: Fri, 11 Dec 2026 00:29:31 GMT  
		Size: 156.7 MB (156724648 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4ec68be79539651734e8cea402fb8351d72bd50140922dbc38344dc0835d7bc7`  
		Last Modified: Fri, 11 Dec 2026 00:29:27 GMT  
		Size: 130.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:60f2b16a2fa4bcf86b47b5c7aab59f0f9cba0b64555fcf6fae0419633c3a147b`  
		Last Modified: Fri, 11 Dec 2026 00:29:27 GMT  
		Size: 2.5 KB (2472 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:85d4c7a467d3d954b4d3f6fc4dc26f3034f9b02cf954f32057b73f07ed5a5ef2`  
		Last Modified: Fri, 11 Dec 2026 01:11:36 GMT  
		Size: 1.7 KB (1710 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ad317944d5411f31a08d146e1bdee8f0ef8dccdb20fbb07e92975bb92e228bb1`  
		Last Modified: Fri, 11 Dec 2026 01:11:38 GMT  
		Size: 37.2 MB (37235132 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4acae979d2a0c47f18fc4bd349019f39fe7b6bfb700e69bd8e90925305114606`  
		Last Modified: Fri, 11 Dec 2026 01:11:40 GMT  
		Size: 135.0 MB (134971296 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:68e31d49fb811b3e452f2d78767ba40074aead3ac4a19e3f26769dad1ea10ff5`  
		Last Modified: Fri, 11 Dec 2026 01:11:36 GMT  
		Size: 29.3 KB (29335 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk21-ubi9` - unknown; unknown

```console
$ docker pull gradle@sha256:067c334eb3b161edb9a838cafd44b2ff2eb83289122f96fa6eaeb070b8fc88db
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.5 MB (5452707 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1a854bd97c476df1572c8da10da0cc08b9ed9e73b0d3fb0805caeb9275bda9ea`

```dockerfile
```

-	Layers:
	-	`sha256:b4ede2dbbdc871eb778a7b6215d746cf992fff77ec70b21d0adf50166b344a48`  
		Last Modified: Fri, 11 Dec 2026 01:11:36 GMT  
		Size: 5.4 MB (5429048 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:bed493355114c2c1bac1ce9d437554eff1b7984e0e2c8b4983aac69b8a0c683c`  
		Last Modified: Fri, 11 Dec 2026 01:11:36 GMT  
		Size: 23.7 KB (23659 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:9-jdk21-ubi9` - linux; ppc64le

```console
$ docker pull gradle@sha256:cf9af97d7cdc6693acdf7de17a734f14275ef2bb53b43cc691d1cc41f8cee6be
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **406.9 MB (406889396 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:77d79a85011ebd48ce7d2d6412cb4cc21916b918ab0d142cd8ebbee4a7c591fc`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`
-	Default Command: `["gradle"]`

```dockerfile
# Thu, 10 Dec 2026 05:55:34 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Thu, 10 Dec 2026 05:55:34 GMT
LABEL maintainer="Red Hat, Inc."
# Thu, 10 Dec 2026 05:55:34 GMT
LABEL vendor="Red Hat, Inc."
# Thu, 10 Dec 2026 05:55:34 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Thu, 10 Dec 2026 05:55:34 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Thu, 10 Dec 2026 05:55:34 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Thu, 10 Dec 2026 05:55:34 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Thu, 10 Dec 2026 05:55:34 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 10 Dec 2026 05:55:34 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 10 Dec 2026 05:55:34 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Thu, 10 Dec 2026 05:55:35 GMT
LABEL io.openshift.expose-services=""
# Thu, 10 Dec 2026 05:55:35 GMT
LABEL io.openshift.tags="minimal rhel9"
# Thu, 10 Dec 2026 05:55:35 GMT
ENV container oci
# Thu, 10 Dec 2026 05:55:36 GMT
COPY dir:a647484c2f304208db8935b546c4eb90b7bd30800ec4623fffaacd7230a2f7b7 in /      
# Thu, 10 Dec 2026 05:55:36 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Thu, 10 Dec 2026 05:55:36 GMT
CMD ["/bin/bash"]
# Thu, 10 Dec 2026 05:55:36 GMT
COPY dir:324f67c7ccca7a69f7a9975132f132385c06299b88ba37a652300d996606b0ff in /usr/share/buildinfo/      
# Thu, 10 Dec 2026 05:55:37 GMT
COPY dir:324f67c7ccca7a69f7a9975132f132385c06299b88ba37a652300d996606b0ff in /root/buildinfo/      
# Thu, 10 Dec 2026 05:55:37 GMT
LABEL "org.opencontainers.image.created"="2026-12-10T05:55:05Z" "org.opencontainers.image.revision"="d20a1f59b3590312861c55fb4a04c9a4c0e91d0d" "build-date"="2026-12-10T05:55:05Z" "architecture"="ppc64le" "vcs-ref"="d20a1f59b3590312861c55fb4a04c9a4c0e91d0d" "vcs-type"="git" "release"="1796881798"org.opencontainers.image.created=2026-12-10T05:55:05Z,org.opencontainers.image.revision=d20a1f59b3590312861c55fb4a04c9a4c0e91d0d
# Fri, 11 Dec 2026 00:27:13 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Fri, 11 Dec 2026 00:27:13 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 11 Dec 2026 00:27:13 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Fri, 11 Dec 2026 00:27:13 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en     ;     microdnf clean all # buildkit
# Fri, 11 Dec 2026 00:27:13 GMT
ENV JAVA_VERSION=jdk-21.0.13.1+2
# Fri, 11 Dec 2026 00:32:32 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='8c72816a6b308842d5ed1f13e5826b69c567da4784f7238d7e800efa71fe54b1';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_aarch64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        ppc64le)          ESUM='4d3d75690785cf593002446005427bb3c61de163f2469343572cdcb0d258ed62';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_ppc64le_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        s390x)          ESUM='cb4cc8f52538c9a0e2bccdab5ea5e7cb1b14c1731e752f1f764ccc376fcb2225';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_s390x_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        x86_64)          ESUM='bb8a93f9ae6e7a693b2b721e85dbeff26ae1a77447985a8d7afcdd9c7cf6222e';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_x64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip; # buildkit
# Fri, 11 Dec 2026 00:32:36 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Fri, 11 Dec 2026 00:32:36 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Fri, 11 Dec 2026 00:32:36 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Fri, 11 Dec 2026 00:32:36 GMT
CMD ["jshell"]
# Fri, 11 Dec 2026 01:10:30 GMT
CMD ["gradle"]
# Fri, 11 Dec 2026 01:10:30 GMT
ENV GRADLE_HOME=/opt/gradle
# Fri, 11 Dec 2026 01:10:30 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 101 gradle     && useradd --system --gid gradle --uid 101 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Fri, 11 Dec 2026 01:10:30 GMT
VOLUME [/home/gradle/.gradle]
# Fri, 11 Dec 2026 01:10:31 GMT
WORKDIR /home/gradle
# Fri, 11 Dec 2026 01:10:50 GMT
RUN set -o errexit -o nounset     && microdnf install -y         make         curl-minimal         wget         tar                 findutils                 unzip         which                 git         git-lfs         subversion     && microdnf clean all         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which svn # buildkit
# Fri, 11 Dec 2026 01:10:50 GMT
ENV GRADLE_VERSION=9.9.4
# Fri, 11 Dec 2026 01:10:50 GMT
ARG GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
# Fri, 11 Dec 2026 01:10:55 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Fri, 11 Dec 2026 01:10:55 GMT
USER gradle
# Fri, 11 Dec 2026 01:10:57 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Fri, 11 Dec 2026 01:10:57 GMT
USER root
```

-	Layers:
	-	`sha256:cff2ee8f60d3263eae1af0e521ab17bd280a615d4296bbb31e69a08107c569ec`  
		Last Modified: Thu, 10 Dec 2026 12:16:58 GMT  
		Size: 45.0 MB (45015588 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bb60e0b8ae52e3eacf5cd81a87d81a7b71b3df6042ee02b363f95fc2e34a3d23`  
		Last Modified: Fri, 11 Dec 2026 00:27:52 GMT  
		Size: 30.1 MB (30078235 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:be90ad13723ca4f4dd7e8288a30c9aae895c772aaf6ce7529674732f0ec33c2a`  
		Last Modified: Fri, 11 Dec 2026 00:33:17 GMT  
		Size: 157.6 MB (157603581 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d1134fb0716b607ff1b7797d6803e5e175cf34e08c6adca50e206bf96fbaa635`  
		Last Modified: Fri, 11 Dec 2026 00:33:13 GMT  
		Size: 131.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c70bbc6e9e0494fa3a7d8c91458ee59ae58c32ee656548f11ec7ad8d0c6e6a8b`  
		Last Modified: Fri, 11 Dec 2026 00:33:14 GMT  
		Size: 2.5 KB (2470 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:57b64049d19e863dc53e7d4a650c2245fb8136559753af67165287317f240bb2`  
		Last Modified: Fri, 11 Dec 2026 01:11:34 GMT  
		Size: 1.7 KB (1716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:89ac7bc49986fde578aca97c3bf0af55d0d8347cf9321b07560216cbec258fa5`  
		Last Modified: Fri, 11 Dec 2026 01:11:36 GMT  
		Size: 39.2 MB (39215945 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:64d10c2239a53ec1a9756cb888c8ca33a264959bedc834a49ee2c8ecb449268f`  
		Last Modified: Fri, 11 Dec 2026 01:11:38 GMT  
		Size: 135.0 MB (134971321 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f27b7c97b7c5e821e29f348804d4c7dac168be7854d7aa79bc307a7658d7afb4`  
		Last Modified: Fri, 11 Dec 2026 01:11:34 GMT  
		Size: 377.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk21-ubi9` - unknown; unknown

```console
$ docker pull gradle@sha256:df7c4b56654a6a06f33e48f0a54f6ea211b3a50df93a3a9cb5cf578251bccfab
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5449351 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7f0872635b7e7aa0f8cbed6451c03e45ebc7a0a57c1beb6c156e2d75dac67abe`

```dockerfile
```

-	Layers:
	-	`sha256:dd227907e568c5377afbe134f9d3304497cdb504a2c653b6543cd785e0aeb981`  
		Last Modified: Fri, 11 Dec 2026 01:11:34 GMT  
		Size: 5.4 MB (5425763 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c72c08b469b8d9a1444df54b3d0d728f44c393f887d8b98b04fbba0010a48140`  
		Last Modified: Fri, 11 Dec 2026 01:11:34 GMT  
		Size: 23.6 KB (23588 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:9-jdk21-ubi9` - linux; s390x

```console
$ docker pull gradle@sha256:550e44178e0d6fa106fb1a9487b8504820dc624f069221a390006d265f31f6da
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **385.9 MB (385856812 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a3fd9fb4a10141d88f47827c18cd107607034b5aa0511e5768a3807435fbc922`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`
-	Default Command: `["gradle"]`

```dockerfile
# Thu, 10 Dec 2026 06:02:01 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Thu, 10 Dec 2026 06:02:01 GMT
LABEL maintainer="Red Hat, Inc."
# Thu, 10 Dec 2026 06:02:01 GMT
LABEL vendor="Red Hat, Inc."
# Thu, 10 Dec 2026 06:02:01 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Thu, 10 Dec 2026 06:02:01 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Thu, 10 Dec 2026 06:02:01 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Thu, 10 Dec 2026 06:02:01 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Thu, 10 Dec 2026 06:02:01 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 10 Dec 2026 06:02:01 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 10 Dec 2026 06:02:02 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Thu, 10 Dec 2026 06:02:03 GMT
LABEL io.openshift.expose-services=""
# Thu, 10 Dec 2026 06:02:07 GMT
LABEL io.openshift.tags="minimal rhel9"
# Thu, 10 Dec 2026 06:02:13 GMT
ENV container oci
# Thu, 10 Dec 2026 06:02:15 GMT
COPY dir:713572279c524461ab61d0057955abc5c42fff9c33f901b283664abb7abab3b7 in /      
# Thu, 10 Dec 2026 06:02:16 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Thu, 10 Dec 2026 06:02:16 GMT
CMD ["/bin/bash"]
# Thu, 10 Dec 2026 06:02:16 GMT
COPY dir:e220ba7c2505474b822074314ec49f71d0265f791f7f816e0c5b77c839760d74 in /usr/share/buildinfo/      
# Thu, 10 Dec 2026 06:02:17 GMT
COPY dir:e220ba7c2505474b822074314ec49f71d0265f791f7f816e0c5b77c839760d74 in /root/buildinfo/      
# Thu, 10 Dec 2026 06:02:17 GMT
LABEL "org.opencontainers.image.created"="2026-12-10T06:00:39Z" "org.opencontainers.image.revision"="d20a1f59b3590312861c55fb4a04c9a4c0e91d0d" "build-date"="2026-12-10T06:00:39Z" "architecture"="s390x" "vcs-ref"="d20a1f59b3590312861c55fb4a04c9a4c0e91d0d" "vcs-type"="git" "release"="1796881798"org.opencontainers.image.created=2026-12-10T06:00:39Z,org.opencontainers.image.revision=d20a1f59b3590312861c55fb4a04c9a4c0e91d0d
# Fri, 11 Dec 2026 00:27:24 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Fri, 11 Dec 2026 00:27:24 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 11 Dec 2026 00:27:24 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Fri, 11 Dec 2026 00:27:24 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en     ;     microdnf clean all # buildkit
# Fri, 11 Dec 2026 00:27:24 GMT
ENV JAVA_VERSION=jdk-21.0.13.1+2
# Fri, 11 Dec 2026 00:29:40 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='8c72816a6b308842d5ed1f13e5826b69c567da4784f7238d7e800efa71fe54b1';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_aarch64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        ppc64le)          ESUM='4d3d75690785cf593002446005427bb3c61de163f2469343572cdcb0d258ed62';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_ppc64le_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        s390x)          ESUM='cb4cc8f52538c9a0e2bccdab5ea5e7cb1b14c1731e752f1f764ccc376fcb2225';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_s390x_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        x86_64)          ESUM='bb8a93f9ae6e7a693b2b721e85dbeff26ae1a77447985a8d7afcdd9c7cf6222e';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_x64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip; # buildkit
# Fri, 11 Dec 2026 00:29:42 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Fri, 11 Dec 2026 00:29:42 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Fri, 11 Dec 2026 00:29:42 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Fri, 11 Dec 2026 00:29:42 GMT
CMD ["jshell"]
# Fri, 11 Dec 2026 01:09:11 GMT
CMD ["gradle"]
# Fri, 11 Dec 2026 01:09:11 GMT
ENV GRADLE_HOME=/opt/gradle
# Fri, 11 Dec 2026 01:09:11 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 101 gradle     && useradd --system --gid gradle --uid 101 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Fri, 11 Dec 2026 01:09:11 GMT
VOLUME [/home/gradle/.gradle]
# Fri, 11 Dec 2026 01:09:11 GMT
WORKDIR /home/gradle
# Fri, 11 Dec 2026 01:09:18 GMT
RUN set -o errexit -o nounset     && microdnf install -y         make         curl-minimal         wget         tar                 findutils                 unzip         which                 git         git-lfs         subversion     && microdnf clean all         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which svn # buildkit
# Fri, 11 Dec 2026 01:09:18 GMT
ENV GRADLE_VERSION=9.9.4
# Fri, 11 Dec 2026 01:09:18 GMT
ARG GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
# Fri, 11 Dec 2026 01:09:22 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Fri, 11 Dec 2026 01:09:22 GMT
USER gradle
# Fri, 11 Dec 2026 01:09:23 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Fri, 11 Dec 2026 01:09:23 GMT
USER root
```

-	Layers:
	-	`sha256:93f3cb16a8ce618aec06944a4013ee05d598c571ddd4c33ebc0d6507f8e6486d`  
		Last Modified: Thu, 10 Dec 2026 06:44:29 GMT  
		Size: 38.7 MB (38723104 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2487bc9b5cf441a4497c03e7fa7d42279c3b0780a8e7089e425428a7d0395307`  
		Last Modified: Fri, 11 Dec 2026 00:28:14 GMT  
		Size: 27.7 MB (27687091 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7752abbdf88b490cc4673922d02f3bc652f46e6d00d15d93fbb4c097b677eb5c`  
		Last Modified: Fri, 11 Dec 2026 00:30:12 GMT  
		Size: 146.9 MB (146910087 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:605a54298707ed96c3062b0d07f9dc537465304db0a5a662298000581adf1996`  
		Last Modified: Fri, 11 Dec 2026 00:30:10 GMT  
		Size: 129.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ede3b79f384ec8f2b507805737f9198605583aff84323a5cd732c000b7cba11c`  
		Last Modified: Fri, 11 Dec 2026 00:30:10 GMT  
		Size: 2.5 KB (2466 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c5ec6b1e6b0b7479a43f0ba9ed3a11fa8b4064d48a2d12676a6730b1f03a72a0`  
		Last Modified: Fri, 11 Dec 2026 01:09:46 GMT  
		Size: 1.7 KB (1716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b4a19911ef1ae93d9fbf8514513b602a3ee9f097894b7c535f8f1215367aa627`  
		Last Modified: Fri, 11 Dec 2026 01:09:47 GMT  
		Size: 37.6 MB (37560494 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:536126b42dbef7e0669a4cf5ee6fb67ee7c6bbe1ac83e5b9f30921d2f3935cfc`  
		Last Modified: Fri, 11 Dec 2026 01:09:49 GMT  
		Size: 135.0 MB (134971318 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ef2df5d8afab47cb31fd335cfd3a1d566adabe0a4a3414a2f8b9439759c6612d`  
		Last Modified: Fri, 11 Dec 2026 01:09:46 GMT  
		Size: 375.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk21-ubi9` - unknown; unknown

```console
$ docker pull gradle@sha256:4ef689d08915a7567294459a7a3bc9c383457f073486b5fffdf6fd5f8a5b59f6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5438545 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:539d6c6eab1b1d959f4b2cdbeb3044a5af392bc11d9f768c572f1ccc7bc26876`

```dockerfile
```

-	Layers:
	-	`sha256:2341fa4d69637226527a21a0d7376e63984e8c8e6bee3eff73349585acef62c7`  
		Last Modified: Fri, 11 Dec 2026 01:09:46 GMT  
		Size: 5.4 MB (5415013 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:82e80a141ca64d47b64dfe37bedeb9576a6afcb5667244eb679106572a0e19bf`  
		Last Modified: Fri, 11 Dec 2026 01:09:46 GMT  
		Size: 23.5 KB (23532 bytes)  
		MIME: application/vnd.in-toto+json
