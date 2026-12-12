## `gradle:8-jdk21-corretto-al2023`

```console
$ docker pull gradle@sha256:ed1e5d3faf65bf0e278cc4c0e7e0140d51a6b143dbfb0a0fb7eb13751072e35a
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `gradle:8-jdk21-corretto-al2023` - linux; amd64

```console
$ docker pull gradle@sha256:29c209471aed0f6f9b4152d1e69def0bc20cec6da2931074bcf86ce78a921610
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **458.5 MB (458505637 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:e6a2f3110f5befdc82c9174178296b43b74628a67f781a2b9e5825b1f7d6627a`
-	Default Command: `["gradle"]`

```dockerfile
# Fri, 11 Dec 2026 23:58:59 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:58:59 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:10:28 GMT
ARG version=21.0.13.1.2-1
# Sat, 12 Dec 2026 00:10:28 GMT
ARG resource_version=21.0.13.1.2
# Sat, 12 Dec 2026 00:10:28 GMT
ARG package_version=1
# Sat, 12 Dec 2026 00:10:28 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 12 Dec 2026 00:10:28 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:10:28 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
# Sat, 12 Dec 2026 00:19:13 GMT
CMD ["gradle"]
# Sat, 12 Dec 2026 00:19:13 GMT
ENV GRADLE_HOME=/opt/gradle
# Sat, 12 Dec 2026 00:19:13 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Sat, 12 Dec 2026 00:19:13 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Sat, 12 Dec 2026 00:19:13 GMT
VOLUME [/home/gradle/.gradle]
# Sat, 12 Dec 2026 00:19:13 GMT
WORKDIR /home/gradle
# Sat, 12 Dec 2026 00:19:13 GMT
ENV GRADLE_VERSION=8.14.9
# Sat, 12 Dec 2026 00:19:13 GMT
ARG GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
# Sat, 12 Dec 2026 00:19:17 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Sat, 12 Dec 2026 00:19:17 GMT
USER gradle
# Sat, 12 Dec 2026 00:19:18 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Sat, 12 Dec 2026 00:19:18 GMT
USER root
```

-	Layers:
	-	`sha256:a7caf38424348cf245e3eb239b4cd9aa80cb046ecc56de494cc9790864795cfe`  
		Last Modified: Thu, 10 Dec 2026 00:07:06 GMT  
		Size: 54.6 MB (54623891 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2e573f6e7e9a981948e19c58c4e5c2f44fc0af6c916390cc22ccdc9603c09d6b`  
		Last Modified: Sat, 12 Dec 2026 00:10:51 GMT  
		Size: 170.7 MB (170740696 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6011fb93418cdd88cff6cfe7a0d1953dc0fb816cb63d8e60034db3d0a06afb34`  
		Last Modified: Sat, 12 Dec 2026 00:20:17 GMT  
		Size: 96.2 MB (96171735 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:37b02133e4710e4e6254a7807f50fda6e55c6cd259363ea3935109f2cc054e63`  
		Last Modified: Sat, 12 Dec 2026 00:19:48 GMT  
		Size: 1.6 KB (1647 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e37f3f20829b8c0f21942cdc50a6d42153a2a831992fb5ad55639dfa1791e2ba`  
		Last Modified: Sat, 12 Dec 2026 00:20:19 GMT  
		Size: 136.9 MB (136912730 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f15c8fbb3284e52e736cfb0216ea1ad364bc08f775114144930558595d40f659`  
		Last Modified: Sat, 12 Dec 2026 00:19:48 GMT  
		Size: 54.9 KB (54906 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:8-jdk21-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:76b3d5f7d171803ad4bad66fa3e72cd389e583b008292651bbad42944524ab42
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **12.7 MB (12688063 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:f7531fd56847cbecbf7a271e6f9fe6750bb63c69d299cbc9c1cb70113c449059`

```dockerfile
```

-	Layers:
	-	`sha256:86010718261e0a8fcb857fc9c463d590aa4ea240924ce4d1749c427b58313749`  
		Last Modified: Sat, 12 Dec 2026 00:19:49 GMT  
		Size: 12.7 MB (12667040 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2b0a926d0ec4ed56e3246fe1151bb632e2a38d321b36c05e0754735256d3839d`  
		Last Modified: Sat, 12 Dec 2026 00:19:48 GMT  
		Size: 21.0 KB (21023 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:8-jdk21-corretto-al2023` - linux; arm64 variant v8

```console
$ docker pull gradle@sha256:75952364901c3bc24c0bb55983a7db6274f06a5a05aef5ef0e664c6d2c346e3c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **455.0 MB (455049774 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:10f8f8503a58f9c1bd8ff7e97279b3a38b0920aaf1311dab3bf40fd16884d725`
-	Default Command: `["gradle"]`

```dockerfile
# Fri, 11 Dec 2026 23:59:51 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:59:51 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:11:26 GMT
ARG version=21.0.13.1.2-1
# Sat, 12 Dec 2026 00:11:26 GMT
ARG resource_version=21.0.13.1.2
# Sat, 12 Dec 2026 00:11:26 GMT
ARG package_version=1
# Sat, 12 Dec 2026 00:11:26 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 12 Dec 2026 00:11:26 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:11:26 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
# Sat, 12 Dec 2026 00:20:03 GMT
CMD ["gradle"]
# Sat, 12 Dec 2026 00:20:03 GMT
ENV GRADLE_HOME=/opt/gradle
# Sat, 12 Dec 2026 00:20:03 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Sat, 12 Dec 2026 00:20:03 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Sat, 12 Dec 2026 00:20:03 GMT
VOLUME [/home/gradle/.gradle]
# Sat, 12 Dec 2026 00:20:03 GMT
WORKDIR /home/gradle
# Sat, 12 Dec 2026 00:20:03 GMT
ENV GRADLE_VERSION=8.14.9
# Sat, 12 Dec 2026 00:20:03 GMT
ARG GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
# Sat, 12 Dec 2026 00:20:06 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Sat, 12 Dec 2026 00:20:06 GMT
USER gradle
# Sat, 12 Dec 2026 00:20:07 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Sat, 12 Dec 2026 00:20:07 GMT
USER root
```

-	Layers:
	-	`sha256:00016ca5cecd76d13bbe45e08bca94fa0a7be70b29a34441c17287d12f60e84a`  
		Last Modified: Thu, 10 Dec 2026 01:06:54 GMT  
		Size: 53.5 MB (53487794 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e64d90be2ba9dcf05530142a57dc02a22e7d3715209d241a69b2a4c78c56372e`  
		Last Modified: Sat, 12 Dec 2026 00:11:49 GMT  
		Size: 169.0 MB (169032928 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1fb93d91334d38d9579617904d442a79ee0f4d64df14bf5a4ef30c05de0e645d`  
		Last Modified: Sat, 12 Dec 2026 00:20:41 GMT  
		Size: 95.6 MB (95555112 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:458d299fc7aaf83146a7ccf6f316888c58b6454c0929c6573b3afa95f6c11f8e`  
		Last Modified: Sat, 12 Dec 2026 00:20:37 GMT  
		Size: 1.6 KB (1646 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1f8a8f78bf89444765b2faa60d41eee40c80dfba12bdf09155ad3851b043f78b`  
		Last Modified: Sat, 12 Dec 2026 00:20:41 GMT  
		Size: 136.9 MB (136912730 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a0ba2a54b14d71b05a52338f478af24fa91586bb30d6bf7504f59633b92c6394`  
		Last Modified: Sat, 12 Dec 2026 00:20:37 GMT  
		Size: 59.5 KB (59532 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:8-jdk21-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:d408fe566757486fd4c72a94e80d46492dac36c632e811f76b98fea20270e9b3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **12.7 MB (12687215 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:989a1a128a4e704c619a08869794fdf824580509c32699c100dfa0607361d978`

```dockerfile
```

-	Layers:
	-	`sha256:e9d86e30029e6d92bf003a84bde82642dad5094a407e634fe5c2740f8ff8653e`  
		Last Modified: Sat, 12 Dec 2026 00:20:37 GMT  
		Size: 12.7 MB (12666019 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:07c5754855487e6d37c7ebe9c908aac68c76c2b0cbbbd0031834f13391770304`  
		Last Modified: Sat, 12 Dec 2026 00:20:37 GMT  
		Size: 21.2 KB (21196 bytes)  
		MIME: application/vnd.in-toto+json
