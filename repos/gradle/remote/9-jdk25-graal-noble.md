## `gradle:9-jdk25-graal-noble`

```console
$ docker pull gradle@sha256:8eecef542855b03d1cfee8192fd60a73c65ed6de7f97bd423aae84421b9a53df
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `gradle:9-jdk25-graal-noble` - linux; amd64

```console
$ docker pull gradle@sha256:e18a94454c2e15569d64fa10b6c8e60b2852c86879f0fd56a0df8627cb418b0c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **664.3 MB (664291187 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ad320f3dc41b7016c9d72dfe15c8faea94270f81c57a459ab40f52efbe57f9dc`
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
# Wed, 02 Dec 2026 05:10:32 GMT
CMD ["gradle"]
# Wed, 02 Dec 2026 05:10:32 GMT
ENV GRADLE_HOME=/opt/gradle
# Wed, 02 Dec 2026 05:10:32 GMT
RUN set -o errexit -o nounset     && echo "Renaming ubuntu user and group to gradle"     && groupmod --new-name gradle ubuntu     && mkdir /home/gradle     && usermod --login gradle --home /home/gradle --groups gradle ubuntu     && chown gradle /home/gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Wed, 02 Dec 2026 05:10:32 GMT
VOLUME [/home/gradle/.gradle]
# Wed, 02 Dec 2026 05:10:32 GMT
WORKDIR /home/gradle
# Wed, 02 Dec 2026 05:10:59 GMT
RUN set -o errexit -o nounset     && export DEBIAN_FRONTEND=noninteractive     && apt-get update     && apt-get install --yes --no-install-recommends         make         curl         wget         tar                 binutils         ca-certificates         fontconfig         locales         p11-kit         tzdata         unzip                 gcc         libc-dev         libz-dev         zlib1g-dev                 brz         git         git-lfs         mercurial         openssh-client         subversion     && rm --recursive --force /var/lib/apt/lists/*         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which brz     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Wed, 02 Dec 2026 05:10:59 GMT
ENV JAVA_HOME=/opt/java/graalvm
# Wed, 02 Dec 2026 05:10:59 GMT
ENV JAVA_VERSION=25.0.5.1+6
# Wed, 02 Dec 2026 05:11:13 GMT
RUN set -o errexit -o nounset     && mkdir /opt/java         && echo "Downloading Liberica NIK"     && LIBERICA_NIK_AMD64_DOWNLOAD_SHA256=c1a45472d2b05c0a543e63f0ea60c77bbcd52ff81cb9187f9a315ed42a3b526a     && LIBERICA_NIK_AARCH64_DOWNLOAD_SHA256=069305cde4bbf40b56cf7e4eeebbf33d58cab07fc4ea0e0ffdf83baf4aac532f     && ARCHITECTURE=$(dpkg --print-architecture)     && if [ "${ARCHITECTURE}" = "amd64" ]; then LIBERICA_NIK_ARCHITECTURE=amd64; fi     && if [ "${ARCHITECTURE}" = "arm64" ]; then LIBERICA_NIK_ARCHITECTURE=aarch64; fi     && LIBERICA_NIK_RELEASE_TAG=25.0.5.1+1-25.0.5.1+6     && LIBERICA_NIK_VERSION=25.0.5.1+1     && LIBERICA_NIK_PKG=https://github.com/bell-sw/LibericaNIK/releases/download/${LIBERICA_NIK_RELEASE_TAG}/bellsoft-liberica-vm-openjdk${JAVA_VERSION}-${LIBERICA_NIK_VERSION}-linux-${LIBERICA_NIK_ARCHITECTURE}.tar.gz     && wget --no-verbose --output-document=liberica-nik.tar.gz "${LIBERICA_NIK_PKG}"         && echo "Checking Liberica NIK download hash"     && if [ "${ARCHITECTURE}" = "amd64" ]; then LIBERICA_NIK_DOWNLOAD_SHA256="${LIBERICA_NIK_AMD64_DOWNLOAD_SHA256}"; fi     && if [ "${ARCHITECTURE}" = "arm64" ]; then LIBERICA_NIK_DOWNLOAD_SHA256="${LIBERICA_NIK_AARCH64_DOWNLOAD_SHA256}"; fi     && echo "${LIBERICA_NIK_DOWNLOAD_SHA256} *liberica-nik.tar.gz" | sha256sum --check -         && echo "Installing Liberica NIK"     && mkdir "${JAVA_HOME}"     && tar --extract --gunzip --file liberica-nik.tar.gz --strip-components=1 --directory "${JAVA_HOME}"     && rm liberica-nik.tar.gz     && for bin in "$JAVA_HOME/bin/"*; do         base="$(basename "$bin")";         [ ! -e "/usr/bin/$base" ];         update-alternatives --install "/usr/bin/${base}" "${base}" "${bin}" 1;     done         && echo "Testing Liberica NIK installation"     && java --version     && javac --version     && native-image --version # buildkit
# Wed, 02 Dec 2026 05:11:13 GMT
ENV GRADLE_VERSION=9.9.3
# Wed, 02 Dec 2026 05:11:13 GMT
ARG GRADLE_DOWNLOAD_SHA256=4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
# Wed, 02 Dec 2026 05:11:16 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Wed, 02 Dec 2026 05:11:16 GMT
USER gradle
# Wed, 02 Dec 2026 05:11:17 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Wed, 02 Dec 2026 05:11:17 GMT
USER root
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:35b1b3c6bd90e5693402fbfa8c4b3ac849e857d7ba1e6ecb6706043db69eda48`  
		Last Modified: Wed, 02 Dec 2026 05:11:56 GMT  
		Size: 1.3 KB (1286 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:85f42098c009fab1ca832366860e843d0b82cada1619ab1fdad33763be2c099f`  
		Last Modified: Wed, 02 Dec 2026 05:12:04 GMT  
		Size: 150.9 MB (150863634 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fa2563369e85290a8d25d46d2ea5fed55db3582174bfb803a1d1c768927ef902`  
		Last Modified: Wed, 02 Dec 2026 05:12:07 GMT  
		Size: 348.7 MB (348736165 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:76f79ad7e281ca07f6014d954a9fb86f49a7bcbcd22d28fe04551d88646da4eb`  
		Last Modified: Wed, 02 Dec 2026 05:12:04 GMT  
		Size: 134.9 MB (134870638 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:659744e220569e83aea78c2b82109bc50357a3fdc5005558970dc8fc63f095e2`  
		Last Modified: Wed, 02 Dec 2026 05:11:57 GMT  
		Size: 25.6 KB (25611 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk25-graal-noble` - unknown; unknown

```console
$ docker pull gradle@sha256:ecb4bd3d94cf19592dc3b89486e4525669fbc7e1d9fbea11125d0e7000b3d57e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **9.1 MB (9072324 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0471fb40e97a45c24687db7596f7c4bbe31b977f9b97735b4a9ba39861d33b7c`

```dockerfile
```

-	Layers:
	-	`sha256:7be2ab826095e15e0aad830f814c43e34417d9d4b06b0f20e3ceafd63db3e9c7`  
		Last Modified: Wed, 02 Dec 2026 05:11:56 GMT  
		Size: 9.0 MB (9041356 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:583268675bc989e9585339bc5bdb4452883379a2533d4b765df2011021129274`  
		Last Modified: Wed, 02 Dec 2026 05:11:56 GMT  
		Size: 31.0 KB (30968 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:9-jdk25-graal-noble` - linux; arm64 variant v8

```console
$ docker pull gradle@sha256:e2a833a00435dc1b23c19e8c4963be9acb8c47b4e8d4f03566f3b8a571d76e41
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **655.7 MB (655680492 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1840dd8b3384db4099117c9ffcc0a5a03cbb63396aa42599af3d7a42a449e136`
-	Default Command: `["gradle"]`

```dockerfile
# Mon, 23 Nov 2026 10:53:45 GMT
ARG RELEASE
# Mon, 23 Nov 2026 10:53:45 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 23 Nov 2026 10:53:45 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 23 Nov 2026 10:53:48 GMT
ADD file:5d9d432b7493eecc31fc5397e52d363328aa43879d40a60f39926d69b387e98a in / 
# Mon, 23 Nov 2026 10:53:48 GMT
CMD ["/bin/bash"]
# Wed, 02 Dec 2026 05:10:20 GMT
CMD ["gradle"]
# Wed, 02 Dec 2026 05:10:20 GMT
ENV GRADLE_HOME=/opt/gradle
# Wed, 02 Dec 2026 05:10:20 GMT
RUN set -o errexit -o nounset     && echo "Renaming ubuntu user and group to gradle"     && groupmod --new-name gradle ubuntu     && mkdir /home/gradle     && usermod --login gradle --home /home/gradle --groups gradle ubuntu     && chown gradle /home/gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Wed, 02 Dec 2026 05:10:20 GMT
VOLUME [/home/gradle/.gradle]
# Wed, 02 Dec 2026 05:10:21 GMT
WORKDIR /home/gradle
# Wed, 02 Dec 2026 05:10:49 GMT
RUN set -o errexit -o nounset     && export DEBIAN_FRONTEND=noninteractive     && apt-get update     && apt-get install --yes --no-install-recommends         make         curl         wget         tar                 binutils         ca-certificates         fontconfig         locales         p11-kit         tzdata         unzip                 gcc         libc-dev         libz-dev         zlib1g-dev                 brz         git         git-lfs         mercurial         openssh-client         subversion     && rm --recursive --force /var/lib/apt/lists/*         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which brz     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Wed, 02 Dec 2026 05:10:49 GMT
ENV JAVA_HOME=/opt/java/graalvm
# Wed, 02 Dec 2026 05:10:49 GMT
ENV JAVA_VERSION=25.0.5.1+6
# Wed, 02 Dec 2026 05:11:12 GMT
RUN set -o errexit -o nounset     && mkdir /opt/java         && echo "Downloading Liberica NIK"     && LIBERICA_NIK_AMD64_DOWNLOAD_SHA256=c1a45472d2b05c0a543e63f0ea60c77bbcd52ff81cb9187f9a315ed42a3b526a     && LIBERICA_NIK_AARCH64_DOWNLOAD_SHA256=069305cde4bbf40b56cf7e4eeebbf33d58cab07fc4ea0e0ffdf83baf4aac532f     && ARCHITECTURE=$(dpkg --print-architecture)     && if [ "${ARCHITECTURE}" = "amd64" ]; then LIBERICA_NIK_ARCHITECTURE=amd64; fi     && if [ "${ARCHITECTURE}" = "arm64" ]; then LIBERICA_NIK_ARCHITECTURE=aarch64; fi     && LIBERICA_NIK_RELEASE_TAG=25.0.5.1+1-25.0.5.1+6     && LIBERICA_NIK_VERSION=25.0.5.1+1     && LIBERICA_NIK_PKG=https://github.com/bell-sw/LibericaNIK/releases/download/${LIBERICA_NIK_RELEASE_TAG}/bellsoft-liberica-vm-openjdk${JAVA_VERSION}-${LIBERICA_NIK_VERSION}-linux-${LIBERICA_NIK_ARCHITECTURE}.tar.gz     && wget --no-verbose --output-document=liberica-nik.tar.gz "${LIBERICA_NIK_PKG}"         && echo "Checking Liberica NIK download hash"     && if [ "${ARCHITECTURE}" = "amd64" ]; then LIBERICA_NIK_DOWNLOAD_SHA256="${LIBERICA_NIK_AMD64_DOWNLOAD_SHA256}"; fi     && if [ "${ARCHITECTURE}" = "arm64" ]; then LIBERICA_NIK_DOWNLOAD_SHA256="${LIBERICA_NIK_AARCH64_DOWNLOAD_SHA256}"; fi     && echo "${LIBERICA_NIK_DOWNLOAD_SHA256} *liberica-nik.tar.gz" | sha256sum --check -         && echo "Installing Liberica NIK"     && mkdir "${JAVA_HOME}"     && tar --extract --gunzip --file liberica-nik.tar.gz --strip-components=1 --directory "${JAVA_HOME}"     && rm liberica-nik.tar.gz     && for bin in "$JAVA_HOME/bin/"*; do         base="$(basename "$bin")";         [ ! -e "/usr/bin/$base" ];         update-alternatives --install "/usr/bin/${base}" "${base}" "${bin}" 1;     done         && echo "Testing Liberica NIK installation"     && java --version     && javac --version     && native-image --version # buildkit
# Wed, 02 Dec 2026 05:11:12 GMT
ENV GRADLE_VERSION=9.9.3
# Wed, 02 Dec 2026 05:11:12 GMT
ARG GRADLE_DOWNLOAD_SHA256=4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
# Wed, 02 Dec 2026 05:11:15 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Wed, 02 Dec 2026 05:11:15 GMT
USER gradle
# Wed, 02 Dec 2026 05:11:16 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Wed, 02 Dec 2026 05:11:16 GMT
USER root
```

-	Layers:
	-	`sha256:4cd80df08cb20bc30affe4e10c7bc9f4298d8c668c6f5bf56444a8caa3bfc0cc`  
		Last Modified: Mon, 23 Nov 2026 11:43:34 GMT  
		Size: 29.0 MB (28964379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c76e5fe56421a0fcc115596bb1071c8995acec554eb5a2c5cddd1f22043b2838`  
		Last Modified: Wed, 02 Dec 2026 05:11:56 GMT  
		Size: 1.3 KB (1284 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:077ec07bf00bb95b99a993b9844a84eb2596c274f7858b4a5cf88d48f1bb99c4`  
		Last Modified: Wed, 02 Dec 2026 05:12:03 GMT  
		Size: 145.8 MB (145812844 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6ae174b833507d77b89f429b1ce4422aa407e8f95ae99ab14f7c1716ff722a76`  
		Last Modified: Wed, 02 Dec 2026 05:12:09 GMT  
		Size: 346.0 MB (346001977 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3b4f0b152b520328bfde9205f688e979632b74f0ce281a2e2474976d356cac47`  
		Last Modified: Wed, 02 Dec 2026 05:12:03 GMT  
		Size: 134.9 MB (134870636 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a5064198b4446ff5343994e24387d98fe8c8f310e2f6ecaec4c19085927ffb22`  
		Last Modified: Wed, 02 Dec 2026 05:11:57 GMT  
		Size: 29.3 KB (29340 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk25-graal-noble` - unknown; unknown

```console
$ docker pull gradle@sha256:1778668762ca50a74c054361cad0d9e35149d3c6b60cf1e2c7497255c0c01fb6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **9.1 MB (9092746 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:86447b83ea7dd657b8a83b552da76f0fe64e04f213ff331041c32e2cbc70c0af`

```dockerfile
```

-	Layers:
	-	`sha256:e3609ae5d2114ee6951c8fa7485af6fddb85931f228f02eab007d8f00965777e`  
		Last Modified: Wed, 02 Dec 2026 05:11:57 GMT  
		Size: 9.1 MB (9061518 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:068fa46487f54996adcff96a4f44d0ed733e12672594b2e075f89fa5052d18de`  
		Last Modified: Wed, 02 Dec 2026 05:11:56 GMT  
		Size: 31.2 KB (31228 bytes)  
		MIME: application/vnd.in-toto+json
