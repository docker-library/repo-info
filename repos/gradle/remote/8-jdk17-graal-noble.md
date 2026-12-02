## `gradle:8-jdk17-graal-noble`

```console
$ docker pull gradle@sha256:916e84f2dba8343c63ceb16545616294cfc44c273f0bb26660bae8fcb7b606e8
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `gradle:8-jdk17-graal-noble` - linux; amd64

```console
$ docker pull gradle@sha256:05410c0f920a25fd4d7d81f9bf5bfd2b1f33259bcd1e4ae7c58c593bba614857
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **622.7 MB (622698104 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:59c760f0ade4f6ae72013b2640247b5e9f7b2d556b7edb683b66b69387686619`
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
# Wed, 02 Dec 2026 05:11:02 GMT
CMD ["gradle"]
# Wed, 02 Dec 2026 05:11:02 GMT
ENV GRADLE_HOME=/opt/gradle
# Wed, 02 Dec 2026 05:11:02 GMT
RUN set -o errexit -o nounset     && echo "Renaming ubuntu user and group to gradle"     && groupmod --new-name gradle ubuntu     && mkdir /home/gradle     && usermod --login gradle --home /home/gradle --groups gradle ubuntu     && chown gradle /home/gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Wed, 02 Dec 2026 05:11:02 GMT
VOLUME [/home/gradle/.gradle]
# Wed, 02 Dec 2026 05:11:02 GMT
WORKDIR /home/gradle
# Wed, 02 Dec 2026 05:11:27 GMT
RUN set -o errexit -o nounset     && export DEBIAN_FRONTEND=noninteractive     && apt-get update     && apt-get install --yes --no-install-recommends         make         curl         wget         tar                 binutils         ca-certificates         fontconfig         locales         p11-kit         tzdata         unzip                 gcc         libc-dev         libz-dev         zlib1g-dev                 brz         git         git-lfs         mercurial         openssh-client         subversion     && rm --recursive --force /var/lib/apt/lists/*         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which brz     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Wed, 02 Dec 2026 05:11:27 GMT
ENV JAVA_HOME=/opt/java/graalvm
# Wed, 02 Dec 2026 05:11:27 GMT
ENV JAVA_VERSION=17.0.21.1+6
# Wed, 02 Dec 2026 05:11:37 GMT
RUN set -o errexit -o nounset     && mkdir /opt/java         && echo "Downloading Liberica NIK"     && LIBERICA_NIK_AMD64_DOWNLOAD_SHA256=f7869177d988464665c75beb697fce7974f50ff7c64981b6f8fb2c44fcdd8eeb     && LIBERICA_NIK_AARCH64_DOWNLOAD_SHA256=1df799cc78ee30142cbaaedde353cd5f3a7649d49a7de843d2599ff64db7a00b     && ARCHITECTURE=$(dpkg --print-architecture)     && if [ "${ARCHITECTURE}" = "amd64" ]; then LIBERICA_NIK_ARCHITECTURE=amd64; fi     && if [ "${ARCHITECTURE}" = "arm64" ]; then LIBERICA_NIK_ARCHITECTURE=aarch64; fi     && LIBERICA_NIK_RELEASE_TAG=23.0.14.1+1-17.0.21.1+6     && LIBERICA_NIK_VERSION=23.0.14.1+1     && LIBERICA_NIK_PKG=https://github.com/bell-sw/LibericaNIK/releases/download/${LIBERICA_NIK_RELEASE_TAG}/bellsoft-liberica-vm-openjdk${JAVA_VERSION}-${LIBERICA_NIK_VERSION}-linux-${LIBERICA_NIK_ARCHITECTURE}.tar.gz     && wget --no-verbose --output-document=liberica-nik.tar.gz "${LIBERICA_NIK_PKG}"         && echo "Checking Liberica NIK download hash"     && if [ "${ARCHITECTURE}" = "amd64" ]; then LIBERICA_NIK_DOWNLOAD_SHA256="${LIBERICA_NIK_AMD64_DOWNLOAD_SHA256}"; fi     && if [ "${ARCHITECTURE}" = "arm64" ]; then LIBERICA_NIK_DOWNLOAD_SHA256="${LIBERICA_NIK_AARCH64_DOWNLOAD_SHA256}"; fi     && echo "${LIBERICA_NIK_DOWNLOAD_SHA256} *liberica-nik.tar.gz" | sha256sum --check -         && echo "Installing Liberica NIK"     && mkdir "${JAVA_HOME}"     && tar --extract --gunzip --file liberica-nik.tar.gz --strip-components=1 --directory "${JAVA_HOME}"     && rm liberica-nik.tar.gz     && for bin in "$JAVA_HOME/bin/"*; do         base="$(basename "$bin")";         [ ! -e "/usr/bin/$base" ];         update-alternatives --install "/usr/bin/${base}" "${base}" "${bin}" 1;     done         && echo "Testing Liberica NIK installation"     && java --version     && javac --version     && native-image --version # buildkit
# Wed, 02 Dec 2026 05:11:37 GMT
ENV GRADLE_VERSION=8.14.8
# Wed, 02 Dec 2026 05:11:37 GMT
ARG GRADLE_DOWNLOAD_SHA256=94da89692fc3ca6d2d0ce6bb48548762ea0f1897ba444286f5c7f3759c7af651
# Wed, 02 Dec 2026 05:11:39 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=94da89692fc3ca6d2d0ce6bb48548762ea0f1897ba444286f5c7f3759c7af651
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Wed, 02 Dec 2026 05:11:39 GMT
USER gradle
# Wed, 02 Dec 2026 05:11:40 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=94da89692fc3ca6d2d0ce6bb48548762ea0f1897ba444286f5c7f3759c7af651
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Wed, 02 Dec 2026 05:11:40 GMT
USER root
```

-	Layers:
	-	`sha256:245c91b0e5fdf53496508e0512203aedfb2d8e88a84e17c78745832cfec9fa71`  
		Last Modified: Mon, 23 Nov 2026 11:43:28 GMT  
		Size: 29.8 MB (29793821 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:959504ce91df41220a7ac0c484f95591afcecb6739a09022edcb0eeb0237c807`  
		Last Modified: Wed, 02 Dec 2026 05:12:11 GMT  
		Size: 1.3 KB (1283 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7226b73d0b8fb86e250027aedd3a5dcf1995a62aa0ccbe4a1618f22a7adefa3f`  
		Last Modified: Wed, 02 Dec 2026 05:12:18 GMT  
		Size: 150.9 MB (150863751 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:01238d7d1074dc98fd48c2acb21b626f59d2f73c6634ffb422eea9869a67daf2`  
		Last Modified: Wed, 02 Dec 2026 05:12:21 GMT  
		Size: 302.5 MB (302485012 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:470557b97b09c38e05c09bf41092dcbc57c4bef0c20266d2d9864b28cbb967a7`  
		Last Modified: Wed, 02 Dec 2026 05:12:18 GMT  
		Size: 139.5 MB (139499309 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:dec3e0bb0e5702aacf34052ee6be4f8531f8b69067001658d952647692570dc7`  
		Last Modified: Wed, 02 Dec 2026 05:12:12 GMT  
		Size: 54.9 KB (54896 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:8-jdk17-graal-noble` - unknown; unknown

```console
$ docker pull gradle@sha256:26d9db650f6f8816021991ca50cff37894824bacf2bc7fad701a373924659ba5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **9.1 MB (9054501 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:286a377fa5d289581cb5d4b5cf4049c97e104d21b571a0fa195031e5cda0ae87`

```dockerfile
```

-	Layers:
	-	`sha256:670a781d5f3ef5f39ec2c1155d7f9a3679a97259a7aefa6f95d4ca265bae4945`  
		Last Modified: Wed, 02 Dec 2026 05:12:11 GMT  
		Size: 9.0 MB (9025425 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:afdad188103dfedba32f2e51b9086ee97db1899ed9720d0523feb3928c09cc50`  
		Last Modified: Wed, 02 Dec 2026 05:12:11 GMT  
		Size: 29.1 KB (29076 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:8-jdk17-graal-noble` - linux; arm64 variant v8

```console
$ docker pull gradle@sha256:67a3626348b48a8970360ff938284ab0af3eac68fbeff102d62ab7d3aaaf511c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **611.3 MB (611346399 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c8e47627c10aa08773c1fcb9d43d6fbf81d9f1ddb4110e4c1792b9a3adfc898d`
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
# Wed, 02 Dec 2026 05:10:52 GMT
CMD ["gradle"]
# Wed, 02 Dec 2026 05:10:52 GMT
ENV GRADLE_HOME=/opt/gradle
# Wed, 02 Dec 2026 05:10:52 GMT
RUN set -o errexit -o nounset     && echo "Renaming ubuntu user and group to gradle"     && groupmod --new-name gradle ubuntu     && mkdir /home/gradle     && usermod --login gradle --home /home/gradle --groups gradle ubuntu     && chown gradle /home/gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Wed, 02 Dec 2026 05:10:52 GMT
VOLUME [/home/gradle/.gradle]
# Wed, 02 Dec 2026 05:10:52 GMT
WORKDIR /home/gradle
# Wed, 02 Dec 2026 05:11:18 GMT
RUN set -o errexit -o nounset     && export DEBIAN_FRONTEND=noninteractive     && apt-get update     && apt-get install --yes --no-install-recommends         make         curl         wget         tar                 binutils         ca-certificates         fontconfig         locales         p11-kit         tzdata         unzip                 gcc         libc-dev         libz-dev         zlib1g-dev                 brz         git         git-lfs         mercurial         openssh-client         subversion     && rm --recursive --force /var/lib/apt/lists/*         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which brz     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Wed, 02 Dec 2026 05:11:18 GMT
ENV JAVA_HOME=/opt/java/graalvm
# Wed, 02 Dec 2026 05:11:18 GMT
ENV JAVA_VERSION=17.0.21.1+6
# Wed, 02 Dec 2026 05:11:34 GMT
RUN set -o errexit -o nounset     && mkdir /opt/java         && echo "Downloading Liberica NIK"     && LIBERICA_NIK_AMD64_DOWNLOAD_SHA256=f7869177d988464665c75beb697fce7974f50ff7c64981b6f8fb2c44fcdd8eeb     && LIBERICA_NIK_AARCH64_DOWNLOAD_SHA256=1df799cc78ee30142cbaaedde353cd5f3a7649d49a7de843d2599ff64db7a00b     && ARCHITECTURE=$(dpkg --print-architecture)     && if [ "${ARCHITECTURE}" = "amd64" ]; then LIBERICA_NIK_ARCHITECTURE=amd64; fi     && if [ "${ARCHITECTURE}" = "arm64" ]; then LIBERICA_NIK_ARCHITECTURE=aarch64; fi     && LIBERICA_NIK_RELEASE_TAG=23.0.14.1+1-17.0.21.1+6     && LIBERICA_NIK_VERSION=23.0.14.1+1     && LIBERICA_NIK_PKG=https://github.com/bell-sw/LibericaNIK/releases/download/${LIBERICA_NIK_RELEASE_TAG}/bellsoft-liberica-vm-openjdk${JAVA_VERSION}-${LIBERICA_NIK_VERSION}-linux-${LIBERICA_NIK_ARCHITECTURE}.tar.gz     && wget --no-verbose --output-document=liberica-nik.tar.gz "${LIBERICA_NIK_PKG}"         && echo "Checking Liberica NIK download hash"     && if [ "${ARCHITECTURE}" = "amd64" ]; then LIBERICA_NIK_DOWNLOAD_SHA256="${LIBERICA_NIK_AMD64_DOWNLOAD_SHA256}"; fi     && if [ "${ARCHITECTURE}" = "arm64" ]; then LIBERICA_NIK_DOWNLOAD_SHA256="${LIBERICA_NIK_AARCH64_DOWNLOAD_SHA256}"; fi     && echo "${LIBERICA_NIK_DOWNLOAD_SHA256} *liberica-nik.tar.gz" | sha256sum --check -         && echo "Installing Liberica NIK"     && mkdir "${JAVA_HOME}"     && tar --extract --gunzip --file liberica-nik.tar.gz --strip-components=1 --directory "${JAVA_HOME}"     && rm liberica-nik.tar.gz     && for bin in "$JAVA_HOME/bin/"*; do         base="$(basename "$bin")";         [ ! -e "/usr/bin/$base" ];         update-alternatives --install "/usr/bin/${base}" "${base}" "${bin}" 1;     done         && echo "Testing Liberica NIK installation"     && java --version     && javac --version     && native-image --version # buildkit
# Wed, 02 Dec 2026 05:11:34 GMT
ENV GRADLE_VERSION=8.14.8
# Wed, 02 Dec 2026 05:11:34 GMT
ARG GRADLE_DOWNLOAD_SHA256=94da89692fc3ca6d2d0ce6bb48548762ea0f1897ba444286f5c7f3759c7af651
# Wed, 02 Dec 2026 05:11:36 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=94da89692fc3ca6d2d0ce6bb48548762ea0f1897ba444286f5c7f3759c7af651
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Wed, 02 Dec 2026 05:11:36 GMT
USER gradle
# Wed, 02 Dec 2026 05:11:36 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=94da89692fc3ca6d2d0ce6bb48548762ea0f1897ba444286f5c7f3759c7af651
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Wed, 02 Dec 2026 05:11:36 GMT
USER root
```

-	Layers:
	-	`sha256:4cd80df08cb20bc30affe4e10c7bc9f4298d8c668c6f5bf56444a8caa3bfc0cc`  
		Last Modified: Mon, 23 Nov 2026 11:43:34 GMT  
		Size: 29.0 MB (28964379 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2e6e90798b6e1f2b4bf6b3b5c6e370616deb44271e13a83eb6631727d4eb4b18`  
		Last Modified: Wed, 02 Dec 2026 05:12:09 GMT  
		Size: 1.3 KB (1285 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5044a13d002f3232ddf093abc7284a3ecdd586ed65732f0fca0d32de7c3ffe7f`  
		Last Modified: Wed, 02 Dec 2026 05:12:16 GMT  
		Size: 145.8 MB (145813042 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fe9c7ce7e2c31fdad13369415a6dda1220452649eb57010dc2ba342d29194bbb`  
		Last Modified: Wed, 02 Dec 2026 05:12:19 GMT  
		Size: 297.0 MB (297008829 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7ef48ed44c5a8b0cfe1ec5561dd171fdaebb1d974f363fdd75747778229864e0`  
		Last Modified: Wed, 02 Dec 2026 05:12:16 GMT  
		Size: 139.5 MB (139499309 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ec3b694907de4a11e0f418b21f933456b46f82643c55c61196e65d7e19fe7a58`  
		Last Modified: Wed, 02 Dec 2026 05:12:11 GMT  
		Size: 59.5 KB (59523 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:8-jdk17-graal-noble` - unknown; unknown

```console
$ docker pull gradle@sha256:bc4115780e748b710e34953a63ef5dcf8b02f53766e20e8657ad13fb5e86c976
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **9.1 MB (9074772 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:53812c624cf97465006e5b9e35904e31273e505fd11da9023c6dcf223576984b`

```dockerfile
```

-	Layers:
	-	`sha256:86f09bacae4d4b79531a444142ff39653d4c7e5c4ae3f3ac7257ef2ff8f2512c`  
		Last Modified: Wed, 02 Dec 2026 05:12:10 GMT  
		Size: 9.0 MB (9045508 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:83ae4909ff1c941243e8a0dfb1281f4ce3e388f5154a6c0490cc4ad51390591e`  
		Last Modified: Wed, 02 Dec 2026 05:12:09 GMT  
		Size: 29.3 KB (29264 bytes)  
		MIME: application/vnd.in-toto+json
