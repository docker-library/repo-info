## `gradle:9-jdk21-corretto-al2023`

```console
$ docker pull gradle@sha256:e37fa28ff1d1ecdd95fe00992dbbd7ca5c22c85e0001dc484731d01a52595ae8
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `gradle:9-jdk21-corretto-al2023` - linux; amd64

```console
$ docker pull gradle@sha256:e400ab731d8f8cbe856b43c0d64cc6b25c94e9172afb069e813d29f97dc1e00d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **456.5 MB (456537260 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a60c0cf3b0ab2e1bfe35427d4226832a084de41c347395d5b918e4c102e36725`
-	Default Command: `["gradle"]`

```dockerfile
# Wed, 09 Dec 2026 21:49:10 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:49:10 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:11:50 GMT
ARG version=21.0.13.1.2-1
# Wed, 09 Dec 2026 22:11:50 GMT
ARG resource_version=21.0.13.1.2
# Wed, 09 Dec 2026 22:11:50 GMT
ARG package_version=1
# Wed, 09 Dec 2026 22:11:50 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 09 Dec 2026 22:11:50 GMT
ENV LANG=C.UTF-8
# Wed, 09 Dec 2026 22:11:50 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
# Thu, 10 Dec 2026 19:21:20 GMT
CMD ["gradle"]
# Thu, 10 Dec 2026 19:21:20 GMT
ENV GRADLE_HOME=/opt/gradle
# Thu, 10 Dec 2026 19:21:20 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Thu, 10 Dec 2026 19:21:20 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Thu, 10 Dec 2026 19:21:20 GMT
VOLUME [/home/gradle/.gradle]
# Thu, 10 Dec 2026 19:21:20 GMT
WORKDIR /home/gradle
# Thu, 10 Dec 2026 19:21:20 GMT
ENV GRADLE_VERSION=9.9.4
# Thu, 10 Dec 2026 19:21:20 GMT
ARG GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
# Thu, 10 Dec 2026 19:21:23 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Thu, 10 Dec 2026 19:21:23 GMT
USER gradle
# Thu, 10 Dec 2026 19:21:24 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Thu, 10 Dec 2026 19:21:24 GMT
USER root
```

-	Layers:
	-	`sha256:57f8bed354f2936764c797b7478e9f981879024efef7ee5e052329f88cfec4f1`  
		Last Modified: Fri, 04 Dec 2026 19:14:29 GMT  
		Size: 54.6 MB (54623544 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3a313c53e0245b6058e7a1febf741d1beae5093a83cb9f0edac87ef9bfb640c2`  
		Last Modified: Wed, 09 Dec 2026 22:12:11 GMT  
		Size: 170.7 MB (170740738 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e89f58e39c72a3cb953d2567a92a706221ed7867733e4359f6b8c7e3738b26b2`  
		Last Modified: Thu, 10 Dec 2026 19:21:57 GMT  
		Size: 96.2 MB (96174375 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b476edb358db3d30bc8592c641b435c0e6aa22c115b85b56893075bfd34c7c7f`  
		Last Modified: Thu, 10 Dec 2026 19:21:52 GMT  
		Size: 1.6 KB (1646 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:301cf1ace1d97ed18b63aaf398f17a2c36e3a8574eff13ca72e6c87a8d06a3b7`  
		Last Modified: Thu, 10 Dec 2026 19:21:57 GMT  
		Size: 135.0 MB (134971296 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e5ed17423d783cd36512f3d63795715c6b49e2fe4419a27ab4edfaa34b989dc9`  
		Last Modified: Thu, 10 Dec 2026 19:21:52 GMT  
		Size: 25.6 KB (25629 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk21-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:769b0d4ed4cbac99bfc1ff26517fceb6af3534921beccd105af32a846be4d30d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **12.7 MB (12724726 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e00231c5f99a190cbc60d8a6896ce6cb76baba9547e83390665671a8f8100bf4`

```dockerfile
```

-	Layers:
	-	`sha256:efa5a16e279ab65e7b198ccb169d9a49bb1fa94cd39ebcfd895f1822a965ea38`  
		Last Modified: Thu, 10 Dec 2026 19:21:53 GMT  
		Size: 12.7 MB (12703075 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7caa799aa5b4338d9254a517d5ac84f74a79fd1eb4764eb15f1778af6828676c`  
		Last Modified: Thu, 10 Dec 2026 19:21:52 GMT  
		Size: 21.7 KB (21651 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:9-jdk21-corretto-al2023` - linux; arm64 variant v8

```console
$ docker pull gradle@sha256:4fa19a2663f073bedbea2a3c4accd023c5f388075bbacc6cf9ae753975b681dd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **453.1 MB (453077537 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4052f30f6ac6b39f496873ec31a7974afd189f48df0df80e8faa64c9e0a94098`
-	Default Command: `["gradle"]`

```dockerfile
# Wed, 09 Dec 2026 21:49:13 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:49:13 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:11:42 GMT
ARG version=21.0.13.1.2-1
# Wed, 09 Dec 2026 22:11:42 GMT
ARG resource_version=21.0.13.1.2
# Wed, 09 Dec 2026 22:11:42 GMT
ARG package_version=1
# Wed, 09 Dec 2026 22:11:42 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 09 Dec 2026 22:11:42 GMT
ENV LANG=C.UTF-8
# Wed, 09 Dec 2026 22:11:42 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
# Thu, 10 Dec 2026 20:12:37 GMT
CMD ["gradle"]
# Thu, 10 Dec 2026 20:12:37 GMT
ENV GRADLE_HOME=/opt/gradle
# Thu, 10 Dec 2026 20:12:37 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Thu, 10 Dec 2026 20:12:38 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Thu, 10 Dec 2026 20:12:38 GMT
VOLUME [/home/gradle/.gradle]
# Thu, 10 Dec 2026 20:12:38 GMT
WORKDIR /home/gradle
# Thu, 10 Dec 2026 20:12:38 GMT
ENV GRADLE_VERSION=9.9.4
# Thu, 10 Dec 2026 20:12:38 GMT
ARG GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
# Thu, 10 Dec 2026 20:12:40 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Thu, 10 Dec 2026 20:12:40 GMT
USER gradle
# Thu, 10 Dec 2026 20:12:41 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Thu, 10 Dec 2026 20:12:41 GMT
USER root
```

-	Layers:
	-	`sha256:66ee6c7084f7a1fffd00f894334923e5e40214a277ce170fb875b73af8e17ee3`  
		Last Modified: Fri, 04 Dec 2026 19:42:15 GMT  
		Size: 53.5 MB (53486287 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b5e4961b5bc9a380640bf1ce1543f75be849311201b6dbab47e88654ffc74f0a`  
		Last Modified: Wed, 09 Dec 2026 22:12:06 GMT  
		Size: 169.0 MB (169031736 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7657e7493d6fc88da489850da650d42e3c9dce27e252ec33d43f2f42b2399884`  
		Last Modified: Thu, 10 Dec 2026 20:13:14 GMT  
		Size: 95.6 MB (95557170 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a1dcfc31271933e8956fd9b1e44bd15e98b3bdcd28e8e915b4f8b17afd882276`  
		Last Modified: Thu, 10 Dec 2026 20:13:11 GMT  
		Size: 1.6 KB (1648 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:33818b3fc347df40a90c42c034636072efba5b15ff495f6b4084948b2b4d119a`  
		Last Modified: Thu, 10 Dec 2026 20:13:15 GMT  
		Size: 135.0 MB (134971312 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:34f9515fae2fc169c0cb3749fb6c9ea304075fecdd409b46398505f0b09cc26b`  
		Last Modified: Thu, 10 Dec 2026 20:13:10 GMT  
		Size: 29.4 KB (29352 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk21-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:f7929147505d4fa655951d18274ed84d2c6617ec440109d2b3a798fc8b396a71
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **12.7 MB (12723926 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:842d40ec76c455a9a54f2b39ab6a2df247345b88511128aada507bde239e19d5`

```dockerfile
```

-	Layers:
	-	`sha256:199ffa48730b8c323c58aeae1c8b77c2315ccaaeade8d018d12913eb4c10b020`  
		Last Modified: Thu, 10 Dec 2026 20:13:11 GMT  
		Size: 12.7 MB (12702078 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b1cbecd149fb33491f96f4590420a168f0a74cbfb6f5b44162ca636b567423fa`  
		Last Modified: Thu, 10 Dec 2026 20:13:10 GMT  
		Size: 21.8 KB (21848 bytes)  
		MIME: application/vnd.in-toto+json
