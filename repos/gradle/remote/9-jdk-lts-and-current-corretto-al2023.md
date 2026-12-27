## `gradle:9-jdk-lts-and-current-corretto-al2023`

```console
$ docker pull gradle@sha256:6edceb708f6f8896e9cdd580c544dad8536da16f68be5b019ce36cd6f6f4aee5
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `gradle:9-jdk-lts-and-current-corretto-al2023` - linux; amd64

```console
$ docker pull gradle@sha256:e6f2ffd3429ccb7fb6d1a69fc9576e5c8d0282e3ad1498594fbeb168f35366d8
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **653.3 MB (653297233 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fe707f637e7bbe4207ffa36156dcd099872fc8dd6771e5e3caf2c171fc661025`
-	Default Command: `["gradle"]`

```dockerfile
# Sat, 26 Dec 2026 23:04:55 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:04:55 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:23:53 GMT
ARG version=25.0.5.1.2-1
# Sat, 26 Dec 2026 23:23:53 GMT
ARG resource_version=25.0.5.1.2
# Sat, 26 Dec 2026 23:23:53 GMT
ARG package_version=1
# Sat, 26 Dec 2026 23:23:53 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 26 Dec 2026 23:23:53 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:23:53 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
# Sun, 27 Dec 2026 00:10:34 GMT
COPY /usr/lib/jvm/java-27-amazon-corretto /usr/lib/jvm/java-27-amazon-corretto # buildkit
# Sun, 27 Dec 2026 00:11:03 GMT
ENV JAVA_LTS_HOME=/usr/lib/jvm/java-25-amazon-corretto
# Sun, 27 Dec 2026 00:11:03 GMT
ENV JAVA_CURRENT_HOME=/usr/lib/jvm/java-27-amazon-corretto
# Sun, 27 Dec 2026 00:11:03 GMT
CMD ["gradle"]
# Sun, 27 Dec 2026 00:11:03 GMT
ENV GRADLE_HOME=/opt/gradle
# Sun, 27 Dec 2026 00:11:03 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Sun, 27 Dec 2026 00:11:04 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle         && echo "Ensuring Gradle detects installed JDKs"     && echo "org.gradle.java.installations.auto-detect=false" > /home/gradle/.gradle/gradle.properties     && echo "org.gradle.java.installations.auto-download=false" >> /home/gradle/.gradle/gradle.properties     && echo "org.gradle.java.installations.fromEnv=JAVA_LTS_HOME,JAVA_CURRENT_HOME" >> /home/gradle/.gradle/gradle.properties # buildkit
# Sun, 27 Dec 2026 00:11:04 GMT
VOLUME [/home/gradle/.gradle]
# Sun, 27 Dec 2026 00:11:04 GMT
WORKDIR /home/gradle
# Sun, 27 Dec 2026 00:11:04 GMT
ENV GRADLE_VERSION=9.9.4
# Sun, 27 Dec 2026 00:11:04 GMT
ARG GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
# Sun, 27 Dec 2026 00:11:06 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Sun, 27 Dec 2026 00:11:06 GMT
USER gradle
# Sun, 27 Dec 2026 00:11:07 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Sun, 27 Dec 2026 00:11:07 GMT
USER root
```

-	Layers:
	-	`sha256:eec942b454286701589dac3735e1f5021c46c7af2c24c0116d5cc4fe98400ebc`  
		Last Modified: Sun, 20 Dec 2026 02:22:09 GMT  
		Size: 54.6 MB (54648153 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aae8c12e1210459e8b37297d885009c028da05ebe33b75062e49a61f2f986af9`  
		Last Modified: Sat, 26 Dec 2026 23:24:37 GMT  
		Size: 189.6 MB (189648030 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:171436dc4a0100ac4516567cf0af487442e36f7521a6b1bcdde5f8ecae3c6780`  
		Last Modified: Sun, 27 Dec 2026 00:12:09 GMT  
		Size: 177.8 MB (177820774 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:939c2ed98a8b13b8a5538644f01be011cdb7c6a329eb3c404153e9596aa1e674`  
		Last Modified: Sun, 27 Dec 2026 00:12:07 GMT  
		Size: 96.2 MB (96181577 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:93a824d8b1ec88aaa3c1ce884bac23a8cac2e72d3e3058d0294ca4f5823adcfa`  
		Last Modified: Sun, 27 Dec 2026 00:12:00 GMT  
		Size: 1.8 KB (1756 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:46b1130b304103762cce3c784ae6eca11018862fdd857a7aa1d3bda3077fe8df`  
		Last Modified: Sun, 27 Dec 2026 00:12:08 GMT  
		Size: 135.0 MB (134971307 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0c6c8dc250ea103bb7d8999305d650073314df99b750772ee52653a8dea968bc`  
		Last Modified: Sun, 27 Dec 2026 00:12:02 GMT  
		Size: 25.6 KB (25604 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk-lts-and-current-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:b7982226aa7ead03b0385392f1ce576e334e94d9e90314f5845881c2cc5c836c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **13.3 MB (13289490 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:03636b758fb3d6c48feb272d98a449eef4ea327e055c467f6cc95ab52f51c8bb`

```dockerfile
```

-	Layers:
	-	`sha256:a04fa3a71f828f2fd5af2d3a2daf90c82a618c2649fc115ca2ca3c31ccba016c`  
		Last Modified: Sun, 27 Dec 2026 00:12:01 GMT  
		Size: 13.3 MB (13259980 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c0559badcea9f1e288325df3c6fa4fafd2fbe12f0ffe55dc0de890d48083be15`  
		Last Modified: Sun, 27 Dec 2026 00:12:00 GMT  
		Size: 29.5 KB (29510 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:9-jdk-lts-and-current-corretto-al2023` - linux; arm64 variant v8

```console
$ docker pull gradle@sha256:e54553b6e378831660042eed4896049d88afc01f30b2f429c9366f17fa0080e6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **647.6 MB (647636575 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5185280f6c904bf72496b492c4a2bb0aedf0331fe4f978f1730e21979dc0f1e4`
-	Default Command: `["gradle"]`

```dockerfile
# Sat, 26 Dec 2026 23:07:12 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:07:12 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:30:35 GMT
ARG version=25.0.5.1.2-1
# Sat, 26 Dec 2026 23:30:35 GMT
ARG resource_version=25.0.5.1.2
# Sat, 26 Dec 2026 23:30:35 GMT
ARG package_version=1
# Sat, 26 Dec 2026 23:30:35 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 26 Dec 2026 23:30:35 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:30:35 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
# Sun, 27 Dec 2026 00:10:18 GMT
COPY /usr/lib/jvm/java-27-amazon-corretto /usr/lib/jvm/java-27-amazon-corretto # buildkit
# Sun, 27 Dec 2026 00:10:56 GMT
ENV JAVA_LTS_HOME=/usr/lib/jvm/java-25-amazon-corretto
# Sun, 27 Dec 2026 00:10:56 GMT
ENV JAVA_CURRENT_HOME=/usr/lib/jvm/java-27-amazon-corretto
# Sun, 27 Dec 2026 00:10:56 GMT
CMD ["gradle"]
# Sun, 27 Dec 2026 00:10:56 GMT
ENV GRADLE_HOME=/opt/gradle
# Sun, 27 Dec 2026 00:10:56 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Sun, 27 Dec 2026 00:10:56 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle         && echo "Ensuring Gradle detects installed JDKs"     && echo "org.gradle.java.installations.auto-detect=false" > /home/gradle/.gradle/gradle.properties     && echo "org.gradle.java.installations.auto-download=false" >> /home/gradle/.gradle/gradle.properties     && echo "org.gradle.java.installations.fromEnv=JAVA_LTS_HOME,JAVA_CURRENT_HOME" >> /home/gradle/.gradle/gradle.properties # buildkit
# Sun, 27 Dec 2026 00:10:56 GMT
VOLUME [/home/gradle/.gradle]
# Sun, 27 Dec 2026 00:10:56 GMT
WORKDIR /home/gradle
# Sun, 27 Dec 2026 00:10:56 GMT
ENV GRADLE_VERSION=9.9.4
# Sun, 27 Dec 2026 00:10:56 GMT
ARG GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
# Sun, 27 Dec 2026 00:10:59 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Sun, 27 Dec 2026 00:10:59 GMT
USER gradle
# Sun, 27 Dec 2026 00:10:59 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Sun, 27 Dec 2026 00:10:59 GMT
USER root
```

-	Layers:
	-	`sha256:d0937867755f7d1ccdb57de32bd31f652e79822c8234f0119b59bf4560549fe7`  
		Last Modified: Sun, 20 Dec 2026 02:22:09 GMT  
		Size: 53.5 MB (53511626 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f04510587286cbc36765bb67cf6a534757ae03aa852bc0e771b12a75620649f3`  
		Last Modified: Sat, 26 Dec 2026 23:31:24 GMT  
		Size: 187.5 MB (187536189 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:339ace4593caf364b15bb1f8508e3463a648f847ba26d154cc37542fd7b9f281`  
		Last Modified: Sun, 27 Dec 2026 00:12:03 GMT  
		Size: 176.0 MB (176023862 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3ff5a370f8c0553d876a778ae26d8c06dfb44974d9178b514f7f54fa36e65714`  
		Last Modified: Sun, 27 Dec 2026 00:12:01 GMT  
		Size: 95.6 MB (95562469 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e104cc723f6848dd2bb29357305c88c0ae3551210329a2412cdfa79b0b54fb3f`  
		Last Modified: Sun, 27 Dec 2026 00:11:57 GMT  
		Size: 1.8 KB (1755 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e2d0d4f89815f296a3ec9f224a20b9c60879ddcbca3ad8580194df34db7e14f3`  
		Last Modified: Sun, 27 Dec 2026 00:12:03 GMT  
		Size: 135.0 MB (134971311 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:89904623c2879844825376f007ca0b970a4700d5eb738e194cb1c24f90908bc2`  
		Last Modified: Sun, 27 Dec 2026 00:11:58 GMT  
		Size: 29.3 KB (29331 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk-lts-and-current-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:09b97a021927c7a5764f29ee3522f044a189b79631218da935f5634073533d5c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **13.3 MB (13288027 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:230ee62e24d040e0c411178a2e3c98f21f0b28b99c31888a0517cca814fe05c5`

```dockerfile
```

-	Layers:
	-	`sha256:dc4ca55d4993a13613f57c950af632bd1ce9cb21bd57bed145130b611d8addd5`  
		Last Modified: Sun, 27 Dec 2026 00:11:57 GMT  
		Size: 13.3 MB (13258198 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:e5d1f176af6fa77622dfcabde64dc377958d7ad4a475d9c9e47e0ad22037cdb6`  
		Last Modified: Sun, 27 Dec 2026 00:11:57 GMT  
		Size: 29.8 KB (29829 bytes)  
		MIME: application/vnd.in-toto+json
