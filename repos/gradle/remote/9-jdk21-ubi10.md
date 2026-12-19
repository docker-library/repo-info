## `gradle:9-jdk21-ubi10`

```console
$ docker pull gradle@sha256:7269a479ca71429ece64104ea1e95e2c11704a6c3deba079ebc05585982e1af4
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
$ docker pull gradle@sha256:6a42f83f1884bc76382ec528e0207eb436630f2f07c0494bfb6436b16748e619
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **413.6 MB (413634146 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d5a0f78df6f1b0110718e69067042ecc89d3a650d49e853f14533ff7ca356377`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`
-	Default Command: `["gradle"]`

```dockerfile
# Thu, 17 Dec 2026 09:02:12 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Thu, 17 Dec 2026 09:02:12 GMT
LABEL maintainer="Red Hat, Inc."
# Thu, 17 Dec 2026 09:02:12 GMT
LABEL vendor="Red Hat, Inc."
# Thu, 17 Dec 2026 09:02:13 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Thu, 17 Dec 2026 09:02:13 GMT
LABEL com.redhat.component="ubi10-minimal-container"       name="ubi10/ubi-minimal"       version="10.3"       cpe="cpe:/o:redhat:enterprise_linux:10.3"       distribution-scope="public"
# Thu, 17 Dec 2026 09:02:13 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Thu, 17 Dec 2026 09:02:13 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 10."
# Thu, 17 Dec 2026 09:02:13 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 17 Dec 2026 09:02:14 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 17 Dec 2026 09:02:14 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 10 Minimal"
# Thu, 17 Dec 2026 09:02:14 GMT
LABEL io.openshift.expose-services=""
# Thu, 17 Dec 2026 09:02:14 GMT
LABEL io.openshift.tags="minimal rhel10"
# Thu, 17 Dec 2026 09:02:15 GMT
ENV container oci
# Thu, 17 Dec 2026 09:02:19 GMT
COPY dir:fb52d1e8871fb639490fb7bbe1467812eda7b0b2e75f01e4fa9db84e625dbe3a in /      
# Thu, 17 Dec 2026 09:02:20 GMT
COPY file:5de33b5fc08b00635bccf9134a18978dba13e2250aa51838f9969515a3957847 in /etc/yum.repos.d/.      
# Thu, 17 Dec 2026 09:02:20 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 09:02:22 GMT
COPY dir:4ec1d4853825253f7c3cf315faee120cb8515692ee9f21fe73ba69c702efd49b in /usr/share/buildinfo/      
# Thu, 17 Dec 2026 09:02:23 GMT
COPY dir:4ec1d4853825253f7c3cf315faee120cb8515692ee9f21fe73ba69c702efd49b in /root/buildinfo/      
# Thu, 17 Dec 2026 09:02:24 GMT
LABEL "org.opencontainers.image.created"="2026-12-17T09:00:32Z" "org.opencontainers.image.revision"="7a6622f00aac7ec5bc380c5ec81692ed3d374218" "build-date"="2026-12-17T09:00:32Z" "architecture"="ppc64le" "vcs-ref"="7a6622f00aac7ec5bc380c5ec81692ed3d374218" "vcs-type"="git" "release"="1797496997"org.opencontainers.image.created=2026-12-17T09:00:32Z,org.opencontainers.image.revision=7a6622f00aac7ec5bc380c5ec81692ed3d374218
# Fri, 18 Dec 2026 21:25:52 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Fri, 18 Dec 2026 21:25:52 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 18 Dec 2026 21:25:52 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Fri, 18 Dec 2026 21:25:52 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en         gnupg2     ;     microdnf clean all # buildkit
# Fri, 18 Dec 2026 21:25:52 GMT
ENV JAVA_VERSION=jdk-21.0.13.1+2
# Fri, 18 Dec 2026 21:36:30 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='8c72816a6b308842d5ed1f13e5826b69c567da4784f7238d7e800efa71fe54b1';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_aarch64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        ppc64le)          ESUM='4d3d75690785cf593002446005427bb3c61de163f2469343572cdcb0d258ed62';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_ppc64le_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        s390x)          ESUM='cb4cc8f52538c9a0e2bccdab5ea5e7cb1b14c1731e752f1f764ccc376fcb2225';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_s390x_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        x86_64)          ESUM='bb8a93f9ae6e7a693b2b721e85dbeff26ae1a77447985a8d7afcdd9c7cf6222e';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_x64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip; # buildkit
# Fri, 18 Dec 2026 21:36:34 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Fri, 18 Dec 2026 21:36:34 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Fri, 18 Dec 2026 21:36:34 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Fri, 18 Dec 2026 21:36:34 GMT
CMD ["jshell"]
# Fri, 18 Dec 2026 22:07:40 GMT
CMD ["gradle"]
# Fri, 18 Dec 2026 22:07:40 GMT
ENV GRADLE_HOME=/opt/gradle
# Fri, 18 Dec 2026 22:07:40 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 101 gradle     && useradd --system --gid gradle --uid 101 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Fri, 18 Dec 2026 22:07:40 GMT
VOLUME [/home/gradle/.gradle]
# Fri, 18 Dec 2026 22:07:41 GMT
WORKDIR /home/gradle
# Fri, 18 Dec 2026 22:07:58 GMT
RUN set -o errexit -o nounset     && microdnf install -y         make         curl-minimal         wget         tar                 findutils                 unzip         which                 git         git-lfs         subversion     && microdnf clean all         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which svn # buildkit
# Fri, 18 Dec 2026 22:07:58 GMT
ENV GRADLE_VERSION=9.9.4
# Fri, 18 Dec 2026 22:07:58 GMT
ARG GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
# Fri, 18 Dec 2026 22:08:05 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Fri, 18 Dec 2026 22:08:05 GMT
USER gradle
# Fri, 18 Dec 2026 22:08:07 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Fri, 18 Dec 2026 22:08:07 GMT
USER root
```

-	Layers:
	-	`sha256:967e83f8ea369bfe7d9ad2bb241d83a5536a622e23948610dc17aac914b38f38`  
		Last Modified: Thu, 17 Dec 2026 12:26:45 GMT  
		Size: 39.1 MB (39148776 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:06b33837eaebfe7158333234babea1ccd1b5eea8a337c81cb7bca7d8d900a9cb`  
		Last Modified: Fri, 18 Dec 2026 21:27:41 GMT  
		Size: 39.8 MB (39812123 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:68fefc948eda1d31ba0d4171070805360c0de9c16881b312cc120dc2c0f186f0`  
		Last Modified: Fri, 18 Dec 2026 21:38:16 GMT  
		Size: 157.6 MB (157603621 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:525b3232543eccf2201ef292101b1099eddd67ee7717fb7cccaa21b972a6623b`  
		Last Modified: Fri, 18 Dec 2026 21:38:12 GMT  
		Size: 130.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ed4bd8242048dd0d03a2b4fe2a3a243143313bb439f3cba8fefe38e9674d83d1`  
		Last Modified: Fri, 18 Dec 2026 21:38:13 GMT  
		Size: 2.5 KB (2472 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8c9250089c9daa8d47b16978020db01e907a5836c0373cad6611e3ec02385a94`  
		Last Modified: Fri, 18 Dec 2026 22:09:52 GMT  
		Size: 1.6 KB (1587 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eab75b576076601c67987803dc5f14f7b18771d62c62b84db1b7dea8706b9fa1`  
		Last Modified: Fri, 18 Dec 2026 22:09:54 GMT  
		Size: 42.1 MB (42093711 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:85d2563396c1b238cdf8ae54a6c8e19774804bb8422c2202c63c0d0815a56e63`  
		Last Modified: Fri, 18 Dec 2026 22:09:56 GMT  
		Size: 135.0 MB (134971315 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c73ef55dceeb4823ef2d97ca338bafe9880a73cdcaab73003bec847c0ec95a3e`  
		Last Modified: Fri, 18 Dec 2026 22:09:52 GMT  
		Size: 379.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk21-ubi10` - unknown; unknown

```console
$ docker pull gradle@sha256:9b4611c432890947efc91c832157ace8aec7af29068474139e08aed13e8260b3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.4 MB (7416289 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:543051cefad71b49f6180296749b062d3b8b48f2857e89d8bac74782e0fb4eab`

```dockerfile
```

-	Layers:
	-	`sha256:7b0612e4004241eef5989960c666f900e023dfed58ab2e3ad5f54a6b09c03f7a`  
		Last Modified: Fri, 18 Dec 2026 22:09:52 GMT  
		Size: 7.4 MB (7391758 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:f3a9807cc2696973ba7d73253b0a5a9735a8175cf7009339c6c879674e64a3b8`  
		Last Modified: Fri, 18 Dec 2026 22:09:52 GMT  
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
