## `gradle:8-jdk11-corretto-al2023`

```console
$ docker pull gradle@sha256:ee97151fdab787565be1c50c65029c68b481aa25a5acdd20bd9f6b2a87be4e08
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `gradle:8-jdk11-corretto-al2023` - linux; amd64

```console
$ docker pull gradle@sha256:cd4b35cf91e71c0828883caee667863ce670d0bfd93670f143e6d57bfc153fa2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **441.3 MB (441303849 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:67473d41fc573722e2a7369f8e9d4f778886281fb49f1573346738f955ba097b`
-	Default Command: `["gradle"]`

```dockerfile
# Wed, 09 Dec 2026 21:49:10 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:49:10 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:10:34 GMT
ARG version=11.0.33.1.1-1
# Wed, 09 Dec 2026 22:10:34 GMT
ARG resource_version=11.0.33.1.1
# Wed, 09 Dec 2026 22:10:34 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-devel-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-jmods-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-11-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 09 Dec 2026 22:10:34 GMT
ENV LANG=C.UTF-8
# Wed, 09 Dec 2026 22:10:34 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
# Thu, 10 Dec 2026 19:27:28 GMT
CMD ["gradle"]
# Thu, 10 Dec 2026 19:27:28 GMT
ENV GRADLE_HOME=/opt/gradle
# Thu, 10 Dec 2026 19:27:28 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Thu, 10 Dec 2026 19:27:29 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Thu, 10 Dec 2026 19:27:29 GMT
VOLUME [/home/gradle/.gradle]
# Thu, 10 Dec 2026 19:27:29 GMT
WORKDIR /home/gradle
# Thu, 10 Dec 2026 19:27:29 GMT
ENV GRADLE_VERSION=8.14.9
# Thu, 10 Dec 2026 19:27:29 GMT
ARG GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
# Thu, 10 Dec 2026 19:27:31 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Thu, 10 Dec 2026 19:27:31 GMT
USER gradle
# Thu, 10 Dec 2026 19:27:32 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Thu, 10 Dec 2026 19:27:32 GMT
USER root
```

-	Layers:
	-	`sha256:57f8bed354f2936764c797b7478e9f981879024efef7ee5e052329f88cfec4f1`  
		Last Modified: Fri, 04 Dec 2026 19:14:29 GMT  
		Size: 54.6 MB (54623544 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e9c0f00a25e404fb3157c18af2dccaf50886fe19bbeb60dd0b9dff41305ffead`  
		Last Modified: Wed, 09 Dec 2026 22:10:56 GMT  
		Size: 153.5 MB (153539680 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3d215944a90b4bef27759b93a704b0ea34b12d2bf4b0fe4846e446c1eef150b3`  
		Last Modified: Thu, 10 Dec 2026 19:28:03 GMT  
		Size: 96.2 MB (96171314 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5d90365d7fde982414cd8f16ea4fde586e8a44f1bcb10726e20eb92d5f3dc0d9`  
		Last Modified: Thu, 10 Dec 2026 19:27:59 GMT  
		Size: 1.6 KB (1647 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ca9b5be0e024b1b604e7b9813ed51b1a910b7e78ecc60ee958546eaa0d16392e`  
		Last Modified: Thu, 10 Dec 2026 19:28:04 GMT  
		Size: 136.9 MB (136912730 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:02a1e2af45c955b663690f735ce37fda543491ac8a9bf897c5ab30b3346a1b8b`  
		Last Modified: Thu, 10 Dec 2026 19:27:59 GMT  
		Size: 54.9 KB (54902 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:8-jdk11-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:a52542f1038afe705def8874ecf42d8858ebcb87e948ae309de9424ecc5453ac
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **12.7 MB (12711612 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:64fe7d0078fd40ce1be1ad27c84ba3262eae526c3f1d255439352db697808232`

```dockerfile
```

-	Layers:
	-	`sha256:bc876f31d2e47dcdfe7cd696366af84ec819126d8725a3dcaf8ef4d6b55c23b0`  
		Last Modified: Thu, 10 Dec 2026 19:28:00 GMT  
		Size: 12.7 MB (12689947 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7b2e616c07264f38ad400be455f99874af27369071ee4ba7adb7347c4f272e11`  
		Last Modified: Thu, 10 Dec 2026 19:27:59 GMT  
		Size: 21.7 KB (21665 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:8-jdk11-corretto-al2023` - linux; arm64 variant v8

```console
$ docker pull gradle@sha256:c788ef6676bc291ee04d88afc11d2df709f88c91917bed3ee177f0942e653315
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **438.1 MB (438149171 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:43eea903a332f5e1f43bc245fe77a192208bfba2b2de6dc442e1ad3b53e40a02`
-	Default Command: `["gradle"]`

```dockerfile
# Wed, 09 Dec 2026 21:49:13 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:49:13 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:09:44 GMT
ARG version=11.0.33.1.1-1
# Wed, 09 Dec 2026 22:09:44 GMT
ARG resource_version=11.0.33.1.1
# Wed, 09 Dec 2026 22:09:44 GMT
# ARGS: version=11.0.33.1.1-1 resource_version=11.0.33.1.1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-11-amazon-corretto-headless-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-devel-$version.amzn2023.${ARCH}.rpm" "java-11-amazon-corretto-jmods-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-11-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 09 Dec 2026 22:09:44 GMT
ENV LANG=C.UTF-8
# Wed, 09 Dec 2026 22:09:44 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-11-amazon-corretto
# Thu, 10 Dec 2026 20:17:15 GMT
CMD ["gradle"]
# Thu, 10 Dec 2026 20:17:15 GMT
ENV GRADLE_HOME=/opt/gradle
# Thu, 10 Dec 2026 20:17:15 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Thu, 10 Dec 2026 20:17:16 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Thu, 10 Dec 2026 20:17:16 GMT
VOLUME [/home/gradle/.gradle]
# Thu, 10 Dec 2026 20:17:16 GMT
WORKDIR /home/gradle
# Thu, 10 Dec 2026 20:17:16 GMT
ENV GRADLE_VERSION=8.14.9
# Thu, 10 Dec 2026 20:17:16 GMT
ARG GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
# Thu, 10 Dec 2026 20:17:19 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Thu, 10 Dec 2026 20:17:19 GMT
USER gradle
# Thu, 10 Dec 2026 20:17:19 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Thu, 10 Dec 2026 20:17:19 GMT
USER root
```

-	Layers:
	-	`sha256:66ee6c7084f7a1fffd00f894334923e5e40214a277ce170fb875b73af8e17ee3`  
		Last Modified: Fri, 04 Dec 2026 19:42:15 GMT  
		Size: 53.5 MB (53486287 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:837afd5083c5394b6e4c8f1890268b110955b80e4d06473caceb2650852dd056`  
		Last Modified: Wed, 09 Dec 2026 22:10:06 GMT  
		Size: 152.1 MB (152133071 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ec7f09e6aca8d14b1be951e9be7c7627c020fbf3b0fe6cf3c13a030d62ac4a3f`  
		Last Modified: Thu, 10 Dec 2026 20:17:53 GMT  
		Size: 95.6 MB (95555879 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:da649315eb836e82ce1f09a1ee8d6bdd75330d97d0869e42611ff395e03d9005`  
		Last Modified: Thu, 10 Dec 2026 20:17:49 GMT  
		Size: 1.6 KB (1647 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e7a345d274cdddf5e49557d8fa3afdc268e14a6901bedfcefc6b2c013a206041`  
		Last Modified: Thu, 10 Dec 2026 20:17:54 GMT  
		Size: 136.9 MB (136912730 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:787721b8ac8d5e167e503ae8d3a4d8fb776d33d882a1817bd683302929fd008e`  
		Last Modified: Thu, 10 Dec 2026 20:17:49 GMT  
		Size: 59.5 KB (59525 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:8-jdk11-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:69dcf459e766a2aa57d2d9a0679afd8748352da8c3e656de5c6db727fe339bd7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **12.7 MB (12711652 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ba208248c25cdf387c6adf8d6049d30bd448c6e21ab947cd8aba8c915808f95d`

```dockerfile
```

-	Layers:
	-	`sha256:6b43f78ca8111c1536d9d56c32b5882db53476ddb0e245ddb85b83398ad5834a`  
		Last Modified: Thu, 10 Dec 2026 20:17:50 GMT  
		Size: 12.7 MB (12689790 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7ae42f352b31104d022cc95513c5ca6324aa10017035bd4bd8670d90869431fa`  
		Last Modified: Thu, 10 Dec 2026 20:17:49 GMT  
		Size: 21.9 KB (21862 bytes)  
		MIME: application/vnd.in-toto+json
