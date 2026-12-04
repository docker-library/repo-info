## `gradle:8-jdk11-corretto-al2023`

```console
$ docker pull gradle@sha256:df65e35a832c14a2b093860979a2af1037cf862192544db8d92d9f61846407ba
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `gradle:8-jdk11-corretto-al2023` - linux; amd64

```console
$ docker pull gradle@sha256:15ff233b992aaf71fba7f739c6fc41e5fde6b2734598b28659c4ae65845b8b50
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **443.7 MB (443656763 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:4640afc100653547ddbe2c5f9c3e4d25852e61a70508a539a4aef4fdf67d5adc`
-	Default Command: `["gradle"]`

```dockerfile
# Fri, 04 Dec 2026 02:08:38 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 02:08:38 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:09:53 GMT
ARG version=11.0.33.1.1-1
# Fri, 04 Dec 2026 03:09:53 GMT
ARG resource_version=11.0.33.1.1
# Fri, 04 Dec 2026 03:09:53 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-devel-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-jmods-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-11-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 03:09:53 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 03:09:53 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
# Fri, 04 Dec 2026 04:10:21 GMT
CMD ["gradle"]
# Fri, 04 Dec 2026 04:10:21 GMT
ENV GRADLE_HOME=/opt/gradle
# Fri, 04 Dec 2026 04:10:21 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Fri, 04 Dec 2026 04:10:21 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Fri, 04 Dec 2026 04:10:21 GMT
VOLUME [/home/gradle/.gradle]
# Fri, 04 Dec 2026 04:10:21 GMT
WORKDIR /home/gradle
# Fri, 04 Dec 2026 04:10:21 GMT
ENV GRADLE_VERSION=8.14.8
# Fri, 04 Dec 2026 04:10:21 GMT
ARG GRADLE_DOWNLOAD_SHA256=94da89692fc3ca6d2d0ce6bb48548762ea0f1897ba444286f5c7f3759c7af651
# Fri, 04 Dec 2026 04:10:24 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=94da89692fc3ca6d2d0ce6bb48548762ea0f1897ba444286f5c7f3759c7af651
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Fri, 04 Dec 2026 04:10:24 GMT
USER gradle
# Fri, 04 Dec 2026 04:10:25 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=94da89692fc3ca6d2d0ce6bb48548762ea0f1897ba444286f5c7f3759c7af651
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Fri, 04 Dec 2026 04:10:25 GMT
USER root
```

-	Layers:
	-	`sha256:4068529981df3ea9826c7e385c8246b6636bb132fd718e4981c48b3280ccd6ea`  
		Last Modified: Fri, 27 Nov 2026 19:41:43 GMT  
		Size: 54.6 MB (54565834 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1a12bc8f6308add674e5c5110520bbde9ddc837524a159fec1a4db04c6f39157`  
		Last Modified: Fri, 04 Dec 2026 03:10:15 GMT  
		Size: 153.5 MB (153542891 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ee660c6b2e26b7568d59fd52aacca23a408bd7aec3b26e1d891c385ee7e1c966`  
		Last Modified: Fri, 04 Dec 2026 04:11:00 GMT  
		Size: 96.0 MB (95992143 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fc7bb3f14ed58f8e2b4b334157a911d0e3e28c7ee26186fdbc8726c1dee1c3e8`  
		Last Modified: Fri, 04 Dec 2026 04:10:56 GMT  
		Size: 1.6 KB (1643 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5e05d1492f9cf958e61699ab9c6f44e40adb72e763f96316c0c77a5cde365be3`  
		Last Modified: Fri, 04 Dec 2026 04:11:00 GMT  
		Size: 139.5 MB (139499314 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b3bc9a8f67ac594b77a0d96e7e9e1295ce0077f8c096cd7a5ead0090535492ff`  
		Last Modified: Fri, 04 Dec 2026 04:10:56 GMT  
		Size: 54.9 KB (54906 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:8-jdk11-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:2f83c388f2394cadcf4eb2b2e1e32640420dbe200a9e6fc4a0df6e65e2fea7e6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **12.7 MB (12679966 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:41d6f8fa6035993e9be61afde04582bd2ae7cd34a911985e0b8a6b9011cfd12f`

```dockerfile
```

-	Layers:
	-	`sha256:68be8a4e1dd8e8d9fcd045fb43d6ebea76c963da265b624f60e851b34b97242d`  
		Last Modified: Fri, 04 Dec 2026 04:10:56 GMT  
		Size: 12.7 MB (12658301 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:48537dbdcce8a672aec3477eaf43f1b4b585085ccc4ef12d2b385f164c0a1792`  
		Last Modified: Fri, 04 Dec 2026 04:10:56 GMT  
		Size: 21.7 KB (21665 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:8-jdk11-corretto-al2023` - linux; arm64 variant v8

```console
$ docker pull gradle@sha256:3b8454fb79d0669c32976299e60bd1a28d380300fb6f1413cedb1e744d0c6147
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **440.5 MB (440532276 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0d5854e77db5d58e50b0964f113d7a667bf6204810604de09ef4ffeaa14ba254`
-	Default Command: `["gradle"]`

```dockerfile
# Fri, 04 Dec 2026 02:08:12 GMT
COPY /rootfs/ / # buildkit
# Fri, 04 Dec 2026 02:08:12 GMT
CMD ["/bin/bash"]
# Fri, 04 Dec 2026 03:09:54 GMT
ARG version=11.0.33.1.1-1
# Fri, 04 Dec 2026 03:09:54 GMT
ARG resource_version=11.0.33.1.1
# Fri, 04 Dec 2026 03:09:54 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-devel-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-jmods-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-11-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Fri, 04 Dec 2026 03:09:54 GMT
ENV LANG=C.UTF-8
# Fri, 04 Dec 2026 03:09:54 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
# Fri, 04 Dec 2026 04:10:04 GMT
CMD ["gradle"]
# Fri, 04 Dec 2026 04:10:04 GMT
ENV GRADLE_HOME=/opt/gradle
# Fri, 04 Dec 2026 04:10:04 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Fri, 04 Dec 2026 04:10:04 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Fri, 04 Dec 2026 04:10:04 GMT
VOLUME [/home/gradle/.gradle]
# Fri, 04 Dec 2026 04:10:04 GMT
WORKDIR /home/gradle
# Fri, 04 Dec 2026 04:10:04 GMT
ENV GRADLE_VERSION=8.14.8
# Fri, 04 Dec 2026 04:10:04 GMT
ARG GRADLE_DOWNLOAD_SHA256=94da89692fc3ca6d2d0ce6bb48548762ea0f1897ba444286f5c7f3759c7af651
# Fri, 04 Dec 2026 04:10:08 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=94da89692fc3ca6d2d0ce6bb48548762ea0f1897ba444286f5c7f3759c7af651
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Fri, 04 Dec 2026 04:10:08 GMT
USER gradle
# Fri, 04 Dec 2026 04:10:09 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=94da89692fc3ca6d2d0ce6bb48548762ea0f1897ba444286f5c7f3759c7af651
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Fri, 04 Dec 2026 04:10:09 GMT
USER root
```

-	Layers:
	-	`sha256:822ea94a1a4f8a1a48caf91a2da6d87f7457d193a4f56545151ba62156b81bf0`  
		Last Modified: Fri, 27 Nov 2026 19:41:55 GMT  
		Size: 53.4 MB (53449369 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7871a7e8f9af6d2b828c83b3e0c093286ba237f9b4e954efa468576f33a387d3`  
		Last Modified: Fri, 04 Dec 2026 03:10:15 GMT  
		Size: 152.1 MB (152132229 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1289504ccd77474af2b0acbacc12e7e148bdacb2c35999683f21ec6b8fd76b34`  
		Last Modified: Fri, 04 Dec 2026 04:10:42 GMT  
		Size: 95.4 MB (95390137 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0c536938bae71f22c16f45f1da4ae0fb62401d1e163024e71699f0b0813365e7`  
		Last Modified: Fri, 04 Dec 2026 04:10:38 GMT  
		Size: 1.6 KB (1644 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:50f141fdc488327c7713e9274dd578d3f8ad7fff935d73c3986f5806f4b1c762`  
		Last Modified: Fri, 04 Dec 2026 04:10:43 GMT  
		Size: 139.5 MB (139499309 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2db1c1bfa507f6ddc35fffcac51c771f6ce5afd571f4152e0b2531b9b563903f`  
		Last Modified: Fri, 04 Dec 2026 04:10:39 GMT  
		Size: 59.6 KB (59556 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:8-jdk11-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:84aca9909449555bff07bb1ff1c5371471696925ee855b59fa91a48849c0941b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **12.7 MB (12680006 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a9a6ed85a6874de79f33aa1953316a46f3946a7a8bbbaf5e34e84b6dfd478d3f`

```dockerfile
```

-	Layers:
	-	`sha256:f824a656bb4c82197669e256aa3d5ebc14288e2dc6c4abc0c62b4155a051140b`  
		Last Modified: Fri, 04 Dec 2026 04:10:39 GMT  
		Size: 12.7 MB (12658144 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7432f30c5876784e6240ec5c3b5a7ddd92c7c1fb15a0b1de307a0c5ef6247c15`  
		Last Modified: Fri, 04 Dec 2026 04:10:38 GMT  
		Size: 21.9 KB (21862 bytes)  
		MIME: application/vnd.in-toto+json
