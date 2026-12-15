## `gradle:9-jdk25-ubi10`

```console
$ docker pull gradle@sha256:8825b137fcf70ffbbd78cafc4542c55fb8dea73fdcf1150f9995dc01052e6cde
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
$ docker pull gradle@sha256:9bca2429aeaa9542abe8ed3fa9dfdf494ceaa5528a670c50cb5b85f81cddf2eb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **341.0 MB (340992171 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9020e1fabe8e120b96908237b7bb1e4191b0d77ccc2d00bf752d7c6dfbac8c21`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`
-	Default Command: `["gradle"]`

```dockerfile
# Mon, 14 Dec 2026 06:18:44 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Mon, 14 Dec 2026 06:18:44 GMT
LABEL maintainer="Red Hat, Inc."
# Mon, 14 Dec 2026 06:18:44 GMT
LABEL vendor="Red Hat, Inc."
# Mon, 14 Dec 2026 06:18:44 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Mon, 14 Dec 2026 06:18:44 GMT
LABEL com.redhat.component="ubi10-minimal-container"       name="ubi10/ubi-minimal"       version="10.3"       cpe="cpe:/o:redhat:enterprise_linux:10.3"       distribution-scope="public"
# Mon, 14 Dec 2026 06:18:44 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Mon, 14 Dec 2026 06:18:44 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 10."
# Mon, 14 Dec 2026 06:18:44 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Mon, 14 Dec 2026 06:18:44 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Mon, 14 Dec 2026 06:18:44 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 10 Minimal"
# Mon, 14 Dec 2026 06:18:44 GMT
LABEL io.openshift.expose-services=""
# Mon, 14 Dec 2026 06:18:44 GMT
LABEL io.openshift.tags="minimal rhel10"
# Mon, 14 Dec 2026 06:18:44 GMT
ENV container oci
# Mon, 14 Dec 2026 06:18:45 GMT
COPY dir:7d3488795de00503d9f51bb40606c37087f3214cb49f84d4057a71c9c90dc15d in /      
# Mon, 14 Dec 2026 06:18:45 GMT
COPY file:5de33b5fc08b00635bccf9134a18978dba13e2250aa51838f9969515a3957847 in /etc/yum.repos.d/.      
# Mon, 14 Dec 2026 06:18:45 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 06:18:45 GMT
COPY dir:d948bbd6fa8189f04e5959127b5382947afe6ba256eb206df37574d69e711881 in /usr/share/buildinfo/      
# Mon, 14 Dec 2026 06:18:46 GMT
COPY dir:d948bbd6fa8189f04e5959127b5382947afe6ba256eb206df37574d69e711881 in /root/buildinfo/      
# Mon, 14 Dec 2026 06:18:46 GMT
LABEL "org.opencontainers.image.created"="2026-12-14T06:18:20Z" "org.opencontainers.image.revision"="2898f2f2eda3cd80b14c14bb24929c1dc417f0d7" "build-date"="2026-12-14T06:18:20Z" "architecture"="x86_64" "vcs-ref"="2898f2f2eda3cd80b14c14bb24929c1dc417f0d7" "vcs-type"="git" "release"="1797228972"org.opencontainers.image.created=2026-12-14T06:18:20Z,org.opencontainers.image.revision=2898f2f2eda3cd80b14c14bb24929c1dc417f0d7
# Mon, 14 Dec 2026 21:43:14 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 14 Dec 2026 21:43:14 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 14 Dec 2026 21:43:14 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Mon, 14 Dec 2026 21:43:14 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en         gnupg2     ;     microdnf clean all # buildkit
# Mon, 14 Dec 2026 21:43:14 GMT
ENV JAVA_VERSION=jdk-25.0.5.1+2
# Mon, 14 Dec 2026 21:43:19 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='c37879e0d08eeb1baa69fcbb7758cd455b7b1c0ceab1e2a136ccb1713c530984';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jdk_aarch64_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        ppc64le)          ESUM='cfffd074eb1fb7a7b38cae9341363c1c35094a5b5f7d49c08b406159dae65872';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jdk_ppc64le_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        s390x)          ESUM='01da4a2bbc08b3d7afb44de5bb83e2fbd838e06b83aabf3ca0204f916438e339';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jdk_s390x_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        x86_64)          ESUM='760f91b22c3efc9bd1b64ff950598231be82928cc807e30691a0e7a2995a62c0';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jdk_x64_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip; # buildkit
# Mon, 14 Dec 2026 21:43:21 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Mon, 14 Dec 2026 21:43:21 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Mon, 14 Dec 2026 21:43:21 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Mon, 14 Dec 2026 21:43:21 GMT
CMD ["jshell"]
# Mon, 14 Dec 2026 22:09:00 GMT
CMD ["gradle"]
# Mon, 14 Dec 2026 22:09:00 GMT
ENV GRADLE_HOME=/opt/gradle
# Mon, 14 Dec 2026 22:09:00 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 101 gradle     && useradd --system --gid gradle --uid 101 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Mon, 14 Dec 2026 22:09:00 GMT
VOLUME [/home/gradle/.gradle]
# Mon, 14 Dec 2026 22:09:00 GMT
WORKDIR /home/gradle
# Mon, 14 Dec 2026 22:09:06 GMT
RUN set -o errexit -o nounset     && microdnf install -y         make         curl         wget         tar                 findutils                 unzip         which                 git         git-lfs         subversion     && microdnf clean all         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which svn # buildkit
# Mon, 14 Dec 2026 22:09:06 GMT
ENV GRADLE_VERSION=9.9.4
# Mon, 14 Dec 2026 22:09:06 GMT
ARG GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
# Mon, 14 Dec 2026 22:09:08 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Mon, 14 Dec 2026 22:09:08 GMT
USER gradle
# Mon, 14 Dec 2026 22:09:09 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Mon, 14 Dec 2026 22:09:09 GMT
USER root
```

-	Layers:
	-	`sha256:b2e3d6f312f235c6d2a70b54a5e47c3cca5817f8d5d23a250650bfa2b5593407`  
		Last Modified: Mon, 14 Dec 2026 07:22:24 GMT  
		Size: 35.0 MB (35001437 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2284a6ca865dc692e0ee96265d8f64d9eb26760caae899955f508bcb4e5970f8`  
		Last Modified: Mon, 14 Dec 2026 21:43:37 GMT  
		Size: 38.0 MB (38047369 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:30d20e3ba9cbac8d30212c01bde90c6f39b1d22a2cc3ae0b34e4fab693b66280`  
		Last Modified: Mon, 14 Dec 2026 21:43:38 GMT  
		Size: 92.6 MB (92614086 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ca3583413dce67fcf7eed1b26a39a1d55ff615af21a16210f0114dba5139e2fe`  
		Last Modified: Mon, 14 Dec 2026 21:43:35 GMT  
		Size: 129.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a98514430ca8a60a7f50fcf88a2f18dc43b539f21df19529eb9effa10c469e81`  
		Last Modified: Mon, 14 Dec 2026 21:43:36 GMT  
		Size: 2.5 KB (2471 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ec4db41f4ab2a828ae8501f45115c0bbad449740951b51e071e968d8b6b212f1`  
		Last Modified: Mon, 14 Dec 2026 22:09:26 GMT  
		Size: 1.6 KB (1586 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b45442669322146089eb5bacb07b86af4afa192adf116298425a660b7af8c972`  
		Last Modified: Mon, 14 Dec 2026 22:09:28 GMT  
		Size: 40.3 MB (40328130 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:985eeed4fd1ab748ffd21f1e7d8fe7d180fe80207da89bd855dd20a67df12c99`  
		Last Modified: Mon, 14 Dec 2026 22:09:30 GMT  
		Size: 135.0 MB (134971314 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4b7ca0374ab912eba6c199e0783df2849f45e3fc8be18f333568cbc765d033e1`  
		Last Modified: Mon, 14 Dec 2026 22:09:26 GMT  
		Size: 25.6 KB (25617 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk25-ubi10` - unknown; unknown

```console
$ docker pull gradle@sha256:4862f6bff630519c51c9e0fe2dcca39b431957394bd66cfeec8c7a8586d1c60c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.1 MB (7081584 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:24292d8a929735d91a849efaad30154be7e420f6e7e85c4e7ac9fb9f35a49726`

```dockerfile
```

-	Layers:
	-	`sha256:9d348fd3d7fbff3611166272655518f2fab1b1b559f026bbfa7792b123dd2407`  
		Last Modified: Mon, 14 Dec 2026 22:09:26 GMT  
		Size: 7.1 MB (7056567 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7b5bad16f83a6318ed7fa457cbed446675462378732a1530e68623649c212e69`  
		Last Modified: Mon, 14 Dec 2026 22:09:26 GMT  
		Size: 25.0 KB (25017 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:9-jdk25-ubi10` - linux; arm64 variant v8

```console
$ docker pull gradle@sha256:94ffb645c62f0f0a4f5f060ad9e8ad1f146205df69176c112c2fb64edd29a364
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **337.5 MB (337466434 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b2cadfe437e9d9e083ba090a1aaf2fa08f63a6f9779b2a0369060c8a0db59ee0`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`
-	Default Command: `["gradle"]`

```dockerfile
# Mon, 14 Dec 2026 06:21:09 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Mon, 14 Dec 2026 06:21:09 GMT
LABEL maintainer="Red Hat, Inc."
# Mon, 14 Dec 2026 06:21:10 GMT
LABEL vendor="Red Hat, Inc."
# Mon, 14 Dec 2026 06:21:10 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Mon, 14 Dec 2026 06:21:10 GMT
LABEL com.redhat.component="ubi10-minimal-container"       name="ubi10/ubi-minimal"       version="10.3"       cpe="cpe:/o:redhat:enterprise_linux:10.3"       distribution-scope="public"
# Mon, 14 Dec 2026 06:21:10 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Mon, 14 Dec 2026 06:21:10 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 10."
# Mon, 14 Dec 2026 06:21:10 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Mon, 14 Dec 2026 06:21:10 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Mon, 14 Dec 2026 06:21:10 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 10 Minimal"
# Mon, 14 Dec 2026 06:21:10 GMT
LABEL io.openshift.expose-services=""
# Mon, 14 Dec 2026 06:21:10 GMT
LABEL io.openshift.tags="minimal rhel10"
# Mon, 14 Dec 2026 06:21:10 GMT
ENV container oci
# Mon, 14 Dec 2026 06:21:11 GMT
COPY dir:35202a88aae820fd093a7f8151cc02c4e9fd1658524da28cb153bf1c4e2972a3 in /      
# Mon, 14 Dec 2026 06:21:12 GMT
COPY file:5de33b5fc08b00635bccf9134a18978dba13e2250aa51838f9969515a3957847 in /etc/yum.repos.d/.      
# Mon, 14 Dec 2026 06:21:12 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 06:21:12 GMT
COPY dir:0b0c5be4271031b1ca24357573962a2d5c19b97adf660ead210f95883890ae7c in /usr/share/buildinfo/      
# Mon, 14 Dec 2026 06:21:12 GMT
COPY dir:0b0c5be4271031b1ca24357573962a2d5c19b97adf660ead210f95883890ae7c in /root/buildinfo/      
# Mon, 14 Dec 2026 06:21:13 GMT
LABEL "org.opencontainers.image.created"="2026-12-14T06:20:39Z" "org.opencontainers.image.revision"="2898f2f2eda3cd80b14c14bb24929c1dc417f0d7" "build-date"="2026-12-14T06:20:39Z" "architecture"="aarch64" "vcs-ref"="2898f2f2eda3cd80b14c14bb24929c1dc417f0d7" "vcs-type"="git" "release"="1797228972"org.opencontainers.image.created=2026-12-14T06:20:39Z,org.opencontainers.image.revision=2898f2f2eda3cd80b14c14bb24929c1dc417f0d7
# Mon, 14 Dec 2026 21:41:26 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 14 Dec 2026 21:41:26 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 14 Dec 2026 21:41:26 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Mon, 14 Dec 2026 21:41:26 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en         gnupg2     ;     microdnf clean all # buildkit
# Mon, 14 Dec 2026 21:41:26 GMT
ENV JAVA_VERSION=jdk-25.0.5.1+2
# Mon, 14 Dec 2026 21:42:09 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='c37879e0d08eeb1baa69fcbb7758cd455b7b1c0ceab1e2a136ccb1713c530984';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jdk_aarch64_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        ppc64le)          ESUM='cfffd074eb1fb7a7b38cae9341363c1c35094a5b5f7d49c08b406159dae65872';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jdk_ppc64le_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        s390x)          ESUM='01da4a2bbc08b3d7afb44de5bb83e2fbd838e06b83aabf3ca0204f916438e339';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jdk_s390x_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        x86_64)          ESUM='760f91b22c3efc9bd1b64ff950598231be82928cc807e30691a0e7a2995a62c0';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jdk_x64_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip; # buildkit
# Mon, 14 Dec 2026 21:42:10 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Mon, 14 Dec 2026 21:42:10 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Mon, 14 Dec 2026 21:42:10 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Mon, 14 Dec 2026 21:42:10 GMT
CMD ["jshell"]
# Mon, 14 Dec 2026 22:08:59 GMT
CMD ["gradle"]
# Mon, 14 Dec 2026 22:08:59 GMT
ENV GRADLE_HOME=/opt/gradle
# Mon, 14 Dec 2026 22:08:59 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 101 gradle     && useradd --system --gid gradle --uid 101 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Mon, 14 Dec 2026 22:08:59 GMT
VOLUME [/home/gradle/.gradle]
# Mon, 14 Dec 2026 22:08:59 GMT
WORKDIR /home/gradle
# Mon, 14 Dec 2026 22:09:06 GMT
RUN set -o errexit -o nounset     && microdnf install -y         make         curl         wget         tar                 findutils                 unzip         which                 git         git-lfs         subversion     && microdnf clean all         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which svn # buildkit
# Mon, 14 Dec 2026 22:09:06 GMT
ENV GRADLE_VERSION=9.9.4
# Mon, 14 Dec 2026 22:09:06 GMT
ARG GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
# Mon, 14 Dec 2026 22:09:09 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Mon, 14 Dec 2026 22:09:09 GMT
USER gradle
# Mon, 14 Dec 2026 22:09:09 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Mon, 14 Dec 2026 22:09:09 GMT
USER root
```

-	Layers:
	-	`sha256:a25dd8333a96e96f02c442d3280df00a2c45e833bd5f95b565d3e949255003e4`  
		Last Modified: Mon, 14 Dec 2026 07:22:27 GMT  
		Size: 33.2 MB (33166438 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:faee047255ed4c56a5072d273093aa886d1a8a619786c494d1065b5c776466a7`  
		Last Modified: Mon, 14 Dec 2026 21:41:53 GMT  
		Size: 38.0 MB (37969642 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b5535772fdb8316ed7904ca3e3a85165fb8d2da3db75eeaf7a94c15d099c927b`  
		Last Modified: Mon, 14 Dec 2026 21:42:29 GMT  
		Size: 91.6 MB (91554905 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:71ef32f1a18504c142d0121c1bfdd3c71d1f24a8e8cd1d8bdc6fd25d68a95715`  
		Last Modified: Mon, 14 Dec 2026 21:42:27 GMT  
		Size: 130.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c5c31640a913c2a0d54ad6f0734f758dae2501e208d858219a4070f4fa6c84e3`  
		Last Modified: Mon, 14 Dec 2026 21:42:27 GMT  
		Size: 2.5 KB (2470 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a2eec009535d1b2be790dc786374cb5c99702129621c877886329ab43f02ea11`  
		Last Modified: Mon, 14 Dec 2026 22:09:28 GMT  
		Size: 1.6 KB (1584 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8e7a2787977189f3252ea496b8d71c07616f11a487ee2726e9510a7d8ee80042`  
		Last Modified: Mon, 14 Dec 2026 22:09:30 GMT  
		Size: 39.8 MB (39770581 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:57e715d74b44aa04b0af23d447c3c18a36c57e8c45c881d64a220c843b9eb0b1`  
		Last Modified: Mon, 14 Dec 2026 22:09:32 GMT  
		Size: 135.0 MB (134971318 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3ebfb06898d2aeba55a755ed13b631d324358e31c8c825e6d3ebf6c134537625`  
		Last Modified: Mon, 14 Dec 2026 22:09:28 GMT  
		Size: 29.3 KB (29334 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk25-ubi10` - unknown; unknown

```console
$ docker pull gradle@sha256:7e7905772d3127b2ea97fe8a08914825dad4eddf5c2907f1b2379579ce6fecaf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.1 MB (7080082 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9f9f7a33051f10a3f346e28411d8b1695f38e1594ddf953cb05b8aa795261d18`

```dockerfile
```

-	Layers:
	-	`sha256:edc5e8991569ff7d34d9e388f0b2aecd291d4cd6684422c3290ecf8e7727a6bc`  
		Last Modified: Mon, 14 Dec 2026 22:09:29 GMT  
		Size: 7.1 MB (7054844 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:153ea8ff3eb59d8b3b0fcbfc1a23287b5a5ba9dccb11bb577b9ece672d371080`  
		Last Modified: Mon, 14 Dec 2026 22:09:28 GMT  
		Size: 25.2 KB (25238 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:9-jdk25-ubi10` - linux; ppc64le

```console
$ docker pull gradle@sha256:9c1db6bade2b3dc9af925d991bb6a7a1262cf0f275405a0cde6055758d327651
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **346.1 MB (346138108 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3920a5dea40b1b89f16b7d621043558dd03775502e7012c9aa21ce874727e58d`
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
ENV JAVA_VERSION=jdk-25.0.5.1+2
# Mon, 14 Dec 2026 21:47:31 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='c37879e0d08eeb1baa69fcbb7758cd455b7b1c0ceab1e2a136ccb1713c530984';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jdk_aarch64_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        ppc64le)          ESUM='cfffd074eb1fb7a7b38cae9341363c1c35094a5b5f7d49c08b406159dae65872';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jdk_ppc64le_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        s390x)          ESUM='01da4a2bbc08b3d7afb44de5bb83e2fbd838e06b83aabf3ca0204f916438e339';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jdk_s390x_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        x86_64)          ESUM='760f91b22c3efc9bd1b64ff950598231be82928cc807e30691a0e7a2995a62c0';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jdk_x64_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip; # buildkit
# Mon, 14 Dec 2026 21:47:35 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Mon, 14 Dec 2026 21:47:36 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Mon, 14 Dec 2026 21:47:36 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Mon, 14 Dec 2026 21:47:36 GMT
CMD ["jshell"]
# Mon, 14 Dec 2026 22:14:55 GMT
CMD ["gradle"]
# Mon, 14 Dec 2026 22:14:55 GMT
ENV GRADLE_HOME=/opt/gradle
# Mon, 14 Dec 2026 22:14:55 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 101 gradle     && useradd --system --gid gradle --uid 101 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Mon, 14 Dec 2026 22:14:55 GMT
VOLUME [/home/gradle/.gradle]
# Mon, 14 Dec 2026 22:14:55 GMT
WORKDIR /home/gradle
# Mon, 14 Dec 2026 22:15:08 GMT
RUN set -o errexit -o nounset     && microdnf install -y         make         curl         wget         tar                 findutils                 unzip         which                 git         git-lfs         subversion     && microdnf clean all         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which svn # buildkit
# Mon, 14 Dec 2026 22:15:08 GMT
ENV GRADLE_VERSION=9.9.4
# Mon, 14 Dec 2026 22:15:08 GMT
ARG GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
# Mon, 14 Dec 2026 22:15:14 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Mon, 14 Dec 2026 22:15:14 GMT
USER gradle
# Mon, 14 Dec 2026 22:15:17 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Mon, 14 Dec 2026 22:15:17 GMT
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
	-	`sha256:3830c9fb0c41c37b9bd431b7c970aff30431742656260d956ed3e42d54e11dbc`  
		Last Modified: Mon, 14 Dec 2026 21:48:17 GMT  
		Size: 90.1 MB (90121473 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1b4031dedcd523c47fc239533f217c0185d05225cbfdc698b8d8ad1902949d1b`  
		Last Modified: Mon, 14 Dec 2026 21:48:15 GMT  
		Size: 129.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a0411b6b42a5599cbb731b1beac20d69fd20d075f615938c33c5ac9a9081ee06`  
		Last Modified: Mon, 14 Dec 2026 21:48:15 GMT  
		Size: 2.5 KB (2471 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3582a23f98faebbd37a7af364d1c40d83965f8ef7b1a5c772c08d0185b19a201`  
		Last Modified: Mon, 14 Dec 2026 22:16:00 GMT  
		Size: 1.6 KB (1583 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:acef6531e1388e0d87e09b59fd7f379bfe2cb88aac5aafbd1ac1e637ffe33b3e`  
		Last Modified: Mon, 14 Dec 2026 22:16:02 GMT  
		Size: 42.1 MB (42082452 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:648d27f9629f91383dd8a5e55d3355841a6bea424b28fc6d2619951b24f59ac0`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 135.0 MB (134971318 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:62c1da83d22ab595fcede9ad7fc9ac9517f3b4fe3c1e7f535f4bc2beb3cdf92d`  
		Last Modified: Mon, 14 Dec 2026 22:16:00 GMT  
		Size: 376.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk25-ubi10` - unknown; unknown

```console
$ docker pull gradle@sha256:64e146aeced4d5bc5e19401e9aa6e9d3b06120b8437b0ec956c16eeb7161666b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.1 MB (7054548 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0a11252e65529ddb135fc3fdf3ff01e6313c117a8c61bb3253dc81fdbd67675d`

```dockerfile
```

-	Layers:
	-	`sha256:31d7685969c08efc909566ec6d9c1ee494da0a4a95b1c581e3dc9024203c7d5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:00 GMT  
		Size: 7.0 MB (7029448 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0e13a9eba5880395f57ea3069df5cda2b8762a86d7036724bcb6a3a4e378576d`  
		Last Modified: Mon, 14 Dec 2026 22:16:00 GMT  
		Size: 25.1 KB (25100 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:9-jdk25-ubi10` - linux; s390x

```console
$ docker pull gradle@sha256:7281191ced49c5c203e72c7562f2d7b11c1ef62ede63e35e26f9fd8dcb1dbdc2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **338.8 MB (338813712 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0569b6ae80b09a3e1e585bf777b541616071f42aafe03497fad3897d9e515107`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`
-	Default Command: `["gradle"]`

```dockerfile
# Mon, 14 Dec 2026 06:41:14 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Mon, 14 Dec 2026 06:41:14 GMT
LABEL maintainer="Red Hat, Inc."
# Mon, 14 Dec 2026 06:41:14 GMT
LABEL vendor="Red Hat, Inc."
# Mon, 14 Dec 2026 06:41:14 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Mon, 14 Dec 2026 06:41:14 GMT
LABEL com.redhat.component="ubi10-minimal-container"       name="ubi10/ubi-minimal"       version="10.3"       cpe="cpe:/o:redhat:enterprise_linux:10.3"       distribution-scope="public"
# Mon, 14 Dec 2026 06:41:14 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Mon, 14 Dec 2026 06:41:14 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 10."
# Mon, 14 Dec 2026 06:41:14 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Mon, 14 Dec 2026 06:41:14 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Mon, 14 Dec 2026 06:41:14 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 10 Minimal"
# Mon, 14 Dec 2026 06:41:15 GMT
LABEL io.openshift.expose-services=""
# Mon, 14 Dec 2026 06:41:15 GMT
LABEL io.openshift.tags="minimal rhel10"
# Mon, 14 Dec 2026 06:41:15 GMT
ENV container oci
# Mon, 14 Dec 2026 06:41:15 GMT
COPY dir:d1cfa39bfb65720b56372c3ee31fc321cf94533f3ba73533c5b6188300c2c811 in /      
# Mon, 14 Dec 2026 06:41:16 GMT
COPY file:5de33b5fc08b00635bccf9134a18978dba13e2250aa51838f9969515a3957847 in /etc/yum.repos.d/.      
# Mon, 14 Dec 2026 06:41:16 GMT
CMD ["/bin/bash"]
# Mon, 14 Dec 2026 06:41:16 GMT
COPY dir:539b88203493f305d11572376430385c8308fb88b7c7b864daf61cd78f076a33 in /usr/share/buildinfo/      
# Mon, 14 Dec 2026 06:41:16 GMT
COPY dir:539b88203493f305d11572376430385c8308fb88b7c7b864daf61cd78f076a33 in /root/buildinfo/      
# Mon, 14 Dec 2026 06:41:17 GMT
LABEL "org.opencontainers.image.created"="2026-12-14T06:40:01Z" "org.opencontainers.image.revision"="2898f2f2eda3cd80b14c14bb24929c1dc417f0d7" "build-date"="2026-12-14T06:40:01Z" "architecture"="s390x" "vcs-ref"="2898f2f2eda3cd80b14c14bb24929c1dc417f0d7" "vcs-type"="git" "release"="1797228972"org.opencontainers.image.created=2026-12-14T06:40:01Z,org.opencontainers.image.revision=2898f2f2eda3cd80b14c14bb24929c1dc417f0d7
# Mon, 14 Dec 2026 21:37:28 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 14 Dec 2026 21:37:28 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 14 Dec 2026 21:37:28 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Mon, 14 Dec 2026 21:37:28 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en         gnupg2     ;     microdnf clean all # buildkit
# Mon, 14 Dec 2026 21:37:28 GMT
ENV JAVA_VERSION=jdk-25.0.5.1+2
# Mon, 14 Dec 2026 21:39:38 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='c37879e0d08eeb1baa69fcbb7758cd455b7b1c0ceab1e2a136ccb1713c530984';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jdk_aarch64_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        ppc64le)          ESUM='cfffd074eb1fb7a7b38cae9341363c1c35094a5b5f7d49c08b406159dae65872';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jdk_ppc64le_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        s390x)          ESUM='01da4a2bbc08b3d7afb44de5bb83e2fbd838e06b83aabf3ca0204f916438e339';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jdk_s390x_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        x86_64)          ESUM='760f91b22c3efc9bd1b64ff950598231be82928cc807e30691a0e7a2995a62c0';          BINARY_URL='https://github.com/adoptium/temurin25-binaries/releases/download/jdk-25.0.5.1%2B2/OpenJDK25U-jdk_x64_linux_hotspot_25.0.5.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip; # buildkit
# Mon, 14 Dec 2026 21:39:39 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Mon, 14 Dec 2026 21:39:39 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Mon, 14 Dec 2026 21:39:39 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Mon, 14 Dec 2026 21:39:39 GMT
CMD ["jshell"]
# Mon, 14 Dec 2026 22:07:51 GMT
CMD ["gradle"]
# Mon, 14 Dec 2026 22:07:51 GMT
ENV GRADLE_HOME=/opt/gradle
# Mon, 14 Dec 2026 22:07:51 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 101 gradle     && useradd --system --gid gradle --uid 101 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Mon, 14 Dec 2026 22:07:51 GMT
VOLUME [/home/gradle/.gradle]
# Mon, 14 Dec 2026 22:07:51 GMT
WORKDIR /home/gradle
# Mon, 14 Dec 2026 22:07:59 GMT
RUN set -o errexit -o nounset     && microdnf install -y         make         curl         wget         tar                 findutils                 unzip         which                 git         git-lfs         subversion     && microdnf clean all         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which svn # buildkit
# Mon, 14 Dec 2026 22:07:59 GMT
ENV GRADLE_VERSION=9.9.4
# Mon, 14 Dec 2026 22:07:59 GMT
ARG GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
# Mon, 14 Dec 2026 22:08:03 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Mon, 14 Dec 2026 22:08:03 GMT
USER gradle
# Mon, 14 Dec 2026 22:08:03 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Mon, 14 Dec 2026 22:08:03 GMT
USER root
```

-	Layers:
	-	`sha256:f478f555ab7537e2eaa1e425e2c28c64d7cca58f6a09dc10edf9e99ad3155d59`  
		Last Modified: Mon, 14 Dec 2026 12:19:29 GMT  
		Size: 34.8 MB (34830615 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2e766712fbe39b8563190f69398bfa85e4005fe49daf1e82284512a65de86b34`  
		Last Modified: Mon, 14 Dec 2026 21:37:57 GMT  
		Size: 38.4 MB (38438276 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7e792d3e196c6219124b93e849027a6531b118bba1cc107ec90ddb3195f3cfae`  
		Last Modified: Mon, 14 Dec 2026 21:40:04 GMT  
		Size: 88.1 MB (88073754 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:78fc37d18e978827418f63e879c985416a4cd1a34b2d21a92c2a819ece8d2ab9`  
		Last Modified: Mon, 14 Dec 2026 21:40:02 GMT  
		Size: 129.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5855e457e3d179731810424c3cf397c28a8dfedf56814e7948939812618d5c26`  
		Last Modified: Mon, 14 Dec 2026 21:40:02 GMT  
		Size: 2.5 KB (2470 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bca434e77a430b9fc71d09ce5e07c03c462bff9c239ecffae954d9d0a2adacf2`  
		Last Modified: Mon, 14 Dec 2026 22:08:28 GMT  
		Size: 1.6 KB (1588 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8a5dfb057120fc7d97b59111463f6cc77ccfbdce16b2d36250f246186e8df353`  
		Last Modified: Mon, 14 Dec 2026 22:08:29 GMT  
		Size: 42.5 MB (42495175 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7432e035c9979999b4f36c34ebcf0651c66a9ae774b1aacc68b74568a9656de7`  
		Last Modified: Mon, 14 Dec 2026 22:08:31 GMT  
		Size: 135.0 MB (134971295 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3f0e1239b46b69e3c17c79a2dd187572d6524b89b69091366247bd4e8935f9c6`  
		Last Modified: Mon, 14 Dec 2026 22:08:28 GMT  
		Size: 378.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk25-ubi10` - unknown; unknown

```console
$ docker pull gradle@sha256:13414501b3edf76f5d0d0ff7da3de30d0ef2a1f715f6c5c822049cefd5779dee
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.0 MB (7044930 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:29151dc5f6f99c696c1e5f320d971eb8ff6553e74bad6be565ae5f4e66f5b22e`

```dockerfile
```

-	Layers:
	-	`sha256:ac08e08c71f4d2e41564e707b0e576e7a06c363fb4632a7a387a83a13dd8d758`  
		Last Modified: Mon, 14 Dec 2026 22:08:28 GMT  
		Size: 7.0 MB (7019915 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3c6e455469a99c696c81b335c5669a01c33bd26c2178da200bac79ef341e71d1`  
		Last Modified: Mon, 14 Dec 2026 22:08:28 GMT  
		Size: 25.0 KB (25015 bytes)  
		MIME: application/vnd.in-toto+json
