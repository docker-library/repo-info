## `gradle:9-jdk17-graal-noble`

```console
$ docker pull gradle@sha256:fba031f076eddaa564e79252cfd60f09ce60ebd189f9c32e23aea03f4242ae85
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `gradle:9-jdk17-graal-noble` - linux; amd64

```console
$ docker pull gradle@sha256:4f046744bcd53eca0b1a3e1eea84d0b3aaedd577fa083403018e83e7aea73b79
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **615.6 MB (615646215 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:18a6114a36ccac5666ae5e182a55394034c80ca3eb6444c02d9a690eabce065c`
-	Default Command: `["gradle"]`

```dockerfile
# Mon, 14 Dec 2026 21:28:33 GMT
ARG RELEASE
# Mon, 14 Dec 2026 21:28:33 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Mon, 14 Dec 2026 21:28:33 GMT
LABEL org.opencontainers.image.version=24.04
# Mon, 14 Dec 2026 21:28:36 GMT
ADD file:386e8095830c34a79fdb0d6c794ef42edc41f22d265be423b66bf5f7812db703 in / 
# Mon, 14 Dec 2026 21:28:37 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 02:35:26 GMT
CMD ["gradle"]
# Wed, 16 Dec 2026 02:35:26 GMT
ENV GRADLE_HOME=/opt/gradle
# Wed, 16 Dec 2026 02:35:26 GMT
RUN set -o errexit -o nounset     && echo "Renaming ubuntu user and group to gradle"     && groupmod --new-name gradle ubuntu     && mkdir /home/gradle     && usermod --login gradle --home /home/gradle --groups gradle ubuntu     && chown gradle /home/gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Wed, 16 Dec 2026 02:35:26 GMT
VOLUME [/home/gradle/.gradle]
# Wed, 16 Dec 2026 02:35:26 GMT
WORKDIR /home/gradle
# Wed, 16 Dec 2026 02:35:57 GMT
RUN set -o errexit -o nounset     && export DEBIAN_FRONTEND=noninteractive     && apt-get update     && apt-get install --yes --no-install-recommends         make         curl         wget         tar                 binutils         ca-certificates         fontconfig         locales         p11-kit         tzdata         unzip                 gcc         libc-dev         libz-dev         zlib1g-dev                 brz         git         git-lfs         mercurial         openssh-client         subversion     && rm --recursive --force /var/lib/apt/lists/*         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which brz     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Wed, 16 Dec 2026 02:35:57 GMT
ENV JAVA_HOME=/opt/java/graalvm
# Wed, 16 Dec 2026 02:35:57 GMT
ENV JAVA_VERSION=17.0.21.1+6
# Wed, 16 Dec 2026 02:36:13 GMT
RUN set -o errexit -o nounset     && mkdir /opt/java         && echo "Downloading Liberica NIK"     && LIBERICA_NIK_AMD64_DOWNLOAD_SHA256=f7869177d988464665c75beb697fce7974f50ff7c64981b6f8fb2c44fcdd8eeb     && LIBERICA_NIK_AARCH64_DOWNLOAD_SHA256=1df799cc78ee30142cbaaedde353cd5f3a7649d49a7de843d2599ff64db7a00b     && ARCHITECTURE=$(dpkg --print-architecture)     && if [ "${ARCHITECTURE}" = "amd64" ]; then LIBERICA_NIK_ARCHITECTURE=amd64; fi     && if [ "${ARCHITECTURE}" = "arm64" ]; then LIBERICA_NIK_ARCHITECTURE=aarch64; fi     && LIBERICA_NIK_RELEASE_TAG=23.0.14.1+1-17.0.21.1+6     && LIBERICA_NIK_VERSION=23.0.14.1+1     && LIBERICA_NIK_PKG=https://github.com/bell-sw/LibericaNIK/releases/download/${LIBERICA_NIK_RELEASE_TAG}/bellsoft-liberica-vm-openjdk${JAVA_VERSION}-${LIBERICA_NIK_VERSION}-linux-${LIBERICA_NIK_ARCHITECTURE}.tar.gz     && wget --no-verbose --output-document=liberica-nik.tar.gz "${LIBERICA_NIK_PKG}"         && echo "Checking Liberica NIK download hash"     && if [ "${ARCHITECTURE}" = "amd64" ]; then LIBERICA_NIK_DOWNLOAD_SHA256="${LIBERICA_NIK_AMD64_DOWNLOAD_SHA256}"; fi     && if [ "${ARCHITECTURE}" = "arm64" ]; then LIBERICA_NIK_DOWNLOAD_SHA256="${LIBERICA_NIK_AARCH64_DOWNLOAD_SHA256}"; fi     && echo "${LIBERICA_NIK_DOWNLOAD_SHA256} *liberica-nik.tar.gz" | sha256sum --check -         && echo "Installing Liberica NIK"     && mkdir "${JAVA_HOME}"     && tar --extract --gunzip --file liberica-nik.tar.gz --strip-components=1 --directory "${JAVA_HOME}"     && rm liberica-nik.tar.gz     && for bin in "$JAVA_HOME/bin/"*; do         base="$(basename "$bin")";         [ ! -e "/usr/bin/$base" ];         update-alternatives --install "/usr/bin/${base}" "${base}" "${bin}" 1;     done         && echo "Testing Liberica NIK installation"     && java --version     && javac --version     && native-image --version # buildkit
# Wed, 16 Dec 2026 02:36:13 GMT
ENV GRADLE_VERSION=9.9.4
# Wed, 16 Dec 2026 02:36:13 GMT
ARG GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
# Wed, 16 Dec 2026 02:36:15 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Wed, 16 Dec 2026 02:36:15 GMT
USER gradle
# Wed, 16 Dec 2026 02:36:15 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Wed, 16 Dec 2026 02:36:15 GMT
USER root
```

-	Layers:
	-	`sha256:973cd1c1109b3f09e66de7df94ff94586a69c1363c6fa3ceee2dc99f975cdd55`  
		Last Modified: Mon, 14 Dec 2026 22:15:57 GMT  
		Size: 29.8 MB (29795825 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f9b599617a64cd86ef0b4ed48a221f8a125187020680dbe15c8050549b3072e4`  
		Last Modified: Wed, 16 Dec 2026 02:37:25 GMT  
		Size: 1.3 KB (1284 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:07a7c5150d05012a7b860db997641ebdf3e7d9589a877106930c472360ad728f`  
		Last Modified: Wed, 16 Dec 2026 02:37:32 GMT  
		Size: 148.4 MB (148367069 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dba6cca7bfc3a7015524d0c6fab103003a855a54fa717bb01b28fc88ae7fe560`  
		Last Modified: Wed, 16 Dec 2026 02:37:34 GMT  
		Size: 302.5 MB (302485085 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:02fe1c9ddc47619e0bbfb39b6814022074461a17c971392ed18115e4dd6bae9e`  
		Last Modified: Wed, 16 Dec 2026 02:37:32 GMT  
		Size: 135.0 MB (134971312 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3abf3a48cfbe79619357350c6058b8f6393b4417913f0f5f4606a215d91b1e05`  
		Last Modified: Wed, 16 Dec 2026 02:37:26 GMT  
		Size: 25.6 KB (25608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk17-graal-noble` - unknown; unknown

```console
$ docker pull gradle@sha256:e0e75c96953a1e0df2b989e4438badad9f225264ab32473628c5fe175e4bf54d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **9.4 MB (9405799 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9221a3dfb01fd0e5b89a48bef6f7530743903f33f025f3dd3af9e3ae79af8e41`

```dockerfile
```

-	Layers:
	-	`sha256:07f05e62b913ce4e285bebd3a248b686f52833ba2a879bd627ebcbb3c62d14da`  
		Last Modified: Wed, 16 Dec 2026 02:37:25 GMT  
		Size: 9.4 MB (9377365 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c8b5b0ae8f03db6d3b23be4d23f249b0c4413286ea5cdd9dacf19a2d18a1e007`  
		Last Modified: Wed, 16 Dec 2026 02:37:25 GMT  
		Size: 28.4 KB (28434 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:9-jdk17-graal-noble` - linux; arm64 variant v8

```console
$ docker pull gradle@sha256:4ef38e468f85774c850cd53b692983a29ce9decf51cb0d12da0260a235519bb8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **604.5 MB (604458194 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:004b96ab628dd1748cbffc6ba9fe8908cf84c4121ab44fd022e5d5069d875b31`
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
# Wed, 16 Dec 2026 02:36:46 GMT
CMD ["gradle"]
# Wed, 16 Dec 2026 02:36:46 GMT
ENV GRADLE_HOME=/opt/gradle
# Wed, 16 Dec 2026 02:36:46 GMT
RUN set -o errexit -o nounset     && echo "Renaming ubuntu user and group to gradle"     && groupmod --new-name gradle ubuntu     && mkdir /home/gradle     && usermod --login gradle --home /home/gradle --groups gradle ubuntu     && chown gradle /home/gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Wed, 16 Dec 2026 02:36:46 GMT
VOLUME [/home/gradle/.gradle]
# Wed, 16 Dec 2026 02:36:46 GMT
WORKDIR /home/gradle
# Wed, 16 Dec 2026 02:37:13 GMT
RUN set -o errexit -o nounset     && export DEBIAN_FRONTEND=noninteractive     && apt-get update     && apt-get install --yes --no-install-recommends         make         curl         wget         tar                 binutils         ca-certificates         fontconfig         locales         p11-kit         tzdata         unzip                 gcc         libc-dev         libz-dev         zlib1g-dev                 brz         git         git-lfs         mercurial         openssh-client         subversion     && rm --recursive --force /var/lib/apt/lists/*         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which brz     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Wed, 16 Dec 2026 02:37:13 GMT
ENV JAVA_HOME=/opt/java/graalvm
# Wed, 16 Dec 2026 02:37:13 GMT
ENV JAVA_VERSION=17.0.21.1+6
# Wed, 16 Dec 2026 02:37:31 GMT
RUN set -o errexit -o nounset     && mkdir /opt/java         && echo "Downloading Liberica NIK"     && LIBERICA_NIK_AMD64_DOWNLOAD_SHA256=f7869177d988464665c75beb697fce7974f50ff7c64981b6f8fb2c44fcdd8eeb     && LIBERICA_NIK_AARCH64_DOWNLOAD_SHA256=1df799cc78ee30142cbaaedde353cd5f3a7649d49a7de843d2599ff64db7a00b     && ARCHITECTURE=$(dpkg --print-architecture)     && if [ "${ARCHITECTURE}" = "amd64" ]; then LIBERICA_NIK_ARCHITECTURE=amd64; fi     && if [ "${ARCHITECTURE}" = "arm64" ]; then LIBERICA_NIK_ARCHITECTURE=aarch64; fi     && LIBERICA_NIK_RELEASE_TAG=23.0.14.1+1-17.0.21.1+6     && LIBERICA_NIK_VERSION=23.0.14.1+1     && LIBERICA_NIK_PKG=https://github.com/bell-sw/LibericaNIK/releases/download/${LIBERICA_NIK_RELEASE_TAG}/bellsoft-liberica-vm-openjdk${JAVA_VERSION}-${LIBERICA_NIK_VERSION}-linux-${LIBERICA_NIK_ARCHITECTURE}.tar.gz     && wget --no-verbose --output-document=liberica-nik.tar.gz "${LIBERICA_NIK_PKG}"         && echo "Checking Liberica NIK download hash"     && if [ "${ARCHITECTURE}" = "amd64" ]; then LIBERICA_NIK_DOWNLOAD_SHA256="${LIBERICA_NIK_AMD64_DOWNLOAD_SHA256}"; fi     && if [ "${ARCHITECTURE}" = "arm64" ]; then LIBERICA_NIK_DOWNLOAD_SHA256="${LIBERICA_NIK_AARCH64_DOWNLOAD_SHA256}"; fi     && echo "${LIBERICA_NIK_DOWNLOAD_SHA256} *liberica-nik.tar.gz" | sha256sum --check -         && echo "Installing Liberica NIK"     && mkdir "${JAVA_HOME}"     && tar --extract --gunzip --file liberica-nik.tar.gz --strip-components=1 --directory "${JAVA_HOME}"     && rm liberica-nik.tar.gz     && for bin in "$JAVA_HOME/bin/"*; do         base="$(basename "$bin")";         [ ! -e "/usr/bin/$base" ];         update-alternatives --install "/usr/bin/${base}" "${base}" "${bin}" 1;     done         && echo "Testing Liberica NIK installation"     && java --version     && javac --version     && native-image --version # buildkit
# Wed, 16 Dec 2026 02:37:31 GMT
ENV GRADLE_VERSION=9.9.4
# Wed, 16 Dec 2026 02:37:31 GMT
ARG GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
# Wed, 16 Dec 2026 02:37:33 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Wed, 16 Dec 2026 02:37:33 GMT
USER gradle
# Wed, 16 Dec 2026 02:37:34 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Wed, 16 Dec 2026 02:37:34 GMT
USER root
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:523db992f6eb74ab3a301f1de8bb9e5a35efae66778210d216e9685c2522369e`  
		Last Modified: Wed, 16 Dec 2026 02:38:44 GMT  
		Size: 1.3 KB (1285 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e4f33db958ee0739148e797c703513fe49a9ae933468b6d18f02519987b2139f`  
		Last Modified: Wed, 16 Dec 2026 02:38:51 GMT  
		Size: 143.5 MB (143479601 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7bb5703111b502eede9a77b4ad9d38f1c2554ac040e5b1395a8f0a4286e51201`  
		Last Modified: Wed, 16 Dec 2026 02:38:54 GMT  
		Size: 297.0 MB (297008913 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e405ed2d585832b914c7da667375749f66a02754859adf4acb582b836c750096`  
		Last Modified: Wed, 16 Dec 2026 02:38:51 GMT  
		Size: 135.0 MB (134971309 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:51c1fd1138eb37900e0d65f50427bc1ad0f8c8244bd3e1abe929626fd72e2074`  
		Last Modified: Wed, 16 Dec 2026 02:38:45 GMT  
		Size: 29.3 KB (29338 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk17-graal-noble` - unknown; unknown

```console
$ docker pull gradle@sha256:6456129c8733005d8752e67ba761e6ecefb90c615b017b026272a2c6e55a9a6f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **9.4 MB (9424548 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a1a26c8ef1eb25c224b2eeae20f4e97dd4a3cf0dd9e7217e8d18a381b1ca972e`

```dockerfile
```

-	Layers:
	-	`sha256:48cee1f14aa2b342ca09b8daea27f931d9348c36d6e24bcc0e44642515cb4b6a`  
		Last Modified: Wed, 16 Dec 2026 02:38:44 GMT  
		Size: 9.4 MB (9395950 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:95f77b83b1e5b9e17964b911f6b9e0ced03f308e5b27e679128f23b8f099e426`  
		Last Modified: Wed, 16 Dec 2026 02:38:44 GMT  
		Size: 28.6 KB (28598 bytes)  
		MIME: application/vnd.in-toto+json
