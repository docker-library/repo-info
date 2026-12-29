## `gradle:9-jdk27-ubi10`

```console
$ docker pull gradle@sha256:8a2f8878d5e193c4a7f22afa8c33f473a677e58efb7a5378c7102e781c56f577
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

### `gradle:9-jdk27-ubi10` - linux; amd64

```console
$ docker pull gradle@sha256:38f89251ee20aab772990fd87e60ad4ca0db7149f5a3a581d3bf665dcb2db933
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **342.7 MB (342696097 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:46081f2dd85ce5ceab68e47d08feea1e69555ccbe2f13dabf4ab37ba53d41b2e`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`
-	Default Command: `["gradle"]`

```dockerfile
# Tue, 22 Dec 2026 11:29:01 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Tue, 22 Dec 2026 11:29:01 GMT
LABEL maintainer="Red Hat, Inc."
# Tue, 22 Dec 2026 11:29:01 GMT
LABEL vendor="Red Hat, Inc."
# Tue, 22 Dec 2026 11:29:01 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Tue, 22 Dec 2026 11:29:01 GMT
LABEL com.redhat.component="ubi10-minimal-container"       name="ubi10/ubi-minimal"       version="10.3"       cpe="cpe:/o:redhat:enterprise_linux:10.3"       distribution-scope="public"
# Tue, 22 Dec 2026 11:29:01 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Tue, 22 Dec 2026 11:29:01 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 10."
# Tue, 22 Dec 2026 11:29:01 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 22 Dec 2026 11:29:01 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 22 Dec 2026 11:29:01 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 10 Minimal"
# Tue, 22 Dec 2026 11:29:01 GMT
LABEL io.openshift.expose-services=""
# Tue, 22 Dec 2026 11:29:01 GMT
LABEL io.openshift.tags="minimal rhel10"
# Tue, 22 Dec 2026 11:29:01 GMT
ENV container oci
# Tue, 22 Dec 2026 11:29:02 GMT
COPY dir:732338dc385b78590e0e1fb350991a757e80a1fd8536a5c53661c25aa08d67e2 in /      
# Tue, 22 Dec 2026 11:29:02 GMT
COPY file:5de33b5fc08b00635bccf9134a18978dba13e2250aa51838f9969515a3957847 in /etc/yum.repos.d/.      
# Tue, 22 Dec 2026 11:29:02 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 11:29:02 GMT
COPY dir:e70852458ec9cb82c9f3a2c0fa94ccf8c25f29201713759dd42dde8e8e758808 in /usr/share/buildinfo/      
# Tue, 22 Dec 2026 11:29:02 GMT
COPY dir:e70852458ec9cb82c9f3a2c0fa94ccf8c25f29201713759dd42dde8e8e758808 in /root/buildinfo/      
# Tue, 22 Dec 2026 11:29:02 GMT
LABEL "org.opencontainers.image.created"="2026-12-22T11:28:40Z" "org.opencontainers.image.revision"="5a479c9bdc31d6812b32721760f37d09c9f2c696" "build-date"="2026-12-22T11:28:40Z" "architecture"="x86_64" "vcs-ref"="5a479c9bdc31d6812b32721760f37d09c9f2c696" "vcs-type"="git" "release"="1797938795"org.opencontainers.image.created=2026-12-22T11:28:40Z,org.opencontainers.image.revision=5a479c9bdc31d6812b32721760f37d09c9f2c696
# Mon, 28 Dec 2026 21:49:04 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 28 Dec 2026 21:49:04 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 28 Dec 2026 21:49:04 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Mon, 28 Dec 2026 21:49:04 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en         gnupg2     ;     microdnf clean all # buildkit
# Mon, 28 Dec 2026 21:49:04 GMT
ENV JAVA_VERSION=jdk-27.0.1.1+4
# Mon, 28 Dec 2026 21:51:08 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='fc6986815165fc9506eb6a01ace00942f5c91c993102355ab01cea3e2de9736d';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_aarch64_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        ppc64le)          ESUM='7250ecc091b6b4020918dc084b3ad0ee5e7bd136a52ee9a29e85954147ebb694';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_ppc64le_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        s390x)          ESUM='32950ee8da75cb0472b3c77f3559384ecf2740652c664a9db0f24c3423c0a79f';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_s390x_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        x86_64)          ESUM='005e57ee860978acfeeff1be2b30f770664fe2b941e9b803c61c76992086d107';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_x64_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip; # buildkit
# Mon, 28 Dec 2026 21:51:09 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Mon, 28 Dec 2026 21:51:09 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Mon, 28 Dec 2026 21:51:09 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Mon, 28 Dec 2026 21:51:09 GMT
CMD ["jshell"]
# Mon, 28 Dec 2026 22:06:19 GMT
CMD ["gradle"]
# Mon, 28 Dec 2026 22:06:19 GMT
ENV GRADLE_HOME=/opt/gradle
# Mon, 28 Dec 2026 22:06:19 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 101 gradle     && useradd --system --gid gradle --uid 101 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Mon, 28 Dec 2026 22:06:19 GMT
VOLUME [/home/gradle/.gradle]
# Mon, 28 Dec 2026 22:06:19 GMT
WORKDIR /home/gradle
# Mon, 28 Dec 2026 22:06:31 GMT
RUN set -o errexit -o nounset     && microdnf install -y         make         curl         wget         tar                 findutils                 unzip         which                 git         git-lfs         subversion     && microdnf clean all         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which svn # buildkit
# Mon, 28 Dec 2026 22:06:31 GMT
ENV GRADLE_VERSION=9.9.4
# Mon, 28 Dec 2026 22:06:31 GMT
ARG GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
# Mon, 28 Dec 2026 22:06:33 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Mon, 28 Dec 2026 22:06:33 GMT
USER gradle
# Mon, 28 Dec 2026 22:06:34 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Mon, 28 Dec 2026 22:06:34 GMT
USER root
```

-	Layers:
	-	`sha256:ced1ca398d72f65863e4b06485edfdec687296431ed4471452505c5e70d07589`  
		Last Modified: Tue, 22 Dec 2026 18:10:45 GMT  
		Size: 35.0 MB (35020897 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0226d50ac8a3b6fc44984cc7313fec9440bf182fd212c88ac65176caabcb80f0`  
		Last Modified: Mon, 28 Dec 2026 21:49:46 GMT  
		Size: 22.4 MB (22390902 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a65a9c0daab276ba4beb0336f414b1a8f87fc5cd859208590acd634f2e447444`  
		Last Modified: Mon, 28 Dec 2026 21:51:50 GMT  
		Size: 93.7 MB (93650285 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9f97682bec6df19095395822fdaffe3e4fb797b0e67903045737b9636ea43edf`  
		Last Modified: Mon, 28 Dec 2026 21:51:48 GMT  
		Size: 129.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cbf028778c67e9c79b7e35da3016e36dc106f165d910dea4eae2e4d99342a400`  
		Last Modified: Mon, 28 Dec 2026 21:51:48 GMT  
		Size: 2.5 KB (2470 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4c4095322a770e6c198726fdb172ec62d40f272ec6070e4ce6123520a097dd87`  
		Last Modified: Mon, 28 Dec 2026 22:07:18 GMT  
		Size: 1.4 KB (1445 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e1aaf0592e61df2b31bed27d479048827add39e20f4f92380a9f336b6c9c0946`  
		Last Modified: Mon, 28 Dec 2026 22:07:21 GMT  
		Size: 56.6 MB (56633029 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:855bf755f1e1832e704f7da61371e0717f18fd8508bf68fdc00bdd67c26412cb`  
		Last Modified: Mon, 28 Dec 2026 22:07:22 GMT  
		Size: 135.0 MB (134971295 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1b754f87f80494e7135511eb5c8524b7c019875d5087023cf497ab51ddeb05db`  
		Last Modified: Mon, 28 Dec 2026 22:07:18 GMT  
		Size: 25.6 KB (25613 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk27-ubi10` - unknown; unknown

```console
$ docker pull gradle@sha256:176127e28728802af5993e3fdab8907ff8bab9b0dbd0ae408c514ef0668e391a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.4 MB (7390128 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:81a378a972f2ec28378741a19fa8b351a7456346e10bbe2b489454c3eb7c365f`

```dockerfile
```

-	Layers:
	-	`sha256:8891e24584fff07b5c2763862a483dee758aaac3a22fa976249af923741dc768`  
		Last Modified: Mon, 28 Dec 2026 22:07:18 GMT  
		Size: 7.4 MB (7365700 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b418d8000c13ba9f819df7ad3cf88bac53e8ec7268fc6d80a73aaef44b2d1f06`  
		Last Modified: Mon, 28 Dec 2026 22:07:18 GMT  
		Size: 24.4 KB (24428 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:9-jdk27-ubi10` - linux; arm64 variant v8

```console
$ docker pull gradle@sha256:da5dc53b663413447dd1f52aab9baae4b5df3e817706ddf9f63f0398ab696fd1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **339.2 MB (339222773 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0a50e5f4b26fb1ef67f1b0c32b233b94d019641df1dca78690e9217aaf35738a`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`
-	Default Command: `["gradle"]`

```dockerfile
# Tue, 22 Dec 2026 11:32:35 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Tue, 22 Dec 2026 11:32:35 GMT
LABEL maintainer="Red Hat, Inc."
# Tue, 22 Dec 2026 11:32:35 GMT
LABEL vendor="Red Hat, Inc."
# Tue, 22 Dec 2026 11:32:35 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Tue, 22 Dec 2026 11:32:35 GMT
LABEL com.redhat.component="ubi10-minimal-container"       name="ubi10/ubi-minimal"       version="10.3"       cpe="cpe:/o:redhat:enterprise_linux:10.3"       distribution-scope="public"
# Tue, 22 Dec 2026 11:32:35 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Tue, 22 Dec 2026 11:32:35 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 10."
# Tue, 22 Dec 2026 11:32:35 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 22 Dec 2026 11:32:35 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 22 Dec 2026 11:32:35 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 10 Minimal"
# Tue, 22 Dec 2026 11:32:35 GMT
LABEL io.openshift.expose-services=""
# Tue, 22 Dec 2026 11:32:35 GMT
LABEL io.openshift.tags="minimal rhel10"
# Tue, 22 Dec 2026 11:32:35 GMT
ENV container oci
# Tue, 22 Dec 2026 11:32:36 GMT
COPY dir:8f60e79770a619023bad870d62d31d144f4879f49c9df9ddd074405356e0e1d7 in /      
# Tue, 22 Dec 2026 11:32:36 GMT
COPY file:5de33b5fc08b00635bccf9134a18978dba13e2250aa51838f9969515a3957847 in /etc/yum.repos.d/.      
# Tue, 22 Dec 2026 11:32:36 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 11:32:36 GMT
COPY dir:811b3b750ca5e0f31a2fce5cc455becfd63195699a6902dad0673db675110d50 in /usr/share/buildinfo/      
# Tue, 22 Dec 2026 11:32:36 GMT
COPY dir:811b3b750ca5e0f31a2fce5cc455becfd63195699a6902dad0673db675110d50 in /root/buildinfo/      
# Tue, 22 Dec 2026 11:32:37 GMT
LABEL "org.opencontainers.image.created"="2026-12-22T11:32:14Z" "org.opencontainers.image.revision"="5a479c9bdc31d6812b32721760f37d09c9f2c696" "build-date"="2026-12-22T11:32:14Z" "architecture"="aarch64" "vcs-ref"="5a479c9bdc31d6812b32721760f37d09c9f2c696" "vcs-type"="git" "release"="1797938795"org.opencontainers.image.created=2026-12-22T11:32:14Z,org.opencontainers.image.revision=5a479c9bdc31d6812b32721760f37d09c9f2c696
# Mon, 28 Dec 2026 21:49:29 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 28 Dec 2026 21:49:29 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 28 Dec 2026 21:49:29 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Mon, 28 Dec 2026 21:49:29 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en         gnupg2     ;     microdnf clean all # buildkit
# Mon, 28 Dec 2026 21:49:29 GMT
ENV JAVA_VERSION=jdk-27.0.1.1+4
# Mon, 28 Dec 2026 21:49:35 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='fc6986815165fc9506eb6a01ace00942f5c91c993102355ab01cea3e2de9736d';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_aarch64_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        ppc64le)          ESUM='7250ecc091b6b4020918dc084b3ad0ee5e7bd136a52ee9a29e85954147ebb694';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_ppc64le_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        s390x)          ESUM='32950ee8da75cb0472b3c77f3559384ecf2740652c664a9db0f24c3423c0a79f';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_s390x_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        x86_64)          ESUM='005e57ee860978acfeeff1be2b30f770664fe2b941e9b803c61c76992086d107';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_x64_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip; # buildkit
# Mon, 28 Dec 2026 21:49:37 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Mon, 28 Dec 2026 21:49:37 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Mon, 28 Dec 2026 21:49:37 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Mon, 28 Dec 2026 21:49:37 GMT
CMD ["jshell"]
# Mon, 28 Dec 2026 22:00:54 GMT
CMD ["gradle"]
# Mon, 28 Dec 2026 22:00:54 GMT
ENV GRADLE_HOME=/opt/gradle
# Mon, 28 Dec 2026 22:00:54 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 101 gradle     && useradd --system --gid gradle --uid 101 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Mon, 28 Dec 2026 22:00:54 GMT
VOLUME [/home/gradle/.gradle]
# Mon, 28 Dec 2026 22:00:54 GMT
WORKDIR /home/gradle
# Mon, 28 Dec 2026 22:01:04 GMT
RUN set -o errexit -o nounset     && microdnf install -y         make         curl         wget         tar                 findutils                 unzip         which                 git         git-lfs         subversion     && microdnf clean all         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which svn # buildkit
# Mon, 28 Dec 2026 22:01:04 GMT
ENV GRADLE_VERSION=9.9.4
# Mon, 28 Dec 2026 22:01:04 GMT
ARG GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
# Mon, 28 Dec 2026 22:01:06 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Mon, 28 Dec 2026 22:01:06 GMT
USER gradle
# Mon, 28 Dec 2026 22:01:07 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Mon, 28 Dec 2026 22:01:07 GMT
USER root
```

-	Layers:
	-	`sha256:e2ea104ebf35a43122df6f9e7a57a388e00dab29820d57763f5fbf61a15707a6`  
		Last Modified: Tue, 22 Dec 2026 18:20:21 GMT  
		Size: 33.2 MB (33179748 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8a1c71ea912fe045a7b4fd3633ac6cd0cb1e4ce554dd0a118f34252bc36cb8a3`  
		Last Modified: Mon, 28 Dec 2026 21:50:21 GMT  
		Size: 22.6 MB (22644332 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3af11f692776a59210b0f43e2dfd174ba1ee0094f256ad9881f2eed413bf08f4`  
		Last Modified: Mon, 28 Dec 2026 21:50:22 GMT  
		Size: 92.7 MB (92664015 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:97997671bce115b11617f7978ec49f4c2a60cc6c28dfcfcf3607b07098653713`  
		Last Modified: Mon, 28 Dec 2026 21:50:19 GMT  
		Size: 128.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6f128510f03c662634a14fd1d0ba2b024636e4477cf863c90dc0ea9832244ce2`  
		Last Modified: Mon, 28 Dec 2026 21:50:20 GMT  
		Size: 2.5 KB (2472 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fc4e075dcf59c0e4204ee25e914ae1208438bfb3987aba238d8c7f2de9060d07`  
		Last Modified: Mon, 28 Dec 2026 22:01:54 GMT  
		Size: 1.4 KB (1443 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4d828ec0d5141b869ed86c14ef1685bf8917676d4ff5f29468091a84a014f703`  
		Last Modified: Mon, 28 Dec 2026 22:01:57 GMT  
		Size: 55.7 MB (55729946 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:deb4b7bf1522ddf46841796a1848089cd0d02ead066dc4d1c393024d0c5e0a83`  
		Last Modified: Mon, 28 Dec 2026 22:01:58 GMT  
		Size: 135.0 MB (134971315 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ce03fc9431946c28c139713f7f725369a34e4e0002e0b659f729a32b18dbd53a`  
		Last Modified: Mon, 28 Dec 2026 22:01:54 GMT  
		Size: 29.3 KB (29342 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk27-ubi10` - unknown; unknown

```console
$ docker pull gradle@sha256:ace64d88f9556dc379f3ed6fea7d70f086fb2d39bdc0fcf00d677a2a13cd3a9b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.4 MB (7388579 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c07cf8606b59284a00f60746845848bb133e07ea83c7e8229a4e5a2f1c196759`

```dockerfile
```

-	Layers:
	-	`sha256:577ee2806d72af19df415d843d1f869851f1a1c2dcb8c77a1da8f06314f88f9e`  
		Last Modified: Mon, 28 Dec 2026 22:01:54 GMT  
		Size: 7.4 MB (7363953 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:30eef14d7244ddf38203db45ded6462216a781b69e9de27a582628768a77de13`  
		Last Modified: Mon, 28 Dec 2026 22:01:54 GMT  
		Size: 24.6 KB (24626 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:9-jdk27-ubi10` - linux; ppc64le

```console
$ docker pull gradle@sha256:fe68818849b00803de91ffc5cfd777ed305549ce970575c3c56a077653f62dad
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **348.7 MB (348741087 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b07c47317f0e16b558d787a301bf4f095f16075f5596095e2e0372a27bfb9f9a`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`
-	Default Command: `["gradle"]`

```dockerfile
# Tue, 22 Dec 2026 15:24:39 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Tue, 22 Dec 2026 15:24:39 GMT
LABEL maintainer="Red Hat, Inc."
# Tue, 22 Dec 2026 15:24:39 GMT
LABEL vendor="Red Hat, Inc."
# Tue, 22 Dec 2026 15:24:39 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Tue, 22 Dec 2026 15:24:39 GMT
LABEL com.redhat.component="ubi10-minimal-container"       name="ubi10/ubi-minimal"       version="10.3"       cpe="cpe:/o:redhat:enterprise_linux:10.3"       distribution-scope="public"
# Tue, 22 Dec 2026 15:24:39 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Tue, 22 Dec 2026 15:24:39 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 10."
# Tue, 22 Dec 2026 15:24:39 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 22 Dec 2026 15:24:39 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 22 Dec 2026 15:24:39 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 10 Minimal"
# Tue, 22 Dec 2026 15:24:39 GMT
LABEL io.openshift.expose-services=""
# Tue, 22 Dec 2026 15:24:39 GMT
LABEL io.openshift.tags="minimal rhel10"
# Tue, 22 Dec 2026 15:24:39 GMT
ENV container oci
# Tue, 22 Dec 2026 15:24:40 GMT
COPY dir:2de6fc66f113da4002cdd9f832dab741c5efdddaa5f0bbb1b3e5e3a6b19a7335 in /      
# Tue, 22 Dec 2026 15:24:40 GMT
COPY file:5de33b5fc08b00635bccf9134a18978dba13e2250aa51838f9969515a3957847 in /etc/yum.repos.d/.      
# Tue, 22 Dec 2026 15:24:40 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 15:24:40 GMT
COPY dir:c978154acb5ff2be3825c628fab1274236d32713bafb1d39be1b05e4287c6563 in /usr/share/buildinfo/      
# Tue, 22 Dec 2026 15:24:40 GMT
COPY dir:c978154acb5ff2be3825c628fab1274236d32713bafb1d39be1b05e4287c6563 in /root/buildinfo/      
# Tue, 22 Dec 2026 15:24:40 GMT
LABEL "org.opencontainers.image.created"="2026-12-22T15:24:15Z" "org.opencontainers.image.revision"="5a479c9bdc31d6812b32721760f37d09c9f2c696" "build-date"="2026-12-22T15:24:15Z" "architecture"="ppc64le" "vcs-ref"="5a479c9bdc31d6812b32721760f37d09c9f2c696" "vcs-type"="git" "release"="1797938795"org.opencontainers.image.created=2026-12-22T15:24:15Z,org.opencontainers.image.revision=5a479c9bdc31d6812b32721760f37d09c9f2c696
# Mon, 28 Dec 2026 21:44:12 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 28 Dec 2026 21:44:12 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 28 Dec 2026 21:44:12 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Mon, 28 Dec 2026 21:44:12 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en         gnupg2     ;     microdnf clean all # buildkit
# Mon, 28 Dec 2026 21:44:12 GMT
ENV JAVA_VERSION=jdk-27.0.1.1+4
# Mon, 28 Dec 2026 22:00:19 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='fc6986815165fc9506eb6a01ace00942f5c91c993102355ab01cea3e2de9736d';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_aarch64_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        ppc64le)          ESUM='7250ecc091b6b4020918dc084b3ad0ee5e7bd136a52ee9a29e85954147ebb694';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_ppc64le_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        s390x)          ESUM='32950ee8da75cb0472b3c77f3559384ecf2740652c664a9db0f24c3423c0a79f';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_s390x_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        x86_64)          ESUM='005e57ee860978acfeeff1be2b30f770664fe2b941e9b803c61c76992086d107';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_x64_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip; # buildkit
# Mon, 28 Dec 2026 22:00:23 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Mon, 28 Dec 2026 22:00:23 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Mon, 28 Dec 2026 22:00:23 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Mon, 28 Dec 2026 22:00:23 GMT
CMD ["jshell"]
# Mon, 28 Dec 2026 22:20:23 GMT
CMD ["gradle"]
# Mon, 28 Dec 2026 22:20:23 GMT
ENV GRADLE_HOME=/opt/gradle
# Mon, 28 Dec 2026 22:20:23 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 101 gradle     && useradd --system --gid gradle --uid 101 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Mon, 28 Dec 2026 22:20:23 GMT
VOLUME [/home/gradle/.gradle]
# Mon, 28 Dec 2026 22:20:24 GMT
WORKDIR /home/gradle
# Mon, 28 Dec 2026 22:20:48 GMT
RUN set -o errexit -o nounset     && microdnf install -y         make         curl         wget         tar                 findutils                 unzip         which                 git         git-lfs         subversion     && microdnf clean all         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which svn # buildkit
# Mon, 28 Dec 2026 22:20:48 GMT
ENV GRADLE_VERSION=9.9.4
# Mon, 28 Dec 2026 22:20:48 GMT
ARG GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
# Mon, 28 Dec 2026 22:20:53 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Mon, 28 Dec 2026 22:20:53 GMT
USER gradle
# Mon, 28 Dec 2026 22:20:55 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Mon, 28 Dec 2026 22:20:55 GMT
USER root
```

-	Layers:
	-	`sha256:4689e5c113b8dc470c1b6475f7d0b78210f0a5af56afbab6b96185f79e93ac7c`  
		Last Modified: Tue, 22 Dec 2026 18:20:36 GMT  
		Size: 39.2 MB (39176131 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:12cef072b94e9761bbb3dd9532b298fb5b5ca8c03357d99c951784dc90f576d9`  
		Last Modified: Mon, 28 Dec 2026 21:45:56 GMT  
		Size: 23.7 MB (23689218 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:39ce3a0364c8a70887022f74694e2fe48db534e06aec56ee47fda4e6fa120672`  
		Last Modified: Mon, 28 Dec 2026 22:02:05 GMT  
		Size: 91.9 MB (91934170 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4ac96146a384be4d0e162f5d76fe33779b0008b5aa5e081461cef828549c1f91`  
		Last Modified: Mon, 28 Dec 2026 22:02:02 GMT  
		Size: 130.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:973d1ba5e33f6d134d6e46e75d3ea6c967460d7b040b8f6865dd315d31908bce`  
		Last Modified: Mon, 28 Dec 2026 22:02:02 GMT  
		Size: 2.5 KB (2471 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fff09e3d62723cad75f251a71f4ef653cb632aef0db76b5d2eea092aceba8843`  
		Last Modified: Mon, 28 Dec 2026 22:22:31 GMT  
		Size: 1.4 KB (1446 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:10cee11e98fc4a098b7473595ba08629b37df27f628c6b94430a16217a2c781d`  
		Last Modified: Mon, 28 Dec 2026 22:22:34 GMT  
		Size: 59.0 MB (58965794 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:451f5ed46ef305e7a0bf6621b04a957d110be6184807a03e0412c19922e33e96`  
		Last Modified: Mon, 28 Dec 2026 22:22:36 GMT  
		Size: 135.0 MB (134971317 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:00e6ea559412da9088727b2c0d4bce3da6736acce41cd56effddabb9d2b1878e`  
		Last Modified: Mon, 28 Dec 2026 22:22:31 GMT  
		Size: 378.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk27-ubi10` - unknown; unknown

```console
$ docker pull gradle@sha256:17bf4b83fb1bf9e1584baac433aa851e24ebcc1419f99eed8c506fdf84855217
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.4 MB (7363794 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:312f160fb51c14ff694244ab9b932e38fef09116376965150cff354e75e1da45`

```dockerfile
```

-	Layers:
	-	`sha256:01d893d5c8f6a29f017695bacc2f72e03892dc2c538ab3cb7d0116dfa6e5257a`  
		Last Modified: Mon, 28 Dec 2026 22:22:31 GMT  
		Size: 7.3 MB (7339295 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a38c7aace465f867c5aa8d98cb26032d2cc65daa41a3819285942e2a9a75a398`  
		Last Modified: Mon, 28 Dec 2026 22:22:31 GMT  
		Size: 24.5 KB (24499 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:9-jdk27-ubi10` - linux; s390x

```console
$ docker pull gradle@sha256:18181d51550c7d1fffb099130d53885510f19f38a56bcb542a52d5e3a7de657a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **341.6 MB (341556645 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:739a79de9a3c5641562a4306d593adf733c0c48fffcf545b3706ebb6c280e847`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`
-	Default Command: `["gradle"]`

```dockerfile
# Tue, 22 Dec 2026 11:36:52 GMT
LABEL "io.buildah.stage.name"="1" "io.buildah.stage.base"="scratch"
# Tue, 22 Dec 2026 11:36:52 GMT
LABEL maintainer="Red Hat, Inc."
# Tue, 22 Dec 2026 11:36:52 GMT
LABEL vendor="Red Hat, Inc."
# Tue, 22 Dec 2026 11:36:52 GMT
LABEL url="https://catalog.redhat.com/en/search?searchType=containers"
# Tue, 22 Dec 2026 11:36:52 GMT
LABEL com.redhat.component="ubi10-minimal-container"       name="ubi10/ubi-minimal"       version="10.3"       cpe="cpe:/o:redhat:enterprise_linux:10.3"       distribution-scope="public"
# Tue, 22 Dec 2026 11:36:52 GMT
LABEL com.redhat.license_terms="https://www.redhat.com/en/about/red-hat-end-user-license-agreements#UBI"
# Tue, 22 Dec 2026 11:36:52 GMT
LABEL summary="Provides the latest release of the minimal Red Hat Universal Base Image 10."
# Tue, 22 Dec 2026 11:36:52 GMT
LABEL description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 22 Dec 2026 11:36:52 GMT
LABEL io.k8s.description="The Universal Base Image Minimal is a stripped down image that uses microdnf as a package manager. This base image is freely redistributable, but Red Hat only supports Red Hat technologies through subscriptions for Red Hat products. This image is maintained by Red Hat and updated regularly."
# Tue, 22 Dec 2026 11:36:52 GMT
LABEL io.k8s.display-name="Red Hat Universal Base Image 10 Minimal"
# Tue, 22 Dec 2026 11:36:52 GMT
LABEL io.openshift.expose-services=""
# Tue, 22 Dec 2026 11:36:52 GMT
LABEL io.openshift.tags="minimal rhel10"
# Tue, 22 Dec 2026 11:36:52 GMT
ENV container oci
# Tue, 22 Dec 2026 11:36:53 GMT
COPY dir:41e64757722778b5119f33746153a59f5b4b8b5b6bea06014f009a52d18bed5f in /      
# Tue, 22 Dec 2026 11:36:53 GMT
COPY file:5de33b5fc08b00635bccf9134a18978dba13e2250aa51838f9969515a3957847 in /etc/yum.repos.d/.      
# Tue, 22 Dec 2026 11:36:53 GMT
CMD ["/bin/bash"]
# Tue, 22 Dec 2026 11:36:53 GMT
COPY dir:131374e707f0ad070397064ef3717a308e51a74d126d19957070e2d8673b130e in /usr/share/buildinfo/      
# Tue, 22 Dec 2026 11:36:53 GMT
COPY dir:131374e707f0ad070397064ef3717a308e51a74d126d19957070e2d8673b130e in /root/buildinfo/      
# Tue, 22 Dec 2026 11:36:53 GMT
LABEL "org.opencontainers.image.created"="2026-12-22T11:35:48Z" "org.opencontainers.image.revision"="5a479c9bdc31d6812b32721760f37d09c9f2c696" "build-date"="2026-12-22T11:35:48Z" "architecture"="s390x" "vcs-ref"="5a479c9bdc31d6812b32721760f37d09c9f2c696" "vcs-type"="git" "release"="1797938795"org.opencontainers.image.created=2026-12-22T11:35:48Z,org.opencontainers.image.revision=5a479c9bdc31d6812b32721760f37d09c9f2c696
# Mon, 28 Dec 2026 21:44:18 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Mon, 28 Dec 2026 21:44:18 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Mon, 28 Dec 2026 21:44:18 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Mon, 28 Dec 2026 21:44:18 GMT
RUN set -eux;     microdnf install -y         gzip         tar         binutils         tzdata         wget         ca-certificates         openssl         fontconfig         glibc-langpack-en         gnupg2     ;     microdnf clean all # buildkit
# Mon, 28 Dec 2026 21:44:18 GMT
ENV JAVA_VERSION=jdk-27.0.1.1+4
# Mon, 28 Dec 2026 22:03:09 GMT
RUN set -eux;     ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)";     case "${ARCH}" in        aarch64)          ESUM='fc6986815165fc9506eb6a01ace00942f5c91c993102355ab01cea3e2de9736d';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_aarch64_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        ppc64le)          ESUM='7250ecc091b6b4020918dc084b3ad0ee5e7bd136a52ee9a29e85954147ebb694';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_ppc64le_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        s390x)          ESUM='32950ee8da75cb0472b3c77f3559384ecf2740652c664a9db0f24c3423c0a79f';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_s390x_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        x86_64)          ESUM='005e57ee860978acfeeff1be2b30f770664fe2b941e9b803c61c76992086d107';          BINARY_URL='https://github.com/adoptium/temurin27-binaries/releases/download/jdk-27.0.1.1%2B4/OpenJDK27U-jdk_x64_linux_hotspot_27.0.1.1_4.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip; # buildkit
# Mon, 28 Dec 2026 22:03:11 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Mon, 28 Dec 2026 22:03:11 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Mon, 28 Dec 2026 22:03:11 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Mon, 28 Dec 2026 22:03:11 GMT
CMD ["jshell"]
# Mon, 28 Dec 2026 22:07:08 GMT
CMD ["gradle"]
# Mon, 28 Dec 2026 22:07:08 GMT
ENV GRADLE_HOME=/opt/gradle
# Mon, 28 Dec 2026 22:07:08 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 101 gradle     && useradd --system --gid gradle --uid 101 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Mon, 28 Dec 2026 22:07:08 GMT
VOLUME [/home/gradle/.gradle]
# Mon, 28 Dec 2026 22:07:08 GMT
WORKDIR /home/gradle
# Mon, 28 Dec 2026 22:07:13 GMT
RUN set -o errexit -o nounset     && microdnf install -y         make         curl         wget         tar                 findutils                 unzip         which                 git         git-lfs         subversion     && microdnf clean all         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which svn # buildkit
# Mon, 28 Dec 2026 22:07:13 GMT
ENV GRADLE_VERSION=9.9.4
# Mon, 28 Dec 2026 22:07:13 GMT
ARG GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
# Mon, 28 Dec 2026 22:07:16 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Mon, 28 Dec 2026 22:07:16 GMT
USER gradle
# Mon, 28 Dec 2026 22:07:16 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Mon, 28 Dec 2026 22:07:16 GMT
USER root
```

-	Layers:
	-	`sha256:67047921b1262718a79a4b71e75377955583cb94fb6e8694ddf19010d7c92aae`  
		Last Modified: Tue, 22 Dec 2026 18:20:29 GMT  
		Size: 34.9 MB (34883967 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:757caafc691c459173ce70b1568b2809fcc4082367ddcdef8dcea43626fcbe56`  
		Last Modified: Mon, 28 Dec 2026 21:45:11 GMT  
		Size: 22.7 MB (22736697 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7d859c0e8cb1e058984d693bafe155f598be2fe32d3227179ff795f03bebcc25`  
		Last Modified: Mon, 28 Dec 2026 22:03:56 GMT  
		Size: 90.1 MB (90078626 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9a1025d0b3332112e9457db366077da0b1ffaae917b840d569b0170d920217b3`  
		Last Modified: Mon, 28 Dec 2026 22:03:54 GMT  
		Size: 131.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6f99fcbca161262637600e89439074a5fc28b6e026a936e7e397de6cebd036aa`  
		Last Modified: Mon, 28 Dec 2026 22:03:54 GMT  
		Size: 2.5 KB (2470 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bc6a0465fc4aec320313e7b91887fe275f6093a57c26069af3d9edd3ef9fbf1f`  
		Last Modified: Mon, 28 Dec 2026 22:08:04 GMT  
		Size: 1.4 KB (1445 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6d47027f89efb37f72c85f41832790d6c31b63f522aef3492786e00b94202a94`  
		Last Modified: Mon, 28 Dec 2026 22:08:06 GMT  
		Size: 58.9 MB (58881591 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:04199d0ffc94fdd8148f34a2d96fae1c766a072fc87214e9cb60ac135b22ecdc`  
		Last Modified: Mon, 28 Dec 2026 22:08:07 GMT  
		Size: 135.0 MB (134971314 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0c894c7e210d0e576314e21f829f7649155b827d3d24bd82c43666120768e910`  
		Last Modified: Mon, 28 Dec 2026 22:08:04 GMT  
		Size: 372.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk27-ubi10` - unknown; unknown

```console
$ docker pull gradle@sha256:3b328065b170437e014f71bb373b2b92b26aadf38ec6bce6aaac4ec89a0aeae1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **7.4 MB (7354099 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ccec729c93d6f4d6ba14248422782d9c59e9438fcc1588987ae48a6ff80719d7`

```dockerfile
```

-	Layers:
	-	`sha256:ecab4465be35a349b269d9799f3c8bcc3c66f181aba536a52e47c3c52db17c85`  
		Last Modified: Mon, 28 Dec 2026 22:08:04 GMT  
		Size: 7.3 MB (7329672 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:798f217e0c986834c137226206ae9f6d877f232d485d5838a8c26f315765bad7`  
		Last Modified: Mon, 28 Dec 2026 22:08:04 GMT  
		Size: 24.4 KB (24427 bytes)  
		MIME: application/vnd.in-toto+json
