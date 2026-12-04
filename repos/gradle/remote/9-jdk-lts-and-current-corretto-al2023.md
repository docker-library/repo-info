## `gradle:9-jdk-lts-and-current-corretto-al2023`

```console
$ docker pull gradle@sha256:2b6f43e9b865263c23064d203bf7426eb33c348b2649ca7dc0f2d5813d6e9149
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `gradle:9-jdk-lts-and-current-corretto-al2023` - linux; amd64

```console
$ docker pull gradle@sha256:f7c4cd57467c0d31dab2144c3f56c4bb547cfeca2ed20f05bbeff4f37ee8bf2c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **652.9 MB (652924354 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b1e223ab3ff0adb964ec5d4a654ac0fff23b7c862315241bc9ba539ff817cb59`
-	Default Command: `["gradle"]`

```dockerfile
# Fri, 04 Dec 2026 02:08:38 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 02:08:38 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:11:42 GMT
ARG version=25.0.5.1.2-1
# Fri, 04 Dec 2026 03:11:42 GMT
ARG resource_version=25.0.5.1.2
# Fri, 04 Dec 2026 03:11:42 GMT
ARG package_version=1
# Fri, 04 Dec 2026 03:11:42 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 03:11:42 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 03:11:42 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
# Fri, 04 Dec 2026 04:09:37 GMT
COPY /usr/lib/jvm/java-27-amazon-corretto /usr/lib/jvm/java-27-amazon-corretto # buildkit
# Fri, 04 Dec 2026 04:10:08 GMT
ENV JAVA_LTS_HOME=/usr/lib/jvm/java-25-amazon-corretto
# Fri, 04 Dec 2026 04:10:08 GMT
ENV JAVA_CURRENT_HOME=/usr/lib/jvm/java-27-amazon-corretto
# Fri, 04 Dec 2026 04:10:08 GMT
CMD ["gradle"]
# Fri, 04 Dec 2026 04:10:08 GMT
ENV GRADLE_HOME=/opt/gradle
# Fri, 04 Dec 2026 04:10:08 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Fri, 04 Dec 2026 04:10:09 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle         && echo "Ensuring Gradle detects installed JDKs"     && echo "org.gradle.java.installations.auto-detect=false" > /home/gradle/.gradle/gradle.properties     && echo "org.gradle.java.installations.auto-download=false" >> /home/gradle/.gradle/gradle.properties     && echo "org.gradle.java.installations.fromEnv=JAVA_LTS_HOME,JAVA_CURRENT_HOME" >> /home/gradle/.gradle/gradle.properties # buildkit
# Fri, 04 Dec 2026 04:10:09 GMT
VOLUME [/home/gradle/.gradle]
# Fri, 04 Dec 2026 04:10:09 GMT
WORKDIR /home/gradle
# Fri, 04 Dec 2026 04:10:09 GMT
ENV GRADLE_VERSION=9.9.3
# Fri, 04 Dec 2026 04:10:09 GMT
ARG GRADLE_DOWNLOAD_SHA256=4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
# Fri, 04 Dec 2026 04:10:12 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Fri, 04 Dec 2026 04:10:12 GMT
USER gradle
# Fri, 04 Dec 2026 04:10:12 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Fri, 04 Dec 2026 04:10:12 GMT
USER root
```

-	Layers:
	-	`sha256:4068529981df3ea9826c7e385c8246b6636bb132fd718e4981c48b3280ccd6ea`  
		Last Modified: Fri, 27 Nov 2026 19:41:43 GMT  
		Size: 54.6 MB (54565834 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b378a50c339ecd6a22d903ca02f3bf37cf184f5ec5dea3e4452fe086ad8e9cfb`  
		Last Modified: Fri, 04 Dec 2026 03:12:06 GMT  
		Size: 189.6 MB (189647916 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9e14872710c007837a41a1653916ede51eb126d221760b1db1b51370e32e3106`  
		Last Modified: Fri, 04 Dec 2026 04:10:52 GMT  
		Size: 177.8 MB (177820766 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:86ea2ab9290e8264d3a99433d10a4cccaaff3e5aec3b948ef12f05ecc91f2676`  
		Last Modified: Fri, 04 Dec 2026 04:10:50 GMT  
		Size: 96.0 MB (95991814 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:97eff10e488a35937e4b6fbbcdf1d35cbcec4c27b2156e125c983f9b0e122389`  
		Last Modified: Fri, 04 Dec 2026 04:10:45 GMT  
		Size: 1.8 KB (1757 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0fea9644444286035a56732495c4850a5a46b273fea74508003818c3f782a1b7`  
		Last Modified: Fri, 04 Dec 2026 04:10:51 GMT  
		Size: 134.9 MB (134870633 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c72ea6174bfb3d0287fb20514a467b5760686fae260908de09fcda5bc29f6865`  
		Last Modified: Fri, 04 Dec 2026 04:10:46 GMT  
		Size: 25.6 KB (25602 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk-lts-and-current-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:078293acbf082f86659809fcf219c9eb8db2a1693c026bdc5b24e0e539297686
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **12.9 MB (12892281 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:17a56efedc0b60dd5327804f89e8cd312e0e62cf8535734c8b1e95e1c7781223`

```dockerfile
```

-	Layers:
	-	`sha256:be753b22b76a070f1352c9631fd5c7860ad72dd71a94b872743b79b450c32669`  
		Last Modified: Fri, 04 Dec 2026 04:10:46 GMT  
		Size: 12.9 MB (12862771 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7f7189f081fd35062db9ea334b71a78711d3b0dbb87ec90c0b4e63c32f5f2332`  
		Last Modified: Fri, 04 Dec 2026 04:10:45 GMT  
		Size: 29.5 KB (29510 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:9-jdk-lts-and-current-corretto-al2023` - linux; arm64 variant v8

```console
$ docker pull gradle@sha256:b535c4e1fb10dfde909a8f61cf859e3f0fc1bc09ac09ae2404a67c4cf8838cdb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **647.3 MB (647303329 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:86650008fb3aabf3aeca508b98c04d30bfacc34825680135ed26686cf129a202`
-	Default Command: `["gradle"]`

```dockerfile
# Fri, 04 Dec 2026 02:08:12 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 02:08:12 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:11:35 GMT
ARG version=25.0.5.1.2-1
# Fri, 04 Dec 2026 03:11:35 GMT
ARG resource_version=25.0.5.1.2
# Fri, 04 Dec 2026 03:11:35 GMT
ARG package_version=1
# Fri, 04 Dec 2026 03:11:35 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 03:11:35 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 03:11:35 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
# Fri, 04 Dec 2026 04:09:22 GMT
COPY /usr/lib/jvm/java-27-amazon-corretto /usr/lib/jvm/java-27-amazon-corretto # buildkit
# Fri, 04 Dec 2026 04:09:59 GMT
ENV JAVA_LTS_HOME=/usr/lib/jvm/java-25-amazon-corretto
# Fri, 04 Dec 2026 04:09:59 GMT
ENV JAVA_CURRENT_HOME=/usr/lib/jvm/java-27-amazon-corretto
# Fri, 04 Dec 2026 04:09:59 GMT
CMD ["gradle"]
# Fri, 04 Dec 2026 04:09:59 GMT
ENV GRADLE_HOME=/opt/gradle
# Fri, 04 Dec 2026 04:09:59 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Fri, 04 Dec 2026 04:10:00 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle         && echo "Ensuring Gradle detects installed JDKs"     && echo "org.gradle.java.installations.auto-detect=false" > /home/gradle/.gradle/gradle.properties     && echo "org.gradle.java.installations.auto-download=false" >> /home/gradle/.gradle/gradle.properties     && echo "org.gradle.java.installations.fromEnv=JAVA_LTS_HOME,JAVA_CURRENT_HOME" >> /home/gradle/.gradle/gradle.properties # buildkit
# Fri, 04 Dec 2026 04:10:00 GMT
VOLUME [/home/gradle/.gradle]
# Fri, 04 Dec 2026 04:10:00 GMT
WORKDIR /home/gradle
# Fri, 04 Dec 2026 04:10:00 GMT
ENV GRADLE_VERSION=9.9.3
# Fri, 04 Dec 2026 04:10:00 GMT
ARG GRADLE_DOWNLOAD_SHA256=4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
# Fri, 04 Dec 2026 04:10:04 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Fri, 04 Dec 2026 04:10:04 GMT
USER gradle
# Fri, 04 Dec 2026 04:10:05 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Fri, 04 Dec 2026 04:10:05 GMT
USER root
```

-	Layers:
	-	`sha256:822ea94a1a4f8a1a48caf91a2da6d87f7457d193a4f56545151ba62156b81bf0`  
		Last Modified: Fri, 27 Nov 2026 19:41:55 GMT  
		Size: 53.4 MB (53449369 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a9decd77b08a84c56021003f17d362fe6278c1f39424afdcfa64754a9963c63c`  
		Last Modified: Fri, 04 Dec 2026 03:12:00 GMT  
		Size: 187.5 MB (187535173 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b9faf4ad26cbceb723308a44cfd933fa5a5921f23f3b5937c258d4d1cb77abce`  
		Last Modified: Fri, 04 Dec 2026 04:10:44 GMT  
		Size: 176.0 MB (176023738 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:17eddf71177ff6680a0d39ee1c4e5d7b30e686d32f705f188cab247febd44753`  
		Last Modified: Fri, 04 Dec 2026 04:10:42 GMT  
		Size: 95.4 MB (95393280 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:db47ef4665aa52127704ab4ad407eb7567885edb96c20315a70cfd922b24f011`  
		Last Modified: Fri, 04 Dec 2026 04:10:38 GMT  
		Size: 1.8 KB (1756 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9a067a97b89bdb8d7bf70344f89c1a886a099a22d6f6c613a11f09ff5cfd6f87`  
		Last Modified: Fri, 04 Dec 2026 04:10:44 GMT  
		Size: 134.9 MB (134870635 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f7eeaf1953082e80672fead1236f4f24d0a4a2e3419dd8aeafdaff9cb871ee83`  
		Last Modified: Fri, 04 Dec 2026 04:10:39 GMT  
		Size: 29.3 KB (29346 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk-lts-and-current-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:e4cb9722eaa12a3cd6f27f483a3a705f69a06ff016d9401cafa8a6b8cd932002
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **12.9 MB (12890818 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b3d566fe42699aa60df5396f657782c345dbb1918d5da1ece6e49d70a487fd6d`

```dockerfile
```

-	Layers:
	-	`sha256:cdf350c99f0c975b3856c5e5ed38d4888466d591ec6460e2819bd66f9a3e2e39`  
		Last Modified: Fri, 04 Dec 2026 04:10:39 GMT  
		Size: 12.9 MB (12860989 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8da05d4da8bb7d5d565d3e9d0d5ba08b9d84c20bf93df984eb157f40e6e527de`  
		Last Modified: Fri, 04 Dec 2026 04:10:38 GMT  
		Size: 29.8 KB (29829 bytes)  
		MIME: application/vnd.in-toto+json
