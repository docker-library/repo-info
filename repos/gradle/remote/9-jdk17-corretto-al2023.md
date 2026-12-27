## `gradle:9-jdk17-corretto-al2023`

```console
$ docker pull gradle@sha256:2736e7a4cbc280f6c7c1674946cdceae8881e89690a716549a607d664680647c
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `gradle:9-jdk17-corretto-al2023` - linux; amd64

```console
$ docker pull gradle@sha256:4f0ed1bc1742b91f3880d67308d9d356eee9a2a90e78bac250a5d592ba3797e8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **443.3 MB (443261169 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bdee617bee174c91f318206f600a6b6ea1ff7c1cdaea442e54c6d834ae7f5ca3`
-	Default Command: `["gradle"]`

```dockerfile
# Sat, 26 Dec 2026 23:04:55 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:04:55 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:21:53 GMT
ARG version=17.0.21.1.2-1
# Sat, 26 Dec 2026 23:21:53 GMT
ARG resource_version=17.0.21.1.2
# Sat, 26 Dec 2026 23:21:53 GMT
ARG package_version=1
# Sat, 26 Dec 2026 23:21:53 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 26 Dec 2026 23:21:53 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:21:53 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
# Sun, 27 Dec 2026 00:10:50 GMT
CMD ["gradle"]
# Sun, 27 Dec 2026 00:10:50 GMT
ENV GRADLE_HOME=/opt/gradle
# Sun, 27 Dec 2026 00:10:50 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Sun, 27 Dec 2026 00:10:50 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Sun, 27 Dec 2026 00:10:50 GMT
VOLUME [/home/gradle/.gradle]
# Sun, 27 Dec 2026 00:10:50 GMT
WORKDIR /home/gradle
# Sun, 27 Dec 2026 00:10:50 GMT
ENV GRADLE_VERSION=9.9.4
# Sun, 27 Dec 2026 00:10:50 GMT
ARG GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
# Sun, 27 Dec 2026 00:10:52 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Sun, 27 Dec 2026 00:10:52 GMT
USER gradle
# Sun, 27 Dec 2026 00:10:53 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Sun, 27 Dec 2026 00:10:53 GMT
USER root
```

-	Layers:
	-	`sha256:eec942b454286701589dac3735e1f5021c46c7af2c24c0116d5cc4fe98400ebc`  
		Last Modified: Sun, 20 Dec 2026 02:22:09 GMT  
		Size: 54.6 MB (54648153 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d29f0413b14d5ae891aa38421b72ebf47e8824b1d52d440f835feea844a5731f`  
		Last Modified: Sat, 26 Dec 2026 23:22:35 GMT  
		Size: 157.4 MB (157429536 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7ed9cdfdc26c2806a80c26b76fd3ad8469a8d49800d44521beb5e45f684df6a0`  
		Last Modified: Sun, 27 Dec 2026 00:11:48 GMT  
		Size: 96.2 MB (96184881 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:45327740e806ded607b09613b6230d6f5f5e8a195daa258baebbe1df55b6bd59`  
		Last Modified: Sun, 27 Dec 2026 00:11:44 GMT  
		Size: 1.6 KB (1645 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4179e8760e4917de47626faaaed6872d5104c5d42f1826a1336b4e4f27d5e074`  
		Last Modified: Sun, 27 Dec 2026 00:11:49 GMT  
		Size: 135.0 MB (134971309 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:83de638ce663af56b75c46eeecbebad24ec7df9df31a39325bb1f3867943d290`  
		Last Modified: Sun, 27 Dec 2026 00:11:44 GMT  
		Size: 25.6 KB (25613 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk17-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:02003b44ab7cd03d26f180dcb906e7d14dd1bda9970070fa649ed4ee230280e5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **13.1 MB (13087005 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ec28f816f930b4281a698719ce79fa055acae03856ead753789318a3d172d6b3`

```dockerfile
```

-	Layers:
	-	`sha256:9713dcddb1cb34959df48243ba60562c43901135e2b0e3d373e2d1d2e5162b25`  
		Last Modified: Sun, 27 Dec 2026 00:11:45 GMT  
		Size: 13.1 MB (13065508 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:3c314e0973fde11928098d7592fca06e9a4cb90b79ac4a0d1f806caf3f6acb85`  
		Last Modified: Sun, 27 Dec 2026 00:11:44 GMT  
		Size: 21.5 KB (21497 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:9-jdk17-corretto-al2023` - linux; arm64 variant v8

```console
$ docker pull gradle@sha256:3a69329c763d34f94b36f9275459ab7e36869acf329a5489d4d47fa8196e4e92
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **440.4 MB (440366243 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7d675618771c7f943c7d58f8951857adef7c85e750a2c02dfac7720d520e7da1`
-	Default Command: `["gradle"]`

```dockerfile
# Sat, 26 Dec 2026 23:07:12 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:07:12 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:28:36 GMT
ARG version=17.0.21.1.2-1
# Sat, 26 Dec 2026 23:28:36 GMT
ARG resource_version=17.0.21.1.2
# Sat, 26 Dec 2026 23:28:36 GMT
ARG package_version=1
# Sat, 26 Dec 2026 23:28:36 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 26 Dec 2026 23:28:36 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:28:36 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
# Sun, 27 Dec 2026 00:11:01 GMT
CMD ["gradle"]
# Sun, 27 Dec 2026 00:11:01 GMT
ENV GRADLE_HOME=/opt/gradle
# Sun, 27 Dec 2026 00:11:01 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Sun, 27 Dec 2026 00:11:01 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Sun, 27 Dec 2026 00:11:01 GMT
VOLUME [/home/gradle/.gradle]
# Sun, 27 Dec 2026 00:11:01 GMT
WORKDIR /home/gradle
# Sun, 27 Dec 2026 00:11:01 GMT
ENV GRADLE_VERSION=9.9.4
# Sun, 27 Dec 2026 00:11:01 GMT
ARG GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
# Sun, 27 Dec 2026 00:11:04 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Sun, 27 Dec 2026 00:11:04 GMT
USER gradle
# Sun, 27 Dec 2026 00:11:04 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Sun, 27 Dec 2026 00:11:04 GMT
USER root
```

-	Layers:
	-	`sha256:d0937867755f7d1ccdb57de32bd31f652e79822c8234f0119b59bf4560549fe7`  
		Last Modified: Sun, 20 Dec 2026 02:22:09 GMT  
		Size: 53.5 MB (53511626 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9399d44d5d67ed691d8a2b98b65d8d3c70f6282fcd8cc83c45f881fc5cb357b6`  
		Last Modified: Sat, 26 Dec 2026 23:29:24 GMT  
		Size: 156.3 MB (156293533 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:44067df32f25f7a7c7f86667f792fc33f0e9f287e31d06aee23e82c2c7853f63`  
		Last Modified: Sun, 27 Dec 2026 00:12:03 GMT  
		Size: 95.6 MB (95558762 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b0c0cedd6cc19e33e162c06b46973d0fb925d110b5ae026ebef452036ccb2474`  
		Last Modified: Sun, 27 Dec 2026 00:11:59 GMT  
		Size: 1.6 KB (1646 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0edb0affb8d9c867a79d22149489427ba5f5e31ee3b8d8327d1b6d36efca1616`  
		Last Modified: Sun, 27 Dec 2026 00:12:04 GMT  
		Size: 135.0 MB (134971316 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4de4da5172ed5d18a8520882ac56465028b312085c8e7f82c5fe6188d5715024`  
		Last Modified: Sun, 27 Dec 2026 00:11:59 GMT  
		Size: 29.3 KB (29328 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk17-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:4bbb97e1152c567a30b3b75de53ba0f54acb3bf914a92edd707b87189633dc89
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **13.1 MB (13086201 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:87033ce64cda8b3965414616f92d08024b57cdba29bcd55f9635ec99bd234275`

```dockerfile
```

-	Layers:
	-	`sha256:8b68b2409310ebd130bbef1ff202131afbdf46e428bfdedc8d8981aacc7edba8`  
		Last Modified: Sun, 27 Dec 2026 00:12:00 GMT  
		Size: 13.1 MB (13064508 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:11478f1a4f4362c31288db423569ef69d07ba9297ef7ecb13d996ace2180923b`  
		Last Modified: Sun, 27 Dec 2026 00:11:59 GMT  
		Size: 21.7 KB (21693 bytes)  
		MIME: application/vnd.in-toto+json
