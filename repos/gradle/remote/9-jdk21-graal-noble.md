## `gradle:9-jdk21-graal-noble`

```console
$ docker pull gradle@sha256:8550755ebca1d88d061423ebb52fb4aa1cd8f5b1185b53e086d8cad7e0bd4033
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `gradle:9-jdk21-graal-noble` - linux; amd64

```console
$ docker pull gradle@sha256:cff7b51628de8915419920c4e6c60bd77d3fbc0439f4dd99dfcda4aa7574482d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **639.8 MB (639774072 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f36d67fcf316de8386de1f79ba0b8f6b175e41194413b3f6c7786cff9eb15b73`
-	Default Command: `["gradle"]`

```dockerfile
# Mon, 23 Nov 2026 10:52:26 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:52:26 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:52:26 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:52:29 GMT
ADD file:99999b0090aa60eb32b002ac67315dd17be1a25f6e9314695ee8096a19cd8146 in / 
# Mon, 23 Nov 2026 10:52:29 GMT
CMD ["/bin/bash"]
# Thu, 10 Dec 2026 19:21:44 GMT
CMD ["gradle"]
# Thu, 10 Dec 2026 19:21:44 GMT
ENV GRADLE_HOME=/opt/gradle
# Thu, 10 Dec 2026 19:21:44 GMT
RUN set -o errexit -o nounset     && echo "Renaming ubuntu user and group to gradle"     && groupmod --new-name gradle ubuntu     && mkdir /home/gradle     && usermod --login gradle --home /home/gradle --groups gradle ubuntu     && chown gradle /home/gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Thu, 10 Dec 2026 19:21:44 GMT
VOLUME [/home/gradle/.gradle]
# Thu, 10 Dec 2026 19:21:44 GMT
WORKDIR /home/gradle
# Thu, 10 Dec 2026 19:22:13 GMT
RUN set -o errexit -o nounset     && export DEBIAN_FRONTEND=noninteractive     && apt-get update     && apt-get install --yes --no-install-recommends         make         curl         wget         tar                 binutils         ca-certificates         fontconfig         locales         p11-kit         tzdata         unzip                 gcc         libc-dev         libz-dev         zlib1g-dev                 brz         git         git-lfs         mercurial         openssh-client         subversion     && rm --recursive --force /var/lib/apt/lists/*         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which brz     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Thu, 10 Dec 2026 19:22:13 GMT
ENV JAVA_HOME=/opt/java/graalvm
# Thu, 10 Dec 2026 19:22:13 GMT
ENV JAVA_VERSION=21.0.13.1+6
# Thu, 10 Dec 2026 19:22:25 GMT
RUN set -o errexit -o nounset     && mkdir /opt/java         && echo "Downloading Liberica NIK"     && LIBERICA_NIK_AMD64_DOWNLOAD_SHA256=a7fbd4c852ef16c870b586660871badea8bd213941ab6c50ced344c181644820     && LIBERICA_NIK_AARCH64_DOWNLOAD_SHA256=60e8a75e2298ebd0b9580b026387a3071ef5d7a0ca786ec3480c29f9ce19069c     && ARCHITECTURE=$(dpkg --print-architecture)     && if [ "${ARCHITECTURE}" = "amd64" ]; then LIBERICA_NIK_ARCHITECTURE=amd64; fi     && if [ "${ARCHITECTURE}" = "arm64" ]; then LIBERICA_NIK_ARCHITECTURE=aarch64; fi     && LIBERICA_NIK_RELEASE_TAG=23.1.13.1+1-21.0.13.1+6     && LIBERICA_NIK_VERSION=23.1.13.1+1     && LIBERICA_NIK_PKG=https://github.com/bell-sw/LibericaNIK/releases/download/${LIBERICA_NIK_RELEASE_TAG}/bellsoft-liberica-vm-openjdk${JAVA_VERSION}-${LIBERICA_NIK_VERSION}-linux-${LIBERICA_NIK_ARCHITECTURE}.tar.gz     && wget --no-verbose --output-document=liberica-nik.tar.gz "${LIBERICA_NIK_PKG}"         && echo "Checking Liberica NIK download hash"     && if [ "${ARCHITECTURE}" = "amd64" ]; then LIBERICA_NIK_DOWNLOAD_SHA256="${LIBERICA_NIK_AMD64_DOWNLOAD_SHA256}"; fi     && if [ "${ARCHITECTURE}" = "arm64" ]; then LIBERICA_NIK_DOWNLOAD_SHA256="${LIBERICA_NIK_AARCH64_DOWNLOAD_SHA256}"; fi     && echo "${LIBERICA_NIK_DOWNLOAD_SHA256} *liberica-nik.tar.gz" | sha256sum --check -         && echo "Installing Liberica NIK"     && mkdir "${JAVA_HOME}"     && tar --extract --gunzip --file liberica-nik.tar.gz --strip-components=1 --directory "${JAVA_HOME}"     && rm liberica-nik.tar.gz     && for bin in "$JAVA_HOME/bin/"*; do         base="$(basename "$bin")";         [ ! -e "/usr/bin/$base" ];         update-alternatives --install "/usr/bin/${base}" "${base}" "${bin}" 1;     done         && echo "Testing Liberica NIK installation"     && java --version     && javac --version     && native-image --version # buildkit
# Thu, 10 Dec 2026 19:22:25 GMT
ENV GRADLE_VERSION=9.9.4
# Thu, 10 Dec 2026 19:22:25 GMT
ARG GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
# Thu, 10 Dec 2026 19:22:28 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Thu, 10 Dec 2026 19:22:28 GMT
USER gradle
# Thu, 10 Dec 2026 19:22:28 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Thu, 10 Dec 2026 19:22:28 GMT
USER root
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ad90de3e696735b500ab42e1f3a4b10700522870c33fb00cb0e8ac94d24c079c`  
		Last Modified: Thu, 10 Dec 2026 19:23:04 GMT  
		Size: 1.3 KB (1284 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c8e5d87baa3e498da8f440c34f663920a34e464cbac8ca805ed1e340b743b023`  
		Last Modified: Thu, 10 Dec 2026 19:23:15 GMT  
		Size: 157.2 MB (157152574 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8c20064fba02daa893b48235fd4298cdb4e31c0cd4afcc3c1a89e31eb285884d`  
		Last Modified: Thu, 10 Dec 2026 19:23:19 GMT  
		Size: 317.8 MB (317829455 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c3e3432560d94b61b7b550d82f9eb7ee8fe88d264abfc4d72426c95fa088b780`  
		Last Modified: Thu, 10 Dec 2026 19:23:14 GMT  
		Size: 135.0 MB (134971296 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:22cf99fd6753ccfab519a1ab24a3e1e76050bf77b8cb563e7a4db3ad691022d9`  
		Last Modified: Thu, 10 Dec 2026 19:23:05 GMT  
		Size: 25.6 KB (25610 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk21-graal-noble` - unknown; unknown

```console
$ docker pull gradle@sha256:7de66921864b6f05cbd87c0a6c7dcb82cac5548a0aff55842e166ebd1a731b10
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **9.1 MB (9073873 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:76d6649f6418c8ba89a4611c056a6f51f7246ef97eba5821ec3c2ab5bc1e4f48`

```dockerfile
```

-	Layers:
	-	`sha256:1056226bcb3b7a519ba50887a293dba974e4d8dd321bcc2f3cdfb2ede09b2358`  
		Last Modified: Thu, 10 Dec 2026 19:23:04 GMT  
		Size: 9.0 MB (9045440 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:85bb203293a14e56336684756fced4aff7247e288b252d557b347ec7ec059683`  
		Last Modified: Thu, 10 Dec 2026 19:23:04 GMT  
		Size: 28.4 KB (28433 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:9-jdk21-graal-noble` - linux; arm64 variant v8

```console
$ docker pull gradle@sha256:85826a0018abd6061aa57955dfab6cb82a0823df8ecea984e9402001c644d88f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **619.6 MB (619555074 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:76c9cea2de45d221d4b12651e89a8f3d2a0b043d3ff6a20be6367372619d7c89`
-	Default Command: `["gradle"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:59 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:59 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:29:02 GMT
ADD file:4083c8fc46a7ac99a1dbd21c49b0aac6cbb5f4b22a18d9ea2e5006913a76784d in / 
# Mon, 14 Dec 2026 21:29:02 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:36:36 GMT
CMD ["gradle"]
# Wed, 16 Dec 2026 02:36:36 GMT
ENV GRADLE_HOME=/opt/gradle
# Wed, 16 Dec 2026 02:36:36 GMT
RUN set -o errexit -o nounset     && echo "Renaming ubuntu user and group to gradle"     && groupmod --new-name gradle ubuntu     && mkdir /home/gradle     && usermod --login gradle --home /home/gradle --groups gradle ubuntu     && chown gradle /home/gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Wed, 16 Dec 2026 02:36:36 GMT
VOLUME [/home/gradle/.gradle]
# Wed, 16 Dec 2026 02:36:36 GMT
WORKDIR /home/gradle
# Wed, 16 Dec 2026 02:37:07 GMT
RUN set -o errexit -o nounset     && export DEBIAN_FRONTEND=noninteractive     && apt-get update     && apt-get install --yes --no-install-recommends         make         curl         wget         tar                 binutils         ca-certificates         fontconfig         locales         p11-kit         tzdata         unzip                 gcc         libc-dev         libz-dev         zlib1g-dev                 brz         git         git-lfs         mercurial         openssh-client         subversion     && rm --recursive --force /var/lib/apt/lists/*         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which brz     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Wed, 16 Dec 2026 02:37:07 GMT
ENV JAVA_HOME=/opt/java/graalvm
# Wed, 16 Dec 2026 02:37:07 GMT
ENV JAVA_VERSION=21.0.13.1+6
# Wed, 16 Dec 2026 02:37:25 GMT
RUN set -o errexit -o nounset     && mkdir /opt/java         && echo "Downloading Liberica NIK"     && LIBERICA_NIK_AMD64_DOWNLOAD_SHA256=a7fbd4c852ef16c870b586660871badea8bd213941ab6c50ced344c181644820     && LIBERICA_NIK_AARCH64_DOWNLOAD_SHA256=60e8a75e2298ebd0b9580b026387a3071ef5d7a0ca786ec3480c29f9ce19069c     && ARCHITECTURE=$(dpkg --print-architecture)     && if [ "${ARCHITECTURE}" = "amd64" ]; then LIBERICA_NIK_ARCHITECTURE=amd64; fi     && if [ "${ARCHITECTURE}" = "arm64" ]; then LIBERICA_NIK_ARCHITECTURE=aarch64; fi     && LIBERICA_NIK_RELEASE_TAG=23.1.13.1+1-21.0.13.1+6     && LIBERICA_NIK_VERSION=23.1.13.1+1     && LIBERICA_NIK_PKG=https://github.com/bell-sw/LibericaNIK/releases/download/${LIBERICA_NIK_RELEASE_TAG}/bellsoft-liberica-vm-openjdk${JAVA_VERSION}-${LIBERICA_NIK_VERSION}-linux-${LIBERICA_NIK_ARCHITECTURE}.tar.gz     && wget --no-verbose --output-document=liberica-nik.tar.gz "${LIBERICA_NIK_PKG}"         && echo "Checking Liberica NIK download hash"     && if [ "${ARCHITECTURE}" = "amd64" ]; then LIBERICA_NIK_DOWNLOAD_SHA256="${LIBERICA_NIK_AMD64_DOWNLOAD_SHA256}"; fi     && if [ "${ARCHITECTURE}" = "arm64" ]; then LIBERICA_NIK_DOWNLOAD_SHA256="${LIBERICA_NIK_AARCH64_DOWNLOAD_SHA256}"; fi     && echo "${LIBERICA_NIK_DOWNLOAD_SHA256} *liberica-nik.tar.gz" | sha256sum --check -         && echo "Installing Liberica NIK"     && mkdir "${JAVA_HOME}"     && tar --extract --gunzip --file liberica-nik.tar.gz --strip-components=1 --directory "${JAVA_HOME}"     && rm liberica-nik.tar.gz     && for bin in "$JAVA_HOME/bin/"*; do         base="$(basename "$bin")";         [ ! -e "/usr/bin/$base" ];         update-alternatives --install "/usr/bin/${base}" "${base}" "${bin}" 1;     done         && echo "Testing Liberica NIK installation"     && java --version     && javac --version     && native-image --version # buildkit
# Wed, 16 Dec 2026 02:37:25 GMT
ENV GRADLE_VERSION=9.9.4
# Wed, 16 Dec 2026 02:37:25 GMT
ARG GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
# Wed, 16 Dec 2026 02:37:27 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Wed, 16 Dec 2026 02:37:27 GMT
USER gradle
# Wed, 16 Dec 2026 02:37:28 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Wed, 16 Dec 2026 02:37:28 GMT
USER root
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:54e81cbb9a0e0178bf7a11da9ace5351f51bbb60199185bae6b0bc0e0627202f`  
		Last Modified: Wed, 16 Dec 2026 02:38:39 GMT  
		Size: 1.3 KB (1296 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5eedf1974c7c447f041e9e38d0c8c037d95a386a5e8a8917ccf13d789a1caf57`  
		Last Modified: Wed, 16 Dec 2026 02:38:47 GMT  
		Size: 143.5 MB (143480830 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ff09c06d0545489c1988c639adb9ee2926b06823320d5e89623112ce23d85777`  
		Last Modified: Wed, 16 Dec 2026 02:38:51 GMT  
		Size: 312.1 MB (312104549 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d5405d33799758ae9190ba6be5798813d15e90e5126dd44199d88103ddb5f1f1`  
		Last Modified: Wed, 16 Dec 2026 02:38:47 GMT  
		Size: 135.0 MB (134971315 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:691d8cfdae8b38d23516267575813e76bef00d928a00a76e3d6ad74a91337ea7`  
		Last Modified: Wed, 16 Dec 2026 02:38:41 GMT  
		Size: 29.3 KB (29336 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk21-graal-noble` - unknown; unknown

```console
$ docker pull gradle@sha256:940b2f650e52a34c77f778cc7b3f2ad926d93e224f4789061346d6aa053d86a2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **9.4 MB (9408636 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:db1043b8afc6212a7a6db5e7a5d93fe54db11e9ec4bdba06932f6475e3b09020`

```dockerfile
```

-	Layers:
	-	`sha256:32b3a424d9a4929a30efe51db6f94fd31c5afbdd6ac6f6281b174ad5622440df`  
		Last Modified: Wed, 16 Dec 2026 02:38:40 GMT  
		Size: 9.4 MB (9380038 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:14a143aa9345d6d9c9f5ff636be91f079771264ddbe6e943c09eb5cb652c1e72`  
		Last Modified: Wed, 16 Dec 2026 02:38:39 GMT  
		Size: 28.6 KB (28598 bytes)  
		MIME: application/vnd.in-toto+json
