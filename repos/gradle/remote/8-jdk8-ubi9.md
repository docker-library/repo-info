## `gradle:8-jdk8-ubi9`

```console
$ docker pull gradle@sha256:3c57b5f39084e183cb3318b4709023145033a83cb777002164b4e1b27f6afa25
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 6
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown
	-	linux; ppc64le
	-	unknown; unknown

### `gradle:8-jdk8-ubi9` - linux; amd64

```console
$ docker pull gradle@sha256:9a59dd4a28dcf08e7d2895b81554f96c0ee1c0b302f1e1af944014be12f00bc7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **301.1 MB (301056432 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:83b81b1ff4bfee7d2e8cdd77ac80f6e3ecf01ff738b6eaed96b9d87f1f8226c8`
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
# Wed, 02 Dec 2026 19:55:54 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 19:55:54 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 19:55:54 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Wed, 02 Dec 2026 19:55:54 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en     ;     microdnf clean all # buildkit
# Wed, 02 Dec 2026 19:55:54 GMT
ENV JAVA_VERSION=jdk8u514-b01
# Wed, 02 Dec 2026 19:55:58 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='41e3284f630ba8d3543e7f7395ae433406bedff926c23ce70a97373aa8930f92';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_aarch64_linux_hotspot_8u514b01.tar.gz';          ;;        ppc64le)          ESUM='75c11f9a1d6dff3748d12f214405883b6271f1fde02e582a0816306a67ba6ff1';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_ppc64le_linux_hotspot_8u514b01.tar.gz';          ;;        x86_64)          ESUM='27eda854481d20806d918b30cdd417c6bed4fd15882e24f3595dc8ae7fb5d095';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_x64_linux_hotspot_8u514b01.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/src.zip; # buildkit
# Wed, 02 Dec 2026 19:55:59 GMT
RUN set -eux;     echo "Verifying install ...";     echo "javac -version"; javac -version;     echo "java -version"; java -version;     echo "Complete." # buildkit
# Wed, 02 Dec 2026 19:55:59 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Wed, 02 Dec 2026 19:55:59 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Wed, 02 Dec 2026 20:10:05 GMT
CMD ["gradle"]
# Wed, 02 Dec 2026 20:10:05 GMT
ENV GRADLE_HOME=/opt/gradle
# Wed, 02 Dec 2026 20:10:05 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 101 gradle     && useradd --system --gid gradle --uid 101 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Wed, 02 Dec 2026 20:10:05 GMT
VOLUME [/home/gradle/.gradle]
# Wed, 02 Dec 2026 20:10:05 GMT
WORKDIR /home/gradle
# Wed, 02 Dec 2026 20:10:13 GMT
RUN set -o errexit -o nounset     && microdnf install -y         make         curl-minimal         wget         tar                 findutils                 unzip         which                 git         git-lfs         subversion     && microdnf clean all         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which svn # buildkit
# Wed, 02 Dec 2026 20:10:13 GMT
ENV GRADLE_VERSION=8.14.8
# Wed, 02 Dec 2026 20:10:13 GMT
ARG GRADLE_DOWNLOAD_SHA256=94da89692fc3ca6d2d0ce6bb48548762ea0f1897ba444286f5c7f3759c7af651
# Wed, 02 Dec 2026 20:10:16 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=94da89692fc3ca6d2d0ce6bb48548762ea0f1897ba444286f5c7f3759c7af651
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Wed, 02 Dec 2026 20:10:16 GMT
USER gradle
# Wed, 02 Dec 2026 20:10:17 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=94da89692fc3ca6d2d0ce6bb48548762ea0f1897ba444286f5c7f3759c7af651
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Wed, 02 Dec 2026 20:10:17 GMT
USER root
```

-	Layers:
	-	`sha256:37e6ece709553a41a568adc6b7d6d403df708d1face1f93b2dc00120a1047c16`  
		Last Modified: Tue, 01 Dec 2026 22:44:16 GMT  
		Size: 40.7 MB (40661795 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4773e968b989ae68487a6e8dc3e40c864593112e005dfe6411e84063f257152b`  
		Last Modified: Wed, 02 Dec 2026 19:56:12 GMT  
		Size: 27.7 MB (27655972 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ed22da319b0967456a88aee181965031aa300f7aed76f68feaf97f3342f7ff9b`  
		Last Modified: Wed, 02 Dec 2026 19:56:13 GMT  
		Size: 55.2 MB (55210688 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3edbd7b810f39c1cd6bd7154914765f02489651e9f7b07358c746ae048e32293`  
		Last Modified: Wed, 02 Dec 2026 19:56:11 GMT  
		Size: 127.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:20333e21caff9950d4ba95a10b203e609e20be1bf5dce84393a256fda6f0a467`  
		Last Modified: Wed, 02 Dec 2026 19:56:11 GMT  
		Size: 2.5 KB (2490 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:96b90ef316ca90cf96d762d4acbbfb6f5aaa8b57a583d87096257a74553df26b`  
		Last Modified: Wed, 02 Dec 2026 20:10:31 GMT  
		Size: 1.7 KB (1714 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1343d94093fe643d1ffdc164920b77447ae4e3da88ce46b10b1e3f513299f6c3`  
		Last Modified: Wed, 02 Dec 2026 20:10:33 GMT  
		Size: 38.0 MB (37969399 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2c5475f5ad3686ca7dcc7047794e37751fbdeef1f8d1e49d843b00b5c7b224e1`  
		Last Modified: Wed, 02 Dec 2026 20:10:35 GMT  
		Size: 139.5 MB (139499312 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:712c938e98fab3a44f0a5ed232499c8140a98cc6108f070452e4bacb3e613fca`  
		Last Modified: Wed, 02 Dec 2026 20:10:31 GMT  
		Size: 54.9 KB (54903 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:8-jdk8-ubi9` - unknown; unknown

```console
$ docker pull gradle@sha256:53e48e6d511c026c7090ccca1d2a421b410f5dbf89a9588148a5b2eb37d71376
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.5 MB (5539896 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6b6ba8feae1228cb73d6cd717e84022962e70da276057520c49146fe6fef1aa6`

```dockerfile
```

-	Layers:
	-	`sha256:4fff52a12e5bf288e7a6167dc56c1b55c08eb4ccb9e9592b6cd5f70e39aa08f6`  
		Last Modified: Wed, 02 Dec 2026 20:10:31 GMT  
		Size: 5.5 MB (5515443 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:613453cd5598d88a53fde141b2a029a0e883e397a6dc87e9dff7ff012f7077c7`  
		Last Modified: Wed, 02 Dec 2026 20:10:31 GMT  
		Size: 24.5 KB (24453 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:8-jdk8-ubi9` - linux; arm64 variant v8

```console
$ docker pull gradle@sha256:013a4041a584c95a0085c37ba93627f580e82b4f9de1e45fee00f7e066da888f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **297.9 MB (297937193 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e0d13dd8f033c2d28623cc30070a0130d4a6c770c699ee2a38a34124d8c32fda`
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
# Wed, 02 Dec 2026 19:54:21 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 02 Dec 2026 19:54:21 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 02 Dec 2026 19:54:21 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Wed, 02 Dec 2026 19:54:21 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en     ;     microdnf clean all # buildkit
# Wed, 02 Dec 2026 19:54:21 GMT
ENV JAVA_VERSION=jdk8u514-b01
# Wed, 02 Dec 2026 19:54:26 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='41e3284f630ba8d3543e7f7395ae433406bedff926c23ce70a97373aa8930f92';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_aarch64_linux_hotspot_8u514b01.tar.gz';          ;;        ppc64le)          ESUM='75c11f9a1d6dff3748d12f214405883b6271f1fde02e582a0816306a67ba6ff1';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_ppc64le_linux_hotspot_8u514b01.tar.gz';          ;;        x86_64)          ESUM='27eda854481d20806d918b30cdd417c6bed4fd15882e24f3595dc8ae7fb5d095';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_x64_linux_hotspot_8u514b01.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/src.zip; # buildkit
# Wed, 02 Dec 2026 19:54:26 GMT
RUN set -eux;     echo "Verifying install ...";     echo "javac -version"; javac -version;     echo "java -version"; java -version;     echo "Complete." # buildkit
# Wed, 02 Dec 2026 19:54:26 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Wed, 02 Dec 2026 19:54:26 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Wed, 02 Dec 2026 20:08:29 GMT
CMD ["gradle"]
# Wed, 02 Dec 2026 20:08:29 GMT
ENV GRADLE_HOME=/opt/gradle
# Wed, 02 Dec 2026 20:08:29 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 101 gradle     && useradd --system --gid gradle --uid 101 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Wed, 02 Dec 2026 20:08:29 GMT
VOLUME [/home/gradle/.gradle]
# Wed, 02 Dec 2026 20:08:29 GMT
WORKDIR /home/gradle
# Wed, 02 Dec 2026 20:08:38 GMT
RUN set -o errexit -o nounset     && microdnf install -y         make         curl-minimal         wget         tar                 findutils                 unzip         which                 git         git-lfs         subversion     && microdnf clean all         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which svn # buildkit
# Wed, 02 Dec 2026 20:08:38 GMT
ENV GRADLE_VERSION=8.14.8
# Wed, 02 Dec 2026 20:08:38 GMT
ARG GRADLE_DOWNLOAD_SHA256=94da89692fc3ca6d2d0ce6bb48548762ea0f1897ba444286f5c7f3759c7af651
# Wed, 02 Dec 2026 20:08:41 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=94da89692fc3ca6d2d0ce6bb48548762ea0f1897ba444286f5c7f3759c7af651
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Wed, 02 Dec 2026 20:08:41 GMT
USER gradle
# Wed, 02 Dec 2026 20:08:42 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=94da89692fc3ca6d2d0ce6bb48548762ea0f1897ba444286f5c7f3759c7af651
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Wed, 02 Dec 2026 20:08:42 GMT
USER root
```

-	Layers:
	-	`sha256:fe6ecc6aec5b275a2ab37dee9b2f1dc169506894a6dfd8862c2cebe9eb6f1670`  
		Last Modified: Wed, 02 Dec 2026 00:15:13 GMT  
		Size: 38.7 MB (38742815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:813ac0dd193a306aaaad061966cf8439ca9451113ae598bda8f623d29369d34f`  
		Last Modified: Wed, 02 Dec 2026 19:54:40 GMT  
		Size: 28.1 MB (28089572 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:343f5127653a114ed3e7b97fe291c2dfa0127ea719a0c6c0ffa19f11c303e8fa`  
		Last Modified: Wed, 02 Dec 2026 19:54:42 GMT  
		Size: 54.3 MB (54306982 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a8e454f5885fe7b4065956327d5161005469aa9769fc7e155a9ad3a902d7808d`  
		Last Modified: Wed, 02 Dec 2026 19:54:38 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c7e84103adb52855b43dcccfa8469135c79fc7d324a7f5aee371f9d6952053a7`  
		Last Modified: Wed, 02 Dec 2026 19:54:39 GMT  
		Size: 2.5 KB (2490 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b5f375ab642f493f2a0f99a766c96648b462946ec1424f72ad3451f7791f99e2`  
		Last Modified: Wed, 02 Dec 2026 20:08:58 GMT  
		Size: 1.7 KB (1716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ca7c4665c1d0b023f902fa999139e770774e3a7d2347f2ed08390dc4ab6a1004`  
		Last Modified: Wed, 02 Dec 2026 20:09:00 GMT  
		Size: 37.2 MB (37234605 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8bdbe231380395552fa9727464446a348bea942127b8d2c5f84e7a9b70c13fbe`  
		Last Modified: Wed, 02 Dec 2026 20:09:03 GMT  
		Size: 139.5 MB (139499319 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2e2f599ab451a00944ba12b5aa44cc30ffdc605c1fa6ccfa348c517bd7f6b4fa`  
		Last Modified: Wed, 02 Dec 2026 20:08:57 GMT  
		Size: 59.5 KB (59536 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:8-jdk8-ubi9` - unknown; unknown

```console
$ docker pull gradle@sha256:2dd4e34ce18e28903aa1ceebec8520eb57e3263f647655c1838f04e4e1760b19
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.5 MB (5538441 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c07347435d560d4cb492d4c468bc47d75e9fc0fa75de4a7338a8d13d1f0e72a1`

```dockerfile
```

-	Layers:
	-	`sha256:ea3447a7e64d8eb96eec1593b25ff48ac181511ade9b94159efe3691d1821e4f`  
		Last Modified: Wed, 02 Dec 2026 20:08:58 GMT  
		Size: 5.5 MB (5513791 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:abc7a896e86c602d8ed1950aa5c48493b41f9d484f01907d9d520ea2908226a0`  
		Last Modified: Wed, 02 Dec 2026 20:08:58 GMT  
		Size: 24.6 KB (24650 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:8-jdk8-ubi9` - linux; ppc64le

```console
$ docker pull gradle@sha256:f8b7cee262add1547239a5cf6feaa2ee42789a30ff6a6534ddc54e85157da6c8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **306.6 MB (306597320 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8970a9c98ce01e061120435c280fbb0464d7507492cd63dececf60e02e961763`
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
ENV JAVA_VERSION=jdk8u514-b01
# Wed, 02 Dec 2026 19:53:06 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='41e3284f630ba8d3543e7f7395ae433406bedff926c23ce70a97373aa8930f92';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_aarch64_linux_hotspot_8u514b01.tar.gz';          ;;        ppc64le)          ESUM='75c11f9a1d6dff3748d12f214405883b6271f1fde02e582a0816306a67ba6ff1';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_ppc64le_linux_hotspot_8u514b01.tar.gz';          ;;        x86_64)          ESUM='27eda854481d20806d918b30cdd417c6bed4fd15882e24f3595dc8ae7fb5d095';          BINARY_URL='https://github.com/adoptium/temurin8-binaries/releases/download/jdk8u514-b01/OpenJDK8U-jdk_x64_linux_hotspot_8u514b01.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/src.zip; # buildkit
# Wed, 02 Dec 2026 19:53:08 GMT
RUN set -eux;     echo "Verifying install ...";     echo "javac -version"; javac -version;     echo "java -version"; java -version;     echo "Complete." # buildkit
# Wed, 02 Dec 2026 19:53:09 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Wed, 02 Dec 2026 19:53:09 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Wed, 02 Dec 2026 20:59:27 GMT
CMD ["gradle"]
# Wed, 02 Dec 2026 20:59:27 GMT
ENV GRADLE_HOME=/opt/gradle
# Wed, 02 Dec 2026 20:59:27 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 101 gradle     && useradd --system --gid gradle --uid 101 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Wed, 02 Dec 2026 20:59:27 GMT
VOLUME [/home/gradle/.gradle]
# Wed, 02 Dec 2026 20:59:27 GMT
WORKDIR /home/gradle
# Wed, 02 Dec 2026 20:59:44 GMT
RUN set -o errexit -o nounset     && microdnf install -y         make         curl-minimal         wget         tar                 findutils                 unzip         which                 git         git-lfs         subversion     && microdnf clean all         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which svn # buildkit
# Wed, 02 Dec 2026 20:59:44 GMT
ENV GRADLE_VERSION=8.14.8
# Wed, 02 Dec 2026 20:59:44 GMT
ARG GRADLE_DOWNLOAD_SHA256=94da89692fc3ca6d2d0ce6bb48548762ea0f1897ba444286f5c7f3759c7af651
# Wed, 02 Dec 2026 20:59:48 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=94da89692fc3ca6d2d0ce6bb48548762ea0f1897ba444286f5c7f3759c7af651
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Wed, 02 Dec 2026 20:59:48 GMT
USER gradle
# Wed, 02 Dec 2026 20:59:51 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=94da89692fc3ca6d2d0ce6bb48548762ea0f1897ba444286f5c7f3759c7af651
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Wed, 02 Dec 2026 20:59:51 GMT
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
	-	`sha256:b6d26b0213218fb983516868c49d46be8abb41ee47d509a57556a9d564e8feee`  
		Last Modified: Wed, 02 Dec 2026 19:53:50 GMT  
		Size: 52.7 MB (52707030 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:704676d529642237d27361877fafa07eed15c1c4b5e2beb40ae012db8839ef72`  
		Last Modified: Wed, 02 Dec 2026 19:53:47 GMT  
		Size: 126.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6ed493b0a4602c4205bda8465ce0f0e977b9e54633231cb14cde405c4be30609`  
		Last Modified: Wed, 02 Dec 2026 19:53:49 GMT  
		Size: 2.5 KB (2490 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48d0b286d3d520f027a0e4d06864c0ab0ca961b2723480d6febdf11f8f4b9171`  
		Last Modified: Wed, 02 Dec 2026 21:00:28 GMT  
		Size: 1.7 KB (1726 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d692accd7456dedcf8a413daea471a5be5dbc7a62af887afc7b81c646e09f592`  
		Last Modified: Wed, 02 Dec 2026 21:00:30 GMT  
		Size: 39.2 MB (39215099 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c1c1c02799809da7d146cb0f127be2475be31a8f0aceddca3fe8b4c689979c0f`  
		Last Modified: Wed, 02 Dec 2026 21:00:32 GMT  
		Size: 139.5 MB (139499315 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:524f0d3e8daf06bf9379981b2019746f0750acfec7bc3ac8b1ffd3122fce3217`  
		Last Modified: Wed, 02 Dec 2026 21:00:28 GMT  
		Size: 35.0 KB (35005 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:8-jdk8-ubi9` - unknown; unknown

```console
$ docker pull gradle@sha256:b242da63e64701ff62f719679f7eb602add2cab6dd204fd15985da8e78dc2700
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.5 MB (5536156 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5a4c0ce58a2b026c24f3f3be1c88ea2c0bdeabdadda95774702fe8ae0d1448a0`

```dockerfile
```

-	Layers:
	-	`sha256:c9c7ea775782de37425fd3892740856b231e6f7063b6f380f868528187426324`  
		Last Modified: Wed, 02 Dec 2026 21:00:28 GMT  
		Size: 5.5 MB (5511629 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:99362031bd02298a8d3b9562bba11694a521ce88592bd9ec911d9f11553ecbdc`  
		Last Modified: Wed, 02 Dec 2026 21:00:28 GMT  
		Size: 24.5 KB (24527 bytes)  
		MIME: application/vnd.in-toto+json
