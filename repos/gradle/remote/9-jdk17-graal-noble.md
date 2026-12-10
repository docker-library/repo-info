## `gradle:9-jdk17-graal-noble`

```console
$ docker pull gradle@sha256:f4eebb09e4038b8159b38d6a790b7d64e30cd89ea5cbcb7f86388460e770ab1e
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `gradle:9-jdk17-graal-noble` - linux; amd64

```console
$ docker pull gradle@sha256:64396ca65f26866f809011a6e944420c03775f5a8a90fc5cd082bf7203bb3de6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **624.4 MB (624430012 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5a8fc31527ab14fe96aa6780c8573decb12a26ccc3306dfdf4e50a0f38ec7986`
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
# Thu, 10 Dec 2026 19:24:39 GMT
CMD ["gradle"]
# Thu, 10 Dec 2026 19:24:39 GMT
ENV GRADLE_HOME=/opt/gradle
# Thu, 10 Dec 2026 19:24:39 GMT
RUN set -o errexit -o nounset     && echo "Renaming ubuntu user and group to gradle"     && groupmod --new-name gradle ubuntu     && mkdir /home/gradle     && usermod --login gradle --home /home/gradle --groups gradle ubuntu     && chown gradle /home/gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Thu, 10 Dec 2026 19:24:39 GMT
VOLUME [/home/gradle/.gradle]
# Thu, 10 Dec 2026 19:24:40 GMT
WORKDIR /home/gradle
# Thu, 10 Dec 2026 19:25:10 GMT
RUN set -o errexit -o nounset     && export DEBIAN_FRONTEND=noninteractive     && apt-get update     && apt-get install --yes --no-install-recommends         make         curl         wget         tar                 binutils         ca-certificates         fontconfig         locales         p11-kit         tzdata         unzip                 gcc         libc-dev         libz-dev         zlib1g-dev                 brz         git         git-lfs         mercurial         openssh-client         subversion     && rm --recursive --force /var/lib/apt/lists/*         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which brz     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Thu, 10 Dec 2026 19:25:10 GMT
ENV JAVA_HOME=/opt/java/graalvm
# Thu, 10 Dec 2026 19:25:10 GMT
ENV JAVA_VERSION=17.0.21.1+6
# Thu, 10 Dec 2026 19:25:24 GMT
RUN set -o errexit -o nounset     && mkdir /opt/java         && echo "Downloading Liberica NIK"     && LIBERICA_NIK_AMD64_DOWNLOAD_SHA256=f7869177d988464665c75beb697fce7974f50ff7c64981b6f8fb2c44fcdd8eeb     && LIBERICA_NIK_AARCH64_DOWNLOAD_SHA256=1df799cc78ee30142cbaaedde353cd5f3a7649d49a7de843d2599ff64db7a00b     && ARCHITECTURE=$(dpkg --print-architecture)     && if [ "${ARCHITECTURE}" = "amd64" ]; then LIBERICA_NIK_ARCHITECTURE=amd64; fi     && if [ "${ARCHITECTURE}" = "arm64" ]; then LIBERICA_NIK_ARCHITECTURE=aarch64; fi     && LIBERICA_NIK_RELEASE_TAG=23.0.14.1+1-17.0.21.1+6     && LIBERICA_NIK_VERSION=23.0.14.1+1     && LIBERICA_NIK_PKG=https://github.com/bell-sw/LibericaNIK/releases/download/${LIBERICA_NIK_RELEASE_TAG}/bellsoft-liberica-vm-openjdk${JAVA_VERSION}-${LIBERICA_NIK_VERSION}-linux-${LIBERICA_NIK_ARCHITECTURE}.tar.gz     && wget --no-verbose --output-document=liberica-nik.tar.gz "${LIBERICA_NIK_PKG}"         && echo "Checking Liberica NIK download hash"     && if [ "${ARCHITECTURE}" = "amd64" ]; then LIBERICA_NIK_DOWNLOAD_SHA256="${LIBERICA_NIK_AMD64_DOWNLOAD_SHA256}"; fi     && if [ "${ARCHITECTURE}" = "arm64" ]; then LIBERICA_NIK_DOWNLOAD_SHA256="${LIBERICA_NIK_AARCH64_DOWNLOAD_SHA256}"; fi     && echo "${LIBERICA_NIK_DOWNLOAD_SHA256} *liberica-nik.tar.gz" | sha256sum --check -         && echo "Installing Liberica NIK"     && mkdir "${JAVA_HOME}"     && tar --extract --gunzip --file liberica-nik.tar.gz --strip-components=1 --directory "${JAVA_HOME}"     && rm liberica-nik.tar.gz     && for bin in "$JAVA_HOME/bin/"*; do         base="$(basename "$bin")";         [ ! -e "/usr/bin/$base" ];         update-alternatives --install "/usr/bin/${base}" "${base}" "${bin}" 1;     done         && echo "Testing Liberica NIK installation"     && java --version     && javac --version     && native-image --version # buildkit
# Thu, 10 Dec 2026 19:25:24 GMT
ENV GRADLE_VERSION=9.9.4
# Thu, 10 Dec 2026 19:25:24 GMT
ARG GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
# Thu, 10 Dec 2026 19:25:26 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Thu, 10 Dec 2026 19:25:26 GMT
USER gradle
# Thu, 10 Dec 2026 19:25:27 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Thu, 10 Dec 2026 19:25:27 GMT
USER root
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f7f3b7963a44cdb828879585c8e3d3689a8404aa285a62673d0ad2c07bde3620`  
		Last Modified: Thu, 10 Dec 2026 19:26:03 GMT  
		Size: 1.3 KB (1286 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0f39f652f02ee8e4ba954469e1dae627386b7c0b7b0c0a60ac796f641bb00066`  
		Last Modified: Thu, 10 Dec 2026 19:26:10 GMT  
		Size: 157.2 MB (157152918 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:10f8f1eba3b6ac3f2dce900846e6d60390e05f9a14691b81efa2b52f51333b1e`  
		Last Modified: Thu, 10 Dec 2026 19:26:13 GMT  
		Size: 302.5 MB (302485025 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:168f4d40b9e23ddda83a3800dc24aaeb9242a478b8dc0e47beeb70dd7ebdad95`  
		Last Modified: Thu, 10 Dec 2026 19:26:10 GMT  
		Size: 135.0 MB (134971315 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fa7e3e9afcc56d7020be015bf64b223978f43520d5560e66c6733c6b03453330`  
		Last Modified: Thu, 10 Dec 2026 19:26:04 GMT  
		Size: 25.6 KB (25615 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk17-graal-noble` - unknown; unknown

```console
$ docker pull gradle@sha256:e1baef65d10ffa14ba36089051542136568b8c308eb08e68bd5ec8dfda7333cf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **9.1 MB (9088623 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e34d393ecee6f661af13763b8bfac1df68189831d9c0a5fdee677acf0380a505`

```dockerfile
```

-	Layers:
	-	`sha256:c10e3bac58445bf926f0c5c3c7bdce099f4fb8f83a18e5e8d86f54942671b205`  
		Last Modified: Thu, 10 Dec 2026 19:26:03 GMT  
		Size: 9.1 MB (9060190 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:405d4ef201104c02203df3fbcf4d59d985546438a645c78828bc336deaece93c`  
		Last Modified: Thu, 10 Dec 2026 19:26:03 GMT  
		Size: 28.4 KB (28433 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:9-jdk17-graal-noble` - linux; arm64 variant v8

```console
$ docker pull gradle@sha256:33f6f3c5ceb353b0eb0edcb767b9675a2688d4163367178eb3b844af031849e8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **612.8 MB (612843721 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0556da01d8ed152e34a340699b0e6b128b1f0b5935f4a3da4573b8a4958b73e5`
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
# Thu, 10 Dec 2026 20:13:42 GMT
CMD ["gradle"]
# Thu, 10 Dec 2026 20:13:42 GMT
ENV GRADLE_HOME=/opt/gradle
# Thu, 10 Dec 2026 20:13:42 GMT
RUN set -o errexit -o nounset     && echo "Renaming ubuntu user and group to gradle"     && groupmod --new-name gradle ubuntu     && mkdir /home/gradle     && usermod --login gradle --home /home/gradle --groups gradle ubuntu     && chown gradle /home/gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Thu, 10 Dec 2026 20:13:42 GMT
VOLUME [/home/gradle/.gradle]
# Thu, 10 Dec 2026 20:13:42 GMT
WORKDIR /home/gradle
# Thu, 10 Dec 2026 20:14:13 GMT
RUN set -o errexit -o nounset     && export DEBIAN_FRONTEND=noninteractive     && apt-get update     && apt-get install --yes --no-install-recommends         make         curl         wget         tar                 binutils         ca-certificates         fontconfig         locales         p11-kit         tzdata         unzip                 gcc         libc-dev         libz-dev         zlib1g-dev                 brz         git         git-lfs         mercurial         openssh-client         subversion     && rm --recursive --force /var/lib/apt/lists/*         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which brz     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Thu, 10 Dec 2026 20:14:13 GMT
ENV JAVA_HOME=/opt/java/graalvm
# Thu, 10 Dec 2026 20:14:13 GMT
ENV JAVA_VERSION=17.0.21.1+6
# Thu, 10 Dec 2026 20:14:22 GMT
RUN set -o errexit -o nounset     && mkdir /opt/java         && echo "Downloading Liberica NIK"     && LIBERICA_NIK_AMD64_DOWNLOAD_SHA256=f7869177d988464665c75beb697fce7974f50ff7c64981b6f8fb2c44fcdd8eeb     && LIBERICA_NIK_AARCH64_DOWNLOAD_SHA256=1df799cc78ee30142cbaaedde353cd5f3a7649d49a7de843d2599ff64db7a00b     && ARCHITECTURE=$(dpkg --print-architecture)     && if [ "${ARCHITECTURE}" = "amd64" ]; then LIBERICA_NIK_ARCHITECTURE=amd64; fi     && if [ "${ARCHITECTURE}" = "arm64" ]; then LIBERICA_NIK_ARCHITECTURE=aarch64; fi     && LIBERICA_NIK_RELEASE_TAG=23.0.14.1+1-17.0.21.1+6     && LIBERICA_NIK_VERSION=23.0.14.1+1     && LIBERICA_NIK_PKG=https://github.com/bell-sw/LibericaNIK/releases/download/${LIBERICA_NIK_RELEASE_TAG}/bellsoft-liberica-vm-openjdk${JAVA_VERSION}-${LIBERICA_NIK_VERSION}-linux-${LIBERICA_NIK_ARCHITECTURE}.tar.gz     && wget --no-verbose --output-document=liberica-nik.tar.gz "${LIBERICA_NIK_PKG}"         && echo "Checking Liberica NIK download hash"     && if [ "${ARCHITECTURE}" = "amd64" ]; then LIBERICA_NIK_DOWNLOAD_SHA256="${LIBERICA_NIK_AMD64_DOWNLOAD_SHA256}"; fi     && if [ "${ARCHITECTURE}" = "arm64" ]; then LIBERICA_NIK_DOWNLOAD_SHA256="${LIBERICA_NIK_AARCH64_DOWNLOAD_SHA256}"; fi     && echo "${LIBERICA_NIK_DOWNLOAD_SHA256} *liberica-nik.tar.gz" | sha256sum --check -         && echo "Installing Liberica NIK"     && mkdir "${JAVA_HOME}"     && tar --extract --gunzip --file liberica-nik.tar.gz --strip-components=1 --directory "${JAVA_HOME}"     && rm liberica-nik.tar.gz     && for bin in "$JAVA_HOME/bin/"*; do         base="$(basename "$bin")";         [ ! -e "/usr/bin/$base" ];         update-alternatives --install "/usr/bin/${base}" "${base}" "${bin}" 1;     done         && echo "Testing Liberica NIK installation"     && java --version     && javac --version     && native-image --version # buildkit
# Thu, 10 Dec 2026 20:14:22 GMT
ENV GRADLE_VERSION=9.9.4
# Thu, 10 Dec 2026 20:14:22 GMT
ARG GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
# Thu, 10 Dec 2026 20:14:24 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Thu, 10 Dec 2026 20:14:24 GMT
USER gradle
# Thu, 10 Dec 2026 20:14:25 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Thu, 10 Dec 2026 20:14:25 GMT
USER root
```

-	Layers:
	-	`sha256:4cd80df08cb20bc30affe4e10c7bc9f4298d8c668c6f5bf56444a8caa3bfc0cc`  
		Last Modified: Mon, 23 Nov 2026 11:43:34 GMT  
		Size: 29.0 MB (28964379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a1d4305bc87e5e4fe74f540309913e27b2ac3bafd459618b9cf9c5d00c22b5d3`  
		Last Modified: Thu, 10 Dec 2026 20:14:58 GMT  
		Size: 1.3 KB (1287 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1e776522e846241cbebb97f4b05b3b85397a76684f19b937b3def4c908bc01e2`  
		Last Modified: Thu, 10 Dec 2026 20:15:06 GMT  
		Size: 151.9 MB (151868544 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ab20559c6048bf456422e61c8ef6509f7446c32c4ea30906ab482b9a46585e59`  
		Last Modified: Thu, 10 Dec 2026 20:15:09 GMT  
		Size: 297.0 MB (297008840 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e7fbc31bc8f8332ebe0b6c697df8f31ecb6f177c8999d9a9bf812b2c056c888f`  
		Last Modified: Thu, 10 Dec 2026 20:15:06 GMT  
		Size: 135.0 MB (134971297 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b15fe06f4de2cbfa3e30c1c0dc18786c3358b06774fa4b0b24c95b770ec35d4e`  
		Last Modified: Thu, 10 Dec 2026 20:15:00 GMT  
		Size: 29.3 KB (29342 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk17-graal-noble` - unknown; unknown

```console
$ docker pull gradle@sha256:dac9357cdf0f7eafd23902c4d38e2ba77736d5a8f084e17ab485fb8e611d406b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **9.1 MB (9108846 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6bb018179f2766a2ac2b4b1a31896fe752ec9c9b149159969052290e6eaaa6e9`

```dockerfile
```

-	Layers:
	-	`sha256:bcfc2078386582fea613faeb52c1f3aec7bdca86b7ec998afe35dae81d9f21a3`  
		Last Modified: Thu, 10 Dec 2026 20:14:59 GMT  
		Size: 9.1 MB (9080249 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d9e1ac7c0aecc6ec20568898ba6838adc50c718df311d381e3d3bc3cd315005f`  
		Last Modified: Thu, 10 Dec 2026 20:14:58 GMT  
		Size: 28.6 KB (28597 bytes)  
		MIME: application/vnd.in-toto+json
