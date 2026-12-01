## `gradle:9-jdk17-graal-noble`

```console
$ docker pull gradle@sha256:07ceecc19d85c8c67cbdeb45738a257d8c33e30eee4137eb5208783c5796ff43
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `gradle:9-jdk17-graal-noble` - linux; amd64

```console
$ docker pull gradle@sha256:06f5dff30b64c8deebed375705d9041c9ccaa2f9bdd307cf1e70d980a7927537
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **621.7 MB (621738843 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:85a33136e8ff65606f4a11e481625e14c1f297c4456f8a0df64407c7be990b58`
-	Default Command: `["gradle"]`

```dockerfile
# Tue, 10 Nov 2026 18:35:15 GMT
ARG RELEASE
# Tue, 10 Nov 2026 18:35:15 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 10 Nov 2026 18:35:15 GMT
LABEL org.opencontainers.image.version=24.04
# Tue, 10 Nov 2026 18:35:17 GMT
ADD file:54dafd97985c3ec227e2c96be9290657cf2ab456885b5fc8a24c9278bca65e60 in / 
# Tue, 10 Nov 2026 18:35:18 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 21:42:26 GMT
CMD ["gradle"]
# Mon, 30 Nov 2026 21:42:26 GMT
ENV GRADLE_HOME=/opt/gradle
# Mon, 30 Nov 2026 21:42:26 GMT
RUN set -o errexit -o nounset     && echo "Renaming ubuntu user and group to gradle"     && groupmod --new-name gradle ubuntu     && mkdir /home/gradle     && usermod --login gradle --home /home/gradle --groups gradle ubuntu     && chown gradle /home/gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Mon, 30 Nov 2026 21:42:26 GMT
VOLUME [/home/gradle/.gradle]
# Mon, 30 Nov 2026 21:42:26 GMT
WORKDIR /home/gradle
# Mon, 30 Nov 2026 21:42:54 GMT
RUN set -o errexit -o nounset     && export DEBIAN_FRONTEND=noninteractive     && apt-get update     && apt-get install --yes --no-install-recommends         make         curl         wget         tar                 binutils         ca-certificates         fontconfig         locales         p11-kit         tzdata         unzip                 gcc         libc-dev         libz-dev         zlib1g-dev                 brz         git         git-lfs         mercurial         openssh-client         subversion     && rm --recursive --force /var/lib/apt/lists/*         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which brz     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Mon, 30 Nov 2026 21:42:54 GMT
ENV JAVA_HOME=/opt/java/graalvm
# Mon, 30 Nov 2026 21:42:54 GMT
ENV JAVA_VERSION=17.0.21.1+6
# Mon, 30 Nov 2026 21:43:04 GMT
RUN set -o errexit -o nounset     && mkdir /opt/java         && echo "Downloading Liberica NIK"     && LIBERICA_NIK_AMD64_DOWNLOAD_SHA256=f7869177d988464665c75beb697fce7974f50ff7c64981b6f8fb2c44fcdd8eeb     && LIBERICA_NIK_AARCH64_DOWNLOAD_SHA256=1df799cc78ee30142cbaaedde353cd5f3a7649d49a7de843d2599ff64db7a00b     && ARCHITECTURE=$(dpkg --print-architecture)     && if [ "${ARCHITECTURE}" = "amd64" ]; then LIBERICA_NIK_ARCHITECTURE=amd64; fi     && if [ "${ARCHITECTURE}" = "arm64" ]; then LIBERICA_NIK_ARCHITECTURE=aarch64; fi     && LIBERICA_NIK_RELEASE_TAG=23.0.14.1+1-17.0.21.1+6     && LIBERICA_NIK_VERSION=23.0.14.1+1     && LIBERICA_NIK_PKG=https://github.com/bell-sw/LibericaNIK/releases/download/${LIBERICA_NIK_RELEASE_TAG}/bellsoft-liberica-vm-openjdk${JAVA_VERSION}-${LIBERICA_NIK_VERSION}-linux-${LIBERICA_NIK_ARCHITECTURE}.tar.gz     && wget --no-verbose --output-document=liberica-nik.tar.gz "${LIBERICA_NIK_PKG}"         && echo "Checking Liberica NIK download hash"     && if [ "${ARCHITECTURE}" = "amd64" ]; then LIBERICA_NIK_DOWNLOAD_SHA256="${LIBERICA_NIK_AMD64_DOWNLOAD_SHA256}"; fi     && if [ "${ARCHITECTURE}" = "arm64" ]; then LIBERICA_NIK_DOWNLOAD_SHA256="${LIBERICA_NIK_AARCH64_DOWNLOAD_SHA256}"; fi     && echo "${LIBERICA_NIK_DOWNLOAD_SHA256} *liberica-nik.tar.gz" | sha256sum --check -         && echo "Installing Liberica NIK"     && mkdir "${JAVA_HOME}"     && tar --extract --gunzip --file liberica-nik.tar.gz --strip-components=1 --directory "${JAVA_HOME}"     && rm liberica-nik.tar.gz     && for bin in "$JAVA_HOME/bin/"*; do         base="$(basename "$bin")";         [ ! -e "/usr/bin/$base" ];         update-alternatives --install "/usr/bin/${base}" "${base}" "${bin}" 1;     done         && echo "Testing Liberica NIK installation"     && java --version     && javac --version     && native-image --version # buildkit
# Mon, 30 Nov 2026 21:43:04 GMT
ENV GRADLE_VERSION=9.9.3
# Mon, 30 Nov 2026 21:43:04 GMT
ARG GRADLE_DOWNLOAD_SHA256=4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
# Mon, 30 Nov 2026 21:43:07 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Mon, 30 Nov 2026 21:43:07 GMT
USER gradle
# Mon, 30 Nov 2026 21:43:08 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Mon, 30 Nov 2026 21:43:08 GMT
USER root
```

-	Layers:
	-	`sha256:8e8df94085bf9af8de500d2042195f1819a4c381b7f3be2a6b920cab65039050`  
		Last Modified: Tue, 10 Nov 2026 20:09:19 GMT  
		Size: 29.8 MB (29793297 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1be83f4895d442d6d61556ca50965be215799f9f0d3b8ebb7565a1b1537b6756`  
		Last Modified: Mon, 30 Nov 2026 21:43:43 GMT  
		Size: 1.3 KB (1289 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:42a8406534062116ba71ae7f1c2752954fcb5e489228fac41856d8dfa17c1a92`  
		Last Modified: Mon, 30 Nov 2026 21:43:53 GMT  
		Size: 154.6 MB (154562903 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b40b62b8b99691f87d8c9cf548148e7c3b10ba17077f6f64165bed1c6c398b83`  
		Last Modified: Mon, 30 Nov 2026 21:43:57 GMT  
		Size: 302.5 MB (302485077 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:119f2188668547d3ca9ee9b22bab27646500f4141ca6d061a58f91de389e5e64`  
		Last Modified: Mon, 30 Nov 2026 21:43:52 GMT  
		Size: 134.9 MB (134870634 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a24a7a3cd1735f0fa74b8a2edff80b34a8bfc723c0764b090d983cb02abdd7bd`  
		Last Modified: Mon, 30 Nov 2026 21:43:44 GMT  
		Size: 25.6 KB (25611 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk17-graal-noble` - unknown; unknown

```console
$ docker pull gradle@sha256:0f1fe430e6931bfb2294d3c655b5b68f8a1894f627f8b667ec72a786a2b55a86
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **9.1 MB (9093781 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:386a192e11f01850ed0ec8e284c045ad6578d47f7fdf5dd2a8541df8458f1bc2`

```dockerfile
```

-	Layers:
	-	`sha256:843db01e61da1b6e84136386cdde94dbe4001098fe7efb2f6423e9021fcede45`  
		Last Modified: Mon, 30 Nov 2026 21:43:44 GMT  
		Size: 9.1 MB (9065347 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0c33eb6e748a15c9545bafe408fbfaf7fbcf7b7fce08abc41de10a780accc317`  
		Last Modified: Mon, 30 Nov 2026 21:43:43 GMT  
		Size: 28.4 KB (28434 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:9-jdk17-graal-noble` - linux; arm64 variant v8

```console
$ docker pull gradle@sha256:67c480212ad47ecd80e7fd11e3a03ab779924e610ebfc760809b160bc68b70fd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **610.3 MB (610278969 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:455dc2cdcfe280d2e0576e1ab5d5f79d4844042dd06302c2fb67efff18ce1998`
-	Default Command: `["gradle"]`

```dockerfile
# Tue, 10 Nov 2026 18:31:19 GMT
ARG RELEASE
# Tue, 10 Nov 2026 18:31:19 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 10 Nov 2026 18:31:19 GMT
LABEL org.opencontainers.image.version=24.04
# Tue, 10 Nov 2026 18:31:22 GMT
ADD file:2a6d7d3511af5b48de2ccdad66ef2aa7544bf264ce928935ad4469c76a66169b in / 
# Tue, 10 Nov 2026 18:31:22 GMT
CMD ["/bin/bash"]
# Mon, 30 Nov 2026 21:31:58 GMT
CMD ["gradle"]
# Mon, 30 Nov 2026 21:31:58 GMT
ENV GRADLE_HOME=/opt/gradle
# Mon, 30 Nov 2026 21:31:58 GMT
RUN set -o errexit -o nounset     && echo "Renaming ubuntu user and group to gradle"     && groupmod --new-name gradle ubuntu     && mkdir /home/gradle     && usermod --login gradle --home /home/gradle --groups gradle ubuntu     && chown gradle /home/gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Mon, 30 Nov 2026 21:31:58 GMT
VOLUME [/home/gradle/.gradle]
# Mon, 30 Nov 2026 21:31:58 GMT
WORKDIR /home/gradle
# Mon, 30 Nov 2026 21:32:28 GMT
RUN set -o errexit -o nounset     && export DEBIAN_FRONTEND=noninteractive     && apt-get update     && apt-get install --yes --no-install-recommends         make         curl         wget         tar                 binutils         ca-certificates         fontconfig         locales         p11-kit         tzdata         unzip                 gcc         libc-dev         libz-dev         zlib1g-dev                 brz         git         git-lfs         mercurial         openssh-client         subversion     && rm --recursive --force /var/lib/apt/lists/*         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which brz     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Mon, 30 Nov 2026 21:32:28 GMT
ENV JAVA_HOME=/opt/java/graalvm
# Mon, 30 Nov 2026 21:32:28 GMT
ENV JAVA_VERSION=17.0.21.1+6
# Mon, 30 Nov 2026 21:32:45 GMT
RUN set -o errexit -o nounset     && mkdir /opt/java         && echo "Downloading Liberica NIK"     && LIBERICA_NIK_AMD64_DOWNLOAD_SHA256=f7869177d988464665c75beb697fce7974f50ff7c64981b6f8fb2c44fcdd8eeb     && LIBERICA_NIK_AARCH64_DOWNLOAD_SHA256=1df799cc78ee30142cbaaedde353cd5f3a7649d49a7de843d2599ff64db7a00b     && ARCHITECTURE=$(dpkg --print-architecture)     && if [ "${ARCHITECTURE}" = "amd64" ]; then LIBERICA_NIK_ARCHITECTURE=amd64; fi     && if [ "${ARCHITECTURE}" = "arm64" ]; then LIBERICA_NIK_ARCHITECTURE=aarch64; fi     && LIBERICA_NIK_RELEASE_TAG=23.0.14.1+1-17.0.21.1+6     && LIBERICA_NIK_VERSION=23.0.14.1+1     && LIBERICA_NIK_PKG=https://github.com/bell-sw/LibericaNIK/releases/download/${LIBERICA_NIK_RELEASE_TAG}/bellsoft-liberica-vm-openjdk${JAVA_VERSION}-${LIBERICA_NIK_VERSION}-linux-${LIBERICA_NIK_ARCHITECTURE}.tar.gz     && wget --no-verbose --output-document=liberica-nik.tar.gz "${LIBERICA_NIK_PKG}"         && echo "Checking Liberica NIK download hash"     && if [ "${ARCHITECTURE}" = "amd64" ]; then LIBERICA_NIK_DOWNLOAD_SHA256="${LIBERICA_NIK_AMD64_DOWNLOAD_SHA256}"; fi     && if [ "${ARCHITECTURE}" = "arm64" ]; then LIBERICA_NIK_DOWNLOAD_SHA256="${LIBERICA_NIK_AARCH64_DOWNLOAD_SHA256}"; fi     && echo "${LIBERICA_NIK_DOWNLOAD_SHA256} *liberica-nik.tar.gz" | sha256sum --check -         && echo "Installing Liberica NIK"     && mkdir "${JAVA_HOME}"     && tar --extract --gunzip --file liberica-nik.tar.gz --strip-components=1 --directory "${JAVA_HOME}"     && rm liberica-nik.tar.gz     && for bin in "$JAVA_HOME/bin/"*; do         base="$(basename "$bin")";         [ ! -e "/usr/bin/$base" ];         update-alternatives --install "/usr/bin/${base}" "${base}" "${bin}" 1;     done         && echo "Testing Liberica NIK installation"     && java --version     && javac --version     && native-image --version # buildkit
# Mon, 30 Nov 2026 21:32:45 GMT
ENV GRADLE_VERSION=9.9.3
# Mon, 30 Nov 2026 21:32:45 GMT
ARG GRADLE_DOWNLOAD_SHA256=4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
# Mon, 30 Nov 2026 21:32:50 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Mon, 30 Nov 2026 21:32:50 GMT
USER gradle
# Mon, 30 Nov 2026 21:32:50 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Mon, 30 Nov 2026 21:32:50 GMT
USER root
```

-	Layers:
	-	`sha256:6542099f24f28e8effaa18375a01b636d7898b6807da55b7c2d7a7a8d9eb103c`  
		Last Modified: Tue, 10 Nov 2026 20:09:25 GMT  
		Size: 29.0 MB (28965318 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5f7a35149d876c1f201e700cec22639ae55fbcbada229b65ad0ddc436aaa21fa`  
		Last Modified: Mon, 30 Nov 2026 21:33:23 GMT  
		Size: 1.3 KB (1285 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:498683688e27c60d7cf37bf00de333e669bcf02d32e1ea46e68e33955f811a80`  
		Last Modified: Mon, 30 Nov 2026 21:33:32 GMT  
		Size: 149.4 MB (149403531 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:01210ee3a0c78c3f340f81710a50831e5c840d4fa1a34e2d2699e9837f7a1a80`  
		Last Modified: Mon, 30 Nov 2026 21:33:34 GMT  
		Size: 297.0 MB (297008840 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:827669de7c8fda8766d0815870397928b3db8474aa4b70b08034c7fbe30f3687`  
		Last Modified: Mon, 30 Nov 2026 21:33:31 GMT  
		Size: 134.9 MB (134870627 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d82260088e7d6f8cac72d43d59188e7543420f4534adce4189e1ce9c7ed847e6`  
		Last Modified: Mon, 30 Nov 2026 21:33:25 GMT  
		Size: 29.3 KB (29336 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk17-graal-noble` - unknown; unknown

```console
$ docker pull gradle@sha256:8e9a535853dbf48d37c02346d90faa6d3c693f90303adde506b7fb466ca986e1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **9.1 MB (9108847 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f22f56810e54e0c06d514a8164c504dd64520730d4d13721d0a7cc88bbbf9796`

```dockerfile
```

-	Layers:
	-	`sha256:c1b07779832a7deec035a0f7b1629b45431342488843d5b65e72fafffce45bf9`  
		Last Modified: Mon, 30 Nov 2026 21:33:24 GMT  
		Size: 9.1 MB (9080249 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b0e80add33f1e03c04f230752c47cef6ddcacafd606572e68a16d8e1ea29fc86`  
		Last Modified: Mon, 30 Nov 2026 21:33:24 GMT  
		Size: 28.6 KB (28598 bytes)  
		MIME: application/vnd.in-toto+json
