## `gradle:9-jdk17-corretto-al2023`

```console
$ docker pull gradle@sha256:55845e75b1e14cf199ffc0c352a5f0292c3c85e07c06da3bdf0e83bc62f4ceca
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `gradle:9-jdk17-corretto-al2023` - linux; amd64

```console
$ docker pull gradle@sha256:daaa9c4deccf53a0dfead4a41c6e355a6adabfe874890734602157f963a7b4df
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **442.9 MB (442883061 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f1d9d14148b1e46d870914db5b21b29dc3de754c3b4f2b450cf060a951d47652`
-	Default Command: `["gradle"]`

```dockerfile
# Mon, 23 Nov 2026 20:27:44 GMT
COPY /rootfs/ / # buildkit
# Mon, 23 Nov 2026 20:27:44 GMT
CMD ["/bin/bash"]
# Mon, 23 Nov 2026 21:10:31 GMT
ARG version=17.0.21.1.2-1
# Mon, 23 Nov 2026 21:10:31 GMT
ARG resource_version=17.0.21.1.2
# Mon, 23 Nov 2026 21:10:31 GMT
ARG package_version=1
# Mon, 23 Nov 2026 21:10:31 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Mon, 23 Nov 2026 21:10:31 GMT
ENV LANG=C.UTF-8
# Mon, 23 Nov 2026 21:10:31 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
# Mon, 30 Nov 2026 21:42:28 GMT
CMD ["gradle"]
# Mon, 30 Nov 2026 21:42:28 GMT
ENV GRADLE_HOME=/opt/gradle
# Mon, 30 Nov 2026 21:42:28 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Mon, 30 Nov 2026 21:42:29 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Mon, 30 Nov 2026 21:42:29 GMT
VOLUME [/home/gradle/.gradle]
# Mon, 30 Nov 2026 21:42:29 GMT
WORKDIR /home/gradle
# Mon, 30 Nov 2026 21:42:29 GMT
ENV GRADLE_VERSION=9.9.3
# Mon, 30 Nov 2026 21:42:29 GMT
ARG GRADLE_DOWNLOAD_SHA256=4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
# Mon, 30 Nov 2026 21:42:32 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Mon, 30 Nov 2026 21:42:32 GMT
USER gradle
# Mon, 30 Nov 2026 21:42:32 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Mon, 30 Nov 2026 21:42:32 GMT
USER root
```

-	Layers:
	-	`sha256:88cafb2c9567db642a80315f76be36da2bd56094bdf8c8155ad2f5c3345fb5f4`  
		Last Modified: Fri, 20 Nov 2026 20:24:07 GMT  
		Size: 54.6 MB (54565169 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b44d6529d3caa0fcb41a364e0ef760f10afc5823e13f0ca2301e3dd98832a778`  
		Last Modified: Mon, 23 Nov 2026 21:10:51 GMT  
		Size: 157.4 MB (157429062 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f5f030a8eb05728d72e6777eef79a9f40fd0dccbc9a6cbf80cbc6db2112d4d2`  
		Last Modified: Mon, 30 Nov 2026 21:43:06 GMT  
		Size: 96.0 MB (95990909 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:85c5fa626bb9b6980f0b1642d732f9716d4a71030a328ab2efa2a6b350e3518c`  
		Last Modified: Mon, 30 Nov 2026 21:43:02 GMT  
		Size: 1.6 KB (1647 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6d96eab1934f06f67e0a09f87bf6bf214bab5e95c5b80f59f8e3fe5bd81c1f7a`  
		Last Modified: Mon, 30 Nov 2026 21:43:07 GMT  
		Size: 134.9 MB (134870635 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9f0433100e66877f0393dc0293cd3c7caface830ad182aa4850e1597c86e4c73`  
		Last Modified: Mon, 30 Nov 2026 21:43:03 GMT  
		Size: 25.6 KB (25607 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk17-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:d90b466651e8291e0f7a5179033049b3b287a61eeab5d0229dc5b9dfc44d928d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **12.7 MB (12690500 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a02991a3283f21f66c1359cc9672b74a7c174b8a34295f55e27abb64232671af`

```dockerfile
```

-	Layers:
	-	`sha256:2ceb17c8414b2e055690d304f49f111d40d88a8aa0933c01de84eb1b31db9464`  
		Last Modified: Mon, 30 Nov 2026 21:43:03 GMT  
		Size: 12.7 MB (12669003 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:44483b65a3871cdb0683d64b2af1a88492eb4ec2353f85ca4ab71383079357e4`  
		Last Modified: Mon, 30 Nov 2026 21:43:02 GMT  
		Size: 21.5 KB (21497 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:9-jdk17-corretto-al2023` - linux; arm64 variant v8

```console
$ docker pull gradle@sha256:63df8e9f920ed6d872ea6374217ef99f05506f30472c0259a795dc026234b6e2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **440.0 MB (440037381 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5986b70fe3333992a51699e1a635890139cbd11d1e2fab8b815413d8dcb01d4a`
-	Default Command: `["gradle"]`

```dockerfile
# Mon, 23 Nov 2026 20:27:50 GMT
COPY /rootfs/ / # buildkit
# Mon, 23 Nov 2026 20:27:50 GMT
CMD ["/bin/bash"]
# Mon, 23 Nov 2026 21:10:40 GMT
ARG version=17.0.21.1.2-1
# Mon, 23 Nov 2026 21:10:40 GMT
ARG resource_version=17.0.21.1.2
# Mon, 23 Nov 2026 21:10:40 GMT
ARG package_version=1
# Mon, 23 Nov 2026 21:10:40 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Mon, 23 Nov 2026 21:10:40 GMT
ENV LANG=C.UTF-8
# Mon, 23 Nov 2026 21:10:40 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
# Mon, 30 Nov 2026 21:32:06 GMT
CMD ["gradle"]
# Mon, 30 Nov 2026 21:32:06 GMT
ENV GRADLE_HOME=/opt/gradle
# Mon, 30 Nov 2026 21:32:06 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Mon, 30 Nov 2026 21:32:06 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Mon, 30 Nov 2026 21:32:06 GMT
VOLUME [/home/gradle/.gradle]
# Mon, 30 Nov 2026 21:32:06 GMT
WORKDIR /home/gradle
# Mon, 30 Nov 2026 21:32:06 GMT
ENV GRADLE_VERSION=9.9.3
# Mon, 30 Nov 2026 21:32:06 GMT
ARG GRADLE_DOWNLOAD_SHA256=4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
# Mon, 30 Nov 2026 21:32:09 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Mon, 30 Nov 2026 21:32:09 GMT
USER gradle
# Mon, 30 Nov 2026 21:32:10 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Mon, 30 Nov 2026 21:32:10 GMT
USER root
```

-	Layers:
	-	`sha256:62711447613af73845fe4b926dc28861a2a18989ecfb587cccb3bc0db1161665`  
		Last Modified: Fri, 20 Nov 2026 20:24:19 GMT  
		Size: 53.4 MB (53449584 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0e33c73016e1d6b3bc81bc6d12ff14660c126e269d5dcf85457e97bf178a75ca`  
		Last Modified: Mon, 23 Nov 2026 21:11:03 GMT  
		Size: 156.3 MB (156291177 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c2177a7de692ea8d3eab835f47a98eae6cc8de83bf0ec394f69817e795c68301`  
		Last Modified: Mon, 30 Nov 2026 21:32:44 GMT  
		Size: 95.4 MB (95394973 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:97bd40bf650d7411c9629b8a0c18c45246ef8c8acbb6a7eaf24bf519ff7e90fd`  
		Last Modified: Mon, 30 Nov 2026 21:32:40 GMT  
		Size: 1.6 KB (1642 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3f058a20d014a4a4f5a5d6308c1b7abb0caf0f2c554f8af6019b74b4c99eea7c`  
		Last Modified: Mon, 30 Nov 2026 21:32:45 GMT  
		Size: 134.9 MB (134870636 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:406e3562523b4d5dd30a01f6a416ac259be6f00c33e53c2a9e19ae3825de7fd9`  
		Last Modified: Mon, 30 Nov 2026 21:32:40 GMT  
		Size: 29.3 KB (29337 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk17-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:f659e63a7cc4889247875311b5dc4b67c783e44c6197dac46984dd6fc965b0c1
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **12.7 MB (12689697 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:180bea4ca21cd3cf0bbf950c9ce8c8bb869419a6374c12fda1e8f4f79fa093dd`

```dockerfile
```

-	Layers:
	-	`sha256:d4d0d6a73ae0a51200fbb6de0e313d0ba7fff1ad7a01155d2c1c0ee562519f7d`  
		Last Modified: Mon, 30 Nov 2026 21:32:41 GMT  
		Size: 12.7 MB (12668003 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:552c8bc9f7eee9307122ffbd770dbb785b8ba77efd1f8317d30cad9fd8667499`  
		Last Modified: Mon, 30 Nov 2026 21:32:40 GMT  
		Size: 21.7 KB (21694 bytes)  
		MIME: application/vnd.in-toto+json
