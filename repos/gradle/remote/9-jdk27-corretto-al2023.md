## `gradle:9-jdk27-corretto-al2023`

```console
$ docker pull gradle@sha256:1d3542860df82bc63f0877dca4cd4e02601fda33daa3e0b4da6b673e7156f76a
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `gradle:9-jdk27-corretto-al2023` - linux; amd64

```console
$ docker pull gradle@sha256:827f4367b8e57ba4a2e05d043f47175c99dc0b746bc012a4d86eba5d82822d80
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **477.8 MB (477819585 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:2f2a925c53e37a89fc9a235112bb960b635fd2cdf2d8b3a9bb1fd74ee7f9fde7`
-	Default Command: `["gradle"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:31 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:31 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:24:49 GMT
ARG version=27.0.1.1.4-1
# Wed, 16 Dec 2026 03:24:49 GMT
ARG resource_version=27.0.1.1.4
# Wed, 16 Dec 2026 03:24:49 GMT
ARG package_version=1
# Wed, 16 Dec 2026 03:24:49 GMT
# ARGS: version=27.0.1.1.4-1 resource_version=27.0.1.1.4 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-27-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-27-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 16 Dec 2026 03:24:49 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:24:49 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
# Wed, 16 Dec 2026 04:37:10 GMT
CMD ["gradle"]
# Wed, 16 Dec 2026 04:37:10 GMT
ENV GRADLE_HOME=/opt/gradle
# Wed, 16 Dec 2026 04:37:10 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Wed, 16 Dec 2026 04:37:10 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Wed, 16 Dec 2026 04:37:10 GMT
VOLUME [/home/gradle/.gradle]
# Wed, 16 Dec 2026 04:37:10 GMT
WORKDIR /home/gradle
# Wed, 16 Dec 2026 04:37:10 GMT
ENV GRADLE_VERSION=9.9.4
# Wed, 16 Dec 2026 04:37:10 GMT
ARG GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
# Wed, 16 Dec 2026 04:37:13 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Wed, 16 Dec 2026 04:37:13 GMT
USER gradle
# Wed, 16 Dec 2026 04:37:14 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Wed, 16 Dec 2026 04:37:14 GMT
USER root
```

-	Layers:
	-	`sha256:a7caf38424348cf245e3eb239b4cd9aa80cb046ecc56de494cc9790864795cfe`  
		Last Modified: Thu, 10 Dec 2026 00:07:06 GMT  
		Size: 54.6 MB (54623891 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cdff39bb4efe5bb8bde32be9524ccac04bf275c15f08d44e45006778fce8592b`  
		Last Modified: Wed, 16 Dec 2026 03:25:40 GMT  
		Size: 192.0 MB (192023770 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48779c49c08bfd015a0d7622d43d1359cdcf7ac8dd2a8ad08b23b7b9f6e82399`  
		Last Modified: Wed, 16 Dec 2026 04:38:20 GMT  
		Size: 96.2 MB (96173312 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3d2d50969e547608275a4ba12e1c079bb84ed5f6e904c72329483cdd22521501`  
		Last Modified: Wed, 16 Dec 2026 04:38:16 GMT  
		Size: 1.6 KB (1647 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4215009456515cdc951792df17b473f53a4e3aa70d5c925e96f84ac53f1ac91b`  
		Last Modified: Wed, 16 Dec 2026 04:38:21 GMT  
		Size: 135.0 MB (134971314 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4e2aa88831ce9f8dab5c2036a3586169570ea86675344d61f2d72bb0338c4383`  
		Last Modified: Wed, 16 Dec 2026 04:38:16 GMT  
		Size: 25.6 KB (25619 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk27-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:fa5a2a598526d70c968c348bb371501a600db3d6a9454081e3cedd542d03ae8d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **13.1 MB (13092922 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6af8c5511bef2cf29d1be899364f99d8ee866ec5aa8a2f9385251fba0ee361fc`

```dockerfile
```

-	Layers:
	-	`sha256:22df63a5b5b2d2fc916bc2d62da53f0d37040fc0e8ae198a31be4c5bee78330c`  
		Last Modified: Wed, 16 Dec 2026 04:38:17 GMT  
		Size: 13.1 MB (13071272 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:d02646a5485d26aeab854afb8b2835f97a7e48d3320bf337b167126987088d1e`  
		Last Modified: Wed, 16 Dec 2026 04:38:16 GMT  
		Size: 21.6 KB (21650 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:9-jdk27-corretto-al2023` - linux; arm64 variant v8

```console
$ docker pull gradle@sha256:bc32fb527f3289a8c205d97559c6b9cc7a729e9b550fbf42bd134fa1ff3c062b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **474.2 MB (474234303 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c5ca0284364c11fdf198f5f774831d1660d64a33ec8e6ed13599a7ad68ed4e1a`
-	Default Command: `["gradle"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:27 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:27 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:54:02 GMT
ARG version=27.0.1.1.4-1
# Wed, 16 Dec 2026 03:54:02 GMT
ARG resource_version=27.0.1.1.4
# Wed, 16 Dec 2026 03:54:02 GMT
ARG package_version=1
# Wed, 16 Dec 2026 03:54:02 GMT
# ARGS: version=27.0.1.1.4-1 resource_version=27.0.1.1.4 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-27-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-27-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 16 Dec 2026 03:54:02 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:54:02 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
# Wed, 16 Dec 2026 04:55:37 GMT
CMD ["gradle"]
# Wed, 16 Dec 2026 04:55:37 GMT
ENV GRADLE_HOME=/opt/gradle
# Wed, 16 Dec 2026 04:55:37 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Wed, 16 Dec 2026 04:55:37 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Wed, 16 Dec 2026 04:55:37 GMT
VOLUME [/home/gradle/.gradle]
# Wed, 16 Dec 2026 04:55:37 GMT
WORKDIR /home/gradle
# Wed, 16 Dec 2026 04:55:37 GMT
ENV GRADLE_VERSION=9.9.4
# Wed, 16 Dec 2026 04:55:37 GMT
ARG GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
# Wed, 16 Dec 2026 04:55:41 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Wed, 16 Dec 2026 04:55:41 GMT
USER gradle
# Wed, 16 Dec 2026 04:55:41 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Wed, 16 Dec 2026 04:55:41 GMT
USER root
```

-	Layers:
	-	`sha256:00016ca5cecd76d13bbe45e08bca94fa0a7be70b29a34441c17287d12f60e84a`  
		Last Modified: Thu, 10 Dec 2026 01:06:54 GMT  
		Size: 53.5 MB (53487794 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5eed60532bf2e48ce4617ea01888f7232e9ecf8868916a714121606af0e2f573`  
		Last Modified: Wed, 16 Dec 2026 03:54:54 GMT  
		Size: 190.2 MB (190190184 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:bce42ccae2bc09acf814a2606c5ed07d854cde843a0a14fd7eacdd67e3a34ba9`  
		Last Modified: Wed, 16 Dec 2026 04:56:49 GMT  
		Size: 95.6 MB (95553990 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:3e234da89bacd5191bb437cb15a2c69f5a53ff9fbdc718e097b3dd798ed31e62`  
		Last Modified: Wed, 16 Dec 2026 04:56:45 GMT  
		Size: 1.6 KB (1649 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4d1af7844c58b8d551db46db00ea2274d06ce57ef971071bcf154e4577fefcd7`  
		Last Modified: Wed, 16 Dec 2026 04:56:50 GMT  
		Size: 135.0 MB (134971317 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8cb25d6c0c53156e975de77def1d96d84f8615578a50d88c26bb502e0fdfa40a`  
		Last Modified: Wed, 16 Dec 2026 04:56:45 GMT  
		Size: 29.3 KB (29337 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk27-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:c61545334afe18a90a15814fd1d01fa4ef1286aba0b1cd42c29420daa7b9067e
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **13.1 MB (13092123 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:74fceb6838a48631bab0754a4e904bb7e3868bde2f65993c27a07a4aeb49ad4f`

```dockerfile
```

-	Layers:
	-	`sha256:0df6c1cd95bf9b279e30372395d9960de9714f5f5020293af42ecd571e0ff886`  
		Last Modified: Wed, 16 Dec 2026 04:56:45 GMT  
		Size: 13.1 MB (13070276 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:46f5f057b1976d63fce072394cda72c331a7c17280e1e5edb2a879e7f91780b2`  
		Last Modified: Wed, 16 Dec 2026 04:56:45 GMT  
		Size: 21.8 KB (21847 bytes)  
		MIME: application/vnd.in-toto+json
