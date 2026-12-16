## `gradle:9-jdk21-jammy`

```console
$ docker pull gradle@sha256:bb8b1418ee850f8a95c828cf04c69fd5d96d5597e09a260675d53475d45b4a73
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

### `gradle:9-jdk21-jammy` - linux; amd64

```console
$ docker pull gradle@sha256:4760cd6de27ef7f45572ceba3d5fa841bc7685eabcef16d9752f09b3c901f1d0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **394.8 MB (394815513 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:41b407d9cc056434fd936c9cf46ba9f5cd47d3505a42d44476c0ee1dff865206`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`
-	Default Command: `["gradle"]`

```dockerfile
# Mon, 14 Dec 2026 20:14:08 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:14:08 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:14:08 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:14:13 GMT
ADD file:ce53e00103d03b64ec318929664474576ed41d42faedfc5e39176cabf8dedb07 in / 
# Mon, 14 Dec 2026 20:14:13 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:34:14 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 16 Dec 2026 02:34:14 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 02:34:14 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Wed, 16 Dec 2026 02:34:14 GMT
RUN set -eux;     apt-get update;     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends         curl         wget         gnupg         fontconfig         ca-certificates p11-kit         binutils         tzdata         locales     ;     echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen;     locale-gen en_US.UTF-8;     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:34:14 GMT
ENV JAVA_VERSION=jdk-21.0.13.1+2
# Wed, 16 Dec 2026 02:34:21 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64)          ESUM='bb8a93f9ae6e7a693b2b721e85dbeff26ae1a77447985a8d7afcdd9c7cf6222e';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_x64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        arm64)          ESUM='8c72816a6b308842d5ed1f13e5826b69c567da4784f7238d7e800efa71fe54b1';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_aarch64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        ppc64el)          ESUM='4d3d75690785cf593002446005427bb3c61de163f2469343572cdcb0d258ed62';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_ppc64le_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        s390x)          ESUM='cb4cc8f52538c9a0e2bccdab5ea5e7cb1b14c1731e752f1f764ccc376fcb2225';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_s390x_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip;     find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf;     ldconfig;     java -Xshare:dump; # buildkit
# Wed, 16 Dec 2026 02:34:22 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Wed, 16 Dec 2026 02:34:22 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:34:22 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Wed, 16 Dec 2026 02:34:22 GMT
CMD ["jshell"]
# Wed, 16 Dec 2026 03:29:14 GMT
CMD ["gradle"]
# Wed, 16 Dec 2026 03:29:14 GMT
ENV GRADLE_HOME=/opt/gradle
# Wed, 16 Dec 2026 03:29:14 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Wed, 16 Dec 2026 03:29:14 GMT
VOLUME [/home/gradle/.gradle]
# Wed, 16 Dec 2026 03:29:14 GMT
WORKDIR /home/gradle
# Wed, 16 Dec 2026 03:29:33 GMT
RUN set -o errexit -o nounset     && apt-get update     && apt-get install --yes --no-install-recommends         make         curl         wget         tar                 unzip                 brz         git         git-lfs         mercurial         openssh-client         subversion     && rm --recursive --force /var/lib/apt/lists/*         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which brz     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Wed, 16 Dec 2026 03:29:33 GMT
ENV GRADLE_VERSION=9.9.4
# Wed, 16 Dec 2026 03:29:33 GMT
ARG GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
# Wed, 16 Dec 2026 03:29:37 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Wed, 16 Dec 2026 03:29:37 GMT
USER gradle
# Wed, 16 Dec 2026 03:29:38 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Wed, 16 Dec 2026 03:29:38 GMT
USER root
```

-	Layers:
	-	`sha256:c9d5474fbbdf42c1b4618ae53b4ed8653f0d60cf1e3bc0f062290a0c717df00a`  
		Last Modified: Mon, 14 Dec 2026 21:35:32 GMT  
		Size: 29.9 MB (29877208 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:17a440418c0cd35b8d43a2814f595548ccb6cbc2f8249c1aac418625940c8b0a`  
		Last Modified: Wed, 16 Dec 2026 02:35:09 GMT  
		Size: 20.7 MB (20664411 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:783de6da17be624972a3f54321ad7a694dbdf04b70425450eb8ac34e0f307969`  
		Last Modified: Wed, 16 Dec 2026 02:35:12 GMT  
		Size: 158.5 MB (158450194 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c8ed4c3517ed0d2f6bc15479d50dedc4e5c0de47e61d4ee7391316abfb91981f`  
		Last Modified: Wed, 16 Dec 2026 02:35:09 GMT  
		Size: 158.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4a33c87a125aff61946b49718f2465b032f68e881bad23cea3db9e2cb7c4b130`  
		Last Modified: Wed, 16 Dec 2026 02:35:09 GMT  
		Size: 2.5 KB (2465 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:10916c753a8c813893f933f533f15adbfa121083bf4dc5bef50f96e2dbc2d74d`  
		Last Modified: Wed, 16 Dec 2026 03:30:29 GMT  
		Size: 4.3 KB (4306 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fa1ed75a84a0692b42f3c86d0953087f9870b987f4c0ee6e4ed4dc87c804ff68`  
		Last Modified: Wed, 16 Dec 2026 03:30:31 GMT  
		Size: 50.8 MB (50819813 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a03de4f31217b16ea61d779b04dec689aa220c6153d8bd2ccf06749f2eeea3de`  
		Last Modified: Wed, 16 Dec 2026 03:30:33 GMT  
		Size: 135.0 MB (134971308 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:95007ac31c220501a5ff848d5c465373a2f95dd1012799762acaddc88c448d1f`  
		Last Modified: Wed, 16 Dec 2026 03:30:29 GMT  
		Size: 25.6 KB (25618 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk21-jammy` - unknown; unknown

```console
$ docker pull gradle@sha256:912c8e00790f07b5a60c97adc4735383b24259e86823e7a8aa37e3add570f811
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.2 MB (8197678 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6a2d0c391e98a1ff2fd1fecedcbdf6fc70c60ac80ce753516b0cf680ab95e05d`

```dockerfile
```

-	Layers:
	-	`sha256:2656bd73fdee43f495f4170b385932ffc1e452db6b440a2c12165b30f0ec5527`  
		Last Modified: Wed, 16 Dec 2026 03:30:29 GMT  
		Size: 8.2 MB (8171768 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:cde4483f1a5f2bd3a80f354cbb45dbdf5d70b730fe561159248f36a3899475c4`  
		Last Modified: Wed, 16 Dec 2026 03:30:29 GMT  
		Size: 25.9 KB (25910 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:9-jdk21-jammy` - linux; arm64 variant v8

```console
$ docker pull gradle@sha256:b462efde21ca31978e14120afc1960057ee08fdb235b308b041da601811a36ae
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **394.3 MB (394327473 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8ed425b4886c7df081a01759ef09da7cd025b086805ef96d09af4c70f103e2f7`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`
-	Default Command: `["gradle"]`

```dockerfile
# Mon, 14 Dec 2026 20:15:56 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:15:56 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:15:56 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:15:59 GMT
ADD file:99e6c8f4e8aecfe6da8f9637b2dae462ccb9c9596be91df01e01805e76a7057f in / 
# Mon, 14 Dec 2026 20:15:59 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:35:20 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 16 Dec 2026 02:35:20 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 02:35:20 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Wed, 16 Dec 2026 02:35:20 GMT
RUN set -eux;     apt-get update;     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends         curl         wget         gnupg         fontconfig         ca-certificates p11-kit         binutils         tzdata         locales     ;     echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen;     locale-gen en_US.UTF-8;     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 02:35:20 GMT
ENV JAVA_VERSION=jdk-21.0.13.1+2
# Wed, 16 Dec 2026 02:35:29 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64)          ESUM='bb8a93f9ae6e7a693b2b721e85dbeff26ae1a77447985a8d7afcdd9c7cf6222e';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_x64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        arm64)          ESUM='8c72816a6b308842d5ed1f13e5826b69c567da4784f7238d7e800efa71fe54b1';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_aarch64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        ppc64el)          ESUM='4d3d75690785cf593002446005427bb3c61de163f2469343572cdcb0d258ed62';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_ppc64le_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        s390x)          ESUM='cb4cc8f52538c9a0e2bccdab5ea5e7cb1b14c1731e752f1f764ccc376fcb2225';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_s390x_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip;     find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf;     ldconfig;     java -Xshare:dump; # buildkit
# Wed, 16 Dec 2026 02:35:30 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Wed, 16 Dec 2026 02:35:30 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Wed, 16 Dec 2026 02:35:30 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Wed, 16 Dec 2026 02:35:30 GMT
CMD ["jshell"]
# Wed, 16 Dec 2026 03:58:44 GMT
CMD ["gradle"]
# Wed, 16 Dec 2026 03:58:44 GMT
ENV GRADLE_HOME=/opt/gradle
# Wed, 16 Dec 2026 03:58:44 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Wed, 16 Dec 2026 03:58:44 GMT
VOLUME [/home/gradle/.gradle]
# Wed, 16 Dec 2026 03:58:44 GMT
WORKDIR /home/gradle
# Wed, 16 Dec 2026 03:59:05 GMT
RUN set -o errexit -o nounset     && apt-get update     && apt-get install --yes --no-install-recommends         make         curl         wget         tar                 unzip                 brz         git         git-lfs         mercurial         openssh-client         subversion     && rm --recursive --force /var/lib/apt/lists/*         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which brz     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Wed, 16 Dec 2026 03:59:05 GMT
ENV GRADLE_VERSION=9.9.4
# Wed, 16 Dec 2026 03:59:05 GMT
ARG GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
# Wed, 16 Dec 2026 03:59:07 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Wed, 16 Dec 2026 03:59:07 GMT
USER gradle
# Wed, 16 Dec 2026 03:59:08 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Wed, 16 Dec 2026 03:59:08 GMT
USER root
```

-	Layers:
	-	`sha256:1d0ec1f7c4a7b50234a6cedf102270d045d296c725dcb79cb445006d136a81a1`  
		Last Modified: Mon, 14 Dec 2026 21:35:39 GMT  
		Size: 27.8 MB (27810367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:67b12c5de8e0858cfc125d51f683f948cdd34075f5ddefad4dc9cfe40925a6f6`  
		Last Modified: Wed, 16 Dec 2026 02:36:18 GMT  
		Size: 22.1 MB (22086250 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:91ca53f1c921fc421ee00821615ee9dd05d4045644b2eafeeca6867c92425973`  
		Last Modified: Wed, 16 Dec 2026 02:36:20 GMT  
		Size: 156.7 MB (156726574 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3a88c29b96207cdd60d9b55c9330957cf5baf506eb962c27a1cf7556b4e40a94`  
		Last Modified: Wed, 16 Dec 2026 02:36:17 GMT  
		Size: 159.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:84c51d5fa69465390019d0adc439f1f49c806d2da4cb00b9a4b66f3bcab0b994`  
		Last Modified: Wed, 16 Dec 2026 02:36:17 GMT  
		Size: 2.5 KB (2464 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98b2731edd39067f8bbc4567158f0563ad31d2202587083cf45302735639a544`  
		Last Modified: Wed, 16 Dec 2026 03:59:55 GMT  
		Size: 4.3 KB (4309 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:555f178f42aa366e16ab27b70e1578b8572509a249e317ac14baa6a17c60d601`  
		Last Modified: Wed, 16 Dec 2026 03:59:58 GMT  
		Size: 52.7 MB (52696648 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7301f0382ba1c211ae8e5e7658751859c804d34ec7430ee29a70b21ab0235833`  
		Last Modified: Wed, 16 Dec 2026 03:59:59 GMT  
		Size: 135.0 MB (134971313 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e640f631b7344278d2d9acd074efb1145143a354809339cb7ee019fabbea3f3a`  
		Last Modified: Wed, 16 Dec 2026 03:59:55 GMT  
		Size: 29.4 KB (29357 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk21-jammy` - unknown; unknown

```console
$ docker pull gradle@sha256:1cb2721b38e3fe362296727d4197d91eb7644fe559b5aeba6c02440fccee3eb3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.3 MB (8299646 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9f702302c4801fb8232d68844ce4c33a26715da69ddc44c223a7ae500468f82d`

```dockerfile
```

-	Layers:
	-	`sha256:d9241cfbfd08c0385ea9bc8084dfb5e1a4461406dc823cd62bbc5e29db8f12ef`  
		Last Modified: Wed, 16 Dec 2026 03:59:56 GMT  
		Size: 8.3 MB (8273491 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7012430164d0af38cb687ee40ab6f6afe76f814ee6ecc34a613bf56267d4beeb`  
		Last Modified: Wed, 16 Dec 2026 03:59:55 GMT  
		Size: 26.2 KB (26155 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:9-jdk21-jammy` - linux; ppc64le

```console
$ docker pull gradle@sha256:768565b2096434bab8d73d32f688e19e4f7f95328d77be474a316432eb8f7d54
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **407.2 MB (407237537 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a736cdabe90e146abb1f3958c60fb82e11304b5b526abbeb9d9cf1ace97ab6f8`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`
-	Default Command: `["gradle"]`

```dockerfile
# Mon, 14 Dec 2026 20:15:39 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:15:39 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:15:39 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:15:43 GMT
ADD file:87562c41e387d4c355f17dfe8b0ac1ddb9b377157df8e07aec931860a6295db8 in / 
# Mon, 14 Dec 2026 20:15:43 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 04:07:33 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 16 Dec 2026 04:07:33 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 04:07:33 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Wed, 16 Dec 2026 04:07:33 GMT
RUN set -eux;     apt-get update;     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends         curl         wget         gnupg         fontconfig         ca-certificates p11-kit         binutils         tzdata         locales     ;     echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen;     locale-gen en_US.UTF-8;     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 04:07:33 GMT
ENV JAVA_VERSION=jdk-21.0.13.1+2
# Wed, 16 Dec 2026 04:10:46 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64)          ESUM='bb8a93f9ae6e7a693b2b721e85dbeff26ae1a77447985a8d7afcdd9c7cf6222e';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_x64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        arm64)          ESUM='8c72816a6b308842d5ed1f13e5826b69c567da4784f7238d7e800efa71fe54b1';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_aarch64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        ppc64el)          ESUM='4d3d75690785cf593002446005427bb3c61de163f2469343572cdcb0d258ed62';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_ppc64le_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        s390x)          ESUM='cb4cc8f52538c9a0e2bccdab5ea5e7cb1b14c1731e752f1f764ccc376fcb2225';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_s390x_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip;     find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf;     ldconfig;     java -Xshare:dump; # buildkit
# Wed, 16 Dec 2026 04:10:49 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Wed, 16 Dec 2026 04:10:50 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Wed, 16 Dec 2026 04:10:50 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Wed, 16 Dec 2026 04:10:50 GMT
CMD ["jshell"]
# Wed, 16 Dec 2026 07:29:20 GMT
CMD ["gradle"]
# Wed, 16 Dec 2026 07:29:20 GMT
ENV GRADLE_HOME=/opt/gradle
# Wed, 16 Dec 2026 07:29:20 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Wed, 16 Dec 2026 07:29:20 GMT
VOLUME [/home/gradle/.gradle]
# Wed, 16 Dec 2026 07:29:20 GMT
WORKDIR /home/gradle
# Wed, 16 Dec 2026 07:29:59 GMT
RUN set -o errexit -o nounset     && apt-get update     && apt-get install --yes --no-install-recommends         make         curl         wget         tar                 unzip                 brz         git         git-lfs         mercurial         openssh-client         subversion     && rm --recursive --force /var/lib/apt/lists/*         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which brz     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Wed, 16 Dec 2026 07:29:59 GMT
ENV GRADLE_VERSION=9.9.4
# Wed, 16 Dec 2026 07:29:59 GMT
ARG GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
# Wed, 16 Dec 2026 07:30:03 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Wed, 16 Dec 2026 07:30:03 GMT
USER gradle
# Wed, 16 Dec 2026 07:30:05 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Wed, 16 Dec 2026 07:30:05 GMT
USER root
```

-	Layers:
	-	`sha256:d77e526f27167d6b060b29323c6428cc8d64c206d5b9b1c9b84be8492cc8c3f8`  
		Last Modified: Mon, 14 Dec 2026 21:35:52 GMT  
		Size: 34.8 MB (34830993 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9efd4c4237945c2dffec028226f215338e6148ef35005806a8588c9bea2a41e1`  
		Last Modified: Wed, 16 Dec 2026 04:09:06 GMT  
		Size: 22.5 MB (22545257 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3140ba3e0f71ae71974bcdd34a44e6531ccf6406ccc3f954359d8a0c51f4e0af`  
		Last Modified: Wed, 16 Dec 2026 04:12:04 GMT  
		Size: 157.6 MB (157607287 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:13abde167f46b58539265ff65e8dac44d0e5530c5e6db78184ad8cfbd227f23e`  
		Last Modified: Wed, 16 Dec 2026 04:12:00 GMT  
		Size: 159.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b11106b27fe0f421378031d267e296f5c4ecc6af30319cb4030ad483561ea6fe`  
		Last Modified: Wed, 16 Dec 2026 04:12:00 GMT  
		Size: 2.5 KB (2464 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0ea254956c7f92575e3c72d96dcbbe22957569b57157fc358cd6d27363adacc4`  
		Last Modified: Wed, 16 Dec 2026 07:31:27 GMT  
		Size: 4.3 KB (4304 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5bc86afc38ccdc0f4be737cc4bc0a879ac5b1f607dab98ddccd7dc4fdacbec59`  
		Last Modified: Wed, 16 Dec 2026 07:31:30 GMT  
		Size: 57.3 MB (57275350 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:734f356deeb1f8e0ee6e3850340477d469f42d7120b1276983a4b1b77b5a4c97`  
		Last Modified: Wed, 16 Dec 2026 07:31:32 GMT  
		Size: 135.0 MB (134971316 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:229e983b8abb1bfab9bd9292c7f5514479f496ccc0307c3810fc3e24768f1ceb`  
		Last Modified: Wed, 16 Dec 2026 07:31:28 GMT  
		Size: 375.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk21-jammy` - unknown; unknown

```console
$ docker pull gradle@sha256:889ddcbabdeb6a7ef7503cedc2036af0c39d89571aac54a5398db5829a0dea61
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.2 MB (8227426 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:657add2b889482c53999b4b911d7294ee8016e9cd373d449dca5a5c866c5bb24`

```dockerfile
```

-	Layers:
	-	`sha256:42597332bb27214e61478c29d0af7b72867f3cffa0dffca0711bd4dcf6c16db9`  
		Last Modified: Wed, 16 Dec 2026 07:31:28 GMT  
		Size: 8.2 MB (8201420 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4f35ad5e4f16e64cf22e5e18c974216164288af5b918a7f5ec7ef68d1d187821`  
		Last Modified: Wed, 16 Dec 2026 07:31:27 GMT  
		Size: 26.0 KB (26006 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:9-jdk21-jammy` - linux; s390x

```console
$ docker pull gradle@sha256:c7bb40da54a93d375756e84c31960c8085262e08f089903cbfad554513d20b0f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **383.5 MB (383520213 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:993627b52bc008e1a6d9f8896de6f746d97639ae1d88cc80b87d8b194b4fb237`
-	Entrypoint: `["\/__cacert_entrypoint.sh"]`
-	Default Command: `["gradle"]`

```dockerfile
# Mon, 14 Dec 2026 20:14:48 GMT
ARG RELEASE
# Mon, 14 Dec 2026 20:14:48 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 20:14:48 GMT
LABEL org.opencontainers.image.version=22.04
# Mon, 14 Dec 2026 20:14:49 GMT
ADD file:30824c4c48e357fcf148e8ee0fe3cf5cf087fee59fee3fc774223970266785b5 in / 
# Mon, 14 Dec 2026 20:14:49 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 04:03:50 GMT
ENV JAVA_HOME=/opt/java/openjdk
# Wed, 16 Dec 2026 04:03:50 GMT
ENV PATH=/opt/java/openjdk/bin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Wed, 16 Dec 2026 04:03:50 GMT
ENV LANG=en_US.UTF-8 LANGUAGE=en_US:en LC_ALL=en_US.UTF-8
# Wed, 16 Dec 2026 04:03:50 GMT
RUN set -eux;     apt-get update;     DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends         curl         wget         gnupg         fontconfig         ca-certificates p11-kit         binutils         tzdata         locales     ;     echo "en_US.UTF-8 UTF-8" >> /etc/locale.gen;     locale-gen en_US.UTF-8;     rm -rf /var/lib/apt/lists/* # buildkit
# Wed, 16 Dec 2026 04:03:50 GMT
ENV JAVA_VERSION=jdk-21.0.13.1+2
# Wed, 16 Dec 2026 04:04:02 GMT
RUN set -eux;     ARCH="$(dpkg --print-architecture)";     case "${ARCH}" in        amd64)          ESUM='bb8a93f9ae6e7a693b2b721e85dbeff26ae1a77447985a8d7afcdd9c7cf6222e';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_x64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        arm64)          ESUM='8c72816a6b308842d5ed1f13e5826b69c567da4784f7238d7e800efa71fe54b1';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_aarch64_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        ppc64el)          ESUM='4d3d75690785cf593002446005427bb3c61de163f2469343572cdcb0d258ed62';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_ppc64le_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        s390x)          ESUM='cb4cc8f52538c9a0e2bccdab5ea5e7cb1b14c1731e752f1f764ccc376fcb2225';          BINARY_URL='https://github.com/adoptium/temurin21-binaries/releases/download/jdk-21.0.13.1%2B2/OpenJDK21U-jdk_s390x_linux_hotspot_21.0.13.1_2.tar.gz';          ;;        *)          echo "Unsupported arch: ${ARCH}";          exit 1;          ;;     esac;     wget --progress=dot:giga -O /tmp/openjdk.tar.gz ${BINARY_URL};     wget --progress=dot:giga -O /tmp/openjdk.tar.gz.sig ${BINARY_URL}.sig;     export GNUPGHOME="$(mktemp -d)";     gpg --batch --keyserver keyserver.ubuntu.com --recv-keys 3B04D753C9050D9A5D343F39843C48A565F8F04B;     gpg --batch --verify /tmp/openjdk.tar.gz.sig /tmp/openjdk.tar.gz;     rm -rf "${GNUPGHOME}" /tmp/openjdk.tar.gz.sig;     echo "${ESUM} */tmp/openjdk.tar.gz" | sha256sum -c -;     mkdir -p "$JAVA_HOME";     tar --extract         --file /tmp/openjdk.tar.gz         --directory "$JAVA_HOME"         --strip-components 1         --no-same-owner     ;     rm -f /tmp/openjdk.tar.gz ${JAVA_HOME}/lib/src.zip;     find "$JAVA_HOME/lib" -name '*.so' -exec dirname '{}' ';' | sort -u > /etc/ld.so.conf.d/docker-openjdk.conf;     ldconfig;     java -Xshare:dump; # buildkit
# Wed, 16 Dec 2026 04:04:03 GMT
RUN set -eux;     echo "Verifying install ...";     fileEncoding="$(echo 'System.out.println(System.getProperty("file.encoding"))' | jshell -s -)"; [ "$fileEncoding" = 'UTF-8' ]; rm -rf ~/.java;     echo "javac --version"; javac --version;     echo "java --version"; java --version;     echo "Complete." # buildkit
# Wed, 16 Dec 2026 04:04:03 GMT
COPY --chmod=755 entrypoint.sh /__cacert_entrypoint.sh # buildkit
# Wed, 16 Dec 2026 04:04:03 GMT
ENTRYPOINT ["/__cacert_entrypoint.sh"]
# Wed, 16 Dec 2026 04:04:03 GMT
CMD ["jshell"]
# Wed, 16 Dec 2026 05:28:34 GMT
CMD ["gradle"]
# Wed, 16 Dec 2026 05:28:34 GMT
ENV GRADLE_HOME=/opt/gradle
# Wed, 16 Dec 2026 05:28:34 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Wed, 16 Dec 2026 05:28:34 GMT
VOLUME [/home/gradle/.gradle]
# Wed, 16 Dec 2026 05:28:34 GMT
WORKDIR /home/gradle
# Wed, 16 Dec 2026 05:28:57 GMT
RUN set -o errexit -o nounset     && apt-get update     && apt-get install --yes --no-install-recommends         make         curl         wget         tar                 unzip                 brz         git         git-lfs         mercurial         openssh-client         subversion     && rm --recursive --force /var/lib/apt/lists/*         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which brz     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Wed, 16 Dec 2026 05:28:57 GMT
ENV GRADLE_VERSION=9.9.4
# Wed, 16 Dec 2026 05:28:57 GMT
ARG GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
# Wed, 16 Dec 2026 05:29:04 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Wed, 16 Dec 2026 05:29:04 GMT
USER gradle
# Wed, 16 Dec 2026 05:29:04 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Wed, 16 Dec 2026 05:29:04 GMT
USER root
```

-	Layers:
	-	`sha256:baf3956426b583406249fa33cb11a6b6f45d2739c7afe9bd83a5e028ed571c81`  
		Last Modified: Mon, 14 Dec 2026 21:36:04 GMT  
		Size: 28.3 MB (28347483 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cd158d281bce538059c8522e216791f4e49a424054a6173ce12fe740784909b0`  
		Last Modified: Wed, 16 Dec 2026 04:04:57 GMT  
		Size: 20.4 MB (20392410 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:799007c10b872b5187690e1758aa48e3cb708d6300d9e5b1c2001cf82bd14928`  
		Last Modified: Wed, 16 Dec 2026 04:04:59 GMT  
		Size: 146.9 MB (146920284 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:781ffacfb861955a3ca07083d12bcdcae770a63179fcd017032d0a1655f73ffa`  
		Last Modified: Wed, 16 Dec 2026 04:04:56 GMT  
		Size: 158.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3be45a3d563908d9f24acaf777b650df09e0a4c227a538506dd862d69d073ef9`  
		Last Modified: Wed, 16 Dec 2026 04:04:56 GMT  
		Size: 2.5 KB (2465 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6d0f2e7efb713eddb7d0785e2d6dec1a7d82dcc291fe49bbb122af39b51c5dd3`  
		Last Modified: Wed, 16 Dec 2026 05:29:55 GMT  
		Size: 4.3 KB (4310 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:de170f007d6387538952ba5bb102e4577ae562d6c7aba521b0ec2c950509cf9e`  
		Last Modified: Wed, 16 Dec 2026 05:29:57 GMT  
		Size: 52.9 MB (52881386 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dced6751bcbd7c91244c6603d39bf3a4c766bfcc3671385c03936bbbff87bb2a`  
		Last Modified: Wed, 16 Dec 2026 05:29:58 GMT  
		Size: 135.0 MB (134971317 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:456fe095f69e2c4cbd5096602b05b1133dc3d0dc922538a170e9b224c61e0d62`  
		Last Modified: Wed, 16 Dec 2026 05:29:55 GMT  
		Size: 368.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk21-jammy` - unknown; unknown

```console
$ docker pull gradle@sha256:22b742223917a2b67ab56af19efb5c1ac88ca05255091b332e8457778a67e0b7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **8.1 MB (8120110 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:838db4c3cf327527066c62b520255f8eb659767f74a469ffaa61c842d5818004`

```dockerfile
```

-	Layers:
	-	`sha256:1cdc572d350c44a7797cda45fb9ab3d24434940fa5d7e57431b53c51e9e22c2d`  
		Last Modified: Wed, 16 Dec 2026 05:29:55 GMT  
		Size: 8.1 MB (8094202 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2abc80e44a222ce49193a1e906b2f59b24378c3cdb078c02f115e299f06a70e9`  
		Last Modified: Wed, 16 Dec 2026 05:29:55 GMT  
		Size: 25.9 KB (25908 bytes)  
		MIME: application/vnd.in-toto+json
