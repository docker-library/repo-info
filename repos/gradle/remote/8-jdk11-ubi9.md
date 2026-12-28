## `gradle:8-jdk11-ubi9`

```console
$ docker pull gradle@sha256:bc92fc7175434a7f329b7324ec1321f73357da538c87867f07a45b9083ef1205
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

### `gradle:8-jdk11-ubi9` - linux; amd64

```console
$ docker pull gradle@sha256:2605b588737c67f191c63433e965c80e9de7f6c5ed980bab8835ff8d5bb15b89
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **385.6 MB (385630392 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:556db53cf5870f9eae1fdc227dda32f8d1961b7876a579f4906738950d897a5c`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`
-	Default Command: `["gradle"]`

```dockerfile
# Thu, 17 Dec 2026 08:29:37 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Thu, 17 Dec 2026 08:29:37 GMT
LABEL maintainer="Red Hat, Inc."
# Thu, 17 Dec 2026 08:29:37 GMT
LABEL vendor="Red Hat, Inc."
# Thu, 17 Dec 2026 08:29:37 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Thu, 17 Dec 2026 08:29:38 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Thu, 17 Dec 2026 08:29:38 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Thu, 17 Dec 2026 08:29:38 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Thu, 17 Dec 2026 08:29:38 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 17 Dec 2026 08:29:38 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 17 Dec 2026 08:29:38 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Thu, 17 Dec 2026 08:29:38 GMT
LABEL io.openshift.expose-services=""
# Thu, 17 Dec 2026 08:29:38 GMT
LABEL io.openshift.tags="minimal rhel9"
# Thu, 17 Dec 2026 08:29:38 GMT
ENV container oci
# Thu, 17 Dec 2026 08:29:39 GMT
COPY dir:57fc1d144984b8b54218bc8ba1b9669482a2a80ed89df3e0a983771dd11124e5 in /      
# Thu, 17 Dec 2026 08:29:39 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Thu, 17 Dec 2026 08:29:39 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 08:29:40 GMT
COPY dir:3f305fdd4035f4064d031ea66c9e7d67b7a56da1d45cc4aaa395ab31f6f7abdd in /usr/share/buildinfo/      
# Thu, 17 Dec 2026 08:29:40 GMT
COPY dir:3f305fdd4035f4064d031ea66c9e7d67b7a56da1d45cc4aaa395ab31f6f7abdd in /root/buildinfo/      
# Thu, 17 Dec 2026 08:29:40 GMT
LABEL "org.opencontainers.image.created"="2026-12-17T08:28:39Z" "org.opencontainers.image.revision"="9e33f8325fe013d44b5eebee8c592a2d91eae524" "build-date"="2026-12-17T08:28:39Z" "architecture"="x86_64" "vcs-ref"="9e33f8325fe013d44b5eebee8c592a2d91eae524" "vcs-type"="git" "release"="1797496055"org.opencontainers.image.created=2026-12-17T08:28:39Z,org.opencontainers.image.revision=9e33f8325fe013d44b5eebee8c592a2d91eae524
# Fri, 18 Dec 2026 21:27:58 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Fri, 18 Dec 2026 21:27:58 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 18 Dec 2026 21:27:58 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Fri, 18 Dec 2026 21:27:58 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en     ;     microdnf clean all # buildkit
# Fri, 18 Dec 2026 21:27:58 GMT
ENV JAVA_VERSION=jdk-11.0.33.1+1
# Fri, 18 Dec 2026 21:28:04 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='275b8e9f4c8892d6cbe1a2009e39124d46f8a22944c9b5722c81edd327947692';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jdk_aarch64_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        ppc64le)          ESUM='0adca8345bd6113e633282df7cc82bcac5d565317140da1ae4747a7b591644b4';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jdk_ppc64le_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        s390x)          ESUM='ed7c10f3f8e6b7ea6ec8bdb449d8784bbb98e92580204ae976ae86d6ee081cbf';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jdk_s390x_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        x86_64)          ESUM='3119b6dd17543e8e61fd0186f9325414bf2601270bf1edf8a314b9a51c5fb89d';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jdk_x64_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip; # buildkit
# Fri, 18 Dec 2026 21:28:06 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Fri, 18 Dec 2026 21:28:06 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Fri, 18 Dec 2026 21:28:06 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Fri, 18 Dec 2026 21:28:06 GMT
CMD ["jshell"]
# Fri, 18 Dec 2026 21:44:45 GMT
CMD ["gradle"]
# Fri, 18 Dec 2026 21:44:45 GMT
ENV GRADLE_HOME=/opt/gradle
# Fri, 18 Dec 2026 21:44:45 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 101 gradle     && useradd --system --gid gradle --uid 101 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Fri, 18 Dec 2026 21:44:45 GMT
VOLUME [/home/gradle/.gradle]
# Fri, 18 Dec 2026 21:44:45 GMT
WORKDIR /home/gradle
# Fri, 18 Dec 2026 21:44:51 GMT
RUN set -o errexit -o nounset     && microdnf install -y         make         curl-minimal         wget         tar                 findutils                 unzip         which                 git         git-lfs         subversion     && microdnf clean all         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which svn # buildkit
# Fri, 18 Dec 2026 21:44:51 GMT
ENV GRADLE_VERSION=8.14.9
# Fri, 18 Dec 2026 21:44:51 GMT
ARG GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
# Fri, 18 Dec 2026 21:44:54 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Fri, 18 Dec 2026 21:44:54 GMT
USER gradle
# Fri, 18 Dec 2026 21:44:55 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Fri, 18 Dec 2026 21:44:55 GMT
USER root
```

-	Layers:
	-	`sha256:d3041c8c36b9ca88f7f3c057ccdea2c6344c88098556e25e902dc6474ed420fe`  
		Last Modified: Thu, 17 Dec 2026 09:31:53 GMT  
		Size: 40.6 MB (40629284 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a13a24d31f250ecb5479ff05ba6f47e14d5b5d297290d7711c4311d1f4a35212`  
		Last Modified: Fri, 18 Dec 2026 21:28:50 GMT  
		Size: 27.7 MB (27657664 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9e1867bd96c1797e03b3cd6817c013295020c25ac1a724c307f682645fa2fee7`  
		Last Modified: Fri, 18 Dec 2026 21:28:52 GMT  
		Size: 142.4 MB (142406596 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d776afbdae3e8d6b45a9deff420115c33a60fd6edd042f832fe2519b87bfb2a7`  
		Last Modified: Fri, 18 Dec 2026 21:28:49 GMT  
		Size: 130.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:42a49b2797db36d1a950171dad160536fc84efd2ab146b069abb843b27d0cc09`  
		Last Modified: Fri, 18 Dec 2026 21:28:49 GMT  
		Size: 2.5 KB (2468 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:951bf8b8db222d80c7fca1267dd412696d29a61fcc1e56b9447255bdfb87e627`  
		Last Modified: Fri, 18 Dec 2026 21:45:49 GMT  
		Size: 1.7 KB (1715 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:efeb195fe8e8a3a433ee9e1bc816ea5789d0afd27be30a0b7e35e3471ac3695a`  
		Last Modified: Fri, 18 Dec 2026 21:45:51 GMT  
		Size: 38.0 MB (37964897 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cfa9604380555126c896f5c4f3588ed67124111c37a88b487502b4a7d588fa71`  
		Last Modified: Fri, 18 Dec 2026 21:45:54 GMT  
		Size: 136.9 MB (136912697 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d3a759b742f1ac8fb2c5fa36297b1bb3ca9a94d902ba8a7cbeae150a492cc79e`  
		Last Modified: Fri, 18 Dec 2026 21:45:50 GMT  
		Size: 54.9 KB (54909 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:8-jdk11-ubi9` - unknown; unknown

```console
$ docker pull gradle@sha256:e48295b7f951d99086160fd54251f7fdf70cb4f0c20746173c22a508674fc618
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.6 MB (5616189 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5abf6337c02b93beeb99a6b81ed2474e08f4bb3a6dbb35fa0a3c4d1f863c9d32`

```dockerfile
```

-	Layers:
	-	`sha256:41883fd3ec77eaa02af3409e67e2348028236b34fd7ae03ea2cbecca294500bf`  
		Last Modified: Fri, 18 Dec 2026 21:45:50 GMT  
		Size: 5.6 MB (5591695 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:804ae94be510b4070543eb4cf35738f67e92a920fdef1affdc854e8e556075d2`  
		Last Modified: Fri, 18 Dec 2026 21:45:49 GMT  
		Size: 24.5 KB (24494 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:8-jdk11-ubi9` - linux; arm64 variant v8

```console
$ docker pull gradle@sha256:939366bf06fce7ec46364dfdd91356e9346a379bc465f6fb879a3ace28dfbd3e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **380.2 MB (380211966 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5e7367b43f0bc07c72ae7f76a7542ce6bd5bd51afc8056f6ae5465379f8e3350`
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
# Mon, 28 Dec 2026 21:48:25 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 28 Dec 2026 21:48:25 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 28 Dec 2026 21:48:25 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Mon, 28 Dec 2026 21:48:25 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en     ;     microdnf clean all # buildkit
# Mon, 28 Dec 2026 21:48:25 GMT
ENV JAVA_VERSION=jdk-11.0.33.1+1
# Mon, 28 Dec 2026 21:48:33 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='275b8e9f4c8892d6cbe1a2009e39124d46f8a22944c9b5722c81edd327947692';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jdk_aarch64_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        ppc64le)          ESUM='0adca8345bd6113e633282df7cc82bcac5d565317140da1ae4747a7b591644b4';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jdk_ppc64le_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        s390x)          ESUM='ed7c10f3f8e6b7ea6ec8bdb449d8784bbb98e92580204ae976ae86d6ee081cbf';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jdk_s390x_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        x86_64)          ESUM='3119b6dd17543e8e61fd0186f9325414bf2601270bf1edf8a314b9a51c5fb89d';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jdk_x64_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip; # buildkit
# Mon, 28 Dec 2026 21:48:34 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Mon, 28 Dec 2026 21:48:34 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Mon, 28 Dec 2026 21:48:34 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Mon, 28 Dec 2026 21:48:34 GMT
CMD ["jshell"]
# Mon, 28 Dec 2026 22:01:04 GMT
CMD ["gradle"]
# Mon, 28 Dec 2026 22:01:04 GMT
ENV GRADLE_HOME=/opt/gradle
# Mon, 28 Dec 2026 22:01:04 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 101 gradle     && useradd --system --gid gradle --uid 101 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Mon, 28 Dec 2026 22:01:04 GMT
VOLUME [/home/gradle/.gradle]
# Mon, 28 Dec 2026 22:01:04 GMT
WORKDIR /home/gradle
# Mon, 28 Dec 2026 22:01:14 GMT
RUN set -o errexit -o nounset     && microdnf install -y         make         curl-minimal         wget         tar                 findutils                 unzip         which                 git         git-lfs         subversion     && microdnf clean all         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which svn # buildkit
# Mon, 28 Dec 2026 22:01:14 GMT
ENV GRADLE_VERSION=8.14.9
# Mon, 28 Dec 2026 22:01:14 GMT
ARG GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
# Mon, 28 Dec 2026 22:01:17 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Mon, 28 Dec 2026 22:01:17 GMT
USER gradle
# Mon, 28 Dec 2026 22:01:18 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Mon, 28 Dec 2026 22:01:18 GMT
USER root
```

-	Layers:
	-	`sha256:e3d9ba6a792b4462fb9f0d65c4fc53b5cb661afe686935a2a4297ad1be1970fd`  
		Last Modified: Wed, 23 Dec 2026 09:53:01 GMT  
		Size: 38.8 MB (38778551 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e3d46ca996ca595b4ca656a35c9fed28daf608ab62678ae333c363b9553c6335`  
		Last Modified: Mon, 28 Dec 2026 21:49:20 GMT  
		Size: 28.1 MB (28095439 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a9f0b439cee0204a29c3a631444562dcdae79b8d4f830faadd5209dde541b91c`  
		Last Modified: Mon, 28 Dec 2026 21:49:22 GMT  
		Size: 139.1 MB (139122349 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fda467d287c8718829164541e308e54f1a67c83e7c2d1ef0413455d6192c102a`  
		Last Modified: Mon, 28 Dec 2026 21:49:18 GMT  
		Size: 130.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:71c9d97c79041e73fad05ba15240100bc9404ab2d9c26faf8768f2de43d2b8d8`  
		Last Modified: Mon, 28 Dec 2026 21:49:18 GMT  
		Size: 2.5 KB (2472 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3fc3601b30bf80f07cd43d2d21488fe09b416e9c27e59479036fbc3a5b5765f5`  
		Last Modified: Mon, 28 Dec 2026 22:02:06 GMT  
		Size: 1.7 KB (1712 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:111c9cc2d9aa9ee7c3bf868547793e00241a81972a5b5ef6cc056ec8c7029363`  
		Last Modified: Mon, 28 Dec 2026 22:02:03 GMT  
		Size: 37.2 MB (37239057 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d2650111e7f6fb4023e86e4ebb8316322b9f6dd7c89b6ce673f7ef485f201a5a`  
		Last Modified: Mon, 28 Dec 2026 22:02:05 GMT  
		Size: 136.9 MB (136912699 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2c2dfb624065b365e532699fe29ecb60e142522202ae9560c8ae0fe4bde0fba5`  
		Last Modified: Mon, 28 Dec 2026 22:02:01 GMT  
		Size: 59.5 KB (59525 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:8-jdk11-ubi9` - unknown; unknown

```console
$ docker pull gradle@sha256:c9aa25ba61b0bb63afaad12ce99e70d33df6a07e5b5c8aab63d7583cdbf11232
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.6 MB (5614662 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b4200b2ac0cc10637eec3905325aaa0c9389025029268a90df023e141fdac52c`

```dockerfile
```

-	Layers:
	-	`sha256:634682759ef1a3a1bab0ab70c20d57bfa1bb5adde6bc91f060d4dfb1bd151ba8`  
		Last Modified: Mon, 28 Dec 2026 22:02:02 GMT  
		Size: 5.6 MB (5589971 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2fc483c4e8af0e11c5be50f2dafb065fdba793a344de07f011a5f82606c2d961`  
		Last Modified: Mon, 28 Dec 2026 22:02:01 GMT  
		Size: 24.7 KB (24691 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:8-jdk11-ubi9` - linux; ppc64le

```console
$ docker pull gradle@sha256:ae079f0e15a1c544e51eaacc8f1c1edc12497fc4daba0f48edf51b30e10db4b7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **380.1 MB (380132156 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b3101e8bcf0ad77827e51af533476acbd03efbf8898c73b223aca8585c97c9b8`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`
-	Default Command: `["gradle"]`

```dockerfile
# Thu, 17 Dec 2026 08:37:05 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Thu, 17 Dec 2026 08:37:05 GMT
LABEL maintainer="Red Hat, Inc."
# Thu, 17 Dec 2026 08:37:05 GMT
LABEL vendor="Red Hat, Inc."
# Thu, 17 Dec 2026 08:37:05 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Thu, 17 Dec 2026 08:37:05 GMT
LABEL com.redhat.component="ubi9-minimal-container"       name="ubi9/ubi-minimal"       version="9.9"       cpe="cpe:/a:redhat:enterprise_linux:9::appstream"       distribution-scope="public"
# Thu, 17 Dec 2026 08:37:05 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Thu, 17 Dec 2026 08:37:05 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 9."
# Thu, 17 Dec 2026 08:37:05 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 17 Dec 2026 08:37:05 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Thu, 17 Dec 2026 08:37:05 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 9 Minimal"
# Thu, 17 Dec 2026 08:37:05 GMT
LABEL io.openshift.expose-services=""
# Thu, 17 Dec 2026 08:37:05 GMT
LABEL io.openshift.tags="minimal rhel9"
# Thu, 17 Dec 2026 08:37:05 GMT
ENV container oci
# Thu, 17 Dec 2026 08:37:06 GMT
COPY dir:473c18cd7b3d5ca4029d791f81ccd5748054017b46281ea23c75ec3d537d57e5 in /      
# Thu, 17 Dec 2026 08:37:07 GMT
COPY file:1376702515d596f414e3aa494e0daa6d408a6d2475c4aeca96bf9392f5287f69 in /etc/yum.repos.d/.      
# Thu, 17 Dec 2026 08:37:07 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 08:37:07 GMT
COPY dir:d8691412af6178321859f502764b12ae7d296171f75defed6134a417975de771 in /usr/share/buildinfo/      
# Thu, 17 Dec 2026 08:37:07 GMT
COPY dir:d8691412af6178321859f502764b12ae7d296171f75defed6134a417975de771 in /root/buildinfo/      
# Thu, 17 Dec 2026 08:37:08 GMT
LABEL "org.opencontainers.image.created"="2026-12-17T08:36:31Z" "org.opencontainers.image.revision"="9e33f8325fe013d44b5eebee8c592a2d91eae524" "build-date"="2026-12-17T08:36:31Z" "architecture"="ppc64le" "vcs-ref"="9e33f8325fe013d44b5eebee8c592a2d91eae524" "vcs-type"="git" "release"="1797496055"org.opencontainers.image.created=2026-12-17T08:36:31Z,org.opencontainers.image.revision=9e33f8325fe013d44b5eebee8c592a2d91eae524
# Fri, 18 Dec 2026 21:25:48 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Fri, 18 Dec 2026 21:25:48 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 18 Dec 2026 21:25:48 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Fri, 18 Dec 2026 21:25:48 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en     ;     microdnf clean all # buildkit
# Fri, 18 Dec 2026 21:25:48 GMT
ENV JAVA_VERSION=jdk-11.0.33.1+1
# Fri, 18 Dec 2026 21:29:26 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='275b8e9f4c8892d6cbe1a2009e39124d46f8a22944c9b5722c81edd327947692';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jdk_aarch64_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        ppc64le)          ESUM='0adca8345bd6113e633282df7cc82bcac5d565317140da1ae4747a7b591644b4';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jdk_ppc64le_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        s390x)          ESUM='ed7c10f3f8e6b7ea6ec8bdb449d8784bbb98e92580204ae976ae86d6ee081cbf';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jdk_s390x_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        x86_64)          ESUM='3119b6dd17543e8e61fd0186f9325414bf2601270bf1edf8a314b9a51c5fb89d';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jdk_x64_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip; # buildkit
# Fri, 18 Dec 2026 21:29:29 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Fri, 18 Dec 2026 21:29:30 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Fri, 18 Dec 2026 21:29:30 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Fri, 18 Dec 2026 21:29:30 GMT
CMD ["jshell"]
# Fri, 18 Dec 2026 21:56:08 GMT
CMD ["gradle"]
# Fri, 18 Dec 2026 21:56:08 GMT
ENV GRADLE_HOME=/opt/gradle
# Fri, 18 Dec 2026 21:56:08 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 101 gradle     && useradd --system --gid gradle --uid 101 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Fri, 18 Dec 2026 21:56:08 GMT
VOLUME [/home/gradle/.gradle]
# Fri, 18 Dec 2026 21:56:08 GMT
WORKDIR /home/gradle
# Fri, 18 Dec 2026 21:56:26 GMT
RUN set -o errexit -o nounset     && microdnf install -y         make         curl-minimal         wget         tar                 findutils                 unzip         which                 git         git-lfs         subversion     && microdnf clean all         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which svn # buildkit
# Fri, 18 Dec 2026 21:56:26 GMT
ENV GRADLE_VERSION=8.14.9
# Fri, 18 Dec 2026 21:56:26 GMT
ARG GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
# Fri, 18 Dec 2026 21:56:32 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Fri, 18 Dec 2026 21:56:32 GMT
USER gradle
# Fri, 18 Dec 2026 21:56:34 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Fri, 18 Dec 2026 21:56:34 GMT
USER root
```

-	Layers:
	-	`sha256:653e68e432dd1b4d31c0752425129a2473b1a583cbccbf55d42bb805f28c70c1`  
		Last Modified: Thu, 17 Dec 2026 12:18:52 GMT  
		Size: 45.1 MB (45062497 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6cd26920b1c70fc7fc0576f9d881819465048898e64a57b3c9aafc62ce07db96`  
		Last Modified: Fri, 18 Dec 2026 21:27:41 GMT  
		Size: 30.1 MB (30082728 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2d3d3c5363961d147e3aeb116edb222559c03f53535365fee9935344299e30e2`  
		Last Modified: Fri, 18 Dec 2026 21:30:44 GMT  
		Size: 128.8 MB (128815041 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c7fdca223e93346e53204a5327e2a2acb7fcfb57f9f8afdb9c9b61cddf965ca6`  
		Last Modified: Fri, 18 Dec 2026 21:30:40 GMT  
		Size: 131.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a15c0ec9262afec0967aa2ebdb7728010b80bc4a1a28a856f289f959c9696cb1`  
		Last Modified: Fri, 18 Dec 2026 21:30:40 GMT  
		Size: 2.5 KB (2470 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c125c9d897a2046d910b565a53445b72e99493ece5c7b4c720df22743049f592`  
		Last Modified: Fri, 18 Dec 2026 21:58:24 GMT  
		Size: 1.7 KB (1714 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6fc6a53221289144bd4f8f44644eb4f4e9c6d7aa9f967b891e729a5c3f9f5a29`  
		Last Modified: Fri, 18 Dec 2026 21:58:27 GMT  
		Size: 39.2 MB (39219791 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d60f592f3ac61fbc1131acae7cea7f65646a9b6d0188aff32c29648edf7226a0`  
		Last Modified: Fri, 18 Dec 2026 21:58:29 GMT  
		Size: 136.9 MB (136912737 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:431d37e48d676afd22fbdc21edd10b5f317663f01ce40f359ddf8c79767d7385`  
		Last Modified: Fri, 18 Dec 2026 21:58:24 GMT  
		Size: 35.0 KB (35015 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:8-jdk11-ubi9` - unknown; unknown

```console
$ docker pull gradle@sha256:0c2251fa5e668c090801075af66ec198121bdf9961777369a6a7d2e1ad39a343
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.6 MB (5610095 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0b894fdbfdc4272158b22e52aab9679a3e4a3a2ffc4cf6e7cb846c79b04fb32b`

```dockerfile
```

-	Layers:
	-	`sha256:c498b51ec48cf9b970802c7b126546e6d3adb229a3ee3deeb9f31c632b751dda`  
		Last Modified: Fri, 18 Dec 2026 21:58:25 GMT  
		Size: 5.6 MB (5585527 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:595f9ccc39705d407eaf9be1cde784e2b1a59eda77a9f74fa32ee9e543b07cab`  
		Last Modified: Fri, 18 Dec 2026 21:58:24 GMT  
		Size: 24.6 KB (24568 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:8-jdk11-ubi9` - linux; s390x

```console
$ docker pull gradle@sha256:74cc5766a93b871fe6b1f162dc9c25b9763b592dd154b7c80d4295995195bcbd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **363.4 MB (363418330 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:723b2be290d7aa6c67b056cd81c1ee57cf0b978cf9b281a0a2637c83881e3468`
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
# Mon, 28 Dec 2026 21:44:26 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 28 Dec 2026 21:44:26 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 28 Dec 2026 21:44:26 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Mon, 28 Dec 2026 21:44:26 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en     ;     microdnf clean all # buildkit
# Mon, 28 Dec 2026 21:44:26 GMT
ENV JAVA_VERSION=jdk-11.0.33.1+1
# Mon, 28 Dec 2026 21:44:31 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='275b8e9f4c8892d6cbe1a2009e39124d46f8a22944c9b5722c81edd327947692';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jdk_aarch64_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        ppc64le)          ESUM='0adca8345bd6113e633282df7cc82bcac5d565317140da1ae4747a7b591644b4';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jdk_ppc64le_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        s390x)          ESUM='ed7c10f3f8e6b7ea6ec8bdb449d8784bbb98e92580204ae976ae86d6ee081cbf';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jdk_s390x_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        x86_64)          ESUM='3119b6dd17543e8e61fd0186f9325414bf2601270bf1edf8a314b9a51c5fb89d';          BINARY_URL='https://github.com/adoptium/temurin11-binaries/releases/download/jdk-11.0.33.1%2B1/OpenJDK11U-jdk_x64_linux_hotspot_11.0.33.1_1.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip; # buildkit
# Mon, 28 Dec 2026 21:44:32 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Mon, 28 Dec 2026 21:44:32 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Mon, 28 Dec 2026 21:44:32 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Mon, 28 Dec 2026 21:44:32 GMT
CMD ["jshell"]
# Mon, 28 Dec 2026 22:02:31 GMT
CMD ["gradle"]
# Mon, 28 Dec 2026 22:02:31 GMT
ENV GRADLE_HOME=/opt/gradle
# Mon, 28 Dec 2026 22:02:31 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 101 gradle     && useradd --system --gid gradle --uid 101 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Mon, 28 Dec 2026 22:02:31 GMT
VOLUME [/home/gradle/.gradle]
# Mon, 28 Dec 2026 22:02:31 GMT
WORKDIR /home/gradle
# Mon, 28 Dec 2026 22:02:36 GMT
RUN set -o errexit -o nounset     && microdnf install -y         make         curl-minimal         wget         tar                 findutils                 unzip         which                 git         git-lfs         subversion     && microdnf clean all         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which svn # buildkit
# Mon, 28 Dec 2026 22:02:36 GMT
ENV GRADLE_VERSION=8.14.9
# Mon, 28 Dec 2026 22:02:36 GMT
ARG GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
# Mon, 28 Dec 2026 22:02:41 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Mon, 28 Dec 2026 22:02:41 GMT
USER gradle
# Mon, 28 Dec 2026 22:02:42 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Mon, 28 Dec 2026 22:02:42 GMT
USER root
```

-	Layers:
	-	`sha256:b59d5fa5be144fefaab94257928dffd64a72acabde6d71351075d2db4f82298b`  
		Last Modified: Wed, 23 Dec 2026 12:16:21 GMT  
		Size: 38.7 MB (38744761 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:08db4a7fc5f54adc1dda132fbc3a6f9a234e59b13fd81268be4dbcec72c20f5e`  
		Last Modified: Mon, 28 Dec 2026 21:45:35 GMT  
		Size: 27.7 MB (27688570 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:51f16258afca3a08442bc787dfee1febd555c7d5947028de8f08b55b5db169b6`  
		Last Modified: Mon, 28 Dec 2026 21:45:37 GMT  
		Size: 122.5 MB (122460197 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:35d2403ead217e814105ad85e803b0918a94173035c261bf289befe3ca5fc346`  
		Last Modified: Mon, 28 Dec 2026 21:45:35 GMT  
		Size: 130.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a8f708e1763f39afb28bf6d16946e878a9a34bdacff3d8fba41cc1553167e234`  
		Last Modified: Mon, 28 Dec 2026 21:45:35 GMT  
		Size: 2.5 KB (2470 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5ab36e774dae6f1a3bbab6181b1d8f9c3b60952ea9d1eaa81ff138627cbcff1b`  
		Last Modified: Mon, 28 Dec 2026 22:03:34 GMT  
		Size: 1.7 KB (1714 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e64c48bfe3e514640414a927262b8dc05f87e3c53689946af792544ed0d0529c`  
		Last Modified: Mon, 28 Dec 2026 22:03:35 GMT  
		Size: 37.6 MB (37572747 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8463a4a244a9660fb1c4f77b978d5087409f72c72b803eb500ded776e3fe6b04`  
		Last Modified: Mon, 28 Dec 2026 22:03:37 GMT  
		Size: 136.9 MB (136912700 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e6b6ab576f0aba5153b8238874138a7d5c56561f9903f37d8e8f3f925cac6bf6`  
		Last Modified: Mon, 28 Dec 2026 22:03:34 GMT  
		Size: 35.0 KB (35009 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:8-jdk11-ubi9` - unknown; unknown

```console
$ docker pull gradle@sha256:2c404753d29fcb70602f75d18377a9342318c471965931604fc84a500bca2f1d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **5.6 MB (5599780 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1b0f304da0d4491ec7dcd4c7558ceb2b96ed1c62d9d938fa40395b543bfc5980`

```dockerfile
```

-	Layers:
	-	`sha256:b9e4d4d013a987e98c82b8e4fa1e1a7701b8db6b45a3608a553fe14c4b85b0c1`  
		Last Modified: Mon, 28 Dec 2026 22:03:34 GMT  
		Size: 5.6 MB (5575286 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d45cc11a48f133b5d2b3bae7647f780d5f02b7c31af2676649f85e21d5c98c39`  
		Last Modified: Mon, 28 Dec 2026 22:03:34 GMT  
		Size: 24.5 KB (24494 bytes)  
		MIME: application/vnd.in-toto+json
