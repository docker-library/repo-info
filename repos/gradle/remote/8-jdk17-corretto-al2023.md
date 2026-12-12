## `gradle:8-jdk17-corretto-al2023`

```console
$ docker pull gradle@sha256:14bc4321f5274f934a1bcfe62cff1f4da4329abeac12c5cc29e952212c193462
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `gradle:8-jdk17-corretto-al2023` - linux; amd64

```console
$ docker pull gradle@sha256:5e3edf41fa694c333aa453a52f27b99a5913cd63b00ae8063f5f536555f397f7
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **445.2 MB (445193363 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2edcbf5a31b708932f9b390017672af5212b138366c4ab6b4dfabd2c64e0ffd7`
-	Default Command: `["gradle"]`

```dockerfile
# Fri, 11 Dec 2026 23:58:59 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:58:59 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:09:44 GMT
ARG version=17.0.21.1.2-1
# Sat, 12 Dec 2026 00:09:44 GMT
ARG resource_version=17.0.21.1.2
# Sat, 12 Dec 2026 00:09:44 GMT
ARG package_version=1
# Sat, 12 Dec 2026 00:09:44 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 12 Dec 2026 00:09:44 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:09:44 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
# Sat, 12 Dec 2026 00:19:10 GMT
CMD ["gradle"]
# Sat, 12 Dec 2026 00:19:10 GMT
ENV GRADLE_HOME=/opt/gradle
# Sat, 12 Dec 2026 00:19:10 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Sat, 12 Dec 2026 00:19:10 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Sat, 12 Dec 2026 00:19:10 GMT
VOLUME [/home/gradle/.gradle]
# Sat, 12 Dec 2026 00:19:10 GMT
WORKDIR /home/gradle
# Sat, 12 Dec 2026 00:19:10 GMT
ENV GRADLE_VERSION=8.14.9
# Sat, 12 Dec 2026 00:19:10 GMT
ARG GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
# Sat, 12 Dec 2026 00:19:13 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Sat, 12 Dec 2026 00:19:13 GMT
USER gradle
# Sat, 12 Dec 2026 00:19:13 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Sat, 12 Dec 2026 00:19:13 GMT
USER root
```

-	Layers:
	-	`sha256:a7caf38424348cf245e3eb239b4cd9aa80cb046ecc56de494cc9790864795cfe`  
		Last Modified: Thu, 10 Dec 2026 00:07:06 GMT  
		Size: 54.6 MB (54623891 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:df1cc985549ff5e7a76f8c10760d2536c423a2cde091612c892ed3b18d6a3a99`  
		Last Modified: Sat, 12 Dec 2026 00:10:06 GMT  
		Size: 157.4 MB (157429002 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aa183fda2399bf8f045ba7ec1293db5d9737ec5c17326d13e8e8a73dca46e02b`  
		Last Modified: Sat, 12 Dec 2026 00:19:44 GMT  
		Size: 96.2 MB (96171178 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:781bf456803ace901be9f03dd4bb7cf416041e45251c89e2ff0f6b5833bffc37`  
		Last Modified: Sat, 12 Dec 2026 00:19:40 GMT  
		Size: 1.6 KB (1646 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e6ca06e114c7f80bcb8454cf226c506e539a2c1f5479a624519339e781fe7b06`  
		Last Modified: Sat, 12 Dec 2026 00:19:45 GMT  
		Size: 136.9 MB (136912715 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9fdca29e44a9257c5e2e3a63271589a1bf2896db7cd369d95048dda1b8b6147c`  
		Last Modified: Sat, 12 Dec 2026 00:19:40 GMT  
		Size: 54.9 KB (54899 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:8-jdk17-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:0f93164dc4283a7fbcbf757fd5b8ef4e97920f91c64edcdd55b407dc949d3482
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **12.7 MB (12685479 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:64cdbdc9afe3964dc59310169485230c694c9dce2fb8c6be6ff043cb096c470a`

```dockerfile
```

-	Layers:
	-	`sha256:c93714fff9b6a1b850256bdaf61c0c0e1381f550cee7ccb97763c58f577ee481`  
		Last Modified: Sat, 12 Dec 2026 00:19:40 GMT  
		Size: 12.7 MB (12664614 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2be6504012397cd563afee6278b987c00798a1735265aac16cc61f89789b6e4f`  
		Last Modified: Sat, 12 Dec 2026 00:19:39 GMT  
		Size: 20.9 KB (20865 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:8-jdk17-corretto-al2023` - linux; arm64 variant v8

```console
$ docker pull gradle@sha256:5ef718d1a8a167d93351c64aee6a17a9612096545031243e69c61e6f266b4791
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **442.3 MB (442308442 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:39b3bc03a946bde529da6658027961f2045fee2641a1413755fb642ea6a12911`
-	Default Command: `["gradle"]`

```dockerfile
# Fri, 11 Dec 2026 23:59:51 GMT
COPY /rootfs/ / # buildkit
# Fri, 11 Dec 2026 23:59:51 GMT
CMD ["/bin/bash"]
# Sat, 12 Dec 2026 00:10:35 GMT
ARG version=17.0.21.1.2-1
# Sat, 12 Dec 2026 00:10:35 GMT
ARG resource_version=17.0.21.1.2
# Sat, 12 Dec 2026 00:10:35 GMT
ARG package_version=1
# Sat, 12 Dec 2026 00:10:35 GMT
# ARGS: version=17.0.21.1.2-1 resource_version=17.0.21.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-17-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-17-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-17-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 12 Dec 2026 00:10:35 GMT
ENV LANG=C.UTF-8
# Sat, 12 Dec 2026 00:10:35 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-17-amazon-corretto
# Sat, 12 Dec 2026 00:20:01 GMT
CMD ["gradle"]
# Sat, 12 Dec 2026 00:20:01 GMT
ENV GRADLE_HOME=/opt/gradle
# Sat, 12 Dec 2026 00:20:01 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Sat, 12 Dec 2026 00:20:01 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Sat, 12 Dec 2026 00:20:01 GMT
VOLUME [/home/gradle/.gradle]
# Sat, 12 Dec 2026 00:20:01 GMT
WORKDIR /home/gradle
# Sat, 12 Dec 2026 00:20:01 GMT
ENV GRADLE_VERSION=8.14.9
# Sat, 12 Dec 2026 00:20:01 GMT
ARG GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
# Sat, 12 Dec 2026 00:20:04 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Sat, 12 Dec 2026 00:20:04 GMT
USER gradle
# Sat, 12 Dec 2026 00:20:05 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Sat, 12 Dec 2026 00:20:05 GMT
USER root
```

-	Layers:
	-	`sha256:00016ca5cecd76d13bbe45e08bca94fa0a7be70b29a34441c17287d12f60e84a`  
		Last Modified: Thu, 10 Dec 2026 01:06:54 GMT  
		Size: 53.5 MB (53487794 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7f173f0db59c2dad8f1f47bdbcb6171e8f58cf634f9c04e93a57ec956f0c35fb`  
		Last Modified: Sat, 12 Dec 2026 00:10:56 GMT  
		Size: 156.3 MB (156292818 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bf62661b4a4ea92628200b424d3241a95b26b4b05fca3bc1b134a1b6b33a3cc5`  
		Last Modified: Sat, 12 Dec 2026 00:20:40 GMT  
		Size: 95.6 MB (95553933 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7a1560bf82d96dd5f1e538bfc5ec62dae186764856fc146a6985fdf63dce9c10`  
		Last Modified: Sat, 12 Dec 2026 00:20:34 GMT  
		Size: 1.6 KB (1647 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:37fe23770d8c357beeee2e46cc0405b98fa95d803af14ff40a5e98a5e7308d12`  
		Last Modified: Sat, 12 Dec 2026 00:20:41 GMT  
		Size: 136.9 MB (136912693 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:208f22ce32d1478d65ce52de5039be8338c941c1c24e61a55ce6e7eae43f6784`  
		Last Modified: Sat, 12 Dec 2026 00:20:34 GMT  
		Size: 59.5 KB (59525 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:8-jdk17-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:d3a56934b4f17ab46bff628308f50f9f3e45c394a5b87ee898b1b181c15aa3e3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **12.7 MB (12684626 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6430ff8cef579685b503310e698d6b4a99815b25ada38b39b3b9f8f86691cb5c`

```dockerfile
```

-	Layers:
	-	`sha256:5661b18281d5c77325bbc09a501f9cc8bbee13419d9f66de6c2f8dd171fc2749`  
		Last Modified: Sat, 12 Dec 2026 00:20:35 GMT  
		Size: 12.7 MB (12663590 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c6155fdde5ee62c822816a2e246a3f4d6281c7beed50ad41be161cc2c627d111`  
		Last Modified: Sat, 12 Dec 2026 00:20:34 GMT  
		Size: 21.0 KB (21036 bytes)  
		MIME: application/vnd.in-toto+json
