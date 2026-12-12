## `gradle:9-jdk21-corretto-al2023`

```console
$ docker pull gradle@sha256:e38d1c20f5a5bd04cda4932c070f122e614d97164a4fc0a2b0cfbda30b05d291
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `gradle:9-jdk21-corretto-al2023` - linux; amd64

```console
$ docker pull gradle@sha256:db21b968a1a6677a4f6a6cd7e994d98698496bffaf96cb3fa89a75cb30d11d44
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **456.5 MB (456535149 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:3b9824c844bd50e70f7d3e4ea8da6014206603ab005353f1b54700a31bacd057`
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
# Sat, 12 Dec 2026 00:18:28 GMT
CMD ["gradle"]
# Sat, 12 Dec 2026 00:18:28 GMT
ENV GRADLE_HOME=/opt/gradle
# Sat, 12 Dec 2026 00:18:28 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Sat, 12 Dec 2026 00:18:28 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Sat, 12 Dec 2026 00:18:28 GMT
VOLUME [/home/gradle/.gradle]
# Sat, 12 Dec 2026 00:18:28 GMT
WORKDIR /home/gradle
# Sat, 12 Dec 2026 00:18:28 GMT
ENV GRADLE_VERSION=9.9.4
# Sat, 12 Dec 2026 00:18:28 GMT
ARG GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
# Sat, 12 Dec 2026 00:18:32 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Sat, 12 Dec 2026 00:18:32 GMT
USER gradle
# Sat, 12 Dec 2026 00:18:33 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Sat, 12 Dec 2026 00:18:33 GMT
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
	-	`sha256:3e43c26d61330f32796a4974d44e7938c418a24bc9b106d1358e7bf8d5b13970`  
		Last Modified: Sat, 12 Dec 2026 00:19:46 GMT  
		Size: 96.2 MB (96171976 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1746a358abee9fffce4ffe7fdcf1c1325b5a4094b50fe15dc023de8ccf96c7a0`  
		Last Modified: Sat, 12 Dec 2026 00:19:02 GMT  
		Size: 1.6 KB (1647 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:08ad61c4c90c21e0252debcb7142ac95b432b76ccd4f85c6b11d08118ca9e083`  
		Last Modified: Sat, 12 Dec 2026 00:19:50 GMT  
		Size: 135.0 MB (134971293 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:412c9773c0c729887fa736b6e5e65b8a7a895634698d0d29c032bfd1591c8acb`  
		Last Modified: Sat, 12 Dec 2026 00:19:02 GMT  
		Size: 25.6 KB (25614 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk21-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:dab6e8dc63aa36afb056bf82b7fda0de410ce53c264589f67a87a7221797c916
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **12.7 MB (12724726 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:0d602f2dd32c6d7a60221847acde2d77f8dea71736c8386e177e9be3ca24a4b0`

```dockerfile
```

-	Layers:
	-	`sha256:07353376fb10e26b629bfbe31b9d7462b7b10935c3fdacba6db0f7726b7ea517`  
		Last Modified: Sat, 12 Dec 2026 00:19:04 GMT  
		Size: 12.7 MB (12703075 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:cea073fd063cab4f7d2b5a87ad842407aef301c95fbfd9dd080df9018c0521bc`  
		Last Modified: Sat, 12 Dec 2026 00:19:02 GMT  
		Size: 21.7 KB (21651 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:9-jdk21-corretto-al2023` - linux; arm64 variant v8

```console
$ docker pull gradle@sha256:fe456f0aeb8933065974c85af61f9e648cc08de95abe28a79edaf37472545ab0
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **453.1 MB (453078921 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6e9d9f3eb221f912672b0f76b5206e141666d1711126756a50cd58fa81115443`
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
# Sat, 12 Dec 2026 00:19:30 GMT
CMD ["gradle"]
# Sat, 12 Dec 2026 00:19:30 GMT
ENV GRADLE_HOME=/opt/gradle
# Sat, 12 Dec 2026 00:19:30 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Sat, 12 Dec 2026 00:19:31 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Sat, 12 Dec 2026 00:19:31 GMT
VOLUME [/home/gradle/.gradle]
# Sat, 12 Dec 2026 00:19:31 GMT
WORKDIR /home/gradle
# Sat, 12 Dec 2026 00:19:31 GMT
ENV GRADLE_VERSION=9.9.4
# Sat, 12 Dec 2026 00:19:31 GMT
ARG GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
# Sat, 12 Dec 2026 00:19:34 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Sat, 12 Dec 2026 00:19:34 GMT
USER gradle
# Sat, 12 Dec 2026 00:19:34 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=b2e9488498a2495d12f499d55c9a16fc48b1961ef051d384e13276e333de9f9b
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Sat, 12 Dec 2026 00:19:34 GMT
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
	-	`sha256:35cd6c1c7595e9c062512d71cf99ef3d31ed6fe080c2d451bb2fc4c333255b71`  
		Last Modified: Sat, 12 Dec 2026 00:20:08 GMT  
		Size: 95.6 MB (95555867 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:6af361d887978eca1fd6c9ded6a87ecf7f6f7abb2173b3893d74852d9854b7cd`  
		Last Modified: Sat, 12 Dec 2026 00:20:04 GMT  
		Size: 1.6 KB (1648 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:613669d532772b4eeb86580b312ba6263e1eea2923bc58a7e6b71b495c21c47f`  
		Last Modified: Sat, 12 Dec 2026 00:20:09 GMT  
		Size: 135.0 MB (134971314 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:82543cea9bb7079965401b1fb9c84144920087bd40a5bc53539d528dda773f81`  
		Last Modified: Sat, 12 Dec 2026 00:20:04 GMT  
		Size: 29.3 KB (29338 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:9-jdk21-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:9d77643d10c690934495af015f5ec770ccd7cd19db03165c698876749804248d
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **12.7 MB (12723926 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:6f9d69fc7e1e809856752146a72b4fbcab11cbc4165dabfed9be656c633995d7`

```dockerfile
```

-	Layers:
	-	`sha256:f4352c116349eed31bf18243ca6e946a70118d76208893c1f80c248854ab79f7`  
		Last Modified: Sat, 12 Dec 2026 00:20:05 GMT  
		Size: 12.7 MB (12702078 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:0bb4a9a50009acf7b474238e83d943bd797b3e8b58afc04a46ea357a24c5aef5`  
		Last Modified: Sat, 12 Dec 2026 00:20:04 GMT  
		Size: 21.8 KB (21848 bytes)  
		MIME: application/vnd.in-toto+json
