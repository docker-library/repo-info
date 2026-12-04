## `gradle:9-jdk25-corretto-al2023`

```console
$ docker pull gradle@sha256:8f879ee19c2dd5152fe3d96915ddc7c5afa7100e4baecfe7637322aa7100fa37
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `gradle:9-jdk25-corretto-al2023` - linux; amd64

```console
$ docker pull gradle@sha256:ceab678264207cb5ea7f8b40ee3961d96e77ca1545c5d5e35844f7694db6e949
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **475.1 MB (475103336 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:28bb672741689694d90af35868432230e6217703beb3f95ae0854c17daad773f`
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
# Fri, 04 Dec 2026 04:08:59 GMT
CMD ["gradle"]
# Fri, 04 Dec 2026 04:08:59 GMT
ENV GRADLE_HOME=/opt/gradle
# Fri, 04 Dec 2026 04:08:59 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Fri, 04 Dec 2026 04:09:00 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Fri, 04 Dec 2026 04:09:00 GMT
VOLUME [/home/gradle/.gradle]
# Fri, 04 Dec 2026 04:09:00 GMT
WORKDIR /home/gradle
# Fri, 04 Dec 2026 04:09:00 GMT
ENV GRADLE_VERSION=9.9.3
# Fri, 04 Dec 2026 04:09:00 GMT
ARG GRADLE_DOWNLOAD_SHA256=4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
# Fri, 04 Dec 2026 04:09:03 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Fri, 04 Dec 2026 04:09:03 GMT
USER gradle
# Fri, 04 Dec 2026 04:09:03 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Fri, 04 Dec 2026 04:09:03 GMT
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
	-	`sha256:884fd427652621a581a32072411e01f941b0776bf8a01deb0c49077735995542`  
		Last Modified: Fri, 04 Dec 2026 04:09:33 GMT  
		Size: 96.0 MB (95991664 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:45e54b81f0086e9b1d030231dd022694c2fe87e6dfe40c584588802925ca32fd`  
		Last Modified: Fri, 04 Dec 2026 04:09:29 GMT  
		Size: 1.6 KB (1643 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:caa39a6ae9352f748909fdc776b5ff019a45909afdba222fb41098a1b6ea2c78`  
		Last Modified: Fri, 04 Dec 2026 04:09:34 GMT  
		Size: 134.9 MB (134870636 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:45cddf5b9435a5c30647e7804144cccad41f6b0a13bac9d36808673c80585bab`  
		Last Modified: Fri, 04 Dec 2026 04:09:30 GMT  
		Size: 25.6 KB (25611 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk25-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:3930caf91c76061e3daac885a76de97c9229aa4de3b3cade42f9682c6ea8ccf9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **12.7 MB (12705877 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:487e8f8149ee3c9a8bc3dd97d8fdff841e14a3a1254b2090ccc4d18924957c00`

```dockerfile
```

-	Layers:
	-	`sha256:c0f3c3039a731829da84cfbb6e2d9808ddf3ceca96893c4afad086f35e93fdb4`  
		Last Modified: Fri, 04 Dec 2026 04:09:30 GMT  
		Size: 12.7 MB (12683608 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:4ae1ade6dc7b9e521d1464c348bdff19dcd06a016e3736659979dc3b40b94231`  
		Last Modified: Fri, 04 Dec 2026 04:09:29 GMT  
		Size: 22.3 KB (22269 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:9-jdk25-corretto-al2023` - linux; arm64 variant v8

```console
$ docker pull gradle@sha256:4e1141a928b6d1d180ebe4f47ce897b34b51ddb009e8bc6159111327b736dff5
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **471.3 MB (471279138 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a958a1cf092264cb7f25b55b9d88714928b2f58d604300f796dbc5b06a5d37b8`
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
# Fri, 04 Dec 2026 04:09:14 GMT
CMD ["gradle"]
# Fri, 04 Dec 2026 04:09:14 GMT
ENV GRADLE_HOME=/opt/gradle
# Fri, 04 Dec 2026 04:09:14 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Fri, 04 Dec 2026 04:09:15 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Fri, 04 Dec 2026 04:09:15 GMT
VOLUME [/home/gradle/.gradle]
# Fri, 04 Dec 2026 04:09:15 GMT
WORKDIR /home/gradle
# Fri, 04 Dec 2026 04:09:15 GMT
ENV GRADLE_VERSION=9.9.3
# Fri, 04 Dec 2026 04:09:15 GMT
ARG GRADLE_DOWNLOAD_SHA256=4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
# Fri, 04 Dec 2026 04:09:18 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Fri, 04 Dec 2026 04:09:18 GMT
USER gradle
# Fri, 04 Dec 2026 04:09:18 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=4f2135b741f272acc88c168a52202a0a63fceee0cd61ee753da79694cd2b1e4b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Fri, 04 Dec 2026 04:09:18 GMT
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
	-	`sha256:055f76d9aa69de56b39faf7c108044d7c510861bee1d4f5b241d39fc1c6c7172`  
		Last Modified: Fri, 04 Dec 2026 04:09:53 GMT  
		Size: 95.4 MB (95392952 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:81db3af3dc1a03a69887743cf2c1a9ab4f10a85a2b6bba0f588ac33db3411628`  
		Last Modified: Fri, 04 Dec 2026 04:09:49 GMT  
		Size: 1.6 KB (1650 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ac711083ff9c62e77849591935617052e168243480574ad71ba40b1daec076b4`  
		Last Modified: Fri, 04 Dec 2026 04:09:53 GMT  
		Size: 134.9 MB (134870625 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a0c3ab569ce4e562c161a73391b6769a1f3c8f62e90341beddf3218ef9363fae`  
		Last Modified: Fri, 04 Dec 2026 04:09:49 GMT  
		Size: 29.3 KB (29337 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk25-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:21f24e74f91a06e8988a7fe09939e8c2abfecdb70220de360882dbaab5da1350
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **12.7 MB (12705136 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0dc8f290ba725980abe1a44c468d14ff3e14c3537b650741048219c983eabede`

```dockerfile
```

-	Layers:
	-	`sha256:eb2431cc76280c8c95655ee9fa10d43a938c85e82ed62bb9048cb15a0a04839f`  
		Last Modified: Fri, 04 Dec 2026 04:09:49 GMT  
		Size: 12.7 MB (12682646 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:6dc87e0c33b1b9785b0207b90e4e063f456bc5d4e450e0c57e05919dba659749`  
		Last Modified: Fri, 04 Dec 2026 04:09:48 GMT  
		Size: 22.5 KB (22490 bytes)  
		MIME: application/vnd.in-toto+json
