## `gradle:9-jdk25-graal-resolute`

```console
$ docker pull gradle@sha256:6f6fc98f1b4e770e4e1820b188c1385192a343caca2991aef7d2ed4a6dd6f307
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `gradle:9-jdk25-graal-resolute` - linux; amd64

```console
$ docker pull gradle@sha256:76dd0399627bb5d4b1a3b686325a686f5b3b63d2a7e76cfbcc8022f401ca0eb6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **701.1 MB (701083554 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:78c80b9d59dabd108387bb8bb3cf586cfdcf51d6e215e732312b0fe75b24f5f0`
-	Default Command: `["gradle"]`

```dockerfile
# Fri, 06 Nov 2026 10:28:49 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-f9b0ae373a9aa61a96756fa393588993/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-f9b0ae373a9aa61a96756fa393588993/images/.temp_layer.8947.tar --tag 26.04
# Fri, 06 Nov 2026 10:28:50 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-f9b0ae373a9aa61a96756fa393588993/images/ubuntu:26.04 --clear=config.entrypoint --clear=config.cmd
# Fri, 06 Nov 2026 10:28:50 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-f9b0ae373a9aa61a96756fa393588993/images/ubuntu:26.04 --clear=config.cmd --config.cmd /bin/bash
# Fri, 06 Nov 2026 10:28:50 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-f9b0ae373a9aa61a96756fa393588993/images/ubuntu:26.04 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 06 Nov 2026 10:28:50 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-f9b0ae373a9aa61a96756fa393588993/images/ubuntu:26.04 --clear=config.labels --config.label org.opencontainers.image.version=26.04 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-11-06T10:28:50.132595+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Fri, 06 Nov 2026 10:28:50 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-f9b0ae373a9aa61a96756fa393588993/images/ubuntu:26.04 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=26.04 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-11-06T10:28:50.132595+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Fri, 06 Nov 2026 10:28:50 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-f9b0ae373a9aa61a96756fa393588993/images/ubuntu:26.04 /home/buildd/rockcraft-ubuntu-f9b0ae373a9aa61a96756fa393588993/images/.temp_layer.control_data.8947.tar
# Mon, 30 Nov 2026 21:39:57 GMT
CMD ["gradle"]
# Mon, 30 Nov 2026 21:39:57 GMT
ENV GRADLE_HOME=/opt/gradle
# Mon, 30 Nov 2026 21:39:57 GMT
RUN set -o errexit -o nounset     && echo "Renaming ubuntu user and group to gradle"     && groupmod --new-name gradle ubuntu     && mkdir /home/gradle     && usermod --login gradle --home /home/gradle --groups gradle ubuntu     && chown gradle /home/gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Mon, 30 Nov 2026 21:39:57 GMT
VOLUME [/home/gradle/.gradle]
# Mon, 30 Nov 2026 21:39:57 GMT
WORKDIR /home/gradle
# Mon, 30 Nov 2026 21:40:34 GMT
RUN set -o errexit -o nounset     && export DEBIAN_FRONTEND=noninteractive     && apt-get update     && apt-get install --yes --no-install-recommends         make         curl         wget         tar                 binutils         ca-certificates         fontconfig         locales         p11-kit         tzdata         unzip                 gcc         libc-dev         libz-dev         zlib1g-dev                 brz         git         git-lfs         mercurial         openssh-client         subversion     && rm --recursive --force /var/lib/apt/lists/*         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which brz     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Mon, 30 Nov 2026 21:40:34 GMT
ENV JAVA_HOME=/opt/java/graalvm
# Mon, 30 Nov 2026 21:40:34 GMT
ENV JAVA_VERSION=25.0.5.1+6
# Mon, 30 Nov 2026 21:40:45 GMT
RUN set -o errexit -o nounset     && mkdir /opt/java         && echo "Downloading Liberica NIK"     && LIBERICA_NIK_AMD64_DOWNLOAD_SHA256=c1a45472d2b05c0a543e63f0ea60c77bbcd52ff81cb9187f9a315ed42a3b526a     && LIBERICA_NIK_AARCH64_DOWNLOAD_SHA256=069305cde4bbf40b56cf7e4eeebbf33d58cab07fc4ea0e0ffdf83baf4aac532f     && ARCHITECTURE=$(dpkg --print-architecture)     && if [ "${ARCHITECTURE}" = "amd64" ]; then LIBERICA_NIK_ARCHITECTURE=amd64; fi     && if [ "${ARCHITECTURE}" = "arm64" ]; then LIBERICA_NIK_ARCHITECTURE=aarch64; fi     && LIBERICA_NIK_RELEASE_TAG=25.0.5.1+1-25.0.5.1+6     && LIBERICA_NIK_VERSION=25.0.5.1+1     && LIBERICA_NIK_PKG=https://github.com/bell-sw/LibericaNIK/releases/download/${LIBERICA_NIK_RELEASE_TAG}/bellsoft-liberica-vm-openjdk${JAVA_VERSION}-${LIBERICA_NIK_VERSION}-linux-${LIBERICA_NIK_ARCHITECTURE}.tar.gz     && wget --no-verbose --output-document=liberica-nik.tar.gz "${LIBERICA_NIK_PKG}"         && echo "Checking Liberica NIK download hash"     && if [ "${ARCHITECTURE}" = "amd64" ]; then LIBERICA_NIK_DOWNLOAD_SHA256="${LIBERICA_NIK_AMD64_DOWNLOAD_SHA256}"; fi     && if [ "${ARCHITECTURE}" = "arm64" ]; then LIBERICA_NIK_DOWNLOAD_SHA256="${LIBERICA_NIK_AARCH64_DOWNLOAD_SHA256}"; fi     && echo "${LIBERICA_NIK_DOWNLOAD_SHA256} *liberica-nik.tar.gz" | sha256sum --check -         && echo "Installing Liberica NIK"     && mkdir "${JAVA_HOME}"     && tar --extract --gunzip --file liberica-nik.tar.gz --strip-components=1 --directory "${JAVA_HOME}"     && rm liberica-nik.tar.gz     && for bin in "$JAVA_HOME/bin/"*; do         base="$(basename "$bin")";         [ ! -e "/usr/bin/$base" ];         update-alternatives --install "/usr/bin/${base}" "${base}" "${bin}" 1;     done         && echo "Testing Liberica NIK installation"     && java --version     && javac --version     && native-image --version # buildkit
# Mon, 30 Nov 2026 21:40:45 GMT
ENV GRADLE_VERSION=9.9.3
# Mon, 30 Nov 2026 21:40:45 GMT
ARG GRADLE_DOWNLOAD_SHA256=4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
# Mon, 30 Nov 2026 21:40:47 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Mon, 30 Nov 2026 21:40:47 GMT
USER gradle
# Mon, 30 Nov 2026 21:40:47 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Mon, 30 Nov 2026 21:40:47 GMT
USER root
```

-	Layers:
	-	`sha256:517b871c26eac1b24d47992388bcc20e2afba3643a89e8c4a3921bfa5e1d1d28`  
		Last Modified: Fri, 06 Nov 2026 12:44:30 GMT  
		Size: 42.2 MB (42166579 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:96aae9022e0e1b310a415e7c2ff1b435d853e8eabb2711cc70f4ad4010cc81b7`  
		Last Modified: Fri, 06 Nov 2026 12:44:32 GMT  
		Size: 389.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:135337445365b0a2d22f59d28870fa8836f54fea70bebc8843a65066e759acd9`  
		Last Modified: Mon, 30 Nov 2026 21:41:27 GMT  
		Size: 1.3 KB (1287 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:80034aa0473044ebce43feb573e08098e593b0a0ddfd52470169dac5853219d5`  
		Last Modified: Mon, 30 Nov 2026 21:41:38 GMT  
		Size: 175.3 MB (175282668 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:62a1727cad49055892bbe422ba7135357091dc219db0dbc1402a9e93d03b1a50`  
		Last Modified: Mon, 30 Nov 2026 21:41:41 GMT  
		Size: 348.7 MB (348736359 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c3b11e435c61e03dc427ec1967ac2d17a7921bdedea471ff67b26dd5f4b2dbd2`  
		Last Modified: Mon, 30 Nov 2026 21:41:36 GMT  
		Size: 134.9 MB (134870637 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d71e24deb32fd83514f8cbdbcac75ddc4c8c73cbfaac8101f1fc993d462dfa82`  
		Last Modified: Mon, 30 Nov 2026 21:41:29 GMT  
		Size: 25.6 KB (25603 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk25-graal-resolute` - unknown; unknown

```console
$ docker pull gradle@sha256:af17d2bfffaff3c074cc3095ed10f04e56fe9dc381bc8697c23c27a08cc04f69
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.2 MB (11226757 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7ed236de06af83da7e8aeb574064c1536848f9bfd1d17fa8b43ebb9ca6fd032e`

```dockerfile
```

-	Layers:
	-	`sha256:060dcd56fcd876dce2a460162c1a0599b57ecfd7d8c2449e6c641da9f216be01`  
		Last Modified: Mon, 30 Nov 2026 21:41:29 GMT  
		Size: 11.2 MB (11190922 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e59ef27bc38786f6608f8ac28274e9b367595bb9201920a284f69e8b24ea062a`  
		Last Modified: Mon, 30 Nov 2026 21:41:27 GMT  
		Size: 35.8 KB (35835 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:9-jdk25-graal-resolute` - linux; arm64 variant v8

```console
$ docker pull gradle@sha256:e16e515c103fb9cbb5a8f697fec2dc4b2b1bd2841fcbc3da5cb7494d5f07d454
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **690.3 MB (690252490 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d3d3e755e35f7c5d2f5d0f157bb4f2c572578b21bfdb45c6cc7f480c7960aed4`
-	Default Command: `["gradle"]`

```dockerfile
# Fri, 06 Nov 2026 10:30:59 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-f9b0ae373a9aa61a96756fa393588993/images/ubuntu:rockcraft-base /home/buildd/rockcraft-ubuntu-f9b0ae373a9aa61a96756fa393588993/images/.temp_layer.9013.tar --tag 26.04
# Fri, 06 Nov 2026 10:31:00 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-f9b0ae373a9aa61a96756fa393588993/images/ubuntu:26.04 --clear=config.entrypoint --clear=config.cmd
# Fri, 06 Nov 2026 10:31:00 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-f9b0ae373a9aa61a96756fa393588993/images/ubuntu:26.04 --clear=config.cmd --config.cmd /bin/bash
# Fri, 06 Nov 2026 10:31:00 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-f9b0ae373a9aa61a96756fa393588993/images/ubuntu:26.04 --config.env PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
# Fri, 06 Nov 2026 10:31:00 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-f9b0ae373a9aa61a96756fa393588993/images/ubuntu:26.04 --clear=config.labels --config.label org.opencontainers.image.version=26.04 --config.label org.opencontainers.image.title=ubuntu --config.label org.opencontainers.image.created=2026-11-06T10:31:00.336187+00:00 --config.label org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Fri, 06 Nov 2026 10:31:00 GMT
RUN umoci config --image /home/buildd/rockcraft-ubuntu-f9b0ae373a9aa61a96756fa393588993/images/ubuntu:26.04 --clear=manifest.annotations --manifest.annotation org.opencontainers.image.version=26.04 --manifest.annotation org.opencontainers.image.title=ubuntu --manifest.annotation org.opencontainers.image.created=2026-11-06T10:31:00.336187+00:00 --manifest.annotation org.opencontainers.image.description=The Ubuntu container image maintained by Canonical

Ubuntu is a Debian-based Linux operating system that runs from the desktop to the cloud, to all your internet connected things.
It is the world's most popular operating system across public clouds and OpenStack clouds.
It is the number one platform for containers; from Docker to Kubernetes to LXD, Ubuntu can run your containers at scale.
Fast, secure and simple, Ubuntu powers millions of PCs worldwide.

# Fri, 06 Nov 2026 10:31:00 GMT
RUN umoci raw add-layer --image /home/buildd/rockcraft-ubuntu-f9b0ae373a9aa61a96756fa393588993/images/ubuntu:26.04 /home/buildd/rockcraft-ubuntu-f9b0ae373a9aa61a96756fa393588993/images/.temp_layer.control_data.9013.tar
# Mon, 30 Nov 2026 21:29:27 GMT
CMD ["gradle"]
# Mon, 30 Nov 2026 21:29:27 GMT
ENV GRADLE_HOME=/opt/gradle
# Mon, 30 Nov 2026 21:29:27 GMT
RUN set -o errexit -o nounset     && echo "Renaming ubuntu user and group to gradle"     && groupmod --new-name gradle ubuntu     && mkdir /home/gradle     && usermod --login gradle --home /home/gradle --groups gradle ubuntu     && chown gradle /home/gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Mon, 30 Nov 2026 21:29:27 GMT
VOLUME [/home/gradle/.gradle]
# Mon, 30 Nov 2026 21:29:27 GMT
WORKDIR /home/gradle
# Mon, 30 Nov 2026 21:30:05 GMT
RUN set -o errexit -o nounset     && export DEBIAN_FRONTEND=noninteractive     && apt-get update     && apt-get install --yes --no-install-recommends         make         curl         wget         tar                 binutils         ca-certificates         fontconfig         locales         p11-kit         tzdata         unzip                 gcc         libc-dev         libz-dev         zlib1g-dev                 brz         git         git-lfs         mercurial         openssh-client         subversion     && rm --recursive --force /var/lib/apt/lists/*         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which brz     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Mon, 30 Nov 2026 21:30:05 GMT
ENV JAVA_HOME=/opt/java/graalvm
# Mon, 30 Nov 2026 21:30:05 GMT
ENV JAVA_VERSION=25.0.5.1+6
# Mon, 30 Nov 2026 21:30:16 GMT
RUN set -o errexit -o nounset     && mkdir /opt/java         && echo "Downloading Liberica NIK"     && LIBERICA_NIK_AMD64_DOWNLOAD_SHA256=c1a45472d2b05c0a543e63f0ea60c77bbcd52ff81cb9187f9a315ed42a3b526a     && LIBERICA_NIK_AARCH64_DOWNLOAD_SHA256=069305cde4bbf40b56cf7e4eeebbf33d58cab07fc4ea0e0ffdf83baf4aac532f     && ARCHITECTURE=$(dpkg --print-architecture)     && if [ "${ARCHITECTURE}" = "amd64" ]; then LIBERICA_NIK_ARCHITECTURE=amd64; fi     && if [ "${ARCHITECTURE}" = "arm64" ]; then LIBERICA_NIK_ARCHITECTURE=aarch64; fi     && LIBERICA_NIK_RELEASE_TAG=25.0.5.1+1-25.0.5.1+6     && LIBERICA_NIK_VERSION=25.0.5.1+1     && LIBERICA_NIK_PKG=https://github.com/bell-sw/LibericaNIK/releases/download/${LIBERICA_NIK_RELEASE_TAG}/bellsoft-liberica-vm-openjdk${JAVA_VERSION}-${LIBERICA_NIK_VERSION}-linux-${LIBERICA_NIK_ARCHITECTURE}.tar.gz     && wget --no-verbose --output-document=liberica-nik.tar.gz "${LIBERICA_NIK_PKG}"         && echo "Checking Liberica NIK download hash"     && if [ "${ARCHITECTURE}" = "amd64" ]; then LIBERICA_NIK_DOWNLOAD_SHA256="${LIBERICA_NIK_AMD64_DOWNLOAD_SHA256}"; fi     && if [ "${ARCHITECTURE}" = "arm64" ]; then LIBERICA_NIK_DOWNLOAD_SHA256="${LIBERICA_NIK_AARCH64_DOWNLOAD_SHA256}"; fi     && echo "${LIBERICA_NIK_DOWNLOAD_SHA256} *liberica-nik.tar.gz" | sha256sum --check -         && echo "Installing Liberica NIK"     && mkdir "${JAVA_HOME}"     && tar --extract --gunzip --file liberica-nik.tar.gz --strip-components=1 --directory "${JAVA_HOME}"     && rm liberica-nik.tar.gz     && for bin in "$JAVA_HOME/bin/"*; do         base="$(basename "$bin")";         [ ! -e "/usr/bin/$base" ];         update-alternatives --install "/usr/bin/${base}" "${base}" "${bin}" 1;     done         && echo "Testing Liberica NIK installation"     && java --version     && javac --version     && native-image --version # buildkit
# Mon, 30 Nov 2026 21:30:16 GMT
ENV GRADLE_VERSION=9.9.3
# Mon, 30 Nov 2026 21:30:16 GMT
ARG GRADLE_DOWNLOAD_SHA256=4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
# Mon, 30 Nov 2026 21:30:19 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Mon, 30 Nov 2026 21:30:19 GMT
USER gradle
# Mon, 30 Nov 2026 21:30:19 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Mon, 30 Nov 2026 21:30:19 GMT
USER root
```

-	Layers:
	-	`sha256:7f2c2ca81066ea08302554fea387f3df4b714e7d98ea9c9d1994683b4668b905`  
		Last Modified: Fri, 06 Nov 2026 12:44:39 GMT  
		Size: 41.1 MB (41145813 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cedc468d06b2395acfbe15d469c1c490e32250dfff923a25b48590254da93297`  
		Last Modified: Fri, 06 Nov 2026 12:44:42 GMT  
		Size: 386.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aef9c342626da7f3bb3b69a00373a0b8838979b2dcf5397712e17c96989e8e36`  
		Last Modified: Mon, 30 Nov 2026 21:31:03 GMT  
		Size: 1.3 KB (1287 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1cf61bdf31c3a996d5e602fce5af017b813496cee6768c2fda2c73429bc91d4b`  
		Last Modified: Mon, 30 Nov 2026 21:31:11 GMT  
		Size: 168.2 MB (168203010 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e509948cd45e8981ed452ce5f7f5610d50ee4bf2efab06eed4133d479bd93398`  
		Last Modified: Mon, 30 Nov 2026 21:31:14 GMT  
		Size: 346.0 MB (346001989 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f489f1b455c71fda9df9db97c94100a74afc3a1b159f0189f85ea5aad80cf1e2`  
		Last Modified: Mon, 30 Nov 2026 21:31:10 GMT  
		Size: 134.9 MB (134870637 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:035349f2b3d8d9c84587ad3e7584d4ffd67be694fc4e3185d32f23f680703c40`  
		Last Modified: Mon, 30 Nov 2026 21:31:04 GMT  
		Size: 29.3 KB (29336 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk25-graal-resolute` - unknown; unknown

```console
$ docker pull gradle@sha256:45993f05e05c546d85a0875adfff6791e60e6cb660be0e8fa4984002c1d5a2a4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **11.3 MB (11290342 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9374771209a89a9774563100161e7932e77a0c3ead828cbe8718a26802197dd4`

```dockerfile
```

-	Layers:
	-	`sha256:367be6fd6a7375688d7bea7698b3c0478e6aa06b3c33d53514c3c80155b1b876`  
		Last Modified: Mon, 30 Nov 2026 21:31:04 GMT  
		Size: 11.3 MB (11254103 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9bfde765bf230458cfdde3cd00be40868baa1338018818c93ac4460701840c01`  
		Last Modified: Mon, 30 Nov 2026 21:31:03 GMT  
		Size: 36.2 KB (36239 bytes)  
		MIME: application/vnd.in-toto+json
