## `gradle:9-jdk21-ubi9`

```console
$ docker pull gradle@sha256:33a729efd50220b72e400bccb43ad0a5adde99e9478244243bb881abac6e3429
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
$ docker pull gradle@sha256:40de4dd3cc2c14f9e297a95ccc3e206ee1b234f806066561783fdf483e859a64
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **399.7 MB (399722503 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:704d92fe2612f9068f95684d6aaefc9f9909ab37c3962e808cd7f676f3333be6`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`
-	Default Command: `["gradle"]`

```dockerfile
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL maintainer="Red Hat, Inc."
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL vendor="Red Hat, Inc."
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL io.openshift.expose-services=""
# Wed, 23 Dec 2026 07:31:18 GMT
LABEL io.openshift.tags="minimal rhel9"
# Wed, 23 Dec 2026 07:31:18 GMT
ENV container oci
# Wed, 23 Dec 2026 07:31:19 GMT
COPY dir:29db2d2b79cfd6de3042c74ec749d5593d91365014a0536c93a5da8f78bce4a2 in /      
# Wed, 23 Dec 2026 07:31:19 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Wed, 23 Dec 2026 07:31:19 GMT
CMD ["/bin/bash"]
# Wed, 23 Dec 2026 07:31:19 GMT
COPY dir:833d38a13a7d0d8a69f409e8c4f5eb6abee4fa0e8f0c41f0a065543c0d4c6365 in /usr/share/buildinfo/      
# Wed, 23 Dec 2026 07:31:19 GMT
COPY dir:833d38a13a7d0d8a69f409e8c4f5eb6abee4fa0e8f0c41f0a065543c0d4c6365 in /root/buildinfo/      
# Wed, 23 Dec 2026 07:31:20 GMT
LABEL "org.opencontainers.image.created"="2026-12-23T07:30:59Z" "org.opencontainers.image.revision"="3f788d77853060ef9f1c955b923535369c85d5cb" "build-date"="2026-12-23T07:30:59Z" "architecture"="x86_64" "vcs-ref"="3f788d77853060ef9f1c955b923535369c85d5cb" "vcs-type"="git" "release"="1798010985"org.opencontainers.image.created=2026-12-23T07:30:59Z,org.opencontainers.image.revision=3f788d77853060ef9f1c955b923535369c85d5cb
# Mon, 28 Dec 2026 21:50:13 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 28 Dec 2026 21:50:13 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 28 Dec 2026 21:50:13 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Mon, 28 Dec 2026 21:50:13 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en     ;     microdnf clean all # buildkit
# Mon, 28 Dec 2026 21:50:13 GMT
ENV JAVA_VERSION=jdk-21.0.13.1+2
# Mon, 28 Dec 2026 21:50:21 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='8c72816a6b308842d5ed1f13e5826b69c567da4784f7238d7e800efa71fe54b1';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_aarch64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        ppc64le)          ESUM='4d3d75690785cf593002446005427bb3c61de163f2469343572cdcb0d258ed62';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_ppc64le_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        s390x)          ESUM='cb4cc8f52538c9a0e2bccdab5ea5e7cb1b14c1731e752f1f764ccc376fcb2225';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_s390x_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        x86_64)          ESUM='bb8a93f9ae6e7a693b2b721e85dbeff26ae1a77447985a8d7afcdd9c7cf6222e';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_x64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip; # buildkit
# Mon, 28 Dec 2026 21:50:22 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Mon, 28 Dec 2026 21:50:22 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Mon, 28 Dec 2026 21:50:22 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Mon, 28 Dec 2026 21:50:22 GMT
CMD ["jshell"]
# Mon, 28 Dec 2026 22:06:18 GMT
CMD ["gradle"]
# Mon, 28 Dec 2026 22:06:18 GMT
ENV GRADLE_HOME=/opt/gradle
# Mon, 28 Dec 2026 22:06:18 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 101 gradle     && useradd --system --gid gradle --uid 101 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Mon, 28 Dec 2026 22:06:18 GMT
VOLUME [/home/gradle/.gradle]
# Mon, 28 Dec 2026 22:06:18 GMT
WORKDIR /home/gradle
# Mon, 28 Dec 2026 22:06:27 GMT
RUN set -o errexit -o nounset     && microdnf install -y         make         curl-minimal         wget         tar                 findutils                 unzip         which                 git         git-lfs         subversion     && microdnf clean all         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which svn # buildkit
# Mon, 28 Dec 2026 22:06:27 GMT
ENV GRADLE_VERSION=9.9.4
# Mon, 28 Dec 2026 22:06:27 GMT
ARG GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
# Mon, 28 Dec 2026 22:06:30 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Mon, 28 Dec 2026 22:06:30 GMT
USER gradle
# Mon, 28 Dec 2026 22:06:30 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Mon, 28 Dec 2026 22:06:30 GMT
USER root
```

-	Layers:
	-	`sha256:616e3792f61a973b8b8212a3c802ef2ff0427973a75c0c8e9d916157b5188798`  
		Last Modified: Wed, 23 Dec 2026 09:31:38 GMT  
		Size: 40.6 MB (40649542 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b815009cec0563b1254b1e0840192984f54f3254d52da2ef510e6472aa1d738a`  
		Last Modified: Mon, 28 Dec 2026 21:51:04 GMT  
		Size: 27.7 MB (27659166 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c4e9ead5a768b9614c2cc40cf867dcbf1d2fe483c0070fdf53d32157fe106217`  
		Last Modified: Mon, 28 Dec 2026 21:51:06 GMT  
		Size: 158.4 MB (158446982 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b96660432630c58883471895d62cf543893cc948afadba44902208b093dfb871`  
		Last Modified: Mon, 28 Dec 2026 21:51:03 GMT  
		Size: 130.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:df3bee2796c84155920d4f6c339a7db7c067646f2d60b8cc64c2e3fb6cb3a7a2`  
		Last Modified: Mon, 28 Dec 2026 21:51:03 GMT  
		Size: 2.5 KB (2472 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7b5136ebe11ba4e4bc26853921fbb891ea659a442f9f3b6a06e906e2f3ba4090`  
		Last Modified: Mon, 28 Dec 2026 22:07:09 GMT  
		Size: 1.7 KB (1716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7e45f83f4d4fa20998be67c057954e59505ed447247de3e88a89739dc294237a`  
		Last Modified: Mon, 28 Dec 2026 22:07:11 GMT  
		Size: 38.0 MB (37965536 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c540ed8e666bdb78d3ca49bdd0015f0bde048ddd298ba878674adb6f1e0c9d50`  
		Last Modified: Mon, 28 Dec 2026 22:07:13 GMT  
		Size: 135.0 MB (134971314 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4d4ffbffebe1a765c5552c671aa148907187b57092cc5261a3001a5b38600777`  
		Last Modified: Mon, 28 Dec 2026 22:07:09 GMT  
		Size: 25.6 KB (25613 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk21-ubi9` - unknown; unknown

```console
$ docker pull gradle@sha256:3401a967e60dabc5ff4716db7402911eb8879932300af53b6a90fd9893f46201
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.8 MB (5762734 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2efc112a62d09c22a253e1237231c638139730adbaa887fbc7c338298ce56f16`

```dockerfile
```

-	Layers:
	-	`sha256:9b15ad4acbd4ea099eba4e2d986e244e9e9a99060dd1d0c2ee4ed59a7b670349`  
		Last Modified: Mon, 28 Dec 2026 22:07:10 GMT  
		Size: 5.7 MB (5739200 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:46e04fc3fec85f2cd34c0b0dca87ee262fb1855927737b95dbd7945160cbb137`  
		Last Modified: Mon, 28 Dec 2026 22:07:09 GMT  
		Size: 23.5 KB (23534 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:9-jdk21-ubi9` - linux; arm64 variant v8

```console
$ docker pull gradle@sha256:a75fb7d01e62993c9fb2fe1359b01b15b5df2d32c6e9bce186351e99c479c37e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **395.8 MB (395842862 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:203fd665f65558ea77cf2a72100f4f8da1fbf22fe07cd3b2b7ebdebd720ae2f3`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`
-	Default Command: `["gradle"]`

```dockerfile
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL maintainer="Red Hat, Inc."
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL vendor="Red Hat, Inc."
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL io.openshift.expose-services=""
# Wed, 23 Dec 2026 07:33:57 GMT
LABEL io.openshift.tags="minimal rhel9"
# Wed, 23 Dec 2026 07:33:57 GMT
ENV container oci
# Wed, 23 Dec 2026 07:33:58 GMT
COPY dir:17a3f5c7a298dfd30c47529a3157f1486dac5e13e9541a993a50176bf23f028d in /      
# Wed, 23 Dec 2026 07:33:58 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Wed, 23 Dec 2026 07:33:59 GMT
CMD ["/bin/bash"]
# Wed, 23 Dec 2026 07:33:59 GMT
COPY dir:2723176dc0bec525ff9a1896138baddaa27c39b88a3aed25df362a9bc32907f0 in /usr/share/buildinfo/      
# Wed, 23 Dec 2026 07:33:59 GMT
COPY dir:2723176dc0bec525ff9a1896138baddaa27c39b88a3aed25df362a9bc32907f0 in /root/buildinfo/      
# Wed, 23 Dec 2026 07:33:59 GMT
LABEL "org.opencontainers.image.created"="2026-12-23T07:33:35Z" "org.opencontainers.image.revision"="3f788d77853060ef9f1c955b923535369c85d5cb" "build-date"="2026-12-23T07:33:35Z" "architecture"="aarch64" "vcs-ref"="3f788d77853060ef9f1c955b923535369c85d5cb" "vcs-type"="git" "release"="1798010985"org.opencontainers.image.created=2026-12-23T07:33:35Z,org.opencontainers.image.revision=3f788d77853060ef9f1c955b923535369c85d5cb
# Mon, 28 Dec 2026 21:48:30 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 28 Dec 2026 21:48:30 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 28 Dec 2026 21:48:30 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Mon, 28 Dec 2026 21:48:30 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en     ;     microdnf clean all # buildkit
# Mon, 28 Dec 2026 21:48:30 GMT
ENV JAVA_VERSION=jdk-21.0.13.1+2
# Mon, 28 Dec 2026 21:48:39 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='8c72816a6b308842d5ed1f13e5826b69c567da4784f7238d7e800efa71fe54b1';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_aarch64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        ppc64le)          ESUM='4d3d75690785cf593002446005427bb3c61de163f2469343572cdcb0d258ed62';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_ppc64le_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        s390x)          ESUM='cb4cc8f52538c9a0e2bccdab5ea5e7cb1b14c1731e752f1f764ccc376fcb2225';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_s390x_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        x86_64)          ESUM='bb8a93f9ae6e7a693b2b721e85dbeff26ae1a77447985a8d7afcdd9c7cf6222e';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_x64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip; # buildkit
# Mon, 28 Dec 2026 21:48:40 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Mon, 28 Dec 2026 21:48:40 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Mon, 28 Dec 2026 21:48:40 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Mon, 28 Dec 2026 21:48:40 GMT
CMD ["jshell"]
# Mon, 28 Dec 2026 22:00:28 GMT
CMD ["gradle"]
# Mon, 28 Dec 2026 22:00:28 GMT
ENV GRADLE_HOME=/opt/gradle
# Mon, 28 Dec 2026 22:00:28 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 101 gradle     && useradd --system --gid gradle --uid 101 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Mon, 28 Dec 2026 22:00:28 GMT
VOLUME [/home/gradle/.gradle]
# Mon, 28 Dec 2026 22:00:28 GMT
WORKDIR /home/gradle
# Mon, 28 Dec 2026 22:00:36 GMT
RUN set -o errexit -o nounset     && microdnf install -y         make         curl-minimal         wget         tar                 findutils                 unzip         which                 git         git-lfs         subversion     && microdnf clean all         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which svn # buildkit
# Mon, 28 Dec 2026 22:00:36 GMT
ENV GRADLE_VERSION=9.9.4
# Mon, 28 Dec 2026 22:00:36 GMT
ARG GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
# Mon, 28 Dec 2026 22:00:39 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Mon, 28 Dec 2026 22:00:39 GMT
USER gradle
# Mon, 28 Dec 2026 22:00:40 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Mon, 28 Dec 2026 22:00:40 GMT
USER root
```

-	Layers:
	-	`sha256:e3d9ba6a792b4462fb9f0d65c4fc53b5cb661afe686935a2a4297ad1be1970fd`  
		Last Modified: Wed, 23 Dec 2026 09:53:01 GMT  
		Size: 38.8 MB (38778551 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a77118a0bcb58d040cf677cd166ba03fc0ec47cf59fb95f01a1fb2a16da81460`  
		Last Modified: Mon, 28 Dec 2026 21:49:25 GMT  
		Size: 28.1 MB (28095596 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b1b1a72b1046a49e0fc0406e7a4d814ebb947bda0a55962d3084d897c4eb747b`  
		Last Modified: Mon, 28 Dec 2026 21:49:28 GMT  
		Size: 156.7 MB (156724593 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9e59d4438e87366f83c7b65e0d6f064d6893faa9ffbcb0a3247d77624af40bd6`  
		Last Modified: Mon, 28 Dec 2026 21:49:24 GMT  
		Size: 130.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4ca9f55b16b151a8c11d2a2eebf90c447d42e3d5c61d9926cdbb00daccead67a`  
		Last Modified: Mon, 28 Dec 2026 21:49:24 GMT  
		Size: 2.5 KB (2472 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ad540fa09a5a755a335b245f569da25850d957b1c97071707f9a98f5afad84aa`  
		Last Modified: Mon, 28 Dec 2026 22:01:25 GMT  
		Size: 1.7 KB (1715 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f56bd2ee8baba3b5e64d29bc459d06828447aaf2edcdcf785232d454a241d8d8`  
		Last Modified: Mon, 28 Dec 2026 22:01:27 GMT  
		Size: 37.2 MB (37239112 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f57765c6ac062164ad7add8ac1a5ea8fa31844d03233d0c727b20c460999c6bf`  
		Last Modified: Mon, 28 Dec 2026 22:01:29 GMT  
		Size: 135.0 MB (134971321 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fc322ec3e8e41b539cff5e42016a8f3fda54cd2bd5470e7379335b606d4aa9b6`  
		Last Modified: Mon, 28 Dec 2026 22:01:25 GMT  
		Size: 29.3 KB (29340 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk21-ubi9` - unknown; unknown

```console
$ docker pull gradle@sha256:785fff46a6df8b9e84bea9a69c7f2ebe3bd5ae0428440a3c78110509e2c261b7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.8 MB (5760507 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cd4d682e9b157599bc9df817ea51e7aebe7e20bee56600c069c6ffaf23b03717`

```dockerfile
```

-	Layers:
	-	`sha256:c8efd88a94e5d4a06a56201543fbbe5b360aa8e5ceeeb88335b85dba1f8433b2`  
		Last Modified: Mon, 28 Dec 2026 22:01:26 GMT  
		Size: 5.7 MB (5736812 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c0fa6fc3ca704a7e87e2c4ddd3ec322e7121b6d8f92a0196520c67b0b93b2179`  
		Last Modified: Mon, 28 Dec 2026 22:01:25 GMT  
		Size: 23.7 KB (23695 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:9-jdk21-ubi9` - linux; ppc64le

```console
$ docker pull gradle@sha256:749af1bf0ba83424ac4e9f0b93e7aecedf569061a16be1ee9e0793736518dd3a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **406.9 MB (406919392 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e0b571bcccf328c89cc119d2163fc76deaf46c34c70107b0f17403273637f621`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`
-	Default Command: `["gradle"]`

```dockerfile
# Wed, 23 Dec 2026 08:46:30 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Wed, 23 Dec 2026 08:46:30 GMT
LABEL maintainer="Red Hat, Inc."
# Wed, 23 Dec 2026 08:46:30 GMT
LABEL vendor="Red Hat, Inc."
# Wed, 23 Dec 2026 08:46:30 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Wed, 23 Dec 2026 08:46:30 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Wed, 23 Dec 2026 08:46:30 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Wed, 23 Dec 2026 08:46:30 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Wed, 23 Dec 2026 08:46:30 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Wed, 23 Dec 2026 08:46:30 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Wed, 23 Dec 2026 08:46:30 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Wed, 23 Dec 2026 08:46:30 GMT
LABEL io.openshift.expose-services=""
# Wed, 23 Dec 2026 08:46:30 GMT
LABEL io.openshift.tags="minimal rhel9"
# Wed, 23 Dec 2026 08:46:30 GMT
ENV container oci
# Wed, 23 Dec 2026 08:46:31 GMT
COPY dir:d1d8ffb0863e913180a1301d5109c8517b539bec8ee20d8e30a2b94561a6939f in /      
# Wed, 23 Dec 2026 08:46:31 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Wed, 23 Dec 2026 08:46:31 GMT
CMD ["/bin/bash"]
# Wed, 23 Dec 2026 08:46:31 GMT
COPY dir:f5004eeb948828614dcdf9ded97ebadf8d5b98117f5e1b65c70931f3d808d7b0 in /usr/share/buildinfo/      
# Wed, 23 Dec 2026 08:46:31 GMT
COPY dir:f5004eeb948828614dcdf9ded97ebadf8d5b98117f5e1b65c70931f3d808d7b0 in /root/buildinfo/      
# Wed, 23 Dec 2026 08:46:32 GMT
LABEL "org.opencontainers.image.created"="2026-12-23T08:46:11Z" "org.opencontainers.image.revision"="3f788d77853060ef9f1c955b923535369c85d5cb" "build-date"="2026-12-23T08:46:11Z" "architecture"="ppc64le" "vcs-ref"="3f788d77853060ef9f1c955b923535369c85d5cb" "vcs-type"="git" "release"="1798010985"org.opencontainers.image.created=2026-12-23T08:46:11Z,org.opencontainers.image.revision=3f788d77853060ef9f1c955b923535369c85d5cb
# Mon, 28 Dec 2026 21:44:11 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 28 Dec 2026 21:44:11 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 28 Dec 2026 21:44:11 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Mon, 28 Dec 2026 21:44:11 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en     ;     microdnf clean all # buildkit
# Mon, 28 Dec 2026 21:44:11 GMT
ENV JAVA_VERSION=jdk-21.0.13.1+2
# Mon, 28 Dec 2026 21:55:02 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='8c72816a6b308842d5ed1f13e5826b69c567da4784f7238d7e800efa71fe54b1';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_aarch64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        ppc64le)          ESUM='4d3d75690785cf593002446005427bb3c61de163f2469343572cdcb0d258ed62';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_ppc64le_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        s390x)          ESUM='cb4cc8f52538c9a0e2bccdab5ea5e7cb1b14c1731e752f1f764ccc376fcb2225';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_s390x_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        x86_64)          ESUM='bb8a93f9ae6e7a693b2b721e85dbeff26ae1a77447985a8d7afcdd9c7cf6222e';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_x64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip; # buildkit
# Mon, 28 Dec 2026 21:55:06 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Mon, 28 Dec 2026 21:55:07 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Mon, 28 Dec 2026 21:55:07 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Mon, 28 Dec 2026 21:55:07 GMT
CMD ["jshell"]
# Mon, 28 Dec 2026 22:18:15 GMT
CMD ["gradle"]
# Mon, 28 Dec 2026 22:18:15 GMT
ENV GRADLE_HOME=/opt/gradle
# Mon, 28 Dec 2026 22:18:15 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 101 gradle     && useradd --system --gid gradle --uid 101 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Mon, 28 Dec 2026 22:18:15 GMT
VOLUME [/home/gradle/.gradle]
# Mon, 28 Dec 2026 22:18:17 GMT
WORKDIR /home/gradle
# Mon, 28 Dec 2026 22:18:33 GMT
RUN set -o errexit -o nounset     && microdnf install -y         make         curl-minimal         wget         tar                 findutils                 unzip         which                 git         git-lfs         subversion     && microdnf clean all         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which svn # buildkit
# Mon, 28 Dec 2026 22:18:33 GMT
ENV GRADLE_VERSION=9.9.4
# Mon, 28 Dec 2026 22:18:33 GMT
ARG GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
# Mon, 28 Dec 2026 22:18:37 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Mon, 28 Dec 2026 22:18:37 GMT
USER gradle
# Mon, 28 Dec 2026 22:18:40 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Mon, 28 Dec 2026 22:18:40 GMT
USER root
```

-	Layers:
	-	`sha256:aeb7fd6247601ce6523e96a35d840e309cfb27ec032bd4ac5da312b6d4f3369f`  
		Last Modified: Wed, 23 Dec 2026 12:16:26 GMT  
		Size: 45.0 MB (45031029 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:beddc67fe9ba8fdccfa86081f22a1b0b4fa44b6deca55e18b984d270e2a20b5b`  
		Last Modified: Mon, 28 Dec 2026 21:45:57 GMT  
		Size: 30.1 MB (30085940 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5d4b95488a5ea7f8e4ba8d90a41620b1f1215d5862f32f3b0157fb7b3e1d8849`  
		Last Modified: Mon, 28 Dec 2026 21:56:46 GMT  
		Size: 157.6 MB (157603631 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:13495c757d3a03168b2910f4f36d4d67253c157437d1692aa1aaebc1efea0087`  
		Last Modified: Mon, 28 Dec 2026 21:56:42 GMT  
		Size: 131.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f1cd62e6b3ff2273965d444f11b044d49befe1e471a8840fbceaf686d07bebdd`  
		Last Modified: Mon, 28 Dec 2026 21:56:42 GMT  
		Size: 2.5 KB (2471 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:87ca926bef9c1655f5947593955692068c84b97869c933e47ba736023adb1e0b`  
		Last Modified: Mon, 28 Dec 2026 22:20:00 GMT  
		Size: 1.7 KB (1716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:85a2fe22de47e53c7c233e2e257397896d754859424c12a443bbf60a02bd2cf6`  
		Last Modified: Mon, 28 Dec 2026 22:20:02 GMT  
		Size: 39.2 MB (39222752 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c8e03b20404f2ca78c8cce5a83d2a60987f5e741f1107a0932bf6de557b10a33`  
		Last Modified: Mon, 28 Dec 2026 22:20:04 GMT  
		Size: 135.0 MB (134971311 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9bb5d19eb54300fcf46330fa442e25593ec21e5988fa6fbee78ae313c160263c`  
		Last Modified: Mon, 28 Dec 2026 22:20:00 GMT  
		Size: 379.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk21-ubi9` - unknown; unknown

```console
$ docker pull gradle@sha256:7fb735612b5b8683a756e6c1e0394e947ce434cb653bebc93bda7b61db3cabdf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.8 MB (5757216 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ec65a03d4def95b21a9af8fe84393a3287cb6008ca399b14557b3bca9db19d77`

```dockerfile
```

-	Layers:
	-	`sha256:ff72ab7a87939d99758c9d0c9ced1c54a3aa1cd1fc146e4abd37c4464847c397`  
		Last Modified: Mon, 28 Dec 2026 22:20:01 GMT  
		Size: 5.7 MB (5733629 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a635d474c93ffd2255d66571ae30c40ca28b311899659d2157d01e6e01470ffa`  
		Last Modified: Mon, 28 Dec 2026 22:20:00 GMT  
		Size: 23.6 KB (23587 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:9-jdk21-ubi9` - linux; s390x

```console
$ docker pull gradle@sha256:81514f7db77ff6f6d19e395d7c3c3bb63866d3729251f35b9b99fc07c86aa02a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **385.9 MB (385892255 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b3a4b8656043c303a0a5411d9572d3b5814b7d58164273b2d1efb50c5069efa3`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`
-	Default Command: `["gradle"]`

```dockerfile
# Wed, 23 Dec 2026 07:34:48 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Wed, 23 Dec 2026 07:34:48 GMT
LABEL maintainer="Red Hat, Inc."
# Wed, 23 Dec 2026 07:34:48 GMT
LABEL vendor="Red Hat, Inc."
# Wed, 23 Dec 2026 07:34:48 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Wed, 23 Dec 2026 07:34:48 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Wed, 23 Dec 2026 07:34:48 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Wed, 23 Dec 2026 07:34:48 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Wed, 23 Dec 2026 07:34:48 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Wed, 23 Dec 2026 07:34:48 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Wed, 23 Dec 2026 07:34:49 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Wed, 23 Dec 2026 07:34:49 GMT
LABEL io.openshift.expose-services=""
# Wed, 23 Dec 2026 07:34:49 GMT
LABEL io.openshift.tags="minimal rhel9"
# Wed, 23 Dec 2026 07:34:49 GMT
ENV container oci
# Wed, 23 Dec 2026 07:34:49 GMT
COPY dir:e2ef7c87dc44dd030304968306ea10804eb3cdf52588b26b1b32c7639f6b03b7 in /      
# Wed, 23 Dec 2026 07:34:49 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Wed, 23 Dec 2026 07:34:49 GMT
CMD ["/bin/bash"]
# Wed, 23 Dec 2026 07:34:49 GMT
COPY dir:c73ba441a8544aa0aa635d746174a1e08ab3c65d6bcc1993902efd42ddf78d42 in /usr/share/buildinfo/      
# Wed, 23 Dec 2026 07:34:49 GMT
COPY dir:c73ba441a8544aa0aa635d746174a1e08ab3c65d6bcc1993902efd42ddf78d42 in /root/buildinfo/      
# Wed, 23 Dec 2026 07:34:49 GMT
LABEL "org.opencontainers.image.created"="2026-12-23T07:34:04Z" "org.opencontainers.image.revision"="3f788d77853060ef9f1c955b923535369c85d5cb" "build-date"="2026-12-23T07:34:04Z" "architecture"="s390x" "vcs-ref"="3f788d77853060ef9f1c955b923535369c85d5cb" "vcs-type"="git" "release"="1798010985"org.opencontainers.image.created=2026-12-23T07:34:04Z,org.opencontainers.image.revision=3f788d77853060ef9f1c955b923535369c85d5cb
# Mon, 28 Dec 2026 21:44:31 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 28 Dec 2026 21:44:31 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 28 Dec 2026 21:44:31 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Mon, 28 Dec 2026 21:44:31 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en     ;     microdnf clean all # buildkit
# Mon, 28 Dec 2026 21:44:31 GMT
ENV JAVA_VERSION=jdk-21.0.13.1+2
# Mon, 28 Dec 2026 21:47:05 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='8c72816a6b308842d5ed1f13e5826b69c567da4784f7238d7e800efa71fe54b1';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_aarch64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        ppc64le)          ESUM='4d3d75690785cf593002446005427bb3c61de163f2469343572cdcb0d258ed62';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_ppc64le_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        s390x)          ESUM='cb4cc8f52538c9a0e2bccdab5ea5e7cb1b14c1731e752f1f764ccc376fcb2225';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_s390x_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        x86_64)          ESUM='bb8a93f9ae6e7a693b2b721e85dbeff26ae1a77447985a8d7afcdd9c7cf6222e';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_x64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip; # buildkit
# Mon, 28 Dec 2026 21:47:06 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Mon, 28 Dec 2026 21:47:06 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Mon, 28 Dec 2026 21:47:06 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Mon, 28 Dec 2026 21:47:06 GMT
CMD ["jshell"]
# Mon, 28 Dec 2026 22:00:44 GMT
CMD ["gradle"]
# Mon, 28 Dec 2026 22:00:44 GMT
ENV GRADLE_HOME=/opt/gradle
# Mon, 28 Dec 2026 22:00:44 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 101 gradle     && useradd --system --gid gradle --uid 101 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Mon, 28 Dec 2026 22:00:44 GMT
VOLUME [/home/gradle/.gradle]
# Mon, 28 Dec 2026 22:00:44 GMT
WORKDIR /home/gradle
# Mon, 28 Dec 2026 22:00:48 GMT
RUN set -o errexit -o nounset     && microdnf install -y         make         curl-minimal         wget         tar                 findutils                 unzip         which                 git         git-lfs         subversion     && microdnf clean all         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which svn # buildkit
# Mon, 28 Dec 2026 22:00:48 GMT
ENV GRADLE_VERSION=9.9.4
# Mon, 28 Dec 2026 22:00:48 GMT
ARG GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
# Mon, 28 Dec 2026 22:00:52 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Mon, 28 Dec 2026 22:00:52 GMT
USER gradle
# Mon, 28 Dec 2026 22:00:53 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Mon, 28 Dec 2026 22:00:53 GMT
USER root
```

-	Layers:
	-	`sha256:b59d5fa5be144fefaab94257928dffd64a72acabde6d71351075d2db4f82298b`  
		Last Modified: Wed, 23 Dec 2026 12:16:21 GMT  
		Size: 38.7 MB (38744761 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eb96e22a13824c4c21015525f01bb44abbd64f44768dae6804acd7adab8ddfeb`  
		Last Modified: Mon, 28 Dec 2026 21:45:32 GMT  
		Size: 27.7 MB (27688584 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d1f30347fe636b80c70f761806e78eb945bcf1f18a642f8fd53ed58229908232`  
		Last Modified: Mon, 28 Dec 2026 21:47:57 GMT  
		Size: 146.9 MB (146910110 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5cb7a63f688a7dddd1b88f3417b8188172a9df559781f890f5e3044d6eb078b3`  
		Last Modified: Mon, 28 Dec 2026 21:47:54 GMT  
		Size: 130.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0816518b33e08f5e00816386e7f759e617583f5e30a4aabfa3df7e30a71db1f2`  
		Last Modified: Mon, 28 Dec 2026 21:47:54 GMT  
		Size: 2.5 KB (2472 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5ec58c5e8be939c0d273bf906b01e3d843e2feab3be8a9cb4366ab80c3163ae6`  
		Last Modified: Mon, 28 Dec 2026 22:02:07 GMT  
		Size: 1.7 KB (1712 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:27cc9019ada9efab69a6ec5c8100dd3d0af9e3a2dc5e3e643282727a46bda7d8`  
		Last Modified: Mon, 28 Dec 2026 22:02:08 GMT  
		Size: 37.6 MB (37572761 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a989ec52bb55a7174e72ed54e3a1773fc6482ebe467bdb2a12b20db9de3f02a4`  
		Last Modified: Mon, 28 Dec 2026 22:02:09 GMT  
		Size: 135.0 MB (134971317 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0cb2e62fdb2f86cd411b5c44285024e921072f1120ddcdde9ccdc563df96380e`  
		Last Modified: Mon, 28 Dec 2026 22:02:07 GMT  
		Size: 376.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk21-ubi9` - unknown; unknown

```console
$ docker pull gradle@sha256:399bcea98ad210f19d8ff9d3fa0294f7271ac577357db34286d010dc58df834f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.7 MB (5746309 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8e6ca78519afd15f07185ebec7afe8900027ef85369f85d1b9b767f0b84c9528`

```dockerfile
```

-	Layers:
	-	`sha256:3c958b2a906dd61ae189ea37c97df75ed3131750e15abc5529b3d41fd83fa374`  
		Last Modified: Mon, 28 Dec 2026 22:02:07 GMT  
		Size: 5.7 MB (5722777 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e9a04286c9e899d4725bcf124ec6462feb1b020ee18a311ca42003e820c887ef`  
		Last Modified: Mon, 28 Dec 2026 22:02:07 GMT  
		Size: 23.5 KB (23532 bytes)  
		MIME: application/vnd.in-toto+json
