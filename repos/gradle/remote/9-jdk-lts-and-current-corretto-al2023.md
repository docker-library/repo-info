## `gradle:9-jdk-lts-and-current-corretto-al2023`

```console
$ docker pull gradle@sha256:61f8d684b7f59109378abe2792b864f2ce51b587299ba426b0953c5f92ceb024
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `gradle:9-jdk-lts-and-current-corretto-al2023` - linux; amd64

```console
$ docker pull gradle@sha256:ae6879089db752ec39b89608c3c02834a0432b3cd6641396a416b49317355d56
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **653.3 MB (653300382 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e9bf3c75aee071efad948f609ee109f87a418ee4e702e8cc361bba7400b07ac6`
-	Default Command: `["gradle"]`

```dockerfile
# Thu, 17 Dec 2026 21:27:21 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:27:21 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:13:11 GMT
ARG version=25.0.5.1.2-1
# Thu, 17 Dec 2026 22:13:11 GMT
ARG resource_version=25.0.5.1.2
# Thu, 17 Dec 2026 22:13:11 GMT
ARG package_version=1
# Thu, 17 Dec 2026 22:13:11 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Thu, 17 Dec 2026 22:13:11 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:13:11 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
# Thu, 17 Dec 2026 22:33:31 GMT
COPY /usr/lib/jvm/java-27-amazon-corretto /usr/lib/jvm/java-27-amazon-corretto # buildkit
# Thu, 17 Dec 2026 22:34:06 GMT
ENV JAVA_LTS_HOME=/usr/lib/jvm/java-25-amazon-corretto
# Thu, 17 Dec 2026 22:34:06 GMT
ENV JAVA_CURRENT_HOME=/usr/lib/jvm/java-27-amazon-corretto
# Thu, 17 Dec 2026 22:34:06 GMT
CMD ["gradle"]
# Thu, 17 Dec 2026 22:34:06 GMT
ENV GRADLE_HOME=/opt/gradle
# Thu, 17 Dec 2026 22:34:06 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Thu, 17 Dec 2026 22:34:06 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle         && echo "Ensuring Gradle detects installed JDKs"     && echo "org.gradle.java.installations.auto-detect=false" > /home/gradle/.gradle/gradle.properties     && echo "org.gradle.java.installations.auto-download=false" >> /home/gradle/.gradle/gradle.properties     && echo "org.gradle.java.installations.fromEnv=JAVA_LTS_HOME,JAVA_CURRENT_HOME" >> /home/gradle/.gradle/gradle.properties # buildkit
# Thu, 17 Dec 2026 22:34:06 GMT
VOLUME [/home/gradle/.gradle]
# Thu, 17 Dec 2026 22:34:06 GMT
WORKDIR /home/gradle
# Thu, 17 Dec 2026 22:34:06 GMT
ENV GRADLE_VERSION=9.9.4
# Thu, 17 Dec 2026 22:34:06 GMT
ARG GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
# Thu, 17 Dec 2026 22:34:09 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Thu, 17 Dec 2026 22:34:09 GMT
USER gradle
# Thu, 17 Dec 2026 22:34:10 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Thu, 17 Dec 2026 22:34:10 GMT
USER root
```

-	Layers:
	-	`sha256:b52244fcf21e830b83a8fd2e45af35f3382a49fc941249c6cabcc915a75e7951`  
		Last Modified: Thu, 17 Dec 2026 17:05:01 GMT  
		Size: 54.6 MB (54648184 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1c2688c3771fc6b08c1e97089280057fe8a436768591bc1ec6ef9feab52d0eb6`  
		Last Modified: Thu, 17 Dec 2026 22:13:58 GMT  
		Size: 189.6 MB (189647914 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7125d7988c3d904249c04886f82bda7ad943206be3a51ea9adafd45a76e95f47`  
		Last Modified: Thu, 17 Dec 2026 22:35:15 GMT  
		Size: 177.8 MB (177820704 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:da819bebae8d3058485593803a4c9634d751f1c63a0e3ffdcfc3d3218adcca93`  
		Last Modified: Thu, 17 Dec 2026 22:35:13 GMT  
		Size: 96.2 MB (96184860 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bd952412ef09c3e6a61eed5c080839836969901c13fc4aa8e089f2ade228ab84`  
		Last Modified: Thu, 17 Dec 2026 22:35:08 GMT  
		Size: 1.8 KB (1755 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0b846029878a5fb0f990998dfdf71bf403ef86b44cc48bbac0ead155b3954c56`  
		Last Modified: Thu, 17 Dec 2026 22:35:14 GMT  
		Size: 135.0 MB (134971315 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d0978462f13a1211a710748e8b8047b62a91dd2ec4395b83e2c2db2dae6c247f`  
		Last Modified: Thu, 17 Dec 2026 22:35:09 GMT  
		Size: 25.6 KB (25618 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk-lts-and-current-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:7e71e7e0f51cffdea3374c11a76d096771fc8f0f9bedc0742a8805a13cd68b93
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **13.3 MB (13289489 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6a3cc39fd1201c6277934e704b318305aaa94a393d7babd58b95dab574f82487`

```dockerfile
```

-	Layers:
	-	`sha256:05a4276d86678b00a72a844a064a26b9aca077b8ed7a5c9f6078328be5a1d694`  
		Last Modified: Thu, 17 Dec 2026 22:35:09 GMT  
		Size: 13.3 MB (13259980 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d6bdef3c48bf74d45bffccab6eb223f0f1477c3ba7d817ff6773422df67d7439`  
		Last Modified: Thu, 17 Dec 2026 22:35:08 GMT  
		Size: 29.5 KB (29509 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:9-jdk-lts-and-current-corretto-al2023` - linux; arm64 variant v8

```console
$ docker pull gradle@sha256:85312cdb47e5ecbcbc315a5b61bfcea68ca1ca11d0441c68500c119941ee3677
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **647.6 MB (647625133 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7ad5213b159bb8931594274de7d1d7d8e2bd0e1ea2044d6b14ccf28ade0f6d3b`
-	Default Command: `["gradle"]`

```dockerfile
# Thu, 17 Dec 2026 21:27:19 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:27:19 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:13:11 GMT
ARG version=25.0.5.1.2-1
# Thu, 17 Dec 2026 22:13:11 GMT
ARG resource_version=25.0.5.1.2
# Thu, 17 Dec 2026 22:13:11 GMT
ARG package_version=1
# Thu, 17 Dec 2026 22:13:11 GMT
# ARGS: version=25.0.5.1.2-1 resource_version=25.0.5.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-25-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-25-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-25-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Thu, 17 Dec 2026 22:13:11 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:13:11 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-25-amazon-corretto
# Thu, 17 Dec 2026 22:33:26 GMT
COPY /usr/lib/jvm/java-27-amazon-corretto /usr/lib/jvm/java-27-amazon-corretto # buildkit
# Thu, 17 Dec 2026 22:34:04 GMT
ENV JAVA_LTS_HOME=/usr/lib/jvm/java-25-amazon-corretto
# Thu, 17 Dec 2026 22:34:04 GMT
ENV JAVA_CURRENT_HOME=/usr/lib/jvm/java-27-amazon-corretto
# Thu, 17 Dec 2026 22:34:04 GMT
CMD ["gradle"]
# Thu, 17 Dec 2026 22:34:04 GMT
ENV GRADLE_HOME=/opt/gradle
# Thu, 17 Dec 2026 22:34:04 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Thu, 17 Dec 2026 22:34:04 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle         && echo "Ensuring Gradle detects installed JDKs"     && echo "org.gradle.java.installations.auto-detect=false" > /home/gradle/.gradle/gradle.properties     && echo "org.gradle.java.installations.auto-download=false" >> /home/gradle/.gradle/gradle.properties     && echo "org.gradle.java.installations.fromEnv=JAVA_LTS_HOME,JAVA_CURRENT_HOME" >> /home/gradle/.gradle/gradle.properties # buildkit
# Thu, 17 Dec 2026 22:34:04 GMT
VOLUME [/home/gradle/.gradle]
# Thu, 17 Dec 2026 22:34:04 GMT
WORKDIR /home/gradle
# Thu, 17 Dec 2026 22:34:04 GMT
ENV GRADLE_VERSION=9.9.4
# Thu, 17 Dec 2026 22:34:04 GMT
ARG GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
# Thu, 17 Dec 2026 22:34:06 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Thu, 17 Dec 2026 22:34:06 GMT
USER gradle
# Thu, 17 Dec 2026 22:34:07 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Thu, 17 Dec 2026 22:34:07 GMT
USER root
```

-	Layers:
	-	`sha256:e69191c878a3526d09d284c14afa5fff86a67186733d5cb9ce253c6b6dd4c6f9`  
		Last Modified: Thu, 17 Dec 2026 17:04:52 GMT  
		Size: 53.5 MB (53511173 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9829c9bc6e17631d3ec6f0f7387d56ec403771aea7706ef31a3950fa064e42d4`  
		Last Modified: Thu, 17 Dec 2026 22:14:02 GMT  
		Size: 187.5 MB (187534269 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ffa5bb3f4b833de20017af5d5280caae2824e2df8d23790eea0c8d19e0bafaec`  
		Last Modified: Thu, 17 Dec 2026 22:35:12 GMT  
		Size: 176.0 MB (176023773 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:edeca16a9bdebf12700f51281117a2cc9b92d43707bef83eaae7aa84b6a44640`  
		Last Modified: Thu, 17 Dec 2026 22:35:10 GMT  
		Size: 95.6 MB (95553484 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:77721c829beadb4e59dc1f8a22d6d6fe54e65376441542b299acbd65becf6265`  
		Last Modified: Thu, 17 Dec 2026 22:35:04 GMT  
		Size: 1.8 KB (1756 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:41f9a8ea99d2244a4d2bbb6e21e5b4953ed8c37f8a876deda3daa5afd1cc72af`  
		Last Modified: Thu, 17 Dec 2026 22:35:11 GMT  
		Size: 135.0 MB (134971312 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:edecfc4b8f2c8039d99b86744b8089f9544def6de1037594386f0928444e8cc9`  
		Last Modified: Thu, 17 Dec 2026 22:35:06 GMT  
		Size: 29.3 KB (29334 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk-lts-and-current-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:9fb15ae937726bcf96b2b6225ec7642f43bc0a8fe6e773efdacef4a203920a2c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **13.3 MB (13288027 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:26c6182f273722c20de522102407aabc04332fac16bbb9f26a6f5911c95247a8`

```dockerfile
```

-	Layers:
	-	`sha256:b2f8810f2a131f740e7b6f626c0f62f814cabc71081b5d2ab030b52aeaa96b77`  
		Last Modified: Thu, 17 Dec 2026 22:35:05 GMT  
		Size: 13.3 MB (13258198 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:5c1a0813937b3048d1beea052c3406021f734ca2f698f2ca19b075f869ab4d94`  
		Last Modified: Thu, 17 Dec 2026 22:35:04 GMT  
		Size: 29.8 KB (29829 bytes)  
		MIME: application/vnd.in-toto+json
