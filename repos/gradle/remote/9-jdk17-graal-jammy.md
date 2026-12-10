## `gradle:9-jdk17-graal-jammy`

```console
$ docker pull gradle@sha256:7090ae29ad0939fa8d6659482f9bded06122321eaa73b9cbd04859c8456ada43
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `gradle:9-jdk17-graal-jammy` - linux; amd64

```console
$ docker pull gradle@sha256:7cd3c14fa098707df20cc5bccecd8da25c7773fcede41fbf11585432a0ff42e8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **602.2 MB (602191655 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:53c6e6fdb677246c73e0cd068a9cc8956d2984aa7a0a5b7dab68828c7ee78f36`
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
# Thu, 10 Dec 2026 19:24:39 GMT
CMD ["gradle"]
# Thu, 10 Dec 2026 19:24:39 GMT
ENV GRADLE_HOME=/opt/gradle
# Thu, 10 Dec 2026 19:24:39 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Thu, 10 Dec 2026 19:24:39 GMT
VOLUME [/home/gradle/.gradle]
# Thu, 10 Dec 2026 19:24:39 GMT
WORKDIR /home/gradle
# Thu, 10 Dec 2026 19:25:08 GMT
RUN set -o errexit -o nounset     && export DEBIAN_FRONTEND=noninteractive     && apt-get update     && apt-get install --yes --no-install-recommends         make         curl         wget         tar                 binutils         ca-certificates         fontconfig         locales         p11-kit         tzdata         unzip                 gcc         libc-dev         libz-dev         zlib1g-dev                 brz         git         git-lfs         mercurial         openssh-client         subversion     && rm --recursive --force /var/lib/apt/lists/*         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which brz     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Thu, 10 Dec 2026 19:25:08 GMT
ENV JAVA_HOME=/opt/java/graalvm
# Thu, 10 Dec 2026 19:25:08 GMT
ENV JAVA_VERSION=17.0.21.1+6
# Thu, 10 Dec 2026 19:25:19 GMT
RUN set -o errexit -o nounset     && mkdir /opt/java         && echo "Downloading Liberica NIK"     && LIBERICA_NIK_AMD64_DOWNLOAD_SHA256=f7869177d988464665c75beb697fce7974f50ff7c64981b6f8fb2c44fcdd8eeb     && LIBERICA_NIK_AARCH64_DOWNLOAD_SHA256=1df799cc78ee30142cbaaedde353cd5f3a7649d49a7de843d2599ff64db7a00b     && ARCHITECTURE=$(dpkg --print-architecture)     && if [ "${ARCHITECTURE}" = "amd64" ]; then LIBERICA_NIK_ARCHITECTURE=amd64; fi     && if [ "${ARCHITECTURE}" = "arm64" ]; then LIBERICA_NIK_ARCHITECTURE=aarch64; fi     && LIBERICA_NIK_RELEASE_TAG=23.0.14.1+1-17.0.21.1+6     && LIBERICA_NIK_VERSION=23.0.14.1+1     && LIBERICA_NIK_PKG=https://github.com/bell-sw/LibericaNIK/releases/download/${LIBERICA_NIK_RELEASE_TAG}/bellsoft-liberica-vm-openjdk${JAVA_VERSION}-${LIBERICA_NIK_VERSION}-linux-${LIBERICA_NIK_ARCHITECTURE}.tar.gz     && wget --no-verbose --output-document=liberica-nik.tar.gz "${LIBERICA_NIK_PKG}"         && echo "Checking Liberica NIK download hash"     && if [ "${ARCHITECTURE}" = "amd64" ]; then LIBERICA_NIK_DOWNLOAD_SHA256="${LIBERICA_NIK_AMD64_DOWNLOAD_SHA256}"; fi     && if [ "${ARCHITECTURE}" = "arm64" ]; then LIBERICA_NIK_DOWNLOAD_SHA256="${LIBERICA_NIK_AARCH64_DOWNLOAD_SHA256}"; fi     && echo "${LIBERICA_NIK_DOWNLOAD_SHA256} *liberica-nik.tar.gz" | sha256sum --check -         && echo "Installing Liberica NIK"     && mkdir "${JAVA_HOME}"     && tar --extract --gunzip --file liberica-nik.tar.gz --strip-components=1 --directory "${JAVA_HOME}"     && rm liberica-nik.tar.gz     && for bin in "$JAVA_HOME/bin/"*; do         base="$(basename "$bin")";         [ ! -e "/usr/bin/$base" ];         update-alternatives --install "/usr/bin/${base}" "${base}" "${bin}" 1;     done         && echo "Testing Liberica NIK installation"     && java --version     && javac --version     && native-image --version # buildkit
# Thu, 10 Dec 2026 19:25:19 GMT
ENV GRADLE_VERSION=9.9.4
# Thu, 10 Dec 2026 19:25:19 GMT
ARG GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
# Thu, 10 Dec 2026 19:25:21 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Thu, 10 Dec 2026 19:25:21 GMT
USER gradle
# Thu, 10 Dec 2026 19:25:21 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Thu, 10 Dec 2026 19:25:21 GMT
USER root
```

-	Layers:
	-	`sha256:ba082564e6605eeb2e1abc91a762985d2e8afea393433de08e798c1eee36d028`  
		Last Modified: Tue, 17 Nov 2026 10:29:03 GMT  
		Size: 30.1 MB (30069815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7738554ed797b579e8e611d4634a62ef329793e4fd6122b3e5d2f836907f942f`  
		Last Modified: Thu, 10 Dec 2026 19:25:55 GMT  
		Size: 4.3 KB (4323 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:afb2979a2b9cbfba8682f82119bdb2e47566e7d5f845ecc224f438f58067e428`  
		Last Modified: Thu, 10 Dec 2026 19:26:02 GMT  
		Size: 134.6 MB (134635305 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9cf06f6a72f9277f1a86edae3b63b21b8c0fc8b0af5ae0b50c9864362df3e211`  
		Last Modified: Thu, 10 Dec 2026 19:26:06 GMT  
		Size: 302.5 MB (302485254 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:add5b854c924d811250a57aefcd84b19d4c17cb4d8f0ce5cc0e6805d4981c6b9`  
		Last Modified: Thu, 10 Dec 2026 19:26:03 GMT  
		Size: 135.0 MB (134971317 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:04024cba67e469efedff129460eac344cd2eb1d813a486f6910f133ff26babf4`  
		Last Modified: Thu, 10 Dec 2026 19:25:56 GMT  
		Size: 25.6 KB (25609 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk17-graal-jammy` - unknown; unknown

```console
$ docker pull gradle@sha256:f781d5b9d94adce5a9dd12d9f93c46f083f239ea13d0b0f088ad5e3ce691d0fd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **9.5 MB (9486569 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:77eea512ae3ef209f1da22e24651ea63689b2ee8659a933e4b99fa3420a7057f`

```dockerfile
```

-	Layers:
	-	`sha256:514cf9c26fde1c53754316067da05efd0a7e6d536df4d2bf8e40f51fbd4058d4`  
		Last Modified: Thu, 10 Dec 2026 19:25:56 GMT  
		Size: 9.5 MB (9458370 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8f95899ba7b3fc3997110f92c9f9a8a9c1a0cadf39070c7ef247617c41013962`  
		Last Modified: Thu, 10 Dec 2026 19:25:55 GMT  
		Size: 28.2 KB (28199 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:9-jdk17-graal-jammy` - linux; arm64 variant v8

```console
$ docker pull gradle@sha256:4cbf68fdb0159a402766e9c86fcfd39ec32f549b87b1dfdbb13767ccdb638daa
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **589.7 MB (589659729 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1b74b45b66b4a947d1ce5d4982bf0db9c61189c72c5af08f526628dfb8dabebd`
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
# Thu, 10 Dec 2026 20:13:47 GMT
CMD ["gradle"]
# Thu, 10 Dec 2026 20:13:47 GMT
ENV GRADLE_HOME=/opt/gradle
# Thu, 10 Dec 2026 20:13:47 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Thu, 10 Dec 2026 20:13:47 GMT
VOLUME [/home/gradle/.gradle]
# Thu, 10 Dec 2026 20:13:47 GMT
WORKDIR /home/gradle
# Thu, 10 Dec 2026 20:14:16 GMT
RUN set -o errexit -o nounset     && export DEBIAN_FRONTEND=noninteractive     && apt-get update     && apt-get install --yes --no-install-recommends         make         curl         wget         tar                 binutils         ca-certificates         fontconfig         locales         p11-kit         tzdata         unzip                 gcc         libc-dev         libz-dev         zlib1g-dev                 brz         git         git-lfs         mercurial         openssh-client         subversion     && rm --recursive --force /var/lib/apt/lists/*         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which brz     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Thu, 10 Dec 2026 20:14:16 GMT
ENV JAVA_HOME=/opt/java/graalvm
# Thu, 10 Dec 2026 20:14:16 GMT
ENV JAVA_VERSION=17.0.21.1+6
# Thu, 10 Dec 2026 20:14:27 GMT
RUN set -o errexit -o nounset     && mkdir /opt/java         && echo "Downloading Liberica NIK"     && LIBERICA_NIK_AMD64_DOWNLOAD_SHA256=f7869177d988464665c75beb697fce7974f50ff7c64981b6f8fb2c44fcdd8eeb     && LIBERICA_NIK_AARCH64_DOWNLOAD_SHA256=1df799cc78ee30142cbaaedde353cd5f3a7649d49a7de843d2599ff64db7a00b     && ARCHITECTURE=$(dpkg --print-architecture)     && if [ "${ARCHITECTURE}" = "amd64" ]; then LIBERICA_NIK_ARCHITECTURE=amd64; fi     && if [ "${ARCHITECTURE}" = "arm64" ]; then LIBERICA_NIK_ARCHITECTURE=aarch64; fi     && LIBERICA_NIK_RELEASE_TAG=23.0.14.1+1-17.0.21.1+6     && LIBERICA_NIK_VERSION=23.0.14.1+1     && LIBERICA_NIK_PKG=https://github.com/bell-sw/LibericaNIK/releases/download/${LIBERICA_NIK_RELEASE_TAG}/bellsoft-liberica-vm-openjdk${JAVA_VERSION}-${LIBERICA_NIK_VERSION}-linux-${LIBERICA_NIK_ARCHITECTURE}.tar.gz     && wget --no-verbose --output-document=liberica-nik.tar.gz "${LIBERICA_NIK_PKG}"         && echo "Checking Liberica NIK download hash"     && if [ "${ARCHITECTURE}" = "amd64" ]; then LIBERICA_NIK_DOWNLOAD_SHA256="${LIBERICA_NIK_AMD64_DOWNLOAD_SHA256}"; fi     && if [ "${ARCHITECTURE}" = "arm64" ]; then LIBERICA_NIK_DOWNLOAD_SHA256="${LIBERICA_NIK_AARCH64_DOWNLOAD_SHA256}"; fi     && echo "${LIBERICA_NIK_DOWNLOAD_SHA256} *liberica-nik.tar.gz" | sha256sum --check -         && echo "Installing Liberica NIK"     && mkdir "${JAVA_HOME}"     && tar --extract --gunzip --file liberica-nik.tar.gz --strip-components=1 --directory "${JAVA_HOME}"     && rm liberica-nik.tar.gz     && for bin in "$JAVA_HOME/bin/"*; do         base="$(basename "$bin")";         [ ! -e "/usr/bin/$base" ];         update-alternatives --install "/usr/bin/${base}" "${base}" "${bin}" 1;     done         && echo "Testing Liberica NIK installation"     && java --version     && javac --version     && native-image --version # buildkit
# Thu, 10 Dec 2026 20:14:27 GMT
ENV GRADLE_VERSION=9.9.4
# Thu, 10 Dec 2026 20:14:27 GMT
ARG GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
# Thu, 10 Dec 2026 20:14:30 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Thu, 10 Dec 2026 20:14:30 GMT
USER gradle
# Thu, 10 Dec 2026 20:14:31 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Thu, 10 Dec 2026 20:14:31 GMT
USER root
```

-	Layers:
	-	`sha256:f74d428f3a50d80794f319eb7946ab24cf864bf8f7b5ce874517630417932f0c`  
		Last Modified: Tue, 17 Nov 2026 10:29:10 GMT  
		Size: 28.0 MB (28001401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dcfda668bef848f16c81a35c55234c2e298abf9d00475d81f3aaa7499ad3af31`  
		Last Modified: Thu, 10 Dec 2026 20:15:05 GMT  
		Size: 4.3 KB (4314 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2b57761ee606636b5bb257d08a443f40a2e4b099558d6e35ad8117355d304db5`  
		Last Modified: Thu, 10 Dec 2026 20:15:13 GMT  
		Size: 129.6 MB (129644369 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a304fc1fefbe6fec9c0f5b289f6bc0fffb4c5119416e84f626bb2d70331ded78`  
		Last Modified: Thu, 10 Dec 2026 20:15:16 GMT  
		Size: 297.0 MB (297008957 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b842e30cf3677419e873abb1ba5b78d6138ffc5928c356fc3ace60d535234a7e`  
		Last Modified: Thu, 10 Dec 2026 20:15:13 GMT  
		Size: 135.0 MB (134971313 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:90ef71bb4d90908c31b4758b62bdfebd43e98fb93d12fe723e8861fb77467616`  
		Last Modified: Thu, 10 Dec 2026 20:15:07 GMT  
		Size: 29.3 KB (29343 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk17-graal-jammy` - unknown; unknown

```console
$ docker pull gradle@sha256:f15f9da8de162bdc47c4db49dd7173b41cd96ce167fa1bc1da8c60cc6b1a10e6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **9.5 MB (9480019 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8215afc12d85b9c232a3bc000d0be8f0ee2240b95c8ef6db2e05e45a48c29ce8`

```dockerfile
```

-	Layers:
	-	`sha256:0195ff4890f19853aeac030975438c9d7eb00bc3b3d5fc625cf0f7cd25edf703`  
		Last Modified: Thu, 10 Dec 2026 20:15:06 GMT  
		Size: 9.5 MB (9451656 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1728caa98dfe94271f92ba112f8fc98d4033fa1e840821fc023f8ebe89a521ce`  
		Last Modified: Thu, 10 Dec 2026 20:15:06 GMT  
		Size: 28.4 KB (28363 bytes)  
		MIME: application/vnd.in-toto+json
