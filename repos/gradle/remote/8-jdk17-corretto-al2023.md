## `gradle:8-jdk17-corretto-al2023`

```console
$ docker pull gradle@sha256:2db2824ff344ca184888ae1efa04db4aad38cbb9111817b6c946ee0cd0d567af
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `gradle:8-jdk17-corretto-al2023` - linux; amd64

```console
$ docker pull gradle@sha256:4b77bb26d535052071763137411af9bd15952e5638a9fa1672aab7c10dadc1d0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **445.2 MB (445232126 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0a9729c9963adeb30a358129f706da8f4dd671988624ef83b1f47c5308ee4b84`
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
# Sun, 27 Dec 2026 00:11:13 GMT
CMD ["gradle"]
# Sun, 27 Dec 2026 00:11:13 GMT
ENV GRADLE_HOME=/opt/gradle
# Sun, 27 Dec 2026 00:11:13 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Sun, 27 Dec 2026 00:11:13 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Sun, 27 Dec 2026 00:11:13 GMT
VOLUME [/home/gradle/.gradle]
# Sun, 27 Dec 2026 00:11:13 GMT
WORKDIR /home/gradle
# Sun, 27 Dec 2026 00:11:13 GMT
ENV GRADLE_VERSION=8.14.9
# Sun, 27 Dec 2026 00:11:13 GMT
ARG GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
# Sun, 27 Dec 2026 00:11:16 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Sun, 27 Dec 2026 00:11:16 GMT
USER gradle
# Sun, 27 Dec 2026 00:11:17 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Sun, 27 Dec 2026 00:11:17 GMT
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
	-	`sha256:e5c87ece864b5303fdfc1001a2ac2fbd7886c23b199a7beed34fb3bd861f4ab5`  
		Last Modified: Sun, 27 Dec 2026 00:12:08 GMT  
		Size: 96.2 MB (96185140 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f8e01988133000563b6c841ba272dd1875639a4e1944de38734c8eda518bc0b9`  
		Last Modified: Sun, 27 Dec 2026 00:12:04 GMT  
		Size: 1.6 KB (1648 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4ddbd3d9962f6652ceb9c72f688aa9f04f7beab762da27128d983e9042124ce2`  
		Last Modified: Sun, 27 Dec 2026 00:12:09 GMT  
		Size: 136.9 MB (136912715 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2ef8db2938e1678a52dcf7e0a6d09a78cb4405e80e8970c7dfdae31e4696c026`  
		Last Modified: Sun, 27 Dec 2026 00:12:04 GMT  
		Size: 54.9 KB (54902 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:8-jdk17-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:58276588e846d70d1c4c76e3ae9cf0c5a4b8512723df2e16115a655cadf05334
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **12.9 MB (12920251 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bc4e9b93ca9cb64dbd0ba0c52ded6e4a006c4458c58321918a8a1ca6fdb5aec1`

```dockerfile
```

-	Layers:
	-	`sha256:40f7b4ec5535f29c4f295fb7ba601d72e686f280ce813b4c5d899a3e34f0e810`  
		Last Modified: Sun, 27 Dec 2026 00:12:05 GMT  
		Size: 12.9 MB (12899386 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6fa7e9a3865fa8d784a729484e7a21e4d8a9dcca0d13f17121eabced20889a6b`  
		Last Modified: Sun, 27 Dec 2026 00:12:04 GMT  
		Size: 20.9 KB (20865 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:8-jdk17-corretto-al2023` - linux; arm64 variant v8

```console
$ docker pull gradle@sha256:eb7386423949eab6701d58131b8840a955f263c03e55d7b73e7584b227f392a7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **442.3 MB (442338057 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:857be7fc8b3bb42b8079fa49eadcab00ec6367121e0e059f565e6fecceb38eab`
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
# Sun, 27 Dec 2026 00:11:00 GMT
CMD ["gradle"]
# Sun, 27 Dec 2026 00:11:00 GMT
ENV GRADLE_HOME=/opt/gradle
# Sun, 27 Dec 2026 00:11:00 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Sun, 27 Dec 2026 00:11:01 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Sun, 27 Dec 2026 00:11:01 GMT
VOLUME [/home/gradle/.gradle]
# Sun, 27 Dec 2026 00:11:01 GMT
WORKDIR /home/gradle
# Sun, 27 Dec 2026 00:11:01 GMT
ENV GRADLE_VERSION=8.14.9
# Sun, 27 Dec 2026 00:11:01 GMT
ARG GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
# Sun, 27 Dec 2026 00:11:03 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Sun, 27 Dec 2026 00:11:03 GMT
USER gradle
# Sun, 27 Dec 2026 00:11:04 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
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
	-	`sha256:f07ee8c4b48b83d897f67ddf7ef5da0e71d0170e89fb2884bbc1de55e00f5413`  
		Last Modified: Sun, 27 Dec 2026 00:12:02 GMT  
		Size: 95.6 MB (95558965 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e940002ff6a015dabbf774ccea64f633f5e49b371786c2265df2e4cb973ab400`  
		Last Modified: Sun, 27 Dec 2026 00:11:59 GMT  
		Size: 1.6 KB (1645 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2d19d0c21a9017ab9e3e6174f00480b2d86d209d2685d7de413ed09d6c5e3f74`  
		Last Modified: Sun, 27 Dec 2026 00:12:03 GMT  
		Size: 136.9 MB (136912729 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ae54d26873dd0e9c6027217c4d4d6d7ec95fd04398b31026efedc6af66361002`  
		Last Modified: Sun, 27 Dec 2026 00:11:59 GMT  
		Size: 59.5 KB (59527 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:8-jdk17-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:1386c77173dd698ba1b75a07582ab20a7904007113e27e93263bbc6f2e161921
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **12.9 MB (12919400 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:75df88adf07449cd2c67f48733a4c555e5e9fd4c6f06b2eb92460e7ba6ddeb2f`

```dockerfile
```

-	Layers:
	-	`sha256:972746bc1dd2cc0b35cdf2001cd591eb82c098401b6620ab400df4df6a158f99`  
		Last Modified: Sun, 27 Dec 2026 00:11:59 GMT  
		Size: 12.9 MB (12898362 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:1fa467542012577b7a83a5f3efd1dc038b6568ac06c2f71b0b8b3f61b0e1b7a0`  
		Last Modified: Sun, 27 Dec 2026 00:11:59 GMT  
		Size: 21.0 KB (21038 bytes)  
		MIME: application/vnd.in-toto+json
