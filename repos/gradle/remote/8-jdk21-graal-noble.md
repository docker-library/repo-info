## `gradle:8-jdk21-graal-noble`

```console
$ docker pull gradle@sha256:dee2e6fe9826b279b6f91775dba15d453bd823cef5840b0dd3ee8443602a0e2a
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `gradle:8-jdk21-graal-noble` - linux; amd64

```console
$ docker pull gradle@sha256:bf11d3a95c97224b14f0929ac0f2fc6ee787d3fc4cdf6b101e2febfa569cdce4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **641.7 MB (641744417 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:9d5d952dce8cc3239a9c31746feeda9be1db681dd1bac9ddaa16f9ce84aaf50c`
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
# Thu, 10 Dec 2026 19:25:43 GMT
CMD ["gradle"]
# Thu, 10 Dec 2026 19:25:43 GMT
ENV GRADLE_HOME=/opt/gradle
# Thu, 10 Dec 2026 19:25:43 GMT
RUN set -o errexit -o nounset     && echo "Renaming ubuntu user and group to gradle"     && groupmod --new-name gradle ubuntu     && mkdir /home/gradle     && usermod --login gradle --home /home/gradle --groups gradle ubuntu     && chown gradle /home/gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Thu, 10 Dec 2026 19:25:43 GMT
VOLUME [/home/gradle/.gradle]
# Thu, 10 Dec 2026 19:25:43 GMT
WORKDIR /home/gradle
# Thu, 10 Dec 2026 19:26:10 GMT
RUN set -o errexit -o nounset     && export DEBIAN_FRONTEND=noninteractive     && apt-get update     && apt-get install --yes --no-install-recommends         make         curl         wget         tar                 binutils         ca-certificates         fontconfig         locales         p11-kit         tzdata         unzip                 gcc         libc-dev         libz-dev         zlib1g-dev                 brz         git         git-lfs         mercurial         openssh-client         subversion     && rm --recursive --force /var/lib/apt/lists/*         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which brz     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Thu, 10 Dec 2026 19:26:10 GMT
ENV JAVA_HOME=/opt/java/graalvm
# Thu, 10 Dec 2026 19:26:10 GMT
ENV JAVA_VERSION=21.0.13.1+6
# Thu, 10 Dec 2026 19:26:21 GMT
RUN set -o errexit -o nounset     && mkdir /opt/java         && echo "Downloading Liberica NIK"     && LIBERICA_NIK_AMD64_DOWNLOAD_SHA256=a7fbd4c852ef16c870b586660871badea8bd213941ab6c50ced344c181644820     && LIBERICA_NIK_AARCH64_DOWNLOAD_SHA256=60e8a75e2298ebd0b9580b026387a3071ef5d7a0ca786ec3480c29f9ce19069c     && ARCHITECTURE=$(dpkg --print-architecture)     && if [ "${ARCHITECTURE}" = "amd64" ]; then LIBERICA_NIK_ARCHITECTURE=amd64; fi     && if [ "${ARCHITECTURE}" = "arm64" ]; then LIBERICA_NIK_ARCHITECTURE=aarch64; fi     && LIBERICA_NIK_RELEASE_TAG=23.1.13.1+1-21.0.13.1+6     && LIBERICA_NIK_VERSION=23.1.13.1+1     && LIBERICA_NIK_PKG=https://github.com/bell-sw/LibericaNIK/releases/download/${LIBERICA_NIK_RELEASE_TAG}/bellsoft-liberica-vm-openjdk${JAVA_VERSION}-${LIBERICA_NIK_VERSION}-linux-${LIBERICA_NIK_ARCHITECTURE}.tar.gz     && wget --no-verbose --output-document=liberica-nik.tar.gz "${LIBERICA_NIK_PKG}"         && echo "Checking Liberica NIK download hash"     && if [ "${ARCHITECTURE}" = "amd64" ]; then LIBERICA_NIK_DOWNLOAD_SHA256="${LIBERICA_NIK_AMD64_DOWNLOAD_SHA256}"; fi     && if [ "${ARCHITECTURE}" = "arm64" ]; then LIBERICA_NIK_DOWNLOAD_SHA256="${LIBERICA_NIK_AARCH64_DOWNLOAD_SHA256}"; fi     && echo "${LIBERICA_NIK_DOWNLOAD_SHA256} *liberica-nik.tar.gz" | sha256sum --check -         && echo "Installing Liberica NIK"     && mkdir "${JAVA_HOME}"     && tar --extract --gunzip --file liberica-nik.tar.gz --strip-components=1 --directory "${JAVA_HOME}"     && rm liberica-nik.tar.gz     && for bin in "$JAVA_HOME/bin/"*; do         base="$(basename "$bin")";         [ ! -e "/usr/bin/$base" ];         update-alternatives --install "/usr/bin/${base}" "${base}" "${bin}" 1;     done         && echo "Testing Liberica NIK installation"     && java --version     && javac --version     && native-image --version # buildkit
# Thu, 10 Dec 2026 19:26:21 GMT
ENV GRADLE_VERSION=8.14.9
# Thu, 10 Dec 2026 19:26:21 GMT
ARG GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
# Thu, 10 Dec 2026 19:26:24 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Thu, 10 Dec 2026 19:26:24 GMT
USER gradle
# Thu, 10 Dec 2026 19:26:24 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Thu, 10 Dec 2026 19:26:24 GMT
USER root
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:31e833ab70c2e3369426d3552ea10b8ba5e50c3d0484ba2c5fd1d8216e002d05`  
		Last Modified: Thu, 10 Dec 2026 19:26:57 GMT  
		Size: 1.3 KB (1286 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e5567f356463f05455257fa0dabe549d96918fca7feb3eefcf0c79c4fd42024e`  
		Last Modified: Thu, 10 Dec 2026 19:27:05 GMT  
		Size: 157.2 MB (157152213 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8bbe80f596381e75b4332f0fe5ef84f549b1b3097bea0ca28e830c63edc47ccc`  
		Last Modified: Thu, 10 Dec 2026 19:27:08 GMT  
		Size: 317.8 MB (317829436 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5729c988e71992965ed0710ac2bb03de3a99780e46b75d7ef522f72270d255fb`  
		Last Modified: Thu, 10 Dec 2026 19:27:04 GMT  
		Size: 136.9 MB (136912728 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:351cc747d25c0040220c8cc433597a384d94a4af7e5ae8112e52ba9c9a8d3ded`  
		Last Modified: Thu, 10 Dec 2026 19:26:58 GMT  
		Size: 54.9 KB (54901 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:8-jdk21-graal-noble` - unknown; unknown

```console
$ docker pull gradle@sha256:b0ccc6207b348e2311b8772dd543a137b5b9b00120dca642b60e9521763162f4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **9.0 MB (9047319 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:72822f48114b468920241a5d16fd101f75a0599839b274498573409561eac073`

```dockerfile
```

-	Layers:
	-	`sha256:82a705641c7cbe748c9e296ff3303701889d83fbabcd06b83edf54595addc3dd`  
		Last Modified: Thu, 10 Dec 2026 19:26:58 GMT  
		Size: 9.0 MB (9014459 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:44189babf18c8775013e52c03c0c739a57605084c6d5a93e3755aaace20ceef4`  
		Last Modified: Thu, 10 Dec 2026 19:26:57 GMT  
		Size: 32.9 KB (32860 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:8-jdk21-graal-noble` - linux; arm64 variant v8

```console
$ docker pull gradle@sha256:c6781c9353cdc6b46fd3bbd99382a809010579748e680e18cf52eca2b626c56c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **621.5 MB (621525498 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:49679baa7cc5cab4b0eb27d1d9ecc3e48591f7bc9a72a5354fbdb6a8413b1ce8`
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
# Wed, 16 Dec 2026 02:36:56 GMT
CMD ["gradle"]
# Wed, 16 Dec 2026 02:36:56 GMT
ENV GRADLE_HOME=/opt/gradle
# Wed, 16 Dec 2026 02:36:56 GMT
RUN set -o errexit -o nounset     && echo "Renaming ubuntu user and group to gradle"     && groupmod --new-name gradle ubuntu     && mkdir /home/gradle     && usermod --login gradle --home /home/gradle --groups gradle ubuntu     && chown gradle /home/gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Wed, 16 Dec 2026 02:36:56 GMT
VOLUME [/home/gradle/.gradle]
# Wed, 16 Dec 2026 02:36:56 GMT
WORKDIR /home/gradle
# Wed, 16 Dec 2026 02:37:23 GMT
RUN set -o errexit -o nounset     && export DEBIAN_FRONTEND=noninteractive     && apt-get update     && apt-get install --yes --no-install-recommends         make         curl         wget         tar                 binutils         ca-certificates         fontconfig         locales         p11-kit         tzdata         unzip                 gcc         libc-dev         libz-dev         zlib1g-dev                 brz         git         git-lfs         mercurial         openssh-client         subversion     && rm --recursive --force /var/lib/apt/lists/*         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which brz     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Wed, 16 Dec 2026 02:37:23 GMT
ENV JAVA_HOME=/opt/java/graalvm
# Wed, 16 Dec 2026 02:37:23 GMT
ENV JAVA_VERSION=21.0.13.1+6
# Wed, 16 Dec 2026 02:37:35 GMT
RUN set -o errexit -o nounset     && mkdir /opt/java         && echo "Downloading Liberica NIK"     && LIBERICA_NIK_AMD64_DOWNLOAD_SHA256=a7fbd4c852ef16c870b586660871badea8bd213941ab6c50ced344c181644820     && LIBERICA_NIK_AARCH64_DOWNLOAD_SHA256=60e8a75e2298ebd0b9580b026387a3071ef5d7a0ca786ec3480c29f9ce19069c     && ARCHITECTURE=$(dpkg --print-architecture)     && if [ "${ARCHITECTURE}" = "amd64" ]; then LIBERICA_NIK_ARCHITECTURE=amd64; fi     && if [ "${ARCHITECTURE}" = "arm64" ]; then LIBERICA_NIK_ARCHITECTURE=aarch64; fi     && LIBERICA_NIK_RELEASE_TAG=23.1.13.1+1-21.0.13.1+6     && LIBERICA_NIK_VERSION=23.1.13.1+1     && LIBERICA_NIK_PKG=https://github.com/bell-sw/LibericaNIK/releases/download/${LIBERICA_NIK_RELEASE_TAG}/bellsoft-liberica-vm-openjdk${JAVA_VERSION}-${LIBERICA_NIK_VERSION}-linux-${LIBERICA_NIK_ARCHITECTURE}.tar.gz     && wget --no-verbose --output-document=liberica-nik.tar.gz "${LIBERICA_NIK_PKG}"         && echo "Checking Liberica NIK download hash"     && if [ "${ARCHITECTURE}" = "amd64" ]; then LIBERICA_NIK_DOWNLOAD_SHA256="${LIBERICA_NIK_AMD64_DOWNLOAD_SHA256}"; fi     && if [ "${ARCHITECTURE}" = "arm64" ]; then LIBERICA_NIK_DOWNLOAD_SHA256="${LIBERICA_NIK_AARCH64_DOWNLOAD_SHA256}"; fi     && echo "${LIBERICA_NIK_DOWNLOAD_SHA256} *liberica-nik.tar.gz" | sha256sum --check -         && echo "Installing Liberica NIK"     && mkdir "${JAVA_HOME}"     && tar --extract --gunzip --file liberica-nik.tar.gz --strip-components=1 --directory "${JAVA_HOME}"     && rm liberica-nik.tar.gz     && for bin in "$JAVA_HOME/bin/"*; do         base="$(basename "$bin")";         [ ! -e "/usr/bin/$base" ];         update-alternatives --install "/usr/bin/${base}" "${base}" "${bin}" 1;     done         && echo "Testing Liberica NIK installation"     && java --version     && javac --version     && native-image --version # buildkit
# Wed, 16 Dec 2026 02:37:35 GMT
ENV GRADLE_VERSION=8.14.9
# Wed, 16 Dec 2026 02:37:35 GMT
ARG GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
# Wed, 16 Dec 2026 02:37:38 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Wed, 16 Dec 2026 02:37:38 GMT
USER gradle
# Wed, 16 Dec 2026 02:37:39 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Wed, 16 Dec 2026 02:37:39 GMT
USER root
```

-	Layers:
	-	`sha256:db78941d81a270f80f15ffc644e865daabc6aad876ce406accb07346f1eebd5d`  
		Last Modified: Mon, 14 Dec 2026 22:16:04 GMT  
		Size: 29.0 MB (28967716 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cda666f2c9b4d6479e4dcfc9dc43e05abfe31a64478b55e4c66ef7c9b7e80a03`  
		Last Modified: Wed, 16 Dec 2026 02:38:48 GMT  
		Size: 1.3 KB (1285 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4a2de7fc2442d7eed6b7bba3f6686a919ca71f94d55b2f7dafd4cc2b1d4f6e09`  
		Last Modified: Wed, 16 Dec 2026 02:38:57 GMT  
		Size: 143.5 MB (143479660 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:052371f1bd1492459695c9722cfb30124ba57e7933660837910fa1e59d487150`  
		Last Modified: Wed, 16 Dec 2026 02:39:01 GMT  
		Size: 312.1 MB (312104554 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:54da1f7629eea2eb3bbf3d8cb79fd5c43eed617065959b878096154715d1ee63`  
		Last Modified: Wed, 16 Dec 2026 02:38:57 GMT  
		Size: 136.9 MB (136912729 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b187854100e1b1784be13c0c5b1da0323cf837e4d990f7c4fa6a2b02385bb095`  
		Last Modified: Wed, 16 Dec 2026 02:38:49 GMT  
		Size: 59.5 KB (59522 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:8-jdk21-graal-noble` - unknown; unknown

```console
$ docker pull gradle@sha256:938dbcf2700049056c63f4ce3bb5eef76cf820b5bf9791af4d5e526e0a7ddd6f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **9.3 MB (9252330 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7346b841c421c11b6ad59aa60ebd3907f876598eb2200403e9b6657e9e78f5d9`

```dockerfile
```

-	Layers:
	-	`sha256:4e331c082a1404a404c4ba9ee9c03b54e3b617927ca880a753fed33476c30ab4`  
		Last Modified: Wed, 16 Dec 2026 02:38:48 GMT  
		Size: 9.2 MB (9219138 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:31d9ca858b08f778a64db6f0400969c886c3083bd982bccfb53b9db39da325ab`  
		Last Modified: Wed, 16 Dec 2026 02:38:48 GMT  
		Size: 33.2 KB (33192 bytes)  
		MIME: application/vnd.in-toto+json
