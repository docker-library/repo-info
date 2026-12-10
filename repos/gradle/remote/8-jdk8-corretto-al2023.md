## `gradle:8-jdk8-corretto-al2023`

```console
$ docker pull gradle@sha256:d0d170beaa91a18576a11ab1ab4163f58271a57f136e08562ff99ebfad7634b8
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `gradle:8-jdk8-corretto-al2023` - linux; amd64

```console
$ docker pull gradle@sha256:5726e8d69450ff71cd3b4a09fb6c0441c5a598fe27c3a885efe6dcecdd99b62c
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **405.9 MB (405875981 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:d75f53c653b58aceed857c0754fae1d1ba2bf49394769a9cdc334bf081b30dd5`
-	Default Command: `["gradle"]`

```dockerfile
# Wed, 09 Dec 2026 21:49:10 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:49:10 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:09:34 GMT
ARG version=1.8.0_514.b01-1
# Wed, 09 Dec 2026 22:09:34 GMT
# ARGS: version=1.8.0_514.b01-1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && export resouce_version=$(echo $version | tr '-' '.' | tr '_' '.'| tr -d "b" | awk -F. '{print $2"."$4"."$5"."$6}')     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-1.8.0-amazon-corretto-$version.amzn2023.${ARCH}.rpm" "java-1.8.0-amazon-corretto-devel-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resouce_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-1.8.0-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 09 Dec 2026 22:09:34 GMT
ENV LANG=C.UTF-8
# Wed, 09 Dec 2026 22:09:34 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto
# Thu, 10 Dec 2026 19:27:48 GMT
CMD ["gradle"]
# Thu, 10 Dec 2026 19:27:48 GMT
ENV GRADLE_HOME=/opt/gradle
# Thu, 10 Dec 2026 19:27:48 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Thu, 10 Dec 2026 19:27:48 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Thu, 10 Dec 2026 19:27:48 GMT
VOLUME [/home/gradle/.gradle]
# Thu, 10 Dec 2026 19:27:48 GMT
WORKDIR /home/gradle
# Thu, 10 Dec 2026 19:27:48 GMT
ENV GRADLE_VERSION=8.14.9
# Thu, 10 Dec 2026 19:27:48 GMT
ARG GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
# Thu, 10 Dec 2026 19:27:51 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Thu, 10 Dec 2026 19:27:51 GMT
USER gradle
# Thu, 10 Dec 2026 19:27:52 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Thu, 10 Dec 2026 19:27:52 GMT
USER root
```

-	Layers:
	-	`sha256:57f8bed354f2936764c797b7478e9f981879024efef7ee5e052329f88cfec4f1`  
		Last Modified: Fri, 04 Dec 2026 19:14:29 GMT  
		Size: 54.6 MB (54623544 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:14be62229bc0c5bff74c173ec6e8d14e4cc532c154dd6c5a3e9b04d9e5b00be6`  
		Last Modified: Wed, 09 Dec 2026 22:09:53 GMT  
		Size: 118.1 MB (118126616 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:b4f89b65021d9d9ed82168f7bb03007d909cdbcd07263cd241d0906a8e9b7e6b`  
		Last Modified: Thu, 10 Dec 2026 19:28:24 GMT  
		Size: 96.2 MB (96156508 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aa2c6149f06f328607a1c8f7205da67ebd55cb60ea16016439fbe648e92de157`  
		Last Modified: Thu, 10 Dec 2026 19:28:19 GMT  
		Size: 1.6 KB (1646 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a0b974a28357420effd70addb6e7e4ffa05c602c25eabe9c1ed3208138a49679`  
		Last Modified: Thu, 10 Dec 2026 19:28:25 GMT  
		Size: 136.9 MB (136912729 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:a51b90e4bb851d93cf916051053bc5cc3f6adab150878138e4c785589826f61a`  
		Last Modified: Thu, 10 Dec 2026 19:28:19 GMT  
		Size: 54.9 KB (54906 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:8-jdk8-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:e5518d9538df7479e0b4cdaa99b187773aaef7d826ed8fc4a16f10a72d840c37
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **13.1 MB (13063329 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6cfc6fdd1eee5a9cc5813f35400c6fc6ba072334b81ff7ccf7b29bbc6f7e0804`

```dockerfile
```

-	Layers:
	-	`sha256:16b64f7983827724fdee4b8f83c5ffe32c0eb5ce6fe1fa043055d6c1283efdc4`  
		Last Modified: Thu, 10 Dec 2026 19:28:20 GMT  
		Size: 13.0 MB (13041675 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:ccd9306222f379c7d31be5146703a3303f5237a710efc3990f977776a8722456`  
		Last Modified: Thu, 10 Dec 2026 19:28:19 GMT  
		Size: 21.7 KB (21654 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:8-jdk8-corretto-al2023` - linux; arm64 variant v8

```console
$ docker pull gradle@sha256:b95b33be5b9d840cdb3fc8db2c255a86980c49f092dc3703949b54dd816bf5f6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **404.0 MB (404022367 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b0a384cb6ba97283517343d137a53fe965f4206d4be5b70de8f38f5ee020b11e`
-	Default Command: `["gradle"]`

```dockerfile
# Wed, 09 Dec 2026 21:49:13 GMT
COPY /rootfs/ / # buildkit
# Wed, 09 Dec 2026 21:49:13 GMT
CMD ["/bin/bash"]
# Wed, 09 Dec 2026 22:09:39 GMT
ARG version=1.8.0_514.b01-1
# Wed, 09 Dec 2026 22:09:39 GMT
# ARGS: version=1.8.0_514.b01-1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && export resouce_version=$(echo $version | tr '-' '.' | tr '_' '.'| tr -d "b" | awk -F. '{print $2"."$4"."$5"."$6}')     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-1.8.0-amazon-corretto-$version.amzn2023.${ARCH}.rpm" "java-1.8.0-amazon-corretto-devel-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resouce_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-1.8.0-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 09 Dec 2026 22:09:39 GMT
ENV LANG=C.UTF-8
# Wed, 09 Dec 2026 22:09:39 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto
# Thu, 10 Dec 2026 20:17:22 GMT
CMD ["gradle"]
# Thu, 10 Dec 2026 20:17:22 GMT
ENV GRADLE_HOME=/opt/gradle
# Thu, 10 Dec 2026 20:17:22 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Thu, 10 Dec 2026 20:17:22 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Thu, 10 Dec 2026 20:17:22 GMT
VOLUME [/home/gradle/.gradle]
# Thu, 10 Dec 2026 20:17:22 GMT
WORKDIR /home/gradle
# Thu, 10 Dec 2026 20:17:22 GMT
ENV GRADLE_VERSION=8.14.9
# Thu, 10 Dec 2026 20:17:22 GMT
ARG GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
# Thu, 10 Dec 2026 20:17:25 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Thu, 10 Dec 2026 20:17:25 GMT
USER gradle
# Thu, 10 Dec 2026 20:17:25 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Thu, 10 Dec 2026 20:17:25 GMT
USER root
```

-	Layers:
	-	`sha256:66ee6c7084f7a1fffd00f894334923e5e40214a277ce170fb875b73af8e17ee3`  
		Last Modified: Fri, 04 Dec 2026 19:42:15 GMT  
		Size: 53.5 MB (53486287 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:cd2d42599afdda55ccd9544cc40ce2635dfddd529f91da6542f2e9e1ed401176`  
		Last Modified: Wed, 09 Dec 2026 22:09:58 GMT  
		Size: 118.0 MB (118013529 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:37a1dfc867e389c32ec0059c12349150691bda4e6a106da88a64b5950582d403`  
		Last Modified: Thu, 10 Dec 2026 20:18:00 GMT  
		Size: 95.5 MB (95548613 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:749a5c1d56204d3c353bab10eb60149d6854ff773b5536d4a805abf7b579edd3`  
		Last Modified: Thu, 10 Dec 2026 20:17:56 GMT  
		Size: 1.6 KB (1644 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c628ed957242d5b5d79f558f8cdcb13f60921e6792648642e039a59b8b81e129`  
		Last Modified: Thu, 10 Dec 2026 20:18:01 GMT  
		Size: 136.9 MB (136912730 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f10ba4c70a346ba0c832b7117757fac3163a837f215eab20e3d68e4a51b1752f`  
		Last Modified: Thu, 10 Dec 2026 20:17:56 GMT  
		Size: 59.5 KB (59532 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:8-jdk8-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:b1df92435af8b909c8afb48f6bd3f00bd75563be334463122162eebbe78d38b6
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **13.1 MB (13063849 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:b5abaa9b83ca00fae5b3ad98a0482b0ba0feeb28b65963352a9b2bf92f4e2c35`

```dockerfile
```

-	Layers:
	-	`sha256:6124744b8fed9d5ec6299ae1beecb4b9ce8aab225e5edc1249487c56ab4f41fb`  
		Last Modified: Thu, 10 Dec 2026 20:17:57 GMT  
		Size: 13.0 MB (13041998 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:7393d767cde0c2b91793fba991c19ac033476513fddd8c154b9fa33559ccdc86`  
		Last Modified: Thu, 10 Dec 2026 20:17:56 GMT  
		Size: 21.9 KB (21851 bytes)  
		MIME: application/vnd.in-toto+json
