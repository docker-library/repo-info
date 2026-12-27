## `gradle:8-jdk8-corretto-al2023`

```console
$ docker pull gradle@sha256:1b057dec3ce8a017c90b045bc61200301a2f7ad9a7b28bb3951d66aaecc4c829
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `gradle:8-jdk8-corretto-al2023` - linux; amd64

```console
$ docker pull gradle@sha256:05436dfbbbdfa9c71ad9a2c5d24e0468362fb8d7d39d71a677462b95a4ef8c06
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **405.9 MB (405913243 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d9f3d9d9c170ed8f6744d6992b3ef751e7b8d74f37607f6d29d614a7aaff4fb4`
-	Default Command: `["gradle"]`

```dockerfile
# Sat, 26 Dec 2026 23:04:55 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:04:55 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:20:29 GMT
ARG version=1.8.0_514.b01-1
# Sat, 26 Dec 2026 23:20:29 GMT
# ARGS: version=1.8.0_514.b01-1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && export resouce_version=$(echo $version | tr '-' '.' | tr '_' '.'| tr -d "b" | awk -F. '{print $2"."$4"."$5"."$6}')     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-1.8.0-amazon-corretto-$version.amzn2023.${ARCH}.rpm" "java-1.8.0-amazon-corretto-devel-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resouce_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-1.8.0-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 26 Dec 2026 23:20:29 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:20:29 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto
# Sun, 27 Dec 2026 00:11:22 GMT
CMD ["gradle"]
# Sun, 27 Dec 2026 00:11:22 GMT
ENV GRADLE_HOME=/opt/gradle
# Sun, 27 Dec 2026 00:11:22 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Sun, 27 Dec 2026 00:11:23 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Sun, 27 Dec 2026 00:11:23 GMT
VOLUME [/home/gradle/.gradle]
# Sun, 27 Dec 2026 00:11:23 GMT
WORKDIR /home/gradle
# Sun, 27 Dec 2026 00:11:23 GMT
ENV GRADLE_VERSION=8.14.9
# Sun, 27 Dec 2026 00:11:23 GMT
ARG GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
# Sun, 27 Dec 2026 00:11:25 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Sun, 27 Dec 2026 00:11:25 GMT
USER gradle
# Sun, 27 Dec 2026 00:11:26 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Sun, 27 Dec 2026 00:11:26 GMT
USER root
```

-	Layers:
	-	`sha256:eec942b454286701589dac3735e1f5021c46c7af2c24c0116d5cc4fe98400ebc`  
		Last Modified: Sun, 20 Dec 2026 02:22:09 GMT  
		Size: 54.6 MB (54648153 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ff7621e2dc03606ae2ed6ccccf783f44d4f652b65ff8c189dd72dea6d52240ba`  
		Last Modified: Sat, 26 Dec 2026 23:21:09 GMT  
		Size: 118.1 MB (118127606 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e0dac63d3f8b3bbbb8dc1c4d7f2ac282f38115d47a32ae5b6676308965dcb19c`  
		Last Modified: Sun, 27 Dec 2026 00:12:19 GMT  
		Size: 96.2 MB (96168205 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:487566c58eea635abf5c96cf2a82e4e88ed18b494698cb7ebd89db2e01bf3b3d`  
		Last Modified: Sun, 27 Dec 2026 00:12:15 GMT  
		Size: 1.6 KB (1646 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4d156705b3bcfb99d0070303dbf21708c5a8e20c09c46c9badc0ec81c738dc4a`  
		Last Modified: Sun, 27 Dec 2026 00:12:20 GMT  
		Size: 136.9 MB (136912693 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0248e1997582d180ab17e9574ac04925690448bfe683243b0633642d05beb4f9`  
		Last Modified: Sun, 27 Dec 2026 00:12:15 GMT  
		Size: 54.9 KB (54908 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:8-jdk8-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:e862182a98f2a6effa47534257604c1cee7336b6b47ea8c6ea0b840a47e608dd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **13.3 MB (13315447 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4ad896bfa448e9da10d6fbed23a0be50595b6f91b81796356465d81a35acca34`

```dockerfile
```

-	Layers:
	-	`sha256:8b1c00371c5d351faff19353f8bbaef933c2673a0e9f3a746182067f4fb4d821`  
		Last Modified: Sun, 27 Dec 2026 00:12:16 GMT  
		Size: 13.3 MB (13293793 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2d0fcfb6e2b77b133385f38e0c0e0aed72866e7a94bd7f2f9743daa5d3467836`  
		Last Modified: Sun, 27 Dec 2026 00:12:15 GMT  
		Size: 21.7 KB (21654 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:8-jdk8-corretto-al2023` - linux; arm64 variant v8

```console
$ docker pull gradle@sha256:53b30ea0de3e77aa5eda4c762a0fe2cb1e35a0e78062c798001cfdec96fb94d2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **404.1 MB (404052449 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:52ec54b0be439f4a3979f1c70e619506834b333856cbf56ce734b761c3993640`
-	Default Command: `["gradle"]`

```dockerfile
# Sat, 26 Dec 2026 23:07:12 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:07:12 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:27:02 GMT
ARG version=1.8.0_514.b01-1
# Sat, 26 Dec 2026 23:27:02 GMT
# ARGS: version=1.8.0_514.b01-1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && export resouce_version=$(echo $version | tr '-' '.' | tr '_' '.'| tr -d "b" | awk -F. '{print $2"."$4"."$5"."$6}')     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-1.8.0-amazon-corretto-$version.amzn2023.${ARCH}.rpm" "java-1.8.0-amazon-corretto-devel-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resouce_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-1.8.0-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 26 Dec 2026 23:27:02 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:27:02 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto
# Sun, 27 Dec 2026 00:10:59 GMT
CMD ["gradle"]
# Sun, 27 Dec 2026 00:10:59 GMT
ENV GRADLE_HOME=/opt/gradle
# Sun, 27 Dec 2026 00:10:59 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Sun, 27 Dec 2026 00:11:00 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Sun, 27 Dec 2026 00:11:00 GMT
VOLUME [/home/gradle/.gradle]
# Sun, 27 Dec 2026 00:11:00 GMT
WORKDIR /home/gradle
# Sun, 27 Dec 2026 00:11:00 GMT
ENV GRADLE_VERSION=8.14.9
# Sun, 27 Dec 2026 00:11:00 GMT
ARG GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
# Sun, 27 Dec 2026 00:11:03 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Sun, 27 Dec 2026 00:11:03 GMT
USER gradle
# Sun, 27 Dec 2026 00:11:03 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Sun, 27 Dec 2026 00:11:03 GMT
USER root
```

-	Layers:
	-	`sha256:d0937867755f7d1ccdb57de32bd31f652e79822c8234f0119b59bf4560549fe7`  
		Last Modified: Sun, 20 Dec 2026 02:22:09 GMT  
		Size: 53.5 MB (53511626 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:53a73b3445eef2d8efa437ef0549995db111afdc7f579f50dcfacef45d00be3e`  
		Last Modified: Sat, 26 Dec 2026 23:27:47 GMT  
		Size: 118.0 MB (118013221 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4d1986f0e189e35562114ff29d2b3c6477c5d8ec9147a2446bff73686d63295c`  
		Last Modified: Sun, 27 Dec 2026 00:12:01 GMT  
		Size: 95.6 MB (95553670 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5ff6d5bf31caf41c838053544b322001a42890a0b36ab67af42b69e2c1bda3d9`  
		Last Modified: Sun, 27 Dec 2026 00:11:58 GMT  
		Size: 1.6 KB (1648 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f93e6279263b25de9e1d70c8a57ccedacc61ce76f1c71cc09a770ac2380cff50`  
		Last Modified: Sun, 27 Dec 2026 00:12:02 GMT  
		Size: 136.9 MB (136912729 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:464f2337ebee87e0b84b6db09eebde933e6eca6175620623646a4232a57d2d17`  
		Last Modified: Sun, 27 Dec 2026 00:11:58 GMT  
		Size: 59.5 KB (59523 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:8-jdk8-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:5edf20f81242dcc793b4c99ec632024507f4214b6704717ff83db9bb20e2257b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **13.3 MB (13315967 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1d3cc6b8b9b13387bf62f6a482dbf728e565ef5f2ed9d98b4682ecc1aa19f5b6`

```dockerfile
```

-	Layers:
	-	`sha256:22358773578ab1a3066d32d6af57150bec46c80e4f88710e2254a4ce9552be49`  
		Last Modified: Sun, 27 Dec 2026 00:11:58 GMT  
		Size: 13.3 MB (13294116 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:443b45ce66db375562e8a847910f3b3e82ebb30ef864c70050756e781f994cf2`  
		Last Modified: Sun, 27 Dec 2026 00:11:58 GMT  
		Size: 21.9 KB (21851 bytes)  
		MIME: application/vnd.in-toto+json
