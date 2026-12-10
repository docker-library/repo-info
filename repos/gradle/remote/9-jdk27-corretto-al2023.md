## `gradle:9-jdk27-corretto-al2023`

```console
$ docker pull gradle@sha256:caf3f750830871d25e7b9f59020f2430020ff96b0614692c0ec8d310ec75d43f
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `gradle:9-jdk27-corretto-al2023` - linux; amd64

```console
$ docker pull gradle@sha256:d79ec2736fc4f60277bfd5af5ce5a74def87a7126e8cb7941fc7c0263184e726
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **477.8 MB (477820863 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:45991e7205502a42f461190b969361525d03cff938ddc6473a30e1a5508f205b`
-	Default Command: `["gradle"]`

```dockerfile
# Wed, 09 Dec 2026 21:49:10 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:49:10 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:12:43 GMT
ARG version=27.0.1.1.4-1
# Wed, 09 Dec 2026 22:12:43 GMT
ARG resource_version=27.0.1.1.4
# Wed, 09 Dec 2026 22:12:43 GMT
ARG package_version=1
# Wed, 09 Dec 2026 22:12:43 GMT
# ARGS: version=27.0.1.1.4-1 resource_version=27.0.1.1.4 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-27-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-27-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 09 Dec 2026 22:12:43 GMT
ENV LANG=C.UTF-8
# Wed, 09 Dec 2026 22:12:43 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
# Thu, 10 Dec 2026 19:24:51 GMT
CMD ["gradle"]
# Thu, 10 Dec 2026 19:24:51 GMT
ENV GRADLE_HOME=/opt/gradle
# Thu, 10 Dec 2026 19:24:51 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Thu, 10 Dec 2026 19:24:51 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Thu, 10 Dec 2026 19:24:51 GMT
VOLUME [/home/gradle/.gradle]
# Thu, 10 Dec 2026 19:24:51 GMT
WORKDIR /home/gradle
# Thu, 10 Dec 2026 19:24:51 GMT
ENV GRADLE_VERSION=9.9.4
# Thu, 10 Dec 2026 19:24:51 GMT
ARG GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
# Thu, 10 Dec 2026 19:24:54 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Thu, 10 Dec 2026 19:24:54 GMT
USER gradle
# Thu, 10 Dec 2026 19:24:54 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Thu, 10 Dec 2026 19:24:54 GMT
USER root
```

-	Layers:
	-	`sha256:57f8bed354f2936764c797b7478e9f981879024efef7ee5e052329f88cfec4f1`  
		Last Modified: Fri, 04 Dec 2026 19:14:29 GMT  
		Size: 54.6 MB (54623544 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:17203ff5a246b27828700f248df524a006efb5d8019ce7834bc52351b3f214ce`  
		Last Modified: Wed, 09 Dec 2026 22:13:06 GMT  
		Size: 192.0 MB (192024300 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:44b08ad5daada733893a382ce99b33916bd49a7666ce90f45515eaea048475b4`  
		Last Modified: Thu, 10 Dec 2026 19:25:25 GMT  
		Size: 96.2 MB (96174418 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8826ebee0a0ce6a885cbb310ffea7a73d01174b840a10c6a46a2ef26d8c56b67`  
		Last Modified: Thu, 10 Dec 2026 19:25:21 GMT  
		Size: 1.6 KB (1645 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9930dd50ff4fdb2ddf9e4f6d8ddc6431b0ac1162021a264e7cbef719abe8d395`  
		Last Modified: Thu, 10 Dec 2026 19:25:26 GMT  
		Size: 135.0 MB (134971315 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0de2d20859122bd874a6d3a76b1067cfe4a915f92629e4b12ac8e58bf259d07e`  
		Last Modified: Thu, 10 Dec 2026 19:25:22 GMT  
		Size: 25.6 KB (25609 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk27-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:571a69e783c7ff2c75cffb6b1d8e530a71145e273f7eadc606ca5fb981f21e69
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **12.7 MB (12728072 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:70440f38a52486d21bce88c551f3a59324c6658bf863501790276f5074baeae8`

```dockerfile
```

-	Layers:
	-	`sha256:9b6ec5d72ed1a7b74a99daea065f4fcbb607a9811b052f3ab905cdb49025f504`  
		Last Modified: Thu, 10 Dec 2026 19:25:22 GMT  
		Size: 12.7 MB (12706421 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:98272cd78b71f3afae2b089544fe66ac9f679eaf711fb040c3e95023aa854fbe`  
		Last Modified: Thu, 10 Dec 2026 19:25:21 GMT  
		Size: 21.7 KB (21651 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:9-jdk27-corretto-al2023` - linux; arm64 variant v8

```console
$ docker pull gradle@sha256:0a0ed21c6687b5b13d1e7fec96066f8fdb5a04336943fe4e441bf2a01a8f689b
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **474.2 MB (474231587 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d737e04be3607193a1db5317e4d2a66824d6a6f880cb575da4f231ad7f3388f2`
-	Default Command: `["gradle"]`

```dockerfile
# Wed, 09 Dec 2026 21:49:13 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:49:13 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:12:32 GMT
ARG version=27.0.1.1.4-1
# Wed, 09 Dec 2026 22:12:32 GMT
ARG resource_version=27.0.1.1.4
# Wed, 09 Dec 2026 22:12:32 GMT
ARG package_version=1
# Wed, 09 Dec 2026 22:12:32 GMT
# ARGS: version=27.0.1.1.4-1 resource_version=27.0.1.1.4 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-27-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-27-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-27-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 09 Dec 2026 22:12:32 GMT
ENV LANG=C.UTF-8
# Wed, 09 Dec 2026 22:12:32 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-27-amazon-corretto
# Thu, 10 Dec 2026 20:15:08 GMT
CMD ["gradle"]
# Thu, 10 Dec 2026 20:15:08 GMT
ENV GRADLE_HOME=/opt/gradle
# Thu, 10 Dec 2026 20:15:08 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Thu, 10 Dec 2026 20:15:08 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Thu, 10 Dec 2026 20:15:08 GMT
VOLUME [/home/gradle/.gradle]
# Thu, 10 Dec 2026 20:15:08 GMT
WORKDIR /home/gradle
# Thu, 10 Dec 2026 20:15:08 GMT
ENV GRADLE_VERSION=9.9.4
# Thu, 10 Dec 2026 20:15:08 GMT
ARG GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
# Thu, 10 Dec 2026 20:15:10 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Thu, 10 Dec 2026 20:15:10 GMT
USER gradle
# Thu, 10 Dec 2026 20:15:11 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Thu, 10 Dec 2026 20:15:11 GMT
USER root
```

-	Layers:
	-	`sha256:66ee6c7084f7a1fffd00f894334923e5e40214a277ce170fb875b73af8e17ee3`  
		Last Modified: Fri, 04 Dec 2026 19:42:15 GMT  
		Size: 53.5 MB (53486287 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a51cf6bdd324c2ca49984434ee57e293b830086966a58e809efa6d572fa5b25d`  
		Last Modified: Wed, 09 Dec 2026 22:13:01 GMT  
		Size: 190.2 MB (190190483 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:fe9584daeb10ff0a24428cf17308c6656f75bb0961d58ccdfb31d49feec83693`  
		Last Modified: Thu, 10 Dec 2026 20:15:46 GMT  
		Size: 95.6 MB (95552488 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:08ee49f4d35d04ae343ce1929ff04ffd6fc0ab715d3aa37961c25777782f24a9`  
		Last Modified: Thu, 10 Dec 2026 20:15:42 GMT  
		Size: 1.6 KB (1648 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4aa5e2f39f5c9ea2d3015954fa60f9f2d7c6948a8f98750450e0c1cdb312c44b`  
		Last Modified: Thu, 10 Dec 2026 20:15:46 GMT  
		Size: 135.0 MB (134971311 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:53f49cf14deca7a96a3ab2644030e31b0c0bf199b65f4df18398fe13e5ddd67b`  
		Last Modified: Thu, 10 Dec 2026 20:15:42 GMT  
		Size: 29.3 KB (29338 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk27-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:ec8c4fe59cb8857bcb5b4d409ee7c1db53b1f86324aaf40f1ac41d2ef9742603
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **12.7 MB (12727273 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:c813361f167ff0d314826d185f1c0ce6960b05137642ba5e7e242fb5fb1f2a42`

```dockerfile
```

-	Layers:
	-	`sha256:bb3596f4c51edd873e10231575fa7973dd4b60d8ac391f09ca3b17eb7b3e0eea`  
		Last Modified: Thu, 10 Dec 2026 20:15:43 GMT  
		Size: 12.7 MB (12705425 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:2d6eb96197638438d693c31004a993ea18512138c7da3b1b5de9633532fe52f3`  
		Last Modified: Thu, 10 Dec 2026 20:15:42 GMT  
		Size: 21.8 KB (21848 bytes)  
		MIME: application/vnd.in-toto+json
