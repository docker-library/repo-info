## `gradle:9-jdk21-graal-jammy`

```console
$ docker pull gradle@sha256:31cbc8b56365a5c5d12f014f6b7d97682e2cbc247df0dbcc228e456a5b457c6a
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `gradle:9-jdk21-graal-jammy` - linux; amd64

```console
$ docker pull gradle@sha256:b153cf5aeea9b4ea550f740c7ce5de9cd9fc940016ad98b4d11b2b29f4e28dc7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **617.5 MB (617536476 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4bb4a69a98e95b7321784c5ee8a9e0e64b38134891ba538136098cf139912d32`
-	Default Command: `["gradle"]`

```dockerfile
# Tue, 17 Nov 2026 09:18:24 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:18:24 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:18:24 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:18:27 GMT
ADD file:577abcbf057cdd5d520b6dbfa56d772c9fb1fa3dd63cb6db8942d63dfc9d902b in / 
# Tue, 17 Nov 2026 09:18:27 GMT
CMD ["/bin/bash"]
# Thu, 10 Dec 2026 19:21:46 GMT
CMD ["gradle"]
# Thu, 10 Dec 2026 19:21:46 GMT
ENV GRADLE_HOME=/opt/gradle
# Thu, 10 Dec 2026 19:21:46 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Thu, 10 Dec 2026 19:21:46 GMT
VOLUME [/home/gradle/.gradle]
# Thu, 10 Dec 2026 19:21:46 GMT
WORKDIR /home/gradle
# Thu, 10 Dec 2026 19:23:06 GMT
RUN set -o errexit -o nounset     && export DEBIAN_FRONTEND=noninteractive     && apt-get update     && apt-get install --yes --no-install-recommends         make         curl         wget         tar                 binutils         ca-certificates         fontconfig         locales         p11-kit         tzdata         unzip                 gcc         libc-dev         libz-dev         zlib1g-dev                 brz         git         git-lfs         mercurial         openssh-client         subversion     && rm --recursive --force /var/lib/apt/lists/*         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which brz     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Thu, 10 Dec 2026 19:23:06 GMT
ENV JAVA_HOME=/opt/java/graalvm
# Thu, 10 Dec 2026 19:23:06 GMT
ENV JAVA_VERSION=21.0.13.1+6
# Thu, 10 Dec 2026 19:23:16 GMT
RUN set -o errexit -o nounset     && mkdir /opt/java         && echo "Downloading Liberica NIK"     && LIBERICA_NIK_AMD64_DOWNLOAD_SHA256=a7fbd4c852ef16c870b586660871badea8bd213941ab6c50ced344c181644820     && LIBERICA_NIK_AARCH64_DOWNLOAD_SHA256=60e8a75e2298ebd0b9580b026387a3071ef5d7a0ca786ec3480c29f9ce19069c     && ARCHITECTURE=$(dpkg --print-architecture)     && if [ "${ARCHITECTURE}" = "amd64" ]; then LIBERICA_NIK_ARCHITECTURE=amd64; fi     && if [ "${ARCHITECTURE}" = "arm64" ]; then LIBERICA_NIK_ARCHITECTURE=aarch64; fi     && LIBERICA_NIK_RELEASE_TAG=23.1.13.1+1-21.0.13.1+6     && LIBERICA_NIK_VERSION=23.1.13.1+1     && LIBERICA_NIK_PKG=https://github.com/bell-sw/LibericaNIK/releases/download/${LIBERICA_NIK_RELEASE_TAG}/bellsoft-liberica-vm-openjdk${JAVA_VERSION}-${LIBERICA_NIK_VERSION}-linux-${LIBERICA_NIK_ARCHITECTURE}.tar.gz     && wget --no-verbose --output-document=liberica-nik.tar.gz "${LIBERICA_NIK_PKG}"         && echo "Checking Liberica NIK download hash"     && if [ "${ARCHITECTURE}" = "amd64" ]; then LIBERICA_NIK_DOWNLOAD_SHA256="${LIBERICA_NIK_AMD64_DOWNLOAD_SHA256}"; fi     && if [ "${ARCHITECTURE}" = "arm64" ]; then LIBERICA_NIK_DOWNLOAD_SHA256="${LIBERICA_NIK_AARCH64_DOWNLOAD_SHA256}"; fi     && echo "${LIBERICA_NIK_DOWNLOAD_SHA256} *liberica-nik.tar.gz" | sha256sum --check -         && echo "Installing Liberica NIK"     && mkdir "${JAVA_HOME}"     && tar --extract --gunzip --file liberica-nik.tar.gz --strip-components=1 --directory "${JAVA_HOME}"     && rm liberica-nik.tar.gz     && for bin in "$JAVA_HOME/bin/"*; do         base="$(basename "$bin")";         [ ! -e "/usr/bin/$base" ];         update-alternatives --install "/usr/bin/${base}" "${base}" "${bin}" 1;     done         && echo "Testing Liberica NIK installation"     && java --version     && javac --version     && native-image --version # buildkit
# Thu, 10 Dec 2026 19:23:16 GMT
ENV GRADLE_VERSION=9.9.4
# Thu, 10 Dec 2026 19:23:16 GMT
ARG GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
# Thu, 10 Dec 2026 19:23:19 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Thu, 10 Dec 2026 19:23:19 GMT
USER gradle
# Thu, 10 Dec 2026 19:23:19 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Thu, 10 Dec 2026 19:23:19 GMT
USER root
```

-	Layers:
	-	`sha256:ba082564e6605eeb2e1abc91a762985d2e8afea393433de08e798c1eee36d028`  
		Last Modified: Tue, 17 Nov 2026 10:29:03 GMT  
		Size: 30.1 MB (30069815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:89771e7f1ddb75aab880ae6f914d8bf27909cbaf9b90e643461e736030b1f7c4`  
		Last Modified: Thu, 10 Dec 2026 19:23:51 GMT  
		Size: 4.3 KB (4309 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5780d847549d8224e9bcc1684169856add82da189d9dee7c4a744e48fd8a2bd6`  
		Last Modified: Thu, 10 Dec 2026 19:23:59 GMT  
		Size: 134.6 MB (134636057 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cd80dfcf1fc4a557533fa532bbf1812feb735bde7e1038e4792c8b46c05fd29a`  
		Last Modified: Thu, 10 Dec 2026 19:24:03 GMT  
		Size: 317.8 MB (317829338 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a7b42f337fb8f2a5331962eb05b486141aeebd5fd240f1d33b96544e71996906`  
		Last Modified: Thu, 10 Dec 2026 19:23:59 GMT  
		Size: 135.0 MB (134971318 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6ebd7b8c15c2293351abf94a9edacbe12f6cdfeeadffbdc383f7863abbfcde18`  
		Last Modified: Thu, 10 Dec 2026 19:23:53 GMT  
		Size: 25.6 KB (25607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk21-graal-jammy` - unknown; unknown

```console
$ docker pull gradle@sha256:49c17f24c09e9fe23dfaf160e32a03b57892131801f1f8e014159eb5746061cc
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **9.5 MB (9476907 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:675562e9c2f4b04864dc3167e36f1762ff00fd74b4bb116a2a9c6d7f3e24d103`

```dockerfile
```

-	Layers:
	-	`sha256:14bfd81eb3ed84fad77419c3c4cf1b3b06edd8eaeefe41627c809449a4ea9a66`  
		Last Modified: Thu, 10 Dec 2026 19:23:52 GMT  
		Size: 9.4 MB (9446164 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5dad62aa98f1b82506fb3de6e752b1171b8802fbb95a0e6e933bd37a07f5d1d1`  
		Last Modified: Thu, 10 Dec 2026 19:23:51 GMT  
		Size: 30.7 KB (30743 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:9-jdk21-graal-jammy` - linux; arm64 variant v8

```console
$ docker pull gradle@sha256:1c507cf934746aceaaca1af929f7501064d126eea1070940e16c8eece111106d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **604.8 MB (604755059 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b047aa66b673768822b15e3bc05e5606e346a4635f5201f48c7a5c5744d7c3dd`
-	Default Command: `["gradle"]`

```dockerfile
# Tue, 17 Nov 2026 09:19:59 GMT
ARG RELEASE
# Tue, 17 Nov 2026 09:19:59 GMT
ARG LAUNCHPAD_BUILD_ARCH
# Tue, 17 Nov 2026 09:19:59 GMT
LABEL org.opencontainers.image.version=22.04
# Tue, 17 Nov 2026 09:20:01 GMT
ADD file:6bce4fdebb10a8b24e53d16e55018c30492d5ee28cb2fef5f2d3c884f6604f00 in / 
# Tue, 17 Nov 2026 09:20:01 GMT
CMD ["/bin/bash"]
# Thu, 10 Dec 2026 20:12:37 GMT
CMD ["gradle"]
# Thu, 10 Dec 2026 20:12:37 GMT
ENV GRADLE_HOME=/opt/gradle
# Thu, 10 Dec 2026 20:12:37 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Thu, 10 Dec 2026 20:12:37 GMT
VOLUME [/home/gradle/.gradle]
# Thu, 10 Dec 2026 20:12:37 GMT
WORKDIR /home/gradle
# Thu, 10 Dec 2026 20:13:49 GMT
RUN set -o errexit -o nounset     && export DEBIAN_FRONTEND=noninteractive     && apt-get update     && apt-get install --yes --no-install-recommends         make         curl         wget         tar                 binutils         ca-certificates         fontconfig         locales         p11-kit         tzdata         unzip                 gcc         libc-dev         libz-dev         zlib1g-dev                 brz         git         git-lfs         mercurial         openssh-client         subversion     && rm --recursive --force /var/lib/apt/lists/*         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which brz     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Thu, 10 Dec 2026 20:13:49 GMT
ENV JAVA_HOME=/opt/java/graalvm
# Thu, 10 Dec 2026 20:13:49 GMT
ENV JAVA_VERSION=21.0.13.1+6
# Thu, 10 Dec 2026 20:14:00 GMT
RUN set -o errexit -o nounset     && mkdir /opt/java         && echo "Downloading Liberica NIK"     && LIBERICA_NIK_AMD64_DOWNLOAD_SHA256=a7fbd4c852ef16c870b586660871badea8bd213941ab6c50ced344c181644820     && LIBERICA_NIK_AARCH64_DOWNLOAD_SHA256=60e8a75e2298ebd0b9580b026387a3071ef5d7a0ca786ec3480c29f9ce19069c     && ARCHITECTURE=$(dpkg --print-architecture)     && if [ "${ARCHITECTURE}" = "amd64" ]; then LIBERICA_NIK_ARCHITECTURE=amd64; fi     && if [ "${ARCHITECTURE}" = "arm64" ]; then LIBERICA_NIK_ARCHITECTURE=aarch64; fi     && LIBERICA_NIK_RELEASE_TAG=23.1.13.1+1-21.0.13.1+6     && LIBERICA_NIK_VERSION=23.1.13.1+1     && LIBERICA_NIK_PKG=https://github.com/bell-sw/LibericaNIK/releases/download/${LIBERICA_NIK_RELEASE_TAG}/bellsoft-liberica-vm-openjdk${JAVA_VERSION}-${LIBERICA_NIK_VERSION}-linux-${LIBERICA_NIK_ARCHITECTURE}.tar.gz     && wget --no-verbose --output-document=liberica-nik.tar.gz "${LIBERICA_NIK_PKG}"         && echo "Checking Liberica NIK download hash"     && if [ "${ARCHITECTURE}" = "amd64" ]; then LIBERICA_NIK_DOWNLOAD_SHA256="${LIBERICA_NIK_AMD64_DOWNLOAD_SHA256}"; fi     && if [ "${ARCHITECTURE}" = "arm64" ]; then LIBERICA_NIK_DOWNLOAD_SHA256="${LIBERICA_NIK_AARCH64_DOWNLOAD_SHA256}"; fi     && echo "${LIBERICA_NIK_DOWNLOAD_SHA256} *liberica-nik.tar.gz" | sha256sum --check -         && echo "Installing Liberica NIK"     && mkdir "${JAVA_HOME}"     && tar --extract --gunzip --file liberica-nik.tar.gz --strip-components=1 --directory "${JAVA_HOME}"     && rm liberica-nik.tar.gz     && for bin in "$JAVA_HOME/bin/"*; do         base="$(basename "$bin")";         [ ! -e "/usr/bin/$base" ];         update-alternatives --install "/usr/bin/${base}" "${base}" "${bin}" 1;     done         && echo "Testing Liberica NIK installation"     && java --version     && javac --version     && native-image --version # buildkit
# Thu, 10 Dec 2026 20:14:00 GMT
ENV GRADLE_VERSION=9.9.4
# Thu, 10 Dec 2026 20:14:00 GMT
ARG GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
# Thu, 10 Dec 2026 20:14:02 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Thu, 10 Dec 2026 20:14:02 GMT
USER gradle
# Thu, 10 Dec 2026 20:14:03 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Thu, 10 Dec 2026 20:14:03 GMT
USER root
```

-	Layers:
	-	`sha256:f74d428f3a50d80794f319eb7946ab24cf864bf8f7b5ce874517630417932f0c`  
		Last Modified: Tue, 17 Nov 2026 10:29:10 GMT  
		Size: 28.0 MB (28001401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7a3c24c71de3adda5fcc698b1745cb9204265120c6ad5f8e06c3bfa2c5a9c1d6`  
		Last Modified: Thu, 10 Dec 2026 20:14:37 GMT  
		Size: 4.3 KB (4313 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d9b545c317114b4387f83e8fbcbd4a29d6dfbba697507dced8b6643e0b9317ef`  
		Last Modified: Thu, 10 Dec 2026 20:14:49 GMT  
		Size: 129.6 MB (129643941 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f3cdf67fda92108a84983c307d05029e354a2307551964ea18f785c91889601f`  
		Last Modified: Thu, 10 Dec 2026 20:14:54 GMT  
		Size: 312.1 MB (312104721 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f48b5aca2114e0392dcc80e0acab3fae48803f721f416da803436d6642cdc12b`  
		Last Modified: Thu, 10 Dec 2026 20:14:50 GMT  
		Size: 135.0 MB (134971314 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:228cb25b4f25a1e557debca8e596379d4585e9a744b8e66b3c0dfdcbe624b0a9`  
		Last Modified: Thu, 10 Dec 2026 20:14:39 GMT  
		Size: 29.3 KB (29337 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk21-graal-jammy` - unknown; unknown

```console
$ docker pull gradle@sha256:fc6677b5d9ac2dcada8b6f715c3e318c410c795a127d9752c8a70ca418cb2644
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **9.5 MB (9470549 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7dd4a6c306770c86dd3f85c8a798b4f98ab72f34e6d87eed78b6268f942ffc29`

```dockerfile
```

-	Layers:
	-	`sha256:0c290dafb48929d42f2c8d34aa34f326374f03c104a6c3bc0cdc93d68d51f2bd`  
		Last Modified: Thu, 10 Dec 2026 20:14:38 GMT  
		Size: 9.4 MB (9439546 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:22c63b72ffe9b688908ec4732a7557588cccf6fedb4a5d9ee60f21bf4cadd6da`  
		Last Modified: Thu, 10 Dec 2026 20:14:37 GMT  
		Size: 31.0 KB (31003 bytes)  
		MIME: application/vnd.in-toto+json
