## `gradle:8-jdk8-corretto-al2023`

```console
$ docker pull gradle@sha256:9b93da1a6a13dfebac7805ca1e0ee231d6a6ad1da5a3d23e84e82ede63e963b0
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `gradle:8-jdk8-corretto-al2023` - linux; amd64

```console
$ docker pull gradle@sha256:4b15a31de7c67b6fcff6fc0ffbf19ebca319295f5987b67d57aacb77fc5bc2da
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **408.2 MB (408223446 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5affbb31067f5f4aa74b55813d40675bf22e2edd0b01d57175b74dcbefe13221`
-	Default Command: `["gradle"]`

```dockerfile
# Fri, 04 Dec 2026 02:08:38 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 02:08:38 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:09:01 GMT
ARG version=1.8.0_514.b01-1
# Fri, 04 Dec 2026 03:09:01 GMT
# ARGS: version=1.8.0_514.b01-1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && export resouce_version=$(echo $version | tr '-' '.' | tr '_' '.'| tr -d "b" | awk -F. '{print $2"."$4"."$5"."$6}')     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-1.8.0-amazon-corretto-$version.amzn2023.${ARCH}.rpm" "java-1.8.0-amazon-corretto-devel-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resouce_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-1.8.0-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 03:09:01 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 03:09:01 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto
# Fri, 04 Dec 2026 04:10:22 GMT
CMD ["gradle"]
# Fri, 04 Dec 2026 04:10:22 GMT
ENV GRADLE_HOME=/opt/gradle
# Fri, 04 Dec 2026 04:10:22 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Fri, 04 Dec 2026 04:10:23 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Fri, 04 Dec 2026 04:10:23 GMT
VOLUME [/home/gradle/.gradle]
# Fri, 04 Dec 2026 04:10:23 GMT
WORKDIR /home/gradle
# Fri, 04 Dec 2026 04:10:23 GMT
ENV GRADLE_VERSION=8.14.8
# Fri, 04 Dec 2026 04:10:23 GMT
ARG GRADLE_DOWNLOAD_SHA256=94da89692fc3ca6d2d0ce6bb48548762ea0f1897ba444286f5c7f3759c7af651
# Fri, 04 Dec 2026 04:10:26 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=94da89692fc3ca6d2d0ce6bb48548762ea0f1897ba444286f5c7f3759c7af651
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Fri, 04 Dec 2026 04:10:26 GMT
USER gradle
# Fri, 04 Dec 2026 04:10:26 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=94da89692fc3ca6d2d0ce6bb48548762ea0f1897ba444286f5c7f3759c7af651
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Fri, 04 Dec 2026 04:10:26 GMT
USER root
```

-	Layers:
	-	`sha256:4068529981df3ea9826c7e385c8246b6636bb132fd718e4981c48b3280ccd6ea`  
		Last Modified: Fri, 27 Nov 2026 19:41:43 GMT  
		Size: 54.6 MB (54565834 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:45603a13293e4efb94e28ef88c3345d9842827c95b0511299ee7081171c54283`  
		Last Modified: Fri, 04 Dec 2026 03:09:19 GMT  
		Size: 118.1 MB (118128093 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8ef34f426653f5b54b535c1e0672855099001c5d3eb3548afd6fecf964584e05`  
		Last Modified: Fri, 04 Dec 2026 04:10:57 GMT  
		Size: 96.0 MB (95973632 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:25940a1aa3b7127777d3fb670a68cbcea52a07f2869939f2a7cebe4dd481f274`  
		Last Modified: Fri, 04 Dec 2026 04:10:53 GMT  
		Size: 1.6 KB (1644 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:03baf9307625135a332f18310c677210bd3d065ca632b72501626c2f1f3e0b5f`  
		Last Modified: Fri, 04 Dec 2026 04:10:58 GMT  
		Size: 139.5 MB (139499309 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5153ca16a8bdce72d4980a6f1eb77d55dca32e1e889498a04ab612bfe6cb4062`  
		Last Modified: Fri, 04 Dec 2026 04:10:53 GMT  
		Size: 54.9 KB (54902 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:8-jdk8-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:9a86398212cd7228f32f275a58ba4de4b50267d3c753257b1cf7f11b798c37ab
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **13.0 MB (13031682 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3bfd21be1efc63bdd9d12cfcedb95e7a9c8209d32d8adbd6bc6e825017777207`

```dockerfile
```

-	Layers:
	-	`sha256:8930c265c0619bd124bfc1564847f172dc2c5601423840cde30791795c282ffa`  
		Last Modified: Fri, 04 Dec 2026 04:10:54 GMT  
		Size: 13.0 MB (13010029 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c6fb20b672e3e37d5fff880df8edb81a4b8e7909ee6506828562bab865dcba9e`  
		Last Modified: Fri, 04 Dec 2026 04:10:53 GMT  
		Size: 21.7 KB (21653 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:8-jdk8-corretto-al2023` - linux; arm64 variant v8

```console
$ docker pull gradle@sha256:c96153f638e5455317a525bd11d91258e703b9e3f5a3e6674aa73532ab0c5fd6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **406.4 MB (406411862 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b1063ace4016ad63ba4b0269ff25128ac6e3260f2fc9745f80b5a6bd63cdbd04`
-	Default Command: `["gradle"]`

```dockerfile
# Fri, 04 Dec 2026 02:08:12 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 02:08:12 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:09:10 GMT
ARG version=1.8.0_514.b01-1
# Fri, 04 Dec 2026 03:09:10 GMT
# ARGS: version=1.8.0_514.b01-1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && export resouce_version=$(echo $version | tr '-' '.' | tr '_' '.'| tr -d "b" | awk -F. '{print $2"."$4"."$5"."$6}')     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-1.8.0-amazon-corretto-$version.amzn2023.${ARCH}.rpm" "java-1.8.0-amazon-corretto-devel-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resouce_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-1.8.0-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 03:09:10 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 03:09:10 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto
# Fri, 04 Dec 2026 04:10:02 GMT
CMD ["gradle"]
# Fri, 04 Dec 2026 04:10:02 GMT
ENV GRADLE_HOME=/opt/gradle
# Fri, 04 Dec 2026 04:10:02 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Fri, 04 Dec 2026 04:10:02 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Fri, 04 Dec 2026 04:10:02 GMT
VOLUME [/home/gradle/.gradle]
# Fri, 04 Dec 2026 04:10:02 GMT
WORKDIR /home/gradle
# Fri, 04 Dec 2026 04:10:02 GMT
ENV GRADLE_VERSION=8.14.8
# Fri, 04 Dec 2026 04:10:02 GMT
ARG GRADLE_DOWNLOAD_SHA256=94da89692fc3ca6d2d0ce6bb48548762ea0f1897ba444286f5c7f3759c7af651
# Fri, 04 Dec 2026 04:10:06 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=94da89692fc3ca6d2d0ce6bb48548762ea0f1897ba444286f5c7f3759c7af651
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Fri, 04 Dec 2026 04:10:06 GMT
USER gradle
# Fri, 04 Dec 2026 04:10:07 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=94da89692fc3ca6d2d0ce6bb48548762ea0f1897ba444286f5c7f3759c7af651
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Fri, 04 Dec 2026 04:10:07 GMT
USER root
```

-	Layers:
	-	`sha256:822ea94a1a4f8a1a48caf91a2da6d87f7457d193a4f56545151ba62156b81bf0`  
		Last Modified: Fri, 27 Nov 2026 19:41:55 GMT  
		Size: 53.4 MB (53449369 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ed077e3695bb23085f706ac05af5a9f8c4f88bec8904ecefca9ebd37ed3d28c9`  
		Last Modified: Fri, 04 Dec 2026 03:09:29 GMT  
		Size: 118.0 MB (118014786 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aa6654f05b8c8c571003b24c9526f4473b13557eae203e6028a45cec5bd0f24e`  
		Last Modified: Fri, 04 Dec 2026 04:10:40 GMT  
		Size: 95.4 MB (95387194 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:08ed76f65a6d216f2fcfe1d1faf7f8b8e326d07624af3858b65986f2d3b5d959`  
		Last Modified: Fri, 04 Dec 2026 04:10:36 GMT  
		Size: 1.6 KB (1643 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:98efeca7eb1ce40598fd53fc0a540e4afe2b6faf97072793153ccb24601223ec`  
		Last Modified: Fri, 04 Dec 2026 04:10:41 GMT  
		Size: 139.5 MB (139499308 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4e5219bf3f28a85dd5562b3d5cef63ea63d5f8f9ffb57662c1e218edd2a4ba15`  
		Last Modified: Fri, 04 Dec 2026 04:10:37 GMT  
		Size: 59.5 KB (59530 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:8-jdk8-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:a88bb2ac2453f7a165c6482ae65baeb85fd0204e28e8af7f590c9687b28cea48
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **13.0 MB (13032203 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d6f42182707136eccb7858a7cb8a89df0365adb11b3c2e7b1873b45c3bc6445e`

```dockerfile
```

-	Layers:
	-	`sha256:7639bbfec902c9d1cbc3e944af015b3cd9930df53052ab38e692de854c396397`  
		Last Modified: Fri, 04 Dec 2026 04:10:37 GMT  
		Size: 13.0 MB (13010352 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:08d71d5d1c95eb8a9b7c8c8e388939dc5d729550ffcd01af129f00abe6bfdfa1`  
		Last Modified: Fri, 04 Dec 2026 04:10:37 GMT  
		Size: 21.9 KB (21851 bytes)  
		MIME: application/vnd.in-toto+json
