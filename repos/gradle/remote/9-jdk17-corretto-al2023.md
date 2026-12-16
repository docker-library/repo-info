## `gradle:9-jdk17-corretto-al2023`

```console
$ docker pull gradle@sha256:0a8e9e513ae9e685773b854075ffa3fadb3a9d6a540cb991d71925a38b671e28
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `gradle:9-jdk17-corretto-al2023` - linux; amd64

```console
$ docker pull gradle@sha256:185bc7e939ff16a5b0011be6689650af1f89b0d85e864cdc8fad846b4f1df6bf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **443.2 MB (443222492 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:491e40ba6859f1b964045f64d48d1d1e3d545461ffe87148d62586acca9f1dc6`
-	Default Command: `["gradle"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:31 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:31 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:20:29 GMT
ARG version=17.0.21.1.2-1
# Wed, 16 Dec 2026 03:20:29 GMT
ARG resource_version=17.0.21.1.2
# Wed, 16 Dec 2026 03:20:29 GMT
ARG package_version=1
# Wed, 16 Dec 2026 03:20:29 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 16 Dec 2026 03:20:29 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:20:29 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
# Wed, 16 Dec 2026 04:36:06 GMT
CMD ["gradle"]
# Wed, 16 Dec 2026 04:36:06 GMT
ENV GRADLE_HOME=/opt/gradle
# Wed, 16 Dec 2026 04:36:06 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Wed, 16 Dec 2026 04:36:06 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Wed, 16 Dec 2026 04:36:06 GMT
VOLUME [/home/gradle/.gradle]
# Wed, 16 Dec 2026 04:36:06 GMT
WORKDIR /home/gradle
# Wed, 16 Dec 2026 04:36:06 GMT
ENV GRADLE_VERSION=9.9.4
# Wed, 16 Dec 2026 04:36:06 GMT
ARG GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
# Wed, 16 Dec 2026 04:36:09 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Wed, 16 Dec 2026 04:36:09 GMT
USER gradle
# Wed, 16 Dec 2026 04:36:09 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Wed, 16 Dec 2026 04:36:09 GMT
USER root
```

-	Layers:
	-	`sha256:a7caf38424348cf245e3eb239b4cd9aa80cb046ecc56de494cc9790864795cfe`  
		Last Modified: Thu, 10 Dec 2026 00:07:06 GMT  
		Size: 54.6 MB (54623891 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e5009b06f7412f092e906c4bd0654f5630dab6ecbe34ff3f43c659da19ea2c41`  
		Last Modified: Wed, 16 Dec 2026 03:21:18 GMT  
		Size: 157.4 MB (157428727 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:085732b0c74c578eab95e74c662fadf0e9ccfbe2ad4d93cf97b48eba034da03e`  
		Last Modified: Wed, 16 Dec 2026 04:37:06 GMT  
		Size: 96.2 MB (96171275 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c030f5cd4dc7a43807683a4d14c84daf9ea44f79f4f7995fd7c619ed571074c2`  
		Last Modified: Wed, 16 Dec 2026 04:37:02 GMT  
		Size: 1.6 KB (1647 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c443b239e59fc1d81120c6a8a9501a6948f39f6c7b1ca35d49d5c01ae13f46ed`  
		Last Modified: Wed, 16 Dec 2026 04:37:00 GMT  
		Size: 135.0 MB (134971312 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e97a0e300977d964ffc0a29f21f7ffa644299fd83131bbaf58345b30224b643c`  
		Last Modified: Wed, 16 Dec 2026 04:37:02 GMT  
		Size: 25.6 KB (25608 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk17-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:0d64b09f6de9691d9b238c42c0eac8b12e6d6c3f469b35496a60e781493032a5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **13.1 MB (13087002 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:dc1e1ec7aaee06efda03a55d3ac6c4707f9f4249f0eeb082c39037dff5e356e3`

```dockerfile
```

-	Layers:
	-	`sha256:fa5df093258f705d1d51d843deec8ac3b3893ef46d8dd6437a6f015a8e6400c7`  
		Last Modified: Wed, 16 Dec 2026 04:37:03 GMT  
		Size: 13.1 MB (13065506 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:a4157b0290c8eb50eda27a63da977fd61a6ecab83fe734cd351cbd272ca2bb59`  
		Last Modified: Wed, 16 Dec 2026 04:37:02 GMT  
		Size: 21.5 KB (21496 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:9-jdk17-corretto-al2023` - linux; arm64 variant v8

```console
$ docker pull gradle@sha256:66d753a218638d6922790c2c95cc484edaf97d44264ea21f1f3f971b1f8515f2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **440.3 MB (440336967 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:38bad282a2da693ee7f68d96f96035948c96fd7532aa9685b6e784db4ed252b0`
-	Default Command: `["gradle"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:27 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:27 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:47:58 GMT
ARG version=17.0.21.1.2-1
# Wed, 16 Dec 2026 03:47:58 GMT
ARG resource_version=17.0.21.1.2
# Wed, 16 Dec 2026 03:47:58 GMT
ARG package_version=1
# Wed, 16 Dec 2026 03:47:58 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 16 Dec 2026 03:47:58 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:47:58 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
# Wed, 16 Dec 2026 04:55:13 GMT
CMD ["gradle"]
# Wed, 16 Dec 2026 04:55:13 GMT
ENV GRADLE_HOME=/opt/gradle
# Wed, 16 Dec 2026 04:55:13 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Wed, 16 Dec 2026 04:55:13 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Wed, 16 Dec 2026 04:55:13 GMT
VOLUME [/home/gradle/.gradle]
# Wed, 16 Dec 2026 04:55:13 GMT
WORKDIR /home/gradle
# Wed, 16 Dec 2026 04:55:13 GMT
ENV GRADLE_VERSION=9.9.4
# Wed, 16 Dec 2026 04:55:13 GMT
ARG GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
# Wed, 16 Dec 2026 04:55:16 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Wed, 16 Dec 2026 04:55:16 GMT
USER gradle
# Wed, 16 Dec 2026 04:55:17 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Wed, 16 Dec 2026 04:55:17 GMT
USER root
```

-	Layers:
	-	`sha256:00016ca5cecd76d13bbe45e08bca94fa0a7be70b29a34441c17287d12f60e84a`  
		Last Modified: Thu, 10 Dec 2026 01:06:54 GMT  
		Size: 53.5 MB (53487794 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4b5990ced06b50d2a31b8ac114055219071d7befd8c3af79a341a3172b755b9b`  
		Last Modified: Wed, 16 Dec 2026 03:48:48 GMT  
		Size: 156.3 MB (156292760 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3839504b9de6cab18714ce7027fb3442870a00dda88274d3fffd155d21214c1e`  
		Last Modified: Wed, 16 Dec 2026 04:56:22 GMT  
		Size: 95.6 MB (95554090 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f2e97df675e565a26f61e8f8718c12617868a148f310e1334c861bc8431ecd3d`  
		Last Modified: Wed, 16 Dec 2026 04:56:17 GMT  
		Size: 1.6 KB (1646 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bcd00617cd2753d8c360aca89e0f527bcd19aefbceb54a6cf5aeea4be364e007`  
		Last Modified: Wed, 16 Dec 2026 04:56:23 GMT  
		Size: 135.0 MB (134971314 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5ac486e2e72f2051396d1b87ba43abe3fd52abbd8ad6efbf567540b2faa8640e`  
		Last Modified: Wed, 16 Dec 2026 04:56:17 GMT  
		Size: 29.3 KB (29331 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk17-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:0c92f52b09b43503a8be894ef9cabad4df93a149f589b9873ac41908b38f4d1e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **13.1 MB (13086200 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b61a609f6c473c788a7476dce9424245bad2210552f3965d535b587cb190f67a`

```dockerfile
```

-	Layers:
	-	`sha256:b7d6abe812ef8b116bbda311be8003efd6352cbfad507c11126c6d50a7d98fa5`  
		Last Modified: Wed, 16 Dec 2026 04:56:18 GMT  
		Size: 13.1 MB (13064506 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2e13f5348e6ce5865c102fd6e5c7a2dfeaa40780f3f8ca1f0178a441254dc1c7`  
		Last Modified: Wed, 16 Dec 2026 04:56:17 GMT  
		Size: 21.7 KB (21694 bytes)  
		MIME: application/vnd.in-toto+json
