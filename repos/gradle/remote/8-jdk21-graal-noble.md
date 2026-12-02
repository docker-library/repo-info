## `gradle:8-jdk21-graal-noble`

```console
$ docker pull gradle@sha256:138ab6eea177dc3d94975cac33f3b33cbe285290863a6dc14d59d632fe34eb8c
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `gradle:8-jdk21-graal-noble` - linux; amd64

```console
$ docker pull gradle@sha256:e832ef92fa502a38b355511c30629b5166caeb8c2ac758a9dbfa14f3c7ca98bd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **638.0 MB (638042388 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:babcffa888860ed1c4461f005a2955cce98bdac22cd6765263efd7956ab715d2`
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
# Wed, 02 Dec 2026 05:10:54 GMT
CMD ["gradle"]
# Wed, 02 Dec 2026 05:10:54 GMT
ENV GRADLE_HOME=/opt/gradle
# Wed, 02 Dec 2026 05:10:54 GMT
RUN set -o errexit -o nounset     && echo "Renaming ubuntu user and group to gradle"     && groupmod --new-name gradle ubuntu     && mkdir /home/gradle     && usermod --login gradle --home /home/gradle --groups gradle ubuntu     && chown gradle /home/gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Wed, 02 Dec 2026 05:10:54 GMT
VOLUME [/home/gradle/.gradle]
# Wed, 02 Dec 2026 05:10:54 GMT
WORKDIR /home/gradle
# Wed, 02 Dec 2026 05:11:18 GMT
RUN set -o errexit -o nounset     && export DEBIAN_FRONTEND=noninteractive     && apt-get update     && apt-get install --yes --no-install-recommends         make         curl         wget         tar                 binutils         ca-certificates         fontconfig         locales         p11-kit         tzdata         unzip                 gcc         libc-dev         libz-dev         zlib1g-dev                 brz         git         git-lfs         mercurial         openssh-client         subversion     && rm --recursive --force /var/lib/apt/lists/*         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which brz     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Wed, 02 Dec 2026 05:11:18 GMT
ENV JAVA_HOME=/opt/java/graalvm
# Wed, 02 Dec 2026 05:11:18 GMT
ENV JAVA_VERSION=21.0.13.1+6
# Wed, 02 Dec 2026 05:11:28 GMT
RUN set -o errexit -o nounset     && mkdir /opt/java         && echo "Downloading Liberica NIK"     && LIBERICA_NIK_AMD64_DOWNLOAD_SHA256=a7fbd4c852ef16c870b586660871badea8bd213941ab6c50ced344c181644820     && LIBERICA_NIK_AARCH64_DOWNLOAD_SHA256=60e8a75e2298ebd0b9580b026387a3071ef5d7a0ca786ec3480c29f9ce19069c     && ARCHITECTURE=$(dpkg --print-architecture)     && if [ "${ARCHITECTURE}" = "amd64" ]; then LIBERICA_NIK_ARCHITECTURE=amd64; fi     && if [ "${ARCHITECTURE}" = "arm64" ]; then LIBERICA_NIK_ARCHITECTURE=aarch64; fi     && LIBERICA_NIK_RELEASE_TAG=23.1.13.1+1-21.0.13.1+6     && LIBERICA_NIK_VERSION=23.1.13.1+1     && LIBERICA_NIK_PKG=https://github.com/bell-sw/LibericaNIK/releases/download/${LIBERICA_NIK_RELEASE_TAG}/bellsoft-liberica-vm-openjdk${JAVA_VERSION}-${LIBERICA_NIK_VERSION}-linux-${LIBERICA_NIK_ARCHITECTURE}.tar.gz     && wget --no-verbose --output-document=liberica-nik.tar.gz "${LIBERICA_NIK_PKG}"         && echo "Checking Liberica NIK download hash"     && if [ "${ARCHITECTURE}" = "amd64" ]; then LIBERICA_NIK_DOWNLOAD_SHA256="${LIBERICA_NIK_AMD64_DOWNLOAD_SHA256}"; fi     && if [ "${ARCHITECTURE}" = "arm64" ]; then LIBERICA_NIK_DOWNLOAD_SHA256="${LIBERICA_NIK_AARCH64_DOWNLOAD_SHA256}"; fi     && echo "${LIBERICA_NIK_DOWNLOAD_SHA256} *liberica-nik.tar.gz" | sha256sum --check -         && echo "Installing Liberica NIK"     && mkdir "${JAVA_HOME}"     && tar --extract --gunzip --file liberica-nik.tar.gz --strip-components=1 --directory "${JAVA_HOME}"     && rm liberica-nik.tar.gz     && for bin in "$JAVA_HOME/bin/"*; do         base="$(basename "$bin")";         [ ! -e "/usr/bin/$base" ];         update-alternatives --install "/usr/bin/${base}" "${base}" "${bin}" 1;     done         && echo "Testing Liberica NIK installation"     && java --version     && javac --version     && native-image --version # buildkit
# Wed, 02 Dec 2026 05:11:28 GMT
ENV GRADLE_VERSION=8.14.8
# Wed, 02 Dec 2026 05:11:28 GMT
ARG GRADLE_DOWNLOAD_SHA256=94da89692fc3ca6d2d0ce6bb48548762ea0f1897ba444286f5c7f3759c7af651
# Wed, 02 Dec 2026 05:11:31 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=94da89692fc3ca6d2d0ce6bb48548762ea0f1897ba444286f5c7f3759c7af651
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Wed, 02 Dec 2026 05:11:31 GMT
USER gradle
# Wed, 02 Dec 2026 05:11:31 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=94da89692fc3ca6d2d0ce6bb48548762ea0f1897ba444286f5c7f3759c7af651
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Wed, 02 Dec 2026 05:11:31 GMT
USER root
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0bff36f748b9e840b8968c666409957513f8f82df01367d1cc64ed370e0e9923`  
		Last Modified: Wed, 02 Dec 2026 05:12:03 GMT  
		Size: 1.3 KB (1285 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:94e1d5e3b6bb36a3a9a58ece8fa75b4a6756eec0954b7d13dc473c7f5e12d3d1`  
		Last Modified: Wed, 02 Dec 2026 05:12:11 GMT  
		Size: 150.9 MB (150863481 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aab7ac1a87ec703e13fc1fea5ec6dd183ecaca7d1ff4f3d74a8f341166ba700b`  
		Last Modified: Wed, 02 Dec 2026 05:12:13 GMT  
		Size: 317.8 MB (317829557 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5670fdfbfc5451d355d031bc03b3e7ee57745f157bbd02a3be1d8dda12ed5ae1`  
		Last Modified: Wed, 02 Dec 2026 05:12:10 GMT  
		Size: 139.5 MB (139499311 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:af23e4618c14f243878a9886e1bbc73154d16a5042b42d8ce91598ba5d35b9f8`  
		Last Modified: Wed, 02 Dec 2026 05:12:04 GMT  
		Size: 54.9 KB (54901 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:8-jdk21-graal-noble` - unknown; unknown

```console
$ docker pull gradle@sha256:d5b33714a8728afe2f84e0a4e954be836c2f704ce4430f65063e732d6d216513
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **9.0 MB (9047319 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6a6c8d00f8116955ca7847e91f5356def37489cd596359486dfc4841c0f3181a`

```dockerfile
```

-	Layers:
	-	`sha256:be25c897e1b0ee6bace54e67b5ebe1323fcedebfc54ceca1630a0ec98f14cdda`  
		Last Modified: Wed, 02 Dec 2026 05:12:04 GMT  
		Size: 9.0 MB (9014459 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:08a375170d1dfe7cd4556f20859f8beb620882cc0cc4b3a386c945422e7ae14a`  
		Last Modified: Wed, 02 Dec 2026 05:12:03 GMT  
		Size: 32.9 KB (32860 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:8-jdk21-graal-noble` - linux; arm64 variant v8

```console
$ docker pull gradle@sha256:89cadc2e37bc5d59f8815035f07aa4fb61ab10dd8c88ce89b005b016be6c1f75
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **626.4 MB (626441969 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:70660cb45b13b24e509d4929628da815db22014db065350163efdb972e9ec634`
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
# Wed, 02 Dec 2026 05:10:49 GMT
CMD ["gradle"]
# Wed, 02 Dec 2026 05:10:49 GMT
ENV GRADLE_HOME=/opt/gradle
# Wed, 02 Dec 2026 05:10:49 GMT
RUN set -o errexit -o nounset     && echo "Renaming ubuntu user and group to gradle"     && groupmod --new-name gradle ubuntu     && mkdir /home/gradle     && usermod --login gradle --home /home/gradle --groups gradle ubuntu     && chown gradle /home/gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Wed, 02 Dec 2026 05:10:49 GMT
VOLUME [/home/gradle/.gradle]
# Wed, 02 Dec 2026 05:10:49 GMT
WORKDIR /home/gradle
# Wed, 02 Dec 2026 05:11:15 GMT
RUN set -o errexit -o nounset     && export DEBIAN_FRONTEND=noninteractive     && apt-get update     && apt-get install --yes --no-install-recommends         make         curl         wget         tar                 binutils         ca-certificates         fontconfig         locales         p11-kit         tzdata         unzip                 gcc         libc-dev         libz-dev         zlib1g-dev                 brz         git         git-lfs         mercurial         openssh-client         subversion     && rm --recursive --force /var/lib/apt/lists/*         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which brz     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Wed, 02 Dec 2026 05:11:15 GMT
ENV JAVA_HOME=/opt/java/graalvm
# Wed, 02 Dec 2026 05:11:15 GMT
ENV JAVA_VERSION=21.0.13.1+6
# Wed, 02 Dec 2026 05:11:28 GMT
RUN set -o errexit -o nounset     && mkdir /opt/java         && echo "Downloading Liberica NIK"     && LIBERICA_NIK_AMD64_DOWNLOAD_SHA256=a7fbd4c852ef16c870b586660871badea8bd213941ab6c50ced344c181644820     && LIBERICA_NIK_AARCH64_DOWNLOAD_SHA256=60e8a75e2298ebd0b9580b026387a3071ef5d7a0ca786ec3480c29f9ce19069c     && ARCHITECTURE=$(dpkg --print-architecture)     && if [ "${ARCHITECTURE}" = "amd64" ]; then LIBERICA_NIK_ARCHITECTURE=amd64; fi     && if [ "${ARCHITECTURE}" = "arm64" ]; then LIBERICA_NIK_ARCHITECTURE=aarch64; fi     && LIBERICA_NIK_RELEASE_TAG=23.1.13.1+1-21.0.13.1+6     && LIBERICA_NIK_VERSION=23.1.13.1+1     && LIBERICA_NIK_PKG=https://github.com/bell-sw/LibericaNIK/releases/download/${LIBERICA_NIK_RELEASE_TAG}/bellsoft-liberica-vm-openjdk${JAVA_VERSION}-${LIBERICA_NIK_VERSION}-linux-${LIBERICA_NIK_ARCHITECTURE}.tar.gz     && wget --no-verbose --output-document=liberica-nik.tar.gz "${LIBERICA_NIK_PKG}"         && echo "Checking Liberica NIK download hash"     && if [ "${ARCHITECTURE}" = "amd64" ]; then LIBERICA_NIK_DOWNLOAD_SHA256="${LIBERICA_NIK_AMD64_DOWNLOAD_SHA256}"; fi     && if [ "${ARCHITECTURE}" = "arm64" ]; then LIBERICA_NIK_DOWNLOAD_SHA256="${LIBERICA_NIK_AARCH64_DOWNLOAD_SHA256}"; fi     && echo "${LIBERICA_NIK_DOWNLOAD_SHA256} *liberica-nik.tar.gz" | sha256sum --check -         && echo "Installing Liberica NIK"     && mkdir "${JAVA_HOME}"     && tar --extract --gunzip --file liberica-nik.tar.gz --strip-components=1 --directory "${JAVA_HOME}"     && rm liberica-nik.tar.gz     && for bin in "$JAVA_HOME/bin/"*; do         base="$(basename "$bin")";         [ ! -e "/usr/bin/$base" ];         update-alternatives --install "/usr/bin/${base}" "${base}" "${bin}" 1;     done         && echo "Testing Liberica NIK installation"     && java --version     && javac --version     && native-image --version # buildkit
# Wed, 02 Dec 2026 05:11:28 GMT
ENV GRADLE_VERSION=8.14.8
# Wed, 02 Dec 2026 05:11:28 GMT
ARG GRADLE_DOWNLOAD_SHA256=94da89692fc3ca6d2d0ce6bb48548762ea0f1897ba444286f5c7f3759c7af651
# Wed, 02 Dec 2026 05:11:31 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=94da89692fc3ca6d2d0ce6bb48548762ea0f1897ba444286f5c7f3759c7af651
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Wed, 02 Dec 2026 05:11:31 GMT
USER gradle
# Wed, 02 Dec 2026 05:11:31 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=94da89692fc3ca6d2d0ce6bb48548762ea0f1897ba444286f5c7f3759c7af651
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Wed, 02 Dec 2026 05:11:31 GMT
USER root
```

-	Layers:
	-	`sha256:4cd80df08cb20bc30affe4e10c7bc9f4298d8c668c6f5bf56444a8caa3bfc0cc`  
		Last Modified: Mon, 23 Nov 2026 11:43:34 GMT  
		Size: 29.0 MB (28964379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5ce6957f77d3234dc9128b6542eb292d094df5bb13440c6dae00157075e4642a`  
		Last Modified: Wed, 02 Dec 2026 05:12:05 GMT  
		Size: 1.3 KB (1285 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1c823e8c1c4a465d3c9eb48e54bee65099757f672cdabd4e990b51817adf4c8f`  
		Last Modified: Wed, 02 Dec 2026 05:12:12 GMT  
		Size: 145.8 MB (145812865 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:feec7d1b565ecc29a47ab992bb9543c1e76eb2eb98aa152071da14f9c20d74f0`  
		Last Modified: Wed, 02 Dec 2026 05:12:14 GMT  
		Size: 312.1 MB (312104579 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:11bfcd48272242edf4f1bb7e4682a154b0dff0ed6eac237e41bd988d5fe5ae4b`  
		Last Modified: Wed, 02 Dec 2026 05:12:12 GMT  
		Size: 139.5 MB (139499311 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:056576e8c3dea368fac994685271f17f8c6d36c02e857676f448a1a68483a3c0`  
		Last Modified: Wed, 02 Dec 2026 05:12:06 GMT  
		Size: 59.5 KB (59518 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:8-jdk21-graal-noble` - unknown; unknown

```console
$ docker pull gradle@sha256:ddd8484a8fd2d956be48a22d53b0825e27b8534a8ffa482be52bc48316a42498
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **9.1 MB (9067878 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:aacf8911ccad75b8c9ac52ae002da7b381e93e9e93be21626f33d9dc80eb4253`

```dockerfile
```

-	Layers:
	-	`sha256:f02011f09e643be6e63ab687ff786d45c63eac05e3a3207940ae74aa1dfa967d`  
		Last Modified: Wed, 02 Dec 2026 05:12:05 GMT  
		Size: 9.0 MB (9034686 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:720a4e346f0b315b296e26c1c1414f1f6651124e05d6cbba7a20342c87553169`  
		Last Modified: Wed, 02 Dec 2026 05:12:05 GMT  
		Size: 33.2 KB (33192 bytes)  
		MIME: application/vnd.in-toto+json
