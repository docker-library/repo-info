## `gradle:8-jdk21-ubi9`

```console
$ docker pull gradle@sha256:4a82a1bba7316da12af50b863f4c3848f526181c04f0789727e07553aae59548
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

### `gradle:8-jdk21-ubi9` - linux; amd64

```console
$ docker pull gradle@sha256:117829ad93ee68a0c4141a9ae940c4e7a5128e33783b249ca93bfe77189848ce
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **404.3 MB (404292671 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:efc768579598b8e3faee5b52d3659a96b608d346bd19fc9b29055b1bb570b1a4`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`
-	Default Command: `["gradle"]`

```dockerfile
# Tue, 01 Dec 2026 21:34:34 GMT
LABEL maintainer="Red Hat, Inc."
# Tue, 01 Dec 2026 21:34:34 GMT
LABEL vendor="Red Hat, Inc."
# Tue, 01 Dec 2026 21:34:34 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Tue, 01 Dec 2026 21:34:34 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Tue, 01 Dec 2026 21:34:34 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Tue, 01 Dec 2026 21:34:34 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Tue, 01 Dec 2026 21:34:34 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 21:34:34 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 21:34:34 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Tue, 01 Dec 2026 21:34:34 GMT
LABEL io.openshift.expose-services=""
# Tue, 01 Dec 2026 21:34:34 GMT
LABEL io.openshift.tags="minimal rhel9"
# Tue, 01 Dec 2026 21:34:34 GMT
ENV container oci
# Tue, 01 Dec 2026 21:34:35 GMT
COPY dir:cefea1640d0cd83c49def4d0e273690664ab18d6cc555c6b6ac5c59329f13d3e in /      
# Tue, 01 Dec 2026 21:34:35 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Tue, 01 Dec 2026 21:34:35 GMT
CMD ["/bin/bash"]
# Tue, 01 Dec 2026 21:34:35 GMT
COPY dir:877b0093d6a5ad61a08e41aa06499ccc2ae5b34be4292b8d85cf877cc3a40721 in /usr/share/buildinfo/      
# Tue, 01 Dec 2026 21:34:35 GMT
COPY dir:877b0093d6a5ad61a08e41aa06499ccc2ae5b34be4292b8d85cf877cc3a40721 in /root/buildinfo/      
# Tue, 01 Dec 2026 21:34:36 GMT
LABEL "org.opencontainers.image.created"="2026-12-01T21:34:11Z" "org.opencontainers.image.revision"="145ee2bf4de5901056839f18b4fbc0cd018b3110" "build-date"="2026-12-01T21:34:11Z" "architecture"="x86_64" "vcs-ref"="145ee2bf4de5901056839f18b4fbc0cd018b3110" "vcs-type"="git" "release"="1796160797"org.opencontainers.image.created=2026-12-01T21:34:11Z,org.opencontainers.image.revision=145ee2bf4de5901056839f18b4fbc0cd018b3110
# Wed, 02 Dec 2026 19:57:24 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 19:57:24 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 19:57:24 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Wed, 02 Dec 2026 19:57:24 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en     ;     microdnf clean all # buildkit
# Wed, 02 Dec 2026 19:57:24 GMT
ENV JAVA_VERSION=jdk-21.0.13.1+2
# Wed, 02 Dec 2026 19:57:30 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='8c72816a6b308842d5ed1f13e5826b69c567da4784f7238d7e800efa71fe54b1';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_aarch64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        ppc64le)          ESUM='4d3d75690785cf593002446005427bb3c61de163f2469343572cdcb0d258ed62';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_ppc64le_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        s390x)          ESUM='cb4cc8f52538c9a0e2bccdab5ea5e7cb1b14c1731e752f1f764ccc376fcb2225';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_s390x_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        x86_64)          ESUM='bb8a93f9ae6e7a693b2b721e85dbeff26ae1a77447985a8d7afcdd9c7cf6222e';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_x64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip; # buildkit
# Wed, 02 Dec 2026 19:57:32 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Wed, 02 Dec 2026 19:57:32 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Wed, 02 Dec 2026 19:57:32 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Wed, 02 Dec 2026 19:57:32 GMT
CMD ["jshell"]
# Wed, 02 Dec 2026 20:10:03 GMT
CMD ["gradle"]
# Wed, 02 Dec 2026 20:10:03 GMT
ENV GRADLE_HOME=/opt/gradle
# Wed, 02 Dec 2026 20:10:03 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 101 gradle     && useradd --system --gid gradle --uid 101 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Wed, 02 Dec 2026 20:10:03 GMT
VOLUME [/home/gradle/.gradle]
# Wed, 02 Dec 2026 20:10:03 GMT
WORKDIR /home/gradle
# Wed, 02 Dec 2026 20:10:11 GMT
RUN set -o errexit -o nounset     && microdnf install -y         make         curl-minimal         wget         tar                 findutils                 unzip         which                 git         git-lfs         subversion     && microdnf clean all         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which svn # buildkit
# Wed, 02 Dec 2026 20:10:11 GMT
ENV GRADLE_VERSION=8.14.8
# Wed, 02 Dec 2026 20:10:11 GMT
ARG GRADLE_DOWNLOAD_SHA256=94da89692fc3ca6d2d0ce6bb48548762ea0f1897ba444286f5c7f3759c7af651
# Wed, 02 Dec 2026 20:10:14 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=94da89692fc3ca6d2d0ce6bb48548762ea0f1897ba444286f5c7f3759c7af651
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Wed, 02 Dec 2026 20:10:14 GMT
USER gradle
# Wed, 02 Dec 2026 20:10:15 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=94da89692fc3ca6d2d0ce6bb48548762ea0f1897ba444286f5c7f3759c7af651
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Wed, 02 Dec 2026 20:10:15 GMT
USER root
```

-	Layers:
	-	`sha256:37e6ece709553a41a568adc6b7d6d403df708d1face1f93b2dc00120a1047c16`  
		Last Modified: Tue, 01 Dec 2026 22:44:16 GMT  
		Size: 40.7 MB (40661795 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4dee29d57db578595b79194860056e72f8f8a31042e5730113faf5b9d0a813d4`  
		Last Modified: Wed, 02 Dec 2026 19:57:49 GMT  
		Size: 27.7 MB (27655896 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6cb1190ac7ed5c3a04a45bfdcc93fdcc664858f8b77515f88100297d724f1cc4`  
		Last Modified: Wed, 02 Dec 2026 19:57:52 GMT  
		Size: 158.4 MB (158446956 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:37eeb072bbaa5e987a29cd2c83d519943f2768a6923e239db05eea89bcabd66e`  
		Last Modified: Wed, 02 Dec 2026 19:57:47 GMT  
		Size: 127.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cbbfba61dfdc979360fe7e98a30711bb2a901fad55631f5d275e068daaae9aad`  
		Last Modified: Wed, 02 Dec 2026 19:57:47 GMT  
		Size: 2.5 KB (2470 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5449f687f60761cd68bae8bf917af827fa363788d27c7567615620add788caef`  
		Last Modified: Wed, 02 Dec 2026 20:10:32 GMT  
		Size: 1.7 KB (1715 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a0d6303d21042b6b3151eb250df2591518795ef7acf6521a1ad36a4c9c0a924d`  
		Last Modified: Wed, 02 Dec 2026 20:10:34 GMT  
		Size: 38.0 MB (37969461 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:042be104de9837224094383dbcf865285ce023f08fa0d594994d6df5352a3424`  
		Last Modified: Wed, 02 Dec 2026 20:10:36 GMT  
		Size: 139.5 MB (139499313 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:959b5e91effdf136fc5e9c2ef151e5c705c820776a1a2443272576f9970107cb`  
		Last Modified: Wed, 02 Dec 2026 20:10:32 GMT  
		Size: 54.9 KB (54906 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:8-jdk21-ubi9` - unknown; unknown

```console
$ docker pull gradle@sha256:17ea407bdc146960837f133d27a7987d0421dd36a85f2acba1ce55386f199599
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5420225 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bf95a24d3d8908f6cba53167c0a63c4bb3b352b80e91ed9325a7052b37df4e76`

```dockerfile
```

-	Layers:
	-	`sha256:14ccb5620beb4336461e9b19aced6df5785859bd807d8135d6238b93910598ec`  
		Last Modified: Wed, 02 Dec 2026 20:10:32 GMT  
		Size: 5.4 MB (5396341 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:39e534e99d27907b4e92e3d65cbf90626e64b001d05547e3e69b95cbe3416fbb`  
		Last Modified: Wed, 02 Dec 2026 20:10:32 GMT  
		Size: 23.9 KB (23884 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:8-jdk21-ubi9` - linux; arm64 variant v8

```console
$ docker pull gradle@sha256:859796916483c08dd03d5252762db958cd6fd9fe061f5c5b31e8cc4c5f155a09
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **400.4 MB (400354392 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c9bc78edb63b70902a5eea6504c9249f60fd87cdf361ce46595e004fe9aeb5a9`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`
-	Default Command: `["gradle"]`

```dockerfile
# Tue, 01 Dec 2026 21:36:27 GMT
LABEL maintainer="Red Hat, Inc."
# Tue, 01 Dec 2026 21:36:27 GMT
LABEL vendor="Red Hat, Inc."
# Tue, 01 Dec 2026 21:36:27 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Tue, 01 Dec 2026 21:36:27 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Tue, 01 Dec 2026 21:36:27 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Tue, 01 Dec 2026 21:36:27 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Tue, 01 Dec 2026 21:36:27 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 21:36:27 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 21:36:27 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Tue, 01 Dec 2026 21:36:27 GMT
LABEL io.openshift.expose-services=""
# Tue, 01 Dec 2026 21:36:27 GMT
LABEL io.openshift.tags="minimal rhel9"
# Tue, 01 Dec 2026 21:36:27 GMT
ENV container oci
# Tue, 01 Dec 2026 21:36:29 GMT
COPY dir:200dc58724adb187a6619a367a1d93bd80017990a771b394d66154ae2fbfab55 in /      
# Tue, 01 Dec 2026 21:36:29 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Tue, 01 Dec 2026 21:36:29 GMT
CMD ["/bin/bash"]
# Tue, 01 Dec 2026 21:36:29 GMT
COPY dir:c33ade21aa68008547b334989b4486efbcb45914f3222ecbb96170fe8a73a6dc in /usr/share/buildinfo/      
# Tue, 01 Dec 2026 21:36:30 GMT
COPY dir:c33ade21aa68008547b334989b4486efbcb45914f3222ecbb96170fe8a73a6dc in /root/buildinfo/      
# Tue, 01 Dec 2026 21:36:30 GMT
LABEL "org.opencontainers.image.created"="2026-12-01T21:35:56Z" "org.opencontainers.image.revision"="145ee2bf4de5901056839f18b4fbc0cd018b3110" "build-date"="2026-12-01T21:35:56Z" "architecture"="aarch64" "vcs-ref"="145ee2bf4de5901056839f18b4fbc0cd018b3110" "vcs-type"="git" "release"="1796160797"org.opencontainers.image.created=2026-12-01T21:35:56Z,org.opencontainers.image.revision=145ee2bf4de5901056839f18b4fbc0cd018b3110
# Wed, 02 Dec 2026 19:54:31 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 19:54:31 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 19:54:31 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Wed, 02 Dec 2026 19:54:31 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en     ;     microdnf clean all # buildkit
# Wed, 02 Dec 2026 19:54:31 GMT
ENV JAVA_VERSION=jdk-21.0.13.1+2
# Wed, 02 Dec 2026 19:55:12 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='8c72816a6b308842d5ed1f13e5826b69c567da4784f7238d7e800efa71fe54b1';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_aarch64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        ppc64le)          ESUM='4d3d75690785cf593002446005427bb3c61de163f2469343572cdcb0d258ed62';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_ppc64le_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        s390x)          ESUM='cb4cc8f52538c9a0e2bccdab5ea5e7cb1b14c1731e752f1f764ccc376fcb2225';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_s390x_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        x86_64)          ESUM='bb8a93f9ae6e7a693b2b721e85dbeff26ae1a77447985a8d7afcdd9c7cf6222e';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_x64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip; # buildkit
# Wed, 02 Dec 2026 19:55:13 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Wed, 02 Dec 2026 19:55:13 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Wed, 02 Dec 2026 19:55:13 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Wed, 02 Dec 2026 19:55:13 GMT
CMD ["jshell"]
# Wed, 02 Dec 2026 20:08:22 GMT
CMD ["gradle"]
# Wed, 02 Dec 2026 20:08:22 GMT
ENV GRADLE_HOME=/opt/gradle
# Wed, 02 Dec 2026 20:08:22 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 101 gradle     && useradd --system --gid gradle --uid 101 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Wed, 02 Dec 2026 20:08:22 GMT
VOLUME [/home/gradle/.gradle]
# Wed, 02 Dec 2026 20:08:22 GMT
WORKDIR /home/gradle
# Wed, 02 Dec 2026 20:08:32 GMT
RUN set -o errexit -o nounset     && microdnf install -y         make         curl-minimal         wget         tar                 findutils                 unzip         which                 git         git-lfs         subversion     && microdnf clean all         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which svn # buildkit
# Wed, 02 Dec 2026 20:08:32 GMT
ENV GRADLE_VERSION=8.14.8
# Wed, 02 Dec 2026 20:08:32 GMT
ARG GRADLE_DOWNLOAD_SHA256=94da89692fc3ca6d2d0ce6bb48548762ea0f1897ba444286f5c7f3759c7af651
# Wed, 02 Dec 2026 20:08:35 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=94da89692fc3ca6d2d0ce6bb48548762ea0f1897ba444286f5c7f3759c7af651
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Wed, 02 Dec 2026 20:08:35 GMT
USER gradle
# Wed, 02 Dec 2026 20:08:36 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=94da89692fc3ca6d2d0ce6bb48548762ea0f1897ba444286f5c7f3759c7af651
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Wed, 02 Dec 2026 20:08:36 GMT
USER root
```

-	Layers:
	-	`sha256:fe6ecc6aec5b275a2ab37dee9b2f1dc169506894a6dfd8862c2cebe9eb6f1670`  
		Last Modified: Wed, 02 Dec 2026 00:15:13 GMT  
		Size: 38.7 MB (38742815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5af10df8373367335bbb4bdd3ef40712725c5a173b84e730405b5d1bad2c594d`  
		Last Modified: Wed, 02 Dec 2026 19:54:56 GMT  
		Size: 28.1 MB (28089511 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d23279309e678fc7797279e3f550ea5380b969c949991b46eac320d77813a06c`  
		Last Modified: Wed, 02 Dec 2026 19:55:33 GMT  
		Size: 156.7 MB (156724630 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c29ab08a9a265fe29dffd0439f7eaa284c2c84866cbdaadc64b166d94d45063c`  
		Last Modified: Wed, 02 Dec 2026 19:55:30 GMT  
		Size: 129.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6826e0fa11112a959c7e5f14f5ec8edb956032745bcd13cd25fdd7b44960560f`  
		Last Modified: Wed, 02 Dec 2026 19:55:30 GMT  
		Size: 2.5 KB (2470 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8683153e843505ed7502f1fd252af8289e8fb667b082ea0b9620f23f38da1a07`  
		Last Modified: Wed, 02 Dec 2026 20:08:53 GMT  
		Size: 1.7 KB (1711 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:73e9af6d8b8ac7de49959b54c977bcd3c37553a88491589347f8d2853da49396`  
		Last Modified: Wed, 02 Dec 2026 20:08:55 GMT  
		Size: 37.2 MB (37234262 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a51ca566baa2bbf620990da77085401f3509ebe1df81a38bb64c40d71007b41a`  
		Last Modified: Wed, 02 Dec 2026 20:08:57 GMT  
		Size: 139.5 MB (139499313 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a509ce0d0ea31112dc7ab65d90185d68697339c8f086331c72b2963cc2840ac1`  
		Last Modified: Wed, 02 Dec 2026 20:08:53 GMT  
		Size: 59.5 KB (59519 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:8-jdk21-ubi9` - unknown; unknown

```console
$ docker pull gradle@sha256:c8565283851ca7858df2ceefdf3af65e386a2554a49155759704f201e0889700
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5417986 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dcdab29e691e46c10fbfb84c3aeafbfb6b4b7500ff3d2fb8dda6f8f824adad57`

```dockerfile
```

-	Layers:
	-	`sha256:237da65642544c50d9e8ea126520428d1e96c9fc45fca2bbcdeaded7ccf5edda`  
		Last Modified: Wed, 02 Dec 2026 20:08:53 GMT  
		Size: 5.4 MB (5393965 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d98d22007bf614ceab5ba37f415dd5c4d1a4baa9d4444de1346f64560cff32a3`  
		Last Modified: Wed, 02 Dec 2026 20:08:53 GMT  
		Size: 24.0 KB (24021 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:8-jdk21-ubi9` - linux; ppc64le

```console
$ docker pull gradle@sha256:de45432fcdf8365b4f1a626cbdf59e183e3b4fd7d95604bfec7aaeae8e902f01
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **411.5 MB (411493954 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f05c31525d9a980faf9afe38e97cd41f2a9d65fbc2d2f61f50783c9685fa9f67`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`
-	Default Command: `["gradle"]`

```dockerfile
# Tue, 01 Dec 2026 21:37:22 GMT
LABEL maintainer="Red Hat, Inc."
# Tue, 01 Dec 2026 21:37:22 GMT
LABEL vendor="Red Hat, Inc."
# Tue, 01 Dec 2026 21:37:22 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Tue, 01 Dec 2026 21:37:22 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Tue, 01 Dec 2026 21:37:22 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Tue, 01 Dec 2026 21:37:22 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Tue, 01 Dec 2026 21:37:22 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 21:37:22 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 21:37:22 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Tue, 01 Dec 2026 21:37:22 GMT
LABEL io.openshift.expose-services=""
# Tue, 01 Dec 2026 21:37:22 GMT
LABEL io.openshift.tags="minimal rhel9"
# Tue, 01 Dec 2026 21:37:23 GMT
ENV container oci
# Tue, 01 Dec 2026 21:37:23 GMT
COPY dir:5016add4d2f8f2c9f05ff50c0b7b8a7e45c87ae377726f7084d31d5eb4390772 in /      
# Tue, 01 Dec 2026 21:37:24 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Tue, 01 Dec 2026 21:37:24 GMT
CMD ["/bin/bash"]
# Tue, 01 Dec 2026 21:37:24 GMT
COPY dir:63cc0b191cbb742f57631c403210eaab679d6b7c2fcfbc7d231b79c7877ab564 in /usr/share/buildinfo/      
# Tue, 01 Dec 2026 21:37:24 GMT
COPY dir:63cc0b191cbb742f57631c403210eaab679d6b7c2fcfbc7d231b79c7877ab564 in /root/buildinfo/      
# Tue, 01 Dec 2026 21:37:25 GMT
LABEL "org.opencontainers.image.created"="2026-12-01T21:37:00Z" "org.opencontainers.image.revision"="145ee2bf4de5901056839f18b4fbc0cd018b3110" "build-date"="2026-12-01T21:37:00Z" "architecture"="ppc64le" "vcs-ref"="145ee2bf4de5901056839f18b4fbc0cd018b3110" "vcs-type"="git" "release"="1796160797"org.opencontainers.image.created=2026-12-01T21:37:00Z,org.opencontainers.image.revision=145ee2bf4de5901056839f18b4fbc0cd018b3110
# Wed, 02 Dec 2026 19:52:52 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 19:52:52 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 19:52:52 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Wed, 02 Dec 2026 19:52:52 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en     ;     microdnf clean all # buildkit
# Wed, 02 Dec 2026 19:52:52 GMT
ENV JAVA_VERSION=jdk-21.0.13.1+2
# Wed, 02 Dec 2026 19:59:16 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='8c72816a6b308842d5ed1f13e5826b69c567da4784f7238d7e800efa71fe54b1';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_aarch64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        ppc64le)          ESUM='4d3d75690785cf593002446005427bb3c61de163f2469343572cdcb0d258ed62';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_ppc64le_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        s390x)          ESUM='cb4cc8f52538c9a0e2bccdab5ea5e7cb1b14c1731e752f1f764ccc376fcb2225';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_s390x_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        x86_64)          ESUM='bb8a93f9ae6e7a693b2b721e85dbeff26ae1a77447985a8d7afcdd9c7cf6222e';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_x64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip; # buildkit
# Wed, 02 Dec 2026 19:59:20 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Wed, 02 Dec 2026 19:59:21 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Wed, 02 Dec 2026 19:59:21 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Wed, 02 Dec 2026 19:59:21 GMT
CMD ["jshell"]
# Wed, 02 Dec 2026 20:55:22 GMT
CMD ["gradle"]
# Wed, 02 Dec 2026 20:55:22 GMT
ENV GRADLE_HOME=/opt/gradle
# Wed, 02 Dec 2026 20:55:22 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 101 gradle     && useradd --system --gid gradle --uid 101 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Wed, 02 Dec 2026 20:55:22 GMT
VOLUME [/home/gradle/.gradle]
# Wed, 02 Dec 2026 20:55:22 GMT
WORKDIR /home/gradle
# Wed, 02 Dec 2026 20:55:43 GMT
RUN set -o errexit -o nounset     && microdnf install -y         make         curl-minimal         wget         tar                 findutils                 unzip         which                 git         git-lfs         subversion     && microdnf clean all         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which svn # buildkit
# Wed, 02 Dec 2026 20:55:43 GMT
ENV GRADLE_VERSION=8.14.8
# Wed, 02 Dec 2026 20:55:43 GMT
ARG GRADLE_DOWNLOAD_SHA256=94da89692fc3ca6d2d0ce6bb48548762ea0f1897ba444286f5c7f3759c7af651
# Wed, 02 Dec 2026 20:58:25 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=94da89692fc3ca6d2d0ce6bb48548762ea0f1897ba444286f5c7f3759c7af651
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Wed, 02 Dec 2026 20:58:25 GMT
USER gradle
# Wed, 02 Dec 2026 20:58:27 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=94da89692fc3ca6d2d0ce6bb48548762ea0f1897ba444286f5c7f3759c7af651
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Wed, 02 Dec 2026 20:58:27 GMT
USER root
```

-	Layers:
	-	`sha256:ee79b787962d7bbe9d3ac3a09796a1096317192716bef39003059af1cf123111`  
		Last Modified: Wed, 02 Dec 2026 00:15:37 GMT  
		Size: 45.1 MB (45055537 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b0044f00bfcedf7b74e6f05986d34317ed0a49fe11a9ab57a11d4def2a03176b`  
		Last Modified: Wed, 02 Dec 2026 19:53:49 GMT  
		Size: 30.1 MB (30080960 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7a70389a3bbd8130216b6c7d96ecdacd348c2c711458b38121eecc374233c3e0`  
		Last Modified: Wed, 02 Dec 2026 20:00:13 GMT  
		Size: 157.6 MB (157603617 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:027c260abb16614490f8fcc29ba4949acada41f55837460a7edb7fa3d193d3c9`  
		Last Modified: Wed, 02 Dec 2026 20:00:08 GMT  
		Size: 129.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:42f9cbb4e9f5ac32da94ac12f9b6e44c7377ba931fde63e466732e30488f3188`  
		Last Modified: Wed, 02 Dec 2026 20:00:09 GMT  
		Size: 2.5 KB (2472 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c143ea9033df3c25bbf176c1179aee826a139d758122c7f5a8b3ce631132de05`  
		Last Modified: Wed, 02 Dec 2026 20:56:38 GMT  
		Size: 1.7 KB (1720 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5f74e31789f95f686bd93ce0a54081036c98188ff3f67bc2dc0d29aa003f045e`  
		Last Modified: Wed, 02 Dec 2026 20:56:40 GMT  
		Size: 39.2 MB (39215149 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:769f5a17af3dcdfdbc4af6e99808cf156ce155f0d6e0715b623e031d5e9d4126`  
		Last Modified: Wed, 02 Dec 2026 20:59:06 GMT  
		Size: 139.5 MB (139499323 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d35780c3a4b3b8f86f5a163d3c70a03e146ab2721b4fa450d42a584cee5f83ac`  
		Last Modified: Wed, 02 Dec 2026 20:59:03 GMT  
		Size: 35.0 KB (35015 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:8-jdk21-ubi9` - unknown; unknown

```console
$ docker pull gradle@sha256:0307587cec7a9204fcd87d77b024261d15a6c641a9b9c850519634649b68dce5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5414620 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:25149ab1590f80a2d711a0fa1b9a1c1d42d84bd0c8517e7e12dbec2e4b011b80`

```dockerfile
```

-	Layers:
	-	`sha256:bb97c63a99ae9141cda10f42f0cfbac89e79d4d70cfd62c7bd5352ded8c774d0`  
		Last Modified: Wed, 02 Dec 2026 20:59:03 GMT  
		Size: 5.4 MB (5390674 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:cbfda9463bf49e3f936e532d4754b5dda97e14101c211b9ae097ad2df3be88de`  
		Last Modified: Wed, 02 Dec 2026 20:59:02 GMT  
		Size: 23.9 KB (23946 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:8-jdk21-ubi9` - linux; s390x

```console
$ docker pull gradle@sha256:0ad5829a675b2ad803887f8b19523a9d83b6957a2c7512e34b6e02fc1a0d6fc5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **390.4 MB (390398270 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:28f63e020aafbf63f45b4bb529b0d73d708a5f51d9fc2a23a07d2170e42e3739`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`
-	Default Command: `["gradle"]`

```dockerfile
# Tue, 01 Dec 2026 21:42:15 GMT
LABEL maintainer="Red Hat, Inc."
# Tue, 01 Dec 2026 21:42:15 GMT
LABEL vendor="Red Hat, Inc."
# Tue, 01 Dec 2026 21:42:15 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Tue, 01 Dec 2026 21:42:15 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Tue, 01 Dec 2026 21:42:15 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Tue, 01 Dec 2026 21:42:15 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Tue, 01 Dec 2026 21:42:15 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 21:42:15 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 21:42:15 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Tue, 01 Dec 2026 21:42:15 GMT
LABEL io.openshift.expose-services=""
# Tue, 01 Dec 2026 21:42:15 GMT
LABEL io.openshift.tags="minimal rhel9"
# Tue, 01 Dec 2026 21:42:15 GMT
ENV container oci
# Tue, 01 Dec 2026 21:42:16 GMT
COPY dir:2338dc94941f441be80bf2bb2aef690c413a0ac835aa836d74a79cec92049341 in /      
# Tue, 01 Dec 2026 21:42:16 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Tue, 01 Dec 2026 21:42:16 GMT
CMD ["/bin/bash"]
# Tue, 01 Dec 2026 21:42:17 GMT
COPY dir:45461fd3cae8ce67640d9131b2b48cb00ba84f1783d582f663274b86b75c4570 in /usr/share/buildinfo/      
# Tue, 01 Dec 2026 21:42:17 GMT
COPY dir:45461fd3cae8ce67640d9131b2b48cb00ba84f1783d582f663274b86b75c4570 in /root/buildinfo/      
# Tue, 01 Dec 2026 21:42:17 GMT
LABEL "org.opencontainers.image.created"="2026-12-01T21:41:25Z" "org.opencontainers.image.revision"="145ee2bf4de5901056839f18b4fbc0cd018b3110" "build-date"="2026-12-01T21:41:25Z" "architecture"="s390x" "vcs-ref"="145ee2bf4de5901056839f18b4fbc0cd018b3110" "vcs-type"="git" "release"="1796160797"org.opencontainers.image.created=2026-12-01T21:41:25Z,org.opencontainers.image.revision=145ee2bf4de5901056839f18b4fbc0cd018b3110
# Wed, 02 Dec 2026 19:52:45 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 19:52:45 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 19:52:45 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Wed, 02 Dec 2026 19:52:45 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en     ;     microdnf clean all # buildkit
# Wed, 02 Dec 2026 19:52:45 GMT
ENV JAVA_VERSION=jdk-21.0.13.1+2
# Wed, 02 Dec 2026 19:54:56 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='8c72816a6b308842d5ed1f13e5826b69c567da4784f7238d7e800efa71fe54b1';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_aarch64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        ppc64le)          ESUM='4d3d75690785cf593002446005427bb3c61de163f2469343572cdcb0d258ed62';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_ppc64le_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        s390x)          ESUM='cb4cc8f52538c9a0e2bccdab5ea5e7cb1b14c1731e752f1f764ccc376fcb2225';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_s390x_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        x86_64)          ESUM='bb8a93f9ae6e7a693b2b721e85dbeff26ae1a77447985a8d7afcdd9c7cf6222e';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_x64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip; # buildkit
# Wed, 02 Dec 2026 19:54:58 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Wed, 02 Dec 2026 19:54:59 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Wed, 02 Dec 2026 19:54:59 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Wed, 02 Dec 2026 19:54:59 GMT
CMD ["jshell"]
# Wed, 02 Dec 2026 20:08:33 GMT
CMD ["gradle"]
# Wed, 02 Dec 2026 20:08:33 GMT
ENV GRADLE_HOME=/opt/gradle
# Wed, 02 Dec 2026 20:08:33 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 101 gradle     && useradd --system --gid gradle --uid 101 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Wed, 02 Dec 2026 20:08:33 GMT
VOLUME [/home/gradle/.gradle]
# Wed, 02 Dec 2026 20:08:34 GMT
WORKDIR /home/gradle
# Wed, 02 Dec 2026 20:08:53 GMT
RUN set -o errexit -o nounset     && microdnf install -y         make         curl-minimal         wget         tar                 findutils                 unzip         which                 git         git-lfs         subversion     && microdnf clean all         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which svn # buildkit
# Wed, 02 Dec 2026 20:08:53 GMT
ENV GRADLE_VERSION=8.14.8
# Wed, 02 Dec 2026 20:08:53 GMT
ARG GRADLE_DOWNLOAD_SHA256=94da89692fc3ca6d2d0ce6bb48548762ea0f1897ba444286f5c7f3759c7af651
# Wed, 02 Dec 2026 20:10:15 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=94da89692fc3ca6d2d0ce6bb48548762ea0f1897ba444286f5c7f3759c7af651
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Wed, 02 Dec 2026 20:10:15 GMT
USER gradle
# Wed, 02 Dec 2026 20:10:16 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=94da89692fc3ca6d2d0ce6bb48548762ea0f1897ba444286f5c7f3759c7af651
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Wed, 02 Dec 2026 20:10:16 GMT
USER root
```

-	Layers:
	-	`sha256:15e5984013c41367309520f32ab9a78194940d84ebfb13c24de8234fa07412ce`  
		Last Modified: Wed, 02 Dec 2026 00:15:26 GMT  
		Size: 38.7 MB (38701367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:22fac7d7257a4229c75d7a3ef91df7ca7a481c367d6c97afdaa6c1c4571708e7`  
		Last Modified: Wed, 02 Dec 2026 19:53:37 GMT  
		Size: 27.7 MB (27685305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3526108684fffb8835b67e158d00f6a2d07f5ff056f372e4d1a7968dd6da25cb`  
		Last Modified: Wed, 02 Dec 2026 19:55:31 GMT  
		Size: 146.9 MB (146910103 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a2421a69528b8d9eeb0781872c19bfcb68fde59962bcd2228f5643423ede30c5`  
		Last Modified: Wed, 02 Dec 2026 19:55:27 GMT  
		Size: 130.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6412bbd100b193e1946c3cca4766276cb3e4ba7865be072331fab149e942eba2`  
		Last Modified: Wed, 02 Dec 2026 19:55:27 GMT  
		Size: 2.5 KB (2471 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7b460f160af0593fd71db77eb57ef11ab93502e0936cdcfea0a71a0133d2900c`  
		Last Modified: Wed, 02 Dec 2026 20:09:45 GMT  
		Size: 1.7 KB (1717 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f1674c30731fc287a8b88cb58b77c70cfc0f55fe50153686fa1b815f21248a1c`  
		Last Modified: Wed, 02 Dec 2026 20:09:47 GMT  
		Size: 37.6 MB (37562817 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f759798e67de91945f19cc8da0b382582d99de2999eb1b66b349ceb34322d5cd`  
		Last Modified: Wed, 02 Dec 2026 20:10:51 GMT  
		Size: 139.5 MB (139499317 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cd870ede945c89c1dab482b9d9446299d51e2684f808b18e84d690cf6cf78998`  
		Last Modified: Wed, 02 Dec 2026 20:10:48 GMT  
		Size: 35.0 KB (35011 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:8-jdk21-ubi9` - unknown; unknown

```console
$ docker pull gradle@sha256:32040fcd5dfc0d0c3704615ddf045e7d52c842f03fe577b17c7ba3994860551a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5403802 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b7237da200b57970d4eef9a545334da090dd6598108a1873200b24f46ea3b591`

```dockerfile
```

-	Layers:
	-	`sha256:ea2ec8db29a5fc4a2233251492a1ab4cdad9f1515a1622b16513199cd4753c94`  
		Last Modified: Wed, 02 Dec 2026 20:10:48 GMT  
		Size: 5.4 MB (5379918 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0679c88be9967cc6d5961141a4abb44017ae3eb50bd512137f8bdd4e9faac566`  
		Last Modified: Wed, 02 Dec 2026 20:10:48 GMT  
		Size: 23.9 KB (23884 bytes)  
		MIME: application/vnd.in-toto+json
