## `gradle:9-jdk17-ubi9`

```console
$ docker pull gradle@sha256:7f245f7b388b02e7f7175d58925b15900bdc701b8493c24f405edac5d990f7cb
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

### `gradle:9-jdk17-ubi9` - linux; amd64

```console
$ docker pull gradle@sha256:6aa031b05a0d9da8286beb33e04b0ec96b89ca89a3d9d7e3052f8ef8b9b9300f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **387.3 MB (387312598 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:17816eb4b8a605af4d46291fde9e1979684133ddcd45d0cbd15400c087ae573d`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`
-	Default Command: `["gradle"]`

```dockerfile
# Tue, 01 Dec 2026 05:00:23 GMT
LABEL maintainer="Red Hat, Inc."
# Tue, 01 Dec 2026 05:00:23 GMT
LABEL vendor="Red Hat, Inc."
# Tue, 01 Dec 2026 05:00:23 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Tue, 01 Dec 2026 05:00:23 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Tue, 01 Dec 2026 05:00:23 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Tue, 01 Dec 2026 05:00:23 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Tue, 01 Dec 2026 05:00:23 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 05:00:23 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 05:00:23 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Tue, 01 Dec 2026 05:00:24 GMT
LABEL io.openshift.expose-services=""
# Tue, 01 Dec 2026 05:00:24 GMT
LABEL io.openshift.tags="minimal rhel9"
# Tue, 01 Dec 2026 05:00:24 GMT
ENV container oci
# Tue, 01 Dec 2026 05:00:24 GMT
COPY dir:a3c501da010686c881d8ec5dad8b52a94212e6f3e0768453f50ac11c3576e5f3 in /      
# Tue, 01 Dec 2026 05:00:25 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Tue, 01 Dec 2026 05:00:25 GMT
CMD ["/bin/bash"]
# Tue, 01 Dec 2026 05:00:25 GMT
COPY dir:7cd2819b61b122e3f542de41eb9af7204aab72e8fd454eae11547036345f1b93 in /usr/share/buildinfo/      
# Tue, 01 Dec 2026 05:00:25 GMT
COPY dir:7cd2819b61b122e3f542de41eb9af7204aab72e8fd454eae11547036345f1b93 in /root/buildinfo/      
# Tue, 01 Dec 2026 05:00:25 GMT
LABEL "org.opencontainers.image.created"="2026-12-01T04:59:56Z" "org.opencontainers.image.revision"="67e3e081d951c092fb0f7734c7972ba1c2abf7a8" "build-date"="2026-12-01T04:59:56Z" "architecture"="x86_64" "vcs-ref"="67e3e081d951c092fb0f7734c7972ba1c2abf7a8" "vcs-type"="git" "release"="1796101129"org.opencontainers.image.created=2026-12-01T04:59:56Z,org.opencontainers.image.revision=67e3e081d951c092fb0f7734c7972ba1c2abf7a8
# Tue, 01 Dec 2026 18:40:00 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Tue, 01 Dec 2026 18:40:00 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 01 Dec 2026 18:40:00 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Tue, 01 Dec 2026 18:40:00 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en     ;     microdnf clean all # buildkit
# Tue, 01 Dec 2026 18:40:00 GMT
ENV JAVA_VERSION=jdk-17.0.21.1+2
# Tue, 01 Dec 2026 18:40:40 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='1d808f4b558e9de63d8ba3ead21ffc8b9de204894eff3c19d52c1480aa17cc58';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jdk_aarch64_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        ppc64le)          ESUM='63cc39d8a774a913126117b78ae937e14be148784d48ee374e73b9ae100f2226';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jdk_ppc64le_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        s390x)          ESUM='5eb485f9c907d87aab0523cf8c08a68648ebafe102d0076fed87ce5cf95ee1e2';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jdk_s390x_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        x86_64)          ESUM='0b0ac5eab6db6abaec68c9913bcddb31321e5da411c45073d520d9c125e6f7b4';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jdk_x64_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip; # buildkit
# Tue, 01 Dec 2026 18:40:41 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Tue, 01 Dec 2026 18:40:41 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Tue, 01 Dec 2026 18:40:41 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Tue, 01 Dec 2026 18:40:41 GMT
CMD ["jshell"]
# Tue, 01 Dec 2026 19:09:59 GMT
CMD ["gradle"]
# Tue, 01 Dec 2026 19:09:59 GMT
ENV GRADLE_HOME=/opt/gradle
# Tue, 01 Dec 2026 19:09:59 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 101 gradle     && useradd --system --gid gradle --uid 101 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Tue, 01 Dec 2026 19:09:59 GMT
VOLUME [/home/gradle/.gradle]
# Tue, 01 Dec 2026 19:09:59 GMT
WORKDIR /home/gradle
# Tue, 01 Dec 2026 19:10:08 GMT
RUN set -o errexit -o nounset     && microdnf install -y         make         curl-minimal         wget         tar                 findutils                 unzip         which                 git         git-lfs         subversion     && microdnf clean all         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which svn # buildkit
# Tue, 01 Dec 2026 19:10:08 GMT
ENV GRADLE_VERSION=9.9.3
# Tue, 01 Dec 2026 19:10:08 GMT
ARG GRADLE_DOWNLOAD_SHA256=4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
# Tue, 01 Dec 2026 19:10:11 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Tue, 01 Dec 2026 19:10:11 GMT
USER gradle
# Tue, 01 Dec 2026 19:10:11 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Tue, 01 Dec 2026 19:10:11 GMT
USER root
```

-	Layers:
	-	`sha256:dc92b036cab8c9cda4566b937a2694e252ce35457eccaed354d329dfcf36c4ec`  
		Last Modified: Tue, 01 Dec 2026 06:14:45 GMT  
		Size: 40.7 MB (40664923 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a26a7ea0bf93921500a3320027cc0abdc473dfdf90adaa12ba35d01f3e7d7358`  
		Last Modified: Tue, 01 Dec 2026 18:40:25 GMT  
		Size: 27.7 MB (27658342 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eadcecaa8d6c98fb112dad4a30e34e41b41f4eb6e0b0a34b28249048d0ab2d8d`  
		Last Modified: Tue, 01 Dec 2026 18:41:01 GMT  
		Size: 146.1 MB (146119345 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:089d7fce84b844df64821cd74cbb3f2e364dfc41707b1e5e67f41a4d3c66a178`  
		Last Modified: Tue, 01 Dec 2026 18:40:57 GMT  
		Size: 129.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:32e5b859e9ac6665ba9918db9dafec7ffacacebd6a3d33ccba7c4ad668f70bb7`  
		Last Modified: Tue, 01 Dec 2026 18:40:57 GMT  
		Size: 2.5 KB (2471 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d3229d6617820602b4ab80a6d4f4d6d321048427b2342f33cd0971dde08ea154`  
		Last Modified: Tue, 01 Dec 2026 19:10:28 GMT  
		Size: 1.7 KB (1716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2a47933205487d66997798ad664dba61c437b61bad373939fbb1b9d41434ac59`  
		Last Modified: Tue, 01 Dec 2026 19:10:29 GMT  
		Size: 38.0 MB (37969392 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:68195d09ac55e908c25c1dc1a968348aacb81fe32df61529028006cb2a24b255`  
		Last Modified: Tue, 01 Dec 2026 19:10:31 GMT  
		Size: 134.9 MB (134870639 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c88a79ec1a97246543c125508df8cc7c55afd221f42158511473bf2fcd0361ca`  
		Last Modified: Tue, 01 Dec 2026 19:10:28 GMT  
		Size: 25.6 KB (25609 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk17-ubi9` - unknown; unknown

```console
$ docker pull gradle@sha256:96b58380557efbd8d50d60923faa197c297ac8356995dc0df8d4a046f780d938
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.5 MB (5452452 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e0ca9650b9c340bea66370a62b4bb28f676a8ea7cc3e75713d4ec6938599d32b`

```dockerfile
```

-	Layers:
	-	`sha256:e3a8340ba9c2e9cf0e418d7c5d2de287d1fd5f7194cc3b7dfc5b3f8fc061d388`  
		Last Modified: Tue, 01 Dec 2026 19:10:28 GMT  
		Size: 5.4 MB (5429248 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6a84631953f7a888a661bce1e3a5c87db2fcef8be441ac3cec1650025830695f`  
		Last Modified: Tue, 01 Dec 2026 19:10:27 GMT  
		Size: 23.2 KB (23204 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:9-jdk17-ubi9` - linux; arm64 variant v8

```console
$ docker pull gradle@sha256:32c77dbdbf2e3f1423eed68361262dd8ec832fe38af97eea57f1bfb924d00c47
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **383.9 MB (383914714 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d3d1fc2cf0896ccf25a3ef0c54217e11dc13d135e01a2ea60320cb6c7026485c`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`
-	Default Command: `["gradle"]`

```dockerfile
# Tue, 01 Dec 2026 05:02:02 GMT
LABEL maintainer="Red Hat, Inc."
# Tue, 01 Dec 2026 05:02:03 GMT
LABEL vendor="Red Hat, Inc."
# Tue, 01 Dec 2026 05:02:03 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Tue, 01 Dec 2026 05:02:03 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Tue, 01 Dec 2026 05:02:03 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Tue, 01 Dec 2026 05:02:03 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Tue, 01 Dec 2026 05:02:03 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 05:02:03 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 05:02:03 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Tue, 01 Dec 2026 05:02:03 GMT
LABEL io.openshift.expose-services=""
# Tue, 01 Dec 2026 05:02:03 GMT
LABEL io.openshift.tags="minimal rhel9"
# Tue, 01 Dec 2026 05:02:03 GMT
ENV container oci
# Tue, 01 Dec 2026 05:02:04 GMT
COPY dir:7550f7bc2532b914c5a6d11716c73a406849bbcf14db14a4d3aaabccc169a8ce in /      
# Tue, 01 Dec 2026 05:02:05 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Tue, 01 Dec 2026 05:02:05 GMT
CMD ["/bin/bash"]
# Tue, 01 Dec 2026 05:02:05 GMT
COPY dir:be208d47ea4744e4151e4f288f5b2fb060af196aa2d4951ac161a7763f46dc01 in /usr/share/buildinfo/      
# Tue, 01 Dec 2026 05:02:05 GMT
COPY dir:be208d47ea4744e4151e4f288f5b2fb060af196aa2d4951ac161a7763f46dc01 in /root/buildinfo/      
# Tue, 01 Dec 2026 05:02:06 GMT
LABEL "org.opencontainers.image.created"="2026-12-01T05:01:33Z" "org.opencontainers.image.revision"="67e3e081d951c092fb0f7734c7972ba1c2abf7a8" "build-date"="2026-12-01T05:01:33Z" "architecture"="aarch64" "vcs-ref"="67e3e081d951c092fb0f7734c7972ba1c2abf7a8" "vcs-type"="git" "release"="1796101129"org.opencontainers.image.created=2026-12-01T05:01:33Z,org.opencontainers.image.revision=67e3e081d951c092fb0f7734c7972ba1c2abf7a8
# Tue, 01 Dec 2026 18:36:48 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Tue, 01 Dec 2026 18:36:48 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 01 Dec 2026 18:36:48 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Tue, 01 Dec 2026 18:36:48 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en     ;     microdnf clean all # buildkit
# Tue, 01 Dec 2026 18:36:48 GMT
ENV JAVA_VERSION=jdk-17.0.21.1+2
# Tue, 01 Dec 2026 18:38:15 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='1d808f4b558e9de63d8ba3ead21ffc8b9de204894eff3c19d52c1480aa17cc58';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jdk_aarch64_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        ppc64le)          ESUM='63cc39d8a774a913126117b78ae937e14be148784d48ee374e73b9ae100f2226';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jdk_ppc64le_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        s390x)          ESUM='5eb485f9c907d87aab0523cf8c08a68648ebafe102d0076fed87ce5cf95ee1e2';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jdk_s390x_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        x86_64)          ESUM='0b0ac5eab6db6abaec68c9913bcddb31321e5da411c45073d520d9c125e6f7b4';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jdk_x64_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip; # buildkit
# Tue, 01 Dec 2026 18:38:16 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Tue, 01 Dec 2026 18:38:16 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Tue, 01 Dec 2026 18:38:16 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Tue, 01 Dec 2026 18:38:16 GMT
CMD ["jshell"]
# Tue, 01 Dec 2026 19:52:36 GMT
CMD ["gradle"]
# Tue, 01 Dec 2026 19:52:36 GMT
ENV GRADLE_HOME=/opt/gradle
# Tue, 01 Dec 2026 19:52:36 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 101 gradle     && useradd --system --gid gradle --uid 101 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Tue, 01 Dec 2026 19:52:36 GMT
VOLUME [/home/gradle/.gradle]
# Tue, 01 Dec 2026 19:52:36 GMT
WORKDIR /home/gradle
# Tue, 01 Dec 2026 19:52:44 GMT
RUN set -o errexit -o nounset     && microdnf install -y         make         curl-minimal         wget         tar                 findutils                 unzip         which                 git         git-lfs         subversion     && microdnf clean all         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which svn # buildkit
# Tue, 01 Dec 2026 19:52:44 GMT
ENV GRADLE_VERSION=9.9.3
# Tue, 01 Dec 2026 19:52:44 GMT
ARG GRADLE_DOWNLOAD_SHA256=4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
# Tue, 01 Dec 2026 19:52:46 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Tue, 01 Dec 2026 19:52:46 GMT
USER gradle
# Tue, 01 Dec 2026 19:52:47 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Tue, 01 Dec 2026 19:52:47 GMT
USER root
```

-	Layers:
	-	`sha256:e3e337ef990dfa460daa5b9e8c94a38ae44c87e8d995390394806bddb31f8ad9`  
		Last Modified: Tue, 01 Dec 2026 06:14:53 GMT  
		Size: 38.7 MB (38694108 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0ba0df458029da1765fda9e2c6ad71a04132c4050e9737f1a34ebdd90a06059c`  
		Last Modified: Tue, 01 Dec 2026 18:37:07 GMT  
		Size: 28.1 MB (28091734 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7780e6f4c9c860175b9603010ad3fb0c790cc1a1773b71803aa535bc13619d6d`  
		Last Modified: Tue, 01 Dec 2026 18:38:34 GMT  
		Size: 145.0 MB (144999614 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0794627b5ee060d8636f27caf4be853ffedace33d853a28eeaee3dce583d649a`  
		Last Modified: Tue, 01 Dec 2026 18:38:31 GMT  
		Size: 129.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:70a13173e1bb0a466dcd91184135c690ed32e7412ca5aef9e1ecfa2f8d917cd1`  
		Last Modified: Tue, 01 Dec 2026 18:38:31 GMT  
		Size: 2.5 KB (2471 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a09a2a3def3825e3fa941b154b6c63ce2b1ab7bf0df2b845ba62f3aeb129b6a8`  
		Last Modified: Tue, 01 Dec 2026 19:53:03 GMT  
		Size: 1.7 KB (1711 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1c673cdddf51dcd4b820c498fc6516b53708c4aa20a73941a6736832a01cc745`  
		Last Modified: Tue, 01 Dec 2026 19:53:05 GMT  
		Size: 37.2 MB (37224942 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6c04f14cd952da9296e0ee75b1d9e23d574b3212abc8e80e4a354d94b5a9da20`  
		Last Modified: Tue, 01 Dec 2026 19:53:07 GMT  
		Size: 134.9 MB (134870637 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4c74b5efd6f0a114f224da38d734e5d0eff3edb840a6d34b0f8ec4b23efcf3ec`  
		Last Modified: Tue, 01 Dec 2026 19:53:03 GMT  
		Size: 29.3 KB (29336 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk17-ubi9` - unknown; unknown

```console
$ docker pull gradle@sha256:3cdc39d4e06f48e3da33e6b13f3af5c31c6de0f66576bd5d79287721092ed15d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5447809 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3d0b627cd08fa16175d81e4f07d6b1d22fbe94aef62a9bc9c0baca86fc3a85c3`

```dockerfile
```

-	Layers:
	-	`sha256:9041e4236875e174de73a32bc8e8cc0d9acc04180e8c46156e4cdabbc30b00a7`  
		Last Modified: Tue, 01 Dec 2026 19:53:03 GMT  
		Size: 5.4 MB (5424456 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:95bd0664364e93692a91a995ddc854f32e5fe9d78baa62d38f5f9b36e48a5ed3`  
		Last Modified: Tue, 01 Dec 2026 19:53:03 GMT  
		Size: 23.4 KB (23353 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:9-jdk17-ubi9` - linux; ppc64le

```console
$ docker pull gradle@sha256:a5a14426194f4b741b799e694b2ea55efd4f497e3a934ebd65d3cf07d54c7449
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **394.1 MB (394112099 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:599a11859631325f3c13e2e935abb2c8fb60fc2ea79db0a6a789e5265c286fe1`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`
-	Default Command: `["gradle"]`

```dockerfile
# Tue, 01 Dec 2026 05:06:22 GMT
LABEL maintainer="Red Hat, Inc."
# Tue, 01 Dec 2026 05:06:22 GMT
LABEL vendor="Red Hat, Inc."
# Tue, 01 Dec 2026 05:06:22 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Tue, 01 Dec 2026 05:06:22 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Tue, 01 Dec 2026 05:06:22 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Tue, 01 Dec 2026 05:06:22 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Tue, 01 Dec 2026 05:06:22 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 05:06:22 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 05:06:22 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Tue, 01 Dec 2026 05:06:22 GMT
LABEL io.openshift.expose-services=""
# Tue, 01 Dec 2026 05:06:22 GMT
LABEL io.openshift.tags="minimal rhel9"
# Tue, 01 Dec 2026 05:06:22 GMT
ENV container oci
# Tue, 01 Dec 2026 05:06:23 GMT
COPY dir:6d0c272bed955351f960b5e8e0d9876a6ed65986d9cf47b3c0e11fdf780d41da in /      
# Tue, 01 Dec 2026 05:06:23 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Tue, 01 Dec 2026 05:06:23 GMT
CMD ["/bin/bash"]
# Tue, 01 Dec 2026 05:06:24 GMT
COPY dir:1a36239a89ee7da916c52ba6bd0840123378d1297fd1f89dcafb0d5182f5ee23 in /usr/share/buildinfo/      
# Tue, 01 Dec 2026 05:06:24 GMT
COPY dir:1a36239a89ee7da916c52ba6bd0840123378d1297fd1f89dcafb0d5182f5ee23 in /root/buildinfo/      
# Tue, 01 Dec 2026 05:06:24 GMT
LABEL "org.opencontainers.image.created"="2026-12-01T05:05:59Z" "org.opencontainers.image.revision"="67e3e081d951c092fb0f7734c7972ba1c2abf7a8" "build-date"="2026-12-01T05:05:59Z" "architecture"="ppc64le" "vcs-ref"="67e3e081d951c092fb0f7734c7972ba1c2abf7a8" "vcs-type"="git" "release"="1796101129"org.opencontainers.image.created=2026-12-01T05:05:59Z,org.opencontainers.image.revision=67e3e081d951c092fb0f7734c7972ba1c2abf7a8
# Tue, 01 Dec 2026 18:40:33 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Tue, 01 Dec 2026 18:40:33 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 01 Dec 2026 18:40:33 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Tue, 01 Dec 2026 18:40:33 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en     ;     microdnf clean all # buildkit
# Tue, 01 Dec 2026 18:40:33 GMT
ENV JAVA_VERSION=jdk-17.0.21.1+2
# Tue, 01 Dec 2026 18:45:39 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='1d808f4b558e9de63d8ba3ead21ffc8b9de204894eff3c19d52c1480aa17cc58';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jdk_aarch64_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        ppc64le)          ESUM='63cc39d8a774a913126117b78ae937e14be148784d48ee374e73b9ae100f2226';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jdk_ppc64le_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        s390x)          ESUM='5eb485f9c907d87aab0523cf8c08a68648ebafe102d0076fed87ce5cf95ee1e2';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jdk_s390x_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        x86_64)          ESUM='0b0ac5eab6db6abaec68c9913bcddb31321e5da411c45073d520d9c125e6f7b4';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jdk_x64_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip; # buildkit
# Tue, 01 Dec 2026 18:45:42 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Tue, 01 Dec 2026 18:45:43 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Tue, 01 Dec 2026 18:45:43 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Tue, 01 Dec 2026 18:45:43 GMT
CMD ["jshell"]
# Tue, 01 Dec 2026 19:11:16 GMT
CMD ["gradle"]
# Tue, 01 Dec 2026 19:11:16 GMT
ENV GRADLE_HOME=/opt/gradle
# Tue, 01 Dec 2026 19:11:16 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 101 gradle     && useradd --system --gid gradle --uid 101 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Tue, 01 Dec 2026 19:11:16 GMT
VOLUME [/home/gradle/.gradle]
# Tue, 01 Dec 2026 19:11:16 GMT
WORKDIR /home/gradle
# Tue, 01 Dec 2026 19:11:36 GMT
RUN set -o errexit -o nounset     && microdnf install -y         make         curl-minimal         wget         tar                 findutils                 unzip         which                 git         git-lfs         subversion     && microdnf clean all         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which svn # buildkit
# Tue, 01 Dec 2026 19:11:36 GMT
ENV GRADLE_VERSION=9.9.3
# Tue, 01 Dec 2026 19:11:36 GMT
ARG GRADLE_DOWNLOAD_SHA256=4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
# Tue, 01 Dec 2026 19:11:42 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Tue, 01 Dec 2026 19:11:42 GMT
USER gradle
# Tue, 01 Dec 2026 19:11:44 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Tue, 01 Dec 2026 19:11:44 GMT
USER root
```

-	Layers:
	-	`sha256:f7ce27900433ae7998635b5675d33e78539861f6f4c664156e28e65c8c7153a5`  
		Last Modified: Tue, 01 Dec 2026 06:15:23 GMT  
		Size: 45.0 MB (45024249 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1b921c6d08e5a1855423decdc1f82a9887bd3e70e6674f35c4b76f44c1aa27ad`  
		Last Modified: Tue, 01 Dec 2026 18:41:25 GMT  
		Size: 30.1 MB (30083619 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:32e344c7e1da5439c6fb34784d56e13b0232422acb2772f7eaeb6a319129aad8`  
		Last Modified: Tue, 01 Dec 2026 18:46:27 GMT  
		Size: 144.9 MB (144911269 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f94cf7d131e008eb35777a7d07fe336df7902a27a9cbde428b8b56992960ad15`  
		Last Modified: Tue, 01 Dec 2026 18:46:23 GMT  
		Size: 131.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d18683726313dbe8fdbf9f9234ec11599848ffc8bb2b5b01a07af87015e0dfca`  
		Last Modified: Tue, 01 Dec 2026 18:46:23 GMT  
		Size: 2.5 KB (2471 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:97e8b14667918a76b3b4c2aed7f336f269bbd389696053576f7a2e2a36dd6003`  
		Last Modified: Tue, 01 Dec 2026 19:12:21 GMT  
		Size: 1.7 KB (1717 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f7c45c9ab6ba16e35d11fda681b8789326921b599ff32dbaf79f5e1bd1c9040d`  
		Last Modified: Tue, 01 Dec 2026 19:12:23 GMT  
		Size: 39.2 MB (39217669 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a8fe74ae03729b493c9fce23bdcbed27cd5758136af17285435cabd2135caf06`  
		Last Modified: Tue, 01 Dec 2026 19:12:25 GMT  
		Size: 134.9 MB (134870564 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fca6c7e88cd5fd70f6fc9e1dd6789dea553f2a749b340a914d5ada6a5cd1824d`  
		Last Modified: Tue, 01 Dec 2026 19:12:21 GMT  
		Size: 378.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk17-ubi9` - unknown; unknown

```console
$ docker pull gradle@sha256:13d4c407b50c2d8d03572d30f694ee52f5ca5aa10bbb57d83acc2f816c31dbf1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5446857 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ea9d9512fb6c8a0c25f089c942282fef15136bec7b5e342458c9820bfbb8f208`

```dockerfile
```

-	Layers:
	-	`sha256:82f869c8f8bcb61d6ff81add50bf2fcf5165af82d8b1d7933975d0641a85156d`  
		Last Modified: Tue, 01 Dec 2026 19:12:21 GMT  
		Size: 5.4 MB (5423569 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ba61159467d305e41295a5bb5e65f3b67200c185ef9ba3a357f82af18034b4d8`  
		Last Modified: Tue, 01 Dec 2026 19:12:21 GMT  
		Size: 23.3 KB (23288 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:9-jdk17-ubi9` - linux; s390x

```console
$ docker pull gradle@sha256:e8b019f1a4b90889b40e6af34bf7e16f255901feaa909830c751ac6238b65eda
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **374.3 MB (374266729 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a2a8818c4f382a654168b6dd07d1b7ce8dbcb49b7f5a67c16be0ac86cae93ec2`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`
-	Default Command: `["gradle"]`

```dockerfile
# Tue, 01 Dec 2026 05:22:57 GMT
LABEL maintainer="Red Hat, Inc."
# Tue, 01 Dec 2026 05:22:57 GMT
LABEL vendor="Red Hat, Inc."
# Tue, 01 Dec 2026 05:22:57 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Tue, 01 Dec 2026 05:22:57 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Tue, 01 Dec 2026 05:22:58 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Tue, 01 Dec 2026 05:22:58 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Tue, 01 Dec 2026 05:22:58 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 05:22:58 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 01 Dec 2026 05:22:58 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Tue, 01 Dec 2026 05:22:58 GMT
LABEL io.openshift.expose-services=""
# Tue, 01 Dec 2026 05:22:58 GMT
LABEL io.openshift.tags="minimal rhel9"
# Tue, 01 Dec 2026 05:22:58 GMT
ENV container oci
# Tue, 01 Dec 2026 05:23:02 GMT
COPY dir:b986c33affb9490894d011ea29558be2d80dfc616d441f2f96d577f173edc785 in /      
# Tue, 01 Dec 2026 05:23:03 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Tue, 01 Dec 2026 05:23:03 GMT
CMD ["/bin/bash"]
# Tue, 01 Dec 2026 05:23:03 GMT
COPY dir:1390076e0591e8076461ed420dccadc3bd2eaff99db7263022a8973cf3d2bffd in /usr/share/buildinfo/      
# Tue, 01 Dec 2026 05:23:03 GMT
COPY dir:1390076e0591e8076461ed420dccadc3bd2eaff99db7263022a8973cf3d2bffd in /root/buildinfo/      
# Tue, 01 Dec 2026 05:23:04 GMT
LABEL "org.opencontainers.image.created"="2026-12-01T05:22:04Z" "org.opencontainers.image.revision"="67e3e081d951c092fb0f7734c7972ba1c2abf7a8" "build-date"="2026-12-01T05:22:04Z" "architecture"="s390x" "vcs-ref"="67e3e081d951c092fb0f7734c7972ba1c2abf7a8" "vcs-type"="git" "release"="1796101129"org.opencontainers.image.created=2026-12-01T05:22:04Z,org.opencontainers.image.revision=67e3e081d951c092fb0f7734c7972ba1c2abf7a8
# Tue, 01 Dec 2026 18:36:28 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Tue, 01 Dec 2026 18:36:28 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Tue, 01 Dec 2026 18:36:28 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Tue, 01 Dec 2026 18:36:28 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en     ;     microdnf clean all # buildkit
# Tue, 01 Dec 2026 18:36:28 GMT
ENV JAVA_VERSION=jdk-17.0.21.1+2
# Tue, 01 Dec 2026 18:37:33 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='1d808f4b558e9de63d8ba3ead21ffc8b9de204894eff3c19d52c1480aa17cc58';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jdk_aarch64_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        ppc64le)          ESUM='63cc39d8a774a913126117b78ae937e14be148784d48ee374e73b9ae100f2226';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jdk_ppc64le_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        s390x)          ESUM='5eb485f9c907d87aab0523cf8c08a68648ebafe102d0076fed87ce5cf95ee1e2';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jdk_s390x_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        x86_64)          ESUM='0b0ac5eab6db6abaec68c9913bcddb31321e5da411c45073d520d9c125e6f7b4';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jdk_x64_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip; # buildkit
# Tue, 01 Dec 2026 18:37:35 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Tue, 01 Dec 2026 18:37:35 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Tue, 01 Dec 2026 18:37:35 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Tue, 01 Dec 2026 18:37:35 GMT
CMD ["jshell"]
# Tue, 01 Dec 2026 19:09:15 GMT
CMD ["gradle"]
# Tue, 01 Dec 2026 19:09:15 GMT
ENV GRADLE_HOME=/opt/gradle
# Tue, 01 Dec 2026 19:09:15 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 101 gradle     && useradd --system --gid gradle --uid 101 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Tue, 01 Dec 2026 19:09:15 GMT
VOLUME [/home/gradle/.gradle]
# Tue, 01 Dec 2026 19:09:15 GMT
WORKDIR /home/gradle
# Tue, 01 Dec 2026 19:09:22 GMT
RUN set -o errexit -o nounset     && microdnf install -y         make         curl-minimal         wget         tar                 findutils                 unzip         which                 git         git-lfs         subversion     && microdnf clean all         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which svn # buildkit
# Tue, 01 Dec 2026 19:09:22 GMT
ENV GRADLE_VERSION=9.9.3
# Tue, 01 Dec 2026 19:09:22 GMT
ARG GRADLE_DOWNLOAD_SHA256=4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
# Tue, 01 Dec 2026 19:09:25 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Tue, 01 Dec 2026 19:09:25 GMT
USER gradle
# Tue, 01 Dec 2026 19:09:26 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Tue, 01 Dec 2026 19:09:26 GMT
USER root
```

-	Layers:
	-	`sha256:99c71e97cb30e0b15e53b1860b6b588b12b139bbca599764867961ffadde9d40`  
		Last Modified: Tue, 01 Dec 2026 06:15:00 GMT  
		Size: 38.7 MB (38729248 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0ec25867ba725ecc49b02790080558887b5e370fa758c9f918803779e13debd1`  
		Last Modified: Tue, 01 Dec 2026 18:37:10 GMT  
		Size: 27.7 MB (27686787 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:49fc7a57e9917170fe3eabab45aaad81dc1d753dcff966c5e51a04984261c845`  
		Last Modified: Tue, 01 Dec 2026 18:38:01 GMT  
		Size: 135.4 MB (135418904 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b2bf628723948e7d9cc737285599d7bdbec120b54b6ad8036e281b00595be833`  
		Last Modified: Tue, 01 Dec 2026 18:37:58 GMT  
		Size: 129.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4d7140d006d9e55307ff6714cb461cd37d3e575f5931374d581d9349225b4690`  
		Last Modified: Tue, 01 Dec 2026 18:37:59 GMT  
		Size: 2.5 KB (2472 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:014b87575f79a0f95d8c971cb164ed80564a051a2ea4864bb6de6b2f8b23f7a4`  
		Last Modified: Tue, 01 Dec 2026 19:09:52 GMT  
		Size: 1.7 KB (1716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4d492c605f33e66410ac80918884b9aeb075cd97e4ed524a50e7b3c9234b039a`  
		Last Modified: Tue, 01 Dec 2026 19:09:54 GMT  
		Size: 37.6 MB (37556428 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0caf02bdd5f0029131cdb1f7301b33b7ec166b17038746b466c62128aaf100c6`  
		Last Modified: Tue, 01 Dec 2026 19:09:57 GMT  
		Size: 134.9 MB (134870638 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:87e44b29d86777a6cf021d5dd4cfea163aea4ad95f65e6ac280d64b4d289c2ed`  
		Last Modified: Tue, 01 Dec 2026 19:09:52 GMT  
		Size: 375.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk17-ubi9` - unknown; unknown

```console
$ docker pull gradle@sha256:95189030e6fe51b06ffedb20faecf662d8460a45325e1709a53f0bf37d8ea29a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5433671 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2b9d25b035c363144f2ab1fedfc4a66e1aa8fcb60778b3d51dd1c762a6f2a23c`

```dockerfile
```

-	Layers:
	-	`sha256:51d14823e0856f585eea11816174f404c68e743099617c32159e583d177b2af8`  
		Last Modified: Tue, 01 Dec 2026 19:09:53 GMT  
		Size: 5.4 MB (5410433 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6be670767b0fb047765e1e4080aeddb33620396487bf8514e0706eccae64718d`  
		Last Modified: Tue, 01 Dec 2026 19:09:52 GMT  
		Size: 23.2 KB (23238 bytes)  
		MIME: application/vnd.in-toto+json
