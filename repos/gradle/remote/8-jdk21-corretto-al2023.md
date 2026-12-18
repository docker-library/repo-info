## `gradle:8-jdk21-corretto-al2023`

```console
$ docker pull gradle@sha256:065fe309cf6bee5a628f665ceb47532695dab0e5efcc3d433aa2c9bd0cad25a1
```

-	Manifest MIME: `application/vnd.oci.image.index.v1+json`
-	Platforms: 4
	-	linux; amd64
	-	unknown; unknown
	-	linux; arm64 variant v8
	-	unknown; unknown

### `gradle:8-jdk21-corretto-al2023` - linux; amd64

```console
$ docker pull gradle@sha256:bc56e0400c7f6da1cdfe989bce2c7087acd0b4b0f20309390c62a035d25441a9
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **458.5 MB (458541111 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:33a38b0ce07dbdeebbe3db1a71172218a60fce6be70c82ca617f4aa8eff8b13e`
-	Default Command: `["gradle"]`

```dockerfile
# Thu, 17 Dec 2026 21:27:21 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:27:21 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:12:44 GMT
ARG version=21.0.13.1.2-1
# Thu, 17 Dec 2026 22:12:44 GMT
ARG resource_version=21.0.13.1.2
# Thu, 17 Dec 2026 22:12:44 GMT
ARG package_version=1
# Thu, 17 Dec 2026 22:12:44 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Thu, 17 Dec 2026 22:12:44 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:12:44 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
# Thu, 17 Dec 2026 22:34:03 GMT
CMD ["gradle"]
# Thu, 17 Dec 2026 22:34:03 GMT
ENV GRADLE_HOME=/opt/gradle
# Thu, 17 Dec 2026 22:34:03 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Thu, 17 Dec 2026 22:34:03 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Thu, 17 Dec 2026 22:34:03 GMT
VOLUME [/home/gradle/.gradle]
# Thu, 17 Dec 2026 22:34:03 GMT
WORKDIR /home/gradle
# Thu, 17 Dec 2026 22:34:03 GMT
ENV GRADLE_VERSION=8.14.9
# Thu, 17 Dec 2026 22:34:03 GMT
ARG GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
# Thu, 17 Dec 2026 22:34:06 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Thu, 17 Dec 2026 22:34:06 GMT
USER gradle
# Thu, 17 Dec 2026 22:34:07 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Thu, 17 Dec 2026 22:34:07 GMT
USER root
```

-	Layers:
	-	`sha256:b52244fcf21e830b83a8fd2e45af35f3382a49fc941249c6cabcc915a75e7951`  
		Last Modified: Thu, 17 Dec 2026 17:05:01 GMT  
		Size: 54.6 MB (54648184 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d21ca03323bab4afda39eb1a211622583665e8e097d6a12e46103083babe0f2d`  
		Last Modified: Thu, 17 Dec 2026 22:13:27 GMT  
		Size: 170.7 MB (170741425 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:e40d7c87b2b4558d90884a851d3653077ca820d857874de22a37b72ebd205587`  
		Last Modified: Thu, 17 Dec 2026 22:35:01 GMT  
		Size: 96.2 MB (96182192 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:f9173a875b5e57fe12202e957a4c8598176ecf4bd59814a5f8464eaf889d36f9`  
		Last Modified: Thu, 17 Dec 2026 22:34:56 GMT  
		Size: 1.6 KB (1646 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:229f993404a9bef3e8fdf4d3f7575fbeb999845c218a5cb888cc52f00034fc96`  
		Last Modified: Thu, 17 Dec 2026 22:35:02 GMT  
		Size: 136.9 MB (136912730 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:1ae3d0e4fe0756e1f4918fb05d14c06eafaff018cf4d8ee3099e13f039d9a2d2`  
		Last Modified: Thu, 17 Dec 2026 22:34:57 GMT  
		Size: 54.9 KB (54902 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:8-jdk21-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:b3021f1cfdc606a2ea921a7fde28f1c58b9c6c3d74e1b0b9f32d3e873542f9ab
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **12.9 MB (12922835 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:842a806e1c99cb3daf0c45bb80c886a8c5ff96661deedc7784cbe53b1b777d25`

```dockerfile
```

-	Layers:
	-	`sha256:3c91a54471417a7ae72dc5ef1f08ce8dbe6fad7edbeebf291bd96cccf96cc741`  
		Last Modified: Thu, 17 Dec 2026 22:34:57 GMT  
		Size: 12.9 MB (12901812 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:222b5e879dbe9c8f71ab04da433c042fa9296519b5f352d17d2edbf7b5286b98`  
		Last Modified: Thu, 17 Dec 2026 22:34:56 GMT  
		Size: 21.0 KB (21023 bytes)  
		MIME: application/vnd.in-toto+json

### `gradle:8-jdk21-corretto-al2023` - linux; arm64 variant v8

```console
$ docker pull gradle@sha256:293f82a1cbe25121c8948883da796ba73ea61590282d80c7b29c7f8aa7c50ec4
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **455.1 MB (455078128 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:973b829117847c67f7a1faa660e892c1d788ecba57dca118ff3d8976565184fd`
-	Default Command: `["gradle"]`

```dockerfile
# Thu, 17 Dec 2026 21:27:19 GMT
COPY /rootfs/ / # buildkit
# Thu, 17 Dec 2026 21:27:19 GMT
CMD ["/bin/bash"]
# Thu, 17 Dec 2026 22:12:48 GMT
ARG version=21.0.13.1.2-1
# Thu, 17 Dec 2026 22:12:48 GMT
ARG resource_version=21.0.13.1.2
# Thu, 17 Dec 2026 22:12:48 GMT
ARG package_version=1
# Thu, 17 Dec 2026 22:12:48 GMT
# ARGS: version=21.0.13.1.2-1 resource_version=21.0.13.1.2 package_version=1
RUN set -eux     && ARCH="$(rpm --query --queryformat='%{ARCH}' rpm)"     && rpm --import file:///etc/pki/rpm-gpg/RPM-GPG-KEY-amazon-linux-2023     && echo "localpkg_gpgcheck=1" >> /etc/dnf/dnf.conf     && CORRETO_TEMP=$(mktemp -d)     && pushd ${CORRETO_TEMP}     && RPM_LIST=("java-21-amazon-corretto-headless-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-devel-$version.amzn2023.${package_version}.${ARCH}.rpm" "java-21-amazon-corretto-jmods-$version.amzn2023.${package_version}.${ARCH}.rpm")     && for rpm in ${RPM_LIST[@]}; do     curl --fail -O https://corretto.aws/downloads/resources/${resource_version}/${rpm}     && rpm -K "${CORRETO_TEMP}/${rpm}" | grep -F "${CORRETO_TEMP}/${rpm}: digests signatures OK" || exit 1;     done     && dnf install -y ${CORRETO_TEMP}/*.rpm     && popd     && rm -rf /usr/lib/jvm/java-21-amazon-corretto.${ARCH}/lib/src.zip     && rm -rf ${CORRETO_TEMP}     && dnf clean all     && sed -i '/localpkg_gpgcheck=1/d' /etc/dnf/dnf.conf # buildkit
# Thu, 17 Dec 2026 22:12:48 GMT
ENV LANG=C.UTF-8
# Thu, 17 Dec 2026 22:12:48 GMT
ENV JAVA_HOME=/usr/lib/jvm/java-21-amazon-corretto
# Thu, 17 Dec 2026 22:33:54 GMT
CMD ["gradle"]
# Thu, 17 Dec 2026 22:33:54 GMT
ENV GRADLE_HOME=/opt/gradle
# Thu, 17 Dec 2026 22:33:54 GMT
RUN set -o errexit -o nounset     && dnf install -y         make         curl-minimal         wget         tar                 unzip         which                 findutils                 git         git-lfs         mercurial         subversion     && dnf clean all     && rm -rf /var/cache/yum         && echo "Testing common utilities"     && which awk     && which curl     && which cut     && which grep     && which gunzip     && which sha256sum     && which sed     && which tar     && which tr     && which unzip     && which wget         && echo "Testing VCSes"     && which git     && which git-lfs     && which hg     && which svn # buildkit
# Thu, 17 Dec 2026 22:33:54 GMT
RUN set -o errexit -o nounset     && echo "Adding gradle user and group"     && groupadd --system --gid 1000 gradle     && useradd --system --gid gradle --uid 1000 --shell /bin/bash --create-home gradle     && mkdir /home/gradle/.gradle     && chown --recursive gradle:gradle /home/gradle     && chmod --recursive o+rwx /home/gradle         && echo "Symlinking root Gradle cache to gradle Gradle cache"     && ln --symbolic /home/gradle/.gradle /root/.gradle # buildkit
# Thu, 17 Dec 2026 22:33:54 GMT
VOLUME [/home/gradle/.gradle]
# Thu, 17 Dec 2026 22:33:54 GMT
WORKDIR /home/gradle
# Thu, 17 Dec 2026 22:33:54 GMT
ENV GRADLE_VERSION=8.14.9
# Thu, 17 Dec 2026 22:33:54 GMT
ARG GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
# Thu, 17 Dec 2026 22:33:57 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
RUN set -o errexit -o nounset     && echo "Downloading Gradle"     && wget --no-verbose --output-document=gradle.zip "https://services.gradle.org/distributions/gradle-${GRADLE_VERSION}-bin.zip"         && echo "Checking Gradle download hash"     && echo "${GRADLE_DOWNLOAD_SHA256} *gradle.zip" | sha256sum --check -         && echo "Installing Gradle"     && unzip gradle.zip     && rm gradle.zip     && mv "gradle-${GRADLE_VERSION}" "${GRADLE_HOME}/"     && ln --symbolic "${GRADLE_HOME}/bin/gradle" /usr/bin/gradle # buildkit
# Thu, 17 Dec 2026 22:33:57 GMT
USER gradle
# Thu, 17 Dec 2026 22:33:58 GMT
# ARGS: GRADLE_DOWNLOAD_SHA256=a74b0d619ee5e00f660528209c00d653b176ff2bdd98f449573c5817c74cb8ff
RUN set -o errexit -o nounset     && echo "Testing Gradle installation"     && gradle --stacktrace --debug --version # buildkit
# Thu, 17 Dec 2026 22:33:58 GMT
USER root
```

-	Layers:
	-	`sha256:e69191c878a3526d09d284c14afa5fff86a67186733d5cb9ce253c6b6dd4c6f9`  
		Last Modified: Thu, 17 Dec 2026 17:04:52 GMT  
		Size: 53.5 MB (53511173 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:2066f0ed232203f14f3ce3a05c822592c1dade6f4a2035d0fb600fff55a244e7`  
		Last Modified: Thu, 17 Dec 2026 22:13:36 GMT  
		Size: 169.0 MB (169031714 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:76a137eeef4f16a29c23336b71afcb1f8cae1b5296a9c305ff7a98828d5d8396`  
		Last Modified: Thu, 17 Dec 2026 22:34:56 GMT  
		Size: 95.6 MB (95561308 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:d4a21a6840d10237091b4f06f59e8a80796bb63ca3c3bf9043c4f96dd7623b55`  
		Last Modified: Thu, 17 Dec 2026 22:34:52 GMT  
		Size: 1.6 KB (1645 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4f4fb700ef54461cfa02571ae0db9a0dc1e0cdb5577484a6d75e68dc38e8acc1`  
		Last Modified: Tue, 07 Mar 2017 15:01:14 GMT  
		Size: 32.0 B  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:66b750b057d0c4cb44c23fe50cceb1cd428c0694a8eb946cfabd6dc2c77e8e7d`  
		Last Modified: Thu, 17 Dec 2026 22:34:56 GMT  
		Size: 136.9 MB (136912730 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip
	-	`sha256:4640b30c91ed7907b77c2596cf65a0e5f85431779af2a50ea094943ea76bbf4e`  
		Last Modified: Thu, 17 Dec 2026 22:34:52 GMT  
		Size: 59.5 KB (59526 bytes)  
		MIME: application/vnd.oci.image.layer.v1.tar+gzip

### `gradle:8-jdk21-corretto-al2023` - unknown; unknown

```console
$ docker pull gradle@sha256:e1347cbe1e5ec9943e01a9e41cb9bba58919f9755fe678d84a61ffb080fc0021
```

-	Manifest MIME: `application/vnd.docker.distribution.manifest.v2+json`
-	Total Size: **12.9 MB (12921987 bytes)**  
	(compressed transfer size, not on-disk size)
-	Image ID: `sha256:52c5732d7053d9b1e6b1a26e901ad1d36bc546fb10c2994b15729593ddd9d8bd`

```dockerfile
```

-	Layers:
	-	`sha256:8a9d022e21742ba12ceea096299e5a083593370a233a2fa70cccb1f2db4605f1`  
		Last Modified: Thu, 17 Dec 2026 22:34:53 GMT  
		Size: 12.9 MB (12900791 bytes)  
		MIME: application/vnd.in-toto+json
	-	`sha256:bb05c4943e72f76f8fcc1c9e03ea3065aa2228380e6e40957ca479f32841c1f0`  
		Last Modified: Thu, 17 Dec 2026 22:34:52 GMT  
		Size: 21.2 KB (21196 bytes)  
		MIME: application/vnd.in-toto+json
