## `gradle:8-jdk8-corretto-al2023`

```console
$ docker pull gradle@sha256:7dc7153b192595dd4be144c240544828cd9e0f2373cf2c456d4cbbc6a4f77e9f
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `gradle:8-jdk8-corretto-al2023` - linux; amd64

```console
$ docker pull gradle@sha256:7b4108167ca5bed1b90123937a364a5d8b89293024b7d74d79f92f83f0584fcf
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **405.9 MB (405882386 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:a8522a09d1da584167df470d5aa5596dc3ad56daf9e572813de15e709ee45eed`
-	Default Command: `["gradle"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:31 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:31 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:18:12 GMT
ARG version=1.8.0_514.b01-1
# Wed, 16 Dec 2026 03:18:12 GMT
# ARGS: version=1.8.0_514.b01-1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && export resouce_version=$(echo $version | tr '-' '.' | tr '_' '.'| tr -d "b" | awk -F. '{print $2"."$4"."$5"."$6}')     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-1.8.0-amazon-corretto-$version.amzn2023.${ARCH}.rpm" "java-1.8.0-amazon-corretto-devel-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resouce_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-1.8.0-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 16 Dec 2026 03:18:12 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:18:12 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto
# Wed, 16 Dec 2026 04:39:07 GMT
CMD ["gradle"]
# Wed, 16 Dec 2026 04:39:07 GMT
ENV GRADLE_HOME=/opt/gradle
# Wed, 16 Dec 2026 04:39:07 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Wed, 16 Dec 2026 04:39:08 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Wed, 16 Dec 2026 04:39:08 GMT
VOLUME [/home/gradle/.gradle]
# Wed, 16 Dec 2026 04:39:08 GMT
WORKDIR /home/gradle
# Wed, 16 Dec 2026 04:39:08 GMT
ENV GRADLE_VERSION=8.14.9
# Wed, 16 Dec 2026 04:39:08 GMT
ARG GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
# Wed, 16 Dec 2026 04:39:11 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Wed, 16 Dec 2026 04:39:11 GMT
USER gradle
# Wed, 16 Dec 2026 04:39:11 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Wed, 16 Dec 2026 04:39:11 GMT
USER root
```

-	Layers:
	-	`sha256:a7caf38424348cf245e3eb239b4cd9aa80cb046ecc56de494cc9790864795cfe`  
		Last Modified: Thu, 10 Dec 2026 00:07:06 GMT  
		Size: 54.6 MB (54623891 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:9dffb6eab08fd006a7fd7f1e91a62b03d38245b3f82f62827617a43fdee2a3e2`  
		Last Modified: Wed, 16 Dec 2026 03:18:56 GMT  
		Size: 118.1 MB (118126297 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:0cd5cba5822635ccaac233636240ad0ac2561af04b540c17a1146b4670aac66c`  
		Last Modified: Wed, 16 Dec 2026 04:40:10 GMT  
		Size: 96.2 MB (96162922 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:68f59470755c1ff8b18abf44df679f218cbd13eac8edabffeae9337bcbe25c62`  
		Last Modified: Wed, 16 Dec 2026 04:40:03 GMT  
		Size: 1.7 KB (1651 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7aee9b01c5548f601f7279d41565b2856cc1818b52be01c69d4f756a933f1edd`  
		Last Modified: Wed, 16 Dec 2026 04:40:13 GMT  
		Size: 136.9 MB (136912694 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:7f2b04b49f3c0391673ca5303cc39cc8ff078f8b65e93646d75c17a531ef3d40`  
		Last Modified: Wed, 16 Dec 2026 04:40:04 GMT  
		Size: 54.9 KB (54899 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:8-jdk8-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:76c8bcbaa54ad852df346a84e6647745a2958fac7a283cf938b6c0bb93c217d3
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **13.3 MB (13315444 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:cc8224691f085f0c2d05d2bf4f3e72d4c6cac98fa581cd9070de9682be2be946`

```dockerfile
```

-	Layers:
	-	`sha256:1f04fe374cace1a599bc463086a2abc498be215cabb12f22d9a982a9b1fcac20`  
		Last Modified: Wed, 16 Dec 2026 04:40:04 GMT  
		Size: 13.3 MB (13293791 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:c2efe915e41a9bb63f6ba2a61fed5cd940068949288de005a36e0b46e2f1f49e`  
		Last Modified: Wed, 16 Dec 2026 04:40:03 GMT  
		Size: 21.7 KB (21653 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:8-jdk8-corretto-al2023` - linux; arm64 variant v8

```console
$ docker pull gradle@sha256:1a1259d34b11cb9f829ba6bcb81300bfcef6c3352b6a6acb895c3d61bbfb9ae9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **404.0 MB (404023656 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:377414536ee495afb033859689d1f6616a6b3c748be9314ab4d90c095e0dfbf5`
-	Default Command: `["gradle"]`

```dockerfile
# Wed, 16 Dec 2026 02:11:27 GMT
COPY /rootfs/ / # buildkit
# Wed, 16 Dec 2026 02:11:27 GMT
CMD ["/bin/bash"]
# Wed, 16 Dec 2026 03:49:22 GMT
ARG version=1.8.0_514.b01-1
# Wed, 16 Dec 2026 03:49:22 GMT
# ARGS: version=1.8.0_514.b01-1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && export resouce_version=$(echo $version | tr '-' '.' | tr '_' '.'| tr -d "b" | awk -F. '{print $2"."$4"."$5"."$6}')     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-1.8.0-amazon-corretto-$version.amzn2023.${ARCH}.rpm" "java-1.8.0-amazon-corretto-devel-$version.amzn2023.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resouce_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-1.8.0-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && rm -rf /var/cache/yum     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Wed, 16 Dec 2026 03:49:22 GMT
ENV LANG=C.UTF-8
# Wed, 16 Dec 2026 03:49:22 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-1.8.0-amazon-corretto
# Wed, 16 Dec 2026 04:57:54 GMT
CMD ["gradle"]
# Wed, 16 Dec 2026 04:57:54 GMT
ENV GRADLE_HOME=/opt/gradle
# Wed, 16 Dec 2026 04:57:54 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Wed, 16 Dec 2026 04:57:54 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Wed, 16 Dec 2026 04:57:54 GMT
VOLUME [/home/gradle/.gradle]
# Wed, 16 Dec 2026 04:57:54 GMT
WORKDIR /home/gradle
# Wed, 16 Dec 2026 04:57:54 GMT
ENV GRADLE_VERSION=8.14.9
# Wed, 16 Dec 2026 04:57:54 GMT
ARG GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
# Wed, 16 Dec 2026 04:57:57 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Wed, 16 Dec 2026 04:57:57 GMT
USER gradle
# Wed, 16 Dec 2026 04:57:58 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Wed, 16 Dec 2026 04:57:58 GMT
USER root
```

-	Layers:
	-	`sha256:00016ca5cecd76d13bbe45e08bca94fa0a7be70b29a34441c17287d12f60e84a`  
		Last Modified: Thu, 10 Dec 2026 01:06:54 GMT  
		Size: 53.5 MB (53487794 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:90e15f3e8acc495a380fc8592497771e7204c0b3b8a231f28b542fabae69714f`  
		Last Modified: Wed, 16 Dec 2026 03:50:08 GMT  
		Size: 118.0 MB (118012831 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:aed73ebb0e9790a134fe8ac6ace2d04bf458b56b398ceeecd08f7e29ab29e0db`  
		Last Modified: Wed, 16 Dec 2026 04:59:04 GMT  
		Size: 95.5 MB (95549086 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e8fe2255fcf292385075fa85cde24b0d857162a289b76aa7473bb3fe30e20e68`  
		Last Modified: Wed, 16 Dec 2026 04:59:00 GMT  
		Size: 1.6 KB (1645 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:c5d4dcd0c3da482a6e7f70e42e391a409fc89b3601b1b9feb93f41ea0d3437a7`  
		Last Modified: Wed, 16 Dec 2026 04:59:04 GMT  
		Size: 136.9 MB (136912735 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:8e691a2bdcaec1d29a2a66eaae7027cd82f5cd0ef967e7d1cf51ef6231a0e19a`  
		Last Modified: Wed, 16 Dec 2026 04:59:00 GMT  
		Size: 59.5 KB (59533 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:8-jdk8-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:42a594c2a3757d8d2755e5df32800244f197180547acf7e7d3ea93fd70f739fb
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **13.3 MB (13315965 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:5e7fa07249a8f2c25f3e52a482e2d180662179213d7097aa4374e57f7fc933bb`

```dockerfile
```

-	Layers:
	-	`sha256:6afddb514a9e1bdb67aaf7ff1fcad30a88723b448cd60830499a35d423239373`  
		Last Modified: Wed, 16 Dec 2026 04:59:00 GMT  
		Size: 13.3 MB (13294114 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:fc1b6e5bd262d8b58fe79c11bd6c867d278edde3c9ad18fb7cdc5d2345223117`  
		Last Modified: Wed, 16 Dec 2026 04:59:00 GMT  
		Size: 21.9 KB (21851 bytes)  
		MIME: application/vnd.in-toto+json
