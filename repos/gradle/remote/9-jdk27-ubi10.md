## `gradle:9-jdk27-ubi10`

```console
$ docker pull gradle@sha256:7a0f52f645cadbedd36ffe13008681c8a3f1699af25d932d7823ad7df692ecff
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

### `gradle:9-jdk27-ubi10` - linux; amd64

```console
$ docker pull gradle@sha256:6e2cbbcfd0cb03f72c717f936ea873eb822c020374aa4ad7940f23d395910bd0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **345.0 MB (345011001 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b3f15cb4ad2bce39c58318063a9fb34985ffe457fe7849600d42d7678960410e`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`
-	Default Command: `["gradle"]`

```dockerfile
# Thu, 10 Dec 2026 14:04:26 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Thu, 10 Dec 2026 14:04:26 GMT
LABEL maintainer="Red Hat, Inc."
# Thu, 10 Dec 2026 14:04:26 GMT
LABEL vendor="Red Hat, Inc."
# Thu, 10 Dec 2026 14:04:26 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Thu, 10 Dec 2026 14:04:26 GMT
LABEL com.redhat.component="ubi10-minimal-container"       name="ubi10/ubi-minimal"       version="10.3"       cpe="cpe:/o:redhat:enterprise_linux:10.3"       distribution-scope="public"
# Thu, 10 Dec 2026 14:04:26 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Thu, 10 Dec 2026 14:04:26 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 10."
# Thu, 10 Dec 2026 14:04:26 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 10 Dec 2026 14:04:26 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 10 Dec 2026 14:04:26 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 10 Minimal"
# Thu, 10 Dec 2026 14:04:26 GMT
LABEL io.openshift.expose-services=""
# Thu, 10 Dec 2026 14:04:26 GMT
LABEL io.openshift.tags="minimal rhel10"
# Thu, 10 Dec 2026 14:04:26 GMT
ENV container oci
# Thu, 10 Dec 2026 14:04:27 GMT
COPY dir:ab458fa7272a8e61af80de09add69cf6bc84ecd4078a2cb54850b13e0010837b in /      
# Thu, 10 Dec 2026 14:04:27 GMT
COPY file:5de33b5fc08b00635bccf9134a18978dba13e2250aa51838f9969515a3957847 in /etc/yum.repos.d/.      
# Thu, 10 Dec 2026 14:04:27 GMT
CMD ["/bin/bash"]
# Thu, 10 Dec 2026 14:04:27 GMT
COPY dir:655ae7b17d3ac8812198d83545f1b7de6e25438837546329f04695037fddcafc in /usr/share/buildinfo/      
# Thu, 10 Dec 2026 14:04:28 GMT
COPY dir:655ae7b17d3ac8812198d83545f1b7de6e25438837546329f04695037fddcafc in /root/buildinfo/      
# Thu, 10 Dec 2026 14:04:28 GMT
LABEL "org.opencontainers.image.created"="2026-12-10T14:04:01Z" "org.opencontainers.image.revision"="2336a28ac561e696932b26acf927b27fed384a62" "build-date"="2026-12-10T14:04:01Z" "architecture"="x86_64" "vcs-ref"="2336a28ac561e696932b26acf927b27fed384a62" "vcs-type"="git" "release"="1796911023"org.opencontainers.image.created=2026-12-10T14:04:01Z,org.opencontainers.image.revision=2336a28ac561e696932b26acf927b27fed384a62
# Fri, 11 Dec 2026 00:30:23 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Fri, 11 Dec 2026 00:30:23 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 11 Dec 2026 00:30:23 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Fri, 11 Dec 2026 00:30:23 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en         gnupg2     ;     microdnf clean all # buildkit
# Fri, 11 Dec 2026 00:30:23 GMT
ENV JAVA_VERSION=jdk-27.0.1.1+4
# Fri, 11 Dec 2026 00:30:30 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='fc6986815165fc9506eb6a01ace00942f5c91c993102355ab01cea3e2de9736d';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_aarch64_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        ppc64le)          ESUM='7250ecc091b6b4020918dc084b3ad0ee5e7bd136a52ee9a29e85954147ebb694';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_ppc64le_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        s390x)          ESUM='32950ee8da75cb0472b3c77f3559384ecf2740652c664a9db0f24c3423c0a79f';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_s390x_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        x86_64)          ESUM='005e57ee860978acfeeff1be2b30f770664fe2b941e9b803c61c76992086d107';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_x64_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip; # buildkit
# Fri, 11 Dec 2026 00:30:31 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Fri, 11 Dec 2026 00:30:31 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Fri, 11 Dec 2026 00:30:31 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Fri, 11 Dec 2026 00:30:31 GMT
CMD ["jshell"]
# Fri, 11 Dec 2026 01:11:11 GMT
CMD ["gradle"]
# Fri, 11 Dec 2026 01:11:11 GMT
ENV GRADLE_HOME=/opt/gradle
# Fri, 11 Dec 2026 01:11:11 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 101 gradle     && useradd --system --gid gradle --uid 101 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Fri, 11 Dec 2026 01:11:11 GMT
VOLUME [/home/gradle/.gradle]
# Fri, 11 Dec 2026 01:11:11 GMT
WORKDIR /home/gradle
# Fri, 11 Dec 2026 01:11:21 GMT
RUN set -o errexit -o nounset     && microdnf install -y         make         curl         wget         tar                 findutils                 unzip         which                 git         git-lfs         subversion     && microdnf clean all         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which svn # buildkit
# Fri, 11 Dec 2026 01:11:21 GMT
ENV GRADLE_VERSION=9.9.4
# Fri, 11 Dec 2026 01:11:21 GMT
ARG GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
# Fri, 11 Dec 2026 01:11:25 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Fri, 11 Dec 2026 01:11:25 GMT
USER gradle
# Fri, 11 Dec 2026 01:11:25 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Fri, 11 Dec 2026 01:11:25 GMT
USER root
```

-	Layers:
	-	`sha256:2c68a302c0fe515f22bf7e4d4c5cc9862dce15b12b76eaa8787c460e894e2462`  
		Last Modified: Thu, 10 Dec 2026 15:06:44 GMT  
		Size: 35.0 MB (34994334 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1460d54a633fb97fe7f2bc8c4491c0477cb20d3ec96e7ac0e252f0dea3110ef1`  
		Last Modified: Fri, 11 Dec 2026 00:30:49 GMT  
		Size: 25.3 MB (25274168 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:080fe9a5ee175e4a82ab3e9cbf67b6df0acfc4df292056809bd7e68091b1294f`  
		Last Modified: Fri, 11 Dec 2026 00:30:51 GMT  
		Size: 93.7 MB (93650241 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f25bbfe1f425fb04bbaf9ce8932b9deb4aa31f2217d2d93c891be41b052e1cbc`  
		Last Modified: Fri, 11 Dec 2026 00:30:48 GMT  
		Size: 130.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9632a6645b04ffd7f55cea81fcb9f239fab62e4ce52645cd9d42dff9f81bbeb7`  
		Last Modified: Fri, 11 Dec 2026 00:30:48 GMT  
		Size: 2.5 KB (2471 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4de1d0b9dac4899184146e237ccd6460fa3040bd43d273bad026975e1c679040`  
		Last Modified: Fri, 11 Dec 2026 01:11:45 GMT  
		Size: 1.4 KB (1445 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:261fa2837f053b18a95d4881ef0f95281b864250987a999e33f080e8f7ab0099`  
		Last Modified: Fri, 11 Dec 2026 01:11:47 GMT  
		Size: 56.1 MB (56091246 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:41811f7f6665a84063c0941377e440486dde69eeac7ff70045c6e9d8ff962f69`  
		Last Modified: Fri, 11 Dec 2026 01:11:49 GMT  
		Size: 135.0 MB (134971320 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aa673606a94f17bf4ed23eec71e2ac682f82632fe210c71d205e43055b47fd97`  
		Last Modified: Fri, 11 Dec 2026 01:11:45 GMT  
		Size: 25.6 KB (25614 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk27-ubi10` - unknown; unknown

```console
$ docker pull gradle@sha256:6be4a63006647bf85536da7ecb916a8836e805a138ee8245d9019abb55871fa2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.1 MB (7102599 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9bfec424a4c0f7eaa1112e60ab5da6781e7b06f9f65308f67bf35bfa3bb1abcd`

```dockerfile
```

-	Layers:
	-	`sha256:58ffe8134c5f9a74a1ed82cb2136aab0c5e764796201238fc3d2ae22078fd04e`  
		Last Modified: Fri, 11 Dec 2026 01:11:45 GMT  
		Size: 7.1 MB (7078170 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:772f4f7520e3a766fdb90a540ecf386bbb8545a6801ed47134932d070ce575a6`  
		Last Modified: Fri, 11 Dec 2026 01:11:44 GMT  
		Size: 24.4 KB (24429 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:9-jdk27-ubi10` - linux; arm64 variant v8

```console
$ docker pull gradle@sha256:a2bb1b97dd15162ccdaa482901b6c87beb08dcd8b8d1807b847970770618f072
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **341.2 MB (341183251 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bbc24c06d3c2f4e2be8d47658a7db27c18806e2c1cfacf7133b849f0ea03ba46`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`
-	Default Command: `["gradle"]`

```dockerfile
# Thu, 10 Dec 2026 14:05:58 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Thu, 10 Dec 2026 14:05:58 GMT
LABEL maintainer="Red Hat, Inc."
# Thu, 10 Dec 2026 14:05:59 GMT
LABEL vendor="Red Hat, Inc."
# Thu, 10 Dec 2026 14:05:59 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Thu, 10 Dec 2026 14:05:59 GMT
LABEL com.redhat.component="ubi10-minimal-container"       name="ubi10/ubi-minimal"       version="10.3"       cpe="cpe:/o:redhat:enterprise_linux:10.3"       distribution-scope="public"
# Thu, 10 Dec 2026 14:05:59 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Thu, 10 Dec 2026 14:05:59 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 10."
# Thu, 10 Dec 2026 14:05:59 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 10 Dec 2026 14:05:59 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 10 Dec 2026 14:05:59 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 10 Minimal"
# Thu, 10 Dec 2026 14:05:59 GMT
LABEL io.openshift.expose-services=""
# Thu, 10 Dec 2026 14:05:59 GMT
LABEL io.openshift.tags="minimal rhel10"
# Thu, 10 Dec 2026 14:05:59 GMT
ENV container oci
# Thu, 10 Dec 2026 14:06:00 GMT
COPY dir:f6a69062686b3784d92d00aef1c5500ba52b0b0d60bd57fb6e24463ed2cfcbd4 in /      
# Thu, 10 Dec 2026 14:06:01 GMT
COPY file:5de33b5fc08b00635bccf9134a18978dba13e2250aa51838f9969515a3957847 in /etc/yum.repos.d/.      
# Thu, 10 Dec 2026 14:06:01 GMT
CMD ["/bin/bash"]
# Thu, 10 Dec 2026 14:06:01 GMT
COPY dir:55ce3c3a7f8524a50a40b1ded2379a92669e3bee052b930d0a8ebe8ad7cab17a in /usr/share/buildinfo/      
# Thu, 10 Dec 2026 14:06:02 GMT
COPY dir:55ce3c3a7f8524a50a40b1ded2379a92669e3bee052b930d0a8ebe8ad7cab17a in /root/buildinfo/      
# Thu, 10 Dec 2026 14:06:02 GMT
LABEL "org.opencontainers.image.created"="2026-12-10T14:05:28Z" "org.opencontainers.image.revision"="2336a28ac561e696932b26acf927b27fed384a62" "build-date"="2026-12-10T14:05:28Z" "architecture"="aarch64" "vcs-ref"="2336a28ac561e696932b26acf927b27fed384a62" "vcs-type"="git" "release"="1796911023"org.opencontainers.image.created=2026-12-10T14:05:28Z,org.opencontainers.image.revision=2336a28ac561e696932b26acf927b27fed384a62
# Fri, 11 Dec 2026 00:29:35 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Fri, 11 Dec 2026 00:29:35 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 11 Dec 2026 00:29:35 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Fri, 11 Dec 2026 00:29:35 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en         gnupg2     ;     microdnf clean all # buildkit
# Fri, 11 Dec 2026 00:29:35 GMT
ENV JAVA_VERSION=jdk-27.0.1.1+4
# Fri, 11 Dec 2026 00:29:46 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='fc6986815165fc9506eb6a01ace00942f5c91c993102355ab01cea3e2de9736d';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_aarch64_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        ppc64le)          ESUM='7250ecc091b6b4020918dc084b3ad0ee5e7bd136a52ee9a29e85954147ebb694';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_ppc64le_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        s390x)          ESUM='32950ee8da75cb0472b3c77f3559384ecf2740652c664a9db0f24c3423c0a79f';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_s390x_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        x86_64)          ESUM='005e57ee860978acfeeff1be2b30f770664fe2b941e9b803c61c76992086d107';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_x64_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip; # buildkit
# Fri, 11 Dec 2026 00:29:48 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Fri, 11 Dec 2026 00:29:48 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Fri, 11 Dec 2026 00:29:48 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Fri, 11 Dec 2026 00:29:48 GMT
CMD ["jshell"]
# Fri, 11 Dec 2026 01:11:39 GMT
CMD ["gradle"]
# Fri, 11 Dec 2026 01:11:39 GMT
ENV GRADLE_HOME=/opt/gradle
# Fri, 11 Dec 2026 01:11:39 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 101 gradle     && useradd --system --gid gradle --uid 101 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Fri, 11 Dec 2026 01:11:39 GMT
VOLUME [/home/gradle/.gradle]
# Fri, 11 Dec 2026 01:11:39 GMT
WORKDIR /home/gradle
# Fri, 11 Dec 2026 01:11:50 GMT
RUN set -o errexit -o nounset     && microdnf install -y         make         curl         wget         tar                 findutils                 unzip         which                 git         git-lfs         subversion     && microdnf clean all         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which svn # buildkit
# Fri, 11 Dec 2026 01:11:50 GMT
ENV GRADLE_VERSION=9.9.4
# Fri, 11 Dec 2026 01:11:50 GMT
ARG GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
# Fri, 11 Dec 2026 01:11:53 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Fri, 11 Dec 2026 01:11:53 GMT
USER gradle
# Fri, 11 Dec 2026 01:11:53 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Fri, 11 Dec 2026 01:11:53 GMT
USER root
```

-	Layers:
	-	`sha256:c2cc2fe3107620cb17274d83d52539859c2a438bf8a0791e75f2c316440f527b`  
		Last Modified: Thu, 10 Dec 2026 15:06:44 GMT  
		Size: 33.1 MB (33104225 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:54bf7d45539d10fdb348b881416b4d778d8d2d154e617eaccbec881152032bf9`  
		Last Modified: Fri, 11 Dec 2026 00:30:07 GMT  
		Size: 40.7 MB (40655190 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:76dc16e0e9700042092293e653ea33ec05e7c8d5cb5316f8ce89548e47c0b8ef`  
		Last Modified: Fri, 11 Dec 2026 00:30:08 GMT  
		Size: 92.7 MB (92664012 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9a52054170cca4e608a52816c5f41a61737730f865dcca8dab18974ab96f57af`  
		Last Modified: Fri, 11 Dec 2026 00:30:06 GMT  
		Size: 128.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:04b1791c8ef0bd731639ce902cb70a914397bf85a0db5b334220760f338648c8`  
		Last Modified: Fri, 11 Dec 2026 00:30:06 GMT  
		Size: 2.5 KB (2471 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8d959cb4fbd569a932648438a8c211b386763a6623a624736cf48bfcb7a947e7`  
		Last Modified: Fri, 11 Dec 2026 01:12:11 GMT  
		Size: 1.6 KB (1585 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a31b02c5a52ea8043358f339cd85e1b8b4cddd1a14d5ab8bd60eac508ca51081`  
		Last Modified: Fri, 11 Dec 2026 01:12:13 GMT  
		Size: 39.8 MB (39754978 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:206bfaee2f666ca28bb759d08720053295f3860ccbb79fe69e42e87c83d5c143`  
		Last Modified: Fri, 11 Dec 2026 01:12:15 GMT  
		Size: 135.0 MB (134971294 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f6b981d756500b84a3b3127d8dbee450999b0b108e543248fb468448afc03e32`  
		Last Modified: Fri, 11 Dec 2026 01:12:12 GMT  
		Size: 29.3 KB (29336 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk27-ubi10` - unknown; unknown

```console
$ docker pull gradle@sha256:3a3809737b50599fdedb88b19127c6539be7d4f5be711d4f9e8e9a3081365781
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.1 MB (7075086 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c8213d2933b7bb1d71909fb834a83543e4bb614fd0737a16b875837b2c2eaecb`

```dockerfile
```

-	Layers:
	-	`sha256:ff0b1b44293f7e14bae2e41729ad7b9ce2da110114346d998f750f8a004b9ee8`  
		Last Modified: Fri, 11 Dec 2026 01:12:12 GMT  
		Size: 7.1 MB (7050460 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9669c04339251ad0129620d3898376be3b1f9823ff1639468fa767df6ed57e2f`  
		Last Modified: Fri, 11 Dec 2026 01:12:11 GMT  
		Size: 24.6 KB (24626 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:9-jdk27-ubi10` - linux; ppc64le

```console
$ docker pull gradle@sha256:ab49533674cc135f44455075c60bb4c8e6cf11761c72ff6d8cd14c159399231b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **351.0 MB (350957253 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cae529f09adf6179293231e82ec7df1fa67705e9e6f32f07a944e5badb04cdf6`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`
-	Default Command: `["gradle"]`

```dockerfile
# Thu, 10 Dec 2026 14:07:56 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Thu, 10 Dec 2026 14:07:56 GMT
LABEL maintainer="Red Hat, Inc."
# Thu, 10 Dec 2026 14:07:56 GMT
LABEL vendor="Red Hat, Inc."
# Thu, 10 Dec 2026 14:07:56 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Thu, 10 Dec 2026 14:07:56 GMT
LABEL com.redhat.component="ubi10-minimal-container"       name="ubi10/ubi-minimal"       version="10.3"       cpe="cpe:/o:redhat:enterprise_linux:10.3"       distribution-scope="public"
# Thu, 10 Dec 2026 14:07:56 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Thu, 10 Dec 2026 14:07:56 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 10."
# Thu, 10 Dec 2026 14:07:56 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 10 Dec 2026 14:07:56 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 10 Dec 2026 14:07:56 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 10 Minimal"
# Thu, 10 Dec 2026 14:07:57 GMT
LABEL io.openshift.expose-services=""
# Thu, 10 Dec 2026 14:07:57 GMT
LABEL io.openshift.tags="minimal rhel10"
# Thu, 10 Dec 2026 14:07:57 GMT
ENV container oci
# Thu, 10 Dec 2026 14:07:57 GMT
COPY dir:b3fe07b3988ee2c21c834c317357250b9034601917336956900d28a11b23c9e0 in /      
# Thu, 10 Dec 2026 14:07:58 GMT
COPY file:5de33b5fc08b00635bccf9134a18978dba13e2250aa51838f9969515a3957847 in /etc/yum.repos.d/.      
# Thu, 10 Dec 2026 14:07:58 GMT
CMD ["/bin/bash"]
# Thu, 10 Dec 2026 14:07:58 GMT
COPY dir:e601d4114e94d9cb7fe71aec17ba8219620d8a64f5cffe2b3ef652ebe23b88a4 in /usr/share/buildinfo/      
# Thu, 10 Dec 2026 14:07:58 GMT
COPY dir:e601d4114e94d9cb7fe71aec17ba8219620d8a64f5cffe2b3ef652ebe23b88a4 in /root/buildinfo/      
# Thu, 10 Dec 2026 14:07:59 GMT
LABEL "org.opencontainers.image.created"="2026-12-10T14:06:52Z" "org.opencontainers.image.revision"="2336a28ac561e696932b26acf927b27fed384a62" "build-date"="2026-12-10T14:06:52Z" "architecture"="ppc64le" "vcs-ref"="2336a28ac561e696932b26acf927b27fed384a62" "vcs-type"="git" "release"="1796911023"org.opencontainers.image.created=2026-12-10T14:06:52Z,org.opencontainers.image.revision=2336a28ac561e696932b26acf927b27fed384a62
# Fri, 11 Dec 2026 00:27:14 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Fri, 11 Dec 2026 00:27:14 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 11 Dec 2026 00:27:14 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Fri, 11 Dec 2026 00:27:14 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en         gnupg2     ;     microdnf clean all # buildkit
# Fri, 11 Dec 2026 00:27:14 GMT
ENV JAVA_VERSION=jdk-27.0.1.1+4
# Fri, 11 Dec 2026 00:35:13 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='fc6986815165fc9506eb6a01ace00942f5c91c993102355ab01cea3e2de9736d';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_aarch64_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        ppc64le)          ESUM='7250ecc091b6b4020918dc084b3ad0ee5e7bd136a52ee9a29e85954147ebb694';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_ppc64le_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        s390x)          ESUM='32950ee8da75cb0472b3c77f3559384ecf2740652c664a9db0f24c3423c0a79f';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_s390x_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        x86_64)          ESUM='005e57ee860978acfeeff1be2b30f770664fe2b941e9b803c61c76992086d107';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_x64_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip; # buildkit
# Fri, 11 Dec 2026 00:35:19 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Fri, 11 Dec 2026 00:35:20 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Fri, 11 Dec 2026 00:35:20 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Fri, 11 Dec 2026 00:35:20 GMT
CMD ["jshell"]
# Fri, 11 Dec 2026 01:12:26 GMT
CMD ["gradle"]
# Fri, 11 Dec 2026 01:12:26 GMT
ENV GRADLE_HOME=/opt/gradle
# Fri, 11 Dec 2026 01:12:26 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 101 gradle     && useradd --system --gid gradle --uid 101 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Fri, 11 Dec 2026 01:12:26 GMT
VOLUME [/home/gradle/.gradle]
# Fri, 11 Dec 2026 01:12:27 GMT
WORKDIR /home/gradle
# Fri, 11 Dec 2026 01:12:47 GMT
RUN set -o errexit -o nounset     && microdnf install -y         make         curl         wget         tar                 findutils                 unzip         which                 git         git-lfs         subversion     && microdnf clean all         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which svn # buildkit
# Fri, 11 Dec 2026 01:12:47 GMT
ENV GRADLE_VERSION=9.9.4
# Fri, 11 Dec 2026 01:12:47 GMT
ARG GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
# Fri, 11 Dec 2026 01:12:52 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Fri, 11 Dec 2026 01:12:52 GMT
USER gradle
# Fri, 11 Dec 2026 01:12:53 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Fri, 11 Dec 2026 01:12:53 GMT
USER root
```

-	Layers:
	-	`sha256:5e557fbbe7389c41069dbd464f496b002cbed41534f396857655c6ce016eda10`  
		Last Modified: Thu, 10 Dec 2026 18:20:24 GMT  
		Size: 39.1 MB (39112772 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0c4d1475c9708836fdec94cc7941fc60c50916f545c29ea731caaf55c19ed79a`  
		Last Modified: Fri, 11 Dec 2026 00:27:56 GMT  
		Size: 42.9 MB (42850658 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2dd76983d578c580f276d5fdf618b86ee632f7e9a810c3ec63bc87054ad52499`  
		Last Modified: Fri, 11 Dec 2026 00:35:56 GMT  
		Size: 91.9 MB (91934173 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a342115c4144773aa7ab2dd2bd8ce3f9cda5b02d24a858e3db5e5e723cf68a56`  
		Last Modified: Fri, 11 Dec 2026 00:35:53 GMT  
		Size: 130.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d71ce7134c61981eda52d2c62268edb6fd112bc7fad67a09643e7d4ed11100f9`  
		Last Modified: Fri, 11 Dec 2026 00:35:54 GMT  
		Size: 2.5 KB (2470 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b2dfce99394bac4cd91ffa631460a5e77484600759efbe0b56326cad18235b2c`  
		Last Modified: Fri, 11 Dec 2026 01:13:32 GMT  
		Size: 1.6 KB (1582 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:823c4b8cbf5bf357654e79e58f64060c25ae959b5bfd7685a5c1c72d53b591e3`  
		Last Modified: Fri, 11 Dec 2026 01:13:34 GMT  
		Size: 42.1 MB (42083739 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:715c098e8f91ae35b4ac682a81d4519deff0574f5a27e252a691806b807fe7d5`  
		Last Modified: Fri, 11 Dec 2026 01:13:36 GMT  
		Size: 135.0 MB (134971318 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:12c89e3958df3cb64d2c49fa624ceb174a7fcf627efd8e8f0d8d0b9c318e1dfa`  
		Last Modified: Fri, 11 Dec 2026 01:13:32 GMT  
		Size: 379.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk27-ubi10` - unknown; unknown

```console
$ docker pull gradle@sha256:a1dec7237c8c902dedb91f8d121dc33ade4b252942cb1ba454becf9a508e6990
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.1 MB (7050201 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e193e8823a6a4d0cb9bb42cf345c552616319298fd9a59f6ed0a085623763b35`

```dockerfile
```

-	Layers:
	-	`sha256:55405e671eab595d4d87e624f3f41430886b5778f1f86a33e3b5749f9690f8d5`  
		Last Modified: Fri, 11 Dec 2026 01:13:32 GMT  
		Size: 7.0 MB (7025700 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4727913bff6d6bd73e774fdd7cc316e4c369dfbfcb6b9f7c589b58066d52883b`  
		Last Modified: Fri, 11 Dec 2026 01:13:32 GMT  
		Size: 24.5 KB (24501 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:9-jdk27-ubi10` - linux; s390x

```console
$ docker pull gradle@sha256:2d54125bd8a028cdafd4bc34a33bbed5315da29b0cd4710e508e3c7526a81bd6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **343.5 MB (343494022 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f8b8b6f04d379c0ceb8dea905358b4c6935617a8579aca05e581f4477be505fe`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`
-	Default Command: `["gradle"]`

```dockerfile
# Thu, 10 Dec 2026 14:14:12 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Thu, 10 Dec 2026 14:14:13 GMT
LABEL maintainer="Red Hat, Inc."
# Thu, 10 Dec 2026 14:14:13 GMT
LABEL vendor="Red Hat, Inc."
# Thu, 10 Dec 2026 14:14:13 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Thu, 10 Dec 2026 14:14:13 GMT
LABEL com.redhat.component="ubi10-minimal-container"       name="ubi10/ubi-minimal"       version="10.3"       cpe="cpe:/o:redhat:enterprise_linux:10.3"       distribution-scope="public"
# Thu, 10 Dec 2026 14:14:13 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Thu, 10 Dec 2026 14:14:13 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 10."
# Thu, 10 Dec 2026 14:14:13 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 10 Dec 2026 14:14:13 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 10 Dec 2026 14:14:13 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 10 Minimal"
# Thu, 10 Dec 2026 14:14:13 GMT
LABEL io.openshift.expose-services=""
# Thu, 10 Dec 2026 14:14:13 GMT
LABEL io.openshift.tags="minimal rhel10"
# Thu, 10 Dec 2026 14:14:13 GMT
ENV container oci
# Thu, 10 Dec 2026 14:14:14 GMT
COPY dir:0f32bc9d40589e309d227245147f1ae6b143755b4129499d586ffc0f824605fc in /      
# Thu, 10 Dec 2026 14:14:14 GMT
COPY file:5de33b5fc08b00635bccf9134a18978dba13e2250aa51838f9969515a3957847 in /etc/yum.repos.d/.      
# Thu, 10 Dec 2026 14:14:14 GMT
CMD ["/bin/bash"]
# Thu, 10 Dec 2026 14:14:15 GMT
COPY dir:ea3e18abe429c344c33b2225685d268cdfc4dd0a7ff2fa3e36e0a95e405bea67 in /usr/share/buildinfo/      
# Thu, 10 Dec 2026 14:14:15 GMT
COPY dir:ea3e18abe429c344c33b2225685d268cdfc4dd0a7ff2fa3e36e0a95e405bea67 in /root/buildinfo/      
# Thu, 10 Dec 2026 14:14:15 GMT
LABEL "org.opencontainers.image.created"="2026-12-10T14:13:08Z" "org.opencontainers.image.revision"="2336a28ac561e696932b26acf927b27fed384a62" "build-date"="2026-12-10T14:13:08Z" "architecture"="s390x" "vcs-ref"="2336a28ac561e696932b26acf927b27fed384a62" "vcs-type"="git" "release"="1796911023"org.opencontainers.image.created=2026-12-10T14:13:08Z,org.opencontainers.image.revision=2336a28ac561e696932b26acf927b27fed384a62
# Fri, 11 Dec 2026 00:27:34 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Fri, 11 Dec 2026 00:27:34 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 11 Dec 2026 00:27:34 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Fri, 11 Dec 2026 00:27:34 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en         gnupg2     ;     microdnf clean all # buildkit
# Fri, 11 Dec 2026 00:27:34 GMT
ENV JAVA_VERSION=jdk-27.0.1.1+4
# Fri, 11 Dec 2026 00:30:36 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='fc6986815165fc9506eb6a01ace00942f5c91c993102355ab01cea3e2de9736d';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_aarch64_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        ppc64le)          ESUM='7250ecc091b6b4020918dc084b3ad0ee5e7bd136a52ee9a29e85954147ebb694';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_ppc64le_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        s390x)          ESUM='32950ee8da75cb0472b3c77f3559384ecf2740652c664a9db0f24c3423c0a79f';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_s390x_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        x86_64)          ESUM='005e57ee860978acfeeff1be2b30f770664fe2b941e9b803c61c76992086d107';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_x64_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip; # buildkit
# Fri, 11 Dec 2026 00:30:39 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Fri, 11 Dec 2026 00:30:39 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Fri, 11 Dec 2026 00:30:39 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Fri, 11 Dec 2026 00:30:39 GMT
CMD ["jshell"]
# Fri, 11 Dec 2026 01:10:30 GMT
CMD ["gradle"]
# Fri, 11 Dec 2026 01:10:30 GMT
ENV GRADLE_HOME=/opt/gradle
# Fri, 11 Dec 2026 01:10:30 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 101 gradle     && useradd --system --gid gradle --uid 101 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Fri, 11 Dec 2026 01:10:30 GMT
VOLUME [/home/gradle/.gradle]
# Fri, 11 Dec 2026 01:10:30 GMT
WORKDIR /home/gradle
# Fri, 11 Dec 2026 01:10:36 GMT
RUN set -o errexit -o nounset     && microdnf install -y         make         curl         wget         tar                 findutils                 unzip         which                 git         git-lfs         subversion     && microdnf clean all         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which svn # buildkit
# Fri, 11 Dec 2026 01:10:36 GMT
ENV GRADLE_VERSION=9.9.4
# Fri, 11 Dec 2026 01:10:36 GMT
ARG GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
# Fri, 11 Dec 2026 01:10:39 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Fri, 11 Dec 2026 01:10:39 GMT
USER gradle
# Fri, 11 Dec 2026 01:10:40 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Fri, 11 Dec 2026 01:10:40 GMT
USER root
```

-	Layers:
	-	`sha256:abb6f23c8f7094e3c5e3e2ffbbf68b70bc4e0f4bc5e3e27c7d40e9ca74ad0bac`  
		Last Modified: Thu, 10 Dec 2026 18:20:07 GMT  
		Size: 34.9 MB (34866537 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3f1f67bd07df8b93e630e48c47325970e136bc35b270fd38dfdd170fd44c6bee`  
		Last Modified: Fri, 11 Dec 2026 00:28:22 GMT  
		Size: 41.1 MB (41087566 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8601f7f3570be94706b45fd4fc20eeb24ae6fcc0d89731b7ad995422253f07d6`  
		Last Modified: Fri, 11 Dec 2026 00:31:09 GMT  
		Size: 90.1 MB (90078636 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b96dfad91e08b182005473ddc95274fabee2ff5df087f6b7debbc1179c778215`  
		Last Modified: Fri, 11 Dec 2026 00:31:06 GMT  
		Size: 130.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7fc56dbc420b5ef4c7ad966bcd921acab822b77132e5ecedeb9148a55f8c7470`  
		Last Modified: Fri, 11 Dec 2026 00:31:07 GMT  
		Size: 2.5 KB (2470 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a86975727372ae740b204e2358e960842ae082bdce57d49ffabdaa7020a08ff7`  
		Last Modified: Fri, 11 Dec 2026 01:11:10 GMT  
		Size: 1.6 KB (1585 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:46852fdb1b2b1477a711613ee9ffed6d091e239fe3fdc696b0e19386ec067488`  
		Last Modified: Fri, 11 Dec 2026 01:11:11 GMT  
		Size: 42.5 MB (42485372 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0344bc178974b1edff1750a2f5b8dee3bf29074cfcbd5ba3650283af7c9486ff`  
		Last Modified: Fri, 11 Dec 2026 01:11:13 GMT  
		Size: 135.0 MB (134971319 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:016bcc4224b2fd100398448f34cbcf81c1b2b19c83a850c9201dcc65e2618b86`  
		Last Modified: Fri, 11 Dec 2026 01:11:10 GMT  
		Size: 375.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk27-ubi10` - unknown; unknown

```console
$ docker pull gradle@sha256:c0d03c3090e7328c9cdefb0e6b19e891eb7029eb08152d79e1d64bdccae53542
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.0 MB (7040606 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8ea133511911380776c368ece1e9bfcaea9047f42e467f18f36a500f09f3da25`

```dockerfile
```

-	Layers:
	-	`sha256:97057596fec9c1b64403b8d63901c59e3de7f7c77e9d051fffd74449b98ef1eb`  
		Last Modified: Fri, 11 Dec 2026 01:11:10 GMT  
		Size: 7.0 MB (7016179 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:67c055208eb7101857fdc6cf2ad3363f097d7bcfaf6f7faffc98a3af0110035f`  
		Last Modified: Fri, 11 Dec 2026 01:11:10 GMT  
		Size: 24.4 KB (24427 bytes)  
		MIME: application/vnd.in-toto+json
