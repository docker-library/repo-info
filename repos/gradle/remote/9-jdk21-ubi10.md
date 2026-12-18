## `gradle:9-jdk21-ubi10`

```console
$ docker pull gradle@sha256:42ed6c69deeb6c585f6ae9f89ba79c7df4b26d39fec53459a35b42ea39d001f1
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

### `gradle:9-jdk21-ubi10` - linux; amd64

```console
$ docker pull gradle@sha256:d86fa14ba2f114519e6d9d6f6d01afbbbe592f4c015ce62a5e0fa0d99cee71a0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **406.8 MB (406833336 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f9264fce56aa4ad1a4973dd1f095ebfc3377c527ce4efa1fa21f22f7d059ab72`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`
-	Default Command: `["gradle"]`

```dockerfile
# Thu, 17 Dec 2026 08:46:45 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Thu, 17 Dec 2026 08:46:45 GMT
LABEL maintainer="Red Hat, Inc."
# Thu, 17 Dec 2026 08:46:45 GMT
LABEL vendor="Red Hat, Inc."
# Thu, 17 Dec 2026 08:46:45 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Thu, 17 Dec 2026 08:46:46 GMT
LABEL com.redhat.component="ubi10-minimal-container"       name="ubi10/ubi-minimal"       version="10.3"       cpe="cpe:/o:redhat:enterprise_linux:10.3"       distribution-scope="public"
# Thu, 17 Dec 2026 08:46:46 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Thu, 17 Dec 2026 08:46:46 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 10."
# Thu, 17 Dec 2026 08:46:46 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 17 Dec 2026 08:46:46 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 17 Dec 2026 08:46:46 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 10 Minimal"
# Thu, 17 Dec 2026 08:46:46 GMT
LABEL io.openshift.expose-services=""
# Thu, 17 Dec 2026 08:46:46 GMT
LABEL io.openshift.tags="minimal rhel10"
# Thu, 17 Dec 2026 08:46:46 GMT
ENV container oci
# Thu, 17 Dec 2026 08:46:46 GMT
COPY dir:2847b13abda71760763cfd9fb368ba6b465ee5ad5770cec2e555eb7e81e3f114 in /      
# Thu, 17 Dec 2026 08:46:47 GMT
COPY file:5de33b5fc08b00635bccf9134a18978dba13e2250aa51838f9969515a3957847 in /etc/yum.repos.d/.      
# Thu, 17 Dec 2026 08:46:47 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 08:46:47 GMT
COPY dir:180590b4804356ccbe695cfd01a0485f448493d5f452923b210870ac80910c25 in /usr/share/buildinfo/      
# Thu, 17 Dec 2026 08:46:47 GMT
COPY dir:180590b4804356ccbe695cfd01a0485f448493d5f452923b210870ac80910c25 in /root/buildinfo/      
# Thu, 17 Dec 2026 08:46:47 GMT
LABEL "org.opencontainers.image.created"="2026-12-17T08:46:21Z" "org.opencontainers.image.revision"="7a6622f00aac7ec5bc380c5ec81692ed3d374218" "build-date"="2026-12-17T08:46:21Z" "architecture"="x86_64" "vcs-ref"="7a6622f00aac7ec5bc380c5ec81692ed3d374218" "vcs-type"="git" "release"="1797496997"org.opencontainers.image.created=2026-12-17T08:46:21Z,org.opencontainers.image.revision=7a6622f00aac7ec5bc380c5ec81692ed3d374218
# Fri, 18 Dec 2026 21:28:29 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Fri, 18 Dec 2026 21:28:29 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 18 Dec 2026 21:28:29 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Fri, 18 Dec 2026 21:28:29 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en         gnupg2     ;     microdnf clean all # buildkit
# Fri, 18 Dec 2026 21:28:29 GMT
ENV JAVA_VERSION=jdk-21.0.13.1+2
# Fri, 18 Dec 2026 21:28:37 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='8c72816a6b308842d5ed1f13e5826b69c567da4784f7238d7e800efa71fe54b1';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_aarch64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        ppc64le)          ESUM='4d3d75690785cf593002446005427bb3c61de163f2469343572cdcb0d258ed62';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_ppc64le_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        s390x)          ESUM='cb4cc8f52538c9a0e2bccdab5ea5e7cb1b14c1731e752f1f764ccc376fcb2225';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_s390x_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        x86_64)          ESUM='bb8a93f9ae6e7a693b2b721e85dbeff26ae1a77447985a8d7afcdd9c7cf6222e';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_x64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip; # buildkit
# Fri, 18 Dec 2026 21:28:38 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Fri, 18 Dec 2026 21:28:38 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Fri, 18 Dec 2026 21:28:38 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Fri, 18 Dec 2026 21:28:38 GMT
CMD ["jshell"]
# Fri, 18 Dec 2026 21:43:28 GMT
CMD ["gradle"]
# Fri, 18 Dec 2026 21:43:28 GMT
ENV GRADLE_HOME=/opt/gradle
# Fri, 18 Dec 2026 21:43:28 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 101 gradle     && useradd --system --gid gradle --uid 101 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Fri, 18 Dec 2026 21:43:28 GMT
VOLUME [/home/gradle/.gradle]
# Fri, 18 Dec 2026 21:43:29 GMT
WORKDIR /home/gradle
# Fri, 18 Dec 2026 21:43:34 GMT
RUN set -o errexit -o nounset     && microdnf install -y         make         curl-minimal         wget         tar                 findutils                 unzip         which                 git         git-lfs         subversion     && microdnf clean all         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which svn # buildkit
# Fri, 18 Dec 2026 21:43:34 GMT
ENV GRADLE_VERSION=9.9.4
# Fri, 18 Dec 2026 21:43:34 GMT
ARG GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
# Fri, 18 Dec 2026 21:43:37 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Fri, 18 Dec 2026 21:43:37 GMT
USER gradle
# Fri, 18 Dec 2026 21:43:37 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Fri, 18 Dec 2026 21:43:37 GMT
USER root
```

-	Layers:
	-	`sha256:f7e598e26ccad8d8dc720363bf07e36c206a75b636bd7e5f48306f35f03479cd`  
		Last Modified: Thu, 17 Dec 2026 11:42:00 GMT  
		Size: 35.0 MB (35011186 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1a91ff9b7eecf46d6838bb33b94f1884122ceec827884bcd0dd5af6ae248854b`  
		Last Modified: Fri, 18 Dec 2026 21:29:22 GMT  
		Size: 38.1 MB (38053540 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e2a708dd30e81073bd2a99545e88f2a7d0724f92212b4f1069b4a81210dbb6db`  
		Last Modified: Fri, 18 Dec 2026 21:29:25 GMT  
		Size: 158.4 MB (158447020 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f3a3edd1ae79cdc9be4ef4b8c5df09ed8269cfff4f8be324ac37a11b9e911b9d`  
		Last Modified: Fri, 18 Dec 2026 21:29:20 GMT  
		Size: 127.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5eeac6fedc2e8fd5d165ae6daca7689b33b3385ce0d0e7d95c899c1b6cb2f05e`  
		Last Modified: Fri, 18 Dec 2026 21:29:20 GMT  
		Size: 2.5 KB (2471 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6fbbd01dc23769dfaac9bf60a35c78f715917f502c9d6af8959219200407f3d6`  
		Last Modified: Fri, 18 Dec 2026 21:44:16 GMT  
		Size: 1.6 KB (1584 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f75b9de25f30f7935ea1a53c02398cd81f66e8a47c39c4200583cc0b3e75593a`  
		Last Modified: Fri, 18 Dec 2026 21:44:17 GMT  
		Size: 40.3 MB (40320452 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:89933c043d41b2bf4babbc43fcdba59d80ba81c87d4660f927b508a4d2ddcd2f`  
		Last Modified: Fri, 18 Dec 2026 21:44:19 GMT  
		Size: 135.0 MB (134971313 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:11bf37621d8765df87f7fc7ef73ebac4e9d6eeecd7cce0237be9f26a3e61020c`  
		Last Modified: Fri, 18 Dec 2026 21:44:16 GMT  
		Size: 25.6 KB (25611 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk21-ubi10` - unknown; unknown

```console
$ docker pull gradle@sha256:165bfe1a11ed8e629b769ac13d2f6c710bebda2ce14fb3a52f03e6defcbc400c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.4 MB (7425943 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e533b00a5cb22408b2cb24a428b17d69c2f5ac83a08853a8e212d4648a55a4c8`

```dockerfile
```

-	Layers:
	-	`sha256:a68cff46a6028d5841e3b82b903eefec5c532df13bd4afdba39676b6540f4ffc`  
		Last Modified: Fri, 18 Dec 2026 21:44:16 GMT  
		Size: 7.4 MB (7401484 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:12eb6f89ee9375b5b448ddd5ed253f55577989632f0bbea5f5b73bce6175b5eb`  
		Last Modified: Fri, 18 Dec 2026 21:44:15 GMT  
		Size: 24.5 KB (24459 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:9-jdk21-ubi10` - linux; arm64 variant v8

```console
$ docker pull gradle@sha256:ba4d409df7d762e47f314832fc69d4c1d6224ce9b5b6c7b2effd0175b7ca3e53
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **402.6 MB (402642767 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1bc92728aa4c40d38a3564fd761ab87707f7b91d251cc55f54259e25045e385d`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`
-	Default Command: `["gradle"]`

```dockerfile
# Thu, 17 Dec 2026 08:49:51 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Thu, 17 Dec 2026 08:49:51 GMT
LABEL maintainer="Red Hat, Inc."
# Thu, 17 Dec 2026 08:49:51 GMT
LABEL vendor="Red Hat, Inc."
# Thu, 17 Dec 2026 08:49:51 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Thu, 17 Dec 2026 08:49:51 GMT
LABEL com.redhat.component="ubi10-minimal-container"       name="ubi10/ubi-minimal"       version="10.3"       cpe="cpe:/o:redhat:enterprise_linux:10.3"       distribution-scope="public"
# Thu, 17 Dec 2026 08:49:51 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Thu, 17 Dec 2026 08:49:52 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 10."
# Thu, 17 Dec 2026 08:49:52 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 17 Dec 2026 08:49:52 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 17 Dec 2026 08:49:52 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 10 Minimal"
# Thu, 17 Dec 2026 08:49:52 GMT
LABEL io.openshift.expose-services=""
# Thu, 17 Dec 2026 08:49:52 GMT
LABEL io.openshift.tags="minimal rhel10"
# Thu, 17 Dec 2026 08:49:52 GMT
ENV container oci
# Thu, 17 Dec 2026 08:49:53 GMT
COPY dir:2e946d3cf8fc78881e6b163e86a45240079b3d1628d3b0d4729e6f94043550fd in /      
# Thu, 17 Dec 2026 08:49:53 GMT
COPY file:5de33b5fc08b00635bccf9134a18978dba13e2250aa51838f9969515a3957847 in /etc/yum.repos.d/.      
# Thu, 17 Dec 2026 08:49:53 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 08:49:54 GMT
COPY dir:e523e3a3d08eb61231653f7d4b77fc637ac895f91c0c0b13e3996874b2477465 in /usr/share/buildinfo/      
# Thu, 17 Dec 2026 08:49:54 GMT
COPY dir:e523e3a3d08eb61231653f7d4b77fc637ac895f91c0c0b13e3996874b2477465 in /root/buildinfo/      
# Thu, 17 Dec 2026 08:49:54 GMT
LABEL "org.opencontainers.image.created"="2026-12-17T08:49:22Z" "org.opencontainers.image.revision"="7a6622f00aac7ec5bc380c5ec81692ed3d374218" "build-date"="2026-12-17T08:49:22Z" "architecture"="aarch64" "vcs-ref"="7a6622f00aac7ec5bc380c5ec81692ed3d374218" "vcs-type"="git" "release"="1797496997"org.opencontainers.image.created=2026-12-17T08:49:22Z,org.opencontainers.image.revision=7a6622f00aac7ec5bc380c5ec81692ed3d374218
# Fri, 18 Dec 2026 21:27:33 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Fri, 18 Dec 2026 21:27:33 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 18 Dec 2026 21:27:33 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Fri, 18 Dec 2026 21:27:33 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en         gnupg2     ;     microdnf clean all # buildkit
# Fri, 18 Dec 2026 21:27:33 GMT
ENV JAVA_VERSION=jdk-21.0.13.1+2
# Fri, 18 Dec 2026 21:27:42 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='8c72816a6b308842d5ed1f13e5826b69c567da4784f7238d7e800efa71fe54b1';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_aarch64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        ppc64le)          ESUM='4d3d75690785cf593002446005427bb3c61de163f2469343572cdcb0d258ed62';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_ppc64le_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        s390x)          ESUM='cb4cc8f52538c9a0e2bccdab5ea5e7cb1b14c1731e752f1f764ccc376fcb2225';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_s390x_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        x86_64)          ESUM='bb8a93f9ae6e7a693b2b721e85dbeff26ae1a77447985a8d7afcdd9c7cf6222e';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_x64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip; # buildkit
# Fri, 18 Dec 2026 21:27:44 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Fri, 18 Dec 2026 21:27:44 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Fri, 18 Dec 2026 21:27:44 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Fri, 18 Dec 2026 21:27:44 GMT
CMD ["jshell"]
# Fri, 18 Dec 2026 21:39:53 GMT
CMD ["gradle"]
# Fri, 18 Dec 2026 21:39:53 GMT
ENV GRADLE_HOME=/opt/gradle
# Fri, 18 Dec 2026 21:39:53 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 101 gradle     && useradd --system --gid gradle --uid 101 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Fri, 18 Dec 2026 21:39:53 GMT
VOLUME [/home/gradle/.gradle]
# Fri, 18 Dec 2026 21:39:53 GMT
WORKDIR /home/gradle
# Fri, 18 Dec 2026 21:39:59 GMT
RUN set -o errexit -o nounset     && microdnf install -y         make         curl-minimal         wget         tar                 findutils                 unzip         which                 git         git-lfs         subversion     && microdnf clean all         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which svn # buildkit
# Fri, 18 Dec 2026 21:39:59 GMT
ENV GRADLE_VERSION=9.9.4
# Fri, 18 Dec 2026 21:39:59 GMT
ARG GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
# Fri, 18 Dec 2026 21:40:01 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Fri, 18 Dec 2026 21:40:01 GMT
USER gradle
# Fri, 18 Dec 2026 21:40:02 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Fri, 18 Dec 2026 21:40:02 GMT
USER root
```

-	Layers:
	-	`sha256:e9decb61565f37024b545f5d50795b848df92cee11a4189e3f1338d44e136b16`  
		Last Modified: Thu, 17 Dec 2026 11:42:01 GMT  
		Size: 33.2 MB (33179479 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:37e44f8e06656f4523ac65e34944c4325290ae42228dee81f42a466cd476029d`  
		Last Modified: Fri, 18 Dec 2026 21:28:30 GMT  
		Size: 38.0 MB (37967419 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2ca239f50f4f1834affabd8abc9bfee9512e591e803e27a7bb63f73af8bd9af7`  
		Last Modified: Fri, 18 Dec 2026 21:28:32 GMT  
		Size: 156.7 MB (156724660 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c5a42e4e36ac4dc33afa64fe926242662b06115305b9578198a5f09b896d09c2`  
		Last Modified: Fri, 18 Dec 2026 21:28:28 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:423f145a51919f13218c94d3f454dd756b79fb9e5b896a851649685c239eb71f`  
		Last Modified: Fri, 18 Dec 2026 21:28:26 GMT  
		Size: 2.5 KB (2471 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e1345f698ffb5248645dd430411505f2a2ae25cc9705a104a43fbc3c5cf54255`  
		Last Modified: Fri, 18 Dec 2026 21:41:00 GMT  
		Size: 1.6 KB (1585 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d54600778d429a855326ec2d64b991ad5bc63e7a6fbb8739689df1796d880fb1`  
		Last Modified: Fri, 18 Dec 2026 21:41:03 GMT  
		Size: 39.8 MB (39766339 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:50e251f8102aa8f375993cd5e63435460e0b006cdf4065d6095ff629cc20d0d6`  
		Last Modified: Fri, 18 Dec 2026 21:41:06 GMT  
		Size: 135.0 MB (134971313 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:213fa79e16d134aa15270db8801ff80d94cf0d16c45c646de477b4bb00fb02bb`  
		Last Modified: Fri, 18 Dec 2026 21:41:00 GMT  
		Size: 29.3 KB (29343 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk21-ubi10` - unknown; unknown

```console
$ docker pull gradle@sha256:56f95e685b82e2702d53d6cfb62fbec455c9ab40c89ad02b2f08e41bf4b41f68
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.4 MB (7424395 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2f016561b433c3ec4004908c5d44be8207dcf861863e7f793fd320d9c2f47bff`

```dockerfile
```

-	Layers:
	-	`sha256:e65945a9db9a161558966251e639d7db19260cd7f37c6cc9c179ce3718a32a4a`  
		Last Modified: Fri, 18 Dec 2026 21:41:01 GMT  
		Size: 7.4 MB (7399740 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7fbe16fadb9f4959a65d9ccf86f43be4d4f5491553777b80c52bedbdcd458a1d`  
		Last Modified: Fri, 18 Dec 2026 21:41:00 GMT  
		Size: 24.7 KB (24655 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:9-jdk21-ubi10` - linux; ppc64le

```console
$ docker pull gradle@sha256:f696e92def2cd8c589d5d800de14d694c8b187fdde172120b391087c95651901
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **413.6 MB (413620288 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cd0a6d2062fdbaae4b9886015d03e896ef328843ebdfce908bacef74cead8ae2`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`
-	Default Command: `["gradle"]`

```dockerfile
# Mon, 14 Dec 2026 06:25:13 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Mon, 14 Dec 2026 06:25:13 GMT
LABEL maintainer="Red Hat, Inc."
# Mon, 14 Dec 2026 06:25:13 GMT
LABEL vendor="Red Hat, Inc."
# Mon, 14 Dec 2026 06:25:13 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Mon, 14 Dec 2026 06:25:13 GMT
LABEL com.redhat.component="ubi10-minimal-container"       name="ubi10/ubi-minimal"       version="10.3"       cpe="cpe:/o:redhat:enterprise_linux:10.3"       distribution-scope="public"
# Mon, 14 Dec 2026 06:25:14 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Mon, 14 Dec 2026 06:25:14 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 10."
# Mon, 14 Dec 2026 06:25:14 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Mon, 14 Dec 2026 06:25:14 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Mon, 14 Dec 2026 06:25:14 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 10 Minimal"
# Mon, 14 Dec 2026 06:25:14 GMT
LABEL io.openshift.expose-services=""
# Mon, 14 Dec 2026 06:25:14 GMT
LABEL io.openshift.tags="minimal rhel10"
# Mon, 14 Dec 2026 06:25:14 GMT
ENV container oci
# Mon, 14 Dec 2026 06:25:15 GMT
COPY dir:3f04abb6284f546ccadb416cda7c24f741ee8b182a7d1c20ac7827d4651c9d3c in /      
# Mon, 14 Dec 2026 06:25:15 GMT
COPY file:5de33b5fc08b00635bccf9134a18978dba13e2250aa51838f9969515a3957847 in /etc/yum.repos.d/.      
# Mon, 14 Dec 2026 06:25:15 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 06:25:15 GMT
COPY dir:a783daf9fcc3dd81664b0702c7ac23b6a965f8bf96d8cc0b612319aa480facde in /usr/share/buildinfo/      
# Mon, 14 Dec 2026 06:25:15 GMT
COPY dir:a783daf9fcc3dd81664b0702c7ac23b6a965f8bf96d8cc0b612319aa480facde in /root/buildinfo/      
# Mon, 14 Dec 2026 06:25:16 GMT
LABEL "org.opencontainers.image.created"="2026-12-14T06:21:10Z" "org.opencontainers.image.revision"="2898f2f2eda3cd80b14c14bb24929c1dc417f0d7" "build-date"="2026-12-14T06:21:10Z" "architecture"="ppc64le" "vcs-ref"="2898f2f2eda3cd80b14c14bb24929c1dc417f0d7" "vcs-type"="git" "release"="1797228972"org.opencontainers.image.created=2026-12-14T06:21:10Z,org.opencontainers.image.revision=2898f2f2eda3cd80b14c14bb24929c1dc417f0d7
# Mon, 14 Dec 2026 21:43:28 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 14 Dec 2026 21:43:28 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 14 Dec 2026 21:43:28 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Mon, 14 Dec 2026 21:43:28 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en         gnupg2     ;     microdnf clean all # buildkit
# Mon, 14 Dec 2026 21:43:28 GMT
ENV JAVA_VERSION=jdk-21.0.13.1+2
# Mon, 14 Dec 2026 21:46:33 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='8c72816a6b308842d5ed1f13e5826b69c567da4784f7238d7e800efa71fe54b1';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_aarch64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        ppc64le)          ESUM='4d3d75690785cf593002446005427bb3c61de163f2469343572cdcb0d258ed62';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_ppc64le_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        s390x)          ESUM='cb4cc8f52538c9a0e2bccdab5ea5e7cb1b14c1731e752f1f764ccc376fcb2225';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_s390x_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        x86_64)          ESUM='bb8a93f9ae6e7a693b2b721e85dbeff26ae1a77447985a8d7afcdd9c7cf6222e';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_x64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip; # buildkit
# Mon, 14 Dec 2026 21:46:36 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Mon, 14 Dec 2026 21:46:37 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Mon, 14 Dec 2026 21:46:37 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Mon, 14 Dec 2026 21:46:37 GMT
CMD ["jshell"]
# Mon, 14 Dec 2026 22:15:00 GMT
CMD ["gradle"]
# Mon, 14 Dec 2026 22:15:00 GMT
ENV GRADLE_HOME=/opt/gradle
# Mon, 14 Dec 2026 22:15:00 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 101 gradle     && useradd --system --gid gradle --uid 101 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Mon, 14 Dec 2026 22:15:00 GMT
VOLUME [/home/gradle/.gradle]
# Mon, 14 Dec 2026 22:15:01 GMT
WORKDIR /home/gradle
# Mon, 14 Dec 2026 22:15:15 GMT
RUN set -o errexit -o nounset     && microdnf install -y         make         curl-minimal         wget         tar                 findutils                 unzip         which                 git         git-lfs         subversion     && microdnf clean all         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which svn # buildkit
# Mon, 14 Dec 2026 22:15:15 GMT
ENV GRADLE_VERSION=9.9.4
# Mon, 14 Dec 2026 22:15:15 GMT
ARG GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
# Mon, 14 Dec 2026 22:15:20 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Mon, 14 Dec 2026 22:15:20 GMT
USER gradle
# Mon, 14 Dec 2026 22:15:23 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Mon, 14 Dec 2026 22:15:23 GMT
USER root
```

-	Layers:
	-	`sha256:113a624e29253b5dce1e5dddf6d4c023479bf3ebff192527572aa4f4af26771c`  
		Last Modified: Mon, 14 Dec 2026 12:19:37 GMT  
		Size: 39.1 MB (39138757 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:216f57e829eacf010e3daf4a064b4163fd9945c393849103cbda33bc169ed42b`  
		Last Modified: Mon, 14 Dec 2026 21:44:15 GMT  
		Size: 39.8 MB (39819517 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0715c3e69d85bbbb7852a55d5626bf155808ba13c0d9e576de1e2248a06fdf89`  
		Last Modified: Mon, 14 Dec 2026 21:47:18 GMT  
		Size: 157.6 MB (157603654 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d976fbce8c017332d0b5eaee4a2249f000813331aad8918538df750ebea886f2`  
		Last Modified: Mon, 14 Dec 2026 21:47:14 GMT  
		Size: 130.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:441c5cfcf73c34da72c626f51a470829907820a4333fa57ae924339b762098c1`  
		Last Modified: Mon, 14 Dec 2026 21:47:14 GMT  
		Size: 2.5 KB (2471 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e099cdc5e2a49cf25fdd34c385763afbb06f0950eaccdc297d9ccb4413eb0670`  
		Last Modified: Mon, 14 Dec 2026 22:16:06 GMT  
		Size: 1.6 KB (1584 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f7c3a67016084994c19e0850f655350ffc5d4682474316ce989975e5115977e8`  
		Last Modified: Mon, 14 Dec 2026 22:16:08 GMT  
		Size: 42.1 MB (42082440 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0f517036bf72151100ea58e004f18ec75cc2e4f2242e24a1305c19ec7221fc13`  
		Last Modified: Mon, 14 Dec 2026 22:16:10 GMT  
		Size: 135.0 MB (134971316 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2ab63a141e7f0a60b470ccc4485027fe20d0eb96c234429c6661ab64d9ea4610`  
		Last Modified: Mon, 14 Dec 2026 22:16:06 GMT  
		Size: 387.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk21-ubi10` - unknown; unknown

```console
$ docker pull gradle@sha256:7ee15b59d915066a0b11917317848a60c0c373599c137bff1a1c4d79996a9e39
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.1 MB (7105138 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f79eff1bb6861879a6b2f210b62571f593e2981a51f0b6a3d14d3d20d07ffc00`

```dockerfile
```

-	Layers:
	-	`sha256:d9ad084ba4427fd47762fc6037771b7a25915a369ff82a05fe94b76bd6eb50f6`  
		Last Modified: Mon, 14 Dec 2026 22:16:06 GMT  
		Size: 7.1 MB (7080607 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:018bf36c2d3522b3d18078c77e521e9c78e748014ef632dd6fc58e51bbfc9d61`  
		Last Modified: Mon, 14 Dec 2026 22:16:06 GMT  
		Size: 24.5 KB (24531 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:9-jdk21-ubi10` - linux; s390x

```console
$ docker pull gradle@sha256:3325cb2652cb8f1215922f29ae0906ce296e945277e37ba8c310fb65335f2fba
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **397.7 MB (397689312 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e3db6096b3a71c2932da99f758b60051e4d88577882b156e8018ce554d931b75`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`
-	Default Command: `["gradle"]`

```dockerfile
# Thu, 17 Dec 2026 09:00:58 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Thu, 17 Dec 2026 09:00:58 GMT
LABEL maintainer="Red Hat, Inc."
# Thu, 17 Dec 2026 09:00:58 GMT
LABEL vendor="Red Hat, Inc."
# Thu, 17 Dec 2026 09:00:58 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Thu, 17 Dec 2026 09:00:58 GMT
LABEL com.redhat.component="ubi10-minimal-container"       name="ubi10/ubi-minimal"       version="10.3"       cpe="cpe:/o:redhat:enterprise_linux:10.3"       distribution-scope="public"
# Thu, 17 Dec 2026 09:00:58 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Thu, 17 Dec 2026 09:00:58 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 10."
# Thu, 17 Dec 2026 09:00:58 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 17 Dec 2026 09:00:58 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 17 Dec 2026 09:00:58 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 10 Minimal"
# Thu, 17 Dec 2026 09:00:59 GMT
LABEL io.openshift.expose-services=""
# Thu, 17 Dec 2026 09:00:59 GMT
LABEL io.openshift.tags="minimal rhel10"
# Thu, 17 Dec 2026 09:00:59 GMT
ENV container oci
# Thu, 17 Dec 2026 09:00:59 GMT
COPY dir:1ac2999b2fdc4afda4b6e21432855dd84946d43a1eb76e6e532df0728b8cb88a in /      
# Thu, 17 Dec 2026 09:01:00 GMT
COPY file:5de33b5fc08b00635bccf9134a18978dba13e2250aa51838f9969515a3957847 in /etc/yum.repos.d/.      
# Thu, 17 Dec 2026 09:01:00 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 09:01:00 GMT
COPY dir:c0af4f36d9f32c4eb612391c2b725dc69c9bb54dba592688407906974cb2f2e9 in /usr/share/buildinfo/      
# Thu, 17 Dec 2026 09:01:01 GMT
COPY dir:c0af4f36d9f32c4eb612391c2b725dc69c9bb54dba592688407906974cb2f2e9 in /root/buildinfo/      
# Thu, 17 Dec 2026 09:01:01 GMT
LABEL "org.opencontainers.image.created"="2026-12-17T08:59:44Z" "org.opencontainers.image.revision"="7a6622f00aac7ec5bc380c5ec81692ed3d374218" "build-date"="2026-12-17T08:59:44Z" "architecture"="s390x" "vcs-ref"="7a6622f00aac7ec5bc380c5ec81692ed3d374218" "vcs-type"="git" "release"="1797496997"org.opencontainers.image.created=2026-12-17T08:59:44Z,org.opencontainers.image.revision=7a6622f00aac7ec5bc380c5ec81692ed3d374218
# Fri, 18 Dec 2026 21:25:42 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Fri, 18 Dec 2026 21:25:42 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 18 Dec 2026 21:25:42 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Fri, 18 Dec 2026 21:25:42 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en         gnupg2     ;     microdnf clean all # buildkit
# Fri, 18 Dec 2026 21:25:42 GMT
ENV JAVA_VERSION=jdk-21.0.13.1+2
# Fri, 18 Dec 2026 21:28:42 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='8c72816a6b308842d5ed1f13e5826b69c567da4784f7238d7e800efa71fe54b1';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_aarch64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        ppc64le)          ESUM='4d3d75690785cf593002446005427bb3c61de163f2469343572cdcb0d258ed62';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_ppc64le_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        s390x)          ESUM='cb4cc8f52538c9a0e2bccdab5ea5e7cb1b14c1731e752f1f764ccc376fcb2225';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_s390x_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        x86_64)          ESUM='bb8a93f9ae6e7a693b2b721e85dbeff26ae1a77447985a8d7afcdd9c7cf6222e';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_x64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip; # buildkit
# Fri, 18 Dec 2026 21:28:44 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Fri, 18 Dec 2026 21:28:44 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Fri, 18 Dec 2026 21:28:44 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Fri, 18 Dec 2026 21:28:44 GMT
CMD ["jshell"]
# Fri, 18 Dec 2026 21:41:14 GMT
CMD ["gradle"]
# Fri, 18 Dec 2026 21:41:14 GMT
ENV GRADLE_HOME=/opt/gradle
# Fri, 18 Dec 2026 21:41:14 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 101 gradle     && useradd --system --gid gradle --uid 101 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Fri, 18 Dec 2026 21:41:14 GMT
VOLUME [/home/gradle/.gradle]
# Fri, 18 Dec 2026 21:41:14 GMT
WORKDIR /home/gradle
# Fri, 18 Dec 2026 21:41:21 GMT
RUN set -o errexit -o nounset     && microdnf install -y         make         curl-minimal         wget         tar                 findutils                 unzip         which                 git         git-lfs         subversion     && microdnf clean all         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which svn # buildkit
# Fri, 18 Dec 2026 21:41:21 GMT
ENV GRADLE_VERSION=9.9.4
# Fri, 18 Dec 2026 21:41:21 GMT
ARG GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
# Fri, 18 Dec 2026 21:41:24 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Fri, 18 Dec 2026 21:41:24 GMT
USER gradle
# Fri, 18 Dec 2026 21:41:25 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Fri, 18 Dec 2026 21:41:25 GMT
USER root
```

-	Layers:
	-	`sha256:8b75360a3b0cd3dd7f4b2b699532ca7fa68fd7b5b00179f3448d8dc37e732841`  
		Last Modified: Thu, 17 Dec 2026 12:26:37 GMT  
		Size: 34.9 MB (34869700 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3ce4c4e305a8fc54371dc71531670bbde55097a97c84398634b705942cb0aec9`  
		Last Modified: Fri, 18 Dec 2026 21:26:55 GMT  
		Size: 38.4 MB (38437832 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:de1a08e2c0d00af46cc9a14fedd8ffc25763bb9466d3473548394437ee7d1626`  
		Last Modified: Fri, 18 Dec 2026 21:29:35 GMT  
		Size: 146.9 MB (146910135 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bc76e93ba0922fb9a7162648d89e46db5cecf35d274217be17f215f4908a5caa`  
		Last Modified: Fri, 18 Dec 2026 21:29:33 GMT  
		Size: 129.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7c9041e3354b4c7fdd35d9a6be1c55c9cda6941b11a7096d127ec7eb3beedbf7`  
		Last Modified: Fri, 18 Dec 2026 21:29:33 GMT  
		Size: 2.5 KB (2470 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b37c95e843b8356686e65e2642fdb17071320d2d3a1ff568ae95196b3b2c2afd`  
		Last Modified: Fri, 18 Dec 2026 21:42:23 GMT  
		Size: 1.6 KB (1583 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7e08d30a932686019e6a79561dd0c52271413294021af16e531be2fd4bb3cb64`  
		Last Modified: Fri, 18 Dec 2026 21:42:26 GMT  
		Size: 42.5 MB (42495737 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2f0fe033c8da1a94d32b2026a1f1e747c0a083f2ca3c4fc10de4cdad4f0a7331`  
		Last Modified: Fri, 18 Dec 2026 21:42:28 GMT  
		Size: 135.0 MB (134971316 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5ef4f9b9d2921431d3515d26f525ba2c9c70309f78b90402ade2e69712cfce74`  
		Last Modified: Fri, 18 Dec 2026 21:42:24 GMT  
		Size: 378.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk21-ubi10` - unknown; unknown

```console
$ docker pull gradle@sha256:24889a9c2110de53d1bc2041f87331d3e32f9ee353da5a08ec603fd1552c7874
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.4 MB (7405342 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b4dbf9f210bb6cd3b6f6b383eb7470ca1e6e02f5c6cefdcc50686eb343be51cc`

```dockerfile
```

-	Layers:
	-	`sha256:2f73c00ff0ed0919ea7e38e31ea07243cf03703c90c5ce005ea7ee4f5befbe1b`  
		Last Modified: Fri, 18 Dec 2026 21:42:25 GMT  
		Size: 7.4 MB (7380885 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7e8d7423957896fbc3e3ae12f8aeea177a3ef24e410ec7ae371be3ae0039d6b8`  
		Last Modified: Fri, 18 Dec 2026 21:42:24 GMT  
		Size: 24.5 KB (24457 bytes)  
		MIME: application/vnd.in-toto+json
