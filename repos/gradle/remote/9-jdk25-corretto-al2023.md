## `gradle:9-jdk25-corretto-al2023`

```console
$ docker pull gradle@sha256:d3cfe98a7016f251b7c4e1761fc1797aae2af4b09a5d22121e990a44ff677d8a
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `gradle:9-jdk25-corretto-al2023` - linux; amd64

```console
$ docker pull gradle@sha256:17c2ae7b9896dd899a485653b47590a8319698ed9a807af8bbfd39c7bce5d836
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **475.4 MB (475444877 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0f7cfd55a40406baa1db5f2937d55ded09da67a0d75acd5bf4a0e14a968ada62`
-	Default Command: `["gradle"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:31 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:31 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:24:41 GMT
ARG version=25.0.5.1.2-1
# Wed, 16 Dec 2026 03:24:41 GMT
ARG resource_version=25.0.5.1.2
# Wed, 16 Dec 2026 03:24:41 GMT
ARG package_version=1
# Wed, 16 Dec 2026 03:24:41 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 16 Dec 2026 03:24:41 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:24:41 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
# Wed, 16 Dec 2026 04:36:05 GMT
CMD ["gradle"]
# Wed, 16 Dec 2026 04:36:05 GMT
ENV GRADLE_HOME=/opt/gradle
# Wed, 16 Dec 2026 04:36:05 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Wed, 16 Dec 2026 04:36:05 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Wed, 16 Dec 2026 04:36:05 GMT
VOLUME [/home/gradle/.gradle]
# Wed, 16 Dec 2026 04:36:05 GMT
WORKDIR /home/gradle
# Wed, 16 Dec 2026 04:36:05 GMT
ENV GRADLE_VERSION=9.9.4
# Wed, 16 Dec 2026 04:36:05 GMT
ARG GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
# Wed, 16 Dec 2026 04:36:10 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Wed, 16 Dec 2026 04:36:10 GMT
USER gradle
# Wed, 16 Dec 2026 04:36:10 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Wed, 16 Dec 2026 04:36:10 GMT
USER root
```

-	Layers:
	-	`sha256:a7caf38424348cf245e3eb239b4cd9aa80cb046ecc56de494cc9790864795cfe`  
		Last Modified: Thu, 10 Dec 2026 00:07:06 GMT  
		Size: 54.6 MB (54623891 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c48fc54c6ef41c3b437afa4a01b50514871ac39cfc48673b7b0d7efc9313fa1d`  
		Last Modified: Wed, 16 Dec 2026 03:25:33 GMT  
		Size: 189.6 MB (189647902 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:33da2e6bb2ab26c6b115c59cbaa56c338894b4f6560d2681d2ec945e0c01b83a`  
		Last Modified: Wed, 16 Dec 2026 04:37:03 GMT  
		Size: 96.2 MB (96174482 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:62dba89520ec4f297a582dc3c99910e159b8498caf3188baebd291ae0976f6bd`  
		Last Modified: Wed, 16 Dec 2026 04:36:59 GMT  
		Size: 1.6 KB (1646 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4c1091807058ca29d484ff1a748f7f12e1c65a6152b369c6064af3d72e8815fd`  
		Last Modified: Wed, 16 Dec 2026 04:37:04 GMT  
		Size: 135.0 MB (134971314 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:012f05c9f6ed6365fce894070d6e1b86fd21634bcaaf77cde7fa847e6ae28017`  
		Last Modified: Wed, 16 Dec 2026 04:36:59 GMT  
		Size: 25.6 KB (25610 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk25-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:20148e53f7639fd825b962e210ed43e6f6ce5fa1a04cad43ea92f8fdb783abeb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **13.1 MB (13102373 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1269d4e50f2376fbd3defe3accb1b6800f031b60d6348d24049243c7fc6bd08d`

```dockerfile
```

-	Layers:
	-	`sha256:ee92bcfc927eeb14efc849c23ddfd3d5bea2029d53a0cd31443050926b9c0cfb`  
		Last Modified: Wed, 16 Dec 2026 04:37:00 GMT  
		Size: 13.1 MB (13080105 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7d68c74659588d36cfa9e511f2f3e92d476c863514cad98cda417ba8c9974d0f`  
		Last Modified: Wed, 16 Dec 2026 04:36:59 GMT  
		Size: 22.3 KB (22268 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:9-jdk25-corretto-al2023` - linux; arm64 variant v8

```console
$ docker pull gradle@sha256:5b367d55d5ad15f03bb259aa0507e0bc4c693fa8f1d865ddb621dc4c7ab1dbf4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **471.6 MB (471585951 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5546b3991b1ee41caf1e47ecfec8571dda52c848a477fbdb2045347c3712d453`
-	Default Command: `["gradle"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:27 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:27 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:53:09 GMT
ARG version=25.0.5.1.2-1
# Wed, 16 Dec 2026 03:53:09 GMT
ARG resource_version=25.0.5.1.2
# Wed, 16 Dec 2026 03:53:09 GMT
ARG package_version=1
# Wed, 16 Dec 2026 03:53:09 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 16 Dec 2026 03:53:09 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:53:09 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
# Wed, 16 Dec 2026 04:54:52 GMT
CMD ["gradle"]
# Wed, 16 Dec 2026 04:54:52 GMT
ENV GRADLE_HOME=/opt/gradle
# Wed, 16 Dec 2026 04:54:52 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Wed, 16 Dec 2026 04:54:52 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Wed, 16 Dec 2026 04:54:52 GMT
VOLUME [/home/gradle/.gradle]
# Wed, 16 Dec 2026 04:54:52 GMT
WORKDIR /home/gradle
# Wed, 16 Dec 2026 04:54:52 GMT
ENV GRADLE_VERSION=9.9.4
# Wed, 16 Dec 2026 04:54:52 GMT
ARG GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
# Wed, 16 Dec 2026 04:54:55 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Wed, 16 Dec 2026 04:54:55 GMT
USER gradle
# Wed, 16 Dec 2026 04:54:56 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Wed, 16 Dec 2026 04:54:56 GMT
USER root
```

-	Layers:
	-	`sha256:00016ca5cecd76d13bbe45e08bca94fa0a7be70b29a34441c17287d12f60e84a`  
		Last Modified: Thu, 10 Dec 2026 01:06:54 GMT  
		Size: 53.5 MB (53487794 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d3be8a58dcf13deaab799ae0c9f2592e4ea1e5b56da16c9b489ef164bfb51054`  
		Last Modified: Wed, 16 Dec 2026 03:54:02 GMT  
		Size: 187.5 MB (187535212 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9ff2664baadce3d8f54f3ddeb2cc868de99c53aa03c423535d815d3d513bd14f`  
		Last Modified: Wed, 16 Dec 2026 04:56:17 GMT  
		Size: 95.6 MB (95560615 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e1b160015e8014d100c15edc120d88d341df1a089e1f402c84aa661e2422f87e`  
		Last Modified: Wed, 16 Dec 2026 04:56:13 GMT  
		Size: 1.6 KB (1645 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:746760af08e3934397b245484ee65dffa74d983b91408f23601f1e9f11a47c7c`  
		Last Modified: Wed, 16 Dec 2026 04:56:18 GMT  
		Size: 135.0 MB (134971317 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:938e7deeb0fae53284b7bde7b8a108210a927e088a2d2ef6b52c3e1d28737b41`  
		Last Modified: Wed, 16 Dec 2026 04:56:13 GMT  
		Size: 29.3 KB (29336 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk25-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:c9210a5ba50c3425eeb5a47cf722aa886344de6339994c0fe689cf741ded73f7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **13.1 MB (13101633 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a175ed9f8139a721a5de6c2adaa2deab37bf0b076fc3698618664b3194f0af94`

```dockerfile
```

-	Layers:
	-	`sha256:ef94b12fbb02d3eac67ac77d801d27d4d38372bf4e866887d9e6b944d239f8b7`  
		Last Modified: Wed, 16 Dec 2026 04:56:14 GMT  
		Size: 13.1 MB (13079143 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ecb059b9a1c3b8ec1e9fe3e72678995c151320ce872a1f7052e8a70f1a116fc4`  
		Last Modified: Wed, 16 Dec 2026 04:56:13 GMT  
		Size: 22.5 KB (22490 bytes)  
		MIME: application/vnd.in-toto+json
