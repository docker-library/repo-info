## `gradle:8-jdk21-graal-jammy`

```console
$ docker pull gradle@sha256:0bcdea01de5897b344af7b41ebcbbc53ea97b790a110613f04f7908947b7bca9
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `gradle:8-jdk21-graal-jammy` - linux; amd64

```console
$ docker pull gradle@sha256:516b52c4852fc7271740f2301eda9091ba33714f37effa5be0f2a8f7cefacbd7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **614.3 MB (614302377 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f7ca56afe17c69c3bb4d6a232c11166b9e29f1fe571d1143986642ee2a942904`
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
# Mon, 30 Nov 2026 21:43:31 GMT
CMD ["gradle"]
# Mon, 30 Nov 2026 21:43:31 GMT
ENV GRADLE_HOME=/opt/gradle
# Mon, 30 Nov 2026 21:43:31 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Mon, 30 Nov 2026 21:43:31 GMT
VOLUME [/home/gradle/.gradle]
# Mon, 30 Nov 2026 21:43:31 GMT
WORKDIR /home/gradle
# Mon, 30 Nov 2026 21:43:55 GMT
RUN set -o errexit -o nounset     && export DEBIAN_FRONTEND=noninteractive     && apt-get update     && apt-get install --yes --no-install-recommends         make         curl         wget         tar                 binutils         ca-certificates         fontconfig         locales         p11-kit         tzdata         unzip                 gcc         libc-dev         libz-dev         zlib1g-dev                 brz         git         git-lfs         mercurial         openssh-client         subversion     && rm --recursive --force /var/lib/apt/lists/*         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which brz     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Mon, 30 Nov 2026 21:43:55 GMT
ENV JAVA_HOME=/opt/java/graalvm
# Mon, 30 Nov 2026 21:43:55 GMT
ENV JAVA_VERSION=21.0.13.1+6
# Mon, 30 Nov 2026 21:44:05 GMT
RUN set -o errexit -o nounset     && mkdir /opt/java         && echo "Downloading Liberica NIK"     && LIBERICA_NIK_AMD64_DOWNLOAD_SHA256=a7fbd4c852ef16c870b586660871badea8bd213941ab6c50ced344c181644820     && LIBERICA_NIK_AARCH64_DOWNLOAD_SHA256=60e8a75e2298ebd0b9580b026387a3071ef5d7a0ca786ec3480c29f9ce19069c     && ARCHITECTURE=$(dpkg --print-architecture)     && if [ "${ARCHITECTURE}" = "amd64" ]; then LIBERICA_NIK_ARCHITECTURE=amd64; fi     && if [ "${ARCHITECTURE}" = "arm64" ]; then LIBERICA_NIK_ARCHITECTURE=aarch64; fi     && LIBERICA_NIK_RELEASE_TAG=23.1.13.1+1-21.0.13.1+6     && LIBERICA_NIK_VERSION=23.1.13.1+1     && LIBERICA_NIK_PKG=https://github.com/bell-sw/LibericaNIK/releases/download/${LIBERICA_NIK_RELEASE_TAG}/bellsoft-liberica-vm-openjdk${JAVA_VERSION}-${LIBERICA_NIK_VERSION}-linux-${LIBERICA_NIK_ARCHITECTURE}.tar.gz     && wget --no-verbose --output-document=liberica-nik.tar.gz "${LIBERICA_NIK_PKG}"         && echo "Checking Liberica NIK download hash"     && if [ "${ARCHITECTURE}" = "amd64" ]; then LIBERICA_NIK_DOWNLOAD_SHA256="${LIBERICA_NIK_AMD64_DOWNLOAD_SHA256}"; fi     && if [ "${ARCHITECTURE}" = "arm64" ]; then LIBERICA_NIK_DOWNLOAD_SHA256="${LIBERICA_NIK_AARCH64_DOWNLOAD_SHA256}"; fi     && echo "${LIBERICA_NIK_DOWNLOAD_SHA256} *liberica-nik.tar.gz" | sha256sum --check -         && echo "Installing Liberica NIK"     && mkdir "${JAVA_HOME}"     && tar --extract --gunzip --file liberica-nik.tar.gz --strip-components=1 --directory "${JAVA_HOME}"     && rm liberica-nik.tar.gz     && for bin in "$JAVA_HOME/bin/"*; do         base="$(basename "$bin")";         [ ! -e "/usr/bin/$base" ];         update-alternatives --install "/usr/bin/${base}" "${base}" "${bin}" 1;     done         && echo "Testing Liberica NIK installation"     && java --version     && javac --version     && native-image --version # buildkit
# Mon, 30 Nov 2026 21:44:05 GMT
ENV GRADLE_VERSION=8.14.8
# Mon, 30 Nov 2026 21:44:05 GMT
ARG GRADLE_DOWNLOAD_SHA256=94da89692fc3ca6d2d0ce6bb48548762ea0f1897ba444286f5c7f3759c7af651
# Mon, 30 Nov 2026 21:44:08 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=94da89692fc3ca6d2d0ce6bb48548762ea0f1897ba444286f5c7f3759c7af651
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Mon, 30 Nov 2026 21:44:08 GMT
USER gradle
# Mon, 30 Nov 2026 21:44:09 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=94da89692fc3ca6d2d0ce6bb48548762ea0f1897ba444286f5c7f3759c7af651
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Mon, 30 Nov 2026 21:44:09 GMT
USER root
```

-	Layers:
	-	`sha256:ba082564e6605eeb2e1abc91a762985d2e8afea393433de08e798c1eee36d028`  
		Last Modified: Tue, 17 Nov 2026 10:29:03 GMT  
		Size: 30.1 MB (30069815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:22183fcfaf1884b7221c98275131fc602ee2b4eb2f87c5a173fa15c15f5e592e`  
		Last Modified: Mon, 30 Nov 2026 21:44:45 GMT  
		Size: 4.3 KB (4311 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e46e9f804f0affa550e55e61753a664b39e915fa0633394deb798beefee29f6a`  
		Last Modified: Mon, 30 Nov 2026 21:44:52 GMT  
		Size: 126.8 MB (126844314 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:740d2c46a6e611d74c30870db08f1c4ad731393472e505fca4d8d4e5deec021f`  
		Last Modified: Mon, 30 Nov 2026 21:44:56 GMT  
		Size: 317.8 MB (317829666 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:240a2f9dac95f93a005bff27dd8c9cdc9469590c8893bde2ec1dfd8ed66a3802`  
		Last Modified: Mon, 30 Nov 2026 21:44:53 GMT  
		Size: 139.5 MB (139499333 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8eeb6e8a13bc04d97d6a5eaf59c5a2fd2adb97bcf84b3b4c9ff003fa67dde529`  
		Last Modified: Mon, 30 Nov 2026 21:44:46 GMT  
		Size: 54.9 KB (54906 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:8-jdk21-graal-jammy` - unknown; unknown

```console
$ docker pull gradle@sha256:fe3a8ccb92e57e7df3df9458dfd705cc9a746df328dc2c0cf4fec493cef5d6ec
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **9.4 MB (9441628 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3ddbd1e4e8cd4e6fe6833b6dd2c1973dee5201fc504ca7dbbfdd9cf6c1f2db3d`

```dockerfile
```

-	Layers:
	-	`sha256:0dbb2fc639840f563dd39760ee8ed067f4d57c4278483b4ca95a0b98a317c547`  
		Last Modified: Mon, 30 Nov 2026 21:44:45 GMT  
		Size: 9.4 MB (9411815 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5ee345ac136f4c6e9ca1df1f94f2894ab06e51f9326573ddafedb6ba2d741f60`  
		Last Modified: Mon, 30 Nov 2026 21:44:45 GMT  
		Size: 29.8 KB (29813 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:8-jdk21-graal-jammy` - linux; arm64 variant v8

```console
$ docker pull gradle@sha256:973d1bc50c2475f00be2695773206a4bb08bd9cd58b144e4c6df6bf818f75e24
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **602.6 MB (602644468 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fb159c2236758f4c07960ae739d63b756e46bc68b4c05a74d225cc12f02316af`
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
# Mon, 30 Nov 2026 21:33:20 GMT
CMD ["gradle"]
# Mon, 30 Nov 2026 21:33:20 GMT
ENV GRADLE_HOME=/opt/gradle
# Mon, 30 Nov 2026 21:33:20 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Mon, 30 Nov 2026 21:33:20 GMT
VOLUME [/home/gradle/.gradle]
# Mon, 30 Nov 2026 21:33:20 GMT
WORKDIR /home/gradle
# Mon, 30 Nov 2026 21:33:43 GMT
RUN set -o errexit -o nounset     && export DEBIAN_FRONTEND=noninteractive     && apt-get update     && apt-get install --yes --no-install-recommends         make         curl         wget         tar                 binutils         ca-certificates         fontconfig         locales         p11-kit         tzdata         unzip                 gcc         libc-dev         libz-dev         zlib1g-dev                 brz         git         git-lfs         mercurial         openssh-client         subversion     && rm --recursive --force /var/lib/apt/lists/*         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which brz     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Mon, 30 Nov 2026 21:33:43 GMT
ENV JAVA_HOME=/opt/java/graalvm
# Mon, 30 Nov 2026 21:33:43 GMT
ENV JAVA_VERSION=21.0.13.1+6
# Mon, 30 Nov 2026 21:33:55 GMT
RUN set -o errexit -o nounset     && mkdir /opt/java         && echo "Downloading Liberica NIK"     && LIBERICA_NIK_AMD64_DOWNLOAD_SHA256=a7fbd4c852ef16c870b586660871badea8bd213941ab6c50ced344c181644820     && LIBERICA_NIK_AARCH64_DOWNLOAD_SHA256=60e8a75e2298ebd0b9580b026387a3071ef5d7a0ca786ec3480c29f9ce19069c     && ARCHITECTURE=$(dpkg --print-architecture)     && if [ "${ARCHITECTURE}" = "amd64" ]; then LIBERICA_NIK_ARCHITECTURE=amd64; fi     && if [ "${ARCHITECTURE}" = "arm64" ]; then LIBERICA_NIK_ARCHITECTURE=aarch64; fi     && LIBERICA_NIK_RELEASE_TAG=23.1.13.1+1-21.0.13.1+6     && LIBERICA_NIK_VERSION=23.1.13.1+1     && LIBERICA_NIK_PKG=https://github.com/bell-sw/LibericaNIK/releases/download/${LIBERICA_NIK_RELEASE_TAG}/bellsoft-liberica-vm-openjdk${JAVA_VERSION}-${LIBERICA_NIK_VERSION}-linux-${LIBERICA_NIK_ARCHITECTURE}.tar.gz     && wget --no-verbose --output-document=liberica-nik.tar.gz "${LIBERICA_NIK_PKG}"         && echo "Checking Liberica NIK download hash"     && if [ "${ARCHITECTURE}" = "amd64" ]; then LIBERICA_NIK_DOWNLOAD_SHA256="${LIBERICA_NIK_AMD64_DOWNLOAD_SHA256}"; fi     && if [ "${ARCHITECTURE}" = "arm64" ]; then LIBERICA_NIK_DOWNLOAD_SHA256="${LIBERICA_NIK_AARCH64_DOWNLOAD_SHA256}"; fi     && echo "${LIBERICA_NIK_DOWNLOAD_SHA256} *liberica-nik.tar.gz" | sha256sum --check -         && echo "Installing Liberica NIK"     && mkdir "${JAVA_HOME}"     && tar --extract --gunzip --file liberica-nik.tar.gz --strip-components=1 --directory "${JAVA_HOME}"     && rm liberica-nik.tar.gz     && for bin in "$JAVA_HOME/bin/"*; do         base="$(basename "$bin")";         [ ! -e "/usr/bin/$base" ];         update-alternatives --install "/usr/bin/${base}" "${base}" "${bin}" 1;     done         && echo "Testing Liberica NIK installation"     && java --version     && javac --version     && native-image --version # buildkit
# Mon, 30 Nov 2026 21:33:55 GMT
ENV GRADLE_VERSION=8.14.8
# Mon, 30 Nov 2026 21:33:55 GMT
ARG GRADLE_DOWNLOAD_SHA256=94da89692fc3ca6d2d0ce6bb48548762ea0f1897ba444286f5c7f3759c7af651
# Mon, 30 Nov 2026 21:33:58 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=94da89692fc3ca6d2d0ce6bb48548762ea0f1897ba444286f5c7f3759c7af651
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Mon, 30 Nov 2026 21:33:58 GMT
USER gradle
# Mon, 30 Nov 2026 21:33:58 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=94da89692fc3ca6d2d0ce6bb48548762ea0f1897ba444286f5c7f3759c7af651
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Mon, 30 Nov 2026 21:33:58 GMT
USER root
```

-	Layers:
	-	`sha256:f74d428f3a50d80794f319eb7946ab24cf864bf8f7b5ce874517630417932f0c`  
		Last Modified: Tue, 17 Nov 2026 10:29:10 GMT  
		Size: 28.0 MB (28001401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:09d3feb8b2ae3cd7a13c3c477da9eb2580da578aa9ed792de47d2b51c98a13e8`  
		Last Modified: Mon, 30 Nov 2026 21:34:32 GMT  
		Size: 4.3 KB (4313 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5772888659f5c2e15de48f90ac04ad411c722419c9bd897bacc00fd68a420b6d`  
		Last Modified: Mon, 30 Nov 2026 21:34:40 GMT  
		Size: 123.0 MB (122975237 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ed15dda352fe4f705aeaeb6d0edce2bf5b5c63a1889de9d030d2ea3e7d82f824`  
		Last Modified: Mon, 30 Nov 2026 21:34:43 GMT  
		Size: 312.1 MB (312104653 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4da06cb90f94db52106fc3059df3f91d53a95f6216ff3b679767d3e0f4b931cf`  
		Last Modified: Mon, 30 Nov 2026 21:34:40 GMT  
		Size: 139.5 MB (139499312 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7f747bf271ecbd6ade2d9a1c2719261851e455f7f76ec7bfc2c558ef05895a57`  
		Last Modified: Mon, 30 Nov 2026 21:34:34 GMT  
		Size: 59.5 KB (59520 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:8-jdk21-graal-jammy` - unknown; unknown

```console
$ docker pull gradle@sha256:e766b15f5c8b4d4b4489fb7446ab0344bb06121a97fe3ad5d11b0b4d562703aa
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **9.4 MB (9430041 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bb9a465462bb7de8ace326c704673cdda05c7a13cd913eb6638b6d6dce652d44`

```dockerfile
```

-	Layers:
	-	`sha256:d8530d0530cc62b941ec4dff09220fde7cc7c8005bcf2fe5bcb664e00f794843`  
		Last Modified: Mon, 30 Nov 2026 21:34:33 GMT  
		Size: 9.4 MB (9400004 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b36c783337ca511171bd99cf9e7ffbbd221bd5ec2277f3572e89b60793f01748`  
		Last Modified: Mon, 30 Nov 2026 21:34:33 GMT  
		Size: 30.0 KB (30037 bytes)  
		MIME: application/vnd.in-toto+json
