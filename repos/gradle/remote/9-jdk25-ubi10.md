## `gradle:9-jdk25-ubi10`

```console
$ docker pull gradle@sha256:3c7edd4f439d6154ee5d0bf145e0eadc227309542a9036ae52be7d3b1858828a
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

### `gradle:9-jdk25-ubi10` - linux; amd64

```console
$ docker pull gradle@sha256:bf09950986471783b96cb8872184f4402fd719e4171d3e2cee746b59c4ce5a92
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **340.8 MB (340831018 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:66f3b0a3b07a294d6e045073051157ee6b9f0b23bd4ce7ac241933200cfb36ed`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`
-	Default Command: `["gradle"]`

```dockerfile
# Mon, 30 Nov 2026 23:51:39 GMT
LABEL maintainer="Red Hat, Inc."
# Mon, 30 Nov 2026 23:51:39 GMT
LABEL vendor="Red Hat, Inc."
# Mon, 30 Nov 2026 23:51:39 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Mon, 30 Nov 2026 23:51:39 GMT
LABEL com.redhat.component="ubi10-minimal-container"       name="ubi10/ubi-minimal"       version="10.3"       cpe="cpe:/o:redhat:enterprise_linux:10.3"       distribution-scope="public"
# Mon, 30 Nov 2026 23:51:39 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Mon, 30 Nov 2026 23:51:39 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 10."
# Mon, 30 Nov 2026 23:51:39 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Mon, 30 Nov 2026 23:51:39 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Mon, 30 Nov 2026 23:51:40 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 10 Minimal"
# Mon, 30 Nov 2026 23:51:40 GMT
LABEL io.openshift.expose-services=""
# Mon, 30 Nov 2026 23:51:40 GMT
LABEL io.openshift.tags="minimal rhel10"
# Mon, 30 Nov 2026 23:51:40 GMT
ENV container oci
# Mon, 30 Nov 2026 23:51:40 GMT
COPY dir:93c30c698c804eecc26888f75b2eebad9ba385bdd5823ab95b81de9ba66eca23 in /      
# Mon, 30 Nov 2026 23:51:40 GMT
COPY file:5de33b5fc08b00635bccf9134a18978dba13e2250aa51838f9969515a3957847 in /etc/yum.repos.d/.      
# Mon, 30 Nov 2026 23:51:40 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 23:51:41 GMT
COPY dir:9e2d4536eafeab71632e3e17ebd303633d5cc9415880e13b47546f9b278e537e in /usr/share/buildinfo/      
# Mon, 30 Nov 2026 23:51:41 GMT
COPY dir:9e2d4536eafeab71632e3e17ebd303633d5cc9415880e13b47546f9b278e537e in /root/buildinfo/      
# Mon, 30 Nov 2026 23:51:41 GMT
LABEL "org.opencontainers.image.created"="2026-11-30T23:51:18Z" "org.opencontainers.image.revision"="ee9cb3eb15c9a144c3a025be7defba721ac720fe" "build-date"="2026-11-30T23:51:18Z" "architecture"="x86_64" "vcs-ref"="ee9cb3eb15c9a144c3a025be7defba721ac720fe" "vcs-type"="git" "release"="1796082554"org.opencontainers.image.created=2026-11-30T23:51:18Z,org.opencontainers.image.revision=ee9cb3eb15c9a144c3a025be7defba721ac720fe
# Tue, 01 Dec 2026 18:41:48 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Tue, 01 Dec 2026 18:41:48 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 01 Dec 2026 18:41:48 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Tue, 01 Dec 2026 18:41:48 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en         gnupg2     ;     microdnf clean all # buildkit
# Tue, 01 Dec 2026 18:41:48 GMT
ENV JAVA_VERSION=jdk-25.0.5.1+2
# Tue, 01 Dec 2026 18:41:53 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='c37879e0d08eeb1baa69fcbb7758cd455b7b1c0ceab1e2a136ccb1713c530984';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jdk_aarch64_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        ppc64le)          ESUM='cfffd074eb1fb7a7b38cae9341363c1c35094a5b5f7d49c08b406159dae65872';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jdk_ppc64le_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        s390x)          ESUM='01da4a2bbc08b3d7afb44de5bb83e2fbd838e06b83aabf3ca0204f916438e339';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jdk_s390x_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        x86_64)          ESUM='760f91b22c3efc9bd1b64ff950598231be82928cc807e30691a0e7a2995a62c0';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jdk_x64_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip; # buildkit
# Tue, 01 Dec 2026 18:41:55 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Tue, 01 Dec 2026 18:41:55 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Tue, 01 Dec 2026 18:41:55 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Tue, 01 Dec 2026 18:41:55 GMT
CMD ["jshell"]
# Tue, 01 Dec 2026 19:08:54 GMT
CMD ["gradle"]
# Tue, 01 Dec 2026 19:08:54 GMT
ENV GRADLE_HOME=/opt/gradle
# Tue, 01 Dec 2026 19:08:54 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 101 gradle     && useradd --system --gid gradle --uid 101 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Tue, 01 Dec 2026 19:08:54 GMT
VOLUME [/home/gradle/.gradle]
# Tue, 01 Dec 2026 19:08:54 GMT
WORKDIR /home/gradle
# Tue, 01 Dec 2026 19:09:04 GMT
RUN set -o errexit -o nounset     && microdnf install -y         make         curl         wget         tar                 findutils                 unzip         which                 git         git-lfs         subversion     && microdnf clean all         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which svn # buildkit
# Tue, 01 Dec 2026 19:09:04 GMT
ENV GRADLE_VERSION=9.9.3
# Tue, 01 Dec 2026 19:09:04 GMT
ARG GRADLE_DOWNLOAD_SHA256=4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
# Tue, 01 Dec 2026 19:09:07 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Tue, 01 Dec 2026 19:09:07 GMT
USER gradle
# Tue, 01 Dec 2026 19:09:08 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Tue, 01 Dec 2026 19:09:08 GMT
USER root
```

-	Layers:
	-	`sha256:ffe9628f44f92d3fbd6eb6d37ec2fdc5070b3677df264e1632311f6dce4746af`  
		Last Modified: Tue, 01 Dec 2026 01:29:49 GMT  
		Size: 35.0 MB (34984222 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:484be4d5f94a2b3be86ed7ad1e8af5c7a3e6d9db84482aced8a7baac22c4478d`  
		Last Modified: Tue, 01 Dec 2026 18:42:12 GMT  
		Size: 38.0 MB (38036502 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7ccd8bc1a292028143ecd49cecd036c79900bd059343a70dc708808c01dddf04`  
		Last Modified: Tue, 01 Dec 2026 18:42:14 GMT  
		Size: 92.6 MB (92614084 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a482f89c0ab9a3c9d8bdeb3f382c1438406898d1f09a281a662d9a63b12da6b5`  
		Last Modified: Tue, 01 Dec 2026 18:42:11 GMT  
		Size: 129.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:99951fc67d3e4cb9163d3dc6173abe8b69f7723308817d8bf6e95ab005945eb6`  
		Last Modified: Tue, 01 Dec 2026 18:42:11 GMT  
		Size: 2.5 KB (2472 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:adeeede2a1b8a9645effb3c46465a795a5301f570e8817c5ea6c8ba2b9f109c7`  
		Last Modified: Tue, 01 Dec 2026 19:09:27 GMT  
		Size: 1.6 KB (1587 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:da3632d79908fd1df65a3f198fc43a71c838fe4a53c03491468ea7791b84bdf7`  
		Last Modified: Tue, 01 Dec 2026 19:09:29 GMT  
		Size: 40.3 MB (40295736 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4983b64642ee179c50526a72255c7688c4e147b96a1aee24a7d2164a6e49af5d`  
		Last Modified: Tue, 01 Dec 2026 19:09:31 GMT  
		Size: 134.9 MB (134870632 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a5ecfda2321d3f56d770cfc56127bc5e00d975c7c3b65c01fb1d939808361fca`  
		Last Modified: Tue, 01 Dec 2026 19:09:27 GMT  
		Size: 25.6 KB (25622 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk25-ubi10` - unknown; unknown

```console
$ docker pull gradle@sha256:7cd3ecaa9d8a036eb9dad7bf9ebc56655e6a9ed00a2a3d3575343c37add2b285
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.1 MB (7079124 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3a734f273bb0e3787c3a9d8a98b249ac39adf804ef76b020cca6838516af0014`

```dockerfile
```

-	Layers:
	-	`sha256:c3fe3e5c382eec0e397ed4dacac9c7045bf98c0aff8c663a7c8685efce592e72`  
		Last Modified: Tue, 01 Dec 2026 19:09:28 GMT  
		Size: 7.1 MB (7054107 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1b70aa974b7faa056027aed32d1f9338b7b52a947ddf3080114f0a117638f912`  
		Last Modified: Tue, 01 Dec 2026 19:09:27 GMT  
		Size: 25.0 KB (25017 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:9-jdk25-ubi10` - linux; arm64 variant v8

```console
$ docker pull gradle@sha256:dc2211c764943c6fc873ecc0e695ceea1a0ee356f2fef2bb32e3f86bd3fd7155
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **337.2 MB (337245216 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:befd2a7ea38325b564d9bcf15dfab8e6d0ba148d7d1bfc381acfca9af6d0cd71`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`
-	Default Command: `["gradle"]`

```dockerfile
# Mon, 30 Nov 2026 23:55:12 GMT
LABEL maintainer="Red Hat, Inc."
# Mon, 30 Nov 2026 23:55:12 GMT
LABEL vendor="Red Hat, Inc."
# Mon, 30 Nov 2026 23:55:12 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Mon, 30 Nov 2026 23:55:12 GMT
LABEL com.redhat.component="ubi10-minimal-container"       name="ubi10/ubi-minimal"       version="10.3"       cpe="cpe:/o:redhat:enterprise_linux:10.3"       distribution-scope="public"
# Mon, 30 Nov 2026 23:55:12 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Mon, 30 Nov 2026 23:55:12 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 10."
# Mon, 30 Nov 2026 23:55:12 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Mon, 30 Nov 2026 23:55:12 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Mon, 30 Nov 2026 23:55:12 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 10 Minimal"
# Mon, 30 Nov 2026 23:55:12 GMT
LABEL io.openshift.expose-services=""
# Mon, 30 Nov 2026 23:55:12 GMT
LABEL io.openshift.tags="minimal rhel10"
# Mon, 30 Nov 2026 23:55:12 GMT
ENV container oci
# Mon, 30 Nov 2026 23:55:13 GMT
COPY dir:e2a84473a56085c160b8c4a2910a9413e76c3040e43a2b926b7675f505888ace in /      
# Mon, 30 Nov 2026 23:55:14 GMT
COPY file:5de33b5fc08b00635bccf9134a18978dba13e2250aa51838f9969515a3957847 in /etc/yum.repos.d/.      
# Mon, 30 Nov 2026 23:55:14 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 23:55:14 GMT
COPY dir:f280b9334e69ecc18cc5e38307a7ab65616dba7d3cb4d9fedc419597798d0e63 in /usr/share/buildinfo/      
# Mon, 30 Nov 2026 23:55:15 GMT
COPY dir:f280b9334e69ecc18cc5e38307a7ab65616dba7d3cb4d9fedc419597798d0e63 in /root/buildinfo/      
# Mon, 30 Nov 2026 23:55:15 GMT
LABEL "org.opencontainers.image.created"="2026-11-30T23:54:43Z" "org.opencontainers.image.revision"="ee9cb3eb15c9a144c3a025be7defba721ac720fe" "build-date"="2026-11-30T23:54:43Z" "architecture"="aarch64" "vcs-ref"="ee9cb3eb15c9a144c3a025be7defba721ac720fe" "vcs-type"="git" "release"="1796082554"org.opencontainers.image.created=2026-11-30T23:54:43Z,org.opencontainers.image.revision=ee9cb3eb15c9a144c3a025be7defba721ac720fe
# Tue, 01 Dec 2026 18:36:50 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Tue, 01 Dec 2026 18:36:50 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 01 Dec 2026 18:36:50 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Tue, 01 Dec 2026 18:36:50 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en         gnupg2     ;     microdnf clean all # buildkit
# Tue, 01 Dec 2026 18:36:50 GMT
ENV JAVA_VERSION=jdk-25.0.5.1+2
# Tue, 01 Dec 2026 18:39:25 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='c37879e0d08eeb1baa69fcbb7758cd455b7b1c0ceab1e2a136ccb1713c530984';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jdk_aarch64_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        ppc64le)          ESUM='cfffd074eb1fb7a7b38cae9341363c1c35094a5b5f7d49c08b406159dae65872';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jdk_ppc64le_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        s390x)          ESUM='01da4a2bbc08b3d7afb44de5bb83e2fbd838e06b83aabf3ca0204f916438e339';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jdk_s390x_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        x86_64)          ESUM='760f91b22c3efc9bd1b64ff950598231be82928cc807e30691a0e7a2995a62c0';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jdk_x64_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip; # buildkit
# Tue, 01 Dec 2026 18:39:26 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Tue, 01 Dec 2026 18:39:26 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Tue, 01 Dec 2026 18:39:26 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Tue, 01 Dec 2026 18:39:26 GMT
CMD ["jshell"]
# Tue, 01 Dec 2026 19:51:39 GMT
CMD ["gradle"]
# Tue, 01 Dec 2026 19:51:39 GMT
ENV GRADLE_HOME=/opt/gradle
# Tue, 01 Dec 2026 19:51:39 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 101 gradle     && useradd --system --gid gradle --uid 101 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Tue, 01 Dec 2026 19:51:39 GMT
VOLUME [/home/gradle/.gradle]
# Tue, 01 Dec 2026 19:51:39 GMT
WORKDIR /home/gradle
# Tue, 01 Dec 2026 19:51:48 GMT
RUN set -o errexit -o nounset     && microdnf install -y         make         curl         wget         tar                 findutils                 unzip         which                 git         git-lfs         subversion     && microdnf clean all         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which svn # buildkit
# Tue, 01 Dec 2026 19:51:48 GMT
ENV GRADLE_VERSION=9.9.3
# Tue, 01 Dec 2026 19:51:48 GMT
ARG GRADLE_DOWNLOAD_SHA256=4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
# Tue, 01 Dec 2026 19:51:51 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Tue, 01 Dec 2026 19:51:51 GMT
USER gradle
# Tue, 01 Dec 2026 19:51:52 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Tue, 01 Dec 2026 19:51:52 GMT
USER root
```

-	Layers:
	-	`sha256:7c6153e3c74a04c1030ee1e9ccc9d64fd7ddf77dc403175150b4e4abc6017418`  
		Last Modified: Tue, 01 Dec 2026 03:19:02 GMT  
		Size: 33.1 MB (33075627 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:845ce6081d590cdba7ab434b208d24733890ca85dceea8c075fe6c890e5e8aab`  
		Last Modified: Tue, 01 Dec 2026 18:37:10 GMT  
		Size: 38.0 MB (37958849 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ec4428099816e495bd593aa6829c41b7350d7a42bfbaaf17b17a1095f1a91a7e`  
		Last Modified: Tue, 01 Dec 2026 18:39:45 GMT  
		Size: 91.6 MB (91554913 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7942e8f3a8676018bedecb5fe2b002667e8515d7ed6e4225080763945894d7b2`  
		Last Modified: Tue, 01 Dec 2026 18:39:42 GMT  
		Size: 129.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c77291bba4f93fbdd5c104abeb018cfc25481177bb5f0856f45ef8cd58c84139`  
		Last Modified: Tue, 01 Dec 2026 18:39:42 GMT  
		Size: 2.5 KB (2470 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4a2ccef60d884ccd8a19ab21f43f33ddf137e97bc671e7e4f07bc13c8202c3aa`  
		Last Modified: Tue, 01 Dec 2026 19:52:10 GMT  
		Size: 1.6 KB (1585 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f374d953ad5557227c7c054c6080da33597476d23820a6159b934c91a89b04d3`  
		Last Modified: Tue, 01 Dec 2026 19:52:13 GMT  
		Size: 39.8 MB (39751626 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:13121d91da126b57d1c991cabd6d126b9be9b94c8ce2785c916250a22c9b5e0a`  
		Last Modified: Tue, 01 Dec 2026 19:52:14 GMT  
		Size: 134.9 MB (134870637 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e94d4813c01b88e1984852137a024f0436c69c74f64d2dd1a7649f686127013a`  
		Last Modified: Tue, 01 Dec 2026 19:52:10 GMT  
		Size: 29.3 KB (29348 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk25-ubi10` - unknown; unknown

```console
$ docker pull gradle@sha256:15f0c68c0bb96fe17c89a2ff52b9b09bc0a9674c2157e1136e5824a7b9b7b96f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.1 MB (7077622 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9f0f7c10e301897bc9c956fae4401021178d60413ec60b0b0f864333a2512a34`

```dockerfile
```

-	Layers:
	-	`sha256:f4595962e45bce434ead5782bbc814abd0a5a08b30fd80b3fd9a50ffb18db8f6`  
		Last Modified: Tue, 01 Dec 2026 19:52:10 GMT  
		Size: 7.1 MB (7052384 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5e3b0ba85e7b29dc192757a703ef57dbe2ea9bc2aec7fd7a5c3fb4bf5f8111d6`  
		Last Modified: Tue, 01 Dec 2026 19:52:10 GMT  
		Size: 25.2 KB (25238 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:9-jdk25-ubi10` - linux; ppc64le

```console
$ docker pull gradle@sha256:be49645c5e1f5e9f85f7fcc6170ae799d44c1a6fc889bfe5ce960df586dc8a8f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **346.0 MB (346007622 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:921e302dcd1b6e3ef4255e96f39a2f8c66937ea4c1d5728a6a0c52b2691f4ef1`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`
-	Default Command: `["gradle"]`

```dockerfile
# Mon, 30 Nov 2026 23:54:23 GMT
LABEL maintainer="Red Hat, Inc."
# Mon, 30 Nov 2026 23:54:23 GMT
LABEL vendor="Red Hat, Inc."
# Mon, 30 Nov 2026 23:54:23 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Mon, 30 Nov 2026 23:54:23 GMT
LABEL com.redhat.component="ubi10-minimal-container"       name="ubi10/ubi-minimal"       version="10.3"       cpe="cpe:/o:redhat:enterprise_linux:10.3"       distribution-scope="public"
# Mon, 30 Nov 2026 23:54:23 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Mon, 30 Nov 2026 23:54:23 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 10."
# Mon, 30 Nov 2026 23:54:23 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Mon, 30 Nov 2026 23:54:23 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Mon, 30 Nov 2026 23:54:23 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 10 Minimal"
# Mon, 30 Nov 2026 23:54:24 GMT
LABEL io.openshift.expose-services=""
# Mon, 30 Nov 2026 23:54:24 GMT
LABEL io.openshift.tags="minimal rhel10"
# Mon, 30 Nov 2026 23:54:24 GMT
ENV container oci
# Mon, 30 Nov 2026 23:54:24 GMT
COPY dir:d84d64a7afd3cbdb16794d1897ff199b7a0d6e31c798f056dbdc9a5d30038fe2 in /      
# Mon, 30 Nov 2026 23:54:25 GMT
COPY file:5de33b5fc08b00635bccf9134a18978dba13e2250aa51838f9969515a3957847 in /etc/yum.repos.d/.      
# Mon, 30 Nov 2026 23:54:25 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 23:54:25 GMT
COPY dir:33017c0c0f9ea10aa4fdd12a233f130dff637df8c3123c16a02777b7e5208ace in /usr/share/buildinfo/      
# Mon, 30 Nov 2026 23:54:25 GMT
COPY dir:33017c0c0f9ea10aa4fdd12a233f130dff637df8c3123c16a02777b7e5208ace in /root/buildinfo/      
# Mon, 30 Nov 2026 23:54:26 GMT
LABEL "org.opencontainers.image.created"="2026-11-30T23:54:02Z" "org.opencontainers.image.revision"="ee9cb3eb15c9a144c3a025be7defba721ac720fe" "build-date"="2026-11-30T23:54:02Z" "architecture"="ppc64le" "vcs-ref"="ee9cb3eb15c9a144c3a025be7defba721ac720fe" "vcs-type"="git" "release"="1796082554"org.opencontainers.image.created=2026-11-30T23:54:02Z,org.opencontainers.image.revision=ee9cb3eb15c9a144c3a025be7defba721ac720fe
# Tue, 01 Dec 2026 18:40:34 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Tue, 01 Dec 2026 18:40:34 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 01 Dec 2026 18:40:34 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Tue, 01 Dec 2026 18:40:34 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en         gnupg2     ;     microdnf clean all # buildkit
# Tue, 01 Dec 2026 18:40:34 GMT
ENV JAVA_VERSION=jdk-25.0.5.1+2
# Tue, 01 Dec 2026 18:49:36 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='c37879e0d08eeb1baa69fcbb7758cd455b7b1c0ceab1e2a136ccb1713c530984';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jdk_aarch64_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        ppc64le)          ESUM='cfffd074eb1fb7a7b38cae9341363c1c35094a5b5f7d49c08b406159dae65872';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jdk_ppc64le_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        s390x)          ESUM='01da4a2bbc08b3d7afb44de5bb83e2fbd838e06b83aabf3ca0204f916438e339';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jdk_s390x_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        x86_64)          ESUM='760f91b22c3efc9bd1b64ff950598231be82928cc807e30691a0e7a2995a62c0';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jdk_x64_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip; # buildkit
# Tue, 01 Dec 2026 18:49:39 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Tue, 01 Dec 2026 18:49:40 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Tue, 01 Dec 2026 18:49:40 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Tue, 01 Dec 2026 18:49:40 GMT
CMD ["jshell"]
# Tue, 01 Dec 2026 19:07:56 GMT
CMD ["gradle"]
# Tue, 01 Dec 2026 19:07:56 GMT
ENV GRADLE_HOME=/opt/gradle
# Tue, 01 Dec 2026 19:07:56 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 101 gradle     && useradd --system --gid gradle --uid 101 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Tue, 01 Dec 2026 19:07:56 GMT
VOLUME [/home/gradle/.gradle]
# Tue, 01 Dec 2026 19:07:57 GMT
WORKDIR /home/gradle
# Tue, 01 Dec 2026 19:08:27 GMT
RUN set -o errexit -o nounset     && microdnf install -y         make         curl         wget         tar                 findutils                 unzip         which                 git         git-lfs         subversion     && microdnf clean all         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which svn # buildkit
# Tue, 01 Dec 2026 19:08:27 GMT
ENV GRADLE_VERSION=9.9.3
# Tue, 01 Dec 2026 19:08:27 GMT
ARG GRADLE_DOWNLOAD_SHA256=4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
# Tue, 01 Dec 2026 19:08:33 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Tue, 01 Dec 2026 19:08:33 GMT
USER gradle
# Tue, 01 Dec 2026 19:08:35 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Tue, 01 Dec 2026 19:08:35 GMT
USER root
```

-	Layers:
	-	`sha256:e1bb2508b21b441a47b0bc8759a0109223887fa10e8e6db35357b614b0fc5f9d`  
		Last Modified: Tue, 01 Dec 2026 06:22:20 GMT  
		Size: 39.1 MB (39134864 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:277d29e60c9365e2e29abaedd6113e41426de653e81fe52110508ed931cf8e94`  
		Last Modified: Tue, 01 Dec 2026 18:41:27 GMT  
		Size: 39.8 MB (39803644 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f6ec7bf21bfdd49c62e0c8224d3e1ea71d63c05e24d6cf47f72ef3229df42b1e`  
		Last Modified: Tue, 01 Dec 2026 18:50:17 GMT  
		Size: 90.1 MB (90121462 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:509342fb5770294a6392c1bb5957f06f5f3ee4dd979cf203f76bfa09d83302f4`  
		Last Modified: Tue, 01 Dec 2026 18:50:14 GMT  
		Size: 130.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:10a6f689ce97ac805fd84ecc89f24399afb5a3f0673541e8548b01fc87b9bc4b`  
		Last Modified: Tue, 01 Dec 2026 18:50:05 GMT  
		Size: 2.5 KB (2471 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9dfe7c298791ad588448097650d8129cc9407ccf593b882230465ec6b0e0b742`  
		Last Modified: Tue, 01 Dec 2026 19:09:26 GMT  
		Size: 1.6 KB (1586 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:56f2a2f58267cc3c5fe1783505ff3d6cafa56883e49d950ecb8a27ed371c4da0`  
		Last Modified: Tue, 01 Dec 2026 19:09:29 GMT  
		Size: 42.1 MB (42072410 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c6f46158fb6f9c0818b2cbc678e5adbf7aa62e612fd78205aeffbb57ac31fb2e`  
		Last Modified: Tue, 01 Dec 2026 19:09:31 GMT  
		Size: 134.9 MB (134870640 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:531508d1ea92540507398c2bcd5e37d6543535b3322afff8b86e1cfcfbd2162b`  
		Last Modified: Tue, 01 Dec 2026 19:09:26 GMT  
		Size: 383.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk25-ubi10` - unknown; unknown

```console
$ docker pull gradle@sha256:ae5d53d12da325bf7e3536530c8cadd405a84b6e061ff13d4a4cfdbfcbe9e698
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.1 MB (7054481 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:55a17e2c7caeb6815b97e0a5d24fe143aa7ab07379b8a7afcf16c2b4b99eddbe`

```dockerfile
```

-	Layers:
	-	`sha256:7881a683c6cccb2106748d8e06ed396879acb18dc84208e0902f25d4b467d663`  
		Last Modified: Tue, 01 Dec 2026 19:09:27 GMT  
		Size: 7.0 MB (7029380 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b71f28cc53279fb9cb5f83c6de5df8a330ddb885ad7e78475bbed49b32efb8eb`  
		Last Modified: Tue, 01 Dec 2026 19:09:26 GMT  
		Size: 25.1 KB (25101 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:9-jdk25-ubi10` - linux; s390x

```console
$ docker pull gradle@sha256:5326708dfaf441e574d5de15b1be65918a619f23702b02768a267de4e3feeb3d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **338.6 MB (338649546 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e3bad2d03e172598fd0e79c89f153d50cd1f62f5a7b18dfb2c2949c2b56e4f7d`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`
-	Default Command: `["gradle"]`

```dockerfile
# Tue, 01 Dec 2026 00:03:54 GMT
LABEL maintainer="Red Hat, Inc."
# Tue, 01 Dec 2026 00:03:54 GMT
LABEL vendor="Red Hat, Inc."
# Tue, 01 Dec 2026 00:03:55 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Tue, 01 Dec 2026 00:03:55 GMT
LABEL com.redhat.component="ubi10-minimal-container"       name="ubi10/ubi-minimal"       version="10.3"       cpe="cpe:/o:redhat:enterprise_linux:10.3"       distribution-scope="public"
# Tue, 01 Dec 2026 00:03:55 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Tue, 01 Dec 2026 00:03:55 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 10."
# Tue, 01 Dec 2026 00:03:55 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 00:03:55 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 00:03:55 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 10 Minimal"
# Tue, 01 Dec 2026 00:03:55 GMT
LABEL io.openshift.expose-services=""
# Tue, 01 Dec 2026 00:03:55 GMT
LABEL io.openshift.tags="minimal rhel10"
# Tue, 01 Dec 2026 00:03:55 GMT
ENV container oci
# Tue, 01 Dec 2026 00:03:56 GMT
COPY dir:f0cc886bedfb0ec60f567f11c66f3487c29b08d615a87130b8a6525f46e4bfe8 in /      
# Tue, 01 Dec 2026 00:03:56 GMT
COPY file:5de33b5fc08b00635bccf9134a18978dba13e2250aa51838f9969515a3957847 in /etc/yum.repos.d/.      
# Tue, 01 Dec 2026 00:03:56 GMT
CMD ["/bin/bash"]
# Tue, 01 Dec 2026 00:03:57 GMT
COPY dir:1bb132fc1a441632c9a52e3cbd0b895fa67d6a63abfa3f2fbb90e30594f42f3b in /usr/share/buildinfo/      
# Tue, 01 Dec 2026 00:03:57 GMT
COPY dir:1bb132fc1a441632c9a52e3cbd0b895fa67d6a63abfa3f2fbb90e30594f42f3b in /root/buildinfo/      
# Tue, 01 Dec 2026 00:03:57 GMT
LABEL "org.opencontainers.image.created"="2026-12-01T00:02:26Z" "org.opencontainers.image.revision"="ee9cb3eb15c9a144c3a025be7defba721ac720fe" "build-date"="2026-12-01T00:02:26Z" "architecture"="s390x" "vcs-ref"="ee9cb3eb15c9a144c3a025be7defba721ac720fe" "vcs-type"="git" "release"="1796082554"org.opencontainers.image.created=2026-12-01T00:02:26Z,org.opencontainers.image.revision=ee9cb3eb15c9a144c3a025be7defba721ac720fe
# Tue, 01 Dec 2026 18:36:35 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Tue, 01 Dec 2026 18:36:35 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 01 Dec 2026 18:36:35 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Tue, 01 Dec 2026 18:36:35 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en         gnupg2     ;     microdnf clean all # buildkit
# Tue, 01 Dec 2026 18:36:35 GMT
ENV JAVA_VERSION=jdk-25.0.5.1+2
# Tue, 01 Dec 2026 18:39:12 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='c37879e0d08eeb1baa69fcbb7758cd455b7b1c0ceab1e2a136ccb1713c530984';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jdk_aarch64_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        ppc64le)          ESUM='cfffd074eb1fb7a7b38cae9341363c1c35094a5b5f7d49c08b406159dae65872';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jdk_ppc64le_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        s390x)          ESUM='01da4a2bbc08b3d7afb44de5bb83e2fbd838e06b83aabf3ca0204f916438e339';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jdk_s390x_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        x86_64)          ESUM='760f91b22c3efc9bd1b64ff950598231be82928cc807e30691a0e7a2995a62c0';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jdk_x64_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip; # buildkit
# Tue, 01 Dec 2026 18:39:14 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Tue, 01 Dec 2026 18:39:14 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Tue, 01 Dec 2026 18:39:14 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Tue, 01 Dec 2026 18:39:14 GMT
CMD ["jshell"]
# Tue, 01 Dec 2026 19:08:03 GMT
CMD ["gradle"]
# Tue, 01 Dec 2026 19:08:03 GMT
ENV GRADLE_HOME=/opt/gradle
# Tue, 01 Dec 2026 19:08:03 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 101 gradle     && useradd --system --gid gradle --uid 101 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Tue, 01 Dec 2026 19:08:03 GMT
VOLUME [/home/gradle/.gradle]
# Tue, 01 Dec 2026 19:08:03 GMT
WORKDIR /home/gradle
# Tue, 01 Dec 2026 19:08:11 GMT
RUN set -o errexit -o nounset     && microdnf install -y         make         curl         wget         tar                 findutils                 unzip         which                 git         git-lfs         subversion     && microdnf clean all         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which svn # buildkit
# Tue, 01 Dec 2026 19:08:11 GMT
ENV GRADLE_VERSION=9.9.3
# Tue, 01 Dec 2026 19:08:11 GMT
ARG GRADLE_DOWNLOAD_SHA256=4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
# Tue, 01 Dec 2026 19:08:15 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Tue, 01 Dec 2026 19:08:15 GMT
USER gradle
# Tue, 01 Dec 2026 19:08:16 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Tue, 01 Dec 2026 19:08:16 GMT
USER root
```

-	Layers:
	-	`sha256:b6d8f6ec3c57a9cf91481b2e5f49badfb993d01bc52b9f963999cd59d083eaae`  
		Last Modified: Tue, 01 Dec 2026 06:21:41 GMT  
		Size: 34.8 MB (34797144 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0d2e1f2185c04420dd3fc8a2d9a8c92991eec84a5a7904366d3afdaf4162712a`  
		Last Modified: Tue, 01 Dec 2026 18:37:09 GMT  
		Size: 38.4 MB (38424937 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:20f37841ecfafe905a5f17e03e5a3c828b84048eacf25bb0f884a0c75732c852`  
		Last Modified: Tue, 01 Dec 2026 18:39:43 GMT  
		Size: 88.1 MB (88073744 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bbedda28d41f60ec80b7343dab75cbd003540ab123dbc5255e51f931697270da`  
		Last Modified: Tue, 01 Dec 2026 18:39:40 GMT  
		Size: 130.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:792cbee5932b0c8b09f59df2519ac7b45eaa317b8e8dcf77d4bdf79eeca80fa0`  
		Last Modified: Tue, 01 Dec 2026 18:39:40 GMT  
		Size: 2.5 KB (2471 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a220a17a471768d2a8fe62f37ae8d44553d52c323611732a04f1fbb483fc4f20`  
		Last Modified: Tue, 01 Dec 2026 19:09:05 GMT  
		Size: 1.6 KB (1591 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:304d7dec12df899bd73c5b16ff708ec12ea91118c92e7b61fd3f58925b41ba68`  
		Last Modified: Tue, 01 Dec 2026 19:09:07 GMT  
		Size: 42.5 MB (42478479 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:30e5c349e178e9e928f18f44757337ae1bccee1be8a28a81ae977bf4f0a88815`  
		Last Modified: Tue, 01 Dec 2026 19:09:09 GMT  
		Size: 134.9 MB (134870642 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c163bb363b22a5fbfcee52d0ca72cb5023221e60870bd65cb2c0d2657e7d0379`  
		Last Modified: Tue, 01 Dec 2026 19:09:05 GMT  
		Size: 376.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk25-ubi10` - unknown; unknown

```console
$ docker pull gradle@sha256:5cc96c1742f7e4104c7974903fee94b2553087aa86ba616f3688141e52453bff
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.0 MB (7044862 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8bf8fba22be007bd5fb9ece0292392ff589dae5f1bbf90da8b41f0d03b687221`

```dockerfile
```

-	Layers:
	-	`sha256:2e3bf022c95611ab312adff2c551585a1c59da7bc20556b854c578c89c8a421e`  
		Last Modified: Tue, 01 Dec 2026 19:09:06 GMT  
		Size: 7.0 MB (7019847 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:186ccaef98a48b38609c658b3a4d6e5c8013d7414952e72ab9cea5c66495a071`  
		Last Modified: Tue, 01 Dec 2026 19:09:05 GMT  
		Size: 25.0 KB (25015 bytes)  
		MIME: application/vnd.in-toto+json
