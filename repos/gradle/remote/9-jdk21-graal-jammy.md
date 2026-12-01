## `gradle:9-jdk21-graal-jammy`

```console
$ docker pull gradle@sha256:8f35e81c6d629a38e90591d787296fb80e545152adc5dc5a2e7b30fa9e543fac
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `gradle:9-jdk21-graal-jammy` - linux; amd64

```console
$ docker pull gradle@sha256:9211914e5740e3facbfc64b30fc1b466461712fbedfb97065402fc754124e7d0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **609.6 MB (609643636 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d331858706b384b0d12dd4937125d1ee59e31a35871fb94472bdbfbb628a35be`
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
# Mon, 30 Nov 2026 21:41:30 GMT
CMD ["gradle"]
# Mon, 30 Nov 2026 21:41:30 GMT
ENV GRADLE_HOME=/opt/gradle
# Mon, 30 Nov 2026 21:41:30 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Mon, 30 Nov 2026 21:41:30 GMT
VOLUME [/home/gradle/.gradle]
# Mon, 30 Nov 2026 21:41:30 GMT
WORKDIR /home/gradle
# Mon, 30 Nov 2026 21:41:56 GMT
RUN set -o errexit -o nounset     && export DEBIAN_FRONTEND=noninteractive     && apt-get update     && apt-get install --yes --no-install-recommends         make         curl         wget         tar                 binutils         ca-certificates         fontconfig         locales         p11-kit         tzdata         unzip                 gcc         libc-dev         libz-dev         zlib1g-dev                 brz         git         git-lfs         mercurial         openssh-client         subversion     && rm --recursive --force /var/lib/apt/lists/*         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which brz     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Mon, 30 Nov 2026 21:41:56 GMT
ENV JAVA_HOME=/opt/java/graalvm
# Mon, 30 Nov 2026 21:41:56 GMT
ENV JAVA_VERSION=21.0.13.1+6
# Mon, 30 Nov 2026 21:42:08 GMT
RUN set -o errexit -o nounset     && mkdir /opt/java         && echo "Downloading Liberica NIK"     && LIBERICA_NIK_AMD64_DOWNLOAD_SHA256=a7fbd4c852ef16c870b586660871badea8bd213941ab6c50ced344c181644820     && LIBERICA_NIK_AARCH64_DOWNLOAD_SHA256=60e8a75e2298ebd0b9580b026387a3071ef5d7a0ca786ec3480c29f9ce19069c     && ARCHITECTURE=$(dpkg --print-architecture)     && if [ "${ARCHITECTURE}" = "amd64" ]; then LIBERICA_NIK_ARCHITECTURE=amd64; fi     && if [ "${ARCHITECTURE}" = "arm64" ]; then LIBERICA_NIK_ARCHITECTURE=aarch64; fi     && LIBERICA_NIK_RELEASE_TAG=23.1.13.1+1-21.0.13.1+6     && LIBERICA_NIK_VERSION=23.1.13.1+1     && LIBERICA_NIK_PKG=https://github.com/bell-sw/LibericaNIK/releases/download/${LIBERICA_NIK_RELEASE_TAG}/bellsoft-liberica-vm-openjdk${JAVA_VERSION}-${LIBERICA_NIK_VERSION}-linux-${LIBERICA_NIK_ARCHITECTURE}.tar.gz     && wget --no-verbose --output-document=liberica-nik.tar.gz "${LIBERICA_NIK_PKG}"         && echo "Checking Liberica NIK download hash"     && if [ "${ARCHITECTURE}" = "amd64" ]; then LIBERICA_NIK_DOWNLOAD_SHA256="${LIBERICA_NIK_AMD64_DOWNLOAD_SHA256}"; fi     && if [ "${ARCHITECTURE}" = "arm64" ]; then LIBERICA_NIK_DOWNLOAD_SHA256="${LIBERICA_NIK_AARCH64_DOWNLOAD_SHA256}"; fi     && echo "${LIBERICA_NIK_DOWNLOAD_SHA256} *liberica-nik.tar.gz" | sha256sum --check -         && echo "Installing Liberica NIK"     && mkdir "${JAVA_HOME}"     && tar --extract --gunzip --file liberica-nik.tar.gz --strip-components=1 --directory "${JAVA_HOME}"     && rm liberica-nik.tar.gz     && for bin in "$JAVA_HOME/bin/"*; do         base="$(basename "$bin")";         [ ! -e "/usr/bin/$base" ];         update-alternatives --install "/usr/bin/${base}" "${base}" "${bin}" 1;     done         && echo "Testing Liberica NIK installation"     && java --version     && javac --version     && native-image --version # buildkit
# Mon, 30 Nov 2026 21:42:08 GMT
ENV GRADLE_VERSION=9.9.3
# Mon, 30 Nov 2026 21:42:08 GMT
ARG GRADLE_DOWNLOAD_SHA256=4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
# Mon, 30 Nov 2026 21:42:10 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Mon, 30 Nov 2026 21:42:10 GMT
USER gradle
# Mon, 30 Nov 2026 21:42:11 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Mon, 30 Nov 2026 21:42:11 GMT
USER root
```

-	Layers:
	-	`sha256:ba082564e6605eeb2e1abc91a762985d2e8afea393433de08e798c1eee36d028`  
		Last Modified: Tue, 17 Nov 2026 10:29:03 GMT  
		Size: 30.1 MB (30069815 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9b134dc153f75ae719c7b05a74160ea628bcca9e9fecba5c797351844331819`  
		Last Modified: Mon, 30 Nov 2026 21:42:46 GMT  
		Size: 4.3 KB (4311 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:eed1d1846fc04acb5418edf667397f8b107f19498a8c4dce197e0c2496c574c0`  
		Last Modified: Mon, 30 Nov 2026 21:42:58 GMT  
		Size: 126.8 MB (126843773 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4b65d26091133cc926ec6b21122351ab61a29860ddfa2ae0e19d280adc643f9a`  
		Last Modified: Mon, 30 Nov 2026 21:43:06 GMT  
		Size: 317.8 MB (317829466 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f05faa1b98ad850487f29ef9427c7c7fbcf9b63ab1158009d4f1eb539a25dd72`  
		Last Modified: Mon, 30 Nov 2026 21:43:00 GMT  
		Size: 134.9 MB (134870634 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:18082ade6574082592a1a0c6d5f7e41125c84f65cf6206e704b3e205dbcff1ac`  
		Last Modified: Mon, 30 Nov 2026 21:42:47 GMT  
		Size: 25.6 KB (25605 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk21-graal-jammy` - unknown; unknown

```console
$ docker pull gradle@sha256:100daa2f420b069369b1c1bbc3e71a66508b8918d4832538c483952f421c1a28
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **9.5 MB (9478890 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6502501c1a222dfa8fe64fa54bd9c328dcd9065a1bee623be445e6932678b624`

```dockerfile
```

-	Layers:
	-	`sha256:0a525dda66677cd10d8aee89ce59443ad76fefe6f427b3afcbd86941860bee93`  
		Last Modified: Mon, 30 Nov 2026 21:42:47 GMT  
		Size: 9.4 MB (9448148 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0ea109dc86b11272162cf86df8c14d10fd7bcc7e052d794a5e990a5be7a09c64`  
		Last Modified: Mon, 30 Nov 2026 21:42:46 GMT  
		Size: 30.7 KB (30742 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:9-jdk21-graal-jammy` - linux; arm64 variant v8

```console
$ docker pull gradle@sha256:c378b13eba88d675895d44c00f244504a07b34eaa24d170d22be763f64c81ecd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **598.0 MB (597986415 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:93208307f8b4aeb60b3eb3eaec5a7c33f52c9a5cf1925d635a1d3f589d2a45ee`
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
# Mon, 30 Nov 2026 21:30:59 GMT
CMD ["gradle"]
# Mon, 30 Nov 2026 21:30:59 GMT
ENV GRADLE_HOME=/opt/gradle
# Mon, 30 Nov 2026 21:30:59 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Mon, 30 Nov 2026 21:30:59 GMT
VOLUME [/home/gradle/.gradle]
# Mon, 30 Nov 2026 21:30:59 GMT
WORKDIR /home/gradle
# Mon, 30 Nov 2026 21:31:26 GMT
RUN set -o errexit -o nounset     && export DEBIAN_FRONTEND=noninteractive     && apt-get update     && apt-get install --yes --no-install-recommends         make         curl         wget         tar                 binutils         ca-certificates         fontconfig         locales         p11-kit         tzdata         unzip                 gcc         libc-dev         libz-dev         zlib1g-dev                 brz         git         git-lfs         mercurial         openssh-client         subversion     && rm --recursive --force /var/lib/apt/lists/*         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which brz     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Mon, 30 Nov 2026 21:31:26 GMT
ENV JAVA_HOME=/opt/java/graalvm
# Mon, 30 Nov 2026 21:31:26 GMT
ENV JAVA_VERSION=21.0.13.1+6
# Mon, 30 Nov 2026 21:31:43 GMT
RUN set -o errexit -o nounset     && mkdir /opt/java         && echo "Downloading Liberica NIK"     && LIBERICA_NIK_AMD64_DOWNLOAD_SHA256=a7fbd4c852ef16c870b586660871badea8bd213941ab6c50ced344c181644820     && LIBERICA_NIK_AARCH64_DOWNLOAD_SHA256=60e8a75e2298ebd0b9580b026387a3071ef5d7a0ca786ec3480c29f9ce19069c     && ARCHITECTURE=$(dpkg --print-architecture)     && if [ "${ARCHITECTURE}" = "amd64" ]; then LIBERICA_NIK_ARCHITECTURE=amd64; fi     && if [ "${ARCHITECTURE}" = "arm64" ]; then LIBERICA_NIK_ARCHITECTURE=aarch64; fi     && LIBERICA_NIK_RELEASE_TAG=23.1.13.1+1-21.0.13.1+6     && LIBERICA_NIK_VERSION=23.1.13.1+1     && LIBERICA_NIK_PKG=https://github.com/bell-sw/LibericaNIK/releases/download/${LIBERICA_NIK_RELEASE_TAG}/bellsoft-liberica-vm-openjdk${JAVA_VERSION}-${LIBERICA_NIK_VERSION}-linux-${LIBERICA_NIK_ARCHITECTURE}.tar.gz     && wget --no-verbose --output-document=liberica-nik.tar.gz "${LIBERICA_NIK_PKG}"         && echo "Checking Liberica NIK download hash"     && if [ "${ARCHITECTURE}" = "amd64" ]; then LIBERICA_NIK_DOWNLOAD_SHA256="${LIBERICA_NIK_AMD64_DOWNLOAD_SHA256}"; fi     && if [ "${ARCHITECTURE}" = "arm64" ]; then LIBERICA_NIK_DOWNLOAD_SHA256="${LIBERICA_NIK_AARCH64_DOWNLOAD_SHA256}"; fi     && echo "${LIBERICA_NIK_DOWNLOAD_SHA256} *liberica-nik.tar.gz" | sha256sum --check -         && echo "Installing Liberica NIK"     && mkdir "${JAVA_HOME}"     && tar --extract --gunzip --file liberica-nik.tar.gz --strip-components=1 --directory "${JAVA_HOME}"     && rm liberica-nik.tar.gz     && for bin in "$JAVA_HOME/bin/"*; do         base="$(basename "$bin")";         [ ! -e "/usr/bin/$base" ];         update-alternatives --install "/usr/bin/${base}" "${base}" "${bin}" 1;     done         && echo "Testing Liberica NIK installation"     && java --version     && javac --version     && native-image --version # buildkit
# Mon, 30 Nov 2026 21:31:43 GMT
ENV GRADLE_VERSION=9.9.3
# Mon, 30 Nov 2026 21:31:43 GMT
ARG GRADLE_DOWNLOAD_SHA256=4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
# Mon, 30 Nov 2026 21:31:46 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Mon, 30 Nov 2026 21:31:46 GMT
USER gradle
# Mon, 30 Nov 2026 21:31:47 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Mon, 30 Nov 2026 21:31:47 GMT
USER root
```

-	Layers:
	-	`sha256:f74d428f3a50d80794f319eb7946ab24cf864bf8f7b5ce874517630417932f0c`  
		Last Modified: Tue, 17 Nov 2026 10:29:10 GMT  
		Size: 28.0 MB (28001401 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7ae50350114cd70ac90c63bf0b6483b159abf9da5ecad531686a8c5c4b2def12`  
		Last Modified: Mon, 30 Nov 2026 21:32:22 GMT  
		Size: 4.3 KB (4316 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bcd2f542259dabdfcf3b8e92e608b6f04c7f866a2ce40bdc754940e5e6d44273`  
		Last Modified: Mon, 30 Nov 2026 21:32:29 GMT  
		Size: 123.0 MB (122976025 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:053e1847b3cfe66175947d838ed8811dc3423a7244f5afb5cadb882d250f6c4b`  
		Last Modified: Mon, 30 Nov 2026 21:32:33 GMT  
		Size: 312.1 MB (312104673 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5e927175f1a1d491993d66f532c04901d84af334c9a94d4392eff4ec5f56505e`  
		Last Modified: Mon, 30 Nov 2026 21:32:30 GMT  
		Size: 134.9 MB (134870628 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f417c0071138341dce460d0ff16b6a868c8c767be4b6746de1e694a8f25109fb`  
		Last Modified: Mon, 30 Nov 2026 21:32:23 GMT  
		Size: 29.3 KB (29340 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk21-graal-jammy` - unknown; unknown

```console
$ docker pull gradle@sha256:75face06cd03d80c4c827dcdf2e0120aada362e7c88a8f32b109a35ba8cc27a7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **9.5 MB (9467376 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1b450c4575f333fcdd72015160b8f0b51d3b1fc0098a8fba2532aceb068f4e08`

```dockerfile
```

-	Layers:
	-	`sha256:17f1a7b9c88d35ca0a7c12e1bbf9c0be10172f03e6954b6d342421e347d8673b`  
		Last Modified: Mon, 30 Nov 2026 21:32:22 GMT  
		Size: 9.4 MB (9436373 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8ac141aea1de031ed1f87dc0af7d0521518f27cdd695059b7a8dec29e8c435da`  
		Last Modified: Mon, 30 Nov 2026 21:32:22 GMT  
		Size: 31.0 KB (31003 bytes)  
		MIME: application/vnd.in-toto+json
