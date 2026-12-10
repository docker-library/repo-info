## `gradle:9-jdk17-ubi9`

```console
$ docker pull gradle@sha256:3282b3fb805f95a172dc463f3778e43429e8f9625ff6eb928a28b26a4bd755a2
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
$ docker pull gradle@sha256:5cc9e9bfce1ea56eea121836a9cf6c6f1abf9141c7a253e4e96c4d2fd9e08804
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **390.6 MB (390633035 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:42216364258fe85b459dee612bd973898b43c8b279f30be50ae963f67a1c9cc5`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`
-	Default Command: `["gradle"]`

```dockerfile
# Tue, 08 Dec 2026 18:13:56 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Tue, 08 Dec 2026 18:13:56 GMT
LABEL maintainer="Red Hat, Inc."
# Tue, 08 Dec 2026 18:13:56 GMT
LABEL vendor="Red Hat, Inc."
# Tue, 08 Dec 2026 18:13:56 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Tue, 08 Dec 2026 18:13:56 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Tue, 08 Dec 2026 18:13:56 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Tue, 08 Dec 2026 18:13:56 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Tue, 08 Dec 2026 18:13:56 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 08 Dec 2026 18:13:56 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 08 Dec 2026 18:13:56 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Tue, 08 Dec 2026 18:13:56 GMT
LABEL io.openshift.expose-services=""
# Tue, 08 Dec 2026 18:13:56 GMT
LABEL io.openshift.tags="minimal rhel9"
# Tue, 08 Dec 2026 18:13:56 GMT
ENV container oci
# Tue, 08 Dec 2026 18:13:57 GMT
COPY dir:5cb7687a39a4f280dc8c2ce6e026908ea98f028aa988955d5b8b49ed31713e4f in /      
# Tue, 08 Dec 2026 18:13:57 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Tue, 08 Dec 2026 18:13:57 GMT
CMD ["/bin/bash"]
# Tue, 08 Dec 2026 18:13:57 GMT
COPY dir:e8556e37fc751555767850371b7d5a229a33b5338ba6772606aeab0f9b5cbb29 in /usr/share/buildinfo/      
# Tue, 08 Dec 2026 18:13:58 GMT
COPY dir:e8556e37fc751555767850371b7d5a229a33b5338ba6772606aeab0f9b5cbb29 in /root/buildinfo/      
# Tue, 08 Dec 2026 18:13:58 GMT
LABEL "org.opencontainers.image.created"="2026-12-08T18:13:27Z" "org.opencontainers.image.revision"="6f4310aebea6f3ccf292e42477c9e360cadb64b4" "build-date"="2026-12-08T18:13:27Z" "architecture"="x86_64" "vcs-ref"="6f4310aebea6f3ccf292e42477c9e360cadb64b4" "vcs-type"="git" "release"="1796753429"org.opencontainers.image.created=2026-12-08T18:13:27Z,org.opencontainers.image.revision=6f4310aebea6f3ccf292e42477c9e360cadb64b4
# Thu, 10 Dec 2026 00:25:30 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Thu, 10 Dec 2026 00:25:30 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Thu, 10 Dec 2026 00:25:30 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Thu, 10 Dec 2026 00:25:30 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en     ;     microdnf clean all # buildkit
# Thu, 10 Dec 2026 00:25:30 GMT
ENV JAVA_VERSION=jdk-17.0.21.1+2
# Thu, 10 Dec 2026 00:25:59 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='1d808f4b558e9de63d8ba3ead21ffc8b9de204894eff3c19d52c1480aa17cc58';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jdk_aarch64_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        ppc64le)          ESUM='63cc39d8a774a913126117b78ae937e14be148784d48ee374e73b9ae100f2226';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jdk_ppc64le_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        s390x)          ESUM='5eb485f9c907d87aab0523cf8c08a68648ebafe102d0076fed87ce5cf95ee1e2';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jdk_s390x_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        x86_64)          ESUM='0b0ac5eab6db6abaec68c9913bcddb31321e5da411c45073d520d9c125e6f7b4';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jdk_x64_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip; # buildkit
# Thu, 10 Dec 2026 00:26:00 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Thu, 10 Dec 2026 00:26:00 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Thu, 10 Dec 2026 00:26:00 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Thu, 10 Dec 2026 00:26:00 GMT
CMD ["jshell"]
# Thu, 10 Dec 2026 19:23:55 GMT
CMD ["gradle"]
# Thu, 10 Dec 2026 19:23:55 GMT
ENV GRADLE_HOME=/opt/gradle
# Thu, 10 Dec 2026 19:23:55 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 101 gradle     && useradd --system --gid gradle --uid 101 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Thu, 10 Dec 2026 19:23:55 GMT
VOLUME [/home/gradle/.gradle]
# Thu, 10 Dec 2026 19:23:55 GMT
WORKDIR /home/gradle
# Thu, 10 Dec 2026 19:24:01 GMT
RUN set -o errexit -o nounset     && microdnf install -y         make         curl-minimal         wget         tar                 findutils                 unzip         which                 git         git-lfs         subversion     && microdnf clean all         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which svn # buildkit
# Thu, 10 Dec 2026 19:24:01 GMT
ENV GRADLE_VERSION=9.9.4
# Thu, 10 Dec 2026 19:24:01 GMT
ARG GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
# Thu, 10 Dec 2026 19:24:04 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Thu, 10 Dec 2026 19:24:04 GMT
USER gradle
# Thu, 10 Dec 2026 19:24:05 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Thu, 10 Dec 2026 19:24:05 GMT
USER root
```

-	Layers:
	-	`sha256:ebee5880e3eb43ee6b4a396e31b35497ee9a5c1e459700e364367e59580cc002`  
		Last Modified: Tue, 08 Dec 2026 19:57:07 GMT  
		Size: 40.6 MB (40649531 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e388af2bfcec478a9e8510d74880a8eb02825d491a2682c5d1a6a81098914a51`  
		Last Modified: Thu, 10 Dec 2026 00:25:46 GMT  
		Size: 30.9 MB (30886024 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c2c1cae4c4ded6b4ecc35d328ee6eeec4387d5a464cf58e23c2c81e4f69c1323`  
		Last Modified: Thu, 10 Dec 2026 00:26:18 GMT  
		Size: 146.1 MB (146119340 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:17c0e5bc1e819cc3bf4eb4eba4c0d4d8c190acf4a4c834ec8d9f01152fcfe73c`  
		Last Modified: Thu, 10 Dec 2026 00:26:14 GMT  
		Size: 130.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:57d42428a39c2f8c52ea2dbbefad7ba9ad2874d7211209ca3cb972be61946253`  
		Last Modified: Thu, 10 Dec 2026 00:26:14 GMT  
		Size: 2.5 KB (2471 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:27dac6ee2ee18579d015a340888dce833132f9cf0fde43f6aa672798f186c4e0`  
		Last Modified: Thu, 10 Dec 2026 19:24:21 GMT  
		Size: 1.7 KB (1715 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4767c51ebbecf3379c97211c8422ab57106321d9942555e0baf1dd271b498f4e`  
		Last Modified: Thu, 10 Dec 2026 19:24:23 GMT  
		Size: 38.0 MB (37976849 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d63e9cd4cd203e7f96a719aa0caa4f22a844484ea08a4e632057ea5df14e73a3`  
		Last Modified: Thu, 10 Dec 2026 19:24:25 GMT  
		Size: 135.0 MB (134971320 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:66df4bbbe722404eebf4f410d980e3240362912e4cab4e94417c8ab93d1205cc`  
		Last Modified: Thu, 10 Dec 2026 19:24:21 GMT  
		Size: 25.6 KB (25623 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk17-ubi9` - unknown; unknown

```console
$ docker pull gradle@sha256:774a7a07e1315f24c59fad62b361db540b00ae06bebd97c49ef5cfa3bb0f3aae
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.5 MB (5452488 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:217a038850ae20236e695052a1d27c894aebf6cc6b86ee0e334054e26d1d60de`

```dockerfile
```

-	Layers:
	-	`sha256:eb2e1483c2aca721ef2ede4096a685a0e1ecc93c1253dd3ab5bce594ce1b72d6`  
		Last Modified: Thu, 10 Dec 2026 19:24:22 GMT  
		Size: 5.4 MB (5429284 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e197a79649507020834a7a8537c4d208817a6b64aac7d84c519c24076f7bc0bf`  
		Last Modified: Thu, 10 Dec 2026 19:24:21 GMT  
		Size: 23.2 KB (23204 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:9-jdk17-ubi9` - linux; arm64 variant v8

```console
$ docker pull gradle@sha256:dab515eb994230221ad9757aca17c5895973c1174b29dfd4d085bcd161d9620c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **386.7 MB (386748697 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b1844c862f81a5a962ed5d72f415ba589977f2392232ac19799115fd9338a69b`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`
-	Default Command: `["gradle"]`

```dockerfile
# Tue, 08 Dec 2026 18:14:39 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Tue, 08 Dec 2026 18:14:39 GMT
LABEL maintainer="Red Hat, Inc."
# Tue, 08 Dec 2026 18:14:39 GMT
LABEL vendor="Red Hat, Inc."
# Tue, 08 Dec 2026 18:14:39 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Tue, 08 Dec 2026 18:14:39 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Tue, 08 Dec 2026 18:14:39 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Tue, 08 Dec 2026 18:14:39 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Tue, 08 Dec 2026 18:14:39 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 08 Dec 2026 18:14:39 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 08 Dec 2026 18:14:39 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Tue, 08 Dec 2026 18:14:40 GMT
LABEL io.openshift.expose-services=""
# Tue, 08 Dec 2026 18:14:40 GMT
LABEL io.openshift.tags="minimal rhel9"
# Tue, 08 Dec 2026 18:14:40 GMT
ENV container oci
# Tue, 08 Dec 2026 18:14:41 GMT
COPY dir:f5a3aae24c08550af393737d50e96520b856fa6947ae3d98a53ff3eddbb6169e in /      
# Tue, 08 Dec 2026 18:14:41 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Tue, 08 Dec 2026 18:14:41 GMT
CMD ["/bin/bash"]
# Tue, 08 Dec 2026 18:14:42 GMT
COPY dir:2fd6a352a06823187ddc14eac0567f58ce89939d19fd606a6e3313dfb3a52a86 in /usr/share/buildinfo/      
# Tue, 08 Dec 2026 18:14:42 GMT
COPY dir:2fd6a352a06823187ddc14eac0567f58ce89939d19fd606a6e3313dfb3a52a86 in /root/buildinfo/      
# Tue, 08 Dec 2026 18:14:42 GMT
LABEL "org.opencontainers.image.created"="2026-12-08T18:14:06Z" "org.opencontainers.image.revision"="6f4310aebea6f3ccf292e42477c9e360cadb64b4" "build-date"="2026-12-08T18:14:06Z" "architecture"="aarch64" "vcs-ref"="6f4310aebea6f3ccf292e42477c9e360cadb64b4" "vcs-type"="git" "release"="1796753429"org.opencontainers.image.created=2026-12-08T18:14:06Z,org.opencontainers.image.revision=6f4310aebea6f3ccf292e42477c9e360cadb64b4
# Thu, 10 Dec 2026 00:25:15 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Thu, 10 Dec 2026 00:25:15 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Thu, 10 Dec 2026 00:25:15 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Thu, 10 Dec 2026 00:25:15 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en     ;     microdnf clean all # buildkit
# Thu, 10 Dec 2026 00:25:15 GMT
ENV JAVA_VERSION=jdk-17.0.21.1+2
# Thu, 10 Dec 2026 00:25:23 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='1d808f4b558e9de63d8ba3ead21ffc8b9de204894eff3c19d52c1480aa17cc58';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jdk_aarch64_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        ppc64le)          ESUM='63cc39d8a774a913126117b78ae937e14be148784d48ee374e73b9ae100f2226';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jdk_ppc64le_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        s390x)          ESUM='5eb485f9c907d87aab0523cf8c08a68648ebafe102d0076fed87ce5cf95ee1e2';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jdk_s390x_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        x86_64)          ESUM='0b0ac5eab6db6abaec68c9913bcddb31321e5da411c45073d520d9c125e6f7b4';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jdk_x64_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip; # buildkit
# Thu, 10 Dec 2026 00:25:24 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Thu, 10 Dec 2026 00:25:24 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Thu, 10 Dec 2026 00:25:24 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Thu, 10 Dec 2026 00:25:24 GMT
CMD ["jshell"]
# Thu, 10 Dec 2026 20:13:45 GMT
CMD ["gradle"]
# Thu, 10 Dec 2026 20:13:45 GMT
ENV GRADLE_HOME=/opt/gradle
# Thu, 10 Dec 2026 20:13:45 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 101 gradle     && useradd --system --gid gradle --uid 101 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Thu, 10 Dec 2026 20:13:45 GMT
VOLUME [/home/gradle/.gradle]
# Thu, 10 Dec 2026 20:13:45 GMT
WORKDIR /home/gradle
# Thu, 10 Dec 2026 20:13:52 GMT
RUN set -o errexit -o nounset     && microdnf install -y         make         curl-minimal         wget         tar                 findutils                 unzip         which                 git         git-lfs         subversion     && microdnf clean all         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which svn # buildkit
# Thu, 10 Dec 2026 20:13:52 GMT
ENV GRADLE_VERSION=9.9.4
# Thu, 10 Dec 2026 20:13:52 GMT
ARG GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
# Thu, 10 Dec 2026 20:13:56 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Thu, 10 Dec 2026 20:13:56 GMT
USER gradle
# Thu, 10 Dec 2026 20:13:57 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Thu, 10 Dec 2026 20:13:57 GMT
USER root
```

-	Layers:
	-	`sha256:5807e83d29b1b099bfb5003e045751f7de41d3e88fa0a9a87651009611a48a7d`  
		Last Modified: Wed, 09 Dec 2026 00:14:09 GMT  
		Size: 38.7 MB (38713391 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0a0b5a68e4b4106b8d18b933ee09a1a3697902c8e9da3d46ddbea20fad62cdae`  
		Last Modified: Thu, 10 Dec 2026 00:25:42 GMT  
		Size: 30.8 MB (30787114 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e24f53b8f1ab6362b4d5c26e6cd29d933756997fb446444a7935dbc8f305da91`  
		Last Modified: Thu, 10 Dec 2026 00:25:45 GMT  
		Size: 145.0 MB (144999638 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1ba5f4f4e968deea1955ff490db47bf82bb27642bf92e372be232a7549576baf`  
		Last Modified: Thu, 10 Dec 2026 00:25:41 GMT  
		Size: 129.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b759d1ec8fd0ea4b137401f29c7edb7fed695e5253c8457243fecdfed2ba0057`  
		Last Modified: Thu, 10 Dec 2026 00:25:41 GMT  
		Size: 2.5 KB (2471 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b04e9586950e6de1e885e566f272be99615f4d8b13f3ccbe99f7086f562673d9`  
		Last Modified: Thu, 10 Dec 2026 20:14:13 GMT  
		Size: 1.7 KB (1715 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c3ca38e35bedd35c524308085fe89e103cfd3adcaa2ab2395f9e6a0ad96d74a3`  
		Last Modified: Thu, 10 Dec 2026 20:14:15 GMT  
		Size: 37.2 MB (37243542 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c083499401768ef8658e24c6c72c7cedfd3543421fa5e0257b66c2d7452bee0b`  
		Last Modified: Thu, 10 Dec 2026 20:14:18 GMT  
		Size: 135.0 MB (134971320 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c6a7ad33e4ba9eb1d7525aafece9d4d6503f502de4e5c319e8d4495522f77a63`  
		Last Modified: Thu, 10 Dec 2026 20:14:14 GMT  
		Size: 29.3 KB (29345 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk17-ubi9` - unknown; unknown

```console
$ docker pull gradle@sha256:8abc2b74b693701ff4868e6aedf27f50c6270ef7bc4a0e437d76961a6b2e1494
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.5 MB (5450237 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:30966d597310a4971188a2f7a00656198be3001e8676391e2e877cc7bc90474b`

```dockerfile
```

-	Layers:
	-	`sha256:42dcba51d78043a13facdd650e1439cf7ed741532da665f1f37a951a7a94e928`  
		Last Modified: Thu, 10 Dec 2026 20:14:14 GMT  
		Size: 5.4 MB (5426884 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:54d3ef6bec8e2449b70f7da948274f4c0f28b71f27433a5cd3c5fe75717e9a44`  
		Last Modified: Thu, 10 Dec 2026 20:14:13 GMT  
		Size: 23.4 KB (23353 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:9-jdk17-ubi9` - linux; ppc64le

```console
$ docker pull gradle@sha256:6654719168c9a6899e1f404785be9fbe5efb125fbe27270e999d05994e61d221
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **399.2 MB (399185666 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c58a5e4a7721a4a1d88a55e019e9b7d85de6a7d5751e8c5ad2a1be521490a134`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`
-	Default Command: `["gradle"]`

```dockerfile
# Tue, 08 Dec 2026 19:15:37 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Tue, 08 Dec 2026 19:15:37 GMT
LABEL maintainer="Red Hat, Inc."
# Tue, 08 Dec 2026 19:15:37 GMT
LABEL vendor="Red Hat, Inc."
# Tue, 08 Dec 2026 19:15:37 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Tue, 08 Dec 2026 19:15:37 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Tue, 08 Dec 2026 19:15:37 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Tue, 08 Dec 2026 19:15:37 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Tue, 08 Dec 2026 19:15:38 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 08 Dec 2026 19:15:38 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 08 Dec 2026 19:15:38 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Tue, 08 Dec 2026 19:15:38 GMT
LABEL io.openshift.expose-services=""
# Tue, 08 Dec 2026 19:15:38 GMT
LABEL io.openshift.tags="minimal rhel9"
# Tue, 08 Dec 2026 19:15:38 GMT
ENV container oci
# Tue, 08 Dec 2026 19:15:39 GMT
COPY dir:4c6e3d040b3fbf16dfff0efbe1ff05900d822187f2e3f12e8152db5e947483de in /      
# Tue, 08 Dec 2026 19:15:39 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Tue, 08 Dec 2026 19:15:39 GMT
CMD ["/bin/bash"]
# Tue, 08 Dec 2026 19:15:39 GMT
COPY dir:c5186c921f11c44aed5af77515263c2cc9d38b51a464263acd8ee3d4e40f1832 in /usr/share/buildinfo/      
# Tue, 08 Dec 2026 19:15:39 GMT
COPY dir:c5186c921f11c44aed5af77515263c2cc9d38b51a464263acd8ee3d4e40f1832 in /root/buildinfo/      
# Tue, 08 Dec 2026 19:15:40 GMT
LABEL "org.opencontainers.image.created"="2026-12-08T19:15:08Z" "org.opencontainers.image.revision"="6f4310aebea6f3ccf292e42477c9e360cadb64b4" "build-date"="2026-12-08T19:15:08Z" "architecture"="ppc64le" "vcs-ref"="6f4310aebea6f3ccf292e42477c9e360cadb64b4" "vcs-type"="git" "release"="1796753429"org.opencontainers.image.created=2026-12-08T19:15:08Z,org.opencontainers.image.revision=6f4310aebea6f3ccf292e42477c9e360cadb64b4
# Thu, 10 Dec 2026 00:23:41 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Thu, 10 Dec 2026 00:23:41 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Thu, 10 Dec 2026 00:23:41 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Thu, 10 Dec 2026 00:23:41 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en     ;     microdnf clean all # buildkit
# Thu, 10 Dec 2026 00:23:41 GMT
ENV JAVA_VERSION=jdk-17.0.21.1+2
# Thu, 10 Dec 2026 00:25:30 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='1d808f4b558e9de63d8ba3ead21ffc8b9de204894eff3c19d52c1480aa17cc58';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jdk_aarch64_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        ppc64le)          ESUM='63cc39d8a774a913126117b78ae937e14be148784d48ee374e73b9ae100f2226';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jdk_ppc64le_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        s390x)          ESUM='5eb485f9c907d87aab0523cf8c08a68648ebafe102d0076fed87ce5cf95ee1e2';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jdk_s390x_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        x86_64)          ESUM='0b0ac5eab6db6abaec68c9913bcddb31321e5da411c45073d520d9c125e6f7b4';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jdk_x64_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip; # buildkit
# Thu, 10 Dec 2026 00:25:34 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Thu, 10 Dec 2026 00:25:34 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Thu, 10 Dec 2026 00:25:34 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Thu, 10 Dec 2026 00:25:34 GMT
CMD ["jshell"]
# Thu, 10 Dec 2026 01:07:12 GMT
CMD ["gradle"]
# Thu, 10 Dec 2026 01:07:12 GMT
ENV GRADLE_HOME=/opt/gradle
# Thu, 10 Dec 2026 01:07:12 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 101 gradle     && useradd --system --gid gradle --uid 101 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Thu, 10 Dec 2026 01:07:12 GMT
VOLUME [/home/gradle/.gradle]
# Thu, 10 Dec 2026 01:07:13 GMT
WORKDIR /home/gradle
# Thu, 10 Dec 2026 01:07:27 GMT
RUN set -o errexit -o nounset     && microdnf install -y         make         curl-minimal         wget         tar                 findutils                 unzip         which                 git         git-lfs         subversion     && microdnf clean all         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which svn # buildkit
# Thu, 10 Dec 2026 01:07:27 GMT
ENV GRADLE_VERSION=9.9.4
# Thu, 10 Dec 2026 01:07:27 GMT
ARG GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
# Thu, 10 Dec 2026 19:28:23 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Thu, 10 Dec 2026 19:28:23 GMT
USER gradle
# Thu, 10 Dec 2026 19:28:25 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Thu, 10 Dec 2026 19:28:25 GMT
USER root
```

-	Layers:
	-	`sha256:441618a76a1a0fae25348a7ba3a576bba9ec03d1309b72d7e8697f83d5818202`  
		Last Modified: Wed, 09 Dec 2026 00:14:19 GMT  
		Size: 45.0 MB (45039336 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a794ba875c89ffb50cbba75573dd9b458e706a8b69e9c7b1d18eb173e0b362ac`  
		Last Modified: Thu, 10 Dec 2026 00:24:19 GMT  
		Size: 35.0 MB (35028779 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:66fc0f67cb6a27135bca5beb34703c26d5368123771c666cddaf0cfc47fc1677`  
		Last Modified: Thu, 10 Dec 2026 00:26:13 GMT  
		Size: 144.9 MB (144911277 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3b93bf492d3d6ba5f573f46b48666a695c9c441d9bf2a5373ae818f97cca68cd`  
		Last Modified: Thu, 10 Dec 2026 00:26:09 GMT  
		Size: 130.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1374ca9cb67f009f771281a9bccf6e574671708b35035118a89e083e44a37b5d`  
		Last Modified: Thu, 10 Dec 2026 00:26:10 GMT  
		Size: 2.5 KB (2468 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:72b6d932d3c18de3d530b0254b4c42c50dd34d5dfec23d1c66d2f98a6dc4eb98`  
		Last Modified: Thu, 10 Dec 2026 01:08:14 GMT  
		Size: 1.7 KB (1714 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f7bec7ef94b11dfbb86ac7098c1ca23b001c661bd1c8d13f8213c6a7bff0fc21`  
		Last Modified: Thu, 10 Dec 2026 01:08:16 GMT  
		Size: 39.2 MB (39230229 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b66b2a6ca6fad89325a0c298f1db1c3860999322cef5d5014a38f998aa6c6100`  
		Last Modified: Thu, 10 Dec 2026 19:29:04 GMT  
		Size: 135.0 MB (134971322 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7955b82636bf6fc101a486aad9cf6c4b3efc2a1c681cdfa2cc17affdc0b5a309`  
		Last Modified: Thu, 10 Dec 2026 19:29:01 GMT  
		Size: 379.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk17-ubi9` - unknown; unknown

```console
$ docker pull gradle@sha256:e06513c4b2b2e472eb547f684f54afb8ae6fe9cd7c8d45f44ed05c4cafb3b768
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5446893 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dab4beffa9c8c62f1a51b00fcf11bc4aa2469236ee19addb4c7901877a95680b`

```dockerfile
```

-	Layers:
	-	`sha256:8beaf0f61bd3778e5da7159e84ceda773d43b87830c7786f0a96c45080ea8b4d`  
		Last Modified: Thu, 10 Dec 2026 19:29:01 GMT  
		Size: 5.4 MB (5423605 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:69684c4ad3ff0bd57901d3b593750ac74c16b2c106cec64c164c135238162d83`  
		Last Modified: Thu, 10 Dec 2026 19:29:00 GMT  
		Size: 23.3 KB (23288 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:9-jdk17-ubi9` - linux; s390x

```console
$ docker pull gradle@sha256:ce799157153b7efeb19549f9877cbf48b2a2ef3bb1407f3175b6b74a202138a8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **377.1 MB (377068405 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c60778c444d75a46d2ddaf165dcb6be01ec54de43e71e159d1cb8e6efa98e0a8`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`
-	Default Command: `["gradle"]`

```dockerfile
# Tue, 08 Dec 2026 18:50:05 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Tue, 08 Dec 2026 18:50:05 GMT
LABEL maintainer="Red Hat, Inc."
# Tue, 08 Dec 2026 18:50:05 GMT
LABEL vendor="Red Hat, Inc."
# Tue, 08 Dec 2026 18:50:05 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Tue, 08 Dec 2026 18:50:05 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Tue, 08 Dec 2026 18:50:05 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Tue, 08 Dec 2026 18:50:05 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Tue, 08 Dec 2026 18:50:05 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 08 Dec 2026 18:50:05 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 08 Dec 2026 18:50:05 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Tue, 08 Dec 2026 18:50:05 GMT
LABEL io.openshift.expose-services=""
# Tue, 08 Dec 2026 18:50:05 GMT
LABEL io.openshift.tags="minimal rhel9"
# Tue, 08 Dec 2026 18:50:05 GMT
ENV container oci
# Tue, 08 Dec 2026 18:50:06 GMT
COPY dir:ae1f5dfd8765e0e279345e91a38ee3da73feda35e78b01248513e8bddf304b59 in /      
# Tue, 08 Dec 2026 18:50:06 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Tue, 08 Dec 2026 18:50:07 GMT
CMD ["/bin/bash"]
# Tue, 08 Dec 2026 18:50:07 GMT
COPY dir:c52bd8d999c7440deefe722552a1b0ca2645e9053f0fa0abc2014cb3506a2dee in /usr/share/buildinfo/      
# Tue, 08 Dec 2026 18:50:07 GMT
COPY dir:c52bd8d999c7440deefe722552a1b0ca2645e9053f0fa0abc2014cb3506a2dee in /root/buildinfo/      
# Tue, 08 Dec 2026 18:50:08 GMT
LABEL "org.opencontainers.image.created"="2026-12-08T18:49:06Z" "org.opencontainers.image.revision"="6f4310aebea6f3ccf292e42477c9e360cadb64b4" "build-date"="2026-12-08T18:49:06Z" "architecture"="s390x" "vcs-ref"="6f4310aebea6f3ccf292e42477c9e360cadb64b4" "vcs-type"="git" "release"="1796753429"org.opencontainers.image.created=2026-12-08T18:49:06Z,org.opencontainers.image.revision=6f4310aebea6f3ccf292e42477c9e360cadb64b4
# Thu, 10 Dec 2026 00:23:39 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Thu, 10 Dec 2026 00:23:39 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Thu, 10 Dec 2026 00:23:39 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Thu, 10 Dec 2026 00:23:39 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en     ;     microdnf clean all # buildkit
# Thu, 10 Dec 2026 00:23:39 GMT
ENV JAVA_VERSION=jdk-17.0.21.1+2
# Thu, 10 Dec 2026 00:23:45 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='1d808f4b558e9de63d8ba3ead21ffc8b9de204894eff3c19d52c1480aa17cc58';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jdk_aarch64_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        ppc64le)          ESUM='63cc39d8a774a913126117b78ae937e14be148784d48ee374e73b9ae100f2226';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jdk_ppc64le_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        s390x)          ESUM='5eb485f9c907d87aab0523cf8c08a68648ebafe102d0076fed87ce5cf95ee1e2';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jdk_s390x_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        x86_64)          ESUM='0b0ac5eab6db6abaec68c9913bcddb31321e5da411c45073d520d9c125e6f7b4';          BINARY_URL='https://github.com/adoptium/temurin17-binaries/releases/download/jdk-17.0.21.1%2B2/OpenJDK17U-jdk_x64_linux_hotspot_17.0.21.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip; # buildkit
# Thu, 10 Dec 2026 00:23:47 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Thu, 10 Dec 2026 00:23:47 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Thu, 10 Dec 2026 00:23:47 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Thu, 10 Dec 2026 00:23:47 GMT
CMD ["jshell"]
# Thu, 10 Dec 2026 00:27:30 GMT
CMD ["gradle"]
# Thu, 10 Dec 2026 00:27:30 GMT
ENV GRADLE_HOME=/opt/gradle
# Thu, 10 Dec 2026 00:27:30 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 101 gradle     && useradd --system --gid gradle --uid 101 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Thu, 10 Dec 2026 00:27:30 GMT
VOLUME [/home/gradle/.gradle]
# Thu, 10 Dec 2026 00:27:31 GMT
WORKDIR /home/gradle
# Thu, 10 Dec 2026 00:27:54 GMT
RUN set -o errexit -o nounset     && microdnf install -y         make         curl-minimal         wget         tar                 findutils                 unzip         which                 git         git-lfs         subversion     && microdnf clean all         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which svn # buildkit
# Thu, 10 Dec 2026 00:27:54 GMT
ENV GRADLE_VERSION=9.9.4
# Thu, 10 Dec 2026 00:27:54 GMT
ARG GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
# Thu, 10 Dec 2026 19:21:09 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Thu, 10 Dec 2026 19:21:09 GMT
USER gradle
# Thu, 10 Dec 2026 19:21:10 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Thu, 10 Dec 2026 19:21:10 GMT
USER root
```

-	Layers:
	-	`sha256:a3b8c5a3d01ad9dbab90c526519709f86d344f63051b734432794f5424efb669`  
		Last Modified: Wed, 09 Dec 2026 00:14:14 GMT  
		Size: 38.7 MB (38680255 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5910826ce2df4dc022a1c2e5cb88e0283896a5336977b0c74bd47d0f59d9cb28`  
		Last Modified: Thu, 10 Dec 2026 00:24:05 GMT  
		Size: 30.4 MB (30412786 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0bf2b379e9daa0cc18f645c5bd26dd2eeea4482d3c7080e0f37e37a08ba1e754`  
		Last Modified: Thu, 10 Dec 2026 00:24:15 GMT  
		Size: 135.4 MB (135418915 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9b1fc369e0ee35dec2b500edef5d449fa4f4363a50de3e29c8ac8d4e4bdaf81b`  
		Last Modified: Thu, 10 Dec 2026 00:24:12 GMT  
		Size: 129.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48f235a54ce06df8cd63adde9b933b384b499278fa850b58da9f9da9bc3851a4`  
		Last Modified: Thu, 10 Dec 2026 00:24:05 GMT  
		Size: 2.5 KB (2471 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f33192b009f395032ecb27acafe6cf3efc5f29767d81c8bcc1834f318b48e66a`  
		Last Modified: Thu, 10 Dec 2026 00:28:38 GMT  
		Size: 1.7 KB (1720 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:46b6501d728728f160bdd27fc91537e172d03d2928bacd43afaca4437c6a9a4d`  
		Last Modified: Thu, 10 Dec 2026 00:28:39 GMT  
		Size: 37.6 MB (37580402 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f6b630f4bbadd524e629926431ee32b32e9b095ea962c2faa034d7962d2a9169`  
		Last Modified: Thu, 10 Dec 2026 19:21:38 GMT  
		Size: 135.0 MB (134971318 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c0c6ebc17414169a5e8a29d364dad5ac7a5aa3c3192e6962eb19bece957ebd5c`  
		Last Modified: Thu, 10 Dec 2026 19:21:34 GMT  
		Size: 377.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk17-ubi9` - unknown; unknown

```console
$ docker pull gradle@sha256:74c16d8b14f96cdb591684a4122213969e4a76133e0110272f460e5d0c95cba1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.4 MB (5436099 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2ddba05535a6eac80d2d04b859a33c259400755c089fe20c76e683f609d451b8`

```dockerfile
```

-	Layers:
	-	`sha256:b19ec89ff6fc66be7d1c041547a4a4658dc16ba2c5fa3da73db48d96a88b86dd`  
		Last Modified: Thu, 10 Dec 2026 19:21:35 GMT  
		Size: 5.4 MB (5412861 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1fd969580e024e82807dad21f993b5dc70efbdf881ae06a3f97c69b5065b62a4`  
		Last Modified: Thu, 10 Dec 2026 19:21:34 GMT  
		Size: 23.2 KB (23238 bytes)  
		MIME: application/vnd.in-toto+json
