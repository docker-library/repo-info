## `gradle:8-jdk21-corretto-al2023`

```console
$ docker pull gradle@sha256:5896c62398142e692d556255477cd7009365173e6e7172db027c79f19c054d18
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `gradle:8-jdk21-corretto-al2023` - linux; amd64

```console
$ docker pull gradle@sha256:f0b14ed4755952cac7741597d75d2d8bc4c4a338d6c3e081feb6dce6bd61d525
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **458.5 MB (458505810 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:fa1c88e2ea32f091386f05e57a9a7c09e4a21b44aeaff53a599f7d533beef5db`
-	Default Command: `["gradle"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:31 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:31 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:22:41 GMT
ARG version=21.0.13.1.2-1
# Wed, 16 Dec 2026 03:22:41 GMT
ARG resource_version=21.0.13.1.2
# Wed, 16 Dec 2026 03:22:41 GMT
ARG package_version=1
# Wed, 16 Dec 2026 03:22:41 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 16 Dec 2026 03:22:41 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:22:41 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
# Wed, 16 Dec 2026 04:36:38 GMT
CMD ["gradle"]
# Wed, 16 Dec 2026 04:36:38 GMT
ENV GRADLE_HOME=/opt/gradle
# Wed, 16 Dec 2026 04:36:38 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Wed, 16 Dec 2026 04:36:38 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Wed, 16 Dec 2026 04:36:38 GMT
VOLUME [/home/gradle/.gradle]
# Wed, 16 Dec 2026 04:36:38 GMT
WORKDIR /home/gradle
# Wed, 16 Dec 2026 04:36:38 GMT
ENV GRADLE_VERSION=8.14.9
# Wed, 16 Dec 2026 04:36:38 GMT
ARG GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
# Wed, 16 Dec 2026 04:36:42 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Wed, 16 Dec 2026 04:36:42 GMT
USER gradle
# Wed, 16 Dec 2026 04:36:43 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Wed, 16 Dec 2026 04:36:43 GMT
USER root
```

-	Layers:
	-	`sha256:a7caf38424348cf245e3eb239b4cd9aa80cb046ecc56de494cc9790864795cfe`  
		Last Modified: Thu, 10 Dec 2026 00:07:06 GMT  
		Size: 54.6 MB (54623891 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ab8bbe9a53dc23605afaa6d9dfdfa5ec5fac81455f0ffa4aff70f231d72750a0`  
		Last Modified: Wed, 16 Dec 2026 03:23:30 GMT  
		Size: 170.7 MB (170740720 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d17e7f2ec70206263b2f40e2db41ebff80103bc4be28ccf5043eb4885838e743`  
		Last Modified: Wed, 16 Dec 2026 04:37:42 GMT  
		Size: 96.2 MB (96171879 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:61701bc10e04f67fff31c4b5896da9753dea142ae77e52fbf98115c9d19ae7d8`  
		Last Modified: Wed, 16 Dec 2026 04:37:37 GMT  
		Size: 1.6 KB (1647 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:28eb5dab622a1b2c26f28d6b3a41cf8fe0d28e7beb25c1f69a8ba48c3d38068a`  
		Last Modified: Wed, 16 Dec 2026 04:37:42 GMT  
		Size: 136.9 MB (136912731 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e21ead20b645cc5f575ea602befdbafabf9dc0929e63fa3440851e0e2efadfb0`  
		Last Modified: Wed, 16 Dec 2026 04:37:37 GMT  
		Size: 54.9 KB (54910 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:8-jdk21-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:8b79f0ede4070c536523c8f614a5e7f1dcfda7e68059c296ac4f00baca873399
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **12.9 MB (12922833 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:91654346c052ab056055efaf347971b358c3aff6e3dd9d63d9a813c90ed82183`

```dockerfile
```

-	Layers:
	-	`sha256:279447acd92e793f24b04717c7e39e6b4f3c9fb592cf07d9fac574c69b2522ba`  
		Last Modified: Wed, 16 Dec 2026 04:37:38 GMT  
		Size: 12.9 MB (12901810 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:defcc97680b1356a4170e91bcfe47b2455ef47a08c28452f8d6d79b02306d030`  
		Last Modified: Wed, 16 Dec 2026 04:37:37 GMT  
		Size: 21.0 KB (21023 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:8-jdk21-corretto-al2023` - linux; arm64 variant v8

```console
$ docker pull gradle@sha256:61209976da5bc4f8ccee2b1ff05831916399ae766c2c25326a7b9e67fb5488d2
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **455.0 MB (455049539 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ddad29cf7605c307bf6d1495a53bc2b1e5bc658d54831f88b0555f8f7254be04`
-	Default Command: `["gradle"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:27 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:27 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:52:25 GMT
ARG version=21.0.13.1.2-1
# Wed, 16 Dec 2026 03:52:25 GMT
ARG resource_version=21.0.13.1.2
# Wed, 16 Dec 2026 03:52:25 GMT
ARG package_version=1
# Wed, 16 Dec 2026 03:52:25 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 16 Dec 2026 03:52:25 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:52:25 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
# Wed, 16 Dec 2026 04:55:49 GMT
CMD ["gradle"]
# Wed, 16 Dec 2026 04:55:49 GMT
ENV GRADLE_HOME=/opt/gradle
# Wed, 16 Dec 2026 04:55:49 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Wed, 16 Dec 2026 04:55:49 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Wed, 16 Dec 2026 04:55:49 GMT
VOLUME [/home/gradle/.gradle]
# Wed, 16 Dec 2026 04:55:49 GMT
WORKDIR /home/gradle
# Wed, 16 Dec 2026 04:55:49 GMT
ENV GRADLE_VERSION=8.14.9
# Wed, 16 Dec 2026 04:55:49 GMT
ARG GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
# Wed, 16 Dec 2026 04:55:54 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Wed, 16 Dec 2026 04:55:54 GMT
USER gradle
# Wed, 16 Dec 2026 04:55:55 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Wed, 16 Dec 2026 04:55:55 GMT
USER root
```

-	Layers:
	-	`sha256:00016ca5cecd76d13bbe45e08bca94fa0a7be70b29a34441c17287d12f60e84a`  
		Last Modified: Thu, 10 Dec 2026 01:06:54 GMT  
		Size: 53.5 MB (53487794 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:de99809ed728c6414197b9ac333788fefa7757cf211dc10fc64bcdb0132af36a`  
		Last Modified: Wed, 16 Dec 2026 03:53:20 GMT  
		Size: 169.0 MB (169032857 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f000601cbb41fb352ba8eaa4a78d480f31dd4a8a89111022ec0a8b3cb3fec75d`  
		Last Modified: Wed, 16 Dec 2026 04:56:55 GMT  
		Size: 95.6 MB (95554940 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cd805129e08a3d9a482a9bf42d5181f7c8f709020d46ecbdbef2f2903805daa5`  
		Last Modified: Wed, 16 Dec 2026 04:56:51 GMT  
		Size: 1.6 KB (1647 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:21ed7a443449815e342c5fd04e5df89a8f7390a4e2a5928eca805615de36acd8`  
		Last Modified: Wed, 16 Dec 2026 04:56:56 GMT  
		Size: 136.9 MB (136912731 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8c740166eaa15505fa13c46a0b17dd922e9eaa28b65de6e7a8dd686cb0a67b58`  
		Last Modified: Wed, 16 Dec 2026 04:56:51 GMT  
		Size: 59.5 KB (59538 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:8-jdk21-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:9e3a5eec93e774bf0cabfcb0126b300f5d05919d96a07a34c6a08ea3d1f1cd43
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **12.9 MB (12921985 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:172e75d421937c7c5e84e25957e5a8792fb283123ba01bd76166f7bfd419cc2c`

```dockerfile
```

-	Layers:
	-	`sha256:9aff74b19a817eb3b344bf61205ef61562918c45d9e403a738b5f32d48229b1b`  
		Last Modified: Wed, 16 Dec 2026 04:56:52 GMT  
		Size: 12.9 MB (12900789 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:47b2cc059e0e1f32f2823b071de86de2cea5166b7714bcee10566514d0e46029`  
		Last Modified: Wed, 16 Dec 2026 04:56:51 GMT  
		Size: 21.2 KB (21196 bytes)  
		MIME: application/vnd.in-toto+json
