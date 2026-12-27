## `gradle:9-jdk21-corretto-al2023`

```console
$ docker pull gradle@sha256:26bb2f1d4decfa6cc8037f0487233f251fbcf3d1e74dd0e3f94b62f4e2fbfda3
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `gradle:9-jdk21-corretto-al2023` - linux; amd64

```console
$ docker pull gradle@sha256:07467b3b37f1f3c8c2cdce5bb30aea2d43d7dee167a7d5b78d33cee37ec658ea
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **456.6 MB (456571083 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:ac91676a4e16f9ddaf92a8035ade386cf44537995209e5cc9c99ba6ecc804e6a`
-	Default Command: `["gradle"]`

```dockerfile
# Sat, 26 Dec 2026 23:04:55 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:04:55 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:23:20 GMT
ARG version=21.0.13.1.2-1
# Sat, 26 Dec 2026 23:23:20 GMT
ARG resource_version=21.0.13.1.2
# Sat, 26 Dec 2026 23:23:20 GMT
ARG package_version=1
# Sat, 26 Dec 2026 23:23:20 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 26 Dec 2026 23:23:20 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:23:20 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
# Sun, 27 Dec 2026 00:10:39 GMT
CMD ["gradle"]
# Sun, 27 Dec 2026 00:10:39 GMT
ENV GRADLE_HOME=/opt/gradle
# Sun, 27 Dec 2026 00:10:39 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Sun, 27 Dec 2026 00:10:39 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Sun, 27 Dec 2026 00:10:39 GMT
VOLUME [/home/gradle/.gradle]
# Sun, 27 Dec 2026 00:10:39 GMT
WORKDIR /home/gradle
# Sun, 27 Dec 2026 00:10:39 GMT
ENV GRADLE_VERSION=9.9.4
# Sun, 27 Dec 2026 00:10:39 GMT
ARG GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
# Sun, 27 Dec 2026 00:10:42 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Sun, 27 Dec 2026 00:10:42 GMT
USER gradle
# Sun, 27 Dec 2026 00:10:42 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Sun, 27 Dec 2026 00:10:42 GMT
USER root
```

-	Layers:
	-	`sha256:eec942b454286701589dac3735e1f5021c46c7af2c24c0116d5cc4fe98400ebc`  
		Last Modified: Sun, 20 Dec 2026 02:22:09 GMT  
		Size: 54.6 MB (54648153 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:48616990467cc6d698889d6ec77ac718b0fb63aeca2c579903a353f58abac2bf`  
		Last Modified: Sat, 26 Dec 2026 23:24:07 GMT  
		Size: 170.7 MB (170741689 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a10800528a532b9b3edac0d04f60f0a8cb3df634c13df8177258176ecd9946eb`  
		Last Modified: Sun, 27 Dec 2026 00:11:37 GMT  
		Size: 96.2 MB (96182643 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e34e541f4ff74a4f11aa69e8f2035210daf3a14b335a02757da9f2cee1d92d0d`  
		Last Modified: Sun, 27 Dec 2026 00:11:33 GMT  
		Size: 1.6 KB (1647 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b44b1be23a17ecda421e2c6966947493fbca1a2dc67a1331ebc42e79e115841e`  
		Last Modified: Sun, 27 Dec 2026 00:11:38 GMT  
		Size: 135.0 MB (134971308 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1eca535379a2ece5f50c5b4fd5f8de43ba7741f213dd3f7d269338f84ea992cd`  
		Last Modified: Sun, 27 Dec 2026 00:11:33 GMT  
		Size: 25.6 KB (25611 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk21-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:d74007737fa58e2e71916c4e820d00d249dbe8f9cedfbbd6d4f9b631edd098bd
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **13.1 MB (13089585 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5fb55da957e8c30f64e8650ca2a19251be9e7129f41a073796941348d32c4974`

```dockerfile
```

-	Layers:
	-	`sha256:23eee685eae2ed417dc18df51e923d7f5d7a58306e3287ba0bfcc7c54ba84d47`  
		Last Modified: Sun, 27 Dec 2026 00:11:33 GMT  
		Size: 13.1 MB (13067934 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c70f1438b375c1aa14fa14dd676fcf3f6a04e09c378f32492189c6873c6b43fd`  
		Last Modified: Sun, 27 Dec 2026 00:11:32 GMT  
		Size: 21.7 KB (21651 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:9-jdk21-corretto-al2023` - linux; arm64 variant v8

```console
$ docker pull gradle@sha256:c06f52588a6c11bda0044846ed01abc6feec601167400799e704c70609ad0a24
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **453.1 MB (453107552 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:8f004bbf109e0591b1d258b4ad5852deab21da3d09a5e72f723ab759c42eab85`
-	Default Command: `["gradle"]`

```dockerfile
# Sat, 26 Dec 2026 23:07:12 GMT
COPY /rootfs/ / # buildkit
# Sat, 26 Dec 2026 23:07:12 GMT
CMD ["/bin/bash"]
# Sat, 26 Dec 2026 23:30:05 GMT
ARG version=21.0.13.1.2-1
# Sat, 26 Dec 2026 23:30:05 GMT
ARG resource_version=21.0.13.1.2
# Sat, 26 Dec 2026 23:30:05 GMT
ARG package_version=1
# Sat, 26 Dec 2026 23:30:05 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Sat, 26 Dec 2026 23:30:05 GMT
ENV LANG=C.UTF-8
# Sat, 26 Dec 2026 23:30:05 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
# Sun, 27 Dec 2026 00:10:19 GMT
CMD ["gradle"]
# Sun, 27 Dec 2026 00:10:19 GMT
ENV GRADLE_HOME=/opt/gradle
# Sun, 27 Dec 2026 00:10:19 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Sun, 27 Dec 2026 00:10:19 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Sun, 27 Dec 2026 00:10:19 GMT
VOLUME [/home/gradle/.gradle]
# Sun, 27 Dec 2026 00:10:19 GMT
WORKDIR /home/gradle
# Sun, 27 Dec 2026 00:10:19 GMT
ENV GRADLE_VERSION=9.9.4
# Sun, 27 Dec 2026 00:10:19 GMT
ARG GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
# Sun, 27 Dec 2026 00:10:22 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Sun, 27 Dec 2026 00:10:22 GMT
USER gradle
# Sun, 27 Dec 2026 00:10:23 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Sun, 27 Dec 2026 00:10:23 GMT
USER root
```

-	Layers:
	-	`sha256:d0937867755f7d1ccdb57de32bd31f652e79822c8234f0119b59bf4560549fe7`  
		Last Modified: Sun, 20 Dec 2026 02:22:09 GMT  
		Size: 53.5 MB (53511626 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a842576ac122ee0f25b30bb7b1415fcb6786ecd42fb96a3946cfd2ac76f5e426`  
		Last Modified: Sat, 26 Dec 2026 23:31:07 GMT  
		Size: 169.0 MB (169032562 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:40b2f6f8c8286d1d1086e7094af7169ed9635d201ed92802732ffbde79699e22`  
		Last Modified: Sun, 27 Dec 2026 00:11:30 GMT  
		Size: 95.6 MB (95561032 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9ab4f6b19c67be819783b0cb72595e3cda81e2164bc9f0d1592ed22a6df7ef7f`  
		Last Modified: Sun, 27 Dec 2026 00:11:26 GMT  
		Size: 1.6 KB (1646 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:5c93c6cc5eebd41e5fcadd631af93156c9ebd347ac523eb856d3dbb128d4e2ef`  
		Last Modified: Sun, 27 Dec 2026 00:11:30 GMT  
		Size: 135.0 MB (134971313 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:ccf1868ca2e6c75630d7365b6ddaed5d41b5adc5091dfbee6b36698f53d10d01`  
		Last Modified: Sun, 27 Dec 2026 00:11:26 GMT  
		Size: 29.3 KB (29341 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk21-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:707b35fd67a4e210683a8a4d9291e31e0bb94945f23873e9e8692709fc2160ad
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **13.1 MB (13088783 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:322c94e2ab2922f2ae74afeaadfab8c7557b0ca653bfb5ec4437df6b0ec0f565`

```dockerfile
```

-	Layers:
	-	`sha256:907becde5afd4e8ff9b823b6e3e869e90fedc3b85ed82d750946f0aaa298c79d`  
		Last Modified: Sun, 27 Dec 2026 00:11:27 GMT  
		Size: 13.1 MB (13066937 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:9debacd9c04ca98544b460bf17b76527aa671cca2bb61439b5ea97f325aee119`  
		Last Modified: Sun, 27 Dec 2026 00:11:26 GMT  
		Size: 21.8 KB (21846 bytes)  
		MIME: application/vnd.in-toto+json
