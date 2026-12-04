## `gradle:9-jdk27-corretto-al2023`

```console
$ docker pull gradle@sha256:cef4f44b17c7a0f8e14839a08ad66977d453e60454760903b8cb6489feeac36a
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `gradle:9-jdk27-corretto-al2023` - linux; amd64

```console
$ docker pull gradle@sha256:9dfb0e052f830abd01d0775d4ca75937071175a6b0fa4e9158a73d234b205fb1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **477.5 MB (477475783 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e19c50ec9e1a429a5f53b895d7f4bf0b3fa4fde0a69ef1a2ad9b875571597b3e`
-	Default Command: `["gradle"]`

```dockerfile
# Fri, 04 Dec 2026 02:08:38 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 02:08:38 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:11:57 GMT
ARG version=27.0.1.1.4-1
# Fri, 04 Dec 2026 03:11:57 GMT
ARG resource_version=27.0.1.1.4
# Fri, 04 Dec 2026 03:11:57 GMT
ARG package_version=1
# Fri, 04 Dec 2026 03:11:57 GMT
# ARGS: version=27.0.1.1.4-1 resource_version=27.0.1.1.4 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-27-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-27-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 03:11:57 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 03:11:57 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
# Fri, 04 Dec 2026 04:09:56 GMT
CMD ["gradle"]
# Fri, 04 Dec 2026 04:09:56 GMT
ENV GRADLE_HOME=/opt/gradle
# Fri, 04 Dec 2026 04:09:56 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Fri, 04 Dec 2026 04:09:56 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Fri, 04 Dec 2026 04:09:56 GMT
VOLUME [/home/gradle/.gradle]
# Fri, 04 Dec 2026 04:09:56 GMT
WORKDIR /home/gradle
# Fri, 04 Dec 2026 04:09:56 GMT
ENV GRADLE_VERSION=9.9.3
# Fri, 04 Dec 2026 04:09:56 GMT
ARG GRADLE_DOWNLOAD_SHA256=4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
# Fri, 04 Dec 2026 04:09:59 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Fri, 04 Dec 2026 04:09:59 GMT
USER gradle
# Fri, 04 Dec 2026 04:09:59 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Fri, 04 Dec 2026 04:09:59 GMT
USER root
```

-	Layers:
	-	`sha256:4068529981df3ea9826c7e385c8246b6636bb132fd718e4981c48b3280ccd6ea`  
		Last Modified: Fri, 27 Nov 2026 19:41:43 GMT  
		Size: 54.6 MB (54565834 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:13b26fd80b302daeb7b0e0384415e1b18433f3a1e1821642cbeb7110bc4644f1`  
		Last Modified: Fri, 04 Dec 2026 03:12:19 GMT  
		Size: 192.0 MB (192023206 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:67233501ebb360cff879739a29074829afa3d95a7cf01511e39c50d0f83fda58`  
		Last Modified: Fri, 04 Dec 2026 04:10:31 GMT  
		Size: 96.0 MB (95988824 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a9c9f9ec07f091c4f412e8d7b329b89f87950a4899cc28430878bf78472847af`  
		Last Modified: Fri, 04 Dec 2026 04:10:27 GMT  
		Size: 1.6 KB (1644 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:52c8d963baa63300141337fba8f660cf85f3293d3984b76734d6972f5d96f7e4`  
		Last Modified: Fri, 04 Dec 2026 04:10:31 GMT  
		Size: 134.9 MB (134870636 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:07a034a82a90bd3aa46337db9007d6acffda367e2edef7d807a5100bad91d867`  
		Last Modified: Fri, 04 Dec 2026 04:10:27 GMT  
		Size: 25.6 KB (25607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk27-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:fdedd7656c03c3b276bba3c5fd3cc55bf26d20b095cac2a10f1dacb7b59581a0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **12.7 MB (12696426 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:41d99afdf9948c6a76456f3c0af7807cc2978fdf371192b8afb0fcf38a1c1175`

```dockerfile
```

-	Layers:
	-	`sha256:be34dbb51dfa9ca9050a25f59a05bdd444f1ee7c310e04a05da7b6549cad5ed3`  
		Last Modified: Fri, 04 Dec 2026 04:10:27 GMT  
		Size: 12.7 MB (12674775 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9a0cdf874212f0e97bb4b77d06c6e8d83e4326b5a6a687e19ee5460399ccd918`  
		Last Modified: Fri, 04 Dec 2026 04:10:27 GMT  
		Size: 21.7 KB (21651 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:9-jdk27-corretto-al2023` - linux; arm64 variant v8

```console
$ docker pull gradle@sha256:509e7deea284ed0ac064547104629d4ed0b1c5e80008bfbf02ffc8e42c52dec6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **473.9 MB (473932786 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5f6c37a60e5a8b246e24d5452d6e9fa7fc0a39225926cca91cf849bd4f8272cb`
-	Default Command: `["gradle"]`

```dockerfile
# Fri, 04 Dec 2026 02:08:12 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 02:08:12 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:12:10 GMT
ARG version=27.0.1.1.4-1
# Fri, 04 Dec 2026 03:12:10 GMT
ARG resource_version=27.0.1.1.4
# Fri, 04 Dec 2026 03:12:10 GMT
ARG package_version=1
# Fri, 04 Dec 2026 03:12:10 GMT
# ARGS: version=27.0.1.1.4-1 resource_version=27.0.1.1.4 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-27-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-27-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 03:12:10 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 03:12:10 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
# Fri, 04 Dec 2026 04:09:46 GMT
CMD ["gradle"]
# Fri, 04 Dec 2026 04:09:46 GMT
ENV GRADLE_HOME=/opt/gradle
# Fri, 04 Dec 2026 04:09:46 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Fri, 04 Dec 2026 04:09:46 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Fri, 04 Dec 2026 04:09:46 GMT
VOLUME [/home/gradle/.gradle]
# Fri, 04 Dec 2026 04:09:46 GMT
WORKDIR /home/gradle
# Fri, 04 Dec 2026 04:09:46 GMT
ENV GRADLE_VERSION=9.9.3
# Fri, 04 Dec 2026 04:09:46 GMT
ARG GRADLE_DOWNLOAD_SHA256=4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
# Fri, 04 Dec 2026 04:09:49 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Fri, 04 Dec 2026 04:09:49 GMT
USER gradle
# Fri, 04 Dec 2026 04:09:50 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Fri, 04 Dec 2026 04:09:50 GMT
USER root
```

-	Layers:
	-	`sha256:822ea94a1a4f8a1a48caf91a2da6d87f7457d193a4f56545151ba62156b81bf0`  
		Last Modified: Fri, 27 Nov 2026 19:41:55 GMT  
		Size: 53.4 MB (53449369 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8a64c6f9fe7d3f5e58611a4788e21b03df35676252d2c9793c56bbe5aee9a2d9`  
		Last Modified: Fri, 04 Dec 2026 03:12:36 GMT  
		Size: 190.2 MB (190189658 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a29cb18eefa84c20cd62febe9e22b3be949a29e4da2024ba73077bb2c6d2d3be`  
		Last Modified: Fri, 04 Dec 2026 04:10:23 GMT  
		Size: 95.4 MB (95392111 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f15f6a7fb819a4015ece653d7fb8d3050bb450f61ef98ce177b88c3f87f556f4`  
		Last Modified: Fri, 04 Dec 2026 04:10:20 GMT  
		Size: 1.6 KB (1644 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4925c0dd53b73950abff0664e414e11ec3ee41affc6cc4cd645cf9533321d533`  
		Last Modified: Fri, 04 Dec 2026 04:10:24 GMT  
		Size: 134.9 MB (134870636 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d06a30fbde4a3ed6e415edfd0629c6f352787fd8a43191fdf1ff99b44334483c`  
		Last Modified: Fri, 04 Dec 2026 04:10:20 GMT  
		Size: 29.3 KB (29336 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk27-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:e64da853e4acc57ebeaa6da9b74fe1e16de53b43dbddf5eb2f5c614385e02c4c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **12.7 MB (12695627 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:81aa0437a4f4bc0b3b8c583c464816c8196e8b38c1b480c2e7aab56b4ec99dd8`

```dockerfile
```

-	Layers:
	-	`sha256:baadd14904c0986397ca6c1f6effb057f7f239794048c0e57e70bc8a5f4a6efd`  
		Last Modified: Fri, 04 Dec 2026 04:10:20 GMT  
		Size: 12.7 MB (12673779 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ffa2d0160626dbeb107cd61816943c3bfe51e70836d73986ab3a58f91971d43b`  
		Last Modified: Fri, 04 Dec 2026 04:10:20 GMT  
		Size: 21.8 KB (21848 bytes)  
		MIME: application/vnd.in-toto+json
