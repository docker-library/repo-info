## `gradle:8-jdk21-corretto-al2023`

```console
$ docker pull gradle@sha256:38a515ac7ca21185760cb060e61cb5455df7dc8fd319967733560b2fd31703d3
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `gradle:8-jdk21-corretto-al2023` - linux; amd64

```console
$ docker pull gradle@sha256:a44c684003c7624a3bfe775fcbebb6197d2aa117c27b434064ed638abd571a30
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **458.5 MB (458504766 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:1091b666356200d4a566011605f111c0d2c2d087451f8e1e12baa301ac62b295`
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
# Thu, 10 Dec 2026 19:26:06 GMT
CMD ["gradle"]
# Thu, 10 Dec 2026 19:26:06 GMT
ENV GRADLE_HOME=/opt/gradle
# Thu, 10 Dec 2026 19:26:06 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Thu, 10 Dec 2026 19:26:06 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Thu, 10 Dec 2026 19:26:06 GMT
VOLUME [/home/gradle/.gradle]
# Thu, 10 Dec 2026 19:26:06 GMT
WORKDIR /home/gradle
# Thu, 10 Dec 2026 19:26:06 GMT
ENV GRADLE_VERSION=8.14.9
# Thu, 10 Dec 2026 19:26:06 GMT
ARG GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
# Thu, 10 Dec 2026 19:26:09 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Thu, 10 Dec 2026 19:26:09 GMT
USER gradle
# Thu, 10 Dec 2026 19:26:10 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Thu, 10 Dec 2026 19:26:10 GMT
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
	-	`sha256:c9ebb9569a181eb421d84c092e3451f8418f43c5acf49ffa7396df1f7fa1a42b`  
		Last Modified: Thu, 10 Dec 2026 19:26:40 GMT  
		Size: 96.2 MB (96171165 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:83220233df09ed635b67d2853c01db9614fa25e5ffe830b82f33ae6683e82006`  
		Last Modified: Thu, 10 Dec 2026 19:26:36 GMT  
		Size: 1.6 KB (1645 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:da8a7a7fbebbfd6658490f54888ba7a23c003bb3f43ec75e9d846c5b6511e870`  
		Last Modified: Thu, 10 Dec 2026 19:26:41 GMT  
		Size: 136.9 MB (136912730 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5a25a2db0621eed9bb7918a1cc482eafcc7e7f3b7ea9010bc610123f76270189`  
		Last Modified: Thu, 10 Dec 2026 19:26:37 GMT  
		Size: 54.9 KB (54912 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:8-jdk21-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:f91f87479ca47d2ec53419ca3a94a38ad92390e67652cda11525e28983f72d73
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **12.7 MB (12688063 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:7e0c0bedc1215bdab8ffc0cd92a36b29684d1334b4028cba586ba09029f3daab`

```dockerfile
```

-	Layers:
	-	`sha256:4ec99146c24f96d07a16fb63b78d2872cf1881c2c14716b340c66f201b74091d`  
		Last Modified: Thu, 10 Dec 2026 19:26:37 GMT  
		Size: 12.7 MB (12667040 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0a80da756be86a6967922ce9b8d769b41c351bd8518644196c2cdc5d244d3776`  
		Last Modified: Thu, 10 Dec 2026 19:26:36 GMT  
		Size: 21.0 KB (21023 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:8-jdk21-corretto-al2023` - linux; arm64 variant v8

```console
$ docker pull gradle@sha256:69e244ac44bd11f5a4c92174fcb9f8ab3a624cd7f85f9de797a19ec095cadf30
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **455.0 MB (455047549 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:292a404dae58b20bf639c4c88f293529265c2772b90c1e97c7b1fe84dd5cd305`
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
# Thu, 10 Dec 2026 20:15:54 GMT
CMD ["gradle"]
# Thu, 10 Dec 2026 20:15:54 GMT
ENV GRADLE_HOME=/opt/gradle
# Thu, 10 Dec 2026 20:15:54 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Thu, 10 Dec 2026 20:15:54 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Thu, 10 Dec 2026 20:15:54 GMT
VOLUME [/home/gradle/.gradle]
# Thu, 10 Dec 2026 20:15:54 GMT
WORKDIR /home/gradle
# Thu, 10 Dec 2026 20:15:54 GMT
ENV GRADLE_VERSION=8.14.9
# Thu, 10 Dec 2026 20:15:54 GMT
ARG GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
# Thu, 10 Dec 2026 20:15:57 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Thu, 10 Dec 2026 20:15:57 GMT
USER gradle
# Thu, 10 Dec 2026 20:15:58 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Thu, 10 Dec 2026 20:15:58 GMT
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
	-	`sha256:96810a34a782640604614308009e02e04d54b30cb9dee2a1f0dc23f115309c6c`  
		Last Modified: Thu, 10 Dec 2026 20:16:32 GMT  
		Size: 95.6 MB (95555569 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3b6f902fba71ad4176ff9205ad314ca87348e41f70f3a4a338f26f37d7024cb5`  
		Last Modified: Thu, 10 Dec 2026 20:16:28 GMT  
		Size: 1.6 KB (1643 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:706891fae52ddc434b02a8cbca6bc7dfcf7d1e67e501fa45cf19d7e05999c766`  
		Last Modified: Thu, 10 Dec 2026 20:16:32 GMT  
		Size: 136.9 MB (136912730 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8e40a93df7212666708251fe1acd9a79e436b057d1492917cd351df4e18bc572`  
		Last Modified: Thu, 10 Dec 2026 20:16:28 GMT  
		Size: 59.6 KB (59552 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:8-jdk21-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:921e810f1022e0dcbead1310f655ce80f2936981f397f513fdd3015b59eab89d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **12.7 MB (12687215 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d017fb80920a7708f568e17c599792ef672ed79c90e17477025b8413cb0eb71b`

```dockerfile
```

-	Layers:
	-	`sha256:20d4c8c837433abd10ec1b7748bff7e50aca3fa2894fce2768e41a94c7173638`  
		Last Modified: Thu, 10 Dec 2026 20:16:28 GMT  
		Size: 12.7 MB (12666019 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:93f7213a18c0ab4749c31f5f61b4bfce66fefda5c96a174ed5d8465891b541ef`  
		Last Modified: Thu, 10 Dec 2026 20:16:28 GMT  
		Size: 21.2 KB (21196 bytes)  
		MIME: application/vnd.in-toto+json
