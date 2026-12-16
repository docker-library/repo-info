## `gradle:9-jdk21-graal-jammy`

```console
$ docker pull gradle@sha256:1bd6748b11ec6cba4245004ea59d40333e9af736d9283f7b1d268e9dae070665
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
$ docker pull gradle@sha256:5551c5ea511a87964955c754bb3bba80821348377309004446b87da120e4def7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **597.7 MB (597693826 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:72306c868f20a2825a530e51c3d51e63ac40522c2ff6662434c56e1ca564044e`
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
# Wed, 16 Dec 2026 02:36:43 GMT
CMD ["gradle"]
# Wed, 16 Dec 2026 02:36:43 GMT
ENV GRADLE_HOME=/opt/gradle
# Wed, 16 Dec 2026 02:36:43 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Wed, 16 Dec 2026 02:36:43 GMT
VOLUME [/home/gradle/.gradle]
# Wed, 16 Dec 2026 02:36:43 GMT
WORKDIR /home/gradle
# Wed, 16 Dec 2026 02:37:21 GMT
RUN set -o errexit -o nounset     && export DEBIAN_FRONTEND=noninteractive     && apt-get update     && apt-get install --yes --no-install-recommends         make         curl         wget         tar                 binutils         ca-certificates         fontconfig         locales         p11-kit         tzdata         unzip                 gcc         libc-dev         libz-dev         zlib1g-dev                 brz         git         git-lfs         mercurial         openssh-client         subversion     && rm --recursive --force /var/lib/apt/lists/*         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which brz     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Wed, 16 Dec 2026 02:37:21 GMT
ENV JAVA_HOME=/opt/java/graalvm
# Wed, 16 Dec 2026 02:37:21 GMT
ENV JAVA_VERSION=21.0.13.1+6
# Wed, 16 Dec 2026 02:37:33 GMT
RUN set -o errexit -o nounset     && mkdir /opt/java         && echo "Downloading Liberica NIK"     && LIBERICA_NIK_AMD64_DOWNLOAD_SHA256=a7fbd4c852ef16c870b586660871badea8bd213941ab6c50ced344c181644820     && LIBERICA_NIK_AARCH64_DOWNLOAD_SHA256=60e8a75e2298ebd0b9580b026387a3071ef5d7a0ca786ec3480c29f9ce19069c     && ARCHITECTURE=$(dpkg --print-architecture)     && if [ "${ARCHITECTURE}" = "amd64" ]; then LIBERICA_NIK_ARCHITECTURE=amd64; fi     && if [ "${ARCHITECTURE}" = "arm64" ]; then LIBERICA_NIK_ARCHITECTURE=aarch64; fi     && LIBERICA_NIK_RELEASE_TAG=23.1.13.1+1-21.0.13.1+6     && LIBERICA_NIK_VERSION=23.1.13.1+1     && LIBERICA_NIK_PKG=https://github.com/bell-sw/LibericaNIK/releases/download/${LIBERICA_NIK_RELEASE_TAG}/bellsoft-liberica-vm-openjdk${JAVA_VERSION}-${LIBERICA_NIK_VERSION}-linux-${LIBERICA_NIK_ARCHITECTURE}.tar.gz     && wget --no-verbose --output-document=liberica-nik.tar.gz "${LIBERICA_NIK_PKG}"         && echo "Checking Liberica NIK download hash"     && if [ "${ARCHITECTURE}" = "amd64" ]; then LIBERICA_NIK_DOWNLOAD_SHA256="${LIBERICA_NIK_AMD64_DOWNLOAD_SHA256}"; fi     && if [ "${ARCHITECTURE}" = "arm64" ]; then LIBERICA_NIK_DOWNLOAD_SHA256="${LIBERICA_NIK_AARCH64_DOWNLOAD_SHA256}"; fi     && echo "${LIBERICA_NIK_DOWNLOAD_SHA256} *liberica-nik.tar.gz" | sha256sum --check -         && echo "Installing Liberica NIK"     && mkdir "${JAVA_HOME}"     && tar --extract --gunzip --file liberica-nik.tar.gz --strip-components=1 --directory "${JAVA_HOME}"     && rm liberica-nik.tar.gz     && for bin in "$JAVA_HOME/bin/"*; do         base="$(basename "$bin")";         [ ! -e "/usr/bin/$base" ];         update-alternatives --install "/usr/bin/${base}" "${base}" "${bin}" 1;     done         && echo "Testing Liberica NIK installation"     && java --version     && javac --version     && native-image --version # buildkit
# Wed, 16 Dec 2026 02:37:33 GMT
ENV GRADLE_VERSION=9.9.4
# Wed, 16 Dec 2026 02:37:33 GMT
ARG GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
# Wed, 16 Dec 2026 02:37:37 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Wed, 16 Dec 2026 02:37:37 GMT
USER gradle
# Wed, 16 Dec 2026 02:37:37 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Wed, 16 Dec 2026 02:37:37 GMT
USER root
```

-	Layers:
	-	`sha256:1d0ec1f7c4a7b50234a6cedf102270d045d296c725dcb79cb445006d136a81a1`  
		Last Modified: Mon, 14 Dec 2026 21:35:39 GMT  
		Size: 27.8 MB (27810367 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9a5ecb4b507e5918f686d2720fc6ac1c3badfa8b86d14b279ae10031e7970860`  
		Last Modified: Wed, 16 Dec 2026 02:38:45 GMT  
		Size: 4.3 KB (4309 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a8dd18ee7fff17fc1fb6905cd79076b98a43e015624963bcf3e28b3b5153c6c6`  
		Last Modified: Wed, 16 Dec 2026 02:38:52 GMT  
		Size: 122.8 MB (122773794 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fe036433c047a562de283a6cc9cec3890eb3beacf1fc701a648714200549c708`  
		Last Modified: Wed, 16 Dec 2026 02:38:55 GMT  
		Size: 312.1 MB (312104679 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:52ad84aecf55c9685006b9f717ee884b7001127dd499da2b9fdcd0262f0488dd`  
		Last Modified: Wed, 16 Dec 2026 02:38:52 GMT  
		Size: 135.0 MB (134971317 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e0e9b4222132e96762d98cb24630f0acc8a02c1e29db5cdb6fd9337cd0b08fa8`  
		Last Modified: Wed, 16 Dec 2026 02:38:46 GMT  
		Size: 29.3 KB (29328 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk21-graal-jammy` - unknown; unknown

```console
$ docker pull gradle@sha256:f061ecf1f9e9d3c801ad148c41d611692e93c6ee73a206a36078bc6035042029
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **9.8 MB (9772944 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:320fcb9dc85bd67d62f22f7e18b0fe4d16229f0320b1fd2fd78f87ec76c807b9`

```dockerfile
```

-	Layers:
	-	`sha256:315899257c6ce93d99d7f81c896fb301d89133ff86e0f84429d8916e30461f5e`  
		Last Modified: Wed, 16 Dec 2026 02:38:46 GMT  
		Size: 9.7 MB (9741942 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:15856f80b02e90741a13005b2ef8f333c662c55ca060fb35b43ad7131da69ed1`  
		Last Modified: Wed, 16 Dec 2026 02:38:45 GMT  
		Size: 31.0 KB (31002 bytes)  
		MIME: application/vnd.in-toto+json
