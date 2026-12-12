## `gradle:9-jdk-lts-and-current-corretto-al2023`

```console
$ docker pull gradle@sha256:0329e87217f5cc54b787272fcdbb66ed90c96eeba6ef6d1c48f69fb1475a44d3
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `gradle:9-jdk-lts-and-current-corretto-al2023` - linux; amd64

```console
$ docker pull gradle@sha256:5d9cb47b396f4edce16628a662922e88e6a60b42fd1f976e69e3f0d5955fb233
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **653.3 MB (653265914 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3a6d38cc83377af8ae54d13808bdc876ae95d380d9ac1f283014314d63ec9e55`
-	Default Command: `["gradle"]`

```dockerfile
# Fri, 11 Dec 2026 23:58:59 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:58:59 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:10:45 GMT
ARG version=25.0.5.1.2-1
# Sat, 12 Dec 2026 00:10:45 GMT
ARG resource_version=25.0.5.1.2
# Sat, 12 Dec 2026 00:10:45 GMT
ARG package_version=1
# Sat, 12 Dec 2026 00:10:45 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 12 Dec 2026 00:10:45 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:10:45 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
# Sat, 12 Dec 2026 00:18:42 GMT
COPY /usr/lib/jvm/java-27-amazon-corretto /usr/lib/jvm/java-27-amazon-corretto # buildkit
# Sat, 12 Dec 2026 00:19:11 GMT
ENV JAVA_LTS_HOME=/usr/lib/jvm/java-25-amazon-corretto
# Sat, 12 Dec 2026 00:19:11 GMT
ENV JAVA_CURRENT_HOME=/usr/lib/jvm/java-27-amazon-corretto
# Sat, 12 Dec 2026 00:19:11 GMT
CMD ["gradle"]
# Sat, 12 Dec 2026 00:19:11 GMT
ENV GRADLE_HOME=/opt/gradle
# Sat, 12 Dec 2026 00:19:11 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Sat, 12 Dec 2026 00:19:11 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle         && echo "Ensuring Gradle detects installed JDKs"     && echo "org.gradle.java.installations.auto-detect=false" > /home/gradle/.gradle/gradle.properties     && echo "org.gradle.java.installations.auto-download=false" >> /home/gradle/.gradle/gradle.properties     && echo "org.gradle.java.installations.fromEnv=JAVA_LTS_HOME,JAVA_CURRENT_HOME" >> /home/gradle/.gradle/gradle.properties # buildkit
# Sat, 12 Dec 2026 00:19:11 GMT
VOLUME [/home/gradle/.gradle]
# Sat, 12 Dec 2026 00:19:11 GMT
WORKDIR /home/gradle
# Sat, 12 Dec 2026 00:19:11 GMT
ENV GRADLE_VERSION=9.9.4
# Sat, 12 Dec 2026 00:19:11 GMT
ARG GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
# Sat, 12 Dec 2026 00:19:13 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Sat, 12 Dec 2026 00:19:13 GMT
USER gradle
# Sat, 12 Dec 2026 00:19:14 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Sat, 12 Dec 2026 00:19:14 GMT
USER root
```

-	Layers:
	-	`sha256:a7caf38424348cf245e3eb239b4cd9aa80cb046ecc56de494cc9790864795cfe`  
		Last Modified: Thu, 10 Dec 2026 00:07:06 GMT  
		Size: 54.6 MB (54623891 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0d2e2190527a800f224ce40c35b24493ebd1835596a4ad0782b2a532e975d47c`  
		Last Modified: Sat, 12 Dec 2026 00:11:10 GMT  
		Size: 189.6 MB (189647542 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f0e20476b371438a0e46d0be06f991be874e3a9848de398a99a5ccea8b00c2b7`  
		Last Modified: Sat, 12 Dec 2026 00:19:55 GMT  
		Size: 177.8 MB (177820743 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4d6aa90d74b69c1b8149a59c75e31b35c9d0e5bb015d22cbe4da2b1d2cad98e0`  
		Last Modified: Sat, 12 Dec 2026 00:19:52 GMT  
		Size: 96.2 MB (96175024 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:49c46cc30464fe11079f625c120d0e2e2ffe40ba025a983ac404e1b2d62b91a7`  
		Last Modified: Sat, 12 Dec 2026 00:19:46 GMT  
		Size: 1.8 KB (1753 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:252b271ffc14909944189de29629fd8ebb5382741f3a523727d31e91e5f9dbe1`  
		Last Modified: Sat, 12 Dec 2026 00:19:54 GMT  
		Size: 135.0 MB (134971313 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:19868eafde691eabe5afb64bb962c4192eb776ae8adba4e4fab09e3679328d98`  
		Last Modified: Sat, 12 Dec 2026 00:19:47 GMT  
		Size: 25.6 KB (25616 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk-lts-and-current-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:f3abd8d707a7759fd98517191e61a0b00cab18fe52450e0935427cb65063b166
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **12.9 MB (12923927 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a9bbb7f472b4037158f3e482a7f0816f293069edc7d806e856b9f9bee46e33d9`

```dockerfile
```

-	Layers:
	-	`sha256:117cd35250334e2c2fc2e52434f8734fa1544c744c5b3bd542d4b8c951d302bb`  
		Last Modified: Sat, 12 Dec 2026 00:19:47 GMT  
		Size: 12.9 MB (12894417 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d4698710c4b9a38926022c55c1a76c0928364ebc9a4112bf9a89fc2775a261e0`  
		Last Modified: Sat, 12 Dec 2026 00:19:45 GMT  
		Size: 29.5 KB (29510 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:9-jdk-lts-and-current-corretto-al2023` - linux; arm64 variant v8

```console
$ docker pull gradle@sha256:f3d0004fda2658d4643a5bbf474d8eb11ca54380ea032310bcfe3cf7bbad73fa
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **647.6 MB (647609425 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:bd74981677a42900555f3eff37402930c074ccdc1437f8cb06aa940eef9aea2e`
-	Default Command: `["gradle"]`

```dockerfile
# Fri, 11 Dec 2026 23:59:51 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:59:51 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:11:48 GMT
ARG version=25.0.5.1.2-1
# Sat, 12 Dec 2026 00:11:48 GMT
ARG resource_version=25.0.5.1.2
# Sat, 12 Dec 2026 00:11:48 GMT
ARG package_version=1
# Sat, 12 Dec 2026 00:11:48 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 12 Dec 2026 00:11:48 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:11:48 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
# Sat, 12 Dec 2026 00:19:27 GMT
COPY /usr/lib/jvm/java-27-amazon-corretto /usr/lib/jvm/java-27-amazon-corretto # buildkit
# Sat, 12 Dec 2026 00:20:04 GMT
ENV JAVA_LTS_HOME=/usr/lib/jvm/java-25-amazon-corretto
# Sat, 12 Dec 2026 00:20:04 GMT
ENV JAVA_CURRENT_HOME=/usr/lib/jvm/java-27-amazon-corretto
# Sat, 12 Dec 2026 00:20:04 GMT
CMD ["gradle"]
# Sat, 12 Dec 2026 00:20:04 GMT
ENV GRADLE_HOME=/opt/gradle
# Sat, 12 Dec 2026 00:20:04 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Sat, 12 Dec 2026 00:20:04 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle         && echo "Ensuring Gradle detects installed JDKs"     && echo "org.gradle.java.installations.auto-detect=false" > /home/gradle/.gradle/gradle.properties     && echo "org.gradle.java.installations.auto-download=false" >> /home/gradle/.gradle/gradle.properties     && echo "org.gradle.java.installations.fromEnv=JAVA_LTS_HOME,JAVA_CURRENT_HOME" >> /home/gradle/.gradle/gradle.properties # buildkit
# Sat, 12 Dec 2026 00:20:04 GMT
VOLUME [/home/gradle/.gradle]
# Sat, 12 Dec 2026 00:20:04 GMT
WORKDIR /home/gradle
# Sat, 12 Dec 2026 00:20:04 GMT
ENV GRADLE_VERSION=9.9.4
# Sat, 12 Dec 2026 00:20:04 GMT
ARG GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
# Sat, 12 Dec 2026 00:20:07 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Sat, 12 Dec 2026 00:20:07 GMT
USER gradle
# Sat, 12 Dec 2026 00:20:08 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Sat, 12 Dec 2026 00:20:08 GMT
USER root
```

-	Layers:
	-	`sha256:00016ca5cecd76d13bbe45e08bca94fa0a7be70b29a34441c17287d12f60e84a`  
		Last Modified: Thu, 10 Dec 2026 01:06:54 GMT  
		Size: 53.5 MB (53487794 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4d83a2a6e0f6f04ccabc121e0b24ed79f1a2dc33a134bb91cc3a856a698ee9ba`  
		Last Modified: Sat, 12 Dec 2026 00:12:17 GMT  
		Size: 187.5 MB (187535210 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:080ba8e133f22e66b22256500b912e64692a71667215a9212993d364bb527995`  
		Last Modified: Sat, 12 Dec 2026 00:20:48 GMT  
		Size: 176.0 MB (176023806 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e0f48b488722bdfbb903b5d0122560aedf6ccd368f7e67281d2b4b95f1b55b63`  
		Last Modified: Sat, 12 Dec 2026 00:20:46 GMT  
		Size: 95.6 MB (95560183 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:80af3e40c56ffb9d2e0f3d93b192c48d7d00354547d2853edf4ad9407997bb3e`  
		Last Modified: Sat, 12 Dec 2026 00:20:40 GMT  
		Size: 1.8 KB (1754 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4ed37c24962ae3909b3dfc70226472834f917d3920495c800109f592298a0ca0`  
		Last Modified: Sat, 12 Dec 2026 00:20:47 GMT  
		Size: 135.0 MB (134971312 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1db37f4d87761dd32368adb236c15e8b63e344c56566e6a0f85d868788e08456`  
		Last Modified: Sat, 12 Dec 2026 00:20:42 GMT  
		Size: 29.3 KB (29334 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk-lts-and-current-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:78da6dcb13fd5822d2317c9d1bc12bb8fde9135d0ce472ea8d60991dd342574f
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **12.9 MB (12922464 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1d726081b928672bc061668f5e37f1f8d6d9c43c591bb82e998a228a326ad3b0`

```dockerfile
```

-	Layers:
	-	`sha256:d8628a55ad9483bb0c48eb8273d869c2e00ce960047d95b847797fef66ae4f9c`  
		Last Modified: Sat, 12 Dec 2026 00:20:41 GMT  
		Size: 12.9 MB (12892635 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:8057e2a30b37735f83f5a9b69097b9b341dbeb3314e3bbde999d2749735cde92`  
		Last Modified: Sat, 12 Dec 2026 00:20:40 GMT  
		Size: 29.8 KB (29829 bytes)  
		MIME: application/vnd.in-toto+json
