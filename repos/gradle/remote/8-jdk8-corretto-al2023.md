## `gradle:8-jdk8-corretto-al2023`

```console
$ docker pull gradle@sha256:0e0cd57c39a117d063a190ee471b4e2821b108564d03cb58b2f3cd490d77eec6
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `gradle:8-jdk8-corretto-al2023` - linux; amd64

```console
$ docker pull gradle@sha256:30d86339afdfdf6a348359866e06bad665de7f2b8b71ccd6e3b3ff569b6eebcb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **405.9 MB (405883043 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:440aca414ded7799b77f62a4249dcf024a19b44e1aa97d06b0f530fcc6372115`
-	Default Command: `["gradle"]`

```dockerfile
# Fri, 11 Dec 2026 23:58:59 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:58:59 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:08:37 GMT
ARG version=1.8.0_514.b01-1
# Sat, 12 Dec 2026 00:08:37 GMT
# ARGS: version=1.8.0_514.b01-1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && export resouce_version=$(echo $version | tr '-' '.' | tr '_' '.'| tr -d "b" | awk -F. '{print $2"."$4"."$5"."$6}')     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-1.8.0-amazon-corretto-$version.amzn2023.${ARCH}.rpm" "java-1.8.0-amazon-corretto-devel-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resouce_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-1.8.0-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 12 Dec 2026 00:08:37 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:08:37 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto
# Sat, 12 Dec 2026 00:19:22 GMT
CMD ["gradle"]
# Sat, 12 Dec 2026 00:19:22 GMT
ENV GRADLE_HOME=/opt/gradle
# Sat, 12 Dec 2026 00:19:22 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Sat, 12 Dec 2026 00:19:22 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Sat, 12 Dec 2026 00:19:22 GMT
VOLUME [/home/gradle/.gradle]
# Sat, 12 Dec 2026 00:19:22 GMT
WORKDIR /home/gradle
# Sat, 12 Dec 2026 00:19:22 GMT
ENV GRADLE_VERSION=8.14.9
# Sat, 12 Dec 2026 00:19:22 GMT
ARG GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
# Sat, 12 Dec 2026 00:19:25 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Sat, 12 Dec 2026 00:19:25 GMT
USER gradle
# Sat, 12 Dec 2026 00:19:26 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Sat, 12 Dec 2026 00:19:26 GMT
USER root
```

-	Layers:
	-	`sha256:a7caf38424348cf245e3eb239b4cd9aa80cb046ecc56de494cc9790864795cfe`  
		Last Modified: Thu, 10 Dec 2026 00:07:06 GMT  
		Size: 54.6 MB (54623891 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5bfb253f647566c423465194a50c1f5d2765b10f0f96cf991613c2dba466bf86`  
		Last Modified: Sat, 12 Dec 2026 00:08:57 GMT  
		Size: 118.1 MB (118126375 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5e79f0f2ec268d306be8c161f6d0664378bf184b0dea008bb9121ca58d2ff9d7`  
		Last Modified: Sat, 12 Dec 2026 00:19:58 GMT  
		Size: 96.2 MB (96163467 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a8898dfb5ee57124fb083b4df10e209d2673182c928a883e104383053c0701a8`  
		Last Modified: Sat, 12 Dec 2026 00:19:54 GMT  
		Size: 1.6 KB (1645 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:36a1495d4ab3fc866338b3c670ed9f2587304b517f6ed154c2a029f890337d1e`  
		Last Modified: Sat, 12 Dec 2026 00:19:59 GMT  
		Size: 136.9 MB (136912729 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4ff49000794c03db51991be1f775d8f04a0be0d8dff62977bc7670b22547c396`  
		Last Modified: Sat, 12 Dec 2026 00:19:54 GMT  
		Size: 54.9 KB (54904 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:8-jdk8-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:0c6985ad8a259a47739f885a8f92af90cb3e92db30b0f0ae958180713f47ba2a
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **13.1 MB (13063329 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8a5c8acba6fd3d951d8eba57abf25f2399e8c10382c2d1e429dd6768ba3db942`

```dockerfile
```

-	Layers:
	-	`sha256:560ea3644c5e0645f1685afbea8db1e3bcf13d60645fa7c0fac27a7514f39da6`  
		Last Modified: Sat, 12 Dec 2026 00:19:55 GMT  
		Size: 13.0 MB (13041675 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:b833fc5d25b9cecdf2879c03ba0070e774fdd23bc42c87cb3c98f2e1307cf280`  
		Last Modified: Sat, 12 Dec 2026 00:19:54 GMT  
		Size: 21.7 KB (21654 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:8-jdk8-corretto-al2023` - linux; arm64 variant v8

```console
$ docker pull gradle@sha256:ea7a41be2bcdedc5b1975edb9610c4a61a5024754b2e4771d0720a4103cc8baa
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **404.0 MB (404022417 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:abf9d363785887f7bf1749d20d4e86fd70e0fa9c33072c5c326aca964598879c`
-	Default Command: `["gradle"]`

```dockerfile
# Fri, 11 Dec 2026 23:59:51 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:59:51 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:09:38 GMT
ARG version=1.8.0_514.b01-1
# Sat, 12 Dec 2026 00:09:38 GMT
# ARGS: version=1.8.0_514.b01-1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && export resouce_version=$(echo $version | tr '-' '.' | tr '_' '.'| tr -d "b" | awk -F. '{print $2"."$4"."$5"."$6}')     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-1.8.0-amazon-corretto-$version.amzn2023.${ARCH}.rpm" "java-1.8.0-amazon-corretto-devel-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resouce_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-1.8.0-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 12 Dec 2026 00:09:38 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:09:38 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto
# Sat, 12 Dec 2026 00:20:10 GMT
CMD ["gradle"]
# Sat, 12 Dec 2026 00:20:10 GMT
ENV GRADLE_HOME=/opt/gradle
# Sat, 12 Dec 2026 00:20:10 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Sat, 12 Dec 2026 00:20:10 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Sat, 12 Dec 2026 00:20:10 GMT
VOLUME [/home/gradle/.gradle]
# Sat, 12 Dec 2026 00:20:10 GMT
WORKDIR /home/gradle
# Sat, 12 Dec 2026 00:20:10 GMT
ENV GRADLE_VERSION=8.14.9
# Sat, 12 Dec 2026 00:20:10 GMT
ARG GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
# Sat, 12 Dec 2026 00:20:13 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Sat, 12 Dec 2026 00:20:13 GMT
USER gradle
# Sat, 12 Dec 2026 00:20:14 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Sat, 12 Dec 2026 00:20:14 GMT
USER root
```

-	Layers:
	-	`sha256:00016ca5cecd76d13bbe45e08bca94fa0a7be70b29a34441c17287d12f60e84a`  
		Last Modified: Thu, 10 Dec 2026 01:06:54 GMT  
		Size: 53.5 MB (53487794 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b7540a33880e8936b4690b1d75c481092c222e28ec597506605ac4fa0c477483`  
		Last Modified: Sat, 12 Dec 2026 00:09:57 GMT  
		Size: 118.0 MB (118012581 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6f82c8e9c2cc74c3963bc9a3d39bfc3f1290421ba904eb447635cb26b8214e88`  
		Last Modified: Sat, 12 Dec 2026 00:20:47 GMT  
		Size: 95.5 MB (95548099 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6b9cb71eef65f9b192af107190aa8694e18566007aeb618cf2871ab4aff73105`  
		Last Modified: Sat, 12 Dec 2026 00:20:43 GMT  
		Size: 1.6 KB (1645 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e5fa7a70e076dba42deb19dcbaae423d8667a886ef392e3911cf3b2c48b9b724`  
		Last Modified: Sat, 12 Dec 2026 00:20:48 GMT  
		Size: 136.9 MB (136912730 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6ffb3a5b2500148329fdf25459802d687f3f3e4e80c572a9f216de0f9bd5f031`  
		Last Modified: Sat, 12 Dec 2026 00:20:43 GMT  
		Size: 59.5 KB (59536 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:8-jdk8-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:796f9ba99dbb2ccbc80a21abe2c19292f16751db0b3bd2d2b01685e1259aa435
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **13.1 MB (13063849 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:553ac426687933edd578de8d08863f37d4bb6c06f6c1503536be04230896930a`

```dockerfile
```

-	Layers:
	-	`sha256:83098ae39ae790ad0a30dc82772ecb3f11897a1c89a96e0a4324a91f8055f32d`  
		Last Modified: Sat, 12 Dec 2026 00:20:44 GMT  
		Size: 13.0 MB (13041998 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7af288f4b25a75ba48609046d56d938e4fa01cbd899b6a2992ed76b87d0c9f91`  
		Last Modified: Sat, 12 Dec 2026 00:20:43 GMT  
		Size: 21.9 KB (21851 bytes)  
		MIME: application/vnd.in-toto+json
