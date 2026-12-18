## `gradle:8-jdk8-corretto-al2023`

```console
$ docker pull gradle@sha256:71f3253bdd0a6f40086faa3ba614623cb2f937b162594df47e4295fdb49ee011
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `gradle:8-jdk8-corretto-al2023` - linux; amd64

```console
$ docker pull gradle@sha256:0f39dd516aae843b0548100a148838f81a26c84623db893f3c0f7a8af7887f79
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **405.9 MB (405916531 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:727dfb66c8b15599711394a9265b0c60bb4abcdbda9d41e0758d1bb64ec0193c`
-	Default Command: `["gradle"]`

```dockerfile
# Thu, 17 Dec 2026 21:27:21 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:27:21 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:09:32 GMT
ARG version=1.8.0_514.b01-1
# Thu, 17 Dec 2026 22:09:32 GMT
# ARGS: version=1.8.0_514.b01-1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && export resouce_version=$(echo $version | tr '-' '.' | tr '_' '.'| tr -d "b" | awk -F. '{print $2"."$4"."$5"."$6}')     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-1.8.0-amazon-corretto-$version.amzn2023.${ARCH}.rpm" "java-1.8.0-amazon-corretto-devel-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resouce_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-1.8.0-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Thu, 17 Dec 2026 22:09:32 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:09:32 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto
# Thu, 17 Dec 2026 22:34:17 GMT
CMD ["gradle"]
# Thu, 17 Dec 2026 22:34:17 GMT
ENV GRADLE_HOME=/opt/gradle
# Thu, 17 Dec 2026 22:34:17 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Thu, 17 Dec 2026 22:34:17 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Thu, 17 Dec 2026 22:34:17 GMT
VOLUME [/home/gradle/.gradle]
# Thu, 17 Dec 2026 22:34:17 GMT
WORKDIR /home/gradle
# Thu, 17 Dec 2026 22:34:17 GMT
ENV GRADLE_VERSION=8.14.9
# Thu, 17 Dec 2026 22:34:17 GMT
ARG GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
# Thu, 17 Dec 2026 22:34:20 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Thu, 17 Dec 2026 22:34:20 GMT
USER gradle
# Thu, 17 Dec 2026 22:34:21 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Thu, 17 Dec 2026 22:34:21 GMT
USER root
```

-	Layers:
	-	`sha256:b52244fcf21e830b83a8fd2e45af35f3382a49fc941249c6cabcc915a75e7951`  
		Last Modified: Thu, 17 Dec 2026 17:05:01 GMT  
		Size: 54.6 MB (54648184 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:029bd032c02202957edcf6c89a92ca5d24f99268af7bece3ff36bf89556b8bc6`  
		Last Modified: Thu, 17 Dec 2026 22:10:13 GMT  
		Size: 118.1 MB (118127443 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c8335f4c9807b9a752f2506e0b999ce976af67af6d96369276269606963105cf`  
		Last Modified: Thu, 17 Dec 2026 22:35:19 GMT  
		Size: 96.2 MB (96171571 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e32140b55ff52243e2f10742b8a25d6b60ff5411d7799b15a651d81a221c7543`  
		Last Modified: Thu, 17 Dec 2026 22:35:14 GMT  
		Size: 1.6 KB (1648 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a769a026383b3ad570a4d3dc76be14e71d55edd1fba0e0193f3644c87bed369d`  
		Last Modified: Thu, 17 Dec 2026 22:35:19 GMT  
		Size: 136.9 MB (136912734 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7fd197cd4e5d1c8abd58de76a3e609659fb438536685162246717e69692e824a`  
		Last Modified: Thu, 17 Dec 2026 22:35:14 GMT  
		Size: 54.9 KB (54919 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:8-jdk8-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:5f1fc477101a156542a88544457527323ac4cc0a0c01537709f31555bfa5bf9c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **13.3 MB (13315447 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:85d64e4fa3f0cfaabacb26049aaace66fee71ebe8298fc736b1e994faa308718`

```dockerfile
```

-	Layers:
	-	`sha256:179669f63da31c3d0090379fde6f81880bb1a2b5b3b872e1a912bf84e6873604`  
		Last Modified: Thu, 17 Dec 2026 22:35:14 GMT  
		Size: 13.3 MB (13293793 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0bb9fb57c9241379c6d86de3ec05c605002a8a82ccbe11f0c73f2aa58365b872`  
		Last Modified: Thu, 17 Dec 2026 22:35:14 GMT  
		Size: 21.7 KB (21654 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:8-jdk8-corretto-al2023` - linux; arm64 variant v8

```console
$ docker pull gradle@sha256:9fe81e108731049245c1a7f7128cf1ae58b8e39acb8c9ec8b0a667994216c266
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **404.1 MB (404054420 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:699ab58ba72c26577cee2e582483832a7b4dc646c8fba423d7a5e3d8ebb14574`
-	Default Command: `["gradle"]`

```dockerfile
# Thu, 17 Dec 2026 21:27:19 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:27:19 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:09:32 GMT
ARG version=1.8.0_514.b01-1
# Thu, 17 Dec 2026 22:09:32 GMT
# ARGS: version=1.8.0_514.b01-1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && export resouce_version=$(echo $version | tr '-' '.' | tr '_' '.'| tr -d "b" | awk -F. '{print $2"."$4"."$5"."$6}')     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-1.8.0-amazon-corretto-$version.amzn2023.${ARCH}.rpm" "java-1.8.0-amazon-corretto-devel-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resouce_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-1.8.0-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Thu, 17 Dec 2026 22:09:32 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:09:32 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto
# Thu, 17 Dec 2026 22:34:07 GMT
CMD ["gradle"]
# Thu, 17 Dec 2026 22:34:07 GMT
ENV GRADLE_HOME=/opt/gradle
# Thu, 17 Dec 2026 22:34:07 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Thu, 17 Dec 2026 22:34:07 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Thu, 17 Dec 2026 22:34:07 GMT
VOLUME [/home/gradle/.gradle]
# Thu, 17 Dec 2026 22:34:07 GMT
WORKDIR /home/gradle
# Thu, 17 Dec 2026 22:34:07 GMT
ENV GRADLE_VERSION=8.14.9
# Thu, 17 Dec 2026 22:34:07 GMT
ARG GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
# Thu, 17 Dec 2026 22:34:10 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Thu, 17 Dec 2026 22:34:10 GMT
USER gradle
# Thu, 17 Dec 2026 22:34:11 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Thu, 17 Dec 2026 22:34:11 GMT
USER root
```

-	Layers:
	-	`sha256:e69191c878a3526d09d284c14afa5fff86a67186733d5cb9ce253c6b6dd4c6f9`  
		Last Modified: Thu, 17 Dec 2026 17:04:52 GMT  
		Size: 53.5 MB (53511173 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:12cd0427cd6602c6eeac1054e0b41469f9abc9fc79651b093a36d3361b4dd71d`  
		Last Modified: Thu, 17 Dec 2026 22:10:14 GMT  
		Size: 118.0 MB (118013078 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2faa5622cf698625721d964ac9c35050ec0a6125b560a534cecd48fd4b2096ed`  
		Last Modified: Thu, 17 Dec 2026 22:35:08 GMT  
		Size: 95.6 MB (95556225 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d2db0dbd19fcb5b5cedd718390150b7826cd6cc9c9ad340d177875e59dc5f0fe`  
		Last Modified: Thu, 17 Dec 2026 22:35:05 GMT  
		Size: 1.6 KB (1647 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0342d7be01d26f6c4386183fdeee66726eb9c98a0c4f2ba82f9929f1c71911e5`  
		Last Modified: Thu, 17 Dec 2026 22:35:09 GMT  
		Size: 136.9 MB (136912730 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cf505633563a9cba2a046baf0bf41c1ffc0e4f6f009ad7be23b08c5c529f0ed1`  
		Last Modified: Thu, 17 Dec 2026 22:35:05 GMT  
		Size: 59.5 KB (59535 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:8-jdk8-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:2ea7f9bb4b98af61b05aeebb8ee21f31572b4d30e117da2c094ebb2de0e2efb6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **13.3 MB (13315966 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:35a914fe91b5b7c892ebd9778af9cc74138eb64f7ee8e4e5bb49e8d4029643e0`

```dockerfile
```

-	Layers:
	-	`sha256:1ffcc7f5dbb954ac93251341d8bae017241ee452fba0d00c65a31ec2b3d2c8ab`  
		Last Modified: Thu, 17 Dec 2026 22:35:05 GMT  
		Size: 13.3 MB (13294116 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c2d73054f36bbed7cdd3a37b0e783836bb7db225a3f608712e21892f77d96688`  
		Last Modified: Thu, 17 Dec 2026 22:35:05 GMT  
		Size: 21.9 KB (21850 bytes)  
		MIME: application/vnd.in-toto+json
